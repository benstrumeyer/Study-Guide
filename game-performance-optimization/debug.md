# Game Performance & Optimization: Debugging at Staff Level

> When the frame goes over budget, how a staff engineer localizes the fault fast, corners the classic nightmare bugs, and knows when to stop root-causing and stabilize.

Performance debugging is not like functional debugging. There is no exception, no red test, no stack trace pointing at the broken line. The symptom is a *number that is too big* — a frame took 28ms against a 16.6ms budget — and the entire skill is turning that number into a location. This page is the playbook. It assumes the [concepts ladder](./concepts.md) and the instruments on the [tools panel](./tools.md).

The governing principle, from [L02](./lessons/L02-measure-first-always.md), never changes: **measure first, always.** Every move below is a way of measuring more precisely, not a way of guessing more cleverly.

---

## How this layer fails

Frame-budget failures are not a random grab-bag; they cluster into a small taxonomy. Recognizing the *shape* of the failure is half the diagnosis.

- **The steady over-budget plateau.** The frame is simply too heavy — every frame, everywhere. Too many draw calls, too much overdraw, an AI or physics loop that scales with entity count, no culling. The frame-time graph is a flat line above budget. This is the "doing too much" failure and it's the least dramatic and most common.

- **The periodic spike.** Baseline is fine, then every few seconds a frame (or three) blows up. The signatures: **GC collections** ([L06](./lessons/L06-allocations-and-garbage-collection.md)), **asset streaming** as the player crosses a boundary, **shader compilation** the first time a material is seen, or a **physics broadphase** that re-partitions periodically. These are transient and they wreck *perceived* smoothness far more than the average suggests.

- **The bound-resource mismatch.** You are optimizing the wrong processor. The CPU line is pinned but the real constraint is the GPU (and the CPU is merely *waiting* on it), or vice versa. Every hour spent here produces zero frame-time movement — the most demoralizing failure mode because effort and result are completely decoupled.

- **The death-by-a-thousand-cuts frame.** No single hot function. The frame is 6ms over budget spread across two hundred systems each 30µs too fat. There is no fat leaf to cut; the fix is architectural (batching, pooling, data layout) or budgetary, not a point fix.

- **The scaling cliff.** Fine at 50 entities, catastrophic at 200 — a superlinear (O(n²) collision pairs, uncached lookups, per-object allocations) cost that was invisible in the test scene and lethal at shipping density.

- **The platform-only failure.** Flawless on the dev workstation, unplayable on the target console or mid-range phone. Different memory bandwidth, weaker GPU, a real thermal budget, a slower storage bus. The bug was always there; your hardware hid it.

- **The variance failure.** The average is fine and *no single frame* looks catastrophic, yet it feels bad — because frame *pacing* is uneven, alternating 12ms and 20ms frames. Smoothness is about consistency, not just the mean.

---

## The triage sequence — the first fifteen minutes

Order matters. Each step cuts the search space for the next. Do not skip ahead to a profiler capture before you know what you're looking for.

**1. Reproduce it deterministically.** Before measuring anything, get a *repeatable* case — ideally the saved worst-case stress scene. You cannot validate a fix against a bug you can't summon on demand. If it only happens "sometimes in the boss fight," your first job is to make it happen every time. Everything downstream depends on this.

**2. Read the frame-time graph: plateau or spike?** This is the master fork. A sustained plateau and a periodic spike are *different bugs with different tools*, and getting this wrong sends you down the wrong path for a day. Steady plateau → step 3. Periodic spike → jump straight to the memory/GC track and the streaming timeline; the spike's *rhythm* often names the cause before you capture anything.

**3. Split CPU vs GPU.** For a plateau, glance at the overlay's CPU and GPU lines, or run the [L03](./lessons/L03-cpu-bound-or-gpu-bound.md) experiment: halve the render resolution. If frame time drops, you're GPU-bound; if it barely moves, you're CPU-bound. This single bit — which processor — halves the tool set you'll need. Refuse to open a CPU profiler until this bit is known, or you risk the bound-resource mismatch.

**4. Go to the worst frame, not the average.** Capture in the right profiler for the bound resource, navigate to the single worst frame on the timeline, and read down by **self time** to the fattest leaf. The average frame lies; the worst frame is where the budget actually breaks.

