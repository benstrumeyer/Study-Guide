# L04 — Implementing a Static Screen with Fidelity

> **Every value is a contract, not a suggestion**: reproduce the mock so precisely it overlays clean, then measure — don't assume.

**Tier:** Novice  ·  **Lesson handle:** One non-trivial mock implemented in HTML/CSS, overlaid against the mock, with a defect list (location / observed / expected / fix) closed to zero; layout primitive noted per region with rationale.

---

## Intuition

Think about what it means to transcribe a piece of music note-for-note versus playing the gist of it.

A jazz musician improvising on a familiar melody is doing something beautiful and intentional — they are making interpretive choices that serve the music. But a musician hired to play a studio recording session for a film score is doing something completely different. The composer wrote `F#` in measure 12. Not `F`. Not `G`. `F#`. The composer chose that note because of the harmonic tension it creates against the chord, the way it resolves in the next bar, the emotional color it lends to the scene. If the musician plays `F` because it "sounds close enough," they have broken a contract — and the composer, listening in the control booth, will hear it immediately even if a casual listener in a coffee shop might not notice.

This is exactly the situation you are in when you implement a design mock. The designer chose `16px` of padding between the card edge and its content. Not `14px`. Not `18px`. Not "roughly a bit of space." They chose `16px` because it fits the spacing scale they are operating on — probably an 8px base-unit system — and because it relates to the `8px` gap between internal elements and the `32px` gap between cards. Those three numbers are in a rhythm. Swap `16px` for `15px` and the rhythm breaks. The card now feels slightly cramped on one side and slightly loose on another. No one in isolation can name what is wrong, but the trained eye registers it as "off" — and when you have thirty cards on a screen and every one of them has a handful of these small near-misses, the cumulative effect is a screen that does not look like the design. It looks like a vague impression of the design, the way a bad photocopy looks like the original.

Fidelity is not perfectionism. It is accuracy. The spec is the score. Your job in this rung is to play every note as written — then measure to make sure you did.

---

## What's actually happening

### The fidelity dimensions

When you implement a static screen, there are exactly four categories of values that must be reproduced exactly. Miss any of them and you are playing the wrong notes.

**Spacing.** Every margin, padding, and gap should be on the designer's spacing scale. If the design uses an 8px base unit, valid values are 4, 8, 12, 16, 24, 32, 40, 48, 64. A value of 13px, 15px, or 22px is a near-miss — it was either eyeballed or derived from a magic number. The way to check: every spacing value you write should have a name in the system. If you cannot say "this is space-4 (16px) from the scale," you have a magic number. Go find the right scale value.

Spacing also has a *direction* problem that trips up many engineers. A `margin-top` on the child versus `padding-top` on the parent versus `gap` on the flex container can all produce the same visual gap in the happy-path case — but they behave differently when content changes, when items are added, when the container is empty. You are not just reproducing the gap; you are reproducing the *intent* of the gap.

**Typography.** Type fidelity has four sub-dimensions that all matter: font size, font weight, line-height, and letter-spacing. Most engineers get the first two right and ignore the last two. Line-height is the one that makes dense interfaces feel airy or cramped. Letter-spacing is the one that makes small-caps labels and eyebrow text feel polished or amateurish. When the spec says `line-height: 1.5` and you omit it (letting the browser default kick in, typically somewhere around 1.2), the text block is measurably shorter than designed. When the spec says `letter-spacing: 0.04em` on a label and you skip it, the word spacing feels tight and the label does not match.

A useful checklist per text element: font-family, font-size, font-weight, line-height, letter-spacing, color, text-transform (if any), text-decoration (if any). Every cell in that checklist is a note in the score.

**Color.** Color fidelity means using the exact hex, RGB, or HSL value from the spec — not the "closest" named CSS color, not a value you approximated from squinting at the mock. `#2D3748` and `#334155` are both dark blue-grays. They look similar in isolation. On a screen with twenty surfaces, the wrong one registers as "slightly off." The designer is using a color from their palette or token system. Match it exactly.

Opacity is also part of color fidelity. A `box-shadow` with `rgba(0,0,0,0.08)` is meaningfully different from `rgba(0,0,0,0.12)`. Shadows are typically specified with exact opacity values. Use them.

