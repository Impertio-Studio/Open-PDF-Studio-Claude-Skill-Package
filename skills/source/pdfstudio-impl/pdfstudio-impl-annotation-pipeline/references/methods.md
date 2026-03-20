# Methods Reference — Annotation Pipeline

## Loading Methods

### page.getAnnotations() — PDF.js

Returns raw annotation objects for a single page. Called per-page during loading.

- Location: PDF.js API (called from `js/pdf/loader.js`)
- Returns: Array of annotation objects with `subtype`, `rect`, `color`, `contents`, etc.
- Coordinates: PDF coordinate system (bottom-left origin, points)
- ALWAYS called with default parameters (no filtering)

### annotation-converter.js — convertAnnotations()

Transforms PDF.js annotation objects into the app's internal annotation model.

- Location: `js/pdf/loader/annotation-converter.js`
- Input: PDF.js annotation array + viewport (scale=1) + color map + image map
- Output: Array of app annotation objects
- ALWAYS uses `viewport.convertToViewportPoint()` for coordinate conversion
- ALWAYS uses `viewport.convertToViewportRectangle()` for rect conversion
- Handles type mapping: PDF subtype → app annotation type

### extractAnnotationColors(pageNum, pdfLibDoc) — color-extraction.js

Extracts annotation colors that PDF.js cannot provide (interior color, appearance stream colors).

- Location: `js/pdf/loader/color-extraction.js`
- Input: Page number (0-based) + pdf-lib PDFDocument instance
- Output: `Map<rectKey, { fillColor, strokeColor, opacity }>`
- Rect key: Stringified PDF rect for fuzzy matching (within 8pt tolerance)
- Runs in parallel with PDF.js annotation loading
- If pdf-lib doc is not ready, pages are queued in `doc._pagesNeedingColorUpdate`

### extractStampImagesViaPdfJs(page, annotations) — image-extraction.js

Extracts stamp annotation images by rendering them via PDF.js.

- Location: `js/pdf/loader/image-extraction.js`
- Input: PDF.js page object + annotation array
- Output: `Map<annotIndex, dataURL>` (base64-encoded image)
- Uses PDF.js rendering as a fallback because stamp images are embedded in appearance streams

## Rendering Methods

### redrawAnnotations(canvas, annotations, scale, pageIndex)

Clears and redraws all annotations for a page on the overlay canvas.

- Location: `js/annotations/rendering.js`
- Input: Canvas element + annotation array + zoom scale + page index
- Uses pure Canvas2D API (no PDF library dependency)
- ALWAYS clears the entire canvas before redrawing
- ALWAYS filters annotations by `pageIndex` before drawing
- Scale factor converts app coordinates (scale=1) to canvas pixels

### drawAnnotation(ctx, annot, scale)

Draws a single annotation based on its type.

- Location: `js/annotations/rendering.js` (internal)
- Dispatches to type-specific drawing functions
- Handles: rectangles, highlights, freetext, stamps, ink strokes, arrows, etc.
- ALWAYS applies opacity via `ctx.globalAlpha`
- ALWAYS restores canvas state after drawing (`ctx.save()` / `ctx.restore()`)

## Editing Methods

### tool-dispatcher.js — dispatchEvent(eventType, event)

Routes mouse/touch events to the currently active tool handler.

- Location: `js/tools/tool-dispatcher.js`
- Converts DOM event coordinates to app coordinates (accounting for scroll + zoom)
- Delegates to tool-specific handlers (hand, select, highlight, rectangle, freetext, etc.)
- ALWAYS operates in app coordinate space (unscaled, top-left origin)

### factory.js — createAnnotation(type, pageIndex, rect, options)

Creates a new annotation object with sensible defaults.

- Location: `js/annotations/factory.js`
- Returns: Complete annotation object ready for `state.annotations`
- ALWAYS generates a unique `id`
- ALWAYS sets `pageIndex` for page association
- ALWAYS initializes `rect` as `{ x, y, width, height }` in app coordinates

## Saving Methods

### saver.js — savePDF(filePath)

Orchestrates the complete save pipeline.

- Location: `js/pdf/saver.js`
- Loads original bytes from `originalBytesCache` into pdf-lib
- Strips handled annotation types from each page's /Annots array
- Converts each app annotation to a PDF annotation dict
- Persists form field values from PDF.js AnnotationStorage
- Applies page rotations
- Returns `Uint8Array` of the new PDF

### Coordinate conversion in saver.js

```javascript
const cropBox = page.getCropBox();
const viewLeft = cropBox.x;
const viewTop = cropBox.y + cropBox.height;

const convertX = (canvasX) => canvasX + viewLeft;
const convertY = (canvasY) => viewTop - canvasY;
```

- ALWAYS uses `getCropBox()`, NEVER `getMediaBox()`
- Y-axis flip: `viewTop - canvasY` converts top-left origin to bottom-left origin
- X offset: `canvasX + viewLeft` accounts for CropBox horizontal offset

## State Methods

### state.annotations (getter)

Returns the annotation array for the currently active document.

- Location: `js/core/state.ts`
- Delegates to `state.documents[state.activeDocumentIndex].annotations`
- SolidJS reactive — any mutation triggers UI updates and canvas redraws
- ALWAYS returns an array (empty array if no active document)

### doc._annotationLoadId

Counter for staleness detection during async annotation loading.

- Incremented at the start of each load operation
- ALWAYS checked after every `await` to detect if the document was reloaded
- If `loadId !== doc._annotationLoadId`, the async operation MUST abort
