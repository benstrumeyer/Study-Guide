# Lesson 4 — Threads, Processes, and Workers

> **"Add a thread" is not one decision**: it is a choice among units of execution that trade sharing for safety, and picking the wrong unit turns a performance win into a debugging nightmare.

**Tier:** Novice  ·  **Lesson handle:** A decision table for three workloads (parallel matrix math, isolating an untrusted plugin, keeping a UI responsive during a big parse) assigning thread / process / worker with a one-sentence justification each using sharing, safety, and cost.

---

## Intuition

Picture a shared apartment building with three kinds of residents.

**Roommates (threads)** live in the same unit. They share the kitchen, the fridge, the bathroom, and every surface in between. Need to tell your roommate something? Just shout across the hall — instant communication, zero ceremony. But that shared fridge is also why the milk goes missing and nobody admits to it. The cost of easy communication is constant, invisible collision. When two roommates both reach for the last egg at 7 AM, nobody planned a conflict — it just happened because the space was shared.

**Neighbors in separate apartments (processes)** each have their own kitchen, their own fridge, their own lock on the door. What happens in apartment 4B stays in 4B. If your neighbor's oven catches fire, yours is fine — the walls contain the blast. But now "pass the salt" means walking to the hallway, knocking, waiting for the door to open, and handing over a physical container. Every communication crosses a boundary, and boundaries cost time and effort. You have to package up what you want to say, hand it over, and the other side has to unpack it.

**Coworkers passing notes through a slot in the wall (workers)** occupy their own room but have a designated, disciplined channel for exchange. There is no sneaking into each other's desks — all interaction is mediated by a message. You don't share a fridge, but you also don't have to cross a whole hallway. The communication is structured: write a note, push it through the slot, and the other side receives exactly what you sent, nothing more. The footgun — reaching over and messing with their stuff — has been architecturally removed.

This is the entire intuition for threads, processes, and workers. Every practical question ("which should I use?") traces back to where on the **sharing ↔ isolation** spectrum you want to sit, and what you're willing to pay for it.

---

## What's actually happening

### Threads share an address space

A **process** is the OS's unit of isolation. When you launch a program, the OS carves out memory for it — stack, heap, code, globals — and wraps it in a protective boundary. No other process can touch that memory without going through the OS explicitly. That boundary is the **address space**.

A **thread** is the OS's unit of scheduling inside a process. Every process starts with one thread (the main thread). When you spawn a second thread, it gets its own stack — a separate lane for its own local variables and call frames — but it lives inside the same address space as the first. The code segment, the heap, and all global/static variables are shared automatically, without any copying or passing.

This is what makes threads feel cheap at creation time: there is no new address space to set up, no memory to copy. The OS just allocates a new stack (often a few megabytes by default) and registers the new thread with the scheduler. Communication between threads is just reading and writing to shared memory — as immediate as assigning a variable.

The danger this introduces is exactly what Rung 5 is about: the moment two threads touch the same piece of mutable memory, you have a potential data race. We will not go deep on races here, but it is essential to internalize the connection now. Easy sharing is the feature; races are the price.

### Processes isolate memory — safe by default, costly to communicate

When you **fork** a process or spawn a new one, the OS creates a completely separate address space. The two processes cannot touch each other's memory directly. If process B corrupts its own heap, process A is unaffected. If process B runs malicious code, it cannot read process A's secrets — it has no address from which to reach them.

This isolation is the foundation of OS-level security, browser tab sandboxing, and microservice architecture. It is also the reason that communicating between processes is expensive compared to threads.

To share data across a process boundary, you must:
1. **Serialize** the data — convert your in-memory objects into a stream of bytes (JSON, a binary format, a struct packed into a buffer).
2. **Transmit** those bytes across some IPC channel — a pipe, a socket, shared-memory segment (a deliberate exception carved out by the OS), a file.
3. **Deserialize** on the other side — reconstruct the objects from bytes.

Each of those steps takes CPU time and often wall-clock time waiting for the channel. For small messages sent occasionally, the overhead is negligible. For high-throughput pipelines passing large objects thousands of times per second, it becomes the dominant cost.

The upside is so strong that many large systems deliberately use processes even where threads would technically work: a crash in one process does not take down the rest, and you can restart it cleanly.

### Workers — separate execution, message-passing by policy

