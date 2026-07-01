# L04 — Finding The Hot Path Instead Of Reading Tea Leaves

> **Stop guessing, start measuring**: a profiler turns "I think it's the AI" into "yes, it's `NavMesh::PathFind`, 11 ms self-time, called 340 times per frame."

**Tier:** Novice  ·  **Lesson handle:** On demand, open a profiler, capture a session over the worst-case scene, and identify the single most expensive function or system on a bad frame using self-time and the call tree — not by guessing.

---

## Intuition

Picture a hospital emergency room with one doctor and a waiting room full of patients. The hospital administrator wants to know why patients are waiting so long. She has two options.

Option one: she stands at the entrance and guesses. "I bet it's the paperwork. Or maybe the lab results are slow. Or the MRI machine." She might be right, she might be wrong, and even if she's right she doesn't know *how much* of the delay is her culprit versus the others.

Option two: she walks the floor with a clipboard and a stopwatch, timing exactly how long the doctor spends on each activity — paperwork, consultations, waiting on lab results, operating — and she adds up the totals. In twenty minutes she has a ranked list: 38% of the doctor's time is spent waiting on lab results that nobody ordered yet. She fixes the lab handoff, and patients move 35% faster the next day.

A profiler is the clipboard and the stopwatch. Your game's frame loop is the doctor. Every system — physics, AI, rendering prep, animation, audio — is a task the doctor handles. The profiler watches the whole loop and produces a ranked list so you can fix the *actual* bottleneck instead of the one you assumed was guilty.

The reason this rung exists is that experienced developers have a deeply ingrained reflex: reach for the profiler first, intuition second. Intuition is useful for forming a hypothesis. The profiler is what you use to validate or destroy that hypothesis before spending a day fixing the wrong thing.

---

## What's Actually Happening

### How a profiler sees your frame

Every frame your game runs through a loop roughly like this:

```
BeginFrame
  Update (game logic, physics, AI, animation)
  Render (draw call submission, GPU readback, present)
EndFrame
```

The profiler attaches to this loop — or you tell it where the loop is — and records timing data for everything that happens inside it. Different profilers do this in two fundamentally different ways.

### Instrumented (timeline) profilers

An **instrumented profiler** requires you (or the engine) to place explicit timing markers in the code. Wherever a marker starts and ends, the profiler records a timed region. Unity's Profiler, Unreal's `stat` system with `TRACE_CPUPROFILER_EVENT_SCOPE`, Godot's built-in profiler, and purpose-built tools like Optick or Tracy all work this way to varying degrees.

The advantage is precision: you get a clean timeline where every bar directly corresponds to a named region of code, and the hierarchy is exactly the call structure the developer intended to expose. You can see "Physics" containing "BroadPhase" containing "AABB update", exactly as labeled.

The disadvantage is coverage: you only see what was instrumented. If a function has no marker around it, it vanishes into the cost of its parent. In engine code that ships with good instrumentation (Unity, Unreal) this is usually fine. In your own game code it means you sometimes have a suspicious gap — a region that takes 8 ms and has no children — because you forgot to wrap your custom system.

### Sampling profilers

A **sampling profiler** wakes up on a timer — typically every 1 ms or every N CPU cycles — takes a snapshot of the call stack of every running thread, and records which function is currently executing. It never requires markers. It just interrupts the CPU periodically and asks "who are you running right now?"

After thousands of samples, you get statistical data: "function X was at the top of the call stack in 23% of samples." Since each sample represents a slice of real time, 23% of samples means roughly 23% of CPU time. Tools like Very Sleepy (Windows), Instruments (macOS/iOS), and parts of PIX on Windows work this way.

The advantage is zero instrumentation cost: you can profile any code, including third-party libraries you don't have source for. The disadvantage is noise: short functions that run in well under a millisecond may never appear at the top of a stack sample, making them invisible even if they're called a million times.

### Most game profilers combine both

In practice, the best game profilers use instrumented markers for the high-level timeline (so you can see frame structure clearly) and either sampling or hardware performance counters underneath for fine-grained function-level data. Unity's Deep Profile mode, Unreal with Insights, Tracy, and Superluminal all blur this line deliberately.

### The call tree and what it tells you

