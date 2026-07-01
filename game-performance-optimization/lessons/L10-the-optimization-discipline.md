# L10 — Where To Spend, When To Stop, And How To Budget A Whole Game

> **Performance is a design decision, not a cleanup task**: the engineers who ship fast games planned for fast games from day one, measured relentlessly, and had the discipline to say "not worth it" out loud.

**Tier:** Master  ·  **Lesson handle:** On demand, author a performance budget for a project — per-system millisecond allocations against a target device and framerate — and a prioritized optimization plan ordered by measured impact, with explicit do-not-optimize calls.

---

## Intuition

Imagine you are throwing a dinner party for thirty people and the kitchen is a single 1960s gas stove. You have exactly two hours before guests arrive. A bad cook would say "let's just start cooking and see what happens." A great caterer does something different: they write a *timeline budget* before touching a pan.

The budget might say: soup gets forty minutes on the back burner, the roast gets ninety minutes in the oven starting now, appetizers get assembled in the last fifteen minutes. Every dish gets a time slot, every slot is sized to its complexity, and — crucially — the caterer also writes down what is NOT being cooked tonight. No soufflé. No hand-rolled pasta. Those are beautiful dishes, but they don't fit the budget.

A performance budget is exactly that timeline, except the dinner party happens sixty times per second and the stove is a GPU.

The discipline of performance — the thing that separates a junior who "makes it run faster" from a staff engineer who ships a smooth product — is the ability to reason about the whole kitchen at once. How much time does physics get? How much does rendering get? What happens if physics goes over? Who has to give up their burner?

Everything in the first nine rungs of this ladder — draw calls, batching, culling, LOD, texture compression, shader complexity, asset budgets — was practice for this rung. Here you stop being someone who optimizes individual systems and start being someone who manages the whole frame.

---

## What's Actually Happening

### The Frame Budget: A Finite Resource

At 60 frames per second, you have **16.67 milliseconds** to produce each frame. At 30 fps, you have **33.33 milliseconds**. These numbers are not suggestions. They are physics. If the frame is not done when the monitor's next vertical sync signal arrives, you either drop that frame (a stutter) or present the previous one again (a freeze). Players feel both instantly, even if they cannot name what they felt.

The frame budget is divided across every system that does work: the game logic update, physics simulation, animation evaluation, audio mixing, the render thread building GPU commands, and the GPU consuming those commands. Each system is a diner at the table, and they are all competing for the same milliseconds.

The catch is that the CPU and GPU work in parallel but are not independent. The CPU issues commands to the GPU, and the GPU executes them one frame behind. If either one is slow, the other has to wait. On modern engines, a "GPU-bound" frame means the CPU finishes early and then sits idle waiting for the GPU to catch up before it can start the next frame. A "CPU-bound" frame is the reverse. Your profiler will tell you which situation you are in, and optimizing the wrong side does nothing.

### Target Device Is Not Your Dev Machine

This deserves its own section because engineers get this wrong constantly, even experienced ones.

Your development machine is almost certainly not your target device. Your laptop or workstation likely has a fast CPU with large caches, abundant RAM, a discrete GPU with dedicated video memory, NVMe storage, and no thermal throttling because it is sitting on a desk in a cool room. Your players' phones, Switch cartridges, aging consoles, or minimum-spec PCs are none of those things.

A frame that runs in 10ms on your machine may run in 22ms on a three-year-old Android mid-range phone — not because the code is different, but because the hardware is. And a phone gets hot. After five minutes of play, thermal throttling can cut GPU performance by 20–40%. Your profiling session in your air-conditioned office measured a device that was cold and freshly booted. That is not the device your players are holding.

The rule is: **always profile on the actual target device, in realistic conditions, for a realistic session length.** Everything else is guessing. Profiling on the dev machine is useful for relative comparisons ("did this change help or hurt?") but never for absolute frame time decisions.

### Amdahl's Law: The Ceiling on What You Can Gain

Gene Amdahl formalized something that every engineer eventually learns the hard way: speeding up one part of a system gives you diminishing returns proportional to how much of the total time that part actually consumes.

The formula is straightforward. If a routine consumes fraction *f* of your total frame time, and you speed it up by factor *S*, your total speedup is:

```
Total speedup = 1 / ((1 - f) + f/S)
```

Suppose your rendering pass takes 80% of your 16ms frame (12.8ms), and through heroic effort you make it twice as fast (6.4ms). Your new frame time is not 8ms. It is:

```
1 / (0.2 + 0.8/2) = 1 / 0.6 ≈ 1.67x speedup
→ 16ms / 1.67 ≈ 9.6ms
```

Good result. But notice: even if you made the renderer *infinitely* fast — completely free — the best you could ever do is a 5x speedup, because 20% of your frame is untouchable:

```
Max speedup = 1 / (1 - 0.8) = 1 / 0.2 = 5x
→ 16ms / 5 = 3.2ms minimum achievable frame time
```

This ceiling matters enormously when you are deciding where to spend engineering effort. If physics takes 2% of your frame, making physics ten times faster gives you a 1.02x speedup — essentially nothing. Amdahl's law tells you to find the biggest slice of the pie and work there first.

The practical implication: **before any optimization work begins, you must know the proportions.** A profiler trace is not optional. It is the prerequisite.

### Cost/Benefit and Effort-vs-Impact

Every optimization has two numbers: the performance gain (measured in milliseconds recovered) and the engineering cost (days of work, code complexity added, maintenance burden going forward). The discipline is treating both numbers seriously.

Some optimizations are free wins: a configuration change, removing an accidental double-transform, disabling a debug feature left on in production builds. These you do immediately.

Some optimizations are expensive wins: rewriting the spatial data structure, moving systems to a job graph, restructuring asset pipelines. These you do when the profiler clearly shows the bottleneck, and only after the cheap wins are done.

Some optimizations are expensive non-wins: spending a week rewriting a system that takes 0.3ms to save 0.1ms. These you explicitly do not do, and you document why.

The document that captures all three categories is the **performance budget and optimization plan** — the artifact at the center of this lesson.

### Premature Optimization: The Original Sin

Donald Knuth wrote in 1974 that "premature optimization is the root of all evil" and the game industry has been ignoring him ever since. What Knuth meant, precisely, is that optimizing code before you have measured it to be a bottleneck produces code that is harder to read, harder to maintain, and often not actually faster (because the real bottleneck is elsewhere).

Premature optimization looks like:
- Manually inlining functions before profiling shows a call-site overhead
- Hand-rolling SIMD intrinsics for a routine that runs 0.01ms per frame
- Caching a property access that costs 0.001ms to avoid "the overhead"
- Restructuring architecture for cache coherence in a system that isn't hot

The damage is not just the wasted engineering time. It is the code that results: obfuscated, tightly coupled, brittle, full of "clever" tricks that the next engineer does not understand and is afraid to touch. Technical debt, but with the smell of performance work on it so nobody feels comfortable deleting it.

The antidote is the measurement-first rule: you do not touch a piece of code for performance reasons until you have a profiler trace showing that piece of code is actually consuming meaningful frame time. Period.

### Performance Regression and CI

A game that runs well at launch and degrades over the next six months of content patches is a familiar failure mode. The cause is always the same: there was no automatic check to catch regressions as they were introduced.

Performance CI — continuous integration checks for frame time — works the same way as correctness CI. You record a baseline: this level, on this device, should complete a benchmark sequence in under X milliseconds average with Y milliseconds worst-case. Then you run that benchmark on every pull request or nightly build. When the number goes up past a threshold, the build fails, and whoever merged the last change has to explain why.

The benchmark has to be deterministic enough to be meaningful. That means: fixed camera path, fixed NPC states, fixed asset sets, disabled network variance. It does not have to be perfectly reproducible — hardware variance exists — but it needs to be stable enough that a 5ms regression is clearly signal, not noise.

Common tools for this: Unity's Performance Testing package (which integrates with their Test Framework and can push results to a dashboard), Unreal's Gauntlet automation system, or a custom solution that writes frame time samples to a file and posts results to a build artifact store. The tool matters less than the discipline of actually acting on the failures.

### Knowing When Not To Optimize

This is the hardest skill. It requires the confidence to look at a profiler trace, see a system running at 1.5ms, and write in your notes: "physics is at 1.5ms against a 3ms budget — do not touch." Then walk away.

The pressure to optimize things that don't need optimizing is real, especially on experienced engineers who have good intuitions. You see a loop that looks inefficient and your hands want to fix it. Resist. If it is not in the critical path and it is not over budget, it does not get touched.

