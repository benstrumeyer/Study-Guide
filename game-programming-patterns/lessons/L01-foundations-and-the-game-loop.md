# L01 — The Heartbeat: What a Pattern Is, and the Loop That Drives Every Game

> **Every game is a machine that converts time into experience**: the game loop is the crankshaft — if it runs unevenly, the whole machine shakes apart.

**Tier:** Beginner  ·  **Lesson handle:** Write a fixed-timestep game loop (with an accumulator that decouples simulation rate from render rate) and explain in plain English why a naive "update as fast as you can" loop breaks on different hardware.

---

## Intuition

Imagine you are a conductor leading an orchestra. You set the tempo — 120 beats per minute — and every musician follows that pulse regardless of how long each player personally takes to think between notes. The violinist might finish her phrase in half a beat; the tuba player might need a full beat. You don't care. What you care about is that the music plays at the right speed for the audience, that no instrument runs ahead of or behind the pulse, and that the whole performance sounds the same whether you play in a small rehearsal room or a massive concert hall.

A game loop is that conductor. The "musicians" are your systems — physics, AI, animation, audio, input reading. The "audience" is the player, whose screen refreshes at some fixed rate they cannot control. Your job as the loop designer is to make sure the game's internal tempo stays consistent regardless of the hardware it runs on, the number of enemies currently on screen, or whether the garbage collector just hiccuped.

Now consider what happens if you fire the conductor and let each musician play as fast as they personally can. In a fast computer room, the violinist blazes through every phrase and the whole piece finishes in thirty seconds. In a slow room, it takes three hours. That is the naive "update as fast as you can" loop. It is the source of some of gaming's most infamous bugs: a physics engine that simulates faster on modern CPUs and sends your character flying through walls, an enemy AI that becomes unbeatable at 200 FPS and brain-dead at 30.

Keep the conductor image in mind. Every concept in this lesson is just a way of formalizing what a conductor already does.

---

## What's Actually Happening

### What a Design Pattern Is (and Is Not)

Before we write a single line of loop code, we need to understand what we are studying.

A design pattern is a named, reusable solution to a recurring problem in software design. The name matters — once a team shares the vocabulary, you can say "we're using an Observer here" and everyone knows the structure, the tradeoffs, and the danger zones without a thirty-minute explanation.

Robert Nystrom's book *Game Programming Patterns* — freely available at gameprogrammingpatterns.com — opens with a crucial warning that most tutorials omit: patterns are tools, not laws. Nystrom writes with deep skepticism toward the kind of cargo-cult architecture where every problem is solved by applying the most impressive-sounding pattern. His framing throughout the book is always: here is the **problem** the pattern addresses, here is the **mechanism** by which it solves it, here is **when** you should reach for it, and here is the **cost** you will pay. That four-part framing — problem, mechanism, when, cost — is how every pattern in this guide will be taught.

The game loop is the first pattern because it is unavoidable. Every game has one, even if the developer never consciously designed it. Understanding it deeply is the prerequisite to everything else.

### The Problem the Game Loop Solves

Traditional programs run, produce output, and stop. A word processor waits for the user to type, responds, and waits again. The operating system's event loop handles this naturally: wake on input, process, sleep.

Games are different. Even when the player presses nothing, the world must keep moving. Enemies patrol. Fire flickers. Music plays. A game is a real-time simulation, not a reactive program. You cannot simply wait for input — you must advance time continuously, even in the absence of interaction.

The naive solution is:

```
// Pseudocode — DO NOT ship this
while (gameIsRunning) {
    processInput()
    update()
    render()
}
```

This works. It processes input, advances the simulation, draws a frame, and repeats. The problem is buried in the word "repeats." How fast does it repeat? As fast as the computer can go. On a 1990s machine, that might be 30 times per second. On a 2025 gaming PC, it might be 10,000 times per second. On a phone with thermal throttling, it might drop to 5 times per second mid-session.

