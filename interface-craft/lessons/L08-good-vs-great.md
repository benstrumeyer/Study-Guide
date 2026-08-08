# Good vs Great — The Polish Layer

> The last 10% is where good becomes great — interruptibility, gesture-following, velocity handoff, and holding up under rapid real-world input.

**Tier:** Advanced · **Lesson handle:** good-vs-great

## Intuition

Watch a demo video of almost any animated interface and it looks great. Someone taps a button once, waits for the sheet to slide up, admires it, taps again to close. Clean, deliberate, one action at a time — like a dance rehearsal where the dancer hits every mark because the music never surprises her. Now hand that same interface to a real user. They double-tap because they're impatient. They drag the sheet halfway open, change their mind, and yank it back down before it's finished opening. They flick a list three times in one second because they're scanning, not reading. This is the music changing tempo mid-performance, throwing in an extra beat, cutting a measure short — and this is where you find out whether the dancer was actually skilled or just well-rehearsed for one specific song.

Good and great animations are, on the happy path, indistinguishable. Trigger either one cleanly, once, and let it run to completion — they both look polished. The entire difference lives in what happens when the user does something the demo never anticipated. A good animation was built assuming it gets to finish. A great one was built assuming it won't. That single assumption — *I will be interrupted* — changes everything about how you write the code underneath, and it's the difference this lesson is entirely about.

Think about a swinging door versus a spring-hinged door versus a rigid mechanical door that swings on a fixed 2-second timer regardless of what hits it. Push the mechanical one halfway and let go — it either snaps to the nearest scripted keyframe or keeps ignoring you and finishes its programmed arc, smacking into your hand. Push a spring-hinged door and let go at any point — it responds to exactly the force and position you left it at and settles naturally from there. A tween-based animation, `.slideOpen()` for exactly 300ms, is the mechanical door. A spring is the spring-hinged door. This lesson is about building spring-hinged doors everywhere a user might grab the handle mid-swing — and then abusing them, shaking them, slamming them fifty times in ten seconds, until you're sure they hold.

## What's actually happening

There are three separate but related capabilities stacked in this rung, and it's worth pulling them apart before you start writing code, because conflating them is the most common way to half-solve the problem.

**1. Interruptibility.** An animation is interruptible if re-triggering it mid-flight redirects gracefully from the current position and velocity, instead of snapping to a start state and restarting, or ignoring the new trigger and finishing the old one. Concretely: a toggle switch mid-animation gets clicked again — a good implementation continues from wherever the thumb actually is right now, reversing direction smoothly, rather than jumping back to `0%` first. This is precisely why springs matter so much here (you built the physics in L4 — see [the concepts ladder](../concepts.md), rung 4). A spring has no fixed timeline; it's a continuous simulation of a value being pulled toward a target. Retarget it mid-flight and the physics engine just keeps integrating from the current position and *current velocity* toward the new target — there's no discontinuity because there was never a scripted keyframe sequence to break. A duration-based tween, by contrast, is a lookup table indexed by elapsed time; changing the target mid-flight either requires you to manually compute a new curve from an arbitrary starting point (painful, usually skipped) or it just snaps.

**2. Gesture-following and velocity handoff.** This is the direct-manipulation half of the polish layer. While the user's finger or cursor is down, the surface should track it 1:1 — no easing, no delay, the surface *is* the finger. This is what makes a drag feel physically connected rather than remote-controlled. The instant the user releases, you don't animate to a fixed end state — you hand the finger's *velocity at release* to a spring, so the settle inherits the momentum the user built up. Flick a drawer down hard and release, and it should fly closed faster than a slow drag-and-release would, exactly the way a real object keeps moving after you let go of it. This is the signature "feels alive" moment devouringdetails.com's "simulating physics" and "responsive interfaces" principles are both pointing at, and it's the mechanism behind iOS sheet dismissal, the Dynamic Island's fluid morphs, and Family-Drawer-style drag interactions (which you rebuilt in [L07 — Rebuilding the Greats](./L07-rebuilding-the-greats.md)).

