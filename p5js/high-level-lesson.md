# p5.js — Creative Coding: The Complete Ladder in One Lesson

p5.js is a JavaScript library that turns the browser canvas into a sketchbook: you describe *what to draw*, and the library handles the browser plumbing. It grew out of Processing and shares the same philosophy — lower the floor so artists, designers, and beginners can write visual code without fighting the DOM. This lesson walks the full ten-level arc: from "what even is a sketch" to shipping a performant, architecturally sound generative piece with audio/video reactivity, image processing, and real-time export. By the end you will be able to build an animated, interactive, physically-simulated, organically-textured, media-reactive generative artwork — and know how to keep it fast and well-organized as it grows.

**How to use this lesson:** Read it top to bottom once for the map, then treat it as a reference to revisit per level. Each level builds on the vocabulary and idioms of the ones before it — level 5's transforms are used constantly from level 6 onward, level 6's vectors reappear in levels 7–10, and so on. Ask me questions aloud as we go; I can go deeper on any mechanism, work through a pitfall, or quiz you on a level before you move to the next.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Create a sketch, run the setup/draw loop, control clear-vs-accumulate with `background()`. |
| 2 | Beginner | Place shapes precisely using the coordinate system, drawing modes, fill/stroke/alpha, and the painter's algorithm. |
| 3 | Novice | Animate with persistent variables, wrap/bounce motion, `map()`/`constrain()`, and frame-rate-independent motion via `deltaTime`. |
| 4 | Novice | Read continuous input (mouse/touch position) and handle discrete events (clicks, keys) to build a reactive drawing tool. |
| 5 | Intermediate | Think in `translate`/`rotate`/`scale` on the coordinate system itself, using `push()`/`pop()` for clean, composable, hierarchical placement. |
| 6 | Intermediate | Model motion with `p5.Vector` and forces, and manage a live population of particle objects in an array. |
| 7 | Advanced | Use trig, Perlin noise, and easing to produce motion that feels organic rather than mechanical — culminating in a flow field. |
| 8 | Advanced | Treat images as pixel data: read/write raw RGBA, sample photos to drive generative drawing, and composite via offscreen buffers. |
| 9 | Expert | Compose whole pieces procedurally (recursion, L-systems) and couple them to live audio/video, with reproducible, seedable export. |
| 10 | Master | Profile a sketch's frame budget, eliminate per-frame waste, and architect a large sketch with instance mode, scenes, and a state machine. |

---

## Level 1 — The Canvas and the Two Functions That Run It

**Capability:** Create a sketch from scratch: call `createCanvas()` in `setup()` to size the canvas, call `background()` at the top of `draw()` to clear it each frame, and explain why `draw()` runs ~60 times per second while `setup()` runs once. Open the p5 web editor or wire up a local `index.html` loading `p5.min.js`.

**Cluster:** `createCanvas()`; the one-time `setup()` function; the per-frame `draw()` loop; `background()` as a clear; the mental model that `draw()` repaints ~60 times/sec; running a sketch via the p5 web editor or a minimal local `index.html`.

### Teaching

The whole mental model fits in three sentences. `setup()` runs exactly once, at the start — use it to initialize things. `draw()` runs over and over, targeting the display's refresh rate (commonly 60 fps) — use it to update and repaint. `background()` called inside `draw()` wipes the previous frame clean before you draw the new one; called only in `setup()` (or omitted), it clears just once and every subsequent frame's drawing layers on top of the last, producing an accumulating trail.

Under the hood, when your sketch loads, p5 registers a `requestAnimationFrame` callback with the browser. The browser invokes this callback before each screen repaint, and p5 calls your `draw()` function inside it. Your canvas — created by `createCanvas(width, height)` — is a literal pixel buffer with no concept of layers or objects; when you draw a shape you are just writing pixel values, and those values persist until something overwrites them. That is precisely why `background()` matters: it is a bulk overwrite of every pixel. Two built-in globals ride along with the loop: `frameCount`, an integer that increments by 1 every time `draw()` runs (frame 1 is the first execution), and `frameRate()`, which with no argument returns the currently measured fps and with a numeric argument requests — but does not guarantee — a target fps.

The coordinate space is worth planting early even though Level 2 goes deep on it: origin `(0,0)` is the **top-left** corner, x increases rightward, y increases **downward** — the opposite of the math-class Cartesian plane, a convention canvas systems inherited from how CRTs painted a screen.

You can also stop the loop entirely: `noLoop()` halts repeated calls to `draw()`, freezing the sketch on its last frame; `loop()` resumes it; `redraw()` triggers exactly one additional `draw()` call while stopped — useful for "draw on demand" sketches.

Running a sketch takes one of two paths. The p5 web editor (`editor.p5js.org`) opens with a working skeleton, runs on Play, and auto-saves with Ctrl/Cmd+S. Locally, you write an `index.html` that loads `p5.min.js` via `<script>` tag and a sibling `sketch.js` with your code, then serve the folder (not open the file directly — `file://` access breaks some browser features) with something like `npx serve .` or VS Code's Live Server.

**Prove it:** Ship a sketch where `setup()` creates an 800×600 canvas with a chosen background color and `draw()` redraws a single shape every frame. Prove you understand the loop by toggling `background()` between `setup()` and `draw()` and observing the difference between a clean repaint and an accumulating trail.

---

## Level 2 — Coordinates, Shapes, and Color

**Capability:** Place shapes precisely using the top-left-origin, y-grows-down coordinate system; draw with `rect`, `ellipse`, `line`, `triangle`, `point`, `arc`; switch anchor conventions with `rectMode`/`ellipseMode`; control appearance with `fill`/`stroke`/`noFill`/`noStroke`/`strokeWeight`; specify RGB(A) color; and understand that later-drawn shapes paint over earlier ones.

**Cluster:** Top-left origin, y-grows-down; primitive shapes (`rect`, `ellipse`, `line`, `triangle`, `point`, `arc`); `rectMode`/`ellipseMode`; `fill`/`stroke`/`noFill`/`noStroke`/`strokeWeight`; RGB color and alpha; painter's algorithm.

### Teaching

Lock in the axis convention once and for all: origin is top-left, x grows right, y grows **down**. On a 400×400 canvas, the center is `(200,200)` and the bottom-left corner is `(0,400)`, not `(0,0)`.

Every primitive has its own anchor convention, and the mismatch between them is the single most common early confusion. `rect(x, y, w, h)` anchors its top-left corner at `(x,y)` by default. `ellipse(x, y, w, h)` anchors its *center* at `(x,y)` by default. `circle(x, y, d)` is ellipse's center-anchored, single-diameter cousin. `line(x1,y1,x2,y2)`, `triangle(...)`, and `quad(...)` take raw vertex coordinates with no single anchor. `point(x,y)` draws a single pixel-scale dot. `arc(x,y,w,h,start,stop)` draws a slice of an ellipse's boundary, sweeping clockwise (because y grows down) from `start` to `stop` in radians (or degrees under `angleMode(DEGREES)`); an optional mode argument (`CHORD`, `PIE`) controls how the endpoints close.

