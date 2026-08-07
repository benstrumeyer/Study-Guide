# CSS — Dictionary

Every term this guide's lessons actually use, defined plainly, one or two sentences each.
Alphabetical within each group. Grouped by the arc that introduces the term.

Related: [concepts](./concepts.md) · [rubric](./rubric.md) · [reference](./documentation.md) ·
[tools](./tools.md) · [debug](./debug.md)

---

## Arc 1 — Space: box model, flexbox, the cascade
[lessons/L01-box-model-flexbox.md](./lessons/L01-box-model-flexbox.md) ·
[lessons/L02-grid-layout.md](./lessons/L02-grid-layout.md)

**align-items** — the flex-container property that controls how items line up along the
**cross axis**; `stretch` (the default) grows items to fill the container's cross size, `flex-start`
pins them to the start edge instead.

**auto-placement** — CSS Grid's default behavior for any child that isn't explicitly assigned a
`grid-area`: it fills empty cells left-to-right, top-to-bottom (or column-first with
`grid-auto-flow: column`).

**box model** — the four concentric layers that make up every rendered element: content, then
padding (still has the box's background), then border, then margin (outside the box, transparent,
the required clearance between boxes).

**box-sizing: border-box** — the box-model mode where `width`/`height` include padding and border,
so the content area shrinks to compensate instead of the box growing larger than typed; almost
every modern project sets this globally as the first line of base CSS.

**cascade** — the algorithm that resolves conflicts when multiple rules target the same element and
property, run in priority order: origin and importance first, then specificity, then source order.

**cross axis** — in a flex container, the axis perpendicular to the main axis; `align-items`
controls alignment along it. Flipping `flex-direction` to `column` swaps which physical direction is
cross vs. main.

**flex container** — an element with `display: flex`, which gives its direct children (**flex
items**) a new layout context organized around a main axis and a cross axis.

**fr unit** — see Arc 1 grid entries below (shared with grid track sizing).

**grid line numbers** — see below.

**gap** — see below.

**grid-template-areas** — see below.

**grid track** — see below.

**justify-content** — the flex-container property that controls how items distribute along the
**main axis**; e.g. `space-between` puts the first item flush at the start and last flush at the
end, splitting remaining space evenly between the items in between.

**main axis** — in a flex container, the axis that runs in the direction of `flex-direction`
(`row` by default); `justify-content` controls distribution along it.

**margin collapse** — the rule that adjacent vertical margins between block elements don't add —
they merge into whichever is larger (`margin-bottom: 24px` next to `margin-top: 16px` produces a
24px gap, not 40px). Flex and grid children never collapse margins.

**source order** — the last tiebreaker in the cascade: when specificity ties exactly, the rule that
appears later in the stylesheet wins.

**specificity** — the cascade's second-priority tiebreaker, scored as a four-column tuple (inline
styles, IDs, classes/attributes/pseudo-classes, elements/pseudo-elements); a higher column always
beats a lower one regardless of how many of the lower kind are stacked.

### Grid

**auto-placement** — see above.

**fr unit** — a fractional unit that distributes *remaining* space after fixed-size tracks and
gaps are subtracted; unlike `%`, which is a share of the parent width before gap, `fr` columns
never overflow because of gap.

**gap** — the property that sets the gutter between grid tracks (or flex items), replacing margin
hacks; `row-gap`/`column-gap` set the two axes independently.

**grid line numbers** — the lower-level placement system underneath named areas: every grid line
gets a number (1-based from the start, `-1` from the end), and `grid-column: 1 / 3` places an item
spanning from line 1 to line 3.

**grid-template-areas** — a property whose value is one quoted string per row, where each token
names an area; repeating a name across adjacent cells makes an item span those cells, and a `.`
marks an empty cell. Named areas are syntactic sugar over line numbers.

**grid track** — a column or row defined on a grid container, e.g. `grid-template-columns: 2fr 1fr
1fr` creates three column tracks.

