# Design Systems — Building and Running the Single Source of Truth for UI

## Concepts Ladder

A design system is easy to start and brutally hard to keep alive. Anyone can publish a Button component and a color palette; the systems that survive are the ones engineered so that a designer's decision in Figma and an engineer's output in the browser stay the same decision, expressed twice, for years. This ladder climbs from naming the parts, to building the token foundation, to layering semantics and theming on top, to shipping real components with docs and accessibility, to keeping design and code in sync, and finally to governing and running the whole thing as a product that has to justify its budget. Each rung depends on the ones beneath it: you cannot theme without a semantic layer, and you cannot govern what you have not documented.

---

## Rung 1 — [Beginner] What a Design System Actually Is

**Cluster: The contract, not the component library**

People say "design system" to mean a Figma file, a component library, a style guide, or a CSS framework — and the confusion is the first thing to clear up. A design system is the *contract* that binds all of those together: a shared set of named design decisions plus the components that implement them plus the documentation that explains them plus the governance that keeps them coherent as the product and the team change. Its reason for existing is to prevent drift — the slow divergence between what design intends and what engineering ships, and between what one team builds and what another team builds for the same problem.

The layered mental model orients everything that follows: foundations (tokens), primitives (the atomic components), compositions and patterns (how primitives combine), documentation (where consumers learn), and governance (how it evolves). A UI kit gives you the middle layer only; a brand guideline gives you intent with no implementation; a CSS framework gives you someone else's opinions. A design system is the thing that makes a hundred screens built by four teams look and behave as if one careful person built them.

**Handle:** A one-page anatomy of a real or chosen design system, labeling each layer (tokens → primitives → compositions → patterns → docs → governance) and naming the specific drift each layer prevents.

---

## Rung 2 — [Beginner] Design Tokens: The Primitive Layer

**Cluster: Design decisions stored as data**

A design token is a named design decision stored as data instead of baked into code — `space-4` instead of `16px` scattered across two hundred files. The problem tokens solve is hardcoding: when the brand blue changes, you want to edit one value, not grep for every shade of `#3B82F6` and hope you caught them all. The primitive (or global) tier is the raw material: a flat, exhaustive palette of color ramps, a type scale, a spacing scale, radii, and elevation values, each with a consistent, value-describing name like `blue-500` or `space-200`.

What makes tokens powerful rather than just tidy is that they are platform-agnostic source data. One token definition, usually authored as JSON in a structured format, is transformed into CSS custom properties for the web, into resources for iOS and Android, and into whatever else consumes them — so every platform renders the same decision. At this rung you are not yet deciding *where* `blue-500` gets used; you are building the vocabulary of raw values that the semantic layer will later assign meaning to. The discipline is naming and completeness: a primitive set with gaps forces consumers right back to magic numbers.

**Handle:** A complete primitive token set (color ramps, type scale, spacing, radius, elevation) authored as structured data with a consistent naming scheme, plus one platform export (e.g. CSS custom properties).

---

## Rung 3 — [Novice] Semantic Token Layers and Aliasing

**Cluster: Naming by role, not by value**

The leap from a usable token set to a *systematic* one is the semantic layer: a tier of alias tokens that point at primitives but are named for their role, not their value. `color-background-danger` aliases `red-600`; `color-text-primary` aliases `gray-900`. Now a component references the role, and re-skinning means rebinding aliases rather than touching components or hunting hardcoded references. The canonical architecture is three tiers — primitives, then semantic aliases, then optional component-specific tokens — and the indirection is the whole point: it is the seam along which theming becomes possible.

This rung also forces completeness across categories. A mature system tokenizes not just color but typography (families, sizes, weights, line-heights), spacing, sizing, border radius, border width, elevation/shadow, z-index, and motion (durations and easing curves). Knowing which category belongs at which tier is the craft: motion easing might be a primitive, while "the duration of a modal entrance" is semantic. Done well, the semantic layer reads like a description of the design language; done poorly, it is just primitives with longer names and no abstraction earned.

**Handle:** A flat primitive set refactored into a three-tier architecture (primitive → semantic → component) covering all token categories, with a written rule for what earns a semantic alias.

---

## Rung 4 — [Novice] Theming and Modes

**Cluster: Swapping bindings, never forking components**

Theming is the payoff the semantic layer was built for. A *theme* is a brand or product skin; a *mode* is a variant within a theme — light/dark, high-contrast, comfortable/compact density. The rule that keeps theming sane is that a theme changes only the semantic alias bindings: light mode binds `color-background-primary` to white, dark mode binds it to near-black, and the component that consumes `color-background-primary` never knows the difference. The failure mode this rung exists to prevent is forking components per theme, which multiplies maintenance by the number of themes.

