# CSS

## The ladder

1. [Box model & flexbox](./lessons/L01-box-model-flexbox.md) — Boxes as content/padding/border/margin with box-sizing and margin collapse, flexbox's main and cross axes, and the cascade's deterministic specificity score.
2. [Grid layout](./lessons/L02-grid-layout.md) — Two-dimensional tracks with fr units, named grid-template-areas, auto-placement, gap, line numbers, and the minmax(0, 1fr) overflow fix.
3. [Custom properties & the cascade with @layer](./lessons/L03-custom-props-theming.md) — var() tokens that cascade and can be scoped, @layer as explicit precedence above source order, plus :has(), :is()/:where(), and logical properties.
4. [Container queries](./lessons/L04-container-queries.md) — container-type: inline-size and @container let a component respond to its own slot instead of the viewport, with containment as the enabling side effect and cq units for fluid sizing.
5. [FLIP list-reorder animation](./lessons/L05-flip-list-animation.md) — First/Last/Invert/Play turns layout changes into compositor-only transform animations, using getBoundingClientRect, useLayoutEffect, rAF, and deliberate will-change promotion.
6. [oklch palette generator](./lessons/L06-oklch-color-system.md) — Perceptually uniform oklch lightness makes generated shade scales viable, with color-mix(in oklch), relative color syntax, subgrid alignment, and @supports fallbacks.
7. [View Transitions & scroll-driven animations](./lessons/L07-view-transitions.md) — document.startViewTransition plus view-transition-name hands the FLIP work to the browser, customizable via ::view-transition-old/new, with passive scroll progress and capability-based fallback.
8. [Rendering & jank prediction](./lessons/L08-rendering-jank-lab.md) — The layout dirty bit and forced synchronous flush behind layout thrash, stacking contexts, BFCs, containing blocks, compositor-only vs paint-triggering properties, and CSS-in-JS cost models.
9. [Token pipeline](./lessons/L09-token-pipeline.md) — Three tiers — primitives, semantic aliases, component slots — turn custom properties into a contract where changing one :root block re-themes everything without touching components.
10. [Multi-brand token distribution](./lessons/L10-multi-brand-tokens.md) — One token source fanned out by Style Dictionary transforms and format templates into per-platform files, with the tier constraint and governance rules that keep multi-brand swaps safe.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
</content>
