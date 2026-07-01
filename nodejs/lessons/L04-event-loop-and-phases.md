# The Event Loop and Its Phases
> **The scheduler is not magic**: Node's apparent concurrency is a deterministic, phase-driven loop you can reason about line by line.

**Tier:** Intermediate  ·  **Lesson handle:** Predict the exact output order of a script that interleaves `setTimeout(0)`, `setImmediate`, `process.nextTick`, a resolved Promise, and synchronous logs — then run it and explain every line of the ordering from the phase model.

---

## Intuition

Imagine a chef working alone in a kitchen. She has a single pair of hands — she can only do one thing at a time. But she's brilliant at *interleaving* work: she starts the pasta water, then preps vegetables while it heats, then stirs the sauce while the pasta cooks. From a diner's perspective, everything arrives nearly together. No magic — just disciplined scheduling.

Node's event loop is that chef. Your JavaScript code is one of her hands — she only picks it up when it has something concrete to do. While JavaScript is idle, libuv (Node's C layer) watches I/O, timers, and OS signals in the background. When something is ready, she picks JavaScript back up, runs the relevant callback to completion, then checks her list again.

The crucial word is *to completion*. The chef does not put down a knife mid-chop to stir the sauce. JavaScript runs until it voluntarily yields — by returning from a callback, resolving a promise chain, or finishing a module. There is no preemption. This is both Node's great strength (no data races, no locks) and its central constraint (one long-running task blocks everything else).

The event loop is that checklist. It has specific phases, executed in order, each phase draining its own queue before the loop advances. Understanding those phases is what separates engineers who debug ordering surprises in five minutes from those who spend five hours adding random `await`s hoping things sort themselves out.

---

## What's Actually Happening

### The libuv loop, phase by phase

libuv implements the event loop as a cycle through six named phases. Each iteration of the cycle is sometimes called a **tick** (though "tick" is overloaded — see the Pitfalls section). The phases, in order:

```
  ┌─────────────────────────────────┐
  │           timers                │  ← setTimeout / setInterval callbacks
  └──────────────┬──────────────────┘
                 │
  ┌──────────────▼──────────────────┐
  │       pending callbacks         │  ← deferred I/O error callbacks
  └──────────────┬──────────────────┘
                 │
  ┌──────────────▼──────────────────┐
  │        idle / prepare           │  ← internal libuv use only
  └──────────────┬──────────────────┘
                 │
  ┌──────────────▼──────────────────┐
  │            poll                 │  ← retrieve new I/O events; block here if idle
  └──────────────┬──────────────────┘
                 │
  ┌──────────────▼──────────────────┐
  │            check                │  ← setImmediate callbacks
  └──────────────┬──────────────────┘
                 │
  ┌──────────────▼──────────────────┐
  │        close callbacks          │  ← socket.on('close', ...) etc.
  └─────────────────────────────────┘
         then back to timers ↑
```

**Timers phase**: Checks the min-heap of scheduled timers. Any timer whose delay has elapsed fires here. "Elapsed" means *at least* the delay has passed — not exactly. The OS scheduler and previous phases can push a timer callback later than requested. `setTimeout(fn, 0)` means "fire as soon as possible after the poll phase completes and at least 0 ms have elapsed," not "fire right now."

**Pending callbacks phase**: Fires I/O callbacks that were deferred from the previous loop iteration — mostly TCP error callbacks on some platforms. You rarely interact with this directly.

**Idle / prepare**: Internal only. Skip it.

**Poll phase**: The heart of the loop. Two jobs: execute I/O callbacks that are ready (file reads, network data, etc.), and then — if there are no timers ready and no `setImmediate` callbacks queued — block and wait for new I/O events up to a computed timeout. This blocking is what lets Node sleep without burning CPU while waiting for a database response.

**Check phase**: Runs all `setImmediate` callbacks. This always runs *after* the poll phase in the same loop iteration, which is why `setImmediate` reliably fires before timers when both are scheduled from within an I/O callback (more on this below).

**Close callbacks**: Fires `'close'` event handlers — e.g., when a socket is destroyed abruptly.

### The two-tier scheduling system: macrotasks vs microtasks

The phases above are the **macrotask** layer. They describe when callbacks queued by timer and I/O APIs fire.

But there is a second, higher-priority layer: the **microtask queue**. Microtasks run *between* macrotask callbacks — specifically, after each individual callback in any phase completes, before the loop advances to the next phase or picks the next callback.

Node's microtask queue actually has two sub-queues, processed in this order:

