---
title: "Web Workers — Off-Main-Thread Compute: Dictionary"
tags: [web-workers, javascript, performance, concurrency, browser-apis]
---

# Web Workers — Off-Main-Thread Compute: Dictionary

An exhaustive, alphabetically-sorted glossary of every term of art in the Web Workers / off-main-thread ecosystem. Each entry is defined plainly and precisely, with brief examples or analogies where they aid understanding.

---

## A

**Animation Worklet**
A CSS Houdini worklet type (part of the CSS Animation Worklet API) that runs animation logic in a separate execution context close to the compositor thread, enabling scroll-linked or procedural animations that don't block or depend on the main thread. As of 2025 the spec remains a working draft and browser support is limited — check current docs before relying on it in production.

**ArrayBuffer**
A fixed-length, raw binary data buffer in JavaScript. It has no methods for reading or writing data directly; instead, you create a typed-array view (e.g., `Uint8Array`) or a `DataView` over it. `ArrayBuffer` is one of the core transferable objects and can be sent between workers with zero-copy transfer.

**Atomics**
A built-in JavaScript object whose static methods perform atomic read-modify-write operations on `SharedArrayBuffer` memory. Because multiple threads may read/write the same memory simultaneously, atomics guarantee that each operation completes without interruption — preventing torn reads. Key methods include `Atomics.add`, `Atomics.compareExchange`, `Atomics.load`, `Atomics.store`, `Atomics.wait`, `Atomics.waitAsync`, and `Atomics.notify`.

**Atomics.wait / Atomics.notify**
A paired synchronization primitive over `SharedArrayBuffer`. `Atomics.wait(typedArray, index, value)` blocks the calling thread until the value at `index` changes or a timeout elapses — but it **must not** be called on the main thread (it would freeze the browser); use `Atomics.waitAsync` there instead. `Atomics.notify(typedArray, index, count)` wakes up threads waiting at that index. Together they act like a low-level condition variable or semaphore. `Atomics.waitAsync` (now baseline-widely-available as of late 2025) is the non-blocking, Promise-based variant safe for the main thread.

**AudioWorklet**
A worklet that replaces the older `ScriptProcessorNode` for custom real-time audio processing in the Web Audio API. Audio code runs in an `AudioWorkletProcessor` subclass inside a dedicated audio rendering thread (not the main thread and not a regular worker), enabling low-latency, glitch-free processing. Registered via `audioContext.audioWorklet.addModule(url)` and then instantiated as an `AudioWorkletNode`.

---

## B

**Backpressure**
A flow-control mechanism that signals to a producer to slow down when a consumer cannot keep up. In worker pipelines, backpressure can be implemented by having the worker acknowledge each message before the main thread sends the next one, preventing the worker's message queue from growing unboundedly.

**Blocking**
Any operation that occupies the JS engine's single thread and prevents other work — event callbacks, rendering, input handling — from running. Examples: synchronous XHR, a tight `while` loop, a long-running computation. The key motivation for off-main-thread work is eliminating blocking on the main thread.

---

## C

**Comlink**
A small open-source library (by Google Chrome Labs) that wraps the `postMessage` / `onmessage` protocol in a transparent RPC layer using ES Proxies. Instead of manually serializing requests, you call methods on a `Comlink.wrap`-ped proxy as if the remote object were local; Comlink handles the message passing and Promise resolution under the hood.

**Comlink.expose**
The Comlink function called inside a worker to publish a value (object, class, or function) to the other end of the channel. `Comlink.expose(myObject, self)` makes `myObject`'s properties and methods callable from the main thread via a wrapped proxy.

**Comlink.proxy**
A Comlink helper that wraps a value in a special marker so that Comlink sends a `MessagePort` for it rather than a clone. This lets you pass callbacks or objects that live on one thread into another thread while keeping them callable across the boundary. The receiver holds a proxy; the actual value stays where it was created.

