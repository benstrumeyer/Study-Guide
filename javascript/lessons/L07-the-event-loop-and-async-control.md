# L07 — The Event Loop and Async Control Flow
> **One stack, two queues**: JavaScript's concurrency model explained from the ground up so you can predict and control async behavior.

**Tier:** Advanced  ·  **Lesson handle:** Order the output of a snippet mixing synchronous logs, `setTimeout(…, 0)`, and resolved-promise `.then` callbacks BEFORE running it and justify the sequence via the queues, then refactor a serial chain of awaited independent calls into a correct parallel `Promise.all` version.

---

## Intuition

Picture a busy short-order cook working alone at a diner counter. There is exactly one cook, one set of hands, one griddle — work cannot happen in parallel. Customers hand in tickets (your JavaScript code calling functions). The cook finishes each ticket completely before picking up the next one. That is the **call stack**: one thing at a time, run to completion.

But the cook also has two trays of waiting orders beside the griddle.

The **left tray** holds high-priority follow-ups: "when you flip that pancake, immediately add butter." These are notes the cook left themselves mid-task. The cook checks this tray and clears every single item on it before even glancing at anything else.

The **right tray** holds new customer orders that arrived while the cook was busy: "table 4 wants eggs." These only get picked up when the left tray is completely empty and the griddle is clear.

In JavaScript:

- The **call stack** is the cook's hands — one frame executes at a time.
- The **microtask queue** is the left tray — Promise `.then` callbacks, `queueMicrotask`, `MutationObserver`. The engine drains this queue completely after every task before moving on.
- The **macrotask queue** (also called the task queue or callback queue) is the right tray — `setTimeout`, `setInterval`, I/O callbacks, UI events. Each iteration of the event loop picks exactly one macrotask, runs it to completion, then drains microtasks again before picking the next one.
- The **event loop** is the cook's rhythm: check the griddle → clear left tray → pick one right-tray item → repeat.

This single mental model explains every async ordering puzzle you will ever encounter.

---

## What's actually happening

### The call stack

JavaScript engines maintain a stack of execution contexts. When you call a function, a new frame is pushed. When it returns, the frame is popped. The global script itself is the bottom frame. "Run to completion" means: once the engine picks up a task, it runs until the stack is empty — no other code can interrupt it mid-execution (barring engine internals like GC, which are invisible to your code).

```js
function a() { b(); }
function b() { console.log('b'); }
a();
// Stack frames, bottom to top: [global] → [a] → [b]
// b prints, pops; a returns, pops; global finishes.
```

### The event loop tick

One iteration of the event loop looks like this (simplified):

1. Pick one macrotask from the macrotask queue and push it onto the stack.
2. Run it to completion (stack empties).
3. Drain the **entire** microtask queue — run each microtask to completion, and if a microtask enqueues another microtask, that new one also runs before any macrotask is picked.
4. Optionally: perform a render step (browser only, between tasks, if the display needs updating).
5. Go back to step 1.

The crucial asymmetry: **microtasks are drained exhaustively after every task, even if they keep spawning new microtasks.** A macrotask must wait until the microtask queue is empty.

### Macrotasks vs microtasks — the complete list

| Source | Queue |
|---|---|
| `setTimeout(fn, delay)` | Macrotask |
| `setInterval(fn, delay)` | Macrotask |
| I/O callbacks (Node: file, network) | Macrotask |
| UI events (click, keydown) | Macrotask |
| `setImmediate` (Node only) | Macrotask (check phase) |
| `Promise.then / .catch / .finally` | Microtask |
| `async/await` (the resume after `await`) | Microtask |
| `queueMicrotask(fn)` | Microtask |
| `MutationObserver` callback | Microtask |

### Promises as state machines

A `Promise` is an object in one of three states:

- **Pending** — the initial state; the outcome is not yet known.
- **Fulfilled** — the operation succeeded; the promise holds a value.
- **Rejected** — the operation failed; the promise holds a reason.

Transitions are one-way: a settled promise (fulfilled or rejected) can never change state. This is what makes promise chaining predictable — once a promise settles, every `.then` or `.catch` registered on it is enqueued as a microtask immediately. Even if you register `.then` on an already-resolved promise, the callback is still enqueued asynchronously (not called inline):

