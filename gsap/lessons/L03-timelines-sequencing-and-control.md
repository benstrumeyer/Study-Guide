# Timelines: Sequencing and Playback Control
> **One object, total control**: A timeline turns a pile of tweens into a single, seekable, reversible, composable animation object.

**Tier:** Novice  ·  **Lesson handle:** Build a multi-step intro sequence (logo, headline, CTA) as a single timeline using the position parameter and labels, then expose play/pause/reverse buttons that drive the whole sequence as one object.

---

## Intuition

In L01 you wrote tweens. A tween is a great atomic unit — it describes what happens to one target over a fixed window of time. But real interfaces don't animate one thing. They orchestrate many things: a logo fades in, then a headline slides up 200ms later, then a CTA button pops in just as the headline lands. If you wire that with three independent `gsap.to()` calls and a pile of `delay` properties you get spaghetti. Change the logo duration and suddenly every downstream delay number is wrong. Add a fourth element and you're doing arithmetic in your head.

A **timeline** is the fix. Think of it like a film editor's timeline: a horizontal strip of time with clips placed at specific positions. Each clip is a tween. You decide where each clip starts on the strip. Once the strip is complete, you can hand it to someone and say "play this", "pause here", "go backwards", or "skip to the three-second mark" — and the entire composition obeys as one thing.

The key insight is that **a timeline is itself an animation object**. It has a `play()`, a `pause()`, a `seek()`, a `timeScale`. Once you've built it, it behaves identically to a single tween from the outside. That means you can pause an entire complex sequence with one method call, reverse it with one method call, or nest it inside a parent timeline. The architecture scales cleanly from two tweens to two hundred.

---

## What's actually happening

### The timeline is a container with its own playhead

When you call `gsap.timeline()`, GSAP creates a new animation object with its own internal clock — a playhead that moves from 0 to the timeline's total duration. Each tween you add to the timeline gets placed at a specific offset on that internal clock.

As the playhead advances, GSAP checks which tweens are active at that moment and updates their targets accordingly. If you `seek(2)` on a timeline that's four seconds long, GSAP instantly moves the playhead to the 2-second mark and renders every tween's state as it would appear at that exact moment — even tweens that haven't "played" yet (they jump to their starting state) and tweens that have "finished" (they sit at their ending state).

This is different from chained `delay` values. With delays, each tween has an absolute start time baked in at creation. If you change the first tween's duration, the second tween's start time doesn't automatically shift. With a timeline, every position is relative to the container's playhead, so changing one tween's duration propagates naturally throughout the sequence.

### Tweens added to a timeline lose their independence

Once a tween lives inside a timeline, it delegates its playback to the parent. You don't call `tween.play()` — you call `timeline.play()`. The timeline drives the playhead; the tween just responds to where it is. This is important to understand when debugging: if your tween isn't animating, check whether the parent timeline is paused, not just the tween itself.

### The position parameter: the single most important concept in this lesson

Every method that adds a tween to a timeline — `to()`, `from()`, `fromTo()`, `add()` — accepts an optional **position parameter** as its last argument. This parameter tells GSAP *where on the timeline's internal clock* to place the start of that tween.

Three forms:

| Form | Example | Meaning |
|---|---|---|
| Absolute time (number) | `1.5` | Place the tween at exactly 1.5 seconds from the timeline's start |
| Relative offset (string) | `"+=0.5"` | Place the tween 0.5 seconds *after the end of the previous tween* |
| Relative offset (string) | `"-=0.2"` | Place the tween 0.2 seconds *before the end of the previous tween* (overlap) |
| Label (string) | `"intro"` | Place the tween at the position of the named label |
| Label + offset (string) | `"intro+=0.3"` | 0.3 seconds after the label named "intro" |

When you omit the position parameter entirely, GSAP uses `">="` — "start immediately after the previous tween ends." That default produces a purely sequential chain, which is the most common starting point. But real motion design almost never wants perfectly sequential: you want overlap, staggered arrivals, and precisely orchestrated delays. The position parameter is how you get all of that without a single `delay` property.

### `defaults` inheritance

