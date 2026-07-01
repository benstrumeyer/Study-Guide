# Concurrency & Parallelism — Reasoning About Things Happening at Once — Dictionary

Every term used across the ten-rung ladder, defined in plain English — look something up here when a lesson uses it and you want the precise meaning without hunting through prose.

---

- **Actor**: An independent unit of computation with private state and a mailbox. Actors never share memory directly; they communicate only by sending messages, so the only way to change an actor's state is to send it a message that it processes in its own time.

- **Actor model**: A concurrency model where the actor is the fundamental primitive. Each actor runs independently, holds its own state, and interacts with the world exclusively through asynchronous message passing, eliminating shared-memory races by design.

- **Address space**: The range of memory locations a process can legally read and write. Each process gets its own isolated address space from the operating system, so a crash or memory corruption in one process cannot corrupt another's memory.

- **Amdahl's law**: A formula that bounds the maximum speedup you can get from adding more parallel workers to a program. If a fraction of the program must run serially, that serial fraction becomes the ceiling — adding infinite cores still cannot speed up that part, so the returns from parallelism diminish quickly as the serial portion grows.

- **Async/await**: Syntax sugar over promises or futures that lets you write asynchronous code in a style that looks sequential. `await` pauses the current logical task and yields control back to the event loop or scheduler until the awaited operation completes; no thread is blocked while waiting.

- **Asynchronous**: Describes an operation whose completion is decoupled from the call that started it. The caller does not wait at the call site; instead it registers some continuation (callback, promise, await) to run when the result arrives.

- **Atomic operation**: An operation the hardware or runtime guarantees completes entirely or not at all, with no visible intermediate state to any other thread. A hardware compare-and-swap is the canonical example — it reads, compares, and conditionally writes in one uninterruptible step.

- **Atomicity**: The property that a sequence of operations appears to the rest of the system as a single, instantaneous step. Without atomicity, other threads can observe partial results mid-operation.

- **Backpressure**: A mechanism that slows a producer when a consumer cannot keep up. In channel-based systems, a full bounded buffer causes the sender to block or receive an error, preventing unbounded queue growth and out-of-memory crashes.

- **Blocking**: A call that causes the calling thread to stop executing and wait until the operation finishes. While a thread is blocked it consumes its OS thread but does no useful work, which is why blocking I/O is expensive in high-concurrency systems.

- **Bottleneck**: The single resource or code path that limits the throughput or latency of the whole system. In concurrency, a heavily-contended lock or a single-threaded event loop that does CPU work is a common bottleneck.

- **Bounded buffer**: A channel or queue with a fixed maximum capacity. When full, senders must wait (or fail), providing natural backpressure; when empty, receivers must wait, preventing spin-loops.

- **Callback**: A function you pass to an asynchronous operation so the runtime can call it back when the operation completes. Callbacks predate async/await and can nest deeply ("callback hell") when many async steps chain together.

- **Cancellation**: Requesting that a running task stop before it finishes naturally. Cancellation must be cooperative — the task checks for a cancellation signal at safe points and exits cleanly rather than being killed mid-operation.

- **Cancellation token**: A lightweight object passed into a task that carries a "cancel was requested" signal. The task periodically checks the token and returns or throws when it is set, allowing clean teardown without external preemption.

- **Channel**: A typed conduit through which goroutines or tasks send and receive values. Channels enforce ordering and can be bounded or unbounded; they are the primary communication primitive in CSP-style concurrency.

- **Check-then-act**: A pattern where code reads a condition and then acts on it, assuming the condition is still true. Without synchronization, another thread can change the condition between the check and the act, producing a classic race condition.

- **Circular wait**: One of the four Coffman conditions for deadlock. Thread A holds a resource Thread B needs, Thread B holds a resource Thread A needs, forming a cycle — nobody can proceed and nobody will release what they hold.

- **Cleanup / unwind**: The work a task must do when it is cancelled or encounters an error: releasing locks, closing file handles, rolling back partial state. Structured concurrency makes this mandatory and automatic at scope exit.

- **Coffman conditions**: The four necessary and sufficient conditions for deadlock, named after Edward Coffman: mutual exclusion, hold-and-wait, no preemption, and circular wait. Breaking any one of them prevents deadlock.

