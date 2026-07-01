# 2D Game Development — Sprites, Tiles, and Physics in a Plane — Dictionary

Plain-English definitions for every term a learner encounters across the 2D game development ladder, from the game loop through shipping a finished product.

---

## A

**AABB (Axis-Aligned Bounding Box)** — A rectangle whose sides are always parallel to the world axes (no rotation). Used as a collider because overlap tests between two AABBs require only four comparisons, making it the cheapest practical collision shape.

**Acceleration** — The rate of change of velocity over time, measured in units per second squared. Applying acceleration lets objects speed up or slow down gradually rather than teleporting to a new speed.

**Alpha transparency** — A per-pixel opacity value (0 = fully transparent, 1 = fully opaque) stored in the alpha channel of an image. Used to give sprites irregular shapes by making the background pixels invisible.

**Anchor point** — See *pivot point*.

**Animation clip / sequence** — A named, ordered list of frames that plays as a unit (e.g., "walk", "idle", "jump"). A single sprite sheet typically contains multiple clips distinguished by row, column range, or metadata.

**Animation event / callback** — A signal or function call triggered at a specific frame of an animation (e.g., "play footstep sound on frame 3 of the walk cycle"). Lets game logic stay in sync with visual state without polling frame indices manually.

**Animation state** — A discrete mode an entity can be in that maps to a specific animation clip (idle, walk, run, jump, fall, die). The active state determines which clip plays.

**Aspect ratio** — The proportional relationship between a display's width and height (e.g., 16:9). Handling aspect ratio correctly prevents stretching when a game targets multiple screen sizes.

**Asset loading / image loading** — The process of reading an image (or audio, font, data) file from disk or a network into GPU or CPU memory at startup or on demand. Most engines cache loaded assets so the same file is not decoded twice.

**Asset pipeline** — The workflow that transforms raw source files (PSDs, WAVs, Tiled maps) into engine-ready formats (packed atlases, compressed audio, binary tilemaps). An explicit pipeline keeps build output reproducible and source assets clean.

**Autotiling / terrain rules** — An engine or editor feature that automatically selects the correct tile variant (corner, edge, center) based on what tiles surround a given cell, removing the need to manually place every border piece.

**Autotile set** — A tileset organized specifically to support autotiling, containing the full set of edge and corner variants required by a terrain rule algorithm (e.g., RPG Maker's 47-tile format or Godot's 3x3 minimal set).

---

## B

**Batching (sprite batching / draw-call batching)** — Grouping multiple draw calls that share the same texture and state into a single GPU command. Reducing draw calls is one of the most impactful optimizations in 2D rendering.

**Blend mode** — A rule describing how a new pixel's color combines with what is already in the render target. Common modes: Normal (alpha composite), Additive (adds RGB, good for glows and particles), Multiply (darkens, good for shadows).

**Box2D** — A widely-used open-source 2D rigid-body physics library written in C, ported or embedded in Unity 2D physics, Godot (optionally), Phaser's Matter.js integration, and many other engines. Provides AABB+circle+polygon colliders, joints, and a stable fixed-timestep solver.

**Broad phase** — The first stage of collision detection that quickly eliminates object pairs too far apart to possibly overlap (using spatial hashing, quadtrees, or sweep-and-prune). Only surviving pairs are sent to the narrow phase.

**Build target** — The platform a game is compiled or exported for (web/HTML5, Windows, macOS, Linux, Android, iOS, console). Different targets have different constraints on file size, threading, input, and graphics APIs.

---

## C

**Camera** — An invisible object in world space that defines what region of the game world is visible and maps it onto the screen. Moving the camera is equivalent to scrolling the view.

**Camera bounds / clamping** — Constraining the camera so it cannot scroll past the edges of the level, preventing the player from seeing empty space outside the map.

**Camera follow** — A behavior where the camera tracks a target (typically the player). Instant follow feels stiff; lerp-based follow feels smooth.

**Canvas** — See *render target*.

**Chipmunk** — A lightweight open-source 2D rigid-body physics library (C), used historically in Cocos2d and other engines as an alternative to Box2D.