**Workers** (web workers in browsers, worker threads in Node.js, similar constructs in other runtimes) occupy an interesting middle position. Under the hood they often run on a real OS thread, but the programming model enforces message-passing only. You cannot reach into a worker's memory from the main thread; you can only `postMessage` to it and receive messages back.

The practical upshot is that you get the concurrency benefit — work runs on another thread, potentially a different CPU core — without the footgun of shared mutable state. The runtime enforces the message boundary for you. Data sent via messages is typically copied (serialized into a structured clone or a binary transfer), so the two sides never accidentally share the same object.

Workers are a particularly good fit for JavaScript environments, where the single-threaded event loop is the foundation of the concurrency model. Rather than adding raw threads with shared memory (which would break every existing assumption about single-threaded JS), the worker abstraction lets you offload CPU work while keeping the shared-state footgun safely locked away.

```javascript
const { Worker } = require('worker_threads');

const worker = new Worker('./sortWorker.js');
worker.postMessage({ data: largeArray });   // copied, not shared
worker.on('message', (sortedArray) => {
  console.log('sorted on another thread:', sortedArray.length);
});
```

Some runtimes also offer **shared array buffers** as an opt-in escape hatch — a deliberately shared region of memory accessible from multiple workers. When you use one, you are explicitly stepping back toward the thread model and picking up its associated responsibilities. Most of the time, you don't need this.

### Context switching — what it costs and why 10 000 OS threads is a bad idea

The OS scheduler runs threads by rapidly switching between them. Every switch requires **saving** the state of the current thread (registers, program counter, stack pointer, CPU cache hints) and **loading** the saved state of the next thread. This is a **context switch**.

A context switch is not free. It takes time — the exact amount varies by hardware and OS, but it is non-trivial on the scale of program operations. More importantly, when a new thread resumes, the data it needs is probably not in the CPU's L1 or L2 caches anymore (another thread ran and evicted it). This **cache miss** cost is often larger than the direct context-switch cost.

If you spawn 10 000 OS threads:
- Each thread carries a default stack allocation (often multiple megabytes). Ten thousand of them consume tens of gigabytes of virtual address space before doing any actual work.
- The OS scheduler must juggle all 10 000. If most are blocked waiting for I/O, many of those switches waste time just to discover the thread still isn't ready.
- Cache thrash multiplies: with 10 000 threads all claiming CPU time, meaningful data is constantly evicted.

The standard solution is a **thread pool**: a fixed number of OS threads (often tied to the number of CPU cores, or a small multiple thereof) that take tasks from a queue. You submit a task; the pool picks an idle thread and runs it. The number of threads stays bounded, context switches stay manageable, and stacks don't balloon. Most runtimes and frameworks implement thread pools for you; "spawn a thread per request" is the anti-pattern that thread pools exist to replace.

### The GIL — one lock that changes the entire CPU parallelism story

Some language runtimes — Python's CPython being the most prominent — include a **Global Interpreter Lock** (GIL). The GIL is a single, process-wide mutex that must be held by any thread that wants to execute bytecode. Only one thread can hold it at a time.

The practical consequence: even if you have eight CPU cores and eight threads, only one of them executes Python bytecode at any instant. The others are waiting for the lock.

This sounds catastrophic, but the GIL is not a complete barrier to concurrency:
- **I/O operations release the GIL.** When a thread blocks on a network read or file write, it drops the lock and another thread can run. This is why Python threads work fine for I/O-bound concurrency — they genuinely interleave during waits.
- **CPU-bound work, however, does not benefit from threading.** If you spin up four threads to crunch numbers, they time-share the single lock and end up slower than one thread would be, because you added locking overhead without adding parallelism.

The standard Python answer for CPU parallelism is to **spawn multiple processes** (e.g., via `multiprocessing`). Each process has its own GIL, its own interpreter, and its own Python bytecode execution lane. You pay the process-isolation cost (serialization across boundaries), but you get genuine multi-core CPU parallelism.

```python
from multiprocessing import Pool

def resize_image(path):
    ...  # CPU-bound work; each call runs in its own process, its own GIL

with Pool(processes=8) as pool:
    pool.map(resize_image, image_paths)   # true multi-core parallelism
```

