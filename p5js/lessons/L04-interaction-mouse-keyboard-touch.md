# Interaction: Mouse, Keyboard, and Touch
> **Listening to the human**: Make your sketch respond to the user by distinguishing continuous polling from discrete events, and turning raw input into persistent program state.

**Tier:** Novice  ·  **Lesson handle:** Build a small drawing tool: drag to paint a continuous line, press number keys to switch brush color, press a key to clear the canvas, and have it respond to touch on mobile.

---

## Intuition

Imagine you are drawing on paper with a marker. Two very different things can happen: you can drag the marker across the page continuously, leaving a trail wherever the tip touches — and you can also click the cap on and off, a discrete action that switches something on or off but does not leave a mark on its own.

p5.js exposes input in exactly these two ways, and conflating them is the most common beginner mistake.

**Continuous polling** is for anything that varies smoothly from frame to frame. Every time `draw()` fires, you simply read the current value of a system variable like `mouseX`. There is no event — you just look at the number whenever you need it. The mouse cursor's position is the canonical example. It exists whether the mouse is moving or not, and its value at any given frame is all you care about.

**Discrete events** are for things that happen once — a click, a key press, a finger lifting off the screen. p5 calls a specific function at the moment the event occurs, and never again until the next occurrence. You do not poll for these; you define a callback and p5 calls it for you. The canonical examples are `mousePressed()` and `keyPressed()`.

The mental model that makes all of this click: your sketch is a loop running 60 times per second. Each iteration of `draw()` is one frame. Continuous variables live in that loop — they are just data p5 keeps updated for you. Events are interrupts that fire once, outside the loop, and your job is to use them to update state variables that the loop then reads.

Once you grasp that distinction, the whole input system falls into place.

---

## What's Actually Happening

### The p5.js Input Model

When p5 runs in a browser, it registers native browser event listeners (for `mousemove`, `mousedown`, `mouseup`, `keydown`, `keyup`, `touchstart`, `touchmove`, `touchend`) on the canvas element. On every frame, it also updates a set of system variables that shadow the most recent event data. When an event fires, p5 calls the corresponding function you define — if you define one. If you do not define `mousePressed()`, nothing breaks; the event is silently ignored.

This design means you never interact with the DOM event system directly in ordinary p5 sketches. p5 is the adapter layer.

```mermaid
sequenceDiagram
    participant Browser
    participant p5
    participant Sketch as "Your Sketch"

    Browser->>p5: mousedown event
    p5->>Sketch: calls mousePressed()
    Sketch->>Sketch: isDrawing = true
    Note over p5,Sketch: draw() keeps running ~60x/sec, independent of events
    p5->>Sketch: calls draw()
    Sketch->>Sketch: reads isDrawing, mouseX, mouseY
    Sketch-->>Browser: paints stroke to canvas
```
*Discrete events update state once; the continuous draw() loop reads that state every frame.*

### System Variables (Continuous)

| Variable | What it holds |
|---|---|
| `mouseX` | Current horizontal position of the mouse, in canvas pixels |
| `mouseY` | Current vertical position of the mouse, in canvas pixels |
| `pmouseX` | Mouse X from the previous frame |
| `pmouseY` | Mouse Y from the previous frame |
| `mouseIsPressed` | Boolean: `true` while any mouse button is held down |
| `mouseButton` | Which button: `LEFT`, `RIGHT`, or `CENTER` |
| `keyIsPressed` | Boolean: `true` while any key is held down |
| `key` | The character of the most recently pressed key, as a string |
| `keyCode` | The numeric code of the most recently pressed key |

These are updated by p5 before each call to `draw()`. Reading them inside `draw()` gives you the current frame's value. Reading `pmouseX` gives you last frame's value — which is enormously useful for drawing lines between where the mouse was and where it is now, producing smooth strokes rather than scattered dots.

### Event Functions (Discrete)

p5 looks for these functions in your sketch and calls them when the corresponding event fires. You do not call them yourself.

