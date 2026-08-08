# L05 — Delta Time: Making Your Game Run the Same on Every Machine

> **The silent speed multiplier**: Every frame-rate difference invisibly scales your game's speed unless you multiply movement by delta time.

**Tier:** Intermediate  ·  **Lesson handle:** Take a 'move 5 pixels per frame' object and rewrite it to use delta time so it travels at the same real-world speed at 30 FPS and at 144 FPS.

---

## Intuition

Picture a road trip where the rule is: every time you stop at a red light, you drive exactly five car-lengths when it turns green, then stop and wait for the next one. You will cover very different distances per hour depending on how often the lights cycle. If the lights in one city cycle every two seconds and the lights in the next city cycle every six seconds, driving through the first city is three times faster — even though you always move exactly five lengths per green.

Your game loop is the traffic light. Each frame is one green light. If your object moves five pixels per frame, it moves very different amounts per real-world second depending on how fast the loop runs. On a sluggish laptop running at 30 FPS it might travel 150 pixels per second. On a gaming rig running at 144 FPS it travels 720 pixels per second — nearly five times as fast. Same code. Completely different gameplay.

Delta time (almost always abbreviated **dt**) is the length of the road between traffic lights. Instead of measuring movement in "pixels per green light," you measure it in "pixels per second" and then multiply by however many seconds the last green light lasted. Whether the lights cycle slowly or quickly, you end up covering the same real-world distance.

That is it. That is the whole idea. Everything else in this lesson is the engineering that makes the idea reliable.

---

## What's Actually Happening

### The game loop and real clocks

Recall from L01 (The Loop) that your game loop looks roughly like this:

```
while game_is_running:
    process_input()
    update(dt)
    render()
```

The loop runs as fast as the hardware allows — or as fast as you allow it to, if you cap the frame rate. Each time through the loop is one frame. The critical question is: how long did that frame take in real, wall-clock time?

To answer that question, you ask the operating system for the current timestamp at the top of the loop, store it, and then at the top of the next iteration you ask again. The difference between those two timestamps is delta time.

```
# pseudocode — every engine does this internally
previous_time = now()

while game_is_running:
    current_time = now()
    dt = current_time - previous_time   # seconds elapsed since last frame
    previous_time = current_time

    process_input()
    update(dt)
    render()
```

In Unity, `Time.deltaTime` is this value, pre-computed for you. In Godot, `_process(delta)` and `_physics_process(delta)` receive it as a parameter. In pygame you can get it from `pygame.time.Clock.tick()` which returns milliseconds and you divide by 1000 to get seconds. In a hand-rolled loop with JavaScript you typically use `performance.now()` and compute the difference yourself. The specifics differ, but the concept is identical everywhere: *someone is measuring elapsed wall-clock seconds between frames, and you need to use that number when you move things*.

```python
clock = pygame.time.Clock()

while running:
    dt = clock.tick(60) / 1000.0   # caps the loop near 60 fps, returns ms since last call
    player.update(dt)
    render()
```

### What "dt" is in practice

At a steady 60 FPS, each frame takes approximately 16.67 milliseconds, so dt ≈ 0.01667 seconds.  
At 30 FPS, dt ≈ 0.03333 seconds.  
At 144 FPS, dt ≈ 0.00694 seconds.

These numbers feel tiny, but that's fine — you compensate by expressing your speeds in large units (pixels per second, meters per second) rather than small ones.

### Units: pixels per frame vs. pixels per second

This is the core shift in thinking that delta time requires.

When you write `x += 5`, you are saying "move five pixels per frame." The unit is **pixels per frame (px/frame)**. This unit is broken because "frame" is not a fixed duration — it depends on hardware, OS scheduler jitter, and whether your game is CPU-bound or GPU-bound at that moment.

When you write `x += speed * dt` where `speed = 150.0`, you are saying "move at 150 pixels per second, scaled by however many seconds just passed." The unit is **pixels per second (px/s)**. This unit is fixed in real time. A second is always a second.

Let's verify the arithmetic:

- At 30 FPS: `dt ≈ 0.03333 s`, so `x += 150 * 0.03333 ≈ 5.0 px` per frame.  
- At 60 FPS: `dt ≈ 0.01667 s`, so `x += 150 * 0.01667 ≈ 2.5 px` per frame.  
- At 144 FPS: `dt ≈ 0.00694 s`, so `x += 150 * 0.00694 ≈ 1.04 px` per frame.

