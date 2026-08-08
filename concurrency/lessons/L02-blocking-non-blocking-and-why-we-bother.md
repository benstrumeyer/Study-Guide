# L02 — Blocking, Non-Blocking, and Why We Bother

> **Your CPU is mostly bored**: programs spend the overwhelming majority of their runtime sitting idle, waiting for the world to respond — and concurrency is the art of not wasting that wait.

**Tier:** Beginner  ·  **Lesson handle:** A two-column table of three I/O-bound and three CPU-bound tasks, each annotated with whether it wants latency-hiding concurrency or true parallelism, and why.

---

## Intuition

Picture a cook working the lunch rush alone.

The order comes in: roast a chicken (45 minutes), blanch some vegetables (4 minutes), plate a cold salad (2 minutes). One way to work is to slide the chicken into the oven, then stand in front of the oven door with arms crossed, staring at the dial, doing nothing until the timer goes off. Only then do you boil the water for the vegetables. Only then, after the vegetables are done, do you assemble the salad.

That cook will serve lunch sometime around mid-afternoon, and will have spent most of the morning doing absolutely nothing.

The other way: slide the chicken in, set a mental timer, and immediately turn to the vegetables. While the water heats, prep the salad ingredients. When the water boils, drop the vegetables in, and use that four minutes to finish the salad. By the time the chicken is done, almost everything else is ready.

The second cook is not faster at any individual task. The chicken still takes 45 minutes. The vegetables still take 4 minutes. What changed is the overlap — the cook stopped letting waiting time go to waste. One person, no cloning required, handling multiple things in progress at once.

This is the entire motivation for concurrency in I/O-bound programs. Your program is the cook. The disk, the network, the database, the external API — those are the oven. And most programs, most of the time, are standing in front of that oven doing nothing.

Now imagine the recipe requires mincing a mountain of garlic by hand. That is pure mechanical work — it takes as long as it takes, and no amount of clever interleaving changes the total knife-time. To speed that up, you hire a second cook and split the pile. That is parallelism: real simultaneous work happening on separate hands (cores). The goal there is not hiding a wait; the goal is spreading fixed work across more capacity.

These two situations — hiding a wait versus spreading work — are the two distinct reasons anyone reaches for concurrency. They are solved by different tools. Confusing them is the single most common beginner mistake in concurrent programming.

---

## What's Actually Happening

### Blocking: the caller stops dead

When a piece of code makes a **blocking** call — reading a file, waiting on a network socket, sleeping for a duration — the operating system suspends that thread entirely. The thread goes onto a waiting queue. It is not running. It is not burning CPU. It is occupying a scheduler slot, consuming memory for its stack, and contributing nothing until the result arrives.

For a single-threaded program this is total freeze. For a multi-threaded program, other threads can keep running, but the blocked thread is deadweight for the duration of the wait.

What does "suspending the thread" actually mean? The OS saves the thread's register state and stack pointer, marks it as not runnable, and moves on to something else. When the awaited event fires — the disk returns data, the socket receives bytes, the timer expires — the OS marks the thread runnable again, and it eventually gets scheduled back onto a CPU core. All of this happens underneath your code without you explicitly asking for it. From the thread's perspective, the blocking call just... took a long time to return.

The cost of blocking is not just time. Every idle blocked thread holds its stack allocation in memory (typically somewhere in the range of a megabyte per OS thread, though this varies by platform and configuration), occupies an OS scheduler slot, and contributes to context-switch overhead whenever the scheduler surveys what's runnable. A server that spawns one thread per incoming connection, and each thread spends most of its life blocked on a database query, burns memory and scheduling budget proportional to the number of concurrent connections — not proportional to the actual work being done. That ceiling is lower than it looks.

### Non-blocking: hand off the wait and proceed

A **non-blocking** call registers the wait somewhere — a kernel I/O notification mechanism, a callback queue, a runtime scheduler — and returns immediately to the caller. The caller does not stop. The result will arrive later, through some notification mechanism. The thread stays alive and can do other work in the meantime.

