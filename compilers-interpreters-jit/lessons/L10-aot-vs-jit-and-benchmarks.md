# AOT vs JIT and Why Microbenchmarks Lie

> The last rung: reason like an architect about startup vs warmup vs peak throughput, and learn the specific mechanisms by which microbenchmarks produce confident, wrong answers.

**Tier:** 10/10 - Performance Architect | **Lesson handle:** `aot-vs-jit-and-benchmarks`

## Intuition

Think of two chefs entering a cooking competition.

The **AOT chef** spent the week before the competition prepping. Every sauce is reduced, every vegetable is julienned, every station is laid out. The moment the clock starts, plates go out. But all that prep was done blind — the chef guessed what the judges would order. If the judges ask for something off-menu, there's no time to adapt; the prep is frozen.

The **JIT chef** shows up with raw ingredients and a knife. The first few plates are slow — embarrassingly slow — because the chef is prepping *while* cooking. But this chef watches the judges eat. "They're ignoring the garnish. They keep asking for more of the spicy one." By the second hour, the JIT chef has reorganized the entire kitchen around what the judges *actually* want, and plates are flying out faster than the AOT chef could ever manage — because the AOT chef optimized for a guess, and the JIT chef optimized for reality.

Now the punchline that makes this lesson necessary: a food critic walks in, tastes **one bite from each kitchen in the first five minutes**, and publishes a definitive ranking.

That critic is a microbenchmark. The first five minutes measure the AOT chef's prep and the JIT chef's chaos. The ranking is real data — and it tells you almost nothing about a full dinner service. Every lie microbenchmarks tell is some version of this: measuring a window of execution that doesn't represent the execution you actually care about, of a system that is actively watching you measure it.

## What's actually happening

You've built the whole gearbox by now: a tree-walker (lesson 4), a bytecode VM (lesson 5), and you understand how a JIT layers speculative machine code on top (lessons 6–9). This lesson is about the *decision layer above all of that*: when do you want compilation to happen, and how do you measure any of it without fooling yourself?

### The three currencies: startup, warmup, peak

Every execution strategy is a trade across three distinct costs, and conflating them is the root architectural error.

- **Startup** — time from "process launched" to "first useful work done." AOT-compiled binaries win here almost by definition: the machine code already exists on disk. A JIT-based runtime has to load, parse or verify its input, initialize its tiers, and begin executing in its slowest tier.
- **Warmup** — time from "first useful work" to "steady-state performance." This is the JIT's tuition period: profiling counters ticking up, type feedback accumulating in inline caches (lesson 8), hot functions climbing the tiers (lessons 6–7). During warmup, the system is *spending* CPU on compilation in the hope of *earning* it back later.
- **Peak throughput** — sustained performance once everything hot has been compiled at the top tier. Here the JIT holds a structural advantage it can (not must) cash in: it optimizes against *observed* behavior — the actual types that flowed, the actual branches taken, the actual call targets — while an AOT compiler optimizes against *all possible* behavior, or against a profile gathered on some earlier, possibly unrepresentative run.

The architect's question is never "which is faster?" It is "**which currency does my deployment actually spend?**"

| Workload shape | Dominant currency | Favors | Why |
|---|---|---|---|
| CLI tool, serverless cold start | Startup | AOT | Process may live milliseconds; JIT never earns back its tuition |
| Long-running server | Peak throughput | JIT (or profile-guided AOT) | Hours of runtime amortize any warmup; specialization to live traffic pays |
| Short-lived batch job | Startup + warmup | AOT or a fast baseline tier | The job may end before the top JIT tier ever fires |
| Interactive UI (page load, app launch) | Startup, then responsiveness | Tiered JIT | Users feel the first 100ms and the steady state; tiers serve both |
| Memory-constrained environment | None of the above — footprint | AOT | A JIT carries its compiler, profiler, IR, and multiple code versions in RAM |
| Platform forbidding runtime codegen (e.g., iOS apps) | N/A — policy | AOT / interpreter | JITs need writable-then-executable memory; some platforms disallow it for third-party code |

**The table is the decision: pick the strategy by which currency your deployment actually spends, not by any single "X is faster than Y" claim.**

### Why the JIT can win peak — and why "can" is doing real work

A JIT's structural advantages at peak are exactly the mechanisms from lessons 6–9:

1. **Speculation on observed types.** An inline cache that has seen only one shape lets the JIT compile a property access as a check-plus-load instead of a hash lookup. AOT compilers for dynamic languages cannot do this without whole-program analysis or profiles.
2. **Speculative inlining across dynamic calls.** If the call site has one observed target, inline it, guard it, and unlock every downstream optimization inlining enables.
3. **Optimizing across the actual configuration.** Flags read at startup, plugins loaded, feature toggles — a JIT sees their runtime values and can constant-fold entire branches away. AOT sees variables.
4. **Deopt as a safety net.** The JIT can be aggressive *because* it can bail out (lesson 9). An AOT compiler must be correct for every input forever, which forces conservatism.

But the JIT also pays structural taxes: compilation happens on your CPU at runtime; profiling instrumentation costs even in the baseline tiers; multiple compiled versions of code plus profiling metadata inflate memory; and performance becomes *less predictable* — the same program can run at visibly different speeds depending on what warmed up in what order, whether a deopt storm hit, whether a megamorphic site poisoned an inline cache.

AOT's mirror-image virtue is **determinism**: the code that runs is the code that shipped. No warmup cliff, no deopt, no performance dependent on input order. For latency-sensitive systems, predictable-and-slightly-slower routinely beats fast-on-average-with-cliffs.

### The middle of the spectrum

The AOT/JIT line is as blurry as the compiler/interpreter line from lesson 1, and real systems live in the middle:

- **Profile-guided optimization (PGO):** run the AOT-compiled program on representative input, record a profile, recompile using it. This buys AOT some of the JIT's "optimize for reality" advantage — but only for the reality captured in the profile. If production traffic drifts from the profiling run, the optimizations quietly stop matching.
- **AOT with closed-world assumptions:** ahead-of-time native compilation of traditionally-JIT languages (GraalVM Native Image for Java is the canonical example) trades away dynamic loading and some reflection freedom for fast startup and low footprint — a re-spend of the three currencies, not a free win.
- **Snapshotting and caching:** V8 uses heap snapshots to skip re-initializing built-ins, and engines cache bytecode and even optimized code between runs — attacking warmup without giving up JIT peak.
- **Baseline-only strategies:** ship a fast non-optimizing compiler (a Sparkplug-like tier, lesson 7) and skip the expensive tiers where warmup can't be amortized.

The lesson: **AOT vs JIT is not a binary. It's a dial over when compilation work happens and what information it gets to use.**

### Why microbenchmarks lie: the specific mechanisms

Now the second half of the rung. A microbenchmark is a tiny loop timed in isolation. Against a modern JIT runtime, it fails in *specific, nameable* ways. Learn the names and you can spot each failure in the wild.

**Lie 1: Dead-code elimination — you benchmarked nothing.**
Your loop computes a value nobody reads. An optimizing tier proves the result unused and deletes the computation — possibly the whole loop. You then publish an astonishing throughput number for code that no longer exists. The fix is *sinking* results: accumulate them, write them somewhere the compiler must treat as observable, or use a benchmark harness's blackhole facility. This is the most common microbenchmark death, and it flatters exactly the systems with the best optimizers.

**Lie 2: Constant folding — you benchmarked a lookup table.**
Your inputs are compile-time (or JIT-observable) constants. The optimizer computes the answer once and your loop measures "load precomputed constant." Real code gets unpredictable inputs. Fix: source inputs from something the compiler cannot see through — read them from state initialized outside the measured region, in a way that stays opaque.

**Lie 3: Unrepresentative type feedback — the monomorphic mirage.**
This is the deep, engine-specific lie, and lessons 8–9 armed you to see it. Your microbenchmark calls the function with *one* shape of input, so every inline cache goes monomorphic and the JIT compiles the fastest possible specialization. In production, that same call site sees five shapes, goes megamorphic, and runs a fundamentally different (slower) code path. The microbenchmark wasn't noisy — it was *precisely measuring a different program* than the one production runs. The reverse also happens: benchmark harnesses that run many workloads through one shared harness function can poison its inline caches into megamorphism, making everything look uniformly slow.

**Lie 4: Warmup mismeasured — or assumed.**
Include the first iterations and you're averaging interpreter, baseline tier, and optimized code into one meaningless number. Exclude "warmup" naively and you assume the system reaches a steady state at all. The empirical study *Virtual Machine Warmup Blows Hot and Cold* (Barrett, Bolz-Tereick, Diekmann, Hughes, Tratt; OOPSLA 2017) tested that assumption across major VMs and found that a substantial fraction of benchmark/VM pairs never stabilize the way "warmup then steady state" folklore predicts — some slow down over time, some oscillate indefinitely. The honest response is not a magic warmup count; it's *plotting the per-iteration time series and looking at it*.

