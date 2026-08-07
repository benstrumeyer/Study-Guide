# The Event Loop and Its Phases
> **The scheduler is not magic**: Node's apparent concurrency is a deterministic, phase-driven loop you can reason about line by line.

**Tier:** Intermediate  ·  **Lesson handle:** Predict the exact output order of a script that interleaves `setTimeout(0)`, `setImmediate`, `process.nextTick`, a resolved Promise, and synchronous logs — then run it and explain every line of the ordering from the phase model.

---

## Intuition

Imagine a chef working alone in a kitchen. One pair of hands, one thing at a time — but she interleaves brilliantly: start the pasta water, prep vegetables while it heats, stir the sauce while the pasta cooks. From a diner's perspective everything arrives together. No magic — disciplined scheduling.

Node's event loop is that chef. While your JavaScript is idle, libuv (Node's C layer) watches I/O, timers, and OS signals. When something is ready, the relevant callback runs to completion, then the loop checks its list again.

The crucial phrase is *to completion*. The chef does not put down a knife mid-chop to stir the sauce. JavaScript runs until it voluntarily yields — by returning from a callback, resolving a promise chain, or finishing a module. There is no preemption. This is both Node's great strength (no data races, no locks) and its central constraint (one long-running task blocks everything else).

The loop's checklist has specific phases, executed in order, each draining its own queue before advancing. Knowing them is the difference between debugging an ordering surprise in five minutes and spending five hours adding random `await`s.

---

## What's Actually Happening

### The libuv loop, phase by phase

libuv implements the event loop as a cycle through six named phases. Each iteration is sometimes called a **tick** (though "tick" is overloaded — see Pitfalls). In order:

```mermaid
flowchart TD
    T["timers<br/><i>setTimeout / setInterval callbacks</i>"] --> P["pending callbacks<br/><i>deferred I/O error callbacks</i>"]
    P --> IP["idle / prepare<br/><i>internal libuv use only</i>"]
    IP --> PO["poll<br/><i>retrieve new I/O events; block here if idle</i>"]
    PO --> C["check<br/><i>setImmediate callbacks</i>"]
    C --> CL["close callbacks<br/><i>socket.on('close', ...) etc.</i>"]
    CL --> T
    T -.->|"after EVERY callback"| M["drain nextTick queue,<br/>then Promise microtasks"]
    PO -.->|"after EVERY callback"| M
    C -.->|"after EVERY callback"| M
```

**One loop iteration visits six phases in fixed order, and both microtask queues drain fully after every single callback in any phase.**

**Timers phase**: Checks the min-heap of scheduled timers. Any timer whose delay has elapsed fires here. "Elapsed" means *at least* the delay has passed — not exactly. `setTimeout(fn, 0)` means "fire as soon as possible once at least 0 ms have elapsed," not "fire right now."

**Pending callbacks phase**: Fires I/O callbacks deferred from the previous loop iteration — mostly TCP error callbacks on some platforms. You rarely interact with this directly.

**Idle / prepare**: Internal only. Skip it.

**Poll phase**: The heart of the loop. Two jobs: execute I/O callbacks that are ready (file reads, network data, etc.), and then — if no timers are ready and no `setImmediate` callbacks are queued — block and wait for new I/O events up to a computed timeout. This blocking is what lets Node sleep without burning CPU while waiting for a database response.

**Check phase**: Runs `setImmediate` callbacks. Always *after* the poll phase in the same iteration — which is why `setImmediate` reliably fires before timers when both are scheduled from within an I/O callback (more below).

**Close callbacks**: Fires `'close'` event handlers — e.g., when a socket is destroyed abruptly.

### The two-tier scheduling system: macrotasks vs microtasks

The phases above are the **macrotask** layer — when callbacks queued by timer and I/O APIs fire.

There is a second, higher-priority layer: the **microtask queue**. Microtasks run *between* macrotask callbacks — after each individual callback in any phase completes, before the loop picks the next callback or advances.

Node's microtask layer has two sub-queues, processed in this order:

1. **`process.nextTick` queue** — highest priority. Drains completely before anything else.
2. **Promise microtask queue** — `.then()` handlers, `await` continuations, `queueMicrotask()` calls.

Both queues drain fully before the loop moves forward. If a `nextTick` callback schedules another `nextTick`, the new one also runs before any Promise microtask. If a `.then` schedules another `.then`, that too runs in the same drain. Only when both queues are empty does the loop continue.