You can override anchor defaults with `rectMode(CENTER|CORNER|CORNERS|RADIUS)` and `ellipseMode(...)` — sticky state that persists until changed, so a common bug is leaving a mode switched after you meant it to be temporary.

Two independent visual attributes govern every shape: **fill** (interior color, set with `fill()`, disabled with `noFill()`) and **stroke** (outline color, set with `stroke()`, disabled with `noStroke()`, thickness via `strokeWeight()`). Colors take RGB `fill(r,g,b)` with each channel 0–255, grayscale `fill(v)`, RGBA `fill(r,g,b,a)` where alpha 0 is fully transparent and 255 fully opaque, hex strings, or CSS strings. `colorMode(HSB, 360, 100, 100)` switches to hue-saturation-brightness, often more intuitive for "a warm orange" than computing exact RGB. Crucially, fill/stroke/strokeWeight are **global state** — once set, every subsequent shape uses that state until you change it again, which is both a convenience (draw ten shapes the same color without repeating the call) and a bug source (a shape you expected to be red inherits an earlier color because you forgot to reset it).

The **painter's algorithm** is the entire layering model: there is no z-index, no scene graph, no deferred rendering. Whatever you draw first in code is on the bottom; whatever you draw last is on top. A door drawn after the wall appears in front of it; there is no other mechanism. This means you should mentally list your scene back-to-front before writing a line — background, then large shapes, then details — and the order of your draw calls literally *is* the visual depth order.

Alpha stacks with the painter's algorithm the way watercolor washes do: a semi-transparent shape painted over another lets the lower shape bleed through. One asymmetry to remember: `background()` ignores alpha for full-canvas overlay effects — `background(0,0,0,50)` clears to opaque black, not a translucent veil. To get a translucent overlay you draw a full-canvas `rect()` with an alpha fill instead.

**Prove it:** Compose a static scene (a house, a face, a flag, your choice) from at least six primitives with deliberate fill, stroke, and alpha values, placing every shape by hand-computed coordinates — no randomness, no variables yet.

---

## Level 3 — Variables, Motion, and Frame-to-Frame State

**Capability:** Maintain global variables that survive across frames to produce motion; use `frameCount` for time-based behavior; use `map()` to rescale ranges and `constrain()` to clamp; understand the difference between a value computed once versus recomputed every frame; use `frameRate()`/`deltaTime` for frame-rate-independent motion.

**Cluster:** Global variables persisting across frames; `frameCount`; incrementing position each frame; wrapping/bouncing at edges; `map()` and `constrain()`; value computed once (`setup`) vs. recomputed every frame (`draw`); `frameRate()`; `deltaTime`.

### Teaching

Animation is memory. A JavaScript variable declared with `let` **inside** `draw()` is born and destroyed every single call — it has no memory of the previous frame, so `let x = 0; x = x + 2;` inside `draw()` always draws at x=2, never accumulating. A variable declared at the sketch's **global scope** (outside every function) persists for the program's whole life; `setup()` and `draw()` can both read and mutate it, and because nothing destroys it between calls, it threads state across frames. That persistence is the entire mechanism of animation: `let x = 0;` globally, then `x = x + 2;` inside `draw()`, produces a value that grows frame over frame, and drawing a shape at that x produces visible motion.

A thing that bounces needs to remember not just position but **direction** — hence velocity as a second variable (`vx`, `vy`), applied to position each frame (`x = x + vx`) and negated on collision (`vx *= -1`). The idiom to memorize is **update-then-draw**: mutate state first, then render using the updated values — reversing the order introduces a one-frame visual lag. For a wall bounce, check *after* updating position, and clamp position to the boundary at the same time you flip velocity (`if (x + r > width) { x = width - r; vx *= -1; }`) — without the clamp, a fast-moving object can overshoot the wall in a single frame and oscillate or tunnel through (**tunneling**).

`frameCount` increments by 1 every `draw()` call and is useful for triggering periodic events (`frameCount % 60 === 0` fires once per second at 60fps) or driving expressions like `sin(frameCount * 0.05)`. But frameCount counts *frames*, not *time* — at 30fps, frame 60 arrives after 2 real seconds; at 60fps, after 1. For real elapsed time, use an accumulator: `elapsed += deltaTime; if (elapsed > 1000) { ... }`.

`frameRate()` has two meanings: called with no argument it *returns* the current measured fps (useful for on-screen debug display); called with a number (`frameRate(30)`) it *sets* a target the browser makes a best effort toward but cannot guarantee.

`deltaTime` is p5's built-in, in milliseconds, holding the elapsed time since the previous frame started — roughly 16.67ms at steady 60fps, 33.33ms at 30fps. The core motion problem it solves: if you move an object a fixed pixels-per-frame, it covers different real-world distance per second depending on the actual frame rate the browser achieves — a slow machine's animation crawls. The fix is to express speed in **pixels per millisecond** and multiply by `deltaTime` each frame: `x = x + speed * deltaTime`. At 60fps this yields ~3px/frame; at 30fps, ~6px/frame — different per-frame steps, identical per-second distance. This is **frame-rate independence**, and the mental shift required is thinking in px/ms rather than px/frame (typical comfortable values run roughly 0.1–0.5 for a few-hundred-pixel canvas).

`map(value, start1, stop1, start2, stop2)` linearly rescales a number from one range to another — `map(mouseX, 0, width, 0, 255)` turns cursor position into a color value. A sixth boolean argument clamps the output to the destination range; without it, out-of-domain inputs produce out-of-range outputs (p5 does not clamp by default). `constrain(value, low, high)` clamps a number to `[low, high]`, returning the boundary if exceeded — commonly used to keep a computed position on-canvas or a speed non-negative.

**Prove it:** Animate a shape that moves across the canvas and bounces off all four walls, with speed controlled by a variable. Then make the motion frame-rate independent using `deltaTime` so the behavior looks identical at 30 fps and 60 fps.

---

## Level 4 — Interaction: Mouse, Keyboard, and Touch

**Capability:** Read `mouseX`/`mouseY`/`pmouseX`/`pmouseY` for cursor tracking and drag direction; wire up `mousePressed`/`mouseDragged`/`mouseReleased`/`keyPressed`/`keyReleased`; branch on `key`/`keyCode`; build a persistent drawing tool; toggle sketch state from keyboard; be aware of `touches[]` for mobile.

**Cluster:** System variables `mouseX`, `mouseY`, `pmouseX`, `pmouseY`; event functions `mousePressed`, `mouseDragged`, `mouseReleased`; `keyPressed`/`keyReleased` with `key`/`keyCode`; `touches[]`; using interaction state to drive drawing and toggle flags.

