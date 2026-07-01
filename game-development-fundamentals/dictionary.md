# Game Development Fundamentals — The Loop, Input, and First Playable — Dictionary

A plain-English glossary of every term a learner encounters across the ten rungs of this ladder, from the basics of what a game loop is through rendering, input, timing, engines, and shipping a first playable.

---

## A

**Accumulator pattern** — A technique used in fixed-timestep loops where elapsed time is added to a running total (the accumulator) each frame, and the simulation is stepped forward in fixed-size chunks until the accumulator is exhausted. Leftover time carries into the next frame, preventing lost time and keeping the simulation stable.

**Action mapping** — Binding a physical input (e.g., the spacebar or left mouse button) to a named in-game action (e.g., "jump" or "fire"). Decoupling the action name from the raw input makes it straightforward to support remapping and multiple input devices.

**Animation frame** — One image in a sequence of images that, when displayed in order at sufficient speed, produces the illusion of motion for a sprite or character. In a sprite sheet, animation frames are typically arranged in a row or grid.

**Asset** — Any data file loaded by a game at runtime: textures, audio clips, fonts, level data, scripts, and so on.

**Asset loading** — The process of reading asset files from disk (or memory) and converting them into a runtime-usable form, such as uploading a texture to the GPU or decoding audio into a sample buffer. Assets may be loaded upfront at startup or streamed on demand.

**Asset pipeline** — The toolchain that transforms raw source files (e.g., a Photoshop PSD or Blender .blend) into engine-ready formats (e.g., a compressed texture atlas or a binary mesh). It may include import steps, compression, atlas packing, and validation.

---

## B

**Blocking input** — An input-reading approach where the program waits (halts execution) until the player provides input before continuing. Suitable for turn-based games but incompatible with real-time loops, which must keep running whether or not the player acts.

**Build / export** — The process of compiling a game project into a standalone distributable form for a target platform (Windows .exe, web bundle, Android APK, etc.). Engines typically provide a one-click export step that packages assets and the runtime together.

---

## C

**Canvas** — In the context of 2D game rendering, the drawable surface (often backed by a framebuffer) onto which the current frame's pixels are written. In web game development, this term specifically refers to the HTML `<canvas>` element.

**Capping delta time** — Clamping an unusually large delta time to a maximum value (e.g., 250 ms) so that a single bad frame (caused by a debugger pause, OS hiccup, or tab switch) does not cause objects to teleport huge distances. The tradeoff is that the simulation temporarily runs in slow motion rather than flying forward.

**Clearing the screen** — Erasing (filling with a background color or black) the framebuffer at the start of each render phase so that the previous frame's image does not bleed through. Skipping this causes a "ghost trail" where moving objects leave smears.

**Coordinate system** — A mathematical framework for describing positions in space using numbered axes. In 2D games, the two axes are typically labeled X (horizontal) and Y (vertical).

**Cut features / scope cutting** — Deliberately removing planned content or mechanics before a release to meet a deadline or keep a project shippable. A core skill in game production; cutting well is what separates a finished game from an unfinished one.

---

## D

**Delta time (dt)** — The elapsed time between the start of the previous frame and the start of the current frame, usually measured in seconds (e.g., 0.016 s at 60 FPS). Multiplying movement speeds by dt makes motion frame-rate independent.

**Determinism** — The property of a simulation producing identical output every time it runs from identical input and initial state. Fixed timesteps help achieve determinism; variable timesteps make it nearly impossible because floating-point results differ with different step sizes.

**Draw call** — A command sent from the CPU to the GPU instructing it to render a specific piece of geometry (mesh, sprite quad, etc.) with a given texture and shader state. Minimizing draw calls is a common performance optimization because each one carries CPU-side overhead.

---

## E

**Edge triggering** — Responding to an input event only at the moment a key transitions from one state to another (pressed or released), rather than continuously while a key is held. Used for one-shot actions like jumping or firing a single shot.

**Entity** — A discrete, identifiable object in the game world — a player character, an enemy, a collectible — often represented as a data container with components or fields attached to it. Many engines provide an entity-component system (ECS) for organizing entities.

