# Your First Sprite and the Display List
> **From blank canvas to living screen**: place images, control layering, and transform objects with position, origin, depth, scale, rotation, and alpha.

**Tier:** Beginner  ·  **Lesson handle:** Load two images, place them on screen, set one's origin to its center and rotate it, and use depth/setDepth to control which draws on top.

---

## Intuition

Picture a theater stage. The stage itself is always there — that is your canvas, the thing Phaser boots in L01. Now picture the stage manager walking out with a stack of flat cardboard cutouts — actors, scenery, props — and pinning them to the stage one by one. Each cutout lands on top of whatever was already there. The pile of pinned cutouts, in the order they were pinned, is the **display list**.

That is almost exactly what Phaser does. Every time you call `this.add.image(...)` or `this.add.sprite(...)` inside `create()`, you are handing a cutout to the stage manager and it gets pinned on top of the current pile. Phaser draws the pile from bottom to top every frame, so later-added objects appear in front of earlier ones — unless you intervene with `depth`.

Now zoom in on a single cutout. Where is its handle — the point you grip when you move it? By default Phaser grabs the top-left corner. That means when you say "put this cutout at position (400, 300)" Phaser places the **top-left corner** at (400, 300). That is the **origin**. You can move the grip to the center, the bottom edge, or anywhere else as a fraction of the object's width and height. Once you understand the origin, rotation and scaling become obvious: Phaser rotates and scales the object around that grip point.

Hold that mental model — display list as ordered pile, origin as grip point — and this entire lesson clicks into place.

---

## What's Actually Happening

### The asset pipeline: preload → create

Phaser has a built-in asset loader. You describe what you want in `preload()`, and Phaser issues the network requests, waits for every asset to finish, then calls `create()`. Nothing in `create()` can reference an asset that wasn't declared in `preload()` — you'll get a blank or a missing-texture checkerboard if you try.

```js
preload() {
  // Key     URL (relative to your HTML file)
  this.load.image('sky',   'assets/sky.png');
  this.load.image('logo',  'assets/logo.png');
}
```

The first argument is a **texture key** — a string that becomes the in-memory name for this asset. The second is the URL. After `preload()` finishes, Phaser stores the decoded texture in its **texture manager** under that key. Every subsequent reference uses the key, not the URL.

### GameObjects: Image vs Sprite

Phaser has two lightweight display objects for still pictures:

| Class | Use when |
|---|---|
| `Image` | The texture never changes frame-to-frame. No animation support needed. Lighter. |
| `Sprite` | You plan to run animations, or the object needs an animation state machine. Slightly heavier. |

For this lesson we use `Image`. Later lessons introduce `Sprite` when animations arrive.

### The GameObjectFactory: `this.add`

Inside any Phaser Scene, `this.add` is the **GameObjectFactory**. It creates an object, adds it to the scene's display list, and returns a reference to it.

```js
const sky = this.add.image(400, 300, 'sky');
```

Arguments: `(x, y, textureKey)`. The object is born at those coordinates and immediately becomes part of what Phaser draws.

### The GameObjectCreator: `this.make`

`this.make` is the **GameObjectCreator**. It creates the object but does **not** add it to the display list automatically. You get an object you can configure before it appears, or one you might never add at all (for off-screen processing, thumbnail generation, etc.).

```js
// Not on screen yet
const logo = this.make.image({ x: 400, y: 300, key: 'logo', add: false });
// Now add it yourself when ready
this.add.existing(logo);
```

The `add: false` flag is the explicit opt-out. You can also pass `add: true` (the default) to make `this.make` behave like `this.add`.

**Rule of thumb:** reach for `this.add` in 95% of cases. Use `this.make` only when you need deferred or conditional display.

### The Display List

Every scene has one display list — an ordered array of GameObjects. Phaser iterates it front-to-back each frame and issues draw calls in that order, so **lower index = drawn first = appears behind**.

```
Display list index:  0        1        2
                   [sky]   [ground]  [player]
                    ↑ behind           ↑ in front
```

The display list is not a tree (unlike the DOM). It is a flat ordered array. When you `add.image(...)`, Phaser pushes the new object to the end of the array, which is why later additions appear in front.

### Depth: overriding list order

