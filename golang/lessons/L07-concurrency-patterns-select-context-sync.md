# Concurrency Patterns: select, context, and sync
> **Coordination is the hard part**: goroutines are cheap to start — keeping them honest about stopping is the real skill.

**Tier:** Advanced  ·  **Lesson handle:** Compose a cancellable pipeline (stage → stage via channels) that shuts every stage down promptly when a context is cancelled or a deadline fires, with no goroutine leaks under either path.

---

## Intuition

In Lesson 6 you learned that goroutines communicate through channels. That was the happy path. Now you need to handle the unhappy one: what happens when the user cancels a request, a deadline fires, or a downstream service times out?

Think of a real airport. Planes (goroutines) taxi to gates (channels). The control tower (your main program) can at any moment issue a ground stop: every plane currently taxiing must hold, every inbound flight must divert, and — critically — no plane should be left circling forever because nobody told it the airport is closed.

`select` is the radio. It lets a goroutine listen on multiple channels simultaneously and react to whichever one speaks first — including a "ground stop" signal. `context.Context` is the broadcast system that carries the ground-stop signal to every corner of the program without you having to wire each goroutine to every other one. The `sync` package covers the situations where you need a shared whiteboard (a mutex) rather than a channel, or a latch that lets N goroutines rendezvous before proceeding.

The three tools are complementary, not competing. Master their interaction and you can write concurrent programs that are correct, leak-free, and easy to reason about.

---

## What's actually happening

### select: multiplexing goroutine communication

`select` is syntactically like a `switch`, but each case is a channel operation — either a send or a receive. The runtime evaluates all cases simultaneously. If exactly one is ready, it fires. If multiple are ready, one is chosen at random (genuinely — not round-robin). If none is ready and there is no `default`, the goroutine blocks until one becomes ready.

```go
select {
case msg := <-ch1:
    // ch1 had a value
case ch2 <- result:
    // ch2 accepted our value
case <-time.After(5 * time.Second):
    // neither happened within 5 seconds
}
```

The randomness on multiple-ready cases is intentional and important: it prevents a single fast producer from starving slower ones.

**The `default` case** fires immediately if no other case is ready. This makes `select` non-blocking:

```go
select {
case v := <-ch:
    process(v)
default:
    // ch was empty — do something else
}
```

Use `default` for polling and for draining channels without blocking. Avoid it inside tight loops — that pattern burns CPU.

**`time.After`** returns a channel that receives exactly once after the given duration. It is the idiomatic timeout primitive in a `select`, though be aware that the underlying timer is not garbage-collected until it fires; for high-frequency short-lived timeouts, prefer `time.NewTimer` and call `Stop()` on it.

### context.Context: cancellation, deadlines, and values

`context.Context` is an interface:

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done() <-chan struct{}
    Err() error
    Value(key any) any
}
```

`Done()` returns a channel that is closed when the context is cancelled or its deadline expires. A goroutine checks `ctx.Done()` in a `select` to know when it should stop working. `Err()` tells you why: `context.Canceled` or `context.DeadlineExceeded`.

The package provides four constructors:

| Constructor | What it adds |
|---|---|
| `context.Background()` | The root — never cancelled, no deadline |
| `context.TODO()` | Placeholder — same as Background, signals "fix this later" |
| `context.WithCancel(parent)` | Returns a child + `CancelFunc`; calling the func closes `Done()` |
| `context.WithTimeout(parent, d)` | Same, but also fires when duration elapses |
| `context.WithDeadline(parent, t)` | Same, but fires at an absolute time |
| `context.WithValue(parent, key, val)` | Attaches a value; not for optional parameters — for request-scoped data only |

```mermaid
stateDiagram-v2
    [*] --> Active: WithCancel / WithTimeout / WithDeadline
    Active --> Cancelled: cancel() called
    Active --> DeadlineExceeded: deadline or timeout elapses
    Cancelled --> [*]
    DeadlineExceeded --> [*]
```

*A context is in exactly one of these states; `Done()` closes on either transition, and `Err()` tells you which one fired.*

**Contexts form a tree.** When a parent is cancelled, all its children are cancelled automatically. You never need to walk the tree yourself.

**The golden rule:** always call the `CancelFunc` returned by `WithCancel`/`WithTimeout`/`WithDeadline`. Failing to do so leaks the context and all goroutines waiting on it until the parent is cancelled. The conventional idiom:

```go
ctx, cancel := context.WithTimeout(parent, 10*time.Second)
defer cancel() // always, even if you think it'll fire on its own
```

**Passing context:** the first argument of any function that does I/O or blocks should be `ctx context.Context`. This is a hard convention, not a style preference. It enables cancellation to propagate through the entire call tree naturally.

### sync: shared-state coordination

Sometimes channels are the wrong tool. The `sync` package covers three canonical shared-state scenarios.

**`sync.Mutex` / `sync.RWMutex`**

A Mutex serializes access to a region. `Lock()` acquires it; `Unlock()` releases it. Idiom: always `defer mu.Unlock()` immediately after `mu.Lock()` so you cannot forget it and cannot accidentally return before unlocking.

`RWMutex` allows multiple concurrent readers or one writer. Use it when reads heavily outnumber writes:

```go
var mu sync.RWMutex
var cache map[string]string