**Comlink.transfer**
A Comlink helper analogous to the transfer-list argument of `postMessage`. `Comlink.transfer(value, [transferable])` tells Comlink to transfer the underlying buffer instead of cloning it, enabling zero-copy semantics for large typed arrays passed through the RPC layer.

**Comlink.wrap**
The Comlink function called on the main thread (or any caller side) to wrap a `Worker` (or `MessagePort`) in an ES Proxy. The returned proxy mirrors the shape of whatever was `expose`d in the worker; every property access and method call returns a Promise resolved when the worker responds.

**Concurrency vs. Parallelism**
*Concurrency* means multiple tasks are in progress at the same time but not necessarily executing simultaneously — the event loop interleaves them. *Parallelism* means tasks literally run at the same instant on separate CPU cores. JavaScript on the main thread is concurrent (via the event loop) but not parallel. Web Workers enable true parallelism because each worker runs on its own OS thread.

**COEP (Cross-Origin-Embedder-Policy)**
An HTTP response header (`Cross-Origin-Embedder-Policy: require-corp` or `credentialless`) that restricts what cross-origin resources a document may load. Setting COEP is one of the two requirements (alongside COOP) to achieve the `crossOriginIsolated` state necessary for `SharedArrayBuffer` access.

**Comlink transfer handler**
A mechanism to extend Comlink's serialization for types that are neither cloneable nor standard transferables. You register a transfer handler with `Comlink.transferHandlers.set(name, { canHandle, serialize, deserialize })`. When Comlink encounters a value that `canHandle` returns true for, it calls `serialize` before sending and `deserialize` on receipt — enabling round-trips of custom types like `Error`, `Map`, or application-specific objects.

**COOP (Cross-Origin-Opener-Policy)**
An HTTP response header (`Cross-Origin-Opener-Policy: same-origin`) that gives a document its own browsing context group, isolating it from cross-origin popups. Setting COOP is the other requirement (alongside COEP) for the `crossOriginIsolated` flag, which gates access to `SharedArrayBuffer` and high-resolution timers.

**CORP (Cross-Origin-Resource-Policy)**
An HTTP response header (`Cross-Origin-Resource-Policy: same-origin | same-site | cross-origin`) set on *resources* (images, scripts, etc.) to declare whether other origins may embed them. When COEP is set to `require-corp`, all subresources must explicitly opt in via CORP (or be same-origin), preventing cross-origin embedding without consent.

**crossOriginIsolated**
A boolean property (`self.crossOriginIsolated`) available in both window and worker global scopes. It is `true` only when the document was served with both `COOP: same-origin` and `COEP: require-corp` (or `credentialless`). A `true` value unlocks `SharedArrayBuffer`, `Atomics.wait`, and high-resolution `performance.now()` timestamps.

---

## D

**Data Race**
A bug that occurs when two or more threads access the same memory location concurrently and at least one access is a write, without synchronization. The result is undefined behavior — one thread may see a partially-written value (a torn read). Prevented by using `Atomics` operations or `Mutex`-style patterns over `SharedArrayBuffer`.

**DataCloneError**
A `DOMException` thrown by the structured clone algorithm when it encounters a value it cannot serialize — such as a function, a DOM node, a `Symbol`, or an object with a non-cloneable prototype chain. The message "The object could not be cloned" is the common signal.

**Dedicated Worker**
A `Worker` instance tied to a single script/page that created it. It cannot be shared with other documents or tabs. This is the most common worker type and the one created by `new Worker(url)`. It communicates with its creator via `postMessage`/`onmessage` on both sides.

**DedicatedWorkerGlobalScope**
The global object inside a dedicated worker, analogous to `window` in a page. It provides `self`, `postMessage()`, `onmessage`, `importScripts()`, `setTimeout/setInterval`, `fetch`, `indexedDB`, `WebSockets`, and more, but *not* DOM APIs. Accessible as `self` or as the implicit global inside the worker script.

