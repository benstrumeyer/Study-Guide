# Concurrency & Parallelism — Reasoning About Things Happening at Once

A guided ladder from "concurrency and parallelism are two different words for the same thing" all the way to composing a coherent concurrency strategy for a real system — one where the execution model, the sharing discipline, the locks, and the cancellation story all fit together instead of fighting each other. Each rung names a concept cluster, orients you to the core ideas, and ends in a concrete handle: a small artifact that forces you to do the reasoning rather than nod along. Work them in order — every rung leans on the vocabulary and the hard truths below it. The single thread running through all ten (pun intended) is this: the moment two things can happen at once, every comfortable assumption from one-thing-at-a-time programming quietly breaks, and the bug that results is the one you can never reproduce on demand.

---

## Rung 1 — [Beginner] Concurrency Is Not Parallelism

**Cluster: Two different words for two different ideas**

The single most useful distinction in the whole field is the one most people blur on day one. **Concurrency is about structure** — composing a program as independent tasks that can be *in progress* at overlapping times, so the program is never stuck idly waiting on one thing while other work could proceed. **Parallelism is about execution** — literally running multiple computations *at the same instant* on multiple physical cores. They are related but orthogonal: a single-core machine can be highly concurrent (it rapidly interleaves tasks, giving each a slice) yet is never truly parallel, because at any real instant exactly one instruction is executing. Conversely you can have parallelism with no interesting concurrency structure at all — split an array into eight chunks, sum each on its own core, done.

The reason this matters is that the two are solved by *different tools* and motivated by *different goals*, and conflating them leads people to reach for the wrong one. Concurrency is the right frame when your problem is "I have many tasks that each spend most of their time waiting" — a server handling a thousand slow clients. Parallelism is the right frame when your problem is "I have one big pile of CPU work and more cores sitting idle." A useful mental image: concurrency is one barista taking orders, starting drinks, and bagging pastries in an interleaved dance so no customer is ignored while the espresso pulls; parallelism is hiring a second barista so two drinks are genuinely made at once. The barista juggling is structure; the second barista is execution.

**Handle:** Write a half-page note that gives two concrete systems you've used — one that is concurrent-but-not-parallel and one that is parallel — and for each, state in one sentence which goal it serves (staying responsive while waiting, or finishing CPU work faster). End with a one-sentence definition of each word that does not use the other word.

---

## Rung 2 — [Beginner] Blocking, Non-Blocking, and Why We Bother

**Cluster: The motivation — most programs spend their lives waiting**

Before any machinery, understand the *why*. The overwhelming majority of real programs spend the overwhelming majority of their time not computing but **waiting** — for a disk seek, a network round-trip, a database query, a human to click. A thread that sits **blocked** on such a wait is a resource doing nothing: it holds memory and a slot in the scheduler and contributes zero useful work until the result lands. Concurrency, at its root, is the art of not wasting that wait — of having *something else* to do while one task is parked. This is why the discipline exists at all, and keeping it in view stops you from adding threads to a problem that doesn't need them.

There are two genuinely different reasons to reach for concurrency, and they pull toward different tools. The first is **latency hiding**: you want to stay responsive and keep making progress while waiting on I/O, so you overlap the waits — fire ten requests, do useful work as each returns, instead of serializing ten round-trips end to end. This is an I/O-bound problem, and it's solved beautifully by a single thread with an event loop, with no parallelism at all. The second is **throughput** on CPU-bound work: you have a fixed amount of computation and idle cores, and you want wall-clock time to drop, so you spread the work across cores. That genuinely needs parallelism. "Make it faster" and "keep it responsive" are different requests; one wants more cores, the other wants to stop blocking, and reaching for the wrong one is a classic mistake.

**Handle:** Produce a two-column table. Left column: three tasks that are I/O-bound (mostly waiting). Right column: three that are CPU-bound (mostly computing). For each, write one sentence on whether it wants latency-hiding concurrency or true parallelism, and why.

---

