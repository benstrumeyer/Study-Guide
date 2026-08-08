# Transforms and the Matrix Stack
> **Stop doing the math yourself**: move the coordinate system to where you need it, draw at the origin, and let p5 handle the geometry.

**Tier:** Intermediate  ·  **Lesson handle:** Draw a clock or a rotating solar system — each hand/planet is a function that draws at `(0,0)`, positioned and oriented entirely with `translate`/`rotate` inside matched `push()`/`pop()` pairs — no manual coordinate math.

---

## Intuition

Imagine you are a painter standing in front of a wall-sized canvas. The canvas is fixed; you have to walk to wherever you want to paint. Now imagine a different studio: instead of you walking to the canvas, the entire canvas slides, rotates, and scales under your brush. You always paint in the same spot — right in front of you — and the canvas does the moving.

That second studio is what `translate`, `rotate`, and `scale` do in p5. They do not move your shapes. They move the **coordinate system** — the invisible grid that tells p5 where `(0, 0)` is, which direction is "right", and how big a unit is. Your shapes always get drawn at whatever `(0, 0)` currently is; the transforms determine where that happens to be on screen.

This sounds like a minor reframing, but it is a profound shift in how you think about placement. Consider a clock hand. Without transforms, you have to compute the tip position by hand:

```js
// The hard way — manual trig every frame
let angle = map(second(), 0, 60, 0, TWO_PI);
let tipX = cx + cos(angle - HALF_PI) * handLength;
let tipY = cy + sin(angle - HALF_PI) * handLength;
line(cx, cy, tipX, tipY);
```

You need to know `cx`, `cy`, `handLength`, `angle` simultaneously every time you want to place anything. With transforms:

```js
// The easy way — move the world, draw at origin
push();
  translate(cx, cy);       // slide origin to clock center
  rotate(angle - HALF_PI); // rotate the whole grid
  line(0, 0, 0, -handLength); // draw straight up from origin
pop();
```

Each concern is isolated: position, orientation, and shape are independent lines of code. Add a second hand? Copy the block, change the angle. Add a minute marker at the tip of the second hand? Nest another `push/pop` inside. The math composes automatically.

---

## What's Actually Happening

### The current transformation matrix (CTM)

Underneath every p5 sketch is a hidden 3×3 matrix called the **current transformation matrix** (CTM). Every time p5 draws a point at `(x, y)`, it first multiplies that point by the CTM to get the actual pixel position on screen. At the start of `draw()`, the CTM is the identity — `(0, 0)` is the top-left corner, x increases right, y increases down, one unit equals one pixel.

When you call:

- `translate(tx, ty)` — the CTM is multiplied by a translation matrix; the origin shifts by `(tx, ty)`.
- `rotate(angle)` — the CTM is multiplied by a rotation matrix; the axes tilt.
- `scale(sx, sy)` — the CTM is multiplied by a scale matrix; units grow or shrink.

These multiplications **accumulate**. Each call modifies the CTM in place, relative to wherever it currently is. This is the key insight behind "order matters":

```js
translate(200, 200);
rotate(PI / 4);
// vs.
rotate(PI / 4);
translate(200, 200);
```

Both move and rotate, but they produce completely different results because the second transform is applied in the coordinate system produced by the first.

**Mental model**: think of transforms as stacking instructions on a to-do list. p5 executes them top to bottom before placing your shape. Reversing the order changes what each instruction acts upon.

### The matrix stack

A single CTM per sketch would be catastrophic for modular drawing — every function that transforms would corrupt the global state for everything drawn after it. The **matrix stack** is the solution.

The stack is a pile of saved CTM snapshots:

- `push()` — takes a snapshot of the current CTM (and current style settings — fill, stroke, strokeWeight, etc.) and pushes it onto the stack.
- `pop()` — discards the current CTM and restores the most recently pushed snapshot.

Think of it as a bookmark. You say "remember where we are now", do some transforms and drawing, then say "go back to the bookmark". Everything you drew stays on screen; only the CTM (and style settings) rewinds.

```
Stack state:        CTM on screen:
-----------         ---------------
push()       →  [ identity ] saved
translate()  →  CTM is now shifted
rotate()     →  CTM is now shifted + rotated
drawShape()  →  shape appears at shifted+rotated position
pop()        →  [ identity ] restored
```

The stack can be nested arbitrarily. Each `push` saves whatever CTM is currently active, even if that CTM is already the product of several previous transforms. This is how hierarchical objects work.

### Angles: radians and degrees