When you open a profiler, the main view is usually a **flame graph** or a **call tree**. They show the same data in two ways.

A **call tree** is a hierarchical list. The root is the frame (or thread entry point). Each child is a function called by its parent. Each row shows a function name, how many times it was called, and timing numbers.

A **flame graph** is a visual representation of the same thing. The x-axis is time, the y-axis is call depth. Each horizontal bar is a function call; its width represents how long it took. Tall stacks of narrow bars mean deep recursion; wide bars near the bottom mean expensive top-level work. The name "flame graph" comes from the fact that deep call stacks look like rising flames.

Both views expose the same fundamental structure: who called what, and how long each call took.

### Self time versus total (inclusive) time

This is the single most important concept in this lesson. Read it twice.

**Total time** (also called inclusive time) is how long a function took from entry to exit, including all time spent in functions it called. If `UpdateAI` calls `PathFind` and `PathFind` takes 9 ms, `UpdateAI`'s total time includes those 9 ms.

**Self time** (also called exclusive time) is how long a function spent running its own code, excluding time spent in callees. If `UpdateAI` has 11 ms total time and spent 9 ms inside `PathFind`, then `UpdateAI`'s self time is 2 ms.

Why does this matter? Because total time can be misleading. If you sort by total time, you will often see the main loop or some top-level dispatcher at the top — it has high total time because everything runs inside it. But its self time is nearly zero because it does almost nothing itself. It's just an envelope.

If you sort by self time, the functions with the highest self time are the ones actually burning CPU cycles doing real work. Those are your candidates for optimization.

**Rule of thumb:** sort by self time first. Investigate functions where self time is a large fraction of their total time.

### Main-thread and render-thread tracks

Modern game engines run multiple threads. At minimum, you will usually see:

- **Main thread (CPU):** game logic, scripting, physics, AI, animation — the stuff that runs Update() and feeds data to the renderer.
- **Render thread:** translates high-level draw commands into GPU API calls (DirectX, Vulkan, Metal, OpenGL). In many engines this is a separate thread that runs one frame behind the main thread.
- **GPU track:** the actual GPU work — vertex shading, rasterization, pixel shading, compute.
- **Worker threads / job threads:** parallel jobs for things like animation baking, cloth simulation, physics substeps.

When you look at a profiler, you need to decide which track your bottleneck lives on. A frame that takes 22 ms on the main thread but only 8 ms on the GPU is CPU-bound. You already established this in L03. Now you're going one level deeper to find *which part* of the CPU work is responsible.

Never try to fix rendering overhead without checking whether the bottleneck is on the render thread versus the GPU. They have completely different causes.

### Profiler markers and scopes

Engines let you place markers — named begin/end pairs — around code regions so the profiler can track them. In practice this looks like:

```csharp
// Unity (C#)
using Unity.Profiling;

static readonly ProfilerMarker s_EnemyAI = new ProfilerMarker("EnemyAI.Update");

void Update()
{
    s_EnemyAI.Begin();
    // ... your AI code ...
    s_EnemyAI.End();
}

// Or with the cleaner using-scope pattern:
void Update()
{
    using var marker = s_EnemyAI.Auto();
    // ... your AI code ...
}
```

```cpp
// Unreal Engine (C++)
void AMyActor::Tick(float DeltaTime)
{
    TRACE_CPUPROFILER_EVENT_SCOPE(AMyActor::Tick);
    // ... your tick code ...
}
```

```gdscript
# Godot does not expose profiler marker insertion from GDScript directly,
# but the built-in profiler tracks _process(), _physics_process(), and
# user-defined functions automatically when profiling is enabled.
```

These markers show up as named bars in the timeline. Without them, the profiler shows engine internals but your game logic is an unlabeled lump of time.

**Add markers to every system you write.** It costs almost nothing at runtime and pays enormous dividends when you're hunting a performance regression at 3 a.m. before ship.

### Capturing the worst frame specifically

Profilers record data continuously, but not all frames are equal. You want to study the *worst* frame — the one that caused the visible hitch or pushed you over frame budget. Most profilers let you:

1. Record a session, then scrub through the frame-time graph to find the spike.
2. Use a "hold-on-spike" or "trigger on frame time > N ms" mode that automatically freezes capture when a bad frame occurs.
3. Manually mark a region and inspect only frames inside it.

