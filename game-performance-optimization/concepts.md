# Game Performance & Optimization — Hitting Frame Budget
## The CONCEPTS Ladder

This ladder maps the terrain from zero to mastery across ten rungs. Each rung names an idea cluster, pairs it with a proof artifact (the "handle") that demonstrates genuine understanding, and points to the matching lesson. The rungs are ordered by dependency: concepts on rung N assume fluency in rungs 1 through N−1. You cannot skip rungs — the handle for each rung requires vocabulary and intuitions built on everything below it.

---

## Rung 1 · [Beginner] The Frame And The Budget

**Concept cluster:** frame, frames per second (FPS), milliseconds per frame, frame budget, 60fps = 16.6ms, 30fps = 33.3ms, the game loop (update then render), smoothness vs stutter, refresh rate, target framerate

Every interactive game runs a loop: gather input, update the world, render a frame, repeat. The monitor refreshes at a fixed rate — typically 60 Hz or 120 Hz — and to display smooth motion the game must deliver a new image before each refresh arrives. That deadline is the frame budget. At 60 fps the budget is 1000ms ÷ 60 ≈ 16.6ms. At 30 fps it doubles to ≈ 33.3ms. Miss the deadline and the monitor either repeats the last frame (causing a visible stutter) or tears across two frames. Performance work is the discipline of fitting all of a frame's computation — physics, AI, animation, audio, rendering — inside that fixed time box.

Understanding the budget as a concrete number in milliseconds is the prerequisite for everything that follows. "The game runs slowly" is an opinion; "the frame took 28ms against a 16.6ms budget" is a measurable fact you can act on. This shift — from qualitative complaint to quantified constraint — is the first skill. See **L1**.

**Handle:** On demand, convert between any FPS target and its per-frame millisecond budget (and back), explain why 16.6ms is the number for 60fps, and read an on-screen FPS/frame-time counter to say whether a game is hitting its budget.

---

## Rung 2 · [Beginner] Measure First, Always

**Concept cluster:** measure before you optimize, frame-time graph vs average FPS, spikes vs sustained slowness, frame-time variance, hitches and stutter, percentile lows (1% lows / 99th percentile), perceived smoothness vs raw average, reproducible test case, the cardinal rule against guessing

Average FPS is a comfort metric. A game that runs at "60fps average" can still feel terrible if every few seconds it drops to 20fps for three frames — those spikes are hitches, and humans notice them acutely. A frame-time graph (time per frame plotted over clock time) reveals both problems: a sustained plateau above budget means you're consistently slow; sharp spikes mean something is occasionally catastrophic. Percentile lows (commonly 1% lows, meaning the worst 1% of frames) quantify the spike problem in a single number.

The cardinal rule is: measure first, always. Optimizing without a measurement is guessing, and guessing wastes effort on the wrong place. Before touching a single line of code you need a reproducible test case and a baseline graph. Every optimization you make later will be validated by its effect on this same graph. See **L2**.

**Handle:** On demand, capture a frame-time graph for a running scene, point to whether the problem is a periodic spike or a steady over-budget plateau, identify the worst frames, and state a measurement before proposing any change.

---

## Rung 3 · [Novice] CPU-Bound Or GPU-Bound

**Concept cluster:** CPU vs GPU roles, the rendering pipeline at a high level, CPU-bound vs GPU-bound, main thread and render thread, parallel work and waiting/stalls, the bottleneck as the slowest stage, simple bisection tests (drop resolution to test GPU, reduce object count to test CPU), being bound by one resource at a time

The CPU and the GPU work in parallel but must synchronize at frame boundaries. The CPU runs game logic (physics, AI, scripting, audio, draw-call submission) while the GPU executes the rendering pipeline (geometry transformation, rasterization, shading). If the CPU finishes its work and sits waiting for the GPU, the GPU is the bottleneck — you are GPU-bound. If the GPU sits idle waiting for the CPU to submit commands, the CPU is the bottleneck — you are CPU-bound. At any given moment only one of these is the limiting factor.

Two quick experiments establish which: halve the render resolution (cheap GPU work, same CPU work) and watch whether frame time drops — if it does, the GPU was the constraint. Then reduce the number of simulated objects (cheap CPU work, same GPU work) and watch for a CPU-side drop. This bisection is not perfectly precise, but it cuts the search space in half immediately and stops you spending a day tuning shaders when the real problem is an AI loop. See **L3**.

**Handle:** On demand, run two quick experiments — lower the render resolution and separately reduce simulated CPU work — and from how the frame time responds, correctly declare whether the scene is CPU-bound or GPU-bound.

---

## Rung 4 · [Novice] Driving A Profiler

**Concept cluster:** profiler types (timeline/instrumented vs sampling), capturing a session, the hot path, self time vs total/inclusive time, call tree and flame graph, profiler markers/scopes, main-thread vs render-thread tracks, capturing the worst frame specifically, profiling a representative scenario

