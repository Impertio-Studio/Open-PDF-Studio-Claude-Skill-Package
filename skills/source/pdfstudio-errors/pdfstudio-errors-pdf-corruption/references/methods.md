# Methods Reference — PDF Corruption Diagnostics

## Cache Management Functions

### `getCachedPdfBytes(filePath: string): Uint8Array | undefined`

**File**: `js/pdf/loader.js`

Returns the cached raw PDF bytes for a given file path. Returns `undefined` if no bytes are cached.

ALWAYS check the returned `Uint8Array`'s `.byteLength` — a detached buffer returns `byteLength === 0`.

```javascript
const bytes = getCachedPdfBytes(state.currentPdfPath);
if (!bytes || bytes.byteLength === 0) {
  // Cache miss or detached buffer — must re-read from disk
}
```

### `setCachedPdfBytes(filePath: string, bytes: Uint8Array): void`

**File**: `js/pdf/loader.js`

Stores raw PDF bytes in the cache. ALWAYS pass a `.slice()` clone, NEVER a reference to bytes that will be transferred to a web worker.

### `clearCachedPdfBytes(filePath?: string): void`

**File**: `js/pdf/loader.js`

Clears cached bytes. If `filePath` is provided, clears only that entry. If omitted, clears the entire cache.

ALWAYS call this when closing a document to free memory.

## Coordinate Conversion Functions

### `page.getCropBox(): { x, y, width, height }`

**Library**: pdf-lib

Returns the page's CropBox rectangle. ALWAYS use CropBox (not MediaBox) for annotation coordinate conversion. The CropBox defines the visible page area.

### `viewport.convertToViewportPoint(pdfX, pdfY): [viewX, viewY]`

**Library**: PDF.js

Converts PDF coordinates (bottom-left origin, points) to viewport coordinates (top-left origin, scaled pixels). Used during annotation loading.

### `viewport.convertToViewportRectangle(pdfRect): [x1, y1, x2, y2]`

**Library**: PDF.js

Converts a PDF rectangle `[x1, y1, x2, y2]` to viewport coordinates. Used for annotation bounding boxes during loading.

## Save Pipeline Functions

### `savePDF(saveAsPath?: string): Promise<void>`

**File**: `js/pdf/saver.js`

Main save function. Pipeline:
1. Get bytes from `originalBytesCache` (or fallback `__memory__` key for untitled docs)
2. `PDFDocument.load(existingPdfBytes)` via pdf-lib
3. Strip existing handled annotation subtypes from `/Annots` arrays
4. Convert app annotations to PDF annotation dictionaries
5. Persist form field values from `AnnotationStorage`
6. `pdfDocLib.save()` to produce new `Uint8Array`
7. Unlock file, write to disk, re-lock

### `getAnnotationStorage(): AnnotationStorage`

**File**: `js/pdf/form-layer.js`

Returns PDF.js's internal `AnnotationStorage` object containing user-modified form field values.

### `getAnnotIdToFieldName(): Map<string, string>`

**File**: `js/pdf/form-layer.js`

Returns a mapping from PDF.js annotation IDs to pdf-lib form field names. Required for persisting form values across the PDF.js to pdf-lib boundary.

## File Locking Functions

### `lockFile(path: string): Promise<void>`

**File**: `js/core/platform.js` (wraps Tauri invoke)

Acquires a shared-read file lock via Rust. Other processes can read the file but not write to it.

### `unlockFile(path: string): Promise<void>`

**File**: `js/core/platform.js` (wraps Tauri invoke)

Releases the file lock. ALWAYS call before writing, then re-lock after write completes.

## Staleness Check Pattern

### `doc._annotationLoadId`

**File**: `js/pdf/loader.js`

Counter incremented each time annotation loading starts. After every `await`, check:

```javascript
if (loadId !== doc._annotationLoadId) return;  // Document was reloaded, abort
```

### `isClosed()`

**File**: `js/pdf/loader.js`

Closure that checks if the document is still in the documents array:

```javascript
const isClosed = () => !state.documents.includes(doc);
```

ALWAYS check both `isClosed()` and `loadId` after every `await` in async annotation pipelines.

## Color Extraction

### `extractAnnotationColors(pageNum, pdfLibDoc): Map<string, object>`

**File**: `js/pdf/loader/color-extraction.js`

Uses pdf-lib to extract annotation colors that PDF.js does not expose (interior color, appearance stream colors). Returns a `Map` keyed by rect string.

ALWAYS wait for `_sharedPdfLibDoc` to be ready before calling. If not ready, queue the page in `doc._pagesNeedingColorUpdate`.
