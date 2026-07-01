# L01 — The Game Loop, Delta Time, and Your First Moving Object

> **Motion is just arithmetic applied repeatedly**: give something a position and a velocity, multiply by time, and it moves.

**Tier:** Beginner  ·  **Lesson handle:** Make an object glide across the screen at a constant real-world speed (e.g. 200 units/sec) that looks identical whether the game runs at 30, 60, or 144 fps.

---

## Intuition

Imagine you are driving on a highway at 60 miles per hour. Your speedometer does not care whether you measure your progress every second, every ten seconds, or every minute. The arithmetic just scales: in one second you cover 1/60th of a mile; in ten seconds, 10/60ths of a mile; in a minute, a whole mile. The speed stays constant regardless of how frequently you check the odometer.

A game object moving across the screen works exactly the same way. The object has a speed — say 200 game-units per second. The game checks in on it many times a second, each check separated by a tiny slice of time. If you multiply the speed by that slice, you get the distance covered in exactly that slice. Add that distance to the position, and the position is correct. Do this again and again, sixty times a second or a hundred and forty-four times a second, and the object traces an identical path at an identical real-world speed — because you are always multiplying by the actual elapsed time rather than assuming every check is the same size.

That tiny slice of elapsed time is called **delta time** (written `dt`). It is the single most important number in real-time simulation. Everything in this entire guide — forces, collisions, constraints, rigid bodies — is built on top of this one foundational idea: multiply by `dt` to make quantities independent of frame rate.

---

## What's Actually Happening

### The game loop

A game, at its core, is an infinite loop. It runs until you quit. Each pass through the loop is called a **frame**, and on every frame the engine does two things, in this order:

1. **Update** — advance the simulation by one time-step. Move things, apply physics, handle input, run game logic.
2. **Render** — paint the current state of the simulation to the screen.

The update always comes first. You calculate where everything is, *then* you draw it. This separation matters: update is about truth; render is about perception. In some architectures they even run on different threads, but for now think of them as two sequential phases.

```
while game_is_running:
    dt = time_since_last_frame()
    update(dt)
    render()
```

That is the whole loop. Everything else — physics engines, animation systems, networking — is code that runs inside `update`.

### Frames and the simulation tick

Each call to `update` is called a **tick** (or sometimes a **step**). The simulation is a series of discrete snapshots in time. Between frames the CPU does its work and the GPU draws the last snapshot, then the cycle repeats. The game's universe does not flow continuously; it jumps from snapshot to snapshot so fast that the human eye perceives motion.

Most monitors refresh at 60 Hz, meaning they redraw 60 times per second. Many games target this as a "locked" frame rate. High-refresh monitors run at 120, 144, or 240 Hz. If you drop below 30 frames per second, motion starts to feel noticeably choppy. At 60 fps the average frame takes about 16.67 milliseconds. At 144 fps it is about 6.94 milliseconds. At 30 fps it is about 33.33 milliseconds.

Your simulation must produce the same *real-world* outcome at all of these rates. That is where delta time comes in.

### Delta time

**Delta time** is the number of seconds that elapsed since the previous frame was processed. Your platform or engine gives you this number. You must pass it into every piece of simulation logic that involves motion or change over time.

At 60 fps, `dt ≈ 0.01667` (seconds).  
At 30 fps, `dt ≈ 0.03333` (seconds).  
At 144 fps, `dt ≈ 0.00694` (seconds).

Notice: if you run at 30 fps instead of 60 fps, each `dt` is twice as large. So when you multiply velocity by `dt`, each tick moves the object twice as far — but there are half as many ticks. The total distance per second remains the same. That is the arithmetic that saves you.

### Position and velocity as 2D vectors

A **position** is a point in space: where the object is right now. In 2D, it is a pair of numbers — an x-coordinate and a y-coordinate. In 3D it adds a z-coordinate. We write this as a vector: `(x, y)` or `(x, y, z)`.

A **velocity** is a rate of change of position — how fast and in what direction the position is changing. Like position it is a vector: `(vx, vy)` in 2D. The magnitude (length) of the velocity vector is the **speed**, measured in units per second.

