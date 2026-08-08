# Performance, Profiling, and System Architecture

> **Let the data drive**: profile first, fix second, measure the delta — intuition is a hypothesis, not a proof.

**Tier:** Master · **Lesson handle:** Take a measurably slow or allocation-heavy program, profile it with pprof to locate the real hotspot, apply a targeted fix, and prove the improvement with benchmarks and benchstat — letting data, not intuition, drive every change.

---

## Intuition

Imagine you are a detective handed a cold case. You have two options. The first is to interrogate every person in the city on a hunch. The second is to follow the physical evidence — fingerprints, fibers, timestamps — until it points at one room. Performance engineering is the same discipline. The city is your codebase. The physical evidence is profiling data.

Most programmers, when told a program is slow, immediately reach for a keyboard. They optimize the loop they wrote last week, or the string concatenation that looks wasteful, or the database call that "feels" heavy. Sometimes they get lucky. More often they spend a day shaving two percent off a function that contributes four percent of runtime, while the real offender — a forgotten quadratic search, a hot path that allocates a fresh slice on every tick — sits untouched at sixty percent.

Go's toolchain hands you the physical evidence. `testing.B` benchmarks tell you where you are today. `pprof` CPU profiles show you exactly which function is burning cycles — down to the line. Heap profiles show you which call sites are creating garbage for the GC to collect. Execution traces show you goroutine scheduling delays that no other tool exposes. `benchstat` computes statistical significance so you do not declare victory because of noise.

The workflow is always the same loop:

1. **Measure** — establish a baseline you can reproduce.
2. **Profile** — find the one true bottleneck.
3. **Fix** — make one targeted change.
4. **Measure again** — let benchstat say whether the change was real.

```mermaid
flowchart LR
    A["Measure<br/>baseline benchmark"] --> B["Profile<br/>pprof / trace"]
    B --> C["Fix<br/>one targeted change"]
    C --> D["Measure again<br/>benchstat"]
    D -->|"improvement confirmed"| E["Ship"]
    D -->|"not significant"| A
```

*The loop only advances past "measure again" on a benchstat-confirmed win — a positive-looking number with p ≥ 0.05 sends you back to profiling, not forward to shipping.*

That loop, repeated with discipline, is what separates master-level Go from clever-but-unreliable Go.

---

## What's Actually Happening

### Escape Analysis and the Stack vs. Heap

Every variable in a Go program lives somewhere in memory. The two options are the stack of the goroutine that owns it, and the heap that the garbage collector manages.

The stack is fast. Allocating on a goroutine's stack is a single pointer bump — essentially free. When the function returns, the stack frame is reclaimed instantly, with no GC involvement at all.

The heap is flexible but costly. The allocator must find a memory block, zero it, record it for the GC, and eventually the GC must scan it, mark it live or dead, and (for dead objects) return the memory to free lists. None of that is free.

The Go compiler decides where each variable lives through **escape analysis**. If the compiler can prove that a variable's lifetime is bounded by the function that creates it, the variable stays on the stack. If the variable "escapes" — because it is returned by pointer, stored into an interface, captured by a closure that outlives the frame, or sent down a channel — it moves to the heap.

You can see the compiler's decisions with:

```bash
go build -gcflags='-m' ./...
```

Or for even more detail:

```bash
go build -gcflags='-m=2' ./...
```

Look for lines like `./foo.go:42:12: &Foo{} escapes to heap`. Each escape is a future GC burden.

Common escape triggers:
- Returning a pointer to a local struct.
- Storing a concrete value into an `interface{}` or `any`.
- Appending to a slice that was passed in as a pointer (can be fine) vs. returning a new slice header.
- Closures that capture a variable from an outer scope that outlives the closure.

The fix is not to avoid pointers — it is to understand which escapes are load-bearing (the returned pointer is genuinely needed) and which are accidental (you passed a value as `interface{}` out of habit).

### The Garbage Collector

Go's GC is a concurrent tri-color mark-and-sweep collector. The key facts for performance engineering:

- **Concurrent**: mark work runs alongside your goroutines most of the time. You are not frozen during a full collection cycle.
- **Stop-the-world pauses** exist but are short — typically sub-millisecond on modern Go for programs that are not pathologically allocating.
- **Throughput vs. latency tradeoff**: the GC runs more frequently as allocation rate increases, trading throughput for shorter pause spikes. The `GOGC` environment variable (default 100) sets the target: a GC cycle triggers when live heap has grown by that percentage since the last cycle. Lowering `GOGC` runs GC more often (lower latency spikes, higher CPU cost). Raising it does the reverse. `GOMEMLIMIT` (introduced in a recent Go release) lets you cap total memory usage, giving the runtime a second lever to trigger GC before the OS kills you.
- **The number-one GC lever you control**: allocation rate. Every byte you avoid allocating is a byte the GC never has to chase. This is why allocation-focused optimization almost always beats raw algorithmic micro-tuning.

### Benchmarking with `testing.B`

Go's `testing` package provides a built-in benchmark harness. A benchmark function looks like this:

```go
func BenchmarkFoo(b *testing.B) {
    // Setup that doesn't count against time.
    input := buildInput()
    b.ResetTimer()

    for i := 0; i < b.N; i++ {
        _ = Foo(input)
    }
}
```

The harness adjusts `b.N` automatically until it gets a stable sample. Run benchmarks with:

```bash
go test -run='^$' -bench=. -benchmem -count=10 ./...
```

Flags to know:
- `-run='^$'` skips all unit tests (saves time).
- `-bench=.` runs all benchmarks (or a regex to target specific ones).
- `-benchmem` adds alloc/op and B/op columns to output.
- `-count=10` runs each benchmark ten times so benchstat can compute statistics.

Save the output to a file:

```bash
go test -run='^$' -bench=BenchmarkFoo -benchmem -count=10 ./... > before.txt
```

Make your change, then:

```bash
go test -run='^$' -bench=BenchmarkFoo -benchmem -count=10 ./... > after.txt
benchstat before.txt after.txt
```

`benchstat` will show you the delta and a p-value. A p-value above 0.05 means the difference is statistically indistinguishable from noise — do not ship an "optimization" on that basis.

### pprof: CPU, Heap, Block, and Mutex Profiles

`pprof` is Go's built-in profiler. There are four profile types you will use regularly.

**CPU profile** — samples the call stack at a fixed interval (100 Hz by default). After enough samples, functions that appear frequently at the top of the stack are burning real CPU. Run one with:

```bash
go test -run='^$' -bench=BenchmarkFoo -cpuprofile=cpu.out ./...
go tool pprof -http=:8080 cpu.out
```

In the browser, the **flame graph** view is the most intuitive: wide bars mean more time. Find the widest bar at the top of the stack — that is your bottleneck.

**Heap profile** — samples allocations. Shows you which call sites are responsible for bytes allocated in-use (`inuse_space`) or total bytes allocated over the program's lifetime (`alloc_space`). The latter is usually more useful for reducing GC pressure.

```bash
go test -run='^$' -bench=BenchmarkFoo -memprofile=mem.out -memprofilerate=1 ./...
go tool pprof -http=:8080 -alloc_space mem.out
```

**Block profile** — records how long goroutines block on synchronization primitives (channels, mutexes). Useful for diagnosing latency spikes caused by contention rather than raw computation.

```bash
go test -run='^$' -bench=BenchmarkFoo -blockprofile=block.out ./...
go tool pprof -http=:8080 block.out
```

**Mutex profile** — records how long goroutines wait to acquire mutexes specifically. Requires `runtime.SetMutexProfileFraction(1)` in your code before the benchmark runs.

**Execution trace** — not a pprof profile, but a complementary tool. Records scheduler events, goroutine creation and destruction, GC phases, and syscalls at nanosecond resolution:

```bash
go test -run='^$' -bench=BenchmarkFoo -trace=trace.out ./...
go tool trace trace.out
```

Traces are invaluable for understanding why goroutines that look "idle" in a CPU profile are actually blocked waiting on the scheduler or GC assist work.

### Reducing Allocations

The single most impactful class of optimization in Go is reducing unnecessary heap allocations. The patterns fall into a few families:

**Pre-size slices and maps.** If you know the approximate capacity upfront, `make([]T, 0, n)` avoids repeated `append`-triggered reallocations. Each reallocation copies the backing array to a new, larger location.

**Avoid interface boxing on hot paths.** Storing a concrete type in an `interface{}` almost always causes a heap allocation if the type is larger than a pointer. If you need a polymorphic hot path, consider type-specific functions or generics (L9) rather than `interface{}`.

