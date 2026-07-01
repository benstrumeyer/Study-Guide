# Spritesheets, Atlases, and Animation
> **Sprites come alive**: Slice image sheets into named frame sequences and drive them from a single global animation manager — so every object plays the right clip at the right moment.

**Tier:** Novice  ·  **Lesson handle:** Import a walk-cycle spritesheet, define idle/walk/jump animations once globally, and play the correct one based on the input state from rung 3.

---

## Intuition

Imagine a flipbook. You draw a running figure across fifty pages: on page 1 the left foot is forward, on page 8 both feet are under the body, on page 16 the right foot is forward, and so on. To play the animation you thumb through the pages quickly. To pause it you just hold the book still. To play a different clip — say, a jump — you flip to a different range of pages.

A spritesheet is that flipbook, flattened into a single image file. Each "page" is a rectangular region of pixels called a **frame**. Phaser's job is to know where each frame lives on the sheet, cut it out at render time, and advance to the next one on schedule. You never actually move pixels around; the GPU just adjusts which rectangle of the texture it samples each frame.

The **AnimationManager** is the director who wrote the shooting script for every clip: "idle" plays frames 0–3 at 8 fps and loops forever; "walk" plays frames 4–11 at 12 fps and loops; "jump" plays frames 12–17 at 10 fps and does not loop. Each sprite on screen is an actor who follows the director's script — the clip definition lives in one place, but any number of sprites can perform it simultaneously and independently.

That global-definition / per-instance-playback split is the most important idea in this lesson. Get it wrong and you end up with duplicated config, mismatched frame ranges, and animations that stomp on each other.

---

## What's actually happening

### The texture cache and the frame registry

When you call `this.load.spritesheet(key, url, config)` in `preload()`, Phaser:

1. Downloads the image and stores the raw pixels in the **TextureManager** under the key you supply.
2. Registers a **FrameData** object that maps integer frame indices to pixel rectangles. For a spritesheet you supply `frameWidth` and `frameHeight` (and optionally `startFrame`, `endFrame`, `margin`, `spacing`) and Phaser computes the grid arithmetic. Frame 0 is top-left, frame 1 is one step right, and so on across each row before wrapping to the next.

A **texture atlas** does the same thing but the frame positions come from a JSON file instead of a grid formula. The JSON can name frames arbitrarily (`"player_walk_01.png"`, `"player_walk_02.png"`) and pack them non-uniformly, which is more space-efficient. You load it with `this.load.atlas(key, imageUrl, jsonUrl)`. Everything downstream — animations, `setFrame()`, `setTexture()` — works identically once the atlas is loaded.

### The AnimationManager

`this.anims` is a singleton owned by the `Game` instance, not by the scene. This is intentional: animations are data, not scene objects. A clip you define in `GameScene` is still available in `UIScene` and `MenuScene`. You define a clip once with `this.anims.create(config)` and Phaser stores it in a global map keyed by the string name you give it.

The config object the manager cares about:

```
{
  key: string,                  // the clip name, e.g. 'walk'
  frames: FrameConfig[],        // which frames, in order
  frameRate: number,            // target frames per second for this clip
  duration: number,             // alternative to frameRate: total ms for one pass
  repeat: number,               // -1 = infinite, 0 = play once, N = play N more times
  yoyo: boolean,                // if true, plays forward then backward
  repeatDelay: number,          // ms to wait between repeat passes
  showOnStart: boolean,         // show the sprite when play() is called
  hideOnComplete: boolean,      // hide it when the clip finishes
}
```

`frames` is almost always built with the helper `this.anims.generateFrameNumbers(key, options)` for spritesheets, or `this.anims.generateFrameNames(key, options)` for atlases. The helper returns the `FrameConfig[]` array so you don't have to type it by hand.

### Per-instance animation components