For example:
- `velocity = (200, 0)` means "moving 200 units per second in the positive-x direction" — straight right.
- `velocity = (0, -150)` means "moving 150 units per second in the negative-y direction" — either up or down, depending on your coordinate system.
- `velocity = (141, 141)` is roughly 200 units/sec diagonally, because `√(141² + 141²) ≈ 200`.

### The position update equation

The fundamental kinematic update is:

```
position = position + velocity * dt
```

Or written for each component separately:

```
x = x + vx * dt
y = y + vy * dt
```

That is it. That is the entirety of what this lesson is about. Everything else in physics simulation is elaborating on what goes into `velocity` (and later, `acceleration`) and how `dt` should be handled. But this one-liner is the engine of motion.

### Frame-rate independence

"Frame-rate independent" means: the simulation outcome does not depend on how many frames per second the game runs. An object moving at 200 units/sec should travel exactly 200 units in one real-world second whether the game ticks 30 times or 300 times in that second.

Let's verify the arithmetic for 60 fps over one second:

- Each frame: `dt = 1/60 ≈ 0.01667 s`
- Each frame the object moves: `200 × 0.01667 ≈ 3.333 units`
- Over 60 frames: `3.333 × 60 = 200 units` ✓

At 30 fps:

- Each frame: `dt = 1/30 ≈ 0.03333 s`
- Each frame the object moves: `200 × 0.03333 ≈ 6.667 units`
- Over 30 frames: `6.667 × 30 = 200 units` ✓

The multiplication by `dt` is the key. If instead you had written `position += velocity / 60` — hard-coding 60 — then at 30 fps the object would only move half as far per second. This bug is extremely common in beginner code.

### World units vs. screen pixels and coordinate conventions

Your game simulation operates in **world space**, measured in **world units**. A "world unit" can mean anything: centimeters, meters, feet, tiles, whatever makes sense for your game. What matters is that you pick a consistent scale and stick to it.

The **renderer** is responsible for translating world-space positions into **screen pixels**. This translation involves a camera transform. For a simple 2D game you might decide "1 world unit = 16 pixels." A character at world position `(10, 5)` would be drawn at screen pixel `(160, 80)`. The physics simulation never knows or cares about pixels; it only works in world units.

**Coordinate conventions** vary by engine and framework, and this trips up beginners constantly:

- **Screen space** in most 2D frameworks (HTML Canvas, SDL, SFML, pygame) has the y-axis pointing *downward*: the top-left of the screen is `(0, 0)`, and y increases as you go down. This is the legacy of CRT scanlines.
- **World space** in many physics and math conventions (and 3D engines) has y pointing *upward*, matching the standard Cartesian plane.
- **Unity 2D** uses y-up world space; **Godot** historically used y-down in 2D (with a note that Godot 4 still defaults to y-down in 2D).
- **3D engines** typically use either y-up (Unity, Godot, three.js) or z-up (Blender, Unreal Engine by default) world space.

For this lesson, just be aware that "negative y = down" in some environments and "positive y = down" in others. Decide which convention your chosen environment uses, write it at the top of your code as a comment, and never fight the convention. When we discuss collision detection and physics in later rungs we will always be explicit about which axis is "up."

### Kinematics vs. dynamics — a vital distinction

This lesson teaches **kinematics**: the description of motion without asking what causes it. We set a velocity, and the object moves. We do not ask where the velocity came from.

**Dynamics** is the study of what causes motion: forces. In a dynamics simulation, instead of directly setting velocity, you apply forces (gravity, friction, a rocket thrust), which cause acceleration, which changes velocity, which changes position. Dynamics is the subject of L02 onward.

The distinction matters because:

- Kinematic motion is completely predictable and easy to control. It is great for moving platforms, projectiles on a predetermined path, UI elements sliding in and out.
- Dynamic motion emerges from forces and is harder to control precisely but feels more physically realistic.

