# The Scheduler, Memory Model, and Data Races
> **Correctness by reasoning, not by luck**: understand the runtime beneath goroutines and the formal guarantees that let you prove a concurrent program is sound.

**Tier:** Advanced  ·  **Lesson handle:** Write a program with a genuine data race, catch it under the race detector, then fix it two ways (channel-based and mutex-based) and articulate the happens-before edge each fix establishes.

---

## Intuition

Imagine a busy short-order kitchen. There are three roles:

- **Cooks (goroutines)** — the actual workers doing things.
- **Burners (OS threads, called Ms in Go)** — the physical stations a cook stands at to do real work. There are only a few burners; many cooks share them.
- **Expeditors (logical processors, called Ps)** — the coordinator who assigns cooks to burners and manages the queue of waiting orders.

When a cook needs to wait — say, an oven timer hasn't gone off — the expeditor pulls them off the burner and parks them, then sends another cook to use that burner. No burner ever sits idle just because one cook is blocked. This is Go's scheduler in miniature.

Now think about the shared prep counter. Two cooks both reach for the same bowl at once. One grabs it, adds flour, sets it down. The other grabs it at the same moment, adds flour again. The result is not twice as much flour — it's undefined. Maybe the bowl falls. Maybe you get the right amount. Maybe you get triple. You can never reason about it. That is a **data race**: two goroutines accessing the same memory location concurrently, with at least one write, with no synchronization between them. The Go specification says a program with a data race has **undefined behavior** — the runtime is free to produce any result whatsoever, including results that look correct most of the time and only fail under load or on a specific CPU count.

The **memory model** is the formal contract Go makes about when one goroutine's writes become visible to another goroutine's reads. Without that contract, the compiler and CPU are free to reorder, cache, or elide operations in ways that maximize performance but destroy the assumptions concurrent code might make. The memory model tells you exactly which operations establish a **happens-before** edge: a guarantee that everything one goroutine did before event A is visible to another goroutine that observes event B, provided A happens-before B.

The good news: Go gives you simple, powerful tools to establish those edges — channels and mutexes — and a **race detector** built into the toolchain that catches races at runtime before they become production nightmares.

---

## What's actually happening

### The G-M-P Scheduler Model

The Go runtime multiplexes goroutines (Gs) onto OS threads (Ms, for "machine") through a layer of logical processors (Ps). The critical design choices:

**Goroutines are cheap.** A goroutine starts with a small stack (a few kilobytes) that grows and shrinks dynamically. You can have hundreds of thousands of them. An OS thread typically has a fixed multi-megabyte stack and is expensive to create and context-switch.

**P count controls parallelism.** The number of Ps is controlled by `GOMAXPROCS`, which defaults to the number of logical CPUs on the machine. Each P has a local run queue of goroutines ready to execute. A P can only execute goroutines while it holds an M (OS thread). If a goroutine makes a blocking syscall, the runtime detaches the M from the P so the P can pick up another M (or create one) and keep running other goroutines. Blocking on a channel or `sync.Mutex` is handled differently — the goroutine is parked in a wait queue and the P immediately finds another G to run, without involving a new OS thread at all.

**Work stealing.** When a P's local queue is empty, it steals goroutines from the tail of another P's queue. This keeps all Ps busy without central coordination.

**Scheduling is cooperative-plus-preemptive.** Early Go used purely cooperative scheduling: a goroutine yielded only at function calls or explicit blocking operations. This meant a tight loop with no function calls could starve other goroutines on the same P. Modern Go adds asynchronous preemption via signals: the runtime can interrupt a running goroutine at safe points even in a tight loop. You still get excellent throughput, but starvation is no longer possible the way it once was.

**What `GOMAXPROCS` means in practice.** Setting `GOMAXPROCS(1)` means at most one goroutine runs at a time — you get concurrency (interleaving) but not parallelism (simultaneous execution). Data races can still occur even with `GOMAXPROCS(1)` because the scheduler can preempt goroutines at arbitrary points. Races are a property of the memory model, not just of hardware parallelism. Never set `GOMAXPROCS(1)` as a "fix" for races.

