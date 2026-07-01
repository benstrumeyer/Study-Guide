# Variables, Motion, and Frame-to-Frame State
> **Animation is memory**: a shape moves because a variable remembers where it was last frame and you update it before drawing.

**Tier:** Novice  ·  **Lesson handle:** Animate a shape that bounces off all four walls, with speed driven by a variable; then make it frame-rate independent using deltaTime.

---

## Intuition

Imagine you are flipping through a paper flip-book. Each page is a still drawing. Motion appears because each page is *slightly different* from the one before it — the ball is a little further to the right, then a little further still. The book itself does not move. You, the animator, redrew the ball in a new position on every page.

p5's draw loop is your flip-book. Every time draw() fires, p5 hands you a fresh blank page (after background() clears it) and you draw the ball. If you always draw it at the same x coordinate, it never moves. But if you store x in a variable, add a small number to it, and *then* draw — the ball inches rightward one page at a time, and at 60 frames per second that looks like smooth motion.

The leap from the last lesson is this: **variables must live outside draw() so they survive between frames**. A variable declared inside draw() is born and dies every single frame — it has no memory. A variable declared at the top of the sketch, in global scope, persists for the entire life of the program. That persistence is what makes animation possible.

A second insight follows quickly: a thing that bounces also needs to remember which *direction* it is going. So you need at least two variables: position and velocity. Position changes by velocity each frame. When position hits a wall, velocity flips sign. That four-line pattern — the core bounce loop — is one of the most reused idioms in creative coding.

---

## What's Actually Happening

### The p5 execution model (recap from L01)

p5 calls setup() exactly once, then calls draw() in an endless loop. Each call to draw() is one **frame**. The default target is 60 frames per second, meaning draw() runs roughly 60 times every second. Each call completes and returns before the next one begins — draw() is synchronous.

### Global scope vs. function scope

JavaScript variables obey **lexical scope**: a variable is accessible only inside the block `{}` it was declared in (and any nested blocks). A variable declared with `let` inside draw() is scoped to that one invocation of draw(). When draw() returns, that variable is garbage-collected. Next frame, draw() runs again and `let x = 0` starts over from zero.

Variables declared at the **top level of the sketch** — outside every function — live in the sketch's global scope. setup() can read and write them. draw() can read and write them. They hold their value between frames because no one ever destroys them.

```js
let x = 0;       // global — persists between frames

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(30);
  x = x + 2;     // mutate the global each frame
  circle(x, 200, 40);
}
```

On frame 1, x is 0. draw() adds 2, so x becomes 2, and the circle draws at x=2. On frame 2, draw() starts with x=2, adds 2 again, x becomes 4. And so on. The variable is the "memory" that threads frames together into motion.

### Velocity as a second variable

Velocity is just "how much position changes per frame." Storing it in a variable lets you change it programmatically — you can reverse it when you hit a wall, or scale it with `map()`, or add to it to simulate acceleration.

```js
let x = 200;
let speedX = 3;  // pixels per frame

function draw() {
  x = x + speedX;          // update position
  if (x > width || x < 0) {
    speedX = speedX * -1;   // reverse direction
  }
}
```

Notice the idiom: **update first, then draw**. If you draw first and update second, the position you render is always one frame behind, which introduces subtle visual lag.

### frameCount

p5 provides a built-in global variable `frameCount` that increments by 1 every time draw() runs. Frame 1 → frameCount is 1. Frame 60 → frameCount is 60. You can use it to trigger timed events (`if (frameCount % 60 === 0)` fires once per second at 60 fps), or to index into an animation cycle, or just to display a frame counter for debugging.

### frameRate() — two meanings

`frameRate()` with no arguments **returns** the current frame rate — how many times per second draw() actually ran, averaged over recent frames. This is useful for debugging: if you print it to the canvas you can see when your sketch is struggling.

`frameRate(n)` with a number **sets** the target frame rate. `frameRate(30)` tells p5 to aim for 30 fps. The browser will try to honor this but cannot guarantee it — if a frame takes longer than the budget, that frame just runs slow.

### deltaTime — frame-rate independence

Here is the core problem: at 60 fps, your ball moves 3 pixels per frame × 60 frames = 180 pixels per second. At 30 fps, it moves 3 × 30 = 90 pixels per second. The ball runs at half speed on a slow machine. Users on different hardware see different motion.

The fix is to measure **how much real time elapsed since the last frame** and scale your movement by that time. p5 provides `deltaTime`, a built-in variable measured in **milliseconds**. At a steady 60 fps, deltaTime is about 16.67 ms. At 30 fps it's about 33.33 ms. At an unlucky frame that took 50 ms, it's 50.

To make speed frame-rate independent:

```js
let speed = 0.18;   // pixels per millisecond

function draw() {
  x = x + speed * deltaTime;
}
```

At 60 fps: 0.18 × 16.67 ≈ 3 pixels/frame, 180 px/sec  
At 30 fps: 0.18 × 33.33 ≈ 6 pixels/frame, 180 px/sec  

The per-frame step is different, but the per-second distance is the same. Motion is now tied to the clock, not the frame count.

The mental shift: **express speed in pixels-per-millisecond, not pixels-per-frame**. A typical comfortable speed is somewhere in the range of 0.1–0.5 pixels/ms for a canvas of a few hundred pixels — experiment.

### map() and constrain()

Two utility functions you will use constantly:

**`map(value, start1, stop1, start2, stop2)`** re-scales a number from one range to another. If `value` is 0.5 and your source range is [0, 1], mapping to [0, 400] gives 200. This is pure linear interpolation, nothing magic.

```js
// Map mouseX (0..width) to a diameter (10..80)
let d = map(mouseX, 0, width, 10, 80);
circle(200, 200, d);
```

**`constrain(value, low, high)`** clamps a number so it never exits a range. Use it to keep a variable from escaping the canvas, or to prevent a speed from going negative.

```js
x = constrain(x, 0, width);   // x stays on canvas
```

map() and constrain() together are your main tools for translating between coordinate systems and keeping values in sensible bounds.

---

## The Workflow (copy this)

1. **Sketch the state you need.** Before writing code, ask: what does this animation need to remember between frames? Write it down. A bouncing ball needs: position (x, y), velocity (vx, vy). That's it.

2. **Declare all state variables at global scope** before setup(). Give them sensible starting values.

3. **In setup():** create the canvas, optionally set frameRate(), do any one-time initialization.

4. **In draw():** follow the three-part structure every frame:
   - **Clear** — call background() to wipe the previous frame.
   - **Update** — mutate state variables (position += velocity, check collisions, flip velocity).
   - **Draw** — render everything using the updated state.

5. **Add edge checks after the update.** For a bounce: `if (x + r > width || x - r < 0) { vx *= -1; }` (where r is radius). Do this for all four edges.

6. **Convert to deltaTime** once the logic works frame-by-frame. Change `speed` from pixels/frame to pixels/ms, then multiply all velocity applications by deltaTime. Verify by calling `frameRate(30)` — the visual speed should be unchanged.

7. **Use map() and constrain() whenever you translate values.** Never hardcode magic numbers; map input ranges to output ranges so the sketch stays flexible.

---

## Produce the Artifact

Below is the full bouncing ball sketch, built in stages so each piece is visible.

### Stage 1 — Ball moves in one direction, no bounce

```js
let x;
let y;
let vx = 3;   // pixels per frame

function setup() {
  createCanvas(600, 400);
  x = width / 2;
  y = height / 2;
}

function draw() {
  background(20);

  // Update
  x = x + vx;

  // Draw
  noStroke();
  fill(255, 180, 0);
  circle(x, y, 40);
}
```

Run this. The ball slides right and disappears off screen. Good — the update-then-draw idiom is working. Now add the bounce.

### Stage 2 — Bounce on left and right walls

```js
let x;
let y;
let vx = 3;
let r = 20;   // radius

function setup() {
  createCanvas(600, 400);
  x = width / 2;
  y = height / 2;
}

function draw() {
  background(20);

  // Update
  x = x + vx;

  // Bounce: check AFTER update so we don't overshoot the wall
  if (x + r > width) {
    x = width - r;     // clamp so ball doesn't clip through
    vx = vx * -1;
  }
  if (x - r < 0) {
    x = r;
    vx = vx * -1;
  }

  // Draw
  noStroke();
  fill(255, 180, 0);
  circle(x, y, r * 2);
}
```

Note the clamping lines (`x = width - r` etc.) — without these, at high speeds the ball can overshoot the wall on one frame, find itself outside on the next check, and bounce back and forth in an infinite loop (tunneling). Clamping snaps it to the boundary before reversing direction.

### Stage 3 — Full four-wall bounce

```js
let x, y;
let vx = 3;
let vy = 2;
let r = 20;

function setup() {
  createCanvas(600, 400);
  x = width / 2;
  y = height / 2;
}

function draw() {
  background(20);

  // Update
  x = x + vx;
  y = y + vy;

  // Bounce horizontal
  if (x + r > width)  { x = width - r;  vx *= -1; }
  if (x - r < 0)      { x = r;          vx *= -1; }

  // Bounce vertical
  if (y + r > height) { y = height - r; vy *= -1; }
  if (y - r < 0)      { y = r;          vy *= -1; }

  // Draw
  noStroke();
  fill(255, 180, 0);
  circle(x, y, r * 2);
}
```

