# Concurrency: Threads, Atomics, and Memory Ordering
> **A data race is not a wrong answer**: it is undefined behavior, and the optimizer is allowed to assume your program does not have one.

**Tier:** Advanced  ·  **Lesson handle:** Write a program with a genuine data race, catch it under ThreadSanitizer, then fix it three ways — a mutex, a `seq_cst` atomic, and a correctly paired `release`/`acquire` atomic — and state the happens-before edge each fix establishes.

---

## Intuition

Imagine a shared office whiteboard and two people who never speak.

Alice writes the quarterly numbers on the board. Bob reads them. There is no rule about when either of them shows up. This is what most people picture when they hear "shared memory concurrency," and it produces the wrong intuition, because it assumes there *is* a board, and that what Alice wrote is what Bob sees.

The real hardware is worse. Alice does not write on the board — she writes on a sticky note at her own desk and *intends* to walk it over eventually. Bob does not read the board — he reads from a photocopy he took at some unspecified point in the past. Both of them have an assistant (the CPU's store buffer, the cache hierarchy) who reorders errands for efficiency, and a manager (the compiler) who reads their to-do lists in advance and rewrites them, deleting steps that "obviously" don't matter and reordering the rest.

Now add the part with no analogue in C#: **the manager rewrote the to-do lists on the assumption that Alice and Bob never touch the same thing at the same time.** That was not an observation. It was a premise, granted by the language. If they do touch the same thing at the same time, the rewritten lists were derived from a false premise, and the result is not "Bob reads a stale number." The result is that the whole schedule is meaningless — steps deleted, a value torn in half, a loop that never ends.

Map it:

- **Alice's sticky note** — a write that has not become visible to other threads yet.
- **Bob's photocopy** — a read served from a cache or a register the compiler kept a value in.
- **The assistant reordering errands** — hardware reordering (store buffers, out-of-order execution).
- **The manager rewriting the lists** — compiler optimization, which is far more aggressive than the hardware.
- **A synchronization operation** (mutex unlock/lock, release store/acquire load) — the *only* thing that makes Alice walk her note over and forces Bob to throw away his photocopy. It creates a **happens-before** edge, and happens-before is the entire content of the C++ memory model.
- **The false premise** — the data race. This is the part to internalize before you write a line of threaded C++.

Everything below is the machinery for creating those edges deliberately.

---

## What's actually happening

### Threads are real OS threads

```cpp
#include <thread>

void work(int id);

std::thread t(work, 1);  // spawns an actual OS thread, right now
t.join();                // block until it finishes
```

`std::thread` is a thin handle over a kernel thread — pthreads on Linux, a Win32 thread on Windows. There is no scheduler of C++'s own, no M:N multiplexing (contrast Go's goroutines from the Go track), no event loop. Each one costs a real stack (typically 8 MB of reserved address space on Linux) and a real context switch. You launch dozens, not hundreds of thousands.

This is your first divergence from both of Ben's daily languages. In TypeScript there is one thread and an event loop; `await` yields, it does not parallelize. In C#, `async`/`await` is also concurrency-without-parallelism at its core — a state machine over a thread pool — and `Task` hides the threads from you. `std::thread` hides nothing. When two `std::thread`s touch the same `int`, two CPU cores are genuinely writing the same cache line at the same nanosecond.

### The joinable-destructor rule: `std::thread` calls `std::terminate`

```cpp
{
    std::thread t(work, 1);
}   // t is still joinable here -> ~thread() calls std::terminate(). Program dies.
```

This looks like a language design mistake and is actually a deliberate one. The destructor of a still-joinable `std::thread` has three options: join (silently block for an unbounded time in a destructor — including during stack unwinding from an exception), detach (let the thread outlive the data it was pointing at — a use-after-free factory), or terminate. The committee chose the one that is loud. A joinable `std::thread` that goes out of scope is a bug you did not finish writing, and the language refuses to guess which bug it was.

So every `std::thread` must be `join()`ed or `detach()`ed on **every** path, including exceptional ones. Which means it wants RAII — which is exactly what C++20 added.

### `std::jthread`: auto-joining, plus cooperative cancellation

```cpp
#include <thread>
#include <stop_token>

{
    std::jthread t(work, 1);
}   // ~jthread(): request_stop(), then join(). Always. Including on unwind.
```

`std::jthread` (C++20) is `std::thread` with a correct destructor. It is the default choice; reach for `std::thread` only when you truly want detachment semantics.

It also carries a `std::stop_token`. If the callable's first parameter is a `std::stop_token`, `jthread` passes one in:

```cpp
void poller(std::stop_token st) {
    while (!st.stop_requested()) {
        do_one_unit_of_work();
    }
}
std::jthread t(poller);   // t.request_stop() from anywhere; ~jthread does it too
```

This is C++'s `CancellationToken`. Same shape as C#, same cooperative contract: nothing kills the thread, the thread has to look.

### Mutexes, and why you never lock by hand

```cpp
#include <mutex>

std::mutex m;
int shared = 0;

void bump() {
    std::lock_guard<std::mutex> lk(m);   // lock in ctor
    shared += 1;
}                                        // unlock in dtor, on every path
```

RAII lock wrappers, in increasing capability:

| Wrapper | What it gives you | Use when |
|---|---|---|
| `std::lock_guard` | Lock on construct, unlock on destruct. Nothing else. Zero overhead. | The default. 90% of cases. |
| `std::unique_lock` | Movable, deferrable, unlockable/relockable early, supports timed locks. | You need `condition_variable` (it requires this), or early unlock. |
| `std::scoped_lock` | Locks **several** mutexes at once with a deadlock-avoiding algorithm. | Any time you hold 2+ locks. Also fine as a C++17 drop-in for `lock_guard`. |

`std::scoped_lock` earns its place. Two mutexes, two threads, opposite orders is the textbook deadlock:

```cpp
// Thread A                       // Thread B
std::lock_guard la(mA);           std::lock_guard lb(mB);
std::lock_guard lb(mB);           std::lock_guard la(mA);   // deadlock
```

