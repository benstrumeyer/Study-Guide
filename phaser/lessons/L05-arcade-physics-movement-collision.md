# Arcade Physics: Velocity, Gravity, and Collision
> **Physics as a service**: Arcade Physics hands your game objects a simulated body — one that falls, slides, bounces, and stops — without you doing a single line of math.

**Tier:** Intermediate  ·  **Lesson handle:** Build a small platformer: a gravity-bound player that walks and jumps, collides with a static ground/platform group, and overlaps with collectible coins that disappear on pickup.

---

## Intuition

Imagine you glue a tiny invisible rectangle onto each of your sprites. That rectangle has mass — well, not really, but it has *velocity*, and the world has a downward tug called gravity. Every frame, the physics system looks at that rectangle, asks "how fast is it moving? what forces are acting on it? did it bump into anything?", and moves the rectangle accordingly. The sprite just follows wherever the rectangle goes.

That's Arcade Physics. It is deliberately simple: the rectangles are always axis-aligned (no rotation), and collisions are resolved by checking whether two rectangles overlap — a test called AABB (Axis-Aligned Bounding Box). No polygons, no circles, no rotation physics, no friction coefficients. Just fast, predictable, box-vs-box math that runs fine even with hundreds of objects.

The payoff for that simplicity is speed and predictability. A platformer, a top-down shooter, a brick-breaker, a bullet-hell — all of these play perfectly fine with AABB collision. When you need real shapes or rotation physics, that's when you graduate to Matter (rung 9). But for the vast majority of games you'll build, Arcade Physics is exactly the right tool.

The central mental model to internalize before writing a single line:

- **Dynamic body** — a body that moves. The physics engine pushes it around, applies gravity, resolves collisions. Your player character is a dynamic body.
- **Static body** — a body that never moves. It has a fixed position and the physics engine won't let dynamic bodies pass through it, but the engine does not apply gravity or velocity to it. Ground tiles and platforms are static bodies.
- **Collider** — declares that two things *block* each other. If a dynamic body tries to pass through a static body (or another dynamic body), the engine pushes them apart. They physically stop each other.
- **Overlap** — declares that two things *detect* each other without blocking. If a dynamic body walks into an overlap zone, you get a callback, but neither body is pushed away. Coins are overlaps, not colliders.

Collider = blocking. Overlap = triggering. You will mix these up once and then never again.

---

## What's Actually Happening

### Enabling Arcade Physics in the Config

Phaser's physics systems are opt-in. You activate Arcade Physics by adding a `physics` key to your game config:

```js
const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 600,
  physics: {
    default: 'arcade',
    arcade: {
      gravity: { y: 600 },  // pixels per second² downward
      debug: false           // set true during development — shows body outlines
    }
  },
  scene: [GameScene]
};
```

Setting `debug: true` is one of the most useful development moves you can make. It draws a colored rectangle around every physics body so you can see exactly what the engine is seeing, independent of what your sprites look like. Flip it on whenever something isn't colliding the way you expect.

The `gravity` setting here is *world gravity* — the default pull applied to every dynamic body. You can override it per-body if you want some objects to ignore world gravity (say, a flying enemy).

### Giving a Game Object a Physics Body

`this.physics.add.sprite(x, y, key)` creates a Phaser sprite *and* immediately attaches a dynamic body to it. The body's initial size and offset are taken from the sprite's current frame dimensions.

```js
// In create():
this.player = this.physics.add.sprite(100, 300, 'player');
```

Under the hood, this is equivalent to:
```js
this.player = this.add.sprite(100, 300, 'player');
this.physics.world.enable(this.player);
```

Either form works; the first is just more convenient when you know you want physics from the start.

The body lives at `this.player.body`. You'll reference this directly sometimes — for example, to check `body.blocked.down` (is the player standing on something?) or `body.velocity.x`.

### Static Bodies and Groups

For ground and platforms that never move, use a **static physics group**:

```js
this.platforms = this.physics.add.staticGroup();
```

Then add tiles or sprites into it:
```js
this.platforms.create(400, 568, 'ground');  // x, y, texture key
this.platforms.create(200, 400, 'platform');
this.platforms.create(600, 300, 'platform');
```

Each sprite added to a static group automatically gets a static body. Static bodies are dramatically cheaper than dynamic bodies — the engine does not run the force/velocity math for them each frame. They just sit there and block things.

