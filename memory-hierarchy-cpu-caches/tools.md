# Memory Hierarchy & CPU Caches: Tools

> The staff engineer's instrument panel for the latency ladder — the counters, profilers, and micro-instruments that turn "it feels slow" into "it is DRAM-bound at offset 0x40, and here is the line."

Everything in [concepts.md](./concepts.md) is physics you cannot see with your eyes. You cannot watch a cache line get evicted, feel a TLB miss, or hear two cores ping-ponging a lock. The whole discipline of tuning for the hierarchy is really the discipline of *making the invisible visible* — and then having the judgment (see [L10 — Measure, Then Judge](./lessons/L10-measurement-and-judgment.md)) to act on only what the instruments actually show. This page is the instrument panel: what each tool measures, how a staff engineer really wields it, the one power move that separates the pro from the tutorial, and — most important — the blind spot each one hides.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| `perf stat` (Linux) / VTune / uProf / Instruments | "Where in the pipeline is time going — memory, compute, branches, frontend?" | First tool, always. Classify before you localize. |
| Top-down analysis (`perf stat --topdown`, `toplev`, VTune microarch view) | "Which of the four buckets — retiring / bad-speculation / frontend / backend — dominates, and if backend, which level of the ladder?" | The moment `perf stat` says IPC is low and you need to know *why*. |
| `perf record` / `perf report` (sampling profilers) | "Which exact functions and source lines generate the misses?" | After classification says memory-bound — to find the address of the crime. |
| `perf c2c` / HITM events | "Are two cores fighting over the same cache line (false sharing)?" | Any time a multithreaded workload scales worse than linearly. |
| `perf mem` / precise memory sampling (PEBS/IBS) | "Which data addresses and which access latencies dominate?" | When you need offset-level detail inside a hot structure. |
| Cachegrind / Callgrind (Valgrind) | "What would miss rates be on an idealized, deterministic cache model?" | Reproducibility over realism — CI regression gates, no PMU access. |
| STREAM / bandwidth microbenchmarks | "What is *this machine's* real memory bandwidth?" | Once per machine, to draw the roofline ceiling by hand. |
| Pointer-chase latency benchmark | "What is the true, un-hideable latency of each level?" | To rediscover the ladder's rungs on hardware you actually ship on. |
| A real micro-harness (Google Benchmark / JMH / Criterion / hyperfine) | "Is version B genuinely faster than version A, and by how much, honestly?" | Any A/B claim — with dead-code and warmup traps disarmed. |
| `lscpu` / `getconf` / sysfs cache files | "What sizes, associativities, line size, and topology does this box actually have?" | Before any roofline math or working-set sizing. |

## Core tools, deeply

### `perf stat` and top-down — the classifier

**What it is.** The performance monitoring unit (PMU) is a block of silicon that counts microarchitectural events — cycles, retired instructions, cache misses at each level, TLB misses, branch mispredicts — essentially for free, because the hardware increments a register as the events happen. `perf stat` reads those totals for a whole run or a scoped region. Top-down analysis layers a *methodology* on top: instead of drowning you in raw miss counts, it classifies every issue slot in the pipeline into retiring, bad-speculation, frontend-bound, or backend-bound (and splits backend into core-bound vs. memory-bound, then memory-bound by which rung of the ladder stalled).

**How a staff engineer actually uses it.** Not by reading `cache-misses` and gasping at a big number — a big miss count is meaningless without knowing whether those misses were *on the critical path*. The staff move is to read **IPC first** as a one-glance health meter: IPC far below 1 on a wide out-of-order core almost always means the core is stalled, and the dominant cause of long stalls is waiting for memory. Then you go straight to the top-down bucket split, because that is the decision tree that tells you which lesson of this guide even applies. A workload that is 60% backend-bound with most of that "DRAM bound" is a customer for [L03](./lessons/L03-cache-lines-and-locality.md), [L04](./lessons/L04-row-major-traversal.md), and [L09](./lessons/L09-data-oriented-design.md). One dominated by "bad speculation" is [L06](./lessons/L06-prefetching-branch-prediction.md)'s problem. One that is mostly "retiring" needs a better algorithm — no amount of locality surgery will help. You classify before you touch a single line of code.

