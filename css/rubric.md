# CSS — Rubric

Ten levels, one per lesson in [the ladder](./concepts.md). Each level says what you can
actually **do** — not what you can recite. The "stuck" line is the honest signal that you have
the vocabulary of the next level but not the reflexes.

Related: [concepts](./concepts.md) · [reference](./documentation.md) ·
[tools](./tools.md) · [debug](./debug.md) · [high-level lesson](./high-level-lesson.md)

---

## Level 1 — Box model & flexbox
Lesson: [L01-box-model-flexbox.md](./lessons/L01-box-model-flexbox.md)

**You can:**
- Predict an element's rendered size under `content-box` vs `border-box`, and explain why
  `*, *::before, *::after { box-sizing: border-box }` is the first line of most base stylesheets.
- Predict where vertical margins collapse (adjacent block siblings) and where they never do
  (flex and grid children).
- Build a one-dimensional layout by naming the main axis and the cross axis first, then picking
  `flex-direction`, `justify-content`, and `align-items` deliberately — including knowing that
  `space-between` puts no space at the edges and `space-evenly` does.
- Score a selector as `(inline, IDs, classes/attributes/pseudo-classes, elements)` and say which
  of two competing rules wins, and why source order only breaks an exact tie.
- Open DevTools → Styles, read the struck-through losing declarations, and fix a conflict by
  lowering specificity instead of adding `!important`.

**Stuck between 1 and 2:** you reach for `!important` or an extra ID when a rule "won't apply,"
and you describe CSS as unpredictable. Specificity is deterministic — if you can't compute the
score by hand, you're still at Level 1.

---

## Level 2 — Grid layout
Lesson: [L02-grid-layout.md](./lessons/L02-grid-layout.md)

**You can:**
- Define column and row tracks and explain `fr` as a share of *leftover* space after fixed
  tracks and `gap` are subtracted — which is why `fr` columns don't overflow from gap and `%`
  columns can.
- Write a `grid-template-areas` map, know that every row string must have the same token count
  and that named areas must form rectangles, and use `.` for an empty cell.
- Choose between named areas and raw line numbers (`grid-column: 1 / 3`), knowing areas are
  sugar over lines.
- Let auto-placement handle children that don't need explicit assignment, and control its
  direction with `grid-auto-flow`.
- Fix an overflowing track with `minmax(0, 1fr)` because `1fr` is really `minmax(auto, 1fr)`.
- Restructure a whole page layout by editing one template string instead of adding breakpoints.

**Stuck between 2 and 3:** you can build a grid but still hardcode `calc(100% - 300px)` or
absolute positioning to place one stubborn item, and your layouts are held together by
media-query overrides rather than by the track definition.

---

## Level 3 — Custom properties, `@layer`, and modern selectors
Lesson: [L03-custom-props-theming.md](./lessons/L03-custom-props-theming.md)

**You can:**
- Declare custom properties on `:root` and override a single token at a smaller scope so one
  component customizes one part of itself without forking the theme.
- Explain that custom properties cascade and inherit like any other property, and debug a
  `var()` chain in the Computed tab.
- Declare layer order once (`@layer base, theme;`) and state the rule that matters: a layered
  rule loses to a later layer regardless of specificity, and *unlayered* rules outrank every
  layer.
