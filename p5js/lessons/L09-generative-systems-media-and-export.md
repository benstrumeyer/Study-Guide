# Generative Systems, Sound, Video, and Export
> **The whole composition**: Wire procedural algorithms to live media and close the loop with reproducible output.

**Tier:** Expert  ·  **Lesson handle:** Build one audio- or webcam-reactive generative piece using a procedural system (e.g. a recursive tree or L-system whose growth responds to FFT bands or video brightness), and export a reproducible still and a short clip.

---

## Intuition

Every lesson up to here has been about *ingredients*: how to move a dot, how to apply a transform, how to push pixels, how to ease between values. This lesson is about *cooking* — combining those ingredients into a complete, self-contained work that can stand on its own.

Think of a living wall installation in a museum: the wall is covered in slowly branching, color-shifting vines. Each vine grows according to a fixed rule set (turn left 25°, branch every fifth segment, shrink by 12% per generation). That rule set is the **generative system** — it produces infinite variation from a small description. But the vines also pulse with the beat of music playing in the room, and their color temperature shifts with the brightness of a camera pointed at the audience. That is **media reactivity**. And when the curator wants to reproduce that exact configuration for the catalog, she can type in the seed number and get the identical image back. That is **reproducibility**.

This lesson connects all three: a procedural algorithm that *generates* structure, live media (audio or video) that *drives* its behavior, and export tools that *preserve* the result.

The centerpiece artifact you will build is a **recursive tree that breathes with sound**: a fractal branching structure whose angles, branch counts, and color respond in real time to microphone amplitude and FFT frequency bands. You will save both a still frame (PNG) and a short animated GIF, tagged with the random seed so the exact composition can be reproduced any time.

---

## What's actually happening

### Procedural generation: rules that describe infinite possibility

A **generative system** replaces hand-placed art with a *description of how to place art*. Two families matter most in p5.js:

**Recursive / fractal systems** call themselves. A tree-drawing function draws a trunk, then calls itself twice at the tip — once angled left, once right — with slightly shorter branches each time. The recursion terminates when branch length falls below a threshold. The visual complexity (hundreds of branches) emerges from roughly ten lines of logic. Because p5's transform stack (from Lesson 5) keeps each branch in its own local coordinate frame, the code never has to track absolute positions.

**L-systems (Lindenmayer systems)** encode the same idea as a string rewrite rule. You start with an *axiom* string such as `"F"`, and a *production rule* like `F → FF+[+F-F-F]-[-F+F+F]`. Each generation, every `F` in the string is replaced by the right-hand side. After several generations the string encodes the drawing instructions: `F` = draw forward, `+/-` = turn, `[/]` = push/pop the transform stack. L-systems are powerful because the grammar is easy to version, serialize, and randomize — you can mutate a rule character and immediately see a different plant shape.

Both approaches share the same property: **the same parameters always produce the same output**, which is why seeding the random number generator makes the work reproducible.

**Randomness and seeds.** p5.js wraps a seedable PRNG. Calling `randomSeed(n)` before any `random()` call means the entire random sequence is determined by `n`. Store that seed, print it on screen or in the filename, and you can replay the exact piece. Without seeding, every sketch run is a one-off that cannot be recovered.

### p5.sound: amplitude and FFT

`p5.sound` is a separate library (loaded after p5.js) that wraps the Web Audio API. Three objects carry almost everything you need:

- **`p5.AudioIn`** — opens the microphone. Call `.start()` to begin capture, then `.getLevel()` each frame to get a normalized amplitude value (0–1).
- **`p5.Amplitude`** — analyzes any sound source (mic, file, oscillator) for its RMS amplitude. `.getLevel()` returns a smoothed scalar.

```js
let amp = new p5.Amplitude();
amp.setInput(mic);          // any source: mic, SoundFile, Oscillator
let level = amp.getLevel(); // smoothed RMS, 0-1
```

