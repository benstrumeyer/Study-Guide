# The Java Memory Model and Correct Concurrency
> **Principled reasoning over trial and error**: understand exactly why a concurrent program is broken, then apply the minimal fix that the memory model actually guarantees.

**Tier:** Advanced  ·  **Lesson handle:** Take a deliberately racy class, diagnose the specific visibility or atomicity bug under the memory model, fix it with the minimal correct tool (immutability, volatile, a lock, or an atomic), and explain in happens-before terms why the fix is sound.

---

## Intuition

Imagine two engineers working on the same whiteboard, but they each have a private scratch pad. When engineer A writes a note on their scratch pad, engineer B cannot see it — B only sees what A explicitly copies onto the shared whiteboard. And even then, there is a question of *when* A gets around to copying it, and whether B was paying attention at that exact moment.

That is roughly the situation your Java threads are in.

Each CPU core maintains its own caches — L1, L2, sometimes L3 — and the values it writes may sit in those caches for an arbitrarily long time before being flushed to main memory. Another core reading the same variable is under no obligation to go to main memory either; it may read from *its own* cache, which was last populated at some earlier moment. The result: two threads can observe different values for the same field *at the same time*, and this is not a bug in the hardware. It is by design, because those caches are what make modern CPUs fast.

The Java Memory Model (JMM) is the formal contract that sits on top of this hardware reality. It does not say "threads share memory perfectly." It says: **certain program actions create *happens-before* edges, and across those edges, visibility is guaranteed. Everywhere else, it is not.** The JMM is defined in the Java Language Specification; verify the current edition for any precise wording.

The practical consequence: **a concurrent program is not correct because it "seems to work" under testing. It is correct when you can point to a happens-before chain that covers every shared write and every subsequent read.**

That is the mindset shift this lesson is about.

---

## What's Actually Happening

### The Memory Model in One Paragraph

The JMM defines a partial order over program actions (reads, writes, locks, unlocks, volatile accesses, thread start/join). An action A *happens-before* action B means: if A writes a value and B reads the same variable, B is guaranteed to see A's write (or something even later). Without a happens-before edge, the read may see any value ever written to that variable, including values from the distant past — or even a value that was never written by any thread, in rare cases of aggressive compiler reordering. The canonical source is Chapter 17 of the Java Language Specification; read it when you are ready for the formal treatment.

### The Four Sources of Happens-Before Edges

**1. Program order within a single thread.**
Within one thread, every action happens-before every action that follows it in source order. This is not controversial — it just means single-threaded code behaves as you expect.

**2. Monitor lock/unlock (intrinsic locks, `synchronized`).**
An unlock of monitor M happens-before every subsequent lock of M. "Subsequent" means in wall-clock time across threads. This is the guarantee that `synchronized` actually provides: not mutual exclusion alone, but *memory visibility* across the unlock/lock pair.

**3. Volatile writes and reads.**
A write to a `volatile` variable V happens-before every subsequent read of V. "Subsequent" again means in real time. Volatile is *not* just about preventing compiler caching — it creates a genuine happens-before edge that flushes writes and establishes visibility.

**4. Thread start, join, and completion.**
`Thread.start()` happens-before any action in the started thread. All actions in a thread happen-before `Thread.join()` returns. These edges are what make it safe to publish data to a new thread before calling `start()`, or to read results after `join()`.

Everything else — reading a field that another thread just wrote, without any synchronization — gives you **no guarantee at all.** The compiler, the JIT, and the CPU are all permitted to reorder, cache, or speculate in ways that break your assumptions.

### Visibility vs. Atomicity: Two Distinct Problems

These are commonly conflated, and confusing them leads to wrong fixes.

**Visibility** is the question: *can* thread B see the value thread A wrote? Without synchronization, the answer is: eventually maybe, but not necessarily ever during the program's lifetime.

**Atomicity** is the question: does a given operation complete as a single, indivisible unit? Even if visibility were perfect, a compound operation like check-then-act or read-modify-write can be interleaved with another thread's operations, producing a result that no sequential execution could have produced.

A `volatile` write/read solves visibility. It does *not* solve atomicity. The classic mistake:

