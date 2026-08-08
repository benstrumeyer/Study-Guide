# The No-DOM Constraint and What Lives in a Worker
> **Compute here, render there**: a worker thread has no access to the DOM — and that constraint is the architectural spine of every multi-threaded web app.

**Tier:** Novice  ·  **Lesson handle:** Split a mixed task into a worker half (pure data transformation, no DOM) and a main-thread half (DOM rendering only), with a one-line justification for each boundary you drew.

---

## Intuition

Imagine a restaurant kitchen. The kitchen is the back of the house: cooks work with raw ingredients, apply heat, and produce finished plates. The dining room is the front of the house: servers carry plates to tables, refill glasses, and respond to guests. A cook does not walk out mid-service to rearrange the silverware on a table. A server does not reach over a hot stove to taste the sauce. The two roles share the same building and the same order-ticket system, but they operate in clearly separated physical spaces with a defined handoff point — the pass.

A Web Worker is the kitchen. The main thread is the dining room. The pass is `postMessage`.

The DOM — `document`, `window`, every `<div>` and `<input>` on the page — lives exclusively in the dining room. No matter how hard you try, a worker cannot reach it. This is not a bug, an oversight, or a temporary limitation. It is a deliberate design decision that keeps the threading model simple: the browser's layout and rendering engine never has to worry about concurrent mutation from a background thread. Only one thread — the main thread — ever touches the document tree.

What the kitchen does have is everything it needs to *work*: network calls, storage, cryptography, timers, binary processing. Anything that produces or transforms data without caring what it looks like on screen is fair game. Only the moment you need to update what the user *sees* do you hand the result back to the main thread for rendering.

That split — compute here, render there — is the single idea this lesson is about. Get it in your bones and every later architectural decision (pools, transferables, RPC layers) becomes obvious.

---

## What's Actually Happening

### The global object switch

When your page script runs, `this` at the top level is `window` — the `Window` object. `Window` inherits from `EventTarget` and mixes in `WindowOrWorkerGlobalScope`, but it also carries a huge set of browsing-context APIs: `document`, `history`, `location` (read-write), `navigator` (full), `screen`, `alert`, `confirm`, `requestAnimationFrame`, `getComputedStyle`, and so on.

When a worker runs, the global object is **not** `Window`. It is a `WorkerGlobalScope` — specifically `DedicatedWorkerGlobalScope` for the kind of worker you spawned in L02. There is no `window` property. There is no `document`. Accessing either throws a `ReferenceError` (or returns `undefined` depending on the engine; do not rely on either behaviour — the point is that nothing useful is there).

`self` inside a worker refers to the `DedicatedWorkerGlobalScope` itself. This mirrors the pattern where `self` and `window` are the same object on the main thread. In a worker, `self` is the right way to refer to the global without knowing which context you're in.

### What the two global scopes share: `WindowOrWorkerGlobalScope`

The spec defines a mixin called `WindowOrWorkerGlobalScope` that both `Window` and `WorkerGlobalScope` implement. Everything on this mixin is available in both contexts. Current members (verify against MDN for the latest list, as this mixin has grown over time):

- `fetch()` — full Fetch API including `Request`, `Response`, `Headers`
- `setTimeout()` / `clearTimeout()` / `setInterval()` / `clearInterval()`
- `queueMicrotask()`
- `atob()` / `btoa()`
- `createImageBitmap()` — decode image data from a `Blob` or `ImageData` without touching the DOM
- `reportError()`
- `structuredClone()` — deep-clone any structured-cloneable value
- `crypto` — the `Crypto` interface: `crypto.randomUUID()`, `crypto.getRandomValues()`, and the full `SubtleCrypto` API (`crypto.subtle.*`) for hashing, signing, encryption, key derivation

Everything on that list works identically in a worker. You do not need to do anything special; it is just there.

### What workers add on top of `WindowOrWorkerGlobalScope`

`WorkerGlobalScope` itself adds:

- `self` — reference to the global scope
- `importScripts(...urls)` — synchronous classic-script loader (use ES module workers or dynamic `import()` instead in modern code; `importScripts` is legacy but still works)
- `location` — a `WorkerLocation` object, read-only, giving you the URL the worker script was loaded from
- `navigator` — a `WorkerNavigator`, a subset of `Navigator`: `userAgent`, `onLine`, `language`, `languages`, `hardwareConcurrency`, `storage` (the Storage API root)
- `onerror`, `onmessage`, `onmessageerror` — the worker's own event handlers
- `postMessage()` / `close()` — the communication and lifecycle methods

