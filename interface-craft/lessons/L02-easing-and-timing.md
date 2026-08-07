# Easing & Timing — The Grammar of Motion

> Duration and easing are the grammar every animation is written in — this rung teaches the actual curves and numbers that read as natural, and why linear feels dead.

**Tier:** Beginner · **Lesson handle:** easing-and-timing

## Intuition

Drop a ball. Watch it fall. It doesn't travel at a constant speed — it starts slow, right at the top of your hand, and by the time it hits the floor it's moving fast. Now watch it bounce: at the very top of each bounce it hangs for a beat, nearly still, before gravity pulls it back down. Every physical object you've ever watched move obeys this shape — slow-to-fast, fast-to-slow, rarely a flat, unchanging speed all the way through.

Now open a webpage where a menu drops down at a perfectly constant velocity, arriving abruptly the instant it hits its stop. Something feels off even if you can't say why. That's linear easing, and your nervous system — tuned over your entire life by gravity, friction, and momentum — flags it as wrong before your conscious brain catches up. It's the uncanny valley of motion: technically animated, emotionally dead.

This is the whole lesson in miniature. Every animation you'll ever build is two decisions: **how long does it take** (duration), and **how is that time distributed** (easing). Duration is a single number and it's the easy one. Easing is a curve — a tiny story about acceleration and deceleration — and it's where all the feeling lives. Learn to read and write that curve deliberately, and you've learned the grammar every other lesson in this guide is written in. Get it wrong, and no amount of clever choreography, springs, or gesture-handling later will save the animation, because the foundation reads as fake.

Think of duration and easing the way a musician thinks about tempo and dynamics. Tempo (duration) tells you how fast the piece goes. Dynamics — the swells, the accents, the held notes — is the *shape* of the sound over time, and it's what actually makes music feel human instead of like a metronome. Easing is your dynamics. A snappy ease-out is a sforzando: hit hard, then taper off gently. A slow ease-in-out is a legato phrase, no hard edges. Linear is a metronome click — useful for keeping time, useless for feeling.

## What's actually happening

An easing function is a mathematical mapping from "how much time has elapsed" (0 to 1) to "how much progress has been made toward the destination" (also 0 to 1, usually). If you graph it — time on the x-axis, progress on the y-axis — a linear animation is a perfectly straight 45-degree line: at 50% of the duration, you're at 50% of the distance. Every other easing curve bows away from that straight line, and the shape of the bow is the entire personality of the motion.

**The three foundational shapes, and when to reach for each:**

- **ease-out** (fast start, slow finish) — the curve rises steeply at first, then flattens as it approaches 1. This is the shape of something arriving with intention and then settling gently into place, like a person walking briskly into a room and slowing down as they reach their seat. Use it for anything **entering** the screen: modals opening, tooltips appearing, elements fading in. It reads as responsive — the motion reacts to the user's action immediately — while still landing softly.
- **ease-in** (slow start, fast finish) — the mirror image: it creeps forward at first, then accelerates hard toward the end. This is the shape of something building energy and launching, like a sprinter leaving the blocks. Use it almost exclusively for things **leaving** the screen: dismissing a toast, closing a panel. It reads as "getting out of the way with purpose" rather than lingering.
- **ease-in-out** (slow start, fast middle, slow finish) — an S-curve, symmetric acceleration and deceleration. This is the shape of something moving from one resting state to another *without* the screen itself changing — a tab indicator sliding to a new tab, a toggle switch flipping. Nothing is arriving or departing the viewport; it's just relocating, and the symmetric curve reads as calm and controlled.

The taste rule that falls out of this, straight from how Emil Kowalski frames it in animations.dev's animation-theory module: **things entering should feel quick and welcoming (ease-out), things leaving should get out of the way (ease-in), and in-place moves should be smooth and even (ease-in-out).** You will break this rule constantly once you have more tools (springs, in Lesson 4, are often better than any of these three), but as a default grammar it's correct 90% of the time, and it's the rule beginners skip and immediately regret.

