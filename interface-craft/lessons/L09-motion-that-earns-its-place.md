# Motion That Earns Its Place

> Great motion is also responsible motion — 60fps and no jank, accessible to prefers-reduced-motion, and present only when it serves a purpose.

**Tier:** Expert · **Lesson handle:** motion-that-earns-its-place

## Intuition

Think about the last time you were in a car with a driver who was technically skilled but showed off — hard accelerations, late braking, tight turns taken a little too fast. Every individual maneuver was impressive. The ride was exhausting. Now think about a driver who is actually good: you barely notice the transitions between speeds, you never feel thrown against the door, and you arrive relaxed. The skill is identical or greater. The difference is that the second driver is optimizing for your experience, not for demonstrating what the car can do.

By the time you reach this rung, you can make almost anything move. You've built springs that feel alive (L4), production components with Motion (L5), staggered choreography that reads as intentional (L6), pixel-accurate rebuilds of premium interactions (L7), and interruptible, velocity-aware polish that survives chaotic input (L8). You are, mechanically, a very good driver. This lesson is about becoming a *responsible* one — because an interface animator with full command of the toolkit and no restraint is more dangerous than one with limited skill, not less. A junior engineer who doesn't know how to build a parallax hero section can't hurt anyone with it. You can. That's exactly why this rung exists.

Responsible motion has three obligations, and they map onto three kinds of harm an unaccountable animation can do. It can hurt *performance* — stutter through frames it can't afford to drop, and stuttering motion reads as broken software even when the underlying app is fine. It can hurt *people* — some of your users experience motion not as delight but as nausea, vertigo, or a genuine barrier to using the product, and ignoring `prefers-reduced-motion` is the accessibility equivalent of building stairs with no ramp. And it can hurt *attention* — decorative motion that doesn't tell the user anything is a tax on their patience and their battery, paid for nothing. This lesson gives you the diagnostic tools for all three, and — the harder, more expert skill — the judgment to cut motion you built and liked, because it didn't earn its place.

## What's actually happening

### Obligation 1: performance — the 16ms you don't own

A screen refreshing at 60Hz gives the browser about 16.7 milliseconds to produce each frame. Miss that budget and a frame gets dropped — the browser shows the previous frame again, which reads to your eye as a stutter, a hitch, a millisecond of "something's wrong." You already know from L3 that the render pipeline runs roughly: **JavaScript → Style → Layout → Paint → Composite**. Any property change that forces the browser to redo Layout (width, height, top, left, margin) or Paint (background-color, box-shadow, border-radius on a large element) burns through that 16ms budget doing work the compositor could have skipped entirely. Animate `transform` and `opacity` instead, and in the ideal case the entire animation happens on the compositor thread, off the main thread, immune to whatever your JavaScript is doing.

That's the theory you already know. The practice, at this rung, is *proving it* — with a profiler, on a real page, not from memory.

Open Chrome DevTools → Performance panel, click record, trigger the animation, stop recording. You're looking at three things:

1. **The frame chart at the top.** Green bars are frames that stayed under budget. Red triangles or a jagged, tall silhouette mean dropped frames — a frame that took the browser longer than ~16ms to produce.
2. **The Main track.** If you see wide purple ("Layout") or wide magenta/pink ("Paint") blocks recurring every frame during your animation, you've found a property forcing layout/paint every tick — the classic mistake is `top`/`left` positioning, animated box-shadow, or width/height transitions.
3. **The Rendering tab's "Frame Rendering Stats" and "Layer borders" overlays.** Layer borders show you which elements got promoted to their own compositor layer — if the element you're animating doesn't have one, `transform`/`opacity` changes on it will still force a repaint of the whole area, because the browser has nothing to composite in isolation.

Here's a before/after you can literally paste into a scratch HTML file and profile yourself:

```css
/* BEFORE — animates layout properties. Forces layout recalculation every frame. */
.card--jank {
  position: absolute;
  top: 0;
  left: 0;
  width: 200px;
  transition: top 300ms ease-out, left 300ms ease-out, width 300ms ease-out;
}
.card--jank.is-open {
  top: 40px;
  left: 40px;
  width: 320px;
}
```

```css
/* AFTER — same visual outcome, animates only transform. Compositor-only. */
.card--smooth {
  position: absolute;
  top: 0;
  left: 0;
  width: 200px;
  transform-origin: top left;
  transition: transform 300ms cubic-bezier(0.2, 0, 0, 1);
  will-change: transform; /* narrow hint, applied only while this state is active */
}
.card--smooth.is-open {
  transform: translate(40px, 40px) scale(1.6); /* 320/200 = 1.6 */
}
```