**5. Name the theoretical ceiling before you touch anything.** Amdahl's law from [L10](./lessons/L10-the-optimization-discipline.md): if the leaf you found is 8% of the frame, the *most* you can win is 8%. Compute the ceiling first. If it can't pay back the effort, the real target is elsewhere — go back to step 4 and find the next leaf. This is the step juniors skip and staff engineers never do.

---

## Localizing the fault — cutting the search space in half

Performance debugging is bisection. The art is choosing cuts that eliminate half the possibilities per experiment.

- **The resolution cut (CPU vs GPU).** Halving render resolution changes GPU load and leaves CPU load identical. The frame-time response cleanly partitions the entire problem space into two halves. This is the highest-leverage single experiment in the whole discipline — always do it first for a plateau.

- **The population cut (does it scale with entities?).** Halve the entity/enemy/particle count. A proportional frame-time drop means the cost scales with population — the fix is per-object (batching, pooling, LOD, culling). No drop means the cost is fixed overhead independent of count — a completely different search.

- **The system-disable cut.** Turn off whole subsystems one at a time — disable AI, then physics, then particles, then post-processing. Whichever toggle collapses the frame time contains the fault. Coarse, brutal, and fast: it finds the guilty *system* in a handful of toggles before you ever read a call tree.

- **The empty-scene walk-up.** Start from an empty scene that hits budget trivially and add content back in chunks until the frame breaks. The chunk that breaks it is your culprit. Inverse of system-disable; better when you have no idea where to even start.

- **The overdraw view (GPU spatial bisection).** For a GPU-bound frame, the overdraw/depth-complexity visualization in the frame-capture tool spatially localizes the cost to a region of the screen — the transparent smoke, the layered UI, the particle-dense foreground — pointing you at the guilty draws without stepping through hundreds.

- **The git bisect (regression in time).** When "it was fine last week," bisect across commits running the automated perf scene at each step. This localizes the fault to a *changeset* rather than a code region — often faster than reading code when the regression's location is a mystery but its introduction date isn't.

---

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each.

**The GC spike that hides between captures.** A periodic hitch from a garbage collection whose allocation source you can't see in a normal profiler view because it's spread thin across many call sites. *Cornering it:* switch from wall-clock profiling to the allocation view and read **bytes allocated per frame** in steady state — the goal from [L07](./lessons/L07-object-pooling-and-steady-state.md) is zero. Trace every allocation call stack, especially the hidden ones (boxing, closures, enumerators, string building). The bug isn't the collection — it's the allocation feeding it, and the collection just made the invisible visible.

**The GPU-bound frame that looks CPU-bound.** The CPU profiler shows the main thread "busy" near 100% inside a present or sync call, and everyone spends a day optimizing CPU code — while the truth is the CPU is *blocked waiting* on the GPU. *Cornering it:* never trust a CPU profiler's "busy" reading near frame-sync boundaries. Do the resolution cut. If halving resolution drops frame time, the CPU was waiting, not working, and the whole CPU investigation was chasing a ghost.

**The heisenbug that vanishes under the profiler.** An instrumented profiler's own overhead perturbs timing enough that the spike disappears when you attach it, or a debug build masks a release-only cost. *Cornering it:* switch to a low-overhead **sampling** profiler instead of instrumented, profile a **release/optimized** build, and lean on lightweight always-on markers rather than a heavyweight capture. When observation changes the result, change the observer.

**The platform-only cliff.** Perfect on the workstation, unplayable on the target device — invisible because you profiled on the wrong machine. *Cornering it:* the [L10](./lessons/L10-the-optimization-discipline.md) rule is absolute — profile on the *target hardware*. The dev machine's spare memory bandwidth and stronger GPU hide the exact problems that ship. Reproduce on the console or the mid-range phone or you are not reproducing the bug at all.

**The scaling cliff that the test scene hid.** Smooth in a 30-entity test, catastrophic at 300 in production because some cost is superlinear (O(n²) collision pairs, an uncached per-object lookup, per-entity allocations). *Cornering it:* deliberately measure frame time as a *function of* entity count — plot it. A straight line is fine; a curve that bends upward reveals the superlinear term. Test at *shipping density*, not convenient density, and the cliff shows up before players find it.

