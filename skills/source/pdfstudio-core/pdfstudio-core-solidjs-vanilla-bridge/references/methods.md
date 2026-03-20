# Methods Reference — SolidJS ↔ Vanilla JS Bridge

## bridge.ts Re-Export Methods

### Dialog Methods
| Method | Source Store | Purpose |
|--------|------------|---------|
| `openDialog(config)` | `dialogStore.js` | Open a modal dialog with specified config |
| `closeDialog()` | `dialogStore.js` | Close the currently open dialog |
| `getDialogs()` | `dialogStore.js` | Get the current dialog state |
| `showMessage(text)` | `dialogStore.js` | Show a toast/status message |

### Ribbon Methods
| Method | Source Store | Purpose |
|--------|------------|---------|
| `switchRibbonTab(tabId)` | `ribbonStore.js` | Switch active ribbon tab |
| `ribbonActiveTab()` | `ribbonStore.js` | Get current active tab (signal getter) |
| `setRibbonActiveTab(tabId)` | `ribbonStore.js` | Set active tab directly |
| `contextualTabsVisible()` | `ribbonStore.js` | Whether contextual tabs are shown |
| `setContextualTabsVisible(bool)` | `ribbonStore.js` | Toggle contextual tabs |
| `getColorPickerValue()` | `ribbonStore.js` | Get selected color from picker |
| `setColorPickerValue(color)` | `ribbonStore.js` | Set color picker value |
| `getLineWidthValue()` | `ribbonStore.js` | Get selected line width |
| `setLineWidthValue(width)` | `ribbonStore.js` | Set line width value |
| `currentTheme()` | `ribbonStore.js` | Get current UI theme |
| `setCurrentTheme(theme)` | `ribbonStore.js` | Set UI theme |

### Properties Panel Methods
| Method | Source Store | Purpose |
|--------|------------|---------|
| `storeShowProperties(annot)` | `propertiesStore.js` | Show properties for an annotation |
| `storeHideProperties()` | `propertiesStore.js` | Hide the properties panel |
| `storeClosePanel()` | `propertiesStore.js` | Close the panel entirely |
| `storeShowMultiSelection(count)` | `propertiesStore.js` | Show multi-selection summary |
| `storeShowTextEditProperties(annot)` | `propertiesStore.js` | Show text-edit-specific properties |
| `populateDocInfo(info)` | `propertiesStore.js` | Populate document info panel |
| `updateAnnotProp(key, value)` | `propertiesStore.js` | Update a single annotation property |
| `propertiesPanelVisible()` | `propertiesStore.js` | Signal: panel visibility state |
| `propertiesPanelCollapsed()` | `propertiesStore.js` | Signal: panel collapsed state |

### Loading Overlay Methods
| Method | Source Store | Purpose |
|--------|------------|---------|
| `loadingVisible()` | `loadingStore.js` | Signal: overlay visibility |
| `setLoadingVisible(bool)` | `loadingStore.js` | Show/hide loading overlay |
| `loadingMessage()` | `loadingStore.js` | Signal: current loading message |
| `setLoadingMessage(text)` | `loadingStore.js` | Set loading message text |

### Context Menu Methods
| Method | Source Store | Purpose |
|--------|------------|---------|
| `showAnnotationMenu(x, y, annot)` | `contextMenuStore.js` | Show context menu for annotation |
| `showMultiAnnotationMenu(x, y)` | `contextMenuStore.js` | Show context menu for multi-selection |
| `showPageMenu(x, y, pageNum)` | `contextMenuStore.js` | Show page-level context menu |
| `showTextSelectionMenu(x, y)` | `contextMenuStore.js` | Show text selection context menu |
| `showBookmarkMenu(x, y, bookmark)` | `contextMenuStore.js` | Show bookmark context menu |
| `showThumbnailMenu(x, y, pageNum)` | `contextMenuStore.js` | Show thumbnail context menu |
| `hideMenu()` | `contextMenuStore.js` | Hide any open context menu |

