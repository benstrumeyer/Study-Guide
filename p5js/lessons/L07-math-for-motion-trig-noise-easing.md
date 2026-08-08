# The Motion Toolkit: Trig, Noise, and Easing
> **Math as vocabulary**: sin, cos, atan2, Perlin noise, and lerp are the words that separate mechanical motion from motion that feels alive.

**Tier:** Advanced  ·  **Lesson handle:** Create a flow field: sample 2D Perlin noise across a grid to produce an angle at each cell, then push particles along those angles to render flowing, organic line art that re-seeds reproducibly.

---

## Intuition

Picture three different artists drawing the same river.

The first draws a straight line with a ruler. Clean, precise, but wrong — no river on earth moves in a straight line.

The second draws by rolling dice at every step: jag left, jag right, jag down, jag up. This produces something chaotic and scratchy. Rivers don't move like that either.

The third closes their eyes and sways a brush slowly through the air, making gentle S-curves — the stroke rises, falls, rises again, each bend naturally connected to the previous one. That's the river.

These three artists represent the three motion tools you are going to internalize in this lesson.

The ruler is trigonometry — sin and cos. They produce perfectly smooth, rhythmic repetition. A spinning wheel, a swinging pendulum, a bouncing spring, a shape that orbits another shape. The output is completely predictable because trig is deterministic. You know exactly where a point will be at any time `t`.

The dice are `random()`. Each call is independent of every other call. Random numbers have their place — sudden events, one-time decisions, initial scattering of particles — but as a driver of frame-to-frame motion they produce jitter, not flow.

The swaying brush is Perlin noise. `noise()` is a function that looks random on any given call but is secretly correlated with its neighbors. Nearby inputs produce nearby outputs. Slide your input along slowly and the output glides: up a little, then down a little, then up again. The output forms smooth hills and valleys in any number of dimensions. This is what makes motion feel organic.

Between those two extremes — the rigid ruler and the swaying brush — lives easing. `lerp` (linear interpolation) is the simplest member of the easing family: given a start value, an end value, and a fraction between 0 and 1, it returns the value that fraction of the way from start to end. When you apply it recursively each frame — always moving a fraction of the remaining distance — a chasing, catching, settling behavior emerges naturally. This is how UI elements slide into place with that satisfying deceleration.

The artifact for this lesson is a **flow field**: a grid of angles derived from 2D Perlin noise that steers hundreds of particles across the canvas, producing organic line art. Building it forces you to use every tool in this toolkit at once.

---

## What's Actually Happening

### Trigonometry: sin, cos, and atan2

Sine and cosine are functions of an angle. In p5.js (and most creative coding contexts) angles are in **radians** by default unless you call `angleMode(DEGREES)`.

The key identity is this: if you stand at the origin and point in direction `angle`, then:

- `cos(angle)` is how far you move in the **x direction** per unit of step
- `sin(angle)` is how far you move in the **y direction** per unit of step

This means `(cos(angle), sin(angle))` is always a unit vector — a direction of length 1 pointing wherever `angle` points. To move a particle in a given direction at a given speed:

```js
x += cos(angle) * speed;
y += sin(angle) * speed;
```

That's the fundamental motion formula. Everything — flow fields, orbits, spirals — descends from it.

Sine also works as an **oscillator**. `sin(t)` oscillates between -1 and 1 as `t` grows. If you feed it `frameCount` scaled by some frequency, you get smooth periodic motion:

```js
let y = height / 2 + sin(frameCount * 0.05) * 100;
```

The amplitude (100) controls how tall the wave is. The frequency (0.05) controls how fast it oscillates. Double the frequency, the wave cycles twice as fast.

`atan2(dy, dx)` runs the same relationship in reverse. Given a vector `(dx, dy)` — for instance, the direction from an enemy to the player — it returns the angle of that vector. This is how you make a turret aim:

```js
let angle = atan2(mouseY - y, mouseX - x);
```

Note the argument order: `atan2(y, x)`, not `atan2(x, y)`. This is a classic trap.

### Perlin Noise