By default, p5 measures angles in **radians**. A full circle is `TWO_PI` (~6.283). If you prefer degrees, call `angleMode(DEGREES)` in `setup()` and p5 will interpret every angle argument as degrees from that point on.

```js
angleMode(DEGREES);
rotate(90); // now means 90° instead of ~5156°
```

Both are equally correct; pick one and stay consistent. Mixing them in the same sketch without careful tracking is a classic source of bugs (covered in Pitfalls below).

---

## The Workflow (copy this)

Follow this sequence every time you add a transformed object to a sketch.

**1. Identify the natural origin of your object.**
Where does it make sense for the object to be drawn if the world were centered exactly on it? A clock hand pivots at the clock center, so draw it as if `(0, 0)` is the pivot. A planet orbits the sun, so draw it as if `(0, 0)` is the sun. A robot arm joint pivots at its own base.

**2. Write a drawing function that assumes `(0, 0)` is that origin.**
```js
function drawClockHand(length, weight) {
  strokeWeight(weight);
  line(0, 0, 0, -length); // straight up from origin
}
```
No coordinates from the outside world live inside this function.

**3. Wrap every call site in a matched `push()`/`pop()` pair.**
```js
push();
  // transforms go here
  drawClockHand(100, 3);
pop();
```

**4. Inside the pair, apply transforms in this order: translate first, then rotate, then scale.**
This order is almost always what you want — it moves the origin to the right place, then spins/scales in place.
```js
push();
  translate(width / 2, height / 2); // move to clock center
  rotate(secondAngle);              // spin to current time
  drawClockHand(100, 3);
pop();
```

**5. For nested objects, add an inner `push()`/`pop()` inside the outer one.**
```js
push();
  translate(sunX, sunY);  // outer: move to sun
  push();
    rotate(orbitAngle);   // inner: orbit angle
    translate(orbitRadius, 0); // inner: move out along orbit
    drawPlanet();
  pop();
pop();
```

**6. Verify the stack is balanced: every `push` has exactly one matching `pop`.**
Unbalanced pairs are silent bugs — the sketch will keep running but transforms will accumulate or be lost.

---

## Produce the Artifact

Build a complete analog clock. It demonstrates every concept: translate to the center, rotate by a time-derived angle, draw each hand as a vertical line at the origin, nest transforms for tick marks.

```js
// === Analog Clock ===
// Run in the p5 web editor or locally with p5.js

function setup() {
  createCanvas(400, 400);
  angleMode(DEGREES);    // degrees feel natural for clock math
  strokeCap(ROUND);
}

function draw() {
  background(20);

  // Move origin to canvas center for all clock drawing
  translate(width / 2, height / 2);

  drawFace();
  drawHand(map(second(), 0, 60, 0, 360), 130, 2, color(220, 80, 80));   // second
  drawHand(map(minute(), 0, 60, 0, 360), 110, 5, color(220, 220, 220)); // minute
  drawHand(map(hour() % 12, 0, 12, 0, 360)
           + map(minute(), 0, 60, 0, 30), 80, 8, color(255));           // hour (smooth)
}

// Draws the clock face: outer ring + 60 tick marks
function drawFace() {
  // Outer circle
  noFill();
  stroke(200);
  strokeWeight(4);
  circle(0, 0, 310);

  // Center dot
  fill(255);
  noStroke();
  circle(0, 0, 10);

  // 60 tick marks — each one is a tiny translate+rotate
  for (let i = 0; i < 60; i++) {
    push();
      rotate(i * 6);          // 360 / 60 = 6 degrees per tick
      translate(0, -148);     // move out to rim
      stroke(200);
      if (i % 5 === 0) {
        strokeWeight(3);
        line(0, 0, 0, -14);   // hour tick: longer
      } else {
        strokeWeight(1);
        line(0, 0, 0, -7);    // minute tick: shorter
      }
    pop();
  }
}

// Draws a single hand.
// angleDeg: 0 = 12 o'clock, increases clockwise
// len: hand length in pixels
// w: stroke weight
// c: color
function drawHand(angleDeg, len, w, c) {
  push();
    rotate(angleDeg - 90);  // -90 so 0° points up (12 o'clock)
    stroke(c);
    strokeWeight(w);
    line(0, 0, len, 0);     // drawn horizontally; rotate puts it at angleDeg
  pop();
}
```

**How to read this sketch:**

