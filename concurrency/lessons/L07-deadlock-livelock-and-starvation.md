# Lesson 7 — Deadlock, Livelock, and Starvation

> **You fixed the race — now everyone's waiting and nobody moves.** Locks prevent bad interleavings, but they introduce a new family of failures where threads stop making useful progress entirely.

**Tier:** Advanced  ·  **Lesson handle:** The classic two-lock deadlock in pseudocode (two threads, locks A and B, acquired in opposite order), rewritten deadlock-free via global lock ordering, plus a two-sentence note naming which Coffman condition the fix breaks and how you'd distinguish deadlock from livelock by symptoms alone.

---

## Intuition

Picture a single-lane bridge over a gorge. Cars can cross in either direction, but only one at a time — the bridge is just wide enough for one vehicle. One morning, two drivers enter from opposite ends simultaneously. Each car is now nose-to-nose in the middle of the bridge. Each driver thinks: "I got here first. The other person should back up." Neither backs up. Neither can go forward. They are stuck. The bridge still exists. The cars still work. The engines are running. But no car will ever cross that bridge again, not without someone choosing to reverse — and neither driver is programmed to choose that.

That is a deadlock. The shared resource (the bridge) is locked. Each party holds what the other needs. Neither will release. Progress is permanently zero.

Now change the scenario slightly. Both drivers, being polite Canadians, decide simultaneously to back up and let the other go. They both reverse a few meters. They both pause. They both pull forward again — and end up nose-to-nose in the middle again. They both back up again. This repeats indefinitely. Both drivers are actively doing work — reversing, pausing, pulling forward — but the system makes no net progress. That is a livelock. Unlike deadlock, the participants are not frozen; they are busy. But busy in a loop that never resolves.

Now change it one more time. There are ten cars waiting on one side and one car waiting on the other. A traffic coordinator shows up and waves cars through — but they're a bit prejudiced, and they always prefer to wave through the bigger group. The single car on the minority side waits. And waits. And waits. The system moves plenty of traffic. That one car never gets through. That is starvation.

These three failure modes — deadlock, livelock, starvation — are the dark side of the same coin whose bright side is mutual exclusion. Once you introduce locks to prevent races, you must reason about whether every thread will eventually get what it needs.

---

## What's actually happening

### Deadlock and the four Coffman conditions

In 1971, Edward G. Coffman Jr. and colleagues identified four necessary conditions that must all hold simultaneously for a deadlock to occur. Remove any one of them and deadlock becomes impossible. These are not four independent causes — they are four interlocking requirements, and a deadlock is their intersection.

**Condition 1 — Mutual exclusion.** At least one resource must be held in a non-shareable mode. Only one thread can hold a mutex at a time. If every resource could be shared freely by all threads simultaneously, no thread would ever have to wait for another, and deadlock could not occur. You cannot eliminate mutual exclusion from a program that actually needs to protect shared state — that would re-introduce the races you just fixed. Mutual exclusion is usually the condition you leave alone.

**Condition 2 — Hold and wait.** A thread is currently holding at least one resource and is waiting to acquire additional resources held by other threads. If threads could only request resources when they held none (grabbing everything they need atomically at the start), a thread would never be caught in the middle, holding some locks while waiting for others. This is breakable: some designs require a thread to declare all locks it will ever need and acquire them all at once before starting work. In practice this is often impractical, but it is a real technique used in database transaction systems.

**Condition 3 — No preemption.** Resources cannot be forcibly taken away from a thread that holds them. The thread must release voluntarily. If the OS or runtime could simply yank a lock away from a stuck thread and give it to another, deadlock would resolve itself. This is also breakable: try-lock with timeout (also called try-acquire) lets a thread give up on acquiring a lock if it doesn't succeed within some period. The thread releases what it holds and backs off, breaking the circular grip.

**Condition 4 — Circular wait.** There exists a set of threads {T1, T2, …, Tn} such that T1 is waiting for a resource held by T2, T2 is waiting for a resource held by T3, and so on, with Tn waiting for a resource held by T1. This forms a cycle in the "waits-for" graph. No cycle means no deadlock. Breaking circular wait is the most practical and widely-used prevention technique.

All four must hold for a deadlock to exist. Identify which conditions your system satisfies, and attack whichever is cheapest to break.

### The classic shape

The canonical deadlock involves two threads and two locks. You can see it play out step by step:

```
Thread 1:                          Thread 2:
  acquire(lock_A)                    acquire(lock_B)
  // ... some work ...               // ... some work ...
  acquire(lock_B)  <-- BLOCKS        acquire(lock_A)  <-- BLOCKS
  // ... more work ...               // ... more work ...
  release(lock_B)                    release(lock_A)
  release(lock_A)                    release(lock_B)
```

Thread 1 holds lock_A and wants lock_B. Thread 2 holds lock_B and wants lock_A. Both block. The waits-for graph is:

```
Thread 1  -->  lock_B  -->  Thread 2  -->  lock_A  -->  Thread 1
```

A cycle. Deadlock.

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant T2 as Thread 2
    T1->>T1: acquire lock_A
    T2->>T2: acquire lock_B
    T1->>T2: needs lock_B, held by Thread 2
    T2->>T1: needs lock_A, held by Thread 1
    Note over T1,T2: circular wait, neither thread can proceed
```

*Each thread holds the lock the other one is blocked on — the cycle is the whole bug.*

This exact scenario happens in real codebases whenever two modules each lock "their own" resource and then call into each other. Module A acquires its lock, then calls a function in Module B, which tries to acquire B's lock. Meanwhile, Module B's code has acquired B's lock and called back into Module A, which tries to acquire A's lock. Neither call can proceed. The program hangs silently.

### Breaking circular wait with global lock ordering

The most reliable prevention technique is to assign a total ordering to all locks in your system and enforce a rule: always acquire locks in ascending order of that ranking, never in descending order.

```
// Global ordering: lock_A < lock_B (A has lower rank than B)

Thread 1 (fixed):                  Thread 2 (fixed):
  acquire(lock_A)                    acquire(lock_A)  // follows order: A < B
  acquire(lock_B)                    acquire(lock_B)
  // ... work ...                    // ... work ...
  release(lock_B)                    release(lock_B)
  release(lock_A)                    release(lock_A)
```

Now both threads acquire in the same order — A first, then B. One of them will win the race for lock_A and proceed. The other will block on lock_A (not on lock_B). No thread is in a position of holding B while wanting A. The cycle is gone.

The two-sentence note on what this fixes: **Global lock ordering breaks Coffman's fourth condition — circular wait — because the strict ordering makes it impossible for thread T1 to hold a lock of higher rank while waiting for one of lower rank, which is the only way a cycle can form.** You can tell deadlock from livelock by symptoms: in a deadlock the thread stacks are frozen on a lock-acquire call and the CPU usage is effectively zero for the stuck threads; in a livelock the threads are actively running (CPU usage is non-trivial) but they keep entering and backing out of the same state with no net forward progress.

### Other ways to break the Coffman conditions

**Try-lock with backoff (attacks hold-and-wait and no-preemption).** Instead of blocking indefinitely on lock acquisition, a thread attempts to acquire a lock and, if it cannot do so immediately, releases all the locks it currently holds, waits for a random or exponential backoff period, and tries the whole sequence again from scratch.

```
loop:
  acquire(lock_A)
  if try_acquire(lock_B, timeout=50ms):
    // got both — do the work
    release(lock_B)
    release(lock_A)
    break
  else:
    // failed — release what we hold, back off
    release(lock_A)
    sleep(random_jitter())
