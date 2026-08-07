# Starvation and Long Tasks

> Every freeze, jank spike, and starved health check is the same crime — one piece of work refusing to give the loop back — and this lesson teaches you to identify the culprit, measure the damage, and make it yield.

**Tier:** 8/10 - Starvation & Long Tasks | **Lesson handle:** `starvation-and-long-tasks`

## Intuition

Picture the loop as a single cashier serving a line. Rungs 1-7 taught you the seating chart: tasks in the main line, microtasks as sticky notes cleared between customers, rendering as an opportunity between customers, Node's phase carousel with nextTick stapled on top. Everything so far assumed each customer transacts briefly and leaves.

Starvation is what happens when someone doesn't leave.

There are exactly two ways to hog a single-threaded loop, and every real-world freeze is one of them:

1. **Hold the thread.** One synchronous callback runs too long. The loop can't do anything — not tasks, not microtasks, not rendering, not I/O — because the loop only acts *between* callbacks, and you never gave it a "between."
2. **Refill a high-priority queue.** You yield technically — your callback returns — but you enqueue new work into a queue that drains before the queue everyone else is waiting in. Recursive microtasks starve tasks and rendering in the browser. Recursive `process.nextTick` starves I/O in Node. The loop is spinning furiously and getting nowhere, like a cashier who keeps finding new sticky notes on the register and never calls the next customer.

The Handle for this rung: *starvation is always the same crime — a queue that refills itself before the loop can reach anyone else. Find who's cutting the line, make them yield.*

The second half of the rung is the repair kit: how to chop long work into slices, which yield primitive to pick, and how to *detect* stalls in production instead of waiting for users to complain.

## What's actually happening

### Starvation pattern 1: the synchronous hog

```js
button.addEventListener('click', () => {
  const rows = parseCsv(bigString);   // 900ms of pure CPU
  render(rows);
});
```

