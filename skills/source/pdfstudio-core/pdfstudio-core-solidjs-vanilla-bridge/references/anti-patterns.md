# Anti-Patterns — SolidJS ↔ Vanilla JS Bridge

## Anti-Pattern 1: Vanilla JS Importing SolidJS Stores Directly

**NEVER** import from `js/solid/stores/*` in vanilla JS code. ALWAYS use `bridge.ts`.

```javascript
// WRONG — vanilla JS importing store directly
import { setVisible } from '../solid/stores/loadingStore.js';
setVisible(true);

// CORRECT — vanilla JS using bridge
import { setLoadingVisible } from '../bridge.js';
setLoadingVisible(true);
```

**Why this breaks things:**
- Store internal names change without warning (e.g., `visible` renamed to `isVisible`)
- Name collisions: multiple stores export `setVisible`, `visible`, etc.
- The bridge provides stable, domain-prefixed names (`setLoadingVisible` vs `setVisible`)
- Bypassing the bridge defeats the decoupling the facade provides

---

## Anti-Pattern 2: Replacing the State Reference

**NEVER** replace the `state` object reference. ALWAYS mutate properties on the existing proxy.

```javascript
// WRONG — replacing the state object breaks all reactive tracking
import { state } from '../core/state.js';
state = { ...state, currentTool: 'highlight' };  // DESTROYS reactivity

// WRONG — Object.assign on the top-level also breaks tracking
Object.assign(state, { currentTool: 'highlight', scale: 2.0 });

// CORRECT — mutate properties directly
state.currentTool = 'highlight';
state.scale = 2.0;
```

**Why this breaks things:** `createMutable` returns a Proxy. Replacing the reference or using `Object.assign` at the top level creates a new plain object that SolidJS cannot track. All reactive UI updates stop working.

---

## Anti-Pattern 3: Creating State Outside createMutable

**NEVER** store UI-relevant state in plain JavaScript variables or module-level `let` bindings.

```javascript
// WRONG — plain variable, invisible to SolidJS reactivity
let isDrawing = false;
let currentPath = [];

export function startDraw(x, y) {
  isDrawing = true;           // SolidJS never sees this
  currentPath.push({ x, y }); // SolidJS never sees this
}

// CORRECT — use a createMutable store
import { interactionState } from '../core/stores/interaction-store.js';

export function startDraw(x, y) {
  interactionState.isDrawing = true;       // Tracked by SolidJS
  interactionState.currentPath = [{ x, y }]; // Tracked by SolidJS
}
```

**Why this breaks things:** SolidJS can only track mutations on `createMutable` proxies or `createSignal` values. Plain variables are invisible to the reactivity system, causing UI to show stale data.

---

## Anti-Pattern 4: Mutating Arrays In-Place Without Reassignment

**NEVER** use `push()`, `splice()`, or `sort()` on mutable state arrays and expect SolidJS to react.

```javascript
// WRONG — in-place mutation may not trigger reactive updates
state.annotations.push(newAnnotation);
state.annotations.splice(index, 1);

// CORRECT — reassign the array to guarantee reactivity
state.annotations = [...state.annotations, newAnnotation];
state.annotations = state.annotations.filter((_, i) => i !== index);
```

**Why this breaks things:** While `createMutable` does deep-proxy arrays, in-place mutations can cause inconsistent tracking depending on how components consume the data. Array reassignment is the ONLY guaranteed way to trigger reactive updates in SolidJS stores.

**Note:** For `createSignal`-based stores (the SolidJS stores in `js/solid/stores/`), you MUST use setter functions. Direct mutation does nothing:

```javascript
// WRONG — signals are immutable getter functions
const [items, setItems] = createSignal([]);
items().push(newItem);  // Does nothing reactively

// CORRECT — use the setter with a new array
setItems([...items(), newItem]);
```

---

## Anti-Pattern 5: Using Bridge Exports in SolidJS Components

**NEVER** import from `bridge.ts` inside SolidJS components. Import stores directly.

