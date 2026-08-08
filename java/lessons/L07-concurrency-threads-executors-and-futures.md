# Concurrency: Threads, Executors, and Futures

> **Parallel without panic**: run independent work simultaneously, compose the results, and shut everything down cleanly — without corrupting state or leaking threads.

**Tier:** Advanced  ·  **Lesson handle:** Build a fan-out/fan-in task runner that composes async results with `CompletableFuture`, survives partial failure and timeouts, and shuts the pool down cleanly.

---

## Intuition

Imagine a restaurant kitchen. One cook doing everything — chopping, boiling, grilling, plating — is the single-threaded model. It works for low volume. Under load it falls apart: the grill sits idle while the cook chops, and the customer waits for every step to finish before the next one begins.

The real kitchen has a brigade: a prep cook, a grill cook, a saucier, an expediter. Each does their own work in parallel. The expediter (your main thread) fans the orders out, waits for each station to signal "ready," and assembles the plate from the pieces. If the grill cook drops a steak, the expediter doesn't pretend it didn't happen — they flag the plate, handle the error, and keep the rest of the kitchen moving.

That is the fan-out/fan-in pattern. It is the everyday shape of real concurrent code:

1. Decompose work into independent tasks.
2. Submit them all to a pool — not one-by-one with raw threads.
3. Compose the results as they arrive.
4. Handle failures in individual branches without killing the others.
5. Shut the pool down when you are done.

```mermaid
sequenceDiagram
    participant Main
    participant Pool as Executor
    participant A as Task A
    participant B as Task B
    participant C as Task C

    Main->>Pool: supplyAsync(A)
    Main->>Pool: supplyAsync(B)
    Main->>Pool: supplyAsync(C)
    Pool->>A: run
    Pool->>B: run
    Pool->>C: run
    A-->>Pool: result
    B-->>Pool: result
    C-->>Pool: exception
    Pool-->>Main: allOf(futures).join()
    Main->>Main: collect results, absorb per-task failures
```
*Fan-out submits every task before blocking on any result; fan-in waits for all of them and handles each failure locally so one bad task can't sink the rest.*

Everything in this lesson serves that shape. Threads are the cooks. The `ExecutorService` is the brigade model. `Future` and `CompletableFuture` are the expediter's ticket system. The `java.util.concurrent` toolkit is the kitchen equipment that makes coordination safe. Virtual threads (Project Loom) are the staffing model that eliminates the cost constraint that made all of this complicated in the first place.

---

## What's actually happening

### Threads and their cost

A Java `Thread` wraps an OS thread. Creating one involves a system call, allocating a stack (typically one megabyte by default, verify against your JDK version), and scheduling overhead. Under modest concurrency this is fine. Under high concurrency — thousands of simultaneous I/O-bound tasks — you run out of OS threads long before you run out of CPU. That is the cost that shaped the whole history of Java concurrency.

```java
// The raw-thread model — correct but does not scale to thousands of tasks
Thread t = new Thread(() -> System.out.println("hello from " + Thread.currentThread().getName()));
t.start();
t.join(); // block the calling thread until t finishes
```

`start()` schedules the thread; `join()` blocks until it completes. This is the primitive. Everything else is built on top of it.

### The Executor model