Explicitly naming do-not-optimize decisions has a second benefit: it communicates to your team. If a junior engineer inherits your codebase and sees "PERF: do not refactor this allocation pattern — allocation is 0.08ms and cache locality on the results saves 1.2ms in the render pass downstream," they understand the tradeoff. Without that note, they may "clean it up" and introduce a regression that takes days to find.

### Holistic Strategy Across a Team

Performance on a solo project is a personal discipline. Performance on a team is a social and process challenge.

The enemy is diffuse contribution: no single person made the game slow. The character artist added one extra material slot. The AI programmer added one more sweep per frame. The audio team added one more concurrent voice. The UI team added one extra canvas rebuild per interaction. None of these were unreasonable in isolation. Together they consumed the remaining six milliseconds and now the game stutters at the boss fight.

The tools that prevent this:

**Budgets posted and visible.** A shared document (or a dashboard) that shows the current frame time breakdown per system, updated on every build. Everyone on the team can see the current state. This turns performance from an invisible engineering concern into a shared resource that artists, designers, and programmers all understand they are spending.

**Defined owners per system.** Each budget line has a named owner. The rendering engineer owns the GPU budget. The AI lead owns the AI update budget. Owners are accountable when their system is over. They have the authority to push back on features that would put it over.

**Perf review in the content pipeline.** An asset that exceeds its triangle or texture budget does not get merged without a deliberate decision. This is the same gate as the code review for features — you do not accept the asset until either it fits the budget or you have explicitly decided to reallocate budget to accommodate it.

**Performance spikes triaged immediately.** When a regression lands on the main branch, it gets triaged within 24 hours. Not "we'll look at it after the milestone." Now. Regressions compound. A 2ms regression that sits for three weeks becomes six separate regressions that are impossible to untangle.

### The Readability / Maintainability Tradeoff

At the master level, you have seen optimizations that made the code unreadable. You have also seen readable code that was unacceptably slow. The art is knowing which tradeoffs to make and — crucially — documenting the ones that compromise readability.

A good rule: if an optimization makes the code significantly harder to understand, it earns an explanation comment that is not optional. The comment should say what the optimization is doing, why this particular approach was chosen, what the profiled gain was, and on what device and build configuration that measurement was taken. Without this, the optimization is a time bomb.

The inverse also matters: readability that costs nothing in performance should never be sacrificed. Extracting a 50-line function into three named subfunctions with clear responsibilities costs zero milliseconds and saves hours of debugging. Never let "performance mindset" become an excuse for writing dense, inscrutable code in routines that aren't hot.

---

## The Workflow (copy this)

This is the procedure for building a performance budget from scratch on a real project. Do it at the start of production, then revisit it after every major milestone.

**Step 1: Lock in the target.**

Write down three things:
1. The minimum-spec target device (not your dev machine — the weakest device you are shipping on).
2. The target framerate (30 fps, 60 fps, or 120 fps for a VR title).
3. The total frame budget in milliseconds (16.67ms for 60 fps; 33.33ms for 30 fps).

If you are shipping to multiple platforms, do this step once per platform. A Switch version and a PS5 version have completely different budgets.

**Step 2: Get a baseline measurement on target hardware.**

Run the game — or the best representative scene you have — on the actual target device. Use the engine's built-in profiler or a platform SDK profiler (Xcode Instruments for iOS, Android Studio profiler for Android, the platform-specific tools for consoles). Record:
- Average frame time
- 99th-percentile frame time (worst-case spike)
- CPU frame time
- GPU frame time
- Which side is the bottleneck (CPU-bound or GPU-bound)

If you do not have target hardware yet, use a proxy device that is known to be similar in performance, and add a conservative safety margin.

**Step 3: Break the current frame down by system.**

In your profiler trace, attribute every millisecond. Common top-level categories:
- Physics update
- Game logic / script update
- Animation evaluation
- Render thread (CPU side): command building, culling, batching
- GPU: geometry pass, shadow pass, lighting, post-process, UI
- Audio mixing
- Networking / async I/O
- OS / driver overhead

Write these numbers down. This is your baseline breakdown.

**Step 4: Allocate your target budget.**

For each category, set a target ceiling. Your target budget should sum to slightly less than your total frame time — keep 10–15% as headroom. Platforms have unpredictable spikes (garbage collection, OS interrupts, thermal throttling) and you need that buffer.

Example allocation for a 60 fps mobile game (16.67ms total, targeting 14ms for systems, 2.67ms headroom):

