# L02 — Reading The Frame-Time Graph And Never Trusting Your Gut

> **The cardinal rule of optimization**: you cannot fix what you have not measured, and your gut is almost always wrong about where the time goes.

**Tier:** Beginner  ·  **Lesson handle:** On demand, capture a frame-time graph for a running scene, point to whether the problem is a periodic spike or a steady over-budget plateau, identify the worst frames, and state a measurement before proposing any change.

---

## Intuition

Imagine you are a doctor and a patient walks in complaining of fatigue. You have two options. Option A: you guess it is probably a thyroid issue because you saw a thyroid case last week, and you prescribe medication. Option B: you draw blood, run tests, read the results, and then prescribe based on what you actually find.

Option A feels fast. It might even be right occasionally. But it is a terrible way to practice medicine, because the base rate of being right by instinct on complex systems is low, and the cost of being wrong — prescribing the wrong treatment, masking the real problem, wasting weeks — is high.

Performance optimization is identical. The patient is your game. The symptom is "it feels slow" or "it stutters." The prescription is code changes. The blood test is your profiler and frame-time graph. Skipping the blood test and going straight to the prescription is what kills games (and careers, eventually).

Here is the other half of the analogy: two patients can present with the same complaint — fatigue — but for completely different reasons. One has anemia. One has depression. The treatments are not interchangeable. In game performance, two games that "run at 45 fps" can have completely different root causes. One is hitting a heavy physics tick every few seconds. One is simply doing too much render work every single frame. The frame-time graph is the blood panel that tells you which patient you are dealing with.

This lesson is about learning to read that blood panel before you touch a single line of code.

---

## What's Actually Happening

### Why FPS Lies To You

Frame rate — frames per second — is the number you see on the performance overlay of almost every game engine. It is the number streamers quote, the number on the Steam store page, the number your publisher will ask about in milestone reviews.

It is also a deeply misleading number for diagnosing problems.

FPS is an average, and averages hide variance. Consider two scenarios:

- **Scenario A**: your game renders every single frame in exactly 16.7 ms. Average FPS: 60. The game feels perfectly smooth.
- **Scenario B**: your game renders 59 frames in 1 ms each (almost no work), then one frame takes 941 ms. Average FPS: still approximately 60. The game is unplayable.

Scenario B is absurd, but the principle scales down to real problems. A game that renders 55 frames at 15 ms and 5 frames at 50 ms will report "roughly 60 fps" but will feel noticeably choppy to players. The average washes out the damage.

This is why professionals almost never talk about average FPS when diagnosing problems. They talk about frame time.

### Frame Time: The Real Unit

**Frame time** is the duration, in milliseconds, that the CPU (and separately the GPU) spent producing a single frame. Instead of "how many frames per second," it answers "how long did this particular frame take?"

The relationship between frame time and FPS is an inverse: FPS = 1000 / frame_time_ms. If your target is 60 fps, your frame time budget is 16.67 ms. If your target is 30 fps, your budget is 33.33 ms. If your target is 120 fps, your budget is 8.33 ms.

When you look at frame time rather than FPS, the math becomes additive and comprehensible. "This system takes 4 ms, that system takes 6 ms, together they take 10 ms out of my 16.67 ms budget" is a sentence you can reason about. "This system costs me 3 fps" is not — because the FPS impact of a fixed millisecond cost depends on where you are on the curve. Going from 3 ms to 6 ms on a single system costs you 15 fps when you are at 60 fps, but only 4 fps when you are at 30 fps. Frame time stays honest.

### The Frame-Time Graph

A frame-time graph is simply a rolling plot of frame time over time. The horizontal axis is time (in seconds, usually). The vertical axis is frame time (in milliseconds). Each rendered frame produces one data point. The graph scrolls as the game runs.

The most important feature of this graph is that you can see the **shape** of your problem.

There are two fundamentally different shapes, and they demand different responses:

**Shape 1: The Plateau (Sustained Overrun)**