`Executor` separates *submitting work* from *running work*. You hand a `Runnable` to an `Executor`; it decides which thread runs it and when. The canonical implementation is `ExecutorService`, which adds lifecycle control (shutdown, awaitTermination) and the ability to submit `Callable` tasks that return values.

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(() -> System.out.println("task in pool"));
pool.shutdown();
pool.awaitTermination(10, TimeUnit.SECONDS);
```

`Executors` is a factory for common pool shapes:

| Factory | Shape | Good for |
|---|---|---|
| `newFixedThreadPool(n)` | Exactly n threads, unbounded queue | CPU-bound work, known parallelism |
| `newCachedThreadPool()` | Grows on demand, idle threads expire | Short-lived bursty I/O tasks |
| `newSingleThreadExecutor()` | One thread, ordered queue | Background serialization, event loops |
| `newScheduledThreadPool(n)` | Fixed pool + scheduling | Periodic jobs, delayed tasks |

The right choice depends on your work profile. Fixed pools prevent unbounded thread growth. Cached pools prevent unbounded queue growth. Neither is universally correct.

### Runnable vs Callable vs Future

`Runnable` has no return value and cannot throw checked exceptions. `Callable<V>` returns a value and can throw. When you `submit()` a `Callable`, you get back a `Future<V>` — a handle to a computation that may not have finished yet.

```java
Future<Integer> future = pool.submit(() -> expensiveComputation());
// ... do other work here ...
Integer result = future.get(); // blocks until the result is ready
```

`Future.get()` has two important overloads:
- `get()` — blocks indefinitely (dangerous in practice).
- `get(long timeout, TimeUnit unit)` — throws `TimeoutException` if the task does not finish in time. Always prefer this.

`Future` can also tell you whether the task is done (`isDone()`), and you can cancel it (`cancel(true)` attempts to interrupt the thread running it).

### CompletableFuture: async composition

`Future` is limited: you can only block and wait. You cannot say "when this finishes, do that." `CompletableFuture<T>` fixes this. It is both a `Future` and a promise you can complete manually, and it provides a rich API for chaining, combining, and transforming results without blocking.

```java
CompletableFuture<String> cf = CompletableFuture.supplyAsync(() -> fetchFromRemote())
    .thenApply(raw -> parse(raw))            // transform the result
    .exceptionally(ex -> "fallback value");  // handle failure in this branch
