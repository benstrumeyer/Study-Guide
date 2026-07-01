# The Scheduler — How One CPU Runs Many Things

> **The illusion of simultaneity**: A single CPU core does exactly one thing at a time — the scheduler creates the appearance of parallel progress by switching between tasks faster than you can perceive.

**Tier:** Beginner  ·  **Lesson handle:** A 3-row classification table — three real workloads labeled CPU-bound or I/O-bound, each with a thread-count prediction and observed CPU utilization to confirm it.

---

## Intuition

Picture a single chef in a kitchen. One chef, one pair of hands. They have ten dishes on the go: a risotto that needs stirring, a steak on the grill, a sauce reducing on the back burner, pasta boiling, vegetables roasting. To a diner watching through the pass, it looks like all ten dishes are being cooked simultaneously. The kitchen is *alive*.

But if you followed that chef with a camera, you would see the truth: they put down the risotto spoon, walk to the grill, flip the steak, walk back, pick up the spoon, stir twice, then move to the sauce. They are never doing two things at once. They are switching between tasks quickly enough that from a distance the switching disappears and what you see instead is *apparent* simultaneity.

That chef is your CPU core. The dishes are your processes and threads. The scheduler is the part of the chef's brain — or rather the operating system kernel — that decides which dish gets attention right now, for how long, and what the next one will be.

Every time the chef switches dishes, there is overhead: they must glance at the dish, remember where they left off (was the risotto stirred ten seconds ago or forty?), pick up the right tool, and orient themselves before the next useful motion. If the chef switches dishes every two seconds instead of every twenty, they spend a much higher fraction of their time on the switching itself rather than on actual cooking. The food still gets made, but less efficiently.

This "remembering where I was" moment is the context switch. It is not free. It takes real time, real CPU cycles, and it evicts useful data from the processor's caches. The operating system is always balancing two competing pressures: switch often enough to give every task a fair share of attention, but not so often that the switching itself dominates.

There is one more thing to notice about this kitchen. Some dishes *go quiet* on their own. The pasta doesn't need attention for eight minutes once the water boils. The chef sets a timer and walks away. That dish is not competing for the chef's hands right now — it is *blocked*, waiting for time to pass. An intelligent chef exploits this: while the pasta waits, they make real progress on the risotto. This is the CPU-bound versus I/O-bound distinction, and it is the single most useful idea in this lesson for your daily work as a developer.

---

## What's actually happening

### The ready queue and the running state

At any instant, every thread in the system is in one of three fundamental states:

**Running** means the thread is actually on a CPU core right now — its instructions are being fetched, decoded, and executed. On a machine with eight cores, at most eight threads can be in the running state simultaneously. This is the only state where a thread makes forward progress.

**Ready** (sometimes called runnable) means the thread has everything it needs to run — it is not waiting for any event — but no core is available for it right now. It is standing in the ready queue, waiting its turn. The scheduler picks from this queue when a core becomes free.

**Blocked** (also called sleeping or waiting) means the thread cannot run even if a core is available. It is waiting for something external to happen: a disk read to finish, a network packet to arrive, a lock to be released, a timer to fire, or a child process to exit. While blocked, the thread consumes zero CPU time. It still occupies memory — its stack, its state, its file descriptors are all sitting in RAM — but the scheduler does not put it on the ready queue until the thing it is waiting for actually happens.

The transitions between these states are what drive the system's behavior:

- A blocked thread transitions to *ready* when its waited-for event occurs (the disk read completes, the socket becomes readable, the lock is released, the timer fires).
- A ready thread transitions to *running* when the scheduler selects it and a core is assigned.
- A running thread transitions to *ready* when its time slice expires (preemption) or when it voluntarily yields.
- A running thread transitions to *blocked* when it issues a syscall that cannot complete immediately — calling `read()` on a socket with no data yet, waiting to acquire a mutex held by another thread, calling `sleep()`.

This three-state machine is the heartbeat of every operating system. Every crash, hang, and performance anomaly you ever debug will trace back to a thread being in the wrong state for too long.

