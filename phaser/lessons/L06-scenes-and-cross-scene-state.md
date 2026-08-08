# Scenes, Scene Flow, and State Across Scenes
> **Break the single-scene crutch**: orchestrate Boot → Menu → Game → GameOver with score carried cleanly through the registry, and a HUD scene running in parallel.

**Tier:** Intermediate  ·  **Lesson handle:** Wire a Boot → Menu → Game → GameOver flow where score carries between scenes via the registry, and a HUD scene runs in parallel over the gameplay scene.

---

## Intuition

Picture a theater. The house has one stage, but a production team swaps sets between acts — the audience never sees the stagehands, only a clean transition from the dining room in Act I to the rooftop in Act II. One set runs at a time (usually), but the director can layer a scrim in front of the main backdrop while keeping both pieces of scenery live on stage simultaneously.

Phaser scenes work exactly like this. Your `Phaser.Game` instance is the theater. Each `Scene` class is a set — it has its own sprites, physics bodies, cameras, update loop, and input listeners. The `SceneManager` is the stage manager calling cues. You, the developer, decide which scenes are active, which are sleeping, which are paused, and which are running in parallel — all at runtime.

Before scenes, every Phaser game lived in one giant class. The menu, the gameplay, the pause screen, the game-over screen all shared the same `create()` and `update()`. By the time you added a second enemy type it was chaos. Scenes give you natural, enforced walls between states of your game. Cross those walls deliberately and explicitly — or the chaos comes back.

The secondary trap is state. Once you have four scenes, where does the player's score live? If `GameScene` owns a `this.score` property, `GameOverScene` can't read it. If you reach for `window.gameScore = 42`, you've created a global — fragile, invisible, and untestable. Phaser ships a purpose-built answer: the **registry**, a shared key-value store that any scene can read or write, and that fires change events automatically. That's the tool you'll use today.

---

## What's Actually Happening

### The Scene Class and Its Lifecycle

Every scene is a class that extends `Phaser.Scene`. Phaser calls five lifecycle methods on it in order:

```
init(data)   →  preload()  →  create()  →  update(time, delta)  →  shutdown()
```

- **`init(data)`** — runs first, before assets load. The optional `data` argument is whatever object was passed to `scene.start(key, data)` or `scene.launch(key, data)`. Use it to receive configuration from another scene.
- **`preload()`** — the loader runs here. Phaser suspends the update loop until all queued assets resolve.
- **`create()`** — assets are ready; build the scene graph here.
- **`update(time, delta)`** — called every rendered frame while the scene is active.
- **`shutdown()`** — fires when the scene stops. Clean up timers, listeners, and anything not automatically destroyed.

There is also **`destroy()`**, which fires when the scene is removed from the game entirely (rare — usually you just stop/start, not remove).

The key insight: `shutdown()` is called every time a scene stops. If you restart a scene via `scene.start()`, `shutdown()` fires, then `init → preload → create` run again fresh. This means `this.score = 0` in `create()` resets every restart — which is what you want for a new game, but not for score you're trying to preserve. Hence: the registry.

### The SceneManager

`this.scene` inside any scene class is a **ScenePlugin** — a thin facade over the global `SceneManager`. Its most useful methods:

| Method | What it does |
|---|---|
| `this.scene.start(key, data?)` | Stop the current scene; start named scene. Runs the full lifecycle. |
| `this.scene.launch(key, data?)` | Start named scene **without** stopping current scene. Both run in parallel. |
| `this.scene.stop(key?)` | Stop a scene (triggers shutdown). Default key = current scene. |
| `this.scene.pause(key?)` | Freeze update loop; scene stays rendered. |
| `this.scene.resume(key?)` | Unfreeze. |
| `this.scene.sleep(key?)` | Pause AND hide (update stops, render stops). Cheaper than pause for off-screen scenes. |
| `this.scene.wake(key?)` | Un-sleep. |
| `this.scene.switch(key)` | Sleep current scene, start/wake target. Fast round-trip. |
| `this.scene.get(key)` | Get a reference to another live scene instance. |
| `this.scene.sendToBack()` / `bringToTop()` | Control render order among parallel scenes. |

