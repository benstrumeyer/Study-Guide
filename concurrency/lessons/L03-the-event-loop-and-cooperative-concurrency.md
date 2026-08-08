# Lesson 3 — The Event Loop and Cooperative Concurrency

> **One thread, a strict single-file line, and the only place you step out of line is `await`.**

**Tier:** Novice  ·  **Lesson handle:** A ~15-line program mixing synchronous logs, a `setTimeout(…, 0)`, and a resolved `Promise.then`; you predict the exact output order before running, then reconcile any difference in two sentences.

---

## Intuition

Picture a government clerk sitting at a counter in a busy office. In front of her is a single queue of tickets. She picks up the first ticket, reads it fully, works through every instruction on it — staples the papers, stamps the form, writes the reply — and only when that ticket is done does she reach for the next one. She never stops halfway through a ticket because someone new walked in. The queue grows while she works; it does not interrupt her.

Now suppose a ticket says: *"Go ask the records department for file #4471, then come back and finish this."* She doesn't stand frozen at the records window. She drops a note on the records shelf ("call me when it's ready"), walks back to her counter, and picks up the *next* ticket in the queue. When records calls back, a new ticket appears in her queue — "records returned file #4471, here is your continuation" — and she will get to it in turn.

That clerk is your JavaScript (or Python asyncio, or any event-loop runtime) main thread. The queue is the **task queue**. The rule "finish the current ticket before the next one" is **run-to-completion**. The act of dropping a note and walking back is **yielding** — and in code it happens at an `await` keyword.

There is only one clerk. She is never standing still waiting for records; she is always either working a ticket or the counter is empty and she is waiting for the next one to arrive. That is why the event loop can serve hundreds of concurrent I/O operations on a single thread: she is almost never the bottleneck. The bottleneck is the network, the disk, the database — the records department. And those can all be running in parallel on their own clocks, off-stage, while she keeps serving the queue.

The single thing that breaks this model is a ticket that takes forever by itself — one that says "compute the first billion prime numbers before moving on." She is buried in that ticket. Nobody else gets served. That is a CPU-bound task that never yields, and it is the event loop's Achilles heel.

---

## What's Actually Happening

### The event loop cycle

The event loop is a literal loop running inside the runtime — Node.js, the browser, Python's asyncio, Deno, and so on each have their own implementation, but the shape is the same everywhere. Simplified to its skeleton:

```
loop forever:
    1. Dequeue one macrotask from the task queue and run it to completion.
    2. Drain the entire microtask queue (run every microtask, including any
       microtasks that new microtasks enqueue, until empty).
    3. If in a browser: do rendering / housekeeping if a frame is due.
    4. Check for newly resolved timers or I/O callbacks; schedule them as
       new macrotasks if ready.
    5. Go back to step 1.  (If queue is empty, sleep until something arrives.)
```

That is it. The loop is not magic; it is a while-loop reading from queues. Understanding those two queues — the **macrotask queue** and the **microtask queue** — and the rule about draining order is the entire key to predicting execution order.

### Run-to-completion: the iron guarantee

