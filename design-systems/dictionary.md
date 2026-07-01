# Design Systems — Building and Running the Single Source of Truth for UI — Dictionary

Every term used across the ten-rung ladder, defined in plain English and ordered roughly alphabetically so you can look up an unfamiliar word mid-lesson without losing your place.

---

- **Accessibility (a11y)** — The property of being usable by people with disabilities, including those who rely on screen readers, keyboard navigation, or other assistive technology. Baking a11y into system components means every product team that consumes the system inherits correct behavior without extra effort.

- **Accessibility gate** — An automated or manual accessibility check wired into the test or review pipeline that blocks a release when a regression is detected. Gates convert a11y from a best-effort aspiration into an enforced constraint.

- **Aliasing** — Pointing one token at another — specifically, binding a semantic token to a primitive token — so that re-skinning a product means rebinding aliases rather than touching components or hardcoded values. It is the mechanism that makes theming tractable.

- **API reference** — The auto-generated documentation listing a component's props, their types, default values, and accepted variants. Because it is generated from the source, it cannot drift from the implementation the way hand-written docs can.

- **ARIA** — Accessibility attributes (roles, properties, and states from the WAI-ARIA specification) added to HTML only where native element semantics genuinely fall short. Overusing ARIA — adding it where a plain `<button>` would suffice — creates more confusion for assistive technology than it resolves.

- **Authoritative direction** — The documented decision of which side — design tool or codebase — is the canonical source of truth that the sync pipeline propagates from. Without a declared authoritative direction, conflicts between Figma and code have no clear resolution rule.

- **Breaking change** — A change to the system's public API (a renamed token, a removed prop, a restructured component) that requires every consuming team to update their code before they can upgrade. In a design system, breaking changes ripple across every product at once, making migration tooling and clear communication essential.

- **Build-time theming** — Generating separate per-theme style artifacts at build time rather than swapping values at runtime. Each artifact is lean, but the total bundle count multiplies by the number of themes, and switching themes requires a page reload or a different URL.

- **Build-vs-buy** — The per-layer decision to adopt an existing off-the-shelf system or headless primitive library, build on top of headless primitives with custom styling, or own the full stack from scratch. The right answer differs by layer (token pipeline, primitives, component logic, documentation) and by team capacity.

- **Bypass** — When product teams route around the system — hand-rolling a button rather than importing the system's — rather than consuming it. Bypass is a diagnostic signal: it reveals friction, gaps in coverage, or eroded trust that the system team needs to address.

- **Changelog** — The human-readable record of what changed in each release, organized by version, so consumers can quickly decide whether and how to upgrade. A good changelog distinguishes bug fixes, new features, and breaking changes explicitly.

- **Centralized governance** — A governance model in which a dedicated design-system team is the sole owner and decider for changes to the system. Centralized governance gives the system a clear identity and high standards but can become a bottleneck as the org scales.

- **Codemod** — An automated script that rewrites source code to migrate consumers across a breaking change — renaming a prop, updating an import path, or swapping a deprecated token. Codemods lower the activation energy for upgrades and are the difference between a painful migration and a nearly-invisible one.

- **Color ramp** — A graduated scale of a single hue (for example, blue-100 through blue-900) used as primitive color values. Ramps give the semantic layer a consistent, predictable palette to alias into roles.

- **Component API** — The public prop surface of a component — its variant, size, state, and slot props — that maps to token-driven styles while hiding implementation internals. A well-designed API is narrow, composable, and stable across minor releases.

- **Component token** — The optional third tier of token, scoped to a specific component (for example, `button-background-primary`), that points at a semantic token. Component tokens let overrides stay surgical without editing shared semantic values.

- **Composition** — A component built by combining primitive components, such as a Card assembled from Box, Text, and Image. Composition keeps primitives focused while enabling richer patterns without deep coupling.

- **Contrast ratio** — The measured luminance difference between a foreground color and its background, governed by WCAG thresholds. Managing contrast through token pairings — so semantic tokens only pair colors that meet the required ratio — prevents violations from reaching production.

- **Contribution process** — The defined workflow and review roles by which external additions and changes enter the system: how a request is submitted, who reviews it, what bar it must clear, and how it is merged and released. A well-documented process turns the system into a collaborative platform rather than a black box.

- **Controlled vs. uncontrolled** — Whether a component's internal state (open/closed, selected value) is owned and driven by the consumer (controlled) or managed internally by the component with an optional callback (uncontrolled). This is an explicit API decision that affects how consumers integrate the component and must be documented clearly.

- **CSS custom properties** — Native CSS variables (declared as `--token-name: value`) that are the common runtime mechanism for delivering and swapping design token values on the web. Because browsers resolve them at paint time, swapping a value on a root element instantly re-themes every element that references it.

- **Deprecation** — The staged path by which a component or token is marked obsolete, consumers are directed to the replacement, and the old artifact is eventually removed after a documented migration window. Skipping formal deprecation causes silent breakage.