Not every language has a GIL — this is a runtime-specific detail. Java, Go, Rust, C, and C++ have no GIL; threads in those languages do achieve CPU parallelism. But understanding the GIL matters because Python is extremely common in data-science and scripting contexts where the temptation to "just use more threads for that computation" runs directly into this wall.

### Green threads and user-space scheduling — a preview

OS threads are managed by the kernel. Each one costs a system call to create, requires a kernel-level stack allocation, and incurs a kernel-mode context switch each time it's scheduled. For workloads with tens of thousands of concurrent tasks (e.g., a web server handling that many simultaneous connections), OS threads become too expensive.

**Green threads** (also called **user-space threads**, **fibers**, or **coroutines** in various contexts) are threads managed entirely in user space by the language runtime, not the OS kernel. The runtime maintains its own scheduler and switches between green threads without kernel involvement. Each green thread can have a much smaller initial stack (some runtimes grow stacks dynamically), and millions of them can coexist.

Go's **goroutines** are the most widely known example: you can spawn hundreds of thousands of goroutines cheaply, and the Go runtime multiplexes them across a small pool of OS threads. The goroutine model is the subject of Rung 8; mentioning it here is just a flag to notice that "thread" is not one monolithic concept — there is a whole spectrum from heavyweight OS threads down to lightweight coroutines, and the runtime's choice of abstraction shapes what scales well.

### The spectrum from max sharing to full isolation

It helps to visualize the choices as a continuous line rather than three discrete boxes:

```
Max sharing                                           Full isolation
    |                                                        |
 Threads ---------> Workers (message-passing) ---------> Processes
(same addr space)   (separate, but lightweight)    (separate addr spaces)
```

Moving left: more sharing, cheaper communication, higher collision risk.  
Moving right: more isolation, safer by default, more expensive to communicate.

Workers sit in the middle not because they are architecturally halfway between the two (they often run on OS threads under the hood) but because the programming model enforces the discipline of the right side while keeping much of the performance of the left.

---

## The workflow (copy this)

Use this sequence every time you face a "should I thread this?" decision:

**Step 1 — Classify the workload.**  
Ask two questions: Is this work CPU-bound (requires lots of computation) or I/O-bound (mostly waiting on network, disk, databases)? Does it need to share mutable data with the caller, or can it operate on its own copy?

**Step 2 — Check your runtime's GIL status.**  
If you are in a GIL-constrained runtime (CPython, for example): CPU-bound work cannot achieve parallelism with threads. I/O-bound work can. Note this as a hard constraint before considering threads.

**Step 3 — Map to a unit of execution using three criteria.**

| Criterion | Threads | Workers | Processes |
|-----------|---------|---------|-----------|
| Sharing mutable data with caller? | Yes — trivially | No — message only | No — serialize/copy |
| Isolation from failure required? | No | Partial | Yes |
| CPU parallelism under a GIL? | No | No (same interpreter) | Yes |
| CPU parallelism without a GIL? | Yes | Yes (OS thread) | Yes |
| Communication frequency | Very high OK | Moderate OK | Low–moderate preferred |
| Memory budget tight? | Modest overhead | Modest overhead | Higher (new address space) |

**Step 4 — Consider the communication cost explicitly.**  
If you chose processes: what data crosses the boundary, how often, and in what format? Serialize-and-copy is fine for occasional large results; it is a bottleneck for tight loops.

**Step 5 — Apply a thread pool if using threads.**  
Do not spawn one OS thread per task unless you have verified the count is small and bounded. Default to a pool with size tuned to available cores (for CPU work) or a larger multiple (for I/O work where threads block frequently).

**Step 6 — Write the decision down as a one-sentence justification.**  
"I chose X for workload Y because it needs [sharing / isolation / GIL escape] and the communication cost is [negligible / acceptable / the bottleneck]." If you cannot write that sentence, you are not done deciding.

---

## Produce the artifact

Fill in this decision table for your three workloads. The template shows the expected columns and one completed example row.

```markdown
## Concurrency Unit Decision Table

| Workload | I/O or CPU? | Sharing needed? | Isolation needed? | GIL concern? | Unit chosen | One-sentence justification |
|----------|-------------|-----------------|-------------------|--------------|-------------|---------------------------|
| Example: thumbnail generation | CPU-bound | No — each image independent | No | Yes (Python) | Process pool | CPU-bound work in CPython requires multiple processes to escape the GIL and use multiple cores; images are independent so no shared state is needed. |
| Parallel matrix math | | | | | | |
| Isolating an untrusted plugin | | | | | | |
| Keeping UI responsive during a big parse | | | | | | |
```

