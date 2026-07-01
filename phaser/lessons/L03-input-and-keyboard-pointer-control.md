# Input: Driving Objects with Keyboard and Pointer
> **You are the controller**: Connect human gestures to on-screen motion by distinguishing per-frame polling from one-shot events.

**Tier:** Novice  ·  **Lesson handle:** Make a sprite you can move with arrow keys (polled in update) and click/tap to teleport it, plus one object you can drag with the pointer.

---

## Intuition

Think about the difference between holding down a key on a piano versus pressing a button on a vending machine.

When you hold a piano key, the note plays for exactly as long as your finger is pressed — every fraction of a second you are still pressing, the note continues. The moment you lift your finger, it stops. **That is polling.** Each frame, Phaser asks: "Is this key still down?" and acts accordingly.

When you press a vending machine button, the machine receives one discrete signal — the press — and reacts once. You do not need to keep holding it. **That is an event.** The press fires, the callback runs, and then it's over.

Both models exist in Phaser's input system, and the right one depends entirely on what you're building:

- **Moving a character** — polling. You want the movement to be continuous and frame-locked. Every frame the arrow key is held, the character moves a little further.
- **Firing a bullet** — event. You want one bullet per keypress, not a torrent just because the frame rate is 60 fps.
- **Clicking a button** — event. One click, one action.
- **Dragging an inventory item** — a mix. `dragstart` and `dragend` are events; the drag itself is continuous pointer tracking.

The single biggest mistake beginners make is wiring everything to events and then wondering why their character stutters, or why pressing a key fires the action sixty times a second. Getting the polling/event boundary right is the core skill of this lesson.

---

## What's Actually Happening

### The InputManager and InputPlugin

Phaser has a central `InputManager` (owned by the `Game`) that absorbs raw browser events — `mousemove`, `mousedown`, `mouseup`, `touchstart`, `touchmove`, `touchend`, `keydown`, `keyup` — and normalises them across devices. This is the engine layer you never talk to directly.

Each `Scene` gets its own `InputPlugin`, accessible as `this.input`. The `InputPlugin` is what you call in your scene code. It knows about the game objects in that scene and connects browser input to them. When the `InputManager` sees a `mousedown`, it fires it into every active scene's `InputPlugin`, which then figures out which game objects were under the pointer and fires the right events on those objects.

### The Keyboard Plugin

The `InputPlugin` includes a keyboard manager you reach via `this.input.keyboard`. It does two things:

1. **Creates key objects** — JavaScript objects that track whether a specific key is currently held. You read these every frame in `update()`.
2. **Emits events** — fires `keydown-<KEY>` and `keyup-<KEY>` on itself (or `keydown`/`keyup` for any key) so you can react once per press.

The most common entry point is `this.input.keyboard.createCursorKeys()`. This returns a pre-built object:

```js
{
  up:    Key,   // arrow up  / W
  down:  Key,   // arrow down / S
  left:  Key,   // arrow left / A
  right: Key,   // arrow right / D
  shift: Key,
  space: Key
}
```

Actually, by default `createCursorKeys()` binds the four arrow keys, shift, and space — not WASD. WASD requires separate `addKey` calls (shown below).

Each `Key` object has:
- `isDown` — `true` while the key is physically held
- `isUp` — `true` while the key is not held
- `getDuration()` — milliseconds since the key was pressed (useful for charging mechanics)

### The Pointer System

`this.input` also exposes `this.input.activePointer` — the current mouse/touch state. Pointers have:
- `x`, `y` — current canvas position
- `isDown` — whether the button/finger is pressed
- `worldX`, `worldY` — position adjusted for camera scroll (important once you add a camera)

For click/tap events on the scene globally:
```js
this.input.on('pointerdown', (pointer) => { ... });
```

### Making Game Objects Interactive

By default, game objects are invisible to input. They sit on the display list and get drawn, but Phaser does not hit-test them. To opt in, call:

```js
sprite.setInteractive();
```

This tells Phaser to include the sprite in pointer hit-testing. Under the hood, Phaser uses the sprite's bounding rectangle (or a custom shape you can supply) to decide whether a pointer event lands on this object.

Once a game object is interactive, you can listen to:

| Event | Fires when |
|---|---|
| `pointerdown` | Pointer pressed over the object |
| `pointerup` | Pointer released over the object |
| `pointerover` | Pointer enters the object's bounds |
| `pointerout` | Pointer leaves the object's bounds |
| `pointermove` | Pointer moves while over the object |

You attach these with:
```js
sprite.on('pointerdown', (pointer) => { ... });
```

### Drag

Dragging is a superset of interactivity. After `setInteractive()`, call:
```js
this.input.setDraggable(sprite);
```

Then Phaser emits drag lifecycle events on the object:

| Event | Fires when |
|---|---|
| `dragstart` | Pointer presses down on the object and begins moving |
| `drag` | Pointer moves while dragging this object |
| `dragend` | Pointer releases |

The `drag` callback receives `(pointer, dragX, dragY)` where `dragX`/`dragY` are the adjusted world coordinates Phaser thinks the object should be at (accounting for the initial offset of where you grabbed it). You assign those directly:

```js
sprite.on('drag', (pointer, dragX, dragY) => {
  sprite.x = dragX;
  sprite.y = dragY;
});
```

### Listener Cleanup and Scene Lifecycle

Phaser automatically removes all listeners attached to a scene's `this.input` when the scene shuts down — those are safe. Listeners you attach to game objects (`sprite.on(...)`) are also cleaned up when the object is destroyed.

**The leak to watch for:** if you attach listeners to `this.input.keyboard` using the raw EventEmitter pattern (`this.input.keyboard.on('keydown-SPACE', fn)`), those listeners are tied to the keyboard plugin's lifetime, not to any particular game object. If you launch and shut down a scene repeatedly without explicitly calling `.off()`, you can accumulate duplicate listeners. The fix is to always pair your `on` with a matching `off` in the scene's `shutdown` or `destroy` event, or use `once` for one-shot callbacks.

---

## The Workflow (Copy This)

Follow these steps in order every time you build input-driven behavior:

1. **Decide: polling or event?**
   - Continuous motion while held → polling (`isDown` in `update`)
   - One action per press/click → event (`on('keydown-X', ...)` or `on('pointerdown', ...)`)

2. **Create cursor keys (or specific keys) in `create()`.**
   ```js
   this.cursors = this.input.keyboard.createCursorKeys();
   // For a custom key:
   this.spaceBar = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.SPACE);
   ```

3. **Register one-shot listeners in `create()`, not `update()`.**
   Attaching listeners inside `update()` stacks a new listener every frame — this is the #1 beginner mistake. Always register in `create()`.

4. **Poll in `update()` for motion.**
   ```js
   update() {
     if (this.cursors.left.isDown) {
       this.player.x -= 4;
     }
   }
   ```

5. **Make objects interactive before attaching pointer events.**
   ```js
   gem.setInteractive();
   gem.on('pointerdown', () => { ... });
   ```

6. **For drag: `setInteractive()` then `setDraggable()`, then listen to `drag`.**
   ```js
   crate.setInteractive();
   this.input.setDraggable(crate);
   crate.on('drag', (pointer, dragX, dragY) => {
     crate.x = dragX;
     crate.y = dragY;
   });
   ```

7. **Clean up explicitly if reusing scenes.**
   ```js
   this.events.on('shutdown', () => {
     this.input.keyboard.off('keydown-SPACE', this.onSpace, this);
   });
   ```

---

## Produce the Artifact

Below is a complete, working Phaser scene implementing all three behaviors: arrow-key movement (polled), click-to-teleport (event), and drag (pointer drag). Drop this into a standard Phaser game config pointing at a single scene.