**Border, radius, and shadow.** These are the details engineers most commonly round off. "It has a rounded corner" is not a spec. `border-radius: 8px` is a spec. A `box-shadow` value has four parameters (x-offset, y-offset, blur, spread) plus a color. Each one is a contract. A shadow with `0 2px 8px` blur reads as "subtle lift." A shadow with `0 8px 24px` reads as "floating card." Use the wrong blur and the element belongs to a different elevation tier.

### Choosing the right CSS layout primitive

The single highest-leverage decision you make in implementation is *which layout primitive you use per region*. This is not a stylistic preference. The wrong primitive produces layout that looks correct at the designed viewport width and collapses when content changes or the viewport narrows.

**Normal flow** is the browser's default: block elements stack vertically, inline elements wrap horizontally. It is correct for bodies of prose, for stacked document-like content where the natural document order is the layout order. Do not fight it with flex or grid when the content is genuinely document-shaped.

**Flexbox** is a one-dimensional layout model. It is the right choice when you are arranging a set of items along a single axis — a row of navigation links, a card's internal column of title-body-footer, a button's icon-plus-label alignment. The key flex properties you reach for: `display: flex`, `flex-direction`, `align-items`, `justify-content`, `gap`, `flex-wrap`. Notice that `gap` does the work that engineers formerly did with `margin-right` on every child except the last. Flexbox with `gap` is almost always cleaner than flexbox with per-item margins, and it matches how auto-layout works in Figma.

**CSS Grid** is a two-dimensional layout model. It is the right choice when you are aligning items across both rows and columns simultaneously — a card grid, a two-column form layout, a dashboard where items share column boundaries. Grid is not interchangeable with flex: if you reach for Grid on a one-dimensional list of items, you get behavior that works but does not reflect the designer's intent, and it becomes harder to adjust when the layout needs to change.

**The magic margin** is the anti-primitive. This is when you write `margin-left: 48px` on an element that needs to be visually offset from its sibling — not because the spec says 48px of space exists there, but because you are manually pushing it into position. Magic margins produce layouts that look right at exactly one viewport width, with exactly the current content, and break everywhere else. The tell is that you cannot explain why the number is what it is by reference to the spacing scale or any layout relationship.

**Absolute positioning** is occasionally correct: overlapping elements, tooltips, modals, sticky headers. It is incorrect for the main flow of a static screen. Engineers who reach for `position: absolute` to place elements because it gives them pixel-perfect control at the design viewport are trading short-term precision for long-term fragility. The layout will not reflow. Content changes will overlap elements. The viewport narrows and elements escape their containers.

```mermaid
flowchart TD
  A["What shape is the content?"] --> B{"Overlaps or floats above the flow?<br/>(tooltip, modal, badge)"}
  B -->|"yes"| C["position: absolute"]
  B -->|"no"| D{"Two dimensions?<br/>(rows AND columns matter)"}
  D -->|"yes"| E["CSS Grid"]
  D -->|"no"| F{"One axis of items?<br/>(row or column)"}
  F -->|"yes"| G["Flexbox + gap"]
  F -->|"no"| H["Normal flow<br/>(document-shaped content)"]
```
*Which layout primitive a region calls for, walked in the order this section argues for it.*

A card's internal structure applying that reasoning — flex column for the stack, a nested flex row for the footer:

```css
.card {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 24px;
}

.card__footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

### Mapping Figma auto-layout to CSS

If you completed Rung 3, you read Figma's auto-layout values off components and frames. Here is the direct translation:

A Figma frame with **auto-layout** is a flex container. The `direction` (horizontal / vertical) maps to `flex-direction: row / column`. The `gap` maps to `gap`. The frame's padding maps to `padding` on the container. The `align-items` and `justify-content` correspond to Figma's "alignment" and "distribution" controls. Figma's "fill container" on a child maps to `flex: 1` or `flex-grow: 1`. "Hug contents" on a child is the default flex child behavior. "Fixed" width/height on a child maps to an explicit `width` or `height`.

When a Figma frame uses **no auto-layout**, you need to decide: is this genuinely a non-auto-layout design choice (meaning elements should not reflow), or is this the designer not having set auto-layout? For a navigation bar, a card's internal structure, a list of items — these almost always *should* be flex or grid regardless of whether the designer used auto-layout. Use your judgment about what the designer intended the elements to do when content varies.

Figma's **wrapping** auto-layout (items wrap to new rows) maps to `flex-wrap: wrap`. The gap between rows can be set with `row-gap` if it differs from the column gap, or a single `gap` value if both are equal.

A common trap: Figma shows you the padding inside a component, and separately the gap between components in a list. Engineers sometimes reproduce the visual spacing by adding `margin-bottom` to each component equal to the gap. This is wrong. The gap belongs on the container (`gap: Xpx` on the flex or grid parent), not on the child. Putting gap on the child adds unwanted space after the last item, makes the component non-portable, and fights the layout model.

### Responsive: the one frame implies a width range, not a width

The designer typically gives you one frame — usually at a specific desktop or mobile width. That width is not the only width at which users will see this screen. It is a snapshot at one point in the expected range.

Your job is to implement the *implied reflow behavior* — not to reproduce the exact pixel layout at exactly one viewport width. Here is how to reason about it:

- **Content that should stay fixed-width:** A sidebar that the design clearly treats as fixed, a modal with a specified width, a data table that scrolls horizontally before it narrows. These get explicit `width` or `max-width`.
- **Content that should fill available space:** The main content area, cards in a responsive grid, text blocks. These get `width: 100%` or `flex: 1` or `min-width: 0` rather than hardcoded widths matching the design viewport.
- **Content that should wrap or stack:** A row of three stats on desktop that should stack vertically on narrow viewports. You implement this with `flex-wrap: wrap` or a grid that reduces columns, plus a breakpoint if the transition is meaningful.
- **Text that should reflow:** Never set `width` on a text block equal to "however wide it is in the design file." Text reflows naturally — let it. Set `max-width` if you need to constrain its readable line length (a common and good practice for body text).

A key mindset shift: you are not targeting the mock's pixel width. You are targeting the *range* of widths the screen will realistically be shown at, and using the mock as a reference for what it should look like in the middle of that range. When in doubt, stretch or shrink your browser window and ask: "Would the designer be happy with what I see here?" If cards are overflowing at a slightly narrower width, or text is spilling out of its container, the layout primitive is wrong.

Breakpoints should be introduced where the layout meaningfully needs to change — where the current arrangement stops working. Do not add breakpoints to match magic viewport widths. Add them where the design breaks.

### Build-then-measure: do not trust the eye

The most common mistake in implementation is finishing the build and then eyeballing it next to the mock. The human visual system is optimistic. After you have spent two hours looking at an element, your brain starts completing the pattern. A `14px` gap reads as `16px` because you know it should be `16px`. A slightly wrong color reads as correct because you have been staring at it for hours.

The measurement step is not optional. You must compare the build against the mock through a mechanism that is not your naked eye looking at two windows. The techniques, roughly in order of rigor:

**Browser inspect / ruler tools.** Open DevTools, click on an element, read the computed styles. This catches the obvious numeric errors — the wrong font-size, the off-scale padding. It does not catch near-miss colors well (computed color values and hex values are hard to compare at a glance).

**Overlay comparison.** Take a screenshot of your build at the mock's designed viewport width, open both images in a tool that lets you layer them (Figma itself, any image editor with layers), set the mock at full opacity and your build screenshot at ~50% opacity on top. Every gap, every edge, every type block that does not align perfectly will be visible as a ghosted double. This is the most reliable technique and it reveals drift that inspect alone misses.

**Pixel diff tools.** Some teams use automated pixel-diff tools (screenshot comparison libraries in test suites) to compare a reference screenshot to a built screenshot. This produces a heat map of differences. For a static screen exercise, the manual overlay approach achieves the same goal.

Whatever technique you use: you are not done until the comparison is clean. Produce a defect list from the comparison (format described in the artifact section below). Work through every defect. Run the comparison again. Ship when the list is empty.

---

## The workflow (copy this)

This is the sequence. Do not skip steps. Each step catches a different class of error.

**Step 1: Read and annotate the spec before writing a line of CSS.**
Go through the mock section by section. For each region, write a comment in your HTML identifying the layout primitive you will use and why. "// nav: flex row, gap-4, align-items center" and "// card grid: CSS grid, 3 columns, gap-6" before you write the element. This forces you to decide layout before you get lost in visual detail.

**Step 2: Build the structure with layout primitives and zero styling.**
Write the HTML skeleton and apply only the layout CSS — `display: flex`, `display: grid`, `gap`, `padding`, `flex-direction`, column definitions. No colors, no fonts, no borders yet. Verify the structure is correct: elements are in the right positions, spacing relationships are right, the layout responds correctly when you resize the viewport. Fix structural errors now, when they are cheap to fix.

**Step 3: Apply spacing values from the spec.**
Add all padding, margin, gap, and width values. Cross-check each one: is this value on the spacing scale? Can you name it? If not, go back to the spec and confirm what the correct value is.

**Step 4: Apply typography.**
For every text element, apply font-family, font-size, font-weight, line-height, letter-spacing, color, and text-transform. Do this element by element. Do not apply "base" typography and assume it propagates — confirm each element explicitly.

**Step 5: Apply color, border, radius, shadow.**
Work surface by surface. Background colors, border colors, border widths, border-radius, box-shadow. Match hex values exactly. Confirm opacity values in shadows. Do not round border-radius — `8px` and `6px` are different.

**Step 6: Handle states of the static.**
A static screen has more states than one: hover states on links and buttons, focus states on inputs, any visible selected/active state the mock shows. Apply these with CSS pseudo-classes. Do not skip them because the mock "only shows the default" — hover and focus are part of the spec even when the designer has put them on a separate frame.

**Step 7: Run the viewport range.**
Resize your browser from very narrow (320px) to very wide (1400px+). Watch what breaks. Fix reflow issues: overflowing text, cards that stop wrapping, elements that escape their container, text that stops scaling. Add breakpoints where necessary.

**Step 8: Produce the overlay comparison.**
At the mock's primary viewport width, take a screenshot. Overlay against the mock. Produce your defect list in the format below.

**Step 9: Work the defect list.**
Fix each defect. Re-run the comparison after all fixes. Repeat until the defect list is empty.

---

## Produce the artifact

The deliverable is two things: the implemented HTML/CSS, and a closed defect list. Below is the format for the defect list, followed by a template for annotating layout primitive decisions.

```
## Design QA — Defect List
Screen: [Screen name]
Viewport: [Width at which comparison was run]
Mock reference: [Filename or Figma link]
Date: [Date]
Compared by: [Name]

