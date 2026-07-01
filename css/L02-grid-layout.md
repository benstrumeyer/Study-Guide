# Grid layout

> CSS Grid is a two-dimensional layout system that lets you define rows and columns once on a container, then place any child anywhere in that space — by name, by line number, or automatically — without a single media-query hack.

## Intuition

Think of a newspaper paste-up table. The art director draws a grid of columns and rows on a big sheet — that's the **container**. Then each article, photo, and advertisement gets assigned a specific cell (or group of cells) by name: "hero goes in cells A1–B2, sidebar goes in C1–C3". Nobody cares about screen width to make this work; the layout is defined by the *structure of the grid itself*, not by breakpoints bolted on afterward.

CSS Grid works exactly the same way. You describe the table once on the parent, name the zones, and each child says "I live in the hero zone" via `grid-area: hero`. Move one token in `grid-template-areas` and the entire layout reshuffles — no floats, no `position: absolute`, no `calc(100% - 300px)`.

## What's actually happening

**Tracks** are the columns and rows. `grid-template-columns: 2fr 1fr 1fr` creates three column tracks — the first gets twice as much leftover space as the other two. `fr` (fractional unit) distributes *remaining* space after fixed sizes are subtracted; `auto` lets the track shrink to content.

**Named template areas** are the killer feature for page layouts. The value of `grid-template-areas` is a quoted string *per row*, where each token is an area name. Repeating the same name across adjacent cells makes that item span those cells. A dot (`.`) is an empty cell. The browser validates that named areas form rectangles — no L-shapes allowed.

```css
.layout {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  grid-template-areas:
    "header  header  header"
    "hero    hero    sidebar"
    "article feature sidebar"
    "footer  footer  footer";
  gap: 12px;
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }   /* spans 2 rows automatically */
```

**Auto-placement** handles any child *not* explicitly assigned an area. The browser fills them in left-to-right, top-to-bottom (or column-first with `grid-auto-flow: column`). You only need explicit placement for items that break the default flow.

**`gap`** (formerly `grid-gap`) sets the gutter between tracks — no margin hacks needed. It applies between rows and columns; or use `row-gap`/`column-gap` separately.

**Line numbers** are the lower-level alternative to named areas. Every grid line gets a number (1-based from the start, -1 from the end). `grid-column: 1 / 3` places an item from line 1 to line 3, spanning 2 tracks. Named areas are syntactic sugar on top of this.

**`fr` vs `%`:** `%` is a share of the parent width *before* gap; `fr` is a share of the *leftover* space *after* fixed tracks and gaps are taken. This means `fr` columns never overflow because of gap — `%` columns can.

## Walkthrough

The demo has two sides: a **controls panel** on the left and a **live preview** on the right.

**Presets** — three buttons switch between Magazine, Holy Grail, and Dashboard layouts. Each loads a different `grid-template-areas` string, column track definition, and gap. Switching presets is the fastest way to see how changing one property restructures everything.

**Column / row / gap inputs** — edit `grid-template-columns`, `grid-template-rows`, and `gap` live. Try changing `2fr 1fr 1fr` to `1fr 1fr 1fr` (equal columns) or `300px 1fr 200px` (fixed sidebars). The preview re-renders instantly. Track changes animate via Framer Motion's `layout` prop so you can see items slide into their new positions.

**`grid-template-areas` textarea** — this is the centrepiece. Each line must be a quoted string; all lines must have the same token count. The demo validates this and shows a red "syntax error" badge if a line is malformed, preventing a broken preview. Edit the areas to try spanning: change `"hero hero sidebar"` to `"hero sidebar sidebar"` to give the sidebar the right two thirds of that row.

**Generated CSS panel** — below the controls, the exact CSS you'd paste into a stylesheet updates in real time. This is the loop: edit visually, copy the CSS, done.

**Area legend** — below the preview, coloured badges list every named area from the current template. Each badge colour matches the cell in the grid, so you can see at a glance which name maps to which visual zone.

**Auto-placement edge case** — if you add a child element without a `grid-area` in a real project it flows into the next available cell. The demo only shows explicitly-named items, but the Generated CSS panel's `grid-template-areas` value fully controls where those implicit items land relative to named areas.

## Tools

- **React (useState)** — drives the controlled inputs and regenerates the `gridStyle` inline object on every keystroke; used here because the demo is entirely in-browser with no build-time CSS generation needed.
- **Framer Motion (`layout` prop)** — animates item positions when the grid config changes, making layout transitions physically intuitive rather than abrupt.
- **Chrome DevTools → Elements → Layout panel** — the dedicated CSS Grid inspector; hover any grid container to overlay track lines, area names, and line numbers directly on the page. Essential when debugging overlapping items or unexpected auto-placement.
- **Chrome DevTools → Elements → Computed tab** — shows the resolved `grid-template-columns` / `rows` values after `fr` units are computed to pixels; use it to understand exactly how space was distributed.
- **Firefox DevTools → Grid Inspector** — Firefox has historically had the best grid inspector, with a persistent overlay and colour-coded track lines; worth opening Firefox specifically for grid debugging.
- **`grid-template-areas` as documentation** — the ASCII-art area string in your CSS is self-documenting; reading it tells you the whole layout at a glance. Treat it as a layout map, not just a property.
- **`minmax(0, 1fr)` pattern** — when a `1fr` column contains a wide child (a pre block, a wide image) it can overflow because `1fr` is actually `minmax(auto, 1fr)`. Replace with `minmax(0, 1fr)` to allow the track to shrink below its content. Reach for this whenever a grid track unexpectedly overflows.
