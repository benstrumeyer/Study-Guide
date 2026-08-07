# Concurrency & Parallelism — Reasoning About Things Happening at Once

Concurrency is the discipline of reasoning correctly about a program in which more than one thing is "in progress" at once. It sounds like a narrow technical topic, but it's really the study of where every comfortable assumption of one-thing-at-a-time programming quietly breaks — the assumption that reads and writes are atomic, that order is what you wrote in the source file, that "it worked when I ran it" means "it works." The moment two things can genuinely overlap in time, all of that stops being guaranteed, and the resulting bugs are the ones that pass every test, ship, run fine for months, and then corrupt data at 3 a.m. under a load nobody reproduced on purpose.

By the end of this lesson you'll be able to: tell concurrency and parallelism apart and pick the right tool for each; explain why most programs spend their lives waiting and what that implies; trace a JavaScript-style event loop by hand; choose between threads, processes, and workers for a given workload; see races in shared mutable state and name them precisely; use locks, atomics, and their finer-grained cousins correctly and know their costs; recognize and prevent deadlock, livelock, and starvation; design systems around message passing instead of shared memory; treat cancellation and task lifetime as first-class design concerns; and finally, compose all of this into one coherent, defensible concurrency strategy for a real system.

**How to use this lesson.** The ten levels build on each other — vocabulary and hard-won truths from one level are assumed at the next, so read them in order the first time. After that, treat it as a reference: ask questions out loud as you go, and use the "Prove it" line at the end of each level as a mini design challenge you could actually attempt.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Distinguish concurrency (structure) from parallelism (execution) |
| 2 | Beginner | Explain why concurrency exists: latency hiding vs. throughput |
| 3 | Novice | Trace a single-threaded event loop and its macrotask/microtask ordering |
| 4 | Novice | Choose threads vs. processes vs. workers for a workload |
| 5 | Intermediate | See races in shared mutable state; distinguish data race from race condition |
| 6 | Intermediate | Use mutexes, rwlocks, semaphores, condition variables, and atomics correctly |
| 7 | Advanced | Diagnose and prevent deadlock, livelock, and starvation |
| 8 | Advanced | Design with message passing — actors and CSP — instead of shared memory |
| 9 | Expert | Treat cancellation, timeouts, and task lifetime as first-class design |
| 10 | Master | Compose a whole system's concurrency strategy and defend it under questioning |

---

## Level 1 — Concurrency Is Not Parallelism

**Capability:** State the difference cleanly, with real examples of each, and stop treating the two words as synonyms.

**Cluster:** Concurrency as structure vs. parallelism as execution; the four-quadrant grid (concurrent-not-parallel, parallel-not-concurrent, both, neither); the single-core reality; why the goals differ.

**Teaching.** Picture a lone barista on a busy morning: she takes an order, starts the espresso, turns to the next customer while it pulls, comes back to steam milk, and so on — many drinks are *in progress* at once, but at any instant her two hands are doing exactly one thing. That interleaving is **concurrency**: a property of *structure*, of how work is decomposed into independently-progressing tasks that overlap in time. It says nothing about hardware. Now hire a second barista — two people physically making two drinks at the same literal instant. That's **parallelism**: a property of *execution*, requiring multiple physical cores (or people) doing work at the same instant.

The two axes are orthogonal, which gives four real combinations. A single-threaded JavaScript event loop juggling a fetch, a timer, and a click handler is concurrent but not parallel — only one instruction executes at any nanosecond, no matter how much interleaving happens. Splitting an array into four chunks and summing each on its own core with zero interleaving is parallel with almost no interesting concurrent *structure*. A multi-core web server running a thread pool where each thread also does async I/O is both. A script that reads a file, processes it top to bottom, and exits is neither — pure sequential execution.

The single-core reality drives this home: on one core, you can have concurrency (fast switching creates the illusion of simultaneity) but you can *never* have parallelism, because physics only allows one instruction at a time on that core. This has a sharp corollary: in a runtime that serializes execution across threads (a Global Interpreter Lock, met properly in Level 4), adding threads gives you concurrent structure — useful for hiding I/O waits — but not CPU parallelism, because the runtime never actually lets two threads run bytecode simultaneously.

Why keep the two ideas separate at all? Because they answer different questions and are fixed by different tools. Concurrency answers "how do I keep making progress when many tasks are mostly waiting?" — solved by better structure, often on a single thread. Parallelism answers "how do I finish a large computation faster using idle cores?" — solved only by more cores actually executing at once. Reaching for parallelism on a latency problem does nothing (the database still takes 15ms no matter how many threads you spin up), and reaching for concurrency structure on a pure CPU-bound throughput problem gives you switching machinery without adding processing power. Both axes are spectrums, not binaries — degree of parallelism is measured in cores actually available, and richness of concurrent structure ranges from zero (sequential) to dozens of interacting tasks; more structure is not automatically better, since it adds coordination overhead you must justify.

**Prove it:** Write a half-page note naming one concurrent-but-not-parallel system and one parallel system you've used, the goal each serves, and end with a one-sentence definition of each word that never uses the other word.

---

## Level 2 — Blocking, Non-Blocking, and Why We Bother

**Capability:** Explain the actual motivation for concurrency — most programs are mostly waiting — and distinguish the two genuinely different reasons to reach for it.

**Cluster:** Blocking vs. non-blocking; synchronous vs. asynchronous as the API-level vocabulary; I/O-bound vs. CPU-bound classification; latency hiding vs. throughput as distinct goals; the spectrum between the two.