Every `Sprite` (and `Image`, though it can't animate) carries an **AnimationState** component at `sprite.anims`. This component is what you call `play()`, `stop()`, `pause()`, `resume()`, and `chain()` on. It holds the current clip reference, the current frame index within that clip, an elapsed timer, and the repeat counter. Two sprites playing the same clip have completely independent `AnimationState` instances — pausing one does not pause the other.

### The game loop's role

Each `update()` tick, Phaser calls `AnimationState.update(time, delta)` internally on every active sprite. It adds `delta` (milliseconds since last frame) to an accumulator. When the accumulator exceeds `1000 / frameRate` ms, the state advances to the next frame, resets the accumulator, and calls `setFrame()` on the underlying `GameObject` — which updates the texture crop rectangle the renderer will use. No pixel copying; just a different UV rectangle handed to the GPU.

### Flipping vs. separate left/right frames

Artists sometimes include mirrored frames in the sheet. More often they don't, relying on `sprite.setFlipX(true)` to mirror horizontally for free at the GPU level. `setFlipX` just negates the horizontal scale in the transform — it costs nothing extra and is the conventional approach. You choose the direction at play-time based on velocity or last-pressed direction.

---

## The workflow (copy this)

### Step 1 — Obtain or create a spritesheet

You need a PNG where every frame is the same pixel dimensions. Common free sources include itch.io asset packs and OpenGameArt. For prototyping, a 192×48 sheet with six 32×48 frames works fine — draw stick figures if you have to. Note the exact pixel dimensions of one frame before you write any code.

If you have a texture atlas (an image plus a JSON file in Phaser/TexturePacker format), the steps are nearly identical; just swap the load call and the frame helper.

### Step 2 — Load in preload()

```js
// Spritesheet: all frames are the same size, packed in a grid
this.load.spritesheet('player', 'assets/player.png', {
  frameWidth: 32,
  frameHeight: 48,
  // optional: margin: 1, spacing: 2  (for sheets with padding)
});

// Texture atlas: frames can be any size, positions from JSON
// this.load.atlas('player', 'assets/player.png', 'assets/player.json');
```

The key `'player'` is a string you choose. It must be unique within the TextureManager. Reusing a key for a different image silently overwrites the old one — name carefully.

### Step 3 — Define animations in create()

Define every clip once. The conventional place is early in `create()` before you create any sprites. If you have many clips, consider a dedicated method `createAnims()` you call from `create()`.

```js
create() {
  this.createAnims();
  // ... rest of create
}

createAnims() {
  // Idle: frames 0–3, loop forever
  this.anims.create({
    key: 'idle',
    frames: this.anims.generateFrameNumbers('player', { start: 0, end: 3 }),
    frameRate: 8,
    repeat: -1
  });

  // Walk: frames 4–11, loop forever
  this.anims.create({
    key: 'walk',
    frames: this.anims.generateFrameNumbers('player', { start: 4, end: 11 }),
    frameRate: 12,
    repeat: -1
  });

  // Jump: frames 12–17, play once (no repeat)
  this.anims.create({
    key: 'jump',
    frames: this.anims.generateFrameNumbers('player', { start: 12, end: 17 }),
    frameRate: 10,
    repeat: 0
  });
}
```

For a texture atlas you would write:

```js
this.anims.create({
  key: 'walk',
  frames: this.anims.generateFrameNames('player', {
    prefix: 'walk_',
    start: 1,
    end: 8,
    zeroPad: 2       // pads to walk_01, walk_02, ...
  }),
  frameRate: 12,
  repeat: -1
});
```

### Step 4 — Create the sprite and start its default animation

```js
this.player = this.add.sprite(400, 300, 'player');
this.player.play('idle');
```

`add.sprite` instead of `add.image` because sprites have the animation component. The second argument to `play()` can be `true` to ignore if the animation is already playing — more on that below.

### Step 5 — Switch animations in update() based on input

Carry forward the cursor keys from L03:

```js
update() {
  const cursors = this.cursors; // set up in create() via this.input.createCursorKeys()
  const onGround = this.player.body?.blocked?.down ?? true; // true if no physics yet

  if (cursors.up.isDown && onGround) {
    this.player.play('jump', true);
  } else if (cursors.left.isDown || cursors.right.isDown) {
    this.player.play('walk', true);
    this.player.setFlipX(cursors.left.isDown);
  } else {
    this.player.play('idle', true);
  }
}
```

The second argument `true` passed to `play()` is `ignoreIfPlaying`. Without it, every call to `update()` restarts the animation from frame 0, producing a frozen, flickering sprite. With it, Phaser only starts the clip if it is not already the active one. This is the single most common beginner mistake in Phaser animation.

### Step 6 — React to animation events

Listen on the sprite's `anims` component, not on a global emitter:

```js
// Fires once when a non-looping animation completes
this.player.on('animationcomplete', (anim, frame, sprite) => {
  if (anim.key === 'jump') {
    sprite.play('idle', true);
  }
});

// Fires each time a looping animation restarts from the beginning
this.player.on('animationrepeat', (anim, frame, sprite) => {
  console.log('walk cycle repeated');
});

// Fires on every frame advance — use sparingly (fires very frequently)
this.player.on('animationupdate', (anim, frame, sprite) => {
  // e.g. trigger a footstep sound on specific frames
  if (anim.key === 'walk' && frame.index === 5) {
    this.sound.play('footstep');
  }
});
```

Event names changed across Phaser major versions — verify against the current docs if you see silent failures. The pattern shown here matches Phaser 3's current API.

### Step 7 — Chain animations

`chain()` queues a clip to play automatically when the current one ends. Useful for entry/exit sequences:

```js
this.player.play('jump');
this.player.chain('idle'); // after jump finishes, idle begins automatically
```

`chain()` only triggers after a non-looping clip ends. Chaining after a `repeat: -1` clip has no effect.

---

## Produce the artifact

Below is a self-contained scene that demonstrates everything in this lesson. Drop it into a Phaser project that already has the loader wired up (see L01 for the game config scaffold). Replace the spritesheet path and frame dimensions with your actual asset.

```js
// scenes/GameScene.js
// Assumes a 'player.png' spritesheet at assets/player.png
// Frame layout: 32x48 px per frame, 18 frames total (cols x rows up to you)
//   frames 0–3:   idle
//   frames 4–11:  walk
//   frames 12–17: jump

export default class GameScene extends Phaser.Scene {
  constructor() {
    super({ key: 'GameScene' });
  }

  preload() {
    this.load.spritesheet('player', 'assets/player.png', {
      frameWidth: 32,
      frameHeight: 48
    });
  }

  create() {
    this.createAnims();

    // Create the sprite and start idling
    this.player = this.add.sprite(
      this.scale.width / 2,
      this.scale.height / 2,
      'player'
    );
    this.player.play('idle');

    // React when jump finishes
    this.player.on('animationcomplete', (anim, frame, sprite) => {
      if (anim.key === 'jump') {
        sprite.play('idle', true);
      }
    });

    // Footstep on frame 5 of walk
    this.player.on('animationupdate', (anim, frame, sprite) => {
      if (anim.key === 'walk' && frame.index === 5) {
        // this.sound.play('footstep');  // uncomment when you have the asset
        console.log('step');
      }
    });

    // Keyboard input (from L03)
    this.cursors = this.input.createCursorKeys();
  }

  createAnims() {
    // Guard: only define if not already defined (safe for hot-reload / scene restart)
    if (this.anims.exists('idle')) return;

    this.anims.create({
      key: 'idle',
      frames: this.anims.generateFrameNumbers('player', { start: 0, end: 3 }),
      frameRate: 8,
      repeat: -1
    });

    this.anims.create({
      key: 'walk',
      frames: this.anims.generateFrameNumbers('player', { start: 4, end: 11 }),
      frameRate: 12,
      repeat: -1
    });

    this.anims.create({
      key: 'jump',
      frames: this.anims.generateFrameNumbers('player', { start: 12, end: 17 }),
      frameRate: 10,
      repeat: 0          // play once
    });
  }

  update() {
    const { left, right, up } = this.cursors;

    // Simplified ground check — replace with body.blocked.down once physics is added
    const isJumping = this.player.anims.currentAnim?.key === 'jump'
                   && !this.player.anims.isPlaying === false;

    if (up.isDown && !isJumping) {
      this.player.play('jump', true);
    } else if (left.isDown || right.isDown) {
      this.player.play('walk', true);
      this.player.setFlipX(left.isDown);
    } else {
      this.player.play('idle', true);
    }
  }
}
```

**What to do:**

1. Plug in your actual spritesheet path and frame dimensions.
2. Open DevTools and confirm the texture loads (Network tab, no 404).
3. Press left/right: you should see the walk clip, sprite mirroring on left.
4. Press up: you should see the jump clip play once, then return to idle.
5. Open the Phaser Inspector browser extension (if you have it) to see the live `AnimationState` on the sprite.

---

## Pitfalls

### 1. Calling play() every update tick without ignoreIfPlaying

**Symptom:** The sprite appears to freeze, or flickers on a single frame.

**Cause:** `play('walk')` with no second argument resets the animation to frame 0 every time it is called. In a 60fps game, "walk" restarts sixty times per second — you never advance past the first frame.

**Fix:** Always pass `true` as the second argument: `play('walk', true)`. Or check `this.player.anims.currentAnim?.key !== 'walk'` before calling `play()`.

---

### 2. Wrong frame count or dimensions

**Symptom:** Frames look sliced wrong — you see parts of adjacent frames, or blank space, or the wrong character.

**Cause:** The `frameWidth` / `frameHeight` you passed to `load.spritesheet` doesn't match the actual pixel dimensions of a single frame in the image.

**Fix:** Open the image in an editor that shows pixel coordinates. Measure one frame precisely. Watch for sheets that include a margin (empty pixels around the whole sheet) or spacing (empty pixels between frames) — both `margin` and `spacing` are separate config properties.

---

### 3. Defining animations more than once

**Symptom:** A console warning like `"Animation with key 'walk' already exists"` appears on scene restart, and animations sometimes misbehave.

**Cause:** `this.anims.create()` is called every time the scene starts (every time you restart from a game-over, for instance), but the AnimationManager is global and persists across scene restarts.

**Fix:** Guard with `if (this.anims.exists('walk')) return;` before defining, or check `this.anims.exists(key)` per clip. A clean pattern is a `createAnims()` method that bails early if any of its keys already exist.

---

### 4. Using this.add.image instead of this.add.sprite

**Symptom:** `this.player.play is not a function` or `this.player.anims is undefined`.

**Cause:** `add.image` creates a `GameObject` without an `AnimationState` component. Only `add.sprite` (and `add.mesh`, `add.rope`, and similar) include animation support.

**Fix:** Replace `this.add.image` with `this.add.sprite`. Both accept the same arguments. The only cost is the tiny memory overhead of the `AnimationState` component.

---

### 5. Atlas JSON format mismatch

**Symptom:** `load.atlas` loads without error, but `generateFrameNames` returns an empty array and nothing renders.

**Cause:** Phaser expects the Phaser/Starling JSON Hash format by default. If your tool exported JSON Array format, or Unity's sprite sheet format, Phaser won't find the named frames.

**Fix:** In TexturePacker or your atlas tool, choose the "Phaser 3" or "JSON Hash" export preset. If you must use a different format, check whether Phaser's loader has a matching overload for it (some formats are supported via a different load call).

---

### 6. Animation events firing on the wrong object

**Symptom:** You listen with `this.player.on('animationcomplete', ...)` but the callback never fires.

**Cause:** In some Phaser builds the event is `'animationcomplete-walk'` (the key-suffixed form) instead of `'animationcomplete'`. Or you wired the listener to `this.anims` (the global manager) instead of to the sprite instance.

**Fix:** Listeners for per-sprite events always go on the sprite: `sprite.on(...)`. If the generic `animationcomplete` isn't firing, try the key-specific variant `animationcomplete-${key}`. Consult current Phaser docs — event names are stable within a major version but have shifted between major versions.

---

### 7. Flipping causes hitbox misalignment (once physics is added)

**Symptom:** After adding Arcade Physics in L05, a left-facing sprite collides correctly but a right-facing (flipped) one clips through walls.

**Cause:** `setFlipX` mirrors the rendered pixels around the sprite's origin. If the physics body has an offset (set with `body.setOffset()`), that offset is expressed in the non-flipped space and does not automatically mirror.

**Fix:** When you add physics, set the body offset symmetrically, or adjust the offset whenever you flip: `body.setOffset(flipX ? mirroredOffset : normalOffset, y)`. This is a L05 concern — just file it away for now.

---

## Terms used

**Spritesheet**
A single image file containing multiple animation frames arranged in a uniform grid. Every frame has the same pixel dimensions. Phaser computes frame positions using `frameWidth`, `frameHeight`, `margin`, and `spacing`.

**Texture atlas (sprite atlas)**
A single image packed with frames of varying sizes, accompanied by a JSON file that names each frame and records its position and dimensions. More space-efficient than a spritesheet because padding-free packing wastes fewer pixels.

**Frame**
One image within a spritesheet or atlas — the smallest unit of animation. Identified by an integer index in a spritesheet, or by a string name in an atlas.

**FrameData / frame registry**
Phaser's internal record of where every frame lives within a texture. Built at load time from your config or JSON.

**AnimationManager (`this.anims`)**
The global singleton that stores clip definitions. Lives on the `Game` object, not on any scene. Clips defined here are visible to every scene.

**Clip (animation clip)**
A named sequence of frames with timing metadata (frameRate, repeat, yoyo). Defined once in the AnimationManager; played on individual sprites.

**AnimationState (`sprite.anims`)**
The per-sprite component that tracks which clip is playing, which frame is current, and how much time has elapsed. Independent for every sprite instance.

**`generateFrameNumbers(key, options)`**
Helper that returns a `FrameConfig[]` array from a spritesheet by integer range. Options: `start`, `end`, `first`, `frames` (explicit array of indices).

**`generateFrameNames(key, options)`**
Helper that returns a `FrameConfig[]` array from an atlas by frame-name pattern. Options: `prefix`, `start`, `end`, `zeroPad`, `suffix`, `frames` (explicit array of names).

**`play(key, ignoreIfPlaying)`**
Starts a clip on a sprite. The second argument (`ignoreIfPlaying`) prevents restarting if the same clip is already active — essential in `update()`.

**`chain(key)`**
Queues a clip to play automatically when the current clip ends. Only meaningful for non-looping clips.

**`repeat: -1`**
Sentinel value meaning "loop forever." `0` means play once (no repeats). `N` means play, then repeat N more times (so total N+1 plays).

**`yoyo: true`**
Plays the clip forward, then backward, before repeating. Useful for idle breathing cycles and pulsing effects.

**`setFlipX(bool)`**
Mirrors the sprite horizontally by negating its horizontal scale. No extra texture memory or CPU cost — the GPU handles it.

**`ignoreIfPlaying` (second argument to `play()`)**
When `true`, the call is a no-op if the requested clip is already playing. The single most important animation correctness pattern.

---

## Going deeper

**Nested animations and blending.** Phaser's AnimationManager does not do bone-based blending (that's the domain of Spine or Dragonbones plugins). If you need smooth transitions between clips, you can fake it with a short transition clip (a few frames that bridge two poses) that you chain between them.

**Atlas authoring.** Learn TexturePacker or the free Shoebox tool. A well-packed atlas can cut your draw calls and load times meaningfully for larger sprite sets. Understand the difference between JSON Hash and JSON Array export formats before you touch `load.atlas` in anger.

**Animation from Tiled.** In L07 you'll load tilemaps from Tiled. Tiled can also animate individual tile IDs — a different animation system from `this.anims`, one that drives tile flipping at the tilemap layer level rather than per-sprite. Know they coexist.

**`make.sprite` vs `add.sprite`.** `add.sprite` adds to the display list immediately; `make.sprite` creates the object without adding it. You saw this distinction in L02 for images; it applies equally to sprites.

**Physics bodies and animation.** The next rung — L05, Arcade Physics — bolts a body onto your sprite. Body size and offset need to match the visual frame, and the body does not resize automatically when you switch between a crouching animation and a standing one. Plan your character's collision geometry relative to your frame dimensions before you start adding physics.

**Bridge to L05:** In L05 you'll take this animated sprite and attach an Arcade Physics body to it, giving it velocity and gravity so the jump animation finally corresponds to real upward motion — and the idle/walk/jump switching you built here becomes the controller for a physically simulated character.