```mermaid
flowchart TD
    G["Goroutines (G)<br/>cheap, thousands possible"] --> P["Logical Processors (P)<br/>count = GOMAXPROCS"]
    P --> M["OS Threads (M)<br/>fewer, expensive to context-switch"]
    M --> CPU["CPU cores"]
    P -.->|"steals work from"| P2["another P's run queue"]
```

*Ps hold the run queues and decide parallelism; Ms are the OS threads that actually execute; a G only runs while a P and an M are paired.*

### The Go Memory Model

The Go memory model (documented at go.dev/ref/mem) defines happens-before as a partial order over memory operations. The key guarantees:

**Within a single goroutine,** operations happen in the order written. The compiler may reorder them internally for optimization, but the observable behavior within that goroutine matches program order.

**Across goroutines,** you get no guarantee unless you create a happens-before edge. The ways to do this in idiomatic Go:

1. **Channel send happens-before the corresponding receive completes.** If goroutine A sends on `ch` and goroutine B receives from `ch`, everything A did before the send is guaranteed visible to B after the receive.
2. **Channel close happens-before a receive that returns the zero value.** Closing a channel is a synchronization event.
3. **Buffered channels:** A receive from a buffered channel of capacity C happens-before the C-th send on that channel completes. This is the rule that allows using a buffered channel as a semaphore.
4. **`sync.Mutex` Unlock happens-before any subsequent Lock.** Everything a goroutine did before calling `Unlock` is visible to the next goroutine that acquires the same lock.
5. **`sync.Once.Do`:** The function f passed to `once.Do(f)` completes before any `Do` call returns — this is how `sync.Once` guarantees safe lazy initialization.
6. **`sync/atomic`:** Atomic operations establish happens-before edges in a carefully specified way (see the memory model spec for the exact rules).
7. **`go` statement:** The `go` statement that launches a goroutine happens-before the goroutine's execution begins, but that's the only guarantee — nothing about when it completes unless you add synchronization.

Everything else — reading and writing a plain variable from two goroutines without one of the above mechanisms — is a data race and produces undefined behavior.

### Data Races vs Race Conditions

These terms are often conflated but are distinct:

- A **data race** is a specific low-level violation: two goroutines access the same memory location concurrently, at least one is a write, and there is no synchronization. The Go race detector catches these mechanically.
- A **race condition** is a higher-level logical bug where the correctness of a program depends on the interleaving of operations, even if each individual memory access is synchronized. Example: checking whether a map key exists and then inserting it as two separate mutex-guarded operations — another goroutine can insert between your check and your write. This is a TOCTOU (time-of-check-time-of-use) bug, a race condition that the race detector will not find because no individual access is unsynchronized.

Fixing data races is necessary but not sufficient for correctness.

### The Race Detector

The race detector is a dynamic analysis tool built into the Go toolchain. Enable it with the `-race` flag:

```
go run -race main.go
go test -race ./...
go build -race -o myapp
```

The race detector instruments every memory access and every synchronization event. At runtime, it maintains a shadow memory structure that tracks which goroutine last wrote each memory location and which synchronization operations have been observed. When it sees a read and a write (or two writes) to the same location with no happens-before edge between them, it immediately reports the race with a full stack trace of both conflicting accesses.

Important properties of the race detector:
- **It only reports races that actually occur during a run.** If your test suite doesn't exercise the racy path, the detector stays silent. A clean `-race` run is not a proof of correctness; it's evidence.
- **It has overhead.** Typically 5–10x slower and 2–10x more memory. This is fine for tests and development; you would not run it in production on every binary (though some teams do run it on a fraction of production traffic).
- **It is not a static analyzer.** Tools like `go vet` and `staticcheck` can catch some concurrency issues statically, but they are not a substitute for the race detector.
- **It does not catch race conditions, only data races.**

### Goroutine Leaks

A goroutine that is started but never allowed to exit is a goroutine leak. Leaked goroutines accumulate over the lifetime of a program, consuming memory (their stacks) and potentially holding resources (open files, connections, lock ownership) forever.

The most common cause: a goroutine is blocked waiting to receive on a channel, but the channel is never sent to and never closed. The goroutine will wait forever.

