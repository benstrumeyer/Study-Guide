# Rebuilding the Greats

> The fastest way to level up is to reverse-engineer premium interactions and rebuild them from scratch — the Family Drawer, the Dynamic Island, a morphing surface.

**Tier:** Advanced · **Lesson handle:** rebuilding-the-greats

## Intuition

There's an old habit among musicians that has no real analogue in most engineering disciplines: transcription. A jazz player doesn't get great by reading a book about scales — they get great by putting on a Coltrane record, slowing it down, and picking out every single note until they can play the solo themselves, phrase for phrase. Not "something like it." The actual solo. Only after you can reproduce it exactly do you understand why it works — why that particular note lands a half-beat late, why the phrase resolves where it does instead of where you expected.

Interface craft has the same secret door, and almost nobody walks through it. Most engineers, shown a beautiful interaction — the way Apple's Messages app "Family Drawer" of app icons expands and recomputes its own height as you scroll, or the way the iOS Dynamic Island fluidly grows from a pill into a live-activity card and back — will admire it for four seconds and move on. A design engineer stops and asks a much more dangerous question: *could I build that?* Not "something in the spirit of that." That. Pixel for pixel, spring for spring, frame for frame.

This lesson is about walking through that door. Up to this rung you've been assembling a toolkit in isolation — an easing curve here (L2), a spring bench there (L4), a drawer with drag physics (L5), one micro-interaction polished to a mirror shine (L6). Rebuilding a real premium interaction is the first time you're forced to use *all of it at once*, under the harshest possible critic: a reference sitting right next to your build, so any gap between them is immediately, embarrassingly visible. There is nowhere to hide sloppy timing. There is nowhere to hide a spring that's slightly too bouncy. The reference doesn't lie, and neither does the side-by-side comparison.

The payoff is disproportionate to the effort. You will learn more about layout animation from one obsessive week rebuilding the Family Drawer than from a month of tutorials, because tutorials teach you the API surface and rebuilds teach you the *decisions* — the fact that this is a shared-layout animation, not a resize; the fact that the spring is tuned stiffer on the way open than on the way closed; the fact that the content doesn't just appear, it cross-fades against the surface's own resize so nothing ever looks like it's "popping" into a bigger box. Nobody writes that down in a blog post. You only find it by chasing the gap.

This is also, not coincidentally, the exact spine of Emil Kowalski's animations.dev course — Family Drawer, Dynamic Island, Navigation Menu, SVG animations, rebuilt live, from scratch, in front of you. That's not an accident of curriculum design. It's the fastest teaching method anyone in this field has found, and this lesson teaches you to run it yourself, on any interaction you want, for the rest of your career.

## What's actually happening

Before you write a line of code, you need to understand what a "rebuild" actually decomposes into, because "rebuild the Dynamic Island" is not a task — it's a *bundle* of five or six separable tasks, and conflating them is why most attempted rebuilds stall out. Every premium interaction worth rebuilding is a composition of mechanisms you already have names for from earlier rungs. The craft here is the deconstruction: watching the reference and correctly assigning each visible behavior to the mechanism that produces it.

**Mechanism 1 — the shape is a layout animation, not a resize animation.** When the Family Drawer's content changes (say, scrolling reveals a row of app suggestions, and the sheet needs to be taller to fit), the *sheet itself* changes height. If you reach for `height` as an animated CSS property, you already know from L3 that you're forcing layout recalculation every frame — and worse, `height` animations to `auto` don't even tween correctly in raw CSS, because the browser doesn't know the "auto" endpoint until the frame it's already at. This is precisely the wall Motion's `layout` prop exists to climb: it measures the element before and after a DOM/state change, and animates the *visual difference* using transforms under the hood (the FLIP technique — First, Last, Invert, Play), which means it's compositor-cheap regardless of which CSS properties actually changed. The lesson from L5 about layout animation solving problems CSS can't reach is not academic here — it's the load-bearing mechanism of the entire rebuild.

