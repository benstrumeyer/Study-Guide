# Performance and Architecting a Large Sketch
> **Operate at architect level**: keep a complex sketch fast and maintainable by profiling its frame budget, eliminating per-frame waste, and organizing code with instance mode, classes, and a state machine.

**Tier:** Master  ·  **Lesson handle:** Refactor a sprawling single-file sketch into instance mode with scene/state-machine architecture and a parameter panel, then profile and optimize it to hold target frame rate under heavy load (document the before/after frame budget).

---

## Intuition

Think of your sketch as a live theatrical production. Every 16 milliseconds — roughly 60 times per second — the stage manager calls "action," and every performer on stage must do their job before the curtain drops again. If even one performer is slow, the whole show stutters. The audience sees a drop in frame rate; the immersion breaks.

In a small sketch with five moving circles, the stage is tiny and nobody gets in each other's way. But as you add scenes, particles, image effects, sound reactivity, and a parameter panel, the cast explodes. Suddenly you have 200 performers all blocking each other backstage, doing redundant costume changes every take, and passing messages through a single shared bulletin board (global variables). Chaos.

Architecting a large sketch is the art of running a professional production: give every performer a clear role (classes), organize the show into distinct acts (state machine), do costume changes in the dressing room before the curtain rises (offscreen buffers), hire fewer extras (object pooling), and keep the stage manager's checklist short (minimize per-frame work). When the show still stutters after all that, you call in the lighting crew with their specialized rigs (WEBGL, shaders).

This lesson teaches you to think like the production director, not just a performer.

---

## What's Actually Happening

### The frame budget

At 60 fps the browser gives you about 16.67 ms per frame. At 30 fps, 33.33 ms. p5's `draw()` must complete — including all JavaScript execution, canvas compositing, and browser paint — within that window. Miss it and the browser queues the next frame late; miss repeatedly and you drop to 30 fps, then 15, then an unresponsive slide show.

The browser's rendering pipeline looks like:
```
JS (your draw()) → Style recalc → Layout → Paint → Composite → GPU display
```
You control only the first step. The rest is mostly free, but large canvas operations can inflate Paint and Composite. Your frame budget is therefore slightly less than 16 ms in practice; treat 12–14 ms as your ceiling.

### Where time actually goes

Per-frame cost comes from three sources:

1. **Computation** — JavaScript logic: loops, math, object creation, garbage collection.
2. **Canvas API calls** — Each `fill()`, `stroke()`, `ellipse()`, etc. is a call to a C++ drawing backend. The call overhead itself is real even if you're drawing nothing visible.
3. **Pixel-level operations** — `loadPixels()` / `updatePixels()`, image filters, and `get()` are the slowest. They stall the GPU pipeline and copy memory between CPU and GPU.

### Per-frame allocation and the garbage collector

Every time you write `let v = createVector(x, y)` inside `draw()`, JavaScript allocates a new object on the heap. Do this 500 times per frame and the garbage collector (GC) runs frequently, pausing your sketch for milliseconds at a time — the dreaded "GC stutter." The fix is to allocate once (outside `draw()`) and reuse.

### Caching to `createGraphics`

`createGraphics(w, h)` returns a `p5.Graphics` object — an offscreen canvas with its own full p5 drawing API. You can draw something expensive onto it once (or only when it changes), then stamp it onto the main canvas with `image(pg, 0, 0)` each frame. Stamping a pre-rendered buffer is a single GPU texture copy — far cheaper than re-drawing dozens of shapes.

### Instance mode vs. global mode

p5's default (global) mode pollutes the global `window` object with every p5 function (`setup`, `draw`, `mouseX`, `noise`, etc.). This works fine for a single sketch on a blank page, but causes conflicts when:
- You embed multiple sketches on one page.
- Your project uses other libraries that define names like `random` or `width`.
- You want to import p5 as a module in a bundler (Vite, webpack, etc.).

Instance mode wraps everything in a constructor function:
```js
const sketch = (p) => {
  p.setup = () => { p.createCanvas(800, 600); };
  p.draw  = () => { p.background(0); };
};
new p5(sketch, containerElement);
```
Now `p` is a local variable. You can create multiple independent sketches and they never collide.

### State machines

A large sketch usually has distinct phases: a loading screen, a menu, several "scene" types, a pause overlay, and an end screen. Without structure, you end up with sprawling `if/else` chains gating every draw call. A **finite state machine (FSM)** codifies the phases:

- A finite set of named states (`LOADING`, `MENU`, `PLAYING`, `PAUSED`, `RESULTS`).
- Explicit transitions triggered by events (`startGame()`, `pause()`, `reset()`).
- Each state owns its `update()` and `draw()` methods.

The main `draw()` loop shrinks to:
```js
p.draw = () => {
  p.background(0);
  currentScene.update(p);
  currentScene.draw(p);
};
```

```mermaid
stateDiagram-v2
    [*] --> Menu
    Menu --> Playing: click or SPACE
    Playing --> Paused: press P
    Paused --> Playing: press P
    Playing --> Menu: press M
```
*The SceneManager keeps exactly one scene active; a transition calls exit() on the old scene and enter() on the new one.*

### When p5 is the bottleneck

p5 is a teaching-friendly wrapper around the Canvas 2D API (and optionally WebGL). Its abstractions have cost. If you profile and find most time is spent inside p5 internals — not your code — it may be time to:
- Switch to `WEBGL` mode and write GLSL shaders for per-pixel effects.
- Drop to raw `canvas.getContext('2d')` calls for hot paths.
- Move heavy computation to a Web Worker.
- Use a dedicated library (Three.js, PixiJS) for 3D or GPU-accelerated 2D.

These are escape hatches, not first resorts. Profile first.

---

## The Workflow (copy this)

### Phase 1 — Profile first, optimize second

**Step 1: Establish a baseline.** Open Chrome DevTools → Performance tab. Record 5 seconds of your sketch running under load (many particles, active transitions, whatever stresses it). Look at:
- The flame chart: which functions consume the most time?
- The FPS counter at the top: where do drops occur?
- GC events (gray wedges): are they frequent?

**Step 2: Add an in-sketch frame timer.** Drop this at the top of `draw()`:
```js
const t0 = performance.now();
// ... rest of draw ...
const frameMs = performance.now() - t0;
// display frameMs in a corner or console.log periodically
```
This tells you per-frame cost without DevTools overhead.

**Step 3: Comment out sections.** Isolate expensive subsystems by temporarily disabling them. If commenting out the particle system drops frame time from 22 ms to 8 ms, that's your target.

### Phase 2 — Eliminate per-frame allocation

**Step 4: Audit `draw()` for `new` and object literals.** Every `new p5.Vector(...)`, `createVector(...)`, `[]`, `{}` inside `draw()` is a potential GC source. Move allocations outside:

```js
// Bad — allocates every frame
p.draw = () => {
  let dir = p5.Vector.fromAngle(angle);
  // ...
};

// Good — allocate once, reuse
let dir; // declared outside
p.setup = () => { dir = p5.Vector.fromAngle(0); };
p.draw  = () => {
  dir = p5.Vector.fromAngle(angle); // still creates — but see below
};

// Best — mutate in place
let dir;
p.setup = () => { dir = p.createVector(1, 0); };
p.draw  = () => {
  dir.set(Math.cos(angle), Math.sin(angle)); // no allocation
};
```

**Step 5: Pool objects.** For entities that are frequently created and destroyed (bullets, sparks, debris), maintain a pool:
```js
class ParticlePool {
  constructor(size) {
    this.pool = Array.from({ length: size }, () => new Particle());
    this.active = [];
  }
  acquire() {
    const p = this.pool.pop() || new Particle(); // fallback if pool empty
    this.active.push(p);
    return p;
  }
  release(particle) {
    particle.reset();
    this.pool.push(particle);
    this.active.splice(this.active.indexOf(particle), 1);
  }
  update() {
    for (let i = this.active.length - 1; i >= 0; i--) {
      this.active[i].update();
      if (this.active[i].isDead()) this.release(this.active[i]);
    }
  }
}
```
Note the reverse iteration when splicing — always iterate backward when removing elements in-place.

### Phase 3 — Cache to offscreen buffers

**Step 6: Identify what doesn't change every frame.** Background gradients, grid lines, static UI chrome, pre-computed noise textures — these are perfect candidates for `createGraphics`.

```js
let bgBuffer;
p.setup = () => {
  bgBuffer = p.createGraphics(p.width, p.height);
  drawBackgroundOnce(bgBuffer); // expensive gradient, drawn once
};
p.draw = () => {
  p.image(bgBuffer, 0, 0); // cheap texture copy each frame
  // draw dynamic elements on top
};
```

