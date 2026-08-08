# L03 — Why Naive Euler Explodes, and How a Fixed Timestep Tames It

> **The hidden energy thief**: Explicit Euler doesn't conserve energy — it quietly *adds* energy on every step, and that slow leak eventually turns a peaceful spring into an explosion. Semi-implicit Euler plugs the leak, and a fixed timestep makes everything reproducible and fair.

**Tier:** Novice  ·  **Lesson handle:** Refactor the rung-2 simulation to run on a fixed timestep with an accumulator and semi-implicit Euler, rendering with interpolation between ticks, so a bouncing/spring system stays stable and looks smooth at any frame rate.

---

## Intuition

Imagine you're filling a bathtub. Every second, you check how full it is, note the current flow rate, and calculate how much water came in during that second. Then you update your ledger. Simple enough.

Now imagine the flow rate *changes* during that second — the tap was being turned. You measured the rate at the *start* of the second and assumed it stayed constant. That's explicit Euler. For calm water at a steady trickle, the error is tiny. But if the flow rate is reactive — say the tap responds to water pressure, which is what a spring does — then your approximation is always slightly wrong in the direction that makes the pressure *higher* than it should be. Next second, even higher. The tub overflows. That's the energy explosion.

Semi-implicit Euler is a tiny change in ordering: before you calculate the new water level, you first update your estimate of the *current* flow rate, and *then* use that updated rate. You're still approximating, but you're approximating from a slightly better position. The error no longer systematically adds energy — instead it distributes the error in a way that roughly conserves it. Tub stays full without overflowing.

The fixed timestep is a different fix to a different problem. Suppose every second you check the tub, but sometimes you're distracted and it's been 0.3 seconds, sometimes 2.1 seconds. Your flow-rate formula was calibrated to one-second steps. A 2.1-second step isn't just a bigger version of a 1-second step — it's a different operation entirely, and for a nonlinear system like a spring it produces different (wrong) results. You'd need a consistent drum beat, a fixed metronome tick, to keep the physics honest.

The accumulator pattern is the scheduling trick that makes the fixed tick work even when your frame rate is wobbly. Real time dribbles in at irregular intervals; the accumulator banks it up and pays it out in exact fixed-size installments. Any left-over change (the partial tick you couldn't fill yet) is noted and used to blend the last two physics states for rendering, so motion looks smooth even though it's computed in discrete jumps.

---

## What's Actually Happening

### The Energy Problem with Explicit Euler

In L02 you learned explicit Euler:

```
// explicit Euler
acceleration = force / mass
velocity     = velocity + acceleration * dt
position     = position + velocity_OLD * dt
```

The key word is `velocity_OLD`. You advance the position using the velocity that existed *before* this step. For a spring — where force depends on position, which you're about to change — this means you're always using slightly stale information.

The mathematical consequence: explicit Euler for a simple spring (F = -k·x) is equivalent to multiplying the state by a matrix whose eigenvalues have magnitude *greater than one*. Eigenvalue magnitude > 1 means the system grows over time. That growth is not noise, not floating-point drift — it is a systematic, guaranteed energy injection baked into the method.

How fast does it blow up? It depends on `k * dt²`. A stiff spring with k = 1000 and dt = 0.016 (60 fps) gives k·dt² ≈ 0.26, which means you'll see the spring slowly gain amplitude. Reduce dt to 0.001 and the product is 0.001 — stable. This is why game developers sometimes "fix" explicit Euler by just running it at a very small timestep. It works, but it's expensive, and you're treating symptoms rather than the cause.

### Semi-Implicit (Symplectic) Euler

The fix is embarrassingly small:

```
// semi-implicit Euler (symplectic Euler)
acceleration = force / mass
velocity     = velocity + acceleration * dt   // same as before
position     = position + velocity_NEW * dt   // <-- use the JUST-UPDATED velocity
```

One word changed: `velocity_OLD` became `velocity_NEW`. You integrate velocity first, then immediately use the new velocity to advance position.

Why does this work? Symplectic Euler is a first-order *symplectic integrator*. "Symplectic" is a term from geometric mechanics that means the integrator preserves a particular mathematical structure of the equations of motion — the one responsible for energy conservation. It doesn't conserve energy *exactly* (you'll see very slow oscillation in total energy over long runs), but the oscillation is bounded. Energy doesn't leak in or leak out; it wobbles. For a game, that's perfectly fine. Springs bounce forever without growing. Orbits stay orbits.