**3. Robustness under rapid, chaotic input.** Even with springs and velocity handoff correctly wired, code can still break under repetition: state can desync from what's on screen, event listeners can pile up, a spring can get retargeted mid-flight into a broken state, `AnimatePresence` exit animations can get orphaned if the component unmounts before they finish. This is the "does it survive being spammed" test — click a toggle twenty times in two seconds, drag-and-release a drawer five times in a row, resize a window while an animation is running. A component earns "great" only once it comes through that abuse looking exactly as clean as it did on the first, careful click.

The common thread across all three: **state must be the single source of truth, and the animation must always be a function of current state, not a scripted sequence assumed to run uninterrupted.** Every bug in this space traces back to code that implicitly assumed "this will play out exactly once, start to finish, with nothing else happening in between."

### Interruptibility in Motion — the mechanism

With Motion (`npm install motion`, `import { motion } from 'motion/react'`), interruptibility with springs is close to automatic, because `animate` targets are declarative — you say *where it should end up*, not *how to get there* — and Motion's spring engine retargets in place when the target prop changes:

```tsx
import { motion } from 'motion/react';
import { useState } from 'react';

function Toggle() {
  const [on, setOn] = useState(false);

  return (
    <button
      onClick={() => setOn(v => !v)}
      style={{
        width: 52,
        height: 32,
        borderRadius: 999,
        background: on ? '#22c55e' : '#3f3f46',
        padding: 4,
        display: 'flex',
        border: 'none',
        cursor: 'pointer',
      }}
    >
      <motion.div
        style={{
          width: 24,
          height: 24,
          borderRadius: '50%',
          background: 'white',
        }}
        animate={{ x: on ? 20 : 0 }}
        transition={{ type: 'spring', stiffness: 500, damping: 35 }}
      />
    </button>
  );
}
```

Click that toggle rapidly and the thumb never snaps or stutters — because `x: on ? 20 : 0` is just a target, and every re-render hands the spring a (possibly new) target while it keeps its current position and velocity. This is the whole trick: **don't compute a duration or a keyframe sequence — express the animation as "the current state" and let the spring do the retargeting.** A `transition={{ duration: 0.3, ease: 'easeOut' }}` tween version of the same toggle would still animate, but a rapid double-click would visibly restart from `x: 0` on every click, because a tween is not resumable mid-flight the way a spring is — verify this against current Motion docs, as tween-interruption behavior is one of the more version-sensitive corners of the API.

### Velocity handoff — the mechanism

This is the move that separates a good drawer from a great one. During the drag, you track the pointer directly (no spring, no lag — 1:1 following). On release, you read the drag's velocity and pass it into the spring as an initial condition, so the settle continues the motion rather than starting cold.

```tsx
import { motion, useMotionValue, useAnimation, PanInfo } from 'motion/react';

function Drawer({ onClose }: { onClose: () => void }) {
  const y = useMotionValue(0);
  const DISMISS_VELOCITY = 500;   // px/s — flick fast enough, and it's a dismiss regardless of distance
  const DISMISS_DISTANCE = 150;   // px — or dragged far enough, even if slow

  function handleDragEnd(_: PointerEvent, info: PanInfo) {
    const shouldDismiss =
      info.velocity.y > DISMISS_VELOCITY || info.offset.y > DISMISS_DISTANCE;

    if (shouldDismiss) {
      // Hand the release velocity to the spring so the exit
      // continues the flick instead of restarting from rest.
      onClose();
    } else {
      // Snap back — also spring-driven, so a second grab mid-snap-back
      // just redirects cleanly (interruptibility again).
    }
  }

  return (
    <motion.div
      drag="y"
      dragConstraints={{ top: 0, bottom: 0 }}
      dragElastic={0.15}
      style={{ y }}
      onDragEnd={handleDragEnd}
      animate={{ y: 0 }}
      transition={{ type: 'spring', stiffness: 400, damping: 40 }}
      exit={{ y: '100%' }}
      className="drawer"
    >
      {/* drawer content */}
    </motion.div>
  );
}
```

