---
tags: [phaser, game-dev, glossary, javascript]
---

# Phaser.js — 2D Game Development: Dictionary

Exhaustive alphabetical glossary of Phaser.js terms of art. Definitions are written for clarity; any version-specific limits or exact API signatures should be verified against the current official Phaser docs (phaser.io/docs).

---

## A

**AABB Collision**
Axis-Aligned Bounding Box collision — the default broadphase check used by Arcade Physics. Two rectangles (aligned to the world axes, never rotated) are tested for overlap. It is fast but imprecise for non-rectangular shapes; use Matter Physics when you need rotated or irregular hulls.

**Acceleration**
A per-frame change applied to a physics body's velocity, expressed as a 2D vector (`body.setAcceleration(x, y)`). Unlike setting velocity directly, acceleration builds up speed over time, producing smooth, continuous motion.

**Active (object pool state)**
The live state of a pooled object — it is visible, updating, and tracked by its Group. The counterpart is inactive/dead. Toggling active state rather than creating/destroying objects is the core of object pooling.

**Alpha**
The opacity of a Game Object, ranging from `0` (fully transparent) to `1` (fully opaque). Set via `gameObject.setAlpha(value)` or the `alpha` property. Can be set per-vertex on some geometry types.

**Angle / Rotation**
The rotational orientation of a Game Object in radians (`rotation`) or degrees (`angle`). Rotation happens around the object's origin point. `setAngle(degrees)` is a convenience wrapper.

**AnimationManager**
The global manager (`this.anims` inside a Scene) responsible for creating, storing, and playing sprite animations. Animations are defined once and referenced by key from any Sprite anywhere in the game — they are not tied to a single object.

**Asset Pack**
A JSON manifest that describes a collection of files to load (images, audio, tilemaps, etc.) under a single `this.load.pack('key', 'pack.json')` call. Useful for organizing large projects into logical loading chunks without calling individual loader methods for every asset.

**Atlas (see Texture Atlas)**

**Audio Sprite**
A single audio file that contains multiple distinct sound effects or music clips concatenated together, accompanied by a JSON marker file that describes the start time and duration of each clip. Loaded with `this.load.audioSprite()`. Reduces HTTP requests and is especially useful on mobile.

**Audio Unlock Gesture**
Browsers block auto-play of audio until the user interacts with the page (a click, tap, or keypress). Phaser detects this restriction automatically and queues audio to begin on the first valid input event. You do not need to handle this manually, but you should be aware that audio will be silent until that first gesture fires.

**AUTO type**
The `Phaser.AUTO` renderer constant passed in the Game config's `type` field. Phaser will attempt to use WebGL first; if the browser does not support it, it falls back to Canvas automatically. Use `Phaser.WEBGL` or `Phaser.CANVAS` to force a specific renderer.

---

## B

**Batch / Draw Call Batching**
The renderer groups as many Game Objects as possible into a single GPU draw call to reduce CPU–GPU round-trips. Objects sharing the same texture (or texture atlas) and blend mode are automatically batched. Switching textures or blend modes between objects breaks the batch, so atlases are critical for performance.

**Bitmap Font**
A font rendered from a pre-generated texture atlas of glyphs plus an XML/JSON descriptor file (`this.load.bitmapFont()`). Faster to render than dynamic text because no font rasterization happens at runtime; ideal for score displays or HUDs.

**BitmapText**
A Game Object that renders text using a Bitmap Font. Unlike `Text`, it does not use the Canvas 2D text API; every character is a textured quad, making it very GPU-friendly.

**Blend Mode**
Controls how a Game Object's pixels are composited over what is already drawn (Normal, Add, Multiply, Screen, etc.). Set via `gameObject.setBlendMode()`. Non-Normal blend modes break texture batching with adjacent objects.

**Body (physics)**
The physics representation attached to a Game Object — a shape with mass, velocity, and collision properties. In Arcade Physics bodies are always rectangles or circles; in Matter Physics bodies can be arbitrary polygons.

