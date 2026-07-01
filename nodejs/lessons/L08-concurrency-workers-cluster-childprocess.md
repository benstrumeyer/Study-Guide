# Scaling Work: Worker Threads, Cluster, and Child Processes
> **One thread is not enough**: Node's three escape hatches for CPU-bound and multi-process parallelism — and how to choose between them.

**Tier:** Expert  ·  **Lesson handle:** Take a CPU-bound endpoint that blocks the event loop, offload the heavy computation to a worker thread pool, and demonstrate that the server stays responsive to other requests under load — then articulate when you'd reach for cluster or child_process instead.

---

## Intuition

Picture a restaurant with a single chef. The front-of-house can take orders as fast as customers walk in, but the moment one table orders a 40-minute braised short rib, every other table waits. The kitchen is the bottleneck. The dining room — your event loop — is idle while the chef — your JavaScript thread — is locked up.

Node's event loop is the dining room. It is extraordinarily good at taking orders, passing tickets to the kitchen, and delivering plates — because most of those operations (network I/O, file reads, DNS lookups) are handled by libuv's thread pool or the OS, and the event loop only pays attention when a result is ready. But the event loop itself has exactly one thread for running your JavaScript. If you ask that thread to compute a bcrypt hash over a million rounds, sort a million-row dataset, parse a 200 MB JSON blob, or run a tight numeric simulation, you have handed the kitchen a 40-minute ticket and told everyone else to wait.

The three escapes are:

1. **Worker Threads** — hire another chef who works in the same kitchen (same process, same memory space). They can share ingredients from a shared pantry (`SharedArrayBuffer`), or you can package up the dish and hand it to them through the pass-through window (message passing with serialization). Best for CPU-bound JavaScript work that lives naturally in your codebase.

2. **Child Processes** — open a second, entirely separate restaurant under your brand. You communicate via its stdin/stdout/stderr pipes or a built-in IPC channel. The other restaurant can run Node, Python, Rust, a shell command — anything. Best for shelling out to external tools, running untrusted or crash-prone code in isolation, or orchestrating heterogeneous processes.

3. **Cluster** — clone your entire restaurant into N identical copies, all sharing the same front door (the same TCP socket). The original `master` process handles incoming diners, and a built-in load-balancer distributes them across worker copies. Best for scaling I/O-bound HTTP servers across all CPU cores without changing a line of your request-handling logic.

The lesson's hands-on thread: you will build an HTTP server with a deliberately CPU-blocking endpoint, watch it break under concurrent load, then fix it with a worker thread pool — keeping the event loop free for all other requests.

---

## What's Actually Happening

### The V8 Isolate and the Main Thread

Every Node process has exactly one V8 isolate running on the main thread. An isolate is a self-contained JavaScript execution environment: its own heap, its own garbage collector, its own call stack. When you `require` a module, define a function, or run `JSON.parse(bigString)`, that work happens here. If it runs for 200 ms, nothing else in Node can run for those 200 ms — no incoming request callbacks, no timers, nothing.

This is not a bug. It is a deliberate design: single-threaded JavaScript eliminates an entire class of concurrency bugs (data races, deadlocks, torn reads) at the cost of blocking on long-running synchronous work. The premise held fine when Node was doing primarily I/O. It holds less fine for CPU-intensive server code.

### Worker Threads (`worker_threads`)

`worker_threads` (stable since Node 12) gives you additional V8 isolates running on separate OS threads within the same process. Each worker has its own heap and event loop — they do not share the GC or the call stack with the main thread. Communication happens through a `MessageChannel`: you `postMessage(value)` and the receiving side gets an `'message'` event.

**Structured clone vs. transferable objects:**

By default, `postMessage` uses the structured clone algorithm. The sending side serializes the value — essentially a deep copy — and the receiving side deserializes it. For small payloads (a few kilobytes), this is negligible. For a 50 MB `Float64Array`, cloning takes measurable time and doubles peak memory.

The alternative is transferring ownership via the second argument of `postMessage`:

```js
const buf = new SharedArrayBuffer(1024 * 1024 * 50); // 50 MB
worker.postMessage({ buf }, [buf]); // transfer, not clone
```

After a transfer, the sending side's reference is neutered (zero-length). The receiving side owns the buffer. This is zero-copy: the OS just reassigns the memory mapping. Transferable types include `ArrayBuffer`, `MessagePort`, `ReadableStream`, `WritableStream`, `ImageBitmap` (in browsers), and a few others.

