# The Client Event Loop

> **The core mental move**: your JavaScript, the page's rendering, and event handling all share one thread. Long synchronous work freezes everything, and "async" doesn't mean parallel — it means "resume later on that same single thread."

**Tier:** Novice  ·  **Lesson handle:** Predict the exact output order of a snippet mixing `console.log`, `setTimeout(…,0)`, `Promise.resolve().then()`, and an `await`. Run it, reconcile surprises, and write the rule you derived for task vs microtask ordering. Then find one place where a long synchronous loop would jank the UI and how you'd break it up.

---

## Intuition

Here is the single most consequential fact about the browser as a runtime: **there is one main thread, and it does almost everything.** It runs your JavaScript. It runs layout and paint (Rung 2). It dispatches click and keypress events. It runs your animation callbacks. All of it, one thing at a time, on one thread.

This one fact explains an enormous amount of frontend behavior that otherwise seems random. Why does the page freeze — unclickable, unscrollable, animations stopped — while a big `for` loop runs? Because that loop is occupying the only thread that could handle the click, run the scroll, or paint the next frame. The thread can't do two things at once, and it's busy doing your loop. Why does `setTimeout(fn, 0)` not run `fn` *immediately*? Because the thread is still finishing the current work; `fn` has to wait its turn. Why can `await` make code that *looks* sequential actually interleave with other work? Because `await` releases the thread so it can do other things, and resumes your function later.

The mechanism that governs "whose turn is it to use the thread" is the **event loop**. Understanding it is what separates people who *guess* at async behavior (and get surprised by ordering bugs and frozen UIs) from people who can reason about exactly what runs when. It's also the foundation for keeping interfaces responsive: every technique for not-freezing-the-UI is really a technique for not hogging the thread.

---

## What's Actually Happening

### One thread, run-to-completion

The main thread processes work in discrete chunks called **tasks** (sometimes "macrotasks"). Crucially, each task runs **to completion** — once a task starts (say, your click handler), the thread runs it all the way through before doing anything else. It will not pause your handler halfway to paint a frame or handle another click. This is "run-to-completion," and it's why a single long synchronous function freezes the page: it's one task, and nothing else — rendering, input — can happen until it returns.

### The event loop: tasks, then microtasks, then maybe render

The loop, simplified, is:

1. Take the next **task** from the task queue (a timer callback, an event, a fetched-script execution) and run it to completion.
2. Drain the **microtask queue** *completely* — run every microtask, including any that get added while draining.
3. Optionally **render** (run the pipeline from Rung 2) — roughly up to once per frame (~16.7ms).
4. Go back to step 1.

The two queues have different priorities, and that's the heart of async ordering:
- **Tasks (macrotasks):** `setTimeout`/`setInterval` callbacks, DOM events, message events. One per loop turn.
- **Microtasks:** promise reactions (`.then`/`.catch`/`.finally` callbacks), `await` continuations, `queueMicrotask`. The *entire* microtask queue is drained after each task, *before* the next task and *before* rendering.

```mermaid
flowchart TD
    A["Run next task to completion"] --> B["Drain microtask queue completely"]
    B --> C{"Frame boundary?"}
    C -->|"yes"| D["Render (layout + paint)"]
    C -->|"no"| A
    D --> A
```

*The whole microtask queue always empties before the browser even considers painting or moving to the next task.*

So the rule is: **after the current synchronous code finishes, all queued microtasks run before any task (like a `setTimeout`) and before the next paint.** Microtasks jump the queue ahead of timers.

### Why `setTimeout(fn, 0)` isn't immediate — and is *slower* than a promise

`setTimeout(fn, 0)` schedules `fn` as a *task*. It can't run until (a) the current task finishes and (b) the microtask queue is drained. A `Promise.resolve().then(fn2)` schedules `fn2` as a *microtask*, which runs at the end of the current task, before any timer. So a promise callback fires *before* a zero-delay timeout queued at the same time — a classic interview surprise that's obvious once you see the two queues. (Also, `setTimeout(fn,0)` is clamped to a few milliseconds minimum, and nested timeouts are clamped to ~4ms, so "0" is never really 0.)

### `await` is microtask-scheduling in disguise