**Detached / Neutered Buffer**
An `ArrayBuffer` whose internal memory has been transferred to another context. After transfer, the buffer's `byteLength` becomes `0` and any attempt to read from or write to it (via a typed-array view) throws a `TypeError`. The source thread must no longer use the buffer after including it in a transfer list.

---

## E

**ES Proxy**
A built-in JavaScript object that wraps another object and intercepts fundamental operations (property get, set, apply, etc.) with custom handler functions ("traps"). Comlink's `wrap()` function uses `Proxy` to create an object that looks synchronous locally but translates every operation into an asynchronous `postMessage` round-trip behind the scenes.

**Event Loop**
The core concurrency model of the JavaScript runtime. The engine repeatedly picks the next task from the task queue, runs it to completion (no pre-emption), then picks the next. This means any long-running synchronous code blocks all other work — the fundamental reason to move heavy computation off the main thread.

---

## F

**Feature Detection**
The practice of checking whether a browser API exists before using it, instead of checking the browser name/version. For worker APIs: `typeof Worker !== 'undefined'`, `typeof SharedArrayBuffer !== 'undefined'`, `self.crossOriginIsolated`, and similar checks. Enables graceful degradation to a main-thread fallback when the feature is absent.

**Frame Budget**
The time window available for all work (scripting, layout, paint, composite) in one animation frame. At 60 fps this is roughly 16 ms; at 120 fps roughly 8 ms. Exceeding the budget causes a dropped frame (jank). Off-loading compute to workers frees the main thread to stay within budget.

---

## G

**Graceful Degradation**
A design strategy where a feature works fully in capable environments and falls back to a simpler (but still functional) implementation in environments lacking support. For workers, a common pattern is: detect `Worker` support, use a worker if available, otherwise run the same code synchronously on the main thread.

---

## H

**Head-of-Line Blocking**
A condition where one slow or stuck task blocks all subsequent tasks waiting behind it in the same queue. In a worker pool, head-of-line blocking occurs when all workers are busy with long tasks, delaying shorter tasks that arrived later. Mitigated by work-stealing, priority queues, or breaking large tasks into smaller chunks.

---

## I

**ImageBitmap**
A transferable object representing a decoded, GPU-ready bitmap image. Created via `createImageBitmap(source)`. Because it is transferable (not just cloneable), it can be sent to/from workers without copying pixel data. An `OffscreenCanvas` renders into it via `transferToImageBitmap()`, and it can be drawn into any canvas context with `drawImage()`.

**importScripts**
A synchronous function available inside classic (non-module) workers that fetches and executes one or more scripts sequentially in the worker's global scope. `importScripts('utils.js', 'lib.js')` is the pre-ESM way to share code across workers. In module workers (`type: "module"`), use `import` statements instead; `importScripts` is not available in module workers.

**isInputPending**
An experimental API (`navigator.scheduling.isInputPending()`) that returns `true` if there are pending user-input events (clicks, keyboard events, etc.) waiting in the event queue. Allows a long-running task to check mid-loop whether it should yield to the browser, making it a cheap way to implement cooperative scheduling without blindly yielding every N iterations. Browser support is limited to Chromium-based browsers; check current status before using.

---

## M

**Main Thread**
The single JavaScript execution thread in a browser tab responsible for running page scripts, processing DOM events, executing CSS layout and paint, and handling user input. Because it is single-threaded, any expensive synchronous work on it blocks rendering and makes the page feel unresponsive.

**Memory Ordering**
The set of rules governing which writes by one thread become visible to reads on another thread, and in what order. Without explicit synchronization, compilers and CPUs may reorder operations for performance. `Atomics` operations enforce specific memory-ordering guarantees (sequential consistency for `wait`/`notify`, sequentially-consistent loads/stores for atomic operations), preventing threads from observing stale or reordered values.