**Step 7: Invalidate the cache only when needed.** If your background responds to a parameter that changes rarely (e.g., a color picker), add a dirty flag:
```js
let bgDirty = true;
// when color changes: bgDirty = true;
p.draw = () => {
  if (bgDirty) { drawBackgroundOnce(bgBuffer); bgDirty = false; }
  p.image(bgBuffer, 0, 0);
};
```

**Step 8: Avoid `loadPixels` / `updatePixels` inside `draw()` unless unavoidable.** If you must do pixel manipulation, consider doing it every N frames instead of every frame, or do it in a Web Worker and transfer the result.

### Phase 4 — Convert to instance mode

**Step 9: Wrap the sketch.** Replace the global `setup` / `draw` / etc. with:
```js
const mySketch = (p) => {
  // all your variables declared here — they are now closure-scoped
  let particles = [];
  let pg;

  p.setup = () => {
    p.createCanvas(800, 600);
    pg = p.createGraphics(800, 600);
  };

  p.draw = () => {
    p.background(0);
    // ...
  };

  p.mousePressed = () => {
    // ...
  };
};

new p5(mySketch, document.getElementById('canvas-container'));
```

**Step 10: Mount multiple sketches if needed.** Because everything is closure-scoped, a second sketch is just:
```js
new p5(anotherSketch, document.getElementById('second-container'));
```
No collisions. Each `p` is its own universe.

### Phase 5 — Wire up the state machine

**Step 11: Define scene classes.** Each scene exposes a consistent interface:
```js
class Scene {
  enter(p) {}   // called once when transitioning IN
  exit(p) {}    // called once when transitioning OUT
  update(p) {}  // called every frame
  draw(p) {}    // called every frame after update
}
```

**Step 12: Build the scene manager.** Keep it minimal:
```js
class SceneManager {
  constructor() { this.current = null; }
  go(scene, p) {
    if (this.current) this.current.exit(p);
    this.current = scene;
    this.current.enter(p);
  }
  update(p) { if (this.current) this.current.update(p); }
  draw(p)   { if (this.current) this.current.draw(p); }
}
```

**Step 13: Trigger transitions from events, not from `draw()`.** Scenes signal the manager when they're done; the manager switches state. `draw()` never needs to know what scene is running.

### Phase 6 — Add a parameter panel

**Step 14: Collect tunable values into one object.** Having all parameters in one place means you can serialize them (JSON.stringify for sharing a configuration) and build a UI over them systematically:
```js
const CONFIG = {
  particleCount: 300,
  speed:          2.0,
  noiseScale:     0.003,
  trailAlpha:      40,
  colorSaturation: 80,
};
```

**Step 15: Build a minimal in-sketch slider panel** or use a library like `lil-gui` (formerly `dat.GUI`). For a pure-p5 approach, a slider is just a few lines that read `mouseX` against a rectangle — but lil-gui gives you a professional panel in under 10 lines and lives outside the canvas DOM, so it never interferes with canvas events. Check the current lil-gui docs for the exact API; the pattern is stable but version details shift.

```js
const gui = new lil.GUI();
gui.add(CONFIG, 'particleCount', 0, 1000, 10);
gui.add(CONFIG, 'speed', 0.1, 5);
gui.addColor(CONFIG, 'trailColor');
```

### Phase 7 — Document the before/after

**Step 16: Record your frame budget at each milestone.** A table like this turns invisible progress into a tangible deliverable:

| Milestone | Avg frame time | P95 frame time | Notes |
|---|---|---|---|
| Baseline (monolithic) | 28 ms | 45 ms | GC spikes visible |
| After object pooling | 19 ms | 28 ms | GC events rare |
| After buffer caching | 11 ms | 16 ms | Background now free |
| After draw-call culling | 8 ms | 11 ms | Off-screen particles skipped |

---

## Produce the Artifact

Below is a skeleton of the fully-refactored sketch. Fill in the scene logic with your own content; the architecture is what matters here.

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
  <title>L10 Refactored Sketch</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
  <!-- optional: <script src="https://cdn.jsdelivr.net/npm/lil-gui@latest"></script> -->
</head>
<body>
  <div id="sketch-container"></div>
  <script src="sketch.js"></script>
</body>
</html>
```

```js
// sketch.js  —  Instance mode, state machine, object pool, buffer cache