**Chunking** — Dividing a large tilemap into fixed-size rectangular regions (chunks) so only chunks near the camera are loaded into GPU memory and rendered, enabling very large or procedurally generated levels.

**Circle collider** — A collision shape defined by a center point and radius. Cheaper than polygon shapes and rotation-independent; good for balls, enemies with round silhouettes, and pickup items.

**Clear-draw-present** — The canonical sequence of one render frame: (1) clear the render target to a background color, (2) draw all visible objects, (3) present (swap) the finished buffer to the display. Skipping the clear causes previous frames to ghost.

**Collision detection** — The process of determining whether two or more objects overlap or are about to overlap. Distinct from collision response.

**Collision response** — What happens after an overlap is detected: objects are pushed apart, velocities are adjusted, callbacks are fired. The physics engine or your custom code handles this separately from detection.

**Composition (over inheritance)** — An architecture pattern where entities are built from small reusable components rather than deep class hierarchies. More flexible than inheritance when entity types need to mix-and-match behaviors. See also *ECS*.

**Content loading** — See *asset loading*.

**Coordinate system (2D)** — A plane defined by two perpendicular axes (X horizontal, Y vertical) used to describe every position in the game world. Where the axes cross is the origin.

**Coyote time** — A brief grace window (typically 80–150 ms) after a player walks off a platform edge during which a jump is still accepted. Named after Wile E. Coyote; dramatically improves platformer feel without changing physics.

**Culling** — Skipping the rendering of objects outside the camera's view (frustum/viewport culling) or behind other opaque objects (occlusion culling). Reduces GPU work and draw calls.

**Cutout / skeletal animation** — An animation technique where a character is built from separate image parts (limbs, head, torso) connected by a hierarchy of bones and rotated to form motion, rather than swapping full-frame images. More memory-efficient but more complex to rig than frame-by-frame.

---

## D

**Damping / friction** — A force that opposes velocity, gradually slowing a moving object. In simplified physics, often implemented as multiplying velocity by a factor slightly less than 1 each frame (e.g., `velocity *= 0.9`).

**Data-driven design** — Storing game parameters (enemy stats, level layouts, dialogue) in external files (JSON, CSV, scriptable objects) rather than hard-coding them. Allows designers to tune values without recompiling.

**Dead zone** — A region around the camera's center where the target can move without the camera following, giving the player a stable view of nearby surroundings. Also refers to the input dead zone on analog sticks, ignoring small values to prevent drift.

**Delta time (dt)** — The elapsed time between the previous frame and the current frame, in seconds. Multiplying movement by delta time makes motion frame-rate-independent.

**Deterministic simulation** — A physics or game simulation that produces identical output given identical input, regardless of when or where it runs. Critical for replays, lockstep multiplayer, and testing.

**Draw call** — A single instruction to the GPU to render a mesh/quad with a given texture and state. Each draw call has CPU overhead; batching reduces the total count.

**Draw order / z-index** — A number or layer assignment that determines which sprites are drawn on top of others when their screen positions overlap. Higher z-index typically appears in front.

---

## E

**ECS (Entity-Component-System)** — An architecture where entities are plain IDs, components are pure data blobs attached to entities, and systems iterate over entities with matching components and apply logic. Maximizes cache efficiency and decoupling; used in Unity DOTS, Bevy, and many custom engines.

**Easing curve** — A mathematical function (e.g., ease-in, ease-out, cubic bezier) that controls how a tweened value accelerates and decelerates over time. The shape of the curve determines the "feel" of the animation.

**Emitter (particle)** — The source point or region in a particle system that spawns new particles. Emitter properties define spawn rate, initial velocity range, shape, and lifetime.

---

## F

**Fixed timestep** — A physics or simulation update rate that runs at a constant interval (e.g., 1/60 s) regardless of render frame rate. Prevents tunneling and keeps simulation deterministic; requires interpolation to avoid visual jitter at non-integer ratios.

**Frame** — One complete cycle of the game loop: process input, update state, render output. Also refers to a single image in an animation strip.

**Frame-by-frame animation** — Animation that cycles through a sequence of pre-drawn images rapidly to create the illusion of motion, like a flipbook. The standard technique for 2D sprites.

