# The Event Loop & Schedulers — The Route Up

> Ten rungs from "why did my page freeze?" to designing the scheduling architecture of a latency-sensitive app. Each rung assumes only the rungs below it. Canon: the WHATWG HTML spec's event-loop processing model, Jake Archibald's "Tasks, microtasks, queues & schedules", and the libuv design docs — unified into one mental model that covers both browser and Node.

Rate yourself first in [rubric.md](./rubric.md), then start one rung below where you placed.

---

## Rung 1 — One Thread, One Loop

**Concepts:** JavaScript's single thread; the call stack; run-to-completion; blocking vs waiting; why an infinite loop freezes the page; the host (browser/Node) vs the engine (V8); the loop as "take a job, run it to completion, repeat".

**Handle:** *JavaScript is one chef in one kitchen — the event loop is the ticket rail he pulls orders from, one at a time, and he never abandons a dish halfway.*

Lesson: [L01 — One Thread, One Loop](./lessons/L01-one-thread-one-loop.md)

## Rung 2 — Tasks & the Task Queue

**Concepts:** What a task (macrotask) is; task queues and task sources (timers, DOM events, network, message events); `setTimeout`/`setInterval` semantics — delay as a minimum; one task per loop turn; why `setTimeout(fn, 0)` still waits for the current script to finish; timer clamping.

**Handle:** *`setTimeout(fn, 0)` doesn't mean "now" — it means "put a ticket at the back of the rail, stamped: not before 0ms from now."*

Lesson: [L02 — Tasks and the Task Queue](./lessons/L02-tasks-and-the-task-queue.md)

## Rung 3 — Microtasks & Promises

**Concepts:** The microtask queue; where promise reactions (`.then`/`.catch`/`.finally`) land; `queueMicrotask`; `MutationObserver`; the drain-to-empty rule (microtasks queued by microtasks run in the same drain); microtask checkpoints — after each callback, whenever the stack empties; why microtasks exist (consistency without yielding).

**Handle:** *Microtasks are the chef's sticky notes: before he even looks at the ticket rail again, he clears every sticky note — including the ones he writes while clearing them.*

Lesson: [L03 — Microtasks and Promises](./lessons/L03-microtasks-and-promises.md)

## Rung 4 — The Ordering Algorithm

**Concepts:** The full ordering recipe: run script to completion → drain microtasks → next task → drain again; what `await` desugars to and exactly what resumes where; already-settled promises still queue microtasks; `Promise.resolve` vs `new Promise` executor timing (executor is synchronous, reactions are not); chained `.then` = one microtask per link; a repeatable method for solving any ordering puzzle on paper.

**Handle:** *Every ordering puzzle is the same three-beat drum: sync to the bottom, drain the microtasks, take one task — repeat.*

Lesson: [L04 — The Ordering Algorithm](./lessons/L04-the-ordering-algorithm.md)

## Rung 5 — Rendering & requestAnimationFrame

**Concepts:** The HTML spec processing model in full: rendering as an *opportunity* after tasks, not a per-task guarantee; the rendering steps pipeline (rAF callbacks → style → layout → paint → composite); `requestAnimationFrame` timing and why it beats timers for animation; frames and vsync (~16.7ms at 60Hz); why multiple synchronous style writes cause one paint; forced synchronous layout (layout thrash); `IntersectionObserver`/`ResizeObserver` as rendering-adjacent callbacks.

**Handle:** *The browser is a flipbook artist: it finishes the whole page of your instructions, then decides whether this turn deserves a new page — rAF is the sticky note that's guaranteed to be read right before drawing.*

Lesson: [L05 — Rendering and requestAnimationFrame](./lessons/L05-rendering-and-raf.md)

## Rung 6 — Node.js & libuv Phases

**Concepts:** Node's loop lives in libuv, not V8; the phase carousel — timers → pending callbacks → idle/prepare → **poll** → check → close callbacks; what each phase drains; the poll phase as the place Node blocks on I/O, and how the poll timeout is computed from timer deadlines; `setImmediate` (check phase) and why `setImmediate` vs `setTimeout(0)` is nondeterministic at top level but deterministic after I/O; the thread pool (fs, dns, crypto) vs OS async I/O (sockets); handles and requests keeping the loop alive.

