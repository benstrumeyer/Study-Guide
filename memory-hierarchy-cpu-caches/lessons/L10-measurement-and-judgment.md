# Measure, Then Judge

> Hardware counters and honest microbenchmarks tell you whether you are memory-bound or compute-bound; the roofline model turns that into a ceiling; and the architect's job is to decide when chasing locality is worth the code it costs.

**Tier:** 10/10 - Measurement and Judgment | **Lesson handle:** `measure-then-judge`

## Intuition

You have spent nine lessons learning the physics of the hierarchy: the ladder, the numbers, cache lines, strides, associativity, speculation, the TLB, coherence, and data-oriented design. That knowledge is a loaded weapon, and the most common way to hurt yourself with it is to fire without aiming.

Think of a doctor who has just finished medical school. They know a thousand diseases and a thousand treatments. The dangerous graduate is the one who prescribes from pattern-matching — "fatigue? probably anemia, here's iron." The good one orders the blood test first, because the treatment for the wrong disease is worse than no treatment: it has side effects, it costs money, and the real disease keeps progressing.

Cache optimization is exactly like this. Restructuring an array-of-structs into struct-of-arrays, adding padding to kill false sharing, tiling a loop nest — every one of these is surgery on your codebase. It makes the code harder to read, harder to change, and easier to get wrong. If the loop you operated on was 2% of runtime, or was compute-bound rather than memory-bound, you paid the full cost of the surgery for none of the benefit.

The blood test exists. Modern CPUs contain a small block of silicon called the performance monitoring unit (PMU) whose entire job is to count the events this guide has been describing: cache misses at each level, TLB misses, branch mispredicts, stalled cycles. Tools like `perf` on Linux, VTune and uProf on Intel and AMD, and Instruments on macOS read those counters. They will tell you, with hardware-level honesty, whether your program is actually starving for memory — before you cut it open.

This final lesson is about three things: how to read the instruments, how to avoid lying to yourself with microbenchmarks, and how to make the judgment call that the whole guide has been building toward — *is this optimization worth the paperwork?*

## What's actually happening

### The PMU: the hierarchy's black box recorder

Every mainstream CPU since roughly the Pentium era ships with hardware performance counters — a handful of programmable registers that can each be configured to count one event type: cycles, retired instructions, L1 data cache misses, last-level cache (LLC) misses, dTLB misses, branch mispredictions, and hundreds of vendor-specific others. Counting is essentially free: the silicon increments a register as the events happen, with no instrumentation code in your program at all.

There are two ways tools use these counters:

1. **Counting mode** — run the whole program (or a region), read the totals at the end. This is what `perf stat` does. It answers "how much" questions: what fraction of loads missed the LLC? What was the instructions-per-cycle (IPC)?
2. **Sampling mode** — configure a counter to fire an interrupt every N events (say, every 100,000 LLC misses) and record the instruction pointer and call stack each time. This is what `perf record` does. It answers "where" questions: which functions and which lines are generating the misses?

The single most useful first read is **IPC — instructions per cycle**. Modern out-of-order x86 and ARM cores are superscalar: they can issue and retire multiple instructions per cycle when nothing is stalling them. So IPC is a crude but honest health meter:

- **IPC well below 1** on a superscalar core almost always means the core is *stalled* — and the dominant cause of long stalls, as Lesson 2 established, is waiting for memory. A pointer-chasing traversal that misses to DRAM on every hop will show pitiful IPC because the core spends hundreds of cycles per instruction doing nothing.
- **IPC near the core's issue width** means the core is fed and busy. If the program is still too slow, the problem is that it's executing too many instructions — an algorithmic or compute problem, not a locality problem. AoS-to-SoA surgery will not help.

IPC alone can mislead (a spin-wait loop has great IPC and does nothing useful), which is why the modern refinement is **top-down microarchitecture analysis (TMA)**, a methodology developed at Intel by Ahmad Yasin. Instead of staring at raw miss counts, TMA classifies every issue slot in the pipeline into four top-level buckets:

- **Retiring** — the slot did useful work.
- **Bad speculation** — the slot's work was thrown away because of a mispredicted branch (Lesson 6's territory).
- **Frontend bound** — the core couldn't fetch/decode instructions fast enough (often instruction-cache or branch-target misses).
- **Backend bound** — instructions were ready but couldn't execute, subdivided into **core bound** (execution units busy, dependency chains) and **memory bound** (waiting for loads — subdivided again by which level of the ladder the wait was on: L1, L2, L3, DRAM, or store-related).

This is the decision tree that tells you which lesson of this guide applies to your program. A program that is 60% backend-bound with most of that in "DRAM bound" is a customer for Lessons 3, 4, and 9. A program dominated by "bad speculation" needs Lesson 6. A program that is mostly "retiring" needs a better algorithm, not a better layout. `perf` exposes TMA via `perf stat --topdown` (and the `toplev` tool from Andi Kleen's pmu-tools automates the full hierarchy); VTune's "Microarchitecture Exploration" view is the same idea with a GUI.

```mermaid
flowchart TD
    A[Program too slow] --> B[perf stat: check IPC and top-down buckets]
    B --> C{Dominant bucket?}
    C -->|Retiring high| D[Core is fed and busy:<br/>reduce work — better algorithm,<br/>vectorization, less instruction count]
    C -->|Bad speculation| E[Branchy, unpredictable code:<br/>Lesson 6 — sort data, branchless forms,<br/>predictable patterns]
    C -->|Frontend bound| F[Instruction supply problem:<br/>code layout, icache footprint,<br/>inlining decisions]
    C -->|Backend: memory bound| G{Which level of<br/>the ladder?}
    G -->|L1/L2 bound| H[Working set slightly too big or<br/>conflicty: tiling, alignment — Lessons 4, 5]
    G -->|DRAM bound| I[Locality surgery pays here:<br/>layout, SoA, hot/cold split — Lessons 3, 4, 9]
    G -->|TLB miss heavy| J[Page-level problem:<br/>huge pages, fewer scattered mappings — Lesson 7]
    C -->|Backend: core bound| K[Dependency chains or<br/>execution-port pressure:<br/>not a locality problem]
```

**The counters route you to the right lesson of this guide — locality surgery only pays when the top-down analysis actually says "memory bound."**

One more counter family deserves a mention because everything in Lesson 8 hides inside it: coherence traffic. Cross-core cache-line ping-pong from false sharing shows up as elevated LLC misses and, on tools that expose them, "HITM" events (a load that hit a Modified line in *another* core's cache). Linux `perf c2c` ("cache to cache") exists specifically to catch false sharing: it samples loads and stores, finds cache lines touched by multiple threads, and shows you the exact offsets within the line each thread hammered. If Lesson 8's padding fix is the treatment, `perf c2c` is the diagnostic.

### The roofline: your speed limit, drawn as a picture

Counters tell you what *is* happening. The **roofline model** — introduced by Samuel Williams, Andrew Waterman, and David Patterson in a 2009 Communications of the ACM paper — tells you what *could* happen, which is exactly what you need to decide whether optimization is even worth attempting.

The model starts from one observation: every kernel needs two things from the machine, computation (FLOPs, or more generally operations) and data movement (bytes from memory). The machine has a peak rate for each: a peak compute throughput (ops/second) and a peak memory bandwidth (bytes/second). Which one limits *your* kernel depends on the ratio of work to traffic in the kernel itself. That ratio is called **arithmetic intensity**: operations performed per byte of memory traffic.

- A kernel that streams through a huge array adding 1.0 to each element does one add per element while moving that element in and (written back) out. Its arithmetic intensity is a small fraction of an op per byte. No amount of compute power helps it; it will run exactly as fast as memory can deliver bytes. It is **memory-bound**, and its ceiling is `bandwidth × intensity`.
- A dense matrix multiply on large matrices reuses each loaded value many times (that reuse is exactly the temporal locality of Lesson 3, engineered via the tiling of Lesson 4). Its intensity is high; its ceiling is the compute peak. It is **compute-bound**.

Plot attainable performance against arithmetic intensity on log-log axes and you get the eponymous shape: a rising diagonal (the memory-bandwidth ceiling, which grows with intensity) that hits a flat horizontal line (the compute ceiling). The kink where they meet is the machine's balance point. Place your kernel on the x-axis by its intensity, and the roofline over that point is the fastest it can possibly go on this machine.

This one picture disciplines your judgment in three ways:

1. **It tells you the ceiling before you start.** If your kernel is already running near its roofline, *stop*. There is no optimization to find, no matter how clever you are — you are at the physical limit for that code shape on that machine. The only moves left are algorithmic: change the kernel so it has different intensity (e.g., tiling raises intensity by increasing reuse), or accept the speed.
2. **It tells you which kind of optimization can help.** A kernel far below the diagonal part of the roof has a *memory* problem — but note the subtlety: being below the memory roof usually means you are not even using the bandwidth well (strided access wasting cache lines, Lesson 4; TLB thrash, Lesson 7; pointer chasing serializing the misses so bandwidth sits idle while latency dominates). A kernel far below the flat part has a *compute* problem — poor vectorization, dependency chains, mispredicts.
3. **It reframes "optimizing for locality" precisely.** Most of Lessons 3–9 are techniques for either *raising arithmetic intensity* (tiling, reuse, fusing passes) or *not wasting the bytes you move* (full cache-line utilization, SoA, hot/cold splitting). The roofline is the scoreboard those techniques play against.

You don't need a fancy tool to use roofline thinking as a back-of-envelope discipline: count the bytes your loop must touch, divide by your machine's rough memory bandwidth, and you have a lower bound on runtime. If measured runtime is close to that bound, the loop is done. (Intel Advisor and other vendor tools will draw the full chart with measured dots if you want the rigorous version.)

### Honest microbenchmarks: the hardest part

Here is the uncomfortable truth of this entire field: **microbenchmarks about memory behavior are easier to get wrong than almost any other kind of measurement**, precisely because of everything in Lessons 1–9. The machinery you are trying to measure — caches, prefetchers, predictors, TLBs — is stateful, adaptive, and shared. A naive benchmark measures the state you accidentally set up, not the code you think you're timing.

The classic failure modes, all of which you now have the vocabulary to understand:

- **The compiler deletes your benchmark.** You time a loop whose result is never used; dead-code elimination removes it; you report that your function takes 0.3 nanoseconds. Every serious benchmark harness (Google Benchmark in C++, JMH on the JVM, Criterion in Rust) provides a "do not optimize away" / blackhole mechanism for exactly this reason. If your numbers look too good, check the disassembly.
- **You measured the cache-warm case but production runs cache-cold** — or vice versa. A lookup table that benchmarks beautifully in a tight loop (entirely resident in L1, branch predictor fully trained after a few iterations) can be far slower in real code where other work evicts it between calls and every access misses. Decide *which* case you care about, then construct it deliberately: touch the data first for warm, flush or thrash the cache with a large buffer sweep for cold. The same trap applies to the branch predictor (Lesson 6: a benchmark that feeds the same pattern repeatedly trains the predictor into unrealistic perfection) and the TLB.
- **The prefetcher pollutes your latency measurement.** If you try to measure DRAM latency by striding through an array, the hardware prefetcher (Lesson 6) will detect the stride and hide the latency — you'll measure bandwidth, not latency. This is why real latency benchmarks use **pointer chasing** over a randomized permutation: each load's address depends on the previous load's *data*, so nothing can be prefetched or overlapped. (This is exactly the technique behind the classic latency measurements in Drepper's paper, and it's the same dependent-chain structure that makes linked lists slow — Lesson 4's curse, repurposed as an instrument.)
- **The machine itself is unstable.** Frequency scaling and turbo mean the first second runs at a different clock speed than the tenth; thermal throttling means a long benchmark slows down as the chip heats; other processes and the OS scheduler add noise; on a NUMA machine (Lesson 8), which node your thread and your memory land on changes the answer. Mitigations: pin threads to cores, fix or at least note the frequency governor, run many repetitions, and report distributions — minimum and percentiles — never a single number, and be suspicious of the mean, which noise inflates.
- **You measured your memory layout's accidents, not your code.** Mytkowicz, Diwan, Hauswirth, and Sweeney's wonderfully titled ASPLOS 2009 paper "Producing Wrong Data Without Doing Anything Obviously Wrong!" showed that innocuous changes — the size of the environment variables, link order of object files — can swing benchmark results substantially by shifting alignment and cache/branch-predictor aliasing (Lesson 5's conflict effects, striking from ambush). Emery Berger's Stabilizer work attacks the same problem by randomizing layout repeatedly so those accidents average out. The practical lesson: a small measured difference between two versions may be a layout accident, not a real effect. Demand that effects survive re-linking, re-running, and ideally a second machine before believing them.

> **Common misconception:** "The microbenchmark showed version B is 30% faster, so shipping B will make the application 30% faster." Two independent errors hide in that sentence. First, the microbenchmark ran B with a warm cache, a trained branch predictor, and no competition for the LLC — conditions the real application may never provide; effects routinely shrink or invert in situ. Second, even a genuine 30% win on that function only moves the application by that function's share of total runtime (Amdahl's law): 30% off a function that is 5% of runtime is a 1.5% win — likely less than your measurement noise. Always confirm with an end-to-end measurement under realistic load, and always know the function's share of the whole profile before you start.

### The judgment call: when locality is not worth the paperwork

Everything above is instrumentation. This last part is the actual rung of this tier: the architect's decision.

Locality optimizations have a distinctive cost profile. Unlike swapping an O(n²) algorithm for O(n log n) — which is usually a local, contained change — layout changes are *viral*. Converting AoS to SoA changes the type that every consumer touches. Hot/cold splitting means a struct's fields now live in two places. Padding for false sharing embeds a hardware constant (64) into your source. Tiled loop nests are famously harder to read and to prove correct than their naive triple-loop originals. These costs recur forever: every future reader pays them.

So the decision deserves an explicit framework, not vibes. The questions, in order:

1. **Is this code hot?** Profile end-to-end first. If the candidate region is under a few percent of runtime, Amdahl's law caps your win below the noise floor. Stop.
2. **Is it memory-bound?** Top-down/counters. If the region is compute-bound or retiring-dominated, locality surgery is treating the wrong disease. Stop (and consider algorithmic or vectorization work instead).
3. **How far from the roofline is it?** Estimate bytes-touched ÷ bandwidth. If measured time is already near that bound, the current layout is fine; only an algorithmic change to intensity can help. Stop, or escalate to redesign.
4. **What's the cheapest fix that closes the gap?** The interventions of this guide form a cost ladder of their own. Try them cheapest-first:
   - *Nearly free:* loop interchange, reserving capacity, sorting data before a branchy pass, first-touch initialization on NUMA. Local changes, no interface impact.
   - *Moderate:* padding a hot shared counter, hoisting a pointer-chased list into a scratch array for one pass, switching one container.
   - *Expensive:* AoS→SoA across a subsystem, hot/cold splitting public types, arena allocation, tiling with edge-case handling. These change interfaces and mental models — they need the multiplier of a truly hot loop to pay rent.
5. **Will it stay fast?** An optimization that depends on a fragile invariant (this array stays under 32 KB; these two fields stay adjacent; this loop stays the only consumer) rots silently. If you ship it, ship a guard: a comment stating the invariant at minimum, a benchmark in CI ideally, so the regression announces itself instead of leaking a few percent a quarter for years.

And the converse judgment matters just as much: this framework is for *optimization decisions*, not *design decisions*. Choosing contiguous arrays over node-based structures by default, keeping structs lean, iterating in memory order — the habits of Lessons 3, 4, and 9 — cost nothing at design time and are the reason well-designed systems rarely need the expensive surgery later. Measurement gates the expensive interventions; it does not excuse designing badly and calling it "avoiding premature optimization." Knuth's line about premature optimization being the root of all evil is almost always quoted without its other half — his very next sentence: "Yet we should not pass up our opportunities in that critical 3%." The counters are how you find the 3%; the roofline is how you know when you've captured it; taste is knowing that the default layout should never have been hostile in the first place.

| Situation (from measurement) | Verdict on locality work |
|---|---|
| Region is <5% of end-to-end profile | Don't. Amdahl caps the win below noise. |
| Hot, but top-down says retiring/core-bound | Don't. Wrong disease — go algorithmic or vectorize. |
| Hot, memory-bound, already near roofline for its intensity | Layout is fine. Only raising intensity (algorithm/tiling) or better hardware helps. |
| Hot, memory-bound, far below roofline, cheap fix available (interchange, sort, padding) | Do it now. High return, low paperwork. |
| Hot, memory-bound, far below roofline, only expensive fix (SoA, restructuring) available | Do it only with a benchmark proving the gap, an end-to-end confirmation, and a CI guard. |
| Not yet built — this is a design decision | Default to hierarchy-friendly layout (Lesson 9). Measurement gates surgery, not sane defaults. |

**The table is the whole tier in one screen: measurement routes every situation to build, skip, or redesign — and design-time defaults are exempt from the measurement gate.**

## The workflow (copy this)

The full diagnostic loop, from "it's slow" to a defensible decision:

1. **Profile end-to-end under realistic load.** `perf record` / VTune / Instruments on the real workload, not a toy. Identify the top regions by self time. Write down each candidate's percentage of total runtime — this is your Amdahl ceiling.
2. **Characterize the hot region with counters.** `perf stat` (or `perf stat --topdown`, or `toplev`, or VTune's microarchitecture view) scoped to the region or the process. Record: IPC, top-down bucket split, LLC miss rate, dTLB miss rate, branch miss rate. Classify: memory-bound / core-bound / frontend-bound / bad-speculation.
3. **If memory-bound, localize.** Sampling on cache-miss events (`perf record -e cache-misses` or the vendor equivalent) to find the exact loops and lines. If multi-threaded, run `perf c2c` (or inspect HITM events) to rule false sharing in or out.
4. **Compute the roofline bound by hand.** Estimate bytes the region must move (working set × passes, or elements × stride-wasted lines — Lesson 4 math). Divide by your machine's memory bandwidth (measure it once with a known streaming benchmark such as STREAM, or take the vendor spec with a grain of salt). Compare with measured time. Near the bound → only algorithmic intensity changes help. Far from it → a locality fix has headroom, and the gap sizes the prize.
5. **Pick the cheapest plausible intervention** from the cost ladder (interchange/sort/padding before SoA/tiling/arenas).
6. **Microbenchmark it honestly.** Use a real harness (Google Benchmark, JMH, Criterion, or hyperfine for whole programs). Prevent dead-code elimination. Decide warm vs. cold cache and construct that state deliberately. Pin the core. Multiple repetitions; report min and percentiles. Check that the effect survives re-linking and a re-run on another day.
7. **Confirm end-to-end.** Re-run step 1 with the fix in place, under the same realistic load. The counters should move in the predicted direction (fewer LLC misses, higher IPC) *and* wall-clock should improve by roughly the Amdahl-scaled amount. If counters moved but wall-clock didn't, the region wasn't the bottleneck it appeared to be — revert and re-profile.
8. **Ship with a guard.** Commit the benchmark; add it to CI if the win matters; document the invariant the optimization depends on next to the code.
9. **Write down the decision either way.** "Measured, memory-bound, near roofline, not worth restructuring" recorded in a comment or ADR is as valuable as a fix — it stops the next engineer from re-doing the investigation or, worse, doing the surgery you correctly declined.

## Produce the artifact

**Artifact: a one-page performance verdict memo, backed by counter data, for a loop you diagnose yourself.**

Take two implementations you already have from earlier lessons — the row-major vs. column-major matrix sum from Lesson 4 is ideal (any language with real arrays; use a matrix comfortably larger than your LLC). Then:

1. **Collect counters for both versions.** On Linux: `perf stat -e cycles,instructions,cache-references,cache-misses,dTLB-load-misses ./a.out` (add `LLC-load-misses` if your machine exposes it). On Windows, use Intel VTune or AMD uProf's equivalent summary view; on macOS, Instruments' CPU Counters template. Record the raw numbers in a table: cycles, instructions, IPC, miss counts for each version.
2. **Do the roofline arithmetic by hand.** Compute the bytes each version *must* move (rows × cols × element size for the row-major pass; work out the line-waste multiplier for the column-major pass using Lesson 4's stride math). Estimate your machine's bandwidth (run a streaming benchmark once, or use the spec sheet and say so). Derive a lower-bound runtime for each and compare with measured.
3. **Write the verdict memo** (one page, in the file with your results): (a) which top-down bucket / bottleneck each version lives in, with the counter evidence; (b) how close each is to its roofline bound; (c) the ruling — is the fix worth it here, and *what evidence would have to change* for the ruling to flip; (d) one sentence on what a naive microbenchmark of this loop would have gotten wrong (cache warmth? prefetcher? DCE?).
4. **Stress-test your own honesty:** run the measurement three separate times, including after a rebuild. Note the spread in your memo. If the spread is a meaningful fraction of the effect you measured, say so — that sentence is the mark of someone who has internalized this lesson.

You have completed the rung when your memo could convince a skeptical senior engineer — numbers, bound, ruling, and confessed uncertainty — without them needing to trust your intuition at any step.

## Pitfalls

- **Optimizing from a profile of the wrong workload.** Counters are honest about the run you gave them; if that run isn't representative (tiny test data that fits in L2, single-threaded run of a contended production path), every downstream decision inherits the lie.
- **Treating one number as the truth.** A single benchmark run is a sample from a distribution shaped by frequency scaling, scheduling, layout accidents, and cache state. Report distributions; trust effects that survive repetition and re-linking.
- **Trusting the mean.** Noise is one-sided — interference only ever adds time. The minimum and low percentiles are usually closer to the code's intrinsic cost; the mean smears interference into your estimate.
- **Benchmarking with the predictor and cache pre-trained into perfection.** Tight-loop repetition creates a warm, trained micro-world (Lessons 3 and 6) that production never sees. Decide warm-vs-cold explicitly and construct it.
- **Counter misdirection: high miss counts that don't matter.** Misses that overlap with other work (independent loads in flight, prefetched ahead of use) cost far less than serialized dependent misses. This is why top-down "memory bound *stall* accounting" beats raw miss counts: it charges only for cycles actually lost.
- **Declaring victory on counters instead of wall clock.** Halving LLC misses while runtime stays flat means the misses weren't on the critical path. The end-to-end number is the only one users experience.
- **Doing the expensive surgery first.** SoA conversions and tiled kernels are permanent complexity. The cost ladder exists so you try loop interchange and a sort before you rewrite the data model.
- **Skipping the written verdict.** An unrecorded "not worth it" gets re-litigated — or silently reversed — by the next person. The memo is part of the fix.
- **Letting "measure first" rot into "design carelessly."** The measurement gate applies to optimization surgery on existing code, not to choosing sane layouts at design time. Contiguous, lean, order-of-memory defaults are free at design time and unaffordable to retrofit.

## Terms used

- **PMU (performance monitoring unit)** — on-chip hardware that counts microarchitectural events (misses, mispredicts, cycles) with negligible overhead.
- **Hardware performance counters** — the programmable registers inside the PMU; read via tools like `perf`, VTune, uProf, Instruments.
- **Counting vs. sampling** — reading event totals for a run vs. interrupting every N events to record where they happen.
- **IPC (instructions per cycle)** — retired instructions divided by cycles; a first-order health meter (low IPC on a superscalar core usually means stalls, and long stalls usually mean memory).
- **Top-down microarchitecture analysis (TMA)** — Yasin's methodology classifying pipeline slots into retiring / bad speculation / frontend-bound / backend-bound, with memory-bound broken out by hierarchy level.
- **HITM / `perf c2c`** — a load serviced from a Modified line in another core's cache, and the Linux tool that uses such events to expose false sharing.
- **Arithmetic intensity** — operations performed per byte of memory traffic; the x-axis of the roofline.
- **Roofline model** — Williams/Waterman/Patterson's log-log plot of attainable performance vs. arithmetic intensity: a bandwidth diagonal meeting a compute ceiling; your kernel's bound is the roof above its intensity.
- **Memory-bound / compute-bound** — limited by data movement vs. limited by execution throughput; the roofline's two regimes.
- **Dead-code elimination (in benchmarking)** — the compiler removing computation whose result is unused, silently voiding a benchmark; defeated by harness blackhole mechanisms.
- **Pointer-chase latency benchmark** — measuring true memory latency via a dependent chain of loads through a randomized permutation, so prefetching and overlap cannot hide the latency.
- **Amdahl's law** — total speedup is capped by the optimized region's share of total runtime.

## Going deeper

- **Samuel Williams, Andrew Waterman, David Patterson — "Roofline: An Insightful Visual Performance Model for Multicore Architectures"** (Communications of the ACM, 2009). The original roofline paper; short and readable.
- **Ahmad Yasin — "A Top-Down Method for Performance Analysis and Counters Architecture"** (IEEE ISPASS 2014). The TMA methodology that `perf --topdown`, toplev, and VTune implement.
- **Todd Mytkowicz, Amer Diwan, Matthias Hauswirth, Peter Sweeney — "Producing Wrong Data Without Doing Anything Obviously Wrong!"** (ASPLOS 2009). The canonical demonstration that layout accidents (link order, environment size) can dominate measured effects.
- **Emery Berger — "Performance Matters"** (Strange Loop 2019 talk) and the **Stabilizer** and **Coz** papers — layout randomization for trustworthy measurement, and causal profiling for finding what *actually* moves end-to-end time.
- **Brendan Gregg — *Systems Performance* (2nd ed.)** — the full-stack measurement methodology book; the USE method, `perf` in depth, and the discipline of workload characterization before tuning.
- **Ulrich Drepper — "What Every Programmer Should Know About Memory" (2007), Section 7** — the memory-profiling and measurement section of this guide's founding document, including the pointer-chase methodology behind its latency curves.
- **Chandler Carruth — "Tuning C++: Benchmarks, and CPUs, and Compilers! Oh My!"** (CppCon 2015) — the classic talk on microbenchmark traps and defeating the optimizer honestly.
- **Andi Kleen — pmu-tools / `toplev`** (GitHub) — the practical open-source implementation of full TMA on Linux.
- **Hennessy & Patterson — *Computer Architecture: A Quantitative Approach*** — the book whose title is this lesson's thesis; Chapter 1's principles of measurement and Amdahl's law frame everything here.
- **Donald Knuth — "Structured Programming with go to Statements"** (Computing Surveys, 1974) — the source of the "premature optimization" quote *and* its neglected "critical 3%" continuation.

## Check yourself

1. Your profiler shows a hot loop with IPC of 0.4 on a wide out-of-order core. What is the most likely cause, and which two counter families would you check next to confirm the diagnosis and localize it?
2. Explain arithmetic intensity and how the roofline model uses it to decide whether a kernel can benefit from locality optimization at all. What does it mean if a kernel is already sitting on the roof?
3. Why do serious memory-latency benchmarks use pointer chasing through a randomized permutation instead of striding through an array? Name the two pieces of hardware from earlier lessons that would corrupt the naive version.
4. A colleague's microbenchmark shows their SoA rewrite is 40% faster than the AoS original, so they want to merge the subsystem-wide change. Give three specific reasons the 40% might not survive contact with production, and state what evidence you'd require before merging.
5. When is it correct to apply hierarchy-friendly design *without* measuring first, and why doesn't that contradict "measure, then judge"?

<details><summary>Answers</summary>

1. IPC far below 1 on a superscalar core means the pipeline is mostly stalled, and the dominant cause of long stalls is waiting on memory. Confirm with top-down analysis (expect a large backend/memory-bound bucket — this distinguishes memory stalls from dependency chains or frontend starvation), then localize with sampling on cache-miss events (e.g., `perf record -e cache-misses`) to find the exact loops/lines; check dTLB misses too if the access pattern is scattered.
2. Arithmetic intensity is operations per byte of memory traffic. The roofline plots two machine ceilings — memory bandwidth (a diagonal that scales with intensity) and peak compute (a flat line) — and the roof above your kernel's intensity is its maximum attainable speed. Low-intensity kernels are memory-bound; high-intensity ones compute-bound. A kernel already on the roof has no optimization headroom for its current form: only changing the algorithm to alter its intensity (e.g., tiling to increase reuse) or faster hardware can help.
3. In a pointer chase, each load's address depends on the previous load's returned data, so loads cannot be issued in parallel or predicted ahead — you measure true serialized latency. Striding is defeated by (a) the hardware prefetcher, which detects the stride and fetches ahead, hiding latency, and (b) out-of-order execution overlapping independent loads — together turning a latency measurement into a bandwidth measurement. Randomizing the permutation additionally defeats stride detection.
4. (a) The microbenchmark ran warm — data resident in cache, branch predictor trained — while production may run the code cache-cold with the working set evicted between calls; (b) Amdahl's law: 40% on that function only matters in proportion to its share of end-to-end runtime, which may be small; (c) measurement accidents — layout/alignment effects, frequency scaling, single-run noise — can fabricate or inflate differences (Mytkowicz et al.), and the microbenchmark also excludes production effects like LLC contention from co-running threads. Require: end-to-end measurement under realistic load showing wall-clock improvement, counter evidence moving in the predicted direction, and the effect surviving repeated runs/rebuilds — weighed against the permanent interface cost of the SoA change.
5. At design time, when the code doesn't exist yet: choosing contiguous arrays over node-based structures, lean structs, and memory-order iteration costs nothing extra to write and avoids needing surgery later. "Measure, then judge" gates *retrofitted optimization* — expensive, complexity-adding changes to working code — not sane defaults. Measurement is the blood test before surgery; it was never an argument for designing hostile layouts and waiting for the profiler to complain.

</details>

## TL;DR

- The PMU counts the hierarchy's events for free; `perf stat`/VTune-style tools read it. IPC is the first health check: far below 1 on a wide core usually means memory stalls.
- Top-down analysis (TMA) classifies pipeline slots — retiring / bad speculation / frontend / backend — and splits backend into core-bound vs. memory-bound by level. It routes you to the *right* fix; raw miss counts alone can mislead because overlapped misses are cheap and serialized ones are not.
- `perf c2c` / HITM events are the specific detector for Lesson 8's false sharing.
- The roofline model: plot machine bandwidth and compute ceilings vs. arithmetic intensity (ops per byte); the roof above your kernel's intensity is its speed limit. On the roof → only algorithmic intensity changes help. Far below → locality work has headroom, and the gap sizes the prize.
- Microbenchmarks lie by default: dead-code elimination, warm caches, trained predictors, active prefetchers, frequency scaling, and layout accidents (Mytkowicz et al.) all fabricate results. Use a real harness, construct cache state deliberately, report distributions, and demand effects survive rebuilds.
- Latency is measured by pointer chasing a random permutation — a dependent chain nothing can prefetch or overlap.
- Judgment sequence: hot? (Amdahl) → memory-bound? (top-down) → headroom? (roofline) → cheapest fix first (interchange/sort/padding before SoA/tiling/arenas) → confirm end-to-end → ship with a CI guard and a written verdict.
- Counters moving without wall-clock moving means you fixed a non-bottleneck; revert and re-profile.
- Measurement gates optimization surgery on existing code; it does not excuse hostile layouts at design time. Knuth's "critical 3%" is found with counters, bounded with the roofline, and declined — in writing — when the paperwork outweighs the prize.
