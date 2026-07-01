# L10 — Composing a Concurrency Model Honestly

> **The bug you can't reproduce is the one you never reasoned through**: mastery is not avoiding concurrency bugs by luck — it's reasoning through all of the possible interleavings out loud, classifying every workload correctly, and building a system whose invariants survive every combination of timing and failure your hardware can throw at it.

**Tier:** Master  ·  **Lesson handle:** An end-to-end *concurrency dossier* for a chosen system — per-workload I/O-vs-CPU classification with execution model, the sharing discipline (immutable / message-passed / shared-behind-locks), lock-ordering or lock-free decisions, the cancellation/timeout/structured story, language-runtime-specific choices, and a 3–4 paragraph plain-English defense of interleavings, invariants, bottleneck, and crash/cancel behavior.

---

## Intuition

Picture a head chef designing a kitchen from scratch — not just choosing equipment, but laying out the whole architecture before the first dinner rush.

She starts by classifying the work. Some stations are pure throughput: the grill runs four proteins at once, every burner independent, no coordination needed. Other stations are inherently serialized: the expeditor window where every ticket funnels out to the floor, one at a time, in order. Some work is long and slow — stocks simmering for hours — and some is instant: a garnish dropped on a plate mid-flight. She doesn't route a long-simmering braise through the expeditor window every five minutes to check on it. She doesn't try to run four separate plating stations that all read from the same sauce pot without any coordination. She designs the kitchen so that each station's ownership boundaries are obvious: the sauté chef owns her pan, nobody else touches it while it's on the fire. Ingredients that travel between stations go in containers with lids, passed hand-to-hand, not shouted across the room.

She thinks about the crash scenarios before service, not during. What happens if the fish station goes down mid-rush? Can the kitchen drain the in-flight tickets, plate what's already started, and not leave half-cooked food sitting under a heat lamp forever? What happens to an order that's cancelled by the customer when it's already been split between the grill and the sauté stations? She has a protocol for that before the first guest sits down.

The menu looks great. The demo went perfectly. But a demo kitchen runs at twenty percent capacity with no simultaneous tickets and a forgiving timeline. The real dinner rush is four hundred covers, twelve concurrent tickets, one substitution mid-cook, and a server who calls an order wrong. The kitchen that was "designed" by adding a station every time a problem appeared will collapse. The kitchen that was designed from first principles as a coherent system will bend without breaking.

That is what a concurrency model is. Not a collection of locks and thread pools you added when things got slow or broke. A coherent strategy — decided up front, written down, defensible — that says: here is every workload, here is the execution model for each one, here is who owns what, here is how things communicate, here is what happens when something is cancelled or crashes, and here is where the single unavoidable bottleneck is and why it is acceptable.

---

## What's actually happening

### The recurring failure: locally sensible, globally incoherent

Every system that ends up in concurrency trouble got there the same way. Each individual decision made sense in isolation. The team reached for async/await because the framework used it. They added a thread pool because one endpoint was slow. They put a mutex around the config object because two threads were fighting over it. They set a five-second timeout on the HTTP call because someone complained it was hanging.

None of those decisions were wrong individually. But nobody ever sat down and said: here is the complete picture. Here is every concurrent workload in this system, where it runs, what it owns, how it talks to other workloads, and what happens to it on failure or cancellation. Without that picture, the individual decisions accumulate into something that fails in unpredictable ways at load.

The patterns are recognizable once you know what to look for:

**Event-loop runtime doing heavy CPU work.** A Node.js server handling image processing inline. Every request that triggers the CPU work blocks the entire event loop — not because threads are blocked, but because the run-to-completion guarantee means nothing else runs until that one callback returns. The fix from Rung 3 applies: CPU work goes to worker threads or a child process. The event loop is for hiding I/O latency, not for burning CPU cycles.

**Lock-free hot path feeding a downstream that blocks under a coarse lock.** You've carefully designed the ingestion path using atomic operations and wait-free data structures. It screams. Then everything converges on a single writer lock around a shared output buffer. Your beautiful lock-free front end is now Amdahl-capped at whatever fraction of the work the locked section represents. The bottleneck you avoided at the front entered through the back door.