```

This prevents permanent deadlock, but without care it produces livelock — both threads keep acquiring lock_A, failing to get lock_B, releasing, and repeating. The random jitter and exponential backoff are critical to break the symmetry and let one thread succeed.

**Lock timeouts (attacks no-preemption).** Treating failure to acquire within a deadline as an error rather than an infinite wait. The thread detects the timeout, logs a warning or throws an exception, and the system surfaces the potential deadlock rather than hanging silently. This is a detection and recovery approach, not a prevention approach — the deadlock could still form, but its duration is bounded.

### Livelock

Livelock is the ghost of a well-intentioned retry loop. Threads are active, acquiring and releasing locks, making decisions — but those decisions keep landing them back in the same conflicted state. No thread ever blocks permanently; they just never get anything done.

The hallmarks:
- CPU usage is elevated or normal (threads are running)
- No thread is stuck blocked on a lock indefinitely
- No useful state change is occurring
- Log output may show repeated identical lines ("retrying...", "backing off...", "conflict detected...")

The most common cause is symmetric retry logic. If two threads use exactly the same backoff algorithm seeded with the same timing, they will acquire, collide, back off, and re-collide in sync indefinitely. The fix is asymmetry: randomized jitter, priority levels, or a coordinator that grants one thread priority.

Livelock can also emerge from higher-level interactions: two services that each detect the other's presence and politely yield in a way that cancels out, leaving both yielding forever.

### Starvation

Starvation is a fairness failure. The system as a whole makes progress, but some particular thread never gets scheduled to run or never wins a lock it needs. It is not stuck (it can run when scheduled) — it is simply never chosen.

The typical causes:
- A heavily contended lock where some threads consistently lose the race
- A thread scheduler with hard priority levels where high-priority threads always preempt low-priority ones
- A lock implementation that is not fair — most mutexes do not guarantee FIFO ordering; if ten threads compete for the same lock, the same fast-waking threads may consistently win

**Priority inversion** is a related hazard. A high-priority thread H needs a resource held by a low-priority thread L. H cannot run because it is blocked waiting for L. Meanwhile, a medium-priority thread M, which does not need that resource, keeps preempting L and preventing L from finishing its critical section and releasing the resource. H, the highest-priority thread, is effectively the slowest, because M keeps bumping its supplier. The inversion of priority is: H waits on L, and L waits on M, making M implicitly block H. The classic engineering fix is priority inheritance: temporarily boost L's priority to at least H's level while L holds the resource H needs.

### Contention as a spectrum

Contention is not a binary — it exists on a spectrum from negligible to extreme.

```
No contention                                   Maximum contention
     |-----------------------------------------------|
   Single   Few short    Occasional    Frequent       All threads
   thread   bursts       collision     collision    pile on one lock
```

At low contention, a mutex has negligible overhead — the fast path (acquire an uncontested lock) is a handful of CPU instructions. As contention grows, threads spend more time waiting, the effective serialization increases (Amdahl's law tightens its grip), and the probability of deadlock, livelock, and starvation all climb.

The toolkit for easing contention:

- **Shrink the critical section.** Do all the expensive work (I/O, computation, allocation) outside the lock. Acquire the lock only for the minimal state mutation, then release it immediately. The smaller the window, the shorter each thread waits.

- **Fine-grained locks.** Replace one coarse lock protecting a large data structure with multiple locks each protecting a smaller part. Two threads working on different parts of the structure no longer block each other.

- **Sharding.** Divide the data into N independent shards, each with its own lock. Threads hash their work to a shard and contend only with threads that map to the same shard. Contention drops by roughly a factor of N.

- **Lock-free data structures.** Use compare-and-swap (CAS) based algorithms that retry on conflict rather than blocking. These do not deadlock (no lock held) and do not starve in practice (hardware CAS is designed to make progress), but they are complex to implement correctly and still suffer contention-related slowdown under high load.

- **Immutability.** If data never changes, no lock is needed to read it. Many concurrent reads of immutable data are always safe. This is not a contention-reduction technique so much as a contention-elimination technique for the read path.

### Diagnosing a hung program

When a program hangs — no output, no progress, no crash — the first diagnostic move is to take a full thread stack dump. Every major runtime and operating system provides a mechanism:

- POSIX: send SIGQUIT to the process; the JVM prints all thread stacks to stderr
- Java: `jstack <pid>` or `kill -3 <pid>`
- .NET: attach a debugger or use diagnostic tools to dump managed threads
- Go: `SIGQUIT` or setting `GOTRACEBACK=all` in the environment
- Python: `faulthandler.dump_traceback()` or SIGABRT on some builds
- Node.js: `--inspect` flag and attaching a debugger, or sending SIGUSR1

The dump tells you where every thread is blocked. If you see a cluster of threads all waiting to acquire a lock, you have a contention or deadlock candidate. Find the thread that holds the lock those threads want. Then ask: is that thread also waiting for a lock? Trace the chain. If it forms a cycle — thread A waiting on thread B, thread B waiting on thread A (or longer chain) — you have confirmed a deadlock.

Draw the waits-for graph on paper or whiteboard. Nodes are threads. Directed edges go from "this thread" to "the lock this thread is waiting for" to "the thread currently holding that lock." A cycle in this graph is a deadlock.

---

## The workflow (copy this)

Use this procedure when designing any new code that acquires multiple locks, and again when investigating a hang.

**Designing deadlock-free code:**

1. **Enumerate all locks.** Write down every mutex, semaphore, read/write lock, and condition variable in the subsystem you are building. Include implicit locks you did not create but that your code acquires (e.g., a logger that locks internally, a shared cache, a connection pool).

2. **Define a global ordering.** Assign each lock a unique integer rank. Document this ordering somewhere canonical — a comment block, a constants file, a design doc. The rank can reflect the "level" in your architecture: low-level infrastructure locks get low numbers, high-level business-logic locks get high numbers.

3. **Audit every acquisition site.** For every place in the code where your thread holds one lock and acquires another, verify that the newly acquired lock has a higher rank than all currently held locks. Flag any site where it does not.

4. **Fix violations.** Reorder the acquisitions. If the code logic makes reordering impossible (because you need lock B to compute the identity of lock A), redesign the data structure or split the operation so the lower-ranked lock is acquired first.

5. **Add a try-lock backstop where ordering is not feasible.** If a dynamic situation makes compile-time ordering impossible (e.g., you acquire one of two user-supplied resources in arbitrary order), use try-lock with randomized backoff as a fallback. Document clearly that this is a fallback and why ordering is not feasible.

6. **Write the artifact** (see below).

**Diagnosing a hang:**

1. Observe: is CPU usage near zero (deadlock) or elevated but nonproductive (possible livelock)?
2. Take a full thread stack dump.
3. Identify threads blocked on lock acquisition.
4. Find the threads holding those locks. Are they blocked too?
5. Draw the waits-for graph. Look for a cycle (deadlock) or a loop of repeated actions (livelock).
6. If deadlock: identify which Coffman condition you can break. If livelock: add asymmetry to the retry logic.
7. If starvation: check for lock fairness settings, priority imbalances, or a critical section that one thread holds far longer than others.

---

## Produce the artifact

```
=== TWO-LOCK DEADLOCK (broken) ===

