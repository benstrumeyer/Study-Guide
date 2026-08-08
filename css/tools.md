# CSS: Tools

> The staff engineer's instrument panel for layout, cascade, color, and rendering — the browser is your oscilloscope, and most CSS "mysteries" are just readings you haven't looked at yet.

CSS has almost no build-time type checker to catch you. There is no compiler that says "this rule never wins" or "this element is being laid out by the wrong container." The feedback loop lives entirely in the running browser, which means your real tooling is the set of DevTools panels that let you *observe* the computed result and work backward to the rule that produced it. A junior developer edits CSS by guessing and refreshing. A staff engineer reads the machine's own account of what it did — the computed cascade, the layout overlay, the paint flash, the flame chart — and stops guessing.

Everything below is browser-native (Chrome/Edge DevTools and Firefox DevTools, which have diverged into genuinely different strengths) plus a couple of ecosystem tools for the token layers ([L09](./lessons/L09-token-pipeline.md), [L10](./lessons/L10-multi-brand-tokens.md)). None of it requires a CLI for the layout/render work — the "instruments" here are inspector panes, not commands.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Elements → Styles pane** | "Which rule won, and why did the others lose?" | Any cascade/specificity conflict; a property that "won't apply" ([L01](./lessons/L01-box-model-flexbox.md), [L03](./lessons/L03-custom-props-theming.md)) |
| **Elements → Computed pane** | "What is the *final* value, and which rule set it?" | When you don't care about the fight, only the outcome — inherited values, resolved `var()` chains ([L09](./lessons/L09-token-pipeline.md)) |
| **Layout pane (Grid/Flex overlays)** | "Where are the track lines, gaps, and item boundaries *actually*?" | Any grid or flex layout that isn't landing where you expect ([L01](./lessons/L01-box-model-flexbox.md), [L02](./lessons/L02-grid-layout.md)) |
| **Container-query badges / element badges** | "Is this element actually a query container? Is it scrollable/flex?" | Container queries silently not firing ([L04](./lessons/L04-container-queries.md)) |
| **Rendering drawer (Paint Flashing, Layer Borders, Layout Shift Regions)** | "What is repainting, what got its own layer, what's shifting?" | Jank, scroll cost, unexplained CLS ([L05](./lessons/L05-flip-list-animation.md), [L08](./lessons/L08-rendering-jank-lab.md)) |
| **Layers panel** | "How many compositor layers exist and why?" | `will-change` audits, GPU-memory bloat, morph animations ([L05](./lessons/L05-flip-list-animation.md), [L07](./lessons/L07-view-transitions.md)) |
| **Performance panel** | "Where did the frame time go — Scripting, Layout, Paint, or Composite?" | Proving an animation is compositor-only; catching forced synchronous layout ([L08](./lessons/L08-rendering-jank-lab.md)) |
| **Animations panel** | "What is animating, over what duration/easing, and can I scrub it?" | Debugging timing, view transitions, FLIP plays ([L05](./lessons/L05-flip-list-animation.md), [L07](./lessons/L07-view-transitions.md)) |
| **Color picker (in Styles) + `@supports`** | "Is this color in gamut? What's the fallback path?" | OKLCH palettes, wide-gamut, feature detection ([L06](./lessons/L06-oklch-color-system.md)) |
| **Style Dictionary (+ Playground)** | "What does one token source emit for every platform?" | The token build pipeline; multi-brand distribution ([L10](./lessons/L10-multi-brand-tokens.md)) |
| **caniuse + `@supports`** | "Can I ship this feature raw, or do I need a fallback?" | Before adopting anything newer than ~2 years old ([L04](./lessons/L04-container-queries.md), [L06](./lessons/L06-oklch-color-system.md), [L07](./lessons/L07-view-transitions.md)) |

## Core tools, deeply

### The Styles pane (the cascade, made visible)

**What it is.** The right-hand list in the Elements panel showing every rule that matches the selected element, top to bottom in winning order, with overridden declarations struck through.

**How a staff engineer actually uses it.** The tutorial move is "edit a value and watch it change." The real move is reading the *strikethroughs*. Every crossed-out declaration is a rule that matched but lost — and the reason it lost is the whole story of your bug. When a class "isn't working," you don't add `!important`; you find your declaration struck through, hover the winning rule, and read its selector. Nine times out of ten it's a stray ID or a more specific selector you forgot about ([L01](./lessons/L01-box-model-flexbox.md)). The pane also resolves the cascade-layer order from [L03](./lessons/L03-custom-props-theming.md): rules are grouped by `@layer`, and you can see an unlayered rule sitting above a layered one even though it's less specific — which is exactly the behavior that confuses people until they see it laid out.

