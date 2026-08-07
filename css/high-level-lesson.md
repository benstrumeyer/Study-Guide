# CSS — From Boxes to Multi-Brand Design Systems

CSS looks like "just presentation," but this course treats it as a real engineering discipline: a layout algebra (box model, flexbox, grid), a rendering pipeline with hard performance rules (compositor vs. main thread), a state-management system (custom properties, cascade layers), and — at the top — a token architecture that lets one JSON file reskin an entire product line. By Level 10 you'll be able to: reason about any layout with the box model, flexbox, and grid; debug specificity and cascade conflicts with confidence; build components that respond to their own container instead of the viewport; animate layout changes at 60fps using FLIP and the View Transitions API; build perceptually-correct color systems in OKLCH; diagnose and fix rendering jank; and architect a three-tier design-token pipeline that reskins a whole app with zero component-code changes.

**How to use this lesson.** Read it top to bottom once — each level builds on the vocabulary of the ones before it (specificity from L1 resurfaces in L3's `@layer`; the compositor-thread concept from L5 comes back load-bearing in L7 and L8; the token tiers from L9 are the whole point of L10). After that, use it as a spoken-Q&A reference: ask "explain X again," "quiz me on level N," or "why does Y happen" and work from what's taught here.

## The 10-Level Map

| Level | Topic | Capability |
|---|---|---|
| 1 | Box model & flexbox | Reason about element sizing and resolve cascade conflicts with specificity |
| 2 | Grid layout | Build 2D page layouts with named areas, tracks, and auto-placement |
| 3 | Custom properties, `@layer`, `:has()` | Build live-theming systems and control cascade priority explicitly |
| 4 | Container queries | Make components respond to their own container, not the viewport |
| 5 | FLIP animation | Animate layout changes as cheap compositor-only transforms |
| 6 | OKLCH color | Build perceptually-uniform color palettes and derive colors relatively |
| 7 | View Transitions API | Get browser-native cross-state morph animations for free |
| 8 | Rendering & jank | Diagnose and fix layout thrash, paint cost, and stacking-context bugs |
| 9 | Token pipeline | Structure design decisions into a primitive → semantic → component chain |
| 10 | Multi-brand token distribution | Run one token source through a build pipeline to reskin every platform |

---

## Level 1 — The Box Model & Flexbox

**Concepts in this level's cluster:** the box model (content/padding/border/margin), `box-sizing: border-box`, margin collapse, flexbox (main axis vs. cross axis, `flex-direction`, `justify-content`, `align-items`, `gap`, the `flex` shorthand), the cascade, specificity scoring, source order.

**Teaching.**

Every HTML element renders as a rectangle built from four concentric layers: **content**, **padding** (bubble wrap — still paints the element's background), **border** (the visible wall), and **margin** (the clearance outside the box — always transparent, never paints). The default sizing mode, `box-sizing: content-box`, sizes `width`/`height` to the content area alone, so padding and border stack on top and make the rendered element bigger than the number you typed. Switching to `box-sizing: border-box` (almost always done globally with `*, *::before, *::after { box-sizing: border-box }`) makes `width`/`height` include padding and border, so the content area shrinks to compensate — this is what nearly every real project and Tailwind assumes by default.

**Margin collapse** is the one genuinely surprising rule: adjacent *vertical* margins between block siblings don't add together, they merge into whichever is larger. A 24px bottom margin followed by a 16px top margin produces a 24px gap, not 40px. This only affects block boxes in normal flow — flex and grid children never collapse margins, which is one more reason those layout modes feel more predictable.

**Flexbox** turns a container's direct children into flex items laid out along one axis. `flex-direction` (default `row`) sets the **main axis**; `justify-content` distributes items along it (`space-between` puts the first item flush left, last flush right, and splits remaining space evenly between the rest; `space-evenly` additionally gives equal space at the edges). The **cross axis** is perpendicular; `align-items` controls alignment along it, defaulting to `stretch` (items grow to fill the container's cross size unless they have an explicit size). Flip `flex-direction` to `column` and the axes rotate — `justify-content` now controls top-to-bottom flow and `align-items` controls left-to-right. The `flex` shorthand (`flex-grow flex-shrink flex-basis`) is how items claim space; `flex: 1` is shorthand for "grow to share leftover space equally with siblings that also say `flex: 1`." Reach for flexbox specifically for one-dimensional layouts — toolbars, nav bars, centering a single element.

**The cascade** is the deterministic algorithm that resolves which of several conflicting rules wins, in strict priority order: (1) origin/importance — `!important` author rules beat normal ones, browser defaults lose to author styles; (2) **specificity**, a four-column score `(inline, IDs, classes/attributes/pseudo-classes, elements/pseudo-elements)` compared column-by-column left to right like a number, so a single ID `(0,1,0,0)` beats ten classes `(0,0,10,0)`; (3) **source order** — if specificity ties exactly, the last rule in the stylesheet wins. Concrete point values: element selectors (`p`) = 1, classes/attributes/pseudo-classes (`.text`, `[href]`, `:hover`) = 10, IDs (`#headline`) = 100, inline styles = 1000, and `!important` skips the scoring entirely as a separate override tier. The most common specificity bug is a class losing to a stray ID somewhere in the codebase; the fix is almost never `!important` — it's keeping specificity low everywhere and using structural tools like `@layer` (Level 3) to control priority instead of a specificity arms race.

**Prove it:** build the flexbox playground — a live flex container with controls for `flex-direction`, `justify-content`, `align-items`, and item count — plus a specificity inspector where five rules target the same element's `color` and you must correctly predict (and explain via score tuples) which one wins, including when an inline style is added.

---

## Level 2 — Grid Layout

**Concepts in this level's cluster:** tracks (`grid-template-columns/rows`), `fr` units vs. `%`, `repeat()`/`minmax()`, `grid-template-areas`, auto-placement, `gap`, line-number placement, the `minmax(0, 1fr)` overflow fix.

**Teaching.**

Where flexbox is one-dimensional, **CSS Grid** is two-dimensional: rows and columns defined together on a container, like a newspaper art director drawing a table once and then assigning each story to named cells. `grid-template-columns: 2fr 1fr 1fr` creates three column **tracks**, where `fr` (fractional unit) divides up *leftover* space after any fixed-size tracks are subtracted — this is the crucial difference from `%`, which is a share of the parent width *before* `gap` is subtracted. Because of that, `fr` columns never overflow due to gap, while `%` columns can. `auto` lets a track shrink to fit its content, and `repeat()` / `minmax()` build responsive tracks (e.g. `repeat(auto-fit, minmax(200px, 1fr))` for card grids with zero media queries).

**`grid-template-areas`** is the feature that makes Grid feel like a layout language rather than a coordinate system: the value is one quoted string per row, with each token naming a region. Repeating a name across adjacent cells makes an item span them (rectangles only — the browser rejects L-shapes). Children opt in with `grid-area: <name>`. Anything not explicitly placed falls to **auto-placement**, filling in left-to-right/top-to-bottom by default (or column-first with `grid-auto-flow: column`) — you only need explicit placement for the items that must break that default flow. `gap` (nee `grid-gap`) sets gutters between both rows and columns without margin hacks; split it with `row-gap`/`column-gap` if needed.

Beneath named areas sits the lower-level primitive: **line numbers**. Every grid line is numbered 1-based from the start (and -1 from the end); `grid-column: 1 / 3` spans from line 1 to line 3 (two tracks). Named areas are syntactic sugar over this line-number system. One overflow gotcha worth memorizing: a `1fr` column is actually shorthand for `minmax(auto, 1fr)`, so a wide child (a `<pre>` block, a big image) can force the track wider than intended. The fix is `minmax(0, 1fr)`, which allows the track to shrink below its content size — reach for this specifically whenever a grid track unexpectedly overflows its container.

The practical mental model: use Grid for page-level, two-dimensional layout, and combine it freely with Flexbox for the one-dimensional layout *inside* a grid cell (Grid for macro-structure, Flexbox for micro-arrangement).

**Prove it:** build a layout switcher with three presets (Magazine, Holy Grail, Dashboard) driven by editable `grid-template-columns`/`rows`/`gap` and a live `grid-template-areas` textarea that validates row lengths and flags malformed syntax, with a generated-CSS panel and a color-coded area legend that updates in real time.

---

## Level 3 — Custom Properties, `@layer`, and `:has()`

**Concepts in this level's cluster:** CSS custom properties (`--name`, `var()`, fallback values), scoped overrides, cascade layers (`@layer`), the modern selectors `:has()`, `:is()`, `:where()`, logical properties.

**Teaching.**

**Custom properties** are real, live, cascading, inheritable runtime variables — write `--brand: #06f` on some scope and read it anywhere inside that scope with `var(--brand)`, with an optional fallback (`var(--gap, 1rem)`) if the property is unset. Unlike a Sass variable, this isn't compiled away: it's resolved by the browser at computed-value time, which is exactly why it's readable and writable from JavaScript and why it's the mechanism behind live theming. Define a palette on `:root` and every element inherits it; redefine the same variable on a scoped selector (`.card { --color-accent: #f43f5e; }`) and only that subtree sees the new value — everything else keeps reading the root value. This single-token-override pattern is the building block of real design systems: a component customizes one part of itself (say, just its accent color) without forking the whole theme. Flipping a `data-theme` attribute and letting many components re-read their tokens via the cascade is how dark/light and multi-brand theming work without JavaScript touching a hundred individual style properties.

**`@layer`** solves a different problem: before layers existed, cascade order was origin → specificity → source order, which meant a single ID selector could out-rank a sea of well-organized class selectors regardless of intent. `@layer` inserts a new priority level *above* source order but *below* the origin distinction. You declare layer order once — `@layer base, theme;` — and everything in `@layer theme` beats everything in `@layer base`, *regardless of each rule's specificity*, and any **unlayered** rule automatically outranks every named layer. This is the fix for the "I need my override to always win" problem without a specificity arms race: put base component styles in a low layer, theme overrides in a higher layer, and the layer order — not selector cleverness — decides.

**`:has()`** is CSS's first true parent selector: `.card:has(input:checked)` matches a `.card` that *contains* a checked checkbox anywhere inside it, letting a parent react to descendant state with zero JavaScript — no `classList.toggle`, no effect cleanup to worry about across framework re-renders. `:is(a, b, c)` matches any of several selectors and takes the specificity of whichever argument is highest; `:where(a, b, c)` does the same matching but always contributes zero specificity, which makes it safe for writing low-priority defaults that anything can override without a fight.

**Logical properties** round out the level: `margin-inline-start` instead of `margin-left`, `padding-block-start` instead of `padding-top` — these automatically adapt to writing direction (RTL, vertical text) with no extra rules, because "inline" and "block" are direction-relative rather than physical-direction-relative.

**Prove it:** build three panels — a theme switcher (Light/Dark/Ocean) with a per-token override demo; a `:has()` demo where checking a checkbox inside a card restyles that card via pure CSS; and an `@layer` demo where three same-specificity rules in different layers (base, theme, unlayered) resolve deterministically, revealing that the unlayered rule wins even when it's not the most specific or the last in source order.

---

## Level 4 — Container Queries

**Concepts in this level's cluster:** `container-type: inline-size` vs. `size`, `container-name`, the `@container` at-rule, the `container` shorthand, container query units (`cqi`, `cqw`, `cqb`, `cqh`), implicit containment side effects.

**Teaching.**

Media queries respond to the **viewport** — "if the room is big, show a coat," regardless of where in the room a component actually sits. That breaks the moment you reuse a component in a different slot: a card sized correctly in the main column looks wrong dropped into a narrow sidebar, because both were governed by the same window-width rule. **Container queries** fix this at the root by letting an element ask about *its own* container's size instead: "if *I* have room, show a coat."

You declare a sizing context with `container-type: inline-size` (tracks width — the writing-direction "inline" axis — almost always what you want) or `container-type: size` (tracks both dimensions, but forces layout containment, which has real performance implications — avoid unless you specifically need block-axis queries too). `container-name` optionally names the context so `@container` rules can target it specifically; the `container` shorthand sets both (`container: card / inline-size;`). Inside a named container's descendants, `@container card (min-width: 340px) { ... }` reads exactly like `@media`, just scoped to the container's computed size rather than the window's.

Mechanically, the browser evaluates `@container` rules against the container's size *after* layout has determined it — which is why resizing the container by changing a grid column, a sidebar width, or anything else automatically re-triggers the right rules with zero JavaScript. This has an important prerequisite: declaring `container-type` on an element implicitly gives it layout, style, and inline-size **containment**, which prevents the container from being sized *by its own children* — the browser needs to know "how wide is this?" before it can lay out the children that would otherwise determine that width, so containment breaks the circular dependency.

Container queries only flow **downward**: a container's siblings or ancestors cannot query it, only its descendants can, but containers can nest — a container inside a container queries whichever *named* ancestor is nearest and matches. Percentage widths on children resolve against the *container*, not the viewport, inside a container query context, which is usually the behavior you actually want. For fluid typography and spacing that scale with the container rather than the viewport, use container query units: `1cqi` = 1% of the container's inline size (there's also `cqw`, `cqb`, `cqh`). Support is now broad (>95% globally per caniuse), but a PostCSS + ResizeObserver polyfill (`@oddbird/css-container-queries`) exists for environments that need to support older browsers — check caniuse before deciding you need it.

**Prove it:** build a single resizable `ProductCard` — drag a resize handle or click width presets — that restructures itself at two breakpoints scoped to its own container width (stacked thumbnail-on-top under ~340px; side-by-side row with a locked thumbnail size and visible description from 340px; an added rating row from 500px), with zero width-reading code in the component itself, proving the card would pick the right layout whether dropped into a 3-column grid or a single-column stack.

---

## Level 5 — FLIP List-Reorder Animation

**Concepts in this level's cluster:** main thread vs. compositor thread, the four FLIP steps (First, Last, Invert, Play), `getBoundingClientRect()`, `useLayoutEffect`, `requestAnimationFrame`, `will-change: transform` and its memory tradeoff.

**Teaching.**

Browsers render through two paths. The **main thread** parses style, computes layout (geometry), and paints pixels — this is triggered by changes to properties like `top`, `left`, `width`, `height`, `padding`. The **compositor thread** handles `transform` and `opacity` changes entirely on the GPU, without ever touching layout — this is fast and the target every performance-conscious animation should aim for. The problem: some visual changes are inherently layout changes (a list item moving to a new position when the list re-sorts), and animating that naively with `top`/`left` forces the browser to recompute layout on every single frame.

**FLIP** (First, Last, Invert, Play) is the technique that turns an expensive layout-change animation into a cheap compositor-only one, by exploiting a perceptual trick: instead of animating the *real* movement, you teleport the element instantly to its new position, then draw an inverted transform that makes it *look* like it never moved, then animate that fake offset back to zero.

1. **First** — before the DOM changes, capture every item's current position with `el.getBoundingClientRect()`.
2. **Last** — let the DOM update (the framework re-renders; items are now in their final positions) and read the *new* `getBoundingClientRect()` for each item.
3. **Invert** — apply `transform: translate(dx, dy)` (the delta between old and new position) with `transition: none`, so the item visually snaps back to where it used to be — the user perceives no change yet.
4. **Play** — on the next frame, set a transition on `transform` and clear the transform to `none`. Because only `transform` is animating, the whole thing runs on the compositor at 60fps.

`useLayoutEffect` is the correct hook for steps 2–3 because it fires synchronously after the DOM commits but *before* the browser paints — exactly the window where you need to read new positions and apply the invert transform before anything is shown to the user. `requestAnimationFrame` schedules the Play step for the very next frame, guaranteeing the browser has already "seen" (and would paint) the inverted position before the transition kicks in; skipping this ordering is what causes a double-animate glitch. Two edge cases matter in real implementations: items with `dx === 0 && dy === 0` (didn't move) get no animation applied at all, and items removed from the DOM must be pruned from any position-tracking map so stale references never fire.

`will-change: transform` tells the browser to promote an element to its own compositor layer *in advance*, avoiding the one-frame cost of creating that layer at animation start. The tradeoff is real: every promoted layer costs GPU memory (a texture), so apply it selectively to elements you know will animate frequently, not broadly across the page.

**Prove it:** implement `useFlip` for a 7-item reorderable list (Shuffle / Sort A→Z / Sort Z→A), verify with DevTools' Layers panel that toggling `will-change` changes the layer count, and confirm via the Performance panel that a shuffle produces only compositor ("Composite Layers") work — no "Layout" or "Paint" entries appearing mid-animation.

---

## Level 6 — Modern Color: OKLCH

**Concepts in this level's cluster:** `oklch(L C H)`, why it beats HSL for perceptual uniformity, `color-mix()` in a chosen color space, relative color syntax, CSS subgrid.

**Teaching.**

HSL's lightness channel *lies*: `hsl(60 70% 50%)` (yellow) looks almost white while `hsl(240 70% 50%)` (blue) at the identical "50% lightness" looks much darker — the numeric label doesn't track human perception. **`oklch(L C H)`** — lightness (0–100%, perceptually uniform), chroma (0 to roughly 0.37, colorfulness — 0 is gray), and hue (0–360°) — is calibrated against the OKLab perceptual model, so two colors with the same L really do look equally bright regardless of hue: `oklch(55% 0.18 60)` and `oklch(55% 0.18 240)` are genuinely equal-lightness to the eye. That property is exactly what you need to generate a palette systematically: hold hue and chroma, step lightness, and every shade in the resulting scale feels like a real, even lightness step — no yellow blowing out to near-white, no blue going muddy dark, the classic failure mode of HSL-based palette scripts. OKLCH also reaches colors outside the sRGB gamut on wide-gamut displays, which HSL cannot express at all.

**`color-mix()`** blends two colors in a specified color space: `color-mix(in oklch, oklch(55% 0.18 220), white 60%)` mixes toward white *through* OKLCH space rather than through the sRGB cube, so the midpoint actually looks like a midpoint instead of drifting grey or brown — this is the modern, spec-native way to generate hover/active/tint/shade variants without precomputing every step by hand.

**Relative color syntax** lets you derive a new color from an existing custom property by modifying just one channel: `oklch(from var(--base) calc(l + 0.15) c h)` takes `--base`, keeps its chroma and hue, and shifts only lightness by +0.15 — a live, declarative color derivation with no JavaScript, ideal for hover states or tints that must always track a single brand token.

**CSS subgrid**, while not strictly a color feature, rides along in this level: when a grid container defines named column tracks, a child using `display: subgrid` reuses those *same* tracks instead of creating its own — so sibling rows (say, a row of color swatches and a row of labels beneath them) snap to shared column boundaries without either row knowing the other's widths, giving you aligned multi-row layouts with zero fixed sizing.

Because OKLCH is newer, feature-detect with `@supports (color: oklch(0 0 0))` and provide an HSL fallback inside the corresponding `@supports not` block for pre-15.4 Safari or older Edge.

**Prove it:** build a hue/chroma palette generator with six named-hue presets, a 10-shade swatch scale built from `color-mix(in oklch, base, white/black N%)` with copy-to-clipboard CSS output, a subgrid toggle demonstrating shared column alignment between a swatch row and a label row, and a side-by-side OKLCH-vs-HSL comparison strip at "equal lightness" that makes HSL's blown-out yellows and muddy blues visible directly.

---

## Level 7 — View Transitions & Scroll-Driven Animation

**Concepts in this level's cluster:** `document.startViewTransition()`, the six-step transition lifecycle, `view-transition-name`, the `::view-transition-old/new()` pseudo-elements, the root transition group, scroll-driven animation (via scroll listener or the draft Scroll Timeline spec), progressive enhancement / feature detection.

**Teaching.**

The View Transitions API automates what FLIP (Level 5) used to require you to hand-build. The contract: name an element with `view-transition-name`, wrap any DOM-mutating change in `document.startViewTransition(callback)`, and the browser does the rest. Internally it runs six steps: (1) **capture old state** — screenshot every element with a `view-transition-name`, plus the whole page as an implicit root; (2) **invoke your callback**, wherever the framework re-renders or the route changes; (3) **capture new state** — same named elements, new geometry; (4) **create pseudo-elements** — each named element gets `::view-transition-old(name)` and `::view-transition-new(name)`, overlaid at the old position; (5) **animate** — by default the browser crossfades and interpolates position/size between the two snapshots using FLIP internally, though you can override this with your own CSS animation targeting those pseudo-elements; (6) **tear down** — pseudo-elements are removed and the real new DOM becomes visible.

Unnamed elements are folded into the **root** transition group (`::view-transition-old(root)` / `::view-transition-new(root)`), which crossfades as one flat image — this is why a single *named* element (say, a hero image) can morph independently while everything else on the page just fades. A critical constraint: `view-transition-name` must be unique across the whole document at the moment the transition fires — if two elements share a name simultaneously, the browser silently skips that group, which is why in practice you apply the name only to the *currently active* item rather than to every candidate element at once.

**Scroll-driven animation** ties animation progress to scroll position instead of time. The pragmatic, broadly-supported version is a passive scroll listener reading `scrollTop / (scrollHeight - clientHeight)` and writing that ratio into a CSS property (e.g., a progress bar's `width`) — this only triggers a style recalculation, not layout, so it stays cheap. The draft CSS Scroll Timeline spec would let you express the same thing declaratively in CSS with no JS listener at all, but it's not universally available yet, so the manual-listener version remains the practical default.

**Progressive enhancement** is built into the API's design: check `'startViewTransition' in document`; where it's absent, just run the same callback synchronously — the app behaves identically, it simply skips the morph. This means you should always author the DOM-mutation callback so it's safe to run with or without the wrapper.

**Prove it:** build a grid-to-detail article view where clicking a card triggers `startViewTransition`, a named hero band and title morph from grid position to detail position, a toggle switches between "Morph" (default FLIP-style crossfade) and "Slide" (custom keyframes on the root pseudo-elements) to show the same API producing different motion from CSS alone, and a scroll-progress bar in the detail view driven by a passive scroll listener.

---

## Level 8 — Rendering, Jank, and Performance

**Concepts in this level's cluster:** layout thrash and the forced-synchronous-layout flush, batching reads before writes, stacking contexts and their triggers, Block Formatting Contexts (BFCs), containing blocks for absolute positioning, CSS-in-JS cost models (zero-runtime vs. runtime), paint-only vs. compositor-only properties.

**Teaching.**

The rendering pipeline runs **style → layout → paint → composite**. Any style write that affects geometry (`width`, `height`, `padding`, `font-size`, etc.) marks the browser's internal layout **dirty bit**. Any subsequent JavaScript *read* of a layout-dependent property (`offsetWidth`, `offsetHeight`, `getBoundingClientRect()`, `scrollTop`, and others on the "forced-layout" list) forces the browser to synchronously flush all pending style and layout work *before* it can answer — because it can't know the right number without first finishing the geometry it was told to recompute. **Layout thrash** is what happens when a loop alternates reads and writes: read `offsetWidth` (forces a flush because a prior iteration's write dirtied layout), then write `style.width` (dirties layout again for the next iteration) — the same total layout cost gets paid N times instead of once. The fix is mechanical: batch every read first (`const widths = items.map(el => el.offsetWidth)`), then perform every write afterward — one recalculation total instead of N. Wrapping writes in `requestAnimationFrame` further guarantees they land at the start of the next frame rather than mid-script.

A **stacking context** is a self-contained layer on the z-axis: elements inside it stack relative to *each other*, never against elements outside it, so a child with `z-index: 9999` inside a context whose own `z-index` is `1` can never appear above a sibling context whose `z-index` is `2` — the child's huge number only competes within its own context. Common (and surprising) triggers include `opacity < 1`, any `transform`, `filter`, `position: fixed`/`sticky`, `will-change`, and `isolation: isolate` (which creates a stacking context with *no other* visual side effect — useful when you want to confine z-index without accidentally triggering a transform or opacity change too).

A **Block Formatting Context (BFC)** is the analogous concept for layout containment: floats stay contained inside it, margin collapse is prevented across its boundary, and the box won't overlap adjacent floats. Triggers include `overflow` other than `visible`, `display: flow-root`, `display: flex`/`grid`, and `position: absolute`/`fixed`. Related and easy to get bitten by: the **containing block** of an absolutely-positioned element is its nearest ancestor with `position` other than `static` (or the viewport if none exists) — an unnoticed `position: relative` anywhere up the ancestor chain silently changes where `top`/`left`/`right`/`bottom` resolve, which is the classic "why is my tooltip in the wrong spot" bug.

On the CSS-in-JS axis: **zero-runtime** systems (Tailwind, Linaria, vanilla-extract) resolve to static CSS classes at build time, so the render-time JS cost is just a class-string lookup; **runtime** systems (classic styled-components, Emotion) compute style strings and inject `<style>` tags or inline styles at render time, adding CPU and GC cost that scales with the number of styled components rendered. Runtime CSS-in-JS isn't inherently bad — it enables genuinely dynamic theming static CSS can't — but for large lists or high-frequency updates, zero-runtime wins on raw throughput; verify with the DevTools Performance panel's purple "Scripting" segments.

Finally, properties split cleanly into two performance tiers. **Paint-triggering** (CPU rasterization on every change, no layout involved): `box-shadow`, `border-radius` sometimes, `background`, `color`, `outline`, and `filter: blur()`/`drop-shadow()` (which also creates a stacking context). **Compositor-only** (never triggers layout or paint): `transform` and `opacity`. This is the same rule from Level 5 restated as policy: animate with `transform`/`opacity` exclusively for 60fps, and reserve `will-change: transform` for elements you know will animate, since each promoted layer costs GPU memory.

**Prove it:** run a live layout-thrash benchmark (40 DOM nodes; "Run thrashing" reads-then-writes per element vs. "Run fixed" batches all reads then all writes) and compare timings; toggle zero-runtime vs. runtime CSS-in-JS rendering and inspect the Performance panel's flame chart for the difference; and walk the stacking-context/BFC demo to correctly predict which triggers actually create a new context.

---

## Level 9 — The Token Pipeline

**Concepts in this level's cluster:** design tokens as named, versioned decisions, the three-tier hierarchy (primitive → semantic → component), token naming conventions, `@layer` for token precedence.

**Teaching.**

A **design token** is a design decision stored as data with a name, not a hard-coded literal scattered across stylesheets. The pipeline organizes tokens into a strict three-tier reference chain, each tier only referencing the one below it:

- **Tier 1 — Primitives.** Raw, context-free values: `--primitive-primary500: #6366f1`. This is the *only* tier where an actual hex code, pixel value, or font name is allowed to appear. No component ever touches a primitive directly.
- **Tier 2 — Semantic aliases.** Intent-named tokens that reference primitives: `--color-brand: var(--primitive-primary500)`. A component can now say "give me the brand color" without knowing (or caring) what that color actually is.
- **Tier 3 — Component slots.** Per-component aliases referencing semantic tokens: `--btn-bg: var(--color-brand)`. This extra indirection lets one component override its own interpretation — a "ghost button" variant can set `--btn-bg: transparent` locally — without touching the semantic layer that everything else still relies on.

The resolved chain — `button { background: var(--btn-bg); }` → `--btn-bg: var(--color-brand)` → `--color-brand: var(--primitive-primary500)` → `--primitive-primary500: #6366f1` — means re-theming requires changing only the Tier 1 `:root` block; the browser resolves the rest at paint time with zero JavaScript involvement in the themed components themselves. This is the direct payoff of Level 3's custom-property mechanics, now organized into an intentional hierarchy rather than ad hoc.

A consistent **naming convention** — `--<tier>-<category>-<variant>`, e.g. `--color-brand-subtle`, `--radius-control`, `--font-base` — prevents the "what does this token even mean?" confusion that makes unstructured custom properties brittle at scale; build tools like Style Dictionary (Level 10) formalize this pattern. `@layer` (Level 3) pairs naturally with the token pipeline: putting tokens in a low-priority `tokens` layer beneath a `components` layer means component-level overrides always win without needing extra specificity to fight the token defaults.

The hard rule that makes multi-brand theming (Level 10) actually safe: **a component must never reference a primitive token directly.** If it does, swapping the brand's primitive values won't reach that component, and the reskin silently breaks in exactly one place.

**Prove it:** build a brand switcher (Acme / Nova / Forge) with a live view into all three tiers simultaneously — Tier 1's raw `:root` block, Tier 2's semantic aliases shown as unresolved `var()` references, Tier 3's component slots — plus a live preview card whose button, badge, and input all update in lockstep when the brand primitive values change, with zero changes to any component's own code.

---

## Level 10 — Multi-Brand Token Distribution

**Concepts in this level's cluster:** Style Dictionary as a transform/format pipeline, multi-platform output (CSS custom properties, JS objects, Swift, Android XML), token governance in CI, the W3C Design Token Community Group format, deriving tints via `color-mix()` + `oklch`.

**Teaching.**

Level 9 established the three-tier hierarchy as a mental model within one CSS file. Level 10 is about running that same hierarchy through a real build pipeline so it can fan out to *every platform*, not just the web. **Style Dictionary** (Amazon, open source) is the standard tool for this: it reads a token source (JSON/YAML, increasingly the emerging **W3C Design Token Community Group format** with its `$value`/`$type`/`$description` schema — Style Dictionary v4 supports this natively, and using it keeps your token file tool-agnostic enough to be consumed directly by Figma plugins) and applies configurable **transforms** (normalize a value for a target platform — e.g. converting `px` to `pt` for iOS) plus **format templates** (emit the actual file shape: a `:root { … }` block for web, a `module.exports = { … }` object for React Native, Swift color literals for iOS, XML resources for Android). Running `style-dictionary build` in CI generates every platform's file from the single JSON source; engineers never hand-edit the generated output.

The same primitive → semantic → component chain from Level 9 is what makes swapping brands safe across *all* those platforms simultaneously: only the primitive layer's raw values differ between brands (a different primary hue, a different radius personality — sharp vs. pill-shaped — a different font family); the semantic and component layers keep identical names across every brand, so components (or their platform equivalents) never need to know which brand is currently active. The observable proof: switching from Acme (soft indigo) to Forge (sharp amber) changes a live preview card's color, radius, and typography simultaneously with zero code changes to the card — the token swap alone did all the work. Different platforms want fundamentally different *shapes* for the same values: web wants CSS custom properties consumed via `var()`, React Native wants a plain JS object (RN has no CSS cascade to inherit from), iOS wants Swift color literals, Android wants XML resources — but the transform pipeline is the only thing that knows the shape; the tokens themselves stay platform-agnostic.

**Token governance** is the organizational discipline this pipeline enables and requires: the token JSON lives in one repo/package, and platform teams consume it as a versioned dependency; a pull request that changes a *semantic* token (not a primitive) should trigger a design-leadership review since it affects meaning across every brand; breaking changes — renaming a token — go through a deprecation cycle where the old name emits a warning for one release before removal; and CI runs `style-dictionary build` and commits or publishes the generated files as an automated step, never a manual one.

A few named tools round out the ecosystem worth recognizing: the **Style Dictionary Playground** (styledictionary.com) lets you paste a token JSON and preview every output format side by side without a local build; **Theo** (Salesforce, older) and **Cobalt UI** (newer, TypeScript-first) are alternative pipeline tools worth comparing against Style Dictionary; **Figma Tokens / Token Studio** syncs a Figma file's color/type/radius styles to the same token JSON that Style Dictionary consumes, closing the designer↔engineer loop so both sides work from one source of truth; and **Storybook**, rendering component previews against each brand's token file, is the natural first integration point for QA-ing a new brand without a full app deploy. Finally, `color-mix()` combined with `oklch` (Level 6) lets you derive tints and shades from a single brand primitive automatically — `--color-brand-light: color-mix(in oklch, var(--color-brand) 40%, white)` — rather than hand-authoring every shade as its own primitive token.

**Prove it:** build a brand picker (Acme / Bloom / Forge) with an editable color-token editor, a radius quick-view, a typography preview, a live component preview consuming only semantic tokens, a platform toggle (Web CSS vs. React Native JS) showing the *same* token names emitted in two different output shapes, and a one-line pipeline diagram (`tokens.json` → Style Dictionary → CSS vars + RN JS + iOS Swift + Android XML) that completes the mental model even where the iOS/Android outputs aren't actually implemented.

---

## Glossary

- **Box model** — content, padding, border, margin as concentric layers; `box-sizing: border-box` makes width/height include padding+border.
- **Margin collapse** — adjacent vertical block margins merge into the larger value instead of summing; doesn't happen in flex/grid.
- **Main axis / cross axis** — flexbox's primary direction (set by `flex-direction`) and its perpendicular counterpart.
- **Cascade / specificity** — the deterministic conflict-resolution algorithm: origin/importance → specificity `(inline, IDs, classes, elements)` → source order.
- **`fr` unit** — a share of *leftover* grid space after fixed tracks and gaps are subtracted (unlike `%`, which is a share of total space before gap).
- **`grid-template-areas`** — named-region layout syntax; adjacent repeated names span cells; must form rectangles.
- **Custom property** — a `--name` value assigned via CSS, read with `var()`, live/cascading/inheritable, readable and writable from JS.
- **`@layer`** — cascade layers; layer order beats specificity and source order; unlayered rules always outrank layered ones.
- **`:has()`** — CSS's parent selector: matches an element containing a matching descendant.
- **Container query** — `@container` rules scoped to an ancestor's own `container-type: inline-size`, not the viewport.
- **Compositor thread vs. main thread** — GPU-only work (`transform`, `opacity`) vs. CPU work (layout, paint); compositor-only animation is the performance target.
- **FLIP** — First, Last, Invert, Play: measure old/new positions, fake the old position via inverted transform, then animate the transform to zero.
- **`will-change`** — hints early compositor layer promotion; costs GPU memory per promoted layer.
- **OKLCH** — perceptually-uniform color space (`L C H`); equal L looks equally bright regardless of hue, unlike HSL.
- **`color-mix()`** — blends two colors within a specified color space (e.g. `in oklch`).
- **View Transitions API** — `document.startViewTransition()` auto-captures old/new DOM snapshots and crossfades/morphs named elements between them.
- **`view-transition-name`** — pairs an element across old/new states so it morphs independently of the root crossfade; must be unique per frame.
- **Layout thrash** — alternating layout reads and writes in a loop, forcing a synchronous layout flush on every read; fixed by batching reads before writes.
- **Stacking context** — a self-contained z-axis layer; z-index only competes within its own context.
- **Block Formatting Context (BFC)** — a self-contained layout region that contains floats and blocks margin collapse across its boundary.
- **Containing block** — the nearest positioned ancestor an absolutely-positioned element's offsets resolve against.
- **Design token** — a named, versioned design decision (color, spacing, radius, type) stored as data rather than a hard-coded literal.
- **Primitive / semantic / component tokens** — the three-tier reference chain: raw values → intent-named aliases → per-component slots; components should only ever reference semantic or component tokens.
- **Style Dictionary** — the build tool that transforms one token source into per-platform outputs (CSS vars, JS objects, Swift, XML).
