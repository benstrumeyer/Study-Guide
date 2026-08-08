# Locks, Mutexes, and Atomics

> **Now that you can see the races, here's how you forbid them** — and how the cure carries its own price.

**Tier:** Intermediate  ·  **Lesson handle:** For a shared counter, the atomic-increment solution with a written explanation of why a mutex would be overkill; for a "move $X from A to B" transfer, the critical section written out and the one slow operation you must not do while holding the lock.

---

## Intuition

Picture a single-stall office bathroom. There is one key hanging on a hook by the door.

The rule is simple: if you want in, you take the key. If the key is gone, you stand in the hall and wait. When the current occupant comes out, they hang the key back up, and the next person in line takes it.

Nobody draws up a schedule. Nobody negotiates. The rule is physical: there is one key, so there is at most one person inside at any moment. Everything that happens inside the bathroom is private. The person outside cannot see what's happening in there, cannot reach in, cannot change anything. When they finally get in, the room is in the exact state the previous person left it — toiletry kit closed, counter dry — because the previous person had uninterrupted, exclusive access until they were done.

That is a mutex. The bathroom is your shared data. The key is the lock. "Taking the key" is acquiring the lock. "Hanging the key back up" is releasing it. The set of things you do while you hold the key is your critical section.

The analogy extends: if you decide to have a long phone call inside the bathroom, everyone else waits. If there's only one bathroom on the floor and thirty people need it, you have a bottleneck even if individuals move fast. And if two people try to hand each other their respective keys before entering — "you go first," "no you go first" — forever, you have a deadlock. (That last failure mode is what Rung 7 is about.)

Before you can think about the costs, though, you need to understand what the lock is actually doing inside the machine.

---

## What's Actually Happening

### The mutex: one holder at a time

A mutex (from "mutual exclusion") is a synchronization object provided by your OS or runtime. It has two operations: **acquire** (sometimes called `lock`) and **release** (sometimes called `unlock`).

When a thread calls `acquire`:
- If no other thread holds the mutex, the call succeeds immediately and the thread becomes the holder.
- If another thread holds it, the calling thread is put to sleep by the OS — it is descheduled, consuming no CPU — and will be woken again only when the mutex is released.

When the holder calls `release`, the mutex is freed. The OS picks one of the waiting threads (the choice of which one varies by implementation; you generally cannot assume FIFO), wakes it, and that thread becomes the new holder.

This is the full picture: a mutex is not magic, it is a kernel-backed queue of waiting threads plus a flag saying who currently holds it.

The code structure is always the same:

```
acquire(mutex)
  ... critical section: reads and writes to shared data ...
release(mutex)
```

Everything between `acquire` and `release` is the critical section. While you're in it, you have exclusive access to whatever the mutex guards. No other thread can enter its own critical section guarded by the same mutex.

### The unforgiving contract: every access, same lock

Here is the subtlety that trips up experienced developers, not just beginners. A mutex only protects you if **every** thread that touches the shared data holds the same lock before touching it — including threads that only read.

If thread A takes the mutex before writing, but thread B reads the data without taking the mutex, then B can read halfway-written state. The mutex provided zero protection against that race because B never asked for the key.

The contract is not "writers take the lock." The contract is: **the mutex is the only gate to this data. Every access — read or write — goes through the gate.** If anyone tunnels under the fence, the fence means nothing.

This sounds obvious but in practice it breaks down in large codebases where a variable is passed by reference into a helper function that has no idea a mutex is supposed to be in play. Encapsulation (wrapping the data and its lock together in a class or module) is the practical fix: callers can't access the data except through methods that take the lock.

### The family: different locks for different problems

A plain mutex is the blunt instrument. Real concurrent systems have several variants, each optimized for a different shape of access pattern.

**Read/write lock (rwlock)**

Plain mutexes are pessimistic: they treat every access as potentially destructive. But reads don't conflict with each other — two threads reading the same value simultaneously cause no harm. A read/write lock encodes this distinction:

- Multiple threads may hold the **read lock** simultaneously — they are all reading, no writes in progress.
- Only one thread may hold the **write lock** — it has exclusive access; no readers, no other writers.

The payoff is real when your data is read far more often than it's written: a configuration object loaded at startup, a routing table updated once a minute but consulted thousands of times per second. Under a plain mutex, all those concurrent reads serialize unnecessarily. Under an rwlock, readers proceed in parallel; only the occasional writer causes a pause.

