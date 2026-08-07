# Spring Physics & Natural Motion

> Springs describe motion by physics instead of by a fixed duration — this rung teaches stiffness, damping, and mass, and when a spring beats a curve.

**Tier:** Novice · **Lesson handle:** spring-physics

## Intuition

Pull open a kitchen drawer with a mechanical soft-close hinge and let go halfway. It doesn't freeze. It doesn't snap back to your hand's exact velocity, frame for frame, in a way you scripted. It just... finishes, on its own terms, according to the physics of the hinge — how strong the spring is, how much friction is in the mechanism, how heavy the drawer is. Now imagine the same drawer, but instead a person offstage is manually pulling a rope on a fixed timer: "in exactly 300 milliseconds, the drawer will be closed, following this exact speed profile." If you nudge the drawer while the rope-puller is mid-pull, the rope-puller doesn't adapt — they either yank it to match the schedule or the whole illusion breaks.

That's the entire difference between a tween and a spring, and once you feel it you can't unfeel it. A **tween** — the kind of animation you built in L2 with a `duration` and a `cubic-bezier()` curve — is the rope-puller. It is choreography: "travel this exact path, in this exact time, no matter what." A **spring** is the hinge. It doesn't know or care about duration. It knows three things about itself — how strongly it's pulled toward its target, how much it resists that pull, and how heavy it is — and it simulates, frame by frame, where that leaves it right now. Interrupt a spring and it doesn't stutter or restart; it just recalculates from wherever it currently is, carrying its current velocity forward, the same way a real hinge would if you grabbed the drawer mid-close and shoved it further. This is the physical honesty that makes spring-driven interfaces feel alive under your hand instead of performed at you.

You already have working intuition for springs from real life, you just haven't named it in these terms. A heavy fire door is high mass, low stiffness — it takes real effort to get moving and glides shut slowly. A screen-door spring is low mass, high stiffness, low damping — light, snappy, and it bounces a couple of times before it catches. A well-oiled soft-close drawer is high damping — it's pulled toward closed quite firmly, but the friction is tuned so it glides to a stop without any bounce at all. Interface springs are those same three knobs, wired to `x`, `y`, `scale`, or `opacity` instead of a piece of hardware.

## What's actually happening

A spring animation is not "a curve that happens to overshoot." It's a small physics simulation that runs every frame, and it is defined by exactly three numbers, borrowed directly from real-world spring-mass systems:

- **Stiffness** — how hard the spring pulls the element toward its target. Higher stiffness means a stronger pull, which means the element reaches its target faster and with more urgency. Low stiffness feels lazy and slow to commit; high stiffness feels eager and immediate.
- **Damping** — the friction that resists the spring's motion. Low damping lets the element overshoot the target and oscillate back and forth a few times before settling (bouncy, springy, playful). High damping absorbs that energy and lets the element glide to a stop with little or no overshoot (calm, controlled, premium-feeling). At the extreme, "critically damped" is the exact damping value where the element reaches the target as fast as possible with zero overshoot — no bounce, no lingering wobble.
- **Mass** — how heavy the element feels. Higher mass means more inertia: it takes longer to get moving and longer to stop, for the same stiffness and damping. Lower mass feels light and responsive.

