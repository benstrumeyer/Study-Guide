# Architecting the Multi-Context App
> **The capstone**: Place every workload in the right execution context, defend every boundary against the cost model, and own the debugging and degradation story end-to-end.

**Tier:** Master  ·  **Lesson handle:** Produce an architecture decision record (ADR) for a non-trivial app that places each workload in the correct context, justifies every boundary against the serialization/coordination cost model, and includes a debugging-and-degradation plan — defensible to a skeptical staff engineer.

---

## Intuition

Think of a busy professional kitchen. There is one pass — the single counter where plated dishes leave the kitchen for the dining room. Nothing enters the dining room except through the pass. The head chef stands at the pass. If the head chef also peeled every potato, broke down every fish, and washed every pan, the pass would back up and diners would wait.

The kitchen's solution is specialization with clear handoff boundaries: prep cooks own the prep station, the grill cook owns the grill, the pastry section operates on its own schedule. Communication between stations is tight and intentional — a ticket, a plate, a verbal call. Nobody shouts raw ingredients across the kitchen; every handoff is a finished unit.

Your browser app is this kitchen. The **main thread** is the head chef at the pass: it alone can touch the DOM and respond to user input, and every millisecond it spends on anything else is a millisecond the diner waits. All the other execution contexts — dedicated workers, shared workers, service workers, worklets, OffscreenCanvas render loops — are the stations. They exist for one reason: to keep the pass clear.

The question this lesson answers is not "should I use workers?" You already know the answer is sometimes. The question is: **given a specific workload in a specific app, which context is correct, what does the handoff cost, and how do I defend that choice when the system breaks?**

---

## What's Actually Happening

### The Full Taxonomy

Before you can architect anything, you need the precise semantics of every available context. They are not interchangeable.

#### Dedicated Worker

Created with `new Worker(url)`. One-to-one with the browsing context that spawned it. Lives and dies with that context. Has its own event loop and its own global (`DedicatedWorkerGlobalScope`). Communicates via `postMessage`/`onmessage`. No DOM access.

This is your general-purpose compute offload tool. When you have a calculation that is clearly CPU-bound and self-contained, this is the first thing you reach for. The entire lesson arc from L2 through L8 has been building toward using this correctly.

#### Shared Worker

Created with `new SharedWorker(url)`. Any page on the same origin (same scheme, host, and port) that constructs a `SharedWorker` with the same URL gets a handle to the *same* worker instance. Communication happens through `MessagePort` objects exposed via the `onconnect` event inside the worker.

The key distinction: a shared worker owns state that outlives any individual tab. If you close the last connected tab, the shared worker is eventually terminated. If a second tab opens and connects, it joins the existing worker. This makes it the right tool for cross-tab coordination — a shared cache, a live collaboration cursor store, a background sync engine — not for raw compute offload.

```js
// shared-worker.js
const clients = new Set();

self.onconnect = (e) => {
  const port = e.ports[0];
  clients.add(port);
  port.onmessage = (msg) => {
    // fan out to all connected tabs
    for (const c of clients) c.postMessage(msg.data);
  };
  port.start();
};
```

```js
// page.js
const sw = new SharedWorker('./shared-worker.js');
sw.port.onmessage = (e) => console.log('broadcast:', e.data);
sw.port.start();
sw.port.postMessage({ type: 'hello' });
```

Note `port.start()` is required when using `onmessage` as a property (vs. `addEventListener`). Forgetting this is a classic silent failure.

#### Service Worker

Created via `navigator.serviceWorker.register(url)`. This is **not a compute offload tool**. A service worker is a network proxy that sits between your app and the network. It intercepts `fetch` events, can serve responses from a cache, enables offline support, and receives push notifications. It operates independently of any open tab — it can be woken up by the browser to handle a push even when no tab is open.

Service workers have a complex lifecycle: installing, waiting, activating, and idle states with automatic termination when idle. They cannot be relied upon to hold in-memory state across activations. Every time a service worker handler fires, you must assume it is a fresh start (or recover state from IndexedDB/Cache API).

