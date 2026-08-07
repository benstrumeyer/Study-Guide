# Phaser.js — The Complete 2D Game Development Ladder

Phaser is a mature, actively-maintained open-source framework for making 2D games that run in a browser tab. It wraps the renderer (WebGL/Canvas), the game loop, physics, input, audio, and asset loading into one cohesive API, so you spend your time on game logic instead of plumbing. This lesson walks all ten rungs of the skill ladder, from booting a blank canvas to shipping a production build. By Level 10 you will be able to: boot a game, place and animate sprites, drive them with keyboard/pointer input, simulate physics (both simple AABB and full rigid-body), architect multi-scene flow with shared state, build real levels from Tiled tilemaps with camera and audio, structure a production asset pipeline and entity/state architecture, profile and optimize performance, and finally bundle, scale, and deploy a shippable game while thinking like an architect of decoupled systems.

Each level builds directly on the last: the display list from Level 2 is what input in Level 3 pushes around; the animation state machine from Level 4 becomes the controller Level 5's physics body obeys; Level 6's scenes are the shell that Level 7's tilemap worlds live inside; Level 8's architecture is what makes Level 9's performance work sustainable; and Level 10 packages everything that came before. Skipping rungs will leave real gaps — this is a ladder, not a menu.

A standing caveat that applies throughout: Phaser's API evolves between major versions. Method names, event names, and config keys shown here are correct as taught, but always verify specifics against the current Phaser docs (phaser.io/docs) before shipping.

## How to use this lesson

Read top to bottom the first time — the intuition sections build on each other. After that, treat each Level section as a standalone reference you can jump back to. Use the "Prove it" line at the end of each level as a checkpoint: if you can't build that artifact from memory, you haven't fully internalized that level yet. Ask questions aloud as you go; the goal is a spoken conversation, not a monologue.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Boot a minimal `Phaser.Game`: config, renderer choice, the `preload/create/update` loop driven by `requestAnimationFrame` |
| 2 | Beginner | Load and place images/sprites; control the display list via origin, depth, and transforms |
| 3 | Novice | Drive objects with keyboard (polling) and pointer (events), including drag |
| 4 | Novice | Slice spritesheets/atlases into named animations played per-instance |
| 5 | Intermediate | Arcade Physics: velocity, gravity, AABB collision, colliders vs overlaps, a basic platformer |
| 6 | Intermediate | Multi-scene architecture: lifecycle, parallel scenes, the registry for cross-scene state |
| 7 | Advanced | Tiled tilemaps, camera follow/bounds/effects, sound manager and the audio-unlock gesture |
| 8 | Advanced | Production asset pipeline (Preloader, packs, atlases), entity classes, save/load, event decoupling |
| 9 | Expert | Matter.js physics for rotation/constraints; performance engineering (pooling, batching, profiling) |
| 10 | Master | Bundling, Scale Manager, deployment, desktop/mobile wrapping, whole-game architecture |

---

## Level 1 — Boot the Canvas: Game Config and the Loop

**Capability:** Write a minimal `Phaser.Game` from scratch — set `type`, `width`, `height`, `backgroundColor`, wire a scene with `preload`/`create`/`update`, and understand that the loop runs on `requestAnimationFrame` inside a browser tab, not a compiled engine binary.

**Cluster:** the Game instance and what boot actually does; the config object; the renderer (AUTO/CANVAS/WEBGL); the `requestAnimationFrame` game loop; the `preload → create → update` lifecycle via the function-set shorthand; `file://` vs a local dev server.

### Teaching

Think of Phaser as a renderer plus a clock plus a system bus. `new Phaser.Game(config)` triggers a cascade: it validates your config, creates (or finds) a `<canvas>` element and injects it into the DOM, spins up a **renderer** (WebGL or 2D Canvas depending on browser support and your `type` setting), starts an internal event-driven System Bus that subsystems use to talk to each other, boots every subsystem your config enables (Input Manager, Sound Manager, Texture Manager, Animation Manager...), and finally starts the **Game Loop**. The Game instance is a singleton per canvas — you construct it once and rarely touch it again directly.

`type` controls the renderer choice: `Phaser.AUTO` tries WebGL first and falls back to Canvas — almost always the right default. `Phaser.WEBGL` demands WebGL and throws if unavailable; `Phaser.CANVAS` forces the CPU-based 2D API. WebGL batches draw calls and supports shaders; Canvas is slower for many objects but universally supported. For simple shapes this choice is invisible; it matters once you're drawing hundreds of sprites or want post-processing.

The loop itself is driven by the browser's `requestAnimationFrame` (rAF), which fires right before the browser paints the next frame — roughly every 16.67ms at 60Hz. Each tick, Phaser advances its Time subsystem (computing `delta`, the milliseconds since the last frame), runs the Scene Manager (which updates active scenes), runs the renderer (which walks the display list and draws), then re-schedules itself via rAF. Your `update(time, delta)` is called inside that Scene Manager step. `time` is total elapsed ms since start; `delta` is milliseconds since the last frame — you'll use `delta` from Level 3 onward to make motion frame-rate-independent, because rAF's cadence varies with the display's actual refresh rate (60Hz, 120Hz, or throttled in a backgrounded tab).

Content is organized into **Scenes** — self-contained contexts with their own display list, cameras, input, and (optionally) physics world. For a single-scene prototype, Phaser accepts a **scene function set**: a plain object `{ preload, create, update }` instead of a full class, which Phaser silently wraps into a Scene. Inside all three functions `this` is bound to the live Scene instance, giving you `this.add`, `this.load`, `this.input`, etc. — provided you use `function` declarations, not arrow functions (arrows capture the outer `this`, which is not the Scene, and this is the single most common "why is `this.add` undefined" bug).

The three lifecycle hooks have a clean division of labor: **`preload()`** is the loading dock — queue asset downloads with `this.load.*`, and Phaser will not proceed until they resolve. **`create()`** is the setup crew, called exactly once after loading finishes — build your scene here. **`update(time, delta)`** is the performance itself, called every single frame forever — this is where things move and react. The core mental model: `create` is a constructor; `update` is a loop body. Anything meant to happen once belongs in `create`; if you put one-time setup in `update` you'll spawn a new copy of it 60 times a second.

Finally: Phaser runs fine from `file://` for trivial pages with no external assets, but the moment you `this.load.image(...)` or similar, the browser's same-origin policy blocks the underlying XHR/fetch request from a `file://` origin. The fix is any tiny local HTTP server — `npx serve .`, `python -m http.server 8080`, or an editor's "Live Server" button. Start doing this from Level 2 onward.

**Prove it:** Stand up a single HTML page that creates a `Phaser.Game`, draws something (text, a rectangle, a circle) to the canvas in `create()`, and logs a frame counter in `update()` — demonstrating that `update()` runs every frame while `create()` runs exactly once.

---

## Level 2 — Your First Sprite and the Display List

**Capability:** Load an image with `this.load.image`, place it with `this.add.image`/`sprite`, and control layering and transform via `x/y`, `scale`, `rotation`, `alpha`, `tint`, `visible`, and `depth`; understand `setOrigin`, and the `Image` vs `Sprite` distinction; know that `this.add` (factory) registers on the display list while `this.make` does not.

**Cluster:** loading via `this.load.image` in `preload`; placement via `this.add.image`/`sprite`; GameObjectFactory (`this.add`) vs GameObjectCreator (`this.make`); the display list and depth/z-ordering; origin/anchor; position/scale/rotation/alpha/tint/visibility; `Image` vs `Sprite`.

### Teaching

