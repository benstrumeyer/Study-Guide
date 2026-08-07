# Scaling Work: Worker Threads, Cluster, and Child Processes
> **One thread is not enough**: Node's three escape hatches for CPU-bound and multi-process parallelism — and how to choose between them.

**Tier:** Expert  ·  **Lesson handle:** Take a CPU-bound endpoint that blocks the event loop, offload the heavy computation to a worker thread pool, and demonstrate that the server stays responsive to other requests under load — then articulate when you'd reach for cluster or child_process instead.

---

## Intuition

Picture a restaurant with a single chef. The front-of-house takes orders as fast as customers walk in, but the moment one table orders a 40-minute braised short rib, every other table waits. The dining room — your event loop — is idle while the chef — your JavaScript thread — is locked up.

The event loop is extraordinarily good at taking orders, passing tickets to the kitchen, and delivering plates — network I/O, file reads, and DNS lookups are handled by libuv's thread pool or the OS, and the event loop only pays attention when a result is ready. But it has exactly one thread for running your JavaScript. Ask it to compute an expensive hash, sort a million-row dataset, or parse a 200 MB JSON blob, and you have handed the kitchen a 40-minute ticket and told everyone else to wait.

The three escapes:

1. **Worker Threads** — hire another chef in the same kitchen (same process). They can share ingredients from a shared pantry (`SharedArrayBuffer`), or you can hand dishes through the pass-through window (message passing with serialization). Best for CPU-bound JavaScript work in your own codebase.

2. **Child Processes** — open a second, entirely separate restaurant under your brand. Communication is via stdin/stdout/stderr pipes or a built-in IPC channel. The other restaurant can run Node, Python, Rust, a shell command — anything. Best for shelling out to external tools or isolating untrusted, crash-prone code.

3. **Cluster** — clone your entire restaurant into N identical copies, all sharing the same front door (the same TCP socket). The primary process accepts incoming diners and distributes them across worker copies. Best for scaling an I/O-bound HTTP server across all CPU cores without changing request-handling logic.

```mermaid
flowchart TD
    A[Work the event loop cannot absorb] --> B{What kind of work?}
    B -->|CPU-bound JavaScript<br/>in your own codebase| C[worker_threads<br/>+ a pool]
    B -->|External binary, other language,<br/>untrusted or crash-prone code| D[child_process<br/>spawn / execFile / fork]
    B -->|Whole server needs<br/>more cores for I/O throughput| E[cluster<br/>or PM2 / containers]
    C --> F{Large numeric data<br/>crossing the boundary?}
    F -->|Yes| G[SharedArrayBuffer + Atomics<br/>or transfer ArrayBuffers]
    F -->|No| H[postMessage structured clone]
```
**The decision comes down to what the work is: your own CPU-bound JS → worker threads; foreign/untrusted processes → child_process; scaling a whole server across cores → cluster.**

The lesson's hands-on thread: build an HTTP server with a deliberately CPU-blocking endpoint, watch it break under concurrent load, then fix it with a worker thread pool.

---

## What's Actually Happening

### The V8 Isolate and the Main Thread

Every Node process has exactly one V8 isolate running on the main thread. An isolate is a self-contained JavaScript execution environment: its own heap, garbage collector, and call stack. When you `require` a module or run `JSON.parse(bigString)`, that work happens here. If it runs for 200 ms, nothing else in Node can run for those 200 ms — no incoming request callbacks, no timers, nothing.

This is deliberate design, not a bug: single-threaded JavaScript eliminates an entire class of concurrency bugs (data races, deadlocks, torn reads) at the cost of blocking on long-running synchronous work. The premise held fine when Node was doing primarily I/O. It holds less fine for CPU-intensive server code.

> **Common misconception:** "Node is multithreaded because libuv has a thread pool, so my JavaScript already runs in parallel." No — libuv's threads run *native* operations (file I/O, DNS, crypto primitives). Your JavaScript runs on exactly one thread unless you explicitly create worker threads.

### Worker Threads (`worker_threads`)