The frame-time graph sits at a consistently elevated level — say, 22 ms when you need 16.67 ms. There are no dramatic spikes; the line is relatively flat, just too high. This is a *sustained budget overrun*. Every single frame costs too much. The problem is something that runs every frame: too many draw calls, too heavy a shader, too expensive an AI tick, a physics simulation with too many active bodies. The fix strategy is to find the most expensive per-frame work and reduce it.

**Shape 2: The Spike (Periodic Hitch)**

The frame-time graph mostly looks fine — sitting around 14 ms — but periodically shoots up to 80 ms, 120 ms, or higher, then comes back down. These spikes are called **hitches** or **stutter**. They feel like the game is hiccupping. The problem is not "every frame costs too much" — it is "something expensive happens occasionally." Common culprits: garbage collection, shader compilation, asset streaming, physics broadphase rebuilds, periodic AI re-pathing, loading screens that are not fully async. The fix strategy is completely different from a sustained overrun: you need to find what triggers the spike, not what runs every frame.

Misidentifying which shape you have leads you down entirely the wrong rabbit hole. If you have spikes and you spend a week optimizing your shader complexity, nothing will improve because the shaders are not the problem. If you have a plateau and you spend a week hunting for garbage collection, nothing will improve. The graph is not optional reading — it is the first question you must answer.

### Frame-Time Variance

Even when a game runs "at budget" on average, the variance of frame times matters enormously for perceived smoothness. A game that alternates between 14 ms and 20 ms on every other frame — average 17 ms, roughly 60 fps — will feel perceptibly worse than a game locked at 16.67 ms. This is because the human visual system is sensitive to rhythm. The brain expects frames to arrive at regular intervals. When they do not, it registers as "something is wrong" even if it cannot articulate why.

**Frame-time variance** is the measure of how much your frame times fluctuate. A perfectly smooth game has near-zero variance. A game with high variance will feel choppy even if the average is within budget. Some engines expose this as a standard deviation; most profilers let you see it by eye as the "jaggedness" of the frame-time graph line.

This is why developers targeting competitive games often chase frame-time consistency above raw average FPS. A game that runs at a rock-solid 120 fps (8.33 ms with very low variance) is considered better than one that averages 130 fps with high variance, because the predictable timing is what the input-to-display pipeline depends on.

### Percentile Lows: The Real Smoothness Metric

When you report frame-rate performance, the industry-standard way to capture both average performance and worst-case behavior is through **percentile lows**, most commonly the **1% low** (also called the 99th percentile frame time).

Here is how to interpret them:

- **Average FPS** (or the median frame time): the typical experience.
- **1% low FPS**: the frame rate at or below which 1% of your frames fall. Equivalently, 99% of your frames were faster than this. This captures your worst regular spikes without being skewed by one catastrophic outlier.
- **0.1% low FPS**: even more extreme — only 0.1% of frames were this slow or slower.

The 1% low is the number that correlates most strongly with "does this game feel smooth?" in player perception studies. A game with an average of 90 fps but a 1% low of 30 fps will feel terrible because those bottom-1% frames are what players notice as hitches. A game with an average of 70 fps and a 1% low of 65 fps will feel remarkably smooth.

The math: if your game runs for 60 seconds at 60 fps, you have produced 3,600 frames. Your 1% low represents the worst 36 of those frames. Your 0.1% low represents the worst 3-4. These are the frames during which something bad happened — a garbage collection, an asset load, a big physics event — and they are exactly the frames your optimization work needs to target.

When you capture a profiling session and report it to a team member or a lead, you should always state: average frame time, 1% low frame time (or the corresponding FPS), and whether the distribution has spikes or is a plateau. Reporting only average FPS is acceptable for marketing. It is not acceptable for engineering.

### Perceived Smoothness vs. Raw Average

Perceived smoothness is the player's subjective experience, and it is driven by several factors that raw average FPS ignores:

1. **Frame-time consistency** (as described above): irregular delivery feels worse than a slightly lower but consistent rate.
2. **Frame pacing**: on some display technologies (especially with VSync and specific refresh rates), a frame that takes 17.5 ms instead of 16.67 ms will be held for an extra display refresh cycle, effectively doubling its display time. This "frame pacing" problem means a game that averages 60 fps can deliver some frames that display for 33 ms, which looks like a hitch even though the game's internal timing was only slightly over budget.
3. **Input latency interaction**: hitches that coincide with the player's inputs (pressing a button, firing a weapon, jumping) feel catastrophically bad because the response is visibly delayed. A 50 ms hitch during idle camera panning is less noticeable than a 20 ms hitch right when the player clicks.
4. **Contextual contrast**: a hitch in the middle of a calm scene is less noticeable than the same hitch in the middle of a fast-paced action sequence. Players calibrate their expectations from the preceding frames.

None of this means average FPS is useless — it absolutely matters, especially on lower-end hardware. But perceived smoothness is a richer concept, and your frame-time graph is the tool that lets you see into the details that average FPS hides.

### The Reproducible Test Case

Measurement is only useful if it is repeatable. A profiling session where you "just ran around the level and it seemed slow sometimes" gives you data you cannot act on. You do not know what caused the expensive frames. You cannot verify whether a change you make actually fixed it.

A **reproducible test case** is a controlled scenario that reliably triggers the performance problem you are investigating. It has several properties:

- **Deterministic**: run it twice and you get similar numbers. (Fully deterministic is hard in real-time simulations, but "close enough to compare" is achievable.)
- **Isolated**: it exercises the problem area without enormous unrelated noise. Running through your game's entire opening sequence is not a useful test case for optimizing the enemy AI because there is too much else happening.
- **Fast to execute**: you need to run it many times. A 5-minute playthrough is a terrible test case for a change you might iterate on 30 times in an afternoon.
- **Documented**: you know exactly what you do in the test case, so a teammate can reproduce it.

In practice, for a game, a reproducible test case might be: "Open scene `CombatArena_Test`, stand at position (0, 0, 0) facing east, spawn 20 enemies using the debug menu, wait 10 seconds, and capture a 5-second profile." That is specific enough to reproduce, fast enough to run repeatedly, and isolated enough to give meaningful signal.

Some teams build automated performance benchmarks — a replay of recorded inputs, or a camera path through the level — precisely because manual reproducibility is imperfect. But even a well-documented manual test case is vastly better than "I played the game and it felt slow."

### The Cardinal Rule Against Guessing

This is not optional, and it is not about discipline or virtue. It is about feedback loops.

When you guess at an optimization — "I bet this shader is the bottleneck, let me simplify it" — and the game feels slightly better afterward, you do not know if your change caused the improvement, or if it happened to coincide with a different frame pattern, or if the improvement is within measurement noise. You cannot tell. And when the guess is wrong, you have spent time, potentially added complexity, and still have the original problem — now slightly obscured by the change you made.

When you measure first — "the frame-time graph shows a sustained plateau at 22 ms, the profiler shows the shadow rendering pass taking 9 ms of that, I will simplify the shadow cascade" — and the game improves, you know exactly why. When it does not improve as much as you expected, the data tells you that your mental model was wrong about something, and you can investigate further.

Measurement before optimization is not slower. It is faster, because you eliminate the category of "worked on the wrong thing for a week." Veteran engineers internalize this so deeply they become almost incapable of proposing a fix without first asking "what does the profiler say?" It feels pedantic until you have wasted two weeks optimizing a system that was not the bottleneck.

---

## The Workflow (copy this)

This is the procedure to follow every time you suspect a performance problem. Do not skip steps.

1. **State the symptom in measurable terms.** Not "the game feels slow." Specifically: "When I walk through the forest biome, the game drops below 60 fps." Write this down. This becomes your test case description.

2. **Build a reproducible test case.** Define the exact steps to trigger the symptom. Which scene, which position, what actions, how long to observe. If you cannot reproduce it reliably, you cannot measure it reliably.