**Bounce**
A coefficient (`0`–`1`) on an Arcade Physics body that controls how much velocity is retained after a collision. `bounce = 0` means no rebound; `bounce = 1` means a perfectly elastic collision. Set via `body.setBounce(x, y)` or `body.bounce.set()`.

**Bounds (see World Bounds)**

**Bundler Build**
The practice of running Phaser through a JavaScript bundler (Webpack, Vite, esbuild, Rollup, etc.) to tree-shake unused modules, transpile, and produce an optimized production bundle. Phaser ships ES module exports so modern bundlers can eliminate large subsystems (e.g., Matter Physics) if unused. Always verify the recommended bundler config in current Phaser docs, as build tool APIs change frequently.

---

## C

**Camera**
The viewport through which a Scene is rendered. Every Scene has a default camera (`this.cameras.main`). A camera has a position and size in world space, and maps to a rectangle on the screen. Multiple cameras can exist in a Scene simultaneously (e.g., a minimap).

**Camera Deadzone**
A rectangular region in the centre of a camera. When the followed target moves within the deadzone, the camera does not scroll; the camera only moves once the target exits the deadzone. Set via `camera.setDeadzone(width, height)`.

**Camera Fade**
An effect that transitions the camera to or from a solid colour over a duration. `camera.fade(duration, red, green, blue)` fades out; `camera.fadeIn()` reveals from black. Useful for scene transitions.

**Camera Flash**
A momentary full-screen colour overlay that quickly fades away, produced by `camera.flash(duration, red, green, blue)`. Commonly used for explosion impacts or taking damage.

**Camera Follow / Lerp**
`camera.startFollow(gameObject)` makes the camera track a target, centering it in the viewport. The optional `lerpX` / `lerpY` arguments (0–1) apply linear interpolation so the camera glides toward the target rather than snapping, producing a smooth follow effect.

**Camera Shake**
`camera.shake(duration, intensity)` rapidly offsets the camera position for a cinematic screen-shake effect. The offset is random each frame and decays over the duration.

**Camera Zoom**
Scales the camera's view — `camera.setZoom(2)` makes everything appear twice as large. Zoom is applied around the camera's origin.

**Canvas Renderer**
The fallback renderer that uses the browser's 2D Canvas API. Slower than WebGL for large numbers of objects but universally supported. Selected automatically by `Phaser.AUTO` when WebGL is unavailable, or forced with `Phaser.CANVAS`.

**Capacitor / Electron Packaging**
Ways to distribute a Phaser web game as a native mobile or desktop app. Capacitor wraps the game in a WebView inside an iOS/Android shell. Electron embeds Chromium for Windows/macOS/Linux. Neither changes Phaser's code — they provide the native container. Refer to each project's own documentation for setup specifics.

**Children (Group)**
The collection of Game Objects managed by a Group. Accessed via `group.getChildren()`. Calling methods on the Group (e.g., `group.setVelocityY(200)`) iterates all children.

**Collider**
An Arcade Physics object created by `this.physics.add.collider(objectA, objectB, callback)` that resolves overlapping bodies by separating them and optionally invoking a callback. Distinguished from Overlap, which detects intersection without separation.

**Create() (lifecycle method)**
The second lifecycle method called in a Scene (after `preload`). Assets are guaranteed to be loaded here. You instantiate Game Objects, set up physics, create animations, and wire up input in `create()`. Called once per Scene start.

**Cursor Keys**
An object returned by `this.input.keyboard.createCursorKeys()` containing references to the four arrow keys plus Shift and Space. Each property (e.g., `cursors.left`) is a `Key` object whose `isDown` property you check each frame in `update()`.

**Custom Plugin**
A class extending `Phaser.Plugins.BasePlugin` (global) or `Phaser.Plugins.ScenePlugin` (scene-scoped) that packages reusable functionality and can be registered in the Game config under `plugins`. Plugins gain access to the game or scene instance automatically on registration.

---

## D

**Dead Zone (see Camera Deadzone)**

**Deadzone (input)**
In gamepad input, the range of stick values near center that are treated as zero to prevent drift. Phaser's Gamepad plugin exposes threshold settings for this. (Distinct from Camera Deadzone.)