- **Concurrency**: The property of a program that has multiple tasks in progress at the same time, even if they are interleaved on a single core rather than running simultaneously. Concurrency is about structure and design — how work is decomposed — not about how many processors execute it.

- **Condition variable**: A synchronization primitive used alongside a mutex to let threads wait until a specific condition becomes true. A thread locks the mutex, checks the condition, and if not satisfied calls wait — which atomically releases the mutex and sleeps until another thread signals that the condition may have changed.

- **Contention**: Competition between threads or tasks for the same shared resource, typically a lock or a CPU core. High contention means threads spend time waiting rather than working, degrading both throughput and latency.

- **Context (cancellation)**: A structured object, common in languages like Go, that carries a deadline, a cancellation signal, and request-scoped values. Passing context through the call chain lets the entire tree of work be cancelled from the root.

- **Context switch**: The OS operation of saving one thread's CPU state and restoring another's so a different thread can run. Context switches are not free — they cost cache evictions, register saves, and kernel mode transitions, so many short-lived threads can spend more time switching than working.

- **Cooperative cancellation**: A cancellation model where the running task voluntarily checks for a stop signal and exits at a safe point, rather than being forcibly killed. This ensures locks are released and invariants are preserved on exit.

- **Cooperative scheduling**: A scheduling model where tasks yield control voluntarily, usually at explicit await or yield points. No task can be interrupted mid-step; if a task never yields, it starves all others.

- **Core**: A physical or virtual CPU execution unit capable of running one hardware thread at a time. True parallelism requires multiple cores; a single core can only interleave, not simultaneously execute.

- **CPU-bound**: Describes work whose performance is limited by computation speed rather than I/O wait time. CPU-bound tasks benefit from real parallelism across multiple cores but are not helped by adding more async concurrency on a single thread.

- **Critical section**: A region of code that accesses shared mutable state and must not be executed by more than one thread at a time. Protecting critical sections with a mutex or other primitive is the standard way to prevent data races.

- **CSP (Communicating Sequential Processes)**: A formal model of concurrency, due to Tony Hoare, where independent processes communicate only by passing messages through channels. Go's goroutines and channels are the most widely known implementation.

- **Data race**: A specific, low-level bug where two threads access the same memory location concurrently, at least one access is a write, and there is no synchronization between them. The result is undefined behavior — any value may be read and memory may be corrupted.

- **Deadline**: A fixed point in time by which an operation must complete. If the operation is not done by the deadline, it is cancelled, even if progress was being made. Deadlines are stricter than timeouts and are absolute rather than relative.

- **Deadlock**: A state where two or more threads are each waiting for a resource held by another, so none can proceed. Deadlock is permanent unless externally broken — the program hangs forever.

- **Event loop**: A single-threaded loop that continuously picks the next ready task from a queue and runs it to completion before picking the next. It achieves concurrency through interleaving without any thread switching.

- **Fan-out**: Starting multiple concurrent tasks from a single point to do work in parallel and then collecting their results. Fan-out requires careful cancellation design — if any child fails, the parent must cancel the rest and not leak them.

- **Fire-and-forget**: Launching a concurrent task with no handle to observe its result, await its completion, or cancel it. This is usually a mistake — errors are silently lost and tasks can outlive their intended scope.

- **GIL (global interpreter lock)**: A mutex in CPython (and some other runtimes) that prevents more than one thread from executing Python bytecode at a time. The GIL makes CPU-bound Python threads effectively serial regardless of core count, while I/O-bound threads still benefit from concurrency because they release the GIL while waiting.

- **Goroutine**: A lightweight, user-space thread managed by the Go runtime. Goroutines are much cheaper than OS threads — you can create hundreds of thousands — and communicate via channels following the CSP model.

- **Green thread**: A thread managed entirely by a language runtime or library rather than the OS kernel. Green threads are cheaper to create and context-switch than OS threads but do not map one-to-one to cores unless the runtime explicitly multiplexes them.

- **Heisenbug**: A bug that disappears or changes behavior when you try to observe or debug it. Data races are classic heisenbugs — adding print statements or running under a debugger changes timing enough to hide the bad interleaving.

- **Hold-and-wait**: One of the four Coffman conditions. A thread holds at least one resource while waiting to acquire additional resources held by other threads. Breaking this condition (by requiring all locks to be acquired at once) prevents many deadlocks.

