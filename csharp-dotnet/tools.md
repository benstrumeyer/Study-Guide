# C# / .NET: Tools

> The staff engineer's instrument panel for ASP.NET Core, EF Core, LINQ, and the runtime underneath them — what each instrument answers, how to actually wield it, and what it can never tell you.

Most .NET developers know these tools as tutorial steps: "run `dotnet-trace` to get a trace." A staff engineer knows them as a panel of gauges, each answering a *different question*, and knows which gauge to trust when the plane is shaking. This guide is about the difference between *having* the tools installed and *reaching for the right one first*. It maps onto the [concepts ladder](./concepts.md) — the async traps of Rung 3, the query cliffs of Rung 8, the GC pressure of Rung 9 — because every rung has an instrument that makes its failures visible.

The cardinal rule that runs through everything below: **in .NET, your intuition about where time and memory go is wrong often enough that measurement is non-negotiable.** The tools exist to replace guessing.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `dotnet` CLI (`build`/`run`/`test`/`publish`) | "Does it compile, restore, and run the way the build server sees it?" | The build loop of Rung 1; reproducing "works on my machine" |
| Roslyn analyzers + nullable warnings | "Where is my code wrong *before it runs*?" | Rung 2 idioms; driving the null-state warning count to zero |
| `dotnet-counters` | "What are the live vitals — CPU, GC, thread pool, request rate — right now?" | First glance at a struggling process; is it CPU, allocation, or blocked threads? |
| `dotnet-trace` | "Where is the wall-clock and CPU time actually going?" | Latency you can't explain; hot paths; async stalls |
| `dotnet-dump` / SOS | "What is the process doing at this frozen instant?" | Hangs, deadlocks, "stuck at 100% and not responding" |
| `dotnet-gcdump` | "What is on the managed heap and who is holding it?" | Suspected leak; memory that climbs and never falls |
| BenchmarkDotNet | "Is version B *actually* faster than version A, with numbers I can defend?" | Rung 9 optimization; any "I think this is faster" claim |
| EF Core query logging / `ToQueryString()` | "What SQL did my LINQ actually become, and how many round trips?" | Rung 7-8; every data-access path before it ships |
| SQL Server execution plans / `SET STATISTICS IO` | "Why is the SQL the ORM generated slow *at the database*?" | Slow queries after you've confirmed the SQL itself is the problem |
| Structured logging + OpenTelemetry (traces) | "What happened across the whole request, in order, in production?" | Prod-only failures; anything you can't reproduce locally |
| Application-level health/metrics endpoints | "Is the service healthy, and along which dimension is it degrading?" | Continuous production awareness; alerting |

---

## Core tools, deeply

### The `dotnet` CLI — the build loop as ground truth

**What it is:** the SDK's command-line surface over MSBuild — `restore`, `build`, `test`, `run`, `publish`, `new`. It is the same engine your IDE drives and, crucially, the same one your CI server drives.

**How a staff engineer actually uses it:** not to "run the app" — the IDE does that fine — but as the *arbiter of truth when the IDE and CI disagree*. When a build is green in Visual Studio but red in the pipeline, you drop to the CLI and reproduce the pipeline's exact invocation, because the IDE quietly restores packages, picks a configuration, and caches build outputs in ways the CLI does not. You run a clean build from a clean checkout to expose the assumptions your local environment was hiding. You treat the `.csproj` and its `<TargetFramework>` as the real description of the build (Rung 1), and when a dependency resolves to an unexpected version you reason about it through restore, not through the IDE's package UI.

**One power move:** when "works on my machine" strikes, reproduce the CI environment by building from a *fresh clone in a separate directory* with an explicit configuration, so nothing from your working tree — stale build outputs, uncommitted files, cached restores — can mask the failure. The bug is almost always something your normal workspace was silently providing.

**Blind spot:** it tells you whether code *compiles and its tests pass* — nothing about runtime behavior, performance, or how it acts under real load. A green build is a necessary condition and a weak one.

### Roslyn analyzers and nullable reference types — shifting failure left

**What it is:** compile-time static analysis. The nullable-reference-type null-state flow analysis (Rung 2), the built-in framework analyzers, and any analyzer packages you add all run *as you type and as you build*, emitting warnings for defects the compiler can prove.

**How a staff engineer actually uses it:** as a *ratchet*, not a suggestion box. You enable nullable annotations project-wide and treat the resulting warnings as a backlog to be driven to zero *deliberately* — fixing the API boundary so nullability is expressed in the type, never reaching for a suppression to make the squiggle disappear. A suppression is a lie told to the next reader. On a mature codebase you promote the warnings that matter to build-breaking errors, so the ratchet can't slip backward. The staff move is recognizing that every warning fixed at compile time is a `NullReferenceException` that never pages someone at 3 a.m.