> **Common misconception:** "Microtasks run between event loop *phases*." No — in modern Node they run after **every individual macrotask callback**, even between two timer callbacks in the same timers phase. A `.then` scheduled inside timer A runs before timer B.

### The concrete execution model

When Node starts your script:

1. The entire top-level module code runs synchronously. This is not "inside the event loop" — the loop has not started yet.
2. As it runs, it may schedule things: `setTimeout`, `setImmediate`, `process.nextTick`, Promise chains.
3. When top-level code finishes, Node drains the `nextTick` queue, then the Promise microtask queue.
4. Then the event loop starts — timers phase, poll phase, check phase, etc.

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

Lines 1–4 are fully deterministic; lines 5 and 6 appear in this order nearly always (caveat in the next section):

```
1: sync start
2: sync end
3: nextTick
4: Promise.then
5: setTimeout 0
6: setImmediate
```

Line-by-line accounting:

**Lines 1 and 2**: Top-level synchronous code runs immediately.

**`setTimeout(fn, 0)`**: Registers a timer in libuv's heap; fires no earlier than the timers phase.

**`setImmediate(fn)`**: Queues a callback for the check phase.

**`Promise.resolve().then(fn)`**: Already resolved, so `fn` is enqueued on the Promise microtask queue.

**`process.nextTick(fn)`**: Enqueues `fn` on the nextTick queue.

After top-level code finishes, microtasks run before the loop starts:

**Line 3** (`nextTick`): nextTick queue drains first.

**Line 4** (`Promise.then`): Promise microtask queue drains next.

Now the event loop starts:

**Line 5** (`setTimeout 0`): Timers phase — at least 0 ms has elapsed, so it fires. Microtask queues are checked after the callback (empty here).

**Poll phase**: No pending I/O; `setImmediate` is queued, so the loop does not block.

**Line 6** (`setImmediate`): Check phase — fires.

### Why `setTimeout(0)` vs `setImmediate` ordering is uncertain *outside* an I/O callback

From top-level code, `setTimeout(0)` usually fires first because the loop starts at the timers phase. But if, due to timer resolution, the delay has not technically elapsed when the timers phase runs, `setTimeout` slips to the next iteration — and `setImmediate` fires first. The Node.js documentation explicitly calls this ordering non-deterministic from the main module.

From *within an I/O callback*, it is fully deterministic: `setImmediate` always fires before `setTimeout`. The I/O callback runs in the poll phase; check is next in the same iteration, while the timers phase already passed and must wait for the next one.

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

`process.nextTick` does not schedule on the next "tick" of the event loop. It schedules before the loop advances at all — the highest-priority scheduling primitive available to JavaScript code.

Powerful for: firing a callback after the current call stack unwinds but before any I/O or timers; emitting events in a constructor before the listener has had a chance to attach (the classic EventEmitter pattern from L05).

Dangerous because it can starve the event loop:

```js
function infinite() {
  process.nextTick(infinite); // recursively re-schedules
}
infinite();
// The timers phase, poll phase, check phase — none ever run.
// setTimeout, setImmediate, I/O callbacks — all starved.
```

Modern Node imposes no depth limit on the nextTick queue: a nextTick loop blocks everything, indefinitely. Use `setImmediate` for recursion if you need to yield to I/O between iterations.

### Why a long synchronous task blocks everything

The event loop picks up a callback and runs it to completion. If that callback takes 2 seconds (parsing a huge JSON blob, synchronous regex on a large string), nothing else runs for those 2 seconds. Not timers, not I/O callbacks, not HTTP requests to your server.

This is Node's core scalability constraint. The fix is not more async wrapping — `async function` does not make CPU work concurrent. The fix is Worker Threads (L08) or breaking the work into chunks yielded across loop iterations via `setImmediate`.

### CPU-bound vs I/O-bound work

**I/O-bound**: your code waits for the network, disk, or database. The loop parks in the poll phase while libuv handles the wait. Your JavaScript thread is free. Node shines here with zero effort.

**CPU-bound**: your code computes. The JavaScript thread is occupied, the loop cannot advance, other connections starve. You need Worker Threads or a subprocess.

