# The Event Loop & Schedulers — Dictionary

Every technical term the ladder uses, defined plainly. Alphabetized.

---

**`await`** — Syntax that pauses an `async` function at that point and resumes it later as a microtask once the awaited value settles. Everything after the `await` in that function is effectively a promise reaction; the code before it runs synchronously.

**backpressure** — Slowing down a producer when a consumer can't keep up, so queues don't grow without bound. In event-loop terms it's a scheduling decision: stop enqueuing work faster than the loop can drain it.

**blocking** — Occupying the single JavaScript thread with synchronous work so that no other task, callback, or render can run until it finishes. Distinct from *waiting*, where the thread is free while an operation completes elsewhere.

**call stack** — The engine's record of which function is currently running and which functions called it. The event loop only pulls the next job when the stack is empty; run-to-completion means the stack drains fully before anything else runs.

**check phase** — The libuv phase that runs immediately after poll, where `setImmediate` callbacks execute. Its position right after poll is why `setImmediate` deterministically beats `setTimeout(0)` when both are scheduled inside an I/O callback.

**close callbacks phase** — The final libuv phase, where close-type callbacks run — e.g. the `'close'` event after `socket.destroy()`.

**composite** — The last stage of the rendering pipeline, where the browser combines already-painted layers into the final frame on screen, typically on the GPU.

**drain-to-empty rule** — The microtask queue is processed until it is completely empty, including microtasks enqueued *during* the drain. This is why a microtask that queues another microtask (recursively) can starve tasks and rendering forever.

**event loop** — The host-provided loop that repeatedly picks the next piece of work (a task), runs it to completion, drains microtasks, and possibly renders. It is the mechanism by which single-threaded JavaScript handles many concurrent activities.

**event-loop utilization (ELU)** — A Node metric (`perf_hooks.performance.eventLoopUtilization()`) giving the fraction of time the loop spent actively working vs idle. High ELU means the loop rarely gets to rest and latency is suffering.

**forced synchronous layout (layout thrash)** — Reading a layout-dependent property (like `offsetHeight`) after writing styles, forcing the browser to compute layout immediately mid-task instead of once at render time. Alternating reads and writes in a loop multiplies this cost.

**frame** — One complete rendered picture of the page. At a 60Hz display the browser aims to produce a frame roughly every 16.7ms; missing that deadline shows up as jank.

**handles and requests** — libuv's two kinds of loop references: long-lived objects (servers, sockets, timers — handles) and one-shot operations (a pending fs read — requests). The Node process stays alive as long as active handles or requests remain, unless they are `unref()`ed.

**host** — The environment embedding the JavaScript engine — a browser or Node.js. The host, not the engine, owns the event loop, the queues, and APIs like `setTimeout` and `fetch`.

**idle/prepare phase** — Internal libuv phases that run before poll each iteration. Used by libuv itself; not directly exposed to JavaScript, but part of the full phase carousel.

**`isInputPending()`** — A Chromium API letting long-running code ask "is a user input event waiting?" so it can yield only when it actually needs to, instead of yielding on a fixed cadence.

**IntersectionObserver** — A browser API that reports asynchronously when an element enters or leaves the viewport (or another element). Its callbacks are delivered as part of rendering-adjacent scheduling rather than as ordinary tasks you queue yourself.

**jank** — Visible stutter caused by frames being delayed or dropped, usually because a long task held the loop past the frame deadline.

**libuv** — The C library that provides Node.js with its event loop, phase model, thread pool, and cross-platform async I/O. Node's loop lives in libuv; V8 only executes the JavaScript.

**long task** — Any task occupying the loop for more than 50ms. During it, input can't be handled and frames can't be produced, so long tasks are the standard unit of "why does the page feel laggy". Observable via `PerformanceObserver` with the `longtask` entry type.

**macrotask** — Common informal name for a *task* (see **task**), used to distinguish it from a microtask. The HTML spec itself only says "task".

**MessageChannel** — A browser API creating a pair of message ports; posting a message queues a task with no timer clamping. Historically used as a faster-than-`setTimeout(0)` way to yield to the loop.

**microtask** — A small unit of work run from the microtask queue, which is drained to empty at each microtask checkpoint — before the loop takes another task. Promise reactions, `queueMicrotask` callbacks, and MutationObserver deliveries are microtasks.

**microtask checkpoint** — The spec-defined moment when the microtask queue is drained: whenever the call stack empties, including after each individual callback runs — not just between tasks.

**MutationObserver** — A browser API that batches DOM-change notifications and delivers them as a microtask, so you see a consistent snapshot of changes after the current code finishes rather than one callback per mutation.

**pending callbacks phase** — The libuv phase that runs certain system-level callbacks deferred from the previous loop iteration (e.g. some TCP error callbacks).

**phases (libuv)** — The fixed stops in Node's loop carousel, in order: timers → pending callbacks → idle/prepare → poll → check → close callbacks. Each phase drains its own queue of callbacks before the loop moves on.

**poll phase** — The libuv phase where Node blocks waiting for I/O events (sockets becoming readable, etc.) and runs their callbacks. Its blocking timeout is computed from the nearest timer deadline, so the loop wakes up in time to fire timers.