The important thing to internalize: non-blocking does not mean faster completion of any single operation. The network round-trip to a database still takes as long as it takes. Packets do not travel faster because you called a non-blocking API. What non-blocking enables is overlap: you can send ten database queries and process responses as they arrive, rather than sending one, waiting, sending the next, waiting, and so on. The total wall-clock time for all ten queries drops from the sum of their latencies to approximately the maximum of their latencies — a substantial win when the individual operations are slow relative to each other.

### Synchronous vs asynchronous: the API-level expression

**Synchronous** and **asynchronous** are the API-level vocabulary for this split. A synchronous API for reading a file returns the file's contents — the call does not return until the data is in hand. An asynchronous API returns a handle, a promise, a future, a callback registration — something that represents the eventual result rather than the result itself. The caller must then arrange to handle that eventual result.

Synchronous roughly corresponds to blocking. Asynchronous roughly corresponds to non-blocking. These pairs are not identical — you can write a synchronous-looking API on top of non-blocking machinery (which is exactly what `async/await` syntax does in many languages), and you can have a synchronous API that internally farms work to another thread and returns when that thread is done. But in everyday conversation, the pairs travel together, and for beginner purposes treating them as synonyms is close enough.

### The central classification: I/O-bound vs CPU-bound

Before picking any concurrency tool, you need to answer one question: where does this task spend its time?

**I/O-bound** tasks spend the majority of their time waiting for external systems to respond. The CPU is mostly idle. Reading a file from disk. Making an HTTP request to an API. Querying a database. Waiting for user input. Waiting for a message from another process. In an I/O-bound task, the bottleneck is the speed of the external system and the latency of the communication channel, not the speed of your CPU.

**CPU-bound** tasks spend the majority of their time actually computing. The CPU is fully occupied. Compressing an image. Running a physics simulation. Multiplying large matrices. Parsing and transforming a huge data structure. Encrypting a large file. In a CPU-bound task, the bottleneck is raw computational throughput — how many operations per second can the hardware perform.

Most real programs are a mix. A web server is mostly I/O-bound — network reads, database queries, cache lookups — with occasional CPU-bound bursts for template rendering or JSON serialization. A video transcoder is mostly CPU-bound with some I/O at the edges. Where your specific workload falls on this spectrum determines which concurrency goal applies.

### Goal 1: Latency hiding (for I/O-bound work)

When a task is I/O-bound, the problem is that the thread blocks while waiting, doing nothing. The solution is to overlap many waits at once. While request A is waiting for the database to respond, start request B. While B is waiting, start C. Collect responses as they arrive.

The key insight: you do not need multiple CPU cores to achieve this. A single thread running an event loop can manage thousands of simultaneous in-flight I/O operations, because at any given moment none of them are actually using the CPU — they are all waiting on external systems. The single thread wakes up briefly to process each response as it arrives, then returns to checking what else has completed. This is the event loop model, and it is the subject of Rung 3.

For I/O-bound work, the goal is **latency hiding**: collapsing the wall-clock time by overlapping waits, not by adding computation power. The throughput gain comes from better utilization of idle time, not from more cores.

```mermaid
sequenceDiagram
    participant App as Application thread
    participant DB as Database
    App->>DB: send query A, non-blocking
    App->>DB: send query B, non-blocking
    App->>DB: send query C, non-blocking
    DB-->>App: response B arrives first
    DB-->>App: response A arrives
    DB-->>App: response C arrives
    Note over App: total wait is close to the slowest query, not the sum of all three
```

*Three non-blocking queries in flight at once collapse total wait time from a sum to a maximum.*

Adding threads to a pure I/O-bound problem does not fundamentally change the equation. If each thread immediately blocks on I/O, you have not solved the problem — you have just paid the cost of multiple threads. The work is still idle. A single event loop often outperforms a thread-per-request design for I/O-heavy workloads, because it avoids thread memory overhead, context-switch cost, and scheduler complexity.

### Goal 2: Throughput (for CPU-bound work)

When a task is CPU-bound, the problem is different. The CPU is already fully occupied doing useful work — there is no idle time to hide. To make it go faster, you genuinely need more CPU capacity, which means more cores executing in parallel.

The goal here is **throughput**: completing more total computation per unit of time. To achieve this, you need real parallelism — multiple cores actually executing instructions simultaneously. A single-threaded event loop cannot help here. Running CPU-bound work in an async event loop does not speed it up; it just blocks the event loop for everyone else.