```

Key combinators:

| Method | What it does |
|---|---|
| `supplyAsync(Supplier, executor)` | Start an async computation |
| `thenApply(Function)` | Transform the result (like `map`) |
| `thenCompose(Function)` | Chain a dependent async step (like `flatMap`) |
| `thenCombine(other, BiFunction)` | Combine two independent futures when both complete |
| `allOf(futures...)` | Produce a future that completes when all do |
| `anyOf(futures...)` | Produce a future that completes when the first does |
| `exceptionally(Function)` | Recover from failure with a fallback |
| `handle(BiFunction)` | Handle both success and failure in one step |
| `orTimeout(duration, unit)` | Complete exceptionally if not done in time (Java 9+) |
| `completeOnTimeout(value, duration, unit)` | Complete with a default if not done in time (Java 9+) |

Without an explicit executor, `CompletableFuture` uses the common `ForkJoinPool`. In server applications, pass your own executor explicitly so you control the thread budget and can shut it down cleanly.

### The java.util.concurrent toolkit

Beyond executors and futures, `java.util.concurrent` (j.u.c) provides:

**Concurrent collections** — thread-safe data structures that do not require external locking:
- `ConcurrentHashMap<K,V>` — fine-grained striped locking; much faster than `Collections.synchronizedMap` under contention.
- `CopyOnWriteArrayList<E>` — reads are lock-free; writes copy the array. Good for read-heavy, rarely-written lists.
- `BlockingQueue<E>` (e.g. `LinkedBlockingQueue`, `ArrayBlockingQueue`) — producer/consumer hand-off with optional bounded capacity.

**Locks** — more expressive than `synchronized`:
- `ReentrantLock` — tryLock with timeout, interruptible lock acquisition, fairness option.
- `ReadWriteLock` / `ReentrantReadWriteLock` — multiple concurrent readers, exclusive writer.
- `StampedLock` — adds optimistic reads (check a stamp rather than acquiring the lock at all).

**Atomics** — lock-free single-variable updates via compare-and-set (CAS):
- `AtomicInteger`, `AtomicLong`, `AtomicReference` — the workhorses.
- `LongAdder` — high-throughput counter under heavy contention (better than `AtomicLong` when many threads increment simultaneously).

**Coordination utilities** — synchronize multiple threads without shared mutable state:
- `CountDownLatch(n)` — let threads wait until n events have occurred. One-shot; cannot be reset.
- `CyclicBarrier(n)` — let n threads rendezvous at a point, then all proceed. Reusable.
- `Semaphore(permits)` — limit concurrent access to a resource to at most n threads.
- `Phaser` — flexible multi-phase barrier; can be registered/deregistered dynamically.

```java
// Wait until 3 worker tasks have each signaled readiness
CountDownLatch ready = new CountDownLatch(3);
for (int i = 0; i < 3; i++) {
    pool.submit(() -> {
        warmUp();
        ready.countDown();   // signal this worker is ready
    });
}
ready.await();                // blocks until all 3 have counted down
System.out.println("All workers warmed up");
```

### Virtual threads and structured concurrency

Java 21 made virtual threads (Project Loom) a permanent feature. A virtual thread is an extremely lightweight thread managed by the JVM rather than the OS. You can create hundreds of thousands of them — the JVM multiplexes them onto a small pool of carrier (OS) threads automatically.

```java
// Virtual thread per task — idiomatic for I/O-bound work
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> fetchFromRemote("service-a"));
    executor.submit(() -> fetchFromRemote("service-b"));
}
```

Virtual threads change the calculus: the reason to avoid blocking calls (because they tie up an expensive OS thread) largely disappears. You can write plain blocking code — `future.get()`, JDBC queries, HTTP calls — and get concurrency "for free" from the JVM's scheduling.

Structured concurrency (`StructuredTaskScope`, still in preview as of recent LTS releases — verify current status before using in production) builds on virtual threads to make the fan-out/fan-in pattern explicit and safe: if one subtask fails, the scope cancels the others; the scope cannot exit until all subtasks are done. It eliminates the class of bugs where a task outlives the code that started it.

```java
// Structured concurrency sketch (preview API — verify current status)
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var taskA = scope.fork(() -> fetchA());
    var taskB = scope.fork(() -> fetchB());
    scope.join().throwIfFailed();
    combine(taskA.get(), taskB.get());
}
```

### Failure modes of shared mutable state

Before the toolkit, a brief catalogue of what goes wrong without it:

**Race condition** — two threads read-modify-write the same variable without synchronization. The interleaving that loses an update is usually rare in testing and common under load.

**Visibility failure** — one thread writes a value; another thread's CPU cache holds a stale copy and never sees the write. This is not hypothetical: the JVM and hardware are permitted to reorder and cache unless you provide synchronization. (The memory model is the subject of L08; for now, know that j.u.c classes handle visibility for you.)

**Deadlock** — thread A holds lock 1 and waits for lock 2; thread B holds lock 2 and waits for lock 1. Both wait forever.

**Thread leak** — tasks submitted to an executor that is never shut down, or threads started that are never joined. The JVM cannot exit until all non-daemon threads finish.

**Starvation** — a thread that never gets scheduled because others always hold the lock or the CPU.

The toolkit solves most of these structurally. Use it; do not roll your own locking unless you have a very specific reason.

---

## The workflow (copy this)

1. **Identify independent work.** Ask: "Which of my subtasks do not depend on each other's results?" Those are candidates for parallelism. Tasks with dependencies must be chained, not parallelized.

2. **Choose a thread model.**
   - CPU-bound tasks: fixed pool sized to `Runtime.getRuntime().availableProcessors()` (or slightly above).
   - I/O-bound tasks: virtual thread per task executor (Java 21+) or a larger fixed pool on older versions.
   - If you are on a pre-21 JVM and need thousands of concurrent I/O tasks: consider reactive libraries (not covered here) or reconsider whether you need that scale.

3. **Create the executor explicitly, not via a static global.** Pass it into the code that needs it. This makes it easy to shut down and easy to test with a single-threaded executor.

4. **Submit tasks as `CompletableFuture.supplyAsync(task, executor)`.** Collect the futures in a list immediately — do not block inside the submission loop.

5. **Fan in with `CompletableFuture.allOf(futures).join()`.** Then extract results from each individual future. Handle `exceptionally` or `handle` per-future if you want partial results; otherwise one failure propagates through `allOf`.

6. **Apply timeouts per-task with `orTimeout` or on the aggregate.** Never call bare `get()` in production code.

7. **Shut down the executor in a `finally` block or a try-with-resources pattern.** Call `shutdown()` first (no new tasks), then `awaitTermination` with a reasonable timeout, then `shutdownNow()` (interrupt running tasks) if it still has not drained. Log whether it drained cleanly.

8. **Test with failure injection.** Make one of your tasks throw. Verify the others complete and the executor shuts down.

---

## Produce the artifact

The handle for this lesson is a `ConcurrentTaskRunner` that fans out a list of independent string-fetching tasks, composes the results, handles partial failure, applies a per-task timeout, and shuts down cleanly. Build this in full; understand every line.

```java
package concurrency;