- **Design system** — The contract binding design tokens, components, documentation, and governance into one coherent source of truth for UI, spanning both the design tool and the codebase. Its job is to prevent drift and let teams move faster without making independent, inconsistent decisions.

- **Design token** — A named design decision — a color, a spacing increment, a shadow — stored as platform-agnostic data rather than a hardcoded value, so one source can feed every platform (web, iOS, Android, email). The name carries intent; the value is an implementation detail.

- **Design-to-code handoff** — The tooling and process that translate a designer's intent into code-aligned output and surface mismatches before they become production drift. Modern handoff reduces manual redline inspection and can be partially automated when Figma variables map directly to code tokens.

- **Distribution strategy** — How the system is packaged and delivered to consumers: a single monolithic package, per-component packages, an internal npm registry, or a versioned CDN artifact. The strategy determines upgrade ergonomics, bundle granularity, and how easy it is for teams to stay current.

- **Documentation co-location** — Keeping a component's documentation beside its source code (generated where possible) so the docs cannot drift from the implementation. Co-location also makes contributing to docs as natural as contributing to code.

- **Drift** — The slow divergence between design intent and shipped code, or between two teams solving the same problem differently. Drift is the core failure mode a design system exists to prevent; left unchecked, it compounds into inconsistency that erodes user trust and multiplies maintenance cost.

- **Elevation** — The visual depth of a surface, expressed through shadow tokens. Elevation tokens standardize how depth is communicated across a UI and make it possible to adjust the system's entire shadow language in one place.

- **Federated governance** — A governance model in which product teams can contribute to the system under shared standards and review, rather than routing all changes through a central team. Federated governance scales with org size but requires a well-defined contribution process and inclusion bar to maintain coherence.

- **Figma–code parity** — The maintained equilibrium in which the design tool and the codebase render the same tokens, components, and variants with the same names. Parity is not a one-time state; it is an ongoing property maintained by sync tooling and drift detection.

- **Figma variables/styles** — Figma's built-in mechanisms for holding token values (variables for raw values, styles for composite properties like text styles and effects) so the design tool can share one token model with the codebase. Variables introduced a structured, aliasable token layer within Figma.

- **Flash-of-wrong-theme** — The brief visible render of the incorrect theme on first page paint — most pronounced under server-side rendering — before the correct theme is applied client-side. It is prevented by inlining the theme-detection script before the first render or by embedding the correct theme class server-side.

- **Focus management** — Deliberately controlling where keyboard focus moves, especially when overlays open, menus expand, or dialogs appear. Correct focus management is essential for keyboard and screen-reader users; system components that handle it correctly give every product the behavior for free.

- **Governance** — The operating model defining who can propose changes to the system, how those changes are reviewed and approved, and what standards they must meet. Governance is what keeps the system a coherent whole rather than a communal dumping ground.

- **Headless (unstyled) primitive** — A component that supplies correct behavior, accessibility semantics, and keyboard interactions with no visual styling applied, intended to be wrapped by a thin styled layer. Headless primitives let teams own visual identity while avoiding the hard work of getting interactions and a11y right.

- **Inclusion bar** — The standard a request must clear before it becomes a system component rather than a product-local one — typically requiring evidence that the pattern is needed in multiple places and cannot be composed from existing primitives. The inclusion bar protects the system from becoming a collection of one-off snowflakes.

- **Interaction state** — A visual state a component must render correctly: hover, focus, focus-visible, active, disabled, and loading at minimum. System components must handle every state explicitly; leaving states unspecified creates a patchwork of ad-hoc overrides across products.

- **Migration guide** — Human-readable instructions — ideally accompanied by a codemod — for moving consumers from an old version of the system to a new one across a breaking change. A thorough migration guide is the difference between an upgrade that teams defer indefinitely and one they do in an afternoon.

- **Mode** — A variant within a theme, such as light vs. dark, high-contrast, or density (comfortable vs. compact). Modes swap only the semantic-alias bindings relevant to that axis while leaving other aliases and all components untouched.

- **Motion tokens** — Duration and easing values stored as tokens so animation timing is consistent across the system and can encode the reduced-motion preference by mapping to near-zero durations when the user opts out.

- **Pattern** — A reusable solution that combines multiple components into a common UI flow — a confirmation dialog, an empty state, a form validation summary. Patterns live above components in the hierarchy and codify the "how do we do this" decisions that would otherwise be solved differently by every team.

- **Primitive component** — An atomic, single-responsibility component — Button, Input, Checkbox, Badge — that is the building block for composition. Primitives expose a clean API, are fully accessible, and carry no business logic.

- **Primitive token (global token)** — The raw, value-named tier of tokens (blue-500, space-200, radius-sm) forming a flat, exhaustive palette of colors, type, spacing, radii, and elevation. Primitive tokens are named for what they are, not what they mean; they are never used directly in components.