1. **`process.nextTick` queue** — highest priority. These drain completely before anything else.
2. **Promise microtask queue** — `.then()` handlers, `await` continuations, `queueMicrotask()` calls.

Both queues drain fully before the event loop moves forward. If a `nextTick` callback schedules another `nextTick`, that new one also runs before any Promise microtask. If a Promise `.then` schedules another `.then`, that also runs before the loop advances. Only when both queues are completely empty does the loop continue to the next phase (or pick the next macrotask callback within the current phase).

### The concrete execution model

When Node starts your script:

1. The entire top-level module code runs synchronously. This is not "inside the event loop" — it is the synchronous setup phase. The loop has not started yet.
2. As top-level code runs, it may schedule things: `setTimeout`, `setImmediate`, `process.nextTick`, Promise chains.
3. When top-level code finishes, Node drains the `nextTick` queue, then the Promise microtask queue.
4. Then the event loop starts — timers phase, poll phase, check phase, etc.

This matters for understanding the famous ordering puzzle.

### The ordering puzzle — fully worked

Here is the canonical snippet every Node engineer should be able to explain cold:

```js
console.log('1: sync start');

setTimeout(() => console.log('5: setTimeout 0'), 0);

setImmediate(() => console.log('6: setImmediate'));

Promise.resolve().then(() => console.log('4: Promise.then'));

process.nextTick(() => console.log('3: nextTick'));

console.log('2: sync end');
```

Run this. The output is deterministic:

```
1: sync start
2: sync end
3: nextTick
4: Promise.then
5: setTimeout 0
6: setImmediate
```

Here is the line-by-line accounting:

**Lines 1 and 2** (`sync start`, `sync end`): Top-level synchronous code runs immediately. Nothing unusual.

**`setTimeout(fn, 0)`**: Registers a timer in libuv's heap. It will not fire until the timers phase.

**`setImmediate(fn)`**: Queues a callback for the check phase.

**`Promise.resolve().then(fn)`**: The promise is already resolved, so `fn` is immediately enqueued on the Promise microtask queue.

**`process.nextTick(fn)`**: Enqueues `fn` on the nextTick queue.

After top-level code finishes, Node processes microtasks before entering the loop:

**Line 3** (`nextTick`): The nextTick queue drains first. One item — fires.

**Line 4** (`Promise.then`): The Promise microtask queue drains next. One item — fires.

Now the event loop starts:

**Timers phase**: The `setTimeout(0)` timer — has at least 0 ms elapsed? Almost certainly yes at this point.

**Line 5** (`setTimeout 0`): Fires.

After this macrotask callback completes, microtask queues are checked again (empty here), then the loop advances.

**Poll phase**: No pending I/O. Checks whether `setImmediate` is queued — yes. So it does not block; it moves on to check.

**Check phase**:

**Line 6** (`setImmediate`): Fires.

### Why `setTimeout(0)` vs `setImmediate` ordering is uncertain *outside* an I/O callback

From top-level code (as above), `setTimeout(0)` fires before `setImmediate` because the loop starts at the timers phase. But there is a subtle uncertainty: if the system clock resolution means 0 ms has not technically elapsed by the time the timers phase runs, `setTimeout` *could* fire in the next loop iteration — meaning `setImmediate` would fire first.

In practice, the ordering shown above is nearly always what you see. But the Node.js documentation explicitly says it is non-deterministic from the main module.

From *within an I/O callback*, however, it is fully deterministic: `setImmediate` always fires before `setTimeout`. Why? Because when the I/O callback fires (poll phase), the check phase is next — so `setImmediate` fires this iteration. The timers phase already passed this iteration, so `setTimeout` must wait for the next loop iteration's timers phase.

```js
const fs = require('fs');

fs.readFile(__filename, () => {
  setTimeout(() => console.log('timer'), 0);
  setImmediate(() => console.log('immediate'));
});
// Output is always:
// immediate
// timer
```

### `process.nextTick` — power and danger

`process.nextTick` does not actually schedule on the next "tick" of the event loop. It schedules before the event loop advances at all. It is the highest-priority scheduling primitive available to JavaScript code.

This is powerful for: ensuring a callback fires after the current call stack unwinds but before any I/O or timers; emitting events in a constructor without the listener having had a chance to attach yet (the classic EventEmitter pattern from L05).

It is dangerous because it can starve the event loop:

```js
function infinite() {
  process.nextTick(infinite); // recursively re-schedules
}
infinite();
// The timers phase, poll phase, check phase — none ever run.
// setTimeout, setImmediate, I/O callbacks — all starved.
```

