# Worker Pools and Task Scheduling
> **Managed compute, not one-shot threads**: Build a fixed pool of long-lived workers sized to the hardware, and route tasks through it with queuing, backpressure, cancellation, and proper error propagation.

**Tier:** Advanced  ·  **Lesson handle:** Build a reusable worker pool that sizes itself to `hardwareConcurrency`, accepts queued tasks returning Promises, distributes them across workers, handles a task that throws, and supports cancellation — then prove throughput scaling versus a single worker.

---

## Intuition

Think of a restaurant kitchen. When the restaurant opens, it doesn't hire one cook and fire them after each dish. It also doesn't hire a new cook for every single order. It staffs a fixed number of cooks (sized to the kitchen's capacity), posts incoming orders on a board, and each cook picks up the next ticket the moment they finish the current one.

Workers in a browser are the same economics. Spawning a new worker for each task carries a non-trivial startup cost — browsers must allocate a new OS thread, parse and compile the worker script, and initialize the JS runtime context. That cost is typically in the tens of milliseconds range, which is fine if the task runs for seconds, but catastrophic if you're dispatching hundreds of short jobs. A pool amortizes startup cost across the pool's entire lifetime: pay it once per worker, not once per task.

At the same time, spawning one worker per logical CPU core and never spawning more captures true hardware parallelism without wasting memory or scheduling budget on threads the OS can't run simultaneously anyway. `navigator.hardwareConcurrency` gives you the reported logical processor count, making your pool self-sizing rather than magic-numbered.

The queue is the third component. When all workers are busy, new tasks don't get dropped — they wait. This is the key architectural shift from L07 (Comlink-style RPC, which still treats workers as individual one-shot handles) to L08: you are now building a compute resource that accepts unlimited logical work and maps it onto bounded physical concurrency.

---

## What's Actually Happening

### Worker startup cost and why long-lived pools win

Each `new Worker(url)` call:

1. Creates a new OS-level thread (or uses a thread from the browser's internal thread pool).
2. Downloads (or retrieves from cache) and parses the worker script.
3. Initializes a fresh V8/SpiderMonkey isolate for the worker's global scope.

Benchmarks from Mozilla place raw instantiation around 40 ms on typical hardware, with variance of a few milliseconds. This is stable across modern browsers. The cost does not shrink with repeated calls — there is no "warm" path for spinning up a worker quickly. A long-lived pool therefore pays this cost exactly `poolSize` times total, whereas a spawn-per-task strategy pays it once per task.

### `navigator.hardwareConcurrency`

`navigator.hardwareConcurrency` returns the number of logical processors the browser is willing to expose. The value is available both on the main thread (`window.navigator.hardwareConcurrency`) and inside workers (`self.navigator.hardwareConcurrency`), because `WorkerNavigator` also exposes this property.

Two important caveats:

- **Browsers may report less than the real count.** The spec explicitly permits under-reporting to reflect a safer bound on concurrent workers. Safari on Apple Silicon hardware has historically reported half the physical count. Never treat the number as the true CPU ceiling — treat it as the browser's recommendation for your pool size.
- **Minimum-one defense.** On unusual environments the value can theoretically be 0 or undefined. Always guard: `Math.max(1, navigator.hardwareConcurrency ?? 1)`.

A common production practice is to also apply a maximum cap — something like `Math.min(navigator.hardwareConcurrency, 8)` — so that the pool doesn't grow unreasonably on 32-core workstations where 32 JS threads would waste memory without delivering real throughput gains for typical browser workloads.

### The task queue and the pending-promise pattern

The pool exposes a `run(payload, transferables?)` method that always returns a `Promise`. When a worker is available, the task dispatches immediately. When all workers are busy, the task is pushed onto a queue as a deferred object containing:

- The payload and any transferables.
- The promise's `resolve` and `reject` callbacks.
- An optional `AbortSignal` for cancellation.

When any worker finishes its current task, the pool pulls from the front of the queue (FIFO is the simplest and fairest strategy) and dispatches the next pending task to that now-idle worker.

This is identical in structure to a thread pool in every language — the novelty is expressing it with Promises rather than OS synchronization primitives.

```mermaid
stateDiagram-v2
    [*] --> Idle: worker spawned at pool construction
    Idle --> Busy: task dispatched
    Busy --> Idle: result or error posted,<br/>queue empty
    Busy --> Busy: result posted,<br/>next queued task dispatched
    Idle --> [*]: pool.terminate()
    Busy --> [*]: pool.terminate()
```

*A pooled worker is always in exactly one of these states; the queue only matters for deciding what happens on the Busy → Idle edge.*

### Dispatch strategies

**Round-robin** distributes tasks in rotation, ignoring current load. It is simple and produces even distribution when tasks have uniform duration.

**Least-busy** (also called shortest-queue or minimum-load) routes each new task to whichever worker currently has the fewest in-flight tasks. For heterogeneous task durations this avoids piling tasks onto a slow worker while others sit idle. In a simple pool with one-task-at-a-time-per-worker semantics, this degenerates to "find any idle worker," which is what the queue handles anyway. Least-busy becomes meaningful when workers can hold a small per-worker queue rather than a single global queue.

For most use cases, a single global queue with any-idle-worker dispatch is correct and simpler to reason about.

### Backpressure

Backpressure is the signal the pool sends back to the caller when the queue grows beyond a safe threshold. Without it, a fast producer can fill the queue without bound, consuming memory and deferring tasks so long their results are irrelevant.

The simplest form: expose a `queueDepth` property and let callers check it before submitting. A stronger form: return a rejected promise (or throw synchronously) when a configured `maxQueueLength` is exceeded. The most ergonomic form mirrors Node.js stream backpressure — return a `Promise<boolean>` that resolves when the pool drains below the threshold, letting callers `await` the signal before resuming.

For a browser pool handling UI-related work, a hard cap with immediate rejection is usually fine — the caller can retry or surface an error. For a batch-processing scenario, an `await pool.drain()` style is more natural.

### Cancellation via `AbortSignal`

`AbortSignal` is a transferable object as of recent browser versions, which means it can be passed to a worker via `postMessage` without cloning. This enables true cooperative cancellation: the worker can check `signal.aborted` between computation steps and bail out early, rather than running to completion and returning a result that no one wants.

For tasks that have already been dispatched to a worker: pass the `AbortSignal` alongside the payload. The worker listens for the `abort` event and rejects its own work.

For tasks still waiting in the queue: cancellation is simpler — when the signal fires, remove the task from the queue and reject its promise immediately, without involving any worker at all.

The key point: `worker.terminate()` is a sledgehammer — it kills the worker process entirely and breaks the pool. For per-task cancellation, always prefer cooperative signal-based cancellation that leaves the worker alive and available for the next task.

### Error propagation

Errors that occur inside a worker's `onmessage` handler need to surface back as rejected Promises on the main thread. This requires an explicit error protocol in the message format: the worker posts back either `{ type: 'result', value }` or `{ type: 'error', message, stack }`. The pool catches `{ type: 'error' }` and calls `reject(new Error(message))` on the corresponding pending task. Workers also fire an `onerror` event for uncaught exceptions; the pool should handle this too, rejecting the in-flight task and returning the worker to the idle pool.

### Task granularity and head-of-line blocking

A worker executes tasks sequentially within its own thread. If you enqueue one 10-second task and 99 one-millisecond tasks, and your pool has one worker, the 99 fast tasks wait behind the slow one. This is head-of-line blocking.

Fixes:

1. **Size the pool appropriately** so other workers can absorb the fast tasks while one worker is occupied with the slow one.
2. **Decompose long tasks** into smaller chunks that the worker can process incrementally, posting progress updates back to the main thread.
3. **Assign task types to separate pools** (a "heavy" pool and a "light" pool) so a class of slow tasks can never starve a class of fast ones.

---

## The Workflow (copy this)

This is a complete, runnable implementation you can drop into any project.

### Step 1: Write the worker script (`pool-worker.js`)

```js
// pool-worker.js
// Each worker runs this script. It listens for tasks, executes them,
// and posts results or errors back to the pool.

self.onmessage = async ({ data }) => {
  const { taskId, payload, signal: _signal } = data;

  // AbortSignal is transferable in modern browsers, but for broad
  // compatibility we accept a boolean "cancelled" flag as fallback.
  // Here we use the simpler approach: the pool filters cancelled tasks
  // before dispatch, so the worker itself doesn't need signal handling
  // for the pre-dispatch case. Post-dispatch cooperative cancellation
  // would require passing the AbortSignal as a transferable.

  try {
    const result = await execute(payload);
    self.postMessage({ taskId, type: 'result', result });
  } catch (err) {
    self.postMessage({
      taskId,
      type: 'error',
      message: err.message,
      stack: err.stack,
    });
  }
};

// Replace this stub with whatever computation you need.
async function execute(payload) {
  const { op, input } = payload;

  if (op === 'fibonacci') {
    return fib(input);
  }
  if (op === 'throw') {
    throw new Error(`Worker intentionally threw for input: ${input}`);
  }

  throw new Error(`Unknown op: ${op}`);
}

function fib(n) {
  if (n <= 1) return n;
  let a = 0, b = 1;
  for (let i = 2; i <= n; i++) {
    [a, b] = [b, a + b];
  }
  return b;
}
```

### Step 2: Write the pool (`worker-pool.js`)

```js
// worker-pool.js
// A reusable worker pool. Sizes itself to navigator.hardwareConcurrency.
// Accepts tasks as Promises, queues when all workers are busy,
// handles errors, and supports cancellation via AbortSignal.

export class WorkerPool {
  #workers = [];     // { worker, busy }[]
  #queue  = [];      // { payload, transferables, resolve, reject, signal }[]
  #taskCounter = 0;
  #pending = new Map(); // taskId -> { resolve, reject }

  /**
   * @param {string}  workerUrl  - URL of the worker script
   * @param {object}  [options]
   * @param {number}  [options.size]         - Override pool size
   * @param {number}  [options.maxQueueSize] - Reject new tasks beyond this depth
   */
  constructor(workerUrl, { size, maxQueueSize = Infinity } = {}) {
    const poolSize = Math.max(
      1,
      size ?? Math.min(navigator.hardwareConcurrency ?? 1, 8)
    );
    this.#maxQueueSize = maxQueueSize;

    for (let i = 0; i < poolSize; i++) {
      const worker = new Worker(workerUrl, { type: 'module' });
      worker.onmessage = (e) => this.#onMessage(worker, e);
      worker.onerror   = (e) => this.#onError(worker, e);
      this.#workers.push({ worker, busy: false });
    }
  }

  get poolSize()   { return this.#workers.length; }
  get queueDepth() { return this.#queue.length; }
  get busyCount()  { return this.#workers.filter(w => w.busy).length; }

  /**
   * Submit a task. Returns a Promise that resolves with the result
   * or rejects with an error.
   *
   * @param {any}          payload       - Serialisable task payload
   * @param {Transferable[]} [transferables] - Transferable objects in payload
   * @param {AbortSignal}  [signal]      - Optional cancellation signal
   */
  run(payload, { transferables = [], signal } = {}) {
    if (this.#queue.length >= this.#maxQueueSize) {
      return Promise.reject(
        new Error(`WorkerPool queue full (max ${this.#maxQueueSize})`)
      );
    }

    return new Promise((resolve, reject) => {
      // If already aborted before we even enqueue, reject immediately.
      if (signal?.aborted) {
        return reject(new DOMException('Task cancelled before dispatch', 'AbortError'));
      }

      const task = { payload, transferables, resolve, reject, signal };

      // Listen for abort while the task is still queued.
      if (signal) {
        signal.addEventListener('abort', () => {
          const idx = this.#queue.indexOf(task);
          if (idx !== -1) {
            this.#queue.splice(idx, 1);
            reject(new DOMException('Task cancelled while queued', 'AbortError'));
          }
          // If already dispatched, the worker will finish — we can't
          // stop it without terminating the worker (which destroys the pool).
          // For post-dispatch cancellation, pass AbortSignal as a transferable
          // to the worker and have the worker check signal.aborted between steps.
        }, { once: true });
      }

      const idle = this.#workers.find(w => !w.busy);
      if (idle) {
        this.#dispatch(idle, task);
      } else {
        this.#queue.push(task);
      }
    });
  }

  /**
   * Returns a Promise that resolves when all in-flight tasks finish
   * and the queue is empty.
   */
  drain() {
    if (this.busyCount === 0 && this.#queue.length === 0) {
      return Promise.resolve();
    }
    return new Promise((resolve) => {
      const check = () => {
        if (this.busyCount === 0 && this.#queue.length === 0) {
          resolve();
        }
      };
      // Intercept future completions.
      this.#onDrain = check;
    });
  }

  /** Terminate all workers. Outstanding promises will never settle. */
  terminate() {
    for (const { worker } of this.#workers) {
      worker.terminate();
    }
    this.#workers = [];
    this.#queue   = [];
    this.#pending.clear();
  }

  // ── private ────────────────────────────────────────────────────────

  #maxQueueSize;
  #onDrain = null;

  #dispatch(slot, { payload, transferables, resolve, reject }) {
    const taskId = ++this.#taskCounter;
    slot.busy = true;
    this.#pending.set(taskId, { resolve, reject });
    slot.worker.postMessage({ taskId, payload }, transferables);
  }

  #onMessage(worker, { data }) {
    const { taskId, type, result, message } = data;
    const pending = this.#pending.get(taskId);
    if (!pending) return;
    this.#pending.delete(taskId);

    if (type === 'result') {
      pending.resolve(result);
    } else {
      pending.reject(new Error(message));
    }

    this.#releaseWorker(worker);
  }

  #onError(worker, event) {
    // Find which task was running on this worker by inspecting pending.
    // The simplest approach: the most-recently-dispatched pending task
    // for this worker — but since we track by taskId, we need the slot.
    const slot = this.#workers.find(w => w.worker === worker);
    if (slot) {
      // Reject the in-flight task if we can identify it.
      // In production, tag each slot with its active taskId.
      event.preventDefault(); // suppress console error
    }
    this.#releaseWorker(worker);
  }

  #releaseWorker(worker) {
    const slot = this.#workers.find(w => w.worker === worker);
    if (!slot) return;
    slot.busy = false;

    if (this.#queue.length > 0) {
      const next = this.#queue.shift();
      this.#dispatch(slot, next);
    } else if (this.#onDrain) {
      const check = this.#onDrain;
      this.#onDrain = null;
      check();
    }
  }
}
```

> **Note on `#onError` task identification**: The implementation above sketches the concept. In production, store `activeTaskId` on each slot so the error handler can look up and reject exactly the right pending promise. See the "Pitfalls" section for the full pattern.