In many game engines this distinction is formalized: a "kinematic body" is one you move directly by setting its velocity or position; a "dynamic body" or "rigidbody" is one governed by forces. Even in a full physics engine you will sometimes want kinematic motion.

By the end of this lesson you are writing kinematic code. Starting with L02, you will add the force layer on top.

---

## The Workflow (copy this)

Here is the workflow you will use every time you build or debug a moving object in a game:

**1. Define your coordinate system and scale.**  
Decide: which direction is positive-x? positive-y? What does 1 world unit represent? Write this as a comment at the top of your simulation file. Example: `// y-up, 1 unit = 1 meter`.

**2. Give the object a position (a 2D or 3D vector).**  
Start it somewhere reasonable. `position = (100, 300)` or `position = (0, 0)` — just not off-screen.

**3. Give the object a velocity (a 2D or 3D vector in units/sec).**  
`velocity = (200, 0)` means "200 units per second to the right." Make it something you can verify visually: if 1 unit = 1 pixel and your screen is 800 pixels wide, a velocity of 200 px/sec should cross the screen in 4 seconds.

**4. Obtain delta time from your platform or engine each frame.**  
- **Unity:** `float dt = Time.deltaTime;`
- **Godot 4 (GDScript):** `delta` is passed automatically to `_process(delta)` and `_physics_process(delta)`.
- **pygame:** compute it from `clock.tick()` or `clock.tick_busy_loop()`, divide by 1000 to convert milliseconds to seconds.
- **HTML Canvas / JavaScript requestAnimationFrame:** compute `dt = (timestamp - lastTimestamp) / 1000` where `timestamp` is the argument passed to your callback.
- **SFML (C++):** `float dt = clock.restart().asSeconds();`

**5. Apply the update equation every frame, inside your update function.**
```
position.x = position.x + velocity.x * dt
position.y = position.y + velocity.y * dt
```

**6. Pass the updated position to the renderer.**  
Draw your object at `(position.x, position.y)`. The renderer converts world coordinates to screen coordinates; keep that logic separate from the simulation.

**7. Visually verify frame-rate independence.**  
Run your game at a deliberately low frame rate (many engines have a "max FPS" cap) and at the default rate. The object should reach the same position at the same real-world time. If slowing the frame rate makes the object move slower, you have a `dt` bug.

---

## Produce the Artifact

Your goal: a moving object that crosses the screen at 200 units/sec, indistinguishable at 30 fps vs. 60 fps vs. 144 fps.

Below is illustrative pseudocode that you should translate into your engine or language of choice. The concepts and structure are universal.

### Pseudocode (engine-agnostic)

```
# --- Setup (runs once) ---
position = Vector2(50, 300)         # starting position in world units
velocity = Vector2(200, 0)          # 200 units/sec rightward
screen_width = 800                  # in world units (assuming 1 unit = 1 pixel here)

# --- Update (runs every frame, receives dt in seconds) ---
function update(dt):
    position.x = position.x + velocity.x * dt
    position.y = position.y + velocity.y * dt

    # Optional: wrap around when it leaves the screen
    if position.x > screen_width:
        position.x = 0

# --- Render (runs every frame, after update) ---
function render():
    clear_screen()
    draw_circle(position.x, position.y, radius=10, color=WHITE)
```

### Unity-specific example (C#)

```csharp
using UnityEngine;

public class MoverKinematic : MonoBehaviour
{
    // velocity in world units per second (Unity's default unit is 1 metre)
    public Vector2 velocity = new Vector2(200f, 0f);

    void Update()
    {
        float dt = Time.deltaTime;
        transform.position += new Vector3(velocity.x * dt, velocity.y * dt, 0f);

        // Wrap around (optional)
        if (transform.position.x > 10f)
        {
            transform.position = new Vector3(-10f, transform.position.y, 0f);
        }
    }
}
```

Note: In a real Unity project with a Rigidbody2D you would set velocity on the rigidbody component instead, so the physics engine integrates it. But for a pure kinematic demonstration — just to understand the concept — modifying `transform.position` directly is illustrative and correct.