// ─── CONFIG ──────────────────────────────────────────────────────────────────
const CONFIG = {
  particleCount: 500,
  speed:          1.5,
  noiseScale:     0.004,
  trailAlpha:      30,
};

// ─── PARTICLE ────────────────────────────────────────────────────────────────
class Particle {
  constructor() { this.pos = null; this.vel = null; this.alive = false; }

  reset(p) {
    if (!this.pos) this.pos = p.createVector(0, 0);
    if (!this.vel) this.vel = p.createVector(0, 0);
    this.pos.set(p.random(p.width), p.random(p.height));
    this.vel.set(0, 0);
    this.alive = true;
    this.life  = p.random(120, 300);
  }

  update(p) {
    const angle = p.noise(
      this.pos.x * CONFIG.noiseScale,
      this.pos.y * CONFIG.noiseScale,
      p.frameCount * 0.003
    ) * p.TWO_PI * 2;

    // reuse vel — no allocation
    this.vel.set(Math.cos(angle), Math.sin(angle));
    this.vel.mult(CONFIG.speed);
    this.pos.add(this.vel);

    this.life--;
    if (this.life <= 0 ||
        this.pos.x < 0 || this.pos.x > p.width ||
        this.pos.y < 0 || this.pos.y > p.height) {
      this.alive = false;
    }
  }

  draw(p) {
    p.point(this.pos.x, this.pos.y);
  }
}

// ─── PARTICLE POOL ───────────────────────────────────────────────────────────
class ParticlePool {
  constructor(size) {
    this.pool   = Array.from({ length: size }, () => new Particle());
    this.active = [];
  }

  spawn(p) {
    const particle = this.pool.pop() || new Particle();
    particle.reset(p);
    this.active.push(particle);
  }

  update(p) {
    for (let i = this.active.length - 1; i >= 0; i--) {
      this.active[i].update(p);
      if (!this.active[i].alive) {
        this.pool.push(this.active[i]);
        this.active.splice(i, 1);
      }
    }
  }

  draw(p) {
    p.stroke(255, 180);
    p.strokeWeight(1.5);
    for (const particle of this.active) particle.draw(p);
  }
}

// ─── SCENE BASE ──────────────────────────────────────────────────────────────
class Scene {
  enter(p) {}
  exit(p)  {}
  update(p) {}
  draw(p)  {}
  keyPressed(p) {}
  mousePressed(p) {}
}

// ─── MENU SCENE ──────────────────────────────────────────────────────────────
class MenuScene extends Scene {
  constructor(manager) { super(); this.manager = manager; }

  draw(p) {
    p.background(10, 10, 30);
    p.fill(255);
    p.noStroke();
    p.textAlign(p.CENTER, p.CENTER);
    p.textSize(48);
    p.text('Flow Field', p.width / 2, p.height / 2 - 40);
    p.textSize(20);
    p.fill(180);
    p.text('Press SPACE or click to start', p.width / 2, p.height / 2 + 20);
  }

  keyPressed(p) {
    if (p.key === ' ') this.manager.go(this.manager.scenes.playing, p);
  }

  mousePressed(p) {
    this.manager.go(this.manager.scenes.playing, p);
  }
}

// ─── PLAYING SCENE ───────────────────────────────────────────────────────────
class PlayingScene extends Scene {
  constructor(manager) {
    super();
    this.manager = manager;
    this.pool    = null;
    this.trail   = null; // offscreen trail buffer
  }

  enter(p) {
    this.pool  = new ParticlePool(CONFIG.particleCount + 100);
    this.trail = p.createGraphics(p.width, p.height);
    this.trail.background(0);

    // pre-spawn particles
    for (let i = 0; i < CONFIG.particleCount; i++) this.pool.spawn(p);
  }

  exit(p) {
    // release the offscreen buffer memory
    if (this.trail) { this.trail.remove(); this.trail = null; }
  }

  update(p) {
    // replenish dead particles
    while (this.pool.active.length < CONFIG.particleCount) this.pool.spawn(p);
    this.pool.update(p);
  }

