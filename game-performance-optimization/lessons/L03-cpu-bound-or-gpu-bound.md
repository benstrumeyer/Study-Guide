# L03 — The Two Workers And Figuring Out Who Is Holding Up The Frame

> **Before you can fix anything, you have to know who broke it**: every slow frame is the fault of either the CPU or the GPU — and the fix for the wrong one does nothing.

**Tier:** Novice  ·  **Lesson handle:** On demand, run two quick experiments — lower the render resolution and separately reduce simulated CPU work — and from how the frame time responds, correctly declare whether the scene is CPU-bound or GPU-bound.

---

## Intuition

Imagine a kitchen with two workers: a **prep cook** and a **line cook**. The prep cook chops vegetables, measures spices, and assembles the ingredients. The line cook takes those assembled plates and runs them through the oven. The kitchen can only serve a dish when both workers have finished their share.

Here is the rule that governs every slow kitchen: **the whole table waits on whoever finishes last.**

If the prep cook is slow and the line cook is standing idle, you have a prep-cook bottleneck. Buying a faster oven does nothing. You need a faster prep cook, or fewer things to prep.

If the line cook is slow and the prep cook is standing idle with a stack of prepped plates going cold, you have a line-cook bottleneck. Hiring a second prep cook does nothing. You need more oven capacity.

Your game has the same two-worker system. The **CPU** is the prep cook: it runs your game logic, physics, animation, audio, and — critically — tells the GPU what to draw and how. The **GPU** is the line cook: it takes those drawing instructions and turns them into pixels, running shaders, sampling textures, doing depth tests, and writing the result to the screen.

Every frame, both workers run. Whoever finishes last determines how long the frame took.

When your CPU is the slow one, we say the game is **CPU-bound**. When your GPU is the slow one, we say it is **GPU-bound**. Almost everything you will ever do to speed up a game traces back to this single question: which worker is holding up the kitchen right now?

---

## What's Actually Happening

### The Rendering Pipeline, in Plain English

To understand where time is being spent, you need a rough mental map of what happens during a single frame. You do not need to know every step deeply — that is for later rungs — but you need enough to reason about where the bottleneck might sit.

**On the CPU side**, here is what a typical frame does:

1. **Input and event processing** — keyboard, mouse, controller, touch.
2. **Game logic update** — scripts, AI state machines, game rules, timers.
3. **Physics simulation** — collision detection, rigid body integration, raycasts.
4. **Animation update** — evaluating animation curves, blending clips, computing bone transforms.
5. **Audio update** — mixing, streaming, spatial positioning.
6. **Culling** — figuring out which objects are even visible to the camera, so the GPU does not waste time on objects behind you or off-screen.
7. **Draw call submission** — packaging up rendering commands (each saying "draw this mesh with this material at this transform") and handing them to the GPU driver.

**On the GPU side**, for each draw call:

1. **Vertex processing** — running the vertex shader on every point of every mesh, transforming 3D positions into 2D screen positions.
2. **Rasterization** — converting the projected triangles into a grid of pixel fragments.
3. **Fragment (pixel) processing** — running the fragment shader on each pixel fragment: sampling textures, computing lighting, calculating the final color.
4. **Output merger** — depth testing (is this pixel in front of or behind something already drawn?), blending (for transparency), and writing the winner into the frame buffer.
5. **Post-processing passes** — effects like bloom, ambient occlusion, color grading, and anti-aliasing that run over the completed image.

This is a pipeline: each stage feeds the next. The whole frame is done when both the CPU's list and the GPU's queue are finished.

### The Main Thread and the Render Thread

Modern engines almost never let the CPU and GPU take strict turns. If they did, the CPU would sit idle while the GPU worked, and then the GPU would sit idle while the CPU worked — half your hardware doing nothing all the time.

Instead, most engines separate **the main thread** (which runs game logic) from **the render thread** (which records and submits GPU commands). These two threads run concurrently — the render thread for frame N can be submitting commands while the main thread is already working on frame N+1.

