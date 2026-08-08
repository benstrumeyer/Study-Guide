# L03 — Reading a Design Spec and a Figma File

> **Reading a Figma file is an extraction task, not a visual impression**: every value you need is already there, waiting to be read — the skill is knowing where to look, what the structure means, and which values belong to the system versus which were typed ad hoc.

**Tier:** Novice  ·  **Lesson handle:** A one-page build spec for a real Figma community file — its spacing and type scales, its color palette, its components and variants, and for one target screen every concrete value plus layout and constraint behavior, with at least one ad-hoc value flagged.

---

## Intuition

Imagine someone hands you a shipping manifest and a cardboard box. The box has contents. The manifest describes exactly what is in the box — weight, dimensions, SKU, quantity for every item. You could ignore the manifest and just dig through the box, guessing what everything is. Or you could read the manifest first, then open the box knowing exactly what to look for.

Most engineers who are new to design handoff open the box. They glance at a Figma frame in a browser, eyeball that the padding "looks like maybe 16px," decide the text "is probably around 14 pixels," and start coding. What they get is an impression — the general vibe of the design, but not the design. Within two weeks the build has drifted on a dozen small values, and nobody can tell you why 13px ended up where 16px was supposed to be.

A Figma file is not a flat picture. It is a structured document. Every element in the frame has an exact position, exact dimensions, exact spacing, exact typographic properties, and often a direct pointer to a named system value. The design tool has already done the measurement work; the inspect panel is the manifest. Your job as the engineer reading the spec is to extract that manifest, organize it into a form you can build from, and notice where the manifest says "this came from the system" versus "someone typed this number directly."

That distinction matters enormously. When a color is attached to a named color style — let's say it reads "color/text/primary" — that name is a signal: somewhere in the design system there is a defined token for primary text color, and your code should mirror that with its own variable. When a spacing value is not attached to any style and just shows up as "13" in the inspect panel, that is a red flag: it might be a magic number, an accident of dragging elements around, or a deliberate one-off that the engineer should flag rather than silently encode.

The whole lesson that follows is about reading the manifest before you open the box.

---

## What's Actually Happening

### The inspect / dev mode panel and what it exposes

Design tools offer a dedicated inspection view — sometimes called "inspect mode," sometimes "dev mode" — that surfaces the raw values behind what you see. When you click on an element in this view, you get a structured readout that covers the following properties. Learn these by name; they map directly to CSS.

**Dimensions and position.** The element's width and height in pixels, and its offset from the parent container or the frame edge. This tells you what space the element occupies, but it does not yet tell you whether those are fixed values or whether the element is intended to stretch.

