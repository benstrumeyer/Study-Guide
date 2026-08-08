# L06 — Fix Your Timestep: Fixed Updates, Accumulators, and Interpolation

> **The clock and the canvas should never share a heartbeat**: decouple how fast you simulate the world from how fast you paint it.

**Tier:** Intermediate  ·  **Lesson handle:** Write pseudocode for a fixed-timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render-time interpolation is for.

---

## Intuition

Imagine you are a chef running a soup kitchen. Every day at noon, without fail, you serve 500 bowls of soup. That is your fixed commitment — it does not matter whether it rained last night or the delivery truck was late this morning. The soup goes out at noon.

Now imagine a completely separate person: the dishwasher. She washes dishes as fast as she can. Some afternoons she finishes 300 loads; some slow afternoons, only 80. Her speed fluctuates with the day. But crucially, the dishwasher's pace has no effect on whether the soup goes out at noon. The two operations are independent.

That is what a fixed-timestep game loop does. Your physics simulation, your AI logic, your collision detection — these are the soup. They run at a fixed, metronomic rate, every 16.67 ms, every 20 ms, whatever you choose. Your renderer — the dishwasher — runs as fast as the hardware allows, painting frames whenever it gets a chance.

In L05 you learned to multiply every movement by delta time so the game runs at the same apparent speed on slow and fast machines. That was a big improvement over the naive "move ten pixels per frame" loop you started with. But delta time alone has a subtle problem: if a frame takes 50 ms instead of 16 ms, you multiply all your physics by a large number. Floating-point arithmetic compounds over large multipliers in ways that can make your simulation drift, jitter, or even blow up. Physics engines especially hate this — a collision solver that was tuned with steps of 16 ms can behave completely differently when handed a single step of 200 ms.

The fix is to stop feeding physics arbitrary-sized bites. Give it fixed bites, always the same size, and manage the leftovers yourself. That management is the accumulator pattern.

---

## What's Actually Happening

### The Core Problem with Variable Steps

Let us be concrete. You have a bouncing ball governed by a velocity and a gravity constant. Each frame you do:

```
velocity += gravity * dt
position += velocity * dt
```

On a 60 Hz monitor, `dt` is around 0.0167 seconds. On a frame that hitches to 100 ms, `dt` is 0.1 seconds. The ball gets a single enormous kick instead of six small, measured ones. The result might be a slightly different bounce height, a tunneled collision, or — in extreme cases — an object that shoots through a wall because it teleported past it in one giant step.

Determinism is also destroyed. Two clients running the same simulation but at different frame rates will diverge. Replays break. Peer-to-peer multiplayer becomes a nightmare.

### The Accumulator Pattern

The insight is simple: time accumulates. You have a bucket labeled "unprocessed time." Every frame, you pour the real elapsed wall-clock time into the bucket. Then you drain the bucket in fixed-size gulps, running one simulation step per gulp, until there is less than one full gulp left.

Here is the logic step by step:

1. At the start of every frame, measure how much wall-clock time has passed since the last frame. Call this `frame_time`.
2. Add `frame_time` to a running total called `accumulator`.
3. While `accumulator >= fixed_dt`, run one simulation step with `fixed_dt`, then subtract `fixed_dt` from the accumulator.
4. Now render, passing the renderer the current state plus however much leftover time is sitting in the accumulator.

The simulation only ever sees `fixed_dt`. It does not know or care what the monitor is doing. If the machine is fast and frames take 8 ms, the accumulator often will not even have enough for one step — the simulation runs every other frame. If the machine is slow and frames take 50 ms, the simulation might run three steps in a single frame to catch up. Either way, the physics receives identical inputs every time.

### Why Physics Prefers Fixed Steps

Numerical integration methods — Euler, Verlet, Runge-Kutta — are all derived under the assumption of a consistent step size. When you tune spring stiffness, restitution coefficients, or constraint solvers, you are implicitly tuning them against a specific `dt`. Change `dt` and the tuned constants no longer produce the same behavior. Fixed timestep means "my physics is always solved at the same step size I tuned it for."

There is also the collision-detection story. Continuous collision detection (CCD) is expensive, so most games use discrete checks at each step. Smaller, consistent steps mean less distance traveled per step, which means fewer tunneling events. A fixed step of 20 ms gives you a ceiling on how far any object can travel before you check again.

### The Spiral of Death

The accumulator pattern has one deadly failure mode: if a single frame takes longer than `fixed_dt`, the simulation must run multiple steps to catch up. Each of those steps might themselves be expensive. If the machine is consistently too slow to run even one step in real time, the accumulator grows without bound — the game falls further and further behind, running more and more simulation steps per frame, making each frame slower, growing the deficit further. This is the **spiral of death**.

