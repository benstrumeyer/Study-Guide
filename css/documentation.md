# CSS — Reference

> Original reference written to mirror the scope of this skill's lesson ladder. Authoritative source: MDN CSS (https://developer.mozilla.org/en-US/docs/Web/CSS).

## The box model and Flexbox

Every element is a box: content, padding, border, margin. `box-sizing: border-box` (set globally) makes `width`/`height` include padding and border, which is what almost everyone wants. Margins collapse vertically between block siblings — a frequent source of "extra" space.

**Flexbox** lays out items along a single axis. The container sets `display: flex`, `flex-direction` (the main axis), `justify-content` (main-axis distribution), `align-items` (cross-axis alignment), `gap`, and `flex-wrap`. Items use the `flex` shorthand (`flex-grow flex-shrink flex-basis`) — `flex: 1` means "grow to share leftover space equally." Reach for flexbox for one-dimensional layouts: toolbars, nav bars, centering.

## Grid layout

**CSS Grid** is two-dimensional — rows and columns together. Define tracks with `grid-template-columns/rows`, using `fr` units for fractional space, `repeat()`, and `minmax()` for responsive tracks. `grid-template-areas` lets you name regions and assign children to them visually. `auto-fit`/`auto-fill` with `minmax()` create responsive card grids without media queries. Use Grid for page-level and 2D layouts; combine Grid (macro) with Flexbox (micro) freely.

## Custom properties and theming

Custom properties (`--brand: #06f;` consumed with `var(--brand)`) are real, cascading, inheritable runtime variables — unlike Sass variables they're live in the browser and readable/settable from JS. Define a palette on `:root`, override per-component or per-theme by redefining the variable on a scoped selector. This is the foundation of light/dark and multi-brand theming: flip a `data-theme` attribute and the cascade does the rest. `var()` accepts a fallback: `var(--gap, 1rem)`.

## Container queries

Media queries respond to the viewport; **container queries** respond to a component's own container, making components truly portable. Mark an ancestor `container-type: inline-size` (optionally `container-name`), then `@container (min-width: 30rem) { … }`. Pair with container query units (`cqi`, `cqw`) for size-relative typography. This is the modern answer to "the same card in a sidebar vs a full-width row."

## Transitions, animations, and the FLIP technique

`transition` animates between two states cheaply; `@keyframes` + `animation` drive multi-step sequences. Animate only **compositor-friendly** properties — `transform` and `opacity` — because they skip layout and paint. Animating `width`/`top`/`left` forces layout (jank). **FLIP** (First, Last, Invert, Play) animates layout changes smoothly: measure the start and end positions, apply an inverting transform, then transition it to zero — giving the illusion of animating an un-animatable layout change. The `View Transitions API` now automates much of this.

## Modern color: OKLCH

`oklch(L C H)` is a perceptually-uniform color space: lightness behaves predictably, so you can build accessible palettes by holding L constant and rotating hue, or generate tints/shades by stepping L. It accesses colors outside sRGB on wide-gamut displays. Prefer it over HSL for design systems because equal numeric steps look like equal visual steps. `color-mix()` blends colors in a chosen space for hover/active variants.

## View Transitions

The View Transitions API animates between DOM states (or whole pages) by snapshotting old and new and cross-fading/morphing them. `document.startViewTransition(() => updateDom())` wraps the change; `view-transition-name` pairs elements so they morph between states (shared-element transitions). It dramatically simplifies what used to require FLIP plumbing.

## Rendering, jank, and performance

The pixel pipeline is **style → layout → paint → composite**. Changing geometry triggers layout (reflow) and everything after; changing paint-only properties (color) skips layout; changing `transform`/`opacity` on a composited layer skips both. `will-change` and `transform: translateZ(0)` can promote an element to its own layer — use sparingly, since too many layers cost memory. Avoid layout thrashing (interleaved reads and writes of layout properties in a loop): batch reads, then writes.

## Tokens and the scaling story

A design-token pipeline expresses brand decisions (color, spacing, type scale, radii) as named values, often authored in JSON and compiled (Style Dictionary) to CSS custom properties, plus platform outputs. Layer tokens: **primitives** (raw palette) → **semantic** (`--color-surface`, `--color-danger`) → **component** tokens. Multi-brand theming then means swapping the semantic layer's mapping while components reference only semantic names — the same components reskin with zero code changes.