In every case the object moves exactly 150 pixels per second of real time. The per-frame displacement is different, but the real-world speed is identical. That is frame-rate independence.

### Why frame rates differ between players

You might think: "I will just cap my game to 60 FPS and everyone will be equal." This helps, but it does not fully solve the problem:

1. **Hardware diversity.** A player on a low-end laptop may struggle to hit 60 FPS and run at 40 or 45 FPS. If you cap at 60 and their machine only reaches 45, they get a different game speed without delta time.

2. **VSync and display refresh rates.** 60 Hz, 75 Hz, 120 Hz, 144 Hz, 165 Hz, 240 Hz monitors all exist. Without a frame cap, a game will simply render as fast as the GPU can, which varies wildly.

3. **Frame time variance within a session.** Even if your average is 60 FPS, individual frames vary: a frame that triggers garbage collection, or loads a new audio asset, or encounters a CPU spike from an OS background task, might take 40ms instead of 16ms. If you are moving objects by a fixed number of pixels per frame, that spike causes a visible lurch or teleport. With delta time, the object just moves a larger step that frame — which is correct, because more time actually passed.

4. **Development vs. production.** You often develop on a powerful machine. Your players are on machines ranging from low-end to high-end. Without delta time, the game you ship is literally a different speed for different players.

### The variable timestep

Using delta time as described above is called a **variable timestep** approach: the step size changes each frame based on how long that frame took. This is the simplest approach and it works well for most games.

Its limitation is that physics behavior can vary slightly at different frame rates — not due to visual speed but due to numerical integration errors. At very low frame rates, large dt values can cause a physics body to "tunnel" through a thin wall, or a spring simulation to become unstable. That is why some games use a **fixed timestep** for physics (which you will study in L06). For now, variable timestep is the right mental model to lock in.

### Measuring elapsed time in practice

Most engines expose a high-resolution timer. In pseudocode:

```
# Using monotonic / high-resolution clock
previous_ns = high_resolution_clock()   # nanoseconds

loop:
    current_ns = high_resolution_clock()
    dt = (current_ns - previous_ns) / 1_000_000_000.0   # convert to seconds
    previous_ns = current_ns
    update(dt)
    render()
```

Important properties of a good timer for games:
- **Monotonic**: it never goes backwards. System clocks can jump (NTP adjustments, daylight savings). A monotonic clock is guaranteed to only increase.
- **High resolution**: resolution of at least one microsecond. Millisecond resolution introduces 1ms of quantization noise into every dt measurement.
- **Steady**: it does not drift relative to real time over short intervals.

In C++, `std::chrono::steady_clock` fits all three. In Python, `time.perf_counter()` is suitable. In JavaScript, `performance.now()` is adequate. Your engine almost certainly wraps one of these for you.

### Large dt spikes and why they matter

Imagine the player alt-tabs out of your game for five seconds, then comes back. When the loop resumes, `dt` might be 5.0 seconds. If your object moves at 150 px/s, it would teleport `150 * 5.0 = 750` pixels in one step — crashing through walls, skipping cutscenes, or breaking physics.

This is called a **dt spike** or **large timestep**. The standard fix is to clamp dt to a maximum value before using it:

```
MAX_DT = 0.1   # never simulate more than 100ms at once

dt = min(raw_dt, MAX_DT)
```

This means that if the game hiccups for half a second, it simulates at most 100ms of movement — the game "slows down" during the spike rather than teleporting everything. Choosing the right clamp value is a judgment call: 100ms (10 FPS equivalent) is a common and reasonable default. For physics-heavy games you might clamp lower, at 50ms or even 33ms.

### Why hardcoded per-frame speeds break in specific ways

It is worth naming the exact failure modes so you recognize them in the wild:

- **Speed scales with frame rate.** A player on a 144 Hz monitor is faster than one on a 60 Hz monitor. This is a competitive fairness problem in multiplayer and a difficulty problem in single-player.
- **Animations decouple from physics.** If your animation system uses delta time but your movement code does not, the character's legs animate at the correct real-world speed while the character body races ahead or lags behind.
- **Gameplay breaks on fast machines.** A platformer designed at 60 FPS might be unwinnable at 144 FPS because jumps complete before the player can react, or enemies move too fast to dodge.
- **Gameplay breaks on slow machines.** The same game at 20 FPS might be trivially easy because everything moves so slowly that precise timing becomes irrelevant.
- **Recording and replay systems fail.** If you record input for a replay and replay it, the replay runs at a different speed than the recording unless all logic is properly frame-rate-independent.

---

## The Workflow (copy this)

This is the procedure you will repeat every time you write movement, animation, physics, or timer code.

1. **Identify all per-frame quantities.** Search your update code for any number that is added, subtracted, or multiplied every frame without being multiplied by dt. These are your suspects.

2. **Convert units from px/frame to px/second.** Ask: "If this game runs at 60 FPS, how many pixels per second does this represent?" Multiply the per-frame value by 60 to get the per-second value. For example, `+= 5 px/frame` at 60 FPS is `5 * 60 = 300 px/s`.

3. **Store the per-second value as a named constant or variable.** Give it a meaningful name: `PLAYER_SPEED = 300.0`, `BULLET_SPEED = 600.0`, `SCROLL_RATE = 80.0`. Named speeds are readable and tunable. Magic numbers embedded in arithmetic are neither.

4. **Multiply by dt at the point of application.** Change `x += PLAYER_SPEED` to `x += PLAYER_SPEED * dt`. Only dt, nothing else, is multiplied in. Do not multiply dt by a conversion factor; your speed is already in px/s.

5. **Clamp dt before your update function uses it.** At the top of the loop, after computing raw dt, apply `dt = min(raw_dt, MAX_DT)`. A clamp of 0.1 seconds is a safe starting point.

6. **Verify with a frame-rate test.** Run your game locked to 30 FPS (most engines have a way to force this). Measure how far your object travels in one second. Run it at 144 FPS and measure again. The distance should be the same within a small rounding margin. If it is not, you missed a per-frame term somewhere.

7. **Apply the same treatment to timers, cooldowns, and animations.** These are often forgotten. A cooldown that counts down `cooldown -= 1` per frame needs to become `cooldown -= dt`. A timer that tracks "frames since last shot" should track "seconds since last shot" instead.

---

## Produce the Artifact

Your job: take an object that moves five pixels per frame and rewrite it to use delta time so that it travels the same real-world speed at both 30 FPS and 144 FPS.

### Step 1: Start with the broken version

```python
# Broken: frame-rate dependent
class Player:
    def __init__(self):
        self.x = 0.0

    def update(self):
        self.x += 5   # 5 pixels per frame — wrong unit
```

At 30 FPS, this player moves `5 * 30 = 150` pixels per second.  
At 144 FPS, this player moves `5 * 144 = 720` pixels per second.  
Different machines. Different games. Broken.

### Step 2: Decide the intended real-world speed

The player was moving at 5 px/frame. What was the intended frame rate when you wrote that? If it was 30 FPS, the intended speed is `5 * 30 = 150 px/s`. If it was 60 FPS, it is `5 * 60 = 300 px/s`. You get to decide what feels right. Let's say the original intent was 30 FPS, so the target speed is 150 px/s.

### Step 3: Rewrite with delta time

```python
# Fixed: frame-rate independent
PLAYER_SPEED = 150.0   # pixels per second

class Player:
    def __init__(self):
        self.x = 0.0

    def update(self, dt):          # dt is seconds elapsed since last frame
        self.x += PLAYER_SPEED * dt
```

### Step 4: Verify with math

At 30 FPS: `dt ≈ 1/30 ≈ 0.03333 s`  
`x += 150.0 * 0.03333 ≈ 5.0 px` per frame  
Over one second: `30 frames * 5.0 px = 150 px` ✓

At 144 FPS: `dt ≈ 1/144 ≈ 0.00694 s`  
`x += 150.0 * 0.00694 ≈ 1.04 px` per frame  
Over one second: `144 frames * 1.04 px ≈ 150 px` ✓

The per-frame displacement is very different (5.0 vs 1.04), but the real-world speed is the same.

### Step 5: Add dt clamping in the loop

