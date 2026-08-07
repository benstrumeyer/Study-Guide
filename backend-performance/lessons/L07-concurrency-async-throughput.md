
# Lesson 7 — Concurrency and Async for Throughput

> **A thread blocked waiting on a database call is doing nothing useful**: async I/O is the art of not wasting that idle time — letting one thread serve hundreds of in-flight requests because almost all of them are waiting at any given instant.

**Tier:** Advanced  ·  **Lesson handle:** A demonstration that one async worker serves many concurrent I/O-bound requests at higher throughput than a blocking equivalent, plus a note on what happens when a CPU-bound task runs on that event loop and how to offload it, and one sentence on bounded-queue backpressure.

---

## Intuition

Picture a restaurant on a Saturday night. Every table wants to order, eat, and pay. The kitchen — not the waiter — is the slow part. Food takes ten minutes; taking an order takes thirty seconds.

Now imagine two management philosophies.

**Philosophy A — the blocking waiter.** One waiter per table. She walks to table four, takes the order, carries it to the kitchen window, and stands there reading her phone while the kitchen cooks. Ten minutes later she picks up the food, delivers it, and only then walks to table five. The restaurant hires one waiter for every table that might be occupied simultaneously. On a busy night, thirty waiters are all standing at the kitchen window doing nothing. Staff cost is enormous; throughput per waiter is terrible.

**Philosophy B — the async waiter.** One waiter covers the whole floor. She walks to table four, takes the order, drops the ticket at the kitchen window, and immediately walks to table five. Then six, seven, eight. When she swings back past the kitchen window and sees table four's food is up, she grabs the plates and delivers them. Then she takes table nine's order. The kitchen is still the bottleneck — it still takes ten minutes per dish — but the waiter is never idle. The same one person covers thirty tables because at any moment almost all thirty tables are just... waiting on the kitchen.

The kitchen is your database, your remote API, your disk. The waiter is your thread. The blocking model chains a thread to each request for the whole duration of the I/O. The async model chains a thread only to active CPU work, releasing it the moment the request is waiting on I/O, picking it back up when the result arrives.

The crucial insight: this only works because the bottleneck is the kitchen, not the waiter. If the waiter had to spend ten minutes at each table doing complex multi-step tableside cooking, you would need more waiters regardless of philosophy. That is the CPU-bound case, and it changes everything.

---

## What's Actually Happening

### Blocking I/O: The Thread Sits and Waits

When you call a database synchronously in a classic thread-per-request model, the sequence at the OS level is:

1. Your application code calls the database driver.
2. The driver sends a TCP packet to the database server.
3. Your thread calls `recv()` (or equivalent) and is immediately put to sleep by the OS scheduler.
4. The database does its work — maybe 5 ms, maybe 200 ms.
5. The database sends a response packet; the OS wakes your thread.
6. Your thread reads the data and continues.

During step 3 through 5, your thread is parked. It is consuming its stack memory (commonly somewhere between 256 KB and several MB depending on the runtime and configuration) and a slot in the scheduler, but it is not using the CPU at all. It is simply waiting.

Under the thread-per-request model, you need one thread per concurrent request. If you want to handle five hundred simultaneous users, you need five hundred threads. That is a lot of memory and a lot of context-switch overhead as the OS continuously cycles through them.

### Non-Blocking I/O: Start It, Set It Aside, Resume Later

Non-blocking I/O changes step 3. Instead of asking the OS "give me the data, and park me until you have it," the application says "tell me when data is available; don't park me." Control returns immediately to the caller. The application registers a callback (or sets up a coroutine continuation, or an async/await suspension point — different notations, same underlying mechanism) and goes off to do other work.

The OS kernel provides mechanisms like `epoll` (Linux), `kqueue` (BSD/macOS), or `IOCP` (Windows) that watch many sockets simultaneously and notify the application when any one of them has data ready. A single monitoring call can watch tens of thousands of sockets at once. This is the primitive that makes the event loop possible.