| System | Budget |
|---|---|
| Game logic + script | 2.0 ms |
| Physics | 2.0 ms |
| Animation | 1.5 ms |
| Audio | 0.5 ms |
| Render thread (CPU) | 2.0 ms |
| GPU (geometry + shadows) | 3.5 ms |
| GPU (lighting + post + UI) | 2.5 ms |
| Headroom | 2.67 ms |
| **Total** | **16.67 ms** |

These allocations are not written in stone — they are negotiating positions. If the game is AI-heavy, AI gets more. If it is a visually rich narrative game, GPU gets more. The discipline is being explicit about the negotiation rather than letting it happen by accident.

**Step 5: Identify the gaps.**

Compare your baseline measurements against your target budget. For each system, note whether it is:
- **Under budget**: green, do not touch.
- **At budget**: yellow, monitor for regression, do not aggressively optimize.
- **Over budget**: red, this is a candidate for optimization work.

**Step 6: Apply Amdahl's law to prioritize the red items.**

For each over-budget system, calculate: how many milliseconds would I recover if I got this system to its target? Order the list by raw milliseconds recoverable, not by percentage improvement or by how interesting the work is.

The system that is 6ms over budget gets attention before the system that is 0.5ms over budget. Always.

**Step 7: For each red item, estimate the cost of the fix.**

This is a rough engineering estimate: how many days would it take to get this system to its target? Divide milliseconds recoverable by days of work to get a gain-per-day figure. This is your priority score.

A system that is 2ms over budget and fixable in one day scores higher than a system that is 6ms over budget but requires a three-month architecture overhaul — unless the 6ms system is the one that keeps the game from shipping.

**Step 8: Write the do-not-optimize list.**

For every green and yellow system, explicitly write: "System X is at Yms against a Zms budget as of [date] on [device]. Do not optimize." This list is as important as the optimization plan because it prevents wasted effort and communicates intent.

**Step 9: Write the optimization plan.**

An ordered list: item 1 has the best gain-per-day, item 2 is next, and so on. Each item should contain: the system name, the current measured cost, the target cost, the specific fix you plan to apply (not vague — "switch to batched draw calls using GPU instancing" not "make rendering faster"), the expected gain, the engineering cost estimate, and who owns the work.

**Step 10: Set up regression tracking.**

Create an automated benchmark that records frame time for the scene you measured in step 2. Define alert thresholds: if average frame time on the target device increases by more than 2ms versus baseline, flag it for review. Hook this into your CI system so it runs on every significant merge.

---

## Produce the Artifact

Here is how to produce the lesson handle on demand. Walk through this as if you were writing it for a real project. Use made-up but realistic numbers — do not leave it abstract.

**Part 1: The Performance Budget Table**

Write a table with these columns: System, Current Cost (ms), Target Budget (ms), Status (Green/Yellow/Red), Owner.

Pick a specific target device and framerate at the top of the document. For example: "Target: Samsung Galaxy A52 (Snapdragon 750G), 60 fps, 16.67ms frame budget."

Fill in realistic numbers for a mobile action game. Physics probably runs 1.5–3ms. Script update 1–2ms. The GPU on a mobile mid-range device will be your tightest constraint. Notice which systems are over budget. Notice which are comfortably under.

At the bottom of the table: sum of budgets (must be less than 16.67ms, with explicit headroom called out).

**Part 2: The Prioritized Optimization Plan**

List the red systems from the budget table. For each one:
- What is the specific measured cost?
- What is the specific fix? (Not "optimize it." Name the technique: "switch shadow map from 2048×2048 to 1024×1024 on shadow-casting directional light," "enable GPU instancing for the foliage mesh renderer," "move NPC pathfinding to a time-sliced background job at 10Hz instead of 60Hz.")
- What is the expected gain in milliseconds? (Make this conservative — you will not always get what you expect.)
- How many engineering days?
- Who is doing the work?

Order the list by gain-per-day descending.

**Part 3: The Do-Not-Optimize List**

List every green system with its current cost and the note: "No action. Cost is within budget. Do not touch without profiling evidence that it has regressed."

**Self-check:** When you can produce all three parts — the budget table, the ordered optimization plan with named techniques and estimates, and the do-not-optimize list — without help, in under an hour for a project you know, you have internalized this rung. If any part is vague or hand-wavy, go back to the relevant earlier lessons and make it concrete.

---

## Pitfalls

**1. Profiling on the dev machine and calling it done.**