The correct tool is threads, processes, or workers that can be scheduled onto separate CPU cores. This is fundamentally different from the I/O case, and the two are not interchangeable.

### "Make it faster" vs "keep it responsive" are different requests

These two goals — latency hiding and throughput — often get collapsed into the single request "make it faster." But they are distinct, and they pull toward different tools.

"Keep the UI responsive while loading data" is a latency-hiding problem. The load takes the same amount of time either way; you just want other things to remain usable during the wait. An async operation on a single thread handles this perfectly.

"Compress this video in half the time" is a throughput problem. You genuinely need to do more computation per second. Async alone cannot help — you need parallelism across cores.

"Handle ten thousand simultaneous web requests without the server choking" is a latency-hiding problem scaled up. The requests are mostly idle waiting for database responses; you want to overlap those waits. An event loop architecture or a small thread pool with async I/O handles this; spawning ten thousand threads would be wasteful.

"Run a machine learning training step faster" is a throughput problem. You need more computation, possibly distributed across GPUs or multiple cores.

Getting this wrong is expensive. Throwing threads at an I/O-bound problem mostly just adds overhead — threads block on I/O whether or not you add more of them. Using async/await on a CPU-bound problem does not help computation speed — it may actually hurt, because you are running CPU-intensive code inside a scheduler designed for short, interleaved tasks, blocking the loop.

### The spectrum: not binary

I/O-bound and CPU-bound are endpoints on a spectrum, not a binary. A lot of real work lives in between.

- A request that does a database query (I/O-bound), then does some arithmetic on the result (CPU-bound), then writes a response (I/O-bound) — the dominant cost determines the classification, and dominant cost often shifts under load.
- A bulk data transformation pipeline that reads files (I/O), parses JSON (CPU), enriches records via an API call (I/O), then writes output (I/O) — mixed throughout.
- A web scraper that fetches hundreds of pages (I/O) and then runs a text classifier on each one (CPU) — the right architecture might use async I/O for the fetch phase and a CPU worker pool for the classification phase.

The classification exercise is not about finding a pure label; it is about finding where time is actually spent, so you reach for the right tool for each part of the work.

---

## The Workflow (copy this)

Use this sequence whenever you are deciding whether and how to apply concurrency to a task.

1. **Name the task clearly.** What exactly does this piece of code do? Write one sentence. If you cannot write one sentence, the unit of analysis is too big — break it down.

2. **Estimate where time is spent.** Without measuring, take your best guess: does this task mostly wait on external systems (disk, network, database, user input), or does it mostly churn through computation? If you are unsure, lean toward measurement (see step 2a).

   2a. *If you have access to profiling tools:* Run the task, look at CPU utilization. If CPU is at or near 100% for the duration, you are CPU-bound. If CPU is low while elapsed time is high, you are I/O-bound.

3. **Classify: I/O-bound or CPU-bound?** Write it down explicitly. If mixed, identify the dominant cost or identify the phases separately.

4. **Name the goal.** Is the goal latency hiding (overlap waits, keep things responsive, handle many concurrent requests with limited threads) or throughput (reduce total wall-clock time by using more cores)?

5. **Match tool to goal.**
   - Latency hiding → async/await, event loop, non-blocking I/O. Single thread is often sufficient.
   - Throughput → threads, processes, or workers that distribute work across CPU cores. Genuine parallelism.
   - Mixed → consider separate strategies for each phase. Async for the I/O phases; CPU worker pool for the compute phases.

6. **Sanity-check your answer.** Ask: "If I add more concurrent units (threads, tasks), will this actually go faster, or will they all just block on the same bottleneck?" If the bottleneck is external (network, database), more concurrent units helps only up to the point of saturating that external resource — after that you are wasting overhead. If the bottleneck is CPU computation, more concurrent units helps only up to the number of available cores.

---

## Produce the Artifact

Fill in this table for any system you are analyzing. The example rows are illustrative — replace them with your actual tasks.