- **`p5.FFT`** — decomposes the signal into frequency bins. `.analyze()` returns an array of amplitude values across the frequency spectrum, from bass (index 0) to treble (high index). `.getEnergy('bass')`, `.getEnergy('mid')`, `.getEnergy('treble')` extract named bands as single values between 0–255, which you normalize to 0–1 for your parameters.

The mental model: amplitude tells you *how loud*; FFT tells you *what frequencies are present*. A kick drum lights up the bass band. A hi-hat lights up treble. A sustained chord spreads energy across mid and upper-mid bands. You map these values to visual parameters — branch angle, color hue, growth rate — so the tree *hears* the music.

**Browser autoplay policy** means you cannot start audio capture without a user gesture. Always gate `.start()` calls behind a click or keypress handler; p5's `mousePressed()` is the natural place.

### createCapture(): the webcam as a data source

`createCapture(VIDEO)` returns a `p5.Element` wrapping an HTML `<video>` that streams from the user's camera. You can:

- Draw it directly: `image(capture, 0, 0)` — useful as a background layer.
- Read its brightness: load the pixel array of a small sampled region and average the luminance. This gives you a scalar (0–255) you can normalize to 0–1 and use as a parameter.
- Use pixel color: sample specific regions to extract dominant hue.

Video pixels in p5 work the same way as image pixels from Lesson 8: call `capture.loadPixels()` before reading `capture.pixels[]`, where every pixel is four consecutive entries (R, G, B, A). To keep performance acceptable, either sample a small subset of pixels or downscale the capture element.

### WEBGL mode

Passing `WEBGL` as the third argument to `createCanvas()` switches p5 to a WebGL renderer. Your 2D draw calls mostly still work, but:

- The coordinate origin moves to the *center* of the canvas (not the top-left corner).
- You gain `box()`, `sphere()`, `cylinder()`, `cone()`, and `torus()` primitives.
- Lighting (`ambientLight()`, `directionalLight()`, `pointLight()`) and materials (`normalMaterial()`, `specularMaterial()`) become available.
- `beginShape()` / `endShape()` work with 3D vertices.

WEBGL is relevant here because generative trees extended into 3D look spectacular with a simple point light. Even without 3D geometry, WEBGL unlocks shader-based effects in later exploration. The main gotcha: text rendering requires loading a font explicitly in WEBGL mode — `loadFont()` in `preload()`.

### Export: stills, GIFs, and frame sequences

**`saveCanvas(filename, extension)`** — saves the current canvas as a PNG or JPG immediately. Call it from a keypress handler so the user controls *when* to capture. Embed the seed in the filename so the file self-documents its provenance: `saveCanvas('tree-seed-' + currentSeed, 'png')`.

**`saveGif(filename, nSeconds)`** — records the next `nSeconds` of `draw()` calls and writes a GIF. It runs synchronously through the frame buffer, so the sketch may appear to freeze during capture; this is normal. GIFs are limited to 256 colors, so they work well for simple generative graphics but poorly for photographic content.

**Frame sequence for video**: for higher-quality output, save individual frames as PNGs on each `draw()` call during a capture window, then stitch them in FFmpeg or a similar tool. This produces full-color video but requires you to manage file I/O carefully — typically by setting a flag (`isRecording = true`) and calling `saveCanvas` inside a conditional block.

**Reproducibility checklist:**
1. Pick seed before calling any `random()`.
2. Print seed on canvas or in the filename.
3. Document which version of the sketch produced the file (a git commit hash or a version constant in the sketch is enough).
4. Verify: open a new browser tab, paste the seed, confirm the output matches.

---

## The workflow (copy this)

**Before you write a line of code, answer three questions:**

1. What is the generative rule? (Recursive tree? L-system? Grid tiling?)
2. What media signal drives which visual parameter? (Bass → branch angle? Amplitude → color saturation? Video brightness → branch length?)
3. What does "done" look like? (A still PNG with seed in filename + a 3-second GIF.)

