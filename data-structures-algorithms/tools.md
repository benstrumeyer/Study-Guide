# Data Structures & Algorithms: Tools

> The instrument panel for turning "it's slow" into a measured diagnosis — how a staff engineer counts, profiles, and proves the cost before touching the structure.

This domain has an unusual property: most of the "tools" are ways of *seeing cost you cannot see by reading the code*. A nested loop looks innocent. An unindexed query reads like one clean line. The lookup-in-a-loop that quietly went O(n²) (see [L03](./lessons/L03-hash-maps-o1-lookup.md)) is invisible until the data grows past the size you tested on. So the toolbox here is split between instruments that *count in your head* (complexity reasoning) and instruments that *count in the machine* (profilers, timers, counters). The staff move is knowing which one to trust for a given claim — because your head is fast but lies about constants, and the machine is honest but only about the exact input you fed it.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Big-O reasoning by hand** | How does cost *grow* as input grows? Which line dominates at scale? | First, always — before profiling. Cheap, and it tells you where to point the expensive tools. |
| **Operation counting / instrumentation** | How *many times* does the dominant operation actually run? | When you suspect a hot path but the growth class alone doesn't prove it. Count, don't guess. |
| **A profiler (sampling or instrumenting)** | *Where* is wall-clock time actually going, right now, on real input? | When the slow path is real, reproducible, and you don't already know the dominant operation. |
| **A benchmark / timing harness** | Is version B actually faster than version A on realistic data? | When you're about to defend a structure change and need numbers, not letters. |
| **A memory profiler / allocation tracker** | What is this holding, how much, and who is churning the heap? | When the symptom is RAM, GC pauses, or "fast until it isn't" latency spikes. |
| **The debugger / REPL as a measuring stick** | What is the *actual* size and shape of the data at this point? | When your complexity math depends on an `n` you assumed instead of observed. |
| **The database query planner (EXPLAIN)** | Is this query using an index or scanning the whole table? | Any time the slow operation lives behind a query rather than in your own loop. |

## Core tools, deeply

### Big-O reasoning by hand — the instrument you carry everywhere

**What it is:** the skill from [L02](./lessons/L02-big-o-growth-story.md) applied live — reading a snippet and naming its growth class, then finding the single line that dominates at scale.

**How a staff engineer actually uses it:** not to slap `O(n log n)` on a whiteboard, but as a *targeting system for the expensive tools*. Before you attach a profiler, you form a hypothesis: "the cost is this lookup, run once per item, and I think that inner lookup is linear, so the whole thing is quadratic." That sentence tells the profiler where to look and, more importantly, tells you what a *correct* fix would look like before you measure. Profiling without a hypothesis is how people spend an afternoon optimizing the 3% that was never the problem. The tutorial teaches you to compute Big-O; the job is to use it to decide what to measure.

**One power move:** translate the growth class into *concrete numbers at the real `n`* and predict the runtime *before* you run it. "At 500 records this is fine; at 50,000 this quadratic path is 100× worse — call it minutes." Then run it. When the prediction lands, you've proven you understand the cost, not just measured it. When it *doesn't* land, you've found something Big-O hid — a huge constant, a cache effect, a hidden allocation — which is itself the discovery.