**Depth (z-order)**
An integer on every Game Object controlling its rendering order within a Scene's display list. Higher depth = drawn on top. Set via `gameObject.setDepth(n)`. Objects at the same depth render in display-list order. Phaser does not use true 3D z-buffering — depth is a sorted 2D layer value.

**Display List**
The ordered collection of Game Objects in a Scene that the renderer iterates each frame. Objects are drawn back-to-front according to their position in the list (and depth value). `this.children` in a Scene is the display list. Adding an object via `this.add` appends it to this list.

**Drag (physics)**
A damping force applied opposite to a body's velocity on each frame, simulating air resistance or friction. Set via `body.setDrag(x, y)`. Drag is multiplicative and reduces velocity gradually; it is distinct from friction (which acts at contact surfaces in Matter).

**Dynamic Body**
An Arcade Physics body that moves, is affected by gravity and velocity, and participates in collision resolution with other bodies. Contrasted with Static Body, which never moves.

---

## E

**Elastic Collision (see Bounce)**

**Emitter (see Particle Emitter)**

**Event Emitter**
Phaser's internal publish/subscribe system built on Node.js-style EventEmitter semantics. Every Scene, Game Object, and many managers extend `Phaser.Events.EventEmitter`. Subscribe with `.on('event', handler)`, unsubscribe with `.off()`, fire with `.emit()`. Phaser also provides a global `EventEmitter` at `this.game.events`.

---

## F

**Frame**
A rectangular region within a texture (or spritesheet) representing one image. Frames are identified by index (number) or name (string in an atlas). A Sprite displays one frame at a time; animations sequence through frames over time.

**FrameRate**
The playback speed of an animation, expressed in frames per second. Set in the animation config as `frameRate: 12`. Higher values play the animation faster. Independent of the game's rendering frame rate.

**FIT (Scale Mode)**
A Scale Manager mode that scales the game canvas up or down uniformly to fit inside the browser window while preserving the aspect ratio, possibly leaving letterbox/pillarbox bars. One of several modes; see also RESIZE. Verify exact mode names in current Phaser Scale Manager docs.

---

## G

**Game (Phaser.Game)**
The root object of a Phaser application. Created with `new Phaser.Game(config)`. It owns the renderer, the SceneManager, the input manager, and all other global systems. Typically instantiated once when your page loads.

**Game Config**
A plain JavaScript object passed to `new Phaser.Game(config)` that configures the renderer type, canvas dimensions, background colour, physics system, scale mode, scene list, and more. Key fields include `type`, `width`, `height`, `backgroundColor`, `scene`, `physics`, and `scale`.

**Game Loop**
The central heartbeat of the engine: a recurring cycle (tied to `requestAnimationFrame`) that calls `update()` then `render()` on every active Scene each frame. Phaser targets 60 fps by default but adapts to the display's refresh rate. The game loop also fires the `step` event on `this.game.events` each tick.

**GameObjectCreator (this.make)**
A factory accessed as `this.make` inside a Scene that creates Game Objects without automatically adding them to the Scene's display list or update list. Use `this.make` when you want to construct an object, configure it, and decide later (or never) whether to display it.

**GameObjectFactory (this.add)**
A factory accessed as `this.add` inside a Scene that creates a Game Object and immediately adds it to the Scene's display list. The most common way to create Images, Sprites, Text, Graphics, etc. (`this.add.image(...)`, `this.add.sprite(...)`).

**GameObject**
The base class for all renderable and interactive things in a Scene: Images, Sprites, Text, Graphics, Particles, etc. Provides common properties (x, y, depth, alpha, visible) and methods shared across all object types.

**Graphics**
A Game Object (`this.add.graphics()`) that lets you draw shapes imperatively using a Canvas-like API (`fillRect`, `strokeCircle`, `lineTo`, etc.). Useful for debug overlays and procedural shapes. Each draw command re-renders the object, so complex Graphics objects can be slow; consider `RenderTexture` for static content.