```mermaid
stateDiagram-v2
    [*] --> Active: start() / launch()
    Active --> Paused: pause()
    Paused --> Active: resume()
    Active --> Sleeping: sleep()
    Sleeping --> Active: wake()
    Active --> Stopped: stop()
    Paused --> Stopped: stop()
    Sleeping --> Stopped: stop()
    Stopped --> [*]
```
*A scene is always in exactly one of these states — paused keeps it rendering, sleeping stops rendering too, which is the distinction Pitfall 6 turns on.*

### Parallel Scenes and the HUD Pattern

When you call `this.scene.launch('HUDScene')` from inside `GameScene`, both scenes run simultaneously. They each have their own `update()` call each frame. HUDScene draws on top of GameScene by default (launched scenes land at the top of the display stack).

This is the canonical way to build a HUD: a separate scene with its own fixed camera that never scrolls, showing score, health, and minimap, while the main GameScene scrolls freely underneath. The two scenes communicate via the registry or events — never by reaching directly into each other's properties.

### Passing Data at Scene Start

The simplest, most explicit way to hand data to the next scene is via the `data` argument:

```js
// In GameScene:
this.scene.start('GameOverScene', { score: this.registry.get('score'), wave: 3 });

// In GameOverScene:
init(data) {
  this.finalScore = data.score;
  this.wave = data.wave;
}
```

This is fine for one-way, at-transition transfers. It does not survive scene restarts, and you have to thread the data through every transition manually. For anything that needs to persist across multiple scenes or survive a restart, the registry is cleaner.

### The Registry

`this.registry` is available on every scene and points to the same `Phaser.Data.DataManager` instance hanging off the `Game` object. It is a simple key-value store:

```js
// Write
this.registry.set('score', 0);
this.registry.inc('score', 10);   // convenience: increment by 10

// Read
const score = this.registry.get('score');

// Listen for changes (from any scene)
this.registry.events.on('changedata-score', (parent, value) => {
  this.scoreText.setText(`Score: ${value}`);
});
```

The event name pattern `changedata-<key>` fires whenever that specific key changes. You can also listen to `changedata` for all changes, but prefer the specific key form to avoid cross-talk.

Because the registry lives on `this.game.registry`, it survives scene transitions completely. BootScene sets initial values, GameScene increments them, HUDScene reacts to changes, and GameOverScene reads the final tally — all without a single global variable.

### Scene-to-Scene Events via the Event Emitter

Sometimes you want to signal something richer than a data change. GameScene might want to tell HUDScene "player just picked up a shield power-up — flash the icon." The registry event would technically work, but a dedicated event is cleaner:

```js
// GameScene — emit on the scene's own EventEmitter
this.events.emit('powerup-collected', { type: 'shield' });

// HUDScene — listen on the GameScene's emitter
// (get the scene reference first)
const gameScene = this.scene.get('GameScene');
gameScene.events.on('powerup-collected', (data) => {
  this.flashIcon(data.type);
}, this);
```

The `this` context argument at the end of `on()` matters: Phaser uses it to auto-clean listeners when the scene shuts down if you registered them with `this.events.once()` or use the scene's own system. When listening to another scene's events from a third scene, clean up manually in `shutdown()`:

```js
shutdown() {
  const gameScene = this.scene.get('GameScene');
  if (gameScene) {
    gameScene.events.off('powerup-collected', this.handlePowerup, this);
  }
}
```

Alternatively, emit on `this.game.events` — the global game event bus — and listen there from any scene without needing a scene reference. Use this sparingly; it's a global pub/sub, which can get messy.

---

## The Workflow (Copy This)

1. **Plan your scene graph first.** Write down the scenes and their transitions as a state machine before writing code. For today's artifact: `BootScene → MenuScene → GameScene (+ HUDScene in parallel) → GameOverScene → MenuScene`.