Declaring "the CPU is the bottleneck" tells you which processor is busy; a profiler tells you which function is eating that time. Instrumented profilers inject timing markers around named scopes; sampling profilers interrupt the CPU at regular intervals and record the call stack. Both produce a timeline of named blocks and a call tree. The key metrics are self time (time spent in a function excluding its callees — the actual work done there) and total/inclusive time (self plus everything it called). Flame graphs are a visual encoding of the call tree: the width of each bar is proportional to the time it consumed.

Most engines expose profiler marker APIs so you can annotate your own systems. The workflow is: reproduce the worst-case scene, capture a session, navigate to the worst frame on the timeline, and read down the call tree by self time until you find the most expensive leaf. That leaf is your first optimization target. Everything else you do in the guide is a technique to fix what the profiler points at. See **L4**.

**Handle:** On demand, open a profiler, capture a session over the worst-case scene, and identify the single most expensive function or system on a bad frame using self-time and the call tree — not by guessing.

---

## Rung 5 · [Intermediate] Draw Calls And Batching

**Concept cluster:** draw call, render state and state changes, batching, GPU instancing, static vs dynamic batching, texture atlasing, material/shader as a batch boundary, overdraw, fill rate, vertex vs fragment cost, transparency and blending cost

A draw call is a command the CPU sends to the GPU to render a mesh with a given material. Each draw call carries overhead on both sides: the CPU must set up GPU state (shaders, textures, blend modes) and the GPU must process the state change before drawing. On modern APIs (Vulkan, Metal, DirectX 12) raw draw-call overhead is lower than on legacy APIs (OpenGL, D3D11), but state changes and command recording still cost time. A scene with thousands of tiny draw calls can become CPU-bound on the submission thread alone.

Batching solves this by merging multiple objects into a single draw call. Static batching pre-merges geometry at build time for objects that never move. GPU instancing renders hundreds of copies of the same mesh in one call by passing per-instance data (position, color, scale) in a buffer. Texture atlasing packs many small textures into one large sheet so objects sharing the atlas can share a material and be batched together. Overdraw — drawing the same pixel multiple times — costs fill rate, which is a GPU bottleneck distinct from draw-call count; transparent surfaces sorted back-to-front are the biggest overdraw source. See **L5**.

**Handle:** On demand, read the draw-call/batch count for a scene, explain why it is high, and reduce it through instancing, atlasing, or merging materials — then show the before/after on both the counter and the frame time.

---

## Rung 6 · [Intermediate] Allocations And Garbage Collection

**Concept cluster:** stack vs heap, allocation cost, per-frame allocations, managed memory and the garbage collector, GC pause/stop-the-world, why GC spikes line up with frame hitches, allocation-free hot loops, hidden allocations (boxing, closures, temporary collections, string building), measuring bytes allocated per frame

