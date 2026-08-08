# When Offloading Helps vs. Hurts
> **The judgment rung**: Workers are not free — learn when chunking on the main thread beats spawning a thread entirely.

**Tier:** Intermediate  ·  **Lesson handle:** Produce a written decision rubric and back it with three worked cases — one where the worker clearly wins, one where main-thread yielding wins, and one where the worker loses to serialization overhead — each with measurements justifying the verdict.

---

## Intuition

Picture a restaurant kitchen. The head chef (the main thread) is responsible for every dish that goes out — plating, finishing sauces, and handing plates to servers. When the kitchen is slammed, the solution is sometimes to hire a prep cook in a back room who handles all the chopping and mise en place. The head chef shouts an order through the pass-through window, the prep cook works independently, then passes the prepped ingredients back.

That sounds efficient — until you realize that if the "prep" takes two seconds and the shouting-and-passing takes three seconds, you've made things slower. The prep cook only helps when the prep work is both substantial enough to justify the coordination overhead and truly parallelizable (the prep cook doesn't need to constantly check with the head chef while working).

Web Workers are exactly the prep cook. The round-trip coordination — spawning the worker, serializing the message, the worker executing, serializing the result back, the main thread receiving it — has a real cost. That cost is fixed whether the task takes 1ms or 1000ms. The worker wins only when the task's compute time is large relative to that overhead. When it is not, you have paid real money for a slower, more complex kitchen.

This lesson is about building the habit of measuring before deciding, and knowing which categories of work almost never justify the move off-thread.

---

## What's actually happening

### The true cost model

When you offload a task to a worker, you pay three distinct taxes:

**1. Worker startup tax (one-time)**

Spawning a new `Worker` instance involves: fetching and parsing the worker script, initializing an isolated V8 context, allocating a fresh heap, and registering the thread with the OS scheduler. On modern hardware this typically runs somewhere in the range of a few milliseconds to tens of milliseconds depending on script size, browser, and device class. On a low-end Android phone it can be much longer. Worker pools (covered in L08) amortize this cost by reusing long-lived workers, but cold starts are real.

**2. Serialization/deserialization tax (per message)**

Every message through `postMessage` is structured-cloned unless you use transferables (L05). Structured clone is not free. The cost scales with the size and complexity of the payload. Empirical measurements show that an object with around 1,000 keys serializes in sub-millisecond time, 10,000 keys costs roughly 2–3ms, and 100,000 keys can cost 30–60ms — all on the main thread, because serialization happens on the calling side before the worker thread ever sees the data. That blocking serialize-on-main-thread cost is the subtle killer: you were trying to unblock the main thread, but deserialization is measured in blocking milliseconds first.

**3. Thread scheduling tax (ongoing)**

The OS scheduler has opinions about when each thread actually runs. Two threads running concurrently can still experience contention for CPU cores, L2/L3 cache lines, and memory bandwidth. On a single-core device or a heavily loaded system, your worker thread may simply queue behind other threads. True parallelism requires hardware parallelism.

### The competing alternative: cooperative yielding on the main thread

The main thread is single-threaded, but it is not a monolith. The browser's event loop processes a queue of tasks. Every time a task completes, the browser has an opportunity to handle input events, run animations, and re-render. If you can break a long computation into chunks small enough that each chunk fits in a single task (a common heuristic is keeping tasks under 50ms to stay below the "long task" threshold), you get responsive UI without touching a worker.

The modern scheduling toolkit for doing this:

**`scheduler.yield()`** — Yields execution back to the event loop and reschedules the continuation as a task at the front of the queue (not the back, which is the trap of `setTimeout(fn, 0)`). This is the cleanest modern API for cooperative multitasking on the main thread. As of 2025–2026, it has broad support in Chromium-based browsers; check caniuse for current Firefox/Safari status before relying on it in production.

**`scheduler.postTask(callback, { priority })`** — Schedules a callback with an explicit priority (`'user-blocking'`, `'user-visible'`, or `'background'`). Useful when you have multiple categories of work competing for the main thread and want coarse control over their ordering. Landed in Chrome 115; browser support is not universal — always check current tables.