Then follow this sequence:

**Step 1 — Scaffold the generative system in isolation.**
Write the recursive tree (or L-system interpreter) with hardcoded parameters. No sound yet. Confirm it draws correctly. Get comfortable with the transform stack: `push()` before each branch call, `pop()` after.

**Step 2 — Add randomness and seed it.**
Replace any hardcoded variation (angle jitter, color offset) with `random()` calls. Add a `currentSeed` variable, set it with `randomSeed(currentSeed)` at the *top* of `draw()` (before drawing anything), and print it on screen. Verify that the same seed always gives the same picture.

**Step 3 — Wire in the audio input.**
Add the p5.sound library tag to your HTML. In `setup()`, create an `AudioIn` and an `FFT`. Gate `.start()` behind `mousePressed()`. In `draw()`, call `fft.analyze()` and extract the band values you need.

**Step 4 — Map media to parameters.**
Pick two or three visual parameters. Map each one from its raw range (0–1 or 0–255) to a useful visual range using `map()`. Example: bass energy (0–255) → branch angle (15°–45°). Keep mappings gentle at first — big swings look chaotic. Use `lerp()` to smooth values across frames so the tree doesn't jerk.

**Step 5 — Add export controls.**
In `keyPressed()`: `'s'` saves a PNG (with seed in filename), `'g'` saves a GIF, `'r'` picks a new random seed and calls `randomSeed()` again. Print controls in the corner of the canvas.

**Step 6 — Polish and test.**
- Does it work with no microphone (all values at zero)?
- Does the GIF actually capture the animated state you want?
- Does re-entering the seed reproduce the exact image?
- Is the frame rate stable (check with `frameRate()` in the console)?

---

## Produce the artifact

Below is a complete, runnable sketch. It is intentionally not minimal — it shows the full integration so you can read each piece and understand what it contributes. Study it section by section, then modify the parameters to make it your own.

**HTML setup** (save as `index.html` alongside `sketch.js`):

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Sonic Tree</title>
  <!-- Check p5js.org for the current CDN URLs before using -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/addons/p5.sound.min.js"></script>
</head>
<body style="margin:0; background:#111;">
  <script src="sketch.js"></script>
</body>
</html>
```

**sketch.js** — the full sonic tree:

```javascript
// ─── SEED & AUDIO STATE ───────────────────────────────────────────────────────
let currentSeed = Math.floor(Math.random() * 99999);

let mic, fft;
let audioStarted = false;

// smoothed audio values (lerped each frame)
let smoothAmp    = 0;
let smoothBass   = 0;
let smoothTreble = 0;

// ─── EXPORT STATE ─────────────────────────────────────────────────────────────
let isCapturing = false; // true while saveGif is running

// ─── TREE PARAMETERS (overridden by audio each frame) ─────────────────────────
let branchAngle  = 28;   // degrees — driven by bass
let lengthScale  = 0.67; // trunk-to-branch ratio — driven by amplitude
let hueSat       = 70;   // color saturation — driven by treble
let baseHue      = 120;  // green family; shifts with depth

// ─── SETUP ────────────────────────────────────────────────────────────────────
function setup() {
  createCanvas(800, 800);
  colorMode(HSB, 360, 100, 100, 100);
  textFont('monospace');
  angleMode(DEGREES);

  // Audio objects — actual capture waits for user click
  mic = new p5.AudioIn();
  fft = new p5.FFT(0.8, 64); // smoothing=0.8, 64 frequency bins
  fft.setInput(mic);

  print('Seed:', currentSeed);
}