`DedicatedWorkerGlobalScope` (the type you get with `new Worker(...)`) adds on top of that:

- `postMessage(data, transfer?)` — the outbound channel to the parent
- `name` — the string name you passed to `new Worker(url, { name: '...' })`
- `onmessage`, `onmessageerror` — inbound channel from parent

### APIs that work in workers

Beyond the globals, the following Web Platform APIs are available to dedicated workers (confirm current browser support on MDN/caniuse for any that matter to you, as support has been steadily expanding):

| Category | APIs |
|---|---|
| Network | `fetch`, `WebSocket`, `XMLHttpRequest` (async only) |
| Storage | `IndexedDB` (full `IDBFactory` via `indexedDB` global), `CacheStorage` (via `caches` global), `StorageManager` (via `navigator.storage`) |
| Encoding | `TextEncoder`, `TextDecoder`, `CompressionStream`, `DecompressionStream` |
| Binary | `ArrayBuffer`, `SharedArrayBuffer` (with COOP/COEP headers), `DataView`, all TypedArrays, `Blob`, `File`, `FileReader` |
| Graphics | `OffscreenCanvas` (Baseline as of late 2025 — widely supported across modern browsers), `ImageBitmap`, `ImageData` |
| Crypto | `SubtleCrypto` (via `crypto.subtle`), `crypto.randomUUID()`, `crypto.getRandomValues()` |
| Compute | `WebAssembly` — compile and instantiate `.wasm` modules, run them at near-native speed |
| Performance | `performance.now()`, `performance.mark()`, `performance.measure()` — timing with sub-millisecond resolution |
| Scheduling | `setTimeout`, `setInterval`, `queueMicrotask`, `requestAnimationFrame` is NOT available (no rendering pipeline) |
| URLs | `URL`, `URLSearchParams` |
| Messaging | `MessageChannel`, `MessagePort`, `BroadcastChannel` |
| Streams | `ReadableStream`, `WritableStream`, `TransformStream` |

### APIs that do NOT work in workers

These are absent because they are inherently tied to the browsing context or the rendering pipeline:

| What's missing | Why |
|---|---|
| `document` | No DOM tree in a worker context |
| `window` | Not the global; `self` is |
| `window.location` (read-write) | Replaced by read-only `WorkerLocation` |
| `navigator` (full) | Replaced by `WorkerNavigator` subset |
| `alert`, `confirm`, `prompt` | Blocking UI; no browsing context |
| `requestAnimationFrame`, `requestIdleCallback` | No rendering pipeline to hook |
| `getComputedStyle`, `getBoundingClientRect` | No layout engine running |
| DOM APIs: `querySelector`, `createElement`, `addEventListener` on elements | No document tree |
| Local Storage / Session Storage | Synchronous; blocked in workers by spec |
| `localStorage`, `sessionStorage` | Same reason — use IndexedDB instead |
| `history`, `screen`, `frameElement`, `parent`, `opener` | Browsing context concepts |

The pattern is clear: anything that requires a layout, a browsing context, or a synchronous I/O shortcut is absent.

### Why the DOM is single-threaded and why that is not going to change

The DOM is a tree of objects with complex invariants. Layout depends on the tree. Style depends on the tree. Event bubbling traverses the tree. If two threads could modify the tree concurrently, the engine would need a mutex around every single operation — every `appendChild`, every attribute write, every style read — and that mutex would serialize those operations anyway, gaining nothing while adding enormous locking complexity. The spec designers decided: one thread owns the tree. Workers exist precisely *because* we accepted that bargain.

This is not a limitation to work around. It is the model. The right response is to design so that workers never need the DOM in the first place.

---

## The Workflow (copy this)

Here is the procedure to follow every time you have a task that mixes computation and rendering:

**1. Write the task out in plain English.**

> "When the user clicks Analyze, read the list of 10,000 numbers, compute the mean, median, mode, and standard deviation, sort the list, find outliers, and update the histogram bars and the summary text in the DOM."

**2. Draw the boundary: which sentences touch the DOM?**

Go through every verb. "Read the list" — the list came from user input, which the main thread already has; this is a data-preparation step. "Compute mean, median, mode, std dev" — pure math, no DOM. "Sort the list" — pure data. "Find outliers" — pure data. "Update the histogram bars" — DOM mutation. "Update the summary text" — DOM mutation.

The boundary falls right before "update."