**MessageChannel**
A browser API that creates a pair of connected `MessagePort` objects (`channel.port1` and `channel.port2`). Messages sent to one port arrive at the other. Used to set up direct communication channels between workers, between workers and service workers, or between iframes — bypassing the original `Worker` reference and enabling more flexible topologies.

**MessagePort**
One endpoint of a `MessageChannel`. It exposes `postMessage(data, [transfer])` and `onmessage`. A `MessagePort` is itself transferable, so you can hand one end of a channel to a worker (or another window) and establish a direct private channel. Must be started with `port.start()` unless you use `onmessage` assignment (which implicitly starts it).

**Module Worker**
A `Worker` created with `new Worker(url, { type: "module" })`. The worker script is treated as an ES module, enabling top-level `import`/`export`, `import()`, and access to the module graph. `importScripts` is unavailable. Module workers reached Baseline Widely Available status in December 2025 (Chrome 80+, Firefox 114+, Safari 15+, Edge 80+).

---

## N

**navigator.hardwareConcurrency**
A read-only property that returns the number of logical processor cores available to the browser. Used as a heuristic for how many workers to spawn in a pool — `Math.max(2, navigator.hardwareConcurrency - 1)` is a common formula that leaves one core for the browser/OS. The value may be throttled or spoofed for privacy reasons in some browsers.

---

## O

**OffscreenCanvas**
A canvas object that can exist and be rendered to off the main thread (in a worker). Created either directly with `new OffscreenCanvas(width, height)` inside a worker, or transferred from a `<canvas>` element via `HTMLCanvasElement.transferControlToOffscreen()`. Supports 2D, WebGL, and WebGPU rendering contexts. Available cross-browser since March 2023.

**onmessage**
The event handler property (or event listener target) on `Worker`, `DedicatedWorkerGlobalScope`, and `MessagePort` that fires when a message arrives. Setting `worker.onmessage = handler` is functionally equivalent to `worker.addEventListener('message', handler)`. Inside a worker, `self.onmessage = handler` registers the incoming-message handler from the main thread.

---

## P

**Paint Worklet**
A CSS Houdini worklet (`CSS.paintWorklet.addModule(url)`) that lets you define a custom `<image>` used in CSS properties like `background-image`. The paint function runs in a separate worklet context (not the main thread), receiving a canvas-like `PaintRenderingContext2D`. Supported in all Chromium-based browsers; partially supported in Safari; not yet in Firefox as of 2025.

**postMessage**
The primary communication API for workers and cross-origin contexts. `worker.postMessage(data, [transfer])` sends a message from the main thread into the worker; `self.postMessage(data, [transfer])` sends from the worker back. Data is serialized using the structured clone algorithm unless included in the optional transfer list. Available on `Worker`, `DedicatedWorkerGlobalScope`, `MessagePort`, and `window` (for cross-frame messaging).

---

## R

**requestIdleCallback**
A browser API (`requestIdleCallback(callback, { timeout })`) that schedules a callback to run during idle periods — when the browser has finished rendering and has spare time before the next frame. Useful for deferring low-priority work (analytics, prefetching) without blocking critical tasks. Not a substitute for workers with CPU-intensive work; it only defers, not parallelizes. Support is limited (not in Safari as of 2025 without a polyfill).

**Round-Trip Latency**
The total time from sending a `postMessage` to receiving the reply. Even with zero-copy transfers, there is an irreducible overhead from the message serialization/deserialization cycle, thread context switches, and task scheduling. For very small, frequent operations, this overhead can dominate — making inline main-thread code faster than worker dispatch.

**RPC over postMessage**
The pattern of layering a request/response (remote procedure call) protocol on top of `postMessage`. Each request is assigned a unique ID; the receiving side dispatches to a handler and replies with the same ID; the sending side resolves the matching Promise. Comlink automates this pattern; for custom implementations, care must be taken to handle errors, timeouts, and port cleanup.

---

## S