The critical mistake to avoid: treating a service worker as a background compute thread. It is not. Its execution budget is limited, it can be terminated at any time, and its global scope is thrown away when idle. Use it for network strategy and push — nothing else.

#### Worklets

Worklets are tiny, specialized, tightly-sandboxed execution contexts that hook into specific rendering pipeline stages. They are not general-purpose. You cannot `postMessage` arbitrarily to them. The browser controls their lifecycle completely.

The current worklets:

- **Paint Worklet** (`CSS.paintWorklet.addModule(url)`): Runs your custom paint function during the paint phase of the rendering pipeline. Your code receives a `PaintRenderingContext2D` and must draw synchronously. You cannot read the DOM. Browser support: widely available in Chromium-based browsers as of 2023; Firefox and Safari support is limited as of this writing — check current compatibility tables before shipping.

- **Audio Worklet** (`AudioContext.audioWorklet.addModule(url)`): Runs audio processing on the audio rendering thread (a real-time thread). Your `process()` method receives and returns `Float32Array` buffers. Missing a deadline causes an audio glitch. This thread has stricter rules than any other context: no allocation in the hot path, no blocking calls, no large data copies.

- **Animation Worklet** (`CSS.animationWorklet.addModule(url)`, part of the Houdini suite): Runs animation logic off the main thread in sync with the compositor. Intended for scroll-linked animations that should not stutter even when the main thread is busy. Still experimental in many browsers as of this writing.

- **Layout Worklet**: Lets you define custom CSS layout algorithms. Still experimental in most browsers.

The practical upshot: Paint Worklet and Audio Worklet are production-viable today in Chromium-based environments. Animation and Layout Worklets are for progressive enhancement only. All worklets share one critical property: you adapt to their constraints, not the other way around.

#### OffscreenCanvas

`OffscreenCanvas` is not a worker type — it is a transferable object that can be used inside any worker context. It gives a worker a canvas rendering surface that is completely decoupled from the main-thread DOM.

There are two paths to an `OffscreenCanvas`:

1. **Direct construction** in a worker: `new OffscreenCanvas(width, height)`. Useful for image processing or generating image bitmaps, but the result is not displayed on screen until you transfer it back.

2. **Transferring control from an on-screen canvas**: Call `canvas.transferControlToOffscreen()` on a main-thread `<canvas>` element. This returns an `OffscreenCanvas` that, when transferred to a worker, gives that worker exclusive rendering control. The on-screen canvas now mirrors whatever the worker draws to it. **Once you transfer control, the main thread can no longer touch that canvas directly.**

```js
// main.js
const canvas = document.getElementById('game');
const offscreen = canvas.transferControlToOffscreen();
const worker = new Worker('./render-worker.js');
worker.postMessage({ canvas: offscreen }, [offscreen]); // transfer, not copy

// render-worker.js
let ctx;
self.onmessage = (e) => {
  if (e.data.canvas) {
    ctx = e.data.canvas.getContext('2d');
    requestAnimationFrame(renderLoop); // rAF is available in workers
  }
};

function renderLoop(ts) {
  ctx.clearRect(0, 0, ctx.canvas.width, ctx.canvas.height);
  // draw scene...
  requestAnimationFrame(renderLoop);
}
```

Browser support nuance: `OffscreenCanvas` with WebGL and WebGL2 contexts has been "Baseline Widely Available" since March 2023. The 2D context (`getContext('2d')`) has broad support in Chrome and Firefox but check current tables for Safari and other browsers before shipping.

---

### The Coordination Cost Model, Revisited

Every context boundary has a cost. By this point in the curriculum you have internalized the serialization toll (L4), the zero-copy path via transferables (L5), and the shared memory model (L9). At the architectural level, these costs compose:

| Crossing | Mechanism | Cost profile |
|---|---|---|
| Main → Dedicated Worker | postMessage + structured clone | O(data size), per-call overhead |
| Main → Dedicated Worker (binary) | postMessage + transfer | O(1) for the transfer; you lose the reference |
| Any → SharedArrayBuffer | Read/write directly | O(1) always; requires Atomics for safety; requires cross-origin isolation headers |
| Main → Service Worker | fetch interception | Network-path latency; no direct postMessage for compute |
| Main → Paint Worklet | CSS custom property | Single float or string per property per paint call |
| Main → Audio Worklet | AudioParam + MessageChannel | AudioParam is lock-free; MessageChannel for non-real-time config |
| Main → OffscreenCanvas Worker | transfer once, then zero-copy render | Transfer cost once; ongoing draws stay off-thread |

The architectural principle this implies: **minimize message frequency, maximize work per message**. A worker that receives one message, computes for 200ms, and sends one response is a win. A worker that exchanges a message every animation frame to perform 1ms of computation is overhead, not savings.

---

### Cross-Origin Isolation

`SharedArrayBuffer` and high-precision timing require the page to be cross-origin isolated. This means the server must send:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

(or `credentialless` as an alternative COEP value). When these headers are present, `self.crossOriginIsolated` is `true`. Without them, constructing a `SharedArrayBuffer` throws. This is not a configuration detail — it is a hard deployment gate. If your architecture depends on shared memory, you must own the deployment environment or negotiate headers with the infrastructure team before any code is written.

---

## The Workflow (copy this)

This is the process for making a defensible threading architecture decision. Run it for every non-trivial app you build.

**1. Enumerate workloads.**
Write a flat list of every computation, render operation, or I/O action the app performs. Be specific: "parse 50KB JSON response," "run per-frame particle simulation," "play generative audio," "cache API responses for offline use," "synchronize cursor positions across tabs."

**2. Classify each workload on two axes: compute duration vs. serialization cost.**
For each item: how long does the computation take on the main thread (profile it, do not guess), and how large is the data that needs to cross a context boundary to do it or to return a result?
- Short compute + small data → keep on main thread (scheduling APIs like `scheduler.postTask` if needed)
- Long compute + small data → dedicated worker (clear win)
- Long compute + large binary data → dedicated worker + transferables
- Long compute + large shared binary, high coordination → SharedArrayBuffer + Atomics (requires cross-origin isolation)
- Cross-tab shared state → shared worker
- Network strategy, offline, push → service worker
- Per-frame render → OffscreenCanvas in a dedicated worker
- Per-frame CSS paint → Paint Worklet
- Audio processing → Audio Worklet

**3. Draw context boundaries explicitly.**
Sketch the contexts as boxes (main thread, worker A, worker B, service worker, audio worklet) and the messages as labeled arrows. Label each arrow with: payload shape, payload size, frequency (per-frame? per-user-action? once at startup?).

**4. Apply the cost model to each arrow.**
For high-frequency arrows, calculate whether the serialization cost is less than the compute savings. If it is not, the boundary should be eliminated or the work should be batched.

**5. Identify cross-origin isolation requirements.**
If any workload needs `SharedArrayBuffer`, flag this as a deployment prerequisite. Verify the deployment environment can send the required headers. If it cannot (e.g., a third-party CDN with no header control), the shared-memory design is blocked and you must fall back to transferables.

**6. Design the degradation path.**
For each context, ask: what does the app do if this context is unavailable? Feature-detect; fall back to main-thread equivalents; do not crash.

**7. Write the ADR.**
Document: the workload, the chosen context, the rejected alternatives, the cost justification, and the degradation plan. This is the artifact that makes your architecture defensible.

---

## Produce the Artifact

Below is a filled ADR template for a realistic app: a **real-time collaborative map annotation tool** that lets multiple browser tabs on the same machine annotate a shared map, renders thousands of marker overlays, plays subtle audio cues on user actions, and works offline.

---

### Architecture Decision Record: Threading Model — Map Annotation Tool