`SharedArrayBuffer` is a special case: it is not transferred or cloned — it is shared. Both the main thread and the worker can read and write the same physical memory simultaneously. This is powerful and dangerous. Reads and writes to overlapping regions without coordination produce data races. You coordinate with `Atomics` — a set of low-level atomic operations (`Atomics.add`, `Atomics.compareExchange`, `Atomics.wait`, etc.) that guarantee memory ordering.

**Worker Threads are not free.** Spawning a worker takes tens of milliseconds (V8 isolate startup + libuv thread). For tasks that arrive frequently and complete quickly, you want a pool of pre-warmed workers, not spawn-on-demand.

### `child_process`

`child_process` spawns a completely separate OS process. There is no shared heap. Communication is either:

- **stdio pipes**: the parent reads the child's stdout/stderr streams and writes to its stdin. Classic Unix composition.
- **IPC channel**: when you pass `{ stdio: ['pipe', 'pipe', 'pipe', 'ipc'] }` to `spawn`, or use `fork` (which sets this up automatically for Node children), you get a full-duplex message channel. `child.send(obj)` / `process.on('message', ...)`. The messages are JSON-serialized under the hood — no SharedArrayBuffer, no transferables.

The four main APIs:

| API | What it does | When to use |
|-----|-------------|-------------|
| `spawn(cmd, args)` | Launches a process; streams stdio | Long-running processes, streaming output |
| `exec(cmd, cb)` | Launches via shell; buffers output | Short shell commands, small output |
| `execFile(file, args, cb)` | Like exec, but no shell | Security-sensitive; avoid shell injection |
| `fork(modulePath)` | Spawns a Node child with IPC | Isolated Node logic, crash isolation |

`exec` is convenient but routes through `sh` or `cmd.exe`. If any part of the command string comes from user input, you have a shell injection vulnerability. Prefer `execFile` or `spawn` with explicit argument arrays.

### Cluster

`cluster` is a wrapper around `child_process.fork` tuned specifically for the pattern "run N identical copies of this server on N cores." The master process calls `cluster.fork()` once per desired worker, and each worker runs the same entry-point file. Each worker calls `server.listen()` independently, but the master hands the underlying socket file descriptor to each worker so they all share the same port. The master distributes incoming connections to workers using a round-robin algorithm (the default on all platforms except Windows, where it defers to the OS).

Workers are full Node processes. If a worker crashes, the master detects the `'exit'` event and can fork a replacement. This is the built-in auto-restart loop you will see in many `cluster` examples.

**Cluster vs. a process manager:** In practice, many production setups skip the cluster module entirely and use PM2 or the container orchestrator (e.g., one container per core, orchestrated by Kubernetes) to get the same parallelism without the master/worker bookkeeping in application code. Both are valid. Understanding cluster helps you reason about what those tools do under the hood.

### The Cost of IPC and Serialization

Every mechanism except `SharedArrayBuffer` serializes data at the boundary. Structured clone is fast for primitives and typed arrays, but serializing a deeply nested object graph of arbitrary JavaScript objects can be slow and memory-hungry. A common mistake is posting a 10 MB JSON string to a worker, having the worker parse it, do light work, and post the result back — when most of the elapsed time was the two serialization round-trips. Measure first. If serialization dominates, consider:

- Passing only the part of the data the worker needs.
- Passing a reference (e.g., a file path) and having the worker read the source itself.
- Using `SharedArrayBuffer` for numeric data and avoiding serialization entirely.
- Choosing child_process and piping the data as a stream rather than a message.

---

## The Workflow (Copy This)

This workflow takes you from a blocking server to a responsive one with a worker thread pool.

**Prerequisites:** Node installed, no external npm packages required for the core exercise.

### Step 1 — Build the breaking version

Create `server-blocking.mjs`:

```js
import http from 'node:http';

// Simulate a CPU-bound task: naive Fibonacci, intentionally slow
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}

const server = http.createServer((req, res) => {
  const url = new URL(req.url, 'http://localhost');

  if (url.pathname === '/fib') {
    const n = parseInt(url.searchParams.get('n') ?? '40', 10);
    const result = fib(n); // BLOCKS the event loop
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end(`fib(${n}) = ${result}\n`);
    return;
  }

  if (url.pathname === '/ping') {
    res.writeHead(200);
    res.end('pong\n');
    return;
  }

  res.writeHead(404);
  res.end('not found\n');
});

server.listen(3000, () => console.log('Listening on :3000'));
```