3. **Enable the frame-time graph.** In Unity, use the Profiler window or `UnityEngine.Profiling.Profiler` with frame-time display. In Unreal Engine, use `stat unit` and `stat fps` console commands, or the Session Frontend Profiler. In Godot, use the built-in Debugger > Monitors tab or the `--profiling` command-line flag. In custom engines, most have a debug overlay. Turn off any VSync or frame-rate cap that would artificially smooth the data — you want to see raw frame times.

4. **Run the test case and observe the graph shape.** Do not touch the keyboard except to execute the test steps. Watch the graph. Ask: is the frame time consistently elevated (plateau) or does it spike periodically (hitch)? Note the approximate baseline frame time and the height of any spikes.

5. **Capture the worst frames.** Most profiling tools let you pause or have a "capture" mode that records a window of frames. Identify the frames with the highest frame times. Note what was happening in the scene at that moment.

6. **Record your measurements.** Write down: average frame time, 1% low frame time (or a rough count of how many frames exceeded budget), the shape of the graph (plateau / spikes), and the estimated frequency of spikes if applicable.

7. **State a hypothesis.** Based only on what the graph shows — not your gut — propose one possible cause. "The spikes appear every 3-4 seconds and coincide with enemy respawns, so garbage collection from object pooling is a candidate." This is a hypothesis, not a conclusion.

8. **Identify the next measurement tool.** To test the hypothesis, what would you need to see? A CPU profiler to find which function is running during the spike? A GPU profiler to see which render passes are expensive during the plateau? This is where Rung 3 (CPU-bound vs. GPU-bound) becomes essential — knowing which processor to profile next.

9. **Do not change any code yet.** Write down your measurements. Then proceed to the profiler.

---

## Produce the Artifact

Here is the self-check for this lesson. You should be able to do this in any project you are working on within 10 minutes.