### Step 3: Write the demo page (`index.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Worker Pool Demo</title>
</head>
<body>
  <h1>Worker Pool — Throughput Comparison</h1>
  <button id="runPool">Run 20 tasks on pool</button>
  <button id="runSingle">Run 20 tasks on single worker</button>
  <button id="runCancel">Submit 5 tasks, cancel 3</button>
  <button id="runThrow">Submit a task that throws</button>
  <pre id="output"></pre>

  <script type="module">
    import { WorkerPool } from './worker-pool.js';

    const log = (msg) => {
      document.getElementById('output').textContent += msg + '\n';
    };

    // Pool sized to hardware; single-worker pool for comparison.
    const pool   = new WorkerPool('./pool-worker.js');
    const single = new WorkerPool('./pool-worker.js', { size: 1 });

    log(`Pool size: ${pool.poolSize} workers (hardwareConcurrency = ${navigator.hardwareConcurrency})`);

    async function runBatch(targetPool, label) {
      const tasks = Array.from({ length: 20 }, (_, i) => ({
        op: 'fibonacci', input: 40 + (i % 3)  // mix of slightly different sizes
      }));

      const t0 = performance.now();
      await Promise.all(tasks.map(payload => targetPool.run(payload)));
      const elapsed = (performance.now() - t0).toFixed(1);
      log(`${label}: 20 fib tasks in ${elapsed} ms`);
    }

    document.getElementById('runPool').onclick = () =>
      runBatch(pool, `Pool (${pool.poolSize} workers)`);

    document.getElementById('runSingle').onclick = () =>
      runBatch(single, 'Single worker');

    document.getElementById('runCancel').onclick = async () => {
      const controllers = Array.from({ length: 5 }, () => new AbortController());
      const promises = controllers.map((ctrl, i) =>
        pool.run({ op: 'fibonacci', input: 42 }, { signal: ctrl.signal })
          .then(r => log(`  task ${i} resolved: ${r}`))
          .catch(e => log(`  task ${i} rejected: ${e.message}`))
      );
      // Cancel tasks 1, 2, 3 before they necessarily dispatch.
      controllers[1].abort();
      controllers[2].abort();
      controllers[3].abort();
      await Promise.allSettled(promises);
    };

    document.getElementById('runThrow').onclick = async () => {
      try {
        await pool.run({ op: 'throw', input: 'bad-value' });
      } catch (err) {
        log(`Caught error from worker: ${err.message}`);
      }
    };
  </script>
