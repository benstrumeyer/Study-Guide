# Coordinates, Shapes, and Color
> **Paint with intention**: Place and style every primitive precisely — know exactly where it lands and why it appears in front of or behind everything else.

**Tier:** Beginner  ·  **Lesson handle:** Compose a static scene (a house, a face, or a flag) from at least six primitives with deliberate fill, stroke, and alpha, placing every shape by hand-computed coordinates — no randomness yet.

---

## Intuition

Imagine you're painting on a large sheet of graph paper pinned to a wall. The top-left corner of the paper is where you start counting. Moving right increases your column number; moving down increases your row number. That's p5's coordinate system in a nutshell — and the "down increases" part is the one that trips nearly everyone up on their first day.

In the math you learned in school, y grows upward. On a computer screen it grows downward. This is not a mistake or a quirk of p5 — every 2D graphics system you'll ever encounter (browser DOM, Canvas API, SVG, game engines, video) uses this convention because cathode-ray tubes swept electrons top-to-bottom and the convention stuck. Internalize it now: **origin is top-left, y grows down.**

The second mental model to lock in is the **painter's algorithm**: p5 draws your shapes in the exact order you call them, and later shapes paint over earlier shapes. There is no z-index, no layering panel, no "bring to front" button. You control depth entirely through the order of your code. If you want a door in front of a house wall, draw the wall first, then the door. This is both a constraint and a superpower — your program's visual structure is perfectly legible from top to bottom in your draw() call.

Color, fill, and stroke work like the painter's tape and paint you apply before making each brush stroke. You set a color state, then draw; the shape picks up whatever color state is currently active. This matters: if you set `fill(255, 0, 0)` and then draw ten shapes without changing the fill, all ten are red. State persists until you change it.

---

## What's Actually Happening

### The coordinate system

A p5 canvas is a grid of pixels. When you call `createCanvas(400, 300)`, you create a 400-pixel-wide by 300-pixel-tall grid. Pixel addresses are zero-indexed:

- Top-left corner: `(0, 0)`
- Top-right corner: `(399, 0)`
- Bottom-left corner: `(0, 299)`
- Bottom-right corner: `(399, 299)`
- Center: `(200, 150)`

When you call `rect(50, 80, 100, 60)`, p5 interprets this as: "draw a rectangle whose top-left corner is at x=50, y=80, with a width of 100 pixels and a height of 60 pixels." The top-left corner of the rectangle is your anchor point — not its center, by default.

For `ellipse(200, 150, 80, 50)`, the anchor is the center of the ellipse: x=200, y=150, width=80, height=50. This asymmetry between `rect` (corner-anchored) and `ellipse` (center-anchored) is one of the most common sources of confusion, and it's why p5 gives you `rectMode()` and `ellipseMode()` — described below.

### Primitive shapes

p5 ships with these core drawing functions:

| Function | Parameters | Anchor |
|---|---|---|
| `point(x, y)` | position | the point itself |
| `line(x1, y1, x2, y2)` | two endpoints | n/a |
| `rect(x, y, w, h)` | position + size | top-left corner |
| `rect(x, y, w, h, r)` | + corner radius | top-left corner |
| `ellipse(x, y, w, h)` | position + size | center |
| `circle(x, y, d)` | position + diameter | center |
| `triangle(x1,y1, x2,y2, x3,y3)` | three vertices | n/a |
| `quad(x1,y1, x2,y2, x3,y3, x4,y4)` | four vertices | n/a |
| `arc(x, y, w, h, start, stop)` | position + size + angles | center |

`arc()` draws a portion of an ellipse. The angles are in radians (or degrees if you call `angleMode(DEGREES)` first). The arc sweeps from `start` to `stop` clockwise. An optional seventh argument controls whether it's drawn as an open arc, a chord, or a filled pie slice: `arc(x, y, w, h, 0, PI, CHORD)`.

### rectMode and ellipseMode

By default, `rect()` anchors at the top-left corner and `ellipse()` anchors at the center. You can change either with a mode function:

```js
rectMode(CENTER);   // rect(x,y,w,h) now centers the rect at (x,y)
rectMode(CORNERS);  // rect(x1,y1,x2,y2) takes two opposite corners
rectMode(CORNER);   // back to default (top-left)

ellipseMode(CORNER);   // ellipse(x,y,w,h) now anchors top-left
ellipseMode(CORNERS);  // ellipse(x1,y1,x2,y2) takes bounding box corners
ellipseMode(CENTER);   // back to default (center)
```

Modes are sticky state — they remain in effect until you change them. A common pattern is to switch mode, draw the shape, then switch back so you don't accidentally leave everything in an unexpected mode.

### Fill and stroke

Every shape in p5 is drawn with two independently controlled visual attributes:

- **Fill**: the interior color of the shape
- **Stroke**: the outline (border) color of the shape

You set them with:

```js
fill(r, g, b);         // RGB, each 0–255
fill(r, g, b, a);      // RGB + alpha, 0–255
fill(gray);            // single value = grayscale
fill(gray, a);         // grayscale + alpha
fill('#ff5500');        // hex string
fill('hsl(120, 100%, 50%)'); // CSS color string

stroke(r, g, b);       // same overloads as fill
strokeWeight(4);       // line thickness in pixels

noFill();              // draw outline only — interior is transparent
noStroke();            // draw solid shape with no border
```

Alpha (the fourth argument, 0–255) controls transparency. `fill(255, 0, 0, 128)` is a half-transparent red. Alpha stacks with the painter's algorithm — a semi-transparent shape painted over another shape lets the lower shape bleed through, exactly like watercolor washes.

### Color model

p5 defaults to RGB mode, where each channel runs 0–255:
- `(0, 0, 0)` — black
- `(255, 255, 255)` — white
- `(255, 0, 0)` — pure red
- `(0, 0, 255)` — pure blue
- `(128, 128, 128)` — mid-gray

You can also use `colorMode(HSB, 360, 100, 100)` to switch to hue-saturation-brightness, which is often more intuitive for choosing "a warm orange" vs. calculating the exact RGB values. But RGB is the lingua franca — stick with it until you have a specific reason to switch.

### The painter's algorithm in detail

Every call to a drawing function in p5 issues pixel-write commands to the canvas in that exact moment. There is no scene graph, no deferred rendering, no implicit sorting. Whatever you draw first is on the bottom; whatever you draw last is on top. If you draw a white circle after a red rectangle and the circle overlaps the rectangle, you will see white over red — the rectangle is not "in front of" the circle, it is simply painted first.

This means you must mentally visualize your scene from back to front before you write a single line of drawing code. Start with the background, then large background shapes, then medium shapes, then foreground details.

---

## The Workflow (copy this)

This is the procedure for building any static composed scene. Follow it in order every time.

**1. Sketch on paper first.**
Draw a rough thumbnail of your scene. Mark approximate x, y coordinates for the anchor point of each shape. Knowing your canvas size (say 400×400), you can estimate: center is (200, 200), halfway up is y=100, the right quarter starts at x=300, and so on. This step saves enormous debugging time.

**2. List your shapes back-to-front.**
Write them in a simple list: sky, ground, house wall, roof, door, window, sun. The order in your list is the order in your code. Anything that should appear "behind" other things goes at the top.

**3. Open a fresh sketch (setup + draw).**
```js
function setup() {
  createCanvas(400, 400);
  noLoop(); // static scene — stop draw() from looping
}

function draw() {
  background(220);
  // shapes go here
}
```

`noLoop()` in setup() tells p5 to run draw() exactly once and stop. For a static scene this is correct behavior and also makes debugging easier because nothing is animating while you work.

**4. Place one shape at a time, verify, then add the next.**
Don't code the entire scene blind. Add the sky rect, run it, confirm it lands where you expect. Add the ground, run it. Doing this incrementally catches coordinate errors immediately rather than leaving you guessing which of twelve shapes is wrong.

**5. Set fill and stroke before each shape.**
Make it a habit: every shape you draw is preceded by its fill/stroke state. Even if the fill didn't change from the last shape, explicit color calls make the code readable.

```js
fill(135, 206, 235); // sky blue
noStroke();
rect(0, 0, 400, 250);
```

**6. Check layering.**
Run the sketch. If a shape is invisible, it's either off-canvas or painted over by a later shape. Move it to after the thing covering it, or check your coordinates.

**7. Refine coordinates by arithmetic, not trial-and-error.**
If your canvas is 400 wide and you want a centered door that is 40px wide, its left edge is `(400 - 40) / 2 = 180`. Write the math as a comment or inline expression — `rect(400/2 - 20, ...)` — so the intent is readable.

---

## Produce the Artifact

Build this exact scene: a simple house with a sky, ground, house body, roof (triangle), door, window, and a sun with a transparent glow ring. That is seven distinct primitives across multiple layers. Here is a fully worked example you should type by hand (not copy-paste) so the coordinates sink in:

```js
function setup() {
  createCanvas(400, 400);
  noLoop();
}

function draw() {
  // --- Layer 1: Sky ---
  fill(135, 206, 235);   // light sky blue
  noStroke();
  rect(0, 0, 400, 300);

  // --- Layer 2: Ground ---
  fill(80, 140, 60);     // grass green
  noStroke();
  rect(0, 300, 400, 100);

  // --- Layer 3: House body ---
  fill(230, 200, 160);   // warm sandstone
  stroke(80, 60, 40);    // dark brown outline
  strokeWeight(2);
  rect(120, 180, 160, 130);

  // --- Layer 4: Roof (triangle) ---
  fill(180, 60, 40);     // brick red
  stroke(80, 30, 20);
  strokeWeight(2);
  triangle(100, 185, 200, 100, 300, 185);

  // --- Layer 5: Door ---
  fill(100, 60, 30);     // dark wood
  stroke(60, 30, 10);
  strokeWeight(1);
  rect(180, 255, 40, 55);

  // --- Layer 6: Window ---
  fill(180, 220, 255);   // glass blue
  stroke(80, 60, 40);
  strokeWeight(2);
  rect(145, 210, 45, 40);

  // Window pane dividers
  stroke(80, 60, 40);
  strokeWeight(1);
  line(167, 210, 167, 250);  // vertical divider
  line(145, 230, 190, 230);  // horizontal divider

  // --- Layer 7: Sun (solid disc + transparent glow) ---
  // Glow ring: semi-transparent, drawn first so disc covers its center
  fill(255, 220, 50, 80);    // yellow, 80/255 alpha
  noStroke();
  ellipse(60, 60, 90, 90);

  // Solid sun disc on top
  fill(255, 215, 0);
  noStroke();
  ellipse(60, 60, 60, 60);
}
```

Run this and you should see:
- A blue sky occupying the top three-quarters of the canvas
- A green ground strip at the bottom
- A sandstone rectangle for the house body
- A red triangle roof sitting above it
- A brown door centered at the bottom of the house
- A blue window with cross dividers on the left of the house
- A golden sun with a faint yellow glow ring in the top-left sky

**Now make it yours.** After the scene runs correctly, make three deliberate changes:

1. Move the sun to a different position by changing its `ellipse()` x and y. Notice you must also move the glow ring — they are two separate shapes that happen to share coordinates.
2. Change the roof color to something unexpected. Confirm only the roof changes.
3. Add an eighth primitive — a chimney (`rect`) or a path (two `line` calls) — and think about where in your code it belongs so it layers correctly.

---

## Pitfalls

### Pitfall 1: Forgetting that y grows down

**Symptom:** You set `y = 50` expecting something near the bottom of a 400px canvas, but it appears near the top.

**Fix:** Internalize the axis once and for all. Draw a quick mental diagram: (0,0) top-left, (0,400) bottom-left. When you want something 50 pixels from the bottom of a 400px canvas, the y coordinate is `400 - 50 = 350`, not `50`.

---

### Pitfall 2: rect() and ellipse() have different anchor conventions

**Symptom:** You try to center a rectangle at (200, 200) with `rect(200, 200, 80, 60)` and it appears with its top-left at center instead of centered.

**Fix:** Either switch to `rectMode(CENTER)` before that rect call (and switch back after), or compute the corner manually: `rect(200 - 40, 200 - 30, 80, 60)`. For ellipse, the default IS center-anchored, so `ellipse(200, 200, 80, 60)` is already centered.

---

### Pitfall 3: Color state bleeds between shapes

**Symptom:** A shape you expected to be red appears in the color of a previously drawn shape.

**Fix:** p5 tracks fill and stroke as global state. Always set fill/stroke before each shape — or at least before each group of shapes that share a color. Never assume the state is what you want without setting it.

---

### Pitfall 4: noFill() / noStroke() forgotten after use

**Symptom:** A shape you want to have a fill appears as an outline only, or vice versa, because an earlier `noFill()` or `noStroke()` call is still active.

**Fix:** Treat `noFill()` and `noStroke()` as temporary states. After the shape that needs them, restore: call `fill(...)` or `stroke(...)` to re-enable. A reliable pattern:

```js
noStroke();
ellipse(60, 60, 90, 90); // glow ring — no outline

stroke(0);               // restore stroke for next shape
strokeWeight(2);
rect(100, 100, 50, 50);
```

---

### Pitfall 5: Shape is invisible because it's off-canvas

**Symptom:** You draw a shape but see nothing.

**Fix:** Check if the coordinates are outside `(0, 0)` to `(width, height)`. Negative coordinates, or coordinates larger than the canvas, are valid JavaScript but produce nothing visible. Common mistake: `rect(400, 200, 80, 60)` on a 400-wide canvas — its left edge is exactly at the right boundary, so the entire shape is off to the right.

---

### Pitfall 6: Layering is wrong — a shape appears behind when it should be in front

**Symptom:** You draw a door but it appears behind the house wall.

**Fix:** The door call must come after the house wall call in your code. There is no other mechanism. Move the draw call later in draw() and the shape will appear in front.

---

### Pitfall 7: strokeWeight persists and makes later shapes look thick

**Symptom:** You set `strokeWeight(8)` for one shape and then all subsequent shapes also have thick outlines.

