Web Workers. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/high-level-lesson.md)
5. [Why The Main Thread Is Precious](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L01-why-the-main-thread-is-precious.md)
6. [Spawn Your First Dedicated Worker](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L02-spawn-your-first-dedicated-worker.md)
7. [The No Dom Constraint And What Lives In A Worker](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L03-the-no-dom-constraint-and-what-lives-in-a-worker.md)
8. [Structured Clone And The Serialization Toll](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L04-structured-clone-and-the-serialization-toll.md)
9. [Transferables Messagechannel And Zero Copy](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L05-transferables-messagechannel-and-zero-copy.md)
10. [When Offloading Helps Vs Hurts](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L06-when-offloading-helps-vs-hurts.md)
11. [Comlink Style Rpc Ergonomics](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L07-comlink-style-rpc-ergonomics.md)
12. [Worker Pools And Task Scheduling](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L08-worker-pools-and-task-scheduling.md)
13. [Shared Memory Atomics And Cross Origin Isolation](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L09-shared-memory-atomics-and-cross-origin-isolation.md)
14. [Architecting The Multi Context App](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/lessons/L10-architecting-the-multi-context-app.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/web-workers/dictionary.md)


Part 1. Index.

Web Workers, Off Main Thread JavaScript.
From "I moved work off the main thread" to "I architect responsive apps with workers."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: why the main thread is precious
L02: spawn your first dedicated worker
L03: the no dom constraint and what lives in a worker
L04: structured clone and the serialization toll
L05: transferables messagechannel and zero copy
L06: when offloading helps vs hurts
L07: comlink style rpc ergonomics
L08: worker pools and task scheduling
L09: shared memory atomics and cross origin isolation
L10: architecting the multi context app


Part 2. Rubric.

Web Workers, Off Main Thread Compute: Self Assessment Rubric.

Rate yourself by what you can actually do on demand, not what you have read or vaguely remember. If you would need to look up the API signature before writing a line of working code, you are not yet at that level. Be honest: a calibrated level 4 is more useful than an inflated level 8.

How to Use This Rubric.
Read each level anchor top to bottom. Stop at the first level where you could not perform the described task right now, without reference material.
Your honest level is the one just above the last level you'd fail.
Gaps between levels are not uniform, the jump from 8 to 9 (shared memory + cross origin isolation) is wider in production complexity than the jump from 2 to 3.
For current API specifics, transferable type list, exact COEP/COOP header values, browser support for scheduler.yield, Comlink release semantics, always verify against MDN Web Workers API and the relevant spec. This is a fast moving area.


Part 3. Concepts.

Web Workers, Off Main Thread Compute.

The browser gives you one main thread and one frame budget. Every byte of JavaScript you run on that thread competes with layout, paint, event handling, and animation for time. Web Workers are the platform's answer: a true parallel execution context that lets you move CPU heavy work off the main thread entirely, keeping the UI fluid while real computation happens in the background. This ladder climbs from the mental model of why the problem exists all the way to architecting a multi context application with pools, shared memory, and the full worker taxonomy.

Rung 1, Beginner Why the Main Thread Is Precious.

Cluster: The single threaded event loop; blocking vs. async; the frame budget; parallel vs. concurrent

JavaScript in the browser runs on a single thread. That same thread is responsible for running your JS, responding to user input, executing style calculations, performing layout, and triggering paint, everything. At 60 frames per second the browser gets roughly 16.7 ms per frame to do all of that work. If a single JS task runs longer than that budget, the browser cannot paint a new frame, cannot respond to a click or a scroll, and the page visibly freezes.

The critical misconception to dispel early: async/await and Promises do not give you a second thread. They give you cooperative scheduling, a way to yield the thread back to the event loop between chunks of work so other tasks (including paint) can interleave. But if a single synchronous chunk is long (say, a loop summing a million numbers), awaiting before or after it does nothing to help; the thread is still tied up for the duration. True parallel execution, work that literally proceeds at the same wall clock time on a different CPU core, requires a second thread, which is exactly what a Web Worker provides.

Mental model: one chef in one kitchen. The chef can decide what order to cook dishes (async scheduling), but they can only do one thing at a time. A worker is a second chef in a second kitchen.

Handle: Write a page with a button that runs a deliberately heavy synchronous loop (e.g., summing a huge array in a tight for loop) on click. Add a CSS spinner animation and observe it stop dead during the computation. Then wrap the loop in and prove the spinner still freezes, because async did not move the work off the thread. Write a one paragraph explanation of why.

Rung 2, Beginner Spawn Your First Dedicated Worker.

Cluster: Worker constructor; postMessage / onmessage on both sides; worker global scope; module workers; importScripts; termination

A dedicated worker is created with (or, for module syntax, ). From that point on, the main thread and the worker are two independent execution contexts. They communicate exclusively by passing messages: the main thread calls, and the worker receives it via self.onmessage (or ). The worker replies with, and the main thread receives that via worker.onmessage. Neither side can reach into the other's variables or call the other's functions directly.

The worker's global scope is DedicatedWorkerGlobalScope, reachable as self inside the worker, not window. Classic workers can use importScripts to load additional scripts synchronously; module workers use standard ES import statements instead. When you are done with a worker, call from the main thread (or from inside the worker) to free its thread and memory.

Mental model: a second chef in a second kitchen who can only pass notes through a slot in the wall. You write the note (postMessage), slide it through, and the second chef reads it (onmessage) and slides a reply back.

Handle: Move the heavy loop from Rung 1 into a dedicated worker. Post the input number to the worker, receive the sum back via onmessage, and display it. Confirm that the spinner keeps spinning throughout, the main thread is free.

Rung 3, Novice The No DOM Constraint and What Lives in a Worker.

Cluster: Why workers cannot touch the DOM; what IS available; the compute here/render there split; recognizing worker fit work

Workers run in a completely separate global scope with no access to document, window, or any DOM node. Attempting to reference document inside a worker throws a ReferenceError. This is not a limitation that will be lifted, it is intentional. The DOM is not thread safe, and allowing concurrent mutation from multiple threads would require locks throughout the rendering engine.

What workers do have access to is substantial: fetch, WebSocket, IndexedDB, the Cache API, crypto, setTimeout/setInterval, WebAssembly, WebGL via OffscreenCanvas, console, URL, and most of the ECMAScript standard library.

The practical consequence is a clean split: compute and I/O belong in the worker; DOM mutation belongs on the main thread. After a worker finishes a data transformation it posts the result back, and the main thread takes that plain data and updates the UI with it. This boundary is not just a constraint, it is good architecture. Workers force you to write pure ish data pipelines separate from rendering concerns.

Handle: Take a task that mixes computation and DOM updates (e.g., filter and sort a large array, then render a list). Split it cleanly: write the worker half that does only the filter/sort and returns a plain array, and the main thread half that does only the innerHTML / appendChild rendering. For each boundary decision, write one sentence justifying why that work lives where it does.

Rung 4, Novice Structured Clone and the Serialization Toll.

Cluster: The structured clone algorithm; what clones and what does not; copy by value semantics; the cost of large payloads; DataCloneError

When you call, the browser does not hand a reference to your object across the thread boundary, it copies it using the structured clone algorithm. Structured clone handles most plain JS values: primitives, plain objects, Arrays, Map, Set, Date, RegExp, ArrayBuffer, typed arrays (Uint8Array, Float32Array, etc.), Blob, File, ImageData, and more. It handles circular references. What it cannot clone: functions, DOM nodes, class instances with prototype methods (the data copies but the methods are lost), WeakMap/WeakSet, and certain Error properties. Attempting to post an uncloneable value throws a DataCloneError synchronously.

The deeper point is cost. Cloning a tiny object is negligible. Cloning a multi megabyte typed array means allocating a new buffer and copying every byte, that CPU and memory cost lands synchronously on the calling thread before postMessage returns. Naively treating postMessage as free for large payloads causes exactly the kind of main thread jank you were trying to escape. Building intuition about the serialization tax is essential before you can use workers well.

Handle: Benchmark postMessage round trips across a range of payload sizes, a small plain object, a 1 MB Uint8Array, a 10 MB Uint8Array. Chart the time spent. Then try to post a function or a DOM node and observe the DataCloneError in the console. Note which side throws and when.

Rung 5, Intermediate Transferables, MessageChannel, and Zero Copy Handoff.

Cluster: Transferable objects; the transfer list; ownership semantics and neutering; MessageChannel / MessagePort for worker to worker pipes

The solution to the Rung 4 cost problem for large binary data is transfer rather than clone. Certain objects implement the Transferable interface: ArrayBuffer, MessagePort, ImageBitmap, OffscreenCanvas, and ReadableStream/WritableStream/TransformStream. You pass them as the second argument to postMessage:

Transfer is a zero copy ownership handoff. The underlying memory is not duplicated, the receiving context gets exclusive access to it, and the sending side's reference is immediately neutered (its byteLength becomes and any further access throws). Transfer time is effectively constant regardless of buffer size because no bytes move; only the ownership record is updated. This means you can hand a 100 MB ArrayBuffer to a worker in microseconds.

MessageChannel creates a pair of entangled MessagePort objects (port1 and port2). You can pass one port to a worker (via the transfer list) and keep the other, giving you a dedicated direct channel between any two endpoints, useful for worker to worker communication, or for structuring multiple independent message streams on a single worker without multiplexing by hand.

Handle: Re run the Rung 4 large payload benchmark, this time using a transferred ArrayBuffer. Show that transfer time is near constant across sizes. Inspect the sender's buffer byteLength after the call and confirm it is. Then wire two workers together using a MessageChannel, worker A generates data and sends it directly to worker B without routing through the main thread.

Rung 6, Intermediate When Offloading Helps vs. Hurts.

Cluster: The decision calculus; yielding on the main thread as a competing strategy; worker startup cost; latency bound vs throughput bound; what NOT to put in a worker

Moving work to a worker is not always the right call. Workers have real costs: startup takes tens to hundreds of milliseconds the first time (the browser must spawn a thread, create a new JS context, and parse the worker script); each worker consumes its own memory heap; and every message crossing the boundary pays the serialization/transfer overhead from Rung 4. If the work itself is fast, say, under a few milliseconds, the round trip cost of spawning a worker and posting a message can exceed the cost of just running the work on the main thread.

The competing alternative is yielding on the main thread: breaking work into small chunks and yielding between them via, requestIdleCallback, or a manual loop. This keeps the main thread responsive without the overhead of a second thread, and it works well for work that is inherently sequential and low throughput. Workers win decisively when work is CPU intensive (takes many milliseconds), operates over large data, is naturally parallelizable, or needs to run continuously without interruption. Workers lose when the work is tiny, chatty (many small round trips), fundamentally DOM bound, or when serialization cost dominates compute cost.

Handle: Produce a written decision rubric (a short table or flowchart). Back it with three worked, measured examples: one where the worker clearly wins (e.g., image convolution over a 4K bitmap), one where main thread yielding wins (e.g., sorting a list of 500 items in chunks), and one where the worker loses because serialization overhead dominates compute time. Each verdict must cite measurements.

Rung 7, Advanced Comlink Style RPC Ergonomics.

Cluster: The raw postMessage ergonomics problem; RPC via ES Proxy; Comlink's expose/wrap/proxy/transfer; custom transfer handlers; leaky abstraction caveats

Raw postMessage at scale becomes a message switchboard nightmare: you manually assign type strings or request IDs, correlate responses, and handle errors out of band. Comlink (from Google Chrome Labs) solves this with a thin RPC layer built on ES Proxy. You inside the worker and on the main thread. The returned proxy makes every property access and method call look synchronous and local, but every operation returns a Promise, resolved when the message round trip completes.

Key API surface, wraps a callback function so it can cross the boundary. Without this, functions cannot be passed as arguments (they are not cloneable)., forces a transferable through the Comlink layer, bypassing the default clone.
Custom transfer handlers allow you to teach Comlink how to serialize/deserialize types it does not know about natively.

The leaky abstraction caveats matter: everything becomes a Promise even for synchronous operations; proxied objects that represent remote resources must be explicitly d to avoid memory leaks; the underlying clone and transfer costs are still there, Comlink does not eliminate them, it hides them. Over using Comlink.proxy for callbacks can create subtle retention chains.

Handle: Replace a hand rolled message switchboard worker (with type string dispatch and manual correlation) with a Comlink wrapped API. The main thread should call directly. Include one case that passes a callback via Comlink.proxy and one that forces a transferable with Comlink.transfer. After it works, write a paragraph identifying the two places where the abstraction leaks through.

Rung 8, Advanced Worker Pools and Task Scheduling.

Cluster: Why a pool; navigator.hardwareConcurrency; fixed pool + task queue; dispatch strategies; backpressure and cancellation; transferable aware payloads; head of line blocking

Spawning a worker per task wastes the startup cost on every job. Keeping one permanent worker serializes all work. The right abstraction is a pool: a fixed set of persistent workers sized to the available CPU parallelism, with a queue of pending tasks dispatched to idle workers. navigator.hardwareConcurrency reports the number of logical CPU cores; a pool sized to that number (or slightly under, to leave room for the main thread and OS work) is a reasonable starting point, check current browser compatibility docs for any caveats on specific platforms.

A pool implementation needs: a way to track which workers are idle vs. busy, a FIFO (or priority) task queue, a dispatch loop that assigns queued tasks to newly idle workers, and a mechanism to surface per task errors without crashing the pool. Common dispatch strategies include round robin (simple, ignores actual load) and least busy (assigns to the worker with the fewest in flight tasks). Backpressure, signaling to the caller that the queue is full, prevents unbounded memory growth under heavy load. Cancellation requires a protocol: either a separate cancel message to the worker (which it can honor or ignore), or an AbortSignal integration. Task granularity matters: one enormous task head of line blocks a worker for all other small tasks assigned to it.

Handle: Build a reusable worker pool class that sizes itself to navigator.hardwareConcurrency, accepts tasks as functions returning Promises, distributes them across workers, surfaces errors per task (so one failing task does not kill the pool), and supports cancellation via AbortSignal. Measure throughput (tasks/second) as you scale from 1 to hardwareConcurrency workers on a CPU bound task and show the scaling curve.

Rung 9, Expert Shared Memory: SharedArrayBuffer, Atomics, and Cross Origin Isolation.

Cluster: SharedArrayBuffer; the Atomics API; data races and torn reads; Atomics.wait/notify; cross origin isolation as prerequisite; COOP + COEP; self.crossOriginIsolated; when shared memory is worth the complexity

SharedArrayBuffer is a buffer that is genuinely shared between threads, there is no copy on postMessage, no transfer of ownership, and both the main thread and the worker hold a live view of the same memory simultaneously. This unlocks high frequency coordination patterns (e.g., a ring buffer written by a worker and read by the main thread at 60 fps) and is required for multi threaded WebAssembly (WASM threads use shared memory internally).

The catch: shared memory introduces real concurrency hazards. Two threads writing to the same memory location simultaneously produce a data race; reading a 64 bit value while another thread is mid write may return a torn read, half the old value, half the new. The Atomics API provides the necessary primitives: Atomics.load/store for sequentially consistent single value reads/writes, Atomics.compareExchange for lock free CAS operations, and Atomics.wait/Atomics.notify for blocking coordination (a worker can wait on a memory location until the main thread notifys it that new data is ready, note that Atomics.wait is only permitted in workers, not on the main thread, precisely because it blocks).

SharedArrayBuffer is gated behind cross origin isolation. Your page must be served with two HTTP response headers:

(An alternative for COEP is credentialless in supporting browsers, check current docs for the exact trade offs.) When both are set correctly, self.crossOriginIsolated returns true and SharedArrayBuffer is available. The embedding constraint, that every cross origin subresource must either serve or be loaded with appropriate CORS, can be painful for pages that embed third party iframes, analytics scripts, or ad tags. Verify your full embedding situation before committing to this path.

Handle: Stand up a cross origin isolated local page (confirm in the console). Create a SharedArrayBuffer, share it with a dedicated worker (just pass it via postMessage, it does not need to be transferred), coordinate access with Atomics including a wait/notify handshake, and write up one concrete data race you had to defend against and how Atomics closed the hole.

Rung 10, Master Architecting the Multi Context App.

Cluster: The full worker taxonomy; dedicated vs shared vs service workers vs worklets; OffscreenCanvas; composing pools + RPC + transferables + shared memory; debugging across contexts; graceful degradation

At this rung you can see the whole map:

Dedicated workers, the general purpose off main thread compute context. One to one with the creating page. Use for CPU heavy tasks, data processing pipelines, anything from Rungs 1, 8.

Shared workers, a single worker instance shared across multiple tabs, iframes, or windows from the same origin. Each connected context receives a MessagePort. Use for coordinating shared state (a cache, a WebSocket connection) across tabs without requiring a service worker. Note: SharedWorker has seen inconsistent support across browsers historically, verify current support before depending on it.

Service workers, a network proxy and offline cache layer, not a compute offload tool. Service workers intercept fetch requests, manage the Cache API, and enable progressive web app patterns (offline support, background sync, push notifications). They are not spawned on demand for computation; they have a lifecycle (install, activate, fetch) controlled by the browser. Confusing service workers with compute workers is a common architectural error.

Worklets, tightly scheduled, render pipeline integrated mini workers:
Audio Worklet (AudioWorkletProcessor), processes audio in the audio rendering thread, frame by frame, with hard real time constraints. No postMessage latency; shares SharedArrayBuffer with the main thread.
Paint Worklet (CSS Houdini registerPaint), runs during style/layout, implements custom CSS style painting. Very limited API surface, no async.
Animation Worklet (animate in WorkletAnimation), runs animation logic in a timeline synchronized context, decoupled from main thread jank.
Layout Worklet (CSS Houdini registerLayout), implements custom CSS layout algorithms.

Worklets are not general purpose; they exist to slot into specific rendering pipeline stages with minimal latency.

OffscreenCanvas, a canvas that is not attached to the DOM and can be used in a worker. Call on a main thread element to hand full rendering control to a worker. From there the worker can use requestAnimationFrame (in dedicated workers), WebGL, or 2D context APIs to render at full speed without touching the main thread. Available across major browsers since March 2023 (check current docs for edge case support).

Composing the pieces: a non trivial multi context app might use: a dedicated worker pool (Rung 8) for CPU tasks with Comlink RPC (Rung 7) for ergonomics, transferable ArrayBuffers (Rung 5) for large data payloads, a SharedArrayBuffer ring buffer (Rung 9) for high frequency audio or animation data, OffscreenCanvas in a dedicated worker for a chart or canvas based UI element, and a service worker for network caching, each context chosen by matching the work's latency and threading requirements to the context's guarantees.

Debugging across contexts: every worker gets its own DevTools target, in Chrome, open DevTools, go to the Sources panel, and look for the worker script files in the file tree; dedicated workers also appear in the Threads panel. Sourcemaps work in workers. Structure your postMessage logging carefully (include timestamps, message types, and sizes) to trace the message boundary in the Performance panel. Profile the main thread and the worker thread separately; a slow worker does not show up as main thread jank in the flame chart.

Graceful degradation: not all features are universally available. SharedArrayBuffer requires cross origin isolation. OffscreenCanvas requestAnimationFrame in workers has caveats. SharedWorker support is inconsistent in some mobile environments. Feature detect before using (, self.crossOriginIsolated, ), and have a main thread fallback path for every worker dependent feature.

Handle: Produce an Architecture Decision Record (ADR) for a non trivial app of your choice (e.g., a browser based video editor, a data visualization dashboard, an audio synthesis tool). For each workload, specify which context it belongs in (main thread, dedicated worker, shared worker, service worker, which worklet type, or OffscreenCanvas). Justify every boundary against the serialization/coordination cost model from Rungs 4, 5. Include a debugging plan (how you will trace cross context issues) and a degradation plan (what the app does when a required feature is unavailable). Present it as something you would defend to a skeptical staff engineer.

Sources consulted for factual grounding:
MDN: Web Workers API
MDN: Worker.postMessage
MDN: DedicatedWorkerGlobalScope
MDN: SharedArrayBuffer
web.dev: Making your website cross origin isolated using COOP and COEP
web.dev: OffscreenCanvas
MDN: HTMLCanvasElement.transferControlToOffscreen
GitHub: GoogleChromeLabs/comlink
COOP/COEP/CORP cross origin isolation guide 2026


Part 4. High Level Lesson.

Web Workers, Off Main Thread Compute: The Full Course.

Browsers give JavaScript exactly one main thread and one frame budget (roughly 16.7ms at 60fps) to do everything: run your code, respond to clicks, compute layout, and paint pixels. Web Workers are the platform's escape hatch, a genuine second (or third, or Nth) thread where you can run CPU heavy work without ever touching the UI thread's time budget. By the end of this lesson you will be able to: explain precisely why async/await cannot substitute for a worker; spawn, message, and terminate workers correctly; know exactly what can and cannot cross the worker boundary and why; measure and defeat the serialization cost of postMessage; make a measured, defensible call about when a worker helps versus hurts; wrap raw message passing in ergonomic RPC; build a production grade worker pool; safely share real memory between threads with SharedArrayBuffer and Atomics; and architect a full multi context application choosing correctly among dedicated workers, shared workers, service workers, worklets, and OffscreenCanvas.

The ten levels build strictly on each other: 1, 2 establish the mental model and mechanics; 3, 5 establish the boundary (what crosses, and at what cost); 6, 8 establish judgment and production patterns; 9, 10 establish mastery (shared memory and full system architecture).

How to use this lesson: Read top to bottom, later levels assume earlier vocabulary without re explaining it. Ask questions aloud as you go; each level ends with a "Prove it" hands on task you can describe back to check your own understanding. Treat any API detail flagged "verify current docs" as a live variable, not a fact to memorize permanently, browser support in this space moves.

The 10 Level Map.

Level 1, Why the Main Thread Is Precious.

Capability: Explain that JS is single threaded, articulate the 16.7ms frame budget, describe what jank looks like, and, critically, never conflate "uses a Promise" with "runs off the main thread."

Concepts in this level's cluster: the single threaded event loop; blocking vs. async; the frame budget; parallel vs. concurrent.

Teaching.

Picture one chef in one kitchen: taking orders, chopping, plating, cleaning, all of it, one thing at a time, no matter how cleverly they sequence the work. That chef is your browser's main thread. It alone runs your JavaScript, responds to clicks/keys/scroll, computes CSS layout, and paints. These are not separate lanes, they share one call stack and one event loop.

The event loop is simple in shape: pick the next task off the queue, run it to completion (JavaScript has no preemption, the engine cannot interrupt a running task), flush microtasks, then maybe render a frame, and repeat. The phrase "run it to completion" is the whole story: if your task takes 3 seconds, the loop is stuck there for 3 seconds. No paint, no input handling, nothing.

At 60Hz you get roughly 16.7ms per frame for all work, script, style, layout, paint, composite, and in practice your realistic JS budget is closer to 10, 12ms once the browser's own overhead is subtracted (on 120Hz displays, closer to 4ms). Exceed it and you get a dropped frame: the browser just re shows the old one. Stutter, frozen scroll, unresponsive buttons, this is "jank," and a JS task that runs past 50ms is formally a "long task," the primary driver of poor INP (Interaction to Next Paint), the Core Web Vital for responsiveness.

The single most important misconception to kill here: async/await does not create a second thread. It's sugar over Promises, it lets the main thread yield at await points so other work can interleave while something (network, timer) is genuinely happening elsewhere. But the code between await points still runs synchronously to completion on the main thread. Wrap a billion iteration sum loop in an with no await inside it, and it blocks exactly as hard as the non async version, the async keyword changed nothing about where the loop executes. The same is true of Promise callbacks and: all of these are scheduling tools that decide when code runs on the one thread, never where.

This is the distinction between concurrency and parallelism. Concurrency is one chef interleaving tasks, starting the braise, then chopping while it cooks, nothing truly simultaneous, just clever ordering. JavaScript's event loop gives you concurrency. Parallelism is hiring a second chef who works at the same literal instant on a separate resource. Web Workers give you parallelism: a genuinely separate OS thread, with its own call stack, running your code at the same wall clock moment as the main thread.

Why does the browser accept single threaded DOM access as the deal in the first place? Because if two threads could mutate a live document tree concurrently, the engine would need locks around every appendChild, every style read, every attribute write, enormous complexity for a payoff that a single threaded model with disciplined chunking mostly achieves anyway. The single threaded model isn't a limitation to escape; it's a deliberate trade that eliminates a whole class of race condition bugs in UI code. Your job is discipline: never hold the one thread too long.

Prove it: Build a page with a CSS spinner and a button that runs a deliberately heavy synchronous loop (summing hundreds of millions of numbers). Click it, watch the spinner freeze dead, not stutter, stop, for the loop's duration. Then wrap the identical loop in an async function and prove the freeze is unchanged. Write one paragraph explaining, in your own words, why async/await didn't help: there are no await points inside the loop, so nothing yields, so the thread stays blocked for the loop's full duration regardless of the async keyword.

Level 2, Spawn Your First Dedicated Worker.

Capability: Write, wire onmessage/postMessage on both sides from memory, know the worker's global scope, and terminate cleanly.

Concepts in this level's cluster: Worker constructor; postMessage/onmessage on both sides; worker global scope; module workers; importScripts; termination.

Teaching.

Back to the kitchen: now you hire a second chef and put them in a soundproofed second kitchen. You can't shout across, the only communication is a note through a slot in the wall. You write the note (postMessage), it slides through, they read it (onmessage), do the work, and slide a reply back. That second kitchen is a dedicated worker, and the crucial mental shift is: a worker is not a callback, not a Promise, it's an entirely separate JS execution context with its own call stack, its own event loop, its own global object, its own memory heap, genuinely running in parallel on a separate OS thread.

(or, preferably for new code, for ES module syntax) does several things immediately: creates a new OS thread, initializes a fresh JS context whose global is DedicatedWorkerGlobalScope (referenced as self, not window, window literally doesn't exist there), fetches and parses the script, and starts running it. The constructor returns immediately; your main thread code continues before the worker script has even finished loading. This is safe in practice because messages queue until the worker's onmessage handler is registered.

Communication is symmetric and always through this implicit channel: from main to worker, from worker back to main; each side listens via onmessage (property style, single handler) or (supports multiple listeners, needs explicit removeEventListener cleanup). The data crossing this boundary is not a shared reference, it's copied via the structured clone algorithm (Level 4's whole subject). For now: primitives, plain objects, and typed arrays are fine; functions and DOM nodes are not.

Classic vs. module workers: the default  uses, a synchronous, blocking script loader, no ES import/export. Module workers  get real import/export and dynamic import, but cannot use importScripts at all (throws a TypeError). Prefer module workers for new code.

Termination: from the main thread is immediate and brutal, no cleanup, in flight work discarded. from inside the worker is gentler, it lets the current task finish before shutting down, though "graceful" here still means no teardown callbacks. Failing to terminate workers you no longer need is a real resource leak (OS thread + JS context + heap all stay alive), in a component based app, terminate on unmount/teardown.

Errors: an unhandled exception inside a worker fires worker.onerror on the main thread side, delivering an ErrorEvent with message/filename/lineno. The worker keeps running after an error unless you explicitly terminate it.

Teaching notes on discipline.

Create the worker once, at startup, and reuse it, spawning a inside a click handler pays full startup cost (thread + context + parse) on every click and can leave you with many live threads. Also: workers don't correlate requests to responses on their own. If you fire two postMessage calls before the first reply arrives, both replies land via onmessage in order, and if your UI expects exactly one response you'll get confused, the basic fix is disabling the trigger while work is in flight; the robust fix (tagging messages with IDs) is formalized in Level 7.

Prove it: Move the heavy loop from Level 1 into a dedicated worker's script. Post the input to the worker, receive the summed result via onmessage, and display it. Confirm the spinner never stops, the main thread stayed free the entire time the worker computed.

Level 3, The No DOM Constraint and What Lives in a Worker.

Capability: Recite from memory what workers can't touch and why, enumerate what they can touch, and instinctively split any mixed task into a worker half and a main thread half.

Concepts in this level's cluster: why workers cannot touch the DOM; what IS available; the compute here/render there split; recognizing worker fit work.

Teaching.

Extend the kitchen analogy: the kitchen (worker) and dining room (main thread) share a building but never cross into each other's physical space except through the pass (postMessage). The DOM, document, window, every element, lives exclusively in the dining room. This is not a bug or an oversight scheduled for a future fix: it's deliberate. The DOM's invariants (layout depends on the tree, style depends on the tree, events bubble through the tree) would require a mutex around every single mutation if two threads could touch it concurrently, pure overhead for no real gain. One thread owns the tree, permanently, by design.

The global object switch makes this concrete. On the main thread, the top level this/global is Window, which mixes in a shared interface called WindowOrWorkerGlobalScope alongside a huge pile of browsing context only APIs (document, history, location read write, full navigator, alert, requestAnimationFrame, getComputedStyle). In a worker, the global is WorkerGlobalScope (specifically DedicatedWorkerGlobalScope for what you built in Level 2), referenced as self, and it implements only the shared WindowOrWorkerGlobalScope mixin plus worker specific extras, no browsing context APIs at all.

What's shared via WindowOrWorkerGlobalScope and therefore works identically in both places: fetch, setTimeout/setInterval/clearTimeout/clearInterval, queueMicrotask, atob/btoa, createImageBitmap, structuredClone, and the full crypto object including crypto.subtle.

What workers add on top: self, importScripts (classic workers only), a read only WorkerLocation, a WorkerNavigator (a trimmed Navigator: userAgent, onLine, language, hardwareConcurrency, storage), and the messaging methods (postMessage, onmessage, close).

The fuller list of what's available in a worker: fetch/WebSocket/async XMLHttpRequest for network; IndexedDB, CacheStorage, StorageManager for storage (note: not localStorage/sessionStorage, these are synchronous and explicitly excluded from worker scope); TextEncoder/TextDecoder/CompressionStream for encoding; ArrayBuffer, SharedArrayBuffer (with the right headers), all typed arrays, Blob, File for binary; OffscreenCanvas, ImageBitmap, ImageData for graphics; the full SubtleCrypto; WebAssembly; /mark/measure; MessageChannel/MessagePort/BroadcastChannel; and the Streams API.

What's absent, and why: document and window (no DOM, not the global); alert/confirm/prompt (blocking UI needs a browsing context); requestAnimationFrame/requestIdleCallback and getComputedStyle/getBoundingClientRect (no rendering pipeline hooks exist in a worker); any element level DOM method (querySelector, createElement); localStorage/sessionStorage (synchronous by spec, blocked); history/screen/opener/parent (browsing context concepts with no meaning off thread).

The compute here/render there discipline: anything that purely transforms data belongs in the worker; anything that reads or writes the DOM belongs on the main thread. The procedure: write the task in plain English, go verb by verb and ask "does this touch the DOM?", draw the boundary right before the first DOM touching verb, define the worker's contract as plain data in, plain data out (no HTMLElement, no Event, no class instance with methods, see Level 4 for why), code the worker as a pure function, and code the main thread as a render only consumer of the worker's output. If a single line does both, e.g. "read a value from an input and use it in a calculation", split it: read on main, pass the raw value, compute in the worker.

This split is good architecture, not just a workaround: it forces you to separate data pipelines from rendering concerns, which pays off even in code that never touches a worker.

Prove it: Take a task that mixes computation and DOM updates (e.g. filter+sort a large array, then render a list). Split it: the worker half does only the filter/sort and returns a plain array; the main thread half does only the rendering. Write one sentence justifying why each piece of work lives where it does.

Level 4, Structured Clone and the Serialization Toll.

Capability: Describe the structured clone algorithm precisely, what it copies, what it can't, and why postMessage is never truly free.

Concepts in this level's cluster: the structured clone algorithm; what clones and what does not; copy by value semantics; the cost of large payloads; DataCloneError.

Teaching.

