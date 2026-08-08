# Images, Pixels, and Offscreen Buffers
> **Images are data**: read pixels directly from a photo and use them to drive generative output, composited through offscreen buffers.

**Tier:** Advanced  ·  **Lesson handle:** Build an image-reinterpreter: load a photo, read its pixels, and re-render it as a grid of shapes whose size/color samples the source pixels, compositing onto an offscreen `createGraphics()` buffer.

---

## Intuition

Think about how a pointillist painter like Seurat worked. He didn't copy the scene onto canvas stroke for stroke — he stood back, sampled the color of each region of his subject, and placed a dot of that color. Step close and you see dots. Step back and your eye fuses them into a coherent image. His brain was doing what we're going to make p5 do: treat the subject as a grid of color samples and re-express those samples as discrete marks.

That is the heart of this lesson. A photograph is not magic — it is a rectangular grid of numbers. Each cell holds four values: red, green, blue, and alpha. When you load an image in p5, you can crack it open and read any of those numbers directly. Once you have a color value, you can use it for anything: the fill of a circle, the length of a line, the brightness of a rectangle. The image stops being decoration and becomes a data source.

The second concept is the offscreen buffer. Imagine you are building a scene with multiple layers of acetate stacked on a lightbox. You paint each layer separately — background wash, mid-ground silhouettes, foreground detail — and only then stack them. `createGraphics()` gives you exactly that: a second canvas that lives in memory. You draw onto it independently, then stamp it onto the main canvas whenever you like. This lets you cache expensive operations (you only recompute a layer when its inputs change), composite with blend modes, and keep concerns cleanly separated.

---

## What's Actually Happening

### Loading images: `preload()` and `loadImage()`

p5 runs `setup()` almost immediately after the page loads. Network requests — like fetching an image file — are asynchronous. If you call `loadImage()` inside `setup()`, the image object often isn't ready by the time your first `draw()` fires, so you'd try to read pixels from something that hasn't arrived yet.

p5 solves this with a dedicated lifecycle hook: `preload()`. Any `loadImage()` (or `loadFont()`, `loadJSON()`, etc.) call placed inside `preload()` causes p5 to pause and wait until every asset has fully loaded before it calls `setup()`. No callbacks, no promises — p5 handles the synchronization for you.

```js
let photo;

function preload() {
  photo = loadImage('portrait.jpg');
}

function setup() {
  createCanvas(800, 600);
  // photo is guaranteed to be ready here
}
```

The returned object is a `p5.Image`. It knows its `width` and `height` in pixels, and it carries the raw pixel data once you call `loadPixels()` on it.

### Drawing an image: `image()`

The simplest thing you can do with a loaded image is display it:

```js
image(photo, x, y);              // top-left corner at (x, y), natural size
image(photo, x, y, w, h);        // scaled to w × h
image(photo, dx, dy, dw, dh,     // destination rect on canvas
            sx, sy, sw, sh);     // source rect inside the image
```

The nine-argument form is powerful: it lets you crop and zoom into any sub-region of the image without loading a second file.

### `tint()` and `blendMode()`

Before calling `image()`, call `tint(r, g, b, a)` to colorize the image or adjust its opacity. `tint(255, 255, 255, 128)` makes the image 50% transparent. `tint(255, 0, 0)` tints it red. Reset with `noTint()`.

`blendMode()` changes how pixels from a new draw call combine with what is already on the canvas. The default is `BLEND` (normal alpha compositing). Other modes — `ADD`, `MULTIPLY`, `SCREEN`, `OVERLAY`, `DIFFERENCE` — work exactly as they do in Photoshop. `blendMode(ADD)` makes overlapping bright areas blow out to white, useful for glow effects. Always reset with `blendMode(BLEND)` when you're done, because `blendMode` persists like `fill` does.

### Direct pixel access: `loadPixels()`, `pixels[]`, `updatePixels()`

This is the mechanism that lets you treat images as data. The `pixels` array is a flat, one-dimensional `Uint8ClampedArray` where every four consecutive entries represent one pixel: `[R, G, B, A, R, G, B, A, ...]`. For a 100×100 image, the array has 40 000 entries (100 × 100 × 4).

To find the pixel at column `x`, row `y` in an image (or the main canvas) of width `w`:

```
index = (y * w + x) * 4
R = pixels[index + 0]
G = pixels[index + 1]
B = pixels[index + 2]
A = pixels[index + 3]
```