```java
// WRONG: volatile does not make ++ atomic
volatile int counter = 0;

void increment() {
    counter++; // read, increment, write — three steps, not one
}
```

Two threads calling `increment()` concurrently can both read `0`, both compute `1`, and both write `1`, leaving the counter at `1` instead of `2`. The visibility guarantee means they see each other's writes eventually, but the compound operation is not atomic.

### Data Races and Their Consequences

A **data race** occurs when two or more threads access the same variable, at least one access is a write, and there is no happens-before relationship between the accesses. The JMM says a program with a data race has *unspecified behavior* for those accesses. Not "undefined behavior" in the C sense — Java gives you stronger base guarantees (no memory corruption, no security boundary violations for primitive types of at most 32 bits) — but the values observed can be arbitrary from the perspective of the program's logic.

One specific consequence worth naming: **long and double non-atomicity**. On 32-bit platforms (and historically on some JVMs), a write to a `long` or `double` field may not be atomic at the hardware level — it can be split into two 32-bit operations. Another thread may read the high word from one write and the low word from another, seeing a value that was never stored. Declaring such fields `volatile` restores atomicity. On modern 64-bit JVMs this is rarely observed in practice, but the spec permits it.

### `volatile`: What It Does and Does Not Guarantee

A `volatile` field:
- Is never cached in a register or thread-local store. Every read goes to "main memory" (in the JMM sense), every write goes there too.
- Creates a happens-before edge: write happens-before all subsequent reads.
- Prevents the JIT from reordering that access relative to other accesses (more precisely: it acts as a memory barrier).
- Does **not** make compound operations (check-then-act, read-modify-write) atomic.
- Is appropriate when one thread writes and others only read, or when a flag is set once and read repeatedly.

### `synchronized`: What It Does and Does Not Guarantee

A `synchronized` block or method:
- Acquires the monitor lock on entry and releases it on exit.
- Guarantees mutual exclusion: only one thread holds a given monitor at a time.
- Creates a happens-before edge across the unlock/lock pair: everything done inside the block before unlock is visible to the next thread that acquires the same lock.
- Is **heavier** than `volatile` — there is a lock acquisition cost and it serializes threads.
- Is appropriate when you need both visibility *and* atomicity for compound operations.

### Immutability and Safe Publication

An immutable object — all fields final, no mutable state — sidesteps most concurrency problems entirely. The JMM has a special rule for `final` fields: once an object is fully constructed (the constructor returns normally), any thread that obtains a reference to it is guaranteed to see the correctly initialized values of its `final` fields, *without any other synchronization*, provided the reference was not leaked during construction.

This is called **safe publication**: the act of making an object reference visible to other threads in a way that guarantees they see a fully constructed object.

Safe publication mechanisms include:
- Storing the reference in a `static` field during class initialization (the class loader handles the synchronization).
- Storing the reference in a `volatile` field.
- Storing the reference in a field guarded by a lock that the reader also acquires.
- Storing the reference in a `final` field of a properly constructed object.
- Using a `java.util.concurrent` data structure that documents safe publication guarantees (e.g., `ConcurrentHashMap`, `BlockingQueue`).

Storing a mutable object reference in a plain non-volatile field and reading it from another thread is *not* safe publication, even if the object itself is never modified after construction.

### The `java.util.concurrent.atomic` Package

For simple numeric counters and flags, the `java.util.concurrent.atomic` package provides classes like `AtomicInteger`, `AtomicLong`, `AtomicBoolean`, and `AtomicReference`. These wrap a single variable and expose compound operations — `getAndIncrement()`, `compareAndSet()`, etc. — that are guaranteed atomic *and* create appropriate happens-before edges. They are implemented using CPU-level compare-and-swap instructions, making them typically faster than a full `synchronized` block for single-variable operations.

### `java.util.concurrent.locks.ReentrantLock`

`ReentrantLock` is an explicit lock from the `java.util.concurrent.locks` package. It provides the same mutual exclusion and memory visibility guarantees as `synchronized`, but with additional capabilities: timed lock attempts, interruptible lock acquisition, and try-lock semantics. It requires explicit `lock()` and `unlock()` calls, typically in a try-finally block to ensure unlock always happens. For most straightforward cases, `synchronized` is simpler; `ReentrantLock` earns its keep when you need the extra capabilities.