The two fixes: (1) impose a **global lock order** — every site that takes both takes them in the same order, documented and reviewed; or (2) take them together:

```cpp
std::scoped_lock lk(mA, mB);   // internally std::lock(): try-and-back-off, no deadlock
```

`scoped_lock` doesn't care what order you name them in. It uses a back-off protocol rather than acquiring in sequence. Prefer it over the discipline of a global lock order, because it is enforced by the machine rather than by everyone remembering.

The C# comparison: `lock (obj) { }` is `Monitor.Enter`/`Exit` in a `try/finally` — structurally the same idea as `lock_guard`, with the compiler writing it. C++ makes you name the wrapper, and in exchange you get `scoped_lock`, which C# has no equivalent for.

### `std::condition_variable` and the predicate overload

A condition variable lets a thread sleep until another thread signals that some condition may now be true.

```cpp
#include <condition_variable>
#include <mutex>
#include <queue>

std::mutex m;
std::condition_variable cv;
std::queue<int> q;

void producer(int v) {
    {
        std::lock_guard<std::mutex> lk(m);
        q.push(v);
    }
    cv.notify_one();     // notify outside the lock: the waiter would just re-block
}

int consumer() {
    std::unique_lock<std::mutex> lk(m);
    cv.wait(lk, [] { return !q.empty(); });   // <-- the predicate overload
    int v = q.front();
    q.pop();
    return v;
}
```

`wait` atomically unlocks the mutex and sleeps; on wake it re-locks before returning. It needs `unique_lock` precisely because it must unlock and relock — `lock_guard` cannot do that.

The predicate matters for two independent reasons, and people usually only know the first:

1. **Spurious wakeups.** `wait` is permitted to return without any `notify` having happened. This is not a bug in the implementation; it is allowed by the standard because on some platforms the underlying futex wait can return early (e.g. on signal delivery), and forbidding it would cost every waiter a re-check anyway.
2. **Stolen wakeups.** Even with a real `notify_one`, another thread may be scheduled first and take the item. You wake up, the queue is empty again.

The predicate overload is exactly this loop, written for you:

```cpp
while (!pred()) { wait(lk); }
```

So the rule is unconditional: **always use the predicate overload.** A bare `cv.wait(lk)` is correct only in the vanishingly rare case where you have independently proven the condition holds. Treat a bare `wait` in review as a bug until proven otherwise.

### `std::atomic`, and what "lock-free" means

```cpp
#include <atomic>

std::atomic<long long> counter{0};
counter.fetch_add(1);                    // atomic read-modify-write
long long v = counter.load();            // atomic read
counter.store(5);                        // atomic write
```

An atomic operation is indivisible: no other thread can observe it half-done, and — critically — **concurrent atomic accesses are not a data race.** That is the entire point. `std::atomic<T>` is what makes concurrent access to `T` defined at all.

`std::atomic<T>` works for any trivially copyable `T`, but only *some* map to real hardware instructions. The rest are implemented with a hidden lock:

```cpp
static_assert(std::atomic<long long>::is_always_lock_free);   // compile-time, per-type
std::atomic<MyBigStruct> big;
bool ok = big.is_lock_free();                                 // runtime, per-object
```

`is_always_lock_free` is a `constexpr` member you can `static_assert` on — use it. `is_lock_free()` is the runtime query, which exists because on some platforms lock-freedom depends on the object's alignment. If you have an `std::atomic<SomeStruct>` that is not lock-free, you have a mutex you cannot see, cannot tune, and cannot use with a condition variable. That is almost never what you wanted.

### The memory model: happens-before is the whole story

Here is the actual guarantee C++ gives you, stated exactly:

> If a write W and a read R access the same memory location, at least one is a write, they are not both atomic, and there is no **happens-before** relationship between them — that is a **data race**, and the behavior of the entire program is **undefined**.

Read the shape of that: it is not a rule about what R returns. It is a rule about whether your program means anything. If W happens-before R, R sees W (or something later). If not, you do not get a stale value — you get no program.

`happens-before` is built from two pieces:

- **Sequenced-before**: ordinary program order within a single thread.
- **Synchronizes-with**: a cross-thread edge, created only by a synchronization operation — a release store paired with an acquire load of that value, a mutex unlock paired with a subsequent lock of the same mutex, thread creation, `join`, and a few others.

Chain them and you get happens-before. There is no other source of visibility guarantees in the language. Not `volatile`, not "it's just an int," not "the write is only 4 bytes so it's atomic on x86."

### The release/acquire edge, drawn

This is the diagram to hold in your head. `data` is a plain `int`. `flag` is `std::atomic<bool>`.

```
   Thread A (producer)                     Thread B (consumer)
   ───────────────────────                 ───────────────────────

   data.a = 7;          ┐
   data.b = 42;         ├─ plain writes,
   config = "prod";     ┘  no ordering yet
                                            while (!flag.load(acquire))
   flag.store(true, release) ──────────────────►  ... spin ...
        │                    synchronizes-with        │
        │                    (B's acquire load             ▼
        │                     read the value          [edge established]
        │                     A's release store           │
        │                     wrote)                      ▼
        ▼                                            read data.a  -> 7   guaranteed
   (anything A does after                            read data.b  -> 42  guaranteed
    the store is NOT                                 read config  -> "prod" guaranteed
    covered by this edge)                                 │
                                                          ▼
                                                     everything A did BEFORE
                                                     the release store is visible.
                                                     Nothing about what A did after.
```

Two properties to notice, because they are what "one-way barrier" means:

- The **release store** publishes everything sequenced-before it in thread A. Prior reads and writes cannot sink *below* the store — that is the one direction it blocks. It says nothing about operations that come after it in A: those are free to be hoisted *above* the store, and are not covered by the edge.
- The **acquire load** protects everything sequenced-after it in thread B. Later reads and writes cannot be hoisted *above* the load — again, one direction only. It says nothing about what B did before it, which may sink below.

That is what "one-way barrier" means: each blocks motion in exactly one direction, and they block opposite directions, so together they close the gap.