The key details: `drag="y"` with `style={{ y }}` gives 1:1 tracking during the gesture — Motion is directly setting the transform from pointer position every frame, no smoothing, no spring, because the finger *is* the position while it's down. `dragElastic={0.15}` gives a little resistance past the constraint edge (a "contained gesture" in devouringdetails.com's language — you can push past the boundary, but it pulls back, so you always feel the edge). `onDragEnd` receives `info.velocity`, the actual release speed, which is exactly the number a naive implementation throws away by just checking `info.offset` (distance) alone — checking velocity is what lets a fast short flick dismiss just as reliably as a slow long drag, matching how real dismiss gestures behave. When `shouldDismiss` is true and the component unmounts, `exit={{ y: '100%' }}` runs through `AnimatePresence` (from L5 — see [L05 — Motion, the Production Tool](./L05-motion-production-tool.md), rung 5); Motion's exit transitions are spring-capable too, so the exit itself remains interruptible if — edge case worth testing — the user manages to re-trigger the drawer open again before the close finishes.

```mermaid
sequenceDiagram
    participant Finger as User's finger
    participant Element as Dragged element
    participant Spring as Settle spring
    Finger->>Element: drag, 1:1 tracking, no easing
    Finger->>Element: release, with velocity v
    Element->>Spring: hand off velocity v as initial condition
    Spring->>Element: animate toward target, starting from v
    Element->>Element: settle to rest
```

*the spring never starts from zero — it inherits exactly the speed the finger was moving at the moment of release.*

One CSS-only technique worth knowing alongside this: even without a JS gesture library, you can express "give a little, then resist" with `overscroll-behavior` and a clamped `transform: translateY()` driven by a pointer listener, but production-grade contained-drag with elastic resistance and velocity capture is genuinely easier with Motion's `drag` API than hand-rolled pointer math — this is a case where reaching for the library is the correct trade, not laziness.

### Stress-hardening — the mechanism

Rapid input breaks components in a small number of recurring ways. Know the list, because you'll be auditing for exactly these:

- **Debounced state that lags reality.** If your open/close state is derived from a `setTimeout` ("wait 300ms then set `isOpen = false`") instead of driven by the animation's actual completion or the spring's actual settle, spamming the trigger desyncs the state from what's rendered. Fix: drive state transitions from user intent immediately (`setOn(v => !v)` on click, synchronously), and let the *animation*, not a timer, be responsible for catching up to state — this is exactly why the toggle example above has no timers at all.
- **Orphaned listeners.** Attaching a `pointermove`/`pointerup` listener manually on drag-start and forgetting to remove it on unmid-drag unmount (component removed from the tree while a drag is in progress) leaks a handler that fires against a dead component. Motion's `drag` prop manages this for you — another reason to prefer it over hand-rolled pointer tracking for anything gesture-driven.
- **AnimatePresence exit races.** If a list item can be added and removed within one render cycle (a filter that flickers true/false rapidly), make sure each item has a **stable, unique `key`** — Motion's exit animations are keyed off React's reconciliation, and a missing or unstable key causes it to treat a re-added item as new rather than continuing a previous exit, which reads as a snap or a duplicate flash under rapid toggling.
- **Un-clamped accumulation.** A drag handler that does `y.set(y.get() + delta)` every frame without clamping can, under a fast enough repeated gesture, walk the value outside any sane bound before your `dragConstraints` catch up, producing a visible jump on release. Always let the constraint/elastic system own the bound, not your own arithmetic.

The concrete test protocol for this rung, which you should actually run, not just imagine: open your browser, and for each interactive element, (a) click/tap it five times as fast as you physically can, (b) start a drag, reverse direction mid-drag, and release, (c) trigger it, then immediately unmount the parent component (navigate away) while it's mid-animation, and (d) resize the viewport while an animation is in flight. A great component survives all four without a console error, a stuck visual state, or a visible snap.

## The workflow (copy this)

This is the repeatable process for taking something that already works and pushing it from good to great. Run it against any component you've already built in this ladder.