import java.util.List;
import java.util.Optional;
import java.util.concurrent.*;
import java.util.stream.Collectors;

/**
 * Fans out independent tasks across a thread pool, composes results,
 * handles partial failure, applies timeouts, and shuts down cleanly.
 */
public class ConcurrentTaskRunner {

    private final ExecutorService executor;
    private final long taskTimeoutMs;

    public ConcurrentTaskRunner(int poolSize, long taskTimeoutMs) {
        // Named thread factory so stack traces are readable
        this.executor = Executors.newFixedThreadPool(poolSize, r -> {
            Thread t = new Thread(r);
            t.setName("task-runner-" + t.threadId());
            t.setDaemon(false); // non-daemon: JVM waits for us on exit
            return t;
        });
        this.taskTimeoutMs = taskTimeoutMs;
    }

    /**
     * For Java 21+: use virtual threads instead of a fixed pool.
     * Uncomment and replace the constructor body above.
     *
     *   this.executor = Executors.newVirtualThreadPerTaskExecutor();
     */

    /**
     * Fan out: submit all tasks, collect futures immediately.
     * Fan in: wait for all, collect results (null = that task failed or timed out).
     */
    public List<Optional<String>> runAll(List<Callable<String>> tasks) {
        // Step 1: fan out — submit every task, wrap with timeout, collect futures
        List<CompletableFuture<Optional<String>>> futures = tasks.stream()
            .map(task -> CompletableFuture
                .supplyAsync(() -> {
                    try {
                        return task.call();
                    } catch (Exception e) {
                        throw new RuntimeException(e);
                    }
                }, executor)
                .orTimeout(taskTimeoutMs, TimeUnit.MILLISECONDS)   // per-task timeout
                .handle((result, ex) -> {
                    if (ex != null) {
                        // Log and absorb: one failure does not kill the others
                        System.err.println("Task failed: " + ex.getMessage());
                        return Optional.<String>empty();
                    }
                    return Optional.of(result);
                })
            )
            .collect(Collectors.toList());

        // Step 2: fan in — wait for all futures to complete
        CompletableFuture<Void> all = CompletableFuture.allOf(
            futures.toArray(new CompletableFuture[0])
        );

        // join() on allOf blocks until everything is done or failed.
        // Because we used .handle() above, no future here will complete exceptionally —
        // failures are already absorbed into Optional.empty().
        all.join();

        // Step 3: collect results
        return futures.stream()
            .map(CompletableFuture::join) // safe: already completed
            .collect(Collectors.toList());
    }

