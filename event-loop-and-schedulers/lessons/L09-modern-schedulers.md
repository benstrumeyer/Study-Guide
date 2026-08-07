# Modern Schedulers

> The platform finally gave you what React had to build by hand: named priorities, abortable scheduled work, and a way to yield without losing your place in line.

**Tier:** 9/10 - Modern Schedulers | **Lesson handle:** `modern-schedulers`

## Intuition

By Rung 8 you know the disease: any callback that runs longer than ~50ms makes input laggy, and the cure is to chop work into chunks and yield between them. But yielding has always been where the platform let you down.

The classic yield is `setTimeout(fn, 0)`. Think of the task queue as the line at a deli. `setTimeout(0)` doesn't just let other people go ahead of you — it sends you to the *back of the entire line*. Every task that was already queued, plus every task that arrives while you're walking to the back, runs before your continuation. If a chatty third-party script is queuing tasks, your chunked work crawls. Worse, browsers clamp deeply nested timeouts to a minimum delay of roughly 4ms, so a loop that yields via `setTimeout` between 1ms chunks spends most of its wall-clock time waiting, not working.

So for fifteen-odd years, people invented hacks: `MessageChannel` ports as an unclamped "post me a task right now" trick, `requestIdleCallback` for "only when you're bored" work, and entire userland schedulers (React's being the most famous) built on top of these primitives with hand-rolled priority queues.

The Prioritized Task Scheduling API is the platform absorbing all of that. Two ideas carry the whole thing:

1. **`scheduler.postTask(fn, {priority})`** — enqueue work with a *named priority* (`user-blocking`, `user-visible`, `background`), abortable and re-prioritizable via a controller, returning a promise of the result.
2. **`scheduler.yield()`** — yield to the loop, but resume as a **continuation** that goes ahead of other same-priority work. The deli counter finally hands out tickets: you step aside so the VIP with the click event gets served, but you keep your place. You do not walk to the back.

That second idea is the emotional core of this rung. `setTimeout(0)` = back of the whole line. `scheduler.yield()` = step aside, keep your ticket.

## What's actually happening

### The problem, stated precisely

Recall the loop's contract from Rungs 2-5: one task per turn, drain microtasks, maybe render. The browser's task selection was historically opaque — the HTML spec says the browser may pick from any task queue with runnable tasks, using implementation-defined heuristics (it does prioritize some sources, e.g. input, internally). But *your* code had exactly one knob: which queue-ish primitive you used to schedule. There was no way to say "this work matters less than that work" and have the browser sequence them accordingly.

### `scheduler.postTask`

`postTask` gives the page explicit, spec-defined priority levels. Signature shape:

```js
const result = await scheduler.postTask(callback, {
  priority: 'background',   // or 'user-blocking' | 'user-visible' (default)
  signal,                   // TaskSignal or AbortSignal
  delay: 0,                 // optional ms delay, like a timer
});
```

Semantics worth internalizing:

- **It returns a promise** that resolves with the callback's return value, or rejects if the callback throws or the task is aborted. This alone beats `setTimeout`, which returns an id and swallows your return value.
- **Three priorities, spec-defined ordering.** All pending `user-blocking` tasks run before `user-visible` ones, which run before `background` ones. Within one priority, order is first-in-first-out. This is *your* task ordering being made explicit — it doesn't reorder unrelated browser work like parsing or rendering.
- **`user-blocking`** is intended for work that blocks a user's interaction from completing — e.g. rendering the direct response to a click. It runs with very high urgency.
- **`user-visible`** (the default) is ordinary "the user will see the result, but isn't frozen waiting" work — roughly the moral equivalent of a normal task.
- **`background`** is deferrable work: logging, analytics beacons prep, cache warming, non-urgent indexing. Lower urgency than normal tasks; unlike `requestIdleCallback` it *will* run without requiring true idleness, just later than everything more important.
- **`delay`** composes priority with timer behavior: after the delay elapses, the task is enqueued at its priority.

### `TaskController` and `TaskSignal`

`postTask` plugs into the abort ecosystem you already know from `fetch`, and extends it:

```js
const controller = new TaskController({ priority: 'background' });

const p = scheduler.postTask(buildSearchIndex, { signal: controller.signal });

// User opened the search box — this just became urgent:
controller.setPriority('user-blocking');

// User navigated away — never mind:
controller.abort();
p.catch(e => { /* rejects with the abort reason */ });
```

- `TaskController` extends `AbortController`. Its `signal` is a `TaskSignal`, which extends `AbortSignal` with a `priority` property and a `prioritychange` event.
- **Dynamic re-prioritization** is the headline: `controller.setPriority(...)` moves every task listening to that signal to the new priority queue *while it waits*. Userland schedulers had to implement this with heaps and sentinel flags; here it's one method call.
- If you pass a signal *and* an explicit `priority` option, the priority option wins for priority, and the signal is used only for abort — a useful decoupling.
- Aborting a task that hasn't run yet means it never runs, and its promise rejects. Aborting one that's mid-flight doesn't magically stop your synchronous code — same rule as always: nothing preempts a running callback.

### `scheduler.yield()` — the continuation

```js
async function process(items) {
  for (const item of items) {
    handle(item);
    await scheduler.yield();   // give the loop a chance to serve input/paint
  }
}
```

What makes `yield()` different from `await new Promise(r => setTimeout(r, 0))`:

- It returns a promise; `await`ing it suspends your function and returns control to the event loop, so pending input can be handled and a rendering opportunity can occur.
- The resumption is queued as a **continuation**, which the scheduler runs **ahead of other tasks of the same priority** — including tasks that were already queued via `postTask` at that priority. Higher-priority work (like `user-blocking` input handling) still goes first, which is the entire point of yielding. But you don't lose your turn to the queue of ordinary peers behind you.
- Continuations inherit priority from context: a `yield()` inside a `postTask(fn, {priority: 'background'})` callback resumes as a background-priority continuation (still ahead of *other* background tasks).

This fixes the historically nasty tradeoff of chunking: with `setTimeout(0)`, yielding often made *your* work take dramatically longer wall-clock time (clamping + back-of-line), so developers under-yielded and shipped jank. `yield()` makes yielding cheap enough to do liberally.

```mermaid
sequenceDiagram
    participant W as Your chunked work
    participant Q as Task/continuation queues
    participant L as Event loop
    Note over W,L: Yield via setTimeout(0)
    W->>Q: continuation → BACK of task queue
    L->>L: run click handler (good)
    L->>L: run 3rd-party task A
    L->>L: run 3rd-party task B
    L->>W: finally resume your work
    Note over W,L: Yield via scheduler.yield()
    W->>Q: continuation → FRONT of same-priority work
    L->>L: run click handler (higher priority, still first)
    L->>W: resume your work immediately after
    Note over Q: tasks A and B wait their turn
```

**The takeaway: both yields let urgent input through, but only `scheduler.yield()` resumes you before the crowd of same-priority tasks that queued behind you.**

### The historical hacks (know them — you'll read them in real codebases)

- **`setTimeout(fn, 0)`**: back of the line, and the HTML spec mandates a minimum-delay clamp (around 4ms) once `setTimeout` calls are nested beyond a small depth — a throttle originally added to tame runaway polling loops. Fine for a single coarse yield; terrible as a chunking primitive.
- **`MessageChannel`**: `port.postMessage()` queues a task with no nesting clamp. For years this was *the* way to get a genuinely prompt "next task" — React's scheduler used a MessageChannel loop for exactly this reason. Still the best broadly-supported fallback where `postTask` is missing.
- **`requestIdleCallback(fn)`**: runs your callback during idle periods, handing it a deadline object (`deadline.timeRemaining()`); you do slivers of work until the deadline says stop. Great in spirit; in practice its callbacks can be delayed a long time (there's a `timeout` option to force one), and Safari notably did not ship it for many years, so it never became a universal foundation. `postTask` at `background` priority covers most of its use cases with better ergonomics.
- **`requestAnimationFrame`**: sometimes abused as a scheduler ("run before next paint"), but it doesn't run at all when the page isn't rendering (hidden tabs), so it's a rendering hook, not a work scheduler — Rung 5's lesson stands.

### `isInputPending`

`navigator.scheduling.isInputPending()` (a Chromium API, originally driven by work with Facebook's engineers) answers: *is there an input event waiting that my currently-running code is blocking?* It lets you invert the chunking pattern — instead of yielding every N items unconditionally, run *until input actually arrives*:

```js
while (queue.length) {
  if (navigator.scheduling?.isInputPending?.()) {
    await scheduler.yield();      // let the input run, resume promptly
    continue;
  }
  handle(queue.shift());
}
```

This gets you the best of both: long uninterrupted runs when the user is idle, immediate responsiveness the moment they interact. Two cautions: it's not available everywhere (feature-detect, as above), and it's an *optimization* on top of a deadline-based yield, not a replacement — you should still yield periodically (say, every 50ms of work) so rendering and other tasks aren't starved on pages where the user never touches anything.

### Why React built its own scheduler

React's concurrent rendering needed, years before the platform provided them: (1) priority levels — a click's state update must beat a background data refresh; (2) interruptible work — rendering split into units with yields between; (3) prompt continuations — hence MessageChannel instead of clamped timeouts; (4) re-prioritization when something urgent supersedes in-flight work. That is, near-verbatim, the `postTask`/`yield`/`TaskController` feature list. The lineage runs the other way too — the Chrome scheduling team designed the API with input from framework authors precisely because userland schedulers had proven the demand. When you see React's scheduler package, read it as "polyfill for a platform gap that is now closing."

### Support and fallback reality

As of when this guide was written: `postTask` and `yield` are shipped in Chromium-based browsers; Firefox has shipped `postTask`-family support more recently; Safari lags. Treat exact status as something you check on MDN/caniuse the week you need it, and write feature-detected code regardless:

```js
const yieldToLoop =
  globalThis.scheduler?.yield          ? () => scheduler.yield()
  : globalThis.scheduler?.postTask     ? () => scheduler.postTask(() => {}, { priority: 'user-blocking' })
  : () => new Promise(r => {
      const ch = new MessageChannel();
      ch.port1.onmessage = () => r();
      ch.port2.postMessage(null);
    });
```

(The `postTask` fallback approximates a continuation by posting an empty task at high priority; the MessageChannel fallback is a plain unclamped task — back of the line, but no 4ms tax.)

> **Common misconception:** "`scheduler.postTask(fn, {priority: 'user-blocking'})` preempts whatever is currently running." Nothing preempts running JavaScript — run-to-completion (Rung 1) is still the law. Priorities only decide *which pending task the scheduler picks next* once the current callback finishes and its microtasks drain. If a 400ms synchronous function is executing, your user-blocking task waits 400ms like everyone else. Priority is a queue-ordering tool, not an interrupt.

> **Common misconception:** "`scheduler.yield()` is just sugar for `await setTimeout(0)`." No — the continuation semantics are the substance. After `setTimeout(0)`, every queued same-priority task runs before you resume; after `yield()`, you resume ahead of them. On a busy page these produce wildly different completion times for chunked work.

## The workflow (copy this)

When you have main-thread work that's too big to run in one gulp, walk this ladder:

1. **First ask: does this belong on the main thread at all?** Pure CPU crunching with no DOM access → Web Worker (Rung 10 territory). Scheduling is for work that must touch the DOM or is only *occasionally* big.
2. **Classify the work's priority honestly.**
   - Directly completes a user interaction → `user-blocking`.
   - User will see the result soon but isn't frozen → `user-visible` (default).
   - Nobody's waiting → `background`.
3. **Pick the primitive** with this decision rule:

```mermaid
flowchart TD
    A[Main-thread work to schedule] --> B{Am I already running\nand need to breathe?}
    B -- yes --> C{scheduler.yield\navailable?}
    C -- yes --> D[await scheduler.yield]
    C -- no --> E[await MessageChannel task\nor setTimeout 0 fallback]
    B -- no, scheduling future work --> F{scheduler.postTask\navailable?}
    F -- yes --> G[postTask with honest priority\n+ TaskSignal if abortable]
    F -- no --> H{Deferrable until idle?}
    H -- yes --> I[requestIdleCallback\nwith timeout option]
    H -- no --> J[setTimeout / MessageChannel]
    G --> K{Might become urgent\nor irrelevant later?}
    K -- yes --> L[Hold the TaskController:\nsetPriority / abort]
    K -- no --> M[Fire and await the promise]
```

**The takeaway: "yield mid-work" and "schedule future work" are different questions — `yield()` answers the first, `postTask` the second, and everything else is fallback.**

4. **Inside long loops, yield on a deadline, not a count.** Item counts lie (items vary in cost); time doesn't:

```js
let last = performance.now();
for (const item of items) {
  handle(item);
  if (performance.now() - last > 40) {   // stay under the 50ms long-task line
    await scheduler.yield();
    last = performance.now();
  }
}
```

5. **Layer `isInputPending` on top** (feature-detected) to yield *early* when input arrives, keeping the deadline as the backstop.
6. **Wire abort paths.** Any scheduled work tied to a view should take a `TaskSignal`/`AbortSignal` and be aborted on unmount/navigation — scheduled-but-stale work is a memory leak with a priority label.
7. **Verify with the tools from Rung 8:** the Performance panel should show your former long task shattered into sub-50ms slices, with input events and paints interleaved between them.

Priority cheat sheet:

| Priority | Meaning | Typical work | Rough peer |
|---|---|---|---|
| `user-blocking` | User is stuck until this runs | render response to click, urgent state update | just below input/rendering urgency |
| `user-visible` | User will see it, isn't frozen | non-critical rendering, fetch-then-display | a normal task (default) |
| `background` | Nobody is waiting | analytics prep, indexing, prefetch | `requestIdleCallback`, but guaranteed to eventually run without idleness |

## Produce the artifact

Build a self-contained HTML page — `scheduler-lab.html` — that makes the `setTimeout(0)` vs `scheduler.yield()` difference *visible*. Requirements:

1. A button that starts a chunked job: process 200,000 items (e.g. sum hashes of numbers), yielding every ~40ms of work.
2. A radio group selecting the yield strategy: `setTimeout(0)`, `MessageChannel`, `scheduler.yield()` (feature-detected; disable the option if absent).
3. A "noise" toggle that, while on, floods the task queue via repeated `setTimeout(() => {}, 0)` re-arming itself — simulating a chatty third-party script.
4. A CSS animation (spinner) plus a text input, so you can *feel* rendering and input responsiveness during the run.
5. Report total wall-clock time for the job under each strategy, with and without noise.
6. Stretch: add a `postTask('background')` variant of the whole job and a button that calls `controller.setPriority('user-blocking')` mid-run; watch completion time change.

Success criteria: with noise ON, the `setTimeout(0)` run's wall-clock time visibly balloons relative to `scheduler.yield()`, while the spinner stays smooth in both — you have empirically reproduced the back-of-line vs continuation distinction. Keep the numbers you measure for yourself; they're machine-specific by nature.

## Pitfalls

- **Treating priority as an interrupt.** Restated because it's the big one: nothing preempts running code. If responsiveness is bad, the fix is *yielding more*, not *raising priority*.
- **Yielding by item count.** "Yield every 100 items" is wrong twice — too rarely when items are heavy (jank), too often when they're light (overhead). Use a `performance.now()` deadline.
- **Marking everything `user-blocking`.** Priority inflation returns you to a single queue — exactly the world you were escaping. If everything is urgent, nothing is.
- **Using `background` for must-happen-before-unload work.** Background tasks run late; a navigation can kill them. Pair with `visibilitychange`/`pagehide` flushing (e.g. `sendBeacon`) for anything you can't lose.
- **Forgetting that `yield()` continuations still queue behind *higher* priorities.** Inside a `background` task, `yield()` resumes ahead of other background work but behind pending `user-visible` and `user-blocking` tasks. Under sustained higher-priority load, background chunked work can proceed very slowly — that's by design, but budget for it.
- **`isInputPending` without a deadline backstop.** If the user never touches the page, a loop gated only on `isInputPending` never yields — starving rendering and other tasks. Deadline first, `isInputPending` as an accelerator.
- **Assuming availability.** Feature-detect `scheduler`, `scheduler.yield`, and `navigator.scheduling.isInputPending` individually; they shipped at different times in different engines.
- **Leaking scheduled work.** `postTask` without a signal on component-scoped work means the callback runs after the component is gone. Thread a signal through, abort on teardown.

## Terms used

- **Prioritized Task Scheduling API** — the web API (`scheduler.postTask`, `scheduler.yield`, `TaskController`, `TaskSignal`) for scheduling main-thread tasks with explicit priorities.
- **Continuation** — the resumed remainder of a function after a yield point; under `scheduler.yield()`, queued ahead of same-priority tasks.
- **`TaskController` / `TaskSignal`** — `AbortController`/`AbortSignal` subclasses adding a live, changeable `priority` (with a `prioritychange` event).
- **Timeout nesting clamp** — the spec-mandated minimum delay (~4ms) applied to `setTimeout`/`setInterval` once calls nest beyond a small depth.
- **`MessageChannel` yield hack** — posting a message to yourself to enqueue an unclamped task; the pre-`postTask` workhorse (used by React's scheduler).
- **`requestIdleCallback`** — runs a callback during browser idle time with a `timeRemaining()` deadline; deferrable-work predecessor to `background` priority.
- **`isInputPending()`** — Chromium API reporting whether an input event is waiting behind the currently running code.
- **Long task** — a task occupying the main thread beyond ~50ms (Rung 8), the threshold these tools exist to keep you under.
- **Starvation** — a queue monopolizing the loop so others never run (Rung 8); priorities redistribute, but misuse can reintroduce it.

## Going deeper

- WICG **Prioritized Task Scheduling** spec — the normative source for priority ordering and continuation semantics.
- MDN: *Prioritized Task Scheduling API* overview, `Scheduler.postTask()`, `Scheduler.yield()`, `TaskController` — current syntax and support tables.
- web.dev: *Optimize long tasks* — the practical chunk-and-yield playbook this lesson's workflow condenses.
- Chrome developers blog posts introducing `scheduler.yield()` and `isInputPending()` — design rationale straight from the team.
- React's `scheduler` package source — read a production userland scheduler and map each mechanism (MessageChannel loop, expiration times, priority lanes) to its platform successor.
- Rung 5 (rendering opportunities) and Rung 8 (long tasks, starvation) are the load-bearing prerequisites if any of this felt shaky.

## Check yourself

1. A click handler is queued while your chunked job is mid-chunk. Compare exactly what happens next if the job yields with `setTimeout(0)` versus `scheduler.yield()`.
2. Your `background`-priority search-index build suddenly matters because the user opened the search box. What one call fixes this, and what object did you need to have kept around?
3. Why was `MessageChannel` preferred over `setTimeout(0)` by userland schedulers like React's?
4. Your loop yields only when `isInputPending()` returns true. The page janks badly during the loop even though the user isn't interacting. Why?
5. True or false: posting a `user-blocking` task will interrupt a currently running 300ms synchronous function so the task can run sooner. Justify.

<details><summary>Answers</summary>

1. Both let the click handler run before the job resumes (input is effectively higher urgency). With `setTimeout(0)`, the job's continuation went to the back of the task queue — every other already-queued task (third-party timers, etc.) also runs before it resumes, plus a possible ~4ms nesting clamp. With `scheduler.yield()`, the continuation resumes ahead of other same-priority tasks: click handled, then your job continues immediately.
2. `controller.setPriority('user-blocking')` (or `'user-visible'`) — dynamic re-prioritization. You needed to have kept the `TaskController` whose `TaskSignal` you passed as `signal` when calling `postTask`.
3. `port.postMessage()` enqueues a task with no nesting clamp, so a scheduler yielding thousands of times isn't taxed ~4ms per yield the way nested `setTimeout(0)` is. It was the fastest broadly-available "give me the next task" primitive.
4. `isInputPending()` only detects pending input; with no interaction it stays false forever, so the loop never yields — starving rendering (animations, paints) and all other tasks. Yield on a time deadline as the backstop, and use `isInputPending` only to yield *earlier*.
5. False. Run-to-completion still holds: no task preempts running JavaScript. Priority only affects which pending task is selected next once the current callback and its microtask drain finish.

</details>

## TL;DR

- The Prioritized Task Scheduling API replaces a decade of yield hacks: `scheduler.postTask(fn, {priority, signal, delay})` returns a promise and runs work at `user-blocking` > `user-visible` (default) > `background`.
- `TaskController` extends `AbortController` with `setPriority()` — scheduled work becomes abortable *and* re-prioritizable while it waits.
- `scheduler.yield()` yields to the loop but resumes as a **continuation ahead of same-priority tasks** — unlike `setTimeout(0)`, which sends you to the back of the whole line and pays a ~4ms nesting clamp.
- Priority is queue ordering, never preemption: run-to-completion still rules; responsiveness comes from yielding, not from priority labels.
- Yield on a time deadline (~40-50ms of work), and layer feature-detected `isInputPending()` on top to yield early when input actually arrives.
- The legacy toolkit — `setTimeout(0)`, `MessageChannel` (unclamped task; React's old workhorse), `requestIdleCallback` (idle work with a deadline) — survives as fallbacks; feature-detect and degrade gracefully.
- React built its scheduler because the platform lacked priorities, interruption, and prompt continuations; `postTask`/`yield` are the platform version of that exact feature list.
- Honest priorities or bust: mark everything `user-blocking` and you've rebuilt the single-queue world you were escaping.