### The Event Loop

An event loop is conceptually simple:

```
loop forever:
    events = wait_for_any_io_or_timer_to_become_ready()
    for each event:
        run the continuation registered for that event
```

One thread (or a small fixed number) runs this loop. When your async database call completes, the event loop picks up the continuation — the rest of your request handler — and runs it to the next `await` point. At that point control yields back to the loop, which handles another ready event.

Because CPU work between `await` points is typically short (a few microseconds of request parsing, a few microseconds of response serialization), the loop can cycle through thousands of pending requests every second. At any given millisecond, most of those requests are suspended at an `await`, waiting on I/O, using essentially no resources. Only the handful that have I/O results ready are running.

This is how a single-threaded event loop can serve many thousands of concurrent I/O-bound connections. It is not magic; it is accounting. The math works because idle waiters are free.

```mermaid
sequenceDiagram
    participant T as Event Loop Thread
    participant DB as Database
    T->>DB: Request A: send query (non-blocking)
    Note over T: doesn't wait — moves on
    T->>DB: Request B: send query (non-blocking)
    Note over T: doesn't wait — moves on
    T->>DB: Request C: send query (non-blocking)
    DB-->>T: Response A ready
    Note over T: resumes Request A, runs to next await/completion
    DB-->>T: Response B ready
    Note over T: resumes Request B, runs to next await/completion
    DB-->>T: Response C ready
    Note over T: resumes Request C, runs to next await/completion
```
**One thread serves three requests at once by never parking on I/O — it fires off each query and resumes whichever response lands next.**

### The Three Models Side by Side

**Thread-per-request with blocking I/O**

Every concurrent request owns a thread for its entire lifetime. The code is straightforward — you write top-to-bottom synchronous logic, and the OS handles the scheduling. The cost is that memory and scheduler slots scale linearly with concurrency. At low concurrency this is perfectly fine. Under high concurrency it becomes expensive, and under very high concurrency the constant context switching starts to burn meaningful CPU just managing threads that are mostly sleeping.

The model is honest: if a function takes time, the caller waits. There are no hidden async gotchas. Most traditional web frameworks — Java Servlets pre-virtual-threads, Ruby MRI, PHP-FPM — work this way.

**Async event loop**

A small, fixed number of threads run the event loop. Concurrency is achieved by never blocking a thread. This delivers dramatically better memory efficiency and throughput per thread for I/O-heavy workloads. Node.js runs a single-threaded event loop by default; Python's asyncio, Rust's Tokio, and Go's goroutine scheduler (which is more nuanced but shares the non-blocking I/O principle) all live in this family.

The demand is strict: every operation that might block must be explicitly non-blocking. One synchronous blocking call anywhere in your code path poisons the event loop for every other request. The model requires discipline throughout the codebase.

**Worker pool**

A bounded set of worker threads (or processes) pull tasks off a queue. This sits between the two extremes. It caps thread count like the event loop model but lets workers use blocking I/O. CPU work is naturally distributed across workers. Worker pools are the natural model for CPU-heavy work, and they are often combined with an event loop front end: the event loop handles I/O multiplexing and dispatches CPU-heavy tasks to the pool.

### The Trap: Async Does Nothing for CPU-Bound Work

Rung 3 established the distinction between I/O-bound and CPU-bound workloads. That distinction returns here with urgency.

Async I/O is an optimization for waiting. If a request spends 200 ms waiting on a database and 2 ms doing CPU work, async frees up the 200 ms of waiting so the thread can serve other requests. The 2 ms of CPU work still consumes the CPU — there is no way around that, and you would not want to skip it.

But if a request spends 200 ms doing CPU work — computing a large report, running a compression algorithm, parsing a dense document, generating a cryptographic proof — async buys you nothing. The thread is not waiting; it is busy. Other requests cannot use it. On a single-threaded event loop, those 200 ms of CPU work are catastrophic: the event loop is frozen. Every single other request that needs the loop — which is all of them — is stuck waiting for that one computation to finish.

