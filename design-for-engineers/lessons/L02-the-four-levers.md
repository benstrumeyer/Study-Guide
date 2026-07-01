# L02 — The Four Levers: Spacing, Type, Color, Layout

> **The highest-leverage move a non-designer can make is not learning more taste — it's constraining your own choices to a small, fixed vocabulary and using it everywhere.**

**Tier:** Beginner  ·  **Lesson handle:** A four-scale spec block (spacing scale, type scale, palette-with-roles, grid spec) plus a before/after annotation showing every off-scale value replaced with an on-scale one.

---

## Intuition

Imagine a painter who owns three hundred tubes of paint. Every session they pick colors by feel — a little of this sienna, a splash of that violet, whatever seems right in the moment. Each individual brushstroke looks fine in isolation. But step back and the canvas is muddy. Nothing relates to anything else. There is no story a viewer can follow because there is no system underneath, just three hundred individual decisions that never had to talk to each other.

Now imagine a different painter — a watercolorist — who has committed to exactly nine pigments. Raw umber, yellow ochre, ultramarine blue, cadmium red, viridian, burnt sienna, Naples yellow, Payne's grey, Chinese white. That's it. Every color in every painting derives from these nine and how they mix. The resulting work feels cohesive almost for free. The constraint didn't limit the paintings; it *made* them. The painter's choices become intentional by structure, not by heroic effort.

This is the central thesis of Rung 2, and it applies directly to building UI.

A polished screen is not the product of thousands of individually brilliant decisions. It is the product of a small, fixed vocabulary — maybe seven allowed spacing values, five allowed text sizes, eight color roles — applied consistently everywhere. The coherence you perceive as "polish" is mostly the absence of arbitrary one-off values. The designer did not make better individual calls than you; they operated from a system that made most of those calls for them in advance.

There is a close analogy in Western music: the key signature. A piece in D major doesn't use all twelve notes freely. It uses a subset — the diatonic scale of D — and all the melodic and harmonic choices happen inside that constraint. The notes outside the scale aren't bad; they're used sparingly and deliberately, and they stand out because they violate the pattern. If you scatter them randomly, the piece doesn't sound bold; it sounds unmoored. The key signature is not a limitation. It's the device that makes everything else make sense.

Your UI has four key signatures, four dimensions where you must establish a fixed vocabulary before you touch a single component:

1. **Spacing** — the allowed gaps, paddings, and margins
2. **Type** — the allowed sizes, weights, and line-heights for text
3. **Color** — the named, role-assigned set of colors
4. **Layout** — the grid, columns, and gutters that elements align to

Master the discipline of building *only* from these four vocabularies and your screens will look substantially more professional even before you develop any other design instinct. Not because the values themselves are magic, but because consistency is what the eye reads as intentionality.

---

## What's actually happening

### Lever 1: Spacing

Every gap on a screen — the padding inside a button, the margin between a label and an input, the vertical space between a card and the next card, the inset from the screen edge — is a spacing decision. Designers who produce polished work do not pick these values freestyle. They build them from a **base unit** and a **spacing scale**.

The base unit is a small integer. Four pixels and eight pixels are the two most common choices. The reason these numbers dominate is partly practical (4px divides cleanly into most grid systems and device pixel ratios) and partly conventional (the whole industry converged on them, so adopting one means your work is readable to other practitioners). Either works. Pick one and commit.

A spacing scale is then a set of named steps, each a multiple of the base unit. A common 4px-base scale looks something like this:

| Step name | Value |
|-----------|-------|
| 1         | 4px   |
| 2         | 8px   |
| 3         | 12px  |
| 4         | 16px  |
| 5         | 24px  |
| 6         | 32px  |
| 7         | 48px  |
| 8         | 64px  |

Some scales skip 12px; some insert a step at 6px for very tight situations. The exact values matter less than the discipline: **every spacing value on your screen must be one of these steps, and only these steps**.