2. **Register all scenes in the game config.** Order matters for the initial active scene — put Boot first. All other scenes are dormant until launched.

3. **Write BootScene.** It should: set default registry values, optionally preload a progress-bar asset, then immediately `this.scene.start('MenuScene')`. No game objects, no user interaction.

4. **Write MenuScene.** Display a title and a "Play" button. On click, `this.scene.start('GameScene')`.

5. **Write GameScene.** In `create()`: launch HUDScene in parallel. In your score logic: `this.registry.inc('score', points)` rather than a local variable. On game-over condition: stop HUDScene, then `this.scene.start('GameOverScene')`.

6. **Write HUDScene.** In `create()`: create score text. Listen to `changedata-score` on `this.registry`. In `shutdown()`: clean up any listeners you added to external emitters.

7. **Write GameOverScene.** In `create()`: read `this.registry.get('score')` and display it. Provide restart and menu buttons.

8. **Test each transition individually** before wiring them together. Use `this.scene.start('GameScene')` directly from the browser console (`game.scene.start('GameScene')`) to skip the menu during iteration.

9. **Verify shutdown fires cleanly.** Add `console.log('shutdown', this.scene.key)` to every scene's `shutdown()` during development. If a scene never shuts down when expected, you have a dangling parallel launch.

---

## Produce the Artifact

Below is the complete wiring. Each class is shown in its own file; combine into one file for a quick prototype, split for anything you'll maintain.

### `main.js` — Game Config

```js
import Phaser from 'phaser';
import BootScene    from './scenes/BootScene.js';
import MenuScene    from './scenes/MenuScene.js';
import GameScene    from './scenes/GameScene.js';
import HUDScene     from './scenes/HUDScene.js';
import GameOverScene from './scenes/GameOverScene.js';

const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 600,
  backgroundColor: '#1a1a2e',
  physics: {
    default: 'arcade',
    arcade: { gravity: { y: 0 }, debug: false }
  },
  scene: [BootScene, MenuScene, GameScene, HUDScene, GameOverScene]
};

export default new Phaser.Game(config);
```

The `scene` array determines registration order. The first entry auto-starts; all others sleep until called.

---

### `scenes/BootScene.js`

```js
export default class BootScene extends Phaser.Scene {
  constructor() {
    super({ key: 'BootScene' });
  }

  preload() {
    // Load any assets needed for the loading screen itself (e.g., a logo).
    // Most assets load in each scene's own preload(). Boot is intentionally lean.
  }

  create() {
    // Seed the registry with game-wide defaults.
    // Any scene can read these; changing them fires changedata events.
    this.registry.set('score', 0);
    this.registry.set('highScore', 0);
    this.registry.set('lives', 3);

    // Move on immediately — Boot has no UI.
    this.scene.start('MenuScene');
  }
}
```

**Why a BootScene at all?** Two reasons. First, it gives you a guaranteed initialization point for registry values before any game logic runs. Second, it's a natural place to preload a progress-bar graphic used by a preloader (covered in L08). Without Boot, MenuScene has to both set defaults and show UI — mixing two responsibilities.

---

### `scenes/MenuScene.js`

```js
export default class MenuScene extends Phaser.Scene {
  constructor() {
    super({ key: 'MenuScene' });
  }

  preload() {
    // Load menu assets here (background image, button sprites, etc.)
  }

  create() {
    const { width, height } = this.scale;

    this.add.text(width / 2, height / 3, 'ASTEROID BLASTER', {
      fontSize: '48px',
      color: '#e94560',
      fontStyle: 'bold'
    }).setOrigin(0.5);

    // High score display — pulled from the registry.
    const hi = this.registry.get('highScore');
    this.add.text(width / 2, height / 2, `High Score: ${hi}`, {
      fontSize: '24px',
      color: '#ffffff'
    }).setOrigin(0.5);

    // Play button — a simple interactive text object.
    const playBtn = this.add.text(width / 2, height * 0.65, '[ PLAY ]', {
      fontSize: '32px',
      color: '#0f3460'
    })
      .setOrigin(0.5)
      .setInteractive({ useHandCursor: true })
      .on('pointerover', () => playBtn.setColor('#e94560'))
      .on('pointerout',  () => playBtn.setColor('#0f3460'))
      .on('pointerdown', () => {
        // Reset score for a fresh run before starting gameplay.
        this.registry.set('score', 0);
        this.registry.set('lives', 3);
        this.scene.start('GameScene');
      });
  }
}
```

