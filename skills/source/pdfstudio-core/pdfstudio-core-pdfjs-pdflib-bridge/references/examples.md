# Examples — PDF.js / pdf-lib Bridge

## Example 1: Safe PDF Loading with Buffer Clone

This is the core loading pattern from `loader.js`. The `.slice()` call is the single most critical line in the bridge.

```javascript
// Read raw bytes from disk
const data = await readBinaryFile(filePath);
const typedArray = new Uint8Array(data);

// STEP 1: Clone bytes BEFORE PDF.js gets them
originalBytesCache.set(filePath, typedArray.slice());

// STEP 2: Pass original to PDF.js (buffer will be transferred to worker)
doc.pdfDoc = await pdfjsLib.getDocument({
  data: typedArray,               // This Uint8Array becomes length=0 after transfer
  cMapUrl: '/pdfjs/web/cmaps/',
  cMapPacked: true,
  standardFontDataUrl: '/pdfjs/web/standard_fonts/',
  isEvalSupported: false,
}).promise;

// STEP 3: Start pdf-lib in background (non-blocking)
getSharedPdfLibDoc(doc);  // No await — runs in parallel with first paint
```

**Why this order matters**: If you cache after `getDocument()`, the cached bytes are a detached zero-length buffer. Every subsequent save attempt loads an empty PDF.

---

## Example 2: Coordinate Transform During Save

Converting an app rectangle annotation back to PDF coordinates in `saver.js`:

```javascript
const page = pages[pageIndex];
const cropBox = page.getCropBox();
const viewLeft = cropBox.x;
const viewTop  = cropBox.y + cropBox.height;

// App annotation: top-left origin, scale=1
const ann = { x: 100, y: 200, width: 300, height: 150 };

// Convert to PDF coordinates: bottom-left origin, points
const pdfX1 = ann.x + viewLeft;                        // 100 + 0 = 100
const pdfY1 = viewTop - (ann.y + ann.height);          // 792 - 350 = 442
const pdfX2 = ann.x + ann.width + viewLeft;             // 400 + 0 = 400
const pdfY2 = viewTop - ann.y;                          // 792 - 200 = 592

// Rect in PDF format: [x1, y1, x2, y2] where y1 < y2
// Result: [100, 442, 400, 592]
```

For a standard US Letter page (612x792 points) with CropBox at origin:
- App `(100, 200)` becomes PDF `(100, 592)`
- App `(400, 350)` becomes PDF `(400, 442)`

---

## Example 3: Color Extraction Fallback Queue

When a user navigates to a page before pdf-lib has finished loading in the background:

```javascript
async function loadAnnotationsForSinglePage(doc, pageNum, waitForColors = false) {
  const page = await doc.pdfDoc.getPage(pageNum);
  const viewport = page.getViewport({ scale: 1 });
  const annotations = await page.getAnnotations();

  let pdfLibDoc = doc._sharedPdfLibDoc || null;
  if (!pdfLibDoc && waitForColors) {
    pdfLibDoc = await getSharedPdfLibDoc(doc);
  }

  let annotColorMap = null;
  if (needsExtraData) {
    if (pdfLibDoc) {
      // pdf-lib ready: extract colors now
      annotColorMap = await extractAnnotationColors(pageNum, pdfLibDoc);
    } else {
      // pdf-lib NOT ready: queue for later reprocessing
      doc._pagesNeedingColorUpdate.add(pageNum);
    }
  }

  // Convert annotations (may have incomplete colors)
  for (const annot of annotations) {
    const converted = await convertPdfAnnotation(annot, pageNum, viewport, null, annotColorMap);
    if (converted) doc.annotations.push(converted);
  }
}
```

Later, after background loading completes, the queued pages are reprocessed:

```javascript
// In loadExistingAnnotations(), after batch processing:
if (doc._pagesNeedingColorUpdate.size > 0) {
  const pdfLibDoc = await getSharedPdfLibDoc(doc);
  for (const pageNum of doc._pagesNeedingColorUpdate) {
    // Remove old (colorless) annotations for this page
    doc.annotations = doc.annotations.filter(a => a.page !== pageNum);

    // Reload with full color data
    const page = await pdfDoc.getPage(pageNum);
    const viewport = page.getViewport({ scale: 1 });
    const annotations = await page.getAnnotations();
    const annotColorMap = await extractAnnotationColors(pageNum, pdfLibDoc);

    for (const annot of annotations) {
      const converted = await convertPdfAnnotation(annot, pageNum, viewport, null, annotColorMap);
      if (converted) doc.annotations.push(converted);
    }
  }
  doc._pagesNeedingColorUpdate.clear();
}
```