1. **Pick a component that already "works."** It should already look polished on a single, clean trigger — this workflow is refinement, not a rebuild. Good candidates: your L5 drawer, your L6 polished micro-interaction, your L7 rebuild.
2. **Identify every trigger point that can fire more than once.** List them explicitly: click, drag-start, drag-move, drag-end, unmount, resize, keyboard. This is your abuse checklist.
3. **Convert every duration-based tween that can be re-triggered into a spring.** If the motion is ever interruptible by user action, it should not be a fixed-duration tween — swap `transition={{ duration: ..., ease: ... }}` for `transition={{ type: 'spring', stiffness, damping }}` (see L4's playground — [the concepts ladder](../concepts.md), rung 4 — for how to pick the numbers by feel, not guesswork).
4. **Make state the single source of truth, not the animation.** Grep your component for any `setTimeout`/`setInterval` that's standing in for "wait until the animation is done, then update state." Replace it with state driving the animation (declarative `animate={{...}}` targets) rather than the animation driving state.
5. **If the component involves a gesture, split it into three phases and implement each explicitly:** (a) *during* — 1:1 tracking, no lag; (b) *release* — capture velocity; (c) *settle* — spring seeded with that velocity toward the resolved target (open or closed, kept or dismissed).
6. **Run the four-part abuse test from the section above** (rapid re-trigger, reverse-mid-drag, unmount-mid-animation, resize-mid-animation). Watch the browser console for warnings, not just the visual.
7. **Fix what breaks, one abuse case at a time, re-testing after each fix** — don't batch multiple stress fixes together, because they can mask each other.
8. **Name the specific 10% you added.** Write one sentence per improvement: "made the toggle spring-based so double-clicks redirect instead of restart," "added velocity-based dismiss so a fast short flick works, not just a slow long drag," "removed the setTimeout-driven `isOpen` flag that desynced under rapid clicks." If you can't name it, you haven't verified you actually changed anything.

## Produce the artifact

**Build:** take a component you already have — your L5 drawer, or your L6 polished micro-interaction, or anything from L7 — and produce a "good-to-great" refined version. This is the quality bar the whole L10 motion-system library has to clear, so build it like it's going in that library, because it probably is.

Minimum bar for the artifact, all of which should be independently demonstrable:

- **Interruptibility:** every animated transition that a user can re-trigger mid-flight is spring-based and visibly redirects, rather than snapping or restarting, when re-triggered.
- **Gesture-following with velocity handoff:** at least one drag or swipe interaction tracks the pointer 1:1 during the gesture and, on release, feeds the release velocity into the settle so a fast flick behaves differently (and correctly) from a slow drag.
- **Stress-hardened:** the component survives the four-part abuse test (rapid re-trigger, reverse-mid-drag, unmount-mid-flight, resize-mid-flight) with no visual snap, stuck state, or console error.
- **Documented delta:** a short written note — a comment block or a companion `NOTES.md` — listing the specific things you changed to go from good to great, matched against step 8 of the workflow.

Reference implementation — a "great" version of a dismissible drawer, combining everything above into one file:

```tsx
// GreatDrawer.tsx
import { motion, AnimatePresence, PanInfo, useMotionValue } from 'motion/react';
import { useState } from 'react';

const SPRING = { type: 'spring', stiffness: 420, damping: 38, mass: 0.9 } as const;
const DISMISS_VELOCITY = 600; // px/s
const DISMISS_DISTANCE = 0.4; // fraction of drawer height

export function GreatDrawer() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <button onClick={() => setOpen(v => !v)}>
        {open ? 'Close' : 'Open'} drawer
      </button>

      <AnimatePresence>
        {open && (
          <motion.div
            key="backdrop"
            className="backdrop"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            transition={{ duration: 0.2 }}
            onClick={() => setOpen(false)}
          />
        )}
      </AnimatePresence>

      <AnimatePresence>
        {open && <DrawerSheet onClose={() => setOpen(false)} />}
      </AnimatePresence>
    </>
  );
}

function DrawerSheet({ onClose }: { onClose: () => void }) {
  const y = useMotionValue(0);
  // dragging=true suppresses the settle spring's initial={} jump
  // while the gesture owns the position directly.
  const [dragging, setDragging] = useState(false);

  function handleDragEnd(_: PointerEvent, info: PanInfo) {
    setDragging(false);
    const height = 480; // match your sheet's actual height, or measure it
    const pastDistance = info.offset.y > height * DISMISS_DISTANCE;
    const fastFlick = info.velocity.y > DISMISS_VELOCITY;

    if (pastDistance || fastFlick) {
      onClose(); // AnimatePresence plays `exit` below
    }
    // else: no manual snap-back needed — animate={{ y: 0 }} below
    // handles it, and it's spring-driven so a re-grab mid-snap-back
    // just redirects (interruptibility).
  }

  return (
    <motion.div
      className="sheet"
      style={{ y }}
      drag="y"
      dragConstraints={{ top: 0, bottom: 0 }}
      dragElastic={{ top: 0, bottom: 0.4 }}
      onDragStart={() => setDragging(true)}
      onDragEnd={handleDragEnd}
      initial={{ y: '100%' }}
      animate={{ y: dragging ? undefined : 0 }}
      exit={{ y: '100%' }}
      transition={SPRING}
    >
      <div className="sheet-handle" />
      {/* sheet content */}
    </motion.div>
  );
}
```

```css
/* GreatDrawer.css — compositor-only properties throughout (L3 discipline) */
.backdrop {
  position: fixed;
  inset: 0;
  background: rgb(0 0 0 / 0.4);
}

.sheet {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  height: 480px;
  border-radius: 16px 16px 0 0;
  background: canvas;
  touch-action: none; /* required so the browser doesn't fight the drag gesture with scroll */
  will-change: transform;
}

.sheet-handle {
  width: 36px;
  height: 4px;
  border-radius: 999px;
  background: rgb(0 0 0 / 0.2);
  margin: 10px auto;
}

@media (prefers-reduced-motion: reduce) {
  .sheet, .backdrop {
    transition-duration: 0.01ms !important;
  }
}
```

A few things worth noticing in that reference, because they're the exact "10%" this lesson is about: the `animate={{ y: dragging ? undefined : 0 }}` line exists specifically so the spring doesn't fight the live drag — while `dragging` is true, the motion value is entirely owned by the gesture (1:1 tracking); the instant the drag ends, `dragging` flips false and the spring takes over from wherever the finger left it, at whatever velocity Motion's internal handoff carries forward. `dragElastic={{ top: 0, bottom: 0.4 }}` gives resistance only on the dismiss direction — pulling up against the top constraint feels firm, pulling down toward dismiss feels springy and forgiving, which is a small ergonomic detail (devouringdetails.com's "ergonomic interactions") that most implementations skip. And `touch-action: none` is a small, easy-to-miss CSS detail that matters enormously on real touch devices — without it, the browser's native scroll gesture recognizer competes with Motion's drag recognizer and the sheet stutters under real (not simulated) touch input, which is exactly the kind of "only shows up under real conditions" bug this whole lesson is about.

