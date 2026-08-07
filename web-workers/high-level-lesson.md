# Web Workers — Off-Main-Thread Compute: The Full Course

Browsers give JavaScript exactly one main thread and one frame budget (roughly 16.7ms at 60fps) to do everything: run your code, respond to clicks, compute layout, and paint pixels. Web Workers are the platform's escape hatch — a genuine second (or third, or Nth) thread where you can run CPU-heavy work without ever touching the UI thread's time budget. By the end of this lesson you will be able to: explain precisely why `async`/`await` cannot substitute for a worker; spawn, message, and terminate workers correctly; know exactly what can and cannot cross the worker boundary and why; measure and defeat the serialization cost of `postMessage`; make a measured, defensible call about when a worker helps versus hurts; wrap raw message-passing in ergonomic RPC; build a production-grade worker pool; safely share real memory between threads with `SharedArrayBuffer` and `Atomics`; and architect a full multi-context application choosing correctly among dedicated workers, shared workers, service workers, worklets, and OffscreenCanvas.

The ten levels build strictly on each other: 1–2 establish the mental model and mechanics; 3–5 establish the boundary (what crosses, and at what cost); 6–8 establish judgment and production patterns; 9–10 establish mastery (shared memory and full-system architecture).

**How to use this lesson:** Read top to bottom — later levels assume earlier vocabulary without re-explaining it. Ask questions aloud as you go; each level ends with a "Prove it" hands-on task you can describe back to check your own understanding. Treat any API detail flagged "verify current docs" as a live variable, not a fact to memorize permanently — browser support in this space moves.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why the single-threaded main thread makes long JS tasks freeze the UI, and why `async`/`await` doesn't fix it |
| 2 | Beginner | Spawn a dedicated worker, exchange messages, terminate it |
| 3 | Novice | Know exactly what lives in a worker (no DOM) and design the compute/render split |
| 4 | Novice | Understand structured clone: what it copies, what it can't, and its real cost |
| 5 | Intermediate | Use transferables and MessageChannel for zero-copy handoff |
| 6 | Intermediate | Judge, with measurements, when offloading to a worker helps vs. hurts |
| 7 | Advanced | Wrap raw postMessage in Comlink-style RPC ergonomics, and know where the abstraction leaks |
| 8 | Advanced | Build a worker pool with queueing, backpressure, cancellation, and error handling |
| 9 | Expert | Share real memory safely with SharedArrayBuffer, Atomics, and cross-origin isolation |
| 10 | Master | Architect a multi-context app across the full worker taxonomy, with debugging and degradation plans |

---

## Level 1 — Why the Main Thread Is Precious

**Capability:** Explain that JS is single-threaded, articulate the ~16.7ms frame budget, describe what jank looks like, and — critically — never conflate "uses a Promise" with "runs off the main thread."

**Concepts in this level's cluster:** the single-threaded event loop; blocking vs. async; the frame budget; parallel vs. concurrent.

### Teaching

Picture one chef in one kitchen: taking orders, chopping, plating, cleaning — all of it, one thing at a time, no matter how cleverly they sequence the work. That chef is your browser's main thread. It alone runs your JavaScript, responds to clicks/keys/scroll, computes CSS layout, and paints. These are not separate lanes — they share one call stack and one event loop.

The event loop is simple in shape: pick the next task off the queue, **run it to completion** (JavaScript has no preemption — the engine cannot interrupt a running task), flush microtasks, then maybe render a frame, and repeat. The phrase "run it to completion" is the whole story: if your task takes 3 seconds, the loop is stuck there for 3 seconds. No paint, no input handling, nothing.

At 60Hz you get roughly 16.7ms per frame for *all* work — script, style, layout, paint, composite — and in practice your realistic JS budget is closer to 10–12ms once the browser's own overhead is subtracted (on 120Hz displays, closer to 4ms). Exceed it and you get a dropped frame: the browser just re-shows the old one. Stutter, frozen scroll, unresponsive buttons — this is "jank," and a JS task that runs past ~50ms is formally a "long task," the primary driver of poor INP (Interaction to Next Paint), the Core Web Vital for responsiveness.

The single most important misconception to kill here: **`async`/`await` does not create a second thread.** It's sugar over Promises — it lets the main thread yield at `await` points so other work can interleave while something (network, timer) is genuinely happening elsewhere. But the code *between* `await` points still runs synchronously to completion on the main thread. Wrap a billion-iteration sum loop in an `async function` with no `await` inside it, and it blocks exactly as hard as the non-async version — the `async` keyword changed nothing about where the loop executes. The same is true of Promise `.then()` callbacks and `setTimeout(fn, 0)`: all of these are *scheduling* tools that decide *when* code runs on the one thread, never *where*.

This is the distinction between **concurrency** and **parallelism**. Concurrency is one chef interleaving tasks — starting the braise, then chopping while it cooks — nothing truly simultaneous, just clever ordering. JavaScript's event loop gives you concurrency. Parallelism is hiring a second chef who works at the same literal instant on a separate resource. Web Workers give you parallelism: a genuinely separate OS thread, with its own call stack, running your code at the same wall-clock moment as the main thread.

Why does the browser accept single-threaded DOM access as the deal in the first place? Because if two threads could mutate a live document tree concurrently, the engine would need locks around every `appendChild`, every style read, every attribute write — enormous complexity for a payoff that a single-threaded model with disciplined chunking mostly achieves anyway. The single-threaded model isn't a limitation to escape; it's a deliberate trade that eliminates a whole class of race-condition bugs in UI code. Your job is discipline: never hold the one thread too long.

**Prove it:** Build a page with a CSS spinner and a button that runs a deliberately heavy synchronous loop (summing hundreds of millions of numbers). Click it, watch the spinner freeze dead — not stutter, *stop* — for the loop's duration. Then wrap the identical loop in an `async` function and prove the freeze is unchanged. Write one paragraph explaining, in your own words, why `async`/`await` didn't help: there are no `await` points inside the loop, so nothing yields, so the thread stays blocked for the loop's full duration regardless of the `async` keyword.

---

## Level 2 — Spawn Your First Dedicated Worker

**Capability:** Write `new Worker(...)`, wire `onmessage`/`postMessage` on both sides from memory, know the worker's global scope, and terminate cleanly.

**Concepts in this level's cluster:** `Worker` constructor; `postMessage`/`onmessage` on both sides; worker global scope; module workers; `importScripts`; termination.

### Teaching

Back to the kitchen: now you hire a second chef and put them in a soundproofed second kitchen. You can't shout across — the only communication is a note through a slot in the wall. You write the note (`postMessage`), it slides through, they read it (`onmessage`), do the work, and slide a reply back. That second kitchen is a **dedicated worker**, and the crucial mental shift is: a worker is not a callback, not a Promise — it's an entirely separate JS execution context with its own call stack, its own event loop, its own global object, its own memory heap, genuinely running in parallel on a separate OS thread.

`new Worker('./worker.js')` (or, preferably for new code, `new Worker('./worker.js', { type: 'module' })` for ES-module syntax) does several things immediately: creates a new OS thread, initializes a fresh JS context whose global is `DedicatedWorkerGlobalScope` (referenced as `self`, **not** `window` — `window` literally doesn't exist there), fetches and parses the script, and starts running it. The constructor returns immediately; your main-thread code continues before the worker script has even finished loading. This is safe in practice because messages queue until the worker's `onmessage` handler is registered.

Communication is symmetric and always through this implicit channel: `worker.postMessage(data)` from main to worker, `self.postMessage(result)` from worker back to main; each side listens via `onmessage` (property-style, single handler) or `addEventListener('message', ...)` (supports multiple listeners, needs explicit `removeEventListener` cleanup). The data crossing this boundary is **not a shared reference** — it's copied via the structured clone algorithm (Level 4's whole subject). For now: primitives, plain objects, and typed arrays are fine; functions and DOM nodes are not.