The cost: rwlocks are heavier than plain mutexes. The bookkeeping to track reader count and mediate the read-to-write transition is nontrivial. For write-heavy workloads, or for critical sections so short that the overhead dominates, a plain mutex can actually outperform an rwlock.

**Semaphore**

Where a mutex has exactly one permit — you have it or you don't — a semaphore has N permits. It is initialized with a count, and each `acquire` decrements it; each `release` increments it. When the count reaches zero, new acquirers block.

The canonical use case is a resource pool: a database connection pool with at most 20 connections, a rate limiter capped at 5 concurrent outbound calls, a thread pool slot tracker. The semaphore is not guarding shared data in the mutex sense — it is controlling access to a finite set of things.

```python
import threading

db_pool = threading.Semaphore(20)   # at most 20 concurrent connections

def handle_request():
    with db_pool:                   # blocks here if 20 are already checked out
        conn = acquire_connection()
        conn.query(...)
```

A semaphore with count 1 behaves like a mutex, but the two are conceptually distinct: a mutex has ownership (only the thread that acquired it should release it), while a semaphore does not (one thread can release a permit that a different thread acquired). This distinction matters for correctness and for detecting bugs.

**Condition variable**

Sometimes you don't just want exclusive access — you want to wait until some condition is true before proceeding. A busy loop works:

```
while (queue.isEmpty()) {
  // spin
}
```

But spinning wastes an entire CPU core. A condition variable solves this: a thread can sleep until it is explicitly notified.

The canonical pattern:

```
acquire(mutex)
while (!predicate()) {        // ← must be a loop, not an if
  condVar.wait(mutex)         // ← atomically releases mutex and sleeps
}
// predicate is now true, we hold the mutex, proceed
...
release(mutex)
```

When another thread changes the state that makes the predicate true, it calls `condVar.notify()` (wake one waiter) or `condVar.notifyAll()` (wake all waiters), and the sleeping thread resumes.

Two things to notice: the `wait` call atomically releases the mutex and parks the thread, which prevents the race where the notify arrives between the predicate check and the sleep. And the predicate must be re-checked in a loop because of **spurious wakeups** — condition variables are allowed by their specification to wake a thread for reasons unrelated to a genuine notify. If you check once with an `if` and the wakeup was spurious, you proceed with the predicate still false.

### Atomics: hardware-backed single-location operations

A mutex protects a critical section of arbitrary length. But often the critical section is a single operation: increment a counter, swap a pointer, compare-and-swap a value. For these, the hardware offers a cheaper alternative: **atomic operations**.

Modern CPU instruction sets include instructions that perform a read-modify-write as a single, indivisible hardware operation. The classic example is `fetch_and_add`: read the current value, add a number, write the new value — all in one instruction that cannot be interrupted by another core mid-execution. The memory bus is locked for that one instruction's duration. No thread can observe an intermediate state.

This is what "atomic" means: the operation is the smallest possible unit. It cannot be split. There is no interleaving to forbid because there is no gap for another thread to step into.

The practical upshot for a shared counter:

```python
# Python-ish pseudocode
import threading

counter = AtomicInteger(0)

def worker():
    for _ in range(100_000):
        counter.fetch_add(1)          # single atomic instruction, no lock needed

threads = [threading.Thread(target=worker) for _ in range(10)]
for t in threads: t.start()
for t in threads: t.join()

assert counter.value == 1_000_000    # always correct
```

Compare to a mutex solution for the same problem:

```python
counter = 0
mutex = threading.Lock()

def worker():
    global counter
    for _ in range(100_000):
        with mutex:
            counter += 1
```

Both are correct. The atomic version is faster because it avoids OS-level lock acquisition overhead, thread sleeping, and context switches. For a pure counter, the atomic is strictly better.

### The hard boundary of atomics: one location at a time

Here is where beginners over-apply atomics and introduce subtle bugs. An atomic operation is guaranteed only for a **single memory location**. The instant you need two locations to change together — as a unit — you are outside what atomics can do.

Imagine a bank account transfer: move $100 from Account A to Account B.

```
A.balance -= 100
B.balance += 100
```