| Function | When it fires |
|---|---|
| `mousePressed()` | Once, when a button goes down |
| `mouseReleased()` | Once, when a button comes up |
| `mouseDragged()` | On every mouse-move event while a button is held |
| `mouseMoved()` | On every mouse-move event while no button is held |
| `mouseClicked()` | Once, after a full press-and-release cycle |
| `keyPressed()` | Once, when a key goes down |
| `keyReleased()` | Once, when a key comes up |
| `keyTyped()` | Once, for printable characters (ignores modifiers) |
| `touchStarted()` | Once per finger, when it touches the screen |
| `touchMoved()` | Per finger, on every move while touching |
| `touchEnded()` | Once per finger, when it lifts |

### The `touches[]` Array

On mobile, `touches[]` is an array of objects, one per active finger. Each object has `.x`, `.y`, `.id`. On desktop it is empty. This lets you handle multi-touch if you want, or simply use `touches[0]` as the primary touch point. p5 also maps single-touch events onto `mouseX`/`mouseY` on most mobile browsers, so simple sketches often work on touch without any special-casing — but you cannot rely on that mapping for every browser and every gesture.

### Returning `false` from Event Functions

If you return `false` from a touch event function (`touchStarted`, `touchMoved`, `touchEnded`), p5 calls `event.preventDefault()` for you. This is important on mobile: it stops the browser from interpreting the touch as a scroll or zoom gesture, which would cause the page to move around while the user is trying to draw. Always return `false` from touch handlers when your sketch owns the full viewport.

### How `keyCode` Works

`keyCode` is an integer. For letter keys it matches the ASCII uppercase value of the letter (`A` = 65, `B` = 66, …). For special keys, p5 provides named constants: `ENTER`, `RETURN`, `TAB`, `ESCAPE`, `BACKSPACE`, `DELETE`, `SHIFT`, `CONTROL`, `ALT`, `OPTION`, `UP_ARROW`, `DOWN_ARROW`, `LEFT_ARROW`, `RIGHT_ARROW`. For number keys across the top of the keyboard, the codes are 49–57 for `1`–`9` and 48 for `0`. You can also compare against the string in `key` directly for letters and digits — `key === 'c'` — but `key` is case-sensitive and affected by Shift, so for special keys always use `keyCode`.

---

## The Workflow (Copy This)

This is the procedure for adding any new kind of input to a p5 sketch.

1. **Identify the input type.** Is it something that varies continuously frame to frame (mouse position, whether a key is currently held)? Or is it something that happens once (a click, a key press)?

2. **Choose the access pattern.**
   - Continuous: read a system variable inside `draw()`.
   - Discrete: define the corresponding event function.

3. **Decide what state the input should change.** Input almost never acts directly on the visuals. Instead it updates a state variable (`brushColor`, `isDrawing`, `canvasNeedsClearing`), and `draw()` reads that state and acts on it. This separation keeps your code predictable.

4. **Declare that state variable at the top of the sketch** (outside both `setup` and `draw`), with a sensible default value.

5. **Write the event function** to update the state variable. Keep it short. Do not put drawing code in event functions — let `draw()` do the drawing.

6. **Read the state variable inside `draw()`** to drive the visual output.

7. **Test the edge cases:** What happens if the mouse leaves the canvas? What if two keys are pressed at once? What happens on mobile?

---

## Produce the Artifact

You are going to build a small but complete drawing tool. It supports:

- Dragging to paint a continuous brush stroke
- Pressing `1`–`5` to switch brush color
- Pressing `c` to clear the canvas
- Touch support for mobile

Work through it section by section. Each block is complete and correct; read every comment.

### Skeleton — Paste and Run