That 13px padding you put on a card because it "looked right"? It is not on the scale. Replace it with 12px or 16px. That 22px gap between sections? Not on the scale. Use 24px. The replacement value will look just as "right" — more right, actually, because it now rhymes with every other gap on the screen.

Why does off-scale spacing read as amateur? Because the eye is remarkably sensitive to rhythm even when it cannot name what it perceives. When every gap is a multiple of 8px, the spacing *pattern* is consistent. When you mix 8px, 10px, 13px, 16px, and 22px, each of those values may look acceptable alone, but together they produce a subtle visual noise — the spacing equivalent of slightly out-of-tune chords. No single note is egregiously wrong, but the piece sounds bad.

The **magic number** — an unexplained, off-scale hardcoded value — is the clearest signal that a layout was built by feel. When you see a stray 11px or 19px padding in your CSS, treat it as a defect, not a fine detail. Replace it with the nearest scale step and resist the urge to "just keep it since it worked."

The more advanced craft inside spacing (setting semantic token names for gap-sm, gap-md, gap-lg; choosing which step to use for which context; the distinction between inner padding and outer margin rhythm) is deepened in Rungs 3 through 5. For now, the goal is simpler: define the scale, then never leave it.

### Lever 2: Type

Typography is vast. But most of it is not your concern on Rung 2. What *is* your concern is establishing a **type scale** — a fixed, small set of allowed text sizes — and a matching set of weights and **line-heights**, and then building every piece of text on the screen from that set.

A practical beginner type scale has five to seven sizes. Something like:

| Role name  | Size  | Weight          | Line-height ratio |
|------------|-------|-----------------|-------------------|
| Display     | 36px  | Bold (700)      | 1.1 – 1.2         |
| Heading 1   | 28px  | Semibold (600)  | 1.2               |
| Heading 2   | 22px  | Semibold (600)  | 1.3               |
| Body        | 16px  | Regular (400)   | 1.5               |
| Body small  | 14px  | Regular (400)   | 1.5               |
| Caption     | 12px  | Regular (400)   | 1.4               |
| Label       | 11px  | Medium (500)    | 1.2               |

The type sizes are not arbitrary — they are spaced far enough apart that each level reads distinctly different from the ones adjacent to it. If your heading and subheading are only 2px apart, the hierarchy collapses; they look like a mistake rather than two levels of structure. A ratio of roughly 1.2 to 1.333 between consecutive steps (the so-called modular scale) is a commonly used starting point, but you are not required to use a mathematical ratio. What matters is that steps are *perceptibly distinct*.

**Line-height** is the vertical space a line of text occupies. It is set as a ratio relative to font size. Body text typically wants a line-height of 1.4 to 1.6 — enough space that lines don't feel cramped but not so much that the block of text feels airy and disconnected. Headings at large sizes want a tighter ratio, often 1.1 to 1.2, because the letters themselves carry more visual weight and extra leading looks slack. Captions and labels at small sizes sometimes want a tighter ratio too, because you rarely read them in long passages.

The discipline at this rung is simple: define those roles, define the exact size-weight-line-height triplet for each, and then never use a font size that is not on the list. No 15px because it was between body and body-small and you needed "something in between." No 700 weight on body text because it felt emphatic in the moment. Pick the closest role and use it.

The most common anti-pattern here is **too many sizes**. Screens that use eight or nine different font sizes — often because each new component was designed independently, "eyeballing" relative to its neighbors — look fragmented. The text feels like it was assembled from unrelated pieces. A type scale imposes the coherence that prevents this.

Weights are almost as important as sizes. Restricting yourself to two or three weights (regular, medium, semibold, or regular, semibold, bold — pick a set and stick to it) keeps hierarchy readable without turning into a weight circus.

Letter-spacing — the tracking between characters — is a fine detail. At this rung, leave it at default unless you are using a small-caps label, in which case a slight positive tracking (often 0.05em to 0.08em) is conventional and helps legibility. Modifying tracking speculatively will create subtle fidelity drift; leave it alone until you have a reason.