**Actor system with no backpressure.** Actors are liberating: each actor owns its state, nothing races, messages pass cleanly. But actors have mailboxes, and mailboxes that grow without bound will exhaust memory and bring down the process. If a fast producer sends to a slow consumer over an unbounded buffer, the system works perfectly in demos — load is always light enough that the mailbox never accumulates — and collapses under real traffic. Backpressure from Rung 8 is not optional; it is what makes message-passing practical.

**Timeouts that abandon without cancelling.** A caller sets a timeout, the timeout fires, and the caller moves on. But the work it kicked off is still running. It will consume resources — threads, connections, memory, downstream capacity — until it eventually finishes or crashes on its own. In the meantime a second retry has been issued, and a third. Three copies of the same work are in flight simultaneously. At load this becomes a thundering herd. The lesson from Rung 9: a timeout that does not propagate a cancellation signal is not a timeout, it is a lie told to the caller.

**Bolted-on cancellation.** Structured concurrency from Rung 9 has to be designed in. If you write the whole system assuming tasks run to completion and then try to add cancellation later, you will find cooperative cancellation checkpoints at every blocking call that you never put there. You will find resources — file handles, network sockets, half-written database rows — that have no cleanup path. You will find child tasks that outlive the scope that spawned them because there is no tree to propagate the cancellation through.

### Classifying each workload

The foundation of a coherent concurrency model is refusing to use one tool for everything. There are two fundamentally different shapes of concurrent work, and they call for different execution models.

**I/O-bound work** is work that spends most of its time waiting — waiting for a network response, a disk read, a database query, an external API. The CPU is mostly idle during the wait. The right model is the event loop (or equivalently: async/await running on a small number of threads). One thread can hide the latency of thousands of simultaneous I/O operations by interleaving them at await points. You do not need a thread per connection. You do not need a process per request. You need one (or a handful of) threads running an efficient async runtime. This is Rung 3's insight, and it is the foundation of why modern servers can handle massive concurrency on modest hardware.

**CPU-bound work** is the opposite: the CPU is the bottleneck. There is no waiting, just computation. Hiding latency through async/await does nothing for you here — you cannot interleave computation at an await point and get any benefit, because the work itself never yields. To go faster, you need more CPU cores, which means real parallelism: OS threads that can run simultaneously on different cores, or separate processes. This is Rung 4's territory. The GIL in CPython means that CPU-bound Python code does not get real parallelism from threads — it needs processes. Go's goroutine scheduler maps onto real OS threads and gives you true CPU parallelism for free. Node.js needs worker threads or child processes for any CPU-intensive work.

The classification has to happen workload by workload, not once for the whole application. A web server with mostly I/O-bound request handlers but one CPU-intensive image-processing endpoint has two distinct workloads. They should use two different execution models, even within the same application. The image processing spins up a worker pool; the request handlers live on the event loop; results flow back via message passing.

The test for a workload is simple: if you profiled it, would you see the CPU pegged, or would you see the process sitting idle waiting for something? I/O-bound means mostly waiting. CPU-bound means mostly computing. Classify honestly.

### Default to immutability and message passing

Once you have classified each workload and chosen its execution model, you need a sharing discipline — a rule for how different parts of the system communicate and share state.

The safest default, from which you only deviate when you must, is this: **no sharing**. Data that is produced by one workload and consumed by another is passed as an immutable message. The producer does not retain a reference to it after sending. The consumer receives its own copy. There is nothing to race over because there is no shared mutable state.

This is not always practical — sometimes genuine sharing is necessary and copying everything is too expensive — but it should be the default posture. Rung 5 showed you what happens the moment two threads share mutable state: data races, lost updates, and heisenbugs that disappear under debugging tools. Rung 8 showed you the alternative: actors and CSP channels where the hard problem of data safety is solved structurally rather than by discipline.

Immutability extends naturally to this: if a piece of data is never mutated after creation, it can be shared freely across threads and goroutines without any synchronization. Locks are not needed for things that never change. Where immutability is impractical, message passing is the next preference: pass ownership of mutable data from one owner to the next, so that at any given moment only one piece of code can touch it.

