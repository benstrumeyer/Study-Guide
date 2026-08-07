# Memory Hierarchy & CPU Caches: Debugging at Staff Level

> Performance bugs in the hierarchy don't crash — they just make the same big-O run 100x slower, silently, and only sometimes. This is the playbook for cornering a bug you cannot see, cannot reliably reproduce, and whose cause is three abstraction layers below your code.

Debugging the memory hierarchy is unlike debugging logic. There is no exception, no stack trace, no failing assertion — the program is *correct*, it is merely *slow*, and often only slow on one machine, one input size, or one thread count. The bug is a mismatch between how your data is laid out and how the hardware wants to touch it, and the hardware never files a report. Your job is to make it confess. This page assumes the physics in [concepts.md](./concepts.md) and the instrument panel in [tools.md](./tools.md); it is about *method* — the order of moves, the bisections, the false trails, and the judgment about when to stop.

## How this layer fails

The hierarchy has a small, characteristic vocabulary of failure. Learn to recognize each by its fingerprint:

- **Cache-line waste (poor spatial locality).** You touch one field but drag in 64 bytes and use only 8. Array-of-structs where you scan one field; the column-major traversal of [L04](./lessons/L04-row-major-traversal.md). Fingerprint: high LLC miss rate, low IPC, memory-bound top-down bucket, and effective bandwidth far below the machine's STREAM number even though you're "reading a lot."

- **Pointer-chasing latency serialization.** Linked lists, trees of small nodes, hash tables with chained buckets. Each hop's address depends on the previous hop's *data*, so the misses cannot overlap — you pay full DRAM latency per node, hundreds of stalled cycles each, with the bandwidth sitting idle. Fingerprint: catastrophic IPC, memory-bound, but *low* bandwidth utilization (latency-bound, not bandwidth-bound — a crucial distinction).

- **Conflict-miss cliffs (associativity aliasing).** A power-of-two stride or a power-of-two array dimension sends every access into the same few cache sets ([L05](./lessons/L05-inside-the-cache.md)), so a working set that *fits* in cache by capacity still thrashes because it can't spread across the ways. Fingerprint: a performance cliff at specific, suspiciously round sizes/strides; padding the array by one element fixes it.

- **TLB thrash.** A working set scattered across more pages than the TLB can map ([L07](./lessons/L07-tlb-and-pages.md)) pays a page-table walk on top of every cache miss — a second hidden tax. Fingerprint: high dTLB-load-misses, and a workload whose slowdown tracks the number of *distinct pages* touched rather than total bytes; huge pages move the number.

- **False sharing / coherence ping-pong.** Independent variables on one line, or a genuinely shared line, bounced between cores' caches ([L08](./lessons/L08-false-sharing-numa.md)). Fingerprint: sublinear (or negative) scaling with thread count, elevated LLC misses that appear *only* under concurrency, HITM events.

- **NUMA remote-memory penalty.** A thread on socket 0 hammering memory that first-touch allocated on socket 1 ([L08](./lessons/L08-false-sharing-numa.md)). Fingerprint: performance that depends on *which core* the scheduler placed the thread on; wild run-to-run variance on a multi-socket box; fixed by pinning + first-touch.

- **Speculation defeat.** Unpredictable branches ([L06](./lessons/L06-prefetching-branch-prediction.md)) flushing the pipeline, or an access pattern the hardware prefetcher can't detect so it never hides the latency. Fingerprint: high branch-misses (the "bad speculation" bucket), and the famous result that *sorting the data first* makes a branchy loop dramatically faster.

## The triage sequence

The first fifteen minutes decide whether you solve this in an hour or chase ghosts for a day. The order is not arbitrary — each step is cheap and rules out an entire class of theory, so you never do expensive work on a wrong hypothesis.

1. **Confirm it's real and reproducible, end-to-end, on a representative workload.** Before anything: is the slowness in a run that resembles production? A profile of tiny test data that fits in L2, or a single-threaded run of a contended path, will lie about everything downstream. First-15 rule: never debug a benchmark you don't trust.

2. **Read IPC and the top-down bucket split — classify before you localize.** ([tools.md](./tools.md)) IPC far below 1 on a wide core means stalls; the top-down bucket tells you *which world you're in*. This one number-set routes you: memory-bound sends you into this playbook; "bad speculation" sends you to [L06](./lessons/L06-prefetching-branch-prediction.md); "retiring" means you have an *algorithm* problem and locality surgery is the wrong disease entirely. **Do this second because guessing the cause is the single most expensive mistake in this domain** — a day spent on cache layout when the real problem was branch prediction is a day gone.

3. **If memory-bound, split latency-bound from bandwidth-bound.** These have opposite fixes. Bandwidth-bound (you're moving too many bytes) → reduce traffic: better cache-line utilization, SoA, hot/cold split. Latency-bound (pointer chasing, misses can't overlap) → reduce *dependency*: prefetch, restructure to independent parallel misses, or eliminate the indirection. Check effective bandwidth against STREAM: near the ceiling = bandwidth-bound; far below with high miss latency = latency-bound. **Third, because it halves the solution space before you've localized anything.**