**Crucially, you must call `loadPixels()` first.** This copies the pixel data from the GPU framebuffer into the JavaScript array. Without it, the array is stale or empty.

If you modify `pixels[]` and want to push the changes back to the canvas, call `updatePixels()` afterward.

Both the main canvas and any `p5.Image` object have their own `pixels` array and their own `loadPixels()` / `updatePixels()` methods. To read from an image (not the canvas), call `photo.loadPixels()` and then read from `photo.pixels[]`.

### `get()` and `set()`: the convenient wrappers

The raw index math is tedious. p5 provides two helpers:

```js
let c = photo.get(x, y);   // returns a [r, g, b, a] array for that pixel
photo.set(x, y, color);    // writes a color to that pixel (then call updatePixels)
```

`get()` is much slower than direct array access because it creates a new array object on every call. For a single pixel lookup it's fine. For a loop that visits every pixel of a 1080p image — that's over two million calls — use the index math instead. Reserve `get()` for one-off reads and debugging.

### Pixel density and `pixelDensity()`

On retina / HiDPI displays, the canvas's internal pixel count is higher than its CSS size. A 400×300 canvas on a 2× display actually has 800×600 pixels internally. p5 exposes this as `pixelDensity()`. If you're doing manual pixel math on the **main canvas** (not an image), you must account for it:

```js
let d = pixelDensity();
let index = ((y * d) * (width * d) + (x * d)) * 4;
```

To sidestep this entirely during development, call `pixelDensity(1)` in `setup()`. Your canvas will look slightly soft on retina screens, but your index math stays simple. For an image loaded from a file, density is always 1 — no adjustment needed.

### Sampling an image to drive drawing

Once you can read a pixel's color, the creative possibilities open up. The core pattern:

1. Divide the canvas into a grid.
2. For each cell, compute which image pixel sits at the corresponding location.
3. Read the color (and optionally the brightness) of that pixel.
4. Draw something — a circle, a rectangle, a character, a line — whose visual properties reflect that color.

Brightness is often the most useful scalar you can extract from a color sample. p5's `brightness()` function returns a value on the HSB scale (0–100) for a given color. You can use `red()`, `green()`, `blue()` to pull individual channels, or `alpha()` for transparency.

### `createGraphics()` offscreen buffers

`createGraphics(w, h)` returns a `p5.Graphics` object — essentially a second, invisible canvas. It supports almost every p5 drawing function: `fill()`, `ellipse()`, `rect()`, `text()`, `image()`, and even `loadPixels()`.

You draw onto it by prefixing calls with the buffer reference:

```js
let buf;

function setup() {
  createCanvas(800, 600);
  buf = createGraphics(800, 600);
  buf.background(0);
  buf.fill(255, 0, 0);
  buf.ellipse(100, 100, 50, 50);
}

function draw() {
  background(220);
  image(buf, 0, 0);   // stamp the buffer onto the main canvas
}
```

The buffer persists between frames — what you draw onto it accumulates until you explicitly clear it with `buf.background()` or `buf.clear()`. This is the caching superpower: if your generative rendering is expensive, draw it once onto a buffer and then just `image(buf, 0, 0)` every frame. The per-frame cost drops to a single texture blit.

Buffers also let you apply `tint()` and `blendMode()` to entire composed layers, not just individual images.

---

## The Workflow (copy this)

Follow these steps in order every time you build an image-driven generative sketch.

**Step 1 — Prepare a source image.**
Use a photo with strong contrast and recognizable color regions. Resize it to something modest (400–600px wide) before loading — you'll be visiting every pixel, and a 4K source image is brutal. Most image editors and online tools can resize in seconds. Name it something simple (`photo.jpg`) and drop it in your sketch folder (or the `assets/` subfolder if you use the p5 web editor).

**Step 2 — Load it in `preload()`.**
```js
let photo;
function preload() {
  photo = loadImage('photo.jpg');
}
```
Never put `loadImage` in `setup()` or `draw()`.

**Step 3 — Call `photo.loadPixels()` once in `setup()`.**
You only need to do this once if the source image doesn't change. After this call, `photo.pixels` is populated.
```js
function setup() {
  createCanvas(photo.width, photo.height);
  photo.loadPixels();
}
```
Matching the canvas to the photo's dimensions means your grid math is a clean 1:1.