Note the trade in the second version: `scale()` distorts anything inside the card that shouldn't stretch (text, icons), so it's not a drop-in replacement for every width animation — you'd more often reach for `scale` on a self-contained visual element (an avatar, a swatch, a whole modal surface) and reserve real width/height animation, if you truly need it, for cases where you can afford the layout cost or where the animated region is small. That tradeoff judgment — knowing when the "correct" answer has a cost the naive answer doesn't — is itself part of the craft this rung teaches.

`will-change` deserves the caution the L3/L9 spine gives it: it tells the browser "promote this element to its own layer in advance," which speeds up the animation but costs memory and, applied broadly or left on permanently, can make the *rest* of the page slower by fragmenting compositing unnecessarily. The idiomatic pattern is to add it just before the animation starts and remove it just after:

```js
const card = document.querySelector('.card');

function openCard() {
  card.style.willChange = 'transform';
  card.classList.add('is-open');
}

card.addEventListener('transitionend', () => {
  card.style.willChange = 'auto'; // release the layer promotion when done
});
```

In React with Motion, you rarely need `will-change` manually — Motion applies compositor-friendly transforms and manages layers for you — but for hand-authored CSS transitions and long-lived hover states, this pattern matters.

### Obligation 2: accessibility — `prefers-reduced-motion` is a real requirement, not a nice-to-have

`prefers-reduced-motion` is a media feature the operating system exposes based on a setting the user explicitly turned on — in macOS, Settings → Accessibility → Display → Reduce Motion; in Windows, Settings → Ease of Access → Display → Show animations; in iOS/Android, similar toggles. Users turn this on for real reasons: vestibular disorders where large-scale motion triggers dizziness or nausea, migraine and seizure sensitivity to certain motion patterns, ADHD or general distraction sensitivity, or simply personal preference and battery life on an older device. This isn't a hypothetical minority — accessibility surveys consistently find a meaningful fraction of users have this preference enabled, and for people with vestibular disorders specifically, an un-throttled parallax hero or a sweeping page transition isn't merely annoying, it's a barrier that can make the product literally unusable for them in that moment.

The query is trivial to write:

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

That blunt "kill everything" version is a legitimate baseline — it's what a lot of CSS resets ship — but the craft move at this rung is nuance, not a sledgehammer. "Reduced" motion doesn't mean "no feedback at all." A button that used to scale down on press and now does *nothing* on press feels broken, not accessible — the user loses the confirmation that their tap registered. The better pattern is: keep small, functional feedback (opacity changes, small scale changes under ~5%, color changes) and strip *large positional and transform-heavy* movement (sweeping slides, parallax, spinning, big scale/translate journeys, autoplaying carousels).

```css
:root {
  --motion-safe-translate: 24px;
  --motion-duration-standard: 240ms;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    --motion-safe-translate: 0px;      /* remove large positional travel */
    --motion-duration-standard: 1ms;    /* effectively instant, but not literally 0 */
  }
}

.modal-enter {
  opacity: 0;
  transform: translateY(var(--motion-safe-translate));
  transition: opacity var(--motion-duration-standard) ease-out,
              transform var(--motion-duration-standard) ease-out;
}
.modal-enter.is-visible {
  opacity: 1;
  transform: translateY(0);
}
```

With reduced motion active, the modal still fades in — the user still perceives that *something appeared* — it just doesn't travel 24px to get there. That's the responsible middle ground: the feedback survives, the vestibular trigger doesn't.

In JavaScript, read the same signal to branch animation logic rather than CSS values, which matters a lot once you're doing gesture-driven or JS-timed animation:

```js
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
mq.addEventListener('change', (e) => {
  // users can toggle this live in system settings — listen, don't just read once
});
```

With the Motion library, `useReducedMotion` is the idiomatic hook — verify the exact import against current Motion docs, but the shape is stable across the Framer-Motion-to-Motion rename:

```jsx
import { motion, useReducedMotion } from 'motion/react';

function Drawer({ isOpen, children }) {
  const shouldReduceMotion = useReducedMotion();

  return (
    <motion.div
      initial={false}
      animate={{
        y: isOpen ? 0 : '100%',
        opacity: isOpen ? 1 : 0,
      }}
      transition={
        shouldReduceMotion
          ? { duration: 0.15, ease: 'linear' }   // present, but minimal and non-spatial-heavy
          : { type: 'spring', stiffness: 400, damping: 40 }
      }
    >
      {children}
    </motion.div>
  );
}
```