- **Reduced motion** — The user preference (exposed via the `prefers-reduced-motion` media query) to minimize animation, respected in the system by routing motion tokens through a mapping that substitutes near-zero durations when the preference is active.

- **Runtime theming** — Swapping CSS custom property values at a root element so one built bundle serves every theme and switching is instantaneous without a page reload. Runtime theming costs a small amount of extra CSS in the bundle but maximizes flexibility and supports user-selectable themes.

- **Semantic token (alias token)** — A token named for its role rather than its value — `color-background-danger`, `space-inset-form` — that points at a primitive. Semantic tokens are the seam along which theming happens: rebinding a semantic alias to a different primitive changes a theme without touching any component.

- **Semantic versioning (semver)** — The major.minor.patch versioning scheme where patch releases fix bugs, minor releases add backward-compatible features, and major releases contain breaking changes. In a design system, semver gives consuming teams a clear signal about the cost of upgrading.

- **Semantics (native)** — Using the correct HTML element for a UI control — `<button>` for buttons, `<nav>` for navigation, `<h1>`–`<h6>` for headings — so assistive technology understands the component's purpose before any ARIA is considered. Native semantics are always preferred over ARIA when an appropriate element exists.

- **Spacing scale** — The set of spacing increments defined as tokens, often named numerically (space-100, space-200, space-400) or with t-shirt sizes, used for margins, padding, and gaps throughout the UI. A consistent spacing scale prevents the "pixel-pushing" that produces layouts with dozens of unique spacing values.

- **Storybook** — A widely used tool for developing and documenting components in isolation with live, interactive examples, controls for props, and addon support for accessibility and viewport testing. Storybook is often the primary surface consumers interact with when exploring the system.

- **Style Dictionary** — An open-source token transformation tool (described here qualitatively) that reads a structured token source and generates per-platform outputs: CSS custom properties, iOS Swift constants, Android XML, JSON, and others. It is one common choice for the token-transformation layer.

- **Sunset** — The deliberate decision to retire, re-platform, or merge a design system whose original constraints no longer hold — the org has outgrown it, the technology stack has shifted, or a consolidation is more cost-effective than maintenance. Sunsetting is a product decision that requires the same care as launching.

- **Target size** — The minimum interactive area for a touch or click control, enforced through spacing and sizing tokens to meet accessibility thresholds. Small targets create errors for users with motor impairments; the system absorbs this concern so product teams don't have to re-litigate it.

- **Theme** — A brand or product skin implemented as a set of semantic-alias rebindings — pointing `color-background-primary` at a different primitive — while leaving primitives and components completely untouched. Themes enable multi-brand or white-label products without forking the component library.

- **Three-tier token architecture** — The structure primitive → semantic → component that separates raw values from role-based meaning from component-scoped overrides. The three tiers give teams the right knobs at the right altitude: ramp edits in primitives, re-theming in semantics, surgical tweaks in component tokens.

- **Token transformation** — The process of converting a structured, platform-agnostic token source into per-platform output formats — CSS custom properties for web, Swift constants for iOS, XML for Android. Tools like Style Dictionary automate this step so one token file becomes the input for every platform.

- **Total cost of ownership (TCO)** — The full lifetime cost of a system layer, including initial build, ongoing governance, accessibility maintenance, documentation upkeep, and the cost of drift if the layer is abandoned. TCO is the correct frame for build-vs-buy decisions; initial build cost is rarely the dominant factor.

- **Type scale** — The set of font sizes, along with related line-heights and font-weights, defined as tokens. A systematic type scale prevents the proliferation of one-off font sizes and keeps typographic rhythm consistent across the product surface.

- **Usage guidelines** — The do/don't and when-to-use documentation that tells a consumer how to apply a component correctly — which variant fits which context, what to avoid, what common mistakes look like. Guidelines require human judgment to write and are the hardest part of documentation to keep current.

- **Value story** — The evidence-backed narrative — adoption rates, engineering hours saved, a11y coverage, consistency metrics — that justifies the design system's funding and headcount to leadership. Without a value story, the system is perpetually at risk of being de-prioritized.

- **Variant** — A named visual or behavioral version of a component, such as `variant="primary"` vs. `variant="secondary"`, or `size="sm"` vs. `size="lg"`. Variants should be modeled exhaustively and declaratively — through a variants engine — rather than assembled from a sprawl of unrelated boolean props.

- **Variants engine** — A mapping layer (whether a library like class-variance-authority, a CSS-in-JS recipe, or a framework equivalent) that declares the complete, exhaustive relationship between a component's props and its resulting styles. A variants engine makes it impossible to accidentally render an undefined state.

- **WCAG** — The Web Content Accessibility Guidelines, a set of internationally recognized success criteria for web accessibility covering color contrast, focus visibility, target size, text alternatives, and more. System components are held accountable to WCAG criteria so that products consuming the system inherit compliance.