Crucially, a spring **has no `duration` property**. You don't tell it how long to take — you tell it what it's made of, and the simulation runs until it settles (or until you interrupt it, or until it's judged "close enough" to target and stops computing frames to save work). This is precisely why springs handle interruption so gracefully where tweens don't: a tween is a scripted timeline being played back, so redirecting it mid-flight means throwing away the schedule and starting a new one, which is exactly why apps that abruptly cancel a tween produce a visible "snap." A spring is a live simulation with a current position and a current velocity at every instant; change its target mid-flight and the next frame simply computes a new pull toward the new target, using the velocity the object already had. Nothing resets. This is the physical continuity that Emil Kowalski's animation-theory material and devouringdetails.com's "simulating physics" principle both point at directly — it's the mechanism, not a metaphor.

Here's the same idea in CSS, which does not have true physics-based springs but does let you fake the *feel* of one with a tuned `cubic-bezier()` that overshoots and settles:

```css
/* A "spring-ish" cubic-bezier that overshoots slightly, like light damping */
.panel {
  transform: translateX(-100%);
  transition: transform 450ms cubic-bezier(0.34, 1.56, 0.64, 1);
}

.panel.open {
  transform: translateX(0);
}
```

That `cubic-bezier(0.34, 1.56, 0.64, 1)` curve has a control point above `1.0`, which is what produces the overshoot-then-settle bounce. It can *look* spring-like in isolation. But it is still a duration-based tween underneath — 450ms, fixed, scripted — and it will not gracefully absorb an interruption. If the user re-triggers `.open` to toggle off while it's mid-overshoot, the transition restarts from the current computed value, which is better than nothing, but it does not carry real velocity — CSS transitions don't model velocity at all, they just re-run the timing function from wherever the property currently sits. That's a meaningfully different (and lesser) kind of continuity than a true spring.

For a true spring simulation in the browser, you reach for the Motion library (the npm package `motion`, imported as `motion/react` in React — this is the library formerly known as Framer Motion). Motion's `type: "spring"` transition is a real physics simulation with exactly the three parameters above:

```jsx
import { motion } from "motion/react";

function Panel({ isOpen }) {
  return (
    <motion.div
      className="panel"
      animate={{ x: isOpen ? 0 : "-100%" }}
      transition={{
        type: "spring",
        stiffness: 300,
        damping: 30,
        mass: 1,
      }}
    />
  );
}
```

Change `isOpen` rapidly — open, close, open again, faster than the animation can finish — and the panel never stutters or jumps. Each new `animate` target is handed to the same running simulation, which picks up the panel's current position and current velocity and simply redirects. That's the whole trick, and it's not a special case Motion had to code for separately; it's a property that falls out of using real physics instead of a scripted timeline.

Motion also exposes two convenience parameters worth knowing because they're the ones you'll reach for most in practice:

- `bounce` (0 to 1) — a friendlier stand-in for damping when you just want "how much bounce" without doing the stiffness/damping math yourself. `bounce: 0` is critically damped (no overshoot); higher values bounce more.
- `duration` — yes, Motion's spring type *can* accept an approximate duration alongside `bounce`, computing stiffness/damping to roughly hit that duration. This is a convenience, not a contradiction of "springs have no duration" — under the hood it's still solving for stiffness and damping, it's just giving you a friendlier dial. Prefer stiffness/damping/mass directly when you want precise control; reach for `bounce`/`duration` when you're aiming for a rough feel quickly.

One quiet mechanical detail worth understanding: because a spring settles asymptotically (it approaches the target and, mathematically, never *perfectly* reaches it — it just gets closer and closer forever), every real spring implementation defines a "rest" or "settled" threshold — a tiny distance and velocity below which the simulation snaps to the exact target and stops running. Motion handles this internally. When you build your own tiny spring loop later in this lesson, you'll need to make that decision yourself.

**Verify against current Motion/CSS docs** — spring parameter defaults and the exact `bounce`/`duration` interplay are the kind of thing that shifts between minor versions; treat the numbers above as conceptually correct, not gospel.

## The workflow (copy this)

This is the repeatable process for deciding "spring or curve?" and then tuning whichever you pick until it feels right, rather than guessing and hoping.

**Step 1 — Ask what kind of motion this is.** Is the element's destination fixed and known in advance, and does this exact motion need to look identical every single time it plays (a toast entering, a modal appearing, a page transition)? That's tween territory — reach for a tuned `cubic-bezier()` and a duration, the way you did in L2. Is the element's destination going to change while it's mid-motion — because the user is dragging it, because a re-trigger can interrupt it, because it needs to feel like it's physically connected to a gesture (a drawer, a bottom sheet, a draggable card, anything that follows a finger or can be flicked)? That's spring territory.

**Step 2 — If it's a spring, start from a named preset, not from zero.** Guessing stiffness/damping/mass numbers cold wastes time. Start from one of these three archetypes and adjust from there:

```js
// "Snappy" — UI chrome, toggles, small controls. Fast, minimal overshoot.
const snappy = { type: "spring", stiffness: 500, damping: 35, mass: 1 };

// "Smooth" — panels, drawers, modals. Confident, no bounce, settles cleanly.
const smooth = { type: "spring", stiffness: 300, damping: 30, mass: 1 };

// "Bouncy" — playful moments, drag-release, a like button, a card flick.
const bouncy = { type: "spring", stiffness: 400, damping: 15, mass: 1 };
```

**Step 3 — Tune one parameter at a time, and always tune damping relative to stiffness, not in isolation.** Raise stiffness first until the *speed* feels right — how urgently it commits. Then raise or lower damping until the *settle* feels right — bouncy and alive, or calm and controlled. Only reach for mass last, and rarely; it's the one parameter that changes the whole character (heavy vs. light) rather than just adjusting speed or bounce, so treat it as a deliberate choice, not a tuning knob you nudge by five.

**Step 4 — Test the interruption case, not just the happy path.** Trigger the animation, then re-trigger it (or reverse it) before it finishes. If it stutters, snaps, or visibly restarts, you're either not actually using a spring, or you're keying/remounting the element in a way that resets it (a common React mistake — changing a component's `key` mid-animation destroys and recreates it, which throws away the spring's live state no matter how well-tuned your numbers are).

**Step 5 — Compare against a tween of similar duration, side by side.** This is the taste-building move this whole lesson is built around: build the same transition both ways and trigger them next to each other. You'll feel the tween is more *predictable and precise* — always the same, every time, which is exactly right for things like a modal that should look identical on open #1 and open #500. You'll feel the spring is more *alive and responsive* — different slightly depending on where it started, connected to input, forgiving of interruption. Neither is "better" in general. The judgment is knowing which one this particular moment calls for.

## Produce the artifact

Build a side-by-side "eased vs. spring" demo: the same panel, animated two ways, triggered from the same button, with live sliders on the spring version for stiffness, damping, and mass. This becomes your tuning bench for the rest of this ladder — the presets you land on here are the ones you'll promote to named tokens in L10.

Full working React component using Motion:

```jsx
import { useState } from "react";
import { motion } from "motion/react";

const EASED_TRANSITION = {
  duration: 0.45,
  ease: [0.16, 1, 0.3, 1], // a snappy, confident ease-out (from L2)
};

export function SpringVsEaseDemo() {
  const [open, setOpen] = useState(false);
  const [stiffness, setStiffness] = useState(300);
  const [damping, setDamping] = useState(30);
  const [mass, setMass] = useState(1);

  return (
    <div className="demo">
      <button onClick={() => setOpen((v) => !v)}>
        {open ? "Close" : "Open"} both panels
      </button>

      <div className="demo-row">
        <div className="demo-lane">
          <h3>Eased (tween)</h3>
          <div className="track">
            <motion.div
              className="chip"
              animate={{ x: open ? 220 : 0 }}
              transition={EASED_TRANSITION}
            />
          </div>
        </div>

        <div className="demo-lane">
          <h3>Spring</h3>
          <div className="track">
            <motion.div
              className="chip"
              animate={{ x: open ? 220 : 0 }}
              transition={{ type: "spring", stiffness, damping, mass }}
            />
          </div>

          <label>
            Stiffness {stiffness}
            <input
              type="range"
              min="50"
              max="800"
              value={stiffness}
              onChange={(e) => setStiffness(Number(e.target.value))}
            />
          </label>
          <label>
            Damping {damping}
            <input
              type="range"
              min="1"
              max="60"
              value={damping}
              onChange={(e) => setDamping(Number(e.target.value))}
            />
          </label>
          <label>
            Mass {mass.toFixed(1)}
            <input
              type="range"
              min="0.1"
              max="5"
              step="0.1"
              value={mass}
              onChange={(e) => setMass(Number(e.target.value))}
            />
          </label>
        </div>
      </div>
    </div>
  );
}
```

Supporting CSS — keep it to transform/opacity so both lanes stay compositor-friendly, per L3:

```css
.demo-row {
  display: flex;
  gap: 3rem;
}

.demo-lane {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.track {
  position: relative;
  width: 260px;
  height: 60px;
  background: color-mix(in srgb, currentColor 8%, transparent);
  border-radius: 12px;
}

.chip {
  position: absolute;
  top: 6px;
  left: 6px;
  width: 48px;
  height: 48px;
  border-radius: 10px;
  background: currentColor;
  will-change: transform;
}
```

Once the sliders work, do the interruption test that the workflow above calls for: click "Open" then immediately click it again before the spring settles. Watch the spring lane redirect smoothly mid-flight while carrying its velocity — then imagine (or actually build) the same rapid double-click against the eased lane and notice the tween restarting its schedule instead of continuing physically. That felt difference, produced by your own code, is the actual lesson.

If you want to go one step further and *earn* the physics rather than only consuming Motion's implementation of it, build the loop yourself once in plain JavaScript — this is the same simulation Motion runs, made visible:

```js
// A minimal spring simulator — one physics step per frame.
// pos/vel are mutated in place; call this inside requestAnimationFrame.
function stepSpring(state, target, { stiffness, damping, mass }, dt) {
  const displacement = state.pos - target;
  const springForce = -stiffness * displacement;
  const dampingForce = -damping * state.vel;
  const acceleration = (springForce + dampingForce) / mass;

  state.vel += acceleration * dt;
  state.pos += state.vel * dt;

  // Settle when close enough in both position and velocity —
  // otherwise the simulation runs forever, approaching but never arriving.
  const settled = Math.abs(displacement) < 0.01 && Math.abs(state.vel) < 0.01;
  return settled;
}
```

Wire that into a `requestAnimationFrame` loop writing to a `transform: translateX(...)` on a DOM node, and you have a spring with zero dependencies. You won't ship this — Motion's implementation is more robust and handles edge cases like variable frame timing more carefully — but building it once is how "stiffness pulls, damping resists, mass resists acceleration" stops being a sentence you memorized and becomes something you can see in eleven lines of arithmetic.

## Pitfalls

**Treating "spring" as a synonym for "bouncy."** A critically-damped or over-damped spring has zero overshoot — it can look exactly like a very well-tuned ease-out curve. The point of a spring is not that it bounces; it's that it's a physics simulation with real velocity, which makes it interruptible. Plenty of correct spring uses should show no bounce at all.

**Reaching for a spring on something that should be perfectly repeatable.** A brand's signature modal-entrance animation, a design system's standard toast, anything where "identical every time" is a feature — a spring's settle time can vary slightly based on starting conditions (e.g., interrupted mid-animation from different positions), where a tween is deterministic by construction. If exact repeatability matters more than physical feel, use a curve.

**Tuning damping without reference to stiffness.** Damping is only meaningful relative to stiffness (and mass) — `damping: 20` is heavily overdamped at `stiffness: 100` but noticeably underdamped at `stiffness: 800`. If your spring feels wrong, don't just crank damping up in isolation; check what stiffness it's paired with first.

**Faking a spring in CSS and expecting spring behavior.** The overshooting `cubic-bezier()` example earlier in this lesson *looks* spring-like in a single, uninterrupted play. It is still a fixed-duration tween with no real velocity model, so it will not gracefully absorb interruption the way a true spring transition does. Use the CSS overshoot trick for cheap, simple, uninterruptible flourishes; use a real spring (Motion, or your own simulator) anywhere interruption or gesture-following matters.

**Breaking the spring's continuity with React keys or remounts.** If a `motion.div` unmounts and remounts (commonly because its `key` prop changed, or a parent conditionally renders it with `{open && <motion.div .../>}` instead of animating its own properties), the spring's internal position/velocity state is destroyed and it restarts from scratch on the next mount — no amount of correct stiffness/damping/mass tuning survives that. Keep the element mounted and animate its properties, or use `AnimatePresence` (covered in L5) when you genuinely need mount/unmount-driven exit animation.

**Using default parameters and assuming they're right for the moment.** A library default spring is tuned to be generically pleasant, not to be *your* drawer, *your* toast, *your* button. The whole point of the L4 bench is that stiffness/damping/mass are levers you pull deliberately based on what the element is and what it's for — a heavy modal and a tiny checkbox should not share the same spring.

**Forgetting mass exists.** Most tuning sessions live entirely in stiffness and damping and leave mass at `1` forever. That's fine most of the time, but when something should feel genuinely heavy — a large surface, a weighty physical object metaphor — raising mass (rather than just lowering stiffness) produces a distinctly different, more convincing kind of sluggishness, because it changes acceleration itself rather than just the pull strength.

## Terms used

**spring** — Physics-based motion that pulls an element toward its target like a real spring, with no fixed duration; settles when the physics say so and absorbs interruptions gracefully.

**stiffness** — The spring parameter for how strongly the element is pulled toward its target; higher stiffness means faster, snappier motion.

**damping** — The spring parameter for friction/resistance; low damping overshoots and bounces, high damping glides in and settles without oscillation.

**mass** — The spring parameter for how heavy the object feels; more mass makes motion more sluggish and weighty.

**tween** — Duration-based animation that scripts a fixed journey from A to B along an easing curve; precise and repeatable, but restarts jarringly if interrupted mid-flight.

**critically damped** — The exact damping value, for a given stiffness and mass, at which a spring reaches its target as fast as possible with zero overshoot.

**settle / rest threshold** — The small position-and-velocity tolerance below which a spring simulation is considered "arrived" and stops computing further frames, since it approaches its target asymptotically and never mathematically reaches it.

**velocity handoff** — Carrying an object's current velocity into a new phase of motion (e.g., from a drag gesture into a spring's release animation) so there's no discontinuity; springs are what make this possible, and it's explored in full at L8.