**Mechanism 2 — the motion is spring-driven, not duration-driven.** Watch the Dynamic Island closely, frame by frame if you have to (screen record at 0.25x — you learned this move at L1). It does not snap open in a fixed 300ms. It has a slight overshoot on some transitions and a gentle settle on others, and if you interrupt it (tap something that changes the Island's target shape mid-animation), it doesn't restart — it redirects smoothly from wherever it currently is. That's the signature of a spring (L4), not a tween. Your rebuild needs `type: "spring"` with tuned `stiffness`/`damping`, not a `duration` + `ease` pair, or it will look correct once and wrong every time a user interrupts it — which, per L8's lesson, is most of the time in real use.

**Mechanism 3 — cross-fade, not pop.** The content inside the surface almost never just "appears" the instant the surface finishes resizing. It's independently opacity-faded, usually with its own (shorter, offset) timing, layered on top of the shape change. If you skip this and let content simply exist/not-exist at full opacity, the resize will look mechanical no matter how good your spring is — because the eye reads the abrupt content pop as a *second, disagreeing* animation happening at the same time as the smooth shape change. This is choreography from L6: two motions need to agree with each other or the whole thing reads as broken, even if each piece in isolation is well-tuned.

**Mechanism 4 — shared-layout identity.** The truly hard version of this problem — and the heart of what makes the Family Drawer and Dynamic Island specifically *famous* rebuild targets — is when an element doesn't just resize, it appears to be the *same object* moving between two completely different places in the layout, sometimes even different DOM parents. A collapsed pill becomes an expanded card; a list item becomes a detail view. Motion's answer to this is the `layoutId` prop: give two elements — even ones that exist at completely different points in your component tree, even ones that never coexist because one unmounts as the other mounts — the same `layoutId`, and Motion will treat them as one continuous object, animating the visual transform between the first element's bounding box and the second's. This is what makes a morph feel like a *single surface changing shape* instead of *one thing disappearing while a different thing appears in a different spot*.

**Mechanism 5 — gesture and velocity, when applicable.** If your target has a drag-to-dismiss or drag-to-expand behavior (a real bottom sheet, not just the Family Drawer specifically), you're pulling in L5's drag handling and L8's velocity handoff: while dragging, the surface tracks the pointer 1:1; on release, the pointer's velocity at the moment of release becomes the *initial velocity* fed into the settling spring, so there's no seam between "you're moving it" and "it's finishing on its own."

The meta-lesson under all five mechanisms: a premium interaction is never one animation. It's several animations, of several different *kinds* (layout, spring, opacity, gesture), running concurrently, tuned to agree with each other. Reverse-engineering means watching until you can point at the reference and say "that's mechanism 3, offset about 60ms after mechanism 1 starts" — and you can't do that without the perceptual training from L1 and the vocabulary from L2 through L6. This rung is where all of it finally has to work together, on demand, against a merciless reference.

## The workflow (copy this)

This is the actual repeatable process — use it for any interaction, not just the three named here.

**Step 1 — Capture the reference, not your memory of it.** Screen-record the real interaction at native frame rate, then create a slowed-down copy (most OS screen tools, or just importing into any video editor and setting playback to 0.25x–0.1x, works fine). You are not allowed to work from vibes. If the interaction is the iOS Dynamic Island, record your own phone. If it's the Family Drawer or a comparable "sheet resizes to fit changing content" behavior, use a real Messages app capture or a well-known clone that's known to be faithful — the point is a *ground truth* you can scrub back to at any time, not a general impression.

**Step 2 — Deconstruct into a mechanism list before writing code.** Watch the slowed capture and write down, in plain English, every distinct thing that's moving and what kind of motion mechanism it is. For example, for the Family Drawer:

```
1. Sheet height changes when content changes  -> layout animation (shared surface)
2. Height change has slight overshoot          -> spring, moderate stiffness, low-ish damping
3. New content items fade+slide in slightly    -> opacity + small y-translate, offset ~40-80ms
   after the sheet starts resizing
4. Sheet corners stay a constant radius         -> radius is NOT part of the animated box,
   it's fixed on the container regardless of size (a common detail beginners miss)
5. Drag on the handle resizes/dismisses in real time -> gesture-driven, 1:1 tracking,
   velocity handed to spring on release
```

Writing this list is not optional busywork — it's the single highest-leverage step in the whole exercise, because it converts "make this feel like that" (untestable) into five falsifiable sub-claims you can build and check one at a time.

**Step 3 — Build the skeleton with real content, fake motion.** Get the actual DOM/layout correct first — the sheet, its content, its states — with instant, non-animated transitions (or `duration: 0`). This isolates layout bugs from motion bugs. If your shared-layout morph looks wrong, you want to know immediately whether it's because the *underlying boxes* are positioned wrong, or because the *animation* between correctly-positioned boxes is wrong. Don't debug both at once.

**Step 4 — Animate mechanism by mechanism, checking off your Step 2 list.** Add the layout animation first (mechanism 1) and get the shape change right before touching content fade. Then tune the spring (mechanism 2) using the L4-bench instincts: start around `stiffness: 300, damping: 30` for a "confident but not bouncy" surface morph and adjust from your slowed-down reference — if the reference overshoots and settles, lower damping a bit; if it's crisp with no bounce, raise it. Then layer in the content cross-fade (mechanism 3) with a short independent duration and a small stagger offset so it visually agrees with, but is not identical to, the shape change's timing.

**Step 5 — Side-by-side diff, frame by frame, and chase the gap.** Play your build and the reference at the same slowed speed, side by side (two windows, or record your own build and drop both clips into the same timeline). This is the step almost everyone skips, and it's the entire reason rebuilds work as a teaching method: you will see, undeniably, that your version's overshoot is a little too aggressive, or that your content fades in too late, or that your corner radius is subtly wrong at the mid-transition frame. Fix exactly what you see. Repeat. This loop — build, diff, adjust — is where the actual learning happens; everything before it is just setup.

**Step 6 — Stress it.** Interrupt your own animation mid-flight (trigger it again before it finishes). Drag it and let go at high velocity. If it breaks, snaps, or restarts jarringly, you've found your next fix — and you've previewed the exact discipline L8 formalizes.

## Produce the artifact

Build a from-scratch rebuild of **one** of the three canonical targets below. Pick the one you're least confident you could build cold — that's the one worth doing. This is explicitly your most ambitious component yet; budget real iteration time, not one sitting.

### Target A — The Family Drawer (shared-layout height morph)

The core mechanic: a sheet/card whose height smoothly morphs as its content changes, with the content cross-fading rather than popping.

```jsx
// FamilyDrawer.jsx
import { useState } from "react";
import { motion, AnimatePresence } from "motion/react";

const VIEWS = {
  compact: ["Camera", "Photos", "Weather"],
  expanded: ["Camera", "Photos", "Weather", "Maps", "Notes", "Calendar", "Music"],
};

export function FamilyDrawer() {
  const [view, setView] = useState("compact");
  const items = VIEWS[view];

  return (
    <motion.div
      layout
      transition={{ type: "spring", stiffness: 300, damping: 30 }}
      style={{
        width: 320,
        borderRadius: 28, // fixed radius — NOT animated, stays constant through the morph
        background: "rgba(30, 30, 34, 0.9)",
        backdropFilter: "blur(20px)",
        overflow: "hidden",
        padding: 20,
      }}
    >
      <motion.div layout="position" style={{ display: "flex", justifyContent: "space-between" }}>
        <span style={{ color: "#fff", fontWeight: 600 }}>Suggestions</span>
        <button
          onClick={() => setView(view === "compact" ? "expanded" : "compact")}
          style={{ color: "#8e8e93", background: "none", border: 0 }}
        >
          {view === "compact" ? "Show more" : "Show less"}
        </button>
      </motion.div>

      <motion.div layout style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12, marginTop: 16 }}>
        <AnimatePresence mode="popLayout">
          {items.map((label) => (
            <motion.div
              key={label} // key drives AnimatePresence's enter/exit tracking
              layout
              initial={{ opacity: 0, y: 8 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: 8 }}
              transition={{ duration: 0.18 }} // content cross-fade: short + independent of the shape spring
              style={{ textAlign: "center", color: "#fff" }}
            >
              <div style={{ width: 48, height: 48, borderRadius: 14, background: "#3a3a3c", margin: "0 auto" }} />
              <div style={{ fontSize: 11, marginTop: 6 }}>{label}</div>
            </motion.div>
          ))}
        </AnimatePresence>
      </motion.div>
    </motion.div>
  );
}
```

Notes on why this works, mapped straight back to Step 2's mechanism list: the outer `motion.div`'s `layout` prop is doing all of mechanism 1 (the FLIP-based height morph) — you never animate `height` directly. `mode="popLayout"` on `AnimatePresence` tells Motion to remove exiting items from layout flow immediately, so the surrounding grid reflows around them rather than waiting, which keeps the shape change and content change from fighting each other. The content items' own `initial`/`animate`/`exit` are mechanism 3, deliberately using a plain, shorter `duration` transition rather than the spring — content shouldn't visibly "spring," it should just resolve. **Verify the exact `AnimatePresence` mode options and default behaviors against current Motion docs** — this is one of the API surfaces most likely to have shifted since any fixed snapshot of it.

### Target B — The Dynamic Island (morphing pill via `layoutId`)

The core mechanic: one visual object that appears to be a single continuous surface even though it's rendered by completely different markup in its collapsed vs. expanded state.

```jsx
// DynamicIsland.jsx
import { useState } from "react";
import { motion, AnimatePresence } from "motion/react";

export function DynamicIsland() {
  const [expanded, setExpanded] = useState(false);

  return (
    <div onClick={() => setExpanded((e) => !e)} style={{ display: "flex", justifyContent: "center", paddingTop: 40 }}>
      <AnimatePresence mode="wait" initial={false}>
        {!expanded ? (
          <motion.div
            key="pill"
            layoutId="island" // same layoutId as the expanded card below — Motion treats these as one object
            transition={{ type: "spring", stiffness: 400, damping: 32 }}
            style={{
              width: 120,
              height: 36,
              borderRadius: 18,
              background: "#000",
              display: "flex",
              alignItems: "center",
              justifyContent: "center",
            }}
          >
            <motion.span
              key="pill-dot"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              style={{ width: 8, height: 8, borderRadius: 4, background: "#30d158" }}
            />
          </motion.div>
        ) : (
          <motion.div
            key="card"
            layoutId="island"
            transition={{ type: "spring", stiffness: 400, damping: 32 }}
            style={{
              width: 300,
              height: 140,
              borderRadius: 32,
              background: "#000",
              padding: 16,
              color: "#fff",
            }}
          >
            <motion.div
              initial={{ opacity: 0, y: 6 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: 6 }}
              transition={{ duration: 0.15, delay: 0.08 }} // content settles slightly after the shape starts
            >
              <div style={{ fontWeight: 600 }}>Timer Running</div>
              <div style={{ color: "#8e8e93", fontSize: 13 }}>04:12 remaining</div>
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  );
}
```

The `layoutId="island"` shared between the two otherwise-unrelated `motion.div`s is the whole trick — Motion measures the exiting element's box and the entering element's box and animates a smooth transform between them, which is exactly the "one continuous surface" illusion the real Dynamic Island relies on. `mode="wait"` on `AnimatePresence` here ensures the two states don't overlap mid-transition in a way that confuses the shared-layout calculation. **This is a version-sensitive API surface (`layoutId`, `AnimatePresence` mode semantics) — verify against current Motion docs before shipping**, since exact prop names and defaults have moved across major versions of this library.

### Target C — A morphing surface / real drag-dismiss sheet

If you'd rather build the gesture-heavy version, extend the L5 drawer with real velocity handoff:

```jsx
// DragSheet.jsx
import { motion, useAnimationControls } from "motion/react";

export function DragSheet({ onDismiss }) {
  const controls = useAnimationControls();

  return (
    <motion.div
      drag="y"
      dragConstraints={{ top: 0, bottom: 0 }}
      dragElastic={{ top: 0, bottom: 0.4 }}
      animate={controls}
      onDragEnd={(_, info) => {
        const shouldDismiss = info.offset.y > 120 || info.velocity.y > 500;
        if (shouldDismiss) {
          controls.start({ y: 600, transition: { type: "spring", stiffness: 300, damping: 30, velocity: info.velocity.y } });
          setTimeout(onDismiss, 300);
        } else {
          controls.start({ y: 0, transition: { type: "spring", stiffness: 400, damping: 32, velocity: info.velocity.y } });
        }
      }}
      style={{ width: 340, borderRadius: "24px 24px 0 0", background: "#1c1c1e", padding: 24, touchAction: "none" }}
    >
      <div style={{ width: 36, height: 4, borderRadius: 2, background: "#48484a", margin: "0 auto 16px" }} />
      <div style={{ color: "#fff" }}>Drag me down to dismiss</div>
    </motion.div>
  );
}
```

The load-bearing detail is `velocity: info.velocity.y` passed into the settle spring's transition config — that's the literal velocity handoff mechanism from L8, seeded here a rung early because a faithful drag-sheet rebuild is incomplete without it. **Verify the exact shape of the `PanInfo`/drag event object and spring `velocity` option against current Motion docs.**

Whichever target you pick: finish Step 5 and Step 6 of the workflow before calling it done. A rebuild that hasn't been diffed against its reference and stress-tested against interruption isn't a rebuild yet — it's a rough draft.

## Pitfalls

**Skipping the deconstruction step and going straight to code.** This is the single most common way rebuilds stall. Without a written mechanism list, you end up guessing at parameters with no way to know which of five simultaneous animations is wrong when the whole thing looks "off." Write the list first, every time.

**Animating `height` (or `width`) directly instead of using layout animation.** It's tempting because it looks like it should work, and it does look *almost* right — until you notice the janky, non-GPU-accelerated resize, or the fact that `height: auto` doesn't tween in CSS at all. Reach for Motion's `layout` prop or `layoutId`, not raw height transitions, exactly for the reasons established in L3 and L5.

**Tuning the spring by feel, in isolation, with no reference playing.** You will consistently pick something that feels fine to you and is measurably different from the target the moment you play them side by side. Always tune with the slowed reference clip visible or scrubbing at the same time — L4's bench discipline applies here at full force.

**Treating the content swap as instantaneous.** If new content just appears the instant the container finishes resizing (or worse, before it finishes), the eye reads it as two disagreeing events. Give content its own fade, usually shorter than the shape's spring and slightly delayed, so the two motions read as one choreographed gesture rather than a shape change *and then* a content pop.

**Forgetting `mode="wait"` / `mode="popLayout"` nuances on `AnimatePresence`, or a missing/unstable `key`.** Shared-layout and exit animations both depend on React correctly identifying which elements are "the same" across renders and which are new. An unstable or missing `key` — or the wrong `AnimatePresence` mode for your case — silently breaks the choreography in ways that look like a spring bug but aren't.

**Declaring victory after the happy path.** The build looks perfect the first time you trigger it slowly and let it finish. Then you tap it three times fast, or drag and release mid-animation, and it snaps or stutters or gets stuck in a half-state. This is exactly what Step 6 of the workflow exists to catch, and exactly what L8 will hold you to a much stricter bar on — start the habit here.

**Stopping at "close enough."** The instinct to ship the first version that resembles the reference is strong, especially after real effort. Resist it. The specific discipline this rung is training — diffing frame by frame and chasing the last 10-15% gap — is the discipline that separates people who can copy a demo from people who can rebuild anything they see. Don't skip the rep by declaring an 80% match "done."

**Fabricating or half-remembering Motion API details instead of checking.** The exact prop names, default values, and `AnimatePresence` mode semantics on this library have shifted across versions. Treat every code sample here — including this lesson's — as conceptually correct and verify signatures against current Motion documentation before you ship, rather than trusting memorized specifics.

## Terms used

**shared-layout animation** — a layout animation that makes an element appear to morph smoothly from one place or shape in the UI to another, as in the Family Drawer or Dynamic Island; in Motion, driven by matching `layoutId` values across otherwise unrelated elements.

**layout animation** — automatic animation of an element's position/size change (via the FLIP technique) whenever its layout shifts for any reason, without manually computing coordinates.

**FLIP** — First, Last, Invert, Play: the technique of measuring an element's position before and after a change, then animating the *visual difference* using cheap transforms instead of animating the expensive layout property directly.

**spring** — physics-based motion that pulls an element toward its target with no fixed duration; settles when the physics say so and absorbs interruptions gracefully, which is why it's the default choice for morphing surfaces that might be re-triggered mid-flight.

**velocity handoff** — the polish move where a dragged element's release velocity is fed directly into the settling spring's initial velocity, so there's no discontinuity between "you're moving it" and "it's finishing on its own."

**cross-fade** — layering an independent opacity (and often small-offset) transition on top of a shape change, so content swaps read as agreeing with the shape animation rather than popping in as a separate, disagreeing event.

**choreography** — the overall design of how multiple concurrent motions relate in time, which is what makes several independently-correct animations read as one coordinated gesture instead of a pile of things happening at once.

**gap-chasing** — the iterative practice of diffing your rebuild against a reference frame by frame and fixing the specific, named difference each pass, rather than eyeballing for a vague overall match.

**reverse-engineering (for motion)** — watching a real interaction closely enough to correctly assign each visible behavior to the underlying mechanism (layout animation, spring, cross-fade, gesture) that produces it, before attempting to reproduce it.

## Going deeper

This lesson's entire method — capture, deconstruct, rebuild, diff, iterate — is lifted directly from **animations.dev** (Emil Kowalski, Design Engineer at Linear, ex-Vercel), whose course walks through exactly this spine of rebuilds: the Family Drawer, the Dynamic Island, a Navigation Menu, and SVG animations, live and from scratch. If this rung clicked for you, that course is the natural next stop — https://animations.dev.

For a deeper library of interactions worth putting through this same process, along with the underlying principles this lesson names in passing (motion choreography, simulating physics, contained gestures, drawing inspiration), go to **devouringdetails.com** — an interactive reference manual built from real, production-grade React components, with 23 downloadable prototypes you can dissect the same way you dissected the Family Drawer here.

For the broader discipline of taste and craft that makes rebuilds worth doing in the first place — why certain details earn their place and others are noise — see **interfacecraft.dev**, a membership library on interface-design principles and craft-as-discipline from a designer who worked at Wealthfront and Dropbox.

This guide is the maker's companion to **[interaction-design](../../interaction-design/_index.md)** — that guide covers the design-theory side of the same territory (feedback, states, affordances, microinteraction anatomy, motion principles as concepts). This lesson assumes that vocabulary and puts it to work with real code; if a term here feels unfamiliar in its conceptual form rather than its implementation form, that guide is where to go.

Within this ladder: the mechanisms you composed here — easing (**[L2](./L02-easing-and-timing.md)**), springs (**[L4](./L04-spring-physics.md)**), the Motion library (**[L5](./L05-motion-production-tool.md)**), and choreography (**[L6](./L06-microinteractions-choreography.md)**) — are exactly what the next two rungs push further: **[L8](./L08-good-vs-great.md)** hardens today's rebuild against interruption and chaotic real input, and **[L9](./L09-motion-that-earns-its-place.md)** audits it for performance, accessibility, and restraint. Keep whichever target you built here — it's about to get harder to please.
