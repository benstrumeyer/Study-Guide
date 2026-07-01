# Phaser.js — 2D Game Development: Concepts Ladder

Phaser is a battle-tested open-source framework for making 2D games that run in the browser. It wraps WebGL and Canvas rendering, physics, input, audio, and asset loading into a single cohesive API so you can focus on game logic rather than plumbing. The ladder below traces the natural learning path from first canvas to shippable product. Each rung names the concept cluster you need to own and a concrete handle — a small, self-contained thing to build — that proves ownership before you climb higher. Always verify API specifics against the current Phaser docs, as method signatures and defaults evolve across releases.

---

## Rung 1 — [Beginner] Boot the Canvas: Game Config and the Loop

**Cluster:** What Phaser is and isn't; the Game instance; the config object (`type` AUTO/CANVAS/WEBGL, `width`, `height`, `parent`, `backgroundColor`); the renderer; the `requestAnimationFrame` game loop; the `preload`/`create`/`update` lifecycle on a single scene function set; running from a local dev server vs `file://`.

**Handle:** Stand up a single HTML page that creates a `Phaser.Game`, draws something to the canvas in `create()`, and logs a counter in `update()` — proving you understand that `update()` runs every frame and `create()` runs exactly once.

---

## Rung 2 — [Beginner] Your First Sprite and the Display List

**Cluster:** Loading an image in `preload()` with `this.load.image`; adding it with `this.add.image`/`sprite`; the GameObjectFactory (`this.add`) vs creator (`this.make`); the display list and depth/z-ordering; origin and anchor points; position, scale, rotation, alpha, tint, and visibility; the difference between `Image` and `Sprite`.

**Handle:** Load two images, place them on screen, set one's origin to its center and rotate it, then use `setDepth` to control which draws on top — demonstrating that you own the display list rather than just following examples.

---

## Rung 3 — [Novice] Input: Driving Objects with Keyboard and Pointer

**Cluster:** The keyboard plugin (`createCursorKeys`, `addKey`, keycodes); polling in `update()` vs event-driven (`keydown`/`keyup`); pointer/mouse/touch events; `setInteractive` and pointer events on game objects (`pointerdown`, `pointerover`, drag); the `InputManager`; reading input state to move a sprite frame-by-frame.

**Handle:** Make a sprite moveable with arrow keys (polled in `update`) and clickable/tappable to teleport it, plus one separate object you can drag freely with the pointer — covering both polling and event-driven input patterns in a single scene.

---

## Rung 4 — [Novice] Spritesheets, Atlases, and Animation

**Cluster:** Spritesheets (fixed frame width/height) vs texture atlases (packed, JSON frame data); `this.load.spritesheet` and `this.load.atlas`; the global `AnimationManager`; defining animations with `this.anims.create`, frame ranges, `frameRate`, `repeat`, `yoyo`; playing and chaining animations on a sprite; animation events (`animationcomplete`, `animationrepeat`); flipping sprites to face a direction.

**Handle:** Import a walk-cycle spritesheet, define idle/walk/jump animations once globally in `create()`, and play the correct animation based on the input state from rung 3 — proving that animations are data defined once, not code scattered everywhere.

---

## Rung 5 — [Intermediate] Arcade Physics: Velocity, Gravity, and Collision

**Cluster:** Enabling Arcade Physics in the config; dynamic vs static bodies; velocity, acceleration, gravity, drag, and bounce; the AABB (axis-aligned bounding box) collision model; `collider` vs `overlap` and their callbacks; groups and static groups; body offset and size; world bounds; building a basic platformer controller including a ground check and jump.

**Handle:** Build a small platformer — a gravity-bound player that walks and jumps, collides with a static ground/platform group, and overlaps with collectible coins that disappear on pickup — touching all the core Arcade concepts in one minimal scene.

---

## Rung 6 — [Intermediate] Scenes, Scene Flow, and State Across Scenes