p5.js exposes `noise(x)`, `noise(x, y)`, and `noise(x, y, z)`. The function always returns a value between 0 and 1. The critical property: inputs that are close together produce outputs that are close together. The "bumpiness" of the noise landscape is controlled by two things:

**Scale of your input**: If you pass `noise(frameCount)`, the input marches by 1 each frame — which is large, so the output jumps around a lot. If you pass `noise(frameCount * 0.01)`, the input moves slowly, and the output glides. The scale factor is sometimes called the **zoom** on the noise field. Smaller means more zoomed out, smoother.

**Octaves and falloff**: By default p5 noise has a certain roughness. `noiseDetail(lod, falloff)` lets you add octaves (`lod` = level of detail) for finer texture, and control how much influence each octave has (`falloff`). More octaves = more fine-grained detail. You rarely need to touch this, but it exists.

```js
noiseDetail(4, 0.6); // 4 octaves, each contributing 60% of the previous one's amplitude
```

For a 2D flow field you sample `noise(x * scale, y * scale)` where `x` and `y` are grid cell coordinates, and `scale` is a small number like 0.005. This produces a smooth 2D landscape of values in [0, 1] that you then map to angles.

### noiseSeed and randomSeed

Both `noise()` and `random()` are deterministic given their seed. By default the seed changes each time the sketch runs. Call `noiseSeed(42)` before your first `noise()` call and the noise landscape is frozen to that seed — your sketch produces the same output every time. Same for `randomSeed(42)`.

This matters for generative art: you want to be able to share a seed number and have someone else reproduce your exact piece. The canonical pattern is to pick a seed, print it to the console, and use it. If you love the output, you have the seed. If you want variety, change the seed.

### lerp and Easing

`lerp(start, end, t)` returns `start + (end - start) * t`. When `t = 0` you get `start`. When `t = 1` you get `end`. When `t = 0.5` you get the midpoint.

The trick that produces smooth following behavior is to call lerp each frame with a fixed small `t`, using the current value as the new `start`:

```js
currentX = lerp(currentX, targetX, 0.1);
```

Each frame you close 10% of the remaining gap. The object accelerates when far away (because 10% of a large gap is a large move) and decelerates as it approaches (because 10% of a tiny gap is a tiny move). This is called **exponential easing** or **asymptotic lerp**. It never quite arrives — mathematically it approaches the target forever — but in practice it looks like it arrives cleanly because the remaining distance becomes sub-pixel.

For flow fields, lerp shows up when you want particles to smoothly interpolate their color, opacity, or speed based on their position in the noise field.

`lerpColor(c1, c2, t)` does the same thing for colors, blending two p5 Color objects by fraction `t`.

### The Flow Field

A flow field is a 2D grid where every cell stores an angle. When a particle is at position `(x, y)`, you look up which cell it's in, read that cell's angle, and steer the particle in that direction.

The grid is coarser than the canvas — each cell might be 20×20 pixels. This coarseness is intentional: you don't want every pixel to have a different direction; you want large sweeping regions that gradually curve into each other.

The angles come from Perlin noise: `map(noise(col * scale, row * scale), 0, 1, 0, TWO_PI)`. The `map()` function rescales the noise output from [0,1] to [0, TWO_PI], giving you a full circle of possible directions.

Particles then swim through this invisible field. Over time they trace paths that follow the noise landscape's topology — curving around "hills," spiraling into "valleys" — producing the characteristic flow field aesthetic.

---

## The Workflow (Copy This)

1. **Pick a seed and set it.** Call `noiseSeed()` and `randomSeed()` at the top of `setup()`. Print the seed to the console so you can reproduce the result.

2. **Choose your noise scale.** Start with something like `0.003` to `0.007`. Too large and the field is chaotic; too small and it looks like one big sweep with no interesting variation.

3. **Build the angle grid.** In `setup()`, loop over a grid of cells. For each cell at `(col, row)`, call `noise(col * scale, row * scale)` and map it to an angle in `[0, TWO_PI]`. Store the result in a 2D array.