**Teaching.** Before any machinery, understand the *why*. The overwhelming majority of real programs spend the overwhelming majority of their time not computing but **waiting** — for a disk, a network round trip, a database query, a human. A thread sitting **blocked** on such a wait is a resource doing nothing: it still occupies memory, a scheduler slot, and contributes zero work until the result lands. A **non-blocking** call instead registers the wait somewhere and returns immediately, letting the caller do something else while the result arrives later through a callback, promise, or notification. Crucially, non-blocking does not make the underlying operation faster — the network round-trip still takes as long as it takes. What it buys is *overlap*: fire ten requests and process responses as they land, collapsing total wall-clock time from the sum of ten latencies toward the maximum of them.

**Synchronous** and **asynchronous** are the API-level names for this same split — a synchronous call doesn't return until the result is ready; an asynchronous one returns a handle representing the eventual result. They roughly correspond to blocking/non-blocking, though `async`/`await` syntax (met properly in Level 3) is really synchronous-*looking* code layered over non-blocking machinery.

Before picking any tool, classify the work. **I/O-bound** tasks spend most of their time waiting on external systems — network, disk, database, user input — with the CPU mostly idle; the bottleneck is the external system's latency, not your processor. **CPU-bound** tasks spend most of their time actually computing, with the CPU fully occupied; the bottleneck is raw computational throughput. Most real systems mix both, and the classification is about where the *dominant* cost sits, not a hard binary.

This classification determines your goal, and here is the load-bearing distinction of the entire discipline: **latency hiding**, for I/O-bound work, means overlapping many waits on a single thread so total time collapses toward the slowest individual wait — a single event loop can manage thousands of in-flight I/O operations because none of them are actually consuming CPU at any moment. **Throughput**, for CPU-bound work, means genuinely spreading fixed computation across more cores so wall-clock time drops — there's no idle time to reclaim here, so you need real parallel execution. "Make it faster" and "keep it responsive" are different requests that pull toward different tools, and conflating them is the classic beginner mistake: throwing threads at an I/O-bound bottleneck mostly adds overhead (each thread just blocks on I/O anyway), while wrapping CPU-bound work in `async`/`await` does nothing for computation speed and may even hurt by running expensive work inside a scheduler built for short interleaved tasks.

**Prove it:** Produce a two-column table — three I/O-bound tasks, three CPU-bound tasks — and for each, state whether it wants latency-hiding concurrency or true parallelism, and why.

---

## Level 3 — The Event Loop and Cooperative Concurrency

**Capability:** Explain and trace how a single thread achieves concurrency with zero parallelism, and predict execution order in mixed sync/async code.

**Cluster:** The event loop cycle; run-to-completion; cooperative vs. preemptive scheduling; macrotasks vs. microtasks and their strict drain-order rule; why `async`/`await` creates no thread; why a no-yield CPU loop freezes everything.

**Teaching.** A single thread can fake doing many things at once through the **event loop**: a queue of tasks, from which the runtime pulls one, runs it *to completion*, drains a higher-priority **microtask** queue, does housekeeping, and pulls the next task. The defining property is **run-to-completion**: once a task starts, nothing interrupts it — the loop regains control only when the code *voluntarily yields*, which in practice means hitting `await`, returning, or scheduling a callback. This is **cooperative scheduling**: tasks must be polite, because the scheduler cannot force them aside. Contrast this with **preemptive scheduling** — what OS thread schedulers do — where a hardware timer can suspend any thread mid-instruction at any time; that gives fair sharing automatically but is exactly why threads need locks (any two instructions from different threads can interleave). The event loop's cooperative, run-to-completion guarantee is why you never need a mutex inside a single-threaded async program — two callbacks literally cannot run simultaneously.

The single most common source of "why did that print in that order?" confusion is the split between two queues. **Macrotasks** are the main items in the task queue — the initial script, `setTimeout` callbacks, I/O completions, UI events — and exactly one runs per loop iteration. **Microtasks** — Promise `.then` continuations, `queueMicrotask`, async continuations — sit in a separate, higher-priority queue that is *drained completely* after every macrotask, before the next macrotask starts, and critically: if a microtask enqueues another microtask, that one *also* runs in the same drain, before any macrotask gets a turn. This is why `Promise.resolve().then(fn)` consistently beats `setTimeout(fn, 0)` even though both look "immediate."

The most important myth to kill: `async`/`await` creates no thread. `await someCall()` does two things — it hands the wait off to the runtime's I/O machinery (which may use OS threads internally, but that's the runtime's private business), and it suspends the function, registering a microtask continuation for when the result arrives. While the network is in flight, your function is *not running*; the event loop is free to run other tasks. This is why ten thousand concurrent `fetch` calls can be in flight on a single thread — the thread isn't waiting for any of them, the network adapter is. But the code *between* `await` points runs synchronously to completion exactly like any other code: a billion-iteration loop with no `await` inside it blocks the entire loop for its full duration no matter how many `async` keywords surround it, because `async` without `await` provides zero cooperative behavior on its own.

To predict output order mechanically: mark every `await` as a yield point (everything between two yield points runs atomically); label each scheduled callback as macrotask or microtask; simulate the loop on paper — run the current macrotask to its first yield or end, drain microtasks fully, pick the next macrotask; then compare against reality and reconcile any surprise against the specific rule you misapplied.

**Prove it:** Write a ~15-line program mixing synchronous logs, a `setTimeout(…, 0)`, and a resolved `Promise.then`. Predict the exact output order before running it, then reconcile any difference in two sentences.

---

## Level 4 — Threads, Processes, and Workers

**Capability:** Distinguish the units of concurrent execution and map a workload to the right one using sharing, safety, and cost.

**Cluster:** Threads share an address space; processes isolate memory; workers as a disciplined middle ground; context switching and its cost; the thread pool as the fix for "one thread per request"; the GIL and what it does and doesn't prevent; green threads / user-space scheduling as a preview.