### Lever 3: Color

Color is where non-designers go most wrong, and the reason is consistent: they approach a screen as a paint store — any color is available, colors are chosen on the spot for each element, and the result is a palette that was never planned. The fix is structural: a **constrained palette with defined roles**, assembled before you start building, used everywhere.

A practical palette for a non-designer has four categories:

**1. The neutral ramp.** Grays (or near-grays with a slight tint) used for text, borders, dividers, and backgrounds. A ramp of six to ten steps, from near-white to near-black, gives you everything you need. Name them by lightness or by usage: `gray-50` through `gray-900`, or `surface`, `subtle`, `muted`, `default`, `strong`, `ink`. The name convention matters less than having the steps defined in advance.

**2. The accent or brand color.** One primary non-neutral color used for emphasis, primary actions (buttons, links), and brand identity. Give this color a ramp of its own — lighter tints for hover states and backgrounds, the core value for the default state, darker shades for pressed states. Restrict it: your accent should appear on your primary call-to-action, on focused states, and wherever you need to draw the eye to one thing. If it appears on many things, it draws the eye to nothing.

**3. Semantic colors.** Three or four colors tied to meaning: success (typically a green), warning (typically amber or yellow), danger/error (typically red), and sometimes informational (typically blue, sometimes overlapping with accent). The exact hues matter less than the principle: these colors carry meaning, and that meaning must be consistent. A red that sometimes means "danger" and sometimes means "sale price" and sometimes means "accent" destroys the semantic layer.

**4. Roles, not values.** This is the most important move: once you have the ramp steps, assign every usage to a role. `text-primary` maps to `gray-900`. `text-muted` maps to `gray-500`. `border-default` maps to `gray-200`. `surface-raised` maps to `gray-50`. `accent-default` maps to `blue-600`. `danger-text` maps to `red-700`. When you style an element, you pick a *role*, not a hex value. You never write `color: #374151` in your styles; you write `color: var(--text-primary)` (or the equivalent in your styling system).

The role layer is what turns a palette into a system. It means that if you decide `gray-500` is too light for muted text and want to bump it to `gray-600`, you change one mapping and every piece of muted text updates. Without role names, that change requires a search-and-replace across your codebase.

For Rung 2, the discipline is: list your roles before you build, assign each role to a palette step, and never pick an ad-hoc color. No "I'll use a slightly lighter blue here because it fits better." If the lighter blue is not in your ramp, it does not exist.

The deeper craft in color — checking contrast ratios for accessibility, building a palette with perceptually even steps, constructing complementary and analogous relationships — is covered in Rungs 6 and 9. For now: define the roles, use only the roles, and keep the total number of distinct colors under eight to twelve.

### Lever 4: Layout and the Grid

The fourth lever is where elements land on the horizontal plane — which edges they share, what invisible lines they align to, how gutters between columns are sized.

A **grid** is an underlying alignment structure — a set of columns (and sometimes rows) with consistent gutters that elements snap to. In its simplest form on a typical screen, this might be a twelve-column grid with a 24px gutter and 24px or 32px margins at the edges. Wider screens may use more columns or wider margins; narrower screens may collapse to fewer columns.

The purpose of the grid is not bureaucratic. It is this: when multiple elements across your screen all snap to the same column lines, they share edges. Sharing edges creates alignment. Alignment is one of the most legible signals of intentionality in a layout. When elements are almost-but-not-quite aligned — a heading that starts at 16px from the left while a paragraph below it starts at 20px — the near-miss reads as a mistake even when the individual values seem fine. The eye is exquisitely sensitive to alignment drift.

The **gutter** — the gap between columns — does double duty. It establishes the minimum breathing room between laid-out items, and it creates a repeating horizontal rhythm that ties the page together. When your gutters are consistent, items feel like they belong in the same space. When they are arbitrary, the layout looks assembled rather than designed.

