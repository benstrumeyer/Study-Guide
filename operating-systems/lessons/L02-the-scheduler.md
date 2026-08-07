# The Scheduler — How One CPU Runs Many Things

> **The illusion of simultaneity**: A single CPU core does exactly one thing at a time — the scheduler creates the appearance of parallel progress by switching between tasks faster than you can perceive.

**Tier:** Beginner  ·  **Lesson handle:** A 3-row classification table — three real workloads labeled CPU-bound or I/O-bound, each with a thread-count prediction and observed CPU utilization to confirm it.

---

## Intuition

Picture a single chef with ten dishes on the go: a risotto that needs stirring, a steak on the grill, a sauce reducing, pasta boiling, vegetables roasting. To a diner watching through the pass, all ten dishes appear to be cooking simultaneously. But follow the chef with a camera and you see the truth: put down the risotto spoon, flip the steak, stir twice, move to the sauce. Never two things at once — just switching fast enough that from a distance the switching disappears and what remains is *apparent* simultaneity.

That chef is your CPU core. The dishes are your processes and threads. The scheduler is the kernel logic that decides which dish gets attention right now, for how long, and what comes next.

Every switch has overhead: the chef must glance at the dish, remember where they left off, and pick up the right tool before the next useful motion. Switch every two seconds instead of every twenty, and a much larger fraction of the time goes to switching itself rather than cooking. This "remembering where I was" moment is the context switch. It costs real CPU cycles and evicts useful data from the processor's caches. The OS constantly balances two pressures: switch often enough for fairness, but not so often that switching dominates.

One more thing: some dishes *go quiet* on their own. Once the water boils, the pasta needs nothing for eight minutes — it is *blocked*, waiting for time to pass. A smart chef exploits this by making real progress on the risotto meanwhile. This is the CPU-bound versus I/O-bound distinction, and it is the single most useful idea in this lesson for your daily work as a developer.

---

## What's actually happening

### The ready queue and the running state

At any instant, every thread in the system is in one of three fundamental states:

**Running** means the thread is on a CPU core right now — its instructions are being fetched, decoded, and executed. On an eight-core machine, at most eight threads can be running simultaneously. This is the only state where a thread makes forward progress.

**Ready** (sometimes called runnable) means the thread has everything it needs to run but no core is available. It waits in the ready queue; the scheduler picks from this queue when a core frees up.

**Blocked** (also called sleeping or waiting) means the thread cannot run even if a core is available. It is waiting for something external: a disk read, a network packet, a lock, a timer, a child process exiting. While blocked, the thread consumes zero CPU time — but its stack, state, and file descriptors still sit in RAM. The scheduler will not put it back on the ready queue until the awaited event happens.

```mermaid
stateDiagram-v2
    [*] --> Ready : thread created
    Ready --> Running : scheduler picks it,\ncore assigned
    Running --> Ready : time slice expires\n(preemption) or yield
    Running --> Blocked : blocking syscall\n(read(), lock wait, sleep())
    Blocked --> Ready : awaited event fires\n(I/O done, lock freed, timer)
    Running --> [*] : thread exits
```

**Takeaway: a thread only ever burns CPU in Running; Blocked threads cost RAM but zero CPU, and the only way back to a core is through the ready queue.**

This three-state machine is the heartbeat of every operating system. Every crash, hang, and performance anomaly you ever debug will trace back to a thread being in the wrong state for too long.

### Time slices, timer interrupts, and preemption

The modern operating system is *preemptive*: it does not politely ask threads to share the CPU; it forcibly evicts them after a time slice (also called a quantum) expires. The mechanism is a hardware timer interrupt. The kernel programs the CPU's timer to fire at regular intervals — the exact interval varies by OS and configuration, but it is typically on the order of milliseconds. When the timer fires, control transfers to the kernel's interrupt handler, which decides whether the interrupted thread continues or something else runs.

