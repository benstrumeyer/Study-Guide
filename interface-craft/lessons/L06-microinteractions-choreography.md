# Micro-interactions & Choreography

> A great micro-interaction is many small decisions choreographed into one felt moment — this rung is about staggering, orchestration, and finishing one interaction to a high polish.

**Tier:** Intermediate · **Lesson handle:** microinteractions-choreography

## Intuition

Picture a card dealer fanning a deck across a table. Every card follows the same physical law — gravity, friction, the flick of the wrist — but the dealer doesn't drop all fifty-two at once. Each card leaves a beat after the last, so your eye can follow the whole gesture as *one* motion instead of a mess of falling paper. That half-second of offset is the entire difference between "a deck of cards fell" and "a dealer fanned the deck." Nothing about the individual card motion changed. What changed is the *timing relationship between the cards* — and that relationship is choreography.

Now picture the opposite: you tap a "like" button and five things need to happen — the heart icon fills in, a burst of particles flies outward, a counter increments, a tooltip fades, maybe a haptic buzzes on mobile. If you fire all five as a single `Promise.all` of simultaneous animations, you get a flinch — a mechanical "pop" where the interface visibly did five things at exactly the same instant, and a flinch reads as a glitch, not a gift. If you instead let the fill lead, the burst follow ten milliseconds later, and the counter increment settle in last, you get something that reads as *considered* — like the interface has an internal sense of sequence, cause, and effect. This is a micro-interaction with choreography, and it's the difference between a button that flashes and a button you want to press again.

This rung is not about learning new motion primitives — you already have easing (L2), CSS (L3), springs (L4), and Motion's toolbox (L5). This rung is about *composition*: taking those primitives and arranging them in time and space so a cluster of small motions reads as one authored moment. It's also about *listening* — reading the user's gesture (direction, speed, where their attention is) so the choreography responds to intent rather than just replaying a fixed script. And critically, it's about *finishing* — most engineers ship a micro-interaction the moment it "basically works." This rung asks you to keep going past that point, into the territory devouringdetails.com calls motion choreography and inferring intent, until the one interaction you're building would survive scrutiny from a design engineer at a top product studio.

## What's actually happening

### The anatomy of a micro-interaction, revisited for making

The interaction-design guide's microinteraction-anatomy rung teaches the four-part conceptual model: trigger, rules, feedback, loops/modes. That's the *design* lens — what the interaction is supposed to communicate. This lesson is the *maker's* lens on the same object: given that four-part shape, what are the actual timing decisions, in milliseconds, that make the feedback phase feel crafted instead of assembled? If you haven't read that guide's rung, it's worth doing so as the conceptual scaffolding underneath everything below — this lesson deliberately does not re-teach it.

From the maker's chair, a micro-interaction decomposes into a timeline you control at the level of individual elements:

1. **Anticipation** — a tiny pre-motion that primes the eye before the main event (a button that compresses 2px before it triggers its real animation).
2. **The primary motion** — the thing that's actually communicating the state change (the fill, the reveal, the transform).
3. **Secondary motions** — everything riding along with the primary motion (particles, counters, glows, shadows).
4. **The settle** — how everything comes to rest; whether it overshoots and springs back, or eases to a calm stop.

Each of those four phases can, and usually should, be offset from its neighbors by a small amount of time. That offsetting is orchestration, and the specific technique of applying a small, uniform (or curved) delay across a set of elements is staggering.

### Orchestration and stagger: the actual numbers

The number that matters most in this whole lesson is small: **20–80ms**. Below roughly 20ms, a stagger is imperceptible — your eye fuses it back into "simultaneous." Above roughly 100–120ms per element, a group animation starts to feel slow and deliberate rather than snappy, and if you have more than eight or ten elements, the last one lags noticeably behind the first. The sweet spot most shipped products land in is **30–50ms per element**, which is fast enough to feel like one gesture and slow enough for the eye to register the sequence.

Here's the same list-entrance choreography in three forms — plain CSS with a stagger baked into `animation-delay`, and Motion's two idiomatic ways of expressing the same thing.

**Pure CSS stagger** (no JS needed if the list is static or server-rendered):