For non-designers building without a Figma file, a simple rule works well at this rung: pick a column count (8 or 12 for desktop-width UI, 4 for mobile-width), pick a gutter width that is on your spacing scale (16px or 24px), pick a body margin that is also on your spacing scale (24px or 32px or 48px), and then snap every element to those columns. If an element spans three columns, its left edge is at the left column line and its right edge is at the right column line of its third column.

The most common failure mode is building a layout where some elements align to the grid and others are positioned by feel. The result is the visual equivalent of a sentence where most words are properly spaced but a few have arbitrary gaps between letters. The good parts make the bad parts look worse.

Vertical layout is governed by your spacing scale, not a row grid (for most UI). The vertical rhythm comes from using consistent spacing between sections — always a scale step, always the same step for the same contextual relationship (e.g., always 32px between major sections, always 16px between a label and its field, always 8px between a field and its helper text).

### The thesis: constraint creates intentionality

These four levers share a structural truth: they all work by *reducing your degrees of freedom before you start building*.

A screen with unrestricted spacing has infinite possible gap values. A screen with an eight-step spacing scale has eight. Every design decision you make on the restricted screen is automatically coherent with every other decision, because they all draw from the same set. The coherence is not the product of judgment exercised at each step; it is the product of the constraint itself.

This is why the single highest-leverage move for a non-designer is not "develop more taste." Taste is slow. Constraints are fast. You can install a constraint in ten minutes and benefit from it for the entire project. You can spend months developing taste and still produce incoherent screens because you never constrained the system.

The corollary: **one-off values read amateur regardless of effort.** You can spend an hour tweaking a gap to 13px and decide it looks exactly right. But it still signals to the eye — the way a slightly flat note signals to the ear even in a technically demanding performance — that something is out of system. The effort was invisible and the irregularity was not. The fix is not more effort; it is putting the gap at 12px or 16px and moving on.

Each lever also has a deeper craft layer that Rung 2 only names:

- Spacing eventually connects to semantic token names, responsive spacing decisions, and density modes.
- Type eventually connects to fluid sizing, variable fonts, and optical corrections at extreme sizes.
- Color eventually connects to perceptual uniformity, contrast ratios, and accessible color systems.
- Layout eventually connects to responsive column breakpoints, auto-layout rules, and complex nested grids.

You do not need any of that yet. You need the discipline: define the four vocabularies, build only from them, treat any off-vocabulary value as a defect to fix.

---

## The workflow (copy this)

Follow this sequence every time you start a new screen or fix an existing one.

**Step 1: Define your spacing scale before touching the layout.**

Write out your base unit and your scale steps explicitly, in a file or a comment at the top of your stylesheet or token file. Do not start laying out elements and then decide what spacing to use. The scale comes first, then everything snaps to it.

```
Base unit: 8px
Scale: 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96px
```

If you have an existing screen to fix, audit every spacing value. List anything that is not on this scale. Replace each one with the nearest scale step. Re-examine; adjust if the nearest step feels wrong, but adjust by choosing a *different scale step*, never by keeping the off-scale value.

**Step 2: Define your type scale before writing any text styles.**

List every text role you need (heading, subheading, body, small, label, caption — adapt to your screen). For each, define size, weight, and line-height. Write it down. Then go through the screen and ensure every text element maps to one of these roles. If you find text at 15px and your scale has 14px and 16px, pick one. If you find yourself wanting a seventh size because "this label needs to be slightly different," stop. Use the closest role and let the weight or color distinguish it instead.

**Step 3: Define your palette with roles before applying any color.**

List your neutral ramp steps and give each a name. List your accent color with its ramp. List your semantic colors. Then define your role map: every use-context (text-primary, text-muted, surface-default, border-subtle, accent-default, danger-text, success-bg, etc.) gets assigned to one palette step. Now go through the screen. Every color in use must be a role name from your map. Replace any hex value that does not trace back to a role.

**Step 4: Define your grid before placing elements.**