**The pacing bug with a fine average.** Feels stuttery, average frame time is on budget, no single frame looks bad. *Cornering it:* stop looking at averages and look at **frame-to-frame variance** and 1% lows. The culprit is usually an uneven cadence — an every-other-frame cost, a vsync/present-timing interaction, a background thread stealing a core intermittently. Consistency is the metric, not the mean.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The FPS counter says 60, so we're fine."** Average FPS hides periodic spikes entirely. The frame that ruins the experience is the 1% low the average smooths away. A green average is not a clean bill of health.

- **"The draw-call count is huge, that must be it."** Only if you're CPU-bound. A big draw-call count on a GPU-bound frame is a lead that goes nowhere — you'll batch beautifully and the frame won't move a millisecond.

- **"The CPU is at 100%, it's a CPU problem."** Not if that 100% is the main thread *spinning in a wait* for the GPU. Pinned-CPU during frame sync is the single most misread signal in the discipline.

- **"Optimize the biggest function in the profile."** Not if it's already near-optimal or a tiny share of the frame. Amdahl's law governs: a function that's 3% of the frame caps your win at 3% no matter how much you shave. Biggest self-time leaf ≠ best target; best target is highest *achievable, worth-it* saving.

- **"It got slow, so recent code must be heavier."** Sometimes the trigger is *data*, not code — a designer bumped the particle cap, an artist shipped an un-decimated mesh, a level got denser. The code didn't change; the content did. Check asset and scene changes, not just commits.

- **"The memory number is high, we have a leak."** Total heap size and per-frame allocation are different problems. A large stable heap allocated once at load is harmless; a small allocation *every frame* is the GC-spike killer. Watch bytes-per-frame in the hot path, not the headline number.

---

## When to stop debugging

Root-causing is a cost, and a staff engineer manages that cost deliberately. You stop root-causing and **stabilize first** when:

- **Players are hurting now.** A live build stuttering in players' hands is bleeding goodwill every minute. Mitigate immediately — lower a quality setting, cap the particle count, reduce draw distance, drop a resolution scale — to get back inside budget *today*, then root-cause the underlying cost calmly tomorrow. A shipped stutter is an incident; treat it like one.

- **A regression traces to a recent change.** If perf CI or a bisect fingerprints the offending changeset, **roll it back** rather than debugging forward under pressure. Reverting to a known-good frame time is a five-minute stabilization; understanding why the change was slow is a separate, unhurried investigation. Don't conflate the two.

- **The remaining win is below the effort line.** From [L10](./lessons/L10-the-optimization-discipline.md): when the frame is comfortably inside budget, the code is clear, and squeezing further would trade real maintainability for milliseconds nobody perceives, the correct staff move is to *stop* and write down the do-not-optimize call. Knowing when not to optimize is the judgment that separates staff from senior.

**Preserving evidence while you stabilize.** Mitigation destroys the reproduction — lower the particle cap and the spike is gone, along with your ability to study it. So before you mitigate: **capture a profiler session of the bad state**, save the frame-capture, record the exact repro scene and settings, and note the baseline frame-time graph. Stabilize the players' experience with the *fix in place* and the *evidence in the drawer*, so the later root-cause investigation works from a real capture instead of a memory of a bad afternoon. Mitigate the symptom, preserve the specimen.

---

## See also

- [Tools: the instrument panel](./tools.md) — what to reach for at each step above.
- [Concepts ladder](./concepts.md) — the ten rungs and their handles.
- [L02: Measure first, always](./lessons/L02-measure-first-always.md) — the frame-time graph and the cardinal rule.
- [L03: CPU-bound or GPU-bound](./lessons/L03-cpu-bound-or-gpu-bound.md) — the resolution-cut bisection.
- [Debugging](../debugging/_index.md) — the general systematic-debugging discipline.
- [Profiling & benchmarking](../profiling-benchmarking/_index.md) — measurement as its own craft.
- [Incident response](../incident-response/_index.md) — mitigate-first and evidence-preservation, generalized.