The symptom is unmistakable: everything pauses. Latency spikes uniformly across all concurrent requests, not just the slow one. You will see it in your p99 as sudden cliffs correlated with the arrival rate of the CPU-heavy operation.

This is not a problem with async; it is a problem with using async incorrectly. Async is a tool for I/O-bound waiting. Applying it to CPU-bound work is like using the restaurant analogy and expecting that a faster waiter will somehow speed up the kitchen.

### The Fix: Offloading CPU Work

The right answer is to move CPU-heavy work off the event loop entirely. The mechanism depends on the runtime:

- In Node.js, `worker_threads` or a native addon running in a thread pool.
- In Python's asyncio, `loop.run_in_executor()` dispatches a callable to a thread pool, returning an awaitable so the event loop stays free.
- In Go, goroutines are cheap enough that CPU work runs in its own goroutine naturally scheduled across OS threads.
- In Rust's Tokio, `spawn_blocking` moves a synchronous/CPU-heavy closure to a dedicated blocking thread pool, separate from the async runtime's thread pool.

The pattern is consistent: keep the event loop free for I/O shuffling, and let CPU work run in a pool of threads that can be preempted or scheduled by the OS across multiple cores. That pool is also where parallelism lives — multiple CPU-bound tasks running simultaneously on multiple cores, which is a distinct concept from concurrency.

A useful way to frame the distinction: **concurrency** is about handling many tasks in overlapping time spans, which you can do with one core if the tasks are mostly waiting. **Parallelism** is about doing multiple things literally at the same time on multiple cores. Async I/O is a concurrency tool. For CPU-bound work you need parallelism, which means more cores and a way to use them.

```mermaid
flowchart TD
    A[Request has work to do] --> B{Wall-clock time ≈ CPU time?}
    B -->|Yes — CPU-bound| C[Offload to worker/thread pool]
    C --> D[Runs in parallel across multiple cores]
    B -->|No — wall-clock much greater than CPU time, I/O-bound| E[Run as async/non-blocking on the event loop]
    E --> F[Thread interleaves other requests while this one waits]
```
**Whether to go async or offload to a worker pool hinges on one test: is the thread waiting, or is it computing?**

### Backpressure and Bounded Queues

Imagine the async system is working well for I/O-bound requests, but traffic spikes. Requests arrive faster than the system can complete them. What happens?

The event loop does not block, so it keeps accepting new connections. Each new connection registers its callbacks. The number of in-flight requests grows. If each in-flight request is holding some state — buffered data, allocated objects — memory grows. The event loop has more callbacks to cycle through. Latency rises as each request waits longer for its turn. Eventually, if the overload is sustained, one of two things happens: the process runs out of memory and crashes (OOM), or latency grows so large that clients time out and retry, making the situation worse.

An unbounded queue looks like resilience. It accepts everything. But it is actually deferred collapse — you are borrowing time in exchange for making the eventual failure worse. A system with an unbounded queue under overload will run for a while at terrible latency and then die. A system with a bounded queue will reject work quickly when it is full, giving callers a clear, fast signal that they should back off, try later, or route elsewhere.

**Backpressure** is the upstream signal: "I am full; stop sending." In a streaming pipeline, this is a natural flow-control mechanism — the producer pauses when the consumer's buffer is full. In a request/response system, a 503 or 429 response with a `Retry-After` header is backpressure.

**Load shedding** is the choice to reject work immediately with a clear error rather than queuing it. Under heavy overload, a fast 503 is a kindness. The caller gets a response in milliseconds and can decide what to do. A request queued behind thousands of others will wait for thirty seconds and then time out, consuming resources the whole time and providing no faster information to the caller.

The mature design is a bounded queue — sized to absorb genuine bursts, not to hide unlimited overload — combined with a clear overload policy: shed load fast, signal clearly, recover gracefully.