---

## The Workflow (Copy This)

When you encounter a concurrency bug — or are asked to review concurrent code — follow this sequence:

**Step 1: Identify all shared mutable state.**
List every field or variable that is written by one thread and read by another. This is the complete set of things that need to be reasoned about.

**Step 2: For each piece of shared state, ask: "Is there a happens-before chain from every write to every read?"**
Trace the chain: does the writing thread hold a lock that the reading thread subsequently acquires? Is the field `volatile`? Is there a `Thread.join()` or `Thread.start()` that bridges them? If you cannot name the chain, there is no guarantee.

**Step 3: Classify the bug as a visibility problem, an atomicity problem, or both.**
- Visibility only: one thread writes, multiple threads read, but there is no happens-before edge. Fix: `volatile` (if reads are simple) or a lock.
- Atomicity only: the operation is compound (check-then-act, read-modify-write), but each individual read/write might already be visible. Fix: a lock or an atomic class.
- Both: compound operation with no visibility guarantee. Fix: a lock (which provides both), or an atomic class.

**Step 4: Apply the minimal correct fix.**
Do not reach for `synchronized` everywhere out of fear. That introduces contention, obscures intent, and can cause deadlocks if misused.
- Single write, multiple reads, simple flag or reference: `volatile` or a `final` field on an immutable object.
- Counter or single-variable read-modify-write: `AtomicInteger` / `AtomicLong`.
- Compound condition over multiple variables: a lock (either `synchronized` or `ReentrantLock`).
- Read-only after construction: immutability + safe publication.

**Step 5: Explain the fix in happens-before terms.**
Do not consider the fix done until you can say: "Thread A writes X, then releases lock L. Thread B acquires lock L (which happens-after A's release), then reads X. The unlock of L happens-before the lock of L, so B is guaranteed to see A's write." This is what "principled" means.

---

## Produce the Artifact

Below is a deliberately racy class, followed by a diagnosis and three progressively-correct fixes. Study the diagnosis before looking at the fixes.

### The Racy Class

```java
// Racy: shared mutable state, no synchronization.
public class Counter {
    private int count = 0;       // shared, mutable
    private boolean done = false; // shared, mutable

    // Called by writer thread
    public void increment() {
        count++;
    }

    // Called by writer thread when finished
    public void finish() {
        done = true;
    }

    // Called by reader thread
    public int getCount() {
        return count;
    }

    // Called by reader thread
    public boolean isDone() {
        return done;
    }
}
```

**Usage pattern:**
```java
Counter counter = new Counter();

Thread writer = new Thread(() -> {
    for (int i = 0; i < 1_000_000; i++) {
        counter.increment();
    }
    counter.finish();
});

Thread reader = new Thread(() -> {
    while (!counter.isDone()) {
        // spin
    }
    System.out.println("Final count: " + counter.getCount());
});

writer.start();
reader.start();
```

### Diagnosis

**Bug 1 — Visibility on `done`:**
The writer thread sets `done = true`. The reader thread reads `done` in a spin loop. There is no happens-before edge between the write and the read. The reader thread may spin forever, never seeing the updated value — the JIT is within its rights to cache `done` in a register and never reload it.

In happens-before terms: there is no synchronization action between the writer's write to `done` and the reader's read of `done`. The write does not happen-before the read. The behavior is unspecified.

**Bug 2 — Atomicity on `count++`:**
`count++` is not atomic. It compiles to a read, an increment, and a write. If two threads called `increment()` concurrently (this example only has one writer, so this particular atomicity bug is latent — it would manifest with multiple writers), they could interleave and lose increments.

**Bug 3 — Visibility on `count`:**
Even with one writer, the reader may not see the final value of `count` at the point it checks `getCount()`. The writer's writes to `count` and the reader's read of `count` have no happens-before relationship. The reader could print any value from 0 to 1,000,000.

### Fix A: `volatile` for the flag, `synchronized` for the counter (single-writer case)