Notice this still animates `y` in the reduced-motion branch — a 100%-of-height translate is arguably still "large" by the strict letter of the guideline, and a more careful version would cross-fade instead of translate at all when `shouldReduceMotion` is true. That's a deliberate example of the judgment call you'll make repeatedly: how large is too large for a given element and context. There's no universal number; treat "does this look like it could trigger vestibular discomfort at a glance" as your test, not a fixed pixel threshold.

### Obligation 3: purpose — the taste layer, made rigorous

The first two obligations are checkable — you can profile frame rate, you can test a media query. The third is the one that separates a good engineer from a design engineer, and it's a judgment call you have to defend, not a checkbox you tick. The question for every animation on the page is: **what does this motion transfer?**

"Transfer" is the precise word animations.dev and interfacecraft.dev both use, and it's worth sitting with. Motion isn't there to look nice in isolation — it's there to carry information from one frame to the next that a static swap of states would lose. A few concrete things motion can transfer:

- **Origin.** A dropdown that grows from the button that triggered it tells the user *where it came from* and, implicitly, how to make it go away (tap the same spot). A dropdown that just appears centered on screen has severed that connection.
- **Continuity.** When a list item is removed and the ones below it slide up smoothly rather than snapping into the gap, the user's mental model of "where did that thing go, and where is everything else now" stays intact.
- **Causality.** A button that presses down slightly on click closes the loop between the user's action and the system's registration of it — that's the same job a mechanical button's tactile click does.
- **State change.** A toggle animating between positions, rather than snapping, communicates that this is a continuum being flipped, not two unrelated icons being swapped.
- **Hierarchy / focus.** A modal's backdrop dimming while the modal itself scales up tells the eye exactly where attention should go next.

Motion that transfers none of these is decoration, and decoration has a real cost even when performant and accessible: it competes for attention, it adds a wait before the user can act (however small), and on a laptop or phone it burns battery for nothing. A parallax background that drifts as you scroll a settings page; a hero image that does a slow Ken-Burns zoom on every marketing page whether or not anyone asked for movement; a card that does a 400ms flourish on hover when the user is scanning a dense table quickly — these are all technically fine and often the first instinct of an engineer who just learned to build springs. The instinct to *add* motion because you now can is exactly the instinct this rung trains you to resist.

The audit test, stated plainly: for every animation on a page, ask "if I deleted this animation and just snapped the state change instantly, what would the user lose?" If the honest answer is "nothing they'd notice or miss," cut it. If the answer is "they'd lose track of where that item went" or "they wouldn't know their click registered" or "they'd feel the interface lurch," keep it — and now you have your one-sentence justification, which is exactly what the artifact for this lesson asks you to write down for every animation you keep.

## The workflow (copy this)

This is the repeatable audit-and-fix loop. Run it against any real UI — your own project or an open-source app you have running locally.

**1. Inventory every animation on the page.** Open the page, and for 5 minutes just interact with it slowly — hover everything, open every menu, scroll, resize, submit a form — and write down every single animated moment you trigger. Don't filter yet. A typical page has more than you think: hover states, focus rings, loading spinners, toast entrances/exits, modal open/close, dropdown open/close, page transitions, skeleton shimmer, tooltip fade, accordion expand, list reorder, scroll-triggered reveals, button press states.

**2. Profile the ones that look or feel janky first.** In DevTools → Performance, record a trigger of each suspect animation in isolation. Look at the frame chart for red/dropped frames and the Main track for recurring Layout/Paint blocks during the animation window. Note the offending CSS property for each.

**3. Fix performance: move to compositor-only properties.** For every janky animation, rewrite it to animate `transform`/`opacity` only. Re-profile. Confirm the frame chart is clean and the Layout/Paint blocks during the animation window are gone (some Layout/Paint is fine *before* the animation starts, from the initial state change — you're checking the animation's own frames).

**4. Add or audit the reduced-motion path.** For every animation that involves meaningful movement (translate distance greater than roughly a UI unit, scale changes, rotation, parallax, autoplay), add a `prefers-reduced-motion` branch that keeps functional feedback and removes large spatial travel. Test it by actually toggling the OS setting, not just reading the code — a media query that's never been triggered in a real browser is not verified.