Thread 1:                          Thread 2:
  acquire(lock_A)                    acquire(lock_B)   // opposite order!
  acquire(lock_B)  <-- BLOCKS        acquire(lock_A)  <-- BLOCKS
  // work with A and B               // work with A and B
  release(lock_B)                    release(lock_A)
  release(lock_A)                    release(lock_B)

Waits-for graph:
  Thread 1 --[wants B]--> Thread 2 --[wants A]--> Thread 1
  CYCLE DETECTED. This is a deadlock.

=== TWO-LOCK DEADLOCK (fixed via global lock ordering) ===

Global ordering rule: lock_A (rank 1) must always be acquired before lock_B (rank 2).

Thread 1 (fixed):                  Thread 2 (fixed):
  acquire(lock_A)                    acquire(lock_A)   // same order: A first
  acquire(lock_B)                    acquire(lock_B)
  // work with A and B               // work with A and B
  release(lock_B)                    release(lock_B)
  release(lock_A)                    release(lock_A)

Waits-for graph after fix:
  One thread holds lock_A. The other blocks on lock_A (not on lock_B).
  No thread holds lock_B while wanting lock_A. No cycle possible.

=== WHICH COFFMAN CONDITION THIS BREAKS ===

The fix breaks Condition 4: Circular Wait.
By enforcing a strict global acquisition order, it is structurally impossible
for T1 to hold a higher-ranked lock while waiting for a lower-ranked one.
This makes a cycle in the waits-for graph impossible.
(Conditions 1, 2, and 3 are still present — mutual exclusion is maintained,
threads still hold-and-wait, and locks are not preempted.)

=== DEADLOCK vs. LIVELOCK: SYMPTOM CHECKLIST ===

  Deadlock symptoms:
    [ ] Program hangs with zero forward progress
    [ ] CPU usage is near zero for the stuck threads
    [ ] Thread stack dump shows threads blocked on lock acquire
    [ ] Waits-for graph contains a cycle

  Livelock symptoms:
    [ ] Program hangs with zero forward progress
    [ ] CPU usage is elevated — threads are actively running
    [ ] Logs show repeated identical retry/backoff messages
    [ ] No thread is permanently blocked; they keep acquiring and releasing
    [ ] Waits-for graph has no cycle — threads just never converge

=== YOUR LOCK ORDERING TABLE (fill this in) ===

  Rank | Lock name        | Protects
  -----|------------------|-------------------------
   1   | <lowest-level>   | <what it guards>
   2   | ...              | ...
   N   | <highest-level>  | <what it guards>