**Expected answers (fill these in yourself before checking):**

- **Parallel matrix math** — CPU-bound, no sharing needed between workers, isolation nice but not critical, GIL matters if Python, otherwise threads or a pool work. Unit: process pool (Python) or thread pool (GIL-free runtime). Justification: the work is pure computation with no shared mutable state; multiple processes (or threads in a GIL-free language) let all cores run simultaneously.

- **Isolating an untrusted plugin** — May be CPU or I/O, but the dominant concern is blast-radius containment. Unit: process. Justification: a separate process ensures the plugin cannot corrupt the host's memory or secrets, and a crash in the plugin process leaves the host alive.

- **Keeping a UI responsive during a big parse** — CPU or I/O depending on source, but the key is not blocking the UI thread. Unit: worker (web worker or worker thread). Justification: a worker offloads the parse to another thread while the UI thread stays free to handle input; message-passing makes the result available without shared-state risk.

---

## Pitfalls

**Pitfall 1: "Threads are always cheaper than processes."**  
The tell: a team reaches for threads by default because "processes are heavy," then spends weeks debugging intermittent crashes and data corruption.  
Fix: Distinguish *creation cost* (threads are cheaper to start) from *debugging cost* (threads are far more expensive to reason about when they share state). Processes carry a higher IPC overhead, not a higher complexity overhead. For workloads where isolation and crash containment matter, processes are the cheaper choice when you count total engineering time.

**Pitfall 2: "More threads equals more parallelism."**  
The tell: you double the thread count to speed up CPU work and the program gets slower.  
Fix: Check two ceilings. First, the GIL ceiling: if your runtime serializes thread execution for CPU work, adding threads adds contention without adding throughput. Second, the context-switch ceiling: above some thread count (often close to the number of physical cores for CPU work), the scheduler spends more time switching than running. Profile before scaling the pool.

**Pitfall 3: "Workers share variables — I can just update a flag."**  
The tell: code that sets a variable in the main thread and reads it in a worker, or vice versa, and then wonders why the worker never sees the update.  
Fix: Workers do not share memory. The only way to communicate is via messages. If you want a worker to know something has changed, send it a message. If you need a shared piece of state, you must explicitly serialize it and send it across. Shared array buffers are an opt-in exception and come with their own rules.

**Pitfall 4: "Processes can't communicate — they're isolated."**  
The tell: a design that avoids processes entirely because "they can't talk to each other," even when isolation would solve a real problem.  
Fix: Processes communicate via IPC mechanisms — pipes, sockets, shared memory segments (OS-managed), message queues. The communication is more expensive than reading a shared variable, but it is not impossible. Architect your process boundary so that the things that need to cross it cross infrequently and in bulk.

**Pitfall 5: "One thread per request scales."**  
The tell: a server that spawns a new OS thread for every incoming request, which works fine in development with five concurrent users and collapses under load in production.  
Fix: OS threads are not free. Each carries a stack (often multiple megabytes), a kernel data structure, and scheduling overhead. A few hundred may be fine; a few thousand starts to hurt; tens of thousands will cause your process to exhaust memory before it exhausts requests. Use a thread pool with a bounded size, or — for I/O-heavy servers — consider an async event-loop model (Rung 3) that handles thousands of concurrent connections on a handful of threads.

**Pitfall 6: "The GIL makes Python threading useless."**  
The tell: dismissing Python threads entirely, or conversely using them for CPU work without knowing about the GIL.  
Fix: Python threads are genuinely useful for I/O-bound work — the GIL is released during I/O waits, so threads interleave and hide latency. They are not useful for CPU-bound parallelism. Know which kind of work you have, then choose threads (I/O) or processes (CPU) accordingly.

---

## Terms used

- **Thread** — The OS's unit of scheduling within a process. Threads inside the same process share the process's address space (heap, globals, code) but each has its own stack. Cheap to create, communicate by reading shared memory, dangerous when that memory is mutable.

- **Process** — The OS's unit of isolation. Each process has its own address space; other processes cannot access its memory directly. Communication requires IPC. Crashes are contained; memory is safe by default.