**Classic vs. module workers:** the default (`type: 'classic'`) uses `importScripts('lib.js')` — a synchronous, blocking script loader, no ES `import`/`export`. Module workers (`{ type: 'module' }`) get real `import`/`export` and dynamic `import()`, but cannot use `importScripts` at all (throws a `TypeError`). Prefer module workers for new code.

Termination: `worker.terminate()` from the main thread is immediate and brutal — no cleanup, in-flight work discarded. `self.close()` from inside the worker is gentler — it lets the current task finish before shutting down, though "graceful" here still means no teardown callbacks. Failing to terminate workers you no longer need is a real resource leak (OS thread + JS context + heap all stay alive) — in a component-based app, terminate on unmount/teardown.

Errors: an unhandled exception inside a worker fires `worker.onerror` on the main-thread side, delivering an `ErrorEvent` with `message`/`filename`/`lineno`. The worker keeps running after an error unless you explicitly terminate it.

### Teaching notes on discipline

Create the worker **once**, at startup, and reuse it — spawning a `new Worker()` inside a click handler pays full startup cost (thread + context + parse) on every click and can leave you with many live threads. Also: workers don't correlate requests to responses on their own. If you fire two `postMessage` calls before the first reply arrives, both replies land via `onmessage` in order, and if your UI expects exactly one response you'll get confused — the basic fix is disabling the trigger while work is in flight; the robust fix (tagging messages with IDs) is formalized in Level 7.

**Prove it:** Move the heavy loop from Level 1 into a dedicated worker's script. Post the input to the worker, receive the summed result via `onmessage`, and display it. Confirm the spinner never stops — the main thread stayed free the entire time the worker computed.

---

## Level 3 — The No-DOM Constraint and What Lives in a Worker

**Capability:** Recite from memory what workers can't touch and why, enumerate what they *can* touch, and instinctively split any mixed task into a worker half and a main-thread half.

**Concepts in this level's cluster:** why workers cannot touch the DOM; what IS available; the compute-here/render-there split; recognizing worker-fit work.

### Teaching

Extend the kitchen analogy: the kitchen (worker) and dining room (main thread) share a building but never cross into each other's physical space except through the pass (`postMessage`). The DOM — `document`, `window`, every element — lives exclusively in the dining room. This is not a bug or an oversight scheduled for a future fix: it's deliberate. The DOM's invariants (layout depends on the tree, style depends on the tree, events bubble through the tree) would require a mutex around every single mutation if two threads could touch it concurrently — pure overhead for no real gain. One thread owns the tree, permanently, by design.

The global object switch makes this concrete. On the main thread, the top-level `this`/global is `Window`, which mixes in a shared interface called `WindowOrWorkerGlobalScope` alongside a huge pile of browsing-context-only APIs (`document`, `history`, `location` read-write, full `navigator`, `alert`, `requestAnimationFrame`, `getComputedStyle`). In a worker, the global is `WorkerGlobalScope` (specifically `DedicatedWorkerGlobalScope` for what you built in Level 2), referenced as `self`, and it implements only the shared `WindowOrWorkerGlobalScope` mixin plus worker-specific extras — no browsing-context APIs at all.

What's shared via `WindowOrWorkerGlobalScope` and therefore works identically in both places: `fetch`, `setTimeout`/`setInterval`/`clearTimeout`/`clearInterval`, `queueMicrotask`, `atob`/`btoa`, `createImageBitmap()`, `structuredClone()`, and the full `crypto` object including `crypto.subtle`.

What workers add on top: `self`, `importScripts()` (classic workers only), a read-only `WorkerLocation`, a `WorkerNavigator` (a trimmed `Navigator`: `userAgent`, `onLine`, `language`, `hardwareConcurrency`, `storage`), and the messaging methods (`postMessage`, `onmessage`, `close`).

The fuller list of what's available in a worker: `fetch`/`WebSocket`/async `XMLHttpRequest` for network; `IndexedDB`, `CacheStorage`, `StorageManager` for storage (note: **not** `localStorage`/`sessionStorage` — these are synchronous and explicitly excluded from worker scope); `TextEncoder`/`TextDecoder`/`CompressionStream` for encoding; `ArrayBuffer`, `SharedArrayBuffer` (with the right headers), all typed arrays, `Blob`, `File` for binary; `OffscreenCanvas`, `ImageBitmap`, `ImageData` for graphics; the full `SubtleCrypto`; `WebAssembly`; `performance.now()`/`mark()`/`measure()`; `MessageChannel`/`MessagePort`/`BroadcastChannel`; and the Streams API.

What's absent, and why: `document` and `window` (no DOM, not the global); `alert`/`confirm`/`prompt` (blocking UI needs a browsing context); `requestAnimationFrame`/`requestIdleCallback` and `getComputedStyle`/`getBoundingClientRect` (no rendering pipeline hooks exist in a worker); any element-level DOM method (`querySelector`, `createElement`); `localStorage`/`sessionStorage` (synchronous by spec, blocked); `history`/`screen`/`opener`/`parent` (browsing-context concepts with no meaning off-thread).

**The compute-here/render-there discipline:** anything that purely transforms data belongs in the worker; anything that reads or writes the DOM belongs on the main thread. The procedure: write the task in plain English, go verb by verb and ask "does this touch the DOM?", draw the boundary right before the first DOM-touching verb, define the worker's contract as *plain data in, plain data out* (no `HTMLElement`, no `Event`, no class instance with methods — see Level 4 for why), code the worker as a pure function, and code the main thread as a render-only consumer of the worker's output. If a single line does both — e.g. "read a value from an input and use it in a calculation" — split it: read on main, pass the raw value, compute in the worker.

This split is good architecture, not just a workaround: it forces you to separate data pipelines from rendering concerns, which pays off even in code that never touches a worker.

**Prove it:** Take a task that mixes computation and DOM updates (e.g. filter+sort a large array, then render a list). Split it: the worker half does only the filter/sort and returns a plain array; the main-thread half does only the rendering. Write one sentence justifying why each piece of work lives where it does.

---

## Level 4 — Structured Clone and the Serialization Toll

**Capability:** Describe the structured clone algorithm precisely — what it copies, what it can't, and why `postMessage` is never truly free.

**Concepts in this level's cluster:** the structured clone algorithm; what clones and what does not; copy-by-value semantics; the cost of large payloads; `DataCloneError`.

### Teaching

Two offices on different floors, no shared filing cabinet: to move a document between them, an assistant photocopies every page and walks the copy downstairs. The original stays put; both offices now own fully independent copies. `postMessage` between a main thread and a worker is exactly this photocopier, and the mechanism is called the **structured clone algorithm** — defined in the HTML living standard (not ECMAScript), and it is *not* JSON. It operates directly on the engine's internal representation (no text intermediate, meaningfully faster than `JSON.stringify`+`parse`), handles circular references via a visited-node map, and preserves type identity for a well-defined set of built-ins (a `Date` arrives as a `Date`, a `Map` as a `Map`).