---

## core/state.ts Methods

### Direct Properties (App-Level)
These are read/written directly on the `state` object:

| Property | Type | Purpose |
|----------|------|---------|
| `state.documents` | `DocumentState[]` | All open documents |
| `state.activeDocumentIndex` | `number` | Index of the active document (-1 = none) |
| `state.currentTool` | `string` | Active tool identifier (e.g., `'hand'`, `'highlight'`) |
| `state.toolOverrides` | `Record<string, any> \| null` | Temporary tool configuration |
| `state.preferences` | `Preferences` | User preferences object |
| `state.shiftKeyPressed` | `boolean` | Whether Shift key is currently held |
| `state.statusMessage` | `string` | Current status bar message |
| `state.modalDialogOpen` | `boolean` | Whether a modal dialog blocks input |

### Delegated Properties (Per-Document)
These proxy to `state.documents[state.activeDocumentIndex].*`:

| Property | Type | Delegates To |
|----------|------|-------------|
| `state.pdfDoc` | `any` | `doc.pdfDoc` |
| `state.currentPage` | `number` | `doc.currentPage` |
| `state.scale` | `number` | `doc.scale` |
| `state.viewMode` | `'single' \| 'continuous'` | `doc.viewMode` |
| `state.currentPdfPath` | `string \| null` | `doc.filePath` |
| `state.annotations` | `Annotation[]` | `doc.annotations` |
| `state.selectedAnnotation` | `Annotation \| null` | `doc.selectedAnnotation` |
| `state.selectedAnnotations` | `Annotation[]` | `doc.selectedAnnotations` |
| `state.bookmarks` | `any[]` | `doc.bookmarks` |
| `state.pageRotations` | `Record<number, number>` | `doc.pageRotations` |
| `state.measureScale` | `MeasureScale \| null` | `doc.measureScale` |

### Special Delegation Behavior
The `selectedAnnotation` setter has side-effect logic:
```typescript
set selectedAnnotation(value) {
  const doc = this.documents[this.activeDocumentIndex];
  if (doc) {
    doc.selectedAnnotation = value;
    if (value) {
      doc.selectedAnnotations = [value];
    } else {
      doc.selectedAnnotations = [];
    }
  }
}
```

---

## Sub-Store Methods

### interactionState (interaction-store.ts)
| Method | Purpose |
|--------|---------|
| `resetDrawing()` | Reset all drawing-related flags |
| `resetDrag()` | Reset dragging/resizing state |
| `resetPan()` | Reset panning state |
| `resetRubberBand()` | Reset rubber-band selection |
| `resetAllInteraction()` | Reset ALL interaction state at once |

### editingState (editing-store.ts)
| Method | Purpose |
|--------|---------|
| `resetTextEditing()` | Clear text editing flags |
| `resetPdfTextEditing()` | Clear PDF text editing flags |
| `resetAllEditing()` | Reset all editing state |

### clipboardState (clipboard-store.ts)
| Method | Purpose |
|--------|---------|
| `clearClipboard()` | Clear clipboard contents |

---

## Selection Helpers (selection-helpers.ts)

Exported from `core/state.ts` as re-exports:

| Function | Purpose |
|----------|---------|
| `clearSelection()` | Deselect all annotations |
| `addToSelection(annot)` | Add annotation to selection |
| `removeFromSelection(annot)` | Remove annotation from selection |
| `isSelected(annot)` | Check if annotation is selected |
| `selectAllOnPage(pageNum)` | Select all annotations on a page |
| `getAnnotationBounds(annot)` | Get bounding box of an annotation |
| `getSelectionBounds()` | Get combined bounds of selection |

## Document Helpers (document-helpers.ts)

| Function | Purpose |
|----------|---------|
| `createDocument(config)` | Create a new DocumentState object |
| `getNextUntitledName()` | Generate next "Untitled-N" name |