```java
public class Counter {
    private int count = 0;
    private volatile boolean done = false;

    public synchronized void increment() {
        count++;
    }

    public void finish() {
        // Ensure all count writes are visible before setting done.
        // The synchronized block on 'this' flushes the count writes;
        // then the volatile write to 'done' creates a happens-before edge.
        synchronized (this) {
            // no-op body; the lock release flushes count to main memory
        }
        done = true;
    }

    public synchronized int getCount() {
        return count;
    }

    public boolean isDone() {
        return done; // volatile read — sees the latest write
    }
}
```

This is workable but mixing volatile and synchronized on the same object is easy to get wrong. The lock release inside `finish()` before the volatile write is subtle. Let's improve.

### Fix B: Fully `synchronized` — simple, correct, clear

```java
public class Counter {
    private int count = 0;
    private boolean done = false;

    public synchronized void increment() {
        count++;
    }

    public synchronized void finish() {
        done = true;
    }

    public synchronized int getCount() {
        return count;
    }

    public synchronized boolean isDone() {
        return done;
    }
}
```

**Why this is correct in happens-before terms:**

- The writer calls `increment()`, which acquires the monitor, increments `count`, then releases the monitor.
- The reader calls `isDone()`, which acquires *the same monitor*, reads `done`, then releases it.
- The JMM guarantees: the unlock of a monitor M happens-before every subsequent lock of M.
- Therefore: the writer's unlock of `this` (inside `finish()`) happens-before the reader's lock of `this` (inside `isDone()`).
- By transitivity of happens-before: all writes performed by the writer before its unlock — including the write to `done` and all previous writes to `count` — are visible to the reader after it acquires the lock.
- When the reader sees `isDone()` return `true`, it then calls `getCount()`, acquiring the same lock again. At this point, the final write to `count` (which happened before `finish()` which happened before the unlock that the reader's `isDone()` lock happened-after) is also visible.

The chain is complete. This fix is correct.

```mermaid
sequenceDiagram
    participant Writer
    participant Monitor as this (monitor)
    participant Reader

    Writer->>Monitor: acquire lock (finish)
    Writer->>Writer: count++ many times, then done = true
    Writer->>Monitor: release lock
    Note over Monitor: unlock happens-before next lock on the same monitor
    Reader->>Monitor: acquire lock (isDone)
    Monitor-->>Reader: sees done == true, and every prior write to count
    Reader->>Monitor: release lock
```
*The happens-before edge is the unlock-then-lock pair on the same monitor, not the `synchronized` keyword by itself — a different lock object would break the chain.*

**The cost:** every read and write now takes a lock, which serializes threads. For a hot counter, this is measurable overhead.

### Fix C: `AtomicInteger` + `volatile` — idiomatic for single-writer counters

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Counter {
    private final AtomicInteger count = new AtomicInteger(0);
    private volatile boolean done = false;

    public void increment() {
        count.getAndIncrement(); // atomic, creates happens-before
    }

    public void finish() {
        // AtomicInteger operations happen-before subsequent volatile reads
        // of 'done', because the volatile write to 'done' happens-after
        // all prior actions in this thread (program order), and the
        // volatile write happens-before all subsequent volatile reads.
        done = true;
    }

    public int getCount() {
        return count.get();
    }

    public boolean isDone() {
        return done; // volatile read
    }
}
```

**Why this is correct in happens-before terms:**

- Within the writer thread, all `count.getAndIncrement()` calls happen-before the write to `done` (program order within a thread is a happens-before edge).
- The write to `done` (volatile) happens-before every subsequent read of `done` (volatile read rule).
- Therefore: all count increments happen-before the reader's read of `done`.
- When the reader sees `done == true`, it reads `count.get()`. Because all increments happened-before the volatile write, and the volatile write happened-before this read, the reader is guaranteed to see the final count.

The chain: `increment()` calls → volatile write to `done` → volatile read of `done` → `count.get()`. Every link is a happens-before edge. The chain is complete.

### Bonus: The Immutable Version (if mutation is unnecessary)

If the counter's final value is only needed once at the end, and you control the threading:

```java
public class Work {
    public static int doCount(int iterations) {
        // All computation happens in this thread, result returned
        // to caller after join() — no sharing needed.
        int count = 0;
        for (int i = 0; i < iterations; i++) {
            count++;
        }
        return count;
    }
}

// In main:
int[] result = new int[1];
Thread worker = new Thread(() -> result[0] = Work.doCount(1_000_000));
worker.start();
worker.join(); // join() happens-after all actions in worker thread
System.out.println("Final count: " + result[0]); // guaranteed visible
```

`Thread.join()` creates a happens-before edge from all actions in the joined thread to the line after `join()`. No volatile, no lock, no atomic needed — because the happens-before edge is provided by the join itself. This is clean design: do not share state if you can avoid it.

---

## Pitfalls

### Pitfall 1: "It works in testing, so it's correct."

Concurrency bugs are timing-dependent. Your test might pass a million times and fail on the millionth-and-first under a different JVM, a different GC, a different JIT optimization level, or a different CPU architecture. Testing can reveal the presence of bugs, never their absence. Correctness requires reasoning, not just testing.

**Fix:** Reason about happens-before chains. If you cannot construct one that covers every write-read pair, the code is not correct, regardless of test results.

### Pitfall 2: Using `volatile` to fix an atomicity bug.

```java
private volatile int counter = 0;
public void increment() { counter++; } // still broken
```

The volatile guarantees visibility of each individual read and write, but `++` is three operations. Two threads can both read the same stale value, both increment, and both write back, losing an update.

**Fix:** Use `AtomicInteger.getAndIncrement()` or wrap in `synchronized`.

### Pitfall 3: Synchronizing on `this` in some methods but not others.

```java
public synchronized void write(int v) { this.value = v; }
public int read() { return this.value; } // NOT synchronized — broken
```

The lock only helps if *both* the writer and the reader acquire it. An unsynchronized read bypasses the happens-before guarantee entirely.

**Fix:** Every access to the guarded state — reads and writes both — must acquire the same lock.

### Pitfall 4: Synchronizing on different objects.

```java
private final Object lockA = new Object();
private final Object lockB = new Object();

public void write(int v) { synchronized(lockA) { this.value = v; } }
public int read()        { synchronized(lockB) { return this.value; } } // wrong lock
```

The unlock of `lockA` does not happen-before the lock of `lockB`. They are different monitors.

**Fix:** All accesses to the same shared state must synchronize on the *same* object.

### Pitfall 5: Publishing a mutable object unsafely.

```java
private MyData data;

// Thread 1:
public void publish() {
    data = new MyData(42); // plain write, no synchronization
}

// Thread 2:
public void consume() {
    MyData d = data; // plain read, no synchronization
    if (d != null) {
        System.out.println(d.getValue()); // may see 0 or partially constructed object
    }
}
```

Even if `MyData` is effectively immutable after construction, the reference `data` is published without synchronization. The reader may see a non-null but partially constructed object (fields not yet written to main memory), or it may see `null` when the writer has already assigned it.

**Fix:** Declare `data` as `volatile`, or publish it through a `synchronized` accessor, or use a `final` field populated at construction time.

### Pitfall 6: Double-checked locking without `volatile`.

```java
// Classic broken double-checked locking
private static Singleton instance;

public static Singleton getInstance() {
    if (instance == null) {              // first check, no lock
        synchronized (Singleton.class) {
            if (instance == null) {      // second check, with lock
                instance = new Singleton();
            }
        }
    }
    return instance;
}
```

Without `volatile`, a thread can observe a non-null `instance` that points to a partially constructed object, because the JIT is allowed to reorder the write to `instance` before the completion of `Singleton`'s constructor.

**Fix:** Declare `instance` as `volatile`. Or use the initialization-on-demand holder idiom, which relies on the class loader's guarantee that class initialization is atomic:

```java
public class Singleton {
    private Singleton() {}

    private static class Holder {
        static final Singleton INSTANCE = new Singleton();
    }

    public static Singleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

The `Holder` class is initialized the first time `getInstance()` is called, and the JVM guarantees that class initialization is performed with appropriate synchronization. No explicit lock or volatile needed.

### Pitfall 7: Thinking `final` makes everything thread-safe.

`final` on a field guarantees that after the constructor returns, all threads see the correct value of that field *without additional synchronization* — but only if the object reference is not leaked during construction (`this` is not passed to another thread before the constructor completes). If you call an overridable method from a constructor, or register `this` with an event bus inside the constructor, you risk exposing a partially-constructed object.

**Fix:** Never leak `this` from a constructor. Complete construction before sharing the reference.

---

## Terms Used

**Happens-before:** A partial order over program actions defined by the JMM. If action A happens-before action B, then any write by A is guaranteed visible to B, and A is guaranteed to have completed before B begins with respect to the memory model.

**Data race:** A situation where two threads access the same variable, at least one access is a write, and there is no happens-before relationship between them. Programs with data races have unspecified behavior under the JMM for those accesses.

**Visibility:** Whether a write performed by one thread can be seen by a read in another thread. Without synchronization, visibility is not guaranteed.

**Atomicity:** Whether an operation completes as a single, indivisible unit with respect to other threads. `volatile` does not provide atomicity for compound operations.

**Memory barrier (fence):** A CPU or compiler directive that prevents reordering of memory operations across the barrier. Volatile accesses and lock operations emit memory barriers.

**Monitor:** The object-level synchronization primitive in Java. Every object has one. `synchronized(obj)` acquires `obj`'s monitor.

**Intrinsic lock:** The implicit lock associated with every Java object, used by `synchronized` blocks and methods.

**Safe publication:** The act of making an object reference visible to other threads in a way that guarantees they see a fully constructed object. Requires a happens-before edge from the end of the constructor to the reader's first access.

**`volatile`:** A field modifier that prevents the JIT and CPU from caching reads/writes and establishes a happens-before edge between writes and subsequent reads of that field.

**`AtomicInteger` / `AtomicLong` / `AtomicReference`:** Classes in `java.util.concurrent.atomic` that wrap a single value and expose compound operations (get-and-increment, compare-and-set) that are both atomic and establish happens-before edges.

**`ReentrantLock`:** An explicit lock from `java.util.concurrent.locks` with the same memory semantics as `synchronized` but additional features (timed lock, try-lock, interruptible lock).

**Initialization-on-demand holder idiom:** A pattern for lazy singleton initialization that relies on the JVM's guarantee that class initialization is atomic, avoiding the need for explicit synchronization or `volatile`.

**`final` field guarantee:** The JMM guarantee that all threads see the correctly initialized values of an object's `final` fields after the constructor returns normally, without additional synchronization, provided the object reference was not leaked during construction.

**Program order:** The total order of actions within a single thread as they appear in source code. Every action in a thread happens-before every later action in the same thread.

---

## Going Deeper

**Read the Java Language Specification, Chapter 17** — this is the authoritative, formal treatment of the JMM. It is dense, but after this lesson you have all the vocabulary to read it productively. Pay particular attention to the formalization of happens-before and the discussion of final fields.

**Explore `java.util.concurrent`** — the `java.util.concurrent` package (often called JUC) provides thread-safe collections (`ConcurrentHashMap`, `CopyOnWriteArrayList`), synchronizers (`CountDownLatch`, `Semaphore`, `CyclicBarrier`, `Phaser`), and blocking queues. Each is documented with its memory visibility guarantees. These are the building blocks of correct concurrent programs, and learning their contracts is the practical application of everything in this lesson.

**Study `StampedLock`** — introduced to provide optimistic read locking with lower overhead than `ReentrantReadWriteLock`. Its correctness model is subtle and a good exercise in applying happens-before reasoning to a real API.

**Investigate lock-free algorithms** — `AtomicInteger.compareAndSet()` is the foundation. Lock-free stacks, queues, and accumulators built on compare-and-swap are a deep and rewarding study in reasoning about concurrent correctness without mutual exclusion.

**Bridge to the next rung (L09 — The JVM: Runtime, Memory, and Garbage Collection):** Once your concurrent code is *correct*, the next question is whether it is *fast*. The JVM's garbage collector is itself a concurrent system that competes with your application threads for memory bandwidth. Understanding GC pauses, heap regions, and object allocation rates is essential for building concurrent systems that meet latency requirements — and that story starts by opening the box the JMM runs inside.