```js
const p = Promise.resolve(42);
p.then(v => console.log('then:', v));
console.log('after .then registration');
// Output:
// after .then registration
// then: 42
```

Even though the promise is already resolved, `.then` defers to the microtask queue.

### async/await is syntactic sugar

`async function` returns a Promise. `await expr` suspends the function, enqueues the resumption as a microtask once `expr` settles, and yields control back to the event loop. Everything after an `await` is effectively a `.then` callback — it runs as a microtask, not synchronously.

```js
async function greet() {
  console.log('A');
  await Promise.resolve();
  console.log('C');  // microtask resume
}

console.log('before');
greet();
console.log('B');
// Output: before → A → B → C
```

`A` is synchronous (inside `greet` before the `await`). After `await`, control returns to the caller, which logs `B`. Then the microtask fires and logs `C`.

### Predicting interleaved output — the mental model in practice

```js
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => console.log('3'));

console.log('4');
```

Walk through it:

1. **Sync phase (the current task):**
   - `console.log('1')` — prints `1`.
   - `setTimeout(…, 0)` — schedules `() => console.log('2')` as a macrotask. It will not run yet.
   - `Promise.resolve().then(…)` — the promise is already resolved, so `.then` callback is enqueued as a microtask immediately.
   - `console.log('4')` — prints `4`.
   - Stack is now empty. The current task is done.

2. **Drain microtasks:**
   - Microtask queue has one item: `() => console.log('3')`. It runs. Prints `3`. Queue empty.

3. **Pick next macrotask:**
   - `() => console.log('2')` runs. Prints `2`.

**Output: `1 → 4 → 3 → 2`**

The key insight: `3` (Promise) always beats `2` (setTimeout) even though both were scheduled during the same synchronous execution, because microtasks drain before macrotasks are picked.

### Concurrent composition

When you have multiple independent async operations, running them serially with `await` wastes time:

```js
// Serial — total time ≈ sum of all durations
async function serial() {
  const a = await fetchA();  // waits 300ms
  const b = await fetchB();  // waits 200ms — only STARTS after A finishes
  return [a, b];             // total: ~500ms
}
```

`Promise.all` starts all promises simultaneously and resolves when all settle:

```js
// Parallel — total time ≈ max of all durations
async function parallel() {
  const [a, b] = await Promise.all([fetchA(), fetchB()]);
  return [a, b];  // total: ~300ms
}
```

The four static composition methods and when to reach for each:

| Method | Resolves when | Rejects when | Use case |
|---|---|---|---|
| `Promise.all(arr)` | All fulfill | Any one rejects | Need all results; failure is fatal |
| `Promise.allSettled(arr)` | All settle (either way) | Never | Need all outcomes; partial failure is OK |
| `Promise.race(arr)` | First settles (fulfill or reject) | First settles with rejection | Timeout pattern; first-response wins |
| `Promise.any(arr)` | First fulfills | All reject (`AggregateError`) | Try multiple sources; first success wins |

---

## The workflow (copy this)

**Step 1 — Read the snippet, label each line's destination before running it.**

For every line, classify it as: sync (runs now), microtask (Promise/await), or macrotask (setTimeout/I/O). Write the labels as comments.

**Step 2 — Simulate the event loop on paper.**

```
Task 1 (script):  run all sync lines in order
  → end of task: drain microtask queue (FIFO)
Task 2 (first macrotask): run, then drain microtasks
...
```

**Step 3 — Verify by running the snippet.**

If your prediction was wrong, identify which queue you mis-classified and re-read the rules.

**Step 4 — Audit your async functions for serial awaits.**

Search for patterns like:
```js
const a = await x();
const b = await y();  // is y() independent of a? → parallelize
```

**Step 5 — Refactor independent awaits to `Promise.all`.**

```js
const [a, b] = await Promise.all([x(), y()]);
```

**Step 6 — Handle errors explicitly.**

With `Promise.all`, a single rejection rejects the whole array. Decide: use `try/catch` around the `await Promise.all`, or switch to `Promise.allSettled` if partial failure is acceptable.

