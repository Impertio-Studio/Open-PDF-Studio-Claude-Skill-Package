# Examples — Tauri PDF Filesystem

## Example 1: Opening a PDF File (Complete Sequence)

```javascript
import { readBinaryFile, invoke } from '../core/platform.js';
import { originalBytesCache } from '../pdf/loader.js';

async function openPdf(filePath) {
  // Step 1: Read bytes via Tauri FS plugin
  const typedArray = await readBinaryFile(filePath);

  // Step 2: Clone bytes BEFORE PDF.js consumes them
  // PDF.js transfers the ArrayBuffer to a web worker, detaching the original
  originalBytesCache.set(filePath, typedArray.slice());

  // Step 3: Acquire file lock
  await invoke('lock_file', { path: filePath });

  // Step 4: Pass original (will be detached) to PDF.js
  const pdfDoc = await pdfjsLib.getDocument({ data: typedArray }).promise;

  // Step 5: Parse with pdf-lib in background (for color extraction)
  const pdfLibDoc = await PDFDocument.load(originalBytesCache.get(filePath));

  return { pdfDoc, pdfLibDoc };
}
```

## Example 2: Saving a PDF File (Complete Sequence)

```javascript
import { writeBinaryFile, invoke } from '../core/platform.js';
import { originalBytesCache } from '../pdf/loader.js';

async function savePdf(filePath, annotations, formFieldValues) {
  // Step 1: Load original bytes into pdf-lib
  const existingBytes = originalBytesCache.get(filePath);
  const pdfDocLib = await PDFDocument.load(existingBytes);

  // Step 2: Apply modifications (annotations, form fields, rotations)
  applyAnnotations(pdfDocLib, annotations);
  applyFormFields(pdfDocLib, formFieldValues);

  // Step 3: Generate new PDF bytes
  const newBytes = await pdfDocLib.save();

  // Step 4: Unlock → Write → Re-lock (this exact order is mandatory)
  await invoke('unlock_file', { path: filePath });
  await writeBinaryFile(filePath, new Uint8Array(newBytes));
  await invoke('lock_file', { path: filePath });

  // Step 5: Update cache for next save
  originalBytesCache.set(filePath, new Uint8Array(newBytes));
}
```

## Example 3: Closing a Document (Cleanup)

```javascript
async function closeDocument(filePath) {
  // Step 1: Release file lock
  await invoke('unlock_file', { path: filePath });

  // Step 2: Remove cached bytes
  originalBytesCache.delete(filePath);

  // Step 3: Remove document from state
  // (handled by state management layer)
}
```

## Example 4: Adding a New Rust Command

When adding a new command to `src-tauri/src/lib.rs`:

```rust
// 1. Define the command
#[tauri::command]
fn my_new_command(path: String, value: i32) -> Result<String, String> {
    // Implementation
    Ok("success".to_string())
}

// 2. Register it in the builder (bottom of lib.rs)
tauri::Builder::default()
    .invoke_handler(tauri::generate_handler![
        // ... existing 28 commands ...
        my_new_command,  // Add here
    ])
```

```javascript
// 3. Call from JavaScript via platform.js invoke
const result = await invoke('my_new_command', { path: '/some/path', value: 42 });
```

NEVER add a new Rust command for file read/write when `readBinaryFile`/`writeBinaryFile` already handles it via the FS plugin.

## Example 5: Printing Workflow (Binary via Invoke)

```javascript
// Printing uses invoke instead of FS plugin because the temp path
// is generated server-side
async function printPdf(pdfBytes) {
  // Convert Uint8Array to plain number array for JSON serialization
  const tempPath = await invoke('write_temp_pdf', {
    data: Array.from(pdfBytes)
  });

  await invoke('print_pdf', {
    path: tempPath,
    printer: selectedPrinter
  });
}
```

This is the ONE case where binary data goes through invoke. The `Array.from()` conversion is intentional — Rust receives `Vec<u8>`.

## Example 6: Web Fallback Detection

```javascript
import { isTauri } from '../core/platform.js';

if (isTauri()) {
  // Full desktop capabilities: lock, save in-place, print
  await invoke('lock_file', { path: filePath });
  await writeBinaryFile(filePath, newBytes);
} else {
  // Browser mode: download only, no locking
  const blob = new Blob([newBytes], { type: 'application/pdf' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = fileName;
  a.click();
}
```

ALWAYS check `isTauri()` when adding functionality that depends on Rust commands. NEVER call `invoke()` in web mode — it will throw.