Node has a `--max-old-space-size`-style limit on nextTick queue depth in some older versions, but the conceptual problem remains: a nextTick loop blocks everything. Use `setImmediate` for recursion if you need to yield to I/O between iterations.

### Why a long synchronous task blocks everything

The event loop picks up a callback and runs it to completion. If that callback takes 2 seconds (parsing a huge JSON blob, computing a Fibonacci number, synchronous regex on a large string), nothing else runs for those 2 seconds. Not timers, not I/O callbacks, not HTTP requests to your server.

This is Node's core scalability constraint. A single long-running synchronous operation kills concurrency. The fix is not more async wrapping — `async function` does not make CPU work concurrent. The fix is Worker Threads (L08) or breaking the work into smaller chunks yielded across event loop iterations via `setImmediate`.

### CPU-bound vs I/O-bound work

**I/O-bound**: your code waits for the network, disk, or database. The event loop parks in the poll phase while libuv handles the wait. Your JavaScript thread is free. Node shines here with zero effort.

**CPU-bound**: your code computes. The JavaScript thread is occupied. The event loop cannot advance. Other connections starve. Node does not shine here by default — you need Worker Threads or off-loading to a subprocess.

A common mistake: wrapping CPU work in a Promise does not help. `new Promise(resolve => { doHeavyComputation(); resolve(); })` runs `doHeavyComputation` synchronously, blocking the loop just as badly. Promises describe *when to continue after* an async operation; they do not create async out of sync.

### How timers are approximate

`setTimeout(fn, 100)` means "call fn no sooner than 100 ms from now." The actual delay depends on:

- The granularity of the system timer (often ~1–15 ms on Linux/Windows).
- How long the current poll phase blocks for I/O.
- How many callbacks ran in the current phase before the loop got to the timers phase.
- Whether the process is under CPU load.

Do not rely on timer precision for anything that matters. For performance-sensitive scheduling, measure wall time inside the callback and adjust accordingly.

---

## The Workflow (copy this)

Use this procedure whenever you need to reason about execution order:

1. **Identify all synchronous code.** Everything at the top level and everything called synchronously from there runs first, in order. Write it down.

2. **Identify all `process.nextTick` calls.** These run after the current call stack clears, before any Promise microtasks, before the loop advances. Note which phase or callback scheduled them.

3. **Identify all Promise microtasks** (`.then`, `await` continuations, `queueMicrotask`). These run after the nextTick queue drains, before the loop advances.

4. **Identify macrotasks by phase:**
   - Timers (`setTimeout`, `setInterval`) → timers phase
   - I/O callbacks → poll phase
   - `setImmediate` → check phase
   - `'close'` events → close callbacks phase

5. **Simulate the loop iteration by iteration:**
   - Start of top-level: run sync code → drain nextTick → drain Promise microtasks.
   - Loop begins: timers phase → (drain microtasks after each callback) → poll phase → (drain microtasks after each callback) → check phase → ...
   - After each individual callback completes: drain nextTick → drain Promise microtasks → continue in the same phase.

6. **Check for starvation traps:** Any `nextTick` or Promise chain that recursively reschedules itself will prevent the loop from advancing.

7. **Write down your predicted order, then run the script.** If the output surprises you, add `process.nextTick(() => console.log('--- nextTick drain'))` sentinels to confirm where the boundaries fall.

---

## Produce the Artifact

Save this as `event-loop-lab.js` and work through it step by step. **Before running**, write down your predicted output on paper.

```js
// event-loop-lab.js
// Task: predict the output, then run it, then explain each line.

console.log('A');

setTimeout(() => {
  console.log('B');
  process.nextTick(() => console.log('C'));
  Promise.resolve().then(() => console.log('D'));
}, 0);

setImmediate(() => {
  console.log('E');
});

process.nextTick(() => {
  console.log('F');
  process.nextTick(() => console.log('G'));
});

Promise.resolve()
  .then(() => {
    console.log('H');
    return Promise.resolve();
  })
  .then(() => console.log('I'));

console.log('J');
```

**Your prediction worksheet:**

```
Sync phase:    ___  ___
nextTick:      ___  ___   (including nested)
Promise micro: ___  ___   (including chained .then)
Loop start:
  timers:      ___
    post-B microtasks: ___  ___
  poll:        (no I/O)
  check:       ___
Final order:   ___ ___ ___ ___ ___ ___ ___ ___ ___
```

**Expected output** (verify by running `node event-loop-lab.js`):

```
A
J
F
G
H
I
B
C
D
E
```

**Full accounting:**