**Step 4 — Decide on a cell size and build the grid.**
Pick a `cellSize` (start with 10). Loop over the image in steps of `cellSize`:
```js
for (let y = 0; y < photo.height; y += cellSize) {
  for (let x = 0; x < photo.width; x += cellSize) {
    // sample and draw here
  }
}
```

**Step 5 — Sample the pixel color at the cell's center.**
```js
let px = x + cellSize / 2;
let py = y + cellSize / 2;
let idx = (py * photo.width + px) * 4;
let r = photo.pixels[idx];
let g = photo.pixels[idx + 1];
let b = photo.pixels[idx + 2];
```
Use integer coordinates — the index must be a whole number, so call `floor()` on `px` and `py` if needed.

**Step 6 — Map color to a visual property.**
At minimum, use the sampled color as the fill:
```js
fill(r, g, b);
noStroke();
ellipse(x + cellSize / 2, y + cellSize / 2, cellSize, cellSize);
```
For something more interesting, map brightness to circle size:
```js
let c = color(r, g, b);
let bright = brightness(c);   // needs colorMode(HSB) or use (r+g+b)/3 / 2.55
let diameter = map(bright, 0, 100, 0, cellSize * 1.2);
```

**Step 7 — Create an offscreen buffer and draw into it.**
Move your grid loop into `setup()` (since the source image is static) and draw into a buffer rather than directly to the canvas:
```js
let buf;
function setup() {
  createCanvas(photo.width, photo.height);
  photo.loadPixels();
  buf = createGraphics(photo.width, photo.height);
  buf.noStroke();
  buf.background(0);
  for (let y = 0; y < photo.height; y += cellSize) {
    for (let x = 0; x < photo.width; x += cellSize) {
      // ... sample, then:
      buf.fill(r, g, b);
      buf.ellipse(px, py, diameter, diameter);
    }
  }
}
```

**Step 8 — Composite in `draw()`.**
```js
function draw() {
  background(0);
  image(buf, 0, 0);
}
```
Now you can layer additional live elements — mouse trails, overlays — on top of the cached buffer without recomputing it.

---

## Produce the Artifact

Here is the full image-reinterpreter sketch. Copy it, supply your own `photo.jpg`, and run it. Then experiment with the parameters marked `// TWEAK`.

```js
// ── Image Reinterpreter ──────────────────────────────────────────────
// Reads pixel colors from a source photo and re-renders them as a
// variable-size dot grid composited onto an offscreen buffer.
// ─────────────────────────────────────────────────────────────────────

let photo;
let buf;
const CELL = 10;   // TWEAK: grid cell size in pixels (try 4, 8, 20)

function preload() {
  photo = loadImage('photo.jpg');
}

function setup() {
  pixelDensity(1);  // keeps canvas pixel math simple
  createCanvas(photo.width, photo.height);
  colorMode(HSB, 360, 100, 100, 255);  // lets us use brightness() easily

  photo.loadPixels();

  buf = createGraphics(photo.width, photo.height);
  buf.colorMode(HSB, 360, 100, 100, 255);
  buf.noStroke();
  buf.background(0);

  renderToBuffer();
}

function renderToBuffer() {
  for (let y = 0; y < photo.height; y += CELL) {
    for (let x = 0; x < photo.width; x += CELL) {
      // Sample the pixel at the center of this cell
      let px = floor(x + CELL / 2);
      let py = floor(y + CELL / 2);
      // Clamp to image bounds
      px = constrain(px, 0, photo.width  - 1);
      py = constrain(py, 0, photo.height - 1);

      let idx = (py * photo.width + px) * 4;
      let r   = photo.pixels[idx];
      let g   = photo.pixels[idx + 1];
      let b   = photo.pixels[idx + 2];

      // Map perceived brightness to dot diameter
      // (r+g+b)/3 gives 0–255 luminance; remap to 0–CELL
      let lum     = (r + g + b) / 3;
      let diameter = map(lum, 0, 255, 1, CELL * 1.4);  // TWEAK multiplier

      // Draw a circle in the source color, sized by brightness
      buf.fill(r, g, b);
      buf.ellipse(px, py, diameter, diameter);
    }
  }
}

function draw() {
  background(0);
  image(buf, 0, 0);

  // Live layer: invert the area under the mouse
  // (demonstrates drawing on top of the cached buffer)
  let radius = 60;  // TWEAK
  blendMode(DIFFERENCE);
  fill(255, 0, 100, 200);
  noStroke();
  ellipse(mouseX, mouseY, radius * 2, radius * 2);
  blendMode(BLEND);
}

// Press any key to regenerate with a random cell size (shows flexibility)
function keyPressed() {
  let newCell = floor(random(4, 24));
  buf.clear();
  buf.background(0);
  // We'd need to call renderToBuffer() with the new cell size;
  // for a full implementation, move CELL into a variable and reassign here.
}
```

