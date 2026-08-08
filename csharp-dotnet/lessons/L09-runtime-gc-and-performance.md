# L09 — The Runtime, GC, and Performance
> **Stop guessing, start measuring**: The deliverable is a benchmarked, allocation-reduced hot path with numbers that prove the improvement.

**Tier:** Expert  ·  **Lesson handle:** Find an allocation-heavy hot path, benchmark it, cut allocations via Span/pooling/struct choices, and show the GC-pressure and throughput improvement with numbers from a repeatable benchmark — not a stopwatch hunch.

---

## Intuition

Imagine a restaurant kitchen during dinner rush. Every time a chef needs a cutting board, they go to a warehouse across the street, check one out, use it, and return it. The meal gets made — eventually — but the trips to the warehouse are invisible work that eats into throughput. The Garbage Collector is the janitor who retrieves the abandoned boards, but the trips still happened, and during the cleanup run every chef stops moving.

The .NET managed heap works exactly like this. Your code creates objects, the runtime allocates space for them on the heap, and at some point — always at an inconvenient moment — the GC pauses all threads to figure out which boards are abandoned and compact the rest. The more objects you create, the more frequent and longer those pauses are.

The key insight of this lesson: **most hot-path allocations are unnecessary**. The data was already sitting in memory somewhere — in a buffer, a string, an array. You just needed a *window* into it, not a fresh copy. `Span<T>` is that window. Object pools are pre-borrowed boards you never have to return to the warehouse. Value types live on the stack and disappear for free when a method returns.

When you can name what is allocating and why, you can fix it. When you can measure the before and after, you know the fix was worth making.

---

## What's Actually Happening

### The Generational GC

The .NET GC divides the managed heap into **generations**:

- **Gen 0** is the nursery — small, collected frequently. Most short-lived objects are born and die here. A Gen 0 collection is fast (sub-millisecond on a healthy workload).
- **Gen 1** is a buffer between Gen 0 and Gen 2. Objects that survived one Gen 0 collection get promoted here.
- **Gen 2** holds long-lived objects. A Gen 2 collection is a **full GC** — it scans the entire heap and can pause for tens of milliseconds in an allocation-heavy program.
- **The Large Object Heap (LOH)** holds objects over ~85 KB (verify current threshold in docs). LOH is always collected with Gen 2 and historically was not compacted (it is now optionally compactable but defaults to free-listing). LOH fragmentation is a real production concern.

The GC promotes an object if it is still alive at collection time. If your method allocates a `List<string>` as a local variable but the request lives long enough to survive a Gen 0 sweep, that list gets promoted to Gen 1. If the request lives longer still — or you cache results incorrectly — it lands in Gen 2. Now it only gets freed during a full GC.

```mermaid
stateDiagram-v2
    [*] --> Gen0: object allocated
    Gen0 --> Gen0: collected (dies, common case)
    Gen0 --> Gen1: survives Gen0 collection
    Gen1 --> Gen1: collected (dies)
    Gen1 --> Gen2: survives again
    Gen2 --> [*]: freed only by full GC
```
*Most objects die in Gen 0 for free; only long-lived survivors pay the cost of promotion.*

**Allocation pressure** is the rate at which new memory is handed out. High allocation pressure causes frequent Gen 0 collections, which promote survivors more often, which fill Gen 1 and eventually Gen 2, which trigger full GCs. The chain reaction is why "just allocate less" is the universal first fix.

```mermaid
flowchart TD
    A["High allocation rate"] --> B["Frequent Gen 0 collections"]
    B --> C["More survivors promoted per sweep"]
    C --> D["Gen 1 fills up"]
    D --> E["Gen 2 fills up"]
    E --> F["Full GC triggered<br/>(tens of ms pause)"]
```
*"Just allocate less" works because every link in this chain reaction starts with the allocation rate.*

### Stack vs. Heap

Value types (structs, primitives, `Span<T>`) allocated as local variables live on the **thread stack**, not the heap. They are not tracked by the GC at all. When the method returns, the stack frame pops and that memory is instantly reclaimed — no GC involvement, zero overhead.

