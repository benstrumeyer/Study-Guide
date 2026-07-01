# Go — Language and Concurrency: Exhaustive Dictionary

> Alphabetically sorted glossary of every significant term of art in Go. Each entry is defined plainly in 1–3 sentences with a brief example where it clarifies. Specifics such as exact version numbers, memory limits, or scheduler tuning values are stated qualitatively — verify current figures against the official Go documentation.

---

## A

**`any`**
An alias for the empty interface (`interface{}`), introduced to make generic and interface code more readable. A variable of type `any` can hold a value of any type. Use type assertions or type switches to recover the underlying type.

**`append`**
The built-in function that adds elements to a slice, returning a new slice header. If the underlying backing array has enough capacity, `append` reuses it; otherwise it allocates a larger array and copies existing elements. Always capture the return value: `s = append(s, x)`.

**Atomic operation**
A memory operation that completes indivisibly from the perspective of all goroutines, provided by the `sync/atomic` package (e.g., `atomic.AddInt64`). Atomics are the lowest-level synchronization primitive in Go; they are faster than mutexes for simple counters but do not replace higher-level synchronization for complex state.

---

## B

**Backing array**
The contiguous memory block that underlies a slice. Multiple slices may share the same backing array if they were produced by slicing the same original; writes through one slice are visible through the other until an `append` forces a reallocation.

**Benchmark**
A function in a `_test.go` file with signature `func BenchmarkXxx(b *testing.B)`, run with `go test -bench`. The framework calls the function body `b.N` times and reports nanoseconds per operation. Use `-benchmem` to include allocation counts.

**`benchstat`**
A command-line tool (`golang.org/x/perf/cmd/benchstat`) that statistically compares two sets of benchmark results, computing confidence intervals and percent change. It is the standard way to decide whether a performance change is significant and not just noise.

**Buffered channel**
A channel created with a capacity argument: `make(chan T, n)`. Sends do not block as long as the internal buffer holds fewer than `n` items; receives do not block as long as at least one item is buffered. Buffered channels decouple producers from consumers up to the buffer size.

---

## C

**Cancellation**
The act of signaling, via a `context.Context`, that work should stop early. Calling the `CancelFunc` returned by `context.WithCancel` closes the context's `Done` channel; goroutines monitoring that channel can exit cleanly. Cancellation is cooperative — the goroutine must check and act on it.

**Capacity**
The total number of elements a slice's backing array can hold, reported by `cap(s)`. It is always greater than or equal to the slice's length. When `append` needs to exceed capacity, a new, larger array is allocated (growth factor varies by Go version).

**Channel**
A typed conduit that allows goroutines to communicate and synchronize by passing values. Channels are created with `make(chan T)`. A send (`ch <- v`) and a receive (`v := <-ch`) on the same channel form a synchronization point that satisfies the happens-before relation.

**`comparable`**
A built-in interface constraint (used in generics) meaning a type supports `==` and `!=`. Maps require comparable keys; the generic `sync.Map` equivalent and many generic data structures use it. Not all types are comparable — slices, maps, and functions are not.

**Compiler escape analysis**
See *escape analysis*.

**Concurrency**
Structuring a program as independently executing computations that may or may not run simultaneously. Go's concurrency model is built on goroutines and channels, following the CSP (Communicating Sequential Processes) philosophy: share memory by communicating, not communicate by sharing memory.

**Constraint**
In generics, an interface that restricts which types may be used as a type argument. A constraint may list methods, a type set (specific concrete types), or both. Example: `type Number interface { ~int | ~float64 }` constrains a type parameter to integer-or-float underlying types.

**`context.Context`**
An interface in the `context` package that carries a deadline, cancellation signal, and request-scoped values across API boundaries and goroutines. It is always passed as the first argument to functions that do I/O or block. Never store a `Context` in a struct; pass it explicitly.

**`context.WithCancel`**
Returns a child `Context` and a `CancelFunc`. Calling the `CancelFunc` cancels the child and all its descendants. The canonical pattern for propagating shutdown from a parent goroutine into subordinate goroutines.

**`context.WithDeadline` / `context.WithTimeout`**
Create child contexts that auto-cancel at an absolute time (`WithDeadline`) or after a duration (`WithTimeout`). Any work blocked on the context's `Done` channel will be unblocked when the deadline passes, even if the `CancelFunc` is never called explicitly.

**`context.WithValue`**
Attaches a key–value pair to a context, retrievable via `ctx.Value(key)`. Use sparingly and only for request-scoped data (e.g., trace IDs), never for passing optional function parameters.

---

## D

**Data race**
A condition where two goroutines concurrently access the same memory location, at least one access is a write, and there is no synchronization between them. Data races are undefined behavior in Go's memory model and can produce silent corruption or intermittent crashes.

