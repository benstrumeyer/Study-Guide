# Tilemaps, Cameras, and Audio
> **Real worlds, real sound**: Build a level from a Tiled map, follow the player with a bounded camera, and play music plus sound effects while handling the browser's audio gate.

**Tier:** Advanced  ·  **Lesson handle:** Load a Tiled map with a collision layer, spawn the player from an object layer, make the camera follow the player within map bounds, and play looping music plus a collision/jump sound effect.

---

## Intuition

Up through Lesson 6 your game worlds were either empty canvases or hand-placed sprites. That works for a menu or a minigame, but the moment you want a real level — platforms, walls, open sky, hidden passages — you hit a wall. Placing every tile by hand in JavaScript is like laying a floor by writing the position of each individual tile in a spreadsheet. It is technically possible and completely impractical.

The answer is a **tilemap**: a grid of integers where each number is an index into a tileset image. You author the layout in a dedicated editor (Tiled), export a JSON file, and Phaser reconstitutes the grid into a rendered layer at runtime. The JSON is data; the art is a texture atlas of uniform squares. Together they are compact, fast, and endlessly reusable.

Think of it like this: a tilemap is a city blueprint. The blueprint is a tiny file of instructions. The tileset is the single photograph of every building type. Phaser is the construction crew that reads the blueprint and builds the city from copies of those buildings, cheaply, every frame.

Cameras work the same way your eye works: there is the world, and there is what you can currently see. When you walk forward, the world does not move — your view does. Phaser's camera is that view. You attach it to the player and the camera tracks them, framing only the slice of the map that fits on screen. You set bounds so the camera does not scroll off the edge of the map into empty space.

Audio is conceptually simple — load a file, play it — but browsers have one hard rule: sound cannot play until the user has interacted with the page. This is not a Phaser quirk. It is a platform constraint. Phaser wraps it cleanly, but you must understand it to avoid the silence bug that bites every first-time Phaser developer.

---

## What's Actually Happening

### Tilemaps under the hood

Phaser's tilemap system has three distinct layers of concepts that beginners collapse into one:

1. **The `Tilemap` object** — the parsed representation of your JSON file. It knows the grid dimensions, tile size, layer names, object layers, and properties. It is purely data; it renders nothing.

2. **A `Tileset`** — the association between a name (matching one referenced in your JSON) and a loaded texture key. You call `map.addTilesetImage(tilesetName, textureKey)` to wire them together.

3. **A `TilemapLayer`** (formerly `StaticTilemapLayer` / `DynamicTilemapLayer` — the nomenclature merged in Phaser 3.50+) — an actual game object you add to the scene's display list. It reads the map data and the tileset, and draws the grid to a WebGL render texture. This is what the display list and physics engine interact with.

When you call `map.createLayer('Ground', tileset, 0, 0)` Phaser rasterizes the layer into a batch of tile quads. It is very fast because all tiles in one layer share a single draw call.

**Collision by tile property** is the recommended approach: in Tiled you set a boolean custom property `collides: true` on specific tile types (or whole tile index ranges). When you call `layer.setCollisionByProperty({ collides: true })`, Phaser walks the layer and marks each tile whose `collides` property is truthy as a physics obstacle. The alternative, `setCollisionByExclusion`, marks everything *except* a list of indices, which is useful if most tiles should block.

### Object layers

Tiled supports placing named objects anywhere on the map — points, rectangles, and polygons with arbitrary custom properties. When you load the map JSON, these become accessible as plain JavaScript objects via `map.getObjectLayer('layerName').objects`. Each object has `x`, `y`, `width`, `height`, `name`, `type`, and a `properties` array. You convert them into sprites or other game objects yourself. This is how you place player spawn points, enemy waypoints, item pickups, and trigger zones in data rather than code.

A single point object exported from Tiled, before you touch it, looks like this:

```json
{
  "id": 7,
  "name": "PlayerSpawn",
  "type": "spawn",
  "x": 128,
  "y": 416,
  "width": 0,
  "height": 0,
  "properties": [
    { "name": "facing", "type": "string", "value": "right" }
  ]
}
```

### Camera system

Phaser maintains a `CameraManager` at `this.cameras`. The default camera, `this.cameras.main`, covers the full canvas. Key behaviors:

- **`camera.startFollow(gameObject, roundPixels, lerpX, lerpY)`** — the camera moves so the target stays centered. `roundPixels` snaps to integer positions to prevent sub-pixel shimmer on pixel-art games. `lerpX`/`lerpY` are values between 0 and 1: 1 = instant snap, 0.1 = smooth lag. Smooth lag makes the camera feel like it has weight.
- **`camera.setBounds(x, y, width, height)`** — clamps the camera viewport to a rectangle. You pass the map's pixel width and height so the camera never shows beyond the map edge.
- **`camera.setDeadzone(width, height)`** — the player can move within a central rectangle without the camera moving. The camera only scrolls once the player pushes past the deadzone boundary. This is how most classic platformers feel.
- **`camera.setZoom(value)`** — scales the viewport. Values above 1 zoom in; below 1 zoom out.
- **Effects** — `camera.shake(duration, intensity)`, `camera.flash(duration, color)`, `camera.fade(duration, color)` are built-in tweened effects useful for hits, transitions, and death sequences.

Multiple cameras (split-screen, minimaps) are added via `this.cameras.add(x, y, width, height)`. Each camera independently follows, bounds, and renders — but they share the same scene world.

### Sound manager

`this.sound` is the scene's access point to Phaser's `SoundManager`. Each sound you load in preload becomes a `BaseSound` (WebAudio or HTML5Audio depending on browser support). Key API surface:

- **`this.sound.add(key, config)`** — creates a sound object. Config can include `{ loop: true, volume: 0.5 }`.
- **`sound.play()`** / **`sound.stop()`** / **`sound.pause()`** — self-explanatory.
- **`this.sound.play(key, config)`** — fire-and-forget shorthand that creates and plays in one call. Good for one-shot effects.
- **Audio sprites** (`this.load.audioSprite`) let you pack many short sounds into one file with a JSON timing manifest, reducing HTTP requests. The manifest names each cue and gives its start/end offset in seconds within the shared file:

```json
{
  "resources": ["assets/audio/sfx.ogg", "assets/audio/sfx.mp3"],
  "spritemap": {
    "jump": { "start": 0.0, "end": 0.6, "loop": false },
    "coin": { "start": 0.8, "end": 1.1, "loop": false }
  }
}
```

**The browser unlock requirement** is the most important thing to understand. Modern browsers block audio autoplay until the user interacts with the page (a click, keypress, or touch). Phaser detects this state and queues any sound played before unlock. When the user first interacts, Phaser's `SoundManager` resumes the `AudioContext` and flushes the queue. For background music you typically want to explicitly wait for the first input rather than fire-and-forget, or listen for `this.sound.once('unlocked', ...)` to know the context is live. The simplest pattern is to start music in a `pointerdown` callback on your first scene, or to use Phaser's built-in unlock mechanism and accept that on some browsers the first bar of music may be skipped silently.

---

## The Workflow (copy this)

### Prerequisites

- Tiled (free, open source) installed. Create a new map with at least two tile layers: one named `Ground` (collidable tiles) and one named `Decoration` (non-collidable). Add one object layer named `Objects`. Place a Point object named `PlayerSpawn` on it.
- Export the map as **Tiled JSON** (not TMX). Save as `assets/tilemaps/level1.json`.
- A tileset PNG saved alongside it. The tileset name in Tiled must match what you pass to `addTilesetImage`.
- In Tiled's tile editor, set a custom boolean property `collides: true` on all solid tile types.
- Two audio files: `assets/audio/music.mp3` (or .ogg for broader support) and `assets/audio/jump.wav`.
- A player spritesheet from earlier lessons, or a simple rectangle for prototyping.