```go
// Leak: nothing ever sends on done, so this goroutine is immortal.
func doWork() {
    done := make(chan struct{})
    go func() {
        <-done // blocks forever
        fmt.Println("done")
    }()
    // done is not closed, not sent to
}
```

Detection tools:
- `runtime.NumGoroutine()` — returns the count of live goroutines; watch for monotonic growth.
- The `net/http/pprof` package exposes a goroutine profile at `/debug/pprof/goroutine` that shows all live goroutines and their stack traces.
- The `goleak` library (github.com/uber-go/goleak) can be added to tests to assert that no unexpected goroutines are running after a test completes.

---

## The workflow (copy this)

Follow these steps exactly. Each step builds on the previous one.

**1. Write a program with a genuine data race.**

Create `race_demo/main.go`. The program increments a shared counter from multiple goroutines with no synchronization.

**2. Observe the broken output without the race detector.**

```
cd race_demo
go run main.go
```

Note the output. It may look correct sometimes, wrong other times, or consistently wrong depending on your machine's CPU count and scheduler timing. This unpredictability is the problem.

**3. Catch the race with the detector.**

```
go run -race main.go
```

Read the output carefully. The detector will print two stack traces: the goroutine performing the current conflicting access, and the goroutine that performed the previous conflicting access. It will also print `DATA RACE` and exit (by default) after the first detected race.

**4. Fix with a mutex.**

Add a `sync.Mutex`. Articulate aloud: "The `Unlock` in goroutine A happens-before the `Lock` in goroutine B, so goroutine B is guaranteed to see A's increment."

**5. Verify the mutex fix.**

```
go run -race main.go
```

No race report. Output is deterministically correct.

**6. Fix with a channel instead.**

Replace the mutex with a channel-based design. A single goroutine owns the counter; others send increment requests to it. Articulate aloud: "The send on the request channel happens-before the receive, so the owner goroutine sees the increment request, and the send on the reply channel happens-before the requester reads the result."

**7. Verify the channel fix.**

```
go run -race main.go
```

No race report. Output is deterministically correct.

**8. Run the tests with `-race`.**

Add a test. Run `go test -race ./...`. Make this a habit: always run tests under `-race` in CI.

**9. Introduce and detect a goroutine leak.**

Add `runtime.NumGoroutine()` prints before and after a function that leaks a goroutine. Observe the count growing.

---

## Produce the artifact

### Step 1 — The racy program

```go
// race_demo/main.go
package main

import (
	"fmt"
	"sync"
)

func main() {
	const numGoroutines = 1000
	counter := 0

	var wg sync.WaitGroup
	wg.Add(numGoroutines)

	for i := 0; i < numGoroutines; i++ {
		go func() {
			defer wg.Done()
			counter++ // DATA RACE: concurrent unsynchronized write
		}()
	}

	wg.Wait()
	fmt.Println("Final counter:", counter) // often not 1000
}
```

Run this with and without `-race`. Without the detector you might see 998 or 1000 or something else; it depends on timing. With `-race` you will see a report like:

```
==================
WARNING: DATA RACE
Write at 0x00c0000b4010 by goroutine 8:
  main.main.func1()
      /path/race_demo/main.go:18 +0x44

Previous write at 0x00c0000b4010 by goroutine 7:
  main.main.func1()
      /path/race_demo/main.go:18 +0x44

Goroutine 8 (running) created at:
  main.main()
      /path/race_demo/main.go:15 +0x88
...
==================
Final counter: 947
Found 1 data race(s)
exit status 66
```

The two stack traces show you exactly where both conflicting accesses happened. This is the race detector at its most useful: it tells you not just that there is a race, but where both sides of the race are.

### Step 2 — Mutex fix

```go
// race_demo/mutex_fix.go (replace main.go content, or use build tags)
package main

import (
	"fmt"
	"sync"
)

func main() {
	const numGoroutines = 1000
	counter := 0
	var mu sync.Mutex

	var wg sync.WaitGroup
	wg.Add(numGoroutines)

	for i := 0; i < numGoroutines; i++ {
		go func() {
			defer wg.Done()
			mu.Lock()
			counter++ // safe: protected by mu
			mu.Unlock()
			// Happens-before edge:
			// mu.Unlock() in goroutine A happens-before mu.Lock() in goroutine B.
			// So every goroutine sees the previous goroutine's increment.
		}()
	}

	wg.Wait()
	fmt.Println("Final counter:", counter) // always 1000
}
```