**`requestIdleCallback(callback)`** — Schedules work during idle periods, giving the callback a `deadline` object with `timeRemaining()`. Good for genuinely deferrable background work but notoriously hard to reason about latency — the browser may not become idle for a long time under load. Not available in all browsers (check for the Safari situation at time of writing); common pattern is to fall back to `setTimeout`.

**`navigator.scheduling.isInputPending()`** — A lower-level primitive that lets a running task poll "has the user interacted while I've been running?" Useful inside a custom yielding loop. Note: the spec is in flux — the API may move to `window.scheduler`; verify current placement in MDN before use.

The key insight: for work that is CPU-bound but also **sequential** (each chunk depends on the previous result), cooperative yielding on the main thread can be the right call. Workers add value when work is genuinely **parallel** — when the worker can run independently for a long time without needing to coordinate with the main thread on every step.

### Latency-bound vs. throughput-bound work

This distinction matters:

- **Throughput-bound work** (image encoding, hash computation, WASM simulation, JSON diff over a large tree): the bottleneck is raw CPU time. Here workers can genuinely run in parallel with main-thread animation and input handling, and the win is real if compute dominates serialization.

- **Latency-bound work** (responding to a user click, reading a form value, DOM manipulation, anything that must produce visible output quickly): latency is the thing that matters, and round-trip message passing to a worker *adds* latency. You cannot do DOM reads or writes in a worker, so anything that requires immediate DOM access belongs on the main thread, period.

### Memory cost

Each Worker instance maintains its own heap. For a typical non-trivial worker script, this can mean several megabytes of resident memory per worker instance. On mobile devices with 2–4GB total RAM shared across many tabs and processes, spawning many workers can cause pressure that hurts more than the off-thread compute helps. This is one of the reasons the worker-pool pattern (L08) caps the number of concurrent workers, typically at `navigator.hardwareConcurrency - 1` or fewer.

---

## The workflow (copy this)

Use this procedure any time you are tempted to move a task off the main thread.

**Step 1 — Profile first.**

Before writing a single `new Worker()`, measure what you actually have. Open Chrome DevTools Performance panel, record a trace while performing the interaction that feels slow, and find the long tasks. Note: the flame chart shows you the call tree inside each task; look for the deepest, widest synchronous call.

```js
// Quick measurement idiom
const t0 = performance.now();
doTheThing();
const t1 = performance.now();
console.log(`task took ${(t1 - t0).toFixed(2)}ms`);
```

**Step 2 — Classify the work.**

Ask three questions:
1. Does this work touch the DOM or any main-thread-only API? If yes, it cannot go in a worker — stop here.
2. Does this work produce results that must be returned to the main thread as a large payload? If yes, estimate the serialization cost (see Step 3).
3. Is this work genuinely parallelizable, or is it sequential with many small decision points that require main-thread state?

**Step 3 — Estimate serialization cost.**

Before building a worker, measure what it would cost to serialize the input and output. Use `performance.now()` around a `structuredClone()` call (the same algorithm `postMessage` uses):

```js
const t0 = performance.now();
const cloned = structuredClone(payload);
const t1 = performance.now();
console.log(`clone cost: ${(t1 - t0).toFixed(2)}ms`);
```

Do this for both the input (data going to the worker) and the expected output (data coming back). If the round-trip clone cost is within an order of magnitude of your task's compute time, a worker will not help and may hurt.

**Step 4 — Try yielding first.**

If the task is sequential and long, try chunking it with `scheduler.yield()` before reaching for a worker:

```js
async function processInChunks(items) {
  const results = [];
  for (let i = 0; i < items.length; i++) {
    results.push(expensiveTransform(items[i]));

    // Yield every N items to let the browser breathe
    if (i % 50 === 0) {
      await scheduler.yield(); // or: await new Promise(r => setTimeout(r, 0))
    }
  }
  return results;
}
```

Measure INP (Interaction to Next Paint) before and after. If it's now acceptable, ship this — you have saved the complexity of a worker.

**Step 5 — If yielding is not enough, benchmark the worker overhead.**

Write the simplest possible worker version of your task. Measure:
- Worker startup time (time from `new Worker(...)` to the first `onmessage` being callable)
- Message serialization time (Step 3 above)
- Worker compute time
- Total round-trip time from `postMessage` to result `onmessage`