**Teaching.** When you need real parallelism, or just real isolation, you choose among units of execution that trade *sharing* against *safety*. **Threads** live inside one process and share its entire **address space** — the heap, globals, and code segment — so creating one is cheap (just a new stack) and communication is as easy as reading a shared variable. That ease is exactly the danger: the moment two threads touch the same mutable memory, a data race becomes possible (Level 5). **Processes** get a fully isolated address space from the OS: nothing is shared by accident, a crash in one can't corrupt another, but communication now costs **serialization** into bytes, transmission across an **IPC** channel (pipe, socket, shared-memory segment), and deserialization on the other end — real overhead that's negligible for occasional messages and dominant for tight high-throughput loops. **Workers** (web workers, Node worker threads) sit deliberately in the middle: often backed by a real OS thread, but the programming model enforces message-passing only — you `postMessage`, you never reach into the other side's memory. The runtime removes the shared-memory footgun by policy, and data sent is typically copied, not shared.

Two costs shape every choice here. A **context switch** — the OS saving one thread's register state and loading another's — is not free; it costs direct switching time plus, often larger, a cache-miss penalty as the new thread's data has been evicted from cache. Spawning ten thousand OS threads (each carrying a multi-megabyte stack by default) exhausts memory and buries the scheduler in switching overhead disproportionate to actual work — the standard fix is a **thread pool**, a fixed, bounded set of threads pulling tasks from a queue.

Second, some runtimes have a **GIL** (global interpreter lock) — CPython's is the most famous — a single process-wide mutex that lets only one thread execute bytecode at a time. This sounds catastrophic but is nuanced: I/O operations release the GIL, so Python threads genuinely interleave and hide latency for I/O-bound work; but CPU-bound work gets *no* benefit from threading under a GIL, because the threads time-share the single lock rather than actually computing in parallel. The escape hatch for CPU parallelism under a GIL is **processes** (e.g., `multiprocessing`), each with its own interpreter and its own GIL. Languages without a GIL (Go, Java, Rust, C/C++) let threads achieve genuine CPU parallelism directly.

Finally, a preview worth flagging now: **green threads** (user-space threads, fibers, coroutines) are scheduled entirely by the language runtime rather than the OS kernel, avoiding kernel-mode context switches and supporting far higher counts. Go's **goroutines** are the best-known example — hundreds of thousands can coexist cheaply, multiplexed by the Go runtime onto a small pool of OS threads. This spectrum from heavyweight OS threads down to lightweight coroutines matters because "thread" is not one monolithic concept, and the runtime's choice of abstraction shapes what scales.

Mapping workload to unit: tight numeric parallelism needing shared arrays wants real threads; work needing isolation, or that must dodge a GIL, wants processes; keeping something responsive while offloading work without touching shared memory wants a worker.

**Prove it:** Build a decision table for three workloads — parallel matrix math, isolating an untrusted plugin, keeping a UI responsive during a big parse — picking thread/process/worker for each with a one-sentence justification using sharing, safety, and cost.

---

## Level 5 — Shared State and the Race Condition

**Capability:** See races in concurrent code, and precisely distinguish a data race from the broader race condition.

**Cluster:** `count++` as three non-atomic steps; the lost update; data race (formal definition) vs. race condition (broader); atomicity; critical section; non-determinism and heisenbugs; memory visibility as a teaser.

**Teaching.** The instant two threads share mutable memory, the ground shifts, because operations you *think* are single steps aren't. `count++` compiles to roughly three machine operations — **read** the current value into a register, **add** one, **write** it back — and nothing stops a second thread from reading the same stale value in the gap between another thread's read and write. Trace it: thread A reads 6, thread B reads 6 (before A writes), A computes 7 and writes 7, B independently computes 7 and writes 7 — two increments happened, the counter only grew by one. This is the **lost update**, and the cruelty is that the bad window is nanoseconds wide, not absent: it will not appear in your unit tests or staging environment, only in production under load you can't reproduce, because the harmful interleaving is rare, not impossible.

Precision in vocabulary matters. A **data race** is the narrow, formally-defined violation: two threads access the same memory location concurrently, at least one access is a write, and there is no synchronization ordering the two accesses. Most language memory models (C++, Java, Rust, Go) treat data races as *undefined behavior* — the compiler and CPU are allowed to reorder and optimize assuming data races never happen, so if one does happen, results can be not just wrong but logically impossible. A **race condition** is the broader bug: *any* outcome that depends on timing or interleaving, including cases with zero shared memory. The classic example with no data race at all: two web requests each check "does username alice exist?" then insert if not — if both check before either inserts, you get two rows for the same username, purely from a **check-then-act** pattern racing across a network round-trip, with no shared memory anywhere in sight. One-sentence distinction to keep forever: a data race is a formal, low-level synchronization violation between threads sharing memory; a race condition is any timing-dependent incorrectness, data races included but not required.

The fix concept is **atomicity** — an operation appears to happen all-at-once with no observable intermediate state to any outside thread — and the code region that must execute atomically with respect to shared state is the **critical section**. This produces a spectrum of safety: clearly racy code (unsynchronized read/write from multiple threads), subtly racy code (a "just a read" that looks safe but observes a half-written struct or a stale cached value — reads are *not* automatically safe), and provably safe code, which is achieved either through **immutability** (write-once data needs no synchronization ever) or **single ownership** (only one thread can touch the data at a moment). Pushing state toward immutable-or-single-owned is the design goal; the state that must remain mutable and shared is exactly the state that needs Level 6's tools.

Two teasers worth internalizing here: race conditions are **non-deterministic** — the same code with the same inputs can behave differently run to run depending on scheduler timing — which produces **heisenbugs**, bugs that vanish when you try to observe them (a debugger or print statement changes timing enough to hide the bad interleaving). And **memory visibility** is a second, subtler hazard: a write sitting in one CPU's cache may not yet be visible to another core's read, even with no data race in the classic sense, unless a synchronization action (lock, atomic, fence) established a happens-before relationship. "I only read, so I'm safe" is false on both counts — a read can observe a half-written state, and a read can observe a stale cached value.