**The happens-before argument:** Each call to `mu.Unlock()` happens-before the next `mu.Lock()` on the same mutex. This means the write to `counter` inside the lock is fully visible to the next goroutine that acquires the lock. The total order of lock acquisitions creates a chain of happens-before edges that serializes all writes.

### Step 3 — Channel fix

```go
// race_demo/channel_fix.go
package main

import (
	"fmt"
	"sync"
)

// counter owns the counter variable. Only it reads or writes counter.
// Other goroutines communicate with it by sending on inc and receiving on result.
func counter(inc <-chan struct{}, result chan<- int, done <-chan struct{}) {
	n := 0
	for {
		select {
		case <-inc:
			n++
		case <-done:
			result <- n
			return
		}
	}
}

func main() {
	const numGoroutines = 1000

	inc := make(chan struct{}, numGoroutines) // buffered so goroutines don't block
	result := make(chan int, 1)
	done := make(chan struct{})

	go counter(inc, result, done)

	var wg sync.WaitGroup
	wg.Add(numGoroutines)
	for i := 0; i < numGoroutines; i++ {
		go func() {
			defer wg.Done()
			inc <- struct{}{} // send increment request
			// Happens-before edge:
			// Send on inc happens-before receive on inc in the counter goroutine.
			// So the counter goroutine is guaranteed to see each increment request.
		}()
	}

	wg.Wait()
	close(done) // signal counter to return result

	fmt.Println("Final counter:", <-result) // always 1000
}
```

**The happens-before argument:** A send on a channel happens-before the corresponding receive completes. When goroutine A sends on `inc`, the counter goroutine's receive happens after that send in the happens-before order. The counter goroutine is the only entity that reads or writes `n` — no other goroutine can race with it because the communication channel is the only way to reach it. This is the **share memory by communicating** idiom in its clearest form.

### Step 4 — Goroutine leak detector

```go
package main

import (
	"fmt"
	"runtime"
	"time"
)

func leaky() {
	ch := make(chan int) // unbuffered, never sent to, never closed
	go func() {
		v := <-ch // blocks forever
		fmt.Println("received", v)
	}()
	// function returns; goroutine is leaked
}

func main() {
	fmt.Println("goroutines before:", runtime.NumGoroutine())

	for i := 0; i < 10; i++ {
		leaky()
	}

	time.Sleep(10 * time.Millisecond) // let goroutines actually block
	fmt.Println("goroutines after:", runtime.NumGoroutine())
	// Output: goroutines after: 11 (1 main + 10 leaked)
}
```

Run this. The goroutine count grows by 10 and never comes back down. In a long-running server, this accumulation can exhaust memory.

**The fix:** Either pass a `context.Context` so goroutines can exit when work is cancelled, or ensure the channel is always closed when the goroutine is no longer needed.

```go
func notLeaky(ctx context.Context) {
	ch := make(chan int)
	go func() {
		select {
		case v := <-ch:
			fmt.Println("received", v)
		case <-ctx.Done():
			return // context cancelled: goroutine exits cleanly
		}
	}()
}
```

### Step 5 — Table-driven test with `-race`

```go
// race_demo/counter_test.go
package main

import (
	"sync"
	"testing"
)

func mutexCounter(n int) int {
	counter := 0
	var mu sync.Mutex
	var wg sync.WaitGroup
	wg.Add(n)
	for i := 0; i < n; i++ {
		go func() {
			defer wg.Done()
			mu.Lock()
			counter++
			mu.Unlock()
		}()
	}
	wg.Wait()
	return counter
}

func TestMutexCounter(t *testing.T) {
	cases := []int{1, 10, 100, 1000}
	for _, n := range cases {
		got := mutexCounter(n)
		if got != n {
			t.Errorf("mutexCounter(%d) = %d, want %d", n, got, n)
		}
	}
}
```

Run with:
```
go test -race ./...
```

If the mutex is removed and the raw increment is used instead, this test will often pass without `-race` (because the timing might happen to work out on a given run) but will reliably produce race detector output with `-race`.

---

## Pitfalls

