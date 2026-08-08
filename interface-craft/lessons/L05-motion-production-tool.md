# Motion (Framer Motion) — The Production Tool

> Motion is the library you'll reach for in real React apps — this rung takes you past the docs demo into variants, AnimatePresence, layout animations, and gestures.

**Tier:** Intermediate · **Lesson handle:** motion-production-tool

## Intuition

Picture two ways of moving a couch. The CSS way is you and one friend, each holding a corner, executing a rehearsed plan: "on three, you lift your end 40cm while I shift mine sideways 20cm, and we both do it in 300ms." That works great as long as the couch already exists in the room and nobody changes their mind mid-lift. But real moving days are messier than that. Sometimes the couch needs to leave the room entirely — and somebody has to hold the door and walk it out, because if you just let go of it, it doesn't gracefully exit, it vanishes mid-air. Sometimes the couch needs to slide from the living room to the bedroom, and you'd rather it visibly travel the hallway than teleport. Sometimes six people are moving six pieces of furniture and you want them to look like a coordinated crew, not six people acting independently. And sometimes someone is dragging the couch by hand and it needs to follow their grip, then keep sliding a little on its own momentum when they let go.

CSS transitions and keyframes are the rehearsed two-person lift: precise, cheap, and excellent for a huge amount of UI motion (which is exactly what you built in the CSS rung). But they run out of hands for the "moving day" problems. This is where Motion — the library formerly known as Framer Motion — earns its keep. It's not a fancier way to do what CSS already does; it's the crew that solves problems CSS structurally can't: animating something as it leaves the DOM, morphing an element between two different positions or even two different components, choreographing many elements as one gesture, and wiring real finger-drag physics into a spring. This lesson is about the second day with Motion — after you've seen the five-minute docs demo where a div fades in — where the real, slightly gnarly problems live: exit timing, `key` mistakes, layout animations that jump instead of glide, gestures that need to hand off velocity to a spring. That second day is where you actually become dangerous with this tool.

## What's actually happening

**The package.** The library used to be called Framer Motion, shipped as `framer-motion`. It has since been renamed simply **Motion**, published on npm as the package `motion`, with the React bindings imported from `motion/react`. If you see `framer-motion` in old tutorials, mentally translate it — the concepts transfer almost 1:1, but always double-check import paths and exact prop names against the current Motion docs before you ship, since library APIs shift over time and this lesson favors being conceptually correct over pinning an exact version's signature.

```bash
npm install motion
```

```jsx
import { motion } from "motion/react";
```

**The core primitive: a `motion` element.** Any HTML tag gets a `motion.` prefixed twin — `motion.div`, `motion.li`, `motion.button` — that accepts extra animation props on top of the normal ones. The mental model: instead of imperatively saying "animate from X to Y," you declaratively say "here is what I should look like," and Motion figures out how to get there.

```jsx
<motion.div
  initial={{ opacity: 0, y: 8 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.2, ease: "easeOut" }}
/>
```