- Use `:has()` for parent-reacts-to-child styling instead of wiring an `onChange` that toggles a
  class, and pick between `:is()` (takes the highest argument's specificity) and `:where()`
  (always zero specificity) on purpose.
- Reach for logical properties (`margin-inline-start`, `padding-block-start`) so writing modes
  don't need a second ruleset.

**Stuck between 3 and 4:** you use custom properties as plain variables but your theming still
requires JavaScript to rewrite individual properties, and you can't say off-hand whether an
unlayered rule beats `@layer theme`.

---

## Level 4 — Container queries
Lesson: [L04-container-queries.md](./lessons/L04-container-queries.md)

**You can:**
- Declare a sizing context with `container-type: inline-size` (plus an optional
  `container-name`) and write `@container` rules that read that container instead of the
  viewport.
- Explain why `inline-size` is the near-universal choice and what `size` costs you (it triggers
  layout containment).
- Explain the containment side effect: a container can't be sized by its own children, which is
  the precondition for the browser answering "how wide am I?" before laying children out.
- State the directional rule — containers are queried only by descendants; a sibling or parent
  can't — and reason about nested containers resolving to the nearest matching named ancestor.
- Use container query units (`cqi`, `cqb`, `cqw`, `cqh`) for typography and spacing that scale
  with the slot rather than the window.
- Drop the same component into a sidebar and a main column and have both render correctly with
  no extra rules.

**Stuck between 4 and 5:** your "reusable" components still carry viewport breakpoints, so
moving one into a narrower slot breaks it and you patch it with a variant prop.

---

## Level 5 — FLIP list-reorder animation
Lesson: [L05-flip-list-animation.md](./lessons/L05-flip-list-animation.md)

**You can:**
- Name the two rendering paths — main thread (style, layout, paint) vs compositor thread
  (`transform`, `opacity`) — and say which properties route where.
- Execute all four FLIP steps in order: snapshot with `getBoundingClientRect()`, let the DOM
  update, apply an inverting `translate` with `transition: none`, then clear the transform on
  the next animation frame with a transition set.
- Explain why `useLayoutEffect` is the correct place for the measure-and-invert work — after
  commit, before paint — and why `requestAnimationFrame` is what separates Invert from Play.
- Explain why setting `transition: none` *synchronously* before the rAF matters, and what the
  double-animate glitch looks like when you forget.
- Use `will-change: transform` as a deliberate layer-promotion hint, and audit the cost in the
  Layers panel rather than spraying it everywhere.
- Record a Performance trace of the animation and recognize that orange Layout or green Paint
  records during the animation mean something escaped the compositor.

**Stuck between 5 and 6:** you animate position with `top`/`left` and call the result "smooth
enough," or you know the FLIP acronym but can't say which step needs `transition: none`.

---

## Level 6 — Modern color: oklch
Lesson: [L06-oklch-color-system.md](./lessons/L06-oklch-color-system.md)

**You can:**
- Read `oklch(L C H)` fluently — lightness, chroma, hue angle — and explain concretely why hsl's
  lightness label lies across hues (yellow at 50% reads near-white, blue at 50% reads dark)
  while oklch's does not.
- Generate a shade scale by varying lightness alone and trust that the steps look like steps.
- Use `color-mix(in oklch, …)` for tints, shades, hover and disabled states so midpoints stay
  midpoints instead of going grey or brown.
- Use relative color syntax (`oklch(from var(--base) calc(l + 0.15) c h)`) to derive a variant
  from a single brand token with no JavaScript.
- Use `display: subgrid` so a child re-uses its parent's tracks, letting sibling rows share
  column boundaries without hardcoded widths.
- Guard with `@supports (color: oklch(0 0 0))` and provide a fallback where support is a real
  constraint.

**Stuck between 6 and 7:** you can write `oklch()` but still hand-pick every shade in a design
tool, because you don't yet trust that the lightness axis is doing real work for you.

---

## Level 7 — View Transitions & scroll-driven animation
Lesson: [L07-view-transitions.md](./lessons/L07-view-transitions.md)

**You can:**
- Wrap any DOM-mutating callback in `document.startViewTransition(...)` and narrate the six
  steps the browser runs: capture old, invoke callback, capture new, create pseudo-elements,
  animate, tear down.
- Pair elements across two views with `view-transition-name` and explain that the name — not the
  DOM node identity — is what makes the morph happen.
- Distinguish the root group (the whole page as a flat image, carrying every unnamed element)
  from named groups that animate independently.
- Override the default crossfade by writing keyframes against `::view-transition-old(name)` /
  `::view-transition-new(name)` — changing motion entirely without changing the API call.
- Enforce the uniqueness constraint: two elements sharing a `view-transition-name` in one frame
  make the browser skip that group, so the name goes only on the active item.
- Build scroll progress from a passive `scroll` listener computing
  `scrollTop / (scrollHeight - clientHeight)`, and know the declarative scroll-timeline route
  exists as the zero-JS alternative.
- Feature-detect with `'startViewTransition' in document` and run the same callback
  synchronously as the fallback, so the app is identical minus the morph.

**Stuck between 7 and 8:** your transitions look right on your machine but you can't say which
thread they run on, or you gate features on browser sniffing rather than on capability.

---

## Level 8 — Rendering & jank prediction
Lesson: [L08-rendering-jank-lab.md](./lessons/L08-rendering-jank-lab.md)

**You can:**
- Explain the layout dirty bit: a geometry write dirties layout, and the next read of
  `offsetWidth` / `getBoundingClientRect` / `scrollTop` forces a synchronous flush — so an
  alternating read/write loop pays the layout cost N times.
- Refactor such a loop into all-reads-then-all-writes and demonstrate the difference with
  `performance.now()` across a clean `requestAnimationFrame` boundary.
- List what creates a stacking context (`opacity < 1`, any `transform`, `filter`,
  `position: fixed/sticky`, `will-change`, `isolation: isolate`) and explain why a
  `z-index: 9999` child can still sit below a sibling context.
- Use `isolation: isolate` to confine z-index without any visual side effect.
- Identify what creates a Block Formatting Context (`overflow` ≠ `visible`, `display: flow-root`,
  flex/grid, absolute/fixed positioning) and use it to contain floats or stop margin collapse.
- Trace a mispositioned absolute element to the nearest ancestor with non-`static` position.
- Split CSS properties into compositor-only (`transform`, `opacity`) vs paint-triggering
  (`box-shadow`, `background`, `color`, `filter`) and choose accordingly for animation.
- Reason about zero-runtime vs runtime CSS-in-JS as a cost model — no per-render JS work vs cost
  that scales with styled-component count — and measure it rather than assert it.

**Stuck between 8 and 9:** you can name `transform` and `opacity` as "the fast ones" but debug
jank by guessing and reverting, instead of recording a trace and reading Layout / Paint /
Scripting off the flame chart.

---

## Level 9 — The token pipeline
Lesson: [L09-token-pipeline.md](./lessons/L09-token-pipeline.md)

**You can:**
- Build the three-tier chain and state each tier's job: primitives hold the only literal values,
  semantic aliases name intent, component slots let one component reinterpret the brand locally.
- Enforce the constraint that makes the whole thing work — a component never references a
  primitive directly.
- Re-theme an entire UI by changing only the Tier 1 `:root` block, with the browser resolving
  the rest at computed-value time and zero JavaScript in the components.
- Apply a consistent `--<tier>-<category>-<variant>` naming pattern so a token's meaning is
  readable at a glance.
- Pair the pipeline with `@layer` so token defaults sit below component rules and overrides win
  without specificity escalation.
- Debug a broken re-theme by walking the `var()` chain in Styles and Computed to find exactly
  where the reference breaks.
- Confine `document.documentElement.style.setProperty(...)` to a theme bootstrap rather than
  scattering it through components.

**Stuck between 9 and 10:** you have custom properties in a `:root` block but no tier
discipline — components reach for raw palette values, so "swap the theme" still means editing
component styles.

---

## Level 10 — Multi-brand token distribution
Lesson: [L10-multi-brand-tokens.md](./lessons/L10-multi-brand-tokens.md)

**You can:**
- Treat one token source file as the truth for every brand and every platform, and explain
  Style Dictionary's two moving parts: *transforms* normalize a value for a target, *format*
  templates emit the file shape.
- Predict the shape difference across outputs — CSS custom properties on `:root` for the web, a
  plain JS object for React Native (no cascade) — while the token names and meanings stay
  identical.
- Run the build in CI so generated platform files are never hand-edited.
- Explain why multi-brand swapping is safe only because of the tier constraint, and name the
  exact failure: a component that references a primitive breaks on brand swap.
- Describe token governance concretely — one repo or package consumed as a versioned dependency,
  semantic-token changes reviewed as a diff, renames going through a deprecation cycle with a
  warning release before removal.
- Close the design↔engineering loop with a Figma-side token sync feeding the same JSON source.
- Verify brand permutations in isolation (a component workbench) before a full app deploy.
- Derive tints and shades at distribution time with `color-mix()` + `oklch` instead of
  pre-computing every swatch — the Level 6 skill paying off inside the Level 10 system.

**Stuck at 10:** you can generate multi-platform files but have no governance answer — nothing
stops a component from grabbing a primitive, and a token rename ships as a breaking change with
no deprecation window.