**Fix:** Reset `strokeWeight(1)` (or whatever your default is) after the thick-stroked shape. Like fill and stroke color, strokeWeight is persistent state.

---

### Pitfall 8: Alpha doesn't work on background()

**Symptom:** You try `background(0, 0, 0, 50)` expecting a semi-transparent black overlay and instead get a fully opaque black screen.

**Fix:** `background()` clears the entire canvas — it ignores alpha in most contexts. To create a transparent overlay effect, use a `rect()` that covers the full canvas: `fill(0, 0, 0, 50); noStroke(); rect(0, 0, width, height);`. This is one of the most surprising behavioral differences between `background()` and shapes.

---

### Pitfall 9: arc() angles behave unexpectedly

**Symptom:** You call `arc(200, 200, 100, 100, 0, PI)` expecting the top half of a circle but get the bottom half.

**Fix:** Remember y grows down, which means the arc sweeps clockwise from the positive x-axis. `arc(x, y, w, h, 0, PI)` sweeps from 3 o'clock to 9 o'clock going through 6 o'clock — that's the bottom half. For the top half: `arc(x, y, w, h, PI, TWO_PI)` or equivalently `arc(x, y, w, h, PI, 0)` (p5 handles wrap-around). Alternatively, use `angleMode(DEGREES)` and think in 0–360 degrees clockwise from the right.

---

## Terms Used

**Coordinate system**
The two-axis grid that defines where every point on the canvas lives. In p5, the origin (0, 0) is the top-left corner, x increases rightward, and y increases downward.

**Origin**
The point (0, 0) — the top-left corner of the canvas in p5's default coordinate system.

**Primitive / shape primitive**
A basic geometric shape provided directly by the graphics library: point, line, rect, ellipse, triangle, arc, quad. Contrasted with complex shapes you build yourself from vertices.

**Anchor point**
The reference coordinate for placing a shape. For `rect()` the anchor is the top-left corner by default; for `ellipse()` it's the center.

**rectMode / ellipseMode**
Functions that change how a shape's x, y arguments are interpreted — as corner, center, or two opposite corners.

**Fill**
The color of a shape's interior, set with `fill()`. Disabled with `noFill()`.

**Stroke**
The color of a shape's outline, set with `stroke()`. Disabled with `noStroke()`.

**strokeWeight**
The thickness of strokes (lines and outlines), in pixels, set with `strokeWeight()`.

**RGB**
Red-Green-Blue color model, the default in p5. Each channel ranges 0–255.

**Alpha**
The fourth color channel, controlling opacity. 0 is fully transparent, 255 is fully opaque. Passed as the fourth argument to `fill()` and `stroke()`.

**Painter's algorithm**
The rendering rule: shapes drawn later in the code appear in front of shapes drawn earlier, exactly as if you were layering paint on a canvas.

**Color state**
p5 maintains a current fill, stroke, strokeWeight, and other visual properties as global state. Each draw call uses whatever state is currently set. State persists until explicitly changed.

**noLoop()**
A p5 function that prevents draw() from repeating. Useful for static scenes.

**arc()**
A shape function that draws a portion of an ellipse, from a start angle to a stop angle, measured in radians clockwise from the positive x-axis.

**CHORD / PIE**
Optional mode arguments to `arc()` that control whether the arc's endpoints are connected by a straight line (CHORD), filled as a pie slice (PIE), or left open.

**colorMode()**
Switches p5's color interpretation between RGB and HSB (hue, saturation, brightness).

**width / height**
Built-in p5 variables that hold the canvas dimensions set by `createCanvas()`. Use these instead of hard-coded numbers for portability: `rect(0, 0, width, height)` always covers the full canvas.

---

## Going Deeper

You now have a static scene with deliberate coordinates, layering, fill, stroke, and alpha. Everything is hand-placed and unchanging. The obvious next step is: what if the shapes move?

That requires storing state — numbers that persist between frames, change each frame, and get drawn at their current value. In rung 3 (Variables, Motion, and Frame-to-Frame State), you will declare variables outside draw(), mutate them inside draw(), and watch your shapes animate. The house you built today becomes the backdrop; a bouncing ball or a drifting cloud becomes the subject. The concepts from this lesson — coordinates, layering, color state — remain in force; you just stop hard-coding the numbers and start computing them from variables.

Before moving on, make sure you can answer these without looking at code:

- If a canvas is 600px wide, what is the x coordinate of its center?
- If you want a shape drawn in front of another, which draw call comes first in code?
- What is the difference between `fill(200, 100, 50)` and `fill(200, 100, 50, 80)`?
- Why does `rect(0, 0, 100, 100)` appear in the top-left and not the bottom-left?

If any of those are shaky, re-read the relevant section and run a quick one-shape sketch to confirm your mental model before advancing.