---

## Produce the artifact

### Part A — Predict the output (do this before running)

```js
console.log('start');

setTimeout(() => {
  console.log('timeout 1');
  Promise.resolve().then(() => console.log('timeout 1 inner promise'));
}, 0);

Promise.resolve()
  .then(() => {
    console.log('promise 1');
    return Promise.resolve();
  })
  .then(() => console.log('promise 2'));

setTimeout(() => console.log('timeout 2'), 0);

console.log('end');
```

Before running this, write out the expected output line by line and explain which queue each log comes from and in what order the queues are drained. There are six log statements — predict all six.

**Hint:** Notice that `promise 2` depends on the return value of `promise 1`'s handler — that extra `.then` hop adds one more microtask enqueue cycle. And `timeout 1 inner promise` is a microtask enqueued *during* a macrotask — it drains before `timeout 2` is picked up.

**Expected output:**
```
start
end
promise 1
promise 2
timeout 1
timeout 1 inner promise
timeout 2
```

Work through why each line appears where it does. If you got it right without peeking, you own this mental model.

### Part B — Refactor serial to parallel

Here is a function that fetches a user's profile, their list of posts, and their follower count from three independent API endpoints:

```js
// BEFORE — needlessly serial
async function loadDashboard(userId) {
  const profile  = await fetchProfile(userId);   // ~400ms
  const posts    = await fetchPosts(userId);     // ~300ms
  const followers = await fetchFollowers(userId); // ~200ms

  return { profile, posts, followers };
}
```

**Your task:**

1. Identify that all three fetches are independent (none depends on the result of another).
2. Rewrite `loadDashboard` using `Promise.all` so all three start simultaneously.
3. Add a `try/catch` so a rejection from any one call is surfaced cleanly rather than becoming an unhandled rejection.
4. Write a second version using `Promise.allSettled` that returns partial results when one call fails, so the dashboard renders with whatever it has.

**Skeleton to fill in:**

```js
// Version 1: all-or-nothing
async function loadDashboard(userId) {
  try {
    const [profile, posts, followers] = await Promise.all([
      /* your calls here */
    ]);
    return { profile, posts, followers };
  } catch (err) {
    // What do you do here? Re-throw? Return a default shape? Log?
  }
}

// Version 2: partial results OK
async function loadDashboardPartial(userId) {
  const results = await Promise.allSettled([
    /* your calls here */
  ]);

  // results is an array of { status: 'fulfilled'|'rejected', value?, reason? }
  // Map it to a dashboard shape that indicates which pieces are missing.
  const [profileResult, postsResult, followersResult] = results;

  return {
    profile:   profileResult.status === 'fulfilled' ? profileResult.value : null,
    // fill in posts and followers the same way
  };
}
```

### Part C — Microtask starvation demonstration

Write a function that enqueues microtasks in a loop and observe that it can starve the macrotask queue:

```js
function microtaskBomb(n) {
  let count = 0;
  function scheduleNext() {
    if (count < n) {
      count++;
      queueMicrotask(scheduleNext);
    } else {
      console.log('microtasks done:', count);
    }
  }
  scheduleNext();
}

setTimeout(() => console.log('macrotask ran'), 0);
microtaskBomb(5);
console.log('sync done');
```

Predict the output. Then ask: what happens if you call `microtaskBomb(1_000_000)`? (The macrotask still cannot run until all microtasks finish — the browser tab may freeze while the microtask queue drains.)

---

## Pitfalls

### 1. Floating promises (fire and forget without handling rejection)

```js
// BAD — if doWork() rejects, the error is swallowed silently
async function handler() {
  doWork(); // missing await
  return 'done';
}
```

A promise that is not `await`ed and has no `.catch` becomes a floating promise. In Node, unhandled rejections emit a `unhandledRejection` event and can crash the process. In browsers, you get an uncaught promise error in the console.

**Fix:** Always `await`, chain `.catch()`, or deliberately store the promise if you want to handle it later.

```js
async function handler() {
  await doWork();  // rejection now propagates
  return 'done';
}
```