| | Load shedding | Backpressure / buffering |
|---|---|---|
| Response to overload | Reject immediately (503/429) | Pause the producer or queue the work |
| Caller experience | Fast, clear failure | Long wait, possible timeout with no useful signal |
| Best fit | User-facing request/response systems | Durable message systems backed by persistent storage |
| Risk if misused | Rejects bursts that could have been absorbed | Unbounded growth toward OOM or cascading timeouts |

**For most user-facing systems a fast, honest failure beats a slow queue that times out anyway — buffering is for durable pipelines, not a substitute for capacity planning.**

---

## The Workflow (Copy This)

Follow these steps in order when you suspect async concurrency will improve throughput.

**Step 1 — Confirm the workload is I/O-bound.**
Before writing a line of async code, apply the Rung 3 test: compare wall-clock time to CPU time. If they are nearly equal, the work is CPU-bound and async will not help; see the offloading note below. If wall-clock time is many times CPU time, the thread is mostly waiting — that is your signal to proceed.

**Step 2 — Use async/non-blocking for the I/O.**
Replace blocking driver calls with non-blocking equivalents. In practice this means: use an async database driver (not a synchronous one wrapped in a thread), use async HTTP clients, use async file I/O if volumes are large. Verify that your profiling tool shows the thread is no longer blocked.

**Step 3 — Audit for blocking calls sneaking in.**
One synchronous blocking call — a legacy driver, a `sleep`, an accidental file read on the hot path — undoes the concurrency benefit for every request. Grep your dependencies for known synchronous operations. Many async frameworks offer tools (such as `asyncio.get_event_loop().run_in_executor` diagnostics in Python, or async-stack traces in Node.js) to detect blocking.

**Step 4 — Keep CPU work off the event loop.**
Any computation that takes more than a fraction of a millisecond should run in a worker thread or process. Profile to find these. Wrap them in `run_in_executor` / `spawn_blocking` / equivalent. Confirm with a before/after latency test that the event loop is no longer stalling.

**Step 5 — Bound your queues.**
Find every place in your system where work can accumulate — task queues, connection pools, in-memory request buffers — and set a maximum size. Choose a maximum that corresponds to realistic burst absorption, not "infinity." Implement a clear overload response: either backpressure (pause the producer) or load shedding (return a fast error).

**Step 6 — Decide shed-vs-buffer under overload.**
For most user-facing systems, shedding is preferable: a fast, honest error lets the caller retry or inform the user. Buffering is appropriate for durable message systems where losing work is unacceptable and the queue is backed by persistent storage — but that is a durability choice, not a performance choice.

**Step 7 — Load test concurrency.**
Ramp up concurrent connections and measure throughput and latency percentiles. You are looking for: throughput that scales with concurrency until the real bottleneck (database, downstream service, CPU) saturates; latency that stays stable under moderate concurrency rather than climbing linearly. If latency climbs with concurrency, something is still blocking or queuing unboundedly.

---

## Produce the Artifact

Your lesson handle is: a written demonstration that one async worker serves many concurrent I/O-bound requests at higher throughput than a blocking equivalent, a note on what happens when a CPU-bound task runs on that event loop and how to offload it, and one sentence on bounded-queue backpressure.

Produce this as a comment block you could paste into a code review, a design doc, or a postmortem. The exact numbers are illustrative; measure yours.