You record a 9ms frame on your workstation, feel satisfied, and ship. Players on the minimum-spec device get 28ms frames and constant stuttering. The performance you profiled was not the performance that shipped.

*Fix:* Every frame time number in your budget document must include a source line: the device name, the build configuration (Development or Release), and the date. Numbers without sources are not evidence.

**2. Budgeting CPU time without accounting for the GPU.**

You optimize your CPU update loop from 8ms to 4ms. Frame time stays at 14ms. You are confused. The GPU was the bottleneck the whole time. Halving CPU cost did not help because the CPU was already finishing before the GPU, and both sides were waiting on the slower one.

*Fix:* Before optimizing anything, establish whether the frame is CPU-bound or GPU-bound. Your profiler will show this. The two sides of the frame budget are not interchangeable.

**3. Forgetting thermal steady state.**

You profile a five-second capture. Everything looks fine. But after four minutes of gameplay, the phone's CPU and GPU are throttled to 60% of their rated performance, and your frame time has jumped from 14ms to 24ms. Thermal throttling is a first-class performance problem on mobile and is completely invisible in short profiling sessions.

*Fix:* Profile after the device has been running the game for at least five minutes. On mobile, use a profiler that can log CPU/GPU frequency over time — a sudden frequency drop is the fingerprint of thermal throttling.

**4. Treating the budget as a one-time document.**

You write the budget at the start of production and never look at it again. Six months later the game is 40% over budget everywhere because nobody was watching.

*Fix:* The budget is a living document. Assign someone to update it after every major content drop. The automated benchmark in CI catches regressions early so they do not compound.

**5. Optimizing something because it looks slow in the code.**

A loop that allocates a list inside a nested call looks expensive. You spend two days rewriting it. The profiler shows it was running at 0.08ms. The two days could have been spent on the shadow rendering that was consuming 7ms over budget.

*Fix:* Profile first. Every time. Without exception. If you have not measured it, you do not know it is slow.

**6. Setting budgets too tight with no headroom.**

Your systems sum to exactly 16.67ms with no slack. The game ships. On the first content update, an artist adds a particle effect that costs 0.5ms. The game is now over budget and stuttering, and there is no easy fix because every system is already at its ceiling.

*Fix:* Keep 10–15% headroom in the budget. This is not wasted capacity — it is the margin that lets you absorb the unpredictable costs that every content update brings.

**7. Never saying "not worth it" out loud.**

The render engineer spends three weeks optimizing a post-process effect from 1.2ms to 0.9ms. The effect was already well within budget. Those three weeks could have been a new feature, or rest, or fixing an AI pathfinding bug that was causing a much larger regression elsewhere.

*Fix:* The do-not-optimize list is not a nicety. It is a mandatory part of the planning document. Write it down. Review it in planning meetings. Make "not worth it" as explicit and respected as "this needs to be faster."

**8. Budgeting without involving non-engineers.**

The performance budget is written by engineers and never shared with artists, designers, or producers. Artists do not know they are over their polygon budget until a crunch-time audit reveals the problem. Designers add a new AI behavior that doubles NPC update cost without knowing it would do that.

*Fix:* The budget table should be accessible and readable by the whole team. The categories should be translatable: "GPU geometry budget" should come with the plain-English version: "total triangle and draw call budget for all visible meshes in a busy scene."

---

## Terms Used

