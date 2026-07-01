# Game Development Fundamentals — The Loop, Input, and First Playable
## The CONCEPTS Ladder

This ladder maps the terrain from zero to mastery. Each rung names an idea cluster, pairs it with a proof artifact (the "handle") that makes the concept tangible, and points to the matching lesson. The rungs are ordered by dependency: each one assumes you have genuinely internalized the ones before it. You cannot skip rungs — a later rung will feel arbitrary without the earlier one, and your handle answers will show the gap.

---

## Rung 1 · [Beginner] A Game Is a Loop

**Concept cluster:** frame, frames per second (FPS), the main loop, real-time vs turn-based, persistence of vision / illusion of motion, game vs static program, world state

Think of a flipbook: each page is a still image, but flipped fast enough the eye reads motion. A game is the same illusion running in software. Unlike a static program that does work and stops, a game continuously spins through a loop — typically 30, 60, or 144 times per second — where each spin produces one frame. Persistence of vision fuses those frames into the appearance of a living world. The thing that is "alive" between frames is world state: the collection of every number that describes the game at this instant — player position, enemy health, score, timers.

Every frame performs exactly three jobs, in order: read input from the player, update world state based on that input and time, then draw the current state to screen. Everything else in game development is a refinement of these three jobs. Real-time games run this loop unconditionally; turn-based games can idle between player actions, but even they usually maintain an event loop underneath. See **L1**.

**Handle:** Explain, using a flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.

---

## Rung 2 · [Beginner] Your First Loop

**Concept cluster:** main loop structure (while running), the three phases in order, process-input / update / render separation, exiting the loop, blocking vs non-blocking input, order of operations within a frame, pseudocode

With the mental model in hand, the next step is to write the loop down in a form that could become code. A minimal game loop looks like this:

```
running = true
while running:
    input = read_input()          // non-blocking — returns immediately
    if input.quit:
        running = false
    player.x += input.right * 5  // move 5 pixels per frame
    clear_screen()
    draw(player)
```

The order matters. You must read input before you update, so the update sees the freshest player intent. You must clear and draw after the update, so you render the world as it is now — not a frame behind. Input must be non-blocking (it checks what keys are pressed right now and returns immediately) rather than blocking (waiting for the player to press something), because the loop must keep spinning even when nothing is happening.

The `player.x += 5` line is intentionally naive — it moves the player five pixels every frame regardless of how long the frame took. That is a bug you will fix in Rung 5, and planting it here deliberately is the point. See **L2**.

**Handle:** Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.

---

## Rung 3 · [Novice] Where Things Live

**Concept cluster:** coordinate system, origin, x/y axes, screen/window space, y-down vs y-up convention, pixels, position as numbers, drawing primitives (rect/sprite at x,y), framebuffer/canvas, clearing the screen each frame

Before you can move anything, you need to know where things are. Screen space in most 2D game frameworks places the origin (0, 0) at the top-left corner of the window, with x increasing to the right and y increasing downward. This is the opposite of the math-class convention where y increases upward, and it trips up beginners constantly. A sprite at position (100, 200) sits 100 pixels from the left edge and 200 pixels from the top — not 200 pixels up from the bottom.

The framebuffer is the grid of pixels the GPU renders to. Every frame you clear it to a background color before drawing anything, because anything you drew last frame is still sitting there in the buffer. If you skip the clear, moving objects leave ghost trails — a classic beginner bug that immediately reveals this principle. The habit of "clear, then draw everything fresh" is what makes later techniques like camera scrolling and post-processing effects behave sanely. See **L3**.

**Handle:** Given an origin and axis convention, compute where a sprite at (x, y) lands on screen, and explain why you clear the screen at the start of every frame before drawing.

---

## Rung 4 · [Novice] Reading the Player

**Concept cluster:** input devices, polling vs event-driven input, key states (just-pressed / held / just-released), edge vs level triggering, mapping keys to actions, reading input state during update, basic input buffering

Input is the only place the outside world enters your loop, so getting it right is what makes games feel responsive. The critical distinction is between a key being held (level triggering — true on every frame the key is down) and a key being just-pressed this frame (edge triggering — true only on the one frame the key transitions from up to down). Most game frameworks maintain a key-state table you poll during the update phase rather than reacting to raw OS events as they arrive.

The difference matters practically. If you fire a jump on every frame the spacebar is held, the player will teleport upward for as long as they hold the key. You want to fire the jump exactly once per press:

```
if key_just_pressed(SPACE):
    player.vy = JUMP_FORCE   // fires once, on the press frame
```

vs.

```
if key_held(SPACE):
    player.vy = JUMP_FORCE   // fires every frame — broken
```

