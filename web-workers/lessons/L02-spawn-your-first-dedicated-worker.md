# Spawn Your First Dedicated Worker
> **Two threads, one page**: spawn a real second thread, hand it the heavy work, and prove the UI never freezes.

**Tier:** Beginner  ·  **Lesson handle:** Move the heavy loop from L01 into a dedicated worker, post the input to it, receive the result via `onmessage`, and observe the spinner keeps spinning throughout.

---

## Intuition

Picture a busy restaurant kitchen. There is one head chef — that is the main thread. Every ticket that comes in — render a frame, respond to a click, run a `setTimeout` callback — goes through the head chef's hands in strict sequence. If a ticket says "hand-roll 10,000 dumplings right now," the chef stops everything else. The dining room grinds to a halt. No new orders get acknowledged, no food gets plated, nothing.

Now imagine you hire a second chef and put them in a separate kitchen at the back of the building. They have their own prep counter, their own tools, and their own copy of the recipe book. You cannot shout across the wall — the two kitchens are soundproofed. The only way to communicate is to write a note, fold it up, and pass it through a slot in the wall. The second chef reads the note, does the work, writes a note back, and pushes it through the slot. Meanwhile, the head chef keeps plating, keeps talking to guests, keeps the dining room running perfectly.

That slot-in-the-wall is `postMessage`. The second chef in the second kitchen is a **dedicated worker**.

The key shift in your mental model: a worker is not a callback, not a promise, not a `setTimeout`. It is a wholly separate JavaScript execution context — its own call stack, its own event loop, its own global object, its own memory heap. When it runs, it genuinely runs in parallel with the main thread on a separate OS thread. That is why the spinner keeps spinning.

---

## What's actually happening

### The Worker constructor

When you write:

```js
const worker = new Worker('./heavy.js');
```

the browser does several things immediately and synchronously from your perspective, but asynchronously under the hood:

1. It creates a new OS-level thread (or picks one from an internal pool, depending on the browser's implementation).
2. It initializes a fresh JavaScript context on that thread — a `DedicatedWorkerGlobalScope` object, not `window`.
3. It fetches and parses `heavy.js` in that new context.
4. It begins running `heavy.js` from the top.

The `Worker()` constructor returns immediately. Your main-thread code continues running on the very next line before any of step 2–4 has finished. This is important: the worker is not ready the instant `new Worker()` returns. You cannot call `worker.postMessage()` and expect it to be processed before the worker script has had a chance to register its `onmessage` handler — but in practice this is safe because both the message queue and the event loop ensure the message waits until the handler is registered. More on that in the pitfalls section.

### The message channel

A dedicated worker and its owning page share an implicit **MessageChannel** — a bidirectional pipe with two ends. You never see the `MessagePort` objects directly; they are wrapped behind the `Worker` object on the main-thread side and behind `self` (the global) on the worker side.

**From the main thread to the worker:**

```js
worker.postMessage(payload);
```

**From the worker back to the main thread:**

```js
// inside the worker script
self.postMessage(result);
```

On each side, incoming messages arrive as `message` events. You subscribe to them with either the property-style handler:

```js
worker.onmessage = (event) => { /* event.data is the payload */ };
```

or the `addEventListener` style:

```js
worker.addEventListener('message', (event) => { ... });
```

Both work. The `addEventListener` form is preferable when you need multiple listeners or want explicit cleanup via `removeEventListener`.

```mermaid
sequenceDiagram
    participant Main as Main thread
    participant Worker as Dedicated worker

    Main->>Worker: new Worker('./worker.js')
    Note over Worker: parses script, registers onmessage
    Main->>Worker: worker.postMessage(payload)
    Note over Worker: runs computation
    Worker->>Main: self.postMessage(result)
    Main->>Worker: worker.terminate()
```

*The two sides never call each other directly — every exchange is a posted message, in order, across the boundary.*

The **data** transferred through `postMessage` is not shared memory. It is serialized using the **structured clone algorithm** — a deep copy richer than JSON (it handles `Date`, `Map`, `Set`, `ArrayBuffer`, and more) but still a copy. Rung 4 of this series covers the performance implications in detail. For now, just know that small payloads cost almost nothing and huge ones can have measurable overhead.

### The worker's global scope

Inside a worker script, `window` does not exist. Attempting to access it throws a `ReferenceError`. The global object is a `DedicatedWorkerGlobalScope`, and you reference it as `self`. The following APIs are available in that scope (non-exhaustive, but representative):

- `self.postMessage()` — send a message back to the owning page
- `self.onmessage` — receive messages from the owning page
- `self.close()` — terminate the worker from the inside
- `fetch()`, `XMLHttpRequest` — network I/O
- `setTimeout`, `setInterval`, `queueMicrotask`
- `console.log` and friends
- `crypto`, `performance`, `indexedDB`
- `WebSockets`
- ES module `import` (in module workers only)
- `importScripts()` (in classic workers only)

What is **not** available: `document`, `window`, `navigator.geolocation` (some `navigator` properties are available, others are not), any DOM API whatsoever. Rung 3 of this series covers this constraint in depth. For now: if it touches the page, it stays on the main thread.

### Classic workers vs. module workers

The `Worker` constructor accepts an optional options object:

```js
// Classic worker (default) — uses importScripts, no ES module syntax
const w1 = new Worker('./worker.js');

// Module worker — supports ES module import/export, no importScripts
const w2 = new Worker('./worker.js', { type: 'module' });
```

**Classic workers** use the older global-script model. You can load additional scripts synchronously using `importScripts('./lib.js')`, which blocks the worker thread until the script is fetched and evaluated. There is no `import`/`export`.

**Module workers** treat the worker script as an ES module. You get `import` statements (including dynamic `import()`), `export`, and proper module scoping. You cannot use `importScripts()` in a module worker — it throws a `TypeError`. Module workers are well-supported in all modern browsers; check MDN for the current compatibility table if you need to support older targets.

For new code in 2026, prefer `{ type: 'module' }` unless you have a specific reason not to.

### Terminating a worker

**From the main thread:**

```js
worker.terminate();
```

This is immediate and brutal. The worker is stopped without any opportunity to finish in-flight work, flush state, or run cleanup code. Queued messages are discarded.

**From inside the worker:**

```js
self.close();
```

This drains the current task to completion and then shuts the worker down. It is slightly more graceful than `terminate()` from the outside, but "graceful" here still means no teardown callbacks — it just lets the current synchronous block finish.

Failing to terminate workers you no longer need is a real resource leak: the OS thread, the JS context, and any memory the worker holds all stay alive.

### Error handling

Unhandled exceptions inside a worker fire an `error` event on the `Worker` object in the main thread:

```js
worker.onerror = (errorEvent) => {
  console.error(errorEvent.message, errorEvent.filename, errorEvent.lineno);
  errorEvent.preventDefault(); // suppress the default console error if desired
};
```

The `ErrorEvent` gives you `message`, `filename`, and `lineno`. Critically, the worker keeps running after an unhandled error unless you explicitly call `worker.terminate()` in the handler. Unhandled promise rejections inside the worker fire `messageerror` or `unhandledrejection` events (browser behavior on the latter varies; test it explicitly if you rely on it).

---

## The workflow (copy this)

This procedure takes the freezing-page demo from Rung 1 and surgically moves the heavy computation into a worker. You will need a local dev server (anything that serves static files over HTTP — `npx serve .` or Vite both work) because workers require the same-origin policy and will not load from `file://` in most browsers.

**Step 1 — Set up the file structure**

```
project/
  index.html
  main.js
  worker.js
```

**Step 2 — Write the worker script (`worker.js`)**

The worker script runs in isolation. Its only job is to listen for a message containing the work input, do the computation, and post the result back.

```js
// worker.js
self.onmessage = function (event) {
  const { limit } = event.data;

  // The heavy synchronous loop — exactly what froze the UI in Rung 1
  let count = 0;
  for (let i = 2; i < limit; i++) {
    let isPrime = true;
    for (let j = 2; j <= Math.sqrt(i); j++) {
      if (i % j === 0) { isPrime = false; break; }
    }
    if (isPrime) count++;
  }

  self.postMessage({ count });
};
```

Nothing else. No DOM access needed. The worker wakes up when a message arrives, does the work, sends the answer, and goes idle.

**Step 3 — Write the main script (`main.js`)**

```js
// main.js

// 1. Spawn the worker once at startup
const worker = new Worker('./worker.js');

// 2. Listen for results coming back from the worker
worker.onmessage = function (event) {
  const { count } = event.data;
  document.getElementById('result').textContent =
    `Found ${count} primes`;
  document.getElementById('status').textContent = 'Done';
};

// 3. Wire up error handling
worker.onerror = function (err) {
  console.error('Worker error:', err.message);
};

// 4. Wire up the button
document.getElementById('run-btn').addEventListener('click', () => {
  document.getElementById('status').textContent = 'Working…';
  document.getElementById('result').textContent = '';
  worker.postMessage({ limit: 5_000_000 });
});
```

**Step 4 — Write the HTML (`index.html`)**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L02 — Dedicated Worker</title>
  <style>
    body { font-family: system-ui; padding: 2rem; }
    .spinner {
      display: inline-block;
      width: 1.2rem; height: 1.2rem;
      border: 3px solid #ccc;
      border-top-color: #333;
      border-radius: 50%;
      animation: spin 0.7s linear infinite;
      vertical-align: middle;
      margin-right: 0.5rem;
    }
    @keyframes spin { to { transform: rotate(360deg); } }
  </style>
</head>
<body>
  <h1>Dedicated Worker Demo</h1>
  <!-- The spinner is always animating — it proves the main thread is free -->
  <p><span class="spinner"></span> Main thread is alive</p>

  <button id="run-btn">Count primes up to 5,000,000</button>
  <p id="status"></p>
  <p id="result"></p>

  <script src="main.js"></script>
</body>
</html>
```

**Step 5 — Run it**

```bash
npx serve .
# open http://localhost:3000
```

Click the button. Watch the spinner. It keeps spinning the entire time the worker is computing. When the result arrives, the page updates. This is the proof.

**Step 6 — Confirm the proof with DevTools**

Open DevTools → Performance tab → record while clicking the button. You will see a second thread lane appear, labeled something like "Worker". The heavy loop appears there as a long orange "Scripting" bar. The main thread lane remains nearly empty during that time. That empty main thread is why the spinner never froze.

---

## Produce the artifact

Below is the minimum viable artifact you should be able to produce from memory by the end of this rung. Fill it in or adapt it to your own compute-heavy function.

### `worker.js` skeleton

```js
// worker.js — runs in DedicatedWorkerGlobalScope, not window

self.onmessage = function (event) {
  // event.data contains whatever main.js passed to worker.postMessage()
  const input = event.data;

  // ---- YOUR COMPUTATION HERE ----
  const result = heavyPureFunction(input);
  // --------------------------------

  // Send the result back; the main thread receives it as event.data
  self.postMessage(result);
};

function heavyPureFunction(input) {
  // No DOM, no window — only pure JS logic and allowed Web APIs
  return input; // replace with real work
}
```

### `main.js` skeleton

```js
// main.js — runs on the main thread

const worker = new Worker('./worker.js');
// For a module worker: new Worker('./worker.js', { type: 'module' })

// Receive results
worker.onmessage = function (event) {
  const result = event.data;
  // update the DOM here
};

// Handle worker errors
worker.onerror = function (errorEvent) {
  console.error('Worker threw:', errorEvent.message);
};

// Trigger work
function runHeavyTask(input) {
  worker.postMessage(input);
}

// When you're done with the worker entirely
function cleanup() {
  worker.terminate();
}
```

### The mental checklist

Before you write any dedicated worker, run through this:

- [ ] Is my computation **pure** enough to run without DOM access? (If not, it stays on the main thread — see Rung 3.)
- [ ] Is the **input** I need to send serializable? (Primitives, plain objects, arrays: yes. DOM nodes, functions, class instances with methods: no — see Rung 4.)
- [ ] Am I **handling errors** on the `worker.onerror` path?
- [ ] Do I have a plan to **terminate** the worker when it is no longer needed (component unmount, page unload, etc.)?

---

## Pitfalls

### Pitfall 1: Accessing `window` inside the worker

**Symptom:** `ReferenceError: window is not defined`

**Cause:** The worker global is `DedicatedWorkerGlobalScope`, not `Window`. `window` literally does not exist.

**Fix:** Use `self` everywhere you would have used `window`. Better yet, just reference globals directly — `fetch(...)`, `setTimeout(...)`, `console.log(...)` all work without any qualifier.

---

### Pitfall 2: Trying to pass functions or DOM nodes via `postMessage`

**Symptom:** `DataCloneError: Failed to execute 'postMessage': <X> could not be cloned.`

**Cause:** `postMessage` uses the structured clone algorithm. Functions, DOM nodes, `Symbol`s, and class instances with prototype methods cannot be cloned.

**Fix:** Send only plain data — primitives, arrays, plain objects, `ArrayBuffer`s, `TypedArray`s, `Map`, `Set`, `Date`, `RegExp`. If you need the worker to run a specific algorithm, put that algorithm inside the worker script rather than passing it as a function.

---

### Pitfall 3: Spawning a new worker on every button click

**Symptom:** You click the button five times and end up with five OS threads, five JS contexts, and eventually a sluggish or crashed tab.

**Cause:** `new Worker('./worker.js')` is called inside the click handler.

**Fix:** Create the worker once at initialization time and reuse it. Only create multiple workers intentionally (see Rung 8: Worker Pools).

```js
// Bad
button.addEventListener('click', () => {
  const w = new Worker('./worker.js'); // new thread every click!
  w.postMessage(input);
});

// Good
const worker = new Worker('./worker.js'); // once at startup
button.addEventListener('click', () => {
  worker.postMessage(input);
});
```

---

### Pitfall 4: Not handling the case where a new message arrives before the last one finishes

**Symptom:** The user clicks the button twice rapidly. Both messages are queued. The worker processes them in order, firing `onmessage` twice. If your UI only expects one response, it gets confused.

**Cause:** Workers do not have built-in request/response correlation. `postMessage` is fire-and-forget.

**Fix (basic):** Disable the button while work is in progress.

```js
worker.onmessage = (event) => {
  runBtn.disabled = false;
  // update UI with event.data
};

runBtn.addEventListener('click', () => {
  runBtn.disabled = true;
  worker.postMessage(input);
});
```

**Fix (robust):** Tag each message with a unique ID and match responses by ID. This pattern is formalized in Rung 7 (Comlink-style RPC).

---

### Pitfall 5: Using `importScripts` in a module worker

**Symptom:** `TypeError: importScripts is not a function` (or similar)

**Cause:** `importScripts()` is only available in classic workers (`type: 'classic'`, the default). Module workers use ES `import` statements instead.

**Fix:** If you need `importScripts`, use a classic worker. If you want ES module `import`, use `{ type: 'module' }` and import normally. Do not mix the two.

---

### Pitfall 6: Loading a worker from a `file://` URL

**Symptom:** Worker fails to load with a security error, or silently does nothing.

**Cause:** Browsers enforce same-origin policy for workers. A `file://` page and a `file://` worker script are treated as cross-origin in many browsers.

**Fix:** Always serve your project from a local HTTP server during development. `npx serve .`, `python -m http.server`, or any dev server (Vite, webpack-dev-server, etc.) will do.

---

### Pitfall 7: Forgetting to call `worker.terminate()` on cleanup

**Symptom:** In a single-page app, navigating away from a route leaves a running worker thread behind. After multiple navigations, you have accumulated several ghost threads.

**Cause:** Workers are not garbage-collected as long as the `Worker` object is reachable and the thread is running. Even if you drop the reference, browsers vary in how aggressively they collect worker threads.

**Fix:** In whatever lifecycle hook represents "this component/page is going away," call `worker.terminate()`.

```js
// React example
useEffect(() => {
  const worker = new Worker('./worker.js');
  worker.onmessage = handleResult;
  return () => worker.terminate(); // cleanup on unmount
}, []);
```

---

### Pitfall 8: Assuming `postMessage` delivery is instant

**Symptom:** You call `worker.postMessage(x)` and on the very next line read a variable that you expect the worker to have updated. It has not.

**Cause:** Message delivery is asynchronous. The worker does not process the message until it finishes its current task and the event loop delivers the message event. There is no shared memory between contexts (unless you use `SharedArrayBuffer`, covered in Rung 9).

**Fix:** All interaction with worker results must happen inside the `onmessage` handler (or a `Promise` / `async/await` wrapper around it). Never poll a shared variable.

---

## Terms used

- **Dedicated worker** — A worker thread owned exclusively by the script that created it. It is the simplest worker type; other types (shared workers, service workers, worklets) are covered in later rungs.

- **`Worker` constructor** — `new Worker(scriptURL, options?)` — creates and starts a dedicated worker thread running `scriptURL`.

- **`DedicatedWorkerGlobalScope`** — The global object inside a dedicated worker, analogous to `window` on the main thread. Referenced as `self`. Does not include any DOM APIs.

- **`postMessage(data)`** — The method used on both sides of the worker channel to send data across the thread boundary. Available as `worker.postMessage()` on the main thread and `self.postMessage()` inside the worker.

- **`onmessage`** — The event handler (or `addEventListener('message', ...)`) that fires when a `message` event arrives. The transmitted data is in `event.data`.

- **Structured clone algorithm** — The serialization mechanism `postMessage` uses internally. Richer than JSON: handles `Date`, `Map`, `Set`, circular references, `ArrayBuffer`, `TypedArray`. Cannot handle functions, DOM nodes, or class instances with prototype methods.

- **Classic worker** — A worker using the default `type: 'classic'` mode. Scripts are imported with `importScripts()`. No ES module syntax.

- **Module worker** — A worker created with `{ type: 'module' }`. The worker script is treated as an ES module; `import`/`export` work normally. `importScripts()` is unavailable.

- **`importScripts(url, ...)`** — Synchronously fetches and evaluates one or more scripts in a classic worker's global scope. Blocks the worker thread until complete.

- **`worker.terminate()`** — Immediately kills the worker thread from the main thread. No cleanup is run on the worker side.

- **`self.close()`** — Shuts the worker down from inside the worker, after the current task completes.

- **`worker.onerror`** — Event handler for uncaught exceptions thrown inside the worker. The handler receives an `ErrorEvent` with `message`, `filename`, and `lineno`.

- **Message event** — The DOM event (type `"message"`) that carries data posted via `postMessage`. The transferred value is in `event.data`.

---

## Going deeper

**Practice variations:**

1. Convert the classic worker to a module worker (`{ type: 'module' }`). Move `heavyPureFunction` into a separate `lib.js` and `import` it from `worker.js`. Observe that the main thread code needs no changes — the interface is identical.

2. Add a second button that calls `worker.terminate()` mid-computation. Notice that `onmessage` never fires. Then try to `postMessage` after termination and handle the resulting error.

3. Open DevTools → Sources → scroll the left panel until you see a "Workers" section. Click into your worker script. Set a breakpoint inside `onmessage`. This is how you debug workers in practice.

**What to read:**
- MDN: [Using Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers) — the authoritative guide, kept up to date.
- MDN: [Worker() constructor](https://developer.mozilla.org/en-US/docs/Web/API/Worker/Worker) — all options, including `{ type: 'module' }` and `{ credentials }`.
- MDN: [DedicatedWorkerGlobalScope](https://developer.mozilla.org/en-US/docs/Web/API/DedicatedWorkerGlobalScope) — the full API surface available inside a worker.
- WHATWG HTML Living Standard, [§ Workers](https://html.spec.whatwg.org/multipage/workers.html) — if you want the spec-level truth about initialization order, event loop, and termination.

**Bridge to Rung 3:**

Now that you can spawn a worker and keep the UI responsive, you have probably wondered: "What if I need the worker to read something from the DOM?" The answer is that it cannot — and that constraint is the entire subject of Rung 3. Next, you will learn exactly which Web APIs survive inside a worker scope, which ones do not, and how to design your data flow so that the main thread owns the DOM while workers own computation. That discipline becomes the architectural spine of everything that follows.