Resetting score here, before `GameScene` starts, is a deliberate choice. It means "a new game began." If the player returns to the menu from GameOver and plays again, the slate is clean.

---

### `scenes/GameScene.js`

```js
export default class GameScene extends Phaser.Scene {
  constructor() {
    super({ key: 'GameScene' });
  }

  preload() {
    // Load gameplay assets: player sprite, asteroid sprite, bullet, etc.
    // Using colored rectangles here so the lesson runs without art assets.
  }

  create() {
    const { width, height } = this.scale;

    // Launch HUD as a parallel scene. It starts immediately and renders on top.
    this.scene.launch('HUDScene');

    // --- Player ---
    this.player = this.add.rectangle(width / 2, height - 60, 40, 40, 0x00b4d8);
    this.physics.add.existing(this.player);
    this.player.body.setCollideWorldBounds(true);

    // --- Input ---
    this.cursors = this.input.keyboard.createCursorKeys();
    this.fireKey = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.SPACE);

    // --- Asteroids group ---
    this.asteroids = this.physics.add.group();
    this.spawnTimer = this.time.addEvent({
      delay: 1200,
      callback: this.spawnAsteroid,
      callbackScope: this,
      loop: true
    });

    // --- Bullets group ---
    this.bullets = this.physics.add.group();

    // --- Collisions ---
    // Bullet hits asteroid: destroy both, add score.
    this.physics.add.overlap(this.bullets, this.asteroids, this.onBulletHit, null, this);
    // Player hits asteroid: lose a life.
    this.physics.add.overlap(this.player, this.asteroids, this.onPlayerHit, null, this);
  }

  spawnAsteroid() {
    const x = Phaser.Math.Between(20, this.scale.width - 20);
    const asteroid = this.add.rectangle(x, -20, 30, 30, 0xe94560);
    this.physics.add.existing(asteroid);
    asteroid.body.setVelocityY(Phaser.Math.Between(80, 200));
    this.asteroids.add(asteroid);
  }

  fireBullet() {
    const bullet = this.add.rectangle(this.player.x, this.player.y - 30, 6, 20, 0xffd60a);
    this.physics.add.existing(bullet);
    bullet.body.setVelocityY(-500);
    this.bullets.add(bullet);
  }

  onBulletHit(bullet, asteroid) {
    bullet.destroy();
    asteroid.destroy();

    // Increment score in the registry. HUDScene reacts automatically.
    this.registry.inc('score', 10);
  }

  onPlayerHit(player, asteroid) {
    asteroid.destroy();
    const lives = this.registry.get('lives') - 1;
    this.registry.set('lives', lives);

    if (lives <= 0) {
      this.endGame();
    }
  }

  endGame() {
    // Update high score before leaving.
    const score = this.registry.get('score');
    const hi    = this.registry.get('highScore');
    if (score > hi) {
      this.registry.set('highScore', score);
    }

    // Stop the HUD — we're done with parallel mode.
    this.scene.stop('HUDScene');

    // Transition to GameOver. Score is already in the registry; no need to pass data.
    this.scene.start('GameOverScene');
  }

  update() {
    // Movement
    if (this.cursors.left.isDown)  { this.player.body.setVelocityX(-220); }
    else if (this.cursors.right.isDown) { this.player.body.setVelocityX(220); }
    else { this.player.body.setVelocityX(0); }

    // Fire
    if (Phaser.Input.Keyboard.JustDown(this.fireKey)) {
      this.fireBullet();
    }

    // Cull off-screen asteroids and bullets (off the bottom or top).
    this.asteroids.getChildren().forEach(a => {
      if (a.y > this.scale.height + 40) a.destroy();
    });
    this.bullets.getChildren().forEach(b => {
      if (b.y < -40) b.destroy();
    });
  }

  shutdown() {
    // The spawn timer is managed by this.time (the scene's TimeManager),
    // so it's destroyed automatically on shutdown. Nothing extra needed here.
    // If you added listeners on external emitters, clean them up here.
    console.log('GameScene shutdown');
  }
}
```