```css
/* Each list item fades and slides up, offset by 40ms per item */
.list-item {
  opacity: 0;
  transform: translateY(8px);
  animation: item-in 320ms cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.list-item:nth-child(1) { animation-delay: 0ms; }
.list-item:nth-child(2) { animation-delay: 40ms; }
.list-item:nth-child(3) { animation-delay: 80ms; }
.list-item:nth-child(4) { animation-delay: 120ms; }
.list-item:nth-child(5) { animation-delay: 160ms; }

@keyframes item-in {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

For a variable-length list you'd generate the `nth-child` delays with a preprocessor or inline `style` attribute — `style={{ animationDelay: `${i * 40}ms` }}` — rather than hand-writing rules per index.

**Motion, variants with `staggerChildren`** — this is the idiomatic way to express the exact same choreography declaratively, and it's the one you'll reach for most in production React:

```jsx
import { motion } from 'motion/react';

const listVariants = {
  hidden: {},
  visible: {
    transition: {
      staggerChildren: 0.04, // 40ms between each child's start
      delayChildren: 0.05,   // small anticipation before the group begins
    },
  },
};

const itemVariants = {
  hidden: { opacity: 0, y: 8 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.32, ease: [0.16, 1, 0.3, 1] },
  },
};

function AnimatedList({ items }) {
  return (
    <motion.ul variants={listVariants} initial="hidden" animate="visible">
      {items.map((item) => (
        <motion.li key={item.id} variants={itemVariants}>
          {item.label}
        </motion.li>
      ))}
    </motion.ul>
  );
}
```

The parent declares `staggerChildren`; every `motion.li` that opts into the `itemVariants` name inherits the offset automatically — you never hand-compute a delay per index. This is the real payoff of variants from L5: they're not just about sharing a state name, they're an orchestration mechanism.

**Manual stagger with `transition.delay`**, useful when the elements aren't uniform children of one variants tree (e.g., a heterogeneous toast stack):

```jsx
{toasts.map((toast, i) => (
  <motion.div
    key={toast.id}
    initial={{ opacity: 0, y: -12, scale: 0.95 }}
    animate={{ opacity: 1, y: 0, scale: 1 }}
    exit={{ opacity: 0, x: 80, transition: { duration: 0.2 } }}
    transition={{
      type: 'spring',
      stiffness: 500,
      damping: 35,
      delay: i * 0.04,
    }}
  >
    {toast.message}
  </motion.div>
))}
```

Note the asymmetry: the *entrance* is staggered and spring-driven (it should feel alive, arriving one after another), but the *exit* is a fast, un-staggered tween (`duration: 0.2`, no delay) — when something leaves, it should get out of the way immediately, not linger through a considerate offset. This asymmetry — expressive entrances, brisk exits — is one of the most reliable taste rules in the whole craft, straight from animations.dev's theory module, and it applies as much to choreography as it does to a single element.

### Direction matters: staggering from the point of origin

A subtler move: the *order* of the stagger should usually follow the spatial or causal origin of the action, not just DOM order. If a user taps a "select all" checkbox at the top of a list, staggering top-to-bottom feels natural — the wave propagates away from the trigger. If they tap a floating action button at the bottom-right and a menu of options fans out above it, the items closest to the button should animate first, with the stagger radiating outward and upward. Getting this backwards — animating the item farthest from the actual tap first — is a common, subtle way choreography reads as "off" even though every individual easing curve is correct.

```jsx
// Fan a radial menu out from the trigger button, ordering the stagger by distance
const items = menuItems.map((item, i) => ({
  ...item,
  distance: i, // assume items are already ordered nearest-to-farthest from the FAB
}));

<motion.div variants={{ visible: { transition: { staggerChildren: 0.035 } } }}
  initial="hidden" animate="visible">
  {items.map((item) => (
    <motion.button
      key={item.id}
      variants={{
        hidden: { opacity: 0, scale: 0.6, y: 10 },
        visible: { opacity: 1, scale: 1, y: 0 },
      }}
      transition={{ type: 'spring', stiffness: 400, damping: 28 }}
    >
      {item.icon}
    </motion.button>
  ))}
</motion.div>
```

### Inferring intent: reading the gesture, not just the event

A discrete click is an event: it happened or it didn't. A drag, a scroll, or a hover carries much more — direction, velocity, and trajectory — and devouringdetails.com's "inferring intent" principle is about using that richer signal instead of throwing it away. The clearest example is a swipeable card (think a dismiss-to-archive email row): rather than waiting for the drag to end and then deciding "was that a dismiss or not," you let the in-progress drag position continuously predict the outcome and preview it.

```jsx
import { motion, useMotionValue, useTransform, animate } from 'motion/react';