Every one of those is a different game experience. If your physics step moves a ball forward by 10 pixels per update, the ball travels 300 pixels per second at 30 FPS, but 100,000 pixels per second at 10,000 FPS. It tunnels through walls. It exits the level before the player can blink.

### Decoupling Game Time from Processor Speed

The fix has two flavors. Understanding both is essential.

**Variable timestep (delta time):** Instead of moving the ball 10 pixels per update, you measure how much real-world time has passed since the last update (the "delta") and move the ball `speed * delta` units. At 30 FPS, delta is roughly 33 milliseconds; at 60 FPS, it's roughly 16 milliseconds. The product is constant: the ball always travels the same distance per real second regardless of frame rate.

```
// Variable timestep pseudocode
lastTime = getCurrentTime()
while (gameIsRunning) {
    currentTime = getCurrentTime()
    deltaTime = currentTime - lastTime
    lastTime = currentTime

    processInput()
    update(deltaTime)   // physics moves by speed * deltaTime
    render()
}
```

This is elegant and many simple games use it. But it has a quiet flaw: physics integrated with a variable timestep is **non-deterministic**. Run the same game twice with slightly different frame rates and the ball lands in a slightly different place. This is usually acceptable for a single-player action game but catastrophic for lockstep multiplayer, replay systems, or physics-heavy simulations that need reproducible results.

Variable timestep also has a pathological failure mode called the **spiral of death**.

### The Spiral of Death

Imagine your update step takes 20 ms to run. At 50 FPS, that is fine — you have 20 ms of budget per frame. But now a background task spikes. Your update takes 50 ms. So the frame took 50 ms of real time, which means delta is 50 ms, which means you need to simulate 50 ms of game time in the next frame. Simulating 50 ms of game time takes 80 ms because your simulation cost scales with the amount of time simulated. Now delta is 80 ms. Now simulation takes 120 ms. And so on. The game slows to a crawl in an accelerating death spiral because every late frame makes the next frame later.

The spiral of death is not hypothetical. It has shipped in real games. It is one of the most important failure modes to understand.

### Fixed Timestep with an Accumulator

The canonical solution — popularized by Glenn Fiedler's "Fix Your Timestep!" article (2004) and taught in Nystrom's book — is the **fixed-timestep loop with an accumulator**.

The key insight: separate the simulation rate from the render rate.

- The **simulation** always advances in fixed steps (e.g., 16 ms per tick, representing 60 Hz physics).
- The **renderer** draws as fast as the hardware allows, potentially faster or slower than the simulation rate.
- An **accumulator** holds leftover real time that has not yet been simulated.

Here is the mechanism in pseudocode:

```
// Fixed-timestep loop with accumulator
// Pseudocode — illustrative, not language-specific

MS_PER_TICK  = 16          // simulate at 60 Hz (16 ms per physics step)
MAX_DELTA    = 250         // spiral-of-death cap: never simulate more than 250 ms at once

lastTime     = getCurrentTime()
accumulator  = 0

while (gameIsRunning) {
    currentTime  = getCurrentTime()
    frameTime    = currentTime - lastTime
    lastTime     = currentTime

    // Cap to prevent spiral of death
    if (frameTime > MAX_DELTA) {
        frameTime = MAX_DELTA
    }

    accumulator += frameTime

    // Drain the accumulator in fixed steps
    while (accumulator >= MS_PER_TICK) {
        processInput()
        update(MS_PER_TICK)     // simulation step is always exactly 16 ms
        accumulator -= MS_PER_TICK
    }

    // Render at whatever rate the hardware supports
    // alpha is the fraction of a tick we are "ahead" — used for interpolation
    alpha = accumulator / MS_PER_TICK
    render(alpha)
}
```

Walk through what this does step by step.

**Frame time measured, not assumed.** You measure how much real time passed since the last frame. You do not assume it was 16 ms.

**Accumulator fills up.** If the frame took 20 ms of real time, the accumulator holds 20 ms of un-simulated time.