</body>
</html>
```

### Step 4: Serve and observe

You must serve from a local HTTP server (workers require same-origin and don't load via `file://`). Use any static server:

```bash
npx serve .
# or
python3 -m http.server 8080
```

Open the browser console. Click "Run 20 tasks on pool", then "Run 20 tasks on single worker". The pool's elapsed time should be roughly `1/poolSize` of the single-worker time for CPU-bound tasks with no serialization bottleneck.

---

## Produce the Artifact

Your deliverable for this rung is a worker pool that passes all four checks below. Fill in the blanks where indicated.

### Artifact checklist

| Check | What to verify |
|---|---|
| Self-sizing | `pool.poolSize` equals `Math.min(navigator.hardwareConcurrency, 8)` (or your cap) |
| Throughput scaling | Pool of N workers finishes N CPU-bound tasks in ≈ the time one worker takes for one task |
| Error propagation | `pool.run({ op: 'throw', ... })` returns a rejected Promise with the worker's error message |
| Cancellation | Aborting a signal before dispatch removes the task from the queue and rejects the Promise with `AbortError` |

### Skeleton to extend

```js
// YOUR TASK: extend the pool to also track activeTaskId per slot.
// In the WorkerPool constructor, change the slot shape:

{ worker, busy: false, activeTaskId: null }

// In #dispatch, record which task went to which slot:
slot.activeTaskId = taskId;

// In #onError, look it up:
#onError(worker, event) {
  const slot = this.#workers.find(w => w.worker === worker);
  if (slot?.activeTaskId != null) {
    const pending = this.#pending.get(slot.activeTaskId);
    if (pending) {
      this.#pending.delete(slot.activeTaskId);
      pending.reject(new Error(`Worker error: ${event.message}`));
    }
    slot.activeTaskId = null;
  }
  event.preventDefault();
  this.#releaseWorker(worker);
}

// Then add the throughput test:
// 1. Time 8 fibonacci(42) tasks on single-worker pool.
// 2. Time the same 8 tasks on a pool sized to hardwareConcurrency.
// 3. Log the ratio. It should approach poolSize for CPU-bound work
//    with negligible serialization cost.
```