**One power move:** when adopting nullability on a large existing codebase, don't boil the ocean — enable it file-by-file or project-by-project and let each newly-annotated boundary force the null-reasoning at exactly the seam where callers meet callees, so the annotations accrete where they carry the most information.

**Blind spot:** it only sees what it can prove statically. It cannot reason about nullability that crosses a serialization boundary, a reflection call, or an external library that isn't annotated — and it says nothing about logic being *correct*, only about it being *well-typed*.

### `dotnet-counters` — the vitals monitor

**What it is:** a live, low-overhead readout of the runtime's built-in performance counters — CPU usage, allocation rate, GC counts and pause time, heap size, thread-pool queue length, exception rate, and (for ASP.NET Core) request rate and in-flight requests.

**How a staff engineer actually uses it:** as the *first* instrument on a sick process, because it's cheap enough to attach to production and it answers the branching question that determines everything downstream — *what kind of sick is this?* A climbing allocation rate and frequent Gen0/Gen1 collections point at Rung 9 GC pressure. A growing thread-pool queue with low CPU points at blocked threads — the sync-over-async trap of Rung 3, threads parked on `.Result` while work piles up behind them. High CPU with a flat request rate points at a hot computational path. You read the counters first precisely so you don't waste a heavyweight trace answering a question a lightweight gauge already settled.

**One power move:** watch the thread-pool queue-length counter under load. A steadily growing queue while CPU sits idle is the unmistakable signature of thread-pool starvation from blocking calls — no trace required to know where to look next.

**Blind spot:** it tells you *that* a dimension is bad and roughly how bad, never *where in your code* it originates. It's a symptom gauge, not a diagnosis.

### `dotnet-trace` — where the time goes

**What it is:** an in-process sampling and event tracer built on EventPipe. It captures CPU samples and rich runtime events (GC, JIT, thread-pool, HTTP, EF Core) without a debugger and without stopping the process, producing a trace you open in a UI (PerfView, Visual Studio, or the Speedscope viewer).

**How a staff engineer actually uses it:** to turn "requests are slow and I don't know why" into a ranked call tree. But the subtle skill is knowing that a *CPU* trace lies about async latency — when a request is slow because it's `await`ing I/O, no thread is burning CPU, so the expensive wait is invisible in a pure sample profile. You reach for the runtime *events* (the async and HTTP events) to see wall-clock waits, and reserve CPU sampling for genuinely compute-bound paths. Matching the trace mode to the *kind* of slowness — from Rung 3 — is the whole game.

**One power move:** capture a trace on a running production instance without redeploying or restarting it, then diff the hot paths against a healthy baseline you captured earlier (see *Setup that pays rent*). The delta is worth ten times the absolute numbers.

**Blind spot:** sampling can miss short, frequent calls that never happen to land on a sample tick, and it shows you *where* time is spent, not *why that path was taken*. It won't tell you that the reason a method is hot is an N+1 query upstream — for that you need the EF Core layer.

### `dotnet-dump` and SOS — the frozen snapshot

**What it is:** a process-dump capture-and-analyze tool. `dotnet-dump` grabs a full memory image; its SOS analysis commands then let you inspect managed threads, their stacks, held locks, and the heap *at the instant of capture*.

**How a staff engineer actually uses it:** on **hangs and deadlocks**, which are the one failure class where live tracing tells you nothing — nothing is *moving* to trace. You capture a dump of the wedged process and walk the managed thread stacks looking for the classic Rung 3 deadlock: threads blocked in `.Result`/`.Wait()` waiting on a continuation that can never run because the context they need is occupied by *them*. You look for many threads converged on the same lock, or a thread pool fully consumed by blocked work.

**One power move:** on a deadlocked ASP.NET Core app, capture the dump and enumerate the managed thread stacks — a wall of threads all parked inside synchronous waits over async calls is the fingerprint, and it points you straight at the sync-over-async offender rather than at the innocent code that merely happened to run last.

**Blind spot:** a dump is a single still frame. It shows the state at capture time with no history of how it got there — no sequence, no rates, no trend. For anything about *change over time* you need counters or a trace.

### `dotnet-gcdump` — who is holding the memory

**What it is:** a lightweight capture of the *managed heap graph* — every live object and the reference chains keeping it alive — much smaller than a full dump because it omits the rest of process memory.