function SwipeToDismiss({ onDismiss, children }) {
  const x = useMotionValue(0);
  // As the card is dragged, telegraph the intent: fade + tint before the user commits
  const opacity = useTransform(x, [-200, 0, 200], [0.3, 1, 0.3]);
  const background = useTransform(
    x,
    [-200, -40, 0, 40, 200],
    ['#fee2e2', '#ffffff', '#ffffff', '#ffffff', '#dcfce7']
  );

  function handleDragEnd(_, info) {
    const swiped = Math.abs(info.offset.x) > 120 || Math.abs(info.velocity.x) > 500;
    if (swiped) {
      // Hand off velocity so the exit continues the gesture's momentum (see L8)
      animate(x, info.offset.x > 0 ? 400 : -400, {
        type: 'spring',
        velocity: info.velocity.x,
        stiffness: 300,
        damping: 30,
        onComplete: onDismiss,
      });
    } else {
      animate(x, 0, { type: 'spring', stiffness: 500, damping: 32 });
    }
  }

  return (
    <motion.div
      drag="x"
      dragConstraints={{ left: 0, right: 0 }}
      dragElastic={0.7}
      style={{ x, opacity, background }}
      onDragEnd={handleDragEnd}
    >
      {children}
    </motion.div>
  );
}
```

Two intent signals are read here, not one: `info.offset.x` (how far they've dragged — did they mean to commit) and `info.velocity.x` (how fast they're moving — a fast short flick should dismiss even if the offset threshold wasn't fully reached, the way a real flick of a card off a table doesn't need to travel far to register). The background-tint interpolation is the choreography layer: it doesn't wait for a decision, it *leans* toward the predicted outcome continuously, so the user feels the interface understanding them mid-gesture rather than judging them after the fact. `useTransform` mapping one motion value to several derived values (opacity, color) so many things read from a single gesture is itself a small piece of choreography — one input driving a coordinated ensemble of outputs. (Verify current `useTransform` / `animate()` call signatures against the current Motion docs — this is a version-sensitive corner of the API.)

### Contained gestures: legible and reversible

A gesture is contained when the user can always feel where they are inside it and can back out cleanly. The `dragElastic={0.7}` above is doing real work: it means the card can be dragged past its natural resting bounds but with resistance, like a rubber band, so the user gets continuous feedback that they're pulling against something rather than the element either being rigidly locked or flying free. Compare this to a naive implementation with no elastic constraint and no return-spring on release — the user drags, releases short of the threshold, and the card just stays wherever it was left, disconnected from any "home" state. That's an uncontained gesture: it doesn't communicate its own rules.

The contained-gesture checklist worth internalizing:

- There's always a legible "home" position the element returns to if the gesture doesn't complete.
- The further you drag, the more resistance you should feel (elastic/rubber-banding), or a clear boundary.
- Releasing mid-gesture never leaves the UI in an ambiguous, un-styled, in-between state.
- The visual feedback (tint, scale, blur) during the gesture previews the outcome, so committing never feels like a surprise.

### Choreographing a compound moment: the "add to cart" burst as a worked example

Let's build the full anatomy of one finished micro-interaction end to end, since that's literally this rung's artifact. The brief: tapping "Add to cart" should (1) give an immediate anticipatory press, (2) show the primary confirmation (a checkmark morph), (3) launch secondary particles that arc toward a cart icon, (4) increment the cart badge count in sync with the particles' arrival, and (5) settle everything back to rest — all choreographed, not simultaneous.

```jsx
import { motion, AnimatePresence, useAnimate } from 'motion/react';
import { useState } from 'react';