**Gravity**
A constant acceleration applied to physics bodies each frame, pulling them in a direction (typically downward). In Arcade Physics, world gravity is set in the config (`physics.arcade.gravity`) and can be overridden per-body. In Matter Physics, gravity is a world setting.

**Group**
A container that manages a collection of Game Objects and optionally a pool of inactive/active objects for reuse. Created with `this.add.group()`. Groups can apply batch operations (setVelocity, setAlpha, etc.) to all children and integrate with the physics system as a `StaticGroup` or `physicsGroup`.

---

## H

**HTML5 Canvas (see Canvas Renderer)**

---

## I

**Image**
The simplest visual Game Object: a single static texture frame with no animation. Created via `this.add.image(x, y, 'key')`. Use Image for non-animated assets (backgrounds, UI elements); use Sprite when you need animation or interactive frame control.

**Input Manager**
The global system (`this.input`) that tracks pointer (mouse/touch), keyboard, and gamepad events and routes them to registered Game Objects. Coordinates are automatically translated between screen space and world/camera space.

**Interactive (setInteractive)**
Calling `gameObject.setInteractive()` registers the object with the Input Manager so it can receive pointer events (pointerdown, pointerup, pointerover, pointerout, pointermove). Pass a hit area shape as an argument if the default bounding box is insufficient.

---

## J

**JSON Loader**
`this.load.json('key', 'path.json')` loads a JSON file into the cache. Retrieved later with `this.cache.json.get('key')`. Used for level data, dialogue trees, config, or any structured data your game needs at runtime.

---

## K

**Key**
An object (`Phaser.Input.Keyboard.Key`) representing a single keyboard key. Created by `this.input.keyboard.addKey(keyCode)`. Exposes `isDown`, `isUp`, `justDown`, and `justUp` properties for polling-style input checks in `update()`.

**Keyboard Plugin**
The input sub-system (`this.input.keyboard`) that handles all keyboard interaction. Provides `createCursorKeys()`, `addKey()`, `addKeys()`, and events like `keydown` and `keyup`. Can be disabled in the Game config if keyboard input is not needed.

---

## L

**Layer (see Tile Layer)**

**Lerp (see Camera Follow / Lerp)**

**Lifecycle (see Scene Lifecycle)**

**Loader**
The asset loading system (`this.load`) available inside a Scene's `preload()` method. Exposes methods for every supported asset type (`image`, `audio`, `tilemapTiledJSON`, `spritesheet`, `atlas`, etc.). Phaser batches and executes all queued loads before `create()` is called, showing a loading bar if you configure one.

**localStorage Save**
Browser-native key-value storage (`window.localStorage`) commonly used in Phaser games to persist high scores, settings, and progress between sessions. Not part of Phaser itself — you use the standard Web Storage API directly. Data is stored as strings, so serialize objects with `JSON.stringify` / `JSON.parse`. Mobile WebViews and Electron also support `localStorage`.

---

## M

**Matter Physics**
The full rigid-body physics engine bundled with Phaser, based on the Matter.js library. Supports arbitrary convex/concave polygon bodies, joints, constraints, sleeping bodies, and accurate collision normals. More powerful but more CPU-intensive than Arcade Physics. Enabled via `physics: { default: 'matter' }` in the Game config.

**Matter World**
The simulation container in Matter Physics (`this.matter.world`). Manages all Matter bodies and constraints, runs the simulation step each frame, and exposes settings for gravity, bounds, and debug rendering.

---

## N

**Nine Slice**
A scaling technique for UI panels where the texture is divided into 9 regions (corners, edges, center) so corners remain pixel-perfect while the center stretches. Phaser supports this via `NineSlice` Game Object introduced in recent versions — check current docs for availability.

---

## O

**Object Layer**
A layer in a Tiled map that contains objects (rectangles, polygons, points, tiles used as object stamps) rather than tile data. Used to mark spawn points, trigger zones, or enemy placements. Accessed in Phaser via `tilemap.getObjectLayer('name').objects`.