```
## Workload Classification Table

| Task                                   | Dominant cost    | Goal                | Why                                                                                          |
|----------------------------------------|------------------|---------------------|----------------------------------------------------------------------------------------------|
| Fetch 500 URLs from external APIs      | I/O-bound        | Latency hiding      | Each request blocks on network round-trip; CPU is idle; overlapping the waits collapses total time without needing extra cores |
| Read 10,000 records from a database    | I/O-bound        | Latency hiding      | Waiting on network and database disk I/O; a single event loop can pipeline many queries in flight simultaneously              |
| Stream a log file from disk line by line | I/O-bound      | Latency hiding      | Disk reads are slow relative to CPU; async reads let CPU process available data while waiting for more                        |
| Compress a 4 GB video file             | CPU-bound        | Throughput          | Compression is pure arithmetic on in-memory data; needs more compute cycles, not less waiting; parallelism across cores helps |
| Train a neural network on a large dataset | CPU-bound     | Throughput          | Matrix multiplications fully saturate CPU/GPU; real parallelism across devices reduces total time                             |
| Sort and deduplicate 100M rows in memory | CPU-bound      | Throughput          | Sorting and comparison are computation-intensive; distributing across CPU cores with parallel sort reduces wall-clock time     |
```

When you fill this in for your own system, the "Why" column is the most important. If you cannot explain why in plain English, revisit the classification — vague classification leads to wrong tool choices.

---

## Pitfalls

**Pitfall 1: "Non-blocking means faster" — confusing mechanism with outcome**

The tell: a developer switches from synchronous file reads to async file reads and expects the individual read to complete more quickly.

Fix: Non-blocking means the *caller* does not stop. The underlying operation — the disk seek, the network round-trip — takes exactly as long as it always did. The gain from non-blocking is overlap across many operations, not speedup of any individual one. If you only have one operation in flight at a time, non-blocking provides no throughput benefit and adds a small overhead for the async machinery. Non-blocking pays off at scale, when many operations are in flight simultaneously.

---

**Pitfall 2: "Add more threads to an I/O-bound problem"**

The tell: a server is slow to handle concurrent database queries, so the developer increases the thread pool size. Performance improves a little, then plateaus or degrades. Each new thread that is added ends up blocking on the same database socket, contributing nothing to throughput while consuming stack memory and increasing context-switch pressure.

Fix: Identify whether the bottleneck is the thread model or the database itself. If threads are blocking on I/O, switching to async I/O (event-loop style, non-blocking sockets) lets one thread handle many in-flight queries without proportional memory cost. If the database is genuinely saturated, no amount of thread-count tuning on the client side helps — the fix is on the database side (indexes, connection pooling, caching, read replicas).

---

**Pitfall 3: "Async/await fixes CPU-bound work"**

The tell: image processing or data transformation code is rewritten to use `async/await` syntax, with the expectation that it will run faster.

Fix: `async/await` is a latency-hiding mechanism. It works by suspending a task at `await` points and letting other tasks run. A CPU-bound task has no natural `await` points — it runs continuously without yielding. Putting it inside an async function does not distribute it across cores; it just means the event loop cannot do anything else while it runs. CPU-bound work needs real parallelism: worker threads, separate processes, or a dedicated CPU thread pool. The `async/await` wrapper does nothing for computation speed.

---

**Pitfall 4: "Blocking is always bad"**

The tell: a developer reflexively converts all synchronous code to async, including code running in a dedicated worker thread or a CPU worker process, where blocking is harmless.

Fix: Blocking is only a problem when it wastes a resource that other work needs. A blocking call inside a worker thread that has nothing else to do is fine — the thread was going to wait anyway. A blocking call on the main event loop thread is catastrophic because it freezes all other work. The rule is: do not block in a context that is shared with concurrent work. In a dedicated worker, block freely.

---

**Pitfall 5: "Idle means broken"**

The tell: a developer sees a thread at 5% CPU utilization or a task marked as "waiting" and concludes something is wrong with the concurrency model — maybe the parallelism is not working.

Fix: For I/O-bound work, low CPU utilization is the expected and correct outcome. The task is waiting on the network or disk. CPU is idle because there is nothing to compute — the CPU's job is to issue the I/O request and then wait for the response. The interesting metric for I/O-bound systems is not CPU utilization but throughput (requests per second, queries per second) and latency (time-to-response). A system with 5% CPU utilization handling ten thousand concurrent requests per second is working exactly as designed.