> **Common misconception:** Wrapping CPU work in a Promise makes it non-blocking. It does not. `new Promise(resolve => { doHeavyComputation(); resolve(); })` runs `doHeavyComputation` synchronously, blocking the loop just as badly. Promises describe *when to continue after* an async operation; they do not create async out of sync.

### How timers are approximate

`setTimeout(fn, 100)` means "call fn no sooner than 100 ms from now." The actual delay depends on:

- The granularity of the system timer (often ~1–15 ms depending on OS).
- How long the current poll phase blocks for I/O.
- How many callbacks ran before the loop reached the timers phase.
- Whether the process is under CPU load.

Do not rely on timer precision for anything that matters. For performance-sensitive scheduling, measure wall time inside the callback and adjust.

---

## The Workflow (copy this)

Use this procedure whenever you need to reason about execution order:

1. **Identify all synchronous code.** Everything at top level and everything called synchronously from there runs first, in order. Write it down.

2. **Identify all `process.nextTick` calls.** These run after the current call stack clears, before any Promise microtasks, before the loop advances. Note which phase or callback scheduled them.

3. **Identify all Promise microtasks** (`.then`, `await` continuations, `queueMicrotask`). These run after the nextTick queue drains, before the loop advances.

4. **Identify macrotasks by phase:**
   - Timers (`setTimeout`, `setInterval`) → timers phase
   - I/O callbacks → poll phase
   - `setImmediate` → check phase
   - `'close'` events → close callbacks phase

5. **Simulate the loop iteration by iteration:**
   - Start of top-level: run sync code → drain nextTick → drain Promise microtasks.
   - Loop begins: timers phase → poll phase → check phase → ...
   - After each individual callback completes: drain nextTick → drain Promise microtasks → continue in the same phase.

6. **Check for starvation traps:** Any `nextTick` or Promise chain that recursively reschedules itself will prevent the loop from advancing.

7. **Write down your predicted order, then run the script.** If the output surprises you, add `process.nextTick(() => console.log('--- nextTick drain'))` sentinels to confirm where the boundaries fall.

Choosing a scheduling primitive:

```mermaid
flowchart TD
    Q["I need to defer work — which API?"] --> A{"Must it run before<br/>ANY I/O or timers?"}
    A -->|yes, absolutely first| NT["process.nextTick<br/>(use sparingly — can starve loop)"]
    A -->|no| B{"Same priority as<br/>Promise .then?"}
    B -->|yes| QM["queueMicrotask / Promise.then"]
    B -->|no, yield to the loop| C{"Recursing or want<br/>'right after I/O'?"}
    C -->|yes| SI["setImmediate<br/>(check phase — loop keeps breathing)"]
    C -->|"no, want a real delay"| ST["setTimeout(fn, ms)"]
```

**Pick the lowest-priority primitive that still meets your ordering requirement — reach for `nextTick` last, not first.**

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

**Expected output** (verify by running `node event-loop-lab.js`; because B is a top-level `setTimeout(0)`, on rare runs it can swap with E — see Pitfall 5):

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
- `F`: nextTick queue drains first after sync.
- `G`: F's callback queues another nextTick. The queue is not done — G fires before any Promise.
- `H`: Promise microtask queue.
- `I`: H's `.then` schedules another `.then`, which runs in the same microtask drain.
- Event loop starts. Timers phase: `setTimeout(0)`.
- `B`: timer callback fires.
- After B completes, microtasks drain: C (nextTick), then D (Promise).
- Poll phase: no I/O; setImmediate is queued, so no blocking.
- `E`: check phase — `setImmediate` fires.

**Extension exercises:**

1. Move the `setImmediate` inside the `setTimeout` callback. How does the order change?
2. Add `setInterval(() => console.log('tick'), 0)` and call `clearInterval` inside the first tick. Where does `tick` appear?
3. Add a `fs.readFile(__filename, cb)` and schedule both `setTimeout(0)` and `setImmediate` inside `cb`. Confirm `setImmediate` always fires first from an I/O callback.

---

## Pitfalls

### Pitfall 1: Calling `nextTick` "a tick of the event loop"

The name is misleading. `process.nextTick` fires before the loop advances — not on the next iteration. Mentally rename it "before the loop moves."

**Fix:** When you mean "next event loop iteration," use `setImmediate`. When you mean "before any I/O, synchronously after this call stack," use `nextTick` — sparingly.

---