- **IPC (inter-process communication)**: Mechanisms for separate processes to exchange data, including pipes, sockets, shared memory segments, and message queues. IPC is slower than intra-process communication because data must cross process boundaries, often through the kernel.

- **Immutability**: The property of a value that cannot be changed after it is created. Immutable data can be freely shared across threads with no synchronization, because there is nothing to race over.

- **Invariant**: A condition about program state that must always be true at well-defined points — for example, "the queue length always equals the number of items inserted minus the number removed." Concurrent programs are correct when every execution path preserves invariants.

- **Interleaving**: One possible ordering in which steps from multiple concurrent tasks can be mixed. If two tasks each have three steps, there are many valid interleavings; a race condition means at least one of those interleavings produces a wrong result.

- **I/O-bound**: Describes work whose performance is limited by waiting for input/output — network, disk, user input — rather than by CPU speed. I/O-bound tasks benefit enormously from async concurrency because the CPU is free to do other work during the wait.

- **Latency**: The elapsed time from when a request starts to when it completes, as experienced by one caller. Latency measures individual responsiveness; it is distinct from throughput.

- **Latency hiding**: The technique of doing useful work while waiting for a slow operation to complete, so the wait does not contribute directly to perceived latency. Async I/O hides latency by running other tasks on the same thread while one task waits for a response.

- **Livelock**: A situation where two or more threads continuously change state in response to each other but make no overall progress. Unlike deadlock, the threads are not blocked — they are actively running and retrying — but they are stuck in a loop of mutual yielding.

- **Lock**: A general term for any mechanism that grants exclusive (or controlled) access to a shared resource. Acquiring a lock before entering a critical section and releasing it on exit is the fundamental pattern for mutual exclusion.

- **Lock ordering**: A convention that all code acquiring multiple locks always acquires them in the same global order. Consistent lock ordering prevents circular wait and is the simplest reliable way to prevent deadlock.

- **Lock-free**: Describes algorithms that guarantee system-wide progress even if individual threads are delayed. Lock-free structures use atomic hardware operations rather than mutexes, so no thread can be blocked waiting for another to release a lock.

- **Lost update**: A race condition where two threads each read a value, compute an update independently, and write back — causing one write to overwrite the other. The canonical example is two threads incrementing a counter simultaneously and the counter ending up one higher instead of two.

- **Macrotask**: In browser/Node event loops, a unit of work scheduled on the main task queue — a timer callback, I/O callback, or script execution. Between macrotasks the engine processes all pending microtasks.

- **Mailbox**: The queue where messages sent to an actor wait to be processed. The actor processes messages one at a time from its mailbox, so its internal state is always modified sequentially even though senders are concurrent.

- **Memory visibility**: Whether a write made by one thread is guaranteed to be seen by another thread reading the same location. Without synchronization primitives that enforce memory ordering, CPUs and compilers may reorder instructions so that a write in one thread is not yet visible elsewhere.

- **Message passing**: A concurrency strategy where tasks communicate by sending discrete messages rather than sharing memory. The sender and receiver are decoupled; there is no shared mutable data to race over.

- **Microtask**: A unit of work with higher priority than macrotasks in browser/Node event loops — promises resolved with `.then`, `queueMicrotask`, and similar. All microtasks are drained before the next macrotask runs, so they cannot be interleaved by other I/O callbacks.

- **Mutex**: Short for "mutual exclusion lock." A mutex allows only one thread at a time to enter the critical section it guards. Any other thread that tries to lock it while it is held blocks until the current holder releases it.

- **Mutual exclusion**: The guarantee that only one thread executes a particular critical section at any instant. Mutual exclusion is one of the Coffman conditions and the core purpose of a mutex.

- **Mutable state**: Data that can be changed after it is created. Mutable state shared across threads is the root cause of data races; the fix is either synchronization or restructuring to avoid sharing.

- **No preemption**: One of the Coffman conditions for deadlock. A held resource cannot be forcibly taken away from its holder — the holder must release it voluntarily. This is usually a design constraint, not a bug, but it contributes to deadlock when combined with the other conditions.

- **Non-blocking**: Describes a call that returns immediately rather than waiting for a result. The caller gets a handle (future, promise, callback registration) and continues; completion is signaled later.