**Reuse with `sync.Pool`.** `sync.Pool` is a cache of temporary objects that survive GC cycles (mostly — the GC is allowed to drain pools). The canonical use case is a pool of `bytes.Buffer` objects for request handling:

```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func handle() {
    buf := bufPool.Get().(*bytes.Buffer)
    buf.Reset()
    defer bufPool.Put(buf)
    // use buf ...
}
```

Two rules for `sync.Pool`:
1. Always `Reset()` the object before returning it to the pool — you will get other goroutines' leftovers.
2. Never pool objects that hold resources (file handles, connections) — pool drain is non-deterministic.

**Pass slices and structs by value on hot paths when possible.** A function receiving a `[]byte` by value receives a 24-byte header (pointer, length, capacity) — no heap allocation. Passing a pointer to the slice adds a level of indirection and may trigger an escape depending on context.

**String interning for repeated keys.** If you build the same string from a byte slice over and over (e.g., HTTP header names), consider whether a global table or `strings.Clone` avoids repeated allocations.

### Concurrency Tuning: Throughput vs. Latency

Adding goroutines does not automatically increase throughput. The relationship between concurrency and performance has a shape:

- **Too few goroutines**: CPU cores sit idle while one goroutine does sequential work.
- **Sweet spot**: work is spread across available cores, each goroutine has enough work to justify its context-switch cost.
- **Too many goroutines**: scheduler overhead, cache thrashing, and memory pressure from goroutine stacks eat the gains.

The canonical diagnostic is the **block profile** and the **execution trace**. If goroutines are spending most of their time blocked waiting on a channel or mutex, the bottleneck is coordination, not compute. If they are consistently runnable but not running, you may be CPU-saturated and need algorithmic improvement.

`runtime.GOMAXPROCS(n)` sets the number of OS threads that run Go code in parallel. The default is the number of logical CPUs. You rarely need to change it, but it can be informative to sweep it with `GOMAXPROCS=1 go test -bench=.` to isolate whether a regression is scheduler-related.

For **throughput-oriented** systems (batch processing, data pipelines), maximizing goroutines up to CPU saturation is usually right. For **latency-sensitive** systems (HTTP servers, real-time games), you often want fewer goroutines per core with explicit back-pressure to avoid scheduling jitter. The `context` package from L7 is your back-pressure mechanism.

---

## The Workflow (Copy This)

This is the master profiling loop. Follow it in order every time.

**Step 1 — Write a benchmark before touching anything.**

If the system you need to optimize does not have a benchmark, write one first. A benchmark you cannot reproduce is evidence you cannot use.

```go
// file: processor_bench_test.go
func BenchmarkProcess(b *testing.B) {
    input := generateRealisticInput()
    b.ResetTimer()
    b.ReportAllocs()
    for i := 0; i < b.N; i++ {
        _ = Process(input)
    }
}
```

**Step 2 — Establish a baseline.**

```bash
go test -run='^$' -bench=BenchmarkProcess -benchmem -count=10 ./pkg/processor/ > before.txt
cat before.txt
```

Read the output. Note `ns/op`, `B/op`, and `allocs/op`. Write them down. This is your ground truth.

**Step 3 — Collect a CPU profile.**

```bash
go test -run='^$' -bench=BenchmarkProcess -cpuprofile=cpu.out ./pkg/processor/
go tool pprof -http=:8080 cpu.out
```

Open the flame graph. Find the widest hot frame. That is the function you will investigate first.

**Step 4 — Collect a heap profile.**

```bash
go test -run='^$' -bench=BenchmarkProcess -memprofile=mem.out -memprofilerate=1 ./pkg/processor/
go tool pprof -http=:8080 -alloc_space mem.out
```

Find the top allocation sites. Cross-reference with the CPU profile — the hottest allocator is usually also a CPU hotspot because the allocator itself takes time.

**Step 5 — Form one hypothesis.**

Do not fix multiple things at once. You will not know which change helped. Write down: "I believe `X` is slow because `Y`, and fixing `Z` will improve it by approximately `W`." The act of writing it down forces precision.

**Step 6 — Check escape analysis around the hotspot.**

```bash
go build -gcflags='-m' ./pkg/processor/
```

Look for unexpected escapes in and around the hot function. If a value is escaping that should not, that is a high-value fix.

**Step 7 — Make the change. One change.**