### Step 2 — Confirm the problem

In one terminal, start the server:
```
node server-blocking.mjs
```

In a second terminal, fire a slow request and a fast ping concurrently:
```
# Terminal 2 — start the slow request
curl "http://localhost:3000/fib?n=44" &

# Terminal 3 — ping should respond instantly; it won't
curl http://localhost:3000/ping
```

The ping hangs until fib(44) completes. The event loop is frozen.

### Step 3 — Write the worker

Create `fib-worker.mjs`. This file is the worker's entry point:

```js
import { parentPort, workerData } from 'node:worker_threads';

function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}

// workerData is the value passed at construction time
const result = fib(workerData.n);

// Send the result back to the parent, then the worker exits
parentPort.postMessage({ result });
```

### Step 4 — Build the worker pool

Create `worker-pool.mjs`:

```js
import { Worker } from 'node:worker_threads';
import { fileURLToPath } from 'node:url';
import path from 'node:path';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const WORKER_PATH = path.join(__dirname, 'fib-worker.mjs');

export class WorkerPool {
  #size;
  #workers = [];      // idle workers
  #queue = [];        // pending tasks

  constructor(size = 4) {
    this.#size = size;
    for (let i = 0; i < size; i++) {
      this.#spawnWorker();
    }
  }

  #spawnWorker() {
    // Workers are pre-warmed but idle; they receive workerData per-task
    // For a static worker script, we use a small inline runner and pass
    // the real script path as workerData so we can vary input per task.
    // Simpler approach: spawn fresh per task (acceptable for low volume).
    // This pool uses the "persistent worker + task routing" pattern.
  }

  /**
   * Run a task on the next available worker.
   * Returns a Promise that resolves with the result.
   */
  run(workerData) {
    return new Promise((resolve, reject) => {
      const task = { workerData, resolve, reject };

      if (this.#workers.length > 0) {
        this.#runTask(this.#workers.pop(), task);
      } else {
        this.#queue.push(task);
      }
    });
  }

  #runTask(worker, task) {
    const onMessage = (msg) => {
      cleanup();
      task.resolve(msg.result);
      // Return worker to the pool
      this.#reclaim(worker);
    };

    const onError = (err) => {
      cleanup();
      task.reject(err);
      // Worker errored; spawn a replacement
      this.#spawnFreshWorker();
    };

    const cleanup = () => {
      worker.removeListener('message', onMessage);
      worker.removeListener('error', onError);
    };

    worker.on('message', onMessage);
    worker.on('error', onError);
    worker.postMessage(task.workerData);
  }

  #reclaim(worker) {
    if (this.#queue.length > 0) {
      this.#runTask(worker, this.#queue.shift());
    } else {
      this.#workers.push(worker);
    }
  }

  #spawnFreshWorker() {
    const w = new Worker(WORKER_PATH, { workerData: null });
    // Worker is idle; add to pool
    this.#workers.push(w);
  }

  async destroy() {
    await Promise.all(this.#workers.map(w => w.terminate()));
  }
}
```

Note: this pool has workers pre-created but they need to accept variable input per task. For a persistent-worker pool with mutable `workerData`, the idiomatic pattern is to pass task parameters via `postMessage` rather than `workerData` (which is set at construction). A clean production version would use a "worker receives tasks from parentPort and posts results back" loop. The full example below shows this.

### Step 5 — Rewrite the worker for persistent operation

Replace `fib-worker.mjs` with a long-lived version that accepts multiple tasks:

```js
import { parentPort } from 'node:worker_threads';

function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}

// Stay alive and handle one task at a time
parentPort.on('message', ({ id, n }) => {
  const result = fib(n);
  parentPort.postMessage({ id, result });
});
```

And update `worker-pool.mjs` to route by task ID:

```js
import { Worker } from 'node:worker_threads';
import { fileURLToPath } from 'node:url';
import path from 'node:path';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const WORKER_PATH = path.join(__dirname, 'fib-worker.mjs');

export class WorkerPool {
  #workers = [];
  #queue = [];
  #pending = new Map(); // id -> { resolve, reject }
  #nextId = 0;

  constructor(size = Math.max(1, /* os.cpus().length - 1 */ 3)) {
    for (let i = 0; i < size; i++) {
      const w = new Worker(WORKER_PATH);
      w.on('message', ({ id, result }) => {
        const { resolve, worker } = this.#pending.get(id);
        this.#pending.delete(id);
        resolve(result);
        this.#reclaim(worker);
      });
      w.on('error', (err) => {
        // In production: find all tasks assigned to this worker and reject them
        console.error('Worker error', err);
      });
      this.#workers.push(w);
    }
  }

  run(n) {
    return new Promise((resolve, reject) => {
      const id = this.#nextId++;
      const task = { id, n, resolve, reject };
      if (this.#workers.length > 0) {
        this.#dispatch(this.#workers.pop(), task);
      } else {
        this.#queue.push(task);
      }
    });
  }

  #dispatch(worker, { id, n, resolve, reject }) {
    this.#pending.set(id, { resolve, reject, worker });
    worker.postMessage({ id, n });
  }

  #reclaim(worker) {
    if (this.#queue.length > 0) {
      this.#dispatch(worker, this.#queue.shift());
    } else {
      this.#workers.push(worker);
    }
  }

  async destroy() {
    for (const w of this.#workers) await w.terminate();
  }
}
```

### Step 6 — Build the fixed server

Create `server-fixed.mjs`:

```js
import http from 'node:http';
import { WorkerPool } from './worker-pool.mjs';
import os from 'node:os';

// Use one fewer than the total CPU count so the main thread has room
const pool = new WorkerPool(Math.max(1, os.cpus().length - 1));

const server = http.createServer(async (req, res) => {
  const url = new URL(req.url, 'http://localhost');

  if (url.pathname === '/fib') {
    const n = parseInt(url.searchParams.get('n') ?? '40', 10);
    if (n > 50) {
      res.writeHead(400);
      res.end('n too large\n');
      return;
    }
    try {
      const result = await pool.run(n); // non-blocking!
      res.writeHead(200, { 'Content-Type': 'text/plain' });
      res.end(`fib(${n}) = ${result}\n`);
    } catch (err) {
      res.writeHead(500);
      res.end('worker error\n');
    }
    return;
  }

  if (url.pathname === '/ping') {
    res.writeHead(200);
    res.end('pong\n');
    return;
  }

  res.writeHead(404);
  res.end('not found\n');
});

server.listen(3000, () => console.log('Listening on :3000 (worker pool active)'));

process.on('SIGTERM', async () => {
  server.close();
  await pool.destroy();
});
```

### Step 7 — Verify the fix

```
node server-fixed.mjs
```

```bash
# Terminal 2 — kick off a slow computation
curl "http://localhost:3000/fib?n=44" &

# Terminal 3 — ping responds immediately now
curl http://localhost:3000/ping
# → pong   (arrives in < 1 ms)
```

For a more rigorous test, use `autocannon` or `wrk` to hammer `/fib?n=44` with 10 concurrent connections while pinging `/ping`. In the blocking version, ping latency balloons to match fib time. In the fixed version, ping stays at baseline.

---

## Produce the Artifact

Here is the complete working set of files to drop into a directory and run:

**`fib-worker.mjs`** — persistent worker, handles one task at a time per thread:
```js
import { parentPort } from 'node:worker_threads';

function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}

parentPort.on('message', ({ id, n }) => {
  parentPort.postMessage({ id, result: fib(n) });
});
```

**`worker-pool.mjs`** — minimal but correct pool (see Step 5 above for the full listing).

**`server-fixed.mjs`** — HTTP server using the pool (see Step 6 above).

Run with:
```
node server-fixed.mjs
```

Extend the exercise by adding a `/cluster-info` route that returns `process.pid` — then wrap the whole thing in a Cluster master to see N different PIDs responding in round-robin.

---

## Pitfalls

### 1. Spawning a new Worker per request

**Mistake:** `new Worker('./fib-worker.mjs', { workerData: { n } })` inside each request handler.

**Why it hurts:** Worker startup takes tens of milliseconds. Under load, you spend more time spinning up isolates than doing computation. Memory spikes because you may have dozens of workers alive simultaneously.

**Fix:** Use a pool. Pre-warm N workers at startup. Queue tasks and dispatch to idle workers. This is the difference between hiring a full-time cook and interviewing a new cook for every order.

### 2. Posting large objects across the boundary without measuring

