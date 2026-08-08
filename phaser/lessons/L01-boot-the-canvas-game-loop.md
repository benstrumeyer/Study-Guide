# Boot the Canvas: Game Config and the Loop
> **The engine is a loop**: Phaser is a renderer plus a clock plus a system bus — everything else is built on those three things.

**Tier:** Beginner  ·  **Lesson handle:** Stand up a single HTML page that creates a `Phaser.Game`, draws something to the canvas in `create()`, and logs a counter in `update()` — proving you understand that `update()` runs every frame and `create()` runs once.

---

## Intuition

Imagine a flipbook. You draw a slightly different picture on each page, then flick the pages fast enough that your eye sees motion. A game engine is a machine that does this for you — sixty times per second — and Phaser is one such machine designed specifically for 2D games in the browser.

But Phaser is more than a drawing board. Before it can draw anything it needs to answer several questions: Where on the page should the canvas live? How wide and tall should it be? Should it use the GPU (WebGL) or fall back to the old 2D canvas API? Once those questions are answered, Phaser sets up the canvas element in your HTML, wires up a `requestAnimationFrame` loop, and then asks your code: what do you want to draw?

Your code answers that question through three functions you hand to Phaser: `preload`, `create`, and `update`. Think of them like this:

- **`preload`** — The loading dock. You tell Phaser what assets (images, sounds, data files) to fetch before anything else happens. Phaser waits until they are all downloaded before proceeding.
- **`create`** — The setup crew. Called exactly once, after loading is done. You build your scene here: place sprites, set up text, register physics bodies. The stage is prepared once.
- **`update`** — The performance itself. Called on every single frame — ideally sixty times per second. This is where things move, checks happen, and the game reacts to the player.

The mental model that matters most for this lesson: **`create` is a constructor; `update` is a loop body.** If you put something in `update` that should only happen once, it will happen sixty times a second and you will spend an afternoon wondering why.

---

## What's actually happening

### The Game instance

When you write `new Phaser.Game(config)`, Phaser does a cascade of initialization work:

1. It reads your config object and validates it.
2. It creates a `<canvas>` element (or finds the one you pointed it at) and injects it into the DOM.
3. It creates a **renderer** — either a WebGL context or a 2D canvas context, depending on your `type` setting and what the browser supports.
4. It starts its internal **System Bus** (an event emitter that different subsystems use to talk to each other).
5. It boots all the subsystems your config enables: the Input Manager, the Sound Manager, the Texture Manager, the Animation Manager, and others.
6. It starts the **Game Loop**.

The Game instance is a singleton-per-canvas. You rarely interact with it directly after construction. It sits in the background orchestrating everything.

### The renderer: AUTO, CANVAS, WEBGL

Phaser ships with two renderers. WebGL hands drawing commands to the GPU through the browser's WebGL API — it is fast, supports batching, and enables shader effects. The 2D Canvas renderer uses the familiar `CanvasRenderingContext2D` API — slower for many objects, but universally supported.

The `type` field in your config controls which one you get:

- `Phaser.AUTO` — Try WebGL first; fall back to Canvas if WebGL is unavailable. This is the default and almost always the right choice.
- `Phaser.WEBGL` — Demand WebGL; throw if unavailable.
- `Phaser.CANVAS` — Always use the 2D canvas renderer.

For this lesson it does not matter which renderer runs — the visual output is identical for simple shapes and text. It will matter in later lessons when you are drawing hundreds of sprites or applying post-processing effects.

### The game loop

The loop is driven by the browser's `requestAnimationFrame` (rAF). Every time the browser is ready to paint a new frame — roughly every 16.67 ms at 60 Hz on a typical display — it calls back into Phaser's loop. Phaser then:

1. Advances its **Time** subsystem (calculating delta time — how many milliseconds passed since the last frame).
2. Calls the **Scene Manager**, which iterates through active scenes and runs their update logic.
3. Calls the **Renderer**, which walks the display list and draws everything.
4. Calls rAF again to schedule the next frame.

Your `update(time, delta)` function is called inside step 2. The `time` argument is the total elapsed milliseconds since the game started; `delta` is the milliseconds since the last frame. Using `delta` to scale movement is essential for frame-rate-independent motion (covered in rung 3).