**scheduler.postTask**
A browser API (`scheduler.postTask(callback, { priority, signal, delay })`) for scheduling tasks on the main thread with explicit priority (`"user-blocking"`, `"user-visible"`, or `"background"`). Shipped in Chrome 115+; not yet universally supported — check current browser compatibility before use. More expressive than `setTimeout(fn, 0)` for controlling task ordering and interruptibility.

**Serialization Cost**
The CPU time and memory allocation required to convert a JavaScript value into a transferable byte sequence (structured clone) and reconstruct it on the other side. For large, deeply nested objects, this cost can exceed the time saved by parallelism, making zero-copy transfer (for typed arrays) or architectural redesign preferable.

**Service Worker**
A scriptable network proxy that runs in a background worker thread, separate from any page. It intercepts network requests, manages caches, and enables offline functionality and push notifications. Unlike dedicated and shared workers, a service worker is tied to an *origin* (not a specific page), has a complex lifecycle (install/activate/fetch events), and is designed for network control rather than computation.

**self (worker global scope)**
The implicit global object inside any worker, equivalent to `window` in a browser page. In a `DedicatedWorkerGlobalScope`, `self` refers to the worker itself and is also the implicit global — code like `setTimeout(...)` is shorthand for `self.setTimeout(...)`. It exposes `postMessage`, `onmessage`, `close()`, and most non-DOM Web APIs.

**Serialization Cost** — *see above.*

**Shared Worker**
A worker type (`new SharedWorker(url)`) that can be accessed by multiple scripts, tabs, or iframes from the *same origin*. Rather than a single `onmessage` channel, shared workers receive connections through the `onconnect` event, each yielding a `MessagePort`. Useful for centralizing state (e.g., a shared WebSocket connection) across tabs. Less widely used than dedicated workers; support is universal in desktop browsers.

**SharedArrayBuffer**
A fixed-length raw binary buffer whose underlying memory is *shared* — not copied — between the main thread and one or more workers. Mutations on one thread are immediately visible on others. This makes it the only way to achieve true shared memory in JavaScript. Requires `crossOriginIsolated` to be `true`; combined with `Atomics` for safe concurrent access.

**structured clone algorithm**
The algorithm browsers use to deep-copy JavaScript values for `postMessage`, `history.pushState`, `indexedDB`, and `structuredClone()`. It handles cycles, `Map`, `Set`, `Date`, `RegExp`, `ArrayBuffer`, `Blob`, `ImageBitmap`, and more. It cannot clone functions, DOM nodes, `Symbol`-keyed properties, or objects with non-standard prototypes — these throw `DataCloneError`.

---

## T

**Task Queue**
The data structure the event loop draws from to decide what to run next. The browser maintains multiple queues at different priority levels (macrotasks, microtasks, rendering tasks). Long tasks in the queue delay everything behind them. Off-loading work to workers means that work runs in the worker's own event loop, leaving the main-thread queue free for UI events.

**torn read**
A read of a multi-byte value in shared memory that observes a partially-written state — e.g., the high bytes from a new write and the low bytes from an old write. Occurs when reads and writes to the same location are not atomic. Prevented by using `Atomics` methods for shared-memory access.

**transfer handler** — *see Comlink transfer handler.*

**transfer list**
The second argument to `postMessage(data, transferList)` — an array of transferable objects that should be *moved* (not cloned) from the sender to the receiver. Items in the transfer list are detached in the sender and reconstituted in the receiver. Omitting an `ArrayBuffer` from the transfer list causes it to be structured-cloned instead (copied), which is slower but preserves the original.

**transferable objects**
Objects that can be efficiently *transferred* between threads via the transfer list — moving ownership rather than copying data. The browser's current set of transferables includes: `ArrayBuffer`, `MessagePort`, `ReadableStream`, `WritableStream`, `TransformStream`, `ImageBitmap`, `OffscreenCanvas`, `AudioData`, `VideoFrame`, `RTCDataChannel`, and WebGPU objects. Check MDN for the current canonical list, as new types are added over time.