The key insight: **a bad frame that is 30 ms total will show you problems that don't appear in a normal 16 ms frame.** Studying average frames teaches you about average cost. Studying the worst frames teaches you about worst-case cost, which is what determines perceived smoothness. Players don't notice average frame time; they notice hitches.

In Unity Profiler, the top of the window shows a frame-time graph. Click on a spike to jump to that frame. In Unreal Insights, the timing view has a frame timeline — click on the tall bar. In custom tools like Tracy or Optick, the frame bar is usually the first thing you see.

### What "the hot path" means

The **hot path** is the sequence of function calls that takes the most time on a bad frame. It is almost always a chain: `MainLoop → Update → PhysicsUpdate → BroadPhase → PairQuery → AABB_Overlap`. Each level might look reasonable in isolation; together they eat your budget.

Finding the hot path means:

1. Identifying the most expensive top-level region (e.g., Physics: 14 ms).
2. Expanding it to find the most expensive child (e.g., BroadPhase: 11 ms).
3. Expanding that child (e.g., PairQuery: 9 ms).
4. Repeating until you reach a leaf function with high self time and no meaningful children (e.g., AABB_Overlap: 8.7 ms self time).

That leaf is where the work actually happens. That is what you optimize, or rethink, or call less often.

---

## The Workflow (copy this)

This is a repeatable procedure. Run it any time you suspect a performance problem.

**Step 1: Reproduce the bad scenario reliably.**
Find the specific scene, situation, or interaction that causes the frame rate to drop. This might be "open the big outdoor area," "spawn 200 enemies," or "enter the particle-heavy boss fight." You need to trigger it consistently, because you can't study a problem that only happens once.

**Step 2: Open the profiler and connect it to your game.**
- Unity: Window → Analysis → Profiler. Hit Play in the editor, or do a Development Build and use "Autoconnect Profiler" for device builds.
- Unreal: in the editor, use Window → Session Frontend → Profiler, or launch with `-trace=cpu,frame,bookmark` flags, then open Unreal Insights.
- Godot: Debug → Monitor (for high-level stats) or the built-in Debugger → Profiler tab.
- External tools (Tracy, Optick, Superluminal): instrument your engine build and connect the client app before launch.

**Step 3: Disable any editor overhead that wouldn't exist in a real build.**
Editor windows, live statistics overlays, and "always recompile shaders" flags add noise. Profile a Development Build on target hardware whenever possible. At minimum, close unnecessary editor panels.