If you move a static body after creation (e.g., a moving platform — which is a design anti-pattern in Arcade Physics, but sometimes needed), you must call `.refreshBody()` on it to update the internal broadphase cache. Forgetting this is a common collision-not-working bug.

### Velocity, Acceleration, Drag, Bounce

The physics engine exposes several forces you can apply to a dynamic body. They compose:

**Velocity** — the current speed in pixels per second. Setting it directly is the most common technique for player movement:
```js
this.player.setVelocityX(160);   // moving right
this.player.setVelocityX(-160);  // moving left
this.player.setVelocityX(0);     // stop horizontal movement
```

**Acceleration** — applied every frame, accumulates into velocity. Useful for smooth start/stop feel. Less common for simple platformers.

**Drag** — friction applied to slow the object down automatically each frame. If you set a high drag and apply acceleration, you get a snappy feel with natural slowdown. If you set velocity directly, drag isn't usually needed.

**Bounce** — a coefficient (0 to 1) that determines how much velocity is retained after a collision. `bounce: 0` means the body stops dead. `bounce: 1` means it reflects with full speed. `bounce: 0.5` means it keeps half its speed.

```js
this.player.setBounce(0.1);    // tiny bounce on landing — feels more physical
this.player.setCollideWorldBounds(true);  // keep player inside the canvas
```

**Gravity override per body:**
```js
this.player.body.setGravityY(200);
// This adds 200 to the world gravity for this body only.
// So if world gravity is 600, this body experiences 800 total.
// To *ignore* world gravity, set body.allowGravity = false.
```

### The AABB Collision Model

Arcade Physics collision detection is purely rectangular bounding box vs rectangular bounding box. Every frame:

1. The engine moves all dynamic bodies according to their velocity and forces.
2. It checks all registered colliders and overlaps for intersection.
3. For colliders, it resolves penetration by moving the bodies apart and zeroing the velocity component in the direction of penetration.
4. For overlaps, it fires the callback without adjusting positions.

"AABB" just means the rectangles are always aligned to the X and Y axes — they never rotate. This is what makes the collision math fast. The tradeoff is that a diagonal sprite (like a sloped hill) can't be represented as a single tilted box; you'd need to fake it with multiple small horizontal boxes, or switch to Matter physics.

### Body Size and Offset

By default, the physics body is sized to match the sprite's frame. This is often wrong. A character sprite might have extra empty pixels around it — the physics body wraps all of them, making collision feel "fat" and frustrating.

Fix this by shrinking the body:

```js
// In create(), after adding the physics sprite:
this.player.body.setSize(20, 40);       // width, height in pixels
this.player.body.setOffset(6, 8);       // shift the body within the sprite frame
```

Setting a good body size is one of the main "feel" tuning tasks in a platformer. Toggle `debug: true` and watch the body rectangle while moving — you'll immediately see if it's oversized.

### Colliders vs Overlaps — The Defining Distinction

A **collider** makes two objects solid to each other:
```js
this.physics.add.collider(this.player, this.platforms);
```

An **overlap** detects when two objects occupy the same space, without any physical response:
```js
this.physics.add.overlap(this.player, this.coins, this.collectCoin, null, this);
```

The signature for both is the same:
```
add.collider(object1, object2, collideCallback, processCallback, callbackContext)
add.overlap(object1, object2, overlapCallback, processCallback, callbackContext)
```

- `collideCallback` — called when a collision/overlap happens. Receives `(object1, object2)`.
- `processCallback` — an optional gate function. Return `true` to allow the collision to be processed, `false` to skip it. Useful for one-way platforms.
- `callbackContext` — what `this` refers to inside the callbacks. Almost always pass `this` (your scene).

The `object1` and `object2` arguments are flexible: they can be a single sprite, a Group, a StaticGroup, or an array of those. Phaser expands it out internally.

### Groups for Collectibles

A physics Group (dynamic) is the right tool for a set of similar, moving-or-destroyable objects:

```js
this.coins = this.physics.add.group();

// Spawn coins at various positions:
const coinPositions = [
  { x: 150, y: 250 },
  { x: 400, y: 150 },
  { x: 650, y: 350 }
];

coinPositions.forEach(({ x, y }) => {
  const coin = this.coins.create(x, y, 'coin');
  coin.setBounceY(0.3);
});
```

Because coins are in a *dynamic* group, they will be affected by world gravity unless you disable it per-coin:
```js
coin.body.allowGravity = false;
```

Or, if your coins sit on platforms and should fall naturally, leave gravity on and add a collider between coins and platforms.