**interruptibility** — The ability of an animation to redirect gracefully from its current position and velocity when re-triggered mid-flight, instead of snapping or restarting; the core practical payoff of using a spring.

**Motion (library)** — The production React animation library formerly called Framer Motion — npm package `motion`, imported from `motion/react`; provides the real spring-physics `type: "spring"` transition used throughout this lesson.

## Going deeper

Emil Kowalski's [animations.dev](https://animations.dev) covers spring animations directly inside its Module 1 (Animation Theory), positioning springs against duration-based easing as a taste decision, not just a technical one — it's the closest thing to a canonical treatment of exactly the judgment call this lesson is built around, and it's worth watching after you've built the artifact above so you can compare your own conclusions against his.

[devouringdetails.com](https://devouringdetails.com)'s "Simulating physics" principle is the broader design-language version of this lesson — real, inspectable React components demonstrating physical motion (including spring-driven ones) across many different interaction types, useful once you want to see stiffness/damping/mass judgment applied to drag, scroll, and gesture cases beyond the simple panel built here.

[interfacecraft.dev](https://interfacecraft.dev) is the right place to keep developing the taste side of this decision over time — when a spring genuinely serves the product versus when it's reflexive polish — as part of the lifelong practice this whole guide builds toward at L10.

For the conceptual, non-implementation side of *why* physical, natural-feeling motion matters to users in the first place — perceived performance, feedback, the psychology of motion principles — see the sibling guide [interaction-design](../../interaction-design/_index.md). That guide is the design-theory companion to this one: it teaches the concepts, this guide teaches the hands. Don't expect it to cover stiffness/damping/mass in code; that's this lesson's job.

Next: [L05 — Motion (Framer Motion), The Production Tool](./L05-motion-production-tool.md), where the spring transitions built here get put to work inside `AnimatePresence`, layout animation, and real drag gestures. For the CSS fundamentals this lesson assumed you already have, see [L03 — CSS as Your First Motion Tool](./L03-css-motion-toolkit.md). For the full climb, see [../concepts.md](../concepts.md), [../rubric.md](../rubric.md), and [../dictionary.md](../dictionary.md).
