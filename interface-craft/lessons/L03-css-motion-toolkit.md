# CSS as Your First Motion Tool

> Most great micro-animations are pure CSS — transforms, transitions, and keyframes on the GPU-friendly properties — and this rung makes you fluent in copy-usable CSS motion.

**Tier:** Novice · **Lesson handle:** css-motion-toolkit

## Intuition

Think about the last time an app felt expensive. Not "had a lot of animations" — expensive, like a well-made door that closes with a soft, controlled thud instead of a screen-door slap. There is a decent chance that feeling was built with almost nothing: a `transform`, an `opacity`, a duration, a curve. No animation library. No physics engine. Two CSS properties and some restraint.

This is the part of interface craft that gets skipped over because it looks too simple to be the "real" skill. Engineers reach for a library the moment they need motion, the way someone might reach for a power drill to hang a single picture frame. But the picture frame didn't need a drill — it needed a steady hand and the right nail. CSS transitions and keyframes are the nail. They are cheap, they ship with zero dependencies, they run without JavaScript ever waking up, and — this is the part people miss — they are *faster* than almost anything a library gives you, because the browser was built to run them well.

Here's the mental model to carry through this whole lesson: the browser doesn't paint your page once and call it done. It renders in stages, over and over, up to 60 times a second, and different CSS properties cost wildly different amounts of work at each stage. Animating `width` is like asking a construction crew to re-survey the lot, re-pour the foundation, and repaint the walls on every single frame. Animating `transform: translateX()` is like sliding a photograph across a table that's already been set — nothing underneath needs to change, you're just moving a layer that's already fully baked. Once you feel that difference in your hands, you stop accidentally writing janky CSS and start writing motion the compositor was built to run.

The other half of the intuition: `transition` and `@keyframes` are not two flavors of the same tool. They answer two completely different questions. `transition` answers "when this property changes because of something (hover, a class toggle, a JS-driven state change), how should it get from old value to new value?" `@keyframes` answers "please just run this timeline on your own, I don't need a trigger." A button's hover lift is a transition — it only happens *because* something changed. A loading spinner is a keyframe animation — it just runs, forever, with no state change driving it. Confusing the two is the single most common beginner mistake in CSS motion, and once you see the distinction it never confuses you again.

By the end of this lesson you will have four small, real, copy-usable pieces of CSS sitting in a file you own: a button, a card, a spinner, and an entrance animation. They will look unremarkable individually. Together, accumulated across this whole ladder, they become the first shelf of the motion library you formalize at L10.

## What's actually happening

### The rendering pipeline, in plain terms

When the browser needs to produce a frame, it walks through roughly these stages:

1. **Style** — figure out which CSS rules apply to which elements.
2. **Layout** — compute the geometry: where is everything, how big is everything. This is expensive because a single element's size or position can ripple out and change the position of everything around it.
3. **Paint** — rasterize the actual pixels: colors, shadows, text, borders, into layers.
4. **Composite** — take the already-painted layers and stack them on screen, positioning and blending them, ideally on the GPU.

```mermaid
flowchart TD
    A["Property changes<br/>(animation frame)"] --> B{"Is it transform<br/>or opacity?"}
    B -->|"No: width, top,<br/>margin, etc."| C["Layout<br/>(recompute geometry)"]
    C --> D["Paint<br/>(rasterize pixels)"]
    D --> E["Composite<br/>(stack layers, GPU)"]
    B -->|"Yes"| E
```

*transform and opacity skip straight to compositing; every other property pays for layout and paint on every single frame.*

Most CSS properties, when animated, force the browser back to step 2 or step 3 on every single frame. Animate `width`, `height`, `top`, `left`, `margin`, `padding` — any of these — and the browser has to redo layout every frame, because changing any of them can move other elements. That's the "re-survey the lot" cost. Do it 60 times a second on a busy page and you get **jank**: dropped frames, visible stutter, an animation that looks cheap even if the design behind it wasn't.