### Pitfall 1: "It works on my machine" — relying on timing for correctness

**The mistake:** The racy counter program often produces the correct value of 1000 on a single-core machine or under low goroutine counts. Developers run it, see "1000", and conclude there is no bug.

**The fix:** Always run concurrent code under `-race`, and test with goroutine counts much higher than production load to maximize scheduling interleaving. A race that appears only under high concurrency is still a race.

### Pitfall 2: Thinking `GOMAXPROCS(1)` prevents races

**The mistake:** Setting `GOMAXPROCS(1)` makes everything run on one OS thread, so you might think concurrent writes can't actually overlap. In Go 1.14+, the scheduler can preempt goroutines asynchronously. Even with `GOMAXPROCS(1)`, a goroutine can be preempted between the read and write of `counter++` (which is a read, increment, write — three operations, not one). The race detector will still flag this.

**The fix:** Never use `GOMAXPROCS` as a synchronization strategy. Use channels and mutexes.

### Pitfall 3: Closing a channel multiple times

**The mistake:**

```go
close(ch)
close(ch) // panic: close of closed channel
```

**The fix:** Only one goroutine should ever close a channel — the goroutine responsible for signaling completion. If multiple goroutines might want to close, protect the close with a `sync.Once`:

```go
var once sync.Once
shutdown := func() { once.Do(func() { close(ch) }) }
```

### Pitfall 4: Sending on a closed channel

**The mistake:** Sending on a closed channel panics immediately. A goroutine that doesn't know the channel has been closed can easily trigger this.

```go
close(ch)
ch <- 1 // panic: send on closed channel
```

**The fix:** Structure ownership so only the sender closes the channel, never the receiver. Alternatively, use `context.Context` for cancellation and let goroutines exit gracefully rather than having the receiver signal via channel close.

### Pitfall 5: Using `sync.WaitGroup` after passing it by value

**The mistake:**

```go
var wg sync.WaitGroup
wg.Add(1)
go worker(wg) // copies wg; the goroutine's Done() call does nothing to original
wg.Wait()     // never returns
```

**The fix:** Pass `*sync.WaitGroup` (pointer), or capture `wg` in a closure over the outer variable. The `sync` package documentation explicitly warns that its types must not be copied after first use. `go vet` will catch many of these.

### Pitfall 6: The forgotten goroutine — leaking on error paths

**The mistake:**

```go
func process(data []byte) (Result, error) {
    ch := make(chan Result)
    go func() {
        ch <- computeExpensive(data) // if process returns early on error, no one reads
    }()
    if err := validate(data); err != nil {
        return Result{}, err // goroutine is now leaked, blocked on ch <- ...
    }
    return <-ch, nil
}
```

**The fix:** Buffer the channel so the goroutine can complete even if the result is not read:

```go
ch := make(chan Result, 1) // buffered: goroutine can always send
```

Or pass a context and have the goroutine select on both the result and cancellation.

### Pitfall 7: Capturing loop variable in goroutine closure (pre-Go 1.22)

**The mistake (pre-Go 1.22):**

```go
for i := 0; i < 5; i++ {
    go func() {
        fmt.Println(i) // captures the loop variable i, not a copy
    }()
}
// Often prints 5 5 5 5 5 rather than 0 1 2 3 4
```

**The fix for older Go versions:** Pass `i` as a parameter:

```go
for i := 0; i < 5; i++ {
    go func(n int) {
        fmt.Println(n)
    }(i)
}
```

Note: Go 1.22 changed the semantics of loop variables so each iteration gets its own variable. If you are on Go 1.22 or later, the original code is safe. Check your `go.mod` `go` directive to know which semantics apply.

### Pitfall 8: Atomic operations do not replace mutexes for compound operations

**The mistake:**

```go
var count int64

// In goroutine A:
if atomic.LoadInt64(&count) == 0 {
    atomic.StoreInt64(&count, 1) // another goroutine can run between Load and Store
}
```

This is a race condition (not a data race, because the individual atomic operations are safe), but the compound check-then-act is not atomic. The race detector will not catch it.

**The fix:** Use a mutex for compound operations, or use `sync/atomic.CompareAndSwapInt64` to perform the check-and-set atomically.

