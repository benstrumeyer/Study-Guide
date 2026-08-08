# L05 — Shared State and the Race Condition

> **`count++` is not one step, and that's where correctness goes to die**: the moment two threads share mutable memory, operations you assume are atomic split into sub-steps that can interleave in ways that silently lose work — with no error, no crash, and no reliable way to catch it in testing.

**Tier:** Intermediate  ·  **Lesson handle:** A step-by-step register-level trace of two-thread `count++` that loses an update, plus a one-sentence data-race-vs-race-condition distinction with a concrete race condition that contains no data race.

---

## Intuition

Picture a whiteboard in an office break room. The team is tracking how many coffees have been brewed today. The rule is simple: every time someone makes a coffee, they walk up, read the number, add one in their head, and write the new total back.

Now imagine Alice and Bob both decide to make coffee at the same time. Here is what actually happens:

1. Alice walks up and reads the board: it says **6**.
2. Bob walks up and reads the board: it also says **6**. (Alice hasn't written yet.)
3. Alice calculates 6 + 1 = 7. She writes **7** on the board.
4. Bob calculates 6 + 1 = 7. He writes **7** on the board, overwriting Alice's 7.

The board now says **7**. Two coffees were made. The board should say **8**. One update vanished without a trace. Nobody erased anything maliciously. Nobody made an arithmetic mistake. The process itself was broken: read-then-write is not an atomic operation when two actors share the same resource.

This is the lost update. It is the oldest and most pervasive bug in concurrent programming, and it lives inside every single line of code that looks like `count++`.

The cruelty of this failure mode is that it is timing-dependent. If Alice had been even one second faster — if she had written **7** before Bob ever glanced at the board — the count would be correct. The bug only surfaces during a narrow window of overlap. In a real program running millions of instructions per second, that window might open once every few hours under heavy load, and close in microseconds. It will not appear in your unit tests. It will not appear in your staging environment. It will appear in production, on your busiest day, and leave no stack trace.

---

## What's actually happening

### `count++` is three steps

In almost every language and on almost every architecture, the statement `count++` compiles down to three distinct machine-level operations:

1. **Read**: load the current value of `count` from memory into a CPU register.
2. **Add**: increment the value in the register (register = register + 1).
3. **Write**: store the new value from the register back to memory.

The CPU executes these steps sequentially within a single thread. But the operating system's scheduler can pause a thread between any two of these steps and hand the CPU to another thread. There is no rule that says "finish the whole increment before you get preempted." The scheduler does not know or care that your three instructions are logically one operation. It sees instructions, not intentions.

This is the fundamental mismatch. Your mental model of `count++` is a single, indivisible action. The hardware and OS model is a sequence of independently interruptible steps. Concurrency exists in the gap between those two models.

### The lost update — a precise trace

Let's trace the interleaving that produces the wrong answer. We have two threads, A and B. `count` starts at 6. Both threads execute `count++`. The correct final value is 8.

```
Time  Thread A                         Thread B                    count (memory)
----  -------------------------------- --------------------------  ---------------
  1   READ  → register_A = 6                                       6
  2                                    READ → register_B = 6       6
  3   ADD   → register_A = 7                                       6
  4   WRITE → memory = register_A = 7                              7
  5                                    ADD  → register_B = 7       7
  6                                    WRITE → memory = register_B = 7   7  ← WRONG
```

At step 2, thread B reads `count` before thread A has written its result. B captures the stale value 6 into its own register. B then independently adds one and writes 7, clobbering A's already-correct 7 with another 7. The net effect: two increments happened, but the count only grew by one. One update was lost.

Notice that neither thread made a programming error. Both threads correctly read, added one, and wrote back. The bug is in the interleaving, not in any individual thread's logic. This is what makes race conditions so treacherous — neither thread "sees" anything wrong from its own perspective.

### The bad window is microseconds wide

The interleaving above requires thread B to execute its READ between thread A's READ and thread A's WRITE — a window that might last two or three nanoseconds on a modern processor. That window is tiny. But "tiny" is not "zero." Under load, with many threads hammering the same counter, some thread will land in that window. It's a matter of probability and volume, not possibility.

This is why you cannot test your way out of a race condition by running the code a thousand times. If the bad interleaving happens once per million executions and your test runs the code a thousand times, you will never see it in testing. You will see it when production traffic is ten times higher than your test suite ever imagined.

### Data race: the formal definition

A **data race** is a specific, well-defined concept in most memory models:

> Two threads access the same memory location concurrently, at least one of the accesses is a write, and there is no synchronization mechanism ordering the two accesses relative to each other.

The key word is *synchronization ordering*. A data race does not just mean "two threads touch the same variable at the same time." It means they do so with no agreed-upon order — no lock, no atomic operation, no happens-before relationship established between them.

Data races are particularly dangerous because most language memory models (C++, Java, Rust, Go) classify them as **undefined behavior** or explicitly unspecified behavior. The compiler and CPU are permitted to reorder, optimize, and cache values in ways that assume data races never exist. If they do exist, all bets are off. The program can produce results that are not just wrong but are logically impossible — values that were never written, variables that appear to change spontaneously, loops that never terminate because the compiler cached a variable in a register and never re-reads it from memory.

This is not hypothetical. Compilers really do hoist variables out of loops for performance. They really do reorder writes. They are allowed to do this because they assume you haven't created a data race. If you have, the optimization that made your uncontested path 20% faster is now producing values that don't exist in your source code.

### Race condition: the broader concept

A **race condition** is any bug where the correctness of a program depends on the relative timing or ordering of events. A data race is one way to create a race condition, but not the only way.

Here is a classic race condition with no data race whatsoever:

Two web requests arrive simultaneously to register a new username. Each request independently runs this logic:

```
1. Query the database: does username "alice" exist?
2. If no: INSERT username "alice" into the database.
```

If both requests execute step 1 before either executes step 2, both queries return "not found." Both requests then proceed to insert. The database ends up with two rows for "alice," or one request fails with a unique-key violation that surfaces as a server error to the user.

There is no shared mutable memory here. The two threads are not racing to write to the same variable. Each thread talks to a database over a network. And yet the program is wrong because correctness depended on each check-then-act completing atomically — which it did not.

```mermaid
sequenceDiagram
    participant R1 as Request 1
    participant R2 as Request 2
    participant D as Database
    R1->>D: SELECT username alice
    R2->>D: SELECT username alice
    D-->>R1: not found
    D-->>R2: not found
    R1->>D: INSERT alice
    R2->>D: INSERT alice
    Note over D: duplicate row, or a unique-constraint error surfaces to one caller
```

*No shared memory anywhere in this exchange, yet the outcome depends entirely on the arrival order of two network round-trips.*

This pattern is called **check-then-act**: read some condition, then act on it, assuming the condition is still true. The assumption is only safe if nothing can change the condition between the check and the act. In a concurrent system, that assumption is almost always wrong unless you explicitly enforce it.

The one-sentence distinction: **a data race is a formal, low-level synchronization violation between threads sharing memory; a race condition is any timing-dependent incorrectness, including scenarios with no shared memory at all.**

### Atomicity: the property you want

The fix to a lost update is not to slow down threads or hope for better timing. The fix is to ensure that the read-add-write sequence executes **atomically** — appearing to the rest of the system as a single indivisible step. No other thread can observe an intermediate state. No other thread can sneak in between the read and the write.

An operation is atomic if, from the perspective of any observer outside the operation, it either has not started or has completely finished — there is no visible in-between. This does not mean the operation literally happens in one CPU clock cycle. It means the system provides guarantees that prevent other threads from observing the partial state.

Atomicity is the property `count++` lacks. It is the property a mutex-protected increment or a hardware atomic instruction provides. Rung 6 is entirely about the mechanisms that confer this property.

### Critical section

The term **critical section** names the region of code that must execute atomically with respect to shared state. The critical section for our counter example is the entire read-add-write sequence. Only one thread should be executing inside the critical section at a time.

Identifying your critical sections is the practical first step in preventing races. They are not always obvious. Any sequence of operations that reads a value, makes a decision based on it, and then acts on that decision is potentially a critical section if the underlying state can change between the read and the act.

### Non-determinism and heisenbugs

The combination of "depends on exact timing" and "timing varies with system load, CPU scheduling, and hardware" means that race conditions are **non-deterministic**: you cannot predict when or whether they will manifest. The program is not wrong in the sense of "always produces the wrong answer." It is wrong in the sense of "produces the wrong answer sometimes, under conditions you cannot reliably reproduce."

This gives rise to what programmers call **heisenbugs** — bugs that disappear when you try to observe them. Attach a debugger and the timing changes. Add a print statement and the memory fence implicit in I/O suppresses the race. Run the code in a test harness and the reduced concurrency never triggers the bad interleaving. The bug vanishes the moment you look for it, reappears in production when you stop looking.

The name comes from the Heisenberg uncertainty principle: the act of observation changes the observed. For concurrency bugs, this is literally true. Any instrumentation you add changes the timing of threads, which changes whether the race manifests. This makes race conditions among the most expensive bugs in software — expensive to find, expensive to reproduce, expensive to prove fixed.

### Visibility and ordering: a teaser

There is one more dimension of shared-state bugs that beginners often miss, and it motivates why even seemingly read-only accesses can be wrong without synchronization.

Modern CPUs have multiple levels of cache. When thread A writes a value to memory, that write may sit in A's CPU cache for some time before propagating to main memory or to other CPUs' caches. Thread B, running on a different core, may read a stale value from its own cache even if A has "finished" its write from A's perspective.

Memory models define **visibility rules**: under what conditions is one thread's write guaranteed to be visible to another thread's read? In most models, the answer is: only if there is a synchronization action — a lock acquire/release, an atomic operation, or a fence — between the write and the subsequent read. Without that, there is no guarantee. Thread B might see the old value indefinitely.

Ordering is related: compilers and CPUs are permitted to reorder instructions within a thread as long as the reordering is invisible to that thread. An instruction that "comes after" a write in your source code may execute before it at the hardware level, because the CPU reordered for performance. A lock or atomic operation acts as a **memory barrier** that limits such reordering, ensuring the writes a thread intends to be visible are actually committed before the synchronized section completes.

You do not need to master memory models at this rung. What you need to take away is: **the idea that "I only read, so I'm safe" is false**. Reads need synchronization too, because without it, you may be reading a value that was written by another thread but has not yet propagated to your cache. Rung 6 explains how locks solve this; for now, know that the problem is real and that "no writes on my side" does not make an access safe.

### The spectrum from clearly racy to provably safe

Not all shared state is equally dangerous. It is useful to think of a spectrum:

**Clearly racy:** Multiple threads read and write the same variable with no synchronization. `count++` in a loop with two threads. The bad interleaving will happen at some load level.

**Subtly racy:** The access looks safe because it's "just a read," or because the window is narrow, or because only certain orderings matter. A thread that reads a shared flag set by another thread with no memory barrier. A check-then-act where the race only matters if a very specific other operation happens to run concurrently. These are the bugs that survive code review.

**Provably safe:** The state cannot be accessed from multiple threads simultaneously. This is true for **immutable** state — data that is written once and never changed, which can be safely read by any number of threads with no synchronization. It is also true for **single-owner** state, where at any moment exactly one thread owns and can modify the data (Rust's ownership model formalizes this at compile time). Immutability and single-ownership are the two ways to have concurrency without races.

The goal of a concurrent system design is to push as much state as possible toward the right end of this spectrum — make it immutable, or give it a single owner, or isolate it behind a well-defined synchronization boundary. The state that must remain mutable and shared is the state that needs the tools in Rung 6.

---

## The workflow (copy this)

Use this workflow whenever you are reading concurrent code and want to assess whether a race condition exists.

**Step 1: Find all shared mutable state.**
Identify every variable, data structure, file, or database record that is both accessible from more than one thread (or concurrent task) and is written to at any point during concurrent execution. Read-only shared state is not your target yet — focus on anything that gets written.

**Step 2: For each piece of shared mutable state, find every place it is accessed.**
List all reads and all writes across all threads. Use search, grep, or a static analysis tool. Do not rely on memory.

**Step 3: Ask whether any write can overlap with any other access.**
For each write, ask: is it possible for another thread to be reading or writing this same location at the same time? "At the same time" means overlapping execution, not literally the same nanosecond — any window of unsynchronized concurrent access counts.

**Step 4: Check for synchronization coverage.**
Is there a mutex, lock, atomic operation, or other synchronization mechanism that covers both the write and every concurrent access? If yes, verify that the synchronization mechanism actually prevents the bad interleaving (e.g., that both the write and the read hold the same lock). If no, you have a data race.

**Step 5: Look for check-then-act patterns.**
Even if there are no data races, look for sequences that read a condition and then act on it. Ask: could the condition change between the check and the act? If yes, and if the wrong answer when it does change matters, you have a race condition.

**Step 6: Trace the bad interleaving by hand.**
For the most suspicious access patterns, sit down and trace the interleaving explicitly — write out what Thread A does, what Thread B does, and what the shared state looks like at each step. You are looking for an ordering that produces a wrong result. If you can construct one, the race is real. If you cannot construct one after serious effort, you have some evidence of safety — but absence of a trace is not a proof.

**Step 7: Classify the risk.**
Ask: what is the observable impact of the bad interleaving? A lost counter increment in a non-critical metric is different from a lost financial transaction or a security check bypass. A race condition that only manifests under enormous load is different from one that can be triggered by two simultaneous normal requests. This classification informs the urgency of the fix.

---

## Produce the artifact

Your handle for this lesson is two things: the interleaving trace and the distinction sentence. Produce both.

```
=== ARTIFACT: LOST UPDATE TRACE ===

Precondition: count = 6, two threads both execute count++, expected result = 8.

count++ expands to:
  READ  : register = count          (load from memory into CPU register)
  ADD   : register = register + 1   (increment in register)
  WRITE : count = register          (store from register back to memory)

Step-by-step interleaving (bad ordering):

  Time | Thread A                        | Thread B                        | count (memory)
  -----|-------------------------------- |---------------------------------|---------------
   1   | READ  → register_A = 6         |                                 | 6
   2   |                                 | READ  → register_B = 6         | 6
   3   | ADD   → register_A = 7         |                                 | 6
   4   | WRITE → count = 7              |                                 | 7
   5   |                                 | ADD   → register_B = 7         | 7
   6   |                                 | WRITE → count = 7   ← LOST     | 7  (WRONG: should be 8)

Lost update: Thread B read the stale value 6 before Thread A's write at step 4.
             Thread B's increment overwrote Thread A's correct result with the same wrong value.
             Net effect: two increments executed, counter advanced by one.

=== ARTIFACT: DATA RACE vs RACE CONDITION ===

One-sentence distinction:
  A DATA RACE is a formal synchronization violation — two threads access the same
  memory location concurrently, at least one is a write, and no ordering mechanism
  exists between them; a RACE CONDITION is any timing-dependent incorrectness,
  including scenarios with no shared memory at all.

Example race condition with no data race:
  Two HTTP requests simultaneously check a database for username "alice" (both find it
  absent), then both insert it — resulting in duplicate rows or a constraint error.
  No shared memory is involved; the race is between a check and an act separated by
  a network round-trip.
```

---

## Pitfalls

**Pitfall 1: "It passed 1,000 test runs, so it's fine."**
The tell: a concurrent test loop that never fails, used as evidence of correctness.
Fix: Recognize that test runs exercise a narrow slice of possible interleavings, especially under low concurrency. A race condition with a 1-in-10,000 trigger rate needs 10,000 runs just to have a reasonable expectation of appearing once — and test environments typically have lower load and more regular scheduling than production. "It passed" proves you didn't observe the race; it does not prove the race is absent. Use thread sanitizers, formal reasoning, or synchronization primitives to prove safety, not repeated runs.

**Pitfall 2: "I only read the variable, so I don't need synchronization."**
The tell: a thread that reads shared state with the reasoning that reads are harmless.
Fix: Reads are unsafe without synchronization for two reasons. First, another thread may be in the middle of a multi-step write (e.g., updating a struct field by field), and your read may observe a half-written, internally inconsistent state. Second, memory visibility: without a synchronization point, your CPU cache may hold a stale value that the writing thread has already updated in its cache but not yet flushed to memory. The read is not wrong in isolation; it is wrong because it has no happens-before relationship with the write it's trying to observe.

**Pitfall 3: "One line of code is one operation."**
The tell: reasoning like "it's just an assignment, that's atomic" without verifying the language and platform guarantee.
Fix: Source-level lines of code do not correspond one-to-one with atomic machine instructions. `count++` is three operations. Assigning a 64-bit value on a 32-bit system may be two writes. Constructing an object involves multiple field writes. Only operations explicitly documented as atomic — hardware atomic instructions, language-level atomic types — are guaranteed to be indivisible. For everything else, assume it is not atomic unless you have a specific guarantee.

**Pitfall 4: "Data race and race condition mean the same thing."**
The tell: using the terms interchangeably, or concluding that because a piece of code has no data race (all accesses are synchronized) it has no race condition.
Fix: Data race is a low-level memory model concept about concurrent unsynchronized accesses. Race condition is a higher-level correctness concept about timing-dependent behavior. You can eliminate all data races with a mutex and still have race conditions if your critical section is the wrong granularity — for example, if you lock each database query individually but not the check-and-insert together. Synchronization fixes data races; identifying the correct atomic unit fixes race conditions.

**Pitfall 5: "I'll add a sleep to fix the timing."**
The tell: inserting a `Thread.sleep()`, `await delay()`, or similar pause between operations to "give the other thread time to finish."
Fix: Adding a sleep changes the timing without making any guarantee. Under different load, a different machine, or a different OS scheduler, the sleep may not be long enough. Under lighter load, the sleep is unnecessary overhead. A sleep is a guess about timing, not a synchronization guarantee. It hides the symptom (the race rarely triggers now) without fixing the cause (two operations that must be atomic are not). Use proper synchronization primitives — which Rung 6 covers — not timing guesses.

**Pitfall 6: "I'll just make the variable volatile / double-check the flag."**
The tell: reaching for `volatile` (Java/C++) or manual double-checked logic as a race fix.
Fix: `volatile` in Java guarantees visibility (you see the latest written value) but not atomicity (you can still have a lost update). In C++, `volatile` does not even guarantee visibility in the memory model sense — it was designed for memory-mapped hardware registers, not inter-thread communication. Double-checked locking is notoriously hard to get right and has historically been broken in languages without sufficient memory model guarantees. Unless you fully understand your language's memory model and the specific guarantees of `volatile` in that model, do not use it as a substitute for proper synchronization.

---

## Terms used

**Shared state**: Data (a variable, object, buffer, or any memory location) that is accessible from more than one concurrent thread or task. The word "shared" specifically means multiple threads have a reference or pointer to the same memory.

**Mutable state**: Data that can be changed after it is created. In the context of concurrency, mutable means "writeable" — some thread can modify it. Immutable state, once set, cannot change and therefore cannot cause lost updates.

**Data race**: A formal concurrent programming violation. Two threads access the same memory location at the same time (without ordering synchronization between the accesses), and at least one of the accesses is a write. Most language memory models classify data races as undefined or unspecified behavior, allowing compilers and CPUs to optimize in ways that assume they never occur.

**Race condition**: Any bug where the observable behavior of a program depends on the relative timing or interleaving of concurrent operations. A superset of data races: every data race enables a race condition, but race conditions can occur between higher-level operations (like check-then-act database sequences) with no data race in sight.

**Lost update**: The specific failure mode where a write to a shared value is overwritten by a concurrent write that read a stale version of the value. The net result is that one of the updates is silently discarded. The classic example is two threads both reading `count`, both adding one, and both writing the same result back.

**Atomicity**: The property of an operation that makes it appear instantaneous and indivisible to all external observers. An atomic operation either has not started or has completely finished; no thread can observe an intermediate state. The absence of atomicity in multi-step operations is the root cause of lost updates.

**Atomic operation**: A specific operation for which the runtime, hardware, or language provides an atomicity guarantee. Hardware atomic instructions (compare-and-swap, fetch-and-add) and language-level atomic types operate atomically. Normal reads and writes to ordinary variables are generally not atomic for multi-step operations.

**Critical section**: A region of code that accesses shared mutable state and must execute without interruption or concurrent interference. Only one thread should be executing inside a critical section for a given piece of shared state at any moment. Identifying critical sections precisely is the prerequisite to applying synchronization.

**Interleaving**: One possible ordering of the individual steps of multiple concurrent threads. Given two threads each with N steps, there are many possible interleavings — some correct, some incorrect. A race condition exists when at least one valid interleaving produces an incorrect result.

**Heisenbug**: A bug that changes its behavior when you try to observe or debug it. Race conditions are the archetypal heisenbug: adding instrumentation changes thread timing, which changes whether the race triggers. The name references the Heisenberg uncertainty principle: observation alters the thing being observed.

**Check-then-act**: A two-step pattern where code reads a condition (check) and then takes an action based on the assumption that the condition is still true (act). In a concurrent environment, the condition can change between the check and the act, making the assumption wrong and causing incorrect behavior — a race condition without necessarily any data race.

**Non-determinism**: The property of a program whose behavior is not fully determined by its inputs — it also depends on the timing of concurrent events, which varies between runs. Non-deterministic bugs are especially hard to reproduce and prove fixed because the trigger condition is not in the code, it's in the schedule.

**Memory visibility**: Whether a write performed by one thread is actually observable (reflects in memory reads) by another thread. Modern CPUs have multi-level caches, and a write may be buffered in a local cache before propagating. Without synchronization, there is no guarantee of when — or whether — another thread's cache will see the updated value.

---

## Going deeper

### Read

- The original literature on memory models and data races is dense, but most good concurrency books cover the concepts accessibly. Look for treatments of "happens-before" relationships — the formal concept that underpins when one thread's write is guaranteed visible to another thread's read.
- For language-specific depth, read your language's memory model documentation: Java Language Specification Chapter 17, the C++ memory model section, or the Go memory model (golang.org/ref/mem). Each has a slightly different vocabulary but covers the same underlying ideas.

### Practice

- Write a small program that creates two threads and has both increment a shared counter in a loop. Run it several times and observe whether the final count matches the expected value. Then look at what it takes to make the wrong answer appear reliably.
- Draw the interleaving trace for a check-then-act scenario: "if balance >= amount: balance -= amount" running on two threads concurrently. What is the bad interleaving? What is the observable outcome?
- Take any piece of concurrent code you've written or read recently and apply the six-step workflow from this lesson. Can you find shared mutable state? Can you trace a bad interleaving?

### Bridge to Rung 6

Rung 5 showed you the problem: bad interleavings exist, they cause silent data corruption, and you cannot test your way to confidence. Rung 6 gives you the tools to make bad interleavings impossible.

The core idea of Rung 6 is **mutual exclusion**: at any moment, at most one thread is inside the critical section. A **mutex** (short for mutual exclusion) is the primitive that enforces this. When thread A holds the mutex, thread B cannot enter the critical section — it waits. This wait is the cost: every thread that wants access must queue up, and only one runs at a time. Rung 6 explores the full family of synchronization primitives (mutexes, read/write locks, semaphores, condition variables, hardware atomics), their performance tradeoffs, and the mistakes you make with them — most notably, the deadlock that arises when threads each hold a lock the other needs.

The question Rung 6 asks is: given that you must protect a critical section, what is the minimum synchronization needed, and what does it cost?