```html
<!DOCTYPE html>
<html>
<head>
  <title>L03 – Input Demo</title>
  <style>
    body { margin: 0; background: #1a1a2e; display: flex; justify-content: center; align-items: center; height: 100vh; }
  </style>
</head>
<body>
<script src="https://cdn.jsdelivr.net/npm/phaser@3/dist/phaser.min.js"></script>
<script>
class InputScene extends Phaser.Scene {
  constructor() {
    super({ key: 'InputScene' });
  }

  create() {
    // ── Background label ──────────────────────────────────────────────────────
    this.add.text(10, 10, [
      'Arrow keys: move the player',
      'Click anywhere: teleport player',
      'Drag the crate'
    ], { fontSize: '14px', fill: '#aaaacc', lineSpacing: 4 });

    // ── Player sprite (graphics stand-in) ────────────────────────────────────
    // In a real project you'd load a texture in preload(). Here we generate
    // one at runtime so the demo runs without any asset files.
    const playerGfx = this.make.graphics({ x: 0, y: 0, add: false });
    playerGfx.fillStyle(0x4fc3f7);
    playerGfx.fillRect(0, 0, 32, 32);
    playerGfx.generateTexture('player', 32, 32);
    playerGfx.destroy();

    this.player = this.add.image(400, 300, 'player');
    // No physics yet (that's L05). We move by mutating x/y directly.

    // ── Cursor keys ───────────────────────────────────────────────────────────
    // createCursorKeys() binds arrow keys + shift + space.
    this.cursors = this.input.keyboard.createCursorKeys();

    // ── Speed constant ────────────────────────────────────────────────────────
    this.SPEED = 200; // pixels per second — we'll use delta time below

    // ── Click-to-teleport: scene-level pointer event ──────────────────────────
    // Registered ONCE here in create(), not in update().
    this.input.on('pointerdown', (pointer) => {
      // pointer.x / pointer.y are in canvas space.
      // If you have a scrolling camera use pointer.worldX / pointer.worldY instead.
      this.player.x = pointer.x;
      this.player.y = pointer.y;
    });

    // ── Crate (draggable object) ──────────────────────────────────────────────
    const crateGfx = this.make.graphics({ x: 0, y: 0, add: false });
    crateGfx.fillStyle(0xe67e22);
    crateGfx.fillRect(0, 0, 48, 48);
    crateGfx.strokeRect(0, 0, 48, 48);
    crateGfx.generateTexture('crate', 48, 48);
    crateGfx.destroy();

    this.crate = this.add.image(150, 200, 'crate');

    // Step 1: opt the crate into pointer hit-testing
    this.crate.setInteractive();

    // Step 2: tell the InputPlugin this object can be dragged
    this.input.setDraggable(this.crate);

    // Step 3: update position during drag
    this.crate.on('drag', (pointer, dragX, dragY) => {
      this.crate.x = dragX;
      this.crate.y = dragY;
    });

    // Visual feedback: tint on hover
    this.crate.on('pointerover', () => this.crate.setTint(0xffcc44));
    this.crate.on('pointerout',  () => this.crate.clearTint());

    // ── One-shot keyboard event example ──────────────────────────────────────
    // Press R to reset both objects to their starting positions.
    // We use once() so it only fires once — change to .on() if you want it repeatable.
    // Actually for a reset we DO want it repeatable, so .on() is correct here.
    this.input.keyboard.on('keydown-R', () => {
      this.player.setPosition(400, 300);
      this.crate.setPosition(150, 200);
    });

    // ── Shutdown cleanup ──────────────────────────────────────────────────────
    // If this scene is ever restarted (e.g., via this.scene.restart()), the
    // keyboard plugin listener above would double-up without explicit cleanup.
    // Best practice: remove named listeners on shutdown.
    this.events.on('shutdown', () => {
      this.input.keyboard.off('keydown-R'); // remove all listeners for this key
    });
  }

  update(time, delta) {
    // delta is milliseconds since the last frame (~16.7 ms at 60 fps).
    // Multiplying speed by delta/1000 gives frame-rate-independent motion.
    const dt = delta / 1000;

    if (this.cursors.left.isDown)  { this.player.x -= this.SPEED * dt; }
    if (this.cursors.right.isDown) { this.player.x += this.SPEED * dt; }
    if (this.cursors.up.isDown)    { this.player.y -= this.SPEED * dt; }
    if (this.cursors.down.isDown)  { this.player.y += this.SPEED * dt; }

    // Clamp player inside the canvas
    const hw = this.player.width  / 2;
    const hh = this.player.height / 2;
    this.player.x = Phaser.Math.Clamp(this.player.x, hw, this.scale.width  - hw);
    this.player.y = Phaser.Math.Clamp(this.player.y, hh, this.scale.height - hh);
  }
}

const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 500,
  backgroundColor: '#0d0d1a',
  scene: InputScene
};

new Phaser.Game(config);
</script>
</body>
</html>
```