**Its blind spot:** Big-O throws away constants and lower-order terms *by design* (concepts.md is explicit: it's a growth story, not a stopwatch). It cannot tell you that the "worse" packed array beats the "better" pointer-chasing map at your actual data size, nor that an amortized-O(1) append hides a latency spike on the resize. It says nothing about memory, cache misses, or worst-versus-average. Never close a performance argument on Big-O alone.

### Operation counting — making the invisible cost visible

**What it is:** dropping a counter on the operation you suspect (increment a variable each time the inner lookup or comparison fires) and printing the total against input size.

**How a staff engineer actually uses it:** as the cheapest possible confirmation between "I think it's quadratic" and "I attached a profiler." A counter is faster to add than a profiler is to configure, it's deterministic (unlike sampling), and it survives being pasted into a bug report. When you count the dominant operation at two input sizes and the count goes up by the *square* of the input ratio, you've proven the growth class empirically — no profiler needed. This is the tool for the lookup-in-a-loop smell specifically: count the inner comparisons, watch them explode, convert to a map, count again, watch them go flat.

**One power move:** count at *two* sizes and compare ratios, not one size in isolation. Doubling the input and seeing the operation count 4× is a fingerprint of O(n²) that no single measurement gives you. It also immediately validates your fix: after the map conversion, doubling the input should roughly *double* the count, not quadruple it.

**Its blind spot:** a counter tells you *how often* something runs, never *how expensive each run is*. Ten million cheap integer comparisons and ten thousand expensive network calls can cost the same wall-clock — the counter makes the wrong one look scary. Pair frequency (counter) with per-operation cost (profiler or reasoning) or you'll optimize the loud cheap thing.

### The profiler — where the wall-clock actually goes

**What it is:** a tool that watches the program run and attributes time to functions, either by *sampling* the stack many times per second (cheap, low-distortion, statistical) or by *instrumenting* every call (exact counts, but the overhead itself distorts what you measure).

**How a staff engineer actually uses it:** to *locate* the dominant operation from [L09](./lessons/L09-diagnosing-the-hidden-structure.md) when reasoning alone hasn't pinned it — and, critically, on *representative input*, not a toy. The profile of a 100-row run and a 100,000-row run point at completely different lines, because the quadratic term only dominates at scale. A staff engineer reaches for sampling first (it perturbs the program least, so the picture is closer to production truth) and only switches to instrumenting when they need exact call counts for a specific function. They read the profile top-down by *inclusive* time to find the expensive subtree, then switch to *self* time to find the actual guilty line inside it.

**One power move:** profile the *same workload at two input sizes* and diff the profiles. The function whose share of time *grows* as input grows is your super-linear culprit; a function that's expensive but holds a constant share is just a fixed cost you can usually ignore. This turns a flat "where's the time" snapshot into the same growth story Big-O tells — but measured.

**Its blind spot:** a profiler describes *the exact run you captured* and nothing else. It's blind to the worst case you didn't trigger (the adversarial keys that collapse a hash map toward O(n)), to the cold-cache first run, and to rare latency spikes averaged away across many calls. Sampling profilers also under-count very short, very frequent functions. A clean profile is evidence about one input, not a proof about all inputs.

### The benchmark harness — proving B beats A

**What it is:** a repeatable timing setup that runs two implementations on the *same realistic data* and reports the comparison, ideally across a range of input sizes.

**How a staff engineer actually uses it:** to convert a structure choice from opinion into a defensible number for review ([L10](./lessons/L10-choosing-under-constraints.md) is entirely about defending the call). The discipline is in the *inputs*: benchmark on data shaped like production — the real size, the real key distribution, the real ratio of hits to misses — because the whole point of this domain is that the right structure depends on those. They warm up before measuring (so the JIT/cache state matches steady-state), run enough iterations to see past noise, and report a distribution or a median, never a single lucky run.

**One power move:** benchmark across a *sweep* of input sizes and plot the curve, not a single point. A single measurement can't tell an O(n) apart from an O(n log n) apart from an O(n²) — but the *shape* of the curve as `n` grows is unmistakable, and it catches the case where the "asymptotically better" structure loses at every size you actually care about because its constants are brutal.

**Its blind spot:** microbenchmarks lie about macro behavior. A structure that wins in isolation can lose in the real system because it thrashes a cache the rest of the program depends on, or allocates in a way that raises GC pressure everywhere else. The benchmark measures the thing in a jar; production is not a jar.

### The memory profiler — the cost Big-O forgets

**What it is:** a tool that reports how much memory is live, where it was allocated, and how fast the heap is churning (allocation rate, and in managed runtimes, garbage-collection frequency and pause length).

**How a staff engineer actually uses it:** to catch the failure mode concepts.md flags at the expert rung — "holding an entire dataset in a list when a streaming pass would do." The symptom is rarely "out of memory"; it's *latency that gets worse under load for no algorithmic reason*, which is usually GC pause time scaling with live-set size, or cache misses scaling with working-set size. They look at *retained* size (what stays alive), not just allocated size, to find the structure that's holding the whole dataset hostage, and at *allocation rate* to find the hot loop quietly minting garbage on every iteration.

**One power move:** watch the allocation rate of a hot loop, not just the total footprint. A loop that allocates a fresh temporary object every iteration can be algorithmically perfect and still be the slowest thing in the system, because it's driving the garbage collector — and that cost is completely invisible to Big-O and to a naive wall-clock profiler that blames the collector instead of the loop feeding it.

**Its blind spot:** it shows you memory, not the *time* consequence of that memory. High footprint is only a problem when it translates into cache misses, GC pauses, or paging — and a memory profiler won't draw that line for you. You still need to connect "big working set" to "slow" through a latency measurement.

### The query planner (EXPLAIN) — when the slow loop is in the database

**What it is:** the database's own account of *how* it will execute a query — which indexes it uses, whether it scans a whole table, how it joins, and its row-count estimates.

**How a staff engineer actually uses it:** because an enormous share of real "it's slow" reports are a tree-backed index that isn't being used ([L05](./lessons/L05-trees-logarithmic-win.md): an indexed lookup is a B-tree walk; an unindexed one is the full-table scan). The planner is where you *see* the difference between O(log n) and O(n) that your application code hides behind one innocent line. They read it for the scan-versus-seek distinction first, then check whether the planner's *estimated* row counts match reality — a wildly wrong estimate means stale statistics, and the planner is choosing a bad plan on bad information.

**One power move:** compare the planner's estimated rows against the actual rows returned. When they diverge by orders of magnitude, the fix often isn't the query or a new index at all — it's refreshing the statistics so the planner stops guessing, which can flip a scan back to a seek with no code change.

**Its blind spot:** the plan is a *prediction*, and on small tables the planner may correctly choose a scan because a scan genuinely beats an index there (the constants win — exactly the [L02](./lessons/L02-big-o-growth-story.md) lesson that Big-O misleads at small `n`). The plan also can't see lock contention, connection-pool exhaustion, or the network round-trip — problems that look like a slow query but live entirely outside the query.

## Choosing under pressure

**"A page or endpoint got slow and someone's watching."** Reasoning first, for thirty seconds: what's the dominant operation and what does each instance cost? Then a sampling profiler on *representative* input to confirm *where* the time goes. Don't optimize from a guess and don't optimize from a toy input — the quadratic term is invisible at test scale.

**"It's slow and I'm almost sure it's a lookup-in-a-loop."** Skip the profiler. Drop an operation counter on the inner lookup, run at two input sizes, watch the count quadruple when input doubles. Convert to a hash map ([L03](./lessons/L03-hash-maps-o1-lookup.md)), re-count, watch it go linear. Faster than configuring any profiler, and the before/after counts *are* your proof.

**"Latency is fine until load rises, then it spikes for no algorithmic reason."** This is a memory-shaped problem, not a Big-O one. Reach for the memory/allocation profiler and look at live-set size and GC pause frequency against load. The algorithm may be perfect; the working set may be blowing the cache or the collector.

**"The slow line is a database call."** Go straight to the query planner before touching application code. Scan-versus-seek and estimated-versus-actual rows answer it faster than any amount of staring at the ORM. The structure that fixes it is usually an index (a B-tree), and the planner tells you whether you have one and whether it's being used.

## Setup that pays rent

The staff move is that *the incident is not the time to add instrumentation.* Everything below is configured before you need it, so that when something slows down you're reading a signal instead of scrambling to create one.

- **A representative dataset you can profile against, kept fresh.** The single most common way performance work goes wrong is measuring on data that's too small or too uniform to trigger the super-linear term or the bad key distribution. Have a production-shaped fixture — real size, real skew — ready *before* the report comes in, because you cannot conjure realistic input under pressure.
- **A benchmark harness that already exists for your hot paths.** If defending a structure change requires first building the timing rig, you'll skip the numbers and argue from letters — and lose the review, or worse, win it and ship the wrong call. A committed benchmark that runs across a size sweep turns [L10](./lessons/L10-choosing-under-constraints.md)'s "defend the call" into a five-minute diff.
- **Slow-query logging and the planner within reach.** Turn on the database's slow-query capture in advance so the offending query is already recorded when someone reports lag, instead of you trying to reproduce it live. The query that's killing you is often one you'd never have guessed.
- **A cheap way to count operations, kept as a habit not a scramble.** Knowing your language's lightweight timing and counting idioms cold — so you can instrument the inner operation in one line — is the difference between a two-minute confirmation and a context-switch into profiler setup. This is muscle memory, not tooling.
- **Metrics on the operations that *should* be O(1) or O(log n).** Instrument the size of the things you assume are small. The invariant that "this list stays short" or "this map stays sparse" is exactly the kind of thing that silently breaks in production and turns a constant-time path quadratic — and you only catch it if you were already watching the size.

The through-line: reasoning points the tools, tools confirm the reasoning, and the numbers you can produce on demand are what let you both *fix* the cost and *defend* the fix. See [the debugging playbook](./debug.md) for how these instruments sequence during an actual slow-path investigation, and [concepts.md](./concepts.md) for the ladder of structures each tool is ultimately helping you choose between.
