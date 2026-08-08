# L10 — The Frame as a Budget: Simulation, Presentation, and Staff-Level Judgment

> **Time is the only resource you cannot earn back**: every frame is a fixed envelope of milliseconds, and the game you ship is entirely determined by how honestly you account for it.

**Tier:** Master  ·  **Lesson handle:** Diagnose a described 'movement gets jittery at high frame rate' bug down to its timing cause, then justify an architecture that keeps simulation deterministic while presentation stays smooth, and explain when you'd deliberately break that rule.

---

## Intuition

Picture a film studio. On one floor you have the **writers' room**: a team that grinds through story logic one scene at a time, in strict chronological order, never skipping, never improvising. They have a rigid schedule — one scene every fixed interval — because continuity errors are catastrophic and the actors need consistent beats to perform against.

One floor up you have the **projection room**: it runs at a different cadence entirely. The projectionist can speed the reel up, slow it down, even hold a frame a little longer if a light flickers. Nobody in the audience notices a few milliseconds of variation. What the audience *does* notice is a stutter when the projector skips or repeats a frame.

A well-architected game loop is that building. The writers' room is your **simulation** — the authoritative physics, collision, AI, input processing, and game rules. The projection room is your **renderer** — the thing that samples the writers' work and turns it into pixels as smoothly and frequently as the hardware allows. These two floors run on different clocks, and keeping them decoupled is the central engineering discipline of this final rung.

The jitter, the replay desyncs, the "it feels laggy at 144 fps" reports — almost all of them trace back to one broken assumption: the assumption that these two floors are the same floor.

---

## What's Actually Happening

### The naive loop and why it breaks at high frame rate

Every beginner writes a loop that looks like this:

```
// Pseudocode — the naive loop
while game_is_running:
    dt = time_since_last_frame()
    process_input()
    update(dt)       // move everything by dt
    render()
```

This seems fine. You multiply velocity by `dt`, so fast machines and slow machines should produce the same result, right? In theory, yes. In practice there are three places this breaks down, each producing a distinct jitter signature.

**Problem 1 — Frame-rate dependent code hiding in plain sight.**
`dt` propagates correctly through *linear* motion, but not through everything. Drag formulas written as `velocity *= (1 - drag * dt)` are wrong; the correct form is `velocity *= pow(1 - drag, dt)`. Springs, exponential decay, and any formula that compounds per frame will behave differently at 30 fps versus 144 fps. The character doesn't just jitter — it overshoots and oscillates in ways that are invisible at locked 60 fps but dramatic the moment vsync is off.

**Problem 2 — Floating point accumulation at high frame rates.**
At 144 fps, `dt` is roughly 0.0069 seconds. At 240 fps it's 0.0042. Adding these tiny floats to a world-space position that might be in the hundreds or thousands introduces different rounding errors at different frame rates. Over a single second it's invisible. Over several minutes of a fast character traversing a large world, the tiny discrepancies between low-dt runs and high-dt runs accumulate into visible inconsistency.

**Problem 3 — Fixed timestep without interpolation.**
This is the most common "jittery at high frame rate" bug, and it's the one you're most likely to face at staff level because it looks like the *correct* architecture until you read it carefully.

Many developers, having learned that variable timestep is unreliable, switch to a fixed simulation step. They run the game logic at exactly 60 ticks per second regardless of render rate. This is correct and good — but then they render the *last committed simulation state* directly. On a 60 Hz monitor it's invisible because simulation and render are in lockstep. On a 144 Hz monitor the render runs 2.4 times per sim tick. Between two sim ticks the position is frozen; at the tick boundary it jumps. The eye perceives this as jitter even though the total motion is correct. The higher the render rate relative to the sim tick rate, the more visible the stutter.