Mapping physical keys to named actions ("jump", "fire", "left") rather than hardcoding key codes throughout your logic is a small habit that pays off immediately when you add controller support or let players rebind keys. See **L4**.

**Handle:** Distinguish "key is held down" from "key was just pressed this frame" and show, in pseudocode, how to make a character jump only on the press — not on every frame the key is held.

---

## Rung 5 · [Intermediate] Delta Time

**Concept cluster:** delta time (dt), frame-rate independence, units (pixels per second vs pixels per frame), scaling movement by dt, variable timestep, measuring elapsed time between frames, large-dt spikes, why hardcoded per-frame speeds break

The bug planted in Rung 2 is this: `player.x += 5` moves the player five pixels per frame, so on a 60 FPS machine the player crosses 300 pixels per second; on a 30 FPS machine, only 150 pixels per second; on a 144 FPS machine, 720 pixels per second. The game plays at a different speed on every machine. Delta time (dt) is the fix: it is the number of seconds the previous frame took to complete, measured with a high-resolution timer.

```
dt = time_since_last_frame()   // e.g., 0.0167 seconds at 60 FPS
player.x += 300 * dt           // 300 pixels/sec * seconds = pixels
```

Now 300 pixels per second is 300 pixels per second on any hardware. The unit shift from "pixels per frame" to "pixels per second" is the core of the idea. The failure mode to know: if a frame takes unusually long (a loading spike, a debugger pause), dt becomes large and the player tunnels through walls in a single frame. Capping dt to a maximum value (e.g., 100 ms) prevents the worst cases, at the cost of the game appearing to slow down rather than objects skipping. That tension — large-dt spikes — is exactly what motivates the fixed timestep in Rung 6. See **L5**.

**Handle:** Take a "move 5 pixels per frame" object and rewrite it to use delta time so it travels at the same real-world speed at 30 FPS and at 144 FPS.

---

## Rung 6 · [Intermediate] Fix Your Timestep

**Concept cluster:** fixed timestep, accumulator pattern, decoupling update rate from render rate, interpolation between simulation steps, determinism, the spiral of death and capping it, why physics prefers fixed steps

Delta time solves frame-rate independence for simple motion, but physics simulation and game logic are more fragile: the same collision detection can behave differently at different timesteps, and floating-point arithmetic produces different results depending on how many small steps you take vs. a few large ones. The fix is to run the simulation at a fixed step (e.g., always 16 ms) while rendering as fast as the display allows. The accumulator pattern:

```
accumulator += dt
while accumulator >= FIXED_STEP:
    update(FIXED_STEP)
    accumulator -= FIXED_STEP
alpha = accumulator / FIXED_STEP
render(interpolate(prev_state, current_state, alpha))
```

The accumulator collects real time and drains it in fixed chunks. Render receives an interpolation factor (alpha) so it can draw the object between its last two simulation positions — this is what keeps visuals smooth even when the render rate is much higher than the update rate. The "spiral of death" occurs when each update takes longer than the fixed step, causing the accumulator to grow unboundedly; capping accumulated time prevents this at the cost of slowing apparent game time. This decoupling — simulation runs at its own cadence, presentation runs at the display's cadence — is the architectural spine that Rung 10 turns into durable judgment. See **L6**.

**Handle:** Write pseudocode for a fixed-timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render-time interpolation is for.

---

## Rung 7 · [Advanced] What the Renderer Eats

**Concept cluster:** sprite, sprite sheet / texture atlas, texture, mesh (vertices and triangles), UV mapping (lightly), animation frames, asset loading, the asset pipeline, draw calls (intro), 2D sprites vs 3D mesh+texture

Until now, "render" has been a black box that draws rectangles. Real games feed it art. In 2D, the fundamental asset is a sprite — a texture (an image uploaded to GPU memory) drawn as a textured quad at a position in screen space. Animation is multiple frames packed into a single sprite sheet (texture atlas): the renderer reads a sub-region of the sheet each frame rather than swapping between many small textures. Packing art into one texture matters because each switch to a new texture is a draw call boundary — fewer textures means fewer state changes and less GPU overhead.

In 3D, objects are meshes — collections of vertices connected into triangles — and surface appearance comes from a texture applied via UV mapping: each vertex carries a (u, v) coordinate that says which pixel on the texture it corresponds to. The GPU interpolates UVs across each triangle to paint the surface. The asset pipeline is the set of tools and steps that convert raw source files (PSD, FBX, WAV) into the runtime formats the engine or renderer actually loads. Understanding what the renderer consumes — and roughly why — lets you evaluate what an engine provides for you, which is exactly what Rung 8 requires. See **L7**.