**Date:** 2026-06-13  
**Status:** Proposed  
**Author:** [your name]

---

#### Context

The app renders a zoomable map canvas with up to 10,000 annotation markers, supports real-time cursor-sharing across tabs open to the same session, plays short audio cues (ping) on new annotations, caches tile assets for offline use, and applies a custom "heat signature" CSS gradient to selected markers.

A frame budget analysis shows:
- Marker layout and clustering: ~40ms on mid-range hardware for 10,000 markers
- Serialized marker dataset (positions + metadata): ~800KB JSON, ~200KB as a typed Float32Array (positions only)
- Audio: short beep, generative, no file I/O
- Cursor positions: 2 floats per client, ~10 clients max, ~10 updates/second per client

---

#### Decision: Context Assignments

**1. Marker clustering and layout → Dedicated Worker (pool of 2)**

*Rationale:* 40ms on the main thread is an unacceptable jank event. The input is a Float32Array of positions (~200KB). We transfer it to the worker (zero-copy, O(1)), the worker runs the clustering algorithm, returns a smaller Float32Array of cluster centroids (~10KB), which we structured-clone back. Net: 40ms of compute moves off-thread; the serialization round-trip is O(output size), which is cheap. A pool of 2 workers allows overlap when the user pans the map rapidly.

*Rejected alternatives:*
- SharedArrayBuffer for positions: Cross-origin isolation required; our CDN-hosted deployment cannot set COOP/COEP headers. The transferable path is sufficient because clustering is a one-shot transformation, not a high-frequency read-modify-write loop.
- Main thread with `scheduler.postTask`: 40ms is too long to chunk usefully in a single frame budget.

*Degradation:* If `Worker` is unavailable (unusual but theoretically possible in locked-down environments), fall back to synchronous clustering gated behind a `requestIdleCallback` chunk loop. The UI will exhibit minor jank but remain functional.

**2. Render loop → OffscreenCanvas in a Dedicated Worker**

*Rationale:* The map canvas is a `<canvas>` element. At 10,000 markers, rendering on the main thread costs ~8ms per frame. We call `canvas.transferControlToOffscreen()` and pass the result to a render worker. The worker owns the render loop using `requestAnimationFrame`. Main-thread frame budget drops by ~8ms; user input and DOM updates are no longer blocked by marker rendering.

*Transfer protocol:* Cluster centroids from the clustering worker are passed directly to the render worker via a `MessageChannel` port established at startup, bypassing the main thread entirely (L5 pattern). The main thread sends only viewport transform updates (a 6-float matrix, ~48 bytes) on scroll/zoom events.

*Rejected alternatives:*
- WebGL in OffscreenCanvas: Would give better rendering performance but adds shader compilation complexity. The 2D context is sufficient for the current marker count; WebGL is noted as a future upgrade path.

*Compatibility note:* OffscreenCanvas 2D context is available in Chrome and Firefox. For Safari users (check current support tables before shipping), we detect `'transferControlToOffscreen' in HTMLCanvasElement.prototype` and fall back to a main-thread canvas render loop.

```js
// feature detection
if ('transferControlToOffscreen' in HTMLCanvasElement.prototype) {
  const offscreen = canvas.transferControlToOffscreen();
  renderWorker.postMessage({ canvas: offscreen }, [offscreen]);
} else {
  // fallback: main-thread rAF loop
  startMainThreadRenderLoop(canvas);
}
```

**3. Cross-tab cursor sharing → Shared Worker**

*Rationale:* Cursor positions must be visible across all tabs open to the same session. A dedicated worker per tab cannot see other tabs. A shared worker maintains a single registry of connected ports; when tab A sends its cursor position, the shared worker fans the message out to all other connected tabs.

*Message shape:* `{ tabId, x, y }` — 3 numbers, ~40 bytes. Frequency: up to 100 msgs/sec across all tabs. Structured clone cost is negligible at this size.