These are two separate memory locations. Even if both lines are individually atomic, another thread could observe the state between them: A already decremented, B not yet incremented. Money has temporarily vanished from the system. Depending on the context (a balance check, a statement generation, another transfer) this produces wrong results.

You cannot solve this with two separate atomics. You need a mutex that wraps both operations together into a single critical section:

```
acquire(account_mutex)
A.balance -= 100
B.balance += 100
release(account_mutex)
```

Now no other thread can observe the intermediate state. The pair is atomic at the program level, even if each line is not atomic at the hardware level.

This is the dividing line you carry forward:
- **Single location, simple read-modify-write**: use an atomic.
- **Multiple locations or a sequence of operations that must appear as one**: use a mutex.

### The costs: serialization, waiting, and the deadly hold

Locks work. But they are not free, and understanding their costs is what separates competent concurrent programmers from excellent ones.

**Serialization and Amdahl's law**

Every line of code inside a critical section can only execute on one thread at a time. No matter how many cores your machine has, the locked fraction of your code runs sequentially. Gene Amdahl formalized this in the 1960s.

The intuition: if 10% of your program must run inside a lock (sequentially), then even with infinite cores — even if the remaining 90% scales perfectly — your maximum speedup is bounded. You cannot run the sequential 10% any faster by adding cores; it still takes the same wall-clock time. The more time you spend inside locks, the lower your ceiling.

This is why "just put a lock around everything" is the wrong answer to concurrency. It works for correctness. It is often a disaster for performance. The universal lever is: **shrink the critical section**. Every line you move outside the lock is a line that can now run in parallel.

**Waiting and contention**