`transform` and `opacity` are different. A `transform` (translate, scale, rotate, skew) doesn't change an element's layout box at all — as far as layout is concerned, the element never moved. It only changes where the *already-painted* layer gets composited on screen. `opacity` is similar: it doesn't require repainting the element's insides, just blending an existing layer at a different alpha. Both can be handled entirely at the **compositor** stage, frequently on the GPU, without touching layout or paint at all. That's why "GPU-friendly" and "compositor-friendly" both point at the same short list: `transform` and `opacity`. Everything smooth you've ever felt in a well-built interface is very likely built almost entirely from those two properties.

This is not a minor implementation detail — it is the single rule that should shape almost every CSS animation you write:

> **Default to animating `transform` and `opacity`. Treat everything else as a last resort.**

Practically, that means: instead of animating `width` to grow a box, animate `transform: scale()`. Instead of animating `top`/`left` to move something, animate `transform: translate()`. Instead of animating `margin-top` to slide something into view, animate `transform: translateY()`. The visual result is often identical or better — and the frame budget is a fraction of the cost.

### transition vs @keyframes

**`transition`** is *reactive*. It says: "whenever one of these listed properties changes value — for any reason, a hover, a class toggle, a JS style change — animate smoothly between the old and new value, over this duration, using this easing." It requires something else to change the value; a transition by itself does nothing.

```css
.button {
  transform: scale(1);
  transition: transform 150ms cubic-bezier(0.2, 0, 0, 1);
}

.button:hover {
  transform: scale(1.03);
}
```

Nothing here runs on page load. The transition only fires because `:hover` changed the computed `transform`.

**`@keyframes`** is *self-running*. It says: "here is a full timeline of states, please play it, on your own, starting now (or on a loop)." It doesn't need a trigger beyond being attached via `animation`.

```css
@keyframes spin {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}

.spinner {
  animation: spin 800ms linear infinite;
}
```

The rule of thumb: if the motion is *caused by* a state change (hover, focus, an added/removed class, a data attribute flipping) — reach for `transition`. If the motion is a self-contained sequence that plays on its own timeline regardless of external state — reach for `@keyframes`. A loading spinner, a skeleton shimmer, a subtle idle pulse: keyframes. A button press, a card lift, a menu fading in when a class is toggled: transitions.