```javascript
// ── state ───────────────────────────────────────────────────────────────────
// All mutable program state lives here, declared before setup/draw.

let brushColor;       // current paint color (a p5 color object)
let brushSize = 12;   // stroke weight in pixels
let isDrawing = false; // true while the mouse/finger is down

// A palette of five colors the user can switch between.
// We build it inside setup() so createColor() is available.
let palette = [];

// ── setup ───────────────────────────────────────────────────────────────────
function setup() {
  createCanvas(windowWidth, windowHeight);
  background(15); // near-black starting canvas

  // Build the palette. Index 0 = key '1', index 4 = key '5'.
  palette = [
    color(255, 80, 80),   // 1 — red
    color(80, 200, 255),  // 2 — sky blue
    color(80, 255, 140),  // 3 — mint green
    color(255, 210, 60),  // 4 — yellow
    color(200, 80, 255),  // 5 — violet
  ];

  brushColor = palette[0]; // start on red

  // Smooth, round strokes.
  strokeCap(ROUND);
  strokeJoin(ROUND);
}

// ── draw ────────────────────────────────────────────────────────────────────
function draw() {
  // We do NOT call background() here.
  // If we did, every frame would wipe the canvas and nothing would persist.
  // Instead, the canvas accumulates marks until the user presses 'c'.

  if (isDrawing) {
    stroke(brushColor);
    strokeWeight(brushSize);
    // Draw a line from where the mouse WAS to where it IS.
    // At high frame rates the gap is tiny, so the stroke looks smooth.
    line(pmouseX, pmouseY, mouseX, mouseY);
  }
}

// ── mouse events ────────────────────────────────────────────────────────────
function mousePressed() {
  isDrawing = true;

  // Paint a single dot at the click position so a tap without
  // dragging still leaves a visible mark.
  stroke(brushColor);
  strokeWeight(brushSize);
  point(mouseX, mouseY);
}

function mouseReleased() {
  isDrawing = false;
}

// mouseDragged() is an alternative to checking mouseIsPressed in draw().
// Here we are already handling drawing in draw() via isDrawing, so we
// do not need mouseDragged — but it is shown below commented out so you
// can see how it would look:
//
// function mouseDragged() {
//   stroke(brushColor);
//   strokeWeight(brushSize);
//   line(pmouseX, pmouseY, mouseX, mouseY);
// }

// ── keyboard events ─────────────────────────────────────────────────────────
function keyPressed() {
  // Number keys 1–5 switch brush color.
  // key is a string; '1' through '5' map to palette indices 0–4.
  if (key >= '1' && key <= '5') {
    let index = int(key) - 1; // '1' → 0, '2' → 1, …
    brushColor = palette[index];
  }

  // 'c' or 'C' clears the canvas.
  if (key === 'c' || key === 'C') {
    background(15);
  }

  // '[' and ']' shrink and grow the brush.
  if (key === '[') {
    brushSize = max(2, brushSize - 2);
  }
  if (key === ']') {
    brushSize = min(80, brushSize + 2);
  }
}

// ── touch events ────────────────────────────────────────────────────────────
function touchStarted() {
  isDrawing = true;

  // touches[0] is the primary finger.
  if (touches.length > 0) {
    stroke(brushColor);
    strokeWeight(brushSize);
    point(touches[0].x, touches[0].y);
  }

  // Prevent the browser from scrolling or zooming.
  return false;
}

function touchMoved() {
  if (touches.length > 0) {
    stroke(brushColor);
    strokeWeight(brushSize);
    // p5 maps touches[0] onto mouseX/mouseY on most platforms,
    // so pmouseX/pmouseY work correctly here too.
    line(pmouseX, pmouseY, touches[0].x, touches[0].y);
  }

  return false; // critical — prevent page scroll while drawing
}

function touchEnded() {
  isDrawing = false;
  return false;
}

// ── resize ───────────────────────────────────────────────────────────────────
function windowResized() {
  // Resizing the canvas clears its pixels — this is a browser limitation.
  // Save the image first, resize, then restore it.
  let img = get(); // capture the current canvas as a p5.Image
  resizeCanvas(windowWidth, windowHeight);
  background(15);
  image(img, 0, 0);
}
```

### What Each Section Does

**The palette array.** You build it inside `setup()` because `color()` needs p5 to be initialized first. Once built, it never changes — it is configuration data, not mutable state. `brushColor` is the mutable piece; it points at one element of the palette.

**No `background()` in `draw()`.** This is the key technique for accumulating marks. Every lesson up to this point has called `background()` at the top of `draw()` to wipe the slate. Here you deliberately omit it. The canvas becomes a persistent surface. The only way to wipe it is the explicit `background(15)` inside the `'c'` handler.