Two offices on different floors, no shared filing cabinet: to move a document between them, an assistant photocopies every page and walks the copy downstairs. The original stays put; both offices now own fully independent copies. postMessage between a main thread and a worker is exactly this photocopier, and the mechanism is called the structured clone algorithm, defined in the HTML living standard (not ECMAScript), and it is not JSON. It operates directly on the engine's internal representation (no text intermediate, meaningfully faster than JSON.stringify+parse), handles circular references via a visited node map, and preserves type identity for a well defined set of built ins (a Date arrives as a Date, a Map as a Map).

What survives the boundary: all primitives except Symbol (booleans, numbers including NaN/, strings, null, undefined, BigInt); plain objects and Arrays; Map and Set; Date and RegExp (though RegExp.lastIndex is not preserved); ArrayBuffer, all typed array subclasses, DataView, Blob, File; the standard seven Error types (custom Error subclasses lose their prototype, only core name/message/stack/cause survive); and Web API types like ImageData, ImageBitmap, CryptoKey.

What throws DataCloneError: functions of any kind (no way to reproduce a closure over the originating scope in another context); DOM nodes (meaningless in a worker anyway); WeakMap/WeakSet (weak semantics can't be cloned); Symbol values (opaque identifiers with no cross context meaning, note that Symbol keyed properties are silently dropped, not errored); Proxy objects; and getters/setters/descriptors (the algorithm copies own enumerable values; a getter is evaluated once and its return value copied, the getter itself is lost). If any reachable value in the graph is non clonable, the whole call throws, synchronously, at the postMessage call site, never as a rejected Promise.

Prototype loss is the subtlest failure mode because it's not an error at all, clone an instance, and the receiver gets as a plain object, is false, is undefined. The data survives; the behavior doesn't. This means any object whose value depends on its methods must be reconstructed from serialized data independently on each side, the informal pattern for this is a DTO (Data Transfer Object): a plain, method free shape designed specifically to cross the boundary.

Copy by value is absolute: after, mutating payload on the sending side does nothing to what the worker received, there is no shared reference, no reactive binding, ever (short of the shared memory mechanism in Level 9).

The cost is real and scales with payload size and graph complexity. Rough shape (always measure your own): small plain objects (tens of properties) are sub millisecond, effectively free; objects with tens of thousands of properties enter several milliseconds; large ArrayBuffer/typed array clones scale roughly linearly with byte count and a multi megabyte binary payload can cost tens of milliseconds. Crucially, this cost is paid twice, once encoding on the sender, once decoding on the receiver, plus the allocation for the new copy, and it's synchronous: postMessage blocks the calling thread for the full clone duration before returning. Naively treating postMessage as free for large payloads recreates exactly the main thread jank you were trying to escape. Sending large data 60 times a second in a render loop, even at a "moderate" 2, 5ms per clone, can consume your entire frame budget.

This measured cost is the entire motivation for Level 5's transferables.

Prove it: Build a benchmark page that round trips payloads of increasing size through an echo worker (a small object, a 1MB Uint8Array, a 10MB Uint8Array) and chart the timing, watch the step change from "free" to "clearly expensive." Then deliberately trigger DataCloneError by posting a function and a DOM node, noting that the error throws synchronously at the call site (not as a rejected Promise, so never fires, you need try/catch).

Level 5, Transferables, MessageChannel, and Zero Copy Handoff.

Capability: Name the current transferable types, pass them correctly, understand ownership/neutering, and wire direct worker to worker channels with MessageChannel.

Concepts in this level's cluster: Transferable objects; the transfer list; ownership semantics and neutering; MessageChannel/MessagePort for worker to worker pipes.

Teaching.

Cloning a 64MB ArrayBuffer costs real time because structured clone must read every byte from one heap and write it into another, a memcpy, paid twice (out and back). Transfer replaces that copy with something closer to handing over a car key: you don't fabricate a second car, you pass ownership of the one that exists. The giver can no longer drive it.

Mechanically: postMessage's second argument is the transfer list, an array of transferable objects that appear somewhere inside the message. Objects in the list are moved, not cloned; everything else in the same message is cloned as normal, so a single call can mix cloned metadata with a transferred buffer:

The browser re points the internal memory reference from sender's heap to receiver's heap without touching a single data byte, transfer time is a function of the number of objects transferred, not their size, so a 256MB buffer transfers in roughly the same wall clock time as a 1KB one. The price: the sender's object is detached ("neutered" in older terminology) immediately after postMessage returns, before the event loop has even delivered the message. buf.byteLength becomes, buf.detached (ES2024, universally supported since 2024) becomes true, and any read/write through a typed array view over it returns or silently no ops rather than throwing.

Current transferable types (verify MDN for the authoritative, growing list): ArrayBuffer (the foundational case, reliable everywhere including Node/Deno/Bun), MessagePort, ImageBitmap, OffscreenCanvas, ReadableStream/WritableStream/TransformStream (Safari support is historically partial, verify before shipping), and media types like AudioData/VideoFrame (narrower support). SharedArrayBuffer is explicitly not transferable, transfer implies exclusive ownership, and shared buffers are designed for concurrent access; that's Level 9's separate mechanism. Typed arrays and DataView are views, not themselves transferable, you transfer the underlying:

ES2024 also added for in process ownership transfer without a worker at all, useful for sealing buffers before handing them to untrusted code.

MessageChannel creates a pair of entangled MessagePorts (port1, port2), anything posted to one arrives at the other. Ports are dormant until is called explicitly, or implicitly by assigning onmessage (using instead requires the manual start call, a classic silent failure trap). Because MessagePort is itself transferable, you can hand one port to worker A and the other to worker B, and thereafter they talk directly, the main thread is no longer a required hop and pays zero ongoing dispatch cost for that channel. This is how you escape the default main thread as hub topology (main becomes worker A becomes main becomes worker B) for genuinely peer to peer worker communication.

Prove it: Re run the Level 4 large payload benchmark using a transferred ArrayBuffer instead of a cloned one; show transfer time stays near constant across sizes where clone time grew linearly, and confirm the sender's byteLength drops to immediately. Then wire two workers together via MessageChannel so worker A generates data and sends it straight to worker B without the main thread relaying it.

Level 6, When Offloading Helps vs. Hurts.

Capability: Own an honest, measured cost model; know the main thread yielding alternatives; correctly classify latency bound vs. throughput bound work.

Concepts in this level's cluster: the decision calculus; yielding on the main thread as a competing strategy; worker startup cost; latency bound vs throughput bound; what NOT to put in a worker.

Teaching.

The prep cook analogy: hiring a prep cook only helps if the prep work is substantial and the shouting through the pass overhead doesn't exceed the time saved. If prep takes 2 seconds and coordination takes 3, you've made the kitchen slower. Workers are exactly this: the round trip (spawn or dispatch, serialize, compute, serialize back, receive) has a fixed cost regardless of task size, and the worker only wins when compute time is large relative to that fixed cost.

Three taxes, always paid:
Startup tax (one time per worker): fetching/parsing the script, initializing an isolated JS context, allocating a heap, registering with the OS scheduler, typically single digit to tens of milliseconds on modern desktop hardware, worse on low end mobile. There is no "warm" fast path for spinning up a new worker; a long lived pool (Level 8) is how you amortize this.
Serialization tax (per message): the structured clone cost from Level 4, blocking the sending thread before the worker ever sees the data. Rough empirical shape: 1,000 keys is sub millisecond, 10,000 keys is a few milliseconds, 100,000 keys can be 30, 60ms, all before the worker has done anything.
Thread scheduling tax (ongoing): real hardware parallelism requires actual free cores; two threads can still contend for cache lines and memory bandwidth, and on a single core or heavily loaded device your "parallel" worker may just queue behind other work.

The competing strategy is cooperative yielding on the main thread, breaking a long computation into chunks small enough to fit under the long task threshold (a common heuristic: keep each chunk under 50ms, or yield every 5ms of elapsed work), returning control to the event loop between chunks so input and paint get a turn. The modern toolkit: (resumes at the front of the task queue, the clean, correct choice, well supported in Chromium, verify Firefox/Safari status), (explicit // priorities, Chrome 115+), requestIdleCallback (genuinely deferrable background work only, unreliable latency, no Safari support without a polyfill as of this writing), and (poll mid loop whether to bail early, Chromium only, API placement may shift).

Latency bound vs. throughput bound is the key classification. Throughput bound work (image encoding, hashing, large scale JSON diffing) is bottlenecked on raw CPU time, a worker can genuinely run this in parallel with everything else, and it wins if compute dominates serialization. Latency bound work (responding to a click, reading a form field, anything that must produce visible output fast) is hurt by workers, because message round trips add latency on top of an already tight budget, and DOM access is impossible there regardless.

The procedure: profile first (find the actual long task in DevTools Performance, don't guess); classify the work (does it touch the DOM, if yes, stop, it can't go in a worker; is the output payload large, estimate its clone cost; is it genuinely parallelizable or sequential with frequent main thread decisions); estimate serialization cost explicitly with structuredClone + on both the input and expected output; try yielding first if the task is sequential; only then benchmark the actual worker overhead (startup + serialization + compute + round trip) and compare it honestly to current main thread blocking time, the worker only wins if round trip time is less than current blocking time and the user can meaningfully interact during the worker's compute window; finally, document the decision with numbers so it isn't re litigated later without data.

Three worked verdicts illustrate the rubric:
Worker wins: a 4K image histogram ( 180ms compute, binary input transferable at near zero cost, tiny output), compute vastly exceeds overhead, no DOM dependency, true parallelism achieved.
Yielding wins: sorting 5,000 report objects for display ( 3ms sort, but 8, 15ms just to clone the objects to a worker), serialization alone costs more than the entire computation, and DOM rendering is unavoidably main thread anyway; chunk the render loop with instead.
Worker loses: diffing two 2MB JSON snapshots ( 40ms compute, but 90, 120ms just to clone both states to the worker), total wall clock with a worker is 3, 4 no the synchronous cost; the fix isn't a worker, it's redesigning the data flow (keep worker resident state and send only deltas, or restructure the transport as binary diffs).

Prove it: Produce a written decision rubric (table or flowchart) and back it with three measured cases of your own, one clear worker win, one clear yield win, one worker loss due to serialization, each verdict justified by actual numbers, not intuition.

Level 7, Comlink Style RPC Ergonomics.

Capability: Explain the raw postMessage ergonomic problem, use Comlink's core API from memory, and name exactly where the RPC illusion leaks.

Concepts in this level's cluster: the raw postMessage ergonomics problem; RPC via ES Proxy; Comlink's expose/wrap/proxy/transfer; custom transfer handlers; leaky abstraction caveats.

Teaching.

A raw postMessage exchange forces you to reinvent RPC by hand every time: assign a monotonic ID to each call, store in a Map keyed by that ID, dispatch on the worker side through a growing switch on a method string, and correlate the reply back to the right Promise. It works, but it's boilerplate you write on every project, and it multiplies fast the moment you need callbacks or stateful class instances.

Comlink (Google Chrome Labs) removes the ceremony with ES Proxy. installs a listener on the worker's endpoint (defaulting to self) that dispatches incoming calls against value (a plain object, class, function, or instance). on the caller side returns a Proxy whose every property access and method call is silently turned into a tagged postMessage round trip returning a Promise. Concretely, triggers: a get trap on returning another callable Proxy; calling it triggers the apply trap, which serializes and posts it; the worker's Comlink runtime looks up on the exposed object, calls it, posts back; the main thread Promise resolves. Every single operation is a full round trip, no caching, no batching. proxy.a.b.c is three separate round trips, not one.

Because functions aren't structured cloneable (Level 4), you cannot hand a plain callback into a worker method, solves this by creating its own internal MessageChannel, exposing your function on one port, and sending the other port across. The receiver gets a live proxy back to your function, and calling it triggers another round trip in the opposite direction. The cost: every proxy wrapped callback keeps its MessageChannel alive until explicitly released, forgetting to release it, especially inside a loop or interval, is the most common Comlink memory leak.

is how you force zero copy handoff (Level 5) through the RPC layer, Comlink does not auto detect transferables inside your arguments, so a bare ArrayBuffer argument gets fully cloned unless you wrap it:

For types that are neither cloneable nor natively transferable, registers a custom marshaling strategy, both sides must register the identical handler before any message using it is sent. Comlink's own built in proxy mechanism is itself just an entry in this same registry.

Finally, sends an explicit cleanup message and closes the underlying port, letting both ends be garbage collected, do this explicitly; relying on WeakRef based auto release (which some Comlink versions attempt) is not a production guarantee.

Where the leaks show through (the pitfalls that matter most): every property access is its own round trip, so then then is three trips, design your worker API to return aggregated objects from single calls instead; you can't destructure a proxy synchronously ( throws, because sum is itself a Proxy, not a function, call through the proxy directly); everything is a Promise even for operations that are trivially synchronous inside the worker; and high frequency callbacks (a tight per iteration progress report) will visibly destroy throughput, because each invocation is a full postMessage round trip, fine for a 60fps progress bar, catastrophic for a per iteration inner loop callback (use return values or shared memory, Level 9, for that case instead).

Prove it: Replace a hand rolled switchboard worker (type string dispatch, manual ID correlation) with a Comlink wrapped API so the main thread calls directly. Include one call that passes a callback via Comlink.proxy and one that forces a transferable with Comlink.transfer. Then write one paragraph naming the two places you personally hit the abstraction leaking through.

Level 8, Worker Pools and Task Scheduling.

Capability: Explain why a pool beats one worker or worker per task, size a pool from navigator.hardwareConcurrency, and implement queueing, backpressure, cancellation, and error propagation correctly.

Concepts in this level's cluster: why a pool; navigator.hardwareConcurrency; fixed pool + task queue; dispatch strategies; backpressure and cancellation; transferable aware payloads; head of line blocking.

Teaching.

A restaurant doesn't hire a new cook per order (worker per task wastes startup cost every single time) or run the whole kitchen through one cook (a single persistent worker serializes everything, forfeiting parallelism). It staffs a fixed number of cooks sized to real capacity, posts orders on a board, and each cook grabs the next ticket the instant they're free. That's a worker pool: N long lived workers plus a task queue, amortizing the tens of milliseconds startup cost across the pool's entire lifetime rather than paying it per task.

navigator.hardwareConcurrency reports the number of logical processors the browser is willing to expose, available both on the main thread and inside workers (via WorkerNavigator). Two caveats matter: browsers may deliberately under report for privacy/safety (Safari on Apple Silicon has historically halved the real count), so treat it as a recommendation, never a hard ceiling; and it can theoretically be /undefined in unusual embeddings, so always guard. A common production pattern also caps the top end, since spinning up 32 threads on a high end workstation wastes memory without proportional throughput gain for typical browser workloads.

The pool's method always returns a Promise. If a worker is idle, dispatch immediately; otherwise push a deferred object onto a FIFO queue. When any worker finishes, pull the front of the queue and dispatch to that now idle worker. This is structurally identical to a thread pool in any language, the novelty here is just expressing it with Promises instead of OS primitives.

Dispatch strategies: round robin (simple, ignores actual load, fine for uniform task durations) versus least busy/shortest queue (route to whichever worker has fewest in flight tasks, matters for heterogeneous task durations; in a simple one task per worker pool this degenerates to "find any idle worker," which the queue already handles). For most real pools, a single global queue with any idle worker dispatch is correct and simplest.

Backpressure is the signal back to callers that the queue is too deep. Without it, a fast producer fills the queue unboundedly, holding memory for tasks whose results may already be irrelevant by the time they'd run. Options range from a hard maxQueueSize cap that rejects new submissions immediately, to exposing a live queueDepth property callers can check, to an ergonomic that resolves once the queue empties (more natural for batch processing scenarios than for UI triggered work).

Cancellation should be cooperative, not destructive. AbortSignal is itself transferable in modern browsers, meaning it can ride along in a postMessage without being cloned, so a dispatched worker can check signal.aborted between computation steps and bail early rather than finishing work nobody wants. For tasks still sitting in the queue, cancellation is even simpler: on abort, splice the task out and reject its Promise immediately without ever touching a worker. Never use for per task cancellation, it's a sledgehammer that kills the worker's process entirely and shrinks the pool permanently; reserve terminate for full pool shutdown (or, if a runaway task truly must be killed mid flight, terminate that one worker and immediately spawn a fresh replacement to keep pool size constant).

Error propagation needs an explicit protocol, because a worker's uncaught exception surfaces as worker.onerror on the main thread side with no automatic link back to which in flight task caused it. The standard fix: have the worker itself post back for caught errors (matched by task ID like a normal result), and store an activeTaskId on each pool slot so the onerror handler for genuinely uncaught exceptions can still look up and reject the right pending Promise, clear the slot, and return the worker to the idle pool rather than leaving that Promise hanging forever.

Head of line blocking: because each worker executes its tasks sequentially, one 10 second task ahead of ninety nine 1 millisecond tasks starves all of them on that worker. Mitigations: size the pool so other workers can absorb the fast tasks while one is occupied; decompose genuinely long tasks into incrementally postable chunks; or route different task classes ("heavy" vs. "light") to separate pools entirely so one class can never starve the other.

Prove it: Build a reusable WorkerPool class that self sizes to hardwareConcurrency, accepts tasks returning Promises, distributes them, surfaces per task errors without killing the pool, and supports AbortSignal cancellation. Measure throughput scaling from 1 worker up to hardwareConcurrency workers on a CPU bound task (e.g. repeated Fibonacci) and confirm the scaling curve approaches linear before flattening at the hardware ceiling.

Level 9, Shared Memory: SharedArrayBuffer, Atomics, and Cross Origin Isolation.

Capability: Explain why SharedArrayBuffer requires cross origin isolation, use Atomics correctly for lock free and blocking coordination, and know exactly when the complexity is worth it.

Concepts in this level's cluster: SharedArrayBuffer; the Atomics API; data races and torn reads; Atomics.wait/notify; cross origin isolation as prerequisite; COOP + COEP; self.crossOriginIsolated; when shared memory is worth the complexity.

Teaching.

Everything so far has been message passing: each side gets its own private copy, so there's no shared state to corrupt, safety essentially by construction. SharedArrayBuffer breaks that model on purpose: it's one region of raw bytes, and both the main thread and a worker hold a live reference to the same memory. No copy on send, no copy on receive, a write in one thread is instantly visible in the other, with no intermediary. Think of it as two people editing the same Google Doc simultaneously rather than mailing each other separate copies: extremely efficient for high frequency coordination, but now both parties can try to touch the same word at once, and without a coordination discipline the result is garbage.

Why it was disabled and how it came back. In January 2018, the Spectre/Meltdown disclosures showed that SharedArrayBuffer plus a worker incrementing a counter in a tight loop makes a near perfect high resolution timer, an attacker can use that timer alongside speculative execution side channels to leak cross origin memory. Browsers pulled SharedArrayBuffer from every origin immediately. It came back gated behind cross origin isolation: a browser enforced guarantee that your page's browsing context group contains only same origin documents you trust, so there's no cross origin secret nearby to exfiltrate even if the timing side channel exists. Two response headers create this state:

COOP  puts your document in its own browsing context group, severing window.opener links to cross origin poppers. COEP  blocks any cross origin subresource that hasn't explicitly opted in via (CORP) or CORS, meaning fonts, images, scripts, and iframes from third parties that predate these headers will simply fail to load. An alternative COEP value, credentialless, relaxes this for no cors loads (images/media) at the cost of stripping cookies from those requests, useful for embedding third party assets that will never add CORP headers, useless for anything needing credentials. Only when both headers are correctly set does self.crossOriginIsolated return true in both window and worker scopes, unlocking SharedArrayBuffer construction and restoring full precision. This is a hard deployment gate, not a code level toggle: if your CDN or reverse proxy can't set these headers, the entire shared memory design is blocked before you write a line of code, verify the deployment environment first.

The correctness price is data races. Plain typed array reads/writes carry no formal memory ordering guarantee, a 64 bit write may decompose into two bus transactions, and a concurrent read between them yields a torn read: a value assembled from bytes written by two different in progress writes, something no thread ever actually stored. SharedArrayBuffer is sent via postMessage without a transfer list (both sides end up referencing the same memory, never put a SharedArrayBuffer in the transfer list; it has no single owner to transfer, and most browsers throw DataCloneError if you try).

Atomics is the entire defense. Atomics.load/ give sequentially consistent single value reads/writes with acquire/release semantics; Atomics.add//// give atomic read modify write; Atomics.compareExchange gives lock free compare and swap, the foundation of lock free algorithms; blocks the calling thread until the watched slot changes, modeled directly on Linux futexes, and critically cannot be called on the main thread (blocking the main thread would freeze the entire browser: input, rendering, everything); Atomics.waitAsync is the non blocking, Promise returning variant safe to call anywhere, including the main thread, and became broadly available across major browsers in late 2025; wakes threads parked in wait/waitAsync on that index, and is a silent no op if nothing is currently waiting there.

The JavaScript memory model is formally sequentially consistent for data race free programs (SC DRF): if every shared access goes through Atomics, the whole execution behaves as if there's one global interleaving order you can reason about normally. The instant you introduce even one unsynchronized shared access, the spec gives no guarantees about what any thread observes, you cannot mix plain array access and Atomics on the same shared index from different threads and expect coherent behavior. Pick the atomic discipline for any genuinely shared, genuinely written to slot and never deviate.

The classic coordination pattern (a "handshake"): producer writes the actual data first with Atomics.store, then writes a state/flag value last and calls Atomics.notify, write data then flag is a publish barrier, ensuring the consumer never observes the flag flip before the data it protects is actually there. The consumer calls wait/waitAsync with the flag's current expected value; if the producer already flipped it before the consumer reached wait, the wait call sees a mismatch and returns immediately rather than parking forever (this "notify before wait" ordering is what prevents a lost wakeup).

Cross origin isolation has real deployment fallout beyond just the two headers: every third party subresource under must add or CORS headers, or it silently fails to load, auditing and possibly negotiating with CDNs and analytics vendors becomes real engineering work.

When is this worth it? Multi threaded WebAssembly (Wasm threads share memory internally via SharedArrayBuffer and require cross origin isolation to function at all), audio ring buffers, and genuinely high frequency real time simulations where message passing latency is unacceptable. For nearly everything else, one shot transformations, infrequent updates, moderate data volumes, plain postMessage (with transferables where the data is large and binary) is simpler, safer, and often just as fast; shared memory only wins when coordination frequency or data volume genuinely dwarfs the complexity cost.

Prove it: Stand up a cross origin isolated local page (confirm ), create a SharedArrayBuffer, share it with a dedicated worker, coordinate access with Atomics including a full wait/notify handshake, and write up one concrete data race you had to defend against and exactly how Atomics closed the hole.

Level 10, Architecting the Multi Context App.

Capability: Command the full worker taxonomy, place every workload in the correct execution context, defend each boundary against the cost model, and own debugging and graceful degradation end to end.

Concepts in this level's cluster: the full worker taxonomy; dedicated vs shared vs service workers vs worklets; OffscreenCanvas; composing pools + RPC + transferables + shared memory; debugging across contexts; graceful degradation.

Teaching.

A busy professional kitchen has one pass, the single point where finished plates leave for the dining room, and specialized stations feeding it: prep, grill, pastry, each with its own schedule, communicating only through tickets and finished handoffs, never shouting raw ingredients across the room. Your app's main thread is the pass: it alone touches the DOM and responds to input, and every millisecond it spends elsewhere costs the user. Every other context, dedicated workers, shared workers, service workers, worklets, OffscreenCanvas render loops, is a station that exists purely to keep the pass clear. By this level the question isn't "should I use a worker", it's which context is correct for this specific workload, what does the handoff cost, and can I defend the choice?

The full taxonomy, precisely:

Dedicated workers, one to one with the page that spawned them, own event loop, own DedicatedWorkerGlobalScope, no DOM. This is everything you built in Levels 2, 8: the general purpose compute offload tool.

Shared workers, any same origin page constructing a SharedWorker with the same URL gets a handle to the same running instance. Connections arrive through the onconnect event, each yielding a fresh MessagePort (remember: is required when assigning onmessage as a property is skipped in favor of addEventListener). State outlives any single tab, close the last connected tab and the shared worker is eventually torn down; open a new one and it reconnects to the same instance. This is the right tool for cross tab coordination (a shared cache, a live cursor registry, a shared WebSocket), never for raw compute offload, since it isn't one to one with any page. Support has had real historical gaps, notably in Safari and some mobile browsers, verify current status before depending on it.

Service workers, emphatically not a compute tool. A service worker is a network proxy sitting between your app and the network: it intercepts fetch, manages the Cache API, enables offline support and push notifications. It has a strict lifecycle (install becomes activate becomes fetch) fully controlled by the browser, can be terminated at any idle moment, and must never be assumed to hold in memory state between activations, persist anything that matters to IndexedDB or Cache Storage. Treating a service worker as a background compute thread is the single most common architectural error in this space.

Worklets are tiny, tightly sandboxed contexts that hook into a specific rendering pipeline stage; you don't postMessage to them freely and the browser fully controls their lifecycle. Audio Worklet (AudioContext.audioWorklet.addModule) runs sample level DSP on the real time audio rendering thread, your process method receives/returns Float32Array buffers, must never allocate or block, and communicates real time parameters via AudioParam (thread safe, sample accurate) rather than postMessage, reserving the worklet's port for non real time configuration only. Paint Worklet (CSS.paintWorklet.addModule, CSS Houdini) implements custom style painting via registerPaint, runs during the paint phase with a PaintRenderingContext2D, is synchronous only with no DOM access, production viable in Chromium, spotty elsewhere. Animation Worklet and Layout Worklet are timeline synced and custom layout respectively, both still largely experimental, treat as progressive enhancement only.

OffscreenCanvas is not a worker type, it's a transferable rendering surface usable inside any worker. Two paths to one: construct directly in a worker, or detach an on page via and transfer the result into a worker. Once transferred, the main thread permanently loses direct rendering access to that canvas, all draws must happen in the worker, which can freely use requestAnimationFrame (available in workers specifically for this purpose), 2D, WebGL, or WebGPU contexts. WebGL/WebGL2 in OffscreenCanvas has been broadly available since March 2023; the 2D context has strong Chrome/Firefox support with Safari lagging, check current tables and feature detect via.

The cost model composes across the whole system, and by this level you should read it fluently: Main becomes Dedicated Worker via clone is O(data size) per call; via transfer is O(1) but the sender loses the reference; SharedArrayBuffer reads/writes are O(1) always but demand Atomics discipline and the cross origin isolation deployment gate; Main becomes Service Worker is network path latency with no direct compute channel; Main becomes Paint Worklet is a single CSS custom property value per paint; Main becomes Audio Worklet is lock free AudioParam plus an occasional MessageChannel config message; Main becomes OffscreenCanvas Worker pays a one time transfer, then renders off thread indefinitely. The architectural principle underlying all of it: minimize message frequency, maximize work per message. A worker that gets one message, computes for 200ms, and replies once is a clean win; a worker exchanging a message every animation frame to do 1ms of work each time is pure overhead.

The design procedure: enumerate every workload the app performs, specifically (not "handle rendering" but "cluster 10,000 markers on pan/zoom"); classify each on compute duration versus data crossing cost, short compute small data stays on the main thread (with scheduling APIs if needed), long compute small data is a dedicated worker, long compute large binary data is a worker plus transferables, high frequency shared binary with real coordination needs is SharedArrayBuffer plus Atomics (only if cross origin isolation is achievable in your deployment), cross tab shared state is a shared worker, network/offline/push is a service worker, per frame rendering is OffscreenCanvas in a worker, per repaint CSS effects are a Paint Worklet, real time audio is an Audio Worklet; draw the contexts as boxes and label every arrow between them with payload shape, size, and frequency; apply the cost model to each high frequency arrow and eliminate or batch any that don't pay for themselves; flag every SharedArrayBuffer dependency as a deployment prerequisite and verify it's actually achievable before writing code; design an explicit degradation path for every context (feature detect at the call site, define a real fallback, and actually test it, a silently blank canvas is worse than a slightly janky one); and finally write it all up as an Architecture Decision Record: workload, chosen context, rejected alternatives with reasons, cost justification, degradation plan.

A worked example thread runs through: a collaborative map annotation tool routes marker clustering to a dedicated worker pool (40ms compute justifies the near zero transfer cost of a Float32Array of positions), rendering to OffscreenCanvas in a worker (frees 8ms/frame on the main thread, with cluster centroids piped directly from the clustering worker to the render worker over a MessageChannel, bypassing main entirely), cross tab cursor sync to a shared worker (needs a single authoritative connection registry that BroadcastChannel alone can't provide, with BroadcastChannel as the degradation path if SharedWorker is unavailable), tile caching to a service worker (the textbook use case: network proxy plus Cache API, explicitly not holding in memory state between activations), audio pings to an Audio Worklet (real time, allocation free, AudioParam driven), and selection styling to a Paint Worklet (with a static CSS class fallback for browsers lacking Houdini support).

Debugging across contexts requires deliberate infrastructure, because the standard console/breakpoint experience is scoped to one context at a time. In Chrome DevTools, each dedicated and shared worker gets its own debugger target under Sources becomes Workers, fully steppable; service workers live under Application becomes Service Workers; audio worklets attach as their own Sources target. Ensure your bundler (Vite, webpack, esbuild) emits source maps for worker entry points specifically, a worker bundle without maps means debugging minified code with zero context. Adopt a traceId convention: generate a correlation ID at the call site, echo it back in every response, and you can grep console output across every context boundary to reconstruct a full causal chain. In the Performance panel, postMessage sends and receives appear as tasks on their respective thread lanes, large serialization tasks mean your payload needs transferables or shared memory; large gaps between dispatch and handler execution mean a flooded queue or a busy worker event loop. Never console.log inside an Audio Worklet's process in production, it allocates and can cause audible glitches; validate DSP math as a pure function in isolation first.

Graceful degradation follows one repeating pattern: feature detect at the call site (not at module load), define a fallback that's worse but not broken, test the fallback path explicitly during development (temporarily deleting Worker/SharedWorker/transferControlToOffscreen in a dev build is a legitimate way to force the path, never ship that deletion), and never degrade silently in a way that confuses the user. Concrete mappings: no Worker becomes synchronous main thread execution chunked with requestIdleCallback/scheduler.postTask; no SharedWorker becomes BroadcastChannel pub/sub, losing the authoritative registry; no OffscreenCanvas transfer becomes main thread canvas render loop; no AudioWorklet becomes pre generated AudioBuffer playback; no CSS.paintWorklet becomes static CSS class; missing COOP/COEP becomes no SharedArrayBuffer, redesign around transferables; failed service worker registration becomes app works online only, cache misses gracefully.

Prove it: Produce a full Architecture Decision Record for a non trivial app of your choosing. For every workload, name the execution context, justify it explicitly against the serialization/coordination cost model from Levels 4, 5 and 9, name the rejected alternatives and why they lost, and include both a debugging plan (how you'll trace issues across the specific contexts you chose) and a degradation plan (what happens, concretely, when each required feature is unavailable). Write it as something you'd defend line by line to a skeptical staff engineer.

Glossary.

Animation Worklet, CSS Houdini worklet running scroll linked/procedural animation logic near the compositor thread. Still a working draft with limited support; verify before production use.

ArrayBuffer, Fixed length raw binary buffer with no direct read/write methods of its own; accessed via typed array views or DataView. A core transferable type.

Atomics, Built in object providing atomic read modify write operations over SharedArrayBuffer backed typed arrays, preventing torn reads across threads.

Atomics.wait / Atomics.notify, Paired blocking synchronization: wait parks the calling thread until a watched value changes (forbidden on the main thread); notify wakes threads parked on that value. Atomics.waitAsync is the non blocking, main thread safe variant.

AudioWorklet, Worklet replacing ScriptProcessorNode for real time audio DSP on the dedicated audio rendering thread; registered via.

Backpressure, Flow control that signals a producer to slow down when a consumer (e.g. a worker pool's queue) can't keep up.

Blocking, Any operation occupying the single JS thread, preventing input handling and rendering from proceeding.

Call stack, The structure tracking active function execution; while non empty, the event loop cannot yield to rendering or input.

Comlink, A thin RPC layer (Google Chrome Labs) over postMessage, using ES Proxies so remote worker calls read like local async method calls.

Comlink.expose / wrap / proxy / transfer / releaseProxy, expose publishes an object from inside a worker; wrap returns the calling side Proxy; lets a callback cross the boundary as a live remote handle; forces zero copy handoff through Comlink; releaseProxy explicitly tears down the underlying channel.

Concurrency vs. Parallelism, Concurrency: multiple tasks interleaved on one thread (the event loop). Parallelism: tasks genuinely executing simultaneously on separate cores (what workers provide).

COOP / COEP / CORP, HTTP response headers gating cross origin isolation. COOP  isolates the browsing context group. COEP ( or credentialless) blocks non opted in cross origin subresources. CORP  is set on a resource to permit that embedding.

crossOriginIsolated, self.crossOriginIsolated, true only when both COOP and COEP are correctly set; gates SharedArrayBuffer and full precision timers.

Data Race, Concurrent access to the same memory by multiple threads, with at least one write, unsynchronized by Atomics, undefined behavior, can produce torn reads.

DataCloneError, DOMException thrown synchronously when structured clone hits a non cloneable value (function, DOM node, Symbol, WeakMap/Set, etc.).

Dedicated Worker / DedicatedWorkerGlobalScope, A Worker tied to a single creating page; its global scope (self), analogous to window but with no DOM.

Detached / Neutered Buffer, A transferable object after its ownership has moved away; byteLength becomes 0, further access throws or no ops.

ES Proxy, Built in object intercepting fundamental operations (get/set/apply/etc.) via handler traps; the mechanism underlying Comlink's remote call illusion.

Event Loop, The runtime's core scheduling cycle: dequeue a task, run to completion (no preemption), flush microtasks, maybe render, repeat.

Feature Detection, Checking whether an API exists (, self.crossOriginIsolated) before using it, enabling graceful fallback.

Frame Budget, Time available per display refresh for all rendering work; 16.7ms at 60Hz, tighter at 120Hz; a practical JS only budget is smaller still.

Graceful Degradation, Designing a feature to work fully where supported and fall back to a lesser but functional path elsewhere.

Head of Line Blocking, One slow task occupying a worker delays all subsequent queued tasks behind it.

ImageBitmap, A transferable, decoded, GPU ready bitmap created via.

importScripts, Synchronous script loader available only in classic (non module) workers; unavailable in module workers, which use import instead.

isInputPending; lets a running loop poll whether to yield early for pending user input.

Main Thread, The single JS execution thread handling script, DOM events, layout, and paint for a browser tab.

Memory Ordering, Rules governing when one thread's writes become visible to another's reads; Atomics enforces sequential consistency guarantees that plain access does not.

MessageChannel / MessagePort, MessageChannel creates a pair of entangled MessagePorts; each port exposes postMessage/onmessage and is itself transferable, enabling direct context to context pipes.

Module Worker; supports ES import/export; cannot use importScripts.

navigator.hardwareConcurrency, Reported logical core count, used to size worker pools; may be under reported for privacy; always guard against 0/undefined.

OffscreenCanvas, A canvas usable off the main thread inside a worker; obtained via direct construction or.

onmessage, Event handler firing on message receipt on Worker, worker global scope, or MessagePort.

Paint Worklet, CSS Houdini worklet (CSS.paintWorklet.addModule) implementing custom style painting via registerPaint.

postMessage, The core cross context send API; serializes via structured clone unless items are listed in the optional transfer list.

requestIdleCallback, Schedules a callback for browser idle time; a deferral tool, not a parallelism tool; not universally supported.

Round Trip Latency, Total elapsed time from postMessage send to reply receipt, including two serialization passes.

RPC over postMessage, Layering request/response correlation (IDs, dispatch, Promise resolution) on top of raw postMessage; what Comlink automates.

scheduler.postTask / scheduler.yield, Modern main thread scheduling APIs: postTask runs a callback at an explicit priority; yield cooperatively yields and resumes at the front of the queue.

Serialization Cost, CPU time and allocation required to structured clone a value across a thread boundary; scales with size/complexity; the reason transferables and shared memory exist.

Service Worker, A network proxy worker intercepting fetch, backing offline/cache/push; not a compute tool; has a strict install/activate/fetch lifecycle and may be terminated between activations.

self, The implicit global inside any worker, equivalent in role to window but without any DOM APIs.

Shared Worker, A worker instance shared across all same origin connecting pages/tabs, reached via onconnect issued MessagePorts; for cross tab shared state, not compute offload.

SharedArrayBuffer, A buffer whose memory is genuinely shared (not copied) across threads; requires cross origin isolation; cannot be transferred, only shared by reference.

structured clone algorithm, The HTML spec deep copy procedure underlying postMessage, structuredClone, and IndexedDB storage; handles cycles and many built ins, cannot handle functions/DOM nodes/Symbols.

Task Queue, The event loop's source of work items; long tasks in the queue delay everything behind them.

torn read, A shared memory read observing a partially written, never actually stored value, from unsynchronized concurrent access.

transfer list / transferable objects, The second postMessage argument naming objects to move (not copy); current examples: ArrayBuffer, MessagePort, ImageBitmap, OffscreenCanvas, several stream types, some media types, check MDN for the current list.

transferControlToOffscreen, HTMLCanvasElement method detaching an on page canvas's rendering control into a transferable OffscreenCanvas; the main thread permanently loses direct draw access afterward.

typed array, Family of structured views (Uint8Array, Float32Array, etc.) over an ArrayBuffer; the buffer transfers, the view itself does not.

WebAssembly threads, Multi threaded Wasm execution sharing memory via SharedArrayBuffer, backed on the web by Workers, requiring cross origin isolation.

Worker constructor; options includes, credentials, and name (useful for DevTools labeling).

worker pool, A fixed, reusable set of long lived workers amortizing startup cost across many tasks via a shared queue, typically sized near hardwareConcurrency.

Worklet, A lightweight, browser lifecycle controlled execution context hooking into a specific rendering pipeline stage (audio, paint, animation, layout); not general purpose, cannot be freely messaged like a worker.

zero copy transfer, Moving ownership of underlying memory between threads without copying bytes; transfer time is effectively O(1) in size rather than O(n).


Part 5. Why The Main Thread Is Precious.

Why the Main Thread Is Precious.
One thread rules them all: JavaScript on the page shares a single thread with rendering and input, block it, and everything freezes.

Tier: Beginner Lesson handle: A page with a button that runs a heavy synchronous loop on click; the reader observes the spinner freeze and articulates in plain English why async/await would not fix it.

Intuition.

Picture a restaurant with exactly one chef. That chef handles every task: taking your order, chopping vegetables, plating dishes, and cleaning the counter. No task can happen in parallel, the chef must finish one thing before starting the next. If someone orders a twenty minute slow braised beef at rush hour, the kitchen is stuck. Every other diner waits. The manager can shout "expedite!" all they want, but there is still only one chef.

Your browser's main thread is that chef.

The main thread is responsible for:
Executing every line of your JavaScript
Responding to click, keydown, scroll, and pointer events
Running CSS transitions and animations
Computing layout (where does each element sit on screen?)
Painting pixels to the screen
Compositing layers

These jobs do not happen on separate threads in a typical web page. They share one call stack, one event loop, one set of hands. When your JavaScript is running, the browser cannot process a click event. When the browser is processing a click event, your JavaScript is not running. Everything interleaves, but never in parallel.

This is not a design flaw. It is a deliberate trade off that makes the web vastly simpler to program. If DOM mutations happened on multiple threads simultaneously, you would need locks, mutexes, and race condition analysis for every line of UI code. The single threaded model eliminates an entire class of bugs. The cost is that you must be disciplined about how long you hold the thread.

The moment you write a synchronous loop that runs for more than a fraction of a second, you have effectively locked the chef in the walk in freezer. The dining room grinds to a halt.

What's Actually Happening.

The Event Loop.

The browser runs an event loop, an infinite cycle that looks roughly like this:

Step 2 is the critical phrase: run it to completion. JavaScript has no preemptive scheduling. The browser cannot interrupt a running task to do something else. If your task takes 3 seconds, the event loop is stuck at step 2 for 3 seconds. Steps 3 and 4, the paint, never get a chance to run. The screen freezes. Inputs queue up but are never dispatched.

The Frame Budget.

Modern displays typically refresh at 60 Hz, which means the browser has roughly 16.7 milliseconds per frame to do everything: run JavaScript, recalculate styles, compute layout, paint, and composite. In practice, because the browser has its own housekeeping overhead, your JavaScript budget per frame is closer to 10, 12 ms if you want smooth animation. (At 120 Hz displays, now common on mobile flagships and high end laptops, that budget halves to roughly 8 ms.)

If your JavaScript task exceeds that budget, the browser misses its deadline. Instead of showing a fresh frame, it simply re displays the previous one. Motion stutters. Animations freeze. Input feels laggy. This is called a dropped frame or jank.

A task that holds the main thread for hundreds of milliseconds or seconds is called a long task. Long tasks are the primary cause of poor Interaction to Next Paint (INP), Google's core responsiveness metric. The browser's DevTools Performance panel flags tasks over 50 ms in red precisely because they start to produce perceptible jank.

The Rendering Pipeline Steps.

When the browser does get a render opportunity (step 4 of the event loop), it runs through a pipeline:
JavaScript, event handlers, rAF callbacks
Style, recompute which CSS rules apply to which elements
Layout, compute the geometry of every element (positions, sizes)
Paint, fill in the pixels for each layer
Composite, assemble layers and hand them to the GPU

Every step in this pipeline runs on the main thread (with the exception of compositing, which is partly GPU side). If JavaScript in step 1 runs for 500 ms, none of steps 2, 5 happen during that time. The visual output is frozen.

Why async/await Does Not Help.

This is the most important misconception to dissolve, because async/await looks like it should help.

async/await is syntactic sugar over Promises. It makes asynchronous I/O feel synchronous to read, but it does not create new threads. When you await a network request, the main thread is free during the wait, it can handle input and paint frames, because the "waiting" part is handled by the browser's networking subsystem, which runs off the main thread already. Your JavaScript has genuinely paused and yielded control back to the event loop.

But await only yields at await points. The code between await statements runs synchronously on the main thread, to completion, just like any other task. If you wrap a million iteration loop in an async function and never await anything inside it, the entire loop runs as one uninterrupted synchronous chunk. The async wrapper is irrelevant. The main thread is blocked for exactly as long as the loop takes.

Calling mightLookAsync will freeze your browser just as surely as calling a plain synchronous function. The async keyword changed nothing about where or how that loop executes.

async/await is a tool for managing I/O concurrency, waiting for multiple network responses without nesting callbacks. It is not a tool for parallel computation. For parallel computation, for putting a second chef in the kitchen, you need a Web Worker.

Concurrency vs. Parallelism.

These terms are often conflated. They are distinct:
Concurrency: multiple tasks are in progress at the same time, but not necessarily running at the same time. The chef starts the braise, then turns to chop vegetables while it cooks. One chef, interleaved work. JavaScript's event loop gives you concurrency: it interleaves I/O callbacks and event handlers so the thread is never idly waiting.
Parallelism: multiple tasks run simultaneously on separate physical resources. The restaurant hires a second chef. Both chefs work at the same time. Web Workers give you parallelism: a second JavaScript thread runs independently on a separate CPU core.

The event loop, Promises, async/await, setTimeout, requestIdleCallback, these are all concurrency tools. They rearrange when your code runs on the one thread. They cannot make a 500 ms computation take 0 ms of main thread time.

Web Workers are a parallelism tool. The computation runs on a different thread entirely and does not touch the main thread's time budget at all.

The Workflow (Copy This).

This is a hands on procedure. Do it step by step and observe the browser's behavior at each stage.

Prerequisites: any text editor and a browser with DevTools.

Step 1, Create the HTML shell.

Create a file called with this content:

Step 2, Write the blocking JavaScript.

Create demo.js in the same folder:

Step 3, Open the file in your browser and observe.

Open directly in Chrome, Firefox, or Edge. You should see the spinning animation running smoothly.

Click "Run Heavy Computation."

Observe:
The spinner stops the moment the synchronous loop starts.
The page is unresponsive, try clicking anywhere or scrolling.
After a few seconds, the spinner resumes and the result appears.

The animation does not slow down or stutter, it stops entirely. This is because CSS animations are driven by frame painting, and frame painting cannot happen while JavaScript owns the call stack.

Step 4, Open DevTools Performance panel.
Open DevTools (F12 or Cmd+Option+I).
Go to the Performance tab.
Click Record, then click your button, then stop recording.
Find the main thread flame chart. You will see a single enormous orange block labeled something like "Timer Fired" or the name of your function. That block is the long task consuming hundreds of milliseconds.
Notice there are zero rendering frames inside that block.

Step 5, Try the "async won't fix it" experiment.

Modify demo.js to wrap the loop in an async function:

Reload and click. The spinner still freezes for exactly as long as before. The async keyword made no observable difference.

Step 6, Record your observations in plain English.

Write one or two sentences answering: "Why does wrapping the loop in async/await not prevent the spinner from freezing?" Keep this answer, it is the artifact for this rung.

Produce the Artifact.

Your deliverable for this rung is the working demo page plus a written explanation. Fill in the template below:

Artifact: L01, Main Thread Freeze Explanation

The page I built: and demo.js, a page with a CSS spinner and a button that runs a iteration synchronous sum loop.

What I observed: When I clicked the button, the CSS spinner immediately. The page was unresponsive for approximately milliseconds. The spinner resumed only after.

Why async/await would not fix this:
async/await is a tool for managing I/O wait times, it lets the main thread stay free while waiting for a network request or a timer. But it does not create a new thread. The code between await points still runs synchronously on the main thread. My heavy loop has no await points, so the entire loop runs as one uninterrupted synchronous block, consuming the main thread's time budget completely. The event loop cannot paint frames, respond to input, or do anything else until the loop finishes. Adding async to the function declaration changes nothing about this.

The distinction I now understand:
JavaScript's event loop gives concurrency, interleaved execution on one thread. Web Workers give parallelism, a genuinely separate thread. My heavy computation needs a separate thread; no concurrency mechanism (Promises, async/await, setTimeout) can provide that.

Fill in the blanks from your own observation, and keep the written explanation in your own words. That explanation is the proof that this rung's concept has landed.

Pitfalls.

Pitfall 1: "The trick will un block it."

It will not. setTimeout with a delay of 0 defers execution to the next task, which gives the browser one frame to paint a status update (which is why the demo uses it to show "Computing."). But the heavy loop still runs as one synchronous task in that next turn of the event loop. The total blocking time is unchanged. setTimeout is a scheduling tool, not a parallelism tool.

Fix: Understand that setTimeout yields control back to the event loop for exactly one tick, then your callback runs to completion on the main thread. It is useful for chunking work across many ticks, but only if you actually split your work across multiple setTimeout callbacks (a technique called yielding, covered in Rung 6). A single setTimeout wrapping a huge loop does not chunk anything.

Pitfall 2: "Promises and microtasks run on a background thread."

No. Promises run their / callbacks as microtasks, they are processed synchronously after the current task drains, before the next paint. They run on the main thread. A heavy computation inside a callback is just as blocking as heavy computation anywhere else.

Fix: When you see a Promise, ask: "What is being awaited?" If the answer is a network request, a file read, or a timer, the waiting is off thread (handled by browser internals). But the callback that runs after the wait is on the main thread.

Pitfall 3: "CSS animations are JavaScript driven, so they'll freeze too."

This is actually true and is something the demo deliberately exploits. CSS animations defined with and animation are painted by the browser's compositor, but the compositor can only paint if the main thread finishes its frame work in time. A fully blocked main thread starves the compositor of new frames. Some GPU composited properties (transform, opacity) can continue animating even during main thread jank in certain conditions, but it is not reliable and is not something you should depend on.

Fix: Do not use a frozen CSS animation as evidence that the main thread is fine, use DevTools and look at the actual flame chart.

Pitfall 4: "Moving the code into a Web Worker will automatically make it fast."

Workers offload CPU time from the main thread, but they do not make algorithms faster. A poorly written O(n²) algorithm in a worker is still O(n²). It just runs on a different CPU core rather than blocking paint.

Fix: Workers solve a scheduling problem (keeping the main thread free), not an algorithmic problem. Profile and optimize your algorithm first; then decide whether it also needs to move off thread.

Pitfall 5: "The frame budget is exactly 16.67 ms."

The nominal frame budget at 60 Hz is 16.7 ms. But the browser needs time for its own rendering pipeline work (style, layout, paint, composite). Your JavaScript's practical budget per frame is closer to 10, 12 ms on a typical frame. On 120 Hz displays (increasingly common on modern phones and laptops), the total budget is 8.3 ms and your JavaScript budget is even tighter.

Fix: Treat 10 ms as your working budget for JavaScript in animation critical paths, not 16.7 ms. Profile on representative hardware; a fast desktop may mask issues that appear on a mid range phone.

Pitfall 6: "A blocking task only freezes animations, clicks still work."

No. All input handling, clicks, scrolls, keydowns, pointer events, is dispatched by the event loop, which is frozen for the duration of a long task. Users can click repeatedly, and those events will queue up, but they will not fire until the long task finishes. The user experiences the page as "dead."

Fix: When profiling, use the DevTools Performance panel's interaction markers (small red triangles) to see how long after a click the handler actually ran. This gap, the input delay, is what INP measures.

Terms Used.
Main thread: The single operating system thread on which the browser runs JavaScript, handles input events, computes layout, paints, and composites. The entire interactive lifecycle of a web page happens here unless work is explicitly moved elsewhere.
Event loop: The browser's scheduling mechanism. It continuously dequeues tasks (click handlers, timers, fetch callbacks), runs each to completion, flushes microtasks, and then possibly renders a frame before picking the next task.
Task: A discrete unit of work placed on the task queue, for example, a setTimeout callback, an event handler, or a script parsed for the first time. Tasks run to completion; the event loop cannot interrupt them.
Microtask: A higher priority unit of work scheduled via Promise callbacks (then/catch/finally) or queueMicrotask. Microtasks are drained after every task, before the next render opportunity. They are still synchronous from the frame's perspective.
Frame budget: The time available per display refresh to do all JavaScript, style, layout, paint, and composite work. Approximately 16.7 ms at 60 Hz, 8.3 ms at 120 Hz. Your JavaScript's practical portion of this budget is smaller, typically 10 ms or less.
Long task: Any JavaScript task that takes longer than 50 ms. Flagged by browser DevTools in red because it measurably degrades responsiveness. Defined more precisely as a task that exceeds 50 ms in the Long Tasks API.
Jank: Visible stuttering or freezing caused by missed frame deadlines. The symptom of a long task stealing the main thread during an animation or interaction.
Blocking: When synchronous JavaScript holds the main thread continuously, preventing the event loop from processing input or painting. Distinct from waiting, an awaited Promise does not block the main thread during the I/O phase, only during its callback.
Concurrency: Multiple tasks being in progress at overlapping times on a single thread, interleaved by the event loop. JavaScript's async model is concurrent but not parallel.
Parallelism: Multiple tasks executing simultaneously on separate CPU resources. Web Workers provide parallelism by running JavaScript on a separate OS thread.
Call stack: The data structure tracking which function is currently executing and what called it. When the call stack is non empty, the event loop is occupied with a task and cannot yield to rendering or input.
Render opportunity: A point in the event loop where the browser may run style recalculation, layout, paint, and composite, i.e., produce a new visual frame. Render opportunities only arise when the main thread is free (call stack empty, microtasks flushed).
INP (Interaction to Next Paint): A Core Web Vital metric measuring the worst case delay from a user interaction (click, key, tap) to the next visual update. Long tasks are the primary cause of poor INP scores.
Dedicated Worker: A Web Worker instance tied to a single script. Runs on a separate thread with its own event loop, global scope, and memory. Communicates with the main thread via postMessage. Introduced properly in Rung 2.

Going Deeper.

To reinforce this rung:
Open Chrome DevTools becomes Performance becomes record yourself clicking the button. Study the flame chart. Find the main thread task block, the absence of rendering frames inside it, and the input events that queued up waiting for it to finish.
Modify the loop size, try versus. Observe how the freeze duration scales with the iteration count. This builds intuition for what "compute cost" means in practice.
Read Rendering Performance on web.dev, it covers the full pixel pipeline and where JavaScript, layout, paint, and composite fit within the frame.
Read the Long Animation Frames (LoAF) explainer, the successor to Long Tasks, which gives richer attribution for what caused a frame to run long.

Bridge to Rung 2:

Now that you have felt the freeze and understand why it happens, a single thread cannot do two things at once, the natural question is: "Can I give the browser a second thread?" Yes. That is exactly what a Dedicated Worker does. In Rung 2, you will spawn your first worker, move the heavy loop into it, and prove that the spinner keeps spinning the entire time the computation runs.

Curriculum position: Rung 1 of 10, Web Workers: Off Main Thread Compute.
Next: L02, Spawn Your First Dedicated Worker


Part 6. Spawn Your First Dedicated Worker.

Spawn Your First Dedicated Worker.
Two threads, one page: spawn a real second thread, hand it the heavy work, and prove the UI never freezes.

Tier: Beginner Lesson handle: Move the heavy loop from L01 into a dedicated worker, post the input to it, receive the result via onmessage, and observe the spinner keeps spinning throughout.

Intuition.

Picture a busy restaurant kitchen. There is one head chef, that is the main thread. Every ticket that comes in, render a frame, respond to a click, run a setTimeout callback, goes through the head chef's hands in strict sequence. If a ticket says "hand roll 10,000 dumplings right now," the chef stops everything else. The dining room grinds to a halt. No new orders get acknowledged, no food gets plated, nothing.

Now imagine you hire a second chef and put them in a separate kitchen at the back of the building. They have their own prep counter, their own tools, and their own copy of the recipe book. You cannot shout across the wall, the two kitchens are soundproofed. The only way to communicate is to write a note, fold it up, and pass it through a slot in the wall. The second chef reads the note, does the work, writes a note back, and pushes it through the slot. Meanwhile, the head chef keeps plating, keeps talking to guests, keeps the dining room running perfectly.

That slot in the wall is postMessage. The second chef in the second kitchen is a dedicated worker.

The key shift in your mental model: a worker is not a callback, not a promise, not a setTimeout. It is a wholly separate JavaScript execution context, its own call stack, its own event loop, its own global object, its own memory heap. When it runs, it genuinely runs in parallel with the main thread on a separate OS thread. That is why the spinner keeps spinning.

What's actually happening.

The Worker constructor.

When you write:

the browser does several things immediately and synchronously from your perspective, but asynchronously under the hood:
It creates a new OS level thread (or picks one from an internal pool, depending on the browser's implementation).
It initializes a fresh JavaScript context on that thread, a DedicatedWorkerGlobalScope object, not window.
It fetches and parses heavy.js in that new context.
It begins running heavy.js from the top.

The Worker constructor returns immediately. Your main thread code continues running on the very next line before any of step 2, 4 has finished. This is important: the worker is not ready the instant returns. You cannot call and expect it to be processed before the worker script has had a chance to register its onmessage handler, but in practice this is safe because both the message queue and the event loop ensure the message waits until the handler is registered. More on that in the pitfalls section.

The message channel.

A dedicated worker and its owning page share an implicit MessageChannel, a bidirectional pipe with two ends. You never see the MessagePort objects directly; they are wrapped behind the Worker object on the main thread side and behind self (the global) on the worker side.

From the main thread to the worker:

From the worker back to the main thread:

On each side, incoming messages arrive as message events. You subscribe to them with either the property style handler:

or the addEventListener style:

Both work. The addEventListener form is preferable when you need multiple listeners or want explicit cleanup via removeEventListener.

The two sides never call each other directly, every exchange is a posted message, in order, across the boundary.

The data transferred through postMessage is not shared memory. It is serialized using the structured clone algorithm, a deep copy richer than JSON (it handles Date, Map, Set, ArrayBuffer, and more) but still a copy. Rung 4 of this series covers the performance implications in detail. For now, just know that small payloads cost almost nothing and huge ones can have measurable overhead.

The worker's global scope.

Inside a worker script, window does not exist. Attempting to access it throws a ReferenceError. The global object is a DedicatedWorkerGlobalScope, and you reference it as self. The following APIs are available in that scope (non exhaustive, but representative), send a message back to the owning page
self.onmessage, receive messages from the owning page, terminate the worker from the inside
fetch, XMLHttpRequest, network I/O
setTimeout, setInterval, queueMicrotask
console.log and friends
crypto, performance, indexedDB
WebSockets
ES module import (in module workers only)
importScripts (in classic workers only)

What is not available: document, window, navigator.geolocation (some navigator properties are available, others are not), any DOM API whatsoever. Rung 3 of this series covers this constraint in depth. For now: if it touches the page, it stays on the main thread.

Classic workers vs. module workers.

The Worker constructor accepts an optional options object:

Classic workers use the older global script model. You can load additional scripts synchronously using, which blocks the worker thread until the script is fetched and evaluated. There is no import/export.

Module workers treat the worker script as an ES module. You get import statements (including dynamic import), export, and proper module scoping. You cannot use importScripts in a module worker, it throws a TypeError. Module workers are well supported in all modern browsers; check MDN for the current compatibility table if you need to support older targets.

For new code in 2026, prefer unless you have a specific reason not to.

Terminating a worker.

From the main thread:

This is immediate and brutal. The worker is stopped without any opportunity to finish in flight work, flush state, or run cleanup code. Queued messages are discarded.

From inside the worker:

This drains the current task to completion and then shuts the worker down. It is slightly more graceful than terminate from the outside, but "graceful" here still means no teardown callbacks, it just lets the current synchronous block finish.

Failing to terminate workers you no longer need is a real resource leak: the OS thread, the JS context, and any memory the worker holds all stay alive.

Error handling.

Unhandled exceptions inside a worker fire an error event on the Worker object in the main thread:

The ErrorEvent gives you message, filename, and lineno. Critically, the worker keeps running after an unhandled error unless you explicitly call in the handler. Unhandled promise rejections inside the worker fire messageerror or unhandledrejection events (browser behavior on the latter varies; test it explicitly if you rely on it).

The workflow (copy this).

This procedure takes the freezing page demo from Rung 1 and surgically moves the heavy computation into a worker. You will need a local dev server (anything that serves static files over HTTP, or Vite both work) because workers require the same origin policy and will not load from in most browsers.

Step 1, Set up the file structure

Step 2, Write the worker script (worker.js)

The worker script runs in isolation. Its only job is to listen for a message containing the work input, do the computation, and post the result back.

Nothing else. No DOM access needed. The worker wakes up when a message arrives, does the work, sends the answer, and goes idle.

Step 3, Write the main script (main.js)

Step 4, Write the HTML (index.html)

Step 5, Run it

Click the button. Watch the spinner. It keeps spinning the entire time the worker is computing. When the result arrives, the page updates. This is the proof.

Step 6, Confirm the proof with DevTools

Open DevTools becomes Performance tab becomes record while clicking the button. You will see a second thread lane appear, labeled something like "Worker". The heavy loop appears there as a long orange "Scripting" bar. The main thread lane remains nearly empty during that time. That empty main thread is why the spinner never froze.

Produce the artifact.

Below is the minimum viable artifact you should be able to produce from memory by the end of this rung. Fill it in or adapt it to your own compute heavy function.

worker.js skeleton.

main.js skeleton.

The mental checklist.

Before you write any dedicated worker, run through this:
Is my computation pure enough to run without DOM access? (If not, it stays on the main thread, see Rung 3.)
Is the input I need to send serializable? (Primitives, plain objects, arrays: yes. DOM nodes, functions, class instances with methods: no, see Rung 4.)
Am I handling errors on the worker.onerror path?
Do I have a plan to terminate the worker when it is no longer needed (component unmount, page unload, etc.)?

Pitfalls.

Pitfall 1: Accessing window inside the worker.

Symptom:

Cause: The worker global is DedicatedWorkerGlobalScope, not Window. window literally does not exist.

Fix: Use self everywhere you would have used window. Better yet, just reference globals directly, all work without any qualifier.

Pitfall 2: Trying to pass functions or DOM nodes via postMessage.

Symptom:

Cause: postMessage uses the structured clone algorithm. Functions, DOM nodes, Symbols, and class instances with prototype methods cannot be cloned.

Fix: Send only plain data, primitives, arrays, plain objects, ArrayBuffers, TypedArrays, Map, Set, Date, RegExp. If you need the worker to run a specific algorithm, put that algorithm inside the worker script rather than passing it as a function.

Pitfall 3: Spawning a new worker on every button click.

Symptom: You click the button five times and end up with five OS threads, five JS contexts, and eventually a sluggish or crashed tab.

Cause: is called inside the click handler.

Fix: Create the worker once at initialization time and reuse it. Only create multiple workers intentionally (see Rung 8: Worker Pools).

Pitfall 4: Not handling the case where a new message arrives before the last one finishes.

Symptom: The user clicks the button twice rapidly. Both messages are queued. The worker processes them in order, firing onmessage twice. If your UI only expects one response, it gets confused.

Cause: Workers do not have built in request/response correlation. postMessage is fire and forget.

Fix (basic): Disable the button while work is in progress.

Fix (robust): Tag each message with a unique ID and match responses by ID. This pattern is formalized in Rung 7 (Comlink style RPC).

Pitfall 5: Using importScripts in a module worker.

Symptom: (or similar)

Cause: importScripts is only available in classic workers (, the default). Module workers use ES import statements instead.

Fix: If you need importScripts, use a classic worker. If you want ES module import, use and import normally. Do not mix the two.

Pitfall 6: Loading a worker from a URL.

Symptom: Worker fails to load with a security error, or silently does nothing.

Cause: Browsers enforce same origin policy for workers. A page and a worker script are treated as cross origin in many browsers.

Fix: Always serve your project from a local HTTP server during development., or any dev server (Vite, webpack dev server, etc.) will do.

Pitfall 7: Forgetting to call on cleanup.

Symptom: In a single page app, navigating away from a route leaves a running worker thread behind. After multiple navigations, you have accumulated several ghost threads.

Cause: Workers are not garbage collected as long as the Worker object is reachable and the thread is running. Even if you drop the reference, browsers vary in how aggressively they collect worker threads.

Fix: In whatever lifecycle hook represents "this component/page is going away," call.

Pitfall 8: Assuming postMessage delivery is instant.

Symptom: You call and on the very next line read a variable that you expect the worker to have updated. It has not.

Cause: Message delivery is asynchronous. The worker does not process the message until it finishes its current task and the event loop delivers the message event. There is no shared memory between contexts (unless you use SharedArrayBuffer, covered in Rung 9).

Fix: All interaction with worker results must happen inside the onmessage handler (or a Promise / wrapper around it). Never poll a shared variable.

Terms used.
Dedicated worker, A worker thread owned exclusively by the script that created it. It is the simplest worker type; other types (shared workers, service workers, worklets) are covered in later rungs.
Worker constructor, creates and starts a dedicated worker thread running scriptURL.
DedicatedWorkerGlobalScope, The global object inside a dedicated worker, analogous to window on the main thread. Referenced as self. Does not include any DOM APIs., The method used on both sides of the worker channel to send data across the thread boundary. Available as on the main thread and inside the worker.
onmessage, The event handler (or ) that fires when a message event arrives. The transmitted data is in event.data.
Structured clone algorithm, The serialization mechanism postMessage uses internally. Richer than JSON: handles Date, Map, Set, circular references, ArrayBuffer, TypedArray. Cannot handle functions, DOM nodes, or class instances with prototype methods.
Classic worker, A worker using the default mode. Scripts are imported with importScripts. No ES module syntax.
Module worker, A worker created with. The worker script is treated as an ES module; import/export work normally. importScripts is unavailable., Synchronously fetches and evaluates one or more scripts in a classic worker's global scope. Blocks the worker thread until complete., Immediately kills the worker thread from the main thread. No cleanup is run on the worker side., Shuts the worker down from inside the worker, after the current task completes.
worker.onerror, Event handler for uncaught exceptions thrown inside the worker. The handler receives an ErrorEvent with message, filename, and lineno.
Message event, The DOM event (type ) that carries data posted via postMessage. The transferred value is in event.data.

Going deeper.

Practice variations:
Convert the classic worker to a module worker. Move heavyPureFunction into a separate lib.js and import it from worker.js. Observe that the main thread code needs no changes, the interface is identical.
Add a second button that calls mid computation. Notice that onmessage never fires. Then try to postMessage after termination and handle the resulting error.
Open DevTools becomes Sources becomes scroll the left panel until you see a "Workers" section. Click into your worker script. Set a breakpoint inside onmessage. This is how you debug workers in practice.

What to read:
MDN: Using Web Workers, the authoritative guide, kept up to date.
MDN: Worker constructor, all options, including and.
MDN: DedicatedWorkerGlobalScope, the full API surface available inside a worker.
WHATWG HTML Living Standard, § Workers, if you want the spec level truth about initialization order, event loop, and termination.

Bridge to Rung 3:

Now that you can spawn a worker and keep the UI responsive, you have probably wondered: "What if I need the worker to read something from the DOM?" The answer is that it cannot, and that constraint is the entire subject of Rung 3. Next, you will learn exactly which Web APIs survive inside a worker scope, which ones do not, and how to design your data flow so that the main thread owns the DOM while workers own computation. That discipline becomes the architectural spine of everything that follows.


Part 7. The No Dom Constraint And What Lives In A Worker.

The No DOM Constraint and What Lives in a Worker.
Compute here, render there: a worker thread has no access to the DOM, and that constraint is the architectural spine of every multi threaded web app.

Tier: Novice Lesson handle: Split a mixed task into a worker half (pure data transformation, no DOM) and a main thread half (DOM rendering only), with a one line justification for each boundary you drew.

Intuition.

Imagine a restaurant kitchen. The kitchen is the back of the house: cooks work with raw ingredients, apply heat, and produce finished plates. The dining room is the front of the house: servers carry plates to tables, refill glasses, and respond to guests. A cook does not walk out mid service to rearrange the silverware on a table. A server does not reach over a hot stove to taste the sauce. The two roles share the same building and the same order ticket system, but they operate in clearly separated physical spaces with a defined handoff point, the pass.

A Web Worker is the kitchen. The main thread is the dining room. The pass is postMessage.

The DOM, document, window, every and on the page, lives exclusively in the dining room. No matter how hard you try, a worker cannot reach it. This is not a bug, an oversight, or a temporary limitation. It is a deliberate design decision that keeps the threading model simple: the browser's layout and rendering engine never has to worry about concurrent mutation from a background thread. Only one thread, the main thread, ever touches the document tree.

What the kitchen does have is everything it needs to work: network calls, storage, cryptography, timers, binary processing. Anything that produces or transforms data without caring what it looks like on screen is fair game. Only the moment you need to update what the user sees do you hand the result back to the main thread for rendering.

That split, compute here, render there, is the single idea this lesson is about. Get it in your bones and every later architectural decision (pools, transferables, RPC layers) becomes obvious.

What's Actually Happening.

The global object switch.

When your page script runs, this at the top level is window, the Window object. Window inherits from EventTarget and mixes in WindowOrWorkerGlobalScope, but it also carries a huge set of browsing context APIs: document, history, location (read write), navigator (full), screen, alert, confirm, requestAnimationFrame, getComputedStyle, and so on.

When a worker runs, the global object is not Window. It is a WorkerGlobalScope, specifically DedicatedWorkerGlobalScope for the kind of worker you spawned in L02. There is no window property. There is no document. Accessing either throws a ReferenceError (or returns undefined depending on the engine; do not rely on either behaviour, the point is that nothing useful is there).

self inside a worker refers to the DedicatedWorkerGlobalScope itself. This mirrors the pattern where self and window are the same object on the main thread. In a worker, self is the right way to refer to the global without knowing which context you're in.

What the two global scopes share: WindowOrWorkerGlobalScope.

The spec defines a mixin called WindowOrWorkerGlobalScope that both Window and WorkerGlobalScope implement. Everything on this mixin is available in both contexts. Current members (verify against MDN for the latest list, as this mixin has grown over time):
fetch, full Fetch API including Request, Response, Headers
setTimeout / clearTimeout / setInterval / clearInterval
queueMicrotask
atob / btoa
createImageBitmap, decode image data from a Blob or ImageData without touching the DOM
reportError
structuredClone, deep clone any structured cloneable value
crypto, the Crypto interface, and the full SubtleCrypto API  for hashing, signing, encryption, key derivation

Everything on that list works identically in a worker. You do not need to do anything special; it is just there.

What workers add on top of WindowOrWorkerGlobalScope.

WorkerGlobalScope itself adds:
self, reference to the global scope, synchronous classic script loader (use ES module workers or dynamic import instead in modern code; importScripts is legacy but still works)
location, a WorkerLocation object, read only, giving you the URL the worker script was loaded from
navigator, a WorkerNavigator, a subset of Navigator: userAgent, onLine, language, languages, hardwareConcurrency, storage (the Storage API root)
onerror, onmessage, onmessageerror, the worker's own event handlers
postMessage / close, the communication and lifecycle methods

DedicatedWorkerGlobalScope (the type you get with ) adds on top of that, the outbound channel to the parent
name, the string name you passed to
onmessage, onmessageerror, inbound channel from parent

APIs that work in workers.

Beyond the globals, the following Web Platform APIs are available to dedicated workers (confirm current browser support on MDN/caniuse for any that matter to you, as support has been steadily expanding):

APIs that do NOT work in workers.

These are absent because they are inherently tied to the browsing context or the rendering pipeline:

The pattern is clear: anything that requires a layout, a browsing context, or a synchronous I/O shortcut is absent.

Why the DOM is single threaded and why that is not going to change.

The DOM is a tree of objects with complex invariants. Layout depends on the tree. Style depends on the tree. Event bubbling traverses the tree. If two threads could modify the tree concurrently, the engine would need a mutex around every single operation, every appendChild, every attribute write, every style read, and that mutex would serialize those operations anyway, gaining nothing while adding enormous locking complexity. The spec designers decided: one thread owns the tree. Workers exist precisely because we accepted that bargain.

This is not a limitation to work around. It is the model. The right response is to design so that workers never need the DOM in the first place.

The Workflow (copy this).

Here is the procedure to follow every time you have a task that mixes computation and rendering:

1. Write the task out in plain English.
"When the user clicks Analyze, read the list of 10,000 numbers, compute the mean, median, mode, and standard deviation, sort the list, find outliers, and update the histogram bars and the summary text in the DOM."

2. Draw the boundary: which sentences touch the DOM?

Go through every verb. "Read the list", the list came from user input, which the main thread already has; this is a data preparation step. "Compute mean, median, mode, std dev", pure math, no DOM. "Sort the list", pure data. "Find outliers", pure data. "Update the histogram bars", DOM mutation. "Update the summary text", DOM mutation.

The boundary falls right before "update."

3. Define the worker's contract: input data in, result data out.

The worker takes: a plain array.
The worker returns, a plain object.

No DOM objects cross the boundary. No HTMLElement, no Event, no NodeList. Just serializable data.

4. Code the worker as a pure function.

Nothing in computeStats touches document, window, or any DOM API. You could run this function in Node.js, in a test runner, in a service worker, or in a different browser tab's worker. It is completely portable.

5. Code the main thread as a render only consumer.

The main thread reads the DOM once to extract data, posts the raw data to the worker, receives a plain result, and updates the DOM from that result. It never sends DOM objects into the worker.

6. Verify the split by asking two questions about every line:
"Does this line read or write a DOM node, or call a browser API that requires a browsing context?" becomes main thread only.
"Does this line operate purely on data?" becomes worker eligible.

If a line does both (e.g., "read a value from an input field and use it in a calculation"), split it: read on the main thread, pass the raw value, calculate in the worker.

The boundary analysis question, applied line by line, is what draws the worker/main thread split.

Produce the Artifact.

Here is the skeleton for the lesson handle. Fill in the blanks and write a one line justification for each boundary decision.

Worked example, search and highlight feature:

A user types in a search box. The app must search 50,000 document entries for matches (fuzzy, case insensitive) and highlight the matched terms in a list of rendered items.

This is the artifact pattern you will apply to every worker you write from here forward. If you cannot fill in the worker contract without mentioning a DOM node, the boundary is in the wrong place.

Pitfalls.
Passing a DOM node into postMessage.

DOM nodes are not structured cloneable. The browser will throw You cannot send HTMLElement, Event, NodeList, Window, Document, or any other host object that holds a live reference into the DOM.

Fix: Extract the data you actually need before posting.
Trying to call document or window inside the worker.

document does not exist. Even self.document is undefined. The error will be a at runtime, not a build time error, so it will only surface when the message handler actually fires.

Fix: Post progress data back to the main thread; let the main thread do the DOM update.
Using localStorage in a worker.

localStorage and sessionStorage are synchronous and are explicitly excluded from worker scope. Accessing them inside a worker gives a ReferenceError.

Fix: Use IndexedDB (async, available in workers) or pass the data you need as the initial postMessage payload. The Cache API (caches global) is also available for storing request/response pairs.
Sending complex objects that contain unserializable fields.

Functions and DOM nodes both fail structured clone. This error surfaces at the postMessage call site, not inside the worker.

Fix: Strip the message to serializable primitives and plain objects. Functions never cross the boundary; you will use message types and a dispatch pattern instead (or, later, Comlink style RPC, covered in L07).
Trying to use requestAnimationFrame in a worker.

requestAnimationFrame is a rendering API. It hooks into the browser's paint cycle, which does not exist in a worker. There is no frame pipeline to schedule against.

Fix: If you need frame rate animation driven by worker output, post messages from the worker and call requestAnimationFrame on the main thread to apply the updates. For GPU rendering in a worker, use OffscreenCanvas with a WebGL or WebGPU context, that is a different, more advanced path covered in L10.
Assuming synchronous XHR works.

Classic XMLHttpRequest supports a mode on the main thread (though it is deprecated there too). In a worker, synchronous XHR is blocked and will throw. Async XHR works, but fetch is the modern alternative and should be preferred.

Fix: Always use fetch or async XMLHttpRequest in workers.
Confusing self.close with the right cleanup pattern.

Inside a dedicated worker, terminates the worker from within. This is appropriate after a one shot computation. But calling close before the final postMessage completes delivery can cause the message to be lost in some edge cases. Post first, then close, or let the main thread call after receiving the result.
Trying to import browser environment assuming libraries.

Many npm packages that claim to be "isomorphic" or "universal" quietly call or window.location somewhere in their initialization path. If you import or importScripts such a library in a worker, it crashes with ReferenceError on the first DOM access.

Fix: Check library source or documentation for explicit worker support. Pure data processing libraries (parsing, math, compression, crypto) are almost always safe. UI libraries (React, DOM manipulating utilities, anything with "DOM" in the name) are not.

Terms Used.
WorkerGlobalScope, the global object inside any worker; replaces Window. Has self, location, navigator, postMessage, and close. Not a browsing context.
DedicatedWorkerGlobalScope, the specific WorkerGlobalScope subtype you get with. Dedicated means it communicates with exactly one parent context.
WindowOrWorkerGlobalScope, a spec mixin implemented by both Window and WorkerGlobalScope, providing shared APIs: fetch, setTimeout/setInterval, queueMicrotask, atob/btoa, crypto, structuredClone, createImageBitmap, and others. These are the APIs that work identically in both contexts.
self, inside a worker, self refers to the DedicatedWorkerGlobalScope. Analogous to window on the main thread, but window itself does not exist in the worker.
DataCloneError, the error thrown when you attempt to pass a non structured cloneable value (DOM node, function, symbol, etc.) through postMessage. Named after the Structured Clone Algorithm that validates the message.
Browsing context, the environment that contains a Document object: a tab, a frame, an iframe. Workers deliberately have no browsing context, which is why they cannot touch the DOM.
WorkerNavigator, the subset of the full Navigator interface available in workers. Includes userAgent, onLine, language, hardwareConcurrency, and storage, but omits everything tied to the page environment (geolocation permissions from context, clipboard, media devices via a user gesture, etc.).
WorkerLocation, the read only counterpart to window.location in a worker. Contains URL information about the worker script itself; you cannot navigate with it.
OffscreenCanvas, a canvas element that is detached from the DOM, can be transferred to a worker, and rendered to with a WebGL/WebGPU context entirely off the main thread. Reached Baseline (widely supported across modern browsers) as of late 2025.
importScripts, the legacy synchronous script loader for classic workers. Fetches and executes one or more scripts in the worker's global scope. Superseded by ES module workers  and dynamic import for new code.
Pure function (in this context), a function that takes data in, produces data out, and touches no external state, no DOM, no network. These are the functions that belong in workers.
Compute here, render there, the architectural discipline: workers own data transformation; the main thread owns all DOM mutation and visual rendering. The handoff is always a plain, serializable data structure.

Going Deeper.

What to read:
MDN "Functions and classes available to Web Workers", the canonical reference for the current full list of worker accessible APIs. Keep it bookmarked; it is updated as browser support expands.
MDN "WorkerGlobalScope", the authoritative property list for what the global object actually contains.
The HTML Living Standard section on workers, the spec that defines which APIs are included in WindowOrWorkerGlobalScope and why.

What to practice:
Take any existing piece of code that computes something and updates the DOM in the same function. Mechanically split it using the boundary analysis template above. Do this three times with three different kinds of tasks (data filtering, sorting, string processing). The reflex should become automatic.
Write a worker that intentionally tries to access document and log the exact error your browser produces. Then fix it. The muscle memory of seeing that error and knowing immediately what it means is worth more than reading about it.

Bridge to the next rung:

You now know what can cross the worker boundary (data) and what cannot (DOM nodes, functions). What you do not yet know is what it costs to move that data across. The next lesson, L04, "Structured Clone and the Serialization Toll", opens the black box of postMessage itself: how the Structured Clone Algorithm works, what it can and cannot clone, and how to measure the latency cost of serializing a large payload. You will discover that "pure data" is a necessary condition for offloading to a worker, but not a sufficient one, the data has to be cheap enough to copy for the offloading to be worth it at all.


Part 8. Structured Clone And The Serialization Toll.

Structured Clone and the Serialization Toll.
The message border has a tax: moving data across the worker boundary copies it, and that copy is never free.

Tier: Novice Lesson handle: Benchmark postMessage round trips across payload sizes (small object vs multi megabyte array), chart the clone cost, and trigger a DataCloneError by sending a function or DOM node.

Intuition.

Imagine two offices on different floors of a building. They cannot share a physical filing cabinet. When one office needs a document the other has, an assistant photocopies every page, walks the copy downstairs, and hands it over. The original stays upstairs. Both offices now have their own independent copy, changes in one do not affect the other. But there is always a cost: photocopying a one page memo is instant; photocopying a thousand page report takes time and paper.

postMessage between a main thread and a worker is that photocopier. The mechanism is called the structured clone algorithm, and it is the photocopy machine built into every browser. When you call, the engine does not hand the worker a pointer to your object. It walks your entire object graph, recursively copies every reachable value into a new object graph, and delivers that copy into the worker's private memory. Your original object is untouched. The worker's copy is independent.

The corollary is fundamental: threads in JavaScript do not share heap memory by default. Everything you send through postMessage is a value, not a reference. This is the price of the safety you got in rung 2, no data races, no locks, no shared state bugs, but it is a real price with a measurable cost in CPU time and memory allocation. Building the intuition for when that cost dominates the benefit of off thread compute is this lesson's entire purpose.

What's Actually Happening.

The Structured Clone Algorithm.

The structured clone algorithm is a browser specified procedure (defined in the HTML living standard, not ECMAScript) that serializes an object graph into a transferable representation and reconstructs it in the destination context. Unlike JSON serialization, it:
Does not produce a string. The browser works directly in native code, building an internal representation without a text intermediate. This makes it meaningfully faster than JSON.stringify + JSON.parse for most types.
Handles cycles. The algorithm maintains a visited node map as it recurses, so circular references are reproduced correctly rather than causing infinite loops or errors.
Preserves type identity for a well defined set of built in types. A Date arrives as a Date, a Map arrives as a Map, a Set arrives as a Set, a TypedArray arrives as the same TypedArray subclass.

The algorithm is invoked automatically by:
and inside workers
MessagePort.prototype.postMessage
BroadcastChannel.prototype.postMessage
window.postMessage for cross origin messaging
IDBObjectStore.put / IDBObjectStore.add (IndexedDB uses the same algorithm)
The global structuredClone function (available since Chrome 98, Firefox 94, Safari 15.4), which lets you test cloning behavior in isolation without workers

What the Algorithm Can Clone.

The following types survive the boundary intact:

What the Algorithm Cannot Clone, DataCloneError.

Attempting to clone any of the following throws a DataCloneError (a DOMException with ):
Functions, including arrow functions, generator functions, async functions. There is no specification for what a function "means" in another execution context; its closure over variables in the originating scope cannot be reproduced.
DOM nodes, Element, Document, Event, and all subclasses. Workers have no DOM, so a DOM node reference would be meaningless there anyway.
WeakMap and WeakSet, the weak reference semantics (no enumerable keys, GC transparent) make a defined clone impossible.
Symbol values, Symbols are opaque unique identifiers; the receiving context cannot receive a "copy" that means the same thing. (Symbol keys on an object are silently dropped, the property disappears rather than throwing.)
Class instances with non clonable properties, if any reachable value in the graph is non clonable, the whole postMessage call throws synchronously.
Proxy objects
Getters, setters, and property descriptors, the algorithm copies own enumerable values, not descriptors. A getter is silently evaluated and its return value is copied; the getter itself is lost.

Prototype Loss.

This is the subtlest "not an error but still wrong" behavior: the algorithm copies own enumerable properties but does not preserve the prototype chain. If you define:

The worker receives an object with and, but is false in the worker, and v.length is undefined. The instance is a plain object carrying the data but none of the behavior. This means any object whose utility depends on its methods must be reconstructed from its serialized data in the receiving context.

The Copy Is Independent.

Both sides now own separate copies. This is guaranteed:

The worker received at the moment postMessage was called. There is no shared reference, no reactive binding. If you need the worker to see the update, you must send another message.

The Performance Model.

Structured clone time scales with payload size and graph complexity. A rough mental model from benchmarks on desktop hardware (exact figures vary with browser, device, and payload shape, measure your own):
Small plain objects (a few tens of properties), sub millisecond; effectively free.
Objects with tens of thousands of properties, measurable cost, entering several milliseconds on slower hardware.
Large ArrayBuffer / TypedArray clones, cost scales roughly linearly with byte count; a multi megabyte binary array can cost tens of milliseconds.

The key insight: serialization cost is paid twice, once to encode leaving the sender, once to decode arriving at the receiver, plus the memory allocation for the copy. For large data moving back and forth on every call, this can easily exceed the cost of the computation you were trying to offload.

This is why rung 5 exists: transferables let you hand ownership of an ArrayBuffer from one thread to the other without copying any bytes. But the structured clone cost is the reason transferables matter at all, you need to feel the cost first.

The Workflow (copy this).

You will build three things in sequence:
A helper to measure clone cost across payload sizes.
A worker that echoes messages back (so you can time a full round trip).
A deliberate DataCloneError by sending a function.

Prerequisites: Any modern browser or Node.js 18+. The examples below use browser Worker syntax. In Node you can use worker threads with equivalent semantics.

Step 1, Create the echo worker.

Create:

This worker does nothing but reflect. The round trip time you measure is entirely serialization + deserialization overhead.

Step 2, Write the benchmark harness.

Create benchmark.js (or a in an HTML page):

Run this in a browser (open the console) or in Node with worker threads. Watch the numbers grow. The tiny object and the 1 MB array will likely look similar; the 10 MB and 50 MB cases will show clear linear growth.

Step 3, Plot the results.

After collecting numbers, build a simple chart. If you are in a browser, paste this after your benchmark loop:

Collect the return values from bench into an array and call. You will see the step change from "essentially free" to "clearly expensive."

Step 4, Hit DataCloneError deliberately.

Add this block after the benchmarks so a thrown error does not abort everything:

All three will throw DataCloneError. Note that the error is thrown synchronously at the call site of postMessage, not in a Promise rejection, not in an onerror callback. You must wrap postMessage in to catch it.

Step 5, Observe prototype loss.

The data is there; the behavior is gone. If you need the behavior in a worker, you must re import the class definition there and reconstruct an instance from the received plain object data.

Produce the Artifact.

Your completed artifact for this rung is a self contained benchmark page that you can open in any browser and read at a glance. Here is the full skeleton with all five experiments wired together.

Save this as, open it in any browser, and you have a visual proof artifact you can screenshot and keep. The bar chart makes the serialization cost visible. The error section makes DataCloneError unmistakable.

Pitfalls.

Pitfall 1: Thinking postMessage is asynchronous because it is "slow".

postMessage itself returns synchronously and immediately. The data is cloned at call time, not lazily. This means:

The cloning does block. A 50 MB clone can hold the main thread for tens of milliseconds. If you are sending large data on the main thread, you feel that stall. The fix is to structure your data as ArrayBuffer and use transferables (rung 5) rather than clone.

Pitfall 2: Wrapping non clonable values inside objects and being surprised.

A common mistake is something like:

The error message from browsers is often not specific about which property failed. To debug, use structuredClone directly on the object, it throws the same error synchronously in your DevTools console, and you can narrow down which property by cloning sub objects until you find the culprit.

Pitfall 3: Expecting class instances to arrive as class instances.

As shown in Step 5, prototype chains are not preserved. Sending delivers a plain object. If your worker code calls, it will throw. The fix: define a plain data interface (a "DTO", Data Transfer Object) for your worker boundary. Reconstruct class instances from data on each side independently.

Pitfall 4: Catching DataCloneError in the wrong place.

postMessage throws DataCloneError synchronously, not as a rejected Promise. This code does not work:

postMessage returns undefined, not a Promise. The correct pattern:

Pitfall 5: Assuming "no DataCloneError" means the data arrived intact.

Symbol keyed properties are silently dropped. Getters are silently evaluated. Non enumerable properties are silently omitted. The algorithm does not warn you about these losses; the clone simply has fewer properties than you expected. If your worker protocol depends on any of these features, you will get silent bugs. Use plain enumerable data properties at worker boundaries, and test with structuredClone locally to verify the round trip fidelity of your message shapes.

Pitfall 6: Measuring the wrong thing.

If you benchmark a worker task and it seems fast, but you did not instrument the postMessage calls separately, you may be attributing serialization cost to compute time or vice versa. Always time the postMessage boundary in isolation (as this lesson's benchmark does) before drawing conclusions about whether a given task benefits from being off thread.

Pitfall 7: Sending large data frequently in a tight loop.

Each postMessage call clones immediately. If you have a render loop calling at 60 fps with a large payload, you are cloning that data 60 times per second. Even a moderate cost per clone (2, 5 ms) can consume your entire frame budget. For high frequency data exchange, design around transferables (rung 5) or shared memory (rung 9) from the start.

Terms Used.
Structured clone algorithm, The browser defined procedure for deep copying a JavaScript value across a thread boundary (or into IndexedDB). Specified in the HTML living standard. Does not go through a text format; operates directly on the engine's internal object representation., The global function that exposes the structured clone algorithm directly in JavaScript, returning the cloned value synchronously. Useful for testing message shapes without workers, and for deep cloning data in general.
DataCloneError, A DOMException (with ) thrown synchronously by postMessage or structuredClone when the algorithm encounters a value it cannot reproduce: functions, DOM nodes, WeakMap, WeakSet, Symbol values.
Prototype loss, The behavior where postMessage / structuredClone copies an object's own enumerable data properties but does not preserve its link. Class instances arrive as plain objects; methods are absent; instanceof checks return false.
Copy by value semantics, Each postMessage delivers an independent copy of the data. Mutations on either side after the call do not propagate to the other side, because no shared reference exists.
Round trip time, For benchmarking purposes: the elapsed time from calling on the sender to receiving the echoed response, inclusive of two serialization passes (outbound and inbound). Used here to make serialization cost visible without requiring deep instrumentation.
DTO (Data Transfer Object), An informal architectural pattern: a plain, method free data shape specifically designed for crossing a serialization boundary. Defines what a class exposes at its edges, separate from its internal API., A browser and Node.js API returning a high resolution timestamp in milliseconds (with sub millisecond precision). The right tool for benchmarking serialization costs, which are often measured in fractions of a millisecond for small payloads.
Own enumerable properties, The properties that returns: own (not inherited), enumerable (not hidden with ). Structured clone copies these values. Non enumerable properties, Symbol keys, and inherited properties are not copied.

Going Deeper.

Benchmark further: Change your echo worker to actually process the data (e.g., sum an array) before echoing. Compare the round trip time for a compute heavy task against the pure clone baseline. Does the compute cost dominate, or is the serialization overhead the majority of elapsed time? This is the exact calculation you must make before deciding whether a task belongs off thread.

Explore the spec: The structured clone algorithm is defined in the WHATWG HTML living standard. Sections 2.7.3, 2.7.5 walk through the algorithm step by step. Reading it once demystifies every edge case: why cycles work, why Symbols fail, why Error subtypes are special cased.

Try the standalone structuredClone: Use it as a development tool at your worker boundaries. Before you send a message shape in production, call and compare the result to the original. Automate this in tests for any type that crosses a worker boundary.

Bridge to rung 5: Now that you have measured the clone cost on a large Float64Array, the next lesson makes the answer obvious: rung 5 introduces transferables, which let you hand ownership of an ArrayBuffer to a worker in near constant time, no copy, no clone, by zeroing out the sender's reference and moving the backing memory. The benchmark you just built is your before picture; rung 5 gives you the after.


Part 9. Transferables Messagechannel And Zero Copy.

Transferables, MessageChannel, and Zero Copy Handoff.
Move the bytes, don't copy them: defeat the serialization toll for binary data by transferring ownership, and wire direct worker to worker pipes with MessageChannel.

Tier: Intermediate Lesson handle: Re run the L04 large payload benchmark using a transferred ArrayBuffer instead of a cloned one; observe near constant transfer time and a now detached (zero byteLength) sender buffer; then wire two workers together with a MessageChannel.

Intuition.

In L04 you measured the serialization toll: a 64 MB ArrayBuffer might cost hundreds of milliseconds to clone across the worker boundary, because structured clone has to read every byte from one heap and write it to another. That's identical in cost to a memcpy, and it happens twice (main becomes worker on the way in, worker becomes main on the way out).

The transferable mechanism replaces that copy with something closer to handing someone a car key.

When you hand someone a car key, you don't fabricate a second identical car, you pass ownership of the one that already exists. The person who gave you the key can no longer drive the car; they have relinquished it. That is precisely what does when data contains an ArrayBuffer listed in the transfer list: the browser re points the internal memory reference from the sender's heap to the receiver's heap without touching a single data byte. The time cost is proportional to the number of objects being transferred, not their size. Transferring a 256 MB buffer takes roughly the same wall clock time as transferring a 1 KB buffer.

The price is real: after the transfer, the sender's ArrayBuffer is detached, its byteLength is, its detached getter returns true, and any attempt to read or write through it throws a TypeError. You have given away the car. If you want your data back, the receiver must transfer it back.

MessageChannel is a complementary concept. The main thread is normally the hub through which all worker communication passes: main becomes worker A becomes main becomes worker B is the default topology. A MessageChannel lets you short circuit that: you hand one port to worker A and the other to worker B, and thereafter A and B talk directly, the main thread is not in the loop and pays no dispatch cost. MessagePort is itself a transferable object, so it can be moved to any context.

What's actually happening.

The transfer list.

postMessage has always accepted two arguments. Almost everyone uses only the first:

The second argument is the transfer list, an array of transferable objects that appear somewhere inside payload:

When the structured clone algorithm runs, it checks each object in the message against the transfer list. Objects in the list are transferred rather than cloned. Objects not in the list are cloned as normal.

You can mix: a message envelope can carry metadata (cloned) and a binary buffer (transferred) in the same call.

Ownership semantics.

Transfer is an ownership handoff. The specification says the source buffer is detached (the older informal term was "neutered") immediately after the postMessage call returns, before the event loop has had a chance to deliver the message to the receiver. This means:

The memory itself was not freed. The receiving worker now holds it. If the worker transfers it back, the main thread gets a live buffer again, but it is a logically different ArrayBuffer object pointing at the same memory.

What is transferable?.

As of mid 2026 the transferable types include (check MDN for the current authoritative list and per browser support notes):

ArrayBuffer is the only type guaranteed to transfer reliably across all major runtimes including Node.js, Deno, and Bun. For production cross runtime code, lean on ArrayBuffer and MessagePort.

SharedArrayBuffer is not a transferable, it cannot be transferred because transfer implies exclusive ownership, and SharedArrayBuffer is designed for shared access. It has its own mechanism (L09).

DataView and typed arrays (Uint8Array, Float32Array, etc.) are not themselves transferable. They are views over an ArrayBuffer. To transfer a typed array's data, you transfer its underlying buffer:

ES2024.

ES2024 added and as in process ownership transfer (no worker involved). This lets you detach a buffer from one ArrayBuffer instance and get a fresh live instance pointing at the same memory, useful for sealing buffers before handing them to untrusted code, or converting a resizable buffer to a fixed length one. Check current browser support before relying on this.

MessageChannel.

MessageChannel creates a pair of entangled MessagePorts. Anything posted to port1 arrives at port2 and vice versa. Ports are dormant until you call or attach an onmessage handler (attaching onmessage implicitly starts the port).

Because MessagePort is transferable, you can move a port into any worker:

Once transferred, channel.port2 on the main thread is detached (it is a MessagePort; the same ownership rules apply). The worker now owns it.

Direct worker to worker communication:

After the ports are delivered, worker A and worker B exchange messages directly. The main thread is not involved and pays zero dispatch cost per message.

Once both ports are transferred, A and B talk directly; the main thread never sees the traffic.

The workflow (copy this).

Goal: Run the L04 benchmark twice, once with clone, once with transfer, and observe the timing difference and the detachment side effect. Then wire two workers with a MessageChannel.

Step 1, Build the benchmark page.

Step 2, Write the echo worker.

This worker receives a buffer, does trivial work, and sends it back. It handles both clone style (where it gets a copy) and transfer style (where it gets ownership).

Step 3, Write two pipeline workers for the MessageChannel demo.

Step 4, Write main.js.

Step 5, Serve and observe.

Serve from a local HTTP server (e.g., or ) and open the console. Click each button and read the log:
Clone button: you should see a multi hundred millisecond round trip and the sender buffer still has its original byteLength.
Transfer button: you should see a dramatically lower round trip time (typically single digit or low double digit milliseconds even for 64 MB, varying by machine), byteLength of 0 on the sender immediately after postMessage, and.
Channel button: worker A and worker B exchange a message directly; main thread receives only the relay.

The exact millisecond figures depend heavily on your machine, browser, and what else is running, the point is the shape of the curve, not the absolute number.

Produce the artifact.

Fill in this decision template and keep it as your notes for this rung. Copy it verbatim and fill the blanks with your actual observed values.

Pitfalls.

Forgetting to include the buffer in the transfer list

If you omit the transfer list, structured clone copies the buffer. No error is thrown. The bug is invisible unless you check buf.byteLength afterward. The performance test will show clone like times.

Listing an object in the transfer list that isn't in the message

This throws a DataCloneError in some browsers and silently no ops in others. Always make sure every item in the transfer list actually appears somewhere in the message payload.

Using the buffer after transferring it

The view is over a zero length buffer. No exception is thrown on construction, but reads return 0 and writes are silently dropped. The spec says accessing a detached ArrayBuffer is not an error for typed array views, but the data is gone. Always null check or test buf.detached before using a buffer you may have transferred.

Transferring a typed array instead of its

Float32Array, Uint8Array, etc. are views, not transferable objects. Listing them in the transfer list throws a TypeError:

Forgetting on a transferred MessagePort

A MessagePort only delivers messages after it is "started". Assigning an onmessage handler starts it implicitly. But if you use instead, you must call manually, or messages queue silently forever:

Expecting transfer to be faster for small buffers

Transfer overhead is roughly constant, it involves bookkeeping work in the browser's internal threading machinery. For very small payloads (a few kilobytes or less), clone can be faster than transfer because the clone path is highly optimized and avoids the ownership transfer bookkeeping. Transfer wins decisively as buffer size grows. This is L06's territory, the judgment rung, but plant the seed here.

Trying to transfer a SharedArrayBuffer

SharedArrayBuffer cannot be transferred. Transfer implies exclusive ownership; SharedArrayBuffer is designed for shared access. Attempting to transfer one throws a DataCloneError. To pass a SharedArrayBuffer to a worker you simply include it in the message without a transfer list, the reference is cloned, not the data. This requires cross origin isolation headers (COOP + COEP), which is the subject of L09.

Transferring a port and then using the original

Once you transfer a MessagePort, the original handle in the sender's context is detached. Use ch.port1 on the main thread after you have transferred ch.port2.

Safari's partial transferable support

As of the time of writing, Safari does not support transferring ReadableStream, WritableStream, or TransformStream. OffscreenCanvas is also not supported on Safari. If your target audience includes Safari users, either feature detect these types or keep streaming work on the main thread. ArrayBuffer and MessagePort are safe universally.

Terms used.
Transfer list, The second argument to: an array of transferable objects that should be moved (not copied) to the receiver.
Transferable object, An object that supports transfer of ownership semantics via the structured clone algorithm. The sender's handle is detached after transfer. Current examples include ArrayBuffer, MessagePort, ImageBitmap, OffscreenCanvas, and several stream types.
Detached (neutered), The state of a transferable object after it has been transferred away. A detached ArrayBuffer has and; operations on it that require live memory throw TypeError.
ArrayBuffer.prototype.detached, ES2024 getter; returns true if the buffer has been transferred or explicitly detached. Universally supported as of 2024., ES2024 method that transfers an ArrayBuffer to a new ArrayBuffer in process (no worker needed), detaching the original. Useful for ownership sealing patterns.
Zero copy, A transfer where no bytes are physically copied between memory regions; instead, only the pointer/ownership metadata is updated. Transfer time is O(1) in buffer size rather than O(n).
MessageChannel, A factory for a pair of entangled MessagePort objects (port1 and port2). Anything posted to one port arrives at the other.
MessagePort, One endpoint of a MessageChannel. Transferable. Can be moved into any worker context to establish a direct communication pipe independent of the main thread hub., Method that must be called (or that onmessage calls implicitly) before a MessagePort delivers queued messages. Forgetting this when using addEventListener is a common silent bug.
Structured clone, The browser's serialization algorithm for postMessage. Used for objects not in the transfer list. O(n) in data size; the "toll" measured in L04.
Ownership handoff, The conceptual model for transfer: only one context can own a transferred resource at a time. This is the invariant that makes zero copy safe across threads.

Going deeper.

What to read and practice next:
MDN: Transferable objects, the canonical list with per browser compat tables; re check whenever targeting Safari or non Chrome browsers.
MDN: MessagePort, pay attention to the start / close lifecycle, and the messageerror event for deserialization failures.
MDN: ArrayBuffer.prototype.transfer, in process transfer and the resizable/fixed length distinction.
Experiment: build a pipeline where main becomes worker A (transfer) becomes worker B (transfer) becomes main, so a single buffer traverses three contexts without ever being copied. Observe total round trip time vs. the clone baseline.
Experiment: try transferring a MessagePort into a SharedWorker and confirm messages arrive from multiple tabs. This sets up the topology work in L10.

Bridge to L06, "When Offloading Helps vs. Hurts":

You now have the full toolbox for moving data efficiently across the worker boundary. The next question is whether the move is worth it at all. L06 builds a quantitative rubric: given a task's compute time and the serialization/transfer overhead, when does a worker win, and when does it lose to simple main thread chunking? The answer will surprise you for small tasks, and explain why most real offloading bugs are not in the transfer code but in the decision to offload in the first place.


Part 10. When Offloading Helps Vs Hurts.

When Offloading Helps vs. Hurts.
The judgment rung: Workers are not free, learn when chunking on the main thread beats spawning a thread entirely.

Tier: Intermediate Lesson handle: Produce a written decision rubric and back it with three worked cases, one where the worker clearly wins, one where main thread yielding wins, and one where the worker loses to serialization overhead, each with measurements justifying the verdict.

Intuition.

Picture a restaurant kitchen. The head chef (the main thread) is responsible for every dish that goes out, plating, finishing sauces, and handing plates to servers. When the kitchen is slammed, the solution is sometimes to hire a prep cook in a back room who handles all the chopping and mise en place. The head chef shouts an order through the pass through window, the prep cook works independently, then passes the prepped ingredients back.

That sounds efficient, until you realize that if the "prep" takes two seconds and the shouting and passing takes three seconds, you've made things slower. The prep cook only helps when the prep work is both substantial enough to justify the coordination overhead and truly parallelizable (the prep cook doesn't need to constantly check with the head chef while working).

Web Workers are exactly the prep cook. The round trip coordination, spawning the worker, serializing the message, the worker executing, serializing the result back, the main thread receiving it, has a real cost. That cost is fixed whether the task takes 1ms or 1000ms. The worker wins only when the task's compute time is large relative to that overhead. When it is not, you have paid real money for a slower, more complex kitchen.

This lesson is about building the habit of measuring before deciding, and knowing which categories of work almost never justify the move off thread.

What's actually happening.

The true cost model.

When you offload a task to a worker, you pay three distinct taxes:

1. Worker startup tax (one time)

Spawning a new Worker instance involves: fetching and parsing the worker script, initializing an isolated V8 context, allocating a fresh heap, and registering the thread with the OS scheduler. On modern hardware this typically runs somewhere in the range of a few milliseconds to tens of milliseconds depending on script size, browser, and device class. On a low end Android phone it can be much longer. Worker pools (covered in L08) amortize this cost by reusing long lived workers, but cold starts are real.

2. Serialization/deserialization tax (per message)

Every message through postMessage is structured cloned unless you use transferables (L05). Structured clone is not free. The cost scales with the size and complexity of the payload. Empirical measurements show that an object with around 1,000 keys serializes in sub millisecond time, 10,000 keys costs roughly 2, 3ms, and 100,000 keys can cost 30, 60ms, all on the main thread, because serialization happens on the calling side before the worker thread ever sees the data. That blocking serialize on main thread cost is the subtle killer: you were trying to unblock the main thread, but deserialization is measured in blocking milliseconds first.

3. Thread scheduling tax (ongoing)

The OS scheduler has opinions about when each thread actually runs. Two threads running concurrently can still experience contention for CPU cores, L2/L3 cache lines, and memory bandwidth. On a single core device or a heavily loaded system, your worker thread may simply queue behind other threads. True parallelism requires hardware parallelism.

The competing alternative: cooperative yielding on the main thread.

The main thread is single threaded, but it is not a monolith. The browser's event loop processes a queue of tasks. Every time a task completes, the browser has an opportunity to handle input events, run animations, and re render. If you can break a long computation into chunks small enough that each chunk fits in a single task (a common heuristic is keeping tasks under 50ms to stay below the "long task" threshold), you get responsive UI without touching a worker.

The modern scheduling toolkit for doing this, Yields execution back to the event loop and reschedules the continuation as a task at the front of the queue (not the back, which is the trap of ). This is the cleanest modern API for cooperative multitasking on the main thread. As of 2025, 2026, it has broad support in Chromium based browsers; check caniuse for current Firefox/Safari status before relying on it in production., Schedules a callback with an explicit priority (, or ). Useful when you have multiple categories of work competing for the main thread and want coarse control over their ordering. Landed in Chrome 115; browser support is not universal, always check current tables., Schedules work during idle periods, giving the callback a deadline object with timeRemaining. Good for genuinely deferrable background work but notoriously hard to reason about latency, the browser may not become idle for a long time under load. Not available in all browsers (check for the Safari situation at time of writing); common pattern is to fall back to setTimeout., A lower level primitive that lets a running task poll "has the user interacted while I've been running?" Useful inside a custom yielding loop. Note: the spec is in flux, the API may move to window.scheduler; verify current placement in MDN before use.

The key insight: for work that is CPU bound but also sequential (each chunk depends on the previous result), cooperative yielding on the main thread can be the right call. Workers add value when work is genuinely parallel, when the worker can run independently for a long time without needing to coordinate with the main thread on every step.

Latency bound vs. throughput bound work.

This distinction matters:
Throughput bound work (image encoding, hash computation, WASM simulation, JSON diff over a large tree): the bottleneck is raw CPU time. Here workers can genuinely run in parallel with main thread animation and input handling, and the win is real if compute dominates serialization.
Latency bound work (responding to a user click, reading a form value, DOM manipulation, anything that must produce visible output quickly): latency is the thing that matters, and round trip message passing to a worker adds latency. You cannot do DOM reads or writes in a worker, so anything that requires immediate DOM access belongs on the main thread, period.

Memory cost.

Each Worker instance maintains its own heap. For a typical non trivial worker script, this can mean several megabytes of resident memory per worker instance. On mobile devices with 2, 4GB total RAM shared across many tabs and processes, spawning many workers can cause pressure that hurts more than the off thread compute helps. This is one of the reasons the worker pool pattern (L08) caps the number of concurrent workers, typically at or fewer.

The workflow (copy this).

Use this procedure any time you are tempted to move a task off the main thread.

Step 1, Profile first.

Before writing a single, measure what you actually have. Open Chrome DevTools Performance panel, record a trace while performing the interaction that feels slow, and find the long tasks. Note: the flame chart shows you the call tree inside each task; look for the deepest, widest synchronous call.

Step 2, Classify the work.

Ask three questions:
Does this work touch the DOM or any main thread only API? If yes, it cannot go in a worker, stop here.
Does this work produce results that must be returned to the main thread as a large payload? If yes, estimate the serialization cost (see Step 3).
Is this work genuinely parallelizable, or is it sequential with many small decision points that require main thread state?

Step 3, Estimate serialization cost.

Before building a worker, measure what it would cost to serialize the input and output. Use around a structuredClone call (the same algorithm postMessage uses):

Do this for both the input (data going to the worker) and the expected output (data coming back). If the round trip clone cost is within an order of magnitude of your task's compute time, a worker will not help and may hurt.

Step 4, Try yielding first.

If the task is sequential and long, try chunking it with before reaching for a worker:

Measure INP (Interaction to Next Paint) before and after. If it's now acceptable, ship this, you have saved the complexity of a worker.

Step 5, If yielding is not enough, benchmark the worker overhead.

Write the simplest possible worker version of your task. Measure:
Worker startup time (time from to the first onmessage being callable)
Message serialization time (Step 3 above)
Worker compute time
Total round trip time from postMessage to result onmessage

Compare total round trip time to your current main thread blocking time. The worker only wins if: round trip blocking time AND the main thread is meaningfully unblocked during the worker's compute phase (i.e., the user can interact during that window).

Step 6, Decide and document.

Record which path you chose and why, with numbers. This protects future engineers from re litigating the decision without data.

The rubric table below is the same decision, worked as questions instead of a flow, use whichever reads faster for the case at hand.

Produce the artifact.

Below are three worked cases. For each, a measurement setup is described, a verdict is given, and the reasoning is made explicit. Use these as a template for your own decisions.

Case 1: Image histogram computation, Worker wins.

Setup: A photo editing app computes a color histogram over a 4000 no 3000 pixel image (48MB of raw RGBA data). The operation iterates over every pixel and accumulates counts into 256 buckets per channel, roughly 12 million iterations.

Measurements:

Result payload: The histogram output is an array of 768 integers (3 channels no 256 buckets), trivially small to serialize back.

Verdict: Worker wins.

Reasoning: The compute is 180ms, more than enough to freeze the UI and hurt INP. The input is a large binary ArrayBuffer that can be transferred (not cloned) in near zero time. The output is tiny. The work has no DOM dependency. The worker runs in true parallel: the user can pan, zoom, and adjust other controls while the histogram computes.

The worker setup:

Rubric confirmation: compute (180ms) serialization overhead (sub millisecond via transfer). Parallelism is real, no DOM needed. Worker wins clearly.

Case 2: Sorting a list for display, Main thread yielding wins.

Setup: A dashboard renders a list of 5,000 report items. On each filter change, the list must be re sorted and the DOM must be re rendered with the new order.

Measurements:

Serialization estimate:

Verdict: Main thread wins. No offloading needed.

Reasoning: The sort itself is 3ms, below the 50ms long task threshold and unlikely to cause perceptible jank on its own. The serialization of 5,000 objects to send to a worker costs more than the sort does. Even if you solved that with transferables (which you can't here, objects are not binary buffers), you still need to get the sorted data back to the main thread to actually render it into the DOM. The DOM mutation is unavoidable on the main thread.

The right answer is to do nothing, or, if you are also doing expensive DOM diffing, to break the DOM update loop into chunks with:

Rubric confirmation: compute (3ms) serialization overhead (8, 15ms). DOM mutation required on main thread. Yielding addresses the real problem (chunked DOM writes) without the worker overhead.

Case 3: Streaming JSON diff, Worker loses to serialization.

Setup: A developer tools panel receives a WebSocket stream of JSON state snapshots from a server and needs to diff each snapshot against the previous one to highlight changes. Each snapshot is a large nested object (approximately 50,000 keys, 2MB when stringified).

Measurements:

Verdict: Worker loses.

Reasoning: The compute time ( 40ms) is real and approaches the long task threshold, which makes it tempting to offload. But the total clone cost to send both states to the worker ( 90, 120ms) is more than double the compute cost. You would spend 90, 120ms blocking the main thread to serialize, wait 40ms for the worker to compute, then spend another few milliseconds receiving the diff back, for a total wall clock time that is 3, 4x longer than just running the diff synchronously.

There is no binary representation to use transferables here. The objects are plain JavaScript with nested structures and string keys.

The better paths:
Maintain a persistent worker with state. Instead of sending both full states every time, keep the previous state in the worker's memory. On each update, only send the delta/patch, a fraction of the size. This requires the worker to be long lived and stateful rather than stateless.
Restructure the data. If the snapshots are expressed as binary diffs at the transport layer (e.g., JSON Patch RFC 6902, or MessagePack), the serialization cost drops dramatically.
Yield on the main thread. If the diff algorithm can be structured as an iterator that processes one subtree at a time, yield between subtrees and keep the task under 50ms each iteration.

Rubric confirmation: compute (40ms) serialization overhead (90, 120ms). Worker loses. Redesign the data flow first; only then reconsider offloading.

The decision rubric (fill this in for your own tasks).

Scoring: If you get mostly "worker favorable" answers, offload. If you get mostly "yield favorable," use cooperative yielding. If you get "do nothing" or a mix dominated by serialization cost, keep it on the main thread and optimize the algorithm instead.

Pitfalls.

Pitfall 1, Measuring compute but not serialization.

The most common mistake. You profile the task, see it takes 80ms, and immediately reach for a worker. You forget to measure what it costs to send the data. Always run with before writing any worker code. (Remember: even if you use postMessage which doesn't call structuredClone by name, the same algorithm runs under the hood, with the same cost.)

Fix: Make serialization cost measurement a mandatory step in your decision process. It belongs in your profiling notes before you write any worker scaffolding.

Pitfall 2, Paying startup cost on every task.

Creating a inline every time you need to do a task pays the startup cost (script fetch, parse, context initialization) for each invocation. For tasks that are triggered by user interaction, this can mean tens of milliseconds of hidden overhead on every click.

Fix: Instantiate the worker once (at module load time or on first use) and keep it alive. For recurring workloads, use a worker pool (L08).

Pitfall 3, Treating the worker as synchronous.

Because worker communication is async, inexperienced code often serializes calls: send task A, wait for response, send task B, wait for response. This wastes the worker's idle time and can make latency worse than the main thread version.

Fix: Use a task queue with correlation IDs so multiple tasks can be in flight simultaneously. Comlink (L07) and the worker pool pattern (L08) handle this for you.

Pitfall 4, Yielding but not actually chunking.

Calling or once at the end of a 200ms synchronous function does nothing useful, the long task still runs for 200ms before the yield point is ever reached.

Fix: Yield at intervals inside the computation loop, not after it. A common heuristic: yield every 50 iterations, or check inside the loop and yield whenever more than 5ms has elapsed since the last yield point.

Pitfall 5, Using as a yield when is available.

puts the continuation at the back of the task queue. Any other queued tasks, including tasks from unrelated sources, will run first. Under load, this can mean your work resumes after a significant, unpredictable delay. puts the continuation at the front of the queue, resuming at the next scheduling opportunity without getting leapfrogged.

Fix: Use where available. Feature detect and fall back:

Pitfall 6, Offloading DOM bound work.

Workers have no access to the DOM, window, document, or most browser APIs that require a browsing context. Attempting to access these throws immediately in worker scope. This is a hard constraint, not a configuration option.

Fix: Any code that reads or mutates the DOM cannot run in a worker. Separate pure computation (worker eligible) from DOM interaction (main thread only). If the task mixes both, restructure it: compute in the worker, receive results on the main thread, apply DOM mutations there.

Pitfall 7, Ignoring mobile performance characteristics.

Benchmarks on a high end desktop can be deeply misleading. On a mid range Android device, worker startup can be several times slower, serialization costs are higher (slower JavaScript engines), and memory pressure from multiple worker heaps may trigger GC pauses elsewhere.

Fix: Always profile on your actual target device profile, specifically the low to mid range phones that make up a large fraction of real users. Chrome DevTools' CPU throttling (4x or 6x slowdown) is a useful approximation when you don't have the hardware.

Terms used.
Long task, A task on the main thread that takes longer than 50ms, as defined by the Long Tasks API. Long tasks block rendering and input handling for their duration, degrading INP.
INP (Interaction to Next Paint), A Core Web Vital metric measuring the latency from user input to the next visual update. Long tasks on the main thread directly hurt INP.
Cooperative multitasking, A programming model where long running code voluntarily yields control back to the event loop at regular intervals, allowing the browser to handle input and rendering between chunks of work. The alternative to preemptive multitasking (which the OS does between OS threads)., A browser API that yields control to the event loop and re schedules the continuation at the front of the task queue, preserving priority. Currently well supported in Chromium based browsers; check current tables for Firefox/Safari., A browser API for scheduling tasks with explicit priority levels (, ). Useful for controlling relative ordering of competing tasks on the main thread.
requestIdleCallback, A browser API that defers a callback to run during idle periods. Suitable for genuinely background work; unreliable for latency sensitive tasks., An API that lets running code poll whether user input is waiting to be processed. Allows custom yielding loops that only yield when necessary. API placement may shift; verify in current MDN docs.
Startup tax, The one time cost of spawning a new Worker: fetching and parsing the script, allocating a heap, and initializing a new JavaScript context. Amortized to near zero by long lived (pooled) workers.
Serialization tax, The per message cost of structured cloning data across the worker boundary. Scales with payload size and complexity. Paid on the main thread for outgoing messages.
Transferable, An object (such as ArrayBuffer, ImageBitmap, MessagePort) whose ownership can be transferred to another context in near constant time, bypassing the clone cost.
Latency bound work, Work where the constraint is how quickly a result appears to the user. Workers add round trip latency; latency bound work rarely benefits from offloading.
Throughput bound work, Work where the constraint is raw CPU time over a large input. True compute heavy workloads with binary inputs are the primary use case for workers.
structuredClone, The standalone function (or the algorithm used internally by postMessage) that deep clones a JavaScript value. Its cost is a reliable proxy for what postMessage will cost without transferables.

Going deeper.

The next natural step is measuring your own application. Take one real feature that has bothered you as "a bit slow," run the decision rubric above, and collect actual numbers for compute time and serialization cost. The act of measuring is more valuable than any heuristic.

For further reading:
MDN: Scheduler API, Current documentation for and, including browser compatibility tables you should check at the time you write production code.
web.dev: "Optimize long tasks", A well maintained guide from the Chrome team covering yielding patterns, INP, and task decomposition.
web.dev: "Web worker overview", High level overview covering the taxonomy of worker types and their tradeoffs.
WICG Scheduling APIs repository, The living spec and discussion for, isInputPending, and related primitives. Useful for understanding what is stable vs. in flux.

Bridge to L07: Once you have decided that a worker genuinely earns its keep, the next friction point is raw postMessage ergonomics. You end up writing correlation ID bookkeeping, manually pairing requests to responses, and managing error propagation across the thread boundary. L07 (Comlink Style RPC Ergonomics) shows how an RPC abstraction makes worker calls read like local async function calls, and teaches you exactly where that convenience costs you in ways that the benchmark will not show.


Part 11. Comlink Style Rpc Ergonomics.

Comlink Style RPC Ergonomics.
From switchboards to method calls: replace raw postMessage plumbing with a proxy based RPC layer so worker methods feel like ordinary async functions, and learn exactly where that feeling lies.

Tier: Advanced Lesson handle: Replace a hand rolled message switchboard worker with a Comlink wrapped API so the main thread calls directly, including one case that passes a callback via Comlink.proxy and one that forces a transferable, then articulate where the abstraction leaks.

Intuition.

Imagine you are managing a team of specialists in a back room. Under the raw postMessage model, every interaction goes through a wall mounted intercom. You shout a message type, tag it with a request ID, wait for a reply with a matching ID, and hope you remembered to handle every error case in your dispatch loop. If you need the specialist to call you back, say, to report incremental progress, you have to set up a second intercom channel going the other direction, correlate those IDs, and clean up when the conversation ends.

Comlink tears down the wall and replaces the intercom with a telephone that looks exactly like a local object. You pick it up, call a method, and get a Promise back. Under the hood the library is still shouting through the wall, it uses ES Proxies to intercept every property access and method call on your side, turns each one into a tagged postMessage, waits for the reply, and resolves the Promise. But that machinery is invisible unless you go looking for it.

The critical thing to internalize, the reason the later sections of this lesson exist at all, is that Comlink is a very good illusion, not a teleporter. The wall is still there. Every method call still crosses the thread boundary. The costs from Lessons 4 and 5 (serialization toll, transferable handoffs) are still being paid; Comlink just handles the bookkeeping automatically. When the illusion surprises you, it will surprise you at exactly the boundary where the underlying plumbing shows through.

What's actually happening.

The raw postMessage problem Comlink solves.

A bare worker exchange looks like this:

This works, but it is boilerplate you will write again every project. The callWorker function is essentially an RPC stub, pending is a manual correlation table, and you still have to write the dispatch switch on the worker side. Once you add progress callbacks, worker to main calls, or class instances that hold state, the ceremony multiplies fast.

ES Proxies: the engine under Comlink's hood.

JavaScript's Proxy object lets you intercept any operation on a target object, property reads, function calls, new constructions, in checks, and more. Comlink exploits this by returning a Proxy from wrap whose handler intercepts every access and converts it into a postMessage round trip, returning a Promise for the result.

When you write:
The Proxy's get trap fires for, returns another callable Proxy.
You call that callable Proxy with.
The apply trap fires; Comlink serializes the call  and posts it through the worker's port.
The worker's Comlink runtime receives it, walks the exposed object's property, calls it, and posts back.
The main thread Promise resolves with result.

Every single step, method call, property read, class instantiation, is a full round trip. There is no caching, no batching. proxy.a.b.c is three separate round trips.

The Proxy makes the call read like a local function; every step it hides is still a full postMessage round trip.

The expose / wrap contract.

installs a message listener on endpoint (defaulting to self in a worker) that handles incoming RPC calls against value. value can be a plain object, a class, a function, or an instance.

returns the Proxy described above, typed generically so TypeScript knows the shape of the far end.

The two calls must operate on matched endpoints, either the same Worker/self pair (for dedicated workers) or two MessagePorts from the same MessageChannel.

proxy, passing functions across the boundary.

Functions are not structured cloneable (see Lesson 4's table). You cannot hand a callback to a worker method directly; Comlink will throw. Instead you wrap it with. This signals Comlink to create a MessageChannel, expose the function on one port, and send the other port to the worker. The worker receives a proxy back to your function, not the function itself. When it calls that proxy, another round trip happens, this time in the worker to main direction.

Consequence: every proxy wrapped callback carries its own MessageChannel that stays alive until explicitly released. Forgetting this is the most common Comlink memory leak.

transfer, forcing transferable ownership.

wraps a value so that Comlink will include the listed transferables in the postMessage call's transfer list, giving zero copy handoff (Lesson 5). Without this, even an ArrayBuffer you pass as an argument goes through structured clone, Comlink does not automatically detect transferables inside arguments.

transferHandlers, extending the type system.

Comlink's serialization pipeline is a pluggable registry: Comlink.transferHandlers is a Map keyed by string. Each handler is an object with three methods, returns true if this handler owns the value., returns., reconstructs the value on the other side.

Both sides must register the same handler before any message that uses it is sent. Comlink's built in proxy handler is itself a transferHandler entry, it is not special cased in the core; you can study it to model your own.

The releaseProxy symbol.

sends a cleanup message to the worker side and closes the underlying MessagePort (or removes the listener). Until you call this, both threads hold live references. When WeakRef is available and Comlink detects it, the library may call releaseProxy automatically when the proxy is garbage collected, but this is not a guarantee you can rely on in production, do it explicitly when you are done.

The workflow (copy this).

This procedure takes you from a raw switchboard worker to a fully Comlink wrapped API with a callback and a transferable.

Step 0, install Comlink

Comlink ships as an ES module  and a UMD build. In a modern bundler (Vite, esbuild, webpack 5) you can import it like any other package. In a plain environment you can use an unpkg URL. Comlink has no runtime dependencies.

Step 1, write the hand rolled version you are replacing

Create:

And:

This is the switchboard. Note what it is missing: there is no ergonomic way to pass a callback, no way to enforce transferables on arguments, and you have to grow the switch every time you add a method.

Step 2, write the Comlink worker

Create:

Step 3, write the Comlink main thread

Create:

Step 4, verify the equivalence

Run both versions side by side. The outputs from and should be identical. Open DevTools Performance and compare the main thread timeline: the Comlink version has the same number of inter thread messages for plain calls, but the proxy callback adds one extra round trip per invocation.

Step 5, add a custom transferHandler (optional extension)

Both worker and main must register the handler before any message that needs it:

Now Float32Array arguments are automatically zero copy on every call, without requiring Comlink.transfer at the call site.

Produce the artifact.

Below is the skeleton to fill in. The blanks  mark exactly the decisions that prove you have internalized this lesson. Fill them in, verify the output matches the raw version, and you have completed Rung 7.

When complete, answer these questions in comments at the top of your main file:
How many postMessage round trips does a single call produce?
How many additional round trips does each onProgress invocation add?
After, what is buffer.byteLength on the main thread?
Name one situation where is strictly necessary and one where you could avoid it.
What happens if you forget?

Pitfalls.

Every property access is a round trip.

Comlink's proxy model is depth first: proxy.config returns another Promise wrapped Proxy, and you must await each level. Design your worker API to return aggregated values rather than exposing deeply nested property trees.

The proxy callback leaks a MessageChannel.

Every call to creates a MessageChannel and registers fn as a Comlink exposed endpoint on one of its ports. That port, and your function, will stay alive until either side calls releaseProxy. If you pass a new on every invocation inside a loop, you will leak one port per iteration.

Forgetting releaseProxy on wrap.

The proxy returned by holds a reference to the underlying port. After you terminate the worker, call to release the port reference too. Skipping it does not crash anything, but it prevents the port from being garbage collected in environments where the GC would otherwise claim it.

Assuming transfer is automatic.

Comlink does not inspect arguments for transferables. Passing a bare ArrayBuffer without Comlink.transfer will structured clone it, paying the full copy cost. If your argument is large binary data, always wrap it:

Trying to await a proxy property before awaiting.

Because every proxy access is async, you cannot destructure a proxy synchronously:

You must either call through the proxy  or explicitly await the resolved value and then call it. The former is almost always what you want.

Classes and constructors.

Comlink supports exposing a class and calling new on the proxy:

Each round trip creates a new instance on the worker. That instance is itself a proxy, meaning every method call on instance is another round trip. Track instances explicitly and release each one.

Non transferable types throw at the boundary.

Passing an Event, a DOM element, or any Request/Response without a custom transferHandler will throw a DataCloneError. Comlink surfaces this as a rejected Promise, the error message will mention structured clone. Register a transferHandler for such types before the first message that uses them, on both sides.

Callbacks are slow for high frequency invocation.

Every onProgress call through a Comlink.proxy wrapped callback is a postMessage round trip. For a progress bar that updates at 60 fps this is fine. For a tight inner loop reporting each iteration, it will destroy throughput. Use callbacks for human perceptible events; use return values or SharedArrayBuffer (Lesson 9) for high frequency signaling.

Terms used.
RPC (Remote Procedure Call), a pattern where a caller invokes a named procedure on a remote context (here: a different thread) as if it were local, with the transport details hidden by a layer of indirection.
ES Proxy, a built in JavaScript object that wraps a target and intercepts fundamental operations (get, set, apply, construct, etc.) via a handler. Comlink uses Proxies to intercept every operation on the remote API object., installs a message listener on the endpoint that handles incoming RPC calls against value. Called inside the worker., returns an ES Proxy that turns property accesses and method calls into postMessage round trips. Called on the main thread (or any caller context)., wraps a function (or object) so it is transferred as a MessagePort backed proxy rather than cloned. Necessary for passing callbacks across the boundary. Creates a live channel that must be released., annotates a value so Comlink includes the listed transferables in the postMessage transfer list, enabling zero copy handoff of ArrayBuffer and other transferable types.
Comlink.releaseProxy, a Symbol; calling sends a cleanup message and closes the underlying port, enabling both ends to be garbage collected.
transferHandler, a Comlink registered object  that teaches Comlink how to marshal a type that is neither structured cloneable nor natively transferable. Both sides must register the same handler.
Comlink.transferHandlers, the global where handlers are registered. Comlink's own proxy handler is an entry in this map.
Round trip, one postMessage call plus one reply. In the Comlink model, every property access and method invocation is at minimum one round trip.
Structured clone, the serialization algorithm used by postMessage (and Comlink, by default) to copy values across the thread boundary. Functions, DOM nodes, and some other types are not cloneable; see Lesson 4.
Leaky abstraction, an abstraction that hides implementation detail most of the time but forces the detail to the surface in edge cases. Comlink's local call feel leaks whenever you hit round trip cost, deep property access, proxy lifecycle, or DataCloneError.

Going deeper.
The Comlink README is the definitive reference: github.com/GoogleChromeLabs/comlink. Read the structured clone table, the transferHandler examples, and the releaseProxy section carefully, they are the parts most tutorials skip.
Surma's original design post ("Comlink: Making Web Workers fun again", available on web.dev and his personal blog) explains why ES Proxies were the right primitive for this problem and what alternatives were considered.
Measure before adopting. Comlink is the right call when you have a stable, non trivial worker API and developer ergonomics outweigh the marginal overhead of proxy machinery. For a single one shot computation, a hand rolled promise (as in Lesson 2) is less indirection. Run the workflow from Lesson 6's decision rubric against your actual workload before committing.
Next rung, Lesson 8: Worker Pools and Task Scheduling. Comlink solved the ergonomics of a single worker call. The next problem is scale: what happens when you have many tasks, more tasks than threads, tasks that fail, and tasks that must be cancelled? Lesson 8 builds a pool that maps queued tasks onto a fixed set of long lived threads sized to navigator.hardwareConcurrency, and handles backpressure, cancellation, and error propagation, turning the individual Comlink style call you have now into a production grade scheduling primitive.


Part 12. Worker Pools And Task Scheduling.

Worker Pools and Task Scheduling.
Managed compute, not one shot threads: Build a fixed pool of long lived workers sized to the hardware, and route tasks through it with queuing, backpressure, cancellation, and proper error propagation.

Tier: Advanced Lesson handle: Build a reusable worker pool that sizes itself to hardwareConcurrency, accepts queued tasks returning Promises, distributes them across workers, handles a task that throws, and supports cancellation, then prove throughput scaling versus a single worker.

Intuition.

Think of a restaurant kitchen. When the restaurant opens, it doesn't hire one cook and fire them after each dish. It also doesn't hire a new cook for every single order. It staffs a fixed number of cooks (sized to the kitchen's capacity), posts incoming orders on a board, and each cook picks up the next ticket the moment they finish the current one.

Workers in a browser are the same economics. Spawning a new worker for each task carries a non trivial startup cost, browsers must allocate a new OS thread, parse and compile the worker script, and initialize the JS runtime context. That cost is typically in the tens of milliseconds range, which is fine if the task runs for seconds, but catastrophic if you're dispatching hundreds of short jobs. A pool amortizes startup cost across the pool's entire lifetime: pay it once per worker, not once per task.

At the same time, spawning one worker per logical CPU core and never spawning more captures true hardware parallelism without wasting memory or scheduling budget on threads the OS can't run simultaneously anyway. navigator.hardwareConcurrency gives you the reported logical processor count, making your pool self sizing rather than magic numbered.

The queue is the third component. When all workers are busy, new tasks don't get dropped, they wait. This is the key architectural shift from L07 (Comlink style RPC, which still treats workers as individual one shot handles) to L08: you are now building a compute resource that accepts unlimited logical work and maps it onto bounded physical concurrency.

What's Actually Happening.

Worker startup cost and why long lived pools win.

Each call:
Creates a new OS level thread (or uses a thread from the browser's internal thread pool).
Downloads (or retrieves from cache) and parses the worker script.
Initializes a fresh V8/SpiderMonkey isolate for the worker's global scope.

Benchmarks from Mozilla place raw instantiation around 40 ms on typical hardware, with variance of a few milliseconds. This is stable across modern browsers. The cost does not shrink with repeated calls, there is no "warm" path for spinning up a worker quickly. A long lived pool therefore pays this cost exactly poolSize times total, whereas a spawn per task strategy pays it once per task.

navigator.hardwareConcurrency.

navigator.hardwareConcurrency returns the number of logical processors the browser is willing to expose. The value is available both on the main thread (window.navigator.hardwareConcurrency) and inside workers (self.navigator.hardwareConcurrency), because WorkerNavigator also exposes this property.

Two important caveats:
Browsers may report less than the real count. The spec explicitly permits under reporting to reflect a safer bound on concurrent workers. Safari on Apple Silicon hardware has historically reported half the physical count. Never treat the number as the true CPU ceiling, treat it as the browser's recommendation for your pool size.
Minimum one defense. On unusual environments the value can theoretically be 0 or undefined. Always guard.

A common production practice is to also apply a maximum cap, something like, so that the pool doesn't grow unreasonably on 32 core workstations where 32 JS threads would waste memory without delivering real throughput gains for typical browser workloads.

The task queue and the pending promise pattern.

The pool exposes a method that always returns a Promise. When a worker is available, the task dispatches immediately. When all workers are busy, the task is pushed onto a queue as a deferred object containing:
The payload and any transferables.
The promise's resolve and reject callbacks.
An optional AbortSignal for cancellation.

When any worker finishes its current task, the pool pulls from the front of the queue (FIFO is the simplest and fairest strategy) and dispatches the next pending task to that now idle worker.

This is identical in structure to a thread pool in every language, the novelty is expressing it with Promises rather than OS synchronization primitives.

A pooled worker is always in exactly one of these states; the queue only matters for deciding what happens on the Busy becomes Idle edge.

Dispatch strategies.

Round robin distributes tasks in rotation, ignoring current load. It is simple and produces even distribution when tasks have uniform duration.

Least busy (also called shortest queue or minimum load) routes each new task to whichever worker currently has the fewest in flight tasks. For heterogeneous task durations this avoids piling tasks onto a slow worker while others sit idle. In a simple pool with one task at a time per worker semantics, this degenerates to "find any idle worker," which is what the queue handles anyway. Least busy becomes meaningful when workers can hold a small per worker queue rather than a single global queue.

For most use cases, a single global queue with any idle worker dispatch is correct and simpler to reason about.

Backpressure.

Backpressure is the signal the pool sends back to the caller when the queue grows beyond a safe threshold. Without it, a fast producer can fill the queue without bound, consuming memory and deferring tasks so long their results are irrelevant.

The simplest form: expose a queueDepth property and let callers check it before submitting. A stronger form: return a rejected promise (or throw synchronously) when a configured maxQueueLength is exceeded. The most ergonomic form mirrors Node.js stream backpressure, return a that resolves when the pool drains below the threshold, letting callers await the signal before resuming.

For a browser pool handling UI related work, a hard cap with immediate rejection is usually fine, the caller can retry or surface an error. For a batch processing scenario, an style is more natural.

Cancellation via AbortSignal.

AbortSignal is a transferable object as of recent browser versions, which means it can be passed to a worker via postMessage without cloning. This enables true cooperative cancellation: the worker can check signal.aborted between computation steps and bail out early, rather than running to completion and returning a result that no one wants.

For tasks that have already been dispatched to a worker: pass the AbortSignal alongside the payload. The worker listens for the abort event and rejects its own work.

For tasks still waiting in the queue: cancellation is simpler, when the signal fires, remove the task from the queue and reject its promise immediately, without involving any worker at all.

The key point: is a sledgehammer, it kills the worker process entirely and breaks the pool. For per task cancellation, always prefer cooperative signal based cancellation that leaves the worker alive and available for the next task.

Error propagation.

Errors that occur inside a worker's onmessage handler need to surface back as rejected Promises on the main thread. This requires an explicit error protocol in the message format: the worker posts back either or. The pool catches and calls on the corresponding pending task. Workers also fire an onerror event for uncaught exceptions; the pool should handle this too, rejecting the in flight task and returning the worker to the idle pool.

Task granularity and head of line blocking.

A worker executes tasks sequentially within its own thread. If you enqueue one 10 second task and 99 one millisecond tasks, and your pool has one worker, the 99 fast tasks wait behind the slow one. This is head of line blocking.

Fixes:
Size the pool appropriately so other workers can absorb the fast tasks while one worker is occupied with the slow one.
Decompose long tasks into smaller chunks that the worker can process incrementally, posting progress updates back to the main thread.
Assign task types to separate pools (a "heavy" pool and a "light" pool) so a class of slow tasks can never starve a class of fast ones.

The Workflow (copy this).

This is a complete, runnable implementation you can drop into any project.

Step 1: Write the worker script.

Step 2: Write the pool.
Note on task identification: The implementation above sketches the concept. In production, store activeTaskId on each slot so the error handler can look up and reject exactly the right pending promise. See the "Pitfalls" section for the full pattern.

Step 3: Write the demo page (index.html).

Step 4: Serve and observe.

You must serve from a local HTTP server (workers require same origin and don't load via ). Use any static server:

Open the browser console. Click "Run 20 tasks on pool", then "Run 20 tasks on single worker". The pool's elapsed time should be roughly of the single worker time for CPU bound tasks with no serialization bottleneck.

Produce the Artifact.

Your deliverable for this rung is a worker pool that passes all four checks below. Fill in the blanks where indicated.

Artifact checklist.

Skeleton to extend.

Pitfalls.
Spawning a worker per task.

Symptom: The code does inside run on every call. Each invocation pays the full startup cost, then the worker is discarded. For tasks shorter than 500 ms this will be slower than doing the work on the main thread.

Fix: Spawn all workers once at construction time and reuse them indefinitely.
Not guarding hardwareConcurrency.

Symptom: navigator.hardwareConcurrency returns undefined or in certain embedded WebViews or server side rendering environments, causing to be called zero times and the pool to silently accept tasks that never complete.

Fix:

The provides the fallback; ensures you always have at least one worker.
Calling for per task cancellation.

Symptom: When a task is cancelled, the code calls to stop it. This destroys the worker entirely and removes it from the pool, shrinking pool capacity with every cancellation. Eventually the pool has zero workers.

Fix: For cancellation, use cooperative AbortSignal based cancellation. Terminate only when shutting down the entire pool. If a worker truly must be killed mid task (e.g., runaway computation), replace it with a freshly spawned worker so pool size stays constant.
onerror silently swallowing errors without rejecting the pending Promise.

Symptom: A task that throws an uncaught exception in the worker fires worker.onerror, but the pool's handler doesn't know which taskId was in flight on that worker, so the corresponding Promise hangs forever.

Fix: Store activeTaskId on each worker slot (see the artifact skeleton above). When onerror fires, look up the slot by worker reference, retrieve the taskId, reject and clean up the pending entry, clear activeTaskId, then call.
Unbounded queue causing memory exhaustion.

Symptom: A fast producer fires hundreds of tasks per second. All workers are busy with slow tasks. The queue grows without bound, holding megabytes of payload objects that have no chance of being consumed before they're stale.

Fix: Set maxQueueSize in the constructor options and return a rejected Promise when the limit is hit. Expose queueDepth so callers can observe backpressure. For streaming producers, expose a drain awaitable.
Head of line blocking from uneven task durations.

Symptom: One very slow task occupies a worker for many seconds. The queue drains through all other workers, and then the fast follow up tasks stack up waiting for the slow worker to finish. Total throughput drops below what a single well chunked main thread approach would achieve.

Fix: Decompose long tasks into incremental chunks if possible. For unavoidably long tasks, size the pool so that one worker being occupied with a slow job doesn't starve all others. Two separate pools ("heavy" and "light") solve the case where task duration bimodal by type.
Forgetting on the Worker constructor.

Symptom: The worker script uses import or ES module syntax. In Chrome and Firefox, (the classic form) does not support ES module syntax inside the worker. The worker fails silently or with a generic script error.

Fix: Pass to the Worker constructor:

This is broadly supported in modern browsers but check your target matrix, some legacy environments require a bundler to transform the worker to classic format.
Measuring throughput incorrectly and drawing wrong conclusions.

Symptom: The pool appears slower than a single worker in the benchmark. On investigation, the tasks run in under 1 ms each, the test is measuring serialization and scheduling overhead, not compute. The reader concludes pools are harmful.

Fix: Use tasks with measurable compute duration (100 ms+) for throughput benchmarks. For sub millisecond tasks, recall L06's lesson: if compute cost is lower than communication cost, keep the work on the main thread entirely and skip workers altogether.

Terms Used.
Worker pool: A fixed set of long lived Web Workers that share a common task queue and collectively process submitted jobs, amortizing startup cost across the pool's lifetime.
navigator.hardwareConcurrency: A read only integer property on both Navigator and WorkerNavigator that returns the number of logical processor cores the browser is willing to expose. Used to size pools to the hardware without manual configuration.
Task queue: A FIFO data structure that holds submitted jobs that cannot immediately dispatch because all workers are busy. Jobs dequeue in order as workers become idle.
Backpressure: The mechanism by which a pool signals producers to slow down or stop when the task queue grows beyond a safe threshold. Can be expressed as a synchronous cap (reject immediately), a queueDepth property, or an awaitable drain signal.
Head of line blocking: The condition where one slow task occupying a worker prevents subsequent tasks from dispatching, even when other tasks are short. Addressed by pool sizing, task decomposition, or separate pools per task type.
Round robin dispatch: A strategy that assigns successive tasks to workers in rotation, regardless of their current load. Simple and fair for uniform task durations.
Least busy dispatch: A strategy that routes each new task to the worker with the fewest in flight tasks (or the only idle worker). Fairer than round robin for heterogeneous task durations.
Cooperative cancellation: A pattern where the caller signals cancellation intent via AbortSignal; the worker or the pool honours the signal by checking signal.aborted and rejecting gracefully, rather than having the thread forcibly killed.
AbortSignal (transferable): In modern browsers, AbortSignal is a transferable object and can be passed across the worker boundary via postMessage. This enables the worker itself to observe cancellation without the pool terminating the worker process.: Forcibly destroys a worker's thread and global scope. All in flight work is lost. Appropriate for pool shutdown, not per task cancellation.
onerror (worker event): Fires on the worker handle (main thread side) when an uncaught exception escapes the worker's global scope. Distinct from in band error messages posted via postMessage.
poolSize: The number of workers in the pool. For CPU bound tasks, optimal poolSize ≈ hardwareConcurrency. For I/O bound tasks (rare in browser workers), a larger pool can improve utilization.
drain: An awaitable that resolves when the task queue is empty and all workers are idle. Useful for coordinating batch completion before cleanup or rendering.
Transferable aware job payload: A task submission that includes both the serialisable payload and a list of Transferable objects (ArrayBuffers, MessagePorts, etc.) to be zero copy handed off to the worker, avoiding the serialization toll described in L04 and L05.

Going Deeper.

What to read next.
MDN: navigator.hardwareConcurrency, verify the current spec text and browser specific caveats. The MDN GitHub source at is authoritative for edge cases.
Comlink issue number 657 ("Worker Pool for similar tasks"), see how the Comlink maintainers discuss pool ergonomics and why they intentionally leave pooling out of the core library.
workerpool on npm, a battle tested browser/Node.js pool library. Reading its source illustrates how production pools handle the edge cases this lesson only sketched (worker recycling after N tasks, per worker timeouts, statistics).
on JSR, a more recent pool library exposing setTasksQueueOptions for per worker queue depth control. Useful as a reference for production backpressure configuration.

Practice exercises.
Extend the pool to restart a worker that has processed more than N tasks (worker recycling), to prevent memory leaks from long lived tasks that accumulate closures.
Add a stats method that returns so callers can monitor pool health.
Implement that inserts high priority tasks ahead of normal tasks in the queue, enabling a two tier task class without separate pools.
Measure and graph the throughput of your pool at pool sizes 1, 2, 4, and hardwareConcurrency for a 40 task batch of fib(42). Confirm the scaling curve flattens at or before hardwareConcurrency.

Bridge to L09.

You have now mastered managing parallelism without shared memory, every byte crossing the worker boundary is either copied (structured clone) or transferred (zero copy handoff), and threads communicate only through message passing. This is safe but has one fundamental limit: two workers that need to cooperate on a shared data structure must route every read and write through messages, which adds latency and coordination complexity.

L09, Shared Memory: SharedArrayBuffer, Atomics, and Cross Origin Isolation, removes that constraint entirely. You will see the same bytes from two threads simultaneously, with no copying and no message round trips. That power comes with a proportional cost: you inherit the full problem of data races, memory ordering, and the COOP/COEP HTTP headers that gate SharedArrayBuffer access in modern browsers. L09 is where the message passing safety net disappears and you are writing concurrent code in the classical sense.


Part 13. Shared Memory Atomics And Cross Origin Isolation.

Shared Memory: SharedArrayBuffer, Atomics, and Cross Origin Isolation.
True parallelism, real consequences: threads that share the same bytes instead of copying them, but only if you earn it with the right security headers, and only if you defend every shared access with atomic operations.

Tier: Expert Lesson handle: Stand up a cross origin isolated page (correct COOP/COEP headers, verified via ), share a SharedArrayBuffer with a worker, coordinate access using Atomics including a wait/notify handshake, and write up the concurrency hazard you had to defend against.

Intuition.

Every lesson up to this point has used message passing: one context copies data into a message, sends it across a channel, and the other context gets its own private copy. That model is safe almost by construction, there is no shared state, so there is no shared state to corrupt.

Now picture two people editing the same Google Doc at the same time. There is one document, not two copies. Both cursors move in the same buffer. That is enormously efficient for high frequency coordination, every keystroke the first person types is instantly visible to the second, but it also means both people can try to edit the same word simultaneously, and without some coordination mechanism (the operational transform layer Google Doc runs) the result is garbage.

SharedArrayBuffer is that shared Google Doc for JavaScript threads. You allocate one region of raw bytes and hand a reference to that same region to a worker. Both the main thread and the worker literally read and write the same memory addresses. No copy on send. No copy on receive. The bytes you write in one thread are the bytes the other thread reads, with no intermediary.

That power comes at two prices.

The first is security. Shared memory combined with a high resolution timer is a Spectre class side channel attack vector: a malicious cross origin iframe can use a worker to race condition its way into reading memory across an origin boundary. Browsers responded by disabling SharedArrayBuffer entirely in 2018. They re enabled it, but only for pages that prove they have opted into a strict cross origin isolation regime via specific HTTP headers. If you don't send those headers, SharedArrayBuffer construction throws, full stop.

The second price is correctness. The moment two threads can write to the same address, you have data races. A race condition at the byte level does not give you a wrong JavaScript value, it can give you a torn read, a value that was never written by any thread, composed of bytes from two different in progress writes. The Atomics API is your entire defense: every shared access that matters must go through it.

Think of Atomics as the lock/unlock discipline your colleagues drilled into you for any shared mutable state in a multithreaded system. You cannot skip it and hope for the best.

What's actually happening.

Why SharedArrayBuffer was disabled and what brought it back.

In January 2018, Google Project Zero published the Spectre and Meltdown vulnerabilities. Spectre's key ingredient is a timer plus speculative execution: an attacker measures how long a cache line takes to load, which leaks information about what data the CPU fetched speculatively. SharedArrayBuffer made a near perfect high resolution timer: a worker increments a counter in a tight loop; the main thread reads that counter to measure elapsed time with sub millisecond precision, bypassing 's deliberate jitter.

Browsers pulled SharedArrayBuffer from all origins immediately.

The solution was cross origin isolation: a browser enforced sandbox in which your page's browsing context group is guaranteed to contain only same origin documents you trust. If everything in the group is yours, a malicious iframe cannot be in the same group, so there is no cross origin memory to exfiltrate. Two HTTP response headers create this sandbox:

(COOP)
Tells the browser to put this document in its own top level browsing context group, severing window.opener links to any cross origin opener or popup. Any cross origin window that tries to open yours, or that yours tries to open, lands in a separate group where it cannot reach your window object.

(COEP)
Tells the browser to block any subresource that has not explicitly opted in to being embedded by a cross origin document. A subresource opts in via (CORP) or CORS. Without that opt in, the browser refuses to load the resource, your page cannot become a side channel aggregator for cross origin resources it wasn't supposed to see.

An alternative COEP value, credentialless, relaxes the subresource requirement differently: cross origin no cors requests are allowed but are sent without cookies and ignore the response's cookies. This makes it easier to embed third party images and media that will never add CORP headers, at the cost of losing credentialed access to those resources.

Once both headers are set correctly, self.crossOriginIsolated returns true in both the window and worker global scopes. SharedArrayBuffer construction is re enabled. precision is also restored.

The SharedArrayBuffer object model.

SharedArrayBuffer is a fixed size raw binary buffer, identical in shape to ArrayBuffer except:
It cannot be transferred (you cannot move ownership via in postMessage, it has no owner to transfer).
It can be sent via postMessage without being consumed. Both sender and receiver end up with a reference to the same underlying memory region.
Multiple typed array views (Int32Array, Uint8Array, etc.) can be layered over it simultaneously, from different threads.

The worker receives the same SharedArrayBuffer, not a copy:

The Atomics API.

Plain typed array reads and writes are not atomic. On a modern CPU, a 64 bit write may be decomposed into two 32 bit bus transactions. If another thread reads between them, it sees a half written value, a torn read. Even 32 bit writes, while atomic on x86 for aligned addresses, carry no formal guarantee in the JavaScript memory model unless you use Atomics.

Atomics provides:

Atomics.wait/notify are modeled directly on Linux futexes ("fast user space mutexes"). The idiom: producer writes data, then calls notify; consumer calls wait, wakes up, reads data. This is the coordination primitive that makes shared memory producer/consumer pipelines tractable without spinning.

The data write always precedes the flag write on each side, the flag acts as a publish barrier, so notify never wakes a reader onto a stale payload.

The JavaScript memory model and ordering.

JavaScript's memory model, specified in ECMAScript, is a sequentially consistent for data race free (SC DRF) model. The guarantee: if your program has no data races (every shared access is guarded by Atomics operations), the execution appears sequentially consistent, you can reason about it as if all threads execute in some global interleaving order. The moment you introduce even one unsynchronized access, all bets are off and the spec gives no guarantees about what any thread observes.

The practical upshot: you cannot mix Atomics and plain array access on the same index from multiple threads and expect coherent behavior. Pick one discipline and stick to it. For any index that is genuinely shared between threads and written by at least one, always use Atomics.

The CORP/CORS/embedding fallout.

Cross origin isolation is not free. Setting means every subresource your page loads, fonts, images, scripts, iframes, fetch calls, must include (for no cors resources) or CORS headers (for cors mode resources). Third party CDN resources that predate these headers will silently fail to load.

solves this for no cors image/media loads at the cost of dropping cookies on those requests. It does not help for cross origin iframes that need cookies, or for resources that legitimately require credentials.

The deployment checklist is real work: audit all subresources, negotiate CORP header additions with third parties, or migrate to credentialless + cookie free CDN URLs.

The workflow (copy this).

This procedure stands up a local cross origin isolated server, verifies the isolation flag, creates a SharedArrayBuffer, shares it with a worker, and demonstrates both atomic access and a wait/notify handshake.

Prerequisites.

Node.js (any recent LTS version). No other dependencies.

Step 1, Scaffold the project.

Step 2, Write the server with COOP/COEP headers.

Step 3, Write the HTML page.

Step 4, Write the main thread script.

Step 5, Write the worker script.

Add the log relay in main.js:

Step 6, Run and verify.

Open DevTools becomes Console. You should see:
(the status paragraph will confirm).
Worker logs its ready signal.
Click "Run handshake", main thread writes the payload, notifies the worker; worker wakes, computes, notifies back; main thread reads the result.

Check the Network tab becomes select index.html becomes Headers. Confirm:

If either header is absent, self.crossOriginIsolated is false and the script throws before reaching the worker.

Produce the artifact.

After running the handshake successfully, produce a written analysis covering these four questions. Paste it as a comment at the top of main.js.

Fill in every section with your actual observations from the running demo.

Pitfalls.

Pitfall 1: headers set on HTML but not on scripts or workers.

Symptom: even though your HTML response has the right headers.

Cause: COOP/COEP must be present on the document response, not on subresources. But if you are serving from a CDN or a framework that handles static files differently, the HTML response might not carry the headers you set on the API layer. Conversely, some configurations set headers only on files and not on the page itself when accessed via.

Fix: Verify with DevTools Network tab that the actual response for the document (index.html or the URL you navigate to) carries both headers. A middleware that sets headers only for responses is often the right scope.

Pitfall 2: SharedArrayBuffer transferred instead of shared.

Symptom: After, writes in the worker are not visible on the main thread, and on the main thread.

Cause: You accidentally put sab in the transfer list. ArrayBuffer supports transfer (ownership moves); SharedArrayBuffer does not, it has no single owner to transfer. Most browsers will throw a DataCloneError if you try, but old code samples mix up the two.

Fix: Never include a SharedArrayBuffer in the transfer list. Pass it in the message body only, no second argument.

Pitfall 3: plain array writes mixed with Atomics reads.

Symptom: A flag value occasionally appears as 0 when you expected it to be 1, even though you can prove the write happened first in wall clock time.

Cause: is a plain store with no memory ordering guarantee. The CPU or the JavaScript engine is permitted to reorder or delay it relative to other operations. The reading thread may observe an old cached value.

Fix: Exclusively use Atomics.store for any index that is read across threads, and Atomics.load for any index that is written across threads. Do not mix Atomics and plain indexed access on the same slot from different threads.

Pitfall 4: notify before wait (lost wakeup).

Symptom: The worker calls Atomics.notify but the main thread is still stuck in waitAsync, never resolving.

Cause: The producer notified before the consumer reached wait. The notification is not queued, if no thread is currently blocked on that index, notify is a no op. The consumer then parks and waits forever.

Fix: Design the protocol so the consumer reaches wait before the producer sends notify. The canonical approach: consumer enters wait with a specific expected value (e.g., wait while the flag is 0); producer writes then calls notify. Even if the producer writes first, wait sees, returns immediately, and proceeds, no lost wakeup.

Pitfall 5: Atomics.wait on the main thread.

Symptom: thrown in the browser console.

Cause: Atomics.wait is a blocking call. The browser prohibits blocking the main thread entirely, because doing so would freeze rendering, input handling, and every other event loop callback.

Fix: On the main thread, always use Atomics.waitAsync, which returns a Promise that resolves when the condition is met. Inside a worker, either wait or waitAsync is fine; wait is simpler for sequential worker logic.

Pitfall 6: COEP breaks third party embeds.

Symptom: After setting, images from a CDN, a Google Fonts stylesheet, or a third party analytics script fail to load with a console error like.

Cause: Those resources do not send headers. Under, they are blocked.

Fix options:
Ask the CDN to add (works if they do it).
Switch to, no cors loads are allowed without CORP, at the cost of stripped cookies.
Self host the resource so it is same origin and CORP is not required.
Proxy the resource through your own origin with CORP headers appended.

Pitfall 7: Torn reads on 64 bit values.

Symptom: A BigInt64Array or Float64Array slot occasionally returns a nonsensical value that was never written.

Cause: Some platforms do not guarantee 64 bit bus atomicity for plain reads/writes. Two separate 32 bit operations can be interrupted by a write from another thread.

Fix: For 64 bit slots shared across threads, always use Atomics.load / Atomics.store. These methods are defined to operate atomically for Int32Array and BigInt64Array. For Float64Array, convert through BigInt64Array using a shared memory view, or store 32 bit floats instead.

Terms used.
SharedArrayBuffer, A fixed size raw byte buffer whose backing memory region can be referenced simultaneously by multiple JavaScript contexts (main thread, workers). Unlike ArrayBuffer, it cannot be transferred; it is shared by reference.
Cross origin isolation, A browser enforced security state in which a document's browsing context group contains only same origin documents. Gated by + (or credentialless). Required for SharedArrayBuffer and high resolution.
(COOP), HTTP response header that controls whether a document shares a browsing context group with cross origin openers or popups. enforces strict isolation.
(COEP), HTTP response header controlling which cross origin subresources may be embedded. blocks any subresource without explicit CORP or CORS opt in. credentialless allows no cors loads but strips cookies.
(CORP), HTTP response header on a resource that permits cross origin embedding. allows any origin to embed it; required for subresources under.
self.crossOriginIsolated, Boolean property available in both Window and WorkerGlobalScope. Returns true when the current context is cross origin isolated. The canonical runtime check before constructing a SharedArrayBuffer.
Atomics, A built in JavaScript namespace providing atomic read modify write operations over SharedArrayBuffer backed typed arrays. Guarantees memory ordering and prevents torn reads/writes on shared indices.
Atomics.load / Atomics.store, Atomic read and write with acquire/release semantics, respectively. Ensures the CPU's memory ordering matches the program order you intend.
Atomics.compareExchange (CAS), Compare and swap: atomically reads a slot, compares to an expected value, and writes a replacement only if the comparison succeeds. The primitive for building lock free data structures.
Atomics.wait, Blocking park: suspends the calling thread until the watched slot changes or a timeout elapses. Modeled on Linux futex. Forbidden on the browser main thread.
Atomics.notify, Wakes one or more threads blocked in Atomics.wait / Atomics.waitAsync on a given slot. Returns the count of threads woken. A no op if no thread is currently parked.
Atomics.waitAsync, Non blocking, Promise returning variant of Atomics.wait. Safe to call on the main thread. Became broadly available across all major browsers in late 2025.
Data race, A situation where two threads access the same memory address, at least one is a write, and the accesses are not synchronized by Atomics operations. Behavior is undefined in the JavaScript memory model.
Torn read, A value assembled from bytes written by two different in progress writes from separate threads, representing a state that was never actually stored as a unit by any thread.
Futex (fast user space mutex), The Linux kernel primitive that Atomics.wait/notify are modeled on. Enables efficient blocking without entering the kernel unless contention is actually present.
SC DRF (sequentially consistent for data race free), The formal guarantee of the ECMAScript memory model: programs with no data races execute as if sequentially consistent. Programs with data races lose all ordering guarantees.
Spectre, A class of CPU speculation side channel vulnerabilities that can be exploited using a high resolution timer and shared memory. The original motivation for disabling SharedArrayBuffer in 2018 and requiring cross origin isolation for its re enablement.

Going deeper.

What to practice next:
Implement a mutex using Atomics.compareExchange. A minimal spinlock: a single Int32Array slot initialized to 0. lock loops on until it returns 0 (meaning it just flipped from 0 to 1); unlock stores 0. Observe the CPU behavior under high contention. Then replace the spinlock with a wait/notify based blocking mutex and compare performance.
Build a ring buffer channel between main thread and worker. A fixed size SharedArrayBuffer with a head pointer and a tail pointer. Main thread appends, worker consumes. Use Atomics for every pointer update. This is the architecture used by audio worklets and WASM based codec pipelines.
Measure the break even point vs. postMessage. Write a microbenchmark that sends 1,000 32 bit integers per frame both ways, via postMessage (structured clone) and via SharedArrayBuffer + Atomics. At small counts, structured clone is often faster due to its simplicity. Shared memory wins only when the coordination overhead is dwarfed by the data volume or update frequency.
Enable WASM threads. The WebAssembly threads proposal (shared memories, instructions) depends entirely on the same cross origin isolation infrastructure. If you have a C++ or Rust WASM module that was compiled with /, it requires SharedArrayBuffer, and therefore cross origin isolation, to function. This is the dominant real world use case justifying the complexity.
Audit your COEP impact. Take an existing page and add the two headers. Watch how many subresources break. Document which fix strategy you applied for each.

One line bridge to Lesson 10:

You have now mastered every threading primitive in isolation, dedicated workers, transferables, RPC, pools, and shared memory. The final rung asks you to compose them: choosing between dedicated workers, shared workers, service workers, and worklets for each role in an application, pushing rendering itself off thread with OffscreenCanvas, and designing the whole system so each boundary is justified on cost grounds and degrades gracefully when a feature is unavailable.


Part 14. Architecting The Multi Context App.

Architecting the Multi Context App.
The capstone: Place every workload in the right execution context, defend every boundary against the cost model, and own the debugging and degradation story end to end.

Tier: Master Lesson handle: Produce an architecture decision record (ADR) for a non trivial app that places each workload in the correct context, justifies every boundary against the serialization/coordination cost model, and includes a debugging and degradation plan, defensible to a skeptical staff engineer.

Intuition.

Think of a busy professional kitchen. There is one pass, the single counter where plated dishes leave the kitchen for the dining room. Nothing enters the dining room except through the pass. The head chef stands at the pass. If the head chef also peeled every potato, broke down every fish, and washed every pan, the pass would back up and diners would wait.

The kitchen's solution is specialization with clear handoff boundaries: prep cooks own the prep station, the grill cook owns the grill, the pastry section operates on its own schedule. Communication between stations is tight and intentional, a ticket, a plate, a verbal call. Nobody shouts raw ingredients across the kitchen; every handoff is a finished unit.

Your browser app is this kitchen. The main thread is the head chef at the pass: it alone can touch the DOM and respond to user input, and every millisecond it spends on anything else is a millisecond the diner waits. All the other execution contexts, dedicated workers, shared workers, service workers, worklets, OffscreenCanvas render loops, are the stations. They exist for one reason: to keep the pass clear.

The question this lesson answers is not "should I use workers?" You already know the answer is sometimes. The question is: given a specific workload in a specific app, which context is correct, what does the handoff cost, and how do I defend that choice when the system breaks?

What's Actually Happening.

The Full Taxonomy.

Before you can architect anything, you need the precise semantics of every available context. They are not interchangeable.

Dedicated Worker.

Created with. One to one with the browsing context that spawned it. Lives and dies with that context. Has its own event loop and its own global (DedicatedWorkerGlobalScope). Communicates via postMessage/onmessage. No DOM access.

This is your general purpose compute offload tool. When you have a calculation that is clearly CPU bound and self contained, this is the first thing you reach for. The entire lesson arc from L2 through L8 has been building toward using this correctly.

Shared Worker.

Created with. Any page on the same origin (same scheme, host, and port) that constructs a SharedWorker with the same URL gets a handle to the same worker instance. Communication happens through MessagePort objects exposed via the onconnect event inside the worker.

The key distinction: a shared worker owns state that outlives any individual tab. If you close the last connected tab, the shared worker is eventually terminated. If a second tab opens and connects, it joins the existing worker. This makes it the right tool for cross tab coordination, a shared cache, a live collaboration cursor store, a background sync engine, not for raw compute offload.

Note is required when using onmessage as a property (vs. addEventListener). Forgetting this is a classic silent failure.

Service Worker.

Created via. This is not a compute offload tool. A service worker is a network proxy that sits between your app and the network. It intercepts fetch events, can serve responses from a cache, enables offline support, and receives push notifications. It operates independently of any open tab, it can be woken up by the browser to handle a push even when no tab is open.

Service workers have a complex lifecycle: installing, waiting, activating, and idle states with automatic termination when idle. They cannot be relied upon to hold in memory state across activations. Every time a service worker handler fires, you must assume it is a fresh start (or recover state from IndexedDB/Cache API).

The critical mistake to avoid: treating a service worker as a background compute thread. It is not. Its execution budget is limited, it can be terminated at any time, and its global scope is thrown away when idle. Use it for network strategy and push, nothing else.

Worklets.

Worklets are tiny, specialized, tightly sandboxed execution contexts that hook into specific rendering pipeline stages. They are not general purpose. You cannot postMessage arbitrarily to them. The browser controls their lifecycle completely.

The current worklets:
Paint Worklet: Runs your custom paint function during the paint phase of the rendering pipeline. Your code receives a PaintRenderingContext2D and must draw synchronously. You cannot read the DOM. Browser support: widely available in Chromium based browsers as of 2023; Firefox and Safari support is limited as of this writing, check current compatibility tables before shipping.
Audio Worklet: Runs audio processing on the audio rendering thread (a real time thread). Your process method receives and returns Float32Array buffers. Missing a deadline causes an audio glitch. This thread has stricter rules than any other context: no allocation in the hot path, no blocking calls, no large data copies.
Animation Worklet (, part of the Houdini suite): Runs animation logic off the main thread in sync with the compositor. Intended for scroll linked animations that should not stutter even when the main thread is busy. Still experimental in many browsers as of this writing.
Layout Worklet: Lets you define custom CSS layout algorithms. Still experimental in most browsers.

The practical upshot: Paint Worklet and Audio Worklet are production viable today in Chromium based environments. Animation and Layout Worklets are for progressive enhancement only. All worklets share one critical property: you adapt to their constraints, not the other way around.

OffscreenCanvas.

OffscreenCanvas is not a worker type, it is a transferable object that can be used inside any worker context. It gives a worker a canvas rendering surface that is completely decoupled from the main thread DOM.

There are two paths to an OffscreenCanvas:
Direct construction in a worker. Useful for image processing or generating image bitmaps, but the result is not displayed on screen until you transfer it back.
Transferring control from an on screen canvas: Call on a main thread element. This returns an OffscreenCanvas that, when transferred to a worker, gives that worker exclusive rendering control. The on screen canvas now mirrors whatever the worker draws to it. Once you transfer control, the main thread can no longer touch that canvas directly.

Browser support nuance: OffscreenCanvas with WebGL and WebGL2 contexts has been "Baseline Widely Available" since March 2023. The 2D context  has broad support in Chrome and Firefox but check current tables for Safari and other browsers before shipping.

The Coordination Cost Model, Revisited.

Every context boundary has a cost. By this point in the curriculum you have internalized the serialization toll (L4), the zero copy path via transferables (L5), and the shared memory model (L9). At the architectural level, these costs compose:

The architectural principle this implies: minimize message frequency, maximize work per message. A worker that receives one message, computes for 200ms, and sends one response is a win. A worker that exchanges a message every animation frame to perform 1ms of computation is overhead, not savings.

Cross Origin Isolation.

SharedArrayBuffer and high precision timing require the page to be cross origin isolated. This means the server must send:

(or credentialless as an alternative COEP value). When these headers are present, self.crossOriginIsolated is true. Without them, constructing a SharedArrayBuffer throws. This is not a configuration detail, it is a hard deployment gate. If your architecture depends on shared memory, you must own the deployment environment or negotiate headers with the infrastructure team before any code is written.

The Workflow (copy this).

This is the process for making a defensible threading architecture decision. Run it for every non trivial app you build.

1. Enumerate workloads.
Write a flat list of every computation, render operation, or I/O action the app performs. Be specific: "parse 50KB JSON response," "run per frame particle simulation," "play generative audio," "cache API responses for offline use," "synchronize cursor positions across tabs."

2. Classify each workload on two axes: compute duration vs. serialization cost.
For each item: how long does the computation take on the main thread (profile it, do not guess), and how large is the data that needs to cross a context boundary to do it or to return a result?
Short compute + small data becomes keep on main thread (scheduling APIs like scheduler.postTask if needed)
Long compute + small data becomes dedicated worker (clear win)
Long compute + large binary data becomes dedicated worker + transferables
Long compute + large shared binary, high coordination becomes SharedArrayBuffer + Atomics (requires cross origin isolation)
Cross tab shared state becomes shared worker
Network strategy, offline, push becomes service worker
Per frame render becomes OffscreenCanvas in a dedicated worker
Per frame CSS paint becomes Paint Worklet
Audio processing becomes Audio Worklet

3. Draw context boundaries explicitly.
Sketch the contexts as boxes (main thread, worker A, worker B, service worker, audio worklet) and the messages as labeled arrows. Label each arrow with: payload shape, payload size, frequency (per frame? per user action? once at startup?).

4. Apply the cost model to each arrow.
For high frequency arrows, calculate whether the serialization cost is less than the compute savings. If it is not, the boundary should be eliminated or the work should be batched.

5. Identify cross origin isolation requirements.
If any workload needs SharedArrayBuffer, flag this as a deployment prerequisite. Verify the deployment environment can send the required headers. If it cannot (e.g., a third party CDN with no header control), the shared memory design is blocked and you must fall back to transferables.

6. Design the degradation path.
For each context, ask: what does the app do if this context is unavailable? Feature detect; fall back to main thread equivalents; do not crash.

7. Write the ADR.
Document: the workload, the chosen context, the rejected alternatives, the cost justification, and the degradation plan. This is the artifact that makes your architecture defensible.

Produce the Artifact.

Below is a filled ADR template for a realistic app: a real time collaborative map annotation tool that lets multiple browser tabs on the same machine annotate a shared map, renders thousands of marker overlays, plays subtle audio cues on user actions, and works offline.

Architecture Decision Record: Threading Model, Map Annotation Tool.

Date: 2026 06 13
Status: Proposed
Author: your name

Context.

The app renders a zoomable map canvas with up to 10,000 annotation markers, supports real time cursor sharing across tabs open to the same session, plays short audio cues (ping) on new annotations, caches tile assets for offline use, and applies a custom "heat signature" CSS gradient to selected markers.

A frame budget analysis shows:
Marker layout and clustering: 40ms on mid range hardware for 10,000 markers
Serialized marker dataset (positions + metadata): 800KB JSON, 200KB as a typed Float32Array (positions only)
Audio: short beep, generative, no file I/O
Cursor positions: 2 floats per client, 10 clients max, 10 updates/second per client

Decision: Context Assignments.

1. Marker clustering and layout becomes Dedicated Worker (pool of 2)

Rationale: 40ms on the main thread is an unacceptable jank event. The input is a Float32Array of positions ( 200KB). We transfer it to the worker (zero copy, O(1)), the worker runs the clustering algorithm, returns a smaller Float32Array of cluster centroids ( 10KB), which we structured clone back. Net: 40ms of compute moves off thread; the serialization round trip is O(output size), which is cheap. A pool of 2 workers allows overlap when the user pans the map rapidly.

Rejected alternatives:
SharedArrayBuffer for positions: Cross origin isolation required; our CDN hosted deployment cannot set COOP/COEP headers. The transferable path is sufficient because clustering is a one shot transformation, not a high frequency read modify write loop.
Main thread with scheduler.postTask: 40ms is too long to chunk usefully in a single frame budget.

Degradation: If Worker is unavailable (unusual but theoretically possible in locked down environments), fall back to synchronous clustering gated behind a requestIdleCallback chunk loop. The UI will exhibit minor jank but remain functional.

2. Render loop becomes OffscreenCanvas in a Dedicated Worker

Rationale: The map canvas is a element. At 10,000 markers, rendering on the main thread costs 8ms per frame. We call and pass the result to a render worker. The worker owns the render loop using requestAnimationFrame. Main thread frame budget drops by 8ms; user input and DOM updates are no longer blocked by marker rendering.

Transfer protocol: Cluster centroids from the clustering worker are passed directly to the render worker via a MessageChannel port established at startup, bypassing the main thread entirely (L5 pattern). The main thread sends only viewport transform updates (a 6 float matrix, 48 bytes) on scroll/zoom events.

Rejected alternatives:
WebGL in OffscreenCanvas: Would give better rendering performance but adds shader compilation complexity. The 2D context is sufficient for the current marker count; WebGL is noted as a future upgrade path.

Compatibility note: OffscreenCanvas 2D context is available in Chrome and Firefox. For Safari users (check current support tables before shipping), we detect and fall back to a main thread canvas render loop.

3. Cross tab cursor sharing becomes Shared Worker

Rationale: Cursor positions must be visible across all tabs open to the same session. A dedicated worker per tab cannot see other tabs. A shared worker maintains a single registry of connected ports; when tab A sends its cursor position, the shared worker fans the message out to all other connected tabs.

Message shape, 3 numbers, 40 bytes. Frequency: up to 100 msgs/sec across all tabs. Structured clone cost is negligible at this size.

Rejected alternatives:
BroadcastChannel: Simpler API, but does not allow centralized state (e.g., authoritative list of connected clients). Shared worker is slightly more complex but gives us a single authoritative connection registry.
Service worker: Wrong tool; service workers are for network proxy, not in memory shared state. State would be lost on every activation cycle.

Degradation: If SharedWorker is unavailable (notably, SharedWorker is not available in all worker contexts and has historically had Safari limitations, verify current support), fall back to BroadcastChannel, which loses the authoritative registry but preserves cursor visibility.

4. Tile caching and offline becomes Service Worker

Rationale: Map tiles are large, cacheable, and fetched over the network. A service worker intercepts fetch events for the tile CDN, serves cached tiles when offline, and pre caches tiles for the current viewport on first load. This is the exact purpose service workers were designed for.

Important constraint: The service worker does NOT hold in memory tile data between activations. All persistent state lives in the Cache API. The service worker's fetch handler is a pure cache first or network first strategy function.

Rejected alternatives:
Dedicated worker with custom fetch + IndexedDB: More complex, no access to the fetch interception lifecycle, does not enable offline PWA installation.

5. Audio cues becomes Audio Worklet

Rationale: The "new annotation" ping is a 200ms generative beep (sine wave). Synthesizing it in the audio worklet avoids the main thread and avoids loading an audio file. The AudioWorkletProcessor generates the tone sample by sample on the audio render thread, which is real time and cannot be interrupted.

Real time constraint: The worklet process method allocates nothing. Frequency and envelope parameters are passed via AudioParam (which is thread safe and sample accurate) rather than postMessage.

Degradation: If AudioWorklet is unavailable, fall back to a pre generated AudioBuffer played via AudioBufferSourceNode. If AudioContext is unavailable, the ping is silently suppressed.

6. Heat signature marker style becomes Paint Worklet

Rationale: Selected markers display a radial heat gradient that updates smoothly with selection state. Implementing this as a CSS custom paint worklet means the browser can repaint markers during paint phase without any JavaScript on the main thread per repaint. The worklet reads a single CSS custom property (0, 1 float) and produces the gradient.

Browser support caveat: Paint Worklet is available in Chromium based browsers. For Firefox and Safari, the CSS.paintWorklet property may not exist. Feature detect and fall back to a static CSS gradient via a CSS class swap.

Cost Summary Table.

Debugging and Degradation Plan.

(See full section below.)

Pitfalls.
Using a Service Worker for Compute.

Mistake: Spinning up a service worker to run a background calculation, reasoning that it "runs in the background."

Reality: A service worker's execution budget is strictly bounded. The browser can terminate it after a short idle period (the exact duration varies by browser and context, but you cannot assume it stays alive). Any computation that is not tied to a fetch, push, or sync event will be interrupted. In memory state is lost. Use a dedicated worker for compute.
Forgetting in a Shared Worker.

Mistake: Setting port.onmessage but never calling. Messages queue silently and never arrive.

Fix: Always call after assigning the onmessage handler when using the property form, or use which calls start implicitly.
Calling postMessage to a Worklet.

Mistake: Treating a paint worklet or audio worklet like a dedicated worker and trying to send messages to it directly.

Reality: Paint worklets do not have a message channel at all. Audio worklets have a message port on AudioWorkletNode.port, but this is for non real time configuration, do not send data on every process call. Use AudioParam for sample accurate, real time parameter changes.
Touching the Main Thread Canvas After.

Mistake: Transferring canvas control to a worker and then trying to call or resize the canvas from the main thread.

Reality: After transfer, the main thread loses all rendering access to that canvas. Any attempt to get a 2D context or call drawing methods will throw. Width and height changes on the element may or may not propagate, depending on the browser. All rendering must go through the worker. If you need to resize, send a message to the worker.
Ignoring the Cross Origin Isolation Deployment Gate for SharedArrayBuffer.

Mistake: Designing an architecture around SharedArrayBuffer and discovering during deployment that the CDN/reverse proxy cannot set and.

Fix: Verify the deployment environment can send those headers before writing any SAB dependent code. If not, redesign around transferables or a different coordination strategy. See L9 for the full picture.
Structuring Messages at Per Frame Frequency with Large Payloads.

Mistake: Sending a new serialized snapshot of the entire scene graph to the render worker every animation frame.

Fix: Send the delta, not the snapshot. Or, better, use a SharedArrayBuffer for the high frequency mutable state (requires cross origin isolation) and postMessage only for structural changes. Alternatively, rearchitect so the render worker owns the scene state and the main thread sends only user input events.
Not Testing Degradation Paths.

Mistake: Implementing feature detection but never actually running the fallback path.

Fix: During development, artificially disable each context to exercise the fallback. For workers. For OffscreenCanvas. These destructive hacks are for dev/test only, never ship them.
Assuming Shared Workers Work in All Contexts.

Mistake: Shipping shared worker code without checking browser support. SharedWorker is not available in some mobile browsers and has had historical gaps in Safari. Verify current compatibility data before relying on it.

Debugging Across Contexts.

Multi context apps are harder to debug than single threaded ones because the standard DevTools console and breakpoint experience is scoped to a single execution context. Here is the systematic approach.

Per Worker DevTools Targets.

In Chrome DevTools, open the Sources panel and look for dedicated and shared worker scripts under the Workers section of the file tree. Each worker gets its own isolated debugger target: you can set breakpoints, inspect scope, and step through code in a worker exactly as you would on the main thread. Service workers are listed under Application Service Workers.

For audio worklets, look in the Sources panel for the worklet URL, Chrome DevTools attaches to audio worklets as a separate target.

Source Maps in Workers.

Bundlers (Vite, webpack, esbuild) can emit source maps for worker bundles just as they do for main bundles. Ensure your bundler configuration produces source maps for worker entry points. Without source maps, you are debugging minified code in a worker with no context. A well structured worker entry in Vite:

Structured Logging Across the Message Border.

console.log works in workers, and the output appears in the DevTools console tagged with the worker's URL. However, correlating a log line in a worker with the message that triggered it requires discipline. Adopt a convention: every message object carries a traceId, a string generated on the main thread at the call site and echoed back in the response. This lets you grep the console by trace ID and reconstruct the full causal chain across context boundaries.

Profiling the Message Border.

In the Chrome Performance panel, postMessage calls appear as tasks in the timeline. You can see:
The postMessage task on the sender side (includes serialization time)
The onmessage task on the receiver side (includes deserialization time + handler execution)
The gap between them (scheduling delay)

Record a performance profile, expand the Workers thread row, and look at these tasks. If you see large gaps between message dispatch and handler execution, you are dealing with either a flooded message queue or a busy worker event loop. If you see large serialization tasks, your payload is too big to clone efficiently, switch to transferables or SharedArrayBuffer.

Debugging Service Workers.

Service worker bugs tend to manifest as mysterious network failures or stale cache responses. Use the Application Service Workers panel in DevTools to: inspect registration status, force update, bypass the service worker for the current session (useful to confirm whether a bug is in the SW or the server), and inspect the Cache Storage contents. The Network panel marks requests handled by a service worker with a gear icon.

Debugging Audio Worklets.

Audio worklet bugs are the hardest to debug because the worklet runs on a real time thread that does not play well with breakpoints (pausing it would cause audio dropouts). Instead:
Use the non real time message port (AudioWorkletNode.port.postMessage becomes processor.port.onmessage) to receive diagnostic samples or counters from the worklet.
Do not use console.log inside process in production, it allocates and can cause dropouts.
Test the DSP math in isolation as a pure function before putting it in the worklet.

Graceful Degradation.

Every context in your architecture should have a degradation path. The pattern is always the same:
Feature detect at the call site, not at module load time.
Define a fallback behavior that is less good but not broken.
Test the fallback explicitly during development.
Do not degrade silently in ways that confuse users (a blank canvas is worse than a slightly janky one).

Here is a decision tree for common degradation scenarios:

Terms Used.
Dedicated Worker: A worker thread bound to a single page context, used for general CPU offload.
Shared Worker: A worker shared across all same origin pages; persists state across tabs.
Service Worker: A network proxy worker that intercepts fetch events; not a compute thread.
Worklet: A minimal, browser controlled execution context that hooks into a specific rendering pipeline stage (paint, audio, animation, layout).
Paint Worklet: A worklet that runs your drawing code during the CSS paint phase. Registered via.
Audio Worklet: A worklet that runs sample level audio processing on the audio render thread. Registered via.
OffscreenCanvas: A canvas surface that can be used outside the main thread. Transferred to a worker via.
transferControlToOffscreen: Transfers exclusive rendering control of a element to an OffscreenCanvas. After this call, the main thread cannot render to that canvas.
Cross origin isolation: A browser security state, enabled by + headers, required to use SharedArrayBuffer and high precision timers.
MessageChannel / MessagePort: A paired channel for direct context to context communication that does not route through the main thread.
Architecture Decision Record (ADR): A structured document that captures a significant architectural decision, the context in which it was made, the alternatives considered, and the rationale for the chosen approach.
Structured clone: The algorithm used to copy data across context boundaries via postMessage. Produces a deep copy; some types (functions, DOM nodes) cannot be cloned.
Transferable: An object (e.g., ArrayBuffer, OffscreenCanvas, MessagePort) that can be moved across context boundaries in O(1) time by transferring ownership rather than copying.
Backpressure: The condition where a producer generates work faster than a consumer can process it; manifests in worker pools as an unbounded queue.
Trace ID: A correlation identifier attached to a message to trace its causal chain across multiple context boundaries in logs.

Going Deeper.

This lesson is the capstone of the curriculum, so "going deeper" means applying the framework rather than adding new concepts. Three directions:

Real codebases to study. The Figma engineering blog has documented their use of dedicated workers and WebAssembly for the rendering pipeline, the serialization and ownership decisions they describe map directly onto the cost model you have built. The Google Maps JavaScript API team has written about offloading spatial calculations. Squoosh (the image compression demo from Google) is open source and uses OffscreenCanvas and worker pools in a way you can read directly.

The Houdini specification. If paint and layout worklets interest you, the CSS Houdini Working Group specifications are surprisingly readable. Understanding the full spec for CSS.paintWorklet reveals constraints (synchronous only, no async) that are non obvious from tutorials.

The Web Audio API specification. Audio worklet constraints, no allocation, no blocking, fixed size buffer processing, are explained in the W3C Web Audio specification. Reading it alongside the WHATWG worker specification clarifies exactly why real time threads are different from ordinary workers.

Practice exercise. Take an existing non trivial front end project you own. Write the ADR from the "Produce the Artifact" section for it. The exercise is most valuable when the answer is "almost nothing belongs in a worker", that conclusion, arrived at by working through the cost model rather than assumed, is exactly the staff level judgment this curriculum was designed to build.

This lesson completes the Web Workers, Off Main Thread Compute curriculum. The arc ran from the single threaded motivation (L1) through the mechanics of workers (L2, L3), the cost of crossing context boundaries (L4, L5), the judgment of when not to use workers (L6), ergonomic abstractions (L7), production grade pooling (L8), shared memory (L9), and finally to composing the full taxonomy into a defensible architecture (L10). The thread running through every rung: measure cost, respect boundaries, and keep the pass clear.


Part 15. Debug.

Web Workers: Debugging at Staff Level.
Debugging across a thread boundary is debugging with one eye closed, the bug is usually in the seam between contexts, not inside either one, and the seam is exactly what your default tooling can't see.

Most worker bugs are not compute bugs. The compute usually works, you tested it as a plain function before you moved it. The bugs live in the boundary: the copy that should have been a transfer, the message that arrived out of order, the buffer that got neutered under you, the handler that was never registered because the worker died on load. This playbook is about diagnosing that seam, in order, under time pressure, without thrashing. It assumes you know the model in./concepts.md and can drive the instruments in./tools.md.

How this layer fails, a taxonomy.

The characteristic failure modes of worker code, from most common to most exotic:
The dead on arrival worker. The worker script 404s, fails CSP, or throws during top level module evaluation before it registers onmessage. From the main thread this is indistinguishable from a worker that received your message and is "thinking", you post, and nothing ever comes back. The single most common worker bug wears the costume of a hang.
The silent clone. You meant to transfer a buffer but forgot the transfer list, so postMessage deep copies megabytes on the main thread, synchronously, before it returns. The app still works; it's just mysteriously janky in exactly the place you "moved off the main thread." The offload is a lie and the profiler is the only witness.
The neutered buffer. You transferred a buffer and then kept using it on the sender side. Its byteLength is now 0 and reads throw or return garbage. Classic when the same buffer is transferred to a worker and referenced by main thread rendering code that ran a tick later.
The uncloneable payload. You put a class instance, a function, a DOM node, or a Proxy into a message. Either it throws DataCloneError synchronously on send, or, nastier, the data copies but the methods vanish, so the receiver gets a shape correct object whose behavior is silently gone.
The lost error. A throw inside the worker with no onerror handler and no in worker try/catch simply disappears. The main thread waits forever for a reply that will never come, with zero signal.
The out of order / mismatched response. With many messages in flight and no correlation IDs, response B gets matched to request A. The result is plausible but wrong output, the worst kind, because nothing crashes.
The data race (shared memory only). Two threads touch the same SharedArrayBuffer location without Atomics, producing torn reads or lost writes. Non deterministic, timing dependent, and gone the moment you attach a debugger.
The isolation regression. SharedArrayBuffer was available in dev and is undefined in prod because a header got stripped in deployment. Not a code bug at all, an infrastructure bug wearing a code bug's clothes.
The pool pathologies. Head of line blocking (one giant task starves a worker's queue), leaked workers (spawned, never terminated), and starvation (a dispatch bug leaves tasks queued while workers sit idle).

The triage sequence, the first fifteen minutes.

Order matters because it is cheapest and most likely first, and because each step's answer changes which step you do next. Do not skip ahead; the expensive steps assume the cheap ones already came back clean.

First: is the worker alive? Open the Sources panel and look for the worker target. Does it exist? Did it throw on load? Is onmessage registered? This is first because a dead/errored worker is the most common failure and the cheapest to check, and because every downstream theory ("my message is malformed," "my protocol is wrong") is a waste of time if the worker never ran. Ten seconds here saves an hour there. Evaluate self in the worker's console context, if you can't, stop; you have a load problem, not a messaging problem.

Second: is the work on the right thread? Record the interaction in the Performance panel and answer one binary question, during the jank, is the main thread busy or idle? If the main thread is busy, your offload isn't happening (or the serialization cost is landing on main before postMessage returns). If the main thread is idle and it still feels broken, the problem is after the reply, delivery, rendering, or a second synchronous step. This is second because it cheaply partitions the entire remaining search space into "the offload is broken" vs. "the offload works and the problem is elsewhere."

Third: where in the round trip is the time? Only now, having confirmed the worker lives and the threads are or aren't overlapping correctly, do you decompose the latency with User Timing marks: serialize becomes queue wait becomes compute becomes serialize back becomes deliver. This is third because it's the most work to set up and it only makes sense once you know the worker is actually participating. The phase that dominates dictates the fix, deterministically: compute becomes parallelize; serialization becomes transfer or share; queue wait becomes resize/unblock the pool.

The discipline is: liveness, then thread attribution, then phase attribution. Each answer is a fork that makes the next question smaller.

Localizing the fault, cutting the search space in half.

The worker boundary gives you natural bisection lines the way a network gives you the client/server split. Use them.
Bisect at the boundary itself. The first cut is always "does the bug survive without the worker?" Run the exact worker function inline on the main thread. If the bug persists, it's a compute bug and the worker is a red herring, debug it with ordinary tools, no thread confusion. If the bug vanishes, it lives in the seam: serialization, ordering, transfer, or lifecycle. This one test eliminates half of all possible causes in thirty seconds and, crucially, tells you which kind of tool to reach for next.
Bisect the payload to isolate a clone failure. When a message won't send or arrives malformed, binary search the object: send half its fields, then a quarter, until the offending property reveals itself. Uncloneable values (a function, a class instance, an accidental DOM reference on an object) hide in large payloads and are invisible by inspection. Halving the payload finds them faster than reading the code.
Bisect the message stream to find an ordering bug. If output is plausible but wrong under load, drop concurrency to exactly one in flight message at a time. If the bug disappears at concurrency 1, it's a correlation/ordering bug (you're matching responses to the wrong requests), not a compute bug. Then reintroduce concurrency until it returns, the threshold tells you about your queue depth and correlation logic.
Bisect the pool down to one worker. Pool misbehaving? Shrink it to a single worker. If the bug persists at size 1, it's in the task logic. If it only appears at size 1, it's in the dispatch/scheduling, a race in your idle tracking, head of line blocking, or shared state between what should be independent tasks. This cleanly separates "the work is wrong" from "the orchestration is wrong."
Bisect isolation by header, not by code. For SharedArrayBuffer undefined bugs, don't touch your JS. Compare the document's actual response headers (Network panel) between the working and broken environments. The diff is almost always a single stripped header (COOP or COEP) or a subresource missing CORP. You're bisecting deployments, not code paths.

The hard bugs.

The phantom hang (dead worker masquerading as slow work). You post and nothing returns. The nightmare is that it looks identical to legitimate long compute, so people "wait a bit longer" and add timeouts instead of looking. A staff engineer refuses to treat silence as slowness: the first move is Sources becomes is the target alive and did it error on load, not adding a timeout. Corner it by giving the worker a heartbeat: on load, before any real work, have it post a ready message. If you never get ready, the worker died during initialization and no amount of message debugging will help. The heartbeat converts an ambiguous silence into an unambiguous "it never started."

The silent serialization tax (the offload that isn't). The app works but janks exactly where you offloaded, because you're cloning a large payload instead of transferring it, the copy lands synchronously on the main thread before postMessage returns, so the profiler shows main thread time labeled as postMessage even though you "moved the work away." Corner it by bracketing the send with User Timing marks and watching the gap: a postMessage that scales with payload size is a clone; a transfer is near constant regardless of size. The fix (transferables./lessons/L05 transferables messagechannel and zero copy.md) is easy; seeing it is the whole battle, because source code for clone and transfer look nearly identical, the difference is one array argument.

The data race in shared memory (the heisenbug). Two threads touch the same SharedArrayBuffer slot without Atomics; you get torn reads or lost writes intermittently, on some machines, sometimes. It is the textbook heisenbug: attach a debugger and it vanishes, because the breakpoint serializes the threads that were racing. A staff engineer does not try to catch it in the act. Instead you reason about it structurally: enumerate every unsynchronized access to shared memory and treat each as guilty until proven atomic. You reproduce it by adding contention (tighten the loop, add threads) rather than reducing it, and you fix it by making every cross thread access go through Atomics (./lessons/L09 shared memory atomics and cross origin isolation.md). You verify the fix by failing to reproduce under maximum contention, not by "it worked once." Debuggers are the wrong tool for this class; correctness comes from the structure, not from watching.

The prod only isolation failure. SharedArrayBuffer works on localhost and is undefined for real users. It is prod only because your dev server sets COOP/COEP but your CDN, proxy, or a well meaning security middleware strips or overrides them in production, or a third party embed you only load in prod poisons the isolation. Corner it by checking self.crossOriginIsolated in the field (log it to telemetry at startup) and diffing the document's response headers between environments. This bug is only hard if you assume it's a code bug; the instant you treat it as a deployment/header diff it collapses in minutes. The trap is spending hours re reading correct Atomics code.

The correlation mismatch (plausible but wrong under load). With several messages in flight and no request IDs, the main thread pairs response B with request A. Nothing throws; the output is just subtly, non deterministically wrong, and only under concurrency. A staff engineer corners it by dropping to concurrency 1 (bug vanishes becomes confirmed ordering bug, not compute) and then inspecting the correlation logic, which usually reveals there is no correlation logic, just an implicit assumption that replies arrive in send order, which workers never guarantee. The fix is the correlation ID envelope you should have had from the start (./tools.md, "Setup that pays rent").

False trails, symptoms that point at the wrong cause.
"The worker is slow" becomes usually the worker is dead. A total absence of response reads as slowness and sends people optimizing compute that never ran. Check liveness before you touch performance.
"postMessage is slow" becomes the payload is slow, not the messaging. The time labeled postMessage is almost always structured clone cost, which is a property of what you sent, not of the API. Chasing "faster messaging" is futile; shrinking or transferring the payload is the actual lever.
"The worker made it slower" becomes the serialization cost, not the threading, is the tax. People conclude "workers are overhead, revert to main thread" when the real finding is "I cloned instead of transferred" or "the task was too small to amortize the round trip" (./lessons/L06 when offloading helps vs hurts.md). The threading wasn't the problem; the boundary crossing was.
"My Atomics logic is wrong" becomes cross origin isolation is off. When shared memory code breaks in one environment, the instinct is to re audit the concurrency logic. Nine times in ten the logic is fine and crossOriginIsolated is false. Verify isolation before debugging atomics.
"The main thread looks idle, so the app is fine" becomes the worker is the bottleneck. A clean main thread flame chart feels like success, but a worker grinding for five seconds is invisible there and is ruining the user's experience. Idle main thread is necessary, not sufficient, profile the worker lane too.
"It's a race, I need more logging" becomes the logging changes the timing. Adding console.log around a shared memory race often makes it disappear (I/O reorders and slows the threads just enough), "confirming" a fix that fixed nothing. Structural reasoning beats print debugging for timing bugs.

When to stop debugging, mitigate first.

There is a moment where continuing to root cause is the wrong call, and a staff engineer recognizes it. Stop root causing and stabilize when:
The failure is a heisenbug in production and you have a fallback path. For a shared memory race or an isolation regression that's actively degrading real users, flip to the main thread fallback (you built one./concepts.md, Rung 10 graceful degradation) now. The fallback is slower but correct and un janky. Restore the user experience first; root cause the race in a controlled environment where you can add contention deliberately, not on live traffic.
The bug is an isolation/header regression. These are deployment problems. The fix is a config change, and the right move is often to roll back the deployment that stripped the header rather than to hot patch code around a missing capability. Rolling back restores isolation instantly; debugging why the CDN stripped COEP can happen after users are safe.
A pool is leaking or spinning and memory/CPU is climbing. Don't debug the leak in prod while it grows. Cap the pool, force terminate and recreate workers on a threshold, or disable the offload and fall back, stabilize the resource curve, then find the leak offline with the Task Manager.

Preserving evidence while you stabilize. The reason people resist mitigating is fear of losing the repro. So preserve deliberately, then mitigate: capture a Performance recording of the failing interaction and save the trace file; snapshot the failing environment's response headers; dump the last N message envelopes (with their IDs, timestamps, and byte sizes, which is exactly why you log them) so the ordering is reconstructable after the fact; note the device, browser, and crossOriginIsolated value from telemetry. With the trace, the headers, and the message log in hand, you can root cause from artifacts and let the fallback protect users in the meantime. Mitigation and investigation are not in tension when you've captured evidence first, that capture is the staff move.

See also./tools.md, the instruments this playbook drives, and the "setup that pays rent" that makes these bugs debuggable at all./concepts.md, the model every diagnosis here rests on./lessons/L04 structured clone and the serialization toll.md, the clone cost behind half these failure modes./lessons/L09 shared memory atomics and cross origin isolation.md, races and the isolation regressions./debugging/ index.md, the general discipline of systematic, hypothesis driven debugging./concurrency/ index.md, races, atomics, and shared state reasoning beyond the browser./web performance/ index.md, the main thread responsiveness these bugs threaten


Part 16. Tools.

Web Workers: Tools.
The staff engineer's instrument panel for seeing across the thread boundary, because a worker's whole job is to run where your normal debugger's eyes aren't looking.

The hard truth about workers is that the interesting behavior happens on a thread you cannot see by default. Your console.log, your breakpoint, your flame chart, all of them default to the main thread, and a worker that is pegging a core at 100% shows up there as nothing at all. The main thread flame chart looks clean and idle while the app feels broken. So the tools that matter here are the ones that let you (a) attribute time to the right thread, (b) measure the serialization tax you cannot see in source, and (c) watch messages cross the wall. Everything below is organized around restoring that lost visibility.

If you have not internalized why the main thread is precious (./concepts.md, Rungs 1, 2) or the serialization toll of postMessage (./lessons/L04 structured clone and the serialization toll.md), read those first, tools without the model just produce charts you cannot interpret.

The toolbox at a glance.

Core tools, deeply.

The DevTools Performance panel.

What it is. A sampling + tracing profiler that records a timeline of everything the browser did during a capture: script execution, layout, paint, and, critically, a separate track per worker thread. In Chrome each dedicated worker appears as its own row/lane in the recording; the same work that is invisible on the main thread flame chart is fully visible on the worker's lane.

How a staff engineer actually uses it. The tutorial move is "record, look at the big yellow blocks." The staff move is thread attribution: you record the exact interaction, then you ask a narrower question, "is the main thread idle while the worker is busy, or are they blocking each other?" A healthy offload shows the main thread going quiet the instant the worker lane lights up. A broken offload shows the main thread still busy during the worker's work, which means you did not actually move the expensive part off, or the serialization to get data into the worker is itself the expensive part and it is landing on the main thread synchronously before postMessage returns. You are not looking for "what is slow"; you are looking for which lane the slow is in and whether the lanes overlap the way they should.

One power move. Bracket the operation you care about with on both sides of the boundary. The marks render directly on the Performance timeline as labeled flags, so you can visually line up "main posted the message" against "worker started" against "worker replied" against "main rendered." The gap between "posted" and "worker started" is your serialization + scheduling tax made visible, and it is the single most misattributed cost in worker code.

Its blind spot. The profiler shows you time and stacks; it does not tell you why a postMessage was expensive. A 40 ms block labeled postMessage on the main thread lane could be structured clone cost, or it could be that you forgot the transfer list and are deep copying a 20 MB buffer. The panel says "this took 40 ms"; it will not say "because you cloned instead of transferred." You have to combine it with knowledge of the payload (see User Timing below) to close that gap.

DevTools Sources, worker debug targets.

What it is. Workers are separate debug targets. In Chrome's Sources panel the worker's script appears in the file tree, and the Threads section lets you select the worker context so that breakpoints, Scope, and the console all operate inside the worker rather than on window. Source maps work across the boundary, so a bundled/transpiled worker still shows you original source.

How a staff engineer actually uses it. The everyday use is a breakpoint in worker code. The higher leverage use is confirming the worker is even the code you think it is. A shocking number of "the worker isn't responding" bugs are really "the worker script 404'd, or loaded a stale cached version, or threw during its top level module evaluation before it ever registered an onmessage handler." Opening the worker target tells you instantly: is there a target at all? Did it error on load? Set the console context to the worker and evaluate self, if you can't, the worker isn't running, and you've just saved yourself an hour of debugging message plumbing that was never the problem.

One power move. Switch the DevTools console's execution context (the dropdown at the top of the console) to the worker, then evaluate live: self.crossOriginIsolated, navigator.hardwareConcurrency, or poke at the worker's module scope state directly. This turns the worker from an opaque box into a REPL you can interrogate mid incident.

Its blind spot. Breakpoints stop one thread. In a worker pool, pausing one worker does nothing to the others, which keep running and keep pulling from the queue, so the state you're inspecting is a moving target. And a breakpoint changes timing, which means any bug that depends on the ordering of messages between threads (a race) may simply vanish while you're paused. The debugger is excellent for logic bugs and useless to harmful for timing bugs.

User Timing, performance.mark / performance.measure.

What it is. A standard API to stamp named timestamps (mark) and named durations between two marks (measure) onto the same high resolution timeline the profiler uses. Both show up in the Performance panel and are readable programmatically via.

How a staff engineer actually uses it. This is how you decompose a worker round trip into its real phases instead of guessing. You mark the moment before postMessage, the moment the worker receives the message, the moment the worker finishes computing, the moment it posts back, and the moment the main thread has the result. Now the total latency is broken into: serialize and post, queue wait, compute, serialize back, deliver. Ninety percent of "workers didn't help" conclusions collapse the instant you see that compute was 4 ms but serialization was 55 ms, which points you straight at transferables (./lessons/L05 transferables messagechannel and zero copy.md) instead of at the worker.

One power move. Because measures are readable programmatically, don't just eyeball them, aggregate them. Run the operation a few hundred times, pull the measures, and look at the distribution, not one sample. Worker costs are dominated by allocation and GC, which are spiky; the p50 lies and the p99 is where the jank lives.

Its blind spot. Marks are only as honest as your placement. A mark placed after the expensive synchronous clone has already happened will show a suspiciously fast postMessage and hide the very cost you're hunting. The API measures the interval you bracket; it cannot tell you that you bracketed the wrong interval.

and the browser Task Manager.

What it is. The Task Manager ( in Firefox, Shift+Esc in Chrome) gives per process/per thread CPU and memory in real time. (and the newer Perfetto UI) captures a lower level, whole browser trace including thread scheduling the standard Performance panel abstracts away.

How a staff engineer actually uses it. The Task Manager is your leak and runaway detector. A worker pool that should idle between tasks but sits at 15% CPU forever means a worker is spinning, often an Atomics.wait that never got a notify, or a setInterval you forgot to clear. Memory that climbs task over task and never falls means you're retaining transferred buffers or Comlink proxies you never d (./lessons/L07 comlink style rpc ergonomics.md). You don't reach for this to optimize a single operation; you reach for it to answer "is this app healthy at rest?"

One power move. Keep the Task Manager open sorted by CPU while you exercise the app, and watch which named worker process moves. Because each worker is its own row, a misbehaving pool member is visually obvious in a way it never is in code.

Its blind spot. It tells you that a thread is hot or growing, never why at the line level. It's a smoke alarm, not a map to the fire, you confirm with it, then switch to the Performance panel or Sources to localize.

Long task and long animation frame observers.

What it is. PerformanceObserver entry types that fire when the main thread is blocked past a threshold (long tasks over 50 ms; long animation frames give richer attribution including scripts and their source). They work in the field, with no profiler attached.

How a staff engineer actually uses it. This is the tool you instrument before the incident (see "Setup that pays rent"). In production you cannot attach DevTools to a user's browser, but you can register an observer that reports every main thread block over budget, with attribution, back to your telemetry. The whole point of workers is main thread responsiveness; this is the one metric that directly measures whether you're achieving it, on real devices, under real load.

One power move. Correlate the reported long tasks with your own User Timing marks by shipping both to the same telemetry sink. Then "the UI froze for 120 ms" comes with ".during the measure, which means the offload silently fell back to the main thread on that device", a root cause, from the field, without a repro.

Its blind spot. By definition it watches the main thread. A worker that takes 5 seconds to finish a task is a real problem for your users, and long task observation will never see it, because the worker blocking is exactly what you wanted. Worker side slowness needs its own in worker timing.

Choosing under pressure, which tool first.

"The page janks when I click the button." Performance panel first, and only the Performance panel. Record the click, then answer one question: is the main thread busy during the jank, or idle? If busy, your offload isn't working (or the serialization cost is on the main thread), the flame chart names the function. If the main thread is idle and it still feels broken, your problem is delivery/rendering after the worker replies, not the compute. Do not start adding console.log to the worker; you don't yet know the worker is involved.

"The worker isn't responding at all." Sources panel first. Open the worker target. Three checks in ten seconds: does the target exist (did it load), did it throw on top level evaluation, is there an onmessage handler registered. This ordering matters because the most common cause is the cheapest to check, a dead or errored worker, and message plumbing bugs are the most expensive to chase. Rule out "the worker is dead" before you debug "the message is malformed."

"Workers didn't make it faster." User Timing first. Bracket serialize / queue / compute / serialize back / deliver and look at where the milliseconds actually are. This decides your next move deterministically: if compute dominates, the worker is right and you need more parallelism (a pool); if serialization dominates, you need transferables or SharedArrayBuffer; if queue wait dominates, your pool is too small or head of line blocked. Guessing here wastes the most time of any mistake in this domain.

"SharedArrayBuffer is undefined / everything broke in prod." Network panel first, inspect the actual response headers on the document. Cross origin isolation fails silently and is almost always a header/deployment problem (a CDN stripped COEP, an embedded third party subresource lacks CORP), not a code problem. Confirm self.crossOriginIsolated in the worker console, then check headers. Do not debug your Atomics logic until you've proven isolation is actually on.

Setup that pays rent.

The staff move is that the incident is not the time to add logging. By the time the UI is frozen in production, the visibility you need had to already be there. Configure these before you need them:
A message envelope, not raw payloads. Wrap every postMessage in a tiny envelope, alongside the payload, from day one. The id lets you correlate request and response when many are in flight; sentAt (a ) lets you compute true round trip latency at the receiver; byteSize lets you attribute cost to payload growth without re measuring. Retrofitting correlation IDs mid incident, into a system already drowning in uncorrelated messages, is miserable. Build the envelope before there's traffic.
In worker timing that reports out. The worker cannot be profiled from the main thread's telemetry. Give the worker its own timing, mark compute start/end inside the worker, include the durations in the reply envelope, so main thread telemetry can see worker side cost. Without this, a slow worker is a black hole: users suffer and your dashboards stay green.
A PerformanceObserver for long tasks / long animation frames, wired to telemetry, in production. This is the single highest leverage instrument. It turns "some users say it's laggy" into quantified, attributed, per device main thread blocking. Register it at startup; it costs almost nothing at rest.
A feature detection + fallback matrix, logged. Before relying on SharedArrayBuffer, OffscreenCanvas, or SharedWorker, detect (self.crossOriginIsolated, ) and log which path was taken. When a user on a locked down browser silently drops to the main thread fallback, you want that in telemetry, not discovered three weeks later as a mysterious device specific slowdown.
A worker error channel. Register worker.onerror and worker.onmessageerror (the latter fires when a message can't be deserialized, a clone failure on the receiving side that is otherwise invisible) and route both to telemetry. An uncaught throw inside a worker is easy to lose entirely; wire the channel before the worker ever runs in anger.
Source maps served for worker bundles. Confirm your build emits and serves source maps for worker entry points specifically, they're easy to omit because the worker is a separate bundle. Without them, the one time you can attach DevTools to a repro, you're staring at minified soup.

See also./concepts.md, the ladder these tools serve; read it for the why behind every measurement./debug.md, the debugging playbook that puts these instruments to work under fire./profiling benchmarking/ index.md, the general discipline of honest measurement, distributions over averages./web performance/ index.md, the frame budget and main thread responsiveness this whole domain exists to protect./event loop and schedulers/ index.md, what "yielding on the main thread" competes against offloading


Part 17. Dictionary.

Web Workers, Off Main Thread Compute: Dictionary.

An exhaustive, alphabetically sorted glossary of every term of art in the Web Workers / off main thread ecosystem. Each entry is defined plainly and precisely, with brief examples or analogies where they aid understanding.

A.

Animation Worklet
A CSS Houdini worklet type (part of the CSS Animation Worklet API) that runs animation logic in a separate execution context close to the compositor thread, enabling scroll linked or procedural animations that don't block or depend on the main thread. As of 2025 the spec remains a working draft and browser support is limited, check current docs before relying on it in production.

ArrayBuffer
A fixed length, raw binary data buffer in JavaScript. It has no methods for reading or writing data directly; instead, you create a typed array view (e.g., Uint8Array) or a DataView over it. ArrayBuffer is one of the core transferable objects and can be sent between workers with zero copy transfer.

Atomics
A built in JavaScript object whose static methods perform atomic read modify write operations on SharedArrayBuffer memory. Because multiple threads may read/write the same memory simultaneously, atomics guarantee that each operation completes without interruption, preventing torn reads. Key methods include Atomics.add, Atomics.compareExchange, Atomics.load, Atomics.store, Atomics.wait, Atomics.waitAsync, and Atomics.notify.

Atomics.wait / Atomics.notify
A paired synchronization primitive over SharedArrayBuffer. blocks the calling thread until the value at index changes or a timeout elapses, but it must not be called on the main thread (it would freeze the browser); use Atomics.waitAsync there instead. wakes up threads waiting at that index. Together they act like a low level condition variable or semaphore. Atomics.waitAsync (now baseline widely available as of late 2025) is the non blocking, Promise based variant safe for the main thread.

AudioWorklet
A worklet that replaces the older ScriptProcessorNode for custom real time audio processing in the Web Audio API. Audio code runs in an AudioWorkletProcessor subclass inside a dedicated audio rendering thread (not the main thread and not a regular worker), enabling low latency, glitch free processing. Registered via and then instantiated as an AudioWorkletNode.

B.

Backpressure
A flow control mechanism that signals to a producer to slow down when a consumer cannot keep up. In worker pipelines, backpressure can be implemented by having the worker acknowledge each message before the main thread sends the next one, preventing the worker's message queue from growing unboundedly.

Blocking
Any operation that occupies the JS engine's single thread and prevents other work, event callbacks, rendering, input handling, from running. Examples: synchronous XHR, a tight while loop, a long running computation. The key motivation for off main thread work is eliminating blocking on the main thread.

C.

Comlink
A small open source library (by Google Chrome Labs) that wraps the postMessage / onmessage protocol in a transparent RPC layer using ES Proxies. Instead of manually serializing requests, you call methods on a Comlink.wrap ped proxy as if the remote object were local; Comlink handles the message passing and Promise resolution under the hood.

Comlink.expose
The Comlink function called inside a worker to publish a value (object, class, or function) to the other end of the channel. makes myObject's properties and methods callable from the main thread via a wrapped proxy.

Comlink.proxy
A Comlink helper that wraps a value in a special marker so that Comlink sends a MessagePort for it rather than a clone. This lets you pass callbacks or objects that live on one thread into another thread while keeping them callable across the boundary. The receiver holds a proxy; the actual value stays where it was created.

Comlink.transfer
A Comlink helper analogous to the transfer list argument of postMessage. tells Comlink to transfer the underlying buffer instead of cloning it, enabling zero copy semantics for large typed arrays passed through the RPC layer.

Comlink.wrap
The Comlink function called on the main thread (or any caller side) to wrap a Worker (or MessagePort) in an ES Proxy. The returned proxy mirrors the shape of whatever was exposed in the worker; every property access and method call returns a Promise resolved when the worker responds.

Concurrency vs. Parallelism
Concurrency means multiple tasks are in progress at the same time but not necessarily executing simultaneously, the event loop interleaves them. Parallelism means tasks literally run at the same instant on separate CPU cores. JavaScript on the main thread is concurrent (via the event loop) but not parallel. Web Workers enable true parallelism because each worker runs on its own OS thread.

COEP (Cross Origin Embedder Policy)
An HTTP response header ( or credentialless) that restricts what cross origin resources a document may load. Setting COEP is one of the two requirements (alongside COOP) to achieve the crossOriginIsolated state necessary for SharedArrayBuffer access.

Comlink transfer handler
A mechanism to extend Comlink's serialization for types that are neither cloneable nor standard transferables. You register a transfer handler with. When Comlink encounters a value that canHandle returns true for, it calls serialize before sending and deserialize on receipt, enabling round trips of custom types like Error, Map, or application specific objects.

COOP (Cross Origin Opener Policy)
An HTTP response header  that gives a document its own browsing context group, isolating it from cross origin popups. Setting COOP is the other requirement (alongside COEP) for the crossOriginIsolated flag, which gates access to SharedArrayBuffer and high resolution timers.

CORP (Cross Origin Resource Policy)
An HTTP response header  set on resources (images, scripts, etc.) to declare whether other origins may embed them. When COEP is set to, all subresources must explicitly opt in via CORP (or be same origin), preventing cross origin embedding without consent.

crossOriginIsolated
A boolean property (self.crossOriginIsolated) available in both window and worker global scopes. It is true only when the document was served with both and (or credentialless). A true value unlocks SharedArrayBuffer, Atomics.wait, and high resolution timestamps.

D.

Data Race
A bug that occurs when two or more threads access the same memory location concurrently and at least one access is a write, without synchronization. The result is undefined behavior, one thread may see a partially written value (a torn read). Prevented by using Atomics operations or Mutex style patterns over SharedArrayBuffer.

DataCloneError
A DOMException thrown by the structured clone algorithm when it encounters a value it cannot serialize, such as a function, a DOM node, a Symbol, or an object with a non cloneable prototype chain. The message "The object could not be cloned" is the common signal.

Dedicated Worker
A Worker instance tied to a single script/page that created it. It cannot be shared with other documents or tabs. This is the most common worker type and the one created by. It communicates with its creator via postMessage/onmessage on both sides.

DedicatedWorkerGlobalScope
The global object inside a dedicated worker, analogous to window in a page. It provides self, postMessage, onmessage, importScripts, fetch, indexedDB, WebSockets, and more, but not DOM APIs. Accessible as self or as the implicit global inside the worker script.

Detached / Neutered Buffer
An ArrayBuffer whose internal memory has been transferred to another context. After transfer, the buffer's byteLength becomes and any attempt to read from or write to it (via a typed array view) throws a TypeError. The source thread must no longer use the buffer after including it in a transfer list.

E.

ES Proxy
A built in JavaScript object that wraps another object and intercepts fundamental operations (property get, set, apply, etc.) with custom handler functions ("traps"). Comlink's wrap function uses Proxy to create an object that looks synchronous locally but translates every operation into an asynchronous postMessage round trip behind the scenes.

Event Loop
The core concurrency model of the JavaScript runtime. The engine repeatedly picks the next task from the task queue, runs it to completion (no pre emption), then picks the next. This means any long running synchronous code blocks all other work, the fundamental reason to move heavy computation off the main thread.

F.

Feature Detection
The practice of checking whether a browser API exists before using it, instead of checking the browser name/version. For worker APIs, self.crossOriginIsolated, and similar checks. Enables graceful degradation to a main thread fallback when the feature is absent.

Frame Budget
The time window available for all work (scripting, layout, paint, composite) in one animation frame. At 60 fps this is roughly 16 ms; at 120 fps roughly 8 ms. Exceeding the budget causes a dropped frame (jank). Off loading compute to workers frees the main thread to stay within budget.

G.

Graceful Degradation
A design strategy where a feature works fully in capable environments and falls back to a simpler (but still functional) implementation in environments lacking support. For workers, a common pattern is: detect Worker support, use a worker if available, otherwise run the same code synchronously on the main thread.

H.

Head of Line Blocking
A condition where one slow or stuck task blocks all subsequent tasks waiting behind it in the same queue. In a worker pool, head of line blocking occurs when all workers are busy with long tasks, delaying shorter tasks that arrived later. Mitigated by work stealing, priority queues, or breaking large tasks into smaller chunks.

I.

ImageBitmap
A transferable object representing a decoded, GPU ready bitmap image. Created via. Because it is transferable (not just cloneable), it can be sent to/from workers without copying pixel data. An OffscreenCanvas renders into it via transferToImageBitmap, and it can be drawn into any canvas context with drawImage.

importScripts
A synchronous function available inside classic (non module) workers that fetches and executes one or more scripts sequentially in the worker's global scope. is the pre ESM way to share code across workers. In module workers, use import statements instead; importScripts is not available in module workers.

isInputPending
An experimental API  that returns true if there are pending user input events (clicks, keyboard events, etc.) waiting in the event queue. Allows a long running task to check mid loop whether it should yield to the browser, making it a cheap way to implement cooperative scheduling without blindly yielding every N iterations. Browser support is limited to Chromium based browsers; check current status before using.

M.

Main Thread
The single JavaScript execution thread in a browser tab responsible for running page scripts, processing DOM events, executing CSS layout and paint, and handling user input. Because it is single threaded, any expensive synchronous work on it blocks rendering and makes the page feel unresponsive.

Memory Ordering
The set of rules governing which writes by one thread become visible to reads on another thread, and in what order. Without explicit synchronization, compilers and CPUs may reorder operations for performance. Atomics operations enforce specific memory ordering guarantees (sequential consistency for wait/notify, sequentially consistent loads/stores for atomic operations), preventing threads from observing stale or reordered values.

MessageChannel
A browser API that creates a pair of connected MessagePort objects (channel.port1 and channel.port2). Messages sent to one port arrive at the other. Used to set up direct communication channels between workers, between workers and service workers, or between iframes, bypassing the original Worker reference and enabling more flexible topologies.

MessagePort
One endpoint of a MessageChannel. It exposes and onmessage. A MessagePort is itself transferable, so you can hand one end of a channel to a worker (or another window) and establish a direct private channel. Must be started with unless you use onmessage assignment (which implicitly starts it).

Module Worker
A Worker created with. The worker script is treated as an ES module, enabling top level import/export, import, and access to the module graph. importScripts is unavailable. Module workers reached Baseline Widely Available status in December 2025 (Chrome 80+, Firefox 114+, Safari 15+, Edge 80+).

N.

navigator.hardwareConcurrency
A read only property that returns the number of logical processor cores available to the browser. Used as a heuristic for how many workers to spawn in a pool, is a common formula that leaves one core for the browser/OS. The value may be throttled or spoofed for privacy reasons in some browsers.

O.

OffscreenCanvas
A canvas object that can exist and be rendered to off the main thread (in a worker). Created either directly with inside a worker, or transferred from a element via. Supports 2D, WebGL, and WebGPU rendering contexts. Available cross browser since March 2023.

onmessage
The event handler property (or event listener target) on Worker, DedicatedWorkerGlobalScope, and MessagePort that fires when a message arrives. Setting is functionally equivalent to. Inside a worker, registers the incoming message handler from the main thread.

P.

Paint Worklet
A CSS Houdini worklet  that lets you define a custom used in CSS properties like. The paint function runs in a separate worklet context (not the main thread), receiving a canvas like PaintRenderingContext2D. Supported in all Chromium based browsers; partially supported in Safari; not yet in Firefox as of 2025.

postMessage
The primary communication API for workers and cross origin contexts. sends a message from the main thread into the worker; sends from the worker back. Data is serialized using the structured clone algorithm unless included in the optional transfer list. Available on Worker, DedicatedWorkerGlobalScope, MessagePort, and window (for cross frame messaging).

R.

requestIdleCallback
A browser API  that schedules a callback to run during idle periods, when the browser has finished rendering and has spare time before the next frame. Useful for deferring low priority work (analytics, prefetching) without blocking critical tasks. Not a substitute for workers with CPU intensive work; it only defers, not parallelizes. Support is limited (not in Safari as of 2025 without a polyfill).

Round Trip Latency
The total time from sending a postMessage to receiving the reply. Even with zero copy transfers, there is an irreducible overhead from the message serialization/deserialization cycle, thread context switches, and task scheduling. For very small, frequent operations, this overhead can dominate, making inline main thread code faster than worker dispatch.

RPC over postMessage
The pattern of layering a request/response (remote procedure call) protocol on top of postMessage. Each request is assigned a unique ID; the receiving side dispatches to a handler and replies with the same ID; the sending side resolves the matching Promise. Comlink automates this pattern; for custom implementations, care must be taken to handle errors, timeouts, and port cleanup.

S.

scheduler.postTask
A browser API  for scheduling tasks on the main thread with explicit priority (, or ). Shipped in Chrome 115+; not yet universally supported, check current browser compatibility before use. More expressive than for controlling task ordering and interruptibility.

Serialization Cost
The CPU time and memory allocation required to convert a JavaScript value into a transferable byte sequence (structured clone) and reconstruct it on the other side. For large, deeply nested objects, this cost can exceed the time saved by parallelism, making zero copy transfer (for typed arrays) or architectural redesign preferable.

Service Worker
A scriptable network proxy that runs in a background worker thread, separate from any page. It intercepts network requests, manages caches, and enables offline functionality and push notifications. Unlike dedicated and shared workers, a service worker is tied to an origin (not a specific page), has a complex lifecycle (install/activate/fetch events), and is designed for network control rather than computation.

self (worker global scope)
The implicit global object inside any worker, equivalent to window in a browser page. In a DedicatedWorkerGlobalScope, self refers to the worker itself and is also the implicit global, code like is shorthand for. It exposes postMessage, onmessage, close, and most non DOM Web APIs.

Serialization Cost, see above.

Shared Worker
A worker type  that can be accessed by multiple scripts, tabs, or iframes from the same origin. Rather than a single onmessage channel, shared workers receive connections through the onconnect event, each yielding a MessagePort. Useful for centralizing state (e.g., a shared WebSocket connection) across tabs. Less widely used than dedicated workers; support is universal in desktop browsers.

SharedArrayBuffer
A fixed length raw binary buffer whose underlying memory is shared, not copied, between the main thread and one or more workers. Mutations on one thread are immediately visible on others. This makes it the only way to achieve true shared memory in JavaScript. Requires crossOriginIsolated to be true; combined with Atomics for safe concurrent access.

structured clone algorithm
The algorithm browsers use to deep copy JavaScript values for postMessage, history.pushState, indexedDB, and structuredClone. It handles cycles, Map, Set, Date, RegExp, ArrayBuffer, Blob, ImageBitmap, and more. It cannot clone functions, DOM nodes, Symbol keyed properties, or objects with non standard prototypes, these throw DataCloneError.

T.

Task Queue
The data structure the event loop draws from to decide what to run next. The browser maintains multiple queues at different priority levels (macrotasks, microtasks, rendering tasks). Long tasks in the queue delay everything behind them. Off loading work to workers means that work runs in the worker's own event loop, leaving the main thread queue free for UI events.

torn read
A read of a multi byte value in shared memory that observes a partially written state, e.g., the high bytes from a new write and the low bytes from an old write. Occurs when reads and writes to the same location are not atomic. Prevented by using Atomics methods for shared memory access.

transfer handler, see Comlink transfer handler.

transfer list
The second argument to, an array of transferable objects that should be moved (not cloned) from the sender to the receiver. Items in the transfer list are detached in the sender and reconstituted in the receiver. Omitting an ArrayBuffer from the transfer list causes it to be structured cloned instead (copied), which is slower but preserves the original.

transferable objects
Objects that can be efficiently transferred between threads via the transfer list, moving ownership rather than copying data. The browser's current set of transferables includes: ArrayBuffer, MessagePort, ReadableStream, WritableStream, TransformStream, ImageBitmap, OffscreenCanvas, AudioData, VideoFrame, RTCDataChannel, and WebGPU objects. Check MDN for the current canonical list, as new types are added over time.

transferControlToOffscreen, a method that detaches the rendering control of an on page element and returns an OffscreenCanvas that can be transferred to a worker. Once transferred, the worker owns the canvas rendering pipeline; the main thread can no longer draw to that element directly. Available cross browser since March 2023.

typed array
A family of array like objects (Int8Array, Uint8Array, Uint8ClampedArray, Int16Array, Uint16Array, Int32Array, Uint32Array, Float32Array, Float64Array, BigInt64Array, BigUint64Array) that provide structured views over an ArrayBuffer. The underlying ArrayBuffer can be transferred, but the typed array view itself cannot, you transfer the buffer and reconstruct a new view at the other end.

W.

WebAssembly threads
An extension to WebAssembly that enables multi threaded execution. Wasm modules compiled with thread support share memory via a SharedArrayBuffer mapped into the Wasm linear memory, and synchronize using WebAssembly atomic instructions. On the web, each Wasm thread is backed by a Web Worker. Requires cross origin isolation. The threads proposal reached Phase 4 and is broadly supported in modern browsers.

Worker constructor, the constructor used to spawn a new dedicated worker. url is a script URL (same origin or a data URL). options accepts. The name option labels the worker for DevTools debugging. Module workers require.

worker pool
A pre allocated set of workers kept alive and reused across tasks, amortizing the non trivial cost of worker startup. The main thread enqueues tasks and dispatches them to the first available (idle) worker; when the worker finishes, it signals completion and becomes available again. Pool size is typically tuned to navigator.hardwareConcurrency.

Worklet
A lightweight, restricted execution context designed for performance sensitive browser subsystems (rendering pipeline, audio). Unlike full workers, worklets cannot use postMessage directly with arbitrary endpoints, have a constrained API surface, may run on specialized threads (compositor, audio), and are not persistent, they are instantiated by the browser as needed. Subtypes: AudioWorklet, paint worklet (CSS Paint API), layout worklet (CSS Layout API), animation worklet (CSS Animation Worklet).

Z.

zero copy transfer
Passing data between threads by transferring ownership of the underlying memory buffer rather than copying its bytes. When you include an ArrayBuffer in the postMessage transfer list, the browser hands the OS level memory reference to the receiving thread without allocating or copying. This makes transferring even gigabyte scale typed arrays effectively instantaneous, at the cost of detaching the buffer in the sender.

Sources consulted for factual grounding (June 2026):
MDN: Structured clone algorithm
MDN: Transferable objects
MDN: Worker.postMessage
MDN: Worker constructor
MDN: OffscreenCanvas
MDN: SharedArrayBuffer
MDN: Scheduler.postTask
web.dev: Making your website cross origin isolated using COOP and COEP
web.dev: Using WebAssembly threads from C, C++ and Rust
MDN: Houdini APIs
GoogleChromeLabs/comlink README
web platform dx: JS modules in workers