// ─── DRAW ─────────────────────────────────────────────────────────────────────
function draw() {
  // Re-seed at the top of every frame so random() produces the same
  // sequence for the same seed — tree shape stays deterministic even
  // as audio parameters change its visual style.
  randomSeed(currentSeed);

  background(230, 15, 12); // deep dark blue-grey

  // ── Audio analysis ──
  if (audioStarted) {
    let spectrum = fft.analyze(); // populates internal buffers

    let rawAmp    = mic.getLevel();
    let rawBass   = fft.getEnergy('bass')   / 255; // normalize 0–1
    let rawTreble = fft.getEnergy('treble') / 255;

    // Smooth with lerp so values ease across frames, not snap
    smoothAmp    = lerp(smoothAmp,    rawAmp,    0.1);
    smoothBass   = lerp(smoothBass,   rawBass,   0.15);
    smoothTreble = lerp(smoothTreble, rawTreble, 0.12);

    // Map to visual parameters
    branchAngle = map(smoothBass,   0, 1, 15, 50);
    lengthScale = map(smoothAmp,    0, 1, 0.60, 0.80);
    hueSat      = map(smoothTreble, 0, 1, 40, 100);
  }

  // ── Draw the tree ──
  // Translate to bottom-center, point upward
  push();
  translate(width / 2, height * 0.9);
  rotate(-90); // trunk points up (left in rotated space = up on screen)

  let trunkLength = height * 0.22;
  drawBranch(trunkLength, 0);
  pop();

  // ── HUD ──
  drawHUD();
}

// ─── RECURSIVE TREE ───────────────────────────────────────────────────────────
// depth is used for color; len is the current branch length.
function drawBranch(len, depth) {
  if (len < 4) return; // termination condition

  // Color: hue shifts from warm green at tips to cooler teal at deep branches
  let h = (baseHue - depth * 8 + 360) % 360;
  let b = map(len, 4, height * 0.22, 40, 95); // brighter for longer (closer to trunk)
  let sw = map(len, 4, height * 0.22, 0.8, 4); // stroke weight

  stroke(h, hueSat, b, 85);
  strokeWeight(sw);
  line(0, 0, len, 0);

  // Move to tip of this branch
  translate(len, 0);

  // Number of child branches: 2 normally, occasionally 3 (adds organic variation)
  let numChildren = random(1) < 0.2 ? 3 : 2;
  let spreadStep  = (2 * branchAngle) / (numChildren - 1);

  for (let i = 0; i < numChildren; i++) {
    let angle = -branchAngle + i * spreadStep;
    // Add a small random jitter so identical-parameter trees still vary
    angle += random(-6, 6);

    push();
    rotate(angle);
    drawBranch(len * lengthScale, depth + 1);
    pop();
  }
}

// ─── HUD ──────────────────────────────────────────────────────────────────────
function drawHUD() {
  noStroke();
  fill(0, 0, 90, 60);
  textSize(12);

  let lines = [
    'Seed: ' + currentSeed,
    'Bass: '   + nf(smoothBass,   1, 2),
    'Amp: '    + nf(smoothAmp,    1, 2),
    'Treble: ' + nf(smoothTreble, 1, 2),
    '',
    audioStarted ? 'AUDIO ON' : 'Click to start audio',
    '[S] save PNG  [G] save GIF  [R] new seed',
  ];

  for (let i = 0; i < lines.length; i++) {
    text(lines[i], 12, 20 + i * 16);
  }
}

// ─── INPUT ────────────────────────────────────────────────────────────────────
function mousePressed() {
  if (!audioStarted) {
    mic.start();
    audioStarted = true;
  }
}