- `translate(width/2, height/2)` in `draw()` shifts the origin to the center once, so every subsequent call — face, hands, ticks — works in clock-centered coordinates.
- `drawHand` receives an angle in degrees, rotates by it, and draws a horizontal line from the origin. The `-90` corrects for p5's 0° pointing right; subtracting 90 makes 0° point up.
- Each tick mark in `drawFace` gets its own `push/pop` pair. The loop rotates `i * 6` degrees, translates outward to the rim, and draws a short vertical line. After `pop()`, the next iteration starts fresh.
- The hour hand angle adds a fraction of the minute so the hand moves smoothly between hour marks rather than jumping.

**Extension: add a solar system**

```js
// Drop this into draw() after translate(width/2, height/2):

let t = frameCount * 0.01; // slow time variable

// Sun
fill(255, 220, 50);
noStroke();
circle(0, 0, 60);

// Earth orbits the sun
push();
  rotate(degrees(t));        // orbit speed
  translate(120, 0);         // orbit radius
  fill(50, 100, 255);
  circle(0, 0, 24);          // Earth

  // Moon orbits the Earth
  push();
    rotate(degrees(t * 4));  // faster orbit
    translate(30, 0);        // moon orbit radius
    fill(200);
    circle(0, 0, 10);        // Moon
  pop();
pop();
```

The Moon's position relative to Earth is entirely computed by nested transforms. You did not calculate a single absolute pixel coordinate.

---

## Pitfalls

### 1. Forgetting `pop()` — the transform leak

If you call `push()` without a matching `pop()`, every subsequent frame accumulates the transforms from that call. Shapes drift, spin, or shrink over time for no apparent reason.

**Fix**: always write `push()` and `pop()` as a pair immediately, before adding anything in between. Some developers use indentation (as in the examples above) to make nesting visually obvious.

```js
// Wrong — pop() missing
push();
  translate(100, 100);
  drawThing();
// draw() returns; CTM is now permanently shifted by (100,100)

// Right
push();
  translate(100, 100);
  drawThing();
pop(); // ← don't forget this
```

### 2. Mixing `angleMode` mid-sketch

Calling `angleMode(DEGREES)` in `setup()` and then calling `angleMode(RADIANS)` inside a drawing function (or vice versa) leaves the mode changed globally for everything after it — unless you reset it.

**Fix**: pick one angle mode for the whole sketch. If you must mix (e.g., a library function expects radians), convert explicitly with the `radians()` and `degrees()` helper functions rather than switching the mode:

```js
let deg = 90;
rotate(radians(deg)); // convert, don't switch modes
```

### 3. Wrong transform order (translate after rotate)

If you rotate first and then translate, the translation moves along the **rotated axes**, not the original ones. This is correct for some effects (sliding along a local axis) but is almost always surprising when you wanted to move to a fixed world position and then rotate there.

**Rule of thumb for placing an object**: `translate` to the position, then `rotate` and `scale` in place.

```js
// Counterintuitive: translates along rotated axis
push();
  rotate(45);
  translate(100, 0); // moves diagonally, not rightward
  drawThing();
pop();

// Intuitive: move to position, then rotate
push();
  translate(100, 0); // move right in world space
  rotate(45);        // spin in place
  drawThing();
pop();
```

### 4. `scale()` stretching stroke weight

`scale(2)` doubles everything — including stroke weight. A `strokeWeight(2)` inside a `scale(2)` block renders as 4 pixels wide.

**Fix**: divide your strokeWeight by the scale factor, or apply `strokeWeight` before `scale`:

```js
push();
  strokeWeight(2);
  scale(2);
  // strokes will appear 4px — compensate:
  strokeWeight(1); // override after scale: renders as 2px
  drawThing();
pop();
```

Alternatively, set stroke weight inside your drawing function after all scales are applied, knowing the visual size will be scaled.

### 5. `push()`/`pop()` inside `setup()` or one-time drawing — unnecessary but harmless

`push()`/`pop()` is needed when you want to isolate transforms that happen inside `draw()`. In `setup()`, since the canvas is only drawn once and transforms reset each frame, forgetting `pop()` in setup rarely causes observable problems — but it is still bad habit. Stay disciplined.

### 6. Using global variables for position instead of transforms

A common beginner pattern is to pass `cx` and `cy` into every drawing function and compute positions internally. This couples the drawing function to the coordinate system and makes nesting painful.

```js
// Fragile: function knows about the world
function drawHand(cx, cy, angle, len) {
  let tipX = cx + cos(angle) * len;
  let tipY = cy + sin(angle) * len;
  line(cx, cy, tipX, tipY);
}

// Robust: function draws at origin, caller uses transforms
function drawHand(len) {
  line(0, 0, 0, -len);
}
```

The robust version is easier to reuse, easier to nest, and easier to read.