**Event-driven input** — An input model where the OS or framework delivers discrete messages ("key A was pressed at time T") to the application as they occur, rather than the application actively polling for the current state. Input events are usually collected and processed once per frame.

---

## F

**Fixed timestep** — A loop design where the simulation always advances by the same time increment (e.g., 1/60 s) per update step, regardless of how long rendering took. This produces deterministic, reproducible physics and game logic. Contrast with variable timestep.

**Frame** — One complete cycle of the main loop — one round of processing input, updating state, and rendering an image. Each frame produces one still image that is displayed on screen.

**Frame budget** — The total amount of time available to complete one frame, computed as 1 / target FPS (e.g., ~16.67 ms at 60 FPS). All game-loop work — input, update, render, and audio — must fit within this budget.

**Framebuffer** — A block of memory holding the pixel color values for the image currently being assembled by the renderer. When a frame is complete, the framebuffer is presented (flipped or blitted) to the display.

**Frame-rate independence** — The property of game logic (especially movement and physics) producing the same real-world outcome regardless of the frame rate at which it runs. Achieved by scaling quantities by delta time (for variable timesteps) or by using a fixed timestep with interpolation.

**Frames per second (FPS)** — The number of complete frames rendered and displayed each second. Higher FPS produces smoother perceived motion. Common targets are 30, 60, or 120 FPS.

---

## G

**Game engine** — A comprehensive software framework for building games, providing pre-built subsystems for the game loop, rendering, input, physics, audio, asset management, scene organization, and often a visual editor and build/export pipeline. Examples: Unity, Unreal Engine, Godot.

**Game feel / juice** — The collection of small, often subtle feedback effects — screenshake, hit-stop, squash-and-stretch, particle bursts, sound cues — that make interactions feel responsive, weighty, and satisfying. Good game feel is one of the quickest ways to make a rough prototype feel polished.

**Game state** — (1) High-level: a discrete mode the game is in, such as Main Menu, Playing, Paused, or Game Over (see state machine). (2) Low-level: all the data describing the current situation of the game world — positions, health values, scores, timers — collectively the world state.

**Game vs. static program** — A static program runs once, produces output, and exits. A game runs continuously, repeatedly sampling input and redrawing the world in response, creating the illusion of an interactive, living environment.

---

## I

**Illusion of motion** — See *persistence of vision*.

**Input buffering** — Storing recent input events for a short window so that player actions slightly early or slightly late relative to the game's update cycle are not missed. Common for fast-action games where a single-frame window is too tight for reliable human input.

**Input device** — Physical hardware through which a player communicates with a game: keyboard, mouse, gamepad, touchscreen, joystick, etc.

**Input latency** — The delay between a player performing a physical action (pressing a key) and the game visually responding to it on screen. Latency accumulates across input polling timing, update delay, rendering time, display lag, and OS/driver overhead.

**Interpolation (render interpolation)** — In a fixed-timestep loop, estimating where objects should appear between two known simulation steps based on the leftover accumulator time. This produces visually smooth motion at any display frame rate without running the simulation faster.

---

## J

**Just-pressed / just-released** — Key states that are true for exactly one frame — the frame in which a key transitions from up to down (just-pressed) or from down to up (just-released). Used for one-shot actions. Contrast with *held*.

---

## K

**Key state** — The current condition of a keyboard (or gamepad button): just-pressed, held (down for more than one frame), just-released, or up. A well-designed input system tracks all four states so that different game behaviors can respond to different phases of a button press.

---

## L

**Level triggering** — Responding to input continuously for as long as a key is held down (the signal is at a constant "high level"), rather than only at the moment of transition. Used for continuous actions like walking, flying, or holding a charge.

**Licensing considerations (engine)** — Legal and financial terms governing how an engine can be used and what royalties (if any) are owed. Unity charges a per-install fee above certain revenue thresholds; Unreal takes a 5 % royalty above a revenue threshold; Godot is MIT-licensed with no royalties. These details change over time and should be verified against current terms.

---

## M

**Main loop** — The central control structure of a real-time game: an infinite (or conditional) loop that repeatedly processes input, updates the world, and renders a frame, then repeats. Everything in a running game happens inside or is scheduled by the main loop.