### Variant A — ASCII art reinterpreter

Instead of circles, map brightness to a character. Use a string of characters ordered from dense to sparse:

```js
const CHARS = '@#S%?*+;:,. ';

function renderASCII(buf, photo, cellSize) {
  buf.textSize(cellSize);
  buf.textAlign(CENTER, CENTER);
  for (let y = 0; y < photo.height; y += cellSize) {
    for (let x = 0; x < photo.width; x += cellSize) {
      let px  = constrain(floor(x + cellSize / 2), 0, photo.width  - 1);
      let py  = constrain(floor(y + cellSize / 2), 0, photo.height - 1);
      let idx = (py * photo.width + px) * 4;
      let lum = (photo.pixels[idx] + photo.pixels[idx+1] + photo.pixels[idx+2]) / 3;
      // Pick character: dark pixels get dense chars, bright get sparse
      let charIdx = floor(map(lum, 0, 255, 0, CHARS.length - 1));
      buf.fill(photo.pixels[idx], photo.pixels[idx+1], photo.pixels[idx+2]);
      buf.text(CHARS[charIdx], x + cellSize / 2, y + cellSize / 2);
    }
  }
}
```

### Variant B — Mosaic (square tiles)

Replace the `ellipse` call with `rect` and remove the brightness-to-size mapping. Each cell becomes a solid colored square — the classic photomosaic effect:

```js
buf.fill(r, g, b);
buf.noStroke();
buf.rect(x, y, CELL, CELL);
```

### Variant C — Two-buffer compositing

Create two buffers: one for the dot grid (rendered once), one for an animated noise layer (updated each frame). Composite them with `blendMode(MULTIPLY)`:

```js
function draw() {
  // Redraw the noise buffer each frame
  noiseBuf.clear();
  noiseBuf.loadPixels();
  for (let i = 0; i < noiseBuf.pixels.length; i += 4) {
    let x = (i / 4) % width;
    let y = floor((i / 4) / width);
    let n = noise(x * 0.01, y * 0.01, frameCount * 0.005);
    let v = floor(map(n, 0, 1, 0, 255));
    noiseBuf.pixels[i]     = v;
    noiseBuf.pixels[i + 1] = v;
    noiseBuf.pixels[i + 2] = v;
    noiseBuf.pixels[i + 3] = 255;
  }
  noiseBuf.updatePixels();

  background(0);
  image(dotBuf, 0, 0);              // cached dot grid
  blendMode(MULTIPLY);
  image(noiseBuf, 0, 0);           // animated noise multiplied on top
  blendMode(BLEND);
}
```

---

## Pitfalls

**Pitfall 1 — Loading the image in `setup()` instead of `preload()`**

Symptom: the canvas is blank, or you get a console error like "Cannot read properties of undefined (reading 'width')".

Fix: move every `loadImage()` call into `preload()`. There is no exception to this rule.

---

**Pitfall 2 — Forgetting `loadPixels()` before reading `pixels[]`**

Symptom: every value in `pixels[]` is `0`. The image displays fine but your generative output is solid black.

Fix: call `photo.loadPixels()` (on the image object) before the loop that reads `photo.pixels`. If you're reading the main canvas, call the global `loadPixels()` instead. Remember: `photo.loadPixels()` and the global `loadPixels()` are different — they populate different arrays.

---

**Pitfall 3 — Off-by-one pixel index crashes or wrong colors**

Symptom: colors are consistently wrong — everything is shifted one pixel, or you see color bleeding between rows.

Fix: verify your index formula. The correct formula is `(y * imageWidth + x) * 4`, where `imageWidth` is specifically `photo.width`, not `width` (the canvas width). If the image is a different size from the canvas, these differ and using the wrong one corrupts every row.

---

**Pitfall 4 — Reading out-of-bounds coordinates**

