# Asset Pipeline and Game State Architecture
> **Own your load order and your state**: A preloader scene with real progress feedback, entity classes that carry their own data, and a single source of truth that survives scene transitions.

**Tier:** Advanced  ·  **Lesson handle:** Refactor the game into a Preloader scene with a real loading bar that loads all assets up front, plus player/enemy classes extending Phaser sprites, and a save/load of progress to localStorage.

---

## Intuition

Imagine a restaurant kitchen. When you just started cooking for yourself, you grabbed ingredients mid-recipe: you paused, ran to the fridge, found the butter, came back, realized you also needed eggs, ran again. It worked, but it was chaotic and it made timing unpredictable.

A professional kitchen does it differently. There is a prep window — *mise en place* — where everything gets washed, chopped, measured, and laid out before any cooking begins. Once service starts, the cook never leaves the line. Every ingredient is exactly where it should be, and the meal comes out with the timing and quality a diner expects.

A grown-up Phaser game runs on the same principle.

**The Preloader scene is your mise en place.** It runs once before any gameplay scene loads. It fetches every image, spritesheet, atlas, audio file, and JSON your game will ever need, and it tells the player what it is doing with a progress bar. Once the preloader scene finishes, your gameplay scenes never touch the network. They reach into the texture cache and find everything already waiting.

Beyond the asset pipeline, this lesson attacks a second problem: your game's state is probably a pile of loose variables scattered across scenes. When the player dies and you restart, you are not sure which variables got reset and which ones are stale. When you want to save progress, you do not know what to serialize. That is the state ownership problem.

The fix is to draw three concentric circles:

- **Entity state** lives on the entity (the Player class, the Enemy class). The player's health belongs to the player object, not to the scene.
- **Scene state** lives in the scene that owns it and dies when that scene shuts down.
- **Global state** lives in the Phaser registry — a key/value store shared by all scenes — and persists as long as the Game object lives.

When you make state ownership explicit, saving and restoring progress becomes almost mechanical: serialize the registry, write it to localStorage, read it back on boot.

---

## What's Actually Happening

### The Loader Plugin

Every Phaser scene has a `this.load` property — an instance of the `Loader.LoaderPlugin`. When you call `this.load.image(key, url)`, you are not fetching the file yet; you are queueing a load task. The actual HTTP requests fire when the scene's `preload()` method returns (or when you call `this.load.start()` manually).

The Loader emits events you can listen to:

| Event | When it fires | Payload |
|---|---|---|
| `progress` | After each file completes | `value` — a float 0–1 |
| `fileprogress` | After each file completes | the `LoaderFileBase` object |
| `complete` | When all queued files finish | none |

These events are the hook for your progress bar. You set up the bar in `preload()`, listen on `this.load`, and update the bar's width in the `progress` callback.

### Asset Packs

Instead of listing every file with individual `this.load.image` / `this.load.audio` calls, you can describe your entire asset manifest in a JSON file called an **asset pack** and load it with a single call:

```js
this.load.pack('assets', 'assets/pack.json');
```

The pack JSON is an object keyed by scene key (or `'default'`), and each entry describes a file type and its parameters. Phaser reads the pack, queues every listed file, and loads them all in one pass. This separates your asset manifest from your code — a designer can add a spritesheet without touching a JavaScript file.

### Texture Atlases in Production

In L04 you learned about spritesheets (uniform grid slicing). For production you want a **texture atlas**: a single large image (`atlas.png`) accompanied by a JSON descriptor (`atlas.json`) that gives every frame an arbitrary name and rectangle. You generate these offline with tools like **TexturePacker** or the free **FreeTexturePacker**. The benefits are significant:

- One draw call for all sprites on the atlas (GPU batching).
- No wasted transparent pixels between frames.
- Artists can add and remove sprites without changing code — just regenerate the atlas.

You load an atlas with:

```js
this.load.atlas('characters', 'assets/characters.png', 'assets/characters.json');
```

After loading, you reference frames by name: `this.add.sprite(x, y, 'characters', 'player_idle_01')`.

### Entity Classes: Extending Phaser.GameObjects.Sprite

Phaser's `Sprite` class is just a JavaScript class. You can extend it. When you do, the entity carries its own state, its own update logic, and its own event handling. The scene does not need to know that the player has 100 HP — it just calls `player.update(cursors)` and trusts the player to manage itself.