**Inner loop drains the accumulator in fixed steps.** If the accumulator holds 20 ms and each tick is 16 ms, you run one tick (consuming 16 ms) and 4 ms remains. Next frame, you add that frame's real time to the 4 ms remainder. Eventually, you accumulate another full 16 ms and run another tick.

**Simulation is decoupled from render rate.** If you are running at 120 FPS (8.3 ms per frame), most frames produce zero ticks — the accumulator hasn't filled up yet. If you are running at 30 FPS (33 ms per frame), each frame produces two ticks. Either way, the game simulates at exactly 60 Hz regardless of render rate.

**The spiral-of-death cap.** If your update is catastrophically slow (100 ms in a single frame), you cap `frameTime` at `MAX_DELTA`. This means the game appears to slow down in real time — it runs in slow motion — rather than spiraling. Slow motion is survivable. An infinite loop is not.

**Alpha for render interpolation.** After draining the accumulator, some fractional time may remain. The render sees `alpha` — a value between 0 and 1 representing how far between the last tick and the next tick we currently are. A sophisticated renderer can interpolate object positions between their current and previous tick state using alpha, producing visually smooth motion even when the render rate is not a multiple of the tick rate. Simple games often ignore alpha and just render state from the most recent tick, accepting minor visual jitter.

```python
def render(alpha):
    # blend between last tick's position and this tick's position
    interpolated = lerp(previous_position, current_position, alpha)
    draw(interpolated)

def lerp(a, b, t):
    return a + (b - a) * t
```

### Frames and Ticks: Two Clocks

It helps to think of your game as having two clocks.

**The tick clock** is your simulation heartbeat. It beats at a fixed rate — say, 60 Hz. Physics, AI, game logic, and input processing all happen on tick boundaries. The tick clock is deterministic: given the same inputs, the same sequence of ticks always produces the same result.

**The frame clock** is your render heartbeat. It beats as fast as the hardware allows, constrained by vsync if enabled. Rendering is expensive and not deterministic in cost — a complex scene takes longer to draw than a simple one. The frame clock drives the GPU.

The accumulator is the translator between the two clocks. It converts real elapsed time into discrete ticks for the simulation clock, and passes the fractional remainder to the render clock for interpolation.

### Vsync and Frame Rate

**Vsync** (vertical synchronization) is a GPU feature that locks the frame rate to the monitor's refresh rate — typically 60 Hz, 120 Hz, or 144 Hz. When vsync is off, the GPU renders as fast as possible, which can cause "screen tearing" (the monitor displays two partial frames simultaneously) but maximizes throughput. When vsync is on, the GPU waits for the monitor's vertical blanking interval before swapping frame buffers, eliminating tearing at the cost of latency.

From the game loop's perspective, vsync is just a cap on how frequently `render()` is called. Your fixed-timestep logic should be indifferent to whether vsync is enabled — the accumulator handles whatever frame rate arrives.

**Frame rate targets** (30 FPS, 60 FPS, 120 FPS) are a separate concern from tick rate. Many console games run at 30 FPS for rendering but simulate physics at 60 Hz internally. Many competitive PC games target 120–144 FPS for rendering while simulating at 64 Hz (a common competitive FPS tick rate). The fixed-timestep loop makes these separations clean and intentional rather than accidental.

### Why "Update as Fast as You Can" Breaks on Different Hardware

It is worth being explicit about every way the naive loop fails, because understanding the failure modes is what makes the fix obvious.

**Physics integration error.** Most physics uses numerical integration — Euler, Verlet, Runge-Kutta. These methods assume small, consistent timesteps. With a large or wildly variable step, integration error accumulates. The ball that was supposed to hit the wall instead passes through it because the physics step was large enough to teleport it from one side to the other.

**Speed scaling.** Any code that moves an object a fixed number of pixels per frame instead of pixels per second will run at different game speeds on different hardware. This was common in 1990s DOS games — they literally ran too fast on faster CPUs and required slowdown hacks.

