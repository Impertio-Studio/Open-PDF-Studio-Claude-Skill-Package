# Methods Reference — Tauri PDF Filesystem

## platform.js API Methods

### readBinaryFile(path: string): Promise<Uint8Array>

Reads a file from disk via the Tauri FS plugin. Returns raw bytes as `Uint8Array`.

- Location: `js/core/platform.js`
- IPC: Tauri FS plugin (`window.__TAURI__.fs.readFile`)
- Fallback: Browser `FileReader` API
- ALWAYS returns `Uint8Array`, NEVER a string

### writeBinaryFile(path: string, contents: Uint8Array): Promise<void>

Writes bytes to disk via the Tauri FS plugin.

- Location: `js/core/platform.js`
- IPC: Tauri FS plugin (`window.__TAURI__.fs.writeFile`)
- Fallback: Browser `<a download>` (one-way, no in-place save)
- ALWAYS pass `Uint8Array`, NEVER pass a plain array or string

### invoke(cmd: string, args?: object): Promise<any>

Calls a custom Rust command via Tauri IPC.

- Location: `js/core/platform.js`
- IPC: `window.__TAURI__.core.invoke`
- Arguments are JSON-serialized automatically
- Return values are JSON-deserialized automatically
- NEVER use invoke for binary file I/O when the FS plugin is available

## Rust Command Signatures

### lock_file

```rust
#[tauri::command]
fn lock_file(path: String) -> Result<(), String>
```

Opens a file with `FILE_SHARE_READ` on Windows, storing the handle in a global `HashMap`. Other processes can read the file but CANNOT write to it.

### unlock_file

```rust
#[tauri::command]
fn unlock_file(path: String) -> Result<(), String>
```

Removes the file handle from the global `HashMap`, dropping it and releasing the lock. ALWAYS call before writing.

### write_temp_pdf

```rust
#[tauri::command]
fn write_temp_pdf(data: Vec<u8>) -> Result<String, String>
```

Writes PDF bytes to a temp directory and returns the path. Used exclusively for the print workflow. Accepts `Vec<u8>` (from `Array.from(pdfBytes)` on the JS side).

### save_session / load_session

```rust
#[tauri::command]
fn save_session(data: String) -> Result<(), String>
#[tauri::command]
fn load_session() -> Result<String, String>
```

Persists/restores session state (open documents, window position) as JSON to a fixed file path in the app data directory.

### save_preferences / load_preferences

```rust
#[tauri::command]
fn save_preferences(data: String) -> Result<(), String>
#[tauri::command]
fn load_preferences() -> Result<String, String>
```

Persists/restores user preferences as JSON to a fixed file path.

## originalBytesCache

- Type: `Map<string, Uint8Array>`
- Location: `js/pdf/loader.js` (module-level variable)
- Purpose: Stores a clone of the original PDF bytes for each open document
- ALWAYS populated via `.slice()` before PDF.js consumes the buffer
- ALWAYS updated after save with the new bytes
- ALWAYS deleted when a document is closed

## File Lock State

- Type: `Mutex<HashMap<String, File>>` (Rust global static)
- Location: `src-tauri/src/lib.rs`
- Key: Absolute file path (string)
- Value: Open `File` handle with shared-read lock
- NEVER access this directly from JS — ALWAYS use invoke('lock_file') / invoke('unlock_file')