**Object Pooling**
A performance pattern where a fixed set of Game Objects is created upfront, and "fired" objects are deactivated (set inactive/invisible) rather than destroyed. When a new object is needed, an inactive one is reactivated. Reduces garbage collection pauses. Implemented in Phaser via `Group` with `createMultiple` and `get()` / `killAndHide()`.

**Origin / Anchor**
A normalized point (0–1 in each axis) relative to a Game Object's width and height that defines its local pivot for positioning, rotation, and scaling. Default is `(0.5, 0.5)` — the center. Set via `setOrigin(x, y)`. `setOrigin(0, 0)` places the origin at the top-left corner.

**Overlap**
An Arcade Physics check (`this.physics.add.overlap(objectA, objectB, callback)`) that fires the callback when two bodies intersect, without separating them. Use for pickups, triggers, or hit detection where you want to detect contact but not block movement.

---

## P

**Particle Emitter**
A system for spawning large numbers of lightweight visual particles (sparks, smoke, confetti, etc.). Created via `this.add.particles(x, y, 'textureKey', config)` in Phaser 3.60+. Config controls emission rate, lifespan, speed, scale, alpha, gravity, and many other properties. Emitters are highly optimized and batch-rendered.

**Physics Group**
A Group where each child automatically has a physics body attached. Created with `this.physics.add.group()` (Arcade) or `this.matter.add.group()` (Matter). Colliders and overlaps can reference the entire group rather than individual objects.

**Pixel Art Mode**
Setting `pixelArt: true` in the Game config disables texture smoothing (antialiasing) so that nearest-neighbor sampling is used, preserving sharp pixel edges. Also enables canvas pixel rounding. Essential for pixel-art games.

**Pipeline (WebGL Pipeline)**
A named WebGL shader program and its render state used by the WebGL renderer. The default pipeline renders textured quads. Custom pipelines can implement post-processing effects (glitch, bloom, CRT scanlines) and are assigned to Game Objects via `setPostPipeline()` or `setPipeline()`. Check current Phaser Pipeline docs for the correct API.

**Pointer / Input Events**
Events fired by mouse clicks, touch taps, or stylus input. Interactive Game Objects emit `pointerdown`, `pointerup`, `pointermove`, `pointerover`, `pointerout`, and `pointerdrag`. The `pointer` argument passed to callbacks exposes `worldX`, `worldY`, and button state. Access globally via `this.input.on('pointerdown', ...)`.

**Preload() (lifecycle method)**
The first lifecycle method called in a Scene. Queue all asset loads here using `this.load.*` methods. Phaser will not advance to `create()` until all queued loads complete. Do not create Game Objects in `preload()`.

**Preloader Scene**
A dedicated Scene (commonly called `Preloader` or `Boot`) whose sole job is loading assets for other scenes. It typically shows a progress bar and then launches the next scene via `this.scene.start('GameScene')` once loading is complete. Keeps the main game scene clean of loading logic.

---

## R

**Registry**
A global key-value store (`this.registry`, backed by `game.registry`) shared across all Scenes. Used to pass data between Scenes without coupling them. `registry.set('score', 0)`, `registry.get('score')`. The registry also emits `changedata` events so Scenes can react to value changes.

**RenderTexture**
A Game Object that acts as an off-screen canvas you can draw other objects onto once, then display as a texture. Useful for baking complex static backgrounds or building a custom render surface. Created via `this.add.renderTexture(x, y, width, height)`.

**Renderer (WebGL/Canvas)**
The system responsible for drawing every frame to the screen. Phaser supports two renderers: WebGL (hardware-accelerated, supports custom shaders and post-processing) and Canvas (CPU-based 2D drawing API). Selected via the `type` field in the Game config. Most features work on both, but some advanced effects are WebGL-only.

**RESIZE (Scale Mode)**
A Scale Manager mode that resizes the game canvas to fill the browser window exactly, changing the game's logical resolution to match. This means the amount of world visible changes as the window resizes, unlike FIT which keeps logical resolution constant. Verify exact behaviour and mode name in current Phaser Scale Manager docs.

---

## S