```python
MAX_DT = 0.1   # 100ms cap — prevents huge spikes

previous_time = time.perf_counter()

while running:
    current_time = time.perf_counter()
    raw_dt = current_time - previous_time
    previous_time = current_time

    dt = min(raw_dt, MAX_DT)   # clamp here, before update

    player.update(dt)
    render()
```

### Step 6: Self-check

To confirm you have it right, print `player.x` at the end of each second for a few seconds. At both 30 FPS and 144 FPS you should see it increase by approximately 150 pixels each second. Minor floating-point variation is expected and fine.

You have produced the artifact when you can explain, in your own words, why the per-frame displacement is different at different frame rates but the per-second displacement is the same, and when your code actually demonstrates this numerically.

---

## Pitfalls

**1. Multiplying dt more than once.**  
You compute `velocity = PLAYER_SPEED * dt` and then later in the same frame write `x += velocity * dt`. You have now multiplied by dt twice — the object's movement will be virtually zero at normal frame rates and will scale with dt squared.  
*Fix:* Multiply by dt exactly once, at the final step where you apply the displacement to the position.

**2. Forgetting non-movement quantities.**  
You fix player movement but leave a `shoot_cooldown -= 1` that runs every frame. At 144 FPS the cooldown ticks down 144 times per second instead of the intended 30 or 60 times — the player can fire much faster than intended.  
*Fix:* Audit every value that changes inside `update()`. If it changes per-frame and represents a real-world duration or rate, it needs `* dt`.

**3. Using dt in integer arithmetic.**  
`self.x += int(PLAYER_SPEED * dt)` throws away the fractional part each frame. At 144 FPS, `150 * 0.00694 ≈ 1.04`, truncated to `1`. Over one second: `144 * 1 = 144 px` instead of 150. The error is small but accumulates.  
*Fix:* Keep positions as floats. Round or truncate only when you convert to screen coordinates for rendering, not during physics.

**4. Not clamping dt.**  
The first time your game window loses focus, or a garbage collection pause hits, or a shader compiles, dt spikes to 0.5 seconds and your player teleports 75 pixels off-screen.  
*Fix:* Always clamp `dt = min(raw_dt, MAX_DT)` before passing it into any update function.

**5. Clamping dt too aggressively.**  
You clamp at 16ms (one 60 FPS frame). A player on a 30 FPS machine now gets half the expected simulation time per frame. The game runs in slow motion at anything below 60 FPS.  
*Fix:* Clamp at a value that covers realistic worst-case hiccups — 50ms to 100ms is reasonable for most games. Your clamp is a protection against absurd spikes, not a minimum frame rate guarantee.

**6. Confusing dt in seconds vs. dt in milliseconds.**  
You store dt as milliseconds (e.g., `dt = 16.67`) and then use `PLAYER_SPEED = 0.15` to compensate. This works arithmetically but is confusing, and any collaborator (or future you) will mix up the units. Some engines return dt in milliseconds; always check and convert.  
*Fix:* Standardize on seconds throughout. Divide by 1000 at the point of measurement if your source is milliseconds. All speed constants are then in natural per-second units.

**7. Using dt for rendering interpolation instead of update.**  
Delta time is an input to your simulation, not to your renderer. Rendering should just draw the current state. If you multiply rendering parameters by dt you will get scaling artefacts.  
*Fix:* Pass dt to `update()`, never to `render()`.

**8. Assuming dt is perfectly constant even with a frame cap.**  
A frame cap (vsync at 60 Hz) produces dt values very close to 16.67ms but not exactly. OS scheduling jitter means you will see values like 15.9ms, 17.2ms, 16.5ms. Code that assumes a perfectly constant dt — such as hard-coded physics integration with a specific step size — will accumulate error over time.  
*Fix:* Use the measured dt every frame, even with a frame cap. The tiny variation is correct. (This is the motivation for L06.)

---

## Terms Used

- **Delta time (dt)**: The elapsed wall-clock time between the start of the previous frame and the start of the current frame, measured in seconds (or occasionally milliseconds). The name comes from the mathematical convention of using the Greek letter delta (Δ) to mean "change in."

- **Frame-rate independence**: The property of code whose real-world behavior (speed, duration, rate) does not change when the frame rate changes. Achieved by multiplying all per-frame quantities by dt.

- **Frame rate (FPS — frames per second)**: How many times the game loop completes per second. Not fixed; varies by hardware, load, and settings.