This is worth pausing on. Semi-implicit Euler is *not* more accurate than explicit Euler in the sense of having lower local error per step — both are first-order methods. But it is far more *stable* for oscillatory systems. Stability and accuracy are different axes. You can have a method that's locally very accurate but globally unstable (it explodes). You want both, but for real-time games, stability usually wins over accuracy.

### The Variable-dt Problem

Your rung-2 code probably passes `dt` directly from the frame time: the time the last frame took to render. This feels natural — it lets physics "keep up" with whatever frame rate you're running at. But it creates several problems:

**Problem 1 — Reproducibility.** The same inputs on two machines with different frame rates will produce different physics outcomes. If you're using deterministic lockstep networking, this is catastrophic. Even for single-player, it makes debugging almost impossible: the bug you saw yesterday at 60 fps doesn't repro today at 144 fps.

**Problem 2 — Stability depends on dt.** Every numerical integrator has a stability envelope — a range of dt values it can handle. Outside that range, results become garbage or explosive. A frame rate hitch (e.g., a garbage collection pause) can spike dt briefly to 0.3 seconds, which for a stiff spring with symplectic Euler is still enough to blow the simulation. The larger the spike, the more likely the destabilization.

**Problem 3 — Non-linear scaling.** Many physics phenomena don't scale linearly with time. Collision resolution, constraint solving, impulse application — all of these assume a specific timestep granularity. A dt of 0.1 is not "five times worse" than 0.02; it's qualitatively different physics.

**Problem 4 — Tunneling.** A fast-moving object with a variable-dt simulation can pass clean through a thin wall in a single step if that step happened to be a long one. Fixed-step physics limits the maximum distance an object can travel per step.

### The Fixed Timestep

The solution is to divorce physics time from render time. Physics runs on its own fixed tick — say, 60 Hz or 120 Hz — regardless of how fast the GPU is painting frames. The fixed tick is chosen to be small enough that the integrator stays stable for all the objects in your simulation.

```
FIXED_DT = 1.0 / 60.0   // 60 physics steps per second
```

Simple, but now you have a mismatch: the graphics subsystem might call your update 144 times per second, or 30 times per second, or with wildly irregular intervals. You need something to mediate.

### The Accumulator Pattern

The accumulator is a small variable that tracks "unspent" real time:

```
accumulator = 0.0

each frame:
    frame_time = time since last frame (capped — see Pitfalls)
    accumulator += frame_time

    while accumulator >= FIXED_DT:
        physics_step(FIXED_DT)
        accumulator -= FIXED_DT

    alpha = accumulator / FIXED_DT   // leftover fraction: 0..1
    render_state = lerp(previous_state, current_state, alpha)
    render(render_state)
```

Walk through it slowly. Suppose FIXED_DT is 16.67 ms (60 Hz physics). Your game is running at 144 fps, so frames are about 6.9 ms apart. The accumulator collects real time. After the first frame: accumulator = 6.9 ms — not enough for a physics tick, so no tick runs. After the second frame: accumulator = 13.8 ms — still not enough. After the third frame: accumulator = 20.7 ms — enough! One tick runs (consuming 16.67 ms), leaving 4.0 ms in the accumulator. And so on. Physics ticks happen roughly every 2-3 render frames.