### World Bounds

`setCollideWorldBounds(true)` prevents a body from leaving the canvas entirely. This is almost always what you want for a player:

```js
this.player.setCollideWorldBounds(true);
```

You can also set a world bounds event listener if you need to know *when* the player hits a world edge:

```js
this.player.body.onWorldBounds = true;
this.physics.world.on('worldbounds', (body) => {
  // body is the physics body that hit the boundary
});
```

### The Ground Check: Is the Player Standing?

The core question for a platformer jump is "can the player jump right now?" The answer is almost always "only if they're on the ground." Phaser tracks this for you:

```js
const onGround = this.player.body.blocked.down;
```

`body.blocked` has four properties: `.up`, `.down`, `.left`, `.right`. Each is true if the body is currently touching a solid surface in that direction as a result of this frame's collision resolution. `blocked.down` is true when the bottom of the body is resting on a collider surface — which is your ground check.

**Do not use `body.touching.down`** unless you know why. `touching` tracks direct contact in the current frame before resolution, while `blocked` tracks whether the body was stopped by a surface. For a standard ground check, `blocked.down` is what you want.

---

## The Workflow (Copy This)

1. **Enable Arcade Physics in config** — add the `physics` key with `default: 'arcade'` and set world gravity. Turn debug on.

2. **Create static group for terrain** — `this.physics.add.staticGroup()`, then `.create()` ground and platform sprites into it.

3. **Create player with physics** — `this.physics.add.sprite(...)`. Set `setCollideWorldBounds(true)`, `setBounce(...)`, and tune `body.setSize()` / `body.setOffset()` to match the visual.

4. **Register a collider between player and platforms** — `this.physics.add.collider(player, platforms)`.

5. **Create a group for collectibles** — `this.physics.add.group()`, spawn coin sprites into it, set `body.allowGravity = false` if they should float.

6. **Register an overlap between player and coins** — `this.physics.add.overlap(player, coins, collectCoin, null, this)`. In `collectCoin`, call `coin.destroy()` (or `disableBody` + `setVisible` for pooling).

7. **Wire up input in create()** — `this.cursors = this.input.keyboard.createCursorKeys()`.

8. **Drive movement in update()** — poll `this.cursors.left/right` each frame, set velocity directly. Check `cursors.up.isDown && body.blocked.down` for jump.

9. **Tune feel** — adjust gravity Y, jump velocity, run speed, body size until it feels right. Turn off debug when done.

---

## Produce the Artifact

Here is the complete platformer scene. Everything is wired up; read the comments, then fill in your own textures and tweak the numbers.

