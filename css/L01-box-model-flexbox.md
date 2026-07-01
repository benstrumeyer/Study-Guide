# Box model & flexbox

> Every layout problem in CSS comes down to three things: how much space does each box claim, which rule wins when two say different things, and how do sibling boxes share the space between them.

## Intuition

Think of every HTML element as a **shipping box**. The **content** is what's inside. **Padding** is the bubble wrap around it — still inside the box, still has the box's background color. The **border** is the cardboard walls. **Margin** is the required clearance the warehouse enforces between boxes — outside the box entirely, transparent.

Now imagine the warehouse worker arranging boxes on a shelf. That worker is **flexbox**. You give them two instructions: "spread boxes along the shelf this way" (`justify-content`) and "line them up against the top/bottom/middle of the shelf" (`align-items`). One shelf = one flex container; `flex-direction` rotates the shelf from horizontal to vertical.

The **cascade** is the legal system deciding which paint color goes on which box. When two rules both say "make this box red", there's no fight — there's a score. The rule with the higher score wins. Always. If scores tie, the later rule in the file wins.

## What's actually happening

### The box model

Every element is a rectangle. By default (`box-sizing: content-box`), `width` and `height` size only the **content area**. Padding and border stack on top, making the element larger than you typed. Switch to `box-sizing: border-box` and `width` includes padding and border — the content shrinks to compensate. Almost every modern project (and Tailwind) sets `box-sizing: border-box` globally.

**Margin collapse** is the one genuinely weird rule: adjacent vertical margins between block elements don't add — they merge into whichever is larger. `margin-bottom: 24px` followed by `margin-top: 16px` produces 24px of gap, not 40px. Flex and grid children never collapse margins.

### Flexbox

A flex container (`display: flex`) gives its direct children — **flex items** — a new layout context. Two axes:

- **Main axis** — the direction of `flex-direction` (`row` by default, left-to-right). `justify-content` controls how items distribute along it.
- **Cross axis** — perpendicular to main. `align-items` controls how items align along it.

Key values worth memorizing:
- `justify-content: space-between` — first item flush left, last flush right, remaining space evenly split between items.
- `align-items: stretch` (default) — items grow to fill the container's cross size; set a fixed height on an item to override.
- `flex-direction: column` — main axis becomes vertical; `justify-content` now controls top-to-bottom, `align-items` controls left-to-right.

No magic, no hacks — once you know which axis is which, every layout is just picking the right value.

### The cascade & specificity

The cascade is the algorithm that resolves conflicts between CSS rules. It runs in this priority order:

1. **Origin and importance** — `!important` author rules beat normal author rules; browser defaults lose to author styles.
2. **Specificity** — measured as a four-column score: `(inline, IDs, classes/attributes/pseudo-classes, elements/pseudo-elements)`. Higher column wins left-to-right like a number: `(0,1,0,0)` beats `(0,0,10,0)`.
3. **Source order** — if specificity ties exactly, the last rule in the stylesheet wins.

Specificity scores:
- **Element selector** (`p`, `div`) — `(0,0,0,1)` → 1 point
- **Class / attribute / pseudo-class** (`.text`, `[href]`, `:hover`) — `(0,0,1,0)` → 10 points
- **ID** (`#headline`) — `(0,1,0,0)` → 100 points
- **Inline style** (`style="…"`) — `(1,0,0,0)` → 1000 points
- **`!important`** — a separate override that skips the score entirely

The most common specificity bug: a class overrides your rule because the original author used an ID somewhere. The fix is almost never adding `!important` — it's keeping specificity low and using structure (`@layer` at L3) to control priority.

## Walkthrough

The demo has two interactive sections.

### Flexbox playground

Four controls drive a live flex container:

- **flex-direction** — switch between `row` and `column` and watch the main axis rotate. Boxes that were laid out horizontally now stack vertically; `justify-content` and `align-items` swap their perceived effect because the axes swapped.
- **justify-content** — try `space-between` with 2 items vs 5 items; with 2 items the gap is maximum, with 5 it shrinks. `space-evenly` also adds equal space at the edges; `space-between` does not.
- **align-items** — set to `flex-start` and the boxes pin to the top; set to `stretch` (default) and they fill the container height. Only visible when boxes have different natural heights — that's why boxes 1–5 are deliberately different heights.
- **Item count** — add/remove boxes to see how flexbox redistributes space automatically. This is the point: no recalculation in your CSS required.

The generated CSS block updates live so you always see the exact properties producing what you see.

**Box model diagram** — expand it to see the four layers (margin / border / padding / content) drawn concentrically. The key insight: padding has the element's background; margin does not.

### Specificity inspector

Five rules all target the same element and all set `color`. Only one wins. Each row shows:

- The **selector** and the color it would apply
- The **score tuple** `(inline, IDs, classes, tags)` — the raw breakdown
- The **numeric total** — what actually gets compared

Click any row to expand the per-column arithmetic.

Toggle **"Add inline style"** to see an inline `style` attribute (score: 1000) override every stylesheet rule regardless of how many IDs or classes are stacked. This is why inline styles are hard to override — the only non-`!important` escape hatch is another inline style.

The winning rule is highlighted in green. Change nothing and reload — the winner never changes, because specificity is deterministic. No "CSS is random" — just a score you can calculate.

## Tools

- **React (`useState`, `AnimatePresence`)** — drives both interactive panels; stateful UI lets you isolate one variable at a time without writing raw DOM code.
- **Framer Motion (`motion`, `AnimatePresence`)** — animates flex items in/out so layout shifts are visible rather than jarring; use it whenever CSS transitions alone can't animate element addition/removal.
- **Chrome DevTools → Elements panel → Computed tab** — shows the final computed value of every CSS property and which rule won, with a link to the source line. The first tool to open when a style isn't applying as expected.
- **Chrome DevTools → Elements panel → Styles tab** — lists all matching rules in specificity order, with losing declarations struck through. Read this before reaching for `!important`.
- **Chrome DevTools → Elements panel → Box Model diagram** — interactive visual of the margin / border / padding / content values for the selected element; click any region to edit it live.
- **Firefox DevTools → Flexbox inspector** — overlays the main axis, cross axis, item boundaries, and free space directly on the page. More visual than Chrome's equivalent; invaluable for debugging `align-items: stretch` vs `align-self` conflicts.
- **`outline: 1px solid red`** — fastest debugging tool; unlike `border`, `outline` does not affect layout, so you can add it to any element without shifting anything.
- **`box-sizing: border-box` global reset** — `*, *::before, *::after { box-sizing: border-box }` is the standard first line of any project's base CSS; without it, adding padding breaks width calculations.
