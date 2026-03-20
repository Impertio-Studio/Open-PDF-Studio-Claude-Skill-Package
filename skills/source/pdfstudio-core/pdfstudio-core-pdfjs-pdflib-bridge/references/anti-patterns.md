# Anti-Patterns — PDF.js / pdf-lib Bridge

## AP-1: Caching Bytes After PDF.js Consumes Them

**WRONG:**
```javascript
const typedArray = new Uint8Array(data);
doc.pdfDoc = await pdfjsLib.getDocument({ data: typedArray }).promise;
originalBytesCache.set(filePath, typedArray);  // typedArray is NOW length 0!
```

**Why it fails:** PDF.js transfers the underlying `ArrayBuffer` to its web worker using the `Transferable` API. After transfer, `typedArray.byteLength === 0`. The cache holds an empty buffer. Every save attempt loads zero bytes into pdf-lib, producing a corrupt or empty PDF.

**CORRECT:**
```javascript
const typedArray = new Uint8Array(data);
originalBytesCache.set(filePath, typedArray.slice());  // Clone FIRST
doc.pdfDoc = await pdfjsLib.getDocument({ data: typedArray }).promise;
```

---

## AP-2: Forgetting to Update Cache After Save

**WRONG:**
```javascript
const newBytes = await pdfDocLib.save();
await writeBinaryFile(filePath, newBytes);
// Missing: originalBytesCache.set(filePath, newBytes);
```

**Why it fails:** The next save operation loads the OLD bytes from cache, discarding all changes from this save. Annotations saved in the first save are lost in the second save. The user sees annotations disappear after saving twice.

**CORRECT:**
```javascript
const newBytes = await pdfDocLib.save();
await writeBinaryFile(filePath, newBytes);
setCachedPdfBytes(filePath, new Uint8Array(newBytes));  // Update cache
```

---

## AP-3: Using MediaBox Instead of CropBox for Coordinate Transforms

**WRONG:**
```javascript
const mediaBox = page.getMediaBox();
const viewTop = mediaBox.y + mediaBox.height;
const convertY = (canvasY) => viewTop - canvasY;
```

**Why it fails:** Many PDFs have a CropBox that is smaller than or offset from the MediaBox. The CropBox defines the visible area. Using MediaBox produces coordinate offsets — annotations appear shifted from their intended position, sometimes off-page entirely.

**CORRECT:**
```javascript
const cropBox = page.getCropBox();
const viewTop = cropBox.y + cropBox.height;
const convertY = (canvasY) => viewTop - canvasY;
```

---

## AP-4: Applying Viewport Scale During Save

**WRONG:**
```javascript
const viewport = page.getViewport({ scale: currentZoomLevel });
const [pdfX, pdfY] = invertViewportPoint(viewport, ann.x, ann.y);
```

**Why it fails:** App annotations are stored at scale=1 (unscaled). If you use the current zoom level during save, annotations shift position depending on what zoom level the user happened to be at when they saved. The save output becomes non-deterministic.

**CORRECT:** The saver uses CropBox-based arithmetic directly, never involving PDF.js viewports or scale factors:
```javascript
const cropBox = page.getCropBox();
const convertX = (canvasX) => canvasX + cropBox.x;
const convertY = (canvasY) => (cropBox.y + cropBox.height) - canvasY;
```

---

## AP-5: Passing PDF.js Objects to pdf-lib (or Vice Versa)

**WRONG:**
```javascript
// Trying to use a PDF.js page reference with pdf-lib
const pdfJsPage = await doc.pdfDoc.getPage(1);
pdfLibDoc.addPage(pdfJsPage);  // TypeError or silent corruption
```

**Why it fails:** PDF.js and pdf-lib have completely separate object models. A PDF.js `PDFPageProxy` is not a pdf-lib `PDFPage`. They share no interfaces, no references, no internal state. Passing objects between them causes type errors or silent data corruption.

**CORRECT:** The two libraries communicate ONLY through raw bytes (`Uint8Array`) stored in `originalBytesCache`. Each library parses those bytes independently.

---

## AP-6: Stripping All Annotations Instead of Only Handled Types

**WRONG:**
```javascript
// Clear ALL annotations from the page
page.node.delete(PDFName.of('Annots'));
// Then add only our app annotations
```

**Why it fails:** This deletes Widget annotations (form fields), Link annotations (clickable URLs), Popup annotations, FileAttachment annotations, and every other type the app does not manage. The saved PDF loses all form interactivity and hyperlinks.