An `async` function runs synchronously *up to* the first `await`. At the `await`, it *suspends and returns control to the caller* (releasing the thread), and the code after the `await` is scheduled as a microtask to resume once the awaited promise settles. So `await` doesn't block the thread — it lets other work run and continues later. This is why two `async` functions can interleave, and why code after an `await` runs *after* the current synchronous code finishes, even if the awaited promise is already resolved.

### Async is concurrency, not parallelism

The deepest point: `fetch`, timers, promises, and `await` give you **concurrency** (multiple operations in flight, making progress by interleaving) but not **parallelism** (multiple operations running at literally the same instant). The actual network request happens off-thread (the browser's networking does it), but *your JavaScript* — including the `.then` that processes the response — always runs on the one main thread, one piece at a time. Async lets the thread *start* a slow operation and do other things while waiting, but it never lets two pieces of your JS run simultaneously. For true parallelism (CPU-bound work off the main thread) you need **Web Workers**, which are separate threads.

### Keeping the UI responsive = not hogging the thread

Every "don't freeze the UI" technique is really "give the thread back regularly so it can render and handle input":
- **Chunk long work**: split a big loop into batches, yielding between them (via `setTimeout`, `requestIdleCallback`, or `await`-ing a microtask/`scheduler.yield()`), so the loop becomes many short tasks and the browser can paint/handle input between them.
- **Offload CPU-bound work to a Web Worker**: heavy computation (parsing, image processing, crypto) on a worker thread keeps the main thread free entirely.
- **Defer non-urgent work**: do only what's needed for the next frame now; schedule the rest.

---

## The Workflow (copy this)

**To reason about async ordering:**

**Step 1: Run all synchronous code first.** Everything not inside a callback/`.then`/post-`await` runs top-to-bottom, now, in this task.

**Step 2: Drain microtasks.** Then run all queued microtasks (promise `.then`, `await` continuations, `queueMicrotask`), including ones they enqueue, until the microtask queue is empty.

**Step 3: Render (maybe).** The browser may paint here.

**Step 4: Next task.** Then the next macrotask (e.g., a `setTimeout` callback) runs — and after it, microtasks drain again. Repeat.

**To keep the UI responsive:**

**Step 5: Find the long synchronous work.** Anything that runs >~50ms in one go (a big loop, a huge sort, synchronous parsing) is a freeze risk — it's one task hogging the thread.

**Step 6: Chunk or offload.** Break it into batches that yield to the event loop between them, or move CPU-bound work to a Web Worker. Measure with the Performance panel's "long tasks."

---

## Produce the Artifact

The artifact is an **ordering prediction with the derived rule.**

```js
console.log('1: sync start');

setTimeout(() => console.log('2: timeout (task)'), 0);

Promise.resolve().then(() => console.log('3: promise (microtask)'));

(async () => {
  console.log('4: sync inside async (before await)');
  await null;                       // suspends here; rest is a microtask
  console.log('5: after await (microtask)');
})();

console.log('6: sync end');
```

**Predicted order:** `1`, `4`, `6`, `3`, `5`, `2`.

**Walk-through (the deliverable reasoning):**
- `1` logs — synchronous.
- `setTimeout` schedules `2` as a **task** (waits for later).
- `Promise.then` schedules `3` as a **microtask**.
- The async IIFE runs synchronously to its `await`: `4` logs. At `await null`, it suspends; `5` is scheduled as a **microtask**.
- `6` logs — still synchronous, the IIFE having yielded.
- Synchronous code (this task) is now done → **drain microtasks** in FIFO order: `3` (queued first), then `5`.
- Microtask queue empty → browser may render → next **task**: `2`.

**The rule I derived:** *All synchronous code in the current task runs first; then the entire microtask queue (promise callbacks, `await` continuations) drains; then — after a possible render — the next macrotask (timer) runs. Microtasks always beat timers queued in the same turn.*

```mermaid
sequenceDiagram
    participant Stack as Call Stack
    participant Micro as Microtask Queue
    participant Task as Task Queue
    Stack->>Stack: log 1
    Stack->>Task: schedule 2 (setTimeout)
    Stack->>Micro: schedule 3 (promise.then)
    Stack->>Stack: log 4 (before await)
    Stack->>Micro: schedule 5 (after await)
    Stack->>Stack: log 6
    Note over Stack: sync code done, drain microtasks
    Micro->>Stack: run 3
    Micro->>Stack: run 5
    Note over Stack: microtasks empty, next task
    Task->>Stack: run 2
```

*The order 1, 4, 6, 3, 5, 2 falls out of when each log gets queued, not the order it appears in the source.*

**The jank example + fix:** A `for` loop summing/transforming a 5-million-item array runs as **one task** — during which the page can't scroll, click, or paint, because the single thread is busy: the UI freezes for the loop's whole duration. Fix: chunk it — process, say, 50k items, then `await` a yield (`scheduler.yield?.()` or `await new Promise(r => setTimeout(r))`) so the event loop can render and handle input, then continue. The total work is the same, but now it's many short tasks with breathing room between them, so the UI stays responsive. (For genuinely heavy CPU work, move the whole computation to a Web Worker and keep the main thread idle.)

```mermaid
flowchart LR
    subgraph One["One long task"]
        L1["5M-item loop"] --> L2["UI frozen the whole time"]
    end
    subgraph Chunked["Chunked with yields"]
        C1["50k items"] --> Y1["yield (await)"] --> C2["render / input"] --> C3["50k items"] --> Y2["yield (await)"] --> C4["render / input"]
    end
```

*Same total work, but chunking turns one blocking task into many short tasks with room for the browser to breathe.*

---

## Pitfalls

### Pitfall 1: Thinking async means parallel

Assuming `await`/promises run code on another thread leads to wrong mental models and "why is my CPU loop still freezing the UI?" confusion. The fix: async = concurrency on one thread; only Web Workers give parallelism.

### Pitfall 2: Long synchronous work on the main thread

A big loop, sort, or synchronous parse is one run-to-completion task that freezes rendering and input. The fix: chunk-and-yield, or offload to a worker.

### Pitfall 3: Expecting `setTimeout(fn, 0)` to run immediately

It's a task behind all microtasks and clamped to a few ms; promise callbacks beat it. The fix: use `queueMicrotask`/a resolved promise when you want "after current code, before paint"; understand timers are deferred and clamped.

### Pitfall 4: Starving the event loop with microtasks

A microtask that endlessly enqueues more microtasks blocks tasks *and* rendering forever (the queue never drains). The fix: don't recurse unboundedly in microtasks; use a task (`setTimeout`) to yield when you need a render.

### Pitfall 5: Doing layout-reads in animation callbacks without budgeting

Heavy work inside `requestAnimationFrame` or scroll handlers runs every frame and can blow the budget (Rung 2). The fix: keep per-frame work minimal; throttle/debounce; move heavy computation off the frame.

---

## Terms Used

- **Main thread** — the single thread running JS, layout, paint, and event handling; busy = frozen page.
- **Event loop** — the cycle: run a task to completion → drain microtasks → maybe render → repeat.
- **Task (macrotask)** — a unit of work (timer callback, event, script) run one-per-loop-turn to completion.
- **Microtask** — a higher-priority callback (promise reaction, `await` continuation, `queueMicrotask`); the whole queue drains after each task, before rendering.
- **Run-to-completion** — a task runs fully before anything else; the reason long sync work freezes the UI.
- **Blocking** — occupying the main thread so rendering/input can't happen.
- **Concurrency vs parallelism** — interleaving in-flight operations on one thread vs literally simultaneous execution.
- **Web Worker** — a separate thread for CPU-bound work, communicating via messages; the way to get real parallelism on the client.
- **Chunking / yielding** — splitting long work into short tasks that return control to the loop between batches.

---

## Going Deeper

**What to read next:**

- Jake Archibald, "In The Loop" (JSConf talk) and his "Tasks, microtasks, queues and schedules" article — the definitive, vivid explanation of exactly this; watch/read both.
- MDN "The event loop" and "Using Web Workers" — the reference for the model and for offloading.
- web.dev "Optimize long tasks" and the `scheduler.yield()` / `isInputPending` docs — the modern toolkit for keeping the main thread responsive.

**Practice:**

Take the artifact snippet, change the mix (add a `setTimeout` inside a `.then`, an `await` of a real `fetch`), predict the order, then verify. Do this until predictions are reliably correct — it's the fastest way to make the two-queue model automatic.

**Bridge to Rung 4:**

You can now keep the thread responsive while updating the UI — but *what* are you updating it to reflect? The next rung is about the data behind the screen: keeping one authoritative source of truth and treating the UI as a derivation of it, which is the idea that the rest of the modern frontend (declarative rendering, reconciliation) is built to serve.