### Isolating genuinely shared mutable state

There will be cases where neither immutability nor message passing is adequate. A cache. A shared counter. A rate-limiter state. A connection pool. These genuinely need shared mutable state, and that is fine — the rule is not to avoid it entirely, but to isolate it.

**Isolate** means: wrap the shared state in the smallest possible API surface. Nothing touches the raw data structure directly. All access goes through a thin abstraction that owns the lock, takes it, does the operation, releases it, and returns. Callers do not see the lock. They cannot accidentally hold it while doing something slow. They cannot acquire it in the wrong order relative to another lock.

**State the lock order.** Any system with more than one lock will, eventually, have code that acquires both in some order. If different threads acquire them in different orders, you have the circular-wait Coffman condition from Rung 7 and a potential deadlock. The defense is simple: assign a global ordering to all locks, and enforce that every acquisition follows that order. Write it down. Name the locks. Name the order. Make it reviewable.

**Audit the lock set.** At any given moment, a competent reader of the codebase should be able to enumerate all the shared mutable state and all the locks protecting it. If this is not possible — if locks have proliferated to the point where nobody knows what protects what — the system is already in trouble. The audit is the signal.

For the very small subset of cases where locks are genuinely too expensive — a per-CPU counter, a ring buffer in a high-frequency trading system — lock-free data structures using atomic operations are an option. They are not a default. They are the hardest concurrency code to write correctly, they are subtle in ways that differ across CPU architectures and memory models, and in most applications the performance difference is irrelevant because the critical path is not the shared counter but the I/O call. Default to locks. Profile before reaching for atomics. Understand the memory model of your target platform before you do.

### Respecting the runtime's grain

Every language and runtime has a natural grain — a way of doing concurrency that the platform is optimized for and that idiomatic code uses. Fighting the grain costs performance, correctness, and maintainability.

**JavaScript / Node.js** is a single-threaded event loop. The event loop is extremely good at handling many simultaneous I/O operations. It is hostile to CPU-intensive work on the main thread, which blocks everything. The grain is: keep the main thread fast — never block it, never run heavy computation on it. CPU work goes to worker threads via the worker_threads module; I/O stays on the event loop. Async/await is the idiomatic concurrency primitive for everything I/O-bound.

**Go** provides goroutines — lightweight user-space threads multiplexed onto a pool of OS threads by the Go scheduler. The grain is: spawn goroutines freely for concurrent work and use channels for communication and synchronization. The Go scheduler handles preemption and load balancing. Go's memory model is designed around goroutines and channels, and code that uses them idiomatically is both correct and efficient. The race detector is a standard tool and you should run it routinely.

**Python (CPython)** has the GIL, which prevents true parallel execution of Python bytecode across OS threads. For I/O-bound work, threads are fine — the GIL is released during I/O waits, so threads do interleave at I/O boundaries. For CPU-bound work that needs true parallelism, you need the multiprocessing module, which gives you separate processes with separate Python interpreters, each with their own GIL. Async/await via asyncio is the right model for I/O-bound Python code that needs high concurrency without the overhead of many threads.

**JVM languages (Java, Kotlin, Scala)** have mature, well-documented threading primitives and a rich concurrency library (java.util.concurrent). The memory model is defined in the Java Language Specification. Virtual threads (Project Loom, Java 21+) are now available and blur the line between lightweight coroutines and OS threads, enabling high concurrency for I/O-bound workloads without the complexity of async/await.

The meta-rule is: read your runtime's concurrency documentation, not just the language's syntax. Know what the scheduler does, what the memory model guarantees, and what the standard idioms are. Then use those idioms rather than importing a different mental model from another language.

### Lifecycle first-class from day one

Cancellation, timeouts, and structured concurrency from Rung 9 are not advanced features to be added when the system matures. They are load-bearing parts of the structure that are extraordinarily difficult to retrofit.

Design the task lifetime model before writing the first concurrent unit. Ask: who owns this task? Who can cancel it? What resources does it hold, and what happens to those resources when it is cancelled? Is there a scope that bounds its lifetime — a request context, a server lifecycle, a transaction boundary — and is that scope connected to the task's cancellation signal?