**minmax(0, 1fr)** — the fix for a `1fr` grid track overflowing because a wide child (a pre block,
a wide image) can't shrink below its content; since `1fr` is really `minmax(auto, 1fr)`, replacing
`auto` with `0` lets the track shrink past its content's natural width.

---

## Arc 2 — Indirection: custom properties, layers, container queries
[lessons/L03-custom-props-theming.md](./lessons/L03-custom-props-theming.md) ·
[lessons/L04-container-queries.md](./lessons/L04-container-queries.md)

**@container** — the at-rule that writes responsive rules scoped to a named container's own
dimensions rather than the viewport, syntactically mirroring `@media`.

**@layer / cascade layers** — a mechanism that adds a priority level *above* source order but
*below* origin: rules in a lower-priority layer always lose to a higher-priority layer, even if the
lower-layer rule has higher specificity. Layer order is declared once, e.g. `@layer base, theme;`.

**container-name** — the optional name given to a sizing context (alongside `container-type`) so
`@container name (condition) { }` rules can target it specifically.

**container-type: inline-size** — the property that marks an element as a sizing context, telling
the browser to measure that element's width and make it available to `@container` queries inside
it; almost always preferred over `container-type: size` because tracking both dimensions triggers
layout containment with performance costs.

**containment** — the side effect of declaring a container: it gets implicit layout, style, and
inline-size containment, which prevents the container from being sized by its own children — a
prerequisite for the browser being able to answer "how wide is this?" before laying out children.

**cq units (cqi, cqb, cqw, cqh)** — container-query length units, e.g. `1cqi` = 1% of the
container's inline size; used for fluid typography and spacing that scale with the container
instead of the viewport.

**custom property** — a name starting with `--` that you assign a value to and read back with
`var()`; it cascades and inherits like any other property, so setting it at `:root` makes it
available everywhere, and setting it on a component scope overrides just that scope.

**:has()** — the first true "parent selector" in CSS: `.card:has(input:checked)` matches `.card`
when it contains a matching descendant, letting a parent react to child state without JavaScript.

**:is()** — a selector that matches if any of its comma-separated arguments match; it takes the
specificity of its highest-specificity argument.

**logical properties** — properties like `margin-inline-start` or `padding-block-start` that adapt
automatically to writing modes (RTL, vertical text), used instead of physical properties like
`margin-left`.

**unlayered rule** — a CSS rule not placed inside any `@layer` block; unlayered rules automatically
outrank every layered rule, regardless of specificity or source order.

**var()** — the function that reads back a custom property's current value, e.g.
`background: var(--color-accent)`.

**:where()** — behaves like `:is()` (matches any of its arguments) but always carries zero
specificity, making it safe to use for low-priority defaults that are easy to override.

---

## Arc 3 — Motion & the machine: FLIP, color, view transitions, jank
[lessons/L05-flip-list-animation.md](./lessons/L05-flip-list-animation.md) ·
[lessons/L06-oklch-color-system.md](./lessons/L06-oklch-color-system.md) ·
[lessons/L07-view-transitions.md](./lessons/L07-view-transitions.md) ·
[lessons/L08-rendering-jank-lab.md](./lessons/L08-rendering-jank-lab.md)

**Block Formatting Context (BFC)** — a self-contained layout region where floats are contained,
margin collapse is prevented, and the box doesn't overlap adjacent floats; triggered by `overflow`
≠ `visible`, `display: flow-root`, `display: flex`/`grid`, or `position: absolute`/`fixed`.

**chroma** — the "colorfulness" channel in `oklch(L% C H)`; `0` is gray, and the practical range
runs up to roughly `0.37`.

**color-mix()** — a function that blends two CSS colors within a specified color space, e.g.
`color-mix(in oklch, oklch(55% 0.18 220), white 60%)`; mixing in `oklch` keeps midpoints looking
like true perceptual midpoints instead of drifting grey or brown as `sRGB` mixing does.