They pair. A release alone guarantees nothing to a reader that does a relaxed load. An acquire alone guarantees nothing about a writer that did a relaxed store. The edge exists only when both sides opt in **and** the acquire load actually reads the value the release store wrote.

### Every `memory_order`, precisely

| Value | Exact guarantee | Cost on x86-64 | Cost on ARM64 |
|---|---|---|---|
| `relaxed` | Atomicity only. No ordering with any other memory operation, in either direction. Other threads may observe your relaxed writes in a different order than you issued them. | Free (plain load/store) | Free (`ldr`/`str`) |
| `consume` | Intended: ordering only for reads *data-dependent* on the loaded value (for RCU-style pointer publication on weakly-ordered hardware). **Discouraged by the standard** (P0371R1, still in force). Every real implementation strengthens it to `acquire`. Treat as: write `acquire`. | — | — |
| `acquire` (loads) | No read or write sequenced-after this load may be reordered before it. Pairs with a release store to establish happens-before. | Free | `ldar` or a `dmb ishld` |
| `release` (stores) | No read or write sequenced-before this store may be reordered after it. Pairs with an acquire load. | Free | `stlr` or a `dmb ish` |
| `acq_rel` | Both, for a read-modify-write (`fetch_add`, `exchange`, `compare_exchange_*`). Acquire on the read half, release on the write half. | ~free (RMW is already a `lock` prefix) | — |
| `seq_cst` | Everything `acq_rel` gives, **plus** a single total order over all `seq_cst` operations that every thread agrees on. The default. | `mfence` or `lock xchg` on stores | `stlr`/`ldar` + fences |

The x86-64 column explains a real trap: on x86, `acquire`/`release` are *free* — the hardware already gives you that ordering. Weakening `seq_cst` to `acquire`/`release` on x86 buys you nothing at all on loads and only the store fence on stores. Meanwhile the compiler is still free to reorder around your weakened operations, so you've taken on the reasoning cost of relaxed ordering and gained approximately zero. On ARM64 the difference is real. Benchmark on the hardware you ship on, not the one you develop on.

### The decision table: what to actually reach for

| Tool | Guarantee | Cost | Reach for it when |
|---|---|---|---|
| **`std::mutex` + `lock_guard`/`scoped_lock`** | Full mutual exclusion. Unlock synchronizes-with the next lock. Protects arbitrarily many variables and invariants across them. | ~20ns uncontended; a syscall + context switch when contended | **The default. Start here, always.** Correct by construction, composable, readable, debuggable. Uncontended mutexes are much cheaper than folklore suggests. |
| **`std::atomic` (`seq_cst`)** | Atomicity + single global total order matching source order intuition. | One `lock`-prefixed instruction or `mfence` | You need exactly one variable to be shared, and a mutex around it is genuinely the bottleneck. Counters, flags, stop signals. |
| **`acquire`/`release`** | One-way paired barriers. Publication of a payload via a flag. | Free on x86; a cheap barrier on ARM | You have profiled, you can name the edge, and you can write the pairing down in a comment. Producer publishes payload, consumer observes flag. |
| **`relaxed`** | Atomicity. Nothing else. | Free | The value is genuinely independent of everything else: a statistics counter you read once at shutdown, a `shared_ptr` refcount increment. If you cannot articulate why no ordering is needed, you need ordering. |
| **`volatile`** | **Nothing.** Not a threading tool. See below. | — | MMIO registers, `sig_atomic_t` in signal handlers, `setjmp`. That is the complete list. |

The opinionated version: **use a mutex. If you profile and the mutex is the bottleneck, use a `seq_cst` atomic. If you profile again and `seq_cst` is the bottleneck, and you are on weakly-ordered hardware, and you can state the happens-before edge in one sentence, then weaken to `acquire`/`release`.** Every step down that ladder requires a number, not an opinion. Lock-free code that is subtly wrong is indistinguishable from lock-free code that is right, for years, until a compiler upgrade.

### `volatile` is not atomic — and this one will bite you specifically

In C# (and Java), `volatile` has **memory semantics**: a volatile read is an acquire, a volatile write is a release. It is a real, if blunt, threading tool. `volatile int flag` in C# genuinely publishes prior writes.

In C++, `volatile` means: *do not optimize away accesses to this object, and do not reorder them relative to other volatile accesses.* That is all. It says nothing about:

- **Atomicity.** A `volatile int64_t` on a 32-bit target is two separate stores. A reader can see half of each.
- **Ordering relative to non-volatile accesses.** The compiler may freely move your ordinary writes across a volatile write.
- **Hardware.** `volatile` emits no fences. The CPU's store buffer reorders your volatile stores relative to other threads' view exactly as it pleases.

So this, which is correct-ish in C#, is a data race in C++ and therefore undefined behavior:

```cpp
volatile bool ready = false;   // WRONG. Not atomic, no ordering, still a race.
int payload = 0;

void producer() { payload = 42; ready = true; }
void consumer() { while (!ready) {} std::cout << payload; }  // UB, both on ready and payload
```

The fix is `std::atomic<bool> ready`. `volatile` in C++ exists for memory-mapped I/O (where a read has a side effect on hardware and must not be elided) and for `volatile sig_atomic_t` in signal handlers. If you are reaching for `volatile` because of threads, you want `std::atomic`. Every time, no exceptions.

### `std::async`, `future`, `promise` — and the destructor that blocks

```cpp
#include <future>

std::future<int> f = std::async(std::launch::async, compute, 42);
int result = f.get();   // blocks until ready; rethrows any exception from the task
```

`std::future<T>`/`std::promise<T>` are a one-shot channel: the promise side sets a value (or an exception), the future side gets it. `std::async` wraps "run this and give me a future."

Two gotchas, one of them notorious:

**1. The default launch policy is a coin flip.** `std::async(f)` with no policy is `std::launch::async | std::launch::deferred` — the implementation may run `f` on a new thread, *or* defer it to run synchronously inside `get()`. If it defers and you never call `get()`, `f` never runs at all. Always pass `std::launch::async` explicitly.