function keyPressed() {
  if (key === 's' || key === 'S') {
    saveCanvas('tree-seed-' + currentSeed, 'png');
  }

  if (key === 'g' || key === 'G') {
    // saveGif records the next 3 seconds of frames
    saveGif('tree-seed-' + currentSeed + '-anim', 3);
  }

  if (key === 'r' || key === 'R') {
    currentSeed = Math.floor(Math.random() * 99999);
    randomSeed(currentSeed);
    print('New seed:', currentSeed);
  }
}
```

### How each part earns its place

| Code region | What it does |
|---|---|
| `randomSeed(currentSeed)` at top of `draw()` | Re-seeds every frame so the tree structure is determined by `currentSeed`, not by when you ran the sketch. |
| `fft.analyze()` then `getEnergy('bass')` | Populates FFT buffers, then extracts named band energy as 0–255. |
| Three `lerp()` calls | Prevents audio spikes from jerking the tree; the visual parameter chases the real value at a controlled rate. |
| `map(smoothBass, 0, 1, 15, 50)` | Scales the raw 0–1 bass value into a degree range that looks good. Adjust the output range to taste. |
| `rotate(-90)` before drawing | Makes the trunk point upward on screen. p5's default x-axis points right, so rotating the starting frame 90° counterclockwise makes the trunk go up. |
| `if (len < 4) return` | Hard stop on recursion. Without this the tree recurses forever (stack overflow). |
| `random(-6, 6)` angle jitter | Adds organic variation. Because `randomSeed` is called at the top of every frame, this jitter is identical every frame — the tree does not shimmy, it just looks hand-drawn. |
| `saveCanvas` with seed in name | The file name is `tree-seed-42731.png` — the seed is embedded, so you can reproduce it later. |

### Extending to an L-system (optional path)

If you want to replace the recursive function with an L-system, here is the minimal interpreter. Swap `drawBranch` for this:

```javascript
// --- L-system globals ---
let lsAxiom   = 'F';
let lsRules   = { 'F': 'FF+[+F-F-F]-[-F+F+F]' };
let lsAngle   = 25;   // will be driven by bass
let lsString  = lsAxiom;
let lsGen     = 0;

function lsExpand(n) {
  let s = lsAxiom;
  for (let i = 0; i < n; i++) {
    let next = '';
    for (let ch of s) {
      next += lsRules[ch] !== undefined ? lsRules[ch] : ch;
    }
    s = next;
  }
  return s;
}

function drawLSystem(str, stepLen) {
  push();
  translate(width / 2, height * 0.95);
  rotate(-90);
  stroke(120, hueSat, 80, 80);
  strokeWeight(1);

  for (let ch of str) {
    if (ch === 'F') {
      line(0, 0, stepLen, 0);
      translate(stepLen, 0);
    } else if (ch === '+') {
      rotate(lsAngle);
    } else if (ch === '-') {
      rotate(-lsAngle);
    } else if (ch === '[') {
      push();
    } else if (ch === ']') {
      pop();
    }
  }
  pop();
}
```

Call `lsString = lsExpand(4)` once in `setup()` (expanding 5+ generations can produce very long strings — profile before going further), then call `drawLSystem(lsString, 6)` in `draw()`, updating `lsAngle` from `smoothBass` before the call.

### Adding webcam reactivity (alternative to microphone)

Replace the audio block with a capture source:

```javascript
let capture;
let videoBrightness = 0;

function setup() {
  // ... existing setup ...
  capture = createCapture(VIDEO);
  capture.size(80, 60);  // small = fast pixel sampling
  capture.hide();         // don't show the raw video element
}