```mermaid
sequenceDiagram
    participant Sim as Simulation (60 Hz)
    participant Ren as Renderer (144 Hz)
    Sim->>Sim: tick N, commit state
    Ren->>Sim: sample previous/current, alpha=0.15
    Ren->>Ren: draw interpolated position
    Ren->>Sim: sample previous/current, alpha=0.44
    Ren->>Ren: draw interpolated position
    Ren->>Sim: sample previous/current, alpha=0.73
    Ren->>Ren: draw interpolated position
    Sim->>Sim: tick N+1, commit state
    Ren->>Sim: sample previous/current, alpha=0.02
    Ren->>Ren: draw interpolated position
```
*A 60 Hz sim tick lands every 16.7 ms; the 144 Hz renderer samples the gap between the last two committed states roughly 2.4 times per tick, which is why alpha exists.*

### The canonical solution: the accumulator with interpolation

Glenn Fiedler's 2004 essay "Fix Your Timestep!" formalized the solution that every serious engine now uses in some form. The loop becomes:

```
// Pseudocode — the accumulator loop
fixed_dt = 1.0 / 60.0          // simulation tick rate
accumulator = 0.0
previous_state = initial_state
current_state = initial_state

while game_is_running:
    frame_time = min(time_since_last_frame(), max_frame_time)
    accumulator += frame_time

    while accumulator >= fixed_dt:
        previous_state = current_state
        process_input_snapshot()
        simulate(current_state, fixed_dt)
        accumulator -= fixed_dt

    alpha = accumulator / fixed_dt  // 0.0 to 1.0, where we are between ticks
    render_state = lerp(previous_state, current_state, alpha)
    render(render_state)
```

Three details carry all the weight:

**`min(frame_time, max_frame_time)` — the spiral-of-death guard.**
Without a cap, a single lag spike (a shader compile, a GC pause, a file load) produces a massive `frame_time`, which drives the inner loop to run dozens of simulation steps at once, which takes even longer, which produces an even bigger lag spike next frame. The game freezes. Capping frame time means you accept that the simulation temporarily runs slower than real time during a spike, then catches up gracefully. In practice `max_frame_time` is often 0.25 seconds.

**`previous_state = current_state` before each tick.**
This is easy to forget. If you only store `current_state`, you have nothing to interpolate from. You must snapshot the *entire* relevant state (position, velocity, orientation, animation frame) before mutating it. This implies your simulation state is a plain value type — a struct you can copy — not a mess of pointers into a scene graph.

**`alpha = accumulator / fixed_dt` — the interpolation parameter.**
At the moment of rendering, `accumulator` contains the leftover time that hasn't been consumed by a full tick yet. Dividing by `fixed_dt` gives a number between 0 and 1 representing where you are between the last committed state and the next. Lerping position by this value produces sub-tick smoothness even when the sim runs at 20 Hz and the renderer at 240 Hz.

### Why fixed timestep gives you determinism

A fixed-timestep simulation with identical inputs will always produce identical outputs, regardless of what the renderer does. This is not magic — it's a direct consequence of the simulation being isolated from wall-clock time. Every tick consumes exactly `fixed_dt` of game time. The renderer's sampling frequency is invisible to the sim.

This property is load-bearing for two systems you will encounter as a staff engineer:

**Replay systems.** If you record the full input stream — every button state, every axis value, tagged to a tick number — you can reconstruct the entire simulation by feeding those inputs to a fresh instance. Dedicated servers do this. Racing games use it for ghost cars. Fighting games use it for training mode playback. The replay is not a video file; it's a compressed log of inputs that the sim re-executes. If your sim is non-deterministic (variable dt, random without seeded state, platform-specific float behavior), replays desync.

**Deterministic lockstep networking.** In strategy games, tower defense, and traditional fighting games, every peer runs the same simulation. No state is transmitted; only inputs are exchanged. If all peers agree on the input at tick N, they will all reach the same state at tick N+1. Bandwidth is tiny. The tradeoff is latency: you must wait for the slowest peer's input before advancing. Fixed timestep is a prerequisite for this to work at all.

