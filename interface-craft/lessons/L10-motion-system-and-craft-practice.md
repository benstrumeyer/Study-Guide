# A Motion System & a Craft Practice

> Everything converges into a coherent motion language — tokens, spring presets, a reusable component library — plus the lifelong taste-development loop that keeps you improving.

**Tier:** Master · **Lesson handle:** motion-system-and-craft-practice

## Intuition

Picture two kitchens. In the first, every dish is cooked by a different line cook improvising with whatever's nearby — one plate is oversalted, another undercooked, the sauces don't relate to each other in flavor or color, and nothing on the table looks like it came from the same restaurant. Each dish might individually be fine. Together they're chaos. In the second kitchen, there's a spice rack with five labeled jars, a house stock everyone reduces from, a plating style every cook has internalized — and now forty different dishes, made by six different hands, all read as unmistakably *this restaurant's food*. Nothing about the ingredients changed. What changed is that someone wrote the vocabulary down and everyone started drawing from the same jars.

That's the jump this lesson asks of you. Across nine rungs you built a spice rack without naming it: an easing playground in L2 taught you which curves feel confident versus gentle; a spring bench in L4 taught you which stiffness/damping/mass combinations feel snappy versus languid; a CSS snippet set in L3, an animated list and a drag-to-dismiss drawer in L5, a polished micro-interaction in L6, a rebuilt Family Drawer in L7, a hardened "great" version of something in L8, and a performance-and-accessibility audit in L9. You have ingredients. You have technique. What you don't yet have is the jar labels — the small, named, opinionated vocabulary that turns "I know how to animate things well" into "this product has a motion language, and I can hand it to someone else."

There's a second analogy worth holding alongside the first: a type system for motion. Before a design system has type tokens, every screen picks its own font sizes and the product feels improvised. After — `text-sm`, `text-lg`, `text-display` — nobody re-derives "18px, semibold, -0.01em tracking" from scratch each time; they reach for a token and consistency falls out for free. Motion tokens do the same job for time and physics: a `fast` duration, a `gentle` spring, an `enter` easing. This lesson is about writing that token set, building the small library of components that draws from it, writing down the *why* behind each choice so the system survives without you standing over every PR — and then, because code and docs aren't the whole of mastery, formalizing the practice that keeps your taste growing for the rest of your career. The system is the artifact. The practice is what you do after you ship it.

## What's actually happening

**Consolidation, not invention.** The core move at L10 is deliberately unglamorous: you are not learning a new animation technique. You're taking decisions you've already made well — a duration here, a cubic-bezier there, a spring tuned by feel in L4 — and promoting them from "the number I typed in this one component" to "the named constant every component imports." This is exactly the difference between a design system and a pile of one-off styles. A single well-animated button proves you have skill. A dozen components that all *feel like the same hand made them*, without anyone having to remember the exact bezier curve each time, proves you have a system.

**Motion tokens have three families.** Durations are the simplest: a small ordered set (something like `fast`, `base`, `slow`) covering the actual range you use, not an arbitrary scale. Easings are named curves — typically an `enter` curve (fast start, gentle settle — an ease-out shape) and an `exit` curve (quick departure — often ease-in), because entrances and exits earn different curves, a lesson from L2 and animations.dev's theory module. Spring presets are named physics profiles — something like a `snappy` preset (higher stiffness, well damped) for UI chrome and a `gentle` preset (lower stiffness, more mass) for large surfaces like sheets and drawers. The naming matters as much as the values: a token named `spring.snappy` tells the next developer *when* to reach for it in a way that `{ stiffness: 500, damping: 30 }` never will.

**A library is a set of promises kept, not a set of features.** Every component you promote into your L10 library — a button, a toggle, a drawer, a toast stack — must clear the bars set at L8 (interruptible, velocity-aware where it involves gesture, doesn't break under rapid repeated input) and L9 (compositor-only properties, a real `prefers-reduced-motion` path, no motion that doesn't earn its place). A component that looks right once but snaps or double-fires when you mash it doesn't belong in a shared library — it belongs back on the bench. The library is smaller and more disciplined than your full portfolio of built things; it's the subset you'd trust a teammate to import without checking your work.

**Documentation is a design decision, encoded in prose.** A motion language document isn't a changelog of what exists; it's the reasoning a future maintainer needs so they don't have to re-derive your taste. Good motion docs answer: what should this product's motion *feel like* in one sentence (weighty and physical? light and instant? playful?); which token to reach for in which situation; and — just as important — what NOT to do (no springs on text, no bounce on system chrome, no motion under 100ms feeling instant vs motion over 500ms feeling sluggish). This is the written form of the taste you trained in L1, now legible to someone who wasn't in your head while you built it.

