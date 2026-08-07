# Compilers, Interpreters & JIT: Debugging at Staff Level

> A JIT bug is a machine changing its mind about your code while you watch — this is how you catch it in the act, name the cause, and decide whether to fix the engine's mind or just take the bet off the table.

Debugging in this domain is unlike almost anywhere else in the stack, because the thing executing your code is *not* your code — it's a speculative, self-rewriting engine that runs the same function four different ways over its lifetime and can silently downgrade it back to slow at any moment. Your source didn't change; the machine's opinion of it did. The staff skill here is refusing to debug the source in isolation and instead making the engine narrate its own decisions, then reading that narration like a detective reads a timeline.

## How this layer fails

The failure modes here are specific and they rhyme with the rungs. Learn to recognize them by shape:

- **The deopt loop.** A hot function optimizes, hits a guard failure, deoptimizes, gets hot again, re-optimizes with the *same* doomed assumption, and repeats forever (rung 9). The symptom is a function that's slower than if you'd never optimized it, burning CPU on repeated compilation. This is the single most common serious JIT bug.
- **Silent megamorphism.** A call site or property access sees too many hidden classes and the inline cache gives up, falling back to slow generic lookup (rung 8). Nothing errors, nothing deopts — the code is just quietly 5–20× slower at that site, and it stays that way. This is the *quietest* failure mode and the easiest to miss.
- **Shape forking.** Two code paths build "the same" object but add properties in different orders, so instances end up with different hidden classes (rung 8). Every downstream site that touches those objects degrades toward polymorphic or megamorphic. The bug is at construction; the pain is everywhere the objects are read.
- **Type instability.** A variable, field, or return value flips between types over time — sometimes a small integer, sometimes a double, sometimes `undefined`. It pollutes type feedback and triggers `not a Smi` / `wrong type` deopts (rung 9). Often introduced by a rare input, a nullable field, or arithmetic that occasionally overflows integer range into floats.
- **Warmup masquerading as steady state.** The code isn't broken — it's just being measured before optimization kicked in (rung 10). Common in short-lived processes and in benchmarks. The "bug" is in the measurement, not the code, and chasing it in the code wastes days.
- **Optimizer surprises.** Inlining, dead-code elimination, or type specialization change behavior in ways that look impossible from the source — a benchmark that measures nothing because its result was eliminated, or timing that changes when you add an unrelated line that happens to break an inlining budget (rung 10). Rare, disorienting, and specific to optimizing tiers.

Notice what's *not* here: crashes and wrong answers are vanishingly rare. Engine correctness is extremely well tested. Nearly every bug you'll chase is a *performance* bug where the code is correct but the engine stopped being fast — which is why your instruments are traces and profilers, not a debugger with breakpoints.

## The triage sequence

The first fifteen minutes have an order, and the order matters because each step tells you whether the next step is even worth taking.

1. **Confirm it's CPU, and confirm it's this layer.** Profile first (`node --prof` or the DevTools Performance panel). Before you say "JIT problem," rule out GC (heavy time in the GC bucket → this is an allocation problem, go to the garbage-collection guide), I/O, and time spent in C++ builtins. A huge fraction of "the JIT is slow" reports are actually GC pressure or a hot native call. *Why first:* every downstream tool assumes you already know the hot function; picking the wrong suspect wastes the whole investigation.
2. **Check the tier.** Look at the profiler's optimized-vs-unoptimized breakdown for the hot function. If a hot function is living in the *unoptimized* bucket, that's your headline — it's either never getting promoted or it's deopt-looping. *Why second:* it splits the problem cleanly in two. Unoptimized-when-it-should-be-hot → deopt investigation. Optimized-but-still-slow → shape/IC or algorithmic investigation.
3. **Turn on `--trace-deopt` and count.** For the suspect function, run the realistic workload and cluster the deopt lines by function and reason. One deopt in warmup is healthy. A cluster of the same function deopting in steady state is your bug, and the reason string (`wrong map`, `not a Smi`) is your lead into rung 8 or rung 9. *Why third:* it converts "slow" into a named mechanism with a bytecode offset, and the reason string dictates which specialized tool comes next.