**3. Define the worker's contract: input data in, result data out.**

The worker takes: a plain `number[]` array.
The worker returns: `{ mean, median, mode, stdDev, sorted, outliers }` — a plain object.

No DOM objects cross the boundary. No `HTMLElement`, no `Event`, no `NodeList`. Just serializable data.

**4. Code the worker as a pure function.**

```js
// stats-worker.js
self.onmessage = function (e) {
  const numbers = e.data; // number[]
  const result = computeStats(numbers);
  self.postMessage(result);
};

function computeStats(arr) {
  const sorted = [...arr].sort((a, b) => a - b);
  const mean = arr.reduce((s, n) => s + n, 0) / arr.length;
  const median = sorted[Math.floor(sorted.length / 2)];
  // ... mode, stdDev, outliers ...
  return { mean, median, sorted /*, ... */ };
}
```

Nothing in `computeStats` touches `document`, `window`, or any DOM API. You could run this function in Node.js, in a test runner, in a service worker, or in a different browser tab's worker. It is completely portable.

**5. Code the main thread as a render-only consumer.**

```js
// main.js
const worker = new Worker('stats-worker.js');

document.getElementById('analyze-btn').addEventListener('click', () => {
  const numbers = getNumbersFromDOM(); // read once, then hand off
  worker.postMessage(numbers);
});

worker.onmessage = function (e) {
  const { mean, median, sorted } = e.data;
  renderHistogram(sorted);          // DOM only
  updateSummaryText(mean, median);  // DOM only
};

function getNumbersFromDOM() {
  // parse input values — DOM read happens here, on main thread
  return Array.from(
    document.querySelectorAll('.data-point'),
    el => parseFloat(el.textContent)
  );
}

function renderHistogram(sorted) {
  // update bar heights — DOM write happens here, on main thread
}
```

The main thread reads the DOM once to extract data, posts the raw data to the worker, receives a plain result, and updates the DOM from that result. It never sends DOM objects into the worker.

**6. Verify the split by asking two questions about every line:**

- "Does this line read or write a DOM node, or call a browser API that requires a browsing context?" → main thread only.
- "Does this line operate purely on data?" → worker-eligible.

If a line does both (e.g., "read a value from an input field and use it in a calculation"), split it: read on the main thread, pass the raw value, calculate in the worker.

```mermaid
flowchart TD
    A["Line of the task"] --> B{"Reads/writes a DOM node,<br/>or calls a browsing-context API?"}
    B -->|Yes| C["Main thread only"]
    B -->|No| D{"Operates purely on data?"}
    D -->|Yes| E["Worker-eligible"]
    D -->|"Does both"| F["Split: read/write on main thread,<br/>pass raw data, compute in worker"]
```

*The boundary-analysis question, applied line by line, is what draws the worker/main-thread split.*

---

## Produce the Artifact

Here is the skeleton for the lesson handle. Fill in the blanks and write a one-line justification for each boundary decision.

```
TASK (plain English):
  _______________________________________________________________

BOUNDARY ANALYSIS:
  Step 1 — [describe]: pure data / DOM-bound? → _______________
  Step 2 — [describe]: pure data / DOM-bound? → _______________
  Step 3 — [describe]: pure data / DOM-bound? → _______________
  Step 4 — [describe]: pure data / DOM-bound? → _______________
  ... (add as many steps as the task has)

WORKER CONTRACT:
  Input:  (type and shape) ______________________________________
  Output: (type and shape) ______________________________________
  Justification: ______________________________________________

MAIN-THREAD CONTRACT:
  Reads from DOM: _____________________________________________
  Writes to DOM:  _____________________________________________
  Justification: ______________________________________________
```

**Worked example — search-and-highlight feature:**

A user types in a search box. The app must search 50,000 document entries for matches (fuzzy, case-insensitive) and highlight the matched terms in a list of rendered items.

```
TASK:
  On input event, search 50 000 entries for query, render matched items
  with highlighted spans.

BOUNDARY ANALYSIS:
  Read query from input field      → DOM-bound (reading .value from <input>)
  Fuzzy-match against data array   → pure data (string ops on plain objects)
  Rank and slice to top 100        → pure data (sort + filter)
  Build highlight spans in DOM     → DOM-bound (createElement, innerHTML)
  Insert spans into list container → DOM-bound (appendChild, DOM mutation)

WORKER CONTRACT:
  Input:  { query: string, entries: { id, text }[] }
  Output: { id: number, text: string, matchRanges: [start, end][] }[]
  Justification: All matching logic is pure string processing — no DOM
                 node is needed to compare strings or compute match ranges.

MAIN-THREAD CONTRACT:
  Reads from DOM: e.target.value from the 'input' event
  Writes to DOM:  clears list container, appends new <li> elements with
                  <mark> spans built from matchRanges
  Justification: Constructing and inserting DOM nodes requires document,
                 which only exists on the main thread.
```