### Profiling: knowing where your budget went

A frame is a budget, and profiling is accounting. At 60 fps your total budget is 16.67 milliseconds. At 30 fps, 33.33 ms. Every system you add is a line item.

The first thing to internalize is that **CPU time and GPU time are parallel, not serial**. The CPU builds a command list (draw calls, state changes) and hands it to the GPU. Both run simultaneously. The frame finishes when both finish. If your GPU takes 14 ms and your CPU takes 4 ms, you are GPU-bound; adding more game logic costs nothing until you push past 14 ms on CPU. If you don't understand this, you will optimize the wrong thing.

The second thing is the **present wait**. At the end of every frame, the renderer calls some form of swap-buffers / present. With vsync on, this blocks until the display is ready. The profiler will show a long "wait" at the end that looks like idle time. It is not idle time — it's time you have already spent and cannot recover. The useful work happens before the present call.

Practical profiling at staff level means:
- Sampling over many frames, not one. One frame's profiler output is noise.
- Checking both CPU and GPU traces. Unity's Profiler, Unreal Insights, Godot's built-in profiler, RenderDoc, and PIX are your instruments.
- Identifying the first bottleneck, fixing only that, then profiling again. Fixing the second bottleneck while the first still dominates wastes time.
- Never profiling in debug builds. The overhead of assertions, bounds checks, and unoptimized IL can be 5-10x real cost.

### Input latency and where the fixed timestep adds it

Here is something most tutorials skip: the accumulator loop introduces a small, bounded amount of **input latency**.

Imagine the sim tick rate is 60 Hz (one tick per 16.67 ms) and the render rate is 144 Hz (one frame per 6.94 ms). When a player presses a button, the input is sampled at render time. But input is only *processed* at the next sim tick. In the worst case, the player pressed the button immediately after a tick completed. The input waits up to a full `fixed_dt` (16.67 ms) before the sim acts on it — and then the resulting state change takes another render cycle to appear on screen, plus display latency, plus the monitor's own pixel response time.

This is why competitive multiplayer games run their sim at high tick rates. CS2's servers run at 64 Hz (roughly 15.6 ms between ticks) with optional 128 Hz for higher-tier matchmaking. The lower the fixed_dt, the shorter the maximum wait between input and sim response. For a single-player platformer, 60 Hz sim is fine. For a reaction-time-critical shooter, 128 Hz or higher matters.

One refinement is to sample input *inside* the sim loop rather than outside it, so that inputs pressed during the accumulator's catch-up phase are processed at the correct tick rather than deferred to the next one. This shaves a fraction of a tick's worth of latency on average. Some engines do this; many don't bother.

### When to deliberately break the fixed-timestep rule

Staff-level judgment means knowing not just the canonical pattern but when the canonical pattern is the wrong tool.

**Case 1 — Simple games without networking or replays.**
A mobile puzzle game, a jam entry, a two-week prototype. If you never need determinism, adding the accumulator and a full state snapshot costs complexity for no benefit. A clean variable-timestep loop with correctly written math is the right call. Know the rule before you break it, but break it consciously.

**Case 2 — Physics stability with substeps.**
Rigid-body physics engines sometimes need more substeps at higher forces to prevent tunneling (fast objects passing through thin walls) or constraint explosions. A fixed global timestep is a floor, not a ceiling. You may run the physics solver at a higher frequency than your game logic — common in Unreal's Chaos physics, which supports sub-stepping independently of the game tick. This is two nested fixed-step loops, each with their own rate.

**Case 3 — Cross-platform floating point non-determinism.**
If you ship on multiple platforms, true bitwise determinism is very hard to guarantee. x86 and ARM have different FPU behavior. Compiler optimizations like fused multiply-add produce different results. If your replay or lockstep system requires bitwise identical output, you either use fixed-point arithmetic (integers only, no floats, deterministic by construction) or accept a small per-platform desync and build a reconciliation layer. Many modern games take the second path and use rollback netcode (GGPO-style) instead of lockstep. Rollback does not require determinism across platforms the same way — it requires only that each client can re-simulate its own history consistently, and the server arbitrates disagreements.