**Lie 5: OSR distortion.**
A single long-running hot loop gets optimized via on-stack replacement (lesson 6). OSR-compiled loops can be optimized differently than the same code entered through a normal function call — the compiler enters the loop mid-flight with less context. A microbenchmark structured as one giant loop may measure the OSR-flavored compilation of code that production always enters through regular calls. Fix: put the measured work in a function called many times, not one loop iterated forever.

**Lie 6: Environmental noise wearing a lab coat.**
GC pauses landing inside (or conveniently outside) your timing window; CPU frequency scaling and thermal throttling; other processes; the allocator having a warm heap for whichever variant ran second. Run order alone can flip a comparison's winner. Fixes: interleave and randomize run order, use fresh processes per configuration, run many iterations, and report distributions — not a single mean. *Statistically Rigorous Java Performance Evaluation* (Georges, Buytaert, Eeckhout; OOPSLA 2007) showed that prevailing "best practice" methodologies could yield contradictory conclusions from the same data, and argued for confidence intervals over point numbers.

**Lie 7: The harness measures itself.**
Timer-call overhead around a nanosecond-scale operation; the loop counter and branch dominating the loop body; the benchmark framework's own indirection getting inlined (or not) differently per variant. If the thing you measure is smaller than the machinery measuring it, you have a machinery benchmark.

```mermaid
flowchart TD
    A[Suspicious benchmark number] --> B{Is the result of the\nmeasured work consumed?}
    B -- No --> DCE[Lie: dead-code elimination\nSink the result / blackhole it]
    B -- Yes --> C{Are inputs opaque\nto the compiler?}
    C -- No --> CF[Lie: constant folding\nFeed runtime-varying inputs]
    C -- Yes --> D{Does the benchmark see the\nsame type/shape mix as production?}
    D -- No --> IC[Lie: monomorphic mirage\nReplay production-shaped inputs]
    D -- Yes --> E{Did you plot per-iteration\ntimes over the full run?}
    E -- No --> W[Lie: warmup assumed\nPlot the time series first]
    E -- Yes --> F{One giant loop?}
    F -- Yes --> OSR[Lie: OSR-flavored code\nCall a function many times instead]
    F -- No --> G{Multiple runs, randomized order,\ndistribution reported?}
    G -- No --> N[Lie: environmental noise\nFresh processes, interleave, report spread]
    G -- Yes --> OK[Number may be meaningful\n...for this workload, on this machine]
```

**Triage a benchmark claim by walking these gates in order — most numbers die at the first two.**

### The lifecycle you are actually sampling

Every timing you take is a sample from somewhere on this lifecycle, and honesty means knowing where:

```mermaid
stateDiagram-v2
    [*] --> Startup: process launch
    Startup --> ColdExecution: first code runs\n(interpreter / baseline)
    ColdExecution --> Warming: profiling accumulates,\nhot code tiers up
    Warming --> Steady: hot set compiled\nat top tier
    Steady --> Warming: deopt storm /\nphase change in workload
    Warming --> Steady: re-optimize with\nnew feedback
    Steady --> [*]: process exit
    ColdExecution --> [*]: short-lived process exits\nbefore ever warming
```

**A benchmark number is meaningless until you can point at which state of this lifecycle it sampled — and short-lived processes may live and die entirely in the cold states.**

Note the `Steady --> Warming` back-edge: steady state is not permanent. A workload phase change (the nightly batch job starts, a new request type arrives) can invalidate speculation, trigger deopts, and send the system back into warmup. Long-running-server benchmarks that never exercise a phase change overstate stability.

> **Common misconception:** "Microbenchmarks are just noisy — run them longer and the truth averages out." No. Noise averages out; *bias does not*. Dead-code elimination, constant folding, and monomorphic inline caches are not noise — they are the runtime systematically executing a different program than the one production runs. A biased benchmark run for a million iterations gives you the wrong answer with beautiful error bars. More repetition tightens your confidence interval around the wrong value.

### What honest measurement looks like

Flip each lie into a design rule and you get the honest-benchmark checklist:

1. **Decide which currency you're measuring** — startup, warmup, or peak — and design a separate measurement for each. One number cannot report three currencies.
2. **Benchmark the workload, not the operation**, whenever the decision is architectural. Operation-level microbenchmarks are for *explaining* differences you already observed at workload level, not for discovering them.
3. **Sink every result; make every input opaque.**
4. **Feed production-shaped data** — the real mix of types, shapes, sizes, and orderings, because lesson 8 taught you the engine specializes to exactly that mix.
5. **Plot per-iteration times for the full run** before summarizing anything. The shape of the curve (flat? still descending? sawtooth? bimodal?) is more informative than any statistic derived from it.
6. **Multiple fresh processes per configuration, randomized/interleaved order, distributions reported** (median and spread, not just mean — means are hostage to GC outliers).
7. **In JS land, use engine tooling to verify what actually ran:** the deopt/IC tracing flags from lesson 9 tell you whether the benchmarked code was optimized, deoptimized, or quietly running in the interpreter the whole time.
8. **State the scope of the claim.** An honest conclusion sounds like: "On this machine, this engine version, this input distribution, steady-state median of X differs from Y by Z%." Anything broader is extrapolation, and engine updates routinely invalidate it — this is why V8 retired the Octane benchmark suite in 2017, publicly noting that engines (V8 included) had accumulated optimizations tuned to Octane's specific code patterns that didn't help, and sometimes hurt, real web pages. Even the engine vendors got benchmark-gamed by their own suite. That episode, plus Goodhart's law, is the whole story: **when a benchmark becomes a target, it stops measuring what you cared about.**

## The workflow (copy this)

When you face a "which is faster / which strategy" question, run this procedure:

1. **Name the deployment's dominant currency.** Short-lived process? Startup. Server? Peak plus tail latency. Interactive? Startup and responsiveness. Write it down; it decides everything downstream. → *verify:* you can state in one sentence which currency wins ties.
2. **Choose the measurement level.** Architectural decision → macro/workload benchmark. Explaining a known regression → microbenchmark of the suspect operation, with the lies defended against. → *verify:* the benchmark's shape matches the question's shape.
3. **Build the harness against the checklist:** results sunk, inputs opaque, production-shaped data, function-call structure (not one mega-loop), fresh process per configuration.
4. **Run and plot the per-iteration time series first.** Classify the curve: flat after descent (steady state reached), still descending (undermeasured), sawtooth (GC or deopt cycling), bimodal (two code paths — investigate with IC/deopt tracing). Only after classifying may you summarize.
5. **Summarize as distributions** — median, percentiles, spread — across multiple process runs with randomized order.
6. **Cross-examine with runtime tooling:** confirm the hot code actually reached the tier you think you measured; check for deopts and megamorphic ICs inside the measured region.
7. **Write the claim with its scope attached** (machine, runtime version, input distribution, lifecycle phase). If the sentence feels too hedged, that's the correct amount of hedging.

## Produce the artifact

Your running artifact is the tiny language with two engines: the tree-walking interpreter (lesson 4) and the bytecode VM (lesson 5). You will now benchmark them against each other *honestly*, and produce a one-page benchmark report — the Performance Architect's proof.

