# L01 — The Heartbeat of Every Game: The Loop That Never Stops

> **Every game ever made runs on the same three-word rhythm**: read input, update world, draw frame — forever.

**Tier:** Beginner  ·  **Lesson handle:** Write a from-scratch loop (any language/engine) that reads input, updates state, and renders every frame, using delta time so a moving object travels the same speed at 30 and 144 FPS.

---

## Intuition

Imagine you are animating a flip-book. Each page is a single still image. When you flip the pages fast enough, your brain stitches them together into motion. A game does exactly this, except instead of drawing sixty pages ahead of time, it draws each page in real time — in roughly 16 milliseconds — then immediately starts on the next one.

Now imagine you have a friend helping you flip the book. Some days your friend is slow (30 flips per second). Some days your friend is fast (144 flips per second). If you drew the ball moving two centimeters per page regardless of flip speed, the ball would travel nearly five times as far per second at 144 FPS as it does at 30 FPS. That is the core problem the game loop solves: keeping the world consistent no matter how fast the pages are turning.

The game loop is also the reason a game feels "alive." A film is dead — every frame is fixed. A game is alive because the loop runs continuously, sampling the player's controller, recalculating every object's position, and composing a fresh image, every single frame, for as long as the program runs. Kill the loop and the game freezes. The loop *is* the game.

---

## What's Actually Happening

### The Bare Minimum

Strip every game down to its skeleton and you find the same structure:

```
initialize everything
while (game is running):
    read input
    update state
    render
```

That `while` loop is not a figure of speech. It is a literal loop that spins forever until the player quits. On a typical desktop at 60 FPS, it completes roughly 60 iterations per second. At 144 Hz, roughly 144. The loop itself does not care about the target frame rate — it just runs as fast as the hardware allows, which is why you need delta time (more on this shortly).

### The Three Phases

**Phase 1 — Input**

Before you can update anything, you need to know what the player did. Did they press jump? Move the stick left? Click the mouse? The input phase asks the operating system (or hardware abstraction layer) "what events have accumulated since last frame?" and collects the answers into a structure the update phase can read. This happens first, every frame, so that the update phase always has fresh data.

**Phase 2 — Update**

This is where the game world advances. Every object that can move, react, or think does its work here: physics runs, AI makes decisions, timers tick down, collisions are detected and resolved, animations advance, game rules are checked (did anyone win?). The update phase takes the current world state plus the player's input and produces the *next* world state.

**Phase 3 — Render**

After the world state has been updated, the render phase translates it into pixels. It walks every visible object, asks "where are you, what do you look like?" and issues drawing commands to the GPU. The GPU races to fill the screen buffer before the monitor refreshes. The player sees the result.

These three phases happen in strict order every frame. Input informs update; update produces the state that render draws. Skipping or reordering them causes bugs that feel like "the input is laggy" or "the player is one frame behind their shadow."

### Frames and Ticks

A **frame** is one complete pass through the loop — one input-update-render cycle. A **tick** means essentially the same thing in most contexts, though some engines use "tick" specifically for the update/simulation step and "frame" for the full cycle including render. When an engineer says "that runs every tick" they mean it happens once per loop iteration.

**Frame rate** (frames per second, or FPS) is how many loops complete per second. Higher FPS means the player sees more updates per second, which generally feels smoother and more responsive. The minimum for something not to look like a slideshow is around 24 FPS. 30 is acceptable for many console games. 60 is broadly considered the modern baseline for "smooth." Competitive players often target 144 or higher because each frame arrives sooner, reducing the time between the player's action and the game's visual response.

### Delta Time: The Key to Frame-Rate Independence

Here is the problem stated precisely. Suppose a ball moves at 200 pixels per second. In your update function, you write:

```
ball.x = ball.x + 200
```

At 60 FPS, this runs 60 times per second, moving the ball 12,000 pixels per second — wildly wrong. At 30 FPS it would move 6,000. The speed is completely frame-rate-dependent.

The fix is **delta time**: the duration, in seconds, of the previous frame. Instead of moving a fixed amount per frame, you move an amount proportional to how much time actually passed:

```
ball.x = ball.x + (200 * delta_time)
```

Now at 60 FPS, delta_time is roughly 0.0167 seconds, so the ball moves about 3.33 pixels per frame — which is 200 pixels per second. At 30 FPS, delta_time is roughly 0.0333, so the ball moves 6.67 pixels per frame — still 200 pixels per second. The speed is now frame-rate-independent.

