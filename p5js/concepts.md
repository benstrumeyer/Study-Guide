---
title: "p5.js — Creative Coding: CONCEPTS Ladder"
tags: [p5js, creative-coding, javascript, concepts]
---

# p5.js — Creative Coding: CONCEPTS Ladder

p5.js is a JavaScript library that makes the canvas feel like a sketchbook: you describe *what to draw*, and the library handles the browser plumbing. It grew out of Processing and shares the same core philosophy — lower the floor so artists, designers, and beginners can write visual code without fighting the DOM. These ten rungs trace a deliberate path from "what even is a sketch" to "how do I ship a performant, architecturally sound generative piece." Work each rung until the handle feels automatic before climbing; the concepts compound.

---

## 1. [Beginner] The Canvas and the Two Functions That Run It

**Cluster:** What a sketch is — `createCanvas()`, the one-time `setup()` function, the per-frame `draw()` loop, `background()` as a clear, and the mental model that `draw()` repaints roughly 60 times a second. How to run a sketch in the p5 web editor or locally via a minimal `index.html` that loads `p5.min.js`.

**Handle:** Ship a sketch where `setup()` creates an 800×600 canvas with a chosen background color and `draw()` redraws a single shape every frame. Prove you understand the loop by toggling `background()` between `setup()` and `draw()` and observing the difference between a clean repaint and an accumulating trail.

---

## 2. [Beginner] Coordinates, Shapes, and Color

**Cluster:** The top-left origin and y-grows-down coordinate system; primitive shapes — `rect`, `ellipse`, `line`, `triangle`, `point`, `arc`; `rectMode` and `ellipseMode`; `fill`, `stroke`, `noFill`, `noStroke`, `strokeWeight`; RGB color and alpha channels. Drawing order as the painter's algorithm: later calls paint over earlier ones.

**Handle:** Compose a static scene (a house, a face, a flag, your choice) from at least six primitives with deliberate fill, stroke, and alpha values, placing every shape by hand-computed coordinates — no randomness, no variables yet. The goal is fluency with the coordinate system and color model.

---

## 3. [Novice] Variables, Motion, and Frame-to-Frame State

**Cluster:** Global variables that persist across frames, `frameCount`, incrementing a position each frame, wrapping and bouncing at canvas edges, `map()` and `constrain()` to rescale value ranges, and the difference between a value computed once (in `setup`) versus recomputed every frame (in `draw`). Introduction to `frameRate()` and `deltaTime` for frame-rate-independent motion.

**Handle:** Animate a shape that moves across the canvas and bounces off all four walls, with speed controlled by a variable. Then make the motion frame-rate independent using `deltaTime` so the behavior looks identical at 30 fps and 60 fps — the essential discipline before any real animation work.

---

## 4. [Novice] Interaction: Mouse, Keyboard, and Touch

**Cluster:** System variables `mouseX`, `mouseY`, `pmouseX`, `pmouseY`; event functions `mousePressed`, `mouseDragged`, `mouseReleased`; `keyPressed` and `keyReleased` with the `key` and `keyCode` globals; the `touches[]` array for mobile; using interaction state to drive drawing and toggle boolean flags.

**Handle:** Build a small drawing tool — drag to paint a continuous line using `pmouseX`/`pmouseY` for smooth strokes, press number keys to switch brush color, press a dedicated key to clear the canvas, and confirm it responds to touch on a mobile device. This rung is complete when interaction feels reactive, not laggy or glitchy.

---

## 5. [Intermediate] Transforms and the Matrix Stack

**Cluster:** `translate`, `rotate`, and `scale` operating on the *coordinate system* rather than on individual shapes; the order-matters nature of chained transforms; `push()` and `pop()` to save and restore the matrix state; `angleMode` and the radians/degrees distinction; building reusable shape-drawing functions that draw at the origin and are positioned entirely by transforms rather than manual coordinate math.