```mermaid
flowchart TD
    A["Frame renders,<br/>frame_time measured"] --> B["accumulator += frame_time<br/>(clamped to MAX_FRAME_TIME)"]
    B --> C{"accumulator >= FIXED_DT?"}
    C -->|Yes| D["previous = current<br/>current = physics_tick(current, FIXED_DT)"]
    D --> E["accumulator -= FIXED_DT"]
    E --> C
    C -->|No| F["alpha = accumulator / FIXED_DT"]
    F --> G["render_state = lerp(previous, current, alpha)"]
```
*The accumulator drains real time in fixed-size ticks, then interpolates the leftover fraction for rendering.*

Now the slow case. Game drops to 20 fps: frames are 50 ms apart. After one frame: accumulator = 50 ms. The while loop runs three times (consuming 16.67 * 3 = 50.0 ms), leaving nearly zero. Physics runs three ticks in one render frame. That's fine — it just means the CPU is doing a bit more physics work that frame.

### The Spiral of Death (and How to Stop It)

The spiral of death is what happens when physics is *so slow* that catching up takes longer than the frame itself, causing the next frame to be even longer, requiring even more catch-up work, until the game freezes.

Example: physics tick takes 8 ms. Frame takes 30 ms. Accumulator = 30 ms → three ticks run → 24 ms of physics work → frame now takes 54 ms → accumulator = 54 ms → three more ticks → 78 ms → ...

The fix is simple: cap the `frame_time` you add to the accumulator. If a frame takes more than, say, 250 ms, clamp it to 250 ms. The simulation will slow down (run in slow motion) rather than spiral. Slow motion is recoverable; a spiral is not.

```
frame_time = min(actual_frame_time, MAX_FRAME_TIME)  // MAX_FRAME_TIME = 0.25 seconds
accumulator += frame_time
```

This is a deliberate design choice: on extreme slowdowns, physics time slows down rather than death-spiraling. Players notice slowdown; they don't recover from a frozen game.

### Decoupling Simulation Rate from Render Rate

After the accumulator loop, your physics state represents the world at the start of the next (not-yet-run) tick. There's `alpha` worth of a tick of real time that hasn't been simulated yet. The rendered frame will be displayed slightly *ahead* of where physics currently is.

If you render the current state directly, motion will appear subtly jerky — a symptom called *temporal aliasing*. The physics is fine, but the rendering samples it at uneven intervals relative to the physics grid.

The fix is to keep track of *two* states: the state at the end of the most recent completed tick (`current_state`) and the state at the end of the tick before that (`previous_state`). Then render a linearly interpolated blend:

```
rendered_position = lerp(previous_position, current_position, alpha)
```

This produces a rendered position that is `alpha` of the way between two physics ticks — which is exactly where time is right now relative to the physics grid. The result is visually smooth motion at any frame rate, even if physics is ticking at a much lower rate than the display.

Note: you are rendering a position that is *in the past* by up to one physics tick (at most FIXED_DT seconds behind real time). For 60 Hz physics that's 16.67 ms. For most games, imperceptible. For competitive shooters, it matters and more sophisticated techniques (extrapolation, input prediction) are used, but that's well beyond this rung.

#### Extrapolation as an Alternative

Some implementations extrapolate forward instead of interpolating backward:

```
rendered_position = current_position + current_velocity * alpha * FIXED_DT
```

This renders at a position *ahead* of the last tick rather than between the last two. It removes the one-tick latency but can create visible artifacts if the prediction is wrong (e.g., a ball passes through a wall for one frame). For most game types, interpolation is safer and more common.

### Saving Previous State

To interpolate you need to save the previous state before advancing. This is typically a shallow copy of position and velocity (and rotation, angular velocity, etc.) at the start of each physics tick:

```
each physics tick:
    previous_state = copy(current_state)
    integrate(current_state, FIXED_DT)
```

For a simple particle this is two floats (or vectors). For complex objects with many joints and constraints, this can be more, but the principle is the same.

---

## The Workflow (copy this)

1. **Define your fixed timestep constant.** Start with `FIXED_DT = 1.0 / 60.0`. You can tune this later; just make it a named constant, not a magic number.

2. **Add an accumulator variable.** Initialize it to `0.0` at simulation start. It lives at the same scope as your simulation state (not inside the frame loop).