## Rung 3 — [Novice] The Event Loop and Cooperative Concurrency

**Cluster: How one thread fakes doing many things at once**

A single thread can be impressively concurrent without a shred of parallelism, and the mechanism is the **event loop**: a queue of tasks, from which the runtime pulls one, runs it *to completion*, then drains a higher-priority **microtask** queue (Promise continuations), then maybe renders or does housekeeping, then pulls the next task. The defining property — and the source of every event-loop gotcha — is **run-to-completion with no preemption**: once a task starts, nothing can interrupt it. The loop regains control only when your code *voluntarily yields*, which in practice means hitting an `await`, returning, or scheduling a callback. This is **cooperative** concurrency: tasks must be polite and yield, because the scheduler cannot force them to.

The consequence that bites everyone is that `async`/`await` does not create a thread and does not make CPU work parallel. When you `await` a network request, your function suspends and the *waiting* is handed to the runtime's I/O machinery (which genuinely runs off your thread), freeing the loop to run other tasks — that's the latency-hiding win from Rung 2. But the code *between* `await` points runs synchronously, to completion, exactly like any other task; a million-iteration loop with no `await` inside it blocks the entire loop for its full duration no matter how many `async` keywords surround it. To predict behavior you must internalize the ordering rules: synchronous code first, then all microtasks (Promises) drain before the next macrotask (a `setTimeout`, an I/O callback) gets a turn. Trace a few mixed programs by hand and the model clicks: the loop is a strict, single-file line, and `await` is the only place you step out of it.

**Handle:** Write a ~15-line program mixing synchronous `console.log`s, a `setTimeout(…, 0)`, and a resolved `Promise.then`. Predict the exact output order *before* running it, then run it and reconcile any difference in two sentences. The artifact is your prediction plus the reconciliation.

---

## Rung 4 — [Novice] Threads, Processes, and Workers

**Cluster: The units of concurrent execution, and what they cost**

When you do need real parallelism — or just real isolation — you choose among units of execution that trade *sharing* against *safety*. **Threads** live inside one process and share its entire address space: creating one is cheap, and two threads communicate by simply reading the same memory, which is exactly why threads are powerful and exactly why they are dangerous (Rung 5). **Processes** have fully isolated memory: nothing is shared by accident, so a crash or a corruption in one can't silently poison another, but communication now costs an explicit channel — a pipe, a socket, a serialize-and-copy across an IPC boundary. **Workers** (OS-thread-backed but message-passing-only, like browser web workers or runtime worker threads) sit deliberately in the middle: genuinely separate execution on another core, but with the threads' shared-memory footgun removed by policy — you communicate by passing messages, not by touching each other's variables.

Two costs shape every choice here. First, a **context switch** — the OS saving one thread's state and loading another's — is not free, which is why ten thousand OS threads is a bad idea even though ten is fine; past a point you spend more time switching than working, and memory for stacks balloons. Second, some runtimes have a **global interpreter lock (GIL)** — a single lock that lets only one thread execute the language's bytecode at a time, so threads in those runtimes give you concurrency (great for overlapping I/O) but *not* CPU parallelism (for that you spawn processes). Mapping a workload to a unit is the skill: tight numeric parallelism that needs shared arrays wants real threads; work that needs isolation, or that must dodge a GIL, wants processes or message-passing workers.

**Handle:** Make a decision table with rows for three workloads (e.g., parallel matrix math, isolating an untrusted plugin, keeping a UI responsive during a big parse). For each, pick thread / process / worker, and justify in one sentence using sharing, safety, and cost.

---

## Rung 5 — [Intermediate] Shared State and the Race Condition

**Cluster: Why shared mutable memory is where correctness goes to die**

