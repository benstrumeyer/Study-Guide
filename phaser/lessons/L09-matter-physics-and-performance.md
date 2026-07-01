# Matter Physics and Performance Engineering
> **Two engines, one frame budget**: Know when to reach for Matter's realism, then keep the frame rate honest with pooling, batching, and a profiler.

**Tier:** Expert  ·  **Lesson handle:** Add a Matter-physics mini-level (stacked/rotating bodies or a constraint-based mechanic), then pool bullets/enemies and confirm via the profiler that frame time stays stable under load.

---

## Intuition

Imagine you are building a warehouse. Arcade Physics is a forklift: fast, predictable, axis-aligned, built to move rectangular pallets from A to B all day long. It cannot spin freely, it does not know about odd-shaped cargo, and it does not simulate cables or springs. For ninety percent of 2D games, that forklift is exactly what you want.

Matter.js is a crane: it can rotate freely, it can handle almost any polygon, it can suspend bodies from each other with constraints, and it does all of this with convincing real-world momentum. But cranes are slower to set up, more expensive to run, and overkill when all you needed was to move a pallet.

The first half of this lesson is about learning when to rent the crane, and then operating it correctly inside Phaser. The second half is about keeping the warehouse floor uncluttered — object pools, draw-call batching, camera culling, and reading a profiler — so that neither physics engine bogs the frame down.

By the end you will have a small playable level: bodies that topple, a constraint-based swinging platform, pooled projectiles, and a frame-time graph that stays flat under load.

---

## What's actually happening

### The two physics pipelines side by side

Phaser ships two physics engines as optional plugins, activated by the `physics` key in your game config.

**Arcade** runs a simplified fixed-step simulation: it checks axis-aligned bounding box (AABB) overlaps, applies velocity and acceleration, resolves penetration by separating rectangles or circles along a single axis, and calls your callbacks. Every calculation is bespoke C-style math — no general solver, no constraint graph. That is why it is fast and why it cannot rotate bodies.

**Matter** embeds the Matter.js library, a full rigid-body solver with:

- **Arbitrary convex polygons and compound bodies** — you can attach multiple shapes to one body.
- **Continuous rotation** — every body has an `angle` that the solver updates each step.
- **Constraints** — springs, hinges, distance joints, and chains between bodies.
- **Sensors** — bodies that participate in collision detection but exert no force (the Matter equivalent of Arcade's `overlap`).
- **Collision categories and masks** — bit-field filtering so bodies only "see" the groups they care about.

Matter runs its own internal world (`Matter.World`, `Matter.Engine`) that Phaser wraps. Each frame Phaser calls `Engine.update()` with the elapsed time, then syncs every registered game object's position and rotation back to screen coordinates.

### The Matter world inside Phaser

When you set `physics: { default: 'matter' }`, Phaser creates `this.matter` in every scene. The important namespaces:

| Accessor | What it gives you |
|---|---|
| `this.matter.world` | The Phaser wrapper around `Matter.World` — gravity, bounds, events |
| `this.matter.add` | Factory for bodies, images, sprites, constraints |
| `this.matter.body` | Thin wrapper around `Matter.Body` static methods |
| `this.matter.bodies` | Thin wrapper around `Matter.Bodies` (primitives) |

Unlike Arcade, where the physics body is a subordinate component of a game object, Matter lets you think of the physics body first and the game object as a visual hat it wears. That shift in mental model matters: the body lives in `Matter.World`; the Phaser sprite just mirrors its position.

### Collision events in Matter

Arcade fires callbacks on a per-pair, per-frame basis through `addCollider` / `addOverlap`. Matter works differently: the world emits events.

```js
this.matter.world.on('collisionstart', (event) => {
  event.pairs.forEach(pair => {
    const { bodyA, bodyB } = pair;
    // bodyA and bodyB are raw Matter.Body objects
    // attach a label when you create the body to identify it here
  });
});
```

There are three events: `collisionstart`, `collisionactive` (fires every step while bodies touch), and `collisionend`. You filter by the `label` property you set on each body at creation time.

### Collision categories and masks

Every Matter body has a `collisionFilter` object with three fields: `category`, `mask`, and `group`. These are bit fields (powers of two).

```js
const CATEGORY_PLAYER   = 0x0001;
const CATEGORY_ENEMY    = 0x0002;
const CATEGORY_BULLET   = 0x0004;
const CATEGORY_TERRAIN  = 0x0008;

// A bullet collides with enemies and terrain, not other bullets or the player
bulletBody.collisionFilter = {
  category: CATEGORY_BULLET,
  mask: CATEGORY_ENEMY | CATEGORY_TERRAIN
};
```

If `(bodyA.category & bodyB.mask) !== 0 && (bodyB.category & bodyA.mask) !== 0`, a collision is tested. Otherwise the pair is skipped entirely — this is your first and cheapest performance lever in a dense Matter scene.

### Constraints

A constraint links two bodies (or a body to a fixed world point) with a spring-like force. The key parameters:

- **`pointA` / `pointB`** — attachment offsets from each body's centre.
- **`length`** — the rest length. When the actual distance exceeds this, the constraint pulls; when it is less, it pushes (if `stiffness` is high enough).
- **`stiffness`** — 0 is a rubber band, 1 is a rigid rod. For a visible chain, values around 0.1–0.5 feel natural.
- **`damping`** — how fast oscillation dies out.

```js
const swing = this.matter.add.constraint(anchorBody, platformBody, 150, 0.05, {
  pointA: { x: 0, y: 0 },
  pointB: { x: 0, y: -40 },
  damping: 0.02
});
```

Phaser does not render constraints automatically. You either draw them manually in the `update` loop with a `Graphics` object or enable the Matter debug renderer temporarily.

### The cost of physics

Matter's solver is an O(n²) broad-phase in the naive case (though it uses a spatial hash to reduce this). Every active body is re-evaluated every step. The practical ceiling depends on the target device, but you will typically feel the squeeze when you have hundreds of simultaneously simulated dynamic bodies. Three levers keep you under budget:

1. **Collision filtering** — skip pairs that cannot interact.
2. **Sleeping** — Matter can put stationary bodies to sleep (`this.matter.world.engine.enableSleeping = true`). Sleeping bodies are excluded from the solver until something wakes them.
3. **Object pooling** — do not create and destroy bodies on the fly; recycle them.

---

## The workflow (copy this)

### Step 1 — Enable Matter in the game config

```js
const config = {
  type: Phaser.AUTO,
  width: 960,
  height: 540,
  physics: {
    default: 'matter',
    matter: {
      gravity: { y: 1 },
      debug: true          // turn off in production; shows body outlines
    }
  },
  scene: [Preloader, MatterLevel]
};
```

> You cannot mix Arcade and Matter on the same game object. You can run both systems simultaneously in the same scene (both plugins active, different objects enrolled in each), but that is an advanced pattern and usually a sign you should pick one.

### Step 2 — Build the static ground and walls

Static bodies have infinite mass and never move. Use them for terrain.

```js
// In create():
this.matter.add.rectangle(480, 535, 960, 10, { isStatic: true, label: 'ground' });
this.matter.add.rectangle(5,   270, 10,  540, { isStatic: true, label: 'wall-left' });
this.matter.add.rectangle(955, 270, 10,  540, { isStatic: true, label: 'wall-right' });
```

### Step 3 — Stack dynamic bodies

```js
for (let col = 0; col < 5; col++) {
  for (let row = 0; row < 4; row++) {
    this.matter.add.image(
      300 + col * 50,
      450 - row * 50,
      'crate',        // texture key
      null,
      { restitution: 0.3, friction: 0.8, label: 'crate' }
    );
  }
}
```

`restitution` is bounciness (0–1); `friction` is surface grip. `matter.add.image` creates a Phaser Image whose position and rotation are driven by a Matter rectangle body matched to the texture dimensions.

### Step 4 — Add a constraint-based swinging platform

```js
// An invisible anchor pinned to the ceiling
const anchor = this.matter.add.circle(480, 50, 5, { isStatic: true, isSensor: true });

// The platform
const platform = this.matter.add.image(480, 220, 'plank', null, {
  friction: 1,
  label: 'platform'
});

// Connect them
this.matter.add.constraint(anchor, platform.body, 170, 0.04, {
  damping: 0.01
});
```

Give the platform a small horizontal nudge in `create()` so it starts swinging:
```js
this.matter.body.setVelocity(platform.body, { x: 3, y: 0 });
```

### Step 5 — Collision categories and sensors

Define your bit flags at the top of the scene class or in a shared constants file:

```js
const CAT = {
  TERRAIN:  0x0001,
  PLAYER:   0x0002,
  CRATE:    0x0004,
  BULLET:   0x0008,
};
```

When you create each body, set the filter:

```js
// Player collides with terrain and crates
playerBody.collisionFilter = {
  category: CAT.PLAYER,
  mask: CAT.TERRAIN | CAT.CRATE
};

// Sensor zone at the level exit — detects player, blocks nothing
this.matter.add.rectangle(900, 460, 60, 80, {
  isStatic: true,
  isSensor: true,
  label: 'exit',
  collisionFilter: { category: CAT.TERRAIN, mask: CAT.PLAYER }
});
```

Listen for the sensor trigger:

```js
this.matter.world.on('collisionstart', (event) => {
  for (const pair of event.pairs) {
    const labels = [pair.bodyA.label, pair.bodyB.label];
    if (labels.includes('exit') && labels.includes('player')) {
      this.scene.start('NextLevel');
    }
  }
});
```

### Step 6 — Build an object pool for projectiles

Never `destroy()` a game object inside a tight loop. Instead, maintain a pool of sleeping objects and wake them on demand.

```js
class BulletPool {
  constructor(scene, size = 30) {
    this.scene = scene;
    this.pool  = [];

    for (let i = 0; i < size; i++) {
      const b = scene.matter.add.image(-100, -100, 'bullet', null, {
        isSensor: true,
        label: 'bullet',
        collisionFilter: { category: CAT.BULLET, mask: CAT.CRATE | CAT.TERRAIN }
      });
      b.setActive(false).setVisible(false);
      scene.matter.body.setMass(b.body, 0.1);
      this.pool.push(b);
    }
  }

  fire(x, y, vx, vy) {
    const b = this.pool.find(o => !o.active);
    if (!b) return;               // pool exhausted — drop the shot

    b.setPosition(x, y);
    b.setActive(true).setVisible(true);
    this.scene.matter.body.setVelocity(b.body, { x: vx, y: vy });
    return b;
  }

  recycle(bullet) {
    this.scene.matter.body.setPosition(bullet.body, { x: -200, y: -200 });
    this.scene.matter.body.setVelocity(bullet.body, { x: 0, y: 0 });
    bullet.setActive(false).setVisible(false);
  }
}
```

In your collision handler, call `pool.recycle(bullet)` instead of `bullet.destroy()`.

### Step 7 — Enable body sleeping

```js
// In create(), after the world is configured:
this.matter.world.engine.enableSleeping = true;
```

Bodies that have been nearly stationary for a few frames will sleep. The solver skips them entirely until another body disturbs them. This alone can cut simulation cost dramatically in a level full of scattered crates.

### Step 8 — Cull off-screen objects

In `update()`, move inactive pool members out of the world bounds so the broad-phase never tests them:

```js
// Already handled by the recycle() method above — placing at -200, -200 keeps them
// away from everything. For enemies, add a visibility check:
this.enemies.forEach(e => {
  const cam = this.cameras.main;
  e.setVisible(
    e.x > cam.scrollX - 100 &&
    e.x < cam.scrollX + cam.width + 100
  );
  // Optionally put them to sleep manually when far off-screen:
  if (/* off-screen */ ) {
    Matter.Sleeping.set(e.body, true);
  }
});
```

### Step 9 — Profile with the browser dev tools

Open Chrome DevTools → **Performance** tab. Record five seconds of play:

1. Look at the **Main** thread flame graph. Find the repeating blocks labeled roughly `requestAnimationFrame → Phaser.Game.step`.
2. Inside each frame, you will see subdivisions. Look for a thick block labeled `Engine.update` — that is your Matter step cost.
3. A frame that comfortably fits in 16.6 ms (60 fps) will have total main-thread work below that ceiling. If `Engine.update` alone consumes 10 ms, you have too many active bodies.
4. Look for GC (garbage collection) spikes — jagged sawtooth patterns. These usually mean you are allocating vectors or arrays every frame. Common culprits:

```js
// BAD — allocates a new object every frame
const vel = { x: speed, y: 0 };
this.matter.body.setVelocity(b, vel);

// BETTER — reuse a single object
this._vel = this._vel || { x: 0, y: 0 };
this._vel.x = speed;
this._vel.y = 0;
this.matter.body.setVelocity(b, this._vel);
```

5. The **Layers** panel or the Phaser **WebGL renderer debug** can show draw call counts. Every texture switch is a draw call. Group sprites that share a texture (or use a texture atlas so they all share one) to minimize batching breaks.

### Step 10 — Switch to texture atlases to reduce draw calls

If you loaded individual PNGs:

```js
// BEFORE — each texture is its own draw call group
this.load.image('crate',  'assets/crate.png');
this.load.image('bullet', 'assets/bullet.png');
this.load.image('plank',  'assets/plank.png');
```

Pack them into a single atlas (use TexturePacker, Shoebox, or the free gdx-texture-packer):

```js
// AFTER — one texture, one draw call batch for all three
this.load.atlas('game-atlas', 'assets/game-atlas.png', 'assets/game-atlas.json');

// Reference by frame name
this.matter.add.image(x, y, 'game-atlas', 'crate');
this.matter.add.image(x, y, 'game-atlas', 'bullet');
this.matter.add.image(x, y, 'game-atlas', 'plank');
```

The Phaser WebGL renderer batches all draw calls that share the same texture and blend mode into a single GPU submission. One atlas = one batch for everything in it.

---

## Produce the artifact

Below is a complete, self-contained scene you can drop into a Phaser project. It demonstrates everything in this lesson: stacked dynamic bodies, a swinging constraint platform, a bullet pool, sleeping bodies, collision filtering, and a live FPS counter. Fill in your own texture keys and asset paths; the structure is what matters.

```js
// constants.js (or top of your scene file)
const CAT = {
  TERRAIN:  0x0001,
  PLAYER:   0x0002,
  CRATE:    0x0004,
  BULLET:   0x0008,
};

// ----------------------------------------------------------------
// BulletPool
// ----------------------------------------------------------------
class BulletPool {
  constructor(scene, size = 30) {
    this.scene = scene;
    this.pool  = [];
    this._vel  = { x: 0, y: 0 };   // reusable vector — no per-fire allocation

    for (let i = 0; i < size; i++) {
      const b = scene.matter.add.image(-200, -200, 'game-atlas', 'bullet', {
        isSensor: true,
        ignoreGravity: true,
        label: 'bullet',
        collisionFilter: {
          category: CAT.BULLET,
          mask: CAT.CRATE | CAT.TERRAIN
        }
      });
      b.setActive(false).setVisible(false);
      this.pool.push(b);
    }
  }

  fire(x, y, vx, vy) {
    const b = this.pool.find(o => !o.active);
    if (!b) return null;

    this.scene.matter.body.setPosition(b.body, { x, y });
    b.setPosition(x, y).setActive(true).setVisible(true);

    this._vel.x = vx;
    this._vel.y = vy;
    this.scene.matter.body.setVelocity(b.body, this._vel);
    return b;
  }

  recycle(bullet) {
    this.scene.matter.body.setPosition(bullet.body, { x: -200, y: -200 });
    this._vel.x = 0; this._vel.y = 0;
    this.scene.matter.body.setVelocity(bullet.body, this._vel);
    bullet.setActive(false).setVisible(false);
  }
}

// ----------------------------------------------------------------
// MatterLevel scene
// ----------------------------------------------------------------
class MatterLevel extends Phaser.Scene {
  constructor() { super('MatterLevel'); }

  preload() {
    // Replace with your actual atlas path
    this.load.atlas('game-atlas', 'assets/game-atlas.png', 'assets/game-atlas.json');
  }

  create() {
    // --- World setup ---
    this.matter.world.engine.enableSleeping = true;
    this.matter.world.setBounds(0, 0, 960, 540);

    // --- Static terrain ---
    const ground = this.matter.add.rectangle(480, 535, 960, 10, {
      isStatic: true, label: 'terrain',
      collisionFilter: { category: CAT.TERRAIN, mask: CAT.PLAYER | CAT.CRATE | CAT.BULLET }
    });

    this.matter.add.rectangle(5,   270, 10, 540, { isStatic: true, label: 'terrain',
      collisionFilter: { category: CAT.TERRAIN, mask: CAT.PLAYER | CAT.CRATE | CAT.BULLET } });
    this.matter.add.rectangle(955, 270, 10, 540, { isStatic: true, label: 'terrain',
      collisionFilter: { category: CAT.TERRAIN, mask: CAT.PLAYER | CAT.CRATE | CAT.BULLET } });

    // --- Stacked crates ---
    this.crates = [];
    for (let col = 0; col < 5; col++) {
      for (let row = 0; row < 4; row++) {
        const c = this.matter.add.image(
          560 + col * 52, 490 - row * 52,
          'game-atlas', 'crate',
          {
            restitution: 0.2,
            friction: 0.9,
            label: 'crate',
            collisionFilter: {
              category: CAT.CRATE,
              mask: CAT.TERRAIN | CAT.CRATE | CAT.PLAYER | CAT.BULLET
            }
          }
        );
        this.crates.push(c);
      }
    }

    // --- Swinging platform via constraint ---
    const anchor = this.matter.add.circle(240, 40, 6, {
      isStatic: true, isSensor: true, label: 'anchor'
    });

    this.platform = this.matter.add.image(240, 210, 'game-atlas', 'plank', null, {
      friction: 1,
      restitution: 0,
      label: 'platform',
      collisionFilter: {
        category: CAT.TERRAIN,
        mask: CAT.PLAYER | CAT.CRATE
      }
    });

    this.matter.add.constraint(anchor, this.platform.body, 170, 0.04, {
      damping: 0.02
    });

    // Kick it so it swings from the start
    this.matter.body.setVelocity(this.platform.body, { x: 4, y: 0 });

    // --- Player (simple rectangle body) ---
    this.player = this.matter.add.image(80, 460, 'game-atlas', 'player', null, {
      friction: 0.5,
      restitution: 0,
      inertia: Infinity,   // prevent rotation — common for character controllers
      label: 'player',
      collisionFilter: {
        category: CAT.PLAYER,
        mask: CAT.TERRAIN | CAT.CRATE
      }
    });

    // --- Bullet pool ---
    this.bullets = new BulletPool(this, 30);

    // --- Collision events ---
    this.matter.world.on('collisionstart', this.onCollision, this);

    // --- Input ---
    this.cursors  = this.input.keyboard.createCursorKeys();
    this.fireKey  = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.SPACE);
    this._fireCD  = 0;  // cooldown in ms

    // --- HUD: FPS counter ---
    this.fpsText = this.add.text(10, 10, '', {
      font: '14px monospace', fill: '#00ff00'
    }).setDepth(100).setScrollFactor(0);

    // --- Debug toggle ---
    this.input.keyboard.addKey('D').on('down', () => {
      this.matter.world.drawDebug = !this.matter.world.drawDebug;
    });
  }

  onCollision(event) {
    for (const pair of event.pairs) {
      const labels = [pair.bodyA.label, pair.bodyB.label].sort().join(':');

      if (labels === 'bullet:crate') {
        // Find which body is the bullet
        const bulletBody = pair.bodyA.label === 'bullet' ? pair.bodyA : pair.bodyB;
        const bulletSprite = bulletBody.gameObject;
        if (bulletSprite) this.bullets.recycle(bulletSprite);
      }

      if (labels === 'bullet:terrain') {
        const bulletBody = pair.bodyA.label === 'bullet' ? pair.bodyA : pair.bodyB;
        const bulletSprite = bulletBody.gameObject;
        if (bulletSprite) this.bullets.recycle(bulletSprite);
      }
    }
  }

  update(time, delta) {
    // --- Player movement ---
    const speed  = 5;
    const onFloor = this.matter.world.getAllBodies().some(b => {
      // Simplified ground check: player Y close to ground
      return this.player.y > 490;
    });

    const vel = { x: 0, y: this.player.body.velocity.y };

    if (this.cursors.left.isDown)  vel.x = -speed;
    if (this.cursors.right.isDown) vel.x =  speed;
    if (this.cursors.up.isDown && onFloor) vel.y = -12;

    this.matter.body.setVelocity(this.player.body, vel);

    // --- Firing ---
    this._fireCD -= delta;
    if (Phaser.Input.Keyboard.JustDown(this.fireKey) || (this.fireKey.isDown && this._fireCD <= 0)) {
      this.bullets.fire(this.player.x + 20, this.player.y, 18, 0);
      this._fireCD = 200;
    }

    // --- Auto-recycle bullets that leave bounds ---
    this.bullets.pool.forEach(b => {
      if (b.active && (b.x < -50 || b.x > 1010 || b.y > 560)) {
        this.bullets.recycle(b);
      }
    });

    // --- FPS display ---
    this.fpsText.setText(`FPS: ${Math.round(this.game.loop.actualFps)}  Bodies: ${this.matter.world.getAllBodies().length}`);
  }
}

// ----------------------------------------------------------------
// Game boot
// ----------------------------------------------------------------
new Phaser.Game({
  type: Phaser.AUTO,
  width: 960,
  height: 540,
  backgroundColor: '#1a1a2e',
  physics: {
    default: 'matter',
    matter: {
      gravity: { y: 1.2 },
      debug: false
    }
  },
  scene: [MatterLevel]
});
```

### Checklist before you call it done

- [ ] Stacked crates topple when the player walks into them
- [ ] Platform swings continuously and the player can ride it
- [ ] Firing the space bar shoots a bullet that disappears on hitting a crate or wall (no `destroy()` called — pool recycles)
- [ ] FPS counter stays at or near your monitor's refresh rate even with all 20 crates in motion
- [ ] Pressing D toggles the Matter debug overlay — you can see body outlines and constraint lines
- [ ] Recording a Performance trace in Chrome DevTools shows no GC sawtooth during sustained fire

---

## Pitfalls

### Pitfall 1 — Treating Matter bodies like Arcade bodies

Arcade bodies are components of Phaser game objects. Matter bodies are first-class citizens that game objects *mirror*. If you call `sprite.setVelocity()` (the Phaser image method), it may not reach the physics body correctly. Always go through `this.matter.body.setVelocity(sprite.body, ...)` or `this.matter.setVelocity(sprite, ...)`.

**Fix:** When in doubt, access `sprite.body` and use the `Matter.Body` static methods, or the `this.matter.body` Phaser wrapper.

### Pitfall 2 — Rotations you did not ask for

By default Matter bodies rotate freely when hit asymmetrically. For a player character this looks wrong — they spin and fall over. Set `inertia: Infinity` (or `fixedRotation: true` in some Phaser versions) to lock the angle.

**Fix:**
```js
this.matter.add.image(x, y, 'player', null, { inertia: Infinity });
// or after creation:
this.matter.body.setInertia(playerBody, Infinity);
```

### Pitfall 3 — Collision events firing on sensor bodies that should not react

A sensor with `isSensor: true` still generates `collisionstart` events. If you forget to label bodies, every pair of bodies — including sensors you are using as invisible triggers — ends up in the collision handler with no way to tell what they are.

**Fix:** Always set `label` on every body at creation time. Make the label descriptive enough to reconstruct what happened from `pair.bodyA.label` and `pair.bodyB.label` alone.

### Pitfall 4 — Allocating objects every frame

The most common GC-pressure mistake is creating a plain object `{ x, y }` every `update()` call as a temporary velocity or position vector. Thousands of these pile up and cause the garbage collector to pause the main thread mid-frame.

**Fix:** Define a reusable object on `this` (or inside your pool class) and mutate its properties rather than constructing a new one.

### Pitfall 5 — Destroying pool members instead of recycling them

Calling `sprite.destroy()` removes the Phaser game object *and* the Matter body from the world permanently. Your pool no longer holds a valid reference, your pool size shrinks each time, and eventually nothing fires.

**Fix:** Never call `destroy()` on pooled objects. Move them off-screen, zero their velocity, and mark them inactive.

### Pitfall 6 — Too many dynamic bodies active simultaneously

Matter's broad-phase spatial hash reduces collision checks but does not eliminate them. One hundred simultaneous rotating bodies on a mobile device will drop the frame rate sharply.

**Fix:** Combine sleeping (`enableSleeping = true`) with manual off-screen sleeps and tight collision masks. Profile first — measure how many bodies are actually in the solver each frame before reaching for more complex solutions.

### Pitfall 7 — Forgetting that the debug renderer is WebGL expensive

`matter.world.debug = true` draws dozens of vector strokes per body every frame. It is useful during development but can itself tank the frame rate in a scene with many bodies, giving you a misleading performance picture.

**Fix:** Turn it off before profiling. Toggle it only when debugging physics shape placement.

### Pitfall 8 — Not accounting for the browser gesture requirement with audio

This is inherited from earlier lessons, but worth repeating at the expert tier: browsers block audio until the user has gestured. If you attach sound effects to collision events (a natural impulse), they will silently fail on first load. Always unlock audio in a pointer-down or key-down handler before the first sound.

### Pitfall 9 — Mixing Arcade and Matter on the same object

Enrolling a game object in both `this.physics.add` (Arcade) and `this.matter.add` (Matter) produces undefined behavior. The two systems will fight over the object's position.

**Fix:** Pick one physics system per object. If you genuinely need both systems in a scene for different object groups, be meticulous about which factory you use for which group and never cross the streams.

---

## Terms used

**Matter.js** — The underlying open-source rigid-body physics library that Phaser wraps. Not written by Phaser's author; Phaser provides the integration layer.

**Static body** — A physics body with infinite mass. Other bodies collide with it but it never moves. Used for terrain, walls, and platforms that the player cannot push.

**Dynamic body** — A physics body with finite mass, subject to forces, gravity, and collision response. The default kind when you call `matter.add.image()` or `matter.add.rectangle()`.

**Sensor** — A Matter body with `isSensor: true`. It generates collision events but does not exert forces. Used for trigger zones, collectibles, level exits.

**Constraint** — A force relationship between two bodies (or a body and a world point) that keeps them within a desired distance or angle. Phaser exposes these via `matter.add.constraint()`.

**Collision filter** — The `{ category, mask, group }` bit-field object on each Matter body that controls which pairs of bodies are tested. The cheapest way to reduce collision checks.

**Collision category** — A power-of-two integer flag representing a group of bodies. Typically defined as named constants.

**Collision mask** — A bitwise OR of the categories that a given body should collide with. If `(bodyA.category & bodyB.mask) === 0`, the pair is skipped.

**`collisionstart` / `collisionactive` / `collisionend`** — The three world-level events Matter fires. Compare to Arcade's per-pair callbacks; these are array-of-pairs events you filter yourself.

**Object pool** — A pre-allocated collection of inactive game objects held in reserve. When a new instance is needed, one is taken from the pool and configured; when done, it is returned rather than destroyed.

**Texture atlas** — A single PNG containing many sprite frames, plus a JSON manifest mapping frame names to pixel rectangles. All frames sharing the atlas share a draw call batch in WebGL.

**Draw call** — A single GPU submission command. Minimising draw calls is a primary WebGL performance strategy.

**Sleeping** — A Matter optimisation where bodies with near-zero velocity are excluded from the solver until disturbed. Enabled via `matter.world.engine.enableSleeping = true`.

**Inertia** — Resistance to rotational change. Setting `inertia: Infinity` prevents a body from rotating at all, useful for character controllers.

**GC pause (garbage collection pause)** — A main-thread stall caused by the JavaScript engine reclaiming unused memory. In games, these appear as frame-time spikes. Minimised by avoiding per-frame allocations.

**Broad-phase** — The first pass of collision detection, which quickly eliminates pairs that are definitely not touching (typically using a spatial hash or bounding-box grid). Only surviving pairs go to the more expensive narrow-phase.

**Narrow-phase** — The precise collision test between two potentially-touching bodies that computes exact contact points and normals.

**`restitution`** — The bounciness coefficient of a body (0 = no bounce, 1 = perfectly elastic). Part of the material properties on a Matter body.

**`friction`** — The surface grip coefficient. Higher values slow sliding more aggressively.

---

## Going deeper

**Compound bodies.** This lesson used simple rectangle and circle primitives. Matter supports `Matter.Body.create()` with multiple `parts`, letting you bolt together irregular shapes — an L-shaped block, a hollow ring, a character with a rounded bottom and a flat head. Study the `Matter.Bodies.fromVertices()` function, which uses the poly-decomp library to slice concave polygons into convex pieces. Phaser exposes this through `matter.add.fromVertices()`.

**Rope and chain simulation.** A chain is just a series of small bodies connected by constraints with low stiffness. You can render it with a `Graphics` object that traces each body's position in `update()`. This pattern underpins destructible bridges, swinging axes, and grappling hooks.

**Fixed-step physics.** Phaser's Matter integration passes the raw delta time to `Engine.update()`, which can cause jitter if `delta` varies. For precision games, cap delta to a fixed step (typically 16 ms) and run multiple sub-steps if delta was large. Look at `Matter.Runner` documentation for the canonical approach.

**WebGL vs Canvas.** Phaser's `Phaser.AUTO` picks WebGL when available. WebGL uses the GPU for batched draw calls and texture sampling — dramatically faster for many sprites. Canvas falls back to CPU 2D rendering, which does not batch. If you must support low-end devices that lack WebGL, expect to reduce active body counts and sprite counts substantially. Profile on actual target hardware, not your development machine.

**Profiling deeper than the Performance tab.** The browser's Performance tab shows wall-clock time. For frame-by-frame physics cost, look at `this.matter.world.engine.timing` (exposed by Matter.js) for the last step duration. You can plot this in real time with a simple `Graphics` object to build an in-game profiler overlay — useful when DevTools itself skews timing.

**The next rung — Shipping and whole-game architecture (L10)** — takes everything built across nine lessons and asks: how do you bundle this, scale it responsively across screen sizes, package it for Steam or itch.io, and organise the entire codebase around an explicit state machine rather than loosely coupled scenes? The performance discipline you built here is what makes shipping a real game tractable.