**Frame rate (FPS)** — How many frames the game renders per second. Common targets: 30, 60, or 120 FPS. Animation FPS and game render FPS are independent; an animation running at 12 FPS can play in a game running at 60 FPS.

**Frame-rate independence** — Ensuring gameplay behavior (movement speed, physics) is identical at any render frame rate by multiplying per-frame changes by delta time. Without it, a faster machine gives a gameplay advantage.

**Freeze frame / hit-stop** — Pausing or slowing the game for a few frames (typically 3–8) upon a significant event like a hit or explosion. Creates a sense of impact and weight.

---

## G

**Game feel / juice** — The collection of audiovisual responses (screen shake, particles, sound, animation polish, tweening) that make interacting with a game feel satisfying. High juice does not change mechanics, only perception.

**Game loop** — The central repeating cycle of a game: read input → update world → render. Runs continuously until the game exits. Everything in a game happens inside iterations of this loop.

**Game state machine** — A formal structure that tracks which high-level state the game is in (main menu, gameplay, pause, game over) and defines valid transitions between states. Prevents logic from different states from interfering with each other.

**Gamepad input** — Input from a controller with analog sticks, triggers, and face/shoulder buttons. Requires dead-zone handling for analog axes and standardized button mapping across hardware.

**Godot** — An open-source, MIT-licensed game engine supporting 2D and 3D, with its own scripting language (GDScript) and optionally C#. Its 2D engine works in pixel units natively with a built-in tilemap system, physics layers, and a node/scene composition model.

**Gravity** — A constant downward acceleration applied to dynamic bodies each physics step. In 2D platformers, the value is tuned for game feel rather than physical accuracy.

**Grid / tile** — The smallest repeating rectangular unit of a tilemap. All tiles in a tilemap share the same pixel dimensions (tile size).

---

## H

**Health bar** — A HUD element that displays an entity's current health as a fraction of maximum, typically as a colored rectangle that shrinks as damage is taken.

**Hit-stop** — See *freeze frame*.

**HUD (Heads-Up Display)** — Persistent UI elements drawn in screen space over the game world (health, score, ammo, minimap). Usually rendered after world objects so they always appear on top.

**Horizontal flip** — Mirroring a sprite on the X axis to face a different direction without requiring a separate left-facing sprite sheet. Nearly universal in 2D character animation.

---

## I

**Input buffering** — Storing a player's input for a short window (typically 100–200 ms) so that actions performed slightly before the game is ready (e.g., pressing jump just before landing) are still honored. Reduces frustration in action and platformer games.

**Input event** — A discrete input notification fired once when a button is pressed or released. Contrast with *input polling*.

**Input polling** — Checking the current state of input devices every frame (is this key held down right now?). Simpler for continuous actions like movement; events are better for one-shot actions like jump or shoot.

**Integer scaling** — Rendering at a low native resolution and scaling up to the display resolution using integer multipliers (1×, 2×, 3×) only, so every source pixel maps to an equal square block of screen pixels. Preserves the crisp look of pixel-art games.

---

## J

**JSON (tilemap format)** — A text-based data format widely used to serialize tilemap data (Tiled exports JSON by default). Human-readable and easy to parse in any language.

---

## K

**Keyboard input** — Input from physical or on-screen keys. Typically polled per-frame for held keys (movement) and event-driven for pressed/released actions (jump, attack).

**Kinematics** — Motion described by position, velocity, and acceleration without reference to forces or mass. The basic kinematic update is `position += velocity * dt`.

**Kinematic body** — A physics body that is moved directly by code (not by the solver applying forces) but still participates in collision detection. Used for player characters, moving platforms, and anything requiring precise programmatic control.

---

## L

**Layer (tile layer)** — A named grid of tile data within a tilemap. Typical setup: a background layer (sky, walls), a collision layer (solid tiles), and a foreground layer (tiles that render in front of the player). Layers are usually stacked and rendered in order.

**Lerp (linear interpolation)** — Blending between two values by a factor t (0–1): `result = a + (b - a) * t`. Commonly used for smooth camera follow and tweening.