---

## Pitfalls

### 1. Spawning a worker per task

**Symptom:** The code does `new Worker(url)` inside `run()` on every call. Each invocation pays the full startup cost, then the worker is discarded. For tasks shorter than ~500 ms this will be slower than doing the work on the main thread.

**Fix:** Spawn all workers once at construction time and reuse them indefinitely.

---

### 2. Not guarding `hardwareConcurrency`

**Symptom:** `navigator.hardwareConcurrency` returns `undefined` or `0` in certain embedded WebViews or server-side rendering environments, causing `new Worker()` to be called zero times and the pool to silently accept tasks that never complete.

**Fix:**
```js
const poolSize = Math.max(1, size ?? Math.min(navigator.hardwareConcurrency ?? 1, 8));
```
The `?? 1` provides the fallback; `Math.max(1, ...)` ensures you always have at least one worker.

---

### 3. Calling `worker.terminate()` for per-task cancellation

**Symptom:** When a task is cancelled, the code calls `worker.terminate()` to stop it. This destroys the worker entirely and removes it from the pool, shrinking pool capacity with every cancellation. Eventually the pool has zero workers.

**Fix:** For cancellation, use cooperative `AbortSignal`-based cancellation. Terminate only when shutting down the entire pool. If a worker truly must be killed mid-task (e.g., runaway computation), replace it with a freshly spawned worker so pool size stays constant.