### Teaching

The whole lesson hinges on one distinction: **continuous polling** versus **discrete events**. Continuous values vary smoothly frame to frame — you just read a system variable inside `draw()` whenever you need it; there's no event, just current data p5 keeps updated. Mouse position is the canonical example. Discrete events happen once — a click, a key going down — and p5 calls a specific callback function you define at the moment it occurs; you never poll for these, you just define the function and let p5 invoke it.

The continuous system variables: `mouseX`/`mouseY` (current cursor position in canvas pixels, updated every frame), `pmouseX`/`pmouseY` (position from the *previous* frame — essential for drawing a `line()` between last and current position to produce a smooth stroke rather than gapped dots at fast mouse speed), `mouseIsPressed` (boolean, true while any button is held — for polling continuous press state inside `draw()`), `mouseButton` (`LEFT`/`RIGHT`/`CENTER`), `keyIsPressed`, `key` (string of the most recent character, shift/locale-sensitive, unreliable for non-printables), `keyCode` (numeric code, with named constants like `UP_ARROW`, `ENTER`, `ESCAPE`, `SHIFT` — always prefer this for special keys).

The discrete event functions p5 looks for and calls automatically, if defined: `mousePressed()`, `mouseReleased()`, `mouseDragged()` (fires repeatedly while a button is held and the mouse moves), `mouseMoved()` (fires on move with no button held), `mouseClicked()` (full press-release cycle), `keyPressed()`, `keyReleased()`, `keyTyped()`, and the touch trio `touchStarted()`/`touchMoved()`/`touchEnded()`.

`touches[]` is an array of active touch points on mobile, each with `.x`, `.y`, `.id` — empty on desktop. p5 often maps the first touch onto `mouseX`/`mouseY` on mobile browsers, but this mapping isn't guaranteed everywhere, so production-grade touch handling should read `touches[0]` directly. Returning `false` from a touch handler makes p5 call `event.preventDefault()`, suppressing the browser's default scroll/zoom gesture — essential whenever your sketch owns the full viewport, or the page will lurch around under the user's finger.

The architectural discipline that makes all of this maintainable: **event functions update state; `draw()` draws.** Putting drawing code inside an event handler means you get one mark per discrete event instead of a smooth per-frame stroke, and you lose control over draw ordering relative to `draw()`'s own execution. The correct pattern declares a state variable (`isDrawing`, `brushColor`) at global scope, mutates it inside the event callback, and reads it inside `draw()` to decide what to render. This is also why the standard drawing-tool skeleton omits `background()` from `draw()` entirely — calling it every frame would erase all painted marks; instead the canvas is a persistent accumulating surface, cleared only by an explicit action (pressing 'c').

One subtlety: at the very start of a stroke, `pmouseX`/`pmouseY` may hold a stale position from before the click (e.g., where the cursor was hovering), producing a spurious long line to the first painted point. The fix is to capture your own "last position" inside `mousePressed()` rather than relying on `pmouseX` for the very first segment.

Because `resizeCanvas()` blanks pixel content (a browser constraint, not a p5 quirk), a `windowResized()` handler that needs to preserve drawing should call `get()` to snapshot the canvas as a `p5.Image` before resizing, then `image()` it back afterward.

**Prove it:** Build a small drawing tool — drag to paint a continuous line using `pmouseX`/`pmouseY`, press number keys to switch brush color, press a dedicated key to clear the canvas, and confirm it responds to touch on a mobile device.

---

## Level 5 — Transforms and the Matrix Stack

**Capability:** Think of `translate`/`rotate`/`scale` as operating on the coordinate system, not individual shapes, with order mattering; use `push()`/`pop()` to scope transforms; write origin-drawing, transform-positioned shape functions for clean reuse; switch angle units with `angleMode`.

**Cluster:** `translate`, `rotate`, `scale` on the coordinate system; order-matters chaining; `push()`/`pop()`; `angleMode` and radians/degrees; reusable origin-drawing shape functions positioned entirely by transforms.

### Teaching

The reframe that makes everything downstream click: `translate`, `rotate`, and `scale` do not move your shapes — they move the **coordinate system** itself. Every shape you draw is placed at whatever `(0,0)` currently *is*; the transforms determine where that happens to land on screen. Concretely, computing a clock hand's tip position by hand requires simultaneously juggling center coordinates, hand length, and an angle in trig formulas every frame. With transforms, you `translate` the origin to the clock's center, `rotate` by the hand's angle, and then draw a simple vertical line from `(0,0)` — position, orientation, and shape become independent, composable lines of code.

Underneath this is the **current transformation matrix (CTM)** — a hidden 3×3 matrix p5 multiplies every drawn coordinate by before placing it on screen. At the start of `draw()` the CTM is identity: origin at top-left, one unit = one pixel. `translate(tx,ty)` multiplies in a shift; `rotate(angle)` multiplies in a rotation; `scale(sx,sy)` multiplies in a scale. These multiplications **accumulate relative to whatever the CTM currently is** — which is exactly why order matters: `translate(200,200); rotate(PI/4);` and `rotate(PI/4); translate(200,200);` produce completely different results, because the second transform in each pair operates in the coordinate system the first transform already produced. The rule of thumb for placing an object at a fixed world position and then spinning it in place: **translate first, then rotate, then scale.** Rotating first and translating second moves along the *rotated* axes, which is sometimes desirable (sliding along a local axis) but usually surprising.

A single global CTM would corrupt everything drawn after any transforming function ran — so p5 gives you the **matrix stack**. `push()` snapshots the current CTM *and* current style state (fill, stroke, strokeWeight, etc.) onto a stack; `pop()` discards the current state and restores the most recent snapshot. Think of it as "bookmark here, do stuff, jump back to the bookmark" — everything you drew stays visible, only the CTM and style rewind. The stack nests arbitrarily: a `push`/`pop` inside another `push`/`pop` lets an inner object's position be defined relative to an outer object's already-transformed local space — this is how hierarchical motion works (a moon orbiting a planet that orbits a sun; a wheel spinning inside a car body that drives along a road).

The workflow: identify the object's natural origin (a clock hand pivots at the clock center; draw as if `(0,0)` is the pivot); write a drawing function that assumes `(0,0)` is that origin and takes no absolute world coordinates; wrap every call site in a matched `push()`/`pop()`; inside, apply translate then rotate then scale; verify every `push` has exactly one `pop()`.

`angleMode(DEGREES)` (called once in `setup()`, default is `RADIANS`) switches how `rotate()`, `sin()`, `cos()`, and `atan2()` interpret angle arguments. Mixing modes mid-sketch without resetting is a classic bug source; prefer picking one mode for the whole sketch, or converting explicitly with `radians()`/`degrees()` rather than switching modes back and forth.