Acquisition rule: always acquire in ascending rank order within a single thread.
```

---

## Pitfalls

**Pitfall 1: "I'll add a timeout and retry, that fixes deadlock."**
The tell: the code acquires lock_A, tries to acquire lock_B with a 100ms timeout, and on failure releases lock_A and immediately retries. Two threads doing this in lockstep will keep colliding on every attempt — a textbook livelock. There is no forward progress and the CPU may be running hot.
Fix: Add randomized jitter to the backoff interval and cap the number of retries. Log when the cap is reached so you know the system is in trouble. Better yet, redesign to use global lock ordering so the retry is never needed.

**Pitfall 2: "A deadlock would crash the program, I'd know about it."**
The tell: the production service is "running" — the process is alive, healthchecks pass (if they are handled by a different thread), but no requests are completing. Response time is infinite. Nobody notices for hours.
Fix: Understand that deadlock is a silent hang, not an exception. Add watchdog threads or application-level timeout logic that fires an alert if work items have not completed within a reasonable bound. Never rely on the process dying as your deadlock detector.

**Pitfall 3: "Deadlock only happens when you have exactly two locks."**
The tell: a code review only checks pairs of locks. A three-way deadlock — thread 1 holds A wants B, thread 2 holds B wants C, thread 3 holds C wants A — goes unnoticed. Also: a thread pool can deadlock on itself if all threads in the pool are waiting for a task result that requires a free thread from the same pool to execute (this is a resource deadlock with the pool as the resource).
Fix: The waits-for graph approach generalizes to any number of participants. Cycle detection works the same for three nodes as for two. For thread-pool deadlocks, never submit work to a pool from inside a task running on that pool if the submission can block waiting for the inner task to complete.

**Pitfall 4: "Random sleeps in the retry loop will fix the livelock."**
The tell: `Thread.sleep(new Random().nextInt(100))` is added as a quick fix. It reduces collision probability but does not eliminate it; under load, the random intervals may still overlap frequently enough to starve progress.
Fix: Use exponential backoff (double the sleep interval on each failure, up to a cap). This causes threads to spread out over time even if they started in sync. Combine with a small, deterministic per-thread offset (e.g., derived from thread ID) to break symmetry structurally rather than probabilistically.

**Pitfall 5: "More locks means more safety."**
The tell: a developer wraps every individual field and method in its own lock, reasoning that finer granularity is always better. The code now has dozens of locks. The probability of acquiring multiple locks and ordering them correctly in every code path scales with the square of the lock count. One missed ordering in one call path is enough.
Fix: Fewer, well-documented locks are usually safer than many poorly-tracked ones. Document the ownership model: which lock protects which data, and what the global ordering is. The ordering table in the artifact section is the minimum viable version of this documentation.

**Pitfall 6: "Starvation is an edge case I don't need to worry about."**
The tell: a long-running background task holds a lock for extended periods. Short foreground tasks queue up waiting for it. The background task is latency-tolerant; the foreground tasks are user-facing. Priority inversion, or simply unfair scheduling, means users wait indefinitely.
Fix: Keep critical sections short (see "shrink the critical section" in the contention toolkit). Use lock implementations that offer fairness (FIFO ordering for waiters) when starvation is a real concern. Consider separate locks for background versus foreground work, or split the data structure so they do not share a lock.

---

## Terms used

- **Deadlock** — A situation where two or more threads are each waiting for a resource held by another in the group, forming a cycle in the waits-for graph. No thread in the cycle will ever make progress. Progress is permanently zero for the involved threads.

- **Coffman conditions** — The four necessary and jointly sufficient conditions for deadlock: mutual exclusion, hold-and-wait, no preemption, and circular wait. All four must hold simultaneously for deadlock to occur. Removing any one prevents it.

- **Mutual exclusion** — The property that a resource (typically a lock or mutex) can be held by only one thread at a time. A prerequisite for protecting shared state from data races.

- **Hold-and-wait** — A thread holds at least one resource while waiting to acquire additional resources currently held by other threads.

- **No preemption** — Resources cannot be forcibly taken from a holding thread; the thread must release them voluntarily. Most mutexes have this property.

- **Circular wait** — A cycle in the waits-for graph: thread T1 waits for something held by T2, T2 waits for something held by T3, …, Tn waits for something held by T1.

- **Lock ordering** — A globally agreed total order on all locks in a system. Threads always acquire locks in ascending order, never acquiring a lower-ranked lock while holding a higher-ranked one. This breaks the circular-wait condition and makes deadlock impossible.

- **Livelock** — A failure mode where threads are actively running and making decisions but producing no net forward progress, typically because their responses to each other keep landing them in the same conflicted state. Distinguished from deadlock by elevated CPU activity and lack of blocked-on-lock stack frames.

- **Starvation** — A fairness failure where the overall system makes progress but a specific thread is consistently denied access to a resource it needs, potentially forever. No cycle is required; the thread is simply never chosen.

- **Priority inversion** — A hazard where a high-priority thread is effectively blocked by a low-priority thread that holds a resource the high-priority thread needs, while a medium-priority thread keeps preempting the low-priority thread and preventing it from releasing the resource.

- **Contention** — The situation where multiple threads compete for the same lock (or resource) simultaneously. Low contention means threads rarely conflict; high contention means threads frequently wait. Contention increases latency and can amplify all three no-progress failure modes.

- **Try-lock** — A non-blocking lock acquisition attempt that returns immediately with a success/failure indicator rather than blocking indefinitely. Used to implement timeout-based or backoff-based deadlock avoidance.

- **Sharding** — Dividing a shared data structure into N independent partitions, each protected by its own lock, so that threads operating on different partitions do not contend with each other. Reduces contention by roughly a factor of N.

- **Critical section** — The code region between lock acquisition and lock release where shared state is accessed. Only one thread (per lock) can be inside a given critical section at a time. The critical section should be as short as possible to minimize contention and reduce the window for failures.

- **Mutex** — Mutual exclusion lock. A synchronization primitive that allows only one thread to hold it at a time; other threads attempting to acquire it block until it is released.

- **Lock** — General term for a synchronization mechanism that restricts concurrent access to a resource. Mutexes, read/write locks, and semaphores are all types of locks.

- **Atomic operation** — An operation that appears instantaneous and indivisible to all other threads. Cannot be partially observed or interrupted. Compare-and-swap (CAS) is the foundational atomic operation for lock-free algorithms.

- **Lock-free** — A class of concurrent algorithms that use atomic operations (typically CAS) rather than mutexes to coordinate access. Deadlock is impossible (no thread holds a lock that another needs), but the code is significantly harder to write correctly.

- **Thread** — A unit of execution that shares an address space with other threads in the same process. Threads share memory, making coordination necessary — and deadlock possible.

- **Preemption** — The act of forcibly suspending a running thread to give another thread CPU time. Preemptive schedulers can interrupt any thread at any point; cooperative schedulers rely on threads voluntarily yielding.

- **Waits-for graph** — A directed graph used to detect deadlock. Nodes are threads (or resources). An edge from thread T to lock L means T is waiting for L. An edge from lock L to thread T means T currently holds L. A cycle in this graph means deadlock.

---

## Going deeper

**Read:**
- The original Coffman et al. paper ("System Deadlocks," 1971) is short and accessible. Reading it gives you the precise formulation — four conditions stated as necessary and sufficient — rather than a paraphrase.
- Operating systems textbooks (Silberschatz, Galvin & Gagne; Tanenbaum) have full chapters on deadlock with cycle-detection algorithms, banker's algorithm for avoidance, and detection-and-recovery approaches.
- Java Concurrency in Practice (Goetz et al.) has a chapter on lock ordering with worked examples in Java that translate directly to any language with explicit mutexes.

**Practice:**
- Write the two-thread, two-lock deadlock in a language you know. Run it. Confirm it hangs. Then reorder the acquisitions and confirm it no longer hangs. This visceral experience — watching a process freeze — is more memorable than any description.
- Add a watchdog thread that prints a heartbeat every second. Run the deadlocked version. Observe that the watchdog keeps printing even as the worker threads are stuck.
- Deliberately create a livelock by adding try-lock with immediate retry (no jitter) and verifying that CPU usage is high but no work is done. Then add exponential backoff and observe progress resume.

**Bridge to Rung 8 — Message Passing (Actors and CSP):**
Every failure mode in this lesson — deadlock, livelock, starvation — exists because threads share mutable state and use locks to coordinate access to it. The next rung asks a different question: what if you didn't share mutable state at all? The actor model and CSP (Communicating Sequential Processes) replace shared memory with message passing: each actor owns its state privately and communicates only by sending messages to other actors' mailboxes. Because no actor directly touches another's memory, and because there are no shared locks to order incorrectly, the entire Coffman-condition analysis does not apply. You trade lock-ordering headaches for a different set of challenges — backpressure, message ordering, mailbox overflow, and supervision when actors crash — but you leave deadlock, livelock, and priority inversion mostly behind. That is Rung 8.