**5. Run the purpose audit.** For every item in your inventory, write the one-sentence "what would be lost if this were instant" test. Sort into **kept** (with the reason) and **cut** (with the reason, or "replaced with an instant state change").

**6. Re-profile the whole page end to end**, not just the isolated pieces, to catch anything that only jank under compound load (multiple animations firing together — e.g. a toast appearing while a list is reordering).

**7. Write the audit up** — this is the artifact.

## Produce the artifact

Build a motion audit + fix of a real UI: a before/after with profiling evidence of held 60fps, a working reduced-motion path, and a documented list of animations kept vs cut and why.

Concretely, produce these four pieces. Use your own project if you have one with any animation surface at all (even a handful of hover states counts); otherwise pick something you can run locally with source access, so you can actually edit and re-profile it.

**A. The inventory + audit table.** A markdown table, one row per animation found in step 1:

```markdown
| Animation | What it transfers | Verdict | Why |
|---|---|---|---|
| Modal open (scale+fade from trigger) | Origin — shows where the modal "came from" | Kept | Without it, users lose the spatial link to what they clicked |
| Toast enter/exit (slide+fade, stacked) | Causality — confirms the action succeeded | Kept | Removing it makes success/failure silently swap in, easy to miss |
| List item delete (height collapse + fade) | Continuity — shows where the gap is filling from | Kept | Instant removal causes a visual jump that reads as a bug |
| Hero background slow zoom | None found | Cut | Purely decorative; no state, no feedback, costs battery on scroll-heavy page |
| Sidebar link hover (color sweep animation) | None beyond what a simple color transition gives | Cut, replaced | Simplified to a 120ms opacity/color transition; the elaborate sweep added nothing a plain hover state doesn't |
| Button press (scale 0.97) | Causality — tactile confirmation of click | Kept | Cheap, transform-only, and users rely on it for touch confirmation |
```

Aim for at least 8-10 real rows from your actual inventory, with a genuine mix of kept and cut — an audit where everything survives isn't an audit, it's a rubber stamp.

**B. Before/after code for at least two fixed animations**, showing the janky version and the compositor-friendly rewrite, structured like the `.card--jank` / `.card--smooth` pair above — real diffs from your actual codebase, not synthetic examples.

**C. Profiling evidence.** For each fixed animation, a screenshot (or exported DevTools trace) of the Performance panel before the fix (showing dropped frames / Layout-Paint blocks) and after (showing a clean frame chart). If your tooling doesn't let you export images easily, a written note of the concrete numbers is an acceptable substitute — but it must be numbers you actually read off the profiler, not estimated: "Before: 14 dropped frames over a 600ms open animation, ~40% of frames over the 16.7ms budget, driven by repeated Layout blocks from animating `width`. After: 0 dropped frames, all frames under 10ms, Layout/Paint absent from the animation window."

**D. The reduced-motion implementation**, working and testable: the CSS custom properties or `useReducedMotion` branches for at least the two or three animations in your kept list that involve real spatial travel, plus a one-line note per animation on what specifically was reduced (distance set to 0, duration shortened, parallax disabled) versus what was preserved (opacity feedback, color change, the fact that *something* still visibly happens).

This artifact is the direct substrate for L10: the "kept" animations and their tuned durations/easings become candidates for your motion tokens, and the discipline of writing down *why* each one earns its place is exactly the "motion language" document you formalize at the capstone.

## Pitfalls

**Treating `will-change` as a universal performance fix.** Slapping `will-change: transform` on every animated element "just in case" promotes each to its own compositor layer permanently, which increases GPU memory pressure and can *slow down* scrolling and compositing elsewhere on the page. Apply it narrowly, right before the animation, and remove it after — or let Motion manage layers for you rather than hand-rolling this everywhere.

**Reduced motion as an all-or-nothing kill switch.** Wrapping every animation in a blanket "if reduced motion, do nothing" strips out functional feedback along with decorative motion, and a button that no longer confirms your tap under reduced motion is a worse experience for exactly the users this setting is supposed to protect. Reduce the spatial travel; keep the feedback.

**Profiling only the isolated trigger, never the compound case.** An animation that's silky alone can still jank when it fires simultaneously with another (a toast appearing mid-scroll, a list reordering while a modal opens). Always re-profile the realistic, busy version of the page, not just each animation in a clean sandbox.