**Handle:** Explain what a sprite sheet is and why packing art into one texture helps performance, and describe the difference between a 2D sprite and a 3D object built from a mesh plus a texture.

---

## Rung 8 · [Advanced] Engine or From Scratch

**Concept cluster:** game engine, engine-provided subsystems (loop, renderer, input, asset pipeline, scene/entity system, physics, editor, build/export), Unity/Unreal/Godot at a high level, framework middle ground (SDL, raylib, MonoGame), control-vs-velocity tradeoff, licensing considerations

A game engine is a collection of the subsystems you have been building by hand in this guide, pre-written and integrated. Unity, Unreal Engine, and Godot each provide: a main loop with configurable timestep, a renderer that handles draw calls and shaders, an input system with device abstraction, an asset pipeline with import and hot-reload, a scene/entity system for organizing game objects, a physics simulation, an editor UI, and export targets for multiple platforms. Godot is MIT-licensed; Unity has per-seat and revenue-threshold models; Unreal takes a royalty above a revenue threshold. These are real factors in shipping decisions.

Lighter-weight frameworks (SDL2, raylib, MonoGame) give you a window, input polling, and basic 2D drawing, but leave loop design, asset management, and scene organization to you. They sit between "from scratch" and "full engine." The honest case for rolling your own loop is narrow: embedded targets, unusual performance constraints, learning, or a game simple enough that engine overhead is real friction. For most teams shipping a product, an engine is the right call. Now that you understand every subsystem from the inside, you can make that judgment yourself rather than defaulting to whichever engine you heard about first. See **L8**.

**Handle:** List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier rungs, and give an honest case for when rolling your own loop is the right call.

---

## Rung 9 · [Expert] First Playable

**Concept cluster:** scope / MVP, game states (menu, playing, paused, game over), state machine, win/lose conditions, game feel / juice basics, packaging and exporting a build, playtesting, the "first playable" bar, cutting features

Understanding a loop is not the same as shipping a game. A first playable is the smallest thing that demonstrates the core mechanic is fun: it has a defined start, a win or lose condition, and a restart. The minimal state machine for almost any game is: Menu → Playing → Game Over → (back to Menu). Representing this explicitly — rather than through a tangle of boolean flags — makes adding states later (pause, level transition, tutorial) manageable.

Game feel ("juice") is the layer of visual and audio feedback that makes the core loop satisfying: screen shake on impact, a brief flash when the player takes damage, a satisfying sound on coin pickup. None of these require deep engineering; they require deciding to add them. Cutting features is the other half of shipping: a first playable with three mechanics that barely work is worse than one mechanic that feels tight. The discipline of naming what you will cut — and doing it before you run out of time — is what separates finishers from eternal WIP developers. Export your build, hand it to someone who did not make it, and watch silently. What they are confused by is your next priority. See **L9**.

**Handle:** Define the smallest complete loop (start → play → lose → restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.

---

## Rung 10 · [Master] The Frame as a Budget

**Concept cluster:** separation of simulation and presentation, determinism and reproducibility, the frame as a fixed time budget, profiling basics, input latency, when to break the fixed-timestep rules, implications for replay and networking, diagnosing timing bugs, mentoring others

At the master level, you stop thinking about the loop as code and start thinking about it as a budget. A 60 FPS target gives you 16.67 ms per frame, divided among input sampling, simulation, physics, AI, audio, rendering, and OS overhead. Profiling — measuring where time actually goes, not guessing — is the only way to spend that budget wisely. A deterministic fixed-timestep simulation is also the foundation for replay systems (record inputs, replay them, get identical output) and lockstep networking (all clients run the same simulation on the same inputs). When the rules can be broken: a game with simple collision and no physics may not need a fixed timestep at all; a game with variable-length cutscenes might deliberately pause the simulation clock; a competitive shooter might accept non-determinism in exchange for lower input latency by running a variable-rate loop on the client.

Diagnosing "movement gets jittery at high frame rate" requires tracing backward: is the simulation running variable-dt with physics integration that is not dt-stable? Is the renderer interpolating between the wrong state pair? Is the accumulator cap too aggressive? The answer is almost always "simulation and presentation are not properly decoupled." Explaining that chain of reasoning to a junior developer — not just fixing it — is the practical test of master-level understanding. The loop is no longer a thing you implement; it is a lens you use to understand, debug, and teach any real-time interactive system. See **L10**.

**Handle:** Diagnose a described "movement gets jittery at high frame rate" bug down to its timing cause, then justify an architecture that keeps simulation deterministic while presentation stays smooth, and explain when you would deliberately break that rule.