Decide on column count, gutter width (use a scale step), and margin width (use a scale step). Then go through the screen and ensure every element's left and right edges snap to a column line. Identify elements that are nearly aligned but not quite — nudge them to the column. If something needs to span the full width, let it span all columns. If it is narrow content, let it span a subset of columns.

**Step 5: Do a cross-check pass.**

Now that all four scales are defined and applied, scan the screen once for each lever:

- Spacing: is every gap on the scale? Is vertical rhythm consistent for the same contextual relationship (label-to-field is always 8px, section-to-section is always 32px)?
- Type: is every text element using a defined role? Is hierarchy readable — do the levels look distinctly different, not accidentally similar?
- Color: is every color a named role? Are semantic colors used only for their intended meaning?
- Layout: do elements share edges? Are gutters consistent? Do horizontal edges align across columns?

**Step 6: Annotate the before/after.**

For your artifact, take a screenshot or code diff from before you applied the scales and after. Annotate the before image with the arbitrary values (13px, 22px, #3b82f6 used inconsistently, etc.). Annotate the after image with the scale names (space-3, space-5, accent-default). This annotation is your artifact and your proof that the system is installed.

---

## Produce the artifact

Your deliverable for this lesson is a four-scale spec block — a single document or file section that defines all four vocabularies for a screen or project. Here is a template to fill in:

```
# Four-Scale Spec — [Project or Screen Name]

## Spacing Scale
Base unit: 8px

| Token name  | Value |
|-------------|-------|
| space-1     | 4px   |
| space-2     | 8px   |
| space-3     | 12px  |
| space-4     | 16px  |
| space-5     | 24px  |
| space-6     | 32px  |
| space-7     | 48px  |
| space-8     | 64px  |

## Type Scale

| Role         | Size  | Weight       | Line-height |
|--------------|-------|--------------|-------------|
| display      | 36px  | 700          | 1.15        |
| heading-1    | 28px  | 600          | 1.2         |
| heading-2    | 22px  | 600          | 1.3         |
| body         | 16px  | 400          | 1.5         |
| body-small   | 14px  | 400          | 1.5         |
| caption      | 12px  | 400          | 1.4         |
| label        | 11px  | 500          | 1.2         |

## Palette and Color Roles

### Neutral ramp
gray-50:  #f9fafb
gray-100: #f3f4f6
gray-200: #e5e7eb
gray-300: #d1d5db
gray-400: #9ca3af
gray-500: #6b7280
gray-600: #4b5563
gray-700: #374151
gray-800: #1f2937
gray-900: #111827

### Accent ramp
accent-100: [lightest tint]
accent-400: [mid — hover]
accent-600: [default]
accent-800: [pressed/dark]

### Semantic colors
success:  [green value]
warning:  [amber value]
danger:   [red value]
info:     [blue value, if distinct from accent]

### Role map
text-primary:    gray-900
text-secondary:  gray-600
text-muted:      gray-400
text-inverse:    gray-50
text-danger:     danger
text-success:    success

surface-default:    gray-50
surface-raised:     white
surface-sunken:     gray-100
border-subtle:      gray-200
border-default:     gray-300

accent-default:     accent-600
accent-hover:       accent-400
accent-active:      accent-800

## Grid Spec
Column count:   12 (collapse to 4 on mobile)
Gutter:         space-5 (24px)
Body margin:    space-6 (32px) at desktop, space-4 (16px) at mobile
Max content width: [e.g., 1200px]

---
## Before / After Notes
Before: [list the off-scale values you replaced — e.g., padding: 13px → space-3 (12px), gap: 22px → space-5 (24px), color: #3a7bd5 (ad-hoc) → accent-default]
After:  [confirm every value traces to a token name above]
```

Fill this in for your screen. The four tables plus the before/after note are the complete artifact. You should be able to look at any element on your screen and immediately name which token is producing each spacing, type, color, and layout value — with no token, there should be no value.

---

## Pitfalls

**Pitfall 1: Too many type sizes — the seven-heading problem**

The tell: You open the stylesheet and count eight or nine distinct font sizes. Each was added when a component "needed something between" two existing sizes. The screen looks fragmented — headings and labels and captions form no coherent hierarchy, they just all look slightly different.

Fix: Audit all font sizes, list them, merge the ones that are within 2px of each other. If you have 15px and 16px, collapse to 16px. If you have 18px and 20px, collapse to one or remove one role entirely. Redraw the hierarchy with fewer levels. Almost every UI hierarchy works with five roles. Seven is the outer limit. More than seven means someone was not operating from a scale.

**Pitfall 2: Arbitrary spacing — the stray 13px**

The tell: Inspecting the layout reveals a parade of one-off values: 13px, 18px, 22px, 7px. Each was set by feel at the time. No two gaps in similar contexts are the same. The eye perceives this as unresolved restlessness — the layout was assembled rather than designed.

Fix: Define the scale first, then replace every off-scale value with the nearest step. Set a rule for yourself: if your hand reaches for an arbitrary value, stop. Ask "what is the nearest scale step?" and use that. If it looks slightly too big or too small, the answer is to choose a different scale step, not to split the difference with a custom value.

**Pitfall 3: Too many colors / undefined roles**

The tell: You look at the palette in use and find fifteen distinct hex values. Some are similar but not identical — #3b82f6 here, #2563eb there, #4f86c6 somewhere else. Blues were picked individually for each context. You cannot answer the question "what is the role of this color?" for most of them.

Fix: List every color in use. Merge near-duplicates. Assign a role to every survivor. Anything you cannot assign a role to should be deleted and replaced with the nearest role color. If you have three slightly different blues, collapse them to one accent ramp with defined steps (tint, default, shade) and use the appropriate step for each context.

**Pitfall 4: Decorative over functional — adding color for visual interest rather than meaning**

The tell: Semantic colors appear in contexts where they do not signal their meaning. Red is used as a background accent on a promotional banner. Green is used for a "featured" badge unrelated to success. The semantic system is compromised — when a real error appears in red, users have been trained to ignore it.

Fix: Treat semantic colors as reserved. Success green, warning amber, and danger red are for success/warning/danger states, period. If you need an accent color for decorative or structural use, use your accent/brand color or a neutral. The moment a semantic color means two things, it means neither.

**Pitfall 5: Not committing — mixing scale values with ad-hoc values**

The tell: Most spacing is on the scale, but a few elements have custom values because "the scale step didn't fit perfectly." The result is a hybrid that undermines the system — your spacing is mostly rhythmic, then randomly not, which is arguably more jarring than arbitrary spacing throughout because the pattern is interrupted.

Fix: When a scale step doesn't fit perfectly, the fix is almost always somewhere else — not the spacing value but the component's content, its container width, or a misunderstanding of what the element is supposed to do. The constraint is the point. Violating it for "fit" is the same as a pianist playing a note outside the key signature because it "sounded right in the moment." Sometimes that is intentional and brilliant. At Rung 2, it is almost always just a gap in understanding the surrounding system.

**Pitfall 6: Layout drift from near-alignment**

The tell: Multiple elements are intended to be left-aligned but each has slightly different left offset — one is at 16px, one is at 18px, one is at 20px from the container edge. From a distance it looks like poor design. Up close it looks like a series of small mistakes. No single value is egregiously wrong; the pattern is.

Fix: Define one margin rule per context (all card content is padded by space-4 inward; all list items align to the grid's first column). Apply it with a single shared class or variable, not per-element overrides. When you set margins per-element from memory, drift is inevitable. When you set them from a single shared token, drift requires active effort to introduce.

---

## Terms used

- **Base unit** — The small number (commonly 4px or 8px) that a spacing scale is built from as multiples. Every allowed spacing value is a multiple of this number.

- **Spacing scale** — The limited, defined set of allowed gaps, paddings, and margins drawn from the base unit. No value outside this set should appear on a finished screen.

- **Magic number** — An unexplained, off-scale hardcoded value (a stray 13px margin) that signals the layout was built by feel rather than from a system. Treat these as defects.

- **Type scale** — A limited set of font sizes (and weights) used throughout a screen or product, often related by a ratio. Every piece of text maps to one role in the scale.

- **Line-height** — The vertical space a line of text occupies, expressed as a ratio relative to font size (e.g., 1.5). Set deliberately per role for rhythm and readability.

- **Letter-spacing** — The tracking between characters. Leave at default unless you have a specific reason (e.g., small-caps labels), as arbitrary adjustments create fidelity drift.

- **Neutral ramp** — The family of grays (and near-grays) used for text, borders, and backgrounds. A ramp of six to ten steps from near-white to near-black covers nearly all surface and text needs.

- **Accent / brand color** — The primary non-neutral color used for emphasis, primary actions, and brand identity. Should appear sparingly so it draws the eye where intended.

- **Semantic color** — A color tied to a meaning (success/warning/danger/info) rather than to a surface or decorative role. Must not be repurposed for unrelated uses.

- **Role (token)** — The purpose a color or spacing value serves (text-primary, surface-raised, border-subtle), independent of its exact value. Styling in code targets roles, not raw values.

- **Grid** — The underlying alignment structure — columns, gutters, and margins — that elements snap to. Produces shared edges and horizontal alignment consistency across a layout.

- **Gutter** — The consistent gap between grid columns or between laid-out items. Should be a step on the spacing scale.

- **Spacing rhythm** — The reuse of a small set of gaps so spacing feels intentional rather than arbitrary. Produced by disciplined adherence to the spacing scale.

- **Alignment** — Whether elements share common edges or a common axis. Ragged near-misses read as sloppy even when small. The grid enforces alignment structurally.

- **Visual hierarchy** — The ordering of importance the eye perceives, created by size, weight, color, and position. The type scale is the primary tool for establishing hierarchy in text.

---

## Going deeper

**Read:**
- Rung 1 (L01) established how to *see* defects by name — alignment, contrast, hierarchy, grouping. The four levers in this lesson are what you pull to *fix* those defects systematically. If the vocabulary from L01 is fuzzy, re-read it before moving forward.
- The Wikipedia article on modular scale and typographic scale gives historical context for why ratios are used in type scales. It is useful background but not required.
- Most mature CSS frameworks and design systems publish their spacing and type scales publicly. Reading Tailwind's default spacing scale or Material Design's type system is a concrete way to see how professionals specify these vocabularies. Do not adopt them wholesale yet — understand the structure first.

**Practice:**
- Take any screen you have built recently. Open devtools. Inspect every spacing value in the layout. List all unique values. Count how many are multiples of 4 or 8. Count how many are not. The gap between those two numbers is the size of the problem you are solving.
- Build the four-scale spec block for a screen you are currently working on or a toy screen you create for the purpose. Fill in all four tables. Then go through the screen element by element and replace every off-scale value. Take a screenshot before and after. Compare.
- Give yourself one hour to build a simple two-column card layout from scratch using only your four-scale spec and no other values. Notice how much faster decisions come when the options are constrained.

**Bridge to Rung 3 — Reading a Design Spec and a Figma File:**
The scales you defined manually in this lesson are exactly what a designer embeds in a Figma file. On Rung 3, the four vocabularies are no longer yours to invent — they come from someone else's system, and your job shifts from defining the scales to *reading* them accurately and distinguishing the system values from the ad-hoc ones. Every concept in this lesson — scale step, role, grid, type role — appears in Figma's Styles panel, Variables panel, and Auto-layout inspector. Knowing what those concepts mean structurally (which you now do) makes reading the file far faster and the handoff far more reliable. The core discipline — build only from the vocabulary, treat off-vocabulary values as defects — transfers unchanged.