4. **Localize with sampling on the matching event.** Now — and only now — `perf record -e cache-misses` (or dTLB-load-misses, or branch-misses, matching the bucket) to find the exact loops and lines. If multithreaded and scaling is poor, `perf c2c` to rule false sharing in or out. You localize *last* in the first-15 because localization is only meaningful once you know what you're localizing.

## Localizing the fault

The domain rewards bisection, because the failure modes have sharp, size- and shape-dependent signatures you can toggle.

- **Bisect on working-set size.** Sweep the input size and watch where the cliff is. A jump in latency/miss-rate as size crosses a cache boundary tells you the working set just fell out of that level — and the boundary itself identifies *which* level ([L01](./lessons/L01-the-latency-ladder.md), [L05](./lessons/L05-inside-the-cache.md)). If halving the data makes it fit and go fast, you've localized to capacity, not conflict or bandwidth.

- **Bisect on stride / dimension to expose conflict misses.** If the slowdown appears only at power-of-two sizes and *vanishes when you pad the array by one element or row*, it's associativity aliasing ([L05](./lessons/L05-inside-the-cache.md)), not capacity. This is a one-line experiment that conclusively separates two failure modes that otherwise look identical on counters.

- **Bisect on thread count to expose sharing.** Run 1, 2, 4, 8 threads. If per-thread throughput *falls* as you add threads on independent work, you have coherence contention ([L08](./lessons/L08-false-sharing-numa.md)). Then bisect *which variable*: pad candidate hot fields to a full cache line one at a time; the one whose padding restores scaling is the culprit. `perf c2c`'s per-offset report short-circuits this to a single command.

- **Bisect on page mapping to expose TLB and NUMA.** Toggle huge pages: if enabling them moves the number, the working set was TLB-bound ([L07](./lessons/L07-tlb-and-pages.md)). Pin the thread and its allocation to one NUMA node with first-touch: if run-to-run variance collapses and it speeds up, it was remote-memory penalty ([L08](./lessons/L08-false-sharing-numa.md)).

- **Bisect on data order to expose speculation.** Sort the input, or feed a predictable pattern, and re-time. If a branchy loop leaps in speed, the branch predictor was the bottleneck ([L06](./lessons/L06-prefetching-branch-prediction.md)); if a strided loop leaps when access becomes sequential, the prefetcher was being defeated.

The meta-principle: every rung of the hierarchy has a *knob you can turn in isolation* — size, stride, threads, pages, order. Turn exactly one and watch the counter. That is how you cut the search space in half in a domain with no stack traces.

## The hard bugs

**The it's-only-slow-in-production heisenbug.** The microbenchmark is beautiful; production crawls. Cause: your benchmark runs cache-warm, branch-predictor-trained, with the whole LLC to itself, while production runs the code cache-*cold* with co-running threads evicting its working set between every call ([L10](./lessons/L10-measurement-and-judgment.md)). How a staff engineer corners it: reproduce the *cold* state deliberately — sweep a large buffer to evict the working set before each timed call, and run the benchmark alongside a synthetic LLC-thrashing neighbor. If the beautiful number collapses, you've reproduced production in the lab and can iterate. The tell is that the effect lives in cache *state*, not code.

**The false-sharing scaling collapse.** Two threads increment two logically independent counters; the program scales *negatively*. Nearly invisible — the code has no shared data by inspection ([L08](./lessons/L08-false-sharing-numa.md)). How it's cornered: `perf c2c` (or a thread-count bisection) reveals two thread IDs hammering one line at different offsets. But the staff move is the *second* question — is it *false* (accidental adjacency, cured by padding) or *true* sharing (a genuinely shared datum, which padding won't fix and which needs per-core sharding then reduce)? You read the code to decide; the tool finds the line, not the intent.

**The power-of-two cliff.** The image processing kernel is fine at 1000x1000 and falls off a cliff at exactly 1024x1024. Every naive theory (bigger data → proportionally slower) predicts a smooth curve, not a cliff at a round number. Cause: the power-of-two row length makes every column access alias into the same cache set ([L05](./lessons/L05-inside-the-cache.md)). Cornered by the stride-bisection above: pad the row to 1025 and the cliff vanishes. Staff engineers *expect* this one whenever a suspiciously round dimension appears — it's a fingerprint, not a mystery.

**The NUMA lottery.** The same binary on the same box runs fast or slow depending on nothing you changed — it's the scheduler's coin flip on which socket got the thread versus where the memory first-touched ([L08](./lessons/L08-false-sharing-numa.md)). Cornered by removing the randomness: pin the thread (`numactl`/affinity) and force first-touch on the local node. If variance collapses to a stable fast number, you've proven it was remote memory. The bug was never in your code — it was in the *placement*, and the fix is a deployment/affinity policy.

**The prefetcher mirage in your own benchmark.** You try to measure DRAM latency by striding an array and get a number 10x too low. Cause: the hardware prefetcher ([L06](./lessons/L06-prefetching-branch-prediction.md)) detected your stride and hid the latency — you measured bandwidth, not latency. Cornered by defeating prefetch on purpose: a pointer chase over a *randomized permutation* where each load depends on the last load's data, so nothing can be predicted or overlapped ([tools.md](./tools.md), [L10](./lessons/L10-measurement-and-judgment.md)). This is the same dependent-chain structure that makes linked lists slow — [L04](./lessons/L04-row-major-traversal.md)'s curse, repurposed as a precision instrument.