**2. The future returned by `std::async` blocks in its destructor.** This is unique to `async`'s futures and it surprises everyone:

```cpp
{
    std::async(std::launch::async, slow_task_a);   // temporary future
    std::async(std::launch::async, slow_task_b);   // temporary future
}
```

You wrote what looks like "run both concurrently." It runs them **sequentially**. Each temporary `future` is destroyed at the end of its full-expression, and `~future()` on an `async`-produced future blocks until the task completes. So `slow_task_a` finishes before `slow_task_b` even starts. This was the committee's compromise to avoid `std::async` silently detaching threads, and it is why `std::async` is largely deprecated in practice. Name your futures, or use `std::jthread`, or use a real task system.

For anything beyond one-shot fire-and-get, `std::async` is the wrong tool. Which brings us to the future direction.

### Where this is going: `std::execution` in C++26

C++26 (technically complete per WG21's March 2026 London/Croydon meeting, currently in ISO ballot) adds `std::execution` — the senders/receivers framework. It is the standard's answer to structured, composable asynchrony: a *sender* describes work that will produce a value, a *scheduler* says where it runs, and you compose them with algorithms (`then`, `when_all`, `let_value`) into a graph that is only started when you connect it to a receiver. It gives C++ what `Task` composition gives C#, plus cancellation and execution-context control, without `std::async`'s destructor semantics.

It does not change anything in this lesson. `std::execution` is a structuring layer; the memory model underneath is exactly the one described here. A data race inside a sender is still undefined behavior.

### Common misconceptions, collected

- *"A data race just means I might read a stale value."* No. It means undefined behavior for the whole program.
- *"`int` writes are atomic on x86, so it's fine."* The hardware store may be atomic; the **compiler** is still allowed to keep the value in a register, invent extra reads, or delete the loop. The race is in the abstract machine, not the ISA.
- *"`volatile` fixes it."* In C++, no. See above.
- *"Atomics are always faster than mutexes."* An uncontended mutex is ~20ns. A contended atomic on a hot cache line can be worse than a mutex, because every core fights for exclusive ownership of the line. Measure.
- *"TSan will find my races."* Only the ones that **actually execute** on a run. It is a dynamic tool, not a proof.
- *"`seq_cst` is slow, so I should use relaxed."* `seq_cst` is free on x86 loads. Weakening costs you correctness reasoning immediately and buys you nothing measurable most of the time.

---

## The workflow (copy this)

1. **Default to not sharing.** The cheapest correct concurrency is threads that own their data and hand it off once at the end. Before adding a mutex, ask if the data can be partitioned per-thread and merged after `join`.

2. **If you must share, reach for `std::mutex` + `std::scoped_lock`.** Wrap the mutex and the data it protects in the same class, with the mutex `private`. If the mutex is reachable without the data, someone will forget to take it.

3. **Never lock or unlock by hand.** `lock_guard` by default, `unique_lock` when a condition variable forces it, `scoped_lock` whenever more than one mutex is involved.

4. **If you hold two locks, take them with one `scoped_lock`.** If that is impossible, write the global lock order in a comment at every site and enforce it in review.

5. **Every `cv.wait` gets the predicate overload.** No exceptions. Notify outside the lock.

6. **Use `std::jthread`, not `std::thread`.** You get the correct destructor for free and a `stop_token` for cancellation.

7. **Build with sanitizers wired in from the first commit:**
   ```
   g++ -std=c++20 -O2 -g -pthread -fsanitize=thread  race.cpp -o race_tsan
   g++ -std=c++20 -O2 -g -pthread -fsanitize=address race.cpp -o race_asan
   ```
   ASan and TSan are mutually exclusive — they both rewrite memory access and cannot coexist in one binary. Build two binaries, run both in CI.

8. **Run TSan against a test that actually exercises the concurrency.** TSan finds races on executed paths only. A race in a code path your test never runs is a race TSan never sees.

9. **Only after all of the above, and only with a profile in hand, consider atomics.** Start at `seq_cst`. Weaken only when a benchmark says so, and write the happens-before edge in a comment next to every weakened operation.

---

## Produce the artifact

One program, four modes. It contains a genuine data race, then the same problem fixed three ways. Build it, run each mode, then run mode `race` under TSan.

```cpp
// race.cpp — the lesson handle, in one file.
//
//   g++ -std=c++20 -O2 -g -pthread race.cpp -o race
//   g++ -std=c++20 -O2 -g -pthread -fsanitize=thread race.cpp -o race_tsan
//
//   ./race race    ./race mutex    ./race atomic    ./race handoff
//   ./race_tsan race

#include <atomic>
#include <cstdlib>
#include <iostream>
#include <mutex>
#include <string>
#include <thread>
#include <vector>

namespace {

constexpr int kThreads = 4;
constexpr int kIters   = 100'000;
constexpr long long kExpected = static_cast<long long>(kThreads) * kIters;

// ---------------------------------------------------------------------------
// MODE 1: the bug. A genuine data race.
// ---------------------------------------------------------------------------
long long g_racy = 0;   // plain long long, touched by 4 threads, no synchronization

void racy_worker() {
    for (int i = 0; i < kIters; ++i) {
        // Three machine operations: load, add, store. Nothing makes them
        // indivisible, and nothing establishes happens-before between threads.
        //
        // This is NOT "sometimes we lose an increment." Per [intro.races],
        // two threads accessing the same non-atomic location, at least one
        // writing, with no happens-before edge between them, is a DATA RACE,
        // and a data race makes the behavior of the ENTIRE PROGRAM undefined.
        //
        // At -O2 the compiler is entitled to notice that (in a race-free
        // program, which it may assume this is) nobody else can touch g_racy
        // inside the loop -- so it may hoist the load out, keep the running
        // total in a register, and do ONE store at the end. Four threads then
        // each store ~kIters and the total collapses toward kIters, not
        // kThreads*kIters. The number you get is not a lost-update count.
        // It is meaningless.
        g_racy = g_racy + 1;
    }
}

// ---------------------------------------------------------------------------
// MODE 2: fix with a mutex.
// Happens-before edge: unlock() of g_mu synchronizes-with the next lock()
// of g_mu. So every increment happens-before every later increment, and the
// final read in main() happens-after all of them (via join()).
// ---------------------------------------------------------------------------
long long  g_guarded = 0;
std::mutex g_mu;

void mutex_worker() {
    for (int i = 0; i < kIters; ++i) {
        std::lock_guard<std::mutex> lk(g_mu);   // lock in ctor, unlock in dtor
        g_guarded = g_guarded + 1;              // now inside the critical section
    }
}

// ---------------------------------------------------------------------------
// MODE 3: fix with a seq_cst atomic.
// Happens-before edge: concurrent atomic accesses are, by definition, not a
// data race. fetch_add is one indivisible read-modify-write. seq_cst puts all
// of them into a single total order every thread agrees on.
// ---------------------------------------------------------------------------
std::atomic<long long> g_atomic{0};
static_assert(std::atomic<long long>::is_always_lock_free,
              "atomic<long long> is not lock-free here; there is a hidden mutex");

void atomic_worker() {
    for (int i = 0; i < kIters; ++i) {
        // memory_order_seq_cst is the default; spelled out for the lesson.
        // For a counter nobody orders anything else against, relaxed would
        // also be correct -- but say that only with a benchmark in hand.
        g_atomic.fetch_add(1, std::memory_order_seq_cst);
    }
}

// ---------------------------------------------------------------------------
// MODE 4: fix with a correctly paired release/acquire.
// This is a different problem shape -- publication, not counting -- because
// release/acquire is a PUBLICATION tool, not a counting tool.
//
// Happens-before edge: the release store to g_ready synchronizes-with the
// acquire load in the consumer that reads `true`. Everything the producer
// did BEFORE the release store therefore happens-before everything the
// consumer does AFTER the acquire load. g_payload is a plain struct and is
// never atomic -- and reading it is nevertheless race-free, because the edge
// carries it. That is the whole trick.
// ---------------------------------------------------------------------------
struct Payload {
    int a = 0;
    int b = 0;
};

Payload           g_payload{};          // plain, non-atomic. Carried by the edge.
std::atomic<bool> g_ready{false};       // the flag that carries the edge.

void producer() {
    g_payload.a = 7;                              // plain write
    g_payload.b = 42;                             // plain write
    g_ready.store(true, std::memory_order_release);  // publishes both, above
}

void consumer() {
    // Acquire load. Nothing below may be hoisted above this line.
    while (!g_ready.load(std::memory_order_acquire)) {
        // Spinning on an atomic load is not a data race -- it is atomic.
        // (A real spin loop would want std::this_thread::yield() or a
        // pause intrinsic. Kept bare here so the ordering is the only topic.)
    }
    // Guaranteed by the release/acquire pairing: 7 and 42. Not "probably."
    std::cout << "consumer observed a=" << g_payload.a
              << " b=" << g_payload.b << "\n";
}

}  // namespace

int main(int argc, char** argv) {
    const std::string mode = (argc > 1) ? argv[1] : "race";

    if (mode == "race") {
        {
            std::vector<std::jthread> ts;
            for (int i = 0; i < kThreads; ++i) ts.emplace_back(racy_worker);
        }   // ~vector -> ~jthread on each -> join. Scope exit is the barrier.
        std::cout << "racy    total = " << g_racy
                  << "  (expected " << kExpected << ")  [UNDEFINED BEHAVIOR]\n";

    } else if (mode == "mutex") {
        {
            std::vector<std::jthread> ts;
            for (int i = 0; i < kThreads; ++i) ts.emplace_back(mutex_worker);
        }
        std::cout << "mutex   total = " << g_guarded
                  << "  (expected " << kExpected << ")\n";

    } else if (mode == "atomic") {
        {
            std::vector<std::jthread> ts;
            for (int i = 0; i < kThreads; ++i) ts.emplace_back(atomic_worker);
        }
        std::cout << "atomic  total = " << g_atomic.load()
                  << "  (expected " << kExpected << ")\n";

    } else if (mode == "handoff") {
        {
            std::jthread c(consumer);
            std::jthread p(producer);
        }   // both joined here
        std::cout << "handoff done\n";

    } else {
        std::cerr << "usage: " << argv[0] << " race|mutex|atomic|handoff\n";
        return EXIT_FAILURE;
    }
    return EXIT_SUCCESS;
}
```

### Step-by-step trace

1. **`./race race`** — four `jthread`s hammer `g_racy` with an unsynchronized read-modify-write. At `-O0` you will typically see a number a bit under 400000 (real lost updates, because the load/add/store interleave). At `-O2` you may well see something near 100000, because the compiler hoisted the accumulator into a register for the whole loop — a transformation that is perfectly legal *given the premise that the program is race-free*. Both numbers are equally meaningless: the program has no defined behavior. **This is the point of the mode.** The `-O0` number looks like a bug you could reason about. The `-O2` number reveals that you cannot.

2. **`./race_tsan race`** — TSan instruments every memory access and maintains a vector clock per thread, so it detects the *absence of a happens-before edge* rather than a bad output value. It reports even if the run happened to produce 400000.

3. **`./race mutex`** — exactly 400000, every time. Each `lock_guard` unlock synchronizes-with the next lock, chaining all 400000 increments into one happens-before order.

4. **`./race atomic`** — exactly 400000, every time. No mutex, no critical section; `fetch_add` is one indivisible RMW and `seq_cst` totally orders them.

5. **`./race handoff`** — always `a=7 b=42`. Never `a=7 b=0`, never `a=0 b=42`. The consumer may spin for a while, but when it exits the loop, both plain writes are visible.

6. In every non-race mode, `~jthread` joins before `main` reads the result, and `join()` itself creates a happens-before edge — the thread's completion happens-before `join()` returns. Without that, reading `g_guarded` in `main` would itself be a race.

### The TSan report shape

Run `./race_tsan race`. You get something structurally like this (addresses and line numbers will differ):

```
==================
WARNING: ThreadSanitizer: data race (pid=48213)
  Write of size 8 at 0x55d1c4e0a2c0 by thread T2:            <-- WHAT: an 8-byte write
    #0 racy_worker() race.cpp:34 (race_tsan+0x4c1a)          <-- WHERE: the store
    #1 void std::__invoke_impl<...>(...) invoke.h:61

  Previous read of size 8 at 0x55d1c4e0a2c0 by thread T1:    <-- THE OTHER ACCESS
    #0 racy_worker() race.cpp:34 (race_tsan+0x4c0e)          <-- same line: g_racy = g_racy + 1
    #1 void std::__invoke_impl<...>(...) invoke.h:61

  Location is global 'g_racy' of size 8 at 0x55d1c4e0a2c0    <-- WHICH OBJECT, by name
      (race_tsan+0x00000000f2c0)

  Thread T2 (tid=48216, running) created by main thread at:  <-- PROVENANCE of each thread
    #0 pthread_create <null> (libtsan.so.2+0x605b8)
    #1 std::thread::_M_start_thread(...) thread.cc:147
    #2 main race.cpp:141

  Thread T1 (tid=48215, running) created by main thread at:
    #0 pthread_create <null> (libtsan.so.2+0x605b8)
    #2 main race.cpp:141
==================
ThreadSanitizer: reported 1 warnings
```

The four things to read, in order: **the pair of conflicting accesses** (a write and a read, same address, different threads, at least one a write — that is the definition of a race, quoted back at you); **the named location** (`global 'g_racy'`), which tells you what to protect; **both stack traces**, which tell you the two sites that need the edge; **the thread creation traces**, which tell you which threads are even in play. TSan is telling you a happens-before edge is missing between those two stacks. Every fix in this file is a different way of adding one.

Note what TSan does *not* say: it does not say the answer was wrong. It never checked the answer. It reports the missing edge, which is the actual bug.

### The subtlest correctness point: the payload is not atomic, and that is the whole trick

In mode `handoff`, `g_payload` is a plain `struct Payload` with two plain `int`s. The producer writes them with plain, non-atomic stores. The consumer reads them with plain, non-atomic loads. Two threads, same memory, one writing.

That looks exactly like the data race in mode `race`. It is not one, and the difference is the entire content of the release/acquire pairing.

The race definition has an escape clause: two conflicting accesses are a race *only if there is no happens-before relationship between them*. The release store to `g_ready` synchronizes-with the acquire load that reads `true`. That single edge, on a single `bool`, transitively orders **everything sequenced-before the store in the producer** ahead of **everything sequenced-after the load in the consumer**. The plain writes to `g_payload.a` and `.b` are sequenced-before the store. The plain reads are sequenced-after the load. So: writes happen-before reads. No race. Fully defined.

Three ways to break it, each of which silently reintroduces UB:

- **Weaken the store to `relaxed`.** The atomic itself stays race-free — but no synchronizes-with edge is created, so the payload accesses have no happens-before between them and are a race again. The consumer may legally see `a=0`.
- **Weaken the load to `relaxed`.** Same outcome, from the other side. The pairing needs both halves.
- **Move a payload write below the release store.** The release is one-way. It publishes what came before it, and says nothing about what comes after.

This is why "state the happens-before edge" is a real review requirement and not a slogan. In mode `handoff` the edge is one sentence: *the `release` store to `g_ready` synchronizes-with the `acquire` load that observes `true`, so the producer's writes to `g_payload` happen-before the consumer's reads of it.* If you cannot write that sentence for a piece of lock-free code, the code is not finished — regardless of whether it passes.

---

## Pitfalls

### 1. A joinable `std::thread` goes out of scope

**Symptom:** The program dies abruptly with `terminate called without an active exception`, often on an error path that "shouldn't matter."

**What happens:** `~std::thread()` on a still-joinable thread calls `std::terminate()`. The classic version: you call `t.join()` at the end of a function, an exception is thrown before that line, the stack unwinds, and the destructor terminates the process instead of propagating your exception.

**Fix:** Use `std::jthread`. Its destructor requests stop and joins, on every path including unwinding. If you must use `std::thread`, wrap it in an RAII joiner — but there is no reason to write that class in C++20.

---

### 2. `volatile` used as a threading primitive

**Symptom:** Works in debug, works on x86, hangs forever at `-O2` or on ARM. Or "works" for two years and then breaks on a compiler upgrade.

**What happens:** You brought a C# reflex into C++. C# `volatile` has acquire/release semantics; C++ `volatile` has *none*. It suppresses elision and reorders only relative to other volatile accesses. It emits no fences, provides no atomicity, and does not stop the compiler from moving your ordinary writes across it. The access is still a data race, so the program is still undefined.

**Fix:** `std::atomic<T>`. If you want a plain flag, `std::atomic<bool>` — `store`/`load` default to `seq_cst`, which is what you meant. Reserve `volatile` for memory-mapped hardware registers and `volatile sig_atomic_t` in signal handlers.

---

### 3. Bare `cv.wait(lk)` without a predicate

**Symptom:** A worker wakes up and processes an empty queue — a crash on `q.front()`, or a corrupted item. Rare, load-dependent, unreproducible locally.

**What happens:** Two independent causes. Spurious wakeup: `wait` may return with no `notify` at all, which the standard explicitly permits. Stolen wakeup: a real `notify_one` fired, but another thread got scheduled first and took the item, so the condition is false again by the time you run.

**Fix:** Always `cv.wait(lk, [&]{ return condition; })`. It is exactly `while (!pred()) wait(lk);` and it handles both causes. Treat any bare `wait` in review as a defect.

---

### 4. Lock-order inversion deadlock

**Symptom:** The process hangs under load. `gdb -p <pid>` then `thread apply all bt` shows two threads each blocked in `__lll_lock_wait`, each holding what the other wants.

**What happens:** Thread A took `mA` then `mB`; thread B took `mB` then `mA`. Neither can proceed. It usually appears only under real concurrency, which is why it reaches production.

**Fix:** `std::scoped_lock lk(mA, mB);` — it uses a try-and-back-off algorithm and cannot deadlock regardless of the order you name them. When taking locks in separate scopes is unavoidable, define a global lock order (e.g. by address, or by a documented hierarchy) and enforce it in review. TSan detects lock-order inversions too, including ones that did not actually deadlock on that run.

---

### 5. Assuming a data race just means a stale value

**Symptom:** A racy counter reads plausibly at `-O0`, and at `-O2` a loop never terminates, a null check disappears, or the count collapses to roughly 1/N of the truth.

**What happens:** You reasoned about the hardware and forgot the compiler. The optimizer's premise is that the program is race-free, so it may cache the shared variable in a register across the whole loop, invent extra loads, or prove a spin loop's condition never changes and turn it into `while(true){}`. None of these are "reordering" — they are consequences of a false premise.

**Fix:** Internalize that the race is in the abstract machine, not the ISA. "It's a single aligned 4-byte store, that's atomic on x86" is irrelevant to what the compiler is permitted to do to the code around it. Every shared mutable location is either protected by a mutex or is a `std::atomic`. There is no third category.

---

### 6. Unpaired memory orders

**Symptom:** A lock-free handoff works on x86 for years, then produces impossible states (a fully-published payload whose fields are zero) on ARM64 — a new laptop, an AWS Graviton instance, a phone.

**What happens:** One side was weakened without the other — a `relaxed` store paired with an `acquire` load, or vice versa. No synchronizes-with edge is created, so the payload accesses have no happens-before and are a race. x86's strong hardware ordering hides this completely; ARM64's weak ordering does not.

**Fix:** Weaken in *pairs*, never one side at a time. Write the edge in a comment at both the store and the load, naming each other. Test on ARM64 in CI if you ship there. Or, better: use `seq_cst` until a profile on the target hardware justifies otherwise.

---

### 7. `std::async` temporaries running sequentially

**Symptom:** You "parallelized" a batch and the wall-clock time did not move at all — it is exactly the sum of the parts.

**What happens:** The `future` returned by `std::async` blocks in its destructor until the task completes. A `std::async(...)` call whose result you do not bind to a named variable is a temporary, destroyed at the end of its full-expression — so each task is joined before the next one launches. Related: the default launch policy permits `deferred`, so an unnamed-policy `async` may not run on a thread at all.

**Fix:** Bind every future to a named variable that outlives the launch loop (`std::vector<std::future<T>>`), and always pass `std::launch::async` explicitly. For anything more than a one-shot call, prefer `std::jthread` or a real task framework.

---

### 8. False sharing on independent atomics

**Symptom:** You gave each thread its own counter to eliminate contention, and throughput got *worse* than the single shared counter.

**What happens:** From L06: the CPU's unit of coherence is the 64-byte cache line, not the variable. Four `std::atomic<long long>` in an array occupy 32 bytes — one line. Every core's write invalidates that line in every other core's cache, so four "independent" counters ping-pong one line between cores. The counters are logically independent and physically adjacent, and the hardware only sees the physics.

**Fix:** Pad to a cache line: `struct alignas(std::hardware_destructive_interference_size) Counter { std::atomic<long long> v{0}; };` (the constant is C++17 `<new>`; GCC warns about ABI-dependence on it, so a `constexpr size_t kLine = 64;` with `alignas(kLine)` is the common pragmatic alternative). Verify with `perf stat -e cache-misses`. Note that this is invisible to TSan — false sharing is not a race, it is correct code that is slow.

---

## Terms used

**thread**
An OS-scheduled execution context with its own stack and registers, sharing the address space with its process. `std::thread`/`std::jthread` are handles to real kernel threads — not green threads, not tasks, not a pool.

**joinable**
A `std::thread` object that still represents a running (or finished-but-unreaped) thread. Destroying a joinable `std::thread` calls `std::terminate`. Becomes non-joinable after `join()`, `detach()`, or being moved from.

**`std::jthread`**
C++20's auto-joining thread. Its destructor calls `request_stop()` then `join()`. Optionally passes a `std::stop_token` as the callable's first parameter. The correct default.

**`std::stop_token`**
A cooperative cancellation signal, C++20. `stop_requested()` is checked by the thread; nothing forcibly stops anything. The analogue of C#'s `CancellationToken`.

**data race**
Two threads access the same memory location, at least one access is a write, neither access is atomic, and there is no happens-before relationship between them. Per the standard, this makes the behavior of the entire program **undefined** — not merely nondeterministic.

**happens-before**
The partial order that determines memory visibility. Built by chaining *sequenced-before* (program order within a thread) with *synchronizes-with* (cross-thread edges from synchronization operations). If a write does not happen-before a read, the read is not guaranteed to see it — and if neither is atomic, it is a race.

**synchronizes-with**
The cross-thread edge. Created by: a release store paired with an acquire load that reads its value; a mutex unlock paired with a later lock of the same mutex; thread creation; `join()`; and a few others. Not created by `volatile`, by "it's just an int," or by hope.

**`std::mutex`**
A mutual-exclusion lock. Unlock synchronizes-with the next lock of the same mutex, which is what makes the critical section's writes visible to the next holder. Never lock or unlock it by hand.

**`std::lock_guard` / `std::unique_lock` / `std::scoped_lock`**
RAII lock wrappers. `lock_guard` is the minimal default. `unique_lock` is movable and can unlock early — required by `condition_variable`. `scoped_lock` (C++17) takes multiple mutexes at once via a deadlock-avoiding algorithm.

**spurious wakeup**
A `condition_variable::wait` returning without any matching `notify`. Explicitly permitted by the standard. Together with stolen wakeups, this is why the predicate overload of `wait` is mandatory.

**`std::atomic<T>`**
A type whose operations are indivisible and — critically — whose concurrent access is *not* a data race. The only way to share a mutable location without a mutex.

**lock-free**
An `std::atomic<T>` whose operations compile to real atomic hardware instructions rather than an internal mutex. Query with the `constexpr` `is_always_lock_free` (per-type, `static_assert`-able) or the runtime `is_lock_free()` (per-object, since alignment can matter).

**`memory_order_relaxed`**
Atomicity with no ordering guarantees whatsoever, in either direction. Correct only for values genuinely independent of all other memory — a statistics counter, a refcount increment.

**`memory_order_acquire` / `memory_order_release`**
Paired one-way barriers. A release store publishes everything sequenced-before it; an acquire load protects everything sequenced-after it. An edge exists only when both sides opt in and the acquire load reads the released value.

**`memory_order_acq_rel`**
Both halves at once, for read-modify-write operations (`fetch_add`, `exchange`, `compare_exchange_*`).

**`memory_order_seq_cst`**
The default. Everything `acq_rel` provides plus a single total order over all `seq_cst` operations that all threads agree on. This is the ordering that matches naive intuition, which is exactly why it is the default.

**`memory_order_consume`**
Specified, but discouraged by the standard (P0371R1) and strengthened to `acquire` by every real implementation. Intended for RCU-style dependency-ordered pointer publication. Do not write it.

**`volatile`**
"Do not elide or reorder accesses to this object relative to other volatile accesses." No atomicity, no fences, no ordering against non-volatile accesses. **Not a threading tool in C++**, unlike C# and Java. For MMIO and signal handlers.

**false sharing**
Two logically independent variables landing in the same 64-byte cache line, so writes from different cores ping-pong the line between caches. Correct but slow; invisible to TSan; fixed with `alignas` padding.

---

## Going deeper

### Where this actually shows up

- **Folly** (Meta) and **Abseil** (Google) both ship carefully-audited lock-free primitives — `folly::MPMCQueue`, Abseil's `Mutex` — and both are written by people who benchmark on ARM and x86 before weakening a single memory order. Read their comments; the pairing sentences are written down at every site.
- **LMAX Disruptor** (originally Java, widely ported to C++ for trading systems) is the canonical cache-line-padded ring buffer. It exists specifically because false sharing dominated its throughput.
- **The Linux kernel's RCU** is the reason `memory_order_consume` was standardized at all. It gets the dependency ordering via `rcu_dereference` and compiler barriers rather than the C++ facility, precisely because the C++ one was unusable.
- **DPDK** and kernel-bypass networking stacks pin threads to cores and use relaxed atomics for ring indices — the narrow case where relaxed is genuinely right, and where they measured.

### Things worth building next

1. **Break the handoff deliberately.** In mode `handoff`, change the store to `memory_order_relaxed`. It will almost certainly still print `a=7 b=42` on x86 forever. That is the lesson: on x86, the broken version is indistinguishable from the correct one by testing. Run it under TSan — TSan models the C++ memory model, not x86, and will report the race that the hardware hid.

2. **Write a lock-free SPSC ring buffer** with `relaxed` index loads and `acquire`/`release` on the publish/consume points. It is the smallest program where weakening is actually defensible, and it will force you to write the edge sentences.

3. **Measure the mutex.** Benchmark mode `mutex` against mode `atomic` at 1, 2, 4, and 16 threads. The crossover point is usually not where people assume, and the contended-atomic case can lose. Do this before you ever argue that a mutex is too slow.

4. **Find the false sharing.** Give each thread its own `std::atomic<long long>` in a plain array, measure, then `alignas(64)` each one and measure again. `perf stat -e cache-misses,cache-references` shows you the mechanism.

### Further reading

- [P0371R1: Temporarily discourage memory_order_consume](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0371r1.html) — three pages, and the clearest statement of why a standardized feature can be unusable. Read it to understand what "specified but discouraged" means in practice, and why every compiler quietly upgrades it to `acquire`.
- [P0668R5: Revising the C++ memory model](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0668r5.html) — the C++20 memory-model repair. Worth reading for the discussion of what `seq_cst` actually cost to specify correctly; it will calibrate how much respect the weaker orders deserve.
- [ThreadSanitizer C++ manual](https://github.com/google/sanitizers/wiki/threadsanitizercppmanual) — the tool's own documentation: what it instruments, its ~5–15x slowdown and ~5–10x memory overhead, its suppression files, and the explicit statement that it needs all code compiled with `-fsanitize=thread`. Read it before you trust or dismiss a report.
- **Herb Sutter, "atomic<> Weapons"** (C++ and Beyond 2012, on YouTube) — three hours, still the single best explanation of the C++ memory model in existence. The section on why `seq_cst` is the default and why weakening is a benchmark-only decision is the argument this lesson is compressing.
- **Anthony Williams, *C++ Concurrency in Action* (2nd ed.)** — the reference book. Chapter 5 is the memory model; it is the one treatment that works through the orderings with diagrams rather than prose alone.
- [cppreference: memory_order](https://en.cppreference.com/w/cpp/atomic/memory_order) — the precise normative wording plus worked examples of each ordering, including the release-sequence rules this lesson skipped. Go here when you need the exact guarantee rather than the intuition.

### Bridge to L08

Notice what happened in mode `race`. The bug was not that the count came out wrong. The bug was that the program stopped having a defined meaning, and the *symptom* — a plausible-looking 397,214 at `-O0`, a bizarre 100,003 at `-O2` — was downstream of that. You could not debug it from the number. The number was a shadow.

That pattern is not specific to concurrency. It is the shape of every undefined behavior in C++, and a data race is only one entry on a long list that also includes reading one past the end of an array, using an object after it is freed, overflowing a signed integer, and dereferencing a pointer you later check for null. Every one of them behaves the same way: the compiler assumes it cannot happen, optimizes on that premise, and produces a program whose failure mode has no obvious relationship to the mistake. This is why `-O0` works and `-O2` crashes, and why "my tests pass" is not evidence of correctness in this language.

L08 is that lesson in full: what UB actually means to an optimizer, how it travels backwards in time and deletes code you wrote, and the tooling — ASan, UBSan, TSan, MSan, warnings-as-errors, clang-tidy — that is the only professional answer, along with an honest account of what each of those tools cannot catch.

The mental leap from L07 to L08 is from *"I know one way to lose defined behavior"* to *"I know the whole category, and I have the tools pointed at it."*
