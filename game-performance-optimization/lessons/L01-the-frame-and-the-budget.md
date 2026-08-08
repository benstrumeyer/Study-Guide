# L01 — What A Frame Is And Why You Only Get 16.6 Milliseconds

> **The frame budget is the supreme law of game performance**: every optimization decision you will ever make traces back to a single question — did that finish in time?

**Tier:** Beginner  ·  **Lesson handle:** On demand, convert between any FPS target and its per-frame millisecond budget (and back), explain why 16.6ms is the number for 60fps, and read an on-screen FPS/frame-time counter to say whether a game is hitting its budget.

---

## Intuition

Imagine a flip-book animator. She has a stack of index cards, and her job is to draw one picture on each card. When she flips through the stack quickly, the drawings blur together into motion — a bouncing ball, a running character, a swinging sword. The faster she flips, the smoother the motion looks. The slower she flips, the choppier it gets.

Now imagine her boss walks in and says: "I need you to flip through exactly 60 cards every second." That's a hard constraint. She now has exactly **one second divided by sixty** to finish each card before she has to flip to the next one. She can't slow down. She can't skip cards. She can't go back and redraw.

That is *exactly* what your game's engine is doing, and that time limit — one second divided by your target frame rate — is called the **frame budget**. Every operation your game performs: physics, animation, AI, audio, network, input handling, and finally painting all those pixels to the screen — has to fit inside that budget. If it doesn't, the card doesn't get flipped on time, and the player sees a stutter.

The rest of this entire guide is about how to figure out where your budget is going, how to get it back, and how to know when you've succeeded. But none of that is possible if you don't first deeply understand what a frame *is* and why the millisecond limits are what they are. That's what this lesson is for.

---

## What's Actually Happening

### The Screen Is A Ticking Clock

Your monitor — whether it's a TV, a laptop panel, a phone screen, or a VR headset — is not showing you a continuous stream of video. It is a grid of tiny lights, and that grid is refreshed at a fixed rate: the **refresh rate**, measured in **Hz** (hertz, meaning "times per second"). A 60 Hz monitor refreshes 60 times per second. A 144 Hz monitor refreshes 144 times per second. On each refresh, the display hardware pulls a complete image from a memory buffer and lights up every pixel according to that image's data.

This matters because if your game hasn't finished drawing a new image by the time the monitor comes asking for one, one of two things happens:

1. **Tearing**: The monitor grabs a partially-drawn frame — the top half is from the new frame, the bottom half is from the old one. You see a visible horizontal "tear" across the image.
2. **Stutter**: The display engine holds the previous frame and shows it again (frame doubling), or waits for the new frame to arrive (with VSync enabled), causing irregular timing that the eye perceives as a hitch or stutter.

Neither is good. The goal is for the game to complete a fresh frame *in time* for every display refresh.

### The Game Loop

Every game, in every engine and every framework, runs a loop. It's usually called the **game loop** or **main loop**. At the highest level of abstraction it looks like this:

```
while (game_is_running) {
    process_input()
    update(delta_time)   // physics, AI, animation, audio, networking
    render()             // draw the frame to the screen
}
```

That's it. Three phases, repeated forever until the player quits. The **update** phase is where the game world advances: characters move, bullets travel, scripts execute. The **render** phase is where the game translates that world state into pixels and sends them to the display.

One complete trip around this loop is one **frame**. The time it takes to complete one trip is the **frame time**, measured in milliseconds (ms). The number of times this loop completes per second is **frames per second (FPS)**.

These two measurements — FPS and frame time — are two ways of describing the same thing. They are exact reciprocals of each other:

```
frame_time_ms = 1000 / fps
fps = 1000 / frame_time_ms
```

The constant 1000 converts seconds to milliseconds (1 second = 1000 milliseconds).

### Why 16.6 Milliseconds?

At 60 FPS, the loop completes 60 times in one second. Each iteration therefore has at most:

```
1000 ms / 60 = 16.666... ms
```

