# Design for Engineers — Closing the Design-to-Code Gap When You Don't Have a Designer — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and listed roughly alphabetically.

---

- **Accent / brand color**: The primary non-neutral color that carries brand identity and draws the eye to emphasis points. It is typically used sparingly so it retains its signaling power and does not compete with semantic colors.

- **Accessible name**: The label that assistive technology (a screen reader, a voice-control tool) announces for a control when a user encounters it. It comes from visible text, an `aria-label`, a linked `<label>`, or an `alt` attribute — and every interactive element must have one.

- **Alignment**: Whether elements share a common edge or a common axis. Ragged near-misses — where items almost line up but don't — read as careless even when the offset is only a few pixels, because the eye detects the inconsistency instantly.

- **ARIA**: A set of HTML attributes (`role`, `aria-*`) that add roles, states, and properties where native semantics fall short. ARIA is a supplement to native elements, not a replacement — the first rule of ARIA is to use a native element if one exists.

- **Auto-layout**: A layout feature in design tools (Figma's term) that closely mirrors CSS flexbox: you set a direction, a gap between children, and padding inside the container, and items reflow as content changes. Understanding auto-layout makes reading a Figma file dramatically faster.

- **Base unit**: The small number — commonly 4 px or 8 px — that an entire spacing system is built from as integer multiples. Anchoring all gaps and padding to a single base unit is what makes spacing feel rhythmic rather than arbitrary.

- **Blocking vs nice-to-have**: The triage distinction between a defect that must be resolved before a feature ships (a broken state, a contrast failure, a mis-wired token) and one that can be logged and addressed in a follow-up. Every item on a punch list should carry this label so engineers know where to spend time.

- **Breakpoint**: A viewport width at which the layout transitions to a different arrangement. Breakpoints are usually derived from the grid and content needs, not from specific device sizes, and they imply responsive behavior the mock's single frame only partially shows.

- **Build-vs-adopt**: The decision of whether to build a bespoke solution from scratch, compose one on top of accessible primitives, or adopt an off-the-shelf component library or design system. The answer turns on total cost of ownership, not on which option is most technically satisfying.

- **Component (design)**: A reusable design unit in a design tool that has defined variants and configurable properties, as distinct from a one-off frame. Building an implementation from a component tells you there is a full state matrix to handle, not just the one state shown.

- **Component convention**: A default rule applied consistently across all components in a system — a standard corner radius, a consistent border treatment, a fixed elevation level for modals. Conventions are what make components feel like they belong to the same family without requiring per-component negotiation.

- **Constraints**: Rules in a design tool that govern how an element resizes or repositions when its parent changes size — pinned to an edge, filling available space, or stretching. Reading constraints in a Figma file tells you the responsive intent the designer encoded.

- **Contrast**: The difference between two elements — most critically, the luminance difference between text and its background — that drives both readability and emphasis. Low contrast harms legibility; uniform contrast across all elements flattens hierarchy.

- **Contrast ratio**: The mathematically measured luminance difference between foreground and background, expressed as a ratio (e.g., 4.5:1). WCAG defines minimum ratios for normal and large text and for UI components; checking contrast ratio is not optional.

- **Controlled vs uncontrolled**: Whether a component's state is owned and driven by its parent (controlled, via props) or held internally by the component itself (uncontrolled). This matters for accessibility because focus management and announcements must account for who is responsible for state.

- **CSS custom property**: A variable declared in CSS with the `--name` syntax and consumed with `var(--name)`. Custom properties are the standard runtime mechanism for delivering design tokens to the browser and for enabling theme switching without JavaScript overhead.

- **Defaults**: Starting values borrowed from a reputable design system, component library, or established convention rather than derived from zero. Borrowing defaults is the fastest way to look professional when there is no designer; it trades uniqueness for correctness.

- **Deliberate decision vs oversight**: The distinction between a design choice the designer made on purpose and a gap they simply did not consider. Treating every omission as deliberate wastes time; treating every deliberate choice as an oversight creates friction. Good push-back distinguishes the two before raising a concern.

- **Design QA**: A repeatable, structured pass comparing a build against its spec across every visible dimension — spacing, type, color, radius, shadow, states, responsive behavior — to find defects before they ship. Design QA is a gate, not a cleanup.

- **Design system**: A governed, shared vocabulary of tokens, components, patterns, and conventions that a product team uses across their work. A design system is not just a component library; governance — who can change it, what the inclusion bar is — is what makes it a system rather than a folder of files.

- **Design token**: A named, reusable design decision stored as data (a JSON file, a style dictionary) and consumed in code as a variable. Tokens are the bridge between design files and code, making the system's vocabulary explicit and swappable.

- **Design-engineering seam**: The interface between the design function and the engineering function where decisions are translated, drift accumulates, and coherence is either maintained or lost. Owning this seam — with clear contracts, QA gates, and a token source of truth — is the master-level skill of this guide.

- **Deviation**: A build choice that consciously departs from the spec. Deviations should be explicit, agreed between designer and engineer, and documented — a silent deviation is just a defect with a story.

- **Drift**: The accumulated divergence of a build from its spec, caused by many small near-misses compounding over time. Drift is rarely dramatic; it is death by a thousand 1-pixel offsets and wrong shades of gray.

- **Edge case**: An uncommon input or condition — an unusually long string, an empty list, a network failure, a locale with long words — that a design mock rarely shows. Identifying and handling edge cases is one of the core ways engineers add value beyond pixel-perfect reproduction.

- **Elevation**: The apparent depth of a surface, expressed through shadow, used as a component convention to signal layering. A tooltip sits above a card which sits above the page background; elevation makes that hierarchy legible.

- **Empty / error / overflow state**: The non-happy UI states that mocks routinely omit — an empty list, a failed request, text that overflows its container, a count that exceeds what the layout was designed for. Every component that can be in one of these states needs a designed and built answer.

- **Fidelity**: How closely a build reproduces the spec's values. High fidelity means the build overlays on the mock with no meaningful drift in spacing, type, color, or component shape. Fidelity is a contract: every value in the spec is an instruction, not a suggestion.

- **Flexbox**: The CSS layout model for one-dimensional arrangement of items along a main axis. Flexbox controls direction, wrapping, gap between items, and alignment on both axes, and it maps closely to auto-layout in design tools.

- **Focus management**: Deliberately controlling which element receives keyboard focus and ensuring that focus is always visible. When a modal opens, focus moves into it; when a popover closes, focus returns to the trigger. Poor focus management makes keyboard and screen-reader use disorienting.

- **Gap**: The CSS property that sets spacing between flex or grid items without requiring per-item margins. Using `gap` instead of margin hacks is one of the clearest signals that a developer understands modern layout.

- **Governance**: The operating model that keeps a design system coherent over time — who can propose additions, who reviews them, what the bar for inclusion is, and how breaking changes are communicated. Without governance, a design system slowly becomes a collection of one-offs.

- **Grid**: The underlying alignment structure — columns, gutters, and margins — that elements are placed relative to. A grid is not just a developer tool; it is the designer's spatial contract for how content relates to the viewport.

- **Grid (CSS)**: The CSS layout model for two-dimensional arrangement of items into rows and columns. CSS Grid handles the kinds of structural layouts — sidebar/content splits, card grids, form grids — that flexbox handles awkwardly.

- **Gutter**: The consistent gap between columns in a grid, or between laid-out items in a repeated pattern. Gutters are part of the spacing vocabulary and should come from the spacing scale, not be chosen ad hoc.

- **Handoff**: The artifact — a Figma file, a redline PDF, a dev-mode link, a Storybook — that a designer delivers to engineering to build from. The quality of a handoff determines how much guesswork the engineer has to do.

- **Handoff contract**: The agreed definition of what a design must contain before it is considered ready to build: all states mocked, tokens applied, responsive behavior specified, accessibility notes included. A handoff contract makes the seam between design and engineering explicit and auditable.

- **Headless / unstyled primitive**: A component library that ships behavior and accessibility (keyboard handling, ARIA, focus management) but no visual styles, leaving all styling to the implementer. Headless primitives let you build a custom look on a solid accessibility foundation.

- **Inspect / dev mode**: The panel in a design tool (Figma's Dev Mode, the Inspect panel) that exposes an element's exact measured values — size, position, color, type, spacing, radius, shadow — in formats useful for building.

- **Intent (design)**: The underlying goal a design choice serves — the reason a decision was made — as distinct from the specific pixel values that express it. When negotiating a cheaper path, preserving intent is the constraint; the specific values are negotiable.

- **Interaction state**: A distinct visual and behavioral condition of a control: hover, focus-visible, active (pressed), disabled, loading, error, selected, indeterminate. The mock typically shows one state; the build must handle all of them.

- **Keyboard operability**: The requirement that every interactive control can be reached by tabbing and activated by keyboard (Enter, Space, arrow keys) without a mouse. Keyboard operability is both an accessibility floor and a prerequisite for users who rely on keyboard navigation.

- **Letter-spacing**: The uniform tracking applied between characters in a text style. Small adjustments — tightening a headline, loosening all-caps labels — affect perceived fidelity and feel; copying the spec's value exactly matters.

- **Line-height**: The vertical space a line of text occupies, set per text style. Correct line-height is critical for reading rhythm; a value slightly off produces subtle density changes that accumulate into clearly different-feeling text.

- **Magic number**: An unexplained, off-scale hardcoded value — a stray `13px` margin, a `#2a2b2d` color pulled from nowhere — that signals ad-hoc layout rather than systematic decision. Magic numbers are technical debt in the spacing/color system.

- **Mode**: A named axis of variation within a token system, such as light/dark or default/high-contrast/dense. Modes allow one token to have different resolved values in different contexts without changing the token names.

- **Native element**: A standard HTML element — `<button>`, `<a>`, `<input>`, `<select>`, `<label>` — that carries built-in semantics, keyboard behavior, and browser/AT support for free. Using native elements is almost always cheaper and more correct than rebuilding equivalent behavior with `<div>`.

- **Near-miss**: A value that is close to but not equal to the spec — `15px` instead of `16px`, a gray that is almost right but pulled from memory rather than the token. Near-misses are the dominant source of drift because they look correct at a glance.

- **Neutral ramp**: The graduated family of grays — and near-neutral tones — used for text, borders, dividers, and backgrounds. A well-named neutral ramp (gray-100 through gray-900, or similar) is the backbone of a UI's visual structure.

- **Normal flow**: The browser's default layout behavior before flex, grid, or positioning is applied: block elements stack vertically, inline elements flow left-to-right. Understanding normal flow is the baseline from which all layout decisions depart.

- **Off-the-shelf system**: An existing, externally maintained design system or component library — Material UI, Radix UI, Chakra, shadcn/ui — that provides components, tokens, and conventions a team can adopt instead of building their own. The tradeoff is customization cost against build-and-maintain cost.

- **Overlay / pixel diff**: A design QA technique in which the build and the mock are superimposed (or computationally compared pixel-by-pixel) to reveal spatial drift that is invisible to casual inspection. Overlays catch near-misses that eyeballing misses.

- **Pattern**: An established, familiar way to solve a recurring UI problem — a pagination control, a multi-step form, a toast notification — that users already know how to use. Reusing patterns rather than inventing bespoke solutions reduces cognitive load and reduces build cost.

- **prefers-reduced-motion**: A CSS media query that reflects a system-level user preference to reduce or eliminate animation. UIs that honor this preference avoid triggering discomfort for users with vestibular disorders; ignoring it is an accessibility failure.

- **Primitive token**: A raw-value token that names a specific value without assigning it a role — `blue-500`, `space-4`, `radius-sm`. Primitive tokens form the palette; semantic tokens assign meaning from that palette.

- **Property (component)**: A configurable input on a design component that selects a variant or populates content — analogous to a React prop. Reading a component's properties in the design file tells you the full API surface the implementation needs to cover.

- **Proximity / grouping**: A gestalt principle: elements placed close together are perceived as related; elements spaced apart are perceived as separate. Using proximity intentionally — tight spacing inside a group, larger gaps between groups — communicates structure without explicit borders or labels.

- **Punch list**: The ranked, actionable list of defects that a design QA pass produces. A good punch list names each defect precisely (what is wrong, where, by how much), assigns severity, and distinguishes blocking issues from nice-to-haves.

- **Redline**: An annotated static design marked with exact measurements, spacing values, type specs, and color values. Redlines were the standard handoff format before design tools developed live inspect panels; understanding them is still necessary when working from PDFs or older workflows.

- **Regression**: A detail that was built correctly but broke again after a subsequent change — a token value overridden, a style accidentally removed. Regressions are why design QA is a recurring gate, not a one-time check.

- **Responsive / reflow**: The behavior of UI that adapts its layout as the viewport changes width, typically by shifting columns, hiding or collapsing elements, and resizing type. A single design frame implies responsive behavior; engineers must infer and implement it.

- **Role (token)**: The purpose a semantic token serves — text, background, border, interactive, link — independent of the specific color value it resolves to. Role-named tokens are what make theming possible: swapping a theme changes resolved values without touching role names.

- **Role / state (ARIA)**: `role` tells assistive technology what an element is (button, dialog, listbox, alert); ARIA state attributes (`aria-expanded`, `aria-checked`, `aria-disabled`) tell it the element's current condition. Both must be accurate and kept in sync with the visual state.

- **Semantic color**: A color token tied to a meaning — success (green), warning (amber), danger (red), info (blue) — rather than to a surface or decoration. Semantic colors should be consistent across an entire product so the meaning is legible without reading the label.

- **Semantics (HTML)**: The built-in meaning that native HTML elements carry and that browsers, search engines, and assistive technologies rely on. A `<button>` is keyboard-operable and announced as a button by default; a `<div>` styled to look like a button carries none of that meaning.

- **Severity**: The ranking of a design defect by how visible or impactful it is, used to triage the punch list. A wrong primary color token is high severity; a 1 px border-radius discrepancy on a rarely-seen modal is low severity.

- **Solution-shaped feedback**: Raising a design concern together with a proposed alternative rather than just flagging a problem. Solution-shaped feedback makes push-back a collaborative contribution rather than a blocker.

- **Source of truth**: The single authoritative location where a decision lives, from which both design files and code derive their values. When design tokens exist in multiple places without a single source of truth, they inevitably diverge.

- **Spacing rhythm**: The reuse of a small set of gaps so that spacing feels intentional and internally consistent throughout a UI. Rhythm breaks down when magic numbers appear alongside scale values, creating a mix of systematic and ad-hoc spacing.

- **Spacing scale**: The limited, defined set of allowed gap and padding values derived from the base unit as multiples — 4, 8, 12, 16, 24, 32, 48, 64 px, or similar. Using only values from the scale is what produces rhythm; using any value that "looks right" is what destroys it.

- **Spec / mock**: The design artifact that defines what to build — usually a Figma frame or set of frames. A mock is a snapshot; the spec is everything the snapshot implies, including states, responsive behavior, and edge cases.

- **Style (design tool)**: A saved, reusable definition in a design file — a color style, a text style, an effect style — that represents a system-level decision. Styles in the design file are the design-tool analogs of tokens in code; an element using a named style is more trustworthy than one with a raw value.

- **Target size**: The physical or pixel dimensions of a tappable or clickable control. Undersized targets are a usability and accessibility failure, particularly on touch devices; common minimums are 44 × 44 px (iOS HIG) or 48 × 48 dp (Material).

- **Theme object**: A structured data object — in a styling system like Styled System, Stitches, or a custom setup — that maps token names to resolved values and is consumed by components at build or runtime. The theme object is the code-side manifestation of the token system.

- **Theming**: The capability to support multiple visual configurations — light/dark, multiple brands, high-contrast — by swapping token bindings rather than rewriting components. True theming is only possible when components consume semantic tokens rather than hardcoded values.

- **Total cost of ownership**: The full long-run cost of a build decision, including initial build time, ongoing maintenance, onboarding new engineers, and the cost of divergence over time. Off-the-shelf solutions often win on TCO even when they lose on initial flexibility.

- **Type ratio**: The multiplier applied between consecutive sizes in a type scale, often a value from the traditional typographic scale (1.25, 1.333, 1.5, etc.). A consistent ratio is what makes a type scale feel harmonious rather than arbitrary.

- **Type scale**: The limited, defined set of font sizes — and their associated weights and line-heights — used throughout a product. A disciplined type scale, like a spacing scale, is a constraint that produces coherence; using any size that "fits" is what produces visual noise.

- **Variable (design tool)**: A named value defined in a design tool (Figma's Variables feature) that stores colors, numbers, strings, or booleans and can be bound to element properties. Variables are the design file's native analog of design tokens and enable mode switching (light/dark) directly in the design tool.

- **Variant**: A defined, named version of a component — a button's `primary`, `secondary`, `ghost`, and `disabled` forms, or a card's `elevated` and `flat` versions. Each variant in the design file corresponds to a state the implementation must handle explicitly.

- **Visual hierarchy**: The ordering of importance that the eye perceives when scanning a screen, created by differences in size, weight, color, and position. A screen with no hierarchy gives every element equal weight; the user does not know where to look first.

- **WCAG**: The Web Content Accessibility Guidelines — the internationally recognized standard for web accessibility published by the W3C. WCAG defines success criteria organized by level (A, AA, AAA); most products target AA compliance as their minimum floor.

- **z-index**: The CSS property controlling the stacking order of overlapping positioned elements — which one renders on top. In a token system, z-index values are often named (modal, tooltip, dropdown, base) so layering decisions are consistent and not guessed per-element.