Reference types (`class`, arrays, `string`) always live on the heap. Every `new SomeClass()` is a heap allocation that the GC must eventually collect.

The boundary gets subtle:
- A `struct` field inside a `class` lives on the heap (it's part of the class object's memory).
- A value type boxed into `object` or an interface lives on the heap as a separate allocation.
- A `Span<T>` is a ref struct — it is stack-only by design and cannot escape to the heap.

### Boxing

Boxing converts a value type into a heap-allocated `object`. It is invisible in source code and ruinously easy to trigger:

```csharp
int x = 42;
object boxed = x;           // allocation
Console.WriteLine(x);       // also boxes — WriteLine takes object
string.Format("{0}", x);    // boxes x
```

In a tight loop processing millions of records, boxing a struct or enum repeatedly causes a proportional number of heap allocations. The fix is to use generic overloads (`Console.WriteLine(x)` alone is fine; the variadic `string.Format` and older logging APIs are traps), avoid non-generic collections, and prefer `Span<T>` / `stackalloc` for short-lived buffers.

### Span\<T\> and Memory\<T\>

`Span<T>` is a view over contiguous memory — it can point at a stack-allocated array, a heap array, or a slice of unmanaged memory, all with the same interface and no copying:

```csharp
// All three are zero-copy views:
Span<byte> fromArray  = new byte[256];
Span<byte> fromStack  = stackalloc byte[256];
Span<byte> fromSlice  = existingArray.AsSpan(offset, length);
```

Because `Span<T>` is a ref struct, the compiler enforces that it cannot be stored on the heap, passed as a field of a class, or be used in `async` methods (async state machines are heap-allocated). Where you need a heap-safe version, use `Memory<T>` — it wraps the same idea but is a regular struct that can cross async boundaries.

The practical benefit: instead of `string.Substring()` (which allocates a new string), you call `AsSpan()` and slice — zero bytes allocated.

### Object Pooling

`System.Buffers.ArrayPool<T>` is the standard pooling primitive. Instead of allocating a `byte[]` for every request, you rent one from the pool and return it when done:

```csharp
var pool = ArrayPool<byte>.Shared;
byte[] buffer = pool.Rent(minLength: 4096);
try
{
    // use buffer
}
finally
{
    pool.Return(buffer, clearArray: false);
}
```

`Microsoft.Extensions.ObjectPool` generalizes this to arbitrary objects. Both are built-in; reach for them before writing your own.

### The Thread Pool and Async Under Load

The CLR thread pool maintains a set of worker threads. When you `await` a `Task`, the current thread is returned to the pool while the async operation is in flight. When the operation completes, a thread pool thread picks up the continuation.

**Thread pool starvation** is a production failure mode: if synchronous blocking code (`Task.Result`, `Thread.Sleep`, blocking I/O) occupies all pool threads, async continuations queue up and latency spikes. The symptom is high CPU idle combined with queued work — the threads are blocked, not busy.

The thread pool uses a **hill-climbing algorithm** to size itself. It injects threads slowly until throughput stops improving, then backs off. If starvation occurs, the pool will eventually inject more threads, but the recovery is slow (seconds, not milliseconds). The fix is always to write truly async I/O paths and never block synchronously in pool threads.

```mermaid
sequenceDiagram
    participant Req as Incoming request
    participant Pool as Thread pool
    participant Sync as Blocking call (.Result / Thread.Sleep)
    participant Async as Async continuation

    Req->>Pool: needs a thread
    Pool->>Sync: thread picks up sync-over-async code
    Sync-->>Pool: thread held hostage until call returns
    Async->>Pool: continuation ready, needs a thread
    Pool--xAsync: no threads available, queued
    Note over Pool: hill-climbing injects threads slowly,<br/>recovery takes seconds not milliseconds
```
*CPU looks idle because the threads are blocked, not busy — the queue is the tell.*

### BenchmarkDotNet