4. **Create particles.** In `setup()`, scatter particles randomly across the canvas. Each particle needs: `x`, `y`, `prevX`, `prevY` (for drawing a line segment), and optionally `speed` and `color`.

5. **Each frame, update all particles.** For each particle:
   - Look up the grid cell: `col = floor(x / cellSize)`, `row = floor(y / cellSize)`.
   - Read the angle at that cell.
   - Step: `x += cos(angle) * speed`, `y += sin(angle) * speed`.
   - Draw a line from `(prevX, prevY)` to `(x, y)`.
   - Update `prevX = x`, `prevY = y`.
   - Wrap or respawn particles that leave the canvas.

6. **Don't call `background()` in `draw()`.** The lines accumulate — that's the art. The canvas is your paper, and particles are the pen. If you call `background()` each frame you erase their history.

7. **Stop drawing when it looks done.** Call `noLoop()` after a fixed number of frames, or let the user press a key to freeze the image. Alternatively, let it run until the canvas is saturated.

8. **Add a key press to re-seed.** When the user presses 's', pick a new seed, clear the canvas, reinitialize the grid and particles, and call `loop()` again. This gives you an interactive exploration tool.

---

## Produce the Artifact

Here is a complete, runnable flow field. Read it section by section.

```js
// ─── Configuration ───────────────────────────────────────────────
const CELL_SIZE   = 20;       // size of each grid cell in pixels
const NOISE_SCALE = 0.004;    // smaller = smoother / more zoomed out
const NUM_PARTS   = 600;      // number of particles
const SPEED       = 2.0;      // pixels per frame
const LIFESPAN    = 400;      // frames before a particle respawns
const MAX_FRAMES  = 800;      // when to auto-stop

// ─── State ───────────────────────────────────────────────────────
let field = [];        // 2D array of angles
let cols, rows;
let particles = [];
let seed;
let frameCounter = 0;

// ─── Setup ───────────────────────────────────────────────────────
function setup() {
  createCanvas(800, 800);
  colorMode(HSB, 360, 100, 100, 100);
  reseed();
}

function reseed() {
  seed = floor(random(10000));
  noiseSeed(seed);
  randomSeed(seed);
  console.log("Seed:", seed);

  cols = floor(width  / CELL_SIZE);
  rows = floor(height / CELL_SIZE);

  buildField();
  spawnParticles();

  background(240, 15, 12);   // deep dark background
  frameCounter = 0;
  loop();
}

// ─── Build the angle field ────────────────────────────────────────
function buildField() {
  field = [];
  for (let r = 0; r < rows; r++) {
    field[r] = [];
    for (let c = 0; c < cols; c++) {
      // noise() returns [0,1]; map to a full circle
      let angle = map(
        noise(c * NOISE_SCALE, r * NOISE_SCALE),
        0, 1,
        0, TWO_PI * 2   // multiplying by 2 adds more turning variety
      );
      field[r][c] = angle;
    }
  }
}

// ─── Particle factory ─────────────────────────────────────────────
function makeParticle() {
  return {
    x:    random(width),
    y:    random(height),
    prevX: 0,
    prevY: 0,
    hue:  random(360),
    age:  floor(random(LIFESPAN)),  // stagger ages so they don't all die together
    init() {
      this.prevX = this.x;
      this.prevY = this.y;
    }
  };
}

function spawnParticles() {
  particles = [];
  for (let i = 0; i < NUM_PARTS; i++) {
    let p = makeParticle();
    p.init();
    particles.push(p);
  }
}

// ─── Draw ─────────────────────────────────────────────────────────
function draw() {
  if (frameCounter >= MAX_FRAMES) {
    noLoop();
    return;
  }
  frameCounter++;

  for (let p of particles) {
    // ── look up angle in field ──
    let col = floor(p.x / CELL_SIZE);
    let row = floor(p.y / CELL_SIZE);

    // clamp to grid bounds
    col = constrain(col, 0, cols - 1);
    row = constrain(row, 0, rows - 1);

    let angle = field[row][col];

    // ── store previous position, then step ──
    p.prevX = p.x;
    p.prevY = p.y;
    p.x += cos(angle) * SPEED;
    p.y += sin(angle) * SPEED;
    p.age++;

    // ── draw the line segment ──
    // alpha fades in during early life, fades out near end
    let lifeFraction = p.age / LIFESPAN;
    let alpha = lifeFraction < 0.1
      ? map(lifeFraction, 0, 0.1, 0, 60)
      : map(lifeFraction, 0.1, 1.0, 60, 0);

    stroke(p.hue, 70, 90, alpha);
    strokeWeight(1.0);
    line(p.prevX, p.prevY, p.x, p.y);

    // ── respawn if dead or off-canvas ──
    if (
      p.age >= LIFESPAN ||
      p.x < 0 || p.x > width ||
      p.y < 0 || p.y > height
    ) {
      p.x   = random(width);
      p.y   = random(height);
      p.hue = random(360);
      p.age = 0;
      p.prevX = p.x;
      p.prevY = p.y;
    }
  }
}

// ─── Interaction ──────────────────────────────────────────────────
function keyPressed() {
  if (key === 's' || key === 'S') {
    reseed();
  }
  if (key === 'p' || key === 'P') {
    saveCanvas('flowfield-seed-' + seed, 'png');
  }
}
```