**Why linear is (almost) never right:** a linear curve has zero acceleration and zero deceleration — constant velocity from the first frame to the last. Nothing in the physical world moves this way except things that are actively powered the whole time, like a conveyor belt or a car on cruise control. That's precisely why linear easing is *correct* for continuous, self-sustaining loops — a spinner rotating forever, a marquee scrolling — where there's no start or stop to shape, only an unbroken cycle. The instant an animation has a beginning and an end (which is almost every UI animation), linear is wrong, because beginnings and endings are exactly where acceleration curves do their work.

**Reading a cubic-bezier():** CSS (and most animation libraries) let you define custom easing curves with `cubic-bezier(x1, y1, x2, y2)`. Don't let the math scare you — here's the mental model. A cubic bezier easing curve is defined by two control points, each a coordinate pair. Both points' x-values are constrained to control *time* (0 to 1), and their y-values control *progress*, which is allowed to dip below 0 or rise above 1 — that's how you get overshoot and anticipation. The first point (x1, y1) mostly shapes how the animation *starts*; the second point (x2, y2) mostly shapes how it *ends*.

A few curves worth memorizing because you'll use them constantly:

```css
/* Linear — for continuous loops only (spinners, marquees) */
cubic-bezier(0, 0, 1, 1) /* identical to the keyword `linear` */

/* The browser's default "ease" — a mild, generic ease-out-ish curve.
   Fine in a pinch, forgettable in practice — most craft-focused
   engineers replace it with something more deliberate. */
cubic-bezier(0.25, 0.1, 0.25, 1)

/* A confident, snappy ease-out — fast start, decisive settle.
   This is close to what Linear, Vercel, and other polished
   products use for things entering the screen. */
cubic-bezier(0.16, 1, 0.3, 1)

/* A gentle, symmetric ease-in-out — calm in-place movement */
cubic-bezier(0.65, 0, 0.35, 1)

/* A sharp ease-in — good for exits that should feel decisive */
cubic-bezier(0.55, 0, 1, 0.45)

/* A curve with overshoot — the y-value briefly exceeds 1, so the
   element overshoots its target and springs back. Playful, use
   sparingly (menus, badges, playful confirmations). */
cubic-bezier(0.34, 1.56, 0.64, 1)
```

Notice that last one: `y2 = 1.56` is greater than 1. That's not a typo — it's how a bezier curve fakes a bounce without being a real physics simulation. The curve overshoots past its destination value and then curves back down to it. This is a preview of spring physics (Lesson 4), which does this *properly* with real physics parameters instead of a hand-tuned curve — but you can get a surprisingly convincing taste of it here with four numbers.

**Duration — the numeric ranges that read as natural:** duration is simpler than easing but still has real craft to it. As a rough, defensible set of ranges for UI motion:

- **100–150ms** — micro-feedback: a button's hover/press state change, a checkbox ticking. Fast enough to feel instantaneous, giving the "the interface responded to me" feeling without any perceptible delay.
- **150–300ms** — the workhorse range: most enter/exit transitions, dropdowns, tooltips, small panels. Long enough to be perceived as smooth motion (anything much under ~100ms starts to feel like a flicker rather than a movement), short enough not to make the user wait.
- **300–500ms** — larger surfaces moving a longer visual distance: a full-screen modal, a page transition, a drawer sliding the width of the viewport. Distance matters — an element traveling further needs more time to read as controlled rather than teleporting, even though we're not linearly scaling duration with pixels.
- **500ms+** — reserved for deliberately slow, ambient, or decorative motion (a background gradient drifting, an illustration's idle animation). If a *functional* UI transition — something the user is waiting on to do their task — takes longer than ~500ms, it starts to feel sluggish and the user's patience visibly runs out.

The single most common beginner mistake is making everything too slow. It feels "smoother" in isolation, scrubbed frame by frame in a design tool, but in real use, at real interaction speed, it reads as molasses. When in doubt, cut your duration by 20-30% from your first instinct — this is a near-universal correction, echoed across animations.dev's theory module and every production motion codebase worth studying.

## The workflow (copy this)

This is the repeatable process for choosing duration and easing on *any* animation, not a specific piece of code — internalize it and run it every time you add motion to an interface.

1. **Name what the motion is doing.** Is something entering, leaving, or relocating in place? This single classification gets you 80% of the way to the right easing family (ease-out / ease-in / ease-in-out) before you've written a line of code.
2. **Estimate the distance and weight.** A small icon fading in place needs less time than a full-height drawer sliding in from off-screen. Bigger, heavier, farther = more duration (within the ranges above), not a different easing shape.
3. **Pick a starting duration from the ranges above**, biased toward the shorter end. You can always lengthen it if it feels rushed; you'll almost never need to lengthen it as much as your first instinct wants to.
4. **Pick a starting easing curve.** Use a named keyword or one of the curves above as a first draft — don't hand-tune a bezier from scratch on the first pass.
5. **Trigger it repeatedly, at real speed, doing the thing a user would actually do** — not scrubbed in slow motion in devtools. Slow-motion review is for *diagnosing* a curve later, not for judging it the first time.
6. **Ask the specific-feeling question, not the vague one.** Not "does this feel good?" but "does this feel like it's reacting to me, or lagging behind me?" (too slow / wrong ease-out) and "did I actually see it move, or did it just appear?" (too fast / not enough distinguishable curve).
7. **Adjust one variable at a time** — duration OR easing, not both — so you can attribute the improvement (or regression) correctly.
8. **Once it feels right, write down the exact values with a name** (`ease-emphasized`, `duration-fast`, etc.) instead of leaving a bare number in the CSS. You are building your token vocabulary starting right now — this becomes literal, direct input into the motion-tokens system you formalize in Lesson 10.

Applied in real CSS, the whole loop looks like this:

```css
/* Step 1-4: an element entering the screen (a toast notification) */
.toast {
  opacity: 0;
  transform: translateY(8px) scale(0.98);
  transition:
    opacity 200ms cubic-bezier(0.16, 1, 0.3, 1),
    transform 200ms cubic-bezier(0.16, 1, 0.3, 1);
}

.toast.is-visible {
  opacity: 1;
  transform: translateY(0) scale(1);
}
```

```css
/* The same element leaving — note the different easing AND
   the shorter duration; exits should generally be faster than
   entrances because the user's attention has already moved on */
.toast.is-leaving {
  opacity: 0;
  transform: translateY(4px) scale(0.98);
  transition:
    opacity 150ms cubic-bezier(0.55, 0, 1, 0.45),
    transform 150ms cubic-bezier(0.55, 0, 1, 0.45);
}
```

And the same grammar expressed with the Motion library (npm package `motion`, imported from `motion/react`) in React — same duration and easing decisions, different syntax:

```jsx
import { motion, AnimatePresence } from 'motion/react';

function Toast({ message, onDismiss }) {
  return (
    <AnimatePresence>
      <motion.div
        initial={{ opacity: 0, y: 8, scale: 0.98 }}
        animate={{ opacity: 1, y: 0, scale: 1 }}
        exit={{ opacity: 0, y: 4, scale: 0.98 }}
        transition={{
          // entrance uses the confident ease-out from above
          duration: 0.2,
          ease: [0.16, 1, 0.3, 1],
        }}
      >
        {message}
      </motion.div>
    </AnimatePresence>
  );
}
```

Note that `exit` in Motion can take its own `transition`, which is exactly where you'd swap in the faster, sharper ease-in curve for the departure — the API detail may drift slightly across Motion versions, so verify the current exit-transition syntax against the Motion docs, but the underlying easing decision (fast ease-out in, faster ease-in out) doesn't change.

## Produce the artifact

Build an **interactive easing playground**: a single HTML page with a handful of identical elements, each animated under a different named easing, triggered side by side, plus a live `cubic-bezier` editor so you can shape and feel your own curves. This becomes your permanent bench for developing curve intuition — and the named curves you land on here are literally the first entries in the easing tokens you'll formalize in Lesson 10's motion system.

This is real, runnable, copy-usable code — no framework required:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>Easing Playground</title>
<style>
  body {
    font-family: system-ui, sans-serif;
    background: #111;
    color: #eee;
    padding: 2rem;
  }
  .track {
    position: relative;
    height: 60px;
    background: #1c1c1c;
    border-radius: 8px;
    margin-bottom: 1rem;
    overflow: hidden;
  }
  .label {
    font-size: 0.8rem;
    color: #999;
    margin-bottom: 0.25rem;
  }
  .ball {
    position: absolute;
    top: 10px;
    left: 10px;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    background: #6ee7ff;
    transform: translateX(0);
  }
  .ball.run {
    transform: translateX(calc(100% - 10px));
  }
  button, input[type="text"] {
    background: #2a2a2a;
    color: #eee;
    border: 1px solid #444;
    border-radius: 6px;
    padding: 0.5rem 1rem;
    font: inherit;
    margin-top: 1rem;
    cursor: pointer;
  }
  #customCurve {
    width: 320px;
  }
  code {
    color: #6ee7ff;
  }