**Prioritized Task Scheduling API** — The web standard (`scheduler.postTask`, `scheduler.yield`, `TaskController`) that adds explicit priorities and controllable scheduling on top of the plain task queue.

**`process.nextTick`** — Node's ultra-priority queue: its callbacks run after the current operation completes, before promise microtasks, between every callback. Useful for "emit after construction" patterns; dangerous because recursive nextTick starves I/O entirely.

**promise reaction** — The callback attached with `.then`/`.catch`/`.finally` (or the resumption of an `await`). Reactions always run as microtasks, even when the promise is already settled at attach time. Each link in a `.then` chain is one microtask.

**`queueMicrotask()`** — The standard function for putting a plain callback directly on the microtask queue, without creating a promise.

**`requestAnimationFrame` (rAF)** — Registers a callback to run inside the rendering steps, right before style/layout/paint of the next frame. The correct primitive for animation because it fires exactly once per frame, aligned with vsync, unlike timers.

**`requestIdleCallback`** — Schedules low-priority work to run when the browser is idle, passing a deadline object saying how much idle time remains. The predecessor idea to `postTask`'s `background` priority.

**rendering opportunity** — The spec's term for the moment after a task (plus microtask drain) when the browser *may* update the screen. Rendering is not guaranteed after every task — the browser skips it when nothing changed or when the display isn't due for a frame.

**rendering steps** — The pipeline the browser runs when it takes a rendering opportunity: run rAF callbacks, then recalculate style, layout, paint, and composite. Multiple synchronous style writes within one task still produce only one trip through this pipeline.

**ResizeObserver** — A browser API delivering element-size-change notifications during the rendering steps, after layout, so observed sizes are consistent with what will be painted.

**run-to-completion** — The guarantee that once a job starts, it runs until its synchronous code finishes; nothing preempts it mid-function. This is why one infinite loop freezes the whole page.

**`scheduler.postTask()`** — Queues a callback as a prioritized task (`user-blocking`, `user-visible`, or `background`), returning a promise for its result. Accepts a `TaskSignal` for abortion and dynamic priority change.

**`scheduler.yield()`** — Awaitable yield point that gives the loop a chance to run higher-priority work, then resumes your code as a *continuation* that goes ahead of other same-priority tasks — fixing `setTimeout(0)`'s back-of-the-line problem.

**`setImmediate()`** — Node API that queues a callback for the check phase, i.e. immediately after the current poll phase. Inside an I/O callback it always beats `setTimeout(0)`; at top level the winner is nondeterministic.

**`setInterval()`** — Schedules a callback as a repeating timer task at (at least) the given interval. Like all timers, delays are minimums, not guarantees.

**`setTimeout()`** — Schedules a callback as a task not before the given delay. The delay is a minimum: the callback still waits for the current script, earlier tasks, and microtask drains.

**single-threaded** — JavaScript executes on one thread per realm: one call stack, one job at a time. Concurrency comes from the event loop interleaving jobs, not from parallel execution.

**starvation** — When one queue keeps refilling itself so the loop never reaches other work: recursive microtasks starve tasks and rendering; recursive `process.nextTick` starves I/O; a synchronous loop starves everything.

**task** — The event loop's basic unit of work: a script run, a timer callback, an event handler, a message. The loop takes one task per turn, runs it to completion, then drains microtasks before taking the next.

**task queue** — A queue holding tasks from one or more task sources. The spec allows multiple task queues and lets the browser choose which to service next (e.g. prioritizing input), as long as order within a source is preserved.

**task source** — The origin category of a task — timers, DOM events (user interaction), networking, message events. Tasks from the same source run in FIFO order; across sources, the browser may prioritize.

**`TaskController` / `TaskSignal`** — The controller/signal pair for `postTask` tasks: the controller can abort a scheduled task or change its priority after scheduling; the signal is what you pass into `postTask`.

**thread pool (libuv)** — A small pool of worker threads (default 4) libuv uses for operations without good OS async APIs — file system, DNS lookup (`getaddrinfo`), some crypto. Network sockets do *not* use it; they use the OS's async I/O (epoll/kqueue/IOCP).

**timer clamping** — Browser rules that round timer delays up: nested `setTimeout` chains deeper than ~5 levels are clamped to a minimum of ~4ms, and background tabs get throttled far more aggressively.

**timers phase** — The first libuv phase, where callbacks of expired `setTimeout`/`setInterval` timers run. Whether a timer has "expired" is checked against the phase's start time, which is why timer firing is best-effort.

**vsync** — The display's fixed refresh signal (~every 16.7ms at 60Hz) that the browser aligns frame production to. rAF callbacks fire in step with it.

**waiting** — Having an operation (network, disk, timer) in flight while the JavaScript thread is free to run other work. The loop's whole purpose is to turn waiting into concurrency without threads.

**Web Worker / `worker_threads`** — Mechanisms for running JavaScript on genuinely separate threads with their own event loops, communicating by message passing. The escape hatch when work is CPU-bound and no amount of scheduling on the main loop will help.

**yield (to the event loop)** — Deliberately ending your current task and scheduling the rest of your work later, so input, rendering, and other tasks can run in between. The yield primitive you pick (task, rAF, idle callback, `scheduler.yield`) decides where your continuation lands in line.
