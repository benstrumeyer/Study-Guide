# L01 — The Game Is a Loop: Frames, Motion, and the Illusion of Life

> **Every game ever made is a lie your eyes are happy to believe**: a program that redraws a still image so fast your brain stitches the frames into motion.

**Tier:** Beginner  ·  **Lesson handle:** Explain, using a flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.

---

## Intuition

Dig out a corner of your memory from when you were a kid, bored in class. You took a stack of index cards and drew a stick figure in the bottom-right corner of each one. On card one the figure stands still. On card two it lifts its left foot a centimeter. Card three, two centimeters. Card four, mid-stride. You kept going for thirty cards until the figure had walked clear across the page. Then you held the whole stack against your thumb, bent it back, and let the cards riffle through — and there it was: a walking person, alive and moving, conjured from nothing but thirty frozen drawings and a rubber band.

That is a flipbook. And that is exactly what a video game is.

A game is not a movie that you watch. It is not a spreadsheet you fill in. It is a program that, from the moment you press Start to the moment you quit, does the same thing over and over as fast as it possibly can:

1. **Look at the world** — what is the player doing? What time is it? Where is every object?
2. **Update the world** — move things, apply physics, check if the bullet hit the enemy.
3. **Draw the world** — paint every pixel of the current state onto the screen.

Then immediately do it again. And again. And again — sixty times a second if you're lucky, thirty times a second if the hardware is struggling, 144 times a second on a gaming monitor that doesn't let the eyes rest for even a millisecond.

Each pass through that cycle is one **frame**. Each frame is one index card. The speed at which you flip the cards is your **frames per second**, or FPS. Your brain, just like it did with the flipbook, fuses the cards together and perceives continuous motion.

The loop never stops. It doesn't pause to think. It doesn't take a coffee break between frames. That endless, relentless cycle is the heartbeat of every game ever made — from Pong in 1972 to whatever open-world epic shipped this morning.

---

## What's Actually Happening

### The Screen Is a Grid of Tiny Lights

Before we talk about the loop, we need to understand what the loop is working with.

Your monitor is a grid of tiny lights called **pixels** (short for "picture elements"). A 1920×1080 screen has roughly two million of them arranged in 1,080 rows of 1,920 columns each. Each pixel can be told to shine any color. When the game loop finishes drawing a frame, it hands the GPU a complete description of what color every one of those two million pixels should be — and the monitor lights them all up simultaneously. That snapshot is a single frame.

The key insight: the screen has no memory of what it just showed. It doesn't know a bullet was in the upper-left corner last frame. The moment a new frame arrives, it lights up the new pattern and forgets the old one completely. If you want the bullet to appear to have moved, you have to tell the screen where it is *now*, every single frame. If you forget to draw it, it vanishes. The world exists only because the game loop keeps insisting it does, sixty times a second.

### Persistence of Vision and Why the Lie Works

The reason the flipbook trick works — and the reason video games work — is rooted in how your visual system processes time. Your eyes don't take perfect continuous photographs of reality. Your retina's photoreceptors need a small amount of time to reset after being stimulated. If an image changes faster than your reset rate, your brain interpolates between the states and perceives smooth motion rather than a series of frozen snapshots.