**Deadline**
A specific point in time after which a `context.Context` is automatically cancelled. Set via `context.WithDeadline(parent, t)`. Callers can check `ctx.Deadline()` to learn the deadline; network and I/O operations respect it automatically when passed the context.

**`defer`**
A statement that schedules a function call to run immediately before the surrounding function returns, in LIFO order. Arguments to a deferred call are evaluated immediately (at the `defer` statement), not at call time. Commonly used for cleanup (closing files, unlocking mutexes) and for pairing with `recover`.

---

## E

**Empty interface**
`interface{}` — an interface with no methods, satisfied by every type. Before Go 1.18 it was the universal container type; now `any` is the preferred spelling. Requires a type assertion or type switch to use the underlying value concretely.

**`errors.As`**
Unwraps an error chain to find the first error whose concrete type matches the target pointer type. Use when you need to inspect a specific error struct's fields (e.g., a custom `*PathError`). Returns `true` and sets the target if found.

**`errors.Is`**
Traverses an error's unwrap chain checking for equality with a target sentinel error. Use instead of `==` when errors may be wrapped. Returns `true` as soon as any error in the chain matches.

**Error wrapping**
Adding context to an error while preserving the original for programmatic inspection. Use `fmt.Errorf("context: %w", err)` to wrap; `%w` makes the wrapped error accessible to `errors.Is` and `errors.As`. Unwrapping is the reverse operation.

**Escape analysis**
A compile-time pass that determines whether a variable can live on the stack or must be heap-allocated ("escape to the heap"). If a variable's address outlives the function (e.g., returned as a pointer, stored in an interface), the compiler allocates it on the heap. Use `go build -gcflags="-m"` to see escape decisions.

**Execution trace**
A detailed timeline of goroutine scheduling events, GC pauses, and syscalls, produced by `runtime/trace` or `go test -trace`. Visualized in the browser with `go tool trace`. Invaluable for diagnosing scheduler pathologies, goroutine starvation, and GC pressure.

---

## F

**Fan-in**
A concurrency pattern that merges multiple input channels into a single output channel. A dedicated goroutine (or one per input channel) reads from each source and forwards values to the merged channel, allowing a single consumer to process all results.

**Fan-out**
A concurrency pattern that distributes work from a single source channel to multiple worker goroutines, achieving parallelism. Each worker reads from the same input channel; the Go scheduler dispatches items to available workers.

**`for range` on a channel**
`for v := range ch { ... }` receives values from `ch` until the channel is closed. This is the idiomatic way to consume all values produced by a pipeline stage.

---

## G

**Garbage collector (GC)**
Go's automatic memory manager, a concurrent, tri-color mark-and-sweep collector that runs mostly in parallel with the application. It reclaims heap memory that is no longer reachable. GC pauses are typically very short (sub-millisecond in modern Go); tune `GOGC` or `runtime/debug.SetMemoryLimit` to trade throughput for lower heap usage (verify current API names in docs).

**Generics**
The ability to write functions and types parameterized over one or more type parameters, introduced in Go 1.18. Type parameters are declared in square brackets and constrained by interfaces. Example: `func Map[T, U any](s []T, f func(T) U) []U`.

**G-M-P scheduler**
Go's internal runtime scheduler, composed of three entities: **G** (goroutine — the unit of work), **M** (machine — an OS thread), and **P** (processor — a logical CPU that holds a run queue of Gs). Each M must hold a P to execute Gs. The scheduler is work-stealing: idle Ps steal Gs from busy Ps' queues.

**`go` statement**
The keyword that launches a new goroutine: `go f(args)`. It returns immediately in the calling goroutine; `f` runs concurrently. Arguments are evaluated in the calling goroutine before the new goroutine starts.

**`go.mod`**
The module definition file at the root of a Go module. It declares the module path, the minimum required Go version, and direct dependencies with their minimum versions. Edited directly or via `go get` and `go mod tidy`.

**`go.sum`**
A lockfile of cryptographic checksums for every module (and its `go.mod`) in the build graph. The `go` toolchain verifies downloads against this file to prevent tampering. Commit it to version control; do not edit it manually.

**`gofmt`**
The official Go formatter that enforces a single, canonical style. It is not configurable. Run it automatically in CI or on save; code that is not `gofmt`-formatted is considered non-idiomatic.

**`go vet`**
A static analysis tool that reports common correctness mistakes not caught by the compiler: misuse of `Printf` format verbs, passing a lock by value, unreachable code, and more. Run as part of every CI pipeline.

**GOMAXPROCS**
A runtime setting (also exposed as `runtime.GOMAXPROCS(n)`) that controls the number of OS threads (Ps) that can execute Go code simultaneously. Defaults to the number of logical CPUs available. In CPU-bound programs, increasing GOMAXPROCS beyond logical CPU count typically does not help and may harm throughput.

