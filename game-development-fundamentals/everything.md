Game Development Fundamentals. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/high-level-lesson.md)
5. [The Game Is A Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L01-the-game-is-a-loop.md)
6. [Your First Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L02-your-first-loop.md)
7. [Where Things Live](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L03-where-things-live.md)
8. [Reading The Player](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L04-reading-the-player.md)
9. [Delta Time](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L05-delta-time.md)
10. [Fix Your Timestep](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L06-fix-your-timestep.md)
11. [What The Renderer Eats](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L07-what-the-renderer-eats.md)
12. [Engine Or From Scratch](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L08-engine-or-from-scratch.md)
13. [First Playable](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L09-first-playable.md)
14. [The Frame As A Budget](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/lessons/L10-the-frame-as-a-budget.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/game-development-fundamentals/dictionary.md)


Part 1. Index.

Game Development Fundamentals, The Loop, Input, and First Playable.
From "I want to make games" to a running game loop with input, update, and render that you actually understand.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: The Game Is a Loop: Frames, Motion, and the Illusion of Life
L02: Your First Game Loop: Input, Update, Render
L03: Where Things Live: Coordinate Systems and Drawing to the Screen
L04: Reading the Player: Input as State, Not Just Events
L05: Delta Time: Making Your Game Run the Same on Every Machine
L06: Fix Your Timestep: Fixed Updates, Accumulators, and Interpolation
L07: What the Renderer Eats: Sprites, Meshes, Textures, and Assets
L08: Engine or From Scratch: What You're Really Choosing
L09: First Playable: Scope, Game States, and Getting It Into Hands
L10: The Frame as a Budget: Simulation, Presentation, and Staff Level Judgment


Part 2. Rubric.

Game Development Fundamentals, The Loop, Input, and First Playable: Self Assessment Rubric.

Rate yourself by what you can do on demand, not what you've heard of, read about, or vaguely remember. Work down the table and find the highest rung where every capability described feels solid and automatic, something you could demonstrate right now without looking anything up. That rung is your frontier. Everything above it is your next study target.


Part 3. Concepts.

Game Development Fundamentals, The Loop, Input, and First Playable.

The CONCEPTS Ladder.

This ladder maps the terrain from zero to mastery. Each rung names an idea cluster, pairs it with a proof artifact (the "handle") that makes the concept tangible, and points to the matching lesson. The rungs are ordered by dependency: each one assumes you have genuinely internalized the ones before it. You cannot skip rungs, a later rung will feel arbitrary without the earlier one, and your handle answers will show the gap.

Rung 1 Beginner A Game Is a Loop.

Concept cluster: frame, frames per second (FPS), the main loop, real time vs turn based, persistence of vision / illusion of motion, game vs static program, world state

Think of a flipbook: each page is a still image, but flipped fast enough the eye reads motion. A game is the same illusion running in software. Unlike a static program that does work and stops, a game continuously spins through a loop, typically 30, 60, or 144 times per second, where each spin produces one frame. Persistence of vision fuses those frames into the appearance of a living world. The thing that is "alive" between frames is world state: the collection of every number that describes the game at this instant, player position, enemy health, score, timers.

Every frame performs exactly three jobs, in order: read input from the player, update world state based on that input and time, then draw the current state to screen. Everything else in game development is a refinement of these three jobs. Real time games run this loop unconditionally; turn based games can idle between player actions, but even they usually maintain an event loop underneath. See L1.

Handle: Explain, using a flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.

Rung 2 Beginner Your First Loop.

Concept cluster: main loop structure (while running), the three phases in order, process input / update / render separation, exiting the loop, blocking vs non blocking input, order of operations within a frame, pseudocode

With the mental model in hand, the next step is to write the loop down in a form that could become code. A minimal game loop looks like this:

The order matters. You must read input before you update, so the update sees the freshest player intent. You must clear and draw after the update, so you render the world as it is now, not a frame behind. Input must be non blocking (it checks what keys are pressed right now and returns immediately) rather than blocking (waiting for the player to press something), because the loop must keep spinning even when nothing is happening.

The line is intentionally naive, it moves the player five pixels every frame regardless of how long the frame took. That is a bug you will fix in Rung 5, and planting it here deliberately is the point. See L2.

Handle: Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.

Rung 3 Novice Where Things Live.

Concept cluster: coordinate system, origin, x/y axes, screen/window space, y down vs y up convention, pixels, position as numbers, drawing primitives (rect/sprite at x,y), framebuffer/canvas, clearing the screen each frame

Before you can move anything, you need to know where things are. Screen space in most 2D game frameworks places the origin (0, 0) at the top left corner of the window, with x increasing to the right and y increasing downward. This is the opposite of the math class convention where y increases upward, and it trips up beginners constantly. A sprite at position (100, 200) sits 100 pixels from the left edge and 200 pixels from the top, not 200 pixels up from the bottom.

The framebuffer is the grid of pixels the GPU renders to. Every frame you clear it to a background color before drawing anything, because anything you drew last frame is still sitting there in the buffer. If you skip the clear, moving objects leave ghost trails, a classic beginner bug that immediately reveals this principle. The habit of "clear, then draw everything fresh" is what makes later techniques like camera scrolling and post processing effects behave sanely. See L3.

Handle: Given an origin and axis convention, compute where a sprite at (x, y) lands on screen, and explain why you clear the screen at the start of every frame before drawing.

Rung 4 Novice Reading the Player.

Concept cluster: input devices, polling vs event driven input, key states (just pressed / held / just released), edge vs level triggering, mapping keys to actions, reading input state during update, basic input buffering

Input is the only place the outside world enters your loop, so getting it right is what makes games feel responsive. The critical distinction is between a key being held (level triggering, true on every frame the key is down) and a key being just pressed this frame (edge triggering, true only on the one frame the key transitions from up to down). Most game frameworks maintain a key state table you poll during the update phase rather than reacting to raw OS events as they arrive.

The difference matters practically. If you fire a jump on every frame the spacebar is held, the player will teleport upward for as long as they hold the key. You want to fire the jump exactly once per press:

vs.

Mapping physical keys to named actions ("jump", "fire", "left") rather than hardcoding key codes throughout your logic is a small habit that pays off immediately when you add controller support or let players rebind keys. See L4.

Handle: Distinguish "key is held down" from "key was just pressed this frame" and show, in pseudocode, how to make a character jump only on the press, not on every frame the key is held.

Rung 5 Intermediate Delta Time.

Concept cluster: delta time (dt), frame rate independence, units (pixels per second vs pixels per frame), scaling movement by dt, variable timestep, measuring elapsed time between frames, large dt spikes, why hardcoded per frame speeds break

The bug planted in Rung 2 is this: moves the player five pixels per frame, so on a 60 FPS machine the player crosses 300 pixels per second; on a 30 FPS machine, only 150 pixels per second; on a 144 FPS machine, 720 pixels per second. The game plays at a different speed on every machine. Delta time (dt) is the fix: it is the number of seconds the previous frame took to complete, measured with a high resolution timer.

Now 300 pixels per second is 300 pixels per second on any hardware. The unit shift from "pixels per frame" to "pixels per second" is the core of the idea. The failure mode to know: if a frame takes unusually long (a loading spike, a debugger pause), dt becomes large and the player tunnels through walls in a single frame. Capping dt to a maximum value (e.g., 100 ms) prevents the worst cases, at the cost of the game appearing to slow down rather than objects skipping. That tension, large dt spikes, is exactly what motivates the fixed timestep in Rung 6. See L5.

Handle: Take a "move 5 pixels per frame" object and rewrite it to use delta time so it travels at the same real world speed at 30 FPS and at 144 FPS.

Rung 6 Intermediate Fix Your Timestep.

Concept cluster: fixed timestep, accumulator pattern, decoupling update rate from render rate, interpolation between simulation steps, determinism, the spiral of death and capping it, why physics prefers fixed steps

Delta time solves frame rate independence for simple motion, but physics simulation and game logic are more fragile: the same collision detection can behave differently at different timesteps, and floating point arithmetic produces different results depending on how many small steps you take vs. a few large ones. The fix is to run the simulation at a fixed step (e.g., always 16 ms) while rendering as fast as the display allows. The accumulator pattern:

The accumulator collects real time and drains it in fixed chunks. Render receives an interpolation factor (alpha) so it can draw the object between its last two simulation positions, this is what keeps visuals smooth even when the render rate is much higher than the update rate. The "spiral of death" occurs when each update takes longer than the fixed step, causing the accumulator to grow unboundedly; capping accumulated time prevents this at the cost of slowing apparent game time. This decoupling, simulation runs at its own cadence, presentation runs at the display's cadence, is the architectural spine that Rung 10 turns into durable judgment. See L6.

Handle: Write pseudocode for a fixed timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render time interpolation is for.

Rung 7 Advanced What the Renderer Eats.

Concept cluster: sprite, sprite sheet / texture atlas, texture, mesh (vertices and triangles), UV mapping (lightly), animation frames, asset loading, the asset pipeline, draw calls (intro), 2D sprites vs 3D mesh+texture

Until now, "render" has been a black box that draws rectangles. Real games feed it art. In 2D, the fundamental asset is a sprite, a texture (an image uploaded to GPU memory) drawn as a textured quad at a position in screen space. Animation is multiple frames packed into a single sprite sheet (texture atlas): the renderer reads a sub region of the sheet each frame rather than swapping between many small textures. Packing art into one texture matters because each switch to a new texture is a draw call boundary, fewer textures means fewer state changes and less GPU overhead.

In 3D, objects are meshes, collections of vertices connected into triangles, and surface appearance comes from a texture applied via UV mapping: each vertex carries a (u, v) coordinate that says which pixel on the texture it corresponds to. The GPU interpolates UVs across each triangle to paint the surface. The asset pipeline is the set of tools and steps that convert raw source files (PSD, FBX, WAV) into the runtime formats the engine or renderer actually loads. Understanding what the renderer consumes, and roughly why, lets you evaluate what an engine provides for you, which is exactly what Rung 8 requires. See L7.

Handle: Explain what a sprite sheet is and why packing art into one texture helps performance, and describe the difference between a 2D sprite and a 3D object built from a mesh plus a texture.

Rung 8 Advanced Engine or From Scratch.

Concept cluster: game engine, engine provided subsystems (loop, renderer, input, asset pipeline, scene/entity system, physics, editor, build/export), Unity/Unreal/Godot at a high level, framework middle ground (SDL, raylib, MonoGame), control vs velocity tradeoff, licensing considerations

A game engine is a collection of the subsystems you have been building by hand in this guide, pre written and integrated. Unity, Unreal Engine, and Godot each provide: a main loop with configurable timestep, a renderer that handles draw calls and shaders, an input system with device abstraction, an asset pipeline with import and hot reload, a scene/entity system for organizing game objects, a physics simulation, an editor UI, and export targets for multiple platforms. Godot is MIT licensed; Unity has per seat and revenue threshold models; Unreal takes a royalty above a revenue threshold. These are real factors in shipping decisions.

Lighter weight frameworks (SDL2, raylib, MonoGame) give you a window, input polling, and basic 2D drawing, but leave loop design, asset management, and scene organization to you. They sit between "from scratch" and "full engine." The honest case for rolling your own loop is narrow: embedded targets, unusual performance constraints, learning, or a game simple enough that engine overhead is real friction. For most teams shipping a product, an engine is the right call. Now that you understand every subsystem from the inside, you can make that judgment yourself rather than defaulting to whichever engine you heard about first. See L8.

Handle: List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier rungs, and give an honest case for when rolling your own loop is the right call.

Rung 9 Expert First Playable.

Concept cluster: scope / MVP, game states (menu, playing, paused, game over), state machine, win/lose conditions, game feel / juice basics, packaging and exporting a build, playtesting, the "first playable" bar, cutting features

Understanding a loop is not the same as shipping a game. A first playable is the smallest thing that demonstrates the core mechanic is fun: it has a defined start, a win or lose condition, and a restart. The minimal state machine for almost any game is: Menu becomes Playing becomes Game Over becomes (back to Menu). Representing this explicitly, rather than through a tangle of boolean flags, makes adding states later (pause, level transition, tutorial) manageable.

Game feel ("juice") is the layer of visual and audio feedback that makes the core loop satisfying: screen shake on impact, a brief flash when the player takes damage, a satisfying sound on coin pickup. None of these require deep engineering; they require deciding to add them. Cutting features is the other half of shipping: a first playable with three mechanics that barely work is worse than one mechanic that feels tight. The discipline of naming what you will cut, and doing it before you run out of time, is what separates finishers from eternal WIP developers. Export your build, hand it to someone who did not make it, and watch silently. What they are confused by is your next priority. See L9.