- `initial` — the state before the first animation (skip it with `initial={false}` if you don't want an entrance animation, e.g. on first mount of a persistent element).
- `animate` — the state Motion animates *to*. Change the value of `animate` (say, because a prop or piece of state changed) and Motion automatically animates from wherever it currently is to the new target — no manual diffing.
- `transition` — how it gets there: duration + easing for a tween, or `type: "spring"` with `stiffness` / `damping` / `mass` for a spring (see the spring-physics rung — same three real parameters, now wired through Motion instead of hand-rolled).

That much is the docs demo. The rest of this lesson is what happens once you need more than one element to move together, once elements need to leave, once position changes across renders, and once a human's finger is involved.

**Variants — choreographing a group by name.** Give related elements a `variants` object with named states instead of hardcoding `initial`/`animate` on each one, then drive the whole group from the parent.

```jsx
const list = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.05 },
  },
};

const item = {
  hidden: { opacity: 0, y: 12 },
  visible: { opacity: 1, y: 0 },
};

function Menu({ open, items }) {
  return (
    <motion.ul
      variants={list}
      initial="hidden"
      animate={open ? "visible" : "hidden"}
    >
      {items.map((it) => (
        <motion.li key={it.id} variants={item}>
          {it.label}
        </motion.li>
      ))}
    </motion.ul>
  );
}
```

Two things make this more than syntactic sugar. First, children automatically **inherit** the named state from their nearest `motion` ancestor that declares `animate` — you never tell each `<li>` to go to `"visible"`, the parent's `animate="visible"` propagates down. Second, `staggerChildren` on the parent's transition automatically offsets each child's start time, which is the orchestration/stagger technique from the choreography rung, now free instead of hand-timed.

**AnimatePresence — the thing CSS genuinely cannot do.** In plain React, when a component is removed from the tree, React unmounts it *immediately* — there is no built-in hook for "let this finish an exit animation, then actually leave." `AnimatePresence` solves exactly that: it keeps a departing child mounted in the DOM until its `exit` animation completes, then removes it.

```jsx
import { motion, AnimatePresence } from "motion/react";

function Toast({ message, onDismiss }) {
  return (
    <AnimatePresence>
      {message && (
        <motion.div
          key={message.id}
          initial={{ opacity: 0, y: 20, scale: 0.95 }}
          animate={{ opacity: 1, y: 0, scale: 1 }}
          exit={{ opacity: 0, scale: 0.9, transition: { duration: 0.15 } }}
          onAnimationComplete={onDismiss}
        >
          {message.text}
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```

The rules that trip people up on day two, every one of them load-bearing:

1. **Every direct child of `AnimatePresence` needs a stable, unique `key`.** Motion tracks presence by key — if the key changes (or is missing/duplicated), Motion can't tell "this is the same element updating" from "the old one left and a new one arrived," and your exit animation either never fires or fires on the wrong element.
2. **The child must be conditionally rendered, not conditionally styled.** `{message && <motion.div ... />}` is correct; toggling `display: none` on an always-rendered element bypasses AnimatePresence entirely — there's nothing for it to detect leaving.
3. **`AnimatePresence` must already be rendered when the child that might exit is rendered.** You can't wrap `AnimatePresence` around a component only at the moment it's about to disappear; it needs to have been watching that key the whole time.
4. **For animating a list of exits, add `mode="popLayout"`** (verify the exact prop name against current docs) so that departing siblings don't shove the remaining ones around instantly — the remaining items reflow smoothly instead of jumping the moment one leaves.

```mermaid
stateDiagram-v2
    [*] --> Mounted
    Mounted --> Mounted: key unchanged, props update
    Mounted --> ExitAnimating: item removed from render output
    ExitAnimating --> Unmounted: exit animation completes
    Unmounted --> [*]
```

*AnimatePresence holds a departing element in ExitAnimating until its exit finishes, a state plain React unmounting has no room for.*

**The `layout` prop — automatic FLIP, for free.** Any `motion` element with `layout` on it will smoothly animate whenever its position or size changes for *any* reason — a reorder, a sibling being added or removed, a CSS class changing its width, a flex container reflowing. Motion does this by measuring before and after (the "FLIP" technique — First, Last, Invert, Play — under the hood) and animating the transform delta, so it stays cheap and compositor-friendly even though the property that "changed" might have been `width` or `top`.

```jsx
<motion.li layout key={item.id}>
  {item.label}
</motion.li>
```

Add that one prop to every item in a reorderable list and drag-reordering, filtering, or insertion/removal all animate automatically — no manual position math.

**Shared layout animation — morphing between two places.** When an element needs to appear to travel from one part of the UI to a visually different one (a card that expands into a detail view, a thumbnail that becomes a hero image), give both the "before" and "after" element the *same* `layoutId`. Motion treats them as one continuous element and animates the visual properties between the two.

```jsx
{!expanded ? (
  <motion.div layoutId={`card-${id}`} className="card-collapsed" onClick={expand} />
) : (
  <motion.div layoutId={`card-${id}`} className="card-expanded" onClick={collapse} />
)}
```

This is the mechanism behind the Family Drawer's resizing surface and behind the iOS Dynamic Island's shape-shifting — a shared `layoutId` gives you a genuine morph instead of a cross-fade. You'll rebuild one of these end-to-end in the "Rebuilding the Greats" rung; here, know the primitive.

**Gestures and drag.** Motion elements accept gesture props directly — no separate event wiring:

```jsx
<motion.div
  whileHover={{ scale: 1.03 }}
  whileTap={{ scale: 0.97 }}
  drag="x"
  dragConstraints={{ left: -80, right: 0 }}
  dragElastic={0.15}
  onDragEnd={(event, info) => {
    if (info.offset.x < -60 || info.velocity.x < -400) {
      closeDrawer();
    }
  }}
/>
```

- `whileHover` / `whileTap` are declarative states applied only while the gesture is active — no `onMouseEnter`/`onMouseLeave` bookkeeping.
- `drag="x"` constrains dragging to one axis (`drag={true}` allows both); `dragConstraints` bounds how far it can travel; `dragElastic` controls how much it resists past the constraint (0 = rigid stop, 1 = follows the finger fully past the edge).
- `onDragEnd` hands you `info.offset` (distance dragged) and, critically, `info.velocity` (how fast it was moving at release) — this is exactly the number you feed into deciding "should this drawer finish closing or snap back," and it's the seed of the velocity-handoff technique you'll harden in the "Good vs Great" rung.

## The workflow (copy this)

A repeatable sequence for building any real Motion component, in the order that avoids most of the day-two pain:

1. **Build the static version first, with real DOM structure.** No animation props at all. Get the layout, keys, and conditional rendering correct as plain React. Most Motion bugs are actually React bugs (missing/unstable keys, conditional rendering done wrong) wearing an animation costume.
2. **Add `initial`/`animate`/`transition` to the elements that enter.** Pick a duration and easing (or spring) deliberately, per the easing and spring-physics rungs — don't paste a random preset.
3. **Wrap anything that needs to leave in `AnimatePresence`, and add `exit`.** Immediately check: does every child have a stable unique key? Is the child conditionally *rendered* (not conditionally hidden)? Is `AnimatePresence` mounted before the exit could ever happen?
4. **Add `layout` to elements whose position/size can change** (reorder, filter, insert/remove) and verify it doesn't fight any CSS you have that also affects size/position — layout animation and, say, a CSS `transition: all` on the same element will visibly fight each other; keep CSS transitions off properties Motion is also animating.
5. **If two states of "the same thing" appear in different places, give them a shared `layoutId`** instead of two independent animations, so it reads as one object morphing rather than two.
6. **Wire gestures last**, once the base motion feels right: `whileHover`/`whileTap` for cheap affordance, `drag` + `onDragEnd` with `info.velocity` for anything dismissible.
7. **Interrupt it on purpose before calling it done.** Trigger the animation, then immediately re-trigger or reverse it mid-flight. Does it redirect smoothly or does it visibly reset/flicker? (Full interruptibility hardening is the "Good vs Great" rung, but catching an ugly one now saves you a rebuild later.)
8. **Check the current Motion docs for anything version-sensitive** — prop names like `mode` on `AnimatePresence`, or spring defaults — before shipping the signature you half-remember.

## Produce the artifact

Build two components: an **animated list** with add / remove / reorder, and a **draggable spring drawer**. Together they're your first library-grade interactive components — real enough to reuse, and the base you'll polish further in later rungs.

### Part 1 — the animated list

```jsx
import { useState } from "react";
import { motion, AnimatePresence } from "motion/react";

let nextId = 4;

const item = {
  hidden: { opacity: 0, y: -8, scale: 0.98 },
  visible: { opacity: 1, y: 0, scale: 1 },
  exit: { opacity: 0, x: 40, transition: { duration: 0.15 } },
};

export function AnimatedList() {
  const [items, setItems] = useState([
    { id: 1, label: "Write lesson outline" },
    { id: 2, label: "Rebuild the drawer" },
    { id: 3, label: "Ship the artifact" },
  ]);

  function addItem() {
    setItems((prev) => [...prev, { id: nextId++, label: `New task ${nextId}` }]);
  }

  function removeItem(id) {
    setItems((prev) => prev.filter((it) => it.id !== id));
  }

  function shuffle() {
    setItems((prev) => [...prev].sort(() => Math.random() - 0.5));
  }

  return (
    <div className="animated-list">
      <div className="animated-list__controls">
        <button onClick={addItem}>Add</button>
        <button onClick={shuffle}>Shuffle</button>
      </div>

      <ul className="animated-list__items">
        <AnimatePresence mode="popLayout">
          {items.map((it) => (
            <motion.li
              key={it.id}
              layout
              variants={item}
              initial="hidden"
              animate="visible"
              exit="exit"
              transition={{ type: "spring", stiffness: 500, damping: 35 }}
              onClick={() => removeItem(it.id)}
            >
              {it.label}
            </motion.li>
          ))}
        </AnimatePresence>
      </ul>
    </div>
  );
}
```

```css
.animated-list__items {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.animated-list__items li {
  padding: 12px 16px;
  border-radius: 10px;
  background: var(--surface, #1c1c1e);
  color: var(--text, #f5f5f5);
  cursor: pointer;
  user-select: none;
}
```

What's actually being exercised here: `key={it.id}` is stable and derived from real identity, never array index (index keys silently break both `AnimatePresence` and `layout` — Motion ends up animating the wrong element because React reused the DOM node for a different item). `layout` on the `<li>` is what makes shuffling animate every item smoothly to its new position instead of jumping. `AnimatePresence` with `exit` is what makes removed items slide out instead of vanishing. And `variants` + a shared `transition` keeps enter/exit/reorder all speaking the same spring so the list feels like one coherent object, not three unrelated animations bolted together.

### Part 2 — the draggable spring drawer

```jsx
import { useState } from "react";
import { motion, AnimatePresence } from "motion/react";

export function Drawer() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <button onClick={() => setOpen(true)}>Open drawer</button>

      <AnimatePresence>
        {open && (
          <>
            <motion.div
              className="drawer__scrim"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              onClick={() => setOpen(false)}
            />
            <motion.div
              className="drawer__panel"
              initial={{ y: "100%" }}
              animate={{ y: 0 }}
              exit={{ y: "100%" }}
              transition={{ type: "spring", stiffness: 400, damping: 40 }}
              drag="y"
              dragConstraints={{ top: 0, bottom: 0 }}
              dragElastic={{ top: 0, bottom: 0.6 }}
              onDragEnd={(event, info) => {
                const draggedFar = info.offset.y > 120;
                const flickedFast = info.velocity.y > 500;
                if (draggedFar || flickedFast) {
                  setOpen(false);
                }
              }}
            >
              <div className="drawer__handle" />
              <h2>Drawer contents</h2>
              <p>Drag down, or flick, to dismiss.</p>
            </motion.div>
          </>
        )}
      </AnimatePresence>
    </>
  );
}
```

```css
.drawer__scrim {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.4);
}

.drawer__panel {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  background: var(--surface, #1c1c1e);
  color: var(--text, #f5f5f5);
  border-radius: 16px 16px 0 0;
  padding: 12px 20px 32px;
  touch-action: none;
}

.drawer__handle {
  width: 36px;
  height: 4px;
  border-radius: 2px;
  background: rgba(255, 255, 255, 0.3);
  margin: 0 auto 16px;
}
```

Notes on the choices that matter: the panel enters and exits via `y: "100%" → 0` inside `AnimatePresence`, which is the only reason it slides instead of teleporting off-screen when dismissed — a plain conditional render here would just delete the DOM node instantly. The spring (`stiffness: 400, damping: 40`) is tuned for "confident, doesn't overshoot" — bump `damping` down if you want it to bounce a bit on open, which is a legitimate taste choice, not a bug. `dragConstraints={{ top: 0, bottom: 0 }}` pins the resting position but `dragElastic={{ top: 0, bottom: 0.6 }}` lets it stretch downward under your finger with resistance — rigid at the top (can't drag it further open), elastic at the bottom (can drag past its resting point, with give). `onDragEnd` reads both `info.offset.y` (did you drag far enough) and `info.velocity.y` (did you flick it, even if you didn't drag far) — that's the same "distance OR velocity" logic real bottom sheets use, and it's the seed of the velocity-handoff work in the "Good vs Great" rung. `touch-action: none` on the panel is a real, necessary CSS line — without it, mobile browsers will fight Motion's drag with their own scroll gesture.

## Pitfalls

- **Index-as-key in an animated list.** `items.map((it, i) => <motion.li key={i}>)` looks fine until you add/remove/reorder — React reuses the DOM node by key, so Motion ends up animating "item at position 2" morphing into whatever item is now at position 2, not the item that actually moved or left. Always key by stable identity (an id).
- **`AnimatePresence` with no `exit` prop on the child.** Wrapping in `AnimatePresence` does nothing by itself — it's `exit` on the `motion` element that defines what "leaving" looks like. Forgetting `exit` means the element just disappears instantly, same as without `AnimatePresence` at all.
- **Toggling visibility with a style/class instead of unmounting.** `display: none`, `visibility: hidden`, or a CSS class toggle all bypass presence detection — Motion only knows an element "left" if React actually removes it from the tree.
- **`layout` fighting a CSS `transition`.** If an element has both `layout` and a CSS `transition: all 0.2s` (or `transition: width, height`, etc.), you get two systems animating the same property at once, usually producing a stutter or a weird double-ease. Keep CSS transitions off any property Motion's `layout` is also responsible for; let one system own each property.
- **Nested `layout` animations without `layoutId` where you actually want independent behavior.** Slapping `layout` on every element in a deeply nested tree can cause children to animate in confusing, compounding ways as parents resize. Apply `layout` deliberately to the elements whose position/size actually needs to animate, not everywhere reflexively.
- **Forgetting `AnimatePresence` needs to be mounted *before* the exit-triggering condition changes.** If you conditionally render `<AnimatePresence>{show && <Modal/>}</AnimatePresence>` versus `{show && <AnimatePresence><Modal/></AnimatePresence>}`, the second form never gets a chance to see the "before" state and can't animate an exit — put `AnimatePresence` outside the condition, the child inside it.
- **Drag without `dragConstraints` or without `touch-action: none`.** An unconstrained draggable element can be flung off-screen with no way back; and on touch devices, forgetting `touch-action: none` means the browser's native scroll/zoom gesture competes with Motion's drag handling, producing jittery, half-working drags.
- **Treating `whileTap`/`whileHover` as a substitute for real interaction state.** They're presentational gesture feedback, not a replacement for actual `onClick`/`onDragEnd` logic — don't try to derive application state from them.
- **Trusting a half-remembered prop name.** Motion's API has evolved (the `framer-motion` → `motion` rename is the biggest example), and exact prop names/defaults do shift between versions. Treat anything you type from memory — especially `AnimatePresence` mode values or spring defaults — as a hypothesis to verify against the current docs, not a fact.
- **Skipping the interruption test.** A component that only works when triggered once, cleanly, and left alone isn't done — re-trigger it mid-animation before you consider it finished (full hardening is the "Good vs Great" rung, but even a quick manual check here catches embarrassing resets).

## Terms used

**Motion (library)** — the production React animation library formerly called Framer Motion; npm package `motion`, imported from `motion/react`; provides variants, AnimatePresence, layout animation, and gestures.

**variants** — named animation states defined on a Motion element that let a parent choreograph its children by name, so a whole group animates as one coordinated gesture.

**AnimatePresence** — a Motion component that keeps an element mounted long enough to play its `exit` animation, solving React's inability to animate a component as it unmounts.

**layout animation** — Motion's automatic animation of an element's position/size change (via the FLIP technique) whenever its layout shifts for any reason, triggered by the `layout` prop.

**shared-layout animation** — a layout animation across two elements sharing the same `layoutId`, making one appear to morph into the other, as in the Family Drawer or Dynamic Island.

**stagger / staggerChildren** — offsetting each child's animation start by a fixed delay so a group enters as a sequence rather than all at once.

**spring (in Motion)** — a `transition={{ type: "spring", stiffness, damping, mass }}` value; physics-based motion with no fixed duration, as covered in the spring-physics rung.

**gesture props** — Motion's declarative gesture API (`whileHover`, `whileTap`, `drag`, `onDragEnd`) that applies animated states while a gesture is active, without manual event wiring.

**velocity (drag)** — the speed and direction an element was moving at the moment a drag gesture ends, available as `info.velocity` in `onDragEnd`, used to decide dismiss-vs-snap-back behavior.

**FLIP** — First, Last, Invert, Play: the technique Motion's `layout` prop uses under the hood to animate position/size changes cheaply by measuring before/after and animating a transform delta.

## Going deeper

This rung is exactly the territory of **animations.dev**'s Module 3 (Motion / Framer Motion — beyond the happy path) — Emil Kowalski's course walks through rebuilding real premium interactions (the Family Drawer, the Dynamic Island, a navigation menu, SVG animations) with this same library, which is the natural next step after this lesson: [animations.dev](https://animations.dev).

For the choreography and gesture judgment that sits on top of the mechanics taught here — inferring intent from a drag, keeping gestures contained and legible, simulating physics — **devouringdetails.com** is the canonical reference, with downloadable production React components built on exactly this stack: [devouringdetails.com](https://devouringdetails.com).

For the deeper discipline of taste and craft-as-practice behind why any of this is worth doing well, see **interfacecraft.dev**: [interfacecraft.dev](https://interfacecraft.dev).

This guide is the maker's companion to the sibling study guide **interaction-design** (`../../interaction-design/_index.md`) — that guide covers the *theory*: feedback, states, affordances, the four-part anatomy of a microinteraction, perceived performance, optimistic UI. This lesson deliberately doesn't re-teach any of that; it assumes you know *what* a good microinteraction should feel like and focuses purely on the *how* — the real Motion code that builds it. Read interaction-design for the "why," come back here for the "with what."

From here, the ladder continues into **microinteractions-choreography** (`./L06-microinteractions-choreography.md`), where the list and drawer you just built get pushed to a much higher polish through stagger and intent-reading, and eventually into **rebuilding-the-greats** (`./L07-rebuilding-the-greats.md`), where you'll use the shared-`layoutId` technique from this lesson to reconstruct a real morphing interaction like the Dynamic Island from scratch.