**Part 1 — the naive benchmark (build the lie on purpose).**
Write a script that runs one workload program (e.g., the recursive-fibonacci or loop-heavy program you've used throughout) once through each engine, timed with a single start/stop timestamp, and prints two numbers. Note the winner. This is your control: the food critic's one bite.

**Part 2 — the honest benchmark.**
Rebuild the measurement following the workflow:

- Run each engine in a **fresh process** per trial, multiple trials, alternating order.
- Inside each process, execute the workload **many times in a loop of function calls**, recording per-iteration wall time into an array; **consume each result** (accumulate outputs and print the accumulator at the end so nothing can be argued away as dead).
- Emit the per-iteration series as CSV.
- **Plot both series** (any plotting tool). Classify each curve. Your tree-walker and VM are not JITs — but you are running them *on* one (Node/V8 if your implementation language is JS), so the curves will still show V8 warming up on your interpreter's own hot loops: your dispatch loop is the code being tiered up. Seeing your own interpreter get JIT-compiled underneath you is the point.
- Report **median and spread** per engine, per lifecycle phase (early iterations vs late iterations), not one number.

**Part 3 — the report.**
One page, four sections: (1) the naive numbers and the honest numbers side by side, with the naive methodology's specific lies named; (2) the two time-series plots with the curve shapes classified; (3) the scoped claim ("on this machine, engine X's steady-state median is …"); (4) one paragraph answering: *for which deployment shape would the tree-walker still be the right choice despite losing on peak?* (Hint: revisit the startup currency — the VM pays a compile-to-bytecode cost before its first instruction runs.)

Done when: the report exists, the naive and honest benchmarks disagree in some meaningful way (magnitude, stability, or even winner in early iterations), and you can explain the disagreement using the named lies. That explanation *is* the rung.

## Pitfalls

- **Reporting one number for a three-currency question.** "Engine A is 2x faster" without saying startup/warmup/peak is not a finding; it's a slogan.
- **Trusting a benchmark you didn't watch warm up.** If you never plotted the time series, you don't know what phase you sampled. Summary statistics computed over an unexamined series launder bias into precision.
- **Letting the optimizer delete your benchmark.** Any measured computation whose result is provably unused is a candidate for elimination. Sink everything.
- **Benchmarking monomorphic code to predict polymorphic production.** The engine compiled a different program for your benchmark than it will for your users. Feed the real shape mix.
- **Averaging across lifecycle phases.** A mean over interpreter iterations and optimized iterations describes neither.
- **Assuming steady state exists.** Some benchmark/VM pairs oscillate or degrade indefinitely (the OOPSLA 2017 warmup study's core finding). Check, don't assume.
- **Comparing across machines, versions, or flags and attributing the difference to the code.** Engine version bumps alone can move results; scope every claim.
- **Goodhart-ing yourself.** Once you start optimizing your program to improve *the benchmark's* number, verify the benchmark still tracks the user-visible metric it was a proxy for. V8's own Octane retirement is the cautionary tale.
- **Extrapolating microbenchmark ratios to application speedups.** A 3x win on an operation that is 2% of the profile is a ~2% win, best case. Amdahl's law is undefeated.

## Terms used

- **AOT (ahead-of-time) compilation** — translating a program to machine code before it ships/runs, with no runtime compilation.
- **JIT (just-in-time) compilation** — compiling at runtime, using observed behavior to guide optimization.
- **Startup / warmup / peak throughput** — the three cost currencies: time to first work, time from first work to stable performance, and the stable performance itself.
- **Steady state** — the (hoped-for) phase where hot code is fully optimized and per-iteration performance is stable; not guaranteed to exist.
- **Profile-guided optimization (PGO)** — AOT compilation informed by a profile recorded from an earlier run.
- **Dead-code elimination (DCE)** — optimizer removal of computation whose result is never used; benchmark killer #1.
- **Constant folding** — computing constant expressions at compile time; benchmark killer #2.
- **Result sinking / blackhole** — forcing a benchmark result to be observable so DCE can't remove the work.
- **Monomorphic mirage** — a microbenchmark whose single input shape produces monomorphic inline caches and thus faster compiled code than production's mixed shapes will ever see.
- **OSR (on-stack replacement)** — swapping optimized code into a running loop; can produce differently-optimized code than normal function entry.
- **Goodhart's law** — when a measure becomes a target, it ceases to be a good measure; the fate of every long-lived benchmark suite.
- **Macro/workload benchmark** — a benchmark that exercises a realistic end-to-end workload rather than one isolated operation.

## Going deeper

- **Robert Nystrom, *Crafting Interpreters*** — the closing chapters of Part III discuss performance and measurement for the bytecode VM you built; Nystrom's benchmarking commentary is a model of appropriately-scoped claims.
- **Barrett, Bolz-Tereick, Diekmann, Hughes, Tratt — "Virtual Machine Warmup Blows Hot and Cold" (OOPSLA 2017)** — the empirical demolition of the "warmup then steady state" assumption across major VMs; read it before you ever discard "warmup iterations" again.
- **Georges, Buytaert, Eeckhout — "Statistically Rigorous Java Performance Evaluation" (OOPSLA 2007)** — why point numbers mislead and how to report managed-runtime performance with confidence intervals.
- **Aleksey Shipilëv — JMH (Java Microbenchmark Harness) and its sample suite** — the JMH samples are an annotated museum of microbenchmark lies (DCE, folding, loop hoisting) and their defenses; the concepts transfer directly to JS even though the tool is Java's.
- **The V8 blog — "Retiring Octane" (2017)** — the engine team's own account of a benchmark suite becoming a Goodhart target, with examples of Octane-tuned optimizations that didn't serve real pages.
- **V8 blog posts on Sparkplug, Maglev, and snapshots** — primary sources on how the tier system and startup engineering respend the three currencies (continuity with lesson 7).
- **SICP, chapter 4** — for the conceptual bookend: the metacircular evaluator is the maximally-late-bound end of the compilation-timing dial this lesson closed.

## Check yourself

1. Name the three performance currencies and, for each, one deployment shape where it dominates the AOT-vs-JIT decision.
2. Explain the *mechanism* by which a JIT can beat AOT-compiled code at peak throughput on a dynamic language — and name two structural taxes the JIT pays for that possibility.
3. A colleague's microbenchmark shows an operation running "faster than a single memory access could possibly be." Which two lies are the leading suspects, and what one change to the harness tests for each?
4. Why does running a biased microbenchmark for ten times longer not make it more truthful? Use the noise-vs-bias distinction.
5. Your benchmark feeds a function objects of one shape; production feeds it objects of six shapes. Using lesson 8's vocabulary, explain why the benchmark measures a different program than production runs.

<details><summary>Answers</summary>

1. **Startup** (time to first useful work) — dominates CLI tools and serverless cold starts. **Warmup** (time to stable performance) — dominates short-lived batch jobs that may exit before the top tier engages. **Peak throughput** (stable optimized performance) — dominates long-running servers, where hours of runtime amortize any warmup cost.
2. The JIT optimizes against *observed* behavior: monomorphic inline caches let it compile property accesses as guard-plus-load, speculatively inline dynamic call sites with one observed target, and constant-fold runtime configuration — all backed by deoptimization as a safety net, so it can be aggressive where AOT must be conservative for all possible inputs. Taxes: compilation and profiling consume runtime CPU; memory footprint grows with multiple code versions plus profiling metadata; and performance becomes less predictable (warmup cliffs, deopt storms, IC-state sensitivity).
3. **Dead-code elimination** (the work was deleted because its result was unused) — test by sinking the result into an accumulator that is printed/consumed, and see if the number collapses to something physical. **Constant folding** (the inputs were compiler-visible constants, so the answer was precomputed) — test by sourcing inputs from state the compiler can't see through, e.g., initialized outside the measured region from runtime data.
4. Repetition shrinks the variance of the estimate — it averages out *noise*. But DCE, folding, monomorphic ICs, and OSR distortion are *bias*: the runtime is systematically executing a different program than production runs. Longer runs converge more tightly on the biased value — the wrong answer with better error bars.
5. With one shape, every inline cache at the function's property accesses goes and stays **monomorphic**, so the optimizing tier compiles shape-check-plus-direct-load fast paths. With six shapes, those sites go polymorphic or **megamorphic**, and the engine emits fundamentally different code — cascading checks or generic lookups — and may abandon some speculation entirely. The benchmark and production therefore execute different machine code for the same source; the benchmark's number describes code production will never run.

</details>

## TL;DR

- AOT vs JIT is a dial over *when* compilation happens and *what information it gets*, traded across three currencies: **startup, warmup, peak throughput**.
- Pick the strategy by your deployment's dominant currency: short-lived → AOT/fast baseline; long-running → JIT or PGO; memory- or policy-constrained → AOT.
- JITs can beat AOT at peak by specializing to observed types, call targets, and configuration — paid for with runtime compile cost, memory, and unpredictability; AOT's counter-virtue is determinism.
- The middle is real: PGO, closed-world native images, snapshots, and code caching all re-spend the currencies.
- Microbenchmarks lie by *mechanism*, not just noise: dead-code elimination, constant folding, monomorphic-IC mirage, mismeasured warmup, OSR distortion, environmental noise, and self-measuring harnesses.
- Bias does not average out — longer runs of a biased benchmark give the wrong answer with tighter error bars.
- Honest method: name the currency, sink results, opaque inputs, production-shaped data, plot the per-iteration series before summarizing, fresh processes in randomized order, report distributions, verify with deopt/IC tracing, and scope every claim.
- Steady state is an assumption, not a law — some VM/benchmark pairs never stabilize (OOPSLA 2017 warmup study).
- When a benchmark becomes a target it stops measuring what you cared about — V8 retired its own Octane suite for exactly this.
- Artifact: naive vs honest benchmark of your tree-walker vs bytecode VM, time-series plots, and a scoped one-page report naming the lies the naive version told.