**The practice outlives the project.** Here's the part that's easy to skip and shouldn't be: interfacecraft.dev and devouringdetails.com don't model "ship the system once." They model an ongoing loop — keep collecting reference interactions (the L1 habit, now permanent), keep deconstructing things you admire, keep rebuilding hard things (the L7 habit), and *teach*, because articulating why something works to another person is the sharpest test of whether you actually understand it or just have a feeling you can't defend. The teaching piece isn't a garnish on this lesson — it's the mechanism by which tacit craft becomes durable, transferable expertise, in you and in whoever reads it.

## The workflow (copy this)

This is the sequence to actually run, in order. Each step produces a piece of the final artifact.

**1. Audit and extract your tokens.** Go back through your L2–L9 work (or a real project) and list every duration, easing curve, and spring configuration you've used more than once. Don't invent new values — extract the ones that already earned their keep.

```css
/* tokens.css — the durations and easings, extracted, not invented */
:root {
  /* Durations: the actual range you use, named by feel */
  --motion-duration-fast: 120ms;   /* hover, press, small state flips */
  --motion-duration-base: 220ms;   /* default — most enter/exit motion */
  --motion-duration-slow: 400ms;   /* large surfaces: sheets, page transitions */

  /* Easings: entrances and exits earn different curves */
  --motion-ease-enter: cubic-bezier(0.16, 1, 0.3, 1);   /* fast start, soft settle */
  --motion-ease-exit: cubic-bezier(0.4, 0, 1, 1);        /* quick, gets out of the way */
  --motion-ease-inout: cubic-bezier(0.65, 0, 0.35, 1);   /* in-place moves, symmetric */
}

/* Usage: components reach for the token, never a raw number */
.button {
  transition: transform var(--motion-duration-fast) var(--motion-ease-inout),
              background-color var(--motion-duration-fast) var(--motion-ease-inout);
}
.button:active {
  transform: scale(0.97);
}

@media (prefers-reduced-motion: reduce) {
  .button {
    transition-duration: 0.01ms !important;
  }
}
```

```ts
// motion-tokens.ts — the same vocabulary for Motion (React)
// Spring presets extracted from your L4 bench, named by intent, not by number.
export const springs = {
  // UI chrome: toggles, buttons, small popovers — quick, controlled, minimal overshoot
  snappy: { type: "spring", stiffness: 500, damping: 32, mass: 1 } as const,

  // Large surfaces: sheets, drawers, modals — physical, weighty, settles calmly
  gentle: { type: "spring", stiffness: 220, damping: 26, mass: 1.1 } as const,

  // Gesture-driven, interruptible surfaces (drag-to-dismiss) — low damping, some overshoot
  playful: { type: "spring", stiffness: 300, damping: 18, mass: 1 } as const,
} as const;

export const durations = {
  fast: 0.12,
  base: 0.22,
  slow: 0.4,
} as const;

export const easings = {
  enter: [0.16, 1, 0.3, 1],
  exit: [0.4, 0, 1, 1],
} as const;

// NOTE: verify these exact spring/easing call shapes against current Motion docs —
// the values are yours; the API surface (prop names, tuple vs array) is version-sensitive.
```

**2. Promote components into the library, not invent new ones.** Take your L5 drawer, L6 micro-interaction, L8 hardened component — reimplement each one importing from the token file instead of hardcoding numbers. This is a refactor, not new feature work.

```tsx
// Drawer.tsx — the L5/L8 drawer, rebuilt on shared tokens
import { motion, AnimatePresence, PanInfo } from "motion/react";
import { springs } from "./motion-tokens";

type DrawerProps = {
  open: boolean;
  onClose: () => void;
  children: React.ReactNode;
};

export function Drawer({ open, onClose, children }: DrawerProps) {
  // Velocity handoff (L8): if the user flings the drawer down fast enough,
  // dismiss regardless of how far they dragged — intent read from velocity, not just distance.
  function handleDragEnd(_: unknown, info: PanInfo) {
    const flungDown = info.velocity.y > 500;
    const draggedFarEnough = info.offset.y > 120;
    if (flungDown || draggedFarEnough) onClose();
  }

  return (
    <AnimatePresence>
      {open && (
        <>
          <motion.div
            className="drawer-backdrop"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            transition={{ duration: 0.2 }}
            onClick={onClose}
          />
          <motion.div
            className="drawer-panel"
            drag="y"
            dragConstraints={{ top: 0, bottom: 0 }}
            dragElastic={{ top: 0, bottom: 0.4 }}
            onDragEnd={handleDragEnd}
            initial={{ y: "100%" }}
            animate={{ y: 0 }}
            exit={{ y: "100%" }}
            transition={springs.gentle}
          >
            {children}
          </motion.div>
        </>
      )}
    </AnimatePresence>
  );
}
```