**Gameplay logic.** If your AI makes a decision every frame ("should I attack?"), faster hardware produces more decisions per second, which can make AI feel superhuman. If your power-up timer counts down by one per frame, it drains faster at higher frame rates.

**Audio sync.** Audio systems are often driven independently of the main loop. If the game logic runs at unpredictable rates, audio events (footstep sounds, explosion effects) get triggered at wrong times relative to the animation.

**Reproducibility.** Without a deterministic tick rate, a replay system that records inputs and plays them back will diverge — the game was simulated with different timesteps during recording and playback.

All of these issues disappear once the simulation runs at a fixed rate. The only remaining variable is how often the renderer runs, and rendering is already expected to be variable.

---

## The Workflow (copy this)

When building a game loop from scratch, follow this sequence:

1. **Choose your tick rate.** Pick a fixed simulation frequency appropriate for your game type. 60 Hz (16.67 ms per tick) is common for most games. Physics-heavy simulations sometimes use 120 Hz. Fighting games often use 60 Hz for network synchronization.

2. **Measure real elapsed time.** Use the highest-resolution timer available on your platform (`std::chrono::high_resolution_clock` in C++, `performance.now()` in JavaScript, `Time.time` in Unity). Never assume the frame took a fixed amount of time.

3. **Set a max delta cap.** Choose a ceiling for the frame time you will simulate (e.g., 250 ms). This is your spiral-of-death guard. If the real frame took longer, cap it and accept slow motion.

4. **Accumulate time and drain in fixed steps.** Add the (capped) frame time to your accumulator. Run as many fixed-size simulation steps as the accumulator allows, subtracting the tick duration after each one.

5. **Simulate at the tick level.** Inside each tick: read input snapshot, advance physics, run AI, update game state. Do not render here.

6. **Render with the fractional alpha.** After the inner loop, compute `alpha = accumulator / tickDuration`. Pass alpha to your renderer for interpolation between the previous and current game state if you need smooth visuals. For a first implementation, skip interpolation and just render the current state.

7. **Profile and tune.** Measure how long your `update()` and `render()` calls actually take. If `update()` frequently exceeds your tick budget, you have a performance problem unrelated to loop design — the loop structure will not save you from a simulation that simply costs too much.

---

## Produce the Artifact

Your task is to write a working fixed-timestep loop and explain in plain English why the naive version breaks.

### Step 1 — Write the loop

Write it in any language you know. Here is a complete, runnable example in Python-flavored pseudocode that you can translate:

```python
import time

TICK_RATE    = 60                        # ticks per second
MS_PER_TICK  = 1000 / TICK_RATE         # milliseconds per tick (~16.67)
MAX_DELTA    = 250                       # spiral-of-death cap (ms)

def get_ms():
    return time.time() * 1000           # current time in milliseconds

def process_input():
    pass                                 # read keyboard/mouse/controller state

def update(dt_ms):
    pass                                 # advance simulation by exactly dt_ms

def render(alpha):
    pass                                 # draw interpolated frame

# --- Main loop ---
last_time   = get_ms()
accumulator = 0.0

running = True
while running:
    current_time  = get_ms()
    frame_time    = current_time - last_time
    last_time     = current_time

    if frame_time > MAX_DELTA:
        frame_time = MAX_DELTA           # cap: prefer slow-motion over spiral

    accumulator += frame_time

    while accumulator >= MS_PER_TICK:
        process_input()
        update(MS_PER_TICK)
        accumulator -= MS_PER_TICK

    alpha = accumulator / MS_PER_TICK   # fractional tick progress
    render(alpha)
```

Annotate every variable and every `while` with a comment explaining what it represents. The annotation is part of the artifact — it proves you understand each piece, not just that you copied it.

### Step 2 — Write the plain-English explanation

In three to five paragraphs (no bullet points, no code), explain:

- What the naive loop does and why it is wrong.
- What "decoupling simulation from render" means in human terms.
- What the accumulator is and why it is the key mechanism.
- What the spiral of death is and how the cap prevents it.
- What alpha represents and when you would use it.