This is the artifact pattern you will apply to every worker you write from here forward. If you cannot fill in the worker contract without mentioning a DOM node, the boundary is in the wrong place.

---

## Pitfalls

### 1. Passing a DOM node into postMessage

```js
// WRONG — throws DataCloneError
const el = document.getElementById('result');
worker.postMessage(el);
```

DOM nodes are not structured-cloneable. The browser will throw `DataCloneError: Failed to execute 'postMessage' on 'Worker': An object could not be cloned.` You cannot send `HTMLElement`, `Event`, `NodeList`, `Window`, `Document`, or any other host object that holds a live reference into the DOM.

**Fix:** Extract the data you actually need before posting.

```js
// RIGHT — send the text content, not the element
worker.postMessage({ text: el.textContent, id: el.dataset.id });
```

### 2. Trying to call document or window inside the worker

```js
// stats-worker.js — WRONG
self.onmessage = function (e) {
  document.getElementById('progress').textContent = '50%'; // ReferenceError
};
```

`document` does not exist. Even `self.document` is `undefined`. The error will be a `ReferenceError: document is not defined` at runtime, not a build-time error — so it will only surface when the message handler actually fires.

**Fix:** Post progress data back to the main thread; let the main thread do the DOM update.

```js
// stats-worker.js — RIGHT
self.onmessage = function (e) {
  // halfway through work...
  self.postMessage({ type: 'progress', pct: 50 });
  // ...finish work...
  self.postMessage({ type: 'result', data: result });
};

// main.js
worker.onmessage = function (e) {
  if (e.data.type === 'progress') {
    document.getElementById('progress').textContent = e.data.pct + '%';
  } else if (e.data.type === 'result') {
    render(e.data.data);
  }
};
```

### 3. Using localStorage in a worker

`localStorage` and `sessionStorage` are synchronous and are explicitly excluded from worker scope. Accessing them inside a worker gives a `ReferenceError`.

**Fix:** Use `IndexedDB` (async, available in workers) or pass the data you need as the initial `postMessage` payload. The Cache API (`caches` global) is also available for storing request/response pairs.

### 4. Sending complex objects that contain unserializable fields

```js
// main.js — WRONG
worker.postMessage({
  config: appConfig,          // plain object — fine
  element: containerEl,       // HTMLElement — DataCloneError
  callback: onComplete,       // Function — DataCloneError
});
```

Functions and DOM nodes both fail structured clone. This error surfaces at the `postMessage` call site, not inside the worker.

**Fix:** Strip the message to serializable primitives and plain objects. Functions never cross the boundary; you will use message types and a dispatch pattern instead (or, later, Comlink-style RPC — covered in L07).

### 5. Trying to use requestAnimationFrame in a worker

```js
// stats-worker.js — WRONG
requestAnimationFrame(() => { /* update something */ }); // ReferenceError
```

`requestAnimationFrame` is a rendering API. It hooks into the browser's paint cycle, which does not exist in a worker. There is no frame pipeline to schedule against.

**Fix:** If you need frame-rate animation driven by worker output, post messages from the worker and call `requestAnimationFrame` on the main thread to apply the updates. For GPU rendering in a worker, use `OffscreenCanvas` with a WebGL or WebGPU context — that is a different, more advanced path covered in L10.

### 6. Assuming synchronous XHR works

Classic XMLHttpRequest supports a `sync: true` mode on the main thread (though it is deprecated there too). In a worker, synchronous XHR is blocked and will throw. Async XHR works, but `fetch` is the modern alternative and should be preferred.

**Fix:** Always use `fetch` or async `XMLHttpRequest` in workers.

### 7. Confusing self.close() with the right cleanup pattern

Inside a dedicated worker, `self.close()` terminates the worker from within. This is appropriate after a one-shot computation. But calling `close()` before the final `postMessage` completes delivery can cause the message to be lost in some edge cases. Post first, then close — or let the main thread call `worker.terminate()` after receiving the result.