`worker_threads` (stable since Node 12) gives you additional V8 isolates running on separate OS threads within the same process. Each worker has its own heap and event loop — they do not share the GC or call stack with the main thread. Communication happens through a message channel: you `postMessage(value)` and the receiving side gets a `'message'` event.

**Structured clone vs. transferable objects:**

By default, `postMessage` uses the structured clone algorithm: the sending side serializes the value — essentially a deep copy — and the receiving side deserializes it. For small payloads this is negligible. For a 50 MB `Float64Array`, cloning takes measurable time and doubles peak memory.

The alternative is transferring ownership via the second argument of `postMessage`:

```js
const buf = new ArrayBuffer(1024 * 1024 * 50); // 50 MB
worker.postMessage({ buf }, [buf]); // transfer, not clone
```

After a transfer, the sending side's buffer is detached (zero-length); the receiving side owns it. This is zero-copy: the memory just changes owner. Transferable types include `ArrayBuffer`, `MessagePort`, and (in recent Node versions) web `ReadableStream`/`WritableStream`.

`SharedArrayBuffer` is a third mechanism: neither transferred nor cloned — shared. Both the main thread and the worker read and write the same physical memory simultaneously. This is powerful and dangerous: uncoordinated reads and writes to overlapping regions produce data races. You coordinate with `Atomics` — low-level atomic operations (`Atomics.add`, `Atomics.compareExchange`, `Atomics.wait`, etc.) that guarantee memory ordering.

> **Common misconception:** "A `SharedArrayBuffer` goes in the transfer list like an `ArrayBuffer`." It doesn't — SharedArrayBuffers are not transferable. Posting one in a message *shares* it automatically; putting it in the transfer list throws.

**Worker threads are not free.** Spawning one takes tens of milliseconds (V8 isolate startup + thread creation). For tasks that arrive frequently and complete quickly, you want a pool of pre-warmed workers, not spawn-on-demand.

### `child_process`

`child_process` spawns a completely separate OS process. There is no shared heap. Communication is either:

- **stdio pipes**: the parent reads the child's stdout/stderr streams and writes to its stdin. Classic Unix composition.
- **IPC channel**: when you pass `{ stdio: ['pipe', 'pipe', 'pipe', 'ipc'] }` to `spawn`, or use `fork` (which sets this up automatically for Node children), you get a full-duplex message channel: `child.send(obj)` / `process.on('message', ...)`. Messages are JSON-serialized by default (an opt-in `serialization: 'advanced'` mode uses V8 serialization instead) — no SharedArrayBuffer, no transferables.

The four main APIs:

| API | What it does | When to use |
|-----|-------------|-------------|
| `spawn(cmd, args)` | Launches a process; streams stdio | Long-running processes, streaming output |
| `exec(cmd, cb)` | Launches via shell; buffers output | Short shell commands, small output |
| `execFile(file, args, cb)` | Like exec, but no shell | Security-sensitive; avoid shell injection |
| `fork(modulePath)` | Spawns a Node child with IPC | Isolated Node logic, crash isolation |

`exec` is convenient but routes through `sh` or `cmd.exe`. If any part of the command string comes from user input, you have a shell injection vulnerability. Prefer `execFile` or `spawn` with explicit argument arrays.

### Cluster

`cluster` is a wrapper around `child_process.fork` tuned for the pattern "run N identical copies of this server on N cores." The primary process (called "master" in pre-Node-16 docs) calls `cluster.fork()` once per desired worker, and each worker runs the same entry-point file. Each worker calls `server.listen()` independently, but under the hood they all share the same port: the primary accepts connections and distributes them to workers round-robin (the default on all platforms except Windows, where it defers to the OS).

Workers are full Node processes. If a worker crashes, the primary sees the `'exit'` event and can fork a replacement — the built-in auto-restart loop you will see in many `cluster` examples.

**Cluster vs. a process manager:** many production setups skip the cluster module and use PM2 or the container orchestrator (e.g., one container per core under Kubernetes) to get the same parallelism without primary/worker bookkeeping in application code. Both are valid. Understanding cluster helps you reason about what those tools do under the hood.