3. **Capture frame time at the top of each frame.** Subtract the current time from the last-frame timestamp. Store in `frame_time`. Cap it: `frame_time = min(frame_time, 0.25)`.

4. **Bank the time.** `accumulator += frame_time`.

5. **Drain the accumulator with fixed ticks.** In a `while accumulator >= FIXED_DT` loop: save `previous_state`, run one physics tick using semi-implicit Euler and `FIXED_DT`, then subtract `FIXED_DT` from the accumulator.

6. **Inside the physics tick, use semi-implicit Euler.** Compute acceleration from all forces, update velocity first, then update position using the new velocity.

7. **Compute alpha.** `alpha = accumulator / FIXED_DT`. This is a float in [0, 1).

8. **Interpolate for rendering.** Use `alpha` to blend `previous_state` and `current_state` for every rendered property (position, rotation, etc.).

9. **Render the interpolated state.** Never render `current_state` directly — always the blend.

10. **Verify stability.** Test your spring/bouncer at several frame rates (30 fps, 60 fps, 144 fps, uncapped). The physics behavior should be identical across all of them. The motion should look smooth in all cases.

---

## Produce the Artifact

Your rung-2 simulation had a particle or body on a spring, integrated with explicit Euler, using the raw frame delta for `dt`. Here is the full refactor, step by step.

### Step 1 — Restructure your state

You need to track two copies of your simulation state:

```
// Pseudocode — adapt to your language/engine
struct State {
    position: Vec2
    velocity: Vec2
}

previous: State
current:  State
accumulator: float = 0.0
FIXED_DT: float = 1.0 / 60.0
```

Initialize both `previous` and `current` to your starting conditions.

### Step 2 — Rewrite the physics tick as a pure function

Extract your integration into a function that takes a state and a fixed dt and returns (or mutates into) the next state:

```
function physics_tick(state: State, dt: float) -> State:
    // Spring toward origin: F = -k * position - damping * velocity
    spring_k    = 50.0
    damping     = 0.5
    mass        = 1.0

    force       = -spring_k * state.position - damping * state.velocity
    acceleration = force / mass

    // Semi-implicit Euler: velocity first, then position
    new_velocity = state.velocity + acceleration * dt
    new_position = state.position + new_velocity * dt   // <-- new_velocity, not old

    return State { position: new_position, velocity: new_velocity }
```

Notice: `new_position` uses `new_velocity`. That's the entire difference from explicit Euler.

### Step 3 — Rewrite the frame loop

```
last_time = current_time()

function on_frame():
    now        = current_time()
    frame_time = now - last_time
    last_time  = now

    // Clamp to avoid spiral of death
    frame_time = min(frame_time, 0.25)

    accumulator += frame_time

    while accumulator >= FIXED_DT:
        previous = current                      // save state before advancing
        current  = physics_tick(current, FIXED_DT)
        accumulator -= FIXED_DT

    // Interpolate for rendering
    alpha = accumulator / FIXED_DT
    render_position = lerp(previous.position, current.position, alpha)

    draw_particle(render_position)
```

### Step 4 — Stress test it

**Test 1 — Frame rate independence.** Lock your frame rate to 30 fps, then 144 fps, then uncapped. Observe the spring over 10 seconds. The amplitude and frequency should be visually identical.