## False trails

These symptoms reliably point people at the wrong cause. A staff engineer knows the misdirection cold.

- **A big cache-miss count that doesn't matter.** Misses that overlap with other work (independent loads in flight, prefetched ahead of use) cost almost nothing; only *serialized dependent* misses stall the core. The raw count screams while the critical path is elsewhere. This is why top-down *stall accounting* beats miss counts — it charges only for cycles actually lost. Chasing the biggest miss number instead of the biggest *stall* is the classic wasted afternoon.

- **Counters moved but wall-clock didn't.** You halved LLC misses and celebrated — but runtime is flat, because those misses weren't on the critical path. The end-to-end number is the only one users feel. Counter movement is a *hypothesis check*, never the verdict.

- **The microbenchmark says 40% faster — so ship it.** Two independent lies hide here: the warm-cache micro-world production never provides, and Amdahl's law (40% off a function that's 5% of runtime is a 1.5% end-to-end win, likely below noise). The micro-number points at a prize that may not exist at the scale that matters.

- **"It's the algorithm" when it's the layout — and vice versa.** A memory-bound loop looks like a slow algorithm (it *is* doing O(n) work slowly); a retiring-dominated loop looks like a locality problem (lots of memory traffic!) but is actually compute-bound. Only the top-down bucket disambiguates. Reaching for SoA surgery on a compute-bound loop, or for a fancier data structure on a bandwidth-bound scan, are the two symmetric wrong turns.

- **Blaming the line the profiler highlights.** Sampling skid drifts the reported instruction past the real culprit; the "hot" line is often just the consumer of a dependent load two instructions upstream. Precise events (PEBS/IBS) fix the aim. Optimizing the innocent line wastes the day.

- **A "real" difference that's actually a layout accident.** Link order, environment-variable size, and alignment can swing benchmark results substantially by shifting cache/branch aliasing (Mytkowicz et al., cited in [L10](./lessons/L10-measurement-and-judgment.md)). A small measured delta that doesn't survive a re-link and a re-run on another day was never real.

## When to stop debugging

Root-causing a performance bug is a luxury an incident may not afford. The staff judgment is knowing when to switch from *diagnose* to *stabilize* — and how to keep the evidence you'll need to finish the diagnosis later.

**Mitigate first when the bleed is active.** If a latency regression is actively hurting users — a deploy tanked p99, a NUMA lottery is randomly starving requests — you stabilize *before* you understand. The fastest lever wins: roll back the deploy that introduced it, pin threads to kill the NUMA variance, cap concurrency to dodge the false-sharing collapse, or route load away from the affected instances. None of these is the *fix*; all of them stop the bleeding, and stopping the bleeding buys you the calm to root-cause properly. A staff engineer does not root-cause a live fire — they put it out, then investigate the ashes.

**Preserve evidence while you stabilize.** The trap is that mitigation destroys the crime scene — you roll back and now you can't reproduce. So before you stabilize: capture a `perf record` profile and a `perf stat` counter snapshot of the bad state, note the exact input size / thread count / machine / NUMA placement (the shape-dependence is often the whole clue), and save one affected instance out of rotation if you can, quarantined but intact, as a reproduction you can return to. The counters of the *failing* run are worth more than any amount of post-hoc theorizing on a healthy box.

**Know when the root cause isn't worth chasing.** L10's judgment applies here too: if the region is under a few percent of end-to-end runtime, or is already near its roofline bound, there may be *no fix worth the paperwork* — the honest deliverable is a written verdict ("measured, memory-bound, near roofline, not worth restructuring") that stops the next engineer from re-litigating it. Stopping *is* the answer, and recording why you stopped is part of the fix. Conversely, when you *do* stabilize with a mitigation, write down the invariant and open the follow-up — an un-root-caused mitigation that everyone forgets is a regression waiting to silently return.

## See also

- [tools.md](./tools.md) — the instrument panel: `perf stat`, top-down, `perf c2c`, STREAM, the pointer-chase, and the honest micro-harness.
- [concepts.md](./concepts.md) — the ten-rung concept map underlying every failure mode above.
- [L05 — Inside the Cache](./lessons/L05-inside-the-cache.md) — associativity, the three C's, and the conflict-miss cliff.
- [L08 — False Sharing, Coherence, and NUMA](./lessons/L08-false-sharing-numa.md) — the multi-core failure modes and their fixes.
- [L10 — Measure, Then Judge](./lessons/L10-measurement-and-judgment.md) — the measurement discipline and the stop/ship/redesign judgment.
- [../profiling-benchmarking/_index.md](../profiling-benchmarking/_index.md) — the general profiling discipline.
- [../concurrency/_index.md](../concurrency/_index.md) — the concurrency side of the false-sharing and NUMA story.
- [../debugging/_index.md](../debugging/_index.md) — systematic debugging method beyond the hierarchy.