### What to notice in this code

**`TWO_PI * 2` in the angle mapping.** Mapping noise to `[0, TWO_PI]` gives every direction once. Mapping to `[0, TWO_PI * 2]` lets the field curve more aggressively — a particle can effectively make a full loop. Experiment with multipliers between 1 and 4. Lower values produce broad sweeping fields; higher values produce turbulent spiraling ones.

**Age-based alpha fade.** The `lifeFraction < 0.1` branch fades a particle in during its first 10% of life, then fades it out over the remaining 90%. This prevents harsh pop-on and pop-off artifacts where a particle suddenly appears or vanishes.

**No `background()` in draw.** Lines accumulate directly on the canvas. The deep dark background is painted once in `reseed()`. This is the compositing pattern from Lesson 6's particle trail — here it produces the characteristic "wire drawing" look of flow fields.

**Staggered initial ages.** `age: floor(random(LIFESPAN))` means particles start at random points in their lifespan. Without this, all 600 particles are born at frame 0 and die at frame 400 simultaneously, causing a visible flash-and-restart artifact.

**The save key.** `saveCanvas('flowfield-seed-' + seed, 'png')` bakes the seed into the filename. If you share this PNG, the seed is right there in the name.

---

### Extensions to try

Once the base field works, these modifications each teach something specific:

**Time-varying field.** Add a third noise dimension driven by `frameCount`:

```js
let angle = map(
  noise(c * NOISE_SCALE, r * NOISE_SCALE, frameCount * 0.003),
  0, 1, 0, TWO_PI * 2
);
```

Now rebuild the field inside `draw()` each frame instead of once in setup. The field slowly evolves, and particles swim through a living, breathing current. The cost is that you call `noise()` `cols * rows` times per frame — fine for moderate grid sizes, expensive for large ones.

**Color from field angle.** Instead of giving each particle a random hue, derive it from the local angle:

```js
p.hue = map(angle, 0, TWO_PI * 2, 0, 360);
```

Now color encodes direction. Rightward-flowing particles are one hue, upward-flowing another. The color map itself becomes information.

**Speed from noise.** Sample a second, offset noise value to modulate speed:

```js
let speedNoise = noise(col * NOISE_SCALE + 100, row * NOISE_SCALE + 100);
let localSpeed = map(speedNoise, 0, 1, 0.5, 3.5);
p.x += cos(angle) * localSpeed;
p.y += sin(angle) * localSpeed;
```

The offset (`+ 100`) shifts to a different region of the noise landscape so speed and angle are uncorrelated.

**Oscillating stroke weight.** Use `sin(frameCount * 0.05 + p.age * 0.1)` to pulse the line thickness as each particle ages. Combined with alpha, this gives strokes a handmade, calligraphic feel.

---

## Pitfalls