Picture a theater stage: the canvas is the stage, and every `this.add.image(...)` or `this.add.sprite(...)` call in `create()` hands a cutout to the stage manager, who pins it on top of the current pile. That ordered pile is the **display list** — a flat array, not a tree like the DOM. Phaser draws it back-to-front each frame, so **lower index = drawn first = appears behind**, unless you override that with `depth`.

The asset pipeline for this level is preload → texture manager → create. `this.load.image('sky', 'assets/sky.png')` in `preload()` downloads the file and stores it in the **TextureManager** under the string key `'sky'` — every later reference uses that key, never the URL again. Nothing in `create()` can reference an asset not declared in `preload()`.

Phaser gives you two lightweight display objects for pictures: **`Image`** (a single static texture frame, no animation support, lighter) and **`Sprite`** (adds the `AnimationState` component for playback, used from Level 4 onward). Use `Image` until you need animation.

**`this.add`** (the GameObjectFactory) creates an object and immediately appends it to the display list — the 95%-of-the-time tool. **`this.make`** (the GameObjectCreator) constructs the object but does *not* add it to the display list; you get an object you can configure before deciding to show it (or never show it), via `this.add.existing(obj)` later, or by passing `add: true` in the make config.

**Origin** is the grip point — a fractional anchor `(originX, originY)` relative to the object's width/height, defaulting to `(0, 0)`, the top-left corner. Setting `setOrigin(0.5)` moves the grip to the center; `setOrigin(0.5, 1)` to bottom-center (natural for a character standing on ground). Changing origin does not move pixels in memory — it shifts which point is used as the anchor for positioning, rotation, and scaling. This matters immediately: **rotation always happens around the origin**. With the default top-left origin, `setAngle(45)` makes the object swing like it's pinned at a corner; center the origin first if you want it to spin in place.

Every GameObject exposes a consistent transform surface: `x`/`y` (position, via `setPosition`), `scaleX`/`scaleY` (via `setScale`, 1 = original size), `rotation` (radians) / `angle` (degrees, a convenience alias), `alpha` (0–1 opacity), `tint` (multiplicative color overlay via `setTint(0xRRGGBB)` — this multiplies pixel values, so tinting a dark image toward red still looks dark; tinting works best on light or grayscale sources), `visible` (boolean, hides without removing from the list or disabling physics — cheaper than adding/removing), and `depth` (an integer z-order override). All setters return `this`, so you can chain: `this.add.image(400,300,'logo').setOrigin(0.5).setScale(0.8).setAngle(45)`.

**Depth** solves the problem of managing raw list order as a game grows: objects are sorted by depth ascending before rendering (higher depth = drawn in front), falling back to list order when depths tie. Depth defaults to `0` for everything, which is exactly why unset objects render in the order you added them.

To truly remove an object, `object.destroy()` frees it and invalidates the reference. `setVisible(false)` merely hides it — it's still in the list, still costing a (cheap) iteration, and its physics body (once you have one) stays active.

**Prove it:** Load two images, place them, set one's origin to center and rotate it, then use `setDepth` to control draw order between three overlapping objects — proving you own the display list rather than following an example blindly.

---

## Level 3 — Input: Driving Objects with Keyboard and Pointer

**Capability:** Drive a game object with `createCursorKeys()`/`addKey()`, polling state in `update()`; know when to prefer event listeners (`keydown`/`keyup`) over polling; call `setInteractive()` and attach pointer events; understand the `InputManager` sits between the DOM and your objects.

**Cluster:** keyboard plugin, polling vs event-driven input, pointer/mouse/touch events, `setInteractive` and pointer events on game objects, the `InputManager`, frame-by-frame input reading.

### Teaching

The foundational distinction of this level: holding a piano key vs pressing a vending-machine button. Holding produces continuous output for as long as you press — that's **polling**: each frame Phaser asks "is this key still down?" Pressing produces one discrete signal — that's an **event**: it fires once, the callback runs, done. Continuous character movement wants polling; firing a bullet, clicking a button, or toggling a menu wants an event. Wiring everything to events makes movement stutter or re-fire every frame; wiring movement to polling but forgetting `isDown` checks makes actions retrigger uncontrollably. Getting this boundary right is the core skill here.

Architecturally: the engine-level `InputManager` (on `game.input`) absorbs raw browser events (`mousedown`, `touchstart`, `keydown`, etc.) and normalizes them across devices — you rarely touch this directly. Each Scene gets its own `InputPlugin` at `this.input`, which is what you actually call; it knows which game objects live in that scene and routes events accordingly.

The keyboard side: `this.input.keyboard.createCursorKeys()` returns a ready object with `up`/`down`/`left`/`right`/`shift`/`space` — each a `Key` object with `isDown` (true every frame held — the polling property), `isUp`, and `getDuration()`. WASD isn't included by default; bind it explicitly with `this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.W)`. For one-shot triggers (a jump, not held-movement), use `Phaser.Input.Keyboard.JustDown(key)`, which returns `true` only on the single up-to-down transition frame — using plain `isDown` for a jump lets the player re-jump every frame the key stays held.

The pointer side: `this.input.activePointer` exposes `x`/`y` (canvas-relative) and `worldX`/`worldY` (camera-scroll-adjusted — use these once a camera scrolls, from Level 7 onward). Global clicks: `this.input.on('pointerdown', pointer => ...)`. But game objects are invisible to hit-testing by default — you must opt in with `sprite.setInteractive()` before any `pointerdown`/`pointerup`/`pointerover`/`pointerout`/`pointermove` listener on that object will ever fire. Forgetting this is the most common *silent* failure in Phaser input code: no error, the click just does nothing.

Dragging is a superset of interactivity: `setInteractive()` then `this.input.setDraggable(sprite)` (called on the InputPlugin, not the object), which unlocks `dragstart`/`drag`/`dragend`. The `drag` callback receives `(pointer, dragX, dragY)` — assign those directly to the object's position; they already account for the initial grab offset.

Lifecycle discipline matters: register listeners in `create()`, never in `update()` — attaching inside `update` stacks a fresh listener 60+ times a second. Phaser auto-cleans listeners attached to `this.input` and to game objects when the scene/object is destroyed, but raw `this.input.keyboard.on('keydown-X', fn)` listeners are tied to the keyboard plugin's own lifetime — if a scene restarts repeatedly without an explicit `.off()` pair in `shutdown`, duplicate listeners accumulate and a single keypress fires the action multiple times.

**Prove it:** Make a sprite moveable with arrow keys (polled in `update`, scaled by `delta/1000` for frame-rate independence) and clickable/tappable to teleport it, plus a separate draggable object — covering both polling and event-driven patterns in one scene.

---

## Level 4 — Spritesheets, Atlases, and Animation

**Capability:** Load a spritesheet (`this.load.spritesheet`) or atlas (`this.load.atlas`); define named animations via `this.anims.create` with frame ranges, `frameRate`, `repeat`, `yoyo`; play them per-sprite; handle animation events; flip sprites for direction.

**Cluster:** spritesheets vs texture atlases; loader calls; the global `AnimationManager`; `this.anims.create`, frame ranges, `frameRate`, `repeat`, `yoyo`; playing/chaining animations; animation events (`animationcomplete`, `animationrepeat`); flipping sprites.

### Teaching

Think of a flipbook: a spritesheet is that flipbook flattened into one image, where each "page" is a rectangular **frame**. Phaser doesn't move pixels around at runtime — it just tells the GPU which rectangle of the texture to sample this frame, advancing on schedule.