**compositor thread** — the rendering path that handles `transform` and `opacity` changes entirely
on the GPU, without touching layout; the target for any performance-conscious animation.

**compositor-only property** — a property that never triggers layout or paint because it's handled
entirely by the compositor thread — `transform` and `opacity` are the two.

**containing block** — the nearest ancestor with `position` ≠ `static` (or the viewport, if none)
that an absolutely-positioned element's `top`/`left`/`right`/`bottom` values resolve against; an
unexpected `position: relative` anywhere in the ancestor chain silently changes this.

**FLIP** — a four-step technique (First, Last, Invert, Play) that turns an expensive layout-changing
move into a cheap `transform` animation: snapshot the old position, let the DOM update, invert with
a transform back to the old visual position, then animate that transform to zero on the next frame.

**forced synchronous flush** — what happens when JS reads a layout property (`offsetWidth`,
`getBoundingClientRect`, `scrollTop`, etc.) while layout is marked dirty: the browser must finish
all pending style and layout work synchronously before it can answer, which is expensive if
repeated in a loop.

**getBoundingClientRect()** — a DOM method returning an element's viewport-relative position and
size; used for the First and Last position reads in FLIP, and any time DOM geometry needs measuring
before or after an update.

**hue angle** — the third channel in `oklch(L% C H)`, `0`–`360`, the position on the color wheel.

**isolation: isolate** — a property that creates a new stacking context with no other visual side
effect (no opacity change, no transform); the cleanest way to confine z-index stacking when a
transform or opacity trigger isn't otherwise needed.

**layer promotion** — the browser assigning an element its own compositor layer so it can animate
independently on the GPU; `will-change: transform` requests this in advance, avoiding the one-frame
cost of creating the layer at animation start.

**layout dirty bit** — the flag the browser keeps on layout, set by any style write that affects
geometry (width, height, padding, font-size, etc.); a subsequent read of a layout property forces a
synchronous flush to clear it.

**layout thrash** — the performance problem caused by alternating layout reads and writes in a
loop, each read forcing a full synchronous layout recalculation; fixed by batching all reads before
all writes so layout is dirtied and recalculated only once.

**main thread** — the rendering path that parses style, runs layout (geometry), and paints pixels;
slower than the compositor thread, and triggered by changes to properties like `top`, `left`,
`width`, `height`, `padding`.

**oklch** — a CSS Color Level 4 color space, `oklch(L% C H)`, whose lightness axis is calibrated to
perceived brightness across hues — unlike `hsl`, where two colors at the same lightness percentage
can look very differently bright.

**paint-triggering property** — a property whose change forces the browser to rasterize
(repaint) on the CPU, e.g. `box-shadow`, `border-radius`, `background`, `color`, `outline`, or
`filter: blur()`.

**performance.now()** — a high-resolution timestamp API (microsecond precision) used to measure JS
execution time, e.g. timing a layout-thrash benchmark.

**progressive enhancement** — the pattern of feature-detecting an API (e.g.
`'startViewTransition' in document`) and falling back to running the same callback synchronously
when it's absent, so the app behaves identically minus the enhancement.

**relative color syntax** — a way to derive a new color from an existing one by overriding
individual channels, e.g. `oklch(from var(--base) calc(l + 0.15) c h)` shifts only the lightness of
a custom property's color.

**requestAnimationFrame** — schedules a callback to run just before the next paint; used in FLIP to
ensure the invert transform has been "seen" by the browser before the play transition is applied,
and generally whenever an animation needs to start cleanly at the next frame.

**root group** — in the View Transitions API, `::view-transition-old(root)` /
`::view-transition-new(root)`, the whole page treated as a flat image that crossfades by default;
unnamed elements are part of this group, while named elements animate independently.

**runtime CSS-in-JS** — a styling model where JS computes style strings and injects them (via
`<style>` tags or inline styles) at render time, adding CPU/GC cost that scales with the number of
styled components rendered; e.g. classic styled-components or Emotion.