The instant two threads share mutable memory, the ground shifts under you, and the reason is that operations you *think* are single steps are not. `count++` compiles to roughly three operations — read `count` into a register, add one, write it back — and nothing stops a second thread from reading the same old value in the gap between your read and your write. Both compute "old + 1," both write it, and one increment vanishes with no error anywhere. This is the canonical **lost update**, and it generalizes: any time the correctness of a result depends on the *order in which operations from different threads interleave*, you have a **race condition**. The cruelty is that the harmful interleaving is *rare*, not absent — the window is microseconds wide — so the bug passes every test, ships, and surfaces only under production load you can't reproduce.

Precision in vocabulary pays off here. A **data race** is the narrow, formally-defined sin: two threads access the same memory location concurrently, at least one access is a write, and there's no synchronization ordering them — this is undefined behavior in many memory models, not merely a wrong answer. A **race condition** is the broader bug: any timing-dependent incorrectness, including ones with no shared memory at all (two requests both checking "is this username free?" then both inserting it). The concept that ties the fixes together is **atomicity** — an operation is atomic if it appears to happen all-at-once with no observable intermediate state — and the region of code that must execute atomically with respect to shared state is the **critical section**. Once you can look at code and *see* where the interleavings hide, every later rung is just a different way of forbidding the bad ones.

**Handle:** Take the two-thread `count++` scenario and write out, step by step, one specific interleaving of the read/add/write operations that loses an update — showing the register values at each step. Then state in one sentence the difference between a data race and a race condition, with an example of a race condition that has no data race.

---

## Rung 6 — [Intermediate] Locks, Mutexes, and Atomics

**Cluster: The primitives that forbid the bad interleavings**

Having *seen* the races, you forbid them with synchronization primitives, and the workhorse is the **mutex** (mutual-exclusion lock): a thread acquires it before entering the critical section and releases it after, and the lock guarantees only one holder at a time, so the read-add-write of `count++` can no longer be split by another thread. The contract is unforgiving and the usual source of bugs: *every* access to the guarded state must take the *same* lock — including reads, because an unlocked read can still observe a half-finished write — and forgetting one access anywhere makes the protection a fiction. Around the mutex sits a family of finer tools: **read/write locks** (many concurrent readers, one exclusive writer) for read-heavy data; **semaphores** for counting a finite resource pool (N permits, block when exhausted); and **condition variables** for "sleep until some predicate becomes true" so you're not spinning. For the special case of a single integer or pointer, **atomics** — hardware-backed read-modify-write instructions that can't be interrupted — give you a lock-free `count++` that's both correct and faster than a mutex.