Edit the code. Keep a git commit ready so you can revert if the data does not support the hypothesis.

**Step 8 — Measure again.**

```bash
go test -run='^$' -bench=BenchmarkProcess -benchmem -count=10 ./pkg/processor/ > after.txt
benchstat before.txt after.txt
```

Read benchstat's output. A negative delta with p < 0.05 is a real improvement. A positive delta or p >= 0.05 means the change did nothing measurable — revert it.

**Step 9 — Repeat from Step 3 until the profile is flat.**

When no single function dominates the CPU profile, you are at the performance cliff: further gains require algorithmic change, not micro-optimization. That is a different (and often appropriate) stopping point.

---

## Produce the Artifact

Below is a complete, runnable Go file that intentionally contains two common performance problems — excessive allocations and an unnecessary interface conversion. Your task is to:

1. Run the benchmark and save `before.txt`.
2. Profile it with pprof.
3. Fix the problems.
4. Run the benchmark and save `after.txt`.
5. Run `benchstat before.txt after.txt` and confirm the improvement.

```go
// file: wordcount/wordcount.go
package wordcount

import (
	"strings"
)

// CountWords counts occurrences of each word in a document.
// Deliberately slow version — for profiling practice.
func CountWords(document string) map[string]int {
	counts := map[string]int{}
	for _, line := range strings.Split(document, "\n") {
		for _, word := range strings.Fields(line) {
			// Bug 1: strings.ToLower allocates a new string on every call.
			// Bug 2: the intermediate []string from Fields allocates.
			word = strings.ToLower(word)
			word = strings.Trim(word, ".,!?;:\"'")
			counts[word]++
		}
	}
	return counts
}

// BuildDocument builds a synthetic document for benchmarking.
func BuildDocument(lines, wordsPerLine int) string {
	words := []string{"Hello", "world", "Go", "is", "fast", "profiling", "helps"}
	var sb strings.Builder
	for i := 0; i < lines; i++ {
		for j := 0; j < wordsPerLine; j++ {
			if j > 0 {
				sb.WriteByte(' ')
			}
			sb.WriteString(words[(i*wordsPerLine+j)%len(words)])
		}
		sb.WriteByte('\n')
	}
	return sb.String()
}
```

```go
// file: wordcount/wordcount_bench_test.go
package wordcount

import "testing"

func BenchmarkCountWords(b *testing.B) {
	doc := BuildDocument(1000, 20)
	b.ResetTimer()
	b.ReportAllocs()
	for i := 0; i < b.N; i++ {
		_ = CountWords(doc)
	}
}
```

**Run the baseline:**

```bash
cd wordcount
go test -run='^$' -bench=BenchmarkCountWords -benchmem -count=10 . > before.txt
go test -run='^$' -bench=BenchmarkCountWords -cpuprofile=cpu.out -memprofile=mem.out -memprofilerate=1 .
go tool pprof -http=:8080 cpu.out
```

**What you should see in the profile:**

`strings.ToLower`, `strings.Trim`, and the `strings.Fields` allocator will appear prominently. The map itself will also show up because each `counts[word]++` does a hash lookup.

**The optimized version (after your profiling confirms the hotspots):**

```go
// file: wordcount/wordcount_fast.go
package wordcount

import (
	"strings"
	"unicode"
)

// CountWordsFast is the profiler-guided rewrite.
func CountWordsFast(document string) map[string]int {
	// Pre-size the map based on rough estimate to avoid rehashing.
	counts := make(map[string]int, 512)

	// Walk the document byte-by-byte to avoid Fields allocations.
	start := -1
	for i := 0; i <= len(document); i++ {
		var b byte
		if i < len(document) {
			b = document[i]
		}
		if i == len(document) || b == ' ' || b == '\n' || b == '\t' {
			if start >= 0 {
				raw := document[start:i]
				// Trim punctuation without allocating a new string
				// by finding the slice boundaries manually.
				lo, hi := 0, len(raw)
				for lo < hi && isPunct(rune(raw[lo])) {
					lo++
				}
				for hi > lo && isPunct(rune(raw[hi-1])) {
					hi--
				}
				if lo < hi {
					// strings.ToLower still allocates; for ASCII-only
					// data, a manual lowercase avoids it.
					word := asciiLower(raw[lo:hi])
					counts[word]++
				}
				start = -1
			}
		} else if start < 0 {
			start = i
		}
	}
	return counts
}

func isPunct(r rune) bool {
	return unicode.IsPunct(r)
}

// asciiLower lower-cases a string that is known to be ASCII-only.
// It avoids allocation by only allocating when a character actually
// needs to change — most words in a document do not.
func asciiLower(s string) string {
	for i := 0; i < len(s); i++ {
		if s[i] >= 'A' && s[i] <= 'Z' {
			b := []byte(s)
			for j := i; j < len(b); j++ {
				if b[j] >= 'A' && b[j] <= 'Z' {
					b[j] += 'a' - 'A'
				}
			}
			return string(b)
		}
	}
	return s // no allocation if already lower-case
}
```