**Level data format** — The file format used to store a level's tilemap, object placements, and metadata. Common formats: Tiled's TMX (XML) or JSON, engine-native binary formats, or custom text formats.

**Lifetime (particle)** — How many seconds a particle exists before it is destroyed. Combined with fade-out over lifetime, it controls when particles disappear.

**Localization** — Adapting a game's text, audio, and layout for different languages and regions. Requires externalizing all displayed strings, handling variable-length text in UI, and potentially mirroring layouts for right-to-left languages.

**Look-ahead** — A camera technique that shifts the view slightly in the direction the player is moving, giving them more visual information about what is ahead.

**Looping animation** — An animation clip that restarts from frame 0 upon reaching its last frame. Used for continuous states like idle, walk, and run.

---

## M

**Matter.js** — A JavaScript 2D physics engine often used with Phaser 3. Provides rigid bodies, constraints, and a broad-phase spatial grid.

**Multiple viewports / split screen** — Rendering the scene from two or more camera positions simultaneously, each occupying a portion of the screen. Used for local multiplayer.

---

## N

**Narrow phase** — The second stage of collision detection that performs exact geometric overlap tests (e.g., AABB vs. AABB, circle vs. polygon) on the candidate pairs that survived the broad phase.

**Normalizing diagonal movement** — Scaling a diagonal input vector to the same magnitude as a cardinal direction vector, preventing entities from moving faster diagonally than horizontally/vertically. Without normalization, diagonal speed is ~1.41× cardinal speed.

---

## O

**Object layer** — A tilemap layer that contains placed objects (spawn points, triggers, patrol paths) rather than tiles. Used to separate data from visuals and drive runtime logic.

**Object pooling** — Pre-allocating a fixed set of objects (bullets, particles, enemies) and reusing them rather than allocating and freeing continuously. Eliminates garbage-collection spikes and reduces memory fragmentation.

**One-shot animation** — An animation clip that plays once and stops on the last frame (or fires a callback), rather than looping. Used for attacks, deaths, and reactions.

**Overdraw** — The GPU rendering the same screen pixel multiple times in one frame due to overlapping transparent or opaque elements. Excessive overdraw is a common 2D GPU bottleneck, especially with large particle systems.

**Origin** — The point (0, 0) in the coordinate system where the X and Y axes cross. All positions in the world are expressed relative to the origin.

---

## P

**Parallax scrolling** — Moving background layers at different speeds relative to camera movement to simulate depth. Layers farther from the camera move slower (small scroll factor); layers closer move faster.

**Particle system** — A subsystem that manages many short-lived visual elements (sparks, smoke, dust, blood) by spawning, updating, and destroying particles each frame according to emitter rules.

**Penetration resolution** — Physically separating two overlapping bodies after a collision is detected, by computing the minimum translation vector (MTV) that moves them apart with no overlap.

**Phaser** — A popular open-source JavaScript/TypeScript 2D game framework for the browser. Provides a renderer (WebGL/Canvas), input, tilemaps, tweens, audio, physics (Arcade, Matter, Impact), and a scene graph.

**Physics engine** — A library or subsystem that simulates rigid-body dynamics: gravity, collision detection, collision response, joints, and sleeping bodies. Common 2D engines: Box2D, Chipmunk, Matter.js.

**Ping-pong animation** — An animation that plays forward to the last frame and then plays backward to the first frame, alternating direction. Used for oscillating effects without requiring a separate reversed clip.

**Pivot point** — The local origin of a sprite — the point that stays fixed when the sprite is rotated or scaled. Setting the pivot to a character's feet makes rotation and scaling behave naturally for platformers.

**Pixel** — The smallest addressable point on a display. In a game, "pixels" in the asset may not correspond 1:1 to physical screen pixels, especially with scaling.

**Pixel-perfect rendering** — Ensuring that each source pixel in a sprite maps exactly to one or more full, identical screen pixels, maintaining sharp edges. Requires integer scaling and disabling bilinear filtering.

**Platform handling** — Code that detects when a character is standing on a solid surface, enabling jumps, landing animations, and preventing gravity from pushing through floors.

