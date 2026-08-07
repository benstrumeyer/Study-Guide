# Game Performance & Optimization — Hitting Frame Budget

Every interactive game is racing a clock: the display refreshes on a fixed schedule, and the game must produce a finished picture before each refresh arrives. This lesson teaches you to think about that race the way working game engineers do — starting from the raw arithmetic of a frame budget and ending at the judgment of a staff engineer who knows when *not* to optimize. By the end you will be able to: convert between FPS and milliseconds fluently; read a frame-time graph and tell a spike from sustained slowness; diagnose whether a scene is CPU-bound or GPU-bound; drive a profiler to the exact function burning your budget; cut draw calls through batching and instancing; eliminate garbage-collector stutter through allocation discipline and object pooling; lay out data so the CPU's cache stops stalling; cull and LOD a large scene so it scales gracefully; and finally, author a whole-project performance budget and know when a system simply isn't worth touching.

The ten levels build strictly on each other. You cannot skip rungs — level 5's concepts assume you already think in milliseconds (level 1), already measure before touching code (level 2), already know which processor is bottlenecked (level 3), and already know how to drive a profiler to a specific function (level 4). Everything downstream compounds on everything upstream.

## How to use this lesson

Read it top to bottom once for the shape of the whole discipline, then treat each level's "Prove it" line as a real exercise — actually try it in a project or a demo scene, not just in your head. Use the Glossary at the end as a running reference during voice Q&A; ask to go deeper on any concept cluster and we can drill into intuition, mechanism, or pitfalls for that specific rung.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Convert FPS ↔ milliseconds fluently; explain the frame budget |
| 2 | Beginner | Read a frame-time graph; distinguish spikes from sustained slowness; measure before acting |
| 3 | Novice | Bisection-test a scene to declare it CPU-bound or GPU-bound |
| 4 | Novice | Drive a profiler to the single most expensive function on the worst frame |
| 5 | Intermediate | Diagnose and reduce draw-call/batch count via instancing, atlasing, batching |
| 6 | Intermediate | Find and eliminate per-frame heap allocations that trigger GC stutter |
| 7 | Advanced | Build a correct object pool achieving zero-allocation steady state |
| 8 | Advanced | Restructure hot-loop data layout (AoS→SoA) for cache efficiency |
| 9 | Expert | Apply culling, LOD, and asset budgets so frame time scales gracefully with scene size |
| 10 | Master | Author a per-system performance budget and a prioritized, cost-justified optimization plan |

---

## Level 1 · [Beginner] The Frame And The Budget

**Capability:** Convert between any FPS target and its per-frame millisecond budget (and back), explain why 16.6ms is the number for 60fps, and read an on-screen FPS/frame-time counter to say whether a game is hitting its budget.

**Concept cluster:** frame, frames per second (FPS), milliseconds per frame, frame budget, 60fps = 16.6ms, 30fps = 33.3ms, the game loop (update then render), smoothness vs stutter, refresh rate, target framerate.

### Teaching

Every game runs a loop: gather input, update the world, render a frame, repeat. This is the **game loop**, and one trip around it is one **frame**. The monitor refreshes at a fixed **refresh rate** (Hz) — 60Hz, 120Hz, 144Hz — and if the game hasn't finished a new frame by the next refresh, you get **tearing** (part old frame, part new frame shown at once) or **stutter** (the old frame repeats). The time available per frame is the **frame budget**: `1000ms ÷ target FPS`. At 60 FPS that's 16.6ms; at 30 FPS, 33.3ms; at 90 FPS (common for VR), 11.1ms; at 120 FPS, 8.3ms. These are hard ceilings, not aspirational targets — everything the frame does (physics, AI, animation, audio, scripting, and finally rendering) shares this one pool of milliseconds.

The critical shift this level teaches is moving from **FPS** (an intuitive, player-facing number) to **frame time in milliseconds** (the number engineers actually reason with), because the relationship between them is *not linear*. Going from 100 FPS to 90 FPS costs you only 1.1ms of frame time — invisible. Going from 30 FPS to 20 FPS costs you 16.7ms — a huge, visible stutter. The perceptual damage tracks the *change in frame time*, not the change in FPS. This is why "the game runs slowly" is an opinion but "the frame took 28ms against a 16.6ms budget" is a measurable, actionable fact.

Two processors share this budget in parallel: the **CPU** (game logic, physics, AI, scripts, audio, draw-call submission) and the **GPU** (rasterization, shading, the rendering pipeline). The frame is only as fast as whichever one finishes last — a preview of the CPU-bound/GPU-bound distinction that level 3 formalizes. A game "hits its budget" when frame time stays at or below target on the overwhelming majority of frames; occasional hitches (a GC pause, an asset stream-in) are normal in shipping games, and the goal is to bound the worst-case spikes to something imperceptible, calibrated to genre — competitive shooters need near-perfect consistency, turn-based strategy barely needs to care.