**Case 4 — VR and latency-critical rendering.**
In VR, dropping a frame causes visible judder and can cause motion sickness. The rendering loop must never block. Some VR engines use **asynchronous spacewarp** (ASW on Oculus, ATW on older hardware) to synthesize frames when the game misses its deadline, projecting the last rendered frame forward using head-pose data. In this world, the rendering rate is more important than the simulation rate. The sim may run at a lower frequency than the render, with the renderer filling in synthesized frames. This is the inverse of the typical desktop pattern.

**Case 5 — Visual-only systems.**
Particle emitters, screen-space effects, UI animations, and ambient environment details do not need to participate in the deterministic simulation at all. They can use the render delta, the real elapsed time, or even an independent timeline. Moving them out of the fixed-step sim reduces the cost of the sim tick and simplifies the state snapshot.

### Diagnosing timing bugs

The core diagnostic skill is mapping a symptom to a timing layer.

**"It moves faster on a faster machine."** Frame-rate dependent code. Something is multiplied by frame count, not time. Search for velocity updates that do not multiply by `dt`.

**"It jitters at high frame rate but is smooth at 60."** Fixed timestep without interpolation. The renderer is sampling committed sim state directly. Add the accumulator, snapshot previous state, lerp by alpha.

**"It jitters at exactly multiples of the sim tick rate (e.g., 120 Hz is smooth, 144 Hz jitters)."** This is a variation of the interpolation bug, but also watch for vertical sync interactions. At 144 Hz with a 60 Hz sim, alpha is not evenly distributed — some frames have nearly identical alpha values, producing what looks like periodic stutter. The fix is still interpolation, but ensure vsync is either off or matched to render rate, not to sim rate.

**"It was smooth in development but jitters in the shipped build."** Profiling changed the timing. Debug profiler overhead inflated frame times in development and masked the symptom. Profile the release build; find the actual frame budget breach.