**Mistake:** `worker.postMessage(hugeJsObject)` where the object is tens of thousands of nested nodes.

**Why it hurts:** Structured clone walks every node recursively. For deeply nested graphs, this can take longer than the actual computation and allocates twice the memory.

**Fix:** Send only what the worker needs. If you need to share a large numeric dataset, use `SharedArrayBuffer` with `Float64Array` or similar typed arrays — these transfer at near-zero cost. For arbitrary object graphs, consider reformulating the problem: can the worker own the data from the start?

### 3. Using `SharedArrayBuffer` without `Atomics` for coordination

**Mistake:**
```js
// Main thread
sharedView[0] = 1; // signal "ready"

// Worker (racing)
while (sharedView[0] === 0) {} // spin-wait
const value = sharedView[1]; // may read stale data!
```

**Why it hurts:** CPU out-of-order execution and compiler optimizations mean memory writes may not be visible to other threads in the order you wrote them. The worker can see `sharedView[0] === 1` while `sharedView[1]` is still the old value.

**Fix:** Use `Atomics.store` / `Atomics.load` for any shared flag, and `Atomics.wait` / `Atomics.notify` for blocking synchronization. These insert the necessary memory barriers.

### 4. `exec` with unsanitized user input

**Mistake:**
```js
const { exec } = require('node:child_process');
exec(`convert ${req.query.filename} output.png`, cb);
```

**Why it hurts:** A filename of `"; rm -rf /;"` executes arbitrary shell commands.

**Fix:** Use `execFile` or `spawn` with separate argument arrays. Never interpolate user-controlled values into a shell string. Validate and allowlist the input before it touches a child process call.

### 5. Not handling worker `'error'` events

**Mistake:** Creating a Worker, attaching only a `'message'` listener, ignoring `'error'`.

**Why it hurts:** If the worker throws an unhandled exception, the `'error'` event fires on the Worker instance. In Node, an unhandled `'error'` event on an EventEmitter throws synchronously in the emitting context — crashing your main thread.

**Fix:** Always attach both `worker.on('message', ...)` and `worker.on('error', ...)`. In a pool, replace crashed workers and reject their in-flight promises.

### 6. Blocking the main thread with synchronous JSON parsing of huge payloads

**Mistake:** Thinking that only the compute-heavy math routes need offloading, while `JSON.parse(req.body)` of a 100 MB payload is "just I/O."

**Why it hurts:** Reading the bytes from the socket is I/O (non-blocking). But `JSON.parse` is synchronous JavaScript — it runs on the main thread and can block for hundreds of milliseconds on large inputs.

**Fix:** For genuinely huge payloads, parse in a worker thread or reject oversized requests at the edge. For moderately large payloads, streaming JSON parsers (`stream-json`, `clarinet`) parse in chunks between event loop ticks.

### 7. Cluster worker reuse — no request isolation

**Mistake:** Storing per-request state in a module-level variable in a Cluster worker and assuming it is isolated between requests.

**Why it hurts:** Each Cluster worker is a single-threaded Node process. Module-level state persists across requests within that worker. Concurrent requests to the same worker share the same global state.

**Fix:** Scope all state to the request. In-process global singletons (caches, connection pools) are fine, but mutable per-request state must live in the request handler's closure.

### 8. Forgetting that `cluster.fork()` re-executes the entire file

**Mistake:** Putting expensive initialization (DB connection pools, loading large ML models) at the top of the file, then calling `cluster.fork()` — and being surprised that each of N workers loads N copies of everything.

**Fix:** Guard expensive initialization behind `if (cluster.isWorker)`. The master should do only lightweight orchestration. Alternatively, use `child_process.fork` with a dedicated worker entry point that only loads what it needs.

---

## Terms Used

**V8 Isolate**
A self-contained JavaScript execution environment: its own heap, GC, call stack. Each Worker Thread gets its own isolate. The main thread is one isolate. Isolates cannot share heap objects directly.

**Worker Thread**
A V8 isolate running on a separate OS thread within the same process, exposed via Node's `worker_threads` module. Has its own event loop and heap; communicates with other threads via message passing or `SharedArrayBuffer`.

**Structured Clone**
The algorithm Node uses to serialize values for `postMessage`. Deep-copies most JavaScript value types (objects, arrays, Maps, Sets, TypedArrays). Cannot clone functions, DOM nodes, or class instances with prototype methods. Performance scales with object graph size.