### Step 1 — Preload everything in the Preloader scene (or Boot)

```javascript
preload() {
  // Tilemap JSON
  this.load.tilemapTiledJSON('level1', 'assets/tilemaps/level1.json');

  // Tileset image — key must match what you pass to addTilesetImage
  this.load.image('tiles', 'assets/tilemaps/tileset.png');

  // Player spritesheet (from L04)
  this.load.spritesheet('player', 'assets/player.png', {
    frameWidth: 32,
    frameHeight: 48
  });

  // Audio
  // Providing both mp3 and ogg lets Phaser pick what the browser supports
  this.load.audio('music', [
    'assets/audio/music.mp3',
    'assets/audio/music.ogg'
  ]);
  this.load.audio('jump', 'assets/audio/jump.wav');
}
```

Always provide at least two audio formats. MP3 is universally supported today, but OGG offers better quality at smaller sizes and is the right fallback for completeness.

### Step 2 — Create the map and layers

```javascript
create() {
  // 1. Parse the JSON into a Tilemap object
  const map = this.make.tilemap({ key: 'level1' });

  // 2. Associate the texture with the tileset name used in Tiled
  const tileset = map.addTilesetImage('MyTileset', 'tiles');
  //                                   ^ name in Tiled  ^ texture key in Phaser

  // 3. Create renderable layers
  const groundLayer = map.createLayer('Ground', tileset, 0, 0);
  const decorLayer  = map.createLayer('Decoration', tileset, 0, 0);

  // 4. Mark tiles with collides:true property as physics obstacles
  groundLayer.setCollisionByProperty({ collides: true });

  // Store map reference for camera bounds later
  this.map = map;
  this.groundLayer = groundLayer;
}
```

### Step 3 — Spawn the player from the object layer

```javascript
// Inside create(), after layers are created

const objectLayer = map.getObjectLayer('Objects');
const spawnPoint = objectLayer.objects.find(o => o.name === 'PlayerSpawn');

// Tiled stores object origin at bottom-left by default for point objects;
// spawnPoint.x and spawnPoint.y are in map pixel coordinates
this.player = this.physics.add.sprite(spawnPoint.x, spawnPoint.y, 'player');
this.player.setCollideWorldBounds(false); // map bounds, not world bounds
this.player.setBounce(0.1);
```

### Step 4 — Add physics collider between player and ground

```javascript
this.physics.add.collider(this.player, this.groundLayer);
```

This is the same collider call from Lesson 5. The `TilemapLayer` is a valid physics body target — Phaser handles the tile-body matching internally.

### Step 5 — Set up the camera

```javascript
const { widthInPixels, heightInPixels } = this.map;

// Main camera follows the player
this.cameras.main.startFollow(this.player, true, 0.1, 0.1);
//                                          ^      ^    ^ lerp values for smooth follow
//                             roundPixels -+

// Clamp camera to map dimensions
this.cameras.main.setBounds(0, 0, widthInPixels, heightInPixels);

// Optional: set world physics bounds to match map
this.physics.world.setBounds(0, 0, widthInPixels, heightInPixels);

// Optional deadzone — player can move 100px before camera catches up
this.cameras.main.setDeadzone(100, 60);
```

### Step 6 — Wire up audio

```javascript
// Background music — created once, looped
this.music = this.sound.add('music', { loop: true, volume: 0.4 });

// The browser may not allow audio until first gesture.
// Option A: play immediately (works post-gesture; may be silently dropped before)
this.music.play();

// Option B: explicit unlock listener (more reliable for music)
if (this.sound.locked) {
  this.sound.once('unlocked', () => {
    this.music.play();
  });
} else {
  this.music.play();
}

// Jump sound — fire-and-forget
this.jumpSound = this.sound.add('jump', { volume: 0.7 });
```