**Prove it:** On demand, convert any FPS target to its per-frame millisecond budget and back, explain why 16.6ms is the number for 60fps, and read an on-screen FPS/frame-time counter to say whether a game is hitting its budget.

---

## Level 2 · [Beginner] Measure First, Always

**Capability:** Capture a frame-time graph for a running scene, point to whether the problem is a periodic spike or a steady over-budget plateau, identify the worst frames, and state a measurement before proposing any change.

**Concept cluster:** measure before you optimize, frame-time graph vs average FPS, spikes vs sustained slowness, frame-time variance, hitches and stutter, percentile lows (1% lows / 99th percentile), perceived smoothness vs raw average, reproducible test case, the cardinal rule against guessing.

### Teaching

Average FPS is a comfort metric that lies by omission: a game that "averages 60fps" can still feel terrible if it periodically drops to 20fps for three frames, because averages wash out variance. The tool that reveals the truth is the **frame-time graph** — frame duration plotted against clock time — and its single most important feature is **shape**. There are two fundamentally different shapes demanding different diagnoses. A **plateau (sustained overrun)** is a frame time consistently elevated above budget with no dramatic spikes — something runs too expensive *every* frame (too many draw calls, a heavy shader, an expensive AI tick). A **spike / hitch** is frame time that mostly sits fine but periodically shoots up then returns to normal — something expensive happens *occasionally* (garbage collection, asset streaming, shader compilation, a periodic re-pathing). Misidentifying the shape sends you down the wrong rabbit hole entirely: optimizing shaders for a week fixes nothing if your real problem is periodic GC spikes.

**Frame-time variance** (or jitter) matters independently of the average: a game alternating between 14ms and 20ms every other frame feels worse than one locked at a slightly higher but *consistent* 17ms, because the brain is exquisitely sensitive to irregular rhythm. **Percentile lows** quantify this precisely — the **1% low** is the average frame time of the worst 1% of frames (equivalently, the 99th-percentile frame time); the **0.1% low** captures even more extreme outliers. The 1% low correlates far better with perceived smoothness than the average does: a game averaging 90fps with a 1% low of 30fps will feel terrible, while one averaging 70fps with a 1% low of 65fps feels great. Report both, always — average FPS alone is for marketing, not engineering.

Perceived smoothness is also shaped by **frame pacing** (regular vs irregular delivery to the display) and by whether a hitch coincides with player input (a 50ms hitch during idle panning is invisible; the same hitch during a button press feels catastrophic). None of this is measurable without a **reproducible test case**: a deterministic, isolated, fast-to-execute, documented scenario that reliably triggers the problem. Without reproducibility you cannot verify that a fix actually helped versus coincidental noise.

All of this cashes out in the **cardinal rule against guessing**: never propose an optimization without a measurement behind it. Guessing wastes effort on the wrong target and, worse, you can't tell afterward whether your change helped, hurt, or was irrelevant — the improvement (or lack of one) is indistinguishable from noise without a recorded baseline.

**Prove it:** On demand, capture a frame-time graph for a running scene, point to whether the problem is a periodic spike or a steady over-budget plateau, identify the worst frames, and state a measurement before proposing any change.

---

## Level 3 · [Novice] CPU-Bound Or GPU-Bound

**Capability:** Run two quick experiments — lower the render resolution and separately reduce simulated CPU work — and from how the frame time responds, correctly declare whether the scene is CPU-bound or GPU-bound.

**Concept cluster:** CPU vs GPU roles, the rendering pipeline at a high level, CPU-bound vs GPU-bound, main thread and render thread, parallel work and waiting/stalls, the bottleneck as the slowest stage, simple bisection tests (drop resolution to test GPU, reduce object count to test CPU), being bound by one resource at a time.

### Teaching

The CPU and GPU run in parallel but synchronize at frame boundaries: `frame_time ≈ max(cpu_time, gpu_time)`. On the CPU side, a frame does input processing, game logic, physics, animation, audio, culling, and draw-call submission. On the GPU side, for each draw call: vertex processing, rasterization, fragment shading, output merging (depth test, blending), and post-processing. Many engines separate a **main thread** (game logic) from a **render thread** (recording/submitting GPU commands), which itself runs concurrently with the **GPU track** — but the conceptual picture holds: whichever side finishes last determines frame time, and you are only ever **bound by one resource at a time**.

This produces the single most-missed insight in performance work: optimizing the *non-bottleneck* buys you nothing. If you're GPU-bound and you halve your script execution time, frame time barely moves — the GPU was already finishing last, so the CPU just idles longer waiting for it. The reverse is equally true. This is why diagnosing which side is bound must happen *before* you touch any code.