Common pitfalls: forgetting `pop()` causes a **transform leak** where subsequent frames' shapes drift, spin, or shrink because the CTM never rewound; calling `rotate()` inside `draw()` without a surrounding `push`/`pop` causes rotation to *compound* every frame (p5 does not reset the CTM automatically between frames) rather than rotating by the intended fixed amount; `scale(2)` doubles stroke weight along with everything else, so a `strokeWeight(2)` set before a `scale(2)` renders 4px wide — set/adjust strokeWeight with the scale factor in mind.

**Prove it:** Draw a clock or a rotating solar system where each hand or planet is a dedicated function that draws at `(0, 0)`, positioned and oriented entirely with `translate` and `rotate` inside matched `push()`/`pop()` pairs — no manual trig coordinate math allowed.

---

## Level 6 — Vectors and Particle Systems

**Capability:** Use `p5.Vector`/`createVector` for position, velocity, acceleration; apply `add`/`mult`/`normalize`/`setMag`/`limit` to simulate forces (gravity, wind, friction); maintain an array of particle objects each with `update()`/`display()`; spawn and cull to control memory and density.

**Cluster:** `p5.Vector`, `createVector`; position/velocity/acceleration as vectors; vector methods (`add`, `mult`, `normalize`, `setMag`, `limit`); modeling forces by accumulating acceleration; arrays of objects; a `Particle` class with `update()`/`display()`; spawning and culling each frame.

### Teaching

A vector bundles direction and magnitude into one value — think of it as an **arrow**, not a coordinate pair. Adding two vectors places the second arrow's tail at the first's tip; multiplying by a scalar stretches or shrinks without changing direction. `createVector(x, y)` is the idiomatic sketch-level constructor for `p5.Vector`. The payoff over separate `x`/`y`/`vx`/`vy` variables becomes obvious the moment you have more than a couple of moving things: `position.add(velocity)` is the entire per-frame movement update, for one particle or a thousand, because you just loop the array.

The kinematic update loop mirrors classical point mechanics: **acceleration → velocity → position**. Each frame: apply forces to acceleration, add acceleration to velocity (`velocity.add(acceleration)`), add velocity to position (`position.add(velocity)`), then reset acceleration to zero so forces don't snowball across frames. This is **Euler integration** — not perfectly physically accurate for long simulations, but visually indistinguishable from correct at 30–60fps. A **force** is simply any vector added to acceleration: gravity is a small constant positive-y vector (positive because p5's y-axis points down), wind a small x-vector, friction a vector opposing velocity (normalize velocity, reverse it, scale by a friction coefficient). Forces compose linearly — apply ten forces in a frame by adding ten vectors; the particle doesn't need to know how many exist.

Key `p5.Vector` methods: `.add(other)` / `.sub(other)` (mutate in place; static forms `p5.Vector.add(a,b)` return a new vector, leaving inputs untouched), `.mult(scalar)` / `.div(scalar)` (scale magnitude), `.mag()` (return length), `.normalize()` (set magnitude to 1, preserving direction — a unit vector), `.setMag(n)` (normalize then multiply — set magnitude to exactly n), `.limit(max)` (cap magnitude without changing direction — a terminal-velocity clamp), `.copy()` (return an independent new vector — critical, because assignment (`let b = a`) copies the *reference*, not the value, so mutating `b` silently mutates `a` too), and `p5.Vector.random2D()` (a uniformly random unit-length direction vector — the correct way to scatter initial particle velocities; naively using `createVector(random(-1,1), random(-1,1))` biases toward diagonal directions).

The **Particle class pattern**: encapsulate one particle's state (`position`, `velocity`, `acceleration`, `lifespan`) and behavior (`applyForce()` accumulates a force vector into acceleration; `update()` runs one physics step and ages the particle; `display()` draws it, typically mapping lifespan to alpha and size so it visibly fades and shrinks; `isDead()` returns true once lifespan hits zero or the particle has drifted well outside the canvas). The sketch holds `let particles = []` and each frame's emitter pushes new instances while a loop processes the existing population.

The **array of objects pattern** is the workhorse: iterate the array, call `update()`/`display()` on each, and cull the dead. Critically, iterate **backwards** when splicing by index (`for (let i = particles.length - 1; i >= 0; i--)`) — iterating forward while splicing shifts subsequent elements into the just-vacated index, silently skipping the element that slides into place. (An alternative, `particles.filter(p => !p.isDead())`, is cleaner but allocates a new array every frame — fine at hundreds of particles, worth watching at tens of thousands.) Spawn rate and lifespan together determine **population equilibrium** — a steady live count where birth rate equals death rate, keeping the array bounded without an explicit cap (though a hard cap like `if (particles.length < 500)` is cheap insurance).

**Prove it:** Build a particle system where an emitter continuously spawns particles with randomized velocity vectors, gravity pulls them downward, alpha fades as they age, and dead particles are removed from the array. Sustain hundreds of live particles smoothly.

---

## Level 7 — The Motion Toolkit: Trig, Noise, and Easing

**Capability:** Use `sin`/`cos` for oscillation and circular motion and `atan2` to aim at a target; choose Perlin `noise()` over `random()` for organic variation; seed with `noiseSeed`/`randomSeed` for reproducibility; write `lerp`-based easing; map noise to position/color/size/angle.

**Cluster:** `sin`/`cos` for oscillation and circular motion; `atan2` for pointing at a target; Perlin `noise()` vs. jittery `random()`; `noiseSeed`/`randomSeed`; `lerp` and custom easing; mapping noise to visual fields.

### Teaching

Three fundamentally different motion generators, each with a distinct feel. Trigonometry (`sin`/`cos`) is perfectly smooth and rhythmic and completely deterministic — you know exactly where a point sits at any time `t`. The identity to internalize: if you point in direction `angle` from the origin, `cos(angle)` is the x-component and `sin(angle)` is the y-component of a unit vector in that direction, so `(cos(angle), sin(angle))` is always a length-1 arrow — `x += cos(angle)*speed; y += sin(angle)*speed;` is the fundamental motion formula behind flow fields, orbits, and spirals alike. `sin(t)` alone also works as an **oscillator**, swinging between -1 and 1 as `t` grows; feeding it `sin(frameCount * frequency) * amplitude` gives smooth periodic motion whose amplitude controls wave height and frequency controls cycle speed. `atan2(dy, dx)` runs the relationship in reverse: given a direction vector, it returns the angle — used to aim a shape at a target (`atan2(mouseY - y, mouseX - x)`). The classic trap: the argument order is `atan2(y, x)`, y first, easy to transpose.

`random()` is the opposite extreme — each call is independent of every other, producing jitter rather than flow; it's right for sudden events or one-time scattering, wrong as a per-frame motion driver. **Perlin noise**, `noise()`, sits between rigid trig and jittery random: it looks random on any single call but is secretly correlated with its neighbors, so nearby inputs produce nearby outputs — glide, not jump. `noise(x)`, `noise(x,y)`, `noise(x,y,z)` always return a value in [0,1]. Two knobs control its character: the **scale** of your input (passing raw integers like `noise(col, row)` steps too fast and looks like static; multiplying by a small factor like 0.004–0.007 — the "zoom" — produces smooth glide) and `noiseDetail(lod, falloff)` for octave count and roughness (rarely needed).