```js
// GameScene.js

class GameScene extends Phaser.Scene {
  constructor() {
    super({ key: 'GameScene' });
    this.score = 0;
  }

  preload() {
    // Swap these for your real assets.
    // For quick prototyping, you can generate colored rectangles instead:
    this.load.image('ground',   'assets/ground.png');
    this.load.image('platform', 'assets/platform.png');
    this.load.image('player',   'assets/player.png');
    this.load.image('coin',     'assets/coin.png');
  }

  create() {
    // ── TERRAIN ─────────────────────────────────────────────────────────────
    // Static group: ground and platforms never move, so static bodies are
    // both cheaper and correct.
    this.platforms = this.physics.add.staticGroup();

    // Ground — a wide sprite at the bottom of the screen.
    // Position it so its top edge sits at y = 550.
    this.platforms.create(400, 568, 'ground').setScale(2).refreshBody();
    //                                          ↑ refreshBody() is required
    //                                          after scaling a static body.

    // Floating platforms.
    this.platforms.create(600, 400, 'platform');
    this.platforms.create(50,  250, 'platform');
    this.platforms.create(750, 220, 'platform');

    // ── PLAYER ──────────────────────────────────────────────────────────────
    this.player = this.physics.add.sprite(100, 450, 'player');

    // Keep the player inside the canvas.
    this.player.setCollideWorldBounds(true);

    // A tiny bounce makes landing feel less dead.
    this.player.setBounce(0.1);

    // Tune the physics body to match the visual portion of your sprite.
    // Toggle debug: true in config to see the red outline while adjusting.
    this.player.body.setSize(28, 40);   // narrower than the full frame
    this.player.body.setOffset(2, 8);   // shift down and in to align

    // ── COINS ───────────────────────────────────────────────────────────────
    this.coins = this.physics.add.group();

    const coinData = [
      { x: 140, y: 210 },
      { x: 380, y: 80  },
      { x: 220, y: 380 },
      { x: 620, y: 150 },
      { x: 720, y: 100 }
    ];

    coinData.forEach(({ x, y }) => {
      const coin = this.coins.create(x, y, 'coin');
      coin.body.allowGravity = false;   // coins float in place
    });

    // ── COLLIDERS & OVERLAPS ─────────────────────────────────────────────────
    // Player vs. terrain: blocking. Player cannot pass through platforms.
    this.physics.add.collider(this.player, this.platforms);

    // Coins vs. terrain: if you want coins to fall and land, add this.
    // If coins float (allowGravity false), this does nothing useful — skip it.
    // this.physics.add.collider(this.coins, this.platforms);

    // Player vs. coins: detecting, not blocking. Fires collectCoin on overlap.
    this.physics.add.overlap(
      this.player,
      this.coins,
      this.collectCoin,   // callback — called with (player, coin)
      null,               // processCallback — null means "always process"
      this                // context — `this` inside collectCoin is the scene
    );

    // ── INPUT ────────────────────────────────────────────────────────────────
    this.cursors = this.input.keyboard.createCursorKeys();
    // createCursorKeys() gives you: left, right, up, down, shift, space

    // ── UI ───────────────────────────────────────────────────────────────────
    this.scoreText = this.add.text(16, 16, 'Score: 0', {
      fontSize: '20px',
      fill: '#ffffff'
    });
    // Fix the text to the camera so it doesn't scroll away.
    this.scoreText.setScrollFactor(0);
  }

  // Called automatically once per frame by the game loop.
  update() {
    const { left, right, up } = this.cursors;
    const body = this.player.body;

    // ── HORIZONTAL MOVEMENT ─────────────────────────────────────────────────
    // Set velocity directly each frame rather than accumulating acceleration.
    // This gives sharp, responsive control — the platformer standard.
    if (left.isDown) {
      this.player.setVelocityX(-200);
      // Flip the sprite to face left (if your sprite faces right by default).
      this.player.setFlipX(true);
    } else if (right.isDown) {
      this.player.setVelocityX(200);
      this.player.setFlipX(false);
    } else {
      // No key held: snap horizontal velocity to zero.
      // This makes the character stop immediately, which feels crisp.
      // For a slippery-ice feel, reduce toward zero gradually instead.
      this.player.setVelocityX(0);
    }

    // ── JUMP ────────────────────────────────────────────────────────────────
    // Two conditions must both be true:
    //   1. The up arrow (or space bar) is just pressed — not held.
    //   2. The player is standing on something (blocked.down).
    //
    // Using Phaser.Input.Keyboard.JustDown prevents jump from re-triggering
    // every frame while the key is held. Without it, the player could
    // immediately re-jump the instant they land.
    const jumpPressed =
      Phaser.Input.Keyboard.JustDown(up) ||
      Phaser.Input.Keyboard.JustDown(this.cursors.space);

    if (jumpPressed && body.blocked.down) {
      // Negative Y velocity = upward movement.
      // Tune this number together with gravity to get the jump arc you want.
      this.player.setVelocityY(-550);
    }
  }

  // ── COLLECT COIN CALLBACK ──────────────────────────────────────────────────
  // Called by the overlap check whenever player and a coin share pixels.
  // Parameters are the two objects that overlapped.
  collectCoin(player, coin) {
    // destroy() removes the sprite from the scene and from its group.
    // For games with many coins, consider disableBody + setVisible(false)
    // and return coins to a pool instead of destroying them — see rung 9.
    coin.destroy();

    this.score += 10;
    this.scoreText.setText('Score: ' + this.score);
  }
}

// ── GAME CONFIG ──────────────────────────────────────────────────────────────
const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 600,
  backgroundColor: '#1a1a2e',
  physics: {
    default: 'arcade',
    arcade: {
      gravity: { y: 600 },  // pixels/sec² — increase to fall faster
      debug: true            // set false before shipping
    }
  },
  scene: [GameScene]
};

const game = new Phaser.Game(config);
```

### Generating Placeholder Textures Without Assets

If you don't have image files handy, you can generate colored rectangles in code and skip the preload step entirely. This is great for prototyping:

```js
preload() {
  // Draw a 400×20 green rectangle for the ground.
  const groundGfx = this.make.graphics({ x: 0, y: 0, add: false });
  groundGfx.fillStyle(0x228b22);
  groundGfx.fillRect(0, 0, 400, 20);
  groundGfx.generateTexture('ground', 400, 20);
  groundGfx.destroy();

  // 100×20 brown platform.
  const platGfx = this.make.graphics({ x: 0, y: 0, add: false });
  platGfx.fillStyle(0x8b4513);
  platGfx.fillRect(0, 0, 100, 20);
  platGfx.generateTexture('platform', 100, 20);
  platGfx.destroy();

  // 32×48 blue player.
  const playerGfx = this.make.graphics({ x: 0, y: 0, add: false });
  playerGfx.fillStyle(0x4169e1);
  playerGfx.fillRect(0, 0, 32, 48);
  playerGfx.generateTexture('player', 32, 48);
  playerGfx.destroy();

  // 16×16 yellow coin.
  const coinGfx = this.make.graphics({ x: 0, y: 0, add: false });
  coinGfx.fillStyle(0xffd700);
  coinGfx.fillCircle(8, 8, 8);
  coinGfx.generateTexture('coin', 16, 16);
  coinGfx.destroy();
}
```

With this in `preload()`, the rest of the scene works exactly the same — no actual image files required.

---

## Pitfalls

### 1. The Player Falls Through Platforms

**Symptom:** You added a collider, but the player falls straight through the ground.

**Causes and fixes:**
- You added the collider *before* creating the sprites. Colliders must be added *after* both objects exist.
- You used `this.add.sprite(...)` instead of `this.physics.add.sprite(...)`. `add.sprite` creates no body — there's nothing for the physics engine to collide.
- You created a platform in a *static group* but then changed its position afterward without calling `.refreshBody()`. The engine's internal position cache is stale. Call `platform.refreshBody()` after any position change to a static body.
- Debug shows the bodies aren't overlapping — the ground image's position is wrong. Remember: `create(400, 568, 'ground')` places the *center* of the sprite at (400, 568). If the sprite is 40px tall, its top edge is at y = 548. Adjust accordingly.

### 2. The Player Can Jump While in the Air (Multi-Jump Bug)

**Symptom:** Holding up or pressing it while airborne lets the player jump again.

**Fix:** Always gate the jump on `body.blocked.down`. Also use `Phaser.Input.Keyboard.JustDown(cursor.up)` instead of `cursor.up.isDown`. `isDown` is true for every frame the key is held, so without `JustDown` the player would re-jump immediately upon landing while still holding the key.

### 3. The Coin Callback Never Fires

**Symptom:** You registered an overlap, the player walks through coins, nothing happens.

**Common causes:**
- The callback context argument (the third `this`) is wrong or missing. Without it, `this` inside `collectCoin` is undefined, and if `collectCoin` references `this.score`, it throws silently and the callback appears to do nothing.
- You destroyed the coin inside the callback, which is fine — but if you also check `coin.active` somewhere and it's already false before the overlap callback, the overlap won't fire. This matters if you run the overlap check on the same coin twice in one frame (rare but possible with very large bodies).
- The coin's body is disabled. If you called `coin.disableBody(true, true)` earlier (e.g., from a previous collect), the body is gone and the overlap won't fire.

### 4. Scaling a Static Body Breaks Collision

**Symptom:** You called `setScale(2)` on a platform to make it wider, but the physics body stayed the original size.

**Fix:** Static bodies do not automatically resize when you scale the sprite. You must call `.refreshBody()` after scaling:
```js
this.platforms.create(400, 568, 'ground').setScale(2).refreshBody();
```
For dynamic bodies, `setScale` also doesn't auto-resize the body — use `body.setSize(w, h)` explicitly.

### 5. World Gravity Pushes Coins Down

**Symptom:** Coins you wanted to float in mid-air fall to the ground.

**Fix:** After creating the coin, set `coin.body.allowGravity = false`. This disables the world gravity contribution for that specific body without affecting anything else. The coin stays exactly where you placed it.

### 6. The Player Sticks to Walls

**Symptom:** When the player presses into a wall and jumps, they stick briefly or slide down too slowly.

**Cause:** The player's body is catching on the corner of a platform. The body is slightly wider than the visual, so the edge of the physics rectangle is touching the wall's physics rectangle.

**Fix:** Tune `body.setSize()` to make the player's body narrower than the sprite frame. Check with `debug: true`. Also ensure your platform sprites are placed precisely — a half-pixel misalignment between adjacent platforms can create invisible ledges that catch the player.