```mermaid
sequenceDiagram
    participant Browser
    participant rAF as requestAnimationFrame
    participant Time as Time subsystem
    participant Scenes as Scene Manager
    participant Renderer

    Browser->>rAF: ready to paint next frame
    rAF->>Time: advance(delta)
    Time->>Scenes: update(time, delta)
    Scenes->>Renderer: draw display list
    Renderer->>Browser: pixels committed
    Renderer->>rAF: schedule next frame
```
*One tick of Phaser's game loop — driven entirely by the browser's own paint cycle, not a fixed timer.*

### The scene and the function-set shorthand

Phaser organizes all game content into **Scenes**. A Scene is a self-contained context with its own display list, input handlers, physics world, and cameras. A full game might have a `PreloaderScene`, a `MenuScene`, a `GameScene`, and a `GameOverScene`.

For simple single-scene projects, Phaser accepts a **scene function set** shorthand directly in the config instead of a full Scene class. You pass an object with `preload`, `create`, and `update` properties, and Phaser wraps it in a Scene for you. This is the quickest way to get something on screen, and it is exactly what this lesson uses. You will graduate to proper Scene classes in rung 6.

Inside `preload`, `create`, and `update`, `this` refers to the **Scene context** — the live Scene instance. That means `this.add`, `this.load`, `this.input`, `this.physics`, etc., are all available as properties.

### `file://` vs a local dev server

Phaser itself runs fine from a `file://` URL for trivial setups — just opening your HTML file in a browser. But the moment you try to load any external asset (an image, a JSON tilemap, an audio file), the browser's same-origin policy blocks the request. Assets loaded with `this.load.*` are fetched via HTTP, and `file://` is not HTTP.

The fix is to run a tiny local web server. The simplest options:

- `npx serve .` — install nothing permanently, works immediately if you have Node.
- `python -m http.server 8080` — ships with Python 3, zero configuration.
- VS Code's "Live Server" extension — click a button.

For this lesson, since we are not loading external files, `file://` works. Start using a dev server from rung 4 onward when assets enter the picture.

---

## The workflow (copy this)

1. **Create a project folder** with a single `index.html` file. No build tool, no bundler — just a file.

2. **Add the Phaser script tag.** Pull Phaser from a CDN for now:
   ```html
   <script src="https://cdn.jsdelivr.net/npm/phaser/dist/phaser.min.js"></script>
   ```
   Verify the CDN URL resolves to the latest stable release by checking the Phaser GitHub releases page or the official Phaser site — CDN paths change between major versions.

3. **Write your config object.** At minimum: `type`, `width`, `height`, and `scene`.

4. **Write your scene function set.** Three functions: `preload` (can be empty), `create` (draw something), `update` (log or move something).

5. **Instantiate the game.** `new Phaser.Game(config)` — that one line starts everything.

6. **Open a terminal, start a local server** (`npx serve .`), and navigate to `http://localhost:3000` (or whatever port it picks). Confirm the canvas appears.

7. **Open DevTools** and watch the console. You should see your `update` log firing rapidly — dozens of times per second. That cadence is the heartbeat of every game you will ever write.

8. **Experiment deliberately:**
   - Add a `console.log('create ran')` inside `create`. Reload. It appears once.
   - Add a counter inside `update` and increment it each frame. Log it. Watch it climb.
   - Move your canvas `add.*` call from `create` into `update`. Reload. Watch what breaks (hundreds of overlapping objects pile up instantly). Move it back.

---

## Produce the artifact