Deadlines propagate downward. A request that arrives with a five-second budget should propagate that deadline to every downstream call it makes: the database query, the cache lookup, the external API call. If any of them runs past the deadline, the cancellation signal travels down the chain and those operations stop as gracefully as they can. This only works if the plumbing exists — if every layer accepts and respects a context or cancellation token. It cannot be bolted on after the fact without touching every layer.

Structured concurrency is the architectural pattern that enforces this: tasks are spawned inside scopes, the scope does not exit until all its tasks have finished or been cancelled, and a failure or cancellation in the scope propagates to all tasks within it. Nothing is fire-and-forget unless you have explicitly decided that orphaned tasks are acceptable in your model (and you have usually decided they are not — you just haven't thought about it).

### The master deliverable: defending the interleavings out loud

All of the above — workload classification, execution model selection, sharing discipline, lock isolation and ordering, lifecycle design, runtime grain — is the input. The output is the defense.

The defense is a piece of writing, plain English, that answers four questions about your system:

**Which interleavings are possible?** For each piece of genuinely shared mutable state, who can read it and who can write it, and can they overlap? For each operation that spans multiple steps — a read-modify-write, a two-phase commit, a cache invalidation — what does it look like if another operation interleaves in the middle? If the answer is "I don't know," the system is not designed yet; it is hoped.

**Which invariants survive all of them?** An invariant is a property of your system's state that is supposed to be always true: the balance cannot go negative, the in-flight request count equals the number of active goroutines in the pool, the cache entry is never stale by more than five seconds. For each invariant, trace through the possible interleavings and confirm that the invariant holds. Locks, atomic operations, and message-passing constraints are all means of enforcing invariants. If you cannot trace an invariant through the interleavings, you do not know if it holds.

**Where is the serialization bottleneck?** Amdahl's Law from Rung 6 is not optional. Every system with shared state has a serialized section — the critical section protected by the lock, the single expeditor window, the one channel all results flow through. That serialized section caps your parallelism. Name it. Understand its throughput characteristics. Make sure the throughput of the serialized section is not the binding constraint on your overall system at expected load. If it is, either the bottleneck is acceptable and you can say why, or it needs to be addressed — by sharding the state, by reducing lock contention, by redesigning the communication pattern.

**What happens to in-flight work on cancel or crash?** A request is cancelled mid-flight. A worker process crashes. A network partition isolates one node. For each of these failure modes, what is the fate of every unit of in-flight work? Is it safe to retry? Will it have left behind a partial write that needs to be rolled back? Will it hold a lock or a file handle or a database transaction that will not be released until the process dies? The system is not production-ready until you can answer this question for each workload.

This defense does not have to be long. Three to four paragraphs is enough for most systems. What matters is that it is written, that it is honest, and that it changes when the system changes.

---

## The workflow (copy this)

Use this six-step process any time you are designing or auditing a system for concurrency correctness.

**Step 1 — Classify every workload.**
List every distinct concurrent workload in the system. For each one, answer: is it I/O-bound or CPU-bound? What is its expected concurrency level (one at a time, dozens, thousands)? What resources does it hold while running?

**Step 2 — Choose execution models.**
For each I/O-bound workload: assign it to an async event loop or equivalent. For each CPU-bound workload: assign it to a thread pool sized to available cores, a worker process pool, or an equivalent real-parallelism primitive appropriate to your runtime. Refuse to force an I/O tool into a CPU slot or vice versa.

**Step 3 — Set the sharing discipline.**
For each pair of workloads that might touch the same data: first ask if the interaction can be eliminated by making the data immutable or by passing ownership via a message. If sharing is genuinely necessary, name it explicitly. No implicit sharing. No "it's probably fine."

**Step 4 — Isolate and order shared state.**
For every piece of genuinely shared mutable state: wrap it in the smallest possible owner API. Assign a lock. Write the lock order (if you have more than one lock, assign each a number; lower numbers always before higher numbers). Document what each lock protects and what invariants it enforces.

**Step 5 — Wire lifecycle.**
For every task that runs concurrently: identify its scope, its owner, and its cancellation path. Ensure deadlines propagate downward through all blocking calls. Ensure that cancellation cleans up resources rather than abandoning them. Use structured concurrency primitives if your runtime provides them.

**Step 6 — Write the defense.**
Write three to four paragraphs answering: which interleavings are possible for each piece of shared state, which invariants survive all of them, where the serialization bottleneck is and why it is acceptable, and what happens to in-flight work on cancel or crash. If you cannot write any of these paragraphs, go back to the relevant step and work until you can.

---

## Produce the artifact

The concurrency dossier. Fill in every section. Sections you cannot fill in are design gaps.

```
# Concurrency Dossier — [System Name]
# Version: [date]

## 1. Workload Inventory

| Workload | Shape (I/O-bound / CPU-bound) | Concurrency level | Resources held while running |
|---|---|---|---|
| [e.g., HTTP request handler] | I/O-bound | up to N simultaneous | DB connection (pooled), in-memory cache ref |
| [e.g., Image resize job] | CPU-bound | up to core-count | temp disk buffer |
| [e.g., Background sync task] | I/O-bound | 1 at a time (serialized by design) | network socket, write lock on sync state |

## 2. Execution Model per Workload

| Workload | Execution model | Runtime primitive | Rationale |
|---|---|---|---|
| HTTP request handler | Async event loop | async/await on Node.js main thread | Thousands of concurrent I/O waits, no CPU pressure |
| Image resize job | Worker thread pool | worker_threads, pool size = CPU cores | CPU-bound; must not block event loop |
| Background sync task | Single goroutine / single async task | — | Serialized by design; concurrency would require coordination with no benefit |

## 3. Sharing Discipline

| Data / State | Owner | How others access it | Sharing class |
|---|---|---|---|
| Request context | Created per request, passed by value | Read-only copies passed to callers | Immutable |
| Processed image bytes | Produced by worker, consumed by response handler | Transferred via message (ownership transfer) | Message-passed |
| Rate-limiter counter | RateLimiter module | Via RateLimiter.check() / .consume() API only | Shared-behind-lock |
| Config values loaded at startup | Config module | Read-only after init | Immutable |

## 4. Shared Mutable State Inventory

| State | Owner API | Lock / sync primitive | Lock order rank | Invariants enforced |
|---|---|---|---|---|
| Rate-limiter token bucket | RateLimiter | Mutex (or atomic CAS) | 1 | Token count >= 0; never decremented past zero |
| Connection pool free list | ConnectionPool | Mutex | 2 | Free count + in-use count = total pool size |

**Lock ordering rule:** Always acquire lock rank 1 before rank 2. No code path acquires rank 2 then rank 1.

**Lock-free decisions:** [List any atomics used and justify why a lock was not adequate. If none, write "None — all shared state uses mutexes."]

## 5. Lifecycle & Cancellation

**Task ownership tree:**
```
RequestScope
  └── DB query task (deadline: request deadline - 50ms)
  └── Cache lookup task (deadline: request deadline - 10ms)
  └── Image processing task (deadline: request deadline - 200ms)
      └── Worker thread job (cancellation: worker message + abort flag)
```

**Cancellation protocol:** All tasks accept a cancellation context/token. On cancellation, they release held resources (DB connections returned to pool, temp files deleted) and propagate the signal to child tasks. No fire-and-forget tasks in request scope.

**Timeout policy:** Outer request timeout = 5s. Each downstream call receives remaining request budget minus a safety margin. Timeouts always paired with cancellation propagation.

**Structured concurrency:** [Name the library or pattern used. e.g., "trio nurseries", "Go context tree + errgroup", "Node.js AbortController + Promise.race". If none, state the manual equivalent and its risks.]

## 6. Runtime-Specific Notes

**Runtime:** [e.g., Node.js 20, Go 1.22, CPython 3.12, JVM 21]

**Concurrency grain:** [One sentence on what the runtime's scheduler does and what the idiomatic primitives are.]

**Known constraints:** [e.g., "GIL prevents CPU-parallel Python threads — CPU work goes to processes", "Node.js main thread must never block", "Go race detector runs in CI on every commit"]

**Race detector / tooling:** [What concurrency tooling is enabled: Go race detector, ThreadSanitizer, Valgrind Helgrind, etc.]

## 7. Defense

### Possible interleavings
[One paragraph per major piece of shared mutable state. For each: who can read, who can write, can reads and writes overlap, what does a bad interleaving look like, and how does the lock or atomic prevent it. Trace the critical section explicitly.]

Example: "The rate-limiter token bucket is read and decremented by every incoming request handler concurrently. Without synchronization, two handlers could each read the current count as 1, each decide to proceed, each decrement to 0, and we would have allowed two requests when only one token remained. The mutex around check-and-decrement makes that read-modify-write atomic from the perspective of other threads: one handler gets the lock, does both operations, releases; only then can the next handler enter. The invariant token_count >= 0 holds under all interleavings because no thread can observe or act on a stale value."

### Invariants that survive all interleavings
[One paragraph listing the system's key invariants and confirming they hold under the locking and messaging discipline above. Name the mechanism that enforces each one.]

### Serialization bottleneck
[One paragraph naming the heaviest serialized section — the highest-contention lock, the single-owner actor, the one channel everything flows through. State its expected throughput at load and why that is acceptable, or state what would need to change if load grows beyond that point.]

### Behavior on cancel and crash
[One paragraph per major failure mode: request cancellation, worker crash, process crash, network partition if applicable. For each: what is the state of in-flight work, what resources are released or leaked, what cleanup happens, and whether it is safe to retry without a partial-write hazard.]
```

---

## Pitfalls

**Pitfall 1: One concurrency tool for the whole app**
The tell: "We're async all the way down" — and the CPU-intensive background jobs are running on the event loop, blocking requests. Or "We use a thread pool for everything" — and there are ten thousand threads sleeping, waiting on I/O, paying context-switch overhead for work that one async thread could have handled.
Fix: Classify first. The execution model follows the workload classification, not a blanket preference. Most real applications have both I/O-bound and CPU-bound workloads and need at least two execution models. That is not complexity; that is correctness.

**Pitfall 2: Lock-free everywhere is fastest**
The tell: Reach for atomic operations, compare-and-swap loops, and lock-free data structures throughout the codebase in the name of performance, without profiling evidence that locks were the bottleneck.
Fix: Lock-free code is among the hardest code to write correctly. It is subtle in ways that differ across CPU architectures. ABA problems, memory ordering requirements, and the difficulty of reasoning about the state machine under all possible interleavings make it a source of rare, unreproducible bugs. In the overwhelming majority of application-layer code, a well-scoped mutex is fast enough and dramatically easier to reason about. Profile first. Identify whether lock contention is actually the bottleneck. Reach for atomics only for specific, narrow, well-understood cases — reference counting, simple counters, ring-buffer pointers — and only when you can reason fully about the memory model in use.

**Pitfall 3: Fighting the runtime**
The tell: A Python application using a thread pool for CPU-intensive work, confused about why it doesn't scale across cores. A Node.js server doing synchronous file reads inside request handlers. A Go service spawning OS threads manually instead of goroutines.
Fix: Read your runtime's documentation on concurrency before writing concurrent code. Understand what the scheduler provides and what it doesn't. Use the idiomatic primitives. If the runtime doesn't give you what you need — Python threads can't do CPU parallelism; that's a fact, not a bug — use the tool the runtime provides for that case (multiprocessing) rather than fighting the GIL. The grain of the runtime is load-bearing, not cosmetic.

**Pitfall 4: Bolt-on cancellation**
The tell: The whole system is built, working great in demos, and then someone asks "what happens if the client disconnects mid-request?" — and the answer involves careful inspection of every async call in the chain to figure out which ones might be hanging.
Fix: Design cancellation in from the first line of concurrent code. The question "what is this task's cancellation signal?" should be answered before writing the task. The cost of retrofitting cancellation through a deep call stack is roughly proportional to the depth of the stack multiplied by the number of blocking calls in it. The cost of designing it in is near-zero. Structured concurrency primitives exist specifically to make this easy — use them.

**Pitfall 5: It works in the demo**
The tell: "We tested it, there were no issues." The demo ran at five percent of production load, with one user, on a developer machine, with no network latency, and the team concluded the concurrency design was sound.
Fix: Concurrency bugs are rare by definition — they require specific interleavings, which require specific timing, which requires sufficient load. A test that doesn't produce sufficient concurrency is not a test of the concurrency design. Use load testing tools to drive the system at expected and above-expected concurrency levels. Run with race detectors enabled. Write tests that deliberately construct bad interleavings — sleep at critical points, inject delays, force context switches — to surface races before production does. Treat a clean demo as evidence of nothing.

**Pitfall 6: Optimize before classifying I/O vs CPU**
The tell: The first response to any performance complaint is to add more threads, or to convert everything to async, or to add a cache — without first measuring where the time is actually going.
Fix: Profile before optimizing. A slow I/O-bound workload on a synchronous thread pool might need async/await, or might need the database query optimized, or might need the network call batched. A slow CPU-bound workload on a single-threaded event loop needs real parallelism. A slow CPU-bound workload on a thread pool with a GIL needs processes. The correct optimization is only legible after the correct classification. Spend thirty minutes with a profiler before spending three days on an architecture change.

---

## Terms used

- **Workload classification** — The process of categorizing each concurrent unit of work as primarily I/O-bound (waiting on external resources) or CPU-bound (consuming processor cycles for computation), in order to select the appropriate execution model.

- **I/O-bound** — A workload whose execution time is dominated by waiting for input/output operations (network, disk, database). The CPU sits largely idle during the wait. Best served by async / event-loop concurrency, which hides latency by interleaving many waits on a small number of threads.

- **CPU-bound** — A workload whose execution time is dominated by computation. Adding more I/O concurrency does not help; real parallelism across multiple cores or processes is required to reduce wall-clock time.

- **Immutability** — The property of a data value that cannot be modified after creation. Immutable data can be shared freely across threads without synchronization, because no thread can change what others are reading.

- **Message passing** — A communication style in which concurrent units of execution share no memory directly, instead exchanging data by sending and receiving messages or transferring ownership of data. Eliminates the need for locks on the data being passed.

- **Lock ordering** — A global policy that assigns a strict ordering to all locks in a system. Any code that acquires multiple locks must acquire them in the prescribed order, preventing circular-wait and thus deadlock. A stated lock order is a prerequisite for deadlock safety in systems with multiple locks.

- **Lock-free** — A class of concurrent data structure or algorithm that achieves thread-safety without mutual exclusion (no threads ever block waiting for a lock), typically using atomic compare-and-swap operations. Correct lock-free code is significantly harder to write and reason about than equivalent mutex-based code.

- **Runtime / scheduler** — The software layer provided by the language implementation that manages the mapping of language-level concurrent units (goroutines, async tasks, green threads) onto OS threads and CPU cores. The scheduler determines preemption, context switching, and work distribution. The grain of the runtime describes what concurrent primitives it optimizes for.

- **GIL (global interpreter lock)** — A mutex internal to the CPython interpreter that prevents more than one thread from executing Python bytecode at any given time. Makes CPython threads safe for I/O concurrency but ineffective for CPU parallelism, which requires the multiprocessing module.

- **Event loop** — A single-threaded run loop that repeatedly dequeues and executes tasks (callbacks, coroutines) one at a time to completion. Achieves high I/O concurrency by interleaving the wait phases of many tasks without using multiple threads. Found in Node.js, browser JavaScript, and Python's asyncio.

- **Goroutine** — A lightweight, user-space-scheduled concurrent execution unit in Go. Go's runtime multiplexes goroutines onto OS threads, supporting hundreds of thousands of concurrent goroutines with low overhead. Goroutines combined with channels form Go's idiomatic concurrency model.

- **Invariant** — A condition about a system's state that is supposed to hold true at all times (or at well-defined stable points). Concurrency design is partly the task of identifying invariants, enumerating the interleavings that could violate them, and putting synchronization in place to preserve them under all interleavings.

- **Interleaving** — One of the possible orderings of operations from different concurrent threads or tasks. Because the scheduler can switch between threads at almost any point, a program with N threads has a very large number of possible interleavings. Concurrency bugs occur when a specific interleaving produces incorrect state.

- **Bottleneck** — The constraint that limits a system's throughput. In a concurrent system, the bottleneck is typically the most contended serialized section — the lock that the most threads wait for, the single actor that all messages flow through, the database connection pool that caps outstanding queries. Amdahl's Law formalizes how a serialized bottleneck caps maximum speedup regardless of how much concurrency is added elsewhere.

- **Backpressure** — A mechanism by which a slow consumer signals its capacity limit to fast producers, causing them to slow down or block rather than overwhelming the consumer. Backpressure is necessary in any message-passing or actor system where production and consumption rates can diverge.

- **Structured concurrency** — A programming model in which concurrent tasks are spawned inside lexically-scoped blocks (nurseries, task groups, errgroups), and the block does not complete until all tasks within it have finished or been cancelled. Prevents orphaned tasks, ensures cleanup, and makes task lifetime as predictable as function call lifetime.

- **Concurrency** — The property of a program or system in which multiple tasks are in progress at the same time, potentially interleaved on a single processor. Distinct from parallelism, which requires simultaneous execution on multiple processors. Concurrency is about structure; parallelism is about execution.

- **Parallelism** — The simultaneous execution of multiple computations on different CPUs or cores. Requires hardware support (multiple cores or processors) and provides speedup for CPU-bound work. Concurrent programs may or may not execute in parallel depending on the hardware and runtime.

- **Deadlock** — A state in which two or more threads are each waiting for a resource held by the other, so none can proceed. Requires all four Coffman conditions simultaneously (mutual exclusion, hold-and-wait, no preemption, circular wait). Prevented by breaking any one condition — most commonly circular wait via global lock ordering.

- **Cancellation** — The act of signaling a concurrent task that its result is no longer needed and it should stop as soon as safely possible. In cooperative cancellation, the task must check for the cancellation signal at regular intervals and clean up before stopping. Cancellation that does not propagate to child tasks or release held resources is incomplete.

- **Timeout** — A deadline after which a waiting operation is abandoned. A timeout that only affects the caller without propagating a cancellation signal to the downstream operation is a latency fix for the caller but does not free downstream resources. Honest timeouts pair with cancellation propagation.

---

## Going deeper

**Read:**
The natural next layer above a single-process concurrency model is the distributed system — multiple processes communicating over a network, where the concurrency problems from this guide resurface with added complications: network partitions, message loss, partial failures, and the CAP theorem. The concepts you have built here — message passing, invariants, backpressure, structured cancellation, lifecycle design — map directly onto distributed systems design, with channels becoming network connections and actors becoming services. Any serious treatment of distributed systems (starting with the literature on consensus algorithms and distributed transactions) will be legible once this rung is solid.

**Practice:**
Take a real concurrent system you own or can read — a backend service, a job queue, a CLI tool with parallel steps — and write a concurrency dossier for it using the template above. The exercise of filling in the defense section (interleavings, invariants, bottleneck, cancel/crash behavior) will surface design gaps faster than any amount of code review. If you cannot fill in a section, that is not a gap in the template — it is a gap in the design.

**Bridge — the browser and the network as concrete arenas:**
Two immediate concrete arenas for these ideas await beyond this guide. The browser applies this entire model inside a very constrained runtime: one main thread (the event loop), Web Workers for real CPU parallelism, SharedArrayBuffer and Atomics for the narrow case of shared memory between workers, and the Channel Messaging API for safe ownership transfer. Every rung of this guide has a direct browser analogue. The network layer takes the actor model from Rung 8 and scales it to services communicating over HTTP or message queues — with backpressure becoming rate limiting and queue depth, and structured concurrency becoming distributed sagas and outbox patterns. Both arenas are the next guide in the corpus.

**Close the thread:**
You have climbed from "concurrency is not parallelism" at Rung 1 to composing a defensible, auditable, end-to-end concurrency model at Rung 10. The through-line has been consistent: every rung added a tool (event loops, locks, channels, structured scopes) and immediately showed you how that tool fails without the discipline to use it correctly. The master skill is not knowing all the tools. It is knowing which tool each workload calls for, saying out loud which interleavings are possible, and building a system you can reason about honestly — even the bug you haven't seen yet.