**Main loop structure** — The canonical skeleton: `while (running) { processInput(); update(dt); render(); }`. The three phases must execute in this order each frame for correct behavior.

**Mesh** — A 3D object defined by a set of vertices (points in 3D space) connected by edges and grouped into triangles (or quads, which are split into triangles by the GPU). The mesh defines the shape of a 3D object; a texture and material define its appearance.

**MVP (Minimum Viable Product)** — In game development, the smallest, simplest version of a game that demonstrates its core loop and is fun (or at least evaluable). Building to an MVP forces scope discipline and produces something playable early.

---

## N

**Non-blocking input** — Input reading that returns immediately whether or not the player has acted, allowing the loop to continue. Required for real-time games. Most game input APIs (polling the keyboard state, draining an event queue) are non-blocking.

---

## O

**Order of operations within a frame** — The required sequence — input first, then update, then render — that ensures the game responds to this frame's input before drawing the frame's results. Rendering before updating would display state one frame stale.

**Origin** — The point (0, 0) in a coordinate system. In screen space this is typically the top-left corner of the window, though some systems (OpenGL normalized device coordinates, most 3D engines) place it at the center.

---

## P

**Persistence of vision** — The physiological phenomenon where the human visual system retains an image for a brief moment after the stimulus is gone. Displaying a rapid sequence of still images (frames) exploits this to create the illusion of smooth, continuous motion.

**Pixels** — The smallest addressable unit of a display or digital image. A pixel has a color value (typically red, green, blue, and alpha channels). Positions in screen space are measured in pixels.

**Pixels per second** — The correct unit for expressing a movement speed that is frame-rate independent. An object moving at 200 pixels per second travels 200 × dt pixels each frame, regardless of frame rate.

**Pixels per frame** — A frame-rate-dependent speed unit. An object moving 3 pixels per frame travels at different real-world speeds depending on FPS, causing broken behavior at non-target frame rates. Should be avoided in favor of pixels per second scaled by dt.

**Playtesting** — Having people (ideally not the developer) play the game and observing what they do and how they feel. Playtesting is the primary tool for discovering whether game feel, difficulty, and clarity are working as intended.

**Polling (input)** — Actively querying the current state of an input device each frame ("is the A key currently down?") rather than waiting for the OS to push events. Simple, deterministic, and common in game loops.

**Position** — The location of an object in the game world, represented as a pair of numbers (x, y) in 2D or a triplet (x, y, z) in 3D.

**Process-input / update / render separation** — The architectural principle that the three main loop phases should remain distinct: input should not directly mutate render state; update should not issue draw commands; render should not read raw input. This separation prevents subtle bugs and makes each phase easier to reason about.

**Profiling** — Measuring which parts of the frame take how much time, using a profiler tool or manual timers. Profiling is how you identify where the frame budget is actually being spent, rather than guessing.

**Pseudocode** — An informal, language-agnostic description of an algorithm using plain English and loose programming syntax. Used in learning materials and design documents to communicate logic without binding it to a specific language.

---

## R

**Real-time (game)** — A game in which time advances continuously and the game state updates many times per second regardless of player action. The player's input at each moment directly influences the outcome. Contrast with turn-based.

**Render phase** — The third phase of the main loop, in which the current world state is translated into pixels on screen. The renderer reads positions, sprites, meshes, and other visual data computed during the update phase and issues draw commands.

**Replay / networking (implications of timing)** — Deterministic simulations with fixed timesteps can be recorded (save all inputs per tick) and replayed exactly, or used in lockstep multiplayer (all clients advance together tick by tick). Variable timesteps break this because different frame timings produce different floating-point results.

---

## S

**Scene** — An organized collection of entities and their relationships that represents a level, menu, or game state. Engines use scenes as the primary unit of organization; switching scenes loads a new set of entities and discards the old ones.

**Scope** — The total set of features, content, and systems planned for a game or release. Keeping scope small is the most reliable way to ship.

**Screen space** — The coordinate system whose origin is a corner of the window (usually top-left) and whose units are pixels. Positions in screen space directly map to where pixels appear on the display.