This is the complete bounce. Four independent checks, each clamping and flipping the appropriate velocity component.

### Stage 4 — Frame-rate independent with deltaTime

```js
let x, y;
let vx = 0.18;   // pixels per millisecond
let vy = 0.12;
let r = 20;

function setup() {
  createCanvas(600, 400);
  x = width / 2;
  y = height / 2;
  // frameRate(30);  // uncomment to test: motion should look identical
}

function draw() {
  background(20);

  // Update — multiply by deltaTime (ms since last frame)
  x = x + vx * deltaTime;
  y = y + vy * deltaTime;

  // Bounce horizontal
  if (x + r > width)  { x = width - r;  vx *= -1; }
  if (x - r < 0)      { x = r;          vx *= -1; }

  // Bounce vertical
  if (y + r > height) { y = height - r; vy *= -1; }
  if (y - r < 0)      { y = r;          vy *= -1; }

  // Draw
  noStroke();
  fill(255, 180, 0);
  circle(x, y, r * 2);

  // Debug: show current frame rate
  fill(255);
  noStroke();
  textSize(12);
  text(nf(frameRate(), 2, 1) + ' fps', 10, 20);
}
```

Test: uncomment `frameRate(30)`. The ball should travel at the same apparent speed as at 60 fps. If it does, your motion is frame-rate independent. Comment it back out.

### Stage 5 — Speed driven by a variable, user-controlled

Add a speed multiplier that can be changed by pressing keys:

```js
let x, y;
let vx, vy;
let r = 20;
let speedMultiplier = 1.0;

function setup() {
  createCanvas(600, 400);
  x = width / 2;
  y = height / 2;
  vx = 0.18;
  vy = 0.12;
}

function draw() {
  background(20);

  let dx = vx * speedMultiplier * deltaTime;
  let dy = vy * speedMultiplier * deltaTime;

  x = x + dx;
  y = y + dy;

  if (x + r > width)  { x = width - r;  vx *= -1; }
  if (x - r < 0)      { x = r;          vx *= -1; }
  if (y + r > height) { y = height - r; vy *= -1; }
  if (y - r < 0)      { y = r;          vy *= -1; }

  noStroke();
  fill(255, 180, 0);
  circle(x, y, r * 2);

  fill(255);
  noStroke();
  textSize(13);
  text('Speed: ' + nf(speedMultiplier, 1, 2) + '  (UP/DOWN to change)', 10, 20);
}

function keyPressed() {
  if (keyCode === UP_ARROW) {
    speedMultiplier = constrain(speedMultiplier + 0.25, 0.25, 4.0);
  }
  if (keyCode === DOWN_ARROW) {
    speedMultiplier = constrain(speedMultiplier - 0.25, 0.25, 4.0);
  }
}
```

Now the ball's speed is driven by a variable that the user can modify at runtime. This is the shape of most real sketches: a set of global parameters, updated by input, used each frame to drive drawing.

### Bonus — map() to color the ball by speed

Inside draw(), after the bounce checks, try:

```js
// Map speed (0.25–4.0 range) to hue (blue–red)
colorMode(HSB, 360, 100, 100);
let hue = map(speedMultiplier, 0.25, 4.0, 200, 0);
fill(hue, 80, 100);
circle(x, y, r * 2);
colorMode(RGB, 255);  // restore default for text
```

Now the ball shifts from cool blue at slow speed to hot red at full speed — map() doing exactly what it was designed for.

---

## Pitfalls

### 1. Declaring state inside draw() — the variable that forgets

**Symptom:** The animation doesn't move; the shape is always in the same place.

**Cause:**
```js
function draw() {
  let x = 0;   // resets to 0 every frame — NO memory
  x = x + 2;
  circle(x, 200, 40);
}
```

**Fix:** Move the declaration outside draw().
```js
let x = 0;     // global — persists
function draw() {
  x = x + 2;
  circle(x, 200, 40);
}
```

### 2. Drawing before updating — one-frame visual lag

**Symptom:** Hard to notice in simple sketches, but trails and collision effects are subtly wrong. The shape appears to start at its initial position for one extra frame.

**Cause:**
```js
function draw() {
  circle(x, y, 40);   // draw at OLD position
  x = x + vx;        // then update — backwards
}
```

**Fix:** Update, then draw. Always.

### 3. Tunneling — ball escapes through walls at high speed

**Symptom:** The ball occasionally passes through a wall and disappears, especially after you increase speed.

**Cause:** If `vx * deltaTime` is large enough that the ball moves past the wall in a single frame, the bounce check fires but the ball is already outside. On the next frame it's still outside, bounces again, moves outside in the other direction — and oscillates stuck in the wall or escapes entirely.