**Scale Manager**
The system (`this.scale`) that manages the relationship between the game's logical (design) resolution and the actual browser window or device screen. Handles device pixel ratio, orientation changes, fullscreen, and the various scale modes (FIT, RESIZE, NONE, etc.). Configured via the `scale` block in the Game config.

**Scene**
The primary organizational unit in Phaser. A Scene is a self-contained module with its own display list, update loop, cameras, physics world, and input handlers. Games are composed of multiple Scenes (menus, gameplay, UI overlays) that can run simultaneously or be swapped. A Scene class implements `preload()`, `create()`, and `update()`.

**Scene Lifecycle**
The sequence of events a Scene goes through: `init` (receives data) → `preload` (load assets) → `create` (build world) → `update` (frame loop) → `shutdown` / `destroy`. Phaser also fires events on the Scene's event emitter for each transition (`'create'`, `'shutdown'`, etc.) that you can hook into for cleanup.

**SceneManager**
The global manager (`this.scene`) that orchestrates all Scenes: starting, stopping, pausing, resuming, sleeping, and waking Scenes. Also handles scene layering (which Scene renders on top) and data passing between Scenes. Common methods: `start()`, `stop()`, `pause()`, `resume()`, `launch()`, `sleep()`, `wake()`, `get()`.

**ScenePlugin (this.scene)**
Inside a Scene, `this.scene` is a ScenePlugin instance that proxies commands to the global SceneManager for the current Scene. It adds convenience so you can call `this.scene.start('NextScene')` rather than accessing the manager directly.

**setInteractive (see Interactive)**

**Sound Manager**
The global audio system (`this.sound`). Manages playback of loaded audio assets across all scenes, handles the audio context unlock gesture, and provides volume/mute controls at the global level. Per-sound control is handled on the `Sound` object returned by `this.sound.add('key')`.

**Sprite**
A Game Object that displays a texture frame and supports animation playback. The most common interactive Game Object. Created via `this.add.sprite(x, y, 'key')`. Provides `play('animKey')`, `anims.stop()`, and animation-event callbacks.

**Spritesheet**
A single image containing a grid of uniformly-sized frames. Loaded with `this.load.spritesheet('key', 'path', { frameWidth, frameHeight })`. Phaser auto-generates frame indices (0, 1, 2, …) by slicing the image into rows and columns. Used to define animations.

**State Machine**
A design pattern (not a built-in Phaser class) for managing game object behaviour by tracking a current state (idle, walk, jump, attack) and defining legal transitions between states. Commonly implemented as a plain JS class or using a community library. Essential for complex enemy AI and player controllers.

**Static Body**
An Arcade Physics body that never moves and is never affected by gravity or collisions pushing it. Used for platforms, walls, and terrain. Created via `this.physics.add.staticImage()` or `this.physics.add.staticGroup()`. Cheaper than Dynamic bodies; must be manually repositioned if you do move it, and `body.reset()` called to refresh.

---

## T

**Text**
A Game Object that renders a string using the browser's Canvas 2D text API. Created via `this.add.text(x, y, 'string', style)`. Flexible but creates a new texture each time the string changes. For high-performance HUDs with many updates, prefer BitmapText.

**Texture**
An image uploaded to the GPU (in WebGL) or held in memory (in Canvas). Every loaded image, spritesheet, or atlas produces a Texture in the TextureManager. Game Objects reference textures by key. Textures contain one or more Frames.

**Texture Atlas**
A single image containing many sub-images packed efficiently, accompanied by a JSON descriptor that names each region. Loaded with `this.load.atlas('key', 'image.png', 'atlas.json')`. Tools like TexturePacker or Shoebox generate atlases. Atlases are the primary way to reduce draw call breaks — objects sharing an atlas batch together.

**TextureManager**
The global manager (`this.textures`) that stores all loaded textures and frames. Provides methods to create textures programmatically, add frames, and retrieve them. Rarely accessed directly in normal game code.

**Tiled**
A popular, free, open-source tile map editor (mapeditor.org). Produces `.tmx` (XML) or JSON-format tile maps. Phaser has first-class support for the Tiled JSON format via `this.load.tilemapTiledJSON()`. Use the Tiled JSON export (not TMX) for Phaser.