> **Common misconception:** "Cluster makes slow requests faster." It doesn't — each request still runs on one single-threaded worker. Cluster increases *throughput* (more requests in parallel across cores); a CPU-bound request blocks its worker exactly as before. For per-request latency on CPU-bound work, you need worker threads.

### The Cost of IPC and Serialization

Every mechanism except `SharedArrayBuffer` serializes data at the boundary. Structured clone is fast for primitives and typed arrays, but serializing a deeply nested object graph can be slow and memory-hungry. A common mistake is posting a 10 MB JSON string to a worker, having the worker parse it, do light work, and post the result back — when most of the elapsed time was the two serialization round-trips. Measure first. If serialization dominates:

- Pass only the part of the data the worker needs.
- Pass a reference (e.g., a file path) and have the worker read the source itself.
- Use `SharedArrayBuffer` for numeric data and avoid serialization entirely.
- Choose child_process and pipe the data as a stream rather than a message.

---

## The Workflow (Copy This)

This workflow takes you from a blocking server to a responsive one with a worker thread pool.

**Prerequisites:** Node installed, no external npm packages required.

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

Create `fib-worker.mjs`. This first version handles exactly one task, passed at construction via `workerData`, then exits:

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

This works, but it forces spawn-per-task: `workerData` is set once at construction and cannot change. A pool needs long-lived workers that accept a *stream* of tasks — so task parameters must flow through `postMessage`, not `workerData`.

### Step 4 — Build the worker pool

Create `worker-pool.mjs`. The pool pre-spawns N workers, dispatches tasks to idle ones, queues the rest, and routes responses back to the right caller by task ID (a worker may serve many tasks over its lifetime):

```js
import { Worker } from 'node:worker_threads';
import { fileURLToPath } from 'node:url';
import path from 'node:path';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const WORKER_PATH = path.join(__dirname, 'fib-worker.mjs');

export class WorkerPool {
  #idle = [];           // workers awaiting a task
  #all = [];            // every worker, busy or idle (for destroy)
  #queue = [];          // pending tasks
  #pending = new Map(); // id -> { resolve, reject, worker }
  #nextId = 0;

  constructor(size = 4) {
    for (let i = 0; i < size; i++) {
      const w = new Worker(WORKER_PATH);
      w.on('message', ({ id, result }) => {
        const { resolve, worker } = this.#pending.get(id);
        this.#pending.delete(id);
        resolve(result);
        this.#reclaim(worker);
      });
      w.on('error', (err) => {
        // In production: reject all tasks assigned to this worker
        // and spawn a replacement
        console.error('Worker error', err);
      });
      this.#idle.push(w);
      this.#all.push(w);
    }
  }

  run(n) {
    return new Promise((resolve, reject) => {
      const task = { id: this.#nextId++, n, resolve, reject };
      if (this.#idle.length > 0) {
        this.#dispatch(this.#idle.pop(), task);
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
      this.#idle.push(worker);
    }
  }

  async destroy() {
    for (const w of this.#all) await w.terminate();
  }
}
```

This pool assumes the worker stays alive and accepts tasks via `postMessage` — the next step rewrites the worker to match.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Main thread (HTTP server)
    participant P as WorkerPool
    participant W as Worker thread

    C->>M: GET /fib?n=44
    M->>P: pool.run(44)
    P->>W: postMessage({id, n: 44})
    Note over M: Event loop stays free —<br/>serves /ping instantly
    C->>M: GET /ping
    M-->>C: pong
    W->>W: fib(44) on its own thread
    W->>P: postMessage({id, result})
    P->>M: resolve promise for id
    M-->>C: fib(44) = ...
```
**The main thread only routes messages; the CPU burn happens on the worker's thread, so other requests are never blocked.**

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

Because the `'message'` listener keeps `parentPort` referenced, the worker's event loop never drains and the thread stays alive until `terminate()`.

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
# → pong   (arrives essentially instantly)
```

For a more rigorous test, use `autocannon` or `wrk` to hammer `/fib?n=44` with 10 concurrent connections while pinging `/ping`. In the blocking version, ping latency balloons to match fib time. In the fixed version, ping stays at baseline.