**Handle:** *Node's loop is a carousel with fixed stops — timers, poll, check, close — and the poll stop is where it parks and naps until I/O knocks or a timer alarm is about to ring.*

Lesson: [L06 — Node.js and libuv Phases](./lessons/L06-node-and-libuv-phases.md)

## Rung 7 — nextTick & Node Microtask Interleaving

**Concepts:** Node's two intra-phase queues: the `process.nextTick` queue and the promise microtask queue; drain order — nextTick queue first, then microtasks, between *every* callback (Node ≥ 11 matches browser semantics; before that, only between phases); why nextTick exists (run "immediately after the current operation", e.g. emitting events after construction); nextTick as a footgun (recursive nextTick starves everything); mapping Node's queues onto the browser model — same skeleton, one extra ultra-priority queue.

**Handle:** *`process.nextTick` is a sticky note stapled on top of the sticky notes — it jumps even the microtask queue, which is exactly why it's both essential and dangerous.*

Lesson: [L07 — nextTick and Node Microtask Interleaving](./lessons/L07-nexttick-and-node-microtasks.md)

## Rung 8 — Starvation & Long Tasks

**Concepts:** Starvation patterns and their mechanics: recursive microtasks starving tasks and rendering; recursive `process.nextTick` starving I/O; a synchronous loop starving everything; long tasks (>50ms) and input latency; chunking work — batch size, deadline-based slicing; choosing a yield primitive (task vs rAF vs idle); detecting stalls — DevTools Performance panel long tasks, `PerformanceObserver` (`longtask`), Node's `perf_hooks.monitorEventLoopDelay` and event-loop-utilization; backpressure as scheduling.

**Handle:** *Starvation is always the same crime: a queue that refills itself before the loop can reach anyone else — find who's cutting the line, make them yield.*

Lesson: [L08 — Starvation and Long Tasks](./lessons/L08-starvation-and-long-tasks.md)

## Rung 9 — Modern Schedulers

**Concepts:** The Prioritized Task Scheduling API: `scheduler.postTask` with `user-blocking` / `user-visible` / `background` priorities, `TaskController`/`TaskSignal` for abort and priority change; `scheduler.yield()` — yielding with a *continuation* that resumes ahead of same-priority work, fixing the `setTimeout(0)` back-of-the-line problem; the historical yield hacks — `setTimeout` nesting clamp (~4ms), `MessageChannel` as an unclamped task, `requestIdleCallback` and its deadline; why React built its own scheduler on these primitives; `isInputPending`; feature detection and fallbacks.

**Handle:** *`setTimeout(0)` sends you to the back of the whole line; `scheduler.yield()` is a deli counter ticket — you step aside for the VIPs but keep your place.*

Lesson: [L09 — Modern Schedulers](./lessons/L09-modern-schedulers.md)

## Rung 10 — One Unified Mental Model

**Concepts:** The single model: *a loop pulling from prioritized queues, with host-specific queues and insertion rules* — browser (tasks + microtasks + rendering pipeline + postTask priorities) and Node (phases + nextTick + microtasks) as two configurations of it; mapping any new API onto the model in seconds; moving work off the loop entirely — Web Workers, `worker_threads`, when threads beat scheduling; debugging real ordering bugs from traces (promise/event races, starved health checks, jank regressions); designing the scheduling architecture of a latency-sensitive app — what runs on which queue at which priority, and the failure modes of each alternative; when the loop model is the wrong lens (CPU-bound work, true parallelism).

**Handle:** *There is only one event loop story — a loop, some queues, and rules about who gets served first; every runtime is just a different seating chart.*

Lesson: [L10 — One Unified Mental Model](./lessons/L10-one-unified-mental-model.md)

---

Every term used above is defined in [dictionary.md](./dictionary.md).