**How a staff engineer actually uses it:** on the leak signature — memory that climbs across requests and never returns after collection. You capture two gcdumps separated by time or load and compare object counts by type; the type whose instance count grows without bound is your leak, and the retention path shows *who* is rooting it. In .NET, "leaks" are almost never unmanaged — they're unintentional retention: a static collection that only grows, event handlers never unsubscribed, a captured closure holding a large graph, or (Rung 5) a captive dependency where a singleton has trapped a scoped service and everything it transitively references.

**One power move:** take the two-snapshot diff under sustained load rather than one snapshot at rest — the growing type between snapshots names the leak in seconds, whereas a single heap dump drowns you in objects that are supposed to be there.

**Blind spot:** it shows retention, not *intent*. It can prove a `List` has two million entries and what's rooting it; it cannot tell you whether that's a bug or a cache working as designed. That judgment is yours.

### BenchmarkDotNet — defensible performance numbers

**What it is:** the standard .NET micro-benchmarking harness. It runs your code through proper warmup and multiple iterations, accounts for JIT compilation and GC, and reports statistically meaningful timings plus per-operation allocations.

**How a staff engineer actually uses it:** as the *only* acceptable evidence for a "this is faster" claim (Rung 9). A stopwatch around a loop measures JIT warmup, background GC, and CPU frequency scaling as much as it measures your code; BenchmarkDotNet controls for all of it. You use it to compare two concrete implementations — the `Span`-based path against the allocating one, the struct choice against the class — and you read the *allocation column* as carefully as the time column, because on the hot paths of Rung 9 the allocation you avoid is the Gen2 collection you never pay for.

**One power move:** always report allocations alongside time. A change that's the same speed but allocates half as much is often the real win, because it removes GC pauses that your latency-percentile graph — not your average — would otherwise punish you for.

**Blind spot:** it measures *microbenchmarks in isolation*, with warm caches and no contention. It cannot tell you whether the path even matters in production, and a win in the harness can evaporate — or reverse — under real cache pressure and concurrency. Always confirm the hot path is *actually* hot (with a trace) before you optimize it, or you'll make cold code faster and ship nothing.

### EF Core query logging and `ToQueryString()` — the LINQ-to-SQL X-ray

**What it is:** EF Core's built-in ability to surface the SQL it generates — through logging configured at the context level, or by calling `ToQueryString()` on an `IQueryable` to get the SQL for a query *without executing it*.

**How a staff engineer actually uses it:** as a mandatory gate (Rung 7-8). A single innocent-looking LINQ expression can become dozens of round trips (N+1) or a cartesian explosion when it fans out over multiple `Include`s. You *look at the generated SQL for every data-access path before it ships* — not after a customer reports the timeout. `ToQueryString()` is the power tool here because it lets you inspect the SQL in a test or the debugger without hitting the database, so you can assert on query shape and catch a regression the moment someone rewrites a query into an accidental N+1.

**One power move:** write a test that captures the generated SQL for a critical read path and fails if the round-trip count or shape changes — you turn "we noticed the dashboard got slow" into a build failure on the PR that caused it.

**Blind spot:** it shows you the SQL, not the *database's* behavior. Whether that SQL is slow — a missing index, a bad plan, parameter sniffing — is a question for the database's own tools, not EF Core's.

### SQL Server execution plans — when the SQL itself is the suspect

**What it is:** the database's account of *how* it executed a query — the plan, the estimated vs. actual row counts, and the logical I/O (via `SET STATISTICS IO`). Covered in depth in the sibling [SQL Server guide](../sql-server/_index.md).

**How a staff engineer actually uses it:** only *after* EF Core logging has confirmed the generated SQL is reasonable and the round-trip count is sane. If the SQL is one clean statement and it's still slow, the problem has left .NET entirely — it's a missing index, a scan where a seek belongs, or a bad cached plan. You read the actual execution plan for the operator eating the time and the I/O statistics for the table being hammered. The staff discipline is *knowing which layer you're in*: don't tune SQL Server for a problem that's actually EF Core generating fifty queries.

**One power move:** compare estimated against actual row counts in the plan — a large divergence means the optimizer's statistics are stale and it chose a bad plan on wrong information, which is a completely different fix from adding an index.

**Blind spot:** it's blind to everything above the database. It cannot see that those fifty separate queries came from a lazy-loading N+1; each one looks locally fine.

### Structured logging and OpenTelemetry — the only witness in production