### Time slices, timer interrupts, and preemption

The modern operating system is *preemptive*: it does not politely ask threads to share the CPU; it forcibly evicts them after a time slice (also called a quantum) has expired. The mechanism is a hardware timer interrupt. The kernel programs the CPU's hardware timer to fire at regular intervals — the exact interval varies by OS and configuration, but it is typically on the order of milliseconds. When that timer fires, the CPU transfers control to the kernel's interrupt handler. The kernel inspects which thread was running, decides whether to let it continue or switch to something else, and acts accordingly.

This is what preemption means: the running thread does not know the interrupt is coming. It can be in the middle of a loop, in the middle of a function call, anywhere — and the kernel will stop it. The thread is not consulted. It is suspended mid-flight.

This is contrasted with *cooperative scheduling*, an older model where a thread runs until it voluntarily gives up the CPU by calling an explicit yield function or by making a blocking syscall. In a cooperative system, a misbehaving thread that never yields can starve every other thread indefinitely. This was a real problem in early systems and is still a concern in some specialized environments (certain embedded systems, and as you will see later, JavaScript's event loop — which is cooperative within a single thread). Modern desktop and server operating systems are preemptive, which is why a runaway CPU-heavy process on your laptop still lets you move your mouse and open a terminal.

### The context switch in detail

When the scheduler preempts a running thread and switches to another, it must perform a context switch. The word "context" here means everything the CPU needs to continue executing that thread from exactly where it left off: the values in all the CPU registers (including the program counter, which tracks which instruction to execute next), the stack pointer, any floating-point or vector register state, and metadata the kernel maintains about the thread. The kernel saves this snapshot into the thread's kernel-side data structure (roughly, a struct that lives in kernel memory). It then loads the saved context of the incoming thread — its registers, its stack pointer, its program counter — and resumes execution. From the thread's perspective, no time passed. It was running, and then it is running again, with no awareness of the gap.

The raw switching itself is fast — on the order of microseconds on modern hardware. But context switches carry indirect costs that are often larger than the direct cost:

- **Cache displacement**: The CPU's L1 and L2 caches contain data and instructions for the outgoing thread. The incoming thread will likely need different data, causing cache misses that force trips to RAM. RAM is dramatically slower than cache.
- **TLB flushing**: The CPU's Translation Lookaside Buffer — a cache of virtual-to-physical address translations — may be partially or fully invalidated on a switch between processes (less so for threads within the same process, which share an address space).
- **Branch predictor disruption**: Modern CPUs use sophisticated branch predictors trained on recent execution patterns. A switch partially resets this state.

None of this means context switches are catastrophic. They happen millions of times per second on a busy system without drama. But they are not free, and understanding the cost is why the CPU-bound versus I/O-bound distinction matters so much.

### Why a sleeping thread uses no CPU but still holds memory

This is a point that trips up newcomers. When a thread calls `sleep(5)` or issues a `read()` on a socket with no data available, it transitions to the blocked state. The scheduler removes it from the ready queue entirely. The kernel notes that this thread is waiting for a specific event and will not schedule it again until that event fires.

Zero CPU is consumed. The scheduler does not even consider the thread when choosing who to run next.

But the thread's memory does not disappear. Its stack is still allocated. Its heap allocations are still there. Its open file descriptors still exist. All of that persists in RAM, quietly waiting. This is why you can have thousands of threads blocked on network I/O and your process memory usage climbs while CPU stays low — the CPU cost is negligible, but each thread's stack is still occupying RAM. (This is actually one of the core arguments for event-loop architectures over thread-per-connection, but that is rung 9's story.)

### Cooperative versus preemptive scheduling

As mentioned above, preemptive scheduling is the norm for general-purpose systems. But cooperative scheduling appears in specific contexts that you will encounter as a developer:

In **cooperative green-thread runtimes** (some older coroutine systems, some embedded runtimes), threads yield control explicitly at defined points. This gives predictable switch points but requires discipline: any function that runs a long CPU-intensive loop without yielding will block everything else.

In **JavaScript's event loop** and similar single-threaded event-driven systems, the model is cooperative in a specific sense: your callback runs to completion before the next one starts. The event loop never preempts a running callback mid-execution. This is why "don't block the event loop" is such a mantra in Node.js — a CPU-heavy operation in a callback starves all other callbacks until it finishes.

The takeaway for this rung: when you write server code, you are almost certainly in a preemptive environment. When you write callbacks in an event-driven system, you are in a cooperative one. The rules about long-running work differ between them.

### Priorities and niceness

Not all threads are equal. Operating systems assign priorities to threads; higher-priority threads are preferred when the scheduler chooses who to run next. On Linux, the `nice` value adjusts a process's scheduling priority: a "nice" process voluntarily steps back to let others have more CPU time. You can launch a CPU-intensive background job with `nice -n 19 ./myjob` to give it the lowest priority so it does not compete with interactive processes.

The exact algorithms — how priorities interact with time slices, what happens when high- and low-priority threads compete — vary across schedulers and are quite sophisticated. What matters for your practical work is the qualitative behavior: you can hint to the OS that one process is less urgent than another, and the scheduler will act on that hint. This is useful for background batch work that should not interfere with latency-sensitive foreground processes.

---

## The CPU-bound vs I/O-bound distinction

This is the single most practically valuable concept in this lesson. It directly answers the question developers ask constantly: "should I add more threads to make this faster?"

**CPU-bound** work is work that spends the vast majority of its time executing instructions on the CPU — doing computation. Image compression, video encoding, cryptographic operations, matrix multiplication, JSON parsing at scale, sorting large data sets. The thread is almost always in the running state. It transitions to blocked only rarely (perhaps to read input at the start and write output at the end). If you watch a CPU-bound thread, you see the CPU pegged near 100% on one core.

**I/O-bound** work is work that spends the vast majority of its time waiting for external events — disk reads, network responses, database queries, user input. The thread is almost always in the blocked state. It wakes up, does a small amount of computation to prepare or process, issues another I/O request, and blocks again. If you watch an I/O-bound thread, you see very low CPU utilization and the thread spending most of its wall-clock time sleeping.

Most real programs are not purely one or the other, but they lean clearly in one direction. A web server handling many concurrent requests is almost always I/O-bound: it reads an HTTP request (I/O), queries a database (I/O), and writes a response (I/O), with a tiny sliver of computation in between. A scientific simulation is often CPU-bound: once the input is loaded, it runs computation for hours.

### The threading rule

**For CPU-bound work:** the maximum useful parallelism is bounded by the number of physical CPU cores. If you have four cores and you spawn eight CPU-bound threads, four of them will be waiting in the ready queue at any given moment. Worse, they will all be competing, causing more context switches, more cache evictions, and more scheduler overhead. You will often get *slower* throughput with eight threads than with four. The right number of threads for CPU-bound work is roughly equal to the number of cores available.

**For I/O-bound work:** threads spend most of their time blocked, not running. A blocked thread consumes zero CPU. So you can have many more I/O-bound threads than cores without significant overhead — when one thread is blocked waiting for a database response, other threads can be running. The practical limit is not cores but memory (each thread needs a stack) and the overhead of the OS managing thousands of blocked entries. In practice, many concurrent I/O-bound threads — tens, hundreds, sometimes more — can all make progress concurrently without fighting over CPU time.

### Context-switch thrashing

When you run more CPU-bound threads than you have cores, something ugly happens. Each thread wants to run continuously but can only hold a core for one time slice before being preempted. With, say, 32 CPU-bound threads on a 4-core machine, each thread gets a time slice roughly 1/8th of the time it would if there were only 4 threads. The other 7/8ths of its time is spent in the ready queue. The scheduler is constantly context-switching, burning CPU cycles on overhead, churning caches, and achieving less actual work per second than it would with the right number of threads.

This is thrashing. You added threads to go faster and you went slower. The load average looks high, the CPU looks busy, but actual useful throughput is down. It is one of the most common self-inflicted performance wounds in server development.

---

## The workflow (copy this)

Use this workflow whenever you need to characterize a workload and make an informed threading decision.

1. **Pick three workloads** you want to understand. Make them concrete: "compress a 500 MB file with gzip," "fetch 100 URLs sequentially with curl/requests/fetch," "sort a list of 50 million integers." Vary them so you have candidates from both ends of the spectrum and possibly a mixed case.

2. **Form a hypothesis** for each. Ask: does this workload spend most of its time on computation (CPU instructions) or waiting for external responses (disk, network, database)? Write down your guess: CPU-bound, I/O-bound, or mixed. Also predict: would adding threads beyond the core count help, hurt, or make no difference?

3. **Run a baseline** with a small, fixed thread count (try 1 thread, then number-of-cores threads). Time the run. Note wall-clock time and CPU time.

4. **Observe CPU utilization** while the workload is running. On Linux or macOS, `top` or `htop` shows per-core CPU percentages and a breakdown of time spent in user mode, system mode, and I/O wait. On Windows, Task Manager or `typeperf` covers similar ground. For a CPU-bound workload, you expect to see one or more cores pegged near 100%. For an I/O-bound workload, you expect low CPU percentages and potentially visible I/O wait time.

5. **Scale the thread count** for the I/O-bound workloads. Try 10x cores, 50x cores. Observe whether throughput improves. It should, up to some other bottleneck (the server's response rate, the disk's bandwidth).

6. **Scale the thread count** for the CPU-bound workloads. Try 2x cores, 4x cores. Observe whether throughput improves or degrades. It should plateau or worsen past the core count.

7. **Record your observations** in the artifact table below. Compare your prediction to your observation. Where they differ, spend five minutes thinking about why — the discrepancy is where the learning is.

---

## Produce the artifact

Fill in this table for your three workloads. You do not need to produce exact numbers — qualitative observations ("CPU stayed near 100% on one core," "CPU stayed under 20% on all cores, response times dropped with more threads") are fine and often more useful than a single benchmark number.

```
| Workload | Bound type | Thread prediction | Observed CPU % | Prediction correct? | Notes |
|----------|------------|-------------------|----------------|---------------------|-------|
| e.g. gzip compress 500 MB file | CPU-bound | Adding threads past core count won't help, likely hurts | One core ~100%, others idle; adding threads past 4 gave no speedup | Yes | Throughput flat above 4 threads on 4-core machine |
| e.g. fetch 100 URLs, 1 per thread | I/O-bound | Many threads should help; threads mostly blocked waiting on network | CPU <10% on all cores; throughput improved with 10, 20, 50 threads | Yes | Bottleneck shifted to remote server rate limit |
| e.g. JSON parse 200k records | Mixed / CPU-bound | Roughly core count threads optimal | CPU near 100% across all cores with 4 threads; marginal gain going to 8 | Mostly | Small GC pauses visible, hinting at memory pressure |
```

Adapt the workloads to what you actually work on. If you write web services, use your own service's hot path. If you write data pipelines, use a representative data file. The more concrete the workload, the more useful the observation.

---

## Pitfalls

**Pitfall 1: Adding threads to a CPU-bound task and getting slower**

The tell: you spin up 32 worker threads to parallelize a CPU-intensive computation on a 4-core machine, and wall-clock time *increases* compared to 4 threads. Profiling shows high CPU usage but low useful throughput; context-switch counters (visible in `vmstat` or `/proc/[pid]/status` on Linux) are elevated.

Fix: match thread count to core count for CPU-bound work. For pure number-crunching, start at `nproc` (number of physical cores), not some arbitrary large number. In many languages, a thread pool sized to the CPU count is the default precisely for this reason.

---

**Pitfall 2: Assuming high load average means high CPU utilization**

The tell: `top` shows a load average of 20 on an 8-core machine, but CPU columns show a modest percentage in "user" and "sys," with a large percentage in "wa" (I/O wait). The machine feels sluggish and you assume it needs more cores or a faster CPU. It does not.

Fix: understand that load average counts all threads in the running or *uninterruptible sleep* state — including threads blocked waiting for disk I/O. High load average can mean CPU saturation, or it can mean I/O saturation, or both. Look at the breakdown: `wa` (I/O wait), `us` (user-space CPU), `sy` (kernel CPU), `id` (idle). A high `wa` with low `us`/`sy` is an I/O bottleneck, not a CPU bottleneck. The fix is faster storage or fewer concurrent I/O operations, not more cores.

---

**Pitfall 3: Believing context switches are free**

The tell: a benchmark shows a program running significantly slower than the theoretical maximum, despite all cores being busy. Adding instrumentation shows the program is creating and destroying threads at high frequency — one per request, say, in a naive web server — and the thread-creation overhead alone is measurable. Even without creation/destruction, the cache-eviction cost of frequent switches across processes adds up.

Fix: use thread pools rather than spawning threads per-task. Reuse threads across many units of work. For extremely fine-grained parallelism, consider whether the task granularity is large enough to justify thread overhead at all. Batching small tasks together reduces switch frequency.

---

**Pitfall 4: Treating idle CPU as wasted when tasks are legitimately blocked**

The tell: you see 80% CPU idle and conclude the system is underutilized, so you add more threads or more work. In fact, those threads are blocked on a rate-limited external API or on a slow database that is itself the bottleneck. Adding more threads just piles up more blocked threads, increases memory usage, and potentially overwhelms the external system.

Fix: diagnose *why* CPU is idle before concluding the system can take more load. If threads are blocked on I/O, the bottleneck is the I/O subsystem, not the CPU. Adding more threads does not help and may hurt. Trace where threads are spending their time — tools like `strace`, language-level profilers, and APM dashboards will show you whether time is in CPU instructions or in blocking syscalls.

---

**Pitfall 5: Ignoring that one core still serializes CPU work**

The tell: you have a "parallel" system with a thread pool, but one critical section of the code — perhaps a global lock around a shared counter, or a single-threaded event loop processing all results — serializes all threads through one point. Profiling shows the lock is heavily contended; most threads spend their time blocked waiting to acquire it. CPU utilization looks low even though the machine should be saturated.

Fix: recognize that logical parallelism and physical parallelism diverge whenever there is a serial bottleneck. Amdahl's Law (you do not need the formula, just the intuition): if 10% of your work is serial, no amount of parallelism on the other 90% gets you more than a 10x speedup — ever. Reduce the size of critical sections, use lock-free data structures where appropriate, or redesign to reduce sharing.

---

**Pitfall 6: Confusing wall-clock time with CPU time**

The tell: a function takes 500 ms of wall-clock time in production but only 20 ms of CPU time when profiled. The developer optimizes the computation, shaves it to 15 ms, and sees no improvement in production latency.

Fix: the 480 ms of difference is time the thread spent blocked — waiting for I/O, waiting on a lock, waiting in the ready queue. Optimizing CPU work does not touch that time. The fix lives in the I/O path: reduce the number of blocking calls, parallelize them, use caching, or choose faster storage. Always profile both wall-clock and CPU time to know which kind of work dominates.

---

## Terms used

- **Scheduler**: The kernel subsystem responsible for deciding which thread runs on which CPU core at any given moment. It manages the ready queue and enforces time slices.

- **Time slice (quantum)**: The maximum duration a thread is allowed to run on a core before the scheduler preempts it and considers running something else. Measured in milliseconds on most systems.

- **Context switch**: The act of saving the CPU state (registers, program counter, stack pointer) of the currently running thread and restoring the saved state of a different thread so it can continue. Has direct cost (the save/restore) and indirect cost (cache and TLB disruption).

- **Preemption**: Forcibly stopping a running thread before it voluntarily yields, triggered by a hardware timer interrupt. Ensures no single thread can monopolize the CPU indefinitely.

- **Cooperative scheduling**: A model where threads run until they explicitly yield or block. The opposite of preemption. Used in some specialized runtimes and event loops.

- **Ready queue**: The data structure (often a priority queue) holding all threads that are in the ready state — able to run, waiting only for an available CPU core.

- **Running state**: The state a thread is in when it is actively executing on a CPU core.

- **Blocked / sleeping state**: The state a thread is in when it is waiting for an external event and cannot run even if a core is available. Consumes zero CPU. Also called the waiting state.

- **Uninterruptible sleep**: A specific kind of blocked state where the thread cannot be interrupted even by signals — typically seen during certain kernel-level I/O operations. Contributes to load average.

- **CPU-bound**: Describes a thread or workload that spends the majority of its time executing CPU instructions. Adding more threads than cores does not help and often hurts.

- **I/O-bound**: Describes a thread or workload that spends the majority of its time blocked waiting for I/O operations. Can benefit from many more threads than cores since blocked threads consume no CPU.

- **Load average**: A moving average of the number of threads in the running or uninterruptible-sleep state. A load average equal to the number of cores means the system is fully utilized; higher than that means threads are waiting in the ready queue. Does not distinguish CPU saturation from I/O saturation.

- **Niceness / priority**: A hint to the scheduler about a thread's relative importance. On Linux, nice values range from -20 (highest priority) to +19 (lowest). Higher-priority threads are preferred when the scheduler chooses the next thread to run.

- **Concurrency**: Multiple tasks making progress over overlapping time periods. Does not require multiple cores — one core can run threads concurrently by time-slicing.

- **Parallelism**: Multiple tasks running literally simultaneously on multiple cores. Requires multiple CPU cores. A subset of concurrency.

- **top / htop**: Command-line tools that display real-time process and system resource usage, including per-core CPU percentages, memory, and load average. `htop` is the more user-friendly variant with a full-screen layout.

- **Observability**: The ability to understand the internal state of a system from its external outputs. In this context, the practice of watching CPU%, I/O wait, context-switch counts, and thread states to understand what the scheduler is doing.

---

## Going deeper

**Read:**
- The `proc(5)` man page on Linux documents `/proc/[pid]/status`, which exposes per-thread state, voluntary and involuntary context switch counts, and much more. Reading it for a running process while your workload runs is illuminating.
- The `sched(7)` man page gives a readable overview of Linux scheduling policies and nice values without requiring kernel-source archaeology.
- For a qualitative understanding of the Linux Completely Fair Scheduler (CFS), search for introductory posts rather than the source code — the concepts (virtual runtime, red-black tree of runnable tasks) are accessible once you have the vocabulary from this lesson.

**Practice:**
- Run `vmstat 1` on Linux while a CPU-bound process executes, then while a network-heavy process executes. Watch the `cs` (context switches per second), `us` (user CPU), `sy` (system CPU), and `wa` (I/O wait) columns. The difference in profiles is the CPU-bound vs I/O-bound distinction made visible in numbers.
- On macOS, `vm_stat` and `top -stats pid,cpu,time,state` show similar information. On Windows, Task Manager's Performance tab and Resource Monitor's CPU tab show scheduler-relevant data.
- Write a small program in your language of choice that spawns N worker threads doing pure floating-point arithmetic. Benchmark wall-clock time as N goes from 1 to 2x your core count. Plot the results. The curve flattening or reversing past the core count is the CPU-bound ceiling made concrete.

**Bridge to Rung 3:**
You now understand that the scheduler switches between processes and threads rapidly. But here is something that should feel slightly magical: every one of those processes — the web server, the database client, your shell — appears to have access to the machine's *entire* address space. A process can allocate memory at address 0x7fff000 whether it is the only process or one of two hundred. How can hundreds of processes each "own" the same address ranges without colliding?

The answer is virtual memory. Every process lives inside a private fiction of address space that the CPU and operating system maintain on its behalf. The machine maintains a per-process mapping from these fictional addresses to real physical RAM locations, translated on every single memory access by a piece of hardware called the MMU. This is what Rung 3 unpacks — and it is the mechanism that makes the scheduler's multi-process juggling act safe: two processes can each think they own address 0x400000 without ever touching each other's data.
