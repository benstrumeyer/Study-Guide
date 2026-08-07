# GSAP — Professional Web Animation: The Complete Mini-Course

GSAP (GreenSock Animation Platform) is the industry-standard JavaScript animation library. It is fast, precise, and framework-agnostic: it animates CSS transforms, plain CSS properties, SVG attributes, and arbitrary numeric fields on plain JS objects through one unified engine, and it ships a plugin ecosystem covering scroll-driven motion, layout-state transitions, path following, and drag interactions. By the end of this lesson you will be able to: write and reason about tweens and timelines; choose easing with intention; choreograph large groups of elements; wire animation to scroll position and make that wiring survive resize, breakpoints, and SPA navigation; animate without fighting the browser's rendering pipeline; respect `prefers-reduced-motion` correctly; wield the Flip/MotionPath/Draggable plugin layer; and architect a maintainable, team-scale motion system.

The ten levels build on each other in a straight line: tween → feel (easing) → sequence (timelines) → scale (stagger/keyframes) → scroll-binding → resilience → performance → accessibility → the specialist plugin layer → architecture. Nothing here is optional trivia — each level's concepts are load-bearing for the next.

**Always verify specifics** — plugin availability, tier requirements (free vs. paid Club GSAP), and exact API details — against the current GSAP documentation at gsap.com/docs, since these evolve across releases.

## How to use this lesson

Read it top to bottom once for the full arc, then use it as a reference during voice Q&A — ask "explain stagger's `amount` vs `each` again" or "walk me through the FLIP technique" and dig into any level. The Glossary at the end is a fast lookup for any term you hear and forget.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Write `gsap.to`/`from`/`fromTo` against any target and understand GSAP's unified property model |
| 2 | Beginner | Choose ease families and modifiers with intention instead of defaulting to linear |
| 3 | Novice | Build sequences with `gsap.timeline()`, the position parameter, labels, and playback controls |
| 4 | Novice | Stagger many targets and pack multi-step motion into one tween via keyframes |
| 5 | Intermediate | Bind animation to the scrollbar with ScrollTrigger: trigger/start/end, toggleActions vs scrub, pinning |
| 6 | Intermediate | Make ScrollTrigger systems survive breakpoints, resize, and SPA route changes |
| 7 | Advanced | Animate with the compositor, not against it; profile and fix jank |
| 8 | Advanced | Build a reduced-motion branch that respects `prefers-reduced-motion` without going silent |
| 9 | Expert | Use Flip, MotionPathPlugin, and Draggable — the specialist plugin layer |
| 10 | Master | Architect a tokenized, factory-based, lifecycle-safe motion system for a team |

---

## Level 1 — Your First Tween and How GSAP Sees Properties

**Capability:** Call `gsap.to()`, `gsap.from()`, and `gsap.fromTo()` against a selector string, DOM element, or array of targets, understand the `vars` object, and explain why GSAP's property model is not CSS-only.

**Cluster:** `gsap.to` / `gsap.from` / `gsap.fromTo`; targets (selector strings, DOM elements, arrays, NodeLists); the `vars` object; `duration` and `delay`; the unified property model spanning CSS, transforms, SVG attributes, and plain JS object properties.

### Teaching

A tween is an instruction, not a hand-drawn frame sequence: tell GSAP *who* to animate (the target), *what* to change (properties), *how long* it takes (duration), and *how it feels* (ease). GSAP renders every frame in between via a shared `requestAnimationFrame` loop. You never write `requestAnimationFrame` yourself and never manually interpolate.

The three tween factories share a signature but differ in which end of the journey you describe:

- **`gsap.to(target, vars)`** — the common case. GSAP reads the target's *current* state at tween-start and interpolates toward the values you declare.
- **`gsap.from(target, vars)`** — you declare the *starting* values; GSAP treats the element's current (already-final) state as the destination. This is the classic "enter from off-screen" pattern — the element is already at its resting CSS position, and `from` makes it arrive there.
- **`gsap.fromTo(target, fromVars, toVars)`** — both ends are declared explicitly. GSAP ignores whatever the live state is.

Why does `fromTo` exist if `from` can do the same thing? Because `gsap.from` reads *live* state at tween-start time, and live state can drift: if a prior tween already moved the element, or the function that creates the tween runs more than once, `gsap.from` silently animates toward whatever the element happens to be at right now — not toward the value you originally intended. `fromTo` removes that ambiguity: both endpoints are pinned in code and cannot drift. Prefer `fromTo` any time a tween may fire more than once or both endpoints matter to correctness.

Every tuning knob lives in the **`vars` object** (or `toVars` for `fromTo`). GSAP splits its keys into two categories: **properties to animate** (`x`, `opacity`, `rotation`, `scaleX`, anything numeric it recognizes on the target) and **special control keys** it does not interpolate — `duration` (seconds, default 0.5), `delay`, `ease`, `repeat`, `yoyo`, `stagger`, `onComplete`/`onStart`/`onUpdate`, `id`, `paused`.

The deepest concept in this level is the **unified property model**: GSAP does not write to stylesheets. For transforms (`x`, `y`, `rotation`, `rotationX/Y`, `skewX/Y`, `scaleX/Y`, `scale`) it manages its own transform cache so that animating `x` never clobbers an independently-set `rotation` — unlike hand-writing a single `transform` string, where every component must be re-specified together. Non-transform CSS (`opacity`, `backgroundColor`, `borderRadius`) goes through GSAP's bundled CSS plugin. SVG attributes (`cx`, `cy`, `r`, `strokeWidth`) are handled directly. And for **plain JavaScript objects** — not DOM elements at all — GSAP tweens numeric fields directly, which is what makes it usable for canvas state, audio parameters, or WebGL uniforms. The rule: if it's numeric and nameable, GSAP can tween it — this is what separates GSAP from CSS animations, which are fundamentally CSS-only.

**Targets** accept a CSS selector string, a direct DOM element reference (React ref `.current`, etc.), an array of elements/selectors (flattened), or a plain object. GSAP defaults positional values (`x`, `y`) to pixels; override with unit strings (`"50%"`, `"10vw"`).

### Prove it

Animate a card from off-screen to its resting position using `gsap.from`, then reproduce the identical motion with `gsap.to` (pre-setting the start state via `gsap.set`) and with `gsap.fromTo`. Explain out loud why `fromTo` exists — specifically, what breaks if `gsap.from` fires from a function called multiple times while a previous tween has already moved the target.

---

## Level 2 — Easing: The Feel of Motion

**Capability:** Choose an ease family and modifier (`in`/`out`/`inOut`) deliberately for a given intent — entrance, exit, attention — instead of defaulting to linear or leaving ease unset everywhere.

