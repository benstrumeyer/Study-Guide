# The Event Loop & Schedulers

> From "JavaScript is single-threaded" to drawing the whole machine — tasks, microtasks, rendering, libuv phases, and modern schedulers — as one unified mental model.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [One Thread, One Loop](./lessons/L01-one-thread-one-loop.md) | JavaScript runs your code on a single thread, one job at a time, to completion — the event loop is the simple machine that feeds it the next job. |
| 2 | [Tasks and the Task Queue](./lessons/L02-tasks-and-the-task-queue.md) | A task is one ticket on the loop's rail; `setTimeout` doesn't schedule a *time*, it schedules a *ticket* with an earliest-allowed pickup time. |
| 3 | [Microtasks and Promises](./lessons/L03-microtasks-and-promises.md) | A second, higher-priority queue hides inside the loop — promise callbacks land there, and it drains to empty before the loop touches anything else. |
| 4 | [The Ordering Algorithm](./lessons/L04-the-ordering-algorithm.md) | A repeatable paper-and-pencil method that solves any task/microtask ordering puzzle — including `await`, chained `.then`, and already-settled promises — without guessing. |
| 5 | [Rendering and requestAnimationFrame](./lessons/L05-rendering-and-raf.md) | Rendering is an *opportunity* the loop may take between tasks, and `requestAnimationFrame` is your only callback guaranteed to run inside that rendering turn, right before the pixels change. |
| 6 | [Node.js and libuv Phases](./lessons/L06-node-and-libuv-phases.md) | Node's event loop is a fixed carousel of phases run by libuv — the poll phase is where it parks and sleeps until I/O arrives or a timer is about to fire. |
| 7 | [nextTick and Node Microtask Interleaving](./lessons/L07-nexttick-and-node-microtasks.md) | Node has the same microtask machinery as the browser plus one extra ultra-priority queue — `process.nextTick` — that drains before promises, between every single callback. |
| 8 | [Starvation and Long Tasks](./lessons/L08-starvation-and-long-tasks.md) | Every freeze, jank spike, and starved health check is the same crime — one piece of work refusing to give the loop back; identify the culprit, measure the damage, make it yield. |
| 9 | [Modern Schedulers](./lessons/L09-modern-schedulers.md) | The platform finally gave you what React had to build by hand: named priorities, abortable scheduled work, and a way to yield without losing your place in line. |
| 10 | [One Unified Mental Model](./lessons/L10-one-unified-mental-model.md) | Browser and Node are two configurations of the same machine — a loop pulling from prioritized queues; draw it, and you can place any API and debug any ordering bug. |