  draw(p) {
    // fade the trail buffer instead of clearing it — creates persistence
    this.trail.noStroke();
    this.trail.fill(0, CONFIG.trailAlpha);
    this.trail.rect(0, 0, p.width, p.height);

    // draw particles onto the trail buffer
    this.pool.draw(this.trail);

    // stamp trail buffer onto main canvas — one GPU copy
    p.image(this.trail, 0, 0);

    // HUD on top
    p.fill(255);
    p.noStroke();
    p.textSize(12);
    p.textAlign(p.LEFT, p.TOP);
    p.text(`particles: ${this.pool.active.length}  |  fps: ${p.frameRate().toFixed(1)}`, 10, 10);
    p.text('P = pause  |  R = reset  |  M = menu', 10, 28);
  }

  keyPressed(p) {
    if (p.key === 'p' || p.key === 'P') this.manager.go(this.manager.scenes.paused, p);
    if (p.key === 'r' || p.key === 'R') { this.exit(p); this.enter(p); }
    if (p.key === 'm' || p.key === 'M') this.manager.go(this.manager.scenes.menu, p);
  }
}

// ─── PAUSED SCENE ────────────────────────────────────────────────────────────
class PausedScene extends Scene {
  constructor(manager) { super(); this.manager = manager; this.snapshot = null; }

  enter(p) {
    // capture the current canvas as a snapshot
    this.snapshot = p.get();
  }

  exit(p) {
    if (this.snapshot) { this.snapshot.remove(); this.snapshot = null; }
  }

  draw(p) {
    if (this.snapshot) p.image(this.snapshot, 0, 0);
    p.fill(0, 0, 0, 140);
    p.noStroke();
    p.rect(0, 0, p.width, p.height);
    p.fill(255);
    p.textAlign(p.CENTER, p.CENTER);
    p.textSize(40);
    p.text('PAUSED', p.width / 2, p.height / 2);
    p.textSize(18);
    p.fill(200);
    p.text('Press P to resume', p.width / 2, p.height / 2 + 50);
  }

  keyPressed(p) {
    if (p.key === 'p' || p.key === 'P') this.manager.go(this.manager.scenes.playing, p);
  }
}

// ─── SCENE MANAGER ───────────────────────────────────────────────────────────
class SceneManager {
  constructor() { this.current = null; this.scenes = {}; }

  register(name, scene) { this.scenes[name] = scene; }

  go(scene, p) {
    if (this.current) this.current.exit(p);
    this.current = scene;
    this.current.enter(p);
  }

  update(p) { if (this.current) this.current.update(p); }
  draw(p)   { if (this.current) this.current.draw(p); }
  keyPressed(p)   { if (this.current) this.current.keyPressed(p); }
  mousePressed(p) { if (this.current) this.current.mousePressed(p); }
}

// ─── MAIN SKETCH ─────────────────────────────────────────────────────────────
const sketch = (p) => {
  const manager = new SceneManager();

  // frame timer (for profiling)
  let frameTimes = [];
  const FRAME_SAMPLE = 60;

  p.setup = () => {
    p.createCanvas(800, 600).parent('sketch-container');
    p.colorMode(p.RGB, 255);
    p.textFont('monospace');

    // register all scenes
    manager.register('menu',    new MenuScene(manager));
    manager.register('playing', new PlayingScene(manager));
    manager.register('paused',  new PausedScene(manager));

    // start on the menu
    manager.go(manager.scenes.menu, p);
  };

  p.draw = () => {
    const t0 = performance.now();

    manager.update(p);
    manager.draw(p);

    // rolling frame-time log (remove for release builds)
    frameTimes.push(performance.now() - t0);
    if (frameTimes.length > FRAME_SAMPLE) {
      frameTimes.shift();
      if (p.frameCount % FRAME_SAMPLE === 0) {
        const avg = frameTimes.reduce((a, b) => a + b, 0) / frameTimes.length;
        const p95 = [...frameTimes].sort((a, b) => a - b)[Math.floor(frameTimes.length * 0.95)];
        console.log(`avg: ${avg.toFixed(2)} ms  p95: ${p95.toFixed(2)} ms`);
      }
    }
  };

  p.keyPressed = () => manager.keyPressed(p);
  p.mousePressed = () => manager.mousePressed(p);
};