### Pitfall 2: Believing `async function` makes CPU work non-blocking

```js
// This still blocks the event loop for the full duration.
async function heavy() {
  const result = doExpensiveComputation(); // synchronous!
  return result;
}
```

`async` / `await` is syntactic sugar for Promise chains. It does not move work off the main thread. An `await` only yields the loop at the point where it suspends on a pending promise — not during synchronous execution.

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

**Fix:** Use `setImmediate` for recursion — it fires in the check phase, giving the rest of the loop a chance to run between iterations.

---

### Pitfall 4: Expecting `setTimeout(fn, 0)` to be instant

```js
const start = Date.now();
setTimeout(() => {
  console.log(`fired after ${Date.now() - start}ms`);
}, 0);
```

On many systems you will see 1–15 ms even with delay 0. Minimum timer resolution varies by OS, Node version, and load.

**Fix:** Never depend on timer precision. "As soon as possible after I/O" → `setImmediate`. "After the current call stack" → `nextTick`.

---

### Pitfall 5: Assuming `setImmediate` vs `setTimeout(0)` order from the main module

From top-level code, the order between these two is non-deterministic and may vary with timer resolution and load. From inside an I/O callback, `setImmediate` is always first — that is guaranteed.

**Fix:** If you care about relative ordering, schedule from inside an I/O callback, or use `nextTick`/Promise microtasks for predictable high-priority scheduling.

---

### Pitfall 6: Unhandled rejections and the event loop

An unhandled Promise rejection does not crash immediately. It is reported asynchronously (exact timing depends on Node version and configuration), so the loop can keep executing callbacks in a partially broken state after a "fatal" rejection.

**Fix:** Always attach `.catch()` or wrap `await` in `try/catch`. Covered in depth in L07 (Error Handling).

---

### Pitfall 7: Long-running I/O callbacks still block

"I/O is non-blocking, so my callback is non-blocking" — no. The I/O *wait* is non-blocking, but once data arrives your callback runs synchronously to completion. A callback that parses 50 MB of JSON from a file read blocks the loop for the duration of the parse.

**Fix:** Stream large payloads (L06) rather than buffering them. For parsing, consider a Worker Thread.

---

## Terms Used

**Event loop**: The cycle implemented by libuv that repeatedly checks for and dispatches events (I/O completions, timers, signals) to JavaScript callbacks.

**Phase**: One of the six stages the event loop visits in order each iteration: timers, pending callbacks, idle/prepare, poll, check, close callbacks.

**Macrotask**: A callback that runs in one of the event loop phases — timer, I/O, `setImmediate`, and close callbacks. Called "tasks" in browser terminology.

**Microtask**: A high-priority callback that runs after the current macrotask callback completes but before the loop advances. Includes `process.nextTick` callbacks and Promise microtasks.

**`process.nextTick`**: Schedules a callback on the nextTick queue, which drains before the Promise microtask queue and before the loop advances. Highest-priority scheduling primitive in Node.

**Poll phase**: The phase that retrieves completed I/O events and executes their callbacks. If idle, blocks here waiting for I/O up to a computed timeout.

**Check phase**: The phase that executes `setImmediate` callbacks, always after poll.

**`setImmediate`**: Schedules a callback for the check phase of the current or next loop iteration.

**Starvation**: Condition where one queue (e.g., the nextTick queue) never empties, preventing the loop from advancing to other phases.

**Backpressure**: (Introduced here conceptually; covered fully in L06.) The mechanism by which a consumer signals a producer to slow down to avoid memory exhaustion.

**libuv**: The C library that implements Node's event loop, async I/O, and thread pool. The cross-platform abstraction for OS-level I/O.

**V8**: Google's JavaScript engine — call stack, garbage collection, JIT compilation. Does not know about the event loop; that is libuv's domain.

**Call stack**: The synchronous execution stack. When it is empty, the event loop can deliver the next callback.

**Non-blocking I/O**: I/O where the calling thread does not wait for completion. libuv submits the operation to the OS and continues; on completion the callback is queued for the poll phase.

**CPU-bound**: Work that occupies the JavaScript thread with computation. Blocks the event loop.

**I/O-bound**: Work that spends most of its time waiting for I/O. The JavaScript thread is free while waiting.

**`queueMicrotask`**: Web-standard API (also in Node) to enqueue a function on the Promise microtask queue. Lower priority than `process.nextTick`, same as Promise `.then`.