**Tile Layer**
A layer in a Tiled map that holds a grid of tile indices referencing a Tileset. In Phaser, created as a `TilemapLayer` via `tilemap.createLayer('layerName', tileset, x, y)`. Supports Arcade Physics collision via `layer.setCollisionByExclusion([-1])` or similar.

**Tilemap**
A 2D grid of tile references used to build levels. Loaded from Tiled JSON with `this.make.tilemap({ key: 'mapKey' })`. The Tilemap object manages multiple Tile Layers and Object Layers, and handles coordinate conversion between tile space and world space.

**Tileset**
A texture containing individual tile images referenced by index. Added to a Tilemap with `tilemap.addTilesetImage('tilesetNameInTiled', 'textureKey')`. A map can use multiple tilesets.

**Timeline**
A Phaser object (available in recent versions) that sequences multiple Tweens, function calls, and delays into a single coordinated chain. Cleaner than nesting `onComplete` callbacks. Check current Phaser docs for the Timeline API.

**Tint**
A colour applied multiplicatively to a Game Object's texture pixels, tinting them toward the given colour. Set via `gameObject.setTint(0xff0000)` (red tint) or with per-corner tints for gradient effects. Set `clearTint()` to remove.

**TilemapLayer (see Tile Layer)**

**Transform**
The combined position (x, y), rotation (angle/rotation), and scale (scaleX, scaleY) properties of a Game Object. Phaser computes a world transform matrix from these for rendering and physics queries.

**Tween**
An animation of one or more numeric properties of a Game Object over time, with configurable easing, duration, delay, yoyo, and repeat. Created with `this.tweens.add({ targets, props, duration, ease, ... })`. Tweens are managed by the TweenManager (`this.tweens`) and do not require manual update calls.

**TweenManager**
The Scene-level manager (`this.tweens`) that creates, tracks, and updates all Tweens. Tweens are automatically removed when complete. Also provides `this.tweens.chain()` for sequential tweens and `this.tweens.timeline()` in newer versions.

---

## U

**Update() (lifecycle method)**
The per-frame lifecycle method called on a Scene every game loop tick after rendering setup. Receives `time` (total elapsed ms) and `delta` (ms since last frame) arguments. All game logic that must run continuously — movement, input polling, AI — belongs here.

**Update List**
A secondary list (alongside the display list) that tracks which Game Objects have an `update()` method and should receive per-frame calls. Objects added via `this.add` that implement `preUpdate` are automatically managed here.

---

## V

**Velocity**
The speed and direction of a physics body per second, expressed as a 2D vector. Set with `body.setVelocity(x, y)` or `body.setVelocityX(v)` / `body.setVelocityY(v)`. Velocity is integrated into position each frame by the physics world.

**Visible**
A boolean property on every Game Object controlling whether it is drawn. `gameObject.setVisible(false)` hides the object without removing it from the display list or stopping its physics. Toggling visibility is cheaper than adding/removing from the scene.

---

## W

**WebGL Renderer (see Renderer)**

**World Bounds**
A rectangular boundary set on the Arcade Physics world (`this.physics.world.setBounds(x, y, w, h)`). When `body.setCollideWorldBounds(true)` is called on a body, the body will collide and not pass outside this rectangle. Bounce applies at world bounds just as with object colliders.

---

## X

**XML Bitmap Font (see Bitmap Font)**

---

## Y

**Yoyo**
A Tween option (`yoyo: true`) that causes the tween to play forward, then reverse back to the start, before completing. Combine with `repeat: -1` for an infinitely looping ping-pong animation without manually reversing property values.

---

## Z

**Z-Order (see Depth)**

**Zone**
A transparent, non-rendered Game Object with a defined rectangular (or custom-shape) area, used purely for input hit-testing or as an invisible trigger region. Created via `this.add.zone(x, y, width, height)`. Call `setInteractive()` on it to receive pointer events over that area without any visible graphic.

---

*Last reviewed: June 2026. API details may change — always cross-reference with the official Phaser docs at phaser.io/docs.*