Step 1 says "run to completion." That phrase has a specific meaning: once the runtime picks up a task and starts executing it, **nothing can interrupt it**. No other JavaScript or Python coroutine can cut in line. The loop does not regain control until the task either returns normally, throws an exception, or explicitly yields via `await` (which registers a continuation and then *returns* to the loop, effectively ending the current task's synchronous slice).

This is both the event loop's superpower and its trap. Superpower: you never need a mutex to protect a data structure inside a single-threaded async program, because two callbacks can never be running simultaneously. Trap: one long synchronous computation blocks everything, including incoming connections, timer callbacks, and UI repaints.

### Cooperative vs. preemptive scheduling

The event loop uses **cooperative scheduling**: tasks choose when to yield. The runtime trusts each task to finish quickly or yield at a reasonable point. There is no timer ticking down that will forcibly yank control away.

**Preemptive scheduling** — used by operating systems and threading runtimes — is the opposite. The OS has a hardware timer that fires thousands of times per second; every tick is an opportunity to suspend your thread mid-instruction and run someone else's. You get fair sharing automatically, but you also get the hazard that any two threads can be interleaved at any byte of execution, which is why you need locks.

| | Cooperative | Preemptive |
|---|---|---|
| Who decides when to switch? | The running task | The scheduler (timer interrupt) |
| Can a bad actor monopolize? | Yes (CPU hog) | No (eventually evicted) |
| Need locks for single-writer? | No (runs to completion) | Yes |
| Example | Event loop, async/await | OS threads, goroutines (partially) |

The event loop's cooperative nature is why the async/await mental model is tractable: you can read code between `await` points as an uninterrupted atomic unit. Nothing else runs in that gap.

### Macrotasks vs. microtasks: two queues, one strict ordering rule

This is the single most common source of "why did that print before that?" confusion, so it deserves careful attention.

**Macrotasks** (also just called tasks) are the main items in the task queue. One macrotask runs per iteration of the outer loop. Examples:
- The initial script execution (your whole file runs as one macrotask)
- `setTimeout` callbacks
- `setInterval` callbacks
- I/O completion callbacks (a network response arrived, a file read finished)
- UI event handlers (click, keydown)

**Microtasks** are a separate, higher-priority queue that is drained *completely* after every macrotask, before the next macrotask starts. Examples:
- `Promise` `.then` / `.catch` / `.finally` continuations
- `queueMicrotask()` calls
- `async` function continuations after an `await` that resolves a Promise
- In some environments: `MutationObserver` callbacks

The rule, stated plainly: **drain all microtasks before picking up the next macrotask.** And "drain all" means: if a microtask enqueues another microtask, *that one also runs before any macrotask*. The microtask queue runs until empty, then the loop advances.

This is why `Promise.resolve().then(fn)` consistently beats `setTimeout(fn, 0)`, even though the timeout is also "immediate." The `.then` callback is a microtask; the timeout callback is a macrotask. After the current macrotask ends, microtasks get a full evacuation pass before the next macrotask is ever dequeued.

```
Macrotask [script] runs to completion
  └─ schedules: setTimeout(A, 0)   → goes into macrotask queue
  └─ schedules: Promise.resolve().then(B)  → goes into microtask queue

After macrotask ends:
  Microtask queue drains:  B runs
  (microtask queue now empty)

Outer loop picks next macrotask:  A runs
```

Output order: B before A — even though both were scheduled in the same synchronous script.

### async/await creates no thread

This is the most important myth to kill. When you write:

```js
async function fetchData() {
  const result = await fetch('https://example.com/api');
  console.log(result.status);
}
```

The `await fetch(...)` line does two things:
1. It starts the network request by handing it to the runtime's I/O machinery, which may use an OS thread pool or epoll/kqueue under the hood — but that is the *runtime's* business, not your code's.
2. It suspends `fetchData` — specifically, it ends the current synchronous slice and registers a microtask continuation that will re-enter `fetchData` when the Promise resolves.

While the network is in flight, `fetchData` is *not running*. The event loop is free to run other macrotasks and microtasks. When the network response arrives, the runtime resolves the Promise, enqueues the continuation as a microtask, and eventually `fetchData` picks up exactly where it left off — after the `await` line — with `result` bound.

The word "async" on the function declaration does not spawn a thread. The word "await" does not spawn a thread. No threads are created. The wait happens off-thread inside the runtime, but your JavaScript or Python coroutine code runs on exactly one thread — the event loop thread.

This is why you can have ten thousand concurrent `fetch` calls in flight at once on a single thread. The thread isn't waiting for any of them. It's doing other work. The network adapter and the OS are doing the actual waiting.

### A no-await CPU loop blocks the whole loop — full stop

```js
async function badIdea() {
  let i = 0;
  while (i < 1_000_000_000) {
    i++;
  }
  return i;
}
```

The `async` keyword on this function does absolutely nothing useful. The function runs synchronously for a billion iterations without ever hitting an `await`. No other task runs during that time. The event loop is stuck. Incoming HTTP requests queue up unanswered. Timers fire late. The UI freezes.

`async` without `await` is just a function that returns a resolved Promise. It provides zero cooperative behavior on its own.

### Tracing execution order: the methodology

Reading async code is a mechanical skill once you know the rules. Here is the trace method:

1. **Mark every `await` as a yield point.** Everything between two yield points runs atomically (no interleaving possible).
2. **Label each scheduled callback** as macrotask (setTimeout, setInterval, I/O) or microtask (Promise .then, async continuation).
3. **Simulate the loop** in writing: run the current macrotask until it yields or ends, then drain the microtask queue fully, then pick the next macrotask.
4. **Write the output sequence** in the order tasks print to it.
5. **Run the code and compare.** If you were wrong, identify which queue ordering rule you misapplied.

Doing this by hand for a 15-line mixed program — even once — internalizes the rules faster than reading ten explanations.

### The spectrum: where the event loop shines and where it fails

This is not a binary. Think of it as a dial.

**Fully I/O-bound, many concurrent operations** — thousands of database queries, API calls, file reads, WebSocket connections. The event loop is exceptional here. The thread is almost never the bottleneck; the waiting happens off-thread. Node.js web servers, Python asyncio microservices, browser fetch pipelines — all thrive.

**Mix of I/O and light computation** — still fine. A few microseconds of JSON parsing between awaits is invisible. The key is that the synchronous slices stay short.

**Occasional heavy computation with cooperative yielding** — workable with care. If you have a CPU-bound job, you can break it into chunks and yield between them (using `await new Promise(resolve => setTimeout(resolve, 0))` or equivalent) to let other tasks breathe. Ugly, but functional.

**CPU-bound work that never yields** — the event loop is helpless. It cannot preempt. It cannot parallelize. The right tool is a separate thread, process, or worker — the subject of Rung 4.

---

## The Workflow (copy this)

Use this procedure whenever you need to predict — or debug — execution order in async code.

**Step 1. Read the entire program once without predicting.** Just understand what it does at a high level.

**Step 2. Annotate each line with its queue.**
- Synchronous code (no await, no callback): runs inline in the current task.
- `setTimeout(fn, N)`: `fn` is a macrotask, scheduled after at least N ms.
- `Promise.resolve().then(fn)` or `await someAlreadyResolvedPromise`: `fn` is a microtask, scheduled after the current synchronous chunk ends.
- `await someAsyncThing`: current function suspends; its continuation is a microtask when the awaited Promise resolves.

**Step 3. Number the yield points** — every `await`, every `.then`, every `setTimeout` boundary. These are the fence lines between atomic slices.

**Step 4. Simulate the loop in writing** using this template:

```
Macrotask 1 (initial script):
  [line by line, noting what gets scheduled and where]

Microtask drain:
  [list each microtask in queue order, noting what they schedule]

Macrotask 2:
  [next macrotask]

Microtask drain:
  ...
```

**Step 5. Record the output sequence** from your simulation.

**Step 6. Run the code.** Compare output.

**Step 7. For any discrepancy:** identify the specific rule you misapplied. Write one sentence: "I thought X would run before Y because ___, but actually Y is a microtask and X is a macrotask, so Y drains first."

---

## Produce the Artifact

Write this program (or one structurally identical — the point is the mix of synchronous, microtask, and macrotask). Then fill in the prediction table before you run it.

```js
console.log('A');

setTimeout(() => {
  console.log('B');
}, 0);

Promise.resolve().then(() => {
  console.log('C');
});

console.log('D');

Promise.resolve()
  .then(() => {
    console.log('E');
    return 'e-done';
  })
  .then(() => {
    console.log('F');
  });

setTimeout(() => {
  console.log('G');
}, 0);

console.log('H');
```

**Your prediction table (fill before running):**

```
Predicted output order (one letter per line):
1. ___
2. ___
3. ___
4. ___
5. ___
6. ___
7. ___
8. ___

Reasoning for each position:
- A: ___
- B: ___
- C: ___
- D: ___
- E: ___
- F: ___
- G: ___
- H: ___
```

**Reconciliation (fill after running, if anything differed):**

```
Actual output order: ___, ___, ___, ___, ___, ___, ___, ___

Discrepancy (if any):
"I predicted ___ would come before ___ because ___,
 but actually ___ came first because ___."
```

**The correct answer for reference** (read only after you've predicted):

The synchronous lines A, D, H run first in order — they are all in the initial macrotask. When that macrotask ends, the microtask queue drains: C was scheduled first (single `.then`), then E (first `.then` of the chained promise), then F (F was enqueued by E's `.then` return, which is itself a microtask, so it runs before any macrotask). Then the macrotask queue runs: B first (first `setTimeout`), then G (second `setTimeout`).

Output: `A D H C E F B G`

```mermaid
sequenceDiagram
    participant S as Initial script
    participant M as Microtask queue
    participant T as Macrotask queue
    S->>S: log A, D, H synchronously
    S->>M: enqueue then callback C
    S->>M: enqueue then callback E
    S->>T: schedule timeout callback B
    S->>T: schedule timeout callback G
    Note over S,M: script ends, microtask queue drains fully before any macrotask
    M->>M: run C
    M->>M: run E, which enqueues F
    M->>M: run F, drain complete
    Note over M,T: only now does the loop advance to the next macrotask
    T->>T: run B
    T->>T: run G
```

*Microtasks enqueued during the drain still run in that same drain, before any macrotask gets a turn.*

If you predicted `A D H C E B F G` — the classic mistake — you treated F as belonging to the next macrotask turn because it was scheduled from inside a microtask. But microtasks enqueued *during* the microtask drain still run *in that same drain*, before any macrotask. That is the rule: drain until the microtask queue is empty, not just until the original batch is done.

---

## Pitfalls

**Pitfall 1: "async makes it run in the background"**

The tell: code like `async function crunch() { /* billion iterations */ }` followed by "why is my server unresponsive?"

Fix: `async` does not move work off-thread. It only changes a function's return type to Promise and enables `await` syntax inside it. The function body still runs on the event loop thread. If the body has no `await`, it blocks exactly as much as the equivalent synchronous function. Background execution requires a Worker, a child process, or a thread pool — all covered in Rung 4.

---

**Pitfall 2: "setTimeout(fn, 0) yields parallelism"**

The tell: using `setTimeout(fn, 0)` expecting two things to run simultaneously, or expecting it to have the same priority as a Promise `.then`.

Fix: `setTimeout(fn, 0)` means "schedule fn as a macrotask, after at least 0 ms." It does not mean "run now in parallel." The function still runs on the same thread as everything else, one macrotask at a time. And it runs *after* all pending microtasks. It is useful for deferring work to the next loop iteration — giving the loop a chance to process other pending microtasks and a rendering pass — but it creates no parallelism.

---

**Pitfall 3: "Promises run on another thread"**

The tell: a mental model where `new Promise((resolve) => { /* work */ })` executes the work in a thread pool.

Fix: the executor function passed to `new Promise(...)` runs synchronously and immediately on the calling thread, right there, inline. What's asynchronous is when `.then` callbacks get called — they go into the microtask queue. The only case where work genuinely moves off-thread is when a runtime built-in (like `fetch`, `fs.readFile`, or `crypto.subtle.digest`) internally delegates to OS-level async I/O or a thread pool. That is the runtime's private implementation detail. Your JavaScript/Python code never moves to another thread.

---

**Pitfall 4: "await pauses the whole program"**

The tell: reluctance to use `await` in a hot path because "it blocks while waiting."

Fix: `await` pauses the *current async function*, not the event loop. It is the single most cooperative thing you can do: it hands control back to the loop so other work can proceed while the awaited operation is in flight. The whole point of `await` is to free the loop. Not using `await` (and blocking synchronously instead) is what actually freezes the program.

---

**Pitfall 5: "microtasks and macrotasks are the same queue"**

The tell: predicting that `Promise.resolve().then(fn)` and `setTimeout(fn, 0)` execute in the order they were scheduled, as if they're in one flat FIFO.

Fix: they are separate queues with a strict priority rule. Microtasks always drain completely before the next macrotask starts. Schedule a `.then` and a `setTimeout(0)` in the same synchronous block — the `.then` will always run first, regardless of which line comes first in your source code.

---

**Pitfall 6: "no-yield async code is safe because it's 'async'"**

The tell: a function decorated with `async` or wrapped in a coroutine that does expensive synchronous work between yields, with the assumption that "since it's async, it won't block other requests."

Fix: the async decoration changes nothing about blocking behavior unless there are actual `await` points. Two requests arriving at a Node.js server while an `async` handler is computing synchronously will both wait until that computation finishes — even though the handler "looks async." Monitor your synchronous slice lengths. If a slice takes more than a few milliseconds, consider offloading it or chunking it with `await`-based yield points.

---

## Terms Used

- **Event loop** — the runtime's central scheduling mechanism: a loop that dequeues one macrotask, runs it to completion, drains all microtasks, does housekeeping, and repeats.

- **Task / Macrotask** — a unit of work in the main task queue: one script execution, one timer callback, one I/O completion callback. Exactly one macrotask runs per loop iteration before microtasks are drained.

- **Microtask** — a higher-priority unit of work drained completely after every macrotask. Promise `.then` continuations and `async` function continuations after `await` are microtasks.

- **Run-to-completion** — the guarantee that once a task begins executing, it will run until it returns, throws, or yields via `await` — no other task can interrupt it mid-execution.

- **Preemption** — the ability of a scheduler to forcibly suspend a running task before it voluntarily yields, in order to give another task CPU time. The event loop does not preempt.

- **Cooperative scheduling** — a scheduling model where tasks run until they voluntarily yield control. The event loop is cooperative; OS thread schedulers are preemptive.

- **Preemptive scheduling** — a scheduling model where a timer interrupt can suspend any running task at any point, enabling fair sharing between many threads without requiring explicit yields.

- **async/await** — language syntax that wraps a function to return a Promise and allows it to suspend at `await` points, handing control back to the event loop until the awaited Promise resolves. Creates no thread.

- **Callback** — a function passed to another function or scheduled with the runtime to be called later when an event occurs (timer fires, I/O completes).

- **Yield** — the voluntary act of a task suspending itself and returning control to the scheduler, so other tasks can run. In event-loop code, `await` is the primary yield mechanism.

- **Promise** — an object representing the eventual completion (or failure) of an asynchronous operation. `.then` callbacks on a resolved Promise are scheduled as microtasks.

- **Synchronous** — executing in the current call stack without suspending; returning before doing anything else.

- **Asynchronous** — initiating an operation and registering a callback or continuation to run when it completes, rather than waiting inline.

- **I/O-bound** — a workload whose speed is limited by input/output operations (network, disk, database) rather than CPU computation.

- **CPU-bound** — a workload whose speed is limited by computation on the CPU rather than waiting for I/O.

- **Non-blocking** — an operation that returns immediately without waiting for a result, registering a callback for the result instead.

- **Blocking** — an operation that does not return until it has a result, preventing the thread from doing other work.

---

## Going Deeper

**Read:**
- For the browser event loop specification, the HTML Living Standard's "event loops" section is the authoritative source. It is dense but precise on the macrotask/microtask ordering rules.
- For Node.js specifically, the official Node.js docs have an "Event Loop, Timers, and process.nextTick" guide that covers Node's six-phase loop and how `process.nextTick` (which is even higher priority than Promise microtasks) fits in.
- For Python asyncio, the asyncio documentation covers the event loop policy and the distinction between coroutines, tasks, and futures.

**Practice:**
1. Take the artifact program and add a `process.nextTick` (Node) or an `await asyncio.sleep(0)` (Python). Predict the new order. Run. Reconcile.
2. Write a function that does 10,000 iterations of arithmetic. Wrap it in `async`. Measure how long the event loop is blocked. Then chunk it into 100 pieces, yielding between each chunk. Measure again.
3. Write two concurrent `async` functions using `Promise.all` / `asyncio.gather`. Trace which lines of each function interleave and which run atomically.

**Bridge to Rung 4 — Threads, Processes, and Workers:**

The event loop's cooperative model is beautiful for I/O concurrency, but you have now seen its hard limit: CPU-bound work that does not yield blocks everyone. Rung 4 answers the natural next question — what if you genuinely need two things running at the same instant, not just interleaved? The answer is a second thread or process. But the moment you have two threads, you reintroduce the thing the event loop so elegantly avoided: two pieces of code running simultaneously, potentially touching the same memory. That collision — the data race — is the subject of Rung 5. Rung 4 introduces the cast of characters (threads, processes, workers, the GIL) and the tradeoffs between them before Rungs 5 and 6 dig into the hazards they bring.