**transferControlToOffscreen**
`HTMLCanvasElement.transferControlToOffscreen()` — a method that detaches the rendering control of an on-page `<canvas>` element and returns an `OffscreenCanvas` that can be transferred to a worker. Once transferred, the worker owns the canvas rendering pipeline; the main thread can no longer draw to that element directly. Available cross-browser since March 2023.

**typed array**
A family of array-like objects (`Int8Array`, `Uint8Array`, `Uint8ClampedArray`, `Int16Array`, `Uint16Array`, `Int32Array`, `Uint32Array`, `Float32Array`, `Float64Array`, `BigInt64Array`, `BigUint64Array`) that provide structured views over an `ArrayBuffer`. The underlying `ArrayBuffer` can be transferred, but the typed-array view itself cannot — you transfer the buffer and reconstruct a new view at the other end.

---

## W

**WebAssembly threads**
An extension to WebAssembly that enables multi-threaded execution. Wasm modules compiled with thread support share memory via a `SharedArrayBuffer` mapped into the Wasm linear memory, and synchronize using WebAssembly atomic instructions. On the web, each Wasm thread is backed by a Web Worker. Requires cross-origin isolation. The threads proposal reached Phase 4 and is broadly supported in modern browsers.

**Worker constructor**
`new Worker(url, options)` — the constructor used to spawn a new dedicated worker. `url` is a script URL (same-origin or a data URL). `options` accepts `{ type: "module" | "classic", credentials: "omit" | "same-origin" | "include", name: string }`. The `name` option labels the worker for DevTools debugging. Module workers require `{ type: "module" }`.

**worker pool**
A pre-allocated set of workers kept alive and reused across tasks, amortizing the non-trivial cost of worker startup. The main thread enqueues tasks and dispatches them to the first available (idle) worker; when the worker finishes, it signals completion and becomes available again. Pool size is typically tuned to `navigator.hardwareConcurrency`.

**Worklet**
A lightweight, restricted execution context designed for performance-sensitive browser subsystems (rendering pipeline, audio). Unlike full workers, worklets cannot use `postMessage` directly with arbitrary endpoints, have a constrained API surface, may run on specialized threads (compositor, audio), and are not persistent — they are instantiated by the browser as needed. Subtypes: `AudioWorklet`, paint worklet (CSS Paint API), layout worklet (CSS Layout API), animation worklet (CSS Animation Worklet).

---

## Z

**zero-copy transfer**
Passing data between threads by transferring *ownership* of the underlying memory buffer rather than copying its bytes. When you include an `ArrayBuffer` in the `postMessage` transfer list, the browser hands the OS-level memory reference to the receiving thread without allocating or copying. This makes transferring even gigabyte-scale typed arrays effectively instantaneous, at the cost of detaching the buffer in the sender.

---

*Sources consulted for factual grounding (June 2026):*
- [MDN: Structured clone algorithm](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)
- [MDN: Transferable objects](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Transferable_objects)
- [MDN: Worker.postMessage()](https://developer.mozilla.org/en-US/docs/Web/API/Worker/postMessage)
- [MDN: Worker() constructor](https://developer.mozilla.org/en-US/docs/Web/API/Worker/Worker)
- [MDN: OffscreenCanvas](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas)
- [MDN: SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer)
- [MDN: Scheduler.postTask()](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/postTask)
- [web.dev: Making your website cross-origin isolated using COOP and COEP](https://web.dev/articles/coop-coep)
- [web.dev: Using WebAssembly threads from C, C++ and Rust](https://web.dev/articles/webassembly-threads)
- [MDN: Houdini APIs](https://developer.mozilla.org/en-US/docs/Web/API/Houdini_APIs)
- [GoogleChromeLabs/comlink README](https://github.com/GoogleChromeLabs/comlink/blob/master/README.md)
- [web-platform-dx: JS modules in workers](https://web-platform-dx.github.io/web-features-explorer/features/js-modules-workers/)