---

### `scenes/HUDScene.js`

```js
export default class HUDScene extends Phaser.Scene {
  constructor() {
    super({ key: 'HUDScene' });
  }

  create() {
    // HUD has its own camera that ignores any scroll set by GameScene's camera.
    // setScrollFactor(0) on individual objects achieves the same thing,
    // but a dedicated scene is cleaner for a full HUD.

    this.scoreText = this.add.text(16, 16, 'Score: 0', {
      fontSize: '20px',
      color: '#ffffff'
    });

    this.livesText = this.add.text(16, 44, 'Lives: 3', {
      fontSize: '20px',
      color: '#ff6b6b'
    });

    // React to registry changes. This fires every time any scene calls
    // registry.set('score', ...) or registry.inc('score', ...).
    this.registry.events.on('changedata-score', this.onScoreChange, this);
    this.registry.events.on('changedata-lives', this.onLivesChange, this);
  }

  onScoreChange(parent, value) {
    this.scoreText.setText(`Score: ${value}`);
  }

  onLivesChange(parent, value) {
    this.livesText.setText(`Lives: ${value}`);
  }

  shutdown() {
    // Critical: remove the registry listeners we added.
    // If we don't, they outlive this scene and fire against a destroyed text object.
    this.registry.events.off('changedata-score', this.onScoreChange, this);
    this.registry.events.off('changedata-lives', this.onLivesChange, this);
    console.log('HUDScene shutdown');
  }
}
```

The `shutdown()` cleanup here is mandatory, not optional. The registry lives on the `Game` object — it outlives any individual scene. If HUDScene shuts down but its listener stays registered, the next time `score` changes (in a future game round), the handler fires and tries to call `this.scoreText.setText()` on a destroyed object. The result is a silent error or, worse, a crash after the second playthrough. Always mirror every `on()` with an `off()` in `shutdown()`.

---

### `scenes/GameOverScene.js`

```js
export default class GameOverScene extends Phaser.Scene {
  constructor() {
    super({ key: 'GameOverScene' });
  }

  create() {
    const { width, height } = this.scale;
    const score   = this.registry.get('score');
    const hiScore = this.registry.get('highScore');

    this.add.text(width / 2, height * 0.25, 'GAME OVER', {
      fontSize: '56px',
      color: '#e94560',
      fontStyle: 'bold'
    }).setOrigin(0.5);

    this.add.text(width / 2, height * 0.42, `Score: ${score}`, {
      fontSize: '32px',
      color: '#ffffff'
    }).setOrigin(0.5);

    this.add.text(width / 2, height * 0.52, `Best: ${hiScore}`, {
      fontSize: '24px',
      color: '#ffd60a'
    }).setOrigin(0.5);

    // Restart button
    this.add.text(width / 2, height * 0.67, '[ PLAY AGAIN ]', {
      fontSize: '28px',
      color: '#00b4d8'
    })
      .setOrigin(0.5)
      .setInteractive({ useHandCursor: true })
      .on('pointerdown', () => {
        this.registry.set('score', 0);
        this.registry.set('lives', 3);
        this.scene.start('GameScene');
      });

    // Back to menu button
    this.add.text(width / 2, height * 0.78, '[ MENU ]', {
      fontSize: '22px',
      color: '#aaaaaa'
    })
      .setOrigin(0.5)
      .setInteractive({ useHandCursor: true })
      .on('pointerdown', () => {
        this.scene.start('MenuScene');
      });
  }
}
```