The implementation choice is runtime versus build-time theming. Runtime theming swaps CSS custom properties at a root element, so one bundle serves every theme and switching is instant — at the cost of shipping all themes' values. Build-time theming generates separate artifacts per theme, smaller each but multiplied. Either way you must handle mode detection (the OS preference), user override, persistence across sessions, and the flash-of-wrong-theme problem on first paint, which is sharpest under server-side rendering. The test of success is that a single component, consuming only semantic tokens, renders correctly across every theme × mode combination with zero component-level conditionals.

**Handle:** A working light/dark (and one alternate brand) theming setup driven entirely by rebinding semantic aliases, including mode detection, user override, persistence, and a flash-of-wrong-theme mitigation.

---

## Rung 5 — [Intermediate] Components and Variants

**Cluster: A clean public API over token-driven styles**

A component in a design system is a public API first and a pile of markup second. The skill is designing a small, predictable prop surface — variant, size, state — that maps onto token-driven styles, instead of leaking a hundred styling props or, worse, ad-hoc CSS at every call site. You learn to classify what you are building: primitives (Button, Input, Checkbox), compositions (Card, Modal, Menu built from primitives), and patterns (a whole confirmation or empty-state flow). Crucially, you learn which of these belong in the *system* and which belong in the *product* — over-including is how a design system becomes a slow, bloated dependency nobody wants to upgrade.

Variants deserve deliberate modeling. A mature approach uses a variants engine (a recipe or class-variance style mapping, or a framework equivalent) so that the relationship between props and styles is declarative and exhaustive, rather than a nest of booleans and conditionals that no two engineers read the same way. You handle every interaction state — hover, focus, focus-visible, active, disabled, loading — and you make the controlled-vs-uncontrolled decision explicitly. The most advanced move is recognizing when a component should be a headless, unstyled behavior primitive wrapped by a thin styled layer, which separates the hard part (correct interaction and accessibility) from the easy part (appearance) and lets both evolve independently.

**Handle:** Two or three components — at least one primitive and one composition — built with a variants-engine API, full interaction states, token-only styling, and a written rule for what does and does not earn a place in the system.

---

## Rung 6 — [Intermediate] Documentation, Examples, and Adoption

**Cluster: An undocumented component is an unused component**

Documentation is not the afterthought; it is the surface where most consumers actually meet the system, and a component nobody can figure out how to use correctly might as well not exist. Good docs are layered: usage guidelines (when to use this component, when to reach for a different one, the do's and don'ts), live interactive examples that render real components, a complete prop and API reference, and accessibility notes. The non-negotiable is co-location — docs that live beside the code, generated from it where possible, so they cannot quietly drift out of sync the way a separate wiki always does.

Adoption is the metric that matters, and this rung treats it as something you engineer rather than hope for. You reduce the friction of the first integration (clear install, sensible defaults, copy-pasteable examples), you instrument which teams and surfaces consume the system versus reinventing the wheel, and you run a disciplined changelog and migration guidance so upgrading is never a leap of faith. A design system's real competitor is not another system — it is the product engineer who decides it is faster to write their own div. Documentation and frictionless adoption are how you win that comparison.

**Handle:** A documentation page for one component containing usage guidelines, live examples, an auto-generated API reference, accessibility notes, and a changelog entry — plus a defined adoption metric and how you would measure it.

---

## Rung 7 — [Advanced] Figma ↔ Code Parity

**Cluster: Two renderers of one shared model**

The original sin of design systems is drift between the design tool and the codebase: a color nudged in Figma but not in code, a variant that exists in one and not the other, a spacing value that means `16` in design and `15` in production. The advanced framing is that Figma and the codebase are two *renderers* of one shared model — the same tokens, the same components, the same variants — and your job is to engineer the pipeline that keeps them from diverging. That starts with deciding which direction is authoritative: tokens as a single source feeding both Figma (as variables and styles) and code (through a transformation pipeline), with a sync that propagates changes rather than relying on humans to mirror them by hand.

Parity extends past tokens to components. A Figma component's variants and properties should map one-to-one onto the code component's API, so a designer and an engineer describe the same Button the same way. You learn how design-to-code handoff tooling and token sync close the loop — staying qualitative where you are unsure of a specific product's exact capabilities rather than inventing features — and, more importantly, how to *detect* drift: a design variant with no code equivalent, a token renamed on one side only, a component that exists in code but was never published to the library. Parity is never finished; it is a maintained equilibrium with monitoring and a reconciliation process.

