# Anti-Patterns — Annotation Pipeline

## Anti-Pattern 1: Using MediaBox Instead of CropBox for Coordinate Transform

```javascript
// WRONG — MediaBox ignores visible area offset
const mediaBox = page.getMediaBox();
const convertY = (canvasY) => mediaBox.height - canvasY;
```

```javascript
// CORRECT — CropBox defines the rendered area
const cropBox = page.getCropBox();
const viewTop = cropBox.y + cropBox.height;
const convertY = (canvasY) => viewTop - canvasY;
```

**Why**: PDF.js renders the CropBox area, not the MediaBox. When CropBox differs from MediaBox (pages with margins, bleeds, or trim marks), using MediaBox shifts all annotations by the CropBox offset. This is invisible when they are equal (common) but catastrophic when they differ.

## Anti-Pattern 2: Manually Flipping Y-Axis During Load

```javascript
// WRONG — manual Y-flip ignores CropBox, rotation, and scale
const appY = pageHeight - pdfAnnot.rect[1];
```

```javascript
// CORRECT — PDF.js viewport handles all transforms
const viewport = page.getViewport({ scale: 1, rotation: 0 });
const [x1, y1, x2, y2] = viewport.convertToViewportRectangle(pdfAnnot.rect);
```

**Why**: PDF.js's `convertToViewportPoint()` and `convertToViewportRectangle()` handle CropBox offset, page rotation, and scaling in one step. Manual Y-flipping misses CropBox offset and rotation, producing incorrect coordinates for rotated or cropped pages.

## Anti-Pattern 3: Skipping Staleness Checks After Await

```javascript
// WRONG — no check after async operation
const rawAnnots = await page.getAnnotations();
// User may have closed this document or opened a different file!
doc.annotations.push(...convertAnnotations(rawAnnots));
```

```javascript
// CORRECT — check loadId and closure after every await
const loadId = ++doc._annotationLoadId;
const rawAnnots = await page.getAnnotations();
if (loadId !== doc._annotationLoadId) return;  // Stale
if (!state.documents.includes(doc)) return;     // Closed
doc.annotations.push(...convertAnnotations(rawAnnots));
```

**Why**: Annotation loading involves multiple async steps (PDF.js parsing, color extraction, image extraction). Between any two awaits, the user might close the document, open a different one, or reload. Without staleness checks, results from an old load operation overwrite the current document's annotations.

## Anti-Pattern 4: Merging Annotations Instead of Strip-and-Rewrite

```javascript
// WRONG — trying to update existing PDF annotation dicts in place
const existingAnnot = findExistingAnnotation(page, annot.id);
if (existingAnnot) {
  existingAnnot.set('Rect', newRect);  // Partial update
  existingAnnot.set('C', newColor);
}
```

```javascript
// CORRECT — strip all handled types, then rewrite from app model
stripHandledAnnotations(page);
for (const annot of appAnnotations) {
  addNewAnnotationDict(page, annot);
}
```

**Why**: The strip-and-rewrite strategy ensures the PDF file ALWAYS matches the app model exactly. Partial updates risk state drift: if a property was changed in the app but not updated in the PDF dict, the saved file will be inconsistent. Strip-and-rewrite eliminates this entire class of bugs.

## Anti-Pattern 5: Drawing Annotations at Unscaled Coordinates

```javascript
// WRONG — ignores zoom level
function drawAnnotation(ctx, annot) {
  ctx.strokeRect(annot.rect.x, annot.rect.y, annot.rect.width, annot.rect.height);
}
```

```javascript
// CORRECT — apply zoom scale
function drawAnnotation(ctx, annot, scale) {
  ctx.strokeRect(
    annot.rect.x * scale,
    annot.rect.y * scale,
    annot.rect.width * scale,
    annot.rect.height * scale
  );
}
```

**Why**: App coordinates are stored at scale=1 (unscaled). The canvas size matches the rendered PDF page, which is scaled by the current zoom level. Drawing without scaling causes annotations to appear at the wrong size and position relative to the PDF content.

## Anti-Pattern 6: Rendering Annotations via PDF.js

```javascript
// WRONG — enabling PDF.js annotation rendering
const viewport = page.getViewport({ scale });
await page.render({
  canvasContext: ctx,
  viewport,
  annotationMode: 2,  // PDF.js draws annotations on the pdf-canvas
}).promise;
```

```javascript
// CORRECT — disable PDF.js annotations, draw on overlay canvas
await page.render({
  canvasContext: ctx,
  viewport,
  annotationMode: 0,  // Disabled — app handles all annotation rendering
}).promise;
// Then: rendering.js draws on the separate annotation-canvas
```

**Why**: The app uses a dual-canvas system where PDF.js renders page content on the bottom canvas and the app draws annotations on the top canvas. Enabling PDF.js annotation rendering would cause double-drawn annotations (once by PDF.js, once by the app) and break the app's editing model.

## Anti-Pattern 7: Forgetting to Preserve Unhandled Annotations

```javascript
// WRONG — clearing ALL annotations from the page
page.node.delete(PDFName.of('Annots'));
// Destroys Widget (form fields), Link, and other unhandled types!
```

```javascript
// CORRECT — only strip handled types, keep everything else
const annots = page.node.lookup(PDFName.of('Annots'));
const filtered = annots.filter(ref => {
  const subtype = ref.lookup(PDFName.of('Subtype'));
  return !handledTypes.includes(subtype?.toString());
});
page.node.set(PDFName.of('Annots'), filtered);
```

**Why**: PDF annotation types the app does not handle (Widget for form fields, Link for hyperlinks, etc.) MUST be preserved. Deleting the entire /Annots array destroys form fields, links, and any other annotation types the app does not manage. Only strip types that are explicitly in the `handledTypes` list.

## Anti-Pattern 8: Ignoring Border Width in Color Matching

```javascript
// WRONG — exact rect matching only
const colorKey = `${rect[0]},${rect[1]},${rect[2]},${rect[3]}`;
const colors = colorMap.get(colorKey);  // Often returns undefined!
```

```javascript
// CORRECT — fuzzy matching within tolerance
const colors = findClosestColor(rect, colorMap, tolerance = 8);
```

**Why**: PDF.js may adjust annotation rects by the border width (expanding them by several points). The pdf-lib color extraction uses the original /Rect values. This discrepancy means exact key matching fails for bordered annotations. The fuzzy-match fallback (within 8 points) handles this mismatch reliably.