- **Non-determinism**: The property that running the same program with the same inputs can produce different results on different runs. Concurrency introduces non-determinism through unpredictable task scheduling; bad interleavings may appear rarely and only under load.

- **Orphaned task**: A background task that continues running after its parent scope has exited, with no owner able to cancel it, await it, or observe its errors. Structured concurrency prevents orphaned tasks by tying task lifetime to lexical scope.

- **Ownership**: The principle that one entity — a thread, a scope, a variable — is responsible for a resource's lifetime and cleanup. Languages like Rust enforce ownership statically to prevent data races; in other languages ownership is a design convention.

- **Parallelism**: Actual simultaneous execution of multiple tasks on multiple CPU cores at the same physical instant. Parallelism requires hardware (multiple cores); it is about execution speed, not program structure.

- **Preemption**: The OS or runtime forcibly suspending a running thread mid-execution to give the CPU to another thread. Preemptive scheduling ensures no single thread can hog the CPU, but it means any instruction sequence can be interrupted.

- **Preemptive scheduling**: A scheduling model where the OS or runtime can interrupt a running task at any time and switch to another. Most OS thread schedulers are preemptive, which makes shared-memory races possible because interruption can happen between any two instructions.

- **Priority inversion**: A scenario where a high-priority thread is blocked waiting for a lock held by a low-priority thread, while medium-priority threads keep running and prevent the low-priority holder from ever finishing. The high-priority thread effectively runs at the lowest priority.

- **Process**: An OS-level unit of execution with its own isolated address space, file descriptors, and resources. Processes are heavier than threads to create and communicate between, but isolation means one process cannot corrupt another's memory.

- **Promise**: An object representing the eventual result of an asynchronous operation. A promise can be pending, fulfilled with a value, or rejected with an error; you attach callbacks or use `await` to consume the result when it arrives.

- **Propagation**: In cancellation contexts, the forwarding of a cancellation signal from a parent task to all its children. Structured concurrency makes propagation automatic — when a scope is cancelled, every task inside it receives the signal.

- **Race condition**: Any bug where the correctness of the outcome depends on the specific interleaving of operations across threads or tasks. Data races are one kind of race condition, but race conditions also arise in higher-level logic — such as check-then-act — even without low-level memory races.

- **Read/write lock**: A lock that distinguishes between readers and writers. Many readers can hold the lock simultaneously (since reads do not conflict), but a writer requires exclusive access. Read/write locks improve throughput for read-heavy workloads.

- **Reentrant lock**: A mutex that can be locked multiple times by the same thread without deadlocking itself. Each lock must be paired with an unlock; the mutex is only fully released when the outermost unlock is called.

- **Rendezvous**: A synchronization point where both the sender and receiver of a channel must be ready before the transfer happens. Unbuffered channels in Go implement rendezvous — the goroutine that sends and the goroutine that receives both block until they meet.

- **Run-to-completion**: The guarantee in cooperative/event-loop systems that once a task begins executing, it runs until it explicitly yields or finishes — it cannot be interrupted mid-step by the scheduler. This makes reasoning about shared state easier within a single task.

- **Runtime / scheduler**: The software layer — part of the language runtime, OS kernel, or both — that decides which task or thread runs next on which core and when. The scheduler's decisions are the source of non-deterministic interleaving.

- **Scope (nursery)**: In structured concurrency, a lexical block that owns a set of child tasks. The scope does not close until all child tasks have finished or been cancelled, ensuring no task outlives the code that created it.

- **Select**: A language construct (prominent in Go) that waits on multiple channel operations simultaneously and proceeds with whichever becomes ready first. Select is the CSP equivalent of an event demultiplexer.

- **Semaphore**: A synchronization primitive holding an integer count. Incrementing (posting) releases a waiting thread; decrementing (waiting) blocks if the count is zero. A semaphore with a count of one behaves like a mutex; higher counts allow controlled concurrency — for example, limiting a thread pool to at most N concurrent database connections.

- **Sequential execution**: Running tasks one after another, each completing before the next starts. Sequential execution is the simplest model to reason about but leaves the CPU idle during any waits.

- **Serialization (of data)**: Converting structured in-memory data into a format suitable for transmission or storage — JSON, protobuf, MessagePack, etc. In concurrent systems, data must often be serialized to cross process or machine boundaries.