*Rejected alternatives:*
- BroadcastChannel: Simpler API, but does not allow centralized state (e.g., authoritative list of connected clients). Shared worker is slightly more complex but gives us a single authoritative connection registry.
- Service worker: Wrong tool; service workers are for network proxy, not in-memory shared state. State would be lost on every activation cycle.

*Degradation:* If `SharedWorker` is unavailable (notably, SharedWorker is not available in all worker contexts and has historically had Safari limitations — verify current support), fall back to `BroadcastChannel`, which loses the authoritative registry but preserves cursor visibility.

```js
function connectCursorSync() {
  if ('SharedWorker' in self) {
    const sw = new SharedWorker('./cursor-worker.js');
    sw.port.start();
    return sw.port;
  } else if ('BroadcastChannel' in self) {
    // BroadcastChannel fallback: no registry, just pub/sub
    return new BroadcastChannelAdapter(new BroadcastChannel('cursors'));
  }
  return null; // cursors simply not shown; non-critical feature
}
```

**4. Tile caching and offline → Service Worker**

*Rationale:* Map tiles are large, cacheable, and fetched over the network. A service worker intercepts fetch events for the tile CDN, serves cached tiles when offline, and pre-caches tiles for the current viewport on first load. This is the exact purpose service workers were designed for.

*Important constraint:* The service worker does NOT hold in-memory tile data between activations. All persistent state lives in the Cache API. The service worker's `fetch` handler is a pure cache-first or network-first strategy function.

*Rejected alternatives:*
- Dedicated worker with custom fetch + IndexedDB: More complex, no access to the fetch interception lifecycle, does not enable offline PWA installation.

**5. Audio cues → Audio Worklet**

*Rationale:* The "new annotation" ping is a 200ms generative beep (sine wave). Synthesizing it in the audio worklet avoids the main thread and avoids loading an audio file. The `AudioWorkletProcessor` generates the tone sample-by-sample on the audio render thread, which is real-time and cannot be interrupted.

*Real-time constraint:* The worklet `process()` method allocates nothing. Frequency and envelope parameters are passed via `AudioParam` (which is thread-safe and sample-accurate) rather than `postMessage`.

*Degradation:* If `AudioWorklet` is unavailable, fall back to a pre-generated `AudioBuffer` played via `AudioBufferSourceNode`. If `AudioContext` is unavailable, the ping is silently suppressed.

**6. Heat signature marker style → Paint Worklet**

*Rationale:* Selected markers display a radial heat-gradient that updates smoothly with selection state. Implementing this as a CSS custom paint worklet means the browser can repaint markers during paint phase without any JavaScript on the main thread per repaint. The worklet reads a single `--heat-value` CSS custom property (0–1 float) and produces the gradient.

*Browser support caveat:* Paint Worklet is available in Chromium-based browsers. For Firefox and Safari, the `CSS.paintWorklet` property may not exist. Feature-detect and fall back to a static CSS gradient via a CSS class swap.

```js
if ('paintWorklet' in CSS) {
  CSS.paintWorklet.addModule('./heat-painter.js');
} else {
  document.documentElement.classList.add('no-paint-worklet');
}
```

---

#### Cost Summary Table

| Workload | Context | Boundary crossing | Frequency | Justification |
|---|---|---|---|---|
| Marker clustering | Dedicated worker pool | transferable Float32Array in, clone Float32Array out | On pan/zoom (~2/sec) | 40ms compute >> ~1ms transfer |
| Map rendering | OffscreenCanvas worker | MessageChannel (centroids), postMessage (transform) | 60fps (render), ~10/sec (transform) | 8ms/frame render fully off-thread |
| Cursor sync | Shared worker | postMessage (3 floats) | ~100/sec total | Requires cross-tab state; 40B msg cost negligible |
| Tile caching | Service worker | Fetch interception | Per tile load | Network proxy, no compute |
| Audio ping | Audio worklet | AudioParam | Per annotation | Real-time; main thread must not be involved |
| Marker CSS style | Paint worklet | CSS custom property | Per repaint | Render pipeline hook; no JS per repaint |