`BenchmarkDotNet` is the standard .NET benchmarking library. It handles:
- Warmup runs so JIT compilation is not measured
- Statistical reporting (mean, standard deviation, confidence intervals)
- Memory diagnostics via the `[MemoryDiagnoser]` attribute (reports allocated bytes and GC counts per operation)
- Baseline comparison with `[Benchmark(Baseline = true)]`

A stopwatch measurement in a tight loop — even with warmup — is almost never reproducible. BenchmarkDotNet isolates the benchmark process, runs many iterations, and produces numbers you can commit alongside code.

---

## The Workflow (Copy This)

**Goal:** Take an allocation-heavy hot path, benchmark it, apply targeted fixes (Span, pooling, struct), re-benchmark, and report the delta.

### Step 1 — Identify the hot path

Pick code that runs frequently: per-request processing, data parsing, serialization, string manipulation in a loop. Gut feeling is okay for selection; measurement is required for everything after.

### Step 2 — Add BenchmarkDotNet

```
dotnet add package BenchmarkDotNet
```

Create a dedicated benchmark project (a console app). Never run benchmarks in your main app's project — build configuration, logging, and middleware startup all interfere.

### Step 3 — Write the baseline benchmark

```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

[MemoryDiagnoser]
public class CsvParseBenchmarks
{
    private string[] _lines = null!;

    [GlobalSetup]
    public void Setup()
    {
        // Build 10 000 realistic CSV rows
        _lines = Enumerable.Range(0, 10_000)
            .Select(i => $"{i},Alice,{i * 1.5m:F2}")
            .ToArray();
    }

    [Benchmark(Baseline = true)]
    public long ParseBaseline()
    {
        long sum = 0;
        foreach (var line in _lines)
        {
            var parts = line.Split(',');          // allocates string[]
            sum += long.Parse(parts[0]);          // allocates substring implicitly via Split
        }
        return sum;
    }
}

// Program.cs
BenchmarkRunner.Run<CsvParseBenchmarks>();
```

Run in **Release mode**:

```
dotnet run -c Release
```

Note the `Allocated` column — that is bytes allocated per single call to the benchmark method.

### Step 4 — Apply the Span fix

```csharp
[Benchmark]
public long ParseSpan()
{
    long sum = 0;
    foreach (var line in _lines)
    {
        ReadOnlySpan<char> span = line.AsSpan();

        int comma = span.IndexOf(',');
        ReadOnlySpan<char> idPart = span[..comma];   // zero-copy slice

        sum += long.Parse(idPart);                   // parses directly from span
    }
    return sum;
}
```

`line.AsSpan()` is free — no copy. The slice `span[..comma]` is a struct with a pointer and length — no allocation. `long.Parse(ReadOnlySpan<char>)` accepts the span directly. The `string[]` from `Split` is gone; allocation drops to zero (or near-zero, depending on your setup).

### Step 5 — Apply pooling if you need buffers

If the operation requires a scratch buffer (e.g., building a formatted output before writing it out):

```csharp
[Benchmark]
public int FormatWithPool()
{
    var pool = ArrayPool<char>.Shared;
    char[] buffer = pool.Rent(256);
    try
    {
        // write into buffer[0..n]
        int written = BuildOutput(buffer);
        return written;
    }
    finally
    {
        pool.Return(buffer);
    }
}
```

### Step 6 — Consider struct for small, short-lived data

If a tiny data container is created millions of times and discarded within the same logical operation, turning it from a class to a struct eliminates the heap allocation:

```csharp
// Before: heap allocation per row
public class ParsedRow { public long Id; public decimal Amount; }

// After: stack-allocated, zero GC pressure
public readonly struct ParsedRow { public readonly long Id; public readonly decimal Amount; }
```

Caveats apply (see Pitfalls). Only reach for struct when the data is genuinely small and the lifetime is short.

### Step 7 — Re-run and compare

BenchmarkDotNet's output table shows all benchmarks side-by-side with ratio and allocation columns. Read these:

- **Mean** — average time per operation
- **Allocated** — bytes allocated per operation (from `[MemoryDiagnoser]`)
- **Gen0 / Gen1 / Gen2** — GC collections triggered per 1000 operations (shown when using `[MemoryDiagnoser]`)
- **Ratio** — relative to `Baseline = true`

A result like `Allocated: 0 B` means your optimized path allocates nothing the GC needs to track. That is the goal for a hot inner loop.

### Step 8 — Interpret and decide

Not every allocation reduction is worth the code complexity. Ask:
1. Is this code on a path called thousands of times per second? If not, leave it alone.
2. Does the benchmark show meaningful improvement (10%+ throughput gain, or significant allocation reduction)?
3. Does the optimized code remain readable and testable?

If yes to all three, ship it. Document the BenchmarkDotNet numbers in a comment or PR description.

---

## Produce the Artifact

Below is the complete benchmark class you fill in and run. The exercise is to get the `ParseSpan` benchmark to show `Allocated: 0 B` and a measurable throughput improvement over `ParseBaseline`.

### Project layout

```
/PerfLab
  PerfLab.Benchmarks/
    CsvParseBenchmarks.cs
    Program.cs
    PerfLab.Benchmarks.csproj
```

### PerfLab.Benchmarks.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>false</AllowUnsafeBlocks>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="BenchmarkDotNet" Version="*" />
  </ItemGroup>
</Project>
```

(Pin `Version` to a specific release in production; `*` is fine for experimentation.)

### CsvParseBenchmarks.cs

```csharp
using BenchmarkDotNet.Attributes;

[MemoryDiagnoser]
public class CsvParseBenchmarks
{
    // --- Data setup ---
    private string[] _lines = null!;
    private const int RowCount = 10_000;

    [GlobalSetup]
    public void Setup()
    {
        _lines = Enumerable.Range(0, RowCount)
            .Select(i => $"{i},Alice Smith,{i * 1.5m:F2}")
            .ToArray();
    }

    // --- Baseline: allocates on every row ---
    [Benchmark(Baseline = true)]
    public long ParseBaseline()
    {
        long sum = 0;
        foreach (var line in _lines)
        {
            var parts = line.Split(',');
            sum += long.Parse(parts[0]);
        }
        return sum;
    }

    // --- Optimized: zero allocation inner loop ---
    [Benchmark]
    public long ParseSpan()
    {
        long sum = 0;
        foreach (var line in _lines)
        {
            ReadOnlySpan<char> span = line.AsSpan();
            int comma = span.IndexOf(',');
            sum += long.Parse(span[..comma]);
        }
        return sum;
    }

    // --- Bonus: shows pooled buffer pattern ---
    [Benchmark]
    public int FormatWithPool()
    {
        var pool = System.Buffers.ArrayPool<char>.Shared;
        int totalWritten = 0;
        foreach (var line in _lines)
        {
            char[] buf = pool.Rent(line.Length + 8);
            try
            {
                // Simulate a simple transformation: uppercase first field
                ReadOnlySpan<char> span = line.AsSpan();
                int comma = span.IndexOf(',');
                int written = 0;
                foreach (char c in span[..comma])
                    buf[written++] = char.ToUpperInvariant(c);
                totalWritten += written;
            }
            finally
            {
                pool.Return(buf);
            }
        }
        return totalWritten;
    }
}
```

### Program.cs

```csharp
using BenchmarkDotNet.Running;