Add a second benchmark:

```go
func BenchmarkCountWordsFast(b *testing.B) {
	doc := BuildDocument(1000, 20)
	b.ResetTimer()
	b.ReportAllocs()
	for i := 0; i < b.N; i++ {
		_ = CountWordsFast(doc)
	}
}
```

```bash
go test -run='^$' -bench=. -benchmem -count=10 . > after.txt
benchstat before.txt after.txt
```

You should see a substantial reduction in both `ns/op` and `allocs/op`. The exact numbers depend on your hardware and Go version — which is exactly why we use benchstat rather than eyeballing.

---

## Designing Package Boundaries and APIs for Large Go Systems

Performance is not just micro-optimization. At the architectural level, how you carve up packages and design APIs determines whether a system stays fast and maintainable under growth. These principles apply to any Go codebase beyond a few thousand lines.

### Package Cohesion: One Clear Job

A package should do one clearly named thing. The name is a constraint: if you cannot state what the package does in five words or fewer, it is probably two packages. "Package `util`" is an anti-pattern because "util" is not a job. "Package `ratelimit`" is a job.

Cohesion matters for performance because packages with a single responsibility tend to have narrow interfaces. Narrow interfaces mean fewer allocations at the boundary (no need to pass a fat struct because the caller only needs two fields), easier escape analysis (the compiler can see where every value goes), and more inlinable functions.

### Interface Width: Prefer Narrow Contracts

Lean into Go's structural typing. Define interfaces with the smallest number of methods that actually make sense at the call site. The `io.Reader` / `io.Writer` / `io.Closer` hierarchy is the canonical model: each interface is one or two methods, composable into larger contracts only when necessary.

Wide interfaces (six-plus methods) are harder for callers to satisfy, harder to mock in tests, and harder for the compiler to reason about because more escape paths exist.

For performance-sensitive paths, consider whether you even need an interface at all. If there is only one implementation, a concrete type is faster (no interface dispatch overhead, the method may be inlined), cleaner to read, and trivially refactorable to an interface later.

### Internal Packages

Go's `internal` package mechanism enforces encapsulation at the filesystem level: code in `pkg/foo/internal/` can only be imported by packages rooted at `pkg/foo/`. This is your architectural wall. Put implementation details — caches, helpers, wire formats — behind `internal` and keep the public API surface minimal. Minimal public APIs mean fewer compatibility constraints and more freedom to optimize internals without breaking callers.

### Avoiding Premature Abstraction

The most common architectural mistake in Go systems is adding abstraction in anticipation of future requirements that never materialize. Every layer of indirection costs:

- One more interface dispatch (small but real on hot paths).
- One more escape opportunity (passing through an interface boundary often boxes values).
- One more cognitive hop for future readers.

Add abstraction when you have a second concrete implementation to unify or a testing seam you need. Not before.

### API Design for Performance: Let Callers Reuse Buffers

APIs that accept caller-provided buffers instead of allocating internally are a hallmark of expert Go design. Compare:

```go
// Allocates on every call — caller has no control.
func Encode(v any) ([]byte, error)

// Caller provides the buffer — zero allocation if caller reuses it.
func Encode(dst []byte, v any) ([]byte, error)
```

The second form, where `dst` is pre-allocated and `Encode` appends into it (returning the possibly-grown slice), lets callers participate in allocation strategy. The standard library uses this pattern pervasively (`json.Encoder`, `strconv.AppendInt`, `fmt.Appendf`).

Apply it to any function that sits on a hot path and produces a variable-length result.

### Deciding Between Channels and Mutexes at Scale

L7 introduced the channel-vs-mutex decision at the pattern level. At the architectural level, the rule is:

- **Channels** for passing ownership of data between goroutines — one goroutine produces, another consumes, and the channel is the handoff point. This eliminates the shared-state problem by design.
- **Mutexes** for protecting shared state that multiple goroutines must read and write — a cache, a registry, a connection pool. Use `sync.RWMutex` when reads vastly outnumber writes.

At scale, the mutex path can become a bottleneck as the number of goroutines grows. Profiling with a mutex profile reveals this. The standard solutions are sharding (divide the protected state into N independent shards, each with its own mutex, and hash the key to select a shard) or moving to a lock-free data structure (rarely needed, always complex, profile before going there).

### Reading the Runtime: Useful Signals

The `runtime` and `runtime/debug` packages expose real-time metrics you can wire into your observability stack:

```go
var ms runtime.MemStats
runtime.ReadMemStats(&ms)
fmt.Printf("HeapAlloc: %d bytes\n", ms.HeapAlloc)
fmt.Printf("NumGC:     %d\n", ms.NumGC)
fmt.Printf("PauseTotalNs: %d\n", ms.PauseTotalNs)
```

Key fields:
- `HeapAlloc` — currently live heap bytes.
- `HeapSys` — bytes obtained from the OS.
- `NumGC` — total GC cycles since program start.
- `PauseTotalNs` — total wall time spent in GC STW pauses.
- `NextGC` — target heap size that will trigger the next GC cycle.

In production, expose these as metrics (Prometheus gauges are natural). A sudden spike in `NumGC` or `PauseTotalNs` is a leading indicator that an upstream load change is stressing your allocators — visible before latency percentiles degrade.

---

## Pitfalls

### Pitfall 1: Optimizing Without a Benchmark

**Symptom:** You make a change that "clearly" reduces allocations, ship it, and then a later profiling session shows no meaningful difference.

**Fix:** Write the benchmark before you write the optimization. If you cannot benchmark it, you cannot prove it helped.

### Pitfall 2: Running `-count=1` and Declaring Victory

**Symptom:** `before.txt` shows 1200 ns/op, `after.txt` shows 980 ns/op — that is an 18% improvement! Ship it.

**Fix:** Single-run benchmark numbers include scheduler jitter, CPU frequency scaling, and thermal throttling noise. Run with `-count=10` (or more) and use `benchstat`. A p-value above 0.05 means you measured noise.

### Pitfall 3: Fixing the Wrong Hotspot

**Symptom:** You spend a day optimizing a function that looked slow in code review. The benchmark improves by 1%.

**Fix:** Always profile first. Look at the widest bar in the flame graph, not the function you are most familiar with. The real hotspot is often in plumbing you wrote six months ago and forgot about.

### Pitfall 4: Misusing `sync.Pool`

**Symptom:** You pool objects to reduce allocations, but the pool is being drained every GC cycle, so you actually make more allocations than before because `New` runs frequently.

**Fix:** `sync.Pool` is designed for objects with a short, bursty usage pattern (e.g., per-request buffers in a web server). It is not a persistent cache. If you need the object to survive GC pressure, maintain your own free-list (often a buffered channel: `make(chan *T, maxIdle)`). Also: always profile pool hit rates before and after — the speedup must be measurable.

### Pitfall 5: Boxing on the Hot Path

**Symptom:** A function that accepts `interface{}` or `any` shows up heavily in the heap profile.

**Fix:** Use concrete types or generics on hot paths. Reserve `interface{}` for configuration structs and generic middleware where performance is not critical.

### Pitfall 6: Ignoring the Execution Trace

**Symptom:** CPU and heap profiles look flat — no obvious hotspot — but the system has high tail latency.

**Fix:** Collect an execution trace (`-trace=trace.out`). GC assist pauses (where goroutines are forced to do mark work because allocation is outpacing the concurrent marker) and scheduler preemption delays appear clearly in the trace's goroutine view. They are invisible in sampling-based CPU profiles.

### Pitfall 7: Over-Sharding Mutexes

**Symptom:** You shard a map into 256 buckets to reduce contention. The mutex profile shows near-zero contention even before sharding. Performance does not improve; code complexity doubles.

**Fix:** Profile the mutex contention first. If the mutex profile shows the lock is not contended, it is not the bottleneck. Sharding adds complexity for no gain.

### Pitfall 8: Wide Public API That Locks You Out of Optimization