**One power move.** Toggle the element-state checkboxes (`:hover`, `:focus`, `:active`, `:focus-within`) to force a pseudo-state and inspect it without contorting your hands on the trackpad. This is the only sane way to debug a hover style that flickers or a focus ring that's wrong — you freeze the state and read the cascade at your leisure.

**Its blind spot.** The Styles pane shows you *authored* rules and their specificity, but it does not compute *layout*. It will happily show you `width: 100%` winning cleanly while the element renders 40px wide because a `minmax(0,1fr)` grid track or a flex-shrink is overriding the geometry ([L02](./lessons/L02-grid-layout.md)). Specificity questions live here; sizing questions live in the Layout pane.

### The Computed pane (the final answer)

**What it is.** A flat list of every property's *resolved* value after the cascade, inheritance, and `var()` substitution have all run.

**How a staff engineer actually uses it.** When you stop caring *why* and just need to know *what*, this is faster than the Styles pane. Its killer feature is that expanding a property reveals the exact rule that set it — so a custom-property chain like `--btn-bg → --color-brand → --primitive-primary500 → #6366f1` ([L09](./lessons/L09-token-pipeline.md)) can be walked all the way down to the literal hex. When a token reskin "silently breaks in exactly one place," this pane is where you catch a component that grabbed a *primitive* directly instead of a semantic alias — the resolved value won't move when you swap the brand.

**One power move.** Filter the Computed list and check "Show all" to see inherited values with their source element. This instantly answers "where is this element getting its `color`/`font`/`--brand` from?" — it names the ancestor that set the inherited value, which is the fastest way to debug an inheritance surprise.

**Its blind spot.** It flattens the fight into a single number, so it hides *near-misses* — the rule that lost by one point of specificity, the `!important` that's one refactor away from biting you. For conflict archaeology you still need the Styles pane's strikethroughs.

### The Layout pane and grid/flex overlays

**What it is.** A dedicated pane that lists every grid and flex container on the page with a checkbox to overlay its structure: numbered grid lines, named areas, track sizes, gap regions, and (Firefox especially) flex item basis/grow/shrink annotations.

**How a staff engineer actually uses it.** The overlay turns [L02](./lessons/L02-grid-layout.md)'s invisible coordinate system into something you can see. The classic `minmax(0, 1fr)` overflow bug — a wide `<pre>` or image forcing a track wider than its share — is obvious the instant you enable the overlay and watch one track balloon past its siblings. For `grid-template-areas`, the overlay prints the area names directly on the cells, so a mismatched row-string length (the malformed-syntax case) shows up as areas that don't tile the way your ASCII art implied. Firefox's flexbox inspector additionally shows *why* an item is the size it is — base size vs. flexed size vs. clamped by min-content — which is the single best tool for the "`flex: 1` isn't sharing space evenly" confusion.

**One power move.** Turn on line-number and area-name labels together, then edit `grid-template-columns` live in the Styles pane and watch the overlay re-tile in real time. You're using the overlay as a WYSIWYG editor for track math instead of counting `fr` units in your head.

**Its blind spot.** It shows the *result* of layout, not the *containment* that constrains it. A container query that won't fire ([L04](./lessons/L04-container-queries.md)) looks fine here — the layout is valid; the problem is that `container-type` was never declared, which is a badge/Computed concern, not a layout-overlay one.

### The Rendering drawer (Paint Flashing, Layer Borders, Layout Shift Regions)

**What it is.** A set of live visual overlays: **Paint Flashing** tints any region the browser repaints in green; **Layer Borders** draws the boundary of every compositor layer; **Layout Shift Regions** flashes areas that moved and counted against CLS.

**How a staff engineer actually uses it.** This is your first, cheapest jank probe ([L08](./lessons/L08-rendering-jank-lab.md)) — no recording, no flame chart, just turn on Paint Flashing and *use the page*. If scrolling lights up the whole viewport green, something is repainting on scroll (a `background-attachment: fixed`, an unpromoted animation, a `box-shadow` on a moving element). If a `transform`/`opacity` animation from [L05](./lessons/L05-flip-list-animation.md) is done right, the animating element does **not** flash green — that's your proof it's compositor-only before you ever open the Performance panel. Layout Shift Regions is how you catch the invisible culprit behind a bad CLS score: an image without dimensions, a late-loading font, an injected banner shoving content down.

**One power move.** Run Paint Flashing while toggling a suspected fix. Add `will-change: transform` (or `isolation: isolate`, or move an animation from `top` to `transform`) and watch the green disappear. You've turned a subjective "feels smoother" into an observable "stopped repainting."