That's approximately 16.6 ms. This is the **frame budget** at 60 FPS — the total time available, start to finish, for update *and* render, for *everything*.

At 30 FPS the budget doubles:

```
1000 ms / 30 = 33.333... ms
```

At 120 FPS it halves:

```
1000 ms / 120 = 8.333... ms
```

At 144 FPS (common in competitive PC gaming):

```
1000 ms / 144 ≈ 6.944 ms
```

These are not targets to aim for — they are hard ceilings. If your frame time exceeds the budget even once, you miss that display refresh. If it exceeds it regularly, the game feels choppy.

### Why Milliseconds? Why Not Just FPS?

FPS is intuitive: higher is better, 60 is good, 30 is acceptable, 15 is unplayable. But FPS has a deeply misleading property: the relationship between FPS and smoothness is **not linear**.

Consider these drops:

- From **100 FPS to 90 FPS**: frame time goes from 10 ms to 11.1 ms. The difference is 1.1 ms. Almost imperceptible.
- From **30 FPS to 20 FPS**: frame time goes from 33.3 ms to 50 ms. The difference is 16.7 ms. Very noticeable stutter.
- From **60 FPS to 59 FPS**: barely visible.
- From **60 FPS to 45 FPS**: quite visible.

The perceptual damage of a frame rate drop is proportional to the *change in frame time*, not the change in FPS. That's why game developers, engine profilers, and performance engineers always work in **milliseconds per frame**, not FPS. FPS is for communicating with players. Frame time is for diagnosing problems.

There's a second reason frame time matters more: **consistency**. A game that runs at a perfectly consistent 30 FPS (33.3 ms every single frame, like clockwork) feels smoother than a game that averages 60 FPS but swings wildly between 8 ms and 40 ms on alternating frames. That wild swinging is called **frame time variance** or **jitter**, and it's what players describe as "stuttering" even when the average FPS looks fine on paper. Two games can report the same average FPS counter and feel completely different to play because of jitter.

### Smoothness and the Human Eye

The human visual system doesn't experience discrete images — it integrates motion over time. Above roughly 12–15 FPS, individual images start to blur into apparent motion (which is why film at 24 FPS looks like motion rather than a slideshow). But the brain is also highly sensitive to *irregularity*: motion that stutters or hitches triggers a discomfort response even at high average frame rates.

This is why:

- **24 FPS film** looks smooth: it's perfectly consistent. Every frame is exactly 41.7 ms. The brain locks onto the rhythm.
- **30 FPS games** can feel smooth if they hit 33.3 ms *every* frame without deviation.
- **60 FPS games** feel noticeably better than 30 FPS because the shorter frame time reduces motion blur for fast camera movements, and because each frame is half as long so any jitter is half as large.
- **120 Hz and above** is primarily about reducing **input latency** (how long between you moving the controller and seeing the result) more than raw visual smoothness.

VR is a special case and deserves a mention even this early: in VR, missing a frame doesn't just look bad — it can cause nausea. VR headsets typically target 72, 90, or 120 Hz, with extremely tight frame budgets (8.3 ms to 13.9 ms), and engines like Unity and Unreal have special "asynchronous reprojection" fallback modes that synthesize a substitute frame when the real one isn't ready, specifically to prevent the sickness that comes from a missed VR frame.

### The Budget Is Not Just About Rendering

A common beginner mistake is thinking the frame budget is only for "drawing stuff." It isn't. Everything that happens inside the game loop competes for the same millisecond pool:

- **Input processing**: reading the controller or keyboard state
- **Physics simulation**: running collision detection, resolving forces, updating rigid bodies
- **AI**: running behavior trees, pathfinding, decision-making for every NPC
- **Animation**: evaluating skeletal rigs, blending animation states, inverse kinematics
- **Audio**: mixing sounds, streaming audio from disk
- **Networking**: sending and receiving packets, predicting remote player positions, reconciling state
- **Script execution**: all the custom gameplay logic a developer writes
- **Rendering**: culling invisible objects, batching draw calls, executing shaders on the GPU