`gsap.timeline()` accepts a configuration object with a `defaults` key. Any property in `defaults` is inherited by every tween added to that timeline, unless the tween overrides it explicitly. This is primarily useful for setting a shared ease or duration so you don't repeat yourself:

```js
const tl = gsap.timeline({ defaults: { duration: 0.6, ease: "power2.out" } });
tl.from(".logo", { opacity: 0 });       // inherits duration 0.6, ease power2.out
tl.from(".headline", { y: 40, opacity: 0 }); // same
```

Change `defaults.duration` in one place and every tween in the sequence updates. This is the timeline's version of a CSS custom property.

### Playback controls

A timeline exposes the same playback API as a tween. The ones you'll use most:

| Method | What it does |
|---|---|
| `tl.play()` | Start or resume from current position |
| `tl.pause()` | Freeze at current position |
| `tl.reverse()` | Play backwards from current position |
| `tl.restart()` | Jump to the beginning and play forward |
| `tl.seek(time)` | Jump the playhead to `time` (seconds) without playing |
| `tl.seek("labelName")` | Jump to a named label |
| `tl.timeScale(n)` | Play at `n` times normal speed; 0.5 is half speed, 2 is double |
| `tl.progress(0-1)` | Get or set the timeline's progress as a 0–1 fraction |
| `tl.totalDuration()` | Returns the full duration including repeats |

These work at any point — before, during, or after the animation completes. A timeline remembers its position even when paused, so `tl.reverse()` called after completion plays the entire sequence backwards from the end.

### Labels

Labels are named markers you plant at specific positions in a timeline. They serve two purposes: as position targets for subsequent tweens (place this tween at label "intro"), and as seek targets for playback control (jump to label "outro" when the user clicks a button). Add them with `tl.addLabel("name", position)` or embed them inline in the chain with `tl.addLabel("name")` at the current insertion point.

### Nesting timelines

Because a timeline is itself an animation object, you can add one timeline to another using `.add()`. The child timeline plays as if it were a single tween at whatever position you specify. This is the key to composable animation: build a reusable "card reveal" timeline as a standalone function, then `.add()` it wherever you need it. Nesting works to any depth.

---

## The workflow (copy this)

1. **Create the timeline once.** Call `gsap.timeline()` at the top of your animation scope. Give it a `paused: true` option if you want manual control over when it starts. Capture the return value in a variable — you'll need it for playback control.

2. **Set shared defaults.** If most tweens share a duration or ease, put them in `{ defaults: { ... } }` rather than repeating them per tween.

3. **Add tweens with the position parameter in mind.** Start by accepting the default sequential behavior. Then go back and introduce overlaps or early starts using `-=` where the motion design calls for it. Do not reach for raw `delay` properties — use the position parameter instead.

4. **Add labels at meaningful moments.** Anywhere you might want to seek, branch, or trigger a side effect, add a label. Think of labels as named chapters.

5. **Wire playback controls.** Attach `play()`, `pause()`, `reverse()`, and `restart()` to UI controls. Point them all at the same timeline variable. The entire sequence obeys.

6. **Test with `timeScale`.** Set `tl.timeScale(0.25)` during development so you can see exactly what's happening at each moment without waiting through full-speed animation. Remove before shipping.

7. **Nest if you repeat.** If you find yourself writing the same sequence of tweens in two places, extract it into a function that returns a fresh timeline, then `.add()` the result wherever needed.

---

## Produce the artifact

Below is a complete, runnable implementation of a three-element intro sequence — logo, headline, CTA — driven by a single timeline with play/pause/reverse controls. Read it carefully, then build it from scratch in your own environment.