---

### 4. `onerror` silently swallowing errors without rejecting the pending Promise

**Symptom:** A task that throws an uncaught exception in the worker fires `worker.onerror`, but the pool's `#onError` handler doesn't know which `taskId` was in-flight on that worker, so the corresponding Promise hangs forever.

**Fix:** Store `activeTaskId` on each worker slot (see the artifact skeleton above). When `onerror` fires, look up the slot by worker reference, retrieve the taskId, reject and clean up the pending entry, clear `activeTaskId`, then call `#releaseWorker`.

---

### 5. Unbounded queue causing memory exhaustion

**Symptom:** A fast producer fires hundreds of tasks per second. All workers are busy with slow tasks. The queue grows without bound, holding megabytes of payload objects that have no chance of being consumed before they're stale.

**Fix:** Set `maxQueueSize` in the constructor options and return a rejected Promise when the limit is hit. Expose `queueDepth` so callers can observe backpressure. For streaming producers, expose a `drain()` awaitable.

---

### 6. Head-of-line blocking from uneven task durations

**Symptom:** One very slow task occupies a worker for many seconds. The queue drains through all other workers, and then the fast follow-up tasks stack up waiting for the slow worker to finish. Total throughput drops below what a single well-chunked main-thread approach would achieve.

**Fix:** Decompose long tasks into incremental chunks if possible. For unavoidably long tasks, size the pool so that one worker being occupied with a slow job doesn't starve all others. Two separate pools ("heavy" and "light") solve the case where task duration bimodal by type.