- **Frame budget**: the total time available to produce one frame, determined by the target framerate (16.67ms at 60 fps, 33.33ms at 30 fps).
- **CPU-bound**: a state where the CPU finishes its work after the GPU, so the GPU is waiting — the CPU is the bottleneck.
- **GPU-bound**: a state where the GPU finishes its work after the CPU, so the CPU is waiting — the GPU is the bottleneck.
- **Thermal throttling**: a hardware protection mechanism that reduces clock speed when the device overheats, cutting performance by 20–50% in sustained gameplay sessions on mobile devices.
- **Amdahl's law**: a formula describing the maximum speedup achievable by optimizing a portion of a system. If a routine takes fraction *f* of total time and is optimized by factor *S*, total speedup is 1 / ((1 − f) + f/S). The ceiling (S → ∞) is 1 / (1 − f).
- **Premature optimization**: optimizing code before measuring that it is a bottleneck, producing complex, hard-to-maintain code for no measurable gain.
- **Performance budget**: a document specifying the maximum allowed millisecond cost per system, against a named target device and framerate.
- **Per-system budget**: the millisecond allocation given to a specific subsystem (physics, animation, rendering, etc.) within the total frame budget.
- **Headroom**: the fraction of the frame budget left unallocated, reserved to absorb platform variance, OS interrupts, thermal throttling, and unforeseeable content additions.
- **Regression**: a performance slowdown introduced by a code or content change, visible as an increase in frame time compared to a previously established baseline.
- **Performance CI**: automated continuous integration checks that run a benchmark on every build and fail if measured frame time exceeds a defined threshold.
- **Baseline**: a measured frame time captured at a specific moment, on a specific device and build, used as the reference point for detecting regressions.
- **Effort-vs-impact**: the ratio of engineering cost to performance gain, used to prioritize optimization work. High-impact, low-effort work is done first.
- **Do-not-optimize list**: an explicit record of systems that are within budget and should not be touched, preventing wasted effort and communicating tradeoffs to future engineers.
- **Build configuration**: the compilation and runtime settings used to produce a game binary — typically "Development" (with debug symbols and profiling hooks, somewhat slower) versus "Release" or "Shipping" (fully optimized, no debug overhead, what players actually run).
- **Gain-per-day**: a rough priority metric: milliseconds recovered divided by engineering days required, used to sort the optimization plan.
- **Time-sliced**: a pattern where a system runs only every N frames instead of every frame, spreading its cost across multiple frames. Common for AI pathfinding, off-screen simulation, and LOD transitions.
- **Vertical sync (VSync)**: the monitor signal that triggers frame presentation. Missing the VSync deadline results in a dropped frame or a stutter.
- **99th-percentile frame time**: the frame time at the 99th percentile of all measured frames — the "worst case" that 1 in 100 frames exceeds. Usually tracked alongside average because spikes are more disruptive to player perception than a slightly elevated average.

---

## Going Deeper

**Practice producing the artifact on a real codebase, even a small one.**

Take any game project you have, regardless of size. Profile it on the target hardware (or the weakest machine you have access to). Write a budget table — even if the game is a prototype and many systems are wildly over budget. Then write five lines of optimization plan with named techniques and two lines of do-not-optimize. Do this before touching any code. The practice of writing it down, before acting, is the discipline.

**Study the platform profiling tools directly.**

Each platform has tooling that goes deeper than the in-engine profiler: Xcode Instruments for iOS, Android GPU Inspector for Android, the console-specific SDK profilers. These tools show you GPU pipeline stalls, cache miss rates, memory bandwidth consumption, and CPU thread synchronization that the in-engine profiler abstracts away. At the master level, you should be comfortable in at least one platform's native tooling.

**Read "Game Engine Architecture" by Jason Gregory** (particularly the chapters on the game loop and multithreaded rendering). It is the most thorough single-book treatment of how all these systems interlock at an architectural level.

**Study real performance postmortems.** GDC talks labeled "technical postmortem" or "optimizing X for Y platform" are primary sources — engineers describing what actually went wrong and what actually worked, with real numbers. The GDC Vault has hundreds of them.

**Implement a lightweight performance dashboard for your project.** Even a simple tool that records average frame time per scene, per build, and graphs it over time is enormously valuable. The act of building it will force you to think through what you want to measure and why.

**Learn to read a GPU trace.** Tools like RenderDoc (free, cross-platform) let you capture a single GPU frame and inspect every draw call, shader, texture binding, and pipeline state. A few hours with RenderDoc on a frame that is GPU-bound will teach you more about GPU performance than days of reading about it.

---

You have reached the top of the ladder. The nine rungs below this one gave you tools: understanding draw calls, batching, culling and LOD, compression, shader cost, memory layout, asset pipelines, profiling methodology. This rung gave you something different — the frame of mind that lets you wield all those tools without being captured by any of them.

The engineer who has internalized this rung is not the one who knows the most optimization tricks. It is the one who can sit in a planning meeting, look at a profiler trace, and say with confidence: "We spend our time on systems two and three. System four is fine — let's not touch it. And here is what done looks like, with real numbers, on the actual device." That clarity is what ships games on time and on budget.

From here, the coaching comes from the work itself. Every project is a new set of constraints. Every platform is a new set of tools. Every team is a new set of communication challenges. The discipline you have built is portable across all of them: measure first, budget deliberately, optimize what matters, leave the rest alone, and track what you have committed to.

You are now your own coach. Use the profiler.