**`pmouseX` / `pmouseY` for smooth strokes.** If you draw a `point()` at `mouseX, mouseY` each frame, fast mouse movement leaves gaps between dots — the mouse moved farther in one frame than the dot size. Drawing a `line()` from the previous position to the current position fills those gaps automatically. This is the standard technique for brush strokes in p5.

**`isDrawing` flag.** Rather than checking `mouseIsPressed` directly inside `draw()`, this sketch stores the drawing state in a boolean. Either approach works, but the explicit flag makes the intent clearer and gives you a single place to change when you add more input sources (like touch). Notice how `mousePressed` and `touchStarted` both set `isDrawing = true`, and `mouseReleased` and `touchEnded` both set it `false`. The drawing code in `draw()` does not care which device triggered it — it just reads the flag.

**`key >= '1' && key <= '5'`** works because JavaScript string comparison is character-code-based, and the digit characters happen to be ordered correctly. `int(key)` converts the string `'1'` to the integer `1`, and subtracting 1 gives the array index.

**Touch: `return false`.** On a phone or tablet, a touch that is not intercepted becomes a scroll or zoom gesture. Returning `false` from `touchStarted`, `touchMoved`, and `touchEnded` tells p5 to call `preventDefault()`, which suppresses those default behaviors. Without this, the page lurches around every time the user tries to draw.

**`windowResized()`.** The `get()` function captures the entire canvas as a `p5.Image` object. After `resizeCanvas()`, the canvas pixels are reset (browsers erase canvas pixels on resize by design), so you call `image(img, 0, 0)` to restore the saved pixels. This is imperfect — if the window grew, the new area will be empty — but for most drawing tools it is the right trade-off.

### Extending the Sketch

Once the base is running, try these additions to deepen your understanding:

**HUD overlay:** Show the current color and brush size without letting the HUD bake into the drawing layer. The technique is to draw the HUD shapes and text after the drawing code, every frame. They will not persist because you never call `background()`, but text drawn fresh every frame over the same spot effectively "stays" there.

```javascript
// at the end of draw(), after the isDrawing block:
noStroke();
fill(brushColor);
circle(30, 30, brushSize);
fill(200);
textSize(14);
text(`size: ${brushSize}`, 50, 35);
```

Wait — this will leave ghosting because there is no background wipe. To solve it cleanly, draw the HUD to an offscreen buffer (covered in L08) or draw a small opaque rectangle behind it each frame:

```javascript
// cover the HUD area each frame before redrawing it
fill(15, 15, 15, 220); // near-black, slightly transparent
noStroke();
rect(0, 0, 140, 50);

// now draw the HUD on top
fill(brushColor);
circle(30, 30, brushSize);
fill(220);
textSize(14);
text(`size: ${nf(brushSize, 2)}`, 50, 35);
```

**Speed-sensitive opacity:** The faster the mouse moves, the lighter the stroke. This simulates a real brush lifting slightly as it accelerates.

```javascript
// inside draw(), replace the stroke() call:
let speed = dist(mouseX, mouseY, pmouseX, pmouseY);
let alpha = map(speed, 0, 30, 255, 60, true); // clamp
stroke(red(brushColor), green(brushColor), blue(brushColor), alpha);
```

`dist()` gives the Euclidean distance between the two points. `map()` remaps it from the speed range to the alpha range. The fifth argument `true` clamps the output so alpha never goes below 60.

**Right-click to erase:** The `mouseButton` system variable tells you which button is pressed.

```javascript
// inside draw(), before the existing isDrawing block:
if (isDrawing && mouseButton === RIGHT) {
  // erase by painting the background color
  stroke(15);
  strokeWeight(brushSize * 2);
  line(pmouseX, pmouseY, mouseX, mouseY);
} else if (isDrawing) {
  // normal drawing
  stroke(brushColor);
  strokeWeight(brushSize);
  line(pmouseX, pmouseY, mouseX, mouseY);
}
```

Note: right-click also triggers a browser context menu by default. Suppress it by adding to your HTML:
```html
<canvas oncontextmenu="return false;"></canvas>
```
Or in setup: `canvas.elt.addEventListener('contextmenu', e => e.preventDefault());`

---

## Pitfalls

### Pitfall 1: Drawing code inside event functions