```js
class Player extends Phaser.GameObjects.Sprite {
  constructor(scene, x, y) {
    super(scene, x, y, 'characters', 'player_idle_01');
    scene.add.existing(this);       // put it on the display list
    scene.physics.add.existing(this); // give it an Arcade body

    this.hp = 100;
    this.maxHp = 100;
    this.speed = 160;
  }

  update(cursors) {
    // movement logic lives here, not in the scene
  }

  takeDamage(amount) {
    this.hp = Math.max(0, this.hp - amount);
    this.emit('health-changed', this.hp, this.maxHp);
    if (this.hp === 0) this.emit('died');
  }
}
```

Two critical calls in the constructor:
- `scene.add.existing(this)` — registers the object with the display list so Phaser draws it.
- `scene.physics.add.existing(this)` — attaches an Arcade physics body.

Without `scene.add.existing`, your sprite is an orphaned JavaScript object: it exists in memory but Phaser never draws or updates it.

### The Phaser Registry: Global State Without Global Variables

`this.game.registry` (also reachable as `this.registry` from inside any scene, because the scene delegates to the game's registry) is a `DataManager` — a pub/sub key/value store. You set values with `set(key, value)` and read them with `get(key)`. Crucially, when you call `set`, the registry emits a `changedata-<key>` event that any scene can listen to.

```js
// In any scene or class with access to the game:
this.registry.set('coins', 0);
this.registry.set('level', 1);
this.registry.set('highScore', 0);

// Later:
const coins = this.registry.get('coins');
this.registry.inc('coins', 5);  // convenience method — adds 5 to the current value
```

This is the single source of truth for global game state. Scene A can increment coins; Scene B (a HUD overlay running simultaneously) can listen for `changedata-coins` and update the counter display automatically, without Scene A knowing anything about the HUD.

### Save and Load via localStorage

The browser's `localStorage` is synchronous and stores strings. For a game save, you serialize the registry's relevant keys to JSON, write the string, and read it back on boot.

```js
// Save
function saveGame(registry) {
  const save = {
    coins: registry.get('coins'),
    level: registry.get('level'),
    highScore: registry.get('highScore'),
  };
  localStorage.setItem('mysave', JSON.stringify(save));
}

// Load
function loadGame(registry) {
  const raw = localStorage.getItem('mysave');
  if (!raw) return; // no save exists yet
  const save = JSON.parse(raw);
  registry.set('coins', save.coins ?? 0);
  registry.set('level', save.level ?? 1);
  registry.set('highScore', save.highScore ?? 0);
}
```

Call `loadGame` in your Boot or Preloader scene before launching gameplay. Call `saveGame` on level complete, on quit, or on meaningful checkpoints. Avoid saving every frame — localStorage writes are synchronous and block the main thread.

### Events as the Decoupling Layer

A recurring temptation is to pass scene references around so objects can call each other's methods directly. Resist it. When Player calls `this.scene.hud.updateHealth(hp)`, the Player is now tightly coupled to the HUD's implementation. If you rename a method or restructure the HUD scene, the Player breaks.

Instead, emit events. Phaser gives you three buses to choose from:

| Bus | How to access | Scope |
|---|---|---|
| Object's own emitter | `this.emit(...)` on any `EventEmitter` subclass | Just that object |
| Scene events | `this.scene.events` | Within one scene |
| Global event emitter | `this.game.events` | Across all scenes |

The pattern: entities emit narrow events about themselves (`'died'`, `'health-changed'`). The scene (or the HUD scene) listens and decides what to do. The entity never references the HUD, and the HUD never references the entity's internals.

---

## The Workflow (Copy This)

**Goal:** Refactor a messy single-scene game into a clean multi-scene architecture with a Preloader, entity classes, global state, and save/load.

1. **Audit your assets.** List every image, audio file, spritesheet, and atlas your game uses. You are going to move all of these loads into one place.

2. **Create a Boot scene.** This is a one-frame scene that does nothing but load your asset pack JSON (which is tiny) and launch the Preloader. It also calls `loadGame(this.registry)` to restore any saved state before gameplay begins.

3. **Create a Preloader scene.** In `preload()`, draw a background, draw an empty progress bar outline, and wire up the `progress` event to fill the bar. Then call `this.load.pack(...)` to queue all your assets. In `create()`, start the first gameplay scene.

4. **Move all `this.load.*` calls out of gameplay scenes.** Gameplay scenes must never load assets. If you see `this.load` in a scene that is not the Preloader, move it.

5. **Create entity classes.** For each major game object (Player, Enemy, Coin, Door), create a class that extends `Phaser.GameObjects.Sprite` (or `Phaser.Physics.Arcade.Sprite` — see below). Move state fields (hp, speed, score) and per-frame logic into the class.

6. **Establish the registry contract.** Write down (in a comment or a constants file) every key your registry will hold and its default value. Initialize them all in the Boot scene before any gameplay scene launches.

7. **Replace scene-to-scene state passing with registry reads.** If Scene A passes data to Scene B via `this.scene.start('B', { coins: 50 })`, decide whether `coins` is truly global. If it is, it belongs in the registry. The init data pattern is still valid for ephemeral, scene-specific parameters.

8. **Add save/load.** In Boot, call `loadGame`. On level complete (or wherever makes sense), call `saveGame`. Test by reloading the browser and confirming state persists.

9. **Wire HUD to the registry.** If you have a HUD overlay scene running in parallel with gameplay, have it listen on `this.registry.events` for `changedata-coins`, `changedata-level`, etc. It updates its text objects in those callbacks, decoupled from anything else.

---

## Produce the Artifact

Below is the full skeleton. Fill in the `TODO` sections with your game's real assets and logic.

### `src/scenes/Boot.js`

```js
import { loadGame } from '../state/save.js';

export default class Boot extends Phaser.Scene {
  constructor() {
    super({ key: 'Boot' });
  }

  preload() {
    // Load only the asset pack manifest — it's tiny, loads instantly.
    this.load.json('pack-manifest', 'assets/pack.json');
  }

  create() {
    // Restore saved state before anything else runs.
    loadGame(this.registry);

    // Initialize defaults for any key not yet in the save.
    if (this.registry.get('coins') === undefined) this.registry.set('coins', 0);
    if (this.registry.get('level') === undefined) this.registry.set('level', 1);
    if (this.registry.get('highScore') === undefined) this.registry.set('highScore', 0);

    this.scene.start('Preloader');
  }
}
```

### `src/scenes/Preloader.js`

```js
export default class Preloader extends Phaser.Scene {
  constructor() {
    super({ key: 'Preloader' });
  }

  preload() {
    const { width, height } = this.scale;

    // -- UI drawn directly (no assets needed yet) --
    const barWidth = 400;
    const barHeight = 20;
    const barX = (width - barWidth) / 2;
    const barY = height / 2;

    // Outline
    this.add.rectangle(barX + barWidth / 2, barY, barWidth + 4, barHeight + 4)
      .setStrokeStyle(2, 0xffffff);

    // Fill bar — we'll scale it in the progress callback
    const fill = this.add.rectangle(barX, barY, 0, barHeight, 0x00ff88)
      .setOrigin(0, 0.5);

    // Loading label
    const label = this.add.text(width / 2, barY - 30, 'Loading...', {
      fontSize: '18px',
      color: '#ffffff',
    }).setOrigin(0.5);

    // File name ticker
    const fileTicker = this.add.text(width / 2, barY + 30, '', {
      fontSize: '12px',
      color: '#aaaaaa',
    }).setOrigin(0.5);

    // -- Loader events --
    this.load.on('progress', (value) => {
      fill.width = barWidth * value;
    });

    this.load.on('fileprogress', (file) => {
      fileTicker.setText(file.key);
    });

    this.load.on('complete', () => {
      label.setText('Done!');
      fileTicker.setText('');
    });

    // -- Queue all assets via the pack --
    // The pack.json was already loaded in Boot as raw JSON.
    // We pass the parsed object directly.
    const packData = this.cache.json.get('pack-manifest');
    this.load.addPack(packData);
  }

  create() {
    // All assets are in the cache. Start the game.
    this.scene.start('MainMenu');
  }
}
```

### `assets/pack.json` (example structure)

```json
{
  "default": [
    { "type": "image",  "key": "background",  "url": "assets/images/background.png" },
    { "type": "atlas",  "key": "characters",  "textureURL": "assets/atlas/characters.png", "atlasURL": "assets/atlas/characters.json" },
    { "type": "atlas",  "key": "tileset",     "textureURL": "assets/atlas/tileset.png",    "atlasURL": "assets/atlas/tileset.json" },
    { "type": "audio",  "key": "music-main",  "url": [ "assets/audio/main.ogg", "assets/audio/main.mp3" ] },
    { "type": "audio",  "key": "sfx-jump",    "url": [ "assets/audio/jump.ogg", "assets/audio/jump.mp3" ] },
    { "type": "tilemapTiledJSON", "key": "level1", "url": "assets/tilemaps/level1.json" }
  ]
}
```

> Providing both `.ogg` and `.mp3` for audio is the standard cross-browser fallback — Phaser picks the first format the browser can play.

### `src/entities/Player.js`

```js
export default class Player extends Phaser.Physics.Arcade.Sprite {
  constructor(scene, x, y) {
    // Use a named frame from the atlas as the default texture
    super(scene, x, y, 'characters', 'player_idle_00');

    scene.add.existing(this);
    scene.physics.add.existing(this);

    // -- Physics setup --
    this.body.setCollideWorldBounds(true);
    this.body.setGravityY(300);

    // -- Entity state --
    this.hp = 100;
    this.maxHp = 100;
    this.speed = 180;
    this._dead = false;

    // -- Animations (defined on the global manager, played per-instance) --
    // Assumes animations were registered in an AnimationManager helper or in Preloader.
    this.play('player-idle');
  }

  update(cursors) {
    if (this._dead) return;

    const onGround = this.body.blocked.down;

    if (cursors.left.isDown) {
      this.body.setVelocityX(-this.speed);
      this.setFlipX(true);
      if (onGround) this.play('player-run', true);
    } else if (cursors.right.isDown) {
      this.body.setVelocityX(this.speed);
      this.setFlipX(false);
      if (onGround) this.play('player-run', true);
    } else {
      this.body.setVelocityX(0);
      if (onGround) this.play('player-idle', true);
    }

    if (cursors.up.isDown && onGround) {
      this.body.setVelocityY(-520);
      this.play('player-jump', true);
    }

    if (!onGround) {
      this.play('player-jump', true);
    }
  }

  takeDamage(amount) {
    if (this._dead) return;
    this.hp = Math.max(0, this.hp - amount);
    this.emit('health-changed', this.hp, this.maxHp);
    if (this.hp <= 0) this._die();
  }

  heal(amount) {
    this.hp = Math.min(this.maxHp, this.hp + amount);
    this.emit('health-changed', this.hp, this.maxHp);
  }

  _die() {
    this._dead = true;
    this.body.setVelocity(0, 0);
    this.play('player-die');
    this.once(Phaser.Animations.Events.ANIMATION_COMPLETE, () => {
      this.emit('died');
    });
  }
}
```

### `src/entities/Enemy.js`

```js
export default class Enemy extends Phaser.Physics.Arcade.Sprite {
  constructor(scene, x, y, config = {}) {
    super(scene, x, y, 'characters', config.frame ?? 'enemy_walk_00');

    scene.add.existing(this);
    scene.physics.add.existing(this);

    this.hp = config.hp ?? 30;
    this.speed = config.speed ?? 60;
    this.reward = config.reward ?? 10; // coins on death

    this.body.setCollideWorldBounds(true);
    this.body.setGravityY(300);

    // Simple patrol: start moving left
    this.body.setVelocityX(-this.speed);
    this.play('enemy-walk');
  }

  preUpdate(time, delta) {
    super.preUpdate(time, delta);
    // Reverse at world edges (body.blocked.left / right set by CollideWorldBounds)
    if (this.body.blocked.left) {
      this.body.setVelocityX(this.speed);
      this.setFlipX(false);
    } else if (this.body.blocked.right) {
      this.body.setVelocityX(-this.speed);
      this.setFlipX(true);
    }
  }

  takeDamage(amount) {
    this.hp -= amount;
    if (this.hp <= 0) {
      this.emit('died', this);
      this.destroy();
    }
  }
}
```

Note that `Enemy` overrides `preUpdate` (not `update`). For classes extending Phaser physics sprites, `preUpdate` is the correct hook — Phaser calls `preUpdate` on every game object in the display list each frame, whereas `update` is only called if you manually call it or if the scene's update loop is wired to do so. Using `preUpdate` makes the Enemy self-updating without needing the scene to call `enemy.update()` explicitly.

### `src/state/save.js`

```js
const SAVE_KEY = 'mygame_save_v1';

// Keys that belong in the save file. Edit this list as your game grows.
const SAVE_KEYS = ['coins', 'level', 'highScore'];

export function saveGame(registry) {
  const save = {};
  for (const key of SAVE_KEYS) {
    save[key] = registry.get(key);
  }
  try {
    localStorage.setItem(SAVE_KEY, JSON.stringify(save));
  } catch (e) {
    // localStorage may be blocked in private browsing or if storage is full.
    console.warn('Could not save game:', e);
  }
}

export function loadGame(registry) {
  try {
    const raw = localStorage.getItem(SAVE_KEY);
    if (!raw) return;
    const save = JSON.parse(raw);
    for (const key of SAVE_KEYS) {
      if (save[key] !== undefined) {
        registry.set(key, save[key]);
      }
    }
  } catch (e) {
    console.warn('Could not load game save:', e);
  }
}

export function deleteSave() {
  localStorage.removeItem(SAVE_KEY);
}
```

### `src/scenes/GameScene.js` (the gameplay scene, cleaned up)

```js
import Player from '../entities/Player.js';
import Enemy from '../entities/Enemy.js';
import { saveGame } from '../state/save.js';

export default class GameScene extends Phaser.Scene {
  constructor() {
    super({ key: 'GameScene' });
  }

  create() {
    // -- World --
    const map = this.make.tilemap({ key: 'level1' });
    const tiles = map.addTilesetImage('tileset', 'tileset');
    const ground = map.createLayer('Ground', tiles);
    ground.setCollisionByProperty({ collides: true });

    // -- Player (entity class manages its own state) --
    this.player = new Player(this, 100, 200);
    this.physics.add.collider(this.player, ground);

    // React to player events without the scene knowing player internals:
    this.player.on('health-changed', (hp, max) => {
      this.registry.set('playerHp', hp);   // HUD listens to registry
    });

    this.player.on('died', () => {
      this.time.delayedCall(1000, () => this.scene.start('GameOver'));
    });

    // -- Enemies --
    this.enemies = this.physics.add.group();
    const spawnPoints = map.getObjectLayer('Spawns').objects;
    for (const sp of spawnPoints) {
      const enemy = new Enemy(this, sp.x, sp.y, { hp: 30, speed: 50 });
      this.enemies.add(enemy);

      enemy.on('died', (e) => {
        const coins = this.registry.get('coins') + e.reward;
        this.registry.set('coins', coins);
      });
    }

    this.physics.add.collider(this.enemies, ground);

    // -- Input --
    this.cursors = this.input.keyboard.createCursorKeys();

    // -- Launch HUD as an overlay scene (runs in parallel) --
    this.scene.launch('HUD');

    // -- Camera (from L07) --
    this.cameras.main.startFollow(this.player);
    this.cameras.main.setBounds(0, 0, map.widthInPixels, map.heightInPixels);
  }

  update() {
    this.player.update(this.cursors);
    // Enemies self-update via preUpdate — no loop needed here.
  }

  // Called by a "level complete" trigger or UI button
  completeLevel() {
    const level = this.registry.get('level');
    this.registry.set('level', level + 1);

    const coins = this.registry.get('coins');
    const hs = this.registry.get('highScore');
    if (coins > hs) this.registry.set('highScore', coins);

    saveGame(this.registry);   // persist before transitioning
    this.scene.start('LevelComplete');
  }
}
```

### `src/scenes/HUD.js` (decoupled via registry events)

```js
export default class HUD extends Phaser.Scene {
  constructor() {
    super({ key: 'HUD' });
  }

  create() {
    this.coinText = this.add.text(16, 16, 'Coins: 0', {
      fontSize: '20px',
      color: '#ffdd00',
    }).setScrollFactor(0);

    this.hpText = this.add.text(16, 44, 'HP: 100', {
      fontSize: '20px',
      color: '#ff4444',
    }).setScrollFactor(0);

    // Listen to registry changes — no direct reference to GameScene needed.
    this.registry.events.on('changedata-coins', (_parent, value) => {
      this.coinText.setText(`Coins: ${value}`);
    });

    this.registry.events.on('changedata-playerHp', (_parent, value) => {
      this.hpText.setText(`HP: ${value}`);
    });

    // Set initial values in case they were already set before HUD launched
    this.coinText.setText(`Coins: ${this.registry.get('coins') ?? 0}`);
    this.hpText.setText(`HP: ${this.registry.get('playerHp') ?? 100}`);
  }

  // IMPORTANT: Clean up listeners when this scene stops, to avoid stacking
  // duplicate listeners if the scene is restarted.
  shutdown() {
    this.registry.events.off('changedata-coins');
    this.registry.events.off('changedata-playerHp');
  }
}
```

---

## Pitfalls

### Pitfall 1: Loading assets in gameplay scenes

**Symptom:** You call `this.load.image(...)` inside `GameScene.preload()`. It works in development, but on a slow connection the player sees a blank screen mid-game while textures load.

**Fix:** Every `this.load.*` call belongs in the Preloader (or Boot for the pack manifest itself). If an asset is used by a scene, it must be loaded before that scene launches.

---

### Pitfall 2: Forgetting `scene.add.existing(this)` in entity constructors

**Symptom:** You `new Player(this, x, y)` and nothing appears. No errors.

**Fix:** The entity's constructor must call `scene.add.existing(this)`. Without it, Phaser never puts the object on the display list and never draws it. Same for physics: `scene.physics.add.existing(this)` attaches the Arcade body.

---

### Pitfall 3: Calling `update()` instead of `preUpdate()` on physics sprites

**Symptom:** An Enemy class overrides `update()`, but its patrol logic never runs unless the scene manually calls `enemy.update()` each frame.

**Fix:** For classes extending `Phaser.Physics.Arcade.Sprite` (or any `GameObject`), override `preUpdate(time, delta)` and call `super.preUpdate(time, delta)` first. Phaser calls `preUpdate` on every display-list object automatically.

---

### Pitfall 4: Stacking registry event listeners across scene restarts

**Symptom:** Every time the HUD scene restarts, another listener is added for `changedata-coins`. The coin display updates multiple times per change (or crashes with runaway updates).

**Fix:** Implement `shutdown()` in scenes that attach registry listeners, and call `this.registry.events.off(...)` for each listener. Phaser calls `shutdown` automatically when a scene stops. Alternatively, use `.once(...)` for one-shot listeners.

---

### Pitfall 5: Saving every frame

**Symptom:** You call `saveGame(this.registry)` inside `update()`. The game stutters, especially on mobile.

**Fix:** Save only on meaningful events: level complete, checkpoint reached, explicit "save and quit". `localStorage.setItem` is synchronous and blocks the JS thread.

---

### Pitfall 6: Trusting localStorage blindly

**Symptom:** The game crashes on load because a corrupt or old save file has unexpected keys, or because the user is in a private browsing window where localStorage throws.

**Fix:** Always wrap localStorage calls in try/catch. Always use the nullish coalescing operator (`?? defaultValue`) when reading save data. Version your save key (`mygame_save_v1`) so you can invalidate old saves by bumping the version.

---

### Pitfall 7: Using `addPack` with inline data vs `load.pack` with a URL

**Symptom:** Confusion between `this.load.pack('key', 'url')` (loads a JSON file from the server) and `this.load.addPack(data)` (accepts an already-parsed object directly).

**Fix:** In this lesson's Boot + Preloader pattern, Boot loads the pack manifest as raw JSON (`this.load.json`), and Preloader retrieves the parsed object from `this.cache.json.get(...)` and passes it to `this.load.addPack(data)`. If you skip the Boot step and just want the Preloader to load the manifest itself, use `this.load.pack('manifest', 'assets/pack.json')` directly in `preload()` — Phaser handles the two-step internally.

---

### Pitfall 8: Tight coupling via scene references

**Symptom:** Your Player class holds a reference to the GameScene and calls `this.scene.hud.updateHealth(...)`. Refactoring the HUD breaks the Player.

**Fix:** Use events. Emit on the entity (`this.emit('health-changed', hp, max)`), listen on the scene or the registry. The entity should never know that a HUD exists.

---

## Terms Used

**Loader Plugin** (`this.load`)
The per-scene object that manages asset queuing and HTTP fetching. It queues files during `preload()` and starts fetching when `preload()` returns.

**Asset Pack**
A JSON file that describes a collection of assets by type, key, and URL. Loaded with `this.load.pack(key, url)` or `this.load.addPack(data)`. Separates the asset manifest from JavaScript code.

**Texture Atlas**
A single large image containing many sprite frames, paired with a JSON descriptor giving each frame a name and rectangle. More efficient than individual images or uniform spritesheets because it minimizes draw calls and wastes no pixel space.

**`progress` event**
Fired by the Loader Plugin after each file finishes loading. Carries a `value` float from 0 to 1. The primary hook for progress bars.

**`fileprogress` event**
Fired after each individual file completes, carrying the file object (including its `key`). Useful for displaying the name of the file currently loading.

**`complete` event**
Fired once when the Loader has finished all queued files. Use this to transition to the next scene or trigger any post-load logic.

**`scene.add.existing(gameObject)`**
Registers a manually constructed game object with the scene's display list so Phaser draws it each frame. Required when you instantiate a game object with `new` rather than `this.add.*()`.

**`scene.physics.add.existing(gameObject)`**
Attaches an Arcade physics body to a game object that was constructed with `new`. Equivalent to what `this.physics.add.sprite()` does automatically.

**`preUpdate(time, delta)`**
The per-frame hook on `GameObject` subclasses. Called automatically by Phaser for every object on the display list. The correct place to put self-updating logic in entity classes (as opposed to `update()`, which Phaser does not call automatically).

**Phaser Registry** (`this.game.registry`)
A `DataManager` — a shared key/value store accessible from any scene via `this.registry`. Emits `changedata-<key>` events when values change. The intended home for global game state.

**`DataManager.inc(key, amount)`**
Convenience method on the registry (and any `DataManager`) that adds `amount` to the current numeric value of `key`. Equivalent to `set(key, get(key) + amount)`.

**`changedata-<key>` event**
Emitted by a `DataManager` (including the registry) whenever a specific key's value changes. Listeners receive `(parent, value, previousValue)`. Used to decouple systems that react to state changes.

**Entity state**
State that belongs to and is managed by a specific game object (Player's HP, Enemy's patrol direction). Owned by the entity class.

**Scene state**
Transient state that lives for the duration of one scene's run — input objects, physics groups, tilemap layers. Destroyed when the scene shuts down.

**Global state**
State that persists across scene transitions and is relevant to more than one scene. Stored in the registry.

**localStorage**
A browser API providing synchronous, string-only key/value storage that persists across browser sessions. Used for game saves. Always wrap in try/catch; always version your save keys.

**`shutdown()` lifecycle method**
Called by Phaser when a scene stops (via `stop`, `sleep`, or being replaced by `start`). The correct place to remove event listeners and clean up resources created in `create()`.

---

## Going Deeper

**Validate and migrate save files.** Real games ship multiple versions. Add a `version` field to the save JSON and write a migration function that upgrades old saves to the current schema. Without this, a player who saved on v1 and returns after v2 ships may get corrupted state.

**Asset pack tooling.** Investigate **TexturePacker** (paid, industry standard) and **FreeTexturePacker** (free, open source) for generating atlases. Understand how to set max texture size for your target devices and how to export the Phaser 3 / JSON Hash format.

**Group and factory patterns.** For many enemies, instead of managing a raw physics group, write an `EnemyFactory` that reads spawn data from the tilemap object layer and constructs the right enemy subclass for each spawn type. This keeps the scene thin and the entity classes cohesive.

**Typed state with a `GameState` class.** Large games benefit from replacing raw registry key strings with a typed wrapper — a plain JavaScript class with explicit getters and setters that call through to the registry. You get autocomplete, you eliminate magic strings, and you have one place to add validation or side effects when state changes.

**The Phaser Data Plugin vs the Registry.** Each game object also has `this.data` — a per-object `DataManager`. It is useful for per-instance state you want to be observable (e.g., an enemy's patrol distance), but do not confuse it with the game-wide registry. Prefer entity class fields for entity state; use `this.data` only when you need the event emission behavior on per-object fields.

**Bridge to L09.** In the next lesson you will meet Matter.js — Phaser's second physics engine — and tackle performance engineering. The entity class pattern you learned here pays off immediately: when you switch a physics body from Arcade to Matter, the change is localized to the entity constructor. The scene and the HUD never know. You will also learn object pooling, and pools are cleanest when each pooled object is a self-contained entity class that knows how to reset its own state.