```jsx
// WRONG — SolidJS component importing through the bridge
import { loadingVisible, setLoadingVisible } from '../../bridge.js';

function MyComponent() {
  return <Show when={loadingVisible()}>Loading...</Show>;
}

// CORRECT — SolidJS component importing store directly
import { visible, setVisible } from '../stores/loadingStore.js';

function MyComponent() {
  return <Show when={visible()}>Loading...</Show>;
}
```

**Why this is wrong:** The bridge exists for vanilla JS. SolidJS components live in the same reactive ecosystem as the stores. Importing via bridge adds unnecessary indirection and the aliased names (`loadingVisible`) are designed for vanilla JS clarity, not component clarity.

---

## Anti-Pattern 6: Accessing Delegated Properties When No Document Is Open

**NEVER** assume a document exists when reading delegated properties.

```javascript
// WRONG — crashes when no documents are open
const page = state.currentPage;  // Returns 1 (default), not crash — but misleading
state.currentPage = 5;           // Silently does nothing (no active doc)

// CORRECT — check for active document first
if (state.activeDocumentIndex >= 0 && state.documents[state.activeDocumentIndex]) {
  state.currentPage = 5;
}

// ALSO CORRECT — use the delegation's null-safe return
const doc = state.pdfDoc;  // Returns null when no doc open
if (doc) {
  state.currentPage = 5;
}
```

**Why this is dangerous:** The getter/setter delegation returns safe defaults (`null`, `1`, `[]`, `{}`) when no document is active. This means reads silently return defaults and writes silently do nothing. Code that assumes writes succeeded will have bugs.

---

## Anti-Pattern 7: Mixing Old and New State Patterns in the Same Function

**NEVER** read from `state.*` and write to a sub-store (or vice versa) in the same operation.

```javascript
// WRONG — inconsistent: reads from state proxy, writes to sub-store
import { state } from '../core/state.js';
import { interactionState } from '../core/stores/interaction-store.js';

function resetAndCheck() {
  interactionState.isDrawing = false;
  if (state.isDrawing) {  // Reads same value via proxy — works but confusing
    console.log('Still drawing?');
  }
}

// CORRECT — pick one pattern and stick with it
import { interactionState, resetDrawing } from '../core/stores/interaction-store.js';

function resetAndCheck() {
  resetDrawing();
  if (interactionState.isDrawing) {
    console.log('Still drawing?');
  }
}
```

**Why this is confusing:** Mixing patterns makes it unclear which state source is authoritative. New developers cannot tell if `state.isDrawing` and `interactionState.isDrawing` are the same value. Pick one access pattern per file.

---

## Anti-Pattern 8: Exporting Raw Signals Through the Bridge

**NEVER** export raw signal tuples through bridge.ts. ALWAYS export individual getter/setter.

```typescript
// WRONG — exposes SolidJS internals to vanilla JS
export { createSignal } from 'solid-js';
export const loadingSignal = createSignal(false);

// WRONG — exporting the tuple
export { visible } from './solid/stores/loadingStore.js';
// Where visible is: const [visible, setVisible] = createSignal(false);
// This is actually OK because visible is the getter function

// CORRECT — bridge.ts exports named getter and setter separately
export {
  visible as loadingVisible,      // Getter function
  setVisible as setLoadingVisible, // Setter function
} from './solid/stores/loadingStore.js';
```

**Why:** Vanilla JS code should not need to understand SolidJS's `createSignal` tuple pattern. The bridge provides a clean, framework-agnostic API surface.

---

## Anti-Pattern 9: Creating Circular Dependencies Between Layers

**NEVER** create import cycles between SolidJS stores and vanilla JS modules.

```
// WRONG — circular dependency
dialogStore.js → imports → pdf/saver.js → imports → bridge.js → imports → dialogStore.js

// CORRECT — one-way dependency
pdf/saver.js → imports → bridge.js → imports → dialogStore.js
(dialogStore.js NEVER imports from pdf/*)
```

**Rule:** SolidJS stores MUST NOT import from vanilla JS modules that import from `bridge.ts`. The dependency direction is strictly:

```
Vanilla JS → bridge.ts → SolidJS stores → SolidJS primitives (solid-js)
SolidJS components → Vanilla JS modules (direct, no bridge)
```