**Handle:** A documented token-and-component sync setup naming the authoritative direction, a one-to-one mapping table from Figma component variants/properties to code component props, and a written process for detecting and reconciling drift.

---

## Rung 8 — [Advanced] Accessibility Baked In by Default

**Cluster: A11y as a property of the system, not a product chore**

The highest-leverage thing a design system can do for accessibility is make it the default that every consuming team inherits for free. Instead of each product re-litigating focus management and ARIA, the system ships components with correct semantics, full keyboard interaction, managed focus (especially for overlays, menus, and dialogs), and ARIA only where native HTML semantics genuinely fall short. The token layer carries its own accessibility guarantees: color pairings that meet contrast requirements, a respect for reduced-motion preferences encoded in motion tokens, and minimum target sizes baked into spacing and sizing scales.

This rung is also where you decide build-vs-hand-roll for behavior: accessible headless primitive libraries exist precisely because correct keyboard and focus behavior is genuinely hard and easy to get subtly wrong, and building on one is often the responsible choice. You hold components accountable to specific, real WCAG success criteria — contrast ratios, focus visibility, target size — and you bake automated and manual accessibility checks into the component test suite and review gates so a regression is caught before it ships, not after a user reports it. The discipline is treating an accessibility failure in a system component as a release blocker, because that one bug is replicated across every product that consumes it.

**Handle:** An accessibility audit of one existing component against a real checklist (semantics, keyboard, focus, contrast, reduced-motion), the fixes applied, and an automated a11y check wired into the component's test/review gate.

---

## Rung 9 — [Expert] Governance, Contribution, and Versioning

**Cluster: The operating model that keeps the system alive**

A design system without an operating model dies — either it ossifies because no one can change it, or it sprawls because everyone can. Governance is the deliberate answer: who can propose additions, who reviews them, what bar a component must clear to be included, and how things get deprecated and removed. The model must match the org — centralized (a dedicated team owns everything), federated (product teams contribute under shared standards), or hybrid — and choosing wrong produces either a bottleneck or a free-for-all. The hardest recurring judgment is whether a given request is a *system* component or a *product-local* one, and an expert defends the inclusion bar against the constant pressure to absorb every one-off.

Versioning is the other half. The system ships as releases under semantic versioning, with changelogs that tell consumers what changed and migration guides — ideally codemods — for breaking changes, because a breaking change in a system component ripples through every product at once. You make the distribution decision (a single package versus per-component packages, monorepo structure, internal registry) with its upgrade ergonomics in mind, and you handle the special agony of token versioning, where renaming a single semantic token is a breaking change for everyone downstream. Done well, governance and versioning are invisible; done poorly, they are why teams pin to an ancient version and stop upgrading.

**Handle:** A written governance and contribution document — inclusion bar, contribution flow, review roles, deprecation path — plus a versioning and release policy covering semver, changelogs, breaking-change migration, and the distribution/packaging choice.

---

## Rung 10 — [Master] Running the System as a Product: Strategy, Build-vs-Buy, and Measuring Value

**Cluster: A long-lived internal product that must justify its budget**

At the top, a design system is run like any other product: it has users (product teams), a roadmap, stakeholders, funding that has to be re-earned, and a value story it must be able to tell leadership. The master-level skill is composing every prior decision into one coherent strategy whose dial positions reinforce each other — locking the foundations (tokens, theming, accessibility) early because they are expensive to change and depended upon by everything, while keeping high-churn surfaces flexible. Build-vs-buy is decided per layer, not once: you might adopt an off-the-shelf system wholesale, build on accessible headless primitives, or own the full stack, each with an honest total-cost-of-ownership argument rather than a not-invented-here reflex.

The defining competency is justifying the system's existence with evidence. You measure adoption, engineering-hours saved, consistency, and accessibility coverage; you diagnose *why* teams bypass the system rather than blaming them; and you know when the responsible move is to sunset, re-platform, or merge a system whose constraints have changed. You account for the organizational cost over the whole lifetime — who maintains it, what onboarding into it costs, and the very real expense the company pays when the system drifts from the product it is supposed to serve. A design system that cannot demonstrate its value will lose its funding, and an architect's job is to make sure it never has to.

**Handle:** A design-system product strategy: a layered build-vs-buy decision with TCO reasoning, a sequenced investment roadmap, the adoption/value metrics you would report to leadership, and a written trigger for when to sunset or re-platform.