- `A`, `J`: synchronous, in order.
- `F`: nextTick queue drains first after sync. F is queued.
- `G`: F's callback queues another nextTick. nextTick queue is not done — G fires before any Promise.
- `H`: Promise microtask queue. H is queued.
- `I`: H's `.then` schedules another `.then`. That new `.then` runs in the same microtask drain — I fires.
- Now the event loop starts. Timers phase: `setTimeout(0)`.
- `B`: timer callback fires.
- After B completes, microtasks drain: C (nextTick) fires, then D (Promise) fires.
- Poll phase: no I/O. setImmediate is queued, so no blocking.
- Check phase: `setImmediate`.
- `E`: fires.

**Extension exercises:**

1. Move the `setImmediate` inside the `setTimeout` callback. How does the order change?
2. Add `setInterval(() => console.log('tick'), 0)` and call `clearInterval` inside the first tick. Where does `tick` appear?
3. Add a `fs.readFile(__filename, cb)` and schedule both `setTimeout(0)` and `setImmediate` inside `cb`. Confirm `setImmediate` always fires first from an I/O callback.

---

## Pitfalls

### Pitfall 1: Calling `nextTick` "a tick of the event loop"

The name is misleading. `process.nextTick` fires before the loop advances — not on the next iteration. A "tick" in casual usage means an event loop iteration; `nextTick` fires before that. Mentally rename it "before the loop moves" to avoid confusion.

**Fix:** When you mean "next event loop iteration," use `setImmediate`. When you mean "before any I/O, synchronously after this call stack," use `nextTick` — but use it sparingly.

---

### Pitfall 2: Believing `async function` makes CPU work non-blocking

```js
// This still blocks the event loop for the full duration.
async function heavy() {
  const result = doExpensiveComputation(); // synchronous!
  return result;
}
```

`async` / `await` is syntactic sugar for Promise chains. It does not move work off the main thread. An `await` only yields the event loop at the point where it suspends waiting for a pending promise — not during synchronous code execution.

**Fix:** For CPU-heavy work, use Worker Threads (L08). For yielding in a long loop, use `setImmediate` to break the work across loop iterations:

```js
function processChunk(items, idx) {
  if (idx >= items.length) return;
  doWork(items[idx]);
  setImmediate(() => processChunk(items, idx + 1)); // yields after each item
}
```

---

### Pitfall 3: Recursive `nextTick` starvation

```js
function tick() {
  process.nextTick(tick);
}
tick();
// setTimeout, setImmediate, I/O — nothing ever fires.
```

The nextTick queue drains completely before the loop advances. If it is never empty, the loop never advances. This is a hard freeze, not a gradual slowdown.

**Fix:** Use `setImmediate` for recursion. `setImmediate` fires in the check phase, giving the rest of the loop phases a chance to run between iterations.

---

### Pitfall 4: Expecting `setTimeout(fn, 0)` to be instant

```js
const start = Date.now();
setTimeout(() => {
  console.log(`fired after ${Date.now() - start}ms`);
}, 0);
```

On many systems you will see 1–15 ms even with delay 0. The minimum timer resolution varies by OS, Node version, and system load.

**Fix:** Never depend on timer precision. If you need "as soon as possible after I/O," use `setImmediate`. If you need "after the current call stack," use `nextTick`.

---

### Pitfall 5: Assuming `setImmediate` vs `setTimeout(0)` order from the main module

From top-level code, the order between these two is implementation-defined and may vary across Node versions or system timer resolution. From inside an I/O callback, `setImmediate` is always first — that is guaranteed.

**Fix:** If you care about relative ordering, run your scheduling from inside an I/O callback, or use `nextTick`/Promise microtasks to get predictable high-priority scheduling.

---

### Pitfall 6: Unhandled rejections and the event loop

An unhandled Promise rejection does not crash immediately. It is reported asynchronously, on the next microtask drain or at process exit (depending on Node version and configuration). This means your loop can continue for a while after a "fatal" rejection, executing callbacks in a partially broken state.

**Fix:** Always attach `.catch()` or wrap `await` in `try/catch`. In L07 (Error Handling), this is covered in depth.

---

### Pitfall 7: Long-running I/O callbacks still block

A common misconception: "I/O is non-blocking, so my callback is non-blocking." The I/O *wait* is non-blocking. But once the data arrives and your callback fires, it runs synchronously to completion. A callback that parses 50 MB of JSON from a file read blocks the event loop for the duration of the parse.

**Fix:** Stream large payloads (L06) rather than buffering them. For parsing, consider off-loading to a Worker Thread.

---

## Terms Used