**Test 2 — Stability under load.** Increase spring stiffness (`spring_k`) to 500 or 1000. With explicit Euler and a 60 fps dt, this would explode almost immediately. With semi-implicit Euler and a 60 Hz fixed tick, it should stay stable (though it'll oscillate very fast).

**Test 3 — Spike simulation.** Manually set `frame_time = 0.5` for one frame (pretend a hitch happened). The accumulator should drain cleanly (running multiple ticks), and after the spike the simulation should continue normally — not explode.

**Test 4 — Smoothness check.** Disable interpolation (render `current.position` directly) and compare to rendering the interpolated position. At high physics rate and low render rate, the direct-render version will stutter visibly; the interpolated version will appear smooth.

If all four tests pass, you have produced the artifact for this rung.

---

## Pitfalls

1. **Using `velocity_OLD` in the position update.**
   The most common mistake. After refactoring from explicit to semi-implicit Euler, forgetting to change `position += velocity_old * dt` to `position += velocity_new * dt` means you've changed nothing. Copy the integrator template from this lesson verbatim and verify the order.
   *Fix:* Always write the velocity update before the position update in your code, and make sure the position update references the variable you just wrote to, not the variable you read from.

2. **Not capping frame_time before adding to the accumulator.**
   If your game pauses (e.g., you alt-tab, the OS suspends the process, or a load screen blocks for two seconds), `frame_time` can be enormous. The accumulator will demand hundreds of physics ticks, each potentially taking milliseconds, locking the game for seconds and then rendering a state that's been physics-advanced by the full two-second gap.
   *Fix:* `frame_time = min(frame_time, 0.25)` (or whatever your chosen max is). Accept that physics slows down during extreme hitches rather than trying to catch up.

3. **Rendering `current_state` directly without interpolation.**
   This produces jitter at any frame rate that doesn't divide evenly into the physics rate. It's subtle at 60 fps physics / 60 fps render, but obvious at 120 fps render with 60 fps physics.
   *Fix:* Always compute `alpha` and lerp between `previous_state` and `current_state` before drawing. If you temporarily skip this for debugging, leave a large comment so you remember to restore it.

4. **Forgetting to copy `previous_state` inside the accumulator loop, not outside.**
   If you copy `previous = current` before the while loop (a common instinct), `previous` will always hold the state from before any ticks ran this frame, not the state from the tick immediately before the last tick. With many ticks per frame, the interpolation will jump erratically.
   *Fix:* The copy must be the very first line inside the `while` loop body, executed once per tick.

5. **Applying forces with the wrong timestep.**
   If you have "impulse" code that was written assuming a variable dt — e.g., `velocity += jump_force * dt` triggered by a keypress — and now `dt` is fixed, you might accidentally scale the impulse by FIXED_DT when you intended a true instantaneous impulse. Instantaneous impulses (jumps, explosions) should be added directly to velocity without multiplying by dt at all.
   *Fix:* Distinguish between *continuous forces* (F applied over time, scaled by dt) and *impulses* (instantaneous velocity changes, not scaled by dt). Apply impulses as `velocity += delta_v` directly, outside the force-accumulation step.

6. **Storing alpha as a global and using it somewhere other than the renderer.**
   Alpha only has meaning for visual interpolation. If you accidentally use it to scale physics calculations or game logic, you'll introduce frame-rate-dependent behavior through the back door.
   *Fix:* Keep alpha scoped to the rendering code. If other systems need a "how close are we to the next tick" signal, think carefully about whether they should be part of physics (run inside the tick) or part of rendering (run with alpha).

7. **Choosing FIXED_DT that's too large for your stiffest spring.**
   Semi-implicit Euler is stable for spring-like systems when `k * dt² < 2`. If you crank spring stiffness without reducing FIXED_DT, even symplectic Euler will explode.
   *Fix:* Use the rule of thumb: for a spring of stiffness k, your physics timestep should satisfy `dt < sqrt(2/k)`. For k=1000, that means dt < 0.045 — so a 60 Hz tick (dt=0.0167) gives plenty of margin. For k=10000, you'd need dt < 0.014, which means 120 Hz physics at minimum.

---

## Terms Used

- **Explicit Euler**: A first-order numerical integrator that advances position using the velocity from the *beginning* of the timestep. Systematically injects energy into oscillatory systems.

- **Semi-implicit Euler / Symplectic Euler**: A first-order integrator where velocity is updated first, then position is updated using the *new* velocity. Exactly as cheap as explicit Euler but qualitatively more stable for oscillatory systems because it approximately conserves the symplectic structure of Hamiltonian mechanics.

- **Symplectic**: Describes a mathematical structure (a 2-form on phase space) that is preserved by the equations of motion of conservative physical systems. Symplectic integrators preserve this structure approximately, leading to bounded energy oscillation rather than energy drift.

- **Fixed timestep (FIXED_DT)**: A constant interval used for all physics integration steps, independent of render frame time. Ensures reproducibility and controlled stability.

- **Accumulator**: A variable that banks real elapsed time and pays it out to the physics simulation in fixed-size chunks. Lives between frames.

- **Spiral of death**: A feedback loop where slow physics causes long frames, which cause more physics work, causing even longer frames, until the game freezes. Clamped by bounding the frame time fed into the accumulator.

- **Alpha (interpolation factor)**: The fractional amount of an unspent tick remaining in the accumulator after draining. Ranges from 0 to 1. Used to blend previous and current physics state for rendering.

- **Temporal aliasing**: Visual jitter caused by sampling a physics state at irregular intervals relative to the display refresh, typically from rendering the raw physics state rather than interpolating between ticks.

- **Interpolation**: Blending between two known states using a fraction alpha. Used here to produce a smooth rendered position between two physics ticks.

- **Extrapolation**: Estimating a position *beyond* the last known state, typically by projecting with current velocity. Alternative to interpolation; trades latency for potential visual artifacts.

- **Previous state**: A saved copy of the physics state at the beginning of the most recently completed tick. Required for interpolation.

- **Impulse**: An instantaneous change in velocity — not scaled by timestep. Distinct from a force (which is acceleration over time and is scaled by dt).

- **Stability (numerical)**: A property of an integrator by which errors stay bounded over time. Distinct from accuracy (how small the per-step error is). An integrator can be stable but inaccurate, or accurate but unstable.

- **Eigenvalue**: In the context of linear integrators, the eigenvalues of the update matrix determine long-term behavior. Magnitude > 1 means the system grows (unstable). Magnitude = 1 means bounded oscillation (marginally stable). Magnitude < 1 means the system decays.

- **Energy drift**: A slow, systematic gain or loss of total mechanical energy caused by a non-symplectic integrator. Semi-implicit Euler replaces drift with bounded oscillation.

---

## Going Deeper

Before moving to rung 4, solidify this rung by practicing:

- **Tune your fixed timestep.** Try FIXED_DT = 1/30, 1/60, 1/120, 1/240 with the same spring. Observe how stiffness tolerance changes. Note the computational cost.

- **Compare integrators head-to-head.** Run explicit Euler and semi-implicit Euler with identical initial conditions and the same FIXED_DT. Log total energy (0.5 * mass * v² + 0.5 * k * x²) each tick. Plot it. You'll see explicit Euler's energy climbing and semi-implicit Euler's oscillating around a constant.

- **Read the Glenn Fiedler classic.** The article "Fix Your Timestep!" (gafchromatic.com, circa 2006) introduced the accumulator pattern to a generation of game developers. It's short, clear, and worth reading. The article also covers a more sophisticated integrator (RK4) that you'll encounter at higher rungs.

- **Implement multiple objects.** Add 10 or 20 spring-connected particles. Observe that stability holds for each independently, and that the accumulator overhead doesn't scale with object count.

- **Try a bouncing ball with restitution.** When the ball hits the ground, flip velocity and scale by a restitution coefficient (e.g., 0.8). Notice how the fixed timestep makes this cleanly repeatable — no "lucky" or "unlucky" frame times that change bounce height.

The next rung, L04, introduces **Verlet integration and positional constraints**. Where this lesson treated velocity as the primary integrated quantity (with position derived from it), Verlet methods flip the emphasis: they integrate position directly, with velocity being a derived quantity — or eliminated entirely. This turns out to make certain constraints (distance constraints between particles, cloth simulation, ragdolls) dramatically easier to express. You'll also meet the idea of constraint projection: instead of computing forces that satisfy a constraint, you just move the positions until the constraint is satisfied and let the solver figure out the implied forces. That shift of perspective — from force-based to position-based — is one of the most consequential conceptual moves in real-time physics, and Verlet is where it begins.