### Godot 4 (GDScript) example

```gdscript
extends Node2D

var velocity: Vector2 = Vector2(200.0, 0.0)   # units/sec; in Godot 2D, y is down

func _process(delta: float) -> void:
    position += velocity * delta

    # Wrap around when leaving the right edge
    if position.x > 1280.0:
        position.x = 0.0
```

In Godot, `_process(delta)` is called once per rendered frame; `delta` is already in seconds. This is the natural place for kinematic movement. (Physics-driven objects would instead use `_physics_process(delta)` with a CharacterBody2D or RigidBody2D — a distinction we will revisit in L03.)

### HTML Canvas / JavaScript example

```javascript
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

const obj = { x: 50, y: 200, vx: 200, vy: 0 };
let lastTime = null;

function gameLoop(timestamp) {
    // Compute dt in seconds
    if (lastTime === null) { lastTime = timestamp; }
    const dt = (timestamp - lastTime) / 1000;
    lastTime = timestamp;

    // Guard against huge dt on first frame or after tab switch
    const safeDt = Math.min(dt, 0.05);

    // Update
    obj.x += obj.vx * safeDt;
    obj.y += obj.vy * safeDt;
    if (obj.x > canvas.width) { obj.x = 0; }

    // Render
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.beginPath();
    ctx.arc(obj.x, obj.y, 10, 0, Math.PI * 2);
    ctx.fillStyle = 'white';
    ctx.fill();

    requestAnimationFrame(gameLoop);
}

requestAnimationFrame(gameLoop);
```

Note the `safeDt` clamp. When a browser tab is hidden or the computer wakes from sleep, `requestAnimationFrame` can deliver a very large `dt` (several seconds). Clamping prevents the object from teleporting. A common maximum is `0.05` (representing a worst-case of 20 fps), though the right value depends on your game.

### Self-check: verifying frame-rate independence

1. Add a counter that accumulates elapsed time. After exactly 4.0 seconds of real time, your object (starting at x=50, velocity x=200) should be at x ≈ 850 (50 + 200×4). Print the position to a console and confirm.

2. In your engine, find the setting to limit frame rate (Unity: `Application.targetFrameRate = 30;`, Godot: `Engine.max_fps = 30`). Repeat the test. The result after 4 real seconds should still be x ≈ 850.

3. If you have access to a 144 Hz monitor, run it unlocked. Same result, same position.

If all three match within a small floating-point rounding error (a few thousandths of a unit), you have frame-rate independence. If the 30 fps run ends up at x ≈ 450, you are missing `dt` — you are adding velocity directly without scaling by elapsed time.

---

## Pitfalls

**1. Forgetting to multiply by `dt` entirely.**

The most common beginner mistake. Code like `position.x += velocity.x` moves the object by 200 units *per frame* instead of 200 units *per second*. At 60 fps the object covers 12,000 units per second — 60 times too fast. At 30 fps it covers 6,000 units per second. The speed is not only wrong, it is frame-rate-dependent.

*Fix:* Always write `position.x += velocity.x * dt`. Make `dt` a named variable so it is obvious when it is missing. Some teams enforce a code review rule: if you see `+= velocity` without `* dt`, it is automatically a bug.

**2. Using `dt` in milliseconds instead of seconds.**

Many platforms report time in milliseconds (pygame's `clock.tick()`, JavaScript `Date.now()`, SDL's `SDL_GetTicks()`). If you forget to divide by 1000, your `dt` is 60 instead of 0.016, and your object teleports across the screen instantly.

*Fix:* Convert to seconds immediately when you receive the value: `dt = milliseconds / 1000.0`. Put this conversion in one place and never use the raw millisecond value in physics calculations.

**3. Computing `dt` incorrectly across frames.**

The right pattern is: save the time at the end of each frame; at the start of the next frame, subtract the saved time from the current time. If you accidentally compute the time *between* two measurement points inside the same frame, `dt` will be nearly zero.

