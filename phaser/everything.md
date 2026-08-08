Phaser. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/high-level-lesson.md)
5. [Boot The Canvas Game Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L01-boot-the-canvas-game-loop.md)
6. [First Sprite Display List](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L02-first-sprite-display-list.md)
7. [Input And Keyboard Pointer Control](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L03-input-and-keyboard-pointer-control.md)
8. [Spritesheets And Animation](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L04-spritesheets-and-animation.md)
9. [Arcade Physics Movement Collision](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L05-arcade-physics-movement-collision.md)
10. [Scenes And Cross Scene State](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L06-scenes-and-cross-scene-state.md)
11. [Tilemaps Cameras Audio](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L07-tilemaps-cameras-audio.md)
12. [Asset Loading And State Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L08-asset-loading-and-state-architecture.md)
13. [Matter Physics And Performance](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L09-matter-physics-and-performance.md)
14. [Ship Package And Architect](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/lessons/L10-ship-package-and-architect.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/phaser/dictionary.md)


Part 1. Index.

Phaser.js, 2D Game Development.
From "I moved a sprite" to "I architect a complete 2D game with scenes, physics, and state."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: boot the canvas game loop
L02: first sprite display list
L03: input and keyboard pointer control
L04: spritesheets and animation
L05: arcade physics movement collision
L06: scenes and cross scene state
L07: tilemaps cameras audio
L08: asset loading and state architecture
L09: matter physics and performance
L10: ship package and architect


Part 2. Rubric.

Phaser.js, 2D Game Development: 1, 10 Self Assessment Rubric.

Phaser.js is a mature, actively maintained HTML5 game framework. It handles the
renderer, game loop, physics, input, audio, and scene management so you can focus
on game logic. The skill ladder below is deliberately concrete: each rung names
something you can do, not just something you know about. Be honest, the goal is
to find your real floor, not your aspirational ceiling. Verify specifics (API names,
config keys, physics constants) against the current Phaser docs, as the framework
evolves between major versions.

Verify API names, config keys, and plugin availability against the current Phaser
documentation, the framework moves between major versions and specifics may have
changed since this rubric was written.


Part 3. Concepts.

Phaser.js, 2D Game Development: Concepts Ladder.

Phaser is a battle tested open source framework for making 2D games that run in the browser. It wraps WebGL and Canvas rendering, physics, input, audio, and asset loading into a single cohesive API so you can focus on game logic rather than plumbing. The ladder below traces the natural learning path from first canvas to shippable product. Each rung names the concept cluster you need to own and a concrete handle, a small, self contained thing to build, that proves ownership before you climb higher. Always verify API specifics against the current Phaser docs, as method signatures and defaults evolve across releases.

Rung 1, Beginner Boot the Canvas: Game Config and the Loop.

Cluster: What Phaser is and isn't; the Game instance; the config object (type AUTO/CANVAS/WEBGL, width, height, parent, backgroundColor); the renderer; the requestAnimationFrame game loop; the preload/create/update lifecycle on a single scene function set; running from a local dev server vs.

Handle: Stand up a single HTML page that creates a Phaser.Game, draws something to the canvas in create, and logs a counter in update, proving you understand that update runs every frame and create runs exactly once.

Rung 2, Beginner Your First Sprite and the Display List.

Cluster: Loading an image in preload with this.load.image; adding it with this.add.image/sprite; the GameObjectFactory (this.add) vs creator (this.make); the display list and depth/z ordering; origin and anchor points; position, scale, rotation, alpha, tint, and visibility; the difference between Image and Sprite.

Handle: Load two images, place them on screen, set one's origin to its center and rotate it, then use setDepth to control which draws on top, demonstrating that you own the display list rather than just following examples.

Rung 3, Novice Input: Driving Objects with Keyboard and Pointer.

Cluster: The keyboard plugin (createCursorKeys, addKey, keycodes); polling in update vs event driven (keydown/keyup); pointer/mouse/touch events; setInteractive and pointer events on game objects (pointerdown, pointerover, drag); the InputManager; reading input state to move a sprite frame by frame.

Handle: Make a sprite moveable with arrow keys (polled in update) and clickable/tappable to teleport it, plus one separate object you can drag freely with the pointer, covering both polling and event driven input patterns in a single scene.

Rung 4, Novice Spritesheets, Atlases, and Animation.

Cluster: Spritesheets (fixed frame width/height) vs texture atlases (packed, JSON frame data); this.load.spritesheet and this.load.atlas; the global AnimationManager; defining animations with this.anims.create, frame ranges, frameRate, repeat, yoyo; playing and chaining animations on a sprite; animation events (animationcomplete, animationrepeat); flipping sprites to face a direction.

Handle: Import a walk cycle spritesheet, define idle/walk/jump animations once globally in create, and play the correct animation based on the input state from rung 3, proving that animations are data defined once, not code scattered everywhere.

Rung 5, Intermediate Arcade Physics: Velocity, Gravity, and Collision.

Cluster: Enabling Arcade Physics in the config; dynamic vs static bodies; velocity, acceleration, gravity, drag, and bounce; the AABB (axis aligned bounding box) collision model; collider vs overlap and their callbacks; groups and static groups; body offset and size; world bounds; building a basic platformer controller including a ground check and jump.

Handle: Build a small platformer, a gravity bound player that walks and jumps, collides with a static ground/platform group, and overlaps with collectible coins that disappear on pickup, touching all the core Arcade concepts in one minimal scene.

Rung 6, Intermediate Scenes, Scene Flow, and State Across Scenes.

Cluster: Scene as a class; the SceneManager; start/launch/stop/pause/resume/sleep/wake; parallel scenes (gameplay + HUD overlay); passing data via and; the scene lifecycle (init/preload/create/update/shutdown); the registry and global data store; events between scenes via the event emitter; why module level globals leak and how the registry avoids it.

Handle: Wire a Boot becomes Menu becomes Game becomes GameOver flow where score carries between scenes via the registry, and a HUD scene runs in parallel as an overlay over the gameplay scene, making the scene graph explicit and intentional.

Rung 7, Advanced Tilemaps, Cameras, and Audio.

Cluster: Authoring maps in Tiled; loading tilemap JSON plus tileset images; tile layers and object layers; collision by tile property or index; converting object layers into spawn points; the main camera; startFollow, lerp, deadzone, bounds, zoom, and camera effects (shake/fade/flash); multiple cameras; the sound manager, audio sprites, looping music, volume and spatial control, and the browser audio unlock gesture requirement.

Handle: Load a Tiled map with a collision layer, spawn the player from an object layer, make the camera follow the player within map bounds with a small lerp, and play looping background music plus a jump and collision sound effect, covering the full environment pipeline in one level.

Rung 8, Advanced Asset Pipeline and Game State Architecture.

Cluster: The Loader plugin in depth; a dedicated Preloader scene with a real progress bar (load events: progress, complete, fileprogress); asset packs and load order; texture atlases and packers for production builds; deciding what is an entity (player/enemy classes extending Phaser.GameObjects.Sprite) vs scene level state vs global registry state; a single source of truth for game state; save/load via localStorage; events as the decoupling layer between systems.

Handle: Refactor the game into a dedicated Preloader scene with a visible loading bar that loads all assets up front, extract player and enemy logic into classes that extend Phaser sprites, and implement save/load of progress to localStorage, establishing the architecture that scales to a full game.

Rung 9, Expert Matter Physics and Performance Engineering.

Cluster: When Arcade isn't enough: Matter.js for rotation, non axis aligned bodies, constraints, compound shapes, and sensors; the Matter world, bodies, collision events, and categories/masks; the cost of physics bodies at scale; performance tooling, object pooling and recycling, texture atlas batching to cut draw calls, killing/reusing rather than destroying, culling off screen objects, capping particle and tween counts, profiling frame time in browser DevTools, avoiding per frame allocations and garbage churn; WebGL vs Canvas rendering tradeoffs.

Handle: Add a Matter physics mini level featuring stacked or rotating bodies or a constraint based mechanic, then pool bullets or enemies and confirm via the browser profiler that frame time remains stable under meaningful load, proving you can measure, not just guess.

Rung 10, Master Shipping, Packaging, and Whole Game Architecture.

Cluster: Production builds with a bundler (tree shaking, minification, cache busting); asset optimization for the web; responsive scaling via the Scale Manager (FIT/RESIZE/ENVELOP, autoCenter) and handling resize/orientation changes; deploying to web hosting; qualitative overview of wrapping for desktop/mobile/app stores (Electron, Capacitor/Cordova) and the input adaptations required; a maintainable project structure (, custom managers); a game state machine or explicit scene flow architecture; testing and debugging strategy; the architect's mental model of a Phaser game as composed, loosely coupled systems.

Handle: Produce a deployable production build of the full game, bundled and optimized assets, Scale Manager configured for multiple screen sizes, hosted live on the web, with a written scene flow architecture diagram and a documented path to a packaged desktop or mobile build. This is the capstone: every earlier rung feeds into it.


Part 4. High Level Lesson.

Phaser.js, The Complete 2D Game Development Ladder.

Phaser is a mature, actively maintained open source framework for making 2D games that run in a browser tab. It wraps the renderer (WebGL/Canvas), the game loop, physics, input, audio, and asset loading into one cohesive API, so you spend your time on game logic instead of plumbing. This lesson walks all ten rungs of the skill ladder, from booting a blank canvas to shipping a production build. By Level 10 you will be able to: boot a game, place and animate sprites, drive them with keyboard/pointer input, simulate physics (both simple AABB and full rigid body), architect multi scene flow with shared state, build real levels from Tiled tilemaps with camera and audio, structure a production asset pipeline and entity/state architecture, profile and optimize performance, and finally bundle, scale, and deploy a shippable game while thinking like an architect of decoupled systems.

Each level builds directly on the last: the display list from Level 2 is what input in Level 3 pushes around; the animation state machine from Level 4 becomes the controller Level 5's physics body obeys; Level 6's scenes are the shell that Level 7's tilemap worlds live inside; Level 8's architecture is what makes Level 9's performance work sustainable; and Level 10 packages everything that came before. Skipping rungs will leave real gaps, this is a ladder, not a menu.

A standing caveat that applies throughout: Phaser's API evolves between major versions. Method names, event names, and config keys shown here are correct as taught, but always verify specifics against the current Phaser docs (phaser.io/docs) before shipping.

How to use this lesson.

Read top to bottom the first time, the intuition sections build on each other. After that, treat each Level section as a standalone reference you can jump back to. Use the "Prove it" line at the end of each level as a checkpoint: if you can't build that artifact from memory, you haven't fully internalized that level yet. Ask questions aloud as you go; the goal is a spoken conversation, not a monologue.

The 10 Level Map.

Level 1, Boot the Canvas: Game Config and the Loop.

Capability: Write a minimal Phaser.Game from scratch, set type, width, height, backgroundColor, wire a scene with preload/create/update, and understand that the loop runs on requestAnimationFrame inside a browser tab, not a compiled engine binary.

Cluster: the Game instance and what boot actually does; the config object; the renderer (AUTO/CANVAS/WEBGL); the requestAnimationFrame game loop; the lifecycle via the function set shorthand; vs a local dev server.

Teaching.

Think of Phaser as a renderer plus a clock plus a system bus. triggers a cascade: it validates your config, creates (or finds) a element and injects it into the DOM, spins up a renderer (WebGL or 2D Canvas depending on browser support and your type setting), starts an internal event driven System Bus that subsystems use to talk to each other, boots every subsystem your config enables (Input Manager, Sound Manager, Texture Manager, Animation Manager.), and finally starts the Game Loop. The Game instance is a singleton per canvas, you construct it once and rarely touch it again directly.

type controls the renderer choice: Phaser.AUTO tries WebGL first and falls back to Canvas, almost always the right default. Phaser.WEBGL demands WebGL and throws if unavailable; Phaser.CANVAS forces the CPU based 2D API. WebGL batches draw calls and supports shaders; Canvas is slower for many objects but universally supported. For simple shapes this choice is invisible; it matters once you're drawing hundreds of sprites or want post processing.

The loop itself is driven by the browser's requestAnimationFrame (rAF), which fires right before the browser paints the next frame, roughly every 16.67ms at 60Hz. Each tick, Phaser advances its Time subsystem (computing delta, the milliseconds since the last frame), runs the Scene Manager (which updates active scenes), runs the renderer (which walks the display list and draws), then re schedules itself via rAF. Your is called inside that Scene Manager step. time is total elapsed ms since start; delta is milliseconds since the last frame, you'll use delta from Level 3 onward to make motion frame rate independent, because rAF's cadence varies with the display's actual refresh rate (60Hz, 120Hz, or throttled in a backgrounded tab).

Content is organized into Scenes, self contained contexts with their own display list, cameras, input, and (optionally) physics world. For a single scene prototype, Phaser accepts a scene function set: a plain object instead of a full class, which Phaser silently wraps into a Scene. Inside all three functions this is bound to the live Scene instance, giving you this.add, this.load, this.input, etc., provided you use function declarations, not arrow functions (arrows capture the outer this, which is not the Scene, and this is the single most common "why is this.add undefined" bug).

The three lifecycle hooks have a clean division of labor: preload is the loading dock, queue asset downloads with, and Phaser will not proceed until they resolve. create is the setup crew, called exactly once after loading finishes, build your scene here. is the performance itself, called every single frame forever, this is where things move and react. The core mental model: create is a constructor; update is a loop body. Anything meant to happen once belongs in create; if you put one time setup in update you'll spawn a new copy of it 60 times a second.

Finally: Phaser runs fine from for trivial pages with no external assets, but the moment you or similar, the browser's same origin policy blocks the underlying XHR/fetch request from a origin. The fix is any tiny local HTTP server, or an editor's "Live Server" button. Start doing this from Level 2 onward.

Prove it: Stand up a single HTML page that creates a Phaser.Game, draws something (text, a rectangle, a circle) to the canvas in create, and logs a frame counter in update, demonstrating that update runs every frame while create runs exactly once.

Level 2, Your First Sprite and the Display List.

Capability: Load an image with this.load.image, place it with this.add.image/sprite, and control layering and transform via, scale, rotation, alpha, tint, visible, and depth; understand setOrigin, and the Image vs Sprite distinction; know that this.add (factory) registers on the display list while this.make does not.

Cluster: loading via this.load.image in preload; placement via this.add.image/sprite; GameObjectFactory (this.add) vs GameObjectCreator (this.make); the display list and depth/z ordering; origin/anchor; position/scale/rotation/alpha/tint/visibility; Image vs Sprite.

Teaching.

Picture a theater stage: the canvas is the stage, and every or call in create hands a cutout to the stage manager, who pins it on top of the current pile. That ordered pile is the display list, a flat array, not a tree like the DOM. Phaser draws it back to front each frame, so lower index = drawn first = appears behind, unless you override that with depth.

The asset pipeline for this level is preload becomes texture manager becomes create. in preload downloads the file and stores it in the TextureManager under the string key, every later reference uses that key, never the URL again. Nothing in create can reference an asset not declared in preload.

Phaser gives you two lightweight display objects for pictures: Image (a single static texture frame, no animation support, lighter) and Sprite (adds the AnimationState component for playback, used from Level 4 onward). Use Image until you need animation.

this.add (the GameObjectFactory) creates an object and immediately appends it to the display list, the 95% of the time tool. this.make (the GameObjectCreator) constructs the object but does not add it to the display list; you get an object you can configure before deciding to show it (or never show it), via later, or by passing in the make config.

Origin is the grip point, a fractional anchor relative to the object's width/height, defaulting to, the top left corner. Setting moves the grip to the center; to bottom center (natural for a character standing on ground). Changing origin does not move pixels in memory, it shifts which point is used as the anchor for positioning, rotation, and scaling. This matters immediately: rotation always happens around the origin. With the default top left origin, makes the object swing like it's pinned at a corner; center the origin first if you want it to spin in place.

Every GameObject exposes a consistent transform surface: x/y (position, via setPosition), scaleX/scaleY (via setScale, 1 = original size), rotation (radians) / angle (degrees, a convenience alias), alpha (0, 1 opacity), tint (multiplicative color overlay via, this multiplies pixel values, so tinting a dark image toward red still looks dark; tinting works best on light or grayscale sources), visible (boolean, hides without removing from the list or disabling physics, cheaper than adding/removing), and depth (an integer z order override). All setters return this, so you can chain.

Depth solves the problem of managing raw list order as a game grows: objects are sorted by depth ascending before rendering (higher depth = drawn in front), falling back to list order when depths tie. Depth defaults to for everything, which is exactly why unset objects render in the order you added them.

To truly remove an object, frees it and invalidates the reference. merely hides it, it's still in the list, still costing a (cheap) iteration, and its physics body (once you have one) stays active.

Prove it: Load two images, place them, set one's origin to center and rotate it, then use setDepth to control draw order between three overlapping objects, proving you own the display list rather than following an example blindly.

Level 3, Input: Driving Objects with Keyboard and Pointer.

Capability: Drive a game object with createCursorKeys/addKey, polling state in update; know when to prefer event listeners (keydown/keyup) over polling; call setInteractive and attach pointer events; understand the InputManager sits between the DOM and your objects.

Cluster: keyboard plugin, polling vs event driven input, pointer/mouse/touch events, setInteractive and pointer events on game objects, the InputManager, frame by frame input reading.

Teaching.

The foundational distinction of this level: holding a piano key vs pressing a vending machine button. Holding produces continuous output for as long as you press, that's polling: each frame Phaser asks "is this key still down?" Pressing produces one discrete signal, that's an event: it fires once, the callback runs, done. Continuous character movement wants polling; firing a bullet, clicking a button, or toggling a menu wants an event. Wiring everything to events makes movement stutter or re fire every frame; wiring movement to polling but forgetting isDown checks makes actions retrigger uncontrollably. Getting this boundary right is the core skill here.

Architecturally: the engine level InputManager (on game.input) absorbs raw browser events (mousedown, touchstart, keydown, etc.) and normalizes them across devices, you rarely touch this directly. Each Scene gets its own InputPlugin at this.input, which is what you actually call; it knows which game objects live in that scene and routes events accordingly.

The keyboard side: returns a ready object with up/down/left/right/shift/space, each a Key object with isDown (true every frame held, the polling property), isUp, and getDuration. WASD isn't included by default; bind it explicitly with. For one shot triggers (a jump, not held movement), use, which returns true only on the single up to down transition frame, using plain isDown for a jump lets the player re jump every frame the key stays held.

The pointer side: this.input.activePointer exposes x/y (canvas relative) and worldX/worldY (camera scroll adjusted, use these once a camera scrolls, from Level 7 onward). Global clicks. But game objects are invisible to hit testing by default, you must opt in with before any pointerdown/pointerup/pointerover/pointerout/pointermove listener on that object will ever fire. Forgetting this is the most common silent failure in Phaser input code: no error, the click just does nothing.

Dragging is a superset of interactivity: setInteractive then (called on the InputPlugin, not the object), which unlocks dragstart/drag/dragend. The drag callback receives, assign those directly to the object's position; they already account for the initial grab offset.

Lifecycle discipline matters: register listeners in create, never in update, attaching inside update stacks a fresh listener 60+ times a second. Phaser auto cleans listeners attached to this.input and to game objects when the scene/object is destroyed, but raw listeners are tied to the keyboard plugin's own lifetime, if a scene restarts repeatedly without an explicit pair in shutdown, duplicate listeners accumulate and a single keypress fires the action multiple times.

Prove it: Make a sprite moveable with arrow keys (polled in update, scaled by for frame rate independence) and clickable/tappable to teleport it, plus a separate draggable object, covering both polling and event driven patterns in one scene.

Level 4, Spritesheets, Atlases, and Animation.

Capability: Load a spritesheet (this.load.spritesheet) or atlas (this.load.atlas); define named animations via this.anims.create with frame ranges, frameRate, repeat, yoyo; play them per sprite; handle animation events; flip sprites for direction.

Cluster: spritesheets vs texture atlases; loader calls; the global AnimationManager; this.anims.create, frame ranges, frameRate, repeat, yoyo; playing/chaining animations; animation events (animationcomplete, animationrepeat); flipping sprites.

Teaching.

Think of a flipbook: a spritesheet is that flipbook flattened into one image, where each "page" is a rectangular frame. Phaser doesn't move pixels around at runtime, it just tells the GPU which rectangle of the texture to sample this frame, advancing on schedule.

A spritesheet is a single image with uniformly sized frames in a grid; you supply frameWidth/frameHeight (and optionally margin/spacing for padded sheets) and Phaser computes indices automatically (frame 0 top left, incrementing across rows). A texture atlas packs frames of arbitrary size and names them via an accompanying JSON descriptor (Phaser expects the Phaser/Starling JSON Hash format by default, the wrong export preset from your packing tool silently yields an empty frame list). Loaded with; everything downstream works identically once loaded.

The most important structural idea in this level: this.anims, the AnimationManager, is a singleton owned by the Game, not the scene, animations are data, defined once, referenced by name from any sprite in any scene. You define a clip with, where frames is almost always built via the helper for spritesheets or for atlases. means loop forever; means play once; N means play N additional times after the first. plays forward then backward before repeating.

Per instance state lives separately: every Sprite carries an AnimationState component at sprite.anims, tracking the current clip, frame index, elapsed timer, and repeat count independently per sprite, two sprites playing "walk" don't share pause state. Each frame, Phaser calls internally: it accumulates delta, and once the accumulator crosses ms, it advances a frame and updates the texture crop, no pixel copying, just a different UV rectangle handed to the GPU.

Playing a clip is, but the single most common animation bug is calling play every update tick without its second argument. Without, every call resets to frame 0, so a 60fps game restarts the clip 60 times a second and the sprite appears frozen or flickers on one frame. That second boolean is ignoreIfPlaying: pass true and the call becomes a no op if that clip is already active.