**Separation of simulation and presentation** — The principle that the game logic (simulation) should be independent of the rendering (presentation). The simulation runs at its own rate (often a fixed timestep); the renderer runs at the display's rate and interpolates or samples simulation state as needed. This is the architectural foundation that makes frame-rate independence, replay, and networked multiplayer tractable.

**Sprite** — A 2D image (or a region of a texture atlas) used to represent an object in the game world. Sprites are drawn at a specific screen position and may be scaled, rotated, or animated.

**Sprite sheet / texture atlas** — A single large image that packs many smaller images (animation frames, tiles, UI elements) together. Using an atlas reduces the number of texture swaps and draw calls, improving rendering performance.

**Spiral of death** — A failure mode in variable-timestep or naive fixed-timestep loops where a slow frame causes a large update step, which takes even longer, causing the next frame to be even slower, cascading until the game stalls. Fixed with the accumulator pattern plus a maximum step cap.

**State machine** — A programming pattern in which a system (like a game's top-level flow, or an enemy's AI) is always in exactly one of a finite set of named states (e.g., Menu, Playing, Paused), with defined rules for transitioning between them. State machines are simple, debuggable, and a natural fit for game-mode management.

**Static program** — See *game vs. static program*.

---

## T

**Texture** — An image (usually stored on the GPU) applied to a 2D sprite quad or 3D mesh surface to give it color and detail. In 2D games, "texture" and "sprite" are often used interchangeably; in 3D they are distinct (the mesh defines shape, the texture defines appearance).

**Texture atlas** — See *sprite sheet*.

**Timing bug** — A defect caused by incorrect handling of time in the game loop — objects moving at wrong speeds, physics behaving differently at different frame rates, or events firing at wrong intervals. Usually diagnosed by logging per-frame timing data or using a profiler.

**Turn-based (game)** — A game in which time advances only when a player (or AI) takes an action. The main loop may block waiting for input, and the world does not update until a decision is made. Examples: chess, many strategy and RPG games.

---

## U

**Update phase** — The second phase of the main loop, in which game logic advances the world state by one step. This includes moving entities, running AI, checking collisions, updating timers, and applying physics. The update phase consumes the input state gathered during the input phase and produces the world state that the render phase will draw.

**UV mapping** — The process of projecting a 2D texture onto a 3D mesh surface by assigning each vertex a (U, V) coordinate in texture space (0–1 range). UV mapping determines which part of the texture appears on each part of the mesh. Beginners encounter this lightly; it becomes important when working with 3D assets.

---

## V

**Variable timestep** — A loop design where dt varies each frame based on how long the previous frame took. Simple to implement but can cause physics instability, speed differences at different frame rates, and non-determinism. Usually paired with dt-scaled movement and an upper clamp.

**Vertices** — The individual points in 3D (or 2D) space that define the corners of a mesh's triangles. Each vertex can carry additional data: position, UV coordinates, normal direction, and vertex color.

---

## W

**Win/lose condition** — The explicit rules that determine when a player has succeeded or failed. Defining clear win/lose conditions is required to turn an interactive toy into a game.

**World state** — The complete set of data describing the current situation of the game world at a given moment: entity positions, health values, scores, active projectiles, timers, flags, and all other runtime data. The update phase mutates world state; the render phase reads it.

---

## X

**X axis** — The horizontal axis of a coordinate system. In screen space, increasing X moves to the right.

---

## Y

**Y axis** — The vertical axis of a coordinate system. In screen space the Y axis typically points downward (increasing Y moves toward the bottom of the screen — "y-down" convention), which is the opposite of the mathematical convention used in most 3D engines and OpenGL ("y-up").

**Y-down vs. y-up convention** — A difference in which direction the Y axis increases. Screen-space coordinate systems (HTML Canvas, SDL, most 2D frameworks) use y-down because that matches how memory is laid out in a framebuffer (row 0 is the top row). 3D engines and OpenGL use y-up, matching the mathematical convention. Mixing these conventions without a conversion is a frequent source of flipped-sprite bugs.

---

## Z

**Z axis** — The depth axis in a 3D coordinate system (perpendicular to the screen in a typical view). In 2D games with layering, a "z-order" or "draw order" value may determine which sprites appear in front of others, even though the coordinate system is otherwise 2D.