function AddToCartButton({ onAdd, cartIconRef }) {
  const [status, setStatus] = useState('idle'); // idle | confirming | done
  const [scope, animate] = useAnimate();

  async function handleClick() {
    if (status !== 'idle') return;

    // 1. Anticipation — a fast compress before anything else happens
    await animate(scope.current, { scale: 0.94 }, { duration: 0.08, ease: 'easeOut' });

    // 2. Primary motion — morph into the confirmed state
    setStatus('confirming');
    await animate(scope.current, { scale: 1 }, {
      type: 'spring', stiffness: 500, damping: 22,
    });

    // 3. Secondary motion — fire particles slightly AFTER the primary reads,
    //    so the eye registers "confirmed" before "celebrating"
    setStatus('done');
    onAdd(); // parent renders particles + increments the badge on its own stagger

    // 4. Settle — return the button to idle after the ensemble has read
    setTimeout(() => setStatus('idle'), 900);
  }

  return (
    <motion.button ref={scope} onClick={handleClick} whileTap={{ scale: 0.96 }}>
      <AnimatePresence mode="wait">
        {status === 'idle' && (
          <motion.span key="label" exit={{ opacity: 0 }}>Add to cart</motion.span>
        )}
        {status !== 'idle' && (
          <motion.svg
            key="check"
            initial={{ scale: 0, rotate: -45 }}
            animate={{ scale: 1, rotate: 0 }}
            transition={{ type: 'spring', stiffness: 600, damping: 20 }}
            viewBox="0 0 24 24"
          >
            <path d="M4 12l5 5L20 7" fill="none" stroke="currentColor" strokeWidth="2" />
          </motion.svg>
        )}
      </AnimatePresence>
    </motion.button>
  );
}
```

The particle burst itself is a small staggered ensemble launched from the button's screen position toward the cart icon's screen position — each particle offset by a few milliseconds and given slightly randomized arc parameters so they don't read as identical clones moving in lockstep (real confetti isn't uniform):

```jsx
function ParticleBurst({ from, to, count = 6 }) {
  const particles = Array.from({ length: count }, (_, i) => i);

  return (
    <>
      {particles.map((i) => {
        const angle = (i / count) * Math.PI - Math.PI / 2 + (Math.random() - 0.5) * 0.4;
        const midX = from.x + Math.cos(angle) * 40;
        const midY = from.y - 60 - Math.random() * 20;
        return (
          <motion.div
            key={i}
            className="cart-particle"
            initial={{ x: from.x, y: from.y, opacity: 1, scale: 1 }}
            animate={{
              x: [from.x, midX, to.x],
              y: [from.y, midY, to.y],
              opacity: [1, 1, 0],
              scale: [1, 1.1, 0.4],
            }}
            transition={{
              duration: 0.6,
              delay: i * 0.025, // 25ms stagger — fast, these are secondary elements
              ease: [0.16, 1, 0.3, 1],
              times: [0, 0.4, 1],
            }}
          />
        );
      })}
    </>
  );
}
```

Notice the `times` array — it's what lets a single `animate` call describe a *curved path* (out and up, then arcing down into the cart) with a keyframe array instead of a straight line, which is what makes the particles read as thrown rather than teleported. And the badge count increment should itself be delayed to land right as the first particle arrives — usually `count * stagger + duration * 0.4` roughly — so the number ticking up feels like a *consequence* of the particles landing, not an unrelated simultaneous event. That causal sequencing — button press, then confirm, then particles, then count, then settle — each phase reading a beat after the last, is choreography in miniature, and it is the entire subject of this lesson.

### CSS-only choreography for when you don't have Motion

Not every project has React or a JS animation library available, and a huge amount of real choreography ships in pure CSS using custom properties to parameterize the stagger:

```css
.toast {
  --i: 0; /* set per-element via inline style="--i: 2" */
  opacity: 0;
  transform: translateY(-10px) scale(0.96);
  animation: toast-in 260ms cubic-bezier(0.16, 1, 0.3, 1) forwards;
  animation-delay: calc(var(--i) * 40ms);
}