### Step 7 — Trigger sounds from gameplay events

```javascript
// Inside update(), or wherever jump logic lives:
update() {
  const cursors = this.input.keyboard.createCursorKeys();

  if (cursors.up.isDown && this.player.body.blocked.down) {
    this.player.setVelocityY(-500);
    this.jumpSound.play();
  }
}
```

### Step 8 — Camera effects for feedback

```javascript
// On taking damage:
this.cameras.main.shake(200, 0.005);

// On entering a new zone (fade transition):
this.cameras.main.fade(300, 0, 0, 0); // fade to black in 300ms

// On picking up a power-up:
this.cameras.main.flash(150, 255, 255, 255); // white flash
```

---

## Produce the Artifact

Below is a complete, runnable `GameScene` that ties every piece together. It assumes your preloader has already run and a `BootScene` → `PreloadScene` → `GameScene` flow is in place (see Lesson 6).

```javascript
// src/scenes/GameScene.js

export default class GameScene extends Phaser.Scene {
  constructor() {
    super({ key: 'GameScene' });
  }

  create() {
    // ── TILEMAP ──────────────────────────────────────────────────────────
    const map      = this.make.tilemap({ key: 'level1' });
    const tileset  = map.addTilesetImage('MyTileset', 'tiles');

    // Render order matters: layers added first draw behind layers added later
    const bgLayer     = map.createLayer('Background', tileset, 0, 0);
    const groundLayer = map.createLayer('Ground',     tileset, 0, 0);
    const decorLayer  = map.createLayer('Decoration', tileset, 0, 0);

    // Only Ground collides
    groundLayer.setCollisionByProperty({ collides: true });

    // ── SPAWN PLAYER FROM OBJECT LAYER ───────────────────────────────────
    const spawnPoint = map
      .getObjectLayer('Objects')
      .objects
      .find(o => o.name === 'PlayerSpawn');

    this.player = this.physics.add.sprite(
      spawnPoint.x,
      spawnPoint.y,
      'player'
    );
    this.player.setBounce(0.05);

    // ── PHYSICS ──────────────────────────────────────────────────────────
    this.physics.world.setBounds(0, 0, map.widthInPixels, map.heightInPixels);
    this.player.setCollideWorldBounds(true);
    this.physics.add.collider(this.player, groundLayer);

    // ── CAMERA ───────────────────────────────────────────────────────────
    this.cameras.main
      .setBounds(0, 0, map.widthInPixels, map.heightInPixels)
      .startFollow(this.player, true, 0.12, 0.12)
      .setDeadzone(80, 50);

    // ── INPUT ─────────────────────────────────────────────────────────────
    this.cursors = this.input.keyboard.createCursorKeys();

    // ── AUDIO ─────────────────────────────────────────────────────────────
    this.jumpSound = this.sound.add('jump', { volume: 0.6 });

    this.music = this.sound.add('music', { loop: true, volume: 0.35 });
    if (this.sound.locked) {
      this.sound.once('unlocked', () => this.music.play());
    } else {
      this.music.play();
    }

    // Decorations drawn on top of the player
    decorLayer.setDepth(10);

    // ── ANIMATIONS (defined elsewhere or inlined) ─────────────────────────
    // Assumes animations 'walk', 'idle', 'jump' were registered in PreloadScene
  }

  update() {
    const { left, right, up } = this.cursors;
    const onGround = this.player.body.blocked.down;
    const speed    = 200;

    // Horizontal movement
    if (left.isDown) {
      this.player.setVelocityX(-speed);
      this.player.setFlipX(true);
      if (onGround) this.player.anims.play('walk', true);
    } else if (right.isDown) {
      this.player.setVelocityX(speed);
      this.player.setFlipX(false);
      if (onGround) this.player.anims.play('walk', true);
    } else {
      this.player.setVelocityX(0);
      if (onGround) this.player.anims.play('idle', true);
    }

    // Jump
    if (up.isDown && onGround) {
      this.player.setVelocityY(-520);
      this.player.anims.play('jump', true);
      this.jumpSound.play();
    }
  }
}
```