The diagnostic tool is the **bisection test**, which exploits the fact that CPU and GPU work scale differently with different knobs. **Experiment 1 (isolate GPU):** lower render resolution to roughly 50% (one-quarter the pixels) while leaving object count and logic untouched. If frame time drops sharply (30%+), you were **GPU-bound** — the GPU was the constraint. If it barely moves (<10%), you were **CPU-bound** the whole time — the GPU was already idle-waiting. **Experiment 2 (isolate CPU):** restore resolution, then meaningfully cut CPU-side work — halve active AI agents, disable physics on most objects. A sharp frame-time drop here means **CPU-bound**; little change confirms **GPU-bound**. Running both experiments together triangulates a confident answer; if both move the needle, you're near parity between the two.

Common CPU-bound causes: too many complex-scripted/AI objects, expensive physics with many rigid bodies, heavy animation (many bones, IK), too many draw calls (CPU submission overhead, distinct from GPU pixel cost), expensive culling, GC spikes. Common GPU-bound causes: high resolution (fragment shader cost scales roughly with pixel count — doubling resolution ~quadruples GPU work), expensive fragment shaders, heavy geometry, many dynamic lights/shadows, expensive post-processing, overdraw from transparency. Crucially, the bound side can *shift* between scenarios — a forest level might be GPU-bound (many effects, little AI) while a town level is CPU-bound (hundreds of NPCs, few effects) — so run the bisection per scenario, not once globally.

**Prove it:** On demand, run two quick experiments — lower the render resolution and separately reduce simulated CPU work — and from how the frame time responds, correctly declare whether the scene is CPU-bound or GPU-bound.

---

## Level 4 · [Novice] Driving A Profiler

**Capability:** Open a profiler, capture a session over the worst-case scene, and identify the single most expensive function or system on a bad frame using self-time and the call tree — not by guessing.

**Concept cluster:** profiler types (timeline/instrumented vs sampling), capturing a session, the hot path, self time vs total/inclusive time, call tree and flame graph, profiler markers/scopes, main-thread vs render-thread tracks, capturing the worst frame specifically, profiling a representative scenario.

### Teaching

Knowing "the CPU is the bottleneck" tells you which processor is busy; a profiler tells you which *function* is eating that time. There are two fundamental profiler designs. **Instrumented (timeline) profilers** require explicit begin/end markers placed around named code regions — precise (you see exactly the hierarchy you labeled) but only covers what's instrumented; an unmarked function vanishes into its parent's cost. **Sampling profilers** interrupt execution on a timer (e.g. every 1ms) and record the call stack, building a statistical picture with zero instrumentation cost but noisy for very short, frequently-called functions. Most production game profilers blend both approaches.

The output is a **call tree** (hierarchical list: who called whom, with timings) or its visual twin, the **flame graph** (x-axis = time, y-axis = call depth, bar width = duration). The single most important distinction to internalize is **self time vs total (inclusive) time**. Total time is entry-to-exit including everything called; self time is just the function's own work, excluding callees. Sorting by total time is a trap — it always surfaces the main loop or top-level dispatcher, which has huge total time but near-zero self time because it's just an envelope. **Always sort by self time first** — that's where actual work happens and where your first optimization target lives.

Modern engines expose multiple tracks: **main thread** (game logic, scripting, physics, AI, animation), **render thread** (translates draw commands into GPU API calls, often a frame behind), the **GPU track** itself, and **worker/job threads**. A spike on one track has a completely different cause and fix than the same spike on another — never assume "CPU-bound" means "too much game logic" when it might mean the render thread is choking on draw-call submission.

The workflow: reproduce the worst-case scenario reliably, warm up the game (skip the first few seconds of JIT/shader-compile noise), capture a session, scrub to the **worst frame** specifically (not an average frame — players notice hitches, not averages), read the widest top-level region on that frame's timeline, then drill into the call tree sorted by self time until you hit a leaf function with high self time and no meaningful children. That leaf, plus its **call count** (a function costing 0.01ms called 10,000 times per frame is 100ms total — call count and per-call cost are both essential), is your **hot path** — the specific, falsifiable finding you act on. Add **profiler markers/scopes** to your own systems as you write them; unlabeled code is an invisible blob in the profiler.

**Prove it:** On demand, open a profiler, capture a session over the worst-case scene, and identify the single most expensive function or system on a bad frame using self-time and the call tree — not by guessing.

---

## Level 5 · [Intermediate] Draw Calls And Batching

**Capability:** Read the draw-call/batch count for a scene, explain why it's high, and reduce it through instancing, atlasing, or merging materials — then show the before/after on both the counter and the frame time.

**Concept cluster:** draw call, render state and state changes, batching, GPU instancing, static vs dynamic batching, texture atlasing, material/shader as a batch boundary, overdraw, fill rate, vertex vs fragment cost, transparency and blending cost.

### Teaching

A **draw call** is a CPU command telling the GPU to render a mesh with the currently bound **render state** — shader, textures, blend mode, depth settings, render target. The draw call itself isn't expensive; the **state change** preceding it is, because reconfiguring the GPU pipeline requires driver work and can stall in-flight work. A scene of a thousand tiny distinct objects — each with its own material — can become CPU-bound purely from submission overhead, even though the actual pixel work is trivial. Rough platform guidance (starting points, not hard limits): mobile wants under 100–200 draw calls; PC/console tolerates 1,000–2,000 if individual draws are cheap; WebGL is closer to mobile.