They compose, too — you'll often transition an element's resting `transform`/`opacity` while a *separate* keyframe animation runs on a child (like a spinner icon inside a button that's also transitioning its background on hover).

### will-change: a promise, not a decoration

`will-change` tells the browser, ahead of time, "this element's `transform` (or `opacity`, or whatever you name) is about to change — go ahead and promote it to its own compositor layer now, instead of discovering that mid-animation." Done right, it eliminates a small stutter at the *start* of an animation, because the browser doesn't have to scramble to create a new layer the instant the animation begins.

Done wrong, it's expensive in a different way: every layer the browser promotes consumes GPU memory, and if you sprinkle `will-change` across dozens of elements "just in case," you can tank scroll performance and battery life instead of helping anything. The rule:

- Apply `will-change` narrowly, only to the element that's about to animate, right before it animates (e.g., add the property on `:hover` or via a class toggled a beat before the transition starts).
- Remove it once the animation is done — either by removing the class/attribute, or, for CSS-only hover cases, by scoping `will-change` to the `:hover` state itself so it's automatically "off" at rest:

```css
.card {
  transition: transform 200ms cubic-bezier(0.2, 0, 0, 1), box-shadow 200ms ease-out;
}

.card:hover {
  will-change: transform;
  transform: translateY(-4px);
}
```

Here `will-change` only exists while the card is actually hovered — the browser isn't holding a promoted layer open on an element that's just sitting still. Never apply `will-change: transform` globally via `*` or to every card in a long list "for safety" — that's the anti-pattern that turns a helpful hint into a memory problem.

## The workflow (copy this)

This is the repeatable sequence for building any CSS micro-animation, from a button hover to a full entrance sequence. Run through it every time and you'll rarely write janky motion by accident.

**1. Name the trigger.** Is this motion caused by a state change (hover, focus-visible, `:active`, a toggled class, a data attribute) or does it need to run on its own on mount/loop? This single question tells you `transition` or `@keyframes` before you write a line of CSS.

**2. Pick only compositor-friendly properties.** List the visual change you want ("grows slightly," "slides up," "fades in," "spins") and translate each into `transform` and/or `opacity`. If you catch yourself reaching for `width`, `top`, `margin`, or `box-shadow` size, ask: can this be a `scale()`, a `translate()`, or an `opacity` fade instead? (Box-shadow color/opacity changes are cheap enough in practice for small elements — the real offenders are layout-affecting properties.)

**3. Choose a duration and easing on purpose** (this is the grammar you built in L2 — reuse it here). Entrances: quick, ease-out. Exits: a touch quicker, ease-in. In-place feedback (hover, press): short and snappy, often ease-out or a slight custom curve. Avoid `linear` for anything except a continuous, non-directional loop like a spinner.

**4. Write the resting state first, then the changed state.** CSS transitions animate *between* two known states, so define the base `transform`/`opacity` on the element, then override it on the trigger selector (`:hover`, `.is-open`, `[data-state="loading"]`, etc.).

**5. Scope `will-change` to the trigger, not the base state.** Add it inside the same block that changes the transform/opacity, so it's naturally "off" when nothing is animating.

**6. Test on the real GPU-cheap path.** Open devtools → Performance/Rendering tab → enable "Paint flashing" or record a timeline while triggering the animation. You want to see compositing, not layout thrash. If you see green "layout" bars firing every frame, you've animated something expensive.

**7. Add a `prefers-reduced-motion` fallback for anything with real movement.** (Covered fully at L9, but start the habit now — a one-line media query costs nothing.)

```css
@media (prefers-reduced-motion: reduce) {
  .card {
    transition-duration: 0.01ms !important;
  }
}
```

That's the whole loop. It's short on purpose — the craft here is discipline in a small space, not complexity.

## Produce the artifact

Build a **CSS-only micro-animation snippet set**: an animated button, a lifting card, a spinner, and an entrance animation. Every rule below is transform/opacity-only (with one deliberately-explained exception), copy-ready, and dependency-free. Save this as its own file (e.g. `motion-kit.css`) — it's the first shelf of the reusable library you formalize at L10.

### 1. Button — hover, press, and a loading state

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 18px;
  border: none;
  border-radius: 8px;
  background: #2563eb;
  color: white;
  font-weight: 600;
  cursor: pointer;
  transform: scale(1) translateY(0);
  transition:
    transform 150ms cubic-bezier(0.2, 0, 0, 1),
    box-shadow 150ms cubic-bezier(0.2, 0, 0, 1);
}

.btn:hover {
  will-change: transform;
  transform: scale(1.02) translateY(-1px);
  box-shadow: 0 4px 14px rgba(37, 99, 235, 0.35);
}

.btn:active {
  transform: scale(0.98) translateY(0);
  transition-duration: 80ms; /* presses should feel instant */
}

/* Loading state: swap in a spinner, fade the label */
.btn[data-loading="true"] .btn-label {
  opacity: 0;
  transition: opacity 100ms ease-out;
}

.btn[data-loading="true"] .btn-spinner {
  opacity: 1;
}

.btn-spinner {
  opacity: 0;
  transition: opacity 100ms ease-out;
}
```

Note the deliberate detail: the press (`:active`) uses a *shorter* duration than the hover. Presses need to feel like they registered the instant a finger lands — a 150ms ease on `:active` reads as laggy. This is a taste call, not a technicality, and it's the kind of thing that separates a snippet copied from a tutorial from one you actually tuned.

### 2. Card — lift on hover

```css
.card {
  border-radius: 12px;
  padding: 20px;
  background: white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  transition:
    transform 200ms cubic-bezier(0.2, 0, 0, 1),
    box-shadow 200ms cubic-bezier(0.2, 0, 0, 1);
}