Symptom: occasional garbled colors, especially at the right and bottom edges of the output.

Fix: always `constrain()` your sample coordinates before computing the index:
```js
let px = constrain(floor(x + CELL / 2), 0, photo.width  - 1);
let py = constrain(floor(y + CELL / 2), 0, photo.height - 1);
```
Without this, a cell whose center lands one pixel outside the image boundary produces an out-of-bounds index.

---

**Pitfall 5 — Using `get()` in a per-pixel loop (severe performance)**

Symptom: the sketch takes 10–30 seconds to render even a modest 600×400 image.

Fix: replace `get(x, y)` with direct index math into `pixels[]`. `get()` allocates a new JavaScript array for every call and is many times slower than array indexing. Direct index math costs essentially nothing per call.

---

**Pitfall 6 — `colorMode()` mismatch between main canvas and buffer**

Symptom: colors look correct on the buffer but wrong when stamped on the main canvas, or `brightness()` returns unexpected values.

Fix: set `colorMode()` consistently. If you set `colorMode(HSB, ...)` on the main canvas, set it on the buffer too (`buf.colorMode(HSB, ...)`). The buffer has its own color mode state, independent of the main canvas. If you're only using `brightness()` for arithmetic (not for calling `buf.fill()`), you can use `colorMode(HSB)` on the main canvas for the brightness calculation while keeping the buffer in RGB — just be deliberate about which context you're operating in.

---

**Pitfall 7 — Drawing into the buffer inside `draw()` without clearing it**

Symptom: the generative output accumulates correctly once, then doubles or blurs on the next frame because you're drawing the grid again on top of itself.

Fix: if the source image is static, call `renderToBuffer()` only once in `setup()` and never again. If you need to regenerate it (e.g., the user changes the cell size), call `buf.background(0)` or `buf.clear()` first to wipe the buffer before redrawing.

---

**Pitfall 8 — Retina display pixel count mismatch on the main canvas**

Symptom: pixel reads from the main canvas are off by a factor of 2 in both axes.

Fix: call `pixelDensity(1)` in `setup()` before any pixel reading. Alternatively, use `let d = pixelDensity()` and scale all your index coordinates by `d`. This issue only affects the main canvas — image files always have a pixel density of 1.

---

**Pitfall 9 — `blendMode()` left in a non-default state**

Symptom: everything drawn after your compositing step looks wrong — washed out, inverted, or missing entirely.

Fix: always reset `blendMode(BLEND)` after any non-default blend mode, just as you'd call `noTint()` after `tint()`. Treat blend mode like a global switch you are responsible for restoring.

---

**Pitfall 10 — CORS errors when loading images from another domain**

Symptom: the browser console shows "Tainted canvases may not be exported" or "Cross-Origin Request Blocked", and `loadPixels()` throws.

Fix: host the image on the same server as your sketch, or use a server that sends the correct CORS headers (`Access-Control-Allow-Origin: *`). The p5 web editor's Assets panel handles this automatically. Local file:// access also triggers CORS on some browsers — run a local server (VS Code Live Server, Python's `http.server`, etc.) instead of opening the HTML file directly.

---

## Terms Used

**`preload()`** — A p5 lifecycle function that runs before `setup()`. Any asset-loading functions placed here (like `loadImage()`) cause p5 to wait until all assets are ready before proceeding. The only correct place to call `loadImage()`.

**`loadImage(path)`** — Fetches an image file and returns a `p5.Image` object. Must be called inside `preload()`.

**`p5.Image`** — The object type returned by `loadImage()`. Has `.width`, `.height`, `.pixels[]`, `.loadPixels()`, `.updatePixels()`, `.get()`, `.set()`, and other methods for reading and modifying image data.

**`image(img, x, y, [w, h])`** — Draws a `p5.Image` (or `p5.Graphics`) onto the canvas at the specified position, optionally scaled.

**`tint(r, g, b, [a])`** — Applies a color tint (and/or opacity) to all subsequent `image()` calls. Reset with `noTint()`.

**`blendMode(mode)`** — Sets how new drawing operations combine with existing pixels. Modes include `BLEND` (default), `ADD`, `MULTIPLY`, `SCREEN`, `OVERLAY`, `DIFFERENCE`, and others. Persists until changed.