The fix is a cap on `frame_time`. If the raw elapsed time exceeds some threshold — say 250 ms — you clamp it to that threshold. The game will appear to slow down or "pause" briefly during a hitch, but it will not death-spiral. Choosing the cap is a judgment call: 250 ms is a common choice, roughly four frames at 15 fps.

```
frame_time = min(elapsed, MAX_FRAME_TIME)  // cap before adding to accumulator
accumulator += frame_time
```

This is a pragmatic lie: you are telling the simulation "at most this much time has passed," even when the real world disagrees. For most games this is the right tradeoff. A brief subjective pause is far better than a runaway simulation that makes the game unresponsive.

### Interpolation at Render Time

Here is the subtle part that trips most people up.

After the accumulator loop drains as many full steps as it can, there is a remainder — some fractional time between 0 and `fixed_dt` — still sitting in the accumulator. The renderer is about to paint a frame, but the simulation state it has is from the *last completed step*, not from the current wall-clock moment.

On a 60 Hz monitor with a fixed step of 20 ms (50 Hz), the simulation is slightly behind reality at render time — by exactly that remainder. If you just paint the last simulation state, objects will appear to stutter: they jump in discrete 20 ms hops instead of moving smoothly.

The solution is **linear interpolation** between the previous simulation state and the current simulation state, using the remainder as the blend factor:

```
alpha = accumulator / fixed_dt   // a value in [0, 1)
render_position = lerp(previous_position, current_position, alpha)
```

You are asking: "If the simulation were partway through its next step, where would this object be?" The answer is an interpolated position that lives between two known-good simulation states. The renderer paints this interpolated position, and the result looks perfectly smooth even though the simulation is ticking slower than the screen.

This is not prediction — you are not guessing where the object will go. You are smoothing between two states you have already computed. It is retrospective blending.

For this to work you must keep **two copies of simulation state**: `previous` (the state before the last step) and `current` (the state after the last step). At the start of each simulation step, copy `current` into `previous`.

### A Note on Extrapolation vs Interpolation

Some implementations use **extrapolation** instead: they predict forward from the current state using the current velocity. Extrapolation is simpler to implement (you only need one copy of state), but it introduces a one-step visual artifact when a collision happens — the object briefly appears at a predicted position that never actually existed, then snaps back. Interpolation is always correct; extrapolation is an approximation. For anything that moves predictably and smoothly, extrapolation can look fine. For physics with sudden velocity changes, stick to interpolation.

### Fixed Timestep in Real Engines

**Unity** uses `FixedUpdate()` for physics. It runs on a configurable `Fixed Timestep` (default 0.02 seconds, i.e. 50 Hz), driven by exactly this accumulator pattern internally. `Update()` runs once per rendered frame and receives variable delta time. The Unity physics engine (PhysX) only ever sees the fixed step. Interpolation is handled per-rigidbody via the `Rigidbody.interpolation` setting, which Unity applies automatically based on the previous and current physics transforms.

**Godot** separates `_physics_process(delta)` (fixed rate, default 60 Hz) from `_process(delta)` (every render frame). The engine runs the accumulator internally. Godot 4 introduced physics interpolation as a project setting that handles the lerp automatically.

```gdscript
func _physics_process(delta: float) -> void:
    velocity.y += gravity * delta
    position += velocity * delta
```

**Unreal Engine** has a fixed tick option per actor and subsystem, though by default actors tick at variable rate. Physics is handled by Chaos (Unreal 5+) with its own sub-stepping configuration.

The pattern is engine-agnostic. Whether you implement it yourself in a custom engine or configure it in an existing one, the logic is the same.

---

## The Workflow (copy this)

Follow these steps when implementing a fixed-timestep loop from scratch, or when auditing an existing loop:

1. **Choose your fixed step.** Common values: 50 Hz (20 ms), 60 Hz (16.67 ms), 120 Hz (8.33 ms). Match it to the physics tuning requirements, not the monitor refresh rate. Physics at 50 Hz is usually indistinguishable from 60 Hz visually once interpolation is applied.

2. **Declare your state variables.** You need: `accumulator` (starts at 0), `previous_state` and `current_state` (both initialized to starting world state), and a `last_time` timestamp.

3. **At the top of each frame,** measure `frame_time = now() - last_time`. Update `last_time = now()`.

4. **Cap frame_time** to prevent spiral of death: `frame_time = min(frame_time, 0.25)`.