A **spritesheet** is a single image with uniformly-sized frames in a grid; you supply `frameWidth`/`frameHeight` (and optionally `margin`/`spacing` for padded sheets) and Phaser computes indices automatically (frame 0 top-left, incrementing across rows). A **texture atlas** packs frames of arbitrary size and names them via an accompanying JSON descriptor (Phaser expects the Phaser/Starling JSON Hash format by default — the wrong export preset from your packing tool silently yields an empty frame list). Loaded with `this.load.atlas(key, imageUrl, jsonUrl)`; everything downstream works identically once loaded.

The most important structural idea in this level: **`this.anims`**, the AnimationManager, is a singleton owned by the `Game`, not the scene — animations are *data*, defined once, referenced by name from any sprite in any scene. You define a clip with `this.anims.create({ key, frames, frameRate, repeat, yoyo, ... })`, where `frames` is almost always built via the helper `this.anims.generateFrameNumbers(key, {start, end})` for spritesheets or `generateFrameNames(key, {prefix, start, end, zeroPad})` for atlases. `repeat: -1` means loop forever; `0` means play once; `N` means play N additional times after the first. `yoyo: true` plays forward then backward before repeating.

Per-instance state lives separately: every Sprite carries an **AnimationState** component at `sprite.anims`, tracking the current clip, frame index, elapsed timer, and repeat count *independently per sprite* — two sprites playing "walk" don't share pause state. Each frame, Phaser calls `AnimationState.update(time, delta)` internally: it accumulates `delta`, and once the accumulator crosses `1000/frameRate` ms, it advances a frame and updates the texture crop — no pixel copying, just a different UV rectangle handed to the GPU.

Playing a clip is `sprite.play('walk')` — but the **single most common animation bug** is calling `play()` every `update()` tick without its second argument. Without `play('walk', true)`, every call resets to frame 0, so a 60fps game restarts the clip 60 times a second and the sprite appears frozen or flickers on one frame. That second boolean is `ignoreIfPlaying`: pass `true` and the call becomes a no-op if that clip is already active.