**Cluster:** Scene as a class; the `SceneManager`; `start`/`launch`/`stop`/`pause`/`resume`/`sleep`/`wake`; parallel scenes (gameplay + HUD overlay); passing data via `scene.start(key, data)` and `init(data)`; the scene lifecycle (`init`/`preload`/`create`/`update`/`shutdown`); the registry and global data store; events between scenes via the event emitter; why module-level globals leak and how the registry avoids it.

**Handle:** Wire a Boot → Menu → Game → GameOver flow where score carries between scenes via the registry, and a HUD scene runs in parallel as an overlay over the gameplay scene — making the scene graph explicit and intentional.

---

## Rung 7 — [Advanced] Tilemaps, Cameras, and Audio

**Cluster:** Authoring maps in Tiled; loading tilemap JSON plus tileset images; tile layers and object layers; collision by tile property or index; converting object layers into spawn points; the main camera; `startFollow`, lerp, deadzone, bounds, zoom, and camera effects (shake/fade/flash); multiple cameras; the sound manager, audio sprites, looping music, volume and spatial control, and the browser audio-unlock gesture requirement.

**Handle:** Load a Tiled map with a collision layer, spawn the player from an object layer, make the camera follow the player within map bounds with a small lerp, and play looping background music plus a jump and collision sound effect — covering the full environment pipeline in one level.

---

## Rung 8 — [Advanced] Asset Pipeline and Game State Architecture

**Cluster:** The Loader plugin in depth; a dedicated Preloader scene with a real progress bar (load events: `progress`, `complete`, `fileprogress`); asset packs and load order; texture atlases and packers for production builds; deciding what is an entity (player/enemy classes extending `Phaser.GameObjects.Sprite`) vs scene-level state vs global registry state; a single source of truth for game state; save/load via `localStorage`; events as the decoupling layer between systems.

**Handle:** Refactor the game into a dedicated Preloader scene with a visible loading bar that loads all assets up front, extract player and enemy logic into classes that extend Phaser sprites, and implement save/load of progress to `localStorage` — establishing the architecture that scales to a full game.

---

## Rung 9 — [Expert] Matter Physics and Performance Engineering

**Cluster:** When Arcade isn't enough: Matter.js for rotation, non-axis-aligned bodies, constraints, compound shapes, and sensors; the Matter world, bodies, collision events, and categories/masks; the cost of physics bodies at scale; performance tooling — object pooling and recycling, texture atlas batching to cut draw calls, killing/reusing rather than destroying, culling off-screen objects, capping particle and tween counts, profiling frame time in browser DevTools, avoiding per-frame allocations and garbage churn; WebGL vs Canvas rendering tradeoffs.

**Handle:** Add a Matter-physics mini-level featuring stacked or rotating bodies or a constraint-based mechanic, then pool bullets or enemies and confirm via the browser profiler that frame time remains stable under meaningful load — proving you can measure, not just guess.

---

## Rung 10 — [Master] Shipping, Packaging, and Whole-Game Architecture

**Cluster:** Production builds with a bundler (tree-shaking, minification, cache-busting); asset optimization for the web; responsive scaling via the Scale Manager (`FIT`/`RESIZE`/`ENVELOP`, `autoCenter`) and handling resize/orientation changes; deploying to web hosting; qualitative overview of wrapping for desktop/mobile/app stores (Electron, Capacitor/Cordova) and the input adaptations required; a maintainable project structure (`scenes/`, `objects/`, `plugins/`, custom managers); a game-state machine or explicit scene-flow architecture; testing and debugging strategy; the architect's mental model of a Phaser game as composed, loosely-coupled systems.

**Handle:** Produce a deployable production build of the full game — bundled and optimized assets, Scale Manager configured for multiple screen sizes, hosted live on the web — with a written scene-flow architecture diagram and a documented path to a packaged desktop or mobile build. This is the capstone: every earlier rung feeds into it.