**Its blind spot.** Paint flashing tells you *that* something repaints, not *how expensive* the paint is or whether the real cost is Scripting (a runtime CSS-in-JS injecting styles, [L08](./lessons/L08-rendering-jank-lab.md)). Green regions rank nothing. For cost and attribution you graduate to the Performance panel.

### The Performance panel (the frame-time truth)

**What it is.** A recorder that captures a timeline of the main thread and compositor, broken into the pipeline stages from [L08](./lessons/L08-rendering-jank-lab.md): Scripting (yellow/purple), Rendering/Layout (purple), Painting (green), and compositor work.

**How a staff engineer actually uses it.** Two signatures matter more than anything else. First, the **purple "Recalculate Style / Layout" spikes interleaved with yellow Scripting** — that's layout thrash ([L08](./lessons/L08-rendering-jank-lab.md)): a loop reading `offsetWidth` then writing `style.width`, forcing a synchronous flush every iteration. The panel literally flags forced reflows with a warning triangle and a link to the offending line. Second, during an animation you want to see **only compositor work and no Layout/Paint entries mid-animation** — that's the pass/fail test for a FLIP or view-transition implementation ([L05](./lessons/L05-flip-list-animation.md), [L07](./lessons/L07-view-transitions.md)). If Layout shows up on every frame, your "transform" animation is secretly animating geometry.

**One power move.** Record a short interaction, then use the "Summary" donut and the bottom-up call tree to attribute time to a *function* and a *reason*. When zero-runtime vs. runtime CSS-in-JS is the question ([L08](./lessons/L08-rendering-jank-lab.md)), the runtime cost shows up as fat purple Scripting segments inside the style-injection library's frames — proof, not vibes.

**Its blind spot.** It's a *sampling* recorder of one session on your fast dev machine. It won't reproduce a jank that only appears on a low-end phone or under thermal throttling, and it won't tell you about layouts that are fine at 60fps but shift on real users' slow networks. Field data (CrUX/RUM) covers what the lab can't.

### The color picker + `@supports` (gamut and fallback)

**What it is.** The inline swatch in the Styles pane opens a color picker that can display and convert between formats (hex, HSL, and modern spaces including OKLCH in current Chrome/Firefox), and often shows a gamut boundary line indicating where a color exceeds sRGB.

**How a staff engineer actually uses it.** For [L06](./lessons/L06-oklch-color-system.md), the picker is how you *feel* OKLCH's uniformity: hold L and C, rotate hue, and watch the swatch stay equally bright — the thing HSL can't do. The gamut indicator warns you when an `oklch()` value reaches into P3 and will clip or shift on sRGB displays, which is your cue to either clamp chroma or accept the wide-gamut behavior deliberately. Feature detection is not a DevTools panel but a *code* tool you pair with it: `@supports (color: oklch(0 0 0)) { ... }` with an HSL fallback in the `@supports not` block is the discipline that lets you ship OKLCH without breaking older Safari/Edge.

**One power move.** Author the fallback and the enhancement as adjacent `@supports` blocks, then toggle the OKLCH declaration off in the Styles pane to *see* the fallback render live in the same browser — you verify both branches without launching a second browser.

**Its blind spot.** The picker shows one color's gamut, not *perceptual relationships across a scale*. Whether your 10-shade ramp has even lightness steps ([L06](./lessons/L06-oklch-color-system.md)) is something you judge by building the ramp and eyeballing it, not something the single-swatch picker computes for you.

### Style Dictionary and its Playground (the token build)

**What it is.** The open-source build tool ([L10](./lessons/L10-multi-brand-tokens.md)) that reads one token source (JSON/YAML, increasingly the W3C Design Token Community Group `$value`/`$type` format) and applies transforms + format templates to emit per-platform files: CSS custom properties, a JS/RN object, iOS Swift, Android XML. The Playground is the browser sandbox that previews every output shape from pasted token JSON with no local build.

**How a staff engineer actually uses it.** The tool *is* the enforcement mechanism for [L09](./lessons/L09-token-pipeline.md)'s three-tier rule. You never hand-edit the generated `:root { … }`; you edit the primitive layer of the source and let CI run the build. The Playground is where you sanity-check a token restructure — paste the JSON, confirm the semantic and component names stay identical across brands while only primitives differ, and catch a component that referenced a primitive before it ever reaches a real platform.