**Step 1: Open your scene.** Pick a scene in your game (or engine's built-in sample project if you do not have one) that you suspect or know to be performance-heavy.

**Step 2: Enable raw frame-time display.** The exact steps depend on your engine:
- **Unity**: Open Window > Analysis > Profiler. In the Timeline view, the frame-time markers are visible per frame. Alternatively, add a simple script that calls `Time.deltaTime` every frame and plots it using `Debug.developerConsoleVisible` or a custom on-screen GUI.
- **Unreal**: Open a Play-In-Editor session, then type `stat unit` in the console. You will see Frame, Game, Draw, GPU, and RHIT times per frame. For a graph view, use the Session Frontend (Window > Developer Tools > Session Frontend > Profiler).
- **Godot**: Open the Debugger panel at the bottom of the editor, go to Monitors, and enable "Time > FPS" and "Time > Process." The graph will update in real time.

**Step 3: Run the scene for at least 30 seconds.** Navigate through the heaviest part of the scene — the area with the most enemies, effects, or geometry. Do something that you believe causes slowdown.

**Step 4: Identify the shape.** Look at the frame-time graph. Write one of these sentences:
- "The frame time is a sustained plateau at approximately ___ ms (budget is ___ ms), which is ___ ms over budget."
- "The frame time mostly sits at approximately ___ ms, with periodic spikes reaching ___ ms occurring roughly every ___ seconds."
- "The frame time is within budget (stays below ___ ms) and I see no significant spikes."

If you wrote the third sentence, choose a heavier scene or add more active objects.

**Step 5: Identify the worst frames.** Pause the profiler or use the capture feature. Find the frame with the highest time. What frame time did it hit? Was it an isolated spike or the high end of a generally elevated plateau?

**Step 6: State your measurement.** Write this out, verbatim:

> "Before making any changes: average frame time is approximately ___ ms, 1% low is approximately ___ ms. The problem appears to be a [plateau / spike pattern]. The worst observed frame was ___ ms. No code changes have been made."

That written statement is the artifact. It is the thing you hand to a lead, a teammate, or your future self before touching a single line of code. Get comfortable writing it. It will save you — and everyone around you — enormous amounts of time over a career.

---

## Pitfalls

**1. Reporting FPS instead of frame time when diagnosing.**
You say "it dropped to 40 fps" when someone asks about the problem. The number itself is not wrong, but it strips out variance information. A drop to 40 fps could mean a sustained plateau at 25 ms or one 200 ms spike followed by normal frames. These require completely different solutions.
*Fix:* Always record and communicate frame time in milliseconds, alongside FPS if you want. Get in the habit of saying "the frame time was 25 ms" rather than "it was 40 fps."

**2. Profiling in the editor instead of a build.**
In Unity, the editor overhead (editor GUI, asset inspection, in-editor GC pressure) can add substantial frame time that disappears in a standalone build. In Unreal, PIE (Play In Editor) similarly has overhead. Profiling in-editor gives you a distorted picture.
*Fix:* For accurate measurements, profile a development build (not a shipping/release build, because those have profiling instrumentation stripped, but a development build that has profiling enabled). Unity calls this a "Development Build" in Build Settings with "Autoconnect Profiler" checked. Unreal calls this a "Development" build config.

**3. VSync and frame-rate caps masking the problem.**
If VSync is enabled and your frame time is, say, 13 ms, the display will hold each frame for 16.67 ms anyway. The frame-time graph will show a perfectly flat line at 16.67 ms. But the moment one frame creeps to 17 ms, VSync will hold it for 33.33 ms — a full frame drop. With the cap in place, you cannot see how close to the edge you are sitting.
*Fix:* Disable VSync and any frame-rate cap when profiling so you see the raw render time, not the display-synchronized time. Re-enable them when playing.

**4. Measuring only one run.**
You run the test case once, see a spike, and conclude that spike is reproducible. But it only happened because a background OS task (antivirus scan, system update, disk indexing) coincided with your test.
*Fix:* Run your test case at least three times. If the spike appears in all three runs at the same point in the test, it is real. If it appears randomly or only once, you are seeing noise.

**5. Confusing "this frame was slow" with "this system caused it."**
The frame-time graph tells you when frames were slow. It does not tell you why. Looking at a spike and immediately assuming it is the particle system because you recently changed the particle system is the gut-reasoning failure mode dressed up in measurement clothing.
*Fix:* After identifying slow frames on the graph, open the CPU or GPU profiler and look at the call stack or render pass breakdown for those specific frames. The graph identifies the crime scene. The profiler identifies the culprit.

**6. Testing in a scene that is not representative.**
You optimize using a simple test scene with one enemy and a flat ground plane. The game ships with 40 enemies in a dense forest. Your measurements were accurate — for the test scene. They told you nothing about the real game.
*Fix:* Always profile in a scene that represents the actual worst-case the player will encounter. If you cannot build that scene, at least document the gap between your test scene and production, and treat your measurements accordingly.

**7. Ignoring 1% lows in favor of average.**
You proudly report "60 fps average" but your 1% low is 15 fps. Players are experiencing hitches every few seconds, but your average number looks fine so you do not investigate.
*Fix:* Make 1% low a first-class metric alongside average. In any performance report or profiling session, record both. If the gap between average and 1% low is large (e.g., average is 60 fps, 1% low is 20 fps), that gap is your most urgent problem.

**8. Optimizing without a recorded baseline.**
You make changes, the game feels smoother, but you did not record the before state. Now you cannot quantify the improvement, and you cannot tell whether it was your change or the fact that you rebooted the machine and freed up memory.
*Fix:* The artifact you produce in this lesson — the written measurement statement — is your baseline. Record it before touching code. Record another measurement after. The diff is your proof of work.

---

## Terms Used

- **Frame time**: The duration in milliseconds that the CPU (or GPU, separately) spent producing a single rendered frame. The fundamental unit of game performance measurement.

- **Frame rate (FPS)**: Frames per second. The reciprocal of frame time: FPS = 1000 / frame_time_ms. Useful for communication, misleading for diagnosis because it is an average and hides variance.

- **Frame budget**: The maximum frame time allowed to hit a target FPS. 16.67 ms for 60 fps, 33.33 ms for 30 fps, 8.33 ms for 120 fps.

- **Plateau (sustained overrun)**: A frame-time graph shape where the frame time is consistently above budget on every frame. Indicates per-frame work that is too expensive.

- **Hitch / stutter**: A sudden, large spike in frame time that appears periodically, with frame time returning to normal between occurrences. Also called a "frame spike." Indicates occasional expensive work, not per-frame overrun.

- **Frame-time variance**: The degree to which frame times fluctuate around the average. High variance means irregular frame delivery, which feels choppy even if the average is acceptable.

- **Frame pacing**: The regularity of intervals at which frames are delivered to the display. Poor frame pacing (irregular delivery) causes perceived choppiness independent of average FPS.

- **1% low (99th percentile frame time)**: The frame time at or below which 99% of all frames fall. 1% of frames were this slow or slower. The standard metric for capturing worst-case performance in a way that correlates with player-perceived smoothness.

- **0.1% low**: Even more extreme than 1% low — only 0.1% of frames were this slow or slower. Useful for catching catastrophic outliers.

- **Perceived smoothness**: The player's subjective experience of game fluidity. Determined by a combination of average FPS, frame-time variance, frame pacing, and the timing of hitches relative to player inputs.

- **Reproducible test case**: A documented, controlled scenario that reliably triggers the performance problem being investigated. Essential for making measurements comparable across sessions and changes.

- **Profiler**: A tool that records detailed timing information about CPU function calls or GPU render passes during a run. Used after the frame-time graph identifies which frames are slow, to identify what is running during those frames.

- **Development build**: A compiled game build that retains profiling instrumentation but has editor overhead removed. The correct environment for accurate performance measurement.

- **VSync (Vertical Synchronization)**: A display synchronization technique that holds frames at the monitor's refresh rate boundaries. Hides raw frame times from the graph by capping them at multiples of the refresh interval; should be disabled during profiling.

- **Cardinal rule against guessing**: The principle that no optimization change should be proposed or implemented without a prior measurement that supports it. Guessing wastes time and obscures problems.

---

## Going Deeper

Before moving to Rung 3, practice these things until they are reflexive:

1. **Build the habit in a real project.** Every time you suspect a performance problem, open the frame-time graph before you do anything else. Read the shape. Write down the numbers. Only then open the profiler. Do this 10 times and it will be automatic.

2. **Compare a plateau scenario to a spike scenario.** Artificially create both in a test project: write a script that does a large allocation every 5 seconds (to trigger GC spikes) and a separate script that does continuous expensive work (to create a plateau). Profile both. Learn to recognize the shapes by feel.

3. **Record 1% lows.** Whatever tools your engine provides, figure out how to extract the 1% low, not just the average. In Unity you can calculate it from profiler capture data. In Unreal, `stat unitgraph` gives you a rolling graph you can observe. Get comfortable stating both numbers.

4. **Read the documentation for your engine's profiling tools.** Not the optimization guides yet — just the profiling tools. Unity Profiler, Unreal Insights, Godot's Debugger, or whatever tool your engine provides. Know how to capture a session, how to inspect individual frames, and how to read the timeline.

5. **Practice writing the measurement statement.** Open a project, run a scene, and write: "Average frame time is ___ ms, 1% low is ___ ms, the shape is [plateau/spikes], worst frame was ___ ms." Do not proceed until you can produce that statement without looking up how.

---

You can now read a frame-time graph and identify whether your game's performance problem is a steady plateau or a periodic spike — and you have committed to never proposing a fix without a measurement to justify it. That skill alone puts you ahead of a surprising fraction of working developers.

But the frame-time graph is only the first instrument. It tells you *when* frames are slow and *how* slow they are. It does not tell you *why* they are slow. The next question — and it must be answered before you dive into any specific system — is which processor is doing the expensive work: the CPU or the GPU. These two processors run largely in parallel, and the bottleneck is whichever one finishes last. Optimizing the wrong processor is exactly as wasteful as guessing, just with more data. Rung 3 will give you the tools to answer that question definitively.