**Fix:** Clamp position to the boundary before (or simultaneously with) reversing velocity:
```js
if (x + r > width) {
  x = width - r;   // snap back inside
  vx *= -1;
}
```

If tunneling still occurs at very high speeds, you need sub-step collision — beyond this lesson's scope.

### 4. Forgetting deltaTime units — speed feels different than expected

**Symptom:** After switching to deltaTime, the ball moves at an unexpected speed, or the speed feels wildly different when you lower frameRate().

**Cause:** Still thinking in pixels/frame instead of pixels/millisecond.

**Fix:** At 60 fps each frame is ~16.67 ms. A speed of 3 px/frame becomes 3 / 16.67 ≈ 0.18 px/ms. Convert old per-frame speeds by dividing by your target frame interval in ms.

### 5. map() without understanding the domain

**Symptom:** map() produces values outside the expected range, or goes in the wrong direction.

**Cause:**
```js
let d = map(mouseX, 0, 400, 80, 10);   // maps to 80 at left, 10 at right
```
This is valid — p5's map() allows inverted ranges and does not clamp output by default. If mouseX goes outside [0, 400], the output goes outside [80, 10].

**Fix:** Pass a fifth and sixth argument to map() to clamp: `map(value, in1, in2, out1, out2, true)`. The last boolean `true` clamps the output to [out1, out2] regardless of input. Or follow map() with constrain() explicitly.

### 6. Using frameCount for timing instead of deltaTime

**Symptom:** Timed events (`if (frameCount % 60 === 0)`) fire at different real-world intervals depending on frame rate.

**Cause:** frameCount counts frames, not time. At 30 fps, frameCount 60 arrives after 2 seconds. At 60 fps, after 1 second.

**Fix:** Track elapsed time with a custom accumulator:
```js
let elapsed = 0;

function draw() {
  elapsed += deltaTime;
  if (elapsed > 1000) {   // every 1000 ms = 1 second
    elapsed = 0;
    // do the timed thing
  }
}
```
This fires every real second regardless of frame rate.

---

## Terms Used

**Global scope** — The scope outside all functions in a sketch. Variables declared here persist for the lifetime of the program and are accessible from setup(), draw(), and any event handlers.

**Frame** — One execution of draw(). Each frame produces one rendered image. The sequence of frames at speed creates the illusion of motion.

**frameCount** — A p5 built-in integer that increments by 1 each time draw() runs. Starts at 1 on the first frame.

**frameRate()** — Called with no arguments, returns the measured current frame rate. Called with a number, sets the target frame rate. The browser may not honor the target precisely.

**deltaTime** — A p5 built-in number (in milliseconds) representing the elapsed time between the start of the previous frame and the start of the current frame. Use it to make motion frame-rate independent.

**Velocity** — The rate of change of position. Stored as a variable (vx, vy), applied to position each frame. Flipping its sign reverses direction.

**Frame-rate independence** — Motion that covers the same real-world distance per second regardless of how many frames per second the sketch achieves. Achieved by multiplying speed by deltaTime.

**Tunneling** — A collision failure mode where a fast-moving object skips past a boundary entirely in a single frame because it moved further than the boundary thickness. Fixed by clamping position after the boundary check.

**map(value, start1, stop1, start2, stop2)** — Linearly re-scales a value from one numeric range to another. The sixth argument `true` enables output clamping.

**constrain(value, low, high)** — Clamps a value so it never falls below `low` or above `high`. Returns `low` if value < low, `high` if value > high, otherwise returns value unchanged.

**Update-then-draw** — The canonical animation idiom: mutate state variables first, then render using the updated values. Reversing the order causes the drawing to lag one frame behind.

---

## Going Deeper

You now have the essential animation vocabulary: global state, the update-then-draw idiom, velocity, bouncing, and frame-rate independence. Several natural next directions:

**Multiple bouncing objects** — Instead of one x/y/vx/vy set, you want an array of objects, each with its own state. That is the entry point to classes and particle systems, which is exactly where rung 6 (Vectors and Particle Systems) lives.

**Input-driven state** — Right now the ball moves on its own. What if mouseX controlled speed? What if a click spawned a new ball? That is rung 4 (Interaction: Mouse, Keyboard, and Touch), and it builds directly on the global-state idiom you practiced here.

**Organic motion** — map() and linear velocity produce mechanical, predictable paths. Rung 7 (The Motion Toolkit) introduces trig, Perlin noise, and easing — the tools that make motion feel alive rather than robotic.

**The bridge to rung 4:** Now that you understand how variables thread state across frames, rung 4 shows you how to *change* that state in response to discrete events — a click, a keypress, a touch — rather than letting it evolve automatically. The pattern is the same; only the source of change differs.
