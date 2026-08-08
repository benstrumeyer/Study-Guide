# Vectors and Particle Systems
> **Vector math as the language of motion**: Replace scattered x/y variables with p5.Vector, then multiply that pattern across hundreds of independent objects.

**Tier:** Intermediate  ·  **Lesson handle:** Build a particle system: an emitter spawns particles with velocity vectors, gravity pulls them down, they fade via alpha and are removed when dead — sustaining hundreds of live particles via an array of Particle objects.

---

## Intuition

Imagine a fireworks shell bursting in the sky. Hundreds of sparks shoot outward in every direction, each one moving independently. Every spark has a position (where it is right now), a velocity (which direction it is heading and how fast), and the invisible hand of gravity pulling it relentlessly downward. As the seconds pass each spark slows, curves into an arc, dims, and winks out.

You could try to track all of this with separate variables — `spark1X`, `spark1Y`, `spark1SpeedX`, `spark1SpeedY`, `spark2X`, `spark2Y`... — and you would be defeated before you had ten sparks, never mind two hundred.

The upgrade is **vector math**. A vector bundles both components of a direction-plus-magnitude into one value: `position` is one vector, `velocity` is one vector, `acceleration` is one vector. Advancing a particle by one frame then becomes one line: `position.add(velocity)`. Adding gravity is one more line: `velocity.add(gravity)`. The math is the same for one particle or a thousand; you just loop over an array.

That is the whole lesson. Two ideas, combined:

1. **p5.Vector** — a pair of numbers that behaves like a mathematical arrow, with operations like add, scale, normalize, and limit built in.
2. **Array of objects** — a class describes what one particle knows and can do; a plain JavaScript array holds as many instances as you need; a `for` loop runs them all.

Put these together and you have the workhorse pattern behind every generative motion sketch you will ever write: fountains, smoke, flocking birds, starfields, explosions, magic spells.

---

## What's actually happening

### Vectors as arrows

A 2-D vector is just two numbers — an x component and a y component — but thinking of it as an **arrow** rather than a coordinate gives you the right mental model. The arrow has a direction and a length (called its **magnitude**). Adding two arrows means placing the tail of the second at the tip of the first and drawing the resultant from origin to tip. Multiplying an arrow by a scalar stretches or shrinks it without changing direction.

p5 wraps this in `p5.Vector`. The canonical constructor is:

```js
let v = createVector(x, y);
```

`createVector` is a p5 sketch-level function. You can also write `new p5.Vector(x, y)` in instance mode; inside a normal sketch `createVector` is the idiomatic form.

### The kinematic update loop

Classical point mechanics says:

```
acceleration → velocity → position
```