.card:hover {
  will-change: transform;
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.12);
}
```

`box-shadow` here is technically a paint-stage cost, not a compositor-only one — but for a single card-sized element with no layout-affecting change, it's cheap enough in every modern browser to be a non-issue in practice. The lesson isn't "never touch anything but transform/opacity," it's "know the cost of what you're animating and spend that budget on purpose." If you were animating a shadow across hundreds of list items simultaneously, that calculus would change.

### 3. Spinner — a self-running keyframe loop

```css
@keyframes spin {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}

.spinner {
  width: 18px;
  height: 18px;
  border: 2px solid rgba(255, 255, 255, 0.35);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 700ms linear infinite;
}
```

This is the one legitimate everyday use of `linear` easing: a continuous, directionless rotation has no "start" or "end" to accelerate toward or decelerate from — it's a loop, not a journey. Linear is correct here precisely because nothing about a spinner should call attention to itself as having a beginning or an end.

### 4. Entrance — a staggerable fade + rise

```css
@keyframes enter {
  from {
    opacity: 0;
    transform: translateY(8px) scale(0.98);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.enter {
  animation: enter 320ms cubic-bezier(0.2, 0, 0, 1) both;
}

/* Stagger children by giving each a delay (inline style or nth-child) */
.enter-list > * {
  animation: enter 320ms cubic-bezier(0.2, 0, 0, 1) both;
}
.enter-list > *:nth-child(1) { animation-delay: 0ms;  }
.enter-list > *:nth-child(2) { animation-delay: 40ms; }
.enter-list > *:nth-child(3) { animation-delay: 80ms; }
```

`both` in the `animation` shorthand means the element holds the `from` state before the animation starts and the `to` state after it ends — without it, the element would flash back to its natural (fully visible, unmoved) state the instant the animation completes, which produces a visible pop. This is a real, easy-to-miss gotcha: always reach for `animation-fill-mode: both` (or the shorthand) on entrance animations.

### A minimal React wrapper (optional, still CSS-driven)

You don't need Motion to trigger a CSS entrance from React — a mount-driven class is enough:

```jsx
function EnterOnMount({ children }) {
  return <div className="enter">{children}</div>;
}
```

Because `.enter` is a self-running `@keyframes` animation, it fires the moment the element is mounted into the DOM — no `useEffect`, no state, no library. This is the exact ceiling of plain CSS in React: it's fantastic for *entrance* (mount) but it cannot animate an *exit* (unmount), because React removes the DOM node immediately and CSS has nothing left to animate. That gap — no way to animate something leaving — is the specific hole Motion's `AnimatePresence` exists to fill, and it's the reason L5 exists as a separate rung rather than "more CSS."

**Verify against current CSS/browser support notes** for any newer properties (e.g. `@starting-style`, which is beginning to offer CSS-only exit-like transitions in some browsers) before relying on them in production — this lesson deliberately sticks to the stable, universally-supported baseline.

## Pitfalls

**Animating layout properties by habit.** `top`/`left`/`margin`/`width`/`height` are the default most people reach for because they're the properties you already use to *position* things. Every time, ask: can this be a `translate()` or `scale()` instead? Nine times out of ten, yes.

**Forgetting `animation-fill-mode: both` on entrances.** Without it, the element snaps back to its natural state the instant the keyframe animation finishes, producing a visible flash right after the animation you worked to make smooth.

**Transitioning `all`.** `transition: all 200ms ease` is tempting because it's short to type, but it means *every* property change on that element animates — including ones you didn't intend, like a color change from a different rule, or a layout shift from a sibling. It also makes performance harder to reason about, since you've lost the ability to say "only these two cheap properties animate here." Name the properties explicitly.

**Using `linear` outside of true loops.** Linear motion reads as robotic for anything with a clear start and end (entrances, hovers, presses) because nothing in the physical world moves at constant velocity. Reserve it for continuous, non-directional loops like spinners.

**Sprinkling `will-change` everywhere "to be safe."** Each promoted layer costs GPU memory. Apply it narrowly, scoped to the moment right before the animation runs, and let it fall away when the element is at rest (as the `:hover`-scoped examples above do automatically).

**Expecting CSS to animate an unmount.** React removes the DOM node the instant state says it should be gone; CSS transitions and keyframes have nothing left to animate on an element that no longer exists. If you need something to visibly leave — not just appear — plain CSS is the wrong tool; that's what L5 (Motion) exists to solve.

**Not testing with devtools open.** It's easy to eyeball an animation on a fast dev machine and assume it's smooth. Record a Performance timeline while it plays; look for layout (purple) and paint (green) bars firing every frame instead of a clean composite-only trace.

**Ignoring `prefers-reduced-motion` from day one.** It costs one media query and a habit. Building it in now, even loosely, means you won't be retrofitting a dozen components later at L9.

## Terms used

**transform** — a CSS property (translate, scale, rotate, skew) that repositions or resizes an already-painted layer without touching layout, making it one of the two default-safe properties for smooth motion.

**opacity** — a CSS property that blends an existing layer at a different transparency without requiring a repaint of its contents; the other default-safe property.

**compositor** — the final stage of the browser's rendering pipeline, which stacks already-painted layers (often on the GPU); animating transform/opacity can be handled entirely here, skipping layout and paint.

**layout** — the rendering stage that computes every element's position and size; animating a property that affects layout (width, top, margin) forces this expensive recomputation on every frame.

**jank** — visible stutter from dropped frames, usually caused by an animation forcing layout or paint work the browser can't finish inside its ~16ms frame budget.

**transition** — the CSS mechanism that animates a property when its value changes due to some external cause (hover, a toggled class); reactive, not self-running.

**@keyframes** — the CSS mechanism for a self-running animation defined as a timeline of states, used for motion that plays on its own (a spinner, a pulse) without an external trigger.

**cubic-bezier()** — a CSS easing function defined by four numbers describing an acceleration curve; used inside `transition`/`animation` to shape how motion distributes its time.

**will-change** — a CSS hint that tells the browser an element is about to animate so it can pre-promote a compositor layer; effective when scoped narrowly and removed after use, costly when applied broadly.

**animation-fill-mode: both** — the setting that makes a keyframe animation hold its `from` state before starting and its `to` state after finishing, preventing a visible snap back to the element's natural state.

**prefers-reduced-motion** — a CSS/system media query signaling a user wants reduced movement; honored here by shortening or disabling transitions for users who opt in.

## Going deeper

This rung is deliberately narrow: it's the CSS module of the craft, and it maps directly onto **animations.dev**'s Module 2 (CSS Animations) — Emil Kowalski's course walks through this exact transform/opacity/compositor material with the production polish of someone animating Linear's UI for a living. If any of the "why does this feel snappy" moments in this lesson intrigued you, that module is the next-deepest version of the same argument.

**devouringdetails.com** is worth a slow pass once you have this rung under your hands, specifically its "ergonomic interactions" and "responsive interfaces" principles — its 23 downloadable React prototypes are a good place to see CSS-level polish (transform/opacity discipline) sitting underneath much more elaborate interactions than the four you built here.

**interfacecraft.dev** is the right place to keep feeding the taste practice you started at L1 — the "why does this feel right" layer that sits above every technical choice in this lesson.

For the conceptual half of this same territory — what a micro-interaction *is*, the anatomy of feedback and state, why restraint matters, perceived performance — see the sibling guide **interaction-design** (`../../interaction-design/_index.md`). That guide is the design-theory ladder; this one is its maker's companion. Read both, but don't expect this lesson to re-explain concepts that guide already covers — here the job was purely to make your hands fluent in the CSS itself.

Next on this ladder: **L4, Spring Physics & Natural Motion** (`./L04-spring-physics.md`), where duration-based CSS transitions meet their limit — anything that needs to feel *interruptible*, like a gesture-driven drawer, needs physics instead of a fixed timeline, and that's where `transition` and `@keyframes` hand off to a different kind of tool entirely.