```javascript
// WRONG — common beginner mistake
function mousePressed() {
  background(15);
  stroke(brushColor);
  circle(mouseX, mouseY, 40); // drawing in an event function
}
```

Event functions fire once per event, not once per frame. If you put drawing code there, you get one mark per click, not a smooth stroke. More importantly, you lose control of draw order — event functions fire asynchronously relative to `draw()`, so you can get visual glitches where event-triggered drawing happens out of sequence with frame-triggered drawing.

**Fix:** Event functions update state. `draw()` draws.

```javascript
function mousePressed() {
  isDrawing = true; // update state only
}

function draw() {
  if (isDrawing) {
    stroke(brushColor);
    line(pmouseX, pmouseY, mouseX, mouseY); // draw here
  }
}
```

### Pitfall 2: Calling `background()` in `draw()` when you want persistence

```javascript
function draw() {
  background(15); // WRONG — wipes everything every frame
  if (mouseIsPressed) {
    stroke(255);
    point(mouseX, mouseY);
  }
}
```

Every frame erases the previous frame's marks. You will see single isolated dots, not a continuous trail.

**Fix:** Move `background()` to `setup()` and only call it again when you explicitly want to clear (e.g., when the user presses `'c'`).

### Pitfall 3: Forgetting `return false` in touch handlers

Without `return false`, touching the canvas on a phone causes the page to scroll or pinch-zoom simultaneously with your sketch's response. The drawing will work, but the page will thrash around it.

**Fix:** Every touch event function that handles drawing should end with `return false`.

### Pitfall 4: Using `key` for special keys

```javascript
function keyPressed() {
  if (key === 'Enter') { // WRONG — key for Enter is ''  or browser-dependent
    doSomething();
  }
}
```

`key` for non-printable keys is unreliable across browsers. For special keys, always use `keyCode` with p5's named constants.

**Fix:**
```javascript
function keyPressed() {
  if (keyCode === ENTER) { // correct
    doSomething();
  }
  if (keyCode === ESCAPE) {
    clearCanvas();
  }
}
```

### Pitfall 5: `pmouseX`/`pmouseY` at stroke start

When the user first presses the mouse, `pmouseX` and `pmouseY` hold the position from the previous frame — which might be far away from the click point if the mouse moved quickly just before clicking. This causes a long spurious line from the previous hover position to the first painted point.

**Fix:** Inside `mousePressed()`, set your own "last position" variable to the current position, and use that instead of `pmouseX` in the drawing line. Alternatively, only draw the `line()` when the mouse has actually moved:

```javascript
let lastX, lastY;

function mousePressed() {
  isDrawing = true;
  lastX = mouseX;
  lastY = mouseY;
}

function draw() {
  if (isDrawing) {
    stroke(brushColor);
    strokeWeight(brushSize);
    line(lastX, lastY, mouseX, mouseY);
    lastX = mouseX;
    lastY = mouseY;
  }
}
```

This is strictly more correct than relying on `pmouseX`, at the cost of two extra variables.

### Pitfall 6: Canvas resize wipes pixels

You learned in L01 that `createCanvas()` initializes a blank canvas. What is less obvious is that `resizeCanvas()` also blanks the canvas — it is a browser-level constraint, not a p5 quirk. If you resize the window without saving and restoring the canvas content, the user's drawing disappears.

**Fix:** Use `get()` before `resizeCanvas()` and `image()` after, as shown in the `windowResized()` function in the main artifact.

### Pitfall 7: `mouseX`/`mouseY` on mobile

On most mobile browsers, p5 maps the first touch's position onto `mouseX`/`mouseY`. But this mapping is not guaranteed for every browser, every version, or every gesture type. For simple single-touch sketches it usually works. For anything you intend to ship as a polished mobile experience, use `touches[0].x` and `touches[0].y` directly, and test on a real device.

---

## Terms Used

**System variable** — A variable p5 maintains automatically and updates before each call to `draw()`. You read it; p5 writes it. Examples: `mouseX`, `mouseY`, `key`, `mouseIsPressed`.

**Event function** — A function p5 calls once when a specific event occurs. You define the function body; p5 calls it. Examples: `mousePressed()`, `keyPressed()`, `touchStarted()`.