**Transferable**
An object type that can be moved (not copied) between threads via the second argument of `postMessage`. After transfer, the sender's reference is neutered (zero-length). Includes `ArrayBuffer` and `MessagePort`. Zero-copy for typed arrays.

**SharedArrayBuffer**
A fixed-length raw binary data buffer that is shared — not cloned or transferred — between a main thread and one or more workers. Both sides see the same physical memory. Requires `Atomics` for safe concurrent access.

**Atomics**
A global object providing atomic memory operations over `SharedArrayBuffer`s. Ensures memory ordering guarantees across threads. Key methods: `Atomics.load`, `Atomics.store`, `Atomics.add`, `Atomics.compareExchange`, `Atomics.wait`, `Atomics.notify`.

**MessageChannel / MessagePort**
A pair of connected ports for bidirectional message passing. `new MessageChannel()` returns `{ port1, port2 }`. You can transfer a `MessagePort` to a worker, creating a direct communication channel between two workers that bypasses the main thread.

**child_process**
Node's built-in module for spawning OS-level child processes. Key APIs: `spawn`, `exec`, `execFile`, `fork`. Child processes are separate OS processes with no shared heap. Communicate via stdio pipes or IPC.

**IPC (Inter-Process Communication)**
The message channel established between a parent and a Node child forked with `child_process.fork` (or spawn with `'ipc'` in stdio). Messages are JSON-serialized. Exposed via `child.send()` / `process.on('message')`.

**Cluster**
Node's built-in module for running multiple identical worker processes that share a single TCP/UDP socket. The master distributes connections to workers via round-robin. Each worker is a full Node process.

**Round-Robin**
The default connection distribution strategy in `cluster`: the master hands each new connection to the next worker in a circular sequence, regardless of worker load. Simple, but not work-stealing.

**Backpressure (in IPC context)**
The phenomenon where a sender posts messages faster than the receiver can process them. IPC channels buffer messages in memory. In extreme cases, the buffer grows unboundedly. Monitor `channel.bufferedAmount` or use request/response protocols to avoid flooding a worker.

**Worker Pool**
A fixed-size collection of pre-warmed workers and a queue of pending tasks. Tasks are dispatched to idle workers; if all workers are busy, tasks queue. Workers are reused across tasks to amortize startup cost.

**Structured Clone vs. JSON**
`JSON.stringify` / `JSON.parse` are a subset of structured clone — they cannot handle circular references, `Date`, `Map`, `Set`, `ArrayBuffer`, etc. Structured clone handles all of these. For IPC between processes, Node uses JSON under the hood for `child.send()`; for `postMessage` between Worker Threads, it uses the full structured clone algorithm.

---

## Going Deeper

**Understand what you just built:**
- Read the Node.js docs for `worker_threads`, especially the section on `workerData`, `parentPort`, `MessageChannel`, and `receiveMessageOnPort` (the synchronous receive, useful for `Atomics.wait`-based patterns).
- Read the `Atomics` reference on MDN — even if you never write low-level concurrent code, the memory model section explains why plain reads/writes across threads are unsafe.

**Expand the exercise:**
- Add a `/cluster-info` endpoint, wrap the server in a Cluster master, and use `ab` or `autocannon` to observe which PIDs serve requests.
- Replace the toy `fib` with a real CPU task: bcrypt hashing via `node:crypto`'s `scrypt`, or a matrix multiplication over a `Float64Array` passed as a transferable.
- Implement a `work-stealing` pool variant where workers pull from a shared queue rather than being dispatched by a central coordinator.

**Libraries worth knowing:**
- `Piscina` — a production-grade worker thread pool with proper backpressure, histogram metrics, and TypeScript support. Essentially what you just built, battle-tested.
- `workerpool` — similar, also supports `child_process`-based workers.
- PM2 — a process manager that replicates the cluster pattern externally, with monitoring, log rotation, and auto-restart.

**When the event loop still isn't enough:**
Rung 9 — Memory, Profiling, and Performance — takes you inside the running process: how to measure event-loop lag directly, how to tell a legitimate GC pause from a spin that the profiler will blame on your code, and how to use the V8 inspector to find the function that is eating your milliseconds. The worker thread knowledge from this rung is prerequisite: you will need to profile worker threads separately from the main thread, since each isolate has its own profiler.