Below is the complete, minimal HTML file for this lesson. Read every comment — they are part of the lesson.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L01 — Boot the Canvas</title>
  <style>
    /* Remove default margin so the canvas sits flush in the corner. */
    body { margin: 0; background: #1a1a2e; }
  </style>
</head>
<body>

  <!--
    Phaser will create a <canvas> element and inject it into <body>
    automatically, because we didn't specify a 'parent' in the config.
    You can alternatively give it a DOM id: parent: 'game-container'.
  -->

  <!-- Pull Phaser from a CDN. Check phaser.io for the current stable URL. -->
  <script src="https://cdn.jsdelivr.net/npm/phaser/dist/phaser.min.js"></script>

  <script>
    // ─── 1. SCENE FUNCTION SET ────────────────────────────────────────────────
    //
    // These three functions are called by Phaser in order:
    //   preload  → fetch assets  (runs once, before create)
    //   create   → build scene   (runs once, after preload)
    //   update   → tick logic    (runs every frame, forever)
    //
    // Inside each function, `this` is the live Scene instance.
    // That gives you access to this.add, this.load, this.input, etc.

    function preload() {
      // Nothing to load this lesson — we're drawing primitives only.
      // In rung 4 you will use this.load.image(), this.load.spritesheet(), etc.
    }

    // frameCount lives here, outside update(), so it persists across frames.
    // If you declared it with `let frameCount = 0` inside update(),
    // it would reset to 0 on every single frame. Classic mistake.
    let frameCount = 0;

    function create() {
      // ── Text ─────────────────────────────────────────────────────────────
      // this.add.text(x, y, content, style) places a Text game object
      // on the display list. Phaser will draw it every frame automatically.
      this.add.text(20, 20, 'L01 — Boot the Canvas', {
        fontSize: '28px',
        color: '#e0e0ff',
        fontFamily: 'monospace',
      });

      this.add.text(20, 60, 'create() ran once — check the console.', {
        fontSize: '16px',
        color: '#a0a0cc',
        fontFamily: 'monospace',
      });

      // ── Rectangle ────────────────────────────────────────────────────────
      // this.add.rectangle(x, y, width, height, fillColor)
      // x and y position the CENTER of the rectangle by default (origin 0.5).
      this.add.rectangle(400, 300, 120, 80, 0x6c63ff);

      // ── Circle ───────────────────────────────────────────────────────────
      this.add.circle(600, 200, 40, 0xff6584);

      // ── Proof: create() fires exactly once ───────────────────────────────
      console.log('create() ran — this happens once, then never again.');
    }

    function update(time, delta) {
      // time  = total ms elapsed since the game started
      // delta = ms since the last frame (use this to scale movement later)

      frameCount++;

      // Log every 60 frames (roughly once per second) to avoid flooding
      // the console with thousands of lines.
      if (frameCount % 60 === 0) {
        console.log(
          `update() frame ${frameCount} | elapsed: ${Math.round(time / 1000)}s | delta: ${Math.round(delta)}ms`
        );
      }
    }

    // ─── 2. CONFIG OBJECT ─────────────────────────────────────────────────────
    //
    // This object is the single source of truth for how Phaser boots.
    // Everything you don't specify gets a sensible default.

    const config = {
      // type: which renderer to use.
      //   Phaser.AUTO   → try WebGL first, fall back to Canvas  (recommended)
      //   Phaser.WEBGL  → WebGL only (error if unavailable)
      //   Phaser.CANVAS → 2D Canvas API only
      type: Phaser.AUTO,

      // width / height: the canvas's logical pixel dimensions.
      // These are game coordinates, not CSS pixels.
      // On a HiDPI / Retina screen Phaser can scale up — covered in rung 10.
      width: 800,
      height: 600,

      // backgroundColor: painted before every frame draw.
      // Accepts CSS color strings or 0xRRGGBB hex integers.
      backgroundColor: '#0f0f23',

      // parent: the DOM element (or its id string) to inject the canvas into.
      // Omit it to inject directly into <body>.
      // parent: 'game-container',

      // scene: Phaser accepts either a Scene class, an array of Scene classes,
      // or — for single simple scenes — a plain object with preload/create/update.
      scene: { preload, create, update },
    };

    // ─── 3. BOOT ──────────────────────────────────────────────────────────────
    //
    // This one line starts the entire engine:
    //   • creates the canvas
    //   • starts the renderer
    //   • boots all subsystems
    //   • starts the game loop
    //   • calls preload → create → update (update repeats forever)

    const game = new Phaser.Game(config);

    // You rarely need the `game` variable after this. It's available on
    // window implicitly. In larger projects you'd pass it around or
    // access subsystems through scene references instead.
  </script>
</body>
</html>
```

### What you should see

- A dark canvas, 800 × 600, with a purple rectangle and a pink circle.
- Two lines of text in the upper-left.
- In DevTools console: `create() ran — this happens once, then never again.` appearing exactly once on load.
- Every second, a new log line: `update() frame 60 | elapsed: 1s | delta: 16ms` (numbers approximate depending on your machine's frame rate).

---

## Pitfalls

### 1. Putting one-time setup inside `update()`

**Symptom:** You see hundreds of overlapping text labels or rectangles piling up within seconds of running the game.

**Cause:** `update()` runs every frame. If you call `this.add.text(...)` inside `update()`, Phaser creates a new Text game object and adds it to the display list on every tick.

**Fix:** Anything that should exist once belongs in `create()`. If you need to change a value each frame (the text content, position, color), create the object in `create()`, save a reference, and mutate it in `update()`:

```js
// In create():
this.statusText = this.add.text(20, 100, 'Frame: 0', { color: '#fff' });

// In update():
this.statusText.setText(`Frame: ${frameCount}`);
```

### 2. Forgetting that `this` is the Scene

**Symptom:** `TypeError: Cannot read properties of undefined (reading 'add')` — even though you copied working code.

**Cause:** You used an arrow function for `preload`, `create`, or `update`. Arrow functions do not have their own `this` — they inherit it from the enclosing scope, which is not the Scene.

**Fix:** Use `function` keyword declarations (or method shorthand in an object literal), not arrow functions, for your scene lifecycle functions.

```js
// Wrong — arrow function captures outer `this`, not the Scene
const create = () => {
  this.add.text(0, 0, 'broken'); // `this` is window or undefined
};

// Right — `this` is bound by Phaser to the Scene instance
function create() {
  this.add.text(0, 0, 'works');
}
```

### 3. Using `file://` and then wondering why assets don't load

**Symptom:** Your game works perfectly until you try to load an image or audio file. Then you see CORS errors or silent failures.

**Cause:** Browsers block `XMLHttpRequest` / `fetch` requests from `file://` URLs due to the same-origin policy. Phaser's asset loader uses these APIs internally.

**Fix:** Serve your project over HTTP with a local dev server. `npx serve .` or `python -m http.server 8080` are one-liners that work everywhere.

### 4. Stale CDN URL

**Symptom:** A blank page with a `404` or `Failed to load resource` error in the console pointing at the Phaser script tag.

**Cause:** CDN paths include version numbers. A URL that worked six months ago may 404 after a major release restructures the package.

**Fix:** Go to the official Phaser site (phaser.io) or the Phaser npm page and copy the recommended CDN script tag for the current stable release. Do not copy it from a tutorial that is more than a year old.

### 5. Canvas not visible due to CSS

**Symptom:** The canvas element exists in the DOM (you can see it in DevTools), but the page is blank.

**Cause:** The default body margin, or a CSS `overflow: hidden` on a parent, is clipping or offsetting the canvas. Sometimes the page background color matches the canvas background color and the canvas appears invisible.

**Fix:** Add `body { margin: 0; }` at minimum. Use DevTools to inspect the canvas element's bounding box. Temporarily give it a bright border: `canvas { border: 2px solid red; }`.

### 6. Expecting `update()` to run a fixed number of times per second

**Symptom:** Frame-rate-sensitive logic (movement, timers based on frame count) runs differently on different machines or in different browser tabs.

**Cause:** `requestAnimationFrame` syncs to the display's refresh rate, which varies — 60 Hz, 120 Hz, 144 Hz, or lower when the tab is in the background. A machine running at 120 Hz calls `update()` twice as often as one at 60 Hz.

**Fix:** Use the `delta` parameter (milliseconds since the last frame) to scale all time-dependent logic. You will build this habit in rung 3. For this lesson, just observe that `delta` is printed in the console and note that it hovers around 16 ms at 60 Hz.

---

## Terms used

**`requestAnimationFrame` (rAF)**
A browser API that calls a function immediately before the browser paints the next frame. Phaser drives its entire game loop from rAF. It syncs the game to the display's refresh rate and pauses automatically when the tab is backgrounded.

**Game instance (`Phaser.Game`)**
The root object created by `new Phaser.Game(config)`. Owns the renderer, the Scene Manager, the Input Manager, the Texture Manager, and other subsystems. Created once; almost never accessed directly in day-to-day game code.

**Config object**
A plain JavaScript object passed to `Phaser.Game`. Declares the renderer type, canvas dimensions, background color, and the initial scene(s). Phaser reads it once at startup.

**Renderer**
The subsystem that translates game object data (position, texture, tint, alpha) into pixels on the canvas. Phaser ships two: WebGL (GPU-accelerated) and Canvas (CPU 2D context). Selected by the `type` field in config.

**`Phaser.AUTO`**
A constant telling Phaser to choose the renderer: WebGL if supported, Canvas otherwise. The safest and most common value for `type`.

**Scene**
A self-contained context that owns a display list, a camera, input handlers, and (optionally) its own physics world. Most games have multiple scenes. This lesson uses a single scene expressed as a function-set shorthand.

**Scene function set**
A plain object `{ preload, create, update }` passed as the `scene` value in config. Phaser wraps it in a Scene internally. Useful for simple single-scene projects; replaced by Scene class instances in more complex games.

**`preload()`**
Scene lifecycle hook called once before `create`. The correct place to call `this.load.*` methods to queue asset downloads. Phaser waits for all queued loads to complete before calling `create`.

**`create()`**
Scene lifecycle hook called once, after loading is complete. The correct place to build your scene: add game objects, set up physics bodies, register one-shot event listeners.

**`update(time, delta)`**
Scene lifecycle hook called every frame. `time` is total elapsed ms; `delta` is ms since the last frame. The correct place for per-frame logic: movement, collision checking, AI ticks, input polling.

**Display list**
The ordered collection of game objects (sprites, text, shapes, etc.) that Phaser draws each frame. Objects added with `this.add.*` go onto the scene's display list. Order matters: later entries draw on top.

**`this.add.*`**
The factory namespace on a Scene for creating game objects and placing them on the display list in one call. Examples: `this.add.text()`, `this.add.image()`, `this.add.rectangle()`. "add" means "create and immediately register for drawing."

**`delta`**
Milliseconds elapsed since the previous frame. At 60 fps this is roughly 16.67 ms; at 120 fps roughly 8.33 ms. Multiply speed values by `delta / 1000` to make movement frame-rate-independent.

**Same-origin policy**
A browser security rule that restricts which resources a page can fetch depending on its origin (protocol + host + port). Causes asset loads to fail when running from `file://`. Solved by serving files over HTTP with a local dev server.

---

## Going deeper

**Immediate experiments (do before moving on):**

- Change `width` and `height` in the config. What happens to the canvas? What happens to the positions of your shapes?
- Change `backgroundColor` to `'#ff0000'`. Note that the value can be a CSS string or a hex integer (`0xff0000`).
- Change `type` to `Phaser.CANVAS`. Open DevTools and look at the `<canvas>` element's context attribute. Then change it to `Phaser.WEBGL` and compare.
- Add a `parent: 'game-container'` to the config. Add a `<div id="game-container"></div>` to your HTML. Reload. Watch where Phaser injects the canvas.
- Remove the `if (frameCount % 60 === 0)` guard from your `update` log. Watch the console flood with thousands of lines per second. Restore the guard.

**Read in the Phaser docs:**

- The full list of config keys (`Phaser.Types.Core.GameConfig`) — width, height, type, scene, backgroundColor are just the beginning. Look for `fps`, `render`, `physics`, `scale` — you will use them all in later rungs.
- `Phaser.Scene` — the full class that the function-set shorthand is wrapping. Understand `this.sys` and `this.game` as escape hatches back to the root engine.
- The `boot`, `start`, `ready`, and `shutdown` scene events — the full lifecycle beyond just `preload/create/update`.

**Bridge to rung 2:**

Everything you drew this lesson — rectangles, circles, text — is a **Game Object** on the **display list**. Rung 2 makes that model explicit: you will add your first **sprite** (a textured image object), learn how **origin** controls the pivot point for position and rotation, understand **depth** for layering, and see the difference between `this.add.*` (registers for drawing) and `this.make.*` (creates without registering). The display list is the foundation everything else in Phaser builds on — once you understand it deeply, placing and layering anything in any future scene becomes mechanical.
