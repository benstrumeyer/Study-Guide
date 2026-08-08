# Shipping, Packaging, and Whole-Game Architecture
> **From localhost to shipped**: Bundle the game, scale it to every screen, host it live, and design the codebase so a team can maintain it.

**Tier:** Master  ·  **Lesson handle:** Produce a deployable production build of the full game: bundled and optimized assets, Scale Manager configured for multiple screen sizes, hosted live on the web, with a documented scene-flow architecture and a clear path to a packaged desktop/mobile build.

---

## Intuition

Picture a stage magician. During rehearsal the trick involves a dozen helpers offstage, a suitcase of props, and a loose-leaf prompt sheet. On opening night the audience sees only the magician, the hat, and the rabbit — everything else is hidden, compressed into choreography the audience never has to think about.

Shipping a Phaser game is the same transformation. During development you have separate source files, hot-reload servers, un-compressed textures, and a browser console full of debug logs. Shipping means folding all of that into one tight bundle the browser can download quickly, scaling the stage to fit every screen size from a phone to a 4K monitor, and deploying that bundle somewhere the world can reach. Once it is up, users should never know about the scaffolding.

The second half of this lesson is about architecture — the equivalent of the magician deciding which acts come in what order, which props are reused across acts, and what the show looks like from the balcony. A 500-line prototype lets you get away with one file and a handful of global variables. A shippable game needs cooperating scenes, explicit state machines, entity classes, plugin seams, and a project layout a collaborator can navigate cold.

These two things — the production pipeline and the architectural big picture — are what separate a project you demo once from a game you actually ship.

---

## What's actually happening

### The bundler's job

When you write `import Phaser from 'phaser'` in a source file, the browser cannot run that directly unless it is served from a special dev server. Bundlers (Vite, webpack, Parcel, esbuild, Rollup) perform three jobs:

1. **Resolution** — follow every `import` / `require` recursively and build a dependency graph.
2. **Transformation** — run each file through whatever transpiler is needed (TypeScript → JavaScript, JSX → JS, GLSL → string literal, etc.).
3. **Emission** — write one or a small number of output files with all the dependencies inlined, dead code removed (tree-shaking), and variables minified.

The output is a `dist/` folder: an `index.html`, a `bundle.js` (often hash-named for cache-busting), and any assets the bundler copied or transformed. This folder is self-contained; drop it on any static file host and the game runs.

**Vite** has become the most popular choice for Phaser projects because it starts extremely fast (no bundling during dev — it uses native ES modules), and its production build is powered by Rollup, which produces lean output. The Phaser 3 community templates ship with Vite config ready to go; verify the current template repository in the official Phaser docs since template details change across versions.

### Asset optimization and cache-busting

Raw assets (PNGs, audio, JSON tilemaps) are large. Two tools help:

- **Texture atlases** — instead of loading dozens of individual PNGs, pack them into one atlas image. Phaser's loader can read TexturePacker JSON format. One HTTP request replaces many.
- **Audio sprites** — pack multiple sound effects into a single audio file with a JSON manifest of start/end offsets. Phaser's `AudioSprite` loader understands this format.

**Cache-busting** is the other half. Browsers cache aggressively. If you deploy a new `bundle.js` at the same URL the browser saw before, users may get the old version. The solution is content-addressed filenames: the bundler appends a hash of the file content to each output name (`bundle.a3f9c2.js`). When the content changes, the hash changes, the URL changes, and the browser must fetch fresh. The `index.html` is served with `Cache-Control: no-cache` so the browser always re-fetches it and discovers the new hashed filenames.

### The Scale Manager

Phaser's Scale Manager sits between the game's internal canvas size and the browser window. It decides how the fixed-size game canvas maps onto the variable-size viewport. The key properties live in the `scale` block of the game config:

```js
scale: {
  mode: Phaser.Scale.FIT,       // or FILL, ENVELOP, RESIZE, NONE
  autoCenter: Phaser.Scale.CENTER_BOTH,
  width: 1280,
  height: 720,
}
```