function sampleBrightness() {
  capture.loadPixels();
  let total = 0;
  let count = 0;
  // Sample every 4th pixel to keep it fast
  for (let i = 0; i < capture.pixels.length; i += 16) {
    let r = capture.pixels[i];
    let g = capture.pixels[i + 1];
    let b = capture.pixels[i + 2];
    total += (r + g + b) / 3;
    count++;
  }
  return count > 0 ? total / count / 255 : 0; // normalize 0–1
}
```

In `draw()`, replace the audio lines:

```javascript
videoBrightness = lerp(videoBrightness, sampleBrightness(), 0.1);
branchAngle = map(videoBrightness, 0, 1, 10, 55);
lengthScale = map(videoBrightness, 0, 1, 0.55, 0.78);
```

Now the tree reacts to how bright the room is, or how much of your face fills the frame. Standing in front of a bright window vs. a dark room produces visibly different tree shapes.

---

## Pitfalls

**1. Forgetting to re-seed inside `draw()`, not just `setup()`.**

If you call `randomSeed()` only in `setup()`, then the random sequence advances through each frame and the tree shape drifts. Put `randomSeed(currentSeed)` as the *first* thing inside `draw()`, before any `random()` call.

**2. Audio not starting due to browser autoplay policy.**

The browser will silently refuse to activate the microphone if you call `mic.start()` anywhere other than a user event handler. The sketch appears to run but all audio values stay at zero. Fix: always call `mic.start()` inside `mousePressed()` or a button click handler. Show the user a prompt ("Click to start audio") so they know a click is required.

**3. Infinite recursion / stack overflow.**

If your termination condition is too weak (e.g., `len < 1` instead of `len < 4`), the branch count explodes. Modern JavaScript engines throw a `Maximum call stack size exceeded` error. The fix: raise the minimum branch length. Also watch for `lengthScale >= 1.0` — a scale at or above 1 means branches never shorten and recursion never stops.

**4. `saveGif` captures a frozen or blank canvas.**

`saveGif` internally drives `draw()` for its duration. If your sketch depends on `millis()` or `frameCount` for animation timing and those are somehow frozen, the GIF will be static. Use frame-to-frame state mutation (as taught in Lesson 3) rather than time-absolute values for anything that should animate in the GIF.

**5. FFT values look right but the visual doesn't respond.**

Check that `fft.analyze()` is called *before* `fft.getEnergy()` in the same frame. `analyze()` populates the internal buffer; `getEnergy()` reads from it. Reversing the order gives you stale data.

**6. Webcam pixels are always zero.**

`loadPixels()` must be called on the capture object every frame before reading `capture.pixels`. It's easy to call it once in `setup()` and assume it stays current — it does not. Put `capture.loadPixels()` at the top of the sampling function.

**7. The GIF filename doesn't include the seed.**

If you use `saveGif('animation', 3)`, the file is named `animation.gif` and you lose the seed link. Always interpolate the seed into the filename: `` `tree-seed-${currentSeed}-anim` ``.

**8. WEBGL mode text is invisible.**

In WEBGL mode, `text()` requires a loaded font. Add `let font; font = loadFont('path/to/font.otf');` in `preload()` and `textFont(font)` in `setup()`. Without this, text calls silently do nothing.

**9. L-system string length explosion.**

Each expansion round multiplies the string length by the production rule's expansion ratio. A rule that turns `F` into 7 characters produces 7^n characters after n generations. Generation 6 could be 117,649 characters; generation 7 is 823,543. Parsing that string every frame is fine; *expanding* it every frame is not. Expand once in `setup()` or whenever the generation count changes via a key press, and cache the result.

**10. The HUD text flickers or becomes unreadable.**

If background is drawn with full opacity, the HUD clears each frame (good). But if you're intentionally accumulating frames (drawing background in `setup()` only, for trail effects), the HUD text accumulates too and becomes an illegible smear. Fix: draw the HUD on a separate `createGraphics()` buffer drawn on top at full opacity every frame, or use `blendMode(BLEND)` only for the HUD layer.

---

## Terms used

**Generative system** — An algorithm that produces visual output from a small set of rules, capable of generating large-scale complexity from a compact description.

**Recursive tree** — A fractal drawing technique where a function draws one branch, then calls itself at the tip to draw child branches, terminating when branch length falls below a threshold.

**L-system (Lindenmayer system)** — A formal grammar-based generative method where a string is iteratively rewritten according to production rules. The resulting string is interpreted as drawing commands.

**Axiom** — The starting string of an L-system before any rewriting occurs.

**Production rule** — In an L-system, the substitution mapping that replaces each symbol with a new substring during each expansion step.

**Termination condition** — The base case in a recursive generative system that stops further recursion (e.g., branch length below a minimum).

**p5.AudioIn** — p5.sound class that accesses the device microphone and provides amplitude readings.

**p5.FFT** — p5.sound class that decomposes an audio signal into frequency-domain bins, enabling analysis of bass, mid, and treble energy separately.

**`getEnergy(band)`** — p5.FFT method that returns the amplitude energy within a named frequency band ('bass', 'lowMid', 'mid', 'highMid', 'treble') as a value 0–255.

**`fft.analyze()`** — Computes the current frequency spectrum and caches it internally. Must be called each frame before `getEnergy()`.

**Amplitude smoothing (lerp)** — Applying `lerp(current, target, factor)` to audio values each frame so rapid spikes in sound produce gradual visual changes rather than sharp jumps.

**`createCapture(VIDEO)`** — p5 function that creates a live webcam stream element, usable as an image source or readable as a pixel array.

**`saveCanvas(name, ext)`** — p5 function that saves the current canvas contents as a PNG or JPG file, triggering a browser download.

**`saveGif(name, seconds)`** — p5 function that records the next N seconds of the sketch and downloads an animated GIF.

**Seedable PRNG** — A pseudo-random number generator whose sequence is fully determined by its initial seed value, enabling reproducible randomness.

**`randomSeed(n)`** — p5 function that sets the seed of the internal PRNG. Calling it with the same value at the start of every frame ensures the random sequence is identical on each frame.

**Autoplay policy** — A browser restriction that prevents audio/video activation until a user gesture (click, keypress) has occurred in the current tab.

**Frame sequence** — A series of individual PNG frames saved during animation that can be stitched into a video using external tools like FFmpeg.

**WEBGL mode** — p5's WebGL-based renderer, enabled by passing `WEBGL` to `createCanvas()`, which shifts the origin to canvas center and enables 3D primitives and lighting.

---

## Going deeper

**Deepen the generative system.** Stochastic L-systems assign probabilities to competing production rules so different branches can follow different expansions — search for "stochastic L-system p5" for community implementations. Space colonization algorithms (for tree-like forms that grow toward attractor points) are another powerful technique that pairs well with audio reactivity.

**Richer audio analysis.** p5.FFT gives you up to 1024 frequency bins. Instead of just bass/treble, try slicing the spectrum into eight bands and mapping each to a separate visual parameter — a tree species for each octave. The `getEnergy(lowFreq, highFreq)` overload lets you define custom band ranges in Hz.

**Video-driven color.** Rather than sampling overall brightness from the webcam, sample hue from a specific region (e.g., top-left quadrant vs. bottom-right) and use the spatial variation to color-code different parts of the tree. The left half of the screen's dominant hue colors left branches; right half colors right branches.

**Frame-accurate video export.** For professional output, use CCapture.js (a third-party library) with p5.js to capture a lossless PNG sequence synchronized to a fixed frame rate, then encode with FFmpeg using `ffmpeg -r 30 -i frame%04d.png -crf 18 output.mp4`. This bypasses the 256-color limit of GIF and gives you full-quality video.

**Reproducibility infrastructure.** Go further than embedding the seed in the filename: serialize the full parameter set (seed, branchAngle range, lengthScale range, color palette) to a JSON blob and append it as a comment in the PNG metadata using a canvas-to-blob pipeline. Now every file is self-describing.

**The bridge to Lesson 10.** You now have a piece with significant per-frame cost: recursion with potentially hundreds of branch draws, FFT analysis, and pixel reads from a video capture. The next rung — Performance and Architecting a Large Sketch — is exactly about measuring where that cost lives, deciding what to cache versus recompute, and structuring a growing sketch so it remains readable when it reaches thousands of lines. The profile-then-fix discipline from Lesson 10 is the tool that lets you push generative complexity further without hitting frame-rate walls.