### 7. `rotate()` accumulating in `draw()` without `push()`/`pop()`

```js
let angle = 0;

function draw() {
  background(0);
  rotate(angle); // ← this compounds each frame
  rect(0, 0, 50, 50);
  angle += 0.01;
}
```

Each frame's `rotate` adds to whatever the canvas matrix already had. The result is a spinning rectangle that accelerates rather than rotating by the explicit amount. The fix is either wrapping in `push`/`pop()`, or passing the absolute angle (not an increment) to `rotate` — since p5 resets the CTM at the start of each frame when you use `push`/`pop`.

Actually: p5 does **not** automatically reset the CTM each frame. If you call `rotate` in `draw()` without `push`/`pop`, the rotation accumulates. Always wrap.

---

## Terms Used

**Current Transformation Matrix (CTM)**
The hidden 3×3 matrix that p5 multiplies every drawn coordinate by before placing it on screen. `translate`, `rotate`, and `scale` each modify the CTM.

**translate(tx, ty)**
Shifts the origin of the coordinate system by `(tx, ty)`. All subsequent drawing is offset by that amount.

**rotate(angle)**
Rotates the coordinate system by `angle` around the current origin. In `RADIANS` mode (default), a full circle is `TWO_PI`. In `DEGREES` mode, a full circle is 360.

**scale(sx [, sy])**
Scales the coordinate system. `scale(2)` makes everything twice as large. `scale(sx, sy)` stretches independently on each axis.

**push()**
Saves a snapshot of the current CTM and style settings (fill, stroke, strokeWeight, etc.) onto the matrix stack.

**pop()**
Restores the most recently saved snapshot from the matrix stack, discarding all transforms and style changes made since the matching `push()`.

**Matrix stack**
The ordered list of saved CTM snapshots. `push` adds to the top; `pop` removes from the top (last-in, first-out). Nesting `push`/`pop` pairs corresponds to nesting on this stack.

**angleMode(mode)**
Sets whether p5 interprets angle arguments as `RADIANS` (default) or `DEGREES`. Applies globally until changed.

**radians(deg) / degrees(rad)**
Utility functions to convert between angle systems without switching `angleMode`.

**Local coordinate space**
The coordinate system as seen from inside a `push`/`pop` block — after transforms have been applied. A drawing function that uses `(0,0)` operates in local space; the caller's transforms define where that space lives in the world.

**Hierarchical transforms**
Nested `push`/`pop` blocks where an inner object's position is defined relative to an outer object's local space. The Moon-around-Earth example above is hierarchical.

**Origin**
The point `(0, 0)` in the current coordinate system. After `translate(200, 300)`, the origin is at screen pixel (200, 300).

---

## Going Deeper

### Practice variations on the clock

- Add a smooth sweep to the second hand by using `millis()` for sub-second precision instead of `second()`.
- Replace `line()` with a rounded rectangle for a more realistic hand shape. Notice how the drawing function does not change — only the shape inside it does.
- Add a date ring: a second clock-face with 31 positions instead of 60.

### Explore non-uniform scale

Try `scale(2, 0.5)` to squash a circle into an ellipse. Notice that `scale` affects stroke weight independently on each axis — strokes become oval in non-uniform scale. This is sometimes useful for stylized effects.

### Study `applyMatrix()` and `resetMatrix()`

p5 exposes `applyMatrix(a, b, c, d, e, f)` for direct 2D affine matrix control, and `resetMatrix()` to slam the CTM back to identity. These are advanced escape hatches; understand the higher-level functions first.

```js
// applyMatrix reaches effects translate/rotate/scale can't produce alone, like shear.
push();
  applyMatrix(1, 0.3, 0, 1, 0, 0); // shear x by 0.3
  rect(0, 0, 80, 80);
pop();

resetMatrix(); // slams the CTM back to identity, ignoring push/pop history
```

### Connect to the next rung: vectors and forces

In Lesson 6 you will replace individual `x`/`y` variables with `p5.Vector` objects. Notice that transforms and vectors are complementary: transforms move the *coordinate system*, vectors describe *motion and direction* in that system. A particle system uses vectors to compute positions frame-to-frame; when you want to draw a particle with a rotated sprite or a trail oriented along its velocity, transforms handle the rotation cleanly — and you will nest a `push`/`pop` around each particle exactly the way you nested one around each clock hand here.

> **Bridge to L06**: once you have dozens of particles, each with its own position and velocity, you need `p5.Vector` to keep the math clean. The `push`/`pop` discipline you built in this lesson carries forward unchanged — each particle still draws at `(0,0)` after a `translate` to its position.