</style>
</head>
<body>

<h1>Easing Playground</h1>
<p>Click "Run" to fire all curves at once. Compare how identical
   distance + duration reads completely differently depending on
   the curve shape.</p>

<div id="tracks"></div>

<button id="runAll">Run all</button>

<h2>Custom cubic-bezier editor</h2>
<p>Edit the four numbers, then run again to feel your own curve.</p>
<input id="customCurve" type="text" value="0.34, 1.56, 0.64, 1" />
<p>Current: <code id="customPreview">cubic-bezier(0.34, 1.56, 0.64, 1)</code></p>

<script>
  const DURATION_MS = 700;

  const curves = [
    { name: 'linear (avoid — for loops only)', css: 'linear' },
    { name: 'ease-out (entrances)', css: 'cubic-bezier(0.16, 1, 0.3, 1)' },
    { name: 'ease-in (exits)', css: 'cubic-bezier(0.55, 0, 1, 0.45)' },
    { name: 'ease-in-out (in-place moves)', css: 'cubic-bezier(0.65, 0, 0.35, 1)' },
    { name: 'overshoot (playful)', css: 'cubic-bezier(0.34, 1.56, 0.64, 1)' },
    { name: 'your custom curve', css: null, custom: true },
  ];

  const tracksEl = document.getElementById('tracks');

  curves.forEach((curve, i) => {
    const wrap = document.createElement('div');
    wrap.innerHTML = `
      <div class="label">${curve.name} — <code>${curve.css ?? ''}</code></div>
      <div class="track"><div class="ball" id="ball-${i}"></div></div>
    `;
    tracksEl.appendChild(wrap);
  });

  const customInput = document.getElementById('customCurve');
  const customPreview = document.getElementById('customPreview');

  function currentCustomCss() {
    return `cubic-bezier(${customInput.value})`;
  }

  customInput.addEventListener('input', () => {
    customPreview.textContent = currentCustomCss();
  });

  document.getElementById('runAll').addEventListener('click', () => {
    curves.forEach((curve, i) => {
      const ball = document.getElementById(`ball-${i}`);
      const css = curve.custom ? currentCustomCss() : curve.css;
      ball.style.transition = 'none';
      ball.classList.remove('run');
      // force reflow so the removed class actually resets before re-adding
      void ball.offsetWidth;
      ball.style.transition = `transform ${DURATION_MS}ms ${css}`;
      ball.classList.add('run');
    });
  });