---

## Produce the Artifact

The complete working set of files to drop into a directory and run:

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

**`worker-pool.mjs`** — minimal but correct pool (see Step 4 above for the full listing).

**`server-fixed.mjs`** — HTTP server using the pool (see Step 6 above).

Run with:
```
node server-fixed.mjs
```

Extend the exercise by adding a `/cluster-info` route that returns `process.pid` — then wrap the whole thing in a cluster primary to see N different PIDs responding in round-robin.

---

## Pitfalls

### 1. Spawning a new Worker per request

**Mistake:** `new Worker('./fib-worker.mjs', { workerData: { n } })` inside each request handler.

**Why it hurts:** Worker startup takes tens of milliseconds. Under load, you spend more time spinning up isolates than doing computation, and memory spikes because dozens of workers may be alive simultaneously.

**Fix:** Use a pool. Pre-warm N workers at startup, queue tasks, dispatch to idle workers. This is the difference between hiring a full-time cook and interviewing a new cook for every order.

### 2. Posting large objects across the boundary without measuring

**Mistake:** `worker.postMessage(hugeJsObject)` where the object is tens of thousands of nested nodes.

**Why it hurts:** Structured clone walks every node recursively. For deeply nested graphs, this can take longer than the actual computation and allocates twice the memory.

**Fix:** Send only what the worker needs. For large numeric datasets, use `SharedArrayBuffer` (shared, zero serialization) or transfer an `ArrayBuffer` (zero-copy move). For arbitrary object graphs, consider reformulating the problem: can the worker own the data from the start?

### 3. Using `SharedArrayBuffer` without `Atomics` for coordination

**Mistake:**
```js
// Main thread
sharedView[0] = 1; // signal "ready"

// Worker (racing)
while (sharedView[0] === 0) {} // spin-wait
const value = sharedView[1]; // may read stale data!
```

**Why it hurts:** CPU out-of-order execution and compiler optimizations mean memory writes may not become visible to other threads in the order you wrote them. The worker can see `sharedView[0] === 1` while `sharedView[1]` is still the old value.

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

**Why it hurts:** If the worker throws an unhandled exception, the `'error'` event fires on the Worker instance. An unhandled `'error'` event on an EventEmitter throws synchronously in the emitting context — crashing your main thread.

**Fix:** Always attach both `worker.on('message', ...)` and `worker.on('error', ...)`. In a pool, replace crashed workers and reject their in-flight promises.

### 6. Blocking the main thread with synchronous JSON parsing of huge payloads

**Mistake:** Thinking that only the compute-heavy math routes need offloading, while `JSON.parse(req.body)` of a 100 MB payload is "just I/O."

**Why it hurts:** Reading the bytes from the socket is I/O (non-blocking). But `JSON.parse` is synchronous JavaScript — it runs on the main thread and can block for hundreds of milliseconds on large inputs.

**Fix:** For genuinely huge payloads, parse in a worker thread or reject oversized requests at the edge. For moderately large payloads, streaming JSON parsers (`stream-json`, `clarinet`) parse in chunks between event loop ticks.

### 7. Cluster worker reuse — no request isolation

**Mistake:** Storing per-request state in a module-level variable in a cluster worker and assuming it is isolated between requests.

**Why it hurts:** Each cluster worker is a single-threaded Node process. Module-level state persists across requests within that worker; concurrent requests to the same worker share it.

**Fix:** Scope all state to the request. In-process global singletons (caches, connection pools) are fine, but mutable per-request state must live in the request handler's closure.

### 8. Forgetting that `cluster.fork()` re-executes the entire file

**Mistake:** Putting expensive initialization (DB connection pools, loading large ML models) at the top of the file, then calling `cluster.fork()` — and being surprised that each of N workers loads its own copy of everything.

**Fix:** Guard expensive initialization behind `if (cluster.isWorker)` so the primary does only lightweight orchestration. Alternatively, use `child_process.fork` with a dedicated worker entry point that only loads what it needs.

---

## Terms Used

