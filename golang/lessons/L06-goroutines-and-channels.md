# Goroutines and Channels
> **Share memory by communicating**: Go's concurrency model hands coordination between concurrent actors through typed conduits, not shared locks.

**Tier:** Intermediate  ·  **Lesson handle:** Build a bounded worker pool: a fixed number of goroutines pull jobs off a channel and push results to another, with clean shutdown via channel close and no leaked goroutines.

---

## Intuition

Picture a busy restaurant kitchen. Orders come in at the front of the house and pile up on a ticket rail — a physical queue. A fixed number of cooks work the line. Each cook grabs the next ticket, prepares the dish, and places it on the pass. Nobody shouts across the room; nobody grabs someone else's half-finished plate. The ticket rail and the pass are the *only* interfaces between the front of the house, the cooks, and the expeditor.

That kitchen is Go's answer to concurrency:

- **The ticket rail** is an input channel of jobs.
- **The cooks** are goroutines — cheap, independently-scheduled units of execution.
- **The pass** is an output channel of results.
- **Closing the rail** is the head chef calling "86 it" — when no more tickets will come, the cooks finish what they have and clock out cleanly, with no one standing around waiting forever.

The alternative would be a kitchen where everyone reads from a shared whiteboard and erases items as they take them. That requires locks, careful timing, and a lot of shouting. Go does not forbid shared-memory concurrency, but its culture and runtime are both optimized for the ticket-rail model.

The Go proverb captures this exactly: *"Do not communicate by sharing memory; instead, share memory by communicating."*

---

## What's actually happening

### Goroutines

A goroutine is a function that the Go runtime schedules independently of the OS thread that called it. You start one with the `go` keyword:

```go
go someFunction(arg1, arg2)
```

The function call itself returns immediately — the caller does not wait. The goroutine runs concurrently with whatever called it.

Goroutines are not OS threads. The runtime multiplexes many goroutines onto a smaller pool of OS threads (the M:N scheduler). At startup a goroutine's stack is very small — a few kilobytes — and grows automatically. This is why you can launch hundreds of thousands of goroutines in a single program without exhausting virtual address space.

A goroutine has no identity accessible from the outside. There is no goroutine ID you can join on, no handle you can cancel directly. Communication and signaling happen entirely through channels and the `context` package (covered in L07).

When `main` returns, all goroutines are killed. There is no implicit joining.

### Channels

A channel is a typed, first-class conduit for sending values between goroutines. The type `chan T` carries values of type `T`.

```go
ch := make(chan int)         // unbuffered
ch := make(chan int, 10)     // buffered, capacity 10
```

**Send** blocks until a receiver is ready (unbuffered) or the buffer has space (buffered):

```go
ch <- 42
```

**Receive** blocks until a value is available:

```go
v := <-ch
```

**Close** signals that no more values will be sent. Sending to a closed channel panics. Receiving from a closed, empty channel returns the zero value for `T` immediately, plus a boolean `false` if you use the two-value form:

```go
v, ok := <-ch
if !ok {
    // channel is closed and drained
}
```

### Buffered vs. unbuffered: synchronization semantics

An **unbuffered** channel is a rendezvous point. The send blocks until a receiver shows up; the receive blocks until a sender shows up. Both goroutines are paused at the channel simultaneously, then released together. This is a hard synchronization guarantee: after the send completes, you know the receiver has the value.

A **buffered** channel decouples sender and receiver up to the buffer capacity. The sender can proceed ahead of the receiver by as many items as the buffer holds. Once full, the sender blocks again.

Choosing between them shapes the design:

- Unbuffered: "handoff protocol" — sender waits for receiver.
- Buffered: "work queue" — sender can outpace receiver temporarily.

In a worker pool, the job channel is typically buffered so the dispatcher can enqueue a batch without waiting for a free worker on each item.

### Closing a channel and ranging over it

Closing is the idiomatic way to broadcast "done" to N receivers:

```go
close(jobs)
```

A `for range` loop over a channel reads until the channel is closed and drained, then exits the loop:

```go
for job := range jobs {
    process(job)
}
```

This is the clean shutdown pattern for workers: close the jobs channel, let the range loops in each worker drain it naturally, and the workers exit on their own.

**Only the sender should close a channel.** Closing from a receiver, or closing twice, panics. In a fan-out worker pool, one goroutine (or the main goroutine) owns the jobs channel and is the only closer.

### Directional channel types

You can restrict a channel to send-only or receive-only at the type level:

```go
func producer(out chan<- int) { ... }  // can only send
func consumer(in <-chan int)  { ... }  // can only receive
```

The bidirectional `chan int` is assignable to either directional type. Use directional types in function signatures to document intent and catch misuse at compile time.

### The loop-variable capture pitfall

This is one of the most common goroutine bugs. Consider:

```go
// WRONG
for _, v := range items {
    go func() {
        fmt.Println(v)  // captures the loop variable by reference
    }()
}
```

By the time the goroutine runs, the loop may have advanced `v` to a later value — all goroutines might print the last value. The fix is to pass the value as an argument:

```go
// CORRECT
for _, v := range items {
    v := v  // shadow with a new variable scoped to this iteration
    go func() {
        fmt.Println(v)
    }()
}
// or more explicitly:
for _, v := range items {
    go func(val int) {
        fmt.Println(val)
    }(v)
}
```

As of Go 1.22, the loop variable semantics changed: each iteration of a `for range` loop creates a new variable, so the capture bug is eliminated for modern code compiled with `go 1.22` or later in the module's `go.mod`. Older code or older toolchains still have the problem. Know both the bug and the fix regardless — you will encounter pre-1.22 codebases.

### WaitGroups

`sync.WaitGroup` is the standard tool for waiting until a known set of goroutines finishes:

```go
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
    doWork()
}()
wg.Wait() // blocks until Done() has been called once for every Add(1)
```

In a worker pool, you `Add(numWorkers)` before launching the workers, each worker calls `Done()` when it exits, and the coordinator calls `Wait()` before closing the results channel.

---

## The workflow (copy this)

1. **Define the job and result types.** Keep them simple — often a plain struct or a primitive. Decide whether a result carries an error alongside the value.

2. **Create the channels.**
   - `jobs := make(chan Job, bufferSize)` — buffered by the number of jobs you expect, or a fixed queue depth if the full set is unknown.
   - `results := make(chan Result, bufferSize)` — buffered so workers don't block waiting to hand off results.

3. **Launch N workers.** Each worker is a goroutine that ranges over `jobs`, processes each job, and sends the result to `results`. It calls `wg.Done()` when the range exits.

4. **Dispatch jobs.** In a separate goroutine (or main), send all jobs to `jobs`, then `close(jobs)`. Closing unblocks all workers' range loops once the queue drains.

5. **Close results after all workers finish.** Start a goroutine that calls `wg.Wait()` and then `close(results)`. This is the "closer" goroutine.

6. **Collect results.** Range over `results` in the main goroutine (or wherever you need them). The range exits cleanly when results is closed.

7. **Verify no leaks.** After the program returns, every goroutine you started should have exited. The canonical test: use `goleak` or check `runtime.NumGoroutine()` at the end of a test.

---

## Produce the artifact

Here is a complete, runnable bounded worker pool. Read it carefully, then rebuild it from scratch without looking.

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

// Job represents a unit of work. In a real program this might carry
// a URL to fetch, a file path to process, or a database ID to look up.
type Job struct {
	ID    int
	Input int
}

// Result pairs each job with its computed output and any error.
type Result struct {
	JobID  int
	Output int
	Err    error
}

// worker reads jobs from the jobs channel until it is closed,
// processes each one, and sends the result to results.
// It signals completion by calling wg.Done().
func worker(id int, jobs <-chan Job, results chan<- Result, wg *sync.WaitGroup) {
	defer wg.Done()
	for job := range jobs {
		// Simulate variable-cost work.
		time.Sleep(time.Duration(job.Input) * time.Millisecond)
		result := Result{
			JobID:  job.ID,
			Output: job.Input * job.Input, // e.g. "square the input"
		}
		fmt.Printf("worker %d finished job %d\n", id, job.ID)
		results <- result
	}
	fmt.Printf("worker %d shutting down\n", id)
}