---

#### Debugging and Degradation Plan

*(See full section below.)*

---

## Pitfalls

### 1. Using a Service Worker for Compute

**Mistake:** Spinning up a service worker to run a background calculation, reasoning that it "runs in the background."

**Reality:** A service worker's execution budget is strictly bounded. The browser can terminate it after a short idle period (the exact duration varies by browser and context, but you cannot assume it stays alive). Any computation that is not tied to a `fetch`, `push`, or `sync` event will be interrupted. In-memory state is lost. Use a dedicated worker for compute.

### 2. Forgetting `port.start()` in a Shared Worker

**Mistake:** Setting `port.onmessage` but never calling `port.start()`. Messages queue silently and never arrive.

**Fix:** Always call `port.start()` after assigning the `onmessage` handler when using the property form, or use `port.addEventListener('message', handler)` which calls `start()` implicitly.

### 3. Calling `postMessage` to a Worklet

**Mistake:** Treating a paint worklet or audio worklet like a dedicated worker and trying to send messages to it directly.

**Reality:** Paint worklets do not have a message channel at all. Audio worklets have a message port on `AudioWorkletNode.port`, but this is for non-real-time configuration — do not send data on every `process()` call. Use `AudioParam` for sample-accurate, real-time parameter changes.

### 4. Touching the Main-Thread Canvas After `transferControlToOffscreen()`

**Mistake:** Transferring canvas control to a worker and then trying to call `ctx.drawImage()` or resize the canvas from the main thread.

**Reality:** After transfer, the main thread loses all rendering access to that canvas. Any attempt to get a 2D context or call drawing methods will throw. Width and height changes on the `<canvas>` element may or may not propagate, depending on the browser. All rendering must go through the worker. If you need to resize, send a message to the worker.

### 5. Ignoring the Cross-Origin Isolation Deployment Gate for `SharedArrayBuffer`

**Mistake:** Designing an architecture around `SharedArrayBuffer` and discovering during deployment that the CDN/reverse-proxy cannot set `COOP: same-origin` and `COEP: require-corp`.

**Fix:** Verify the deployment environment can send those headers *before* writing any SAB-dependent code. If not, redesign around transferables or a different coordination strategy. See L9 for the full picture.

### 6. Structuring Messages at Per-Frame Frequency with Large Payloads

**Mistake:** Sending a new serialized snapshot of the entire scene graph to the render worker every animation frame.

**Fix:** Send the delta, not the snapshot. Or, better, use a SharedArrayBuffer for the high-frequency mutable state (requires cross-origin isolation) and postMessage only for structural changes. Alternatively, rearchitect so the render worker owns the scene state and the main thread sends only user-input events.

### 7. Not Testing Degradation Paths

**Mistake:** Implementing feature detection but never actually running the fallback path.

**Fix:** During development, artificially disable each context to exercise the fallback. For workers: `delete Worker; delete SharedWorker`. For OffscreenCanvas: `delete HTMLCanvasElement.prototype.transferControlToOffscreen`. These destructive hacks are for dev/test only — never ship them.

### 8. Assuming Shared Workers Work in All Contexts

**Mistake:** Shipping shared worker code without checking browser support. SharedWorker is not available in some mobile browsers and has had historical gaps in Safari. Verify current compatibility data before relying on it.

---

## Debugging Across Contexts

Multi-context apps are harder to debug than single-threaded ones because the standard DevTools console and breakpoint experience is scoped to a single execution context. Here is the systematic approach.

### Per-Worker DevTools Targets

In Chrome DevTools, open the **Sources** panel and look for dedicated and shared worker scripts under the **Workers** section of the file tree. Each worker gets its own isolated debugger target: you can set breakpoints, inspect scope, and step through code in a worker exactly as you would on the main thread. Service workers are listed under **Application > Service Workers**.

For audio worklets, look in the **Sources** panel for the worklet URL — Chrome DevTools attaches to audio worklets as a separate target.