**stacking context** — a self-contained layer on the z-axis; elements inside it stack relative to
each other only, so a high `z-index` inside a low-`z-index` context can never appear above a
sibling context with a higher `z-index`. Triggered by `opacity < 1`, any `transform`, `filter`,
`position: fixed`/`sticky`, `will-change`, or `isolation: isolate`.

**useLayoutEffect** — the React hook that fires synchronously after the DOM commits but before the
browser paints; the correct place to read new positions and apply a FLIP invert transform so the
browser never paints an intermediate "wrong" frame.

**view-transition-name** — a CSS property that names an element so the View Transitions API
morphs it independently of the root crossfade; the name must be unique per rendered frame or the
browser skips that transition group.

**::view-transition-old() / ::view-transition-new()** — pseudo-elements the View Transitions API
creates for each named element (and for `root`), overlaid at the old and new positions respectively;
attach custom CSS keyframes to them to override the default crossfade.

**will-change** — a property (commonly `will-change: transform`) that hints to the browser to
promote an element to its own compositor layer in advance; each promoted layer costs GPU memory, so
it should be used sparingly, only on elements known to animate frequently.

**zero-runtime CSS-in-JS** — a styling model where styles resolve to static CSS classes at build
time, with no JS cost at render beyond a class-string lookup; e.g. Tailwind, Linaria,
vanilla-extract.

### View Transitions specifics

**document.startViewTransition()** — the entry point of the View Transitions API; it takes a
callback that mutates the DOM, and the browser captures the old visual state, runs the callback,
captures the new state, then animates between the two on the compositor.

### CSS-in-JS

See **runtime CSS-in-JS** and **zero-runtime CSS-in-JS** above.

---

## Arc 4 — Systems: token pipelines
[lessons/L09-token-pipeline.md](./lessons/L09-token-pipeline.md) ·
[lessons/L10-multi-brand-tokens.md](./lessons/L10-multi-brand-tokens.md)

**@supports** — a feature-detection at-rule for CSS itself, e.g.
`@supports (color: oklch(0 0 0))`, used to provide a fallback for browsers that don't support a
given CSS feature.

**component token** — the third tier of a design-token pipeline: a per-component alias that
references a semantic token, e.g. `--btn-bg: var(--color-brand)`; lets one component override its
interpretation of a semantic value without changing that meaning everywhere else.

**deprecation cycle** — the governance process for renaming or removing a token: the old name keeps
working and emits a warning for one release before being removed, so consuming teams have time to
migrate.

**design token** — a named design decision (a color, a radius, a font) stored as data rather than
hard-coded in a stylesheet, forming the atomic unit of a token pipeline.

**format template** — in Style Dictionary, the part of the pipeline that determines the *shape* of
the emitted file for a target platform, e.g. a `:root { … }` block for web versus a
`module.exports = { … }` object for React Native.

**primitive token** — the first tier of a design-token pipeline: a raw, context-free value like
`--primitive-primary500: #6366f1`; the only place an actual hex, pixel, or font-name value should
appear, and never referenced directly by a component.

**semantic token** — the second tier: an intent-named alias that references a primitive, e.g.
`--color-brand: var(--primitive-primary500)`; lets a component say "use the brand color" without
knowing what that color actually is, so rebranding means repointing this tier only.

**Style Dictionary** — an open-source build tool that reads a token JSON/YAML tree and runs
transforms plus format templates to emit platform-specific outputs (CSS custom properties, JS
constants, iOS strings, Android XML) from one source of truth.

**token governance** — the org-level process around a shared token source: living in one repo,
reviewed by design leadership on semantic-token changes, and following a deprecation cycle for
breaking renames.

**token naming convention** — a consistent pattern for token names, e.g. `--<tier>-<category>-<variant>`
(`--color-brand-subtle`, `--radius-control`), that encodes what a token means without needing to
trace its reference chain.

**transform (token pipeline)** — in Style Dictionary, the part of the pipeline that normalizes a
raw value for a target platform, e.g. converting `px` to `pt` for iOS.