**Pointer input** — Mouse or touch input that provides an XY position and button/touch state. Games need to convert screen-space pointer coordinates to world-space coordinates using the camera transform.

**Profiling** — Measuring where a game spends CPU and GPU time, memory, and draw calls to identify actual bottlenecks. Always profile before optimizing; intuition about bottlenecks is often wrong.

---

## R

**Render interpolation** — Smoothly blending entity positions between the last two fixed physics steps when rendering at a higher frame rate than the physics rate. Prevents jitter without increasing physics step frequency.

**Render target / canvas** — The memory buffer (texture or framebuffer) that the GPU draws into. A game may use multiple render targets (off-screen framebuffers) for effects before presenting the final image.

**Resolution** — The number of pixels in a display or render target, expressed as width × height (e.g., 1920×1080). A game may render at a lower internal resolution and upscale.

**Resolution independence** — Designing a game's rendering and UI so it adapts correctly to different screen sizes and pixel densities without hardcoding pixel coordinates.

**Retained rendering** — A rendering model where the engine maintains a scene graph of objects and re-renders what changed, abstracting draw calls. Contrast with *immediate rendering*.

**Rigidbody** — A physics body whose motion is fully governed by the physics solver (forces, impulses, gravity, collisions). Position is set by the solver each step, not directly by code.

**Rollback netcode** — A multiplayer synchronization approach where each client predicts future frames locally and rolls back + re-simulates if a misprediction is detected. Requires a deterministic simulation.

---

## S

**Save / load (serialization)** — Converting game state (player position, inventory, level progress) to a storable format (JSON, binary) and restoring it later. Serialization design affects what data must be stable across game versions.

**Scene** — A self-contained unit of game content — a level, a menu screen, a cutscene. Scenes can be loaded, unloaded, and stacked (e.g., a pause menu scene over the game scene).

**Scene stack** — A data structure that holds a sequence of active scenes, allowing layering (e.g., gameplay beneath a pause menu). Pushing a scene onto the stack doesn't destroy the one below it.

**Scope and cut decisions** — The discipline of explicitly deciding which features to reduce or remove to ship on time. Scope creep is a primary cause of indie game failure; a smaller, polished game ships better than a large unfinished one.

**Screen shake** — A short-duration camera offset applied rapidly in random or sinusoidal directions to communicate impact, explosions, or damage. Budget the magnitude and frequency to avoid discomfort.

**Screen space** — The 2D coordinate space of the actual display, with (0,0) typically at the top-left corner of the window. HUD elements and UI are positioned in screen space. Contrast with *world space*.

**Scroll factor** — A multiplier on a layer's camera offset that controls how far the layer moves relative to the camera. A factor of 0 = stationary (fixed background); 1 = moves with world; 0.5 = moves at half speed (parallax).

**Serialization** — See *save/load*.

**Simulation / presentation separation** — Keeping physics and game-state update logic independent from rendering, so the simulation can run at a fixed rate while rendering runs at the display rate.

**Slicing / cell grid** — Dividing a sprite sheet into individual frames by defining a uniform grid (frame width × frame height) or manually marking each cell's rectangle. Required before the engine can index individual frames.

**Spawn point** — A position marker in the level (usually on an object layer) indicating where a player, enemy, or item should be instantiated at runtime.

**Sprite** — A 2D image (or animated sequence of images) representing a game object on screen. The term originally referred to hardware-accelerated image overlays; now used broadly for any 2D drawn entity.

**Sprite animation** — See *frame-by-frame animation*.

**Sprite sheet** — A single image file containing multiple animation frames or related sprites arranged in a grid or packed layout. Using one file reduces texture-switching and draw calls.

**Squash and stretch** — A classic animation principle where objects compress along their motion axis on impact (squash) and elongate in the direction of fast movement (stretch), exaggerating physical deformation to communicate weight and speed.

**State machine** — See *game state machine* or *animation state*.

**State transition** — A rule that moves an entity from one state to another when a condition is met (e.g., move from "idle" to "walk" when horizontal velocity exceeds a threshold).