### Source Maps in Workers

Bundlers (Vite, webpack, esbuild) can emit source maps for worker bundles just as they do for main bundles. Ensure your bundler configuration produces source maps for worker entry points. Without source maps, you are debugging minified code in a worker with no context. A well-structured worker entry in Vite:

```js
// vite.config.js
export default {
  worker: {
    format: 'es',
    // source maps follow the root build.sourcemap setting
  },
  build: {
    sourcemap: true,
  }
};
```

### Structured Logging Across the Message Border

`console.log` works in workers, and the output appears in the DevTools console tagged with the worker's URL. However, correlating a log line in a worker with the message that triggered it requires discipline. Adopt a convention: every message object carries a `traceId` — a string generated on the main thread at the call site and echoed back in the response. This lets you grep the console by trace ID and reconstruct the full causal chain across context boundaries.

```js
// main.js
function postWithTrace(worker, msg, transfer = []) {
  const traceId = crypto.randomUUID();
  worker.postMessage({ ...msg, traceId }, transfer);
  return traceId;
}

// worker.js
self.onmessage = (e) => {
  const { traceId, ...rest } = e.data;
  console.log(`[worker] handling traceId=${traceId}`, rest);
  // ... do work ...
  self.postMessage({ result, traceId }); // echo back
};
```

### Profiling the Message Border

In the Chrome Performance panel, `postMessage` calls appear as tasks in the timeline. You can see:
- The `postMessage` task on the sender side (includes serialization time)
- The `onmessage` task on the receiver side (includes deserialization time + handler execution)
- The gap between them (scheduling delay)

Record a performance profile, expand the **Workers** thread row, and look at these tasks. If you see large gaps between message dispatch and handler execution, you are dealing with either a flooded message queue or a busy worker event loop. If you see large serialization tasks, your payload is too big to clone efficiently — switch to transferables or SharedArrayBuffer.

### Debugging Service Workers

Service worker bugs tend to manifest as mysterious network failures or stale cache responses. Use the **Application > Service Workers** panel in DevTools to: inspect registration status, force update, bypass the service worker for the current session (useful to confirm whether a bug is in the SW or the server), and inspect the **Cache Storage** contents. The **Network** panel marks requests handled by a service worker with a gear icon.

### Debugging Audio Worklets

Audio worklet bugs are the hardest to debug because the worklet runs on a real-time thread that does not play well with breakpoints (pausing it would cause audio dropouts). Instead:
- Use the non-real-time message port (`AudioWorkletNode.port.postMessage` → `processor.port.onmessage`) to receive diagnostic samples or counters from the worklet.
- Do not use `console.log` inside `process()` in production — it allocates and can cause dropouts.
- Test the DSP math in isolation as a pure function before putting it in the worklet.

---

## Graceful Degradation

Every context in your architecture should have a degradation path. The pattern is always the same:

1. **Feature-detect at the call site**, not at module load time.
2. **Define a fallback behavior** that is less good but not broken.
3. **Test the fallback explicitly** during development.
4. **Do not degrade silently** in ways that confuse users (a blank canvas is worse than a slightly janky one).

Here is a decision tree for common degradation scenarios:

| Missing capability | Fallback |
|---|---|
| `Worker` unavailable | Run synchronously on main thread, chunk with `requestIdleCallback` or `scheduler.postTask` |
| `SharedWorker` unavailable | `BroadcastChannel` for pub/sub; lose authoritative registry |
| `OffscreenCanvas.transferControlToOffscreen` unavailable | Main-thread canvas render loop |
| `AudioWorklet` unavailable | `AudioBufferSourceNode` with pre-generated buffer |
| `CSS.paintWorklet` unavailable | Static CSS fallback via class name |
| COOP/COEP headers not available | Cannot use `SharedArrayBuffer`; redesign with transferables |
| Service worker registration fails | App works online-only; cache miss gracefully |

---

## Terms Used