Only after these three do you reach for bytecode dumps, IC traces, or deoptigate — those are precision instruments, useless until you know which function and which mechanism you're chasing.

## Localizing the fault

The core question is always: *how do I cut the search space in half?* This domain has several bisections that are much faster than reading code.

- **Bisect the JIT itself.** Run the workload under `--no-opt`. If it gets *faster*, the optimizer is the culprit — you're in a deopt loop or paying warmup for code that never reaches steady state, and you've just halved the problem to "the optimizing tier." If it gets slower, the optimizer was helping and your bug is elsewhere (megamorphism, algorithm, GC). This one flag routinely saves hours.
- **Bisect by tier, not by line.** The tier breakdown in the profiler already partitions your time. Attack the biggest unoptimized-hot function first; ignore optimized-hot functions unless nothing else explains the time, because an optimized-hot function is usually just doing necessary work.
- **Bisect the input distribution.** JIT bugs are frequently triggered by a *minority* of inputs — the one request that carries a null field, the one array that mixes integers and floats. Split your workload's inputs in half and run each; the half that reproduces the deopt cluster contains the poisoning shape or type. This is how you find the rare input that's polluting type feedback for everything.
- **Bisect construction vs. consumption.** For shape problems, the deopt fires where objects are *read* but the bug is where they're *built*. Localize by asking deoptigate which sites are megamorphic, then trace those object types back to every place they're constructed — the fork is in the constructor set, not the read site.
- **Minimal repro in `d8`.** When you suspect a specific shape or deopt behavior, rebuild it in twenty lines in `d8`, away from the framework. If the isolated version doesn't reproduce, the trigger is an interaction with something you removed — which is itself a bisection result.

## The hard bugs

**The deopt loop.** The nightmare because it *looks* like the engine is trying to help. You corner it by pairing `--trace-opt` and `--trace-deopt` and looking for the same function name alternating between the two streams. The reason string names the doomed assumption; the fix is to make that assumption *stop failing* — stabilize the type, fix the shape, or hoist the polymorphic operation out of the hot path. If the assumption genuinely can't hold (the function truly sees two types), sometimes the right move is to *split the function* so each copy is monomorphic, or to accept baseline and stop the loop with `--no-opt`-style resignation for that path. Engines cap re-optimization attempts to escape the worst loops, but a function bouncing at the cap is still bleeding CPU.

**Silent megamorphism.** The heisenbug of quietness — no error, no deopt, no signal in any log unless you go looking. You corner it with deoptigate or `--trace-ic`, hunting specifically for sites that reached megamorphic state. The trap is that you'll only find it if you *suspect* it, so the tell is a hot site that's correct, never deopts, but is stubbornly slower than its arithmetic justifies. The fix is upstream: reduce the number of distinct shapes flowing through the site, usually by stabilizing how the objects are built.

**Shape forking from property order.** Classic and counterintuitive: two objects with identical properties can have different hidden classes purely because the properties were *added* in different orders (rung 8). The bug hides in constructors and conditional property assignment (`if (x) obj.a = 1`). You corner it with `--trace-maps` or deoptigate showing more hidden classes than you have logical object types. The fix is to always initialize every property, in a fixed order, in one place — so every instance walks the same transition chain.

**Warmup-vs-steady-state deception.** Not a code bug at all, which is exactly why it eats days. The code is fine; you measured it during warmup. You corner it by explicitly separating the phases — warm the function to steady state (forcing optimization with the natives-syntax harness if you need determinism), *then* measure, and compare against the cold number. If the two are wildly different and your production process is short-lived, the "bug" is that steady-state performance is irrelevant to your workload and you should optimize startup instead (rung 10).