func main() {
	const numWorkers = 3
	const numJobs = 10

	jobs := make(chan Job, numJobs)
	results := make(chan Result, numJobs)

	// Launch the fixed worker pool.
	var wg sync.WaitGroup
	wg.Add(numWorkers)
	for i := range numWorkers { // Go 1.22+ range-over-integer syntax
		go worker(i+1, jobs, results, &wg)
	}

	// Dispatch all jobs, then close the channel so workers know
	// there is nothing more to do.
	for i := 1; i <= numJobs; i++ {
		jobs <- Job{ID: i, Input: i * 5}
	}
	close(jobs) // signals workers: no more jobs will arrive

	// Close results once all workers are done. This must happen in
	// a separate goroutine; if we called wg.Wait() here, we would
	// block before draining results, causing workers to block on
	// `results <-` and deadlock if the buffer fills.
	go func() {
		wg.Wait()
		close(results) // safe: we are the only sender (via workers) and all senders are done
	}()

	// Collect all results. The range exits when results is closed and drained.
	for r := range results {
		fmt.Printf("job %d => %d\n", r.JobID, r.Output)
	}

	fmt.Println("all done")
}
```

### Step-by-step trace

1. `jobs` is buffered with capacity 10, so the dispatcher can enqueue all 10 jobs without waiting for a worker.
2. Three workers are launched. Each sits in a `for range jobs` loop.
3. The dispatcher fills the jobs channel and calls `close(jobs)`. Workers start draining it immediately.
4. Each worker, upon finishing its last job, hits the end of the range (because the channel is closed and empty) and falls through to `wg.Done()`, then prints its shutdown message.
5. The closer goroutine (`wg.Wait(); close(results)`) unblocks once all three `wg.Done()` calls have been received, then closes results.
6. The main goroutine's `for range results` drains the results channel and exits.
7. `main` returns. The program exits cleanly with no goroutines in flight.

```mermaid
sequenceDiagram
    participant Dispatcher
    participant Workers
    participant Closer
    participant Main
    Dispatcher->>Workers: send Job on jobs channel
    Dispatcher->>Dispatcher: close(jobs)
    Workers->>Workers: range jobs exits, call wg.Done()
    Main->>Closer: launch go func with wg.Wait()
    Workers->>Main: send Result on results channel
    Closer->>Closer: wg.Wait() returns
    Closer->>Main: close(results)
    Main->>Main: range results exits cleanly