**Confusing "I like this animation" with "this animation earns its place."** The purpose audit fails the moment you skip the "what would be lost if this were instant" question because the animation is one you're proud of. The craft discipline here is holding your own work to the same bar you'd hold someone else's — cutting your own polished parallax hero is harder than cutting a stranger's, and it's the actual test of this rung.

**Fixing performance by removing motion instead of fixing the property.** If an animation is janky, the lazy fix is to delete it; the responsible fix is to diagnose *why* it's janky (usually a layout-triggering property) and rebuild it on `transform`/`opacity`. Deleting motion that transfers real meaning just because it was implemented sloppily throws away the meaning along with the sloppiness — fix the implementation first, and only cut it if the purpose audit independently says to.

**Testing `prefers-reduced-motion` by reading the code instead of toggling the OS setting.** A media query you've never actually triggered in a real browser with the real system preference flipped on is unverified. Toggle it (macOS: Accessibility → Display → Reduce Motion; Windows: Ease of Access → Display → Show animations off), reload, and interact with the real page.

**Chasing a hard 60fps number on hardware nobody in your audience owns.** Profile on the lowest-spec device you can reasonably expect a real user to have, not your development machine. A MacBook Pro will hold 60fps through animations that visibly stutter on a mid-range Android phone or an older laptop, and "it was smooth on my machine" is not evidence of anything.

## Terms used

**jank** — visible stutter caused by dropped frames when the browser can't finish a frame within its ~16ms budget, usually because an animation forces layout or paint every frame.

**compositor** — the final stage of the browser's rendering pipeline that stacks pre-painted layers, often on the GPU; animating `transform`/`opacity` stays here and avoids expensive layout/paint work.

**transform** / **opacity** — the two CSS properties that can be animated on the compositor without triggering layout or paint; the default-safe building blocks of performant motion.

**will-change** — a CSS hint telling the browser an element is about to animate so it can prepare a layer in advance; powerful but costly in memory, so applied narrowly and removed after the animation completes.

**prefers-reduced-motion** — a CSS/system media query signaling that a user has requested reduced movement, typically for motion-sickness, vestibular, or distraction reasons; honored by removing large spatial movement while usually keeping small functional feedback and state-change cues.

**frame budget** — the roughly 16.7ms window (at 60Hz) the browser has to produce each frame; exceeding it drops a frame and produces jank.

**Layout / Paint / Composite** — the stages of the browser rendering pipeline; animating properties that force Layout (width, top, margin) or Paint (box-shadow, background-color on large areas) every frame is the primary cause of animation-driven jank.

**motion that transfers** — the interfacecraft.dev/animations.dev framing that great motion carries real information (origin, continuity, causality, state change, hierarchy) between states, as opposed to decorative motion that carries nothing.

**purpose audit** — the practice of asking, for every animation, "what would be lost if this state change were instant," and cutting any animation whose honest answer is "nothing."

## Going deeper

- **animations.dev** (Emil Kowalski, Design Engineer at Linear, ex-Vercel) — Module 4, "Good vs Great Animations," is built almost entirely around this rung's material: transferring feeling, accessibility, and performance as the criteria that separate competent motion from craft. If you've been following the course sequentially, this is the module to revisit now. https://animations.dev
- **devouringdetails.com** — the "Responsive interfaces" principle covers performance and felt responsiveness in production React components with real, runnable code; useful as a second reference set for the compositor-friendly patterns in this lesson. https://devouringdetails.com
- **interfacecraft.dev** — the membership library's throughline on intentionality and taste-as-discipline is the philosophical backbone of the "purpose" obligation in this lesson — motion earning its place because it was chosen, not because it was possible. https://interfacecraft.dev
- **../../interaction-design/_index.md** — the theory companion to this entire guide. Its ladder covers the conceptual model of feedback, perceived performance, and restraint in far more depth than this lesson re-teaches; if the "why" behind purposeful motion and cutting decoration wants more grounding, that guide's restraint and perceived-performance rungs are the right next stop. This lesson stayed on the maker's side: profiling, compositor properties, and the reduced-motion implementation.
- **../../web-performance/_index.md** — for the rendering-pipeline and frame-budget mechanics underneath the profiling work in this lesson, in more depth than a motion-focused guide can give them.
- **../../accessibility/_index.md** — for the broader accessibility practice `prefers-reduced-motion` sits inside; this lesson covered the motion-specific slice.

Next: **[L10 — A Motion System & a Craft Practice](./L10-motion-system-and-craft-practice.md)**, where the animations you kept here — with their tuned durations, easings, and now-justified existence — become the first entries in a documented motion token system.