5. **Add to accumulator:** `accumulator += frame_time`.

6. **Drain the accumulator in a while loop:**
   ```
   while accumulator >= fixed_dt:
       previous_state = current_state
       simulate(current_state, fixed_dt)
       accumulator -= fixed_dt
   ```

7. **Compute interpolation factor:** `alpha = accumulator / fixed_dt`.

8. **Render using interpolated state:** `render(lerp(previous_state, current_state, alpha))`.

9. **Test deliberately.** Cap your frame rate artificially to 15 fps and verify the game still plays correctly (slow, but not broken). Then uncap and verify it plays identically at 200 fps. The simulation outcome should be the same on both.

10. **Audit what lives in which loop.** Physics, AI decisions, networking sends, and gameplay state mutations belong in the fixed-step loop. Animations, particle effects, audio volume, and UI updates can often live in the render loop with variable delta time — or be interpolated like physics.

---

## Produce the Artifact

The lesson handle asks you to write pseudocode for a fixed-timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render-time interpolation is for.

Here is how to produce it. Write this out — in a notebook, a comment block, a whiteboard, anywhere — without looking back at this lesson:

```
FIXED_DT = 1.0 / 60.0      // 60 Hz simulation
MAX_FRAME_TIME = 0.25       // spiral-of-death cap

accumulator = 0.0
previous_state = initial_state()
current_state  = initial_state()
last_time      = now()

loop forever:
    // --- measure real elapsed time ---
    current_time = now()
    frame_time   = current_time - last_time
    last_time    = current_time

    // --- cap to prevent spiral of death ---
    frame_time = min(frame_time, MAX_FRAME_TIME)

    // --- accumulate ---
    accumulator += frame_time

    // --- drain accumulator in fixed steps ---
    while accumulator >= FIXED_DT:
        previous_state = current_state
        update(current_state, FIXED_DT)
        accumulator -= FIXED_DT

    // --- interpolate and render ---
    alpha = accumulator / FIXED_DT          // in [0, 1)
    blended = lerp(previous_state, current_state, alpha)
    render(blended)
```

Now write your explanation of the interpolation in your own words. A good answer covers three points:

- **Why it exists:** after the while loop, there is leftover time in the accumulator. The simulation has not stepped forward to cover that time yet. If you render the raw `current_state`, objects will appear to stutter because they only jump forward in discrete simulation steps.
- **What it does:** it blends between the state before the last step (`previous_state`) and the state after the last step (`current_state`) using the leftover fraction of `fixed_dt` as the blend weight. The result is a position that appears to be partway through what would be the next step.
- **What it is not:** it is not predicting the future. Both `previous_state` and `current_state` are already computed, deterministic simulation states. The lerp is purely a visual smoothing operation. The simulation itself is unaffected.

If you can write those three points clearly without notes, you own this concept.

---

## Pitfalls

**1. Putting gameplay logic in the render path.**
It is tempting to write `if input_pressed: player.velocity += something` inside the render loop, outside the fixed-step while loop. This means input gets applied at variable rates, making the game behave differently at different frame rates.
*Fix:* Collect input before the while loop (poll once per real frame), then consume it inside `update()`. Input state is read once, simulation applies it at the fixed rate.

**2. Forgetting to save previous_state before simulating.**
If you overwrite `current_state` without first copying it to `previous_state`, your lerp has nothing valid to blend from. The result is visual snapping or garbage interpolated positions.
*Fix:* The first line inside the while loop, always, is `previous_state = current_state`.

**3. Interpolating state that should not be interpolated.**
Health bars, score displays, ammo counts — these are discrete values that should snap, not smoothly float between integer values. Lerping score from 99 to 100 over 16 ms looks wrong.
*Fix:* Only interpolate continuous spatial quantities: positions, orientations, velocities if needed for visual effects. Discrete game state always displays as `current_state`.

**4. Choosing too small a fixed step without profiling.**
If `FIXED_DT` is 2 ms and frames take 16 ms, you run eight simulation steps per frame. If each step is expensive, you have multiplied your simulation cost by eight. The spiral of death is harder to trigger with the cap, but you can still chronically overspend on simulation time.
*Fix:* Profile your simulation step time. A fixed step of 16–20 ms is usually sufficient for most games. Only go higher if you specifically need it (fast projectile collision, high-fidelity ragdolls).

**5. Not capping frame_time.**
Without the cap, a single 2-second hitch (alt-tab, OS swapping, disk stall) will cause the accumulator to try to run 120 simulation steps in a row on the next frame, potentially crashing, corrupting state, or hanging for several seconds.
*Fix:* Always apply `frame_time = min(frame_time, MAX_FRAME_TIME)` before adding to the accumulator.