**CORRECT:**
```javascript
const handledSubtypes = new Set([
  '/Highlight', '/Underline', '/StrikeOut', '/Squiggly',
  '/Square', '/Circle', '/Line', '/Ink', '/PolyLine', '/Polygon',
  '/Text', '/FreeText', '/Stamp'
]);

// Keep only annotations we do NOT handle
for (const ref of existingAnnots) {
  const dict = context.lookup(ref);
  const subtype = dict?.get?.(PDFName.of('Subtype'))?.toString();
  if (!subtype || !handledSubtypes.has(subtype)) {
    annotsArray.push(ref);  // Preserve
  }
}
```

---

## AP-7: Skipping Staleness Checks After Await

**WRONG:**
```javascript
const loadId = ++doc._annotationLoadId;
const pages = await Promise.all(pagesToLoad.map(p => pdfDoc.getPage(p)));
// No staleness check — proceed directly
const annotResults = await Promise.all(pages.map(p => p.getAnnotations()));
// Process results... but document may have been closed or reloaded
```

**Why it fails:** Between any two `await` calls, the user may close the document tab, open a different file, or trigger a reload. Without staleness checks, the code writes annotations to a document that no longer exists or has been replaced, causing:
- Annotations appearing on the wrong document
- Errors from accessing properties of a cleaned-up document
- Memory leaks from references to orphaned document objects

**CORRECT:** Check after EVERY `await`:
```javascript
const pages = await Promise.all(pagesToLoad.map(p => pdfDoc.getPage(p)));
if (loadId !== doc._annotationLoadId) return;
if (!state.documents.includes(doc)) return;
```

---

## AP-8: Relying on PDF.js for All Annotation Colors

**WRONG:**
```javascript
const annotations = await page.getAnnotations();
for (const annot of annotations) {
  const color = annot.color;  // May be [0,0,0] or missing for many annotation types
  const fillColor = annot.interiorColor;  // Often undefined
  // Proceed with incomplete color data
}
```

**Why it fails:** PDF.js does not parse `IC` (interior color) for all annotation types, does not extract colors from appearance streams, and may report default black when the actual color is defined in the AP stream. Annotations appear with wrong colors — typically all-black fills or missing fill colors.

**CORRECT:** Use the color extraction bridge:
```javascript
const annotations = await page.getAnnotations();
const annotColorMap = await extractAnnotationColors(pageNum, pdfLibDoc);

for (const annot of annotations) {
  const extraColors = annotColorMap?.get(rectKeyFor(annot));
  const fillColor = extraColors?.fillColor ?? annot.interiorColor ?? null;
  const strokeColor = extraColors?.strokeColor ?? annot.color ?? [0, 0, 0];
}
```

---

## AP-9: Blocking First Paint on pdf-lib Loading

**WRONG:**
```javascript
// In loadPDF():
const pdfLibDoc = await PDFDocument.load(pdfBytes, { ignoreEncryption: true });
doc._sharedPdfLibDoc = pdfLibDoc;
// THEN render first page
await setViewMode(doc.viewMode);
```

**Why it fails:** pdf-lib parsing adds 100-500ms+ for large PDFs. This delays first paint unnecessarily because pdf-lib is only needed for color extraction and saving — neither of which are needed for initial page rendering.

**CORRECT:** Start pdf-lib in the background, render first:
```javascript
// Fire-and-forget: starts pdf-lib loading in parallel
getSharedPdfLibDoc(doc);  // No await

// Render first page immediately
await setViewMode(doc.viewMode);
```

Pages that load before pdf-lib is ready get queued in `_pagesNeedingColorUpdate` and are reprocessed once pdf-lib finishes.

---

## AP-10: Directly Mutating originalBytesCache Bytes

**WRONG:**
```javascript
const bytes = getCachedPdfBytes(filePath);
bytes[0] = 0x25;  // Modify cached bytes in place
bytes[1] = 0x50;
```

**Why it fails:** The cached bytes are the source of truth for future saves. Modifying them in place corrupts the base PDF without going through proper pdf-lib serialization. The next save may produce an invalid PDF because the byte offsets in the cross-reference table no longer match.

**CORRECT:** NEVER mutate cached bytes. ALWAYS load them into pdf-lib, make changes through pdf-lib's API, then replace the cache with `pdfDocLib.save()` output.