Animation events fire on the sprite instance, not the manager: `sprite.on('animationcomplete', (anim, frame, sprite) => ...)` fires once when a non-looping clip finishes (useful for returning to idle after a jump); `animationrepeat` fires each time a looping clip restarts; `animationupdate` fires on every frame advance (use sparingly — it's noisy, but handy for triggering a footstep sound on a specific frame index). `chain(key)` queues a clip to auto-play when the current non-looping one ends — chaining after a `repeat: -1` clip has no effect since it never "ends."

For direction changes, artists often skip mirrored frames and rely on `sprite.setFlipX(true)`, which negates horizontal scale at the GPU level for free — the conventional approach. One thing to file away for Level 5: `setFlipX` mirrors rendered pixels around the origin, but a physics body's `setOffset()` is expressed in non-flipped space and won't automatically mirror, which can misalign hitboxes on a flipped character.

A practical guard worth internalizing: `this.anims.create()` calls at the top of `create()` will throw a "already exists" warning on scene restart, because the AnimationManager is global and survives scene restarts. Guard with `if (this.anims.exists('walk')) return;` in a dedicated `createAnims()` method.

**Prove it:** Import a walk-cycle spritesheet, define idle/walk/jump animations once globally in `create()`, and play the correct one based on the input state from Level 3 — proving animations are data defined once, not code scattered everywhere.

---

## Level 5 — Arcade Physics: Velocity, Gravity, and Collision

**Capability:** Enable Arcade Physics; distinguish dynamic vs static bodies; set velocity/acceleration/gravity/drag/bounce; understand AABB collision and its limits; wire `collider` vs `overlap`; use groups; tune body size/offset; build a ground-checked jump.

**Cluster:** enabling Arcade Physics in config; dynamic vs static bodies; velocity/acceleration/gravity/drag/bounce; the AABB collision model; `collider` vs `overlap` and their callbacks; groups and static groups; body offset/size; world bounds; a basic platformer controller.

### Teaching

Imagine gluing an invisible rectangle to each sprite — that rectangle has velocity, and the world has a downward tug called gravity. Every frame the physics system asks "how fast is it moving, what forces act on it, did it hit anything?" and moves the rectangle accordingly; the sprite follows. That's Arcade Physics: deliberately simple, rectangles always axis-aligned, collisions resolved by **AABB** (Axis-Aligned Bounding Box) overlap tests. No rotation, no polygons, no friction coefficients — just fast box-vs-box math that scales to hundreds of objects. This simplicity is the entire value proposition: platformers, top-down shooters, brick-breakers, bullet-hell games all run great on AABB. Reach for Matter (Level 9) only when you need real shapes or rotation physics.

The four load-bearing terms: a **dynamic body** moves — gravity, velocity, and collision resolution apply to it (your player). A **static body** never moves — the engine treats it as an immovable obstacle but applies no forces to it (ground, platforms) and it's dramatically cheaper. A **collider** makes two things *block* each other — if a dynamic body tries to pass through, the engine separates them. An **overlap** *detects* shared space without any physical push — coins are overlaps, not colliders. Collider = blocking, overlap = triggering; you will confuse these exactly once.

Activation is a config key: `physics: { default: 'arcade', arcade: { gravity: { y: 600 }, debug: false } }`. Flip `debug: true` during development — it draws a colored outline around every body, letting you see exactly what the engine sees independent of sprite art. `this.physics.add.sprite(x, y, key)` creates a sprite *and* attaches a dynamic body in one call (equivalent to `add.sprite` + `this.physics.world.enable(sprite)`), reachable at `sprite.body`.

For terrain, use `this.physics.add.staticGroup()`, then `.create(x, y, key)` into it — static bodies skip the per-frame force/velocity math entirely. If you ever reposition or `setScale()` a static body after creation, you must call `.refreshBody()` to refresh its internal broadphase cache, or collision silently stops working there.

The forces compose: **velocity** (pixels/second, set directly via `setVelocityX/Y` — the standard technique for responsive platformer movement), **acceleration** (accumulates into velocity each frame, for smooth start/stop feel), **drag** (a per-frame damping opposite velocity, simulating friction — mostly redundant if you set velocity directly rather than via acceleration), and **bounce** (0–1 coefficient for retained velocity after a collision; `setBounce(0.1)` on a player gives landing a bit of physicality). Gravity can be overridden per-body: `body.setGravityY(200)` *adds* to world gravity (not replaces it), while `body.allowGravity = false` exempts a body entirely — essential for coins that should float.

The collision model: every frame the engine moves bodies per their velocity, checks registered colliders/overlaps for intersection, resolves colliders by separating the bodies and zeroing the velocity component along the penetration axis, and fires overlap callbacks without moving anything. `add.collider(a, b, callback, processCallback, context)` and `add.overlap(...)` share the exact same signature — `processCallback` is an optional gate returning `true`/`false` to allow/skip a specific pairing (useful for one-way platforms); `context` should almost always be `this` so callback internals resolve correctly.

Body size rarely matches the sprite frame well out of the box — a character sprite often has empty padding, making collision feel "fat." `body.setSize(w, h)` and `body.setOffset(x, y)` are the standard tuning tools, and this is one of the main "feel" jobs in a platformer; toggle `debug: true` and watch the rectangle while adjusting.

The canonical ground check is `body.blocked.down` — true only *after* a collider registration and this frame's collision resolution, so checking it in `create()` or before physics runs always yields false. Do not use `body.touching.down` for this without understanding the difference: `touching` reflects raw contact before resolution, `blocked` reflects whether the body was actually stopped by a surface — `blocked.down` is the real "am I standing on something" signal, and it's what gates a jump (combined with `Phaser.Input.Keyboard.JustDown` on the jump key, so holding the key doesn't let you re-jump the instant you land).

For collectibles, a dynamic `this.physics.add.group()` holds similar objects; disable gravity per-item (`coin.body.allowGravity = false`) if they should hover. `setCollideWorldBounds(true)` on the player keeps it inside the canvas rectangle and can fire a `worldbounds` event if you opt in via `body.onWorldBounds = true`.

**Prove it:** Build a small platformer — a gravity-bound player that walks and jumps, collides with a static ground/platform group, and overlaps with collectible coins that disappear on pickup — touching every core Arcade concept in one minimal scene.

---

## Level 6 — Scenes, Scene Flow, and State Across Scenes

**Capability:** Write scenes as ES6 classes; use the SceneManager to start/launch/stop/pause/resume/sleep/wake, including a HUD as a parallel overlay; pass init data; walk the full lifecycle; use the registry for cross-scene state instead of globals; route messages via the event emitter.

**Cluster:** Scene as class; the SceneManager; `start`/`launch`/`stop`/`pause`/`resume`/`sleep`/`wake`; parallel scenes; passing data via `scene.start(key, data)`/`init(data)`; the scene lifecycle; the registry; events between scenes; why module-level globals leak.

### Teaching

Picture a theater with one stage but a production team that swaps sets between acts — each `Phaser.Scene` subclass is a set: its own sprites, physics world, cameras, input listeners, update loop. The `SceneManager` is the stage manager calling cues; you decide at runtime which scenes are active, sleeping, paused, or running in parallel. Before scenes, every Phaser game lived in one giant class where the menu, gameplay, and game-over screen fought over the same `create()`/`update()` — scenes give you enforced walls between states of your game, walls you must cross deliberately.

Every scene runs through five lifecycle methods in order: **`init(data)`** (first, before assets load — `data` is whatever was passed to `scene.start(key, data)`/`launch(key, data)`), **`preload()`** (queue loads; the update loop suspends until they resolve), **`create()`** (build the scene graph), **`update(time, delta)`** (every frame while active), and **`shutdown()`** (fires every time the scene stops — the counterpart to `create()` for cleanup). Critically: `shutdown()` fires on *every* stop, including restarts via `scene.start()` on the same scene — so `this.score = 0` set in `create()` resets on every restart, which is desired for "new game" but wrong for anything you meant to persist. That gap is exactly what the registry solves.

`this.scene` inside a scene is the **ScenePlugin**, a facade over the global SceneManager. Key methods: `start(key, data?)` stops the current scene and starts the target sequentially; `launch(key, data?)` starts the target *without* stopping the caller — both now run in parallel, each getting its own `update()` call every frame; `stop(key?)` triggers shutdown; `pause(key?)` freezes the update loop but keeps rendering (use for a pause menu over a visible, frozen background); `sleep(key?)` freezes *and* hides (cheaper, use when the scene should disappear entirely, like unused levels); `wake(key?)` reverses sleep; `get(key)` returns a scene reference (or `null` if not registered — accessing properties on a stopped-but-still-instantiated scene is confusing, not crash-safe, so prefer the registry or events for live communication).

The canonical **HUD pattern**: `this.scene.launch('HUDScene')` from `GameScene` runs both simultaneously, with HUDScene rendering on top by default (launched scenes land at the top of the display stack) and typically using its own camera that never scrolls. The two scenes must never reach directly into each other's properties — communicate via the registry or events.

For one-way, at-transition data, `scene.start(key, { score, wave })` + `init(data)` on the receiving side is simplest — but it doesn't survive restarts and must be threaded manually through every hop. For anything shared across 3+ scenes or needing to survive restarts, use **the registry**: `this.registry`, available on every scene, is the same `Phaser.Data.DataManager` instance on the `Game` object. `registry.set('score', 0)`, `registry.get('score')`, `registry.inc('score', 10)` (atomic increment), and critically `registry.events.on('changedata-score', (parent, value) => ...)` — the event fires on that specific key's change, letting a HUD react without ever knowing which scene changed the value. Because the registry lives on the Game object, it survives scene transitions entirely.

The cleanup contract is not optional: any `registry.events.on(...)` you add in `create()` must be paired with `registry.events.off(...)` in `shutdown()`. If HUDScene shuts down without removing its listener, the listener outlives the scene; the next time score changes in a future round, the handler fires against a destroyed text object — a silent error or crash. Named handler methods (not anonymous arrow functions) make this pairing possible, since `off()` needs the same function reference.

For richer signaling than a value change (e.g., "a shield power-up was collected — flash the icon"), use a scene's own event emitter (`this.events.emit(...)`, listened to via `this.scene.get('GameScene').events.on(...)`) or the global `this.game.events` bus for cross-scene pub/sub without needing a scene reference (use sparingly — it's global and can get messy).

Common pitfalls worth internalizing as rules of thumb: guard HUD launches (`if (!this.scene.isActive('HUDScene'))`) so restarting gameplay doesn't double-launch it; reset per-run registry values (score, lives, wave) at the point a new game begins, either in the menu's play handler or the game scene's `init()`, while leaving cross-run values (high score) untouched; and never confuse `scene.start()` (sequential, kills the caller) with `scene.launch()` (parallel, keeps the caller alive) — using `start` when you meant `launch` silently kills your gameplay scene the instant you try to add an overlay.

**Prove it:** Wire a Boot → Menu → Game → GameOver flow where score carries between scenes via the registry, and a HUD scene runs in parallel as an overlay over the gameplay scene.

---

## Level 7 — Tilemaps, Cameras, and Audio

**Capability:** Author maps in Tiled and load the JSON; build tile layers with collision and object layers for spawn points; configure the main camera to follow with lerp/deadzone/bounds and trigger effects; load and play sounds correctly given the browser's autoplay-gesture requirement.

**Cluster:** authoring in Tiled; loading tilemap JSON + tileset images; tile layers and object layers; collision by tile property or index; converting object layers into spawn points; the camera (`startFollow`, lerp, deadzone, bounds, zoom, shake/fade/flash); multiple cameras; the sound manager, audio sprites, volume/spatial control, the audio-unlock gesture.

### Teaching

Placing every tile by hand in JavaScript is like laying a floor by writing every tile's coordinates into a spreadsheet — technically possible, completely impractical. A **tilemap** solves this as a grid of integers, each an index into a tileset image; you author the layout in Tiled (a free, open-source editor), export **Tiled JSON** (not TMX), and Phaser reconstitutes the grid at runtime. Think of the tilemap JSON as a city blueprint and the tileset PNG as the single photo of every building type — Phaser is the construction crew building cheap copies from the blueprint every frame.

Three distinct concepts that beginners collapse into one: the **`Tilemap`** object is the parsed JSON — pure data, renders nothing, created via `this.make.tilemap({ key })`. A **`Tileset`** is the association between a name (matching a string in your Tiled JSON) and a loaded texture key, wired via `map.addTilesetImage(tilesetNameInTiled, textureKey)` — this name must match verbatim (capitalization included) or you get blank renders or a crash on `createLayer`. A **`TilemapLayer`** is the actual renderable game object, created with `map.createLayer('LayerName', tileset, x, y)`, drawing the whole grid as one batched draw call.

**Collision by tile property** is the recommended path: set a boolean custom property (e.g. `collides: true`) on solid tile types in Tiled's tileset editor, then call `layer.setCollisionByProperty({ collides: true })` in code. The alternative, `setCollisionByExclusion([indices])`, marks everything except a given list — handy when most tiles should block. A very common bug is forgetting this call entirely: the collider is registered, but the layer has no physics bodies at all, so the player sinks straight through.

**Object layers** let you place named points/rectangles/polygons anywhere in Tiled with custom properties — spawn points, triggers, enemy waypoints — accessed in Phaser as plain JS objects via `map.getObjectLayer('Objects').objects`, each carrying `x`, `y`, `width`, `height`, `name`, `type`, `properties`. This is how level layout becomes data instead of hardcoded coordinates: `objectLayer.objects.find(o => o.name === 'PlayerSpawn')` gives you a spawn point to feed into `this.physics.add.sprite(spawnPoint.x, spawnPoint.y, 'player')`.

The camera works like your own eye: the world doesn't move, your view does. `this.cameras.main` is the default camera covering the full canvas. `camera.startFollow(target, roundPixels, lerpX, lerpY)` keeps the target centered — `roundPixels` snaps to integers to avoid sub-pixel shimmer on pixel art, and `lerpX`/`lerpY` (0–1) control smoothing: `1` snaps instantly, `0.1`–`0.15` feels natural for a platformer, lower for slow exploration games, higher (`0.2`–`0.3`) for fast action. `camera.setBounds(0, 0, map.widthInPixels, map.heightInPixels)` clamps scrolling to the map's actual pixel dimensions (use Phaser's computed properties, not manual tile-count × tile-size math, to avoid off-by-one errors) — skip this and you'll see black bars where the camera scrolls past the map edge. `camera.setDeadzone(w, h)` defines a central rectangle the target can move within before the camera reacts at all — this is what makes classic platformer camera feel right. Built-in tweened effects — `shake(duration, intensity)`, `flash(duration, r,g,b)`, `fade(duration, r,g,b)` — cover hits, pickups, and transitions. Multiple independent cameras (minimaps, split-screen) are added via `this.cameras.add(...)`, and `camera.ignore(gameObject)` lets a second fixed camera render a HUD layer the scrolling main camera never touches.

Audio is conceptually simple but gated by a real platform constraint, not a Phaser quirk: **browsers block audio autoplay until the user interacts with the page** (a click, tap, or keypress). `this.sound` is the scene's SoundManager; `this.sound.add(key, {loop, volume})` creates a sound object, `sound.play()`/`stop()`/`pause()` control it, and `this.sound.play(key, config)` is a fire-and-forget shorthand for one-shots. Audio sprites (`this.load.audioSprite`) pack many short clips into one file plus a JSON timing manifest, reducing HTTP requests — especially valuable on mobile. For the unlock gate: check `this.sound.locked`, and if true, defer with `this.sound.once('unlocked', () => this.music.play())`; the simplest robust pattern is starting music inside a `pointerdown` handler on your very first scene. Skipping this check means music silently never plays — no error, just silence, and it's the single most common Phaser audio bug on first contact.

**Prove it:** Load a Tiled map with a collision layer, spawn the player from an object layer, make the camera follow the player within map bounds with a small lerp, and play looping background music plus jump and collision sound effects — covering the full environment pipeline in one level.

---

## Level 8 — Asset Pipeline and Game State Architecture

**Capability:** Build a dedicated Preloader scene with a real progress bar driven by loader events; pack production atlases; design entities as classes extending Phaser Sprites with a clear boundary between entity/scene/global state; implement a single source of truth persisted to `localStorage`; use events to decouple systems.

**Cluster:** the Loader plugin in depth; a dedicated Preloader scene (`progress`/`complete`/`fileprogress` events); asset packs and load order; production texture atlases; entity vs scene vs global state ownership; single source of truth; save/load via `localStorage`; events as the decoupling layer.

### Teaching

Picture a home cook vs a professional kitchen: the home cook runs to the fridge mid-recipe, chaotic and unpredictable timing. A professional kitchen has *mise en place* — everything washed, chopped, and laid out before service starts; once cooking begins, nothing new is fetched. **The Preloader scene is your mise en place**: it runs once before any gameplay scene, fetches every asset your game will ever need, shows a progress bar, and once it finishes, gameplay scenes never touch the network again — they just reach into an already-populated texture cache.

Mechanically: every scene's `this.load` (the **Loader Plugin**) only *queues* tasks when you call `this.load.image(...)` etc. — the actual HTTP requests fire once `preload()` returns. The Loader emits `progress` (a 0–1 float, fired after each file completes — your progress-bar hook), `fileprogress` (carries the file object including its key, good for a "now loading: X" ticker), and `complete` (fired once, all files done). Instead of dozens of individual `this.load.*` calls, an **asset pack** — a JSON manifest keyed by scene (or `'default'`) — describes the whole manifest, loaded in one call via `this.load.pack('key', 'pack.json')` or, if you already have the parsed JSON in cache, `this.load.addPack(data)`. This decouples the asset list from code entirely — a designer can add a spritesheet without touching JavaScript.

For production, graduate spritesheets to **texture atlases**: one packed image plus a JSON descriptor naming every frame, generated offline with TexturePacker or FreeTexturePacker. Benefits compound at scale: one GPU draw call for everything sharing the atlas, no wasted padding pixels, and artists can add/remove sprites by just regenerating the atlas.

The second half of this level is a state-ownership discipline. Draw three concentric circles: **entity state** belongs to the entity itself (a Player class owns its own `hp`) — not scattered scene properties. **Scene state** belongs to the scene that created it and dies with that scene (input objects, physics groups, tilemap layers). **Global state** belongs in the registry and survives as long as the Game object lives (coins, level, high score). Getting this ownership explicit makes save/load nearly mechanical: serialize the registry's relevant keys, write to `localStorage`, read back on boot.

Practically, an entity class extends `Phaser.GameObjects.Sprite` (or `Phaser.Physics.Arcade.Sprite` when it needs a body) — it's just a normal JS class, so it carries its own fields, its own per-frame logic, and emits its own events. Two calls are mandatory in the constructor when you build with `new` instead of a factory method: `scene.add.existing(this)` registers the object on the display list (skip it and the object is an orphan — it exists in memory but Phaser never draws it, with zero error), and `scene.physics.add.existing(this)` attaches an Arcade body. For classes extending physics sprites, override `preUpdate(time, delta)` (calling `super.preUpdate(...)` first), not `update()` — Phaser calls `preUpdate` automatically on every display-list object each frame, so a self-updating entity (a patrolling enemy reversing at `body.blocked.left/right`) needs no scene-side loop calling it manually; `update()` on an entity class is inert unless something explicitly calls it.

The registry (`this.registry`, backed by `game.registry`, a `DataManager`) is the single source of truth for global state: `set`/`get`/`inc`, plus `changedata-<key>` events any scene can subscribe to. Save/load wraps this: serialize a fixed list of save-relevant keys to a JSON string, `localStorage.setItem`, and reverse on load — always inside try/catch (private browsing or full storage can throw), always with `?? defaultValue` fallbacks for missing keys, and always with a versioned save key (`mygame_save_v1`) so a schema change can invalidate old saves cleanly rather than crashing on load. Never save inside `update()` — `localStorage` is synchronous and blocks the main thread; save only on meaningful checkpoints (level complete, explicit save-and-quit).

Finally, **events are the decoupling layer**. The temptation is to pass scene references around so objects can call each other's methods directly (`this.scene.hud.updateHealth(hp)`) — this tightly couples the Player to the HUD's implementation, and renaming a HUD method breaks the Player. Instead, entities emit narrow events about themselves (`this.emit('health-changed', hp, max)`, `this.emit('died')`); the scene or HUD listens and decides what to do. Phaser gives you three buses for this: an object's own emitter (`this.emit`, scoped to that object), scene events (`this.scene.events`, scoped to one scene), and the global game event bus (`this.game.events`, across all scenes — use sparingly).

**Prove it:** Refactor the game into a dedicated Preloader scene with a visible loading bar that loads all assets up front, extract player and enemy logic into classes extending Phaser sprites, and implement save/load of progress to `localStorage`.

---

## Level 9 — Matter Physics and Performance Engineering

**Capability:** Know when Arcade isn't enough and switch to Matter.js for rotation, non-AABB shapes, constraints, compound bodies, and sensors; configure collision categories/masks; apply deliberate performance techniques — pooling, batching, culling, capped effects, DevTools profiling — and understand WebGL vs Canvas tradeoffs.

**Cluster:** Matter world/bodies/collision events/categories-masks; constraints; the cost of physics bodies at scale; object pooling and recycling; texture atlas batching; culling off-screen objects; capping particle/tween counts; profiling frame time; avoiding per-frame allocations/GC churn; WebGL vs Canvas.

### Teaching

Arcade Physics is a forklift: fast, predictable, axis-aligned, built to move rectangular pallets from A to B all day. Matter.js is a crane: it rotates freely, handles arbitrary polygons, suspends bodies from each other with constraints, and simulates convincing momentum — but it's slower to set up and more expensive to run. Reach for Matter only when Arcade's rectangles-that-never-rotate genuinely can't represent your mechanic (stacked crates that topple, a swinging platform, a rope bridge, a rag-doll).

Setting `physics: { default: 'matter' }` gives every scene `this.matter`, with namespaces `this.matter.world` (gravity, bounds, events — Phaser's wrapper around `Matter.World`), `this.matter.add` (factory for bodies/images/sprites/constraints), `this.matter.body` (wraps `Matter.Body` statics), and `this.matter.bodies` (wraps `Matter.Bodies` primitives). The mental-model shift from Arcade matters: in Arcade the physics body is a subordinate component of a game object; in Matter the body is the first-class citizen living in `Matter.World`, and the Phaser sprite is a visual hat that mirrors its position each step.

Collision handling is structurally different too. Arcade fires per-pair callbacks via `addCollider`/`addOverlap`. Matter fires **world-level events** — `collisionstart`, `collisionactive` (every step while touching), `collisionend` — each carrying an array of `pairs`, which you filter by the `label` string you assigned each body at creation (a sensor with no label is unidentifiable in the handler, so always label everything). A **sensor** (`isSensor: true`) still generates these events but exerts no force — Matter's equivalent of Arcade's overlap, used for triggers and level exits.

**Collision categories and masks** are bit-field filters (`collisionFilter: { category, mask }`, powers of two) that let you skip testing pairs that can never interact — this is the cheapest performance lever available in a dense Matter scene, since a skipped pair costs nothing. A collision is tested only if `(A.category & B.mask) !== 0 && (B.category & A.mask) !== 0`.

**Constraints** link two bodies (or a body to a fixed point) with a spring-like force: `pointA`/`pointB` (attachment offsets), `length` (rest distance), `stiffness` (0 = rubber band, 1 = rigid rod — 0.1–0.5 for a visible chain), and `damping` (how fast oscillation dies). Phaser does not render constraints automatically — draw them manually with `Graphics` or use the Matter debug renderer during development.

Physics cost scales with active body count. Matter's broad-phase uses a spatial hash to reduce the naive O(n²) cost, but you'll feel the squeeze in the hundreds of simultaneously-simulated dynamic bodies. Three levers: **collision filtering** (skip pairs up front), **sleeping** (`this.matter.world.engine.enableSleeping = true` — stationary bodies drop out of the solver entirely until disturbed, a huge win in a level full of settled crates), and **object pooling** (never create/destroy bodies on the fly).

**Object pooling** is the broader performance discipline that extends past Matter to any frequently-spawned object (bullets, particles, enemies): pre-allocate a fixed pool, `setActive(false).setVisible(false)` when "dead," and on "fire" find an inactive member, reposition it, reactivate it — never `destroy()` a pooled object, since that permanently removes both the Phaser object and the underlying body, silently shrinking your pool with every use until nothing fires. Recycle by moving off-screen and zeroing velocity instead.

Reducing draw calls is the other major lever: the WebGL renderer batches game objects sharing the same texture and blend mode into a single GPU submission — switching textures breaks the batch. Consolidating individual PNGs into one **texture atlas** turns many draw-call groups into one, and this benefit is independent of which physics engine you use.

The concrete GC-pressure mistake to avoid: allocating a plain object (`{x, y}`) fresh every `update()` call as a temporary velocity/position vector. Thousands of these per second create garbage-collection pauses that show up as frame-time spikes ("sawtooth" patterns in a profiler). Fix by declaring one reusable object on `this` (or the pool) and mutating its fields.

To actually measure rather than guess: open Chrome DevTools → Performance, record a few seconds of play, and look at the Main-thread flame graph for the repeating `requestAnimationFrame → Phaser.Game.step` block; a thick sub-block like `Engine.update` is your physics step cost, and if it alone eats 10ms of your 16.6ms budget at 60fps, you have too many active bodies. Watch for GC sawtooth patterns as evidence of the allocation mistake above. Always disable the physics debug renderer (`debug: false`) before profiling — it draws many vector strokes per body per frame and will itself tank the measured frame rate, giving a misleading picture.

On the WebGL vs Canvas tradeoff: WebGL wins decisively for many-object batched rendering; Canvas (CPU-based 2D) doesn't batch at all and is the necessary fallback on devices without WebGL support, where you should expect to reduce active object counts substantially. Always profile on real target hardware, not your dev machine.

**Prove it:** Add a Matter-physics mini-level (stacked/rotating bodies or a constraint-based mechanic), then pool bullets or enemies and confirm via the browser profiler that frame time stays stable under meaningful load.

---

## Level 10 — Shipping, Packaging, and Whole-Game Architecture

**Capability:** Configure a production bundler with optimization and cache-busting; use the Scale Manager for responsive scaling and handle resize/orientation; deploy to web hosting; understand desktop/mobile wrapping qualitatively; maintain a coherent project structure; model the game as an explicit state machine; articulate the architect's view of decoupled, event-driven systems.

**Cluster:** production builds (tree-shaking, minification, cache-busting); asset optimization; the Scale Manager (`FIT`/`RESIZE`/`ENVELOP`, `autoCenter`) and resize/orientation handling; deployment; Electron/Capacitor qualitative overview; project structure (`scenes/`, `objects/`, `plugins/`, managers); an explicit state-machine architecture; testing/debugging strategy; the architect's mental model.

### Teaching

A stage magician's rehearsal involves a dozen offstage helpers, a suitcase of props, and a loose prompt sheet; on opening night the audience sees only the magician and the rabbit. Shipping a Phaser game is the same transformation: fold separate source files, hot-reload servers, and uncompressed textures into one tight downloadable bundle, scale the stage to every screen, and deploy somewhere the world can reach — with none of the scaffolding visible.

A **bundler** (Vite, webpack, Rollup, Parcel — Vite is the dominant choice for Phaser projects today for its fast native-ESM dev server and Rollup-powered production build) does three jobs: **resolution** (follow every import into a dependency graph), **transformation** (transpile as needed), and **emission** (write a small set of output files with dead code eliminated via **tree-shaking** and variables minified). The output `dist/` folder is self-contained static files, droppable on any static host.

Two production concerns compound here. **Asset optimization** — texture atlases and audio sprites — reduces HTTP request count, same as in Level 8 but now for the whole game. **Cache-busting** solves the problem of browsers aggressively caching a `bundle.js` at a fixed URL: the bundler appends a content hash to each output filename (`bundle.a3f9c2.js`); when content changes, the hash and therefore the URL changes, forcing a fresh fetch, while `index.html` itself is served with no-cache so the browser always discovers the current hashed filenames.

The **Scale Manager** (`this.scale`, configured via the `scale` block: `mode`, `autoCenter`, `width`, `height`) maps your fixed internal canvas size onto the variable browser viewport. `FIT` scales uniformly until one axis touches the viewport edge, letterboxing the rest — the right default for most fixed-ratio arcade/platformer games. `ENVELOP` scales until the canvas covers the whole viewport, cropping overflow — good for backgrounds or portrait mobile. `FILL` stretches non-uniformly, distorting the canvas — rarely acceptable. `RESIZE` actually changes the game's logical resolution to match the viewport, requiring your layout code to respond to `resize` events — appropriate for UI-heavy, non-fixed-ratio games. `autoCenter: CENTER_BOTH` keeps the canvas centered. Subscribe to `this.scale.on('resize', handler)` from any scene when you need to react.

**Deployment** is simple once you have a static `dist/`: GitHub Pages, Netlify, Vercel, Cloudflare Pages, or itch.io (which wraps your ZIP upload in an iframe — set the viewport dimensions in the page settings to match your canvas) all work. Two config details matter cross-host: set `base: './'` in your bundler config so asset URLs are relative (absolute paths like `/assets/...` break the moment your game lives at a subdirectory URL like `user.github.io/my-game/`), and put runtime-loaded assets in a `public/` folder that gets copied verbatim — assets imported through `src/` get hashed and transformed by the bundler, so a Phaser `this.load.image('bg', 'assets/bg.png')` string reference to a `src/`-processed file will silently break in production.

Wrapping for other platforms is qualitative knowledge at this tier, not hands-on depth: **Electron** ships a Chromium instance alongside your `dist/` for Windows/macOS/Linux desktop apps, with Node access in the main process for filesystem or native APIs. **Capacitor** (preferred over the older Cordova, maintained by the Ionic team) wraps `dist/` in a native iOS/Android WebView, giving access to native plugins like camera and haptics. Both require app-store-specific signing and compliance work that is a project in itself — budget real time for the first submission on each platform. Input needs to be handled per-device at minimum: keyboard (desktop), unified pointer (Phaser already treats mouse and touch identically), multi-touch (`this.input.addPointer(n)`), and the Gamepad plugin (`input: { gamepad: true }`, polled via `this.input.gamepad.pad1`). A durable pattern is a custom `InputManager` class that exposes named intents (`isJumpPressed()`) rather than raw hardware, so scenes never know which device is driving them.

The architectural half of this level is about scale rather than mechanics. A maintainable project structure separates `scenes/` (things that talk to the Phaser API as a full scene), `objects/` (entity classes), `plugins/` (custom Phaser plugins, global or scene-scoped), `managers/` (plain JS singletons that happen to run in a game context — input abstraction, audio routing, a state machine), and `utils/`. The rule of thumb: if it talks to the Phaser API, it's a scene/object/plugin; if it's pure logic, it's a manager or util.

The most important architectural upgrade at this tier is making your **state machine explicit** rather than implicit. A pile of booleans scattered across scenes ("is paused," "is game over," "is transitioning") is how bugs breed. An explicit `StateMachine` class — current state, a table of legal transitions, listeners per state — becomes the single authoritative source you can inspect from any module (`GameFlow.state`) without coupling to scene internals; scenes drive transitions on entry/exit (`GameFlow.transition('PLAYING')`) and react to transitions elsewhere (`GameFlow.on('GAME_OVER', () => this.scene.start('GameOverScene'))`).

Custom **plugins** formalize cross-cutting concerns: a global plugin (`Phaser.Plugins.BasePlugin`, registered once at boot, reachable from any scene) suits save/load or analytics; a scene plugin (`Phaser.Plugins.ScenePlugin`, instantiated and destroyed per-scene) suits scene-scoped utilities like a shake system.

Testing and debugging without a built-in test runner means layering strategies: unit-test pure logic (state machines, save serialization) with Vitest/Jest without touching Phaser at all; scene integration tests via headless Chromium (Playwright) asserting on registry state; a `DebugScene` that launches a target scene directly with fixture data, excluded from production simply by not importing it from `main.js`; physics debug toggling (`arcade: { debug: true }`, always `false` before shipping); and Phaser's own `fps: { show: true }` overlay plus DevTools Performance for heavy `update()` loops.

The architect's final mental model, tying together everything from Level 1 onward: a Phaser game is a composition of decoupled, event-driven systems — scenes that don't reach into each other's internals, entities that emit rather than call outward, a registry as the single shared truth, and a state machine as the authoritative record of "what is happening right now." Every earlier rung — the display list, input polling vs events, animation as data, physics ownership, scene lifecycle, the tilemap/camera/audio pipeline, the entity/state architecture, and performance discipline — feeds into this final shape.

**Prove it:** Produce a deployable production build of the full game — bundled and optimized assets, Scale Manager configured for multiple screen sizes, hosted live on the web — with a written scene-flow architecture diagram and a documented path to a packaged desktop or mobile build. This is the capstone: every earlier rung feeds into it.

---

## Glossary

**AABB Collision** — Axis-Aligned Bounding Box collision, the broadphase check used by Arcade Physics: two never-rotated rectangles tested for overlap. Fast but imprecise for non-rectangular shapes.

**Acceleration** — A per-frame change applied to a body's velocity (`body.setAcceleration(x,y)`), building up speed over time rather than setting it directly.

**Active (pool state)** — The live/visible/updating state of a pooled object; the counterpart is inactive/dead. Toggling this is the core of object pooling.

**Alpha** — Opacity from 0 (transparent) to 1 (opaque), set via `setAlpha`.

**Angle / Rotation** — Rotational orientation in degrees (`angle`) or radians (`rotation`), around the object's origin.

**AnimationManager (`this.anims`)** — The global singleton (on the Game, not the scene) storing clip definitions, referenced by key from any sprite anywhere.

**Asset Pack** — A JSON manifest describing a batch of files to load under one `this.load.pack(...)` call.

**Audio Sprite** — One audio file containing multiple concatenated clips plus a JSON marker file of start/duration per clip. Reduces HTTP requests.

**Audio Unlock Gesture** — The browser rule blocking autoplay until user interaction; Phaser queues audio and flushes it on the first valid input event.

**AUTO type** — `Phaser.AUTO`: try WebGL, fall back to Canvas.

**Batch / Draw Call Batching** — The renderer grouping objects sharing a texture/blend mode into one GPU draw call; switching either breaks the batch.

**Bitmap Font / BitmapText** — Text rendered from a pre-generated glyph texture atlas instead of the Canvas 2D text API; faster, GPU-friendly, ideal for frequently-updated HUD text.

**Blend Mode** — Controls pixel compositing (Normal, Add, Multiply, Screen); non-Normal modes break batching with neighbors.

**Body (physics)** — The physics representation attached to a GameObject: rectangles/circles in Arcade, arbitrary polygons in Matter.

**Bounce** — Coefficient (0–1) for retained velocity after collision.

**Bundler Build** — Running Phaser through a bundler (Vite/webpack/Rollup/esbuild) to tree-shake, transpile, and minify for production.

**Camera** — The viewport rendering a Scene; `this.cameras.main` is the default. Multiple cameras can coexist.

**Camera Deadzone** — A central rectangle the follow target can move within before the camera scrolls.

**Camera Fade / Flash / Shake** — Built-in tweened camera effects for transitions, hits, and impacts.

**Camera Follow / Lerp** — `startFollow(target)` centers the camera on a target; `lerpX`/`lerpY` (0–1) smooth the chase.

**Camera Zoom** — Scales the viewport (`setZoom(2)` = 2x).

**Canvas Renderer** — The CPU-based 2D fallback renderer; universally supported but doesn't batch.

**Capacitor / Electron Packaging** — Capacitor wraps a web game in a native iOS/Android WebView; Electron embeds Chromium for desktop. Neither changes Phaser code.

**Children (Group)** — The collection managed by a Group, accessed via `getChildren()`.

**Collider** — An Arcade relationship (`physics.add.collider`) that resolves overlap by separating bodies; distinct from Overlap.

**Collision Category / Mask / Filter** — Matter's bit-field system (`{category, mask}`) controlling which body pairs are tested at all — the cheapest performance lever in a dense scene.

**Constraint** — A spring-like force link between two Matter bodies (or a body and a fixed point), with `length`, `stiffness`, `damping`.

**Create()** — Scene lifecycle hook, called once after assets load; build the world here.

**Cursor Keys** — `createCursorKeys()`'s return object: `up`/`down`/`left`/`right`/`shift`/`space`, each a `Key`.

**Custom Plugin** — A class extending `BasePlugin` (global) or `ScenePlugin` (scoped), registered in config.

**Deadzone (input, gamepad)** — Stick-center range treated as zero to prevent drift; distinct from Camera Deadzone.

**Depth (z-order)** — Integer controlling render order, overriding raw display-list order; higher = in front.

**Display List** — The ordered array of GameObjects a Scene draws each frame, back-to-front.

**Drag (physics)** — Per-frame damping opposite velocity, simulating resistance.

**Dynamic Body** — A moving physics body affected by gravity/velocity/collision.

**Event Emitter** — Phaser's pub/sub system (`on`/`off`/`emit`); Scenes, GameObjects, and managers all extend it.

**Frame** — One rectangular sub-image within a spritesheet or atlas.

**FrameRate** — Animation clip playback speed in frames per second, independent of render frame rate.

**FIT / RESIZE / ENVELOP / FILL (Scale Modes)** — Scale Manager modes for mapping internal canvas size to the browser viewport.

**Game (`Phaser.Game`)** — The root object; owns the renderer, SceneManager, InputManager, and all subsystems.

**Game Config** — The object passed to `new Phaser.Game()`: renderer type, dimensions, background, physics, scale, scene list.

**Game Loop** — The `requestAnimationFrame`-driven heartbeat calling update/render on active scenes each frame.

**GameObjectCreator (`this.make`)** — Creates a GameObject without adding it to the display list.

**GameObjectFactory (`this.add`)** — Creates and immediately displays a GameObject.

**Graphics** — An imperative-drawing GameObject (`fillRect`, `strokeCircle`, etc.); good for debug overlays and procedural shapes.

**Gravity** — Constant downward acceleration on dynamic bodies, set world-wide in config or overridden per-body.

**Group** — A container managing multiple GameObjects, optionally a physics-integrated pool.

**Image** — A static, non-animated GameObject.

**Input Manager** — The engine-level system tracking pointer/keyboard/gamepad and routing to Scene InputPlugins.

**Interactive (`setInteractive`)** — Opts a GameObject into pointer hit-testing; without it, pointer events are silently ignored.

**JSON Loader** — `this.load.json(key, path)` loads structured data into the cache.

**Key** — A stateful object (`isDown`, `isUp`, `getDuration()`) tracking one keyboard key.

**Keyboard Plugin (`this.input.keyboard`)** — Manages all keyboard interaction.

**Layer / Tile Layer** — A Tiled layer holding a grid of tile indices, rendered in Phaser as a `TilemapLayer`.

**Lerp** — Linear interpolation, used for smooth camera follow.

**Loader (`this.load`)** — The `preload()`-phase asset queuing/fetching system.

**localStorage Save** — Browser key-value storage used for persisting progress; strings only, wrap in try/catch.

**Matter Physics** — Phaser's Matter.js-based rigid-body engine: polygons, joints, sleeping bodies, accurate normals.

**Matter World** — The Matter simulation container (`this.matter.world`).

**Nine Slice** — A 9-region scaling technique for UI panels keeping corners pixel-perfect while stretching the center.

**Object Layer** — A Tiled layer of freeform objects (points/rectangles/polygons), read via `getObjectLayer(name).objects`.

**Object Pooling** — Recycling a fixed set of deactivated objects instead of creating/destroying, to avoid GC pauses.

**Origin / Anchor** — Normalized pivot point (0–1 per axis) for position/rotation/scale; default `(0,0)` top-left.

**Overlap** — An Arcade check that fires a callback on intersection without physical separation.

**Particle Emitter** — A batch-rendered system for spawning many lightweight visual particles.

**Physics Group** — A Group where every child automatically has a physics body.

**Pixel Art Mode** — `pixelArt: true` disables texture smoothing for crisp nearest-neighbor sampling.

**Pipeline (WebGL)** — A named shader program/render state; custom pipelines enable post-processing effects.

**Pointer** — Phaser's unified mouse/touch abstraction, with `x`/`y`/`worldX`/`worldY`/`isDown`.

**Preload()** — The first lifecycle hook; queue asset loads here, never create GameObjects here.

**Preloader Scene** — A dedicated scene whose job is loading assets with a progress bar before launching gameplay.

**Registry** — The global `DataManager` (`this.registry`/`game.registry`) shared across scenes; emits `changedata-<key>` events.

**RenderTexture** — An off-screen canvas GameObject for baking static content.

**Renderer** — WebGL (GPU) or Canvas (CPU) — the system translating GameObject data into pixels.

**Scale Manager** — Maps the game's logical resolution to the browser viewport; handles DPR, orientation, fullscreen.

**Scene** — A self-contained module with its own display list, camera, physics world, input.

**Scene Lifecycle** — `init → preload → create → update → shutdown/destroy`.

**SceneManager / ScenePlugin** — The global orchestrator of all scenes / the per-scene facade over it (`this.scene`).

**Sensor (Matter)** — A body that generates collision events but exerts no force — Matter's equivalent of Arcade's overlap.

**Sound Manager (`this.sound`)** — Manages audio playback, the unlock gesture, and volume/mute controls.

**Sprite** — An animation-ready GameObject, created via `add.sprite`.

**Spritesheet** — A single image of uniformly-sized frames sliced by grid arithmetic.

**State Machine** — A design pattern (not a built-in class) tracking current state and legal transitions; essential for AI and whole-game flow.

**Static Body** — A never-moving, force-immune physics body; cheap; used for terrain.

**Text / BitmapText** — Canvas-2D-rendered text vs. GPU-quad glyph text from a Bitmap Font.

**Texture / Texture Atlas / TextureManager** — GPU-resident image data; a packed multi-frame image + JSON descriptor; the global store of loaded textures.

**Tiled** — The free tile-map editor Phaser has first-class Tiled-JSON support for.

**Tilemap / Tileset / TilemapLayer** — The parsed map data / the texture-to-name binding / the actual renderable, collidable layer.

**Timeline** — Sequences multiple tweens/calls/delays into one coordinated chain.

**Tint** — A multiplicative color overlay on a texture.

**Transform** — The combined position/rotation/scale of a GameObject.

**Tween / TweenManager** — Time-based animation of numeric properties, with easing/duration/yoyo/repeat, auto-managed by `this.tweens`.

**Update()** — The per-frame lifecycle hook, receiving `(time, delta)`.

**Update List** — The secondary list tracking objects needing per-frame `preUpdate` calls.

**Velocity** — Speed/direction per second, integrated into position each frame.

**Visible** — Boolean controlling draw without removing from the display list or disabling physics.

**World Bounds** — A rectangular boundary on the physics world; `setCollideWorldBounds(true)` keeps a body inside it.

**Yoyo** — A tween/animation option playing forward then backward before completing or repeating.

**Zone** — A transparent, non-rendered GameObject used purely for input hit-testing or as an invisible trigger region.