Every one of these systems wants time. The frame budget is the total pie, and every system gets a slice. Performance optimization is fundamentally about understanding where the slices are going and making each system take only what it needs.

### GPU vs CPU: Two Pipelines, One Budget

One subtlety worth introducing even at this stage: modern games have *two* processors doing work on every frame — the **CPU** (central processing unit) and the **GPU** (graphics processing unit). The CPU runs the game logic: physics, AI, scripts, audio. The GPU runs the graphics pipeline: shading, rasterizing, lighting, post-processing.

These two pipelines run somewhat in parallel, but they share the same frame budget. If your CPU takes 20 ms on a 16.6 ms budget, you miss the frame regardless of how fast your GPU is. If your GPU takes 25 ms, same result. The frame can only be presented when *both* are done.

A game is described as **CPU-bound** when the CPU is the bottleneck — the GPU finishes first and waits. It is **GPU-bound** when the GPU is the bottleneck — the CPU finishes first and waits. Knowing which one you are bound by is the first diagnostic question in any performance investigation. (This is the subject of L02.)

```mermaid
sequenceDiagram
    participant CPU
    participant GPU
    CPU->>CPU: Update game logic, frame N
    CPU->>GPU: Submit draw calls, frame N
    par CPU moves on to the next frame
        CPU->>CPU: Update game logic, frame N+1
    and GPU renders the submitted frame
        GPU->>GPU: Execute draw calls, frame N
    end
    GPU-->>CPU: Frame N presented, ready signal
    CPU->>GPU: Submit draw calls, frame N+1
```

*CPU and GPU overlap across frames but still share one budget — the frame can only present once both sides finish.*

### What "Hitting the Budget" Means

A game "hits its budget" when the frame time stays at or below the target on every frame. In practice:

- At **60 FPS target**: every frame completes in ≤ 16.6 ms
- At **30 FPS target**: every frame completes in ≤ 33.3 ms

A game is "dropping frames" when frames exceed the budget. A "frame drop" shows up as a visible hitch. A game with frequent frame drops is said to have "bad frame pacing."

In real shipping games, hitting the budget perfectly on every single frame is essentially impossible. There are always occasional hitches: a garbage collector runs, a new level chunk streams in, an AI makes an expensive pathfinding request. The goal is to hit the budget on the overwhelming majority of frames and to bound the worst-case spikes to something the player won't notice. What counts as "acceptable" depends on the game type:

- **Competitive shooters** (CS2, Valorant, Overwatch): players are extremely sensitive to hitches; even a single dropped frame in a gunfight can mean a missed shot
- **Action-adventure games** (God of War, Zelda): some hitches during loading or cinematic transitions are tolerated
- **Turn-based strategy**: frame drops are essentially invisible since the game is not twitch-reactive

---

## The Workflow (copy this)

Use this any time you need to reason about frame budgets quickly.

**Step 1 — Know your target.**
Decide what FPS the game targets. This is a product decision, not a technical one: 60 FPS for a fast-action game, 30 FPS for a cinematic RPG, 90 FPS for VR. Write it down.

**Step 2 — Compute your budget.**
Divide 1000 by your target FPS:

```
budget_ms = 1000 / target_fps
```

Memorize the four common ones:
- 30 FPS → 33.3 ms
- 60 FPS → 16.6 ms
- 90 FPS → 11.1 ms
- 120 FPS → 8.3 ms

**Step 3 — Enable a frame-time overlay.**
Every engine and most platforms have a way to display live frame time data. Find and enable it (see "Produce the Artifact" below for engine-specific instructions).

**Step 4 — Read the overlay.**
Look for two numbers: the **FPS counter** and the **frame time counter** (often labeled "ms"). The frame time counter is more useful. Compare it directly to your budget.

