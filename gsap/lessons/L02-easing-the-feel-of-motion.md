# Easing: The Feel of Motion
> **Stop accepting default motion**: choose the ease that communicates the right thing, every time.

**Tier:** Beginner  ·  **Lesson handle:** Take the same 800 ms move and render it five times side by side with different eases, then write a one-sentence justification for which ease belongs on an entrance, an exit, and a playful bounce.

---

## Intuition

Imagine a door swinging open. A robot programmed to move at exactly constant speed would look mechanical and unsettling — the door would snap to full-open with no sense of weight or momentum. But a real wooden door has physics: it starts fast (you pushed it), slows as it reaches the wall, and bounces once before settling. That trajectory — fast start, deceleration, subtle overshoot — is what we call an *ease*.

Now imagine you are designing that same door but digitally. You have three questions to answer:

1. Should it *start* fast or slow?
2. Should it *end* fast or slow?
3. Should it overshoot, bounce, or arc smoothly?

Every ease in GSAP is just a named answer to those three questions. `ease: "power2.out"` means "start fast, decelerate to a stop" — like a ball you throw across a table. `ease: "elastic.out(1, 0.3)"` means "overshoot and wobble before settling" — like a rubber band snapping. `ease: "linear"` means "no personality at all, robot door."

Most beginners leave `ease` unset or set it to `"power1.out"` for everything. That is the equivalent of choosing the same font for every word on a page. Easing is *expressive typography for motion*. This lesson teaches you the alphabet.

---

## What's actually happening

### The ease function is just math

Under the hood, every ease is a function that maps a normalized time value `t` (ranging from `0` at the start of the tween to `1` at the end) to a normalized progress value `p` (also nominally `0` to `1`, but can exceed that range for overshoot eases). GSAP multiplies `p` by the total distance to get the current position each frame.

For `linear`, the mapping is trivially `p = t`. For `power2.out`, the mapping is approximately `p = 1 - (1-t)²`. For `elastic.out`, the mapping oscillates above 1 before settling — which is why the element overshoots and springs back.

You never have to write these functions yourself. You just name them. But knowing *why* an elastic ease goes past the endpoint — because `p` briefly exceeds `1.0` — helps you avoid the confusion of "why is my element disappearing off-screen?"

### The three modifiers: in, out, inOut

Every ease family comes in three flavors, determined by *where in the tween the acceleration happens*:

| Modifier | Behavior | Mental model |
|----------|----------|--------------|
| `.in` | Starts slow, accelerates toward the end | A car pulling away from a stoplight |
| `.out` | Starts fast, decelerates toward the end | A car braking smoothly to a stop |
| `.inOut` | Starts slow, peaks in the middle, ends slow | A car accelerating and then braking |

The default when you write just `"power2"` (no modifier) is `.out` for most families — GSAP treats ease-out as the most natural default because things in the physical world tend to decelerate into their final position.

The modifier is appended with a dot:

```js
gsap.to(box, { x: 400, duration: 0.8, ease: "power2.in" });
gsap.to(box, { x: 400, duration: 0.8, ease: "power2.out" });
gsap.to(box, { x: 400, duration: 0.8, ease: "power2.inOut" });
```

### The standard ease families

GSAP ships with a comprehensive built-in set. Here is the practical vocabulary every GSAP developer should know:

#### Power eases (`power1` through `power4`)

The workhorses. They are polynomial curves — the higher the number, the more exaggerated the acceleration.

- `"power1"` — gentle. Good for subtle UI transitions.
- `"power2"` — the most natural-feeling, closest to how physical objects move. The workhorse of professional UI.
- `"power3"` — energetic. Good for hero animations.
- `"power4"` — dramatic. Borders on theatrical. Use sparingly.

`"power1.out"` is essentially what you get when you write `"ease"` in CSS.

#### Sine (`sine`)

A smooth, organic arc based on a sine wave. Gentler than `power1`, with no hard corners anywhere. Excellent for continuous looping animations (breathing, pulsing) because the start and end velocities match, creating seamless loops.

```js
gsap.to(light, { opacity: 0.3, duration: 2, ease: "sine.inOut", yoyo: true, repeat: -1 });
```

#### Expo (`expo`)

Extremely aggressive — starts or ends with almost no movement and then slams into full speed (or vice versa). Visually arresting. Use for dramatic reveals, cinematic entrances, or any moment where you want the viewer to feel a burst of energy. Not for everyday UI — it will feel jarring if overused.

#### Circ (`circ`)

