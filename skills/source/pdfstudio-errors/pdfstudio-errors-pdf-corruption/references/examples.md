# Examples — PDF Corruption Diagnostics

## Example 1: Diagnosing Blank PDF After Save

**Symptom**: User saves a PDF, but the saved file is 0 bytes or shows a blank page.

### Investigation

```javascript
// Step 1: Check if cached bytes exist and are valid
const bytes = getCachedPdfBytes(state.currentPdfPath);
console.log('Cached bytes:', bytes);
console.log('Byte length:', bytes?.byteLength);

// If byteLength is 0, the buffer was detached by PDF.js worker transfer
```

### Root Cause Identification

Check `js/pdf/loader.js` for the `.slice()` call:

```javascript
// CORRECT — clone before PDF.js transfer
originalBytesCache.set(filePath, typedArray.slice());

// BROKEN — buffer will be detached after PDF.js transfers it
originalBytesCache.set(filePath, typedArray);
```

### Fix Verification

After fixing, verify by:
1. Open a PDF
2. Check `getCachedPdfBytes(path).byteLength > 0`
3. Save the PDF
4. Recheck `getCachedPdfBytes(path).byteLength > 0`
5. Open the saved file in another viewer to confirm content is intact

## Example 2: Diagnosing Annotation Position Errors

**Symptom**: Highlights appear 50px below the text they should cover, but only on certain pages.

### Investigation

```javascript
// Step 1: Check the page's CropBox
const pdfDocLib = await PDFDocument.load(bytes);
const page = pdfDocLib.getPages()[pageIndex];
const cropBox = page.getCropBox();
console.log('CropBox:', cropBox);
// If cropBox.y !== 0, the page has a non-zero origin

// Step 2: Check rotation
const rotation = page.getRotation().angle;
console.log('Rotation:', rotation);
// 90/270 degree rotation swaps X/Y axes
```

### Root Cause

Pages with non-standard CropBox origin (`cropBox.y !== 0`) require offset adjustment. The saver uses:

```javascript
const viewTop = cropBox.y + cropBox.height;
const convertY = (canvasY) => viewTop - canvasY;
```

If `cropBox.y` is non-zero and this is not accounted for, annotations shift by that amount.

### Verification

Compare annotation coordinates in-app versus in the saved PDF:
1. Note the annotation's `y` value in `state.annotations`
2. Open the saved PDF in a hex editor or PDF debugger
3. Find the annotation's `/Rect` entry
4. Verify the Y coordinate matches: `cropBox.y + cropBox.height - appY`

## Example 3: Diagnosing Missing Annotations After Save

**Symptom**: User draws 5 rectangle annotations. After save and reopen, only 3 appear.

### Investigation

```javascript
// Step 1: Check which types are in state
const types = state.annotations.map(a => ({ type: a.type, page: a.page }));
console.log('Annotations in state:', types);

// Step 2: Check saver.js type handling
// Search for the annotation type string in the save function
// If the type is not in the dispatch, it will be silently dropped
```

### Root Cause Checklist

1. Is the annotation type handled in `saver.js`? Check the type dispatch section.
2. Is the annotation's page number correct? Off-by-one errors cause annotations to be placed on the wrong page.
3. Is the annotation stripped from `/Annots` but not recreated? Check the strip list matches the write list.

## Example 4: Diagnosing Form Field Value Loss

**Symptom**: User fills in a text field, saves, reopens — the field is empty.

### Investigation

```javascript
// Step 1: Check AnnotationStorage
const storage = getAnnotationStorage();
console.log('Storage size:', storage.size);
// If 0, form-layer is not tracking changes

// Step 2: Check field name mapping
const fieldMap = getAnnotIdToFieldName();
console.log('Field map size:', fieldMap.size);
for (const [id, name] of fieldMap) {
  console.log(`  ${id} → ${name}`);
  const value = storage.getRawValue(id);
  console.log(`    Stored value:`, value);
}
```

### Root Cause

The mapping chain has 3 links — a break at any point causes data loss:

```
PDF.js annotationId → fieldName (via getAnnotIdToFieldName())
                          → pdf-lib field instance (via form.getField(fieldName))
                              → field.setText() / field.check() / field.select()
```

## Example 5: Diagnosing File Lock Errors

**Symptom**: Save fails with "Access denied" or "Failed to write file".

### Investigation

1. Check if another process holds the file (use Windows Resource Monitor or Process Explorer)
2. Check if a previous crash left a stale lock:
   - The Rust lock is tied to the process — if the process died, the OS released it
   - Cloud sync services (OneDrive, Dropbox) may have locked the file
   - Antivirus scanning may temporarily lock the file

### Recovery

```javascript
// The save sequence is: unlock → write → re-lock
// If it fails at write, the file is unlocked but not written
// Retry the save — the file should be unlockable

// If it fails at unlock, the lock may already be released (e.g., after crash)
// The unlock command is idempotent — calling it on an unlocked file is safe
```

## Example 6: Diagnosing Memory Issues with Large PDFs

**Symptom**: App becomes slow after opening a 100MB PDF.

### Memory Breakdown

For a 100MB PDF file:
- `originalBytesCache`: ~100MB (raw bytes clone)
- PDF.js parsed document: ~100-200MB (depending on content complexity)
- pdf-lib parsed document (`_sharedPdfLibDoc`): ~100-200MB

**Total estimated memory per document: 300-500MB**

### Verification

In DevTools (F12):
1. Take a memory snapshot before opening the PDF
2. Open the PDF
3. Take another snapshot
4. Compare heap sizes
5. Check for `Uint8Array` objects in the retained tree

### Mitigation

Close documents that are no longer actively needed. Each `close` should trigger:
- `clearCachedPdfBytes(filePath)`
- Release of `_sharedPdfLibDoc` reference
- PDF.js document destruction (`pdfDoc.destroy()`)