If fire-and-forget is intentional, be explicit:

```js
doWork().catch(err => logger.error('background task failed', err));
```

### 2. await inside a loop (serial when you wanted parallel)

```js
// BAD — each iteration waits for the previous
for (const id of ids) {
  const result = await fetch(id);  // serial!
  process(result);
}
```

**Fix:** Use `Promise.all` with `.map` to launch all requests simultaneously:

```js
const results = await Promise.all(ids.map(id => fetch(id)));
results.forEach(process);
```

If you need results processed as they arrive (not after all settle), use `Promise.allSettled` or a streaming approach. If you need to limit concurrency (e.g., max 3 at a time), use a concurrency-limiting utility rather than serial awaits.

### 3. Assuming setTimeout(fn, 0) runs immediately

`setTimeout(fn, 0)` does not mean "run right now." It means "put this in the macrotask queue after the current task and all pending microtasks complete." At minimum, the callback runs one full event loop iteration later — and if the microtask queue is busy, potentially much later.

**Fix:** Use `Promise.resolve().then(fn)` or `queueMicrotask(fn)` when you need to defer to the end of the current microtask drain, not to a future macrotask. Use `setTimeout` when you genuinely want to yield to rendering or other macrotasks.

### 4. Promise.all short-circuits on first rejection

```js
const results = await Promise.all([
  failingFetch(),  // rejects after 100ms
  slowFetch(),     // would fulfill after 500ms
]);
// The whole thing rejects after 100ms.
// slowFetch() is still running in the background but its result is lost.
```

This can cause resource leaks if the still-running promises do cleanup work.

**Fix:** Use `Promise.allSettled` when you want all outcomes regardless of individual failures. If you use `Promise.all` and some promises have cleanup logic, ensure the cleanup fires whether or not the aggregate promise is awaited.

### 5. Async functions that look synchronous

```js
async function getUser(id) {
  return users[id];  // synchronous lookup!
}

const user = getUser(1);
console.log(user);  // logs Promise { <fulfilled: {...}> }, not the user object
```

An `async` function always returns a Promise, even if it never uses `await` internally. The caller must `await` it.

**Fix:** Be consistent — if a function is `async`, always `await` its return value. If a function has no async work, don't mark it `async`.

### 6. Swallowed rejections in chains

```js
fetch('/api/data')
  .then(res => res.json())
  .then(data => process(data));
  // No .catch — rejection from any step is unhandled
```

**Fix:** Always terminate a `.then` chain with `.catch`:

```js
fetch('/api/data')
  .then(res => res.json())
  .then(data => process(data))
  .catch(err => console.error('Pipeline failed:', err));
```

Or use `async/await` with `try/catch`, which reads more naturally for multi-step flows.

### 7. try/catch does not catch rejected promises without await

```js
// BAD
function loadData() {
  try {
    return fetch('/api'); // not awaited — rejection escapes the try block
  } catch (err) {
    console.error(err); // never runs for fetch rejection
  }
}
```

`try/catch` only catches synchronous throws and rejections from `await`ed expressions. A non-awaited promise rejection flies right past the `catch`.

**Fix:** Either `await` inside the `try`, or attach `.catch` to the returned promise.

---

## Terms used

**Call stack** — The runtime data structure tracking which function is currently executing and which function called it. JavaScript has a single call stack; execution is single-threaded.

**Run to completion** — The guarantee that once a task starts executing on the call stack, no other JavaScript code can interrupt it until the stack is empty.

**Event loop** — The scheduling mechanism that repeatedly picks one macrotask, runs it to completion, drains the microtask queue, and repeats. It is the "loop" that keeps a JS program alive and responsive.

**Macrotask** (also: task) — A unit of work sourced from the macrotask queue: timer callbacks (`setTimeout`, `setInterval`), I/O callbacks, UI events. The event loop processes one macrotask per iteration.

**Microtask** — A unit of work sourced from the microtask queue: Promise reaction callbacks (`.then`, `.catch`, `.finally`), `queueMicrotask`, `MutationObserver`. The entire microtask queue is drained after every task, even if new microtasks are enqueued during draining.