**"Replay desyncs after 10 minutes."** Non-determinism in the sim. Look for: unseeded randomness, physics with variable substep counts, time-dependent branches (if `real_time > threshold`), `Dictionary` or `HashSet` iteration in non-deterministic order (common in C#), platform-specific float behavior. Bisect by recording the diverging tick number, then diff sim state at that tick across two runs.

**"Multiplayer desyncs only on one peer."** Same category, but often caused by one client running a different build or having a different physics material asset with slightly different coefficients. Versioning your simulation assets alongside your code is a production discipline, not a nice-to-have.

### Mentoring others on timing

At staff level you are not just a practitioner; you are a teacher. Timing bugs are especially hard to mentor around because the fix (add interpolation, separate sim from render) requires restructuring the loop — it's not a local change. Junior developers resist it because it looks like over-engineering when their game seems fine on their 60 Hz monitor.

Two framings that land well:

**The budget framing.** "The frame is a bill you pay at the end. I don't care how you spend it — physics, AI, rendering — but you will pay exactly one bill per frame period, and you cannot borrow from next frame." This makes frame time feel concrete and encourages developers to measure before adding features.

**The two-trains framing.** "Simulation and rendering are two trains on different schedules. The renderer is not allowed to ask the sim to slow down or speed up. The renderer's job is to read the last two known positions of each object and draw where they probably are right now." Once a developer visualizes it as two separate trains — not one train trying to do two jobs — the interpolation code writes itself.

For pull request reviews on timing-related code, always check: does this branch multiply by `dt` correctly? Does it snapshot state before mutation? Is the max frame time cap present? Is input sampled inside or outside the sim tick, and is the choice deliberate?

---

## The Workflow (copy this)

Use this procedure when you encounter or inherit any loop architecture.

1. **Identify what the frame loop does now.** Read it in full. Note: is there a fixed timestep? Is there interpolation? Is input sampled before or inside the sim? Write one sentence describing each of: input layer, sim layer, render layer.

2. **Profile at target frame rate and at an uncapped frame rate.** Run for 30 seconds each. Record: average frame time, 99th-percentile frame time, worst single frame. Do CPU and GPU separately if the profiler supports it.

3. **Classify any jitter you see.** Is it periodic (every N frames) or random? Does it correlate with sim tick boundaries? Does it appear only above a certain frame rate? Match the symptom to the diagnostic list above.

4. **Check for frame-rate dependent math.** Grep for velocity/force updates that do not multiply by `dt`. Pay special attention to drag, decay, spring, and lerp calls — these are common offenders. `lerp(current, target, factor)` per frame is frame-rate dependent; `lerp(current, target, 1 - pow(factor, dt))` is not.

5. **Add or audit the accumulator.** Confirm: `accumulator += min(frame_time, max_frame_time)`. Confirm: previous state is snapped before each tick. Confirm: alpha is computed and render uses interpolated state.

6. **Decide on sim tick rate deliberately.** Is this a competitive game? Consider 120+ Hz sim. Is it a casual mobile game? 30 Hz sim with smooth rendering is fine. Write a comment in the loop explaining the choice and the tradeoffs.

7. **Document non-deterministic systems explicitly.** If particles, audio timing, or UI animations use real time rather than sim time, mark them with a comment. This prevents future developers from accidentally depending on them for game-logic state.

8. **Write one replay test.** Record a 10-second input stream. Re-run it. Compare final positions. If they differ by more than floating point epsilon, you have a determinism bug. Fix it now or document why you are accepting it.

9. **Set up a frame-time budget spreadsheet.** List every major system: physics, AI, rendering, audio, networking. Assign a target ms budget to each. Track actuals weekly. This is not optional at staff level — it is how you prevent gradual budget creep.

10. **Communicate the architecture.** Write a one-page internal doc describing the loop, the tick rate, the interpolation scheme, and any deliberate rule breaks. New team members will touch this code. Give them a map.

---

## Produce the Artifact

The lesson handle asks you to do three things: diagnose the described bug, justify an architecture, and explain when you'd break the rule. Here is how to build that artifact as a written response you could give in a senior or staff interview, a code review, or a design document.

**Scenario:** "Our character movement gets jittery at high frame rate. It's fine on a 60 Hz monitor, but at 144 Hz it looks like the character is snapping between positions."

---

**Step 1 — State the timing cause precisely.**

The symptom is smooth at 60 Hz and jittery at 144 Hz with a snapping quality. This is the classic signature of a **fixed-timestep simulation without state interpolation**.

The simulation is running at 60 ticks per second. The renderer runs at 144 Hz, producing roughly 2.4 frames per sim tick. Because the renderer reads the most recently committed sim state (the last fully-computed position), the character's rendered position is frozen between ticks and then jumps at each tick boundary. The monitor samples these jumps faster than one per tick, making the snapping visible. At 60 Hz the render and sim are in lockstep, so the jumps coincide exactly with display refreshes and are invisible.

This is not a physics bug. It is a **sampling and presentation bug** — the sim produces correct positions, but the renderer is not interpolating between them.

---

**Step 2 — Justify the corrective architecture.**

The architecture that keeps simulation deterministic while presentation stays smooth is the **accumulator loop with state interpolation**:

- The simulation runs at a fixed tick rate (60 Hz is typical for most games; higher for competitive multiplayer). Every tick advances game time by exactly `fixed_dt`. This makes the sim deterministic: given the same input stream, the sim produces the same sequence of states regardless of render rate, hardware, or frame spikes.

- The renderer runs as fast as the hardware allows (or as fast as vsync permits). Before rendering, it computes `alpha = accumulator / fixed_dt`, which is the fractional progress between the last completed sim tick and the next one. It then lerps every rendered object's position (and rotation, and any other visible property) between its state at the previous tick and its state at the current tick.

- The simulation state must exist as two copies: `previous_state` and `current_state`. Before each sim tick, `previous_state` is overwritten with `current_state`. The lerp always has both endpoints.

This architecture decouples the two concerns. The sim sees only fixed-dt increments — it is immune to frame rate variation. The renderer sees a smooth continuous interpolation — it is immune to sim tick boundaries. A 240 Hz monitor with a 20 Hz sim would look perfectly smooth because every rendered frame would sample a slightly different alpha value.

The determinism enables replay systems (record the input stream per tick, replay it identically) and deterministic lockstep networking (all peers run the same sim; only inputs are transmitted).

---

**Step 3 — When to deliberately break this rule.**

The fixed-timestep interpolation architecture is not always the right answer. You would break it in the following situations, and you would do so on purpose and with documentation:

- **Simple games with no networking or replay requirements.** A game jam entry, a mobile idle game, a linear story game. The complexity cost of the accumulator and state snapshot is not justified. Use a clean variable-timestep loop with correctly written math.

- **When you need physics substeps for stability.** If you have fast-moving objects that tunnel through thin walls, the physics solver may need to run at 120 Hz internally even if the game tick is 60 Hz. You run two nested loops with different rates. The outer loop is still fixed; the inner physics loop subdivides further. This is not breaking the rule — it is applying it at two levels.

- **When cross-platform bitwise determinism is impossible.** If your game ships on x86 and ARM, or uses a language runtime that doesn't guarantee float behavior, replays and lockstep will desync. The right response is either to switch to fixed-point arithmetic (integers only, guaranteed determinism) or to accept non-determinism and use rollback netcode instead of lockstep. Rollback does not require all peers to produce identical floats — it requires each client to be consistent with itself and the server to arbitrate.

- **In VR or latency-critical contexts.** The render loop in VR must never block. If the sim tick causes a frame miss, the headset synthesizes frames (ATW/ASW), which can look worse than a lower-quality but on-time frame. Some VR games decouple the sim to run asynchronously from the render entirely, accepting occasional state lag for guaranteed render delivery.

- **For visual-only systems.** Particles, ambient weather, screen-space effects, and UI animations do not belong in the deterministic sim. They can safely use render time or real time. Keeping them out of the sim reduces the snapshot cost and simplifies state management.

---

This is your artifact. A technical interviewer or a senior code reviewer who reads it will see: you know the mechanism, not just the symptom; you can name the architecture by its components; you know when the pattern is wrong as well as when it is right. That is the difference between senior and staff.

---

## Pitfalls

1. **Forgetting to snapshot `previous_state` before mutating `current_state`.**
   Without the snapshot, you interpolate between current and current — which equals current — and jitter returns. The symptom looks identical to not having interpolation at all.
   *Fix:* Treat "copy current into previous" as the mandatory first line of every sim tick, enforced by code review checklist.

2. **Omitting the spiral-of-death guard (`max_frame_time`).**
   A single lag spike drives the inner loop to run many ticks, extending the frame, causing a larger spike, until the game hard-freezes. This shows up under load (asset streaming, shader compilation, GC) but not in profiling.
   *Fix:* Add `frame_time = min(frame_time, 0.25)` before the accumulator. Accept that the game slows down temporarily during spikes instead of freezing.

3. **Lerping rotation with `lerp` instead of `slerp`.**
   Linear interpolation of Euler angles or quaternion components produces incorrect results for large angular differences. The character appears to shrink or flip during interpolation.
   *Fix:* Use spherical linear interpolation (`slerp`) for all rotation interpolation. Most math libraries provide it.

4. **Interpolating things that should not be interpolated.**
   Physics triggers, hitboxes, damage zones — these must be checked against the *authoritative* sim state, not an interpolated render state. A bullet that appears to hit a wall at alpha 0.6 might have actually passed through it at the last tick.
   *Fix:* Interpolation is strictly a rendering concern. All game logic reads from `current_state`. Only the draw call reads from the interpolated render state.

5. **Using `Time.deltaTime` inside a fixed-update callback.**
   In Unity, `FixedUpdate` runs at a fixed rate, but `Time.deltaTime` inside it returns the *render* frame delta, not `Time.fixedDeltaTime`. Using it produces wildly wrong physics forces.
   *Fix:* Inside `FixedUpdate`, always use `Time.fixedDeltaTime`. Set a linter or code review policy to flag `Time.deltaTime` inside fixed-update methods.

6. **Profiling in development/debug builds and shipping with those numbers.**
   Debug builds can be 3-10x slower than release builds due to IL interpretation, bounds checks, and profiler hooks. A system that takes 2 ms in development might take 0.3 ms in shipping. Decisions made on debug numbers waste engineering effort.
   *Fix:* All performance budgeting decisions are made against profiled release builds. Development profiling is for relative comparisons, not absolute numbers.

7. **Setting the sim tick rate once and never revisiting it.**
   A game designed at 60 Hz sim with no networking might ship as a competitive title requiring 128 Hz. Retrofitting tick rate changes into a shipped codebase is painful.
   *Fix:* Expose the sim tick rate as a named constant or config value from day one. Verify that all sim math is parameterized on `fixed_dt`, not hardcoded to a specific value. Changing the constant should be a one-line edit.

8. **Treating all systems as belonging to the sim.**
   Particle effects, ambient sound triggers, and cosmetic animations do not need determinism. Putting them in the fixed sim inflates the snapshot cost and complicates state management for no gameplay benefit.
   *Fix:* Audit each system: does its output affect game outcomes? If not, run it on render time. Keep the sim small and fast; keep the sim snapshot shallow.

---

## Terms Used

- **Fixed timestep** — A loop design where the simulation always advances by exactly the same duration (`fixed_dt`) per tick, decoupling sim accuracy from render rate.
- **Accumulator** — A running total of unspent real time. Each frame adds elapsed real time to the accumulator; each sim tick subtracts `fixed_dt`. The remainder drives the interpolation alpha.
- **Alpha (interpolation parameter)** — A value between 0 and 1 representing fractional progress between the last committed sim state and the next. Computed as `accumulator / fixed_dt`.
- **State interpolation** — The act of blending between `previous_state` and `current_state` by alpha to produce a smooth render state between discrete sim ticks.
- **Previous state / current state** — Two snapshots of simulation-relevant data (positions, velocities, orientations). The sim always writes to `current_state`; `previous_state` is a snapshot taken just before each tick begins.
- **Spiral of death** — A failure mode where a lag spike causes many catch-up sim ticks, which extends the frame, which causes a larger lag spike, until the game freezes. Prevented by capping `frame_time`.
- **Max frame time cap** — An upper bound on how much real time a single frame is allowed to contribute to the accumulator. Typically 0.25 seconds.
- **Determinism** — The property that a simulation produces identical output for identical input, regardless of hardware, render rate, or external timing. Required for replays and deterministic lockstep.
- **Deterministic lockstep** — A multiplayer architecture where all peers run the identical simulation; only inputs are transmitted over the network. Requires determinism across all peers.
- **Rollback netcode (GGPO-style)** — A multiplayer architecture where each client predicts ahead, speculatively runs future frames, and rolls back and re-simulates when an authoritative input arrives that differs from the prediction. Does not require cross-platform bitwise determinism.
- **Fixed-point arithmetic** — Representing numbers as integers with an implicit decimal scale (e.g., integers in units of 1/1000). Deterministic across all platforms because there are no floating-point rounding differences.
- **Lerp (linear interpolation)** — Blend between value A and value B by a factor t: `result = A + (B - A) * t`. Correct for positions; incorrect for rotations (use slerp).
- **Slerp (spherical linear interpolation)** — Interpolation along the shortest arc between two orientations. Required for correct rotation blending.
- **Frame budget** — The total milliseconds available per frame at a target frame rate. At 60 fps, 16.67 ms. All CPU and GPU work must fit within it.
- **GPU-bound / CPU-bound** — A frame is GPU-bound if the GPU finishes after the CPU; CPU-bound if the CPU finishes after the GPU. Optimization should target the slower side.
- **Present wait** — The time spent at the end of a frame waiting for the display to accept the next buffer (vsync). Appears as idle time in profilers but is wall-clock time spent.
- **Input latency** — The delay between a physical input event and the corresponding visual change on screen. Composed of: input sampling delay, sim tick wait, render delay, display latency.
- **Sub-stepping** — Running a sub-system (typically physics) at a higher tick rate than the game loop, subdividing each game tick into multiple solver steps for stability.
- **Asynchronous spacewarp (ASW) / Asynchronous timewarp (ATW)** — VR runtime features that synthesize frames by projecting the last rendered frame forward using head-pose data when the game misses its frame deadline.
- **Replay system** — A game feature that records the input stream per sim tick and re-executes it through the deterministic simulation to reproduce past gameplay exactly.
- **Frame-rate dependent code** — Any logic that produces different results depending on how many times per second it runs, even when multiplied by delta time. Common in exponential decay, drag, and spring calculations.

---

## Going Deeper

**Practice before you leave this rung:**

1. Implement the full accumulator loop from scratch in any language. Write a test that runs the loop at three different simulated render rates (30, 60, 144) and verifies that the character reaches the same position (within epsilon) after 5 seconds of identical input. If they differ, you have a frame-rate dependent bug; find and fix it.

2. Add state interpolation. Render to a string or a CSV. Confirm that the rendered position advances smoothly even between sim ticks. Plot the rendered positions at 144 Hz against the sim positions at 20 Hz — you should see the rendered values tracing a smooth curve through the step function.

3. Implement a minimal replay: record the input stream for 3 seconds, replay it, compare the final position. If the replay desyncs, add a `seed` to any random calls and document what else needs to be deterministic.

4. Profile a real project you own (not a toy). Find the three most expensive CPU systems and the most expensive GPU pass. Write down their current ms cost and their acceptable budget. Track them again in two weeks.

5. Mentor one other person through the jitter bug diagnosis. Explain the two-trains framing. Watch where they get confused — that confusion will teach you where the concept is under-explained, and you will never have trouble explaining it again.

**Reading and reference:**

- "Fix Your Timestep!" by Glenn Fiedler (gafferongames.com) — the canonical source for the accumulator pattern. Read the original, not a summary.
- "Game Networking" by Glenn Fiedler — the series that follows, covering determinism, lockstep, and the move to prediction/rollback.
- "Understanding Unity's Fixed Update vs Update" (Unity blog) — Unity-specific but the concepts generalize.
- "Latency Compensating Methods in Client/Server In-game Protocol Design and Optimization" by Yahn Bernier (Valve) — the foundational paper on input latency and prediction in networked games.

---

This is the final rung. You have climbed from a blank screen to a running game loop, through input, physics, cameras, and state management, and now you understand the timing architecture that holds all of it together. The next stage of growth is not a rung — it is becoming the person who sets the rungs for others.

That means: writing the design documents that frame the problem before the code starts. Reviewing pull requests for frame-rate dependence and budget assumptions, not just correctness. Building profiling dashboards so the whole team can see the budget in real time. Mentoring junior developers through the two-trains mental model until they carry it without thinking.

Mastery in game development is not a state you arrive at. It is a posture you maintain — staying curious about why a number moved in the profiler, treating every stutter as a data point, and bringing the people around you up the ladder with you. The frame is a budget, the budget is a commitment, and the commitment is to the player on the other side of the screen who deserves sixty honest milliseconds.
