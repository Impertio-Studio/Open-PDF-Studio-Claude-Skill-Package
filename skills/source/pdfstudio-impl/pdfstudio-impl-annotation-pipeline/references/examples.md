# Examples — Annotation Pipeline

## Example 1: Loading Annotations for a Page

```javascript
// js/pdf/loader.js (simplified)
async function loadAnnotationsForPage(doc, pageIndex) {
  const loadId = ++doc._annotationLoadId;
  const isClosed = () => !state.documents.includes(doc);

  // Get PDF.js page
  const page = await doc.pdfDoc.getPage(pageIndex + 1);  // PDF.js is 1-based
  if (loadId !== doc._annotationLoadId || isClosed()) return;

  // Get viewport at scale=1 for coordinate conversion
  const viewport = page.getViewport({ scale: 1, rotation: 0 });

  // Load raw PDF.js annotations
  const rawAnnotations = await page.getAnnotations();
  if (loadId !== doc._annotationLoadId || isClosed()) return;

  // Extract colors via pdf-lib (parallel)
  let colorMap = new Map();
  if (doc._sharedPdfLibDoc) {
    colorMap = await extractAnnotationColors(pageIndex, doc._sharedPdfLibDoc);
    if (loadId !== doc._annotationLoadId || isClosed()) return;
  }

  // Extract stamp images
  const imageMap = await extractStampImagesViaPdfJs(page, rawAnnotations);
  if (loadId !== doc._annotationLoadId || isClosed()) return;

  // Convert to app model
  const appAnnotations = convertAnnotations(rawAnnotations, viewport, colorMap, imageMap);

  // Store in state
  doc.annotations.push(...appAnnotations);
}
```

## Example 2: Coordinate Transform — Loading a Highlight

```javascript
// PDF file contains a Highlight annotation:
// /Rect [72, 700, 540, 720]  (PDF coords: bottom-left origin, points)

// PDF.js returns:
const pdfAnnot = {
  subtype: 'Highlight',
  rect: [72, 700, 540, 720],
  // ...
};

// Viewport conversion (assuming CropBox = MediaBox = [0,0,612,792]):
const viewport = page.getViewport({ scale: 1, rotation: 0 });
const [x1, y1, x2, y2] = viewport.convertToViewportRectangle(pdfAnnot.rect);
// Result: [72, 92, 540, 72]
// (Y flipped: 792 - 700 = 92, 792 - 720 = 72)

// App annotation:
const appAnnot = {
  type: 'highlight',
  pageIndex: 0,
  rect: {
    x: Math.min(x1, x2),       // 72
    y: Math.min(y1, y2),       // 72
    width: Math.abs(x2 - x1),  // 468
    height: Math.abs(y2 - y1), // 20
  },
};
```

## Example 3: Coordinate Transform — Saving a Rectangle

```javascript
// App annotation (top-left origin, unscaled):
const annot = {
  type: 'square',
  rect: { x: 100, y: 150, width: 200, height: 100 },
};

// CropBox for this page:
const cropBox = page.getCropBox();
// { x: 0, y: 0, width: 612, height: 792 }

const viewLeft = cropBox.x;           // 0
const viewTop = cropBox.y + cropBox.height;  // 792

// Convert to PDF coordinates:
const pdfX1 = annot.rect.x + viewLeft;                        // 100
const pdfY1 = viewTop - (annot.rect.y + annot.rect.height);   // 792 - 250 = 542
const pdfX2 = annot.rect.x + annot.rect.width + viewLeft;     // 300
const pdfY2 = viewTop - annot.rect.y;                         // 792 - 150 = 642

// PDF annotation dict:
// /Rect [100, 542, 300, 642]
```

## Example 4: Rendering an Annotation on the Overlay Canvas

```javascript
// js/annotations/rendering.js (simplified)
function drawSquareAnnotation(ctx, annot, scale) {
  ctx.save();

  const x = annot.rect.x * scale;
  const y = annot.rect.y * scale;
  const w = annot.rect.width * scale;
  const h = annot.rect.height * scale;

  ctx.globalAlpha = annot.opacity ?? 1.0;
  ctx.strokeStyle = annot.color || '#FF0000';
  ctx.lineWidth = (annot.borderWidth || 1) * scale;

  if (annot.fillColor) {
    ctx.fillStyle = annot.fillColor;
    ctx.fillRect(x, y, w, h);
  }

  ctx.strokeRect(x, y, w, h);
  ctx.restore();
}
```

## Example 5: Creating a New Annotation via Tool

```javascript
// When user draws a rectangle with the Rectangle tool:
// tool-dispatcher.js converts mouse events to app coordinates

const startPoint = { x: 100, y: 200 };  // mousedown in app coords
const endPoint = { x: 300, y: 350 };    // mouseup in app coords

// factory.js creates the annotation
const newAnnot = createAnnotation('square', currentPageIndex, {
  x: Math.min(startPoint.x, endPoint.x),
  y: Math.min(startPoint.y, endPoint.y),
  width: Math.abs(endPoint.x - startPoint.x),
  height: Math.abs(endPoint.y - startPoint.y),
}, {
  color: state.preferences.annotationColor,
  borderWidth: 2,
});

// Push to state (SolidJS reactive — triggers redraw automatically)
state.annotations.push(newAnnot);
```

## Example 6: Strip-and-Rewrite During Save

```javascript
// js/pdf/saver.js (simplified)
const handledTypes = ['Highlight', 'Square', 'Circle', 'FreeText', 'Stamp', 'Ink'];

for (let i = 0; i < pdfDocLib.getPageCount(); i++) {
  const page = pdfDocLib.getPage(i);
  const annots = page.node.lookup(PDFName.of('Annots'));

  if (annots) {
    // Step 1: Strip handled types (keep unhandled ones like Widget, Link)
    const filtered = annots.filter(annotRef => {
      const subtype = annotRef.lookup(PDFName.of('Subtype'));
      return !handledTypes.includes(subtype?.toString());
    });
    page.node.set(PDFName.of('Annots'), filtered);
  }

  // Step 2: Add app annotations as new PDF annotation dicts
  const pageAnnotations = state.annotations.filter(a => a.pageIndex === i);
  for (const annot of pageAnnotations) {
    const pdfAnnotDict = convertToPdfAnnotation(annot, page);
    addAnnotationToPage(page, pdfAnnotDict);
  }
}
```

## Example 7: Fuzzy Color Matching

```javascript
// js/pdf/loader/annotation-converter.js
// PDF.js may adjust annotation rects by border width, causing mismatch with pdf-lib
function findColorForAnnotation(pdfRect, colorMap) {
  const exactKey = rectToKey(pdfRect);
  if (colorMap.has(exactKey)) return colorMap.get(exactKey);

  // Fuzzy fallback — find closest rect within 8 points
  let bestDist = Infinity;
  let bestColors = null;
  for (const [key, colors] of colorMap) {
    const d = rectDistance(pdfRect, keyToRect(key));
    if (d < bestDist && d < 8) {
      bestDist = d;
      bestColors = colors;
    }
  }
  return bestColors;
}
```