Aim to explain it well enough that a non-programmer friend could follow the argument, even if they could not write the code. If you can explain it clearly, you understand it. If you find yourself reaching for jargon to fill gaps, go back and reread the mechanism section.

### Step 3 — Self-check

Ask yourself these questions. If you cannot answer them confidently without looking, reread the relevant section:

- If I set `MS_PER_TICK = 8` (120 Hz simulation) and my monitor runs at 60 FPS, roughly how many ticks happen per rendered frame on average?
- My game runs perfectly on my laptop. A friend runs it on a machine five times slower. Without a fixed timestep, what will they experience?
- I set `MAX_DELTA = 250`. My update function takes 300 ms due to a one-time asset load. What happens during that frame?
- What is alpha when the accumulator holds exactly half a tick's worth of time?

Answers: approximately 2 ticks per frame; they experience either slow physics or fast physics depending on which direction "five times slower" goes (slower CPU = fewer frames = faster physics per second with naive loop); the frame time is capped at 250 ms and the game ticks normally, giving a brief stutter but no spiral; alpha = 0.5.

---

## Pitfalls

1. **Floating-point accumulator drift.** Accumulating frame times as floats introduces tiny rounding errors over millions of frames. On a long session, the accumulated drift can cause the inner loop to skip a tick or run one extra.  
   *Fix:* Use integer microseconds internally (not floating-point milliseconds) if you need long-session precision. Most games are fine with float64; avoid float32 for timekeeping.

2. **Reading input inside the inner loop.** If you call `processInput()` once per tick but there are two ticks in a single frame, you may process stale input on the second tick or miss events.  
   *Fix:* Read input once per frame, before the inner loop, and pass the snapshot into each tick. Event-based input (button press/release) should be collected into a queue that is drained once per tick.

3. **Rendering inside the tick loop.** Some beginners put `render()` inside the inner `while`, rendering multiple times when the accumulator overflows.  
   *Fix:* Render exactly once per frame, after the inner loop. Rendering is expensive; running it multiple times per frame is counterproductive and defeats the purpose of the separation.

4. **Ignoring the MAX_DELTA cap.** Skipping the cap to be "more accurate" invites the spiral of death on any machine that has a momentary slowdown.  
   *Fix:* Always include the cap. The value of 250 ms is a sensible starting point for most games. Lower values (100 ms) are appropriate if your simulation must not tolerate even brief slow-motion.

5. **Treating tick rate as frame rate.** Setting `MS_PER_TICK = 1000 / 60` and then assuming the game runs at 60 FPS conflates two separate concepts.  
   *Fix:* The tick rate governs simulation speed; the frame rate governs render speed. They are independent. Document both explicitly in your codebase.

6. **Skipping interpolation and wondering why motion looks jerky.** If your render rate is 120 Hz and your tick rate is 60 Hz, rendering without interpolation means you will display the same game state twice per tick pair, producing a subtle stutter.  
   *Fix:* Implement state interpolation using alpha. Store the previous tick's position alongside the current tick's position, and lerp between them by alpha in the renderer.

7. **Using wall-clock time for gameplay logic.** Some developers query real time inside `update()` to drive animations or events, bypassing the fixed timestep entirely.  
   *Fix:* Inside `update()`, use the simulation time (accumulated tick count times `MS_PER_TICK`), not real wall-clock time. Real time inside the simulation loop breaks determinism.

---

## Terms Used