**Prove it:** Trace the two-thread `count++` interleaving that loses an update, step by step with register values, then state the data-race-vs-race-condition distinction with a race-condition example that has no data race.

---

## Level 6 — Locks, Mutexes, and Atomics

**Capability:** Make shared state safe with the right primitive and reason honestly about what it costs.

**Cluster:** The mutex contract (every access, same lock); read/write locks; semaphores; condition variables and spurious wakeups; atomics and their hard boundary (one location only); serialization and Amdahl's law; contention; the deadly anti-pattern of holding a lock during slow work.

**Teaching.** Having *seen* the races, you forbid them with a **mutex** (mutual-exclusion lock): a thread `acquire`s it before entering the critical section and `release`s it after; the OS parks any other acquirer without burning CPU until release. The unforgiving contract, the source of most real-world lock bugs: *every* access to the guarded data — reads included — must go through the *same* lock, because an unlocked read can observe a half-finished write or a stale cache value. The contract isn't "writers take the lock," it's "the mutex is the only gate to this data"; tunnel under the fence once and the fence means nothing. Encapsulating the data and its lock together (so callers physically cannot bypass the gate) is the practical fix for this in large codebases.

Around the plain mutex sits a family of finer instruments matched to specific access shapes. A **read/write lock** lets many concurrent readers hold it simultaneously (reads don't conflict) but only one exclusive writer — a real win for read-heavy data like a config object or routing table, at the cost of heavier bookkeeping that can lose to a plain mutex on write-heavy or very short critical sections. A **semaphore** holds N permits rather than one — the canonical use is bounding a finite resource pool (20 DB connections, 5 concurrent outbound calls) — and unlike a mutex it has no ownership concept, so any thread can release a permit a different thread acquired. A **condition variable** lets a thread sleep until some predicate becomes true rather than spin-waiting, atomically releasing its mutex and parking; it must always be checked in a `while` loop, never an `if`, because condition variables are allowed to produce **spurious wakeups** unrelated to any real signal.

For the narrow case of a single location — one integer, one pointer — hardware gives you **atomic operations**: a read-modify-write executed as one indivisible instruction (fetch-and-add, compare-and-swap) that no other core can observe mid-flight. An atomic counter is both correct and faster than a mutex for a pure increment, because there's no OS-level lock acquisition, sleeping, or context switch involved. But atomics have a hard boundary: they cover exactly one memory location. The instant two fields must change together as a unit — moving $100 from account A to account B means both `A.balance` and `B.balance` must change atomically as a pair — no combination of independent atomics closes the gap between the two writes; you need a mutex wrapping both operations into one critical section, because the invariant ("total money in the system is constant") spans two locations.

The hard-won wisdom: locks are not free and not a default to sprinkle everywhere. They cost **serialization** — code inside a lock runs one thread at a time, and the locked fraction of your program caps your maximum possible speedup no matter how many cores you add. This is **Amdahl's law** made concrete: if 10% of the work must run serially, you can never exceed roughly a 10x speedup regardless of core count. They cost the **wait** itself — threads queued on a **contended** lock are doing nothing, and contention rises as more threads compete for the same lock, degrading both latency and throughput. And the single deadliest anti-pattern is holding a lock during slow work — an I/O call, a network round trip — which turns a microsecond critical section into a multi-hundred-millisecond convoy that serializes the entire system; the fix is always to do slow work into a local variable first, then acquire the lock only for the fast final memory write. The toolkit for easing contention as it grows: shrink the critical section, split one coarse lock into many fine-grained ones, shard data across independent locks, or go lock-free where the structure genuinely allows it.

**Prove it:** For a shared counter, show the atomic-increment solution and explain why a mutex would be overkill; for a "move $X from account A to B" transfer, write the critical section and name the one slow operation you must never perform while holding that lock.

---

## Level 7 — Deadlock, Livelock, and Starvation

**Capability:** Name, diagnose, and design against the failure modes that locks themselves introduce.

**Cluster:** The four Coffman conditions; the classic two-lock deadlock shape; breaking circular wait via global lock ordering; try-lock with backoff; livelock vs. deadlock; starvation and priority inversion; contention as a spectrum; diagnosing a hung process via thread dumps and the waits-for graph.

**Teaching.** Locks fix races but introduce a new failure class: everyone waiting, nobody making progress. **Deadlock** requires four conditions to hold simultaneously — the **Coffman conditions**. *Mutual exclusion*: a resource is held non-shareably (usually left alone, since it's how locks protect state in the first place). *Hold-and-wait*: a thread holds one resource while waiting for another. *No preemption*: a held lock can't be forcibly taken away — the holder must release voluntarily. *Circular wait*: a cycle exists in the "waits-for" graph — thread 1 wants what thread 2 holds, thread 2 wants what thread 1 holds (or a longer chain). The classic shape: thread 1 grabs lock A then wants lock B; thread 2 grabs lock B then wants lock A; both block forever. Breaking *any one* condition prevents deadlock, and the cheapest, most practical break is destroying circular wait via **global lock ordering** — assign every lock a rank, and require every thread to acquire locks strictly in ascending rank order. If both threads always take A before B, one of them wins the race for A and proceeds; the other blocks on A, not on B, and no cycle can ever form. Other techniques attack the other conditions: **try-lock** with randomized backoff lets a thread abandon a partial hold and retry rather than block indefinitely (attacking hold-and-wait/no-preemption), and lock timeouts turn silent infinite hangs into detectable, bounded failures.

Deadlock has two cousins that look similar but aren't. **Livelock** is the busy version: threads are actively doing things — retrying, backing off, responding to each other — yet make zero net progress, like two people in a hallway repeatedly stepping the same way to dodge each other; the classic cause is symmetric retry logic (both threads use identical backoff timing and keep re-colliding), fixed by asymmetry — randomized jitter, exponential backoff, or a coordinator granting explicit priority. **Starvation** is the unfair version: the system as a whole makes progress, but one particular thread never gets its turn because others keep winning the scheduling or lock race — not stuck, just perpetually deprioritized. A related hazard is **priority inversion**: a high-priority thread H blocks on a resource held by low-priority thread L, while a medium-priority thread M keeps preempting L and preventing it from ever finishing and releasing what H needs — effectively, H runs at the lowest priority in the system. The fix is priority inheritance: temporarily boost L to at least H's priority while L holds the contested resource.

**Contention** — the degree to which threads fight over the same lock — is a spectrum, not a switch, and the toolkit for easing it doubles as the toolkit against all three failure modes: shrink the critical section, split coarse locks into fine-grained ones, shard data across independent locks, or move to lock-free structures where the access pattern allows. When a real process hangs, the diagnostic move is a full thread stack dump (available via `jstack`, `SIGQUIT`, debugger attach, or language-specific mechanisms) — find clusters of threads blocked on lock acquisition, trace who holds what they're waiting for, and draw the **waits-for graph**: a cycle confirms deadlock; elevated CPU with no cycle and repeated identical log lines points to livelock instead.

**Prove it:** Construct the classic two-lock deadlock in pseudocode, rewrite it deadlock-free via global lock ordering, then in two sentences name which Coffman condition your fix breaks and how you'd distinguish deadlock from livelock by symptoms alone.

---

## Level 8 — Message Passing: Actors and CSP

**Capability:** Design concurrency that avoids shared mutable state entirely by communicating instead.

**Cluster:** "Don't communicate by sharing memory; share memory by communicating"; the actor model (private state, mailbox, one message at a time, supervision); CSP and Go's goroutines/channels/select; what message passing genuinely eliminates vs. merely relocates — backpressure, mailbox growth, message-ordering races, deadlock, orphaned tasks.

**Teaching.** The most robust answer to "shared mutable state is where correctness dies" is to not share mutable state at all. The Go design slogan captures it exactly: **"don't communicate by sharing memory; share memory by communicating."** If a piece of state has exactly one owner, and the only way anyone else can read or change it is to send that owner a message, then no data race is even *expressible* — no two threads ever touch the same location, by construction, not by discipline.

The **actor model** structures a system as independent **actors**, each with private state and a **mailbox**: an actor processes one message at a time to completion (the same run-to-completion guarantee you saw in Level 3, applied to a stateful entity), can update its own state, send messages to others, and spawn children. Because it's internally single-threaded, its state needs no locks at all. This is the spine of Erlang/OTP and Akka-style frameworks, and it's prized for fault isolation via **supervision**: rather than defensive error handling everywhere, a supervisor actor watches its children and restarts them on crash — "let it crash" turns error handling from a per-operation concern into a structural, topological one. **CSP** (Communicating Sequential Processes, from Tony Hoare) takes a related shape but makes the channel, not the process, the first-class addressable thing: independent processes synchronize by sending values over **channels**, where an unbuffered send and receive **rendezvous** — both sides must be ready simultaneously. This is the model behind Go's **goroutines** (extremely cheap, user-space-scheduled — spawning hundreds of thousands is fine) and channels, with **select** letting a goroutine wait on multiple channels at once and proceed with whichever is ready first.

The crucial honesty of this level: message passing *moves* the hard problems, it does not delete them. What it genuinely eliminates is the **data race** in the Level 5 formal sense — two goroutines literally cannot race on a variable neither can see. What it does *not* eliminate: **race conditions** in the broader sense still exist, just relocated from memory interleavings to *message arrival order* — if actor A sends "deposit $100" and actor B sends "withdraw $100" nearly simultaneously, which arrives first still determines the final balance, and that's a genuine timing-dependent outcome with zero shared memory involved. **Backpressure** — what happens when a fast producer outruns a slow consumer — becomes an explicit design decision: block the sender (a rendezvous or bounded channel propagates the slowdown naturally and is usually the right default), buffer up to a limit and then signal, or drop messages (only ever acceptable for advisory data like metrics, never for state-changing operations). **Unbounded mailbox/buffer growth** is the actor-world equivalent of a memory leak — it looks fine in every demo because load never gets high enough to expose it, then exhausts memory the first time production traffic spikes. **Deadlock** is still possible — it just moves from lock-acquisition cycles to request/reply cycles (actor A blocks waiting on a reply from B, which is blocked waiting on a reply from A) — so the same discipline applies: avoid synchronous ask-and-wait cycles, and time out every blocking receive. And **orphaned tasks** ("fire and forget" goroutines or actors with no owner tracking their lifetime, result, or errors) are a real and common leak — which is exactly the problem Level 9 exists to solve structurally.

**Prove it:** Take a shared bank-balance scenario you'd previously protect with a lock and redesign it as a single owner (an actor or a channel-guarded goroutine) reached only via messages. Write the request/reply message protocol, and name one new concern you've taken on — backpressure, ordering, or mailbox growth — and how you'd address it.

---

## Level 9 — Cancellation, Timeouts, and Structured Concurrency

**Capability:** Treat the lifecycle of concurrent work — how it starts, and critically, how it stops — as a first-class design problem.

**Cluster:** Why you almost never safely kill a running task; cooperative cancellation; why a timeout is only as honest as the cancellation plumbing beneath it; the cancellation token/context pattern threaded through the call tree; what must be cleaned up on partial cancellation; structured concurrency (scope/nursery binding task lifetime to lexical scope); the fire-and-forget-to-structured-scope spectrum.

**Teaching.** Starting concurrent work is easy; stopping it correctly is where real systems leak, hang, and corrupt. The foundational hard truth: you almost never get to safely *kill* a running task from the outside. A running task isn't just computing — it's *holding* things: locks it acquired, file descriptors, invariants that are temporarily broken mid-update. Yanking it away at an arbitrary instruction doesn't stop it, it snapshots it mid-flight and abandons the snapshot — the lock stays held forever, the descriptor leaks, the data structure stays corrupt. This is why real **cancellation must be cooperative**: you raise a signal (a flag, a cancelled token, a closed done-channel) and the work must *check it at safe points and unwind voluntarily* — releasing locks, closing handles, rolling back partial state through whatever the language's cleanup mechanism is (`defer`, `finally`, RAII, `with`).

This means a **timeout is only as honest as the cancellation plumbing beneath it**. Setting a timeout is easy — you return an error to the caller after N milliseconds no matter what. But that only frees the *caller*. If a blocking call deep in the call stack isn't cancellation-aware — a database driver that doesn't accept your context, an HTTP client with its own internal timeout unconnected to yours — your five-second timeout fires, your caller moves on, and the underlying work *keeps running and keeps holding its resource*, invisibly starving your connection pool one leaked connection at a time until it collapses under load. The fix is threading a **cancellation token / context** — carrying a deadline and a signal mechanism — as an explicit parameter through every function that does I/O or waits, all the way down the call tree, so any layer can observe "we're done here" and every blocking operation actually honors it.

Fan-out operations sharpen the cleanup question: when a deadline fires mid-flight across several concurrent downstream calls, the ones still in progress need their contexts cancelled explicitly (not just abandoned — abandoned work keeps consuming its resources until it finishes or times out on its own, possibly much later), and any partial results already gathered must be either rolled back or clearly marked partial rather than silently treated as complete.

The discipline that makes all of this tractable is **structured concurrency**: a concurrent task's lifetime is bound to a lexical scope, so a parent cannot exit until every child it spawned has completed or been cancelled — exactly like a function can't return before its loops finish. Picture a scope object (`TaskGroup`, a nursery, `StructuredTaskScope`) you open like a block; you spawn tasks inside it; the block does not exit until all of them are done or cancelled. This single rule eliminates a whole bestiary of bugs at once: the **orphaned task** that outlives the request it served, the **fire-and-forget** spawn whose failure is silently lost because nobody is watching it, the unbounded fan-out that spawns faster than it completes. Errors and cancellation **propagate** predictably up the scope tree — a failing child cancels its siblings and the failure surfaces to the parent — cleanup is guaranteed at scope exit, and "what is still running right now?" always has a definite, inspectable answer. Picture the spectrum: fire-and-forget (no owner, no deadline, silent failure) sits at one extreme; a manually tracked task with a handle and a deadline sits in the middle but still relies on the programmer remembering to check and cancel it; a structured scope sits at the far end, where the language or framework *enforces* the invariant so there's nothing left to forget.

**Prove it:** Write pseudocode for an operation that fans out to three slow downstream calls under a shared deadline, propagating a cancellation token/context to all three, returning as soon as the deadline hits, and noting what each downstream call must actually do to stop (not just be abandoned) — then state in one sentence what "structured" buys you over three fire-and-forget tasks.

---

## Level 10 — Composing a Concurrency Model Honestly

**Capability:** Take a real system and choose a coherent, defensible concurrency strategy where every piece reinforces the others instead of quietly fighting them.

**Cluster:** The recurring "locally sensible, globally incoherent" failure pattern; classifying every workload honestly (I/O-bound vs. CPU-bound, per workload not per app); defaulting to immutability and message passing; isolating genuinely shared mutable state behind small, auditable owners with a stated lock order; respecting the language runtime's actual grain; lifecycle as first-class from day one; the four-part defense (interleavings, invariants, bottleneck, cancel/crash behavior).

**Teaching.** The final level is not a new primitive — it's the judgment to assemble everything below it into one strategy where the choices reinforce each other rather than fight. The recurring failure mode is a system that is locally reasonable at every individual decision and globally incoherent as a whole: an event-loop runtime doing heavy CPU work that starves every request (Level 3's lesson ignored); a beautiful lock-free hot path (Level 6) feeding a downstream that blocks holding a coarse lock, so the bottleneck you avoided at the front door walked in the back; an actor system (Level 8) whose mailboxes grow unbounded because nobody designed backpressure; timeouts everywhere (Level 9) that abandon work without cancelling it, so the "freed" resources are still pinned and a thundering herd of silent retries builds underneath. None of the individual decisions were wrong — nobody ever stepped back and drew the whole picture.

Coherence starts with classifying each workload honestly, *per workload*, not once for the whole application: **I/O-bound** work goes to the event loop / async machinery, where one thread hides thousands of waits; **CPU-bound** work goes to genuine parallelism across cores or processes; refuse to force either tool to do the other's job (a Node server doing image processing inline blocks every request; a Python thread pool crunching numbers under a GIL gets no speedup at all — you need processes there).

The master moves layer on top of that classification. Default to **immutability and message passing** — data produced by one workload and consumed by another travels as an immutable value or transferred ownership, so most of the system has nothing to race over. Where that's genuinely impractical, *isolate* the remaining shared mutable state behind the smallest possible owner API — nobody touches the raw structure directly, everybody goes through a thin interface that takes the lock, does the operation, and releases it — and where more than one lock exists, **state the lock order** explicitly and make it reviewable, so circular wait (Level 7) is structurally impossible rather than hoped-against. Reserve lock-free atomics for the rare, profiled, narrow case (counters, reference counts, ring-buffer pointers), not as a default performance move.

Respect the **language runtime's actual grain** rather than importing a foreign mental model: JavaScript/Node's single-threaded event loop wants I/O kept on the main thread and CPU work pushed to worker threads; Go's goroutines and channels are cheap and idiomatic, so spawn freely and communicate via channels; Python's GIL means threads for I/O, processes for CPU; JVM languages have mature `java.util.concurrent` primitives and, increasingly, virtual threads. And make lifecycle — deadlines, cooperative cancellation, structured scopes — a first-class part of the design from the very first concurrent unit you write, not a feature bolted on after the first production incident, because retrofitting cancellation through a deep call stack costs roughly the depth of that stack times its blocking calls, while designing it in costs almost nothing.

Above all, the master can produce — and defend under hostile questioning — a **concurrency dossier**: for every piece of genuinely shared mutable state, which interleavings are actually possible and how the lock or atomic forecloses the bad ones; which invariants survive every one of those interleavings and by what mechanism; where the single unavoidable serialization bottleneck sits, what its throughput ceiling is, and why that's acceptable at expected load (or what changes if it isn't); and exactly what happens to in-flight work — resources held, partial writes, retry safety — when something is cancelled or a process crashes. If any of those four questions draws a blank, the system isn't designed yet; it's hoped for. The bug you can't reproduce is precisely the one nobody reasoned through.