From Rung 1: run-to-completion. From Rung 5: rendering is an opportunity *between* tasks. So for 900ms there is no between — no clicks processed, no scroll, no paint, no rAF, no promise resolution from network responses that already arrived (their reaction microtasks can't run until the stack empties). The browser may show the "page unresponsive" dialog; the user sees a frozen tab.

The threshold that matters here is **50ms**. That number comes from the RAIL performance model and is baked into the browser's own instrumentation: any task longer than 50ms is a **long task**, flagged in the DevTools Performance panel with a red hatched triangle and reported to `PerformanceObserver` via the `longtask` entry type. Why 50? The RAIL model wants input handled within roughly 100ms of the user's action for the response to feel instant; if a task can run up to 50ms, then in the worst case an input event arrives the moment a task starts, waits ~50ms for it to finish, and still leaves ~50ms of budget to actually handle the input. Tasks under 50ms keep worst-case input latency inside the "feels instant" window; tasks over 50ms eat into it directly.

This is also the mechanic behind the Core Web Vitals responsiveness metric, **INP (Interaction to Next Paint)**: the elapsed time from a user interaction to the next frame that visually reflects it. A long task sitting between the input event and the paint inflates INP for every interaction unlucky enough to land during it.

### Starvation pattern 2: the self-refilling microtask queue

From Rung 3: the microtask checkpoint drains *to empty*, including microtasks queued by microtasks. That drain-to-empty rule is what makes promises predictable — and it is exactly the mechanism this pattern abuses:

```js
function again() {
  Promise.resolve().then(again);
}
again();
```

Each microtask enqueues its successor before the queue can empty. The checkpoint never completes. The loop never advances to the next task, never reaches a rendering opportunity. The stack is *empty* the whole time — this is not a stack overflow, and no single callback is long. Your profiler shows thousands of tiny microtasks instead of one big yellow block, which is why this pattern is sneakier than pattern 1. `queueMicrotask` in a loop with itself does the identical thing.

Contrast the task-queue version:

```js
function again() {
  setTimeout(again, 0);
}
again();
```

This is (comparatively) harmless: each iteration is a separate *task*, so between iterations the loop can run other tasks, drain microtasks, and take rendering opportunities. Priority is the whole difference. Tasks queue behind everyone; microtasks queue ahead of everyone. **Recursion in a queue that outranks yours is starvation; recursion in a queue at the back of the line is just a busy loop that shares.**

### Starvation pattern 3: recursive nextTick in Node

From Rung 7: the nextTick queue drains before even the microtask queue, between every callback. So this:

```js
function spin() {
  process.nextTick(spin);
}
spin();
```

starves *everything* — promises, timers, and crucially **I/O**: the loop can never reach the poll phase, so incoming socket data sits unread, an HTTP server stops accepting connections, and health-check endpoints time out while the process looks "alive." The Node docs themselves call this restriction out: nextTick recursion will prevent the loop from reaching the poll phase. Recursive `setImmediate` is the Node-side safe counterpart — each callback runs on a fresh check-phase pass, so timers and poll get their turns between iterations.

One subtlety worth knowing: a microtask-only spin in Node (`Promise.resolve().then(again)`) starves the phase carousel just as badly, because the microtask drain happens between callbacks *within* phases — the carousel can't advance while the drain never finishes.

### The decision: which yield primitive?

Once you've found the hog, the fix is always some form of *yield* — end this callback, schedule a continuation, let the loop breathe. The primitives differ in where the continuation lands:

| Primitive | Continuation runs... | Use when |
|---|---|---|
| `setTimeout(fn, 0)` | Back of the task queue (and nested timers get clamped to ~4ms after a few levels — Rung 2) | Portable, dumb, fine for coarse chunking |
| `MessageChannel` port post | Task queue, no nesting clamp | High-frequency chunking pre-`scheduler.yield` (this is the classic userland-scheduler trick) |
| `setImmediate` (Node) | Check phase, after poll | Chunking CPU work in Node without starving I/O |
| `requestAnimationFrame` | Just before the next rendering steps | Work that must land once per frame (visual updates) — NOT for general chunking; it's tied to frame rate and doesn't run in background tabs |
| `requestIdleCallback` | When the browser is idle, with a deadline | Truly deferrable work (analytics, prefetch, cache warm) |
| `scheduler.yield()` | Front of the line among same-priority continuations (Rung 9) | The modern answer where supported — preview here, full treatment next rung |

> **Common misconception:** "`await something` inside my loop yields to the browser." It does not — `await` schedules a *microtask* continuation (Rung 4), and microtasks run before the loop takes another task or renders. A loop that awaits an already-resolved promise each iteration is still starving rendering; it's pattern 2 wearing async syntax. To actually yield you must get your continuation into a **task** (or use `scheduler.yield()`): the classic idiom is `await new Promise(r => setTimeout(r, 0))`.

### The core technique: deadline-based slicing

Fixed batch sizes ("process 500 rows, then yield") are guesses — 500 rows might take 3ms on a desktop and 90ms on a low-end phone. The robust pattern slices by *time*:

```js
async function processAll(items) {
  let deadline = performance.now() + 40;   // stay under the 50ms line
  for (const item of items) {
    process(item);
    if (performance.now() >= deadline) {
      await new Promise(r => setTimeout(r, 0));  // a real task-queue yield
      deadline = performance.now() + 40;
    }
  }
}
```

Each slice runs as many items as fit in the budget, then genuinely yields (task, not microtask). Input events, rendering, and other tasks interleave between slices. The tradeoff is real and worth stating: total wall-clock time goes *up* — you're inserting queue waits — in exchange for responsiveness during the work. That trade is almost always correct on the main thread; when it isn't (the work is huge and truly CPU-bound), the answer is a worker thread, which is Rung 10's territory.

```mermaid
flowchart TD
    A[Loop stalls: input dead, frames frozen] --> B{Profile: one long block\nor thousands of tiny callbacks?}
    B -->|One long yellow block| C[Pattern 1: synchronous hog]
    B -->|Tiny callbacks, no gaps| D{Which queue refills?}
    D -->|Promise / queueMicrotask| E[Pattern 2: microtask spin]
    D -->|process.nextTick| F[Pattern 3: nextTick spin\nI/O + timers starved]
    C --> G{Is the work deferrable,\nper-frame, or urgent?}
    E --> H[Break the chain: move the\nrecursive step to a task\nsetTimeout / setImmediate / postTask]
    F --> H
    G -->|Urgent, chunkable| I[Deadline-based slicing\n+ task-queue yield]
    G -->|Per-frame visual| J[requestAnimationFrame]
    G -->|Deferrable| K[requestIdleCallback / background priority]
    G -->|Huge and CPU-bound| L[Off the loop: worker thread]
```

**The repair always follows the diagnosis: identify which of the three patterns you have, then route the work to a queue that can't cut the line.**

### Detection: how you find this in the wild

You will rarely see these patterns in a code review — they emerge from composition (a library queues microtasks, your code reacts, the reaction queues more). You find them with instruments:

**Browser, in the lab:** DevTools Performance panel. Record, interact, stop. Long tasks show red hatching in the main-thread track; click one and the bottom-up view names the functions inside it. A microtask spin shows as a dense wall of `Run microtasks` slivers with no `Task` boundaries or frame markers between them.

**Browser, in production:**

```js
new PerformanceObserver(list => {
  for (const entry of list.getEntries()) {
    report({ duration: entry.duration, start: entry.startTime });
  }
}).observe({ type: 'longtask', buffered: true });
```

Every task over 50ms fires an entry with its duration and a coarse attribution. This is how RUM (real-user-monitoring) tools compute metrics like Total Blocking Time in the field. The newer Long Animation Frames API (`long-animation-frame` entries) extends this with better attribution — script URLs and function names — where supported; check availability before relying on it.

**Node, in production:** two built-in gauges in `perf_hooks`:

```js
const { monitorEventLoopDelay, performance } = require('node:perf_hooks');

const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
// later, e.g. in a metrics tick:
metrics.gauge('loop_delay_p99_ms', h.percentiles.get(99) / 1e6);

const elu1 = performance.eventLoopUtilization();
// later:
const delta = performance.eventLoopUtilization(elu1);
metrics.gauge('loop_utilization', delta.utilization); // 0..1
```

`monitorEventLoopDelay` samples how *late* the loop's timers fire — a histogram of scheduling delay. Rising p99 means something is holding the loop. **Event-loop utilization (ELU)** is the complementary gauge: the fraction of time the loop spent active versus idle (parked in poll — Rung 6). Healthy I/O-bound services idle most of the time; ELU pinned near 1.0 means the loop has no slack, and latency cliffs are imminent even if CPU looks fine (one hot loop thread on a 16-core box reads as ~6% CPU). Loop delay tells you *someone is hogging*; ELU tells you *how close to saturation you are*.

### Backpressure is scheduling

The last conceptual piece: starvation isn't always a bug in a hot loop — sometimes it's *arrival rate exceeding service rate*. A Node stream producer that ignores `write()` returning `false` and keeps writing is starving the loop's ability to drain the destination; the memory balloons and the loop spends its life shoveling buffers. Respecting backpressure — pause on `false`, resume on `'drain'`, or just use `pipeline()` which does it for you — is a scheduling decision: you are yielding *production* until the consumer's queue has room. The same shape appears in the browser when a WebSocket firehose enqueues DOM updates faster than frames can render: batch per frame (coalesce updates, flush once in rAF) instead of per message. In both cases the fix is the rung's Handle again, inverted: don't let *your* queue refill faster than the loop can serve everyone else's.

```mermaid
sequenceDiagram
    participant U as User input
    participant L as Event loop
    participant W as Chunked work
    participant R as Rendering
    Note over L: Without slicing
    L->>W: task: process all 10k items (900ms)
    U--xL: click (queued, waiting...)
    R--xL: frame opportunity (skipped x54)
    W-->>L: done
    L->>U: click handled (900ms late)
    Note over L: With deadline slicing
    L->>W: slice 1 (~40ms), yield via task
    L->>R: frame painted
    U->>L: click
    L->>U: click handled (<50ms)
    L->>W: slice 2 (~40ms), yield
    L->>R: frame painted
```

**Slicing trades a little total throughput for the loop's ability to serve input and frames between slices — that trade is what "responsive" means.**

## The workflow (copy this)

When an app stalls or a Node service's latency spikes, run this sequence:

1. **Reproduce with instruments on.** Browser: DevTools Performance recording while triggering the stall. Node: confirm `monitorEventLoopDelay` p99 and ELU spike during the incident window (add them now if you don't have them — they're a few lines).
2. **Classify the pattern.** One long block in the profile → synchronous hog. A wall of microtask slivers with no task boundaries → microtask/nextTick spin. Neither, but delay grows over minutes → backpressure/arrival-rate problem.
3. **Name the queue.** For spins: is the refilling queue promises/`queueMicrotask` (drains before tasks and rendering) or `process.nextTick` (drains before even promises)? The fix is the same shape — move the recursive step down a priority tier — but you need to know which tier you're escaping.
4. **Pick the yield primitive by destination**, using the table above: general chunking → task-queue yield (`setTimeout(0)`, `MessageChannel`, or `scheduler.yield()` where available; `setImmediate` in Node); per-frame visual work → rAF; deferrable work → idle callback/background priority; too big for any of this → worker.
5. **Convert fixed batches to deadline slices.** Budget ~30-40ms per slice on the main thread (headroom under 50), re-check `performance.now()` against the deadline inside the loop, and make the yield a *task*, never a bare `await Promise.resolve()`.
6. **Verify with the same instruments.** The long-task entries should disappear (or drop under 50ms), frames should appear between slices in the profile, Node loop-delay p99 should return to single-digit milliseconds. If you didn't re-measure, you didn't fix it.
7. **Leave the detector in place.** The `longtask` observer or the `perf_hooks` gauges become permanent telemetry so the next regression pages you instead of your users.

## Produce the artifact

Build a one-file starvation lab, `starvation-lab.html`, and keep it — it makes every pattern in this lesson visible in under a minute.

Requirements:

1. A CSS animation that never stops *unless the main thread stalls* (a spinning square is perfect — hardware-accelerated `transform` animations can survive some stalls, so also include a JS-driven counter updated via `requestAnimationFrame`; the rAF counter is your honest stall meter).
2. Four buttons:
   - **Sync hog** — a `while` loop that spins for 2 seconds on `performance.now()`.
   - **Microtask spin** — the recursive `Promise.resolve().then` pattern, with a kill switch (a flag the recursion checks) so you can recover without killing the tab.
   - **Task spin** — the recursive `setTimeout(fn, 0)` pattern, same kill switch.
   - **Chunked work** — process a 5-million-iteration fake workload with deadline-based slicing at a 40ms budget.
3. A `PerformanceObserver` on `longtask` that appends each entry's duration to a visible log.
4. Predict before you click, then verify: sync hog freezes both animations and logs one giant long task. Microtask spin freezes the rAF counter (and likely the page) but logs *no* long task the way you might expect while it spins — observe what actually appears and explain it from the drain-to-empty rule. Task spin leaves the page responsive. Chunked work keeps the counter ticking and logs zero long tasks.

Then port the lab to Node: a script with an HTTP server on a port, plus the same four modes triggered by CLI flag; use `curl` in a second terminal as your "rAF counter." Add `monitorEventLoopDelay` and print p99 every second. Watch nextTick spin take the server off the air while the process runs at 100% CPU, and watch `setImmediate` spin leave it serving.

You're done when you can predict, for each of the eight modes across the two labs, (a) whether the UI/server stays responsive, (b) what the detector reports, and (c) which queue is the culprit — before running it.

## Pitfalls

- **Yielding into the wrong queue.** `await Promise.resolve()` between chunks feels like yielding but lands in the microtask queue — rendering and input still wait. The single most common "I chunked it but it still janks" bug. Yield into a *task*.
- **rAF as a general chunking primitive.** rAF is frame-locked (~16.7ms cadence at 60Hz at best) and throttled or paused in background tabs — your "background" job silently freezes when the tab is hidden. Use rAF only for work that must land with a frame.
- **Fixed batch sizes tuned on a dev machine.** Your M-series laptop does 500 items in 4ms; the median Android phone takes 60ms and janks. Slice by deadline, not count.
- **Confusing microtask starvation with stack overflow.** The microtask spin has a *flat* stack — no `RangeError` will save you. If you're waiting for an exception to break the loop, you'll wait forever.
- **Reading CPU% instead of loop metrics in Node.** A single starved loop thread on a many-core box shows a few percent total CPU while every request times out. `monitorEventLoopDelay` and ELU are the truth; CPU% is not.
- **Chunking work that should leave the thread entirely.** If the sliced version takes many seconds of foreground compute, you've built a responsive-but-slow experience. Past a point, the answer is a Worker (Rung 10), not finer slicing.
- **Forgetting Node's dual audience.** In a server, "rendering" doesn't exist but *I/O readiness* plays its role: the poll phase is what starves. A chunking strategy that only yields via `process.nextTick` or promises keeps poll starved exactly like microtask spin keeps paint starved.

## Terms used

- **Starvation** — a queue or pipeline stage never getting served because higher-priority work perpetually precedes it.
- **Long task** — a task occupying the main thread for more than 50ms; the browser's unit of "too long," surfaced via DevTools and the `longtask` performance entry.
- **RAIL** — Google's user-centric performance model (Response, Animation, Idle, Load); source of the ~100ms input-response budget that yields the 50ms task threshold.
- **INP (Interaction to Next Paint)** — Core Web Vitals responsiveness metric: time from user interaction to the next frame reflecting it.
- **Total Blocking Time (TBT)** — lab metric summing each long task's time beyond 50ms.
- **Deadline-based slicing** — chunking work by elapsed-time budget (checked via `performance.now()`) rather than item count.
- **Yield primitive** — any API used to end the current callback and schedule a continuation: `setTimeout`, `MessageChannel`, `setImmediate`, rAF, `requestIdleCallback`, `scheduler.yield()`.
- **`PerformanceObserver`** — browser API for subscribing to performance entries (`longtask`, `long-animation-frame`, etc.) in lab or field code.
- **`monitorEventLoopDelay`** — Node `perf_hooks` histogram of event-loop scheduling delay (how late timers fire).
- **Event-loop utilization (ELU)** — Node metric: fraction of time the loop is active vs idle in poll; near 1.0 means no slack.
- **Backpressure** — a consumer signaling a producer to slow down so queues don't grow unboundedly; in streams, `write()` returning `false` and the `'drain'` event.
- **Kill switch** — a checked flag that lets deliberately runaway demo code terminate; good lab hygiene.

## Going deeper

- WHATWG HTML spec, event loop processing model — the normative definition of the microtask checkpoint's drain-to-empty behavior that makes pattern 2 possible.
- Jake Archibald, "Tasks, microtasks, queues & schedules" — the canonical visual walkthrough; its animated demos include the microtask-starvation case.
- Node.js docs: "The Node.js Event Loop" guide and the `process.nextTick` section — includes the official warning about recursive nextTick starving the poll phase.
- web.dev: "Optimize long tasks" — Chrome team's current guidance on chunking and yielding, including the `scheduler.yield()` transition story (bridges directly into Rung 9).
- Node.js `perf_hooks` documentation — `monitorEventLoopDelay` and `performance.eventLoopUtilization()` reference.
- Long Animation Frames API explainer (web.dev / WICG) — the successor to `longtask` with real attribution.
- Node.js streams docs, "Backpressuring in Streams" — the full producer/consumer scheduling story sketched at the end of this lesson.

## Check yourself

1. Recursive `Promise.resolve().then(spin)` freezes a page but recursive `setTimeout(spin, 0)` doesn't. Explain the mechanical difference using the drain rules from Rungs 3 and 4.
2. Why is the long-task threshold 50ms and not, say, 200ms? Derive it from the input-response budget.
3. A teammate "fixed" jank by inserting `await Promise.resolve()` every 1000 iterations. The profiler still shows one giant task. Why, and what's the two-character-conceptual fix?
4. Your Node service shows 4% CPU but every request times out. Name the two `perf_hooks` gauges you'd check and what each one tells you that CPU% can't.
5. When is chunking the *wrong* fix for a long task, and what replaces it?

<details><summary>Answers</summary>

1. The microtask checkpoint drains to empty, including microtasks queued during the drain — so a microtask that re-queues itself makes the checkpoint infinite, and the loop never advances to the next task or a rendering opportunity. `setTimeout` enqueues a *task*: each iteration is a separate loop turn, so other tasks, microtask drains, and rendering interleave between iterations. Recursion above your victim's priority starves; recursion at the back of the line shares.
2. RAIL budgets ~100ms from user input to visible response for it to feel instant. Worst case, input arrives just as a task begins: it waits the full task duration, then needs handling time. Capping tasks at 50ms means even worst-case queuing leaves ~50ms to process the input inside the 100ms budget.
3. `await Promise.resolve()` resumes in a *microtask*, which runs before the loop takes another task or reaches a rendering opportunity — so the work never actually leaves the current task from the scheduler's perspective. Fix: yield into the task queue (`await new Promise(r => setTimeout(r, 0))`, a MessageChannel hop, or `scheduler.yield()`).
4. `monitorEventLoopDelay` — histogram of how late the loop fires timers; rising p99 means something holds the loop between turns. `eventLoopUtilization` — active-vs-idle fraction; near 1.0 means the loop has no idle slack. Both measure the single loop thread directly, whereas CPU% averages across all cores and hides one saturated thread.
5. When the total compute is so large that even a responsive sliced version takes many seconds in the foreground — slicing preserves responsiveness but not throughput. Move the work off the loop entirely (Web Worker / `worker_threads`) and post results back.

</details>

## TL;DR

- Two ways to starve a loop: hold the thread (one long synchronous callback), or refill a queue that outranks everyone else's (microtask spin, nextTick spin).
- A task over 50ms is a **long task**; the threshold derives from RAIL's ~100ms input-response budget and drives INP.
- Recursion priority rule: recursing in a higher-priority queue starves lower ones; recursing via the task queue (or `setImmediate`) shares the loop.
- `await Promise.resolve()` is NOT a yield — microtask continuations run before tasks and rendering. Yield into a task.
- Chunk by **deadline** (`performance.now()` against a ~40ms budget), not by fixed batch size.
- Pick yield primitives by destination: task queue for chunking, rAF only for per-frame visuals, idle callbacks for deferrable work, workers for genuinely heavy compute.
- Detect in browsers with DevTools long-task hatching (lab) and `PerformanceObserver` `longtask` (field).
- Detect in Node with `monitorEventLoopDelay` (how late) and event-loop utilization (how saturated) — never trust CPU% for a single-threaded loop.
- Backpressure is scheduling: pausing a producer (`write()` false / `'drain'`, per-frame coalescing) is yielding production so consumers' queues can drain.
- In Node, the poll phase is the "rendering" that starves — a starved loop means dead I/O, not just dropped frames.