- Frame time ≤ budget: you're hitting it. Good.
- Frame time slightly above budget (e.g., 17–18 ms on a 16.6 ms target): you're barely missing it. Worth investigating.
- Frame time well above budget (e.g., 25 ms on a 16.6 ms target): you are definitely dropping frames. Performance work is needed.

**Step 5 — Watch for spikes, not just averages.**
A steady 16 ms is fine. A counter that reads 16 ms most of the time but periodically jumps to 40 ms is *not* fine — those spikes are visible hitches. Watch the counter over time, not just at one moment.

**Step 6 — Know the inverse.**
If you're given a frame time and need to know what FPS it represents:

```
fps = 1000 / frame_time_ms
```

Example: You see "frame time: 22 ms" in the overlay. That's 1000 / 22 ≈ 45 FPS. If your target is 60, you're 15 FPS short and need to find ~5.4 ms of savings per frame.

---

## Produce the Artifact

The lesson handle says: given any FPS target, compute the per-frame budget; given any frame time, convert back to FPS; and read an on-screen counter to assess whether a game is hitting budget.

Work through these yourself before moving on.

### Part 1 — Conversion Drills

Without a calculator, estimate first, then verify:

| Target FPS | Frame budget (ms) |
|------------|-------------------|
| 15         | ?                 |
| 24         | ?                 |
| 30         | ?                 |
| 60         | ?                 |
| 90         | ?                 |
| 120        | ?                 |
| 144        | ?                 |

Answers: 66.7 ms / 41.7 ms / 33.3 ms / 16.6 ms / 11.1 ms / 8.3 ms / 6.9 ms.

Now go the other direction — given these frame times, what FPS do they represent?

| Frame time (ms) | FPS |
|-----------------|-----|
| 50              | ?   |
| 33.3            | ?   |
| 20              | ?   |
| 16.6            | ?   |
| 10              | ?   |
| 7               | ?   |

Answers: 20 FPS / 30 FPS / 50 FPS / 60 FPS / 100 FPS / ~143 FPS.

### Part 2 — The "Why 16.6?" Explanation

Be able to say this out loud in one breath:

> "60 FPS means 60 frames per second. One second is 1000 milliseconds. So each frame gets 1000 ÷ 60 = 16.6 milliseconds. That's the entire time budget — for physics, AI, animation, scripts, and rendering, all of it — before the next frame has to start."

Practice it until it feels automatic. This is the foundation everything else builds on.

### Part 3 — Reading a Live Counter

Open a game that has a built-in frame counter, or enable one through your platform's overlay (Steam overlay, NVIDIA FrameView, AMD Radeon Software, the OS-level Game Bar on Windows). Many engines have a built-in debug display:

- **Unity**: In the editor, the Stats panel in the Game view shows FPS and frame time. At runtime, enable the Development Build option and use a Unity Profiler connection, or use a package like `Unity.PerformanceTesting`.
- **Unreal Engine**: In the console (backtick key in a development build), type `stat fps` and `stat unit`. The `stat unit` overlay shows Game thread ms, Draw thread ms, and GPU ms separately.
- **Godot**: In the editor, the debugger panel shows FPS. At runtime, `Engine.get_frames_per_second()` returns the current FPS, and `Performance.get_monitor(Performance.TIME_PROCESS)` returns the frame time in seconds.
- **Generic PC**: Steam overlay (Shift+Tab → Settings → In-Game → FPS Counter), NVIDIA FrameView, or Windows Game Bar (Win+G).

Once you have a counter visible, load a game and do the following:
1. Look at the frame time counter.
2. Write down the number.
3. Divide it into 1000 to get FPS. Compare to the FPS counter — they should match.
4. Move the camera quickly or enter a busy area and watch both numbers.
5. Identify whether the game is hitting its budget, slightly missing it, or well over budget.
6. Watch for spikes — do you see the frame time jump suddenly and come back down?

If you can answer "the game is running at X ms per frame, its target is Y ms, and it is [hitting / slightly missing / well over] budget" — you have the artifact.

---

## Pitfalls