### What to experiment with after it runs

- Change `SPEED` to 400 and feel how it changes.
- Replace the `pointerdown` teleport with `pointerup` — does it feel different? (It fires on release, not press.)
- Add a second draggable object and see that both can be independently dragged.
- Comment out `this.crate.setInteractive()` and notice the drag stops working — confirming that `setDraggable` alone is insufficient.
- Change `on('keydown-R', ...)` to `once('keydown-R', ...)` and press R twice. The second press does nothing.

---

## Pitfalls

### 1. Registering listeners inside `update()`

```js
// WRONG — adds a new listener every single frame (60+ per second)
update() {
  this.input.on('pointerdown', () => { /* ... */ });
}

// CORRECT — register once in create()
create() {
  this.input.on('pointerdown', () => { /* ... */ });
}
```

**Symptom:** Your callback fires dozens of times per click, or memory usage climbs. **Fix:** Always register event listeners in `create()` or other one-time lifecycle hooks.

### 2. Forgetting `setInteractive()` before pointer events

```js
// WRONG — pointerdown never fires; Phaser ignores the object
sprite.on('pointerdown', handler);

// CORRECT
sprite.setInteractive();
sprite.on('pointerdown', handler);
```

**Symptom:** Clicking the sprite does absolutely nothing and no error is thrown — Phaser silently ignores pointer events on non-interactive objects. This is the most common silent failure in input code.

### 3. Using canvas coordinates instead of world coordinates with a camera

```js
// WRONG when the camera is scrolled
this.input.on('pointerdown', (pointer) => {
  sprite.x = pointer.x;  // canvas position, not world position
  sprite.y = pointer.y;
});

// CORRECT
this.input.on('pointerdown', (pointer) => {
  sprite.x = pointer.worldX;
  sprite.y = pointer.worldY;
});
```

**Symptom:** Clicking puts the sprite in the wrong place once the camera has scrolled. `pointer.x`/`pointer.y` are always canvas-relative. `pointer.worldX`/`pointer.worldY` are camera-adjusted. This lesson doesn't have a scrolling camera, so `pointer.x` works fine here — but build the habit now.

### 4. Frame-rate-dependent movement

```js
// WRONG — moves 4 pixels per frame; will move differently at 30 fps vs 60 fps
if (this.cursors.left.isDown) { this.player.x -= 4; }

// CORRECT — moves at a constant pixels-per-second regardless of frame rate
update(time, delta) {
  if (this.cursors.left.isDown) { this.player.x -= this.SPEED * (delta / 1000); }
}
```

**Symptom:** Movement feels faster on high-refresh monitors, slower on low-end devices. Always multiply movement by `delta / 1000` to express speed in pixels per second.

### 5. Leaking keyboard listeners across scene restarts

```js
// Attaching a keyboard event listener without cleanup
create() {
  this.input.keyboard.on('keydown-SPACE', this.shoot, this);
}

// Every time the scene restarts, another listener is added.
// After 3 restarts, SPACE fires 3 shots.
```

**Fix:** In your `shutdown` handler (which fires on `scene.restart()`, `scene.stop()`, and `scene.sleep()`), explicitly remove:
```js
this.events.on('shutdown', () => {
  this.input.keyboard.off('keydown-SPACE', this.shoot, this);
});
```

Or, since Phaser's `InputPlugin` is destroyed and recreated on scene restart, you can also rely on storing the key object (`this.spaceKey = this.input.keyboard.addKey(...)`) and checking `isDown` in update instead of using events — then there's nothing to leak.

### 6. `setDraggable` without `setInteractive`

```js
// WRONG — drag silently does nothing
this.input.setDraggable(sprite);

// CORRECT — interactive must come first
sprite.setInteractive();
this.input.setDraggable(sprite);
```

This pairs with pitfall #2 but it's worth calling out separately because the two calls look symmetrical and it's easy to forget the order.

### 7. Checking `JustDown` for movement (wrong tool for the job)