List order is inconvenient to manage directly as a game grows — you'd have to carefully sequence every `add` call. Phaser provides a `depth` property (sometimes called the z-index) that overrides raw list order for the renderer.

```js
sky.setDepth(0);
logo.setDepth(10);
```

Objects are sorted by depth before rendering, ascending. Higher depth = in front. Objects at the same depth fall back to their list order. Depth defaults to `0` for every object, which is why list order matters when you haven't set it explicitly.

### Origin: the grip point

Origin is expressed as a fraction of the object's dimensions:

- `(0, 0)` — top-left corner (Phaser default)
- `(0.5, 0.5)` — center (often what you want)
- `(1, 1)` — bottom-right corner
- `(0.5, 1)` — bottom-center (handy for characters standing on the ground)

```js
logo.setOrigin(0.5, 0.5); // center grip
logo.setOrigin(0);         // shorthand for (0, 0) — top-left
logo.setOrigin(0.5);       // shorthand for (0.5, 0.5) — center
```

Changing the origin does not move the texture pixels in memory. It shifts which point on the object is treated as its anchor for positioning, rotation, and scaling. If you set origin to center and then move the object to (400, 300), the center of the image lands at (400, 300). With origin at top-left, the top-left corner lands there instead.

### The transform properties

Every GameObject has these writable properties (and matching setter methods):

| Property | Setter | Range / unit | Notes |
|---|---|---|---|
| `x`, `y` | `setPosition(x, y)` | pixels | World position |
| `scaleX`, `scaleY` | `setScale(x, y)` or `setScale(s)` | multiplier | 1 = original size, 2 = double |
| `rotation` | `setRotation(radians)` | radians | Full circle = `Math.PI * 2` |
| `angle` | `setAngle(degrees)` | degrees | Convenience alias for `rotation` |
| `alpha` | `setAlpha(value)` | 0–1 | 0 = invisible, 1 = opaque |
| `tint` | `setTint(color)` | 0xRRGGBB | Multiplicative color overlay |
| `visible` | `setVisible(bool)` | boolean | Hides without removing from list |
| `depth` | `setDepth(value)` | any number | Higher = in front |

All setters return `this`, so you can chain them:

```js
this.add.image(400, 300, 'logo')
  .setOrigin(0.5)
  .setScale(0.8)
  .setAngle(45)
  .setAlpha(0.9);
```

### Rotation and origin interaction

Rotation always happens around the origin point. This is why centering the origin before rotating usually gives the result you expect: the object spins around its own middle. With origin at top-left (the default), the object orbits around its top-left corner, which looks like it is swinging on a pin.

### `setVisible` vs. removing from the display list

`setVisible(false)` hides the object but keeps it in the display list. Phaser still iterates over it (with a fast early-out), and its physics body (if any) stays active. Use `setVisible` for temporary hiding.

To truly remove an object from the display list without destroying it: `this.children.remove(object)` or `scene.sys.displayList.remove(object)`.

To destroy it entirely (frees memory): `object.destroy()`.

---

## The Workflow (copy this)

1. **Create your project folder** with an `index.html`, a `game.js`, and an `assets/` subfolder. Drop two PNG images into `assets/` — call them `sky.png` and `logo.png` (or any names; just keep them consistent).

2. **Serve it locally.** Phaser loads assets over HTTP, so opening `index.html` directly as a `file://` URL will cause CORS errors. Use a simple local server:
   ```
   npx serve .
   # or: python -m http.server 8080
   ```

3. **Boot the game** with a config that targets a canvas element:
   ```js
   const config = {
     type: Phaser.AUTO,
     width: 800,
     height: 600,
     scene: { preload, create }
   };
   const game = new Phaser.Game(config);
   ```

4. **Declare assets in `preload()`** using `this.load.image(key, url)` for each image.

5. **Place objects in `create()`** with `this.add.image(x, y, key)`. Capture the return value in a variable.

6. **Set the origin** on any object you plan to rotate or want centered: `object.setOrigin(0.5)`.

7. **Apply transforms** — angle, scale, alpha, tint — via the setter methods.

8. **Set depth** on objects that need a specific z-order: `object.setDepth(n)`. Objects without an explicit depth are all at `0` and fall back to list order.