**Event loop**: The cycle implemented by libuv that repeatedly checks for and dispatches events (I/O completions, timers, signals) to JavaScript callbacks.

**Phase**: One of the six stages the event loop visits in order each iteration: timers, pending callbacks, idle/prepare, poll, check, close callbacks.

**Macrotask**: A callback that runs in one of the event loop phases — timer callbacks, I/O callbacks, `setImmediate` callbacks, close callbacks. Also called "tasks" in browser terminology.

**Microtask**: A high-priority callback that runs after the current macrotask callback completes but before the event loop advances. Includes `process.nextTick` callbacks and Promise microtasks.

**`process.nextTick`**: Schedules a callback on the nextTick queue, which drains before the Promise microtask queue and before the event loop advances. Highest-priority scheduling primitive in Node.

**Poll phase**: The event loop phase that retrieves completed I/O events and executes their callbacks. If idle, blocks here waiting for I/O up to a computed timeout.

**Check phase**: The event loop phase that executes `setImmediate` callbacks, always after poll.

**`setImmediate`**: Schedules a callback for the check phase of the current or next loop iteration.

**Starvation**: Condition where one queue (e.g., the nextTick queue) never empties, preventing the event loop from advancing to other phases.

**Backpressure**: (Introduced here conceptually; covered fully in L06.) The mechanism by which a consumer signals a producer to slow down to avoid memory exhaustion.

**libuv**: The C library that implements Node's event loop, async I/O, and thread pool. Provides the cross-platform abstraction for OS-level I/O operations.

**V8**: Google's JavaScript engine that compiles and executes your JavaScript. Handles the call stack, garbage collection, and JIT compilation. Does not know about the event loop — that is libuv's domain.

**Call stack**: The synchronous execution stack. JavaScript runs one frame at a time. When the stack is empty, the event loop can deliver the next callback.

**Non-blocking I/O**: I/O operations where the calling thread does not wait for the operation to complete. libuv submits the operation to the OS and continues. When the OS signals completion, libuv queues the callback for the poll phase.

**CPU-bound**: Work that occupies the JavaScript thread with computation rather than waiting for I/O. Blocks the event loop.

**I/O-bound**: Work that spends most of its time waiting for I/O. The JavaScript thread is free while waiting; the event loop delivers the callback when I/O completes.

**`queueMicrotask`**: Web-standard API (also available in Node) to enqueue a function on the Promise microtask queue. Lower priority than `process.nextTick`, same priority as Promise `.then`.

---

## Going Deeper

### What to study next

**Node.js official documentation — "The Node.js Event Loop"**: The official guide at nodejs.org is authoritative and regularly updated. It covers the same phases with Node-version-specific nuances. Always cross-check version notes — behavior around `nextTick` priority relative to Promise microtasks changed between Node 10 and Node 11.

**libuv design overview**: The libuv documentation at libuv.org explains the underlying C loop, the thread pool, and how different platforms (Linux epoll, macOS kqueue, Windows IOCP) map to the same phase model. Not required for most application work, but invaluable for understanding *why* the abstractions have the shapes they do.

**`clinic.js` and `0x`**: Tools for profiling event loop lag and flame-graphing CPU usage. You will use these in L09 (Memory, Profiling, and Performance).

**The WHATWG HTML spec on event loop**: Browsers have their own event loop with similar concepts (task queue, microtask queue) but different phases. If you ever need to reason about browser vs Node ordering differences — e.g., `queueMicrotask` behavior — this is the reference.

### Measuring event loop lag

A production-grade Node service should monitor event loop lag — the difference between when a timer *should* fire and when it actually does. High lag means your loop is saturated with synchronous work.

A simple probe:

```js
function measureLag(expectedMs = 100) {
  const start = Date.now();
  setTimeout(() => {
    const lag = Date.now() - start - expectedMs;
    console.log(`event loop lag: ${lag}ms`);
    measureLag(expectedMs);
  }, expectedMs);
}
measureLag();
```

In a healthy process this should be under a few milliseconds. Spikes to tens or hundreds of milliseconds indicate blocking work — the exact problem this lesson equips you to find.

### Bridge to the next rung

L05 (Core APIs: fs, http, Buffers, and EventEmitter) grounds this phase model in concrete standard library usage. You will see how `fs.readFile` queues its callback in the poll phase, how `http.Server` emits events across multiple loop iterations, and how EventEmitter's synchronous `emit` interacts with the call stack and microtask queues. The sharp `'error'`-event edge — what happens when an EventEmitter emits `'error'` with no listener attached — makes no sense without the execution model you now have.