- **Serialization (of execution)**: Forcing concurrent operations to run one at a time. Locks serialize execution within a critical section; too much serialization reverses the gains of parallelism, as Amdahl's law formalizes.

- **Sharding**: Dividing a data structure or workload into independent partitions, each owned by a separate thread or process. Sharding reduces lock contention by ensuring most accesses touch a different shard from other threads, so threads rarely compete for the same lock.

- **Shared state**: Memory or data structures that more than one thread or task can read or write. Shared mutable state requires synchronization; shared immutable state is safe without it.

- **Spurious wakeup**: A condition where a thread waiting on a condition variable wakes up even though no thread explicitly signaled it. Correct usage of condition variables always re-checks the condition in a loop after waking, to handle spurious wakeups safely.

- **Starvation**: A liveness failure where one or more threads perpetually fail to make progress because other threads always win access to shared resources. Unlike deadlock, starved threads are not blocked by each other — they are consistently losing scheduling or lock competitions.

- **Structured concurrency**: A discipline that binds the lifetime of concurrent tasks to lexical scope, just as structured programming bound control flow to blocks. Tasks cannot outlive the scope that spawned them; cancellation and error propagation flow automatically from parent to child.

- **Supervision**: In the actor model, a strategy where a parent actor monitors its child actors and decides how to respond when one crashes — restart it, restart all siblings, or escalate the failure. Supervision trees make fault-tolerance a structural property of the system.

- **Synchronous**: Describes a call that blocks until the result is ready before returning to the caller. Synchronous code is easy to read and reason about but wastes the calling thread during any wait.

- **Task**: A logical unit of work that can be scheduled and run concurrently with other tasks. Depending on the runtime, a task may map to an OS thread, a green thread, a coroutine, or simply a callback in an event loop.

- **Thread**: The smallest OS-level unit of execution within a process. Threads within the same process share the same address space, which makes sharing data cheap but introduces the possibility of data races.

- **Thread pool**: A fixed collection of worker threads that pull tasks from a shared queue. Using a pool avoids the overhead of creating and destroying threads per task and bounds the number of threads to a sensible ceiling.

- **Throughput**: The number of tasks or requests a system completes per unit of time. Throughput is a population metric — how much total work gets done — distinct from latency, which measures how fast one request completes.

- **Timeout**: A maximum duration allowed for an operation to complete. If the operation does not finish within the duration, it is cancelled or an error is returned. Timeouts are only effective if the underlying operation actually checks for and honors the cancellation.

- **Try-lock**: A non-blocking lock acquisition attempt that returns immediately with a failure indicator if the lock is already held. Try-lock can be used to avoid deadlock by having a thread back off and release already-held locks when it cannot acquire the next one.

- **Unbounded buffer**: A channel or queue with no capacity limit. Unbounded buffers never block the sender, but they can grow without limit when the producer is faster than the consumer, eventually exhausting memory.

- **User-space scheduling**: Managing thread or task switching inside the application process rather than relying on the OS kernel. User-space schedulers (green threads, goroutines, async runtimes) have lower context-switch cost but must cooperate with the OS for blocking syscalls.

- **Wait**: A deliberate pause in execution until some condition is met — a lock becomes available, a channel has data, a timer fires, or an I/O operation completes. How a wait is implemented (blocking the OS thread vs. yielding in an event loop) determines its cost.

- **Web worker**: A browser API for running JavaScript in a separate OS thread with its own event loop and no shared DOM access. Web workers communicate with the main thread only via message passing, preventing shared-memory races.

- **Worker**: A general term for any thread, process, or task unit dedicated to pulling work from a queue and executing it. Worker pools balance load across available cores.

- **Worker thread**: In Node.js, a thread with its own V8 instance and event loop that can run CPU-bound JavaScript in parallel with the main thread. Worker threads share no JavaScript heap by default and communicate via message passing or SharedArrayBuffer.

- **Workload classification**: The discipline of categorizing work as I/O-bound, CPU-bound, or mixed before choosing a concurrency strategy. I/O-bound work suits async event loops or lightweight threads; CPU-bound work requires real OS threads or processes mapped to multiple cores.

- **Yield**: An explicit signal from a running task that it is willing to pause and let the scheduler run something else. In cooperative runtimes, yield is how a task voluntarily gives up the CPU; in async code, awaiting an incomplete operation implicitly yields.