**The optimizer surprise.** Rare and disorienting: behavior that changes with an edit that "can't matter." A benchmark reads as instant because the optimizer dead-code-eliminated its unused result; a function gets slower when you add a log line because the added code pushed it past an inlining budget. You corner these by making the result *observable* (so it can't be eliminated) and by checking `--trace-opt` to see whether an inlining decision flipped. The meta-lesson: on optimizing tiers, "this line can't affect performance" is a hypothesis, not a fact.

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"It's slow, so the algorithm is bad."** Often it's a correct O(n) algorithm running unoptimized because of a deopt loop. Check the tier before you rewrite the logic — you may be optimizing an algorithm that was never the problem.
- **"The benchmark says X is faster."** The benchmark may be measuring warmup, or dead-code-eliminating the work, or running an artificially monomorphic loop that production polymorphism will destroy (rung 10). A microbenchmark measures the benchmark. Distrust any speed claim not made against realistic, polymorphic, steady-state data.
- **"The deopt is here, so the bug is here."** The deopt fires where a guard fails — where the object is *read* — but the shape was forked where it was *built*. Chasing the read site leads nowhere; the fix is at construction.
- **"Adding logging made it faster/slower, so my logging is the bottleneck."** More likely you perturbed an inlining decision or changed the timing enough to cross a warmup boundary. The logging is a probe that disturbed the system, not the cause.
- **"GC time means I have a memory leak."** Heavy GC in a JIT-heavy workload is usually *allocation rate*, not a leak — too many short-lived objects, often from a shape problem forcing megamorphic slow paths that allocate. Follow it to the garbage-collection guide, but don't assume "leak."
- **"It's fast on my machine."** Your dev inputs are cleaner and more monomorphic than production's. The shape distribution that triggers megamorphism only exists under real traffic. Reproduce with production-shaped data or you'll conclude there's no bug.

## When to stop debugging

Root-causing a JIT problem can consume an arbitrary amount of time, and a staff engineer knows that a firing incident is not a research project. The judgment call is *mitigate first, understand later* — but do it without destroying the evidence.

**Stabilize when:** the deopt loop or megamorphic site is actively burning production CPU, and you have a mechanical mitigation that doesn't require understanding the exact root cause. The fastest levers: roll back the deploy that introduced the regression (a deopt regression almost always traces to a specific change in how objects are built or typed); or, for a genuinely un-optimizable path, take the JIT out of the equation for that workload rather than fighting it. Startup-bound and short-lived processes sometimes run *better* with optimization dialed down — if the numbers say so, ship that and move on.

**Preserve evidence while you stabilize:**

- **Capture the traces before you roll back.** A `--trace-opt`/`--trace-deopt` log and a profiler capture of the *broken* state are the whole case file. Once you roll back, the reproduction may be gone — take the capture first, roll back second.
- **Save the offending input.** JIT bugs are input-triggered; the request or dataset that poisons type feedback is the reproduction. Log and stash it before it scrolls away.
- **Diff against your healthy baseline.** This is why you kept a baseline trace of the fast system (see the tools page's "setup that pays rent"). Root-causing after the fact is a diff — "what deopts now that didn't before" — and you can only diff if you saved the before.
- **Write down the timeline.** Which deploy, which tier, which reason string, which input. A deopt investigation resumed a week later from a good timeline is an afternoon; resumed from memory it's a restart.

The line to hold: mitigation buys you the calm to root-cause properly, but only if you preserved enough to reproduce. Roll back to stop the bleeding, keep the traces to finish the diagnosis, and never let "it's stable now" become "we never found out why."

## See also

- [Tools: the instrument panel](./tools.md) — every diagnostic named here, in depth.
- [Concepts: the 10-rung ladder](./concepts.md) — the model these failures are failures *of*.
- [L09 — Deoptimization and What Breaks It](./lessons/L09-deoptimization.md) — the rung this playbook leans on hardest.
- [L08 — Hidden Classes and Inline Caches](./lessons/L08-hidden-classes-inline-caches.md) — where shape and megamorphism bugs are born.
- [Profiling & Benchmarking](../profiling-benchmarking/_index.md) — the general triage discipline behind step one.
- [Garbage Collection](../garbage-collection/_index.md) — where the trail leads when the hot bucket is GC, not code.