```tsx
// Toggle.tsx — a small library component using the "snappy" preset by convention
import { motion } from "motion/react";
import { springs } from "./motion-tokens";

export function Toggle({ checked, onChange }: { checked: boolean; onChange: (v: boolean) => void }) {
  return (
    <button
      role="switch"
      aria-checked={checked}
      onClick={() => onChange(!checked)}
      className="toggle-track"
      data-checked={checked}
    >
      <motion.span
        className="toggle-thumb"
        layout
        transition={springs.snappy}
      />
    </button>
  );
}
```

**3. Write the motion language doc.** One page. Not exhaustive — decisive. State the feel in one sentence, then a token-usage table, then explicit "don't"s.

```md
# Motion Language — [Product Name]

**Feel:** Physical and calm. Things arrive like they have weight; nothing snaps
into place or pops without transition. We use springs for anything the user
touches directly, and tuned curves for anything that happens on its own.

## When to use what

| Situation                                | Token                          |
|-------------------------------------------|---------------------------------|
| Button/toggle/small state change          | `duration.fast` + `ease.inout` or `spring.snappy` |
| Modal, drawer, sheet entering/exiting      | `spring.gentle`                 |
| List reordering, item add/remove           | `duration.base` + layout animation |
| Drag-to-dismiss, swipe gestures            | `spring.playful` + velocity handoff |
| Page-level transitions                     | `duration.slow` + `ease.enter`/`ease.exit` |

## Don't
- Don't spring text or icons — springs are for surfaces and physical objects, not typography.
- Don't use `spring.playful`'s bounce on system chrome (nav bars, headers) — reserve overshoot
  for content the user is actively manipulating.
- Don't animate under `prefers-reduced-motion` beyond opacity — no translate/scale sweeps.
- Don't invent a fourth duration or a fifth spring without updating this doc and this file.
```

**4. Write the teaching piece.** Pick one interaction from your portfolio — the Family Drawer rebuild (L7) is a strong choice — and write it up for someone else: what it does, why each piece (easing, spring, layout animation) was chosen, what you got wrong on the first pass, and the code. This is the practice half of the artifact, not an afterthought.

**5. Restart the L1 loop, on purpose.** Add three new reference interactions to your inspiration library this week. Deconstruct one on devouringdetails.com or animations.dev you haven't studied yet. This step has no "done" — it's the habit that keeps L10 from being a one-time deliverable.

## Produce the artifact

Ship a small, real motion system with four pieces. Don't gold-plate any one of them — breadth across all four is the point.

1. **Motion tokens** — a `motion-tokens.ts` (or `tokens.css`) file with your extracted duration scale, named easing curves, and 2-3 named spring presets, each with a one-line comment on when to use it. Values must come from work you've already done in this ladder, not invented fresh.