```js
// safe pattern for one-shot workers
self.onmessage = function (e) {
  const result = heavyCompute(e.data);
  self.postMessage(result);
  self.close(); // terminate after posting
};
```

### 8. Trying to import browser-environment-assuming libraries

Many npm packages that claim to be "isomorphic" or "universal" quietly call `document.createElement('canvas')` or `window.location` somewhere in their initialization path. If you `import` or `importScripts` such a library in a worker, it crashes with `ReferenceError` on the first DOM access.

**Fix:** Check library source or documentation for explicit worker support. Pure data-processing libraries (parsing, math, compression, crypto) are almost always safe. UI libraries (React, DOM-manipulating utilities, anything with "DOM" in the name) are not.

---

## Terms Used

- **`WorkerGlobalScope`** — the global object inside any worker; replaces `Window`. Has `self`, `location`, `navigator`, `postMessage`, and `close`. Not a browsing context.

- **`DedicatedWorkerGlobalScope`** — the specific `WorkerGlobalScope` subtype you get with `new Worker(url)`. Dedicated means it communicates with exactly one parent context.

- **`WindowOrWorkerGlobalScope`** — a spec mixin implemented by both `Window` and `WorkerGlobalScope`, providing shared APIs: `fetch`, `setTimeout`/`setInterval`, `queueMicrotask`, `atob`/`btoa`, `crypto`, `structuredClone`, `createImageBitmap`, and others. These are the APIs that work identically in both contexts.

- **`self`** — inside a worker, `self` refers to the `DedicatedWorkerGlobalScope`. Analogous to `window` on the main thread, but `window` itself does not exist in the worker.

- **`DataCloneError`** — the error thrown when you attempt to pass a non-structured-cloneable value (DOM node, function, symbol, etc.) through `postMessage`. Named after the Structured Clone Algorithm that validates the message.

- **Browsing context** — the environment that contains a `Document` object: a tab, a frame, an iframe. Workers deliberately have no browsing context, which is why they cannot touch the DOM.

- **`WorkerNavigator`** — the subset of the full `Navigator` interface available in workers. Includes `userAgent`, `onLine`, `language`, `hardwareConcurrency`, and `storage`, but omits everything tied to the page environment (geolocation permissions from context, clipboard, media devices via a user gesture, etc.).

- **`WorkerLocation`** — the read-only counterpart to `window.location` in a worker. Contains URL information about the worker script itself; you cannot navigate with it.

- **`OffscreenCanvas`** — a canvas element that is detached from the DOM, can be transferred to a worker, and rendered to with a WebGL/WebGPU context entirely off the main thread. Reached Baseline (widely supported across modern browsers) as of late 2025.

- **`importScripts()`** — the legacy synchronous script-loader for classic workers. Fetches and executes one or more scripts in the worker's global scope. Superseded by ES module workers (`type: 'module'`) and dynamic `import()` for new code.

- **Pure function (in this context)** — a function that takes data in, produces data out, and touches no external state, no DOM, no network. These are the functions that belong in workers.

- **Compute here, render there** — the architectural discipline: workers own data transformation; the main thread owns all DOM mutation and visual rendering. The handoff is always a plain, serializable data structure.

---

## Going Deeper

**What to read:**
- MDN "Functions and classes available to Web Workers" — the canonical reference for the current full list of worker-accessible APIs. Keep it bookmarked; it is updated as browser support expands.
- MDN "WorkerGlobalScope" — the authoritative property list for what the global object actually contains.
- The HTML Living Standard section on workers — the spec that defines which APIs are included in `WindowOrWorkerGlobalScope` and why.

**What to practice:**
- Take any existing piece of code that computes something and updates the DOM in the same function. Mechanically split it using the boundary analysis template above. Do this three times with three different kinds of tasks (data filtering, sorting, string processing). The reflex should become automatic.
- Write a worker that intentionally tries to access `document` and log the exact error your browser produces. Then fix it. The muscle memory of seeing that error and knowing immediately what it means is worth more than reading about it.

**Bridge to the next rung:**

You now know *what* can cross the worker boundary (data) and *what* cannot (DOM nodes, functions). What you do not yet know is *what it costs* to move that data across. The next lesson — L04, "Structured Clone and the Serialization Toll" — opens the black box of `postMessage` itself: how the Structured Clone Algorithm works, what it can and cannot clone, and how to measure the latency cost of serializing a large payload. You will discover that "pure data" is a necessary condition for offloading to a worker, but not a sufficient one — the data has to be cheap enough to copy for the offloading to be worth it at all.