**Cluster:** Why linear motion looks robotic; standard ease families (`power`, `sine`, `expo`, `circ`, `back`, `elastic`, `bounce`); ease modifiers; configurable ease parameters; steps eases; the GSAP Ease Visualizer; matching ease intent to context.

### Teaching

An ease is a function mapping normalized time `t` (0→1) to normalized progress `p` (0→1, or briefly outside that range for overshoot eases). `linear` is `p = t` — constant velocity, no personality, the "robot door" that snaps open with no sense of weight. Named eases encode a *character*: `power2.out` decelerates like a car braking smoothly; `elastic.out` oscillates past the target like a rubber band; `bounce.out` thuds like a dropped ball approaching from one side without ever passing it. You never write these mapping functions — you name them — but understanding that `elastic`'s `p` briefly exceeds `1.0` explains why an elastic element visibly overshoots.

Every family comes in three **modifiers**, determined by *where the acceleration happens*:

- **`.in`** — slow start, accelerates toward the end (a car pulling away from a stoplight).
- **`.out`** — fast start, decelerates toward the end (a car braking to a stop). This is the natural default for most families because physical objects decelerate into rest.
- **`.inOut`** — slow-fast-slow, symmetrical, reads as deliberate.

**Standard families:**
- **Power (`power1`–`power4`)** — the workhorses; polynomial curves, higher number = more exaggerated. `power2` is closest to natural physical motion and the default choice for professional UI; `power1` is gentle/subtle; `power4` is dramatic/theatrical.
- **Sine** — smooth sinusoidal arc, no hard corners; ideal for seamless looping (breathing/pulsing) because start and end velocities match.
- **Expo** — extremely aggressive, near-zero movement then a slam into full speed (or reverse); dramatic, cinematic, easy to overuse.
- **Circ** — similar character to expo but based on a circular arc, slightly smoother at the extremes; a middle ground between `power4` and `expo`.
- **Back** — overshoots the target briefly then settles; overshoot amount is parametric (`back.out(1.7)` default, `back.out(3)` exaggerated). `back.out` signals arrival ("I'm here!") for modals/cards; `back.in` creates wind-up anticipation before something launches off-screen.
- **Elastic** — oscillates past the target multiple times before settling, tuned by `amplitude` and `period`: `elastic.out(1, 0.3)`. The most attention-commanding ease; reserve for isolated delight moments (a success checkmark), never for structural/navigation transitions.
- **Bounce** — like a ball hitting the floor; discrete diminishing impacts, never passes the target (unlike elastic). More literal, less elegant; good for playful/game UI.
- **Steps** — a quantized staircase, not a smooth curve at all: `steps(12)` jumps through 12 discrete states. Essential for sprite-sheet frame stepping.

**Configurable eases** — `back`, `elastic`, and others accept parameters in parentheses (`elastic.out(1, 0.3)`, `back.out(1.7)`); these are not arbitrary and should be tuned by eye, not by guessing.

**The GSAP Ease Visualizer** (gsap.com/ease-visualizer) is a core workflow tool, not a nice-to-have: pick a family, drag the sliders, watch a live preview, copy the generated string. The correct habit is: need a new ease → open visualizer → tune → copy → paste — not five rounds of edit-and-refresh guessing, especially for non-linear parameters like elastic's amplitude/period which interact non-linearly.