**What it is:** structured (key-value, queryable) application logs plus distributed traces that stitch a single request's journey across middleware, services, and the database into one correlated timeline. The tracing standard and its plumbing are covered in the sibling [OpenTelemetry guide](../opentelemetry/_index.md).

**How a staff engineer actually uses it:** as the primary instrument for the failures you *cannot reproduce* — the prod-only, load-dependent, once-a-day ones. Local tools require you to catch the bug in the act; telemetry is the standing witness that was already recording when it happened. You log with structure (so you can query "all failures for tenant X in the last hour") rather than string-formatting values into a message you can't filter on. You lean on the correlation/trace ID to follow one request through the whole Rung 5 pipeline and see *which* stage — middleware, handler, or the EF Core round trip — actually burned the time.

**One power move:** propagate a correlation ID from the edge through every log line and downstream call, so that when a customer reports "my request at 2:47 was slow" you can retrieve the *entire* causal chain of that one request instead of grep-guessing across unlinked logs.

**Blind spot:** you only get to see what you instrumented *before* the incident. Telemetry cannot answer a question you didn't think to record — which is exactly why the next section exists.

---

## Choosing under pressure

**"The service is slow but not down."** Start with `dotnet-counters` to classify the slowness — GC-bound, thread-pool-starved, or CPU-bound — *before* you commit to a heavyweight capture. Then, and only then: if it's I/O/async latency, a `dotnet-trace` focused on runtime events; if it smells like data access, jump straight to EF Core query logging, because a slow endpoint is an N+1 far more often than it is slow C#.

**"The service is hung / not responding."** Live tracing is useless when nothing is moving. Go directly to `dotnet-dump` and walk the managed thread stacks for the sync-over-async deadlock fingerprint (Rung 3) or a lock convoy. The still frame is exactly what you need here.

**"Memory keeps climbing."** `dotnet-counters` first to confirm it's the *managed* heap growing (and that collections aren't reclaiming it), then two `dotnet-gcdump` snapshots under load and diff them — the type that grows between snapshots is the leak, and its retention path names the culprit (a static collection, an unsubscribed handler, or a captive-dependency root from Rung 5).

**"I think my change made it faster."** No production tool — a benchmark. BenchmarkDotNet with the allocation column visible, comparing the two implementations head to head. If you can't show the numbers, you don't have a performance improvement; you have a hope.

---

## Setup that pays rent

The staff move that separates a smooth incident from a two-hour scramble: **the incident is not the time to add logging.** Everything below is instrumentation you stand up *before* you need it, so that when something breaks the witness is already on the stand.

- **Structured logging and trace correlation, wired from day one.** A correlation/trace ID propagated from the edge through the whole pipeline turns "which of ten thousand requests was the slow one" into a single query. Retrofitting this *during* an incident is how two-hour outages become six-hour ones.

- **A health/metrics surface and the runtime counters exported continuously.** Standing dashboards for allocation rate, GC pause time, thread-pool queue length, and request latency percentiles mean you *see* the thread-pool queue climbing before it becomes a hang — the difference between a graph you glance at and a page you get woken by.

- **EF Core SQL logging enabled in non-production and query-shape assertions in your test suite.** You want the N+1 to fail a PR, not a customer. Capturing generated SQL in tests (via `ToQueryString()`) makes accidental query regressions loud at review time — the cheapest possible place to catch them.

- **A captured performance baseline while the system is healthy.** A `dotnet-trace` and a `dotnet-gcdump` taken on a *good* day are worth more than any absolute number taken on a bad one, because diagnosis is fundamentally a diff. Without a baseline, every number during an incident is ambiguous — is 40% GC time normal for this service or catastrophic? The baseline is the only thing that tells you.

- **The diagnostic CLI tools installed and reachable in your production environment ahead of time.** `dotnet-counters`, `dotnet-trace`, `dotnet-dump`, and `dotnet-gcdump` attaching to a live process is only an option if they're already present. Discovering during an outage that you can't install them is a self-inflicted wound.

- **Nullable warnings and analyzers as build-breaking on the main branch.** The whole class of null and idiom defects (Rung 2) never reaches production if the ratchet is bolted into CI. This is instrumentation too — it just runs at build time instead of runtime.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when these instruments show you something is wrong
- [Concepts ladder](./concepts.md) — the ten rungs these tools illuminate
- [Profiling & benchmarking](../profiling-benchmarking/_index.md) — the measurement discipline behind BenchmarkDotNet and traces
- [SQL Server](../sql-server/_index.md) — execution plans and the database side of the EF Core cliffs
- [Backend performance](../backend-performance/_index.md) — the broader latency-and-throughput picture these tools feed