Measuring delta time is simple: record the timestamp at the start of each frame, compare it to the timestamp at the start of the previous frame. The difference is delta time.

```
previous_time = now()
while running:
    current_time = now()
    delta_time = current_time - previous_time
    previous_time = current_time

    read_input()
    update(delta_time)
    render()
```

Every major engine exposes delta time. In Unity it is `Time.deltaTime`. In Godot it is the `delta` parameter passed to `_process(delta)`. In Pygame you get it from `clock.tick()`. In a hand-rolled loop you compute it yourself, exactly as shown above.

### Fixed vs Variable Timestep

Delta time solves the rendering problem beautifully. But it creates a subtle problem for **physics and simulation**: the step size varies every frame. If one frame takes 16 ms and the next takes 32 ms (because the CPU hiccupped), the physics integrator sees a big jump. Depending on the implementation, a fast-moving object might tunnel through a thin wall it would have hit if the step were smaller. Floating-point arithmetic can also produce slightly different results at different step sizes, making online multiplayer synchronization nearly impossible.

The solution that most professional engines use is a **fixed timestep for physics** combined with a **variable timestep for rendering**:

- Physics advances in fixed-size steps (commonly 1/60 s or 1/50 s, sometimes configurable).
- The render frame runs as fast as the hardware allows, using an "accumulator" to decide how many fixed steps to run this frame.

The classic formulation, popularized by Glenn Fiedler's widely-read article "Fix Your Timestep!" (2004, still relevant), looks like this:

```
FIXED_STEP = 1.0 / 60.0
accumulator = 0.0

while running:
    current_time = now()
    frame_time = current_time - previous_time
    previous_time = current_time

    accumulator += frame_time

    read_input()

    while accumulator >= FIXED_STEP:
        fixed_update(FIXED_STEP)    # physics, AI, game logic
        accumulator -= FIXED_STEP

    render()   # render uses remaining accumulator as interpolation factor
```