**Handle:** Draw a clock or a rotating solar system where each hand or planet is a dedicated function that draws at `(0, 0)`. Position and orient it entirely with `translate` and `rotate` inside matched `push()`/`pop()` pairs — no manual trig coordinate math allowed. This forces the transform mental model to click.

---

## 6. [Intermediate] Vectors and Particle Systems

**Cluster:** `p5.Vector` and `createVector`; position, velocity, and acceleration as vectors; vector methods — `add`, `mult`, `normalize`, `setMag`, `limit`; modeling forces like gravity, wind, and friction by accumulating acceleration; arrays of objects; building a `Particle` class with `update()` and `display()` methods; spawning new particles and culling dead ones each frame.

**Handle:** Build a particle system where an emitter continuously spawns particles with randomized velocity vectors, gravity pulls them downward, alpha fades as they age, and dead particles are removed from the array. Sustain hundreds of live particles smoothly — this rung is complete when the array management and force model feel mechanical and reliable.

---

## 7. [Advanced] The Motion Toolkit: Trig, Noise, and Easing

**Cluster:** `sin` and `cos` for oscillation and circular motion; `atan2` for pointing a shape toward a target; Perlin `noise()` for smooth organic randomness versus the jitter of `random()`; `noiseSeed` and `randomSeed` for reproducibility; `lerp` and custom easing functions for smooth interpolation; mapping noise values to position, color, size, and angle fields.

**Handle:** Create a flow field — sample 2D Perlin noise across a grid to produce an angle at each cell, then push particles along those angles to render flowing organic line art. The sketch must re-seed reproducibly (same seed → same output), cementing the noise and seed mental model.

---

## 8. [Advanced] Images, Pixels, and Offscreen Buffers

**Cluster:** `preload()` / `loadImage()` / `image()`; `tint()` and `blendMode()`; direct pixel access via `loadPixels()`, the `pixels[]` array, and `updatePixels()` — understanding the RGBA-per-pixel flat layout; `get()` and `set()`; sampling an image to drive generative drawing (mosaic, ASCII art, pointillism); `createGraphics()` offscreen buffers for compositing and caching expensive renders.

**Handle:** Build an image reinterpreter — load a photo, read its pixels, and re-render it as a grid of shapes whose size and color are sampled from the source pixels, compositing the result onto a `createGraphics()` buffer before drawing it to screen. Verify the approach docs say is current before relying on any specific pixel-access API.

---

## 9. [Expert] Generative Systems, Sound, Video, and Export

**Cluster:** Procedural techniques — recursion and fractals, L-systems, grids and tiling, randomized rule sets — for whole-composition generation; `p5.sound` for amplitude/FFT-driven audio reactivity; `createCapture()` for webcam and video input; WEBGL mode basics for 3D rendering; exporting work via `saveCanvas()` / `saveGif()` and seedable reproducibility for iteration. Check current p5.sound docs for the correct CDN or npm import path, as the add-on has its own release cycle.

**Handle:** Build one audio- or webcam-reactive generative piece using a procedural system (for example, a recursive tree or L-system whose growth responds to FFT frequency bands or video brightness), then export a reproducible still and a short clip. The handle is complete when the generative rule set and the reactive input are genuinely coupled — not just cosmetically linked.

---

## 10. [Master] Performance and Architecting a Large Sketch

**Cluster:** Profiling and frame budget; minimizing per-frame allocation and pixel-array churn; caching expensive draws to `createGraphics()`; instance mode versus global mode for embedding multiple independent sketches on one page; structuring large sketches with classes, modules, and a state machine; managing assets, scenes, and a tunable parameter panel; knowing when WEBGL/shaders or a different tool is the right answer.

**Handle:** Refactor a sprawling single-file sketch into instance mode with a scene/state-machine architecture and an on-screen parameter panel, then profile it (browser DevTools Performance tab) and optimize until it holds target frame rate under heavy load. Document the before-and-after frame budget — the measurement discipline is the point, not the specific numbers.