---

## Terms used

**G-M-P model** — Go's runtime scheduler abstraction: Goroutines (G) run on OS threads (M, for "machine") coordinated by logical processors (P). The number of Ps is `GOMAXPROCS`.

**GOMAXPROCS** — The number of logical processors (Ps) available to execute Go code simultaneously. Defaults to the number of logical CPUs. Controls parallelism.

**Cooperative scheduling** — A scheduling approach where goroutines yield control voluntarily, at function calls or blocking operations. Early Go used this exclusively.

**Preemptive scheduling** — The scheduler can interrupt a running goroutine at any time (at safe points). Go added asynchronous preemption to prevent goroutines from monopolizing Ps.

**Work stealing** — When a P's run queue is empty, it takes goroutines from another P's queue. Keeps all Ps busy without central coordination overhead.

**Happens-before** — A partial order on memory operations that defines when one goroutine's writes are guaranteed visible to another goroutine's reads. If A happens-before B, B will observe all memory writes that preceded A.

**Data race** — Two goroutines access the same memory location concurrently, at least one access is a write, and no synchronization establishes a happens-before edge between them. Produces undefined behavior.

**Race condition** — A logical bug where program correctness depends on timing or interleaving of operations, even when individual memory accesses are synchronized. The race detector does not catch race conditions.

**Race detector** — A dynamic analysis tool enabled with `go build -race` / `go run -race` / `go test -race` that instruments memory accesses and reports data races with full stack traces.

**Goroutine leak** — A goroutine that is started but can never exit, typically because it is blocked waiting on a channel that will never be sent to or closed.

**Happens-before edge (channel)** — A send on a channel happens-before the corresponding receive completes. Establishing this edge is what makes channel communication a valid synchronization mechanism.

**Happens-before edge (mutex)** — An `Unlock` call happens-before any subsequent `Lock` call on the same mutex.

**Shadow memory** — The data structure the race detector maintains alongside normal memory to track which goroutine last accessed each location and which synchronization events have occurred.

**`sync.Once`** — A primitive that runs a function exactly once, even if called from multiple goroutines concurrently. The function's completion happens-before any `Do` call returns.

**Asynchronous preemption** — The mechanism by which Go's runtime sends a signal to interrupt a running goroutine at a safe point, preventing CPU monopolization by compute-bound goroutines.

**Buffered channel** — A channel with a capacity greater than zero. A send does not block until the buffer is full. Used to decouple senders from receivers and as a counting semaphore.

**CSP (Communicating Sequential Processes)** — The theoretical model underlying Go's concurrency design: independent processes communicate by passing messages rather than sharing memory.

---

## Going deeper

**The formal memory model.** Read the Go memory model spec at go.dev/ref/mem. It is short (less than 2000 words) and precise. Pay particular attention to the buffered-channel rule and the `sync/atomic` section, which are frequently misunderstood.

**The race detector implementation.** The detector is based on ThreadSanitizer (TSan), a mature tool from the LLVM ecosystem. Reading the TSan paper gives you a precise understanding of the vector-clock algorithm it uses to track happens-before.

**`sync/atomic` and the memory model.** The `sync/atomic` package provides sequentially consistent operations in Go 1.19+. Understanding when atomics are sufficient (single shared integer) versus when a mutex is needed (multiple related variables that must be updated together) is a key skill at this level.

**Goroutine profiling in production.** The `net/http/pprof` endpoint at `/debug/pprof/goroutine?debug=2` dumps all goroutine stacks. Pair this with `goleak` in tests (github.com/uber-go/goleak) to catch leaks before they reach production.

**`context` for lifecycle management.** Rung 7 introduced `context.Context` as the cancellation mechanism. Combine what you know about `select`, `context`, and the memory model: `context.WithCancel` creates a done channel whose close establishes a happens-before edge with every goroutine that receives from it.

**Bridge to Rung 9 — Generics, stdlib, and modules.** You now understand Go's runtime and can reason about correctness. The next rung asks a different question: how do you write reusable abstractions? Generics let you write type-safe data structures and algorithms once and use them with any type — without sacrificing the compile-time safety Go is known for. You will also learn the module system deeply enough to ship versioned, reproducible libraries.