```js
// WRONG — moves only one frame when the key is first pressed, then stops
update() {
  if (Phaser.Input.Keyboard.JustDown(this.cursors.left)) {
    this.player.x -= 4;
  }
}
```

`JustDown` returns `true` only on the single frame when the key transitions from up to down. Use it for one-shot triggers (toggle a door, fire a shot). For continuous movement, use `isDown`.

---

## Terms Used

**InputManager**
The engine-level singleton (on `game.input`) that subscribes to raw browser events and normalises them across mouse/touch. You rarely access this directly.

**InputPlugin**
The scene-level input API (`this.input`). Owns the keyboard plugin, the pointer objects, and the hit-testing logic for interactive game objects. All input code in your scenes goes through this.

**Keyboard Plugin**
Accessible via `this.input.keyboard`. Tracks key states and emits key events. Created automatically when you first access it.

**createCursorKeys()**
A convenience method that creates and returns a `CursorKeys` object pre-bound to the four arrow keys, shift, and space.

**addKey(keycode)**
Creates and returns a single `Key` object bound to the given keycode. Use `Phaser.Input.Keyboard.KeyCodes` for the constants (e.g., `KeyCodes.W`).

**Key object**
A stateful object tracking one keyboard key. Has `isDown`, `isUp`, `getDuration()`, and emits its own `down`/`up` events.

**isDown**
Property on a `Key` object. `true` on every frame the key is physically held. Used for polling in `update()`.

**JustDown(key)**
`Phaser.Input.Keyboard.JustDown(key)` — returns `true` only on the single frame when the key first transitions to pressed. One-shot use only.

**Pointer**
Phaser's unified abstraction over a mouse cursor or a touch finger. Has `x`, `y`, `worldX`, `worldY`, `isDown`. Accessible as `this.input.activePointer` or received as the first argument in pointer event callbacks.

**setInteractive()**
Method on any game object. Opts the object into Phaser's hit-testing system so it can receive pointer events. Without this call, pointer events on the object are silently ignored.

**setDraggable(gameObject)**
Called on `this.input` (the InputPlugin), not the object itself. Marks an already-interactive object as draggable, enabling `dragstart`, `drag`, and `dragend` events.

**drag event**
Fires on a draggable game object while the pointer moves with the button held. Receives `(pointer, dragX, dragY)` — use `dragX`/`dragY` to update the object's position.

**worldX / worldY**
Pointer coordinates transformed by the camera's scroll and zoom. Use these instead of `x`/`y` when the camera is not at origin.

**delta**
The second parameter of `update(time, delta)`. Milliseconds elapsed since the last frame. Divide by 1000 and multiply by your speed to get frame-rate-independent pixel-per-second movement.

**listener leak**
A programming mistake where event listeners accumulate across multiple scene restarts or reuses, causing callbacks to fire multiple times for a single event.

**shutdown event**
Fires on `this.events` when a scene is stopped, restarted, or put to sleep. The correct place to remove keyboard and other listeners that would otherwise leak.

---

## Going Deeper

You now know how to read input — but the player sprite is still just sliding around without any sense of weight, bounce, or collision. In **L04: Spritesheets, Atlases, and Animation**, you replace the plain colored square with a real animated sprite — slicing a spritesheet into frames, defining walk and idle animations, and driving them from the same `isDown` checks you wrote here. The input pattern stays exactly the same; you're just making the moving object look alive.

When you're ready to go further with input itself, look into:

- **`this.input.keyboard.addKey(KeyCodes.W)`** — binding non-arrow keys like WASD
- **`Phaser.Input.Keyboard.JustDown` and `JustUp`** — reliable one-frame transition detection
- **Gamepad plugin** (`this.input.gamepad`) — controller support that mirrors the keyboard API closely
- **Custom interactive shapes** — pass a `Phaser.Geom.Circle` or `Phaser.Geom.Polygon` to `setInteractive(shape, hitAreaCallback)` for non-rectangular hit areas
- **Input priority and `stopPropagation`** — when two interactive objects overlap, controlling which one receives the event
- **Multi-touch** — `this.input.addPointer(n)` to track more than one simultaneous touch point
