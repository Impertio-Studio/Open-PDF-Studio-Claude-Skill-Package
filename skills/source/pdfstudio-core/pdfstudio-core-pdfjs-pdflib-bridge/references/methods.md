# Methods Reference — PDF.js / pdf-lib Bridge

## originalBytesCache API (loader.js)

### `getCachedPdfBytes(filePath): Uint8Array | undefined`
Returns the cached raw PDF bytes for a given file path. Used by saver.js to obtain bytes for pdf-lib loading.

- **Parameter**: `filePath` — string key (file path or `__memory__<docId>` for untitled documents)
- **Returns**: `Uint8Array` of raw PDF bytes, or `undefined` if not cached

### `setCachedPdfBytes(filePath, bytes): void`
Stores raw PDF bytes in the cache. Called after initial file read and after every successful save.

- **Parameter**: `filePath` — string key
- **Parameter**: `bytes` — `Uint8Array` (MUST be a `.slice()` clone if the original will be passed to PDF.js)

### `clearCachedPdfBytes(filePath?): void`
Removes cached bytes for a specific file, or clears entire cache if no path given. Called when a document is closed.

---

## PDF.js Methods Used in the Bridge

### `pdfjsLib.getDocument(options): PDFDocumentLoadingTask`
Parses PDF bytes and returns a document proxy. **Transfers the ArrayBuffer to a web worker**, detaching the original.

- **Critical option**: `data` — the `Uint8Array` to parse. This buffer becomes UNUSABLE after the call.
- **Other options**: `cMapUrl`, `cMapPacked`, `standardFontDataUrl`, `isEvalSupported`

### `page.getViewport({ scale }): PageViewport`
Creates a viewport object for coordinate transforms at the given scale.

- **For annotation loading**: ALWAYS use `scale: 1` so annotations are stored in unscaled coordinates
- Returns object with `convertToViewportPoint(pdfX, pdfY)` and `convertToViewportRectangle(rect)`

### `viewport.convertToViewportPoint(pdfX, pdfY): [number, number]`
Converts a PDF coordinate (bottom-left origin, points) to viewport coordinate (top-left origin, scaled pixels).

### `viewport.convertToViewportRectangle(rect): [x1, y1, x2, y2]`
Converts a PDF rectangle `[llx, lly, urx, ury]` to viewport coordinates. Result may need normalization (min/max) because the Y-flip can swap y1/y2.

### `page.getAnnotations(): Promise<Array<AnnotationObject>>`
Returns all annotations on a page as parsed objects. Each has properties like `subtype`, `rect`, `color`, `id`.

**Limitation**: Does NOT expose `IC` (interior color), appearance stream fill colors, or all opacity values.

### `getAnnotationStorage(): AnnotationStorage`
Returns the PDF.js annotation storage that holds user-modified form field values. Each entry is keyed by annotation ID.

- **Method**: `storage.getRawValue(annotId)` — returns `{ value }` or `undefined`

---

## pdf-lib Methods Used in the Bridge

### `PDFDocument.load(bytes, options?): Promise<PDFDocument>`
Parses raw PDF bytes into a pdf-lib document for modification.

- **Parameter**: `bytes` — `Uint8Array` from `originalBytesCache`
- **Option**: `{ ignoreEncryption: true }` — used for shared doc to read encrypted PDFs without password
- Returns a fully mutable PDF document

### `PDFDocument.create(): Promise<PDFDocument>`
Creates a new blank PDF document. Used by `createBlankPDF()`.

### `pdfDoc.getPages(): PDFPage[]`
Returns all pages. Used to iterate during save.

### `page.getCropBox(): { x, y, width, height }`
Returns the page's CropBox (visible area). ALWAYS use this for coordinate transforms, not MediaBox.

- `x`, `y` — origin of CropBox in PDF coordinates
- `width`, `height` — dimensions in points

### `page.getRotation(): { angle: number }`
Returns current page rotation in degrees. Combined with app-applied rotation during save.

### `page.setRotation(degrees(angle)): void`
Sets page rotation. The `degrees()` helper converts a number to the pdf-lib rotation type.

### `pdfDoc.getForm(): PDFForm`
Returns the interactive form (AcroForm). Used to persist form field values.

### `form.getField(fieldName): PDFField`
Returns a form field by name. The field type determines which setter to use:
- `PDFTextField` → `field.setText(value)`
- `PDFCheckBox` → `field.check()` / `field.uncheck()`
- `PDFDropdown` → `field.select(value)`
- `PDFRadioGroup` → `field.select(value)`
- `PDFOptionList` → `field.select(values)`

### `pdfDoc.save(): Promise<Uint8Array>`
Serializes the modified PDF to bytes. These bytes MUST replace the `originalBytesCache` entry.

### `context.obj(dict): PDFRef`
Creates a new PDF dictionary object (annotation dict). Used to build annotation entries in saver.js.

### `context.lookup(ref): PDFObject`
Resolves a PDF reference to its actual object. Used to inspect existing `/Annots` arrays.

---

## Color Extraction Methods (color-extraction.js)

### `extractAnnotationColors(pageNum, pdfLibDoc): Promise<Map<string, ColorData>>`
Extracts annotation colors that PDF.js cannot provide by parsing pdf-lib's representation of the page's annotations.

- **Parameter**: `pageNum` — 1-based page number
- **Parameter**: `pdfLibDoc` — pdf-lib `PDFDocument` instance (the shared one from `_sharedPdfLibDoc`)
- **Returns**: `Map` keyed by rect-string (for fuzzy matching with PDF.js annotations)
- **ColorData**: `{ fillColor, strokeColor, opacity, interiorColor, ... }`

The fuzzy match uses a distance threshold of 8 points to handle PDF.js/pdf-lib rect disagreements caused by border width expansion.

---

## Annotation Converter Methods (annotation-converter.js)

### `convertPdfAnnotation(annot, pageNum, viewport, stampImageMap?, annotColorMap?): Promise<AppAnnotation | null>`
Converts a single PDF.js annotation object to the app's annotation model.

- **Parameter**: `annot` — PDF.js annotation object from `page.getAnnotations()`
- **Parameter**: `pageNum` — 1-based page number
- **Parameter**: `viewport` — PDF.js viewport at scale=1
- **Parameter**: `stampImageMap` — optional map of stamp images (from image-extraction.js)
- **Parameter**: `annotColorMap` — optional map of colors (from color-extraction.js)
- **Returns**: App annotation object or `null` if the annotation type is not handled

---

## Shared pdf-lib Document (loader.js)

### `getSharedPdfLibDoc(doc?): Promise<PDFDocument | null>`
Lazily loads and caches the pdf-lib document for a given document. Uses promise deduplication to avoid double-loading.

- Checks `doc._sharedPdfLibDoc` (cached result)
- Checks `doc._sharedPdfLibDocPromise` (in-flight promise)
- Falls back to `PDFDocument.load(originalBytesCache.get(filePath), { ignoreEncryption: true })`
- Returns `null` if no cached bytes available

This document is used ONLY for color extraction during loading. The saver creates its own pdf-lib document from `originalBytesCache` bytes.