Both `noise()` and `random()` are deterministic given a seed. `noiseSeed(n)` and `randomSeed(n)` freeze the sequence so the same seed always produces the same output — the mechanism behind sharable, reproducible generative art. A subtlety: calling `noiseSeed()` again does not retroactively change values you already computed and cached — if you rebuild a noise-derived grid only once, reseeding has no visible effect until you explicitly rebuild that grid.

`lerp(start, end, t)` returns `start + (end-start)*t` — 0 gives start, 1 gives end, 0.5 the midpoint. The trick that produces smooth chasing/following behavior is calling it every frame with a small fixed `t`, feeding the *current* value back in as `start`: `currentX = lerp(currentX, targetX, 0.1)`. Each frame closes 10% of the remaining gap, so the motion naturally decelerates as it nears the target — **exponential/asymptotic easing** — without any dedicated easing library. `lerpColor(c1, c2, t)` does the same for color blending. Calling lerp with `t=1` produces no easing at all — it teleports to the target every frame — so small `t` values (0.05–0.15) are what give the satisfying glide.

The **flow field** is where all three tools combine: a 2D grid, coarser than the canvas (cells maybe 20×20px), where each cell stores an angle derived from 2D Perlin noise (`map(noise(col*scale, row*scale), 0, 1, 0, TWO_PI)`), and particles sample the cell they occupy each frame and step in that direction (`x += cos(angle)*speed; y += sin(angle)*speed`). Because noise is spatially smooth, neighboring cells have similar angles, so particles trace organically curving paths rather than jittering — the field's underlying "topology" reveals itself as flowing line art when you *don't* clear the canvas between frames (lines accumulate; the sketch itself is the paper). Staggering particles' initial ages (rather than all being born at frame 0) avoids a visible synchronized flash-and-respawn artifact. Regions where many angles converge become **attractors**, where particles visibly cluster — sometimes desirable structure, sometimes something to dilute with a larger noise scale or a touch of random jitter.

**Prove it:** Create a flow field — sample 2D Perlin noise across a grid to produce an angle at each cell, then push particles along those angles to render flowing organic line art. The sketch must re-seed reproducibly (same seed → same output).

---

## Level 8 — Images, Pixels, and Offscreen Buffers

**Capability:** Load images with `preload()`/`loadImage()`/`image()`; adjust with `tint()`/`blendMode()`; access raw RGBA via `loadPixels()`/`pixels[]`/`updatePixels()` including correct index math; sample source pixels to drive generative drawing; use `createGraphics()` for compositing and caching.

**Cluster:** `preload()`/`loadImage()`/`image()`; `tint()`/`blendMode()`; `loadPixels()`, `pixels[]`, `updatePixels()` and RGBA-per-pixel layout; `get()`/`set()`; sampling to drive generative drawing (mosaic, ASCII art, pointillism); `createGraphics()` offscreen buffers.

### Teaching

An image is not decoration — it's a rectangular grid of numbers, four per pixel (red, green, blue, alpha), that you can read and repurpose for anything: fill color, line length, brightness of a rectangle. Loading it is asynchronous (a network fetch), which collides with p5's synchronous `setup()`/`draw()` unless you use the dedicated lifecycle hook `preload()`: any `loadImage()` (or `loadFont()`, `loadJSON()`, etc.) called inside `preload()` makes p5 pause and wait for it to finish *before* `setup()` runs at all — no callbacks or promises needed. `loadImage()` must never be called inside `setup()` or `draw()`. It returns a `p5.Image` with `.width`, `.height`, and its own `pixels[]`/`loadPixels()`/`updatePixels()`/`get()`/`set()`.

`image(img, x, y)` draws at natural size with top-left at `(x,y)`; `image(img, x, y, w, h)` scales; the nine-argument form (`dx,dy,dw,dh, sx,sy,sw,sh`) lets you crop/zoom a source sub-region without a second file. `tint(r,g,b,[a])` colorizes or fades subsequent `image()` calls (reset with `noTint()`); `blendMode(mode)` changes how new pixels combine with existing canvas content — `BLEND` is default alpha compositing, `ADD` blows out overlaps to white (good for glow), `MULTIPLY` darkens, `SCREEN` lightens, `DIFFERENCE`/`OVERLAY` and others mirror Photoshop — and like fill/stroke, blend mode is persistent state you must remember to reset to `BLEND` when you're done, or everything drawn afterward looks wrong.

Direct pixel access is the mechanism that treats images as *data*. `pixels[]` is a flat `Uint8ClampedArray` where every four consecutive entries are one pixel: `[R,G,B,A, R,G,B,A, ...]`. The index formula for column `x`, row `y` in something of width `w` is `(y * w + x) * 4`, with R/G/B/A at that index and the next three. You **must** call `loadPixels()` first — this copies the current pixel data from the GPU framebuffer into the JS array; skipping it leaves the array stale or empty (a common bug: sampling a photo you never called `photo.loadPixels()` on returns all zeros — solid black). If you write into `pixels[]`, you must call `updatePixels()` afterward to push the changes back to the canvas. Both the main canvas and any `p5.Image`/`p5.Graphics` have their own independent `pixels[]` and their own `loadPixels()`/`updatePixels()` — calling the global one does not populate an image's array, and vice versa.

`get(x,y)` and `set(x,y,color)` are convenient single-pixel wrappers, but `get()` allocates a new array on every call — fine for one-off reads or debugging, ruinous inside a loop that visits every pixel of even a modest image (direct index math costs essentially nothing per call by comparison).

On HiDPI/retina displays, `pixelDensity()` returns the ratio of physical to CSS pixels (commonly 2), which inflates the *main canvas's* internal `pixels[]` array size (`width * height * density² * 4`) — manual index math on the canvas must account for this, or you can sidestep entirely with `pixelDensity(1)` in `setup()`. Loaded image files, by contrast, always have density 1 — no adjustment needed there.

**Sampling an image to drive drawing** is the pointillist-painter pattern: divide the canvas/image into a grid, for each cell read the source pixel color (often reduced to a single brightness scalar via `(r+g+b)/3` or the HSB `brightness()` function), and draw something whose size/color/character reflects that value — variable-diameter circles (pointillism), solid tiles (mosaic), or a density-ordered character from a string like `'@#S%?*+;:,. '` (ASCII art, dense chars for dark pixels, sparse for bright).