func read(key string) string {
    mu.RLock()
    defer mu.RUnlock()
    return cache[key]
}

func write(key, val string) {
    mu.Lock()
    defer mu.Unlock()
    cache[key] = val
}
```

**`sync.WaitGroup`**

A WaitGroup is a counter that blocks until it reaches zero. Use it when you fan out N goroutines and need to know when all N are done.

```go
var wg sync.WaitGroup
for _, item := range items {
    wg.Add(1)
    go func(item Item) {
        defer wg.Done()
        process(item)
    }(item)
}
wg.Wait() // blocks here until all goroutines call Done()
```

**`sync.Once`**

Executes a function exactly once, regardless of how many goroutines call it concurrently. The canonical use is lazy initialization:

```go
var (
    instance *DB
    once     sync.Once
)

func GetDB() *DB {
    once.Do(func() {
        instance = connectToDB()
    })
    return instance
}
```

### When channels beat mutexes, and vice versa

This is one of the most practically useful judgment calls in Go.

**Prefer channels when:**
- You are transferring ownership of data from one goroutine to another
- You want to signal events (pipeline stages, done signals, work queues)
- You need to coordinate multiple goroutines with timeouts or cancellation (`select` does this naturally)

**Prefer mutexes when:**
- Multiple goroutines need to read and occasionally update a shared data structure (a cache, a registry, a counter)
- The critical section is short and the mutex never leaves its goroutine's stack
- Using a channel would require complex bookkeeping just to protect a single value

The Go proverb "share memory by communicating" is not a commandment against mutexes. It is a nudge toward designing with ownership in mind. When genuine shared state is the right model, use a mutex and make it obvious.

### Pipeline pattern and the done channel

A pipeline is a chain of goroutines connected by channels: stage A produces values into a channel, stage B reads from that channel, transforms, and writes into another, and so on. Each stage runs independently.

The problem pipelines introduce is shutdown. If stage B returns early (cancelled), stage A may block forever trying to send. The solution is a "done" channel — historically a `chan struct{}` that is closed to broadcast "stop everything". Since Go 1.7, `context.Context` is the idiomatic done channel. Every stage receives a `ctx` and checks `ctx.Done()` in its `select`.

---

## The workflow (copy this)

Here is the step-by-step process for building a cancellable pipeline:

**1. Establish a root context with a deadline or timeout at the entry point.**

```go
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
```

**2. Write each pipeline stage as a function that:**
- Takes `ctx context.Context` as its first argument
- Takes an input `<-chan T` and returns an output `<-chan U`
- Starts exactly one goroutine internally
- That goroutine has a `select` with two cases: the real work case, and `case <-ctx.Done()`
- The goroutine closes its output channel before returning — this signals downstream stages that no more values are coming

```go
func stage(ctx context.Context, in <-chan Input) <-chan Output {
    out := make(chan Output)
    go func() {
        defer close(out) // always close before returning
        for v := range in {
            result := transform(v)
            select {
            case out <- result:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}
```

**3. Wire the stages together in the caller, passing the same `ctx`.**

```go
stage1out := generate(ctx, source)
stage2out := transform(ctx, stage1out)
stage3out := filter(ctx, stage2out)
```

**4. At the sink (final consumer), drain the last channel, also checking `ctx.Done()`.**

```go
for {
    select {
    case v, ok := <-stage3out:
        if !ok {
            return // channel closed, pipeline finished normally
        }
        consume(v)
    case <-ctx.Done():
        return // cancelled or timed out
    }
}
```

**5. Verify no goroutine leaks.** Use a `sync.WaitGroup` inside each stage if you need to confirm goroutines have exited, or run your tests with `-race` and check with `runtime.NumGoroutine()` at the start and end.

---

## Produce the artifact

Below is a complete, runnable cancellable pipeline. It generates integers, squares them, and prints results — and shuts cleanly when the context times out after 200 milliseconds. Read it, run it, then extend it.

```go
package main

import (
	"context"
	"fmt"
	"time"
)

// generate produces integers 0, 1, 2, ... until ctx is done or it runs out.
func generate(ctx context.Context, nums ...int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for _, n := range nums {
			select {
			case out <- n:
			case <-ctx.Done():
				fmt.Println("generate: shutting down:", ctx.Err())
				return
			}
		}
	}()
	return out
}

// square reads ints, squares them, and forwards them downstream.
func square(ctx context.Context, in <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for v := range in {
			squared := v * v
			select {
			case out <- squared:
			case <-ctx.Done():
				fmt.Println("square: shutting down:", ctx.Err())
				return
			}
		}
	}()
	return out
}

// slowConsumer simulates a slow downstream sink.
func slowConsumer(ctx context.Context, in <-chan int) {
	for {
		select {
		case v, ok := <-in:
			if !ok {
				fmt.Println("consumer: input channel closed, done")
				return
			}
			fmt.Println("consumer: got", v)
			time.Sleep(50 * time.Millisecond) // simulate slow work
		case <-ctx.Done():
			fmt.Println("consumer: context done:", ctx.Err())
			return
		}
	}
}

func main() {
	// The pipeline will be cancelled after 200ms.
	ctx, cancel := context.WithTimeout(context.Background(), 200*time.Millisecond)
	defer cancel()

	// Wire up the pipeline.
	naturals := generate(ctx, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
	squares := square(ctx, naturals)

	// Consume — will stop when ctx fires or channel closes.
	slowConsumer(ctx, squares)

	fmt.Println("main: pipeline complete, err:", ctx.Err())
}
```

**What to observe when you run it:**
- With `200ms` timeout and `50ms` per item, you will see roughly 3-4 items before the context fires.
- Every stage prints a shutdown message — proving no goroutine is silently stuck.
- Change the timeout to `10s` and all 10 items process; `ctx.Err()` is nil at the end.
- Remove `defer cancel()` and run with `-race`: the race detector will not fire (there is no shared state), but `go vet` will warn about a leaked context if you use the `staticcheck` linter.

**Extension exercises:**

1. Add a third stage `filter` that drops values divisible by 3, also checking `ctx.Done()`.
2. Fan out: split `naturals` into two `square` goroutines and merge their outputs with a `fanIn` function using `select`.
3. Replace the `WithTimeout` with a `WithCancel` and call `cancel()` manually after receiving the 5th value.

---

## Pitfalls

### 1. Forgetting to call `cancel()`

```go
// WRONG — leaks until parent is cancelled
ctx, _ := context.WithTimeout(parent, time.Second)

// RIGHT
ctx, cancel := context.WithTimeout(parent, time.Second)
defer cancel()
```

Every `WithCancel`, `WithTimeout`, and `WithDeadline` allocates resources that are not freed until either the cancel function is called or the parent context is cancelled. Always defer it.

### 2. Not closing the output channel of a pipeline stage

If a stage does not close its output channel when it returns, the next stage will block on `range in` forever, even after the producing goroutine has exited. The fix is always `defer close(out)` as the first statement inside the goroutine.

```go
// WRONG
go func() {
    for v := range in {
        out <- transform(v) // if in closes, goroutine exits but out is never closed
    }
}()

// RIGHT
go func() {
    defer close(out) // downstream will see the channel close and exit range
    for v := range in {
        out <- transform(v)
    }
}()
```

### 3. Sending on a closed channel

If multiple goroutines write to the same output channel and one of them closes it, the others will panic with "send on closed channel". The solution: only the single goroutine that owns the channel closes it. Use a `sync.WaitGroup` + a separate closer goroutine pattern for fan-out merges:

```go
func fanIn(ctx context.Context, channels ...<-chan int) <-chan int {
    var wg sync.WaitGroup
    merged := make(chan int)

    output := func(c <-chan int) {
        defer wg.Done()
        for v := range c {
            select {
            case merged <- v:
            case <-ctx.Done():
                return
            }
        }
    }

    wg.Add(len(channels))
    for _, c := range channels {
        go output(c)
    }

    // Close merged once all inputs are drained.
    go func() {
        wg.Wait()
        close(merged)
    }()
    return merged
}
```

### 4. Using `context.WithValue` for optional parameters

`context.WithValue` exists for request-scoped metadata: request IDs, auth tokens, trace IDs — things that are not part of a function's logical contract. Using it to pass optional parameters couples callers and callees invisibly and defeats type safety.

```go
// WRONG — using context as a bag for business logic parameters
ctx = context.WithValue(ctx, "retries", 3)

// RIGHT — pass explicitly
func fetch(ctx context.Context, url string, retries int) error { ... }
```

The test: if removing the value from the context would change the function's behavior in a way the caller intended, it should be an explicit parameter.

### 5. Checking `ctx.Err()` instead of `ctx.Done()`

`ctx.Err()` does not block — it is a snapshot poll. If you write:

```go
// WRONG — busy-polls and burns CPU
for ctx.Err() == nil {
    doWork()
}
```

you get a tight loop that races to check the error. Use `select` with `ctx.Done()` inside the loop body, or structure the code so the blocking operation itself respects the context.

### 6. Holding a mutex across a channel send

A mutex held across a channel operation can deadlock if the receiving goroutine also tries to acquire the same mutex.

```go
// DANGEROUS — mu held while sending; receiver might lock mu too
mu.Lock()
ch <- value // if receiver calls mu.Lock(), deadlock
mu.Unlock()
```

Keep critical sections short. Compute the value under the lock, release, then send.

```go
mu.Lock()
v := computeValue()
mu.Unlock()
ch <- v // safe
```

### 7. `sync.WaitGroup` Add after the goroutine starts

`wg.Add(1)` must happen before the goroutine launches — the main goroutine (or the goroutine spawning the child) must call `Add` before potentially calling `Wait`.

```go
// WRONG — race: Wait might fire before Add is called if goroutine is slow to start
go func() {
    wg.Add(1) // too late
    defer wg.Done()
    work()
}()
wg.Wait()

// RIGHT
wg.Add(1)
go func() {
    defer wg.Done()
    work()
}()
wg.Wait()
```

---

## Terms used

**`select`** — A Go statement that blocks until one of its channel cases is ready, then executes that case. If multiple cases are ready simultaneously, one is chosen at random.

**`default` case** — An optional arm of `select` that fires immediately if no other case is ready, making the select non-blocking.

**`context.Context`** — An interface carrying a cancellation signal, an optional deadline, and optional key-value pairs. Passed as the first argument to any blocking or I/O function.

**`context.WithCancel`** — Returns a child context and a `CancelFunc`. Calling the func closes the child's `Done()` channel and cancels all grandchildren.

**`context.WithTimeout` / `context.WithDeadline`** — Returns a child context that auto-cancels after a duration or at an absolute time, plus a `CancelFunc` that should still be deferred.

**`context.Background()`** — The root of every context tree. Never cancelled, has no deadline.

**`ctx.Done()`** — A channel that is closed when the context is cancelled or expired. Used as a case in `select` to respond to cancellation.

**`ctx.Err()`** — Returns `context.Canceled` or `context.DeadlineExceeded` after `Done()` is closed; nil otherwise.

**Pipeline** — A pattern where goroutines are arranged as stages connected by channels; each stage reads from an upstream channel, transforms, and writes to a downstream channel.

**Fan-out** — Distributing work from one channel to multiple goroutines for parallel processing.

**Fan-in** — Merging outputs from multiple goroutines into a single channel.

**`sync.Mutex`** — A mutual-exclusion lock. Only one goroutine may hold it at a time. Use `defer mu.Unlock()` immediately after `mu.Lock()`.

**`sync.RWMutex`** — A reader-writer mutex allowing concurrent reads. `RLock/RUnlock` for reads; `Lock/Unlock` for writes.

**`sync.WaitGroup`** — A counter used to wait for a collection of goroutines to finish. `Add(n)` before launching, `Done()` inside each goroutine, `Wait()` to block.

**`sync.Once`** — Guarantees a function runs exactly once across any number of concurrent callers. Used for lazy initialization.

**Done channel** — Historically, a `chan struct{}` that is closed to broadcast a stop signal. Superseded in most code by `context.Context`.

**Goroutine leak** — A goroutine that is blocked indefinitely and will never exit, consuming memory and potentially holding locks or open handles. The most common cause is a send or receive on an unmonitored channel after the logical owner has moved on.

---

## Going deeper

This rung has given you the full coordination toolkit for real concurrent programs. Three directions to pursue next:

**The Go memory model.** `select` and context handle the "when to stop" question. Rung 8 answers "why is this correct?" — the formal happens-before rules that explain when a write in one goroutine is guaranteed to be visible in another. Without that model, you are guessing.

**`errgroup`** (golang.org/x/sync/errgroup). The standard library's `sync.WaitGroup` does not propagate errors from goroutines. `errgroup.Group` wraps a WaitGroup and a context: the first goroutine to return an error cancels the group's context, and `Wait()` returns the first non-nil error. It is the production-quality replacement for the WaitGroup + error channel pattern you would otherwise write by hand.

**`golang.org/x/sync/semaphore`**. When you need to bound the number of concurrently-running goroutines (rate-limit a fan-out), a weighted semaphore is cleaner than a buffered channel used as a token bucket. The package also contains `singleflight`, which deduplicates concurrent calls with the same key — invaluable for cache-miss stampedes.

**Rung 8 bridge:** Once you can write a correct, leak-free concurrent program by feel, the next challenge is understanding *why* it is correct — and catching the ones that only look correct. The Go memory model and the race detector are the formal tools for that. Rung 8 — "The Scheduler, Memory Model, and Data Races" — opens that level.