    /**
     * Shut down the pool. Always call this when done.
     * Pattern: shutdown → awaitTermination → shutdownNow if needed.
     */
    public void shutdown(long awaitSeconds) {
        executor.shutdown(); // stop accepting new tasks
        try {
            if (!executor.awaitTermination(awaitSeconds, TimeUnit.SECONDS)) {
                System.err.println("Pool did not drain in time; forcing shutdown.");
                List<Runnable> abandoned = executor.shutdownNow(); // interrupt threads
                System.err.println("Abandoned tasks: " + abandoned.size());
            } else {
                System.out.println("Pool shut down cleanly.");
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
            Thread.currentThread().interrupt(); // restore interrupt status
        }
    }

    // -----------------------------------------------------------------------
    // Demo
    // -----------------------------------------------------------------------

    public static void main(String[] args) throws InterruptedException {
        ConcurrentTaskRunner runner = new ConcurrentTaskRunner(
            Runtime.getRuntime().availableProcessors(),
            2_000 // 2-second per-task timeout
        );

        // Simulate five independent tasks: some succeed, one is slow, one fails
        List<Callable<String>> tasks = List.of(
            () -> { Thread.sleep(200); return "Result from service A"; },
            () -> { Thread.sleep(300); return "Result from service B"; },
            () -> { Thread.sleep(100); throw new RuntimeException("Service C is down"); },
            () -> { Thread.sleep(3_000); return "Result from service D (will time out)"; },
            () -> { Thread.sleep(400); return "Result from service E"; }
        );

        System.out.println("Submitting " + tasks.size() + " tasks...");
        long start = System.currentTimeMillis();

        List<Optional<String>> results = runner.runAll(tasks);

        long elapsed = System.currentTimeMillis() - start;
        System.out.printf("All tasks done in %d ms%n", elapsed);

        for (int i = 0; i < results.size(); i++) {
            System.out.printf("Task %d: %s%n", i,
                results.get(i).orElse("<failed or timed out>"));
        }

        runner.shutdown(5);
    }
}
```

Expected output (elapsed time will be around 2,000 ms — bounded by the timeout, not the 3,000 ms task):

```
Submitting 5 tasks...
Task failed: <timeout message for D>
Task failed: Service C is down
All tasks done in ~2003 ms
Task 0: Result from service A
Task 1: Result from service B
Task 2: <failed or timed out>
Task 3: <failed or timed out>
Task 4: Result from service E
Pool shut down cleanly.
```

### Exercises to deepen the handle

**Exercise 1 — Virtual threads.** If you are on Java 21+, replace the fixed pool with `Executors.newVirtualThreadPerTaskExecutor()`. Submit ten thousand tasks that each sleep 50 ms. Observe that it completes in roughly 50 ms rather than in batches. Notice that `orTimeout` and `handle` work identically — the API does not change, only the thread model underneath.

**Exercise 2 — Structured concurrency (preview).** Rewrite `runAll` using `StructuredTaskScope.ShutdownOnFailure`. Observe how the scope automatically cancels remaining tasks when one fails, rather than letting you absorb failures manually.

**Exercise 3 — Bounded concurrency with a semaphore.** Suppose your tasks call a rate-limited external API (max 3 concurrent calls). Add a `Semaphore(3)` and acquire it inside the `supplyAsync` lambda, releasing it in a `finally` block. Verify with logging that no more than 3 tasks run simultaneously.

**Exercise 4 — Concurrent accumulation.** Instead of returning `List<Optional<String>>`, accumulate results into a `ConcurrentHashMap<String, String>` keyed by task name. Notice that you do not need external locking because `ConcurrentHashMap.put` is thread-safe. Compare with a plain `HashMap` and note why that would be a data race.

**Exercise 5 — Shutdown under load.** Call `runner.shutdown(0)` (zero-second wait) while tasks are still running. Observe `shutdownNow()` being called, tasks receiving `InterruptedException`, and the abandoned-task count being nonzero. This is the failure mode you must handle in any long-running service.

---

## Pitfalls

### Pitfall 1: Calling `get()` without a timeout

```java
// WRONG — blocks forever if the task hangs
String result = future.get();

// RIGHT — always bound your waits
String result = future.get(5, TimeUnit.SECONDS);
```

A hanging task will hang your thread. In a server, that means all request-handling threads eventually pile up waiting, and the service stops responding. Always pass a timeout. `CompletableFuture.orTimeout()` is cleaner than a manual `get` with timeout because it propagates the timeout as an exceptional completion through the chain.

---

### Pitfall 2: Forgetting to shut down the executor

```java
// WRONG — the pool's threads are non-daemon; the JVM will not exit
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(task);
// ... no shutdown ...
```

Non-daemon threads prevent JVM exit. Your `main` method returns but the process keeps running. Always shut down the pool, even in test code. A common safe pattern:

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
    // ... use pool ...
} finally {
    pool.shutdown();
    pool.awaitTermination(30, TimeUnit.SECONDS);
}
```

Java 19+ introduced `ExecutorService` extending `AutoCloseable`, so `try-with-resources` works directly on newer JDK versions — verify this against your target version.

---

### Pitfall 3: Submitting tasks one-at-a-time and blocking immediately

```java
// WRONG — sequential, not parallel. You block on each task before starting the next.
for (Callable<String> task : tasks) {
    String result = pool.submit(task).get(); // blocks here each iteration
    results.add(result);
}

// RIGHT — submit all first, then collect results
List<Future<String>> futures = new ArrayList<>();
for (Callable<String> task : tasks) {
    futures.add(pool.submit(task)); // submit without blocking
}
for (Future<String> f : futures) {
    results.add(f.get(5, TimeUnit.SECONDS)); // now collect
}
```

The wrong version is purely sequential — you get no parallelism at all.

---

### Pitfall 4: Swallowing `InterruptedException`

```java
// WRONG — clears the interrupt flag; the thread no longer knows it was interrupted
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    // silently ignored — catastrophic in thread pool code
}

// RIGHT — either rethrow, or restore the flag
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // restore the flag
    return; // or rethrow, or handle appropriately
}
```

Thread pools use interruption as the signal for `shutdownNow()`. If your tasks swallow `InterruptedException`, they will not stop when asked, and your pool will not drain.

---

### Pitfall 5: Using the common ForkJoinPool for blocking tasks

```java
// RISKY — CompletableFuture without an executor uses ForkJoinPool.commonPool()
CompletableFuture.supplyAsync(() -> blockingDatabaseCall()); // ties up the common pool
```

The common `ForkJoinPool` is shared across the JVM (including parallel streams). Blocking tasks in it starve other users. Always pass an explicit executor for I/O-bound or blocking work. Reserve the common pool for CPU-bound, non-blocking tasks.

---

### Pitfall 6: Sharing mutable state between tasks without synchronization

```java
// WRONG — data race: multiple tasks writing to a plain ArrayList concurrently
List<String> results = new ArrayList<>();
List<Future<?>> futures = tasks.stream()
    .map(task -> pool.submit(() -> results.add(task.call()))) // race!
    .collect(toList());

// RIGHT — use a concurrent collection, or collect results from futures after joining
List<String> results = new CopyOnWriteArrayList<>();
// or better: collect from Future.get() in the main thread after all tasks complete
```

The canonical pattern is to return values from tasks (via `Callable`/`Future`/`CompletableFuture`) and aggregate them in the calling thread after joining. That avoids shared mutable state entirely.

---

### Pitfall 7: Creating a new executor per request

```java
// WRONG — creates and leaks a new thread pool for every HTTP request
public Response handle(Request req) {
    ExecutorService pool = Executors.newFixedThreadPool(4); // new pool every time!
    // ... use pool ...
    // forgot to shut down ...
}
```

Thread pools are expensive to create and must be explicitly shut down. Create them once at application startup (or injected as a dependency) and reuse them for the lifetime of the application.

---

### Pitfall 8: `CompletableFuture.allOf` with no timeout on the aggregate

Even if you timeout individual tasks, the `allOf` join has no deadline:

```java
// If tasks absorb their own exceptions, allOf will complete — but if not:
CompletableFuture.allOf(futures).join(); // can block indefinitely if a future hangs

// Add a timeout to the aggregate:
CompletableFuture.allOf(futures)
    .orTimeout(10, TimeUnit.SECONDS)
    .join();
```

In the artifact above, per-task `handle` ensures no future stays incomplete; the `allOf` will always complete. If you remove the `handle`, you need an aggregate timeout or you risk blocking forever.

---

## Terms used

**Thread** — A unit of execution with its own stack, sharing heap memory with other threads in the same JVM process. In standard Java, one-to-one with an OS thread.

**Virtual thread** — A JVM-managed lightweight thread (Project Loom, Java 21+) that does not map one-to-one with an OS thread. Enables blocking code at massive scale.

**ExecutorService** — An abstraction that decouples task submission from thread management. Manages a pool of threads and a queue of pending tasks.

**Runnable** — A functional interface for a task with no return value and no checked exception: `void run()`.

**Callable\<V\>** — A functional interface for a task that returns a value and may throw a checked exception: `V call() throws Exception`.

**Future\<V\>** — A handle to an async computation. Provides `get()` to block for the result, `cancel()` to attempt cancellation, and `isDone()` to poll.

**CompletableFuture\<T\>** — A `Future` that can be completed manually and supports a rich combinator API for chaining, combining, and error-handling async computations without blocking.

**Fan-out/fan-in** — A concurrency pattern: submit N independent tasks simultaneously (fan out), then wait for all and combine their results (fan in).

**Thread pool** — A fixed set of reusable threads that pick up tasks from a queue. Avoids the cost of creating and destroying threads per task.

**Daemon thread** — A thread that does not prevent JVM exit. Non-daemon threads do.

**Race condition** — A bug where program behavior depends on the unpredictable interleaving of concurrent operations on shared mutable state.

**ConcurrentHashMap** — A thread-safe hash map with fine-grained internal locking, allowing concurrent reads and segmented writes without a global lock.

**BlockingQueue** — A thread-safe queue where producers block when the queue is full and consumers block when it is empty. The backbone of producer/consumer designs.

**AtomicInteger / AtomicLong** — Lock-free single-variable wrappers that use CPU-level compare-and-set (CAS) operations for thread-safe updates.

**CountDownLatch** — A one-shot synchronization aid: threads call `await()` and block until another thread has called `countDown()` n times.

**Semaphore** — A synchronization aid that limits concurrent access to a resource to at most n threads.

**InterruptedException** — The checked exception thrown when a thread is interrupted while blocked. Must never be silently swallowed in thread-pool code.

**shutdown() / shutdownNow()** — `shutdown()` stops accepting new tasks but lets current tasks finish. `shutdownNow()` attempts to interrupt running tasks and returns the list of tasks that never started.

**awaitTermination** — Blocks the calling thread until the pool has drained, or a timeout expires, or the thread is interrupted.

**Structured concurrency** — A programming model (preview in recent Java) where subtasks are scoped to a lexical block; the scope cannot exit until all its tasks are done, and failure in one cancels the rest.

**orTimeout / completeOnTimeout** — `CompletableFuture` methods (Java 9+) that attach a deadline to an async computation: `orTimeout` completes exceptionally on deadline; `completeOnTimeout` substitutes a default value.

**ForkJoinPool.commonPool()** — The default executor for `CompletableFuture.supplyAsync` (no executor argument) and parallel streams. Shared across the JVM; not suitable for blocking tasks.

---

## Going deeper

This lesson taught you to *use* concurrency correctly — pick the right executor, compose futures, handle failures, shut down cleanly. What it did not teach is *why* any of this is correct at the memory level.

**The next rung (L08 — The Java Memory Model and Correct Concurrency)** answers that question rigorously. You will learn what "happens-before" means and why it is the only guarantee you get about visibility between threads. You will diagnose a real race condition in happens-before terms, understand exactly why `synchronized`, `volatile`, and j.u.c classes provide safety (and why naive code does not), and apply the minimal correct fix with a written proof of why it is sufficient. The insight from that rung will change how you read every piece of concurrent code — including the `ConcurrentTaskRunner` you just built.

**Recommended study before L08:**
- Re-read the `ConcurrentTaskRunner` and ask: "What prevents `results` from being partially visible to the main thread after `allOf().join()`?" The answer is in the happens-before guarantee of `CompletableFuture` — you will prove it in L08.
- Read the `java.util.concurrent` package Javadoc introduction — it has a concise statement of the happens-before relationships the package guarantees. It is short and precise.
- Experiment with `AtomicInteger.incrementAndGet()` vs a plain `int++` in a shared-counter scenario and observe the difference in results under contention. That experiment will motivate L08 more than any explanation.