- **Frame time**: The reciprocal of frame rate. At 60 FPS, frame time is approximately 16.67ms. Delta time is the measured frame time for the frame that just completed.

- **Variable timestep**: A loop architecture where the simulation advances by the actual elapsed real time each frame, as measured by dt. Simple and common; has known limitations at very low frame rates.

- **Fixed timestep**: A loop architecture where the simulation advances in discrete, equal-sized steps regardless of how much real time has passed. More numerically stable for physics; covered in L06.

- **Pixels per frame (px/frame)**: A unit of speed tied to frame rate. Breaks when frame rate varies. Avoid.

- **Pixels per second (px/s)**: A unit of speed tied to real time. Frame-rate independent when combined with dt. Prefer this.

- **dt spike**: A single frame with an unusually large delta time, caused by an OS interruption, a garbage collection pause, a shader compilation, a disk stall, or similar. Without clamping, spikes cause objects to jump large distances in one step.

- **Clamping dt**: Applying a maximum value to dt before using it, e.g., `dt = min(raw_dt, 0.1)`. Prevents absurdly large steps during spikes by accepting that those frames simulate less than the full elapsed time.

- **Monotonic clock**: A time source that is guaranteed to always increase, never jump backward, and not be affected by external clock adjustments (like NTP sync or daylight savings changes). Required for reliable dt measurement.

- **Numerical integration**: The process of approximating a continuous physics simulation by summing discrete steps. Delta time is the step size. Larger steps are less accurate. This is why fixed timesteps are preferred for physics.

- **Frame cap**: An artificial upper limit on frame rate, often matching the display's refresh rate (vsync). Reduces dt variance but does not eliminate it; measured dt is still needed.

---

## Going Deeper

### Before you move on, practice these

**Exercise 1 — Audit an existing project.** Open any small game or prototype you have written. Search for every numeric literal or constant that is added to a position, velocity, or timer inside an update function. For each one, verify it is being multiplied by dt. Fix every one that is not.

**Exercise 2 — Intentional frame-rate comparison.** Write a tiny program that moves a rectangle across the screen and prints its x-coordinate once per second. Run it locked to 30 FPS, then to 120 FPS, and compare the per-second travel. Without dt, the numbers will differ. With dt, they should match.

**Exercise 3 — Spike simulation.** In your test program, artificially inject a large dt (say, 0.5 seconds) every 3 seconds and observe how the object behaves. Then add a clamp and observe the difference. This builds intuition for why clamping is not optional.

**Exercise 4 — Time-based events.** Implement a bullet that fires every 2 seconds. Do it by tracking elapsed seconds (`fire_timer += dt`) rather than counting frames. Confirm it fires at the correct real-world interval at different frame rates.

**Exercise 5 — Mixed engine research.** Look up how your preferred engine exposes delta time: is it in seconds or milliseconds? Is it already clamped? Does the engine expose separate dt values for physics and rendering? Knowing this prevents unit bugs in real projects.

### A note on when delta time is not enough

You have now made your game frame-rate-independent in the simple, practical sense. For most 2D games — platformers, shooters, puzzles, RPGs — variable timestep with a clamped dt is all you need. Your movement will be smooth and consistent across hardware.

But consider a billiards simulation, or a game where precise collision detection matters at high speeds, or a multiplayer game where two machines must stay perfectly in sync. In those cases, the fact that your dt is slightly different every frame means the simulation accumulates tiny differences. At high speeds, those differences can cause a ball to pass through a wall that it should have hit. In multiplayer, two clients drift apart over time.

This is the problem that the **fixed timestep** (sometimes called "fix your timestep") solves. Instead of stepping the simulation by however much real time just passed, you step it in small, fixed increments — say, 16ms exactly — running multiple sub-steps in a single frame if needed to "catch up" to real time. This gives you the numerical stability of a predictable step size while still advancing at the correct real-world rate.

L06 — Fix Your Timestep — breaks down exactly how this works, when you need it, and how to implement the accumulator pattern that separates your render rate from your physics rate. The foundation you have built here — thinking in pixels per second, clamping spikes, passing dt into updates — is precisely what L06 builds on. See you there.

---

*L04 gave you input. L05 gave your input the right units. L06 will give your simulation the right rhythm.*