### 1. Noise that jumps instead of flows

**Symptom:** The field looks like static; particles scatter randomly.

**Cause:** Your noise scale is too large. Passing integers (`noise(col, row)` where col and row are 0, 1, 2, ...) steps the noise by 1 per cell. Perlin noise can change substantially over a step of 1.

**Fix:** Multiply by a small scale factor: `noise(col * 0.004, row * 0.004)`. Start at 0.005 and tune from there. Smaller values produce smoother fields.

---

### 2. All particles pile up in one corner

**Symptom:** After a few hundred frames the canvas is nearly empty except for a dense cluster.

**Cause:** The noise field has a strong attractor — a region where all angles converge. Particles find it and accumulate. This is actually correct behavior; it's the field's topology showing itself.

**Fix 1:** Accept it — the attractor is interesting visual structure. Reduce LIFESPAN so particles respawn before reaching it.

**Fix 2:** Increase the noise scale slightly so the field has more variation and fewer strong attractors.

**Fix 3:** Add a small random jitter to each particle's step: `p.x += cos(angle) * speed + random(-0.5, 0.5)`. This helps particles escape weak attractors but softens the flowing look.

---

### 3. atan2 arguments transposed

**Symptom:** Aiming code points 90 degrees off from the target.

**Cause:** `atan2(x, y)` instead of `atan2(y, x)`. In p5 the signature is `atan2(y, x)` — the vertical component first. This is the standard mathematical convention but it's easy to flip.

**Fix:** Always write it as `atan2(targetY - originY, targetX - originX)`. Read it as "how far up, how far right."

---

### 4. Forgot to store prevX/prevY before stepping

**Symptom:** Lines are drawn from random positions each frame, or particles leave long diagonal streaks that ignore the field.

**Cause:** Updating `x` and `y` before recording `prevX` and `prevY`, or not recording them at all.

**Fix:** Always do this in order:
```js
p.prevX = p.x;   // 1. save current
p.prevY = p.y;
p.x += cos(angle) * speed;   // 2. update
p.y += sin(angle) * speed;
line(p.prevX, p.prevY, p.x, p.y);  // 3. draw using both
```

---

### 5. lerp with t = 1 does not interpolate

**Symptom:** The value teleports to the target instantly instead of sliding.

**Cause:** `lerp(current, target, 1.0)` returns `target` exactly, every frame. There's no easing.

**Fix:** Use a small `t` for chasing behavior: `0.05` to `0.15` gives a satisfying deceleration. The closer to 0, the slower and softer the arrival.

---

### 6. Calling noiseSeed after the first noise() call doesn't reset past values

**Symptom:** Even after calling `noiseSeed(newSeed)`, the field looks the same.

**Cause:** `noiseSeed` works correctly — the field looks the same because you forgot to rebuild `field[][]` after reseeding. The angles are cached from the old seed.

**Fix:** Always rebuild the field immediately after calling `noiseSeed()`. In the pattern above, `reseed()` calls `buildField()` every time.

---

### 7. Particles spawn out of bounds and look up invalid grid cells

**Symptom:** JavaScript error: `Cannot read property '...' of undefined`, or particles teleport erratically.

**Cause:** Particle position goes slightly outside `[0, width]` or `[0, height]`, making `col` or `row` out of range for the `field` array.

**Fix:** Use `constrain()` before accessing the grid:
```js
let col = constrain(floor(p.x / CELL_SIZE), 0, cols - 1);
let row = constrain(floor(p.y / CELL_SIZE), 0, rows - 1);
```

---

### 8. Confusing degrees and radians

**Symptom:** Particles move in strange directions; sin/cos produce unexpected values; `atan2` output seems wrong.

**Cause:** p5 defaults to radians for all trig and noise-to-angle math. If you `angleMode(DEGREES)` somewhere, it affects `sin`, `cos`, `rotate`, and `atan2` globally.

**Fix:** Stick to radians for this sketch. Remove any `angleMode(DEGREES)` call. If you map noise to angles, map to `[0, TWO_PI]` (or a multiple), not `[0, 360]`.

