# Game Performance & Optimization: Tools

> The staff engineer's instrument panel — what to reach for when the frame goes over budget, and what each instrument can and cannot tell you.

Every technique in the [concepts ladder](./concepts.md) — batching, pooling, culling, cache-friendly layouts — is downstream of one thing: seeing the frame clearly. The cardinal rule from [L02](./lessons/L02-measure-first-always.md) is *measure first, always*, and your measurements are only as good as the instruments you know how to drive. Amateurs own a profiler. Staff engineers own a **panel** — a mental map of which instrument answers which question, so that when a frame spikes to 40ms they reach for the right one in seconds instead of flailing across three.

This page is that panel. It assumes the vocabulary of the concepts ladder: frame budget, CPU-bound vs GPU-bound, self time vs total time, draw calls, GC spikes, cache misses.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **On-screen frame-time overlay** (engine HUD / `stat unit`-style readouts) | Are we over budget right now, and is it CPU or GPU? | Always on. The first glance before any capture. |
| **Frame-time graph / history** | Is this a steady over-budget plateau or a periodic spike? | The instant someone says "it feels janky." |
| **CPU sampling profiler** (Superluminal, VTune, platform samplers) | Which *function* is eating the main-thread frame? | Once you know you're CPU-bound and need the hot path. |
| **CPU timeline / instrumented profiler** (engine profiler, Tracy) | How does the frame's work lay out across threads and named scopes over time? | Chasing a specific spike, a stall, or thread-sync waits. |
| **GPU frame-capture debugger** (RenderDoc, PIX, Nsight Graphics, Xcode GPU capture) | Why is *this one frame* expensive on the GPU — which draw, how much overdraw, which shader? | Once you know you're GPU-bound. |
| **Draw-call / batch counter** (engine render-stats overlay, frame debugger) | How many draw calls and state changes are we submitting, and why aren't they batching? | Draw-call-bound scenes; verifying batching work ([L05](./lessons/L05-draw-calls-and-batching.md)). |
| **Memory / allocation profiler** (managed-heap view, bytes-allocated-per-frame track) | What is allocating on the heap each frame and triggering GC? | Periodic spikes that correlate with GC ([L06](./lessons/L06-allocations-and-garbage-collection.md)). |
| **Cache / microarchitecture profiler** (VTune, perf counters) | Is this hot loop stalling on memory rather than compute? | Advanced work: SoA / data-locality tuning ([L08](./lessons/L08-data-locality-and-the-cache.md)). |
| **Automated perf scene + CI gate** | Did the change we just merged regress frame time? | Continuously, before the regression ships ([L10](./lessons/L10-the-optimization-discipline.md)). |

---

## Core tools, deeply

### The on-screen frame-time overlay

**What it is.** A live HUD, drawn by the engine every frame, showing frame time in milliseconds and usually a rough CPU-vs-GPU split. Unreal's `stat unit` / `stat gpu`, Unity's stats and profiler overlay, and every custom engine's debug text are the same instrument.

**How a staff engineer actually uses it.** Not as a bragging FPS number — as a *permanently mounted gauge*. It stays on during ordinary play, in the corner of your eye, all day. The tutorial says "check your FPS." The staff move is to read the **CPU line and the GPU line separately** and watch which one moves when the scene changes. Walk toward a crowd and the CPU line climbs? Draw-call submission or AI. Turn to face a wall of transparent smoke and the GPU line climbs? Overdraw and fill rate. You are doing the [L03](./lessons/L03-cpu-bound-or-gpu-bound.md) bisection continuously and for free, before you ever open a heavyweight tool.

**One power move.** Convert everything to milliseconds in your head and never speak in FPS again. "It dropped to 45 fps" is a feeling; "the GPU line went from 12ms to 21ms when the smoke spawned" is a lead. The overlay makes that translation instant if you've internalized 60fps = 16.6ms, 30fps = 33.3ms.

**Blind spot.** It tells you *how much* and *which processor*, never *which function or which draw*. It cannot see inside the frame. The moment you need to know *why* the CPU line is at 21ms, the overlay is exhausted and you escalate to a profiler.

### The frame-time graph

**What it is.** Frame time plotted against wall-clock time — a scrolling history rather than a single number. Percentile lows (1% lows / 99th percentile) are the same data reduced to one figure.

**How a staff engineer actually uses it.** As the very first diagnostic, to answer the one question that forks the entire investigation: **plateau or spike?** A flat line sitting above budget is a *sustained* problem — you are simply doing too much every frame, and the fix is a technique from rungs 5–9. Sharp periodic spikes against an otherwise-fine baseline are a *transient* problem — something occasional and catastrophic, most often GC, asset streaming, shader compilation, or a physics broadphase blowup. These two shapes send you down completely different paths, and reading the shape wrong costs you a day.

**One power move.** Correlate the spike period against a suspected cause *before* opening a profiler. GC spikes are quasi-periodic and scale with allocation rate; streaming hitches align with player movement across level boundaries; a shader-compile stutter fires once per never-seen-before material. The rhythm of the graph often names the culprit.