---

## Going Deeper

### What to study next

**Node.js official documentation — "The Node.js Event Loop"**: The official guide at nodejs.org is authoritative and regularly updated. Cross-check version notes — Node 11 changed microtask draining to occur after *each individual* timer/immediate callback (matching browsers), where older versions drained between phases.

**libuv design overview**: The libuv documentation at libuv.org explains the underlying C loop, the thread pool, and how different platforms (Linux epoll, macOS kqueue, Windows IOCP) map to the same phase model. Invaluable for understanding *why* the abstractions have the shapes they do.

**`clinic.js` and `0x`**: Tools for profiling event loop lag and flame-graphing CPU usage. You will use these in L09 (Memory, Profiling, and Performance).

**The WHATWG HTML spec on event loop**: Browsers have their own event loop with similar concepts (task queue, microtask queue) but different phases. The reference for reasoning about browser vs Node ordering differences.

### Measuring event loop lag

A production Node service should monitor event loop lag — the difference between when a timer *should* fire and when it actually does. High lag means the loop is saturated with synchronous work.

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

In a healthy process this stays under a few milliseconds. Spikes to tens or hundreds of milliseconds indicate blocking work — the exact problem this lesson equips you to find.

### Bridge to the next rung

L05 (Core APIs: fs, http, Buffers, and EventEmitter) grounds this phase model in concrete standard library usage. You will see how `fs.readFile` queues its callback in the poll phase, how `http.Server` emits events across multiple loop iterations, and how EventEmitter's synchronous `emit` interacts with the call stack and microtask queues. The sharp `'error'`-event edge — what happens when an EventEmitter emits `'error'` with no listener attached — makes no sense without the execution model you now have.

---

## Check yourself

1. In what order do the nextTick queue, the Promise microtask queue, and the next event loop phase run after a macrotask callback completes?
2. Why does `setImmediate` always beat `setTimeout(0)` when both are scheduled inside an I/O callback, but not from top-level code?
3. Your server stops responding to all requests for 3 seconds at a time, then recovers. Which two categories of cause does the phase model point you at, and what are the fixes?
4. What happens if a `process.nextTick` callback schedules another `process.nextTick`, forever?
5. Does `async function` move synchronous computation off the main thread? What actually yields the event loop in an async function?

<details><summary>Answers</summary>

1. nextTick queue drains completely first, then the Promise microtask queue drains completely (including anything newly scheduled), and only then does the loop pick the next macrotask callback or advance to the next phase.
2. An I/O callback runs in the poll phase; check (setImmediate) is the very next phase in the same iteration, while the timers phase already passed and must wait for the next iteration. From top-level code the loop starts at timers, but whether the 0 ms timer is "ready" depends on timer resolution — so the order is non-deterministic.
3. CPU-bound synchronous work in a callback (fix: Worker Threads, or chunk the work with `setImmediate`), or microtask/nextTick starvation from recursive rescheduling (fix: use `setImmediate` for recursion). Measure with an event-loop-lag probe.
4. The nextTick queue never empties, so the event loop never advances — timers, I/O, and `setImmediate` are all starved. Hard freeze, no error.
5. No. `async`/`await` is sugar over Promise chains on the same thread. The loop only gets control when an `await` suspends on a *pending* promise; all synchronous code inside the function blocks as usual.

</details>

---

## TL;DR

- The event loop cycles through six phases: **timers → pending callbacks → idle/prepare → poll → check → close callbacks**; poll is where Node blocks waiting for I/O.
- Every callback runs **to completion** — no preemption. One slow synchronous callback blocks the entire process.
- After **every** macrotask callback: drain the `process.nextTick` queue fully, then the Promise microtask queue fully, then continue.
- `process.nextTick` is misnamed: it fires *before* the loop advances, not on the next iteration — and recursive nextTick freezes the process.
- `setTimeout(0)` vs `setImmediate`: non-deterministic from top-level code; inside an I/O callback, `setImmediate` **always** wins.
- Timers are minimums, not schedules — `setTimeout(fn, 100)` means "no sooner than 100 ms."
- Wrapping CPU work in a Promise or `async function` does **not** make it non-blocking; use Worker Threads (L08) or chunk with `setImmediate`.
- Monitor event loop lag in production; sustained lag = blocking synchronous work somewhere.