---

### 7. Forgetting `{ type: 'module' }` on the Worker constructor

**Symptom:** The worker script uses `import` or ES module syntax. In Chrome and Firefox, `new Worker('pool-worker.js')` (the classic form) does not support ES module syntax inside the worker. The worker fails silently or with a generic script error.

**Fix:** Pass `{ type: 'module' }` to the Worker constructor:
```js
new Worker('./pool-worker.js', { type: 'module' });
```
This is broadly supported in modern browsers but check your target matrix — some legacy environments require a bundler to transform the worker to classic format.

---

### 8. Measuring throughput incorrectly and drawing wrong conclusions

**Symptom:** The pool appears slower than a single worker in the benchmark. On investigation, the tasks run in under 1 ms each — the test is measuring serialization and scheduling overhead, not compute. The reader concludes pools are harmful.

**Fix:** Use tasks with measurable compute duration (100 ms+) for throughput benchmarks. For sub-millisecond tasks, recall L06's lesson: if compute cost is lower than communication cost, keep the work on the main thread entirely and skip workers altogether.

---

## Terms Used

- **Worker pool**: A fixed set of long-lived Web Workers that share a common task queue and collectively process submitted jobs, amortizing startup cost across the pool's lifetime.

- **`navigator.hardwareConcurrency`**: A read-only integer property on both `Navigator` and `WorkerNavigator` that returns the number of logical processor cores the browser is willing to expose. Used to size pools to the hardware without manual configuration.

- **Task queue**: A FIFO data structure that holds submitted jobs that cannot immediately dispatch because all workers are busy. Jobs dequeue in order as workers become idle.

- **Backpressure**: The mechanism by which a pool signals producers to slow down or stop when the task queue grows beyond a safe threshold. Can be expressed as a synchronous cap (reject immediately), a `queueDepth` property, or an awaitable `drain()` signal.

- **Head-of-line blocking**: The condition where one slow task occupying a worker prevents subsequent tasks from dispatching, even when other tasks are short. Addressed by pool sizing, task decomposition, or separate pools per task type.