### HTML skeleton

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L03 — Timeline Demo</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: #0d0d0d;
      font-family: system-ui, sans-serif;
      gap: 2rem;
    }

    /* --- stage --- */
    .stage {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 1.5rem;
    }

    .logo {
      width: 80px;
      height: 80px;
      border-radius: 50%;
      background: linear-gradient(135deg, #6c63ff, #e040fb);
    }

    .headline {
      font-size: 2.5rem;
      font-weight: 700;
      color: #fff;
      letter-spacing: -0.02em;
    }

    .cta {
      padding: 0.75rem 2rem;
      border-radius: 9999px;
      background: #6c63ff;
      color: #fff;
      font-size: 1rem;
      font-weight: 600;
      border: none;
      cursor: pointer;
    }

    /* --- controls --- */
    .controls {
      display: flex;
      gap: 0.75rem;
    }

    .controls button {
      padding: 0.5rem 1.25rem;
      border-radius: 6px;
      border: 1px solid #333;
      background: #1a1a1a;
      color: #ccc;
      font-size: 0.875rem;
      cursor: pointer;
      transition: background 0.15s;
    }

    .controls button:hover { background: #2a2a2a; }
  </style>
</head>
<body>

  <div class="stage">
    <div class="logo"></div>
    <h1 class="headline">Hello, World.</h1>
    <button class="cta">Get started</button>
  </div>

  <div class="controls">
    <button id="btn-play">Play</button>
    <button id="btn-pause">Pause</button>
    <button id="btn-reverse">Reverse</button>
    <button id="btn-restart">Restart</button>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
  <script src="intro.js"></script>
</body>
</html>
```

### JavaScript — `intro.js`

```js
// ─── 1. Create the timeline ───────────────────────────────────────────────
//
//  paused: true — we control when it starts, not GSAP.
//  defaults     — every tween inside inherits these unless overridden.
//
const tl = gsap.timeline({
  paused: true,
  defaults: {
    duration: 0.7,
    ease: "power3.out",
  },
});


// ─── 2. Build the sequence ────────────────────────────────────────────────
//
//  Each .from() call returns the timeline itself, so we can chain.
//  The position parameter (last argument) controls placement.
//
//  .logo — starts at position 0 (default: immediately after the previous
//  tween ends; since this is the first tween, that's 0).
tl.from(".logo", {
  scale: 0,
  opacity: 0,
  ease: "back.out(1.7)",   // override the default ease just for this tween
  duration: 0.8,           // override the default duration
});

//  .headline — starts 0.15 s before the logo finishes (overlap).
//  The "-=0.15" is relative to the end of the *previous* tween.
tl.addLabel("headline-start")  // plant a label here so we can seek to it
  .from(".headline", {
    y: 40,
    opacity: 0,
  }, "-=0.15");

//  .cta — starts 0.1 s before the headline finishes.
//  Also a good moment for a label so the "outro" section can reference it.
tl.addLabel("cta-start")
  .from(".cta", {
    scale: 0.8,
    opacity: 0,
    duration: 0.5,
  }, "-=0.1");

//  A label at the very end — useful for debugging and for a "finished" hook.
tl.addLabel("done");


// ─── 3. Wire playback controls ────────────────────────────────────────────
//
//  All four buttons talk to the SAME timeline object.
//  The entire sequence — all three elements — obeys as one unit.
//
document.getElementById("btn-play").addEventListener("click", () => tl.play());
document.getElementById("btn-pause").addEventListener("click", () => tl.pause());
document.getElementById("btn-reverse").addEventListener("click", () => tl.reverse());
document.getElementById("btn-restart").addEventListener("click", () => tl.restart());


// ─── 4. Autoplay on load ─────────────────────────────────────────────────
//
//  Since paused: true, nothing runs until we call play().
//  A short setTimeout gives the browser a frame to paint before animating.
//
setTimeout(() => tl.play(), 100);


// ─── Developer shortcut: inspect in console ──────────────────────────────
//
//  Open DevTools and type:
//    tl.seek("headline-start")  — jump to the headline moment
//    tl.timeScale(0.25)         — slow down to 1/4 speed
//    tl.progress(0.5)           — jump to the halfway point
//
window.tl = tl; // expose for console experiments
```

### What to observe after building it

- Click **Pause** mid-animation. All three elements freeze simultaneously. There is no per-tween cancellation — one pause stops the world.
- Click **Reverse** from any paused position. The sequence runs backwards through all three elements in exact reverse order, including the overlaps.
- Click **Restart**. The elements snap back to their `from` states and play again from the top.
- In the browser console, run `tl.seek("headline-start")` and then `tl.play()`. The logo is already in its final position; only the headline and CTA animate.
- Run `tl.timeScale(0.15)` and then `tl.restart()`. Watch the overlap between the logo and headline in slow motion. That `-=0.15` overlap is subtle at full speed; at slow motion you see exactly what it buys you.

### Extension challenge

Once the base version works, try these one at a time:

1. Add a fourth element — a subheadline paragraph — positioned with an absolute time value instead of a relative offset. Compare how that feels vs. `-=`.
2. Extract a function `makeIntroTimeline()` that returns a fresh timeline each time. Call it twice and `.add()` both returned timelines into a master timeline spaced 0.5 seconds apart. Observe that the second sequence starts cleanly after the first.
3. Wire a range `<input type="range" min="0" max="100">` to `tl.progress(value / 100)` on its `input` event. You've built a manual scrubber — the foundation of the scroll-linked animations you'll build in L05.

---

## Pitfalls

### Pitfall 1: Using `delay` inside a timeline

**Symptom:** A tween inside a timeline has a `delay: 0.5` property, so you expect it to start 0.5 seconds after the previous one. Instead it either overlaps strangely or the timing is confusing.

**What's happening:** Inside a timeline, `delay` is applied *relative to the tween's calculated start position*. It does not participate in the timeline's automatic position tracking. If GSAP calculated the tween's start as 1.2s, adding `delay: 0.5` pushes it to 1.7s — but the *next* tween's default start is still calculated from 1.2s, not 1.7s. The sequence de-syncs.

**Fix:** Remove all `delay` from timeline tweens. Use the position parameter exclusively. `"-=0"` is zero overlap; `"+=0.5"` is a 0.5s gap; `"1.5"` is absolute. Let the position parameter own all timing decisions.

---

### Pitfall 2: Forgetting `paused: true` and being surprised by autoplay

**Symptom:** You build a timeline and wire it to a button, but the animation fires immediately on page load before the user clicks anything.

**What's happening:** By default, `gsap.timeline()` starts playing immediately on creation. If you haven't added `paused: true`, the animation runs the moment the JavaScript executes.

**Fix:** Add `paused: true` to the timeline's config object whenever you want manual control:

```js
const tl = gsap.timeline({ paused: true });
```

This is the single most common source of "why is my animation playing at the wrong time" bugs.

---

### Pitfall 3: Calling `play()` on a completed timeline and getting nothing

**Symptom:** After the animation finishes, you click the play button and nothing happens.

**What's happening:** When a timeline completes, its playhead sits at the end (progress = 1). `play()` on a completed timeline moves forward from the current position — but the current position is already the end, so there's nowhere to go.

**Fix:** Use `restart()` if you want to play from the beginning. Use `reverse()` if you want to play backwards from the current (finished) position. Use `play()` only when the timeline is paused mid-sequence. If your UI only has a single "play" button, consider using `tl.reversed() ? tl.play() : tl.restart()` to handle both cases gracefully.

---

### Pitfall 4: Mutating the timeline after it has started

**Symptom:** You add tweens to a timeline mid-animation (inside an event handler or a callback), and the timing is wrong or tweens are skipped.

**What's happening:** Adding tweens while a timeline is playing forces GSAP to recalculate the timeline's total duration and the internal positions of all subsequent tweens. This works in simple cases but can produce unexpected behavior, especially near the end of the sequence or with complex position parameters.

**Fix:** Build the entire timeline before playing it. If you genuinely need to add animations dynamically, create a separate timeline for those additions rather than mutating the original.

---

### Pitfall 5: Confusing relative offset reference point

**Symptom:** You use `"-=0.3"` expecting a 0.3-second overlap with the previous tween, but the overlap amount is wrong.

**What's happening:** The `"-="` offset is relative to the **end of the most recently added tween** — not the end of the most recently *completed* tween, and not the current playhead. If the previous tween was 0.5 seconds long, `"-=0.3"` starts the new tween 0.3 seconds before the previous one would have ended, so there's 0.3 seconds of overlap. If you place a tween at an absolute time and the *most recently added* tween ends before that, the relative offset is still calculated from that most-recently-added tween's end, not from your absolute placement.

**Fix:** When timing gets complex, use labels as anchors instead of relative offsets. Labels are stable reference points that don't shift as you add more tweens. `"intro+=0.5"` always means 0.5 seconds after the "intro" label, no matter what else you add to the sequence.

---

### Pitfall 6: Forgetting that `reverse()` plays backward from current position

**Symptom:** You call `tl.reverse()` at the start of the animation (position near 0) and nothing visually changes because there's almost nothing to reverse.

**What's happening:** `reverse()` moves the playhead backward from wherever it currently is. If the playhead is at t=0.1, reversing plays 0.1 seconds backward — almost imperceptible.

**Fix:** If you want to play the full sequence in reverse, either let it complete first, or call `tl.seek(tl.totalDuration()); tl.reverse()` to jump to the end and reverse from there. Alternatively, use `tl.progress(1); tl.reverse()`.

---

### Pitfall 7: Nesting a paused child timeline inside a parent

**Symptom:** You add a child timeline to a parent with `.add()`, but the child never plays.

**What's happening:** The child timeline's own `paused` state is respected even inside a parent. A paused child stays paused even when the parent's playhead reaches it.

**Fix:** Do not set `paused: true` on a timeline you intend to nest. The `paused` option is for top-level timelines that you control manually. Timelines meant to be nested should be created and returned without `paused: true`.

---

## Terms used

**timeline** — A GSAP animation container that holds tweens positioned on an internal time axis. Itself an animation object with full playback control.

**position parameter** — The optional last argument to timeline tween methods (`to`, `from`, `fromTo`, `add`). Accepts a number (absolute time in seconds), a relative string (`"+=0.5"`, `"-=0.2"`), a label name, or a label+offset string. Controls where on the timeline's internal clock a tween is placed.

**label** — A named marker at a specific position in a timeline. Used as a seek target (`tl.seek("intro")`) and as a position anchor for subsequent tweens (`"intro+=0.3"`).

**playhead** — The internal cursor that tracks the timeline's current position. Moved forward by `play()`, backward by `reverse()`, and snapped to any position by `seek()` or `progress()`.

**`defaults`** — A key in the `gsap.timeline()` config object whose properties are inherited by every tween added to that timeline unless overridden.

**`paused: true`** — A flag on `gsap.timeline()` that prevents the timeline from auto-playing on creation. The timeline waits for an explicit `play()` call.

**`timeScale`** — A multiplier on playback speed. `tl.timeScale(0.5)` plays at half speed; `tl.timeScale(2)` at double speed. Invaluable for debugging and for dynamic slow-motion effects.

**`reverse()`** — Plays the timeline backward from the current playhead position. Does not reset position before reversing.

**`seek()`** — Instantly moves the playhead to a time (in seconds) or a label name, rendering all tweens at that moment without playing.

**`progress()`** — Gets or sets the timeline's position as a normalized 0–1 value (0 = start, 1 = end). Useful for scrubbing and scroll-linked control.

**nesting** — Placing one timeline inside another via `.add()`. The child timeline plays as a unit at whatever position you specify in the parent. Enables composable, reusable animation modules.

---

## Going deeper

You now have a composable, controllable animation system. Two immediate paths branch from here.

**Stagger and keyframes (L04):** The next rung takes the timeline skills you just built and adds density — animating many targets with one declaration (stagger) and packing multi-step motion into a single tween (keyframes). Both compose naturally with timelines. If you want your logo reveal to cascade across five logo fragments, or your CTA to pulse twice before settling, that's the lesson.

**Revisit the position parameter with complex sequences:** Before moving to L04, take an existing timeline you've built and intentionally try all five position parameter forms on it — absolute, `+=`, `-=`, label, and label+offset. Draw the resulting timeline on paper or in a tool like the GSAP Timeline Visualizer (available in GreenSock's tools). The position parameter rewards time spent with it; it's the single mechanism that unlocks everything from precise choreography to scroll-scrubbed motion.

**One-line bridge to L04:** Stagger is what happens when you want your timeline's power applied to a *group* of elements simultaneously — with each element offset by a rhythm you control.