`createGraphics(w, h)` returns a `p5.Graphics` — a second, invisible canvas with almost the full p5 drawing API, addressed by prefixing calls with the buffer variable (`buf.ellipse(...)`). It persists between frames, accumulating drawing until you explicitly `buf.background()` or `buf.clear()` it, which is exactly the caching superpower: render something expensive once onto a buffer, then every frame just `image(buf, 0, 0)` — a single cheap texture blit — instead of re-issuing dozens of draw calls. Buffers also have their own independent `colorMode()` state, so a mismatch between a buffer's color mode and the main canvas's is a real (and confusing) pitfall to watch for.

**Prove it:** Build an image reinterpreter — load a photo, read its pixels, and re-render it as a grid of shapes whose size and color are sampled from the source pixels, compositing the result onto a `createGraphics()` buffer before drawing it to screen. Verify current pixel-access API details against the docs before relying on specifics — the API has evolved across versions.

---

## Level 9 — Generative Systems, Sound, Video, and Export

**Capability:** Compose whole pieces procedurally (recursion/fractals, L-systems, grids, rule sets) with a single seed determining the entire output; drive visuals from `p5.sound` amplitude/FFT or live `createCapture()` webcam input; work in WEBGL for basic 3D; export with `saveCanvas`/`saveGif` with seedable reproducibility.

**Cluster:** Recursion/fractals, L-systems, grids/tiling, randomized rule sets for whole-composition generation; `p5.sound` amplitude/FFT reactivity; `createCapture()`; WEBGL mode basics; `saveCanvas()`/`saveGif()` and seedable reproducibility.

### Teaching

A **generative system** replaces hand-placed art with a *description of how to place art* — a small rule set that produces large-scale complexity. Two families matter most. **Recursive/fractal systems**: a function draws one segment (a tree branch), then calls itself at the tip — once angled left, once right, at slightly shorter length — terminating via a base case once length drops below a threshold (skip or weaken this base case and you get a stack overflow: "Maximum call stack size exceeded," or, worse, a `lengthScale >= 1.0` that never shrinks branches at all). Because the transform stack from Level 5 keeps each recursive call in its own local coordinate frame (`push()` before each branch call, `pop()` after), the code never tracks absolute positions — ten lines of recursive logic yields hundreds of visually distinct branches. **L-systems (Lindenmayer systems)** encode the same idea as string rewriting: start with an **axiom** (e.g., `"F"`), apply a **production rule** (e.g., `F → FF+[+F-F-F]-[-F+F+F]`) repeatedly to every matching symbol, and interpret the resulting string as turtle-graphics commands (`F` = draw forward and advance, `+`/`-` = rotate, `[`/`]` = push/pop the transform stack). L-systems are easy to version and mutate — flip one rule character, get a different plant — but the string length multiplies by the rule's expansion ratio each generation (a 7-character replacement makes generation 6 roughly 117,649 characters), so **expand once and cache**, never every frame.

Both families share the property that identical parameters always produce identical output — which is why **seeding** matters. p5 wraps a seedable PRNG: `randomSeed(n)` fixes the entire subsequent `random()` sequence to be determined by `n`. Print or embed the seed (in the filename, on screen) and the piece is exactly reproducible later. A subtlety worth internalizing: if you want a shape's *structure* to stay fixed while some *cosmetic* parameter (e.g., color driven by live audio) varies, call `randomSeed(currentSeed)` as the very **first** line of `draw()`, every frame — otherwise the random sequence keeps advancing across frames and the structure visibly drifts even though you "seeded" it once in `setup()`.

`p5.sound` is a separate add-on library (its own release cycle — check current docs for the correct import path) wrapping the Web Audio API. `p5.AudioIn` opens the microphone (`.start()`, then `.getLevel()` each frame for normalized 0–1 amplitude). `p5.Amplitude` analyzes any source's RMS loudness. `p5.FFT` decomposes a signal into frequency bins; `.analyze()` must be called each frame *before* `.getEnergy('bass'|'mid'|'treble')`, which returns 0–255 energy in a named band (normalize by dividing by 255). The mental model: amplitude tells you how loud, FFT tells you which frequencies — a kick drum lights up bass, a hi-hat lights up treble. Map these to visual parameters (branch angle, hue, growth rate) so the piece audibly *hears* the music, and smooth the mapping with `lerp(smoothed, raw, factor)` each frame so a single loud transient doesn't jerk the visual — spikes should ease in and out. Browser **autoplay policy** blocks audio capture until a user gesture occurs in the tab, so always gate `.start()` behind `mousePressed()` or a click handler, and tell the user a click is required, or every audio value silently stays zero and nothing seems to respond.