---

## Terms Used

**Radian** — The natural unit of angle. One full rotation is `TWO_PI` radians (~6.28). A half rotation is `PI`. A quarter rotation is `HALF_PI`.

**sin / cos** — Trigonometric functions that decompose an angle into vertical and horizontal components, respectively. The pair `(cos(a), sin(a))` is always a unit vector in direction `a`.

**atan2(y, x)** — The inverse: given a vector, return its angle. Note: y argument comes first.

**Oscillation** — Periodic back-and-forth motion. `sin(t)` oscillates between -1 and 1 as `t` increases.

**Amplitude** — The maximum displacement of an oscillation from its center. In `sin(t) * A`, `A` is the amplitude.

**Frequency** — How fast an oscillation cycles. In `sin(t * f)`, `f` is the frequency factor.

**Perlin noise / `noise()`** — A smooth pseudorandom function invented by Ken Perlin. Inputs close together produce outputs close together, giving smooth gradients rather than jitter.

**`noiseDetail(lod, falloff)`** — Controls the octave count and falloff of the noise function, adjusting its roughness.

**`noiseSeed(n)`** — Seeds the Perlin noise function so it produces identical output for the same inputs across runs.

**`randomSeed(n)`** — Seeds p5's `random()` function for reproducibility.

**Noise scale** — The factor multiplied to coordinates before passing them to `noise()`. Smaller scale = smoother, more zoomed-out noise landscape.

**`map(value, inMin, inMax, outMin, outMax)`** — Linearly rescales `value` from the input range to the output range.

**`lerp(a, b, t)`** — Linear interpolation: returns the point `t` fraction of the way from `a` to `b`. `t` is in [0, 1].

**`lerpColor(c1, c2, t)`** — Same as lerp but for Color objects.

**Exponential easing / asymptotic lerp** — Applying `lerp(current, target, t)` each frame produces a motion that decelerates as it approaches the target, because each step closes a fixed fraction of the remaining distance.

**Flow field** — A 2D grid in which each cell stores a direction angle. Particles sample the cell they're in and travel in that direction, accumulating to reveal the field's structure as line art.

**`constrain(n, low, high)`** — Clamps `n` to the range `[low, high]`. Essential for safe array indexing when positions drift near the canvas edge.

**Attractor** — A region of a flow field where angles converge, causing particles to accumulate.

**Staggered lifespans** — Initializing particles with random ages so they don't all die and respawn simultaneously.

---

## Going Deeper

You now hold the vocabulary of organic motion. The natural extensions from here:

**Combine trig and noise.** Rotate the noise angle by a trig offset: `angle = fieldAngle + sin(frameCount * 0.01) * 0.3`. The trig adds global pulsing on top of the noise's local variation — your field breathes.

**3D noise for time.** Replace the 2D field rebuild with `noise(col * scale, row * scale, t)` where `t` grows slowly. The field evolves over time without discontinuous jumps. This is the canonical animated flow field.

**Curl noise.** Instead of reading one noise value per cell, read four nearby values and compute their spatial derivative. The resulting vector field has zero divergence — particles loop and swirl without piling up. This is the fluid simulation trick.

**Easing libraries.** Robert Penner's easing equations (ease-in-quad, ease-out-cubic, ease-in-out-elastic, and so on) are the standard vocabulary for UI and animation polish. They're all functions that take `t` in [0, 1] and return a shaped `t`. They're worth having in your toolkit alongside lerp.

**Export.** Lesson 9 covers saving frames and compositing them into video, and saving at higher resolution for print. Your flow field output is a natural first piece to export — the static image format suits it perfectly.

The next rung — **Lesson 8: Images, Pixels, and Offscreen Buffers** — treats images as data. You will read the raw pixel array of a source image and use the pixel colors to steer or color your particles. Imagine a flow field where particle hue comes from an underlying photograph, or where particles are only spawned on the bright regions of a face. The bridge from this lesson is that you already know how to steer a particle with an angle and color it from a value — in L08 the angle and color come from image pixels instead of from noise.