**Matching intent to ease** (a practical cheat sheet): entrance → `power2.out`/`power3.out` (energy on arrival); exit → `power2.in` (accelerates away, doesn't linger); modal appearing → `back.out(1.7)`; state change/toggle → `power2.inOut` (symmetrical, deliberate); looping idle → `sine.inOut`; hero cinematic reveal → `expo.out`; playful delight → `elastic.out(1, 0.3)`; sprite animation → `steps(n)`; dragging/scrubbing → `linear` (let user input define motion).

A subtlety worth internalizing: setting `ease` on a `gsap.timeline({ defaults: {...} })` sets the *default* for tweens that don't specify their own — but if your entrances, exits, and attention-getters all share that one default, they will all feel identical. Set a sensible timeline default, then override per-tween where intent differs.

### Prove it

Take the same 800ms move from Level 1 and render it five times side by side, each with a different ease (linear, power2.in, power2.out, back.out(1.7), elastic.out(1,0.3)). Write one-sentence justifications for which ease belongs on an entrance, which on an exit, and which on a playful bounce interaction.

---

## Level 3 — Timelines: Sequencing and Playback Control

**Capability:** Build sequences with `gsap.timeline()`, place tweens using the position parameter (absolute times, `+=`/`-=` offsets, labels), use `defaults` inheritance, and drive the whole sequence with `play`/`pause`/`reverse`/`restart`/`seek`/`timeScale`; nest timelines for reuse.

**Cluster:** `gsap.timeline()`; chaining tweens; the position parameter; `defaults` inheritance; playback controls; nesting timelines.

### Teaching

Real interfaces orchestrate many things, not one. Wiring that with independent `gsap.to()` calls and manual `delay` arithmetic is a maintenance nightmare — change one duration and every downstream delay is wrong. A **timeline** fixes this: it's a container with its own internal playhead running from 0 to the timeline's total duration, and every tween added to it is placed at an offset on that internal clock. Crucially, **a timeline is itself an animation object** — it has `play()`, `pause()`, `seek()`, `timeScale` — so once built, you control an entire multi-element sequence with one method call, the same way you'd control a single tween. This scales cleanly from two tweens to two hundred.

Once a tween lives inside a timeline, it delegates playback to the parent: you call `timeline.play()`, not `tween.play()`. If a tween isn't animating, check the parent timeline's state, not the tween's.

**The position parameter is the single most important concept in this lesson.** Every timeline method (`to`, `from`, `fromTo`, `add`) accepts an optional last argument specifying *where on the timeline's clock* to place the tween:

| Form | Example | Meaning |
|---|---|---|
| Absolute number | `1.5` | Exactly 1.5s from timeline start |
| Relative `+=` | `"+=0.5"` | 0.5s after the end of the previously-added tween |
| Relative `-=` | `"-=0.2"` | 0.2s before the previous tween ends (overlap) |
| Label | `"intro"` | At the position of that label |
| Label + offset | `"intro+=0.3"` | 0.3s after the "intro" label |

Omitting the position parameter defaults to `">"` (sequential — start right after the previous tween ends). Real motion design almost always wants deliberate overlap and staggered timing rather than pure sequence, and the position parameter is how you get it without ever touching `delay`.

**`defaults`** on `gsap.timeline({ defaults: {...} })` are inherited by every child tween unless overridden per-tween — the timeline's version of a shared CSS custom property, letting you change duration/ease for the whole sequence in one place.

**Playback controls**: `play()`, `pause()`, `reverse()` (plays backward *from the current playhead position*, not from the end — so reversing near t=0 does almost nothing visible), `restart()` (jump to 0, play forward), `seek(time|label)` (jump instantly, no play), `timeScale(n)` (speed multiplier — invaluable for slow-motion debugging), `progress(0–1)` (get/set normalized position — the foundation of scroll-scrubbed animation in Level 5).

**Labels** are named markers used both as position anchors for later tweens (`"intro+=0.3"`) and as seek targets (`tl.seek("outro")`). They're more stable than relative offsets as a sequence grows — a relative `-=` is always calculated from whatever tween was most recently *added*, which can drift as you insert more tweens; a label's absolute position doesn't.

**Nesting**: because a timeline is itself an animation object, `.add(childTimeline, position)` places one timeline inside another, playing as a single unit. This is the key to composable, reusable animation modules — build a "card reveal" timeline as a standalone factory function, `.add()` it wherever needed, at any nesting depth. Note: a nested child's own `paused: true` state is still respected inside a parent — never set `paused: true` on a timeline you intend to nest, reserve that flag for top-level, manually-controlled timelines.

### Prove it

Build a multi-step intro sequence (logo, headline, CTA button) as a single timeline using the position parameter and labels, then wire play/pause/reverse buttons to that one timeline object and confirm the whole sequence responds as a unit.

---

## Level 4 — Stagger and Keyframes: Many Targets, Multi-Step Motion

**Capability:** Stagger a group with both a simple number and an advanced config object (distinguishing `amount` from `each`, using `from`, `grid`, `axis`, stagger `ease`), and express multi-step motion inside one tween via keyframes (array and percent forms), combining both without a tangle of separate tweens.

**Cluster:** Stagger basics and advanced config; animating arrays/NodeLists in one tween; keyframes (array and object/percent form); combining stagger with keyframes.

### Teaching

A tween against a multi-element target (array or matching selector) is **one Tween instance** internally, not a hidden loop — one object in the playhead stack, one thing to `.kill()`. **Stagger** is a property on that tween's vars telling GSAP how to offset each target's individual start time within the tween's own duration.

**Three levels of stagger control:**

1. **Plain number** — `stagger: 0.1` — each element starts 0.1s after the previous, in DOM order. Total duration grows by `(count - 1) * 0.1`.
2. **Config object**, where the distinction between **`amount`** and **`each`** is the single most important idea: `each` is a fixed gap between consecutive starts (total wave time scales with item count — 20 items × 0.1s each = 1.9s spread); `amount` is a fixed total time budget divided across all elements (add more items and each gap shrinks, but the wave always finishes in the same wall-clock time). Use `each` when the *gap feeling* should stay constant; use `amount` when the *wave duration* should stay constant — important for responsive layouts where item count varies.
3. **Grid-aware stagger** — adding `grid` (either `"auto"`, inferred from bounding boxes, or explicit `[rows, cols]`) tells GSAP to measure spatial distance from each element to the `from` origin and use that distance — not DOM order — to compute the offset. This produces the "ripple from center" effect. `axis` controls whether that distance is radial (`null`, circular ripple), horizontal-only (`"x"`, vertical stripe sweep), or vertical-only (`"y"`, horizontal stripe sweep). `from` sets the origin: `"start"` (DOM order, default), `"end"` (reversed), `"center"` (radiates outward), `"edges"` (radiates inward from corners), `"random"`, or a specific index.

**Keyframes** solve a different problem: a single tween normally moves target(s) straight from A to B. Keyframes let one tween pass through multiple waypoints. Two equivalent syntaxes:

- **Array form** — `keyframes: [{ y: -30, duration: 0.25 }, { y: 0, duration: 0.4, ease: "bounce.out" }]` — each step starts where the last left off; steps can carry individual `duration`/`ease`.
- **Percent/object form** — keys are percentages of total duration (`"0%"`, `"60%"`, `"100%"`), mirroring CSS `@keyframes` syntax — useful when porting existing CSS animations or thinking in "it should peak at 60%" terms.

**Composing stagger + keyframes**: the keyframe path applies to each element individually; the stagger offset determines when each element's individual multi-step journey *begins*. A critical pitfall-avoidance rule here: when using keyframes with per-step eases, set the **outer tween's `ease: "none"`** (linear). The outer ease controls how progress is distributed across the whole tween; if it's non-linear *and* the keyframe steps have their own eases, the two compound unpredictably. Linear outer + per-step eases = clean, predictable motion.

Practical notes: `gsap.utils.distribute()` is the underlying mechanism the stagger config object uses, callable directly for custom non-grid layouts. `repeat`/`yoyo` on a stagger tween gives each element its own phase-offset infinite loop (useful for idle/loading states). For very large collections, animate only `transform`/`opacity` (compositor-friendly — see Level 7) since the scheduling cost of one tween is low but per-frame style application to hundreds of DOM nodes is not free.

### Prove it

Animate a grid of items in with a grid-aware stagger radiating from the center, where each item follows a multi-step keyframe path (e.g., scale up, translate, then settle) rather than a straight A-to-B move.

---

## Level 5 — ScrollTrigger: Tying Motion to the Scrollbar

**Capability:** Register ScrollTrigger, configure `trigger`/`start`/`end` with the full string syntax, distinguish `toggleActions` from `scrub`, use `markers` for debugging, pin an element, and wire `onEnter`/`onLeave`/`onEnterBack`/`onLeaveBack`.

**Cluster:** `gsap.registerPlugin`; `trigger`/`start`/`end` string syntax; `toggleActions` vs `scrub`; `markers`; `pin`; play-on-enter vs scrubbed animation; callbacks; basic `refresh` on resize.

### Teaching

ScrollTrigger is a **plugin** — shipped separately from core GSAP and inert until registered: `gsap.registerPlugin(ScrollTrigger)`. Skip this and the `scrollTrigger` key is silently ignored — the tween just plays immediately on load as if there were no scroll connection at all, with no error. Registration is idempotent.

Every ScrollTrigger describes a scroll-distance range using three properties. **`trigger`** is the DOM element (or selector) that anchors the calculation. **`start`**/**`end`** are two-word strings of the form `"[trigger-edge] [viewport-edge]"` — e.g. `"top center"` means "the top edge of the trigger element meets the center of the viewport." Valid edge keywords: `top`, `center`, `bottom`; pixel offsets (`"+=300"`) and percentages are also valid. Think of it as two rulers sliding past each other — the page and the viewport — and `start`/`end` are the tick marks where the animation region opens and closes.

Two mutually exclusive playback modes answer different questions:

- **`toggleActions`** answers "did the reader reach this section?" — a tripwire. It's a four-slot string, `"onEnter onLeave onEnterBack onLeaveBack"`, each slot one of `play`/`pause`/`resume`/`reset`/`restart`/`complete`/`reverse`/`none`. Default is `"play none none none"` (play once on enter, do nothing else). A common pattern: `"play none none reverse"` plays forward on enter and reverses when scrolling back past start.
- **`scrub`** answers "how far through this section is the reader?" — it ties the animation's playhead *directly* to scroll position within the region. `scrub: true` snaps 1:1; `scrub: 0.5` (or any number) adds that many seconds of lag so the playhead "catches up" to scroll for a smoother, more cinematic feel. When `scrub` is active, `toggleActions` is ignored entirely — the two are mutually exclusive; pick one.

**`pin: true`** freezes the trigger element (or `pin: ".other-element"`) in the viewport while the scroll region is active; ScrollTrigger auto-inserts compensating padding so downstream content doesn't jump. This is how "sticky feature sections" are built — content scrolls past a pinned panel, or a scrubbed timeline plays out while the section holds still.

**`markers: true`** draws labeled, colored lines on the page during development showing exactly where start/end land — for both the scroller (viewport) and the trigger (document). This turns hours of "why does it fire too early" debugging into a five-second visual check. **Remove markers before shipping** — leaving them in is a classic, embarrassing shipped bug.

**Callbacks** fire at the same four moments as toggleActions: `onEnter`, `onLeave`, `onEnterBack`, `onLeaveBack`, plus a continuous `onUpdate(self)` where `self.progress` is a 0–1 value — useful for driving non-GSAP side effects like a progress bar or analytics event.

**`ScrollTrigger.refresh()`** recalculates all cached positions; called automatically (debounced) on window resize, and you should call it explicitly after any DOM change ScrollTrigger doesn't know about (images loading, accordions opening). The full resilience story is Level 6.

A performance note that plants a seed for Level 7: scrubbing calls `gsap.set()` on every scroll event, so if the scrubbed properties are layout-triggering (`left`, `top`, `width`) you get continuous reflow; animate `x`/`y`/`scaleX`/`scaleY`/`opacity` instead.

### Prove it

Build a section that pins while a timeline scrubs to scroll position, with markers on during development. Correctly identify the start/end strings needed relative to viewport and element edges, then remove markers before calling it done.

---

## Level 6 — Responsive, Resilient ScrollTrigger Systems

**Capability:** Use `gsap.matchMedia` to scope animations to breakpoints, know when/how to call `ScrollTrigger.refresh`, understand `invalidateOnRefresh`, implement `ScrollTrigger.batch` for reveals at scale, wire `containerAnimation` for horizontal scroll, and clean up via `revert` in SPAs.

**Cluster:** `gsap.matchMedia`; `ScrollTrigger.refresh` and layout-shift invalidation; `invalidateOnRefresh`; coordinating multiple ScrollTriggers; `ScrollTrigger.batch`; `containerAnimation`; cleanup with `revert`.

### Teaching

A ScrollTrigger measures the DOM **once**, synchronously, at initialization — element positions, document height, viewport size — and caches those pixel offsets. This is deliberate: `getBoundingClientRect()` on every scroll tick would be far too expensive. But it means any subsequent layout change — resize, font swap, late-loading image, class toggle — makes the cached model drift from reality, like a surveyor who measured a field and refuses to re-measure after someone plows new furrows overnight. Three disciplines keep this honest: **scope** (which animations exist at which breakpoints), **refresh** (know when measurements go stale and recompute), and **cleanup** (kill what you no longer need).

**`ScrollTrigger.refresh()`** re-runs measurements for every active ScrollTrigger. GSAP calls it automatically (debounced) on window resize, so you rarely call it for resize yourself — but you must call it explicitly after layout changes resize doesn't cover: `document.fonts.ready.then(() => ScrollTrigger.refresh())`, or `window.addEventListener("load", () => ScrollTrigger.refresh())` for late images.

**`invalidateOnRefresh: true`** on a tween tells GSAP to re-read that tween's starting/computed values whenever `refresh()` runs. Without it, function-based values (`x: () => -(track.scrollWidth - window.innerWidth)`) get computed once at init and the *result* is cached — refresh recalculates positions but reuses the stale computed number, so the animation slides too far or not far enough after a resize. This matters most for tweens whose values depend on viewport-relative math.

**`gsap.matchMedia()`** is the idiomatic breakpoint system — it wraps `window.matchMedia` but adds the crucial behavior that animations declared inside a condition callback are wrapped in a `gsap.context()`. When the media query stops matching, GSAP automatically calls `context.revert()`, undoing every tween and killing every ScrollTrigger created inside. You never manually check `window.innerWidth` mid-tween or hand-kill specific ScrollTriggers — you declare what exists at each breakpoint and the system maintains the boundary:

```js
const mm = gsap.matchMedia();
mm.add("(min-width: 1024px)", () => {
  // desktop-only ScrollTriggers/tweens — auto-reverted below 1024px
});
```

**`ScrollTrigger.batch()`** solves the "entrance reveal at scale" problem: one ScrollTrigger per card in a list of 80 means 80 position calculations and 80 scroll listeners — expensive and unnecessary. `batch()` groups elements that enter the viewport in the same scroll "moment" via a single intersection strategy and fires one callback with an array of matched elements, letting you run one staggered tween on the group. `batchMax` bounds how many elements land in a single callback.

**`containerAnimation`** links a ScrollTrigger's progress to *another* GSAP animation (typically a horizontal-scroll tween) rather than to page scroll — enabling nested scroll-driven effects inside a container that is itself being scrubbed.

**Cleanup in SPAs**: a ScrollTrigger created inside a component that unmounts without cleanup keeps firing against elements that may no longer exist — silent errors, wrong animations on the next page, memory pressure. **`gsap.context()`** is the lifecycle-safe scoping tool: create a context, do all your GSAP work inside its callback, store the context, and call `ctx.revert()` on unmount — it kills every tracked tween/ScrollTrigger and removes inline styles. Passing a scope element as the second argument scopes selector strings to that subtree, preventing a `.card` selector from accidentally matching a different component's cards.

### Prove it

Take the Level 5 pinned section and make it correct across breakpoints using `matchMedia`. Batch a long list of cards into staggered entrance reveals. Prove it survives resize and simulated route changes without leaking or mismeasuring.

---

## Level 7 — Performance: Animating With the Browser, Not Against It

**Capability:** Distinguish compositor-only properties from layout/paint-triggering ones, use `force3D` and `will-change` deliberately, use `gsap.ticker` and `quickTo`/`quickSetter` for high-frequency updates, and profile jank in DevTools.

**Cluster:** Why `transform`/`opacity` are cheap (compositor thread) and why `width`/`top`/`left`/`background-color` are expensive; layout thrash; `force3D`; sparing `will-change`; `gsap.ticker`; `quickSetter`/`quickTo`; batching reads/writes; DevTools Performance profiling.

### Teaching

Every rendered frame passes through up to five pipeline stages, in order: **JavaScript** (your code runs) → **Style** (computed styles recalculated) → **Layout/reflow** (browser recalculates every box's position and size) → **Paint** (pixels rasterized into layer bitmaps) → **Composite** (layers assembled and pushed to screen). Skipping later stages is always faster. `transform` and `opacity` skip layout *and* paint entirely, touching only composite — handled by a dedicated **compositor thread** separate from the main thread, so these updates never block the main thread even under JS load. Every other geometric/visual property (`width`, `height`, `top`, `left`, `margin`, `padding`, `font-size`, `background-color`, `box-shadow`) forces layout and/or paint. Animating `left` versus `x`/`translateX` is not a style preference — it is a pipeline-depth choice: `left` forces layout 60 times a second; `x` never does.

**Layer promotion**: for the compositor to handle an element independently, it must be promoted to its own GPU texture. Browsers do this automatically when a `transform`/`opacity` animation starts. **`will-change: transform`** hints the browser to promote *early*, before the animation begins — but every promoted layer costs GPU memory, and blanket application (`will-change` on hundreds of elements, or globally in CSS) can make things slower than no promotion at all by exhausting GPU memory and inflating compositing overhead. Apply it surgically: add it in `onStart`, remove it in `onComplete`. GSAP's own **`force3D`** option (default `"auto"`) triggers this promotion automatically for transform tweens and demotes afterward to save memory.

**Layout thrash** is the anti-pattern of interleaving DOM reads and writes in a loop — reading `offsetWidth` forces a layout flush to guarantee accuracy, and if you then write a layout-changing style and read again next iteration, you force a full recalculation every iteration. Fix: batch all reads before all writes. GSAP handles this internally for properties it controls (read once, write per tick) — the discipline is on *your* surrounding code, especially inside `onUpdate`/`gsap.ticker` callbacks, where calling `getBoundingClientRect()`/`offsetWidth`/`scrollTop` after GSAP has already written transform values forces a mid-frame layout recalculation.

**`gsap.ticker`** is GSAP's single shared `requestAnimationFrame` loop — every tween, timeline, and ScrollTrigger rides it. Registering your own competing `requestAnimationFrame` loop for custom per-frame logic (canvas drawing, physics, pointer tracking) doubles rAF overhead and can desync by a frame relative to GSAP's own renders; instead use `gsap.ticker.add(fn)` so custom logic fires on the same heartbeat, in the right order.

**`quickSetter`/`quickTo`** solve the high-frequency-update problem: calling `gsap.to()` inside a `mousemove` handler allocates a full new tween object per event (200 events/sec = 200 allocations/sec = eventual GC pauses and dropped frames). `gsap.quickSetter(target, prop, unit)` returns an optimized setter that snaps a value instantly with no allocation — ideal for raw high-frequency values. `gsap.quickTo(target, prop, {duration, ease})` is the same idea but with smooth interpolation — each call updates the destination of one persistent internal tween rather than spawning a new one — the correct primitive for a smooth cursor follower.

**Profiling**: open DevTools Performance panel, record while interacting, watch the frame chart — bars exceeding the 16.7ms budget (60fps) are colored red/yellow. Click a frame to see its flame chart: a tall purple block is Layout, a tall green block is Paint; if these repeat every frame during your animation, you're triggering layout/paint in the loop. The Layers panel (More tools → Layers) shows which elements are promoted and how much GPU memory they consume — useful for catching `will-change` over-application. Always profile on the slowest target hardware (or with CPU throttling), not your dev machine.

### Prove it

Profile a janky scroll-driven animation, identify the expensive properties causing paint or layout, refactor onto `transform` and `opacity`, add a `quickTo`-driven pointer follower, and show a measurable before/after improvement in frame time using the browser Performance panel.

---

## Level 8 — Accessibility: Respecting prefers-reduced-motion

**Capability:** Read `prefers-reduced-motion` via both native `matchMedia` and `gsap.matchMedia`, design a reduced-motion variant that provides meaningful non-vestibular feedback, avoid vestibular triggers, respond to live OS-level preference changes, and manage focus/ARIA correctly.

**Cluster:** What `prefers-reduced-motion: reduce` actually requests; reading it in JS and via `gsap.matchMedia`; designing meaningful reduced-motion variants; specific vestibular triggers to avoid; responding to live changes; focus management and ARIA.

### Teaching

`prefers-reduced-motion` is a real consent signal tied to real physical harm: users with vestibular disorders can experience genuine disorientation, nausea, or migraines from motion that doesn't correspond to their body's actual physical movement — the inner ear's vestibular system cross-references visual motion against physical motion, and a mismatch (sitting still while the screen convincingly "moves") triggers symptoms. Estimates put vestibular dysfunction at roughly one in three adults at some point in their lives. Designers rarely see this in feedback because affected users simply leave rather than complain.

**The beginner mistake is treating this as a kill switch** — "disable all animation when the flag is set." That breaks the UI in a different way: buttons give no feedback, transitions have no continuity cue, the interface feels dead or broken. **The correct mental model: reduced motion is a different motion budget, not zero motion.** Design two experiences that achieve the same communication goals with a different instrument palette — like a film score using piano instead of full orchestra for a quiet scene, telling the same story.

**Specific triggers to eliminate** in the reduced branch: large spatial displacement (an element sliding 300px), spinning/rotation (especially continuous), zooming (scale changes that feel like rushing toward/away from the viewer), and parallax (one of the most common triggers — foreground/background moving at different rates relative to scroll). Fades, small transforms, color transitions, and instant layout changes are generally safe and should be *preserved*, not stripped — a fade on a modal entry orients the user to what appeared; removing it is disorienting.

**Reading the preference**: `window.matchMedia('(prefers-reduced-motion: reduce)').matches` — but critically, **the preference can change live** while the page is open (users toggle it in OS settings mid-session), and the `MediaQueryList` fires a `change` event. Checking only once at page load silently breaks for anyone who toggles later. `gsap.matchMedia()` is the preferred pattern precisely because it's a real live listener under the hood — when the OS setting changes, GSAP tears down the stale branch's tweens/ScrollTriggers and re-runs the callback fresh, at zero extra implementation cost:

```js
const mm = gsap.matchMedia();
mm.add(
  { reducedMotion: '(prefers-reduced-motion: reduce)', fullMotion: '(prefers-reduced-motion: no-preference)' },
  (context) => {
    const { reducedMotion, fullMotion } = context.conditions;
    if (fullMotion) { /* full palette */ }
    if (reducedMotion) { /* safe variant */ }
  }
);
```

**Replacement strategy table**: slide-in hero (translateX) → fade in (opacity); scroll-scrubbed parallax → no parallax, natural scroll flow; continuous spinning loader → static icon or opacity pulse; route zoom transition → instant show/hide or fast crossfade; staggered fly-in → staggered fade-in with the *same rhythm* (stagger timing preserved, spatial movement removed); scale-up modal → opacity fade, scale pinned at 1. **`scrub` is banned in the reduced branch** — any continuous scroll-coupled motion is exactly the uncoupled visual movement that triggers symptoms, regardless of how small the values are; replace with `toggleActions: "play none none none"` or drop the ScrollTrigger.

**Interactive feedback must survive** — hover states, button presses, focus indicators should still animate, just without spatial movement (a subtle opacity or color shift is safe and important for usability; a UI that goes completely still on interaction reads as broken).

**Focus/ARIA**: elements revealed by animation must remain focusable in correct order; a common GSAP-specific mistake is `autoAlpha` (GSAP's combined `opacity`+`visibility` shorthand) staying at 0 if a reveal tween gets interrupted mid-branch-switch — always explicitly animate to `autoAlpha: 1` in the reduced branch, and manage `element.focus()` in `onComplete` for anything that must receive keyboard focus, so users are never trapped in a hidden intermediate state.

### Prove it

Add a reduced-motion branch to the Level 6 system using `gsap.matchMedia` so users with the preference set receive an accessible, non-vestibular variant. Verify it updates live when the OS setting changes mid-session (test both via DevTools' Rendering panel emulation and the actual OS accessibility setting).

---

## Level 9 — The Plugin Ecosystem: Flip, MotionPath, Draggable

**Capability:** Use Flip to animate DOM state changes (record → mutate → `Flip.from`), animate along SVG/coordinate paths with MotionPathPlugin, build draggable interfaces with bounds/inertia/snapping via Draggable, and understand how plugins layer onto the core model without changing it.

**Cluster:** `Flip` and the FLIP technique (First, Last, Invert, Play); `MotionPathPlugin` (`align`, `autoRotate`); `Draggable` (`bounds`, inertia via `InertiaPlugin`, snapping); plugin registration and tree-shaking; awareness of paid Club-tier plugins.

### Teaching

Think of GSAP's core as a precision lathe — it interpolates numbers beautifully but doesn't natively solve layout-transition math, path-following math, or drag-physics math. Plugins are attachments that solve those specific hard problems without changing the underlying model: every plugin still outputs tweens, still sits on timelines, still obeys duration/easing. Everything from Levels 1–8 carries forward completely.

**Plugin registration** (`gsap.registerPlugin(Flip, MotionPathPlugin, Draggable)`) exists specifically to support **tree-shaking**: if plugins auto-registered on import, bundlers couldn't prove unused ones were safe to strip, bloating every build. Explicit registration — done once, at app startup, never inside a component — keeps bundles lean. **Licensing**: GSAP has a free tier and a paid Club GSAP tier; at time of writing Flip, MotionPathPlugin, and Draggable are free, while some others (MorphSVG, SplitText, the full InertiaPlugin) require Club membership — but the exact mapping changes, so verify current tier status at gsap.com before shipping.

**Flip** mechanizes the **FLIP technique** (First, Last, Invert, Play), a UI pattern for animating layout-state changes that the DOM defines, not GSAP: (1) **First** — record every element's current position/size via `Flip.getState(targets)` *before* any DOM change; (2) **Last** — make the DOM mutation (reorder, reparent, resize) — elements jump instantly to new positions; (3) **Invert** — offset each element back to its old visual position using a transform, so nothing appears to have moved yet; (4) **Play** — animate those transform offsets back to zero, so elements glide from old to new position. The browser only does one real layout pass (at the mutation step); the visible animation is entirely compositor-friendly transforms. `Flip.getState()` must be called *before* mutation — call it after and there's no delta to invert. `Flip.from(state, options)` runs steps 3–4 and **returns a real GSAP timeline** — fully composable, nestable, chainable. The `absolute: true` option temporarily makes elements `position: absolute` during the transition to prevent layout reflow mid-animation (but clips against any ancestor with `overflow: hidden`). `onEnter`/`onLeave` callbacks handle elements that entered or left the recorded set during mutation.

**MotionPathPlugin** animates a target along an SVG `<path>` or an explicit array of `{x, y}` points, sampling path length internally and computing (x, y) per tick — sparing you painful manual SVG length math. Key options inside the `motionPath` vars key: `path` (SVG path element/selector or point array); `align` (offsets the element so it visually tracks the path, accounting for its own size — `align: "#track"` is almost always correct); `autoRotate` (rotates the element to match the path's tangent — `true` for automatic, or a numeric degree offset if the asset's default facing doesn't match the tangent direction); `alignOrigin` (`[x, y]` fractions specifying which point of the element tracks the path — `[0.5, 0.5]` is center); `start`/`end` (0–1 fractions to animate only part of the path). Point arrays get a Catmull-Rom spline through them, tunable via `curviness` (0 = straight segments, higher = loopier). The path itself doesn't need to be visible — `display: none` SVG tracks are common.

**Draggable** wraps pointer/touch events and feeds position back through GSAP's own transform pipeline, so dragged elements never conflict with GSAP-driven transforms the way raw `element.style.left` manipulation would. `Draggable.create(target, options)` returns an array of instances. Key options: `type` (`"x"`, `"y"`, `"x,y"`, or `"rotation"`); `bounds` (selector, element, or explicit rect — constrains drag range); `inertia: true` (continues motion with momentum after release, decelerating to a stop — requires the separate, Club-tier **InertiaPlugin**; without it, `inertia: true` silently does nothing on CDN builds or throws in a bundler); `snap` (a function, or `{x, y}` functions, receiving the post-inertia resting value and returning a corrected/snapped value — this is where grid-snapping or magnetic docking lives); `edgeResistance` (rubber-band feel near bounds, higher = stiffer); lifecycle callbacks `onDragStart`/`onDrag`/`onDragEnd` where `this` is the Draggable instance (`this.x`, `this.y`, `this.deltaX/Y`). To move a Draggable element programmatically via GSAP, animate it then call `draggable.update()` to resync internal state. In SPAs, call `draggable.kill()` on teardown or listeners leak.

**Composition**: all three plugins produce or consume standard tweens/timelines, so you can add a `Flip.from()` timeline into a master timeline as a labeled section, scrub a MotionPath tween with ScrollTrigger, or have a Draggable's `onDragEnd` trigger a Flip transition — the same tween→timeline→ScrollTrigger stack from Levels 3–6, just with new inputs.

### Prove it

Build a layout that animates between two arrangements with `Flip` on a reorder trigger, sends an element along a curved `MotionPath`, and makes a panel `Draggable` with bounds and snap — all three wired into one coherent interaction (e.g., a shuffle button that Flips a card grid, then auto-launches a token flight; a sidebar the user can drag and snap independently).

---

## Level 10 — Architecting Large Animation Systems

**Capability:** Use `gsap.context` to scope and clean up all tweens/ScrollTriggers per component, define a shared motion language via tokens, write animation factories that return (not play) timelines, set `gsap.defaults`/`gsap.config` globally, coordinate many timelines/ScrollTriggers without conflict, and integrate lifecycle-safely into React/Vue/etc.

**Cluster:** `gsap.context` for scoping/cleanup/framework integration; reusable animation factories and shared motion tokens; `gsap.defaults`/`gsap.config`; coordinating many timelines/ScrollTriggers; integration patterns across component lifecycles; preventing double-init and leaks; documented maintainable motion layer.

### Teaching

At product scale, the failure mode is **drift**: every engineer picks their own duration numbers and eases by feel, animations start conflicting, ScrollTriggers leak across route changes, and the codebase fills with disposable one-off tweens nobody can audit — the hero, the modal, and the carousel end up feeling like three different products. The fix mirrors how a visual design system solves the analogous problem for colors and spacing: name your values, build components (here: factory functions) that consume those named values, and centralize teardown so nothing outlives what created it.

**`gsap.context(fn, scope)`** is the mechanism: it executes `fn` immediately, and while it runs, tracks every tween, timeline, and ScrollTrigger GSAP creates inside it (not by magic — those factories route through the same GSAP scheduler the context hooks into). It returns a context object with `.revert()` — killing every tracked animation and resetting targets to their pre-animation state — and `.add()`, for registering additional cleanup or animations after initial creation. The optional `scope` argument (an element or ref) lets selector strings inside the callback resolve relative to that subtree, preventing the classic bug where a `.card` selector matches the wrong component's cards on a page with multiple mounted instances. Mental model: every animation created inside a context gets a colored sticky note; `revert()` peels off every note of that color — tweens, timelines, ScrollTriggers, gone.

**`gsap.defaults({...})`** sets property defaults inherited by every tween created *after* the call (not retroactively — call it once at app entry, before any component renders, or some animations will inherit tokens and some won't). **`gsap.config({...})`** is distinct: engine-level flags (auto-sleep behavior, unit preferences) rather than animation properties.

**Why double-init breaks everything**: in frameworks with strict mode or HMR, setup functions can run twice against the same DOM. Without cleanup between runs you get doubled tweens, doubled ScrollTriggers, doubled listeners — and the resulting erratic timing is hard to debug because the symptom is far from the cause. The canonical fix is the context pattern: create context in setup, `context.revert()` in teardown, so if teardown runs before the next setup (as it does in every well-implemented lifecycle), there's no accumulation.

**Factories vs. direct calls**: a direct `gsap.from(...)` call is hard to reuse or coordinate. A **factory** — a pure function that takes DOM references and *returns a paused, configured timeline* rather than playing it — separates configuration from playback. This lets a page-transition coordinator `.play()`, `.pause()`, or `.reverse()` any factory's output without knowing its internals, and makes the animation testable in isolation.

A **motion system module** is the concrete shape this takes: a **tokens** file (the *only* place raw duration numbers/ease strings are written — `duration.fast/base/slow/crawl`, `ease.enter/exit/emphasize/smooth/snap`, stagger rhythms) that everything else imports from; a **defaults/init** module calling `gsap.registerPlugin` and `gsap.defaults`/`gsap.config` once at startup; a set of **factories** (pure functions returning paused timelines, consuming tokens); a **ScrollTrigger registry** — a `Map` from string IDs to instances, exposing `register`/`get`/`kill`/`killAll`, so page transitions can `killAll()` before tearing down a page without accidentally killing persistent UI (a sticky nav) that wasn't registered; and a lifecycle hook (React's `useEffect`/Vue's `onMounted`/Svelte's `onMount`) that wraps factory calls in `gsap.context`, stores the context, and calls `ctx.revert()` on unmount.

**The mount-revert-remount test** is the canonical correctness proof: render a component, verify the animation played, unmount (triggering revert), verify styles cleared and registry entries removed, remount, verify it works correctly a second time. This is the regression test for double-init and leaks, and should be extended to real router navigation (forward/back/forward again), not just a unit-test harness, since real navigation has different timing (outgoing unmounts while incoming mounts).

Common failure patterns worth internalizing: running a factory *outside* a context (its output is untracked and won't be reverted); holding a timeline reference across a `revert()` boundary and calling `.play()` on the now-dead timeline; forgetting to scope selectors (unscoped `.card` matches every instance on the page); calling `ScrollTrigger.refresh()` from inside a ScrollTrigger callback (causes a recursive refresh loop — push to next tick with `gsap.delayedCall(0, ...)` instead); and using `gsap.killTweensOf()` as a substitute for `context.revert()` — `killTweensOf` kills tweens on a target but doesn't reset inline styles or kill ScrollTriggers; it's a targeted-interruption tool, not a lifecycle tool.

### Prove it

Design a small animation system module — ease/duration tokens, two or three reusable timeline factories, `gsap.context`-scoped mount/cleanup for a component, and a light registry coordinating active ScrollTriggers — then prove it mounts, reverts, and re-mounts cleanly across simulated navigation without leaking instances or mismeasuring scroll positions.

---

## Glossary

**autoAlpha** — Shorthand controlling `opacity` and CSS `visibility` together; at `0` it also sets `visibility: hidden` (removing the element from the accessibility tree and pointer events); rising above `0` restores `visibility: visible`.

**autoRotate** — MotionPathPlugin option rotating an element to face its direction of travel along the path; `true` aligns to the tangent, or pass a numeric degree offset.

**autoSleep** — A `gsap.ticker` setting: how many frames of inactivity before the ticker pauses itself to save CPU.

**back (ease)** — Overshoots the target briefly before settling; overshoot amount is parametric (`back.out(1.7)`).

**bounce (ease)** — Simulates a ball bouncing to a stop; approaches from one side, never passes the target.

**callbackScope** — Sets the `this` context for callbacks (`onStart`, `onUpdate`, etc.) within a tween/timeline.

**circ (ease)** — Circular-arc-based, similar character to expo but smoother at extremes.

**compositor (thread)** — The GPU-adjacent browser thread that assembles pre-painted layers and pushes them to screen; `transform`/`opacity` changes on a promoted layer never touch the main thread.

**containerAnimation** — ScrollTrigger option linking progress to another GSAP animation (e.g., a horizontal-scroll tween) instead of page scroll.

**defaults inheritance** — Shared vars set once via `timeline.defaults({})`, inherited by every child tween unless overridden.

**delay** — Seconds a tween waits before starting; local to that tween (inside a timeline, prefer the position parameter instead).

**Draggable** — Plugin making elements draggable via pointer/touch, with bounds, inertia (via InertiaPlugin), and snapping.

**duration** — Seconds a tween takes for one forward pass; default 0.5.

**ease** — Controls the tween's rate-of-change curve; named families (power, sine, expo, circ, back, elastic, bounce, steps) each with `.in`/`.out`/`.inOut` modifiers.

**FLIP technique** — First, Last, Invert, Play: capture element position/size before a layout change, then animate only the difference via transforms, converting an expensive layout animation into a cheap compositor one.

**Flip (plugin)** — Mechanizes FLIP: `Flip.getState()` snapshots, `Flip.from()` computes and plays the inverse animation, returning a real timeline.

**force3D** — Controls whether GSAP promotes an element to a compositor layer via `translateZ(0)`; `"auto"` (default) promotes during animation and demotes after.

**from / gsap.from** — Tween factory: vars define the start state; the target's current computed state becomes the destination.

**fromTo / gsap.fromTo** — Tween factory requiring explicit start and end vars; ignores live state entirely; most deterministic of the three factories.

**GSAP Club plugins** — Premium plugins requiring a paid membership (varies over time — verify current list at gsap.com); ScrollTrigger, Flip, MotionPathPlugin, Draggable are free at time of writing.

**gsap.context** — Scopes all tweens/timelines/ScrollTriggers created inside a callback to one object; `.revert()` kills them all and resets targets. Essential for component lifecycle cleanup.

**gsap.defaults** — Sets vars-object defaults inherited by every tween created after the call, project-wide.

**gsap.matchMedia** — Runs different animation setups per CSS media query, auto-reverting each context when the query stops matching; used for both responsive breakpoints and `prefers-reduced-motion`.

**gsap.registerPlugin** — Required one-time call registering a plugin (ScrollTrigger, Flip, etc.) before use; supports bundler tree-shaking.

**gsap.set** — Instant (zero-duration) property application; internally a `duration: 0` tween.

**gsap.ticker** — GSAP's single shared `requestAnimationFrame` loop; all tweens/timelines/ScrollTriggers ride it; custom per-frame logic should use `gsap.ticker.add()` rather than a competing rAF.

**gsap.to** — Tween factory animating from the target's current state to the declared vars.

**gsap.utils** — Namespace of animation-independent helpers: `clamp`, `mapRange`, `pipe`, `random`, `shuffle`, `snap`, `toArray`, `distribute`, `selector`, and more.

**immediateRender** — Controls whether `from`/`fromTo` applies starting values immediately on creation vs. waiting until the tween begins.

**inertia** — Physics-based momentum continuing after a Draggable release, via the separate InertiaPlugin (Club-tier).

**invalidateOnRefresh** — ScrollTrigger option forcing GSAP to re-read a tween's starting/computed values whenever `refresh()` runs; essential for function-based, viewport-relative values.

**keyframes** — Array or percent-object vars property describing multiple sequential states inside one tween.

**label** — Named marker at a specific timeline position; used as both a position anchor and a seek target.

**layout thrash** — Interleaving DOM reads and writes in a loop, forcing repeated layout recalculation; fixed by batching all reads before all writes.

**markers** — ScrollTrigger debug option drawing labeled start/end lines on the page; remove before shipping.

**motion tokens** — Named constants (duration, ease, stagger rhythm) that centralize a product's motion vocabulary.

**MotionPathPlugin** — Animates a target along an SVG path or point array, handling length sampling and tangent-based rotation.

**overwrite** — Controls how conflicting tweens on the same target resolve; `"auto"` (default) kills only overlapping properties, `true` kills all, `false` lets them coexist.

**pin** — ScrollTrigger option freezing the trigger element in the viewport for the scroll region's duration, with auto-inserted compensating space.

**position parameter** — The optional last argument to timeline methods (`to`/`from`/`fromTo`/`add`) specifying where the tween is placed: absolute seconds, `+=`/`-=` relative offsets, a label, or label+offset.

**power (ease)** — Polynomial ease family (`power1`–`power4`); `power2` is the natural-feeling workhorse.

**prefers-reduced-motion** — CSS media feature signaling the user's OS-level request for less motion; values `reduce` and `no-preference`. Not a kill switch — a request to avoid vestibular triggers while preserving meaningful feedback.

**progress** — Normalized 0–1 tween/timeline position; settable to jump to any point (e.g., `tl.progress(0.5)`).

**quickSetter** — Optimized function setting one property on one target without allocating a tween object; for instantaneous high-frequency updates.

**quickTo** — Like `quickSetter` but with duration/easing, smoothly catching up to new destination values on each call; for smooth cursor-following.

**repeat / repeatDelay / repeatRefresh / yoyo / yoyoEase** — Vars controlling repetition count, inter-repeat pause, re-reading dynamic values each repeat, alternating direction, and a distinct backward-pass ease.

**revert** — `.revert()` on a `gsap.context` or `gsap.matchMedia` instance; kills tracked animations and resets inline styles.

**ScrollTrigger** — The flagship scroll-driven plugin; links tweens/timelines to scroll position with pinning, scrubbing, and batch capabilities.

**ScrollTrigger.batch** — Groups elements entering the viewport together, firing one callback per batch instead of per element; performance-correct approach for long reveal lists.

**scrub** — Ties a ScrollTrigger's playhead directly to scroll progress; `true` is 1:1, a number adds that many seconds of catch-up lag.

**stagger** — Time offset between targets in a multi-target tween; plain number, or a config object with `amount`/`each`/`from`/`grid`/`axis`/`ease`.

**start / end** — ScrollTrigger strings of form `"[trigger-edge] [viewport-edge]"` defining the scroll region's boundaries.

**target** — What a tween animates: selector string, DOM element, array/NodeList, or plain JS object.

**timeline** — A GSAP container sequencing tweens (and nested timelines) on one shared playhead; itself a fully controllable animation object.

**toggleActions** — Four-slot string defining discrete actions at `onEnter`/`onLeave`/`onEnterBack`/`onLeaveBack`.

**transform (shorthand)** — GSAP's named aliases (`x`, `y`, `rotation`, `scaleX`, etc.) for individual CSS transform components, managed independently so they don't clobber each other.

**tween** — The atomic GSAP animation unit: interpolates one or more properties on one or more targets over a duration.

**vars object** — The configuration object passed to any tween factory; contains both properties to animate and special control keys (`duration`, `ease`, `stagger`, callbacks, etc.).

**vestibular motion** — Large-scale spatial/rotational/zoom motion capable of triggering dizziness, nausea, or migraines in users with vestibular sensitivity; the specific category `prefers-reduced-motion` exists to let users opt out of.

**will-change** — CSS hint promoting an element to its own compositor layer in advance of animation; costly if applied broadly or left on indefinitely — use transiently.

---

*Verify plugin availability, Club-tier licensing, and exact API signatures against the current GreenSock documentation at gsap.com/docs — these evolve across releases.*