**V8 Isolate**
A self-contained JavaScript execution environment: its own heap, GC, call stack. Each worker thread gets its own isolate; the main thread is one isolate. Isolates cannot share heap objects directly.

**Worker Thread**
A V8 isolate running on a separate OS thread within the same process, exposed via Node's `worker_threads` module. Has its own event loop and heap; communicates via message passing or `SharedArrayBuffer`.

**Structured Clone**
The algorithm Node uses to serialize values for `postMessage`. Deep-copies most JavaScript value types (objects, arrays, Maps, Sets, TypedArrays). Cannot clone functions or DOM nodes; class instances are copied as plain objects, losing their prototype. Performance scales with object graph size.

**Transferable**
An object type that can be moved (not copied) between threads via the second argument of `postMessage`. After transfer, the sender's reference is detached (zero-length). Includes `ArrayBuffer` and `MessagePort`. Zero-copy for typed-array backing buffers.

**SharedArrayBuffer**
A fixed-length raw binary data buffer that is shared — not cloned or transferred — between a main thread and one or more workers. Both sides see the same physical memory. Requires `Atomics` for safe concurrent access.

**Atomics**
A global object providing atomic memory operations over `SharedArrayBuffer`s with memory-ordering guarantees across threads. Key methods: `Atomics.load`, `Atomics.store`, `Atomics.add`, `Atomics.compareExchange`, `Atomics.wait`, `Atomics.notify`.

**MessageChannel / MessagePort**
A pair of connected ports for bidirectional message passing. `new MessageChannel()` returns `{ port1, port2 }`. You can transfer a `MessagePort` to a worker, creating a direct channel between two workers that bypasses the main thread.

**child_process**
Node's built-in module for spawning OS-level child processes. Key APIs: `spawn`, `exec`, `execFile`, `fork`. Children are separate OS processes with no shared heap; they communicate via stdio pipes or IPC.

**IPC (Inter-Process Communication)**
The message channel established between a parent and a Node child forked with `child_process.fork` (or spawn with `'ipc'` in stdio). Messages are JSON-serialized by default. Exposed via `child.send()` / `process.on('message')`.

**Cluster**
Node's built-in module for running multiple identical worker processes that share a single TCP/UDP socket. The primary distributes connections to workers via round-robin. Each worker is a full Node process.

**Round-Robin**
The default connection distribution strategy in `cluster` (except on Windows): the primary hands each new connection to the next worker in a circular sequence, regardless of worker load. Simple, but not work-stealing.

**Backpressure (in IPC context)**
A sender posting messages faster than the receiver can process them. IPC channels buffer messages in memory, and the buffer can grow unboundedly. `child.send()` returns `false` when the channel buffer is full — respect it, or use a request/response protocol so a worker never has more than a bounded number of tasks in flight.

**Worker Pool**
A fixed-size collection of pre-warmed workers plus a queue of pending tasks. Tasks are dispatched to idle workers; if all are busy, tasks queue. Workers are reused across tasks to amortize startup cost.

**Structured Clone vs. JSON**
`JSON.stringify` / `JSON.parse` handle a subset of what structured clone does — no circular references, `Date`, `Map`, `Set`, `ArrayBuffer`, etc. Node uses JSON by default for `child.send()` between processes; `postMessage` between worker threads uses the full structured clone algorithm.

---

## Going Deeper

**Understand what you just built:**
- Read the Node.js docs for `worker_threads`, especially `workerData`, `parentPort`, `MessageChannel`, and `receiveMessageOnPort` (the synchronous receive, useful for `Atomics.wait`-based patterns).
- Read the `Atomics` reference on MDN — even if you never write low-level concurrent code, the memory model section explains why plain reads/writes across threads are unsafe.

**Expand the exercise:**
- Add a `/cluster-info` endpoint, wrap the server in a cluster primary, and use `ab` or `autocannon` to observe which PIDs serve requests.
- Replace the toy `fib` with a real CPU task: password hashing via `node:crypto`'s `scrypt`, or a matrix multiplication over a `Float64Array` passed as a transferable.
- Implement a work-stealing pool variant where workers pull from a shared queue rather than being dispatched by a central coordinator.

