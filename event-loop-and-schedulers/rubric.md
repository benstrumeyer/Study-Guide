# The Event Loop & Schedulers — Rate Yourself 1-10

> Read each level top to bottom. Your level is the highest one where *every* descriptor is true of you without looking anything up. Be honest — the ladder only works if you start on the rung you're actually standing on.

## Level 1 — One Thread, One Loop
- You can explain why `while (true) {}` freezes a web page but a pending `fetch` doesn't.
- You know JavaScript runs your code on a single thread, and can say in one sentence what "the event loop" is for.
- You can describe the call stack well enough to explain a stack-overflow error.

## Level 2 — Tasks & the Task Queue
- You can predict that `setTimeout(fn, 0)` runs *after* all the synchronous code below it, and explain why.
- You know that timers, DOM events, and network callbacks arrive as **tasks** on queues, and the loop takes one task at a time.
- You know a timer's delay is a *minimum*, not a guarantee, and can name one reason it fires late.

## Level 3 — Microtasks & Promises
- You can say where `.then` callbacks, `queueMicrotask`, and `MutationObserver` callbacks run — and that it's a *different* queue from `setTimeout`.
- You can state the drain rule: the microtask queue is emptied completely before anything else happens, including microtasks queued by microtasks.
- You correctly predict the classic `setTimeout` vs `Promise.resolve().then` ordering puzzle, every time.

## Level 4 — The Ordering Algorithm
- Given a snippet mixing sync code, promises, `await`, and timers, you can write down the exact console output before running it.
- You can explain what `await` desugars to and precisely where the function "pauses" and what gets queued.
- You know that `Promise.resolve(x).then` and an already-settled promise still go through the microtask queue — nothing promise-y ever runs synchronously after `.then`.

## Level 5 — Rendering & requestAnimationFrame
- You can sketch the HTML spec's processing model: task → microtask drain → (maybe) rendering steps, and know rendering is an *opportunity*, not a guarantee per task.
- You know when `requestAnimationFrame` callbacks fire relative to style/layout/paint, and why rAF beats `setTimeout` for animation.
- You can explain why two synchronous style writes never cause two paints, and what forced synchronous layout is.

## Level 6 — Node.js & libuv Phases
- You can name the libuv phases in order (timers → pending → idle/prepare → poll → check → close) and say what each is for.
- You can explain what `setImmediate` is, which phase runs it, and why `setImmediate` vs `setTimeout(fn, 0)` ordering is nondeterministic at top level but deterministic inside an I/O callback.
- You know the poll phase is where Node blocks waiting for I/O, and roughly how it decides how long to wait.

## Level 7 — nextTick & Node Microtask Interleaving
- You can explain `process.nextTick` vs promise microtasks: both drain between operations, nextTick queue first.
- You know microtasks drain between *each* callback in Node (since Node 11), matching browser behavior, and can say why that change mattered.
- You can articulate when `process.nextTick` is legitimately the right tool and when it's a footgun, without hedging.

## Level 8 — Starvation & Long Tasks
- You can construct (and spot in review) a microtask or nextTick loop that starves I/O, timers, or rendering — and explain *mechanically* why it starves.
- You can chunk a long computation so the page stays responsive, and justify your choice of yield primitive.
- You use long-task / event-loop-delay tooling (Performance panel, `PerformanceObserver` longtask, Node's `perf_hooks.monitorEventLoopDelay`) to find loop stalls rather than guessing.

## Level 9 — Modern Schedulers
- You can explain `scheduler.postTask` priorities (`user-blocking`, `user-visible`, `background`) and what `scheduler.yield()` fixes about the old `setTimeout(0)` yield pattern (continuation ordering).
- You know the historical yield hacks (`MessageChannel`, `setTimeout` clamping after nesting) and why frameworks like React used them.
- You can decide, for a given piece of work, whether it belongs in a microtask, a task, rAF, `postTask` at some priority, or a worker — and defend the choice.

## Level 10 — One Unified Mental Model
- You hold one model that covers browser and Node: a loop pulling from prioritized queues, with environment-specific queues and insertion rules — and you can map any new API onto it in seconds.
- You can debug a real production ordering bug (a race between a promise and an event, a starved health check, jank from a misplaced computation) from a trace, not from folklore.
- You can design the scheduling architecture for a latency-sensitive app — what runs where, on which queue, at which priority, and what gets moved off the main thread — and explain the failure modes of the alternatives.
- Colleagues bring you ordering puzzles; you answer by reasoning from the processing model, and you're right.