Some engines go further: a dedicated **render thread** on the CPU serializes draw calls and communicates with the driver, while the **GPU** processes those commands asynchronously and signals back when it is done. The exact threading model varies by engine and platform, but the conceptual picture is: the CPU and GPU are running in parallel, and the total frame time is limited by whoever takes longer.

This means your frame time is approximately:

```
frame_time ≈ max(cpu_time_for_this_frame, gpu_time_for_this_frame)
```

If the CPU takes 12ms and the GPU takes 8ms, your frame time is about 12ms. If the CPU takes 8ms and the GPU takes 16ms, your frame time is about 16ms. Improving the faster side does not help at all until it crosses below the slower side.

### Being Bound by One Resource at a Time

This is the core insight that beginners most often miss: **you can only be bound by one resource at a time, and only fixing the bound resource makes the frame faster.**

If your game is GPU-bound and you spend a week optimizing your game logic scripts to run in half the time, your frame time barely budges. The GPU is still finishing at the same time. The CPU just sits idle longer, waiting for the GPU to signal it can start the next frame.

Conversely, if you are CPU-bound and you replace all your textures with lower-resolution versions, the GPU finishes even faster — but it was already finishing before the CPU, so the frame time still does not improve.

This sounds obvious in theory and gets ignored constantly in practice. Developers optimize what they can measure easily, or what they understand best, rather than what is actually slow. That is why diagnosing which side is bound is the necessary first step — before touching a single line of code.

### What Makes a Scene CPU-Bound?

The CPU has a fixed amount of time per frame. If the game logic, physics, animation, culling, and draw call submission add up to more than your frame budget, you are CPU-bound.

Common causes:

- **Too many objects with complex scripts or AI**, so game logic dominates.
- **Expensive physics**, especially many rigid bodies or complex collision shapes.
- **Heavy animation**: many characters with many bones, complex blend trees, inverse kinematics.
- **Too many draw calls**, because each draw call costs CPU time to set up and submit — even if the GPU can handle the actual rendering easily. This is more of a concern on older platforms and APIs; modern APIs (Vulkan, Metal, DirectX 12) reduce per-call CPU overhead significantly.
- **Expensive culling**, if the spatial data structure is poorly maintained.
- **Garbage collection spikes** (especially in managed-memory languages like C# in Unity), where the runtime pauses to reclaim memory.

Notice that most of these are about the number and complexity of objects and systems — not about visual quality.

### What Makes a Scene GPU-Bound?

The GPU has a fixed amount of throughput per frame. If the vertex processing, shading, texture sampling, and post-processing add up to more work than the GPU can finish in your frame budget, you are GPU-bound.

Common causes:

- **High resolution**, because more pixels means more fragment shader invocations. Doubling resolution does not double GPU work — it roughly quadruples it (twice as wide, twice as tall).
- **Expensive fragment shaders**: complex lighting models, many shadow samples, expensive material math.
- **Large amounts of geometry**, especially if it is very detailed and covers many screen pixels.
- **Many lights**, especially dynamic lights with shadows, each requiring additional render passes.
- **Expensive post-processing**: screen-space ambient occlusion, bloom, depth of field, motion blur.
- **Overdraw**: many transparent or semi-transparent layers being composited on top of each other, each requiring a full shader pass.
- **High-resolution textures** combined with expensive texture sampling (anisotropic filtering, many samples for reflections or shadows).

Notice that most of these scale with resolution, polygon count, shader complexity, and the number of visual effects — things that directly make the image look better.

### The Bisection Test: How to Actually Tell

Since the CPU and GPU are different hardware, their work scales differently when you change different things. This lets you run controlled experiments to determine which side is the bottleneck.

**Experiment 1: Change the GPU's workload without changing the CPU's.**

The cleanest way to do this is to **lower the render resolution**. At half the render resolution (half-width, half-height), the GPU has roughly four times fewer pixels to shade. Its workload drops dramatically. But the CPU still has the same number of game objects, the same scripts, the same physics, the same number of draw calls — its workload is essentially unchanged.

If the frame time drops significantly when you lower resolution, the GPU was doing the heavy lifting. The bottleneck was on the GPU side — you are GPU-bound.

If the frame time barely changes when you lower resolution, the GPU was already finishing faster than the CPU. The bottleneck is on the CPU side — you are CPU-bound.

**Experiment 2: Change the CPU's workload without changing the GPU's.**

The cleanest way is to **reduce the number of simulated objects or the complexity of CPU-side work**. For example: temporarily halve the number of active AI agents, or disable physics on most objects, or spawn far fewer game entities. The GPU still has to draw whatever remains, but the CPU has less to process.

If the frame time drops significantly when you reduce CPU-side object count, the CPU was the bottleneck — you were CPU-bound.

If the frame time barely changes, the CPU was already finishing faster than the GPU, confirming you are GPU-bound.

You can run both experiments in sequence to triangulate. Together they give you a confident answer.

```mermaid
flowchart TD
    A["Record baseline frame time"] --> B["Lower render resolution ~50%"]
    B --> C{"Frame time change?"}
    C -->|"Drop 30%+"| D["GPU-bound"]
    C -->|"Change under 10%"| E["Restore resolution,<br/>reduce CPU object count ~50%"]
    C -->|"Modest 10-30% drop"| E
    E --> F{"Frame time change?"}
    F -->|"Drop 30%+"| G["CPU-bound"]
    F -->|"Change under 10%"| H["Confirms GPU-bound"]
    F -->|"Both experiments moved the needle"| I["Near parity, open the profiler"]
```

*The bisection test is a two-step elimination, not a single measurement — each experiment isolates one side of the pipeline.*

### A Note on the GPU Bound Variants: Fill-Rate vs Vertex-Bound

Once you have confirmed you are GPU-bound, there is a finer question: is the GPU struggling with fragment work (pixel shading, texture sampling) or with vertex work (processing geometry)? This is for later rungs when you have a profiler open. For now, knowing "GPU-bound" is enough to start making progress.

Similarly, CPU-bound scenes can be bottlenecked in game logic, in physics, in animation, in the render thread, or in the driver — again, the profiler (rung 4) will tell you. The bisection test just points you to which worker to interrogate.

### Why Frame Time, Not Frame Rate

You learned in L02 that frame time (milliseconds per frame) is a more honest number than frame rate (frames per second). This matters especially here: when you run your bisection experiments, you are looking at how frame time responds, not how the frame rate counter wiggles.

If your frame time is 20ms and you drop the resolution and it becomes 11ms, that is a clear GPU-bound signal. A drop from 50 FPS to 91 FPS conveys the same information but is harder to reason about because FPS is a reciprocal — equal changes in frame time produce wildly unequal changes in FPS at different parts of the scale.

Always watch frame time in milliseconds during these experiments.

---

## The Workflow (copy this)

Here is a repeatable procedure you can use any time you need to diagnose a scene. You can do all of this with the tools you already have from L02 (on-screen frame time stats or a simple frame timer), before opening any profiler.

**Step 0: Pick a reproducible test scenario.**
Run a specific in-game moment that consistently produces the slow frame time — a particular area, a specific enemy count, a specific visual effect. Write down the baseline frame time in milliseconds. Make sure it is stable enough to compare (within a couple of ms across repeated runs).

**Step 1: Run the GPU experiment — lower the render resolution.**

In most engines, render resolution can be changed without restarting:

- **Unity**: change `Screen.SetResolution(width, height, fullscreenMode)` from a debug script, or use the Render Scale slider in the Universal Render Pipeline (URP) or High Definition Render Pipeline (HDRP) quality settings. A render scale of 0.5 means half the logical resolution in each axis, one-quarter the pixels.
- **Unreal Engine**: use the console command `r.ScreenPercentage 50` to render at 50% of full resolution.
- **Godot**: change the viewport's stretch mode and size in project settings, or use `get_viewport().set_size()` from a debug script.
- **Custom engines**: change the dimensions of the render target and re-run.

Drop to roughly 50% render scale (one-quarter the pixels). Run your test scenario again. Record the frame time.

- **Frame time dropped by 30% or more**: GPU-bound. The GPU was doing the heavy lifting. Go to step 3A.
- **Frame time changed by less than 10%**: CPU-bound. The GPU was already idle-waiting. Go to step 3B.
- **Frame time dropped, but only modestly (10–30%)**: the bottleneck is shifting or you are close to parity. Proceed to step 2 for confirmation.

**Step 2: Run the CPU experiment — reduce simulated object count.**

Return the resolution to normal first. Then reduce the CPU-side workload meaningfully:

- Disable or despawn roughly half the AI agents, enemies, or NPCs in the scene.
- Alternatively, disable a major CPU-heavy system temporarily (physics simulation on most objects, a complex script that runs on many entities).
- Keep the scene otherwise the same. Run the test scenario. Record the frame time.

- **Frame time dropped by 30% or more**: CPU-bound. The CPU was the bottleneck.
- **Frame time changed by less than 10%**: GPU-bound. The CPU was already finishing before the GPU.

**Step 3A (GPU-bound): Make a note and move toward GPU-side investigations.**

Record in your profiling log: "Scene X at moment Y is GPU-bound. Resolution change from full to 50% reduced frame time from Xms to Yms." You now know where to focus your next investigation. The profiler (L04) will help you find which specific GPU stage is expensive.

**Step 3B (CPU-bound): Make a note and move toward CPU-side investigations.**

Record in your profiling log: "Scene X at moment Y is CPU-bound. Reducing object count by half reduced frame time from Xms to Yms." The profiler will help you find which specific CPU system is expensive.

**Step 4: Clean up.**

Restore the scene to its normal state — normal resolution, normal object count. Do not leave debug changes in place. Commit your findings to your notes.

---

## Produce the Artifact

The lesson handle is: **On demand, run two quick experiments — lower the render resolution and separately reduce simulated CPU work — and from how the frame time responds, correctly declare whether the scene is CPU-bound or GPU-bound.**

Here is how to demonstrate it as a self-check. Set up or open a scene in your game or engine of choice where you have an on-screen frame time display working (you built this in L02). The scene should have some actual visual content — not an empty scene with nothing happening.

**Self-check 1: Document your baseline.**

Run the scene in a consistent state. Write down three things:
1. Baseline frame time in ms.
2. Approximate GPU workload descriptors: resolution, number of visible objects, notable effects (shadows on/off, post-processing on/off).
3. Approximate CPU workload descriptors: number of active entities with scripts or AI, physics enabled or disabled, any expensive per-frame systems.

**Self-check 2: Run the GPU experiment.**

Lower the render scale to roughly 50% using your engine's method. Measure the frame time again. Write down the new frame time and calculate the change: `(baseline - new) / baseline * 100%`.

Write a one-sentence conclusion: "Lowering render scale from 100% to 50% changed frame time from [X]ms to [Y]ms, a [Z]% change."

**Self-check 3: Restore and run the CPU experiment.**

Restore full resolution. Find a way to reduce CPU-side work meaningfully — disable half the active game objects, disable physics, disable scripts on most entities. Measure the frame time. Write the same summary sentence.

**Self-check 4: Make a declaration.**

Based on the two experiments, write a one-paragraph declaration:

"This scene is [CPU-bound / GPU-bound]. The GPU experiment [did / did not] produce a large frame time change ([Z]%). The CPU experiment [did / did not] produce a large frame time change ([Z]%). This is consistent with [the GPU / the CPU] being the bottleneck, because [one sentence explaining why the sensitive experiment makes sense]."

If your declaration is ambiguous — both experiments moved the needle significantly, or neither did — that is a real and valid finding. Note it and form a hypothesis: perhaps the scene is at rough parity between CPU and GPU, or perhaps there is a third factor (a stall between the two). That ambiguity is exactly why the profiler exists.

The artifact is complete when you have filled in all four self-check items and written a declaration you can defend out loud in plain English.

---

## Pitfalls

**1. Running the experiments without a stable baseline.**

If your scene has variable frame times — a spike every two seconds, or load hitches as assets stream in — you cannot compare "before" and "after" reliably. A spike that happens to land during your experiment makes it look like something changed when it did not.

*Fix:* Identify and use a segment of the scene where frame time is stable and consistent for at least several seconds. Run each experiment multiple times and compare average frame times, not single readings.

**2. Lowering resolution but also lowering other settings in the same step.**

Some engine quality menus lower both resolution and shadow quality and LOD bias all at once. If you do that, you cannot tell which change caused the frame time to drop.

*Fix:* Change only the render scale or render target resolution. Leave all other quality settings identical. Most engines have a separate "render scale" or "resolution scale" slider that does only one thing.

**3. Concluding GPU-bound because you lowered resolution and the FPS went up.**

A small GPU workload reduction can let a previously CPU-bound scene cross the parity threshold and look like a GPU win.

*Fix:* Always run both experiments. A truly GPU-bound scene will show a large frame time drop on the resolution experiment and almost no change on the object-count experiment. If both experiments move the needle, you are near parity.

**4. Confusing draw call count with GPU load.**

Many beginners hear "draw calls are expensive" and assume that thousands of draw calls means you are GPU-bound. Draw calls are actually primarily a CPU cost — the CPU has to package and submit each one. Too many draw calls can make you CPU-bound even if each draw call's actual GPU work is trivial.

*Fix:* Do not map symptoms to causes before you have measurements. Let the bisection test tell you which side is bound. The profiler (next rung) will then tell you whether the CPU cost comes from draw call submission or from game logic.

**5. Optimizing the wrong side and then being puzzled when nothing improves.**

This is the number one wasted effort in game performance work. A week of shader optimization when the game is CPU-bound. A week of script optimization when it is GPU-bound.

*Fix:* Run the bisection experiments first, before touching a single line of code. Make the declaration. Then act on the bound side only. If you are not sure, run the profiler (L04) before writing any fixes.

**6. Forgetting that the bound side can shift.**

You might be GPU-bound in the forest level and CPU-bound in the town level (hundreds of NPCs, few visual effects). You might be GPU-bound in combat (many particle effects, dynamic lights) and CPU-bound in the menu (thousands of UI scripts evaluating, very little to draw).

*Fix:* Run the bisection test per scenario, not once globally. The performance character of a game can change dramatically between situations. Your profiling notes should track which scenarios were tested and what the findings were.

**7. Assuming the render thread is the same as game logic.**

On engines that separate the main thread from the render thread, it is possible to be "CPU-bound" specifically because the render thread is slow — too many draw calls to submit, or the driver is choking — while the game logic thread finishes quickly. The bisection test will still correctly point you to the CPU side, but the fix is in draw call batching and instancing, not in game logic.

*Fix:* When you find a CPU bottleneck, the profiler (L04) will distinguish between main thread time and render thread time. Do not assume "CPU-bound" always means "too much game logic."

---

## Terms Used

- **CPU (Central Processing Unit)**: The general-purpose processor that runs game logic, physics, audio, animation, and prepares rendering commands. It is the prep cook.
- **GPU (Graphics Processing Unit)**: The massively parallel processor that executes rendering commands, running shaders and producing pixels. It is the line cook.
- **Frame time**: The number of milliseconds taken to produce a single rendered frame. The key measurement for performance.
- **CPU-bound**: A frame condition where the CPU finishes its work slower than the GPU, making the CPU the bottleneck that limits frame rate.
- **GPU-bound**: A frame condition where the GPU finishes its work slower than the CPU, making the GPU the bottleneck that limits frame rate.
- **Bottleneck**: The single stage in a pipeline that limits overall throughput. In a two-stage system, it is always the slower of the two stages.
- **Main thread**: The primary CPU thread that runs game logic — scripts, AI, physics, input handling, and so on.
- **Render thread**: A secondary CPU thread (in engines that use one) dedicated to recording and submitting GPU commands. Runs concurrently with the main thread.
- **Draw call**: A single command from the CPU to the GPU saying "draw this mesh with this material." Draw calls have CPU overhead to submit, in addition to GPU overhead to execute.
- **Render scale / render resolution**: A multiplier on the number of pixels being rendered. A render scale of 0.5 means half the width and half the height — one-quarter the total pixels.
- **Vertex shader**: A GPU program that runs once per vertex of a mesh, computing its position in screen space and any per-vertex outputs.
- **Fragment shader (pixel shader)**: A GPU program that runs once per pixel fragment, computing the final color output for that pixel. This is usually where the majority of GPU time is spent.
- **Rasterization**: The GPU stage that converts projected triangles into a grid of pixel fragments ready for the fragment shader.
- **Overdraw**: The condition where multiple fragment shader passes cover the same pixel — common with transparency or when many objects overlap. Each pass costs GPU time.
- **Culling**: The process of determining which objects are outside the camera view and can be skipped before sending them to the GPU.
- **Post-processing**: Full-screen GPU effects applied after the main scene is rendered — bloom, ambient occlusion, depth of field, color grading, anti-aliasing, etc.
- **Pipeline stall**: A condition where one stage in a pipeline has to wait for another stage to finish before it can proceed — wasting time on the waiting side.
- **Bisection test**: A diagnostic technique that changes one variable at a time and observes the system's response to isolate where a bottleneck lives.
- **GC spike (garbage collection spike)**: In managed-memory runtimes like Unity's C# scripting, a momentary pause while the runtime reclaims unused memory. Appears as a CPU spike.

---

## Going Deeper

**Before the next rung, practice these things:**

1. **Run the bisection test on three different scenes or moments in a game you are developing (or any game with accessible debugging tools).** Find one scene that is GPU-bound and one that is CPU-bound if possible. Write down your findings in a short log: scenario, baseline frame time, resolution experiment result, object-count experiment result, declaration.

2. **Read your engine's documentation on render scale or resolution scale.** Understand exactly what the slider controls and what it does not affect. In Unity URP this is `renderPipelineAsset.renderScale`. In Unreal it is `r.ScreenPercentage`. Know the command for your engine so you can change it instantly without hunting through menus.

3. **Think through a scene you know well and predict which side is bound, then run the test.** The goal is to build intuition — "this scene has fifty AI agents with complex nav-mesh pathfinding and almost no visual effects, so probably CPU-bound" — and then verify whether your intuition was right. When you are wrong, ask why. What about the scene fooled you?

4. **If your engine has a built-in GPU marker or basic profiler view, take a peek at it.** Do not try to interpret it fully yet — that is the next rung. Just notice whether there is a CPU timeline and a GPU timeline, and whether one clearly finishes after the other in the frame.

**Why this sets up the next rung:**

The bisection test is powerful, but it only gives you a direction — "the CPU is the bottleneck" or "the GPU is the bottleneck." It cannot tell you *which* CPU system is slow, or *which* GPU pass is expensive. Is the CPU time spent in physics? In AI scripts? In draw call submission? Is the GPU time lost in shadows? In post-processing? In a heavy shader on a particular material?

To answer those questions you need a profiler: a tool that instruments both the CPU and GPU timelines at fine granularity and shows you exactly where time is being spent. In L04 — Driving A Profiler — you will open the profiler for the first time, learn to read its timeline view, match CPU and GPU frames, and identify the specific system or pass that is eating your budget. The bisection test you just learned is what you do before you open the profiler; once you are inside it, you need to know how to read what it is telling you. That is the next step up the ladder.