Similar to expo in character but based on a circular arc. Slightly smoother at the extremes. A useful middle ground between `power4` and `expo` when you want dramatic without quite as much snap.

#### Back (`back`)

Introduces a small overshoot — the element briefly passes its target, then settles. The amount of overshoot is configurable:

```js
ease: "back.out(1.7)"   // default overshoot amount, feels natural
ease: "back.out(3)"     // exaggerated, playful
ease: "back.in(2)"      // anticipation before launch, like a wind-up
```

`back.out` is ideal for UI elements that *arrive* — modals, tooltips, card pops — because the slight overshoot signals "I'm here!" `back.in` creates a wind-up anticipation, good before an element flies off screen.

#### Elastic (`elastic`)

The rubber band. The element oscillates past the target multiple times before settling. Parameters control amplitude and period:

```js
ease: "elastic.out(1, 0.3)"   // amplitude=1, period=0.3 (default, moderate wobble)
ease: "elastic.out(1, 0.6)"   // longer period = fewer, slower oscillations
ease: "elastic.out(2, 0.3)"   // larger amplitude = bigger overshoot swings
```

Elastic is the most attention-commanding ease in the library. Use it for delightful micro-interactions (a checkmark confirming success, a badge animating in) and almost never for navigation or layout transitions where it will feel chaotic.

#### Bounce (`bounce`)

Simulates a ball bouncing off the floor — discrete impacts, each smaller than the last. Unlike elastic, it never passes the target; it only approaches from one side and rebounds.

```js
ease: "bounce.out"   // bounces as it arrives (like dropping something)
ease: "bounce.in"    // bounces as it leaves (unusual, good for exits in games)
```

Bounce is more literal and less elegant than elastic. It works well for playful, game-like interfaces and less well for refined product UIs.

#### Steps (`steps`)

Not a smooth curve at all — a quantized, staircase function that jumps between discrete states. Essential for sprite animation.

```js
ease: "steps(12)"   // jumps through 12 equal steps across the duration
```

If you have a sprite sheet with 12 frames and want to step through them, `steps(12)` is your tool. Used with background-position, it drives traditional frame-by-frame animation.

### Configurable eases via parameters

Several families — `back`, `elastic`, `rough`, and `slow` — accept parameters that tune their behavior. The syntax is always a string with the parameters in parentheses:

```js
ease: "elastic.out(1, 0.3)"
ease: "back.out(1.7)"
ease: "slow(0.7, 0.7, false)"   // custom slow-motion ease
```

These are not arbitrary numbers — each parameter has a specific meaning documented in the GSAP reference and visualizable in the ease visualizer. When you change them, immediately check the visualizer to see the effect.

### The GSAP Ease Visualizer

GreenSock maintains a live ease visualizer at `gsap.com/ease-visualizer`. This is not a nice-to-have — it is a core part of the workflow. When you select an ease family and drag the parameter sliders, the visualizer shows you:

1. The curve shape (how progress changes over time).
2. A live preview animation of a box moving with that ease.
3. The exact string to paste into your code.

Make this your first stop when choosing or tuning an ease. The muscle memory you want is: need a new ease → open visualizer → play → copy string → paste.

---

## The workflow (copy this)

This is the procedure for any new animation where you need to pick an ease:

**1. Define the role of the animation.**
Ask: Is this an *entrance* (something appearing), an *exit* (something leaving), a *state change* (something transforming in place), or an *attention-getter* (a wiggle, bounce, or highlight)?

**2. Pick a family based on the role.**
Use the table in the "Matching ease to intent" section below as your first filter.