**Prove it:** Produce an end-to-end concurrency dossier for a real system of your choice: a per-workload I/O vs. CPU classification with the execution model chosen for each; the sharing discipline (what's immutable, what's message-passed, what's genuinely shared and behind which lock/owner); the lock-ordering or lock-free decisions; the cancellation/timeout/structured-concurrency story; the language-runtime-specific choices and why; and a 3–4 paragraph plain-English defense covering possible interleavings, surviving invariants, the bottleneck, and cancel/crash behavior — written as if for a hostile design review.

---

## Glossary

**Actor** — An independent unit with private state and a mailbox; communicates only by sending/receiving messages, never by shared memory.

**Actor model** — A concurrency model where actors are the fundamental primitive, each interacting with the world only via asynchronous messages.

**Address space** — The memory a process can legally read/write; isolated per process, shared within a process's threads.

**Amdahl's law** — The maximum speedup from parallelism is bounded by the fraction of work that must run serially; that fraction becomes a hard ceiling as cores increase.

**Async/await** — Syntax that lets asynchronous code read sequentially; `await` suspends the current task and yields to the event loop without blocking a thread or creating one.

**Asynchronous** — An operation whose completion is decoupled from the call site; the caller registers a continuation rather than waiting inline.

**Atomic operation** — A hardware- or runtime-guaranteed read-modify-write with no visible intermediate state; covers exactly one memory location.

**Atomicity** — The property that an operation appears as one instantaneous, indivisible step to all observers.

**Backpressure** — A mechanism that slows a producer when a consumer can't keep up, typically via a full bounded buffer causing the sender to block.

**Blocking** — A call that suspends the calling thread until the operation finishes, doing no other work meanwhile.

**Bottleneck** — The single resource or path that limits a system's throughput or latency; often a contended lock or a CPU-blocked event loop.

**Bounded buffer** — A channel/queue with fixed capacity, giving natural backpressure when full.

**Callback** — A function passed to an async operation to be invoked when it completes.

**Cancellation** — Requesting a running task stop before natural completion; must be cooperative, not forced.

**Cancellation token / context** — An object carrying a cancel signal (and often a deadline) threaded through a call tree so any layer can check and honor it.

**Channel** — A typed conduit for sending/receiving values between goroutines or tasks; core CSP primitive.

**Check-then-act** — Reading a condition then acting on the assumption it hasn't changed; a race condition risk with no shared memory required.

**Circular wait** — A cycle in the waits-for graph among threads and locks; one of the four Coffman deadlock conditions.

**Coffman conditions** — The four conditions (mutual exclusion, hold-and-wait, no preemption, circular wait) that must all hold for deadlock; breaking any one prevents it.

**Concurrency** — Structure: multiple tasks in progress over overlapping time windows, regardless of how many processors execute them.

**Condition variable** — A primitive letting a thread sleep, holding a mutex, until another thread signals a predicate may have changed; must be checked in a loop (spurious wakeups).

**Context switch** — The OS saving one thread's state and loading another's so it can run; costs direct time plus cache-miss overhead.

**Contention** — Competition among threads for the same lock or resource; high contention means more waiting, less working.

**Cooperative scheduling** — Tasks yield voluntarily; the scheduler cannot force a switch. Contrast with preemptive scheduling.

**Core** — A physical CPU unit executing one instruction at a time; true parallelism requires multiple cores.

**CPU-bound** — Work whose bottleneck is computation, not waiting; needs real parallelism, not more async concurrency.

**Critical section** — The code region that accesses shared mutable state and must not run concurrently across threads.

**CSP (Communicating Sequential Processes)** — Hoare's model of independent processes synchronizing via channels; the basis of Go's concurrency.

**Data race** — Two threads accessing the same memory location concurrently with at least one write and no synchronization; undefined behavior in most memory models.

**Deadline** — An absolute point in time by which an operation must complete; more precise than a relative timeout.

**Deadlock** — Threads each waiting on a resource held by another, forming a cycle; permanent, zero progress.

**Event loop** — A single-threaded loop that dequeues a task, runs it to completion, drains microtasks, and repeats — achieves concurrency via interleaving, no threads required.

**Fan-out** — Starting multiple concurrent tasks from one point to collect results; needs careful cancellation design.

**Fire-and-forget** — Spawning a task with no handle to observe or cancel it; usually a mistake.

**GIL (global interpreter lock)** — A lock (e.g., in CPython) allowing only one thread to execute bytecode at a time; blocks CPU parallelism, not I/O concurrency.

**Goroutine** — Go's cheap, user-space-scheduled task; communicates via channels.

**Green thread** — A runtime-managed (not OS-managed) thread; cheaper to create and switch than an OS thread.

**Heisenbug** — A bug that changes or disappears under observation; the archetypal race-condition symptom.

**Hold-and-wait** — Holding one resource while waiting on another; a Coffman deadlock condition.

**IPC (inter-process communication)** — Mechanisms (pipes, sockets, shared memory, message queues) for processes to exchange data across isolated address spaces.

**Immutability** — Data that cannot change after creation; freely shareable with no synchronization.

**Interleaving** — One possible ordering of steps from multiple concurrent tasks; races are bad interleavings.

**Invariant** — A condition that must always hold about system state; concurrency correctness means every interleaving preserves it.

**I/O-bound** — Work whose bottleneck is waiting on external systems, not CPU.

**Latency** — Elapsed time for one operation, from a single caller's perspective.

**Latency hiding** — Overlapping many in-flight waits so total time approaches the slowest one rather than the sum.

**Livelock** — Threads actively running and responding to each other but making no net progress.

**Lock** — Any mechanism granting exclusive or controlled access to a resource.

**Lock ordering** — A global convention that locks are always acquired in the same rank order, preventing circular wait.

**Lock-free** — Algorithms using atomics instead of mutexes so no thread blocks another; harder to write correctly, not automatically faster.

**Lost update** — Two threads reading, independently updating, and writing back a value, silently overwriting one update.

**Macrotask** — A main task-queue unit (script, timer, I/O callback); one runs per event-loop iteration.

**Mailbox** — An actor's message queue, processed one message at a time.

**Memory visibility** — Whether one thread's write is guaranteed observable by another's read; requires synchronization to guarantee.

**Message passing** — Communicating via sent values instead of shared memory; eliminates data races by construction.

**Microtask** — A higher-priority queue (Promise `.then`, async continuations) drained fully after every macrotask before the next one runs.

**Mutex** — A lock allowing exactly one holder at a time; the core mutual-exclusion primitive.

**Mutual exclusion** — The guarantee that only one thread executes a given critical section at once.

**Non-blocking** — A call that returns immediately, registering a later notification instead of waiting.

**Non-determinism** — Behavior that varies run to run with the same inputs, due to scheduling/timing.

**No preemption** — A Coffman condition: a held resource can't be forcibly taken; the holder must release voluntarily.

**Orphaned task** — A background task outliving its parent scope with no owner to cancel, await, or observe it.

**Ownership** — One entity responsible for a resource's lifetime and mutation rights.

**Parallelism** — Execution: multiple computations running at the same physical instant on multiple cores.

**Preemption / preemptive scheduling** — The scheduler forcibly suspending a running task to run another, at any point.

**Priority inversion** — A high-priority thread effectively blocked by a low-priority one via an intermediate medium-priority thread that keeps preempting the low-priority holder.

**Process** — An OS-isolated unit of execution with its own address space; communication requires IPC.

**Promise** — An object representing an eventual async result: pending, fulfilled, or rejected.

**Propagation** — Forwarding a cancellation signal or error from parent to children (or up a scope).

**Race condition** — Any bug where correctness depends on timing/interleaving; a superset of data races.

**Read/write lock** — A lock allowing many concurrent readers or one exclusive writer.

**Reentrant lock** — A mutex a thread can re-acquire without self-deadlocking, tracked by a per-thread count.

**Rendezvous** — A synchronization point where sender and receiver on an unbuffered channel must both be ready.

**Run-to-completion** — The guarantee that a started task runs until it yields or finishes, uninterrupted.

**Scope / nursery** — A structured-concurrency construct owning child tasks; doesn't exit until they finish or are cancelled.

**Select** — A Go construct waiting on multiple channel operations, proceeding with whichever is ready first.

**Semaphore** — A counting lock with N permits; blocks new acquirers once the count hits zero.

**Sequential execution** — Running tasks one after another with no interleaving or simultaneity.

**Serialization (of data)** — Converting in-memory data to bytes for transmission/storage.

**Serialization (of execution)** — Forcing concurrent operations to run one at a time, typically via a lock.

**Sharding** — Partitioning data/work across independent locks or owners to reduce contention.

**Shared state** — Memory accessible by more than one concurrent thread or task.

**Spurious wakeup** — A condition-variable wakeup unrelated to any real notify; handled by re-checking the predicate in a loop.

**Starvation** — A thread perpetually denied progress while the system overall keeps moving.

**Structured concurrency** — Binding task lifetime to lexical scope so no task outlives its parent; propagation and cleanup become automatic.

**Supervision** — An actor pattern where a parent monitors and restarts crashed children per a defined policy.

**Synchronous** — A call that blocks until the result is ready before returning.

**Task** — A schedulable unit of work — may map to an OS thread, green thread, coroutine, or callback.

**Thread** — The OS's unit of scheduling within a process; shares the process's address space.

**Thread pool** — A fixed set of worker threads pulling tasks from a queue, bounding total thread count.

**Throughput** — Work completed per unit time; a population metric distinct from per-request latency.

**Timeout** — A maximum duration for an operation; only effective if the underlying work actually honors cancellation.

**Try-lock** — A non-blocking lock attempt that fails immediately rather than waiting, used to avoid deadlock via backoff.

**Unbounded buffer** — A queue with no capacity limit; never blocks the sender but can grow without bound and exhaust memory.

**User-space scheduling** — Task switching managed by the runtime rather than the OS kernel; cheaper but must cooperate with the OS for blocking syscalls.

**Wait** — A deliberate pause until a condition is met; its cost depends on whether it blocks a thread or yields in an event loop.

**Web worker** — A browser API running JS on a separate thread with its own event loop, message-passing only.

**Worker** — A thread/process/task unit dedicated to pulling and executing queued work.

**Worker thread** — Node.js's mechanism for running CPU-bound JS in parallel with the main thread via a separate V8 instance.

**Workload classification** — Categorizing work as I/O-bound, CPU-bound, or mixed before choosing a concurrency strategy.

**Yield** — A task voluntarily pausing to let the scheduler run something else; `await`ing an incomplete operation implicitly yields.