The hard-won wisdom is that locks are not free and not a default to sprinkle everywhere. They cost **serialization**: code inside a lock runs one-thread-at-a-time, so the locked fraction of your program caps your parallel speedup (this is Amdahl's law made concrete — if 10% of the work is serialized, you can never go more than 10x faster no matter how many cores). They cost the **wait**: threads queued on a contended lock are doing nothing. And the deadliest beginner move is holding a lock during slow work — an I/O call, a network round-trip — which turns a microsecond critical section into a milliseconds-long convoy that serializes the whole system. Atomics tempt you to go lock-free, but they only solve "one location changes atomically"; the moment two fields must change together consistently, you're back to a lock, because no single atomic spans both.

**Handle:** Take a shared counter and a shared "move $X from account A to B" operation. For the counter, show the atomic-increment solution and say why a mutex would be overkill. For the transfer, show why it needs a lock (two fields must change together) and write the critical section — then note the one slow operation you must NOT do while holding that lock.

---

## Rung 7 — [Advanced] Deadlock, Livelock, and Starvation

**Cluster: The failure modes that locks themselves create**

Locks fix races but introduce a new class of failure: the program where everyone is waiting and nobody makes progress. The sharpest is **deadlock**, and it requires four conditions to hold simultaneously — the **Coffman conditions**: *mutual exclusion* (a resource is held exclusively), *hold-and-wait* (a thread holds one resource while waiting for another), *no preemption* (you can't forcibly take a lock away), and *circular wait* (a cycle of threads each waiting on the next's lock). The classic shape is two threads grabbing locks A and B in opposite orders: thread 1 holds A and wants B, thread 2 holds B and wants A, and both wait forever. The beauty of the four conditions is that breaking *any one* prevents deadlock — and the most practical break is destroying circular wait by imposing a **global lock ordering**: if every thread always acquires locks in the same agreed order, no cycle can form.

Deadlock has two cousins worth distinguishing because they look like deadlock but aren't. **Livelock** is the busy version: threads are actively doing things — repeatedly retrying, backing off, responding to each other — yet no useful progress happens, like two people in a hallway who keep stepping the same way to dodge each other. **Starvation** is the unfair version: the system makes progress overall, but some particular thread never gets its turn because higher-priority or greedier threads keep cutting in front of it. Underlying all of this is **contention** — the degree to which threads fight over the same lock — which is a spectrum, not a switch, and the techniques that ease it are the everyday craft of concurrent performance: shrink the critical section, split one coarse lock into many fine-grained ones, shard the data so different threads touch different locks, or go lock-free where the structure allows. When a real process hangs, the diagnostic move is to dump every thread's stack and trace the who-holds-what-waits-for-what graph until you find the cycle.

**Handle:** Construct the classic two-lock deadlock in pseudocode (two threads, locks A and B, opposite acquisition order). Then rewrite it to be deadlock-free by imposing a global lock ordering, and in two sentences name which Coffman condition your fix breaks and how you'd tell deadlock apart from livelock if you only had the symptoms.

---

## Rung 8 — [Advanced] Message Passing — Actors and CSP

**Cluster: Avoiding the whole problem by not sharing memory**

The most robust answer to "shared mutable state is where correctness dies" is to not share mutable state. The slogan, from Go's design culture, captures it: **"don't communicate by sharing memory; share memory by communicating."** If a piece of state has exactly one owner, and the only way for anyone else to read or change it is to send that owner a message, then by construction there is no concurrent access to that memory — no data race is even expressible, because no two threads ever touch the same location. You've replaced locks with ownership and channels. This is not a niche idea; it's the spine of two of the most influential concurrency models in production use.

The **actor model** structures a system as independent **actors**, each with private state and a **mailbox**; an actor processes one message at a time to completion, can update its own state, send messages to other actors, and spawn new actors — and because it's single-threaded *internally*, its state needs no locks. This is the model behind Erlang/OTP and Akka-style frameworks, prized for fault isolation ("let it crash" and have a supervisor restart it). **CSP** (Communicating Sequential Processes) takes a slightly different shape: independent sequential processes that synchronize by passing values over **channels**, where a send and a receive rendezvous — this is the model Go exposes through **goroutines** (extremely cheap user-space-scheduled tasks, thousands of them fine) and channels. The crucial honesty: message passing *moves* the hard problems, it doesn't delete them. You now have to think about **backpressure** (what happens when a fast producer outruns a slow consumer — does the channel block, buffer, or drop?), unbounded **mailbox growth**, message **ordering** guarantees, and the fact that race conditions in the Rung-5 broad sense (timing-dependent bugs) absolutely still exist — they've just moved from memory interleavings to message arrival order.

**Handle:** Take a shared bank-balance scenario that you'd previously protect with a lock, and redesign it as a single owner (an actor or a goroutine guarding the balance) that all callers reach via messages/a channel. Write the message protocol (request and reply shapes) and note one new concern you've taken on — backpressure, ordering, or mailbox growth — and how you'd address it.

---

## Rung 9 — [Expert] Cancellation, Timeouts, and Structured Concurrency

**Cluster: The lifecycle of concurrent work as a first-class concern**

Starting concurrent work is easy; *stopping* it correctly is where systems leak, hang, and corrupt. The foundational hard truth is that you almost never get to safely *kill* a running task from the outside — yanking a thread mid-operation can leave locks held, files half-written, and invariants broken — so real **cancellation must be cooperative**: you raise a signal (set a flag, cancel a token, close a done-channel) and the work must *check it at safe points and unwind voluntarily*. This means a **timeout** is only as honest as the cancellation plumbing beneath it: if a blocking call deep in the stack isn't cancellation-aware, your five-second timeout fires, returns control to the caller, and the underlying work *keeps running and keeps holding its resource* — the timeout was a lie that freed nothing. Designing for this means threading a **cancellation token / context** with a deadline down the entire call tree, so any layer can observe "we're done here" and every blocking operation honors it.

The discipline that makes all this tractable is **structured concurrency**: the principle that a concurrent task's lifetime is bound to a lexical scope, so a parent cannot exit until all the children it spawned have completed or been cancelled — exactly like a function can't return until its loops finish. This single rule eliminates a whole bestiary of bugs: the **orphaned task** that outlives the request it was serving, the fire-and-forget that fails silently with no one watching its error, the unbounded fan-out that spawns work faster than it completes. Under structured concurrency, errors and cancellation **propagate predictably** up the scope tree, cleanup is guaranteed on the way out, and "what is still running right now?" has a definite, inspectable answer. The expert reflex is to treat every spawned task as something with an owner, a deadline, and a defined cleanup — and to be suspicious of any `go`/`spawn`/`setTimeout` whose result and lifetime nobody is tracking.

**Handle:** Take an operation that fans out to three slow downstream calls and must return within a deadline. Write pseudocode that propagates a cancellation token/context with a timeout to all three, returns as soon as the deadline hits, and — critically — note what each downstream call must do to actually stop (not just be abandoned). State in one sentence what "structured" buys you over three fire-and-forget tasks.

---

## Rung 10 — [Master] Composing a Concurrency Model Honestly

**Cluster: Synthesis — making the pieces fit instead of fight**

The final rung is not a new primitive; it's the judgment to assemble everything below into one coherent strategy where the choices reinforce rather than undermine each other. The recurring failure is a system that is locally reasonable everywhere and globally incoherent: an event-loop runtime doing heavy CPU work that starves every request; a beautiful lock-free hot path feeding a downstream that blocks while holding a coarse lock; an actor system whose mailboxes grow without bound because nobody designed backpressure; timeouts everywhere that abandon work without cancelling it, so the "freed" resources are still pinned. Coherence starts with classifying each workload honestly — **I/O-bound** work goes to the event loop / async machinery where one thread hides many waits, **CPU-bound** work goes to genuine parallelism across cores or processes — and refusing to force either tool to do the other's job.

The master moves layer on top of that. Default to **immutability and message passing**, so most of your code has no shared mutable state to race over; then *isolate* the genuinely-shared mutable state behind the smallest possible set of locks or a single owner, so the dangerous part is small and auditable. Respect the **language's actual runtime**: exploit JS's single-threaded event loop for I/O concurrency and push CPU work to workers; lean on Go's cheap goroutines and channels and let its scheduler multiplex them; with OS threads behind a GIL, reach for processes when you need CPU parallelism. And make lifecycle a first-class part of the design — deadlines, cooperative cancellation, and structured scopes from day one, not bolted on after the first leak. Above all, the master can *say out loud* to a hostile reviewer which interleavings are possible, which invariants survive every one of them, where the serialization bottleneck is, and exactly what happens to in-flight work when a task is cancelled or a node crashes — because the bug you can't reproduce is precisely the one you never reasoned through.

**Handle:** Produce an end-to-end "concurrency dossier" for a non-trivial system of your choice. It must contain: a per-workload I/O-bound vs CPU-bound classification with the execution model chosen for each; the sharing discipline (what's immutable, what's message-passed, what's genuinely shared and behind which locks/owner); the lock-ordering or lock-free decisions for the shared parts; the cancellation/timeout/structured-concurrency story for in-flight work; the language-runtime-specific choices (event loop / goroutines / threads+GIL) and why; and a 3–4 paragraph plain-English defense — the possible interleavings, the invariants that hold under all of them, the bottleneck, and what happens to running work on cancellation or crash — that you could deliver in a design review under hostile questioning.