The inner `while` drains the accumulator by running fixed steps until there is less than one step left. If a frame took 33 ms (two-step's worth), physics runs twice. If it took 8 ms (half a step), physics runs zero times and the accumulator carries the debt forward.

The visual result is that even when the render frame rate fluctuates, the simulation is deterministic and stable. This is also why the "physics framerate" in many engines is a separate setting from the "render framerate."

For a beginner, you do not need to implement fixed timestep immediately. A single variable-timestep loop with delta time is the right starting point and handles the majority of beginner projects. Introduce fixed timestep when you notice physics instability at variable frame rates or when you need determinism.

### Input-Update-Render Order: Why It Matters

The order is not arbitrary. Here is why each must precede the next:

1. **Input before update**: the update phase needs to know this frame's input to react to it. If you update first, you are reacting to last frame's input — one frame of lag, which players notice in fast-paced games.

2. **Update before render**: the render phase draws whatever state the world is in. If you render first, you draw the state from the end of last frame, then update, meaning what the player sees is always one frame old. Again: detectable input lag.

3. **Render last**: the render phase is purely a read of world state — it should not modify anything. Keeping it last makes this constraint easy to enforce.

This sequence is so universal that it appears in every engine under different names: Unity calls them `Update` and `LateUpdate` and the render pipeline; Godot calls them `_input`, `_process`, and the draw calls; Unreal has `Tick` and the rendering thread. Different names, same order, same reason.

### "Everything in One File" — Where Everyone Starts

If you have ever written a game before, you probably started with something like this:

```python
# main.py — the whole game in one file
import pygame, sys

pygame.init()
screen = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()

player_x = 400.0
player_speed = 200.0  # pixels per second

running = True
while running:
    # --- INPUT ---
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    keys = pygame.key.get_pressed()

    # --- UPDATE ---
    delta_time = clock.tick(60) / 1000.0  # milliseconds -> seconds

    if keys[pygame.K_RIGHT]:
        player_x += player_speed * delta_time
    if keys[pygame.K_LEFT]:
        player_x -= player_speed * delta_time

    # --- RENDER ---
    screen.fill((0, 0, 0))
    pygame.draw.rect(screen, (255, 100, 100), (player_x, 280, 40, 40))
    pygame.display.flip()

pygame.quit()
sys.exit()
```

This is a complete, correct game loop. One file. No classes. No components. No scene graph. And it works perfectly for a prototype. The loop is right there in plain sight: input, update, render, forever.

The problem with this structure is not that it is wrong — it is that it does not scale. Once you have twenty objects, each needing their own input handling, update logic, and draw calls, you start copy-pasting the same pattern everywhere. The update section balloons into hundreds of lines of sequential, interleaved logic. The render section becomes a long ordered list of draw calls with no clear ownership.

That scaling problem is what the rest of this guide solves. But the solution always runs on top of this loop. The loop never goes away. It just gets better organized.

---

## The Workflow (copy this)

When you sit down to write any game from scratch, do this:

1. **Set up a window and a clock.** You need somewhere to draw (a window) and a way to measure time (a clock or a `now()` function). These are the only two platform dependencies the loop needs.

2. **Record the time at loop start.** Before the loop begins, capture `previous_time = now()`.

3. **Inside the loop, compute delta time.** `current_time = now(); delta = current_time - previous_time; previous_time = current_time`. Do this as the very first thing in each iteration, before input.

4. **Handle events / poll input.** Check for quit events first so you can break the loop cleanly. Then sample whatever controls you need (keyboard, mouse, gamepad).

5. **Update state using delta time.** Move objects, advance animations, run game logic. Multiply every velocity or rate by `delta` before adding it to position.

6. **Clear and render.** Clear the screen (or back-buffer) to a background color, draw everything in the correct order (back to front for 2D), and present/flip the buffer.

7. **Repeat.** The loop does the rest.

8. **Test frame-rate independence.** Cap your frame rate to 30 FPS and play the game. Then uncap and let it run at full speed. A moving object should travel at the same visual speed in both cases. If it does not, you have a delta-time bug.

---

## Produce the Artifact

Your lesson handle is: *Write a from-scratch loop (any language/engine) that reads input, updates state, and renders every frame, using delta time so a moving object travels the same speed at 30 and 144 FPS.*

Here is how to deliver it in Python with Pygame. If you prefer another language or engine, the same logical structure applies — only the API calls change.

### Step 1 — Install Pygame

```
pip install pygame
```

### Step 2 — Write the loop

Create `game_loop.py`:

```python
import pygame
import sys

# --- INIT ---
pygame.init()
SCREEN_W, SCREEN_H = 800, 600
screen = pygame.display.set_mode((SCREEN_W, SCREEN_H))
pygame.display.set_caption("L01 — Game Loop")
clock = pygame.time.Clock()

# Player state
player_x = 100.0
player_y = SCREEN_H / 2.0 - 20
PLAYER_SPEED = 200.0   # pixels per second — the ONE constant we tune

# Track time manually to make delta time explicit
import time
previous_time = time.perf_counter()

# --- MAIN LOOP ---
running = True
while running:

    # 1. COMPUTE DELTA TIME (seconds since last frame)
    current_time = time.perf_counter()
    delta_time = current_time - previous_time
    previous_time = current_time

    # Guard against huge spikes (e.g., debugger pause)
    delta_time = min(delta_time, 0.05)

    # 2. READ INPUT
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        if event.type == pygame.KEYDOWN and event.key == pygame.K_ESCAPE:
            running = False

    keys = pygame.key.get_pressed()

    # 3. UPDATE STATE
    if keys[pygame.K_RIGHT] or keys[pygame.K_d]:
        player_x += PLAYER_SPEED * delta_time
    if keys[pygame.K_LEFT] or keys[pygame.K_a]:
        player_x -= PLAYER_SPEED * delta_time
    if keys[pygame.K_DOWN] or keys[pygame.K_s]:
        player_y += PLAYER_SPEED * delta_time
    if keys[pygame.K_UP] or keys[pygame.K_w]:
        player_y -= PLAYER_SPEED * delta_time

    # Clamp to screen
    player_x = max(0, min(SCREEN_W - 40, player_x))
    player_y = max(0, min(SCREEN_H - 40, player_y))

    # 4. RENDER
    screen.fill((20, 20, 30))                                    # clear
    pygame.draw.rect(screen, (255, 100, 80),
                     (int(player_x), int(player_y), 40, 40))    # player

    # Show FPS in title bar
    fps = clock.get_fps()
    pygame.display.set_caption(f"L01 — Game Loop  |  FPS: {fps:.0f}  |  delta: {delta_time*1000:.2f}ms")

    pygame.display.flip()

    # Comment this line out to run uncapped; set to 30 to test
    clock.tick(60)

pygame.quit()
sys.exit()
```

### Step 3 — Verify frame-rate independence

Change `clock.tick(60)` to `clock.tick(30)`. Run the game and hold the right arrow for 2 seconds. Note roughly where the player ends up.

Now change to `clock.tick(144)` (or remove the cap entirely). Do the same thing. The player should end up in approximately the same place.

If the positions are wildly different, look at your update lines — make sure every motion uses `delta_time`. A common mistake is multiplying only some velocities and forgetting others.

### Step 4 — Observe the delta time value

Watch the title bar. At 60 FPS you should see `delta: ~16.67ms`. At 30 FPS, `~33.33ms`. The product `PLAYER_SPEED * delta_time` stays at 200 pixels per second regardless, because:

```
200 px/s * 0.01667 s/frame * 60 frames/s  = 200 px/s
200 px/s * 0.03333 s/frame * 30 frames/s  = 200 px/s
```

That identity — speed × delta × frame_rate = speed — is the mathematical guarantee that delta time buys you.

### Step 5 — Adapt to another engine (optional)

If you are using Unity, the equivalent is:

```csharp
// In Update() — Unity calls this once per frame
void Update() {
    float delta = Time.deltaTime;  // Unity provides this automatically
    float speed = 200f;

    float h = Input.GetAxis("Horizontal");  // -1 to 1
    float v = Input.GetAxis("Vertical");

    transform.position += new Vector3(h * speed * delta, v * speed * delta, 0);
}
```

In Godot (GDScript), the equivalent is:

```gdscript
# _process is called every frame; delta is provided automatically
func _process(delta: float) -> void:
    var speed := 200.0
    var direction := Vector2.ZERO

    if Input.is_action_pressed("ui_right"):
        direction.x += 1
    if Input.is_action_pressed("ui_left"):
        direction.x -= 1

    position += direction * speed * delta
```

The structure is identical. The engine wraps the loop for you and passes delta time in. Your job is to use it.

---

## Pitfalls

**1. Forgetting to multiply by delta time — or multiplying inconsistently.**
This is the number one beginner mistake. One object uses delta, another does not. At 60 FPS everything looks fine; at 30 FPS one object moves at half speed and another is correct. Always multiply every velocity, rate, and time-based value by delta time.
*Fix:* Adopt a rule: if a number changes every frame, it gets `* delta_time`. Audit your update code line by line if something feels frame-rate-dependent.

**2. Using delta time for things that should not scale with frame rate.**
Discrete events — "play this sound", "spawn a bullet" — should happen once per trigger, not `delta_time` times. If you accidentally write `if jump_pressed: velocity_y += jump_force * delta_time`, the jump height will be shorter at higher frame rates because the impulse is split over more frames.
*Fix:* Distinguish between continuous quantities (velocity, position, timers — multiply by delta) and discrete events (spawn, play sound, fire — do not multiply by delta). Apply an impulse in a single frame; integrate velocity over time.

**3. Not clamping delta time.**
If you alt-tab, attach a debugger, or the OS stalls, delta time can become enormous — 2 seconds, 10 seconds. Your physics integrator then tries to advance by 10 seconds in one step, launching everything into the stratosphere.
*Fix:* After computing delta time, clamp it: `delta_time = min(delta_time, 0.05)`. Anything over 50 ms probably means the game was paused or stalled — do not try to simulate those lost frames. This is sometimes called "the spiral of death guard."

**4. Rendering before updating.**
If you call render before update, you are drawing last frame's state. For almost every game this is unnoticeable, but it means the camera is always chasing a position that already changed. Under network conditions or with fast physics, this one-frame lag compounds.
*Fix:* Always update then render. Make it a reflex.

**5. Polling input inside the update loop instead of at the top.**
If your update logic is complex and calls into sub-systems that re-poll input, you can get inconsistent input state partway through a frame. Some systems see "button just pressed", others see "button held".
*Fix:* Poll input once per frame at the top of the loop. Store results in a simple struct or set of flags. Sub-systems read from the struct, never from the hardware directly.

**6. Mixing up milliseconds and seconds.**
Many timing APIs return milliseconds. Delta time math requires seconds (or you must adjust your speed constant). Multiplying a speed of 200 (px/s) by 16 (ms) gives 3,200 pixels per frame, not 3.3.
*Fix:* Decide on one unit (seconds is conventional) and convert immediately. If the API returns milliseconds, divide by 1000 before storing delta time.

**7. Running the render without a frame cap during development, then shipping with vsync on.**
Your code works fine at 240 FPS uncapped. You ship with vsync, the game drops to 60 FPS, and something that was imperceptibly frame-rate-dependent is suddenly visible.
*Fix:* Test at multiple frame rates early and often. Add a toggle in your debug menu.

---

## Terms Used

- **Game loop**: the central while-loop that drives every game, repeating input-update-render indefinitely until the game exits.
- **Frame**: one complete pass through the game loop — one cycle of input, update, and render.
- **Tick**: roughly synonymous with frame; sometimes used specifically for the simulation/update step in engines that separate physics from rendering.
- **Frame rate (FPS)**: how many frames complete per second. Higher FPS means more updates and images per second.
- **Delta time (dt)**: the elapsed time in seconds between the start of the current frame and the start of the previous frame. Used to make motion frame-rate-independent.
- **Frame-rate independence**: the property that gameplay outcomes (object positions, timings, physics) are the same regardless of frame rate.
- **Variable timestep**: a loop where each update step advances simulation by the actual elapsed real time, which varies frame to frame. Simple to implement; sufficient for most games when used with delta time.
- **Fixed timestep**: a loop where physics/simulation advances in constant-size steps regardless of real time, using an accumulator to reconcile real time with simulation time. More stable and deterministic; preferred for physics-heavy or multiplayer games.
- **Accumulator**: in a fixed-timestep loop, the running total of real time that has not yet been consumed by simulation steps.
- **Input phase**: the first phase of the game loop, collecting player actions from hardware.
- **Update phase**: the second phase, advancing game state using this frame's input and delta time.
- **Render phase**: the third phase, translating current game state into pixels on screen.
- **Vsync (vertical synchronization)**: hardware/driver feature that locks the swap of screen buffers to the monitor's refresh cycle, preventing screen tearing and capping frame rate at the monitor's refresh rate.
- **Buffer flip / present**: the operation that swaps the back buffer (where you have been drawing) with the front buffer (what the monitor is displaying), making the rendered frame visible.
- **Spiral of death**: a failure mode where a slow frame causes a larger delta time, which causes the update phase to do more work, which makes the next frame slower, in a worsening cycle. Clamping delta time prevents this.

---

## Going Deeper

Before moving to L02, spend time with these:

**Practice:**
- Add a second object (an enemy or a collectible) that moves automatically — a bouncing ball, for example. Verify it moves at a consistent speed across frame rates.
- Add a simple timer that counts down from 10 seconds and prints "time's up!" when it reaches zero. The timer must use delta time so it expires in exactly 10 real seconds regardless of FPS.
- Try pausing the game: when `P` is pressed, stop advancing delta time (set it to zero in the update, or skip the update phase). The render keeps running so the last frame stays visible. This is the simplest pause implementation.

**Read:**
- Glenn Fiedler, "Fix Your Timestep!" (gafferongames.com, 2004) — the canonical article on fixed-vs-variable timestep. Still referenced by professionals two decades later. Short and precise.
- The Pygame documentation on `Clock.tick()` and `Clock.get_fps()` if you used Pygame. Understanding what `tick()` does (delay to hit a target FPS, return actual elapsed ms) prevents common timing bugs.
- Your chosen engine's documentation on its built-in delta time. Know whether it is in seconds or milliseconds, whether it is smoothed, and whether there is a separate fixed delta.

**Notice in the wild:**
- Open any game you own and watch a moving object at different frame rate caps. If the speed changes, the developer missed a delta-time multiplication somewhere.
- Look up "physics update rate" in any engine documentation. Notice how the engine separates it from render frame rate — that is the fixed-timestep pattern in production.

---

The game loop you have just written is the absolute foundation of every game ever shipped. Pong ran on it in 1972. AAA titles run on it today. The only thing that has changed is what happens *inside* the loop — how the input is interpreted, how the world is structured, and how the render pipeline works.

Right now your loop is a single flat sequence: check a few variables, move one rect, draw one rect. It works. But imagine your game grows: you add an enemy, then a dozen enemies, then particles, then a camera, then a UI. Each of those needs its own update logic and its own draw call. You could keep adding more code to the single loop function — and many developers do, at first — but it quickly becomes impossible to reason about. Who updates before whom? What if an enemy needs to know the player's position before the player has been updated this frame?

That is the problem L02 addresses. Rather than keeping all state in scattered variables and all logic inline in the loop, you group each "thing" in the game — the player, each enemy, each bullet — into an **object** that owns its own state and knows how to update and draw itself. The loop gets cleaner: it just calls `update` and `draw` on each object in turn. The structure that emerges naturally from this reflex is the Object-Oriented First Draft — and it is where every programmer's game-architecture journey really begins.