- **Address space** — The range of memory addresses a process can use. Two processes have separate address spaces; two threads within the same process share one address space.

- **Worker** — A programming-model construct (e.g., web worker, worker thread) that runs code on a separate thread but enforces message-passing-only communication. The shared-memory footgun is architecturally removed.

- **IPC (inter-process communication)** — The mechanisms by which separate processes exchange data: pipes, sockets, message queues, shared memory segments (explicitly carved out by the OS). All require serialization/deserialization of data.

- **Context switch** — The act of pausing one thread (saving its CPU state) and resuming another (loading its saved state). Has a direct time cost and an indirect cache-miss cost.

- **Thread pool** — A fixed collection of OS threads that pick tasks from a queue. Bounds the number of threads, prevents stack memory exhaustion, and keeps context-switch overhead manageable.

- **GIL (global interpreter lock)** — A process-wide mutex in certain language runtimes (notably CPython) that allows only one thread to execute bytecode at a time. Prevents CPU parallelism for pure computation but releases during I/O, enabling I/O-bound concurrency.

- **Green thread** — A thread managed by the language runtime rather than the OS kernel. Much cheaper to create and switch than OS threads; enables very high concurrency counts. Goroutines are the most prominent example.

- **User-space scheduling** — Scheduling of execution units performed by the language runtime rather than the OS kernel. Avoids kernel-mode context switches and allows the runtime to tune scheduling for the workload.

- **Serialization (of data)** — Converting in-memory objects into a stream of bytes for transmission across a process boundary (pipe, socket, file). The reverse is deserialization. Necessary for IPC; a source of overhead.

- **Shared state** — Data that is accessible to multiple concurrent execution units simultaneously. Easy to read and write (no copying required), but a source of races when mutable.

- **Mutable state** — Data that can be changed after creation. The combination of shared + mutable is where races live.

- **Parallelism** — Multiple units of execution running at the same physical instant on multiple cores. Distinct from concurrency (structure of many things in progress). Threads can achieve it; the GIL prevents it in some runtimes.

- **Concurrency** — The structure of having multiple tasks in progress at overlapping times, regardless of whether they run simultaneously. A single-threaded event loop is concurrent but not parallel.

- **I/O-bound** — A workload whose speed is limited by waiting for external resources (network, disk, databases) rather than by CPU computation.

- **CPU-bound** — A workload whose speed is limited by the amount of computation required rather than by waiting for external resources.

---

## Going deeper

### Read

- Rung 3 of this guide covers the event loop — the other major concurrency model, which achieves I/O concurrency without threads at all. Understanding both makes the tradeoff clearer: event loops are excellent for I/O-heavy servers; threads/processes are necessary when CPU work must run in parallel.
- For the GIL specifically: the Python documentation on the GIL explains why it exists (reference counting in CPython's memory model) and what the tradeoffs were. Understanding the *why* helps you predict which other runtimes do and do not have analogous constraints.

### Practice

- Write a small benchmark: take a CPU-bound function (computing primes in a range, for example) and run it three ways — single-threaded, with two OS threads, and with two processes. Measure wall time. In a GIL-constrained runtime, you should see threads give no speedup (or even a slowdown) while processes do. In a GIL-free runtime, threads and processes should both speed up.
- Try a worker / web worker in your browser or Node.js environment. Post a moderately large array to the worker, have the worker sort it and post back the result. Verify the main thread remained responsive (it could handle a button click) during the work.

### Bridge to Rung 5

You now know that threads share an address space and communicate by reading and writing shared memory. This is efficient — but it contains a silent trap. Consider this sequence:

```
Thread A reads: count = 5
Thread B reads: count = 5
Thread A writes: count = 6
Thread B writes: count = 6   ← B's write overwrites A's; net result: 6, not 7
```

Two threads both tried to increment the same counter. Each read the same starting value. Each wrote their "incremented" value. One increment was lost entirely — without any error, without any exception, and in a way that only shows up sometimes depending on the exact timing of the scheduler.

This is a **data race**, and it is the subject of Rung 5. The lesson there will show you exactly why the bad interleaving is rare (the window is tiny) but not absent (the window exists), and what kinds of operations are secretly non-atomic. Every shared-memory thread design you build carries this risk until you understand Rung 5.

The roommates sharing the kitchen seemed fine until the morning both reached for the last egg at exactly the same moment.