**Batching** merges multiple draws into one. **Static batching** pre-combines the geometry of non-moving objects sharing a material into one mesh at build/load time — zero runtime CPU cost, more memory. **Dynamic batching** combines small meshes at runtime each frame — has real CPU overhead and tight vertex-count limits, so it isn't a free default. **GPU instancing** is the premium technique: one draw call plus a buffer of per-instance data (transform, color) renders hundreds of copies of the *same mesh* with the *same material* — the GPU parallelizes the work itself. The strict precondition for any batching is shared material state: different shader, texture, or even shader *variant* (different keyword flags) breaks the batch.

Since materials are usually the real reason draw calls explode (not raw geometry), **texture atlasing** packs many small textures into one large sheet so objects that would otherwise need different materials can share one and batch together — with real costs: atlas size must fit target VRAM, textures must share compression/format, and mip bleeding requires padding between regions.

Beyond draw-call *count*, there's a separate pixel-side cost: **overdraw** — shading the same pixel multiple times, worst with stacked transparent surfaces, which can't use early depth-test rejection and must sort back-to-front. **Fill rate** is the GPU's pixel-shading throughput; you're fill-rate-bound when frame time scales with resolution rather than polygon count. **Vertex cost** scales with triangle count (rarely the bottleneck — GPUs are extremely fast at vertices); **fragment cost** scales with pixels-covered × shader complexity (usually the bigger lever). Transparency is doubly expensive: no depth-test culling, and sort-order dependency prevents both early rejection and instancing of the sorted objects — prefer alpha-test (a binary discard, batchable with opaques) over alpha-blend where visually acceptable.

**Prove it:** On demand, read the draw-call/batch count for a scene, explain why it is high, and reduce it through instancing, atlasing, or merging materials — then show the before/after on both the counter and the frame time.

---

## Level 6 · [Intermediate] Allocations And Garbage Collection

**Capability:** Use a profiler's memory view to find what is allocating each frame in a hot loop, and rewrite it to allocate (near) zero per frame, demonstrating the GC spikes disappear from the frame-time graph.

**Concept cluster:** stack vs heap, allocation cost, per-frame allocations, managed memory and the garbage collector, GC pause/stop-the-world, why GC spikes line up with frame hitches, allocation-free hot loops, hidden allocations (boxing, closures, temporary collections, string building), measuring bytes allocated per frame.

### Teaching

Memory lives in two fundamentally different places. The **stack** behaves like nested boxes: a function call pushes a frame, local variables live in it, the frame pops on return — essentially free, since it's just moving a stack-pointer register, but lifetime is scoped to the call. The **heap** is a large shared pool with runtime-managed, arbitrary-lifetime allocation — flexible, but every `new` requires bookkeeping (finding free space, writing an object header, potentially syscalling the OS), and *someone* has to eventually reclaim it.