**Libraries worth knowing:**
- `Piscina` — a production-grade worker thread pool with proper backpressure, histogram metrics, and TypeScript support. Essentially what you just built, battle-tested.
- `workerpool` — similar, also supports `child_process`-based workers.
- PM2 — a process manager that replicates the cluster pattern externally, with monitoring, log rotation, and auto-restart.

**When the event loop still isn't enough:**
Rung 9 — Memory, Profiling, and Performance — takes you inside the running process: measuring event-loop lag directly, telling a legitimate GC pause from a spin the profiler will blame on your code, and using the V8 inspector to find the function eating your milliseconds. The worker thread knowledge from this rung is prerequisite: you will need to profile worker threads separately from the main thread, since each isolate has its own profiler.

---

## Check yourself

1. Why does a CPU-bound route freeze *every* request in a plain Node server, and why doesn't file I/O cause the same freeze?
2. What is the difference between cloning, transferring, and sharing when moving data to a worker thread — and which API mechanism corresponds to each?
3. Why must task parameters flow through `postMessage` rather than `workerData` in a worker *pool*?
4. Your service needs to run an untrusted user-supplied script and also parallelize an in-house image-resizing function. Which mechanism for each, and why?
5. Why is `sharedView[0] = 1` as a "ready" flag unsafe even though JavaScript has no data races within one thread?

<details><summary>Answers</summary>

1. All JavaScript runs on one thread (one V8 isolate); a synchronous computation occupies it, so no other callbacks — timers, request handlers — can run. File I/O is performed by libuv's thread pool / the OS, so the JS thread is free while it happens.
2. **Cloning** = structured clone via plain `postMessage(value)`: deep copy, both sides have independent data. **Transferring** = `postMessage(value, [arrayBuffer])`: zero-copy move; the sender's buffer is detached. **Sharing** = `SharedArrayBuffer`: both sides access the same memory simultaneously (coordinated with `Atomics`); it is neither cloned nor transferred.
3. `workerData` is fixed at worker construction. A pool reuses long-lived workers across many tasks, so per-task input must arrive over the message channel; the worker stays alive via its `'message'` listener and results are routed back by task ID.
4. Untrusted script → `child_process` (separate OS process: crash and memory isolation, can drop privileges, can run any runtime). Image resizing → `worker_threads` pool (CPU-bound JS/native work in your own codebase, cheaper than processes, can share/transfer pixel buffers).
5. CPU and compiler reordering mean writes may become visible to *another thread* out of order — the worker can observe the flag set before the data write is visible. `Atomics.store`/`Atomics.load` (or `wait`/`notify`) insert the memory barriers that guarantee ordering.

</details>

---

## TL;DR

| | Worker Threads | child_process | Cluster |
|---|---|---|---|
| **Unit** | Thread (own V8 isolate), same process | Separate OS process, any runtime | N forked copies of your server |
| **Best for** | CPU-bound JS in your codebase | External tools, untrusted/crashy code | Scaling I/O throughput across cores |
| **Data exchange** | postMessage (structured clone), transfer `ArrayBuffer`, share `SharedArrayBuffer`+`Atomics` | stdio streams or JSON IPC (`fork`) | JSON IPC; sockets shared via primary |

- The event loop has exactly one JS thread; any synchronous computation blocks *all* requests. libuv's thread pool parallelizes native I/O, not your JavaScript.
- Never spawn a worker per request — startup costs tens of ms. Pre-warm a pool, feed tasks via `postMessage`, route results by task ID.
- `workerData` is construction-time only; pooled workers take task input over the message channel.
- Serialization is the hidden tax: measure it, send less, transfer or share big numeric buffers.
- `SharedArrayBuffer` without `Atomics` = data races from memory reordering.
- Never `exec` with user input — shell injection; use `execFile`/`spawn` with argument arrays.
- Always handle worker `'error'` events, or an unhandled emitter error crashes the main thread.
- Cluster raises throughput, not per-request speed; many shops use PM2/containers instead — same idea, external.