**One power move.** Wire `style-dictionary build` into CI as a required step that commits or publishes the generated files, and add a check that fails the PR if the generated output drifts from the committed output. Now "someone hand-edited the compiled CSS" becomes a red build instead of a mystery reskin bug.

**Its blind spot.** It guarantees the token *names and structure* are consistent across platforms; it does not guarantee the *values look right* on each platform's rendering stack. A radius that reads "sharp" on web can read differently once Android rounds it — visual QA against real previews (Storybook per brand) is still on you.

## Choosing under pressure

- **"My style isn't applying."** Styles pane first — find your declaration struck through and read the winning selector. Don't touch the Layout pane; this is a cascade fight ([L01](./lessons/L01-box-model-flexbox.md), [L03](./lessons/L03-custom-props-theming.md)), not a geometry problem. Reach for `!important` only after you've confirmed it's not a stray ID or an `@layer` ordering issue you can fix structurally.
- **"The layout is the wrong size / overflowing."** Layout pane and the grid/flex overlay first. The Styles pane will lie to you here (`width: 100%` wins cleanly while the box renders wrong). Look for `minmax(0,1fr)` needs, flex-shrink, or a track blown out by an intrinsic-width child ([L02](./lessons/L02-grid-layout.md)).
- **"It's janky / scrolling stutters."** Rendering drawer → Paint Flashing first (free, instant), *then* Performance panel if the flash doesn't explain it. Paint flashing localizes *where*; the flame chart attributes *cost* and catches the forced-synchronous-layout signature ([L08](./lessons/L08-rendering-jank-lab.md)).
- **"My animation isn't smooth / this component won't morph."** Performance panel to confirm compositor-only (no Layout/Paint mid-animation), Layers panel to confirm the element got its own layer, Animations panel to scrub the timing ([L05](./lessons/L05-flip-list-animation.md), [L07](./lessons/L07-view-transitions.md)). For view transitions specifically, first check that `view-transition-name` is *unique this frame* — a duplicate silently skips the group.

## Setup that pays rent

The staff move is instrumenting *before* the incident, because the panel you didn't configure is the reading you don't have when the page is on fire.

- **Global `box-sizing: border-box`.** `*, *::before, *::after { box-sizing: border-box }` at the top of your reset removes an entire category of "why is this box bigger than I typed" confusion before it can ever start ([L01](./lessons/L01-box-model-flexbox.md)). It's not a debugging tool; it's a debugging *prevention* tool.
- **Cascade layers declared up front.** Declare `@layer reset, tokens, base, components, utilities;` (or your house order) once, at the top, before any rules. Deciding layer priority *before* the override war means you never fight specificity in an incident — you move a rule to a higher layer ([L03](./lessons/L03-custom-props-theming.md), [L09](./lessons/L09-token-pipeline.md)). Retrofitting layers under pressure is miserable; declaring them early is one line.
- **The three-tier token structure from day one.** Even a solo project benefits from primitive → semantic → component ([L09](./lessons/L09-token-pipeline.md)). The moment you need dark mode or a second brand, the reskin is a primitive-layer swap instead of a find-and-replace across the codebase. The cost of adding the indirection later is touching every component; the cost of having it early is a few extra `var()` hops.
- **`@supports` fallbacks committed alongside the enhancement.** For anything newer than ~2 years (OKLCH, container queries where you support old browsers, view transitions), write the fallback *when you write the feature*, not after a bug report ([L04](./lessons/L04-container-queries.md), [L06](./lessons/L06-oklch-color-system.md), [L07](./lessons/L07-view-transitions.md)). Progressive enhancement is a habit, not a patch — author view-transition callbacks so they run correctly with or without the wrapper.
- **`style-dictionary build` in CI, generated files never hand-edited.** Make the pipeline the only path from token source to platform output ([L10](./lessons/L10-multi-brand-tokens.md)). If the generated files can drift, they will, and the drift surfaces as a reskin that breaks in exactly one place — the worst kind of bug to hunt after the fact.

## See also

- [tools.md](./tools.md) — you are here
- [high-level-lesson.md](./high-level-lesson.md) — the 10-level CSS ladder and its shared vocabulary (this guide has no separate `concepts.md`; the high-level lesson is the concept spine)
- [documentation.md](./documentation.md) — the condensed reference mirroring the lesson scope
- [debug.md](./debug.md) — the staff-level debugging playbook for this domain
- Sibling guides: [../web-performance/_index.md](../web-performance/_index.md) · [../browser-rendering-pipeline/_index.md](../browser-rendering-pipeline/_index.md) · [../design-systems/_index.md](../design-systems/_index.md) · [../interface-craft/_index.md](../interface-craft/_index.md)