**Static body** — A physics body that does not move and is not affected by forces or collisions. Used for walls, floors, and immovable terrain.

**Swept collision** — Collision detection that tests the path a fast-moving object traces over a full timestep (a swept volume), not just its position at the end of the step. Prevents *tunneling*.

---

## T

**Texture** — An image stored in GPU memory used to paint the surface of a sprite or geometry. Loading an image as a texture makes it available for rendering without round-tripping to CPU memory each frame.

**Texture atlas** — See *sprite sheet*. The term "atlas" emphasizes that frames may be packed non-uniformly (bin-packed) rather than in a regular grid, with metadata describing each frame's rectangle.

**Tiled (editor)** — A popular, free, open-source tile-map editor that exports maps in TMX (XML) or JSON. Widely supported by Phaser, Godot, Unity (via importers), and custom loaders.

**Tilemap** — A grid-based level representation where each cell holds a reference to a tile from a tileset. Efficient for large, repetitive environments (platformers, top-down RPGs, dungeon crawlers).

**Tileset** — A single texture (or a list of textures) containing all the tile images used by a tilemap, indexed by tile ID.

**Tile size** — The pixel dimensions of a single tile (e.g., 16×16, 32×32). All tiles in a tilemap share this size; it determines the granularity of the grid.

**Time accumulator** — A variable that accumulates elapsed delta time and drives animation frame advancement. When the accumulator exceeds the duration of one animation frame, it advances to the next frame and subtracts the frame duration, handling any frame-rate mismatch gracefully.

**Tint** — Multiplying a sprite's RGB channels by a color value to shift its hue without replacing the texture. Used for hit flash effects, team coloring, and environmental lighting approximations.

**TMX (Tiled Map XML)** — The XML-based file format native to the Tiled editor. Contains layer data, tileset references, and object layers.

**Transform** — The combination of position (translation), rotation (angle), and scale that describes an object's placement and size in the world. Most engine scene-graph nodes have a transform.

**Trigger / sensor** — A collision volume that detects overlap but does not physically push objects apart. Used for checkpoints, item pickup zones, and area-of-effect regions.

**Tunneling** — A collision bug where a fast-moving object passes through a thin wall in a single timestep because its end-of-step position is already past the wall. Fixed by swept collision detection or by reducing the timestep.

**Tweening** — Animating a value from a start to an end over a duration using an easing curve, usually for UI transitions, camera movement, and juice effects. The word comes from "in-betweening" from traditional animation.

---

## U

**Unity 2D** — Unity's 2D mode, which provides a 2D physics system (Box2D wrapper), a sprite renderer, a Tilemap component, 2D lighting (URP), and a 2D camera. Works within Unity's general 3D engine architecture.

**Update vs render** — The two main responsibilities of the game loop. Update advances game state (physics, input, AI, animation); render draws the current state to screen. Separating them cleanly enables fixed-timestep physics with variable rendering.

---

## V

**Velocity** — The rate of change of position, measured in units per second. A positive X velocity moves an entity right; a negative Y velocity moves it up (in a y-up system) or down (in a y-down system).

**Viewport** — The rectangular window through which the camera sees the world. Defines what portion of world space is visible and how it maps to screen pixels.

---

## W

**World coordinates** — Positions expressed in the game's global coordinate system, independent of camera position. All physics and gameplay logic should use world coordinates; only rendering converts to screen coordinates.

**World space** — The global coordinate frame of the game simulation. Entities move in world space; the camera transforms world space into screen space for rendering.

---

## X

**X axis** — The horizontal axis of the 2D coordinate system. Positive X conventionally points right.

---

## Y

**Y axis** — The vertical axis of the 2D coordinate system. In math, positive Y points up. In most screen-space and many engine coordinate systems, positive Y points down (the *y-down convention*), which can cause sign confusion when moving between coordinate spaces.

**Y-down convention** — A coordinate system where the Y axis increases downward, matching the natural direction of pixel row numbering on screen. Unity 2D, Godot, and Phaser all use y-up in world space by default but render to a y-down screen, so be explicit about which space a coordinate is in.

---

## Z

**Z-index** — See *draw order*.