`createCapture(VIDEO)` returns a `p5.Element` wrapping a live `<video>` stream from the webcam. Draw it directly (`image(capture, 0, 0)`) as a background layer, or read it as data: `capture.loadPixels()` (every frame — it doesn't stay current from a single earlier call) then average luminance across `capture.pixels[]` (sampling a subset, e.g. every 16th byte, keeps this fast) to get a 0–255→0–1 brightness scalar usable exactly like an FFT band.

`WEBGL` mode, passed as the third argument to `createCanvas()`, switches the renderer from Canvas 2D to WebGL: the origin moves to the **center** of the canvas, `box()`/`sphere()`/`cylinder()`/`cone()`/`torus()` become available, along with lighting (`ambientLight()`, `directionalLight()`, `pointLight()`) and materials. Text rendering in WEBGL requires an explicitly loaded font (`loadFont()` in `preload()`) — without it, `text()` calls silently do nothing.

For export: `saveCanvas(filename, extension)` immediately downloads the current canvas as PNG/JPG — call it from a keypress handler, and embed the seed in the filename (`'tree-seed-' + currentSeed`) so the file self-documents its provenance. `saveGif(filename, nSeconds)` records the next N seconds of `draw()` calls into an animated GIF, running synchronously (the sketch may appear to freeze during capture — that's normal), limited to 256 colors (fine for flat generative graphics, poor for photographic content). For higher-quality video, save individual PNG frames during a recording window and stitch them externally (e.g., FFmpeg) — full color, more file-management overhead. The reproducibility checklist: pick the seed before any `random()` call, print/embed it, note which sketch version produced the file, and verify by reproducing it in a fresh tab.

**Prove it:** Build one audio- or webcam-reactive generative piece using a procedural system (a recursive tree or L-system whose growth responds to FFT frequency bands or video brightness), then export a reproducible still and a short clip — the rule set and the reactive input must be genuinely coupled, not cosmetically linked.

---

## Level 10 — Performance and Architecting a Large Sketch

**Capability:** Profile and identify frame-budget bottlenecks; minimize per-frame allocation and pixel-array churn; cache expensive draws to `createGraphics()`; choose instance mode over global mode deliberately; structure large sketches with classes, modules, and a state machine; manage assets/scenes/tunable parameters; know when to reach for WEBGL/shaders or a different tool.

**Cluster:** Profiling and frame budget; minimizing per-frame allocation and pixel-array churn; caching to `createGraphics()`; instance mode vs. global mode; classes/modules/state machine for large sketches; managing assets, scenes, and a parameter panel; knowing the ceiling of Canvas 2D.

### Teaching

At 60fps you have roughly 16.67ms per frame — but the browser's own rendering pipeline (style recalc, layout, paint, composite) eats into that after your JavaScript runs, so treat 12–14ms as your practical ceiling, not 16.67. Per-frame cost comes from three sources: raw computation (loops, math, allocation, garbage collection), canvas API call overhead (every `fill()`/`ellipse()`/etc. is a real cost even drawing nothing visible), and pixel-level operations (`loadPixels()`/`updatePixels()`/`get()` are the slowest — they stall the GPU pipeline copying memory between CPU and GPU).

**Profile before optimizing** — always. Chrome DevTools' Performance tab, recorded over a few seconds under realistic load, shows a flame chart (which functions eat time), an FPS counter (where drops occur), and GC events (gray wedges — frequent ones signal allocation churn). A lighter-weight in-sketch technique: wrap `draw()` in `performance.now()` timestamps and log or display the delta. Isolate expensive subsystems by temporarily commenting them out — if disabling the particle system drops frame time from 22ms to 8ms, that's your actual target, not a guess.

**Per-frame allocation** is a classic invisible cost: every `createVector(...)`, `[]`, or `{}` literal inside `draw()` allocates heap memory, and doing this hundreds of times a frame triggers frequent garbage collection — **GC stutter**, visible as periodic animation hitches. The fix is to allocate once outside `draw()` and mutate in place thereafter (`vector.set(newX, newY)` rather than reassigning a freshly created vector). For entities that are frequently created and destroyed — bullets, sparks — an **object pool** avoids allocation entirely: pre-allocate a fixed array of reusable instances, `acquire()` one when needed (returning an existing idle instance, or falling back to `new` only if the pool is empty), `release()` it back (calling `.reset()` and returning it to the pool) instead of letting it be garbage-collected. As always when removing from an active array by index, iterate **backwards** — the same off-by-one-skip bug from Level 6 reappears here at scale.

**Caching to `createGraphics`** is the single highest-leverage optimization for content that doesn't change every frame: draw expensive, mostly-static content (background gradients, grid lines, precomputed noise textures) onto an offscreen buffer once, then stamp it with `image(pg, 0, 0)` each frame — a cheap GPU texture copy versus dozens of re-issued draw calls. A **dirty flag** (a boolean set true when an input changes, checked and cleared by the render loop) lets you redraw the cache only when something actually invalidated it.

**Instance mode** wraps an entire sketch in a constructor function `(p) => { p.setup = ...; p.draw = ...; }`, then `new p5(sketchFn, container)` — everything (`p.createCanvas`, `p.mouseX`, `p.noise`, etc.) lives on the closure-scoped `p` object rather than the global `window`. This matters the moment you need multiple independent sketches on one page, integrate with a bundler/other library that also defines names like `random` or `width`, or want to import p5 as a module. Global mode remains simpler and fine for a single sketch on a blank page. A real migration pitfall: after converting, stray unbound references (bare `mouseX` instead of `p.mouseX`) still silently work if a global p5 instance happens to exist elsewhere, producing bizarre bugs only once a second sketch is mounted — the fix is a thorough audit, prefixing every p5 call with `p.`.

Large sketches with multiple phases (loading screen, menu, gameplay, pause, results) devolve into sprawling `if/else` chains without structure. A **finite state machine (FSM)** — a fixed set of named states with explicit transition rules — solves this: each **scene** implements a consistent interface (`enter()` once on transition in, `exit()` once on transition out, `update()`/`draw()` every frame), and a minimal **SceneManager** (`go(scene)` calls `exit()` on the old scene then `enter()` on the new one; `update()`/`draw()` simply delegate to `this.current`) shrinks the main `draw()` to a few lines. Critically, state transitions belong in **event callbacks** (`mousePressed`, `keyPressed`) or a single-fire flag inside a scene's own `update()` — never an unconditioned check inside `draw()` itself, which re-triggers `go()` (and thus `enter()`, re-allocating buffers) 60 times a second until the triggering condition clears.

A **CONFIG object** — one plain object holding every tunable parameter (particle count, speed, noise scale, colors) — centralizes what would otherwise be scattered magic numbers, makes configurations serializable (`JSON.stringify`) for sharing, and is the natural binding target for a slider/parameter panel — hand-rolled, or via a small library like `lil-gui` (check current docs for exact API; the pattern is stable, details shift across versions).

Finally, know p5's ceiling: it's a teaching-friendly wrapper around Canvas 2D (optionally WebGL) with real abstraction cost. If profiling shows most time is spent inside p5 internals rather than your own code, the escape hatches — roughly in order of investment — are switching to `WEBGL` mode and GLSL shaders for per-pixel effects at full hardware speed, dropping to raw `canvas.getContext('2d')` calls on hot paths, offloading heavy computation to a Web Worker (communicating via `postMessage`, avoiding data copies with transferable objects), or reaching for a dedicated library (PixiJS for GPU-accelerated 2D, Three.js for full 3D) when p5's overhead itself is the bottleneck. These are last resorts, applied only after profiling identifies a genuine ceiling — not first instincts, and not warranted on a 50-line sketch that draws a spiral.

**Prove it:** Refactor a sprawling single-file sketch into instance mode with a scene/state-machine architecture and an on-screen parameter panel, then profile it (browser DevTools Performance tab) and optimize until it holds target frame rate under heavy load. Document the before-and-after frame budget — the measurement discipline is the point, not the specific numbers.

---

## Glossary

**alpha / transparency** — The fourth color component controlling opacity, 0 (transparent) to 255 in RGB mode. `fill(255,0,0,128)` is semi-transparent red.

**amplitude (p5.sound)** — Loudness of an audio signal, 0–1, read via `p5.Amplitude.getLevel()`.

**angleMode()** — Sets whether angle arguments are `RADIANS` (default) or `DEGREES`; affects `rotate`, `sin`, `cos`, `atan2`.

**atan2(y, x)** — Returns the angle from origin to `(x,y)`, correctly handling all quadrants; note y comes first.

**background()** — Fills the whole canvas with one color, clearing the previous frame; called outside `draw()`, drawing accumulates instead.

**beginShape()/endShape()** — Mark a custom polygon/polyline defined by `vertex()` calls; `endShape(CLOSE)` connects last vertex to first.

**blendMode()** — Controls how new pixels composite onto existing ones (`ADD`, `MULTIPLY`, `SCREEN`, `DIFFERENCE`, `OVERLAY`; default `BLEND`).

**canvas coordinate system** — Origin top-left, x rightward, y **downward** — opposite of standard math convention.

**colorMode()** — Switches between `RGB` and `HSB` color interpretation and rescales ranges.

**constrain(value, low, high)** — Clamps a number to `[low, high]`.

**createCanvas()** — Creates the canvas element and sets pixel dimensions; pass `WEBGL` as a third arg for 3D mode.

**createCapture()** — Accesses camera/mic, returns a `p5.Element` wrapping a `<video>`; requires HTTPS or localhost.

**createGraphics()** — Creates an offscreen `p5.Graphics` buffer for caching or layered compositing.

**createVector()** — Factory for a `p5.Vector`.

**CTM (current transformation matrix)** — The hidden matrix every drawn coordinate is multiplied by; `translate`/`rotate`/`scale` each modify it, accumulating relative to its current state.

**deltaTime** — Milliseconds elapsed since the last `draw()` call; multiply speed by this for frame-rate-independent motion.

**degrees()/radians()** — Convert between angle units without switching `angleMode`.

**draw()** — Runs repeatedly (~60fps target); all dynamic visuals live here. `noLoop()` freezes it.

**easing/interpolation** — Smoothing motion by moving a fraction of the remaining distance each frame; decelerates naturally as it nears target.

**ellipse()/ellipseMode()** — Draws an oval, center-anchored by default; mode changes the anchor interpretation.

**FFT (p5.sound)** — Frequency analysis; `.analyze()` then `.getEnergy(band)` reads named-band energy.

**fill()/noFill()** — Sets/disables a shape's interior color.

**flow field** — A grid of angles (often noise-derived) guiding particle movement into organic paths.

**frameCount** — Increments by 1 each `draw()` call; a time-ish variable, but counts frames, not real time.

**frameRate()** — No-arg: returns measured fps. With a number: sets a (best-effort) target.

**get()/set()** — Read/write a single canvas or image pixel; convenient but slow in loops — prefer direct `pixels[]` indexing.

**global mode** — Default p5 mode; all functions live on `window`. Contrast: instance mode.

**HSB color mode** — Hue (0–360)/Saturation/Brightness (0–100) color model, activated via `colorMode(HSB)`.

**image()** — Draws a `p5.Image`/`p5.Graphics`/video onto the canvas, optionally cropped/scaled.

**instance mode** — Wraps a sketch as `(p) => {...}` so all p5 methods belong to `p`, enabling multiple sketches per page and avoiding global pollution.

**key/keyCode** — Most recent key as string / numeric code; use `keyCode` with named constants for special keys.

**keyPressed()** — Callback fired once per key-down event.

**lerp(start, stop, amount)** — Linear interpolation; repeated calls with a small fixed amount produce exponential easing.

**line()** — Draws a segment between two points; styled by `stroke`/`strokeWeight`.

**loadImage()** — Async image fetch, must be called inside `preload()`.

**loadPixels()** — Copies canvas/image pixel data into the `pixels[]` array; required before reading/writing it.

**loadSound() (p5.sound)** — Loads audio; call inside `preload()`.

**loop()/noLoop()/redraw()** — Resume/halt/single-step the draw loop.

**L-systems** — String-rewriting grammar for branching/fractal structures, interpreted as turtle-graphics commands.

**map(value, inMin, inMax, outMin, outMax)** — Rescales a number between ranges; optional 5th arg clamps output.

**mousePressed()/mouseDragged()/mouseX/mouseY/pmouseX/pmouseY** — Discrete click callback; continuous drag callback; current and previous-frame cursor position.

**noise() (Perlin noise)** — Smooth pseudo-random function; nearby inputs give nearby outputs, unlike `random()`.

**noiseSeed()/randomSeed()** — Freeze the respective PRNG sequence for reproducibility.

**noFill()/noStroke()** — Disable interior/outline color for subsequent shapes.

**object-oriented sketch structure** — Entities encapsulated as classes with `update()`/`display()`, iterated in `draw()`.

**origin (top-left)** — The default `(0,0)` point; shifted by `translate()`.

**particle system** — Many independent objects with position/velocity/acceleration/lifespan, spawned, aged, and culled each frame.

**PI/TWO_PI/HALF_PI/QUARTER_PI** — Built-in radian constants for a half, full, quarter, and eighth rotation respectively (note: PI is half, TWO_PI is full).

**pixel density/pixelDensity()** — Ratio of physical to CSS pixels on HiDPI screens; affects canvas (not image) `pixels[]` sizing and index math.

**pixels[]** — Flat RGBA `Uint8ClampedArray`; index for `(x,y)` at width `w` is `(y*w+x)*4`.

**p5.sound** — Official audio add-on (own release cycle) providing `p5.SoundFile`, `p5.Oscillator`, `p5.Amplitude`, `p5.FFT`.

**p5.Vector** — 2D/3D vector class with add/sub/mult/normalize/magnitude/etc.

**pop()/push()** — Restore/save the CTM and style state stack; must be matched pairs.

**preload()** — Runs before `setup()`; p5 waits for all asset-loading calls inside it to finish.

**random()/randomGaussian()/randomSeed()** — Uniform pseudo-random value; normal-distribution variant; seed for reproducibility.

**recursion/fractals** — A function calling itself with smaller input, naturally producing branching/self-similar patterns; needs a base case.

**rect()/rectMode()** — Draws a rectangle, top-left-anchored by default; mode changes anchor interpretation.

**redraw()** — Triggers one extra `draw()` call while looping is stopped.

**RGB color mode** — Default color model, each of R/G/B/A 0–255.

**rotate()** — Rotates the coordinate system around the current origin.

**saveCanvas()/saveGif()** — Export the canvas as an image file / a captured animated GIF.

**scale()** — Scales the coordinate system; affects stroke weight too.

**set()** — See get()/set().

**setup()** — Runs exactly once at sketch start, before the first `draw()`.

**sin()/cos()** — Trig functions operating in the current `angleMode`; `(cos(a), sin(a))` is a unit vector in direction `a`.

**state machine** — A design pattern with a finite set of named states and rules for transitioning between them.

**stroke()/strokeWeight()** — Sets outline color / thickness.

**tint()/noTint()** — Colorize/fade subsequently drawn images.

**touches[]** — Array of active touch points on mobile, each with `.x`/`.y`/`.id`.

**transform matrix stack** — The stack of saved CTM snapshots managed by `push()`/`pop()`, enabling nested hierarchical transforms.

**translate()** — Shifts the coordinate system's origin.

**updatePixels()** — Writes a modified `pixels[]` array back to the canvas; required after editing pixels directly.

**vector add/mult/normalize/mag** — Core `p5.Vector` operations for combining, scaling, unit-length-normalizing, and measuring vectors.

**vertex()** — Adds one point to a custom shape between `beginShape()`/`endShape()`.

**WEBGL mode** — 3D rendering backend activated via `createCanvas(w,h,WEBGL)`; origin moves to canvas center, z-axis points toward viewer.

**z-axis (WEBGL)** — The depth axis in WEBGL mode; positive values move toward the viewer.