When many threads compete for the same lock, most of them are sleeping at any given moment. This is called **contention**. High contention means:
- Threads that could be doing work are idle.
- Cache lines bounce between cores as the mutex ownership transfers (hardware-level overhead you can't control).
- The OS spends time waking and scheduling threads.

Reducing contention is often more important than micro-optimizing the code inside the critical section. Strategies include: splitting one coarse-grained lock into several fine-grained locks covering different portions of the data (lock sharding), using lock-free data structures for hot paths, or redesigning the architecture to avoid sharing state (Rung 8's territory).

**The deadly move: holding a lock during slow work**

This is the single most important operational anti-pattern to internalize.

Suppose your critical section looks like this:

```
acquire(mutex)
result = database.query("SELECT ...")   # this takes 200ms
sharedCache[key] = result
release(mutex)
```

You have just turned a 200ms network round-trip into a 200ms embargo on every other thread that needs this lock. If ten threads need the lock, the last one waits up to 2 seconds just because you kept the mutex alive across a database call.

The fix is always the same pattern: do the slow work outside the lock, then take the lock only for the fast memory operation at the end.

```
result = database.query("SELECT ...")   # slow work, NO lock held
acquire(mutex)
sharedCache[key] = result               # fast memory write, WITH lock
release(mutex)
```

This works because the slow work is reading from an external system into a local variable — that local variable is thread-owned, not shared, so no protection is needed. Only the moment you write the result into shared state do you need the lock, and that write is microseconds.

The general rule: **a lock should guard a memory invariant, not a workflow**. If your workflow includes I/O, network calls, file reads, sleeps, or any other slow operation, those belong outside the critical section. The lock covers only the final touch of shared memory.

### The spectrum: coarse to fine to lock-free

It helps to picture a spectrum of approaches:

**One big lock** (coarse-grained): a single mutex for all shared state. Simplest to reason about, hardest to break, but maximum serialization. Correct. Often the right starting point. Frequently the performance bottleneck in production.

**Multiple fine-grained locks**: one mutex per data structure, per map bucket, per object. Readers of different shards can proceed in parallel. More complex: you need to be careful about lock ordering when you need two locks at once (Rung 7 goes deep here). Lower contention, higher throughput.

**Lock-free with atomics**: no mutex at all; all synchronization via hardware atomic instructions. Maximum throughput for the operations they support, but limited to single-location operations. Harder to reason about correctly. Not always faster — the cache pressure from atomic operations on a hot location can be worse than a well-designed mutex under low contention.

Matching the approach to the problem:
- Initializing a shared config once: a simple atomic flag or a once-initialization primitive.
- A shared counter (metrics, request count): atomic increment.
- A shared cache or map: rwlock if reads dominate; plain mutex otherwise.
- A transaction touching multiple records: mutex covering all touched records together.

---

## The Workflow (copy this)

**Goal:** protect shared state with the lightest primitive that correctly covers the invariant, and keep slow work outside the lock.

**Step 1 — Identify what needs protection.**
Write down the shared mutable state. Not "the class" or "the module" — the specific fields or data structures that multiple threads touch. If you can't name them precisely, you can't protect them precisely.

**Step 2 — Define the invariant.**
What must be true about this data at all times (from the outside world's perspective)? For a bank transfer: "the sum of all balances is constant." For a cache: "every value in the cache matches its authoritative source." The invariant tells you what must be atomic — what cannot be observed half-done.

**Step 3 — Choose the primitive.**
- One field, simple increment/decrement/swap: **atomic**.
- Multiple fields that must change together, or a sequence of reads-then-writes: **mutex**.
- Data read far more than written: **rwlock**.
- Finite resource pool: **semaphore**.
- "Wait until the queue is non-empty": **condition variable**.

**Step 4 — Draw the critical section boundary.**
Write `acquire` and `release` as comments first. Put only the memory operations inside. Ask: "does anything between these two lines involve I/O, a network call, a file read, a sleep, or a call to unknown code that might block?" If yes, move it outside.

**Step 5 — Verify every access path.**
Walk every code path that reads or writes the guarded data. Every one of them must take the lock. A single unguarded read is a hole in the fence.

**Step 6 — Test under contention.**
A race condition won't reproduce under gentle load. Run your critical section with many threads simultaneously. Use a thread sanitizer (e.g., `-race` in Go, ThreadSanitizer in Clang/GCC) if your language/runtime provides one — it instruments memory accesses and flags unsynchronized access.

---

## Produce the Artifact

Two concrete examples. Copy, adapt, and annotate for your own codebase.

```
=================================================================
ARTIFACT 1: Shared Counter — use an atomic, not a mutex
=================================================================

PROBLEM:
  Ten worker threads each increment a shared counter 100,000 times.
  A plain counter (read-modify-write) is not atomic; use hardware atomics.

WRONG (data race):
  counter = 0
  worker():
    repeat 100,000 times:
      counter = counter + 1     ← three steps, can interleave

RIGHT (atomic):
  counter = AtomicInt(0)
  worker():
    repeat 100,000 times:
      counter.fetch_add(1)      ← one indivisible hardware instruction

WHY NOT A MUTEX HERE:
  A mutex would also be correct, but it serializes 10 threads on every
  increment. The lock acquisition overhead alone can be 50–100x the cost
  of the increment itself. The atomic is correct AND faster because the
  entire operation fits in one hardware instruction — there is no gap to
  protect against.

INVARIANT:
  At any observable point, counter == (total completed increments across
  all threads). Atomics guarantee this because no thread can observe a
  partial add.

=================================================================
ARTIFACT 2: Account Transfer — you need a mutex, not an atomic
=================================================================

PROBLEM:
  Move $100 from Account A to Account B.
  The invariant: total money in the system never changes.

WHY ATOMICS FAIL HERE:
  Two separate memory locations (A.balance and B.balance) must change
  together. Even two independent atomic operations leave a gap between
  them where the sum is wrong. Another thread reading during that gap
  sees money destroyed.

THE CRITICAL SECTION:
  acquire(transfer_mutex)
    ── FAST MEMORY OPS ONLY INSIDE HERE ──────────────────────
    if A.balance < 100:
      release(transfer_mutex)
      return Error("insufficient funds")
    A.balance -= 100
    B.balance += 100
    ── END OF CRITICAL SECTION ───────────────────────────────
  release(transfer_mutex)

INVARIANT:
  At all times: sum(all balances) is constant.
  The mutex guarantees no thread observes the state between the two lines.

THE DEADLY ANTI-PATTERN (never do this):
  acquire(transfer_mutex)
    result = auditLog.write(...)    ← SLOW: disk/network I/O
    A.balance -= 100
    B.balance += 100
  release(transfer_mutex)

  This holds the mutex for the duration of a disk write. Every other
  transfer in the system queues behind a filesystem call. Instead:

CORRECT PATTERN — slow work outside, fast write inside:
  audit_record = buildAuditRecord(A, B, 100)   ← build locally, no lock
  auditLog.write(audit_record)                  ← I/O, no lock
  acquire(transfer_mutex)
    A.balance -= 100                            ← fast, lock held
    B.balance += 100                            ← fast, lock held
  release(transfer_mutex)
  // Note: in a real system, audit logging and balance change would need
  // to be transactional together — but the principle holds: minimize
  // the locked window to only the memory operations.

=================================================================
```

---

## Pitfalls

**Pitfall 1: Lock the data, not the method**

The tell: you wrap every public method of a class in a lock, proud of your discipline — but one of those methods calls another, and halfway through you realize a background thread read the field directly through a reference you handed out.

Fix: the lock protects **data**, not **methods**. Every access to the shared field — whether through a getter, a helper, a passed-in reference, or a direct field access — must go through the same lock. Encapsulate the data with its lock so callers cannot bypass the gate. Never hand out a raw reference to guarded data.

**Pitfall 2: One big lock serializes your system**

The tell: you have a single "God mutex" covering all shared state. The system is correct but slow. Profiling shows threads spending most of their time blocked on lock acquisition. Throughput barely improves when you add cores.

Fix: profile first to confirm this is the bottleneck. Then consider splitting the lock — one mutex per independent data structure, or lock sharding (a map with 16 buckets each having its own lock reduces contention by ~16x for independent keys). Shrink critical sections so less time is spent inside the lock. Be aware that fine-grained locking introduces lock ordering requirements (Rung 7).

**Pitfall 3: Atomics scale to anything**

The tell: you have a cache that maps string keys to structs. You replace the mutex with an atomic pointer swap. It works under light load. Under high concurrency, you see corrupted lookups — a key maps to the wrong value, or a lookup crashes.

Fix: atomics operate on a single machine word. A map is not a machine word. Concurrent reads and writes to a map structure involve many memory locations. No atomic primitive covers that. Use an rwlock for a read-heavy map, a concurrent map provided by your standard library, or an immutable snapshot pattern. Reserve atomics for truly single-location state: flags, counters, version numbers, single pointers.

**Pitfall 4: Holding the lock during the database call (or any slow work)**

The tell: latency spikes in production correlate with database slowdowns, even though the database is rarely at fault. Thread dumps show dozens of threads blocked on a single mutex. The lock holder is mid-way through a network call.

Fix: restructure as shown in the artifact — do all slow work into local variables first, then acquire the lock only for the fast memory write. As a rule: if anything between `acquire` and `release` can take more than a few microseconds, it should be outside.

**Pitfall 5: Recursive re-acquire causes self-deadlock**

The tell: a method takes a lock, then calls a helper that also tries to take the same lock. The thread blocks waiting for itself. The program hangs with no visible contention from other threads.

Fix: standard mutexes are not re-entrant — a thread cannot acquire a lock it already holds. Either use a **reentrant lock** (which counts acquisitions per thread and requires matching releases), or refactor so the helper takes the lock itself and the outer method calls a private unlocked version. Reentrant locks hide logic bugs, so prefer the refactor.

**Pitfall 6: Condition variable without a predicate loop**

The tell: you use an `if` instead of `while` around the predicate check before `condVar.wait`. Under load, your consumer thread occasionally processes items from an empty queue, or wakes and skips items.

Fix: always loop. The specification of condition variables permits **spurious wakeups** — a thread may be woken for reasons unrelated to your `notify` call. If you check the predicate once with `if` and the wakeup was spurious, you proceed with the predicate still false. The `while` loop re-checks and goes back to sleep. This is not optional or defensive; it is required by the contract of condition variables.

---

## Terms Used

- **Mutex**: A synchronization primitive allowing at most one thread to hold it at a time. Acquiring a mutex grants exclusive access to the data it guards; all other acquirers block until it is released.

- **Lock**: The act of acquiring a mutex or similar primitive; also used informally to mean the mutex itself. "Taking the lock" and "acquiring the mutex" mean the same thing.

- **Critical section**: The region of code between a lock acquisition and its release. Only one thread executes in a critical section guarded by a given mutex at any time.

- **Read/write lock (rwlock)**: A lock allowing many concurrent readers or exactly one writer, but not both. More efficient than a plain mutex for read-heavy workloads.

- **Semaphore**: A synchronization primitive initialized with a count N. Each acquire decrements the count (blocking at zero); each release increments it. Used to limit access to a finite pool of resources.

- **Condition variable**: A synchronization primitive that allows a thread to atomically release a mutex and sleep until another thread signals that a predicate may have changed. Must always be checked in a loop due to spurious wakeups.

- **Spurious wakeup**: A wakeup from a condition variable `wait` call that was not caused by an explicit `notify`. Allowed by specification; handled by re-checking the predicate in a loop.

- **Reentrant lock**: A mutex that tracks which thread holds it and allows that thread to acquire it again without deadlocking. Each acquisition increments a counter; each release decrements it; the lock is freed when the count reaches zero.

- **Atomic operation**: A hardware-backed read-modify-write that executes as a single, indivisible instruction. No other thread can observe an intermediate state. Examples: fetch-and-add, compare-and-swap.

- **Lock-free**: An algorithm or data structure that achieves thread safety using atomic operations rather than mutexes. Does not necessarily mean no blocking — it means no operating-system locks are held.

- **Amdahl's law**: The observation that the maximum speedup of a parallel program is bounded by its sequential fraction. If a fraction S of execution is serialized (e.g., inside a lock), the speedup with N cores is at most 1 / (S + (1-S)/N). As N grows, the limit approaches 1/S.

- **Serialization (of execution)**: Forcing operations that could in principle run in parallel to run sequentially, typically because a lock allows only one holder at a time. Distinct from serialization of data (encoding data for storage/transmission).

- **Contention**: The condition where multiple threads compete for the same lock simultaneously. High contention increases wait time, reduces throughput, and can cause cache-line thrashing.

- **Shared state**: Data that can be read or written by more than one thread. Shared mutable state is the primary source of race conditions and requires synchronization.

- **Mutable state**: Data whose value can change after it is created. Mutable state shared between threads requires protection; immutable state can be freely shared without locks.

- **Data race**: A specific, formal bug: two threads access the same memory location concurrently, at least one access is a write, and no synchronization is used. A data race produces undefined behavior in most compiled languages.

- **Race condition**: A broader category: a bug where the correctness of a program depends on the relative timing or interleaving of operations. Data races are a subset; you can have a race condition without a data race (e.g., a TOCTOU bug with proper locks but incorrect check-then-act logic).

- **Invariant**: A condition that must always be true about a data structure or system from the perspective of any observer. Mutexes protect invariants by preventing partial updates from being observed.

- **Atomicity**: The property of an operation that either fully completes or has no effect — it cannot be observed in an intermediate state. Mutexes provide atomicity over a critical section; hardware atomics provide atomicity over a single instruction.

---

## Going Deeper

**Read:**
- The "Little Book of Semaphores" by Allen Downey (freely available) — works through classic synchronization problems (producer-consumer, dining philosophers, readers-writers) with condition variables and semaphores, building intuition through puzzles.
- The Go memory model documentation — a crisp, formal treatment of what "happens-before" means and why it matters for atomics and mutexes, applicable beyond Go.
- "Java Concurrency in Practice" chapters on the Java memory model and the costs of synchronization — the examples are Java but the principles are universal.

**Practice:**
- Implement a bounded blocking queue: a queue with a maximum capacity, where `enqueue` blocks when full and `dequeue` blocks when empty. You need a mutex, two condition variables (one for "not full," one for "not empty"), and the predicate-loop pattern. This is the hardest correct single-mutex program most developers write.
- Benchmark a shared counter under four implementations: (1) no synchronization (wrong), (2) mutex, (3) atomic, (4) thread-local accumulation with a final atomic merge. Observe how throughput and correctness change across each.
- Take a piece of code you've written that has a critical section and time how much of the total execution time is spent inside the lock. This is your locked fraction S. Plug it into Amdahl's formula and compute your theoretical maximum speedup. It is usually lower than you expect.

**Bridge to Rung 7:**
Locks solve the race condition problem from Rung 5. But they introduce a new family of failures that have nothing to do with racing and everything to do with waiting. What happens when thread A holds lock 1 and waits for lock 2, while thread B holds lock 2 and waits for lock 1? Neither can proceed. Neither will ever proceed. The system is frozen — not crashing, not erroring, just permanently stuck. This is deadlock, and it is entirely caused by the solution (locks) you just learned. Rung 7 maps out the full taxonomy of no-progress failures — deadlock, livelock, starvation — and gives you the tools to reason about, detect, and prevent them.
