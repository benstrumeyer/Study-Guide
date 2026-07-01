# The Canvas and the Two Functions That Run It
> **p5 is a loop, not a painting**: setup() fires once to build your stage; draw() fires ~60 times a second to repaint it.

**Tier:** Beginner  ·  **Lesson handle:** Ship a sketch where setup() makes an 800×600 canvas with a chosen background, and draw() redraws a single shape every frame; prove you understand the loop by making the background flicker vs. persist depending on where you call it.

---

## Intuition

Imagine you are a flip-book animator. You have a stack of blank pages. On the very first page you write your name and the title of the animation — that is your `setup()`. Then you draw a slightly different image on every subsequent page — that is your `draw()`. When you flip through the book, motion appears.

Now change the analogy slightly: instead of blank pages, each page already has the previous frame printed on it in light grey. If you trace your new drawing directly on top, old marks bleed through and you get a ghostly trail. But if you slap a coat of white paint over the whole page before you draw, every frame starts fresh and the animation looks clean.

That coat of white paint is `background()`.

This is the entire mental model of p5.js in three sentences:

1. `setup()` runs exactly once. Use it to initialize things.
2. `draw()` runs over and over, roughly 60 times per second. Use it to update and repaint.
3. `background()` inside `draw()` wipes the previous frame clean. Outside `draw()` it only wipes once — at the start — and every subsequent frame layers on top.

Everything else in p5 is detail built on top of that loop.

---

## What's actually happening

### The browser's rendering engine and JavaScript's event loop

When your sketch loads in a browser, p5.js registers a `requestAnimationFrame` callback. The browser fires this callback before each screen repaint — typically aiming for 60 frames per second on a 60 Hz display, though it will sync to whatever the display's refresh rate is. p5 calls your `draw()` function inside that callback. Your draw code runs, the browser composites the canvas pixels to the screen, and then the cycle repeats.

`setup()` is called once before the first `requestAnimationFrame` tick. It is the right place to do anything that should happen exactly once: sizing the canvas, loading assets, initializing data structures.

### The HTML5 Canvas element

`createCanvas(width, height)` creates an `<canvas>` DOM element and appends it to your page. It also sets up a 2D drawing context internally — a stateful graphics API that p5 wraps. Every drawing call (`ellipse`, `rect`, `line`, and so on) is a command to that context.

Critically, the canvas is a pixel buffer. It has no concept of "objects" or "layers" in memory. When you call `rect(100, 100, 50, 50)` you are simply setting certain pixel values. Those pixels stay set until something overwrites them. This is why `background()` is a clear operation: it writes a solid color over every single pixel in the buffer.

### Coordinate space

p5's canvas uses screen coordinates: the origin `(0, 0)` is the **top-left** corner. x increases to the right; y increases **downward**. This is the opposite of the Cartesian y-axis you probably learned in school, and it trips up every beginner at least once. An ellipse drawn at `(400, 300)` on an 800×600 canvas is dead center.

### The frame rate and `frameCount`

p5 exposes two useful globals tied to the loop:

- `frameRate()` — called with no argument, returns the current measured frame rate. Called with a number, sets a target (the browser may not honor it precisely).
- `frameCount` — an integer that increments by 1 every time `draw()` runs. Frame 0 is before `draw()` first runs; frame 1 is the first execution of `draw()`.

You will use `frameCount` constantly for animation: "move the circle 2 pixels per frame" becomes `x = frameCount * 2`.

### Why background() placement matters

The canvas pixel buffer persists between frames. If `draw()` runs without clearing the buffer first, each frame's drawing accumulates on top of the last. This is not always wrong — some effects deliberately exploit accumulation — but for most animations it produces unwanted smearing.

Placing `background()` at the very top of `draw()` is the standard idiom:

```javascript
function draw() {
  background(220);      // clear first
  ellipse(mouseX, mouseY, 50, 50);  // then draw
}
```

Placing `background()` only in `setup()` — or not at all — means the buffer is cleared once and then accumulates every frame. The circle traces every position it has ever been in, like a long-exposure photograph.

---

## The workflow (copy this)

Follow these steps every time you start a new p5 sketch. They apply whether you use the online editor or a local file.

**Option A — p5 Web Editor (fastest to start)**

1. Go to `editor.p5js.org` and sign in (or use it without an account for quick experiments).
2. The editor opens with a default sketch already containing `setup()` and `draw()`. You can edit it directly.
3. Press the Play button (triangle) to run. Press Stop (square) to halt.
4. The editor auto-reloads on save (`Ctrl+S` / `Cmd+S`). Get in the habit of saving constantly.