---

## Example 4: Form Field Value Persistence

PDF.js manages form interactions. pdf-lib writes the values to the PDF file at save time.

```javascript
// In saver.js — during save
const storage = getAnnotationStorage();      // PDF.js AnnotationStorage
const fieldNameMap = getAnnotIdToFieldName(); // Map<annotId, fieldName>

const form = pdfDocLib.getForm();

for (const [annotId, fieldName] of fieldNameMap.entries()) {
  const storedValue = storage.getRawValue(annotId);
  if (storedValue === undefined) continue;

  try {
    const field = form.getField(fieldName);

    if (field instanceof PDFTextField) {
      field.setText(storedValue.value != null ? String(storedValue.value) : '');
    } else if (field instanceof PDFCheckBox) {
      storedValue.value ? field.check() : field.uncheck();
    } else if (field instanceof PDFDropdown) {
      if (storedValue.value != null) field.select(storedValue.value);
    } else if (field instanceof PDFRadioGroup) {
      if (storedValue.value != null) field.select(storedValue.value);
    } else if (field instanceof PDFOptionList) {
      if (storedValue.value != null) {
        const vals = Array.isArray(storedValue.value) ? storedValue.value : [storedValue.value];
        field.select(vals);
      }
    }
  } catch (fieldErr) {
    // Skip read-only, signature, or unsupported field types
  }
}
```

---

## Example 5: Stripping Handled Annotations Before Re-Adding

The saver strips annotations it manages and replaces them with the app's version. Unmanaged types are preserved.

```javascript
const handledSubtypes = new Set([
  '/Highlight', '/Underline', '/StrikeOut', '/Squiggly',
  '/Square', '/Circle', '/Line', '/Ink', '/PolyLine', '/Polygon',
  '/Text', '/FreeText', '/Stamp'
]);

let annotsArray = [];
const annotsRef = page.node.get(PDFName.of('Annots'));
if (annotsRef) {
  const lookedUp = context.lookup(annotsRef);
  if (lookedUp instanceof PDFArray) {
    for (const ref of lookedUp.asArray()) {
      const dict = context.lookup(ref);
      const subtype = dict?.get?.(PDFName.of('Subtype'))?.toString();
      if (!subtype || !handledSubtypes.has(subtype)) {
        annotsArray.push(ref);  // Preserve: Widget, Link, Popup, FileAttachment, etc.
      }
      // Handled subtypes are silently dropped — replaced by app annotations below
    }
  }
}

// Now add app annotations as new PDF annotation dicts
for (const ann of pageAnnotations) {
  const annotDict = buildAnnotationDict(ann, context, page);
  const annotRef = context.register(annotDict);
  annotsArray.push(annotRef);
}

// Set the final /Annots array on the page
page.node.set(PDFName.of('Annots'), context.obj(annotsArray));
```

---

## Example 6: Staleness Guard Pattern

Every async boundary in annotation loading MUST check for staleness:

```javascript
const loadId = ++doc._annotationLoadId;
const isClosed = () => !state.documents.includes(doc);

// First async operation
const pages = await Promise.all(pagesToLoad.map(p => pdfDoc.getPage(p)));

// Check staleness IMMEDIATELY after await
if (loadId !== doc._annotationLoadId) return;  // Document reloaded
if (isClosed()) return;                         // Document closed

// Second async operation
const annotResults = await Promise.all(pages.map(p => p.getAnnotations()));

// Check again
if (loadId !== doc._annotationLoadId) return;
if (isClosed()) return;

// Safe to proceed with results
```

This prevents race conditions when:
- A user closes a tab while annotations are still loading
- A user reloads the same document (e.g., after external edit)
- A "Save As" operation replaces the document bytes mid-load

---

## Example 7: Creating a Blank PDF (pdf-lib Only)

Blank PDFs use pdf-lib for creation and PDF.js for viewing — both from the same bytes:

```javascript
// Create with pdf-lib
const pdfDocLib = await PDFDocument.create();
pdfDocLib.addPage([widthPt, heightPt]);
const pdfBytes = await pdfDocLib.save();
const typedArray = new Uint8Array(pdfBytes);

// Cache bytes under memory key (no file path for untitled docs)
const memoryKey = `__memory__${doc.id}`;
originalBytesCache.set(memoryKey, typedArray.slice());

// Load into PDF.js for viewing
doc.pdfDoc = await pdfjsLib.getDocument({
  data: typedArray,
  // ... options
}).promise;
```