### 7. `body.blocked.down` Is Always False

**Symptom:** You check `body.blocked.down` for the ground check, but it's always false even when standing on the ground.

**Fix:** `blocked.down` is only populated *after* a collider is registered and collision has been resolved for the frame. If you check it in `create()` or before the collider registration, it will always be false. This should only be checked in `update()`, after the physics world has processed the frame.

### 8. Calling `coin.destroy()` Inside the Overlap Callback Throws

**Symptom:** You get an error like "Cannot read properties of null" after collecting a coin.

**Cause:** The overlap check might call your callback multiple times in the same frame if both objects' bodies are large enough to register multiple contact pairs. The second call receives an already-destroyed coin.

**Fix:** Guard at the top of the callback:
```js
collectCoin(player, coin) {
  if (!coin.active) return;  // already collected this frame
  coin.destroy();
  // ...
}
```

---

## Terms Used

**Arcade Physics** — Phaser's fast, AABB-based physics system. Opt-in, activated via the `physics` config key.

**AABB (Axis-Aligned Bounding Box)** — A rectangle whose sides are always parallel to the X and Y axes. Used for collision detection in Arcade Physics. No rotation support.

**Dynamic body** — A physics body that moves. Gravity, velocity, forces, and collision resolution are applied to it each frame.

**Static body** — A physics body that is fixed in place. The physics engine uses it as an immovable surface but applies no forces to it. Cheaper than dynamic.

**Velocity** — A body property (pixels/second in X and Y) representing how fast and in which direction the body moves.

**Acceleration** — A per-body force that accumulates into velocity each frame. Useful for smooth starts and stops.

**Drag** — A per-body resistance that reduces velocity each frame. Simulates friction without real friction math.

**Bounce** — A coefficient (0–1) controlling how much speed is retained after a collision. 0 = no bounce, 1 = perfect elastic.

**Gravity (world)** — A constant downward force applied to all dynamic bodies each frame, set in the physics config.

**`body.allowGravity`** — A per-body flag. Set to `false` to exempt a body from world gravity.

**`setCollideWorldBounds(true)`** — Prevents a body from leaving the canvas rectangle.

**`body.blocked.down`** — True when the bottom of this body is resting against a surface resolved by the physics engine. The canonical ground check for platformers.

**Collider** — A physics relationship between two objects (or groups) that makes them solid to each other. Registered with `this.physics.add.collider(...)`.

**Overlap** — A physics relationship that detects shared space without physical blocking. Registered with `this.physics.add.overlap(...)`. Fires a callback.

**processCallback** — Optional second gate function passed to collider/overlap. Return `true` to allow processing, `false` to skip.

**StaticGroup** — A container for static physics sprites. Created with `this.physics.add.staticGroup()`. Ideal for terrain.

**Group (physics)** — A container for dynamic physics sprites. Created with `this.physics.add.group()`. Ideal for enemies, projectiles, collectibles.

**`refreshBody()`** — Refreshes a static body's internal position cache after the sprite is scaled or moved. Required for collision to work correctly after changes.

**`body.setSize(w, h)` / `body.setOffset(x, y)`** — Adjust the physics body's dimensions and position within the sprite frame, independently of the visual.

**`Phaser.Input.Keyboard.JustDown(key)`** — Returns true only on the frame the key transitions from up to down. Use this instead of `key.isDown` for one-shot actions like jumping.

---

## Going Deeper

The jump feel in this lesson is functional but simple: fixed jump height, no coyote time, no variable jump. These are the first things to add to make the game feel great:

- **Coyote time** — allow the player to jump for a few frames after walking off a ledge. Track a `lastOnGroundTime` counter and compare it to `Date.now()` or the scene's `time` object.
- **Variable jump height** — reduce upward velocity when the jump key is released early, giving the player control over jump arc.
- **One-way platforms** — platforms the player can jump through from below. This requires a `processCallback` on the collider that checks the player's vertical position and velocity before allowing the collision.
- **Moving platforms** — Arcade Physics static bodies can't natively move and carry the player. You'd either use a tweened dynamic body (with `body.immovable = true`) or step up to a Tiled tilemap (rung 7), which handles this more cleanly.

The next rung — **Scenes, Scene Flow, and State Across Scenes** — takes this single-scene platformer and explodes it into a real game structure: a title screen, a gameplay scene, and a game-over screen that all hand off to each other while sharing the score you built here.