**6. Rendering with current_state directly instead of the blended state.**
This is the most common "works but looks slightly wrong" mistake. The game appears to stutter subtly, especially noticeable with slow-moving objects on high-refresh monitors.
*Fix:* Always compute `alpha` and always render the interpolated state. Even at 60 Hz simulation / 60 Hz monitor, the accumulator rarely lands exactly at zero, so there is almost always a nonzero alpha.

**7. Accumulating time before input collection.**
Some loop structures poll input after the accumulator drain, meaning the input that arrives at time T is not processed until T + fixed_dt at earliest, adding inconsistent latency.
*Fix:* Poll input at the very top of the frame, before measuring `frame_time` or modifying the accumulator, so it is available the moment the next simulation step begins.

---

## Terms Used

- **Fixed timestep** — A simulation step duration that never changes. Physics and game logic always advance by exactly this amount, regardless of frame rate.
- **Accumulator** — A running total of wall-clock time not yet consumed by simulation steps. Filled by real elapsed time, drained by fixed-size simulation steps.
- **frame_time** — The real elapsed wall-clock time between the start of the previous frame and the start of the current frame. Measured once per rendered frame.
- **fixed_dt** — The fixed step duration fed to each simulation step. Typically 1/60, 1/50, or 1/120 of a second.
- **Spiral of death** — The feedback loop where slow frames cause more simulation steps, making frames slower, requiring even more steps, until the game becomes unresponsive.
- **MAX_FRAME_TIME cap** — A maximum value for frame_time, preventing the accumulator from growing unboundedly during hitches. A common value is 0.25 seconds.
- **Previous state / current state** — The two simulation snapshots kept for interpolation. `previous_state` is the world before the most recent fixed step; `current_state` is after it.
- **Alpha (blend factor)** — The value `accumulator / fixed_dt`, always in [0, 1), representing how far into the next simulation step the real clock has advanced. Used as the lerp weight.
- **Interpolation (render-time)** — Blending between `previous_state` and `current_state` using `alpha` to produce a visually smooth rendered position between two known simulation states.
- **Extrapolation** — Predicting a future state beyond `current_state` using velocity. Simpler than interpolation but introduces visual artifacts on sudden velocity changes.
- **Determinism** — The property that the same inputs produce the same simulation outputs, regardless of frame rate or machine speed. Fixed timestep is a prerequisite for determinism.
- **Numerical integration** — The mathematical process of advancing a simulation state forward in time using discrete steps. Common methods: Euler, semi-implicit Euler, Verlet, Runge-Kutta.
- **Tunneling** — A collision-detection failure where a fast-moving object passes through a thin obstacle between steps because it was on one side at step N and the other side at step N+1.
- **Discrete collision detection** — Checking for overlaps only at each simulation step boundary, as opposed to continuous collision detection which checks along the swept path.

---

## Going Deeper

Before moving on to L07, do these three things:

**1. Implement the loop yourself.** Take your L05 project — the one with delta time working — and replace the naive loop with the accumulator pattern. Artificially slow your simulation step (add a busy-wait or a sleep) and verify the game does not spiral. Then verify interpolation is working by deliberately setting your simulation to 10 Hz and running the renderer uncapped: objects should move smoothly, not stutter.

**2. Read Glenn Fiedler's "Fix Your Timestep!" article.** This lesson is named after it. Fiedler is the originator of the accumulator pattern as a widely-known game-dev idiom and his original article (gafferongames.com, circa 2004, still current) walks through the same ideas with additional depth on integration methods. Reading it after this lesson will feel like reviewing, not learning — which is the right order.

**3. Decide what belongs in which loop for your game.** Sit down with your game's feature list and classify every system: fixed-step or variable-step? The rule of thumb: anything that affects gameplay outcomes goes in the fixed step. Anything purely visual can go in the variable render loop. In practice the line blurs — animations driven by physics state need to read from the interpolated position. Make a deliberate choice and document it.

Once you have the accumulator loop running and interpolation producing smooth visuals, you are ready for Rung 7. Up until now, the loop has been computing a world state and handing it off to the renderer as a black box. L07 opens that box: **What the Renderer Eats**. You will learn what actually travels from your simulation into the graphics pipeline — transforms, mesh data, material parameters, draw calls — and how the structure of that data determines not just what appears on screen but how fast it gets there. The fixed-timestep loop you just built is the engine; the renderer is what turns its output into light.