---

**Pitfall 6: "One model fits all workloads in the same program"**

The tell: a web server uses async/await throughout, including for CPU-intensive work like image resizing. Or conversely, a batch processing pipeline uses threads everywhere, including for long-running network requests that would be better served by async I/O.

Fix: Real systems often have mixed workloads. The right answer is: use async non-blocking I/O for the I/O-bound portions, and offload CPU-bound portions to a separate worker pool that runs on real threads or processes. Many frameworks provide exactly this escape hatch — a way to hand CPU-bound work off to a thread pool so it does not block the event loop. Know where each part of your code falls on the I/O/CPU spectrum, and compose accordingly.

---

## Terms Used

**Blocking**: A call that suspends the calling thread until the operation completes. The thread does no other work during the wait.

**Non-blocking**: A call that registers the operation and returns immediately. The caller continues running; the result arrives later through a callback, promise, or notification.

**Synchronous**: An API style where the call does not return until the result is available. Roughly corresponds to blocking.

**Asynchronous**: An API style where the call returns a handle or registers a callback representing the eventual result rather than the result itself. Roughly corresponds to non-blocking.

**I/O-bound**: A task where the dominant cost is waiting for external systems — disk, network, database, user input. CPU utilization is low relative to elapsed time.

**CPU-bound**: A task where the dominant cost is computation. CPU is fully occupied; elapsed time is determined by how fast the processor can execute instructions.

**Latency**: The time elapsed from initiating an operation to receiving the result. A database query's latency is the time from sending the query to receiving the first row back.

**Throughput**: The number of operations (requests, tasks, records) completed per unit of time. Latency and throughput are related but distinct: a system can have low latency per operation but low throughput if it cannot handle many operations concurrently, or high throughput with higher per-operation latency.

**Latency hiding**: The technique of overlapping multiple in-flight I/O operations so that total wall-clock time is approximately the maximum of the individual latencies rather than their sum. Concurrency for I/O-bound work aims at latency hiding.

**Wait**: The interval during which a thread or task is blocked on an external event. Waits are the resource that latency-hiding concurrency aims to overlap.

**Thread**: A unit of execution within a process. Threads within the same process share memory. The OS schedules threads onto CPU cores. Each thread has its own stack and register state.

**Context switch**: The OS operation of saving a running thread's state and loading another thread's state so a different thread can run. Context switches have a measurable cost in time and cache pressure.

---

## Going Deeper

**Read:** You now understand why concurrency for I/O-bound work does not require multiple threads. Rung 3 — "The Event Loop and Cooperative Concurrency" — makes this concrete: it explains exactly how a single thread can manage thousands of simultaneous in-flight I/O operations using a run-to-completion event loop, and how `async/await` syntax is the developer-facing surface of that mechanism.

**Practice:** Take a program you own or can observe. List its five most time-consuming operations (use a profiler, or reason through it). Classify each as I/O-bound or CPU-bound. Write the classification table from the artifact section. Notice which ones you assumed were CPU-bound that are actually I/O-bound, or vice versa.

**Concept to sit with:** The distinction between synchronous and asynchronous is a property of the API surface, not of the underlying hardware or OS operation. The same disk read can be expressed as a blocking synchronous call or as an async non-blocking call — the electrons move at the same speed either way. What changes is how your code waits for the result, and what the calling thread is allowed to do in the meantime. `async/await` in most languages is a syntax transformation that makes non-blocking code look almost like blocking code, so you get the overlap benefits without callback spaghetti. This is the precise subject of Rung 3.

**Bridge to Rung 3:** Rung 3 answers the question left hanging here: "OK, one thread can hide many waits — but how, mechanically?" The answer is the event loop. The event loop is a single-thread architecture that polls an OS notification mechanism (epoll, kqueue, io_completion_ports, depending on platform) to find out which in-flight operations have completed, then runs the corresponding callbacks one at a time to completion before checking again. Understanding run-to-completion semantics and the absence of preemption explains both the power of the event loop (no synchronization needed between tasks on the same loop) and its constraints (CPU-bound work blocks everything, because there is no preemption to interrupt it).