BenchmarkRunner.Run<CsvParseBenchmarks>(args: args);
```

### Run it

```bash
dotnet run -c Release --project PerfLab.Benchmarks
```

### What to look for in the output

```
| Method        | Mean       | Ratio | Allocated |
|-------------- |-----------:|------:|----------:|
| ParseBaseline | 1,234.5 us |  1.00 |  720.00 KB|
| ParseSpan     |   412.1 us |  0.33 |       0 B |
| FormatWithPool|   530.3 us |  0.43 |       0 B |
```

(Numbers are illustrative — your machine will differ. The shape — Span much faster, zero allocation — should hold.)

**Your deliverable:** Paste the actual BenchmarkDotNet output table into your notes with a one-paragraph explanation naming:
1. What was allocating in the baseline (`string[]` from `Split`, temporary string objects).
2. Why `ParseSpan` allocates zero bytes (the span is a stack struct, the slice is a pointer + length with no heap backing).
3. What the throughput gain was and whether it matters for your use case.

---

## Pitfalls

### Pitfall 1: Benchmarking in Debug mode

**Symptom:** BenchmarkDotNet prints a warning that you are running in Debug mode, and numbers look wildly different from production behavior.

**Fix:** Always run with `dotnet run -c Release`. The JIT optimizer is disabled in Debug builds; almost no result from Debug is meaningful for performance work.

---

### Pitfall 2: Making structs too large

**Symptom:** Switching from class to struct makes things *slower*. The profiler shows excessive copying.

**Cause:** Value types are copied on every assignment and method call. A 200-byte struct passed to ten methods is copied ten times. A reference type passes a pointer (8 bytes) regardless of object size.

**Rule of thumb:** Structs work well when they are small (roughly 16 bytes or fewer — verify current guidance), immutable, and short-lived. Use `readonly struct` to let the compiler enforce immutability and enable `in` parameter optimizations. Above that size, a class is usually faster.

---

### Pitfall 3: Forgetting to return pooled arrays

**Symptom:** Memory usage climbs slowly over time; ArrayPool has no buffers available; new arrays are allocated instead of recycled.

**Fix:** Always wrap pool usage in a `try/finally`. Treat `pool.Return()` like `IDisposable.Dispose()`. Consider a `using`-style wrapper struct that returns on disposal.

---

### Pitfall 4: Using Span\<T\> across async boundaries

**Symptom:** Compiler error: "Cannot use ref struct in async method."

**Cause:** `Span<T>` is a ref struct — the compiler prohibits it from being captured in the async state machine, which is a heap object.

**Fix:** Use `Memory<T>` where you need to cross `await` points. Convert to `Span<T>` only within synchronous sections (`Memory<T>.Span` gives you a span from the memory).

---

### Pitfall 5: Optimizing the wrong thing

**Symptom:** You spend a day cutting allocations from a utility method that runs once at startup. Production latency does not change.

**Fix:** Profile first with a tool like `dotnet-trace`, Visual Studio Profiler, or `PerfView` to find the *actual* hot path. BenchmarkDotNet measures what you tell it to measure — you need to tell it the right thing. Allocation-heavy startup code is almost never a bottleneck; per-request hot loops almost always are.

---

### Pitfall 6: Blocking in async code (sync-over-async)

**Symptom:** Under load, thread pool threads are all occupied; async work queues up; latency climbs while CPU is mostly idle.

**Cause:** Some code path calls `.Result`, `.GetAwaiter().GetResult()`, or `Thread.Sleep()` inside what should be async code. This holds a thread pool thread hostage for the duration.

**Fix:** Trace the call stack to find the sync block. Async should go all the way down. If you are integrating with a legacy sync library with no async alternative, document the thread occupancy, size the thread pool accordingly, and schedule a migration.

---

### Pitfall 7: Treating GC pause elimination as the goal

**Symptom:** You zero out allocations everywhere, code becomes unreadable, and throughput barely improves because the bottleneck was actually I/O.

**Fix:** GC pauses matter on latency-sensitive paths (real-time systems, trading, game engines). For a typical web API, reducing allocations reduces GC pressure and often improves throughput measurably — but the return diminishes fast. Measure the actual impact on p99 latency, not just benchmark throughput, before treating GC elimination as a hard requirement. Keep the code reviewable.

---

## Terms Used

**Allocation pressure**
The rate at which the managed heap is asked to provide new memory. High pressure leads to frequent GC collections.

**Boxing**
The implicit conversion of a value type to a heap-allocated `object`. Creates a separate heap object and triggers GC pressure in tight loops.

**Gen 0 / Gen 1 / Gen 2**
The three generational zones of the managed heap. Gen 0 is collected frequently (fast); Gen 2 is collected rarely (slow full GC). Objects are promoted when they survive a collection.

**Large Object Heap (LOH)**
A separate region for objects above approximately 85 KB. Collected with Gen 2; historically not compacted; susceptible to fragmentation.

**Span\<T\>**
A stack-only ref struct representing a contiguous slice of memory (heap array, stack buffer, or native memory). Zero allocation, zero copy. Cannot cross async boundaries.

**Memory\<T\>**
A heap-safe wrapper around contiguous memory. Slower than `Span<T>` but can be stored as a field or used across `await` points.

**ref struct**
A C# struct type that can only live on the stack. `Span<T>` and `ReadOnlySpan<T>` are ref structs. The compiler prevents them from being boxed, captured in lambdas, or stored in async state machines.

**ArrayPool\<T\>**
A thread-safe pool of reusable arrays. `ArrayPool<T>.Shared` is the built-in instance. Rent, use, return — avoids repeated heap allocation of temporary buffers.

**BenchmarkDotNet**
The standard .NET microbenchmark library. Handles JIT warmup, statistical reporting, and memory diagnostics. Always run in Release mode.

**MemoryDiagnoser**
A BenchmarkDotNet attribute that adds `Allocated`, `Gen0`, `Gen1`, and `Gen2` columns to the output, showing bytes allocated and GC collections per benchmark operation.

**Thread pool starvation**
A condition where all thread pool threads are blocked (typically by sync-over-async code), causing async work to queue and latency to spike despite low CPU utilization.

**Full GC (Gen 2 collection)**
A GC cycle that scans the entire heap. Can pause all managed threads for tens of milliseconds or more on allocation-heavy programs. Triggered when Gen 2 fills.

**Hill-climbing algorithm**
The thread pool's strategy for self-sizing: it gradually adds threads and measures throughput, injecting more only when it helps. Recovery from starvation is slow by design.

**stackalloc**
A C# keyword that allocates a buffer directly on the current stack frame. Zero GC involvement. Used with `Span<T>`: `Span<byte> buf = stackalloc byte[256];`. Safe for small, bounded sizes.

**readonly struct**
A struct where the compiler guarantees no field is mutated after construction. Enables `in` parameter passing (avoids defensive copy) and helps the JIT optimize.

**Value type / Reference type**
Value types (`struct`, `int`, `bool`) are copied on assignment and can live on the stack. Reference types (`class`, `string`, arrays) always live on the heap and are accessed via pointer.

---

## Going Deeper

**Measure before the next rung.** The single most valuable follow-on is running `dotnet-trace` or `PerfView` against a real running application and reading the allocation flamegraph. BenchmarkDotNet tells you what you configure it to measure; a production trace tells you what is *actually* hot.

**Topics to study next:**

- **`System.IO.Pipelines`** — the allocation-free I/O abstraction built on `Memory<T>`. Used inside ASP.NET Core's Kestrel. Essential for writing high-throughput network code.
- **`stackalloc` and unsafe code** — for fixed-size scratch buffers that absolutely cannot touch the heap. Read the safety rules carefully before using unsafe.
- **`Unsafe` and `MemoryMarshal`** — lower-level span manipulation for reinterpret casts and interop with native memory.
- **Native AOT** — compiling .NET to a native binary with no JIT and a minimal GC. Changes many of the tradeoffs in this lesson entirely; worth understanding as .NET's deployment story evolves.
- **`GC.Collect()` and `GC.TryStartNoGCRegion()`** — advanced GC control for latency-critical sections. Use sparingly and with a full understanding of what you are suppressing.
- **`dotnet-counters` and `dotnet-trace`** — the CLI diagnostic tools for live GC metrics. Get comfortable with `dotnet-counters monitor` before you need them in production.

**Bridge to L10:** Everything in this lesson — benchmarked tradeoffs, defensible defaults, explicit rationale — is what you will encode in L10's Architecture Decision Record. The next rung is not about learning new mechanics; it is about making the mechanics of the entire ladder into *team-level decisions* that other engineers can understand, question, and build behind. The numbers from your benchmark are exactly the kind of evidence an ADR should cite.