**Goroutine**
A lightweight, cooperatively and preemptively scheduled unit of concurrent execution managed by the Go runtime. Goroutines start with a small stack that grows and shrinks dynamically. Thousands to millions can run in a single process. Start one with the `go` keyword; stop it by returning from its function.

**Goroutine leak**
A goroutine that is started but never exits, typically because it is blocked on a channel send or receive that will never complete. Leaks grow memory and exhaust scheduler resources over time. Prevent by always providing a cancellation path (e.g., a done channel or `context.Context`) for every goroutine.

---

## H

**Happens-before**
A formal ordering guarantee defined in Go's memory model: if event A happens-before event B, then A's writes are guaranteed to be visible to B's reads. Channel operations, mutex lock/unlock, and `sync.WaitGroup.Done`/`Wait` establish happens-before edges. Without such edges, the compiler and CPU are free to reorder operations.

---

## I

**`interface`**
A named set of method signatures. A type satisfies an interface implicitly by implementing all its methods — no explicit declaration is needed. Interfaces enable polymorphism and are the primary mechanism for dependency inversion in Go.

**`iota`**
A compile-time counter, reset to 0 at the start of each `const` block and incremented by one for each `ConstSpec`. Used to generate sequences of related constants. Example: `const ( A = iota; B; C )` gives A=0, B=1, C=2.

---

## M

**Memory model**
Go's formal specification (at go.dev/ref/mem) of which inter-goroutine memory operations are guaranteed visible to each other and under what conditions. Understanding it is essential for writing correct concurrent programs without data races.

**Method set**
The set of methods associated with a type, determining which interfaces that type satisfies. A value of type `T` has the method set of methods declared with value receiver `(T)`; a pointer `*T` has all methods of `T` plus methods with pointer receiver `(*T)`. This asymmetry affects interface satisfaction.

**`min` / `max` (built-ins)**
Built-in functions added in Go 1.21 that return the minimum or maximum of their arguments. They work on any ordered type. Verify availability in the Go version you target.

**Module**
A collection of Go packages versioned together, rooted at a `go.mod` file. The module path is the import prefix for all its packages. Modules replaced the older `GOPATH` model as the standard dependency management mechanism.

**`sync.Mutex`**
A mutual exclusion lock. Only one goroutine may hold the lock at a time; others block on `Lock()` until it is released with `Unlock()`. Do not copy a `Mutex` after first use; pass it by pointer.

**`sync.Once`**
Runs a function exactly once, even if called concurrently from many goroutines. Subsequent calls block until the first completes, then return immediately. Canonical use: lazy, thread-safe singleton initialization.

**`sync.Pool`**
A thread-safe cache of temporary objects that can be reused across goroutines, reducing GC pressure from short-lived allocations. Objects in the pool may be collected at any GC cycle; do not store state that must survive. Example: pooling `bytes.Buffer` instances in an HTTP handler.

**`sync.RWMutex`**
A reader/writer mutual exclusion lock. Multiple goroutines may hold a read lock (`RLock`/`RUnlock`) simultaneously; a write lock (`Lock`/`Unlock`) is exclusive. Use when reads are frequent and writes are rare to reduce contention.

**`sync.WaitGroup`**
A counter that allows one goroutine to wait for a collection of goroutines to finish. Call `Add(n)` before launching goroutines, `Done()` in each goroutine when it completes, and `Wait()` to block until the counter reaches zero. Do not copy a `WaitGroup`.

---

## M (continued)

**Minimal version selection (MVS)**
Go's dependency resolution algorithm: given a set of minimum version requirements from all modules in the build graph, MVS selects the maximum of all stated minimums for each dependency. This produces a reproducible, conservative build without a SAT solver. Read Russ Cox's MVS paper for the formal proof.

---

## P

**`panic`**
A runtime exception that unwinds the call stack, running deferred functions along the way, until it is caught by a `recover` or terminates the program. Used for truly unrecoverable errors (e.g., index out of bounds, nil pointer dereference) or to signal programmer mistakes. Do not use panic for expected error conditions.

**Pipeline**
A concurrency pattern where each stage is a goroutine (or set of goroutines) that receives values from an upstream channel, transforms them, and sends results to a downstream channel. Pipelines model data-flow graphs and enable backpressure and clean cancellation.

**Pointer receiver**
A method declared with `func (p *T) Method()`. It can modify `T`'s fields and is part of `*T`'s method set but not `T`'s. Use a pointer receiver when the method needs to mutate the receiver or when copying the receiver would be expensive or incorrect.

**`pprof`**
The Go profiling subsystem. Import `net/http/pprof` to expose profiling endpoints, or use `runtime/pprof` to write profiles to disk. Analyze with `go tool pprof`. Profiles cover CPU time, heap allocations, goroutine stacks, mutex contention, and blocking.