**1. Confusing "higher FPS = always better" with "60 FPS is the target."**
The right target depends on the game, the platform, and the audience. A locked 30 FPS with perfect consistency often feels better than an unlocked frame rate that swings between 45 and 80. Don't treat 60 FPS as universally required — treat *hitting your chosen target consistently* as the goal.

*Fix:* Decide on a target frame rate based on your game's genre and platform constraints, then hold that target consistently rather than chasing the highest possible uncapped FPS.

**2. Watching the FPS counter instead of the frame-time counter.**
The FPS counter is a smoothed, often lagging average. It looks stable even when individual frames are spiking. The frame-time counter (ms) shows the actual per-frame cost and will reveal spikes the FPS counter hides.

*Fix:* Make the frame-time counter your primary instrument. Only glance at FPS to communicate with non-technical stakeholders.

**3. Assuming frame drops are always caused by rendering.**
Beginners often jump straight to "reduce draw calls" or "lower resolution" when they see dropped frames. But physics, AI, garbage collection, and audio can all blow the budget just as easily as rendering.

*Fix:* Before optimizing anything, measure. Find out *which* part of the frame is taking too long. (This is the entire subject of L02.)

**4. Treating averages as the whole story.**
A game that averages 16 ms per frame but occasionally spikes to 80 ms will feel noticeably worse than a game that consistently holds 20 ms (which is technically below 60 FPS). Players feel the spikes more than they feel the average.

*Fix:* Look at worst-case and 99th-percentile frame times, not just averages. Tools like FrameView, FCAT, and engine-specific profilers can show frame-time graphs over time.

**5. Ignoring the GPU half of the equation.**
Beginners often profile only CPU-side code and conclude "my frame is fast" when the GPU is the actual bottleneck going unobserved.

*Fix:* Always check both CPU and GPU frame times. In Unreal's `stat unit`, look at both "Game" (CPU) and "GPU" columns. In Unity's Profiler, check the GPU Usage module. A frame is only as fast as its *slower* half.

**6. Applying the wrong budget.**
If your game targets 30 FPS for a cinematic feel, but you keep measuring against a 16.6 ms ceiling, you'll over-optimize unnecessarily. If it targets 60 FPS but you keep checking against a 33.3 ms ceiling, you won't catch real problems.

*Fix:* Always know your target FPS before you start reading numbers. Write the budget (ms) in a comment or note somewhere visible during a performance session.

---

## Terms Used

- **Frame**: One complete execution of the game loop — one update cycle plus one render cycle. The game world advances once, and one image is sent to the display.

- **Frames per second (FPS)**: The number of frames the game loop completes in one second. Higher is smoother, up to the display's refresh rate.

- **Frame time**: The wall-clock time taken to complete one frame, measured in milliseconds (ms). The inverse of FPS: `frame_time = 1000 / fps`.

- **Frame budget**: The maximum frame time allowed to hit a given FPS target. At 60 FPS it is 16.6 ms. At 30 FPS it is 33.3 ms. All game work — update and render — must finish within this window.

- **Millisecond (ms)**: One thousandth of a second (0.001 s). The standard unit for frame-time measurement. There are 1000 ms in 1 second.

- **Game loop (main loop)**: The infinite loop at the heart of every game: read input → update world → render → repeat. One iteration = one frame.

- **Update phase**: The part of the game loop where game logic runs: physics, AI, animation, audio, networking, custom scripts.

- **Render phase**: The part of the game loop where the current world state is translated into pixels and submitted to the display.

- **Refresh rate**: How many times per second the display hardware redraws its pixel grid, measured in Hz. A 60 Hz display refreshes 60 times per second. The display and the game loop must be in sync (or managed carefully) to avoid tearing and stutter.

- **Hz (hertz)**: "Cycles per second." A 60 Hz monitor refreshes 60 times per second. A 144 Hz monitor refreshes 144 times per second.