new p5(sketch);
```

### What this skeleton demonstrates

- **Instance mode** — everything is scoped to `p`; the global namespace is untouched.
- **SceneManager** — `draw()` is four lines; scene transitions are a single `manager.go()` call.
- **ParticlePool** — particles are reused, not garbage-collected.
- **Offscreen trail buffer** — the trail effect is drawn into a `p5.Graphics`, stamped each frame with one `image()` call.
- **Frame timer** — avg and P95 frame times logged every 60 frames; easy to toggle off.
- **CONFIG object** — all tunable values in one place; ready for a lil-gui panel.

---

## Pitfalls

### Pitfall 1: Forgetting to call `.remove()` on offscreen buffers

`createGraphics` allocates a canvas element and GPU memory. If you create new buffers every time a scene is entered without calling `.remove()` on the old one in `exit()`, you will leak GPU memory. Symptoms: progressively slower compositing, browser warnings after many scene transitions.

**Fix:** In every scene's `exit()`, call `buffer.remove()` and set the reference to `null`.

### Pitfall 2: Global variables leaking into instance mode

After converting to instance mode, you may find `mouseX` or `width` still work in some places — because you accidentally left references to the global p5 instance. This causes bizarre bugs when you add a second sketch.

**Fix:** Search for any bare `mouseX`, `mouseY`, `width`, `height`, `random()`, `noise()`, etc. that are not prefixed with `p.`. Replace every one. There is no shortcut; the audit must be thorough.

### Pitfall 3: Calling `p.get()` inside a hot loop

`get()` reads pixels back from the GPU to the CPU — it is one of the slowest p5 operations. Calling it inside `draw()` (e.g., to sample colors for generative feedback) can alone blow your frame budget.

**Fix:** If you need a snapshot, call `get()` once on a specific event (e.g., on scene entry), not every frame. If you need per-pixel sampling, load the pixel array once and index into `pixels[]` directly.

### Pitfall 4: Iterating forward while splicing

```js
// BUG — skips elements when splicing
for (let i = 0; i < arr.length; i++) {
  if (arr[i].dead) arr.splice(i, 1); // next element is now at index i, not i+1
}