Notice that GameOverScene reads from the registry in `create()`, not in `init()`. Either works. `create()` is fine because the score was already written by GameScene before the transition. `init()` would also work and is marginally more explicit — use it when you want to be unambiguous about "I am receiving state at transition time."

---

## Passing Data Directly vs. the Registry: When to Use Each

| Situation | Use |
|---|---|
| One-time handoff at a specific transition | `scene.start(key, data)` + `init(data)` |
| Data shared across 3+ scenes, or needed after restarts | Registry |
| Real-time reactive updates (HUD, minimap) | Registry events |
| Signaling behavior/events (not just value changes) | Scene event emitter (`this.events.emit`) |
| Truly global cross-cutting data (config, feature flags) | Registry (set once in Boot, read everywhere) |

The registry is not a database. It is a small in-memory store. Don't stuff large arrays or complex object graphs into it. For heavy shared state (a full level definition, a player's equipment inventory), put the data in a plain JavaScript module that all scenes import — the registry then holds a reference or a simple scalar derived from that data.

---

## Pitfalls

**Pitfall 1: Launching HUDScene twice**

If the player finishes a game, hits "Play Again," and GameScene relaunches, its `create()` runs again — and if it blindly calls `this.scene.launch('HUDScene')`, you launch a second instance of HUDScene on top of the first, doubling your listeners and your score display.

Fix:
```js
create() {
  // Guard against double-launch
  if (!this.scene.isActive('HUDScene')) {
    this.scene.launch('HUDScene');
  }
}
```
Or stop HUDScene before starting GameScene from GameOver, so GameScene always starts fresh with no HUDScene running.

---

**Pitfall 2: Forgetting to remove registry listeners in shutdown()**

Already shown above, but it bears repeating. The pattern:

```js
// In create():
this.registry.events.on('changedata-score', this.handler, this);

// In shutdown():
this.registry.events.off('changedata-score', this.handler, this);
```

If you use anonymous arrow functions in `on()`, you cannot pass the same reference to `off()`. Always assign handlers to `this.myHandler = (p, v) => { ... }` or use named methods so they're removable.

---

**Pitfall 3: Reading scene references after the scene stopped**

```js
// In HUDScene — dangerous if GameScene has stopped:
const gs = this.scene.get('GameScene');
gs.someProperty; // throws if gs is null or the scene has been destroyed
```

`scene.get()` returns `null` if the scene is not registered, or returns the scene object even if it's stopped (Phaser keeps the class instance). Accessing properties on a stopped scene is usually safe but confusing. If you need live communication, use the registry or events. If you need a one-time read after transition, use `scene.start(key, data)`.

---

**Pitfall 4: Using `scene.start()` when you mean `scene.launch()`**

`scene.start()` shuts down the current scene and starts the target. If you call it from GameScene intending to add a HUD overlay, you'll shut down GameScene — no more gameplay. `scene.launch()` starts the target without touching the caller.

Rule of thumb:
- Sequential flow (menu → game → gameover): `scene.start()`
- Parallel overlay (game + HUD, game + pause menu): `scene.launch()`

---

**Pitfall 5: Storing per-run state in the registry across runs**

If you store the player's current wave number in the registry in GameScene and don't reset it when a new game starts, the second run starts on wave 7. Reset all per-run registry values at the point a new game begins — either in MenuScene's play button handler or in GameScene's `init()`.

```js
// GameScene init — clean slate for every run
init() {
  this.registry.set('score', 0);
  this.registry.set('lives', 3);
  this.registry.set('wave', 1);
}
```

This is safe because `init()` runs before `create()` on every start, including restarts. Only cross-run data (high score, total games played, unlocked characters) should persist without resetting.

---

**Pitfall 6: `this.scene.pause()` vs. `this.scene.sleep()`**

Pause freezes the update loop but keeps the scene rendering. Sleep freezes the update loop AND stops rendering. For a pause menu overlay, you want to **sleep** the GameScene (hide it and stop updating) while the PauseScene runs on top — or more precisely, you want to **pause** GameScene (keep it rendering for the background effect) and **launch** PauseScene. Choosing wrong means your game is either invisible during pause or still running in the background.

