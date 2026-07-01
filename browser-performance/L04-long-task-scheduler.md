# Long-task scheduler

> A single JavaScript task that runs longer than ~50 ms freezes paint, blocks input, and tanks INP — breaking it into yielded chunks fixes all three without changing the total work done.

## Intuition

Imagine a surgeon performing a six-hour operation. If they work without pause, the nurse cannot hand them instruments, the monitor cannot update, and no one can interrupt with new information. Now imagine the same operation broken into one-hour blocks with brief stops between each: the nurse hands tools, alarms can sound, the patient's status updates on the screen. The total work is identical. The responsiveness is worlds apart.

Your browser main thread is that single surgeon. Every task — a click handler, a `for` loop, a React render — runs start-to-finish with no interruption. If a task takes 500 ms, the browser cannot paint a single frame or respond to a single key press for that entire half second. Breaking the work into chunks and **yielding** between them hands control back to the browser between chunks, just like the surgeon's scheduled pauses.

## What's actually happening

The browser runs your JavaScript, layout, paint, and input handling all on one **main thread**. Internally it processes a **task queue**: it picks one task, runs it to completion, then picks the next. Between tasks — and only between tasks — it can do paint, respond to clicks, and run rAF callbacks.

A **long task** is any task that holds the main thread for more than 50 ms. Chrome DevTools flags them in red. The INP (Interaction to Next Paint) metric measures directly how long a user's interaction is delayed by long tasks: if a click fires while a 400 ms task is running, INP gets a 400 ms penalty.

**Time-slicing** is the fix: split the heavy loop into chunks and, after each chunk, **yield** — give the event loop a chance to run other tasks. The primitives:

- **`scheduler.postTask(callback, { priority })`** — schedules `callback` as a new task with an explicit priority (`'user-blocking'`, `'user-visible'`, `'background'`). Yielding via `background` lets higher-priority work (user input, rendering) jump the queue before you resume.
- **`scheduler.yield()`** — a terser one-liner that yields with inherited priority (Chrome 129+). Same idea: `await scheduler.yield()` gives the browser a task boundary.
- **`setTimeout(fn, 0)`** — the classic fallback. Always schedules a new macrotask, but has no priority concept and has a 1 ms minimum clamping.

The tradeoff: chunking adds overhead per yield (~0.1–1 ms), so total wall-clock time grows slightly. That cost is almost always worth it: an 800 ms blocking task felt terrible; 20 × 40 ms chunked tasks each feel instant, and paint frames fire in between.

## Walkthrough

The demo runs 5 million `Math.sqrt` iterations — enough to produce a clearly visible freeze. You can run each approach independently.

**Heartbeat counter** — at the top, a `requestAnimationFrame` loop increments a counter on every paint frame. When the main thread is free, this ticks every ~16 ms (60 fps). When the main thread is blocked, it freezes completely. This is the live proof: watch the counter stop dead during the blocking run and keep ticking throughout the yielded run.

**Blocking panel** — calls `runBlocking()`, a plain `for` loop over all 5 M items. The entire loop is a single task. The heartbeat freezes, the page is unresponsive, and any clicks or scrolls during this window are queued (or dropped). After the loop finishes the browser unfreezes and the result appears.

**Yielded panel** — calls `runYielded()`, which:
1. Processes 50 000 items (one chunk).
2. Awaits `scheduler.postTask(() => {}, { priority: 'background' })` — this completes the current task and schedules the continuation as a new background-priority task, letting higher-priority tasks (paint, input) run first.
3. Repeats until all items are processed.
A progress bar updates after each chunk because the UI can actually paint between chunks. The heartbeat keeps ticking. The page stays interactive.

**Stats shown** — wall-clock time and the maximum per-chunk block time. The blocking approach shows one number for both (the whole duration is one block). The yielded approach shows a much smaller per-chunk number (~the time to process 50 k items), confirming no single task exceeds the 50 ms budget.

**Chunk size matters** — 50 k items per chunk is a heuristic chosen to stay under 16 ms (one frame). If your chunks are too large, tasks still go long; too small and the yield overhead dominates. In production, measure with `performance.now()` inside the chunk loop and size accordingly.

## Tools

- **React (`useState`, `useCallback`, `useRef`)** — drives the side-by-side panels and progress updates; each `setProgress` call inside the yield loop causes a re-render only because the main thread has returned to the event loop.
- **`scheduler.postTask`** — the primary yield primitive; use it when you need priority control over resumed work. Available in Chrome 94+, behind a flag or polyfill elsewhere.
- **`scheduler.yield()`** — cleaner sugar for postTask with inherited priority; use it in Chrome 129+ when priority inheritance is what you want (a background task's continuations stay background).
- **`setTimeout(fn, 0)`** — the universal fallback yield; always works, no priority concept, minimum ~1 ms delay per yield.
- **`requestAnimationFrame`** — used here as the "alive" heartbeat; also use it in production when you want to batch DOM mutations to coincide with the browser's paint cycle.
- **Chrome DevTools → Performance panel** — record a profile, look for red "Long task" bars in the Main thread track. Click one to see its flame chart. This is the first tool to reach for when INP is high.
- **DevTools → Performance Insights / Interactions track** — shows each user interaction alongside the tasks that delayed its response; directly maps to INP.
- **Chrome DevTools → Performance Monitor** — live overlay showing JS heap, DOM nodes, and layouts/sec; use it to spot runaway heap growth or layout thrashing during heavy computation.
- **`performance.mark` / `performance.measure`** — instrument chunk boundaries to measure actual per-chunk duration in production; feed the data to your RUM pipeline to catch regressions.
- **web-vitals library** — collects real INP from real users; pair with percentile dashboards (p75, not average) to know whether time-slicing improvements are actually landing in the field.
- **Lighthouse (CLI or DevTools)** — flags long tasks in the "Avoid long main-thread tasks" audit; run in CI to catch regressions before they reach users.