In managed runtimes (C# in Unity, GDScript in Godot, Java-based engines), that reclaimer is the **garbage collector**, which periodically walks live references from roots (stack vars, statics, registers) and reclaims anything unreachable. Most modern GCs are **generational**: new allocations go into a young generation/nursery, collected cheaply and often because most objects die young; survivors get promoted to an old generation, whose collections are much more expensive. The dangerous word is **stop-the-world**: many GC implementations must halt all application threads to safely walk the heap. A 5ms pause is invisible in most software; at 60Hz (16.6ms budget) it eats 31% of a single frame in one unpredictable shot, and it correlates exactly with the periodic spikes you learned to spot in level 2 — zoom into any such spike and you'll usually find a GC event sitting right under it.

The fix targets **per-frame allocations**, and the culprits are often invisible in a casual code read: **boxing** (wrapping a value type as `object` — a single `Debug.Log("HP: " + hp)` where `hp` is an int boxes *and* allocates a string, every call); **string concatenation** (strings are immutable — every `+` builds a new string); **temporary collections** (`new List<T>()` inside a hot function, discarded each call); **closures/lambdas** that capture locals (compiler-generated heap objects, and LINQ compounds this by allocating a new enumerable per operator); **iterator methods/coroutines** (`yield return` compiles to a heap-allocated state machine); and the **interop boundary** between a managed scripting layer and an unmanaged engine core, which can allocate wrapper objects invisibly from your code's perspective.

The workflow is concrete: pick a hot loop, open the profiler's memory/allocation view (Unity's GC Alloc column, Unreal Insights' memory track, dotnet-trace/PerfView for .NET), run a representative scenario, sort by GC Alloc descending (the top 2–3 entries usually account for 80–90% of the damage), trace each to its call site, and rewrite using pre-allocated, reused buffers (`list.Clear()` resets size without freeing the backing array) — with pre-sized capacity so growth doesn't itself allocate. Re-profile and confirm the GC Alloc column reads near-zero and the frame-time spikes have flattened. Note the scope: zero-allocation is a goal for hot *gameplay* paths, not every code path in the game — one-time level-load allocations are fine.

**Prove it:** On demand, use a profiler's memory view to find what is allocating each frame in a hot loop, and rewrite it to allocate (near) zero per frame, demonstrating the GC spikes disappear from the frame-time graph.

---

## Level 7 · [Advanced] Object Pooling And Steady State

**Capability:** Implement an object pool for a frequently spawned-and-destroyed entity (bullets, particles, enemies), warm it at load, and prove the steady-state gameplay shows no GC spikes and stable frame time.

**Concept cluster:** object pool, preallocation/warming the pool, acquire and release lifecycle, resetting state on reuse, avoiding runtime spawn/destroy, steady-state zero-allocation, pool sizing and growth policy, pooling beyond objects (buffers, particles, audio sources), pitfalls (stale state, leaks, returning twice).

### Teaching

Level 6 taught you to eliminate *accidental* garbage. But some object churn is deliberate and unavoidable — bullets fire and expire, particles spawn and die, enemies appear and are destroyed. You can't always pre-allocate everything statically because you don't know demand in advance, and keeping everything permanently alive wastes memory. The answer is the **object pool**: a fixed collection of pre-constructed instances, divided into an **available** collection (parked, ready to lend — typically a stack for cache-friendliness, or a queue to avoid visual repetition in effects) and an **in-use** collection (currently live), with two operations: **acquire** (move an instance from available to in-use) and **release** (reset it and move it back). Neither operation touches the heap allocator at all — you're just shuffling references and toggling activity.

Runtime spawn/destroy is expensive for reasons beyond the raw allocation: heap allocation itself, constructor/initializer chains cascading through nested prefabs, asset reference-counting, and engine-subsystem registration (physics broadphase, renderer culling structures, audio mixer) — plus, on managed runtimes, the destroyed object becomes garbage the GC must later find. **Preallocation ("warming the pool")** does all of this once, at load time, before the first frame of gameplay, so the game loop never sees the cost.

The single most dangerous step is **resetting state on reuse**. A released bullet still carries residual velocity, a damage-dealt flag, a target reference from its previous life. The reset function must be *exhaustive* — touch every mutable field explicitly; the one field you forget becomes a heisenbug months later. **Pool sizing** requires measurement, not guessing: profile peak concurrent demand, size to the peak (not the average) with a safety margin, and pick a **growth policy** for the empty-pool case — expand (allocate more, one GC spike, then never again), warn-and-expand (same, but logged so you can right-size before shipping), or reject (fine for cosmetic effects, never for gameplay-critical objects).

The pattern generalizes well beyond game entities: **buffer pools** (`ArrayPool<T>` in .NET for networking/serialization scratch space), pooling the *component hosting* a particle system rather than individual particles, **audio source pooling** (replacing per-sound-event Instantiate/Destroy), and UI **virtual lists/recycler views** that reuse row widgets instead of creating one per data item.

**Prove it:** On demand, implement an object pool for a frequently spawned-and-destroyed entity (bullets, particles, enemies), warm it at load, and prove the steady-state gameplay shows no GC spikes and stable frame time.

---

## Level 8 · [Advanced] Data Locality And The Cache

**Capability:** Take a hot loop that iterates many objects, restructure its data layout (e.g. SoA, packing hot fields together, contiguous arrays) to improve cache behavior, and measure the resulting frame-time improvement.

**Concept cluster:** memory hierarchy, CPU cache and cache lines, cache hit vs miss, the cost of a miss relative to compute, data locality, sequential vs random access, Array of Structs (AoS) vs Struct of Arrays (SoA), hot vs cold data separation, data-oriented design, pointer chasing and fragmentation, prefetch-friendly layouts.

### Teaching

Modern CPUs are rarely limited by raw arithmetic throughput — they're limited by memory latency. The **memory hierarchy** — registers (<1 cycle) → L1 (~4–5 cycles, tens of KB) → L2 (~12–15 cycles, hundreds of KB) → L3 (~30–50 cycles, tens of MB, shared) → DRAM (~100–300 cycles) — exists to hide the enormous gap between CPU speed and RAM speed. A **cache line** (typically 64 bytes) is the unit of transfer: touching one byte loads the surrounding 64. A **cache hit** costs a handful of cycles; a **cache miss** forcing a DRAM fetch costs 100–300 cycles — easily 50–100× slower than a hit, and this stalls the CPU pipeline while it waits. The **hardware prefetcher** predicts sequential access patterns well and stays ahead of a tight loop over a contiguous array, but it is defeated by random access, linked lists, and **pointer chasing** — following a reference to find the next reference, where each dereference risks landing on an unrelated, uncached memory region.

The practical consequence, and the central insight of **data-oriented design**, is that *how* you lay data out in memory matters as much as your algorithms. **Array of Structs (AoS)** — the natural object-oriented default — stores each entity's full struct contiguously: `[pos,vel,health,ai_state][pos,vel,health,ai_state]...`. If your hot loop only needs `position` and `velocity`, you're still loading the entire struct into cache, wasting most of every cache line on fields you don't touch this pass. **Struct of Arrays (SoA)** stores each field in its own contiguous array — `positions[]`, `velocities[]`, `healths[]` — so a loop reading only positions touches only position bytes; every cache line is 100% useful, and the sequential access pattern lets the prefetcher run ahead almost for free. Measured speedups of 2–10× over AoS are typical for large object counts, though the exact number depends heavily on struct size, hot/cold ratio, and object count — always measure rather than assume, and note the technique only helps when a loop touches a *subset* of an object's fields; if every loop reads every field, AoS and SoA move equal bytes.

This generalizes to **hot/cold data separation**: split a struct into a "hot" subset (fields read every frame — position, velocity) and a "cold" subset (fields read rarely — AI state, animation ID, config values), stored as parallel arrays indexed identically. The physics solver iterates only the hot array and never pays for cold-field cache pollution. Real engines industrialize exactly this idea: Unity's DOTS/ECS stores components in 16KB contiguous "chunks" per archetype; Unreal's Mass framework uses chunk-based SoA for large crowds; both exist because the data-layout win is largely independent of algorithmic sophistication.

Two caveats worth carrying forward: benchmarking with too few objects (under ~1,000, everything fits in L1/L2 regardless of layout, hiding the effect) gives false negatives; and layout optimization multiplies the efficiency of an already-correct algorithm — it does not substitute for fixing an O(n²) loop.

**Prove it:** On demand, take a hot loop that iterates many objects, restructure its data layout (e.g. SoA, packing hot fields together, contiguous arrays) to improve cache behavior, and measure the resulting frame-time improvement.

---

## Level 9 · [Expert] Culling, LOD, And Asset Budgets

**Capability:** Devise and apply a culling-plus-LOD strategy for a large scene — cut what is off-screen or hidden, swap distant objects to cheaper versions, right-size assets — and show frame time staying near budget as scene size grows.

**Concept cluster:** frustum culling, occlusion culling, distance culling and draw distance, level of detail (LOD) and LOD transitions, mip-mapping, impostors/billboards, texture compression and resolution budgets, mesh decimation/polygon budgets, audio and asset memory footprint, streaming, scaling frame time with scene complexity.

### Teaching

Every technique in levels 5–8 makes individual operations faster; this level is about not doing unnecessary work at all — and the leverage is extreme, because the cost of *not* issuing a draw call is essentially zero. **Frustum culling** tests each object's cheap bounding proxy (an AABB or bounding sphere, never the full mesh) against the camera's six-plane view volume and skips the draw call entirely if it's fully outside — a tree behind the player never reaches the GPU. At scale, spatial partitioning (octrees, BVHs) prunes whole subtrees with one test, turning an O(N) check into roughly O(log N). **Distance culling / draw distance** is the bluntest lever: shrink the far plane and everything beyond is culled automatically.

**Occlusion culling** goes further: if a building blocks the view of a street, everything on that street is culled too, even though it's inside the frustum. This is harder because it needs depth information — techniques include CPU-side software rasterization against a coarse depth buffer built from tagged "occluder" meshes, GPU hardware occlusion queries (cheap but laggy by a frame or two, risking one-frame ghost draws), and portal/cell-based culling for architecture-heavy interiors (trace the camera through doorway "portals," anything in a non-visible cell is trivially culled). Occlusion culling earns its keep in dense, architecturally complex scenes; it does almost nothing in open, occluder-free terrain, where distance culling and aggressive LOD carry the load instead.

**Level of detail (LOD)** swaps a distant object's mesh for a progressively simpler version — a character at 100m might render at 200 triangles instead of 20,000 — switched by screen-coverage percentage rather than raw distance (screen coverage naturally adapts to FOV and resolution changes). Hard LOD switches cause visible "popping"; mitigations include dithered cross-fade transitions (both LODs render briefly, blended via a screen-space dot pattern) or continuous/geomorphed LOD (smooth vertex interpolation, rarer in modern pipelines). At extreme distance, even the cheapest LOD mesh can be replaced by an **impostor/billboard** — a single camera-facing quad textured with a pre-rendered image, sometimes from multiple baked angles to fake rotation.

**Mip-mapping** applies the same "don't do unnecessary work" logic to textures: a pre-generated chain of progressively halved copies lets the GPU sample the resolution that actually matches the surface's screen coverage, avoiding both aliasing and wasted texture-cache bandwidth for distant surfaces — for only ~33% extra storage, so skipping it is nearly always a mistake. **Texture compression** (BC1/BC3/BC7 on PC/console, ASTC on mobile) shrinks VRAM and bandwidth 4–8× with mild, usually-imperceptible quality loss (use BC5, not BC1, for normal maps specifically). **Texture resolution budgets** and **mesh polygon budgets** are the upstream authoring discipline: agree in advance that hero assets get more triangles/pixels than background props, sized to the closest distance the player will actually view them from — sub-pixel triangles aren't just wasted, they can be actively slower due to rasterizer quad-overdraw. **Asset streaming** extends all of this across time: load and unload assets as the player moves, using priority-by-distance, predictive prefetching along known paths, or virtual/sparse texturing so arbitrarily large worlds stay within a bounded VRAM footprint — the central risk being streaming latency causing pop-in or hitches if the stream falls behind the player.

The payoff, tested directly: without these techniques frame time scales roughly linearly with scene content; with them in place you target **sublinear scaling** — doubling world size should not double frame time, because most of what's added is off-screen, occluded, or rendering at a cheap LOD.

**Prove it:** On demand, devise and apply a culling-plus-LOD strategy for a large scene — cut what is off-screen or hidden, swap distant objects to cheaper versions, right-size assets — and show frame time staying near budget as scene size grows.

---

## Level 10 · [Master] The Optimization Discipline

**Capability:** Author a performance budget for a project — per-system millisecond allocations against a target device and framerate — and a prioritized optimization plan ordered by measured impact, with explicit do-not-optimize calls.

**Concept cluster:** per-system frame budgets, platform and hardware targets, profiling on target devices not the dev machine, premature optimization, Amdahl's law and theoretical maximum gain, cost/benefit and effort-vs-impact, regression tracking and performance CI, knowing when not to optimize, holistic perf strategy across a team, readability/maintainability tradeoffs.

### Teaching

Every technique from levels 1–9 is a tool; mastery is knowing when and whether to reach for each one. The frame budget is a finite resource to be *deliberately allocated*, not discovered by accident — a **per-system frame budget** assigns explicit millisecond targets to rendering, physics, AI, audio, and scripting against a *specific device and framerate*, turning "make it faster" into a concrete, communicable constraint the whole team can plan against.

**Target device is not your dev machine**, and this is where experienced engineers still get burned: a workstation has a fast CPU, large caches, a discrete GPU, NVMe storage, and no thermal throttling in a cool room. A three-year-old mid-range phone has none of that, and after several minutes of sustained play, **thermal throttling** can cut GPU performance 20–40% — invisible in a five-second profiling capture on a freshly-booted device. The rule is absolute: profile on the actual target hardware, in a realistic session length, or you are guessing.

**Amdahl's law** is the governing math for prioritization: if a system consumes fraction *f* of frame time and you speed it up by factor *S*, total speedup is `1 / ((1−f) + f/S)`, and the ceiling as S→∞ is `1 / (1−f)`. If physics is 2% of your frame, making it infinitely fast saves at most 2% — the profiler's proportional breakdown (from level 4) *is* the governing document for where effort can possibly pay off, before you touch anything. This feeds directly into **cost/benefit and effort-vs-impact** thinking: rank candidate optimizations by milliseconds-recoverable ÷ engineering-days, and work the list top-down — a system 6ms over budget beats one 0.5ms over budget every time, regardless of which is more interesting to fix.

**Premature optimization** — Knuth's "root of all evil" — is optimizing before a profiler trace shows the code is actually a bottleneck; the cost isn't just wasted time but the resulting obfuscated, brittle code that nobody wants to touch afterward. The antidote is measurement-first, without exception. Symmetrically, **knowing when not to optimize** is the hardest and most senior-marking skill: looking at a system running comfortably under its budget and explicitly writing "do not touch" rather than yielding to the itch to "clean up" code that looks inefficient but isn't costing anything.

At the team level, performance degrades through **diffuse contribution** — no single change broke the budget, but an extra material slot here, one more AI sweep there, one more concurrent audio voice, collectively consume the remaining headroom. The countermeasures are structural: a visible, shared budget dashboard; named owners per system with authority to push back; a perf review gate in the content pipeline (an asset that blows its polygon/texture budget doesn't merge silently); and **performance CI / regression tracking** — automated frame-time benchmarks on a fixed, deterministic scenario that fail the build if frame time crosses a threshold, catching regressions within a day rather than after they compound for months. Budgets should always carry 10–15% headroom to absorb the unpredictable (a GC pause, an OS interrupt, next month's added particle effect) — a budget summing exactly to the frame time has no margin for the first surprise.

Finally, the **readability/maintainability tradeoff**: optimizations that meaningfully hurt code clarity earn a mandatory comment stating what was done, why, the measured gain, and on what device/build — otherwise it's a time bomb for the next engineer. And readability that costs nothing in performance should never be sacrificed in the name of a "performance mindset" applied to code that was never hot in the first place.

**Prove it:** On demand, author a performance budget for a project — per-system millisecond allocations against a target device and framerate — and a prioritized optimization plan ordered by measured impact, with explicit do-not-optimize calls.

---

## Glossary

**Acquire (pool)** — Retrieving a pre-created object from a pool instead of allocating a new one.

**Allocation cost** — The CPU time/memory overhead of creating a new object or memory block; compounded by GC pressure (managed) or fragmentation (native).

**Amdahl's Law** — The max speedup from optimizing one part of a system is bounded by the fraction of total time that part consumes: `1/((1−f)+f/S)`.

**Array of Structs (AoS)** — Layout where each array element is a struct holding all fields for one entity; reading one field for many entities wastes cache bandwidth on unneeded interleaved fields.

**Asset memory footprint** — Total RAM/VRAM consumed by loaded assets.

**Batching** — Combining multiple draw calls into one by grouping geometry/instances sharing material/render state.

**Billboard / Impostor** — A camera-facing 2D quad (or multi-angle baked set) replacing a full 3D mesh at distance.

**Bottleneck** — The single pipeline stage that determines overall throughput; the system can't go faster than its slowest stage.

**Boxing** — Wrapping a value type in a heap-allocated reference-type wrapper; a hidden GC-pressure source.

**Cache hit / Cache miss** — A memory access satisfied by (hit) or not found in (miss) the CPU cache; a miss costs 100–300+ cycles.

**Cache line** — The smallest unit (typically 64 bytes) transferred between RAM and cache.

**Call tree / Flame graph** — Hierarchical (tree) or visual (flame) representation of profiler timing data showing callers and callees.

**Cardinal rule (profiling)** — Never guess which code is slow; always measure first.

**CPU-bound / GPU-bound** — Condition where the CPU or GPU respectively is the bottleneck, finishing last while the other side waits.

**Culling** — Excluding objects from rendering because they can't contribute to the visible image (frustum, occlusion, distance).

**Data locality / Data-oriented design (DOD)** — Organizing data so items accessed together in time sit together in memory; DOD structures code around hardware memory realities rather than OOP abstraction.

**Draw call** — A CPU command telling the GPU to render geometry with the current render state; overhead lives mostly in state changes, not the call itself.

**Fill rate** — The GPU's pixel-shading throughput; the bottleneck when overdraw or shader complexity dominates.

**Frame / Frame budget / Frame time** — One loop iteration; the max time allowed per frame (16.6ms at 60fps); the actual milliseconds a frame took.

**Frame-time graph / variance** — A chart of frame duration over time; the degree frame times fluctuate (high variance = stutter even at good averages).

**Garbage collector (GC) / GC pause (stop-the-world)** — Runtime subsystem reclaiming unreachable heap memory; a pause where all threads halt so the GC can safely traverse the heap.

**GPU instancing** — Rendering many copies of one mesh in a single draw call via per-instance data buffers.

**Heap / Stack** — Dynamically-lived, runtime-managed memory (heap) vs. scoped, near-free, automatically-reclaimed call-frame memory (stack).

**Hitch / Stutter / Spike** — A frame (or short run) taking dramatically longer than normal, perceived as a freeze or jerk.

**Hot path** — The chain of function calls accounting for the largest share of frame time on a bad frame.

**LOD (Level of Detail)** — Multiple pre-built quality versions of an asset, switched by distance/screen coverage.

**Object pool** — A fixed set of pre-allocated, reusable instances lent out (acquire) and returned (release) instead of created/destroyed.

**Occlusion culling** — Skipping objects hidden behind opaque geometry, even if inside the view frustum.

**Overdraw** — Shading the same screen pixel multiple times in one frame; costly with stacked transparency.

**Per-system frame budget** — A specific millisecond target assigned to each major subsystem (AI, physics, rendering, etc.).

**Percentile lows (1% / 0.1%)** — Frame-time stats capturing the worst frames; correlate strongly with perceived stutter.

**Performance CI / regression** — Automated frame-time benchmarks gating builds; a change that measurably worsens performance.

**Premature optimization** — Optimizing before profiling confirms an actual bottleneck; wastes time and often targets the wrong code.

**Profiler (instrumented vs sampling)** — A tool measuring where time is spent; instrumented uses explicit markers (precise, limited coverage), sampling interrupts periodically (statistical, zero-instrumentation).

**Refresh rate** — How many times per second a display redraws, in Hz.

**Reproducible test case** — A deterministic, isolated, fast, documented scenario for reliably triggering and measuring a problem.

**Self time / Total (inclusive) time** — Time in a function's own code excluding callees, vs. including everything it called; always sort by self time to find real work.

**Steady-state zero-allocation** — A gameplay state producing no heap allocations, achieved via pooling and pre-allocation.

**Struct of Arrays (SoA)** — Layout storing each field of all entities in its own contiguous array; cache-efficient when a loop touches a field subset.

**Texture atlas** — A single large texture packing many smaller ones, enabling shared-material batching.

**VSync (Vertical Synchronization)** — Locks frame presentation to the display refresh cycle to prevent tearing, at the cost of potential added latency.