Compare total round-trip time to your current main-thread blocking time. The worker only wins if: **round-trip < blocking time** AND **the main thread is meaningfully unblocked during the worker's compute phase** (i.e., the user can interact during that window).

**Step 6 — Decide and document.**

Record which path you chose and why, with numbers. This protects future engineers from re-litigating the decision without data.

```mermaid
flowchart TD
    A["Profile the task"] --> B{"Touches DOM or<br/>main-thread-only API?"}
    B -->|Yes| C["Main thread — no offload possible"]
    B -->|No| D{"Compute time<br/>vs serialization cost?"}
    D -->|"Serialization >> compute"| E["Keep on main thread,<br/>redesign the data flow"]
    D -->|"Similar"| F{"Sequential and chunkable?"}
    F -->|Yes| G["Yield with scheduler.yield()"]
    F -->|No| H["Measure worker round-trip anyway"]
    D -->|"Compute >> serialization"| I{"Round-trip time <<br/>current blocking time?"}
    I -->|Yes| J["Offload to a worker"]
    I -->|No| E
```

*The rubric table below is the same decision, worked as questions instead of a flow — use whichever reads faster for the case at hand.*

---

## Produce the artifact

Below are three worked cases. For each, a measurement setup is described, a verdict is given, and the reasoning is made explicit. Use these as a template for your own decisions.

---

### Case 1: Image histogram computation — Worker wins

**Setup:** A photo editing app computes a color histogram over a 4000×3000 pixel image (48MB of raw RGBA data). The operation iterates over every pixel and accumulates counts into 256 buckets per channel — roughly 12 million iterations.

**Measurements:**

```js
// Measure compute time on main thread
const t0 = performance.now();
const histogram = computeHistogram(imageData.data); // imageData.data is a Uint8ClampedArray
console.log(`compute: ${(performance.now() - t0).toFixed(1)}ms`); 
// Typical result: ~180ms on a mid-range desktop

// Measure transfer cost (using transferable — the ArrayBuffer underneath)
// Since we're transferring ownership, serialization cost is near-zero
// postMessage([imageData.data.buffer], [imageData.data.buffer]) — O(1) transfer
```

**Result payload:** The histogram output is an array of 768 integers (3 channels × 256 buckets) — trivially small to serialize back.

**Verdict: Worker wins.**

Reasoning: The compute is ~180ms — more than enough to freeze the UI and hurt INP. The input is a large binary ArrayBuffer that can be transferred (not cloned) in near-zero time. The output is tiny. The work has no DOM dependency. The worker runs in true parallel: the user can pan, zoom, and adjust other controls while the histogram computes.

The worker setup:

```js
// main.js
const worker = new Worker('histogram-worker.js');

function computeHistogramOffThread(imageData) {
  return new Promise((resolve) => {
    const buffer = imageData.data.buffer;
    worker.onmessage = (e) => resolve(e.data.histogram);
    // Transfer the buffer — zero-copy handoff from L05
    worker.postMessage({ buffer, width: imageData.width, height: imageData.height }, [buffer]);
  });
}

// histogram-worker.js
self.onmessage = ({ data }) => {
  const pixels = new Uint8ClampedArray(data.buffer);
  const histogram = new Array(256 * 3).fill(0);
  for (let i = 0; i < pixels.length; i += 4) {
    histogram[pixels[i]]++;           // R
    histogram[256 + pixels[i+1]]++;   // G
    histogram[512 + pixels[i+2]]++;   // B
  }
  self.postMessage({ histogram });
};
```

**Rubric confirmation:** compute (180ms) >> serialization overhead (sub-millisecond via transfer). Parallelism is real — no DOM needed. Worker wins clearly.

---

### Case 2: Sorting a list for display — Main-thread yielding wins

**Setup:** A dashboard renders a list of 5,000 report items. On each filter change, the list must be re-sorted and the DOM must be re-rendered with the new order.

**Measurements:**

```js
const t0 = performance.now();
items.sort((a, b) => b.revenue - a.revenue);
console.log(`sort: ${(performance.now() - t0).toFixed(2)}ms`);
// Typical result: ~3ms for 5,000 objects
```