**Option B — Local file (for real projects)**

1. Create a folder for your project, e.g. `my-sketch/`.
2. Inside it, create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>My p5 Sketch</title>
  <script src="https://cdn.jsdelivr.net/npm/p5/lib/p5.min.js"></script>
</head>
<body>
  <script src="sketch.js"></script>
</body>
</html>
```

3. Create `sketch.js` next to `index.html`. All your p5 code goes here.
4. Open `index.html` in a browser. Because of browser security restrictions, you may need a local server for some features. A quick one: if you have Node, run `npx serve .` in the project folder, then open `localhost:3000` (or whichever port it reports). VS Code's "Live Server" extension also works perfectly.
5. Edit `sketch.js`, save, refresh the browser tab to see changes.

**Both options — the writing ritual**

1. Start every sketch by asking: "What should exist at the beginning?" — those things go in `setup()`.
2. Ask: "What should change or be drawn every frame?" — that logic goes in `draw()`.
3. Always call `background()` as the first line of `draw()` until you have a deliberate reason not to.
4. Run the sketch. Open the browser console (F12) and check for errors before asking why something looks wrong.

---

## Produce the artifact

Below is the complete lesson deliverable. Read it line by line, then type it yourself rather than copy-pasting — your hands will remember it better.

```javascript
// L01 artifact — The Canvas and the Two Functions That Run It

function setup() {
  // createCanvas(width, height) — sets the canvas size in pixels.
  // 800 wide, 600 tall. The canvas appears in the browser window.
  createCanvas(800, 600);

  // background() called here paints the canvas once at startup.
  // The number 40 is a greyscale value (0 = black, 255 = white).
  // This does NOT clear the canvas on future frames.
  background(40);
}

function draw() {
  // ---- EXPERIMENT 1: background INSIDE draw (default, recommended) ----
  // Uncomment the next line to clear the canvas each frame.
  // The circle will move cleanly with no trail.
  background(40);

  // A single blue-tinted ellipse in the center of the canvas.
  // ellipse(x, y, width, height)
  fill(100, 180, 255);  // RGB color — a sky blue
  noStroke();           // no outline
  ellipse(400, 300, 80, 80);

  // ---- EXPERIMENT 2: background OUTSIDE draw (trail mode) ----
  // Comment out the background(40) line above, then run again.
  // Any movement (try replacing 400 with mouseX) will leave a ghost trail.
}
```

**Extend the artifact — two experiments you must run:**

*Experiment 1 — Clean loop (background inside draw):*
Run the sketch as written. The circle sits motionless at center. Replace both `400` arguments with `mouseX` and `mouseY`:

```javascript
ellipse(mouseX, mouseY, 80, 80);
```

Move your mouse. The circle follows, leaving no trail. This is the standard clear-and-redraw loop.

*Experiment 2 — Trail mode (background outside draw):*
Comment out `background(40)` inside `draw()`. Add it only in `setup()` if it is not already there. Run again and move your mouse. Every frame paints a new circle without erasing the old one. You get a paint-brush effect. This is not wrong — it is a deliberate choice.

Before moving on, make sure you can answer this question without looking: "If I put background() in setup() and nowhere else, what happens on frame 50?" (Every circle drawn from frame 1 to frame 50 is still visible, permanently layered on the canvas.)

**The flicker variant — bonus experiment:**

Add this inside `draw()`, before your ellipse:

```javascript
// Alternate the background color every frame
if (frameCount % 2 === 0) {
  background(40);
} else {
  background(80);
}
```

The canvas background flickers between dark grey and slightly lighter grey at 30 times a second (every other frame). This proves that `background()` runs every frame and that `frameCount` increments each time `draw()` fires. At 60 fps the alternation is fast enough to look like a blend — turn on your browser's frame throttle (DevTools > Performance > CPU 4x slowdown) to see the flicker clearly.

---

## Pitfalls

### 1. "My sketch is blank / I see nothing"

**Cause:** The most common culprit is a JavaScript error that stops execution before your drawing calls. Open the browser console (F12 → Console tab). A red error message will be there.

**Fix:** Read the error. It almost always says exactly which line failed. Common first-timer errors: misspelling `function setup()`, calling `background` before `createCanvas`, or forgetting a closing parenthesis.

---

### 2. "My circle leaves a trail even though I called background()"

**Cause:** `background()` is inside `setup()`, not `draw()`.

**Fix:** Move `background()` to be the first statement inside `draw()`. Every frame must clear before it draws.

---

### 3. "The canvas appears but it is tiny / the wrong size"

**Cause:** `createCanvas()` was not called, or was called with wrong argument order. The default canvas is 100×100 pixels if `createCanvas` is skipped.

**Fix:** Make sure `createCanvas(width, height)` is the first thing in `setup()`. Width comes before height.

---

### 4. "My shape appears in the wrong place"

**Cause:** Forgetting that y increases downward. A shape at `(0, 0)` is at the top-left, not the bottom-left like a math graph.

**Fix:** Sketch the canvas mentally as a grid with (0,0) at the top-left corner. To center something on an 800×600 canvas, use x = 400 and y = 300.

---

### 5. "draw() seems to run before setup() finishes"

**Cause:** You put an asynchronous call (like `loadImage`) inside `setup()` and expected the result to be ready in `draw()` immediately.

**Fix:** This is an L08 topic (images and async loading), but the short answer is: use p5's `preload()` function for assets you need to be ready before the sketch starts. For now, keep `setup()` synchronous.

---

### 6. "I called noLoop() and now nothing animates"

**Cause:** `noLoop()` tells p5 to stop calling `draw()` after the current frame. This is intentional when you want a static sketch, but it also stops any time-based animation cold.

**Fix:** If you accidentally called `noLoop()`, remove it. If you called it intentionally but want to trigger a single redraw, call `redraw()` once. To restart continuous drawing, call `loop()`.

---

### 7. "The sketch runs fine in the p5 editor but breaks in my local file"

**Cause:** Usually a missing or wrong `<script>` tag path, or a browser security restriction when opening an HTML file directly (`file://` protocol) rather than through a server.