## Pitfalls

- **Treating "it looks fine when I click it once" as proof of quality.** This is the whole trap the lesson is named after. Always run the abuse test before calling something done — a single clean trigger tells you almost nothing about robustness.
- **Reaching for a spring but keeping a `setTimeout`-driven state flag anyway.** Half-converting a component (springy motion, but state still lags behind on a timer) produces a component that *looks* interruptible but desyncs under rapid input — the visual redirects, but the underlying `isOpen` boolean flips at the wrong moment, causing subtle bugs like a second click doing nothing because state thinks it's already mid-transition.
- **Checking distance but not velocity for dismiss gestures (or vice versa).** A drawer that only checks `offset.y > threshold` misses fast short flicks; one that only checks velocity misses slow deliberate drags past the point of no return. Real dismiss gestures need both checked with an OR, as in the reference implementation.
- **Forgetting `touch-action: none` (or the equivalent) on draggable surfaces.** This is invisible in desktop testing with a mouse and only appears on a real touchscreen, which is exactly why it survives into production — test drag gestures on an actual phone, not just DevTools' touch emulation.
- **Adding `will-change` everywhere "to be safe."** `will-change` reserves a compositor layer per element it's applied to; sprinkling it broadly under the theory that "this makes everything faster" does the opposite under memory pressure. Apply it to the specific element that animates, and if you're not removing it after the interaction settles, at least keep the list of elements that carry it deliberately short (cross-reference [L03 — CSS as Your First Motion Tool](./L03-css-motion-toolkit.md) and rungs 3 and 9 of [the concepts ladder](../concepts.md)).
- **Confusing "spring" with "automatically interruptible."** A spring is interruptible by construction *only if you actually retarget it* — i.e., only if your code changes the `animate` target in response to new state, rather than, say, kicking off a fresh imperative `.play()` call each time that races against the previous one. Declarative targets (`animate={{ x: on ? 20 : 0 }}`) get this for free in Motion; imperative animation-triggering code has to earn it.
- **Testing interruptibility only in the direction you expect.** Toggling A→B→A rapidly is the easy case; the harder case is often A→B→C where C is a third distinct state reachable mid-transition (e.g., a drawer that can be dragged open, released to snap-open, then immediately dragged again before the snap-open spring has settled) — test the state machine's actual graph, not just the two states you had in mind while building it.
- **Skipping the unmount-mid-animation case because "the user probably won't do that."** They will — navigating away, a parent re-render caused by unrelated state, a route change — all can unmount a component mid-animation. Verify Motion's `AnimatePresence` (or your own cleanup) actually handles this rather than assuming it.