This effect is sometimes called **persistence of vision**, though the full neuroscience is more complex (the brain's motion-perception system fills in a great deal). The practical result is the same: if you update the screen fast enough, you get the perception of life.

Early silent films ran at 16–18 frames per second, which was fast enough to fool the brain into seeing motion but not fast enough to feel truly smooth — you can still perceive a slight flicker. Modern cinema standardized at 24 fps, which feels natural for film. Games conventionally target 30 fps as a minimum for "playable" and 60 fps for "smooth." Competitive gamers and high-refresh-rate monitors push to 144 fps, 240 fps, or beyond, because at those rates the cursor movement and the visual feedback feel instantaneous rather than slightly lagged.

The FPS number matters enormously for how games *feel*, not just how they *look*. We will explore this in depth at higher rungs. For now: more frames per second means the loop runs more often, which means the world updates more often, which means motion is smoother and input feels more responsive.

### A Game vs. a Static Program

Think about a word processor. You open it, a blank page appears, and then the program waits. It does nothing. It burns no CPU time painting the screen over and over. It simply idles until you press a key, and then it reacts to that one event, updates the document, and goes back to waiting.

This is called an **event-driven** architecture, and it is perfectly sensible for a tool that only needs to respond to human input. The screen only needs to change when something changes.

A game cannot work this way. Even if the player puts down the controller and watches, the game world has to keep running. Rain keeps falling. Enemies keep patrolling. Fire keeps burning. Physics keeps simulating gravity. A timer keeps ticking toward the next wave. The game world is **real-time** — it advances whether or not the player does anything.

This is the foundational difference between a game and most other software:

| Program type | When does it do work? |
|---|---|
| Word processor, spreadsheet | Only when the user inputs something |
| Web server | Only when a request arrives |
| **Game** | **Every single frame, constantly, forever** |

The game loop is the mechanism that makes real-time possible. It runs flat-out, frame after frame, keeping the world alive.

### Turn-Based Is Still a Loop — Just a Slower One

You might be thinking: "What about turn-based games? Chess doesn't need 60 fps." That's true — and this is an important nuance.

In a turn-based game, the *game rules* only advance when the player takes an action. The player moves a piece, then the AI moves, then the player moves again. But the *rendering loop* still runs constantly. The board still has to be drawn to the screen every frame. Animations (a piece sliding across the board, a highlight blinking on the selected square) still run in real time. The UI still needs to respond instantly if you hover over a piece.

The distinction is between the **simulation tick rate** (how often the game world's rules advance) and the **render rate** (how often the screen is redrawn). In a turn-based game, the simulation might advance only when the player clicks, but the render loop keeps going at full speed regardless.

At higher rungs you will learn to decouple these two rates — separating "how fast I update the physics" from "how fast I draw the screen" — because they have different requirements and different performance characteristics. For now, the key insight is: **the render loop runs constantly in all games**. The distinction between real-time and turn-based is about when the *rules* advance, not about whether the loop exists.

### The Three Jobs of Every Frame

Every frame the loop performs exactly three jobs, in order. Different engines give them different names, but the responsibilities are universal:

**Job 1: Input / Read the World**

Before anything can happen, the game needs to know the current state of the universe. This means:
- Polling the keyboard, mouse, controller, or touchscreen: "What buttons are pressed right now?"
- Reading any pending network messages in a multiplayer game: "Did another player just shoot?"
- Reading the current time: "How many milliseconds have passed since the last frame?"

That last point — reading how much time has passed — is more important than it first appears. A frame doesn't always take the same amount of time. Frame one might take 16 milliseconds (60 fps). Frame two might take 33 milliseconds (30 fps) because something expensive happened. If the player's character moves 5 pixels per frame, they will move twice as slowly during the slow frame. The solution is to express all movement in terms of time rather than frames — "move 300 pixels per second" rather than "move 5 pixels per frame" — so that speed stays consistent regardless of FPS. This is called **delta time**, and it is one of the first real techniques you will learn in L02.

**Job 2: Update the World**

With fresh input in hand, the game advances its **world state**. World state is the complete description of everything that exists: every object's position, velocity, health points, animation frame, and relationship to every other object.

During the update step:
- The player character moves based on the input gathered in step 1.
- Enemies execute their AI behavior (patrol, chase, attack).
- Physics runs: gravity pulls objects down, collisions are detected and resolved.
- Game rules are checked: did a bullet hit an enemy? Is the player's health at zero? Did the timer run out?
- Any state changes are committed: "Enemy 3 is now dead. Remove it from the active list."

The update step is purely logical. It manipulates numbers in memory. It does not touch the screen at all. The screen hasn't been told anything yet.

**Job 3: Render / Draw the World**

Once the world state has been fully updated, the game draws it. The renderer walks through every object in the world state and paints it onto the screen at its current position with its current appearance.

In a 2D game, this might mean drawing background tiles first, then character sprites, then UI elements on top — ordering matters because later drawings cover earlier ones, like layers in a painting.

In a 3D game, the renderer sends geometry to the GPU, which runs shaders and produces a depth-sorted image of the 3D scene.

Once rendering is complete, the finished frame is handed to the display. Then the loop immediately jumps back to step 1 and starts the next frame.

The separation of Update and Render is not just aesthetic — it is architecturally important. It means you can change how the world looks without touching the logic, and vice versa. It means you can run the game logic faster or slower than the render rate. It means the renderer can interpolate between two logical states for silky-smooth visuals even if the physics simulation runs at a fixed low tick rate. All of that comes later. For now, know that the separation is deliberate and valuable.

### What "World State" Means

The concept of **world state** is worth dwelling on because it is foundational to every lesson that follows.

A game's world state is the complete set of variables that describe the game at a single instant in time. If you saved every variable to a file and loaded it back later, the game should look and behave exactly as it did at that moment. (This is, in fact, how save games and replays work.)

World state might include:
- The player's X and Y position: `player.x = 340, player.y = 512`
- The player's current health: `player.health = 75`
- A list of all enemies, each with their own position, health, and state
- The current score: `score = 14200`
- The elapsed time: `gameTime = 127.4 seconds`
- Which sound effects are currently playing
- Which particles are currently active

Every frame, the update step reads the old world state and produces a new world state. The render step reads the new world state and draws it. The world state is the shared language between logic and rendering.

This model — state in, state out, render state — is one of the cleanest ideas in software engineering, and it appears not just in games but in UI frameworks, simulations, and server architectures. When you understand it deeply, you understand a lot.

### The Loop in Code — A First Glimpse

You don't need to understand every detail of the following, but seeing it once gives the abstract loop a concrete shape. This is pseudocode — intentionally simplified, engine-agnostic, and not tied to any specific syntax:

```
// Setup: run once before the loop begins
initialize_world()

// The main loop: runs until the game is quit
while game_is_running:
    delta_time = time_since_last_frame()

    // Job 1: Read input and time
    input = read_input()

    // Job 2: Update the world
    update_world(input, delta_time)

    // Job 3: Draw the world
    render_world()

    // Optionally: sleep until next frame target
    wait_for_next_frame()
```

That's it. Every game you have ever played — from *Super Mario Bros.* to *The Witcher 3* to *Minecraft* — is this loop. The contents of `update_world()` and `render_world()` grow from a few dozen lines to millions of lines of code, but the loop itself never changes.

Real engines abstract this loop from you. In Unity you implement `Update()` and the engine calls it every frame. In Godot you implement `_process(delta)`. In a browser game you call `requestAnimationFrame()`. In Pygame you write the while loop yourself. Different surfaces, identical structure underneath.

### How Fast Is Fast Enough?

We established that more FPS is generally better. But why does 60 feel smooth while 15 feels choppy? And is there a point of diminishing returns?

At **15 fps**, each frame takes about 67 milliseconds. Objects can jump noticeable distances between frames. Your eyes can perceive the individual frames. Motion feels like a slideshow.

At **30 fps**, each frame takes about 33 milliseconds. For slow-paced games — a puzzle game, a slow RPG, a cinematic narrative game — this is often acceptable. The brain can follow the motion, though fast-moving objects may blur or stutter.

At **60 fps**, each frame takes about 16 milliseconds. This is the widely accepted standard for "smooth" gameplay. Most competitive games target this. Input latency drops noticeably: you press a button and see the result within 16ms or less, which feels nearly instant.

At **120 fps and above**, the incremental improvement becomes harder for most people to see but easier to *feel*, particularly in mouse movement and first-person camera rotation. High-refresh-rate displays are popular among competitive FPS players precisely because the feedback feels more instantaneous.

There is also a frame rate problem at the other extreme: if a frame takes too long — if `update_world()` or `render_world()` has too much work to do — the frame rate drops below 30, and the game can become unplayable. This is called a **frame rate drop** or a **frame spike**. Managing the budget of work that can happen in one 16ms window is one of the core disciplines of game optimization. We will return to this throughout the guide.

### The Loop and Time Are Inseparable

Here is a subtlety that trips up almost every new game developer: **the game loop and real clock time are not the same thing**.

The loop runs as fast as the hardware allows (unless artificially capped). On a powerful machine, uncapped, the loop might run 800 times per second. On a slow machine, it might run 20 times per second. If the player moves 5 units per frame, they will move 4,000 units per second on the powerful machine and 100 units per second on the slow one. The same code produces completely different game behavior depending on the hardware.

The fix — delta time — makes movement frame-rate-independent by scaling it against the real time elapsed. If the player moves at 300 units per second and the last frame took 0.016 seconds (16ms), you move them 300 × 0.016 = 4.8 units this frame. If the last frame took 0.033 seconds (33ms at 30fps), you move them 300 × 0.033 = 9.9 units — further, because more time passed. At the end of one second, regardless of frame rate, the player has moved approximately 300 units.

Delta time is the first real technique you will implement in L02. I'm mentioning it now because it illustrates something important: the game loop has a relationship with real time that you have to manage consciously. The loop does not automatically know how much time has passed. You have to measure it, record it, and use it.

---

## The Workflow (copy this)

When you sit down to build or study any game — including ones other people have made — use this mental checklist to orient yourself:

1. **Find the loop.** In whatever engine or framework you are using, locate the function or code block that runs every frame. In Unity it's `Update()`. In Godot it's `_process()`. In raw JavaScript it's `requestAnimationFrame()`. In Pygame it's the `while running:` block. If you can find the loop, you can find everything else by starting there.

2. **Find the three jobs.** Inside that loop (or called from it), identify where input is read, where the world is updated, and where things are drawn to the screen. They may be in separate functions, separate files, or even separate threads — but they are always present.

3. **Find the world state.** Identify the variables that describe the game at a moment in time. These are the things that change each frame in the update step and get drawn each frame in the render step. Understanding the world state is understanding what the game *is*.

4. **Watch a single frame.** Mentally or with a debugger, trace through exactly what happens during one pass of the loop. What input arrives? What variables change? What gets drawn? This single-frame inspection is the most powerful debugging tool you have, because if you understand one frame, you understand the entire game.

5. **Ask: what is this frame's delta time?** Get into the habit of noticing whether the code accounts for variable frame time. If it doesn't, flag it as a potential bug. This is the most common beginner mistake, and catching it early saves enormous debugging pain later.

---

## Produce the Artifact

The lesson handle is: *Explain, using a flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.*

Close this document and try to say the following out loud, or write it in your own words. Do not look at notes.

**The flipbook part** (aim for two to three sentences):

> A flipbook creates the illusion of motion by showing many slightly-different still images in rapid succession. Your brain fuses the individual frames into perceived continuous motion — this is called persistence of vision. A video game does exactly the same thing: it draws a new still image to the screen dozens of times per second, and your brain stitches those frames into a living, moving world.

**The loop part** (aim for one clear sentence):

> Because the game must keep drawing new frames constantly, it runs the same sequence of steps over and over in an endless loop for as long as the game is running.

**The three jobs** (name them without looking):

> Every frame, the loop performs three jobs: (1) **read input** — poll the keyboard, mouse, or controller and note how much time has passed; (2) **update the world** — advance physics, AI, and game logic based on that input and time; (3) **render** — draw the current state of the world to the screen.

If you can say all three parts without hesitation, you own this rung. If any part stalls you, reread that section once more and try again. The goal is to be able to explain this to a smart twelve-year-old in under sixty seconds.

---

## Pitfalls

**1. Thinking the loop is optional for simple games.**
"My game is a puzzle game with no animation. Do I really need a loop?" Yes. Even if nothing moves, you still need to detect when the player clicks a tile, update the puzzle state, and redraw the board. The loop is the only mechanism you have for receiving input and reflecting changes. Skipping it means a frozen program.

*Fix:* Always start with a loop, even if the update step initially does almost nothing. You will add to it over time.

**2. Confusing frame rate with game speed.**
Beginners often write `player.x += 5` inside the loop, assuming a fixed frame rate, and then wonder why the player moves at different speeds on different machines or when the frame rate drops.

*Fix:* Express all motion in units per second and multiply by delta time: `player.x += speed * delta_time`. You will implement this in L02.

**3. Doing expensive work inside the loop that should happen once.**
Loading a texture from disk, parsing a file, or creating a large data structure inside the loop body will run that expensive operation every frame — potentially hundreds of times per second. Frame rate will crater.

*Fix:* Load and initialize assets before the loop starts (in a setup/initialization phase). The loop should only use things that are already in memory.

**4. Drawing before updating.**
If you render before you update, the player sees the state from the previous frame for one extra tick. In practice, for one frame this is nearly imperceptible, but it can cause subtle off-by-one bugs in animations and collision detection.

*Fix:* Always follow the order: input → update → render. This is convention for good reason.

**5. Forgetting that the render step overwrites everything.**
New developers sometimes expect that if they didn't draw something this frame, it will still be visible from last frame. It won't. Each frame starts with a blank (or cleared) screen. If you want something to appear, you must draw it every single frame.

*Fix:* Think of each frame as a fresh blank canvas. Every object that should be visible must be explicitly drawn — every time.

**6. Conflating "game paused" with "loop stopped."**
When a player pauses a game, beginners sometimes stop the entire loop. But the pause screen still needs to be drawn, the Escape key still needs to be detected, and background music might still need to tick. Pausing the game means pausing the *simulation*, not the loop.

*Fix:* Keep the loop running always. Use a flag (e.g., `is_paused = true`) to skip the simulation update while still running input and render.

---

## Terms Used

- **Pixel** — A single light-emitting cell in a display grid. A screen is a rectangle of pixels, each capable of showing any color. "Pixel" is short for "picture element."

- **Frame** — One complete still image drawn to the screen by a single pass of the game loop. The sequence of frames creates the illusion of motion.

- **Frames per second (FPS)** — How many frames the game loop completes in one second. Higher FPS means smoother motion and lower input latency. Common targets: 30 fps (acceptable), 60 fps (smooth), 120+ fps (competitive/high-refresh).

- **Game loop / main loop** — The central `while` loop of a game that runs continuously from start to quit, executing input, update, and render on every iteration.

- **Input** — Data from the player (keyboard, mouse, controller, touchscreen) or from external sources (network, sensors), read at the start of each frame.

- **Update** — The phase of each frame where game logic runs: physics, AI, collision detection, score tracking, and all other simulation logic. Changes the world state.

- **Render / draw** — The phase of each frame where the current world state is painted onto the screen. Does not modify logic — only reads state and produces visuals.

- **World state** — The complete set of variables describing every aspect of the game at a given instant: positions, velocities, health points, scores, timers, and so on. The update phase transforms the world state; the render phase displays it.

- **Real-time** — A mode where the game world advances continuously with the passage of real clock time, regardless of player input. Contrasted with turn-based, where the simulation only advances when the player acts.

- **Turn-based** — A game structure where logical turns advance only on player (or AI) action. The render loop still runs continuously; only the simulation is turn-gated.

- **Delta time (dt)** — The real-world time elapsed between the start of the previous frame and the start of the current frame, typically measured in seconds or milliseconds. Used to make motion and simulation frame-rate-independent.

- **Persistence of vision** — The perceptual phenomenon (more precisely: a combination of retinal persistence and the brain's motion-prediction system) by which a rapid sequence of still images is perceived as continuous motion.

- **Frame rate drop / frame spike** — An episode where a single frame takes significantly longer than usual to complete, causing a visible stutter or freeze. Usually caused by an expensive operation in the update or render phase.

- **Event-driven architecture** — A program structure that waits idle until an external event (keypress, click, network message) arrives, then handles it. Efficient for tools and UIs, but insufficient for real-time games that must update continuously.

- **Simulation tick rate** — In games that separate simulation from rendering, the rate at which the game rules/physics update, independent of the visual frame rate.

---

## Going Deeper

Before moving to L02, spend time with each of the following:

**Practice: Dissect a game loop in the wild.**
Pick any game framework or engine you have access to — Unity, Godot, Pygame, LÖVE2D, a browser canvas project, anything. Find the place where the main loop lives. Print or log a message inside it to confirm it is running every frame. Count how many times it fires per second. Then identify where input is read, where logic updates, and where drawing happens. You don't need to understand every line — just find the three jobs.

**Practice: Draw a flipbook.**
Literally make one, even a tiny one on sticky notes. Draw a circle that moves across five notes. Flip them. Feel the illusion. Now you have a physical memory of what the loop produces. This is not silly — having a somatic memory of the concept makes it stick differently than reading alone.

**Practice: Think through a game you know.**
Pick a simple game — Flappy Bird, Breakout, Snake. Walk through one frame mentally. What is the world state? (The bird's y-position and velocity, the pipe positions, the score.) What input arrives? (The player tapped or didn't tap.) How does the update step change the world state? (Gravity pulls the bird down; if tap, add upward velocity; move pipes left; check for collision.) What does the render step draw? (Background, pipes, bird, score.)

**Read: nothing yet** — before you read external resources, get the mental model solidly in place through the practice above. The concepts in this lesson are foundational enough that any quality beginner game tutorial will reinforce them once you have this frame.

---

You now understand what a game fundamentally *is*: a loop that creates the illusion of a living world by redraws a still image dozens of times per second, reading input, updating state, and rendering — on every single pass. This is the bedrock. Every technique in this guide — physics, collision, AI, sound, networking — sits on top of this loop.

In **L02: Your First Loop**, you will stop thinking about the loop abstractly and start writing it. You will measure real delta time, move an object at a consistent speed regardless of frame rate, and hold the three jobs in a structure you can extend for any game you build. See you there.