**Fix:** Double-check that your `index.html` script tag points to `p5.min.js` correctly. For local files, run a simple local server (see workflow section above) rather than double-clicking `index.html`.

---

## Terms used

**`setup()`**
A special function p5 calls exactly once when the sketch starts. Use it to initialize the canvas size, load assets, and set default drawing modes that should not change per frame.

**`draw()`**
A special function p5 calls repeatedly, targeting the display's refresh rate (commonly 60 fps). Every call to `draw()` is one "frame." All per-frame logic — updating state, drawing shapes — lives here.

**`createCanvas(width, height)`**
Creates the HTML5 canvas element and inserts it into the page. Call this first inside `setup()`. Returns a reference to the canvas object (you rarely need to store it at this stage).

**`background(value)` / `background(r, g, b)`**
Fills the entire canvas with a solid color, effectively erasing everything previously drawn. Called with one argument, it sets a greyscale value (0–255). Called with three arguments, it sets an RGB color.

**Canvas coordinate space**
The 2D grid on which p5 draws. The origin `(0, 0)` is the **top-left** corner. x increases to the right; y increases **downward**.

**`frameCount`**
A global integer variable p5 maintains. It starts at 0 and increments by 1 every time `draw()` executes. Useful for creating animations tied to time rather than user input.

**`frameRate()`**
Called with no argument: returns the current measured frames-per-second. Called with a number: requests that p5 target that frame rate. The browser makes a best effort; actual frame rates vary.

**`noLoop()`**
Tells p5 to stop calling `draw()`. The sketch freezes on the current frame. Useful for purely static output, performance testing, or pausing.

**`loop()`**
Resumes calling `draw()` after `noLoop()` was called.

**`redraw()`**
Triggers exactly one more call to `draw()` when looping is stopped. Useful for "draw on demand" sketches.

**Pixel buffer**
The underlying memory that stores the color of every pixel on the canvas. Drawing calls write to this buffer; `background()` overwrites it entirely; the browser reads it to display the canvas on screen.

**`requestAnimationFrame`**
The browser API p5 uses internally to schedule `draw()` calls. It syncs to the display refresh rate and pauses when the tab is hidden, saving CPU.

---

## Going deeper

You have internalized the core loop. The next natural question is: "What can I actually draw?" Lesson 2 covers p5's full primitive vocabulary — rectangles, ellipses, lines, arcs, triangles, and quads — along with the coordinate system in depth, color modes (RGB vs. HSB), and alpha transparency. You will learn to predict exactly which shape appears on top of which, and why, from draw order alone.

Before moving on, do one more experiment on your own: replace the static ellipse position with an expression involving `frameCount` — for example, `ellipse(frameCount % 800, 300, 80, 80)` — and watch the circle march across the screen and wrap around. That is your first real animation, and it sets up everything in Lesson 3.

**One-line bridge to Lesson 2:** Once you can create a canvas and loop, the next skill is filling that canvas with precisely placed, precisely colored shapes — which requires understanding p5's flipped coordinate space and its color system from the ground up.