9. **Open the browser console** (F12) and check for red errors. The most common: asset key typo, wrong URL, serving from `file://`.

10. **Tweak and iterate** — change numbers and refresh. You don't need a build step for this lesson.

---

## Produce the Artifact

Here is the complete two-file skeleton for this lesson. Fill in your actual asset filenames, adjust the numbers, and load it in a browser.

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L02 — First Sprite and Display List</title>
  <style>
    * { margin: 0; padding: 0; }
    body { background: #1a1a2e; display: flex; justify-content: center; align-items: center; height: 100vh; }
  </style>
</head>
<body>
  <!-- Phaser 3 from CDN — pin to a specific version for real projects -->
  <script src="https://cdn.jsdelivr.net/npm/phaser@3/dist/phaser.js"></script>
  <script src="game.js"></script>
</body>
</html>
```

### `game.js`

```js
// ─────────────────────────────────────────────
//  L02 — Your First Sprite and the Display List
// ─────────────────────────────────────────────

const config = {
  type: Phaser.AUTO,        // let Phaser pick WebGL or Canvas
  width: 800,
  height: 600,
  backgroundColor: '#2d2d44',
  scene: { preload, create }
  // No update() — this lesson is static
};

new Phaser.Game(config);

// ── 1. PRELOAD ────────────────────────────────
// Phaser loads these assets before calling create().
// Nothing below can reference 'sky' or 'logo' before preload finishes.

function preload() {
  // Replace the URLs with your own image files.
  this.load.image('sky',  'assets/sky.png');
  this.load.image('logo', 'assets/logo.png');
}

// ── 2. CREATE ─────────────────────────────────
// By the time create() runs, all assets are in the texture manager.

function create() {

  // ── A. Background image ──────────────────────
  // Place 'sky' so its top-left corner is at the canvas origin (0,0).
  // Default origin is (0, 0) — top-left — so this tiles the full canvas
  // if the image is 800×600. No need to set origin here.
  const sky = this.add.image(0, 0, 'sky');
  sky.setOrigin(0, 0);   // explicit top-left — same as the default
  sky.setDepth(0);        // background layer

  // ── B. Foreground logo ───────────────────────
  // Center the logo on screen and rotate it 15 degrees.
  // setOrigin(0.5) means the CENTER of the image sits at (400, 300).
  const logo = this.add.image(400, 300, 'logo');
  logo.setOrigin(0.5);           // center grip — rotation will spin around the middle
  logo.setAngle(15);             // 15 degrees clockwise
  logo.setScale(0.75);           // shrink to 75% so it fits nicely
  logo.setAlpha(0.95);           // very slightly transparent, just to show it works
  logo.setDepth(10);             // draw in front of sky (depth 0)

  // ── C. Depth experiment ─────────────────────
  // Add a third image AFTER the logo in list order,
  // but force it behind by giving it a lower depth.
  const behind = this.add.image(350, 250, 'logo');
  behind.setOrigin(0.5);
  behind.setTint(0xff6666);      // red tint so you can tell them apart
  behind.setScale(0.6);
  behind.setDepth(5);            // between sky (0) and logo (10) → sandwiched

  // ── D. Console diagnostics ──────────────────
  // Helpful during dev — see what Phaser's display list looks like.
  console.log('Display list length:', this.children.length);
  // Output: 3 (sky, logo, behind)
  // Render order after depth sort: sky(0) → behind(5) → logo(10)

  // ── E. Demonstrate this.make (off-list creation) ─────
  // Created but NOT on screen because add:false.
  const ghost = this.make.image({ x: 200, y: 150, key: 'logo', add: false });
  ghost.setOrigin(0.5);
  ghost.setAlpha(0.3);
  ghost.setTint(0x88aaff);
  // Add it manually whenever you're ready:
  this.add.existing(ghost);
  // Now it IS on screen, at default depth 0 (behind logo and behind).
  // Move it in front if needed: ghost.setDepth(20);
}
```

**What you should see:** A sky background filling the canvas, then the tinted red logo at depth 5, then the original logo (slightly transparent, rotated 15°) on top at depth 10, and the pale blue ghost image at depth 0 behind everything except the sky.

**Experiment prompts:**
- Change `logo.setDepth(10)` to `logo.setDepth(3)` — watch it drop behind the red one.
- Change `logo.setAngle(15)` to `logo.setAngle(180)` — the image flips upside down, rotating around its center because origin is `(0.5, 0.5)`.
- Change `logo.setOrigin(0.5)` to `logo.setOrigin(0, 0)` — now re-rotate; notice it swings around the top-left corner instead.
- Set `sky.setVisible(false)` — the sky vanishes but the other objects stay.
- Call `sky.destroy()` — the sky is removed and freed.

---

## Pitfalls

### 1. Loading from `file://` — CORS error in the console

**Symptom:** Browser console shows `Cross-Origin Request Blocked` or `Access to XMLHttpRequest ... from origin 'null' has been blocked`. The canvas is blank.

**Cause:** Phaser uses `XMLHttpRequest` to load assets. Browsers block those requests when the page is opened directly as a local file (the `file://` protocol).

**Fix:** Run any local HTTP server. `npx serve .` from your project folder is the quickest. The URL in your browser should start with `http://localhost`.

---

### 2. Asset key typo — missing texture checkerboard

**Symptom:** Phaser renders a small black-and-white checkerboard where your image should be. The console may show `[Texture Manager] No texture found matching key: 'lgo'`.

**Cause:** The key passed to `this.add.image` doesn't match any key registered in `preload()`. Typo, wrong capitalization, or you loaded under one key and referenced another.

**Fix:** Keep keys short and lowercase. Paste the exact same string literal into both `this.load.image` and `this.add.image`, or store the key in a constant:
```js
const KEYS = { sky: 'sky', logo: 'logo' };
this.load.image(KEYS.logo, 'assets/logo.png');
const logo = this.add.image(400, 300, KEYS.logo);
```

---

### 3. Image positioned off-screen

**Symptom:** No image visible, but no errors. You can verify the object exists with `console.log(logo.x, logo.y)`.

**Cause:** The x/y coordinates place the origin point outside the canvas bounds. With origin `(0, 0)` and coordinates `(900, 300)` on an 800-wide canvas, the entire image is off the right edge.

**Fix:** Remember the canvas goes from `(0, 0)` top-left to `(width, height)` bottom-right. Use `this.add.image(width/2, height/2, key)` as a safe starting point, then move from there. Also confirm the image's actual pixel dimensions — a 64×64 sprite placed at (400, 300) with origin (0.5) will be entirely on screen; placed with origin (0, 0) its top-left corner is at (400, 300) so its bottom-right reaches (464, 364).

---

### 4. Rotation looks wrong — object spinning around corner

**Symptom:** You call `setAngle(45)` and the image swings awkwardly instead of spinning in place.

**Cause:** You forgot to set the origin. Default origin is top-left `(0, 0)`, so rotation pivots around the top-left corner.

**Fix:** Call `setOrigin(0.5)` before or after `setAngle` — order doesn't matter, origin is applied at render time. For objects that sit on the ground (like a character), `setOrigin(0.5, 1)` puts the anchor at the bottom-center, which looks natural.

---

### 5. Depth not taking effect — objects still in list order

**Symptom:** You set `logo.setDepth(100)` but the logo still appears behind another object.

**Cause A:** The other object also has a high depth, or neither has been explicitly set (both at default `0`), so Phaser falls back to list order.

**Cause B:** You set `depth` before calling `this.add.*`, which is fine, but then added the objects in the wrong order relative to their depth values and expected list order to win. List order only wins when depths are tied.

**Fix:** Log both objects' depths: `console.log(logo.depth, other.depth)`. Set them to clearly different values like `0`, `10`, `20` during development to make the sort order unambiguous.

---

### 6. `this.make.image` not appearing on screen

**Symptom:** You created an image with `this.make.image(...)` and it is invisible.

**Cause:** `this.make` does not add to the display list by default. You created the object but never displayed it.

**Fix:** Either pass `add: true` in the config object, or call `this.add.existing(object)` afterward. Or just use `this.add.image(...)` — if you don't have a specific reason to defer display, `this.add` is simpler.

---

### 7. Chaining setters — forgetting `this.add` returns the object

**Symptom:** You try to chain off `this.add.image(...)` but get a property error.

**Cause:** You're not confused — `this.add.image` does return the GameObject and you can chain setters. The issue is usually a stale reference: you called `this.add.image` without capturing it in a variable, then tried to call a method on `undefined` later.

**Fix:**
```js
// BAD — no reference kept
this.add.image(400, 300, 'logo').setOrigin(0.5);
// logo is gone from scope

// GOOD — keep the reference
const logo = this.add.image(400, 300, 'logo');
logo.setOrigin(0.5);
logo.setAngle(15);

// ALSO GOOD — chain when you don't need the reference later
this.add.image(400, 300, 'logo')
  .setOrigin(0.5)
  .setAngle(15)
  .setDepth(10);
```

---

### 8. Tint leaves the image pure black or white

**Symptom:** You set `setTint(0xff0000)` expecting a red overlay but get a completely red-saturated or wrongly colored result.

**Cause:** Tinting is multiplicative. If your source image is mostly white, tinting red gives bright red. If the source is mostly black, red tint produces near-black (because `0 × anything = 0`). This is expected behavior.

**Fix:** Tinting works best on light-colored or grayscale source images. For dark images, brighten the source or use a shader. To remove a tint: `object.clearTint()`.

---

## Terms Used

**Display list**
The ordered array of GameObjects that Phaser draws each frame, bottom-to-top. Adding an object with `this.add.*` appends it to the end of this list.

**Texture key**
A string identifier you choose in `preload()` when you load an asset. All subsequent references to that asset use this key, not the file URL.

**Texture manager**
Phaser's internal store of decoded image data, keyed by texture key. Populated during the preload phase.

**GameObjectFactory (`this.add`)**
The scene's factory object for creating GameObjects and immediately adding them to the display list. The entry point for almost everything you put on screen.

**GameObjectCreator (`this.make`)**
The scene's factory for creating GameObjects without automatically adding them to the display list. Useful for deferred or conditional display.

**Image**
A lightweight Phaser GameObject for displaying a single static texture. No animation support. Use when you don't need frame-by-frame changes.

**Sprite**
A Phaser GameObject that supports animation playback via the AnimationManager. Slightly heavier than Image. Covered in L04.

**Origin**
A fractional anchor point `(originX, originY)` on a GameObject, expressed as a fraction of its width and height. Determines the reference point for position, rotation, and scaling. Default is `(0, 0)` — top-left.

**Depth (z-index)**
A numeric property on each GameObject that overrides display-list order for rendering. Higher depth = drawn in front. Objects with equal depth fall back to list order.

**Transform**
The set of spatial properties on a GameObject: position (`x`, `y`), scale (`scaleX`, `scaleY`), rotation, and origin.

**Alpha**
A float from 0 to 1 controlling opacity. 0 is fully transparent; 1 is fully opaque.

**Tint**
A multiplicative color overlay applied to a texture at render time. Set with `setTint(0xRRGGBB)`.

**`setVisible(bool)`**
Hides or shows a GameObject without removing it from the display list or deactivating its physics body.

**`destroy()`**
Removes a GameObject from the display list, frees its memory, and disconnects it from all Phaser systems. The reference becomes invalid after this call.

---

## Going Deeper

**Practice variations before moving on:**

- Replace the static images with simple colored rectangles (`this.add.rectangle(x, y, width, height, color)`) so you don't need any asset files at all — it's the fastest way to experiment with origin and depth.
- Try `this.add.text(400, 300, 'Hello', { fontSize: '32px' })` — text is also a display-list object with the same transform properties.
- Explore `this.children.bringToTop(object)` and `this.children.sendToBack(object)` — list manipulation without touching depth values.
- Read about `setInteractive()` on an Image in the Phaser docs to see how display objects connect to input — that is L03.

**What comes next — L03: Input:**

You now know how to place and transform objects. The natural question is: how does the player move them? L03 connects human input — keyboard presses, pointer clicks, drag — to the objects you've learned to place. You will distinguish per-frame polling (is the key held right now?) from one-shot events (did the key just go down?), and you will make objects respond to pointer interaction. The display list you mastered here is the same one you will be pushing around with input events.