This is what preemption means: the running thread does not know the interrupt is coming. It can be mid-loop, mid-function-call, anywhere — and the kernel suspends it mid-flight, without consultation.

Contrast *cooperative scheduling*, an older model where a thread runs until it voluntarily yields or makes a blocking syscall. In a cooperative system, one thread that never yields can starve everything else indefinitely. This was a real problem in early systems and still matters in some environments (certain embedded systems, and JavaScript's event loop — cooperative within its single thread). Modern desktop and server operating systems are preemptive, which is why a runaway CPU-heavy process on your laptop still lets you move your mouse and open a terminal.

### The context switch in detail

When the scheduler switches threads, it performs a context switch. The "context" is everything the CPU needs to resume that thread exactly where it left off: all CPU registers (including the program counter, which tracks the next instruction), the stack pointer, floating-point/vector register state, and kernel-side metadata. The kernel saves this snapshot into the thread's kernel data structure, then loads the saved context of the incoming thread and resumes it. From the thread's perspective, no time passed.

The raw save/restore is fast — on the order of microseconds on modern hardware. The indirect costs are often larger:

- **Cache displacement**: L1/L2 caches hold the outgoing thread's data and instructions. The incoming thread needs different data, causing cache misses and trips to RAM, which is dramatically slower than cache.
- **TLB flushing**: The Translation Lookaside Buffer — a cache of virtual-to-physical address translations — may be partially or fully invalidated when switching between processes (less so between threads of the same process, which share an address space).
- **Branch predictor disruption**: Branch predictors are trained on recent execution patterns; a switch partially resets that state.

None of this makes context switches catastrophic — busy systems do them constantly without drama. But they are not free, and this cost is why the CPU-bound versus I/O-bound distinction matters so much.

### Why a sleeping thread uses no CPU but still holds memory

When a thread calls `sleep(5)` or issues a `read()` on a socket with no data available, it transitions to blocked. The scheduler removes it from the ready queue entirely and will not consider it again until its event fires. Zero CPU is consumed.

But the thread's memory does not disappear. Its stack is still allocated, its heap allocations remain, its open file descriptors still exist — all persisting in RAM. This is why a process with thousands of threads blocked on network I/O shows climbing memory but low CPU: each blocked thread's stack still occupies RAM. (This is one of the core arguments for event-loop architectures over thread-per-connection, but that is rung 9's story.)

> **Common misconception:** "A sleeping thread is still 'running' the sleep, so it uses a little CPU." No — a blocked thread is not on any core and is not even considered by the scheduler. Its cost while blocked is memory, not CPU.

### Cooperative versus preemptive scheduling

Preemptive scheduling is the norm for general-purpose systems, but cooperative scheduling appears in contexts you will encounter:

In **cooperative green-thread runtimes** (some older coroutine systems, some embedded runtimes), threads yield explicitly at defined points. Switch points are predictable, but any long CPU-intensive loop that never yields blocks everything else.

In **JavaScript's event loop** and similar single-threaded event-driven systems, the model is cooperative in a specific sense: your callback runs to completion before the next one starts; the event loop never preempts a running callback. This is why "don't block the event loop" is such a mantra in Node.js — a CPU-heavy callback starves all other callbacks until it finishes.

The takeaway: server code almost certainly runs in a preemptive environment; callbacks in an event-driven system run in a cooperative one. The rules about long-running work differ between them.

### Priorities and niceness

Not all threads are equal. Operating systems assign priorities; higher-priority threads are preferred when the scheduler picks the next thread. On Linux, the `nice` value adjusts a process's scheduling priority: `nice -n 19 ./myjob` launches a CPU-intensive background job at the lowest priority so it does not compete with interactive processes.

The exact algorithms — how priorities interact with time slices, what happens under contention — vary across schedulers and are quite sophisticated. What matters practically is the qualitative behavior: you can hint to the OS that one process is less urgent, and the scheduler acts on that hint. Useful for background batch work that must not interfere with latency-sensitive foreground processes.

---

## The CPU-bound vs I/O-bound distinction

This is the single most practically valuable concept in this lesson. It directly answers the question developers ask constantly: "should I add more threads to make this faster?"

**CPU-bound** work spends the vast majority of its time executing instructions — computation. Image compression, video encoding, cryptography, matrix multiplication, JSON parsing at scale, sorting large data sets. The thread is almost always running, blocking only rarely (input at the start, output at the end). Watch a CPU-bound thread and you see a core pegged near 100%.

**I/O-bound** work spends the vast majority of its time waiting for external events — disk reads, network responses, database queries, user input. The thread is almost always blocked: it wakes, does a small amount of computation, issues another I/O request, and blocks again. Watch an I/O-bound thread and you see very low CPU utilization and mostly sleeping.

Most real programs lean clearly one way. A web server handling concurrent requests is almost always I/O-bound: read an HTTP request (I/O), query a database (I/O), write a response (I/O), with a sliver of computation between. A scientific simulation is often CPU-bound: once the input is loaded, it computes for hours.

### The threading rule

**For CPU-bound work:** useful parallelism is bounded by the number of CPU cores. Four cores and eight CPU-bound threads means four threads are always waiting in the ready queue — and all eight compete, causing more context switches, more cache evictions, more scheduler overhead. Eight threads is often *slower* than four. The right thread count for CPU-bound work is roughly the core count.

**For I/O-bound work:** threads spend most of their time blocked, and blocked threads consume zero CPU. So you can run many more I/O-bound threads than cores — while one blocks on a database response, others run. The practical limit is not cores but memory (each thread needs a stack) and OS overhead for managing thousands of blocked entries. Tens or hundreds of concurrent I/O-bound threads can all make progress without fighting over CPU time.

```mermaid
flowchart TD
    A[Should I add more threads?] --> B{Where does the workload\nspend most of its time?}
    B -->|Executing instructions\nCPU near 100%| C[CPU-bound]
    B -->|Waiting on disk/network/DB\nCPU low, mostly blocked| D[I/O-bound]
    C --> E[Thread count ≈ core count.\nMore threads = thrashing, slower.]
    D --> F[Many more threads than cores OK.\nLimit: memory per stack and the\nexternal system's capacity.]
```

**Takeaway: match threads to cores for CPU-bound work; for I/O-bound work, scale threads well past core count until memory or the external bottleneck says stop.**

> **Common misconception:** "More threads always means more throughput." For CPU-bound work past the core count, extra threads add only queueing and context-switch overhead — throughput plateaus or drops.

### Context-switch thrashing

Run more CPU-bound threads than cores and something ugly happens. With 32 CPU-bound threads on a 4-core machine, each thread holds a core roughly 1/8th as often as it would with only 4 threads; the other 7/8ths of its time it sits in the ready queue. The scheduler context-switches constantly, burning cycles on overhead and churning caches, achieving less useful work per second than the right thread count would.

This is thrashing. You added threads to go faster and went slower. Load average looks high, the CPU looks busy, but useful throughput is down. It is one of the most common self-inflicted performance wounds in server development.

---

## The workflow (copy this)

Use this workflow whenever you need to characterize a workload and make an informed threading decision.

1. **Pick three workloads** you want to understand. Make them concrete: "compress a 500 MB file with gzip," "fetch 100 URLs sequentially with curl/requests/fetch," "sort a list of 50 million integers." Vary them so you have candidates from both ends of the spectrum and possibly a mixed case.

2. **Form a hypothesis** for each. Does this workload spend most of its time on computation or waiting for external responses? Write down your guess: CPU-bound, I/O-bound, or mixed. Also predict: would adding threads beyond the core count help, hurt, or make no difference?

3. **Run a baseline** with a small, fixed thread count (try 1 thread, then number-of-cores threads). Note wall-clock time and CPU time.

4. **Observe CPU utilization** while the workload runs. On Linux or macOS, `top` or `htop` shows per-core percentages and the split between user mode, system mode, and I/O wait. On Windows, Task Manager or `typeperf` covers similar ground. CPU-bound: expect one or more cores pegged near 100%. I/O-bound: expect low CPU percentages and possibly visible I/O wait.

5. **Scale the thread count** for the I/O-bound workloads. Try 10x cores, 50x cores. Throughput should improve, up to some other bottleneck (the server's response rate, the disk's bandwidth).

6. **Scale the thread count** for the CPU-bound workloads. Try 2x cores, 4x cores. Throughput should plateau or worsen past the core count.

7. **Record your observations** in the artifact table below. Where prediction and observation differ, spend five minutes thinking about why — the discrepancy is where the learning is.

---

## Produce the artifact

Fill in this table for your three workloads. Qualitative observations ("CPU stayed near 100% on one core," "CPU stayed under 20% on all cores, response times dropped with more threads") are fine and often more useful than a single benchmark number.

```
| Workload | Bound type | Thread prediction | Observed CPU % | Prediction correct? | Notes |
|----------|------------|-------------------|----------------|---------------------|-------|
| e.g. gzip compress 500 MB file | CPU-bound | Adding threads past core count won't help, likely hurts | One core ~100%, others idle; adding threads past 4 gave no speedup | Yes | Throughput flat above 4 threads on 4-core machine |
| e.g. fetch 100 URLs, 1 per thread | I/O-bound | Many threads should help; threads mostly blocked waiting on network | CPU <10% on all cores; throughput improved with 10, 20, 50 threads | Yes | Bottleneck shifted to remote server rate limit |
| e.g. JSON parse 200k records | Mixed / CPU-bound | Roughly core count threads optimal | CPU near 100% across all cores with 4 threads; marginal gain going to 8 | Mostly | Small GC pauses visible, hinting at memory pressure |
```

Adapt the workloads to what you actually work on. If you write web services, use your service's hot path; if you write data pipelines, use a representative data file. The more concrete the workload, the more useful the observation.

---

## Pitfalls

**Pitfall 1: Adding threads to a CPU-bound task and getting slower**

The tell: you spin up 32 worker threads for a CPU-intensive computation on a 4-core machine, and wall-clock time *increases* compared to 4 threads. Profiling shows high CPU usage but low useful throughput; context-switch counters (visible in `vmstat` or `/proc/[pid]/status` on Linux) are elevated.

Fix: match thread count to core count for CPU-bound work. Start at `nproc` (the number of available processors), not some arbitrary large number. In many languages, a thread pool sized to the CPU count is the default precisely for this reason.

---

**Pitfall 2: Assuming high load average means high CPU utilization**

The tell: `top` shows a load average of 20 on an 8-core machine, but the CPU columns show modest "user" and "sys" percentages with a large "wa" (I/O wait). The machine feels sluggish and you assume it needs more cores. It does not.

Fix: on Linux, load average counts threads in the running or *uninterruptible sleep* state — including threads blocked on disk I/O. High load can mean CPU saturation, I/O saturation, or both. Read the breakdown: `wa` (I/O wait), `us` (user CPU), `sy` (kernel CPU), `id` (idle). High `wa` with low `us`/`sy` is an I/O bottleneck — the fix is faster storage or fewer concurrent I/O operations, not more cores.

> **Common misconception:** "Load average is a CPU percentage." It is a count of demanding threads, not a percentage — and on Linux it includes threads stuck in uninterruptible disk waits that use no CPU at all.

---

**Pitfall 3: Believing context switches are free**

The tell: a benchmark runs significantly slower than the theoretical maximum despite all cores being busy. Instrumentation shows threads being created and destroyed at high frequency — one per request in a naive web server — and the creation overhead alone is measurable. Even without creation/destruction, the cache-eviction cost of frequent cross-process switches adds up.

Fix: use thread pools rather than spawning threads per-task. Reuse threads across many units of work. For very fine-grained parallelism, ask whether the task granularity justifies thread overhead at all; batching small tasks reduces switch frequency.

---

**Pitfall 4: Treating idle CPU as wasted when tasks are legitimately blocked**

The tell: you see 80% CPU idle, conclude the system is underutilized, and add more threads or work. In fact those threads are blocked on a rate-limited external API or a slow database that is itself the bottleneck. More threads just pile up more blocked threads, increase memory usage, and potentially overwhelm the external system.

Fix: diagnose *why* CPU is idle before concluding the system can take more load. If threads are blocked on I/O, the bottleneck is the I/O subsystem. Trace where threads spend their time — `strace`, language-level profilers, and APM dashboards show whether time goes to CPU instructions or blocking syscalls.

---

**Pitfall 5: Ignoring that one core still serializes CPU work**

The tell: a "parallel" system with a thread pool, but one critical section — a global lock around a shared counter, or a single-threaded event loop processing all results — serializes every thread through one point. Profiling shows heavy lock contention; most threads spend their time blocked waiting to acquire it. CPU utilization looks low even though the machine should be saturated.

Fix: logical parallelism and physical parallelism diverge whenever there is a serial bottleneck. Amdahl's Law (you need the intuition, not the formula): if 10% of your work is serial, no amount of parallelism on the other 90% gets you more than a 10x speedup — ever. Shrink critical sections, use lock-free structures where appropriate, or redesign to reduce sharing.

---

**Pitfall 6: Confusing wall-clock time with CPU time**

The tell: a function takes 500 ms of wall-clock time in production but only 20 ms of CPU time when profiled. The developer optimizes the computation to 15 ms and sees no improvement in production latency.

Fix: the missing 480 ms is time the thread spent blocked — on I/O, on a lock, or in the ready queue. Optimizing CPU work does not touch that time. The fix lives in the I/O path: fewer blocking calls, parallelize them, cache, or use faster storage. Always profile both wall-clock and CPU time to know which kind of work dominates.

---

## Terms used

- **Scheduler**: The kernel subsystem that decides which thread runs on which CPU core at any given moment. Manages the ready queue and enforces time slices.

- **Time slice (quantum)**: The maximum duration a thread may run on a core before the scheduler preempts it. Measured in milliseconds on most systems.

- **Context switch**: Saving the CPU state (registers, program counter, stack pointer) of the running thread and restoring another thread's saved state. Has direct cost (save/restore) and indirect cost (cache and TLB disruption).

- **Preemption**: Forcibly stopping a running thread before it voluntarily yields, triggered by a hardware timer interrupt. Ensures no thread monopolizes the CPU.

- **Cooperative scheduling**: A model where threads run until they explicitly yield or block. The opposite of preemption. Used in some specialized runtimes and event loops.

- **Ready queue**: The data structure (often a priority queue) holding all threads in the ready state — able to run, waiting only for a free core.

- **Running state**: The state of a thread actively executing on a CPU core.

- **Blocked / sleeping state**: The state of a thread waiting for an external event; it cannot run even if a core is available and consumes zero CPU. Also called the waiting state.

- **Uninterruptible sleep**: A blocked state where the thread cannot be interrupted even by signals — typically during certain kernel-level I/O operations. Contributes to load average.

- **CPU-bound**: A workload that spends most of its time executing CPU instructions. Adding more threads than cores does not help and often hurts.

- **I/O-bound**: A workload that spends most of its time blocked waiting for I/O. Can benefit from many more threads than cores, since blocked threads consume no CPU.

- **Load average**: A moving average of the number of threads in the running or uninterruptible-sleep state. Equal to the core count means fully utilized; higher means threads are waiting. Does not distinguish CPU saturation from I/O saturation.

- **Niceness / priority**: A hint to the scheduler about a thread's relative importance. On Linux, nice values range from -20 (highest priority) to +19 (lowest).

- **Concurrency**: Multiple tasks making progress over overlapping time periods. Does not require multiple cores — one core runs threads concurrently by time-slicing.

- **Parallelism**: Multiple tasks running literally simultaneously on multiple cores. Requires multiple cores. A subset of concurrency.

- **top / htop**: Command-line tools showing real-time process and system resource usage, including per-core CPU percentages, memory, and load average. `htop` is the more user-friendly full-screen variant.

- **Observability**: Understanding a system's internal state from its external outputs — here, watching CPU%, I/O wait, context-switch counts, and thread states to see what the scheduler is doing.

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

---

## Check yourself

1. Name the three fundamental thread states and the event that causes each of the four main transitions between them.
2. A thread calls `read()` on a socket with no data available. What state does it enter, what does it cost the system while there, and what brings it back toward a core?
3. Why can running 32 CPU-bound threads on a 4-core machine be slower than running 4 — even though the CPU looks fully busy?
4. `top` shows load average 20 on an 8-core box but `us`+`sy` is low and `wa` is high. What is the bottleneck, and why doesn't adding cores help?
5. A function shows 500 ms wall-clock but 20 ms CPU time. Where did the other 480 ms go, and why won't optimizing the computation fix latency?

<details><summary>Answers</summary>

1. Running, Ready, Blocked. Ready→Running: scheduler assigns a core. Running→Ready: time slice expires (preemption) or voluntary yield. Running→Blocked: a syscall that cannot complete immediately (blocking read, lock wait, sleep). Blocked→Ready: the awaited event fires (I/O completes, lock released, timer fires).
2. It enters the blocked state. Cost: zero CPU, but its stack, heap, and file descriptors remain in RAM. When data arrives on the socket, the kernel moves it to Ready; it runs again when the scheduler picks it.
3. Only 4 threads can run at once; the other 28 sit in the ready queue. Constant preemption churns caches, TLBs, and branch predictors, so a growing fraction of CPU time goes to switching overhead instead of useful work — context-switch thrashing.
4. I/O (typically disk). Load average counts running plus uninterruptible-sleep threads, so threads stuck waiting on disk inflate it without using CPU. More cores can't speed up waiting; faster storage or fewer concurrent I/O operations can.
5. The thread spent 480 ms blocked — on I/O, locks, or in the ready queue. CPU optimization only shrinks the 20 ms of computation; the fix lives in the I/O path (fewer/parallel blocking calls, caching, faster storage).

</details>

---

## TL;DR

- One core runs one thread at a time; the scheduler fakes simultaneity by switching on millisecond-scale time slices driven by a hardware timer interrupt (preemption).
- Every thread is Running, Ready (wants a core), or Blocked (waiting on an event); blocked threads use zero CPU but still hold memory.
- A context switch saves/restores registers in microseconds, but the real cost is indirect: cache, TLB, and branch-predictor churn.
- Preemptive systems evict threads forcibly; cooperative systems (e.g. JavaScript's event loop) run each callback to completion — hence "don't block the event loop."
- CPU-bound work computes almost constantly; I/O-bound work waits almost constantly. This distinction answers "should I add threads?"
- CPU-bound: thread count ≈ core count; more just thrashes. I/O-bound: many more threads than cores is fine, until memory or the external system caps you.
- Load average counts demanding threads (including uninterruptible disk waits), not CPU percentage — high load with high `wa` is an I/O problem.
- Wall-clock time = CPU time + blocked/queued time; profile both to know which to optimize.
- `nice` lowers a process's priority so background work yields to interactive work.
- To classify any workload: predict CPU- vs I/O-bound, run it, watch per-core CPU% and I/O wait, then scale threads and see whether throughput moves.