- **Dedicated Worker**: A worker thread bound to a single page context, used for general CPU offload. `new Worker(url)`.
- **Shared Worker**: A worker shared across all same-origin pages; persists state across tabs. `new SharedWorker(url)`.
- **Service Worker**: A network proxy worker that intercepts fetch events; not a compute thread. `navigator.serviceWorker.register(url)`.
- **Worklet**: A minimal, browser-controlled execution context that hooks into a specific rendering pipeline stage (paint, audio, animation, layout).
- **Paint Worklet**: A worklet that runs your drawing code during the CSS paint phase. Registered via `CSS.paintWorklet.addModule(url)`.
- **Audio Worklet**: A worklet that runs sample-level audio processing on the audio render thread. Registered via `AudioContext.audioWorklet.addModule(url)`.
- **OffscreenCanvas**: A canvas surface that can be used outside the main thread. Transferred to a worker via `canvas.transferControlToOffscreen()`.
- **transferControlToOffscreen()**: Transfers exclusive rendering control of a `<canvas>` element to an `OffscreenCanvas`. After this call, the main thread cannot render to that canvas.
- **Cross-origin isolation**: A browser security state, enabled by `COOP: same-origin` + `COEP: require-corp` headers, required to use `SharedArrayBuffer` and high-precision timers.
- **MessageChannel / MessagePort**: A paired channel for direct context-to-context communication that does not route through the main thread.
- **Architecture Decision Record (ADR)**: A structured document that captures a significant architectural decision, the context in which it was made, the alternatives considered, and the rationale for the chosen approach.
- **Structured clone**: The algorithm used to copy data across context boundaries via `postMessage`. Produces a deep copy; some types (functions, DOM nodes) cannot be cloned.
- **Transferable**: An object (e.g., `ArrayBuffer`, `OffscreenCanvas`, `MessagePort`) that can be moved across context boundaries in O(1) time by transferring ownership rather than copying.
- **Backpressure**: The condition where a producer generates work faster than a consumer can process it; manifests in worker pools as an unbounded queue.
- **Trace ID**: A correlation identifier attached to a message to trace its causal chain across multiple context boundaries in logs.

---

## Going Deeper

This lesson is the capstone of the curriculum, so "going deeper" means applying the framework rather than adding new concepts. Three directions:

**Real codebases to study.** The Figma engineering blog has documented their use of dedicated workers and WebAssembly for the rendering pipeline — the serialization and ownership decisions they describe map directly onto the cost model you have built. The Google Maps JavaScript API team has written about offloading spatial calculations. Squoosh (the image compression demo from Google) is open source and uses OffscreenCanvas and worker pools in a way you can read directly.

**The Houdini specification.** If paint and layout worklets interest you, the CSS Houdini Working Group specifications are surprisingly readable. Understanding the full spec for `CSS.paintWorklet` reveals constraints (synchronous-only, no async) that are non-obvious from tutorials.

**The Web Audio API specification.** Audio worklet constraints — no allocation, no blocking, fixed-size buffer processing — are explained in the W3C Web Audio specification. Reading it alongside the WHATWG worker specification clarifies exactly why real-time threads are different from ordinary workers.

**Practice exercise.** Take an existing non-trivial front-end project you own. Write the ADR from the "Produce the Artifact" section for it. The exercise is most valuable when the answer is "almost nothing belongs in a worker" — that conclusion, arrived at by working through the cost model rather than assumed, is exactly the staff-level judgment this curriculum was designed to build.

---

*This lesson completes the Web Workers — Off-Main-Thread Compute curriculum. The arc ran from the single-threaded motivation (L1) through the mechanics of workers (L2–L3), the cost of crossing context boundaries (L4–L5), the judgment of when not to use workers (L6), ergonomic abstractions (L7), production-grade pooling (L8), shared memory (L9), and finally to composing the full taxonomy into a defensible architecture (L10). The thread running through every rung: measure cost, respect boundaries, and keep the pass clear.*
