# Anti-Patterns — Tauri PDF Filesystem

## Anti-Pattern 1: Forgetting to Clone Bytes Before PDF.js

```javascript
// WRONG — buffer detachment after PDF.js worker transfer
const bytes = await readBinaryFile(path);
const pdfDoc = await pdfjsLib.getDocument({ data: bytes }).promise;
// bytes.byteLength === 0 now — completely empty!
const saved = await PDFDocument.load(bytes);  // Loads an empty PDF → corruption
```

```javascript
// CORRECT — clone before PDF.js consumes the buffer
const bytes = await readBinaryFile(path);
originalBytesCache.set(path, bytes.slice());  // Clone survives worker transfer
const pdfDoc = await pdfjsLib.getDocument({ data: bytes }).promise;
const saved = await PDFDocument.load(originalBytesCache.get(path));  // Uses the clone
```

**Why**: PDF.js uses `Transferable` objects to send the `ArrayBuffer` to its web worker. Transfer detaches the source buffer, making the original `Uint8Array` zero-length. This is a WebAPI behavior, not a bug.

## Anti-Pattern 2: Writing to a Locked File

```javascript
// WRONG — writing while lock is held
await writeBinaryFile(path, newBytes);  // Fails silently on Windows!
```

```javascript
// CORRECT — unlock first, write, then re-lock
await invoke('unlock_file', { path });
await writeBinaryFile(path, newBytes);
await invoke('lock_file', { path });
```

**Why**: The Rust `File` handle holds an exclusive write lock (via `FILE_SHARE_READ`). Attempting to write from another handle (even within the same process via the FS plugin) fails on Windows. The lock MUST be released before writing.

## Anti-Pattern 3: Using Invoke for Binary File I/O

```javascript
// WRONG — base64 encoding adds ~33% overhead + CPU cost
const base64Data = btoa(String.fromCharCode(...pdfBytes));
await invoke('write_file', { path, data: base64Data });
```

```javascript
// CORRECT — FS plugin transfers Uint8Array directly
await writeBinaryFile(path, pdfBytes);
```

**Why**: The Tauri FS plugin transfers binary data efficiently. Custom invoke serializes everything as JSON, requiring base64 encoding for binary data. For a 10MB PDF, this adds ~3.3MB of overhead and significant CPU time for encoding/decoding.

## Anti-Pattern 4: Forgetting to Re-Lock After Save

```javascript
// WRONG — file left unprotected after save
await invoke('unlock_file', { path });
await writeBinaryFile(path, newBytes);
// No re-lock! External apps can now overwrite the file
```

```javascript
// CORRECT — always re-lock after write
await invoke('unlock_file', { path });
await writeBinaryFile(path, newBytes);
await invoke('lock_file', { path });
```

**Why**: Without re-locking, another application could modify the file while the user continues editing in open-pdf-studio. The next save would overwrite those external changes without warning.

## Anti-Pattern 5: Forgetting to Update originalBytesCache After Save

```javascript
// WRONG — cache still holds old bytes
await writeBinaryFile(path, newBytes);
// originalBytesCache still has the OLD bytes
// Next save will re-apply annotations on top of old content
```

```javascript
// CORRECT — update cache with saved bytes
await writeBinaryFile(path, newBytes);
originalBytesCache.set(path, new Uint8Array(newBytes));
```

**Why**: The save process starts from `originalBytesCache`. If the cache is stale, the next save operation loads outdated bytes, potentially duplicating annotations or losing edits made between saves.

## Anti-Pattern 6: Calling Tauri APIs Without Checking Platform

```javascript
// WRONG — crashes in web/browser mode
await invoke('lock_file', { path });  // invoke is undefined in browser!
```

```javascript
// CORRECT — use platform.js which handles fallbacks
import { invoke, isTauri } from '../core/platform.js';

if (isTauri()) {
  await invoke('lock_file', { path });
}
```

**Why**: open-pdf-studio runs both as a Tauri desktop app and as a web app in the browser. `window.__TAURI__` does not exist in browser mode. ALWAYS use the `platform.js` abstraction layer.

## Anti-Pattern 7: Forgetting to Unlock on Document Close

```javascript
// WRONG — file stays locked after closing the tab
removeDocumentFromState(doc);
// File handle still held in Rust HashMap — other apps cannot write to it
```

```javascript
// CORRECT — unlock before removing from state
await invoke('unlock_file', { path: doc.filePath });
originalBytesCache.delete(doc.filePath);
removeDocumentFromState(doc);
```

**Why**: The Rust `FILE_LOCKS` HashMap holds `File` handles indefinitely. If a document is closed without calling `unlock_file`, the file remains locked until the entire application exits. This blocks other applications from saving to that file.

## Anti-Pattern 8: Adding Duplicate Rust Commands

```javascript
// WRONG — creating a new Rust command for something the FS plugin already does
// In lib.rs: fn read_pdf_file(path: String) -> Result<Vec<u8>, String> { ... }
await invoke('read_pdf_file', { path });
```

```javascript
// CORRECT — use the existing FS plugin
await readBinaryFile(path);
```

**Why**: The Tauri FS plugin already handles file read/write efficiently with direct `Uint8Array` transfer. Adding custom Rust commands for the same operation duplicates functionality, increases the `lib.rs` surface area (already 903 lines), and uses inferior JSON serialization for binary data.