// CORRECT — iterate backward
for (let i = arr.length - 1; i >= 0; i--) {
  if (arr[i].dead) arr.splice(i, 1);
}
```

Alternatively, rebuild the array with `filter()` — cleaner but allocates a new array each time, which matters in a hot loop.

### Pitfall 5: Putting state-machine transitions inside `draw()`

```js
// Anti-pattern
p.draw = () => {
  if (gameOver) { manager.go(resultScene, p); } // called 60×/sec until fixed
  manager.draw(p);
};
```

Calling `go()` from inside `draw()` triggers exit/enter on every frame until the condition clears. Scenes' `enter()` runs 60 times per second, allocating buffers each time.

**Fix:** Transitions belong in event callbacks (`mousePressed`, `keyPressed`) or in a scene's own `update()` dispatched exactly once when the condition first becomes true. Use a flag to ensure single-fire:
```js
update(p) {
  if (this.justFinished) { this.justFinished = false; this.manager.go(...); }
}
```

### Pitfall 6: Over-engineering prematurely

Instance mode, state machines, and object pools are the right tools for a sketch with multiple scenes and hundreds of entities. Applying all of this to a 50-line sketch that draws a spiral is overcomplicated.

**Fix:** Apply each layer only when it solves a concrete problem you have encountered. The workflow above is a checklist, not a mandatory waterfall.

### Pitfall 7: Skipping the profiler

Many developers assume which function is slow and optimize the wrong one. Classic example: spending an hour rewriting particle math, only to discover the bottleneck was a single `loadPixels()` call they forgot to remove.

**Fix:** Always profile first. Let the data tell you where to spend your time.

### Pitfall 8: createGraphics resolution mismatch on high-DPI displays

On a Retina / HiDPI display, the physical pixel density is 2× or 3× the CSS pixel count. If you create a buffer at CSS dimensions but stamp it on a canvas that's been scaled with `pixelDensity(2)`, your buffer looks blurry.

**Fix:** Pass `pixelDensity` into your buffer creation:
```js
const pg = p.createGraphics(p.width, p.height);
pg.pixelDensity(p.pixelDensity()); // match main canvas density
```
Verify the current p5 API docs; the exact method name has not always been stable across minor versions.

---

## Terms Used

**Frame budget** — The time window (typically ~16 ms at 60 fps) within which all per-frame computation and rendering must complete. Exceeding it causes dropped frames.

**P95 frame time** — The 95th percentile frame time in a sample; 95% of frames completed faster than this value. Useful for catching intermittent spikes without being distorted by rare outliers.

**GC stutter** — A pause in animation caused by the JavaScript garbage collector reclaiming heap memory. Minimized by reducing per-frame object allocation.

**Object pool** — A pre-allocated collection of reusable objects. Rather than creating and destroying objects each frame, you acquire them from the pool and release them back when done.

**Offscreen buffer** — A `p5.Graphics` object (an off-screen canvas) used to pre-render expensive content. The result is stamped onto the main canvas each frame with `image()`, which is a cheap GPU texture copy.

**Dirty flag** — A boolean that marks cached content as needing a redraw. Set it to `true` when inputs change; the render loop checks it and redraws only when true, then clears it.

**Instance mode** — The pattern of wrapping a p5 sketch in a constructor function `(p) => { ... }` so all p5 functions live on `p` rather than the global window. Enables multiple sketches and clean module imports.

**Global mode** — The default p5 mode where functions like `setup()`, `draw()`, and `random()` are injected directly into `window`. Convenient but pollutes the global scope.

**Finite state machine (FSM)** — A model of a system with a fixed set of named states and explicit rules (transitions) for moving between them. In a sketch, each state is a scene with its own update/draw logic.

**State transition** — The act of leaving one state and entering another. In the scene manager, this means calling `exit()` on the current scene and `enter()` on the next.

**Scene** — A self-contained unit of sketch behavior (menu, gameplay, pause screen) that implements a common interface (`enter`, `exit`, `update`, `draw`).

**CONFIG object** — A single plain object holding all tunable parameters. Centralizing parameters makes it easy to serialize configurations, build UI panels, and avoid magic numbers scattered throughout code.

**lil-gui** — A lightweight JavaScript library for building parameter panels (sliders, color pickers, checkboxes) that bind directly to object properties. Successor to dat.GUI.

**`performance.now()`** — A browser API returning a high-resolution timestamp in milliseconds. Used to time code sections with sub-millisecond precision.

**WEBGL mode** — p5's optional rendering backend that uses WebGL instead of Canvas 2D. Enables GPU-accelerated 3D, custom shaders (GLSL), and certain effects that would be too slow on the CPU.

**Shader** — A small program written in GLSL (OpenGL Shading Language) that runs directly on the GPU. Used in WEBGL mode for per-pixel effects at full hardware speed.

**Web Worker** — A browser API for running JavaScript in a background thread, separate from the main thread that drives rendering. Used to offload heavy computation (physics, pathfinding, noise generation) without blocking `draw()`.

---

## Going Deeper

**Profiling deeper.** Chrome's Performance tab is your best tool, but its UI has a learning curve. Spend time with the "Bottom-Up" and "Call Tree" views — they pinpoint the exact functions eating your budget, not just the high-level flame chart.

**GLSL shaders in p5.** Once you've hit the ceiling of what Canvas 2D can do, `p.loadShader()` and the `p.shader()` API let you write custom GLSL vertex and fragment shaders. A fragment shader that runs a noise field entirely on the GPU can handle millions of "pixels" per frame with ease. The Book of Shaders (thebookofshaders.com) is the standard starting resource.

**Web Workers for heavy computation.** If your bottleneck is JavaScript computation (not canvas calls), moving it off the main thread is the lever. You communicate with a Worker via `postMessage` and `onmessage`; transferable objects like `SharedArrayBuffer` avoid copying large data. This is advanced browser programming but unlocks true parallel computation.

**PixiJS and Three.js.** When p5's abstraction cost is the problem, these libraries offer GPU-accelerated 2D (PixiJS) and full 3D (Three.js) with far lower per-draw overhead. The trade-off is a steeper API and less beginner-friendly documentation. Knowing when to reach for them — and confidently porting a p5 mental model to a new renderer — is the mark of a mature creative coder.

**Reactive parameter systems.** The CONFIG object in this lesson is a start, but real creative tools often need presets, undo/redo, and URL serialization of parameters. Libraries like Zustand (React), or a hand-rolled observable pattern, can elevate your parameter system from a plain object to a full state store with history.

---

You have reached the top of the p5.js Creative Coding curriculum. The skills in this lesson — profiling, caching, pooling, architecture — apply to any rendering environment, not just p5. The moment you understand that a frame is a budget, that every object has a cost, and that clean architecture makes optimization tractable, you are equipped to build ambitious real-time visual systems in any technology stack.