```
CONCURRENCY MODEL COMPARISON — I/O-BOUND WORKLOAD
===================================================

Scenario:
  - Each request makes one database call with ~10 ms latency
  - Test: 200 concurrent requests, single machine

Blocking thread-per-request:
  - 200 threads created, each parked waiting on the DB
  - ~200 threads × ~1 MB stack ≈ ~200 MB memory just for thread stacks
  - Throughput limited by thread scheduling overhead at high concurrency
  - Simple to write, correct, but memory-heavy under concurrency

Async event loop (non-blocking driver):
  - 1 (or few) threads run the loop
  - All 200 requests in flight simultaneously; each is suspended at an await
  - Loop handles I/O completions as they arrive; no thread is ever parked
  - Memory for in-flight state is proportional to active requests, not threads
  - At 200 concurrent requests with 10 ms I/O, throughput approaches 200 / 0.01 = 20,000 req/s
    (ceiling is DB throughput; event loop is no longer the bottleneck)

CPU-BOUND WORK ON AN ASYNC EVENT LOOP — THE TRAP
=================================================
If any request runs a 200 ms synchronous computation on the loop:
  - The loop is frozen for 200 ms
  - ALL other in-flight requests pause: their latency spikes by ≥ 200 ms
  - This shows up as a uniform p99 cliff correlated with the CPU task's arrival rate

Fix: offload with run_in_executor() / spawn_blocking() / worker_threads
  - CPU work runs in a bounded thread pool (e.g., size = number of CPU cores)
  - Event loop stays free; I/O-bound requests are unaffected
  - CPU-bound work gains parallelism across cores, not concurrency on one loop

BACKPRESSURE
============
Bounded task queue (e.g., max 500 pending requests): when full, return 503
immediately rather than buffering an unbounded backlog that grows until OOM.
```

---

## Pitfalls

**Pitfall 1: Putting CPU-bound work on the event loop and freezing it**

The tell: latency spikes are uniform across all concurrent requests, not just the slow request type. The spike duration matches the CPU work's wall-clock time. It happens at the arrival rate of the heavy operation, not at high overall load.

Fix: profile to confirm it is CPU time (not I/O wait), then offload to a worker thread pool. The event loop should only run code that completes in microseconds between `await` points.

---

**Pitfall 2: Using async for CPU-bound work and expecting a speedup**

The tell: you rewrote a CPU-intensive function using async syntax, the code looks right, but throughput did not improve. Maybe it got slightly worse. Frustrating but logical.

Fix: understand that async does not create parallelism; it creates concurrency by overlapping waiting. For CPU work there is nothing to overlap — the processor is doing something the whole time. Use a thread pool or process pool to get actual parallelism (multiple cores). Reserve async for I/O.

---

**Pitfall 3: Unbounded queues hiding overload until OOM**

The tell: the system looks healthy (no timeouts, no errors) under moderate load. Under sustained high load, latency climbs gradually for minutes, then the process dies. Memory graphs show a slow, steady climb before the crash. Post-mortem shows a queue that grew without bound.

Fix: put an explicit maximum on every queue. Monitor queue depth as a metric. Treat a queue at its maximum as a production alert, not a "the buffer is working" success.

---

**Pitfall 4: Blocking calls sneaking into async code**

The tell: despite using an async framework, latency is higher than expected, the event loop shows utilization near 100%, and offloading has not helped. One common version: a team switches from a synchronous ORM to an async web framework but forgets to also switch to an async database driver. The "async" handler is awaiting a synchronous driver call that blocks the thread on every query.

Fix: audit every I/O call in the hot path — database, cache, HTTP client, file reads — and verify each uses a non-blocking driver. Many async frameworks have tooling to detect these: slow event-loop tick warnings, async profilers, or test harnesses that fail if a blocking syscall is detected on the loop thread.

---

**Pitfall 5: Spawning unbounded tasks/threads instead of using a bounded pool**

The tell: under load, `ps` or your runtime's diagnostic tooling shows thread count climbing with request count. Memory climbs. Eventually thread creation itself becomes expensive. This is the async equivalent of the thread-per-request model — except you are creating a goroutine, a task, or a lightweight thread per request with no upper bound.

Fix: use a worker pool with an explicit maximum. Incoming work that exceeds pool capacity should be queued behind a bounded queue (see Pitfall 3) or shed. The point of a pool is the bound — without the bound, it is just thread-per-request with lighter threads.

---

**Pitfall 6: Confusing concurrency with parallelism and under-provisioning CPU work**