This is the minimal viable game world. Every concept introduced above is present and doing real work. From here you extend by adding more object types from the object layer, more audio events, and more camera effects.

---

## Pitfalls

### 1. Tileset name mismatch — "Cannot read properties of undefined"

**Symptom:** The layer renders blank or Phaser throws on `createLayer`.

**Cause:** The first argument to `map.addTilesetImage(name, key)` must exactly match the tileset name as it appears in your Tiled JSON's `tilesets[].name` field. Open your exported JSON and check the string verbatim — capitalization matters.

**Fix:** Copy-paste the name from the JSON file. Never type it from memory.

---

### 2. Tiles collide but the player falls through

**Symptom:** Physics collider is registered but the player sinks into the ground.

**Cause A:** You forgot `groundLayer.setCollisionByProperty(...)` or `setCollisionByExclusion(...)`. Without this call, the layer has no physics bodies even if you add a collider.

**Cause B:** The tiles do not have the `collides` property set in Tiled — you set it in your head but not in the editor.

**Fix:** In Tiled, open the Tileset Editor, select the solid tiles, and verify the `collides` property appears in the Properties panel. Then export fresh JSON and reload.

---

### 3. Camera shows black bars at map edges

**Symptom:** The camera scrolls past the map and reveals empty canvas.

**Cause:** `camera.setBounds` was not called, or the bounds dimensions do not match the map.

**Fix:**

```javascript
this.cameras.main.setBounds(0, 0, map.widthInPixels, map.heightInPixels);
```

Use `map.widthInPixels` and `map.heightInPixels` (Phaser-computed values) rather than manually multiplying tile count by tile size.

---

### 4. Music never plays (silent)

**Symptom:** No audio error, no exception, but music is silent.

**Cause:** The browser blocked autoplay and the `unlocked` event was never handled.

**Fix:** Use the pattern from Step 6 — check `this.sound.locked` and defer `play()` to the `unlocked` event. Alternatively, start music in a user gesture handler:

```javascript
this.input.once('pointerdown', () => {
  this.music.play();
});
```

---

### 5. Jump sound plays multiple times per jump

**Symptom:** A single spacebar tap triggers three or four overlapping sound instances.

**Cause:** `update()` runs 60 times per second. If your jump condition fires while the key is held down across multiple frames before `onGround` becomes false, the sound plays multiple times.

**Fix:** Use `Phaser.Input.Keyboard.JustDown(key)` for one-shot actions:

```javascript
const upJustPressed = Phaser.Input.Keyboard.JustDown(this.cursors.up);
if (upJustPressed && onGround) {
  this.player.setVelocityY(-520);
  this.jumpSound.play();
}
```

---

### 6. Decoration layer renders behind the player

**Symptom:** The player walks through a bush sprite on the Decoration layer and the bush is invisible behind them.

**Cause:** Display list order. Layers added before the player's `add.sprite` call are behind it.