Each frame:
1. Apply any **forces** to acceleration (or add them directly to velocity for simpler sketches).
2. Add acceleration to velocity: `velocity.add(acceleration)`.
3. Add velocity to position: `position.add(velocity)`.
4. Reset per-frame acceleration to zero (so forces don't accumulate incorrectly between frames).

This is **Euler integration** — not perfectly accurate for long simulations, but plenty good for interactive art. The slight inaccuracy is invisible to the eye when your frame rate is 30 or 60 fps.

### Force as a vector

A **force** is just a vector you add to acceleration. Gravity is always `createVector(0, 0.2)` (small positive y because p5's y axis points down). Wind might be `createVector(0.05, 0)`. Friction is a force opposing velocity: take the velocity, normalize it, reverse it, scale by a friction coefficient, add.

The power of modeling forces as vectors is that they compose linearly: apply ten different forces in a single frame by adding ten vectors. Your particle does not need to know how many forces exist; it just accumulates them.

### Key p5.Vector methods

| Method | What it does |
|---|---|
| `v.add(other)` | Adds `other` to `v` in place. Also available as `p5.Vector.add(a, b)` (returns new vector, leaves inputs untouched). |
| `v.sub(other)` | Subtracts. |
| `v.mult(scalar)` | Scales magnitude in place. |
| `v.div(scalar)` | Shrinks. |
| `v.mag()` | Returns the scalar magnitude (length). |
| `v.normalize()` | Sets magnitude to 1, preserving direction. |
| `v.setMag(n)` | Convenience: normalize then mult(n). |
| `v.limit(max)` | Caps magnitude at `max` without changing direction. |
| `v.copy()` | Returns a new vector with the same components (important — assignment copies the reference, not the value). |
| `p5.Vector.random2D()` | Returns a unit vector pointing in a uniformly random direction — perfect for particle initial velocities. |

### The Particle class pattern

JavaScript classes let you describe one particle completely:

```js
class Particle {
  constructor(x, y) { ... }  // born here, given initial velocity
  update() { ... }           // physics step
  display() { ... }          // draw step
  isDead() { ... }           // culling predicate
}
```

The sketch holds an array of these and processes them each frame:

```js
for (let i = particles.length - 1; i >= 0; i--) {
  particles[i].update();
  particles[i].display();
  if (particles[i].isDead()) {
    particles.splice(i, 1);  // remove dead particle
  }
}
```

Iterating **backwards** and splicing by index is the standard idiom. Iterating forwards and splicing shifts indices, causing elements to be skipped.

### Spawning and culling

Each frame the **emitter** pushes one or more new `Particle` objects onto the array. Each particle has a **lifespan** — typically a number that starts at 255 and decrements each frame. When lifespan reaches zero (or a particle flies off screen), `isDead()` returns true and the sketch removes it. Population equilibrates: birth rate equals death rate, sustaining a steady cloud of live particles without the array growing forever.

```mermaid
stateDiagram-v2
    [*] --> Spawned: emitter creates particle
    Spawned --> Alive: pushed into array
    Alive --> Alive: update() + display() each frame
    Alive --> Dead: lifespan <= 0 or off-canvas
    Dead --> [*]: spliced out of array
```
*Each particle is in exactly one state at a time; culling removes it from the array once it goes Dead.*

---

## The workflow (copy this)

1. **Create `p5.Vector` values** for position and velocity instead of separate x/y variables. Run a tiny sketch: draw a circle at a position vector, add a velocity vector each frame, watch it drift.

2. **Add acceleration and a force.** Create a `gravity` vector. Each frame: `velocity.add(gravity)`, then `position.add(velocity)`. Observe the parabolic arc.

3. **Add limiting and bounding.** Use `velocity.limit(maxSpeed)` to cap terminal velocity. Bounce off walls or wrap around using modular arithmetic on `position.x` and `position.y`.

4. **Write the Particle class.** Give it `position`, `velocity`, `acceleration`, and `lifespan` fields. Implement `update()` (apply gravity, integrate, decrement lifespan), `display()` (draw with `alpha = lifespan`), and `isDead()` (`lifespan <= 0`).

5. **Build the emitter loop.** Declare `let particles = []` in the sketch. Each frame of `draw()`: push a new `Particle`, then loop backwards over the array calling `update()`, `display()`, and splicing dead ones.

6. **Tune and stylize.** Vary initial speed, spread angle, gravity strength, spawn rate, shape, color. Add wind. Make lifespan dependent on initial speed so fast sparks die young.

---

## Produce the artifact

Below is a complete, runnable particle system. Copy it into the p5.js web editor or a local HTML file. Read every comment; each line maps to a concept from this lesson.

```js
// ─── SKETCH GLOBALS ────────────────────────────────────────────────────────
let particles = [];            // the live population
let gravity;                   // a shared force vector

function setup() {
  createCanvas(600, 400);
  // Create gravity once; every particle will add() a copy of it each frame.
  // y is positive because p5's y-axis points downward.
  gravity = createVector(0, 0.15);
  colorMode(HSB, 360, 100, 100, 100); // HSB makes color-fading easy
}

function draw() {
  // Semi-transparent background creates a motion-trail effect.
  // Try background(0, 0, 10) for a hard clear instead.
  background(0, 0, 10, 40);

  // Spawn 3 new particles per frame from wherever the mouse is.
  // Using mouseX/mouseY makes the emitter interactive (Lesson 4 pattern).
  for (let i = 0; i < 3; i++) {
    particles.push(new Particle(mouseX, mouseY));
  }

  // Process the population — iterate BACKWARDS so splice doesn't skip indices.
  for (let i = particles.length - 1; i >= 0; i--) {
    particles[i].applyForce(gravity);   // push gravity onto this particle
    particles[i].update();              // integrate velocity into position
    particles[i].display();            // draw
    if (particles[i].isDead()) {
      particles.splice(i, 1);          // cull dead particles
    }
  }

  // HUD: show live count so you can reason about performance.
  fill(0, 0, 100);
  noStroke();
  textSize(12);
  text(`particles: ${particles.length}`, 10, 20);
}

// ─── PARTICLE CLASS ─────────────────────────────────────────────────────────
class Particle {
  constructor(x, y) {
    // Born at the emitter position.
    this.position = createVector(x, y);

    // Random initial velocity: random direction, random speed in [1, 4].
    // p5.Vector.random2D() gives a unit vector; setMag() scales it.
    this.velocity = p5.Vector.random2D();
    this.velocity.setMag(random(1, 4));

    // Acceleration starts zeroed. Forces accumulate here each frame,
    // then we reset it after integration so forces don't snowball.
    this.acceleration = createVector(0, 0);

    // Lifespan doubles as the alpha channel (0–100 in HSB 100-range).
    this.lifespan = 100;

    // Each particle picks a hue at birth so the cloud has color variety.
    this.hue = random(360);
  }

  // Accept any force vector and accumulate it into acceleration.
  // Called once per force per frame — you can call this as many times
  // as you have forces before calling update().
  applyForce(force) {
    // Add a COPY of the force, not the force itself, so callers can
    // reuse the same gravity vector across many particles safely.
    this.acceleration.add(force);
  }

  // Physics integration step.
  update() {
    this.velocity.add(this.acceleration);   // acc → vel
    this.velocity.limit(8);                // cap terminal speed
    this.position.add(this.velocity);       // vel → pos
    this.acceleration.mult(0);             // reset acc for next frame
    this.lifespan -= 1.5;                  // age the particle
  }

  // Draw step — keep visuals separate from physics.
  display() {
    // Map lifespan (100→0) to alpha (100→0).
    let alpha = this.lifespan;
    // Size shrinks as the particle ages.
    let sz = map(this.lifespan, 0, 100, 0, 12);

    noStroke();
    fill(this.hue, 80, 100, alpha);
    ellipse(this.position.x, this.position.y, sz, sz);
  }

  // Returns true when the particle should be removed.
  isDead() {
    return this.lifespan <= 0;
  }
}
```

### Checkpoint: what you should see

Move your mouse over the canvas. A continuous stream of colored dots erupts from the cursor, arcs downward under gravity, fades as each particle ages, and disappears — while the particle count shown in the top-left stays roughly stable around 200 (spawn rate 3/frame × ~70 frames of life ≈ 210). That steady state is the population equilibrium you designed by pairing birth rate with lifespan.

### Extend it: wind

Add wind that pulses with a sine wave:

```js
// Inside draw(), before the particle loop:
let windX = sin(frameCount * 0.02) * 0.08;
let wind = createVector(windX, 0);
particles[i].applyForce(wind);   // call inside the loop, per particle
```

Because `applyForce` accepts any vector, adding a second force requires zero changes to the Particle class.

### Extend it: burst on click

```js
function mousePressed() {
  for (let i = 0; i < 80; i++) {
    particles.push(new Particle(mouseX, mouseY));
  }
}
```

One hundred new particles in one event — the population spike drains away naturally as they age out.

### Extend it: different emitter shapes

Spawn along a line:

```js
// In draw():
let emitX = random(50, width - 50);
particles.push(new Particle(emitX, height - 20));
```

Spawn in a ring (uses `cos`/`sin` from Lesson 7 territory, but you can preview it now):

```js
let angle = random(TWO_PI);
let r = 80;
let ex = width / 2 + cos(angle) * r;
let ey = height / 2 + sin(angle) * r;
particles.push(new Particle(ex, ey));
```

---

## Pitfalls

### 1. Mutating the shared force vector

**Problem:** You pass the same `gravity` vector into every particle's `applyForce`, but inside `applyForce` you call `this.acceleration.add(force)` — that is fine. The bug happens when someone writes `this.acceleration.add(force.mult(0))` to reset — that mutates `force` itself, zeroing gravity for every subsequent particle this frame.

**Fix:** Never modify the vector passed into `applyForce`. If you need to scale a force per particle, scale a copy: `let scaled = p5.Vector.mult(force, factor);`.

### 2. Assigning vectors by reference

```js
// BUG: both particles share the same position object
let a = createVector(10, 20);
let b = a;           // b is an alias, not a copy
b.x = 99;           // this also changes a.x
```

**Fix:** Always use `.copy()` when you want an independent vector: `let b = a.copy();`. This bites hardest in constructors: if you pass a position vector in and store it directly, the caller retaining that vector and mutating it will teleport your particle.

### 3. Iterating forwards while splicing

```js
// BUG: skips the element after every splice
for (let i = 0; i < particles.length; i++) {
  if (particles[i].isDead()) {
    particles.splice(i, 1);  // element at i+1 slides into i, then i++ skips it
  }
}
```

**Fix:** Always iterate backwards when splicing by index (`for (let i = particles.length - 1; i >= 0; i--)`), or filter into a new array: `particles = particles.filter(p => !p.isDead())`. The filter approach is clean but allocates a new array every frame — fine for hundreds of particles, something to be aware of for tens of thousands.

### 4. Forgetting to reset acceleration

If you add gravity to acceleration each frame without resetting it, acceleration grows without bound: after 60 frames your particles are moving at 60× gravity speed. The fix is one line at the end of `update()`: `this.acceleration.mult(0)`. This is why the standard kinematic model is "forces → acceleration (reset each frame) → velocity → position."

### 5. Unbounded population growth

If `isDead()` never returns true — or if your spawn rate is so high that birth always exceeds death — the array grows until the browser chokes.

**Fix:** Always verify that lifespan reaches zero (log it or draw it to the screen during debugging). Add a hard cap if you need one: `if (particles.length < 500) particles.push(new Particle(...))`.

### 6. Off-screen particles not culled

A particle that drifts off screen is not visible but still processed every frame. For long-running sketches this leaks performance.

**Fix:** Extend `isDead()` to also return true when the particle is well outside the canvas bounds:

```js
isDead() {
  return this.lifespan <= 0
    || this.position.x < -50
    || this.position.x > width + 50
    || this.position.y > height + 50;
}
```

### 7. `p5.Vector.random2D()` vs `createVector(random(-1,1), random(-1,1))`

The second form does not produce a uniform random direction — it favors diagonal directions because the x and y components are independently uniform, making the resulting vector more likely to point toward corners of the unit square than toward cardinal directions. `p5.Vector.random2D()` picks a uniformly random angle and places the tip exactly on the unit circle.

---

## Terms used

**Vector** — A mathematical object with both magnitude and direction, represented in 2-D as an (x, y) pair. In p5, embodied by the `p5.Vector` class.

**Magnitude** — The length of a vector, computed as `sqrt(x² + y²)`. Returned by `v.mag()`.

**Normalize** — Scale a vector so its magnitude becomes 1 (a unit vector), preserving direction. `v.normalize()`.

**setMag(n)** — Convenience shorthand for normalize then scale: sets magnitude to exactly n.

**limit(max)** — Clamp a vector's magnitude to at most `max` without changing direction. Useful for terminal velocity.

**p5.Vector.random2D()** — Static method returning a unit vector pointing in a uniformly random 2-D direction.

**Position / Velocity / Acceleration** — The three kinematic quantities. Each is a vector. Velocity is the frame-to-frame change in position; acceleration is the frame-to-frame change in velocity.

**Force** — Any vector added to acceleration (or velocity, in simplified models) to influence motion. Examples: gravity, wind, friction.

**Euler integration** — The simple numerical method of advancing state one timestep at a time: add acceleration to velocity, add velocity to position. Sufficient accuracy for visual art.

**Emitter** — The origin point (or region) from which new particles are spawned each frame.

**Lifespan** — A scalar value on each particle, decremented each frame, used both to trigger culling (when it reaches zero) and to drive visual fading (mapped to alpha).

**Particle class** — A JavaScript class encapsulating a single particle's state (`position`, `velocity`, `acceleration`, `lifespan`) and behavior (`applyForce`, `update`, `display`, `isDead`).

**Array of objects pattern** — Keeping many independent entities in a single JavaScript array and operating on all of them with a loop. The workhorse pattern for generative motion in p5.

**Population equilibrium** — The steady state where birth rate (new particles per frame) equals death rate (particles dying per frame), keeping array size stable.

**Culling** — Removing dead particles from the array to prevent unbounded memory growth. Typically done by iterating backwards and splicing, or by filtering.

**Static vector methods** — Methods called on the class itself rather than an instance, returning a new vector and leaving inputs unchanged: `p5.Vector.add(a, b)`, `p5.Vector.mult(v, s)`, etc. Essential when you do not want to mutate the operands.

---

## Going deeper

You now have the atom (one particle with vector physics) and the molecule (an array of atoms). The next rung of the curriculum turns this raw machinery into expressive, organic-feeling motion.

**Immediately useful extensions to try before moving on:**

- **Friction as a force:** Each frame, apply a force equal to `velocity.copy().normalize().mult(-frictionCoeff)`. Watch particles coast to a stop rather than flying forever.
- **Attraction / repulsion:** Compute a vector from particle to mouse with `p5.Vector.sub(mousePos, this.position)`, set its magnitude to a small constant, and add it as a force. Particles will orbit the mouse.
- **Particle–particle interaction (basic):** Iterate every pair, compute separation distance, apply repulsion if below a threshold. This is O(n²) — you will feel it at a few thousand particles, which is a preview of why Lesson 10 covers performance.

**Going further into forces:**

Daniel Shiffman's *The Nature of Code* (free online at natureofcode.com) is the definitive treatment of everything introduced here, covering springs, oscillators, cellular automata, and steering behaviors — all built on the same `p5.Vector` foundation you just learned.

**Bridge to Lesson 7 (The Motion Toolkit):**

The particle system you built uses uniform random initial velocities. That produces visually noisy, "explode-in-all-directions" motion. Lesson 7 introduces **Perlin noise** — a smooth, correlated random function — and **trigonometry** for targeting and rhythm. Replace `p5.Vector.random2D()` with a noise-driven angle and your emitter suddenly breathes instead of explodes. That is the next rung: same array-of-particles skeleton, much richer math driving the motion.