```

*The closer goroutine is what lets main keep draining results while workers finish, instead of deadlocking on wg.Wait() before results is ever read.*

### Why the closer goroutine is necessary

This is the subtlest correctness point in the pattern. If the results channel's buffer fills before all workers finish, a worker trying to send on `results` will block. Meanwhile, if main is blocking on `wg.Wait()` rather than draining results, you have a deadlock. The closer goroutine breaks this potential cycle: main drains results continuously while workers run, and the closer handles the final signal.

A common shortcut is to make the results buffer exactly equal to the number of jobs (as done above). This avoids the deadlock by ensuring no worker ever blocks on `results <-`. But that only works when you know the total job count upfront. When you don't, the closer-goroutine pattern is essential.

---

## Pitfalls

### 1. Goroutine leak: forgetting to close the jobs channel

**Symptom:** Workers hang forever waiting for jobs that never come. The program never exits, or a test times out.

**What happens:** Workers are blocked on `<-jobs` (inside the range). Nothing closes the channel, so the range never terminates.

**Fix:** Always pair a channel with exactly one `close` call from its sender side. In the worker pool pattern, the dispatcher owns the jobs channel and closes it after the last job is sent. Make this the rule: whoever creates the channel is responsible for closing it.

---

### 2. Sending on a closed channel (panic)

**Symptom:** `panic: send on closed channel`

**What happens:** A second goroutine tries to send on a channel that has already been closed — often because two goroutines both think they are the "last sender."

**Fix:** Establish clear ownership. Only one goroutine should ever close a channel. If multiple goroutines produce jobs, wrap the jobs channel in a fan-in helper that has one designated closer, or use a `sync.Once` to ensure close is only called once.

---

### 3. Closing results before all workers are done

**Symptom:** Workers panic with `send on closed channel` on the results channel.

**What happens:** The main goroutine closes results too early — before all workers have finished sending. This is the bug the closer-goroutine pattern prevents.

**Fix:** Always gate `close(results)` on `wg.Wait()`. The closer goroutine is the idiomatic wrapper for this.

---

### 4. Loop-variable capture (pre-Go 1.22)

**Symptom:** All goroutines process the same (last) job, or jobs are processed multiple times.

**What happens:** The loop variable `i` is shared across iterations; by the time goroutines run, `i` has been incremented.

**Fix:** Shadow the variable inside the loop body (`i := i`) or pass it as a function argument. In Go 1.22+ modules this is fixed by the language, but understand the root cause anyway.

---

### 5. Deadlock: all goroutines asleep

**Symptom:** `fatal error: all goroutines are asleep - deadlock!`

**What happens:** The Go runtime detects that every goroutine is blocked — typically because a channel is never sent on, never closed, or the buffer sizes are mismatched in a way that creates a cycle of blocked sends and receives.

**Fix:** Trace back which channels are involved. Check that every sender eventually closes or sends, and that every receiver will eventually be unblocked. Draw the flow on paper if needed: box per goroutine, arrow per channel operation.

---

### 6. Unbuffered results channel + synchronous collection

**Symptom:** Workers block on `results <-`, throughput collapses, or deadlock occurs.

**What happens:** If `results` is unbuffered and the collector (main) is not actively receiving while workers are processing, workers stall waiting for a receiver. In the worst case, all workers are stuck waiting on results while main is waiting on `wg.Wait()`.

**Fix:** Either buffer results adequately, or ensure the collector runs concurrently (not after `wg.Wait()`). The pattern above does both: results is buffered, and the range-over-results runs before `wg.Wait()` completes.

---

### 7. Race condition on shared state inside workers

**Symptom:** Intermittent wrong answers; `go test -race` reports a data race.

**What happens:** Workers share some mutable variable (a map, a counter, a pointer) without synchronization. Two goroutines read and write it concurrently.

**Fix:** Either communicate results through the channel instead of modifying shared state (the idiomatic Go solution), or protect the shared state with a `sync.Mutex` or `sync/atomic` (covered in L07). Always run `go test -race ./...` during development.

---

### 8. Confusing channel direction in function signatures

**Symptom:** Compiler error: `cannot use ch (type chan int) as type chan<- int`.

**What happens:** You passed a bidirectional channel to a function expecting a directional type, or vice versa — usually a sign that you got the direction backwards.

**Fix:** Bidirectional `chan T` converts implicitly to `chan<- T` or `<-chan T`. The reverse is not allowed. If you see this error, check that the function signature matches the intended data flow (producer gets `chan<- T`, consumer gets `<-chan T`).

---

## Terms used

**goroutine**
A concurrently-executing function managed by the Go runtime. Started with the `go` keyword. Extremely cheap — kilobytes of stack, multiplexed onto OS threads by the M:N scheduler. No direct identity or handle.

**channel**
A typed conduit for communicating values between goroutines. Created with `make(chan T)` or `make(chan T, n)`. Channels are first-class values and can be passed as arguments or stored in structs.

**unbuffered channel**
A channel with capacity zero. Every send blocks until a receiver is ready; every receive blocks until a sender sends. Provides a rendezvous/synchronization point.

**buffered channel**
A channel with a fixed-capacity internal queue. Sends do not block until the buffer is full; receives do not block until the buffer is empty. Decouples sender and receiver timing.

**close**
A built-in operation that marks a channel as having no more values to send. Receivers drain remaining values, then receive the zero value forever (plus `false` on the two-value form). Only the sender should close. Closing twice or sending after close panics.

**receive-ok idiom**
`v, ok := <-ch` — when `ok` is `false`, the channel is closed and drained. Used when you need to distinguish a real zero value from a closed channel.

**range over channel**
`for v := range ch { ... }` — iterates, blocking on each receive, until the channel is closed and drained. The idiomatic worker loop.

**directional channel type**
`chan<- T` (send-only) and `<-chan T` (receive-only). Used in function signatures to restrict access and document intent. Bidirectional channels convert implicitly to directional; the reverse does not compile.

**sync.WaitGroup**
A counter that tracks in-flight goroutines. `Add(n)` increments, `Done()` decrements, `Wait()` blocks until the counter reaches zero.

**loop-variable capture**
A bug where a goroutine closure closes over a loop variable by reference rather than capturing its value at launch time. Fixed by shadowing the variable or passing it as an argument; fixed by the language itself in Go 1.22+.

**goroutine leak**
A goroutine that never exits because it is permanently blocked on a channel operation. Leaks consume memory and, in long-running services, accumulate until the process runs out of resources.

**fan-out**
Distributing work from one source to multiple workers. The worker pool is a bounded fan-out.

**fan-in**
Merging multiple input channels into one. Common in pipelines; covered in L07 via `select`.

**worker pool**
A pattern where a fixed number of goroutines pull from a shared job queue, limiting parallelism and resource use.

**M:N scheduler**
Go's runtime scheduler: M goroutines mapped onto N OS threads. Goroutines are cooperatively and preemptively scheduled; you do not manage OS threads directly.

---

## Going deeper

### Immediately relevant

- **`go test -race`**: The race detector is built into the toolchain. Run it on every PR. It instruments memory accesses and reports concurrent unsynchronized reads and writes. Make it a habit before you call any concurrent code "done."

- **`runtime.NumGoroutine()`**: Quick sanity check in tests — call it before and after to confirm goroutines are not leaking.

- **`github.com/uber-go/goleak`**: A test helper that asserts no unexpected goroutines are running when a test ends. Drop it into `TestMain` and it will catch leaks automatically.

- **Pipelines**: The worker pool is one stage. Multiple stages connected by channels form a pipeline. The Go blog's "Pipelines and Cancellation" article is the canonical reference.

### Variations worth building

1. **Error propagation**: Change `Result` to carry `Err error`. Workers return errors rather than panicking. The collector decides what to do.

2. **Dynamic fan-in**: Multiple producers feeding one results channel. Each producer must not close results (since others are still sending). Use a separate closer goroutine that waits on a WaitGroup for all producers.

3. **Backpressure**: Make `jobs` unbuffered. Now the dispatcher blocks on each `jobs <-` until a worker is free. This caps queue depth at zero and gives you natural backpressure.

4. **Semaphore pattern**: Instead of a pool of goroutines, launch one goroutine per job but use a buffered channel as a counting semaphore to limit concurrency:

```go
sem := make(chan struct{}, maxConcurrent)
for _, job := range jobs {
    sem <- struct{}{} // acquire
    go func(j Job) {
        defer func() { <-sem }() // release
        process(j)
    }(job)
}
// drain semaphore to wait for all
for i := 0; i < maxConcurrent; i++ {
    sem <- struct{}{}
}
```

### Bridge to L07

The worker pool you just built has no timeout, no cancellation, and no way to abort in-flight work when the caller gives up. Real services need all three. L07 introduces `select` — Go's multi-channel switch — and the `context` package, which threads a cancellation signal through an entire call tree. You will also see where `sync.Mutex` and `sync/atomic` are the right tool despite the channel-first philosophy: shared counters, caches, and state machines that would be awkward to express as message flows.

The mental leap from L06 to L07 is from *"goroutines that run to completion"* to *"goroutines that can be told to stop."*