**3. Pick the modifier.**
- Entrance → `.out` (fast arrival, settles naturally)
- Exit → `.in` (accelerates away, doesn't linger)
- State change → `.inOut` (symmetrical, reads as deliberate)
- Attention-getter → `.out` or `.inOut`, often with overshoot (back/elastic)

**4. Open the ease visualizer.**
Go to `gsap.com/ease-visualizer`, select your family + modifier, tune any parameters. Watch the preview until it feels right.

**5. Paste the string and run your animation.**
Check it in context — does the eased element feel connected to the surrounding UI, or does it feel like a stranger? Adjust one step up or down in intensity (e.g. `power2` → `power3`) as needed.

**6. Compare against linear.**
Temporarily set `ease: "linear"` and play both back. If linear looks *better* or *the same*, your chosen ease may be too subtle or wrong for the context. Most of the time this comparison will reveal exactly how much personality your original ease was adding.

---

## Produce the artifact

Build this side-by-side comparison in a single HTML file. The goal is to *see* five eases on the same motion and write justifications, not just memorize names.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L02 — Five Eases, One Move</title>
  <script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
  <style>
    body {
      font-family: system-ui, sans-serif;
      background: #0f0f11;
      color: #e0e0e0;
      padding: 40px;
    }
    .row {
      display: flex;
      align-items: center;
      margin-bottom: 32px;
      gap: 16px;
    }
    .label {
      width: 180px;
      font-size: 14px;
      color: #aaa;
      flex-shrink: 0;
    }
    .label strong {
      display: block;
      color: #fff;
      font-size: 16px;
      margin-bottom: 4px;
    }
    .track {
      flex: 1;
      height: 48px;
      background: #1a1a22;
      border-radius: 8px;
      position: relative;
      overflow: hidden;
    }
    .box {
      width: 48px;
      height: 48px;
      border-radius: 6px;
      position: absolute;
      left: 0;
      top: 0;
    }
    button {
      margin-top: 24px;
      padding: 10px 28px;
      background: #6c63ff;
      color: #fff;
      border: none;
      border-radius: 6px;
      font-size: 15px;
      cursor: pointer;
    }
    button:hover { background: #5549ee; }

    /* Five distinct box colors */
    .row:nth-child(1) .box { background: #ff6b6b; }
    .row:nth-child(2) .box { background: #ffa500; }
    .row:nth-child(3) .box { background: #4ecdc4; }
    .row:nth-child(4) .box { background: #a8e6cf; }
    .row:nth-child(5) .box { background: #c79af5; }
  </style>
</head>
<body>

  <h1 style="margin-bottom: 8px;">Five Eases, One Move</h1>
  <p style="color: #888; margin-bottom: 32px;">
    Every box travels the same distance in 800 ms. The only difference is the ease.
  </p>

  <!-- Row 1: linear -->
  <div class="row">
    <div class="label">
      <strong>linear</strong>
      Constant velocity. No personality.
    </div>
    <div class="track">
      <div class="box" id="b1"></div>
    </div>
  </div>

  <!-- Row 2: power2.in -->
  <div class="row">
    <div class="label">
      <strong>power2.in</strong>
      Slow start, accelerates out.
    </div>
    <div class="track">
      <div class="box" id="b2"></div>
    </div>
  </div>

  <!-- Row 3: power2.out -->
  <div class="row">
    <div class="label">
      <strong>power2.out</strong>
      Fast start, decelerates in.
    </div>
    <div class="track">
      <div class="box" id="b3"></div>
    </div>
  </div>

  <!-- Row 4: back.out(1.7) -->
  <div class="row">
    <div class="label">
      <strong>back.out(1.7)</strong>
      Arrives and slightly overshoots.
    </div>
    <div class="track">
      <div class="box" id="b4"></div>
    </div>
  </div>

  <!-- Row 5: elastic.out(1, 0.3) -->
  <div class="row">
    <div class="label">
      <strong>elastic.out(1, 0.3)</strong>
      Overshoots and springs back.
    </div>
    <div class="track">
      <div class="box" id="b5"></div>
    </div>
  </div>

  <button id="playBtn">Play all</button>

  <script>
    // Each track is 100% wide; we animate from x:0 to track.width - box.width.
    // We use a percentage-based approach so it works at any viewport size.
    // GSAP animates x in px, so we compute the travel distance from the track.

    function getTravelDistance() {
      // Track flex-1 width minus box width
      const track = document.querySelector(".track");
      return track.clientWidth - 48;
    }

    function resetAll() {
      gsap.set(["#b1","#b2","#b3","#b4","#b5"], { x: 0 });
    }

    function playAll() {
      resetAll();
      const d = getTravelDistance();
      const dur = 0.8;

      gsap.to("#b1", { x: d, duration: dur, ease: "linear" });
      gsap.to("#b2", { x: d, duration: dur, ease: "power2.in" });
      gsap.to("#b3", { x: d, duration: dur, ease: "power2.out" });
      gsap.to("#b4", { x: d, duration: dur, ease: "back.out(1.7)" });
      gsap.to("#b5", { x: d, duration: dur, ease: "elastic.out(1, 0.3)" });
    }

    document.getElementById("playBtn").addEventListener("click", playAll);

    // Play once on load after a short pause
    gsap.delayedCall(0.3, playAll);
  </script>

</body>
</html>
```

### Your task after building this

Run the file in a browser and click Play several times. Then answer these three questions in a comment at the bottom of the `<script>` block:

```js
/*
  JUSTIFICATIONS:
  Entrance ease (element appearing on screen): ____________
    Why: ____________

  Exit ease (element leaving screen): ____________
    Why: ____________

  Playful bounce/attention-getter: ____________
    Why: ____________
*/
```

There is no single correct answer — but the reasoning matters. Here is the argument a senior animator would make:

- **Entrance:** `power2.out` — it arrives with energy and decelerates into place, which signals "I have arrived, look at me." An ease-in entrance would start invisibly slow and accelerate away from the viewer just as it reaches its resting point, which reads as awkward.
- **Exit:** `power2.in` — starts gently (so the user sees the element begin to leave) and accelerates out of frame, which feels like it is being *pulled away*. Ease-out on an exit decelerates toward the edge of the screen and then stops — creating a "bang into the wall" feeling.
- **Playful bounce:** `elastic.out(1, 0.3)` — the overshoot and return are inherently joyful and communicate energy and life. The elastic ease is the one that makes a checkmark feel like a celebration instead of a chore.

---

## Matching ease to intent

This table is a quick-reference cheat sheet. It is opinionated but grounded in established animation principles (primarily from Disney's Twelve Principles of Animation and industry practice in UI motion design).

| Intent | Recommended ease | Why |
|--------|-----------------|-----|
| Element entering the viewport | `power2.out` or `power3.out` | Energy on arrival, settles naturally |
| Element leaving the viewport | `power2.in` or `power3.in` | Accelerates away, does not linger |
| Modal / overlay appearing | `back.out(1.7)` | Slight overshoot signals presence |
| Modal / overlay disappearing | `power2.in` | Quick, decisive, gets out of the way |
| State change (toggle, tab switch) | `power2.inOut` | Symmetrical, reads as deliberate action |
| Looping idle animation | `sine.inOut` | Smooth arc, seamless yoyo loop |
| Hero cinematic reveal | `expo.out` | Dramatic slam to a stop |
| Playful success / delight micro-interaction | `elastic.out(1, 0.3)` | Wobble communicates joy |
| Sprite / frame-by-frame character | `steps(n)` | Quantized jumps, no interpolation |
| Dragging / scrubbing | `linear` | Let the user's input define the motion |
| Attention pulse / shake | `power1.inOut` with `yoyo: true` | Gentle rhythmic pulse without distracting |

---

## Pitfalls

### Pitfall 1: Using `ease: "elastic.out"` for layout transitions

**The mistake:** Elastic eases look cool in isolation. Developers apply them to everything — accordion opens, sidebar slides, content reflows.

**Why it fails:** Elastic animations oscillate past the target. If the layout shifts while the element is mid-oscillation, downstream elements that depend on that space jump around. Elastic also has a longer effective duration than its `duration` value suggests (the tail of the wobble adds perceived time). On a navigation animation that should feel snappy and decisive, elastic feels broken.

**The fix:** Reserve elastic for decorative, isolated elements. Use `back.out` (which overshoots once and stops) for interface arrivals. Use `power2.out` for anything structural.

---

### Pitfall 2: Setting ease-in on entrances

**The mistake:** `ease: "power2.in"` looks like the "energetic" choice. Beginners apply it to sliding elements and wonder why the animation feels slow and anticlimactic.

**Why it fails:** `.in` means *slow start*. An element entering the screen starts out invisible and then starts barely moving — the viewer misses the start of the animation entirely and catches only the ending burst.

**The fix:** Entrances almost always want `.out`. Think of the element as being *thrown* onto the screen: it arrives with momentum and decelerates into its resting place.

---

### Pitfall 3: Confusing `"power2"` with `"Power2"` or `"Power2.Out"`

**The mistake:** Ease strings are case-sensitive. `"Power2.Out"` throws a console warning (or silently falls back) because GSAP expects lowercase.

**The fix:** Always write eases in lowercase: `"power2.out"`, `"elastic.out(1, 0.3)"`, `"back.inOut"`. If your animation feels wrong and you can't figure out why, check the console for `Invalid ease` warnings.

---

### Pitfall 4: Not checking the ease visualizer before guessing parameters

**The mistake:** A developer decides `"elastic.out(1, 0.3)"` is not quite right, changes it to `"elastic.out(2, 0.8)"` and refreshes, then changes it again and refreshes. After five rounds they are further from a good result than when they started.

**Why it fails:** Elastic parameters interact non-linearly. You cannot reason about them without seeing the curve.

**The fix:** Open the ease visualizer first. Drag the sliders until the curve looks like what you want. Copy the generated string. One round trip, not five.

---

### Pitfall 5: Applying a long elastic or bounce ease inside a short `duration`

**The mistake:** `gsap.to(el, { x: 100, duration: 0.2, ease: "elastic.out(1, 0.3)" })`.

**Why it fails:** Elastic eases need time to oscillate. At 200 ms, the wobble is so compressed it reads as a glitch, not an animation.

**The fix:** Elastic works best at `0.6s` or longer. If you need something fast and snappy, use `back.out(2)` — it overshoots once with no oscillation and can read well at even `0.3s`.

---

### Pitfall 6: Setting ease on a timeline instead of individual tweens when you need variety

**The mistake:** A developer sets `ease: "power3.out"` on the `gsap.timeline()` constructor and expects it to apply to all tweens inside.

**What actually happens:** The `defaults` property on a timeline sets the default for tweens that don't specify their own ease — but all tweens will share the same ease. If your entrances, exits, and attention-getters all live in one timeline, they all feel the same.

**The fix:** Set `defaults: { ease: "power2.out" }` on the timeline for your baseline, then override per-tween where the intent differs:

```js
const tl = gsap.timeline({ defaults: { duration: 0.6, ease: "power2.out" } });
tl.to(".hero", { y: 0, opacity: 1 });            // uses default ease
tl.to(".tagline", { y: 0, opacity: 1 });          // uses default ease
tl.to(".cta", { scale: 1, ease: "back.out(2)" }); // overrides to back
```

---

## Terms used

**Ease function** — A mathematical function that maps normalized time `t` (0–1) to normalized progress `p` (0–1, or outside that range for overshoot eases). Determines the velocity profile of a tween.

**Ease-in (`.in`)** — The acceleration happens at the *end*. Starts slow, finishes fast.

**Ease-out (`.out`)** — The acceleration happens at the *beginning*. Starts fast, finishes slow. The most natural-feeling direction; objects in the physical world decelerate into rest.

**Ease-inOut (`.inOut`)** — Accelerates through the midpoint, decelerates on both sides. Symmetrical. Reads as deliberate and controlled.

**Linear ease** — Constant velocity throughout. No personality, no feel of weight.

**Power ease** (`power1`–`power4`) — Polynomial eases. Higher numbers are more dramatic. The most versatile family for general UI.

**Sine ease** — Based on a sinusoidal curve. Extremely smooth, good for loops.

**Expo ease** — Extremely steep polynomial. Dramatic, cinematic. Use sparingly.

**Circ ease** — Based on a circular arc. Similar character to expo, slightly softer at extremes.

**Back ease** — Includes a brief overshoot past the target before settling. Amount of overshoot controlled by a parameter.

**Elastic ease** — Oscillates past the target multiple times before settling, like a spring. Controlled by amplitude and period parameters.

**Bounce ease** — Approaches the target from one side and bounces multiple times, like a ball hitting the floor.

**Steps ease** — Quantized, staircase jump. No interpolation between frames. Used for sprite animation.

**Ease visualizer** — The interactive tool at `gsap.com/ease-visualizer` for previewing and generating ease strings. Should be opened before tuning parameters.

**Amplitude (elastic)** — Controls how far the elastic ease overshoots. First parameter in `"elastic.out(amplitude, period)"`.

**Period (elastic)** — Controls how quickly the oscillations repeat. Smaller = faster oscillation, more bounces. Second parameter in `"elastic.out(amplitude, period)"`.

**Overshoot (back)** — How far past the target the `back` ease travels before returning. Controlled by the single parameter in `"back.out(overshoot)"`.

---

## Going deeper

Now that you can *choose* an ease with intention, the next challenge is *sequencing* multiple tweens so they feel like one coherent piece of choreography rather than a pile of individual animations happening at the same time.

**Next up — L03: Timelines: Sequencing and Playback Control.** You will meet `gsap.timeline()`, learn the position parameter (the most powerful and most misunderstood feature in GSAP), and discover that a timeline is not just a list of tweens — it is a controllable, reversible, seekable playback object that you can hand off to a scroll handler, a click event, or a state machine.

The bridge concept to carry forward: the ease you choose for a tween is about the feel of *that one move*. The timeline is about the feel of *the composition as a whole*. Good animation needs both.

---

*Verify all API details — ease string syntax, available families, and visualizer location — against the current GSAP documentation, as these may evolve across major versions.*