Practical rule:
- **Pause**: scene should stay visible but frozen (pause menu over transparent overlay).
- **Sleep**: scene should disappear entirely and stop costing CPU (unused scenes in a multi-level game).

---

**Pitfall 7: Input leaking between scenes**

Phaser's input system is per-scene. When a scene sleeps or pauses, its input listeners are inactive. But if you've manually registered keyboard callbacks with `this.input.keyboard.on(...)` and the scene is only paused (not stopped), those handlers may still fire depending on the Phaser version and configuration. Prefer `createCursorKeys()` and per-frame polling in `update()` — these automatically stop when `update()` stops being called.

---

## Terms Used

**Scene** — A `Phaser.Scene` subclass that encapsulates a self-contained portion of game state (a menu, a gameplay level, a HUD). Each has its own display list, physics world, input listeners, and update loop.

**SceneManager** — The global manager (accessible as `this.scene` inside a scene via the ScenePlugin) that controls which scenes are active, sleeping, paused, or stopped, and handles transitions between them.

**ScenePlugin** — The per-scene facade over the SceneManager. When you call `this.scene.start(...)`, you're calling a method on the ScenePlugin.

**Scene lifecycle** — The ordered sequence of methods Phaser calls on a scene: `init → preload → create → update (loop) → shutdown`.

**`init(data)`** — First lifecycle method; receives the data argument passed to `scene.start()` or `scene.launch()`. Use it to accept transition parameters.

**`shutdown()`** — Called every time a scene stops. The counterpart to `create()` for cleanup.

**Parallel scenes** — Two or more scenes running simultaneously. Each gets its own update call per frame. Created via `scene.launch()`.

**`scene.start(key, data?)`** — Stop the current scene; start the named scene. Sequential navigation.

**`scene.launch(key, data?)`** — Start the named scene without stopping the current one. Parallel operation.

**`scene.sleep(key?)`** — Pause updates and hide rendering for a scene. Cheaper than pause when the scene doesn't need to stay visible.

**`scene.pause(key?)`** — Freeze updates but keep rendering. Use for gameplay paused with visible background.

**Registry** — `this.registry`, a `Phaser.Data.DataManager` on the `Game` object. Shared key-value store accessible from all scenes. Fires `changedata-<key>` events on changes.

**`registry.inc(key, amount)`** — Convenience method to add `amount` to a numeric registry value atomically.

**`changedata-<key>` event** — An event fired on `this.registry.events` whenever the named key changes. The handler signature is `(parent, value, previousValue)`.

**Scene event emitter** — `this.events`, a `Phaser.Events.EventEmitter` on each scene. Used for intra- or inter-scene custom event signaling. Distinct from the registry events.

**`scene.get(key)`** — Returns the scene instance for the given key. Use to read properties or attach event listeners across scenes. Handle the null/stopped case.

---

## Going Deeper

With scene flow mastered, the natural next question is: what lives inside a scene world beyond flat sprites and rectangles? The answer is **tilemaps** — grid-based worlds built in an external editor (Tiled) and loaded into Phaser as layered, collidable terrain. Tilemaps also carry spawn-point data, so your scenes can read level layout from data rather than hardcoding positions. Alongside tilemaps comes the camera system — bounding, following, and panning — and the audio layer, including the browser's autoplay gesture requirement. All of that is L07.

Before moving on, wire the full Boot → Menu → Game → GameOver loop yourself without looking at the code above. Get the score displaying in the HUD and updating live. Then add a "High Score" that persists across game rounds via the registry. That's the real test of whether the registry and shutdown cleanup clicked.

**Study next:** The Phaser `ScenePlugin` API docs (search "ScenePlugin" in the official Phaser docs) — particularly the full list of scene states and the `isActive`, `isSleeping`, `isPaused` guard methods. These become essential once you have more than four scenes in a real game.