**Spacing (padding and gap).** If the element uses auto-layout (Figma's flex analog), the inspect panel shows horizontal and vertical padding on the container, and the gap between children. These map directly to CSS `padding` and `gap`. Containers that do not use auto-layout will not show padding and gap in the same way — they will show the raw positional coordinates of the children, and you have to infer spacing from the difference between positions.

**Typography.** For any text element you get: font family, font weight (numerically, like 400 or 700), font size in pixels, line-height (usually expressed as a percentage or a pixel value), and letter-spacing (often in pixels or em-based units). You need all five to reproduce the type faithfully. Missing line-height is one of the most common sources of layout drift, because browsers apply their own default line-height if you don't set one.

**Fills (color and opacity).** The background or fill color of an element, expressed as a hex code or an RGBA value. The inspect panel usually shows both. It also shows the overall opacity of the element separately from any fill opacity — these compound and are not the same thing.

**Border (stroke).** The color, width, and position (inside, outside, or center) of any border. In CSS these become `border-color`, `border-width`, and `box-sizing` considerations.

**Border radius.** Expressed in pixels per corner. The inspect panel often shows individual corner radii. In CSS you can set `border-radius` as a shorthand or set individual corners.

**Shadow.** If the element has a drop shadow or inner shadow, you get the x-offset, y-offset, blur radius, spread radius, and color. These map directly to CSS `box-shadow` values.

**Effects.** Blur effects, blend modes, and similar properties are also visible here. Blend modes are often not reproducible in CSS without caveats, and blur effects may require `backdrop-filter` — flag these when you see them, because they carry browser-support and performance implications.

The key habit: never type a value from memory or visual estimate. Click the element, read the panel, copy the value.

What you write down from that panel looks like this — a plain readout, not a screenshot:

```json
{
  "element": "Primary action button",
  "fill": { "value": "#2563EB", "style": "color/action/primary" },
  "padding": { "top": 12, "right": 20, "bottom": 12, "left": 20, "variable": "space/3, space/5" },
  "typography": {
    "family": "Inter",
    "size": 14,
    "weight": 600,
    "lineHeight": 20,
    "letterSpacing": 0,
    "style": "text/label/md"
  },
  "cornerRadius": 6,
  "effects": []
}
```

Notice which fields carry a name (`style`, `variable`) and which are just numbers with no binding — that split is exactly the "named = system, unnamed = verify" distinction the next section makes explicit.

### Where the system lives versus where ad hoc values hide

Here is the core diagnostic question for every value you extract: is this number attached to a named entity in the design system, or did someone type it directly?

**Styles** are the older design-tool mechanism. A color style is a named swatch — call it "brand/primary/600" — attached to a library. A text style is a named typographic definition — call it "text/heading/xl" — that bundles font family, size, weight, and line-height together. When you click on an element and the inspect panel shows a named style next to a value, that name is your signal: this value is a system decision. In your code, the corresponding color or type style should map to a named token or variable, not a hardcoded hex or pixel value.

**Variables** (called "local variables" or "design tokens" in the panel) are the more recent mechanism. They let designers create a named primitive — "space/4" = 16px, "color/blue/500" = a hex value — and attach those names directly to spacing, color, and sizing fields. When a frame's padding is attached to the variable "space/4," the inspect panel will show you both the resolved value (16px) and the variable name. That variable name is the signal you want: it is the design system's vocabulary, and your code should use a matching variable.

**Ad hoc values** have no name attached. The color is just "#2D3748" with no style reference. The padding is just "13" with no variable binding. These are either intentional one-offs (a unique layout element that the system doesn't govern) or accidents of imprecise editing. Either way, your job is to notice them and flag them. Do not silently treat a magic number as if it were a system value. Either confirm with the designer that it is intentional, or check whether it should map to the nearest scale value.

The practical rule: named = system, unnamed = verify.

### Components versus frames — recognizing the reusable unit

A Figma file contains two fundamentally different kinds of containers.

**Components** are reusable definitions. A component has a master definition somewhere in the file (or in a shared library) and instances placed throughout the designs. In the inspect panel, instances show a component name and a link to the main component. When you see this, you are looking at the design equivalent of a React component — and the signal is that you should not recreate it from scratch in every place it appears. You should build (or find) a single component and reuse it.

**Variants** are the defined set of states or versions a component can take. A button component might have variants for "primary," "secondary," and "ghost," plus separate variants for "default," "hover," "focused," and "disabled." In the design file, these are represented as a component set — a grid of named permutations. In the inspect panel, when you click on an instance, you see which variant properties are active. This is your cue: every variant in the component set corresponds to a visual or behavioral state your code must handle. You are not done when you've built the default state.

**Properties** are the configurable inputs on a component instance — "has icon: true/false," "label: string," "size: small/medium/large." These are the component's public API. Read them as you would read props in a component interface.

**One-off frames** are containers that exist only in this screen, assembled for this layout. They have no component link in the inspect panel. When you see a frame that is clearly a one-off — a unique hero arrangement, a custom splash — treat it as local layout code, not a component to abstract.

The diagnostic question: does the inspect panel show a component name? If yes, build or find a component. If no, it is local structure.

### Layout intent: auto-layout maps to flexbox, constraints map to anchoring

The most consequential thing to read in a spec is not any individual value — it is the layout intent. A frame's values are its static snapshot; the layout rules are what make it work across content lengths and screen widths.

**Auto-layout** is Figma's equivalent of CSS flexbox. When a container uses auto-layout, the inspect panel shows the layout direction (horizontal or vertical), the gap between children, and the padding on the container. It also shows how the container itself resizes: "hug contents" means it shrinks to fit (like `width: fit-content`), "fill container" means it stretches to fill its parent (like `flex: 1`), and "fixed" means it holds a specific dimension regardless of content.

When you see auto-layout, your CSS should use `display: flex`, `flex-direction`, `gap`, and `padding` — not absolute positioning, not hardcoded widths for elements that are meant to stretch. This is where many implementations go wrong: they see a 600px-wide card in the mock and set `width: 600px`, without noticing that the frame is set to "fill container" and is supposed to be fluid.

**Constraints** govern how a child element behaves when its parent resizes. The common constraint values are:

- Left / Top: the element stays anchored to the left or top edge. Its distance from that edge is fixed.
- Right / Bottom: the element stays anchored to the right or bottom edge.
- Left and right (stretch): the element stretches horizontally as the parent widens. This maps to not setting a fixed width and letting the element fill.
- Center: the element stays centered in the parent regardless of parent size.
- Scale: the element scales proportionally with the parent.

For most UI elements you encounter, the most important constraint to notice is whether something is pinned to a side versus whether it is set to stretch. A "fill" horizontal constraint is your signal to avoid a hardcoded pixel width. Missing this is one of the most frequent ways a Figma build breaks at different viewport widths.

**Wrap behavior.** Auto-layout containers can also wrap children when the container is too narrow — analogous to `flex-wrap: wrap`. The inspect panel will show whether wrapping is enabled and what the behavior is. If a component wraps, your flexbox implementation should too.

### The spec is almost always incomplete — accept this early

Here is an honest statement that experienced engineers know and junior engineers discover painfully: a single-screen Figma mock is a happy-path snapshot. It shows:

- One content state (data is present, appropriate length, no errors)
- One locale (English, short strings, LTR text direction)
- One viewport width (the frame's exact dimensions)
- Zero edge cases (no overflow, no loading, no empty state, no permission variants)

What it does not show:

- The hover, focus, active, and disabled states of every interactive element (though these may be in the component variants)
- The loading state while data is fetched
- The empty state when there is no data
- The error state when the fetch fails
- What happens when a user's name is 45 characters long and breaks the layout
- How the screen looks at half the width, or on a phone
- Any RTL language or locale-specific formatting

Your extraction job is to read everything the spec does show, precisely and completely. But alongside that, you should be noting what the spec does not address — not to block the build, but so you can ask or decide before you hit those cases in the browser. We cover this fully in Rung 8 (pushing back on designs) and Rung 6 (building accessible components), but the awareness starts here.

### Other handoff forms: redlines and exported specs

Not every handoff is a live Figma file with dev mode access. You will also encounter:

**Redlines** — static images, usually PNGs or PDFs, with measurement annotations drawn on top. A redline shows arrows and numbers: "16px between the icon and the label," "border-radius: 4px," "font: Inter 14/20." Redlines are slower to read than inspect mode because they require manual transcription, and you cannot click to verify — but they contain the same information if annotated thoroughly. Read every annotation before you start; do not skim.

**PDFs and design exports** — sometimes produced from design tools when a client does not use the same toolchain. These are the lowest fidelity handoff form. Treat them like redlines: annotate the PDF yourself if you can, listing every value you extract, and flag anything that is ambiguous. Pixel values in a PDF can be unreliable if the export resolution is not 1:1.

**Developer-mode links.** Most modern design tools offer a developer mode or inspect view accessible via a browser link, without requiring the full editor. This gives you the same panel values described above, often with copy-to-CSS functionality. Use it. The generated CSS snippets are a useful starting reference, but they are often not production-ready — they may use absolute positioning, inline values, or vendor-prefixed properties you would not write by hand. Treat them as a value-reading aid, not copy-paste code.

The underlying principle across all handoff forms: your goal is a complete list of buildable values extracted from the spec, organized by category, with system values named and ad-hoc values flagged.

---

## The Workflow (copy this)

This is the repeatable procedure for turning a handoff artifact into a build spec. Follow it in order. Skipping steps one and two (identifying the scales before extracting the screen) is the most common mistake: you end up not recognizing system values because you never established what the system is.

**Step 1 — Establish context before touching any specific screen.**

Open the file. Before clicking on any frame, orient yourself. Look for:
- A "foundations" or "tokens" or "styles" page. This is where spacing scales, type scales, and color palettes are usually documented.
- A "components" or "design system" page with the master component set.
- A "typography" or "text styles" section showing the full type scale.
- The color styles or variable definitions (often accessible via the sidebar, not as a page).

If you find these, read them first. Record the spacing scale (the set of values the system uses for padding, gap, and margin), the type scale (the set of text styles), and the color palette (the named colors and their semantic meanings). If you cannot find them, proceed to extraction, but mark every value as potentially ad hoc until proven otherwise.

**Step 2 — Record the scales.**

From what you found in step 1, write down:
- The spacing scale: list the values (8, 16, 24, 32, 48...) and any variable names attached.
- The type scale: list each named text style with its properties (family, weight, size, line-height).
- The color palette: list each named color style or variable with its hex value and semantic meaning if known.

You now have a reference sheet. Every value you extract in step 4 will be checked against this sheet.

**Step 3 — Enumerate the components visible in the target screen.**

Open the target frame (the screen you are building). Click on each distinct interactive or repeated element. Check the inspect panel for a component name. List:
- Component name
- Which variant is active (check the variant properties panel)
- Any visible states that need to exist (derived from component variants you found in step 1, even if only one is shown in this frame)

You now know what components you need to build or source.

**Step 4 — Extract every concrete value from the target screen.**

For every element in the frame — containers, text, icons, images, dividers — extract:
- Dimensions (width, height) and whether they are fixed or fluid (check the constraints and auto-layout resize mode)
- Spacing (padding, gap) from auto-layout panels, or computed from positional differences if no auto-layout
- Typography (family, weight, size, line-height, letter-spacing, color)
- Fill color (hex or RGBA), with style/variable name if present
- Border (color, width, radius)
- Shadow (x, y, blur, spread, color)
- Constraints (what happens when parent resizes)

For each extracted value, cross-reference your scale sheet from step 2. Does it match a scale value? Mark it "system." Does it not match? Mark it "verify" and note the discrepancy.

**Step 5 — Note the layout intent.**

For every container in the frame:
- Is it auto-layout? Record the direction, gap, padding, and whether children hug or fill.
- What are the constraints on each child? Fixed, fill/stretch, or pinned to an edge?
- Are there any responsive annotations in the file (sometimes designers leave notes)?
- Does any container have a max-width or min-width set?

This is what separates a build that works at every width from one that looks right only in the browser at the exact mock dimensions.

**Step 6 — Flag gaps and unknowns.**

Before closing the file, note:
- Any values marked "verify" from step 4
- Any ad hoc values with no system counterpart
- States visible in the component set that are not shown in this frame (you will need to build them anyway)
- Cases the mock does not address (empty state, error, overflow, loading)

Add these as a "questions / flags" section to your build spec.

---

## Produce the Artifact

The output of this workflow is a one-page build spec in this format. Fill every section. Leave no cell blank — write "TBD / ask" if you genuinely cannot determine a value.

```markdown
# Build Spec — [Screen Name]
Source: [Figma file URL or handoff artifact description]
Extracted: [Date]

---

## Scales (from design system)

### Spacing scale
| Variable name (if any) | Resolved value |
|------------------------|----------------|
| space/1                | 4px            |
| space/2                | 8px            |
| space/4                | 16px           |
| space/6                | 24px           |
| space/8                | 32px           |
| (add rows as needed)   |                |

### Type scale
| Style name      | Family | Weight | Size | Line-height | Letter-spacing |
|-----------------|--------|--------|------|-------------|----------------|
| text/heading/xl |        |        |      |             |                |
| text/heading/lg |        |        |      |             |                |
| text/body/md    |        |        |      |             |                |
| text/body/sm    |        |        |      |             |                |
| (add rows)      |        |        |      |             |                |

### Color palette
| Name / variable         | Hex / RGBA | Role / semantic meaning |
|-------------------------|------------|-------------------------|
| color/text/primary      |            |                         |
| color/text/secondary    |            |                         |
| color/surface/default   |            |                         |
| color/brand/primary     |            |                         |
| (add rows)              |            |                         |

---

## Components in this screen

| Component name   | Variant shown in frame         | Other variants to build           |
|------------------|-------------------------------|-----------------------------------|
| Button           | primary / default / md        | secondary, ghost; hover, focus, disabled |
| Input            | default / empty               | filled, error, disabled           |
| (add rows)       |                               |                                   |

---

## Screen: [Name] — Extracted values

### Layout root
- Frame dimensions: [W x H] — fixed or fluid? [answer]
- Background: [color name / hex]
- Max-width: [value or "none"]
- Container type: [auto-layout horizontal / auto-layout vertical / no auto-layout]
  - If auto-layout: direction=[H/V], gap=[value], padding=[T R B L]

### Section / block: [Name, e.g., "Header"]
- Container: auto-layout [direction], gap=[value], padding=[T R B L]
- Width / height constraint: [fixed W=Xpx / fill / hug]
- Background: [value] — system? [yes: variable name / no: flag as ad hoc]

#### Element: [e.g., "Page title"]
- Type: text
- Content: [example content or "[variable]"]
- Text style: [style name] — size=[Xpx], weight=[N], family=[name], line-height=[value], letter-spacing=[value]
- Color: [style/variable name or hex] — system? [yes/no]
- Constraints: [left+right stretch / left pinned / etc.]

#### Element: [e.g., "Primary action button"]
- Type: component instance — Button / primary / default / md
- Width: [fill / fixed Xpx / hug]
- Constraints: [right pinned]
- (Refer to Button component spec for internal values)

(Repeat section/element blocks for every distinct element in the screen)

---

## Constraint / layout behavior summary

| Element             | Horizontal behavior          | Vertical behavior      |
|---------------------|------------------------------|------------------------|
| Page root           | fill viewport, max-width Xpx | hug content            |
| Header              | fill parent                  | fixed 64px             |
| Card container      | fill parent                  | hug content            |
| (add rows)          |                              |                        |

---

## Flags and questions

### Ad hoc values found
| Element    | Property | Value found | Nearest scale value | Action |
|------------|----------|-------------|---------------------|--------|
| Card       | padding  | 13px        | 12px or 16px        | Ask designer: intentional? |

### Missing states / gaps in spec
- [ ] Loading state for [section name]
- [ ] Empty state: what shows when there are no [items]?
- [ ] Error state: what shows when the fetch fails?
- [ ] Overflow: what happens when [element] has 60-char content?
- [ ] Responsive: no mobile frame provided — confirm breakpoint behavior

### Questions for designer
1. [Specific question about an ambiguous value]
2. [Question about a missing state]
```

---

## Pitfalls

**Pitfall 1: Eyeballing instead of inspecting.**
The tell: you look at a gap and think "that's about 16px" without clicking to verify, then write `gap: 16px` — but the actual value is 12px (attached to `space/3`). Over a screen with 20 such estimates, you accumulate a dozen small errors.
Fix: make it a rule that every value in your build spec was read from the inspect panel, not estimated by eye. If you cannot open dev mode, write the value with a "??" flag and verify before coding.

**Pitfall 2: Copying ad hoc values as if they were system values.**
The tell: the inspect panel shows a spacing value of 13px with no variable name attached. You write it into your CSS without question. Later you discover the spacing scale uses multiples of 4 and no 13px value exists — you have introduced a magic number.
Fix: cross-reference every value against the scales you recorded in step 2. Unnamed values get flagged in the "ad hoc values" table and verified before use.

**Pitfall 3: Missing constraints — building a fixed frame.**
The tell: you see a card that is 600px wide in the mock and write `width: 600px`. On a 1440px-wide screen, the card doesn't stretch. On a 375px screen, it overflows.
Fix: check the constraint and auto-layout resize setting for every container. "Fill container" means fluid. Record this explicitly in the "layout behavior summary" table and implement it with flexbox or grid, not fixed widths.

**Pitfall 4: Ignoring components and rebuilding one-offs.**
The tell: you see a button, decide you will just style a `div` to look like the one in the mock, and never notice the component set has five variants including a disabled state and a loading state you will need in two weeks.
Fix: before writing any component code, check whether the element in the frame is a component instance. If it is, find the master component, read all its variants and properties, and build (or import) a proper component that covers all of them.

**Pitfall 5: Treating the one frame as the whole truth.**
The tell: you build precisely what is in the mock. The build passes design review for the happy-path English screen, then breaks the first time a user has a 50-character name, the API returns an empty list, or a colleague switches the locale to Japanese.
Fix: add the "missing states / gaps" section to your build spec before you start coding. Explicitly list the states the mock does not show. Decide (with the designer or alone) what each state should look like, even if that means defaulting to a sensible empty state you design yourself.

**Pitfall 6: Trusting copy-to-CSS snippets as production-ready code.**
The tell: dev mode generates a CSS snippet for a text element that uses `position: absolute`, `top: 47px`, `left: 32px` — you paste it in and the text is pinned to a specific coordinate rather than flowing in the layout.
Fix: use generated snippets only to read values (size, color, shadow). Never paste the positional CSS directly. Rebuild the layout using the layout intent you read from auto-layout and constraints.

---

## Terms used

- **Handoff** — the artifact a designer delivers to engineering as the specification to build from: a Figma file, a redline PDF, an exported image with annotations, or a developer-mode link.

- **Inspect / dev mode** — the panel in a design tool that exposes an element's exact measured properties (dimensions, spacing, color, typography, shadow, radius) so engineers can read precise buildable values without guessing.

- **Style (design tool)** — a saved, named, reusable definition in the design file: a color style bundles a name to a color value; a text style bundles a name to a full typographic definition. Named styles are signals that a value belongs to the system.

- **Variable (design tool)** — a named value defined in the design file's variable or token system (e.g., `space/4 = 16px`, `color/brand/primary = #0057FF`). Variables are the design-tool analog of code tokens. When a property is bound to a variable, the inspect panel shows the variable name alongside the resolved value.

- **Component (design)** — a reusable, master-defined design unit placed as instances throughout the file. The presence of a component link in the inspect panel means: build one component, not repeated one-offs.

- **Variant** — a named permutation of a component covering a distinct state or style (primary, secondary, disabled; default, hover, focused). Every variant visible in the component set is a state your implementation must handle.

- **Property (component)** — a configurable input on a component instance that selects a variant or passes content ("size: sm/md/lg," "has icon: true/false"). Read properties as the component's prop interface.

- **Auto-layout** — the design-tool layout feature that maps directly to CSS flexbox: direction, gap between children, and padding on the container. Auto-layout also controls whether a container hugs its content, fills its parent, or holds a fixed size.

- **Constraints** — rules attached to each child element defining how it repositions or resizes when its parent changes size: pinned to a side (left, right, top, bottom), centered, stretched (fill), or scaled. Constraints determine the responsive behavior of the layout.

- **Redline** — a static annotated design (image or PDF) with measurement callouts marking exact spacing, sizes, and color values. A lower-fidelity handoff form than live dev mode, but containing the same structural information when annotated thoroughly.

- **Magic number** — an off-scale, unnamed hardcoded value (a stray 13px padding) that appears in the inspect panel without a variable binding, signaling an ad hoc edit rather than a system decision.

- **Fidelity** — how exactly a build reproduces the spec's values. High fidelity means values match to the pixel and the overlay of build over mock shows no meaningful drift.

- **Ad hoc value** — a value in the design file that is not attached to any named style or variable. Either an intentional one-off or an accidental deviation; always flag for verification.

- **Component set** — the master grid in a Figma file that displays all variants of a component together, defining the full range of visual states the component can take.

---

## Going Deeper

**Read:**
- If your project has a design system (a Storybook, a tokens file, or a component library), open it alongside the Figma file while you extract. Cross-reference variable names directly — this closes the loop between design vocabulary and code vocabulary before you write a single line.
- Design token specifications and the W3C Design Tokens Community Group format are worth skimming — they describe the data shape that bridges design variables to code, which becomes central at Rung 5.

**Practice:**
- Open any Figma community file (there are hundreds of free UI kits). Pick one screen. Complete the full workflow: record scales in step 1, enumerate components in step 3, extract every value in step 4. Do not start building — just extract. Review your spec: are any values unnamed? Did you record all variants? Did you capture the constraint behavior of every container?
- Repeat with a handoff you did not design — a teammate's file or a public design system. Extraction from an unfamiliar file is harder and more representative of real work.

**Bridge to Rung 4 — Implementing a Static Screen with Fidelity:**
You now know how to read a spec completely. The next rung teaches you what to do with it: how to turn the extracted values into CSS that produces a pixel-faithful build, which layout primitives to reach for (flexbox, grid, normal flow) to mirror the auto-layout and constraints you recorded, and how to treat each extracted value as a contract rather than a suggestion. The build spec you produced in this lesson is the input to Rung 4 — bring it with you.