- **Design pattern:** A named, reusable solution to a recurring software design problem. Documented with problem, mechanism, when-to-use, and cost.
- **Game loop:** The central loop of a game program that continuously processes input, advances simulation, and renders frames until the game exits.
- **Frame:** One execution of the render portion of the loop. Corresponds to one image drawn to the screen.
- **Tick:** One execution of the simulation/update portion of the loop at a fixed timestep. Also called a "simulation step" or "update step."
- **Frame rate (FPS):** Frames per second — how often the renderer produces a new image. Variable unless capped by vsync or a frame limiter.
- **Tick rate:** How often the simulation advances per second. Fixed by design. Measured in Hz.
- **Delta time (dt):** The real elapsed time between the previous and current frame, used in variable-timestep loops to scale movement and physics.
- **Accumulator:** A variable that holds un-simulated real time. Filled each frame by the real elapsed time; drained by running fixed-duration ticks.
- **Fixed timestep:** A loop design in which the simulation always advances by the same duration per tick, regardless of how much real time has passed.
- **Variable timestep:** A loop design in which the simulation step duration equals the real elapsed frame time. Simpler but non-deterministic.
- **Spiral of death:** A failure mode where slow frames cause larger deltas, which cause more expensive simulations, which cause slower frames, in an accelerating loop that eventually makes the game unresponsive.
- **MAX_DELTA cap:** An upper bound on the frame time fed to the accumulator, preventing the spiral of death by accepting slow motion over infinite lag.
- **Alpha (render interpolation factor):** The fractional portion of a tick that remains in the accumulator after draining. Values 0.0–1.0. Used to interpolate rendered positions between the previous and current simulation state.
- **Vsync (vertical synchronization):** A GPU feature that limits frame output to the monitor's refresh rate to eliminate screen tearing.
- **Screen tearing:** A visual artifact where two partial frames are visible simultaneously because the GPU swapped buffers mid-refresh.
- **Numerical integration:** Mathematical techniques for approximating the solution to differential equations over small timesteps. Used in physics engines. Accuracy depends on step size consistency.
- **Determinism:** The property that a simulation produces identical results given identical inputs, regardless of when or how fast it runs. Required for replay systems and lockstep multiplayer.
- **State interpolation:** Blending between two consecutive simulation states (previous tick and current tick) using alpha, producing smooth rendered motion at any frame rate.

---

## Going Deeper

**Practice before moving on:**

- Implement the loop above in your language of choice. Add a simple bouncing ball: a position, a velocity, and gravity applied each tick. Confirm that the ball behaves identically at 30 FPS and at 120 FPS by adding a frame rate cap and toggling it.
- Add a basic render interpolation: store `previousPosition` alongside `currentPosition` in your ball, and render `lerp(previousPosition, currentPosition, alpha)` instead of `currentPosition`. Notice how jitter changes.
- Deliberately remove the MAX_DELTA cap and simulate a spike (sleep for 500 ms inside your update once). Watch the spiral of death in action — then restore the cap and watch the game recover gracefully.
- Read Glenn Fiedler's "Fix Your Timestep!" article (gafferongames.com). It covers the same material with slightly different framing and is worth reading even if you feel confident now.
- Read the Game Loop chapter of Robert Nystrom's *Game Programming Patterns* (gameprogrammingpatterns.com/game-loop.html). It is free, concise, and will reinforce what you learned here with Nystrom's characteristic dry humor.

**Before Rung 2:**

Make sure you can answer without hesitation: what is a tick, what is a frame, what is the accumulator, and why does a naive loop produce different physics speeds on different hardware? If any of those produce even a moment of uncertainty, reread the relevant section — Rung 2 builds directly on this foundation.

**Bridging to L02 — The Update Method:**

Once the game loop is pumping ticks reliably, the next question is: what exactly does `update()` call? A real game has hundreds of entities — enemies, projectiles, pickups, NPCs, particle emitters. Someone has to decide which entities get updated each tick, in what order, and how to add or remove entities without breaking the loop mid-iteration. That is the Update Method pattern: giving each game entity its own `update(dt)` function and letting the loop call them uniformly, so the game loop itself knows nothing about enemies or fireballs — only that every active object gets ticked. Rung 2 teaches you how to build that system correctly, why iteration order matters, and what happens when an entity modifies the entity list while the loop is running.

The heartbeat is steady. Now we need to decide who listens to it.