- **Tearing**: A visual artifact where the display shows part of an old frame and part of a new frame simultaneously, producing a visible horizontal seam. Caused by the game presenting a frame mid-refresh.

- **VSync (vertical synchronization)**: A technique that locks the game's frame presentation to the display's refresh cycle, eliminating tearing at the cost of potentially introducing latency or stutter when frames aren't ready in time.

- **Stutter**: Irregular variation in frame timing perceived by the player as hitches, micro-freezes, or uneven motion. Distinct from low FPS — a game can stutter even at high average frame rates.

- **Frame time variance / jitter**: The degree to which frame times vary from frame to frame. Low variance = smooth. High variance = stutter even if average frame time is acceptable.

- **Frame drop**: A frame that exceeds the budget and is therefore either shown late or shown again (duplicated), producing a visible hitch.

- **CPU (central processing unit)**: The main processor. Runs game logic: scripts, physics, AI, audio, networking.

- **GPU (graphics processing unit)**: The graphics processor. Runs the rendering pipeline: shading, rasterization, post-processing effects.

- **CPU-bound**: A performance condition where the CPU is the bottleneck — it finishes later than the GPU, and the GPU sits idle waiting.

- **GPU-bound**: A performance condition where the GPU is the bottleneck — the CPU finishes first, and the CPU sits idle waiting for the GPU.

- **Frame-time overlay / performance counter**: An on-screen display showing live frame time and/or FPS data. Essential tool for any performance work.

- **Locked frame rate**: When the game deliberately caps its frame rate at a specific target (e.g., 30 or 60 FPS) for consistency, even if the hardware could run faster.

- **Unlocked frame rate**: When the game runs as fast as the hardware allows, with no artificial cap. Can produce very high FPS on fast hardware but may also produce variable frame times.

---

## Going Deeper

Before moving to L02, do these things:

**Practice the conversion until it's automatic.** You should be able to convert any FPS to milliseconds in your head within a second. The numbers 16.6, 33.3, 11.1, and 8.3 should feel as natural as your own phone number.

**Enable a frame-time counter on something you play regularly.** Spend 10–15 minutes in a game with the counter visible. Notice when it spikes. Notice whether it's steady or variable. Start building the intuition for what "good" and "bad" frame timing looks like as a raw number.

**Understand why the game loop matters.** Read the "Game Loop" chapter in Robert Nystrom's *Game Programming Patterns* (available free at gameprogrammingpatterns.com). It goes deeper on the design of the loop itself — fixed timestep vs. variable timestep, how update and render decouple, and why the loop design affects frame timing even before any optimization work begins.

**Watch a frame-pacing comparison video.** Sites like Digital Foundry on YouTube regularly publish head-to-head comparisons of games at 30 FPS vs 60 FPS, or console versions with bad frame pacing vs patched versions. Watching these trains your eye to see the difference between "low FPS" and "inconsistent frame pacing" — two problems that look related but are diagnosed differently.

**Experiment with frame rate caps.** Many PC games let you set a frame rate cap in settings, or you can force one with the GPU driver. Try capping a game at 30, 60, and 120 FPS and see how each feels. Pay attention to input responsiveness as well as visual smoothness — you'll start to notice that frame rate and input latency are coupled.

---

Everything in this lesson — the budget, the loop, the conversion formula, the millisecond discipline — is the foundation. Every technique in the remaining nine rungs plugs directly back into this: you will learn how to measure where your 16.6 ms is being spent (L02), how to read what the profiler is telling you, how to optimize specific systems, and eventually how to make architectural decisions that keep a game's performance healthy across its entire development lifecycle. But all of that is useless without the intuition you are building right now: a frame is a budget, the budget is a fixed number of milliseconds, and everything your game does must finish before that number runs out.

In **L02 — Measure First, Always**, you'll learn how to open a profiler, find the frame timeline, and identify exactly which system is consuming the most time — because knowing you're over budget is not enough. You need to know *where* the time went before you can do anything about it.

The diagnosis always comes before the cure.