The four modes you will use most:

| Mode | What it does | Best for |
|---|---|---|
| `FIT` | Scales up or down uniformly until one axis touches the viewport edge. Letterboxes the rest. | Fixed-ratio games (most arcade/platformer games) |
| `ENVELOP` | Scales uniformly until the canvas covers the entire viewport. Crops the overflow. | Backgrounds, portrait mobile |
| `FILL` | Stretches non-uniformly to cover the viewport. Distorts the canvas. | Rare; only when distortion is acceptable |
| `RESIZE` | The canvas actually changes logical size to match the viewport. Your game layout code must respond to resize events. | UI-heavy games, dashboards |

`autoCenter: CENTER_BOTH` keeps the canvas centered in the viewport. The Scale Manager emits `resize` events you can subscribe to with `this.scale.on('resize', handler)` inside any scene.

For portrait mobile, you usually want to add an `orientation` config or detect it in JavaScript and show a "please rotate" overlay rather than trying to lay out a landscape game in portrait space.

### Deploying to the web

A Phaser game's `dist/` folder is static files. Any static host works:

- **GitHub Pages** — free, push `dist/` to a `gh-pages` branch or configure the Pages source in repo settings. Tools like `gh-pages` npm package automate this.
- **Netlify / Vercel** — connect a repo, set the build command (`npm run build`), set the publish directory (`dist`), and every push auto-deploys. Both have generous free tiers — verify current limits on their pricing pages.
- **itch.io** — the de-facto indie game host; upload a ZIP of `dist/`. itch.io wraps it in an iframe. Set the viewport dimensions in the game page settings to match your canvas.
- **Cloudflare Pages** — similar to Netlify/Vercel, with a global CDN.

For all of these, remember to configure the server to serve `index.html` for any unrecognized path (the "SPA fallback") if you use URL-based routing.

### Wrapping for desktop and mobile

Web → desktop via **Electron**: Electron ships a Chromium instance alongside your app. Your `dist/` folder becomes the Electron renderer. The main process (Node.js) can access the filesystem, send the game to app stores, or call native APIs. The Electron documentation has a full getting-started guide — always check it for current version requirements.

Web → mobile via **Capacitor** (preferred) or Cordova: Capacitor wraps your `dist/` in a native iOS/UIKit or Android WebView. You get access to native plugins (camera, haptics, push notifications). Capacitor is maintained by the Ionic team and generally follows current platform SDKs more closely than Cordova. Consult the Capacitor docs for current iOS/Android target requirements.

App store submission for both platforms requires provisioning profiles, signing certificates, and compliance with their content guidelines — a project in itself. Qualitatively: budget at least a day for each platform's first submission, more for any review back-and-forth.

### Input across devices

A shipped game needs to handle at minimum:

- **Keyboard** (desktop): already covered in Lesson 3.
- **Pointer** (mouse on desktop, touch on mobile): Phaser unifies these under the pointer system. A single-touch game generally works without changes.
- **Multi-touch**: `game.input.addPointer(n)` enables additional pointer slots.
- **Gamepad**: Phaser has a built-in Gamepad plugin. Enable it in config: `input: { gamepad: true }`. Poll `this.input.gamepad.pad1` in `update()`. Browser gamepad support requires the browser to detect a connected gamepad first (often a button press is needed).

A common pattern: abstract all input through a single `InputManager` class that reads from whichever source is active and exposes named intents (`isJumpPressed()`, `moveAxis()`) rather than raw key codes. Scenes query the manager, never raw hardware.

---

## The workflow (copy this)

### Step 1 — Set up Vite (if not already)

```bash
npm create vite@latest my-game -- --template vanilla
cd my-game
npm install
npm install phaser
```

If you are using a community Phaser template (check the official Phaser GitHub org for current options), clone that instead — it comes pre-wired for Vite with the correct Phaser import mode.

### Step 2 — Configure the Scale Manager in `main.js`