Languages with managed memory (C# in Unity, Java in Android games, GDScript in Godot) run a garbage collector that periodically scans the heap, identifies unreachable objects, and reclaims their memory. In a stop-the-world GC, this scan pauses all other threads — including the game loop. Even incremental and concurrent collectors cause measurable stalls when the heap is under pressure. The telltale signature is a periodic spike on the frame-time graph that correlates with a GC event in the profiler's memory track.

The source of the pressure is almost always per-frame heap allocations: creating a new `List<T>` every frame, building strings in a hot loop, passing value types as `object` parameters (boxing), or capturing variables in anonymous functions (closures). Each allocation is individually cheap, but thousands per frame add up to megabytes per second, triggering frequent collections. Measuring bytes allocated per frame (visible in any modern profiler) exposes the offenders. The fix — allocating nothing in steady-state gameplay — is the subject of the next rung. See **L6**.

**Handle:** On demand, use a profiler's memory view to find what is allocating each frame in a hot loop, and rewrite it to allocate (near) zero per frame, demonstrating the GC spikes disappear from the frame-time graph.

---

## Rung 7 · [Advanced] Object Pooling And Steady State

**Concept cluster:** object pool, preallocation/warming the pool, acquire and release lifecycle, resetting state on reuse, avoiding runtime spawn/destroy, steady-state zero-allocation, pool sizing and growth policy, pooling beyond objects (buffers, particles, audio sources), pitfalls (stale state, leaks, returning twice)

An object pool is a fixed collection of pre-constructed instances created once (typically at load time or scene start) and recycled rather than destroyed and re-created. When gameplay needs a bullet or particle, it acquires one from the pool; when the bullet expires, it is released back rather than garbage-collected. The pool resets the object's state on release so the next consumer gets a clean instance. In steady-state gameplay — after the warmup phase — no allocations occur and the GC has nothing to collect.

Pool sizing requires a realistic estimate of peak concurrent demand. Undersized pools either stall (if they refuse to grow) or allocate at runtime (if they grow on demand, defeating the purpose mid-combat). The safest policy is to grow the pool if exhausted at runtime, log a warning, and use the production log to right-size before shipping. Beyond game objects, the pattern applies to audio sources, particle systems, network message buffers, and any other resource with nontrivial construction cost. Pitfalls include returning an object twice (double-free), forgetting to reset mutable state (stale data leaks across users), and holding references to pooled objects after release. See **L7**.

**Handle:** On demand, implement an object pool for a frequently spawned-and-destroyed entity (bullets, particles, enemies), warm it at load, and prove the steady-state gameplay shows no GC spikes and stable frame time.

---

## Rung 8 · [Advanced] Data Locality And The Cache

**Concept cluster:** memory hierarchy, CPU cache and cache lines, cache hit vs miss, the cost of a miss relative to compute, data locality, sequential vs random access, Array of Structs (AoS) vs Struct of Arrays (SoA), hot vs cold data separation, data-oriented design, pointer chasing and fragmentation, prefetch-friendly layouts

Modern CPUs are orders of magnitude faster than DRAM. The cache — L1 (a few KB, ~1–4 ns), L2 (a few hundred KB, ~10 ns), L3 (a few MB, ~30–50 ns) — bridges that gap by automatically prefetching contiguous memory. A cache line is 64 bytes on most architectures: when you access one byte, the CPU fetches the surrounding 64 bytes into the cache. If the next access is within that window, it is a cheap cache hit (~1 ns). If it is in an unrelated location, it is a cache miss that stalls the CPU waiting for DRAM (100–300 ns) — easily 100× slower than arithmetic.

The practical consequence: how you lay out data in memory matters as much as the algorithms you run on it. The classic example is Array of Structs (AoS) vs Struct of Arrays (SoA). If your hot loop only reads the `position` field of each enemy, AoS stores positions interleaved with health, AI state, and other cold data — most of each cache line is wasted. SoA stores all positions in a contiguous array: every cache line is 100% useful, throughput can be 4–10× higher on large counts. Object pooling (rung 7) ensures objects are reused, but data-oriented design (this rung) ensures they are fast to traverse. See **L8**.

**Handle:** On demand, take a hot loop that iterates many objects, restructure its data layout (e.g. SoA, packing hot fields together, contiguous arrays) to improve cache behavior, and measure the resulting frame-time improvement.

---

## Rung 9 · [Expert] Culling, LOD, And Asset Budgets

**Concept cluster:** frustum culling, occlusion culling, distance culling and draw distance, level of detail (LOD) and LOD transitions, mip-mapping, impostors/billboards, texture compression and resolution budgets, mesh decimation/polygon budgets, audio and asset memory footprint, streaming, scaling frame time with scene complexity

All the techniques in rungs 5–8 make individual operations faster; this rung is about not doing unnecessary work at all. Frustum culling skips objects outside the camera's view frustum before they ever reach the GPU — a tree behind the player never generates a draw call. Occlusion culling goes further: if a building blocks the player's view of a street, everything on that street is culled too. Distance culling removes objects beyond a configured draw distance. Together these three can reduce visible object count by 80–90% in a dense scene.

Level of detail (LOD) reduces geometry and material complexity for distant objects: a character 100 meters away might render with 200 triangles and a simple shader instead of 20 000 triangles and a full PBR setup. Mip-mapping does the same for textures — the GPU selects a lower-resolution mip level for distant surfaces, saving fill rate and reducing texture cache pressure. Impostors replace 3D geometry entirely with a pre-rendered flat quad at extreme distances. Asset budgets are the upstream discipline: agreeing before authoring that hero characters may have 15 000 triangles, environment objects 2 000, and background props 500 — so the scene stays within frame budget at max population density. Streaming extends these ideas across time, loading and unloading assets as the player moves. See **L9**.

**Handle:** On demand, devise and apply a culling-plus-LOD strategy for a large scene — cut what is off-screen or hidden, swap distant objects to cheaper versions, right-size assets — and show frame time staying near budget as scene size grows.

---

## Rung 10 · [Master] The Optimization Discipline

**Concept cluster:** per-system frame budgets, platform and hardware targets, profiling on target devices not the dev machine, premature optimization, Amdahl's law and theoretical maximum gain, cost/benefit and effort-vs-impact, regression tracking and performance CI, knowing when not to optimize, holistic perf strategy across a team, readability/maintainability tradeoffs

Every technique in rungs 1–9 is a tool. Mastery is knowing when and whether to reach for each one. Amdahl's law states that the speedup from optimizing a component is bounded by that component's share of total time: if physics takes 5% of the frame, making it infinitely fast saves at most 5%. This means the profiler result from rung 4 is not just a starting point — it is the governing document that tells you the theoretical ceiling of every possible optimization before you touch it.

A per-system frame budget — allocating target milliseconds to rendering, physics, AI, audio, and scripting against a specific device and framerate — makes optimization decisions explicit and communicable across a team. "We have 6ms for rendering on the target device" is a constraint that guides art direction, LOD distances, and shader complexity from the earliest prototype. Profiling must happen on the target device (console, mobile SKU, minimum-spec PC), not the development workstation; a 2024 developer machine will hide problems that are severe on a 2020 mid-range phone. Performance regression testing — running automated scenes and failing the build when frame time crosses a threshold — ensures that optimizations made today are not silently undone by a feature added next month. Knowing when not to optimize — when the budget is comfortable, the code is clear, and further squeezing would sacrifice maintainability — is the judgment that separates a staff engineer from a senior one. See **L10**.

**Handle:** On demand, author a performance budget for a project — per-system millisecond allocations against a target device and framerate — and a prioritized optimization plan ordered by measured impact, with explicit do-not-optimize calls.