</script>
</body>
</html>
```

Save that as `easing-playground.html` and open it directly in a browser — no build step, no dependencies. Then use it as your workflow bench: every time a future lesson (or a real project) needs an easing decision, pull this page up, punch in candidate curves, and trigger them at realistic speed before committing. When you land on curves you keep reaching for — your personal "confident ease-out," your personal "gentle settle" — name them. Those names are the seed of the `--ease-*` custom properties or the `motion` token map you'll consolidate for real in Lesson 10.

## Pitfalls

- **Defaulting to `ease` or `linear` because you didn't think about it.** The browser's default transition timing function is a generic `ease` curve that nobody chose on purpose. If you didn't pick your easing deliberately, it's not a decision — it's an accident that happens to compile.
- **Using the same curve for entrances and exits.** It's tempting to reuse one "animation curve" everywhere for consistency, but consistency of *feel* (fast confident entrance, quick clear exit) matters more than consistency of *curve*. Reusing ease-out for an exit makes the element feel like it's reluctantly, sluggishly leaving instead of getting out of the way.
- **Making everything slower because it feels smoother in isolation.** Slow motion tested in isolation, hovering over the element, always feels "nicer" than the same motion tested at the speed of someone actually trying to get something done. Test at task speed, not admiration speed.
- **Chasing overshoot/bounce curves for everything because they're fun to tune.** An overshooting cubic-bezier is a novelty spice, not a base flavor — used on every element it reads as bouncy and unserious rather than playful and deliberate. Reserve it for a small number of genuinely playful moments.
- **Forgetting that duration should scale (a little) with distance and size.** A tooltip fading in place and a full-screen panel sliding across the viewport should not use the identical 150ms — the panel needs more time to read as controlled rather than teleporting.
- **Hand-picking numbers with no name and no record.** If your curve lives only as a raw `cubic-bezier(...)` string pasted into six different files, you have no system — you have six unrelated accidents. Name it once you like it.
- **Ignoring `prefers-reduced-motion` from the very first animation you ship.** This isn't the focus of this lesson (Lesson 9 covers it properly), but it costs nothing to start the habit now: wrap large positional movement so it's skippable for users who've asked for reduced motion.

```css
@media (prefers-reduced-motion: reduce) {
  .toast {
    transition-duration: 0.01ms !important;
  }
}
```

## Terms used

**easing** — The velocity curve of an animation: how it distributes its time between start and end (slow-then-fast, fast-then-slow, or both). This is where most of the felt quality of motion lives.

**ease-in / ease-out / ease-in-out** — The three basic easing shapes. Ease-in starts slow and accelerates (good for exits). Ease-out starts fast and decelerates to a stop (good for entrances). Ease-in-out does both symmetrically (good for in-place moves).

**linear** — Constant-velocity motion with no acceleration. Reads as dead and robotic for most UI motion because nothing physical moves this way; reserved for continuous loops like spinners and marquees.

**cubic-bezier()** — A CSS easing function defined by four numbers (two control points) that shape the acceleration curve. Learning to read those numbers lets you author custom curves and predict how they'll feel before you run them.

**duration** — How long an animation takes. Most UI motion should be shorter than beginners initially expect; duration is the easy half of a motion decision, with easing being the expressive half.

**transition** — The CSS mechanism for animating a property when it changes due to a state change (e.g., hover to active, class toggled on). The state-driven counterpart to `@keyframes`, and the primary tool used throughout this lesson.

## Going deeper

This lesson is your first fluent pass at the grammar every later rung in this ladder assumes you already speak — springs (Lesson 4) are a *different, physics-based* way of shaping motion over time, but you can't appreciate why they behave differently until you've hand-tuned enough curves here to feel the limits of duration-based easing.

- **animations.dev** (Emil Kowalski, Design Engineer at Linear, ex-Vercel) — go deep on this exact topic in Module 1, Animation Theory, which covers easing, timing, and *why* some animations feel better than others in far more granular detail than fits in one lesson. `https://animations.dev`
- **devouringdetails.com** — an interactive reference manual with real production React components; useful once you want to see easing decisions embedded in full interactions rather than isolated demos. `https://devouringdetails.com`
- **interfacecraft.dev** — for the broader taste-and-intentionality framing behind why curve choice is a craft decision and not a default to accept. `https://interfacecraft.dev`

For the conceptual/design-theory side of motion — feedback, states, affordances, and the broader principles of what makes an interaction feel alive, independent of the specific CSS or code used to build it — see the sibling guide **[interaction-design](../../interaction-design/_index.md)**. That guide is the theory companion to this one: it will tell you *why* an ease-out feels welcoming; this guide is where you actually write the numbers.

Continue to **[Lesson 3: CSS as Your First Motion Tool](./L03-css-motion-toolkit.md)**, where the easing and duration grammar from this lesson gets applied to real, GPU-friendly CSS animations — transforms, transitions, and keyframes — beyond the single-property toy examples above.

See also: **[../rubric.md](../rubric.md)** for how this rung is scored, **[../concepts.md](../concepts.md)** for how it fits the full ten-rung route, and **[../dictionary.md](../dictionary.md)** for every term used across the guide.