**`loadPixels()`** — Copies pixel data from the GPU into the JavaScript `pixels[]` array. Must be called before reading or writing `pixels[]`. Exists as both a global function (for the main canvas) and as a method on `p5.Image` and `p5.Graphics` objects.

**`pixels[]`** — A flat `Uint8ClampedArray` where every four entries represent one pixel as `[R, G, B, A]`, each 0–255. The pixel at column `x`, row `y` in an image of width `w` starts at index `(y * w + x) * 4`.

**`updatePixels()`** — Pushes modified `pixels[]` data back to the GPU. Must be called after writing to `pixels[]` to make changes visible.

**`get(x, y)`** — Returns the color of the pixel at `(x, y)` as a `[r, g, b, a]` array. Convenient but slow — avoid in tight loops.

**`set(x, y, color)`** — Writes a color to the pixel at `(x, y)`. Requires `updatePixels()` afterward. Also slow — prefer direct index math for bulk operations.

**`pixelDensity()`** — Returns (or sets) the ratio of physical pixels to CSS pixels. Retina displays have a density of 2 or higher, which inflates the internal `pixels[]` array. Call `pixelDensity(1)` in `setup()` to normalize this for pixel math on the main canvas.

**`brightness(color)`** — Returns the HSB brightness of a color as a value in the current brightness range. Requires either `colorMode(HSB, ...)` or passing a color object created under HSB mode. Useful for extracting a single luminance scalar from a sampled pixel.

**`createGraphics(w, h)`** — Creates an offscreen `p5.Graphics` buffer of the given dimensions. Supports nearly all p5 drawing functions as methods. The buffer persists between frames and accumulates drawing unless explicitly cleared.

**`p5.Graphics`** — The object returned by `createGraphics()`. Has its own color mode, transform stack, and pixel array. Draw onto it by prefixing calls with the object reference (e.g., `buf.ellipse(...)`). Stamp it onto the main canvas with `image(buf, x, y)`.

**RGBA layout** — The pixel data format used by HTML canvas and p5: four bytes per pixel in Red, Green, Blue, Alpha order, each ranging from 0 (none) to 255 (full). The alpha channel controls opacity.

**Pixel sampling** — Reading the color value of an image pixel at a specific coordinate, typically to use that color as input for drawing something else. The core operation in image-driven generative art.

**Compositing** — Combining multiple layers of imagery using alpha transparency and blend modes to produce a final visual result.

---

## Going Deeper

**Explore further in the p5 docs.** The `p5.Image` reference covers `resize()`, `mask()`, `filter()` (built-in pixel effects like `BLUR`, `THRESHOLD`, `GRAY`), and `save()`. The `p5.Graphics` reference covers `remove()` (cleans up GPU memory when you're done with a buffer). Check the current docs for the most up-to-date method signatures — the API has evolved across versions.

```js
photo.filter(BLUR, 4);        // blur radius 4, applied in place
photo.filter(THRESHOLD, 0.5); // 1-bit black/white at midpoint brightness
```

**Push the pixel loop harder.** Try rendering to the main canvas's `pixels[]` array directly using `loadPixels()` and `updatePixels()` instead of drawing shapes. This is the fastest path to full per-pixel effects like custom blur kernels, edge detection, or reaction-diffusion simulations.

**Study blend modes systematically.** Spend time with each mode using simple colored rectangles before applying them to complex imagery. `MULTIPLY` darkens (useful for shadows), `SCREEN` lightens (useful for glow), `OVERLAY` does both depending on base brightness. Understanding them opens up the full Photoshop-style layering toolkit inside p5.

**Introduce animation into the grid.** The static grid you built here becomes dynamic if you call `renderToBuffer()` each frame with slowly evolving parameters — a `cellSize` that oscillates with `sin(frameCount * 0.01)`, or a color offset that drifts through the noise field from L07. The offscreen buffer makes this cheap to redraw.

**Try image filtering via `pixels[]`.** Implement a 3×3 convolution kernel (Sobel edge detection, sharpen, emboss) manually. This is the gateway to understanding how GPUs and shader programs work — and why they're so much faster than JavaScript pixel loops.

**Next rung — L09: Generative Systems, Sound, Video, and Export.** Now that you can drive output from static image data, the next step is wiring in live media. L09 introduces `p5.sound` for amplitude and FFT analysis, `createCapture()` for webcam input, and frame-export strategies for producing reproducible, saveable work — closing the loop from generative sketch to finished artifact.