---

## R

**Race detector**
A runtime tool enabled with `-race` (e.g., `go test -race`) that instruments memory accesses to detect data races dynamically. It reports the two conflicting accesses, including goroutine stacks. Use it in CI and development; it has a moderate CPU and memory overhead in production.

**`recover`**
A built-in function that stops a `panic` from propagating. It must be called directly inside a deferred function; it returns the value passed to `panic`, or `nil` if the goroutine is not panicking. Pattern: `defer func() { if r := recover(); r != nil { ... } }()`.

**Rune**
An alias for `int32` representing a Unicode code point. Go source code is UTF-8; iterating a string with `for i, r := range s` yields `(byte index, rune)` pairs, correctly handling multi-byte characters. The `unicode` and `unicode/utf8` packages operate on runes.

---

## S

**Semantic import versioning**
The convention that major versions ≥ 2 are encoded in the import path: `example.com/mod/v2`. This lets Go tooling treat different major versions as distinct modules, allowing multiple major versions to coexist in one build graph.

**Sentinel error**
A package-level error variable used to signal a specific condition: `var ErrNotFound = errors.New("not found")`. Callers compare with `errors.Is` to identify it. Prefer sentinel errors over ad-hoc string comparison.

**`select` statement**
A control structure that waits on multiple channel operations and executes the case whose channel is ready. If multiple cases are ready simultaneously, one is chosen at random. A `default` case makes `select` non-blocking.

**Slice**
A dynamically sized view into a contiguous section of an array, described by a three-field **slice header**: pointer to the first element, length, and capacity. Slices are reference types — assignment copies the header, not the underlying data.

**Slice header**
The internal representation of a slice: a struct with three fields — a pointer to the backing array, the current length (`len`), and the capacity (`cap`). Passing a slice to a function copies the header; mutations to existing elements are visible to the caller, but `append` results are not unless returned.

**Stack vs heap**
In Go, each goroutine has its own stack, which grows and shrinks dynamically. Variables that do not escape the function live on the stack (fast allocation, no GC involvement). Variables that escape live on the heap and are managed by the garbage collector. Escape analysis determines which is which at compile time.

**Struct embedding**
Placing a type (named or pointer-to-named) as an anonymous field inside a struct: `type Dog struct { Animal }`. The embedded type's methods and fields are promoted to the outer struct, providing a form of composition. It is not inheritance — the embedded type's methods operate on the embedded field, not the outer struct.

---

## T

**Type assertion**
An operation `v, ok := x.(T)` that extracts the concrete value of interface `x` as type `T`. The two-result form is safe (sets `ok` to false on failure); the single-result form panics if the assertion fails. Only valid when `x` is an interface type.

**Type parameter**
A placeholder type declared in square brackets for generic functions or types: `func Identity[T any](v T) T`. At compile time the generic is instantiated with concrete types, either explicitly or via inference.

**Type set**
The set of types that satisfy a given interface constraint, as defined in Go's generics specification. An interface used as a constraint may include union elements (`A | B`) and underlying-type approximations (`~int`) in addition to methods.

**Type switch**
A switch statement that branches on the dynamic type of an interface value: `switch v := x.(type) { case int: ... case string: ... }`. The variable `v` takes the concrete type in each case, eliminating the need for a subsequent type assertion.

---

## U

**Unbuffered channel**
A channel with no internal buffer: `make(chan T)`. Every send blocks until a receiver is ready, and every receive blocks until a sender is ready. The two operations rendezvous synchronously, providing a strong happens-before guarantee.

**UTF-8**
The variable-length encoding used for Go source files and the `string` type. ASCII characters are one byte; other Unicode code points use 2–4 bytes. Because of variable width, indexing a string by byte index may land in the middle of a multi-byte character — use `for range` or `unicode/utf8` functions to iterate correctly.

---

## V

**Value receiver**
A method declared with `func (v T) Method()`. The receiver is a copy of `T`; mutations do not affect the original. Value receivers are in both `T`'s and `*T`'s method sets.

---

## W

**Worker pool**
A fixed-size set of goroutines that consume work items from a shared channel. The pool limits concurrency to prevent resource exhaustion (goroutine count, open file descriptors, etc.). Items are sent to the input channel and results collected from an output channel.

---

## Z

**Zero value**
The value a variable holds when declared but not explicitly initialized. Each type has a well-defined zero value: `0` for numeric types, `false` for booleans, `""` for strings, `nil` for pointers/slices/maps/channels/functions/interfaces. Zero values mean no uninitialized-memory hazard and allow useful defaults (e.g., `sync.Mutex` is ready to use at its zero value).

---

*Last updated: 2026-06-13. Verify runtime constants, scheduler internals, and tooling flags against the official Go documentation at go.dev, as they evolve across releases.*