## Terms used

**interruptibility** — the ability of an animation to redirect gracefully from its current position and velocity when re-triggered mid-flight, instead of snapping or restarting.

**velocity handoff** — the polish move where a dragged element's release velocity is handed to a spring, so the settle continues the gesture's momentum with no discontinuity between "you're moving it" and "it's settling."

**gesture-following** — motion that tracks the user's finger or cursor 1:1 during a gesture (direct manipulation), before any spring or easing takes over.

**spring** — physics-based motion with no fixed duration, driven by stiffness/damping/mass, that settles when the simulated physics say so; the mechanism that makes interruption and velocity handoff possible.

**tween** — duration-based animation along a fixed curve from A to B; precise and repeatable, but not naturally interruptible mid-flight.

**contained gesture** — a gesture whose effect stays legible and reversible (e.g., elastic resistance past a boundary) so the user always feels where they are and can back out.

**ergonomic interactions** — designing motion and hit targets around real hands, fingers, and cursors, not idealized ones.

**AnimatePresence** — Motion's component for keeping an unmounting element in the tree long enough to play its exit animation.

**dragElastic** — a Motion `drag` prop controlling how much resistance (0 = rigid, 1 = no resistance) is applied when dragging past a constraint boundary.

**touch-action** — a CSS property that controls which native touch gestures (like scroll) the browser handles versus leaving to JavaScript; setting it to `none` on a draggable surface prevents the browser's scroll gesture from fighting a custom drag gesture.

**will-change** — a CSS hint that an element is about to animate, letting the browser prepare a compositor layer ahead of time; effective when applied narrowly, costly when applied broadly.

## Going deeper

- **animations.dev** (Emil Kowalski) — Module 4, "Good vs Great Animations," is this lesson's direct source material: transferring feeling, orchestration, accessibility, and performance at the level of detail that separates a demo from a shipped product. If you haven't worked through Module 3 (Motion, beyond the happy path) yet, that's the natural prerequisite for the gesture code in this lesson. https://animations.dev
- **devouringdetails.com** — the "responsive interfaces" and "simulating physics" principles are exactly what velocity handoff and gesture-following are instances of; its 23 downloadable React prototypes are worth deconstructing the same way you deconstructed the Family Drawer and Dynamic Island in L7. https://devouringdetails.com
- **interfacecraft.dev** — for the taste and discipline framing behind why the last 10% matters at all: the difference between software that's merely functional and software that's loved often lives entirely in details most users can't articulate but every user feels. https://interfacecraft.dev
- **Sibling guide — interaction-design** ([interaction-design](../../interaction-design/_index.md)): this is the design-*theory* companion to everything in this lesson. Its microinteraction-anatomy and optimistic-UI rungs cover the conceptual model of feedback, states, and perceived performance; this lesson is the maker's hands, wiring that theory into real springs, real gesture handlers, and real stress tests. Read that guide for *why* interruptibility and responsiveness matter to a user's trust in an interface; read this one for *how* to build it so it survives contact with a real thumb.
- Next in this ladder: [L07 — Rebuilding the Greats](./L07-rebuilding-the-greats.md) if you haven't yet rebuilt a reference interaction to apply this polish to, or [L09 — Motion That Earns Its Place](./L09-motion-that-earns-its-place.md) for making sure all this polish stays performant and accessible once it's real. Root references: [rubric](../rubric.md), [concepts](../concepts.md), [dictionary](../dictionary.md), [index](../_index.md).