**Blind spot.** It shows *when* frames are bad, never *what* made them bad. It's a smoke detector, not a map of the fire.

### The CPU profiler (sampling and instrumented)

**What it is.** Two flavors from [L04](./lessons/L04-driving-a-profiler.md). A **sampling** profiler (Superluminal, VTune, platform tools) interrupts the CPU at intervals and records the call stack — low overhead, statistical, great for "where does time go overall." An **instrumented / timeline** profiler (the engine's built-in, Tracy) wraps named scopes with explicit timers — precise per-scope timing and a per-thread timeline, great for "what happened during *this* frame."

**How a staff engineer actually uses it.** Reproduce the *worst-case* scene first — profiling a calm scene is malpractice. Capture, then navigate to the single worst frame on the timeline, not the average. Read down the call tree by **self time**, not total time: total time tells you a subsystem is expensive; self time tells you the actual leaf where cycles burn. The tutorial reads the flame graph top-down and admires it. The staff engineer sorts by self time, finds the fattest leaf, and asks "is this leaf doing work that Amdahl's law ([L10](./lessons/L10-the-optimization-discipline.md)) says is even worth removing?"

**One power move.** Instrument your own systems with profiler markers/scopes *proactively*, so the timeline reads "AI.Pathfinding", "Physics.Broadphase", "Render.Submit" instead of a wall of mangled symbol names. A frame you can read at a glance is worth ten frames you have to decode.

**Blind spot.** A CPU profiler is nearly blind to the GPU. It will happily show the main thread "busy" inside a present/sync call when the truth is the CPU is *waiting* on a GPU that finished nothing — the classic misread that sends people optimizing CPU code on a GPU-bound frame.

### The GPU frame-capture debugger

**What it is.** RenderDoc, PIX, Nsight Graphics, or Xcode's GPU frame capture: they snapshot every graphics command of one frame and let you scrub through the draws, inspect render state, view intermediate targets, and see per-draw GPU timing.

**How a staff engineer actually uses it.** Only after the overlay says GPU-bound. Then capture one representative bad frame and hunt three things in order: **overdraw** (are you shading the same pixels many times — usually transparency stacked back-to-front), **expensive draws** (which single draw or pass dominates GPU time), and **redundant state changes** (material/shader boundaries breaking batching). Viewing the depth/overdraw visualization is often the whole diagnosis for a fill-rate problem.

**One power move.** Inspect render targets at full size to catch waste the frame-time number hides: a full-resolution shadow map for a tiny light, an off-screen buffer computed and never sampled, a post-process running on a frame where its effect is invisible. The most expensive draw is sometimes one that shouldn't exist at all — which is really an [L09](./lessons/L09-culling-lod-and-asset-budgets.md) problem wearing a GPU costume.

**Blind spot.** A single-frame capture is inherently a *snapshot* — it cannot show you a spike that only happens every few seconds unless you catch that exact frame, and it says nothing about CPU-side submission cost or frame-to-frame variance.

### The draw-call / batch counter

**What it is.** The render-stats readout: draw calls, batches, set-pass/state-change count, triangles, vertices. Frame debuggers step through the draw list one call at a time and tell you *why* two objects didn't batch.

**How a staff engineer actually uses it.** As the scoreboard for [L05](./lessons/L05-draw-calls-and-batching.md) work. A high draw-call count on a CPU-bound frame is a direct lead. But the staff move is to use the *frame debugger's "why did this break the batch" explanation* rather than guessing — a different material, a different texture, a shader keyword variant, a lightmap boundary. You fix the specific reason (atlas the textures, share the material, enable instancing) and watch both the counter *and the CPU frame line* drop together.

**One power move.** Always show before/after on **two** meters, never one. Cutting draw calls from 3000 to 300 proves nothing if the frame time didn't move — that means draw-call submission was never your bottleneck and you just spent a day on the wrong rung. The counter is necessary evidence; the frame-time delta is the verdict.

**Blind spot.** The counter measures *quantity* of draws, not their *cost*. Three hundred draws of a heavy tessellated shader can be far worse than three thousand trivial ones. Low draw-call count is not a clean bill of health.

### The memory / allocation profiler

**What it is.** The managed-heap and bytes-allocated-per-frame view — the instrument for [L06](./lessons/L06-allocations-and-garbage-collection.md). It shows what is being allocated on the heap, from where, and when the garbage collector fires.

**How a staff engineer actually uses it.** When the frame-time graph shows periodic spikes, this is where you confirm the GC hypothesis: line up the spikes on the frame graph against GC events on the memory track. Then read *bytes allocated per frame* in the hot path and trace each allocation to its source — a `new List` in an update loop, string concatenation for a debug label that ships in release, boxing a struct into an `object` parameter, a closure capturing a local. The goal state from [L07](./lessons/L07-object-pooling-and-steady-state.md) is **zero allocations in steady-state gameplay**, and this instrument is how you prove you reached it.

**One power move.** Hunt the *hidden* allocations, not the obvious ones. Everyone sees the `new`. The staff engineer knows that `foreach` over some collection types allocates an enumerator, that lambdas capture, that string interpolation and `params` arrays allocate, and that a LINQ chain allocates at every link. The memory profiler's allocation call stacks are how you catch the invisible ones the source code doesn't announce.

**Blind spot.** It tells you *what allocates*, not whether that allocation actually *matters* to frame time. A one-time load-screen allocation of 40MB is fine; a 200-byte per-frame allocation that triggers collections mid-combat is the real enemy. Bytes-per-frame in the hot path is the number that matters — total heap size often isn't.

### The cache / microarchitecture profiler

**What it is.** Hardware-counter tooling (VTune, platform perf counters) that reports cache-miss rates, memory stalls, and instructions-per-cycle — the instrument behind [L08](./lessons/L08-data-locality-and-the-cache.md).

**How a staff engineer actually uses it.** Rarely, and last — only when a hot loop is already the confirmed bottleneck, is algorithmically as good as it's going to get, and *still* slow. Then you check whether the CPU is actually computing or mostly **stalled waiting on DRAM**. A high cache-miss rate on a loop that traverses many objects is the signal to restructure the data — Array-of-Structs to Struct-of-Arrays, pack the hot fields together, make the access pattern sequential — and re-measure the stall rate, not just the wall-clock time.

**One power move.** Reason about cache-line economics before you even open the tool: 64-byte lines, a miss costing 100–300ns versus ~1ns for a hit. If your hot loop touches one 4-byte field of a 128-byte struct, you're wasting ~97% of every cache line you pull, and you can predict a large SoA win before measuring. The profiler then confirms the prediction.

**Blind spot.** These counters are deep, noisy, and platform-specific, and they are almost never where a game's real problem lives. Reaching here first is premature optimization in its purest form — most frames are lost to draw calls, GC, or doing work you could have culled, long before cache layout matters.

---

## Choosing under pressure — which tool first

**"The game feels janky but the FPS counter says 60."** → Frame-time graph first. Average FPS is a comfort metric; you are almost certainly looking at periodic spikes (1% lows) the average hides. Read plateau-vs-spike, then follow the spike to its usual home: the memory/GC track.

**"Frame time is steadily over budget, always, everywhere."** → On-screen overlay to split CPU vs GPU, immediately. That one fork decides everything: CPU-bound sends you to the CPU profiler and the draw-call counter; GPU-bound sends you to the GPU capture tool to hunt overdraw and heavy shaders. Do the [L03](./lessons/L03-cpu-bound-or-gpu-bound.md) resolution-halving experiment if the overlay's split is ambiguous.

**"It spikes every couple of seconds, rhythmically."** → Memory/allocation profiler. Rhythmic spikes are the signature of GC pressure until proven otherwise. Confirm by aligning frame-graph spikes to GC events, then chase bytes-per-frame. Streaming and one-time shader compiles are the runner-up suspects if allocation is clean.

**"Draw-call count is enormous."** → Frame debugger to learn *why* things aren't batching — but only after confirming you're CPU-bound. A huge draw-call count on a GPU-bound frame is a red herring; the counter is a lead, not a verdict.

---

## Setup that pays rent

The staff move is that **the incident is not the time to add instrumentation.** By the time the frame is spiking in a playtest, you want the panel already wired. Configure this before you need it:

- **Frame-time and CPU/GPU overlay bound to a hotkey, on by default in dev builds.** If turning on the most basic gauge requires a code change, you will skip it under pressure and start guessing. Make it free to glance at.
- **Profiler markers around every major system** — rendering, physics, AI, animation, audio, scripting, gameplay. A timeline that reads in English is the difference between a five-minute diagnosis and an hour of decoding symbols. This is upfront work you do once and benefit from forever.
- **A saved, reproducible worst-case scene.** From [L02](./lessons/L02-measure-first-always.md): a scripted stress scene (peak enemy count, worst particle load, densest view) you can launch on demand. Every optimization gets validated against this same baseline, so results are comparable across weeks.
- **An allocation budget you actually watch.** A dev-build assert or on-screen counter that flags when steady-state gameplay allocates above a threshold catches the regression the day it lands, not in a shipped build's crash telemetry.
- **Automated perf runs in CI on the target device.** From [L10](./lessons/L10-the-optimization-discipline.md): a headless run of the stress scene that records frame time and fails the build when it crosses a threshold. Profile on the *target hardware* — the 2020 mid-range phone or the console, not your workstation — because the dev machine hides exactly the problems that ship. Performance you don't gate is performance you will silently lose to next month's feature.

---

## See also

- [Concepts ladder](./concepts.md) — the ten rungs these instruments serve.
- [Debugging at staff level](./debug.md) — how to *use* this panel when a frame goes bad.
- [Dictionary](./dictionary.md) — every term, defined.
- [Profiling & benchmarking](../profiling-benchmarking/_index.md) — the general discipline behind these game-specific tools.
- [Memory hierarchy & CPU caches](../memory-hierarchy-cpu-caches/_index.md) — the machine behind rung 8.
- [Garbage collection](../garbage-collection/_index.md) — the collector behind the rung-6 spikes.