**Step 4: Let the game run for a few seconds to warm up.**
The first few seconds often include asset loading, shader compilation, and JIT warm-up (in C# environments). These are real costs but not representative of gameplay. Let things settle.

**Step 5: Navigate to the worst-case scenario.**
Walk into the heavy area, trigger the spawn wave, start the boss fight. Try to keep the scenario as narrow as possible — you want to be able to say "this 5-second window is the worst case."

**Step 6: Capture the session.**
Some profilers record continuously; some require you to click "Start Recording." Either way, capture 5–15 seconds of the bad scenario. More is fine but harder to navigate; less may miss the spike.

**Step 7: Stop capture and find the worst frame.**
Look at the frame-time graph. Find the tallest spike. Click on it. You are now inspecting that single frame.

**Step 8: Identify the most expensive top-level region.**
Look at the main-thread timeline for that frame. Which top-level section (Update, Physics, Rendering, etc.) is the widest bar?

**Step 9: Drill down using self time.**
Switch to the call tree view if you aren't already. Sort by self time descending. Find the function with the highest self time inside your most expensive region. This is your primary suspect.

**Step 10: Verify the call count.**
Look at how many times that function was called in the frame. Sometimes a function with modest per-call cost is called thousands of times. Sometimes it's called once but takes 8 ms. These have different solutions.

**Step 11: Form a hypothesis.**
"The bottleneck is `NavMesh::PathFind`, 11 ms self time, called 340 times. Probably every enemy is re-pathfinding every frame." Now you have something specific to fix, not a vague suspicion.

**Step 12: Write it down.**
Keep a text file or comment in your profiling notes: date, scenario, worst-frame MS breakdown, suspect function, hypothesis. You will thank yourself later when you need to verify that a fix actually helped.

---

## Produce the Artifact

Here is exactly how to deliver the lesson handle on demand.

**Set up a worst-case scene.** If you don't have a game, use a demo project — Unity's "Megacity," Unreal's "Soul Cave" demo, or a Godot project with heavy load. Create or navigate to a scene with lots of moving objects, AI agents, particles, or whatever is likely to be expensive. The goal is a scene that runs below 60 fps or shows visible hitches.

**Open the profiler.** For Unity: Window → Analysis → Profiler. For Unreal: launch with the Insights tracer running. For any engine: confirm the profiler is connected and recording.

**Trigger the expensive scenario.** Spawn a lot of enemies. Open the heavy area. Start the stress test. Watch the frame-time graph rise.

**Identify a spike.** When you see a frame that is visibly taller in the graph — maybe 25 ms when surrounding frames are 16 ms — click on it.

**Read the main-thread timeline.** What is the widest bar? Maybe it says "BehaviorTree" and it's 14 ms wide. Maybe it says "Physics" and it's 18 ms. Note the name and the duration.

**Switch to the call tree. Sort by self time.** Find the function with the highest self time. Expand its parent chain to understand who called it.

**Write a one-sentence finding:** "On the worst frame (27 ms), the hot path is `BehaviorTree::Tick → EnemyAI::DecideAction`, 12.4 ms self time across 150 calls. Each call appears to be doing a full world scan."

That is the artifact. A named function, a self-time number, a call count, and a first-order hypothesis. Not "the AI seems slow." Not "rendering is probably the issue." A specific, measurable, falsifiable finding.

If you can produce this consistently — open profiler, capture worst case, name the hot function — you have earned this rung.

---

## Pitfalls

**1. Profiling in the editor instead of a real build.**
Editor overhead is massive. The editor renders its own UI, hot-reloads scripts, and runs all sorts of background services. A function that takes 2 ms in a standalone build can show 12 ms in the editor because the surrounding engine overhead is different. Always profile Development Builds on the target platform when making shipping decisions.

*Fix:* Use Development Builds with profiler connection enabled. For quick iteration, editor profiling is fine, but discount the absolute numbers and compare ratios, not totals.

**2. Sorting by total time and chasing the main loop.**
If you sort by total time, the function at the top will almost always be something like `PlayerLoop` or `MainLoop` or `Game::Tick`. These have 100% of frame time as their total time because they contain everything. Chasing them leads nowhere.

*Fix:* Always sort by self time. The functions with high self time are doing actual work.

**3. Profiling a good frame instead of a bad one.**
If your scene sometimes runs at 60 fps and sometimes drops to 30, profiling the smooth frames tells you what things cost when everything is fine. That is the wrong question. You need to know what makes the bad frames bad.

*Fix:* Use the frame-time graph to find spikes. Click on the spike. Study that frame specifically.

**4. Concluding from a single frame.**
One bad frame might be an anomaly — a garbage collection event, a shader compile stall, a disk read. If you optimize for a single outlier frame you might address something that only happens once.

*Fix:* Look at several bad frames and confirm the same hot path appears in all of them. If every bad frame shows the same expensive function, it's a systemic problem, not an anomaly.

**5. Not adding markers to your own code.**
The profiler can only show you what it can see. If your entire game logic runs inside a single unlabeled function, the profiler shows one opaque blob of time and you learn nothing useful.

*Fix:* Add profiler markers to every major system you write. Do it at writing time, not retroactively. Think of it as putting labels on filing cabinet drawers — it costs almost nothing now and saves hours later.

**6. Confusing render-thread cost with main-thread cost.**
A game can have a slow render thread while the main thread is fast, or vice versa. They are different tracks in the profiler and have completely different causes and fixes.

*Fix:* Always check which thread the spike is on before assuming a cause. A spike on the GPU track needs different tooling entirely (GPU profiler: RenderDoc, Nsight, PIX).

**7. Measuring with the profiler attached constantly in production builds.**
The instrumentation overhead of a profiler — especially deep instrumentation — can itself change the performance characteristics of the code you're measuring. Profiling heisenberg: the act of observation changes the result.

*Fix:* Profile in Development Builds, not Shipping/Release builds. Most engines strip profiler markers from release builds. Be aware that adding markers to extremely hot code (called millions of times per frame) can perturb the measurement.

**8. Ignoring call counts.**
A function with 0.01 ms per-call cost seems trivial. But if it's called 10,000 times per frame, that's 100 ms of overhead. Self time per call can look tiny while total self time across all calls is enormous.

*Fix:* Always look at both the per-call time and the call count. Most profilers let you see both. The product of those two numbers is what actually matters.

---

## Terms Used

- **Profiler:** A tool that measures where time is spent in a running program, frame by frame and function by function.
- **Instrumented profiler (timeline profiler):** A profiler that uses explicit begin/end markers placed in code to record named timing regions.
- **Sampling profiler:** A profiler that interrupts the CPU on a timer and records which function is executing, building a statistical picture of time spent.
- **Flame graph:** A visual profiler view where the x-axis is time, the y-axis is call depth, and each bar is a function call sized by duration.
- **Call tree:** A hierarchical list view of function calls, showing each function's callers and callees with timing data.
- **Self time (exclusive time):** How long a function spent executing its own instructions, not counting time spent in functions it called.
- **Total time (inclusive time):** How long a function took from entry to exit, including all time spent in callees.
- **Hot path:** The chain of function calls that accounts for the largest portion of frame time on a bad frame.
- **Profiler marker / profiler scope:** A named begin/end pair inserted into code that causes an instrumented profiler to record a timed region with that name.
- **Main thread:** The thread where game logic, scripting, physics, AI, and animation typically run.
- **Render thread:** A separate thread (in many engines) that translates draw commands into GPU API calls, often running one frame behind the main thread.
- **GPU track:** The timeline of work running on the GPU: vertex processing, pixel shading, compute, etc.
- **Worker thread / job thread:** A thread pool used for parallel work like animation jobs, physics substeps, or streaming.
- **Frame-time graph:** A time-series chart in the profiler showing how long each frame took, used to identify spikes and hitches.
- **Development Build:** A game build with debug symbols and profiler hooks enabled but without shipping-mode optimizations stripped; the appropriate build type for profiling.
- **Spike / hitch:** A frame that is significantly longer than surrounding frames, causing a visible stutter.
- **Call count:** How many times a given function was called within a measurement period (a frame, a second, a session).

---

## Going Deeper

**Before the next rung, practice these:**

1. Profile your own project (or a demo) three times on three different bad frames. Compare your findings. Does the same hot path appear each time? If not, you have multiple problems — list them.

2. Practice toggling between total time and self time sort order. Notice how the ranking changes. Develop the habit of always starting with self time.

3. Add profiler markers to every major system in your project that doesn't already have them. A system is any `Update()` or `Tick()` that does meaningful work. Give them descriptive names like `"EnemyAI.Pathfind"`, not generic names like `"AI"`.

4. Find a frame where the main-thread timeline has a gap — a region that takes time but has few or no labeled children. That gap is unlabeled work. Use self time to find where it lives and add a marker.

5. Study the relationship between call count and self time for your most expensive function. If you could halve the call count, what would that do to the frame time? Think about the answer before you start coding.

**Read:**
- The profiler documentation for your engine. Unity's Profiler docs, Unreal Insights documentation, and Godot's profiler section are all free and cover the specifics of their UI.
- Brendan Gregg's writing on flame graphs (available at his website) is the definitive reference on reading and interpreting them.
- Optick and Tracy both have excellent documentation on adding custom markers.

---

**Bridge to L05:** Now that you can find the hot path and name the specific function burning your frame budget, you'll often discover that many of the most expensive CPU entries are not actually doing complex simulation — they're preparing data to send to the GPU. Functions like `BuildDrawCalls`, `SubmitMeshBatch`, `CullObjects`, or `UpdateDynamicGeometry` tend to appear high in the self-time ranking. These are the CPU-side costs of rendering. In L05 — Draw Calls and Batching — you'll learn what a draw call actually is, why the CPU spends so much time on them, and the two or three tricks that cut draw call overhead by 80% without touching any of your game logic. The profiler skills you just built are exactly what you'll use to verify those fixes actually worked.