| # | Location | Observed | Expected | Severity | Fix | Status |
|---|----------|----------|----------|----------|-----|--------|
| 1 | Card component → padding-left | 14px | 16px (space-4) | Medium | Change padding-left to 16px | FIXED |
| 2 | Nav → "Home" link color | #4A5568 | #2D3748 | High | Update color to #2D3748 | FIXED |
| 3 | Section heading → letter-spacing | 0 | 0.04em | Low | Add letter-spacing: 0.04em | FIXED |
| 4 | Card grid → gap between rows | 20px | 24px (space-6) | Medium | Change row-gap to 24px | FIXED |
| 5 | Hero → line-height | 1.25 (browser default) | 1.1 | High | Set line-height: 1.1 on h1 | FIXED |

All defects resolved. Overlay clean at [viewport]. Ship.
```

Severity guide:
- **High** — visible to any observer at a glance; color wrong, major spacing off, wrong font weight
- **Medium** — visible on close inspection; line-height off, small spacing near-miss, wrong radius
- **Low** — subtle; letter-spacing slightly off, shadow opacity near-miss, minor border color

```
## Layout Primitive Map
Screen: [Screen name]

| Region | Primitive | Rationale |
|--------|-----------|-----------|
| Page wrapper | max-width + margin auto | Centers content, constrains max reading width |
| Top nav | flex row, gap-6, align-items center | One-dimensional row of items, gap-controlled |
| Nav right group (links + CTA) | flex row, gap-4 | Nested one-dimensional group |
| Hero section | flex column, align-items center | Stack of headline, subhead, CTA vertically centered |
| Card grid | CSS grid, 3 cols auto, gap-6 | Two-dimensional; cards share column boundaries |
| Individual card | flex column, gap-4, padding-6 | Internal stack of image, title, body, footer |
| Card footer | flex row, justify-content space-between | Two items pushed to edges |
| Form | flex column, gap-5 | Stack of field rows |
| Field row | flex column, gap-1 | Label above input, tight stack |
```

Fill this table *before* you write a line of CSS (Step 1), then confirm it is accurate *after* you finish (Step 8). It should not change much — if you deviated significantly, note why.

---

## Pitfalls

**Pitfall 1: The "close enough" color**

The tell: You looked at the mock, estimated the hex, and typed something that looks right on your monitor. You used a CSS named color ("slategray") or a rounded hex. When you overlay, ghost edges appear around text blocks because the color is not quite the background it is supposed to match.

Fix: Never estimate colors. Extract them from the spec. If you are working from an image of the mock rather than a Figma file, use a color picker tool to sample directly from the image. Accept that your monitor's color calibration may differ and the spec value is ground truth regardless.

**Pitfall 2: Magic-margin positioning**

The tell: Your layout looks correct at the exact viewport width shown in the mock. You narrow the browser by 100px and an element overlaps its neighbor, or a gap suddenly triples. When you inspect the element causing trouble, you find `margin-left: 47px` or `top: 130px` that has no relationship to any scale or layout rule.

Fix: Ask yourself for every spacing value: "Is this on the scale, or is this me manually pushing something into place?" If it is the latter, restructure the layout so the gap is created by the container's `gap` or `padding` — not by the child's margin.

**Pitfall 3: Building only the designed viewport width**

The tell: You implement the screen, it looks perfect in the browser at 1440px, you close it. No one checks it at 768px or 375px. The first time a user with a non-standard window sees it, cards overflow, text truncates, the nav overlaps the content.

Fix: Step 7 is not optional. After you finish Step 6, spend time on the viewport range. You do not need to make it beautiful at every width — you need it to be *functional* across the expected range and to look right at the designed width. Add flex-wrap or grid column adjustments or a breakpoint where things break, not where you imagine the designer would have added one.

**Pitfall 4: Faking layout with absolute positioning**

The tell: You are using `position: absolute` with explicit `top`, `left`, `width`, `height` values to place elements that are just regular content — a list of items, a card's internal structure, a section's heading and body. This "works" but means the layout has no reflow behavior at all.

Fix: Reserve `position: absolute` for genuinely overlapping content (badges over avatars, tooltips, modals), not for primary content placement. If you find yourself absolutely positioning elements that are in the normal document flow, you are fighting the layout model. Use flex or grid.

**Pitfall 5: Eyeballing instead of overlaying**

The tell: You finish the build and look at it next to the mock in two browser windows side by side. "Looks good," you think. You move on. Two weeks later a designer looks at the build and immediately spots five problems you did not notice.

Fix: Side-by-side comparison of two windows is the lowest-fidelity measurement technique available. Parallax between windows, slightly different zoom levels, and the brain's pattern-completion all conspire to make things look more correct than they are. Use the overlay technique: screenshot at the exact mock viewport, layer it on top of the mock, set ~50% opacity. Misalignments and wrong values are unmissable this way.

**Pitfall 6: Ignoring letter-spacing and line-height**

The tell: Every text element has the right font-size and font-weight but the spec also listed `line-height: 1.6` on body text and `letter-spacing: 0.08em` on the section label. You skipped those because they seemed minor. The body text is measurably tighter than the design and the label text feels cramped and blurry.

Fix: Treat line-height and letter-spacing as first-class typography values, not optional polish. They are in the spec because the designer set them deliberately. In your overlay comparison, mismatched line-heights will cause the text block to be shorter or taller than the mock — a visible discrepancy. Letter-spacing errors show in horizontal text width. Both are caught by the overlay if you look for them.

---

## Terms used

- **Fidelity** — how exactly a build reproduces the spec's values; high fidelity means the build overlays on the mock with no meaningful drift. A low-fidelity build captures the rough shape but diverges on individual values.

- **Overlay / pixel diff** — a technique for comparing a build to its mock by superimposing screenshots (or using an automated diff) and examining where they diverge. The standard method for catching near-miss errors that the naked eye misses.

- **Flexbox** — a CSS layout model for one-dimensional arrangement (either a row or a column) with built-in gap control and alignment. The correct primitive for navigation bars, button internals, card structures, and any single-axis list of items.

- **Grid (CSS)** — a CSS layout model for two-dimensional arrangement across both rows and columns simultaneously. The correct primitive for card grids, two-column forms, and any layout where items must share column or row boundaries.

- **Gap** — the CSS property (`gap`, `row-gap`, `column-gap`) that sets spacing between flex or grid items without requiring per-item margins. Matches Figma auto-layout's gap concept directly.

- **Normal flow** — the browser's default layout behavior before flex, grid, or positioning is applied: block elements stack top-to-bottom, inline elements flow left-to-right and wrap. Appropriate for document-shaped content.

- **Magic number** — an unexplained, off-scale hardcoded value (a `margin-left: 47px` that lines something up visually but has no relationship to the spacing system). The primary signal of ad-hoc layout that will break when content changes.

- **Responsive / reflow** — the behavior of UI adapting its layout as the viewport changes width. A static mock implies responsive behavior; the one frame shown is a snapshot, not the entire contract.

- **Breakpoint** — a viewport width at which the CSS layout changes to a different arrangement. Added where the existing layout stops working, not at arbitrary conventional widths.

- **Letter-spacing** — the tracking between characters in a text element. A first-class typography value that affects line length and perceived crispness of text; commonly set on labels, headings, and small-caps text.

- **Line-height** — the vertical space a line of text occupies. Set deliberately per text style; controls rhythm, readability, and the vertical size of text blocks. Omitting it lets browser defaults apply, which typically produces tighter text than designed.

- **Near-miss** — a value that is close to but not equal to the spec (a `15px` gap when the spec says `16px`; a color that is one shade off). Near-misses accumulate into a screen that reads as "not quite the design" even when no individual error is obvious.

- **Drift** — the accumulated divergence of a build from its spec, typically caused by multiple near-misses compounding. The build is individually defensible at each decision but collectively wrong.

- **Punch list** — the ranked, actionable list of defects produced by a design QA or overlay comparison. "Closed punch list" means all defects have been fixed and the comparison is clean.

- **Auto-layout (Figma)** — a design-tool layout feature that directly parallels CSS flexbox: direction, gap, padding, alignment. When you see auto-layout on a Figma frame or component, reach for flex in CSS.

---

## Going deeper

**Read:** MDN's CSS Flexbox and CSS Grid guides are the canonical references for the primitives covered in this lesson. If any flex or grid property's behavior surprised you during this rung, read its full MDN entry — the edge cases (what `min-width: 0` does to a flex child, how `align-self` overrides `align-items`) are worth understanding.

**Practice:** Take a screen from a real product you use and implement it from scratch without a spec — just from visual inspection. Then extract the values you used, compare against what a DevTools audit of the live site shows, and build your defect list. This inverts the usual direction (design → build) and sharpens your eye for both extraction and reproduction.

**Practice:** Find or create a moderately complex mock (a card grid page, a settings screen, a dashboard panel) and run the full workflow from this lesson: annotate primitives first, build structure only, then values, then measure with an overlay. Log your defect list even if you only share it with yourself. The habit of producing the list is what makes the measurement step real.

**Bridge to Rung 5:** After this lesson, you can implement a static screen with high fidelity — but notice what your CSS looks like. It is full of hardcoded values: `color: #2D3748`, `font-size: 14px`, `gap: 16px`, `border-radius: 8px`. Every one of those values was extracted from the spec, entered correctly, and is now sitting inert in your stylesheet. If the design changes the primary gray, you update it in twenty places. If the spacing scale shifts, you touch every component.

Rung 5 is about making that faithful build *durable*. Instead of hardcoded values, you consume named tokens — CSS custom properties or variables in a styling system — so that the screen is built from the design vocabulary rather than from raw numbers. The fidelity does not go down; the maintainability goes up dramatically. The values you worked so hard to extract in this lesson become the inputs to a token system that makes future changes a one-line swap instead of a global find-and-replace.

The path from "faithful but fragile" to "faithful and durable" runs through tokens. That is Rung 5.