Animation events fire on the sprite instance, not the manager: fires once when a non looping clip finishes (useful for returning to idle after a jump); animationrepeat fires each time a looping clip restarts; animationupdate fires on every frame advance (use sparingly, it's noisy, but handy for triggering a footstep sound on a specific frame index). queues a clip to auto play when the current non looping one ends, chaining after a clip has no effect since it never "ends."

For direction changes, artists often skip mirrored frames and rely on, which negates horizontal scale at the GPU level for free, the conventional approach. One thing to file away for Level 5: setFlipX mirrors rendered pixels around the origin, but a physics body's setOffset is expressed in non flipped space and won't automatically mirror, which can misalign hitboxes on a flipped character.

A practical guard worth internalizing: calls at the top of create will throw a "already exists" warning on scene restart, because the AnimationManager is global and survives scene restarts. Guard with in a dedicated createAnims method.

Prove it: Import a walk cycle spritesheet, define idle/walk/jump animations once globally in create, and play the correct one based on the input state from Level 3, proving animations are data defined once, not code scattered everywhere.

Level 5, Arcade Physics: Velocity, Gravity, and Collision.

Capability: Enable Arcade Physics; distinguish dynamic vs static bodies; set velocity/acceleration/gravity/drag/bounce; understand AABB collision and its limits; wire collider vs overlap; use groups; tune body size/offset; build a ground checked jump.

Cluster: enabling Arcade Physics in config; dynamic vs static bodies; velocity/acceleration/gravity/drag/bounce; the AABB collision model; collider vs overlap and their callbacks; groups and static groups; body offset/size; world bounds; a basic platformer controller.

Teaching.

Imagine gluing an invisible rectangle to each sprite, that rectangle has velocity, and the world has a downward tug called gravity. Every frame the physics system asks "how fast is it moving, what forces act on it, did it hit anything?" and moves the rectangle accordingly; the sprite follows. That's Arcade Physics: deliberately simple, rectangles always axis aligned, collisions resolved by AABB (Axis Aligned Bounding Box) overlap tests. No rotation, no polygons, no friction coefficients, just fast box vs box math that scales to hundreds of objects. This simplicity is the entire value proposition: platformers, top down shooters, brick breakers, bullet hell games all run great on AABB. Reach for Matter (Level 9) only when you need real shapes or rotation physics.

The four load bearing terms: a dynamic body moves, gravity, velocity, and collision resolution apply to it (your player). A static body never moves, the engine treats it as an immovable obstacle but applies no forces to it (ground, platforms) and it's dramatically cheaper. A collider makes two things block each other, if a dynamic body tries to pass through, the engine separates them. An overlap detects shared space without any physical push, coins are overlaps, not colliders. Collider = blocking, overlap = triggering; you will confuse these exactly once.

Activation is a config key. Flip during development, it draws a colored outline around every body, letting you see exactly what the engine sees independent of sprite art. creates a sprite and attaches a dynamic body in one call (equivalent to add.sprite + ), reachable at sprite.body.

For terrain, use, then into it, static bodies skip the per frame force/velocity math entirely. If you ever reposition or setScale a static body after creation, you must call to refresh its internal broadphase cache, or collision silently stops working there.

The forces compose: velocity (pixels/second, set directly via, the standard technique for responsive platformer movement), acceleration (accumulates into velocity each frame, for smooth start/stop feel), drag (a per frame damping opposite velocity, simulating friction, mostly redundant if you set velocity directly rather than via acceleration), and bounce (0, 1 coefficient for retained velocity after a collision; on a player gives landing a bit of physicality). Gravity can be overridden per body: adds to world gravity (not replaces it), while exempts a body entirely, essential for coins that should float.

The collision model: every frame the engine moves bodies per their velocity, checks registered colliders/overlaps for intersection, resolves colliders by separating the bodies and zeroing the velocity component along the penetration axis, and fires overlap callbacks without moving anything. and share the exact same signature, processCallback is an optional gate returning true/false to allow/skip a specific pairing (useful for one way platforms); context should almost always be this so callback internals resolve correctly.

Body size rarely matches the sprite frame well out of the box, a character sprite often has empty padding, making collision feel "fat." and are the standard tuning tools, and this is one of the main "feel" jobs in a platformer; toggle and watch the rectangle while adjusting.

The canonical ground check is body.blocked.down, true only after a collider registration and this frame's collision resolution, so checking it in create or before physics runs always yields false. Do not use body.touching.down for this without understanding the difference: touching reflects raw contact before resolution, blocked reflects whether the body was actually stopped by a surface, blocked.down is the real "am I standing on something" signal, and it's what gates a jump (combined with Phaser.Input.Keyboard.JustDown on the jump key, so holding the key doesn't let you re jump the instant you land).

For collectibles, a dynamic holds similar objects; disable gravity per item  if they should hover. on the player keeps it inside the canvas rectangle and can fire a worldbounds event if you opt in via.

Prove it: Build a small platformer, a gravity bound player that walks and jumps, collides with a static ground/platform group, and overlaps with collectible coins that disappear on pickup, touching every core Arcade concept in one minimal scene.

Level 6, Scenes, Scene Flow, and State Across Scenes.

Capability: Write scenes as ES6 classes; use the SceneManager to start/launch/stop/pause/resume/sleep/wake, including a HUD as a parallel overlay; pass init data; walk the full lifecycle; use the registry for cross scene state instead of globals; route messages via the event emitter.

Cluster: Scene as class; the SceneManager; start/launch/stop/pause/resume/sleep/wake; parallel scenes; passing data via /; the scene lifecycle; the registry; events between scenes; why module level globals leak.

Teaching.

Picture a theater with one stage but a production team that swaps sets between acts, each Phaser.Scene subclass is a set: its own sprites, physics world, cameras, input listeners, update loop. The SceneManager is the stage manager calling cues; you decide at runtime which scenes are active, sleeping, paused, or running in parallel. Before scenes, every Phaser game lived in one giant class where the menu, gameplay, and game over screen fought over the same create/update, scenes give you enforced walls between states of your game, walls you must cross deliberately.

Every scene runs through five lifecycle methods in order: (first, before assets load, data is whatever was passed to /), preload (queue loads; the update loop suspends until they resolve), create (build the scene graph), (every frame while active), and shutdown (fires every time the scene stops, the counterpart to create for cleanup). Critically: shutdown fires on every stop, including restarts via on the same scene, so set in create resets on every restart, which is desired for "new game" but wrong for anything you meant to persist. That gap is exactly what the registry solves.

this.scene inside a scene is the ScenePlugin, a facade over the global SceneManager. Key methods: stops the current scene and starts the target sequentially; starts the target without stopping the caller, both now run in parallel, each getting its own update call every frame; triggers shutdown; freezes the update loop but keeps rendering (use for a pause menu over a visible, frozen background); freezes and hides (cheaper, use when the scene should disappear entirely, like unused levels); reverses sleep; returns a scene reference (or null if not registered, accessing properties on a stopped but still instantiated scene is confusing, not crash safe, so prefer the registry or events for live communication).

The canonical HUD pattern: from GameScene runs both simultaneously, with HUDScene rendering on top by default (launched scenes land at the top of the display stack) and typically using its own camera that never scrolls. The two scenes must never reach directly into each other's properties, communicate via the registry or events.

For one way, at transition data, + on the receiving side is simplest, but it doesn't survive restarts and must be threaded manually through every hop. For anything shared across 3+ scenes or needing to survive restarts, use the registry: this.registry, available on every scene, is the same Phaser.Data.DataManager instance on the Game object., (atomic increment), and critically, the event fires on that specific key's change, letting a HUD react without ever knowing which scene changed the value. Because the registry lives on the Game object, it survives scene transitions entirely.

The cleanup contract is not optional: any you add in create must be paired with in shutdown. If HUDScene shuts down without removing its listener, the listener outlives the scene; the next time score changes in a future round, the handler fires against a destroyed text object, a silent error or crash. Named handler methods (not anonymous arrow functions) make this pairing possible, since off needs the same function reference.

For richer signaling than a value change (e.g., "a shield power up was collected, flash the icon"), use a scene's own event emitter (, listened to via ) or the global this.game.events bus for cross scene pub/sub without needing a scene reference (use sparingly, it's global and can get messy).

Common pitfalls worth internalizing as rules of thumb: guard HUD launches  so restarting gameplay doesn't double launch it; reset per run registry values (score, lives, wave) at the point a new game begins, either in the menu's play handler or the game scene's init, while leaving cross run values (high score) untouched; and never confuse (sequential, kills the caller) with (parallel, keeps the caller alive), using start when you meant launch silently kills your gameplay scene the instant you try to add an overlay.

Prove it: Wire a Boot becomes Menu becomes Game becomes GameOver flow where score carries between scenes via the registry, and a HUD scene runs in parallel as an overlay over the gameplay scene.

Level 7, Tilemaps, Cameras, and Audio.

Capability: Author maps in Tiled and load the JSON; build tile layers with collision and object layers for spawn points; configure the main camera to follow with lerp/deadzone/bounds and trigger effects; load and play sounds correctly given the browser's autoplay gesture requirement.

Cluster: authoring in Tiled; loading tilemap JSON + tileset images; tile layers and object layers; collision by tile property or index; converting object layers into spawn points; the camera (startFollow, lerp, deadzone, bounds, zoom, shake/fade/flash); multiple cameras; the sound manager, audio sprites, volume/spatial control, the audio unlock gesture.

Teaching.

Placing every tile by hand in JavaScript is like laying a floor by writing every tile's coordinates into a spreadsheet, technically possible, completely impractical. A tilemap solves this as a grid of integers, each an index into a tileset image; you author the layout in Tiled (a free, open source editor), export Tiled JSON (not TMX), and Phaser reconstitutes the grid at runtime. Think of the tilemap JSON as a city blueprint and the tileset PNG as the single photo of every building type, Phaser is the construction crew building cheap copies from the blueprint every frame.

Three distinct concepts that beginners collapse into one: the Tilemap object is the parsed JSON, pure data, renders nothing, created via. A Tileset is the association between a name (matching a string in your Tiled JSON) and a loaded texture key, wired via, this name must match verbatim (capitalization included) or you get blank renders or a crash on createLayer. A TilemapLayer is the actual renderable game object, created with, drawing the whole grid as one batched draw call.

Collision by tile property is the recommended path: set a boolean custom property (e.g. ) on solid tile types in Tiled's tileset editor, then call in code. The alternative, marks everything except a given list, handy when most tiles should block. A very common bug is forgetting this call entirely: the collider is registered, but the layer has no physics bodies at all, so the player sinks straight through.

Object layers let you place named points/rectangles/polygons anywhere in Tiled with custom properties, spawn points, triggers, enemy waypoints, accessed in Phaser as plain JS objects via, each carrying x, y, width, height, name, type, properties. This is how level layout becomes data instead of hardcoded coordinates: gives you a spawn point to feed into.

The camera works like your own eye: the world doesn't move, your view does. this.cameras.main is the default camera covering the full canvas. keeps the target centered, roundPixels snaps to integers to avoid sub pixel shimmer on pixel art, and lerpX/lerpY (0, 1) control smoothing: snaps instantly, feels natural for a platformer, lower for slow exploration games, higher  for fast action. clamps scrolling to the map's actual pixel dimensions (use Phaser's computed properties, not manual tile count no tile size math, to avoid off by one errors), skip this and you'll see black bars where the camera scrolls past the map edge. defines a central rectangle the target can move within before the camera reacts at all, this is what makes classic platformer camera feel right. Built in tweened effects, cover hits, pickups, and transitions. Multiple independent cameras (minimaps, split screen) are added via, and lets a second fixed camera render a HUD layer the scrolling main camera never touches.

Audio is conceptually simple but gated by a real platform constraint, not a Phaser quirk: browsers block audio autoplay until the user interacts with the page (a click, tap, or keypress). this.sound is the scene's SoundManager; creates a sound object, /stop/pause control it, and is a fire and forget shorthand for one shots. Audio sprites (this.load.audioSprite) pack many short clips into one file plus a JSON timing manifest, reducing HTTP requests, especially valuable on mobile. For the unlock gate: check this.sound.locked, and if true, defer with; the simplest robust pattern is starting music inside a pointerdown handler on your very first scene. Skipping this check means music silently never plays, no error, just silence, and it's the single most common Phaser audio bug on first contact.

Prove it: Load a Tiled map with a collision layer, spawn the player from an object layer, make the camera follow the player within map bounds with a small lerp, and play looping background music plus jump and collision sound effects, covering the full environment pipeline in one level.

Level 8, Asset Pipeline and Game State Architecture.

Capability: Build a dedicated Preloader scene with a real progress bar driven by loader events; pack production atlases; design entities as classes extending Phaser Sprites with a clear boundary between entity/scene/global state; implement a single source of truth persisted to localStorage; use events to decouple systems.

Cluster: the Loader plugin in depth; a dedicated Preloader scene (progress/complete/fileprogress events); asset packs and load order; production texture atlases; entity vs scene vs global state ownership; single source of truth; save/load via localStorage; events as the decoupling layer.

Teaching.

Picture a home cook vs a professional kitchen: the home cook runs to the fridge mid recipe, chaotic and unpredictable timing. A professional kitchen has mise en place, everything washed, chopped, and laid out before service starts; once cooking begins, nothing new is fetched. The Preloader scene is your mise en place: it runs once before any gameplay scene, fetches every asset your game will ever need, shows a progress bar, and once it finishes, gameplay scenes never touch the network again, they just reach into an already populated texture cache.

Mechanically: every scene's this.load (the Loader Plugin) only queues tasks when you call etc., the actual HTTP requests fire once preload returns. The Loader emits progress (a 0, 1 float, fired after each file completes, your progress bar hook), fileprogress (carries the file object including its key, good for a "now loading: X" ticker), and complete (fired once, all files done). Instead of dozens of individual calls, an asset pack, a JSON manifest keyed by scene (or ), describes the whole manifest, loaded in one call via or, if you already have the parsed JSON in cache. This decouples the asset list from code entirely, a designer can add a spritesheet without touching JavaScript.

For production, graduate spritesheets to texture atlases: one packed image plus a JSON descriptor naming every frame, generated offline with TexturePacker or FreeTexturePacker. Benefits compound at scale: one GPU draw call for everything sharing the atlas, no wasted padding pixels, and artists can add/remove sprites by just regenerating the atlas.

The second half of this level is a state ownership discipline. Draw three concentric circles: entity state belongs to the entity itself (a Player class owns its own hp), not scattered scene properties. Scene state belongs to the scene that created it and dies with that scene (input objects, physics groups, tilemap layers). Global state belongs in the registry and survives as long as the Game object lives (coins, level, high score). Getting this ownership explicit makes save/load nearly mechanical: serialize the registry's relevant keys, write to localStorage, read back on boot.

Practically, an entity class extends Phaser.GameObjects.Sprite (or Phaser.Physics.Arcade.Sprite when it needs a body), it's just a normal JS class, so it carries its own fields, its own per frame logic, and emits its own events. Two calls are mandatory in the constructor when you build with new instead of a factory method: registers the object on the display list (skip it and the object is an orphan, it exists in memory but Phaser never draws it, with zero error), and attaches an Arcade body. For classes extending physics sprites, override (calling first), not update, Phaser calls preUpdate automatically on every display list object each frame, so a self updating entity (a patrolling enemy reversing at ) needs no scene side loop calling it manually; update on an entity class is inert unless something explicitly calls it.

The registry (this.registry, backed by game.registry, a DataManager) is the single source of truth for global state: set/get/inc, plus events any scene can subscribe to. Save/load wraps this: serialize a fixed list of save relevant keys to a JSON string, localStorage.setItem, and reverse on load, always inside try/catch (private browsing or full storage can throw), always with fallbacks for missing keys, and always with a versioned save key (mygame save v1) so a schema change can invalidate old saves cleanly rather than crashing on load. Never save inside update, localStorage is synchronous and blocks the main thread; save only on meaningful checkpoints (level complete, explicit save and quit).

Finally, events are the decoupling layer. The temptation is to pass scene references around so objects can call each other's methods directly, this tightly couples the Player to the HUD's implementation, and renaming a HUD method breaks the Player. Instead, entities emit narrow events about themselves; the scene or HUD listens and decides what to do. Phaser gives you three buses for this: an object's own emitter (this.emit, scoped to that object), scene events (this.scene.events, scoped to one scene), and the global game event bus (this.game.events, across all scenes, use sparingly).

Prove it: Refactor the game into a dedicated Preloader scene with a visible loading bar that loads all assets up front, extract player and enemy logic into classes extending Phaser sprites, and implement save/load of progress to localStorage.

Level 9, Matter Physics and Performance Engineering.

Capability: Know when Arcade isn't enough and switch to Matter.js for rotation, non AABB shapes, constraints, compound bodies, and sensors; configure collision categories/masks; apply deliberate performance techniques, pooling, batching, culling, capped effects, DevTools profiling, and understand WebGL vs Canvas tradeoffs.

Cluster: Matter world/bodies/collision events/categories masks; constraints; the cost of physics bodies at scale; object pooling and recycling; texture atlas batching; culling off screen objects; capping particle/tween counts; profiling frame time; avoiding per frame allocations/GC churn; WebGL vs Canvas.

Teaching.

Arcade Physics is a forklift: fast, predictable, axis aligned, built to move rectangular pallets from A to B all day. Matter.js is a crane: it rotates freely, handles arbitrary polygons, suspends bodies from each other with constraints, and simulates convincing momentum, but it's slower to set up and more expensive to run. Reach for Matter only when Arcade's rectangles that never rotate genuinely can't represent your mechanic (stacked crates that topple, a swinging platform, a rope bridge, a rag doll).

Setting gives every scene this.matter, with namespaces this.matter.world (gravity, bounds, events, Phaser's wrapper around Matter.World), this.matter.add (factory for bodies/images/sprites/constraints), this.matter.body (wraps Matter.Body statics), and this.matter.bodies (wraps Matter.Bodies primitives). The mental model shift from Arcade matters: in Arcade the physics body is a subordinate component of a game object; in Matter the body is the first class citizen living in Matter.World, and the Phaser sprite is a visual hat that mirrors its position each step.

Collision handling is structurally different too. Arcade fires per pair callbacks via addCollider/addOverlap. Matter fires world level events, collisionstart, collisionactive (every step while touching), collisionend, each carrying an array of pairs, which you filter by the label string you assigned each body at creation (a sensor with no label is unidentifiable in the handler, so always label everything). A sensor  still generates these events but exerts no force, Matter's equivalent of Arcade's overlap, used for triggers and level exits.

Collision categories and masks are bit field filters (, powers of two) that let you skip testing pairs that can never interact, this is the cheapest performance lever available in a dense Matter scene, since a skipped pair costs nothing. A collision is tested only if.

Constraints link two bodies (or a body to a fixed point) with a spring like force: pointA/pointB (attachment offsets), length (rest distance), stiffness (0 = rubber band, 1 = rigid rod, 0.1, 0.5 for a visible chain), and damping (how fast oscillation dies). Phaser does not render constraints automatically, draw them manually with Graphics or use the Matter debug renderer during development.

Physics cost scales with active body count. Matter's broad phase uses a spatial hash to reduce the naive O(n²) cost, but you'll feel the squeeze in the hundreds of simultaneously simulated dynamic bodies. Three levers: collision filtering (skip pairs up front), sleeping (, stationary bodies drop out of the solver entirely until disturbed, a huge win in a level full of settled crates), and object pooling (never create/destroy bodies on the fly).

Object pooling is the broader performance discipline that extends past Matter to any frequently spawned object (bullets, particles, enemies): pre allocate a fixed pool, when "dead," and on "fire" find an inactive member, reposition it, reactivate it, never destroy a pooled object, since that permanently removes both the Phaser object and the underlying body, silently shrinking your pool with every use until nothing fires. Recycle by moving off screen and zeroing velocity instead.

Reducing draw calls is the other major lever: the WebGL renderer batches game objects sharing the same texture and blend mode into a single GPU submission, switching textures breaks the batch. Consolidating individual PNGs into one texture atlas turns many draw call groups into one, and this benefit is independent of which physics engine you use.

The concrete GC pressure mistake to avoid: allocating a plain object  fresh every update call as a temporary velocity/position vector. Thousands of these per second create garbage collection pauses that show up as frame time spikes ("sawtooth" patterns in a profiler). Fix by declaring one reusable object on this (or the pool) and mutating its fields.

To actually measure rather than guess: open Chrome DevTools becomes Performance, record a few seconds of play, and look at the Main thread flame graph for the repeating block; a thick sub block like Engine.update is your physics step cost, and if it alone eats 10ms of your 16.6ms budget at 60fps, you have too many active bodies. Watch for GC sawtooth patterns as evidence of the allocation mistake above. Always disable the physics debug renderer  before profiling, it draws many vector strokes per body per frame and will itself tank the measured frame rate, giving a misleading picture.

On the WebGL vs Canvas tradeoff: WebGL wins decisively for many object batched rendering; Canvas (CPU based 2D) doesn't batch at all and is the necessary fallback on devices without WebGL support, where you should expect to reduce active object counts substantially. Always profile on real target hardware, not your dev machine.

Prove it: Add a Matter physics mini level (stacked/rotating bodies or a constraint based mechanic), then pool bullets or enemies and confirm via the browser profiler that frame time stays stable under meaningful load.

Level 10, Shipping, Packaging, and Whole Game Architecture.

Capability: Configure a production bundler with optimization and cache busting; use the Scale Manager for responsive scaling and handle resize/orientation; deploy to web hosting; understand desktop/mobile wrapping qualitatively; maintain a coherent project structure; model the game as an explicit state machine; articulate the architect's view of decoupled, event driven systems.

Cluster: production builds (tree shaking, minification, cache busting); asset optimization; the Scale Manager (FIT/RESIZE/ENVELOP, autoCenter) and resize/orientation handling; deployment; Electron/Capacitor qualitative overview; project structure (, managers); an explicit state machine architecture; testing/debugging strategy; the architect's mental model.

Teaching.

A stage magician's rehearsal involves a dozen offstage helpers, a suitcase of props, and a loose prompt sheet; on opening night the audience sees only the magician and the rabbit. Shipping a Phaser game is the same transformation: fold separate source files, hot reload servers, and uncompressed textures into one tight downloadable bundle, scale the stage to every screen, and deploy somewhere the world can reach, with none of the scaffolding visible.

A bundler (Vite, webpack, Rollup, Parcel, Vite is the dominant choice for Phaser projects today for its fast native ESM dev server and Rollup powered production build) does three jobs: resolution (follow every import into a dependency graph), transformation (transpile as needed), and emission (write a small set of output files with dead code eliminated via tree shaking and variables minified). The output folder is self contained static files, droppable on any static host.

Two production concerns compound here. Asset optimization, texture atlases and audio sprites, reduces HTTP request count, same as in Level 8 but now for the whole game. Cache busting solves the problem of browsers aggressively caching a bundle.js at a fixed URL: the bundler appends a content hash to each output filename (bundle.a3f9c2.js); when content changes, the hash and therefore the URL changes, forcing a fresh fetch, while index.html itself is served with no cache so the browser always discovers the current hashed filenames.

The Scale Manager (this.scale, configured via the scale block: mode, autoCenter, width, height) maps your fixed internal canvas size onto the variable browser viewport. FIT scales uniformly until one axis touches the viewport edge, letterboxing the rest, the right default for most fixed ratio arcade/platformer games. ENVELOP scales until the canvas covers the whole viewport, cropping overflow, good for backgrounds or portrait mobile. FILL stretches non uniformly, distorting the canvas, rarely acceptable. RESIZE actually changes the game's logical resolution to match the viewport, requiring your layout code to respond to resize events, appropriate for UI heavy, non fixed ratio games. keeps the canvas centered. Subscribe to from any scene when you need to react.

Deployment is simple once you have a static: GitHub Pages, Netlify, Vercel, Cloudflare Pages, or itch.io (which wraps your ZIP upload in an iframe, set the viewport dimensions in the page settings to match your canvas) all work. Two config details matter cross host: set in your bundler config so asset URLs are relative (absolute paths like break the moment your game lives at a subdirectory URL like ), and put runtime loaded assets in a folder that gets copied verbatim, assets imported through get hashed and transformed by the bundler, so a Phaser string reference to a processed file will silently break in production.

Wrapping for other platforms is qualitative knowledge at this tier, not hands on depth: Electron ships a Chromium instance alongside your for Windows/macOS/Linux desktop apps, with Node access in the main process for filesystem or native APIs. Capacitor (preferred over the older Cordova, maintained by the Ionic team) wraps in a native iOS/Android WebView, giving access to native plugins like camera and haptics. Both require app store specific signing and compliance work that is a project in itself, budget real time for the first submission on each platform. Input needs to be handled per device at minimum: keyboard (desktop), unified pointer (Phaser already treats mouse and touch identically), multi touch, and the Gamepad plugin (, polled via this.input.gamepad.pad1). A durable pattern is a custom InputManager class that exposes named intents (isJumpPressed) rather than raw hardware, so scenes never know which device is driving them.

The architectural half of this level is about scale rather than mechanics. A maintainable project structure separates (things that talk to the Phaser API as a full scene), (entity classes), (custom Phaser plugins, global or scene scoped), (plain JS singletons that happen to run in a game context, input abstraction, audio routing, a state machine), and. The rule of thumb: if it talks to the Phaser API, it's a scene/object/plugin; if it's pure logic, it's a manager or util.

The most important architectural upgrade at this tier is making your state machine explicit rather than implicit. A pile of booleans scattered across scenes ("is paused," "is game over," "is transitioning") is how bugs breed. An explicit StateMachine class, current state, a table of legal transitions, listeners per state, becomes the single authoritative source you can inspect from any module (GameFlow.state) without coupling to scene internals; scenes drive transitions on entry/exit  and react to transitions elsewhere.

Custom plugins formalize cross cutting concerns: a global plugin (Phaser.Plugins.BasePlugin, registered once at boot, reachable from any scene) suits save/load or analytics; a scene plugin (Phaser.Plugins.ScenePlugin, instantiated and destroyed per scene) suits scene scoped utilities like a shake system.

Testing and debugging without a built in test runner means layering strategies: unit test pure logic (state machines, save serialization) with Vitest/Jest without touching Phaser at all; scene integration tests via headless Chromium (Playwright) asserting on registry state; a DebugScene that launches a target scene directly with fixture data, excluded from production simply by not importing it from main.js; physics debug toggling (, always false before shipping); and Phaser's own overlay plus DevTools Performance for heavy update loops.

The architect's final mental model, tying together everything from Level 1 onward: a Phaser game is a composition of decoupled, event driven systems, scenes that don't reach into each other's internals, entities that emit rather than call outward, a registry as the single shared truth, and a state machine as the authoritative record of "what is happening right now." Every earlier rung, the display list, input polling vs events, animation as data, physics ownership, scene lifecycle, the tilemap/camera/audio pipeline, the entity/state architecture, and performance discipline, feeds into this final shape.

Prove it: Produce a deployable production build of the full game, bundled and optimized assets, Scale Manager configured for multiple screen sizes, hosted live on the web, with a written scene flow architecture diagram and a documented path to a packaged desktop or mobile build. This is the capstone: every earlier rung feeds into it.

Glossary.

AABB Collision, Axis Aligned Bounding Box collision, the broadphase check used by Arcade Physics: two never rotated rectangles tested for overlap. Fast but imprecise for non rectangular shapes.

Acceleration, A per frame change applied to a body's velocity, building up speed over time rather than setting it directly.

Active (pool state), The live/visible/updating state of a pooled object; the counterpart is inactive/dead. Toggling this is the core of object pooling.

Alpha, Opacity from 0 (transparent) to 1 (opaque), set via setAlpha.

Angle / Rotation, Rotational orientation in degrees (angle) or radians (rotation), around the object's origin.

AnimationManager (this.anims), The global singleton (on the Game, not the scene) storing clip definitions, referenced by key from any sprite anywhere.

Asset Pack, A JSON manifest describing a batch of files to load under one call.

Audio Sprite, One audio file containing multiple concatenated clips plus a JSON marker file of start/duration per clip. Reduces HTTP requests.

Audio Unlock Gesture, The browser rule blocking autoplay until user interaction; Phaser queues audio and flushes it on the first valid input event.

AUTO type, Phaser.AUTO: try WebGL, fall back to Canvas.

Batch / Draw Call Batching, The renderer grouping objects sharing a texture/blend mode into one GPU draw call; switching either breaks the batch.

Bitmap Font / BitmapText, Text rendered from a pre generated glyph texture atlas instead of the Canvas 2D text API; faster, GPU friendly, ideal for frequently updated HUD text.

Blend Mode, Controls pixel compositing (Normal, Add, Multiply, Screen); non Normal modes break batching with neighbors.

Body (physics), The physics representation attached to a GameObject: rectangles/circles in Arcade, arbitrary polygons in Matter.

Bounce, Coefficient (0, 1) for retained velocity after collision.

Bundler Build, Running Phaser through a bundler (Vite/webpack/Rollup/esbuild) to tree shake, transpile, and minify for production.

Camera, The viewport rendering a Scene; this.cameras.main is the default. Multiple cameras can coexist.

Camera Deadzone, A central rectangle the follow target can move within before the camera scrolls.

Camera Fade / Flash / Shake, Built in tweened camera effects for transitions, hits, and impacts.

Camera Follow / Lerp, centers the camera on a target; lerpX/lerpY (0, 1) smooth the chase.

Camera Zoom, Scales the viewport ( = 2x).

Canvas Renderer, The CPU based 2D fallback renderer; universally supported but doesn't batch.

Capacitor / Electron Packaging, Capacitor wraps a web game in a native iOS/Android WebView; Electron embeds Chromium for desktop. Neither changes Phaser code.

Children (Group), The collection managed by a Group, accessed via getChildren.

Collider, An Arcade relationship (physics.add.collider) that resolves overlap by separating bodies; distinct from Overlap.

Collision Category / Mask / Filter, Matter's bit field system  controlling which body pairs are tested at all, the cheapest performance lever in a dense scene.

Constraint, A spring like force link between two Matter bodies (or a body and a fixed point), with length, stiffness, damping.

Create, Scene lifecycle hook, called once after assets load; build the world here.

Cursor Keys, createCursorKeys's return object: up/down/left/right/shift/space, each a Key.

Custom Plugin, A class extending BasePlugin (global) or ScenePlugin (scoped), registered in config.

Deadzone (input, gamepad), Stick center range treated as zero to prevent drift; distinct from Camera Deadzone.

Depth (z order), Integer controlling render order, overriding raw display list order; higher = in front.

Display List, The ordered array of GameObjects a Scene draws each frame, back to front.

Drag (physics), Per frame damping opposite velocity, simulating resistance.

Dynamic Body, A moving physics body affected by gravity/velocity/collision.

Event Emitter, Phaser's pub/sub system (on/off/emit); Scenes, GameObjects, and managers all extend it.

Frame, One rectangular sub image within a spritesheet or atlas.

FrameRate, Animation clip playback speed in frames per second, independent of render frame rate.

FIT / RESIZE / ENVELOP / FILL (Scale Modes), Scale Manager modes for mapping internal canvas size to the browser viewport.

Game (Phaser.Game), The root object; owns the renderer, SceneManager, InputManager, and all subsystems.

Game Config, The object passed to: renderer type, dimensions, background, physics, scale, scene list.

Game Loop, The requestAnimationFrame driven heartbeat calling update/render on active scenes each frame.

GameObjectCreator (this.make), Creates a GameObject without adding it to the display list.

GameObjectFactory (this.add), Creates and immediately displays a GameObject.

Graphics, An imperative drawing GameObject (fillRect, strokeCircle, etc.); good for debug overlays and procedural shapes.

Gravity, Constant downward acceleration on dynamic bodies, set world wide in config or overridden per body.

Group, A container managing multiple GameObjects, optionally a physics integrated pool.

Image, A static, non animated GameObject.

Input Manager, The engine level system tracking pointer/keyboard/gamepad and routing to Scene InputPlugins.

Interactive (setInteractive), Opts a GameObject into pointer hit testing; without it, pointer events are silently ignored.

JSON Loader, loads structured data into the cache.

Key, A stateful object (isDown, isUp, getDuration) tracking one keyboard key.

Keyboard Plugin (this.input.keyboard), Manages all keyboard interaction.

Layer / Tile Layer, A Tiled layer holding a grid of tile indices, rendered in Phaser as a TilemapLayer.

Lerp, Linear interpolation, used for smooth camera follow.

Loader (this.load), The preload phase asset queuing/fetching system.

localStorage Save, Browser key value storage used for persisting progress; strings only, wrap in try/catch.

Matter Physics, Phaser's Matter.js based rigid body engine: polygons, joints, sleeping bodies, accurate normals.

Matter World, The Matter simulation container (this.matter.world).

Nine Slice, A 9 region scaling technique for UI panels keeping corners pixel perfect while stretching the center.

Object Layer, A Tiled layer of freeform objects (points/rectangles/polygons), read via.

Object Pooling, Recycling a fixed set of deactivated objects instead of creating/destroying, to avoid GC pauses.

Origin / Anchor, Normalized pivot point (0, 1 per axis) for position/rotation/scale; default top left.

Overlap, An Arcade check that fires a callback on intersection without physical separation.

Particle Emitter, A batch rendered system for spawning many lightweight visual particles.

Physics Group, A Group where every child automatically has a physics body.

Pixel Art Mode, disables texture smoothing for crisp nearest neighbor sampling.

Pipeline (WebGL), A named shader program/render state; custom pipelines enable post processing effects.

Pointer, Phaser's unified mouse/touch abstraction, with x/y/worldX/worldY/isDown.

Preload, The first lifecycle hook; queue asset loads here, never create GameObjects here.

Preloader Scene, A dedicated scene whose job is loading assets with a progress bar before launching gameplay.

Registry, The global DataManager (this.registry/game.registry) shared across scenes; emits events.

RenderTexture, An off screen canvas GameObject for baking static content.

Renderer, WebGL (GPU) or Canvas (CPU), the system translating GameObject data into pixels.

Scale Manager, Maps the game's logical resolution to the browser viewport; handles DPR, orientation, fullscreen.

Scene, A self contained module with its own display list, camera, physics world, input.

Scene Lifecycle.

SceneManager / ScenePlugin, The global orchestrator of all scenes / the per scene facade over it (this.scene).

Sensor (Matter), A body that generates collision events but exerts no force, Matter's equivalent of Arcade's overlap.

Sound Manager (this.sound), Manages audio playback, the unlock gesture, and volume/mute controls.

Sprite, An animation ready GameObject, created via add.sprite.

Spritesheet, A single image of uniformly sized frames sliced by grid arithmetic.

State Machine, A design pattern (not a built in class) tracking current state and legal transitions; essential for AI and whole game flow.

Static Body, A never moving, force immune physics body; cheap; used for terrain.

Text / BitmapText, Canvas 2D rendered text vs. GPU quad glyph text from a Bitmap Font.

Texture / Texture Atlas / TextureManager, GPU resident image data; a packed multi frame image + JSON descriptor; the global store of loaded textures.

Tiled, The free tile map editor Phaser has first class Tiled JSON support for.

Tilemap / Tileset / TilemapLayer, The parsed map data / the texture to name binding / the actual renderable, collidable layer.

Timeline, Sequences multiple tweens/calls/delays into one coordinated chain.

Tint, A multiplicative color overlay on a texture.

Transform, The combined position/rotation/scale of a GameObject.

Tween / TweenManager, Time based animation of numeric properties, with easing/duration/yoyo/repeat, auto managed by this.tweens.

Update, The per frame lifecycle hook, receiving.

Update List, The secondary list tracking objects needing per frame preUpdate calls.

Velocity, Speed/direction per second, integrated into position each frame.

Visible, Boolean controlling draw without removing from the display list or disabling physics.

World Bounds, A rectangular boundary on the physics world; keeps a body inside it.

Yoyo, A tween/animation option playing forward then backward before completing or repeating.

Zone, A transparent, non rendered GameObject used purely for input hit testing or as an invisible trigger region.


Part 5. Boot The Canvas Game Loop.

Boot the Canvas: Game Config and the Loop.
The engine is a loop: Phaser is a renderer plus a clock plus a system bus, everything else is built on those three things.

Tier: Beginner Lesson handle: Stand up a single HTML page that creates a Phaser.Game, draws something to the canvas in create, and logs a counter in update, proving you understand that update runs every frame and create runs once.

Intuition.

Imagine a flipbook. You draw a slightly different picture on each page, then flick the pages fast enough that your eye sees motion. A game engine is a machine that does this for you, sixty times per second, and Phaser is one such machine designed specifically for 2D games in the browser.

But Phaser is more than a drawing board. Before it can draw anything it needs to answer several questions: Where on the page should the canvas live? How wide and tall should it be? Should it use the GPU (WebGL) or fall back to the old 2D canvas API? Once those questions are answered, Phaser sets up the canvas element in your HTML, wires up a requestAnimationFrame loop, and then asks your code: what do you want to draw?

Your code answers that question through three functions you hand to Phaser: preload, create, and update. Think of them like this:
preload, The loading dock. You tell Phaser what assets (images, sounds, data files) to fetch before anything else happens. Phaser waits until they are all downloaded before proceeding.
create, The setup crew. Called exactly once, after loading is done. You build your scene here: place sprites, set up text, register physics bodies. The stage is prepared once.
update, The performance itself. Called on every single frame, ideally sixty times per second. This is where things move, checks happen, and the game reacts to the player.

The mental model that matters most for this lesson: create is a constructor; update is a loop body. If you put something in update that should only happen once, it will happen sixty times a second and you will spend an afternoon wondering why.

What's actually happening.

The Game instance.

When you write, Phaser does a cascade of initialization work:
It reads your config object and validates it.
It creates a element (or finds the one you pointed it at) and injects it into the DOM.
It creates a renderer, either a WebGL context or a 2D canvas context, depending on your type setting and what the browser supports.
It starts its internal System Bus (an event emitter that different subsystems use to talk to each other).
It boots all the subsystems your config enables: the Input Manager, the Sound Manager, the Texture Manager, the Animation Manager, and others.
It starts the Game Loop.

The Game instance is a singleton per canvas. You rarely interact with it directly after construction. It sits in the background orchestrating everything.

The renderer: AUTO, CANVAS, WEBGL.

Phaser ships with two renderers. WebGL hands drawing commands to the GPU through the browser's WebGL API, it is fast, supports batching, and enables shader effects. The 2D Canvas renderer uses the familiar CanvasRenderingContext2D API, slower for many objects, but universally supported.

The type field in your config controls which one you get:
Phaser.AUTO, Try WebGL first; fall back to Canvas if WebGL is unavailable. This is the default and almost always the right choice.
Phaser.WEBGL, Demand WebGL; throw if unavailable.
Phaser.CANVAS, Always use the 2D canvas renderer.

For this lesson it does not matter which renderer runs, the visual output is identical for simple shapes and text. It will matter in later lessons when you are drawing hundreds of sprites or applying post processing effects.

The game loop.

The loop is driven by the browser's requestAnimationFrame (rAF). Every time the browser is ready to paint a new frame, roughly every 16.67 ms at 60 Hz on a typical display, it calls back into Phaser's loop. Phaser then:
Advances its Time subsystem (calculating delta time, how many milliseconds passed since the last frame).
Calls the Scene Manager, which iterates through active scenes and runs their update logic.
Calls the Renderer, which walks the display list and draws everything.
Calls rAF again to schedule the next frame.

Your function is called inside step 2. The time argument is the total elapsed milliseconds since the game started; delta is the milliseconds since the last frame. Using delta to scale movement is essential for frame rate independent motion (covered in rung 3).

One tick of Phaser's game loop, driven entirely by the browser's own paint cycle, not a fixed timer.

The scene and the function set shorthand.

Phaser organizes all game content into Scenes. A Scene is a self contained context with its own display list, input handlers, physics world, and cameras. A full game might have a PreloaderScene, a MenuScene, a GameScene, and a GameOverScene.

For simple single scene projects, Phaser accepts a scene function set shorthand directly in the config instead of a full Scene class. You pass an object with preload, create, and update properties, and Phaser wraps it in a Scene for you. This is the quickest way to get something on screen, and it is exactly what this lesson uses. You will graduate to proper Scene classes in rung 6.

Inside preload, create, and update, this refers to the Scene context, the live Scene instance. That means this.add, this.load, this.input, this.physics, etc., are all available as properties.

vs a local dev server.

Phaser itself runs fine from a URL for trivial setups, just opening your HTML file in a browser. But the moment you try to load any external asset (an image, a JSON tilemap, an audio file), the browser's same origin policy blocks the request. Assets loaded with are fetched via HTTP, and is not HTTP.

The fix is to run a tiny local web server. The simplest options, install nothing permanently, works immediately if you have Node., ships with Python 3, zero configuration.
VS Code's "Live Server" extension, click a button.

For this lesson, since we are not loading external files, works. Start using a dev server from rung 4 onward when assets enter the picture.

The workflow (copy this).
Create a project folder with a single index.html file. No build tool, no bundler, just a file.
Add the Phaser script tag. Pull Phaser from a CDN for now:

Verify the CDN URL resolves to the latest stable release by checking the Phaser GitHub releases page or the official Phaser site, CDN paths change between major versions.
Write your config object. At minimum: type, width, height, and scene.
Write your scene function set. Three functions: preload (can be empty), create (draw something), update (log or move something).
Instantiate the game., that one line starts everything.
Open a terminal, start a local server, and navigate to (or whatever port it picks). Confirm the canvas appears.
Open DevTools and watch the console. You should see your update log firing rapidly, dozens of times per second. That cadence is the heartbeat of every game you will ever write.
Experiment deliberately:
Add a inside create. Reload. It appears once.
Add a counter inside update and increment it each frame. Log it. Watch it climb.
Move your canvas call from create into update. Reload. Watch what breaks (hundreds of overlapping objects pile up instantly). Move it back.

Produce the artifact.

Below is the complete, minimal HTML file for this lesson. Read every comment, they are part of the lesson.

What you should see.
A dark canvas, 800 no 600, with a purple rectangle and a pink circle.
Two lines of text in the upper left.
In DevTools console: appearing exactly once on load.
Every second, a new log line: (numbers approximate depending on your machine's frame rate).

Pitfalls.
Putting one time setup inside update.

Symptom: You see hundreds of overlapping text labels or rectangles piling up within seconds of running the game.

Cause: update runs every frame. If you call inside update, Phaser creates a new Text game object and adds it to the display list on every tick.

Fix: Anything that should exist once belongs in create. If you need to change a value each frame (the text content, position, color), create the object in create, save a reference, and mutate it in update:
Forgetting that this is the Scene.

Symptom, even though you copied working code.

Cause: You used an arrow function for preload, create, or update. Arrow functions do not have their own this, they inherit it from the enclosing scope, which is not the Scene.

Fix: Use function keyword declarations (or method shorthand in an object literal), not arrow functions, for your scene lifecycle functions.
Using and then wondering why assets don't load.

Symptom: Your game works perfectly until you try to load an image or audio file. Then you see CORS errors or silent failures.

Cause: Browsers block XMLHttpRequest / fetch requests from URLs due to the same origin policy. Phaser's asset loader uses these APIs internally.

Fix: Serve your project over HTTP with a local dev server. or are one liners that work everywhere.
Stale CDN URL.

Symptom: A blank page with a or error in the console pointing at the Phaser script tag.

Cause: CDN paths include version numbers. A URL that worked six months ago may 404 after a major release restructures the package.

Fix: Go to the official Phaser site (phaser.io) or the Phaser npm page and copy the recommended CDN script tag for the current stable release. Do not copy it from a tutorial that is more than a year old.
Canvas not visible due to CSS.

Symptom: The canvas element exists in the DOM (you can see it in DevTools), but the page is blank.

Cause: The default body margin, or a CSS on a parent, is clipping or offsetting the canvas. Sometimes the page background color matches the canvas background color and the canvas appears invisible.

Fix: Add at minimum. Use DevTools to inspect the canvas element's bounding box. Temporarily give it a bright border.
Expecting update to run a fixed number of times per second.

Symptom: Frame rate sensitive logic (movement, timers based on frame count) runs differently on different machines or in different browser tabs.

Cause: requestAnimationFrame syncs to the display's refresh rate, which varies, 60 Hz, 120 Hz, 144 Hz, or lower when the tab is in the background. A machine running at 120 Hz calls update twice as often as one at 60 Hz.

Fix: Use the delta parameter (milliseconds since the last frame) to scale all time dependent logic. You will build this habit in rung 3. For this lesson, just observe that delta is printed in the console and note that it hovers around 16 ms at 60 Hz.

Terms used.

requestAnimationFrame (rAF)
A browser API that calls a function immediately before the browser paints the next frame. Phaser drives its entire game loop from rAF. It syncs the game to the display's refresh rate and pauses automatically when the tab is backgrounded.

Game instance (Phaser.Game)
The root object created by. Owns the renderer, the Scene Manager, the Input Manager, the Texture Manager, and other subsystems. Created once; almost never accessed directly in day to day game code.

Config object
A plain JavaScript object passed to Phaser.Game. Declares the renderer type, canvas dimensions, background color, and the initial scene(s). Phaser reads it once at startup.

Renderer
The subsystem that translates game object data (position, texture, tint, alpha) into pixels on the canvas. Phaser ships two: WebGL (GPU accelerated) and Canvas (CPU 2D context). Selected by the type field in config.

Phaser.AUTO
A constant telling Phaser to choose the renderer: WebGL if supported, Canvas otherwise. The safest and most common value for type.

Scene
A self contained context that owns a display list, a camera, input handlers, and (optionally) its own physics world. Most games have multiple scenes. This lesson uses a single scene expressed as a function set shorthand.

Scene function set
A plain object passed as the scene value in config. Phaser wraps it in a Scene internally. Useful for simple single scene projects; replaced by Scene class instances in more complex games.

preload
Scene lifecycle hook called once before create. The correct place to call methods to queue asset downloads. Phaser waits for all queued loads to complete before calling create.

create
Scene lifecycle hook called once, after loading is complete. The correct place to build your scene: add game objects, set up physics bodies, register one shot event listeners.

Scene lifecycle hook called every frame. time is total elapsed ms; delta is ms since the last frame. The correct place for per frame logic: movement, collision checking, AI ticks, input polling.

Display list
The ordered collection of game objects (sprites, text, shapes, etc.) that Phaser draws each frame. Objects added with go onto the scene's display list. Order matters: later entries draw on top.

The factory namespace on a Scene for creating game objects and placing them on the display list in one call. Examples. "add" means "create and immediately register for drawing."

delta
Milliseconds elapsed since the previous frame. At 60 fps this is roughly 16.67 ms; at 120 fps roughly 8.33 ms. Multiply speed values by to make movement frame rate independent.

Same origin policy
A browser security rule that restricts which resources a page can fetch depending on its origin (protocol + host + port). Causes asset loads to fail when running from. Solved by serving files over HTTP with a local dev server.

Going deeper.

Immediate experiments (do before moving on):
Change width and height in the config. What happens to the canvas? What happens to the positions of your shapes?
Change backgroundColor to. Note that the value can be a CSS string or a hex integer.
Change type to Phaser.CANVAS. Open DevTools and look at the element's context attribute. Then change it to Phaser.WEBGL and compare.
Add a to the config. Add a to your HTML. Reload. Watch where Phaser injects the canvas.
Remove the guard from your update log. Watch the console flood with thousands of lines per second. Restore the guard.

Read in the Phaser docs:
The full list of config keys (Phaser.Types.Core.GameConfig), width, height, type, scene, backgroundColor are just the beginning. Look for fps, render, physics, scale, you will use them all in later rungs.
Phaser.Scene, the full class that the function set shorthand is wrapping. Understand this.sys and this.game as escape hatches back to the root engine.
The boot, start, ready, and shutdown scene events, the full lifecycle beyond just.

Bridge to rung 2:

Everything you drew this lesson, rectangles, circles, text, is a Game Object on the display list. Rung 2 makes that model explicit: you will add your first sprite (a textured image object), learn how origin controls the pivot point for position and rotation, understand depth for layering, and see the difference between (registers for drawing) and (creates without registering). The display list is the foundation everything else in Phaser builds on, once you understand it deeply, placing and layering anything in any future scene becomes mechanical.


Part 6. First Sprite Display List.

Your First Sprite and the Display List.
From blank canvas to living screen: place images, control layering, and transform objects with position, origin, depth, scale, rotation, and alpha.

Tier: Beginner Lesson handle: Load two images, place them on screen, set one's origin to its center and rotate it, and use depth/setDepth to control which draws on top.

Intuition.

Picture a theater stage. The stage itself is always there, that is your canvas, the thing Phaser boots in L01. Now picture the stage manager walking out with a stack of flat cardboard cutouts, actors, scenery, props, and pinning them to the stage one by one. Each cutout lands on top of whatever was already there. The pile of pinned cutouts, in the order they were pinned, is the display list.

That is almost exactly what Phaser does. Every time you call or inside create, you are handing a cutout to the stage manager and it gets pinned on top of the current pile. Phaser draws the pile from bottom to top every frame, so later added objects appear in front of earlier ones, unless you intervene with depth.

Now zoom in on a single cutout. Where is its handle, the point you grip when you move it? By default Phaser grabs the top left corner. That means when you say "put this cutout at position (400, 300)" Phaser places the top left corner at (400, 300). That is the origin. You can move the grip to the center, the bottom edge, or anywhere else as a fraction of the object's width and height. Once you understand the origin, rotation and scaling become obvious: Phaser rotates and scales the object around that grip point.

Hold that mental model, display list as ordered pile, origin as grip point, and this entire lesson clicks into place.

What's Actually Happening.

The asset pipeline: preload becomes create.

Phaser has a built in asset loader. You describe what you want in preload, and Phaser issues the network requests, waits for every asset to finish, then calls create. Nothing in create can reference an asset that wasn't declared in preload, you'll get a blank or a missing texture checkerboard if you try.

The first argument is a texture key, a string that becomes the in memory name for this asset. The second is the URL. After preload finishes, Phaser stores the decoded texture in its texture manager under that key. Every subsequent reference uses the key, not the URL.

GameObjects: Image vs Sprite.

Phaser has two lightweight display objects for still pictures:

For this lesson we use Image. Later lessons introduce Sprite when animations arrive.

The GameObjectFactory: this.add.

Inside any Phaser Scene, this.add is the GameObjectFactory. It creates an object, adds it to the scene's display list, and returns a reference to it.

Arguments. The object is born at those coordinates and immediately becomes part of what Phaser draws.

The GameObjectCreator: this.make.

this.make is the GameObjectCreator. It creates the object but does not add it to the display list automatically. You get an object you can configure before it appears, or one you might never add at all (for off screen processing, thumbnail generation, etc.).

The flag is the explicit opt out. You can also pass (the default) to make this.make behave like this.add.

Rule of thumb: reach for this.add in 95% of cases. Use this.make only when you need deferred or conditional display.

The Display List.

Every scene has one display list, an ordered array of GameObjects. Phaser iterates it front to back each frame and issues draw calls in that order, so lower index = drawn first = appears behind.

The display list is not a tree (unlike the DOM). It is a flat ordered array. When you, Phaser pushes the new object to the end of the array, which is why later additions appear in front.

Depth: overriding list order.

List order is inconvenient to manage directly as a game grows, you'd have to carefully sequence every add call. Phaser provides a depth property (sometimes called the z index) that overrides raw list order for the renderer.

Objects are sorted by depth before rendering, ascending. Higher depth = in front. Objects at the same depth fall back to their list order. Depth defaults to for every object, which is why list order matters when you haven't set it explicitly.

Origin: the grip point.

Origin is expressed as a fraction of the object's dimensions, top left corner (Phaser default), center (often what you want), bottom right corner, bottom center (handy for characters standing on the ground)

Changing the origin does not move the texture pixels in memory. It shifts which point on the object is treated as its anchor for positioning, rotation, and scaling. If you set origin to center and then move the object to (400, 300), the center of the image lands at (400, 300). With origin at top left, the top left corner lands there instead.

The transform properties.

Every GameObject has these writable properties (and matching setter methods):

All setters return this, so you can chain them:

Rotation and origin interaction.

Rotation always happens around the origin point. This is why centering the origin before rotating usually gives the result you expect: the object spins around its own middle. With origin at top left (the default), the object orbits around its top left corner, which looks like it is swinging on a pin.

setVisible vs. removing from the display list.

hides the object but keeps it in the display list. Phaser still iterates over it (with a fast early out), and its physics body (if any) stays active. Use setVisible for temporary hiding.

To truly remove an object from the display list without destroying it: or.

To destroy it entirely (frees memory).

The Workflow (copy this).
Create your project folder with an index.html, a game.js, and an subfolder. Drop two PNG images into, call them sky.png and logo.png (or any names; just keep them consistent).
Serve it locally. Phaser loads assets over HTTP, so opening index.html directly as a URL will cause CORS errors. Use a simple local server:
Boot the game with a config that targets a canvas element:
Declare assets in preload using for each image.
Place objects in create with. Capture the return value in a variable.
Set the origin on any object you plan to rotate or want centered.
Apply transforms, angle, scale, alpha, tint, via the setter methods.
Set depth on objects that need a specific z order. Objects without an explicit depth are all at and fall back to list order.
Open the browser console (F12) and check for red errors. The most common: asset key typo, wrong URL, serving from.
Tweak and iterate, change numbers and refresh. You don't need a build step for this lesson.

Produce the Artifact.

Here is the complete two file skeleton for this lesson. Fill in your actual asset filenames, adjust the numbers, and load it in a browser.

index.html.

game.js.

What you should see: A sky background filling the canvas, then the tinted red logo at depth 5, then the original logo (slightly transparent, rotated 15°) on top at depth 10, and the pale blue ghost image at depth 0 behind everything except the sky.

Experiment prompts:
Change to, watch it drop behind the red one.
Change to, the image flips upside down, rotating around its center because origin is.
Change to, now re rotate; notice it swings around the top left corner instead.
Set, the sky vanishes but the other objects stay.
Call, the sky is removed and freed.

Pitfalls.
Loading from, CORS error in the console.

Symptom: Browser console shows or. The canvas is blank.

Cause: Phaser uses XMLHttpRequest to load assets. Browsers block those requests when the page is opened directly as a local file (the protocol).

Fix: Run any local HTTP server. from your project folder is the quickest. The URL in your browser should start with.
Asset key typo, missing texture checkerboard.

Symptom: Phaser renders a small black and white checkerboard where your image should be. The console may show.

Cause: The key passed to this.add.image doesn't match any key registered in preload. Typo, wrong capitalization, or you loaded under one key and referenced another.

Fix: Keep keys short and lowercase. Paste the exact same string literal into both this.load.image and this.add.image, or store the key in a constant:
Image positioned off screen.

Symptom: No image visible, but no errors. You can verify the object exists with.

Cause: The x/y coordinates place the origin point outside the canvas bounds. With origin and coordinates on an 800 wide canvas, the entire image is off the right edge.

Fix: Remember the canvas goes from top left to bottom right. Use as a safe starting point, then move from there. Also confirm the image's actual pixel dimensions, a 64 no 64 sprite placed at (400, 300) with origin (0.5) will be entirely on screen; placed with origin (0, 0) its top left corner is at (400, 300) so its bottom right reaches (464, 364).
Rotation looks wrong, object spinning around corner.

Symptom: You call and the image swings awkwardly instead of spinning in place.

Cause: You forgot to set the origin. Default origin is top left, so rotation pivots around the top left corner.

Fix: Call before or after setAngle, order doesn't matter, origin is applied at render time. For objects that sit on the ground (like a character), puts the anchor at the bottom center, which looks natural.
Depth not taking effect, objects still in list order.

Symptom: You set but the logo still appears behind another object.

Cause A: The other object also has a high depth, or neither has been explicitly set (both at default ), so Phaser falls back to list order.

Cause B: You set depth before calling, which is fine, but then added the objects in the wrong order relative to their depth values and expected list order to win. List order only wins when depths are tied.

Fix: Log both objects' depths. Set them to clearly different values like, during development to make the sort order unambiguous.
this.make.image not appearing on screen.

Symptom: You created an image with and it is invisible.

Cause: this.make does not add to the display list by default. You created the object but never displayed it.

Fix: Either pass in the config object, or call afterward. Or just use, if you don't have a specific reason to defer display, this.add is simpler.
Chaining setters, forgetting this.add returns the object.

Symptom: You try to chain off but get a property error.

Cause: You're not confused, this.add.image does return the GameObject and you can chain setters. The issue is usually a stale reference: you called this.add.image without capturing it in a variable, then tried to call a method on undefined later.

Fix:
Tint leaves the image pure black or white.

Symptom: You set expecting a red overlay but get a completely red saturated or wrongly colored result.

Cause: Tinting is multiplicative. If your source image is mostly white, tinting red gives bright red. If the source is mostly black, red tint produces near black (because ). This is expected behavior.

Fix: Tinting works best on light colored or grayscale source images. For dark images, brighten the source or use a shader. To remove a tint.

Terms Used.

Display list
The ordered array of GameObjects that Phaser draws each frame, bottom to top. Adding an object with appends it to the end of this list.

Texture key
A string identifier you choose in preload when you load an asset. All subsequent references to that asset use this key, not the file URL.

Texture manager
Phaser's internal store of decoded image data, keyed by texture key. Populated during the preload phase.

GameObjectFactory (this.add)
The scene's factory object for creating GameObjects and immediately adding them to the display list. The entry point for almost everything you put on screen.

GameObjectCreator (this.make)
The scene's factory for creating GameObjects without automatically adding them to the display list. Useful for deferred or conditional display.

Image
A lightweight Phaser GameObject for displaying a single static texture. No animation support. Use when you don't need frame by frame changes.

Sprite
A Phaser GameObject that supports animation playback via the AnimationManager. Slightly heavier than Image. Covered in L04.

Origin
A fractional anchor point on a GameObject, expressed as a fraction of its width and height. Determines the reference point for position, rotation, and scaling. Default is, top left.

Depth (z index)
A numeric property on each GameObject that overrides display list order for rendering. Higher depth = drawn in front. Objects with equal depth fall back to list order.

Transform
The set of spatial properties on a GameObject: position (x, y), scale (scaleX, scaleY), rotation, and origin.

Alpha
A float from 0 to 1 controlling opacity. 0 is fully transparent; 1 is fully opaque.

Tint
A multiplicative color overlay applied to a texture at render time. Set with.

Hides or shows a GameObject without removing it from the display list or deactivating its physics body.

destroy
Removes a GameObject from the display list, frees its memory, and disconnects it from all Phaser systems. The reference becomes invalid after this call.

Going Deeper.

Practice variations before moving on:
Replace the static images with simple colored rectangles  so you don't need any asset files at all, it's the fastest way to experiment with origin and depth.
Try, text is also a display list object with the same transform properties.
Explore and, list manipulation without touching depth values.
Read about setInteractive on an Image in the Phaser docs to see how display objects connect to input, that is L03.

What comes next, L03: Input:

You now know how to place and transform objects. The natural question is: how does the player move them? L03 connects human input, keyboard presses, pointer clicks, drag, to the objects you've learned to place. You will distinguish per frame polling (is the key held right now?) from one shot events (did the key just go down?), and you will make objects respond to pointer interaction. The display list you mastered here is the same one you will be pushing around with input events.


Part 7. Input And Keyboard Pointer Control.

Input: Driving Objects with Keyboard and Pointer.
You are the controller: Connect human gestures to on screen motion by distinguishing per frame polling from one shot events.

Tier: Novice Lesson handle: Make a sprite you can move with arrow keys (polled in update) and click/tap to teleport it, plus one object you can drag with the pointer.

Intuition.

Think about the difference between holding down a key on a piano versus pressing a button on a vending machine.

When you hold a piano key, the note plays for exactly as long as your finger is pressed, every fraction of a second you are still pressing, the note continues. The moment you lift your finger, it stops. That is polling. Each frame, Phaser asks: "Is this key still down?" and acts accordingly.

When you press a vending machine button, the machine receives one discrete signal, the press, and reacts once. You do not need to keep holding it. That is an event. The press fires, the callback runs, and then it's over.

Both models exist in Phaser's input system, and the right one depends entirely on what you're building:
Moving a character, polling. You want the movement to be continuous and frame locked. Every frame the arrow key is held, the character moves a little further.
Firing a bullet, event. You want one bullet per keypress, not a torrent just because the frame rate is 60 fps.
Clicking a button, event. One click, one action.
Dragging an inventory item, a mix. dragstart and dragend are events; the drag itself is continuous pointer tracking.

The single biggest mistake beginners make is wiring everything to events and then wondering why their character stutters, or why pressing a key fires the action sixty times a second. Getting the polling/event boundary right is the core skill of this lesson.

What's Actually Happening.

The InputManager and InputPlugin.

Phaser has a central InputManager (owned by the Game) that absorbs raw browser events, mousemove, mousedown, mouseup, touchstart, touchmove, touchend, keydown, keyup, and normalises them across devices. This is the engine layer you never talk to directly.

Each Scene gets its own InputPlugin, accessible as this.input. The InputPlugin is what you call in your scene code. It knows about the game objects in that scene and connects browser input to them. When the InputManager sees a mousedown, it fires it into every active scene's InputPlugin, which then figures out which game objects were under the pointer and fires the right events on those objects.

The Keyboard Plugin.

The InputPlugin includes a keyboard manager you reach via this.input.keyboard. It does two things:
Creates key objects, JavaScript objects that track whether a specific key is currently held. You read these every frame in update.
Emits events, fires and on itself (or keydown/keyup for any key) so you can react once per press.

The most common entry point is. This returns a pre built object:

Actually, by default createCursorKeys binds the four arrow keys, shift, and space, not WASD. WASD requires separate addKey calls (shown below).

Each Key object has:
isDown, true while the key is physically held
isUp, true while the key is not held
getDuration, milliseconds since the key was pressed (useful for charging mechanics)

The Pointer System.

this.input also exposes this.input.activePointer, the current mouse/touch state. Pointers have:
x, y, current canvas position
isDown, whether the button/finger is pressed
worldX, worldY, position adjusted for camera scroll (important once you add a camera)

For click/tap events on the scene globally:

Making Game Objects Interactive.

By default, game objects are invisible to input. They sit on the display list and get drawn, but Phaser does not hit test them. To opt in, call:

This tells Phaser to include the sprite in pointer hit testing. Under the hood, Phaser uses the sprite's bounding rectangle (or a custom shape you can supply) to decide whether a pointer event lands on this object.

Once a game object is interactive, you can listen to:

You attach these with:

Drag.

Dragging is a superset of interactivity. After setInteractive, call:

Then Phaser emits drag lifecycle events on the object:

The drag callback receives where dragX/dragY are the adjusted world coordinates Phaser thinks the object should be at (accounting for the initial offset of where you grabbed it). You assign those directly:

Listener Cleanup and Scene Lifecycle.

Phaser automatically removes all listeners attached to a scene's this.input when the scene shuts down, those are safe. Listeners you attach to game objects  are also cleaned up when the object is destroyed.

The leak to watch for: if you attach listeners to this.input.keyboard using the raw EventEmitter pattern, those listeners are tied to the keyboard plugin's lifetime, not to any particular game object. If you launch and shut down a scene repeatedly without explicitly calling, you can accumulate duplicate listeners. The fix is to always pair your on with a matching off in the scene's shutdown or destroy event, or use once for one shot callbacks.

The Workflow (Copy This).

Follow these steps in order every time you build input driven behavior:
Decide: polling or event?
Continuous motion while held becomes polling (isDown in update)
One action per press/click becomes event ( or )
Create cursor keys (or specific keys) in create.
Register one shot listeners in create, not update.
Attaching listeners inside update stacks a new listener every frame, this is the number 1 beginner mistake. Always register in create.
Poll in update for motion.
Make objects interactive before attaching pointer events.
For drag: setInteractive then setDraggable, then listen to drag.
Clean up explicitly if reusing scenes.

Produce the Artifact.

Below is a complete, working Phaser scene implementing all three behaviors: arrow key movement (polled), click to teleport (event), and drag (pointer drag). Drop this into a standard Phaser game config pointing at a single scene.

What to experiment with after it runs.
Change SPEED to 400 and feel how it changes.
Replace the pointerdown teleport with pointerup, does it feel different? (It fires on release, not press.)
Add a second draggable object and see that both can be independently dragged.
Comment out and notice the drag stops working, confirming that setDraggable alone is insufficient.
Change to and press R twice. The second press does nothing.

Pitfalls.
Registering listeners inside update.

Symptom: Your callback fires dozens of times per click, or memory usage climbs. Fix: Always register event listeners in create or other one time lifecycle hooks.
Forgetting setInteractive before pointer events.

Symptom: Clicking the sprite does absolutely nothing and no error is thrown, Phaser silently ignores pointer events on non interactive objects. This is the most common silent failure in input code.
Using canvas coordinates instead of world coordinates with a camera.

Symptom: Clicking puts the sprite in the wrong place once the camera has scrolled. pointer.x/pointer.y are always canvas relative. pointer.worldX/pointer.worldY are camera adjusted. This lesson doesn't have a scrolling camera, so pointer.x works fine here, but build the habit now.
Frame rate dependent movement.

Symptom: Movement feels faster on high refresh monitors, slower on low end devices. Always multiply movement by to express speed in pixels per second.
Leaking keyboard listeners across scene restarts.

Fix: In your shutdown handler (which fires on, and ), explicitly remove:

Or, since Phaser's InputPlugin is destroyed and recreated on scene restart, you can also rely on storing the key object  and checking isDown in update instead of using events, then there's nothing to leak.
setDraggable without setInteractive.

This pairs with pitfall number 2 but it's worth calling out separately because the two calls look symmetrical and it's easy to forget the order.
Checking JustDown for movement (wrong tool for the job).

JustDown returns true only on the single frame when the key transitions from up to down. Use it for one shot triggers (toggle a door, fire a shot). For continuous movement, use isDown.

Terms Used.

InputManager
The engine level singleton (on game.input) that subscribes to raw browser events and normalises them across mouse/touch. You rarely access this directly.

InputPlugin
The scene level input API (this.input). Owns the keyboard plugin, the pointer objects, and the hit testing logic for interactive game objects. All input code in your scenes goes through this.

Keyboard Plugin
Accessible via this.input.keyboard. Tracks key states and emits key events. Created automatically when you first access it.

createCursorKeys
A convenience method that creates and returns a CursorKeys object pre bound to the four arrow keys, shift, and space.

addKey(keycode)
Creates and returns a single Key object bound to the given keycode. Use Phaser.Input.Keyboard.KeyCodes for the constants (e.g., KeyCodes.W).

Key object
A stateful object tracking one keyboard key. Has isDown, isUp, getDuration, and emits its own down/up events.

isDown
Property on a Key object. true on every frame the key is physically held. Used for polling in update.

JustDown(key), returns true only on the single frame when the key first transitions to pressed. One shot use only.

Pointer
Phaser's unified abstraction over a mouse cursor or a touch finger. Has x, y, worldX, worldY, isDown. Accessible as this.input.activePointer or received as the first argument in pointer event callbacks.

setInteractive
Method on any game object. Opts the object into Phaser's hit testing system so it can receive pointer events. Without this call, pointer events on the object are silently ignored.

setDraggable(gameObject)
Called on this.input (the InputPlugin), not the object itself. Marks an already interactive object as draggable, enabling dragstart, drag, and dragend events.

drag event
Fires on a draggable game object while the pointer moves with the button held. Receives, use dragX/dragY to update the object's position.

worldX / worldY
Pointer coordinates transformed by the camera's scroll and zoom. Use these instead of x/y when the camera is not at origin.

delta
The second parameter of. Milliseconds elapsed since the last frame. Divide by 1000 and multiply by your speed to get frame rate independent pixel per second movement.

listener leak
A programming mistake where event listeners accumulate across multiple scene restarts or reuses, causing callbacks to fire multiple times for a single event.

shutdown event
Fires on this.events when a scene is stopped, restarted, or put to sleep. The correct place to remove keyboard and other listeners that would otherwise leak.

Going Deeper.

You now know how to read input, but the player sprite is still just sliding around without any sense of weight, bounce, or collision. In L04: Spritesheets, Atlases, and Animation, you replace the plain colored square with a real animated sprite, slicing a spritesheet into frames, defining walk and idle animations, and driving them from the same isDown checks you wrote here. The input pattern stays exactly the same; you're just making the moving object look alive.

When you're ready to go further with input itself, look into, binding non arrow keys like WASD
Phaser.Input.Keyboard.JustDown and JustUp, reliable one frame transition detection
Gamepad plugin (this.input.gamepad), controller support that mirrors the keyboard API closely
Custom interactive shapes, pass a Phaser.Geom.Circle or Phaser.Geom.Polygon to for non rectangular hit areas
Input priority and stopPropagation, when two interactive objects overlap, controlling which one receives the event
Multi touch, to track more than one simultaneous touch point


Part 8. Spritesheets And Animation.

Spritesheets, Atlases, and Animation.
Sprites come alive: Slice image sheets into named frame sequences and drive them from a single global animation manager, so every object plays the right clip at the right moment.

Tier: Novice Lesson handle: Import a walk cycle spritesheet, define idle/walk/jump animations once globally, and play the correct one based on the input state from rung 3.

Intuition.

Imagine a flipbook. You draw a running figure across fifty pages: on page 1 the left foot is forward, on page 8 both feet are under the body, on page 16 the right foot is forward, and so on. To play the animation you thumb through the pages quickly. To pause it you just hold the book still. To play a different clip, say, a jump, you flip to a different range of pages.

A spritesheet is that flipbook, flattened into a single image file. Each "page" is a rectangular region of pixels called a frame. Phaser's job is to know where each frame lives on the sheet, cut it out at render time, and advance to the next one on schedule. You never actually move pixels around; the GPU just adjusts which rectangle of the texture it samples each frame.

The AnimationManager is the director who wrote the shooting script for every clip: "idle" plays frames 0, 3 at 8 fps and loops forever; "walk" plays frames 4, 11 at 12 fps and loops; "jump" plays frames 12, 17 at 10 fps and does not loop. Each sprite on screen is an actor who follows the director's script, the clip definition lives in one place, but any number of sprites can perform it simultaneously and independently.

That global definition / per instance playback split is the most important idea in this lesson. Get it wrong and you end up with duplicated config, mismatched frame ranges, and animations that stomp on each other.

What's actually happening.

The texture cache and the frame registry.

When you call in preload, Phaser:
Downloads the image and stores the raw pixels in the TextureManager under the key you supply.
Registers a FrameData object that maps integer frame indices to pixel rectangles. For a spritesheet you supply frameWidth and frameHeight (and optionally startFrame, endFrame, margin, spacing) and Phaser computes the grid arithmetic. Frame 0 is top left, frame 1 is one step right, and so on across each row before wrapping to the next.

A texture atlas does the same thing but the frame positions come from a JSON file instead of a grid formula. The JSON can name frames arbitrarily  and pack them non uniformly, which is more space efficient. You load it with. Everything downstream, animations, setFrame, setTexture, works identically once the atlas is loaded.

The AnimationManager.

this.anims is a singleton owned by the Game instance, not by the scene. This is intentional: animations are data, not scene objects. A clip you define in GameScene is still available in UIScene and MenuScene. You define a clip once with and Phaser stores it in a global map keyed by the string name you give it.

The config object the manager cares about:

frames is almost always built with the helper for spritesheets, or for atlases. The helper returns the array so you don't have to type it by hand.

Per instance animation components.

Every Sprite (and Image, though it can't animate) carries an AnimationState component at sprite.anims. This component is what you call play, stop, pause, resume, and chain on. It holds the current clip reference, the current frame index within that clip, an elapsed timer, and the repeat counter. Two sprites playing the same clip have completely independent AnimationState instances, pausing one does not pause the other.

The game loop's role.

Each update tick, Phaser calls internally on every active sprite. It adds delta (milliseconds since last frame) to an accumulator. When the accumulator exceeds ms, the state advances to the next frame, resets the accumulator, and calls setFrame on the underlying GameObject, which updates the texture crop rectangle the renderer will use. No pixel copying; just a different UV rectangle handed to the GPU.

Flipping vs. separate left/right frames.

Artists sometimes include mirrored frames in the sheet. More often they don't, relying on to mirror horizontally for free at the GPU level. setFlipX just negates the horizontal scale in the transform, it costs nothing extra and is the conventional approach. You choose the direction at play time based on velocity or last pressed direction.

The workflow (copy this).

Step 1, Obtain or create a spritesheet.

You need a PNG where every frame is the same pixel dimensions. Common free sources include itch.io asset packs and OpenGameArt. For prototyping, a 192 no 48 sheet with six 32 no 48 frames works fine, draw stick figures if you have to. Note the exact pixel dimensions of one frame before you write any code.

If you have a texture atlas (an image plus a JSON file in Phaser/TexturePacker format), the steps are nearly identical; just swap the load call and the frame helper.

Step 2, Load in preload.

The key is a string you choose. It must be unique within the TextureManager. Reusing a key for a different image silently overwrites the old one, name carefully.

Step 3, Define animations in create.

Define every clip once. The conventional place is early in create before you create any sprites. If you have many clips, consider a dedicated method createAnims you call from create.

For a texture atlas you would write:

Step 4, Create the sprite and start its default animation.

add.sprite instead of add.image because sprites have the animation component. The second argument to play can be true to ignore if the animation is already playing, more on that below.

Step 5, Switch animations in update based on input.

Carry forward the cursor keys from L03:

The second argument true passed to play is ignoreIfPlaying. Without it, every call to update restarts the animation from frame 0, producing a frozen, flickering sprite. With it, Phaser only starts the clip if it is not already the active one. This is the single most common beginner mistake in Phaser animation.

Step 6, React to animation events.

Listen on the sprite's anims component, not on a global emitter:

Event names changed across Phaser major versions, verify against the current docs if you see silent failures. The pattern shown here matches Phaser 3's current API.

Step 7, Chain animations.

chain queues a clip to play automatically when the current one ends. Useful for entry/exit sequences:

chain only triggers after a non looping clip ends. Chaining after a clip has no effect.

Produce the artifact.

Below is a self contained scene that demonstrates everything in this lesson. Drop it into a Phaser project that already has the loader wired up (see L01 for the game config scaffold). Replace the spritesheet path and frame dimensions with your actual asset.

What to do:
Plug in your actual spritesheet path and frame dimensions.
Open DevTools and confirm the texture loads (Network tab, no 404).
Press left/right: you should see the walk clip, sprite mirroring on left.
Press up: you should see the jump clip play once, then return to idle.
Open the Phaser Inspector browser extension (if you have it) to see the live AnimationState on the sprite.

Pitfalls.
Calling play every update tick without ignoreIfPlaying.

Symptom: The sprite appears to freeze, or flickers on a single frame.

Cause: with no second argument resets the animation to frame 0 every time it is called. In a 60fps game, "walk" restarts sixty times per second, you never advance past the first frame.

Fix: Always pass true as the second argument. Or check before calling play.
Wrong frame count or dimensions.

Symptom: Frames look sliced wrong, you see parts of adjacent frames, or blank space, or the wrong character.

Cause: The frameWidth / frameHeight you passed to load.spritesheet doesn't match the actual pixel dimensions of a single frame in the image.

Fix: Open the image in an editor that shows pixel coordinates. Measure one frame precisely. Watch for sheets that include a margin (empty pixels around the whole sheet) or spacing (empty pixels between frames), both margin and spacing are separate config properties.
Defining animations more than once.

Symptom: A console warning like appears on scene restart, and animations sometimes misbehave.

Cause: is called every time the scene starts (every time you restart from a game over, for instance), but the AnimationManager is global and persists across scene restarts.

Fix: Guard with before defining, or check per clip. A clean pattern is a createAnims method that bails early if any of its keys already exist.
Using this.add.image instead of this.add.sprite.

Symptom: or.

Cause: add.image creates a GameObject without an AnimationState component. Only add.sprite (and add.mesh, add.rope, and similar) include animation support.

Fix: Replace this.add.image with this.add.sprite. Both accept the same arguments. The only cost is the tiny memory overhead of the AnimationState component.
Atlas JSON format mismatch.

Symptom: load.atlas loads without error, but generateFrameNames returns an empty array and nothing renders.

Cause: Phaser expects the Phaser/Starling JSON Hash format by default. If your tool exported JSON Array format, or Unity's sprite sheet format, Phaser won't find the named frames.

Fix: In TexturePacker or your atlas tool, choose the "Phaser 3" or "JSON Hash" export preset. If you must use a different format, check whether Phaser's loader has a matching overload for it (some formats are supported via a different load call).
Animation events firing on the wrong object.

Symptom: You listen with but the callback never fires.

Cause: In some Phaser builds the event is (the key suffixed form) instead of. Or you wired the listener to this.anims (the global manager) instead of to the sprite instance.

Fix: Listeners for per sprite events always go on the sprite. If the generic animationcomplete isn't firing, try the key specific variant. Consult current Phaser docs, event names are stable within a major version but have shifted between major versions.
Flipping causes hitbox misalignment (once physics is added).

Symptom: After adding Arcade Physics in L05, a left facing sprite collides correctly but a right facing (flipped) one clips through walls.

Cause: setFlipX mirrors the rendered pixels around the sprite's origin. If the physics body has an offset (set with ), that offset is expressed in the non flipped space and does not automatically mirror.

Fix: When you add physics, set the body offset symmetrically, or adjust the offset whenever you flip. This is a L05 concern, just file it away for now.

Terms used.

Spritesheet
A single image file containing multiple animation frames arranged in a uniform grid. Every frame has the same pixel dimensions. Phaser computes frame positions using frameWidth, frameHeight, margin, and spacing.

Texture atlas (sprite atlas)
A single image packed with frames of varying sizes, accompanied by a JSON file that names each frame and records its position and dimensions. More space efficient than a spritesheet because padding free packing wastes fewer pixels.

Frame
One image within a spritesheet or atlas, the smallest unit of animation. Identified by an integer index in a spritesheet, or by a string name in an atlas.

FrameData / frame registry
Phaser's internal record of where every frame lives within a texture. Built at load time from your config or JSON.

AnimationManager (this.anims)
The global singleton that stores clip definitions. Lives on the Game object, not on any scene. Clips defined here are visible to every scene.

Clip (animation clip)
A named sequence of frames with timing metadata (frameRate, repeat, yoyo). Defined once in the AnimationManager; played on individual sprites.

AnimationState (sprite.anims)
The per sprite component that tracks which clip is playing, which frame is current, and how much time has elapsed. Independent for every sprite instance.

Helper that returns a array from a spritesheet by integer range. Options: start, end, first, frames (explicit array of indices).

Helper that returns a array from an atlas by frame name pattern. Options: prefix, start, end, zeroPad, suffix, frames (explicit array of names).

Starts a clip on a sprite. The second argument (ignoreIfPlaying) prevents restarting if the same clip is already active, essential in update.

Queues a clip to play automatically when the current clip ends. Only meaningful for non looping clips.

Sentinel value meaning "loop forever." means play once (no repeats). N means play, then repeat N more times (so total N+1 plays).

Plays the clip forward, then backward, before repeating. Useful for idle breathing cycles and pulsing effects.

Mirrors the sprite horizontally by negating its horizontal scale. No extra texture memory or CPU cost, the GPU handles it.

ignoreIfPlaying (second argument to play)
When true, the call is a no op if the requested clip is already playing. The single most important animation correctness pattern.

Going deeper.

Nested animations and blending. Phaser's AnimationManager does not do bone based blending (that's the domain of Spine or Dragonbones plugins). If you need smooth transitions between clips, you can fake it with a short transition clip (a few frames that bridge two poses) that you chain between them.

Atlas authoring. Learn TexturePacker or the free Shoebox tool. A well packed atlas can cut your draw calls and load times meaningfully for larger sprite sets. Understand the difference between JSON Hash and JSON Array export formats before you touch load.atlas in anger.

Animation from Tiled. In L07 you'll load tilemaps from Tiled. Tiled can also animate individual tile IDs, a different animation system from this.anims, one that drives tile flipping at the tilemap layer level rather than per sprite. Know they coexist.

make.sprite vs add.sprite. add.sprite adds to the display list immediately; make.sprite creates the object without adding it. You saw this distinction in L02 for images; it applies equally to sprites.

Physics bodies and animation. The next rung, L05, Arcade Physics, bolts a body onto your sprite. Body size and offset need to match the visual frame, and the body does not resize automatically when you switch between a crouching animation and a standing one. Plan your character's collision geometry relative to your frame dimensions before you start adding physics.

Bridge to L05: In L05 you'll take this animated sprite and attach an Arcade Physics body to it, giving it velocity and gravity so the jump animation finally corresponds to real upward motion, and the idle/walk/jump switching you built here becomes the controller for a physically simulated character.


Part 9. Arcade Physics Movement Collision.

Arcade Physics: Velocity, Gravity, and Collision.
Physics as a service: Arcade Physics hands your game objects a simulated body, one that falls, slides, bounces, and stops, without you doing a single line of math.

Tier: Intermediate Lesson handle: Build a small platformer: a gravity bound player that walks and jumps, collides with a static ground/platform group, and overlaps with collectible coins that disappear on pickup.

Intuition.

Imagine you glue a tiny invisible rectangle onto each of your sprites. That rectangle has mass, well, not really, but it has velocity, and the world has a downward tug called gravity. Every frame, the physics system looks at that rectangle, asks "how fast is it moving? what forces are acting on it? did it bump into anything?", and moves the rectangle accordingly. The sprite just follows wherever the rectangle goes.

That's Arcade Physics. It is deliberately simple: the rectangles are always axis aligned (no rotation), and collisions are resolved by checking whether two rectangles overlap, a test called AABB (Axis Aligned Bounding Box). No polygons, no circles, no rotation physics, no friction coefficients. Just fast, predictable, box vs box math that runs fine even with hundreds of objects.

The payoff for that simplicity is speed and predictability. A platformer, a top down shooter, a brick breaker, a bullet hell, all of these play perfectly fine with AABB collision. When you need real shapes or rotation physics, that's when you graduate to Matter (rung 9). But for the vast majority of games you'll build, Arcade Physics is exactly the right tool.

The central mental model to internalize before writing a single line:
Dynamic body, a body that moves. The physics engine pushes it around, applies gravity, resolves collisions. Your player character is a dynamic body.
Static body, a body that never moves. It has a fixed position and the physics engine won't let dynamic bodies pass through it, but the engine does not apply gravity or velocity to it. Ground tiles and platforms are static bodies.
Collider, declares that two things block each other. If a dynamic body tries to pass through a static body (or another dynamic body), the engine pushes them apart. They physically stop each other.
Overlap, declares that two things detect each other without blocking. If a dynamic body walks into an overlap zone, you get a callback, but neither body is pushed away. Coins are overlaps, not colliders.

Collider = blocking. Overlap = triggering. You will mix these up once and then never again.

What's Actually Happening.

Enabling Arcade Physics in the Config.

Phaser's physics systems are opt in. You activate Arcade Physics by adding a physics key to your game config:

Setting is one of the most useful development moves you can make. It draws a colored rectangle around every physics body so you can see exactly what the engine is seeing, independent of what your sprites look like. Flip it on whenever something isn't colliding the way you expect.

The gravity setting here is world gravity, the default pull applied to every dynamic body. You can override it per body if you want some objects to ignore world gravity (say, a flying enemy).

Giving a Game Object a Physics Body.

creates a Phaser sprite and immediately attaches a dynamic body to it. The body's initial size and offset are taken from the sprite's current frame dimensions.

Under the hood, this is equivalent to:

Either form works; the first is just more convenient when you know you want physics from the start.

The body lives at this.player.body. You'll reference this directly sometimes, for example, to check body.blocked.down (is the player standing on something?) or body.velocity.x.

Static Bodies and Groups.

For ground and platforms that never move, use a static physics group:

Then add tiles or sprites into it:

Each sprite added to a static group automatically gets a static body. Static bodies are dramatically cheaper than dynamic bodies, the engine does not run the force/velocity math for them each frame. They just sit there and block things.

If you move a static body after creation (e.g., a moving platform, which is a design anti pattern in Arcade Physics, but sometimes needed), you must call on it to update the internal broadphase cache. Forgetting this is a common collision not working bug.

Velocity, Acceleration, Drag, Bounce.

The physics engine exposes several forces you can apply to a dynamic body. They compose:

Velocity, the current speed in pixels per second. Setting it directly is the most common technique for player movement:

Acceleration, applied every frame, accumulates into velocity. Useful for smooth start/stop feel. Less common for simple platformers.

Drag, friction applied to slow the object down automatically each frame. If you set a high drag and apply acceleration, you get a snappy feel with natural slowdown. If you set velocity directly, drag isn't usually needed.

Bounce, a coefficient (0 to 1) that determines how much velocity is retained after a collision. means the body stops dead. means it reflects with full speed. means it keeps half its speed.

Gravity override per body:

The AABB Collision Model.

Arcade Physics collision detection is purely rectangular bounding box vs rectangular bounding box. Every frame:
The engine moves all dynamic bodies according to their velocity and forces.
It checks all registered colliders and overlaps for intersection.
For colliders, it resolves penetration by moving the bodies apart and zeroing the velocity component in the direction of penetration.
For overlaps, it fires the callback without adjusting positions.

"AABB" just means the rectangles are always aligned to the X and Y axes, they never rotate. This is what makes the collision math fast. The tradeoff is that a diagonal sprite (like a sloped hill) can't be represented as a single tilted box; you'd need to fake it with multiple small horizontal boxes, or switch to Matter physics.

Body Size and Offset.

By default, the physics body is sized to match the sprite's frame. This is often wrong. A character sprite might have extra empty pixels around it, the physics body wraps all of them, making collision feel "fat" and frustrating.

Fix this by shrinking the body:

Setting a good body size is one of the main "feel" tuning tasks in a platformer. Toggle and watch the body rectangle while moving, you'll immediately see if it's oversized.

Colliders vs Overlaps, The Defining Distinction.

A collider makes two objects solid to each other:

An overlap detects when two objects occupy the same space, without any physical response:

The signature for both is the same:
collideCallback, called when a collision/overlap happens. Receives.
processCallback, an optional gate function. Return true to allow the collision to be processed, false to skip it. Useful for one way platforms.
callbackContext, what this refers to inside the callbacks. Almost always pass this (your scene).

The object1 and object2 arguments are flexible: they can be a single sprite, a Group, a StaticGroup, or an array of those. Phaser expands it out internally.

Groups for Collectibles.

A physics Group (dynamic) is the right tool for a set of similar, moving or destroyable objects:

Because coins are in a dynamic group, they will be affected by world gravity unless you disable it per coin:

Or, if your coins sit on platforms and should fall naturally, leave gravity on and add a collider between coins and platforms.

World Bounds.

prevents a body from leaving the canvas entirely. This is almost always what you want for a player:

You can also set a world bounds event listener if you need to know when the player hits a world edge:

The Ground Check: Is the Player Standing?.

The core question for a platformer jump is "can the player jump right now?" The answer is almost always "only if they're on the ground." Phaser tracks this for you:

body.blocked has four properties. Each is true if the body is currently touching a solid surface in that direction as a result of this frame's collision resolution. blocked.down is true when the bottom of the body is resting on a collider surface, which is your ground check.

Do not use body.touching.down unless you know why. touching tracks direct contact in the current frame before resolution, while blocked tracks whether the body was stopped by a surface. For a standard ground check, blocked.down is what you want.

The Workflow (Copy This).
Enable Arcade Physics in config, add the physics key with and set world gravity. Turn debug on.
Create static group for terrain, then ground and platform sprites into it.
Create player with physics. Set, and tune / to match the visual.
Register a collider between player and platforms.
Create a group for collectibles, spawn coin sprites into it, set if they should float.
Register an overlap between player and coins. In collectCoin, call (or disableBody + setVisible for pooling).
Wire up input in create.
Drive movement in update, poll each frame, set velocity directly. Check for jump.
Tune feel, adjust gravity Y, jump velocity, run speed, body size until it feels right. Turn off debug when done.

Produce the Artifact.

Here is the complete platformer scene. Everything is wired up; read the comments, then fill in your own textures and tweak the numbers.

Generating Placeholder Textures Without Assets.

If you don't have image files handy, you can generate colored rectangles in code and skip the preload step entirely. This is great for prototyping:

With this in preload, the rest of the scene works exactly the same, no actual image files required.

Pitfalls.
The Player Falls Through Platforms.

Symptom: You added a collider, but the player falls straight through the ground.

Causes and fixes:
You added the collider before creating the sprites. Colliders must be added after both objects exist.
You used instead of. add.sprite creates no body, there's nothing for the physics engine to collide.
You created a platform in a static group but then changed its position afterward without calling. The engine's internal position cache is stale. Call after any position change to a static body.
Debug shows the bodies aren't overlapping, the ground image's position is wrong. Remember: places the center of the sprite at (400, 568). If the sprite is 40px tall, its top edge is at y = 548. Adjust accordingly.
The Player Can Jump While in the Air (Multi Jump Bug).

Symptom: Holding up or pressing it while airborne lets the player jump again.

Fix: Always gate the jump on body.blocked.down. Also use instead of cursor.up.isDown. isDown is true for every frame the key is held, so without JustDown the player would re jump immediately upon landing while still holding the key.
The Coin Callback Never Fires.

Symptom: You registered an overlap, the player walks through coins, nothing happens.

Common causes:
The callback context argument (the third this) is wrong or missing. Without it, this inside collectCoin is undefined, and if collectCoin references this.score, it throws silently and the callback appears to do nothing.
You destroyed the coin inside the callback, which is fine, but if you also check coin.active somewhere and it's already false before the overlap callback, the overlap won't fire. This matters if you run the overlap check on the same coin twice in one frame (rare but possible with very large bodies).
The coin's body is disabled. If you called earlier (e.g., from a previous collect), the body is gone and the overlap won't fire.
Scaling a Static Body Breaks Collision.

Symptom: You called on a platform to make it wider, but the physics body stayed the original size.

Fix: Static bodies do not automatically resize when you scale the sprite. You must call after scaling:

For dynamic bodies, setScale also doesn't auto resize the body, use explicitly.
World Gravity Pushes Coins Down.

Symptom: Coins you wanted to float in mid air fall to the ground.

Fix: After creating the coin, set. This disables the world gravity contribution for that specific body without affecting anything else. The coin stays exactly where you placed it.
The Player Sticks to Walls.

Symptom: When the player presses into a wall and jumps, they stick briefly or slide down too slowly.

Cause: The player's body is catching on the corner of a platform. The body is slightly wider than the visual, so the edge of the physics rectangle is touching the wall's physics rectangle.

Fix: Tune to make the player's body narrower than the sprite frame. Check with. Also ensure your platform sprites are placed precisely, a half pixel misalignment between adjacent platforms can create invisible ledges that catch the player.
body.blocked.down Is Always False.

Symptom: You check body.blocked.down for the ground check, but it's always false even when standing on the ground.

Fix: blocked.down is only populated after a collider is registered and collision has been resolved for the frame. If you check it in create or before the collider registration, it will always be false. This should only be checked in update, after the physics world has processed the frame.
Calling Inside the Overlap Callback Throws.

Symptom: You get an error like "Cannot read properties of null" after collecting a coin.

Cause: The overlap check might call your callback multiple times in the same frame if both objects' bodies are large enough to register multiple contact pairs. The second call receives an already destroyed coin.

Fix: Guard at the top of the callback:

Terms Used.

Arcade Physics, Phaser's fast, AABB based physics system. Opt in, activated via the physics config key.

AABB (Axis Aligned Bounding Box), A rectangle whose sides are always parallel to the X and Y axes. Used for collision detection in Arcade Physics. No rotation support.

Dynamic body, A physics body that moves. Gravity, velocity, forces, and collision resolution are applied to it each frame.

Static body, A physics body that is fixed in place. The physics engine uses it as an immovable surface but applies no forces to it. Cheaper than dynamic.

Velocity, A body property (pixels/second in X and Y) representing how fast and in which direction the body moves.

Acceleration, A per body force that accumulates into velocity each frame. Useful for smooth starts and stops.

Drag, A per body resistance that reduces velocity each frame. Simulates friction without real friction math.

Bounce, A coefficient (0, 1) controlling how much speed is retained after a collision. 0 = no bounce, 1 = perfect elastic.

Gravity (world), A constant downward force applied to all dynamic bodies each frame, set in the physics config.

body.allowGravity, A per body flag. Set to false to exempt a body from world gravity., Prevents a body from leaving the canvas rectangle.

body.blocked.down, True when the bottom of this body is resting against a surface resolved by the physics engine. The canonical ground check for platformers.

Collider, A physics relationship between two objects (or groups) that makes them solid to each other. Registered with.

Overlap, A physics relationship that detects shared space without physical blocking. Registered with. Fires a callback.

processCallback, Optional second gate function passed to collider/overlap. Return true to allow processing, false to skip.

StaticGroup, A container for static physics sprites. Created with. Ideal for terrain.

Group (physics), A container for dynamic physics sprites. Created with. Ideal for enemies, projectiles, collectibles.

refreshBody, Refreshes a static body's internal position cache after the sprite is scaled or moved. Required for collision to work correctly after changes.

/, Adjust the physics body's dimensions and position within the sprite frame, independently of the visual., Returns true only on the frame the key transitions from up to down. Use this instead of key.isDown for one shot actions like jumping.

Going Deeper.

The jump feel in this lesson is functional but simple: fixed jump height, no coyote time, no variable jump. These are the first things to add to make the game feel great:
Coyote time, allow the player to jump for a few frames after walking off a ledge. Track a lastOnGroundTime counter and compare it to or the scene's time object.
Variable jump height, reduce upward velocity when the jump key is released early, giving the player control over jump arc.
One way platforms, platforms the player can jump through from below. This requires a processCallback on the collider that checks the player's vertical position and velocity before allowing the collision.
Moving platforms, Arcade Physics static bodies can't natively move and carry the player. You'd either use a tweened dynamic body (with ) or step up to a Tiled tilemap (rung 7), which handles this more cleanly.

The next rung, Scenes, Scene Flow, and State Across Scenes, takes this single scene platformer and explodes it into a real game structure: a title screen, a gameplay scene, and a game over screen that all hand off to each other while sharing the score you built here.


Part 10. Scenes And Cross Scene State.

Scenes, Scene Flow, and State Across Scenes.
Break the single scene crutch: orchestrate Boot becomes Menu becomes Game becomes GameOver with score carried cleanly through the registry, and a HUD scene running in parallel.

Tier: Intermediate Lesson handle: Wire a Boot becomes Menu becomes Game becomes GameOver flow where score carries between scenes via the registry, and a HUD scene runs in parallel over the gameplay scene.

Intuition.

Picture a theater. The house has one stage, but a production team swaps sets between acts, the audience never sees the stagehands, only a clean transition from the dining room in Act I to the rooftop in Act II. One set runs at a time (usually), but the director can layer a scrim in front of the main backdrop while keeping both pieces of scenery live on stage simultaneously.

Phaser scenes work exactly like this. Your Phaser.Game instance is the theater. Each Scene class is a set, it has its own sprites, physics bodies, cameras, update loop, and input listeners. The SceneManager is the stage manager calling cues. You, the developer, decide which scenes are active, which are sleeping, which are paused, and which are running in parallel, all at runtime.

Before scenes, every Phaser game lived in one giant class. The menu, the gameplay, the pause screen, the game over screen all shared the same create and update. By the time you added a second enemy type it was chaos. Scenes give you natural, enforced walls between states of your game. Cross those walls deliberately and explicitly, or the chaos comes back.

The secondary trap is state. Once you have four scenes, where does the player's score live? If GameScene owns a this.score property, GameOverScene can't read it. If you reach for, you've created a global, fragile, invisible, and untestable. Phaser ships a purpose built answer: the registry, a shared key value store that any scene can read or write, and that fires change events automatically. That's the tool you'll use today.

What's Actually Happening.

The Scene Class and Its Lifecycle.

Every scene is a class that extends Phaser.Scene. Phaser calls five lifecycle methods on it in order, runs first, before assets load. The optional data argument is whatever object was passed to or. Use it to receive configuration from another scene.
preload, the loader runs here. Phaser suspends the update loop until all queued assets resolve.
create, assets are ready; build the scene graph here., called every rendered frame while the scene is active.
shutdown, fires when the scene stops. Clean up timers, listeners, and anything not automatically destroyed.

There is also destroy, which fires when the scene is removed from the game entirely (rare, usually you just stop/start, not remove).

The key insight: shutdown is called every time a scene stops. If you restart a scene via, shutdown fires, then run again fresh. This means in create resets every restart, which is what you want for a new game, but not for score you're trying to preserve. Hence: the registry.

The SceneManager.

this.scene inside any scene class is a ScenePlugin, a thin facade over the global SceneManager. Its most useful methods:

A scene is always in exactly one of these states, paused keeps it rendering, sleeping stops rendering too, which is the distinction Pitfall 6 turns on.

Parallel Scenes and the HUD Pattern.

When you call from inside GameScene, both scenes run simultaneously. They each have their own update call each frame. HUDScene draws on top of GameScene by default (launched scenes land at the top of the display stack).

This is the canonical way to build a HUD: a separate scene with its own fixed camera that never scrolls, showing score, health, and minimap, while the main GameScene scrolls freely underneath. The two scenes communicate via the registry or events, never by reaching directly into each other's properties.

Passing Data at Scene Start.

The simplest, most explicit way to hand data to the next scene is via the data argument:

This is fine for one way, at transition transfers. It does not survive scene restarts, and you have to thread the data through every transition manually. For anything that needs to persist across multiple scenes or survive a restart, the registry is cleaner.

The Registry.

this.registry is available on every scene and points to the same Phaser.Data.DataManager instance hanging off the Game object. It is a simple key value store:

The event name pattern fires whenever that specific key changes. You can also listen to changedata for all changes, but prefer the specific key form to avoid cross talk.

Because the registry lives on this.game.registry, it survives scene transitions completely. BootScene sets initial values, GameScene increments them, HUDScene reacts to changes, and GameOverScene reads the final tally, all without a single global variable.

Scene to Scene Events via the Event Emitter.

Sometimes you want to signal something richer than a data change. GameScene might want to tell HUDScene "player just picked up a shield power up, flash the icon." The registry event would technically work, but a dedicated event is cleaner:

The this context argument at the end of on matters: Phaser uses it to auto clean listeners when the scene shuts down if you registered them with or use the scene's own system. When listening to another scene's events from a third scene, clean up manually in shutdown:

Alternatively, emit on this.game.events, the global game event bus, and listen there from any scene without needing a scene reference. Use this sparingly; it's a global pub/sub, which can get messy.

The Workflow (Copy This).
Plan your scene graph first. Write down the scenes and their transitions as a state machine before writing code. For today's artifact.
Register all scenes in the game config. Order matters for the initial active scene, put Boot first. All other scenes are dormant until launched.
Write BootScene. It should: set default registry values, optionally preload a progress bar asset, then immediately. No game objects, no user interaction.
Write MenuScene. Display a title and a "Play" button. On click.
Write GameScene. In create: launch HUDScene in parallel. In your score logic: rather than a local variable. On game over condition: stop HUDScene, then.
Write HUDScene. In create: create score text. Listen to on this.registry. In shutdown: clean up any listeners you added to external emitters.
Write GameOverScene. In create: read and display it. Provide restart and menu buttons.
Test each transition individually before wiring them together. Use directly from the browser console  to skip the menu during iteration.
Verify shutdown fires cleanly. Add to every scene's shutdown during development. If a scene never shuts down when expected, you have a dangling parallel launch.

Produce the Artifact.

Below is the complete wiring. Each class is shown in its own file; combine into one file for a quick prototype, split for anything you'll maintain.

main.js, Game Config.

The scene array determines registration order. The first entry auto starts; all others sleep until called.

Why a BootScene at all? Two reasons. First, it gives you a guaranteed initialization point for registry values before any game logic runs. Second, it's a natural place to preload a progress bar graphic used by a preloader (covered in L08). Without Boot, MenuScene has to both set defaults and show UI, mixing two responsibilities.

Resetting score here, before GameScene starts, is a deliberate choice. It means "a new game began." If the player returns to the menu from GameOver and plays again, the slate is clean.

The shutdown cleanup here is mandatory, not optional. The registry lives on the Game object, it outlives any individual scene. If HUDScene shuts down but its listener stays registered, the next time score changes (in a future game round), the handler fires and tries to call on a destroyed object. The result is a silent error or, worse, a crash after the second playthrough. Always mirror every on with an off in shutdown.

Notice that GameOverScene reads from the registry in create, not in init. Either works. create is fine because the score was already written by GameScene before the transition. init would also work and is marginally more explicit, use it when you want to be unambiguous about "I am receiving state at transition time.".

Passing Data Directly vs. the Registry: When to Use Each.

The registry is not a database. It is a small in memory store. Don't stuff large arrays or complex object graphs into it. For heavy shared state (a full level definition, a player's equipment inventory), put the data in a plain JavaScript module that all scenes import, the registry then holds a reference or a simple scalar derived from that data.

Pitfalls.

Pitfall 1: Launching HUDScene twice

If the player finishes a game, hits "Play Again," and GameScene relaunches, its create runs again, and if it blindly calls, you launch a second instance of HUDScene on top of the first, doubling your listeners and your score display.

Fix:

Or stop HUDScene before starting GameScene from GameOver, so GameScene always starts fresh with no HUDScene running.

Pitfall 2: Forgetting to remove registry listeners in shutdown

Already shown above, but it bears repeating. The pattern:

If you use anonymous arrow functions in on, you cannot pass the same reference to off. Always assign handlers to or use named methods so they're removable.

Pitfall 3: Reading scene references after the scene stopped

returns null if the scene is not registered, or returns the scene object even if it's stopped (Phaser keeps the class instance). Accessing properties on a stopped scene is usually safe but confusing. If you need live communication, use the registry or events. If you need a one time read after transition, use.

Pitfall 4: Using when you mean

shuts down the current scene and starts the target. If you call it from GameScene intending to add a HUD overlay, you'll shut down GameScene, no more gameplay. starts the target without touching the caller.

Rule of thumb:
Sequential flow (menu becomes game becomes gameover):
Parallel overlay (game + HUD, game + pause menu):

Pitfall 5: Storing per run state in the registry across runs

If you store the player's current wave number in the registry in GameScene and don't reset it when a new game starts, the second run starts on wave 7. Reset all per run registry values at the point a new game begins, either in MenuScene's play button handler or in GameScene's init.

This is safe because init runs before create on every start, including restarts. Only cross run data (high score, total games played, unlocked characters) should persist without resetting.

Pitfall 6: vs.

Pause freezes the update loop but keeps the scene rendering. Sleep freezes the update loop AND stops rendering. For a pause menu overlay, you want to sleep the GameScene (hide it and stop updating) while the PauseScene runs on top, or more precisely, you want to pause GameScene (keep it rendering for the background effect) and launch PauseScene. Choosing wrong means your game is either invisible during pause or still running in the background.

Practical rule:
Pause: scene should stay visible but frozen (pause menu over transparent overlay).
Sleep: scene should disappear entirely and stop costing CPU (unused scenes in a multi level game).

Pitfall 7: Input leaking between scenes

Phaser's input system is per scene. When a scene sleeps or pauses, its input listeners are inactive. But if you've manually registered keyboard callbacks with and the scene is only paused (not stopped), those handlers may still fire depending on the Phaser version and configuration. Prefer createCursorKeys and per frame polling in update, these automatically stop when update stops being called.

Terms Used.

Scene, A Phaser.Scene subclass that encapsulates a self contained portion of game state (a menu, a gameplay level, a HUD). Each has its own display list, physics world, input listeners, and update loop.

SceneManager, The global manager (accessible as this.scene inside a scene via the ScenePlugin) that controls which scenes are active, sleeping, paused, or stopped, and handles transitions between them.

ScenePlugin, The per scene facade over the SceneManager. When you call, you're calling a method on the ScenePlugin.

Scene lifecycle, The ordered sequence of methods Phaser calls on a scene., First lifecycle method; receives the data argument passed to or. Use it to accept transition parameters.

shutdown, Called every time a scene stops. The counterpart to create for cleanup.

Parallel scenes, Two or more scenes running simultaneously. Each gets its own update call per frame. Created via., Stop the current scene; start the named scene. Sequential navigation., Start the named scene without stopping the current one. Parallel operation., Pause updates and hide rendering for a scene. Cheaper than pause when the scene doesn't need to stay visible., Freeze updates but keep rendering. Use for gameplay paused with visible background.

Registry, this.registry, a Phaser.Data.DataManager on the Game object. Shared key value store accessible from all scenes. Fires events on changes., Convenience method to add amount to a numeric registry value atomically.

event, An event fired on this.registry.events whenever the named key changes. The handler signature is.

Scene event emitter, this.events, a Phaser.Events.EventEmitter on each scene. Used for intra or inter scene custom event signaling. Distinct from the registry events., Returns the scene instance for the given key. Use to read properties or attach event listeners across scenes. Handle the null/stopped case.

Going Deeper.

With scene flow mastered, the natural next question is: what lives inside a scene world beyond flat sprites and rectangles? The answer is tilemaps, grid based worlds built in an external editor (Tiled) and loaded into Phaser as layered, collidable terrain. Tilemaps also carry spawn point data, so your scenes can read level layout from data rather than hardcoding positions. Alongside tilemaps comes the camera system, bounding, following, and panning, and the audio layer, including the browser's autoplay gesture requirement. All of that is L07.

Before moving on, wire the full Boot becomes Menu becomes Game becomes GameOver loop yourself without looking at the code above. Get the score displaying in the HUD and updating live. Then add a "High Score" that persists across game rounds via the registry. That's the real test of whether the registry and shutdown cleanup clicked.

Study next: The Phaser ScenePlugin API docs (search "ScenePlugin" in the official Phaser docs), particularly the full list of scene states and the isActive, isSleeping, isPaused guard methods. These become essential once you have more than four scenes in a real game.


Part 11. Tilemaps Cameras Audio.

Tilemaps, Cameras, and Audio.
Real worlds, real sound: Build a level from a Tiled map, follow the player with a bounded camera, and play music plus sound effects while handling the browser's audio gate.

Tier: Advanced Lesson handle: Load a Tiled map with a collision layer, spawn the player from an object layer, make the camera follow the player within map bounds, and play looping music plus a collision/jump sound effect.

Intuition.

Up through Lesson 6 your game worlds were either empty canvases or hand placed sprites. That works for a menu or a minigame, but the moment you want a real level, platforms, walls, open sky, hidden passages, you hit a wall. Placing every tile by hand in JavaScript is like laying a floor by writing the position of each individual tile in a spreadsheet. It is technically possible and completely impractical.

The answer is a tilemap: a grid of integers where each number is an index into a tileset image. You author the layout in a dedicated editor (Tiled), export a JSON file, and Phaser reconstitutes the grid into a rendered layer at runtime. The JSON is data; the art is a texture atlas of uniform squares. Together they are compact, fast, and endlessly reusable.

Think of it like this: a tilemap is a city blueprint. The blueprint is a tiny file of instructions. The tileset is the single photograph of every building type. Phaser is the construction crew that reads the blueprint and builds the city from copies of those buildings, cheaply, every frame.

Cameras work the same way your eye works: there is the world, and there is what you can currently see. When you walk forward, the world does not move, your view does. Phaser's camera is that view. You attach it to the player and the camera tracks them, framing only the slice of the map that fits on screen. You set bounds so the camera does not scroll off the edge of the map into empty space.

Audio is conceptually simple, load a file, play it, but browsers have one hard rule: sound cannot play until the user has interacted with the page. This is not a Phaser quirk. It is a platform constraint. Phaser wraps it cleanly, but you must understand it to avoid the silence bug that bites every first time Phaser developer.

What's Actually Happening.

Tilemaps under the hood.

Phaser's tilemap system has three distinct layers of concepts that beginners collapse into one:
The Tilemap object, the parsed representation of your JSON file. It knows the grid dimensions, tile size, layer names, object layers, and properties. It is purely data; it renders nothing.
A Tileset, the association between a name (matching one referenced in your JSON) and a loaded texture key. You call to wire them together.
A TilemapLayer (formerly StaticTilemapLayer / DynamicTilemapLayer, the nomenclature merged in Phaser 3.50+), an actual game object you add to the scene's display list. It reads the map data and the tileset, and draws the grid to a WebGL render texture. This is what the display list and physics engine interact with.

When you call Phaser rasterizes the layer into a batch of tile quads. It is very fast because all tiles in one layer share a single draw call.

Collision by tile property is the recommended approach: in Tiled you set a boolean custom property on specific tile types (or whole tile index ranges). When you call, Phaser walks the layer and marks each tile whose collides property is truthy as a physics obstacle. The alternative, setCollisionByExclusion, marks everything except a list of indices, which is useful if most tiles should block.

Object layers.

Tiled supports placing named objects anywhere on the map, points, rectangles, and polygons with arbitrary custom properties. When you load the map JSON, these become accessible as plain JavaScript objects via. Each object has x, y, width, height, name, type, and a properties array. You convert them into sprites or other game objects yourself. This is how you place player spawn points, enemy waypoints, item pickups, and trigger zones in data rather than code.

A single point object exported from Tiled, before you touch it, looks like this:

Camera system.

Phaser maintains a CameraManager at this.cameras. The default camera, this.cameras.main, covers the full canvas. Key behaviors, the camera moves so the target stays centered. roundPixels snaps to integer positions to prevent sub pixel shimmer on pixel art games. lerpX/lerpY are values between 0 and 1: 1 = instant snap, 0.1 = smooth lag. Smooth lag makes the camera feel like it has weight., clamps the camera viewport to a rectangle. You pass the map's pixel width and height so the camera never shows beyond the map edge., the player can move within a central rectangle without the camera moving. The camera only scrolls once the player pushes past the deadzone boundary. This is how most classic platformers feel., scales the viewport. Values above 1 zoom in; below 1 zoom out.
Effects, are built in tweened effects useful for hits, transitions, and death sequences.

Multiple cameras (split screen, minimaps) are added via. Each camera independently follows, bounds, and renders, but they share the same scene world.

Sound manager.

this.sound is the scene's access point to Phaser's SoundManager. Each sound you load in preload becomes a BaseSound (WebAudio or HTML5Audio depending on browser support). Key API surface, creates a sound object. Config can include.
/ /, self explanatory., fire and forget shorthand that creates and plays in one call. Good for one shot effects.
Audio sprites (this.load.audioSprite) let you pack many short sounds into one file with a JSON timing manifest, reducing HTTP requests. The manifest names each cue and gives its start/end offset in seconds within the shared file:

The browser unlock requirement is the most important thing to understand. Modern browsers block audio autoplay until the user interacts with the page (a click, keypress, or touch). Phaser detects this state and queues any sound played before unlock. When the user first interacts, Phaser's SoundManager resumes the AudioContext and flushes the queue. For background music you typically want to explicitly wait for the first input rather than fire and forget, or listen for to know the context is live. The simplest pattern is to start music in a pointerdown callback on your first scene, or to use Phaser's built in unlock mechanism and accept that on some browsers the first bar of music may be skipped silently.

The Workflow (copy this).

Prerequisites.
Tiled (free, open source) installed. Create a new map with at least two tile layers: one named Ground (collidable tiles) and one named Decoration (non collidable). Add one object layer named Objects. Place a Point object named PlayerSpawn on it.
Export the map as Tiled JSON (not TMX). Save as.
A tileset PNG saved alongside it. The tileset name in Tiled must match what you pass to addTilesetImage.
In Tiled's tile editor, set a custom boolean property on all solid tile types.
Two audio files: (or.ogg for broader support) and.
A player spritesheet from earlier lessons, or a simple rectangle for prototyping.

Step 1, Preload everything in the Preloader scene (or Boot).

Always provide at least two audio formats. MP3 is universally supported today, but OGG offers better quality at smaller sizes and is the right fallback for completeness.

Step 2, Create the map and layers.

Step 3, Spawn the player from the object layer.

Step 4, Add physics collider between player and ground.

This is the same collider call from Lesson 5. The TilemapLayer is a valid physics body target, Phaser handles the tile body matching internally.

Step 5, Set up the camera.

Step 6, Wire up audio.

Step 7, Trigger sounds from gameplay events.

Step 8, Camera effects for feedback.

Produce the Artifact.

Below is a complete, runnable GameScene that ties every piece together. It assumes your preloader has already run and a BootScene becomes PreloadScene becomes GameScene flow is in place (see Lesson 6).

This is the minimal viable game world. Every concept introduced above is present and doing real work. From here you extend by adding more object types from the object layer, more audio events, and more camera effects.

Pitfalls.
Tileset name mismatch, "Cannot read properties of undefined".

Symptom: The layer renders blank or Phaser throws on createLayer.

Cause: The first argument to must exactly match the tileset name as it appears in your Tiled JSON's field. Open your exported JSON and check the string verbatim, capitalization matters.

Fix: Copy paste the name from the JSON file. Never type it from memory.
Tiles collide but the player falls through.

Symptom: Physics collider is registered but the player sinks into the ground.

Cause A: You forgot or. Without this call, the layer has no physics bodies even if you add a collider.

Cause B: The tiles do not have the collides property set in Tiled, you set it in your head but not in the editor.

Fix: In Tiled, open the Tileset Editor, select the solid tiles, and verify the collides property appears in the Properties panel. Then export fresh JSON and reload.
Camera shows black bars at map edges.

Symptom: The camera scrolls past the map and reveals empty canvas.

Cause: camera.setBounds was not called, or the bounds dimensions do not match the map.

Fix:

Use map.widthInPixels and map.heightInPixels (Phaser computed values) rather than manually multiplying tile count by tile size.
Music never plays (silent).

Symptom: No audio error, no exception, but music is silent.

Cause: The browser blocked autoplay and the unlocked event was never handled.

Fix: Use the pattern from Step 6, check this.sound.locked and defer play to the unlocked event. Alternatively, start music in a user gesture handler:
Jump sound plays multiple times per jump.

Symptom: A single spacebar tap triggers three or four overlapping sound instances.

Cause: update runs 60 times per second. If your jump condition fires while the key is held down across multiple frames before onGround becomes false, the sound plays multiple times.

Fix: Use for one shot actions:
Decoration layer renders behind the player.

Symptom: The player walks through a bush sprite on the Decoration layer and the bush is invisible behind them.

Cause: Display list order. Layers added before the player's add.sprite call are behind it.

Fix: Create the player first, then create the decoration layer, or call (higher than the player's default depth of 0) after creating the player sprite.
Object layer objects have wrong coordinates.

Symptom: Player spawns at map origin (0,0) or at a wildly wrong position.

Cause A: Tiled's coordinate origin for point objects is the top left of the map, but some configurations export with an offset. Verify by checking spawnPoint.x and spawnPoint.y in the console.

Cause B: The Tiled map uses a pixel origin that includes a margin or offset tile. Most maps start at (0, 0), so this is rare but possible.

Fix: and inspect the raw values before using them.
Lerp value makes the camera feel laggy or jittery.

Symptom: Camera either snaps instantly (lerpX/lerpY = 1) or trails so far behind the player feels disconnected (values close to 0).

Rule of thumb: Start with to for a platformer. Fast paced action games go toward. Puzzle or slow exploration games go toward. Tweak in small increments.

Terms Used.

Tilemap, A data structure mapping a 2D grid of integer indices to tile images. In Phaser, parsed from a Tiled JSON export via this.make.tilemap.

Tileset, The image (and optional data) that backs a tilemap. Each tile index points to a sub rectangle of the tileset image.

TilemapLayer, A renderable Phaser game object that draws one layer from a tilemap. It can have a physics body representing its collidable tiles.

Object Layer, A Tiled layer type for placing named freeform objects (points, rectangles, polygons) with custom properties. Phaser exposes these as plain JavaScript objects via.

setCollisionByProperty, A TilemapLayer method that marks tiles matching given custom property values as physics obstacles. The most explicit and maintainable collision setup approach.

setCollisionByExclusion, Marks all tiles as collidable except a specified list of indices. Useful when nearly all tiles in a layer should block.

Camera, Phaser's view into the game world. The default camera is this.cameras.main. Multiple cameras can coexist for split screen or minimap effects.

startFollow, Attaches the camera to a target game object so it moves to keep the target visible.

setBounds, Constrains camera scrolling to a rectangle, preventing it from showing beyond the defined area.

setDeadzone, Defines a central rectangle within the camera viewport; the camera only scrolls when the follow target leaves this rectangle.

Lerp (linear interpolation), In camera follow, a value (0, 1) controlling how fast the camera moves toward the target each frame. Lower values produce smoother, more cinematic follow; higher values are snappier.

Camera Effects, Built in camera animations: shake, flash, fade, pan, and zoomTo. All are tweened and take duration/callback arguments.

SoundManager, Phaser's this.sound system managing all audio instances. Abstracts WebAudio API vs HTML5Audio fallback.

Audio unlock, The browser enforced requirement that audio can only start after a user gesture. Phaser detects the locked state via this.sound.locked and emits unlocked when the AudioContext resumes.

Audio Sprite, A single audio file containing multiple named cues defined by a timing JSON manifest. Reduces HTTP requests for many short sounds.

loop, A sound config property  that causes the sound to restart automatically when it ends.

Going Deeper.

Tiled features you have not touched yet: Multiple tilesets in one map, animated tiles (Tiled can define per tile frame animations that Phaser 3 supports natively), hexagonal and isometric map types, and Tiled's template objects for placing reusable prefab objects.

Camera depth and ignore lists: A camera can be told to ignore specific game objects via. This is how you build a UI layer that stays fixed on screen while the world scrolls, the HUD game objects are ignored by the main camera and rendered exclusively by a second, fixed camera.

Spatial audio: Phaser's setPosition / setPan / setRate on a sound instance gives you basic spatial cues. For full 3D positional audio you would reach into the WebAudio API directly, or use a wrapper library.

The unlocked event and mobile: On mobile browsers especially, audio unlock is not guaranteed on the first touch if the touch triggered a scene transition. Test unlock behavior on real devices, not just desktop Chrome.

Next rung, Lesson 8 (Asset Pipeline and Game State Architecture): Now that your game world is real, your asset list grows fast. Lesson 8 shows you how to build a grown up preloader with a progress bar, organize assets by scene, and draw clean ownership boundaries between entity state, scene state, and global state, so the game stops being a pile of loose variables and becomes a system you can reason about.


Part 12. Asset Loading And State Architecture.

Asset Pipeline and Game State Architecture.
Own your load order and your state: A preloader scene with real progress feedback, entity classes that carry their own data, and a single source of truth that survives scene transitions.

Tier: Advanced Lesson handle: Refactor the game into a Preloader scene with a real loading bar that loads all assets up front, plus player/enemy classes extending Phaser sprites, and a save/load of progress to localStorage.

Intuition.

Imagine a restaurant kitchen. When you just started cooking for yourself, you grabbed ingredients mid recipe: you paused, ran to the fridge, found the butter, came back, realized you also needed eggs, ran again. It worked, but it was chaotic and it made timing unpredictable.

A professional kitchen does it differently. There is a prep window, mise en place, where everything gets washed, chopped, measured, and laid out before any cooking begins. Once service starts, the cook never leaves the line. Every ingredient is exactly where it should be, and the meal comes out with the timing and quality a diner expects.

A grown up Phaser game runs on the same principle.

The Preloader scene is your mise en place. It runs once before any gameplay scene loads. It fetches every image, spritesheet, atlas, audio file, and JSON your game will ever need, and it tells the player what it is doing with a progress bar. Once the preloader scene finishes, your gameplay scenes never touch the network. They reach into the texture cache and find everything already waiting.

Beyond the asset pipeline, this lesson attacks a second problem: your game's state is probably a pile of loose variables scattered across scenes. When the player dies and you restart, you are not sure which variables got reset and which ones are stale. When you want to save progress, you do not know what to serialize. That is the state ownership problem.

The fix is to draw three concentric circles:
Entity state lives on the entity (the Player class, the Enemy class). The player's health belongs to the player object, not to the scene.
Scene state lives in the scene that owns it and dies when that scene shuts down.
Global state lives in the Phaser registry, a key/value store shared by all scenes, and persists as long as the Game object lives.

When you make state ownership explicit, saving and restoring progress becomes almost mechanical: serialize the registry, write it to localStorage, read it back on boot.

What's Actually Happening.

The Loader Plugin.

Every Phaser scene has a this.load property, an instance of the Loader.LoaderPlugin. When you call, you are not fetching the file yet; you are queueing a load task. The actual HTTP requests fire when the scene's preload method returns (or when you call manually).

The Loader emits events you can listen to:

These events are the hook for your progress bar. You set up the bar in preload, listen on this.load, and update the bar's width in the progress callback.

Asset Packs.

Instead of listing every file with individual this.load.image / this.load.audio calls, you can describe your entire asset manifest in a JSON file called an asset pack and load it with a single call:

The pack JSON is an object keyed by scene key (or ), and each entry describes a file type and its parameters. Phaser reads the pack, queues every listed file, and loads them all in one pass. This separates your asset manifest from your code, a designer can add a spritesheet without touching a JavaScript file.

Texture Atlases in Production.

In L04 you learned about spritesheets (uniform grid slicing). For production you want a texture atlas: a single large image (atlas.png) accompanied by a JSON descriptor (atlas.json) that gives every frame an arbitrary name and rectangle. You generate these offline with tools like TexturePacker or the free FreeTexturePacker. The benefits are significant:
One draw call for all sprites on the atlas (GPU batching).
No wasted transparent pixels between frames.
Artists can add and remove sprites without changing code, just regenerate the atlas.

You load an atlas with:

After loading, you reference frames by name.

Entity Classes: Extending Phaser.GameObjects.Sprite.

Phaser's Sprite class is just a JavaScript class. You can extend it. When you do, the entity carries its own state, its own update logic, and its own event handling. The scene does not need to know that the player has 100 HP, it just calls and trusts the player to manage itself.

Two critical calls in the constructor, registers the object with the display list so Phaser draws it., attaches an Arcade physics body.

Without scene.add.existing, your sprite is an orphaned JavaScript object: it exists in memory but Phaser never draws or updates it.

The Phaser Registry: Global State Without Global Variables.

this.game.registry (also reachable as this.registry from inside any scene, because the scene delegates to the game's registry) is a DataManager, a pub/sub key/value store. You set values with and read them with. Crucially, when you call set, the registry emits a event that any scene can listen to.

This is the single source of truth for global game state. Scene A can increment coins; Scene B (a HUD overlay running simultaneously) can listen for and update the counter display automatically, without Scene A knowing anything about the HUD.

Save and Load via localStorage.

The browser's localStorage is synchronous and stores strings. For a game save, you serialize the registry's relevant keys to JSON, write the string, and read it back on boot.

Call loadGame in your Boot or Preloader scene before launching gameplay. Call saveGame on level complete, on quit, or on meaningful checkpoints. Avoid saving every frame, localStorage writes are synchronous and block the main thread.

Events as the Decoupling Layer.

A recurring temptation is to pass scene references around so objects can call each other's methods directly. Resist it. When Player calls, the Player is now tightly coupled to the HUD's implementation. If you rename a method or restructure the HUD scene, the Player breaks.

Instead, emit events. Phaser gives you three buses to choose from:

The pattern: entities emit narrow events about themselves. The scene (or the HUD scene) listens and decides what to do. The entity never references the HUD, and the HUD never references the entity's internals.

The Workflow (Copy This).

Goal: Refactor a messy single scene game into a clean multi scene architecture with a Preloader, entity classes, global state, and save/load.
Audit your assets. List every image, audio file, spritesheet, and atlas your game uses. You are going to move all of these loads into one place.
Create a Boot scene. This is a one frame scene that does nothing but load your asset pack JSON (which is tiny) and launch the Preloader. It also calls to restore any saved state before gameplay begins.
Create a Preloader scene. In preload, draw a background, draw an empty progress bar outline, and wire up the progress event to fill the bar. Then call to queue all your assets. In create, start the first gameplay scene.
Move all calls out of gameplay scenes. Gameplay scenes must never load assets. If you see this.load in a scene that is not the Preloader, move it.
Create entity classes. For each major game object (Player, Enemy, Coin, Door), create a class that extends Phaser.GameObjects.Sprite (or Phaser.Physics.Arcade.Sprite, see below). Move state fields (hp, speed, score) and per frame logic into the class.
Establish the registry contract. Write down (in a comment or a constants file) every key your registry will hold and its default value. Initialize them all in the Boot scene before any gameplay scene launches.
Replace scene to scene state passing with registry reads. If Scene A passes data to Scene B via, decide whether coins is truly global. If it is, it belongs in the registry. The init data pattern is still valid for ephemeral, scene specific parameters.
Add save/load. In Boot, call loadGame. On level complete (or wherever makes sense), call saveGame. Test by reloading the browser and confirming state persists.
Wire HUD to the registry. If you have a HUD overlay scene running in parallel with gameplay, have it listen on this.registry.events for, etc. It updates its text objects in those callbacks, decoupled from anything else.

Produce the Artifact.

Below is the full skeleton. Fill in the TODO sections with your game's real assets and logic.

(example structure).
Providing both and for audio is the standard cross browser fallback, Phaser picks the first format the browser can play.

Note that Enemy overrides preUpdate (not update). For classes extending Phaser physics sprites, preUpdate is the correct hook, Phaser calls preUpdate on every game object in the display list each frame, whereas update is only called if you manually call it or if the scene's update loop is wired to do so. Using preUpdate makes the Enemy self updating without needing the scene to call explicitly.

(the gameplay scene, cleaned up).

(decoupled via registry events).

Pitfalls.

Pitfall 1: Loading assets in gameplay scenes.

Symptom: You call inside. It works in development, but on a slow connection the player sees a blank screen mid game while textures load.

Fix: Every call belongs in the Preloader (or Boot for the pack manifest itself). If an asset is used by a scene, it must be loaded before that scene launches.

Pitfall 2: Forgetting in entity constructors.

Symptom: You and nothing appears. No errors.

Fix: The entity's constructor must call. Without it, Phaser never puts the object on the display list and never draws it. Same for physics: attaches the Arcade body.

Pitfall 3: Calling update instead of preUpdate on physics sprites.

Symptom: An Enemy class overrides update, but its patrol logic never runs unless the scene manually calls each frame.

Fix: For classes extending Phaser.Physics.Arcade.Sprite (or any GameObject), override and call first. Phaser calls preUpdate on every display list object automatically.

Pitfall 4: Stacking registry event listeners across scene restarts.

Symptom: Every time the HUD scene restarts, another listener is added for. The coin display updates multiple times per change (or crashes with runaway updates).

Fix: Implement shutdown in scenes that attach registry listeners, and call for each listener. Phaser calls shutdown automatically when a scene stops. Alternatively, use for one shot listeners.

Pitfall 5: Saving every frame.

Symptom: You call inside update. The game stutters, especially on mobile.

Fix: Save only on meaningful events: level complete, checkpoint reached, explicit "save and quit". localStorage.setItem is synchronous and blocks the JS thread.

Pitfall 6: Trusting localStorage blindly.

Symptom: The game crashes on load because a corrupt or old save file has unexpected keys, or because the user is in a private browsing window where localStorage throws.

Fix: Always wrap localStorage calls in try/catch. Always use the nullish coalescing operator  when reading save data. Version your save key (mygame save v1) so you can invalidate old saves by bumping the version.

Pitfall 7: Using addPack with inline data vs load.pack with a URL.

Symptom: Confusion between (loads a JSON file from the server) and (accepts an already parsed object directly).

Fix: In this lesson's Boot + Preloader pattern, Boot loads the pack manifest as raw JSON (this.load.json), and Preloader retrieves the parsed object from and passes it to. If you skip the Boot step and just want the Preloader to load the manifest itself, use directly in preload, Phaser handles the two step internally.

Pitfall 8: Tight coupling via scene references.

Symptom: Your Player class holds a reference to the GameScene and calls. Refactoring the HUD breaks the Player.

Fix: Use events. Emit on the entity, listen on the scene or the registry. The entity should never know that a HUD exists.

Terms Used.

Loader Plugin (this.load)
The per scene object that manages asset queuing and HTTP fetching. It queues files during preload and starts fetching when preload returns.

Asset Pack
A JSON file that describes a collection of assets by type, key, and URL. Loaded with or. Separates the asset manifest from JavaScript code.

Texture Atlas
A single large image containing many sprite frames, paired with a JSON descriptor giving each frame a name and rectangle. More efficient than individual images or uniform spritesheets because it minimizes draw calls and wastes no pixel space.

progress event
Fired by the Loader Plugin after each file finishes loading. Carries a value float from 0 to 1. The primary hook for progress bars.

fileprogress event
Fired after each individual file completes, carrying the file object (including its key). Useful for displaying the name of the file currently loading.

complete event
Fired once when the Loader has finished all queued files. Use this to transition to the next scene or trigger any post load logic.

Registers a manually constructed game object with the scene's display list so Phaser draws it each frame. Required when you instantiate a game object with new rather than.

Attaches an Arcade physics body to a game object that was constructed with new. Equivalent to what does automatically.

The per frame hook on GameObject subclasses. Called automatically by Phaser for every object on the display list. The correct place to put self updating logic in entity classes (as opposed to update, which Phaser does not call automatically).

Phaser Registry (this.game.registry)
A DataManager, a shared key/value store accessible from any scene via this.registry. Emits events when values change. The intended home for global game state.

Convenience method on the registry (and any DataManager) that adds amount to the current numeric value of key. Equivalent to.

event
Emitted by a DataManager (including the registry) whenever a specific key's value changes. Listeners receive. Used to decouple systems that react to state changes.

Entity state
State that belongs to and is managed by a specific game object (Player's HP, Enemy's patrol direction). Owned by the entity class.

Scene state
Transient state that lives for the duration of one scene's run, input objects, physics groups, tilemap layers. Destroyed when the scene shuts down.

Global state
State that persists across scene transitions and is relevant to more than one scene. Stored in the registry.

localStorage
A browser API providing synchronous, string only key/value storage that persists across browser sessions. Used for game saves. Always wrap in try/catch; always version your save keys.

shutdown lifecycle method
Called by Phaser when a scene stops (via stop, sleep, or being replaced by start). The correct place to remove event listeners and clean up resources created in create.

Going Deeper.

Validate and migrate save files. Real games ship multiple versions. Add a version field to the save JSON and write a migration function that upgrades old saves to the current schema. Without this, a player who saved on v1 and returns after v2 ships may get corrupted state.

Asset pack tooling. Investigate TexturePacker (paid, industry standard) and FreeTexturePacker (free, open source) for generating atlases. Understand how to set max texture size for your target devices and how to export the Phaser 3 / JSON Hash format.

Group and factory patterns. For many enemies, instead of managing a raw physics group, write an EnemyFactory that reads spawn data from the tilemap object layer and constructs the right enemy subclass for each spawn type. This keeps the scene thin and the entity classes cohesive.

Typed state with a GameState class. Large games benefit from replacing raw registry key strings with a typed wrapper, a plain JavaScript class with explicit getters and setters that call through to the registry. You get autocomplete, you eliminate magic strings, and you have one place to add validation or side effects when state changes.

The Phaser Data Plugin vs the Registry. Each game object also has this.data, a per object DataManager. It is useful for per instance state you want to be observable (e.g., an enemy's patrol distance), but do not confuse it with the game wide registry. Prefer entity class fields for entity state; use this.data only when you need the event emission behavior on per object fields.

Bridge to L09. In the next lesson you will meet Matter.js, Phaser's second physics engine, and tackle performance engineering. The entity class pattern you learned here pays off immediately: when you switch a physics body from Arcade to Matter, the change is localized to the entity constructor. The scene and the HUD never know. You will also learn object pooling, and pools are cleanest when each pooled object is a self contained entity class that knows how to reset its own state.


Part 13. Matter Physics And Performance.

Matter Physics and Performance Engineering.
Two engines, one frame budget: Know when to reach for Matter's realism, then keep the frame rate honest with pooling, batching, and a profiler.

Tier: Expert Lesson handle: Add a Matter physics mini level (stacked/rotating bodies or a constraint based mechanic), then pool bullets/enemies and confirm via the profiler that frame time stays stable under load.

Intuition.

Imagine you are building a warehouse. Arcade Physics is a forklift: fast, predictable, axis aligned, built to move rectangular pallets from A to B all day long. It cannot spin freely, it does not know about odd shaped cargo, and it does not simulate cables or springs. For ninety percent of 2D games, that forklift is exactly what you want.

Matter.js is a crane: it can rotate freely, it can handle almost any polygon, it can suspend bodies from each other with constraints, and it does all of this with convincing real world momentum. But cranes are slower to set up, more expensive to run, and overkill when all you needed was to move a pallet.

The first half of this lesson is about learning when to rent the crane, and then operating it correctly inside Phaser. The second half is about keeping the warehouse floor uncluttered, object pools, draw call batching, camera culling, and reading a profiler, so that neither physics engine bogs the frame down.

By the end you will have a small playable level: bodies that topple, a constraint based swinging platform, pooled projectiles, and a frame time graph that stays flat under load.

What's actually happening.

The two physics pipelines side by side.

Phaser ships two physics engines as optional plugins, activated by the physics key in your game config.

Arcade runs a simplified fixed step simulation: it checks axis aligned bounding box (AABB) overlaps, applies velocity and acceleration, resolves penetration by separating rectangles or circles along a single axis, and calls your callbacks. Every calculation is bespoke C style math, no general solver, no constraint graph. That is why it is fast and why it cannot rotate bodies.

Matter embeds the Matter.js library, a full rigid body solver with:
Arbitrary convex polygons and compound bodies, you can attach multiple shapes to one body.
Continuous rotation, every body has an angle that the solver updates each step.
Constraints, springs, hinges, distance joints, and chains between bodies.
Sensors, bodies that participate in collision detection but exert no force (the Matter equivalent of Arcade's overlap).
Collision categories and masks, bit field filtering so bodies only "see" the groups they care about.

Matter runs its own internal world (Matter.World, Matter.Engine) that Phaser wraps. Each frame Phaser calls with the elapsed time, then syncs every registered game object's position and rotation back to screen coordinates.

The Matter world inside Phaser.

When you set, Phaser creates this.matter in every scene. The important namespaces:

Unlike Arcade, where the physics body is a subordinate component of a game object, Matter lets you think of the physics body first and the game object as a visual hat it wears. That shift in mental model matters: the body lives in Matter.World; the Phaser sprite just mirrors its position.

Collision events in Matter.

Arcade fires callbacks on a per pair, per frame basis through addCollider / addOverlap. Matter works differently: the world emits events.

There are three events: collisionstart, collisionactive (fires every step while bodies touch), and collisionend. You filter by the label property you set on each body at creation time.

Collision categories and masks.

Every Matter body has a collisionFilter object with three fields: category, mask, and group. These are bit fields (powers of two).

If, a collision is tested. Otherwise the pair is skipped entirely, this is your first and cheapest performance lever in a dense Matter scene.

Constraints.

A constraint links two bodies (or a body to a fixed world point) with a spring like force. The key parameters:
pointA / pointB, attachment offsets from each body's centre.
length, the rest length. When the actual distance exceeds this, the constraint pulls; when it is less, it pushes (if stiffness is high enough).
stiffness, 0 is a rubber band, 1 is a rigid rod. For a visible chain, values around 0.1, 0.5 feel natural.
damping, how fast oscillation dies out.

Phaser does not render constraints automatically. You either draw them manually in the update loop with a Graphics object or enable the Matter debug renderer temporarily.

The cost of physics.

Matter's solver is an O(n²) broad phase in the naive case (though it uses a spatial hash to reduce this). Every active body is re evaluated every step. The practical ceiling depends on the target device, but you will typically feel the squeeze when you have hundreds of simultaneously simulated dynamic bodies. Three levers keep you under budget:
Collision filtering, skip pairs that cannot interact.
Sleeping, Matter can put stationary bodies to sleep. Sleeping bodies are excluded from the solver until something wakes them.
Object pooling, do not create and destroy bodies on the fly; recycle them.

The workflow (copy this).

Step 1, Enable Matter in the game config.
You cannot mix Arcade and Matter on the same game object. You can run both systems simultaneously in the same scene (both plugins active, different objects enrolled in each), but that is an advanced pattern and usually a sign you should pick one.

Step 2, Build the static ground and walls.

Static bodies have infinite mass and never move. Use them for terrain.

Step 3, Stack dynamic bodies.

restitution is bounciness (0, 1); friction is surface grip. matter.add.image creates a Phaser Image whose position and rotation are driven by a Matter rectangle body matched to the texture dimensions.

Step 4, Add a constraint based swinging platform.

Give the platform a small horizontal nudge in create so it starts swinging:

Step 5, Collision categories and sensors.

Define your bit flags at the top of the scene class or in a shared constants file:

When you create each body, set the filter:

Listen for the sensor trigger:

Step 6, Build an object pool for projectiles.

Never destroy a game object inside a tight loop. Instead, maintain a pool of sleeping objects and wake them on demand.

In your collision handler, call instead of.

Step 7, Enable body sleeping.

Bodies that have been nearly stationary for a few frames will sleep. The solver skips them entirely until another body disturbs them. This alone can cut simulation cost dramatically in a level full of scattered crates.

Step 8, Cull off screen objects.

In update, move inactive pool members out of the world bounds so the broad phase never tests them:

Step 9, Profile with the browser dev tools.

Open Chrome DevTools becomes Performance tab. Record five seconds of play:
Look at the Main thread flame graph. Find the repeating blocks labeled roughly.
Inside each frame, you will see subdivisions. Look for a thick block labeled Engine.update, that is your Matter step cost.
A frame that comfortably fits in 16.6 ms (60 fps) will have total main thread work below that ceiling. If Engine.update alone consumes 10 ms, you have too many active bodies.
Look for GC (garbage collection) spikes, jagged sawtooth patterns. These usually mean you are allocating vectors or arrays every frame. Common culprits:
The Layers panel or the Phaser WebGL renderer debug can show draw call counts. Every texture switch is a draw call. Group sprites that share a texture (or use a texture atlas so they all share one) to minimize batching breaks.

Step 10, Switch to texture atlases to reduce draw calls.

If you loaded individual PNGs:

Pack them into a single atlas (use TexturePacker, Shoebox, or the free gdx texture packer):

The Phaser WebGL renderer batches all draw calls that share the same texture and blend mode into a single GPU submission. One atlas = one batch for everything in it.

Produce the artifact.

Below is a complete, self contained scene you can drop into a Phaser project. It demonstrates everything in this lesson: stacked dynamic bodies, a swinging constraint platform, a bullet pool, sleeping bodies, collision filtering, and a live FPS counter. Fill in your own texture keys and asset paths; the structure is what matters.

Checklist before you call it done.
Stacked crates topple when the player walks into them
Platform swings continuously and the player can ride it
Firing the space bar shoots a bullet that disappears on hitting a crate or wall (no destroy called, pool recycles)
FPS counter stays at or near your monitor's refresh rate even with all 20 crates in motion
Pressing D toggles the Matter debug overlay, you can see body outlines and constraint lines
Recording a Performance trace in Chrome DevTools shows no GC sawtooth during sustained fire

Pitfalls.

Pitfall 1, Treating Matter bodies like Arcade bodies.

Arcade bodies are components of Phaser game objects. Matter bodies are first class citizens that game objects mirror. If you call (the Phaser image method), it may not reach the physics body correctly. Always go through or.

Fix: When in doubt, access sprite.body and use the Matter.Body static methods, or the this.matter.body Phaser wrapper.

Pitfall 2, Rotations you did not ask for.

By default Matter bodies rotate freely when hit asymmetrically. For a player character this looks wrong, they spin and fall over. Set (or in some Phaser versions) to lock the angle.

Fix:

Pitfall 3, Collision events firing on sensor bodies that should not react.

A sensor with still generates collisionstart events. If you forget to label bodies, every pair of bodies, including sensors you are using as invisible triggers, ends up in the collision handler with no way to tell what they are.

Fix: Always set label on every body at creation time. Make the label descriptive enough to reconstruct what happened from pair.bodyA.label and pair.bodyB.label alone.

Pitfall 4, Allocating objects every frame.

The most common GC pressure mistake is creating a plain object every update call as a temporary velocity or position vector. Thousands of these pile up and cause the garbage collector to pause the main thread mid frame.

Fix: Define a reusable object on this (or inside your pool class) and mutate its properties rather than constructing a new one.

Pitfall 5, Destroying pool members instead of recycling them.

Calling removes the Phaser game object and the Matter body from the world permanently. Your pool no longer holds a valid reference, your pool size shrinks each time, and eventually nothing fires.

Fix: Never call destroy on pooled objects. Move them off screen, zero their velocity, and mark them inactive.

Pitfall 6, Too many dynamic bodies active simultaneously.

Matter's broad phase spatial hash reduces collision checks but does not eliminate them. One hundred simultaneous rotating bodies on a mobile device will drop the frame rate sharply.

Fix: Combine sleeping  with manual off screen sleeps and tight collision masks. Profile first, measure how many bodies are actually in the solver each frame before reaching for more complex solutions.

Pitfall 7, Forgetting that the debug renderer is WebGL expensive.

draws dozens of vector strokes per body every frame. It is useful during development but can itself tank the frame rate in a scene with many bodies, giving you a misleading performance picture.

Fix: Turn it off before profiling. Toggle it only when debugging physics shape placement.

Pitfall 8, Not accounting for the browser gesture requirement with audio.

This is inherited from earlier lessons, but worth repeating at the expert tier: browsers block audio until the user has gestured. If you attach sound effects to collision events (a natural impulse), they will silently fail on first load. Always unlock audio in a pointer down or key down handler before the first sound.

Pitfall 9, Mixing Arcade and Matter on the same object.

Enrolling a game object in both this.physics.add (Arcade) and this.matter.add (Matter) produces undefined behavior. The two systems will fight over the object's position.

Fix: Pick one physics system per object. If you genuinely need both systems in a scene for different object groups, be meticulous about which factory you use for which group and never cross the streams.

Terms used.

Matter.js, The underlying open source rigid body physics library that Phaser wraps. Not written by Phaser's author; Phaser provides the integration layer.

Static body, A physics body with infinite mass. Other bodies collide with it but it never moves. Used for terrain, walls, and platforms that the player cannot push.

Dynamic body, A physics body with finite mass, subject to forces, gravity, and collision response. The default kind when you call or.

Sensor, A Matter body with. It generates collision events but does not exert forces. Used for trigger zones, collectibles, level exits.

Constraint, A force relationship between two bodies (or a body and a world point) that keeps them within a desired distance or angle. Phaser exposes these via.

Collision filter, The bit field object on each Matter body that controls which pairs of bodies are tested. The cheapest way to reduce collision checks.

Collision category, A power of two integer flag representing a group of bodies. Typically defined as named constants.

Collision mask, A bitwise OR of the categories that a given body should collide with. If, the pair is skipped.

collisionstart / collisionactive / collisionend, The three world level events Matter fires. Compare to Arcade's per pair callbacks; these are array of pairs events you filter yourself.

Object pool, A pre allocated collection of inactive game objects held in reserve. When a new instance is needed, one is taken from the pool and configured; when done, it is returned rather than destroyed.

Texture atlas, A single PNG containing many sprite frames, plus a JSON manifest mapping frame names to pixel rectangles. All frames sharing the atlas share a draw call batch in WebGL.

Draw call, A single GPU submission command. Minimising draw calls is a primary WebGL performance strategy.

Sleeping, A Matter optimisation where bodies with near zero velocity are excluded from the solver until disturbed. Enabled via.

Inertia, Resistance to rotational change. Setting prevents a body from rotating at all, useful for character controllers.

GC pause (garbage collection pause), A main thread stall caused by the JavaScript engine reclaiming unused memory. In games, these appear as frame time spikes. Minimised by avoiding per frame allocations.

Broad phase, The first pass of collision detection, which quickly eliminates pairs that are definitely not touching (typically using a spatial hash or bounding box grid). Only surviving pairs go to the more expensive narrow phase.

Narrow phase, The precise collision test between two potentially touching bodies that computes exact contact points and normals.

restitution, The bounciness coefficient of a body (0 = no bounce, 1 = perfectly elastic). Part of the material properties on a Matter body.

friction, The surface grip coefficient. Higher values slow sliding more aggressively.

Going deeper.

Compound bodies. This lesson used simple rectangle and circle primitives. Matter supports with multiple parts, letting you bolt together irregular shapes, an L shaped block, a hollow ring, a character with a rounded bottom and a flat head. Study the function, which uses the poly decomp library to slice concave polygons into convex pieces. Phaser exposes this through.

Rope and chain simulation. A chain is just a series of small bodies connected by constraints with low stiffness. You can render it with a Graphics object that traces each body's position in update. This pattern underpins destructible bridges, swinging axes, and grappling hooks.

Fixed step physics. Phaser's Matter integration passes the raw delta time to, which can cause jitter if delta varies. For precision games, cap delta to a fixed step (typically 16 ms) and run multiple sub steps if delta was large. Look at Matter.Runner documentation for the canonical approach.

WebGL vs Canvas. Phaser's Phaser.AUTO picks WebGL when available. WebGL uses the GPU for batched draw calls and texture sampling, dramatically faster for many sprites. Canvas falls back to CPU 2D rendering, which does not batch. If you must support low end devices that lack WebGL, expect to reduce active body counts and sprite counts substantially. Profile on actual target hardware, not your development machine.

Profiling deeper than the Performance tab. The browser's Performance tab shows wall clock time. For frame by frame physics cost, look at this.matter.world.engine.timing (exposed by Matter.js) for the last step duration. You can plot this in real time with a simple Graphics object to build an in game profiler overlay, useful when DevTools itself skews timing.

The next rung, Shipping and whole game architecture (L10), takes everything built across nine lessons and asks: how do you bundle this, scale it responsively across screen sizes, package it for Steam or itch.io, and organise the entire codebase around an explicit state machine rather than loosely coupled scenes? The performance discipline you built here is what makes shipping a real game tractable.


Part 14. Ship Package And Architect.

Shipping, Packaging, and Whole Game Architecture.
From localhost to shipped: Bundle the game, scale it to every screen, host it live, and design the codebase so a team can maintain it.

Tier: Master Lesson handle: Produce a deployable production build of the full game: bundled and optimized assets, Scale Manager configured for multiple screen sizes, hosted live on the web, with a documented scene flow architecture and a clear path to a packaged desktop/mobile build.

Intuition.

Picture a stage magician. During rehearsal the trick involves a dozen helpers offstage, a suitcase of props, and a loose leaf prompt sheet. On opening night the audience sees only the magician, the hat, and the rabbit, everything else is hidden, compressed into choreography the audience never has to think about.

Shipping a Phaser game is the same transformation. During development you have separate source files, hot reload servers, un compressed textures, and a browser console full of debug logs. Shipping means folding all of that into one tight bundle the browser can download quickly, scaling the stage to fit every screen size from a phone to a 4K monitor, and deploying that bundle somewhere the world can reach. Once it is up, users should never know about the scaffolding.

The second half of this lesson is about architecture, the equivalent of the magician deciding which acts come in what order, which props are reused across acts, and what the show looks like from the balcony. A 500 line prototype lets you get away with one file and a handful of global variables. A shippable game needs cooperating scenes, explicit state machines, entity classes, plugin seams, and a project layout a collaborator can navigate cold.

These two things, the production pipeline and the architectural big picture, are what separate a project you demo once from a game you actually ship.

What's actually happening.

The bundler's job.

When you write in a source file, the browser cannot run that directly unless it is served from a special dev server. Bundlers (Vite, webpack, Parcel, esbuild, Rollup) perform three jobs:
Resolution, follow every import / require recursively and build a dependency graph.
Transformation, run each file through whatever transpiler is needed (TypeScript becomes JavaScript, JSX becomes JS, GLSL becomes string literal, etc.).
Emission, write one or a small number of output files with all the dependencies inlined, dead code removed (tree shaking), and variables minified.

The output is a folder: an index.html, a bundle.js (often hash named for cache busting), and any assets the bundler copied or transformed. This folder is self contained; drop it on any static file host and the game runs.

Vite has become the most popular choice for Phaser projects because it starts extremely fast (no bundling during dev, it uses native ES modules), and its production build is powered by Rollup, which produces lean output. The Phaser 3 community templates ship with Vite config ready to go; verify the current template repository in the official Phaser docs since template details change across versions.

Asset optimization and cache busting.

Raw assets (PNGs, audio, JSON tilemaps) are large. Two tools help:
Texture atlases, instead of loading dozens of individual PNGs, pack them into one atlas image. Phaser's loader can read TexturePacker JSON format. One HTTP request replaces many.
Audio sprites, pack multiple sound effects into a single audio file with a JSON manifest of start/end offsets. Phaser's AudioSprite loader understands this format.

Cache busting is the other half. Browsers cache aggressively. If you deploy a new bundle.js at the same URL the browser saw before, users may get the old version. The solution is content addressed filenames: the bundler appends a hash of the file content to each output name (bundle.a3f9c2.js). When the content changes, the hash changes, the URL changes, and the browser must fetch fresh. The index.html is served with so the browser always re fetches it and discovers the new hashed filenames.

The Scale Manager.

Phaser's Scale Manager sits between the game's internal canvas size and the browser window. It decides how the fixed size game canvas maps onto the variable size viewport. The key properties live in the scale block of the game config:

The four modes you will use most:

keeps the canvas centered in the viewport. The Scale Manager emits resize events you can subscribe to with inside any scene.

For portrait mobile, you usually want to add an orientation config or detect it in JavaScript and show a "please rotate" overlay rather than trying to lay out a landscape game in portrait space.

Deploying to the web.

A Phaser game's folder is static files. Any static host works:
GitHub Pages, free, push to a branch or configure the Pages source in repo settings. Tools like npm package automate this.
Netlify / Vercel, connect a repo, set the build command, set the publish directory (dist), and every push auto deploys. Both have generous free tiers, verify current limits on their pricing pages.
itch.io, the de facto indie game host; upload a ZIP of. itch.io wraps it in an iframe. Set the viewport dimensions in the game page settings to match your canvas.
Cloudflare Pages, similar to Netlify/Vercel, with a global CDN.

For all of these, remember to configure the server to serve index.html for any unrecognized path (the "SPA fallback") if you use URL based routing.

Wrapping for desktop and mobile.

Web becomes desktop via Electron: Electron ships a Chromium instance alongside your app. Your folder becomes the Electron renderer. The main process (Node.js) can access the filesystem, send the game to app stores, or call native APIs. The Electron documentation has a full getting started guide, always check it for current version requirements.

Web becomes mobile via Capacitor (preferred) or Cordova: Capacitor wraps your in a native iOS/UIKit or Android WebView. You get access to native plugins (camera, haptics, push notifications). Capacitor is maintained by the Ionic team and generally follows current platform SDKs more closely than Cordova. Consult the Capacitor docs for current iOS/Android target requirements.

App store submission for both platforms requires provisioning profiles, signing certificates, and compliance with their content guidelines, a project in itself. Qualitatively: budget at least a day for each platform's first submission, more for any review back and forth.

Input across devices.

A shipped game needs to handle at minimum:
Keyboard (desktop): already covered in Lesson 3.
Pointer (mouse on desktop, touch on mobile): Phaser unifies these under the pointer system. A single touch game generally works without changes.
Multi touch: enables additional pointer slots.
Gamepad: Phaser has a built in Gamepad plugin. Enable it in config. Poll this.input.gamepad.pad1 in update. Browser gamepad support requires the browser to detect a connected gamepad first (often a button press is needed).

A common pattern: abstract all input through a single InputManager class that reads from whichever source is active and exposes named intents (isJumpPressed, moveAxis) rather than raw key codes. Scenes query the manager, never raw hardware.

The workflow (copy this).

Step 1, Set up Vite (if not already).

If you are using a community Phaser template (check the official Phaser GitHub org for current options), clone that instead, it comes pre wired for Vite with the correct Phaser import mode.

Step 2, Configure the Scale Manager in main.js.

Keep in production. Strip any console.log calls via bundler config (Vite's esbuild transform can drop them, see build.minify and build.terserOptions in Vite docs).

Step 3, Configure vite.config.js for production.

is critical for hosts like itch.io and GitHub Pages where the game lives at a subdirectory URL, not the root.

Step 4, Build.

Inspect. You should see:
index.html, tiny, references the hashed JS and CSS., the Phaser engine chunk., your game code.
Copied asset files (images, audio, tilemaps).

Check the reported gzip sizes. Phaser is substantial; the engine chunk alone can be several hundred kilobytes gzipped. This is expected, it is a complete 2D engine. Your game specific code should be much smaller.

Step 5, Test the production build locally.

Vite's preview command serves on a local port. Test here, not just in dev mode, because path issues and chunk loading errors only appear in production builds.

Step 6, Deploy to GitHub Pages (example).

Add to package.json:

The first deploy takes a minute to propagate. After that, your game is live at.

For Netlify/Vercel: connect the repo, set build command to, output directory to dist. Done. Every redeploys.

Step 7, Verify Scale Manager on real devices.

Open the live URL on a phone. Rotate the device. Check:
The canvas letterboxes correctly (black bars on sides or top/bottom, never distorted).
Touch input registers at the correct game coordinates (a common bug when the canvas is scaled).
The resize event fires if you subscribed to it.

You can use browser DevTools device simulation for a first pass, but always test on real hardware before calling it done.

Produce the artifact.

Project structure.

A maintainable Phaser project at this scale follows a clear directory convention. The names are a convention, not an API requirement, use them consistently across your team:

Rule of thumb: if something talks to the Phaser API, it belongs in, or. If it is pure logic that happens to run in a game context, it belongs in or.

Scene flow architecture (the state machine).

Every game is a state machine. The mistake is implementing it implicitly, using booleans and flags scattered across scenes to track what is happening. Implement it explicitly.

Wire it up in your game config or a global manager:

The transitions object above, drawn as a graph, PLAYING is the only state with two exits, which is exactly the branching the object literal is awkward at showing.

Each scene drives transitions on entry and exit:

This makes the state machine the authoritative source: you can inspect GameFlow.state from any module without coupling it to scene internals.

Custom plugins and managers.

Phaser's plugin system has two tiers:
Global plugins, instantiated once at game boot, accessible from every scene via or via the registry. Good for: save/load, analytics, cross scene services.
Scene plugins, instantiated per scene, destroyed with the scene. Good for: a camera shake system, a scene level object pool, a tween helper library.

A minimal global plugin:

Register it in the game config:

Access it anywhere:

Entity classes.

Every significant game object should be a class extending Phaser.GameObjects.Sprite (or Image, Container, depending on complexity). Do not manage entity state in the scene. The scene orchestrates; entities own their own behavior.

The scene just calls and, it does not replicate per frame logic.

HUD as a parallel scene.

The HUD should run as a separate scene launched on top of GameScene, not as objects inside GameScene. This separation means:
The HUD never pauses when gameplay pauses (or pauses independently).
The HUD's camera is independent, so it is unaffected by the world camera's scroll/zoom.
The HUD can be updated via the registry without tight coupling.

Testing and debugging strategy.

Phaser provides no built in test runner. Practical strategies:
Unit test pure logic, state machines, math utilities, save/load serialization. Run these with Vitest or Jest without touching Phaser at all.
Scene integration tests, render a scene in jsdom or a headless Chromium (Playwright) and assert on registry state or object positions. This is more effort but catches wiring bugs.
Debug scenes, maintain a DebugScene that launches a specific scene directly with test fixtures. Use it during development; exclude it from the production build via tree shaking (just do not import it from main.js).
Physics debug, draws physics bodies. Toggle it with a keyboard shortcut during development. Remember to set before shipping.
Phaser's built in stats, enable in config to overlay frame rate. Use Chrome DevTools Performance tab to profile heavy update loops.

Pitfalls.

1. Using when hosting on a subdirectory.
If your game lives at, absolute paths  break. Set in vite.config.js to generate relative asset references.

Fix: Set and always reference assets by relative path or Phaser key, never by absolute URL.

2. Touch coordinates are offset from game coordinates after scaling.
When the Scale Manager scales the canvas, browser pointer events are in CSS pixels. Phaser converts them automatically, but only if you use Phaser's input system. If you add a raw to the canvas yourself, the coordinates will be wrong.

Fix: Always use Phaser's pointer system  for in game input. Raw DOM listeners on the canvas are a source of coordinate confusion.

3. Audio does not play on mobile until a user gesture.
Browsers block audio autoplay. Phaser handles this with its own "audio unlock" mechanism, but if you try to play audio in create of the first scene, it will silently fail.

Fix: Play audio only after a user gesture (button click, pointer tap). A common pattern is a "Tap to Play" splash screen in MenuScene that explicitly starts audio on pointer down.

4. Cross scene state stored in scene properties instead of the registry.
Storing this.score in GameScene then trying to read it from GameOverScene fails because scenes are distinct objects with separate lifecycles. Scene properties disappear when the scene stops.

Fix: Store anything that outlives a single scene in this.registry (Phaser's shared data store), in your own StateMachine / manager singletons, or in a global plugin. Never use from another scene, that is tight coupling and breaks if the scene is not active.

5. Forgetting to destroy event listeners when scenes shut down.
or inside a scene accumulates listeners across restarts. After ten restarts, ten handlers fire simultaneously.

Fix: Use inside the scene. Alternatively, use or always remove with off in the shutdown handler. Phaser cleans up listeners on the scene's own events emitter automatically, but not on external emitters like registry.events.

6. The Phaser chunk is not split, causing a very slow first load.
If you do not separate Phaser into its own chunk, every deploy invalidates the entire bundle even when only a single line of game code changed.

Fix: Use in your Rollup/Vite config. Phaser changes rarely; users cache it across visits. Your game code chunk changes frequently; it is small without Phaser.

7. Calling when you should call.
stops the current scene and starts a new one. starts a new scene on top without stopping the current one. Confusing the two causes the HUD or pause overlay to kill the gameplay scene underneath.

Fix: Use start for true scene transitions (Menu becomes Game), launch for overlays and parallel scenes (Game + HUD, Game + Pause), and stop + resume for temporarily suspending a scene.

8. Bundling assets inside without copying them.
Vite only copies files in verbatim. Files in are processed by the bundler. A PNG imported as is handled by a plugin and gets a hashed name, but if Phaser loads it by URL string, Vite never transforms that string and the path breaks in production.

Fix: Put all game assets in (or a subfolder). Phaser loads them by URL string at runtime, and Vite copies verbatim. Alternatively, use a Vite plugin (such as ) to copy from a custom location. Verify the current recommended approach in the Phaser Vite template.

Terms used.

Bundler
A tool (Vite, webpack, Rollup, Parcel) that resolves all import statements in a project, transforms source files, and emits a self contained set of output files ready for the browser.

Tree shaking
A bundler optimization that removes exported code that is never imported. Modules you do not import are eliminated from the output bundle.

Cache busting
The practice of embedding a hash of file content in the filename so that browsers fetch a fresh copy whenever the file changes, while caching unchanged files indefinitely.

Content addressed filename
A filename that includes a cryptographic hash of the file's content (e.g., bundle.a3f9c2.js). If the content changes, the hash changes, and so does the URL.

Scale Manager
Phaser's subsystem that maps the game's internal canvas size to the browser viewport, handling letterboxing, centering, and responsive resizing.

FIT mode
A Scale Manager mode that scales the canvas uniformly until one dimension touches the viewport edge, adding letterbox bars on the other axis.

ENVELOP mode
A Scale Manager mode that scales the canvas uniformly until it covers the entire viewport, cropping whatever overflows.

RESIZE mode
A Scale Manager mode that changes the game's logical resolution to match the viewport size, requiring layout code that responds to resize events.

autoCenter
A Scale Manager property that keeps the scaled canvas centered in the viewport. CENTER BOTH centers on both axes.

Global plugin
A Phaser plugin instantiated once at game boot and accessible from any scene. Used for cross scene services like save/load, analytics, or audio management.

Scene plugin
A Phaser plugin instantiated per scene and destroyed with it. Used for scene scoped utilities.

State machine
An explicit model of a system as a set of named states and allowed transitions between them. In a game, used to govern the flow between Boot, Menu, Playing, Paused, and Game Over.

Registry
Phaser's shared DataManager (game.registry) that any scene or plugin can read and write. Emits events when values change, enabling loose coupling between scenes.

HUD scene
A scene launched in parallel over the gameplay scene to display heads up information (score, health, minimap). Its camera is independent, so it is unaffected by world camera movement.

Electron
A framework for wrapping a web application in a native desktop executable using Node.js and Chromium. Used to ship browser games as Windows/macOS/Linux apps.

Capacitor
A framework maintained by the Ionic team for wrapping web applications in native iOS and Android WebViews, providing access to native device APIs.

manualChunks
A Rollup/Vite option that explicitly assigns modules to named output chunks, enabling fine grained caching strategies (e.g., putting the Phaser engine in its own long cached chunk).

base (Vite config)
The URL base path for all asset references in the built output. Setting produces relative paths, essential for games hosted at a subdirectory URL.

InputManager
A custom class (not a Phaser built in) that abstracts raw input sources (keyboard, touch, gamepad) into named intent queries, decoupling game logic from specific hardware.

Going deeper.

You have now seen every rung of the ladder: from booting a canvas and placing a sprite, through physics, scenes, tilemaps, audio, state architecture, performance, and finally shipping. The next frontier is everything that sits adjacent to the engine itself:
Multiplayer, deterministic lockstep or authoritative server models using WebSockets (Colyseus and Nakama are popular game server options). Phaser has no built in networking; it is an integration problem at this point.
Procedural generation, wave function collapse, BSP dungeon generation, noise based terrain. Phaser is the renderer; the algorithms are language agnostic.
Advanced shaders, Phaser wraps WebGL, and you can write custom GLSL fragment shaders via Phaser.Renderer.WebGL.Pipeline. Post processing effects (blur, scanlines, color grading) live here.
Publishing to app stores, the Electron Forge and Capacitor CLI documentation cover signing, packaging, and submission workflows for each store in detail.
Game design fundamentals, the architecture is solid; now the craft questions shift from engineering to design: game feel, juice, difficulty curves, and feedback loops.

The one line bridge: you have built the machine and shipped it, what it actually does to the player, how it feels, how it teaches itself, and why players return, are the questions that come next.


Part 15. Debug.

Phaser.js: Debugging at Staff Level.
A browser game fails differently from a web app, it fails sixty times a second, on a GPU you can't see, in a loop that never stops. This is how a staff engineer corners those bugs instead of flailing at them.

Most Phaser bugs are not logic bugs in the ordinary sense. They are timing bugs (something checked before the frame that would make it true), identity bugs (a body, texture, or scene that isn't the one you think), or pressure bugs (fine at ten objects, catastrophic at ten thousand). Knowing which of those three families you're in is most of the fight, each has a different first move, and reaching for the wrong one burns the afternoon.

This playbook assumes the vocabulary of the concepts ladder and the instruments in tools.md. It is about sequence and judgment: what you look at first, why that order, and when you stop looking and stabilize instead.

How this layer fails.

Phaser has a characteristic bestiary. Learn to recognize the species on sight, because each points at a different part of the stack.
The green box / missing sprite. An asset didn't load, or loaded under a key you didn't ask for. Almost always a path or key problem, and disproportionately a deployment only one (case sensitive host, changed base URL). Presents identically to a dozen unrelated rendering problems, which is what makes it a time sink.
The silent collider. A collision that simply doesn't happen. The bodies look overlapped, the code reads right, nothing collides. The cause is almost never physics math, it's registration order (collider added before the sprites existed), missing body (add.sprite instead of physics.add.sprite, so there's no body at all), or a stale static body (scaled or moved without refreshBody, so the engine's cached geometry is the old size).
The pass before true check. You read a state that hasn't been computed yet. The signature case is checking body.blocked.down in create, or before any collider is registered, it is always false there, because it's only populated after the physics world resolves a frame (see L05). This whole family is "I asked the question one step too early."
The multi fire. One player action, N responses. Jump re triggers every frame because you polled isDown instead of gating on a just pressed transition. A coin's collect callback runs twice and the second call gets an already destroyed object. A HUD scene got launched twice so every event fires in duplicate. The root is always "an edge treated as a level, or a thing stacked on itself."
The GC sawtooth. Smooth, then a hitch; smooth, then a hitch, on a metronome. You're allocating garbage every frame (new vectors, new arrays, string building in update) and the collector periodically stops the world to reclaim it. A performance symptom whose cause is memory.
The draw call wall. Frame rate tanks but the CPU profiler looks nearly idle. Too many distinct textures forcing the WebGL renderer to break its batches, a GPU bound problem that CPU tools are almost blind to. The trap is that it looks like your code is fine, so you optimize code that was never the constraint.
The scene ghost. A scene you "closed" keeps running, updating, holding input, firing timers, because you sleepped it instead of stopping it, or because its shutdown never tore down the listeners and tweens it created. Spooky action at a distance: the symptom shows up far from the scene that's actually causing it.
The audio that won't start. Sound is silent until the first user gesture and then works, because browsers gate audio behind an interaction unlock. Reads as "audio is broken" when it's actually "audio is waiting," and it reproduces differently depending on whether you clicked before it ran.

The triage sequence, the first fifteen minutes.

The order below is not arbitrary. Each step is cheaper than the next and eliminates a whole family of causes, so you never open a heavy tool for a bug a light check would have caught.

First: reproduce it deliberately, and classify the family. Before any tool, get the bug to happen on command and decide which bestiary species it is. Is it visual (missing/wrong sprite), physical (collision/movement), behavioral (fires wrong number of times), or performance (frame rate)? This single classification chooses everything downstream, a green box and a GC sawtooth share no diagnostic steps. Guessing the family wrong is the most expensive mistake in the whole sequence, so spend the thirty seconds to be sure.

Second: read the FPS shape. Even for a non performance bug, glance at the frame rate first, because it's free and it disambiguates a huge fork: a bug at a steady 60 fps is a logic bug (close the profiler, go read state), while the same symptom at 30 or spiking is a performance bug (open the profiler). Engineers routinely "optimize" a game pinned at a perfect 60 whose real problem is a physics logic error that merely feels like lag. The FPS number kills that mistake before it starts.

Third: ask the game, don't guess. With a global handle on the game, inspect the live world at the moment of the bug rather than reasoning about what the code should have produced. For a visual bug, list the loaded texture keys, present or not present splits the problem in half. For a physical bug, turn on Arcade debug and watch the bodies. For a behavioral bug, enumerate the active scenes and their order. The discipline here is: the running game holds the truth, and your mental model is the thing that's wrong, so interrogate the game, not your memory of the code.

The reason for this exact order: classification prevents you from running the wrong playbook entirely; the FPS check is a free fork between logic and performance; and interrogating the live state beats reading code because in a stateful, per frame system the code is rarely lying about what it does, your model of what state it runs against is what's wrong.

Localizing the fault, cutting the search space in half.

A Phaser game has three axes you can bisect along. Pick the one the symptom lives on.

Bisect along the frame timeline (for behavioral and timing bugs). The game is a sequence of frames; the bug happens on some of them. Narrow which. Does it happen on the first frame (a create time ordering problem, something checked before it was ready) or only after interaction (a state transition problem)? A conditional breakpoint that trips only on the exact bad condition freezes the one frame that matters and hands you the entire world state at that instant, instead of a lossy log of the three fields you happened to print. You are cutting a sixty per second haystack down to the single frame with the needle.

Bisect along the scene graph (for "wrong place" and duplicate bugs). When input goes astray or something happens twice, the question is which scene. Disable scenes or check them one at a time: does the bug survive with the HUD overlay removed? With the menu scene not launched? Phaser delivers input top down through the active scene stack, so a duplicate or mis ordered scene is a binary you can flip. Removing half the scene stack and seeing whether the symptom persists halves the search in one move.

Bisect along object count (for performance bugs). Cut the number of live objects in half, spawn half the enemies, half the particles, and measure. If frame time roughly halves, you're object count bound and the fix is pooling, culling, or fewer objects (L09). If frame time barely moves, the cost is fixed per frame overhead somewhere else and object count is a red herring. This one measurement tells you whether you're fighting scale or fighting a constant, which are opposite fixes.

Bisect along the render path (for the draw call wall). When the CPU is idle but the frame rate is dead, the axis is textures. Temporarily render everything from a single texture (or drastically fewer) and watch the frame rate. If it recovers, you were breaking WebGL batches with too many distinct textures, and the fix is atlasing, not code. This isolates GPU bound from CPU bound in one experiment, which no amount of CPU profiling would have told you.

The hard bugs.

These are the ones that eat days. Each has a shape, and a way to corner it.

The heisenbug that logging hides.

You add a console.log to catch an intermittent glitch and it stops happening, or the log floods sixty times a second and drowns the one frame that matters. The cause is usually a two or three frame window where a value is briefly wrong, invisible to both a naked eye look and a firehose of logs.

How to corner it: stop logging and switch to capture. Use a conditional breakpoint that trips only on the precise bad state, or record a short profiler window that contains the glitch and inspect it after the fact. You want a recording you can scrub, not a live value you can only catch mid flight. The bug lives in change over time, so you need an instrument that preserves time, the profiler timeline, not one that samples an instant.

The frame order trap.

Something works or fails depending on when in the frame it's checked. The archetype: body.blocked.down is false in create and true in update, because the physics world only computes it during the frame step. Read the concepts on the preload/create/update lifecycle (L01) and internalize that create runs once, before any physics has resolved, and update runs after each frame's simulation.

How to corner it: when a physics or input state is "always false" or "always the initial value," suspect you're reading it in the wrong lifecycle phase before believing the value is genuinely wrong. Move the read into update (post simulation) and see if it comes alive. This bug masquerades as a broken engine; it's nearly always a mis timed question.

The leak across scene restarts.

The game runs fine, then gets slower every time the player restarts the level, until it's a slideshow. Each scene life leaves behind listeners on global emitters, timers, and tweens that its shutdown never removed, so they pile up and keep firing, many copies of the same handler, all live.

How to corner it: heap snapshot before and after several restarts and diff for survivors, filtering for your own entity classes, zero is the only correct count after shutdown. The snapshot's retainer path names the exact reference chain (usually a still registered event handler) keeping the corpses alive. Then adopt the discipline that every subscription and timer a scene or entity creates is torn down when it dies. This is a design bug you diagnose with the memory profiler and fix with teardown discipline, per L08.

The deployment only green box.

Everything renders locally and then a sprite is a green box on the deployed site. The asset 404'd because a path that was case insensitive on your machine is case sensitive on the host, or a relative path broke under a different base URL, and the loader failed silently.

How to corner it: this bug is designed away, not debugged. If you wired a loud load error handler into your preloader (as tools.md insists), the console already names the failing file the instant the preloader runs, and there is no mystery. If you didn't, the fix under fire is to add that handler first, redeploy, and let it tell you which key died, because guessing among forty assets by eye is hopeless.

The GC sawtooth.

Metronomic hitching: smooth, hitch, smooth, hitch. The performance profiler shows periodic long frames whose stack is dominated by garbage collection, not your code.

How to corner it: treat the GC block in the flame chart as the signature, then hunt per frame allocation in your update paths, new vector objects, new arrays, string concatenation for score text every frame, particles or bullets created and destroyed instead of pooled. The fix is to stop allocating on the hot path: pool and recycle objects, reuse vectors, update text only when it changes (L09). The tell that distinguishes this from every other performance bug is the regularity, a random drop is something else; a metronome is garbage.

False trails.

These symptoms reliably send people at the wrong cause. Recognizing the trap saves the detour.
"The physics engine is broken" becomes it's your reading time. A physics state stuck at its initial value almost never means the engine is wrong; it means you asked before the frame that would set it. Check the lifecycle phase before you distrust the engine.
"It's lag" becomes it's a logic bug at a perfect 60. A game that feels sluggish is not necessarily dropping frames. Check the FPS shape first; if it's a steady 60, close the profiler, your bug is in the logic, and every minute in the profiler is wasted.
"The collider math is off" becomes the collider was never registered, or there's no body. Missed collisions are overwhelmingly registration and identity problems, not geometry. Confirm both objects have bodies and the collider call actually ran after they existed, before you touch sizes and offsets.
"The CPU is the bottleneck" becomes the GPU is, and the CPU looks idle. When frame rate is dead but the flame chart is calm, you are draw call bound, and optimizing your JavaScript will do nothing. Test by collapsing textures, not by profiling code.
"The asset is corrupt / the code is wrong" becomes it's the audio unlock gesture. Silent audio that starts working after the first click is not broken audio; it's the browser's autoplay gate. Don't go rewriting the sound manager, check whether a user interaction has happened yet (L07).
"The wrong sprite is drawing on top" becomes it's depth, not position. Z ordering problems look like layout problems. If something's behind when it should be in front, it's the display list depth, not the coordinates, inspect setDepth, not x/y (L02).

When to stop debugging.

Root causing is not always the job. Sometimes the job is to make the game playable again now and understand it later. Staff level judgment is knowing when you've crossed that line, and preserving the evidence as you stabilize so the later investigation is still possible.

Stop and mitigate when the bug is in production and the cause is unclear. If players are hitting a crash, a leak that degrades a long session, or a broken level, and you're more than a few minutes from a confident diagnosis, ship the safe move, roll back to the last good build, disable the offending feature behind a flag, or cap the thing that's exploding (fewer particles, disabled Matter mini level), and then investigate against a copy. A game that's playable but degraded beats a perfect diagnosis nobody's around to enjoy.

Stop when you're guessing instead of measuring. The moment you catch yourself changing values hoping one sticks, you've left debugging and entered superstition. Step back to the triage sequence: re classify the family, re check the FPS shape, re interrogate the live state. If the tools genuinely can't see the bug, that's a signal to add instrumentation (a load error handler, a state ring buffer, a debug toggle) rather than to keep poking, the fix is more visibility, not more guesses.

Preserve evidence while you stabilize. Rolling back is not the same as forgetting. Before you revert, capture what the failing build showed you, a saved profiler recording of the janky window, a heap snapshot of the leaked build, the exact reproduction steps, the console output with the failing asset key. The stabilized game will no longer show the bug, so the recordings you took while it was broken are the only evidence you'll have. The staff move is to stabilize and walk away holding the proof, so the root cause pass later has something to work from instead of a bug that "went away."

The judgment underneath all of this: root cause is a means, not the goal. The goal is a game people can play. Chase the cause hard while the chase is cheap and the stakes are low; stabilize decisively when the stakes rise and the cause stays hidden, and never throw away the evidence on your way out.

See also.
Tools, the instrument panel this playbook drives.
Concepts ladder, the loop, bodies, scenes, and lifecycle every bug here lives inside.
Game performance optimization, deeper on the GC sawtooth, draw call wall, and pooling.
Game physics and collision, why AABB bodies and the frame order trap behave as they do.
Debugging, the general discipline that this specializes for games.


Part 16. Tools.

Phaser.js: Tools.
The staff engineer's instrument panel for a browser game, what you reach for when the sprite won't move, the frame rate craters, or the collider silently does nothing.

A Phaser game is not a normal web app. It runs a loop sixty times a second, mutates hundreds of objects per frame, and leans on a GPU you can't easily see into. The tools below are the ones that turn "it feels wrong" into "here is the exact body, frame, or allocation that is wrong." Most of them are already sitting inside your browser, the staff move is knowing which panel answers which question, and wiring the game so those panels have something honest to show.

Everything here assumes the mental model from the concepts ladder: the game loop, the display list, physics bodies, scenes, and the registry. If a term is unfamiliar, the dictionary has it.

The toolbox at a glance.

Core tools, deeply.

Arcade Physics.

What it is. A single flag in your physics config (physics.arcade.debug) that draws a colored outline around every physics body and a line for each body's velocity, rendered on top of your actual sprites. It is the difference between debugging what the engine sees and guessing from what the artwork looks like.

How a staff engineer actually uses it. Not as a last resort, as the default state of a physics scene under development. The naïve usage is "turn it on when collision breaks." The real usage is: you keep it on the entire time you are tuning feel, because the single most common source of "the platformer feels off" is a physics body that doesn't match the visible sprite. A character with transparent padding gets a body wider than its art, so it catches on ledges and sticks to walls (see L05's pitfalls). You cannot see that from the sprite. You can see it instantly from the debug rectangle. You watch the outline move, you call and until the box hugs the visible character, and only then do you tune gravity and jump velocity.

One power move. When a collider "isn't working," turn on debug and watch whether the two bodies' outlines actually touch at the moment of the missed collision. Nine times out of ten they don't, the ground sprite's center is placed where you thought its top edge was, or a static body was scaled without refreshBody so the outline is the old size. The outline tells you which of those it is in one glance, where reading the code could cost you an hour.

Its blind spot. Debug rendering shows you geometry, never registration. If you forgot to add the collider entirely, or added it before the sprites existed, the bodies will sit there looking perfectly overlapped and still pass through each other, the debug view has no way to show you "these two bodies have no relationship declared between them." For that you go to the console and check that your collider call actually ran.

Browser DevTools, Console + the live game object.

What it is. Your Phaser game is a plain JavaScript object graph. If you assign the game to a global, the entire live tree, every scene, every game object, the registry, the loop, is inspectable and mutable from the console while the game runs.

How a staff engineer actually uses it. The tutorial habit is console.log scattered through update, which floods the console sixty times a second and tells you almost nothing. The staff habit is to treat the console as a live REPL against a running game. You pause on a breakpoint or just type against the global: read to see what's active, reach into a specific scene and read scene.registry to see shared state, poke player.body.velocity at the exact instant behavior goes wrong. You change a value live, bump gravity, reposition a sprite, re run a method, and watch the effect without a rebuild. This collapses the edit reload reproduce loop from thirty seconds to zero.

One power move. For a bug that only happens on a specific frame or event, don't log, set a conditional breakpoint inside the handler, then when it trips, walk the live scene tree in the Scope pane. You get the entire world state frozen at the exact moment of the bug, not a lossy text snapshot of the three fields you thought to log.

Its blind spot. The console shows you a single instant beautifully and tells you nothing about motion over time. A value that is briefly wrong for two frames out of a hundred, the classic source of input and animation glitches, will almost never be the value sitting there when you happen to look. For anything that is about change across frames rather than state at an instant, the console is the wrong instrument; the profiler timeline or a deliberately recorded ring buffer is right.

DevTools Performance profiler (the flame chart).

What it is. A recording of exactly where CPU time went, frame by frame, rendered as a flame chart with a per frame timeline above it. For a game, the frame timeline is the important half: it shows you which frames blew past the 16.7 ms budget and, when you click one, the call tree that made it slow.

How a staff engineer actually uses it. You record a short window that includes the stutter, start recording, trigger the janky action (spawn the wave of enemies, fire the particle burst), stop. Then you find the tall frames in the timeline, not the tall bars in the aggregate flame chart. Aggregate view lies to you about games: a function that is cheap on average but catastrophic on one frame is exactly what causes a visible hitch, and the average hides it. You click the offending frame and read down: is the time in your update, in physics stepping, in the renderer's draw calls, or, the telltale one, in a garbage collection block that isn't your code at all?

One power move. Look for the sawtooth. If the frame timeline shows a repeating pattern of many good frames punctuated by a periodic long one, and the long frame's stack is dominated by GC, you are allocating garbage every frame and the collector is periodically stopping the world to reclaim it. That single visual pattern points you straight at per frame allocation (new vectors, new arrays, string concatenation in update), the number one cause of "smooth then hitch, smooth then hitch" in Phaser games, and the thing L09 teaches you to pool away.

Its blind spot. The profiler measures CPU work on the main thread. It is nearly silent about GPU bound problems. If your bottleneck is too many draw calls or overdraw, hundreds of separate textures forcing the WebGL renderer to break its batches, the CPU flame chart can look almost idle while the frame rate still tanks. For that class of problem the profiler will mislead you into optimizing code that isn't the constraint; you need draw call reasoning (fewer texture swaps, atlas your sprites) instead.

DevTools Memory profiler (heap snapshots + allocation timeline).

What it is. Two related tools: a heap snapshot (everything alive right now, grouped by type) and an allocation timeline (what got allocated over a window and whether it survived). Together they answer "what am I leaking" and "what am I churning."

How a staff engineer actually uses it. For leaks, the classic being a game that gets slower every time you restart the level, you take a snapshot, restart the scene several times, take another snapshot, and compare. If sprites, textures, or event listeners from destroyed scenes are still alive in the second snapshot, you have retained references: a listener you added to a global emitter and never removed, a timer still firing, an object the registry still points at. For churn, you use the allocation timeline during steady gameplay and look for a constant drizzle of short lived allocations, which is the memory side signature of the same per frame garbage problem the performance profiler shows as GC sawtooth.

One power move. After a scene shutdown, snapshot and filter the heap for your own entity classes (the player/enemy classes from L08). Zero is the only correct count. Any survivors are the leak, and the snapshot's retainer path shows you the exact chain of references, usually a still registered event handler, keeping them alive. This turns "the game leaks somewhere" into "this specific listener on this specific emitter."

Its blind spot. GPU memory, the textures actually resident in video memory, is largely invisible to the JS heap tools. You can have your JavaScript heap look pristine while you have loaded far too many large, un atlased textures and are pressuring VRAM. The heap profiler will not warn you; you find that by auditing what you load in the preloader, not by snapshotting the heap.

The game loop's FPS reading.

What it is. Phaser's loop tracks the actual measured frame rate it is achieving. Reading it (or dropping a small always on text object that displays it during development) gives you the single most important number before you touch any deeper tool.

How a staff engineer actually uses it. As triage, not diagnosis. The FPS number does not tell you why, it tells you whether, and what shape. Is the game holding a steady 60 and only the physics feels wrong (a logic bug, not a performance bug, stop, close the profiler, go read the code)? Is it sitting at a flat 30 (you may be genuinely CPU or GPU bound and it's time to profile)? Or is it spiking, 60 mostly, dropping to 40 on specific actions (a per action cost or an allocation spike, record the profiler around that action)? The shape of the number chooses your next tool.

One power move. Before optimizing anything, confirm the problem is even a frame rate problem. Engineers routinely burn hours "optimizing" a game that is pinned at a perfect 60 and whose actual bug is a physics or input logic error that feels like lag. The FPS readout is the cheap check that saves that afternoon.

Its blind spot. A single averaged FPS number smooths over exactly the brief hitches that players notice most. A game can read "58 fps" and still have a visible quarter second stutter every few seconds, because the average absorbs it. When the number looks fine but it feels janky, believe your eyes and go to the profiler's per frame timeline, which does not average.

Scene Manager introspection.

What it is. The ability to ask the running game which scenes exist and what state each is in, active, sleeping, paused, stopped, and in what order they sit in the update and render pipeline.

How a staff engineer actually uses it. Scene bugs are among the most disorienting in Phaser because the code looks right and the symptom is spooky action at a distance: input goes to the wrong place, or something updates twice, or a "closed" scene keeps running. The move is to stop reasoning and ask the game. Enumerate the active scenes. Almost always the surprise is right there, a scene you thought you stopped is merely sleeping and still receiving input, or you launched a HUD overlay twice so it is stacked on itself and every event fires in duplicate (the parallel scene pattern from L06). Seeing the actual live list of scenes and their order collapses a baffling bug into an obvious one.

One power move. When input or events feel doubled, check the active scene list for duplicates and check the order. Phaser delivers input top down through the scene stack; a scene sitting above where you expect will swallow pointer events before your gameplay scene ever sees them. The list plus the order together explain nearly every "my clicks stopped working after I added a menu" report.

Its blind spot. The manager tells you a scene's lifecycle state, not whether its internal shutdown actually cleaned up. A scene can be correctly stopped while the listeners, timers, and tweens it created during its life are still alive and firing, because shutdown didn't tear them down. That's a leak the scene list cannot show you, you catch it with the memory profiler, not here.

Texture Manager introspection.

What it is. The registry of every loaded texture and its frames, keyed by the string you loaded it under. It answers, definitively, whether an asset arrived and under what name.

How a staff engineer actually uses it. The green box instead of sprite symptom has exactly two families of cause: the texture didn't load, or you asked for it under the wrong key/frame. The tutorial reflex is to re check the file path. The faster move is to ask the texture manager what keys it actually holds. If your key isn't in the list, it's a load failure (wrong path, 404, wrong loader method), go to the loader. If your key is there but you still get a green box or an error, it's a naming or frame index mismatch, you loaded a spritesheet with the wrong frameWidth, or you're calling a frame that doesn't exist. Listing the keys tells you which of those two worlds you're in, which are debugged completely differently.

One power move. When a spritesheet animation shows garbled or half frames, inspect the loaded frame count for that texture against what you expect from the sheet dimensions. A frame count that's off means your frameWidth/frameHeight don't evenly divide the image, the single most common spritesheet bug from L04, and one that produces confusing visual smearing rather than a clean error.

Its blind spot. The texture manager confirms a texture is present and correctly framed; it says nothing about whether it looks right on screen. Depth ordering, tint, alpha, origin, and scale are display list concerns, not texture concerns. A perfectly loaded texture can be invisible because another object is drawn on top of it or its alpha is zero, for those you're back to inspecting the game object in the console, not the texture registry.

Loader events and load error handling.

What it is. The loader emits progress and completion events (progress, complete, fileprogress) and, critically, signals when an individual file fails to load. Handling the failure signal is the difference between a game that tells you what broke and one that silently renders green boxes.

How a staff engineer actually uses it. The progress and complete events are what you wire a real loading bar to, as in L08, that's the visible half. The invisible, more important half is subscribing to the load error signal and logging which key and URL failed. Most Phaser asset bugs are deployment bugs: everything resolves against your dev server and then a path that was case insensitive locally 404s on a case sensitive host, or a relative path breaks under a different base URL. Without an error handler the loader fails quietly and you're left staring at green boxes with no clue which of forty assets died. With one, the console names the exact file the instant the preloader runs.

One power move. Make asset failure loud in development, when a file fails to load, log it prominently, because a silently missing asset is the single most time wasting bug in the pipeline: it presents identically to a dozen unrelated rendering problems, and it is invisible until you go looking. The incident is not the time to add that handler.

Its blind spot. Load events tell you a file arrived; they cannot tell you it was the right file or the right format. A truncated image, a texture atlas whose companion JSON is stale, or audio in a codec the browser silently refuses will all "complete" successfully and then fail at use. When the loader swears everything loaded but something's still wrong at render or playback time, the problem is content integrity, and you verify that by inspecting the loaded texture/audio itself, not the load events.

Choosing under pressure.

The domain has a handful of recurring "something is wrong" situations. Reaching for the right instrument first is most of the speed.
A sprite isn't there / is a green box. Texture Manager first, is the key even loaded? If no, the loader (and its error handler) is your tool. If yes, it's a display list or naming problem, and you go to the console to inspect the game object's depth, alpha, origin, and frame. Do not start with the profiler; this is never a performance problem.
Collision fires wrong, feels fat, or doesn't fire. Arcade first, always. Watch whether the bodies' outlines actually meet. If the geometry is right and it still doesn't collide, then go to the console and verify the collider/overlap was actually registered, after both objects existed. Reading code is the last resort here, not the first.
The game stutters or the frame rate drops. FPS reading first, to learn the shape, steady low, or spiky. Steady low points you at draw calls and object counts; spiky on action points you at the Performance profiler recorded around the action; spiky periodic with GC points you at per frame allocation and the Memory profiler. Let the shape route you; don't open the profiler blind.
Input, events, or updates happen twice / go to the wrong place. Scene Manager introspection first. Enumerate the active scenes and their order before you suspect your own event code. The duplicate scene or the wrong stack order is almost always sitting right there in the list, and it explains the symptom faster than any breakpoint.

Setup that pays rent.

The staff move is that none of the above is added during the emergency. You instrument before you need it, so that when something breaks the instruments already have something honest to show.
Keep a global handle on the game. Assigning the game instance to a global in development turns the entire live world into a console REPL. It costs one line and buys you live inspection of every scene, body, and registry value at any instant. Never ship it, but never develop without it.
Wire a load error handler into your preloader from the very first asset. The moment you have a preload step, subscribe to load failures and log the failing key and URL loudly. Asset 404s are the most common deployment only bug and the most disguised; the handler you didn't write is the afternoon you'll lose. This is the purest example of "the incident is not the time to add logging."
Build a debug toggle, not a debug edit. Drive Arcade Physics debug (and, for a Matter scene, its debug rendering) from a single config value or a key you can press, so you can flip body outlines on and off without a rebuild. You will want them off to judge how the game feels and on the instant collision misbehaves, dozens of times an hour. Make that a keypress, not a code change.
Keep an always available FPS and object count readout in dev. A small text object showing measured FPS, and, cheaply, the count of active bodies or children in the scene, gives you a continuous baseline. Performance regressions are far easier to catch as "the number that was 60 is now 45 since I added the particle system" than to hunt for cold after the game already feels bad.
Decide your entity teardown discipline before the game grows. The leak across restarts bug is designed in, not stumbled into: it comes from listeners, timers, and tweens created during a scene's life that its shutdown never removes. Establish, while the game is small, that every subscription and timer an entity or scene creates is torn down when it dies. Retrofitting that discipline into a large game under a leak deadline is miserable; baking it in early is free.

See also.
Debugging at staff level, the playbook that puts these instruments to work under fire.
The concepts ladder, the game loop, display list, bodies, scenes, and registry these tools inspect.
Game performance optimization, the deeper theory behind the profiler and memory work.
Game physics and collision, why AABB bodies behave the way the debug view shows.
Debugging, the general discipline, of which this is the Phaser specific application.


Part 17. Dictionary.

Phaser.js, 2D Game Development: Dictionary.

Exhaustive alphabetical glossary of Phaser.js terms of art. Definitions are written for clarity; any version specific limits or exact API signatures should be verified against the current official Phaser docs (phaser.io/docs).

A.

AABB Collision
Axis Aligned Bounding Box collision, the default broadphase check used by Arcade Physics. Two rectangles (aligned to the world axes, never rotated) are tested for overlap. It is fast but imprecise for non rectangular shapes; use Matter Physics when you need rotated or irregular hulls.

Acceleration
A per frame change applied to a physics body's velocity, expressed as a 2D vector. Unlike setting velocity directly, acceleration builds up speed over time, producing smooth, continuous motion.

Active (object pool state)
The live state of a pooled object, it is visible, updating, and tracked by its Group. The counterpart is inactive/dead. Toggling active state rather than creating/destroying objects is the core of object pooling.

Alpha
The opacity of a Game Object, ranging from (fully transparent) to (fully opaque). Set via or the alpha property. Can be set per vertex on some geometry types.

Angle / Rotation
The rotational orientation of a Game Object in radians (rotation) or degrees (angle). Rotation happens around the object's origin point. is a convenience wrapper.

AnimationManager
The global manager (this.anims inside a Scene) responsible for creating, storing, and playing sprite animations. Animations are defined once and referenced by key from any Sprite anywhere in the game, they are not tied to a single object.

Asset Pack
A JSON manifest that describes a collection of files to load (images, audio, tilemaps, etc.) under a single call. Useful for organizing large projects into logical loading chunks without calling individual loader methods for every asset.

Atlas (see Texture Atlas)

Audio Sprite
A single audio file that contains multiple distinct sound effects or music clips concatenated together, accompanied by a JSON marker file that describes the start time and duration of each clip. Loaded with. Reduces HTTP requests and is especially useful on mobile.

Audio Unlock Gesture
Browsers block auto play of audio until the user interacts with the page (a click, tap, or keypress). Phaser detects this restriction automatically and queues audio to begin on the first valid input event. You do not need to handle this manually, but you should be aware that audio will be silent until that first gesture fires.

AUTO type
The Phaser.AUTO renderer constant passed in the Game config's type field. Phaser will attempt to use WebGL first; if the browser does not support it, it falls back to Canvas automatically. Use Phaser.WEBGL or Phaser.CANVAS to force a specific renderer.

B.

Batch / Draw Call Batching
The renderer groups as many Game Objects as possible into a single GPU draw call to reduce CPU, GPU round trips. Objects sharing the same texture (or texture atlas) and blend mode are automatically batched. Switching textures or blend modes between objects breaks the batch, so atlases are critical for performance.

Bitmap Font
A font rendered from a pre generated texture atlas of glyphs plus an XML/JSON descriptor file. Faster to render than dynamic text because no font rasterization happens at runtime; ideal for score displays or HUDs.

BitmapText
A Game Object that renders text using a Bitmap Font. Unlike Text, it does not use the Canvas 2D text API; every character is a textured quad, making it very GPU friendly.

Blend Mode
Controls how a Game Object's pixels are composited over what is already drawn (Normal, Add, Multiply, Screen, etc.). Set via. Non Normal blend modes break texture batching with adjacent objects.

Body (physics)
The physics representation attached to a Game Object, a shape with mass, velocity, and collision properties. In Arcade Physics bodies are always rectangles or circles; in Matter Physics bodies can be arbitrary polygons.

Bounce
A coefficient  on an Arcade Physics body that controls how much velocity is retained after a collision. means no rebound; means a perfectly elastic collision. Set via or.

Bounds (see World Bounds)

Bundler Build
The practice of running Phaser through a JavaScript bundler (Webpack, Vite, esbuild, Rollup, etc.) to tree shake unused modules, transpile, and produce an optimized production bundle. Phaser ships ES module exports so modern bundlers can eliminate large subsystems (e.g., Matter Physics) if unused. Always verify the recommended bundler config in current Phaser docs, as build tool APIs change frequently.

C.

Camera
The viewport through which a Scene is rendered. Every Scene has a default camera (this.cameras.main). A camera has a position and size in world space, and maps to a rectangle on the screen. Multiple cameras can exist in a Scene simultaneously (e.g., a minimap).

Camera Deadzone
A rectangular region in the centre of a camera. When the followed target moves within the deadzone, the camera does not scroll; the camera only moves once the target exits the deadzone. Set via.

Camera Fade
An effect that transitions the camera to or from a solid colour over a duration. fades out; reveals from black. Useful for scene transitions.

Camera Flash
A momentary full screen colour overlay that quickly fades away, produced by. Commonly used for explosion impacts or taking damage.

Camera Follow / Lerp
makes the camera track a target, centering it in the viewport. The optional lerpX / lerpY arguments (0, 1) apply linear interpolation so the camera glides toward the target rather than snapping, producing a smooth follow effect.

Camera Shake
rapidly offsets the camera position for a cinematic screen shake effect. The offset is random each frame and decays over the duration.

Camera Zoom
Scales the camera's view, makes everything appear twice as large. Zoom is applied around the camera's origin.

Canvas Renderer
The fallback renderer that uses the browser's 2D Canvas API. Slower than WebGL for large numbers of objects but universally supported. Selected automatically by Phaser.AUTO when WebGL is unavailable, or forced with Phaser.CANVAS.

Capacitor / Electron Packaging
Ways to distribute a Phaser web game as a native mobile or desktop app. Capacitor wraps the game in a WebView inside an iOS/Android shell. Electron embeds Chromium for Windows/macOS/Linux. Neither changes Phaser's code, they provide the native container. Refer to each project's own documentation for setup specifics.

Children (Group)
The collection of Game Objects managed by a Group. Accessed via. Calling methods on the Group (e.g., ) iterates all children.

Collider
An Arcade Physics object created by that resolves overlapping bodies by separating them and optionally invoking a callback. Distinguished from Overlap, which detects intersection without separation.

Create (lifecycle method)
The second lifecycle method called in a Scene (after preload). Assets are guaranteed to be loaded here. You instantiate Game Objects, set up physics, create animations, and wire up input in create. Called once per Scene start.

Cursor Keys
An object returned by containing references to the four arrow keys plus Shift and Space. Each property (e.g., cursors.left) is a Key object whose isDown property you check each frame in update.

Custom Plugin
A class extending Phaser.Plugins.BasePlugin (global) or Phaser.Plugins.ScenePlugin (scene scoped) that packages reusable functionality and can be registered in the Game config under plugins. Plugins gain access to the game or scene instance automatically on registration.

D.

Dead Zone (see Camera Deadzone)

Deadzone (input)
In gamepad input, the range of stick values near center that are treated as zero to prevent drift. Phaser's Gamepad plugin exposes threshold settings for this. (Distinct from Camera Deadzone.)

Depth (z order)
An integer on every Game Object controlling its rendering order within a Scene's display list. Higher depth = drawn on top. Set via. Objects at the same depth render in display list order. Phaser does not use true 3D z buffering, depth is a sorted 2D layer value.

Display List
The ordered collection of Game Objects in a Scene that the renderer iterates each frame. Objects are drawn back to front according to their position in the list (and depth value). this.children in a Scene is the display list. Adding an object via this.add appends it to this list.

Drag (physics)
A damping force applied opposite to a body's velocity on each frame, simulating air resistance or friction. Set via. Drag is multiplicative and reduces velocity gradually; it is distinct from friction (which acts at contact surfaces in Matter).

Dynamic Body
An Arcade Physics body that moves, is affected by gravity and velocity, and participates in collision resolution with other bodies. Contrasted with Static Body, which never moves.

E.

Elastic Collision (see Bounce)

Emitter (see Particle Emitter)

Event Emitter
Phaser's internal publish/subscribe system built on Node.js style EventEmitter semantics. Every Scene, Game Object, and many managers extend Phaser.Events.EventEmitter. Subscribe with, unsubscribe with, fire with. Phaser also provides a global EventEmitter at this.game.events.

F.

Frame
A rectangular region within a texture (or spritesheet) representing one image. Frames are identified by index (number) or name (string in an atlas). A Sprite displays one frame at a time; animations sequence through frames over time.

FrameRate
The playback speed of an animation, expressed in frames per second. Set in the animation config as. Higher values play the animation faster. Independent of the game's rendering frame rate.

FIT (Scale Mode)
A Scale Manager mode that scales the game canvas up or down uniformly to fit inside the browser window while preserving the aspect ratio, possibly leaving letterbox/pillarbox bars. One of several modes; see also RESIZE. Verify exact mode names in current Phaser Scale Manager docs.

G.

Game (Phaser.Game)
The root object of a Phaser application. Created with. It owns the renderer, the SceneManager, the input manager, and all other global systems. Typically instantiated once when your page loads.

Game Config
A plain JavaScript object passed to that configures the renderer type, canvas dimensions, background colour, physics system, scale mode, scene list, and more. Key fields include type, width, height, backgroundColor, scene, physics, and scale.

Game Loop
The central heartbeat of the engine: a recurring cycle (tied to requestAnimationFrame) that calls update then render on every active Scene each frame. Phaser targets 60 fps by default but adapts to the display's refresh rate. The game loop also fires the step event on this.game.events each tick.

GameObjectCreator (this.make)
A factory accessed as this.make inside a Scene that creates Game Objects without automatically adding them to the Scene's display list or update list. Use this.make when you want to construct an object, configure it, and decide later (or never) whether to display it.

GameObjectFactory (this.add)
A factory accessed as this.add inside a Scene that creates a Game Object and immediately adds it to the Scene's display list. The most common way to create Images, Sprites, Text, Graphics, etc.

GameObject
The base class for all renderable and interactive things in a Scene: Images, Sprites, Text, Graphics, Particles, etc. Provides common properties (x, y, depth, alpha, visible) and methods shared across all object types.

Graphics
A Game Object  that lets you draw shapes imperatively using a Canvas like API (fillRect, strokeCircle, lineTo, etc.). Useful for debug overlays and procedural shapes. Each draw command re renders the object, so complex Graphics objects can be slow; consider RenderTexture for static content.

Gravity
A constant acceleration applied to physics bodies each frame, pulling them in a direction (typically downward). In Arcade Physics, world gravity is set in the config (physics.arcade.gravity) and can be overridden per body. In Matter Physics, gravity is a world setting.

Group
A container that manages a collection of Game Objects and optionally a pool of inactive/active objects for reuse. Created with. Groups can apply batch operations (setVelocity, setAlpha, etc.) to all children and integrate with the physics system as a StaticGroup or physicsGroup.

H.

HTML5 Canvas (see Canvas Renderer)

I.

Image
The simplest visual Game Object: a single static texture frame with no animation. Created via. Use Image for non animated assets (backgrounds, UI elements); use Sprite when you need animation or interactive frame control.

Input Manager
The global system (this.input) that tracks pointer (mouse/touch), keyboard, and gamepad events and routes them to registered Game Objects. Coordinates are automatically translated between screen space and world/camera space.

Interactive (setInteractive)
Calling registers the object with the Input Manager so it can receive pointer events (pointerdown, pointerup, pointerover, pointerout, pointermove). Pass a hit area shape as an argument if the default bounding box is insufficient.

J.

JSON Loader
loads a JSON file into the cache. Retrieved later with. Used for level data, dialogue trees, config, or any structured data your game needs at runtime.

K.

Key
An object (Phaser.Input.Keyboard.Key) representing a single keyboard key. Created by. Exposes isDown, isUp, justDown, and justUp properties for polling style input checks in update.

Keyboard Plugin
The input sub system (this.input.keyboard) that handles all keyboard interaction. Provides createCursorKeys, addKey, addKeys, and events like keydown and keyup. Can be disabled in the Game config if keyboard input is not needed.

L.

Layer (see Tile Layer)

Lerp (see Camera Follow / Lerp)

Lifecycle (see Scene Lifecycle)

Loader
The asset loading system (this.load) available inside a Scene's preload method. Exposes methods for every supported asset type (image, audio, tilemapTiledJSON, spritesheet, atlas, etc.). Phaser batches and executes all queued loads before create is called, showing a loading bar if you configure one.

localStorage Save
Browser native key value storage (window.localStorage) commonly used in Phaser games to persist high scores, settings, and progress between sessions. Not part of Phaser itself, you use the standard Web Storage API directly. Data is stored as strings, so serialize objects with JSON.stringify / JSON.parse. Mobile WebViews and Electron also support localStorage.

M.

Matter Physics
The full rigid body physics engine bundled with Phaser, based on the Matter.js library. Supports arbitrary convex/concave polygon bodies, joints, constraints, sleeping bodies, and accurate collision normals. More powerful but more CPU intensive than Arcade Physics. Enabled via in the Game config.

Matter World
The simulation container in Matter Physics (this.matter.world). Manages all Matter bodies and constraints, runs the simulation step each frame, and exposes settings for gravity, bounds, and debug rendering.

N.

Nine Slice
A scaling technique for UI panels where the texture is divided into 9 regions (corners, edges, center) so corners remain pixel perfect while the center stretches. Phaser supports this via NineSlice Game Object introduced in recent versions, check current docs for availability.

O.

Object Layer
A layer in a Tiled map that contains objects (rectangles, polygons, points, tiles used as object stamps) rather than tile data. Used to mark spawn points, trigger zones, or enemy placements. Accessed in Phaser via.

Object Pooling
A performance pattern where a fixed set of Game Objects is created upfront, and "fired" objects are deactivated (set inactive/invisible) rather than destroyed. When a new object is needed, an inactive one is reactivated. Reduces garbage collection pauses. Implemented in Phaser via Group with createMultiple and get / killAndHide.

Origin / Anchor
A normalized point (0, 1 in each axis) relative to a Game Object's width and height that defines its local pivot for positioning, rotation, and scaling. Default is, the center. Set via. places the origin at the top left corner.

Overlap
An Arcade Physics check  that fires the callback when two bodies intersect, without separating them. Use for pickups, triggers, or hit detection where you want to detect contact but not block movement.

P.

Particle Emitter
A system for spawning large numbers of lightweight visual particles (sparks, smoke, confetti, etc.). Created via in Phaser 3.60+. Config controls emission rate, lifespan, speed, scale, alpha, gravity, and many other properties. Emitters are highly optimized and batch rendered.

Physics Group
A Group where each child automatically has a physics body attached. Created with (Arcade) or (Matter). Colliders and overlaps can reference the entire group rather than individual objects.

Pixel Art Mode
Setting in the Game config disables texture smoothing (antialiasing) so that nearest neighbor sampling is used, preserving sharp pixel edges. Also enables canvas pixel rounding. Essential for pixel art games.

Pipeline (WebGL Pipeline)
A named WebGL shader program and its render state used by the WebGL renderer. The default pipeline renders textured quads. Custom pipelines can implement post processing effects (glitch, bloom, CRT scanlines) and are assigned to Game Objects via setPostPipeline or setPipeline. Check current Phaser Pipeline docs for the correct API.

Pointer / Input Events
Events fired by mouse clicks, touch taps, or stylus input. Interactive Game Objects emit pointerdown, pointerup, pointermove, pointerover, pointerout, and pointerdrag. The pointer argument passed to callbacks exposes worldX, worldY, and button state. Access globally via.

Preload (lifecycle method)
The first lifecycle method called in a Scene. Queue all asset loads here using methods. Phaser will not advance to create until all queued loads complete. Do not create Game Objects in preload.

Preloader Scene
A dedicated Scene (commonly called Preloader or Boot) whose sole job is loading assets for other scenes. It typically shows a progress bar and then launches the next scene via once loading is complete. Keeps the main game scene clean of loading logic.

R.

Registry
A global key value store (this.registry, backed by game.registry) shared across all Scenes. Used to pass data between Scenes without coupling them. The registry also emits changedata events so Scenes can react to value changes.

RenderTexture
A Game Object that acts as an off screen canvas you can draw other objects onto once, then display as a texture. Useful for baking complex static backgrounds or building a custom render surface. Created via.

Renderer (WebGL/Canvas)
The system responsible for drawing every frame to the screen. Phaser supports two renderers: WebGL (hardware accelerated, supports custom shaders and post processing) and Canvas (CPU based 2D drawing API). Selected via the type field in the Game config. Most features work on both, but some advanced effects are WebGL only.

RESIZE (Scale Mode)
A Scale Manager mode that resizes the game canvas to fill the browser window exactly, changing the game's logical resolution to match. This means the amount of world visible changes as the window resizes, unlike FIT which keeps logical resolution constant. Verify exact behaviour and mode name in current Phaser Scale Manager docs.

S.

Scale Manager
The system (this.scale) that manages the relationship between the game's logical (design) resolution and the actual browser window or device screen. Handles device pixel ratio, orientation changes, fullscreen, and the various scale modes (FIT, RESIZE, NONE, etc.). Configured via the scale block in the Game config.

Scene
The primary organizational unit in Phaser. A Scene is a self contained module with its own display list, update loop, cameras, physics world, and input handlers. Games are composed of multiple Scenes (menus, gameplay, UI overlays) that can run simultaneously or be swapped. A Scene class implements preload, create, and update.

Scene Lifecycle
The sequence of events a Scene goes through: init (receives data) becomes preload (load assets) becomes create (build world) becomes update (frame loop) becomes shutdown / destroy. Phaser also fires events on the Scene's event emitter for each transition (, etc.) that you can hook into for cleanup.

SceneManager
The global manager (this.scene) that orchestrates all Scenes: starting, stopping, pausing, resuming, sleeping, and waking Scenes. Also handles scene layering (which Scene renders on top) and data passing between Scenes. Common methods: start, stop, pause, resume, launch, sleep, wake, get.

ScenePlugin (this.scene)
Inside a Scene, this.scene is a ScenePlugin instance that proxies commands to the global SceneManager for the current Scene. It adds convenience so you can call rather than accessing the manager directly.

setInteractive (see Interactive)

Sound Manager
The global audio system (this.sound). Manages playback of loaded audio assets across all scenes, handles the audio context unlock gesture, and provides volume/mute controls at the global level. Per sound control is handled on the Sound object returned by.

Sprite
A Game Object that displays a texture frame and supports animation playback. The most common interactive Game Object. Created via. Provides, and animation event callbacks.

Spritesheet
A single image containing a grid of uniformly sized frames. Loaded with. Phaser auto generates frame indices (0, 1, 2.) by slicing the image into rows and columns. Used to define animations.

State Machine
A design pattern (not a built in Phaser class) for managing game object behaviour by tracking a current state (idle, walk, jump, attack) and defining legal transitions between states. Commonly implemented as a plain JS class or using a community library. Essential for complex enemy AI and player controllers.

Static Body
An Arcade Physics body that never moves and is never affected by gravity or collisions pushing it. Used for platforms, walls, and terrain. Created via or. Cheaper than Dynamic bodies; must be manually repositioned if you do move it, and called to refresh.

T.

Text
A Game Object that renders a string using the browser's Canvas 2D text API. Created via. Flexible but creates a new texture each time the string changes. For high performance HUDs with many updates, prefer BitmapText.

Texture
An image uploaded to the GPU (in WebGL) or held in memory (in Canvas). Every loaded image, spritesheet, or atlas produces a Texture in the TextureManager. Game Objects reference textures by key. Textures contain one or more Frames.

Texture Atlas
A single image containing many sub images packed efficiently, accompanied by a JSON descriptor that names each region. Loaded with. Tools like TexturePacker or Shoebox generate atlases. Atlases are the primary way to reduce draw call breaks, objects sharing an atlas batch together.

TextureManager
The global manager (this.textures) that stores all loaded textures and frames. Provides methods to create textures programmatically, add frames, and retrieve them. Rarely accessed directly in normal game code.

Tiled
A popular, free, open source tile map editor (mapeditor.org). Produces (XML) or JSON format tile maps. Phaser has first class support for the Tiled JSON format via. Use the Tiled JSON export (not TMX) for Phaser.

Tile Layer
A layer in a Tiled map that holds a grid of tile indices referencing a Tileset. In Phaser, created as a TilemapLayer via. Supports Arcade Physics collision via or similar.

Tilemap
A 2D grid of tile references used to build levels. Loaded from Tiled JSON with. The Tilemap object manages multiple Tile Layers and Object Layers, and handles coordinate conversion between tile space and world space.

Tileset
A texture containing individual tile images referenced by index. Added to a Tilemap with. A map can use multiple tilesets.

Timeline
A Phaser object (available in recent versions) that sequences multiple Tweens, function calls, and delays into a single coordinated chain. Cleaner than nesting onComplete callbacks. Check current Phaser docs for the Timeline API.

Tint
A colour applied multiplicatively to a Game Object's texture pixels, tinting them toward the given colour. Set via (red tint) or with per corner tints for gradient effects. Set clearTint to remove.

TilemapLayer (see Tile Layer)

Transform
The combined position (x, y), rotation (angle/rotation), and scale (scaleX, scaleY) properties of a Game Object. Phaser computes a world transform matrix from these for rendering and physics queries.

Tween
An animation of one or more numeric properties of a Game Object over time, with configurable easing, duration, delay, yoyo, and repeat. Created with. Tweens are managed by the TweenManager (this.tweens) and do not require manual update calls.

TweenManager
The Scene level manager (this.tweens) that creates, tracks, and updates all Tweens. Tweens are automatically removed when complete. Also provides for sequential tweens and in newer versions.

U.

Update (lifecycle method)
The per frame lifecycle method called on a Scene every game loop tick after rendering setup. Receives time (total elapsed ms) and delta (ms since last frame) arguments. All game logic that must run continuously, movement, input polling, AI, belongs here.

Update List
A secondary list (alongside the display list) that tracks which Game Objects have an update method and should receive per frame calls. Objects added via this.add that implement preUpdate are automatically managed here.

V.

Velocity
The speed and direction of a physics body per second, expressed as a 2D vector. Set with or /. Velocity is integrated into position each frame by the physics world.

Visible
A boolean property on every Game Object controlling whether it is drawn. hides the object without removing it from the display list or stopping its physics. Toggling visibility is cheaper than adding/removing from the scene.

W.

WebGL Renderer (see Renderer)

World Bounds
A rectangular boundary set on the Arcade Physics world. When is called on a body, the body will collide and not pass outside this rectangle. Bounce applies at world bounds just as with object colliders.

X.

XML Bitmap Font (see Bitmap Font)

Y.

Yoyo
A Tween option  that causes the tween to play forward, then reverse back to the start, before completing. Combine with for an infinitely looping ping pong animation without manually reversing property values.

Z.

Z Order (see Depth)

Zone
A transparent, non rendered Game Object with a defined rectangular (or custom shape) area, used purely for input hit testing or as an invisible trigger region. Created via. Call setInteractive on it to receive pointer events over that area without any visible graphic.

Last reviewed: June 2026. API details may change, always cross reference with the official Phaser docs at phaser.io/docs.