- **Round-robin dispatch**: A strategy that assigns successive tasks to workers in rotation, regardless of their current load. Simple and fair for uniform task durations.

- **Least-busy dispatch**: A strategy that routes each new task to the worker with the fewest in-flight tasks (or the only idle worker). Fairer than round-robin for heterogeneous task durations.

- **Cooperative cancellation**: A pattern where the caller signals cancellation intent via `AbortSignal`; the worker or the pool honours the signal by checking `signal.aborted` and rejecting gracefully, rather than having the thread forcibly killed.

- **`AbortSignal` (transferable)**: In modern browsers, `AbortSignal` is a transferable object and can be passed across the worker boundary via `postMessage`. This enables the worker itself to observe cancellation without the pool terminating the worker process.

- **`worker.terminate()`**: Forcibly destroys a worker's thread and global scope. All in-flight work is lost. Appropriate for pool shutdown, not per-task cancellation.

- **`onerror` (worker event)**: Fires on the worker handle (main-thread side) when an uncaught exception escapes the worker's global scope. Distinct from in-band error messages posted via `postMessage`.

- **`poolSize`**: The number of workers in the pool. For CPU-bound tasks, optimal poolSize ≈ `hardwareConcurrency`. For I/O-bound tasks (rare in browser workers), a larger pool can improve utilization.

- **`drain()`**: An awaitable that resolves when the task queue is empty and all workers are idle. Useful for coordinating batch completion before cleanup or rendering.

- **Transferable-aware job payload**: A task submission that includes both the serialisable payload and a list of `Transferable` objects (ArrayBuffers, MessagePorts, etc.) to be zero-copy-handed-off to the worker, avoiding the serialization toll described in L04 and L05.

---

## Going Deeper

### What to read next

- **MDN: `navigator.hardwareConcurrency`** — verify the current spec text and browser-specific caveats. The MDN GitHub source at `mdn/content` is authoritative for edge cases.
- **Comlink issue #657** ("Worker Pool for similar tasks") — see how the Comlink maintainers discuss pool ergonomics and why they intentionally leave pooling out of the core library.
- **`workerpool` on npm** (`josdejong/workerpool`) — a battle-tested browser/Node.js pool library. Reading its source illustrates how production pools handle the edge cases this lesson only sketched (worker recycling after N tasks, per-worker timeouts, statistics).
- **`@poolifier/poolifier-web-worker` on JSR** — a more recent pool library exposing `setTasksQueueOptions` for per-worker queue depth control. Useful as a reference for production backpressure configuration.

### Practice exercises

1. Extend the pool to restart a worker that has processed more than `N` tasks (worker recycling), to prevent memory leaks from long-lived tasks that accumulate closures.
2. Add a `stats()` method that returns `{ poolSize, busy, queued, completedTotal, errorTotal }` so callers can monitor pool health.
3. Implement `priorityRun(payload, priority)` that inserts high-priority tasks ahead of normal tasks in the queue, enabling a two-tier task class without separate pools.
4. Measure and graph the throughput of your pool at pool sizes 1, 2, 4, and `hardwareConcurrency` for a 40-task batch of fib(42). Confirm the scaling curve flattens at or before `hardwareConcurrency`.

### Bridge to L09

You have now mastered managing parallelism without shared memory — every byte crossing the worker boundary is either copied (structured clone) or transferred (zero-copy handoff), and threads communicate only through message passing. This is safe but has one fundamental limit: two workers that need to cooperate on a shared data structure must route every read and write through messages, which adds latency and coordination complexity.

L09 — **Shared Memory: `SharedArrayBuffer`, Atomics, and Cross-Origin Isolation** — removes that constraint entirely. You will see the same bytes from two threads simultaneously, with no copying and no message round-trips. That power comes with a proportional cost: you inherit the full problem of data races, memory ordering, and the COOP/COEP HTTP headers that gate `SharedArrayBuffer` access in modern browsers. L09 is where the message-passing safety net disappears and you are writing concurrent code in the classical sense.