Handle: Define the smallest complete loop (start becomes play becomes lose becomes restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.

Rung 10 Master The Frame as a Budget.

Concept cluster: separation of simulation and presentation, determinism and reproducibility, the frame as a fixed time budget, profiling basics, input latency, when to break the fixed timestep rules, implications for replay and networking, diagnosing timing bugs, mentoring others

At the master level, you stop thinking about the loop as code and start thinking about it as a budget. A 60 FPS target gives you 16.67 ms per frame, divided among input sampling, simulation, physics, AI, audio, rendering, and OS overhead. Profiling, measuring where time actually goes, not guessing, is the only way to spend that budget wisely. A deterministic fixed timestep simulation is also the foundation for replay systems (record inputs, replay them, get identical output) and lockstep networking (all clients run the same simulation on the same inputs). When the rules can be broken: a game with simple collision and no physics may not need a fixed timestep at all; a game with variable length cutscenes might deliberately pause the simulation clock; a competitive shooter might accept non determinism in exchange for lower input latency by running a variable rate loop on the client.

Diagnosing "movement gets jittery at high frame rate" requires tracing backward: is the simulation running variable dt with physics integration that is not dt stable? Is the renderer interpolating between the wrong state pair? Is the accumulator cap too aggressive? The answer is almost always "simulation and presentation are not properly decoupled." Explaining that chain of reasoning to a junior developer, not just fixing it, is the practical test of master level understanding. The loop is no longer a thing you implement; it is a lens you use to understand, debug, and teach any real time interactive system. See L10.

Handle: Diagnose a described "movement gets jittery at high frame rate" bug down to its timing cause, then justify an architecture that keeps simulation deterministic while presentation stays smooth, and explain when you would deliberately break that rule.


Part 4. High Level Lesson.

Game Development Fundamentals, The Loop, Input, and First Playable.

This is a standalone mini course on the single idea that every video game is built on: the game loop. It starts from "what even is a game, mechanically" and climbs ten levels to "diagnose a jitter bug and know when to break your own architecture rules." By the end you will be able to: explain why games are fundamentally different from ordinary programs; write a real game loop with correct input/update/render ordering; place objects correctly in screen space; read player input without the classic "flies instead of jumps" bug; make movement frame rate independent with delta time; decouple simulation from rendering with a fixed timestep and interpolation; understand what a renderer actually consumes (sprites, meshes, textures, draw calls); make an informed engine vs from scratch decision; ship a genuine "first playable"; and reason about the frame as a finite time budget the way a staff engineer does.

The ten levels build strictly on each other, each rung assumes you've internalized the one before. Concepts are not repeated wholesale; later levels reference earlier ones by name.

How to use this lesson.

Read it top to bottom once, out loud if you're using voice mode. At the end of each level, try explaining the "Prove it" line back in your own words before moving on, that's the real comprehension check, not just recognizing the words. Ask questions anytime; the glossary at the end is there for quick lookups mid conversation.

The 10 Level Map.

Level 1, A Game Is a Loop.

Capability: Explain, using a flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.

Concepts in this level: frame, frames per second (FPS), the main loop, real time vs turn based, persistence of vision / illusion of motion, game vs static program, world state.

Teaching

Picture a flipbook: thirty index cards, each with a stick figure a little further along in a stride. Flip them fast and your brain fuses the still images into a walking figure. That fusion is real physiology, persistence of vision (loosely: your retina and visual cortex smear rapidly changing still images into perceived continuous motion), and it is exactly the trick every video game runs. A game does not "show motion"; it draws still image after still image, fast enough that you perceive motion.

The screen itself has no memory. Once a frame is displayed, the monitor does not remember what was there a moment ago, if you want an object to appear to have moved, you must redraw it, at its new position, every single frame. This is the core reason a game must be a loop: unlike a word processor or web server that sits idle until an event arrives (event driven architecture), a game's world has to keep advancing, rain falls, enemies patrol, timers tick, whether or not the player does anything. That's what makes a game real time: it advances continuously with the passage of clock time.

Turn based games (chess, many RPGs) look like an exception but aren't really. The simulation rules only advance on a player or AI action, but the render loop still runs constantly, the board must still be drawn every frame, a piece slide animation still runs in real time, hover highlights still respond instantly. The distinction is between simulation tick rate (how often rules advance) and render rate (how often the screen redraws); turn based games gate the former, not the latter. You'll formalize this simulation/render split fully at Level 6 and again at the master level.

Every single frame, in any game, real time or turn based, carries out exactly three jobs, always in this order:
Input, read what the player is doing (and how much time has passed) right now.
Update, advance the world state: every number describing the game at this instant (positions, health, score, timers, AI decisions).
Render, draw the current world state to the screen.

Then it does it again. And again, 30, 60, or 144 times a second depending on hardware and target. FPS (frames per second) measures this rate; 60 FPS is the common bar for "smooth," 30 FPS for "acceptable" in slower paced genres, and 120+ matters for competitive feel more than for visible smoothness. If a frame takes too long, FPS drops and the loop falls behind real time, a problem you'll spend the rest of this course learning to manage.

The Update/Render separation is not cosmetic. It means logic can change without touching visuals and vice versa, and it's the seed of the deepest architectural idea in the whole guide (decoupling simulation from presentation), which you'll meet properly in Levels 6 and 10.

Prove it: Explain, using the flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.

Level 2, Your First Loop.

Capability: Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.

Concepts in this level: main loop structure, the three phases in order, process input / update / render separation, exiting the loop, blocking vs non blocking input, order of operations within a frame, pseudocode.

Teaching

The loop from Level 1, made concrete:

The order, process input becomes update becomes render, is not a style choice; it's the only order that produces correct behavior. Update needs this frame's input, so input must come first. Render needs to draw the current state, so it must come after update, otherwise every object on screen is one frame stale. Try any other ordering (render then update, update then input) and you get a game that visibly lags or reacts to ghost input.

Blocking vs non blocking input is the other load bearing idea here. Blocking input (like Python's input) halts the entire program until the player types something, fine for a form, catastrophic for a real time loop, because nothing else (rendering, audio, physics) can run while it waits. Every real game framework's input API is non blocking: you ask "what's happened since I last checked?" and get an immediate answer, empty or not, and the loop keeps spinning.

Practically, process input drains an OS event queue once per frame, never zero times (you'd double up on lag next frame) and never twice (you'd steal events meant for the next frame). It translates raw events into a stored input state your update phase reads; it does not move anything itself. render is the mirror image: strictly read only against world state, clear the screen, draw everything at its current position, then call present/flip to swap the drawn buffer onto the display (most frameworks use double buffering: you draw into an invisible back buffer while the front buffer is shown, then swap, so the player never sees a half drawn frame).

The naive line is a deliberately planted bug: it moves the player five pixels per frame, not per second, so the same code runs at wildly different real world speeds on different hardware. You will fix this properly with delta time in Level 5, for now, just notice that the loop doesn't know or care how long a frame took.

Exiting the loop cleanly means flipping the running flag to false from wherever the quit condition is detected (an Escape keypress, a window close event) and letting the current iteration finish naturally, rather than force killing the process mid frame and leaving resources (files, audio streams) dirty.

Prove it: Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.

Level 3, Where Things Live.

Capability: Given an origin and axis convention, compute where a sprite at (x, y) lands on screen, and explain why you clear the screen at the start of every frame before drawing.

Concepts in this level: coordinate system, origin, x/y axes, screen/window space, y down vs y up convention, pixels, position as numbers, drawing primitives (rect/sprite at x,y), framebuffer/canvas, clearing the screen each frame.

Teaching

Every object in your game lives at a coordinate, a pair of numbers, (x, y), measured from a reference point called the origin. In most 2D frameworks (HTML Canvas, Pygame, SDL, most 2D engines), the origin sits at the top left corner of the window, x increases rightward, and, critically, y increases downward. This is the y down convention, inherited from how raster displays scan pixels top to bottom, and it is the opposite of math class y up convention where y increases upward. 3D engines are mixed (Unity 3D and Unreal are y up; Godot 2D is y down, Godot 3D is y up), always verify your specific engine before assuming, because getting this backward flips your motion vertically.

A pixel is the smallest addressable unit of the display, a color value in a grid. The framebuffer (or canvas in web contexts) is the block of memory holding those color values for the whole window; drawing calls write into it, and "presenting" the frame sends it to the display. Positions are just numbers your update step writes and your render step reads, they can be fractional (accumulate physics in floats, round only at draw time) and can fall outside the window entirely (the renderer clips anything off screen, which is exactly how scrolling and off screen spawning work).

Why clear the screen every frame: the framebuffer is not automatically wiped between frames, whatever you drew last frame is still sitting there. If you draw a moving sprite at its new position without first clearing, both the old and new pixels remain visible: a smear or "ghost trail" across the whole path the object traveled. The fix is universal: at the very start of the render phase, fill the entire framebuffer with a background color, then draw everything fresh for this frame. This is fast (filling a screen sized buffer costs a fraction of a millisecond on modern hardware) and it's what makes later techniques, scrolling cameras, post processing, behave sanely, because every frame starts from a known clean state.

Drawing itself uses primitives, rectangle, circle, line, point, or a full sprite/image, each specified by a position (typically its top left corner, called the anchor, though some engines let you anchor to center) plus size. To center a 48 no 48 sprite on a 640 no 480 window: screen center is (320, 240); shift the sprite's top left by half its size in each dimension, landing at (296, 216). Draw order matters too: objects are layered back to front (the painter's algorithm, background, then midground, then player, then UI last) so nearer things correctly occlude farther things.

One more seed for later: screen space (pixels, tied to the window) and world space (the game's own coordinate system, possibly much larger than the visible window) are identical right now because nothing scrolls yet. Once a camera exists, world space gets mapped into screen space through a viewport, file that away.

Prove it: Given an origin and axis convention, compute where a sprite at (x, y) lands on screen, and explain why you clear the screen at the start of every frame before drawing.

Level 4, Reading the Player.

Capability: Distinguish "key is held down" from "key was just pressed this frame," and show, in pseudocode, how to make a character jump only on the press, not on every frame the key is held.

Concepts in this level: input devices, polling vs event driven input, key states (just pressed / held / just released), edge vs level triggering, mapping keys to actions, reading input state during update, basic input buffering.

Teaching

A key, at the hardware level, behaves like a light switch, not a doorbell: it is either physically down or not, sampled repeatedly by the OS and your engine. This is level triggered signaling. But most gameplay actions, jump, fire, need edge triggered behavior: fire exactly once at the moment the key transitions from up to down, not continuously while it's held. If you jump on "key is held," the player launches upward every single frame the spacebar is down, sixty jump impulses a second, which reads as flying, not jumping.

The fix is to track two consecutive frames of raw state and derive the edge yourself:

Held (true every frame the key is physically down) drives continuous actions, walking, aiming, holding a charge. Just pressed/just released (true for exactly one frame, the transition) drive discrete, one shot actions, jump, fire a single shot, open a menu. A correct jump check reads, this fires exactly once no matter how long the key stays down, because just pressed immediately reverts to false on the second frame of the hold (last frame state is now also true, so is false).

Polling (actively asking "is this key down right now?" every frame) and event driven input (the OS pushes discrete key down/key up notifications you react to) are the two API styles. Modern engines blend them: OS events update an internal polled state table once per frame, and your game code queries derived state (held, just pressed) from that table, convenient for continuous checks, without missing anything the OS delivered. Use event driven callbacks specifically for text input, where every keystroke in order matters.

Never hardcode physical keys throughout your logic. Build an action map, a table binding physical inputs to named actions, so remapping or adding a second device is a one line table edit, not a hunt through scattered checks.

Input buffering is worth planting now even though you won't fully implement it yet: a player who presses jump a fraction of a second before landing gets no response if you check just pressed only on the exact landing frame, the press event is already gone. The fix is to remember the press for a short window (100, 200ms) and fire the action the instant it becomes valid (e.g., the moment the character touches ground). Correct edge detection is necessary but not sufficient for controls that feel crisp; buffering is the next layer.

Prove it: Distinguish "key is held down" from "key was just pressed this frame" and show, in pseudocode, how to make a character jump only on the press, not on every frame the key is held.

Level 5, Delta Time.

Capability: Take a "move 5 pixels per frame" object and rewrite it to use delta time so it travels at the same real world speed at 30 FPS and at 144 FPS.

Concepts in this level: delta time (dt), frame rate independence, units (pixels per second vs pixels per frame), scaling movement by dt, variable timestep, measuring elapsed time between frames, large dt spikes, why hardcoded per frame speeds break.

Teaching

Recall the planted bug from Level 2: moves the player 5 pixels per frame. At 30 FPS that's 150 px/s; at 144 FPS it's 720 px/s, nearly five times faster on the same code, because "frame" is not a fixed duration. It depends on hardware, OS scheduling, and whatever else the machine is doing.

Delta time (dt) is the fix: the number of real, wall clock seconds the previous frame took, measured with a monotonic high resolution timer (never a clock that can jump backward, NTP syncs and daylight saving adjustments make ordinary system clocks unsafe for this).

The unit shift is the whole idea: stop thinking in pixels per frame (broken, depends on hardware) and start thinking in pixels per second (fixed, a second is always a second). Verify the arithmetic: at 30 FPS, dt ≈ 0.0333s, so that frame; at 144 FPS, dt ≈ 0.00694s, so that frame. Different per frame displacement, identical per second speed (150 px/s either way). This is called a variable timestep approach, the step size varies with however long the frame actually took, and it's the right default for most 2D games.

The failure mode to know: if a frame takes an unusually long time (the game loses focus, a GC pause hits, a shader compiles), dt spikes, maybe to several seconds if the player alt tabbed away. Multiplying speed by a huge dt teleports objects through walls in a single step. The standard fix is capping delta time, with 100ms a common default. This means the game "slows down" visibly during a hitch rather than skipping, a small honest tradeoff instead of a broken one. Clamp too aggressively (e.g., at exactly one 60fps frame) and machines slower than 60fps get artificially slowed further, so the cap should cover realistic worst case hiccups, not double as a minimum framerate guarantee.

Delta time must be applied to every time varying quantity, not just position, cooldowns, animation counters, timers all need too, or they silently stay frame rate dependent while movement looks fixed. Multiplying dt in twice (once into a velocity variable, again when applying displacement) is a common bug that makes objects nearly motionless. Keep dt in seconds throughout, keep positions as floats (truncating to int mid physics loses fractional movement that should accumulate), and never pass dt into render, it's an input to simulation, not to drawing.

Variable timestep is not the end of the story: because dt differs every frame, physics simulation and floating point arithmetic can behave slightly differently step to step, undermining determinism and stability. That tension is exactly what motivates the fixed timestep in Level 6.

Prove it: Take a "move 5 pixels per frame" object and rewrite it to use delta time so it travels at the same real world speed at 30 FPS and at 144 FPS.

Level 6, Fix Your Timestep.

Capability: Write pseudocode for a fixed timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render time interpolation is for.

Concepts in this level: fixed timestep, accumulator pattern, decoupling update rate from render rate, interpolation between simulation steps, determinism, the spiral of death and capping it, why physics prefers fixed steps.

Teaching

Delta time solved frame rate dependent speed, but it didn't solve frame rate dependent physics. Numerical integration methods (Euler, Verlet, etc.) are tuned assuming a consistent step size; feed the same collision solver a step of 16ms one frame and 100ms the next, and you get different bounce heights, different contact resolution, even objects tunneling through thin walls because they covered too much distance in one oversized step. Determinism, same inputs always producing the same output, becomes essentially impossible with a variable step, which breaks replays and any form of networked lockstep.

The fix is a fixed timestep: run the simulation at a constant step size (say 1/60 s) no matter what the render rate is doing, using the accumulator pattern:

Real elapsed time is poured into a bucket (accumulator) every frame; the simulation drains it in fixed size gulps, running zero, one, or several steps depending on how much time actually passed. A fast machine (8ms frames) may not accumulate a full step every frame; a slow one (50ms frames) may run several steps in one frame to catch up. Either way, the simulation itself only ever sees FIXED STEP, physics tuned for that step size behaves identically regardless of hardware. This is the architectural spine, separation of simulation and presentation, that recurs through the rest of the guide.

Because the simulation now runs at a different (usually lower) rate than the display, the last committed simulation state is always slightly behind the current instant when it's time to render. Rendering the raw committed state produces visible stutter, objects appear to hop in discrete steps rather than glide. Render interpolation fixes this: keep two state snapshots, previous state (before the last step) and current state (after it), compute (a fraction between 0 and 1 representing how far past the last completed tick real time has advanced), and render a linear interpolation (lerp) between the two. This is not prediction, both endpoints are already computed, deterministic states; it's purely a visual smoothing of already known data. Only continuous spatial quantities (position, orientation) should be interpolated, discrete state (score, health) should snap, not float between values.

The dangerous failure mode is the spiral of death: if a single update step takes longer than FIXED STEP to compute, the accumulator falls further behind every frame, forcing more and more catch up steps, which take even longer, cascading toward a freeze. The standard defense is capping the raw frame time before it's added to the accumulator, commonly 250ms, which trades a temporary, visible slow motion effect during a hitch for guaranteed recovery instead of a hang.

In production engines this is not hand rolled: Unity's FixedUpdate runs on a configurable fixed timestep (default 50Hz) with the accumulator built in and per rigidbody interpolation settings; Godot separates (fixed) from (variable) the same way. The pattern is universal even when the engine hides the plumbing.

Prove it: Write pseudocode for a fixed timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render time interpolation is for.

Level 7, What the Renderer Eats.

Capability: Explain what a sprite sheet is and why packing art into one texture helps performance, and describe the difference between a 2D sprite and a 3D object built from a mesh plus a texture.

Concepts in this level: sprite, sprite sheet / texture atlas, texture, mesh (vertices and triangles), UV mapping (lightly), animation frames, asset loading, the asset pipeline, draw calls (intro), 2D sprites vs 3D mesh+texture.

Teaching

Until now "render" has been a black box drawing rectangles. Real art has to be fed to it in specific shapes the GPU can consume. The two fundamental shapes are textures and meshes.

A texture is a grid of color data uploaded to GPU memory, conceptually a photograph the GPU can sample from during rendering. It's not the same as your source PNG: GPUs use block compressed formats (DXT/BC/ASTC/ETC2) designed for random access, compressing small fixed blocks independently so any block decodes instantly, unlike a JPEG's sequential decode compression. Textures also carry mipmaps, progressively half sized pre generated copies, so distant objects sample a smaller mip instead of the GPU trying to average hundreds of full res texels, which prevents shimmering/aliasing at a distance for roughly 33% extra memory.

A sprite, in 2D, is essentially a rectangle (a two triangle quad) that says "draw this region of this texture, here, at this position." "Which region" is specified through UV mapping: every vertex carries a (U, V) coordinate in the 0.0, 1.0 range regardless of the texture's actual pixel size, U horizontal, V vertical, and the GPU interpolates those coordinates across each triangle to know which texture pixels paint which screen pixels. Animation in 2D is just cycling through a sequence of animation frames, each a different sub region (UV rectangle) of the same texture, advanced at a chosen rate (e.g., 12 fps), the "flipbook" model.

The central performance idea of this level: pack many sprites into one big image, called a sprite sheet or texture atlas, rather than loading each as its own separate texture. This matters for two concrete reasons. First, draw call overhead: every time the renderer switches to a different texture mid frame, it must issue a state change to the GPU, which carries real CPU side and driver overhead, 200 separate textures could mean up to 200 texture switches per frame, 12,000 per second at 60fps. When sprites share one atlas, the renderer can batch them, combine their geometry into a single draw call, collapsing potentially hundreds of draw calls into a handful. Second, memory overhead: many small textures each pay a minimum GPU allocation/alignment cost that a single larger atlas avoids. Tools like TexturePacker, Unity's Sprite Atlas, or Godot's built in atlas import automate the packing and produce a data file describing each sprite's UV rectangle within the sheet. The practical rule: group sprites that appear on screen together into the same atlas, so you're not loading unrelated art (e.g., title screen assets) just because one sprite from that group is visible.

A mesh is how 3D shape is represented: a set of vertices (points in 3D space, each optionally carrying a normal vector for lighting and a UV coordinate) connected into triangles, the only primitive shape a GPU actually rasterizes; everything else (quads, circles) is decomposed into triangles first. Meshes live on the GPU as a vertex buffer (the vertex records) and an index buffer (integer indices grouped by three, defining each triangle, allowing vertices to be shared between adjacent triangles). An artist "unwraps" a 3D surface into flat UV space (imagine unfolding a cardboard box) so a 2D texture image can be painted to match it and wrapped back onto the model at render time.

This gives you the clean distinction the capability asks for: a 2D sprite is a flat quad where the artwork itself does the work of shape, silhouette comes from transparent pixels in the image, not from geometry. A 3D object splits shape and appearance into two separate pieces: the mesh (real geometry, bumps, curves, contours that can be lit from any angle and viewed from any direction) and the texture (a 2D image wrapped onto that geometry via UV coordinates). That's why 3D objects look correct under changing light or viewpoint and 2D sprites don't, without special tricks.

Finally, a draw call is the CPU to GPU command "render this geometry with this texture/shader/transform now"; each one carries overhead, so "fewer draw calls" is a durable performance heuristic, and sharing textures (atlasing) is the main lever for achieving it in 2D. The asset pipeline is the toolchain converting raw source files (PSDs, FBX models, WAVs) into these GPU ready runtime formats, offline compression and atlas packing at build time, fast load and upload at runtime. Load assets once at startup, never inside the loop, loading a texture from disk every frame will crater your frame rate instantly.

Prove it: Explain what a sprite sheet is and why packing art into one texture helps performance, and describe the difference between a 2D sprite and a 3D object built from a mesh plus a texture.

Level 8, Engine or From Scratch.

Capability: List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier levels, and give an honest case for when rolling your own loop is the right call.

Concepts in this level: game engine, engine provided subsystems (loop, renderer, input, asset pipeline, scene/entity system, physics, editor, build/export), Unity/Unreal/Godot at a high level, framework middle ground (SDL, raylib, MonoGame), control vs velocity tradeoff, licensing considerations.

Teaching

A game engine is the set of subsystems you've been building by hand through Levels 1, 7, pre written and integrated. Naming the mapping explicitly is the point of this level:
The game loop (Level 1, 2, 6), an engine gives you a managed tick cycle (Unity's Update/FixedUpdate, Godot's process/ physics process) that also handles edge cases your hand rolled loop probably ignored: app backgrounding, vsync negotiation, decoupled fixed/variable rates.
The renderer (Level 7), a full scene graph, material system, lighting, shadows, post processing, and multi platform GPU API abstraction, built on the exact vertex/texture/draw call pipeline you traced by hand.
The input system (Level 4), cross device abstraction, action maps with rebinding, gamepad deadzone normalization, the production version of the raw key polling and edge detection you wrote yourself.
The asset pipeline (Level 7), automatic offline import, compression, mip generation, and incremental rebuilds, versus the naive "load the raw PNG at runtime" most from scratch projects settle for (and pay for later in load times and platform incompatibility).
The scene/entity system, a principled way to organize many interacting objects (Godot's node tree, Unity's GameObject+Component model, or a full Entity Component System) with serialization and prefab instantiation built in, versus a hand managed flat list of objects that turns to spaghetti past a handful of interacting types.

Bonus subsystems worth naming: physics (a full rigid body simulation, collision broadphase/narrowphase, contact resolution, constraint solving, that is a multi year project to build from scratch; Godot 4 and newer Unity use Jolt, Unreal uses Chaos); an editor (visual scene editing, property inspectors, timeline tools, infrastructure you use every day of development, not part of the shipped game); and build/export (packaging for Windows/macOS/Linux/iOS/Android/web from one codebase, each with its own signing and compression requirements).

Placing engines on a spectrum: full engines (Unity, Unreal, Godot) give you everything above; frameworks (SDL, raylib, MonoGame) give you a window, input, and basic drawing/audio but leave loop design, asset management, and scene organization to you, a middle ground between from scratch and full engine; from scratch (raw language + OS/graphics APIs) gives you total transparency and control at real time cost.

The honest tradeoff is control vs velocity, across several axes: time to first playable strongly favors an engine (a moving character on 3D terrain in an hour vs. an hour that gets you a cleared framebuffer from scratch); debugging depth favors from scratch (every bug is yours to inspect; engine internal bugs are opaque unless the engine ships source, as Godot and Unreal do but Unity largely doesn't); performance ceiling is nuanced, a narrow from scratch build can outperform an engine for its specific workload by not carrying unused systems, but rarely beats a decade of engine level GPU tuning overall; long term ownership favors from scratch, an engine is owned by someone else, and their business decisions become your risk (Unity's 2023 Runtime Fee episode, later walked back, is the sharp cautionary example). Licensing is a real, concrete factor: Godot is MIT licensed with no fees or royalties; Unity uses seat based/revenue threshold pricing; Unreal takes a royalty (historically 5%) above a revenue threshold, verify current terms before committing a commercial project, as these details change.

When rolling your own is the right call, honestly: learning (exactly what this guide has had you doing); extreme performance or unusual hardware (embedded targets, custom arcade cabinets) that don't fit mainstream engine assumptions; non game software that borrows loop architecture (data viz tools, simulators) where pulling in a full engine is overkill; a game whose core mechanic is the engine (Minecraft's voxel chunk streaming and generation were so intertwined that no existing engine fit); and narrow research/prototyping where an engine's own systems would get in the way of testing one specific mechanic. For the overwhelming majority of shipping teams, though, an engine is the right call, and having built every subsystem by hand means you now make that call with real technical grounding rather than picking whichever engine you heard about first, or fighting an engine's intended architecture (e.g., dumping everything into one static class instead of using its component model) once you're in it.

Prove it: List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier rungs, and give an honest case for when rolling your own loop is the right call.

Level 9, First Playable.

Capability: Define the smallest complete loop (start becomes play becomes lose becomes restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.

Concepts in this level: scope / MVP, game states (menu, playing, paused, game over), state machine, win/lose conditions, game feel / juice basics, packaging and exporting a build, playtesting, the "first playable" bar, cutting features.

Teaching

Understanding the loop is not the same as shipping a game. Most developers who never finish anything don't lack skill, they build horizontally (more enemy types, more levels) before closing the loop vertically. A loop is closed when a player can: (1) start the game intentionally, (2) understand the goal, (3) try and either succeed or fail, (4) see a meaningful response, (5) choose to try again. A first playable is the smallest thing that satisfies all five, a defined start, a win or lose condition, and a restart.

The skeleton beneath every game, however elaborate, is the same small set of game states managed by a state machine: Menu becomes Playing becomes Game Over becomes (back to Playing, or Menu), with Paused optionally sitting alongside Playing. A state machine is a system that is in exactly one named state at a time with defined transitions (events that move it to another state) between them. The simplest honest implementation is an enum plus a branch:

This is not a toy pattern, it scales further than it looks, and representing states explicitly (rather than a tangle of boolean flags like ) is what makes adding a state later (a tutorial, a level transition screen) tractable instead of an audit of every existing condition.

Win/lose conditions must be expressible as one liners before you start building gameplay around them, "player health reaches zero," "player reaches the flag." If you can't state them in one sentence, your scope is too large; narrow it first. The check lives inside the Playing state's update and simply transitions state when true.

Game feel ("juice") is the layer of audiovisual feedback, a sound on every significant event, a red flash on taking damage, screen shake on impact, a score counter that visibly ticks up, a brief pause ("hitlag/hitpause," 3, 12 frames) before a death, that makes intent to result feel connected rather than clinical. None of this requires deep engineering; it requires the decision to add a small, deliberate amount of it. A useful minimum viable juice list: sound on every significant event, a visible damage response, a live updating score, and a beat (even 200ms) of acknowledgment before transitioning to Game Over so the loss actually lands.

Scope discipline is the other half of shipping. The MVP is not "the smallest technically playable version", it's the smallest version that is emotionally complete: someone who's never seen the game, watched silently for five minutes, knows what to do, feels something on success or failure, and voluntarily tries again. Reliable cut heuristics: cut anything that doesn't touch the core loop; cut anything that requires a whole other unbuilt system first; cut anything that's been "almost done" for over a week (a signal it's harder than estimated); cut anything you're personally excited about but can't justify to a player. Naming three concrete cuts, with reasons, before you run out of time is what separates finishers from permanent works in progress.

Packaging/exporting means producing a build someone without your dev environment can run, Godot's Project becomes Export, Unity's Build Settings, or a bundler for a web/JS game, and getting it in front of at least one outsider (itch.io is the easiest first host). Playtesting means watching someone play in silence, resisting every urge to explain, hesitation, immediate deaths, and whether they try again after losing are your most useful signals, more useful than asked for opinions.

Prove it: Define the smallest complete loop (start becomes play becomes lose becomes restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.

Level 10, The Frame as a Budget.

Capability: Diagnose a described "movement gets jittery at high frame rate" bug down to its timing cause, then justify an architecture that keeps simulation deterministic while presentation stays smooth, and explain when you would deliberately break that rule.

Concepts in this level: separation of simulation and presentation, determinism and reproducibility, the frame as a fixed time budget, profiling basics, input latency, when to break the fixed timestep rules, implications for replay and networking, diagnosing timing bugs, mentoring others.

Teaching

At the master level, the loop stops being code you write and becomes a lens you reason with. A 60 FPS target is a fixed frame budget of 16.67ms, divided among input sampling, simulation, physics, AI, audio, rendering, and OS overhead, and the only way to know where that budget actually goes is profiling (measuring, never guessing).

Diagnosing the classic bug: "smooth at 60Hz, jittery/snapping at 144Hz" is the signature of a fixed timestep simulation without render interpolation (Level 6's core mechanism, now the diagnostic key). The sim commits state at, say, 60 ticks/second; the renderer samples that committed state directly at 144Hz, 2.4 renders per tick. Between ticks the position is frozen; at each tick boundary it jumps. At 60Hz render and sim are in lockstep so the jump is invisible; at any higher render rate the jumps become visible snapping. It is not a physics bug, it's a sampling and presentation bug. The fix is exactly the accumulator + interpolation architecture from Level 6, lerp between previous state and current state, render the blend. Two other frame rate dependent failure signatures worth recognizing: formulas like that should be exponential  and instead compound differently at different tick rates; and floating point rounding that differs subtly at different dt magnitudes, invisible over a second but visible after minutes of accumulation.

Why fixed timestep buys determinism: identical inputs to a fixed dt sim always produce identical output, because the sim never sees wall clock time, only fixed ticks. This is the direct precondition for two systems: replay (record the input stream tagged by tick number; re feed it to reproduce the exact run, used for ghost cars, training mode playback, and dedicated server verification) and deterministic lockstep networking (every peer runs the identical sim; only inputs cross the network, not state, tiny bandwidth, but every peer must wait for the slowest peer's input each tick, which is the latency cost).

Profiling discipline: CPU and GPU work happen in parallel, not serially, the frame finishes when the slower of the two finishes, so know which one you're bound by before optimizing (optimizing CPU logic when you're GPU bound accomplishes nothing). The "present wait" at frame end (blocking for vsync) looks like idle time in a profiler but is time already spent, not recoverable. Sample many frames, not one; check both CPU and GPU traces; fix the first bottleneck, re profile, then fix the next; and never make budget decisions from debug build numbers, debug overhead can be 3, 10x release cost.

Input latency is an inherent, bounded cost of the accumulator architecture: input sampled at render time is only processed at the next sim tick, so in the worst case a press waits up to a full fixed dt before the sim reacts, plus render/display latency on top. This is why competitive/reaction time critical games run higher sim tick rates (CS2 style servers running 64Hz or higher), lower fixed dt bounds the worst case wait more tightly.

When to deliberately break the fixed timestep rule, this is the staff level judgment call the level is really testing: (1) simple games with no networking/replay need (jam entries, casual mobile), the accumulator's complexity buys nothing; a correctly dt scaled variable timestep is the right, simpler call. (2) Physics needing sub stepping for stability (fast objects tunneling through thin walls), you nest a higher frequency physics loop inside the game tick loop; this is applying the rule at two levels, not breaking it. (3) Cross platform bitwise determinism being practically unreachable (x86 vs ARM float behavior differs), the resolution is either fixed point arithmetic (integer math, deterministic by construction) or accepting non determinism and using rollback netcode (GGPO style: each client predicts ahead and re simulates on disagreement, which doesn't require bitwise identical floats across peers the way lockstep does) instead of lockstep. (4) VR/latency critical rendering, where the render loop must never block, some VR runtimes synthesize frames via asynchronous spacewarp/timewarp when the sim misses a deadline, inverting the usual priority so render delivery matters more than sim fidelity. (5) Purely visual systems (particles, ambient effects, UI animation) that carry no gameplay consequence don't belong in the deterministic sim at all, keeping them on render/real time keeps the sim snapshot small and cheap.

Mentoring: the two trains framing lands well with juniors resisting this restructuring, "simulation and rendering are two trains on separate schedules; the renderer's job is just to read the last two known positions and draw where things probably are right now", because it reframes what looks like unnecessary complexity as two clean, separable responsibilities. In review, the standing checklist is: does this multiply correctly by dt; is previous state snapshotted before mutation; is there a spiral of death cap; and is input sampled inside or outside the tick, deliberately.

Prove it: Diagnose a described "movement gets jittery at high frame rate" bug down to its timing cause, then justify an architecture that keeps simulation deterministic while presentation stays smooth, and explain when you would deliberately break that rule.

Glossary.

Accumulator, Running total of unspent real time; filled by elapsed time each frame, drained in fixed size simulation steps.

Action mapping, Binding a physical input to a named action ("jump") so remapping and multi device support don't require touching game logic.

Alpha (blend factor), in 0,1); the interpolation weight between previous and current simulation state.

Anchor / pivot, The point within a sprite that its (x,y) position refers to; commonly top left, sometimes center.

Asset / asset loading / asset pipeline, A runtime loaded data file; the process of turning it into GPU/engine ready form; the toolchain that does this conversion offline.

Blocking vs non blocking input, Blocking halts execution until input arrives (fine for turn based/forms, fatal for real time loops); non blocking returns immediately regardless.

Canvas / framebuffer, The drawable pixel grid surface a frame is assembled into before being shown.

Clearing the screen, Overwriting the whole framebuffer with a background color each frame so last frame's pixels don't bleed through ("ghost trail").

Coordinate system / origin / x axis / y axis, The (x,y) numbering scheme for position; origin is where both are zero.

Deterministic lockstep, Multiplayer model where all peers run an identical simulation from shared inputs only; requires a fixed timestep.

Delta time (dt), Real seconds elapsed since the last frame; the unit conversion that makes motion frame rate independent.

Double buffering, Drawing into an invisible back buffer while the front buffer displays, then swapping, to avoid showing half drawn frames.

Draw call, A CPU becomes GPU command to render specific geometry/texture/shader state; minimizing the count per frame is a core performance lever.

Edge triggered / level triggered, Edge fires only on a state transition (just pressed); level is true continuously while a condition holds (held).

Entity / scene / state machine, A discrete game object; an organized collection of entities representing a level or mode; a system in exactly one named state with defined transitions.

Fixed timestep / variable timestep, Simulation always advances by an identical increment regardless of frame time, vs. advancing by whatever dt was just measured.

Frame / FPS / frame budget, One full input becomes update becomes render cycle; how many complete per second; the total ms available per frame at a target rate.

Game engine, A pre built, integrated bundle of loop, renderer, input, asset pipeline, entity system, physics, editor, and export tooling (Unity, Unreal, Godot).

Game feel / juice, The audiovisual feedback layer (screenshake, hit flash, sound, hitlag) that makes interaction feel responsive.

Interpolation (render time) / extrapolation, Blending between two known past simulation states for smooth rendering, vs. predicting forward from current velocity (simpler, less correct on sudden changes).

Mesh / vertex / triangle / index buffer, 3D geometry defined by connected points grouped into the GPU's only native primitive (the triangle), stored as position + index data.

MVP (Minimum Viable Product), The smallest version of a game that is emotionally, not just technically, complete.

Painter's algorithm, Drawing back to front so nearer objects correctly cover farther ones.

Persistence of vision, The perceptual effect by which rapid still images fuse into perceived motion.

Playtesting, Silently observing someone else play to find friction, rather than asking for opinions.

Present / flip, The call that swaps the drawn buffer to the display, making the frame visible.

Real time vs turn based, World advances continuously regardless of player action, vs. rules advance only on player/AI action (render loop still runs continuously in both).

Screen space / world space, Pixel coordinates tied to the window, vs. the game's own (possibly larger) coordinate system mapped into screen space via a camera/viewport.

Spiral of death, Runaway feedback where slow update steps force more catch up steps, extending the frame further, cascading toward a freeze; prevented by capping frame time.

Sprite / sprite sheet (texture atlas) / UV mapping, A textured quad representing a 2D object; many sprites packed into one shared texture for batching; the (0, 1 normalized) coordinates mapping mesh/quad surface to texture pixels.

State (game state) / transition, A discrete mode (Menu, Playing, Paused, Game Over); the event that moves between states.

Texture / mipmap / block compression, GPU resident image data sampled by shaders; pre shrunk copies for distant sampling; GPU native compressed formats enabling constant time random block decode.

Win/lose condition, The explicit boolean rule determining success or failure.

World state, The complete set of variables describing the game at one instant; what update mutates and render reads.


Part 5. The Game Is A Loop.

L01, The Game Is a Loop: Frames, Motion, and the Illusion of Life.
Every game ever made is a lie your eyes are happy to believe: a program that redraws a still image so fast your brain stitches the frames into motion.

Tier: Beginner Lesson handle: Explain, using a flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.

Intuition.

Dig out a corner of your memory from when you were a kid, bored in class. You took a stack of index cards and drew a stick figure in the bottom right corner of each one. On card one the figure stands still. On card two it lifts its left foot a centimeter. Card three, two centimeters. Card four, mid stride. You kept going for thirty cards until the figure had walked clear across the page. Then you held the whole stack against your thumb, bent it back, and let the cards riffle through, and there it was: a walking person, alive and moving, conjured from nothing but thirty frozen drawings and a rubber band.

That is a flipbook. And that is exactly what a video game is.

A game is not a movie that you watch. It is not a spreadsheet you fill in. It is a program that, from the moment you press Start to the moment you quit, does the same thing over and over as fast as it possibly can:
Look at the world, what is the player doing? What time is it? Where is every object?
Update the world, move things, apply physics, check if the bullet hit the enemy.
Draw the world, paint every pixel of the current state onto the screen.

Then immediately do it again. And again. And again, sixty times a second if you're lucky, thirty times a second if the hardware is struggling, 144 times a second on a gaming monitor that doesn't let the eyes rest for even a millisecond.

Each pass through that cycle is one frame. Each frame is one index card. The speed at which you flip the cards is your frames per second, or FPS. Your brain, just like it did with the flipbook, fuses the cards together and perceives continuous motion.

The loop never stops. It doesn't pause to think. It doesn't take a coffee break between frames. That endless, relentless cycle is the heartbeat of every game ever made, from Pong in 1972 to whatever open world epic shipped this morning.

What's Actually Happening.

The Screen Is a Grid of Tiny Lights.

Before we talk about the loop, we need to understand what the loop is working with.

Your monitor is a grid of tiny lights called pixels (short for "picture elements"). A 1920 no 1080 screen has roughly two million of them arranged in 1,080 rows of 1,920 columns each. Each pixel can be told to shine any color. When the game loop finishes drawing a frame, it hands the GPU a complete description of what color every one of those two million pixels should be, and the monitor lights them all up simultaneously. That snapshot is a single frame.

The key insight: the screen has no memory of what it just showed. It doesn't know a bullet was in the upper left corner last frame. The moment a new frame arrives, it lights up the new pattern and forgets the old one completely. If you want the bullet to appear to have moved, you have to tell the screen where it is now, every single frame. If you forget to draw it, it vanishes. The world exists only because the game loop keeps insisting it does, sixty times a second.

Persistence of Vision and Why the Lie Works.

The reason the flipbook trick works, and the reason video games work, is rooted in how your visual system processes time. Your eyes don't take perfect continuous photographs of reality. Your retina's photoreceptors need a small amount of time to reset after being stimulated. If an image changes faster than your reset rate, your brain interpolates between the states and perceives smooth motion rather than a series of frozen snapshots.

This effect is sometimes called persistence of vision, though the full neuroscience is more complex (the brain's motion perception system fills in a great deal). The practical result is the same: if you update the screen fast enough, you get the perception of life.

Early silent films ran at 16, 18 frames per second, which was fast enough to fool the brain into seeing motion but not fast enough to feel truly smooth, you can still perceive a slight flicker. Modern cinema standardized at 24 fps, which feels natural for film. Games conventionally target 30 fps as a minimum for "playable" and 60 fps for "smooth." Competitive gamers and high refresh rate monitors push to 144 fps, 240 fps, or beyond, because at those rates the cursor movement and the visual feedback feel instantaneous rather than slightly lagged.

The FPS number matters enormously for how games feel, not just how they look. We will explore this in depth at higher rungs. For now: more frames per second means the loop runs more often, which means the world updates more often, which means motion is smoother and input feels more responsive.

A Game vs. a Static Program.

Think about a word processor. You open it, a blank page appears, and then the program waits. It does nothing. It burns no CPU time painting the screen over and over. It simply idles until you press a key, and then it reacts to that one event, updates the document, and goes back to waiting.

This is called an event driven architecture, and it is perfectly sensible for a tool that only needs to respond to human input. The screen only needs to change when something changes.

A game cannot work this way. Even if the player puts down the controller and watches, the game world has to keep running. Rain keeps falling. Enemies keep patrolling. Fire keeps burning. Physics keeps simulating gravity. A timer keeps ticking toward the next wave. The game world is real time, it advances whether or not the player does anything.

This is the foundational difference between a game and most other software:

The game loop is the mechanism that makes real time possible. It runs flat out, frame after frame, keeping the world alive.

Turn Based Is Still a Loop, Just a Slower One.

You might be thinking: "What about turn based games? Chess doesn't need 60 fps." That's true, and this is an important nuance.

In a turn based game, the game rules only advance when the player takes an action. The player moves a piece, then the AI moves, then the player moves again. But the rendering loop still runs constantly. The board still has to be drawn to the screen every frame. Animations (a piece sliding across the board, a highlight blinking on the selected square) still run in real time. The UI still needs to respond instantly if you hover over a piece.

The distinction is between the simulation tick rate (how often the game world's rules advance) and the render rate (how often the screen is redrawn). In a turn based game, the simulation might advance only when the player clicks, but the render loop keeps going at full speed regardless.

At higher rungs you will learn to decouple these two rates, separating "how fast I update the physics" from "how fast I draw the screen", because they have different requirements and different performance characteristics. For now, the key insight is: the render loop runs constantly in all games. The distinction between real time and turn based is about when the rules advance, not about whether the loop exists.

The Three Jobs of Every Frame.

Every frame the loop performs exactly three jobs, in order. Different engines give them different names, but the responsibilities are universal:

Job 1: Input / Read the World

Before anything can happen, the game needs to know the current state of the universe. This means:
Polling the keyboard, mouse, controller, or touchscreen: "What buttons are pressed right now?"
Reading any pending network messages in a multiplayer game: "Did another player just shoot?"
Reading the current time: "How many milliseconds have passed since the last frame?"

That last point, reading how much time has passed, is more important than it first appears. A frame doesn't always take the same amount of time. Frame one might take 16 milliseconds (60 fps). Frame two might take 33 milliseconds (30 fps) because something expensive happened. If the player's character moves 5 pixels per frame, they will move twice as slowly during the slow frame. The solution is to express all movement in terms of time rather than frames, "move 300 pixels per second" rather than "move 5 pixels per frame", so that speed stays consistent regardless of FPS. This is called delta time, and it is one of the first real techniques you will learn in L02.

Job 2: Update the World

With fresh input in hand, the game advances its world state. World state is the complete description of everything that exists: every object's position, velocity, health points, animation frame, and relationship to every other object.

During the update step:
The player character moves based on the input gathered in step 1.
Enemies execute their AI behavior (patrol, chase, attack).
Physics runs: gravity pulls objects down, collisions are detected and resolved.
Game rules are checked: did a bullet hit an enemy? Is the player's health at zero? Did the timer run out?
Any state changes are committed: "Enemy 3 is now dead. Remove it from the active list."

The update step is purely logical. It manipulates numbers in memory. It does not touch the screen at all. The screen hasn't been told anything yet.

Job 3: Render / Draw the World

Once the world state has been fully updated, the game draws it. The renderer walks through every object in the world state and paints it onto the screen at its current position with its current appearance.

In a 2D game, this might mean drawing background tiles first, then character sprites, then UI elements on top, ordering matters because later drawings cover earlier ones, like layers in a painting.

In a 3D game, the renderer sends geometry to the GPU, which runs shaders and produces a depth sorted image of the 3D scene.

Once rendering is complete, the finished frame is handed to the display. Then the loop immediately jumps back to step 1 and starts the next frame.

The separation of Update and Render is not just aesthetic, it is architecturally important. It means you can change how the world looks without touching the logic, and vice versa. It means you can run the game logic faster or slower than the render rate. It means the renderer can interpolate between two logical states for silky smooth visuals even if the physics simulation runs at a fixed low tick rate. All of that comes later. For now, know that the separation is deliberate and valuable.

What "World State" Means.

The concept of world state is worth dwelling on because it is foundational to every lesson that follows.

A game's world state is the complete set of variables that describe the game at a single instant in time. If you saved every variable to a file and loaded it back later, the game should look and behave exactly as it did at that moment. (This is, in fact, how save games and replays work.)

World state might include:
The player's X and Y position:
The player's current health:
A list of all enemies, each with their own position, health, and state
The current score:
The elapsed time:
Which sound effects are currently playing
Which particles are currently active

Every frame, the update step reads the old world state and produces a new world state. The render step reads the new world state and draws it. The world state is the shared language between logic and rendering.

This model, state in, state out, render state, is one of the cleanest ideas in software engineering, and it appears not just in games but in UI frameworks, simulations, and server architectures. When you understand it deeply, you understand a lot.

The Loop in Code, A First Glimpse.

You don't need to understand every detail of the following, but seeing it once gives the abstract loop a concrete shape. This is pseudocode, intentionally simplified, engine agnostic, and not tied to any specific syntax:

That's it. Every game you have ever played, from Super Mario Bros. to The Witcher 3 to Minecraft, is this loop. The contents of update world and render world grow from a few dozen lines to millions of lines of code, but the loop itself never changes.

Real engines abstract this loop from you. In Unity you implement Update and the engine calls it every frame. In Godot you implement. In a browser game you call requestAnimationFrame. In Pygame you write the while loop yourself. Different surfaces, identical structure underneath.

How Fast Is Fast Enough?.

We established that more FPS is generally better. But why does 60 feel smooth while 15 feels choppy? And is there a point of diminishing returns?

At 15 fps, each frame takes about 67 milliseconds. Objects can jump noticeable distances between frames. Your eyes can perceive the individual frames. Motion feels like a slideshow.

At 30 fps, each frame takes about 33 milliseconds. For slow paced games, a puzzle game, a slow RPG, a cinematic narrative game, this is often acceptable. The brain can follow the motion, though fast moving objects may blur or stutter.

At 60 fps, each frame takes about 16 milliseconds. This is the widely accepted standard for "smooth" gameplay. Most competitive games target this. Input latency drops noticeably: you press a button and see the result within 16ms or less, which feels nearly instant.

At 120 fps and above, the incremental improvement becomes harder for most people to see but easier to feel, particularly in mouse movement and first person camera rotation. High refresh rate displays are popular among competitive FPS players precisely because the feedback feels more instantaneous.

There is also a frame rate problem at the other extreme: if a frame takes too long, if update world or render world has too much work to do, the frame rate drops below 30, and the game can become unplayable. This is called a frame rate drop or a frame spike. Managing the budget of work that can happen in one 16ms window is one of the core disciplines of game optimization. We will return to this throughout the guide.

The Loop and Time Are Inseparable.

Here is a subtlety that trips up almost every new game developer: the game loop and real clock time are not the same thing.

The loop runs as fast as the hardware allows (unless artificially capped). On a powerful machine, uncapped, the loop might run 800 times per second. On a slow machine, it might run 20 times per second. If the player moves 5 units per frame, they will move 4,000 units per second on the powerful machine and 100 units per second on the slow one. The same code produces completely different game behavior depending on the hardware.

The fix, delta time, makes movement frame rate independent by scaling it against the real time elapsed. If the player moves at 300 units per second and the last frame took 0.016 seconds (16ms), you move them 300 no 0.016 = 4.8 units this frame. If the last frame took 0.033 seconds (33ms at 30fps), you move them 300 no 0.033 = 9.9 units, further, because more time passed. At the end of one second, regardless of frame rate, the player has moved approximately 300 units.

Delta time is the first real technique you will implement in L02. I'm mentioning it now because it illustrates something important: the game loop has a relationship with real time that you have to manage consciously. The loop does not automatically know how much time has passed. You have to measure it, record it, and use it.

The Workflow (copy this).

When you sit down to build or study any game, including ones other people have made, use this mental checklist to orient yourself:
Find the loop. In whatever engine or framework you are using, locate the function or code block that runs every frame. In Unity it's Update. In Godot it's process. In raw JavaScript it's requestAnimationFrame. In Pygame it's the block. If you can find the loop, you can find everything else by starting there.
Find the three jobs. Inside that loop (or called from it), identify where input is read, where the world is updated, and where things are drawn to the screen. They may be in separate functions, separate files, or even separate threads, but they are always present.
Find the world state. Identify the variables that describe the game at a moment in time. These are the things that change each frame in the update step and get drawn each frame in the render step. Understanding the world state is understanding what the game is.
Watch a single frame. Mentally or with a debugger, trace through exactly what happens during one pass of the loop. What input arrives? What variables change? What gets drawn? This single frame inspection is the most powerful debugging tool you have, because if you understand one frame, you understand the entire game.
Ask: what is this frame's delta time? Get into the habit of noticing whether the code accounts for variable frame time. If it doesn't, flag it as a potential bug. This is the most common beginner mistake, and catching it early saves enormous debugging pain later.

Produce the Artifact.

The lesson handle is: Explain, using a flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.

Close this document and try to say the following out loud, or write it in your own words. Do not look at notes.

The flipbook part (aim for two to three sentences):
A flipbook creates the illusion of motion by showing many slightly different still images in rapid succession. Your brain fuses the individual frames into perceived continuous motion, this is called persistence of vision. A video game does exactly the same thing: it draws a new still image to the screen dozens of times per second, and your brain stitches those frames into a living, moving world.

The loop part (aim for one clear sentence):
Because the game must keep drawing new frames constantly, it runs the same sequence of steps over and over in an endless loop for as long as the game is running.

The three jobs (name them without looking):
Every frame, the loop performs three jobs: (1) read input, poll the keyboard, mouse, or controller and note how much time has passed; (2) update the world, advance physics, AI, and game logic based on that input and time; (3) render, draw the current state of the world to the screen.

If you can say all three parts without hesitation, you own this rung. If any part stalls you, reread that section once more and try again. The goal is to be able to explain this to a smart twelve year old in under sixty seconds.

Pitfalls.

1. Thinking the loop is optional for simple games.
"My game is a puzzle game with no animation. Do I really need a loop?" Yes. Even if nothing moves, you still need to detect when the player clicks a tile, update the puzzle state, and redraw the board. The loop is the only mechanism you have for receiving input and reflecting changes. Skipping it means a frozen program.

Fix: Always start with a loop, even if the update step initially does almost nothing. You will add to it over time.

2. Confusing frame rate with game speed.
Beginners often write inside the loop, assuming a fixed frame rate, and then wonder why the player moves at different speeds on different machines or when the frame rate drops.

Fix: Express all motion in units per second and multiply by delta time. You will implement this in L02.

3. Doing expensive work inside the loop that should happen once.
Loading a texture from disk, parsing a file, or creating a large data structure inside the loop body will run that expensive operation every frame, potentially hundreds of times per second. Frame rate will crater.

Fix: Load and initialize assets before the loop starts (in a setup/initialization phase). The loop should only use things that are already in memory.

4. Drawing before updating.
If you render before you update, the player sees the state from the previous frame for one extra tick. In practice, for one frame this is nearly imperceptible, but it can cause subtle off by one bugs in animations and collision detection.

Fix: Always follow the order: input becomes update becomes render. This is convention for good reason.

5. Forgetting that the render step overwrites everything.
New developers sometimes expect that if they didn't draw something this frame, it will still be visible from last frame. It won't. Each frame starts with a blank (or cleared) screen. If you want something to appear, you must draw it every single frame.

Fix: Think of each frame as a fresh blank canvas. Every object that should be visible must be explicitly drawn, every time.

6. Conflating "game paused" with "loop stopped."
When a player pauses a game, beginners sometimes stop the entire loop. But the pause screen still needs to be drawn, the Escape key still needs to be detected, and background music might still need to tick. Pausing the game means pausing the simulation, not the loop.

Fix: Keep the loop running always. Use a flag (e.g., ) to skip the simulation update while still running input and render.

Terms Used.
Pixel, A single light emitting cell in a display grid. A screen is a rectangle of pixels, each capable of showing any color. "Pixel" is short for "picture element."
Frame, One complete still image drawn to the screen by a single pass of the game loop. The sequence of frames creates the illusion of motion.
Frames per second (FPS), How many frames the game loop completes in one second. Higher FPS means smoother motion and lower input latency. Common targets: 30 fps (acceptable), 60 fps (smooth), 120+ fps (competitive/high refresh).
Game loop / main loop, The central while loop of a game that runs continuously from start to quit, executing input, update, and render on every iteration.
Input, Data from the player (keyboard, mouse, controller, touchscreen) or from external sources (network, sensors), read at the start of each frame.
Update, The phase of each frame where game logic runs: physics, AI, collision detection, score tracking, and all other simulation logic. Changes the world state.
Render / draw, The phase of each frame where the current world state is painted onto the screen. Does not modify logic, only reads state and produces visuals.
World state, The complete set of variables describing every aspect of the game at a given instant: positions, velocities, health points, scores, timers, and so on. The update phase transforms the world state; the render phase displays it.
Real time, A mode where the game world advances continuously with the passage of real clock time, regardless of player input. Contrasted with turn based, where the simulation only advances when the player acts.
Turn based, A game structure where logical turns advance only on player (or AI) action. The render loop still runs continuously; only the simulation is turn gated.
Delta time (dt), The real world time elapsed between the start of the previous frame and the start of the current frame, typically measured in seconds or milliseconds. Used to make motion and simulation frame rate independent.
Persistence of vision, The perceptual phenomenon (more precisely: a combination of retinal persistence and the brain's motion prediction system) by which a rapid sequence of still images is perceived as continuous motion.
Frame rate drop / frame spike, An episode where a single frame takes significantly longer than usual to complete, causing a visible stutter or freeze. Usually caused by an expensive operation in the update or render phase.
Event driven architecture, A program structure that waits idle until an external event (keypress, click, network message) arrives, then handles it. Efficient for tools and UIs, but insufficient for real time games that must update continuously.
Simulation tick rate, In games that separate simulation from rendering, the rate at which the game rules/physics update, independent of the visual frame rate.

Going Deeper.

Before moving to L02, spend time with each of the following:

Practice: Dissect a game loop in the wild.
Pick any game framework or engine you have access to, Unity, Godot, Pygame, LÖVE2D, a browser canvas project, anything. Find the place where the main loop lives. Print or log a message inside it to confirm it is running every frame. Count how many times it fires per second. Then identify where input is read, where logic updates, and where drawing happens. You don't need to understand every line, just find the three jobs.

Practice: Draw a flipbook.
Literally make one, even a tiny one on sticky notes. Draw a circle that moves across five notes. Flip them. Feel the illusion. Now you have a physical memory of what the loop produces. This is not silly, having a somatic memory of the concept makes it stick differently than reading alone.

Practice: Think through a game you know.
Pick a simple game, Flappy Bird, Breakout, Snake. Walk through one frame mentally. What is the world state? (The bird's y position and velocity, the pipe positions, the score.) What input arrives? (The player tapped or didn't tap.) How does the update step change the world state? (Gravity pulls the bird down; if tap, add upward velocity; move pipes left; check for collision.) What does the render step draw? (Background, pipes, bird, score.)

Read: nothing yet, before you read external resources, get the mental model solidly in place through the practice above. The concepts in this lesson are foundational enough that any quality beginner game tutorial will reinforce them once you have this frame.

You now understand what a game fundamentally is: a loop that creates the illusion of a living world by redraws a still image dozens of times per second, reading input, updating state, and rendering, on every single pass. This is the bedrock. Every technique in this guide, physics, collision, AI, sound, networking, sits on top of this loop.

In L02: Your First Loop, you will stop thinking about the loop abstractly and start writing it. You will measure real delta time, move an object at a consistent speed regardless of frame rate, and hold the three jobs in a structure you can extend for any game you build. See you there.


Part 6. Your First Loop.

L02, Your First Game Loop: Input, Update, Render.
The frame is the atom of game time: everything your game does, every button press registered, every character moved, every pixel painted, happens inside a repeating three step cycle that you are about to write by hand.

Tier: Beginner Lesson handle: Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.

Intuition.

Imagine you are a short order cook at a very busy diner. Every few seconds a ticket comes in. You do three things in strict order: (1) read the ticket, (2) cook the food, (3) plate and send it out. You never plate before you cook. You never cook before you read the ticket. And you never stop to do anything else between those three steps, no chatting with the waitstaff, no checking your phone, because the next ticket is already waiting.

Your game loop is that cook. The "ticket" is whatever the player did since the last frame (pressed left, released jump, moved the mouse). Cooking is updating all the game objects in response to that input. Plating is drawing the resulting state to the screen. Then you loop back and do it all again, sixty times a second if you can manage it, thirty if you cannot, and at least once a second if the game is truly struggling.

The order is not arbitrary. It flows from a simple truth: you can only draw what you know, and you can only know what you have already calculated, and you can only calculate based on what the player just told you. Flip any two steps and you get a game that reacts to ghost input, draws things before they move, or shows the previous frame's position while reporting the new one. Players feel this immediately, even if they cannot name it. It shows up as lag, jitter, or the eerie sense that the character is one step behind their brain.

One more piece of the analogy: the cook does not wait for a slow customer before starting the next ticket. If a frame takes too long, the game does not pause, it just gets behind. Understanding that pressure is what this lesson is about.

What's Actually Happening.

The Loop Itself.

In L01 you saw that a game is, at its heart, a loop. Here is the skeleton in pseudocode:

That is the whole thing. Three function calls inside a while condition. The condition running starts as true and becomes false the moment the game should quit, the player closes the window, presses Escape, or the game reaches its end state. Once running is false, the while block exits, the program falls through to any cleanup code, and the process ends.

Everything else you will ever learn about game architecture, entity component systems, physics engines, scripting VMs, render pipelines, is detail layered on top of this skeleton. Never lose sight of it.

Phase 1: Process Input.

The operating system collects raw hardware events in a queue: key down, key up, mouse moved, controller button pressed, window resized. Your game does not receive these events the instant they happen, it receives them when it asks. process input drains that queue.

This distinction matters. If you skip process input for even one frame, those events back up and you process them late next frame, doubling apparent lag. If you call it twice in one frame, you might consume events that were meant for the next frame. Once per loop, at the start: that is the rule.

During this phase you typically:
Ask the OS or your framework for all events that arrived since the last call.
Translate hardware codes into game meaningful signals ("the left arrow is held down", "the jump button was just pressed this frame, not last frame").
Store those signals somewhere your update phase can read them, often a simple struct or dictionary called input state.

You do not move the player here. You do not calculate physics here. You just listen and record.

Blocking vs. non blocking input

There are two fundamentally different ways to read input, and confusing them is the source of many beginner bugs.

Blocking input (also called synchronous input) means your program halts and waits until the user does something. Think of input in Python or scanf in C. While your program is waiting, nothing else runs, the screen does not update, physics does not tick, music does not play. This is completely fine for a text adventure or a form, but catastrophic for a real time game. Sixty times a second, your game cannot afford to stop and wait.

Non blocking input means you ask "did anything happen since I last checked?" and get an immediate answer either way. If nothing happened, you get back an empty list and move on. If several things happened, you process them all and move on. The loop never stalls.

Every game framework you will use, Pygame, SDL, SFML, Unity, Godot, Unreal, uses non blocking input by default in its main loop. When you call or, you are asking a queue "what have you got for me?" and getting an instant answer. This is the model to internalize.

Phase 2: Update.

update is where the game world advances by one frame. This is the most computationally expensive phase and the one that grows most as your game gets more complex.

In the simplest possible game, a dot that moves when you hold an arrow key, update does this:

As games grow, update handles:
Moving all entities according to their velocities
Running physics (gravity, collision detection, collision resolution)
Advancing animations by one frame
Running AI behaviour trees
Ticking timers and cooldowns
Checking win/lose conditions
Spawning and destroying objects

All of that happens before a single pixel is drawn. The render phase will draw the world as it stands at the end of update, a fully consistent snapshot. If you let rendering and updating interleave, you get "tearing" where half the screen shows the old state and half shows the new.

Phase 3: Render.

render (sometimes called draw) reads the current state of every visible object and paints it to the screen. It never modifies game state. It is a pure read operation on the world that update just finished writing.

The simplest render looks like this:

The clear screen call is mandatory and often forgotten by beginners. Without it, you are drawing the new frame on top of the old one. If the player moved, you will see a trail of every previous position, a smear across the screen. Clear first, draw everything fresh, then present.

At the hardware level, most frameworks use double buffering: you draw into a back buffer that is invisible to the player, then swap it to the front all at once. This prevents the player from seeing a half drawn frame. The flip or present call at the end of render triggers that swap. Do not forget it or your game will appear to freeze.

The Order of Operations Within a Frame.

Let us make the order explicit one more time, because it is genuinely important:

Why input before update? Because update needs to know what the player did this frame in order to move the player this frame. If you updated first, you would be responding to last frame's input, a one frame lag that players in fast twitch games will notice.

Why update before render? Because render should draw the world in its current correct state. If you rendered first, you would be drawing last frame's positions, then updating to new positions that only appear next frame. Every object on screen would be one frame behind its logical position.

Why render last? Render is a read only snapshot operation. Its job is to faithfully report what update produced. Putting it last guarantees the snapshot is complete.

Swap any two and something breaks:
Render becomes Input becomes Update: You draw before you update. Everything is one frame behind.
Update becomes Input becomes Render: You update before you have this frame's input. You are responding to stale data.
Input becomes Render becomes Update: You draw before you update, same problem as above.
Update becomes Render becomes Input: You process input after drawing, it's fresh for the next update but you drew without it.

Only one order is correct. Process input, update the world, render the result.

Exiting the Loop.

The running flag gives you a clean exit mechanism. Set it to false from anywhere, from your input handler when the player presses Escape, from your update logic when health reaches zero, from your window event handler when the OS sends a close signal, and the loop exits naturally on the next iteration.

This is cleaner than calling exit or abort mid loop, which can leave resources (open files, network sockets, audio streams) in a dirty state. Let the loop finish its current iteration, then clean up after the while block.

The Workflow (copy this).

Here is a concrete procedure for writing your first working game loop from scratch. Do this in whatever language you are learning.
Set up a window. Use your framework's initialization function. Get a surface or canvas to draw on. Store a reference to it.
Declare your game objects. For now, just a player: player x, player y, player speed. Pick a starting position near the center of the screen.
Declare an input state struct or variables. At minimum: left held, right held, up held, down held, all starting false.
Write process input. Loop over the event queue. If a key down event fires for the left arrow, set. If a key up event fires, set. Handle the quit/escape event by setting.
Write update. Check each input flag and adjust player x / player y accordingly.
Write render. Clear the screen to a background color. Draw a rectangle or sprite at. Call your framework's flip/present function.
Write the main loop.
Run it. The dot should appear and respond to arrow keys. Press Escape; the window should close.
Break things deliberately. Comment out clear screen. Move the player around, observe the smear. Uncomment it. Swap update and render, does the dot feel off? Restore. These experiments will anchor the theory in your hands.

Produce the Artifact.

Your lesson handle is: Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.

Here is how to do it step by step.

Step 1: Set up your state.

Think about what data you need. A game loop needs to know: is it still running? Where is the player? What is the player doing?

Step 2: Write the three phases as named blocks.

Step 3: Write the main loop.

Step 4: Write your explanation of why the order matters.

In your own words (not copied from this lesson), answer the following:
If render ran before update, what would the player see?
If update ran before process input, whose input would it be responding to?
Why does render never write to player x or player y?

A passing answer hits all three. A strong answer also notes that the three phase order creates a clean, predictable guarantee: by the time any pixel reaches the screen, the game world is in a fully consistent state for that frame.

Pitfalls.

1. Forgetting to clear the screen before drawing.
The back buffer is not automatically blank at the start of each frame. Whatever you drew last frame is still there. If you draw your player at a new position without clearing, both the old and new positions appear, leaving a trail.
Fix: Always call your clear or fill function as the very first line of render.

2. Mixing update logic into the render phase.
It feels natural, while drawing, to also think "and while I'm at it, move this thing." Resist it. Render must be read only. If update and render are tangled, you cannot easily add a pause screen, a replay system, or server authoritative multiplayer, all of which need to separate "what is the state" from "draw the state."
Fix: Make render take no arguments beyond access to the world state, and make it return nothing. If you find yourself writing inside render, move that line to update.

3. Using blocking input (like input or readline) inside the game loop.
This freezes the game until the player types something. The screen stops updating. Audio stutters. Everything waits.
Fix: Use your framework's event queue, which is always non blocking. If you need text input from the player (e.g., entering a name), handle it with a dedicated text input state that still runs inside the loop, buffering characters from key events.

4. Checking key state instead of key events for one shot actions.
"Is this key currently held?" and "was this key pressed exactly this frame?" are different questions. If you check "is jump held?" you trigger jump every frame the key is down, which usually means the player launches into the air continuously instead of getting a single jump.
Fix: Distinguish between pressed this frame (a state transition: was up last frame, is down this frame) and held (currently down). Most frameworks expose both. Use pressed this frame for one shot actions (jump, fire, open menu) and held for continuous movement.

5. Forgetting the present / flip call at the end of render.
You draw everything into the back buffer but never swap it to the front. The screen shows whatever it showed last, which might be a blank window or the first frame forever.
Fix: The last line of render is always the swap/present call. No exceptions.

6. Putting the quit check in update instead of process input.
If the player closes the window and you only check for it in update, you may have already tried to render to a destroyed window surface, causing a crash.
Fix: Handle the QUIT event in process input immediately. Set there. Update and render will not run again after the current iteration ends.

7. Assuming the loop runs at a fixed speed without enforcing it.
On a fast machine your loop might run 2000 times per second. On a slow machine, 20. If movement is and speed is 3 pixels per iteration, the player moves 6000 pixels/second on the fast machine and 60 pixels/second on the slow one.
Fix: This is the subject of later rungs (delta time and fixed timesteps), but be aware of the problem now. A bare loop with no timing is non deterministic across hardware. For your first experiments it is fine. For any released game it is not.

Terms Used.
Game loop: The central repeating structure of a real time game. Each iteration is one frame. The loop runs until the game exits.
Frame: One complete execution of the game loop, one round of input, update, and render. At 60 frames per second (fps) each frame has about 16.7 milliseconds to complete.
Process input (phase 1): The stage of each frame where hardware events are read from the OS event queue and translated into game meaningful signals.
Update (phase 2): The stage of each frame where game state advances, positions change, physics tick, AI decides, timers count down.
Render (phase 3): The stage of each frame where the current game state is drawn to the screen. Read only with respect to game state.
Event queue: A buffer maintained by the OS (and surfaced by your framework) that collects hardware input events between your calls to process them.
Blocking input: A read that halts the program until the user provides input. Incompatible with a real time game loop.
Non blocking input: A read that returns immediately with whatever events have accumulated. The model used in all real time game frameworks.
running flag: A boolean that controls the game loop's while condition. Set to false to exit the loop cleanly.
Clear screen: Filling the back buffer with a solid color before drawing the new frame, so no previous frame's content bleeds through.
Double buffering: A technique where one buffer is displayed while another is drawn into. When drawing is complete, they swap. Prevents partial frames from being visible.
Back buffer: The invisible drawing surface in a double buffered setup. Your code draws here; present makes it visible.
Present / flip: The call that swaps back and front buffers, making the newly drawn frame visible on screen.
Input state: A data structure that records the current signals derived from raw events, which keys are held, which were just pressed, where the mouse is.
Key pressed this frame: A transient signal: true only on the frame when a key transitions from up to down. Distinct from "key held."
Key held: A continuous signal: true on every frame the key is down, regardless of how long it has been held.
Delta time (dt): The duration of the previous frame in seconds. Not covered in depth here, but the variable that makes movement frame rate independent. See rung 4.

Going Deeper.

Before moving to the next rung, practice these:
Implement the pseudocode in this lesson in a real language. Pygame (Python), SFML (C++ or C ), or Raylib (C, C++, and many bindings) are excellent choices. Get a rectangle moving with arrow keys.
Add a second object, a stationary target, and draw it in a different color. Observe that render draws both on every frame with no extra loop needed.
Try deliberately breaking the order as described in the experiments under The Workflow. See the smear, feel the lag. Restore the correct order and notice how the game snaps back.
Add a simple fps counter: count how many frames pass per second and print it to the console or window title. Notice how the number varies based on what your machine is doing. This is your first encounter with the timing problem.
Read the event handling section of your chosen framework's documentation. Understand the difference between querying "is this key down right now?" and "did this key go down this frame?", both are useful, and knowing which to use when is a core skill.

A note on what you just built. The loop you wrote in this lesson is not a toy. Strip away the graphics, the audio, the physics, and the scripting from any commercial game and this is what remains. The loop in a AAA title is structurally identical to yours: poll the platform layer for input, advance the simulation, render the result. The sophistication is in what update and render contain, not in the loop itself.

Bridge to the next rung. Right now your game objects are just loose variables: player x, player y, player speed. That works for one object, but what happens when you have a player, ten enemies, thirty bullets, and a hundred collectibles? You need a way to organize data so that update can find everything it needs to move, and render can find everything it needs to draw, without a list of hard coded variable names a mile long. Rung 3, Where Things Live, introduces game objects, entities, and the idea of a scene or world container. By the end of it, your loop will not change at all; only what lives inside update and render will become dramatically cleaner.


Part 7. Where Things Live.

L03, Where Things Live: Coordinate Systems and Drawing to the Screen.
Every pixel has an address: once you understand the grid, you can put anything anywhere, and understand why games look broken when you forget to clear it.

Tier: Novice Lesson handle: Given an origin and axis convention, compute where a sprite at (x, y) lands on screen, and explain why you clear the screen at the start of every frame before drawing.

Intuition.

Picture a city built on a perfect grid. Every block has a number going left to right along the street signs, and every block has a number going top to bottom on the avenue signs. If someone tells you "meet me at 5th Street, 3rd Avenue," you can navigate there without a map, you just count. The whole city is described with two numbers.

Your game window is that city. The grid is called the coordinate system, and the two numbers are called x and y. Every thing you draw, a hero, a bullet, a background tile, lives at some (x, y) address in that grid. The game engine's entire job of "putting stuff on screen" is just translating those numbers into lit up pixels.

Now imagine this: at the start of every morning, city workers come in and paint every block of the city white. Then the day's businesses re hang their signs. If the painters skipped a day, last week's torn posters would still be stuck to the walls behind the new ones. That's exactly what happens when you forget to clear your screen before drawing a new frame. The previous frame's image bleeds through. You'd see your character duplicated across its entire movement path, like a trail of ghosts.

That analogy covers both big ideas in this rung. Let's go make them concrete.

What's Actually Happening.

The Coordinate System.

A coordinate system is a formal agreement about how to describe positions using numbers. In two dimensions, you need two numbers. The standard shorthand is (x, y).

x, how far left or right.
y, how far up or down.

The point where x = 0 and y = 0 is called the origin. Everything else is measured relative to it.

In a math class, the origin sits in the center of the page, x increases to the right, and y increases upward. This is called a y up convention. If you move a point "up" in the world, its y number gets larger.

In most 2D game frameworks and windowing systems, the origin is pinned to the top left corner of the window, x still increases to the right, but y increases downward. This is the y down convention. Moving a point "down the screen" makes its y number larger.

Why the difference? Historical reasons rooted in how CRT televisions drew images, the electron gun swept from the top left corner row by row, so the natural order of pixels was top to bottom, left to right. Framebuffers and raster display systems inherited that convention, and most 2D graphics toolkits never changed it. When you write a game in HTML5 Canvas, Pygame, SDL2, SFML, LibGDX, or most 2D frameworks, you are almost certainly in y down territory.

3D engines are more mixed. Unity uses a y up left handed coordinate system. Unreal uses a y up right handed system (though it labels what Unity calls Y as Z). Godot 2D uses y down; Godot 3D uses y up. The lesson: always check the documentation of your engine/framework before assuming, because getting this wrong causes your game objects to move in the wrong direction when you push "up."

The Origin and Axes.

Let's build the mental picture clearly for the common 2D y down case.
The origin (0, 0) is the top left pixel of your window.
Moving right increases x.
Moving down increases y.
The bottom right corner of a 800 no 600 window is approximately (799, 599), one less than the window size because pixels start at zero.

A sprite at position (100, 50) is 100 pixels from the left edge and 50 pixels from the top edge.

A sprite at position (0, 0) is pinned to the top left corner.

A sprite at position (400, 300) in an 800 no 600 window is dead center.

One critical detail: when we say a sprite is "at" (x, y), we usually mean its top left corner is at that position. This is the default in most 2D APIs. Some engines let you set the anchor point or pivot, a relative position within the sprite (center, bottom center, etc.) that becomes the "handle" the coordinate refers to. If your sprite appears offset from where you expect, a wrong anchor is often the culprit.

Screen Space vs. World Space.

Here's a distinction that won't fully matter until Rung 5 or 6, but you should plant the seed now.

Screen space is the coordinate system of your actual window pixels. (0, 0) is top left, (799, 599) is bottom right. Everything on screen lives in screen space.

World space is the coordinate system of your game world. In a small game where the world fits on one screen, they might be identical. In a scrolling platformer, the world might be 10,000 pixels wide, but you only ever see 800 pixels of it at a time. The camera is a viewport into world space. Whatever portion of world space falls inside that viewport gets projected (mapped) into screen space for display.

Right now, at Rung 3, your world and your screen are the same size. You're not scrolling. So world space equals screen space. Enjoy it, the math is trivial. Just know the concept exists, because in L05 and beyond you'll start needing a camera.

Pixels.

A pixel is the smallest addressable unit on a display. On a physical screen, it's a tiny dot of colored light. In software, it's a number (or group of numbers) that says what color that dot should be.

A 1920 no 1080 display has 1,920 columns and 1,080 rows of pixels, about 2 million total. Your game runs in a window of some smaller size (say, 800 no 600). That means your game is responsible for specifying the color of each of those 480,000 pixels every frame.

"Specifying the color" doesn't mean writing a loop over every pixel by hand. You call draw functions, "draw this rectangle here," "draw this image at this position", and the graphics system figures out which pixels to update.

The Framebuffer and Canvas.

Your graphics system maintains a region of memory called the framebuffer. It is literally a grid of color values, one per pixel, for the whole window. When you call, the graphics system writes color values into the corresponding cells in that grid. When the frame is done and the system "presents" or "flips" the frame, those color values are sent to the display hardware, which lights up the actual screen.

In web development, the element exposes a 2D drawing context that works the same way conceptually. In Python's Pygame, you draw to a Surface. In Unity 2D, a GPU backed framebuffer is managed for you. The terminology differs, but the idea is universal: there is a grid of color slots, you fill them in each frame, and then the system shows the result.

The framebuffer is not automatically erased between frames. This is the crucial detail.

When your loop runs:

After frame 2, the framebuffer still has the hero's pixels from frame 1 at (100, 200), because you never overwrote them. The hero appears twice. Move the hero across the whole screen without clearing, and you get a smear of every position the hero ever occupied.

Clearing the Screen.

The fix is simple and universal: at the start of every frame, fill the entire framebuffer with a single background color. This is called clearing the screen (or clearing the canvas, or clearing the buffer).

Because you fill every pixel with a solid color before drawing anything, whatever was there last frame is completely overwritten. You start with a blank slate. Then you layer your sprites, UI, effects, all in the correct positions for this frame. The result is a clean image with no ghosting.

This operation is fast. Modern hardware can fill a framebuffer at many gigabytes per second. On a 800 no 600 window with 4 bytes per pixel, you're filling about 1.9 megabytes, negligible. Don't worry about the cost.

A subtlety: some engines use double buffering or triple buffering. Instead of one framebuffer, there are two (or three). You draw to one buffer while the display is showing the other. When you finish drawing, you swap them (a "present" or "flip" call). This prevents screen tearing (the visible artifact of the display reading the buffer mid update). Your clear then draw sequence still applies exactly the same way, you just know that the buffer you're drawing to may have last frame's image in it from two frames ago (because you swapped), which is why clearing is still essential.

Drawing Primitives.

A drawing primitive is a basic shape the graphics system knows how to draw. Common ones:
Rectangle: defined by a top left corner (x, y), a width, and a height. Optionally filled or just an outline.
Circle: defined by a center point and radius.
Line: defined by two endpoints.
Point: a single pixel at (x, y).
Image / Sprite: a pre made grid of colored pixels loaded from a file (PNG, etc.), drawn starting at (x, y).

When you draw a sprite (an image), the engine copies its pixels into the framebuffer starting at the top left corner of the sprite's position. If the sprite is 32 no 32 pixels and you draw it at (100, 50), the engine fills framebuffer pixels from (100, 50) to (131, 81).

Position as Pure Numbers.

Here's a mindset shift that trips up beginners: your game doesn't think in "pixels" the way a Photoshop user does. Your game thinks in numbers. A position is just a pair of floating point numbers, (x, y), that happen to be interpreted as a pixel address when drawing.

This matters because:
Positions can be non integer. A sprite can be at (100.7, 50.3). When the engine draws it, it rounds to the nearest pixel (or uses sub pixel rendering). But your physics can operate in fractional coordinates for smooth movement. You accumulate in floats and only discretize when drawing.
Positions can be outside the window. (−50, 200) is a valid position. The sprite is just partially or fully off screen. The engine clips it, doesn't draw the parts outside the window boundaries. This is how scrolling, spawning off screen enemies, and off screen bullets work.
Zero is a special but arbitrary choice for origin. Different engines move the origin, flip axes, or put the origin at the center. The math is always the same: you're measuring distance from some reference point along two perpendicular axes.

A Concrete Example: Placing Three Objects.

Suppose you have an 800 no 600 window (y down, origin top left).

You want to place:
A player sprite (32 no 32 px) in the center of the screen.
An enemy sprite (32 no 32 px) in the top right corner.
A coin sprite (16 no 16 px) near the bottom left.

Player in center:
Center of screen is (400, 300). If the sprite's anchor is its top left corner, you want the top left of the sprite to be at (400 − 16, 300 − 16) = (384, 284), so the sprite's center aligns with the screen's center.

Enemy top right:
Top right of the window is (800, 0). But if you place the sprite at (800, 0), its left edge is at x=800, which is just outside the right edge of the window. To see the full sprite, place it at (800 − 32, 0) = (768, 0).

Coin near bottom left:
Bottom left of screen is (0, 600). "Near" might mean 20px in from each edge. The coin sprite is 16 no 16. Place it at (20, 600 − 20 − 16) = (20, 564).

This kind of arithmetic is something you do constantly in game development. It becomes muscle memory.

The Workflow (copy this).

This is the standard draw loop pattern for a 2D game. Memorize it now; it doesn't change.
Clear the screen. Fill the entire framebuffer with your background color.
Draw background layers. If you have a background image or color gradient, draw it first. It will be under everything else.
Draw game objects in back to front order. Things further "behind" are drawn first; things in front are drawn last and appear on top. (In 2D, this is called the painter's algorithm, you paint the background first, then foreground objects on top, just like a real painter.)
Draw UI / HUD last. Health bars, score, menus, these always appear on top of the game world.
Present / flip the buffer. Tell the graphics system you're done for this frame and it should show the result.

Concretely in Python/Pygame pseudocode:

The order within step 3 matters. If the player should appear in front of the enemy, draw the enemy first. Whatever is drawn last appears on top.

Produce the Artifact.

This section walks you through the self check for this rung. After completing it, you can say you own Rung 3.

Part A: Coordinate Computation.

Setup: You have a 640 no 480 window. The origin is the top left corner. x increases to the right. y increases downward (y down).

You have a sprite that is 48 no 48 pixels. Its anchor point is the top left corner of the sprite.

Question 1: Where do you place the sprite to center it on screen?

Work:
Screen center: x = 640/2 = 320, y = 480/2 = 240
Sprite is 48 no 48; to center it, shift its top left corner left and up by half its size
x = 320 − 24 = 296
y = 240 − 24 = 216
Answer: (296, 216)

Verify: The sprite occupies columns 296, 343 and rows 216, 263. Center of that range: column (296+343)/2 = 319.5 ≈ 320. Row (216+263)/2 = 239.5 ≈ 240. Close enough (the half pixel is the classic even dimension centering issue).

Question 2: An enemy spawns 50 pixels from the right edge, 30 pixels from the top. The enemy sprite is 32 no 32. Where does the top left corner of the sprite go?

Work:
50 pixels from the right edge: x = 640 − 50 − 32 = 558
30 pixels from the top: y = 30
Answer: (558, 30)

Question 3: You're using a y up engine (like Unity 2D with default camera). The camera is centered on (0, 0) and shows a 10 unit tall, 16 unit wide region of the world. A sprite is at world position (3, −2). Is it in the upper or lower half of the screen?

Work:
y up means positive y goes up. y = −2 is below the origin.
The camera center is at y = 0. The lower half of the screen corresponds to negative y values.
Answer: Lower half of the screen.

This is the y up vs y down confusion in practice. In a y down framework, y = −2 would be above the center (partially off screen). Always know which convention you're in.

Part B: Why Clear?.

Write this out in your own words without looking at the lesson. Then compare.

"I clear the screen at the start of every frame because the framebuffer persists between frames. If I don't clear it, objects drawn last frame are still in the buffer, they just sit there. When I draw this frame's objects at their new positions, the old positions are still visible. The result is visual ghosting: every previous position of a moving object smears across the screen. Clearing overwrites every pixel with a fresh background color, guaranteeing a clean slate before I layer in the new frame's content."

If you can reproduce that reasoning without the notes, you have the concept.

Part C: Manual Draw Order Exercise.

You have these objects to draw in a single frame:
Sky background (full screen)
Mountains (back of scene)
Trees (middle of scene)
Player character (front of scene)
Score counter (UI)

Write them out in the order you'd draw them, and explain in one sentence why that order is correct.

Correct order: Sky becomes Mountains becomes Trees becomes Player becomes Score.

Reason: Each object is drawn on top of whatever was already in the buffer. Drawing back to front ensures foreground objects cover background objects, and UI covers everything.

Pitfalls.

1. Forgetting to clear the screen.
You see a smear of every position a moving object has ever occupied. The screen looks like a long exposure photograph of your game.

Fix: Add (or equivalent) as the very first line of your draw phase, before any other draw call.

2. Assuming y up when the framework uses y down (or vice versa).
Moving the player "up" makes them go down on screen. Enemies spawned "above" the player appear below. Everything is mirrored vertically.

Fix: Read your framework's documentation. Test immediately: draw a rectangle at (0, 0) and confirm it appears in the top left. Move it to (0, 100) and confirm it moves down. That tells you definitively which convention you're in.

3. Drawing in the wrong order (back objects appear in front).
A tree appears in front of the player. A UI element appears behind a game object.

Fix: Draw objects in strict back to front order. If you're pulling from a list, sort by a "depth" or "z" value before drawing.

4. Off by one at screen edges.
You place a 32px sprite at x = 800 expecting it to sit at the right edge of an 800px wide window. It's invisible, it starts just past the last pixel.

Fix: The rightmost visible x for a 32px sprite is (window width − sprite width) = 800 − 32 = 768. Think of it this way: the last visible pixel column is at index 799 (0 indexed). Your sprite's left edge must be at 800 − 32 = 768 so its right edge lands at 799.

5. Anchoring confusion, sprite appears offset from its intended position.
You place the player at (400, 300) to center them, but they appear with their top left corner at the center, not their center.

Fix: Know your anchor. If the API anchors to the top left (most 2D APIs do), subtract half the sprite dimensions to center it: draw at (400 − width/2, 300 − height/2). Some engines let you set the anchor to center; use that if available.

6. Integer vs. float position confusion.
You move a sprite by 0.5 pixels per frame and notice it doesn't move at all (because the position is stored as an integer and 0.5 rounds to 0).

Fix: Store positions in floating point variables. Convert to integers only at draw time. The common pattern: while x and y are floats.

7. Drawing UI below game objects.
Health bar appears behind the enemy. Score counter is hidden by a background tile.

Fix: Always draw UI last. No game world object should be drawn after UI elements, unless it's intentional (rare effect where an object appears to float above the UI).

Terms Used.
Coordinate system, A formal framework for describing positions using numbers. In 2D, two numbers (x, y) are used.
Origin, The reference point of a coordinate system, where x = 0 and y = 0. In most 2D game frameworks, the origin is the top left corner of the window.
x axis, The horizontal axis. Positive x goes right in virtually every 2D game system.
y axis, The vertical axis. Positive y goes up in y up conventions (math, Unity 3D, Godot 3D); positive y goes down in y down conventions (most 2D game frameworks, HTML Canvas, Pygame, SDL).
y up convention, Coordinate system where positive y points upward. Common in 3D engines and mathematics.
y down convention, Coordinate system where positive y points downward. Common in 2D game frameworks and display systems; inherited from how raster displays scan pixels.
Screen space, The coordinate system that maps directly to pixels on your actual window. (0, 0) is the top left corner, and the bottom right is (window width − 1, window height − 1).
World space, The coordinate system of the game world itself. May be larger or differently scaled than screen space. A camera or viewport maps world space to screen space.
Pixel, The smallest addressable unit of a display. In software, it is a color value stored in the framebuffer; on a physical screen, it is a tiny light emitting element.
Framebuffer, A region of memory containing one color value per pixel for the entire window. Drawing operations write into this buffer; displaying a frame reads from it and sends values to the display hardware.
Canvas, Term used in web development (HTML5 ) and some other systems for a drawable surface, functionally equivalent to a framebuffer for our purposes.
Clearing the screen, Overwriting every pixel in the framebuffer with a single background color at the start of each frame, to eliminate the previous frame's image before drawing the new one.
Drawing primitive, A basic geometric shape that a graphics system knows how to draw directly: rectangle, circle, line, point, image/sprite.
Sprite, A 2D image (typically a PNG or similar) used to represent a game object. Drawn at a position (x, y) which usually refers to its top left corner (or a configurable anchor point).
Anchor point / pivot, The point within a sprite that corresponds to its (x, y) position. Commonly the top left corner in basic 2D APIs, but can be set to center, bottom center, etc. depending on the engine.
Painter's algorithm, A back to front drawing order strategy: draw objects that are further "behind" first, then objects closer to the viewer on top. So named because painters traditionally work from background to foreground.
Double buffering, A technique using two framebuffers: one is displayed while the other is being drawn. When drawing is complete, the buffers are swapped. Prevents screen tearing.
Present / flip, The operation that signals the graphics system your frame is complete and it should show the buffer's contents on screen (swapping buffers if double buffering is in use).
Clipping, The process of not drawing pixels that fall outside the window boundary. If a sprite is half off screen, only the visible half is drawn.

Going Deeper.

Before You Move On.

Work through these exercises with actual code before climbing to Rung 4:
Draw four colored rectangles, one in each corner of your window. Use the coordinate math to compute exact positions. Run it. Adjust until each rectangle is flush with its corner.
Draw a rectangle at the center of the screen. Use the centering math from the artifact section. Confirm visually.
Comment out your clear call. Move the center rectangle to a new position by changing its x and y. Run the game and watch it ghost. Uncomment the clear call. Run again. The difference should be visceral, you'll never forget to clear after seeing the ghost trail.
Try a y axis experiment. Draw a rectangle at (100, 50). Then at (100, 150). Confirm that (100, 150) appears lower on screen (not higher). If it doesn't, you're in a y up framework and you need to adjust your mental model.
Layer three objects, a background rect, a "character" rect, and a "score" text or smaller rect, in the correct painter order. Then deliberately reverse the order and observe how the character disappears behind the background.

Optional Reading.

If you want to go deeper on display hardware and why the y down convention exists, search for "raster scan display history" or "CRT beam scanning." It's genuinely interesting context about how television technology shaped software conventions that persist to this day.

If you're working in a 3D engine's 2D mode (like Unity's 2D mode or Godot 2D), also look up your engine's documentation on the "Camera2D" or "2D camera" component. Understand how it maps world coordinates to screen coordinates, this becomes essential the moment you want the camera to follow your player.

The Bridge to Rung 4.

You now know where things live. You can put any object at any position on screen, you know what the numbers mean, and you understand why the draw loop starts with a clear.

But right now your objects just sit there. Nothing moves because nothing is responding to input. The coordinate system becomes genuinely exciting the moment you can reach in and push things around.

Rung 4, Reading the Player, is about exactly that. You'll learn how the game loop captures keyboard presses, mouse position, and gamepad state each frame, and how you translate those raw inputs into changes to your objects' (x, y) positions. The game loop you built in L02, the coordinates you own in L03, and the input you'll learn in L04 combine into a character you can actually move. That's the first moment a game feels alive.


Part 8. Reading The Player.

L04, Reading the Player: Input as State, Not Just Events.
Input is not a button click, it's a continuous conversation between the player's hands and your game loop. Understanding that conversation at the frame level is what separates games that feel crisp from games that feel mushy.

Tier: Novice Lesson handle: Distinguish 'key is held down' from 'key was just pressed this frame' and show, in pseudocode, how to make a character jump only on the press, not on every frame the key is held.

Intuition.

Think about a light switch versus a doorbell.

A doorbell is an event. You press it once, the bell rings once. You do not keep ringing as long as your finger stays on the button. The bell only cares about the moment of contact.

A light switch is state. You flip it up and the room stays lit the whole time the switch is in that position. The light does not care about the moment you flipped it, it cares about the current position of the switch.

Your keyboard and gamepad are, at the hardware level, closer to light switches than doorbells. A key is either physically down or it is not. That binary state is sampled over and over again by your operating system and, through it, your game engine. Every frame your game loop runs, it can ask: "Is this key currently down?"

Here is where beginners get into trouble. If you check "is the jump key currently down?" and then make the character jump when the answer is yes, your character will try to jump every single frame the key is held. At sixty frames per second, that is sixty jump attempts per second. The result is usually a character that either bobs uselessly in place, or rockets into the sky and keeps going, or behaves in some other completely unintended way.

What you actually want is to detect the leading edge of the key press, the single frame when the key transitions from up to down. That is the doorbell moment hidden inside the light switch hardware. Your job as a programmer is to manufacture that doorbell out of light switch readings.

This lesson teaches you how to do exactly that, and builds a vocabulary around it that will serve you for the rest of your game development life.

What's Actually Happening.

How Input Reaches Your Code.

Before we can talk about key states intelligently, we need a quick picture of the pipeline between the player's thumb and your update function.

When a player presses a key, the keyboard hardware sends a signal to the operating system. The OS converts that signal into a key event, typically a "key down" event with a code identifying which key was pressed, and places it in an event queue. Later, when the key is released, a corresponding "key up" event is queued.

Your application processes this queue. In a typical game loop the processing happens once per frame, usually at the very start of the frame before any game logic runs. The engine reads all pending OS events, updates its internal input state tables, and then makes that state available to your game code through whatever input API the engine exposes.

Two fundamentally different styles of input API have emerged over the decades.

Event driven input gives you callbacks or listeners that fire when something changes. You register a function to handle "key pressed" and your function is called automatically when a press happens. You register a function for "key released" and it fires on release. The appeal is that you never miss a fast tap, even if it happened between two frames, the event was queued and will be delivered. The downside is that it can be awkward to query the current state of a key in the middle of a complex game logic calculation.

Polled input gives you a snapshot of all device state right now. You ask "is the jump key down?" at any point in your code and get an immediate yes or no. This is extremely convenient for things like character movement, where you want to check state every frame anyway. The classic downside is that a very short tap, shorter than one frame, can theoretically be missed entirely, because by the time you poll the key it is already back up.

In practice, most modern game engines give you both: they consume OS events at the start of each frame to update a polled state table, and they also let you query derived state like "was this key just pressed this frame?" This hybrid approach is the sweet spot, and it is what we will focus on.

The Three Key States You Need.

No matter which engine or language you use, you will find yourself needing three distinct states for any given key or button:

Just Pressed (also called "pressed this frame" or "down this frame"): The key transitioned from up to down during the current frame. This is true for exactly one frame, the frame the transition happened.

Held (also called "is down" or "is pressed"): The key is currently in the down position. This is true for the entire duration the key is held, including the first frame. So "just pressed" is a subset of "held", if just pressed is true, held is also true, but not vice versa.

Just Released (also called "released this frame" or "up this frame"): The key transitioned from down to up during the current frame. Again, true for exactly one frame.

If you only had "held," you could derive the other two yourself with a tiny bit of bookkeeping. In fact, that is exactly what happens under the hood in most engines.

Deriving Edge States from Raw State.

Here is the canonical algorithm, expressed as simple pseudocode:

This is it. This is the whole secret. By comparing this frame's raw state to last frame's raw state, you can synthesize edge triggered signals out of level triggered hardware.

The terms "edge triggered" and "level triggered" come from digital electronics and signal processing. A level triggered signal is active whenever the signal is at a certain level (like "key is down"). An edge triggered signal fires only on the transition between levels (like "key went from up to down"). Your hardware gives you level. Your code synthesizes edge. That edge is what makes responsive, single shot game actions possible.

Polling vs. Event Driven: When Each Shines.

You now understand both styles. When do you reach for which?

Use polled state (held) for:
Continuous actions: walking left, accelerating, aiming, scrolling.
Anything where the player's intent is proportional to how long they hold.
Reading analog axes on a gamepad (which are inherently level based).

Use edge state (just pressed / just released) for:
Discrete actions: jumping, firing a single shot, opening a door, selecting a menu item.
Anything where one press should cause exactly one effect, regardless of how long the key is held.
Detecting the release of a key as a meaningful game event (think: hold to charge, release to fire).

Use event driven (callbacks/listeners) for:
Text input, you need every key event in order, including repeats.
Situations where you need to process input that could theoretically happen between frames (though this is rare in practice for most games).
Platform integrations: on screen keyboards, accessibility services, and OS level hotkeys are usually delivered as events.

In a platformer you will typically use both styles simultaneously: drives horizontal movement every frame, while triggers the jump physics exactly once per press.

Mapping Keys to Actions.

Hardcoding throughout your codebase is a rookie mistake that will haunt you when players ask for remappable controls. The standard fix is an action map (called "input actions" in Godot, "input bindings" in Unity's new Input System, "action mappings" in Unreal).

The idea: instead of asking "is space down?", you ask "is the 'jump' action active?" The engine (or your own code) handles the translation from physical key to logical action. This means:
Remapping requires changing one table, not a hundred if statements.
Supporting multiple input devices (keyboard, gamepad) is trivial, both can map to "jump."
Designing for accessibility (swapping WASD for arrow keys) becomes a config change, not a code change.

A minimal action map in pseudocode:

Your game logic then reads:

Clean, readable, remappable. This is the pattern you will see in virtually every professional game codebase.

A Word on Input Buffering.

There is one more concept worth introducing at this rung, even though you will not need to implement it in detail until later: input buffering.

Input buffering means storing a player's input for a brief window of time and acting on it as soon as the game is ready, even if the game was not ready at the exact moment of the press.

Here is the problem it solves: In a platformer, a player sees they are about to land and presses jump a split second before their character's feet touch the ground. Without buffering, the "just pressed" signal fires while the character is still airborne and unable to jump, so the signal is lost. By the time the character lands, no press is being registered, so the jump never happens. This feels terrible. Players will say the controls are "laggy" or "unresponsive" even though your polling and edge detection are working perfectly.

The fix is to remember the press for a short window, typically 100 to 200 milliseconds, and honor it as soon as the jump action becomes valid:

We are not implementing this fully right now, that is for a later rung, but planting the concept here is important because it explains why edge detection alone is sometimes not enough. Crisp controls require both correct edge detection and a thoughtful buffering strategy.

The Workflow (copy this).

This is your repeatable process for wiring up any new input driven action in a game.

1. Identify the action type.
Ask: is this a continuous action (held for duration) or a discrete action (one effect per press)? Jump, fire, interact, discrete. Move, aim, accelerate, continuous.

2. Give the action a name.
Add it to your action map with the default physical bindings. Don't hardcode the key in game logic.

3. Choose the right query.
For discrete actions.
For continuous actions.
For release events.

4. Place the check in update.
Input checks belong in your update/tick function, after input state has been refreshed for the current frame and before physics or rendering.

5. Drive exactly one effect per check.
A just pressed check should trigger exactly one effect. If you call inside the block, that function fires once per press, full stop.

6. Test by holding the key.
After implementing a discrete action, hold the key down for a full second. If the action fires continuously, your edge detection is broken. It must fire exactly once and then stop until you release and press again.

7. Test at low frame rates.
Artificially cap your frame rate or add a sleep in your loop, then press the key very briefly. If fast taps disappear, you may need input buffering (see Rung 7). But first, verify your just pressed detection is working at all.

Produce the Artifact.

Your lesson handle is: Distinguish 'key is held down' from 'key was just pressed this frame' and show, in pseudocode, how to make a character jump only on the press, not on every frame the key is held.

Here is how to produce it cleanly. Work through this yourself, write it out, do not just read it.

Step 1: State the distinction in one sentence each.

Write these down:
Key is held down: The key is currently in the physically depressed position. This condition is true for every frame the player keeps the key pressed, possibly hundreds of frames.
Key was just pressed this frame: The key transitioned from up to down during this specific frame. This condition is true for exactly one frame per press, regardless of how long the player holds the key.

Step 2: Write the broken version first.

This is the version that breaks. Write it, understand why it is wrong:

Why is this broken? Because is true for every frame the spacebar is physically down. If your jump function applies an upward velocity impulse, the character gets that impulse sixty times a second and flies off the screen. Even if your jump function is smarter and checks whether the character is grounded, you are wasting time calling it every frame and you will get strange behavior when it does decide to accept the jump.

Step 3: Write the fixed version.

Now is called exactly once, the frame the player presses space. Even if the player holds space for five seconds (300 frames at 60fps), just pressed space is only true on frame one of that hold. The jump happens once.

Step 4: Explain the mechanism.

Be ready to explain why this works: just pressed space is computed by comparing this frame's raw state to last frame's raw state. It is only true when last frame was false AND this frame is true, that is, precisely the frame of the downward transition. Every subsequent frame the key remains held, previous space is also true, so the term is false, and just pressed space stays false.

This is the complete artifact. If you can write that pseudocode from memory and explain the mechanism in plain English, you own Rung 4.

Pitfalls.

1. Checking just pressed before the input state is refreshed.
If you call refresh input halfway through your game logic, or forget to call it at all, just pressed will be stale. You may see inputs that trigger twice, or inputs that never trigger.

Fix: Always refresh input state at the very top of your frame, before any game logic, every frame, no exceptions. Treat it like the heartbeat of the frame.

2. Using held for discrete actions.
This is the central mistake this lesson exists to prevent. Using makes your character attempt to jump every single frame the key is held.

Fix: Ask yourself: "Should this action happen once per press, or continuously?" If once per press, use just pressed. If continuously, use held.

3. Reading input state outside of update.
Some engines let you query input state anywhere, even in draw or in physics callbacks. Resist this. Input state should be read in one place, your main update, and the results should be acted on or stored there.

Fix: Read input in update. If another system (say, a physics callback) needs to know whether jump was pressed, pass that information as a parameter or store it in a well named variable that your game state structure owns.

4. Forgetting that just pressed and just released are always false on the same frame.
They represent opposite transitions. A key cannot go from up to down AND from down to up in the same frame (assuming you poll once per frame). Checking both on the same frame is always wasted work.

Fix: Use just pressed for action start, just released for action end. They are complementary, not simultaneous.

5. Not testing with held keys.
Developers often test by tapping keys quickly during development. The bug where a discrete action fires every frame is not immediately obvious when you are tapping.

Fix: After implementing any discrete action, hold the key down for three seconds and watch the result. If anything fires more than once, your edge detection is wrong.

6. Hardcoding physical key names throughout game logic.
Writing in fifty different places means rebinding jump requires finding and changing all fifty.

Fix: Use an action map from day one. Even a simple dictionary mapping action names to key codes is infinitely better than scattered literal key names.

7. Assuming just pressed will catch very fast taps.
If a player taps a key faster than one frame (under 16ms at 60fps), and you only poll once per frame, you might poll while the key is already back up. The tap registers as neither pressed nor released, it disappears.

Fix: For now, be aware of the limitation. Fast tap scenarios are rare in most games. When they matter (fighting games, rhythm games), the solution is input buffering, covered at a later rung.

Terms Used.
Input device: Any hardware the player uses to communicate intent to the game, keyboard, mouse, gamepad, touchscreen, or motion controller.
Polling: Actively checking the current state of a device at a point in time, rather than waiting for the device to notify you. Your code asks "what is the state right now?"
Event driven input: A model where the OS or engine notifies your code when input changes occur, via callbacks or an event queue. Your code reacts rather than polls.
Key state: The current physical condition of a key or button, either down (pressed) or up (released).
Just Pressed (edge, pressed this frame): A derived boolean that is true only on the single frame when a key transitions from up to down.
Held (is down, level state): A boolean that is true for every frame a key is in the physically down position.
Just Released (released this frame): A derived boolean that is true only on the single frame when a key transitions from down to up.
Level triggered: A signal or condition that is active based on the current level (state) of the input, like "key is down."
Edge triggered: A signal or condition that fires only on a transition between levels, like "key just went down." Edges are derived by comparing consecutive level readings.
Frame: A single cycle of the game loop, one update plus one render. At 60fps, a frame lasts approximately 16.6 milliseconds.
Action map (input bindings, action mapping): A data structure that translates physical device inputs (keys, buttons) into named logical actions ("jump", "fire"). Enables remapping without code changes.
Input buffering: Storing a player's input for a short time window so it can be honored slightly after it is received, improving perceived responsiveness on actions that have prerequisites (like landing before a jump).
Raw state: The direct, unprocessed polling result from hardware, simply "is this key physically down right now?"
Derived state: Computed boolean values (just pressed, just released) calculated by comparing raw state across consecutive frames.
Input queue: An OS level buffer holding key down and key up events waiting to be read by the application.

Going Deeper.

Before moving to Rung 5, practice these:

Exercise 1: Implement edge detection from scratch.
Without using any engine convenience functions for just pressed, write a small input module that stores last frame state and computes just pressed, held, and just released for at least four keys. Test it with a simple print statement: print "JUMP" once when space is pressed, print "LANDED" once when it is released, and print "MOVING" every frame the right arrow is held.

Exercise 2: Build a minimal action map.
Extend your input module to support an action map with three actions: jump, move left, move right. Bind jump to both Space and an imaginary "gamepad A." Verify that your game logic only asks and never mentions "space" directly.

Exercise 3: Distinguish the two bugs.
Write two versions of a "shoot" mechanic. In version one, use held, watch the bullets stream out. In version two, use just pressed, watch exactly one bullet fire per press. Stare at the difference. You want to see that difference viscerally before it is burned into memory.

Exercise 4: Experiment with release events.
Make a simple "charge shot" mechanic: when you hold the fire key, increment a charge variable each frame. When you release the fire key, fire a shot whose power equals charge. This forces you to use both held (for charging) and just released (for firing). You will need both in most real games.

Read or explore:
Your engine's official documentation on input handling. Every major engine (Unity, Godot, Unreal, pygame, Love2D) has a page explaining its input model. Read how your engine implements just pressed, the names vary but the concept is identical everywhere.
If you want to go deeper on the electronics intuition: look up "debouncing" in electronics tutorials. Real hardware keys bounce electrically when pressed; game engines and OS drivers handle this invisibly, but understanding it deepens your respect for the pipeline.

Before you move on, you should be able to:
Explain in one breath why held causes continuous triggering and just pressed does not.
Write the four lines of pseudocode that derive just pressed from two frames of raw state.
Describe what an action map is and why it matters.
Name a situation where you would use held and a situation where you would use just pressed.

Rung 5 is where things start to move, literally. Once your character responds correctly to player input, you immediately encounter a new problem: your game runs at different speeds on different machines. A character that moves ten pixels per frame on your laptop moves five pixels per frame on a slow machine and twenty on a fast one. The fix is delta time, scaling all time dependent quantities by how long the last frame actually took. It is the bridge from "input that fires correctly" to "movement that feels the same everywhere," and it is what Rung 5 is built around.


Part 9. Delta Time.

L05, Delta Time: Making Your Game Run the Same on Every Machine.
The silent speed multiplier: Every frame rate difference invisibly scales your game's speed unless you multiply movement by delta time.

Tier: Intermediate Lesson handle: Take a 'move 5 pixels per frame' object and rewrite it to use delta time so it travels at the same real world speed at 30 FPS and at 144 FPS.

Intuition.

Picture a road trip where the rule is: every time you stop at a red light, you drive exactly five car lengths when it turns green, then stop and wait for the next one. You will cover very different distances per hour depending on how often the lights cycle. If the lights in one city cycle every two seconds and the lights in the next city cycle every six seconds, driving through the first city is three times faster, even though you always move exactly five lengths per green.

Your game loop is the traffic light. Each frame is one green light. If your object moves five pixels per frame, it moves very different amounts per real world second depending on how fast the loop runs. On a sluggish laptop running at 30 FPS it might travel 150 pixels per second. On a gaming rig running at 144 FPS it travels 720 pixels per second, nearly five times as fast. Same code. Completely different gameplay.

Delta time (almost always abbreviated dt) is the length of the road between traffic lights. Instead of measuring movement in "pixels per green light," you measure it in "pixels per second" and then multiply by however many seconds the last green light lasted. Whether the lights cycle slowly or quickly, you end up covering the same real world distance.

That is it. That is the whole idea. Everything else in this lesson is the engineering that makes the idea reliable.

What's Actually Happening.

The game loop and real clocks.

Recall from L01 (The Loop) that your game loop looks roughly like this:

The loop runs as fast as the hardware allows, or as fast as you allow it to, if you cap the frame rate. Each time through the loop is one frame. The critical question is: how long did that frame take in real, wall clock time?

To answer that question, you ask the operating system for the current timestamp at the top of the loop, store it, and then at the top of the next iteration you ask again. The difference between those two timestamps is delta time.

In Unity, Time.deltaTime is this value, pre computed for you. In Godot, and receive it as a parameter. In pygame you can get it from which returns milliseconds and you divide by 1000 to get seconds. In a hand rolled loop with JavaScript you typically use and compute the difference yourself. The specifics differ, but the concept is identical everywhere: someone is measuring elapsed wall clock seconds between frames, and you need to use that number when you move things.

What "dt" is in practice.

At a steady 60 FPS, each frame takes approximately 16.67 milliseconds, so dt ≈ 0.01667 seconds.
At 30 FPS, dt ≈ 0.03333 seconds.
At 144 FPS, dt ≈ 0.00694 seconds.

These numbers feel tiny, but that's fine, you compensate by expressing your speeds in large units (pixels per second, meters per second) rather than small ones.

Units: pixels per frame vs. pixels per second.

This is the core shift in thinking that delta time requires.

When you write, you are saying "move five pixels per frame." The unit is pixels per frame (px/frame). This unit is broken because "frame" is not a fixed duration, it depends on hardware, OS scheduler jitter, and whether your game is CPU bound or GPU bound at that moment.

When you write where, you are saying "move at 150 pixels per second, scaled by however many seconds just passed." The unit is pixels per second (px/s). This unit is fixed in real time. A second is always a second.

Let's verify the arithmetic:
At 30 FPS, so per frame.
At 60 FPS, so per frame.
At 144 FPS, so per frame.

In every case the object moves exactly 150 pixels per second of real time. The per frame displacement is different, but the real world speed is identical. That is frame rate independence.

Why frame rates differ between players.

You might think: "I will just cap my game to 60 FPS and everyone will be equal." This helps, but it does not fully solve the problem:
Hardware diversity. A player on a low end laptop may struggle to hit 60 FPS and run at 40 or 45 FPS. If you cap at 60 and their machine only reaches 45, they get a different game speed without delta time.
VSync and display refresh rates. 60 Hz, 75 Hz, 120 Hz, 144 Hz, 165 Hz, 240 Hz monitors all exist. Without a frame cap, a game will simply render as fast as the GPU can, which varies wildly.
Frame time variance within a session. Even if your average is 60 FPS, individual frames vary: a frame that triggers garbage collection, or loads a new audio asset, or encounters a CPU spike from an OS background task, might take 40ms instead of 16ms. If you are moving objects by a fixed number of pixels per frame, that spike causes a visible lurch or teleport. With delta time, the object just moves a larger step that frame, which is correct, because more time actually passed.
Development vs. production. You often develop on a powerful machine. Your players are on machines ranging from low end to high end. Without delta time, the game you ship is literally a different speed for different players.

The variable timestep.

Using delta time as described above is called a variable timestep approach: the step size changes each frame based on how long that frame took. This is the simplest approach and it works well for most games.

Its limitation is that physics behavior can vary slightly at different frame rates, not due to visual speed but due to numerical integration errors. At very low frame rates, large dt values can cause a physics body to "tunnel" through a thin wall, or a spring simulation to become unstable. That is why some games use a fixed timestep for physics (which you will study in L06). For now, variable timestep is the right mental model to lock in.

Measuring elapsed time in practice.

Most engines expose a high resolution timer. In pseudocode:

Important properties of a good timer for games:
Monotonic: it never goes backwards. System clocks can jump (NTP adjustments, daylight savings). A monotonic clock is guaranteed to only increase.
High resolution: resolution of at least one microsecond. Millisecond resolution introduces 1ms of quantization noise into every dt measurement.
Steady: it does not drift relative to real time over short intervals.

In C++, fits all three. In Python, is suitable. In JavaScript, is adequate. Your engine almost certainly wraps one of these for you.

Large dt spikes and why they matter.

Imagine the player alt tabs out of your game for five seconds, then comes back. When the loop resumes, dt might be 5.0 seconds. If your object moves at 150 px/s, it would teleport pixels in one step, crashing through walls, skipping cutscenes, or breaking physics.

This is called a dt spike or large timestep. The standard fix is to clamp dt to a maximum value before using it:

This means that if the game hiccups for half a second, it simulates at most 100ms of movement, the game "slows down" during the spike rather than teleporting everything. Choosing the right clamp value is a judgment call: 100ms (10 FPS equivalent) is a common and reasonable default. For physics heavy games you might clamp lower, at 50ms or even 33ms.

Why hardcoded per frame speeds break in specific ways.

It is worth naming the exact failure modes so you recognize them in the wild:
Speed scales with frame rate. A player on a 144 Hz monitor is faster than one on a 60 Hz monitor. This is a competitive fairness problem in multiplayer and a difficulty problem in single player.
Animations decouple from physics. If your animation system uses delta time but your movement code does not, the character's legs animate at the correct real world speed while the character body races ahead or lags behind.
Gameplay breaks on fast machines. A platformer designed at 60 FPS might be unwinnable at 144 FPS because jumps complete before the player can react, or enemies move too fast to dodge.
Gameplay breaks on slow machines. The same game at 20 FPS might be trivially easy because everything moves so slowly that precise timing becomes irrelevant.
Recording and replay systems fail. If you record input for a replay and replay it, the replay runs at a different speed than the recording unless all logic is properly frame rate independent.

The Workflow (copy this).

This is the procedure you will repeat every time you write movement, animation, physics, or timer code.
Identify all per frame quantities. Search your update code for any number that is added, subtracted, or multiplied every frame without being multiplied by dt. These are your suspects.
Convert units from px/frame to px/second. Ask: "If this game runs at 60 FPS, how many pixels per second does this represent?" Multiply the per frame value by 60 to get the per second value. For example, at 60 FPS is.
Store the per second value as a named constant or variable. Give it a meaningful name. Named speeds are readable and tunable. Magic numbers embedded in arithmetic are neither.
Multiply by dt at the point of application. Change to. Only dt, nothing else, is multiplied in. Do not multiply dt by a conversion factor; your speed is already in px/s.
Clamp dt before your update function uses it. At the top of the loop, after computing raw dt, apply. A clamp of 0.1 seconds is a safe starting point.
Verify with a frame rate test. Run your game locked to 30 FPS (most engines have a way to force this). Measure how far your object travels in one second. Run it at 144 FPS and measure again. The distance should be the same within a small rounding margin. If it is not, you missed a per frame term somewhere.
Apply the same treatment to timers, cooldowns, and animations. These are often forgotten. A cooldown that counts down per frame needs to become. A timer that tracks "frames since last shot" should track "seconds since last shot" instead.

Produce the Artifact.

Your job: take an object that moves five pixels per frame and rewrite it to use delta time so that it travels the same real world speed at both 30 FPS and 144 FPS.

Step 1: Start with the broken version.

At 30 FPS, this player moves pixels per second.
At 144 FPS, this player moves pixels per second.
Different machines. Different games. Broken.

Step 2: Decide the intended real world speed.

The player was moving at 5 px/frame. What was the intended frame rate when you wrote that? If it was 30 FPS, the intended speed is. If it was 60 FPS, it is. You get to decide what feels right. Let's say the original intent was 30 FPS, so the target speed is 150 px/s.

Step 3: Rewrite with delta time.

Step 4: Verify with math.

At 30 FPS:
per frame
Over one second: yes

At 144 FPS:
per frame
Over one second: yes

The per frame displacement is very different (5.0 vs 1.04), but the real world speed is the same.

Step 5: Add dt clamping in the loop.

Step 6: Self check.

To confirm you have it right, print player.x at the end of each second for a few seconds. At both 30 FPS and 144 FPS you should see it increase by approximately 150 pixels each second. Minor floating point variation is expected and fine.

You have produced the artifact when you can explain, in your own words, why the per frame displacement is different at different frame rates but the per second displacement is the same, and when your code actually demonstrates this numerically.

Pitfalls.

1. Multiplying dt more than once.
You compute and then later in the same frame write. You have now multiplied by dt twice, the object's movement will be virtually zero at normal frame rates and will scale with dt squared.
Fix: Multiply by dt exactly once, at the final step where you apply the displacement to the position.

2. Forgetting non movement quantities.
You fix player movement but leave a that runs every frame. At 144 FPS the cooldown ticks down 144 times per second instead of the intended 30 or 60 times, the player can fire much faster than intended.
Fix: Audit every value that changes inside update. If it changes per frame and represents a real world duration or rate, it needs.

3. Using dt in integer arithmetic.
throws away the fractional part each frame. At 144 FPS, truncated to. Over one second: instead of 150. The error is small but accumulates.
Fix: Keep positions as floats. Round or truncate only when you convert to screen coordinates for rendering, not during physics.

4. Not clamping dt.
The first time your game window loses focus, or a garbage collection pause hits, or a shader compiles, dt spikes to 0.5 seconds and your player teleports 75 pixels off screen.
Fix: Always clamp before passing it into any update function.

5. Clamping dt too aggressively.
You clamp at 16ms (one 60 FPS frame). A player on a 30 FPS machine now gets half the expected simulation time per frame. The game runs in slow motion at anything below 60 FPS.
Fix: Clamp at a value that covers realistic worst case hiccups, 50ms to 100ms is reasonable for most games. Your clamp is a protection against absurd spikes, not a minimum frame rate guarantee.

6. Confusing dt in seconds vs. dt in milliseconds.
You store dt as milliseconds (e.g., ) and then use to compensate. This works arithmetically but is confusing, and any collaborator (or future you) will mix up the units. Some engines return dt in milliseconds; always check and convert.
Fix: Standardize on seconds throughout. Divide by 1000 at the point of measurement if your source is milliseconds. All speed constants are then in natural per second units.

7. Using dt for rendering interpolation instead of update.
Delta time is an input to your simulation, not to your renderer. Rendering should just draw the current state. If you multiply rendering parameters by dt you will get scaling artefacts.
Fix: Pass dt to update, never to render.

8. Assuming dt is perfectly constant even with a frame cap.
A frame cap (vsync at 60 Hz) produces dt values very close to 16.67ms but not exactly. OS scheduling jitter means you will see values like 15.9ms, 17.2ms, 16.5ms. Code that assumes a perfectly constant dt, such as hard coded physics integration with a specific step size, will accumulate error over time.
Fix: Use the measured dt every frame, even with a frame cap. The tiny variation is correct. (This is the motivation for L06.)

Terms Used.
Delta time (dt): The elapsed wall clock time between the start of the previous frame and the start of the current frame, measured in seconds (or occasionally milliseconds). The name comes from the mathematical convention of using the Greek letter delta (Δ) to mean "change in."
Frame rate independence: The property of code whose real world behavior (speed, duration, rate) does not change when the frame rate changes. Achieved by multiplying all per frame quantities by dt.
Frame rate (FPS, frames per second): How many times the game loop completes per second. Not fixed; varies by hardware, load, and settings.
Frame time: The reciprocal of frame rate. At 60 FPS, frame time is approximately 16.67ms. Delta time is the measured frame time for the frame that just completed.
Variable timestep: A loop architecture where the simulation advances by the actual elapsed real time each frame, as measured by dt. Simple and common; has known limitations at very low frame rates.
Fixed timestep: A loop architecture where the simulation advances in discrete, equal sized steps regardless of how much real time has passed. More numerically stable for physics; covered in L06.
Pixels per frame (px/frame): A unit of speed tied to frame rate. Breaks when frame rate varies. Avoid.
Pixels per second (px/s): A unit of speed tied to real time. Frame rate independent when combined with dt. Prefer this.
dt spike: A single frame with an unusually large delta time, caused by an OS interruption, a garbage collection pause, a shader compilation, a disk stall, or similar. Without clamping, spikes cause objects to jump large distances in one step.
Clamping dt: Applying a maximum value to dt before using it, e.g. Prevents absurdly large steps during spikes by accepting that those frames simulate less than the full elapsed time.
Monotonic clock: A time source that is guaranteed to always increase, never jump backward, and not be affected by external clock adjustments (like NTP sync or daylight savings changes). Required for reliable dt measurement.
Numerical integration: The process of approximating a continuous physics simulation by summing discrete steps. Delta time is the step size. Larger steps are less accurate. This is why fixed timesteps are preferred for physics.
Frame cap: An artificial upper limit on frame rate, often matching the display's refresh rate (vsync). Reduces dt variance but does not eliminate it; measured dt is still needed.

Going Deeper.

Before you move on, practice these.

Exercise 1, Audit an existing project. Open any small game or prototype you have written. Search for every numeric literal or constant that is added to a position, velocity, or timer inside an update function. For each one, verify it is being multiplied by dt. Fix every one that is not.

Exercise 2, Intentional frame rate comparison. Write a tiny program that moves a rectangle across the screen and prints its x coordinate once per second. Run it locked to 30 FPS, then to 120 FPS, and compare the per second travel. Without dt, the numbers will differ. With dt, they should match.

Exercise 3, Spike simulation. In your test program, artificially inject a large dt (say, 0.5 seconds) every 3 seconds and observe how the object behaves. Then add a clamp and observe the difference. This builds intuition for why clamping is not optional.

Exercise 4, Time based events. Implement a bullet that fires every 2 seconds. Do it by tracking elapsed seconds  rather than counting frames. Confirm it fires at the correct real world interval at different frame rates.

Exercise 5, Mixed engine research. Look up how your preferred engine exposes delta time: is it in seconds or milliseconds? Is it already clamped? Does the engine expose separate dt values for physics and rendering? Knowing this prevents unit bugs in real projects.

A note on when delta time is not enough.

You have now made your game frame rate independent in the simple, practical sense. For most 2D games, platformers, shooters, puzzles, RPGs, variable timestep with a clamped dt is all you need. Your movement will be smooth and consistent across hardware.

But consider a billiards simulation, or a game where precise collision detection matters at high speeds, or a multiplayer game where two machines must stay perfectly in sync. In those cases, the fact that your dt is slightly different every frame means the simulation accumulates tiny differences. At high speeds, those differences can cause a ball to pass through a wall that it should have hit. In multiplayer, two clients drift apart over time.

This is the problem that the fixed timestep (sometimes called "fix your timestep") solves. Instead of stepping the simulation by however much real time just passed, you step it in small, fixed increments, say, 16ms exactly, running multiple sub steps in a single frame if needed to "catch up" to real time. This gives you the numerical stability of a predictable step size while still advancing at the correct real world rate.

L06, Fix Your Timestep, breaks down exactly how this works, when you need it, and how to implement the accumulator pattern that separates your render rate from your physics rate. The foundation you have built here, thinking in pixels per second, clamping spikes, passing dt into updates, is precisely what L06 builds on. See you there.

L04 gave you input. L05 gave your input the right units. L06 will give your simulation the right rhythm.


Part 10. Fix Your Timestep.

L06, Fix Your Timestep: Fixed Updates, Accumulators, and Interpolation.
The clock and the canvas should never share a heartbeat: decouple how fast you simulate the world from how fast you paint it.

Tier: Intermediate Lesson handle: Write pseudocode for a fixed timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render time interpolation is for.

Intuition.

Imagine you are a chef running a soup kitchen. Every day at noon, without fail, you serve 500 bowls of soup. That is your fixed commitment, it does not matter whether it rained last night or the delivery truck was late this morning. The soup goes out at noon.

Now imagine a completely separate person: the dishwasher. She washes dishes as fast as she can. Some afternoons she finishes 300 loads; some slow afternoons, only 80. Her speed fluctuates with the day. But crucially, the dishwasher's pace has no effect on whether the soup goes out at noon. The two operations are independent.

That is what a fixed timestep game loop does. Your physics simulation, your AI logic, your collision detection, these are the soup. They run at a fixed, metronomic rate, every 16.67 ms, every 20 ms, whatever you choose. Your renderer, the dishwasher, runs as fast as the hardware allows, painting frames whenever it gets a chance.

In L05 you learned to multiply every movement by delta time so the game runs at the same apparent speed on slow and fast machines. That was a big improvement over the naive "move ten pixels per frame" loop you started with. But delta time alone has a subtle problem: if a frame takes 50 ms instead of 16 ms, you multiply all your physics by a large number. Floating point arithmetic compounds over large multipliers in ways that can make your simulation drift, jitter, or even blow up. Physics engines especially hate this, a collision solver that was tuned with steps of 16 ms can behave completely differently when handed a single step of 200 ms.

The fix is to stop feeding physics arbitrary sized bites. Give it fixed bites, always the same size, and manage the leftovers yourself. That management is the accumulator pattern.

What's Actually Happening.

The Core Problem with Variable Steps.

Let us be concrete. You have a bouncing ball governed by a velocity and a gravity constant. Each frame you do:

On a 60 Hz monitor, dt is around 0.0167 seconds. On a frame that hitches to 100 ms, dt is 0.1 seconds. The ball gets a single enormous kick instead of six small, measured ones. The result might be a slightly different bounce height, a tunneled collision, or, in extreme cases, an object that shoots through a wall because it teleported past it in one giant step.

Determinism is also destroyed. Two clients running the same simulation but at different frame rates will diverge. Replays break. Peer to peer multiplayer becomes a nightmare.

The Accumulator Pattern.

The insight is simple: time accumulates. You have a bucket labeled "unprocessed time." Every frame, you pour the real elapsed wall clock time into the bucket. Then you drain the bucket in fixed size gulps, running one simulation step per gulp, until there is less than one full gulp left.

Here is the logic step by step:
At the start of every frame, measure how much wall clock time has passed since the last frame. Call this frame time.
Add frame time to a running total called accumulator.
While, run one simulation step with fixed dt, then subtract fixed dt from the accumulator.
Now render, passing the renderer the current state plus however much leftover time is sitting in the accumulator.

The simulation only ever sees fixed dt. It does not know or care what the monitor is doing. If the machine is fast and frames take 8 ms, the accumulator often will not even have enough for one step, the simulation runs every other frame. If the machine is slow and frames take 50 ms, the simulation might run three steps in a single frame to catch up. Either way, the physics receives identical inputs every time.

Why Physics Prefers Fixed Steps.

Numerical integration methods, Euler, Verlet, Runge Kutta, are all derived under the assumption of a consistent step size. When you tune spring stiffness, restitution coefficients, or constraint solvers, you are implicitly tuning them against a specific dt. Change dt and the tuned constants no longer produce the same behavior. Fixed timestep means "my physics is always solved at the same step size I tuned it for."

There is also the collision detection story. Continuous collision detection (CCD) is expensive, so most games use discrete checks at each step. Smaller, consistent steps mean less distance traveled per step, which means fewer tunneling events. A fixed step of 20 ms gives you a ceiling on how far any object can travel before you check again.

The Spiral of Death.

The accumulator pattern has one deadly failure mode: if a single frame takes longer than fixed dt, the simulation must run multiple steps to catch up. Each of those steps might themselves be expensive. If the machine is consistently too slow to run even one step in real time, the accumulator grows without bound, the game falls further and further behind, running more and more simulation steps per frame, making each frame slower, growing the deficit further. This is the spiral of death.

The fix is a cap on frame time. If the raw elapsed time exceeds some threshold, say 250 ms, you clamp it to that threshold. The game will appear to slow down or "pause" briefly during a hitch, but it will not death spiral. Choosing the cap is a judgment call: 250 ms is a common choice, roughly four frames at 15 fps.

This is a pragmatic lie: you are telling the simulation "at most this much time has passed," even when the real world disagrees. For most games this is the right tradeoff. A brief subjective pause is far better than a runaway simulation that makes the game unresponsive.

Interpolation at Render Time.

Here is the subtle part that trips most people up.

After the accumulator loop drains as many full steps as it can, there is a remainder, some fractional time between 0 and fixed dt, still sitting in the accumulator. The renderer is about to paint a frame, but the simulation state it has is from the last completed step, not from the current wall clock moment.

On a 60 Hz monitor with a fixed step of 20 ms (50 Hz), the simulation is slightly behind reality at render time, by exactly that remainder. If you just paint the last simulation state, objects will appear to stutter: they jump in discrete 20 ms hops instead of moving smoothly.

The solution is linear interpolation between the previous simulation state and the current simulation state, using the remainder as the blend factor:

You are asking: "If the simulation were partway through its next step, where would this object be?" The answer is an interpolated position that lives between two known good simulation states. The renderer paints this interpolated position, and the result looks perfectly smooth even though the simulation is ticking slower than the screen.

This is not prediction, you are not guessing where the object will go. You are smoothing between two states you have already computed. It is retrospective blending.

For this to work you must keep two copies of simulation state: previous (the state before the last step) and current (the state after the last step). At the start of each simulation step, copy current into previous.

A Note on Extrapolation vs Interpolation.

Some implementations use extrapolation instead: they predict forward from the current state using the current velocity. Extrapolation is simpler to implement (you only need one copy of state), but it introduces a one step visual artifact when a collision happens, the object briefly appears at a predicted position that never actually existed, then snaps back. Interpolation is always correct; extrapolation is an approximation. For anything that moves predictably and smoothly, extrapolation can look fine. For physics with sudden velocity changes, stick to interpolation.

Fixed Timestep in Real Engines.

Unity uses FixedUpdate for physics. It runs on a configurable (default 0.02 seconds, i.e. 50 Hz), driven by exactly this accumulator pattern internally. Update runs once per rendered frame and receives variable delta time. The Unity physics engine (PhysX) only ever sees the fixed step. Interpolation is handled per rigidbody via the Rigidbody.interpolation setting, which Unity applies automatically based on the previous and current physics transforms.

Godot separates (fixed rate, default 60 Hz) from (every render frame). The engine runs the accumulator internally. Godot 4 introduced physics interpolation as a project setting that handles the lerp automatically.

Unreal Engine has a fixed tick option per actor and subsystem, though by default actors tick at variable rate. Physics is handled by Chaos (Unreal 5+) with its own sub stepping configuration.

The pattern is engine agnostic. Whether you implement it yourself in a custom engine or configure it in an existing one, the logic is the same.

The Workflow (copy this).

Follow these steps when implementing a fixed timestep loop from scratch, or when auditing an existing loop:
Choose your fixed step. Common values: 50 Hz (20 ms), 60 Hz (16.67 ms), 120 Hz (8.33 ms). Match it to the physics tuning requirements, not the monitor refresh rate. Physics at 50 Hz is usually indistinguishable from 60 Hz visually once interpolation is applied.
Declare your state variables. You need: accumulator (starts at 0), previous state and current state (both initialized to starting world state), and a last time timestamp.
At the top of each frame, measure. Update.
Cap frame time to prevent spiral of death.
Add to accumulator.
Drain the accumulator in a while loop:
Compute interpolation factor.
Render using interpolated state.
Test deliberately. Cap your frame rate artificially to 15 fps and verify the game still plays correctly (slow, but not broken). Then uncap and verify it plays identically at 200 fps. The simulation outcome should be the same on both.
Audit what lives in which loop. Physics, AI decisions, networking sends, and gameplay state mutations belong in the fixed step loop. Animations, particle effects, audio volume, and UI updates can often live in the render loop with variable delta time, or be interpolated like physics.

Produce the Artifact.

The lesson handle asks you to write pseudocode for a fixed timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render time interpolation is for.

Here is how to produce it. Write this out, in a notebook, a comment block, a whiteboard, anywhere, without looking back at this lesson:

Now write your explanation of the interpolation in your own words. A good answer covers three points:
Why it exists: after the while loop, there is leftover time in the accumulator. The simulation has not stepped forward to cover that time yet. If you render the raw current state, objects will appear to stutter because they only jump forward in discrete simulation steps.
What it does: it blends between the state before the last step (previous state) and the state after the last step (current state) using the leftover fraction of fixed dt as the blend weight. The result is a position that appears to be partway through what would be the next step.
What it is not: it is not predicting the future. Both previous state and current state are already computed, deterministic simulation states. The lerp is purely a visual smoothing operation. The simulation itself is unaffected.

If you can write those three points clearly without notes, you own this concept.

Pitfalls.

1. Putting gameplay logic in the render path.
It is tempting to write inside the render loop, outside the fixed step while loop. This means input gets applied at variable rates, making the game behave differently at different frame rates.
Fix: Collect input before the while loop (poll once per real frame), then consume it inside update. Input state is read once, simulation applies it at the fixed rate.

2. Forgetting to save previous state before simulating.
If you overwrite current state without first copying it to previous state, your lerp has nothing valid to blend from. The result is visual snapping or garbage interpolated positions.
Fix: The first line inside the while loop, always, is.

3. Interpolating state that should not be interpolated.
Health bars, score displays, ammo counts, these are discrete values that should snap, not smoothly float between integer values. Lerping score from 99 to 100 over 16 ms looks wrong.
Fix: Only interpolate continuous spatial quantities: positions, orientations, velocities if needed for visual effects. Discrete game state always displays as current state.

4. Choosing too small a fixed step without profiling.
If FIXED DT is 2 ms and frames take 16 ms, you run eight simulation steps per frame. If each step is expensive, you have multiplied your simulation cost by eight. The spiral of death is harder to trigger with the cap, but you can still chronically overspend on simulation time.
Fix: Profile your simulation step time. A fixed step of 16, 20 ms is usually sufficient for most games. Only go higher if you specifically need it (fast projectile collision, high fidelity ragdolls).

5. Not capping frame time.
Without the cap, a single 2 second hitch (alt tab, OS swapping, disk stall) will cause the accumulator to try to run 120 simulation steps in a row on the next frame, potentially crashing, corrupting state, or hanging for several seconds.
Fix: Always apply before adding to the accumulator.

6. Rendering with current state directly instead of the blended state.
This is the most common "works but looks slightly wrong" mistake. The game appears to stutter subtly, especially noticeable with slow moving objects on high refresh monitors.
Fix: Always compute alpha and always render the interpolated state. Even at 60 Hz simulation / 60 Hz monitor, the accumulator rarely lands exactly at zero, so there is almost always a nonzero alpha.

7. Accumulating time before input collection.
Some loop structures poll input after the accumulator drain, meaning the input that arrives at time T is not processed until T + fixed dt at earliest, adding inconsistent latency.
Fix: Poll input at the very top of the frame, before measuring frame time or modifying the accumulator, so it is available the moment the next simulation step begins.

Terms Used.
Fixed timestep, A simulation step duration that never changes. Physics and game logic always advance by exactly this amount, regardless of frame rate.
Accumulator, A running total of wall clock time not yet consumed by simulation steps. Filled by real elapsed time, drained by fixed size simulation steps.
frame time, The real elapsed wall clock time between the start of the previous frame and the start of the current frame. Measured once per rendered frame.
fixed dt, The fixed step duration fed to each simulation step. Typically 1/60, 1/50, or 1/120 of a second.
Spiral of death, The feedback loop where slow frames cause more simulation steps, making frames slower, requiring even more steps, until the game becomes unresponsive.
MAX FRAME TIME cap, A maximum value for frame time, preventing the accumulator from growing unboundedly during hitches. A common value is 0.25 seconds.
Previous state / current state, The two simulation snapshots kept for interpolation. previous state is the world before the most recent fixed step; current state is after it.
Alpha (blend factor), The value, always in 0, 1), representing how far into the next simulation step the real clock has advanced. Used as the lerp weight.
Interpolation (render time), Blending between previous state and current state using alpha to produce a visually smooth rendered position between two known simulation states.
Extrapolation, Predicting a future state beyond current state using velocity. Simpler than interpolation but introduces visual artifacts on sudden velocity changes.
Determinism, The property that the same inputs produce the same simulation outputs, regardless of frame rate or machine speed. Fixed timestep is a prerequisite for determinism.
Numerical integration, The mathematical process of advancing a simulation state forward in time using discrete steps. Common methods: Euler, semi implicit Euler, Verlet, Runge Kutta.
Tunneling, A collision detection failure where a fast moving object passes through a thin obstacle between steps because it was on one side at step N and the other side at step N+1.
Discrete collision detection, Checking for overlaps only at each simulation step boundary, as opposed to continuous collision detection which checks along the swept path.

Going Deeper.

Before moving on to L07, do these three things:

1. Implement the loop yourself. Take your L05 project, the one with delta time working, and replace the naive loop with the accumulator pattern. Artificially slow your simulation step (add a busy wait or a sleep) and verify the game does not spiral. Then verify interpolation is working by deliberately setting your simulation to 10 Hz and running the renderer uncapped: objects should move smoothly, not stutter.

2. Read Glenn Fiedler's "Fix Your Timestep!" article. This lesson is named after it. Fiedler is the originator of the accumulator pattern as a widely known game dev idiom and his original article (gafferongames.com, circa 2004, still current) walks through the same ideas with additional depth on integration methods. Reading it after this lesson will feel like reviewing, not learning, which is the right order.

3. Decide what belongs in which loop for your game. Sit down with your game's feature list and classify every system: fixed step or variable step? The rule of thumb: anything that affects gameplay outcomes goes in the fixed step. Anything purely visual can go in the variable render loop. In practice the line blurs, animations driven by physics state need to read from the interpolated position. Make a deliberate choice and document it.

Once you have the accumulator loop running and interpolation producing smooth visuals, you are ready for Rung 7. Up until now, the loop has been computing a world state and handing it off to the renderer as a black box. L07 opens that box: What the Renderer Eats. You will learn what actually travels from your simulation into the graphics pipeline, transforms, mesh data, material parameters, draw calls, and how the structure of that data determines not just what appears on screen but how fast it gets there. The fixed timestep loop you just built is the engine; the renderer is what turns its output into light.


Part 11. What The Renderer Eats.

L07, What the Renderer Eats: Sprites, Meshes, Textures, and Assets.
The renderer is a printing press, not a paintbrush: everything it draws must first be cut, folded, and fed to it in exactly the right shape.

Tier: Advanced Lesson handle: Explain what a sprite sheet is and why packing art into one texture helps performance, and describe the difference between a 2D sprite and a 3D object built from a mesh plus a texture.

Intuition.

Picture a restaurant kitchen at dinner rush. Every dish that goes out has to come from somewhere, the pantry, the walk in cooler, the prep station. The chef doesn't grow vegetables mid service. Everything is prepped, portioned, and stored in standardized containers so the line cooks can grab what they need without interrupting the rhythm.

The GPU is that kitchen. It runs at blistering speed, hundreds of millions of operations per second, but it can only cook what has already been prepped and staged in the right format. If you show up with a raw, unsorted bag of produce and ask the chef to deal with it, everything grinds to a halt.

"What the renderer eats" is prep work: converting your raw art files (PNGs, FBX models, audio clips) into the specific data structures the GPU actually consumes, textures, vertex buffers, index buffers, and doing it efficiently enough that nothing stalls the sixty per second rhythm you locked in during L06.

This lesson is about that prep work. By the end you will understand what a sprite is, why artists pack many sprites into a single image, what a mesh is and how it relates to a texture, and how all this material travels from a hard drive into a running game. You will also get your first look at the idea of a draw call, which is one of the most important performance levers you will ever touch.

What's Actually Happening.

Pixels All the Way Down.

At the deepest level, a GPU renders by coloring pixels on a screen. That is literally all it does. Every frame, it runs a program (called a shader) that takes some inputs and outputs a color for each pixel it is responsible for. The art of game graphics is the art of feeding that program the right inputs in the right shape.

The two most important input shapes are textures and meshes. Everything else in this lesson is either a container for one of those two things or a strategy for managing them efficiently.

Textures: Photographs the GPU Can Sample.

A texture is just a grid of color data that lives in GPU memory. Think of it as a photograph that the GPU can look up arbitrary pixels from during rendering. Your PNG sits on disk; a texture is what you get after you upload that PNG to the GPU in a format it can actually read quickly.

GPU texture formats are not the same as PNG or JPEG. They use block compressed encodings, names like DXT1, DXT5, BC7, ASTC, ETC2, that are designed for random access at runtime, not for file size the way JPEG is. A JPEG compresses whole regions into a stream you have to decode sequentially. A block compressed texture compresses small fixed size blocks (usually 4 no 4 pixels) independently, so the GPU can jump to any block and decode it instantly. Most engines handle this conversion automatically during the asset pipeline (more on that soon), but it is important to know the conversion happens.

One critical property: GPU texture dimensions have historically needed to be powers of two, 64, 128, 256, 512, 1024, 2048, and so on. Modern hardware and APIs (Direct3D 11+, OpenGL 3.x+, Vulkan, Metal) do support non power of two textures, but you will still encounter power of two requirements in mipmapping, atlas packing tools, and certain mobile GPU constraints. When in doubt, keep your texture dimensions as powers of two.

A texture also has mipmaps: pre generated, progressively halved size copies of itself. A 512 no 512 texture gets a 256 no 256 mip, a 128 no 128 mip, and so on down to 1 no 1. When an object is far away and a pixel covers a large region of the texture, the GPU samples a smaller mip level instead of blurring together hundreds of full resolution texels by hand. Mipmaps are the reason textures look clean in the distance instead of shimmering with aliasing noise. They cost roughly 33% extra memory (the sum of a geometric series), which is almost always worth it.

Sprites: Textures with a Rectangle.

In 2D games, a sprite is conceptually just a rectangle that says "draw this region of this texture here on screen." That is the whole thing. The rectangle has a position, an optional rotation, an optional scale, and a source rectangle inside the texture that selects which pixels to display.

Engines represent this in different ways, Godot has a Sprite2D node, Unity has a SpriteRenderer component, but underneath they all do the same thing: emit a tiny quad (two triangles forming a rectangle) to the GPU and say "texture these four corners with those four UV coordinates." The GPU rasterizes the quad and samples the texture at each pixel.

Notice the word "UV coordinates" just snuck in. Let's deal with that now.

UV Mapping: Where on the Texture?.

Any surface, a quad, a face of a 3D model, anything, needs to know which part of the texture to show. UV mapping is the system for specifying this.

The letters U and V are just names for the two axes of texture space (we use U and V instead of X and Y to avoid confusion with screen space and world space). U runs horizontally across the texture, V runs vertically. Both go from 0.0 at one edge to 1.0 at the other, regardless of the actual pixel dimensions. So UV coordinate (0.5, 0.5) always means "the exact center of the texture," whether the texture is 64 no 64 or 4096 no 4096.

Every vertex of a mesh has a UV coordinate attached to it. The GPU interpolates those coordinates across the triangle and samples the texture at each interpolated position to get the color for each pixel. For a 2D sprite, the four vertices of the quad get UV coordinates like (0,0), (1,0), (1,1), (0,1) if you want the whole texture, or tighter coordinates if you only want a sub region.

For a 3D model, UV mapping is more interesting. An artist "unwraps" the 3D surface, imagine cutting a cardboard box along its edges and folding it flat, and lays it out in UV space. The texture is then painted to match this unwrapped layout. When the GPU applies the texture to the 3D model, it uses those UV coordinates to pull the right color from the right region. We will visit this concept again but lightly for now; full UV unwrapping is a 3D art skill that goes deep.

Sprite Sheets and Texture Atlases: The Bulk Buy.

Now for the central performance insight of this lesson.

Imagine your game has 200 unique sprites: characters, enemies, coins, tiles, UI elements. The naïve approach is to store each one as a separate image file and load each one as a separate texture. This works. It also quietly destroys your performance in two ways.

Way one: draw call overhead. Every time the renderer draws something with a different texture than the previous draw, it has to stop, tell the GPU "swap to this new texture," and then continue. That stop and tell is called a state change, and it is expensive because it interrupts the GPU's pipeline. If you have 200 objects using 200 different textures, you have up to 200 texture switches per frame. At 60 frames per second that is 12,000 texture switches per second. Modern GPUs are fast, but this overhead adds up, especially on mobile hardware where the GPU to CPU communication channel is narrow.

Way two: memory overhead. Every texture you create on the GPU has a minimum alignment cost. A 16 no 16 icon might cost nearly as much GPU memory overhead as a 256 no 256 block because of how texture memory is allocated and padded.

The solution is the sprite sheet, also called a texture atlas. You take all 200 of your sprites and pack them into a single large image, like fitting puzzle pieces onto a sheet. Now the GPU loads one texture. The renderer tracks which rectangle inside that texture corresponds to which sprite. When it draws a coin sprite, it uses UV coordinates that point to the coin's region within the atlas. When it draws the player character, different UV coordinates point to the character's region, but it is still the same texture bound to the GPU.

When multiple sprites share the same texture, the renderer can batch their draw calls together, it groups them, issues a single command to the GPU with geometry for all of them, and the GPU renders them in one shot. This batching is one of the biggest single frame wins in 2D game development. You might go from 200 draw calls to 3 or 4, which is a dramatic reduction in CPU overhead.

Practically: tools like TexturePacker, Unity's Sprite Atlas, Godot's built in import atlas option, and libGDX's TexturePacker CLI all automate the packing. You feed them a folder of source images, they produce a single large PNG and a data file (JSON or XML) describing where each named sprite lives inside it. At runtime, your engine reads that data file to know the UV rectangle for each sprite.

One thing to keep in mind: sprites that are never on screen at the same time should ideally live in different atlases. If your character sprites and your UI elements are in the same atlas, you load that atlas even when only the UI is visible. Grouping by "what is visible together" is the practical atlas strategy.

Animation Frames: Time Slices in the Atlas.

Sprite animation is just cycling through a sequence of frames. Each frame is a sub region of the sprite sheet. A walking character might have 8 frames, each 64 no 64 pixels, arranged in a row. Your animation system advances an index at a chosen frame rate, say 12 frames per second, and the renderer draws the current frame's UV region.

This is the "flipbook" model of 2D animation. It is simple, predictable, and extremely cache friendly because all the frames live in the same texture. The GPU never has to swap textures mid animation.

The alternative is skeletal animation, where a character is built from separately drawn body parts and a skeleton deforms them. This trades texture simplicity for smoother motion with fewer frames stored, and it is widely used in modern 2D games (Spine, DragonBones). But the flipbook model is the correct starting point and is still heavily used in pixel art games.

Meshes: Geometry for the GPU.

Now let's step into three dimensions, and also explain what is really happening underneath 2D sprites.

A mesh is a collection of vertices and triangles that describes the shape of an object.

A vertex is a point in 3D space. It has a position (X, Y, Z), but it can also carry extra data: a normal vector (which direction the surface faces at that point, used for lighting), a UV coordinate (where on the texture to sample), a color, and other attributes depending on your shaders.

A triangle is defined by three vertex indices. The GPU only knows how to rasterize triangles, every other shape is decomposed into triangles before the GPU sees it. A quad is two triangles. A circle approximation is many triangles arranged like pizza slices. A detailed character model might have tens of thousands of triangles.

The mesh data lives in two buffers on the GPU:
Vertex buffer: an array of vertex records (position, normal, UV, etc.)
Index buffer: an array of integer indices into the vertex buffer, taken three at a time to define triangles

When the GPU draws a mesh, it reads these buffers, runs the vertex shader on each vertex (to transform it from local space into screen space), then rasterizes each triangle, running the fragment shader on each pixel to produce a color. The fragment shader samples the texture using the interpolated UV coordinates to determine that color.

A 2D sprite is just a mesh that happens to be a flat quad (two triangles, four vertices) with UV coordinates pointing into a texture atlas. There is nothing magical about 2D, the same machinery runs. The camera is set to an orthographic projection so there is no perspective distortion, and the quad is aligned with the screen, but the GPU pipeline is identical.

2D Sprite vs. 3D Mesh + Texture.

Here is the clean distinction the lesson handle asks for:

A 2D sprite is a flat rectangle (a two triangle quad) with UV coordinates that point to a region of a texture. The renderer draws it at a fixed Z position (or the Z value is irrelevant because the camera is orthographic). The "shape" of the object is the artwork itself, the silhouette is created by making pixels transparent where you don't want them, not by actual geometry.

A 3D object has a mesh that describes its actual shape in three dimensions: all the bumps, curves, and concavities of a character, a rock, a spaceship. The mesh has proper 3D vertices that can be rotated, lit from any direction, and viewed from any angle. The texture is applied to that mesh via UV coordinates, wrapping a painted image across the surface. Lighting calculations use the vertex normals to darken faces pointing away from lights and brighten faces pointing toward them.

So: a 2D sprite is artwork doing the work of shape. A 3D object is geometry doing the work of shape, with artwork filling in the surface detail.

This distinction matters for several reasons:
Rendering cost: 3D meshes can have many more triangles than a 2D sprite's 2, so complex scenes require triangle budget management.
Lighting: 3D meshes can receive real dynamic lighting naturally; 2D sprites typically require special tricks (normal maps, 2.5D techniques) to simulate depth lighting.
View flexibility: a 3D mesh looks correct from any angle; a 2D sprite must be redrawn or replaced for different viewing angles.
Art pipeline complexity: 3D requires modeling, UV unwrapping, and sometimes rigging; 2D sprite art is self contained.

Many modern games blur this line. "2.5D" games use 3D geometry rendered from a fixed camera angle. "2D" games built in 3D engines (like many Unity and Godot games) use flat quads for sprites but benefit from 3D lighting. Understanding the underlying mechanism lets you reason about these hybrids clearly.

Draw Calls: The First Look.

A draw call is a command from the CPU to the GPU saying "render this set of triangles now." Each draw call carries with it the current state: which mesh, which texture, which shader, which transformation matrix. The GPU executes the draw call and produces pixels.

Draw calls have overhead. The CPU must package the command, validate state, communicate across the bus, and the GPU driver must process it. Issuing thousands of draw calls per frame, even if each one is tiny, can bottleneck the CPU before the GPU even breaks a sweat. This is the "draw call problem."

Sprite batching is the most common solution in 2D: group all quads that share the same texture into a single draw call with a large vertex buffer containing all their combined geometry. One draw call, hundreds of sprites rendered. This is why the texture atlas matters so much, batching only works if the sprites share a texture.

In 3D, techniques like instancing (one draw call for many copies of the same mesh), static batching (combining static geometry into a single mesh), and GPU driven rendering (the GPU decides what to draw) are used to keep draw call counts manageable. We will touch on some of these in later rungs; for now, file away that "fewer draw calls = faster" is a useful heuristic, and that sharing textures is the key lever in 2D.

The Asset Pipeline: From File to GPU.

You draw a sprite in Aseprite. You export it as a PNG. The player launches your game. Somewhere between "PNG on disk" and "pixels on screen" a lot happens. That journey is the asset pipeline.

In a minimal, bare metal setup the pipeline is manual:
Load the PNG bytes from disk using your platform's file I/O.
Decode the PNG into raw RGBA pixel data (a library like stb image does this in C/C++; engines handle it automatically).
Upload the raw pixel data to the GPU as a texture (via OpenGL's glTexImage2D, Vulkan's buffer to image copy, Metal's replaceRegion, etc.).
Optionally generate mipmaps.
Store a handle (a texture ID or object reference) so your rendering code can refer to it.

In a production engine, the pipeline is more sophisticated:

At build time (offline pipeline): The raw source asset is processed into an engine specific format. Unity converts PNGs to its format with compression settings applied. Unreal converts textures to with DXT/BC7/ASTC compression chosen for the target platform. Godot imports PNGs into its internal cache with configurable compression. The offline step can be slow and CPU intensive because compression algorithms like BC7 are computationally expensive to encode (though trivial to decode on GPU). You pay that cost once at build time, not at runtime.

At runtime (online pipeline): The engine loads the pre processed, compressed texture data from disk. Because it is already in GPU ready format, loading is fast: allocate GPU memory, copy the bytes. No decode step needed for block compressed formats.

Streaming: Large worlds cannot fit all their textures in GPU memory simultaneously. Streaming systems (Unreal's Mip Streaming, Unity's addressable asset system) load and unload texture mip levels or entire assets as the player moves through the world. A distant mountain might have only its lowest mip level loaded; as you approach, higher mip levels stream in. Implementing a streaming system from scratch is deep work; the important thing at your level is knowing it exists and why it is necessary.

Asset references and handles: Engines typically give you an indirect reference to an asset, a path string, an asset ID, a handle, rather than the raw GPU object directly. This allows the engine to manage loading, unloading, and reloading without the rest of your code caring. When you ask for a texture by name, the engine may already have it cached from a previous load, so it returns the cached version instead of loading it again. Reference counting ensures textures are unloaded only when nothing is using them.

Asset Loading in Practice.

A common mistake for beginners is loading assets inside the game loop, calling every frame. This causes a disk read and a GPU upload on every frame, which is catastrophically slow. Load your assets once, at startup or at scene load time, store the results, and reuse them.

Many engines provide a dedicated loading screen or async loading API for this reason. You kick off all asset loads before the game loop starts, show a progress bar while they complete, and only enter gameplay once everything is resident in memory.

Another common mistake: loading the same asset multiple times from different parts of the code, ending up with duplicate textures consuming GPU memory. Use a central asset registry or the engine's built in asset management to ensure each asset is loaded once and shared.

The Workflow (copy this).

This procedure walks you through understanding the asset pipeline by tracing a single sprite from file to screen. Do this whenever you start working with a new engine or framework.
Draw or download a small sprite sheet. A 256 no 256 PNG with four 64 no 64 animation frames arranged in a row is ideal. Save it as character.png.
Examine the raw file. Open it in an image editor. Note the pixel dimensions. Count how many frames fit and what their pixel offsets are. Write these numbers down: frame width, frame height, number of frames, frames per row.
Import it into your engine. In Unity: drag into the Project panel, set Texture Type to "Sprite (2D and UI)", Sprite Mode to "Multiple", then open the Sprite Editor to slice it. In Godot: import as a Texture2D, then use an AtlasTexture or AnimatedSprite2D with a SpriteFrames resource. In a custom setup: load the PNG with stb image, upload to GPU, create a struct that records the frame rectangle offsets.
Verify the import settings. Check: Is compression appropriate for your target platform? Are mipmaps enabled or disabled? (For pixel art, disable mipmaps or use nearest neighbor filtering to avoid blurring.) Is the filter mode set to Point/Nearest for pixel art or Bilinear/Linear for smooth art?
Create a sprite object in the scene. Position it. Assign the texture/sprite sheet. Set frame 0 as the starting frame.
Write animation code. Advance a frame counter every N milliseconds (or use the engine's animation player). Clamp it to 0.numFrames 1, cycling with modulo. On each frame, update the sprite's source rectangle.
Profile draw calls. Open your engine's frame debugger or profiler. Find where your sprite is being drawn. Note how many draw calls it costs. Then duplicate the sprite 100 times and check again. If draw calls scale with sprite count, you are not batching. Investigate atlas grouping and batching settings.
Verify texture memory. Most GPU profilers (RenderDoc, Xcode's GPU Frame Capture, Unity's Memory Profiler) will show you your loaded textures and their GPU memory cost. Check that your PNG was compressed into a block format, not stored as raw RGBA.

Produce the Artifact.

The lesson handle asks you to do two things: (1) explain sprite sheets and their performance benefit, and (2) explain the difference between a 2D sprite and a 3D mesh with a texture.

Practice saying the following out loud or writing it without notes. Then check yourself against the full lesson.

On sprite sheets:

A sprite sheet (or texture atlas) is a single large image that contains many individual sprites packed together. Instead of loading each sprite as its own texture, which would force the GPU to switch textures between every draw, all sprites that share an atlas share a single texture. This has two benefits.

First, it enables batching: when multiple objects use the same texture, the renderer can combine their geometry into a single draw call rather than issuing one draw call per object. Fewer draw calls means less CPU to GPU communication overhead per frame, which is one of the most common bottlenecks in 2D rendering.

Second, it reduces memory overhead: a single large texture is more memory efficient than many small textures, because GPU texture memory has alignment and bookkeeping costs per allocation, and block compression works more effectively on larger images.

The renderer knows which region of the atlas to use for each sprite by storing the UV coordinates of each sprite's rectangle within the atlas, either as pixel offsets (converted to UV at runtime) or as pre computed UV values.

On 2D sprite vs. 3D mesh+texture:

A 2D sprite is a flat rectangle, literally two triangles, with UV coordinates that map to a region of a texture. Its apparent shape (silhouette, detail) is entirely encoded in the artwork: transparent pixels give it a non rectangular silhouette. There is no actual 3D geometry describing the character's body; it is a painting held up in front of the camera.

A 3D object consists of two distinct pieces: a mesh, which is the geometry (a collection of vertices in 3D space, connected into triangles to describe the object's actual shape, its bumps, curves, and contours), and a texture, which is a 2D image applied to that surface via UV coordinates. The GPU renders the mesh by processing each vertex through a vertex shader to place it correctly in screen space, then rasterizes the triangles and samples the texture at each pixel using the interpolated UV coordinates.

The key difference: in a 2D sprite, the shape is the artwork. In a 3D object, the shape is geometry and the artwork is a surface coating. This is why 3D objects can be lit from any angle and viewed from any direction and look correct, while 2D sprites look flat when lighting or viewpoint changes in ways the artwork did not anticipate.

If you can explain both of those clearly and accurately, you own this rung.

Pitfalls.
Loading assets inside the game loop.
Fix: Load all textures and meshes once at startup or scene load time. Store the result (a texture handle, a sprite reference) in a variable and reuse it every frame.
Disabling batching by using many small separate textures.
Fix: Pack sprites that appear together into a shared atlas. Use your engine's sprite atlas or batching tools. Verify the result in the frame debugger, you should see draw calls stay flat as you add more sprites from the same atlas.
Using bilinear filtering on pixel art.
Fix: Set the texture filter mode to Point or Nearest for pixel art. Bilinear filtering blurs pixels together, destroying the crisp look. Most engines default to bilinear, so this is an easy import setting to miss.
Forgetting to compress textures.
Fix: Check your engine's texture import settings. Raw RGBA textures use 4 bytes per pixel. A 1024 no 1024 texture is 4 MB uncompressed. BC1/DXT1 reduces that to about 0.5 MB; BC7 reduces it to about 1 MB with much better quality. Always use block compression for anything that is not a one off UI element.
Packing unrelated sprites into the same atlas.
Fix: Group sprites by "what appears on screen together." Character sprites that never appear on the title screen should not share an atlas with title screen art, you would be loading the whole atlas even when only one half of it is visible.
Storing mipmaps for pixel art.
Fix: Disable mipmaps for pixel art textures. Mipmaps were designed for smooth photographic textures viewed at varying distances. For pixel art at fixed zoom levels they waste memory and can introduce blurring at lower mip levels.
Assuming UV coordinates are pixel offsets.
Fix: UV coordinates are always normalized to the 0.0, 1.0 range. To convert a pixel offset in a texture of size to UV coordinates. Many beginners hard code pixel values and then break when the texture is resized.
Creating a new mesh or geometry object every frame.
Fix: For dynamic geometry (like a particle system or a procedurally generated sprite batch), pre allocate a vertex buffer of maximum size and write into it each frame via mapping/updating. Creating and destroying GPU resources every frame is expensive and will cause stutters.

Terms Used.
Texture: A grid of color data stored in GPU memory, sampled by shaders at runtime. Distinct from an image file on disk; it is the GPU side representation after upload and optional compression.
Mipmap: A pre generated, halved size copy of a texture stored alongside the original. The GPU selects the appropriate mip level based on how large the textured surface appears on screen, trading quality for speed and reduced aliasing.
Block compression (DXT/BC/ASTC/ETC2): GPU native texture compression formats that compress fixed size pixel blocks independently, allowing the GPU to decode any block in constant time. Reduces memory usage by 4, 8 no compared to raw RGBA.
Sprite: In 2D games, a flat rectangular quad rendered with a texture or sub region of a texture atlas. The visual shape is encoded in the artwork rather than in geometry.
Sprite sheet / Texture atlas: A single large texture that contains many individual sprites or textures packed together, enabling batching and reducing GPU texture switches.
UV coordinates: Normalized coordinates (0.0, 1.0 in both axes) that map a point on a surface to a point in texture space. U is horizontal, V is vertical on the texture.
Animation frame: One of a sequence of sprites or sub regions in an atlas that are displayed in order to produce the illusion of motion.
Mesh: A collection of vertices and triangle definitions that describes the 3D shape of an object. Stored on the GPU as a vertex buffer and an index buffer.
Vertex: A point in space carrying position and optional attributes (normal, UV, color). The fundamental unit of mesh geometry.
Triangle: Three vertices, taken by index, defining the smallest renderable surface primitive. All GPU rendering decomposes to triangles.
Index buffer: A GPU buffer containing integer indices into the vertex buffer, taken three at a time to define triangles. Allows vertices to be shared between triangles.
Normal vector: A unit vector perpendicular to a surface at a given vertex, used by lighting calculations to determine how bright that surface should be given a light direction.
Draw call: A command from the CPU to the GPU to render a set of triangles using the currently bound state (texture, shader, transform). Draw call count per frame is a common performance metric.
Batching: Combining multiple objects that share the same rendering state (especially the same texture) into a single draw call, reducing CPU to GPU communication overhead.
Asset pipeline: The process of converting raw source assets (PNG, FBX, WAV) into engine ready, GPU compatible formats. May include compression, mipmap generation, and packing into atlas textures.
Asset streaming: Dynamically loading and unloading assets (or mip levels) at runtime as the player moves through the world, to keep GPU memory within budget.
UV unwrapping: The process of cutting and flattening a 3D mesh's surface into 2D UV space so a texture can be painted to match it. A 3D art skill; the result is a UV map.

Going Deeper.

Before the next rung, practice these:
Open a frame debugger (RenderDoc is free and cross platform; Unity has its built in Frame Debugger under Window Analysis Frame Debugger; Godot has the Remote Scene Tree and GPU profiler). Load a small scene with several sprites. Count the draw calls. Then pack the sprites into an atlas and measure the difference.
Take any 3D mesh from a free source (Kenney.nl has freely licensed game assets in various 3D formats) and open it in Blender (free). Look at the UV map (UV Editing workspace). Understand which triangles map to which region of the texture. This will cement the "mesh + texture + UV" mental model.
Read your engine's documentation on its texture import settings. Find out what compression format it uses on your target platform by default. Find out how to enable or disable mipmaps. Understand what "filter mode" does and when to use each option.
Implement a simple sprite animator from scratch: an integer frame index, a delta accumulator that advances the frame every 1/12 seconds, and a rendering call that picks the right UV rectangle for the current frame. If you built a custom loop in L06, this plugs directly in.

The bridge to L08:

You now know what the renderer eats, textures, meshes, draw calls, and how assets travel from disk to GPU. You have also seen this handled differently in different engines: one engine slices an atlas automatically, another expects a JSON descriptor, a third uses a binary format baked at build time. This variation is not accidental. It reflects deep architectural choices each engine made about what to automate, what to expose, and what trade offs to make between flexibility and performance.

That brings us to a question you will face on every project: should you use an existing engine, or build the relevant parts yourself? L08, Engine or From Scratch, examines that decision directly. You will not be choosing between Unity and Unreal. You will be learning to reason about what an engine actually buys you, what it costs you, and how to know when rolling your own loop, renderer, or asset pipeline is the right call. After this lesson, you have enough context to evaluate that question with real technical grounding rather than vague intuition.


Part 12. Engine Or From Scratch.

L08, Engine or From Scratch: What You're Really Choosing.
The choice is not about skill level: it is about matching a tool's opinions to your project's constraints, and knowing exactly what you are trading away either way.

Tier: Advanced Lesson handle: List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier rungs, and give an honest case for when rolling your own loop is the right call.

Intuition.

Imagine you need to travel from your front door to a city four hundred miles away. You have three realistic options.

Option one: buy a car. It comes with an engine, transmission, suspension, climate control, a GPS, safety sensors, and a cup holder. You did not design any of that. You just learned to drive. You can be in that city by this afternoon. The car has opinions, it wants to drive on roads, it burns a specific fuel, it requires registration, and the manufacturer can change the terms of your lease.

Option two: build a car from parts. You source a frame, weld the chassis, bolt in a motor, wire the electrics. You understand every rivet. You can make the seats face backward if you want. The timeline to that city is now measured in months, not hours, assuming you have the machining skills, which you may not yet have.

Option three: take a motorcycle kit. More assembled than raw steel, less opinionated than a finished car. You still choose the engine and the wheels. You get there faster than if you built from scratch but later than if you just bought a car, and you understand the machine better because you assembled it.

A game engine is the car. A raw language plus system APIs is raw steel. A framework like SDL or raylib is the motorcycle kit. None of them is wrong. The question is always: what city are you trying to reach, how fast do you need to get there, and how important is it that you understand every bolt?

What's Actually Happening.

The Subsystem Stack.

When a piece of software runs as a game, a surprising amount of infrastructure has to exist before a single sprite appears on screen. Over the previous seven rungs you have built or encountered most of that infrastructure by hand. Let's name the stack explicitly, because naming it is half the battle when evaluating any engine or framework.

1. The Game Loop

You built this in L01. A game loop is the heartbeat: poll input, update state, render, sleep or yield, repeat. That is all it is. Every commercial engine has one. It runs inside the engine's executable, and you hook into it at defined points, Unity calls them Start, Update, and FixedUpdate; Godot calls them ready and process; Unreal calls them BeginPlay and Tick. You do not write the loop yourself; you write the callbacks the loop invokes.

The engine's loop also handles things you probably did not handle in L01: variable timesteps, fixed physics steps at a different frequency than the render step, frame rate limiting, vsync negotiation, background/foreground lifecycle on mobile, and graceful shutdown hooks. All invisible to you until something goes wrong.

2. The Renderer

You built a conceptual model of this in L07. The renderer is responsible for turning your scene data into pixels. In a mainstream engine it is an enormous subsystem: it speaks to the GPU through a graphics API (DirectX, Metal, Vulkan, OpenGL), it manages a scene graph or draw call queue, it handles lighting models, shadow maps, post processing, and anti aliasing. On top of that, modern engines ship multiple render pipelines, Unity has the Built in Pipeline, the Universal Render Pipeline (URP), and the High Definition Render Pipeline (HDRP). Unreal's rendering system is legendary in scope, featuring Lumen for global illumination and Nanite for virtualized geometry. Godot 4 ships a Vulkan backed renderer with its own Forward+ and Mobile backends.

What does that mean for you? It means you can make a physically plausible lit 3D scene with shadows, reflections, and post processing in an afternoon, without writing a single line of shader code, unless you want to. The renderer already knows what it eats (vertex data, materials, lights, a camera) and it knows how to feed that to the GPU. That is the same conceptual pipeline you studied in L07, just pre built and battle hardened.

3. The Input System

You faked this in L02 and L03 with polling, event queues, and simple state comparison. A production input system is considerably richer. It abstracts across keyboard, mouse, multiple gamepads, touch screens, and gesture recognizers. It normalizes controller axis deadzone behavior. It provides input action maps so that "jump" can be rebound from spacebar to the south face button without changing game logic. Unreal's Enhanced Input system and Unity's new Input System package both operate on this principle, actions, not raw keys. Godot's input map is similar. You define named actions in a project wide table; code asks "is 'jump' pressed" rather than "is the spacebar pressed."

What you built by hand was the low level version of this: raw keycode polling, maybe a small action enum. What an engine gives you is the full abstraction layer above that, including dead zones, input buffering configuration, and cross platform device enumeration.

4. The Asset Pipeline

You have not explicitly built this in earlier rungs because it is the infrastructure that exists before the game runs. An asset pipeline transforms raw source files, PNG images, FBX or GLTF meshes, WAV audio, font files, into engine native runtime formats optimized for the target platform. It runs compression, generates mipmaps, transcodes textures to GPU compressed formats (BCn on desktop, ASTC on mobile), splits audio into streaming versus in memory, and rebuilds only what has changed since the last build.

In Unity this is the AssetDatabase and the asset importer system. Drag a PNG into the project folder; Unity's import pipeline immediately reprocesses it into a texture asset with configurable compression, filtering, and platform overrides. In Unreal it is the content browser backed by the Derived Data Cache. In Godot it is the import subsystem.

If you roll your own, you are loading raw files at runtime, which is slow, or you are writing your own offline bake step, which is a non trivial engineering project on its own. Most hobbyist from scratch projects silently skip this and pay for it in load times, texture quality, and cross platform headaches.

5. The Scene / Entity System

This is the organizational backbone of your game world. Some engines use a scene tree (Godot's dominant paradigm: every thing is a Node in a tree, and scenes are composable subtrees). Some use a component/entity model (Unity's GameObject with attached MonoBehaviour Components, or Unreal's Actor/Component model). Some use a pure Entity Component System architecture where data and behavior are fully decoupled for cache friendly processing (Unity's DOTS/ECS stack; Bevy in Rust).

What does this give you? A principled answer to the question "how do I organize a game with a hundred moving parts?" In earlier rungs you likely had a global game state struct or a flat list of objects. That works for small programs. Once you have inventory items, enemy AI states, projectiles, particles, UI overlays, and background audio sources all existing simultaneously and interacting, you need a system that can add, remove, enable, disable, and query objects efficiently. The engine's entity system is that answer.

It also gives you serialization for free. Scenes can be saved to disk and reloaded. Objects can be prefabricated (Unity's Prefabs, Godot's PackedScenes, Unreal's Blueprints and Actor classes) so you can stamp out copies of enemies or pickups with a single call. Without an entity system you hand code all of this.

The bonus subsystems

Beyond the big five there are at least three more that engines routinely provide, though they are worth naming separately because they are sometimes the deciding factor on their own.

Physics: A physics engine is a complete rigid body simulation, collision detection with broadphase and narrowphase stages, contact resolution, constraint solving for joints, raycasts and overlap queries. Writing a physics engine from scratch is a multi year project. Unity and Godot 4 integrate Jolt Physics (with Unity historically using PhysX, now also adopting Jolt in newer projects). Unreal uses Chaos, its own physics system. These give you believable collisions, joints, and physics materials with almost no code on your part.

Editor: The in engine editor is not part of your shipped game, but it is infrastructure you use every day of development. A scene editor that lets you drag, rotate, and scale objects visually; a property inspector for tuning values; a prefab workflow; a sprite atlas editor; a terrain painter; an animation timeline, all of this is tooling that a from scratch project does not have unless you build it. Some teams build minimal ImGui based in game debug tools and call it an editor. That is fine for small projects. For a team of five it becomes a bottleneck fast.

Build and Export: Targeting Windows, macOS, Linux, iOS, Android, and web from one codebase is not free. Each platform has its own executable format, signing requirements, asset compression settings, and API surface. Unity's build pipeline handles most of this with platform switches and a build settings dialog. Godot's export templates cover the same platforms. Unreal's packaging system is more complex but equally broad. From scratch, cross platform targeting is an ongoing maintenance burden that can consume as much time as feature development.

The Three Paths in Plain English.

Full engine (Unity, Unreal, Godot)

All five subsystems and the bonus three are provided. Your job is learning the engine's opinions and working with them. The velocity benefit is enormous: a solo developer can ship a polished 2D platformer in Unity in weeks that would take months from scratch. The cost is that you are inside someone else's abstraction, and the abstraction has limits. When you hit a wall, when you need a rendering behavior the engine's pipeline does not expose, or a physics constraint it does not model, or a memory layout it does not allow, you are negotiating with the engine rather than just writing code.

There are also licensing considerations that belong in any honest discussion. Unity went through a turbulent period in 2023 2024 with its Runtime Fee proposal, which (in its original form) would have charged developers per install above certain thresholds. The policy was significantly walked back after community backlash, but it left a lasting trust deficit. As of the time of writing, Unity operates on seat based subscription tiers with revenue thresholds; verify current terms at unity.com before committing a commercial project. Unreal uses a royalty model: 5% of gross revenue beyond $1 million USD per product per calendar year (verify at unrealengine.com, as terms can change). Godot is MIT licensed with no royalties and no fees; the Godot Foundation is nonprofit. Licensing is not usually the primary decision factor for indie developers, but for a commercial product it belongs on the table.

Framework / library layer (SDL, raylib, MonoGame)

SDL2 and SDL3 give you a window, an OpenGL or Vulkan surface, keyboard/mouse/gamepad input, audio mixing, and 2D software rendering, and essentially nothing else. No entity system. No asset pipeline. No physics. No editor. raylib is similar in scope but with a more batteries included API for 2D and basic 3D: it has a built in sprite drawing API, basic shapes, a simple audio system, and a model loading function. MonoGame is a managed code framework (C ) that ports the old XNA API surface to modern platforms, giving you a SpriteBatch, audio, input, and a content pipeline that can bake assets, closer to an engine in scope but still far below Unity.

The framework path gives you control and transparency. You understand every system in your game because you wrote or explicitly chose each one. The velocity cost is real: you will spend time on problems that have nothing to do with your game design, and that time comes from somewhere.

From scratch (language + OS APIs)

This means calling into OpenGL or Vulkan directly, using OS socket calls for networking, writing your own binary formats. It is the appropriate choice in almost zero commercial game development scenarios, but it is an excellent learning scenario. Building from scratch is how you understand, at a bone deep level, what engines are actually doing. If you have worked through L01 through L07, you have been doing a gentler version of this, writing loops, managing state, feeding buffers, which is exactly why this lesson exists at this point in the guide.

Control vs. Velocity: The Real Tradeoff.

The phrase "control vs. velocity" sounds like a simple axis but it has at least four dimensions.

Time to first playable. An engine wins here decisively. You can have a moving character on a 3D terrain in Unity or Godot in an hour using starter assets. From scratch, "an hour" gets you a window and a clear framebuffer.

Debugging depth. From scratch, every bug is yours and every system is inspectable. In an engine, bugs that live inside the engine's own code are opaque, you see a symptom, you cannot step into the engine's physics solver source (unless you compile from source, which Godot and Unreal allow, Unity does not for most tiers). The engine's forums and bug tracker become part of your debugging workflow.

Performance ceiling. Counterintuitively, a well written from scratch game can be faster than an engine based game for narrow workloads, because you are not carrying systems you do not use. But a from scratch renderer is almost never as optimized as Unreal's rendering pipeline with its decade of GPU architecture specific tuning. For most games the engine ceiling is far above what the game's own design demands anyway.

Long term ownership. A from scratch codebase is yours forever. An engine is owned by someone else, and their business decisions affect your project. Unity's 2023 pricing episode is the sharpest recent example.

When Rolling Your Own Loop Is the Right Call.

This is not a theoretical question. There are real categories of work where writing your own loop is not just defensible but the correct engineering choice.

Learning. The explicit goal of this guide through L07 has been to build things by hand because understanding the mechanism makes you a better user of any tool that abstracts it. If you are here to learn, hand rolling is right.

Extreme performance or unusual hardware. A game for an embedded system with 256 KB of RAM, a retro console with a custom processor, or a custom arcade cabinet with non standard I/O does not fit any mainstream engine's assumptions. You write to the hardware.

Non game software that borrows game architecture. Data visualization tools, interactive installations, simulators, and certain kinds of UI toolkits use game loop architecture but have no game industry product to sell. Pulling in Unity for a museum touchscreen kiosk that shows spinning molecules may be overkill; a simple loop with OpenGL or WebGL is tighter and more maintainable.

The game is the engine. Some games, Minecraft being the most famous, required such specific world simulation semantics that no existing engine could have delivered them. Notch wrote from scratch because the voxel chunk streaming, the procedural generation, and the simulation tick were all so intertwined that fitting them into an existing engine would have been more work than starting fresh. This is rare but real.

Research and prototyping specific mechanics. If you want to test a novel physics idea and every mainstream engine's physics system would get in the way, a minimal from scratch harness lets you isolate the mechanic without engine interference.

Control over distribution and cost. A studio targeting a high volume free to play mobile game with millions of installs may do the royalty math and conclude that even at 0% royalty (Godot) the engine imposes constraints, APK size, runtime overhead, shader compilation stutter, that justify custom work for specific subsystems even if not the whole stack.

The Hybrid Reality.

Most production studios outside the AAA tier use a spectrum rather than a binary. A team might use Godot for its scene tree and editor, replace its physics with a custom deterministic implementation for a fighting game, write a custom renderer plugin to get a specific visual look, and keep the rest. Unity's DOTS stack lets teams replace the entity system with a data oriented one while keeping the editor and asset pipeline. Unreal is shipped with source code access; studios routinely fork and modify it for specific needs.

The lesson is not "pick a box and stay in it." It is: understand what each subsystem does, know which ones you need, and make deliberate choices about which ones you take from a vendor versus build yourself.

The Workflow (copy this).

This is a practical procedure for making the engine or scratch decision on a real project.

Step 1: Write down your project's hard constraints.
List: target platforms, target framerate, team size, timeline, budget, licensing tolerance, any required technical behaviors (determinism, custom simulation, unusual hardware). Be specific. "We need deterministic lockstep networking" is a hard constraint. "We want it to look good" is not.

Step 2: Identify which of the five core subsystems you actually need.
Game loop, yes or no. Renderer, 2D, 3D, or custom? Input, standard inputs or custom hardware? Asset pipeline, do you have many assets or just a few? Entity system, one type of object or many interacting types? For small projects, you may not need all five.

Step 3: Research what each candidate engine or framework gives you for the subsystems you need.
For each engine on your shortlist, look up: does it support your target platforms natively? What is its license and what does it cost at your expected revenue or install volume? Is it actively maintained (check the repository commit history, release cadence, and community forums)? Does it have known limitations in any subsystem you care about?

Step 4: Build the riskiest mechanic as a spike in each candidate.
Do not evaluate engines by reading feature lists. Build the single hardest mechanic of your game as a throwaway prototype in each tool you are seriously considering. If your game requires custom shader effects, write the shader in each engine. If it requires physics puzzles, test the physics. This surfaces incompatibilities that documentation does not mention.

Step 5: Estimate the from scratch cost honestly.
Write a list of every subsystem you would need to build if you went from scratch. For each, estimate days of work. Add them up. Compare to your timeline. If the from scratch total exceeds 30% of your total timeline and the subsystems are not differentiated (i.e., you do not need custom behavior from them), an engine will deliver the project faster.

Step 6: Make the call and document it.
Write one paragraph explaining why you chose what you chose. This forces you to be honest with yourself, and it gives future team members context. Decisions without reasoning become folklore that nobody questions.

Produce the Artifact.

The lesson handle is: List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier rungs, and give an honest case for when rolling your own loop is the right call.

Here is how to produce it. Grab a text file or piece of paper and fill in each row of this table:

Subsystem 1: Game Loop
What the engine gives you: a managed tick cycle with fixed update and variable update phases, platform lifecycle hooks, frame rate control.
What you built by hand: in L01 you wrote the raw loop, called update and draw manually, and managed your own sleep/timestamp logic to control framerate. You owned every line of that loop.
Engine's version vs. yours: the engine's loop handles edge cases (app backgrounding, vsync, fixed physics timestep decoupling from render) that your L01 loop probably ignored.

Subsystem 2: Renderer
What the engine gives you: a full scene graph, material system, lighting models, shadows, post processing, GPU resource management, multi platform graphics API abstraction.
What you built by hand: in L07 you traced the data flow, vertices, normals, UVs, indices, from CPU memory through the draw call to the fragment shader. You understood what the renderer "eats." You may have issued raw draw calls yourself with basic shaders.
Engine's version vs. yours: the engine's renderer is a production system with years of optimization. Your L07 work gave you the conceptual map to understand it.

Subsystem 3: Input System
What the engine gives you: cross platform device enumeration, action maps, deadzone normalization, rebinding support, input buffering.
What you built by hand: in L02 and L03 you polled raw key states, diffed current and previous frames to detect press/release, and possibly built a small action enum to abstract physical keys. That is the bottom layer of what an engine's input system wraps.
Engine's version vs. yours: yours was one device (keyboard), one platform. The engine's handles gamepads, touch, and multiple simultaneous users.

Subsystem 4: Asset Pipeline
What the engine gives you: automatic import and reprocessing of source files into optimized runtime formats, platform specific compression, incremental rebuilds, a content browser.
What you built or faked by hand: in earlier rungs you likely loaded PNG files directly with a library call (stb image, SDL image, pygame's image.load). This is the equivalent of reading the source file at runtime, simple and fine for small projects, but not what ships in production.
Engine's version vs. yours: the engine runs your assets through an offline bake step. You did the naïve version. Understanding the gap tells you why engine projects have an Assets folder that is not the same as the Builds folder.

Subsystem 5: Scene / Entity System
What the engine gives you: a principled hierarchy for organizing game objects, component attachment, prefab instantiation, serialization to disk, enable/disable/destroy lifecycle.
What you built or faked by hand: across L04 through L06 you probably had a game state struct, an array or list of enemies, and some flags for "is this thing alive." That is a flat, hand managed entity collection. It works until you have ten types of interacting objects, then it becomes spaghetti.
Engine's version vs. yours: the engine's entity system is a solved, generalizable version of the problem you solved ad hoc. Understanding your ad hoc solution makes the engine's abstraction make sense instead of feeling like magic.

The honest case for rolling your own loop:

Write two or three sentences specific to a scenario you can imagine. For example: "If I were building a one mechanic game for an embedded Linux kiosk with 128 MB of RAM and no GPU, pulling in Godot would add fifty megabytes of runtime overhead and a physics engine I never use. Writing a bare SDL loop with a software renderer would give me a binary under two megabytes that I fully understand and can tune for the hardware. The subsystems I need, one game object type, a simple 2D renderer, keyboard input, are small enough that the from scratch cost is days, not weeks."

If you can write a paragraph like that, concrete, specific, honest about cost, you understand the tradeoff.

Pitfalls.

1. Choosing an engine because it is popular, not because it fits the project.
Unity is the most documented engine for beginners. That is a real advantage. But if your game is a top down 2D with simple physics and you are a solo developer comfortable with Godot's GDScript, Unity's feature surface is mostly overhead. Popularity is one input, not the decision.

Fix: Run the spike test (Step 4 in the workflow) before committing. Thirty minutes of actual work in a tool reveals more than an hour of reading reviews.

2. Underestimating the asset pipeline when going from scratch.
The most common from scratch mistake is loading raw PNG and WAV files at runtime and shipping that. It works during development. It causes problems in production: slow load times, excessive memory use, and platform incompatibilities (some GPUs cannot consume raw RGBA data natively; they want a compressed texture format).

Fix: If you go from scratch, add an offline asset bake step early, even if it is a simple Python script that compresses textures. Do not defer it until shipping.

3. Fighting the engine's entity system by doing everything globally.
Developers new to Unity often put all game logic in one big static class or a single MonoBehaviour on an empty GameObject, rather than learning to use components. This defeats the purpose of the system and creates the same spaghetti you would have written from scratch.

Fix: Read the engine's intended architecture before coding. For Unity, read about component based design. For Godot, read about scene composition. The entity system's design has opinions; working with them is faster than around them.

4. Assuming "from scratch" means you understand everything.
Writing your own loop and your own rendering calls is more transparent than an engine, but it is not more correct. Hand rolled collision detection is usually wrong in subtle ways. Hand rolled timestep logic often has floating point drift. The from scratch path has its own class of invisible bugs that production engines have already fixed.

Fix: When writing from scratch, read existing references, game programming gems, the Fix Your Timestep article by Glenn Fiedler (now Gaffer On Games), and established libraries like Box2D for physics, rather than inventing from first principles alone.

5. Ignoring licensing until it is too late.
A student builds a game in Unity Personal, the game gets traction, revenue crosses the threshold that triggers a paid seat requirement, and suddenly they owe money they had not budgeted. Or they discover a royalty clause incompatible with their publishing deal.

Fix: Read the license terms of your chosen engine before starting any project with commercial intent. This takes fifteen minutes and prevents expensive surprises.

6. Treating the engine as a black box after choosing it.
The whole point of rungs L01 through L07 was to understand what the engine's subsystems are doing under the hood. Developers who skip that context struggle to diagnose performance problems, hit engine limits without understanding why, and cannot reason about what the engine can or cannot do.

Fix: Even if you use an engine for your game, spend time with a minimal from scratch loop in a toy project. The conceptual map transfers to every engine you ever use.

Terms Used.
Game engine: A comprehensive software framework providing multiple pre built subsystems (loop, renderer, input, asset pipeline, entity system, physics, editor, build/export) for building games.
Framework: A library or set of libraries that provide some subsystems but not all, requiring the developer to supply the rest. SDL, raylib, and MonoGame are examples.
Subsystem: A self contained software system within a larger engine that handles a specific domain (e.g., the renderer, the physics simulation, the input system).
Game loop: The central repeating cycle of a game: process input, update state, render, repeat.
Asset pipeline: The offline process that transforms raw source files (images, meshes, audio) into optimized, engine native runtime formats.
Scene tree: An organizational paradigm where all game objects exist as nodes in a hierarchical tree structure. Godot's primary paradigm.
Entity Component System (ECS): An architectural pattern where game objects (entities) are pure identifiers, behaviors are components (data), and systems process entities with specific component combinations. Used in Unity's DOTS stack and Bevy.
Prefab (PackedScene in Godot, Blueprint in Unreal): A serialized, reusable template for a game object or scene subtree that can be instantiated multiple times at runtime.
MonoBehaviour: Unity's base class for user written components attached to GameObjects.
URP / HDRP: Universal Render Pipeline and High Definition Render Pipeline, Unity's two scriptable render pipeline presets with different performance and quality targets.
Lumen: Unreal Engine's dynamic global illumination and reflections system, providing real time indirect lighting without baked lightmaps.
Nanite: Unreal Engine's virtualized geometry system, enabling highly detailed meshes without manual level of detail authoring.
Jolt Physics: An open source rigid body physics engine used by Godot 4 and increasingly by Unity.
Chaos Physics: Unreal Engine's in house physics simulation system.
SDL (Simple DirectMedia Layer): A cross platform library providing window creation, OpenGL/Vulkan surface, input, and audio, commonly used as a framework foundation.
raylib: A C library designed for learning and simple 2D/3D game development, with a clean API and minimal dependencies.
MonoGame: A C framework reimplementing the XNA API, including a content pipeline, SpriteBatch, and cross platform build targets.
Lockstep networking: A networking model where all clients run the same simulation from the same inputs, requiring deterministic game logic to stay synchronized.
Derived Data Cache (DDC): Unreal Engine's system for storing processed, platform specific versions of assets separately from source assets.
Spike test: A throwaway prototype built to test a specific technical risk or capability, not intended to become production code.
ImGui: Immediate Mode GUI, a popular C++ library for building in game debug UIs and simple editors, often used in from scratch projects.
MIT License: A permissive open source license requiring only attribution. Godot is distributed under the MIT license with no royalties or fees.
Runtime Fee: The Unity 2023 proposal (subsequently modified) that would have charged developers per installation above threshold values, as distinct from a percentage of revenue royalty.

Going Deeper.

Before L09, practice these:
Do the mapping exercise fully. Go through the artifact section and write your own version, with specific line references to code you wrote in L01 through L07. Make it concrete, not abstract. Vagueness here means you have not actually synthesized the earlier rungs yet.
Download and open Godot (free, MIT). Create a new 2D project. Find the ready and process functions in a new Node script. Observe that process is called every frame, trace mentally how this maps to the game loop you wrote in L01. Look at the signal/observer system for input events; compare it to the input polling you wrote in L02.
Read Glenn Fiedler's "Fix Your Timestep" article (findable on gafferongames.com). Even if you use an engine that handles timesteps for you, understanding why fixed physics steps at a different rate than render steps matters will make you a better debugging partner with any engine you use.
Pick one from scratch toy project. It can be tiny, a bouncing ball with collision, but write it with SDL or raylib and no game engine scaffolding. This is not about shipping something; it is about closing the loop between the conceptual understanding from L01 L07 and an actual executable that you produced without an engine's help.
Read the license of any engine you are seriously considering. Go to the official website, not a summary blog post. Make note of the revenue threshold, royalty percentage, and any restrictions on source modification and redistribution. This knowledge costs fifteen minutes now and can save significant problems later.

You have now made the decision explicit. You know what a game engine gives you (five core subsystems, three bonus systems, and an editor), you know what each of those maps to in terms of work you have done by hand, and you have a framework for deciding when rolling your own is the right call rather than a romanticized reflex.

There is one test left that none of this reasoning can substitute for: actually shipping something playable. L09 is exactly that. You have a loop, you understand input, you know what the renderer eats, and you have made a deliberate choice about your tools. Now you use all of it to produce a First Playable, a minimal, runnable slice of a real game that does one thing correctly and proves the whole stack coheres. The engine or scratch decision becomes concrete the moment your player character moves across a real screen for the first time.


Part 13. First Playable.

L09, First Playable: Scope, Game States, and Getting It Into Hands.
The graveyard of game dev is full of almost finished games: shipping a small, complete thing is harder, and more valuable, than building a large, impressive thing you never release.

Tier: Expert Lesson handle: Define the smallest complete loop (start play lose restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.

Intuition.

Imagine you are building a campfire. You have wood, kindling, and a lighter. The temptation is to pile all the wood on first, big logs, impressive stack, and then try to light it. Every experienced camper knows this fails. You light the kindling first. You get one small, real flame going. Then you feed it.

A first playable is your kindling flame.

It is not a demo. It is not a prototype. It is not a vertical slice with placeholder art. It is the smallest thing that gives someone a complete emotional experience: a beginning, a middle, an end, and a reason to want to try again. One full loop. Burns clean, stays lit.

The wood, your extra levels, your upgrade trees, your online leaderboards, your procedural generation, comes later. If you pile it on before you have flame, it smothers everything.

This lesson is about learning to feel the difference between "the kindling is lit" and "I have a beautiful pile of unlit wood."

What's Actually Happening.

The Completeness Problem.

Most developers who never ship a game do not fail because they run out of skill. They fail because they are building in the wrong direction. They add features horizontally, more enemy types, more levels, more mechanics, before they have closed the loop vertically.

A game loop is closed when a player can:
Start the game intentionally (not just fall into it)
Understand what they are supposed to do
Try to do it, succeed or fail
See a meaningful response to their outcome
Choose to try again

Every one of those five steps must exist before the game is shippable in any meaningful sense. Most developers have steps 2 4 working and are missing 1 and 5. They have gameplay but no game.

Game States: The Skeleton of Every Game.

A game is a collection of modes that the player moves through. These modes are called game states, and the machinery that manages them is called a state machine. Understanding this architecture is the single most clarifying concept in the practical side of game development.

Every game you have ever played, Tetris, Dark Souls, Minecraft, a simple browser puzzle, has the same basic state skeleton underneath it:

The same four state skeleton, drawn as a state machine: the game is in exactly one of these states at any moment.

Let's walk through each state.

Main Menu (or Title Screen)

This is where the player arrives before they have committed to anything. Its job is orientation: what is this game, what do I press to start, is there a high score to remind me of my last session? A main menu does not need to be beautiful. It needs to:
Display the game's name so the player knows what they launched
Offer a clear way to begin
Optionally: show a high score, offer settings, display credits

For a first playable, the main menu can literally be a black screen with the text "ASTEROID DODGER, press SPACE to start." That is sufficient. You can polish it later.

Playing

This is the active game state, the one that runs your game loop, accepts player input, simulates the world, and draws everything. This is the state you have been living in throughout this course. The nuance at rung 9 is understanding that "playing" is one state among several, not "the game."

When you are in the Playing state, you should not be responding to menu input. When you are in the Main Menu state, your simulation should not be running. Keeping states separated like this prevents an enormous class of bugs: input bleeding between states, simulations running when they should not, resources being consumed outside their context.

Paused

Paused is Playing, frozen. The world stops. The player still sees it. They can resume or quit. For a first playable, pause is optional, but it is so cheap to add (a single flag check at the top of your update loop) that there is almost no reason to skip it. Players expect it. If your game is ten seconds long, skip it. If a session lasts more than a minute, add it.

Game Over

This is the state after the player has lost (or won). Its job is to:
Communicate the outcome clearly (you won / you died)
Show relevant stats (your score, your time, how far you got)
Offer a path back (restart / main menu)

Game Over is where most early developers make the mistake of just going back to the main menu immediately. Resist this. A beat of acknowledgment, even 0.5 seconds of a "GAME OVER" flash, makes the loss feel real, which makes the restart feel meaningful.

The State Machine.

A state machine is a way of thinking about (and implementing) a system that can be in exactly one state at a time, with defined rules for how it moves between states.

The formal vocabulary:
States: the distinct modes (Main Menu, Playing, Paused, Game Over)
Transitions: the events that move you from one state to another (pressing Start, dying, pressing Escape, pressing Restart)
Guards: optional conditions that must be true for a transition to fire (you can only pause if you are playing)

In implementation, the simplest possible state machine is an enum and a switch statement:

This is not fancy. It does not need to be. It is honest about what the game is doing at any moment, and it is easy to add states to. For more complex games you might reach for a stack based state machine (so that Paused can sit on top of Playing and you can pop back to it), or a dedicated state machine library. But the enum and switch approach scales surprisingly far, many shipped games use exactly this.

In engines like Godot, a common pattern is to use a separate scene for each state and swap the current scene out. The SceneTree itself becomes your state machine. In Unity, you might use a singleton GameManager with a state enum, or use Unity's Animator as a state machine (common but eccentric, the Animator was designed for animations, not game flow). In Phaser (JavaScript), a Scene is a first class concept and the Scene Manager is your state machine. The pattern is universal; the implementation varies by engine.

Win and Lose Conditions.

A win condition is a statement that is either true or false at any moment during play. When it becomes true, the game transitions to a win state. A lose condition is the same thing for losing.

The mistake beginners make is writing these conditions as afterthoughts, checking for them in the wrong place, or making them so complicated they are never actually triggered. Define your conditions before you start building gameplay. Write them as one liners:
Win: The player reaches the flag at the end of the level.
Lose: The player's health reaches zero, OR the timer reaches zero.
Win: The player's score reaches 100 before the timer expires.
Lose: Three enemies reach the bottom of the screen.

If you cannot write your win/lose conditions as one liners, your scope is too large. Narrow it until the conditions are simple.

The check itself lives in your update loop, in the Playing state:

That is genuinely all it takes. The ceremony around it, particles, sounds, slowmo, is game feel, which we'll discuss next. The logic is three lines.

Game Feel and Juice.

"Game feel" refers to the tactile quality of interacting with a game. "Juice" is slang for the layer of feedback, animations, sounds, particles, screenshake, brief pauses, that makes interactions feel satisfying rather than clinical.

These are not cosmetic. They are communicative. When a player shoots an enemy and the enemy explodes in a shower of particles with a satisfying crunch, the player understands unmistakably that the thing they did worked. The feedback closes the loop between intention and result. Without it, games feel like interacting with a spreadsheet.

For a first playable, you need just enough juice to make the core interactions legible:

The minimum viable juice list:
A sound on every significant event. Shoot: sound. Hit: sound. Die: sound. Jump: sound. These do not need to be good sounds. A square wave beep is infinitely better than silence. Silence makes players feel like their inputs are not registering.
A visual response to taking damage. Flash the player sprite red for a few frames. Screenshake for 0.1 seconds. Something. "I got hit" must be visually obvious even if you miss the sound.
A score or progress indicator that updates visibly. The player must be able to see their progress changing in real time. A score counter that ticks up is more satisfying than a score that just appears at game over.
Death that feels like death. A brief pause or explosion before the game over screen. Not immediate. Even 200 milliseconds of a "BOOM" makes the loss land.

The most influential research paper in this space, though you should approach it as practical wisdom rather than gospel, is "Game Feel" by Steve Swink (also expanded into a book). The core insight is that game feel emerges from the relationship between input, simulation, and feedback. You can add enormous perceived quality to a game purely through the feedback layer, without touching the simulation at all.

For practical juice implementation:
Screenshake: offset the camera by a small random amount for a few frames. Decay the offset over time. Do not shake for more than 0.3 seconds for most events, longer shakes cause nausea.
Hit flash: swap a sprite to a solid color version for 2 4 frames. Most engines support this via a shader or a color modulate property.
Particle bursts: spawn 5 15 small sprites moving outward from an impact point. Give them a short lifetime (0.3 0.6 seconds) and have them fade. This does not require a particle system, a simple spawner loop works fine.
Sound: use short, punchy sounds. Keep the attack (the beginning of the sound) fast, under 5ms. Sounds with slow attacks feel late, which breaks the sense of immediacy.
Brief pause on impact: freeze the game for 3 8 frames on a significant hit. This is called "hitlag" or "hitpause" and is responsible for much of why fighting games feel so good. It gives the player's brain time to register that something important happened.

None of these require an advanced engine or a lot of code. They are all achievable in a weekend.

Scope, MVP, and the Art of Cutting.

"MVP" stands for Minimum Viable Product. In game development, the MVP is the smallest version of your game that delivers the core experience you promised yourself (and any players) it would deliver. It is not the smallest version that is technically playable. It is the smallest version that is emotionally complete.

The gap between "technically playable" and "emotionally complete" is where most games die.

Here is a reliable test for whether you have an MVP: sit someone down who has never seen your game, say nothing, and watch them play for five minutes. If they:
Know what to do without being told
Feel something when they succeed or fail
Voluntarily try again after dying.then you have an MVP.

Cutting features to reach MVP is not failure. It is engineering judgment. Every hour you spend on a feature that is not in the core loop is an hour the game might not ship. Some heuristics for what to cut:

Cut if it does not touch the core loop. A second enemy type, a shop, a save system, an online leaderboard, none of these are the core loop. Cut them for the first release.

Cut if it requires another system to exist first. If implementing Feature B requires you to first build System A, cut Feature B and ask whether System A serves anything that is in the core loop.

Cut if it has been "almost done" for more than a week. This is a signal that the feature is harder than you thought, or that you are avoiding something. Cut it, make a note, come back after you ship.

Cut if you are excited about it but cannot articulate why a player needs it. Developers fall in love with their own features. That love is real but it is not evidence that players want the feature. When in doubt, cut.

A concrete exercise: write down every feature in your current project. For each one, answer: "If I removed this, would the core loop (start, play, lose, restart) still be playable?" If yes, the feature is optional. Mark optional features as "V2." Ship V1.

Packaging and Exporting a Build.

A game is not finished until someone else can run it. Exporting a build is the act of compiling and packaging your game into a form that runs on a target platform without requiring the player to have your development environment installed.

The specifics vary by engine, but the concepts are universal:

In Godot (4.x): Project becomes Export becomes Add a preset for your target platform (Windows, macOS, Linux, Web/HTML5). You need to download export templates the first time (Godot will prompt you). The Web export produces an HTML file and supporting assets, host these anywhere (itch.io, GitHub Pages, your own server). The desktop export produces a single executable plus a data file. You can zip these together for distribution.

In Unity: File becomes Build Settings becomes select platform becomes Build. Unity's build pipeline handles the rest for standalone desktop targets. WebGL builds produce a folder with an index.html, upload this folder to a host. Note: Unity's WebGL builds tend to be large (often 30 100 MB+) due to the runtime; optimize with compression settings if file size matters.

In Phaser (JavaScript): Your game is already a web page. "Exporting" means bundling your JavaScript with a tool like Vite, Webpack, or Parcel, and then uploading the output to a host. Itch.io accepts a zip file of a web build directly.

In a custom engine / from scratch: You will need to handle this yourself. For a Python+Pygame game, consider PyInstaller to produce a standalone executable. For a JavaScript canvas game, Parcel or esbuild can bundle it for static hosting. For a C++ game, compile for your target platform and include any required DLLs.

itch.io is by far the easiest first destination for an indie first playable. The platform is free to use, accepts both web builds and downloadable executables, handles payment if you want to charge, and has a discoverable storefront. Create an account, click "Upload new project," set the pricing to free, and upload your build. The whole process takes under ten minutes the first time.

Before you export, do a final checklist:
Is the game's name visible somewhere? (Title screen, window title, itch.io page)
Are win and lose conditions reachable and working?
Can the player restart without restarting the whole program?
Is there at least one sound?
Does the game run at a consistent framerate on a machine that is not yours?
Is there no console output or debug text visible to players?

Playtesting.

Playtesting is watching someone else play your game. Not asking them to give feedback, watching them play and staying silent.

The silence is the hard part. You will want to explain things. You will want to say "oh that part is not done yet" and "you are supposed to press X not Y." Do not. Every urge you have to explain something is a bug report. If the player does not understand what to do, the game has failed to communicate, not the player.

Watch for:
Where they hesitate. Hesitation means the interface or rules are unclear.
Where they die immediately. This usually means the difficulty ramp is too steep for a first session, or a hazard is not visually readable.
What they try that does not work. If multiple players try the same thing and it does not work, consider making it work. Players bring correct intuitions to games more often than developers expect.
What makes them laugh or groan or lean forward. These are your best moments. Build toward more of them.
Whether they play again after dying. This is your single most important metric. If they do not, the core loop is not compelling enough, or the death feels too punishing, or the restart is too slow.

You do not need a focus group. You need one or two willing friends or family members. Play two or three sessions at different stages, once when you think it is unplayable, once when you think it is almost ready, once just before you ship. Each session will surprise you.

The Workflow (copy this).

Use this procedure when you are ready to go from "I have gameplay" to "I have a first playable."

1. Write your state list.

Open a text file and write exactly four lines:

If you cannot fill in Win and Lose in one sentence each, stop here and narrow your scope before continuing.

2. Implement the state machine skeleton.

Create a state enum or equivalent in your language/engine. Wire up update and draw to branch on the current state. Do not put any logic inside these branches yet, just the structure. Verify that you can transition between states by printing to the console or changing a background color.

3. Build MENU becomes PLAYING first.

A black screen with your game's name and "Press key to start." When the player presses the key, transition to PLAYING. The PLAYING state runs your existing gameplay. This takes 30 minutes or less.

4. Build PLAYING becomes GAME OVER.

Add the lose condition check to your update loop. When triggered, transition to GAME OVER. The GAME OVER state shows a screen with "GAME OVER," the player's final score, and "Press key to restart." When they press the key, reset all game state and transition back to PLAYING (not MENU, this friction kills momentum).

5. Test the complete loop.

Play from MENU to GAME OVER and back five times. Fix every bug you find. Do not add any new features until this loop is clean.

6. Add minimum viable juice.
Add one sound to the most important game event (death, scoring a point, hitting something)
Add a visual response to taking damage
Make the score update visibly during play
Add a brief pause or effect on death before transitioning to GAME OVER

Budget: two hours maximum. If a juice feature takes longer than 30 minutes, cut it for now.

7. Write your cut list.

List every feature in your project that is not part of the core loop. For each, write V1 (required) or V2 (optional). Everything marked V2 is cut for the first release. Be ruthless. Write the list somewhere you can see it.

8. Export a build.

Follow your engine's export flow. Upload to itch.io or send a direct download link. This step is not optional. A game that exists only on your machine is not a first playable, it is a local prototype.

9. Run one playtesting session.

Watch one other person play the exported build. Take notes. Do not speak. After they finish, ask: "What were you trying to do in that moment?" for each hesitation you noticed.

10. Make a short list of what to fix.

Limit yourself to the top three things the playtesting revealed. Fix only those. Resist the temptation to add features. Playtesting reveals friction in existing features, not the absence of new ones.

Produce the Artifact.

The lesson handle for rung 9 is: Define the smallest complete loop (start play lose restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.

Work through this right now. Pick a game, the one you have been building through this course, or a new tiny concept (asteroid dodge, one button jumper, falling block dodge, anything). Then produce the following three deliverables:

Deliverable 1: The Complete Loop in Plain English.

Write four lines:

Example (asteroid dodge game):

If your PLAY line is more than one sentence, narrow your scope. If your LOSE line requires an "and," narrow your scope.

Deliverable 2: The State Machine Sketch.

Draw this by hand or in a text file. A state machine diagram has circles for states and arrows for transitions. Each arrow is labeled with the event that causes it.

Label every arrow. If you find an arrow you cannot label, a transition with no clear trigger, that is a design hole. Fill it before you build.

Deliverable 3: The Three Cut Features.

Look at your current feature list (or brainstorm what you wish the game had). Write down the ten features that feel most important or exciting. Now apply the cut rules:
Remove any feature that does not appear in the core loop above
Remove any feature that requires another unbuilt system
Remove any feature that has been "almost done" for more than a week

From what is left, name exactly three that you are cutting for V1. Write them down with a brief reason:

Example:

If producing these three deliverables felt obvious and easy, you understand this rung. If you found yourself resisting the cuts, arguing with yourself about why Feature X really is essential, that resistance is the thing this rung is teaching you to overcome.

Pitfalls.

1. Adding features during the loop closing phase.

You sit down to implement the Game Over state and you realize the player's score is not displaying yet, and while you fix the score display you notice the font is ugly, and you spend an hour finding a better font, and now it is midnight and the loop is still not closed.

Fix: Before you start a work session, write one sentence describing what "done" looks like for that session. "Session goal: PLAYING transitions to GAME OVER when health reaches zero." Do not do anything else until that sentence is true.

2. Never exporting the build.

The game lives on your development machine, you keep adding things, and six months later it is still "almost ready." You never actually know if it runs on other machines, at other resolutions, without your IDE open.

Fix: Export a build on the day you close the loop, even if it is ugly. Not to release, just to prove to yourself that it runs. This forces you to confront export configuration early, when it is easy.

3. Playtesting with people who will lie to you.

You hand the game to a close friend who loves you and they say "it's great!" You learn nothing. They did not tell you they spent two minutes not knowing how to start the game.

Fix: Watch them play without speaking. You do not need their verbal opinion, you need their behavior. Where they hesitate tells you more than what they say.

4. Building a state machine that is really just nested if statements.

This becomes unmaintainable immediately. Adding a fourth state requires auditing every condition.

Fix: Use an explicit state variable with one clear value at a time. The enum and switch pattern described in this lesson works. If you grow to more than six or seven states, consider a proper state machine class with enter/exit callbacks.

5. Making the core loop too long before closing it.

You add one level, then a second, then a third, then a boss fight. The core loop is now 20 minutes long. You have never played it from start to finish because it takes too long.

Fix: For the first playable, the entire session should be survivable in under two minutes. Short sessions surface pacing problems fast. Long sessions hide them.

6. Forgetting to reset state on restart.

The player dies, presses restart, and enemies from the previous session are still alive. Or the score carries over. Or the player spawns at the position they died.

Fix: Write a reset game function that explicitly sets every piece of game state back to its starting value. Call this function, do not transition to a scene that "should" be in the right state. Explicit resets are predictable; implicit resets are bugs waiting to happen.

7. Treating "it compiles" as "it works."

You build a state machine, it runs, you ship. The first player to play it finds that pressing restart during the death animation takes you to a broken half reset state.

Fix: Test every transition manually before shipping. Write a checklist: MENU becomes PLAYING (press start). PLAYING becomes GAME OVER (trigger the lose condition). GAME OVER becomes PLAYING (press restart). PLAYING becomes PAUSED (press pause). PAUSED becomes PLAYING (press resume). PAUSED becomes MENU (press quit). Check every box.

Terms Used.
First Playable: The earliest version of a game that delivers a complete emotional loop, start, play, outcome, restart, sufficient to be meaningfully evaluated by an outside player.
Game State: A distinct mode the game can be in, where a specific set of logic and rendering applies. Examples: Main Menu, Playing, Paused, Game Over.
State Machine: A system that can be in exactly one state at a time, with defined transitions between states triggered by events or conditions.
Transition: A move from one state to another, triggered by a specific event (player input, win condition, lose condition, timer).
Win Condition: A boolean expression that, when true, signals the player has succeeded and triggers a transition to a win/success state.
Lose Condition: A boolean expression that, when true, signals the player has failed and triggers a transition to a failure/game over state.
Core Loop: The fundamental cycle of actions the player repeats throughout the game. In the context of this lesson: start becomes play becomes fail/win becomes restart.
MVP (Minimum Viable Product): The smallest version of a game that delivers the complete intended emotional experience with no extraneous features.
Scope: The total set of features, content, and systems planned for a project. Scope creep is the tendency for scope to expand beyond the original plan.
Feature Cutting: The deliberate removal of planned features to hit a deadline or simplify the product. A professional skill, not a failure.
Game Feel: The tactile, moment to moment quality of interacting with a game, how it feels to move, to act, to receive feedback from the world.
Juice: Slang for the layer of audiovisual feedback (particles, sounds, screenshake, brief pauses) that makes interactions feel responsive and satisfying.
Screenshake: A camera effect that rapidly offsets the viewport by small random amounts for a brief duration, simulating physical impact.
Hitlag / Hitpause: A very brief freeze of the game (3 12 frames) on significant impacts, used to make hits feel heavy and readable.
Export: The process of compiling and packaging a game into a form that can run on a target platform without the development environment installed.
Build: The exported, packaged version of a game ready for distribution.
Playtesting: The structured observation of another person playing your game, used to identify friction, confusion, and opportunity.
Stack based State Machine: A state machine where states can be pushed onto and popped from a stack, allowing states like Pause to sit on top of Playing without destroying it.
Guard Condition: An additional condition that must be satisfied before a state transition can fire, used to prevent invalid transitions.
V1 / V2: Shorthand for the first release version (V1) and the planned second version (V2) of a product. A feature that is not V1 is one you are intentionally deferring.

Going Deeper.

Before moving to rung 10, practice these things:

Build the state machine for one real game. Take whatever game you have been working on throughout this course and wire up a proper four state machine (MENU, PLAYING, GAME OVER, and optionally PAUSED). Export a build. Send it to one person outside your household. Watch them play via screen share or in person.

Time your sessions. How long does a typical session last? If it is over three minutes for a first playable, consider making the lose condition harsher or the difficulty ramp steeper. Short sessions mean faster iteration.

Cut ruthlessly, then document what you cut. Write a V2 features document listing everything you did not ship. This accomplishes two things: it makes the cuts feel less like losses (they are saved, not deleted), and it gives you a roadmap for the next version.

Read about game feel. "Game Feel" by Steve Swink is the canonical treatment. Vlambeer's Rami Ismail gave a widely shared GDC talk called "The Art of Screenshake" that covers the practical implementation of juice in about 20 minutes and is available to watch freely. These are not required reading to ship your first playable, but they will change how you think about feedback permanently.

Study state machines in your engine. Godot uses Node based scene switching that functions as a state machine. Unity developers often use a GameManager singleton or the Animator component. Phaser has a first class Scene system. Understanding how your engine's idioms map to the general state machine concept makes you faster and less confused when things go wrong.

You have now closed the loop, conceptually and practically. You understand how to bound a game with states, how to define completion with conditions, how to make a game feel like a game with juice, and how to make the decision to cut.

Rung 10 asks you to look inside the frame you just built and understand what it costs. Every millisecond of your game loop is borrowed against a fixed budget, the time between frames. When your game is small, this budget feels infinite. When it grows, more entities, more particles, more states running simultaneously, more physics, you will start to feel it pinch. The final lesson is about understanding the frame as a finite resource, reading a profiler, and making the engineering decisions that separate games that run at 60 fps on modest hardware from games that stutter on the machines your players actually own.

The kindling is lit. Now you learn to manage the fire.


Part 14. The Frame As A Budget.

L10, The Frame as a Budget: Simulation, Presentation, and Staff Level Judgment.
Time is the only resource you cannot earn back: every frame is a fixed envelope of milliseconds, and the game you ship is entirely determined by how honestly you account for it.

Tier: Master Lesson handle: Diagnose a described 'movement gets jittery at high frame rate' bug down to its timing cause, then justify an architecture that keeps simulation deterministic while presentation stays smooth, and explain when you'd deliberately break that rule.

Intuition.

Picture a film studio. On one floor you have the writers' room: a team that grinds through story logic one scene at a time, in strict chronological order, never skipping, never improvising. They have a rigid schedule, one scene every fixed interval, because continuity errors are catastrophic and the actors need consistent beats to perform against.

One floor up you have the projection room: it runs at a different cadence entirely. The projectionist can speed the reel up, slow it down, even hold a frame a little longer if a light flickers. Nobody in the audience notices a few milliseconds of variation. What the audience does notice is a stutter when the projector skips or repeats a frame.

A well architected game loop is that building. The writers' room is your simulation, the authoritative physics, collision, AI, input processing, and game rules. The projection room is your renderer, the thing that samples the writers' work and turns it into pixels as smoothly and frequently as the hardware allows. These two floors run on different clocks, and keeping them decoupled is the central engineering discipline of this final rung.

The jitter, the replay desyncs, the "it feels laggy at 144 fps" reports, almost all of them trace back to one broken assumption: the assumption that these two floors are the same floor.

What's Actually Happening.

The naive loop and why it breaks at high frame rate.

Every beginner writes a loop that looks like this:

This seems fine. You multiply velocity by dt, so fast machines and slow machines should produce the same result, right? In theory, yes. In practice there are three places this breaks down, each producing a distinct jitter signature.

Problem 1, Frame rate dependent code hiding in plain sight.
dt propagates correctly through linear motion, but not through everything. Drag formulas written as are wrong; the correct form is. Springs, exponential decay, and any formula that compounds per frame will behave differently at 30 fps versus 144 fps. The character doesn't just jitter, it overshoots and oscillates in ways that are invisible at locked 60 fps but dramatic the moment vsync is off.

Problem 2, Floating point accumulation at high frame rates.
At 144 fps, dt is roughly 0.0069 seconds. At 240 fps it's 0.0042. Adding these tiny floats to a world space position that might be in the hundreds or thousands introduces different rounding errors at different frame rates. Over a single second it's invisible. Over several minutes of a fast character traversing a large world, the tiny discrepancies between low dt runs and high dt runs accumulate into visible inconsistency.

Problem 3, Fixed timestep without interpolation.
This is the most common "jittery at high frame rate" bug, and it's the one you're most likely to face at staff level because it looks like the correct architecture until you read it carefully.

Many developers, having learned that variable timestep is unreliable, switch to a fixed simulation step. They run the game logic at exactly 60 ticks per second regardless of render rate. This is correct and good, but then they render the last committed simulation state directly. On a 60 Hz monitor it's invisible because simulation and render are in lockstep. On a 144 Hz monitor the render runs 2.4 times per sim tick. Between two sim ticks the position is frozen; at the tick boundary it jumps. The eye perceives this as jitter even though the total motion is correct. The higher the render rate relative to the sim tick rate, the more visible the stutter.

A 60 Hz sim tick lands every 16.7 ms; the 144 Hz renderer samples the gap between the last two committed states roughly 2.4 times per tick, which is why alpha exists.

The canonical solution: the accumulator with interpolation.

Glenn Fiedler's 2004 essay "Fix Your Timestep!" formalized the solution that every serious engine now uses in some form. The loop becomes:

Three details carry all the weight, the spiral of death guard.
Without a cap, a single lag spike (a shader compile, a GC pause, a file load) produces a massive frame time, which drives the inner loop to run dozens of simulation steps at once, which takes even longer, which produces an even bigger lag spike next frame. The game freezes. Capping frame time means you accept that the simulation temporarily runs slower than real time during a spike, then catches up gracefully. In practice max frame time is often 0.25 seconds.

before each tick.
This is easy to forget. If you only store current state, you have nothing to interpolate from. You must snapshot the entire relevant state (position, velocity, orientation, animation frame) before mutating it. This implies your simulation state is a plain value type, a struct you can copy, not a mess of pointers into a scene graph., the interpolation parameter.
At the moment of rendering, accumulator contains the leftover time that hasn't been consumed by a full tick yet. Dividing by fixed dt gives a number between 0 and 1 representing where you are between the last committed state and the next. Lerping position by this value produces sub tick smoothness even when the sim runs at 20 Hz and the renderer at 240 Hz.

Why fixed timestep gives you determinism.

A fixed timestep simulation with identical inputs will always produce identical outputs, regardless of what the renderer does. This is not magic, it's a direct consequence of the simulation being isolated from wall clock time. Every tick consumes exactly fixed dt of game time. The renderer's sampling frequency is invisible to the sim.

This property is load bearing for two systems you will encounter as a staff engineer:

Replay systems. If you record the full input stream, every button state, every axis value, tagged to a tick number, you can reconstruct the entire simulation by feeding those inputs to a fresh instance. Dedicated servers do this. Racing games use it for ghost cars. Fighting games use it for training mode playback. The replay is not a video file; it's a compressed log of inputs that the sim re executes. If your sim is non deterministic (variable dt, random without seeded state, platform specific float behavior), replays desync.

Deterministic lockstep networking. In strategy games, tower defense, and traditional fighting games, every peer runs the same simulation. No state is transmitted; only inputs are exchanged. If all peers agree on the input at tick N, they will all reach the same state at tick N+1. Bandwidth is tiny. The tradeoff is latency: you must wait for the slowest peer's input before advancing. Fixed timestep is a prerequisite for this to work at all.

Profiling: knowing where your budget went.

A frame is a budget, and profiling is accounting. At 60 fps your total budget is 16.67 milliseconds. At 30 fps, 33.33 ms. Every system you add is a line item.

The first thing to internalize is that CPU time and GPU time are parallel, not serial. The CPU builds a command list (draw calls, state changes) and hands it to the GPU. Both run simultaneously. The frame finishes when both finish. If your GPU takes 14 ms and your CPU takes 4 ms, you are GPU bound; adding more game logic costs nothing until you push past 14 ms on CPU. If you don't understand this, you will optimize the wrong thing.

The second thing is the present wait. At the end of every frame, the renderer calls some form of swap buffers / present. With vsync on, this blocks until the display is ready. The profiler will show a long "wait" at the end that looks like idle time. It is not idle time, it's time you have already spent and cannot recover. The useful work happens before the present call.

Practical profiling at staff level means:
Sampling over many frames, not one. One frame's profiler output is noise.
Checking both CPU and GPU traces. Unity's Profiler, Unreal Insights, Godot's built in profiler, RenderDoc, and PIX are your instruments.
Identifying the first bottleneck, fixing only that, then profiling again. Fixing the second bottleneck while the first still dominates wastes time.
Never profiling in debug builds. The overhead of assertions, bounds checks, and unoptimized IL can be 5 10x real cost.

Input latency and where the fixed timestep adds it.

Here is something most tutorials skip: the accumulator loop introduces a small, bounded amount of input latency.

Imagine the sim tick rate is 60 Hz (one tick per 16.67 ms) and the render rate is 144 Hz (one frame per 6.94 ms). When a player presses a button, the input is sampled at render time. But input is only processed at the next sim tick. In the worst case, the player pressed the button immediately after a tick completed. The input waits up to a full fixed dt (16.67 ms) before the sim acts on it, and then the resulting state change takes another render cycle to appear on screen, plus display latency, plus the monitor's own pixel response time.

This is why competitive multiplayer games run their sim at high tick rates. CS2's servers run at 64 Hz (roughly 15.6 ms between ticks) with optional 128 Hz for higher tier matchmaking. The lower the fixed dt, the shorter the maximum wait between input and sim response. For a single player platformer, 60 Hz sim is fine. For a reaction time critical shooter, 128 Hz or higher matters.

One refinement is to sample input inside the sim loop rather than outside it, so that inputs pressed during the accumulator's catch up phase are processed at the correct tick rather than deferred to the next one. This shaves a fraction of a tick's worth of latency on average. Some engines do this; many don't bother.

When to deliberately break the fixed timestep rule.

Staff level judgment means knowing not just the canonical pattern but when the canonical pattern is the wrong tool.

Case 1, Simple games without networking or replays.
A mobile puzzle game, a jam entry, a two week prototype. If you never need determinism, adding the accumulator and a full state snapshot costs complexity for no benefit. A clean variable timestep loop with correctly written math is the right call. Know the rule before you break it, but break it consciously.

Case 2, Physics stability with substeps.
Rigid body physics engines sometimes need more substeps at higher forces to prevent tunneling (fast objects passing through thin walls) or constraint explosions. A fixed global timestep is a floor, not a ceiling. You may run the physics solver at a higher frequency than your game logic, common in Unreal's Chaos physics, which supports sub stepping independently of the game tick. This is two nested fixed step loops, each with their own rate.

Case 3, Cross platform floating point non determinism.
If you ship on multiple platforms, true bitwise determinism is very hard to guarantee. x86 and ARM have different FPU behavior. Compiler optimizations like fused multiply add produce different results. If your replay or lockstep system requires bitwise identical output, you either use fixed point arithmetic (integers only, no floats, deterministic by construction) or accept a small per platform desync and build a reconciliation layer. Many modern games take the second path and use rollback netcode (GGPO style) instead of lockstep. Rollback does not require determinism across platforms the same way, it requires only that each client can re simulate its own history consistently, and the server arbitrates disagreements.

Case 4, VR and latency critical rendering.
In VR, dropping a frame causes visible judder and can cause motion sickness. The rendering loop must never block. Some VR engines use asynchronous spacewarp (ASW on Oculus, ATW on older hardware) to synthesize frames when the game misses its deadline, projecting the last rendered frame forward using head pose data. In this world, the rendering rate is more important than the simulation rate. The sim may run at a lower frequency than the render, with the renderer filling in synthesized frames. This is the inverse of the typical desktop pattern.

Case 5, Visual only systems.
Particle emitters, screen space effects, UI animations, and ambient environment details do not need to participate in the deterministic simulation at all. They can use the render delta, the real elapsed time, or even an independent timeline. Moving them out of the fixed step sim reduces the cost of the sim tick and simplifies the state snapshot.

Diagnosing timing bugs.

The core diagnostic skill is mapping a symptom to a timing layer.

"It moves faster on a faster machine." Frame rate dependent code. Something is multiplied by frame count, not time. Search for velocity updates that do not multiply by dt.

"It jitters at high frame rate but is smooth at 60." Fixed timestep without interpolation. The renderer is sampling committed sim state directly. Add the accumulator, snapshot previous state, lerp by alpha.

"It jitters at exactly multiples of the sim tick rate (e.g., 120 Hz is smooth, 144 Hz jitters)." This is a variation of the interpolation bug, but also watch for vertical sync interactions. At 144 Hz with a 60 Hz sim, alpha is not evenly distributed, some frames have nearly identical alpha values, producing what looks like periodic stutter. The fix is still interpolation, but ensure vsync is either off or matched to render rate, not to sim rate.

"It was smooth in development but jitters in the shipped build." Profiling changed the timing. Debug profiler overhead inflated frame times in development and masked the symptom. Profile the release build; find the actual frame budget breach.

"Replay desyncs after 10 minutes." Non determinism in the sim. Look for: unseeded randomness, physics with variable substep counts, time dependent branches (if ), Dictionary or HashSet iteration in non deterministic order (common in C ), platform specific float behavior. Bisect by recording the diverging tick number, then diff sim state at that tick across two runs.

"Multiplayer desyncs only on one peer." Same category, but often caused by one client running a different build or having a different physics material asset with slightly different coefficients. Versioning your simulation assets alongside your code is a production discipline, not a nice to have.

Mentoring others on timing.

At staff level you are not just a practitioner; you are a teacher. Timing bugs are especially hard to mentor around because the fix (add interpolation, separate sim from render) requires restructuring the loop, it's not a local change. Junior developers resist it because it looks like over engineering when their game seems fine on their 60 Hz monitor.

Two framings that land well:

The budget framing. "The frame is a bill you pay at the end. I don't care how you spend it, physics, AI, rendering, but you will pay exactly one bill per frame period, and you cannot borrow from next frame." This makes frame time feel concrete and encourages developers to measure before adding features.

The two trains framing. "Simulation and rendering are two trains on different schedules. The renderer is not allowed to ask the sim to slow down or speed up. The renderer's job is to read the last two known positions of each object and draw where they probably are right now." Once a developer visualizes it as two separate trains, not one train trying to do two jobs, the interpolation code writes itself.

For pull request reviews on timing related code, always check: does this branch multiply by dt correctly? Does it snapshot state before mutation? Is the max frame time cap present? Is input sampled inside or outside the sim tick, and is the choice deliberate?

The Workflow (copy this).

Use this procedure when you encounter or inherit any loop architecture.
Identify what the frame loop does now. Read it in full. Note: is there a fixed timestep? Is there interpolation? Is input sampled before or inside the sim? Write one sentence describing each of: input layer, sim layer, render layer.
Profile at target frame rate and at an uncapped frame rate. Run for 30 seconds each. Record: average frame time, 99th percentile frame time, worst single frame. Do CPU and GPU separately if the profiler supports it.
Classify any jitter you see. Is it periodic (every N frames) or random? Does it correlate with sim tick boundaries? Does it appear only above a certain frame rate? Match the symptom to the diagnostic list above.
Check for frame rate dependent math. Grep for velocity/force updates that do not multiply by dt. Pay special attention to drag, decay, spring, and lerp calls, these are common offenders. per frame is frame rate dependent; is not.
Add or audit the accumulator. Confirm. Confirm: previous state is snapped before each tick. Confirm: alpha is computed and render uses interpolated state.
Decide on sim tick rate deliberately. Is this a competitive game? Consider 120+ Hz sim. Is it a casual mobile game? 30 Hz sim with smooth rendering is fine. Write a comment in the loop explaining the choice and the tradeoffs.
Document non deterministic systems explicitly. If particles, audio timing, or UI animations use real time rather than sim time, mark them with a comment. This prevents future developers from accidentally depending on them for game logic state.
Write one replay test. Record a 10 second input stream. Re run it. Compare final positions. If they differ by more than floating point epsilon, you have a determinism bug. Fix it now or document why you are accepting it.
Set up a frame time budget spreadsheet. List every major system: physics, AI, rendering, audio, networking. Assign a target ms budget to each. Track actuals weekly. This is not optional at staff level, it is how you prevent gradual budget creep.
Communicate the architecture. Write a one page internal doc describing the loop, the tick rate, the interpolation scheme, and any deliberate rule breaks. New team members will touch this code. Give them a map.

Produce the Artifact.

The lesson handle asks you to do three things: diagnose the described bug, justify an architecture, and explain when you'd break the rule. Here is how to build that artifact as a written response you could give in a senior or staff interview, a code review, or a design document.

Scenario: "Our character movement gets jittery at high frame rate. It's fine on a 60 Hz monitor, but at 144 Hz it looks like the character is snapping between positions."

Step 1, State the timing cause precisely.

The symptom is smooth at 60 Hz and jittery at 144 Hz with a snapping quality. This is the classic signature of a fixed timestep simulation without state interpolation.

The simulation is running at 60 ticks per second. The renderer runs at 144 Hz, producing roughly 2.4 frames per sim tick. Because the renderer reads the most recently committed sim state (the last fully computed position), the character's rendered position is frozen between ticks and then jumps at each tick boundary. The monitor samples these jumps faster than one per tick, making the snapping visible. At 60 Hz the render and sim are in lockstep, so the jumps coincide exactly with display refreshes and are invisible.

This is not a physics bug. It is a sampling and presentation bug, the sim produces correct positions, but the renderer is not interpolating between them.

Step 2, Justify the corrective architecture.

The architecture that keeps simulation deterministic while presentation stays smooth is the accumulator loop with state interpolation:
The simulation runs at a fixed tick rate (60 Hz is typical for most games; higher for competitive multiplayer). Every tick advances game time by exactly fixed dt. This makes the sim deterministic: given the same input stream, the sim produces the same sequence of states regardless of render rate, hardware, or frame spikes.
The renderer runs as fast as the hardware allows (or as fast as vsync permits). Before rendering, it computes, which is the fractional progress between the last completed sim tick and the next one. It then lerps every rendered object's position (and rotation, and any other visible property) between its state at the previous tick and its state at the current tick.
The simulation state must exist as two copies: previous state and current state. Before each sim tick, previous state is overwritten with current state. The lerp always has both endpoints.

This architecture decouples the two concerns. The sim sees only fixed dt increments, it is immune to frame rate variation. The renderer sees a smooth continuous interpolation, it is immune to sim tick boundaries. A 240 Hz monitor with a 20 Hz sim would look perfectly smooth because every rendered frame would sample a slightly different alpha value.

The determinism enables replay systems (record the input stream per tick, replay it identically) and deterministic lockstep networking (all peers run the same sim; only inputs are transmitted).

Step 3, When to deliberately break this rule.

The fixed timestep interpolation architecture is not always the right answer. You would break it in the following situations, and you would do so on purpose and with documentation:
Simple games with no networking or replay requirements. A game jam entry, a mobile idle game, a linear story game. The complexity cost of the accumulator and state snapshot is not justified. Use a clean variable timestep loop with correctly written math.
When you need physics substeps for stability. If you have fast moving objects that tunnel through thin walls, the physics solver may need to run at 120 Hz internally even if the game tick is 60 Hz. You run two nested loops with different rates. The outer loop is still fixed; the inner physics loop subdivides further. This is not breaking the rule, it is applying it at two levels.
When cross platform bitwise determinism is impossible. If your game ships on x86 and ARM, or uses a language runtime that doesn't guarantee float behavior, replays and lockstep will desync. The right response is either to switch to fixed point arithmetic (integers only, guaranteed determinism) or to accept non determinism and use rollback netcode instead of lockstep. Rollback does not require all peers to produce identical floats, it requires each client to be consistent with itself and the server to arbitrate.
In VR or latency critical contexts. The render loop in VR must never block. If the sim tick causes a frame miss, the headset synthesizes frames (ATW/ASW), which can look worse than a lower quality but on time frame. Some VR games decouple the sim to run asynchronously from the render entirely, accepting occasional state lag for guaranteed render delivery.
For visual only systems. Particles, ambient weather, screen space effects, and UI animations do not belong in the deterministic sim. They can safely use render time or real time. Keeping them out of the sim reduces the snapshot cost and simplifies state management.

This is your artifact. A technical interviewer or a senior code reviewer who reads it will see: you know the mechanism, not just the symptom; you can name the architecture by its components; you know when the pattern is wrong as well as when it is right. That is the difference between senior and staff.

Pitfalls.
Forgetting to snapshot previous state before mutating current state.
Without the snapshot, you interpolate between current and current, which equals current, and jitter returns. The symptom looks identical to not having interpolation at all.
Fix: Treat "copy current into previous" as the mandatory first line of every sim tick, enforced by code review checklist.
Omitting the spiral of death guard (max frame time).
A single lag spike drives the inner loop to run many ticks, extending the frame, causing a larger spike, until the game hard freezes. This shows up under load (asset streaming, shader compilation, GC) but not in profiling.
Fix: Add before the accumulator. Accept that the game slows down temporarily during spikes instead of freezing.
Lerping rotation with lerp instead of slerp.
Linear interpolation of Euler angles or quaternion components produces incorrect results for large angular differences. The character appears to shrink or flip during interpolation.
Fix: Use spherical linear interpolation (slerp) for all rotation interpolation. Most math libraries provide it.
Interpolating things that should not be interpolated.
Physics triggers, hitboxes, damage zones, these must be checked against the authoritative sim state, not an interpolated render state. A bullet that appears to hit a wall at alpha 0.6 might have actually passed through it at the last tick.
Fix: Interpolation is strictly a rendering concern. All game logic reads from current state. Only the draw call reads from the interpolated render state.
Using Time.deltaTime inside a fixed update callback.
In Unity, FixedUpdate runs at a fixed rate, but Time.deltaTime inside it returns the render frame delta, not Time.fixedDeltaTime. Using it produces wildly wrong physics forces.
Fix: Inside FixedUpdate, always use Time.fixedDeltaTime. Set a linter or code review policy to flag Time.deltaTime inside fixed update methods.
Profiling in development/debug builds and shipping with those numbers.
Debug builds can be 3 10x slower than release builds due to IL interpretation, bounds checks, and profiler hooks. A system that takes 2 ms in development might take 0.3 ms in shipping. Decisions made on debug numbers waste engineering effort.
Fix: All performance budgeting decisions are made against profiled release builds. Development profiling is for relative comparisons, not absolute numbers.
Setting the sim tick rate once and never revisiting it.
A game designed at 60 Hz sim with no networking might ship as a competitive title requiring 128 Hz. Retrofitting tick rate changes into a shipped codebase is painful.
Fix: Expose the sim tick rate as a named constant or config value from day one. Verify that all sim math is parameterized on fixed dt, not hardcoded to a specific value. Changing the constant should be a one line edit.
Treating all systems as belonging to the sim.
Particle effects, ambient sound triggers, and cosmetic animations do not need determinism. Putting them in the fixed sim inflates the snapshot cost and complicates state management for no gameplay benefit.
Fix: Audit each system: does its output affect game outcomes? If not, run it on render time. Keep the sim small and fast; keep the sim snapshot shallow.

Terms Used.
Fixed timestep, A loop design where the simulation always advances by exactly the same duration (fixed dt) per tick, decoupling sim accuracy from render rate.
Accumulator, A running total of unspent real time. Each frame adds elapsed real time to the accumulator; each sim tick subtracts fixed dt. The remainder drives the interpolation alpha.
Alpha (interpolation parameter), A value between 0 and 1 representing fractional progress between the last committed sim state and the next. Computed as.
State interpolation, The act of blending between previous state and current state by alpha to produce a smooth render state between discrete sim ticks.
Previous state / current state, Two snapshots of simulation relevant data (positions, velocities, orientations). The sim always writes to current state; previous state is a snapshot taken just before each tick begins.
Spiral of death, A failure mode where a lag spike causes many catch up sim ticks, which extends the frame, which causes a larger lag spike, until the game freezes. Prevented by capping frame time.
Max frame time cap, An upper bound on how much real time a single frame is allowed to contribute to the accumulator. Typically 0.25 seconds.
Determinism, The property that a simulation produces identical output for identical input, regardless of hardware, render rate, or external timing. Required for replays and deterministic lockstep.
Deterministic lockstep, A multiplayer architecture where all peers run the identical simulation; only inputs are transmitted over the network. Requires determinism across all peers.
Rollback netcode (GGPO style), A multiplayer architecture where each client predicts ahead, speculatively runs future frames, and rolls back and re simulates when an authoritative input arrives that differs from the prediction. Does not require cross platform bitwise determinism.
Fixed point arithmetic, Representing numbers as integers with an implicit decimal scale (e.g., integers in units of 1/1000). Deterministic across all platforms because there are no floating point rounding differences.
Lerp (linear interpolation), Blend between value A and value B by a factor t. Correct for positions; incorrect for rotations (use slerp).
Slerp (spherical linear interpolation), Interpolation along the shortest arc between two orientations. Required for correct rotation blending.
Frame budget, The total milliseconds available per frame at a target frame rate. At 60 fps, 16.67 ms. All CPU and GPU work must fit within it.
GPU bound / CPU bound, A frame is GPU bound if the GPU finishes after the CPU; CPU bound if the CPU finishes after the GPU. Optimization should target the slower side.
Present wait, The time spent at the end of a frame waiting for the display to accept the next buffer (vsync). Appears as idle time in profilers but is wall clock time spent.
Input latency, The delay between a physical input event and the corresponding visual change on screen. Composed of: input sampling delay, sim tick wait, render delay, display latency.
Sub stepping, Running a sub system (typically physics) at a higher tick rate than the game loop, subdividing each game tick into multiple solver steps for stability.
Asynchronous spacewarp (ASW) / Asynchronous timewarp (ATW), VR runtime features that synthesize frames by projecting the last rendered frame forward using head pose data when the game misses its frame deadline.
Replay system, A game feature that records the input stream per sim tick and re executes it through the deterministic simulation to reproduce past gameplay exactly.
Frame rate dependent code, Any logic that produces different results depending on how many times per second it runs, even when multiplied by delta time. Common in exponential decay, drag, and spring calculations.

Going Deeper.

Practice before you leave this rung:
Implement the full accumulator loop from scratch in any language. Write a test that runs the loop at three different simulated render rates (30, 60, 144) and verifies that the character reaches the same position (within epsilon) after 5 seconds of identical input. If they differ, you have a frame rate dependent bug; find and fix it.
Add state interpolation. Render to a string or a CSV. Confirm that the rendered position advances smoothly even between sim ticks. Plot the rendered positions at 144 Hz against the sim positions at 20 Hz, you should see the rendered values tracing a smooth curve through the step function.
Implement a minimal replay: record the input stream for 3 seconds, replay it, compare the final position. If the replay desyncs, add a seed to any random calls and document what else needs to be deterministic.
Profile a real project you own (not a toy). Find the three most expensive CPU systems and the most expensive GPU pass. Write down their current ms cost and their acceptable budget. Track them again in two weeks.
Mentor one other person through the jitter bug diagnosis. Explain the two trains framing. Watch where they get confused, that confusion will teach you where the concept is under explained, and you will never have trouble explaining it again.

Reading and reference:
"Fix Your Timestep!" by Glenn Fiedler (gafferongames.com), the canonical source for the accumulator pattern. Read the original, not a summary.
"Game Networking" by Glenn Fiedler, the series that follows, covering determinism, lockstep, and the move to prediction/rollback.
"Understanding Unity's Fixed Update vs Update" (Unity blog), Unity specific but the concepts generalize.
"Latency Compensating Methods in Client/Server In game Protocol Design and Optimization" by Yahn Bernier (Valve), the foundational paper on input latency and prediction in networked games.

This is the final rung. You have climbed from a blank screen to a running game loop, through input, physics, cameras, and state management, and now you understand the timing architecture that holds all of it together. The next stage of growth is not a rung, it is becoming the person who sets the rungs for others.

That means: writing the design documents that frame the problem before the code starts. Reviewing pull requests for frame rate dependence and budget assumptions, not just correctness. Building profiling dashboards so the whole team can see the budget in real time. Mentoring junior developers through the two trains mental model until they carry it without thinking.

Mastery in game development is not a state you arrive at. It is a posture you maintain, staying curious about why a number moved in the profiler, treating every stutter as a data point, and bringing the people around you up the ladder with you. The frame is a budget, the budget is a commitment, and the commitment is to the player on the other side of the screen who deserves sixty honest milliseconds.


Part 15. Debug.

Game Development Fundamentals: Debugging at Staff Level.
The loop fails in the dimension you cannot see, time. This is how a staff engineer corners bugs that live between frames, only reproduce on someone else's hardware, and vanish the instant you attach a debugger.

Ordinary software fails in space: a wrong value, a null pointer, a branch not taken. The game loop fails in time. The value is right, the logic is right, and the game is still wrong, because it ran at the wrong rate, sampled input a frame too late, or took one step where it should have taken four. A breakpoint, the classic weapon, is nearly useless here: the moment you pause, dt balloons to several seconds, the accumulator floods, and you have destroyed the very timing you were trying to observe. Debugging the loop is therefore less about stepping through code and more about instrumenting time and making the invisible visible. This playbook assumes you have the instruments from tools.md already wired in, because, as that guide insists, the incident is not the time to add them.

How this layer fails.

The loop has a characteristic bestiary. Learn to recognize the species on sight:
Frame rate dependence (Rung 5). Something moves, spawns, or drains at a rate tied to frames instead of seconds, a per frame that never got its dt multiply. Symptom: the game is twice as fast on a 144 Hz monitor, half speed on a 30 FPS machine. The logic is flawless; the unit is wrong.
Timestep pathology (Rung 6). The accumulator, the fixed step, and the render rate disagree. Sub species: the spiral of death (each update takes longer than the step, the accumulator grows without bound, the game grinds to slow motion and never recovers); jitter from missing interpolation (the sim is fine but presentation snaps between discrete sim positions); and large dt tunneling (a frame spike makes dt huge, and a fast object teleports through a wall in one step).
Input timing bugs (Rung 4). The edge vs level confusion in its many disguises: a jump that fires every frame the key is held, a press that lands between polls and is lost, a just pressed flag that isn't cleared and fires twice, input sampled after the update so it's always one frame stale.
Clear/draw order bugs (Rung 3). Ghost trails (forgot to clear the framebuffer), objects drawn a frame behind (drew before updating), or the y down convention fighting your math class instincts so everything moves the wrong way vertically.
State machine leaks (Rung 9). The game is in two states at once, or stuck between them, paused but still simulating, game over but still reading movement input, a transition that fires twice. Usually a tangle of boolean flags standing in for an explicit state machine.
Determinism drift (Rung 10). A simulation that was supposed to be reproducible isn't, a replay diverges, two networked clients desync, because something read wall clock time, un seeded randomness, or hardware specific floating point where it should have read only recorded inputs.
Budget overrun stutter (Rung 10). The frame occasionally blows its 16.6 ms, a GC pause, an asset streaming in, a spawn storm, and the smooth average hides a periodic pothole.

The triage sequence.

The first fifteen minutes, in order, and why the order:

First: read the frame time graph, not the FPS number. Before you form any theory, you need to know which kind of failure you are in, and the frame graph's shape sorts them instantly. A flat line at the target with correct behavior means your bug is logical, not temporal, stop looking at timing. A jittery line or periodic spikes means a budget/stutter problem. A line pinned at double the target time means a missed v sync. A steadily climbing staircase means something is leaking or growing. You look here first because it eliminates entire branches of the search tree in one glance, and because looking anywhere else first means you might spend twenty minutes profiling frames that were never slow.

Second: turn on the debug overlay and confirm the numbers match the picture. Now that you know the category, check whether world state agrees with what's on screen. Is the player's coordinate what you'd expect? Is the active game state name right? Is dt sane, or is it spiking? This is where frame rate dependence and state machine leaks expose themselves, the position is drifting at a rate that tracks your monitor, or the state says "GameOver" while the player is still moving. You do this second because it's nearly free and it converts a vague "it's wrong" into "this specific number is wrong."

Third: reproduce it deterministically before you touch the code. If the bug is intermittent, and loop bugs love to be intermittent, capture an input recording now, while it's happening, so you can re run it on demand. You do this third, before any fix attempt, because the single most expensive mistake in loop debugging is to start changing code against a bug you can only trigger by luck. Every change you make is then unfalsifiable: did it fix the bug, or did the bug just not happen this time? A deterministic reproduction is what makes every later step actually mean something.

The discipline underneath the order: categorize (frame graph) becomes localize the symptom (overlay) becomes lock down reproduction (replay), and only then form and test hypotheses. Rushing to a fix before you can reliably reproduce is how you spend an afternoon "fixing" a bug that was never fixed.

Localizing the fault.

The search space in a game loop has two axes, which system and which frame, and you cut each in half differently.
Bisect the frame, not just the code. Because everything happens inside three phases (read, update, draw), you can localize a bug to a phase faster than to a line. Is the wrong value already wrong before draw, or does draw make it wrong? Log or overlay the suspect value at the end of update and again at the start of the next frame. If it's correct after update and wrong on screen, your bug is in render or draw order (Rung 3). If it's already wrong after update, render is innocent, descend into update.
Bisect systems by disabling them. The update phase is a stack of systems, physics, AI, movement, collision. Turn them off one at a time (or better, turn them all off and add back one at a time). The frame that the bug returns names the guilty system. This is far faster than reasoning about interactions, and it works precisely because the loop's phases are separable.
Bisect time with the replay. With a deterministic recording, you can step to the exact frame the bug appears and inspect state on that frame and the one before. This collapses "sometime during this run" down to "frame 814," and a single frame window is small enough to read by hand.
Bisect the timestep itself. For "behaves differently on different hardware" bugs, artificially force the frame rate, cap it low, uncap it high, and watch whether the bug tracks the rate. If it does, you've confirmed frame rate dependence and narrowed it to code that scales with frames instead of seconds. If it doesn't, timing is exonerated and you look elsewhere.
Bisect determinism by varying render rate. If a replay drifts, change only the render rate and re run. A correctly decoupled sim (Rung 6, Rung 10) produces identical simulation results regardless of how often you draw. If it drifts, something in your simulation is reading presentation side data, frame count, wall clock, and you've narrowed the leak to whatever changed.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each:

The spiral of death. Update takes longer than the fixed step, so the accumulator drains slower than it fills; next frame there's even more to process, which takes even longer, and the game collapses into permanent slow motion. It's a nightmare because it's a feedback loop, once started, it feeds itself, and adding a print statement makes it worse. Corner it by instrumenting the accumulator: watch how many fixed steps run per frame. One or two is healthy; a number that climbs every frame is the spiral. The fix is architectural, not a patch, cap the maximum steps per frame (accept that the game slows rather than freezes) and, separately, find why a single update exceeds the step, because the cap is a safety net, not a cure.

The high frame rate heisenbug. "Movement is smooth at 60 but jittery at 144." Maddening because faster hardware makes it worse, which is backwards from every other performance bug, and because it often vanishes when you attach a profiler (which slows the frame rate back down). This is the canonical Rung 10 bug, and the answer is almost always that simulation and presentation are not properly decoupled: either physics is integrating with variable dt in a way that isn't dt stable, or the renderer is interpolating between the wrong pair of simulation states, or the accumulator cap is too aggressive. Corner it by forcing the sim to a fixed step and confirming the jitter tracks render rate, then checking the interpolation is reaching back to the previous sim state, not forward.

The between frames input drop. A press that lands and releases entirely within one frame's gap between polls simply never existed as far as your loop is concerned. It's a heisenbug of the cruelest kind, the player knows they pressed it, and your logs show nothing, because the event was gone before you looked. Corner it by moving detection off level triggering (is the key down now) onto edge capture at the OS event boundary, so a press and release is latched even if it didn't survive to poll time, and by tracing input right where it crosses into the frame, so "never arrived" and "arrived but misread" become distinguishable.

Large dt tunneling. A frame hitches, a debugger pause, an asset load, an alt tab, dt becomes enormous, and in that one giant step a fast moving object leaps clean through a wall the collision code would have caught at any normal step size. It's a nightmare because it only happens on the worst frames, which are the hardest to reproduce, and because it looks like a collision bug when it's really a timestep bug. Corner it by capping dt to a sane maximum (Rung 5) so a hitch can never produce a physically impossible step, the game visibly stutters instead of the object teleporting, which is the right trade, and by preferring the fixed timestep (Rung 6), which bounds step size by construction.

Determinism drift / desync. Two clients, or a recording and its replay, start identical and slowly diverge until they're playing different games. Brutal because the divergence is often microscopic at first, a single least significant bit difference in a float, and compounds silently over thousands of frames before it's visible, so the symptom appears far downstream of the cause. Corner it by binary searching the frame of first divergence: log a cheap checksum of world state each frame on both runs, find the first frame the checksums differ, and inspect only that frame. The cause is always the same family, un seeded randomness, wall clock reads, iteration order over an unordered collection, or cross platform float differences, and the first divergence frame points straight at which one.

False trails.

Symptoms in this domain reliably send people at the wrong cause:
"The graphics are lagging" is usually not a rendering bug. Sluggish, unresponsive feeling movement sends people to the renderer, but the cause is far more often input sampled a frame late, an accumulator problem making the sim stutter, or update order issues. The renderer is faithfully drawing a world that was already wrong. Check the sim and input timing before you touch draw code.
"It's slow, so I'll optimize the thing I think is slow." The whole of Rung 10 is a warning against this. The function you assume is the hot path is, measured, almost never the one eating the frame. Optimizing it feels productive and moves nothing. Profile first; the widest band is rarely where your intuition pointed.
A high FPS number that "proves" performance is fine. The average is comfortable and the game still feels like a pothole every second, because the average is hiding periodic spikes. FPS reassures you while the frame time graph would have shown the truth. Never accept the average as evidence of smoothness.
"The collision detection is broken" when objects pass through walls. Tunneling looks exactly like a collision bug and invites you to rewrite correct collision code. But if it only happens after a hitch or on slow hardware, the collision math is fine, the step size got too big. It's a timestep bug in a collision costume.
"It's fine on my machine, so their report must be exaggerated." Frame rate dependence and determinism bugs are, by definition, invisible on the developer's hardware. Your smooth machine is not evidence; it's the reason you can't see the bug. Reproduce on the reported configuration or via a recording from it.
Blaming your logic for an input bug that lives at the boundary. A jump that doesn't fire sends people combing through movement and state machine code, when the press never crossed into the frame, or crossed as held instead of just pressed. Trace input at the boundary before you suspect anything downstream of it.

When to stop debugging.

Root causing a timing bug can swallow days, and there is a point where a staff engineer stops digging and stabilizes instead. Reach for mitigation first when: the bug is degrading a live experience right now and every minute spent root causing is a minute of players affected; the reproduction is rare enough that root causing will be slow but the symptom has a cheap containment (cap dt, cap accumulator steps, disable the one system whose bisection you already narrowed to); or you're pre ship and the calendar (Rung 9's cut to ship discipline) says a stabilized game beats a perfectly understood one that misses the window.

The staff move is that mitigating and root causing are sequential, not exclusive, you stabilize first to stop the bleeding, then root cause after from a calm position. But stabilizing carelessly destroys the evidence you'll need for the real fix. So preserve as you mitigate:
Capture the reproduction before you change anything. Save the input recording that triggers it. That recording is your entire investigation preserved in amber, you can re run it against the fix later to prove the root cause is actually gone, which a symptom that merely "stopped happening" never proves.
Contain at the safety net layer, not the logic layer. Capping dt or capping accumulator steps stabilizes the symptom (no more tunneling, no more permanent slow motion) without touching the system that's actually misbehaving, so the underlying bug is still reproducible for later study, just no longer catastrophic. That's the difference between a mitigation and an accidental cover up.
Write down the frame graph's shape and the overlay values at the moment of failure. A screenshot of the spike and the state readouts costs seconds and preserves the temporal fingerprint that a stabilized build will no longer show you.
Mark the mitigation as a mitigation. A dt cap added in a fire is a safety net, not a cure, and the next engineer (or you, in six months) needs to know the real bug is still lurking underneath it. An honest note is the difference between a deliberate trade and a forgotten landmine.

See also.
Tools, the instrument panel this playbook assumes is already wired in.
Concepts ladder, the ten rungs whose failure modes this playbook catalogs.
The Frame as a Budget (L10), the master level lesson on decoupling, determinism, and diagnosing timing bugs.
Game Performance Optimization, deeper on budget, profiling, and stutter.
Game Architecture, making simulation/presentation decoupling structural.
Debugging, the general discipline of systematic fault finding.


Part 16. Tools.

Game Development Fundamentals: Tools.
The staff engineer's instrument panel for the loop, how you see time, input, and state that are otherwise invisible, and what each instrument refuses to tell you.

Everything in this guide is about time you cannot see with your eyes. The loop spins 60 or 144 times a second; a frame is over in 16 milliseconds; input arrives, gets sampled, and vanishes. You cannot debug what you cannot observe, and the naked eye observes almost none of it. The instruments below are how a staff engineer makes the loop legible, turning "it feels laggy" and "it's janky on my machine" into numbers you can point at. None of these are exotic. They are the frame graph, the debug overlay, the profiler, the deterministic replay, and the input trace, the same five things whether you rolled your own loop (Rung 2) or you are sitting inside Unity, Godot, or Unreal (Rung 8).

The toolbox at a glance.

Core tools, deeply.

The frame time graph, your primary instrument.

What it is. A rolling plot of how many milliseconds each frame took, drawn as a strip of bars or a line over the last few hundred frames. Every engine ships one; if you rolled your own loop, you draw it yourself from the same dt you already measure in Rung 5. Note the emphasis: the frame time graph, in milliseconds, not the FPS number.

How a staff engineer actually uses it. The tutorial move is to glance at the FPS counter, see "60," and move on. That is the trap. FPS is an average, and averages hide exactly the thing that ruins games: inconsistency. A game that runs 60, 60, 60, 8, 60, 60 averages to a comfortable looking number and feels like a pothole every second. You read the frame time graph instead, and you read it for flatness, not height. A flat line at 16.6 ms feels better than a jittery line that occasionally dips below it. You are hunting for spikes (single tall bars, a stutter), for a staircase (the line stepping up as something leaks or grows), and for a hard ceiling (the line pinned flat at 16.6, you are v sync locked and have headroom, or pinned at 33.3, you missed v sync and the display halved your rate). The shape tells you which of those three stories you are in before you open a single other tool.

One power move. Correlate the spike with what the frame was doing. Get the frame graph and your debug overlay on screen together, then reproduce the stutter and freeze frame (most engines let you pause and step). The tall bar lines up with "42 enemies spawned this frame" or "asset streamed in" or "GC ran." You have gone from "it stutters sometimes" to "it stutters on the frame where X happens" in under a minute, and that phrasing is 80% of the fix.

Its blind spot. The frame time graph tells you that a frame was slow and how slow. It tells you nothing about why, it cannot see inside the frame. A 40 ms bar looks identical whether physics blew up, the GPU stalled, or the OS descheduled your thread. For the "why" you have to descend into the profiler. Treat the frame graph as the smoke alarm, not the fire map.

The on screen debug overlay, world state made visible.

What it is. Text and shapes you draw on top of the game, every frame, straight from live world state: the player's exact x/y (Rung 3), current velocity, the active game state name (Menu/Playing/Paused, Rung 9), the entity count, dt, and whatever else you are currently suspicious of. Plus visual overlays: collision boxes, velocity vectors, the origin and axes.

How a staff engineer actually uses it. The tutorial uses print and reads the console. That fails here for a specific reason: the loop produces 60 lines a second and scrolls your console into a useless blur, and worse, the number you care about is the one paired with the frame you are looking at. The overlay solves both, the value sits on screen next to the thing it describes, updating in lockstep with the render. The staff habit is to make the overlay cheap to toggle and cheap to extend: a single key flips it on, and adding a new readout is one line. Because when you are chasing "the player sometimes lands one pixel inside the wall," you want to see the collision box and the exact y coordinate rendered on the sprite, in the same instant, not reconstruct them from a log after the fact.

One power move. Draw the invisible convention. Rung 3's y down coordinate system and Rung 4's held vs just pressed distinction are the two things beginners get wrong most, and both are invisible in normal rendering. Draw the origin, draw the axes with their direction, and draw each tracked key as HELD / PRESSED / RELEASED changing color per frame. A whole class of "why is it moving the wrong way" and "why did it fire twice" bugs becomes obvious the instant the convention is on screen.

Its blind spot. The overlay shows you this frame's state, live. It has no memory. A value that flickers wrong for a single frame, a velocity that spikes for one update and recovers, is gone before your eye catches it. The overlay cannot answer "what was this value three frames ago when the bug started." For history you need a trace or a replay you can step through.

The profiler, where the frame budget actually goes.

What it is. A per frame breakdown of time spent, either sampled (the profiler interrupts periodically and notes what's running) or instrumented (you or the engine wrap named sections, "physics," "AI," "render submit", and it sums them). Every mainstream engine has one built in; standalone CPU and GPU profilers exist for from scratch work.

How a staff engineer actually uses it. The tutorial reflex is to guess where time goes and start optimizing the thing you assume is slow. This is Rung 10's core discipline inverted: measure, don't guess. You open the profiler only after the frame graph has pointed you at a specific bad frame or a steady ceiling, and you read it top down, find the single widest band and ignore everything else, because a 3% function is never your problem when a 60% one is sitting right above it. The staff move is to know which side of the fence you are on first: are you CPU bound (the frame is full of your logic) or GPU bound / draw bound (your CPU finishes early and sits waiting for the GPU to swap buffers)? Those two diagnoses lead to opposite fixes, one says "cut simulation or draw call count," the other says "the CPU work is free, stop optimizing it." Rung 7's point about texture atlases and draw call boundaries is exactly a draw bound fix; it does nothing for a CPU bound frame.

One power move. Profile a representative worst case, not an idle title screen. The frame budget only matters when it is under pressure, spawn the horde, load the busy level, then profile. Optimizing the calm frames is measuring the wrong thing; the game never stutters when nothing is happening.

Its blind spot. A profiler shows you where time is spent inside a frame, but it flattens causation across frames. It will faithfully report that garbage collection ate 12 ms this frame; it will not tell you that the allocations causing it were made three frames ago in a completely different system. It also perturbs what it measures, instrumentation adds overhead, and a heavy profiler can hide or invent a timing bug. Confirm findings against the lighter weight frame graph before you trust them.

Deterministic replay, the reproduction machine.

What it is. A recording of the inputs (and the initial state and seed) rather than the output, such that replaying the same inputs into the same fixed timestep simulation reproduces the run exactly. This is the practical payoff of Rung 6's fixed timestep and Rung 10's determinism: same inputs plus same steps equals same result, every time.

How a staff engineer actually uses it. The tutorial thinks of replays as a feature, killcams, ghost racers. A staff engineer thinks of them as a debugging superpower. The single hardest thing about a timing bug is making it happen again; a deterministic replay converts "it happened once, I think, maybe when I dashed" into a file you can re run on demand and step through frame by frame with the overlay on. It is also the substrate for bisection (below) and the honest test of whether your simulation is actually decoupled from presentation, if a replay drifts when you change the render rate, your sim is secretly reading wall clock or frame count somewhere it shouldn't.

One power move. When a tester reports an intermittent bug, ship them a build that records inputs in the background and have them send the recording, not a description. You get byte exact reproduction instead of "it was kind of laggy near the boss."

Its blind spot. Determinism is fragile and the replay only reproduces what the simulation actually consumed deterministically. Anything that reads outside the recorded inputs, real wall clock time, un seeded randomness, floating point results that differ across CPUs or compilers, thread scheduling order, breaks the guarantee, often silently. A replay that works on your machine and drifts on another is not a failed tool; it is the tool correctly telling you your simulation is not as deterministic as you believed.

The input trace / state inspector, what the outside world actually delivered.

What it is. A per frame log or on screen strip of what the input layer produced: which actions were held, which were just pressed this frame (Rung 4's edge trigger), what sat in the input buffer, and, crucially, anything that was dropped or coalesced before your update saw it.

How a staff engineer actually uses it. The tutorial trusts the input API and blames its own logic. But input is the one place the outside world crosses into your loop, and the bug is often upstream of your code, a press that landed between polls, an event the OS coalesced, a controller poll that ran after the update instead of before. The staff move is to trace input at the boundary, right where it enters the frame, so you can tell in one glance whether "the jump didn't fire" means the press never arrived, arrived but was read as held instead of just pressed, or arrived fine and your state machine ate it. Those are three different bugs wearing the same costume.

One power move. Log input against the frame number, then line it up with the deterministic replay. "Press registered on frame 812, jump fired on frame 814" turns a vague responsiveness complaint into a measured two frame latency you can attribute, sampling order, buffering, or render lag, and fix at the right layer.

Its blind spot. An input trace shows you what your loop received; it cannot see the latency before the boundary, the milliseconds inside the USB stack, the OS event queue, the wireless controller radio, or the display's own processing. When the trace says input was perfect but the game still feels laggy, the latency is living outside your loop, and no amount of staring at the trace will show it. That requires end to end measurement (high speed camera on button to pixel, or a hardware latency tool), which is a different instrument entirely.

Choosing under pressure.

Reach for the right instrument first, the wrong first move burns the most time:
"It's janky / stuttery." Frame time graph first, always. Read it for spikes vs. ceiling vs. staircase. Only descend into the profiler once the graph has named a specific bad frame. Jumping straight to the profiler means profiling frames that were fine.
"It runs at the wrong speed, too fast, too slow, or slow motion." dt / accumulator instrumentation first. This is almost always a Rung 5 or Rung 6 bug: a hardcoded per frame speed, a missing dt multiply, or an accumulator in the spiral of death. The frame graph looks fine here because the frames aren't slow, the simulation math is wrong.
"The controls feel unresponsive or wrong." Input trace first, at the boundary. Establish whether the input even arrived and how it was classified (held vs. just pressed) before you touch your movement or state machine code. Most of these bugs are read as gameplay logic bugs and are actually input layer bugs.
"It works on my machine but not theirs." Deterministic replay first, get the exact reproduction, then the frame graph on the target hardware. This is a hardware timing or determinism story, and you cannot debug it from your own smooth machine no matter how long you stare.

Setup that pays rent.

The staff move is that the incident is not the time to add the instrument. Wire these in early, when the loop is calm, so they are already there when it isn't:
A toggleable debug overlay and frame time graph from day one. Bind them to a key, draw them from the dt and state you already have. The cost is an hour now; the payoff is that when something feels wrong three months in, you press a key instead of stopping to build observability under pressure.
A fixed timestep simulation you can trust (Rung 6), kept honest. Determinism is not free, it is a property you have to actively protect. Route every source of nondeterminism (randomness, time) through seeded, recordable channels from the start. Retrofitting determinism onto a sim that reads wall clock in forty places is a rewrite; building it in is a discipline.
Input recording wired in behind a flag before you ship a single test build. The first intermittent bug a tester hits is the one you most want a byte exact reproduction of, and you cannot record it after the fact. Have the recorder ready before testers ever touch it.
Named profiler sections around your major phases (input, update, physics, AI, render). When the frame graph spikes, you want the profiler already reporting in your vocabulary, "AI," "physics", not an anonymous wall of function names. Naming the phases while you build them costs nothing; adding them mid incident means reading the profiler blind.
A worst case test scene you can load on command. The budget only matters under load. Keep a "stress" scene, max entities, busiest level, so you can profile pressure on demand instead of trying to manufacture it during a fire.

See also.
Debugging at Staff Level, the playbook that puts these instruments to work on real failures.
Concepts ladder, the ten rungs these tools serve; every instrument here maps back to a rung.
Game Performance Optimization, where the profiler and frame budget go deep.
Game Architecture, how simulation/presentation decoupling becomes a durable structure.
Profiling & Benchmarking, the general discipline of measuring before you optimize.


Part 17. Dictionary.

Game Development Fundamentals, The Loop, Input, and First Playable, Dictionary.

A plain English glossary of every term a learner encounters across the ten rungs of this ladder, from the basics of what a game loop is through rendering, input, timing, engines, and shipping a first playable.

A.

Accumulator pattern, A technique used in fixed timestep loops where elapsed time is added to a running total (the accumulator) each frame, and the simulation is stepped forward in fixed size chunks until the accumulator is exhausted. Leftover time carries into the next frame, preventing lost time and keeping the simulation stable.

Action mapping, Binding a physical input (e.g., the spacebar or left mouse button) to a named in game action (e.g., "jump" or "fire"). Decoupling the action name from the raw input makes it straightforward to support remapping and multiple input devices.

Animation frame, One image in a sequence of images that, when displayed in order at sufficient speed, produces the illusion of motion for a sprite or character. In a sprite sheet, animation frames are typically arranged in a row or grid.

Asset, Any data file loaded by a game at runtime: textures, audio clips, fonts, level data, scripts, and so on.

Asset loading, The process of reading asset files from disk (or memory) and converting them into a runtime usable form, such as uploading a texture to the GPU or decoding audio into a sample buffer. Assets may be loaded upfront at startup or streamed on demand.

Asset pipeline, The toolchain that transforms raw source files (e.g., a Photoshop PSD or Blender.blend) into engine ready formats (e.g., a compressed texture atlas or a binary mesh). It may include import steps, compression, atlas packing, and validation.

B.

Blocking input, An input reading approach where the program waits (halts execution) until the player provides input before continuing. Suitable for turn based games but incompatible with real time loops, which must keep running whether or not the player acts.

Build / export, The process of compiling a game project into a standalone distributable form for a target platform (Windows.exe, web bundle, Android APK, etc.). Engines typically provide a one click export step that packages assets and the runtime together.

C.

Canvas, In the context of 2D game rendering, the drawable surface (often backed by a framebuffer) onto which the current frame's pixels are written. In web game development, this term specifically refers to the HTML element.

Capping delta time, Clamping an unusually large delta time to a maximum value (e.g., 250 ms) so that a single bad frame (caused by a debugger pause, OS hiccup, or tab switch) does not cause objects to teleport huge distances. The tradeoff is that the simulation temporarily runs in slow motion rather than flying forward.

Clearing the screen, Erasing (filling with a background color or black) the framebuffer at the start of each render phase so that the previous frame's image does not bleed through. Skipping this causes a "ghost trail" where moving objects leave smears.

Coordinate system, A mathematical framework for describing positions in space using numbered axes. In 2D games, the two axes are typically labeled X (horizontal) and Y (vertical).

Cut features / scope cutting, Deliberately removing planned content or mechanics before a release to meet a deadline or keep a project shippable. A core skill in game production; cutting well is what separates a finished game from an unfinished one.

D.

Delta time (dt), The elapsed time between the start of the previous frame and the start of the current frame, usually measured in seconds (e.g., 0.016 s at 60 FPS). Multiplying movement speeds by dt makes motion frame rate independent.

Determinism, The property of a simulation producing identical output every time it runs from identical input and initial state. Fixed timesteps help achieve determinism; variable timesteps make it nearly impossible because floating point results differ with different step sizes.

Draw call, A command sent from the CPU to the GPU instructing it to render a specific piece of geometry (mesh, sprite quad, etc.) with a given texture and shader state. Minimizing draw calls is a common performance optimization because each one carries CPU side overhead.

E.

Edge triggering, Responding to an input event only at the moment a key transitions from one state to another (pressed or released), rather than continuously while a key is held. Used for one shot actions like jumping or firing a single shot.

Entity, A discrete, identifiable object in the game world, a player character, an enemy, a collectible, often represented as a data container with components or fields attached to it. Many engines provide an entity component system (ECS) for organizing entities.

Event driven input, An input model where the OS or framework delivers discrete messages ("key A was pressed at time T") to the application as they occur, rather than the application actively polling for the current state. Input events are usually collected and processed once per frame.

F.

Fixed timestep, A loop design where the simulation always advances by the same time increment (e.g., 1/60 s) per update step, regardless of how long rendering took. This produces deterministic, reproducible physics and game logic. Contrast with variable timestep.

Frame, One complete cycle of the main loop, one round of processing input, updating state, and rendering an image. Each frame produces one still image that is displayed on screen.

Frame budget, The total amount of time available to complete one frame, computed as 1 / target FPS (e.g., 16.67 ms at 60 FPS). All game loop work, input, update, render, and audio, must fit within this budget.

Framebuffer, A block of memory holding the pixel color values for the image currently being assembled by the renderer. When a frame is complete, the framebuffer is presented (flipped or blitted) to the display.

Frame rate independence, The property of game logic (especially movement and physics) producing the same real world outcome regardless of the frame rate at which it runs. Achieved by scaling quantities by delta time (for variable timesteps) or by using a fixed timestep with interpolation.

Frames per second (FPS), The number of complete frames rendered and displayed each second. Higher FPS produces smoother perceived motion. Common targets are 30, 60, or 120 FPS.

G.

Game engine, A comprehensive software framework for building games, providing pre built subsystems for the game loop, rendering, input, physics, audio, asset management, scene organization, and often a visual editor and build/export pipeline. Examples: Unity, Unreal Engine, Godot.

Game feel / juice, The collection of small, often subtle feedback effects, screenshake, hit stop, squash and stretch, particle bursts, sound cues, that make interactions feel responsive, weighty, and satisfying. Good game feel is one of the quickest ways to make a rough prototype feel polished.

Game state, (1) High level: a discrete mode the game is in, such as Main Menu, Playing, Paused, or Game Over (see state machine). (2) Low level: all the data describing the current situation of the game world, positions, health values, scores, timers, collectively the world state.

Game vs. static program, A static program runs once, produces output, and exits. A game runs continuously, repeatedly sampling input and redrawing the world in response, creating the illusion of an interactive, living environment.

I.

Illusion of motion, See persistence of vision.

Input buffering, Storing recent input events for a short window so that player actions slightly early or slightly late relative to the game's update cycle are not missed. Common for fast action games where a single frame window is too tight for reliable human input.

Input device, Physical hardware through which a player communicates with a game: keyboard, mouse, gamepad, touchscreen, joystick, etc.

Input latency, The delay between a player performing a physical action (pressing a key) and the game visually responding to it on screen. Latency accumulates across input polling timing, update delay, rendering time, display lag, and OS/driver overhead.

Interpolation (render interpolation), In a fixed timestep loop, estimating where objects should appear between two known simulation steps based on the leftover accumulator time. This produces visually smooth motion at any display frame rate without running the simulation faster.

J.

Just pressed / just released, Key states that are true for exactly one frame, the frame in which a key transitions from up to down (just pressed) or from down to up (just released). Used for one shot actions. Contrast with held.

K.

Key state, The current condition of a keyboard (or gamepad button): just pressed, held (down for more than one frame), just released, or up. A well designed input system tracks all four states so that different game behaviors can respond to different phases of a button press.

L.

Level triggering, Responding to input continuously for as long as a key is held down (the signal is at a constant "high level"), rather than only at the moment of transition. Used for continuous actions like walking, flying, or holding a charge.

Licensing considerations (engine), Legal and financial terms governing how an engine can be used and what royalties (if any) are owed. Unity charges a per install fee above certain revenue thresholds; Unreal takes a 5 % royalty above a revenue threshold; Godot is MIT licensed with no royalties. These details change over time and should be verified against current terms.

M.

Main loop, The central control structure of a real time game: an infinite (or conditional) loop that repeatedly processes input, updates the world, and renders a frame, then repeats. Everything in a running game happens inside or is scheduled by the main loop.

Main loop structure, The canonical skeleton. The three phases must execute in this order each frame for correct behavior.

Mesh, A 3D object defined by a set of vertices (points in 3D space) connected by edges and grouped into triangles (or quads, which are split into triangles by the GPU). The mesh defines the shape of a 3D object; a texture and material define its appearance.

MVP (Minimum Viable Product), In game development, the smallest, simplest version of a game that demonstrates its core loop and is fun (or at least evaluable). Building to an MVP forces scope discipline and produces something playable early.

N.

Non blocking input, Input reading that returns immediately whether or not the player has acted, allowing the loop to continue. Required for real time games. Most game input APIs (polling the keyboard state, draining an event queue) are non blocking.

O.

Order of operations within a frame, The required sequence, input first, then update, then render, that ensures the game responds to this frame's input before drawing the frame's results. Rendering before updating would display state one frame stale.

Origin, The point (0, 0) in a coordinate system. In screen space this is typically the top left corner of the window, though some systems (OpenGL normalized device coordinates, most 3D engines) place it at the center.

P.

Persistence of vision, The physiological phenomenon where the human visual system retains an image for a brief moment after the stimulus is gone. Displaying a rapid sequence of still images (frames) exploits this to create the illusion of smooth, continuous motion.

Pixels, The smallest addressable unit of a display or digital image. A pixel has a color value (typically red, green, blue, and alpha channels). Positions in screen space are measured in pixels.

Pixels per second, The correct unit for expressing a movement speed that is frame rate independent. An object moving at 200 pixels per second travels 200 no dt pixels each frame, regardless of frame rate.

Pixels per frame, A frame rate dependent speed unit. An object moving 3 pixels per frame travels at different real world speeds depending on FPS, causing broken behavior at non target frame rates. Should be avoided in favor of pixels per second scaled by dt.

Playtesting, Having people (ideally not the developer) play the game and observing what they do and how they feel. Playtesting is the primary tool for discovering whether game feel, difficulty, and clarity are working as intended.

Polling (input), Actively querying the current state of an input device each frame ("is the A key currently down?") rather than waiting for the OS to push events. Simple, deterministic, and common in game loops.

Position, The location of an object in the game world, represented as a pair of numbers (x, y) in 2D or a triplet (x, y, z) in 3D.

Process input / update / render separation, The architectural principle that the three main loop phases should remain distinct: input should not directly mutate render state; update should not issue draw commands; render should not read raw input. This separation prevents subtle bugs and makes each phase easier to reason about.

Profiling, Measuring which parts of the frame take how much time, using a profiler tool or manual timers. Profiling is how you identify where the frame budget is actually being spent, rather than guessing.

Pseudocode, An informal, language agnostic description of an algorithm using plain English and loose programming syntax. Used in learning materials and design documents to communicate logic without binding it to a specific language.

R.

Real time (game), A game in which time advances continuously and the game state updates many times per second regardless of player action. The player's input at each moment directly influences the outcome. Contrast with turn based.

Render phase, The third phase of the main loop, in which the current world state is translated into pixels on screen. The renderer reads positions, sprites, meshes, and other visual data computed during the update phase and issues draw commands.

Replay / networking (implications of timing), Deterministic simulations with fixed timesteps can be recorded (save all inputs per tick) and replayed exactly, or used in lockstep multiplayer (all clients advance together tick by tick). Variable timesteps break this because different frame timings produce different floating point results.

S.

Scene, An organized collection of entities and their relationships that represents a level, menu, or game state. Engines use scenes as the primary unit of organization; switching scenes loads a new set of entities and discards the old ones.

Scope, The total set of features, content, and systems planned for a game or release. Keeping scope small is the most reliable way to ship.

Screen space, The coordinate system whose origin is a corner of the window (usually top left) and whose units are pixels. Positions in screen space directly map to where pixels appear on the display.

Separation of simulation and presentation, The principle that the game logic (simulation) should be independent of the rendering (presentation). The simulation runs at its own rate (often a fixed timestep); the renderer runs at the display's rate and interpolates or samples simulation state as needed. This is the architectural foundation that makes frame rate independence, replay, and networked multiplayer tractable.

Sprite, A 2D image (or a region of a texture atlas) used to represent an object in the game world. Sprites are drawn at a specific screen position and may be scaled, rotated, or animated.

Sprite sheet / texture atlas, A single large image that packs many smaller images (animation frames, tiles, UI elements) together. Using an atlas reduces the number of texture swaps and draw calls, improving rendering performance.

Spiral of death, A failure mode in variable timestep or naive fixed timestep loops where a slow frame causes a large update step, which takes even longer, causing the next frame to be even slower, cascading until the game stalls. Fixed with the accumulator pattern plus a maximum step cap.

State machine, A programming pattern in which a system (like a game's top level flow, or an enemy's AI) is always in exactly one of a finite set of named states (e.g., Menu, Playing, Paused), with defined rules for transitioning between them. State machines are simple, debuggable, and a natural fit for game mode management.

Static program, See game vs. static program.

T.

Texture, An image (usually stored on the GPU) applied to a 2D sprite quad or 3D mesh surface to give it color and detail. In 2D games, "texture" and "sprite" are often used interchangeably; in 3D they are distinct (the mesh defines shape, the texture defines appearance).

Texture atlas, See sprite sheet.

Timing bug, A defect caused by incorrect handling of time in the game loop, objects moving at wrong speeds, physics behaving differently at different frame rates, or events firing at wrong intervals. Usually diagnosed by logging per frame timing data or using a profiler.

Turn based (game), A game in which time advances only when a player (or AI) takes an action. The main loop may block waiting for input, and the world does not update until a decision is made. Examples: chess, many strategy and RPG games.

U.

Update phase, The second phase of the main loop, in which game logic advances the world state by one step. This includes moving entities, running AI, checking collisions, updating timers, and applying physics. The update phase consumes the input state gathered during the input phase and produces the world state that the render phase will draw.

UV mapping, The process of projecting a 2D texture onto a 3D mesh surface by assigning each vertex a (U, V) coordinate in texture space (0, 1 range). UV mapping determines which part of the texture appears on each part of the mesh. Beginners encounter this lightly; it becomes important when working with 3D assets.

V.

Variable timestep, A loop design where dt varies each frame based on how long the previous frame took. Simple to implement but can cause physics instability, speed differences at different frame rates, and non determinism. Usually paired with dt scaled movement and an upper clamp.

Vertices, The individual points in 3D (or 2D) space that define the corners of a mesh's triangles. Each vertex can carry additional data: position, UV coordinates, normal direction, and vertex color.

W.

Win/lose condition, The explicit rules that determine when a player has succeeded or failed. Defining clear win/lose conditions is required to turn an interactive toy into a game.

World state, The complete set of data describing the current situation of the game world at a given moment: entity positions, health values, scores, active projectiles, timers, flags, and all other runtime data. The update phase mutates world state; the render phase reads it.

X.

X axis, The horizontal axis of a coordinate system. In screen space, increasing X moves to the right.

Y.

Y axis, The vertical axis of a coordinate system. In screen space the Y axis typically points downward (increasing Y moves toward the bottom of the screen, "y down" convention), which is the opposite of the mathematical convention used in most 3D engines and OpenGL ("y up").

Y down vs. y up convention, A difference in which direction the Y axis increases. Screen space coordinate systems (HTML Canvas, SDL, most 2D frameworks) use y down because that matches how memory is laid out in a framebuffer (row 0 is the top row). 3D engines and OpenGL use y up, matching the mathematical convention. Mixing these conventions without a conversion is a frequent source of flipped sprite bugs.

Z.

Z axis, The depth axis in a 3D coordinate system (perpendicular to the screen in a typical view). In 2D games with layering, a "z order" or "draw order" value may determine which sprites appear in front of others, even though the coordinate system is otherwise 2D.