The tell: you use an async event loop with a worker pool for CPU offloading, but the worker pool has only one or two threads even though the machine has sixteen cores. CPU-bound tasks queue up behind the pool. The event loop is free, but throughput on CPU work is low because you are not using the available cores.

Fix: size your CPU worker pool to the number of available cores (with some headroom for I/O in the pool if applicable). Concurrency manages I/O overlap on one thread; parallelism uses multiple cores. For CPU work you want parallelism. Measure utilization per core to confirm you are using the hardware you have.

---

## Terms Used

- **Asynchronous / non-blocking I/O** — starting an I/O operation, registering a continuation to run when it completes, and returning immediately to do other work; the thread is never parked waiting.

- **Event loop** — a single (or small number of) thread that dispatches non-blocking I/O and runs continuations as results arrive, serving high concurrency on minimal threads.

- **Thread-per-request** — a model that dedicates one OS thread to each concurrent request for its full lifetime; simple but costs a thread (and its stack memory) per concurrent request.

- **Blocking I/O** — an I/O call that holds the calling thread idle until the operation completes; the opposite of non-blocking, and exactly what async avoids.

- **Worker pool** — a bounded set of worker threads that process queued tasks; the natural home for CPU-heavy work, and a guard against unbounded thread creation.

- **Offloading** — moving CPU-heavy work off the event loop onto a separate worker thread or process so the loop stays free to handle I/O.

- **Backpressure** — a signal from a downstream component to an upstream producer to slow down because the system is full; the healthy alternative to unbounded buffering.

- **Bounded vs unbounded queue** — a bounded queue has a maximum size and applies backpressure or sheds load when full; an unbounded queue silently grows until latency and memory collapse.

- **Load shedding** — deliberately rejecting work quickly with a clear error (such as a 503 response) when overloaded, rather than accepting work that cannot be finished in time.

- **Concurrency** — handling many tasks in overlapping time spans; one thread can be concurrent across many I/O-bound requests by switching between them while each waits.

- **Parallelism** — doing multiple pieces of work literally simultaneously on multiple cores; the lever for CPU-bound work, distinct from concurrency.

- **I/O-bound** — a workload where the processor is mostly idle waiting on a database, network, or disk; the condition under which async concurrency provides its benefit.

- **CPU-bound** — a workload where the processor is pinned doing actual computation; async concurrency does not help and on a single-threaded event loop actively freezes it.

---

## Going Deeper

**Read:**
The documentation for your runtime's async mechanism — asyncio in Python, the Node.js event loop model, Tokio in Rust, virtual threads in modern JVM — is worth reading as primary source rather than tutorials. Pay particular attention to what the runtime considers "blocking" and what it warns against doing on the main loop thread.

**Practice:**
Write a minimal benchmark: one version that makes N concurrent HTTP or database calls using blocking I/O in threads, one version using your runtime's async primitives. Start at ten concurrent requests and ramp to five hundred. Plot throughput and p99 latency at each step. Add a CPU-burn loop (a tight numerical computation for some fixed duration) and observe what it does to the async version's latency distribution. Then offload the CPU burn to a thread pool and observe the recovery.

**Practice (backpressure):**
Add a `asyncio.Queue(maxsize=100)` (or your equivalent) in front of your worker. Drive it at two times capacity. Log the queue depth and the 503 rate. Observe that the system holds its latency for legitimate work even while shedding excess load, rather than degrading uniformly.

**Bridge to Rung 8:**
The async model described in this lesson — many in-flight requests handled concurrently — has a side effect that becomes important in managed runtimes: it creates many short-lived objects quickly. Each in-flight request allocates state: buffers, closures, intermediate values, response objects. At high concurrency and high request rate, the runtime is allocating and discarding enormous numbers of small objects in rapid succession. That allocation churn is not free. It wakes up another performance actor you have not met yet: the garbage collector. The next rung is about how allocation patterns interact with the GC, why high concurrency amplifies GC pressure, and what you can do to keep collection pauses from sabotaging the tail latency you just worked to improve.
