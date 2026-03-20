# Examples — SolidJS ↔ Vanilla JS Bridge

## Example 1: Vanilla JS Tool Updating UI via Bridge

A vanilla JS tool handler needs to show a loading overlay and then display a success message.

```javascript
// js/tools/some-tool.js (vanilla JS layer)
import { setLoadingVisible, setLoadingMessage, showMessage } from '../bridge.js';
import { state } from '../core/state.js';

export async function performHeavyOperation() {
  setLoadingVisible(true);
  setLoadingMessage('Processing PDF...');

  try {
    // Do PDF work using vanilla JS APIs
    const doc = state.pdfDoc;
    // ... heavy computation ...

    showMessage('Operation completed successfully');
  } finally {
    setLoadingVisible(false);
  }
}
```

**Why this works:** The bridge gives vanilla JS a stable API to trigger SolidJS signal updates. The `setLoadingVisible(true)` call updates a SolidJS signal, which causes the `LoadingOverlay` component to render.

---

## Example 2: SolidJS Component Calling Vanilla JS Directly

A SolidJS button component triggers a PDF save operation. No bridge needed in this direction.

```jsx
// js/solid/components/SaveButton.jsx (SolidJS layer)
import { savePDF } from '../../pdf/saver.js';
import { state } from '../../core/state.js';

export function SaveButton() {
  const handleSave = async () => {
    if (state.pdfDoc) {
      await savePDF();
    }
  };

  return <button onClick={handleSave}>Save</button>;
}
```

**Why no bridge:** SolidJS components can import vanilla JS modules directly. The bridge is ONLY needed in the reverse direction (vanilla → SolidJS stores).

---

## Example 3: Reading and Writing Shared State

Both layers access the central `state` object. Mutations are reactive because `createMutable` wraps the object in a deep proxy.

```javascript
// js/tools/hand-tool.js (vanilla JS)
import { state } from '../core/state.js';

export function switchTool(toolName) {
  state.currentTool = toolName;  // Reactive — SolidJS sees this change
}

export function getCurrentPage() {
  return state.currentPage;  // Reads from active document via delegation
}
```

```jsx
// js/solid/components/Toolbar.jsx (SolidJS)
import { state } from '../../core/state.js';

export function Toolbar() {
  // SolidJS tracks state.currentTool reactively
  return <div class={state.currentTool === 'hand' ? 'active' : ''}>
    Hand Tool
  </div>;
}
```

---

## Example 4: Using Sub-Stores Directly (Preferred for New Code)

New code SHOULD import focused sub-stores rather than going through the `state.*` proxy:

```typescript
// js/tools/draw-tool.ts (new code — import sub-store directly)
import { interactionState, resetDrawing } from '../core/stores/interaction-store.js';

export function startDrawing(x: number, y: number) {
  interactionState.isDrawing = true;
  interactionState.startX = x;
  interactionState.startY = y;
  interactionState.currentPath = [{ x, y }];
}

export function finishDrawing() {
  const path = [...interactionState.currentPath];
  resetDrawing();
  return path;
}
```

**Compared to legacy code** that uses the `state.*` proxy:

```javascript
// js/tools/draw-tool.js (legacy — works but adds indirection)
import { state } from '../core/state.js';

export function startDrawing(x, y) {
  state.isDrawing = true;   // Proxies to interactionState.isDrawing
  state.startX = x;         // Proxies to interactionState.startX
  state.startY = y;         // Proxies to interactionState.startY
}
```

---

## Example 5: Adding a New Bridge Export

Scenario: You created a new SolidJS store for a "comparison view" feature and vanilla JS code needs to activate it.

**Step 1:** Create the SolidJS store:

```javascript
// js/solid/stores/comparisonStore.js
import { createSignal } from 'solid-js';

const [comparisonActive, setComparisonActive] = createSignal(false);
const [comparisonDocPath, setComparisonDocPath] = createSignal(null);

export { comparisonActive, setComparisonActive,
         comparisonDocPath, setComparisonDocPath };
```

**Step 2:** Add exports to bridge.ts under a new domain section:

```typescript
// js/bridge.ts — add at the end, BEFORE any closing content

// ============= COMPARISON VIEW =============
export {
  comparisonActive,
  setComparisonActive,
  comparisonDocPath,
  setComparisonDocPath,
} from './solid/stores/comparisonStore.js';
```

**Step 3:** Use from vanilla JS:

```javascript
// js/pdf/comparison.js
import { setComparisonActive, setComparisonDocPath } from '../bridge.js';

export function startComparison(secondPdfPath) {
  setComparisonDocPath(secondPdfPath);
  setComparisonActive(true);
}
```

---

## Example 6: Panel Data Push Pattern

Vanilla JS panel managers push data into SolidJS panel components via bridge exports. This is the standard pattern for all left-panel content:

```javascript
// js/ui/panels/annotations-panel.js (vanilla JS)
import {
  setAnnotationItems,
  setAnnotationCountText,
  setAnnotationEmptyMessage,
  annotationSortMode,
} from '../../bridge.js';
import { state } from '../../core/state.js';

export function refreshAnnotationPanel() {
  const annotations = state.annotations;

  if (annotations.length === 0) {
    setAnnotationEmptyMessage('No annotations');
    setAnnotationItems([]);
    setAnnotationCountText('0 items');
    return;
  }

  const sorted = sortAnnotations(annotations, annotationSortMode());
  setAnnotationItems(sorted);
  setAnnotationCountText(`${sorted.length} items`);
  setAnnotationEmptyMessage('');
}
```

**Why this pattern:** The vanilla JS layer computes the data, the SolidJS layer renders it. The bridge provides the setter functions that push data into SolidJS signals, triggering reactive UI updates.

---

## Example 7: Context Menu from Canvas Events

Vanilla JS handles canvas mouse events and uses the bridge to show SolidJS-rendered context menus:

```javascript
// js/annotations/interaction.js (vanilla JS)
import { showAnnotationMenu, showPageMenu, hideMenu } from '../bridge.js';
import { state } from '../core/state.js';

export function handleCanvasContextMenu(event, pageNum) {
  event.preventDefault();
  hideMenu();  // Close any existing menu first

  const annot = findAnnotationAtPoint(event.clientX, event.clientY, pageNum);

  if (annot) {
    showAnnotationMenu(event.clientX, event.clientY, annot);
  } else {
    showPageMenu(event.clientX, event.clientY, pageNum);
  }
}
```