**Microtask queue** — The queue holding microtasks, drained exhaustively after every task before the next macrotask is picked.

**Macrotask queue** — The queue (sometimes called the callback queue or task queue) holding macrotasks. The event loop picks exactly one per iteration.

**Promise** — An object representing the eventual completion or failure of an async operation, in one of three states: pending, fulfilled, or rejected.

**Pending** — The initial state of a Promise before it has settled.

**Fulfilled** — The state of a Promise that has resolved with a value.

**Rejected** — The state of a Promise that has failed with a reason (error).

**Settled** — A Promise that is either fulfilled or rejected (not pending). Settlement is permanent.

**Promise chaining** — Connecting multiple `.then` / `.catch` calls so each step receives the resolved value (or thrown error) from the previous step, creating a sequential async pipeline.

**async function** — A function declared with the `async` keyword. Always returns a Promise. Enables `await` inside its body.

**await** — An operator used inside `async` functions. Suspends the function until the awaited expression (Promise) settles, then resumes with the resolved value (or throws the rejection reason). The resumption is scheduled as a microtask.

**Floating promise** — A Promise that is not `await`ed and has no `.catch` handler, meaning rejections will be silently lost (or trigger unhandledRejection).

**Promise.all** — Static method that takes an array of promises and returns a new Promise that fulfills with an array of all values when every input fulfills, or rejects immediately when any input rejects.

**Promise.allSettled** — Static method that waits for all input promises to settle (regardless of outcome) and returns an array of result objects with `status`, `value`, and `reason` fields.

**Promise.race** — Static method that returns a Promise that settles with the outcome of whichever input promise settles first (fulfill or reject).

**Promise.any** — Static method that returns a Promise that fulfills with the first input to fulfill, or rejects with an `AggregateError` if all inputs reject.

**queueMicrotask** — Browser and Node API that directly enqueues a function as a microtask without going through the Promise machinery.

**Callback hell** — The deeply nested callback structure that emerges when sequential async operations are written with raw callbacks, making code hard to read and error-handle. Promises and async/await were designed to escape it.

**Concurrency** — Multiple operations in progress at the same time. JavaScript achieves concurrency through the event loop (interleaving tasks), not through threads.

**Parallelism** — True simultaneous execution on multiple CPU cores. JavaScript's main thread is not parallel (though Web Workers and worker_threads provide true parallelism for compute work).

---

## Going deeper

**Microtask starvation in the wild** — In production, recursive `queueMicrotask` loops (or Promise chains that never yield) can pin the event loop, freezing UI or blocking I/O callbacks. Profiling tools in DevTools (Performance tab, flame charts) show event loop utilization. Learn to read these before you build high-frequency async code.

**Node.js phases** — Node's event loop has distinct phases (timers, poll, check, close callbacks) with their own queues. `setImmediate` vs `setTimeout(fn, 0)` behavior differs depending on whether code runs inside or outside an I/O callback. The `process.nextTick` queue is drained even before the Promise microtask queue in Node. If you work in Node, read the official libuv event loop documentation.

**AbortController** — When you launch parallel work with `Promise.all`, you often want to cancel in-flight requests if one fails or if the user navigates away. `AbortController` and `AbortSignal` give you cancellation semantics for `fetch` and other cancelable async APIs.

**Concurrency limiting** — `Promise.all` over a large array launches all operations simultaneously, which can overwhelm a server or hit rate limits. Libraries like `p-limit` let you set a maximum number of concurrent operations. Understand the pattern even if you implement it from scratch: a semaphore that tracks active slots and queues excess work.

**Generators and async generators** — Rung 8 reveals that generators are the mechanical substrate beneath async/await: `async function` desugars to a state machine implemented with generator-like behavior. Understanding generators lets you build custom async iteration (reading a paginated API as an async iterable, streaming results one-at-a-time rather than waiting for all pages).

> **Bridge to L08:** You now understand how the event loop schedules async work. Rung 8 pulls back one more layer to show you *how JavaScript represents suspended execution* — generators — and how that mechanism powers both lazy sequences and async iteration, giving you tools to process infinite or slow data streams without blocking the event loop.