@keyframes toast-in {
  to { opacity: 1; transform: translateY(0) scale(1); }
}
```

```html
<div class="toast" style="--i: 0">First</div>
<div class="toast" style="--i: 1">Second</div>
<div class="toast" style="--i: 2">Third</div>
```

This `calc(var(--i) * Xms)` pattern is worth memorizing — it's the CSS-native equivalent of `staggerChildren` and it works with zero JavaScript, which matters for choreography that needs to survive on the very first paint before any hydration has happened.

## The workflow (copy this)

A repeatable process for taking one micro-interaction from "it basically works" to "finished":

1. **Storyboard the phases on paper (or in a comment) before writing code.** List every element that moves and, for each, its trigger, its role (primary or secondary), and roughly when it should start relative to t=0. This forces the choreography decision to be explicit instead of accidental.
2. **Build the primary motion first, alone, with no secondary elements.** Get the one thing that actually communicates the state change feeling right in isolation — correct easing (L2), correct property (L3), spring or tween as appropriate (L4).
3. **Add secondary elements one at a time, each with an explicit offset from the primary.** Don't add them all at once — you won't be able to tell which offset is wrong. Start with everything at `delay: 0` to see the "flinch," then introduce staggering until it dissolves into a sequence.
4. **Tune stagger amount by feel, in the 20–80ms band, then commit to a number and reuse it.** Don't leave it as an arbitrary decision per-component — this number is a candidate for your L10 motion tokens.
5. **Check direction.** Does the stagger radiate from the trigger's spatial or causal origin? If the interaction was triggered from a specific point (a click, a drag release position), order the sequence outward from there, not from arbitrary DOM order.
6. **Make the exit brisk and un-staggered (or lightly reverse-staggered) even if the entrance is elaborate.** Entrances earn patience; exits should get out of the way.
7. **If the interaction involves a gesture, read velocity and direction, not just the end state.** Preview the outcome continuously during the gesture (tint, scale, position) so the user isn't surprised by the resolution.
8. **Verify containment.** Drag it and let go early. Drag it and let go late. Does it always resolve to a legible, intentional state? Never leave it stranded mid-gesture.
9. **Settle deliberately.** Decide, on purpose, whether the final state should overshoot-and-settle (springy, playful) or ease-in-and-stop (calm, precise) — and make sure every element in the ensemble resolves to a stable rest state, not a jittering one.
10. **Test at real speed, then test slow.** Trigger it repeatedly at normal human speed to check it feels right, then screen-record and scrub at 0.25x (the L1 habit) to check every phase is doing what you intended and nothing is fighting anything else.
11. **Respect `prefers-reduced-motion`** even at this micro scale — a reduced path should keep the state-communicating feedback (the checkmark, the count updating) while dropping the large sweeping motion (the particle arcs). This is previewed here; the full accessibility treatment is L9's subject.

```css
@media (prefers-reduced-motion: reduce) {
  .cart-particle { display: none; }
  .toast { animation-duration: 1ms; animation-delay: 0ms; }
}
```

## Produce the artifact

**Build one micro-interaction, polished to a high finish.** Pick exactly one of: a notification toast stack, an add-to-cart burst (the worked example above is a real starting point, not a toy — take it further), or a multi-item menu that fans open from a trigger. Do not spread effort across multiple interactions this rung — the whole point is disproportionate care on *one* moment.

Your finished artifact should demonstrably include:

- **A full phase breakdown**: anticipation → primary → secondary(s) → settle, each phase's timing and easing chosen on purpose, not defaulted.
- **Orchestrated stagger** across at least three elements, tuned into the 20–80ms band, with the direction of the stagger matching the interaction's spatial or causal origin.
- **An asymmetric entrance/exit** — the entrance may be elaborate and staggered; the exit should be fast and get out of the way.
- **At least one place where intent is inferred** — velocity, direction, or drag distance changing the choreography's outcome or preview, not just a binary trigger/response.
- **A contained gesture**, if your chosen interaction involves dragging or a continuous input — a legible home state, resistance at the edges, and no way to leave the UI stranded.
- **A deliberate settle** — decide and be able to say out loud whether it overshoots or eases to a stop, and why that reads as right for this interaction.
- **A working `prefers-reduced-motion` fallback**, even if minimal.

Ship it as a real, runnable component (a CSS file plus markup, or a React component using Motion) — not a video, not a Figma prototype. This is the component you'll return to in L8 and hold to the "good vs great" bar (interruptibility, velocity handoff, robustness under spamming), so build it with real state and real event handlers now, not a scripted one-shot demo that only works when triggered exactly once.

## Pitfalls

- **Simultaneous-fire ("the pop").** The single most common mistake: every element in the ensemble starts at `delay: 0`. It's technically correct and reads as broken. If more than two things change state at once, that's the default flinch to design out.
- **Stagger too slow.** Over-staggering a large list (say 150ms+ per item across twenty items) makes the interface feel sluggish and makes users wait through an animation instead of being served by it. If you have many elements, either cap the total stagger duration (compress the per-item delay as count grows) or stagger only the first handful and snap the rest in.
- **Ignoring the origin point.** Staggering strictly by DOM order when the trigger was spatially elsewhere (a FAB at the bottom animating a menu top-to-bottom) reads as subtly wrong even to viewers who can't say why.
- **Over-staggering the exit.** A slow, considerate staggered exit makes dismissal feel like it's dragging its feet. Exits should almost always be faster and less staggered (or not staggered at all) than entrances.
- **Choreographing without reading the gesture.** Building a drag-to-dismiss that only decides the outcome on `dragend`, with no continuous preview during the drag, throws away the richest signal you have and makes the resolution feel like a verdict instead of a response.
- **Uncontained gestures.** Letting an element get dragged with no elastic resistance, no bounds, and no guaranteed return-to-home leaves users unsure whether they "did it right," which erodes trust in every other gesture in your product.
- **Confusing "more particles" with "more polish."** Choreography is about the *relationships between* a small number of well-timed elements, not raw quantity. Six well-choreographed particles beat thirty simultaneous ones every time.
- **Forgetting the settle.** Ending an interaction the instant the primary motion completes, with secondary elements still mid-flight or springs still oscillating, leaves the UI in a state that never quite finishes — always let every element the ensemble touched come fully to rest before considering the interaction "done."
- **Treating this rung as "add more animations."** The rubric signal for this rung is depth on one interaction, not breadth across many. Resist the urge to build five mediocre choreographed moments instead of one excellent one.

## Terms used

**orchestration** — Coordinating the timing of multiple animating elements so they move as a considered sequence rather than a simultaneous pop.

**stagger** — Offsetting the start of each element's animation by a small, consistent amount (typically 20–80ms) so a group reads as a cascade instead of appearing all at once.

**choreography** — The overall design of how multiple motions relate in time and space; the discipline separating a crafted micro-interaction from an assembled one.

**inferring intent** — Reading a gesture's direction and velocity, not just its discrete start/end events, to predict and preview what the user means before they finish.

**contained gesture** — A gesture whose effect stays legible and reversible throughout, with a clear home state and resistance at its bounds, so the user always feels in control.

**anticipation** — A small pre-motion (a compress, a lean) that primes the eye immediately before the main motion of an interaction.

**settle** — How an interaction comes to rest at the end — whether it overshoots and springs back, or eases calmly to a stop — and the discipline of making sure every element involved reaches a stable final state.

**variants (Motion)** — Named animation states that let a parent component choreograph its children collectively, the mechanism underlying declarative stagger via `staggerChildren`.

**velocity handoff** — Passing a gesture's release velocity into the animation that follows it (previewed here via `info.velocity.x`; the full treatment of interruption-proofing this is L8's subject).

## Going deeper

- **devouringdetails.com** — this lesson's most direct source; its principles page on **motion choreography** and **inferring intent** are exactly this rung's subject, worked through production React component examples you can pick apart. Its **contained gestures** principle is the deeper read behind the drag-to-dismiss section above. If you build only one of this lesson's exercises, cross-reference your result against a devouringdetails.com component of the same shape and diff the feel.
- **animations.dev** (Emil Kowalski) — Module 4, *Good vs Great Animations*, covers orchestration and the felt difference between a rushed and a considered sequence; its earlier modules are the grammar (easing, springs) this lesson assumes you already have from L2 and L4. Its walkthroughs of the Family Drawer and Dynamic Island (the subject of L7) are themselves choreography case studies worth watching even before you get there.
- **interfacecraft.dev** — useful here less for technique and more for the discipline of finishing: its framing of taste and craft-as-discipline is the mindset behind this rung's instruction to polish *one* interaction disproportionately rather than build five average ones.
- **Sibling guide — [interaction-design](../../interaction-design/_index.md)**: this is the design-theory companion to everything in this lesson. Its own micro-interaction rung teaches the four-part anatomy (trigger, rules, feedback, loops/modes) conceptually — read it if you want the "why" underneath the timing decisions made here, but this lesson deliberately doesn't restate those concepts, only builds on top of them.
- Within this guide: revisit **[L2 — Easing & Timing](./L02-easing-and-timing.md)** and **[L4 — Spring Physics & Natural Motion](./L04-spring-physics.md)** for the primitives this lesson composes; continue to **[L7 — Rebuilding the Greats](./L07-rebuilding-the-greats.md)** to see choreography at the scale of a full premium interaction, and **[L8 — Good vs Great](./L08-good-vs-great.md)** to take the artifact you build here and harden it under interruption and rapid input.
- See also **[../rubric.md](../rubric.md)**, **[../concepts.md](../concepts.md)**, and **[../dictionary.md](../dictionary.md)** for this guide's full ladder and term reference.