**Continuous polling** — The pattern of reading a system variable on every frame to track something that changes smoothly over time. The opposite of waiting for a discrete event.

**Discrete event** — An input action that happens once at a specific moment, not continuously. A key press is discrete; holding a key down is continuous (tracked by `keyIsPressed`).

**`pmouseX` / `pmouseY`** — The position of the mouse at the previous frame, useful for drawing lines between consecutive positions to produce smooth strokes.

**`mouseIsPressed`** — Boolean system variable, `true` on any frame where a mouse button is held down. Useful for continuous polling inside `draw()`.

**`mouseButton`** — System variable holding which mouse button triggered the most recent event: `LEFT`, `RIGHT`, or `CENTER`.

**`key`** — String system variable holding the character of the most recently pressed key. Affected by Shift and locale; not reliable for non-printable keys.

**`keyCode`** — Integer system variable holding the numeric code of the most recently pressed key. Use p5's named constants (`ENTER`, `ESCAPE`, `UP_ARROW`, etc.) for special keys.

**`touches[]`** — Array of active touch points, one per finger. Each element has `.x`, `.y`, and `.id`. Empty on desktop.

**`return false` from touch handlers** — Causes p5 to call `event.preventDefault()`, suppressing default browser touch behaviors like scroll and pinch-zoom. Essential for touch-driven canvases.

**`get()`** — p5 function that captures the current canvas (or a region of it) as a `p5.Image` object. Used here to preserve drawing content across canvas resizes.

**`map(value, start1, stop1, start2, stop2)`** — Remaps a number from one range to another. The optional sixth argument `true` clamps the result to the output range.

**`dist(x1, y1, x2, y2)`** — Returns the Euclidean distance between two points. Used here to compute mouse speed from frame to frame.

---

## Going Deeper

### Where to go from here with interaction

**Drag handles.** The drawing tool always responds to the mouse wherever it is. More complex sketches need hit-testing — checking whether `mouseX, mouseY` is inside a particular shape before responding. The pattern is straightforward: in `mousePressed()`, check `if (dist(mouseX, mouseY, shape.x, shape.y) < shape.r)` and set a flag like `shape.isDragging = true`. In `draw()`, if `shape.isDragging`, update `shape.x = mouseX`. This pattern appears in almost every interactive sketch with selectable objects.

**Debouncing and rate limiting.** Some actions should not fire on every `keyPressed()` call. If the user holds down a key, `keyPressed()` fires repeatedly due to key-repeat. If that action is expensive (clearing the canvas, triggering a network call), you may want to check a cooldown timer. Store `let lastClearTime = 0` and in the handler: `if (millis() - lastClearTime > 500) { background(15); lastClearTime = millis(); }`.

**GUI libraries.** Once your sketch has more than a handful of controls, hand-rolled key bindings get unwieldy. Look at [p5.gui](https://github.com/bitcraftlab/p5.gui) or [QuickSettings](https://github.com/bit101/quicksettings) for drop-in slider/color-picker panels that wire directly into p5 variables. These free you to focus on the sketch rather than the control surface.

**DOM integration.** p5 has a DOM library (`p5.dom`, bundled by default) that lets you create HTML elements — buttons, sliders, input fields — that live alongside your canvas and trigger callbacks. The function is `createButton('Clear')` and you chain `.mousePressed(() => background(15))` onto it. This is the right approach when you want proper accessible controls rather than keyboard shortcuts.

**Gamepad input.** The [p5.gamepad](https://github.com/soggybag/p5.gamepad) addon wraps the browser Gamepad API for sketch control. Useful if your drawing tool doubles as a game or installation.

### Bridge to L05: Transforms and the Matrix Stack

The drawing tool you just built responds to input, but everything you draw is still placed in absolute canvas coordinates — you think in terms of pixels from the top-left corner. The next lesson removes that constraint entirely. Instead of computing where a rotated or orbiting shape should be, you move and rotate the coordinate system itself, then draw as if everything is at the origin. This is the foundation for all hierarchical motion — wheels that spin inside car bodies that drive along a road — and it begins with `translate()`, `rotate()`, and the `push()`/`pop()` stack that keeps transforms from leaking between shapes.