*Fix:* Store `lastFrameTime` before sleeping or rendering. Compute `dt = currentTime - lastFrameTime` at the very top of the loop, then update `lastFrameTime = currentTime`.

**4. Not clamping `dt` for large spikes.**

When a game pauses (breakpoint, tab switch, system dialog), real time elapses but the game loop is not running. When the loop resumes, `dt` can be many seconds. Applying `position += velocity * 5.0` will launch the object far off screen, potentially breaking collision logic, teleporting through walls, or causing numerical instability.

*Fix:* Clamp `dt` to a reasonable maximum before use: `dt = min(dt, 0.05)`. The threshold is game-dependent; 50 ms (0.05 s, representing 20 fps) is a common default. Anything larger than that gets clamped. The simulation will appear to slow down in extreme lag spikes rather than diverge.

**5. Mixing world units and screen pixels in the same calculation.**

If your velocity is in pixels/sec but your position is stored in world-units, the object moves at a rate that depends on your pixel-to-unit scale factor. This causes objects to move at different speeds when you change the camera zoom.

*Fix:* Keep the physics simulation entirely in world units. The renderer alone converts world coordinates to screen pixels. A simple linear transform is all you need: `screen_x = world_x * pixels_per_unit + camera_offset_x`.

**6. Applying physics in `LateUpdate` (Unity) or forgetting to use `_physics_process` (Godot).**

In Unity, `Update` runs every rendered frame; `FixedUpdate` runs at a fixed timestep set in Project Settings (default 50 Hz). For most kinematic demos either works, but mixing them can cause jitter. In Godot, `_physics_process` is the equivalent of `FixedUpdate`. Moving a physics body using `_process` (per-rendered-frame) instead of `_physics_process` (per-physics-tick) creates subtle inconsistencies when the game is under load.

*Fix:* For kinematic objects that do not interact with the physics engine, `Update` / `_process` with `dt` is fine. For objects that participate in collision detection via the physics engine, use the engine's fixed-timestep callback (`FixedUpdate` / `_physics_process`). We discuss this trade-off more in L03.

**7. Confusing speed (scalar) and velocity (vector).**

"The player moves at 200 speed" is ambiguous. Speed is a magnitude; it has no direction. Velocity is speed with direction. If you intend "200 units/sec to the right," say `velocity = (200, 0)` — not `speed = 200`. Applying a scalar as if it were a vector component (e.g. setting `vx = speed` and `vy = speed`) will make the object move diagonally at `200√2 ≈ 283` units/sec, not 200.

*Fix:* Always represent intended motion as a velocity vector. If the player can move in any direction based on input, compute a **unit direction vector** (length 1) from the input, then multiply by speed to get velocity: `velocity = direction.normalized() * speed`.

---

## Terms Used

