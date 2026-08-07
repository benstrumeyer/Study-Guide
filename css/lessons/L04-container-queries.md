# Container queries

> A CSS feature that lets a component respond to the size of its *own container* instead of the browser viewport — the missing piece that makes truly reusable, context-aware components possible.

## Intuition

Media queries are like clothing sized for one specific person: "if the room is big, show a coat." Container queries are like adaptive clothing: "if *I* have room, show a coat" — the garment decides for itself, regardless of where in the room it ends up.

Before container queries, a sidebar card and a main-area card at the same visual size had to be governed by separate media-query rules, because both looked at the *window* width, not their own slot. Move the card from the main area to the sidebar and the layout breaks. Container queries fix this at the root: the card asks "how wide am I?" and layouts itself accordingly — every time, everywhere, without any JavaScript.

## What's actually happening

**Declaring a container.** You mark any element as a sizing context with:

```css
.wrapper {
  container-type: inline-size;   /* listen to width (inline axis) changes */
  container-name: card;          /* optional name for targeted @container rules */
}
```

`container-type: inline-size` tells the browser: "measure this element's width and make it available to `@container` queries inside it." The element itself is the *container*; its descendants can query it.

**Writing a query.** Inside a `@container` block, you write rules exactly like `@media`, but the size is the named container's — not the viewport's:

```css
/* default: narrow stacked layout */
.product-card { flex-direction: column; }

/* wide layout kicks in when the container (not viewport) is ≥ 340px */
@container card (min-width: 340px) {
  .product-card { flex-direction: row; }
}
```

**Why the viewport is irrelevant.** The browser evaluates `@container` at the container's computed size after layout — which means it already reflects whatever space the page actually gave that element. Resize the container by changing the grid column, the sidebar width, or anything else, and the card responds without any code change.

**`inline-size` vs `size`.** `container-type: inline-size` tracks width only (the writing-direction "inline" axis). `container-type: size` tracks both dimensions but triggers layout containment, which has performance implications. Use `inline-size` almost always.

**Containment side effect.** A container element gets implicit layout, style, and inline-size containment. That prevents the container from being sized by its own children — which is a prerequisite for the browser being able to evaluate "how wide is this?" before laying out the children.

## Walkthrough

The demo renders a single `ProductCard` inside a freely resizable wrapper. Drag the handle on the right edge of the card, or click the preset width buttons at the top, and watch the layout transform:

- **< 340 px** — card stacks vertically: thumbnail fills the full width on top, the description text is hidden (too cramped), and the save/cart controls sit in a compact row.
- **≥ 340 px** — card flips to a side-by-side row: the thumbnail locks to 120 × 120 px on the left, the description paragraph appears, and the header/price/CTA have room to breathe.
- **≥ 500 px** — a rating row materializes at the bottom of the card and the title and price grow slightly.

Every one of these transitions is handled by two `@container` rules in the CSS panel below the card. Nothing in the React component reads the width. If you dropped this `ProductCard` into a three-column grid at one viewport size and a single-column stack at another, it would pick the right layout in both — because it measures its slot, not the window.

The "CSS that powers this" panel shows the real rules verbatim — study the three breakpoints (`default`, `≥ 340 px`, `≥ 500 px`) and notice they are structurally identical to media queries, just scoped to a named container.

**Edge cases to notice:**

- The container *must* be an ancestor — container queries only flow downward. A sibling or parent cannot query a container.
- Nested containers work: a container inside a container queries the nearest named ancestor that matches.
- Percentage widths on children resolve against the *container*, not the viewport, which is usually what you want.

## Tools

- **`container-type` / `container-name`** — the CSS properties you write to declare a sizing context; use them on any wrapper element you want cards or reusable blocks to respond to.
- **`@container name (condition)`** — the at-rule inside which you write responsive rules scoped to a named container's dimensions; mirrors `@media` syntax exactly.
- **`container` shorthand** — `container: card / inline-size;` sets both name and type in one declaration; use it once you're comfortable with the two properties separately.
- **Chrome DevTools → Elements panel → Computed tab** — shows the resolved `container-type` and the container name; use it to confirm a container is actually declared where you think it is.
- **DevTools → Layout pane** — highlights container boundaries as colored overlays in the page; use it when you're debugging why a `@container` rule isn't firing.
- **DevTools → Sources / "CSS Overview" experiment** — lists all `@container` rules in the stylesheet; use it to audit which containers exist in a large codebase.
- **`cq-units` (cqi, cqb, cqw, cqh)** — container-query length units: `1cqi` = 1% of the container's inline size; use them for fluid typography and spacing that scale with the container, not the viewport.
- **Polyfill: `@oddbird/css-container-queries`** — a PostCSS + ResizeObserver polyfill for browsers that don't support native container queries; check caniuse.com first — support is now >95% globally.