**One power move.** Scope the counters to the *region*, not the whole process. Whole-program `perf stat` averages your hot loop together with startup, I/O, and idle — and the average lies. Wrap the region with `perf stat`'s delimiting (attach to the pid for a fixed interval, or use the API to start/stop counters around the exact loop). A hot kernel that is 90% memory-bound can look like a mild 20% when smeared across a process that spends most of its time in `epoll_wait`.

**Its blind spot.** Counting mode tells you *how much* but never *where*. `perf stat` will tell you 40% of loads miss the LLC; it will not tell you which array, which loop, or which line. It also cannot distinguish a miss that stalled the core from a miss that was overlapped with other work and cost almost nothing — which is exactly why top-down *stall accounting* beats raw miss counts, and why you never declare victory on a miss-count delta alone.

### `perf record` / `perf report` — the localizer

**What it is.** Sampling mode: configure a counter to fire an interrupt every N events (every 100,000 LLC misses, say) and record the instruction pointer and call stack at each interrupt. Aggregate the samples and you get a heatmap of *where* the events happen, down to the source line and even the instruction.

**How a staff engineer actually uses it.** You do not sample on `cycles` when you are chasing a memory problem — sampling on cycles finds where *time* goes, which you often already know. You sample on the *event that matters*: `perf record -e cache-misses` (or the vendor's LLC-miss event) puts the crosshair on the loads that are actually starving. The staff habit is to pick the event to match the hypothesis top-down handed you: dTLB-load-misses when [L07](./lessons/L07-tlb-and-pages.md) is suspected, branch-misses when [L06](./lessons/L06-prefetching-branch-prediction.md) is. Then read the annotated disassembly, because the missing load is frequently not on the line you'd guess — it's the pointer dereference two lines up whose result the "hot" line merely consumes.

**One power move.** Turn on precise sampling (PEBS on Intel, IBS on AMD, exposed via `perf record -e cache-misses:pp` and friends). Ordinary sampling suffers *skid* — the recorded instruction pointer drifts a few instructions past the one that actually caused the event, so it blames the wrong line. Precise events pin the sample to the real culprit. On a tight loop, skid is the difference between blaming the load and blaming the add that depends on it.

**Its blind spot.** Sampling shows you *where* misses land but not *why the address was cold*, and it says nothing about cross-core interaction — two threads thrashing a shared line both show high local miss rates with no hint that they are each other's problem. For that you need `perf c2c`. Sampling also under-represents rare-but-catastrophic events (a page fault that costs a millisecond may generate one sample and vanish into the noise).

### `perf c2c` and HITM — the false-sharing detective

**What it is.** `perf c2c` ("cache to cache") samples loads and stores, finds cache lines touched by multiple threads, and reports the exact byte offsets within each contended line that each thread hammered. It leans on HITM events — a load serviced from a *Modified* line in *another* core's cache — which is the hardware signature of coherence ping-pong.

**How a staff engineer actually uses it.** This is the one tool that catches [L08](./lessons/L08-false-sharing-numa.md)'s false sharing, which is otherwise nearly invisible: two independent variables that happen to share one 64-byte line, so writing one invalidates the other across cores even though the program is logically contention-free. When a "parallel" workload scales sublinearly — or, damningly, runs *slower* than single-threaded — you run `perf c2c` and look for a hot line touched by multiple thread IDs at different offsets. The fix (padding/alignment to separate them onto their own lines) is trivial; *finding* it without this tool is agony.

**One power move.** Read the per-offset breakdown, not just the per-line total. `perf c2c` shows you *which* bytes of the line each thread wrote. That tells you precisely which two fields to split — you pad *between* them, not blindly around the whole struct — and it distinguishes true sharing (both threads legitimately need the same datum, which padding won't fix) from false sharing (accidental adjacency, which padding cures).

**Its blind spot.** It finds sharing, not intent. A hot contended line might be *true* sharing — a genuinely shared counter that every thread must update — in which case the answer is algorithmic (per-core sharding, then reduce) rather than padding. `perf c2c` cannot tell you which; you have to read the code. It is also Linux-and-x86-centric and needs a workload that actually exercises the contention, so a benchmark that under-threads reality will show nothing.

### STREAM and the pointer-chase benchmark — the ground-truth instruments

**What they are.** STREAM (and kin) measure *bandwidth*: how many bytes per second the machine can stream through simple vector operations. The pointer-chase benchmark measures *latency*: it walks a randomized permutation where each load's address depends on the previous load's returned data, so nothing can be prefetched or overlapped — you measure the true, serialized cost of a hop to each level.

**How a staff engineer actually uses it.** These are not tuning tools; they are *calibration* tools. You run STREAM once per machine class to learn the real memory bandwidth — because that number is the ceiling on your roofline (see [L10](./lessons/L10-measurement-and-judgment.md)), and the vendor spec sheet is optimistic. You run the pointer-chase sweep (vary the array size, watch latency step up as you fall out of L1, then L2, then L3, then DRAM) to *rediscover the ladder on your own silicon* — the staircase in that plot is [L01](./lessons/L01-the-latency-ladder.md) and [L05](./lessons/L05-inside-the-cache.md) made visible, and it tells you your actual cache sizes without trusting a datasheet.

**One power move.** Use the pointer-chase *stride/size sweep* as a cache-geometry discovery tool: the sizes where latency jumps reveal the capacity of each level, and a second sweep varying the stride reveals associativity conflicts ([L05](./lessons/L05-inside-the-cache.md)'s power-of-two aliasing shows up as a latency spike at specific strides). You can reconstruct the entire cache hierarchy of an unknown machine from two benchmarks.

**Their blind spot.** They measure the machine, not your program. STREAM's perfectly streamable access pattern is the *best case* the prefetcher will ever see — your real code with its branches and indirections will rarely hit it. And the pointer-chase's pure dependent chain is the *worst case*. Your workload lives somewhere between these two poles; the instruments give you the poles, not your position.

### The micro-harness — the honest A/B

**What it is.** Google Benchmark (C++), JMH (JVM), Criterion (Rust), hyperfine (whole programs) — harnesses built specifically to defeat the ways memory benchmarks lie to you.

**How a staff engineer actually uses it.** With deep suspicion of their own numbers. The harness exists because the naive version of every memory benchmark is wrong (L10 catalogs the failure modes): the compiler deletes the loop whose result is unused; the cache is warm when production is cold; the branch predictor is trained into unrealistic perfection; the prefetcher hides the latency you meant to measure. The staff engineer uses the harness's do-not-optimize-away / blackhole mechanism religiously, *decides* whether they care about the warm or cold case and constructs that state deliberately (touch the data first for warm; sweep a large buffer to evict it for cold), pins the thread to a core, runs many repetitions, and reports the **minimum and percentiles — never the mean**, because measurement noise is one-sided (interference only ever adds time).

**One power move.** Demand that the effect survive a *re-link and a re-run on another day*. Layout accidents — object-file link order, environment-variable size — can swing results by shifting alignment and cache/branch aliasing (the Mytkowicz et al. result cited in L10). A "30% win" that evaporates when you re-link was never real. If you can, confirm on a second machine.

**Its blind spot.** A microbenchmark measures the function in a vacuum; it cannot see Amdahl's law or production contention. A genuine 30% win on a function that is 5% of runtime is a 1.5% end-to-end win — likely below your noise floor — and a warm-cache microbenchmark cannot predict how the function behaves when co-running threads are evicting its working set from the LLC. The micro-number is necessary but never sufficient; only the end-to-end measurement is what users feel.

## Choosing under pressure

**"The service got slower after a deploy and I don't know why."** Start with `perf stat --topdown` (or the VTune/Instruments equivalent) scoped to the hot path. Read IPC and the bucket split *before forming any theory*. The bucket tells you which of the four worlds you're in; guessing wastes the incident. Only once it says "backend, memory-bound, DRAM" do you reach for `perf record -e cache-misses` to localize.

**"We parallelized it and it barely got faster — or got worse."** Skip straight to `perf c2c`. Sublinear scaling on a workload that should parallelize cleanly is false sharing until proven otherwise. If `perf c2c` shows a hot line touched by multiple threads, you have your answer in one command; if it's clean, *then* look at true contention, lock overhead, or NUMA remote-memory penalties ([L08](./lessons/L08-false-sharing-numa.md)).

**"A hot loop has low IPC but the profiler blames a cheap-looking line."** Trust the top-down classification over the line attribution, and re-sample with a *precise* event (PEBS/IBS) to kill skid. The real culprit is usually a dependent load a couple of instructions upstream of the line the ordinary profiler fingered.

**"I need to know if this optimization is worth shipping."** Micro-harness for the A/B (with DCE defeated and warm/cold chosen deliberately), roofline arithmetic by hand to bound the prize, *then* end-to-end confirmation under realistic load. Never ship on the microbenchmark alone — the sequence is L10's whole judgment loop.

## Setup that pays rent

The incident is not the time to discover you have no counters. The staff move is to instrument *before* you need it.

- **Guarantee PMU access in the environments you'll debug.** Counters are often gated (`perf_event_paranoid` on Linux, hypervisor pass-through in the cloud, entitlements on macOS). Confirm — long before the incident — that `perf stat` actually returns real numbers on staging and, ideally, a production-like box. A virtualized instance that silently zeroes the counters turns your best tool into a paperweight at the worst moment.

- **Record each machine's geometry once and check it into the repo.** Cache sizes and line size (`lscpu`, `getconf -a | grep CACHE`, or the sysfs cache files), NUMA topology (`numactl --hardware`), and measured STREAM bandwidth. All your working-set sizing ([L04](./lessons/L04-row-major-traversal.md)) and roofline math ([L10](./lessons/L10-measurement-and-judgment.md)) depends on these constants, and you do not want to be reverse-engineering them under fire.

- **Build with frame pointers (or ensure good unwind info) and keep symbols.** A sampling profile of a stripped, frame-pointer-omitted binary gives you addresses instead of function names and broken call stacks. Ship debug symbols separately if you must, but be able to symbolize a production profile.

- **Put a locality microbenchmark in CI before you need a regression gate.** A tiny pointer-chase or a Cachegrind run over the hot kernel, checked on every build, means a layout regression *announces itself* instead of leaking a few percent a quarter for years. Cachegrind's determinism (it models an idealized cache, so it's reproducible unlike real-hardware counters) makes it a good CI citizen even where the PMU is unavailable.

- **Pin the invariants your fast code depends on.** When an optimization relies on "this array stays under 32 KB" or "these two fields stay on separate lines," write the invariant down next to the code and, better, assert it (a `static_assert` on struct size and alignment costs nothing and fails loudly the day someone adds a field that re-introduces false sharing).

## See also

- [debug.md](./debug.md) — the staff-level debugging playbook for this domain: how the hierarchy fails, the triage sequence, and cornering the classic nightmare bugs.
- [concepts.md](./concepts.md) — the ten-rung concept map these instruments make visible.
- [L10 — Measure, Then Judge](./lessons/L10-measurement-and-judgment.md) — the judgment layer: counters, roofline, honest microbenchmarks, and when *not* to optimize.
- [../profiling-benchmarking/_index.md](../profiling-benchmarking/_index.md) — the general discipline of profiling and benchmarking beyond memory.
- [../backend-performance/_index.md](../backend-performance/_index.md) — applying this instrument panel to real service hot paths.
