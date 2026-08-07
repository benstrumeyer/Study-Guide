# SharedArrayBuffer + Atomics

> SharedArrayBuffer lets multiple Web Workers share the same memory region simultaneously — turning the browser into a genuine multi-threaded runtime — while Atomics provides the thread-safe operations that make shared memory safe to use.

## Intuition

Imagine a whiteboard in the middle of a conference room. Normally, each Worker gets its own **photocopy** of the data (that's `postMessage` with structured clone — safe, but slow for big datasets). `SharedArrayBuffer` is the whiteboard itself: every worker in the room reads and writes the *same surface* at the same time.

The problem with a shared whiteboard: two people writing to the same spot at once produces gibberish. **Atomics** is the rule that says "pick up the marker, make your change, put it down — as one uninterruptible step." Without Atomics, two workers adding to the same counter could both read `5`, both compute `6`, and both write `6` — losing one increment entirely. That's a **data race**.

## What's actually happening

**SharedArrayBuffer (SAB)** is a fixed-length raw byte buffer that can be transferred to any Worker — but unlike a regular `ArrayBuffer` transfer (which *moves* ownership), an SAB is truly shared: the main thread and every worker hold a live view into the same physical memory.

Workers map **typed array views** (`Int32Array`, `Float64Array`, etc.) over the SAB to read and write typed values. Because the memory is shared, writes from one thread are immediately visible to all others — which is both the power and the hazard.

**Atomics** provides three guarantees that fix the hazard:
1. **Atomicity** — `Atomics.add(arr, i, n)` reads, adds, and writes as a single CPU-level instruction; no thread can observe an intermediate state.
2. **Sequential consistency** — Atomics operations are ordered; they form a global "happens-before" chain that prevents the CPU and compiler from reordering them past each other.
3. **Wait/notify** — `Atomics.wait` (Workers only) and `Atomics.notify` provide a low-overhead mutex/semaphore for coordinating threads.

**COOP + COEP headers** — After the Spectre CPU vulnerability (2018), browsers disabled `SharedArrayBuffer` entirely: a high-resolution timer + shared memory is a reliable side-channel attack. It was re-enabled (2020) only for pages in a **cross-origin isolated** context, which requires two HTTP response headers:
- `Cross-Origin-Opener-Policy: same-origin` — prevents the page from being embedded in an attacker's opener frame.
- `Cross-Origin-Embedder-Policy: require-corp` — blocks all sub-resources that don't explicitly opt in to being embedded (`Cross-Origin-Resource-Policy: cross-origin`).

The `crossOriginIsolated` property (`true`/`false`) tells you whether the page meets the bar. In this PoC, `typeof SharedArrayBuffer !== 'undefined'` is the runtime check.

## Walkthrough

The demo computes the sum of 10 million integers two ways, so you can compare the real wall-clock difference.

**COOP/COEP badge.** On mount, the PoC checks `typeof SharedArrayBuffer`. If the dev server doesn't serve the isolation headers, you see a red badge; all the parallel controls are effectively disabled. If headers are present, you see a green badge and can proceed.

**Serial run.** Clicking "Run Serial" allocates a `SharedArrayBuffer` (even for the serial path — so both runs use identical data), fills it with `1`s, and sums it on the main thread with a plain `for` loop. Crucially, this **blocks the main thread** for the entire duration — the UI cannot respond to input or repaint. The amber warning appears after the run completes. This is the baseline: it shows exactly why offloading to Workers matters for CPU-heavy work.

**Parallel run.** Clicking "Run Parallel" creates the same SAB, then spawns `N` Workers (1 / 2 / 4 / 8 — pick from the dropdown). Each Worker receives:
- `dataBuffer` — the shared SAB with the input data
- `progressBuffer` — a second SAB used as a progress counter array
- `start` / `end` — its slice of the array
- `workerId` — its slot index in the progress array

Each Worker iterates its slice, accumulates a local `sum`, and every 50,000 items calls `Atomics.add(progressArr, 1 + workerId, 50000)` to record progress. The main thread runs a `requestAnimationFrame` loop that calls `Atomics.load` on each slot and sums them to drive the progress bar width — this is live, zero-copy polling with no message overhead.

When a Worker finishes, it `postMessage`s its partial sum back. The main thread collects all partial sums and reduces them. The final total always equals 10,000,000 (one per integer) — easy to verify.

**Speedup display.** After both runs complete, the PoC shows the exact speedup ratio (`serial ms / parallel ms`). With 4 real hardware threads and a large enough array to amortize worker-creation cost, you typically see 2–3× on a 4-core laptop.

**Teardown.** On unmount, all Workers are `terminate()`d, the `rAF` loop is cancelled, and the Worker blob URL is `revoked` to release memory.

## Tools

- **`SharedArrayBuffer`** — zero-copy shared memory between threads; reach for it when the data is large enough that `postMessage` copy cost dominates.
- **`Atomics`** (`add`, `load`, `store`, `wait`, `notify`) — thread-safe operations on typed arrays over a SAB; the only safe way to mutate shared memory from multiple threads.
- **`crossOriginIsolated`** — boolean property on `window` and `WorkerGlobalScope`; the runtime guard before allocating a SAB.
- **`Worker` + blob URL** — inline worker code via `URL.createObjectURL(new Blob([src]))` so the PoC needs no extra file; always `URL.revokeObjectURL` on teardown.
- **`requestAnimationFrame`** — main-thread polling loop at 60fps; call `Atomics.load` here to read shared progress without blocking.
- **`performance.now()`** — high-resolution wall-clock timer; use it to measure both the serial and parallel runs for an apples-to-apples comparison.
- **DevTools → Performance tab** — record the serial run and you will see a long yellow "Long Task" block on the main-thread flame chart; the parallel run shows a nearly-empty main thread with Worker activity on separate rows.
- **DevTools → Application → Service Workers** — when debugging COOP/COEP issues, check whether a Service Worker is intercepting fetch and stripping the required headers; a "bypass for network" checkbox lets you verify.
- **DevTools → Console** — `console.log(crossOriginIsolated)` is the fastest check that headers are applied correctly.
- **`chrome://flags/#enable-experimental-web-platform-features`** — useful for testing SAB on localhost without headers during early development.