**Symptom:** You want to switch an internal data structure to reduce allocations, but you cannot because five external packages depend on the current struct layout.

**Fix:** Use `internal` packages aggressively. Expose only the minimal interface you are confident in. You can always promote something from `internal` to public; you can never un-publish a public API without a major version bump.

---

## Terms Used

**escape analysis** — The compiler pass that determines whether a variable's lifetime can be bounded to its enclosing function's stack frame, or whether it must be promoted to the heap.

**heap allocation** — Placing an object in the garbage-collected memory region, managed by the runtime.

**stack allocation** — Placing an object in the current goroutine's stack frame; reclaimed automatically when the function returns, at zero GC cost.

**pprof** — Go's built-in profiling infrastructure. Supports CPU, heap, block, mutex, goroutine, and thread-creation profiles. Accessed via `go tool pprof`.

**flame graph** — A visualization of profiling data where the x-axis is the share of time (or allocations) spent in each call stack, and the y-axis is call depth. Width equals cost.

**testing.B** — The benchmark type in Go's `testing` package. The harness sets `b.N` automatically to produce stable samples.

**benchstat** — The standard tool for computing statistical comparisons between two sets of benchmark runs. Produces confidence intervals and p-values.

**GOGC** — Environment variable controlling the GC target ratio. Default 100 means "run GC when live heap has doubled since last collection."

**GOMEMLIMIT** — Environment variable (recent Go versions) capping total memory the runtime may use, giving the GC a second trigger mechanism.

**sync.Pool** — A cache of reusable objects, drainable by the GC. Used to amortize allocation cost for short-lived, frequently created objects.

**inlining** — The compiler optimization that replaces a function call with the function's body at the call site, eliminating call overhead and enabling further optimizations. Inhibited by interface dispatch and overly large functions.

**mutex profile** — A pprof profile that records goroutine wait time acquiring `sync.Mutex` locks, used to diagnose contention.

**block profile** — A pprof profile that records goroutine blocking time on any synchronization primitive (channels, mutexes, `select`).

**execution trace** — A fine-grained event log collected by the Go runtime showing goroutine scheduling, GC phases, syscalls, and user annotations. Accessed via `go tool trace`.

**GC assist** — A mechanism where goroutines that are allocating faster than the concurrent marker can mark are forced to do mark work themselves, causing latency spikes visible only in execution traces.

**sharding** — Dividing a shared data structure into N independent partitions, each with its own lock, to reduce mutex contention as parallelism scales.

**internal package** — A Go package in a directory named `internal`, importable only by code within the parent directory tree. Used to enforce encapsulation without exporting symbols publicly.

---

## Going Deeper

You have now completed the full ten-rung ladder. The skills that will compound fastest from here:

- **`runtime/trace` mastery** — execution traces expose scheduler and GC behavior invisible to sampling profilers. The official documentation and the excellent `go-perfbook` repository (github.com/dgryski/go-perfbook) are the best references. Verify current docs at pkg.go.dev.

- **`unsafe` and memory layout** — when you need zero-allocation serialization or cache-line-aligned data structures, `unsafe.Sizeof`, `unsafe.Offsetof`, and manual memory layout become relevant. Read the `unsafe` package documentation carefully and measure every use.

- **The Go memory model (formal specification)** — you covered the conceptual model in L8. The formal spec at go.dev/ref/mem defines the exact happens-before rules. Re-reading it after profiling real races locks in the intuition permanently.

- **`net/http` and gRPC performance patterns** — serving high-throughput HTTP in Go has a well-documented set of patterns (connection pooling, `http.Server` tuning, avoiding `http.DefaultTransport`). Profile a real server before tuning — the defaults are well-chosen for most workloads.

- **`go-perfbook`** — Damian Gryski's living document of Go performance patterns. Regularly updated. Cross-reference every tip you read there with your own benchmarks.

- **Large-scale Go architecture** — the Go team's blog posts on the Go module graph, the design of `cmd/go` itself, and CockroachDB's engineering blog are excellent case studies in how real large Go systems are structured and evolved.

You have covered the language from zero values to escape analysis, from your first goroutine to the memory model, from basic interfaces to generics, and now from intuition-driven coding to evidence-based performance engineering. The loop — measure, profile, fix, measure — never ends. What changes at the master level is that you trust the data completely and your intuition only as a starting hypothesis.