**Fix:** Create the player first, then create the decoration layer — or call `decorLayer.setDepth(10)` (higher than the player's default depth of 0) after creating the player sprite.

---

### 7. Object layer objects have wrong coordinates

**Symptom:** Player spawns at map origin (0,0) or at a wildly wrong position.

**Cause A:** Tiled's coordinate origin for point objects is the top-left of the map, but some configurations export with an offset. Verify by checking `spawnPoint.x` and `spawnPoint.y` in the console.

**Cause B:** The Tiled map uses a pixel origin that includes a margin or offset tile. Most maps start at (0, 0), so this is rare but possible.

**Fix:** `console.log(objectLayer.objects)` and inspect the raw values before using them.

---

### 8. Lerp value makes the camera feel laggy or jittery

**Symptom:** Camera either snaps instantly (lerpX/lerpY = 1) or trails so far behind the player feels disconnected (values close to 0).

**Rule of thumb:** Start with `0.1` to `0.15` for a platformer. Fast-paced action games go toward `0.2`–`0.3`. Puzzle or slow exploration games go toward `0.05`. Tweak in small increments.

---

## Terms Used

**Tilemap** — A data structure mapping a 2D grid of integer indices to tile images. In Phaser, parsed from a Tiled JSON export via `this.make.tilemap`.

**Tileset** — The image (and optional data) that backs a tilemap. Each tile index points to a sub-rectangle of the tileset image.

**TilemapLayer** — A renderable Phaser game object that draws one layer from a tilemap. It can have a physics body representing its collidable tiles.

**Object Layer** — A Tiled layer type for placing named freeform objects (points, rectangles, polygons) with custom properties. Phaser exposes these as plain JavaScript objects via `map.getObjectLayer(name).objects`.

**`setCollisionByProperty`** — A `TilemapLayer` method that marks tiles matching given custom property values as physics obstacles. The most explicit and maintainable collision setup approach.

**`setCollisionByExclusion`** — Marks all tiles as collidable except a specified list of indices. Useful when nearly all tiles in a layer should block.

**Camera** — Phaser's view into the game world. The default camera is `this.cameras.main`. Multiple cameras can coexist for split-screen or minimap effects.

**`startFollow`** — Attaches the camera to a target game object so it moves to keep the target visible.

**`setBounds`** — Constrains camera scrolling to a rectangle, preventing it from showing beyond the defined area.

**`setDeadzone`** — Defines a central rectangle within the camera viewport; the camera only scrolls when the follow target leaves this rectangle.

**Lerp (linear interpolation)** — In camera follow, a value (0–1) controlling how fast the camera moves toward the target each frame. Lower values produce smoother, more cinematic follow; higher values are snappier.

**Camera Effects** — Built-in camera animations: `shake`, `flash`, `fade`, `pan`, and `zoomTo`. All are tweened and take duration/callback arguments.

**SoundManager** — Phaser's `this.sound` system managing all audio instances. Abstracts WebAudio API vs HTML5Audio fallback.

**Audio unlock** — The browser-enforced requirement that audio can only start after a user gesture. Phaser detects the locked state via `this.sound.locked` and emits `unlocked` when the AudioContext resumes.

**Audio Sprite** — A single audio file containing multiple named cues defined by a timing JSON manifest. Reduces HTTP requests for many short sounds.

**`loop`** — A sound config property (`{ loop: true }`) that causes the sound to restart automatically when it ends.

---

## Going Deeper

**Tiled features you have not touched yet:** Multiple tilesets in one map, animated tiles (Tiled can define per-tile frame animations that Phaser 3 supports natively), hexagonal and isometric map types, and Tiled's template objects for placing reusable prefab objects.

**Camera depth and ignore lists:** A camera can be told to ignore specific game objects via `camera.ignore(gameObject)`. This is how you build a UI layer that stays fixed on screen while the world scrolls — the HUD game objects are ignored by the main camera and rendered exclusively by a second, fixed camera.

**Spatial audio:** Phaser's `setPosition` / `setPan` / `setRate` on a sound instance gives you basic spatial cues. For full 3D positional audio you would reach into the WebAudio API directly, or use a wrapper library.

**The `unlocked` event and mobile:** On mobile browsers especially, audio unlock is not guaranteed on the first touch if the touch triggered a scene transition. Test unlock behavior on real devices, not just desktop Chrome.

**Next rung — Lesson 8 (Asset Pipeline and Game State Architecture):** Now that your game world is real, your asset list grows fast. Lesson 8 shows you how to build a grown-up preloader with a progress bar, organize assets by scene, and draw clean ownership boundaries between entity state, scene state, and global state — so the game stops being a pile of loose variables and becomes a system you can reason about.