**What survives the boundary:** all primitives except `Symbol` (booleans, numbers including `NaN`/`±Infinity`, strings, `null`, `undefined`, `BigInt`); plain objects and Arrays; `Map` and `Set`; `Date` and `RegExp` (though `RegExp.lastIndex` is not preserved); `ArrayBuffer`, all typed array subclasses, `DataView`, `Blob`, `File`; the standard seven `Error` types (custom `Error` subclasses lose their prototype — only core `name`/`message`/`stack`/`cause` survive); and Web API types like `ImageData`, `ImageBitmap`, `CryptoKey`.

**What throws `DataCloneError`:** functions of any kind (no way to reproduce a closure over the originating scope in another context); DOM nodes (meaningless in a worker anyway); `WeakMap`/`WeakSet` (weak semantics can't be cloned); `Symbol` values (opaque identifiers with no cross-context meaning — note that Symbol-*keyed* properties are silently *dropped*, not errored); `Proxy` objects; and getters/setters/descriptors (the algorithm copies own enumerable *values*; a getter is evaluated once and its return value copied, the getter itself is lost). If *any* reachable value in the graph is non-clonable, the whole call throws — synchronously, at the `postMessage` call site, never as a rejected Promise.

**Prototype loss is the subtlest failure mode** because it's not an error at all: `class Vec2 { constructor(x,y){...} length(){...} }`, clone an instance, and the receiver gets `{x, y}` as a plain object — `instanceof Vec2` is `false`, `.length` is `undefined`. The data survives; the behavior doesn't. This means any object whose value depends on its methods must be reconstructed from serialized data independently on each side — the informal pattern for this is a **DTO** (Data Transfer Object): a plain, method-free shape designed specifically to cross the boundary.

**Copy-by-value is absolute:** after `worker.postMessage(payload)`, mutating `payload` on the sending side does nothing to what the worker received — there is no shared reference, no reactive binding, ever (short of the shared-memory mechanism in Level 9).

**The cost is real and scales with payload size and graph complexity.** Rough shape (always measure your own): small plain objects (tens of properties) are sub-millisecond, effectively free; objects with tens of thousands of properties enter several milliseconds; large `ArrayBuffer`/typed-array clones scale roughly linearly with byte count and a multi-megabyte binary payload can cost tens of milliseconds. Crucially, this cost is paid **twice** — once encoding on the sender, once decoding on the receiver — plus the allocation for the new copy, and it's synchronous: `postMessage` blocks the calling thread for the full clone duration before returning. Naively treating `postMessage` as free for large payloads recreates exactly the main-thread jank you were trying to escape. Sending large data 60 times a second in a render loop, even at a "moderate" 2–5ms per clone, can consume your entire frame budget.

This measured cost is the entire motivation for Level 5's transferables.

**Prove it:** Build a benchmark page that round-trips payloads of increasing size through an echo worker (a small object, a 1MB `Uint8Array`, a 10MB `Uint8Array`) and chart the timing — watch the step-change from "free" to "clearly expensive." Then deliberately trigger `DataCloneError` by posting a function and a DOM node, noting that the error throws synchronously at the call site (not as a rejected Promise, so `.catch()` never fires — you need `try`/`catch`).

---

## Level 5 — Transferables, MessageChannel, and Zero-Copy Handoff

**Capability:** Name the current transferable types, pass them correctly, understand ownership/neutering, and wire direct worker-to-worker channels with MessageChannel.

**Concepts in this level's cluster:** `Transferable` objects; the transfer list; ownership semantics and neutering; `MessageChannel`/`MessagePort` for worker-to-worker pipes.

### Teaching

Cloning a 64MB `ArrayBuffer` costs real time because structured clone must read every byte from one heap and write it into another — a `memcpy`, paid twice (out and back). **Transfer** replaces that copy with something closer to handing over a car key: you don't fabricate a second car, you pass ownership of the one that exists. The giver can no longer drive it.

Mechanically: `postMessage`'s second argument is the **transfer list** — an array of transferable objects that appear somewhere inside the message. Objects in the list are moved, not cloned; everything else in the same message is cloned as normal, so a single call can mix cloned metadata with a transferred buffer:

```js
worker.postMessage({ meta: 'info', buffer }, [buffer]);
```

The browser re-points the internal memory reference from sender's heap to receiver's heap without touching a single data byte — transfer time is a function of the *number of objects* transferred, not their size, so a 256MB buffer transfers in roughly the same wall-clock time as a 1KB one. The price: the sender's object is **detached** ("neutered" in older terminology) *immediately* after `postMessage` returns, before the event loop has even delivered the message. `buf.byteLength` becomes `0`, `buf.detached` (ES2024, universally supported since 2024) becomes `true`, and any read/write through a typed-array view over it returns `0` or silently no-ops rather than throwing.

**Current transferable types** (verify MDN for the authoritative, growing list): `ArrayBuffer` (the foundational case, reliable everywhere including Node/Deno/Bun), `MessagePort`, `ImageBitmap`, `OffscreenCanvas`, `ReadableStream`/`WritableStream`/`TransformStream` (Safari support is historically partial — verify before shipping), and media types like `AudioData`/`VideoFrame` (narrower support). `SharedArrayBuffer` is explicitly **not** transferable — transfer implies exclusive ownership, and shared buffers are designed for concurrent access; that's Level 9's separate mechanism. Typed arrays and `DataView` are *views*, not themselves transferable — you transfer the underlying `.buffer`:

```js
const floats = new Float32Array(1_000_000);
worker.postMessage({ data: floats }, [floats.buffer]); // transfers the buffer
// floats.buffer.byteLength === 0 now; floats.length === 0 too
```

ES2024 also added `ArrayBuffer.prototype.transfer()` for in-process ownership transfer without a worker at all — useful for sealing buffers before handing them to untrusted code.

**`MessageChannel`** creates a pair of entangled `MessagePort`s (`port1`, `port2`) — anything posted to one arrives at the other. Ports are dormant until `port.start()` is called explicitly, or implicitly by assigning `onmessage` (using `addEventListener('message', ...)` instead requires the manual `start()` call — a classic silent-failure trap). Because `MessagePort` is itself transferable, you can hand one port to worker A and the other to worker B, and thereafter they talk **directly** — the main thread is no longer a required hop and pays zero ongoing dispatch cost for that channel. This is how you escape the default main-thread-as-hub topology (main → worker A → main → worker B) for genuinely peer-to-peer worker communication.

**Prove it:** Re-run the Level 4 large-payload benchmark using a transferred `ArrayBuffer` instead of a cloned one; show transfer time stays near-constant across sizes where clone time grew linearly, and confirm the sender's `byteLength` drops to `0` immediately. Then wire two workers together via `MessageChannel` so worker A generates data and sends it straight to worker B without the main thread relaying it.

---

## Level 6 — When Offloading Helps vs. Hurts

**Capability:** Own an honest, measured cost model; know the main-thread yielding alternatives; correctly classify latency-bound vs. throughput-bound work.

**Concepts in this level's cluster:** the decision calculus; yielding on the main thread as a competing strategy; worker startup cost; latency-bound vs throughput-bound; what NOT to put in a worker.

### Teaching

The prep-cook analogy: hiring a prep cook only helps if the prep work is substantial *and* the shouting-through-the-pass overhead doesn't exceed the time saved. If prep takes 2 seconds and coordination takes 3, you've made the kitchen slower. Workers are exactly this: the round-trip (spawn or dispatch, serialize, compute, serialize back, receive) has a **fixed cost regardless of task size**, and the worker only wins when compute time is large relative to that fixed cost.

**Three taxes, always paid:**

1. **Startup tax (one-time per worker):** fetching/parsing the script, initializing an isolated JS context, allocating a heap, registering with the OS scheduler — typically single-digit to tens of milliseconds on modern desktop hardware, worse on low-end mobile. There is no "warm" fast path for spinning up a new worker; a long-lived pool (Level 8) is how you amortize this.

2. **Serialization tax (per message):** the structured-clone cost from Level 4, blocking the *sending* thread before the worker ever sees the data. Rough empirical shape: ~1,000 keys is sub-millisecond, ~10,000 keys is a few milliseconds, ~100,000 keys can be 30–60ms — all before the worker has done anything.

3. **Thread-scheduling tax (ongoing):** real hardware parallelism requires actual free cores; two threads can still contend for cache lines and memory bandwidth, and on a single-core or heavily loaded device your "parallel" worker may just queue behind other work.

**The competing strategy is cooperative yielding on the main thread** — breaking a long computation into chunks small enough to fit under the long-task threshold (a common heuristic: keep each chunk under 50ms, or yield every ~5ms of elapsed work), returning control to the event loop between chunks so input and paint get a turn. The modern toolkit: `scheduler.yield()` (resumes at the *front* of the task queue — the clean, correct choice, well-supported in Chromium, verify Firefox/Safari status), `scheduler.postTask(fn, {priority})` (explicit `'user-blocking'`/`'user-visible'`/`'background'` priorities, Chrome 115+), `requestIdleCallback` (genuinely deferrable background work only, unreliable latency, no Safari support without a polyfill as of this writing), and `navigator.scheduling.isInputPending()` (poll mid-loop whether to bail early — Chromium-only, API placement may shift).

**Latency-bound vs. throughput-bound is the key classification.** Throughput-bound work (image encoding, hashing, large-scale JSON diffing) is bottlenecked on raw CPU time — a worker can genuinely run this in parallel with everything else, and it wins if compute dominates serialization. Latency-bound work (responding to a click, reading a form field, anything that must produce visible output fast) is hurt by workers, because message round-trips *add* latency on top of an already-tight budget, and DOM access is impossible there regardless.

**The procedure:** profile first (find the actual long task in DevTools Performance, don't guess); classify the work (does it touch the DOM — if yes, stop, it can't go in a worker; is the output payload large — estimate its clone cost; is it genuinely parallelizable or sequential-with-frequent-main-thread-decisions); estimate serialization cost explicitly with `structuredClone()` + `performance.now()` on both the input and expected output; try yielding first if the task is sequential; only then benchmark the actual worker overhead (startup + serialization + compute + round-trip) and compare it honestly to current main-thread blocking time — the worker only wins if round-trip time is less than current blocking time **and** the user can meaningfully interact during the worker's compute window; finally, document the decision with numbers so it isn't re-litigated later without data.

**Three worked verdicts illustrate the rubric:**
- *Worker wins:* a 4K image histogram (~180ms compute, binary input transferable at near-zero cost, tiny output) — compute vastly exceeds overhead, no DOM dependency, true parallelism achieved.
- *Yielding wins:* sorting 5,000 report objects for display (~3ms sort, but ~8–15ms just to clone the objects to a worker) — serialization alone costs more than the entire computation, and DOM rendering is unavoidably main-thread anyway; chunk the render loop with `scheduler.yield()` instead.
- *Worker loses:* diffing two ~2MB JSON snapshots (~40ms compute, but ~90–120ms just to clone both states to the worker) — total wall-clock with a worker is 3–4× the synchronous cost; the fix isn't a worker, it's redesigning the data flow (keep worker-resident state and send only deltas, or restructure the transport as binary diffs).

**Prove it:** Produce a written decision rubric (table or flowchart) and back it with three measured cases of your own — one clear worker win, one clear yield win, one worker loss due to serialization — each verdict justified by actual numbers, not intuition.

---

## Level 7 — Comlink-Style RPC Ergonomics

**Capability:** Explain the raw postMessage ergonomic problem, use Comlink's core API from memory, and name exactly where the RPC illusion leaks.

**Concepts in this level's cluster:** the raw `postMessage` ergonomics problem; RPC via ES Proxy; Comlink's `expose`/`wrap`/`proxy`/`transfer`; custom transfer handlers; leaky-abstraction caveats.

### Teaching

A raw postMessage exchange forces you to reinvent RPC by hand every time: assign a monotonic ID to each call, store `{resolve, reject}` in a `Map` keyed by that ID, dispatch on the worker side through a growing `switch` on a `method` string, and correlate the reply back to the right Promise. It works, but it's boilerplate you write on every project, and it multiplies fast the moment you need callbacks or stateful class instances.

**Comlink** (Google Chrome Labs) removes the ceremony with ES `Proxy`. `Comlink.expose(value, endpoint?)` installs a listener on the worker's endpoint (defaulting to `self`) that dispatches incoming calls against `value` (a plain object, class, function, or instance). `Comlink.wrap(endpoint)` on the caller side returns a `Proxy` whose every property access and method call is silently turned into a tagged postMessage round-trip returning a `Promise`. Concretely, `await proxy.compress(buffer)` triggers: a `get` trap on `"compress"` returning another callable Proxy; calling it triggers the `apply` trap, which serializes `{id, path: ["compress"], args: [buffer]}` and posts it; the worker's Comlink runtime looks up `"compress"` on the exposed object, calls it, posts back `{id, result}`; the main-thread Promise resolves. **Every single operation is a full round-trip — no caching, no batching.** `proxy.a.b.c` is three separate round-trips, not one.

Because functions aren't structured-cloneable (Level 4), you cannot hand a plain callback into a worker method — `Comlink.proxy(fn)` solves this by creating its own internal `MessageChannel`, exposing your function on one port, and sending the other port across. The receiver gets a *live proxy back to your function*, and calling it triggers another round-trip in the opposite direction. The cost: every `proxy()`-wrapped callback keeps its `MessageChannel` alive until explicitly released — forgetting to release it, especially inside a loop or interval, is the most common Comlink memory leak.

`Comlink.transfer(value, [transferables])` is how you force zero-copy handoff (Level 5) through the RPC layer — Comlink does **not** auto-detect transferables inside your arguments, so a bare `ArrayBuffer` argument gets fully cloned unless you wrap it:

```js
await api.process(Comlink.transfer(bigBuffer, [bigBuffer]));
// bigBuffer.byteLength === 0 immediately after
```

For types that are neither cloneable nor natively transferable, `Comlink.transferHandlers.set(name, {canHandle, serialize, deserialize})` registers a custom marshaling strategy — both sides must register the identical handler before any message using it is sent. Comlink's own built-in `proxy` mechanism is itself just an entry in this same registry.

Finally, `proxy[Comlink.releaseProxy]()` sends an explicit cleanup message and closes the underlying port, letting both ends be garbage-collected — do this explicitly; relying on `WeakRef`-based auto-release (which some Comlink versions attempt) is not a production guarantee.

**Where the leaks show through** (the pitfalls that matter most): every property access is its own round-trip, so `await proxy.config.timeout` then `.retries` then `.host` is three trips — design your worker API to return aggregated objects from single calls instead; you can't destructure a proxy synchronously (`const {sum} = api; await sum(...)` throws, because `sum` is itself a Proxy, not a function — call through the proxy directly); everything is a `Promise` even for operations that are trivially synchronous inside the worker; and high-frequency callbacks (a tight per-iteration progress report) will visibly destroy throughput, because each invocation is a full postMessage round-trip — fine for a 60fps progress bar, catastrophic for a per-iteration inner-loop callback (use return values or shared memory, Level 9, for that case instead).

**Prove it:** Replace a hand-rolled switchboard worker (type-string dispatch, manual ID correlation) with a Comlink-wrapped API so the main thread calls `await api.method(args)` directly. Include one call that passes a callback via `Comlink.proxy` and one that forces a transferable with `Comlink.transfer`. Then write one paragraph naming the two places you personally hit the abstraction leaking through.

---

## Level 8 — Worker Pools and Task Scheduling

**Capability:** Explain why a pool beats one-worker or worker-per-task, size a pool from `navigator.hardwareConcurrency`, and implement queueing, backpressure, cancellation, and error propagation correctly.

**Concepts in this level's cluster:** why a pool; `navigator.hardwareConcurrency`; fixed pool + task queue; dispatch strategies; backpressure and cancellation; transferable-aware payloads; head-of-line blocking.

### Teaching

A restaurant doesn't hire a new cook per order (worker-per-task wastes startup cost every single time) or run the whole kitchen through one cook (a single persistent worker serializes everything, forfeiting parallelism). It staffs a **fixed number of cooks** sized to real capacity, posts orders on a board, and each cook grabs the next ticket the instant they're free. That's a **worker pool**: N long-lived workers plus a task queue, amortizing the ~tens-of-milliseconds startup cost across the pool's entire lifetime rather than paying it per task.

`navigator.hardwareConcurrency` reports the number of logical processors the browser is willing to expose, available both on the main thread and inside workers (via `WorkerNavigator`). Two caveats matter: browsers may deliberately under-report for privacy/safety (Safari on Apple Silicon has historically halved the real count), so treat it as a *recommendation*, never a hard ceiling; and it can theoretically be `0`/`undefined` in unusual embeddings, so always guard: `Math.max(1, navigator.hardwareConcurrency ?? 1)`. A common production pattern also caps the top end — `Math.min(hardwareConcurrency, 8)` — since spinning up 32 threads on a high-end workstation wastes memory without proportional throughput gain for typical browser workloads.

**The pool's `run(payload, transferables?)` method always returns a Promise.** If a worker is idle, dispatch immediately; otherwise push a deferred `{payload, resolve, reject, signal}` object onto a FIFO queue. When any worker finishes, pull the front of the queue and dispatch to that now-idle worker. This is structurally identical to a thread pool in any language — the novelty here is just expressing it with Promises instead of OS primitives.

**Dispatch strategies:** round-robin (simple, ignores actual load, fine for uniform task durations) versus least-busy/shortest-queue (route to whichever worker has fewest in-flight tasks — matters for heterogeneous task durations; in a simple one-task-per-worker pool this degenerates to "find any idle worker," which the queue already handles). For most real pools, a single global queue with any-idle-worker dispatch is correct and simplest.

**Backpressure** is the signal back to callers that the queue is too deep. Without it, a fast producer fills the queue unboundedly, holding memory for tasks whose results may already be irrelevant by the time they'd run. Options range from a hard `maxQueueSize` cap that rejects new submissions immediately, to exposing a live `queueDepth` property callers can check, to an ergonomic `await pool.drain()` that resolves once the queue empties (more natural for batch-processing scenarios than for UI-triggered work).

**Cancellation** should be cooperative, not destructive. `AbortSignal` is itself transferable in modern browsers, meaning it can ride along in a `postMessage` without being cloned, so a dispatched worker can check `signal.aborted` between computation steps and bail early rather than finishing work nobody wants. For tasks still sitting in the queue, cancellation is even simpler: on `abort`, splice the task out and reject its Promise immediately without ever touching a worker. **Never use `worker.terminate()` for per-task cancellation** — it's a sledgehammer that kills the worker's process entirely and shrinks the pool permanently; reserve `terminate()` for full pool shutdown (or, if a runaway task truly must be killed mid-flight, terminate that one worker and immediately spawn a fresh replacement to keep pool size constant).

**Error propagation** needs an explicit protocol, because a worker's uncaught exception surfaces as `worker.onerror` on the main-thread side with no automatic link back to which in-flight task caused it. The standard fix: have the worker itself post back `{type: 'error', message, stack}` for caught errors (matched by task ID like a normal result), *and* store an `activeTaskId` on each pool slot so the `onerror` handler for genuinely uncaught exceptions can still look up and reject the right pending Promise, clear the slot, and return the worker to the idle pool rather than leaving that Promise hanging forever.

**Head-of-line blocking:** because each worker executes its tasks sequentially, one 10-second task ahead of ninety-nine 1-millisecond tasks starves all of them on that worker. Mitigations: size the pool so other workers can absorb the fast tasks while one is occupied; decompose genuinely long tasks into incrementally-postable chunks; or route different task classes ("heavy" vs. "light") to separate pools entirely so one class can never starve the other.

**Prove it:** Build a reusable `WorkerPool` class that self-sizes to `hardwareConcurrency`, accepts tasks returning Promises, distributes them, surfaces per-task errors without killing the pool, and supports `AbortSignal` cancellation. Measure throughput scaling from 1 worker up to `hardwareConcurrency` workers on a CPU-bound task (e.g. repeated Fibonacci) and confirm the scaling curve approaches linear before flattening at the hardware ceiling.

---

## Level 9 — Shared Memory: SharedArrayBuffer, Atomics, and Cross-Origin Isolation

**Capability:** Explain why `SharedArrayBuffer` requires cross-origin isolation, use `Atomics` correctly for lock-free and blocking coordination, and know exactly when the complexity is worth it.

**Concepts in this level's cluster:** `SharedArrayBuffer`; the `Atomics` API; data races and torn reads; `Atomics.wait`/`notify`; cross-origin isolation as prerequisite; COOP + COEP; `self.crossOriginIsolated`; when shared memory is worth the complexity.

### Teaching

Everything so far has been message-passing: each side gets its own private copy, so there's no shared state to corrupt — safety essentially by construction. `SharedArrayBuffer` breaks that model on purpose: it's one region of raw bytes, and both the main thread and a worker hold a *live reference to the same memory*. No copy on send, no copy on receive — a write in one thread is instantly visible in the other, with no intermediary. Think of it as two people editing the same Google Doc simultaneously rather than mailing each other separate copies: extremely efficient for high-frequency coordination, but now both parties can try to touch the same word at once, and without a coordination discipline the result is garbage.

**Why it was disabled and how it came back.** In January 2018, the Spectre/Meltdown disclosures showed that `SharedArrayBuffer` plus a worker incrementing a counter in a tight loop makes a near-perfect high-resolution timer — an attacker can use that timer alongside speculative-execution side channels to leak cross-origin memory. Browsers pulled `SharedArrayBuffer` from every origin immediately. It came back gated behind **cross-origin isolation**: a browser-enforced guarantee that your page's browsing context group contains *only* same-origin documents you trust, so there's no cross-origin secret nearby to exfiltrate even if the timing side-channel exists. Two response headers create this state:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

**COOP** (`same-origin`) puts your document in its own browsing-context group, severing `window.opener` links to cross-origin poppers. **COEP** (`require-corp`) blocks any cross-origin subresource that hasn't explicitly opted in via `Cross-Origin-Resource-Policy` (CORP) or CORS — meaning fonts, images, scripts, and iframes from third parties that predate these headers will simply fail to load. An alternative COEP value, `credentialless`, relaxes this for no-cors loads (images/media) at the cost of stripping cookies from those requests — useful for embedding third-party assets that will never add CORP headers, useless for anything needing credentials. Only when **both** headers are correctly set does `self.crossOriginIsolated` return `true` in both window and worker scopes, unlocking `SharedArrayBuffer` construction and restoring full-precision `performance.now()`. This is a hard deployment gate, not a code-level toggle: if your CDN or reverse proxy can't set these headers, the entire shared-memory design is blocked before you write a line of code — verify the deployment environment first.

**The correctness price is data races.** Plain typed-array reads/writes carry no formal memory-ordering guarantee — a 64-bit write may decompose into two bus transactions, and a concurrent read between them yields a **torn read**: a value assembled from bytes written by two different in-progress writes, something no thread ever actually stored. `SharedArrayBuffer` is sent via `postMessage` *without* a transfer list (both sides end up referencing the same memory — never put a `SharedArrayBuffer` in the transfer list; it has no single owner to transfer, and most browsers throw `DataCloneError` if you try).

`Atomics` is the entire defense. `Atomics.load`/`.store` give sequentially-consistent single-value reads/writes with acquire/release semantics; `Atomics.add`/`.sub`/`.and`/`.or`/`.xor` give atomic read-modify-write; `Atomics.compareExchange` gives lock-free compare-and-swap, the foundation of lock-free algorithms; `Atomics.wait(view, index, value[, timeout])` **blocks the calling thread** until the watched slot changes — modeled directly on Linux futexes — and critically **cannot be called on the main thread** (blocking the main thread would freeze the entire browser: input, rendering, everything); `Atomics.waitAsync` is the non-blocking, Promise-returning variant safe to call anywhere, including the main thread, and became broadly available across major browsers in late 2025; `Atomics.notify(view, index, count)` wakes threads parked in `wait`/`waitAsync` on that index, and is a silent no-op if nothing is currently waiting there.

The JavaScript memory model is formally **sequentially consistent for data-race-free programs (SC-DRF)**: if every shared access goes through `Atomics`, the whole execution behaves as if there's one global interleaving order you can reason about normally. The instant you introduce even one unsynchronized shared access, the spec gives *no* guarantees about what any thread observes — you cannot mix plain array access and `Atomics` on the same shared index from different threads and expect coherent behavior. Pick the atomic discipline for any genuinely shared, genuinely written-to slot and never deviate.

The classic coordination pattern (a "handshake"): producer writes the actual data first with `Atomics.store`, *then* writes a state/flag value last and calls `Atomics.notify` — write-data-then-flag is a publish barrier, ensuring the consumer never observes the flag flip before the data it protects is actually there. The consumer calls `wait`/`waitAsync` with the flag's *current* expected value; if the producer already flipped it before the consumer reached `wait`, the wait call sees a mismatch and returns immediately rather than parking forever (this "notify-before-wait" ordering is what prevents a lost wakeup).

**Cross-origin isolation has real deployment fallout** beyond just the two headers: every third-party subresource under `require-corp` must add `Cross-Origin-Resource-Policy` or CORS headers, or it silently fails to load — auditing and possibly negotiating with CDNs and analytics vendors becomes real engineering work.

**When is this worth it?** Multi-threaded WebAssembly (Wasm threads share memory internally via `SharedArrayBuffer` and require cross-origin isolation to function at all), audio ring buffers, and genuinely high-frequency real-time simulations where message-passing latency is unacceptable. For nearly everything else — one-shot transformations, infrequent updates, moderate data volumes — plain `postMessage` (with transferables where the data is large and binary) is simpler, safer, and often just as fast; shared memory only wins when coordination frequency or data volume genuinely dwarfs the complexity cost.

**Prove it:** Stand up a cross-origin-isolated local page (confirm `self.crossOriginIsolated === true`), create a `SharedArrayBuffer`, share it with a dedicated worker, coordinate access with `Atomics` including a full `wait`/`notify` handshake, and write up one concrete data race you had to defend against and exactly how `Atomics` closed the hole.

---

## Level 10 — Architecting the Multi-Context App

**Capability:** Command the full worker taxonomy, place every workload in the correct execution context, defend each boundary against the cost model, and own debugging and graceful degradation end-to-end.

**Concepts in this level's cluster:** the full worker taxonomy; dedicated vs shared vs service workers vs worklets; `OffscreenCanvas`; composing pools + RPC + transferables + shared memory; debugging across contexts; graceful degradation.

### Teaching

A busy professional kitchen has one pass — the single point where finished plates leave for the dining room — and specialized stations feeding it: prep, grill, pastry, each with its own schedule, communicating only through tickets and finished handoffs, never shouting raw ingredients across the room. Your app's **main thread** is the pass: it alone touches the DOM and responds to input, and every millisecond it spends elsewhere costs the user. Every other context — dedicated workers, shared workers, service workers, worklets, OffscreenCanvas render loops — is a station that exists purely to keep the pass clear. By this level the question isn't "should I use a worker" — it's *which context is correct for this specific workload, what does the handoff cost, and can I defend the choice?*

**The full taxonomy, precisely:**

**Dedicated workers** (`new Worker(url)`) — one-to-one with the page that spawned them, own event loop, own `DedicatedWorkerGlobalScope`, no DOM. This is everything you built in Levels 2–8: the general-purpose compute-offload tool.

**Shared workers** (`new SharedWorker(url)`) — any same-origin page constructing a `SharedWorker` with the same URL gets a handle to the *same* running instance. Connections arrive through the `onconnect` event, each yielding a fresh `MessagePort` (remember: `port.start()` is required when assigning `onmessage` as a property is skipped in favor of `addEventListener`). State outlives any single tab — close the last connected tab and the shared worker is eventually torn down; open a new one and it reconnects to the same instance. This is the right tool for cross-tab coordination (a shared cache, a live cursor registry, a shared WebSocket) — never for raw compute offload, since it isn't one-to-one with any page. Support has had real historical gaps, notably in Safari and some mobile browsers — verify current status before depending on it.

**Service workers** (`navigator.serviceWorker.register(url)`) — emphatically **not** a compute tool. A service worker is a network proxy sitting between your app and the network: it intercepts `fetch`, manages the Cache API, enables offline support and push notifications. It has a strict lifecycle (install → activate → fetch) fully controlled by the browser, can be terminated at any idle moment, and must never be assumed to hold in-memory state between activations — persist anything that matters to IndexedDB or Cache Storage. Treating a service worker as a background compute thread is the single most common architectural error in this space.

**Worklets** are tiny, tightly-sandboxed contexts that hook into a specific rendering-pipeline stage; you don't `postMessage` to them freely and the browser fully controls their lifecycle. **Audio Worklet** (`AudioContext.audioWorklet.addModule`) runs sample-level DSP on the real-time audio rendering thread — your `process()` method receives/returns `Float32Array` buffers, must never allocate or block, and communicates real-time parameters via `AudioParam` (thread-safe, sample-accurate) rather than `postMessage`, reserving the worklet's `port` for non-real-time configuration only. **Paint Worklet** (`CSS.paintWorklet.addModule`, CSS Houdini) implements custom `background-image`-style painting via `registerPaint`, runs during the paint phase with a `PaintRenderingContext2D`, is synchronous-only with no DOM access — production-viable in Chromium, spotty elsewhere. **Animation Worklet** and **Layout Worklet** are timeline-synced and custom-layout respectively, both still largely experimental — treat as progressive enhancement only.

**OffscreenCanvas** is not a worker type — it's a transferable rendering surface usable inside any worker. Two paths to one: construct directly in a worker (`new OffscreenCanvas(w, h)`), or detach an on-page `<canvas>` via `canvas.transferControlToOffscreen()` and transfer the result into a worker. Once transferred, **the main thread permanently loses direct rendering access to that canvas** — all draws must happen in the worker, which can freely use `requestAnimationFrame` (available in workers specifically for this purpose), 2D, WebGL, or WebGPU contexts. WebGL/WebGL2 in OffscreenCanvas has been broadly available since March 2023; the 2D context has strong Chrome/Firefox support with Safari lagging — check current tables and feature-detect via `'transferControlToOffscreen' in HTMLCanvasElement.prototype`.

**The cost model composes across the whole system**, and by this level you should read it fluently: Main→Dedicated Worker via clone is O(data size) per call; via transfer is O(1) but the sender loses the reference; SharedArrayBuffer reads/writes are O(1) always but demand Atomics discipline and the cross-origin isolation deployment gate; Main→Service Worker is network-path latency with no direct compute channel; Main→Paint Worklet is a single CSS custom-property value per paint; Main→Audio Worklet is lock-free `AudioParam` plus an occasional `MessageChannel` config message; Main→OffscreenCanvas Worker pays a one-time transfer, then renders off-thread indefinitely. The architectural principle underlying all of it: **minimize message frequency, maximize work per message.** A worker that gets one message, computes for 200ms, and replies once is a clean win; a worker exchanging a message every animation frame to do 1ms of work each time is pure overhead.

**The design procedure:** enumerate every workload the app performs, specifically (not "handle rendering" but "cluster 10,000 markers on pan/zoom"); classify each on compute duration versus data-crossing cost — short-compute-small-data stays on the main thread (with scheduling APIs if needed), long-compute-small-data is a dedicated worker, long-compute-large-binary-data is a worker plus transferables, high-frequency-shared-binary-with-real-coordination-needs is SharedArrayBuffer plus Atomics (only if cross-origin isolation is achievable in your deployment), cross-tab-shared-state is a shared worker, network/offline/push is a service worker, per-frame rendering is OffscreenCanvas in a worker, per-repaint CSS effects are a Paint Worklet, real-time audio is an Audio Worklet; draw the contexts as boxes and label every arrow between them with payload shape, size, and frequency; apply the cost model to each high-frequency arrow and eliminate or batch any that don't pay for themselves; flag every SharedArrayBuffer dependency as a deployment prerequisite and verify it's actually achievable before writing code; design an explicit degradation path for every context (feature-detect at the call site, define a real fallback, and actually test it — a silently blank canvas is worse than a slightly janky one); and finally write it all up as an **Architecture Decision Record**: workload, chosen context, rejected alternatives with reasons, cost justification, degradation plan.

A worked example thread runs through: a collaborative map annotation tool routes marker clustering to a dedicated worker pool (40ms compute justifies the near-zero transfer cost of a Float32Array of positions), rendering to OffscreenCanvas in a worker (frees ~8ms/frame on the main thread, with cluster centroids piped directly from the clustering worker to the render worker over a MessageChannel, bypassing main entirely), cross-tab cursor sync to a shared worker (needs a single authoritative connection registry that BroadcastChannel alone can't provide — with BroadcastChannel as the degradation path if SharedWorker is unavailable), tile caching to a service worker (the textbook use case: network proxy plus Cache API, explicitly *not* holding in-memory state between activations), audio pings to an Audio Worklet (real-time, allocation-free, `AudioParam`-driven), and selection styling to a Paint Worklet (with a static-CSS-class fallback for browsers lacking Houdini support).

**Debugging across contexts** requires deliberate infrastructure, because the standard console/breakpoint experience is scoped to one context at a time. In Chrome DevTools, each dedicated and shared worker gets its own debugger target under Sources → Workers, fully steppable; service workers live under Application → Service Workers; audio worklets attach as their own Sources target. Ensure your bundler (Vite, webpack, esbuild) emits source maps for worker *entry points specifically* — a worker bundle without maps means debugging minified code with zero context. Adopt a `traceId` convention: generate a correlation ID at the call site, echo it back in every response, and you can grep console output across every context boundary to reconstruct a full causal chain. In the Performance panel, `postMessage` sends and receives appear as tasks on their respective thread lanes — large serialization tasks mean your payload needs transferables or shared memory; large gaps between dispatch and handler execution mean a flooded queue or a busy worker event loop. Never `console.log` inside an Audio Worklet's `process()` in production — it allocates and can cause audible glitches; validate DSP math as a pure function in isolation first.

**Graceful degradation follows one repeating pattern:** feature-detect at the call site (not at module load), define a fallback that's worse but not broken, test the fallback path explicitly during development (temporarily deleting `Worker`/`SharedWorker`/`transferControlToOffscreen` in a dev build is a legitimate way to force the path — never ship that deletion), and never degrade silently in a way that confuses the user. Concrete mappings: no `Worker` → synchronous main-thread execution chunked with `requestIdleCallback`/`scheduler.postTask`; no `SharedWorker` → `BroadcastChannel` pub/sub, losing the authoritative registry; no OffscreenCanvas transfer → main-thread canvas render loop; no `AudioWorklet` → pre-generated `AudioBuffer` playback; no `CSS.paintWorklet` → static CSS class; missing COOP/COEP → no `SharedArrayBuffer`, redesign around transferables; failed service-worker registration → app works online-only, cache misses gracefully.

**Prove it:** Produce a full Architecture Decision Record for a non-trivial app of your choosing. For every workload, name the execution context, justify it explicitly against the serialization/coordination cost model from Levels 4–5 and 9, name the rejected alternatives and why they lost, and include both a debugging plan (how you'll trace issues across the specific contexts you chose) and a degradation plan (what happens, concretely, when each required feature is unavailable). Write it as something you'd defend line-by-line to a skeptical staff engineer.

---

## Glossary

**Animation Worklet** — CSS Houdini worklet running scroll-linked/procedural animation logic near the compositor thread. Still a working draft with limited support; verify before production use.

**ArrayBuffer** — Fixed-length raw binary buffer with no direct read/write methods of its own; accessed via typed-array views or `DataView`. A core transferable type.

**Atomics** — Built-in object providing atomic read-modify-write operations over `SharedArrayBuffer`-backed typed arrays, preventing torn reads across threads.

**Atomics.wait / Atomics.notify** — Paired blocking synchronization: `wait` parks the calling thread until a watched value changes (forbidden on the main thread); `notify` wakes threads parked on that value. `Atomics.waitAsync` is the non-blocking, main-thread-safe variant.

**AudioWorklet** — Worklet replacing `ScriptProcessorNode` for real-time audio DSP on the dedicated audio rendering thread; registered via `audioContext.audioWorklet.addModule(url)`.

**Backpressure** — Flow control that signals a producer to slow down when a consumer (e.g. a worker pool's queue) can't keep up.

**Blocking** — Any operation occupying the single JS thread, preventing input handling and rendering from proceeding.

**Call stack** — The structure tracking active function execution; while non-empty, the event loop cannot yield to rendering or input.

**Comlink** — A thin RPC layer (Google Chrome Labs) over `postMessage`, using ES Proxies so remote worker calls read like local async method calls.

**Comlink.expose / wrap / proxy / transfer / releaseProxy** — `expose` publishes an object from inside a worker; `wrap` returns the calling-side Proxy; `proxy(fn)` lets a callback cross the boundary as a live remote handle; `transfer(value, list)` forces zero-copy handoff through Comlink; `releaseProxy` explicitly tears down the underlying channel.

**Concurrency vs. Parallelism** — Concurrency: multiple tasks interleaved on one thread (the event loop). Parallelism: tasks genuinely executing simultaneously on separate cores (what workers provide).

**COOP / COEP / CORP** — HTTP response headers gating cross-origin isolation. COOP (`Cross-Origin-Opener-Policy: same-origin`) isolates the browsing-context group. COEP (`Cross-Origin-Embedder-Policy: require-corp` or `credentialless`) blocks non-opted-in cross-origin subresources. CORP (`Cross-Origin-Resource-Policy`) is set on a *resource* to permit that embedding.

**crossOriginIsolated** — `self.crossOriginIsolated`, `true` only when both COOP and COEP are correctly set; gates `SharedArrayBuffer` and full-precision timers.

**Data Race** — Concurrent access to the same memory by multiple threads, with at least one write, unsynchronized by Atomics — undefined behavior, can produce torn reads.

**DataCloneError** — `DOMException` thrown synchronously when structured clone hits a non-cloneable value (function, DOM node, Symbol, WeakMap/Set, etc.).

**Dedicated Worker / DedicatedWorkerGlobalScope** — A `Worker` tied to a single creating page; its global scope (`self`), analogous to `window` but with no DOM.

**Detached / Neutered Buffer** — A transferable object after its ownership has moved away; `byteLength` becomes 0, further access throws or no-ops.

**ES Proxy** — Built-in object intercepting fundamental operations (get/set/apply/etc.) via handler traps; the mechanism underlying Comlink's remote-call illusion.

**Event Loop** — The runtime's core scheduling cycle: dequeue a task, run to completion (no preemption), flush microtasks, maybe render, repeat.

**Feature Detection** — Checking whether an API exists (`typeof Worker !== 'undefined'`, `self.crossOriginIsolated`) before using it, enabling graceful fallback.

**Frame Budget** — Time available per display refresh for all rendering work; ~16.7ms at 60Hz, tighter at 120Hz; a practical JS-only budget is smaller still.

**Graceful Degradation** — Designing a feature to work fully where supported and fall back to a lesser-but-functional path elsewhere.

**Head-of-Line Blocking** — One slow task occupying a worker delays all subsequent queued tasks behind it.

**ImageBitmap** — A transferable, decoded, GPU-ready bitmap created via `createImageBitmap(source)`.

**importScripts** — Synchronous script loader available only in classic (non-module) workers; unavailable in module workers, which use `import` instead.

**isInputPending** — `navigator.scheduling.isInputPending()`; lets a running loop poll whether to yield early for pending user input.

**Main Thread** — The single JS execution thread handling script, DOM events, layout, and paint for a browser tab.

**Memory Ordering** — Rules governing when one thread's writes become visible to another's reads; `Atomics` enforces sequential-consistency guarantees that plain access does not.

**MessageChannel / MessagePort** — `MessageChannel` creates a pair of entangled `MessagePort`s; each port exposes `postMessage`/`onmessage` and is itself transferable, enabling direct context-to-context pipes.

**Module Worker** — `new Worker(url, {type: 'module'})`; supports ES `import`/`export`; cannot use `importScripts`.

**navigator.hardwareConcurrency** — Reported logical core count, used to size worker pools; may be under-reported for privacy; always guard against 0/undefined.

**OffscreenCanvas** — A canvas usable off the main thread inside a worker; obtained via direct construction or `canvas.transferControlToOffscreen()`.

**onmessage** — Event handler firing on message receipt on `Worker`, worker global scope, or `MessagePort`.

**Paint Worklet** — CSS Houdini worklet (`CSS.paintWorklet.addModule`) implementing custom `background-image`-style painting via `registerPaint`.

**postMessage** — The core cross-context send API; serializes via structured clone unless items are listed in the optional transfer list.

**requestIdleCallback** — Schedules a callback for browser idle time; a deferral tool, not a parallelism tool; not universally supported.

**Round-Trip Latency** — Total elapsed time from `postMessage` send to reply receipt, including two serialization passes.

**RPC over postMessage** — Layering request/response correlation (IDs, dispatch, Promise resolution) on top of raw `postMessage`; what Comlink automates.

**scheduler.postTask / scheduler.yield** — Modern main-thread scheduling APIs: `postTask` runs a callback at an explicit priority; `yield` cooperatively yields and resumes at the front of the queue.

**Serialization Cost** — CPU time and allocation required to structured-clone a value across a thread boundary; scales with size/complexity; the reason transferables and shared memory exist.

**Service Worker** — A network-proxy worker intercepting `fetch`, backing offline/cache/push; not a compute tool; has a strict install/activate/fetch lifecycle and may be terminated between activations.

**self** — The implicit global inside any worker, equivalent in role to `window` but without any DOM APIs.

**Shared Worker** — A worker instance shared across all same-origin connecting pages/tabs, reached via `onconnect`-issued `MessagePort`s; for cross-tab shared state, not compute offload.

**SharedArrayBuffer** — A buffer whose memory is genuinely shared (not copied) across threads; requires cross-origin isolation; cannot be transferred, only shared by reference.

**structured clone algorithm** — The HTML-spec deep-copy procedure underlying `postMessage`, `structuredClone()`, and IndexedDB storage; handles cycles and many built-ins, cannot handle functions/DOM nodes/Symbols.

**Task Queue** — The event loop's source of work items; long tasks in the queue delay everything behind them.

**torn read** — A shared-memory read observing a partially-written, never-actually-stored value, from unsynchronized concurrent access.

**transfer list / transferable objects** — The second `postMessage` argument naming objects to move (not copy); current examples: `ArrayBuffer`, `MessagePort`, `ImageBitmap`, `OffscreenCanvas`, several stream types, some media types — check MDN for the current list.

**transferControlToOffscreen** — `HTMLCanvasElement` method detaching an on-page canvas's rendering control into a transferable `OffscreenCanvas`; the main thread permanently loses direct draw access afterward.

**typed array** — Family of structured views (`Uint8Array`, `Float32Array`, etc.) over an `ArrayBuffer`; the buffer transfers, the view itself does not.

**WebAssembly threads** — Multi-threaded Wasm execution sharing memory via `SharedArrayBuffer`, backed on the web by Workers, requiring cross-origin isolation.

**Worker constructor** — `new Worker(url, options)`; `options` includes `type: "module"|"classic"`, `credentials`, and `name` (useful for DevTools labeling).

**worker pool** — A fixed, reusable set of long-lived workers amortizing startup cost across many tasks via a shared queue, typically sized near `hardwareConcurrency`.

**Worklet** — A lightweight, browser-lifecycle-controlled execution context hooking into a specific rendering-pipeline stage (audio, paint, animation, layout); not general-purpose, cannot be freely messaged like a worker.

**zero-copy transfer** — Moving ownership of underlying memory between threads without copying bytes; transfer time is effectively O(1) in size rather than O(n).