**Serialization estimate:**

```js
const t0 = performance.now();
structuredClone(items); // 5,000 objects with ~10 fields each
console.log(`clone: ${(performance.now() - t0).toFixed(1)}ms`);
// Typical result: ~8–15ms for 5,000 moderately complex objects
```

**Verdict: Main thread wins. No offloading needed.**

Reasoning: The sort itself is ~3ms — below the 50ms long-task threshold and unlikely to cause perceptible jank on its own. The serialization of 5,000 objects to send to a worker costs more than the sort does. Even if you solved that with transferables (which you can't here — objects are not binary buffers), you still need to get the sorted data back to the main thread to actually render it into the DOM. The DOM mutation is unavoidable on the main thread.

The right answer is to do nothing, or — if you are also doing expensive DOM diffing — to break the DOM update loop into chunks with `scheduler.yield()`:

```js
async function renderSortedList(sortedItems, listEl) {
  listEl.innerHTML = '';
  for (let i = 0; i < sortedItems.length; i++) {
    listEl.appendChild(createRow(sortedItems[i]));
    // Yield every 100 rows so input events can fire between batches
    if (i % 100 === 0 && i > 0) {
      await scheduler.yield();
    }
  }
}
```

**Rubric confirmation:** compute (3ms) << serialization overhead (8–15ms). DOM mutation required on main thread. Yielding addresses the real problem (chunked DOM writes) without the worker overhead.

---

### Case 3: Streaming JSON diff — Worker loses to serialization

**Setup:** A developer tools panel receives a WebSocket stream of JSON state snapshots from a server and needs to diff each snapshot against the previous one to highlight changes. Each snapshot is a large nested object (approximately 50,000 keys, ~2MB when stringified).

**Measurements:**

```js
// Compute: deep diff of two large objects
const t0 = performance.now();
const diff = deepDiff(prevState, nextState);
console.log(`diff compute: ${(performance.now() - t0).toFixed(1)}ms`);
// Typical result: ~40ms

// Serialization estimate for sending prevState + nextState to worker
const t0s = performance.now();
structuredClone(prevState);
structuredClone(nextState);
console.log(`clone both states: ${(performance.now() - t0s).toFixed(1)}ms`);
// Typical result: ~90–120ms total (each ~45–60ms)
```

**Verdict: Worker loses.**

Reasoning: The compute time (~40ms) is real and approaches the long-task threshold, which makes it tempting to offload. But the total clone cost to send both states to the worker (~90–120ms) is more than double the compute cost. You would spend 90–120ms blocking the main thread to serialize, wait ~40ms for the worker to compute, then spend another few milliseconds receiving the diff back — for a total wall-clock time that is 3–4x longer than just running the diff synchronously.

There is no binary representation to use transferables here. The objects are plain JavaScript with nested structures and string keys.

The better paths:

1. **Maintain a persistent worker with state.** Instead of sending both full states every time, keep the previous state in the worker's memory. On each update, only send the delta/patch — a fraction of the size. This requires the worker to be long-lived and stateful rather than stateless.

2. **Restructure the data.** If the snapshots are expressed as binary diffs at the transport layer (e.g., JSON Patch RFC 6902, or MessagePack), the serialization cost drops dramatically.

3. **Yield on the main thread.** If the diff algorithm can be structured as an iterator that processes one subtree at a time, yield between subtrees and keep the task under 50ms each iteration.

```js
// Option 3: iterative diff with yielding
async function* diffIterator(prev, next) {
  for (const key of Object.keys(next)) {
    if (!shallowEqual(prev[key], next[key])) {
      yield { key, prev: prev[key], next: next[key] };
    }
    // yield to the event loop periodically
    if (shouldYield()) await scheduler.yield();
  }
}
```

**Rubric confirmation:** compute (40ms) < serialization overhead (90–120ms). Worker loses. Redesign the data flow first; only then reconsider offloading.

---

### The decision rubric (fill this in for your own tasks)

| Question | Worker-favorable answer | Yield-favorable answer | Do nothing |
|---|---|---|---|
| How long does the compute take on the main thread? | >50ms reliably | 10–50ms | <10ms |
| Can input data be transferred (not cloned)? | Yes — ArrayBuffer, etc. | No | N/A |
| Serialization cost vs. compute cost | Compute >> serialization | Similar | Serialization >> compute |
| Does the task need DOM access? | No | Sometimes (but yield covers it) | Yes |
| Is the task sequential or parallelizable? | Parallelizable | Sequential but chunkable | Sequential and small |
| How often is this task invoked? | Infrequently enough that startup amortizes | Frequently | Very frequently, tiny payload |
| Worker startup already paid? (pool exists) | Yes | N/A | N/A |

**Scoring:** If you get mostly "worker-favorable" answers, offload. If you get mostly "yield-favorable," use cooperative yielding. If you get "do nothing" or a mix dominated by serialization cost, keep it on the main thread and optimize the algorithm instead.

---

## Pitfalls

**Pitfall 1 — Measuring compute but not serialization.**

The most common mistake. You profile the task, see it takes 80ms, and immediately reach for a worker. You forget to measure what it costs to send the data. Always run `structuredClone(payload)` with `performance.now()` before writing any worker code. (Remember: even if you use `postMessage` which doesn't call `structuredClone` by name, the same algorithm runs under the hood, with the same cost.)

*Fix:* Make serialization cost measurement a mandatory step in your decision process. It belongs in your profiling notes before you write any worker scaffolding.

**Pitfall 2 — Paying startup cost on every task.**

Creating a `new Worker(...)` inline every time you need to do a task pays the startup cost (script fetch, parse, context initialization) for each invocation. For tasks that are triggered by user interaction, this can mean tens of milliseconds of hidden overhead on every click.

*Fix:* Instantiate the worker once (at module load time or on first use) and keep it alive. For recurring workloads, use a worker pool (L08).

**Pitfall 3 — Treating the worker as synchronous.**

Because worker communication is async, inexperienced code often serializes calls: send task A, wait for response, send task B, wait for response. This wastes the worker's idle time and can make latency worse than the main-thread version.

*Fix:* Use a task queue with correlation IDs so multiple tasks can be in-flight simultaneously. Comlink (L07) and the worker pool pattern (L08) handle this for you.

**Pitfall 4 — Yielding but not actually chunking.**

Calling `scheduler.yield()` or `setTimeout(fn, 0)` once at the end of a 200ms synchronous function does nothing useful — the long task still runs for 200ms before the yield point is ever reached.

*Fix:* Yield at intervals *inside* the computation loop, not after it. A common heuristic: yield every 50 iterations, or check `performance.now()` inside the loop and yield whenever more than 5ms has elapsed since the last yield point.

```js
let lastYield = performance.now();

for (let i = 0; i < bigArray.length; i++) {
  processItem(bigArray[i]);
  if (performance.now() - lastYield > 5) {
    await scheduler.yield();
    lastYield = performance.now();
  }
}
```

**Pitfall 5 — Using `setTimeout(fn, 0)` as a yield when `scheduler.yield()` is available.**

`setTimeout(fn, 0)` puts the continuation at the *back* of the task queue. Any other queued tasks — including tasks from unrelated sources — will run first. Under load, this can mean your work resumes after a significant, unpredictable delay. `scheduler.yield()` puts the continuation at the *front* of the queue, resuming at the next scheduling opportunity without getting leapfrogged.

*Fix:* Use `scheduler.yield()` where available. Feature-detect and fall back:

```js
const yieldToMain = () =>
  typeof scheduler !== 'undefined' && 'yield' in scheduler
    ? scheduler.yield()
    : new Promise(resolve => setTimeout(resolve, 0));
```

**Pitfall 6 — Offloading DOM-bound work.**

Workers have no access to the DOM, `window`, `document`, or most browser APIs that require a browsing context. Attempting to access these throws immediately in worker scope. This is a hard constraint, not a configuration option.

*Fix:* Any code that reads or mutates the DOM cannot run in a worker. Separate pure computation (worker-eligible) from DOM interaction (main-thread-only). If the task mixes both, restructure it: compute in the worker, receive results on the main thread, apply DOM mutations there.

**Pitfall 7 — Ignoring mobile performance characteristics.**

Benchmarks on a high-end desktop can be deeply misleading. On a mid-range Android device, worker startup can be several times slower, serialization costs are higher (slower JavaScript engines), and memory pressure from multiple worker heaps may trigger GC pauses elsewhere.

*Fix:* Always profile on your actual target device profile — specifically the low-to-mid-range phones that make up a large fraction of real users. Chrome DevTools' CPU throttling (4x or 6x slowdown) is a useful approximation when you don't have the hardware.

---

## Terms used

- **Long task** — A task on the main thread that takes longer than 50ms, as defined by the Long Tasks API. Long tasks block rendering and input handling for their duration, degrading INP.

- **INP (Interaction to Next Paint)** — A Core Web Vital metric measuring the latency from user input to the next visual update. Long tasks on the main thread directly hurt INP.

- **Cooperative multitasking** — A programming model where long-running code voluntarily yields control back to the event loop at regular intervals, allowing the browser to handle input and rendering between chunks of work. The alternative to preemptive multitasking (which the OS does between OS threads).

- **`scheduler.yield()`** — A browser API that yields control to the event loop and re-schedules the continuation at the front of the task queue, preserving priority. Currently well-supported in Chromium-based browsers; check current tables for Firefox/Safari.

- **`scheduler.postTask()`** — A browser API for scheduling tasks with explicit priority levels (`'user-blocking'`, `'user-visible'`, `'background'`). Useful for controlling relative ordering of competing tasks on the main thread.

- **`requestIdleCallback()`** — A browser API that defers a callback to run during idle periods. Suitable for genuinely background work; unreliable for latency-sensitive tasks.

- **`navigator.scheduling.isInputPending()`** — An API that lets running code poll whether user input is waiting to be processed. Allows custom yielding loops that only yield when necessary. API placement may shift; verify in current MDN docs.

- **Startup tax** — The one-time cost of spawning a new Worker: fetching and parsing the script, allocating a heap, and initializing a new JavaScript context. Amortized to near-zero by long-lived (pooled) workers.

- **Serialization tax** — The per-message cost of structured-cloning data across the worker boundary. Scales with payload size and complexity. Paid on the main thread for outgoing messages.

- **Transferable** — An object (such as `ArrayBuffer`, `ImageBitmap`, `MessagePort`) whose ownership can be transferred to another context in near-constant time, bypassing the clone cost.

- **Latency-bound work** — Work where the constraint is how quickly a result appears to the user. Workers add round-trip latency; latency-bound work rarely benefits from offloading.

- **Throughput-bound work** — Work where the constraint is raw CPU time over a large input. True compute-heavy workloads with binary inputs are the primary use case for workers.

- **`structuredClone()`** — The standalone function (or the algorithm used internally by `postMessage`) that deep-clones a JavaScript value. Its cost is a reliable proxy for what `postMessage` will cost without transferables.

---

## Going deeper

The next natural step is measuring your own application. Take one real feature that has bothered you as "a bit slow," run the decision rubric above, and collect actual numbers for compute time and serialization cost. The act of measuring is more valuable than any heuristic.

For further reading:

- **MDN: Scheduler API** — Current documentation for `scheduler.postTask()` and `scheduler.yield()`, including browser compatibility tables you should check at the time you write production code.
- **web.dev: "Optimize long tasks"** — A well-maintained guide from the Chrome team covering yielding patterns, INP, and task decomposition.
- **web.dev: "Web worker overview"** — High-level overview covering the taxonomy of worker types and their tradeoffs.
- **WICG Scheduling APIs repository** — The living spec and discussion for `scheduler.yield()`, `isInputPending`, and related primitives. Useful for understanding what is stable vs. in-flux.

**Bridge to L07:** Once you have decided that a worker genuinely earns its keep, the next friction point is raw `postMessage` ergonomics. You end up writing correlation-ID bookkeeping, manually pairing requests to responses, and managing error propagation across the thread boundary. L07 (Comlink-Style RPC Ergonomics) shows how an RPC abstraction makes worker calls read like local async function calls — and teaches you exactly where that convenience costs you in ways that the benchmark will not show.
