# Anti-Patterns — PDF Corruption Diagnostics

## Anti-Pattern 1: Passing Original Buffer to PDF.js Without Cloning

**WRONG**:
```javascript
const typedArray = new Uint8Array(fileData);
originalBytesCache.set(filePath, typedArray);          // Store reference
const pdfDoc = await pdfjsLib.getDocument({ data: typedArray });  // Transfers buffer
// typedArray.byteLength is now 0 — cache is useless
```

**WHY THIS FAILS**: PDF.js uses `Transferable` to send the `ArrayBuffer` to its web worker. After transfer, the original buffer is detached and becomes zero-length. Any subsequent read from the cache returns empty bytes, causing the save to produce a blank or corrupt PDF.

**CORRECT**:
```javascript
const typedArray = new Uint8Array(fileData);
originalBytesCache.set(filePath, typedArray.slice());  // Clone FIRST
const pdfDoc = await pdfjsLib.getDocument({ data: typedArray });  // Safe to transfer
```

## Anti-Pattern 2: Using MediaBox Instead of CropBox for Coordinates

**WRONG**:
```javascript
const mediaBox = page.getMediaBox();
const convertY = (canvasY) => mediaBox.height - canvasY;
```

**WHY THIS FAILS**: The CropBox defines the visible area of a page. The MediaBox defines the full page including non-visible areas. Many PDFs have CropBox that differs from MediaBox (e.g., pages with bleeds, or scanned documents with cropped margins). Using MediaBox produces incorrect coordinate offsets for these PDFs.

**CORRECT**:
```javascript
const cropBox = page.getCropBox();
const viewTop = cropBox.y + cropBox.height;
const convertY = (canvasY) => viewTop - canvasY;
```

## Anti-Pattern 3: Adding Type to Strip List Without Adding Save Support

**WRONG**:
```javascript
// In saver.js — strip handled annotations
const handledSubtypes = ['/Highlight', '/Square', '/Circle', '/NewType'];  // Added /NewType

// But in the write logic, /NewType is NOT handled
// Result: existing NewType annotations are stripped, app annotations of that type are not written
```

**WHY THIS FAILS**: The strip-and-replace strategy requires BOTH sides to be implemented. Stripping without writing means the annotation is deleted permanently.

**CORRECT**: ALWAYS add the type to both the strip list AND the write logic simultaneously. Test by:
1. Open a PDF that has the annotation type
2. Save without modification
3. Verify the annotation survives the round-trip

## Anti-Pattern 4: Skipping Staleness Checks After Await

**WRONG**:
```javascript
const loadId = ++doc._annotationLoadId;
const colors = await extractAnnotationColors(pageNum, pdfLibDoc);
// Missing staleness check here!
for (const ann of annotations) {
  applyColors(ann, colors);  // May apply to wrong document if reloaded
}
```

**WHY THIS FAILS**: If the user closes and reopens a document (or opens a different file in the same tab) while `extractAnnotationColors` is in progress, the result applies to a stale document. This can corrupt the new document's annotations with wrong colors.

**CORRECT**:
```javascript
const loadId = ++doc._annotationLoadId;
const colors = await extractAnnotationColors(pageNum, pdfLibDoc);
if (loadId !== doc._annotationLoadId) return;  // Stale — abort
if (isClosed()) return;                         // Document closed — abort
for (const ann of annotations) {
  applyColors(ann, colors);
}
```

## Anti-Pattern 5: Saving Without Unlocking First

**WRONG**:
```javascript
await writeBinaryFile(filePath, pdfBytes);  // Fails — file is locked
```

**WHY THIS FAILS**: The file is locked with a shared-read lock. The write operation requires exclusive access. Writing without unlocking first causes an "Access denied" error.

**CORRECT**:
```javascript
await unlockFile(filePath);
await writeBinaryFile(filePath, pdfBytes);
await lockFile(filePath);  // Re-lock after successful write
```

## Anti-Pattern 6: Not Updating originalBytesCache After Save

**WRONG**:
```javascript
const pdfBytes = await pdfDocLib.save();
await writeBinaryFile(filePath, pdfBytes);
// originalBytesCache still has the OLD bytes
```

**WHY THIS FAILS**: The next save will load the old bytes from cache, potentially losing annotations added in the current session. The cache must reflect the latest saved state.

**CORRECT**:
```javascript
const pdfBytes = await pdfDocLib.save();
await writeBinaryFile(filePath, pdfBytes);
setCachedPdfBytes(filePath, new Uint8Array(pdfBytes));  // Update cache with new bytes
```

## Anti-Pattern 7: Ignoring Form Field Type Mismatches

**WRONG**:
```javascript
const field = form.getField(fieldName);
field.setText(String(value));  // Crashes if field is a checkbox
```

**WHY THIS FAILS**: pdf-lib form fields have different classes (PDFTextField, PDFCheckBox, PDFDropdown, PDFRadioGroup, PDFOptionList). Calling `setText()` on a non-text field throws an error. The saver correctly uses `instanceof` checks, but adding new form field handling MUST follow the same pattern.

**CORRECT**:
```javascript
const field = form.getField(fieldName);
if (field instanceof PDFTextField) {
  field.setText(String(value));
} else if (field instanceof PDFCheckBox) {
  value ? field.check() : field.uncheck();
} else if (field instanceof PDFDropdown) {
  field.select(value);
}
// ... handle all field types
```

## Anti-Pattern 8: Not Cleaning Up Cache on Document Close

**WRONG**:
```javascript
function closeDocument(doc) {
  state.documents.splice(index, 1);
  // originalBytesCache still holds the PDF bytes — memory leak
  // _sharedPdfLibDoc still referenced — memory leak
}
```

**WHY THIS FAILS**: Each open document stores raw bytes (~file size), a PDF.js parsed document, and a pdf-lib parsed document. Without cleanup, closing documents does not free memory.

**CORRECT**:
```javascript
function closeDocument(doc) {
  clearCachedPdfBytes(doc.filePath);
  doc._sharedPdfLibDoc = null;
  if (doc.pdfDoc) doc.pdfDoc.destroy();
  state.documents.splice(index, 1);
}
```