- **Game loop** — The continuously-running while-loop that drives a real-time game. Each iteration processes one frame: update the simulation state, then render it.
- **Frame** — One complete iteration of the game loop. At 60 fps there are 60 frames per second.
- **Tick (simulation tick / step)** — One call to the update function; one discrete advance of the simulation. The terms "frame" and "tick" are sometimes used interchangeably, but in engines with a fixed-timestep physics step, a "tick" may happen at a different rate than a "frame."
- **Delta time (dt)** — The elapsed time (in seconds) between the start of the previous frame and the start of the current frame. The key multiplier for frame-rate independence.
- **Frame-rate independence** — The property that simulation outcomes (positions, velocities, outcomes of collisions) are the same regardless of how many frames per second the game runs.
- **Position** — A vector representing the location of an object in world space. In 2D: `(x, y)`. In 3D: `(x, y, z)`.
- **Velocity** — A vector representing the rate of change of position, measured in world units per second. Its magnitude is speed; its direction is the direction of motion.
- **Speed** — The scalar magnitude of the velocity vector. Always non-negative.
- **Vector** — An ordered set of numbers (components) representing a quantity that has both magnitude and direction. In game physics, used for positions, velocities, accelerations, and forces.
- **World space / world units** — The coordinate system in which the simulation lives. Distinct from screen pixels; the renderer converts between the two.
- **Screen space / screen pixels** — The coordinate system of the display, measured in pixels. Typically has the origin at the top-left corner with y increasing downward in 2D frameworks.
- **Camera transform** — The mathematical operation that converts world-space coordinates to screen-space coordinates. Usually involves translation (offsetting by camera position) and scaling (zoom level / pixels-per-unit).
- **Kinematics** — The branch of mechanics that describes motion (position, velocity, acceleration) without considering the forces that cause it.
- **Dynamics** — The branch of mechanics that explains motion in terms of forces and masses. Newton's laws live here.
- **Kinematic body** — In game engines, an object whose motion you control directly (by setting position or velocity) rather than via forces. Useful for platforms, scripted characters, UI elements.
- **Dynamic body / rigidbody** — An object whose motion is governed by the physics engine applying forces. Handles gravity, collision responses, and constraint solving automatically.
- **Unit direction vector (normalized vector)** — A vector whose magnitude is exactly 1. Represents direction without encoding any speed information. Multiply by a speed scalar to get a velocity vector.
- **Fixed timestep** — A mode where the simulation always steps by the same `dt` regardless of rendering frame rate. Used by physics engines for numerical stability. Distinct from variable `dt` used in simple kinematic simulations.
- **dt clamping** — Capping `dt` to a maximum value to prevent large time-step spikes from destabilizing the simulation.

---

## Going Deeper

Before you move to L02, get the following comfortable — not just read, but *done*:

**Practice tasks:**

1. Implement the moving-object artifact in whichever environment you will use throughout this guide (Unity, Godot, a bare HTML Canvas, pygame, or a C++ window with SFML). Run it, confirm it moves, then artificially cap the frame rate at 30 fps and verify the real-world speed is unchanged.

2. Change the velocity to `(141, -141)`. Verify that the object moves diagonally and that its apparent speed looks about the same as the purely horizontal case. Compute `√(141² + 141²)` by hand or in a REPL to confirm it is ≈ 200.

3. Add a wrapping mechanic: when the object exits the right edge, it reappears from the left; when it exits the bottom, it reappears from the top. This forces you to think clearly about your coordinate system and screen bounds — a habit that pays off in every future lesson.

4. Pause the game loop for five seconds (sleep in a test script, or note the position, alt-tab away for five seconds, then come back) and observe what happens to `dt` and position. Add a clamp and observe that the simulation gracefully pauses rather than teleporting.

5. Remove `* dt` from your update line intentionally. Observe how the behavior changes at different frame rates. This is the most educational thing you can do: seeing the bug in action makes it unforgettable.

**Concepts to read more about (optional but valuable at this stage):**

- **IEEE 754 floating-point representation** — why very small or very large `dt` values accumulate error over time, and why the 32-bit `float` used in most game engines has limited precision for large world coordinates.
- **requestAnimationFrame vs. setInterval in JavaScript** — why `requestAnimationFrame` is preferred for game loops in the browser.
- **Unity's Time class** — `Time.deltaTime`, `Time.fixedDeltaTime`, `Time.timeScale` (useful for slow-motion effects), and `Time.unscaledDeltaTime` (which ignores `timeScale`).
- **Godot's Engine.max_fps and physics ticks per second** — how to decouple the rendering rate from the physics step rate.

---

You now have the foundation: a game loop, a delta time, and an object that moves at a consistent real-world speed. Everything else in simulation — and in this guide — is a layer on top of this.

But notice what we cannot do yet. If you want the object to speed up from a standing start, or fall under gravity, or bounce off a wall with realistic behavior, you cannot just change the position directly. You need to model the *cause* of velocity change: **force** and **acceleration**. Acceleration is to velocity what velocity is to position — it is the rate of change. And the machinery that connects force to acceleration to velocity to position is the **Euler integration method**, the simplest numerical integrator in existence.

That is exactly where L02 begins: you will add gravity to your object, watch it fall, and learn why naively applying Euler integration is both incredibly useful and, in certain conditions, subtly wrong.