```js
import Phaser from 'phaser';
import { BootScene }     from './scenes/BootScene.js';
import { PreloadScene }  from './scenes/PreloadScene.js';
import { MenuScene }     from './scenes/MenuScene.js';
import { GameScene }     from './scenes/GameScene.js';
import { HUDScene }      from './scenes/HUDScene.js';
import { GameOverScene } from './scenes/GameOverScene.js';

const config = {
  type: Phaser.AUTO,
  width: 1280,
  height: 720,
  backgroundColor: '#1a1a2e',
  scale: {
    mode: Phaser.Scale.FIT,
    autoCenter: Phaser.Scale.CENTER_BOTH,
  },
  physics: {
    default: 'arcade',
    arcade: { gravity: { y: 800 }, debug: false },
  },
  scene: [BootScene, PreloadScene, MenuScene, GameScene, HUDScene, GameOverScene],
};

export default new Phaser.Game(config);
```

Keep `debug: false` in production. Strip any `console.log` calls via bundler config (Vite's `esbuild` transform can drop them — see `build.minify` and `build.terserOptions` in Vite docs).

### Step 3 — Configure `vite.config.js` for production

```js
// vite.config.js
import { defineConfig } from 'vite';

export default defineConfig({
  base: './',           // use relative paths so the bundle works on any subdirectory host
  build: {
    outDir: 'dist',
    assetsDir: 'assets',
    sourcemap: false,   // set true if you want to debug the production build
    rollupOptions: {
      output: {
        manualChunks: {
          phaser: ['phaser'],   // split Phaser into its own chunk for long-term caching
        },
      },
    },
  },
});
```

`base: './'` is critical for hosts like itch.io and GitHub Pages where the game lives at a subdirectory URL, not the root.

### Step 4 — Build

```bash
npm run build
```

Inspect `dist/`. You should see:
- `index.html` — tiny, references the hashed JS and CSS.
- `assets/phaser.<hash>.js` — the Phaser engine chunk.
- `assets/index.<hash>.js` — your game code.
- Copied asset files (images, audio, tilemaps).

Check the reported gzip sizes. Phaser is substantial; the engine chunk alone can be several hundred kilobytes gzipped. This is expected — it is a complete 2D engine. Your game-specific code should be much smaller.

### Step 5 — Test the production build locally

```bash
npm run preview
```

Vite's preview command serves `dist/` on a local port. Test here, not just in dev mode, because path issues and chunk-loading errors only appear in production builds.

### Step 6 — Deploy to GitHub Pages (example)

```bash
npm install --save-dev gh-pages
```

Add to `package.json`:
```json
"scripts": {
  "deploy": "npm run build && gh-pages -d dist"
}
```

```bash
npm run deploy
```

The first deploy takes a minute to propagate. After that, your game is live at `https://<username>.github.io/<repo>/`.

For Netlify/Vercel: connect the repo, set build command to `npm run build`, output directory to `dist`. Done. Every `git push` redeploys.

### Step 7 — Verify Scale Manager on real devices

Open the live URL on a phone. Rotate the device. Check:
- The canvas letterboxes correctly (black bars on sides or top/bottom, never distorted).
- Touch input registers at the correct game coordinates (a common bug when the canvas is scaled).
- The `resize` event fires if you subscribed to it.

You can use browser DevTools device simulation for a first pass, but always test on real hardware before calling it done.

---

## Produce the artifact

### Project structure

A maintainable Phaser project at this scale follows a clear directory convention. The names are a convention, not an API requirement — use them consistently across your team:

```
my-game/
├── index.html
├── vite.config.js
├── package.json
├── public/                    # files copied verbatim to dist/ (no hashing)
│   └── favicon.ico
├── src/
│   ├── main.js                # Phaser.Game config + boot
│   ├── constants.js           # shared magic numbers (TILE_SIZE, DEPTHS, etc.)
│   ├── scenes/
│   │   ├── BootScene.js       # set global settings, hand off to Preload
│   │   ├── PreloadScene.js    # load all assets, show progress bar
│   │   ├── MenuScene.js
│   │   ├── GameScene.js       # primary gameplay
│   │   ├── HUDScene.js        # runs in parallel above GameScene
│   │   ├── PauseScene.js      # overlay; does NOT stop GameScene time
│   │   └── GameOverScene.js
│   ├── objects/               # game entity classes
│   │   ├── Player.js
│   │   ├── Enemy.js
│   │   └── Projectile.js
│   ├── plugins/               # Phaser custom plugins
│   │   └── SavePlugin.js
│   ├── managers/              # plain JS singletons (not Phaser objects)
│   │   ├── InputManager.js
│   │   ├── AudioManager.js
│   │   └── StateMachine.js
│   └── utils/
│       ├── math.js
│       └── tweens.js
└── assets/
    ├── images/
    ├── audio/
    ├── tilemaps/
    └── atlases/
```

**Rule of thumb:** if something talks to the Phaser API, it belongs in `scenes/`, `objects/`, or `plugins/`. If it is pure logic that happens to run in a game context, it belongs in `managers/` or `utils/`.

### Scene-flow architecture (the state machine)

Every game is a state machine. The mistake is implementing it implicitly — using booleans and flags scattered across scenes to track what is happening. Implement it explicitly.

```js
// src/managers/StateMachine.js
export class StateMachine {
  constructor(initialState, transitions) {
    this._state = initialState;
    this._transitions = transitions; // { FROM: [ALLOWED_TO, ...] }
    this._listeners = {};
  }

  get state() { return this._state; }

  transition(to) {
    const allowed = this._transitions[this._state] ?? [];
    if (!allowed.includes(to)) {
      console.warn(`Invalid transition: ${this._state} → ${to}`);
      return false;
    }
    const from = this._state;
    this._state = to;
    this._listeners[to]?.forEach(fn => fn(from));
    return true;
  }

  on(state, fn) {
    (this._listeners[state] ??= []).push(fn);
    return this;
  }
}
```

Wire it up in your game config or a global manager:

```js
// src/main.js (excerpt)
import { StateMachine } from './managers/StateMachine.js';

export const GameFlow = new StateMachine('BOOT', {
  BOOT:     ['PRELOAD'],
  PRELOAD:  ['MENU'],
  MENU:     ['PLAYING'],
  PLAYING:  ['PAUSED', 'GAME_OVER'],
  PAUSED:   ['PLAYING', 'MENU'],
  GAME_OVER:['MENU', 'PLAYING'],  // PLAYING = restart
});
```

```mermaid
stateDiagram-v2
    [*] --> BOOT
    BOOT --> PRELOAD
    PRELOAD --> MENU
    MENU --> PLAYING
    PLAYING --> PAUSED
    PLAYING --> GAME_OVER
    PAUSED --> PLAYING
    PAUSED --> MENU
    GAME_OVER --> MENU
    GAME_OVER --> PLAYING
```
*The `transitions` object above, drawn as a graph — PLAYING is the only state with two exits, which is exactly the branching the object literal is awkward at showing.*

Each scene drives transitions on entry and exit:

```js
// src/scenes/GameScene.js
import { GameFlow } from '../main.js';

export class GameScene extends Phaser.Scene {
  constructor() { super('GameScene'); }

  create() {
    GameFlow.transition('PLAYING');
    GameFlow.on('GAME_OVER', () => this.scene.start('GameOverScene'));
    GameFlow.on('PAUSED',    () => this.scene.launch('PauseScene'));
  }

  playerDied() {
    GameFlow.transition('GAME_OVER');
  }
}
```

This makes the state machine the authoritative source: you can inspect `GameFlow.state` from any module without coupling it to scene internals.

### Custom plugins and managers

Phaser's plugin system has two tiers:

- **Global plugins** — instantiated once at game boot, accessible from every scene via `this.sys.get('pluginKey')` or via the registry. Good for: save/load, analytics, cross-scene services.
- **Scene plugins** — instantiated per-scene, destroyed with the scene. Good for: a camera shake system, a scene-level object pool, a tween helper library.

A minimal global plugin:

```js
// src/plugins/SavePlugin.js
export class SavePlugin extends Phaser.Plugins.BasePlugin {
  constructor(pluginManager) {
    super(pluginManager);
    this._data = {};
  }

  start() {
    this._data = JSON.parse(localStorage.getItem('save') ?? '{}');
  }

  save(key, value) {
    this._data[key] = value;
    localStorage.setItem('save', JSON.stringify(this._data));
  }

  load(key, fallback) {
    return this._data[key] ?? fallback;
  }
}
```

Register it in the game config:

```js
plugins: {
  global: [
    { key: 'SavePlugin', plugin: SavePlugin, start: true }
  ]
}
```

Access it anywhere:

```js
const save = this.sys.game.plugins.get('SavePlugin');
save.save('highScore', 9999);
```

### Entity classes

Every significant game object should be a class extending `Phaser.GameObjects.Sprite` (or `Image`, `Container`, depending on complexity). Do not manage entity state in the scene. The scene orchestrates; entities own their own behavior.

```js
// src/objects/Player.js
import { InputManager } from '../managers/InputManager.js';

export class Player extends Phaser.Physics.Arcade.Sprite {
  constructor(scene, x, y) {
    super(scene, x, y, 'player');
    scene.add.existing(this);
    scene.physics.add.existing(this);
    this.body.setMaxVelocityX(300);
    this._input = new InputManager(scene);
    this._hp = 100;
  }

  update(time, delta) {
    const { moveX, isJump } = this._input.frame();
    this.body.setVelocityX(moveX * 300);
    if (isJump && this.body.blocked.down) {
      this.body.setVelocityY(-600);
    }
    this._updateAnimation();
  }

  takeDamage(amount) {
    this._hp -= amount;
    if (this._hp <= 0) this.emit('died', this);
  }

  _updateAnimation() {
    if (!this.body.blocked.down) {
      this.anims.play('player-jump', true);
    } else if (Math.abs(this.body.velocity.x) > 10) {
      this.anims.play('player-run', true);
    } else {
      this.anims.play('player-idle', true);
    }
  }
}
```

The scene just calls `this._player.update(time, delta)` and `this.physics.add.collider(this._player, this._platforms)` — it does not replicate per-frame logic.

### HUD as a parallel scene

The HUD should run as a separate scene launched on top of GameScene, not as objects inside GameScene. This separation means:

- The HUD never pauses when gameplay pauses (or pauses independently).
- The HUD's camera is independent, so it is unaffected by the world camera's scroll/zoom.
- The HUD can be updated via the registry without tight coupling.

```js
// src/scenes/HUDScene.js
export class HUDScene extends Phaser.Scene {
  constructor() { super('HUDScene'); }

  create() {
    this._scoreText = this.add.text(16, 16, 'Score: 0', { fontSize: '24px' });

    // listen to the shared registry
    this.registry.events.on('changedata-score', (parent, value) => {
      this._scoreText.setText(`Score: ${value}`);
    });
  }
}

// GameScene updates score without knowing about the HUD:
this.registry.set('score', this.registry.get('score') + 100);
```

### Testing and debugging strategy

Phaser provides no built-in test runner. Practical strategies:

- **Unit-test pure logic** — state machines, math utilities, save/load serialization. Run these with Vitest or Jest without touching Phaser at all.
- **Scene integration tests** — render a scene in jsdom or a headless Chromium (Playwright) and assert on registry state or object positions. This is more effort but catches wiring bugs.
- **Debug scenes** — maintain a `DebugScene` that launches a specific scene directly with test fixtures. Use it during development; exclude it from the production build via tree-shaking (just do not import it from `main.js`).
- **Physics debug** — `arcade: { debug: true }` draws physics bodies. Toggle it with a keyboard shortcut during development. Remember to set `debug: false` before shipping.
- **Phaser's built-in stats** — enable `fps: { show: true }` in config to overlay frame rate. Use Chrome DevTools Performance tab to profile heavy `update()` loops.

---

## Pitfalls

**1. Using `base: '/'` when hosting on a subdirectory.**
If your game lives at `https://user.github.io/my-game/`, absolute paths (`/assets/...`) break. Set `base: './'` in `vite.config.js` to generate relative asset references.

*Fix:* Set `base: './'` and always reference assets by relative path or Phaser key, never by absolute URL.

---

**2. Touch coordinates are offset from game coordinates after scaling.**
When the Scale Manager scales the canvas, browser pointer events are in CSS pixels. Phaser converts them automatically — but only if you use Phaser's input system. If you add a raw `addEventListener('touchstart', ...)` to the canvas yourself, the coordinates will be wrong.

*Fix:* Always use Phaser's pointer system (`this.input.on('pointerdown', ...)`) for in-game input. Raw DOM listeners on the canvas are a source of coordinate confusion.

---

**3. Audio does not play on mobile until a user gesture.**
Browsers block audio autoplay. Phaser handles this with its own "audio unlock" mechanism, but if you try to play audio in `create()` of the first scene, it will silently fail.

*Fix:* Play audio only after a user gesture (button click, pointer tap). A common pattern is a "Tap to Play" splash screen in `MenuScene` that explicitly starts audio on pointer down.

---

**4. Cross-scene state stored in scene properties instead of the registry.**
Storing `this.score` in `GameScene` then trying to read it from `GameOverScene` fails because scenes are distinct objects with separate lifecycles. Scene properties disappear when the scene stops.

*Fix:* Store anything that outlives a single scene in `this.registry` (Phaser's shared data store), in your own `StateMachine` / manager singletons, or in a global plugin. Never use `game.scene.getScene('GameScene').score` from another scene — that is tight coupling and breaks if the scene is not active.

---

**5. Forgetting to destroy event listeners when scenes shut down.**
`this.registry.events.on(...)` or `EventEmitter.on(...)` inside a scene accumulates listeners across restarts. After ten restarts, ten handlers fire simultaneously.

*Fix:* Use `this.events.on('shutdown', () => { /* remove external listeners */ })` inside the scene. Alternatively, use `this.registry.events.once(...)` or always remove with `off()` in the shutdown handler. Phaser cleans up listeners on the scene's own `events` emitter automatically, but not on external emitters like `registry.events`.

---

**6. The Phaser chunk is not split, causing a very slow first load.**
If you do not separate Phaser into its own chunk, every deploy invalidates the entire bundle even when only a single line of game code changed.

*Fix:* Use `manualChunks: { phaser: ['phaser'] }` in your Rollup/Vite config. Phaser changes rarely; users cache it across visits. Your game code chunk changes frequently; it is small without Phaser.

---

**7. Calling `scene.start()` when you should call `scene.launch()`.**
`scene.start()` stops the current scene and starts a new one. `scene.launch()` starts a new scene on top without stopping the current one. Confusing the two causes the HUD or pause overlay to kill the gameplay scene underneath.

*Fix:* Use `start` for true scene transitions (Menu → Game), `launch` for overlays and parallel scenes (Game + HUD, Game + Pause), and `stop` + `resume` for temporarily suspending a scene.

---

**8. Bundling assets inside `src/` without copying them.**
Vite only copies files in `public/` verbatim. Files in `src/` are processed by the bundler. A PNG imported as `import bg from './assets/bg.png'` is handled by a plugin and gets a hashed name — but if Phaser loads it by URL string (`this.load.image('bg', 'assets/bg.png')`), Vite never transforms that string and the path breaks in production.

*Fix:* Put all game assets in `public/assets/` (or a subfolder). Phaser loads them by URL string at runtime, and Vite copies `public/` verbatim. Alternatively, use a Vite plugin (such as `vite-plugin-static-copy`) to copy from a custom location. Verify the current recommended approach in the Phaser Vite template.

---

## Terms used

**Bundler**
A tool (Vite, webpack, Rollup, Parcel) that resolves all `import` statements in a project, transforms source files, and emits a self-contained set of output files ready for the browser.

**Tree-shaking**
A bundler optimization that removes exported code that is never imported. Modules you do not import are eliminated from the output bundle.

**Cache-busting**
The practice of embedding a hash of file content in the filename so that browsers fetch a fresh copy whenever the file changes, while caching unchanged files indefinitely.

**Content-addressed filename**
A filename that includes a cryptographic hash of the file's content (e.g., `bundle.a3f9c2.js`). If the content changes, the hash changes, and so does the URL.

**Scale Manager**
Phaser's subsystem that maps the game's internal canvas size to the browser viewport, handling letterboxing, centering, and responsive resizing.

**FIT mode**
A Scale Manager mode that scales the canvas uniformly until one dimension touches the viewport edge, adding letterbox bars on the other axis.

**ENVELOP mode**
A Scale Manager mode that scales the canvas uniformly until it covers the entire viewport, cropping whatever overflows.

**RESIZE mode**
A Scale Manager mode that changes the game's logical resolution to match the viewport size, requiring layout code that responds to resize events.

**autoCenter**
A Scale Manager property that keeps the scaled canvas centered in the viewport. `CENTER_BOTH` centers on both axes.

**Global plugin**
A Phaser plugin instantiated once at game boot and accessible from any scene. Used for cross-scene services like save/load, analytics, or audio management.

**Scene plugin**
A Phaser plugin instantiated per-scene and destroyed with it. Used for scene-scoped utilities.

**State machine**
An explicit model of a system as a set of named states and allowed transitions between them. In a game, used to govern the flow between Boot, Menu, Playing, Paused, and Game Over.

**Registry**
Phaser's shared `DataManager` (`game.registry`) that any scene or plugin can read and write. Emits `changedata-<key>` events when values change, enabling loose coupling between scenes.

**HUD scene**
A scene launched in parallel over the gameplay scene to display heads-up information (score, health, minimap). Its camera is independent, so it is unaffected by world camera movement.

**Electron**
A framework for wrapping a web application in a native desktop executable using Node.js and Chromium. Used to ship browser games as Windows/macOS/Linux apps.

**Capacitor**
A framework maintained by the Ionic team for wrapping web applications in native iOS and Android WebViews, providing access to native device APIs.

**`manualChunks`**
A Rollup/Vite option that explicitly assigns modules to named output chunks, enabling fine-grained caching strategies (e.g., putting the Phaser engine in its own long-cached chunk).

**`base` (Vite config)**
The URL base path for all asset references in the built output. Setting `'./'` produces relative paths, essential for games hosted at a subdirectory URL.

**InputManager**
A custom class (not a Phaser built-in) that abstracts raw input sources (keyboard, touch, gamepad) into named intent queries, decoupling game logic from specific hardware.

---

## Going deeper

You have now seen every rung of the ladder: from booting a canvas and placing a sprite, through physics, scenes, tilemaps, audio, state architecture, performance, and finally shipping. The next frontier is everything that sits adjacent to the engine itself:

- **Multiplayer** — deterministic lockstep or authoritative server models using WebSockets (Colyseus and Nakama are popular game server options). Phaser has no built-in networking; it is an integration problem at this point.
- **Procedural generation** — wave function collapse, BSP dungeon generation, noise-based terrain. Phaser is the renderer; the algorithms are language-agnostic.
- **Advanced shaders** — Phaser wraps WebGL, and you can write custom GLSL fragment shaders via `Phaser.Renderer.WebGL.Pipeline`. Post-processing effects (blur, scanlines, color grading) live here.
- **Publishing to app stores** — the Electron Forge and Capacitor CLI documentation cover signing, packaging, and submission workflows for each store in detail.
- **Game design fundamentals** — the architecture is solid; now the craft questions shift from engineering to design: game feel, juice, difficulty curves, and feedback loops.

The one-line bridge: you have built the machine and shipped it — what it actually does to the player, how it feels, how it teaches itself, and why players return, are the questions that come next.