2. **A reusable component library** — 3-5 components (a button, a toggle, a drawer, a list with add/remove, a toast) rebuilt or refactored to import exclusively from your token file — no hardcoded durations, eases, or spring configs inside the components themselves. Each must meet the L8 bar (interruptible, doesn't break under rapid input) and the L9 bar (compositor-safe properties, working `prefers-reduced-motion` path).

3. **A one-page motion language doc** — the product's motion "feel" in one sentence, a table mapping situations to tokens, and an explicit "don't" list. This is the artifact someone else uses to extend your system without you in the room.

4. **One teaching piece** — a short write-up (or a recorded walkthrough) of one interaction you built earlier in this ladder, explaining the choices in plain language for someone two rungs behind you. This is the practice half: proof you can turn tacit feel into explicit, transferable understanding.

Success looks like: you could hand all four pieces to another engineer, walk away, and the next component they ship would still look like it came from your kitchen.

## Pitfalls

- **Inventing tokens instead of extracting them.** If a duration or spring value in your token file doesn't trace back to something you actually tuned and tested in an earlier rung, it's a guess wearing a system's clothes. Pull from your bench work, not from thin air.
- **Too many tokens.** Five durations, six easings, and four springs is not a system — it's the same chaos with extra steps, because nobody can remember when to use `duration-4` versus `duration-5`. A real system is small enough to memorize. If you can't name the situation each token is for in one phrase, cut it.
- **A library that's a features list, not a quality bar.** Adding a tenth component while your third one still snaps under rapid clicking makes the library worse, not better — inconsistency compounds. Every component in the library must clear L8/L9, or it doesn't ship in the library, full stop.
- **Docs that describe what exists instead of deciding what should happen.** "We have three durations: 120ms, 220ms, 400ms" is a changelog. "Use `fast` for anything the user expects to feel instant, under their finger" is a decision. Write the second kind.
- **Treating the teaching piece as optional or as a summary.** A recap of what you built teaches nothing. A teaching piece has to expose the reasoning and the wrong turns — the parts that were actually hard — or it doesn't do the job of converting feel into transferable knowledge.
- **Stopping the taste-development loop once the system ships.** The system is a snapshot of your taste on the day you wrote it. If you stop collecting references and rebuilding hard things, the system calcifies while the state of the craft moves on. The practice in this lesson has no finish line by design.
- **Forgetting the reduced-motion and performance bars from L9 in the "final" library.** It's easy to let the polish slip in the rush to consolidate. Re-verify every promoted component against `prefers-reduced-motion` and a real frame-rate check before calling it done — consolidation is exactly when regressions hide.

## Terms used

**motion tokens** — a small named vocabulary of durations, easings, and spring presets that every component draws from, making motion consistent across a product without relying on memory.

**motion language** — the documented set of principles and tokens defining what a product's motion should feel like and when to use which preset; what turns many animations into one coherent system.

**spring preset** — a named, reusable spring configuration (stiffness/damping/mass) tuned once and reused everywhere that feel is called for, rather than re-tuned per component.

**design tokens** — the general pattern (borrowed from visual design systems) of naming a small set of values — color, spacing, type, and here, motion — so consistency is structural rather than remembered.

**component library** — here, the specific subset of built interactions that has been hardened to a shared quality bar (interruptible, compositor-safe, accessible) and is trusted for reuse without re-review.

**taste-development loop** — the ongoing, never-finished practice of collecting reference interactions, deconstructing details, rebuilding hard things, and teaching — the habit that keeps craft improving after any single system ships.

**velocity handoff** — (from L8) handing a dragged element's release velocity to a spring so the settle continues the gesture's motion without a discontinuity; used here in the drawer's dismiss-on-fling logic.

**layout animation** — (from L5) Motion's automatic FLIP-based animation of position/size changes, used in the library's list add/remove/reorder component.

**prefers-reduced-motion** — (from L9) the accessibility signal every promoted library component must honor with a real reduced path, not just removed motion.

## Going deeper

This lesson is the convergence point of the ladder, so the right next steps are less about new technique and more about depth and community:

- **animations.dev** (Emil Kowalski) — revisit Module 4, "Good vs Great Animations," specifically its treatment of orchestration and consistency across a whole product; it's the closest existing material to what a shipped motion system should feel like end to end. `https://animations.dev`
- **devouringdetails.com** — keep this as your standing reference manual, not a one-time read. Its "Drawing Inspiration" principle is effectively the taste-development loop formalized; revisit it whenever your reference collection goes stale. `https://devouringdetails.com`
- **interfacecraft.dev** — the membership library most directly about *craft as an ongoing discipline* rather than a technique to learn once; its framing of "products that are loved" is the spirit behind writing the motion language doc, not just the tokens. `https://interfacecraft.dev`
- **The sibling guide, `interaction-design`** (Interaction Design & Microinteractions — Making an Interface Feel Alive) is this guide's theory companion: it covers feedback, states, affordances, microinteraction anatomy, and the interaction system from the design-conceptual side. Where this lesson teaches you to *build* a coherent motion system, that guide's final rung teaches you to *reason about* one. Read them together: `../../interaction-design/_index.md`.
- For the mechanics beneath your compositor-safe component library, the `web-performance` and `accessibility` guides (referenced back in L9) are worth another pass now that you're auditing a whole library instead of one component at a time.

The system you ship today will be wrong in a year — your taste will have moved past it. That's not a flaw in the exercise; it's the proof the practice is working.
