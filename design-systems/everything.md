Design Systems. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/high-level-lesson.md)
5. [What A Design System Is](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L01-what-a-design-system-is.md)
6. [Design Tokens Primitive Layer](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L02-design-tokens-primitive-layer.md)
7. [Semantic Token Layers](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L03-semantic-token-layers.md)
8. [Theming And Modes](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L04-theming-and-modes.md)
9. [Components And Variants](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L05-components-and-variants.md)
10. [Documentation And Adoption](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L06-documentation-and-adoption.md)
11. [Figma Code Parity](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L07-figma-code-parity.md)
12. [Accessibility By Default](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L08-accessibility-by-default.md)
13. [Governance Contribution Versioning](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L09-governance-contribution-versioning.md)
14. [Running As A Product](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/lessons/L10-running-as-a-product.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/design-systems/dictionary.md)


Part 1. Index.

Design Systems, Building and Running the Single Source of Truth for UI.
Build the token foundation, ship components and docs and accessibility on top, keep design and code in sync, and run the whole thing as a product that has to earn its budget.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what a design system actually is
L02: design tokens: the primitive layer
L03: semantic token layers and aliasing
L04: theming and modes
L05: components and variants
L06: documentation, examples, and adoption
L07: figma and code parity
L08: accessibility baked in by default
L09: governance, contribution, and versioning
L10: running the system as a product: strategy, build vs buy, and measuring value


Part 2. Rubric.

Design Systems, Building and Running the Single Source of Truth for UI.

Self Assessment Rubric (1, 10).

How to rate yourself honestly: Pick the highest level where you can perform the described behavior on demand, under real constraints, without prompting or looking it up. Not "I've read about tokens", "I have shipped this and lived with the consequences." A design system is judged by adoption and longevity, not by how pretty the Storybook looks on launch day, so rate yourself on what survives contact with real product teams.


Part 3. Concepts.

Design Systems, Building and Running the Single Source of Truth for UI.

Concepts Ladder.

A design system is easy to start and brutally hard to keep alive. Anyone can publish a Button component and a color palette; the systems that survive are the ones engineered so that a designer's decision in Figma and an engineer's output in the browser stay the same decision, expressed twice, for years. This ladder climbs from naming the parts, to building the token foundation, to layering semantics and theming on top, to shipping real components with docs and accessibility, to keeping design and code in sync, and finally to governing and running the whole thing as a product that has to justify its budget. Each rung depends on the ones beneath it: you cannot theme without a semantic layer, and you cannot govern what you have not documented.

Rung 1, Beginner What a Design System Actually Is.

Cluster: The contract, not the component library

People say "design system" to mean a Figma file, a component library, a style guide, or a CSS framework, and the confusion is the first thing to clear up. A design system is the contract that binds all of those together: a shared set of named design decisions plus the components that implement them plus the documentation that explains them plus the governance that keeps them coherent as the product and the team change. Its reason for existing is to prevent drift, the slow divergence between what design intends and what engineering ships, and between what one team builds and what another team builds for the same problem.

The layered mental model orients everything that follows: foundations (tokens), primitives (the atomic components), compositions and patterns (how primitives combine), documentation (where consumers learn), and governance (how it evolves). A UI kit gives you the middle layer only; a brand guideline gives you intent with no implementation; a CSS framework gives you someone else's opinions. A design system is the thing that makes a hundred screens built by four teams look and behave as if one careful person built them.

Handle: A one page anatomy of a real or chosen design system, labeling each layer (tokens becomes primitives becomes compositions becomes patterns becomes docs becomes governance) and naming the specific drift each layer prevents.

Rung 2, Beginner Design Tokens: The Primitive Layer.

Cluster: Design decisions stored as data

A design token is a named design decision stored as data instead of baked into code, instead of scattered across two hundred files. The problem tokens solve is hardcoding: when the brand blue changes, you want to edit one value, not grep for every shade of and hope you caught them all. The primitive (or global) tier is the raw material: a flat, exhaustive palette of color ramps, a type scale, a spacing scale, radii, and elevation values, each with a consistent, value describing name like or.

What makes tokens powerful rather than just tidy is that they are platform agnostic source data. One token definition, usually authored as JSON in a structured format, is transformed into CSS custom properties for the web, into resources for iOS and Android, and into whatever else consumes them, so every platform renders the same decision. At this rung you are not yet deciding where gets used; you are building the vocabulary of raw values that the semantic layer will later assign meaning to. The discipline is naming and completeness: a primitive set with gaps forces consumers right back to magic numbers.

Handle: A complete primitive token set (color ramps, type scale, spacing, radius, elevation) authored as structured data with a consistent naming scheme, plus one platform export (e.g. CSS custom properties).

Rung 3, Novice Semantic Token Layers and Aliasing.

Cluster: Naming by role, not by value

The leap from a usable token set to a systematic one is the semantic layer: a tier of alias tokens that point at primitives but are named for their role, not their value. aliases; aliases. Now a component references the role, and re skinning means rebinding aliases rather than touching components or hunting hardcoded references. The canonical architecture is three tiers, primitives, then semantic aliases, then optional component specific tokens, and the indirection is the whole point: it is the seam along which theming becomes possible.

This rung also forces completeness across categories. A mature system tokenizes not just color but typography (families, sizes, weights, line heights), spacing, sizing, border radius, border width, elevation/shadow, z index, and motion (durations and easing curves). Knowing which category belongs at which tier is the craft: motion easing might be a primitive, while "the duration of a modal entrance" is semantic. Done well, the semantic layer reads like a description of the design language; done poorly, it is just primitives with longer names and no abstraction earned.

Handle: A flat primitive set refactored into a three tier architecture (primitive becomes semantic becomes component) covering all token categories, with a written rule for what earns a semantic alias.

Rung 4, Novice Theming and Modes.

Cluster: Swapping bindings, never forking components

Theming is the payoff the semantic layer was built for. A theme is a brand or product skin; a mode is a variant within a theme, light/dark, high contrast, comfortable/compact density. The rule that keeps theming sane is that a theme changes only the semantic alias bindings: light mode binds to white, dark mode binds it to near black, and the component that consumes never knows the difference. The failure mode this rung exists to prevent is forking components per theme, which multiplies maintenance by the number of themes.

The implementation choice is runtime versus build time theming. Runtime theming swaps CSS custom properties at a root element, so one bundle serves every theme and switching is instant, at the cost of shipping all themes' values. Build time theming generates separate artifacts per theme, smaller each but multiplied. Either way you must handle mode detection (the OS preference), user override, persistence across sessions, and the flash of wrong theme problem on first paint, which is sharpest under server side rendering. The test of success is that a single component, consuming only semantic tokens, renders correctly across every theme no mode combination with zero component level conditionals.

Handle: A working light/dark (and one alternate brand) theming setup driven entirely by rebinding semantic aliases, including mode detection, user override, persistence, and a flash of wrong theme mitigation.

Rung 5, Intermediate Components and Variants.

Cluster: A clean public API over token driven styles

A component in a design system is a public API first and a pile of markup second. The skill is designing a small, predictable prop surface, variant, size, state, that maps onto token driven styles, instead of leaking a hundred styling props or, worse, ad hoc CSS at every call site. You learn to classify what you are building: primitives (Button, Input, Checkbox), compositions (Card, Modal, Menu built from primitives), and patterns (a whole confirmation or empty state flow). Crucially, you learn which of these belong in the system and which belong in the product, over including is how a design system becomes a slow, bloated dependency nobody wants to upgrade.

Variants deserve deliberate modeling. A mature approach uses a variants engine (a recipe or class variance style mapping, or a framework equivalent) so that the relationship between props and styles is declarative and exhaustive, rather than a nest of booleans and conditionals that no two engineers read the same way. You handle every interaction state, hover, focus, focus visible, active, disabled, loading, and you make the controlled vs uncontrolled decision explicitly. The most advanced move is recognizing when a component should be a headless, unstyled behavior primitive wrapped by a thin styled layer, which separates the hard part (correct interaction and accessibility) from the easy part (appearance) and lets both evolve independently.

Handle: Two or three components, at least one primitive and one composition, built with a variants engine API, full interaction states, token only styling, and a written rule for what does and does not earn a place in the system.

Rung 6, Intermediate Documentation, Examples, and Adoption.

Cluster: An undocumented component is an unused component

Documentation is not the afterthought; it is the surface where most consumers actually meet the system, and a component nobody can figure out how to use correctly might as well not exist. Good docs are layered: usage guidelines (when to use this component, when to reach for a different one, the do's and don'ts), live interactive examples that render real components, a complete prop and API reference, and accessibility notes. The non negotiable is co location, docs that live beside the code, generated from it where possible, so they cannot quietly drift out of sync the way a separate wiki always does.

Adoption is the metric that matters, and this rung treats it as something you engineer rather than hope for. You reduce the friction of the first integration (clear install, sensible defaults, copy pasteable examples), you instrument which teams and surfaces consume the system versus reinventing the wheel, and you run a disciplined changelog and migration guidance so upgrading is never a leap of faith. A design system's real competitor is not another system, it is the product engineer who decides it is faster to write their own div. Documentation and frictionless adoption are how you win that comparison.

Handle: A documentation page for one component containing usage guidelines, live examples, an auto generated API reference, accessibility notes, and a changelog entry, plus a defined adoption metric and how you would measure it.

Rung 7, Advanced Figma and Code Parity.

Cluster: Two renderers of one shared model

The original sin of design systems is drift between the design tool and the codebase: a color nudged in Figma but not in code, a variant that exists in one and not the other, a spacing value that means in design and in production. The advanced framing is that Figma and the codebase are two renderers of one shared model, the same tokens, the same components, the same variants, and your job is to engineer the pipeline that keeps them from diverging. That starts with deciding which direction is authoritative: tokens as a single source feeding both Figma (as variables and styles) and code (through a transformation pipeline), with a sync that propagates changes rather than relying on humans to mirror them by hand.

Parity extends past tokens to components. A Figma component's variants and properties should map one to one onto the code component's API, so a designer and an engineer describe the same Button the same way. You learn how design to code handoff tooling and token sync close the loop, staying qualitative where you are unsure of a specific product's exact capabilities rather than inventing features, and, more importantly, how to detect drift: a design variant with no code equivalent, a token renamed on one side only, a component that exists in code but was never published to the library. Parity is never finished; it is a maintained equilibrium with monitoring and a reconciliation process.

Handle: A documented token and component sync setup naming the authoritative direction, a one to one mapping table from Figma component variants/properties to code component props, and a written process for detecting and reconciling drift.

Rung 8, Advanced Accessibility Baked In by Default.

Cluster: A11y as a property of the system, not a product chore

The highest leverage thing a design system can do for accessibility is make it the default that every consuming team inherits for free. Instead of each product re litigating focus management and ARIA, the system ships components with correct semantics, full keyboard interaction, managed focus (especially for overlays, menus, and dialogs), and ARIA only where native HTML semantics genuinely fall short. The token layer carries its own accessibility guarantees: color pairings that meet contrast requirements, a respect for reduced motion preferences encoded in motion tokens, and minimum target sizes baked into spacing and sizing scales.

This rung is also where you decide build vs hand roll for behavior: accessible headless primitive libraries exist precisely because correct keyboard and focus behavior is genuinely hard and easy to get subtly wrong, and building on one is often the responsible choice. You hold components accountable to specific, real WCAG success criteria, contrast ratios, focus visibility, target size, and you bake automated and manual accessibility checks into the component test suite and review gates so a regression is caught before it ships, not after a user reports it. The discipline is treating an accessibility failure in a system component as a release blocker, because that one bug is replicated across every product that consumes it.

Handle: An accessibility audit of one existing component against a real checklist (semantics, keyboard, focus, contrast, reduced motion), the fixes applied, and an automated a11y check wired into the component's test/review gate.

Rung 9, Expert Governance, Contribution, and Versioning.

Cluster: The operating model that keeps the system alive

A design system without an operating model dies, either it ossifies because no one can change it, or it sprawls because everyone can. Governance is the deliberate answer: who can propose additions, who reviews them, what bar a component must clear to be included, and how things get deprecated and removed. The model must match the org, centralized (a dedicated team owns everything), federated (product teams contribute under shared standards), or hybrid, and choosing wrong produces either a bottleneck or a free for all. The hardest recurring judgment is whether a given request is a system component or a product local one, and an expert defends the inclusion bar against the constant pressure to absorb every one off.

Versioning is the other half. The system ships as releases under semantic versioning, with changelogs that tell consumers what changed and migration guides, ideally codemods, for breaking changes, because a breaking change in a system component ripples through every product at once. You make the distribution decision (a single package versus per component packages, monorepo structure, internal registry) with its upgrade ergonomics in mind, and you handle the special agony of token versioning, where renaming a single semantic token is a breaking change for everyone downstream. Done well, governance and versioning are invisible; done poorly, they are why teams pin to an ancient version and stop upgrading.

Handle: A written governance and contribution document, inclusion bar, contribution flow, review roles, deprecation path, plus a versioning and release policy covering semver, changelogs, breaking change migration, and the distribution/packaging choice.

Rung 10, Master Running the System as a Product: Strategy, Build vs Buy, and Measuring Value.

Cluster: A long lived internal product that must justify its budget

At the top, a design system is run like any other product: it has users (product teams), a roadmap, stakeholders, funding that has to be re earned, and a value story it must be able to tell leadership. The master level skill is composing every prior decision into one coherent strategy whose dial positions reinforce each other, locking the foundations (tokens, theming, accessibility) early because they are expensive to change and depended upon by everything, while keeping high churn surfaces flexible. Build vs buy is decided per layer, not once: you might adopt an off the shelf system wholesale, build on accessible headless primitives, or own the full stack, each with an honest total cost of ownership argument rather than a not invented here reflex.

The defining competency is justifying the system's existence with evidence. You measure adoption, engineering hours saved, consistency, and accessibility coverage; you diagnose why teams bypass the system rather than blaming them; and you know when the responsible move is to sunset, re platform, or merge a system whose constraints have changed. You account for the organizational cost over the whole lifetime, who maintains it, what onboarding into it costs, and the very real expense the company pays when the system drifts from the product it is supposed to serve. A design system that cannot demonstrate its value will lose its funding, and an architect's job is to make sure it never has to.

Handle: A design system product strategy: a layered build vs buy decision with TCO reasoning, a sequenced investment roadmap, the adoption/value metrics you would report to leadership, and a written trigger for when to sunset or re platform.


Part 4. High Level Lesson.

Design Systems, Building and Running the Single Source of Truth for UI.

A design system is the contract that binds design and engineering into one coherent source of truth for a product's UI. Anyone can publish a Figma file of buttons or an npm package with a component, the systems that survive years of real product teams are the ones engineered so a designer's decision and an engineer's shipped output stay the same decision, expressed twice. This lesson climbs ten levels: from naming what a design system actually is, through building the token foundation, layering semantics and theming on top, shipping real components with documentation and accessibility, keeping design and code in sync, and finally governing and running the whole thing as a product that has to justify its budget every year. After level 10 you'll be able to reason about a design system the way its most experienced builders do, diagnosing why one is thriving or dying, and making the sequenced, defensible calls that keep it alive.

Each level depends on the ones beneath it: you cannot theme without a semantic layer, you cannot govern what you haven't documented, and you cannot make a build vs buy case without every technical dial beneath it already understood.

How to use this lesson: Read it top to bottom once, or jump to any level for a refresher, each level is self contained enough to make sense on its own, but the vocabulary compounds, so if a term feels unfamiliar check the Glossary at the end. Use it conversationally: ask "why," ask for the failure mode, ask "what would you do differently at my company," and use the Level Map to orient where a question sits.

The 10 Level Map.

Level 1, What a Design System Actually Is.

Capability: Explain that a design system is a contract spanning tokens, components, documentation, and governance, not just a component library, UI kit, CSS framework, or brand guideline, and name the layers and the drift each one prevents.

Cluster: the contract, not the component library; the layered model (foundations/tokens becomes primitives becomes compositions becomes patterns becomes docs becomes governance); what a design system is not.

Teaching.

The core enemy every design system exists to fight is drift: the slow divergence between design intent and shipped reality, and between two teams solving the same problem differently. Drift isn't caused by carelessness, it's caused by the absence of a shared, canonical source of truth. When there's no canonical answer, people make local decisions, and local decisions diverge. A hundred screens built by four teams over three years, with no shared contract, will look like they were each assembled from a slightly different memory of the same reference photo.

Because the term gets conflated constantly, it's worth being precise about what a design system is not. A component library is real and valuable but is only the middle layer, without tokens underneath and governance on top, it's a pile of opinions with no enforcement mechanism, and it drifts. A UI kit (a Figma library) is a design side artifact of intent with no code counterpart and no sync process, when code diverges silently, the kit starts contributing to drift rather than preventing it. A CSS framework is someone else's opinions delivered as a stylesheet; it's a foundation choice, not your design language, it encodes nobody's brand colors or accessibility requirements. A brand guideline captures intent (a PDF saying "our blue is number 0057FF") but is not implementable, cannot enforce contrast, and cannot propagate a change anywhere automatically.

A design system is a contract, a word chosen precisely. A contract has named parties (design, engineering, product), defined terms (token names, component APIs, contribution process), an enforcement mechanism (governance, linting, CI), and a revision process (versioning, migration guides, deprecation). Missing any of those elements, it's a suggestion, and suggestions drift.

The system is layered, and each layer prevents a specific kind of drift:
Foundations/tokens, named design decisions as data. Prevents value drift (the blue in Figma vs. the blue in CSS).
Primitives, atomic components (Button, Input, Checkbox). Prevents behavioral drift (three teams each forgetting a different interaction state).
Compositions, components built from primitives (Card, Modal, Dropdown). Prevents structural drift (inconsistent padding, varying hierarchy).
Patterns, reusable multi component solutions (a confirmation flow, an empty state). Prevents interaction drift (the same user problem solved differently per surface).
Documentation, usage guidelines, live examples, API references. Prevents intent drift (an engineer guessing which variant to use).
Governance, who can change what, and how. Prevents ownership drift (quality degrading as undirected contributions accumulate, or the system bloating with one offs).

Organizations invest in this stack for consistency (coherence users don't consciously notice but definitely notice the absence of), velocity (decisions already made compound across every team and sprint), accessibility by default, and reduced decision fatigue. None of it is free, a system only pays off if the org treats it as a product with ongoing investment, not a one time launch. And it exists on a spectrum: a three person team might need only a shared, documented stylesheet; a multi brand enterprise needs the whole stack. The right question isn't "do we have a design system", it's "what level of investment matches our current scale, and what's the next most valuable layer to add."

Prove it: A one page anatomy of a real or chosen design system, labeling each layer (tokens becomes primitives becomes compositions becomes patterns becomes docs becomes governance) and naming the specific drift each layer prevents.

Level 2, Design Tokens: The Primitive Layer.

Capability: Define a design token, build a complete primitive (global) token set across color, type, spacing, radius, and elevation, and understand token transformation to platform outputs.

Cluster: design decisions stored as data; the problem tokens solve (magic numbers, grep and pray rebrands); platform agnostic source + transformation; the primitive/global tier; naming discipline; what primitives are not responsible for.

Teaching.

A design token is a named design decision stored as platform agnostic data instead of a hardcoded value, instead of scattered across two hundred files. Unpack the definition: it's named (the name is the contract every consumer references and what survives when the value changes); it represents a design decision (not every number deserves to be a token, a token answers "what is our answer to this design variable"); it's stored as data (a structured JSON/YAML source, not buried in a stylesheet or a designer's memory); and it's separate from where it's used (a button doesn't own its background color, it references a name).

The problem this solves is the grep and pray scenario: without tokens, a brand blue rebrand means hunting every hex variant across web, iOS, Android, and email, hoping you caught them all. With tokens, the value lives once; every consumer holds a reference, not a copy.

What makes tokens genuinely powerful is that the source is platform agnostic and a transformation step produces platform idiomatic output: one JSON file, no px/sp/pt units baked in, transformed by a build tool (Style Dictionary is a commonly cited example, described qualitatively) into CSS custom properties for web, Swift constants for iOS, XML for Android. One source, many targets, you author once, the tool does the mechanical translation.

At this rung you're building only the primitive (global) tier: an exhaustive, value named catalog. is correct; is not, that bakes semantic meaning into what should be a raw value, and it will bite you later when your dark theme needs a different "primary blue" but the token's name is fused to its purpose. A complete primitive set covers five categories: color ramps (graduated scales per hue, typically nine to eleven steps from light to dark, including neutrals and semantic hues like red/green/yellow, you're not yet saying red means danger, just stocking reds); type scale (font sizes, weights, line heights, letter spacing); spacing scale (margins/padding/gaps, following a consistent base unit multiple); radii (border radius values, few in number); elevation (shadow tokens expressing depth hierarchy).

Naming discipline matters enormously because names propagate everywhere: be consistent (one pattern per category, no mixing), and be complete (a gap in the spacing scale forces a hardcoded magic number downstream, a gap is a bug, not an edge case). There's a real tradeoff between numeric scales (., extensible, machine sortable) and t shirt sizes (., more readable but eventually cannot grow without ugly names like ). A common pragmatic pattern: numeric at the primitive source, readable aliases at the semantic tier.

Crucially, the primitive tier is not responsible for meaning. is not "the primary action color", that assignment is the semantic layer's job (Level 3). Keep that boundary clean now; it's the architecture that makes theming sane later.

Prove it: A complete primitive token set (color ramps, type scale, spacing, radius, elevation) authored as structured data with a consistent naming scheme, plus one platform export, e.g. CSS custom properties.

Level 3, Semantic Token Layers and Aliasing.

Capability: Build a three tier token architecture (primitive becomes semantic becomes component), naming by role rather than value, covering every token category, and defend the indirection with a written rule.

Cluster: the three tiers precisely defined; why the indirection earns its keep; naming by role not value; full category coverage (color, typography, spacing, sizing, radius, border width, elevation, z index, motion); which categories live at which tier; the earns an alias rule.

Teaching.

A mature architecture has three tiers, each with a distinct job. Primitives (Tier 1) are the exhaustive, value named inventory, and consumers should almost never reference them directly. Semantic tokens (Tier 2) are named for what they mean, and each points at a primitive; this is the aliasing tier, the seam along which theming happens. Change one alias binding and every component consuming that semantic name updates simultaneously, on every platform. Component tokens (Tier 3, optional) are scoped to one component, pointing at a semantic token, used sparingly for surgical, typically white label style overrides.

The indirection costs something (a newcomer has to trace through another layer), but pays for itself the moment you need more than one theme, dark mode or density modes, or want the token name to communicate intent that a raw value can't. If you're single brand, single mode, and moving fast, a thin two tier setup (primitives plus color only semantics) is entirely legitimate, don't build three tiers on principle alone.

The single most important discipline is: the semantic name must describe the role, never the value. can point at in light mode and in dark mode and the name remains true in both. or leaked as a semantic name is a primitive in disguise, it lies the moment the theme changes.

Full category coverage matters, stopping at color is the most common mistake. Color needs the deepest semantic coverage: background (surface, sunken, overlay, danger, warning, success, info), foreground/text (primary, secondary, disabled, inverse, link), border, interactive (fill, hover, pressed, disabled). Typography gets semantic role names  over a primitive scale. Spacing may or may not need heavy aliasing depending on variability, inset/stack/inline roles if it does. Sizing, border radius, and border width get lighter treatment. Elevation/shadow gets role names like. Z index is the most commonly forgotten category, raw integers hardcoded per component cause a tooltip behind modal collision; named semantic layers  end that permanently. Motion (duration + easing) is largely primitive at the easing level (a curve is a physics concept) but semantic at the duration role level, and this is also where reduced motion accessibility lives: a semantic duration token can resolve to near zero when is active, baking the accommodation into data rather than relying on every component author to remember a media query.

Write down the earns an alias rule and hold contributors to it: a semantic token earns its place only if the indirection buys (1) theming, the value differs across themes/modes, (2) reuse, multiple components share the role, or (3) clarity, the role name communicates intent the primitive can't. A token that is a 1:1 rename of a primitive with no variation ever planned ( always mapping to ) is noise, not a token, delete it or generalize it.

Prove it: A flat primitive set refactored into a three tier architecture (primitive becomes semantic becomes component) covering all token categories, with a written rule for what earns a semantic alias.

Level 4, Theming and Modes.

Capability: Implement multiple themes and modes by rebinding only semantic aliases, never forking components, with runtime vs. build time tradeoffs, mode detection, persistence, and flash of wrong theme mitigation.

Cluster: theme vs. mode as distinct axes; the cardinal rule (rebind aliases, never fork components); runtime vs. build time theming; the theme no mode matrix and spectrum; mode detection and priority order; the flash of wrong theme problem and its fixes.

Teaching.

A theme is a brand/product skin; a mode is a variant within a theme, light/dark, high contrast, density. They're independent axes: your consumer theme might have light, dark, and high contrast modes; your enterprise theme might have just light and dark. Each theme no mode cell is a complete set of semantic alias bindings.

The cardinal rule: a theme or mode rebinds only semantic aliases. Primitives and components never change. If you catch yourself writing inside a component, you've broken the rule and forked that component by stealth, multiply across forty components and three themes and you have 120 invisible components hiding in forty files. The three tier architecture from Level 3 exists precisely to prevent this: every visual difference between themes should already be a data difference (which alias points where), not a code difference.

Runtime theming, swapping CSS custom property values at a root element via a / attribute, is the common default: one bundle serves every theme, switching is instant, no reload. The cost is shipping every theme's values up front, usually trivial. Build time theming generates separate per theme artifacts, each leaner but multiplied by theme count, at the cost of real operational complexity (CDN routing, SSR needing to know the theme pre render, switching requiring a reload). Start with runtime; move to build time only when bundle size is a measured problem or white labeling genuinely demands isolation between customers' tokens.

Theming has a spectrum: Level 1 (one theme, light/dark modes) is the sweet spot for most products; Level 2 (two three themes with modes) needs discipline to keep primitives shared; Level 3 (dynamic/user generated themes) is a significant undertaking to scope carefully. Start at Level 1.

Mode detection juggles three sources of truth with a clear priority: persisted user override OS preference ( via matchMedia), "follow system" means the override is cleared. Add a change listener so live OS toggling updates the mode in real time when no override exists.

The flash of wrong theme problem hits nearly every team on their first SSR implementation: the server renders a default theme, paints it, then client JS reads the real preference a frame late and swaps, a visible flash, jarring especially for vestibular sensitive users. The reliable fix is a tiny synchronous inline script in that reads localStorage/cookie and sets the attribute before any paint (it blocks the parser briefly, which is exactly the point). A cookie/HTTP header approach lets the server itself render the correct attribute with zero client script. A pure CSS media query gives a flash free baseline for the no override case. Most teams combine the media query as baseline with the inline script for persisted overrides.

Prove it: A working light/dark (and one alternate brand) theming setup driven entirely by rebinding semantic aliases, including mode detection, user override, persistence, and a flash of wrong theme mitigation.

Level 5, Components and Variants.

Capability: Design a small, deliberate component API, variant, size, state, via a variants engine, classify components correctly, cover every interaction state, and make the controlled/headless decisions explicitly.

Cluster: the prop surface as public API; primitives vs. compositions vs. patterns; the over inclusion danger and inclusion question; variants engine over boolean sprawl; interaction states; controlled vs. uncontrolled; headless + styled separation.

Teaching.

A component is a public API first, markup second. The prop surface should be a small, deliberate button panel, typically variant (the most important prop, naming a communicative role: primary/secondary/destructive/ghost), size (when genuine size differences exist), careful state handling, and standard HTML passthrough. What the API must not become is a mechanism for arbitrary customization: props like backgroundColor or paddingX are the internals leaking out, inviting call site CSS in disguise and coupling consumers to implementation details the token layer should own.

Classification matters for placement decisions: primitives (Button, Input, Checkbox) are atomic and belong in the system almost by definition; compositions (Card, Modal, Menu) are assembled from primitives and earn a system place when the same shape recurs across many surfaces with no meaningful variation; patterns (a confirmation flow, an empty state) are often better documented than packaged since they need product specific customization at their interior.

The over inclusion danger is the most common early momentum mistake: a product specific component gets pulled into the system because it "seemed reusable," and now the system owns something one team needs and can't evolve without negotiation. The question that should gate inclusion isn't "could this be reused", it's "is this already being solved in three or more places with visible drift, and is the shape stable?" When in doubt, stay product local; you can always pull something up later, but pushing something back out is much harder.

Model variants with a variants engine (a recipe/class variance style declarative mapping), not a pile of booleans. Boolean explosion (isPrimary, isSmall, isLoading.) creates combinatorial impossibility (32 combinations from 5 booleans, most meaningless) and no exhaustiveness guarantee. A variants engine makes the prop to style relationship declarative, exhaustive, and reviewable, impossible combinations simply aren't expressible.

Cover every interaction state, all token driven, never hardcoded: hover, focus, focus visible (the WCAG required visible indicator for keyboard navigation specifically, distinct from plain focus), active, disabled (must exit tab order), and loading (the most commonly forgotten, block double submission, avoid layout jump).

Make the controlled vs. uncontrolled decision explicitly and document it, controlled means the consumer owns the value via value+onChange; uncontrolled means the component manages its own state with an optional defaultValue. The worst outcome is an ambiguous hybrid that flickers. For form inputs, offering both (idiomatic on the web) serves the widest range of consumers.

For components with hard behavior, dropdown menus, comboboxes, date pickers, recognize that behavior and accessibility are the hard, stable part; styling is the easy, variable part (most teams have this backwards). A headless (unstyled) primitive library supplies correct keyboard handling, focus management, and ARIA with zero visual opinion; your system wraps it in a thin styled layer. This is usually the responsible choice for complex interactive components, while simple primitives (a Button) are fine to build bespoke.

Prove it: Two or three components, at least one primitive and one composition, built with a variants engine API, full interaction states, token only styling, and a written rule for what does and does not earn a place in the system.

Level 6, Documentation, Examples, and Adoption.

Capability: Treat documentation as a first class, co located deliverable and engineer adoption deliberately rather than hoping for it.

Cluster: the four documentation layers (usage guidelines, live examples, API reference, a11y notes); co location as non negotiable; the tooling landscape; adoption as engineered friction reduction; instrumenting adoption; changelog and migration guidance.

Teaching.

Most engineers who will ever use your component will never read its source, they land on a documentation page and, within thirty seconds, decide "I can use this" or "I'll just write a div." If they choose the div, no ticket gets filed; drift just silently happens. Your real competitor is not another design system, it's the engineer who's faster writing it wrong than learning it right. Documentation is the weapon that wins that comparison.

Good docs have four layers, each doing a distinct job. Usage guidelines are the judgment layer, when to use this, when not to, and the do/don't pairs that communicate by contrast far better than prose alone. Live, interactive examples let a consumer see a real render, adjust props, and copy working code, a screenshot or static snippet is not a live example. API reference should be generated, not hand authored, from type annotations and JSDoc, a hand copied reference drifts from the code within one sprint; a generated one cannot, because it is the code. Accessibility notes state what the component handles for free (focus ring, ARIA) and what the consumer must still supply (a meaningful, real error text).

Co location is non negotiable: docs live beside the code, in the same repository, changed in the same PR. A separate wiki decouples the documentation lifecycle from the code lifecycle and decays at the rate of contributors who remember to update it, which is low. Tools like Storybook are widely used because the "story" format naturally co locates a component with its variations and renders them live; what matters is not the specific tool but that it co locates, generates what can be generated, and produces a bookmarkable URL.

Adoption is engineered, not hoped for. The failure mode: a genuinely good system (correct tokens, solid components, real accessibility) still sees low adoption, and the team blames "culture" or "buy in", when the actual problem is almost always friction, the gap between "I heard about this" and "I'm using it productively." If first integration takes more than fifteen minutes to a working result, you lose a meaningful fraction of adopters right there. Trim mercilessly: a one line install, a default import that works with no unexplained provider wrapper, a first copy paste example that renders with zero extra configuration, actionable error messages.

Instrument adoption, component count published is a vanity supply metric; the real question is what percentage of a surface's UI primitives are system components vs. hand rolled equivalents. Approaches range from import graph analysis to periodic manual audits to component level telemetry. At minimum, know which teams installed the package, which upgraded recently, and which needed to migrate off a component you changed.

Finally, changelog and migration guidance honor the implicit deal every consuming team made with you: use your component, and you won't break them without warning. A changelog entry written for the consumer ("Renamed to; codemod available") beats one written for internal record keeping. Breaking changes deserve a full migration guide, and codemods (automated transforms) cut migration time dramatically and prevent the fear of upgrading that leads to twelve month version gaps.

Prove it: A documentation page for one component containing usage guidelines, live examples, an auto generated API reference, accessibility notes, and a changelog entry, plus a defined adoption metric and how you would measure it.

Level 7, Figma and Code Parity.

Capability: Treat Figma and the codebase as two renderers of one shared model, declare an authoritative direction, map components 1:1, and maintain drift detection and reconciliation as an ongoing operation.

Cluster: the two renderer model; authoritative direction (design leads / code leads / neutral source); token sync via Figma variables and styles; component parity via the variant mapping table; the four drift patterns; parity as maintained equilibrium, not a project.

Teaching.

The original sin of design systems is drift between the design tool and the codebase, a color nudged in Figma but not in code, a variant existing in one but not the other. The advanced reframe: stop thinking of design handoff as translation (designer produces a thing, engineer re implements it) and start thinking of Figma and code as two renderers of one shared model, the same tokens, the same component structure, the same variant definitions. Engineer the pipeline, not the hand mirroring.

The most important architectural decision is authoritative direction, pick a side and write it down. Three legitimate options: design leads, code follows (Figma is the token source of truth; works when design is large and fast moving); code leads, design follows (tokens defined in code, exported into Figma; works when engineering drives); neutral source, both follow (a repo owned JSON/YAML file that neither side owns directly, the most rigorous, most setup intensive). What's universally wrong is not deciding, undeclared authority means both sides are simultaneously authoritative and neither is trustworthy.

Token sync rides on Figma's own token holding mechanisms, styles (color/text/effect/grid) and variables (structured, mode aware, programmatically accessible). A minimal pipeline: tokens stored as structured data in version control, a build step emitting per platform outputs plus a Figma importable format, propagated via plugin or scripted pull. Figma variables natively support modes (light/dark), which maps directly onto the semantic token layer, if the pipeline writes into variables properly, designers get mode switching in Figma for free, staying in sync with runtime behavior.

Component parity is where design and engineering collide most visibly, and the fix is a literal variant mapping table: for every component, every Figma property and its values, the corresponding code prop and type, and a status (Matched / Design only / Code only / Value mismatch). The one to one principle: every Figma value maps to exactly one code value and vice versa, no Figma variants existing "for reference only," no code props with no Figma representation. Names don't have to match exactly (Figma's "Style" can map to code's variant) but the correspondence must be documented and stable.

Handoff and sync tooling exists and helps, but it amplifies your model, it doesn't replace it, a token sync tool will faithfully sync a badly named token; a drift detector will only catch the violations you've thought to define. Plan the model first, then pick tooling that fits it.

Drift accumulates in four recurring patterns: a design only variant nobody built in code (teams re implement it locally, ad hoc); a code only prop never reflected in Figma (designers keep spec'ing the wrong thing); a token renamed on one side only (Figma shows a "detached variable" error); and a component built in code but never published to the library (three teams build three date pickers). None require malice, they're the natural result of two fast teams moving independently. The fix is detection infrastructure: as lightweight as a standing sprint agenda item, or as automated as a CI diff between the token source and the Figma variables export.

The crucial mental shift: parity is a maintained equilibrium, not a project that completes. The moment you stop tending it, drift resumes. Build it into the contribution workflow, every new component ships with both a Figma component and a code component, mapping table updated, before it's "done."

Prove it: A documented token and component sync setup naming the authoritative direction, a one to one mapping table from Figma component variants/properties to code component props, and a written process for detecting and reconciling drift.

Level 8, Accessibility Baked In by Default.

Capability: Make accessibility a property of the system rather than a per product chore, correct semantics, keyboard interaction, focus management, ARIA only where needed, and token level contrast/motion/target size guarantees, enforced by automated gates.

Cluster: the amplification effect (both directions); native semantics before ARIA; keyboard interaction (basic + composite widget patterns); focus management in overlays; ARIA as the finishing layer; token level guarantees (contrast, reduced motion, target size); build vs hand roll via headless primitives; automated gates as blocking, not advisory.

Teaching.

A design system is a multiplier in both directions: if a used across fifteen surfaces doesn't trap focus, every modal everywhere leaks focus into background content, but fix it once, and every modal is fixed on the next release. This amplification effect is why accessibility belongs at the system level, not re litigated per product team.

The foundational hierarchy: native semantics come before ARIA, always. A is keyboard focusable, fires on Enter and Space, announces its role, and participates in forms, all for free. A requires you to manually replicate all of that, and imperfectly. "No ARIA is better than bad ARIA", incorrect ARIA actively overrides correct native behavior with wrong signals, which is worse than nothing. The auditable question for every component: what does the generated DOM actually use?

Keyboard interaction has two layers: basic operability (every interactive element reachable by Tab, triggerable by Enter/Space, mostly free with native elements) and composite widget patterns (menus, tabs, comboboxes, date pickers have specific arrow key/Home/End/Escape behaviors defined by the ARIA Authoring Practices Guide). This complexity is exactly why the system, not each product team, should solve it once.

Focus management is where teams fail most in practice and is one of the highest leverage properties a system can own. Opening a modal must: move focus to a logical starting point, trap it inside (Tab/Shift+Tab cycle only within), and return it to the trigger on close. None of this happens automatically, it requires explicit implementation, and a system component that gets it right means product teams literally cannot break it by accident.

ARIA is the finishing layer, not the foundation, used for labeling (/ when the visual relationship isn't in the DOM), live regions ( for dynamic announcements), expanded/collapsed state, relationships, and composite widget roles where no native element exists. Never bolt ARIA onto a broken semantic to paper over it, fix the element first.

Accessibility also lives at the token level, and this is where system leverage is highest. Contrast: validate every semantic foreground/background pairing computationally against WCAG thresholds once, at the token level, every component consuming that pairing is then compliant automatically, which is far more efficient than checking component by component after the fact. Reduced motion: motion tokens can define a reduced motion variant (near zero duration, opacity fades instead of translate/scale) that every component consuming motion tokens inherits automatically, honoring without any product team writing a media query. Target size: minimum interactive area tokens applied consistently prevent small target failures for touch and motor impaired users.

For genuinely hard composite widgets, the responsible build vs hand roll choice is usually a well maintained headless primitive library, the behavioral/accessibility layer solved and tested across combinations by specialists, wrapped in your own styled, token driven layer. Hand rolling a combobox's keyboard handling is a significant investment to get right and an ongoing one to maintain as browsers and screen readers evolve.

Finally, automated checks must be gates, not suggestions, an axe core style check wired into CI should block a PR on violation, not generate a report someone reviews quarterly. Automated tools catch a real but limited class of bugs (missing alt text, contrast, invalid ARIA); focus order, actual trap correctness, and live region timing still need manual and screen reader testing before shipping. The gate preserves what the manual audit established.

Prove it: An accessibility audit of one existing component against a real checklist (semantics, keyboard, focus, contrast, reduced motion), the fixes applied, and an automated a11y check wired into the component's test/review gate.

Level 9, Governance, Contribution, and Versioning.

Capability: Design the operating model, governance archetype, contribution flow, inclusion bar, deprecation path, and a versioning/release policy (semver, changelogs, migration, distribution) that keeps the system alive without ossifying or sprawling.

Cluster: the core tension (stability vs. contribution); three governance archetypes and their failure modes; the contribution flow; the inclusion bar as immune system; deprecation's four stages; semantic versioning and what counts as breaking; codemods; token versioning's special pain; distribution strategy.

Teaching.

A system without an operating model either ossifies (one overworked team is the only path to change, so product teams build locally and drift resumes) or sprawls (everyone can change anything, coherence erodes, one offs accumulate). Governance is the deliberate mechanism for holding stability vs contribution tension productively.

Three governance archetypes, each with a real failure mode. Centralized: a dedicated team owns and reviews everything, high consistency, but becomes a bottleneck past a certain team count, and product teams start bypassing. Federated: product teams contribute directly under shared standards, with the core team as standards setter and reviewer, scales with headcount, but risks inconsistency and orphaned contributed components if standards or ownership are unclear. Hybrid: the core team owns foundations (tokens, primitives, pipeline) while product teams contribute at higher levels (patterns, compositions) that clear an inclusion bar, the most durable model for large orgs, requiring explicit role boundaries. A rough heuristic: under five product teams, start centralized; five to fifteen, move toward hybrid; beyond fifteen, federated is the only model that scales, with your investment shifting to standards clarity rather than review bandwidth.

The contribution flow has a consistent shape regardless of archetype: proposal (an RFC, decoupling "should we do this" from "here's my implementation", this is where the inclusion bar is applied) becomes design review becomes implementation becomes system review (a system fit review: API conventions, all three token tiers used correctly, all interaction states, a11y gates, co located docs) becomes merge and release.

The inclusion bar is the system's immune system and the artifact under the most constant pressure, because product teams always want their specific problem solved now. A component clears the bar when: multiple teams genuinely need it, it can be abstracted without becoming an unmanageable pile of escape hatches, it respects the token model, and someone commits to maintaining it. Not clearing the bar isn't rejection, it's a placement decision: stay product local until evidence of real convergence (three plus independent implementations with visible drift) accumulates.

Deprecation has four stages: announce (marked, a docs banner, a changelog entry), grace period (old and new coexist for a defined window), removal (a breaking change treated with the care that entails, ideally with a codemod), and archive (a read only doc page explaining what it was and where to go instead, since teams on old versions may still reference it).

Semantic versioning (major.minor.patch) is a communication protocol whose stakes are uniquely high in a design system, because a breaking change here ripples across every product surface at once, not just one library's consumers. What counts as breaking: a prop rename/removal, a required prop with no default, a semantic token rename (even if the underlying value is unchanged, every consumer's reference is now broken across CSS, Figma variables, iOS/Android outputs, and tests simultaneously), or a primitive value shift big enough to fail visual QA. What doesn't: new optional props with sensible defaults, new tokens, new components, targeted a11y fixes.

Migration guides are a release requirement, not optional follow up documentation, if the guide isn't ready, the breaking change doesn't ship. Codemods, automated transforms that handle the mechanical parts of a migration (renames, restructurings), are the difference between a dreaded breaking change and a routine one; even a codemod that handles most of the work turns a week long migration into an afternoon of review.

Token versioning deserves special respect: a single semantic token rename touches CSS across platforms, Figma variable bindings in every design file, iOS/Android outputs, docs, and test snapshots, simultaneously. Rename tokens rarely, treat renames as major version events, and deprecate before removing exactly as with components.

Distribution strategy shapes upgrade ergonomics: a single package is the simplest to maintain and version (the right starting point for most systems); per component packages let consumers install selectively but turn upgrading into a coordination problem across dozens of independent version histories; a monorepo with per component publishing is the common middle path once bundle size is a measured, real problem.

Prove it: A written governance and contribution document, inclusion bar, contribution flow, review roles, deprecation path, plus a versioning and release policy covering semver, changelogs, breaking change migration, and the distribution/packaging choice.

Level 10, Running the System as a Product.

Capability: Compose every prior decision into one coherent strategy, build vs buy per layer with honest TCO, a sequenced investment roadmap, adoption/value metrics for leadership, a bypass diagnostic, and written sunset triggers.

Cluster: system as product, not project; users/roadmap/stakeholders/funding; composing prior dials into a coherent strategy (lock foundations early, keep high churn surfaces flexible); build vs buy per layer (adopt wholesale / build on headless / own the stack); TCO reasoning; measuring value (adoption, engineering hours saved, consistency, a11y coverage, time to ship); diagnosing bypass (friction / gap / trust); sunset/re platform triggers; organizational cost over the lifetime.

Teaching.

Most systems start as projects with a defined endpoint; the moment other teams build on it, it has become a product, whether anyone acknowledged it or not, with users who depend on it, a roadmap, a backlog that's never empty, and stakeholders who need evidence the investment is paying off. Treating it as a finished project after v1 ("we shipped it, let's staff down") is the single fastest way to kill it: it will drift from the product, teams will route around it, and within a year you're back to the fragmentation the system was built to solve.

Your users are the engineers, designers, and PMs building on your system, they'll use it if and only if doing so is faster and less painful than rolling their own, and that calculus shifts as the product and org change. Your stakeholders (engineering/design/product leadership, sometimes finance) need a different communication layer entirely: a periodic value report and a funding ask, not component docs. Funding is almost always indirect, shared platform headcount, not a line item, which makes it fragile under any headcount pressure; if you've never built the habit of measuring and communicating value, you're a target.

The master level skill is composing every prior level's dial position into one coherent strategy. Some dials should be locked early and held firmly: token architecture, semantic aliasing strategy, theming model, and accessibility defaults, because retrofitting them after product teams have built on them is a painful migration. Other dials should stay flexible longer: exact component scope, documentation tooling, the Figma sync mechanism, high churn surfaces that need room to follow the product.

Build vs buy is a per layer, periodic decision, not a single upfront choice, and you should hold three models honestly in mind. Model A, adopt wholesale: use a mature off the shelf system, theme it as your brand; you skip years of foundational work but take on an external roadmap you don't control and constrained brand expression. Model B, build on headless primitives: own the design fully, inherit concentrated accessibility expertise for behavior; more work than A, less than C. Model C, own the full stack: maximum control, maximum cost, justified only by genuinely unusual interaction needs, unusually distinctive brand expression, or having outgrown Model B's constraints. The common mistake is defaulting to Model C via not invented here reflex without running the math.

TCO (total cost of ownership) reasoning is what saves you from shallow arguments on either side. Buying/adopting has hidden costs: evaluation time, staying current with upstream, extending gaps, liability when it doesn't cover an accessibility requirement, eventual migration if it diverges, and constant low grade friction cost. Building has hidden costs too: an initial build cost that's usually underestimated (especially a11y, theming, docs), an ongoing maintenance tax, the governance burden (everything from Level 9, as a line item), the compounding cost of drift, and onboarding cost for every new hire. A good TCO analysis is an honest qualitative comparison with explicit assumptions, not false spreadsheet precision.

Measuring value for leadership requires outcome metrics, not output metrics. Adoption (component, surface, and team level) is the foundational leading indicator. Engineering hours saved is what leadership most wants and is hardest to measure honestly, estimate build vs consume time per pattern, multiply by instance count, and state your assumptions explicitly rather than faking precision. Consistency can be tracked via discrepancies caught in QA or the ratio of system components to custom one offs over time. Accessibility coverage increasingly resonates with legal/risk teams as much as engineering. Time to ship a new surface is a powerful lagging indicator comparing system using teams to teams building from scratch.

When teams bypass the system, resist the instinct to blame discipline, bypass is a diagnostic signal with three distinct causes, each needing a different fix: friction (the system itself is hard to consume, fix the developer experience), gaps (a legitimate need isn't covered, fix the roadmap), or trust (the system burned them before with an unannounced breaking change or an a11y regression, fix it via the governance discipline from Level 9: reliable versioning, changelogs, proactive communication).

Finally, write explicit sunset/re platform triggers in advance, a system is not permanent, and without written, pre agreed conditions (adoption falling below a threshold with no recovery, a platform migration the system wasn't built for, a core layer drifting so far that bridging costs more than re platforming, a consolidation event like an acquisition), the decision to retire or rebuild is always uncomfortable and always delayed by sunk cost inertia. A sunset executed deliberately is a success story, not a failure, what's not a success is a system kept on life support, serving nobody well and blocking nothing from being replaced. Account honestly for the organizational cost over the system's whole lifetime: at minimum one full time maintainer, real design involvement, a non bottlenecked review process, and a documentation discipline, costs that grow with scope and that a leadership team who understood them up front will still back you on when headcount pressure arrives.

Prove it: A design system product strategy: a layered build vs buy decision with TCO reasoning, a sequenced investment roadmap, the adoption/value metrics you would report to leadership, and a written trigger for when to sunset or re platform.

Glossary.
Accessibility (a11y), usability by people with disabilities, including those using screen readers or keyboard navigation; baked into system components so every consumer inherits it for free.
Accessibility gate, an automated or manual a11y check wired into test/review that blocks a release on regression, converting a11y from aspiration to enforced constraint.
Aliasing, pointing a semantic token at a primitive so re skinning means rebinding aliases, not touching components or hardcoded values; the mechanism that makes theming tractable.
API reference, auto generated docs listing a component's props, types, defaults, and variants; generated so it cannot drift from the implementation.
ARIA, accessibility attributes added only where native HTML semantics fall short; overuse creates more confusion for assistive tech than it resolves.
Authoritative direction, the documented decision of which side (design tool or codebase) is the canonical source the sync pipeline propagates from.
Breaking change, a change to public API (renamed token, removed prop, restructured component) requiring every consumer to update; in a design system it ripples across every product at once.
Build time theming, generating separate per theme style artifacts at build, each leaner but multiplied by theme count; switching requires a reload.
Build vs buy, the per layer decision to adopt off the shelf, build on headless primitives, or own the full stack.
Bypass, when product teams route around the system rather than consume it; a diagnostic signal of friction, gaps, or eroded trust.
Changelog, the human readable record of what changed per release, distinguishing bug fixes, features, and breaking changes.
Centralized governance, a dedicated team is sole owner/decider; high consistency, risk of bottleneck at scale.
Codemod, an automated script that rewrites consumer code to migrate across a breaking change.
Color ramp, a graduated scale of one hue (e.g. blue 100 through blue 900) as primitive color values.
Component API, a component's public prop surface (variant, size, state, slots) mapping to token driven styles while hiding internals.
Component token, the optional third tier, scoped to one component, pointing at a semantic token for surgical overrides.
Composition, a component built from primitives (e.g. Card from Box, Text, Image).
Contrast ratio, the measured luminance difference between foreground and background, governed by WCAG thresholds.
Contribution process, the defined workflow and review roles by which changes enter the system.
Controlled vs. uncontrolled, whether a component's internal state is owned by the consumer (controlled) or the component itself (uncontrolled); an explicit, documented API decision.
CSS custom properties, native CSS variables, the common runtime mechanism for delivering and swapping token values on the web.
Deprecation, the staged path (announce, grace period, removal, archive) by which a component or token is retired.
Design system, the contract binding tokens, components, documentation, and governance into one coherent source of truth, spanning design and engineering, whose job is preventing drift.
Design token, a named design decision stored as platform agnostic data so one source feeds every platform.
Design to code handoff, tooling/process translating design intent into code aligned output and surfacing mismatches.
Distribution strategy, how the system is packaged and delivered (single package, per component, registry), determining upgrade ergonomics.
Documentation co location, keeping docs beside source code (generated where possible) so they cannot drift from the implementation.
Drift, the slow divergence between design intent and shipped code, or between two teams' independent solutions; the core failure a design system exists to prevent.
Elevation, visual depth expressed through shadow tokens.
Federated governance, product teams contribute under shared standards rather than routing all changes through a central team; scales with size but needs a clear inclusion bar.
Figma, code parity, the maintained equilibrium in which the design tool and codebase render the same tokens, components, and variants; not a one time state.
Figma variables/styles, Figma's mechanisms for holding token values, sharing one token model with code; variables support modes natively.
Flash of wrong theme, the brief visible render of the wrong theme on first paint (sharpest under SSR), prevented by an inline head script or server rendered theme attribute.
Focus management, deliberately controlling keyboard focus, especially for overlays, menus, and dialogs.
Governance, the operating model defining who can propose/review/approve changes and to what standard.
Headless (unstyled) primitive, a component supplying correct behavior/accessibility with no styling, wrapped by a thin styled layer.
Inclusion bar, the standard a request must clear to become a system component rather than staying product local.
Interaction state, hover, focus, focus visible, active, disabled, loading, the states every component must handle explicitly, token driven.
Migration guide, instructions, ideally with a codemod, for moving consumers across a breaking change.
Mode, a variant within a theme (light/dark, high contrast, density) swapping only the relevant alias bindings.
Motion tokens, duration/easing values standardizing animation and encoding reduced motion behavior.
Pattern, a reusable solution combining multiple components into a common flow (confirmation dialog, empty state).
Primitive component, an atomic, single responsibility component (Button, Input, Checkbox).
Primitive token (global token), the raw, value named tier of tokens, a flat exhaustive palette, never used directly by components.
Reduced motion, the preference, honored by routing motion tokens through near zero durations.
Runtime theming, swapping CSS custom properties at a root element so one bundle serves every theme, switching instantly.
Semantic token (alias token), a token named for its role, pointing at a primitive; the seam along which theming happens.
Semantic versioning (semver), major.minor.patch, signaling patch/feature/breaking impact to consumers.
Semantics (native), using the correct HTML element so assistive tech understands purpose before any ARIA is considered.
Spacing scale, spacing increments as tokens, preventing ad hoc pixel pushing.
Storybook, a widely used tool for developing/documenting components in isolation with live examples and controls.
Style Dictionary, a token transformation tool (described qualitatively) generating per platform outputs from one structured source.
Sunset, the deliberate decision to retire, re platform, or merge a system whose original constraints no longer hold.
Target size, the minimum interactive area for touch/click controls, enforced through spacing/sizing tokens.
Theme, a brand/product skin implemented as semantic alias rebindings, leaving primitives and components untouched.
Three tier token architecture, primitive becomes semantic becomes component, separating raw values, role based meaning, and component scoped overrides.
Token transformation, converting a platform agnostic token source into per platform output formats.
Total cost of ownership (TCO), the full lifetime cost of a system layer, the correct frame for build vs buy.
Type scale, font sizes/line heights/weights defined as tokens.
Usage guidelines, do/don't and when to use documentation requiring human judgment to write and keep current.
Value story, the evidence backed narrative (adoption, hours saved, a11y coverage) justifying the system's funding to leadership.
Variant, a named visual/behavioral version of a component, modeled exhaustively via a variants engine.
Variants engine, a mapping layer declaring the complete relationship between props and styles, preventing undefined state rendering.
WCAG, the Web Content Accessibility Guidelines success criteria (contrast, focus visibility, target size) system components are held accountable to.


Part 5. What A Design System Is.

What a Design System Actually Is.
The illusion of one team: a hundred screens, four teams, one careful person, the system is the contract that makes the illusion hold.

Tier: Beginner Lesson handle: A one page anatomy of a real or chosen design system, labeling each layer and naming the specific drift each layer prevents.

Intuition.

Picture a city.

Not a single building, a city. Thousands of buildings designed by different architects, built by different contractors, funded by different owners, across different decades. And yet you can walk down the street and everything basically coheres: buildings connect to sidewalks at the same elevation, electrical conduits follow the same spec, fire exits exist and work, load bearing walls don't accidentally rest on decorative ones. Nobody had to personally review every blueprint to achieve this. The city built code, a shared set of rules, standards, and constraints that every builder operates inside. When a new building goes up, its architect doesn't reinvent how a door frame works or choose a novel voltage for the power sockets. They inherit those decisions. They build against the code.

A design system is a city's building code, not a single building.

When most people first encounter the idea of a "design system," they picture a component library, a Figma file full of buttons and modals, or an npm package with a component in it. That is a building. A handsome one, maybe. But a building is not a code. The building code is the agreement that defines what all buildings here look like and how they connect. It lives in documents, definitions, enforcement mechanisms, and governance processes, not just in the structures built against it.

This distinction matters more than it sounds like it should. An organization that confuses the building for the code will build a beautiful component library, let three product teams ignore it because nobody governed it, watch it drift out of sync with the Figma files because nobody maintained the sync, and wonder two years later why every new feature still takes forever and looks slightly wrong. The components were never the problem. The absence of a contract was.

That contract, the living agreement binding tokens, components, documentation, and governance into one coherent source of truth, is what a design system actually is.

What's Actually Happening.

The Core Enemy: Drift.

Before we define what a design system is, it helps to understand what it exists to fight. The enemy is drift.

Drift is the slow divergence between design intent and shipped reality. A designer specifies a button at 14px semibold with 12px horizontal padding and a border radius of 6px. An engineer eyeballs it close enough, maybe 13px, maybe the padding is in ems and comes out slightly different at one viewport, maybe the border radius is which rounds to just under 6px in some contexts. No single choice is catastrophic. But across a hundred components, built by a dozen engineers, over three years, the small deviations stack. The shipped product looks like it was assembled by people who'd seen the same reference photo from different distances.

Drift also happens laterally: two teams solving the same problem differently. Team A builds a confirmation dialog with a red "Destructive action" button on the left. Team B builds one with the red button on the right because that's what the engineer remembered from another app. Both are in production. Users who move between surfaces encounter inconsistency that quietly erodes trust, they can't articulate why the product feels slightly off, but it does.

Drift is not caused by carelessness. It is caused by the absence of a shared source of truth. When there is no canonical answer, people make local decisions, and local decisions diverge. The design system is the infrastructure that makes the canonical answer cheap to find and cheap to apply.

What a Design System Is NOT.

Because there's so much conflation in the wild, it's worth naming the things that are often confused with design systems.

A component library is the middle layer of a design system, the coded, reusable UI components. It's a real thing and an important thing, but it is one layer. Without tokens underneath and governance on top, a component library is a collection of opinions with no enforcement mechanism and no maintenance model. It drifts.

A UI kit (typically a Figma library or Sketch file) is a design side artifact. It stores visual definitions of components and may include guidelines. On its own, with no code counterpart and no process for keeping the two in sync, a UI kit is documentation of intent, valuable, but not a system. When the code diverges and nobody notices for six months, the UI kit is contributing to drift rather than preventing it.

A CSS framework is someone else's opinions about visual design, delivered as a stylesheet or utility class system. It can be a useful building block or starting point, but it is not your design language. It does not encode your brand's color decisions, your product's spacing logic, or your accessibility requirements. Reaching for a CSS framework is a build vs buy choice; choosing one does not give you a design system, it gives you a foundation on top of which you still need to build a design system.

A brand guideline captures intent, logo usage, color values, tone of voice, typographic principles. It is essential and should inform your system deeply. But a PDF that says "our primary blue is number 0057FF" is not an implementation. It cannot be consumed by a build tool, it cannot enforce contrast requirements, and it cannot propagate a color change to every surface simultaneously. Brand guidelines define the what; a design system builds the how.

The Definition: A Contract.

A design system is a contract between design and engineering, a shared source of truth that spans both disciplines, binds all surfaces, and defines not just what things look like but how they should be changed and by whom.

The word contract is precise. A contract has named parties (design, engineering, product), defined terms (the token names, the component APIs, the contribution process), an enforcement mechanism (governance, linting, CI checks), and a revision process (versioning, migration guides, deprecation paths). When any of those elements is absent, it is not a contract, it is a suggestion. Suggestions drift.

The Layered Model.

A design system is not flat. It is a stack of layers, and the key insight is that each layer prevents a specific kind of drift. Walking the stack from foundation to surface:

Layer 1: Foundations / Tokens.

The deepest layer is raw design decisions encoded as named data rather than hardcoded values. A design token is a name value pair. The values live in one place. Every other layer references those names.

The drift this prevents: value drift, the quiet divergence between the blue in the Figma file and the blue in the CSS, or the spacing in the iOS app and the spacing on the web. When a token changes, it changes everywhere that name is consumed. Without tokens, a "brand refresh" means a hundred find and replace operations across ten codebases and a Figma file that someone will forget to update.

Tokens themselves are structured in tiers (a topic Rung 2 covers in depth): primitive tokens are raw values, semantic tokens are role named aliases, and component tokens are scoped overrides. For now, understand the layer as: the foundation is named, single source design decisions.

Layer 2: Primitives.

On top of tokens sit atomic components, the smallest, indivisible building blocks: Button, Input, Checkbox, Badge, Icon. Primitives are not assembled from other components. They are the atoms. Their job is to encode correct behavior, correct accessibility semantics, and the full range of interaction states (hover, focus, active, disabled, loading) in one tested, maintained place.

The drift this prevents: behavioral drift, three teams each building their own Button, each forgetting a different interaction state. Team A's button has no ring, so keyboard users can't navigate their flows. Team B's button doesn't handle disabled correctly so it still fires click events. Team C's button has both right, but has hardcoded instead of consuming the token, so it won't update when the brand color changes. Primitives centralize that implementation work.

Layer 3: Compositions.

Compositions are components assembled from primitives, a Card (heading + body text + optional media + actions), a Modal (overlay + dialog shell + header + body + footer), a Dropdown (trigger button + menu list + menu items). Compositions encode common structural patterns, handle the layout between primitives, and expose a clean API that hides their internal construction.

The drift this prevents: structural drift, modals with inconsistent padding, cards with different hierarchy hierarchies, forms where the label input error relationship is assembled differently on each screen. Compositions make the right structure the easy structure.

Layer 4: Patterns.

Patterns are solutions to repeating UX problems that span multiple components. A confirmation flow (trigger action becomes confirm dialog becomes success/error feedback) is a pattern. An empty state (illustration + headline + supporting text + CTA) is a pattern. Pagination is a pattern. Patterns live above the component layer because they encode user facing behavior and decision logic, not just visual structure.

The drift this prevents: interaction drift, the confirmation dialog on one surface requires two clicks to confirm, while on another it requires one, and on a third it doesn't exist at all and the destructive action fires immediately. Patterns encode the team's agreed answers to "how do we handle X?" so every new surface starts from the answer rather than rediscovering the question.

Layer 5: Documentation.

Documentation is not a nice to have. It is a structural layer of the system. Without documentation, the contract exists only in the heads of the people who built it, which means it changes every time someone leaves and it's inaccessible to anyone who wasn't in the room. Good system documentation includes: usage guidelines (when to use this component, when not to), live interactive examples (not screenshots, rendered code), API references (every prop, every token, every accepted value), accessibility notes (what ARIA is in use, what keyboard behavior is expected), and do/don't visual pairs.

The drift this prevents: intent drift, an engineer who knows the Button component exists but doesn't know which variant to use in a destructive context will make a local judgment call. A designer who doesn't know which component maps to their mockup will request a new one rather than using what's there. Documentation makes the system's opinions legible to anyone who needs to apply them.

Layer 6: Governance.

Governance is the operating model: who can change the system, how changes are proposed and reviewed, what standard a new component must meet before it enters the system, how breaking changes are communicated, how the system is versioned and distributed, and what happens when a team wants something that doesn't belong in the system but shouldn't be ignored either.

The drift this prevents: ownership drift, the gradual degradation of the system's quality as undirected contributions add inconsistency, as breaking changes ship without migration guides, as the system falls behind product needs because there's no process for teams to influence it, or as the system bloats with one off components that were easier to add than to say no to. Governance is the immune system. Without it, the system slowly becomes the thing it was built to replace.

Why Organizations Invest.

If a design system is all of that, tokens, primitives, compositions, patterns, documentation, and governance, the obvious question is: why would any organization voluntarily take on that much?

Consistency. Users who navigate a product where every surface looks and behaves from the same source of truth experience coherence. They don't consciously notice it. They do consciously notice its absence, and they call it "feeling janky" or "not polished." Consistency is not an aesthetic preference; it's load bearing for trust.

Velocity. The first design system is slow. The second, third, and hundredth new feature are fast, because the decisions are already made. A team building a new settings page doesn't design the page header from scratch, doesn't implement a custom checkbox, doesn't debate what border radius feels right. They assemble from known parts. The average cost of decisions they don't have to make compounds across every team and every sprint.

Accessibility by default. If a11y is baked into each primitive, correct semantics, correct keyboard behavior, correct ARIA, correct contrast token pairings, then every consumer of that primitive inherits accessibility without doing accessibility work. When a11y is a property of the system, it's not a per feature checkbox that gets deferred when the sprint is full.

Reduced decision fatigue. Design and engineering carry cognitive load proportional to the number of open questions they navigate in a given day. A system that answers "what color is an error state?" and "what spacing goes between a label and its input?" and "does this button have a loading state?" reduces that load. Designers can spend their attention on novel problems. Engineers can spend theirs on business logic.

The cost side. None of this is free. A design system is a product with a roadmap, users, maintenance burden, and ongoing investment. Tokens need to be kept in sync. Components need to be updated when the design language evolves. Documentation needs to be kept accurate. Governance processes need to be staffed. Organizations that treat the system as a one time project, "we build it, ship it, done", end up with a codebase full of deprecated components nobody maintains and documentation that's nine months out of date. The system only pays off if the organization commits to treating it as a product.

The Spectrum, Not the Binary.

It would be a mistake to read all of the above and conclude: "we either have a full design system or we have nothing." Design systems exist on a spectrum, and where a team sits on that spectrum should be a deliberate choice proportional to their situation.

At one end: a small, single surface team of three people might have a shared stylesheet with documented color and spacing conventions. That's a design system in embryo. The team can talk to each other directly, inconsistencies get caught in code review, and the overhead of formal governance would cost more than the drift it prevents.

In the middle: a product organization with two to four teams, multiple surfaces, and designers and engineers who don't share a physical space. Shared token definitions, a component library with documented usage, a lightweight contribution process, and a changelog. This is where most organizations building real products should land.

At the far end: a company with multiple brands, dozens of product teams, mobile and web and desktop surfaces, strict regulatory accessibility requirements, and internal teams who want to contribute. Multi brand token architecture, versioned releases with codemods, dedicated system team, contribution SLAs, instrumented adoption metrics. This is significant infrastructure and it's justified only by the scale it serves.

The question is not "do we have a design system?" The question is "what level of system investment matches our current scale and surface count?" and "what's the next most valuable thing to add?"

The Workflow (Copy This).

Use this workflow to produce the lesson's artifact: a labeled anatomy of an existing or chosen design system.

Step 1: Pick your subject.
Choose a product you know well, an app you work on, an app you use every day, or a well documented public design system (Material Design, the Carbon Design System, the Atlassian Design System, or similar). The artifact works best when applied to something real, because then the gaps are visible.

Step 2: Inventory the screens.
List ten to fifteen distinct screens or views from your chosen product. Don't try to cover everything, cover enough surface to see variation. Note each screen's name and what major UI elements appear on it.

Step 3: Identify the artifacts.
For each screen, list the UI artifacts you can find: individual color values (or token names, if they're visible), typographic sizes and weights, spacing between elements, interactive components, structural layouts, and recurring multi component arrangements (modals, forms, empty states).

Step 4: Sort into layers.
Take each artifact and assign it to a layer:
A named color, size, or spacing value becomes Foundations / Tokens
An atomic, indivisible component (Button, Input, Badge) becomes Primitives
A component assembled from primitives (Card, Modal, Dropdown) becomes Compositions
A repeating UX solution spanning multiple components becomes Patterns
Any written usage rule, API note, do/don't becomes Documentation
Any enforcement mechanism (linting rule, contribution process, version) becomes Governance

Step 5: Name the drift each layer prevents.
For each artifact you identified in a given layer, write one sentence: "Without this, type of drift would occur because mechanism." This is the hard part, and the most valuable part. Naming the drift made concrete is what moves the concept from abstract to actionable.

Step 6: Flag the gaps.
Note which layers are present, which are thin, and which are absent. A healthy system has something at every layer. Gaps are not failures, they're a roadmap.

Step 7: Write the one page anatomy.
Produce the artifact using the template below.

Produce the Artifact.

Pitfalls.

Pitfall 1: Calling a Figma file a design system
The tell: The team says "we have a design system" and points to a shared Figma library. When you ask where the component code lives, or who owns it, or how Figma and code stay in sync, there are no answers.
Fix: Recognize the Figma library as the UI kit layer, real and valuable, but one layer. Ask: what is the code counterpart? What is the governance process? Map what exists against the six layer model and treat gaps as the roadmap, not as proof the system doesn't exist yet.

Pitfall 2: Building components before agreeing on the contract
The tell: Engineering is three sprints into building a component library, but design and engineering haven't aligned on token naming conventions, the contribution model, what "done" means for a component, or which team owns what. Decisions are being made locally and will be expensive to undo.
Fix: Before any component code is written, align on the contract: what are the token naming conventions, what is the anatomy of a component (variant model, interaction states, API surface), what does a component need before it ships, and who owns the system. An hour of alignment prevents a month of rework.

Pitfall 3: Equating a design system with a CSS framework
The tell: A team adopts Tailwind or Bootstrap and announces they now have a design system. When asked what their brand's semantic color tokens are, or where accessibility behavior is defined, or how themes are managed, the answer is "the framework handles that."
Fix: Frameworks are a foundation choice, not a system. They provide layout and utility conventions; they do not encode your product's design language, your brand's tokens, or your governance model. A design system built on top of a CSS framework is fine, but the framework is the concrete slab, not the building code.

Pitfall 4: Treating the system as a one time project
The tell: The system was "launched" eighteen months ago. Since then, no changelog, no roadmap, no new components, and product teams have started maintaining their own internal libraries because the system "doesn't move fast enough."
Fix: Establish from day one that the system is a product with a roadmap, a backlog, and ongoing investment. Assign at least one person whose job includes maintaining it. Set up a contribution model so product teams can propose additions. Review it against product needs quarterly. Systems that don't move become legacy.

Pitfall 5: Over scoping on day one
The tell: The team wants to build a full multi brand, multi platform, versioned, accessible, governed system before shipping anything. Nine months later, there are exhaustive design documents, two prototype component implementations that don't agree with each other, and no production use.
Fix: Match scope to current scale. A two team, single surface product does not need multi brand token architecture on day one. Start with the highest value layer for your current pain point, usually tokens and a small set of primitives, ship it, get feedback, and grow the system against real usage. A small system used is more valuable than a complete system unused.

Pitfall 6: Skipping governance because the team is small
The tell: "We're only four people, we can just talk to each other." Six months later the team is nine people, tokens have been renamed in three different PRs without a migration path, and two engineers have quietly started writing custom components because they couldn't figure out how to contribute a new variant.
Fix: Governance doesn't require bureaucracy. At small scale it can be as lightweight as: one person has the final say on system decisions, changes to tokens require a changelog entry, and new components require a review against the inclusion bar. Write it down. Even the smallest system needs named ownership.

Terms Used.
Design system, the contract binding tokens, components, documentation, and governance into one coherent source of truth for UI, spanning design and engineering.
Drift, the slow divergence between design intent and shipped code, or between two teams solving the same problem differently; the core failure a design system exists to prevent.
Design token, a named design decision stored as platform agnostic data instead of a hardcoded value, so one source feeds every platform.
Primitive component, an atomic building block component such as Button, Input, or Checkbox; the smallest indivisible UI unit.
Composition, a component built from primitives, such as a Card, Modal, or Menu; encodes structural patterns.
Pattern, a reusable solution combining components into a flow, such as a confirmation or empty state pattern.
Governance, the operating model defining who can change the system, how, and to what standard.
Adoption, the degree to which teams and surfaces consume the system instead of reinventing it; the metric that signals a system's real health.
Interaction state, a visual state a component must handle: hover, focus, focus visible, active, disabled, loading.
Accessibility (a11y), the property of being usable by people with disabilities; baked into system components so every consumer inherits it.
Build vs buy, the per layer decision to adopt an off the shelf system, build on headless primitives, or own the full stack.
Bypass, when teams route around the system rather than consume it; a diagnostic signal of friction, gaps, or lost trust.

Going Deeper.

Read:
The original Atomic Design methodology by Brad Frost (available at bradfrost.com) articulates the atoms becomes molecules becomes organisms hierarchy that influenced how the industry thinks about component layering. The vocabulary differs from the one used here, but the structural insight is the same.
Nathan Curtis's writing on design systems (at eightshapes.com) is the most rigorous practitioner level resource on system anatomy, governance, and team models. His series on components and documentation is directly applicable to the artifact you just produced.
The public documentation for any major design system, Material Design, Carbon, Polaris, Primer, is worth reading not just for its content but as an example of documentation as layer done seriously. Notice how each one handles the relationship between tokens, components, and usage guidelines.

Practice:
Take the one page anatomy you produced and share it with a colleague who works on the same product. Ask them to fill in the same template independently. Compare the results, the disagreements are the most informative part. Where did you each place the same artifact in different layers? Where did one of you find a layer present that the other found absent? Those gaps reveal where the contract is most implicit.
If you have access to the codebase, find one component that exists in the Figma file and search for its implementation in code. Trace how many hardcoded values you find versus token references. Count the interaction states. This is a ground truth measurement of the distance between your current state and a fully governed system.

Bridge to Rung 2:
The deepest layer of the system, foundations and tokens, was named in this lesson but not yet opened. Rung 2 is entirely about that layer: what tokens actually are, why they are stored as platform agnostic data rather than direct values, and how to build a complete, consistently named primitive token tier covering color, type, spacing, radius, and elevation. If the anatomy you just produced revealed thin or absent token coverage, Rung 2 is where you build the foundation that everything else will stand on.


Part 6. Design Tokens Primitive Layer.

Design Tokens: The Primitive Layer.
Changing the brand blue shouldn't be a grep and pray exercise: A design token is a named design decision stored as platform agnostic data, one source that every surface reads by name, so one edit propagates everywhere instead of being scattered across files, platforms, and memories.

Tier: Beginner Lesson handle: A complete primitive token set (color ramps, type scale, spacing, radius, elevation) authored as structured data with a consistent naming scheme, plus one platform export such as CSS custom properties.

Intuition.

Picture the kitchen of a large restaurant chain, one with dozens of locations. Every kitchen uses the same supplier catalog. When the head chef writes a recipe, she doesn't write "add the dark reddish brown sauce that tastes faintly of Worcestershire and comes in a bottle with a green label." She writes "add 2 tbsp of Sauce A." Every kitchen has Sauce A on the shelf. The flavor is identical everywhere, because every kitchen sources from the same catalog entry.

Now imagine the opposite: each sous chef memorizes the flavor profile and mixes something close. After six months you have seventeen slightly different brown sauces, none of them exactly matching, and a customer who visits two locations and complains that the dish tastes different. You cannot fix all seventeen versions from one place. You fix nothing, you just accept drift as the natural state.

Design tokens are the ingredient labels. They are the catalog entries that every surface, web, iOS, Android, email, print, motion, data visualization, consults instead of mixing their own guess at a value. The catalog is the single source. Every dish references it by name. When the head chef changes Sauce A, every kitchen gets the update automatically. When a designer changes, every button, every link, every tag badge, every chart series that references picks up the change, without a grep, without a Jira ticket per platform, without hoping that each engineer interpreted "that blue" the same way.

That is the core bargain tokens offer. Keep reading to understand exactly what a token is, why the primitive tier exists as its own layer, and how to build one from scratch.

What's actually happening.

What a design token actually is.

A design token is a named design decision stored as data, separate from where it is used.

Break that definition apart:

Named. The token has a human readable key.. The name is load bearing. It is how every consumer references the value, and it is what survives when the underlying value changes. Code and design both speak the same name; the name is the contract.

Design decision. Not every number in a UI deserves to be a token. A token represents a deliberate choice the team has made about its visual language: this is our primary blue, this is our base spacing unit, this is the large font size. A token answers the question "what is our answer to this design variable?" The value is the answer, but the name encodes the question.

Stored as data. Not buried in a stylesheet, not in a Figma frame, not in a developer's muscle memory. The value lives in a structured source file, commonly JSON, YAML, or a purpose built format, that is readable by both humans and tools, committable to version control, diffable, and transformable.

Separate from where it is used. This is the key move. The token definition is not collocated with the component or screen that consumes it. A button does not own its background color value, it references a token name, and the token definition lives in the token catalog. This separation is what makes one edit propagates everywhere possible.

A single token at its simplest might look like this in JSON:

The name is. The value is a hex string. That is it. The power does not come from any particular format or tooling, it comes from the discipline of having one place where is defined, and every other place reading it by name.

The problem tokens solve.

To understand why tokens matter, first sit with how a codebase without them behaves.

A designer picks a blue for the primary button. A developer hard codes. Two months later, a second developer is building a link component and needs "the primary blue." She either asks the first developer, goes hunting in existing code, or takes a guess. She finds in one file and uses it. A third developer builds a tag badge, finds a slightly different hex from the same Figma file that was apparently updated. A fourth developer is building an email template using a different tech stack; he uses because he cannot import the web CSS.

Eighteen months in, the brand team changes the primary blue. You now need to:
Find every file across web, iOS, Android, email, and marketing that contains any of the three hex variants and one RGB variant of that color.
Verify which uses are intentional primary blue and which are coincidental matches.
Update each one separately, in separate PRs, by separate teams.
Hope nobody misses one.

This is grep and pray. The root cause is not carelessness, it is the absence of a single authoritative name for the decision. Every developer made a local copy of the value and there is no graph connecting them back to a source.

Tokens collapse all of those copies into references. The value lives once. Every consumer holds a name, not a copy of the value. Changing the value changes every consumer simultaneously, without touching any consumer's code.

The same problem appears with spacing. If every component hard codes for padding, and the design system wants to shift the base unit, you hunt down every occurrence. If every component references, you change once. For typography, for border radii, for shadows, the pattern is the same. Magic numbers are the symptom; tokens are the cure.

Platform agnostic source and transformation.

This is the move that makes tokens genuinely cross platform. The structured token source, the JSON or YAML file, contains no platform specific syntax. No px, no sp, no pt, no rem. Just values and names. The platform specific output is produced by a transformation step.

The idea is: one source, many targets. A transformation tool reads the token source and emits CSS custom properties for the web, Swift constants for iOS, XML resources for Android, or whatever the consuming platform needs. You author in one place, the tool does the mechanical work of expressing that value in each platform's idiom.

Style Dictionary is a well known open source tool for this kind of transformation. Qualitatively, it lets you define tokens in a structured format, write (or use built in) transforms for each platform, and run a build step that produces multiple output formats from one source. Mentioning it by name is useful because you will encounter it in real codebases; the important thing to understand is the concept of a transformation pipeline, not any particular tool's API. A minimal Style Dictionary config, at the shape level, looks like this:

One source glob, one platform target, one output format. Adding an iOS or Android platform is another entry in platforms, not a rewrite of the source. Other tools and build scripts accomplish the same thing. The concept is what matters: the source is platform agnostic data, the outputs are platform idiomatic, and the transformation step is the bridge.

This matters because design systems frequently need to serve more than one platform. A web component library that hard codes rem values cannot directly inform an iOS engineer. A token source that stores raw numeric values, say, and a transformation step that appends the right unit for each target platform can. The token catalog is the shared truth; the transformation is the translator.

The primitive (global) tier.

There are three tiers in a mature token architecture. This lesson focuses entirely on the first one: primitives. You will not yet think about what tokens mean or where they are used, that is the semantic layer's job, covered in Rung 3. At the primitive tier, you are doing one thing: building an exhaustive, value named catalog of every raw design value your system needs.

The term "primitive" is used interchangeably with "global token." Both mean the same thing: a token that names a value, not a purpose. is a primitive. It names a position in a color ramp. It says nothing about whether that blue is used for primary actions, for links, for informational badges, or for chart lines. It is just a named step in a range of blues.

This distinction, value names, not purpose names, is the defining characteristic of the primitive tier. is correct at this tier. is not. bakes a semantic meaning (primary action) into what should be a raw value entry. You will see why this matters when you get to theming in Rung 4, briefly, mixing semantics into primitives makes theming fragile.

Primitives are the ingredient stock. You do not label a jar "goes in the sauce", you label it "thyme." The meaning of thyme within a given dish is semantic knowledge, stored in the recipe (semantic tokens), not in the jar.

What belongs in a primitive token set.

A complete primitive set covers five categories. Here is each one with the right level of depth for this rung.

Color ramps. For each hue in your palette, your brand blue, gray, red, green, yellow, and any others, you define a graduated scale from lightest to darkest. A typical scale runs from 50 or 100 at the very light end through 900 or 950 at the very dark end, with the "base" value somewhere in the 400 600 range. Each step gets a name. You want enough steps that you will never need to invent a new value that falls between two steps; you want few enough that the catalog does not become unwieldy. Nine to eleven steps per hue is common. The exact count is less important than having consistent step sizes, the perceptual gap between adjacent steps should feel roughly equal.

You define ramps for every hue you use: your brand colors, your neutrals (typically a gray ramp, sometimes a warm and cool gray), and your semantic hues (red for danger, green for success, yellow/amber for warning, blue for informational). Including the semantic hue ramps at the primitive tier is correct, you are not saying red is used for danger here, you are just giving the system a set of reds to work with. Rung 3 will bind to and to.

Type scale. Your typography tokens cover font sizes, line heights, font weights, and letter spacings. Font sizes are the most critical: you need a scale that covers everything from the smallest label or caption through display level headings. A type scale is typically expressed as a ratio (each step multiplies by some factor) or as a manually curated set of values that your designer has selected for optical balance. You name steps numerically, up to however many you need. Associated line heights can be tokenized as a separate scale or paired with font sizes depending on your tooling. Font weights are typically small in number and named by weight value. Letter spacings might be.

Spacing scale. Your spacing tokens are the values used for margins, paddings, gaps, and any other layout dimensions. They should follow a consistent mathematical relationship, typically multiples of a base unit (4px or 8px are common base units in the industry, though the right choice depends on your design). A numeric scale: through (or similar). The key discipline is that every spacing value in your system comes from this scale. If a component needs 12px of padding, you have a for 12px; the component does not hard code 12. If 12px is not in your scale, you add it, but you do not leave it as a magic number.

Radii. Border radius tokens: the values used for rounding corners. These are typically small in number, you might have (0), (pill/circle). Or you might use a numeric scale, (for pill). Radii are simpler than color or spacing and do not require a large ramp, but they still need to be tokenized to stay consistent across components.

Elevation. Shadow tokens: the values that express depth hierarchy, how high off the surface a component appears to "float." Elevation typically runs from flat (no shadow) through low, medium, and high. Each step is a shadow definition (offset, blur, spread, color). Depending on your design language, you might have three to six named elevation levels. In platforms that use elevation differently (Material Design uses elevation numerically), the naming and count may differ, but the principle, named, consistent values rather than ad hoc shadow specs per component, is the same.

Naming discipline.

The names you choose at the primitive tier will propagate everywhere. Poor naming creates confusion and forces consumers to either memorize arbitrary codes or go hunting in the catalog repeatedly. Good naming is systematic, obvious, and covers every value the system uses.

Consistency. Every token in the same category should follow the same naming pattern. If color tokens are, they should all be. Not some as, some as, and some as. Inconsistency is a cognitive tax every consumer pays on every use. It also signals to consumers that the catalog was assembled without discipline, which erodes trust in the whole system.

Completeness. Gaps in the primitive catalog are dangerous. If your spacing scale skips from (16px) to (24px) without a (20px), any component that needs 20px of spacing cannot find a token. The consumer is forced to either use a neighboring token (introducing visual inconsistency) or hard code 20px (creating a magic number the catalog now cannot track). A complete primitive set means a consumer can always find what they need without going outside the catalog.

Numeric scales vs. t shirt sizes. There is a real tradeoff here, worth understanding.

Numeric scales, have a big advantage: you can always insert new steps without breaking names. If you need a step between 200 and 300 later, you can add without renaming anything. The numbers are also machine sortable and give consumers a clear mental model of relative size.

T shirt sizes, are more readable in code and design tools. "Give the button padding of md on the sides" reads more naturally than "give it space 400." But t shirt sizes have a critical flaw: they cannot grow. Every system that starts with xs/sm/md/lg/xl eventually needs something between two existing sizes. You end up with, or worse, a new name that breaks the pattern. Many mature design systems that started with t shirt sizes eventually migrated to numeric scales for exactly this reason.

A common pragmatic choice: use numeric scales for the source/primitive catalog, and optionally expose semantic aliases with readable names at the semantic tier. That way primitives are stable and extensible, while consuming layers can have names that read well.

What the primitive tier is not responsible for.

This is worth stating explicitly because it is one of the most common beginner mistakes.

The primitive tier does not assign meaning. is not "the primary action color." is not "the danger text color." is not "the component padding." Those assignments are the semantic layer's job. Primitives are a vocabulary of values. Semantics is a grammar that assigns those values to roles.

If you start baking semantic meaning into your primitives, naming a token instead of, naming a token instead of, you have skipped the primitive tier and created something between primitive and semantic. This will cause you pain when you try to build theming: if your dark theme needs a different shade of blue for primary actions, you are now stuck because your primitive is named after its purpose. You cannot rebind it without renaming it. The clean separation of primitive (what the value is) from semantic (what it means in context) is the architecture that makes theming sane. Keep it clean here.

The spectrum from simple to complete.

Not every team needs a fully engineered multi platform token pipeline on day one. There is a spectrum of maturity, and starting smaller is fine, as long as you start.

At the low end: a single CSS file with custom properties, maintained by hand, covering the major color, spacing, and type values. This is better than no tokens at all. It is a single source for the web. It does not transform to other platforms, and it requires manual discipline to keep organized, but it gets the core job done.

In the middle: a JSON or YAML source file, version controlled, with a build script that emits CSS custom properties (and possibly one other platform target). A small team can start here and grow toward more platforms as needed.

At the high end: a multi platform transformation pipeline, separate token packages published to an internal registry, potentially JSON to CSS/Swift/Kotlin/etc. outputs generated in CI, with tooling to validate naming and catch conflicts. This is what a large org with multiple platform teams needs.

The lesson you are here to learn lives in the middle: authored as structured data, exported as CSS custom properties. That is the handle for this rung. You do not need to solve the full multi platform problem to ship value today.

The workflow (copy this).

Use these steps to build your primitive token set from scratch.

Step 1: Audit existing values.
Before you author tokens, survey what values are actually in use. Collect: every distinct color, every font size, every spacing value, every border radius, every shadow definition. The goal is not to canonize everything you find, much of it will be drift. The goal is to understand the full range of values the system needs to cover.

Step 2: Define your ramps and scales.
For each category, decide on the scale structure:
Color: which hues do you need ramps for, and how many steps per ramp?
Type: what font sizes does the design use, and what relationship do they follow?
Spacing: what is your base unit, and how many steps do you need?
Radius: how many distinct levels of corner rounding exist in the design?
Elevation: how many shadow levels does the design use?

The designer and engineer should agree on this together. This is a design decision, not a developer decision.

Step 3: Pick a naming convention and write it down.
Before you author a single token, decide: what is the naming pattern for each category? Write it down somewhere the whole team can see it. A few common patterns:
Colors, e.g.,
Spacing, e.g.,
Font size, e.g.,
Font weight, e.g.,
Radius, e.g., or
Elevation, e.g.,

The exact convention matters less than applying it consistently. Write it down before you start.

Step 4: Author the token source.
Create a structured source file (JSON is common and readable by most tooling). Organize it by category. Write every token according to the naming convention from Step 3. Include every value from the ramps and scales you defined in Step 2. Do not add semantic names here, keep it value named.

Step 5: Review for completeness and naming.
Before exporting, check:
Are there gaps in any ramp or scale?
Are all names consistent with the convention?
Have any semantic meanings crept in (e.g., instead of )?
Is every value that exists in the design represented in the catalog?

Step 6: Run the export.
Use your chosen transformation approach (a build script, a tool like Style Dictionary, or a direct template) to emit the target platform output. For web, CSS custom properties are the standard output. Verify the output looks correct before committing.

Step 7: Commit to version control and share.
The token source and the generated outputs should both live in version control. Document the naming convention somewhere discoverable, even a short comment block at the top of the source file is better than nothing. Share the exported file with the team as the authoritative source.

Produce the artifact.

The artifact for this rung is a complete primitive token set in JSON, plus the CSS custom properties it exports to. Below is a template covering all five categories. Customize values to match your design, this is a structure, not a prescribed palette.

Token source (JSON).

Exported CSS custom properties.

Naming convention reference (keep this beside the source file):

Pitfalls.

Pitfall 1: Tokenizing values you will never reuse
The tell: your token catalog includes things like as a primitive, or a one off hex used in a single illustration.
Fix: Primitives are only the values that appear more than once or that belong to a defined scale. If a value is genuinely one off, leave it local to the component. Tokens are not a mandate to name everything, they are a mandate to name shared decisions. Adding one off values to the primitive set adds noise without adding leverage.

Pitfall 2: Inconsistent naming across categories
The tell: some tokens use hyphens, some use underscores, some omit the category prefix; some steps are named with padded zeros (blue 050), others are not (blue 50); some categories use numeric steps, others use t shirt sizes within the same catalog.
Fix: Write down the naming convention before you author a single token, and review the full catalog against it before exporting. Inconsistency in naming is paid in confusion on every consumer interaction. It also signals that the catalog is not maintained with intention, which reduces the team's trust in it.

Pitfall 3: Baking semantics into primitive names
The tell: a token named or or in the primitive tier.
Fix: Primitive names describe values, not purposes. is correct. is a semantic name that belongs in the semantic layer. If you conflate them, you will hit a wall when you try to support multiple themes: your dark theme needs a different value for "primary blue," but your token is named after its purpose, which now forces a naming collision or a messy workaround. Keep primitives purely value named, that separation is the foundation theming depends on.

Pitfall 4: Too few steps in a color ramp
The tell: a five step ramp (100/300/500/700/900) where adjacent steps have a large perceptual gap, forcing consumers to use semantic tokens for what should be primitive variation, or to reach outside the catalog entirely.
Fix: Most hues need nine to eleven steps to give semantic and component layers sufficient granularity for backgrounds, borders, text, and hover states without gap filling with magic numbers. If you find consumers hard coding colors that fall between two ramp steps, your ramp needs more steps. Add them to the catalog; do not let them stay as magic numbers.

Pitfall 5: Treating px values as cross platform without a transformation step
The tell: a token source that contains as a value, which then gets used directly on iOS (where points, not pixels, are the unit) or Android (where sp/dp are used), with the platform specific string misinterpreted or stripped.
Fix: If you are delivering tokens to multiple platforms, store raw numeric values in the source and let the transformation step append the unit appropriate to each target. On web. On iOS: (points). On Android. The transformation tool handles this, your source file should not. Alternatively, if you are genuinely web only for now, px in the source is fine, but document this assumption explicitly so the decision is visible when mobile platforms come into scope.

Pitfall 6: Gaps and missing categories
The tell: consumers of the primitive catalog regularly ask "is there a token for X?" and the answer is "no, just use whatever is close." Your token catalog is supposed to be exhaustive, if common design decisions fall outside it, the catalog is not doing its job.
Fix: Treat missing tokens as bugs, not edge cases. If a designer or developer needs to reach outside the catalog to express a valid design decision, add that value to the catalog. A gap in the primitive set always produces magic numbers downstream. Review the catalog when a new category of component is being built and check whether the primitives it needs are all present.

Terms used.
Design token, A named design decision stored as platform agnostic data instead of a hardcoded value, so one source feeds every platform.
Primitive token (global token), The raw, value named tier of tokens: a flat, exhaustive palette of colors, type, spacing, radii, and elevation. Names describe what the value is, not what it means in context.
Semantic token (alias token), A token named for its role  that points at a primitive, forming the seam along which theming happens. Not the focus of this lesson, covered in Rung 3.
Token transformation, Converting one structured token source into per platform outputs (CSS custom properties, iOS constants, Android resources, etc.). Style Dictionary is one widely used tool for this. The concept is: one source, many targets, with a build step as the bridge.
CSS custom properties, Native CSS variables (declared on a selector, consumed via ), the standard mechanism for delivering token values on the web at runtime.
Color ramp, A graduated scale of a single hue from light to dark, with named steps (e.g., through ), providing the raw color vocabulary for the semantic layer to draw from.
Type scale, The set of font sizes (and related line heights and weights) defined as tokens, covering the full range of text levels the design system needs.
Spacing scale, The set of spacing increments defined as tokens, typically following a base unit multiplied across steps, so all margin, padding, and gap values come from a shared vocabulary.
Elevation, The visual depth of a surface, expressed through shadow tokens, running from flat through progressively higher "levels" of apparent depth.
Drift, The slow divergence between design intent and shipped code, or between two teams solving the same problem differently. The core failure tokens exist to prevent.
Magic number, A raw hardcoded value (hex, pixel count, etc.) in code or design that has no name, no documentation, and no traceable connection to the canonical source of that decision.
Aliasing, Pointing one token at another (a semantic token at a primitive) so re skinning means rebinding aliases rather than editing components. Previewed here; covered fully in Rung 3.

Going deeper.

Read: Survey a real world token catalog, the Figma variables panel of any major design system that has been open sourced (Material Design, Atlassian Design System, and Adobe Spectrum all publish their token structures publicly) to see how their primitive tiers are organized. Pay attention to naming patterns and ramp step counts.

Practice: Take an existing component in a codebase you work in and audit it for magic numbers: every hardcoded color, spacing value, font size, and border radius. Map each one to the token it should be referencing. If the token does not exist yet in your catalog, add it. This exercise will reveal gaps in your primitive set more vividly than any top down planning exercise.

Practice: Write the full token source for a small design system, just two or three brand colors, a gray ramp, a type scale, a spacing scale, and radii, and then write a simple build script (even a Node script with no dependencies) that reads the JSON and emits a CSS custom properties file. Go through the full loop at least once manually before relying on a tool. You will understand the transformation concept at a much deeper level.

Bridge to Rung 3: You now have an exhaustive palette of named values. But a palette is not enough. A button cannot reference directly, because the moment you want a dark theme, might still look fine on a light background but catastrophically wrong on a dark one. What you need is a layer that says "the primary action background color is whatever value is appropriate for the current theme and mode", and binds that to in light mode and in dark mode. That layer is the semantic token layer. Rung 3 covers the three tier architecture (primitive becomes semantic becomes component), how aliasing works, and how naming tokens by role instead of value makes theming tractable.


Part 7. Semantic Token Layers.

Semantic Token Layers and Aliasing.
Re skinning should mean rebinding aliases, not touching components: the three tier token architecture separates raw values, role based meaning, and component scoped overrides so that an entire theme swap is purely a data change.

Tier: Novice Lesson handle: A flat primitive set refactored into a three tier architecture covering all token categories, with a written rule for what earns a semantic alias.

Intuition.

Imagine you are painting a house. In your garage you have fifty paint cans, each labeled with a precise color code. Those are your primitives, raw, accurate, exhaustive. You know exactly what pigment is in each can.

Now imagine handing those can labels to the painters working on different rooms and telling them to figure it out. One painter uses for the front door. Another uses it for a warning stripe in the hallway. A third uses it for a holiday decoration in the den. The color code is identical, but the intent is wildly different in each room, and nobody wrote it down.

Next year, the homeowner decides to go with a cooler palette. You have to call every painter and ask: "Which rooms did you use in, and did you mean it as a warning, a brand accent, or holiday decoration?" Half of them have left the project. The institutional knowledge is gone.

Semantic tokens are the solution to this. Instead of handing painters raw can labels, you post a chart on the wall:
wall color becomes
trim color becomes
danger accent becomes

Now each painter picks up the instruction "paint the walls " without ever looking at a can label. When the homeowner switches palettes, you walk up to the chart and change three lines. Every painted room in the house updates correctly because everyone was pointing at the chart, not at the cans.

That chart is your semantic token layer. The can codes are primitives. The chart entries are aliases. The house is your product. The rooms are your components.

What's actually happening.

The three tiers, defined precisely.

A mature token architecture has three tiers. Each has a distinct job, and the boundaries between them are where the system's power lives.

Tier 1, Primitive tokens

Primitives are the complete, exhaustive, value named inventory of every raw design decision your system can make. They are named after what they are, not what they do. They don't reference other tokens. They point at a final value: a hex code, a pixel measurement, a millisecond count.

The primitive tier is allowed to be large. A well maintained color primitive set might have ten hues times ten steps each, a hundred color tokens. That is fine. Primitives are an internal inventory. Consumers should almost never reference them directly.

Tier 2, Semantic tokens

Semantic tokens are named after what they mean in the interface. Each one points at a primitive. The semantic token does not hold a value; it holds a reference.

This is the aliasing tier. It is the seam along which theming happens. When you want to support a dark mode, you do not touch a single component. You create a second set of semantic alias bindings where might point at instead of, and the entire product re renders correctly because every component consumes the semantic token, not the primitive.

The semantic tier is the most important tier to get right. It is where you commit to a vocabulary of intent.

Tier 3, Component tokens

Component tokens are optional and scoped to a specific component. They point at semantic tokens (not primitives directly, as a rule). They exist when a component needs to be customizable at a granularity finer than the semantic tier allows, typically when you're building a white label system where partners want to restyle individual components without affecting the global semantic palette.

Component tokens are a surgical tool. They are not the default. Most components in most systems do not need a dedicated component token tier; they read directly from semantics and are done.

Why the indirection is worth it.

An indirection layer costs you something. Every alias is another layer of abstraction a newcomer must trace through. You must acknowledge this honestly: the three tier architecture is not free.

What you get in return is the ability to change the meaning of a visual property everywhere it appears, simultaneously, without touching component code. This is the theming seam. You change one alias binding. Every component that referred to that semantic token updates. Every platform that consumed that token, web, iOS, Android, print, updates from the same source.

The tradeoff is worth it specifically in three situations: (a) you need more than one theme, (b) you need dark mode or density modes, or (c) you want to communicate intent in the token name itself so engineers don't have to guess what means in context. In any of those cases, the indirection pays for itself many times over.

If you have a single brand, single mode, small team product and you are still in rapid experimentation, a two tier architecture (primitives plus a thin semantic layer for color only) may be entirely appropriate. Don't build all three tiers on principle alone.

Naming by role, not value.

The single most important discipline in semantic token naming is: the name must describe the role, never the value.

is a good semantic name. It tells you where to use it (text), what role (primary, most prominent, highest contrast). It could point at in light mode and in dark mode. The name remains true in both cases.

is not a semantic name. It is a primitive leaked into the semantic tier. If you flip to dark mode and gray 900 is now on a dark background, the name is a lie.

is not a semantic name either. It encodes a value adjective ("dark") instead of a role. Dark relative to what? In dark mode, is dark text still valid? You'll end up with tokens whose names actively mislead you.

The role naming rule also kills hardcoded references. When an engineer types directly into a component stylesheet, they have bypassed the entire system. When they type they have expressed intent and left the system free to manage the value. Hardcoded values are the primary source of drift between design and code. Semantic naming, enforced consistently, eliminates the temptation because the token name is more readable than the hex code.

Full category coverage.

A common mistake when building the semantic tier is to stop at color. Color is the most visible category and gets the most attention, but a system that has semantic color tokens and hardcoded border radii is still only half baked. Every category that can vary by theme or by mode needs semantic coverage.

Here is the complete inventory of categories and the judgment calls each requires.

Color

The widest category. Typical role buckets: background (surface, page, sunken, overlay, danger, warning, success, info), foreground/text (primary, secondary, disabled, inverse, danger, warning, success, link), border (default, focus, danger), interactive (fill, hover, pressed, disabled). Cover all semantic states explicitly. Do not leave "warning text color" as a use of primitive guess.

Typography

Font family, font size, font weight, line height, letter spacing all need semantic names if they vary by context. The primitive type scale might be, etc. Semantic tokens express the role those sizes play.

Spacing

The most used category after color. Primitives are a scale. Semantic tokens name the inset, gap, or stack role: (padding inside a container), (vertical gap between stacked elements), (horizontal gap). Whether you need this full semantic coverage for spacing depends on your system's variability; many teams keep a single primitive scale and reference it consistently without aliasing. Make the call based on whether spacing roles change across modes.

Sizing (width/height)

Interactive target sizes, icon sizes, avatar sizes. These often map directly to spacing primitives at the primitive tier, but semantic naming communicates purpose.

Border radius, as primitives. Semantic aliases: (buttons, inputs), (modals, drawers). This category is one where theming has real value, a design language can shift from sharp to rounded by rebinding four aliases.

Border width, as primitives. Often promoted directly to semantics as. Rarely needs a deep semantic layer, but should not be hardcoded.

Elevation and shadow

Shadow primitives, (expressing a CSS box shadow value). Semantic tokens. These communicate stacking intent and ensure consistent layering across the product.

Z index

A frequently forgotten category. Z index values hardcoded in components are a collision waiting to happen. Primitive tokens, etc. Semantic tokens. Every team has experienced a tooltip appearing behind a modal because two components raced for z index supremacy using magic numbers. A semantic z index system ends that permanently.

Motion: duration and easing

Duration primitives: (very fast, 100ms), (visible, deliberate). Easing primitives. These are genuinely primitive, they name a physical value or curve.

Semantic motion tokens communicate when an animation happens and at what weight: (a quick UI response), (a deliberate overlay appearing), (a looping ambient animation). Easing lives at the primitive tier in most systems because the curve itself is the concept. But some systems define semantic easing tokens to pair duration and easing together as a single motion concept.

Motion tokens are also where reduced motion behavior lives. A semantic token can resolve to when the user's operating system preference is. This is one of the most powerful things a token system can do for accessibility, bake the accommodation into the data layer so no component author has to remember to check the preference.

Which categories live at which tier.

Not every category needs all three tiers equally.

Easing curves are almost always primitives only. They name a physics concept. You rarely need a semantic alias for because the primitive name already communicates intent clearly. The exception: if your brand has a signature easing curve that must be applied to all interactive elements and you want to swap it in a rebrand, a semantic alias earns its keep.

Z index is purely semantic (or even component tier) in practice. Raw integers are not useful as primitives because their meaning is entirely relational. You want named layers, not numbers.

Color needs all three tiers most urgently. The primitive to semantic indirection is where color theming lives.

Typography often needs two tiers (primitive scale + semantic role names) but rarely a full component tier except in white label systems.

Spacing and sizing are often kept at one or two tiers depending on variability. If your spacing scale does not change across modes, semantic aliasing of spacing adds friction without a corresponding benefit.

The earns an alias rule.

Write this rule down, literally, and add it to your system's contribution guidelines:
A semantic alias earns its place if the indirection buys at least one of: (1) theming, the value changes across themes or modes, (2) reuse, multiple components share one named role and would otherwise reference the same primitive in parallel, (3) clarity, the role name communicates intent that the primitive value cannot.

If none of those three conditions are met, the alias is just a longer name for the same thing. It adds cognitive load without return. A semantic token that is a strict one to one rename of a primitive, pointing forever and unconditionally at, is not adding a theming seam, it is adding noise. Delete it or generalize it.

The flip side is also true: if you have a concept that clearly changes across modes (background color in dark mode) or is shared by many components (the default interactive focus color), it absolutely must be a semantic token. The rule cuts both ways.

The spectrum: two tier minimal to over engineered four plus tiers.

No architecture is universally correct. The right depth depends on your system's scope.

Two tier minimal, Primitives plus a single semantic color layer. Everything else (spacing, motion, radius) lives at the primitive tier and is referenced directly. This is appropriate for small, single brand systems early in their lifecycle. It is fast to build, easy to understand, and gets you most of the benefit for color theming. The cost: you cannot theme non color properties easily.

Three tier standard, The full architecture described in this lesson. Primitives, semantics covering all categories, optional component tokens for high variability components. The right choice for a design system serving multiple products, brands, or modes.

Four plus tiers, A fourth tier sits between semantic and component tokens, usually called a "pattern tier" or "density tier." In practice, this is usually unnecessary and becomes a maze. If you find yourself reaching for a fourth tier, interrogate whether the semantic layer is doing its job. Over aliasing creates indirection chains so long that engineers can no longer trace a token back to its final value without a tool.

The workflow (copy this).

Follow these steps in order when refactoring a flat primitive set into a three tier architecture.

Step 1: Audit all current primitive usage.

Pull every raw value currently hardcoded in your component stylesheets or used as flat token references. Group identical values together. You will often find that appears eighty times in twelve different contexts, most of them unlabeled.

Step 2: Group usages by role.

For each cluster of identical values, ask: what is the purpose of this value in each usage? Is it always "the primary text color"? Sometimes "the card border color" and sometimes "the icon color"? Separate usages that share a value but serve different roles. They will need different semantic tokens even if they point at the same primitive today, because in a future theme they may diverge.

Step 3: Name the semantic tokens.

Using the naming by role discipline, write a semantic name for each identified role. Follow a consistent taxonomy: or. Examples.

Step 4: Write the alias bindings.

For each semantic token, write the primitive it points at. Keep this mapping in a structured format, JSON, YAML, or whatever your token transformation tooling consumes. Be explicit: every semantic token gets exactly one primitive as its value in each theme/mode.

Step 5: Identify component tokens (if needed).

Review your component inventory. Which components have style properties that partners or product teams need to override at a granularity below the semantic tier? Create component tokens sparingly, only for those properties, pointing at semantics.

Step 6: Rewrite consumers.

Update every component stylesheet to reference semantic tokens instead of primitives or hardcoded values. This is the migration step. Run it component by component, not all at once. Verify visually as you go.

Step 7: Write and publish the alias rule.

Document the rule for what earns a semantic alias and put it in your contribution guidelines. Every future token addition must pass this rule before it ships.

Step 8: Set up enforcement.

Add a lint rule or CI check that flags any component referencing a primitive token directly (outside of the semantic layer definition file itself). The primitives file is read only to components. This enforcement keeps the architecture honest over time.

Produce the artifact.

Your deliverable is two things in one: a structured token file demonstrating the three tier architecture across all categories, and a written alias rule. Here is a template covering all categories. Fill in your own values.

Written alias rule (copy this into your contribution guide).

Pitfalls.

Pitfall 1: Semantic tokens that are just renamed primitives

The tell: you have that maps to in every theme, every mode, with no variation ever planned. The name changed but the indirection bought nothing.

Fix: Delete it and have components reference the primitive directly, or generalize the alias to a role that could actually vary, which could become a very dark gray in dark mode. The role name reveals intent; the value name disguises it.

Pitfall 2: Missing categories, forgetting motion and z index

The tell: Your token file has forty seven color semantics and zero motion or z index entries. Engineers are writing and directly in component files.

Fix: Add and semantic tokens up front, even if the first system is light mode only. Add named z index layers. These are cheap to add early and very expensive to retrofit into a mature codebase.

Pitfall 3: Over aliasing, a semantic token for every primitive

The tell: Your semantic file has 400 entries and more than half of them are never shared across components. is not a semantic token; it is a component token at best.

Fix: Apply the alias rule ruthlessly. A semantic token is a shared, role named concept. If only one component uses it and the name encodes that component's identity, move it to the component token tier or eliminate it.

Pitfall 4: Component tokens for everything

The tell: Every component has its own tier 3 token file., all pointing at semantics, all with no theming differentiation from the semantic layer. You have doubled the token count with no benefit.

Fix: Default to having components consume semantics directly. Add component tokens only when a consuming team needs to override a specific component's styling independently of the global semantic palette, typically in white label or partner customization contexts.

Pitfall 5: Circular or ambiguous role names

The tell: You have both and and nobody can agree which to use for body text. Or you have and because the original author didn't commit to named roles.

Fix: Define your role vocabulary in writing before creating tokens. Establish clear definitions: primary = highest hierarchy/contrast, secondary = supporting, tertiary = decorative or low emphasis. Enforce these definitions in review. Ambiguous names cause just as much drift as hardcoded values.

Pitfall 6: Treating the three tier architecture as a rule rather than a tool

The tell: Your system is one product, one brand, one mode, and you're building a full three tier architecture with 60 component tokens on week two, because "that's how design systems are done."

Fix: Start minimal. Build the primitive tier completely. Add semantic aliasing for color immediately, because dark mode or brand variance is almost always coming. Add semantic aliasing for other categories when the theming need materializes. Add component tokens only when a specific partner customization need arises. Let the architecture grow in response to actual requirements, not anticipated ones.

Terms used.
Design token, a named design decision stored as platform agnostic data instead of a hardcoded value, so one source feeds every platform.
Primitive token (global token), the raw, value named tier of tokens: a flat, exhaustive palette of colors, type, spacing, radii, elevation, and motion.
Semantic token (alias token), a token named for its role  that points at a primitive, forming the seam along which theming happens.
Component token, the optional third tier, scoped to a specific component, that points at semantic tokens and exists for fine grained partner or product team customization.
Three tier token architecture, the structure primitive becomes semantic becomes component that separates raw values, role based meaning, and component scoped overrides.
Aliasing, pointing one token at another (semantic at primitive) so re skinning means rebinding aliases rather than editing component code.
Token transformation, converting one structured token source into per platform outputs (CSS custom properties, iOS, Android, JSON).
Color ramp, a graduated scale of a hue (e.g. through ) used as primitive color values.
Type scale, the set of font sizes (and related line heights and weights) defined as tokens.
Spacing scale, the set of spacing increments defined as tokens, often numeric or t shirt sized.
Elevation, the visual depth of a surface, expressed through shadow tokens.
Motion tokens, duration and easing values that standardize animation across the system and can encode reduced motion behavior.
Drift, the slow divergence between design intent and shipped code, or between two teams solving the same problem differently; semantic naming reduces drift by making intent legible.
Reduced motion, the user preference to minimize animation, respected through motion tokens that can resolve to zero duration when the preference is active.

Going deeper.

Read: The design token specification work happening in the W3C Design Tokens Community Group (search the public GitHub) describes a formal format for expressing tokens, aliases, and composite types, understanding the direction of standardization is worth an hour.

Practice: Take an existing stylesheet in your codebase (pick something mid sized: a card or a form field) and trace every raw value back to either a primitive or a hardcoded literal. Categorize each one by role. Write the semantic alias for each. Count how many of them collapse into shared semantic tokens versus needing unique ones. The ratio will tell you how much aliasing your codebase is missing.

Practice: Write your alias rule in a single paragraph and show it to a colleague who works on the system. Ask them to apply it to five proposed token additions. Where they disagree with your judgments, you've found an ambiguity in the rule, refine it until the rule produces consistent decisions without a conversation.

Bridge to Rung 4, Theming and Modes: You have now built the seam. Rung 4 uses it. A theme is nothing more than a second (or third, or twentieth) set of semantic alias bindings that points the same semantic token names at different primitives. A mode, dark, high contrast, compact, is a variant within a theme. The next lesson covers how to structure those alternate bindings, the runtime versus build time delivery tradeoff, and the flash of wrong theme problem that appears in server rendered applications when the token bindings arrive a frame too late.


Part 8. Theming And Modes.

Rung 4, Theming and Modes.
Dark mode without the nightmare: Swap every visual look in your system by rebinding a single layer of aliases, never by forking a component.

Tier: Novice Lesson handle: A working light/dark plus one alternate brand theming setup driven entirely by rebinding semantic aliases, including mode detection, user override, persistence, and a flash of wrong theme mitigation.

Intuition.

Picture a theatrical lighting rig. A Broadway stage has dozens of instruments, a spotlight here, a wash there, a back light, a floor fill. Each one is connected to a dimmer board. The actors, the set, the blocking, none of that changes between shows. What changes is the cue sheet: a list of which dimmer gets what value for each scene. Want a warm afternoon in act one and a cold midnight in act three? You update the cue sheet. You do not repaint the set or hire different actors.

A design system's token architecture is that lighting rig. Primitive tokens are the individual instruments, every raw color, spacing step, and radius you will ever use. Semantic tokens are the dimmer board, each one is a named channel (color background surface, color text primary, color border interactive) that, at any moment, is patched to one instrument. A theme is a cue sheet: a document that says "for this brand, patch these channels to these instruments." A mode, light, dark, high contrast, compact, is a scene change within the same show.

When a user toggles dark mode, exactly one thing changes in your system: which primitive each semantic alias points at. The components never change. The spacing never changes. The interaction logic never changes. The set dressing is the same. Only the cue sheet is swapped.

This is the mental model you must hold throughout this lesson. Every decision here is a consequence of it.

What's actually happening.

Theme vs. mode, not the same word.

These two terms get conflated constantly, and the confusion causes architecture mistakes. They are distinct axes.

A theme is a brand or product skin. If your organization runs two products, say, a consumer app and an enterprise dashboard, they may share every component but look entirely different. Different brand colors, different typographic personalities, different border radius sensibilities. Each of those looks is a theme. Themes sit at the top of the axis: they define the overall identity.

A mode is a variant within a theme. Light and dark are the most common, but high contrast (for accessibility), comfortable vs. compact density, and even print are also modes. A theme can have multiple modes. Your enterprise theme has a light mode and a dark mode. Your consumer theme has a light mode, a dark mode, and a high contrast mode for accessibility compliance. The two axes are independent.

When you model this in your token files, you end up with a matrix:

Each cell in that matrix is a complete set of semantic alias bindings. The primitives underneath do not change per cell, only which primitive each alias points at.

The most important architectural discipline that follows from this: a theme or mode rebinds only semantic aliases. Primitives stay untouched. Components stay untouched. If you find yourself writing component level code that says "if the current theme is enterprise, render this differently," you have broken the cardinal rule and you will pay for it in maintenance.

Why the cardinal rule matters so much.

Think about what happens when you break it. You have a Button component. You add a prop check. Now you have one component that is actually two components, it has a branch. Multiply that by forty components and three themes. You now have a maintenance matrix of one hundred and twenty invisible components living inside forty files. Every new theme means touching every component file. Every component change must be tested across every theme. You have forked your components by stealth.

The three tier token architecture from Rung 3 exists precisely to prevent this. If your semantic tokens are well modeled, every visual difference between themes is already captured as a data difference (which alias points where), not a code difference. The component renders and does not know or care whether that is in the consumer theme or in the enterprise theme. The theme definition is a data file. Components are data agnostic machines.

Runtime theming.

The most common modern approach on the web is runtime theming via CSS custom properties. The idea is straightforward.

During your token pipeline build, you emit a CSS file for each theme/mode combination that sets every semantic alias as a custom property on a scoped selector, usually the root element or a data attribute:

Your components consume only the custom property names, never raw values:

When you want to switch themes or modes, you update the and attributes on the root element. The browser resolves every custom property fresh. One JavaScript call, zero component re renders in most frameworks, instant visual update.

The great advantage of runtime theming is that you ship one bundle. Every theme and mode is in that bundle. The user does not have to reload or re fetch anything to switch. This makes user controlled switching (the toggle in the settings menu) completely seamless. It also means you can build theme switching tooling, a preview in your documentation site, an admin tool for white labeling, without any server involvement.

The cost is bundle size: you are shipping the values for every theme and mode up front, even ones the current user will never use. For most systems this cost is trivial, token files are small. But for a system with a large number of themes (say, a SaaS platform that white labels for dozens of enterprise customers), this can become meaningful.

Build time theming.

The alternative is to generate separate per theme artifacts at build time and deliver only the right one. At build, your token pipeline runs once per theme/mode combination and emits separate CSS files. Your deployment layer then serves the correct CSS file based on who is logged in or which domain is being served.

The benefit is that each individual file is smaller. An enterprise customer loading the enterprise theme never downloads consumer theme tokens. For white label products with genuinely distinct audiences, this is appealing.

The costs are real. You now have multiple CSS artifacts to version and deploy. Your CDN needs to serve different files to different requests. Server side rendering needs to know which theme to reference before the page renders. Switching themes at runtime (if you even allow it) requires a page reload or a dynamic style injection. The operational complexity is meaningfully higher.

Neither approach is universally correct. The runtime approach is almost always the right starting point. Move to build time only when you have measured that bundle size is actually hurting load performance, or when your security or white labeling requirements demand that customers not receive other customers' tokens.

Spectrum: from simple to complex.

It is worth acknowledging that theming has a spectrum of complexity, and most teams start on the simple end.

Level 1: One theme, light and dark modes. This is the vast majority of products. Two mode files. One set of semantic aliases per mode. This is the sweet spot for the investment, you get the perceived value of dark mode support without the maintenance weight of true multi brand theming.

Level 2: Two or three themes with modes. Maybe your product launched a mobile app that has a slightly different visual personality, or you are beginning to white label. You now have a small matrix. The architecture stays the same, each cell is a set of alias bindings, but you need discipline to ensure primitives are truly shared and no theme bleeds into component code.

Level 3: Dynamic/user generated themes. Some products let customers choose a brand color and the system generates a coherent theme from it. This requires algorithmic generation of semantic aliases from a small number of inputs. It is possible, but it is a significant undertaking. If you are on Rung 4 and someone asks for this, scope it carefully.

Start at Level 1. Extend only when a concrete product requirement demands it.

Mode detection and the user preference signal.

The browser exposes the operating system's preferred color scheme through the CSS media feature. This is how you know what the user's machine is set to without asking them. When your page loads, you should read this preference and apply the corresponding mode as the default.

There are three sources of truth to juggle:
OS preference. The baseline signal. If the user has set their OS to dark mode, they probably want dark mode everywhere.
User override. The user can explicitly choose light, dark, or "follow system" within your product. This should take precedence over the OS preference.
Persisted preference. Once the user has set an override, you need to remember it across sessions. The common choices are localStorage, a cookie, or a server side user setting.

The priority order is: persisted override OS preference. "Follow system" means the persisted override is cleared and the OS preference takes over.

Reading the OS preference in JavaScript looks like:

You can also add an event listener so the mode updates live if the user changes their OS setting while your page is open, a nice touch that most implementations miss.

The flash of wrong theme problem.

Here is the moment that catches almost every team that implements theming for the first time.

Your application uses server side rendering (SSR) or static site generation. The server renders the HTML with a default theme applied, say, light mode. The HTML arrives in the browser. The browser paints it. A fraction of a second later, your JavaScript loads, reads localStorage for the persisted mode preference, discovers the user wants dark mode, and swaps the attribute on the root element. The page flashes from light to dark.

This is jarring. It is especially bad for users with vestibular sensitivities, for whom unexpected visual changes can be uncomfortable. And it signals to users that your system is a bit amateurish.

The flash happens because there is a gap between when the browser first paints (using the server rendered HTML with its default theme) and when your application JavaScript runs (which knows the real preference). The naive fix, set the right theme in your main JavaScript bundle, does not work because browsers render the first paint before executing non blocking scripts.

The gap between server rendered first paint and the JavaScript that knows the real preference is where the flash lives.

The reliable mitigation strategies:

Inline script in the. A small, synchronous script runs before any HTML is painted. It reads localStorage (or a cookie), determines the correct theme, and sets the attribute on before the browser paints a single pixel. Because it is synchronous and inline, it blocks the parser just long enough to prevent the wrong theme from ever appearing. Keep this script tiny, it is blocking. Its only job is to read one value and set one attribute.

Cookie or HTTP header. If your server renders different HTML based on the theme, you can store the preference in a cookie and read it on the server before rendering. The server can then emit the correct attribute directly in the HTML. This requires no inline script and produces a completely clean first paint. The tradeoff is that your server rendering pipeline must understand themes, and the cookie must be set on the correct domain and path.

CSS only mode detection with media query. For the case where you are not persisting user overrides at all, just following OS preference, you can skip JavaScript entirely and use the media query in CSS:

This produces zero flash because the browser applies media queries before first paint. The downside is that user overrides require JavaScript anyway, so this only covers the no override case.

In practice, most teams use a combination: the CSS media query provides a flash free baseline for OS preference, and the inline script overrides it when a persisted user preference exists.

The workflow (copy this).

This is the sequence to follow when implementing theming and modes for the first time, or when adding a new theme or mode to an existing system.

Step 1: Audit your semantic aliases.
Before adding theming, confirm that your semantic tokens are named by role, not by value. If you find tokens named or, rename them to role based names like and. You cannot theme by rebinding aliases unless the aliases are named for what they mean, not what they look like.

Step 2: Define your primitive tokens once.
Your primitive tier is a complete, named palette. These do not change per theme or mode. They are the raw material. Confirm they are in one file (or one section of your token pipeline) with no duplication.

Step 3: Create one alias binding file per theme/mode cell.
For each cell in your theme no mode matrix, create a file that contains only alias assignments. No values, only pointers from semantic names to primitive names:

Notice these files contain zero raw color values. They are purely mappings. If you ever need to change what dark mode looks like, you edit these files, not your components.

Step 4: Run your token pipeline to emit CSS custom properties.
Configure your token transformation to emit a scoped CSS block for each file. The scope can be a data attribute on the root element  or a CSS class. Data attributes are preferable because they compose cleanly and can be set from JavaScript or server rendered HTML without class management complexity.

Step 5: Wire the root element.
In your application shell, set the initial and attributes. These are the only two attributes in your entire codebase that carry theme state. Nothing else needs to know.

Step 6: Add the inline head script for flash of wrong theme mitigation.
Write the small synchronous inline script described above. It should read localStorage for, fall back to, and set on document.documentElement before any paint. Test it by toggling dark mode in your OS settings, hard reloading, and confirming no flash.

Step 7: Build the mode toggle UI.
The toggle component reads the current mode from the root element's attribute and calls a setter that: (a) sets the attribute, (b) writes to localStorage, (c) optionally fires an event for anything else that needs to know. Keep this logic in one place, a single hook, context, or module. Do not scatter localStorage reads throughout your component tree.

Step 8: Add the OS preference listener.
After your app mounts, add:

This makes "follow system" work in real time, the page changes if the user changes their OS setting, but only if they have not set an explicit override.

Step 9: Verify one component across every theme no mode cell.
Pick a component that uses many semantic aliases, a card, a dialog, or a form field. Run through every cell in your matrix. Confirm that the component renders correctly in each cell with no hardcoded values and no conditional logic inside the component itself.

Step 10: Write a smoke test for the anti patterns.
Grep your component files for any raw color values, any theme name conditionals, and any direct primitive token references where semantic tokens should be used. Even a simple CI check that flags these patterns will prevent the most common drift from sneaking back in.

Produce the artifact.

Below is a complete template for the core files of a light/dark setup with one alternate brand theme. Fill in the values for your system. The structure is what matters, copy it and adapt.

primitives.json (excerpt)

consumer/light.json (excerpt)

consumer/dark.json (excerpt)

enterprise/light.json (excerpt, note: different brand hue, otherwise same alias names)

Generated CSS (consumer light.css)

head script.html

theme.ts

Pitfalls.

Pitfall 1: Component level theme conditionals
The tell: you open a component file and find, or a prop like enterpriseVariant. The component has become a junction box for theme logic that should live in token data files.
Fix: Extract the visual difference to semantic alias bindings. If the enterprise theme has a different border radius for buttons, add a semantic token and bind it differently per theme. The component reads the token. It does not know the theme.

Pitfall 2: Theming primitives instead of aliases
The tell: your theme files contain raw values like instead of pointing at a named primitive. Or worse, your theme files modify primitive token values.
Fix: Theme files contain only alias to primitive pointers. Raw values live only in primitives. If you find yourself copying a hex code into a theme file, that value should first be added to primitives and then referenced.

Pitfall 3: Ignoring flash of wrong theme under SSR
The tell: the first time a returning dark mode user loads the page, there is a visible light becomes dark flash. The app works correctly after the flash, so the team calls it "good enough."
Fix: Add the inline synchronous head script. Test it specifically: set your OS to dark mode, set a user override to light, hard reload, and confirm no flash. Then clear the override, set OS to dark, hard reload, and confirm dark loads immediately.

Pitfall 4: No persistence across sessions
The tell: the user sets dark mode, refreshes the page, and the app is back to light mode. Or the user switches to the enterprise theme, navigates to a different page, and the consumer theme is back.
Fix: Every call to applyTheme and applyMode writes to localStorage. Every page load reads from localStorage before first paint (via the head script). For server rendered apps, consider storing preference in a cookie so the server can render the correct theme without a client side read.

Pitfall 5: High contrast and reduced motion modes forgotten
The tell: the system has a robust light/dark toggle but no high contrast mode, and animations have no reduced motion variant. Users who depend on or experience an inaccessible interface.
Fix: Treat high contrast as a first class mode with its own alias binding file, typically intensifying border contrast, removing background gradients, and eliminating subtle opacity differences. Treat as a global mode override that sets your motion tokens to near zero duration and linear easing. Both can be detected via window.matchMedia and applied through the same attribute mechanism.

Pitfall 6: Testing only one theme/mode combination
The tell: your visual regression tests only run against the consumer light theme. A change to a semantic alias that looks fine in consumer light breaks enterprise dark, and the regression ships.
Fix: Run visual regression snapshots (or at minimum a smoke render) against every cell in your theme no mode matrix. This does not have to be expensive, even a single story per component rendered in all four (or eight, or however many) combinations with a screenshot diff catches the vast majority of regressions.

Terms used.
Theme, a brand or product skin implemented as a set of semantic alias bindings, leaving primitives and components untouched.
Mode, a variant within a theme such as light, dark, high contrast, or density (comfortable/compact).
Semantic token (alias token), a token named for its role (color background surface) that points at a primitive, forming the seam along which theming happens.
Primitive token (global token), the raw, value named tier of tokens (blue 600, space 200); a flat, exhaustive palette used as the target for alias bindings.
Aliasing, pointing one token at another (semantic at primitive) so re skinning means rebinding aliases rather than editing components.
Runtime theming, swapping CSS custom properties at a root element so one bundle serves every theme and switching is instant.
Build time theming, generating separate per theme artifacts at build, smaller individually but multiplied by theme count.
CSS custom properties, native CSS variables, the common runtime mechanism for delivering and swapping token values on the web.
Flash of wrong theme, the brief render of the wrong theme on first paint (sharpest under SSR) before the correct theme is applied.
Token transformation, converting one structured token source into per platform outputs (CSS custom properties, iOS, Android, JSON).
Drift, the slow divergence between design intent and shipped code; theming without the cardinal rule causes drift by stealth as theme conditionals multiply in component files.
Design system, the contract binding tokens, components, documentation, and governance into one coherent source of truth for UI.
Three tier token architecture, the structure primitive becomes semantic becomes component that separates raw values, role based meaning, and component scoped overrides.
Reduced motion, the user preference to minimize animation, respected through motion tokens and a mode binding.
Accessibility (a11y), the property of being usable by people with disabilities; high contrast mode is one direct expression of this.

Going deeper.

Read:
The W3C CSS Color specification's section on custom properties is dry but precise about the cascade behavior that makes runtime theming work. Understanding the cascade order (specificity, then order) explains why scoped data attribute selectors behave as expected.
The WCAG success criteria for contrast (1.4.3 and 1.4.6 for enhanced) explain why high contrast mode cannot be an afterthought. If you have not read them, read them now before you design your high contrast alias bindings.

Practice:
Take a component you have already built (or a simple card from a starter) and deliberately implement it with raw color values. Then migrate it to CSS custom properties. Notice the exact moment the component stops knowing about color.
Build the full light/dark toggle described in this lesson from scratch, including the head script. Find a way to trigger the flash deliberately (comment out the head script, add an artificial delay), observe it, then fix it. You will remember the mitigation much more clearly after seeing the problem.
Add a second theme (even a trivial one, change the brand hue from blue to green) and confirm no component files need to change. If any do, those components have leaked theme knowledge and should be fixed.

Bridge to Rung 5:
Rung 5 is about components themselves, their public API, their variant modeling, and the line between what belongs in the system and what stays product local. Everything you have built in this lesson (the semantic aliases, the theme and mode data files, the CSS custom properties in the generated output) is the substrate that components consume. When you reach Rung 5, you will see how a component's variant prop maps to token driven styles, how interaction states (hover, focus, disabled) are handled through tokens rather than hardcoded overrides, and how the public API of a component is designed to stay stable across all the theme no mode cells you have just defined. The cleaner your token layer is coming out of Rungs 2, 4, the simpler the component layer in Rung 5 becomes.


Part 9. Components And Variants.

L05, Components and Variants.
A component is a public API first, markup second. The implementation details are yours to change; the contract is your consumers' to rely on.

Tier: Intermediate Lesson handle: Two or three components, at least one primitive and one composition, built with a variants engine API, full interaction states, token only styling, and a written rule for what does and does not earn a place in the system.

Intuition.

Picture a vending machine in the break room. It has a small, labeled set of buttons on the front: B4 for chips, C2 for a granola bar, a size selector for small or large. You press the buttons, you get your snack. You have no idea what's happening inside, what motors are turning, how the inventory is tracked, which shelf it came from. The interface is clean and predictable. The internals are entirely hidden.

Now imagine if the vending machine exposed its internals. A panel of 40 unlabeled switches. Half of them do nothing. Flip the wrong combination and you get a bag stuck on the coil, or worse, two bags fall and you've taken someone else's chips. The machine still works, technically, but everyone who uses it has to carry around a mental model of the machinery. Some people give up and just bring lunch from home.

A component in a design system is the first machine, not the second. The prop surface is the button panel: small, obvious, labeled, with a predictable mapping from input to output. The JSX tree, the class names, the token lookups, the ARIA attributes, the event handlers, all of that is the machinery hidden behind the door. Your consumer should never need to reach inside. When they do, it's a signal that your API has a gap, not that they should be given more access.

This intuition runs deeper than it first appears. The moment a consumer reaches past your API, adding a one off className, manually overriding a CSS custom property at the call site, passing an arbitrary style prop to patch a gap, you have lost the ability to change the internals safely. They have coupled themselves to your implementation. The vending machine's door is now propped open, and any rearrangement of the shelves will break their workflow.

The discipline of building components well is, at its core, the discipline of designing the button panel before you wire up the machinery. Start with the API. Write it down. Ask what the narrowest, most complete set of labeled buttons is. Only then start building what's behind the door.

What's actually happening.

The prop surface: small and deliberate.

When you design a component's public API, the question is not "what might someone someday want to configure?" That question leads to 40 unlabeled switches. The question is: "what are the genuine, exhaustive variants and states this component must express, and what is the minimum set of props that covers all of them?"

In practice, a well designed primitive component usually exposes a handful of semantic props:
variant, the visual and/or semantic role (e.g., primary, secondary, destructive, ghost). This is the most important prop. It names a distinct communicative purpose, not a style.
size, when genuine size differences exist in the design language (e.g., sm, md, lg). Not every component needs this.
state or discrete state booleans, but handled carefully (more on this below).
Standard HTML passthrough, forwarding native attributes like type, onClick, etc., so consumers are not blocked by your API from doing normal things.

What the prop surface must not become is a mechanism for arbitrary visual customization. Props like backgroundColor, borderRadius, paddingX, or textColor are a sign that you are exposing the internals. They invite call site CSS in disguise. They couple consumers to visual implementation details that should be owned entirely by the token layer and the variants engine. If a consumer genuinely needs a visual variation that none of your variants cover, the right answer is either to add a named variant to the system or to acknowledge that what they need is product specific and does not belong in the system.

This is a hard line to hold. Engineers are accustomed to utility first CSS, where you mix arbitrary values freely, and it feels constraining to be told "no, you may only pick from these four variants." The constraint is the feature. It is how the system maintains consistency. Every time you open a gap in the prop surface that allows arbitrary styling, you create a potential drift point. The audit a year later will reveal seventeen different shades of button background that nobody intended.

Classification: primitives, compositions, and patterns.

Not all components are the same kind of thing, and conflating them leads to bad placement decisions.

Primitive components are atomic building blocks. They represent one distinct UI element and generally do not contain other system components as children, or if they do, only in tightly constrained ways. Button, Input, Checkbox, Radio, Badge, Avatar, Tooltip, Spinner, these are primitives. They are the vocabulary of the design language. Every other thing in the system is assembled from them.

Compositions are components built by assembling primitives. A Card is a composition: it contains a surface, perhaps an Avatar, some typographic tokens, maybe a Button. A Modal is a composition: it contains a backdrop, a container, a header, a close button, and a footer region. A Menu is a composition of a trigger (often a Button), an overlay, and a list of items. Compositions represent reusable, meaningful combinations that appear across many product surfaces in the same shape.

Patterns are reusable solutions that combine components, and often product specific content and state, into a complete flow or screen region. A confirmation dialog pattern, an empty state pattern, an inline edit pattern. Patterns are often documented as guidance rather than shipped as a single component, because they frequently need product customization at their interior.

The classification matters for two reasons. First, primitives belong in the system almost by definition, they are the atoms. Compositions earn a place in the system when the same shape appears across many surfaces with no meaningful variation. Patterns are often better documented than packaged. Second, the classification guides how you design the API: primitives tend to have tight, closed APIs; compositions need thoughtful slot and composition APIs to allow interior customization without sacrificing the outer contract.

The over inclusion danger.

The most common mistake made by design systems that gain early momentum is pulling in too many components too fast. A component that is product specific, one team's billing form layout, one product's hero banner structure, gets added to the system because it seemed reusable at the time. It ends up owned by the system team, blocking them from evolving it, yet the one product team that uses it is reluctant to give it up.

The problem compounds over time. A bloated system is a slow system to upgrade. Every product team's surface depends on every component, so when you make a change, the blast radius is enormous. Teams start pinning to old versions. Adoption diverges. The system becomes the thing everyone complains about but nobody updates.

The question that earns a component a place in the system is not "could this be reused?" It is: "is this already being solved in three or more places with drift between them, and is the pattern stable enough to have a clear canonical shape?" Three independent implementations with visible drift is evidence of real convergence value. One team's creative interpretation of a layout is not.

This question should be written down, literally, as a one paragraph rule in your contribution docs, and applied consistently. When in doubt, the answer is: stay product local. The system can always pull something up later when the evidence is clear. It cannot easily push things back out.

Variant modeling: a variants engine over a nest of booleans.

The naive approach to component variants is a pile of boolean props: isPrimary, isSecondary, isDestructive, isSmall, isLarge, isLoading, isDisabled, isFullWidth. This is how most component libraries start, and it is a trap.

Boolean prop explosion has two failure modes. The first is combinatorial impossibility: if you have five booleans that each independently toggle some style, you have 32 possible combinations, and most of them are either meaningless or visually broken. Nobody sat down and designed. What does that even render? The second failure mode is that booleans provide no exhaustiveness guarantee. A new engineer on your team adds isOutlined as a quick fix, it never gets reviewed for token alignment, and you now have a variant that exists in code but not in the design file and does not follow the semantic token structure.

A variants engine solves both problems by making variant modeling declarative and exhaustive. Instead of booleans, you define a schema: a variant prop accepts exactly. A size prop accepts exactly. Compound variants, style rules that only apply when two specific prop values are combined, are explicit, not implicit. The engine generates the class names or style objects from this schema at build time or definition time, and any combination not in the schema is simply not possible to express.

The specific implementation, whether you use a class variance authority style recipe, a CSS in JS approach, Tailwind's cva function, or a bespoke object mapping, matters less than the structural discipline. A cva style schema for a Button looks like this:

Every combination the schema does not declare is simply not a value variant or size can take, TypeScript rejects it before the component ever renders. What matters is:
Every variant is named and documented, not inferred from booleans.
The variant to token mapping is explicit and reviewable, not scattered through conditional logic.
Adding a new variant requires touching the schema, which makes it visible in code review.
Impossible combinations are either not expressible or produce a clear default, not a visual accident.

The resulting code is more readable, more auditable, and more honest about what the component actually supports.

Interaction states: all of them, all token driven.

A component that handles only the happy path visual state is not production ready. Every interactive component must address the full set of interaction states, and every one of those states must be expressed through tokens, not hardcoded values.

Hover, the lightest touch of feedback; typically a subtle background or border shift. Token: the semantic hover variant of whichever color role the component uses (e.g., ).

Focus, indicates that the element has keyboard or programmatic focus. This is not the same as. You may suppress the focus ring on click in many design systems, but you must never suppress it entirely.

Focus visible, the state the browser applies when the element was focused via keyboard navigation rather than a mouse click. This is the state where the visible focus indicator must appear, and its visibility is not optional, it is a WCAG requirement. The token here is typically a dedicated semantic token, often the same value across all interactive components for consistency.

Active, the pressed state, when the mouse button or touch is held down. Typically a slightly deeper or shifted color versus hover. Easy to skip; noticeable in feel when present.

Disabled, the state where the component is not interactive. Disabled components need a consistent visual treatment (reduced opacity is common, though not sufficient alone) and must remove themselves from tab order. The key pitfall: disabled buttons in HTML lose their event handlers but also lose their ARIA role context in some edge cases; test carefully.

Loading, when a component is awaiting an async result. This is the most commonly forgotten state. A Button that triggers an API call needs a loading state that blocks double submission, communicates that work is in progress, and does not flash confusingly. This often means disabling the button during load, showing a spinner or label change, and maintaining consistent size so the layout does not jump.

Every one of these states must be expressed through semantic tokens, not hardcoded hex values or opacity constants. If your focus ring is hardcoded and your theme swaps to a product with a green focus ring, you will have to hunt that value down manually. If it is a token, the theme swap handles it.

Controlled vs uncontrolled: the explicit decision.

Any component that manages internal state, an open/closed menu, a checked checkbox, a filled text input, faces a fundamental API design question: does the consumer own the state (controlled) or does the component own the state (uncontrolled)?

This is not primarily a React question, though React's model is the most explicit about it. It is a question about who is responsible for what.

A controlled component accepts a value prop and an onChange handler. It renders exactly what the consumer tells it to. It has no internal state for the value. The consumer is fully in charge: they can validate, transform, persist, or derive the value however they need. The tradeoff is that every consumer must wire up state management.

An uncontrolled component manages its own state internally. The consumer can optionally provide a defaultValue to set the initial state, but after that, the component is on its own. The consumer can read the final value when they need it (via a ref and the DOM, or via a callback), but they do not drive the render cycle. The tradeoff is less flexibility: the consumer cannot programmatically reset, correct, or validate on every keystroke without fighting the component.

The important thing is to make this decision explicitly and document it. The worst outcome is a component that is nominally controlled but has internal state that sometimes overrides the value prop, leading to flickering or surprising behavior when the consumer tries to reset. Pick a model, implement it cleanly, and document it clearly in the component's API reference. For form inputs, offering both modes (via a defaultValue prop for uncontrolled and a value + onChange pair for controlled) is the idiomatic web platform choice, and it serves the widest range of consumers.

Headless + styled: separating behavior from appearance.

The hardest part of building accessible interactive components from scratch is not the styling. It is the behavior: keyboard navigation, focus management, ARIA attributes, dismissal logic, scroll lock, portal rendering for overlays, touch handling for mobile. A dropdown menu alone has a non trivial behavior contract, arrow keys, Home/End, type ahead search, escape to close, focus return, correct role and attributes, submenu behavior.

Getting this right is a significant engineering investment, and it is an area where handcrafted implementations frequently have subtle bugs that only appear during screen reader testing or keyboard only navigation. The observation that motivated the headless component ecosystem is that behavior and accessibility are the hard, stable part; styling is the easy, variable part. Most teams have the ratio backwards, they think styling is the work and behavior is a checklist.

A headless (unstyled) primitive library supplies correct behavior and accessibility with zero styling. The component renders with all the right ARIA attributes, keyboard event handlers, focus management, and accessibility semantics, but it has no visual opinions at all. Your design system wraps it in a thin styled layer that applies your tokens, your variant classes, your visual treatment, and inherits the behavior for free.

The spectrum of approaches looks like this:

Bespoke styled component, you own the full stack, behavior included. Maximum control, maximum maintenance burden. Appropriate for simple primitives (a Button does not have complex behavior). Risky for complex interactive components (a combobox, a date picker, a rich tooltip) where the behavior surface is large and accessibility requirements are demanding.

Variants engine component, you still own the full stack, but the style to token mapping is driven by a declarative schema rather than imperative conditionals. This is the right approach for most primitives and many compositions.

Headless primitive + thin styled layer, you delegate behavior to a library that has already solved keyboard navigation and accessibility, and you focus entirely on the visual contract. This is the right reach for complex interactive components, especially any component that manages overlays, focus traps, or complex keyboard interaction patterns.

The decision is not all or nothing. A design system can use bespoke styled components for simple primitives and headless primitives for complex interactive components. The key is being deliberate about where you are on this spectrum and why, and documenting that decision so future contributors do not blindly reinvent complex behavior when a solid foundation already exists.

The workflow (copy this).
Write the API first, on paper. Before opening your editor, write down the component's name, its props, the allowed values for each prop, and a one sentence description of each variant. Ask: "Is this the narrowest set of props that covers all genuine use cases, with no gaps?" Get design review on this spec before writing code.
Classify the component. Primitive, composition, or pattern? Does it earn a place in the system (three or more diverging implementations, stable shape)? Write the justification in the API spec doc.
Choose your variants approach. For most components, a variants engine (recipe/cva style) is the right default. For simple stateless components with one or two variants, a plain object mapping is fine. Avoid conditional chains of ternaries and booleans.
Wire every style to a token. Open your semantic token map. Every color, spacing, radius, shadow, and typography value the component uses should trace to a semantic token. If you find yourself writing a raw hex value, a hardcoded pixel size, or an arbitrary opacity, stop and find or create the right token.
Cover all interaction states explicitly. Go through the checklist: hover, focus, focus visible, active, disabled, loading. Write styles for each. For disabled and loading states, also handle the behavioral aspect, remove from tab order, block double submission.
Make the controlled/uncontrolled decision. Decide explicitly. Implement cleanly. Document it in the API reference.
Decide on the behavior ownership model. For simple components, own the full stack. For complex interactive components, evaluate whether a headless primitive is the right foundation.
Write the inclusion rule for your contribution docs. A single paragraph: what evidence does a component need to be promoted to the system, and who reviews that decision?
Test across states and tokens. Render every variant at every interaction state. Switch to a different theme (even a mock one) and confirm that every value shifts correctly through tokens. Test keyboard navigation and screen reader output for any interactive component.
Document alongside the code. Every component gets: what it is and when to use it, when not to use it, every prop and its allowed values, live examples of each variant and state. This is the foundation for Rung 6.

Produce the artifact.

The deliverable is a Component API spec + variants map written for at least two components, one primitive and one composition. The spec lives beside the component code. Here is the template:

Write this for your Button (primitive) and your Card (composition) before writing a line of implementation code. If both specs fit neatly on one page, your API is probably well scoped. If either spec is sprawling, look for the props you are trying to include speculatively and remove them.

Pitfalls.

Pitfall 1: Boolean prop explosion
The tell: your component has five or more boolean props that control styling, isPrimary, isOutlined, isDanger, isSmall, isCompact. Nobody audited the combinations. Some of them render broken UIs.
Fix: Collapse all visual variant booleans into a single typed variant prop. Collapse size variants into a single typed size prop. Use a variants engine to define the mapping exhaustively. Delete the booleans.

Pitfall 2: Ad hoc CSS at call sites
The tell: consumers are routinely adding or to your components to patch gaps in the API.
Fix: Treat each of these as a bug report. Either the token layer is missing a value, the variant set is incomplete, or the spacing/layout API on the component needs to support what they need. Resolve it in the system, not at the call site. If you allow a className escape hatch, document its intended use narrowly.

Pitfall 3: Missing focus visible / disabled / loading states
The tell: your component looks great in the design mockup but falls apart under keyboard navigation; pressing Tab and then Space shows a broken focus state. Or the button submits twice because there is no loading state.
Fix: Make a checklist of all six interaction states and treat it as a hard requirement before a component ships. Write a Storybook story (or equivalent) for each state so they are permanently visible and reviewable.

Pitfall 4: Styling with primitive tokens instead of semantic tokens
The tell: your Button uses directly as its background. When the design system adds a dark mode, the Button does not respond because has no dark mode binding.
Fix: Every style value in a component must point at a semantic token, never directly at a primitive token. The semantic layer is the seam for theming. Skipping it collapses the three tier architecture.

Pitfall 5: Product specific components in the system
The tell: your system ships a BillingPlanCard or a UserProfileHero, components used on exactly one product surface. When that surface evolves, the component becomes a maintenance burden and nobody can change it without negotiating.
Fix: Apply the inclusion rule strictly. Product specific components stay product local. If a pattern is genuinely reusable, it emerges from evidence across multiple surfaces, you do not decide in advance that it will be reused.

Pitfall 6: Reinventing accessible interactive behavior from scratch
The tell: your design system ships a custom dropdown menu or a combobox written entirely in house. Three months later, a screen reader audit reveals that arrow key navigation, and focus on open are all broken in subtle ways. The fix involves a multi week rewrite.
Fix: For any component with complex keyboard and ARIA requirements, menus, comboboxes, date pickers, dialogs, tree views, seriously evaluate whether a headless primitive library provides a correct foundation. The behavior layer of interactive components is where bespoke implementations consistently underestimate the scope. Inheriting correct behavior from a battle tested headless layer and wrapping it in your token driven styles is almost always cheaper over time than owning the full behavior stack yourself.

Terms used.
Component API, the public prop surface of a component (variant, size, state) that maps to token driven styles and hides internals.
Variant, a named visual or behavioral version of a component (primary/secondary, sm/md/lg) modeled declaratively rather than via boolean prop sprawl.
Variants engine, a recipe or class variance style mapping (or framework equivalent) that declares the relationship between props and styles exhaustively.
Primitive component, an atomic building block component such as Button, Input, or Checkbox.
Composition, a component built from primitives, such as a Card, Modal, or Menu.
Pattern, a reusable solution combining components into a flow, such as a confirmation or empty state pattern.
Headless (unstyled) primitive, a component that supplies correct behavior and accessibility with no styling, wrapped by a thin styled layer.
Controlled vs uncontrolled, whether a component's state is owned by the consumer (controlled) or managed internally (uncontrolled), an explicit API decision.
Interaction state, a visual state a component must handle: hover, focus, focus visible, active, disabled, loading.
Semantic token (alias token), a token named for its role (color background danger) that points at a primitive, forming the seam along which theming happens.
Component token, the optional third tier of token, scoped to a specific component, that points at semantic tokens.
Drift, the slow divergence between design intent and shipped code, or between two teams solving the same problem differently.
Inclusion bar, the standard a request must clear to become a system component rather than staying product local.
Bypass, when teams route around the system rather than consume it; a diagnostic signal of friction, gaps, or lost trust.
Accessibility (a11y), the property of being usable by people with disabilities; baked into system components so every consumer inherits it.
Focus management, controlling keyboard focus correctly, especially for overlays, menus, and dialogs.
ARIA, accessibility attributes used only where native HTML semantics genuinely fall short.
Semantics (native), using correct HTML elements so assistive technology understands a component before any ARIA is added.

Going deeper.

Read: Before Rung 6, look at any component library you admire, open source or internal, and read the documentation page for one complex component (a combobox, a date picker, a dialog). Count how many interaction states are covered, how the controlled/uncontrolled decision is documented, and whether the inclusion rationale is anywhere visible. You will immediately see the gap between "shipped a component" and "shipped a component with a defensible API and complete documentation."

Practice: Take a component you have built before, a card, a button group, a modal, and write the API spec and variants map using the template from this lesson. If you find yourself adding more than six props, audit which of them are truly variant level decisions and which are implementation details that should be hidden.

Bridge to Rung 6: A component with a clean API and complete interaction states is half the work. The other half is whether your consumers can discover it, understand it, and trust it enough to use it instead of rolling their own. That is the problem of documentation, live examples, and adoption, which is exactly what Rung 6 covers. The API spec you wrote in this lesson becomes the skeleton of the API reference page. The variants map becomes the matrix of Storybook stories. The inclusion rule becomes the contribution guideline that tells teams whether to build here or product side. Nothing you did in this lesson is wasted; Rung 6 builds on it directly.


Part 10. Documentation And Adoption.

Rung 6, Documentation, Examples, and Adoption.
An undocumented component is an unused component: documentation is not an afterthought you write when the component is "done", it is the storefront your consumers actually visit, and without it the best engineered token hierarchy in the world sits behind a locked door.

Tier: Intermediate Lesson handle: A documentation page for one component with usage guidelines, live examples, an auto generated API reference, accessibility notes, and a changelog entry, plus a defined adoption metric and how you would measure it.

Intuition.

Think about the last time you walked past a shop with a beautiful window display versus one with brown paper taped over the glass. The merchandise inside might be identical. The craftsmanship might even be better in the papered up store. It does not matter. You walked into the one with the display.

A design system component is the merchandise. The documentation page is the window. Most of the engineers who will ever use your Button or your Combobox will never open the source file, never read the token bindings, never look at the accessibility tree. They will land on a page, whether that page is a Storybook story, a docs portal, or a README, and within thirty seconds they will decide: "I can use this" or "this isn't worth figuring out."

If they decide the latter, they do not file a ticket asking for better docs. They write a with an onClick. They add a hardcoded. They ship it. Six months later you have drift, the exact thing the system exists to prevent, and you will never know it happened because there is no paper trail.

This is not a documentation problem. It is a competition problem. Your real competitor is not another design system team at your company, and it is not a third party library. Your real competitor is the engineer who has been writing components by hand for a decade and is faster at doing it the wrong way than at learning the right way from your system. Documentation is how you beat that engineer. Low friction is the weapon. Good docs are the storefront that makes the purchase easy enough that they never reach for their own div.

The second half of this lesson is about what happens after the window display: did anyone come inside? Adoption is not a passive outcome you hope for. It is something you engineer, with installation instructions so smooth they produce no support questions, with copy paste examples that work on first try, with a changelog and migration guide so that upgrading is not a leap of faith, and with instrumentation so you can see which teams are consuming the system and which teams are quietly reinventing it.

What's actually happening.

The four layers of a good documentation page.

Every mature system's component page carries the same four zones, and every zone does a distinct job.

Layer 1: Usage guidelines

Usage guidelines are the judgment layer. They tell a consumer not what the component does (the API reference handles that) but when to use it and, crucially, when not to. A Button's usage guidelines might explain the hierarchy between Primary, Secondary, and Ghost variants, the rule that you never put more than one Primary button in a single view, and the cases where a Link component should be used instead because the destination is not an action but a navigation.

The most useful format is the do/don't pair: two side by side examples, one showing correct usage, one showing the antipattern, each with a one sentence caption. Do/don't pairs are effective because they communicate by contrast. A consumer can glance at the wrong example and immediately recognize whether that is what they were about to do. Written prose alone does not create that moment of recognition.

Usage guidelines are also where you record decisions. If you chose to make the Checkbox controlled only (no uncontrolled mode), write it down. If Icon sizes map to three values and a custom pixel size is not supported, write it down. Every time a consumer asks a question in a Slack channel, that question is documentation debt. The answer belongs in the guidelines, not in a chat thread that expires.

Layer 2: Live, interactive examples

A live example is worth a thousand words of description. When a consumer can see a component render with real data in a real browser, adjust a prop, and watch the visual change, they build a mental model in seconds that prose alone would take minutes to construct, and would still leave ambiguous.

The word "live" is doing the heavy lifting here. A screenshot is not a live example. A code snippet alone is not a live example. A live example is a component rendering in the documentation itself, ideally with controls that let the consumer change props in real time and see the result. The consumer should be able to copy the code for the configuration they just constructed and paste it directly into their product.

This is what makes tools like Storybook valuable: the story format co locates the component and its variations in an environment designed to make them runnable. Whether you use Storybook, a docs site generator with embedded sandboxes, or something else entirely is secondary. The constraint that matters is that the example is live and the code is copyable.

Layer 3: API reference

The API reference is the specification layer. It answers: what props exist, what types do they accept, what are the defaults, and are any required? For every event handler, it answers: what does the callback receive? For every slot or composition point, it answers: what interface must the consumer satisfy?

The API reference should be generated, not hand authored. This is one of the hardest won lessons in design system work. When you write a JSDoc comment in your component source and then manually copy it into a wiki, you have created two sources of truth. The wiki will drift from the code within one sprint. Generated API reference, driven directly from type annotations and JSDoc in the source, cannot drift because it is the code. The documentation build fails, or produces stale output, when the source changes and the type is not updated.

Generation is not magic. It requires investment: comprehensive type annotations, JSDoc on every public prop, explicit defaults in both the types and the implementation. That investment pays for itself quickly because it eliminates the entire category of "the docs say X but it actually does Y" bug reports.

Layer 4: Accessibility notes

The accessibility section is where you tell the consumer what they inherit for free and what they are still responsible for. A well built system component should ship with correct semantics, keyboard interactions, focus behavior, and ARIA attributes already correct. The consumer should not have to think about those things. But the consumer still controls the content that flows into the component, the label text, the error message, the accessible name for an icon only button, and they need to know that.

The accessibility notes section lists what the component handles (focus ring on keyboard navigation, on a Modal, arrow key navigation on a Menu) and what the consumer must provide (a non empty when the button has no visible text, a meaningful error string rather than a generic one). This section also documents any WCAG criteria the component directly addresses and flags any known limitations.

This is not a legal compliance section. It is a practical handoff: here is the contract, here is your side of it.

Co location is non negotiable.

The hardest thing about documentation is keeping it true over time. The easiest way to keep it true is to co locate it with the code.

Co location means the documentation lives in the same repository as the component, in the same directory, in files that are versioned together. When you change the component's API, you change the docs file in the same commit. The PR reviewer sees both changes together and can catch mismatches. The changelog entry is written in the same PR that shipped the change.

The alternative, a separate Notion wiki, Confluence space, or SharePoint site, is seductive because those tools have nice editors. But they decouple the documentation lifecycle from the code lifecycle. The engineer who adds a new prop is in a different tool than the one that holds the docs. They finish their PR, ship it, and move on. The wiki page decays at the rate of contributors who remember to update it, which is low. Six months later the API reference still shows the old prop name.

The principle extends to any piece of documentation that can be generated. Prop types, defaults, deprecation notices, even the component's version stamp, all of these should be pulled from source of truth data rather than written by hand. Every word in your docs that a human typed and that a machine could have generated is a word that will eventually be wrong.

The tooling landscape.

It is worth naming the category of tools that sit between you and your consumers, without inventing capabilities or claiming specific version features.

Storybook is the most widely adopted tool for this surface in the web ecosystem. Its model, write a "story" for each variation of a component, then view those stories in a browser, creates a natural catalogue of component states. Stories serve multiple purposes simultaneously: they document live examples, they are often used as the target of visual regression tests, and they give designers a place to see how components behave without running a full product application. Storybook's addon ecosystem extends the base toward API reference generation, accessibility checking, and more. The core value proposition is that stories co locate with components and the tool builds a browsable site from them. A story file for the states described above looks like this:

Each exported story is one browsable, copy pasteable example, the file lives beside Button.tsx, so a prop rename in the component is visible in the same PR as the story that would otherwise go stale.

Docs site generators, frameworks that turn markdown and component imports into a published documentation portal, are a common second layer on top of or instead of Storybook. Some teams use Storybook for component development and live examples but publish a separate prose heavy docs site for guidelines, principles, and patterns. Others run everything in a single system. The right answer depends on your team's size, your consumers' needs, and how much tooling overhead you can maintain.

What matters for this lesson is not which tool you choose. What matters is that the tool you choose makes it easy to co locate docs with code, generates what can be generated, renders live examples, and produces a URL that engineers at your company can bookmark and share. The wrong tool is a Google Doc or a Confluence page: those are prose only, separated from code, and will drift.

Adoption is engineered, not hoped for.

Here is the failure mode that surprises most design system teams: they build something genuinely good, correct tokens, well modeled components, solid accessibility, and adoption is still low. They blame culture. They blame "buy in." They run a presentation to engineering leadership.

The actual problem is almost always friction.

Friction is the gap between "I heard about this system" and "I'm using it productively." Every second of unexplained setup time, every import that doesn't resolve, every example that requires you to know a concept not explained on the page, these are seconds in which the rational engineer is deciding whether it is faster to write the component themselves. If your first integration experience takes more than fifteen minutes and produces a working result, you will lose a meaningful fraction of potential adopters at that step alone.

Engineering adoption means taking that first integration path and trimming it mercilessly:
The install command is one line and works with the package manager your consumers use.
The default import works without a provider wrapper unless one is genuinely necessary, and if one is necessary it is explained on the first page they land on.
The first copy paste example in the Button docs produces a rendered button with no additional configuration.
Error messages from the components are actionable. If a consumer passes an invalid prop combination, the error message tells them what to do, not just what went wrong.

This is not glamorous work. It is the support ticket reducing, adoption curve flattening work that separates systems used by three enthusiasts from systems used by three hundred engineers.

Instrumenting adoption.

You cannot manage what you do not measure. The two most common mistakes in adoption measurement are measuring the wrong thing (component count published) and measuring nothing at all.

Component count published is a supply metric. It tells you how much the system team has shipped. It does not tell you whether any of it is being used. A system that has published a hundred components and is used on two surfaces is less healthy than a system that has published twenty components and is used on forty surfaces.

The right question is: for a given UI surface or product, what percentage of the UI primitives on that surface are system components versus hand rolled equivalents? This is harder to measure, but it is the question that matters.

Practical instrumentation approaches vary by org. In a web environment, some teams parse bundle contents or import graphs to find which components are being imported by which products. Some teams run periodic audits by walking a product's rendered output and counting button like elements that are not the system's Button. Some teams instrument the components themselves, reporting to an analytics sink whenever a component renders in production. The last approach gives you the richest data but requires buy in on the data pipeline.

At a minimum, you should be able to answer: which teams have installed the package at all? Which have upgraded in the last two release cycles? Which were using a component that you changed in the last major release, meaning they needed to run a migration? These questions can often be answered from package registry data and import graph analysis without instrumentation in the components themselves.

A defined adoption metric also gives the system team a feedback loop. If you introduce a new component and adoption is slow, that is a signal: either the component solves a problem teams do not have, the docs are not clear, or the first integration friction is too high. Each of those diagnoses points to a different fix.

Changelog and migration guidance.

Every consuming team has made an implicit agreement with you: they will use your component, and in return you will not break them without warning. The changelog and migration guide are how you honor that agreement.

A changelog entry should exist for every release that ships to consumers. At minimum it records: what changed, what version it shipped in, whether it is a breaking change, and, if it is breaking, what the consumer must do to migrate. The changelog is written for the consumer, not for the system team's internal record keeping. "Refactored internal token references" is not useful to a consumer. "Renamed prop to; codemods available" is useful.

Breaking changes deserve a migration guide beyond the changelog entry. A migration guide walks the consumer through the change: here is what you had, here is what you now need, here is the command to run if an automated transform is available, here is the case the transform cannot handle. Where automated transforms (codemods) are feasible, providing one cuts migration time dramatically and removes the fear of upgrading that accumulates into large, painful version skips.

The relationship between documentation quality and upgrade cadence is tighter than it appears. Teams that do not trust migration guides will delay upgrades. Teams that accumulate a twelve month version gap face a migration so large it requires a dedicated project. Keeping consumers close to the current release is not about pushing people to upgrade; it is about keeping the gap small enough that upgrading is a one afternoon task rather than a two week project.

The documentation spectrum.

It is useful to name the spectrum explicitly, because different teams are at different points and the goal is directional improvement, not instant teleportation to the far end.

README only: A single markdown file describes what the component does and shows one code snippet. No live examples. API reference is prose if it exists at all. Changelog is commit messages. This is the starting point, and it is better than nothing, but it is not a documentation system.

Storybook or equivalent with stories per component: Live examples exist and are browsable. API controls exist. But guidelines may still be prose in a separate wiki. A11y notes may be absent or informal. Changelog may still be commit messages.

Docs portal with generated API ref and co located guidelines: A published URL that consumers bookmark. Usage guidelines live alongside stories. API reference is generated from types. Accessibility notes are a first class section. Changelog is structured and per component. First integration path is documented and smooth.

Fully instrumented docs portal with adoption analytics: All of the above, plus: the system team knows which teams are consuming which components at what versions. Adoption metrics appear in regular team reviews. First integration friction is actively measured via support ticket tagging and new team onboarding time. Migration guides ship with every breaking change, often with a codemod. The system team can point to a graph showing adoption increasing over time.

Most healthy systems aim for the third tier and measure toward the fourth. The first tier is where many systems spend more time than they should. The jump from README only to a real Storybook or docs portal is the highest leverage single investment most system teams can make in their first year.

The workflow (copy this).

Follow these steps when you ship a component to the system, or when you backfill documentation for one that shipped without it.

Step 1: Write the usage guidelines.
Before you open the docs tooling, write guidelines as prose. Answer four questions in sequence: When should a consumer reach for this component? When should they reach for something else instead? What are the common misuses? What decisions did the system team make that the consumer needs to know?

Convert the answers into a do/don't section: three to five pairs, each with a short label and a one sentence rationale. Mark the do with a positive indicator and the don't with a negative one. Keep the rationale factual, "use Secondary for actions that are not the primary call to action in the view", rather than vague ("use Secondary when appropriate").

Step 2: Write stories for each meaningful variant and state.
For each prop that changes visual appearance or behavior, write at least one story that demonstrates it. Write stories for interaction states: hover (if visually distinct), focus, disabled, loading, error. Write a story that shows composition, the component inside a realistic layout, not just floating in a white void. The composition story is often the most useful one because it shows scale, spacing, and context.

Label stories as the consumer would search for them. "Primary with icon left" is a better story name than "Story3."

Step 3: Audit your type annotations and JSDoc.
Walk every public prop in the component's type signature. Ensure each has a JSDoc description explaining what it controls, a clear type, and an explicit default where applicable. If your docs tooling generates API reference from these annotations, run the generator now and review the output. If something looks wrong or missing in the output, the fix goes in the source, not in the generated artifact.

Step 4: Write the accessibility notes section.
List what the component handles. Be specific: "Implements roving tabindex for arrow key navigation" is more useful than "keyboard accessible." Then list what the consumer is responsible for: the accessible name when using an icon only button, the error message text for a form field, the dialog title for a Modal. Include any WCAG success criteria that are directly relevant and note whether the component satisfies them out of the box.

If you used a headless primitive under the hood, mention it. Consumers who investigate accessibility questions will want to know where the behavior originates.

Step 5: Write or update the changelog entry.
Every shipped change, including the initial release, gets a changelog entry. Format: date, version, description, breaking flag. If the change is breaking, append a migration block immediately: what the old API was, what the new API is, and whether a codemod exists. If you are writing the initial release entry, the description should summarize what the component does and when to use it, one sentence is enough.

Step 6: Define and record your adoption metric.
For this component specifically: which surfaces or teams are the intended first consumers? Name them. Then define a concrete, measurable signal: "Search team uses SystemButton in the search bar by the end of the quarter" is concrete. "Teams start adopting Button" is not. Record this in the component's guideline doc or your team's tracking system. Revisit it after one month. If adoption is below expectation, diagnose friction before diagnosing culture.

Produce the artifact.

Below is the documentation page template for a single system component, followed by an adoption metric definition block. Fill in the bracketed placeholders.

lang
old usage

lang
new usage

Adoption metric definition block:

Pitfalls.

Pitfall 1: Docs in a separate wiki that drift
The tell: engineers ask questions in Slack whose answers are already written somewhere, in Confluence, in a Notion page, in a Google Doc, but the page hasn't been updated since the last major refactor. The correct answer and the documented answer differ.
Fix: Move docs into the repository. Co locate guidelines in the same directory as the component source. Treat "docs updated" as a required PR checklist item, the same as "tests passing." Remove the wiki or redirect it to the canonical repo URL.

Pitfall 2: Reference only docs with no guidance
The tell: the documentation page is exhaustive on the prop table and silent on when to use what. Consumers can tell you every prop name and type but make variant decisions at random, leading to inconsistent UIs.
Fix: Write usage guidelines before you write stories. Guidelines are the judgment layer and they take priority. A component with a sparse prop table and excellent do/don't guidance is more useful than one with a perfect prop table and no guidance.

Pitfall 3: No live examples
The tell: the documentation shows code snippets as static text blocks. Consumers must copy the snippet, paste it into their project, install dependencies, run a build, and then see whether it looks right. Every step in that process is a place they might give up.
Fix: Invest in a live example environment early. The ROI is front loaded: the tooling setup is a one time cost, but every component that ships afterward inherits the live example surface. A working Storybook with stories for the first five components beats a perfect wiki page for fifty components.

Pitfall 4: No migration guide on breaking changes
The tell: you ship a new major version. Consumers who upgrade encounter errors they did not expect. Support questions spike. Some teams pin to the old version and never upgrade. A year later you are maintaining two versions.
Fix: Treat migration guides as part of the release, not an optional follow up. Write the migration guide in the PR that introduces the breaking change. If the change is mechanical (a renamed prop, a changed import path), provide a codemod. The guide does not need to be long; it needs to be accurate and actionable.

Pitfall 5: Measuring component count instead of adoption
The tell: the system team's quarterly review slides show "we shipped 40 components this quarter." No one in the room knows whether any of those components are being used. Leadership approves continued investment based on output volume.
Fix: Add a slide that shows adoption: how many surfaces are using the system, how that number has changed over the last four quarters, and which components have the highest and lowest adoption. Component count is a vanity metric. Adoption rate is a health metric.

Pitfall 6: High first integration friction
The tell: you know you have a first integration friction problem when onboarding a new team to the system takes more than one day, or when you have answered the same setup question more than three times in Slack.
Fix: Run a first integration audit. Take a blank project that represents a typical consumer. Follow only the public documentation to install and use one component. Note every point where you needed information not in the docs, where a command failed, or where you had to make a guess. Fix every one of those points before you ask more teams to adopt. Repeat this audit after every major release.

Terms used.
Adoption, the degree to which teams and surfaces consume the system instead of reinventing it; the metric that signals a system's real health.
API reference, the auto generated list of a component's props, types, and defaults.
Accessibility (a11y), the property of being usable by people with disabilities; baked into system components so every consumer inherits it.
ARIA, accessibility attributes used only where native HTML semantics genuinely fall short.
Bypass, when teams route around the system rather than consume it; a diagnostic signal of friction, gaps, or lost trust.
Changelog, the record of what changed in each release so consumers can decide whether and how to upgrade.
Codemod, an automated code transformation that migrates consumers across a breaking change.
Component API, the public prop surface of a component (variant, size, state) that maps to token driven styles and hides internals.
Controlled vs uncontrolled, whether a component's state is owned by the consumer (controlled) or managed internally (uncontrolled), an explicit API decision.
Documentation co location, keeping docs beside the code (generated where possible) so they cannot drift from the implementation.
Drift, the slow divergence between design intent and shipped code, or between two teams solving the same problem differently; the core failure a design system exists to prevent.
Focus management, controlling keyboard focus correctly, especially for overlays, menus, and dialogs.
Migration guide, instructions, ideally with codemods, for moving consumers across a breaking change.
Semantics (native), using correct HTML elements so assistive technology understands a component before any ARIA is added.
Storybook, a common tool for developing and documenting components with live, interactive examples (capabilities described qualitatively).
Usage guidelines, the do/don't and when to use guidance that tells consumers how to apply a component correctly.
Variant, a named visual or behavioral version of a component (primary/secondary, sm/md/lg) modeled declaratively rather than via boolean prop sprawl.
WCAG, the Web Content Accessibility Guidelines whose success criteria (contrast, focus visibility, target size) components are held accountable to.

Going deeper.

Read:
Walk the documentation of a mature open source design system (Material Design's component docs, Polaris, Base UI, or similar) and reverse engineer their page structure. Note where guidelines appear relative to examples and API reference. Note what the accessibility section covers. This structural reading is more useful than any tutorial.
Read about semantic versioning (semver) in the context of a shared internal library. The questions "what constitutes a breaking change" and "when do we bump major" have specific answers in a design system context that differ from a general purpose library.

Practice:
Take one component in your current system (or a personal project) and write documentation for it using the template in this lesson's artifact section. Fill in every section, including the adoption metric block. Notice where you reach for vague language and push yourself to be concrete.
Run a first integration audit on your own system as if you were a new engineer. Start from the public documentation and try to render a component in a blank project using only what is written there. Time it. File the friction points as documentation issues.

Bridge to Rung 7, Figma, Code Parity:
This lesson treated documentation as the surface where consumers meet the system. Rung 7 goes one layer deeper: it asks whether the system that design hands off and the system that engineers implement are actually the same system. When Figma and code share tokens and component names but diverge on variants, spacing, or interactive states, the documentation you write will be correct for one of them and subtly wrong for the other. Parity engineering, the practice of keeping Figma and code as two renderers of one shared model, detecting drift, and reconciling it, is what makes the documentation's promises reliable across the full design to production pipeline.


Part 11. Figma Code Parity.

Figma and Code Parity.
The original sin of design systems is the color that moved in Figma but not in code. Parity is not a feature you ship once, it is a maintained equilibrium between two renderers of one shared model.

Tier: Advanced Lesson handle: A documented token and component sync setup naming the authoritative direction, a one to one mapping table from Figma variants/properties to code props, and a written process for detecting and reconciling drift.

Intuition.

Imagine a film production company that keeps two projectors running simultaneously, one for critics and one for the general public. Both projectors are supposed to show the same movie. The reels were identical when the project launched. But over the course of six months, someone spliced a new scene into the critic reel, and someone else color graded a few frames on the public reel. Nobody told the other team. Now critics are reviewing a slightly different film than what audiences paid to see.

That is the relationship between Figma and your codebase when you let them drift.

The projector analogy runs deep. A projector does not invent the film, it renders it. The film is the authoritative source: script, color timing, sound mix. Both projectors take the same reel and produce the same image on the wall. If the film is right, both projectors agree automatically. If someone edits only one reel, the two walls show different movies.

Figma and the codebase are two projectors. The film, the shared model, is your tokens, your component structure, and your variant definitions. When the model is right and both sides faithfully render it, designers and engineers are looking at the same wall. The danger is not that one projector is "wrong." The danger is that no one is maintaining the reel.

This is the conceptual unlock of rung 7: stop thinking about design handoff as a translation step, designer produces a thing, engineer re implements it, and start thinking about it as two rendering pipelines pointed at one authoritative source. The work at this rung is engineering that source and the pipelines, not managing the translation.

What's actually happening.

The two renderer model.

When a senior engineer hears "design system," they often think of a component library. When a senior designer hears it, they often think of a Figma library. Both are partially right and both are missing the point. The design system is neither the Figma file nor the npm package. It is the shared model that both of those things are supposed to render faithfully.

That shared model has three layers:
Tokens, the raw design decisions (colors, type, spacing, radii, motion). These are the most granular unit of shared meaning. A color decision that lives in both Figma and code as the same named, valued entity is one decision in one place. A color that was typed by hand in Figma and also hardcoded in a CSS file is two independent decisions that happen to agree today and will diverge tomorrow.
Component structure, the anatomy of each component: what parts it has, what states each part can be in, what props or properties control those states. A Button has a label, an optional leading icon, an optional trailing icon, and a loading indicator. That structure is the same whether you are looking at it in Figma or reading the component's TypeScript props.
Variant definitions, the enumerated set of named combinations a component can take. Button has variants (primary, secondary, destructive), sizes (small, medium, large), and states (default, hover, focus, disabled, loading). Every entry in that list should map exactly to both a Figma component property and a code prop.

When all three layers are in sync, the design tool and the codebase agree. When any layer drifts, the system is showing two different films.

Authoritative direction: who leads and who follows.

The most important architectural decision in Figma, code parity is deceptively simple: pick a side. Pick one side of the sync as authoritative and document it. Every team that hasn't made this decision explicitly is, by default, hand mirroring, which means both sides are simultaneously authoritative and neither is trustworthy.

There are three real options, and each has a legitimate use case:

Design leads, code follows. The Figma file is the source of truth for visual decisions. Tokens live in Figma as variables and styles. Engineers pull token values from Figma generated artifacts. Component variants are added to Figma first; the code component is updated to match. This model works well when the design team is large and fast moving and engineers are in a keep up role.

Code leads, design follows. Token values are defined in code (typically a structured data file like JSON or TypeScript constants) and exported into Figma via a sync pipeline. New component props are added to code first; the Figma component is updated to mirror them. This model works well when engineers drive the system and the design team is smaller or more execution focused.

Neutral source, both follow. Token definitions live in a format neither Figma nor code owns, a structured JSON or YAML file in a repository, and both are consumers of that source. A transformation pipeline generates both the Figma variables import and the code token artifacts from the same file. This is the most rigorous model and the most setup intensive.

None of these is universally correct. What is universally wrong is not deciding. If you never write down which side leads, you will have two teams each making changes and each assuming the other side will follow, and you will discover the mismatch the day a developer inspects a Figma file and finds a color they don't recognize.

Write this down. Put it in your design system's README. "Tokens are authored as format in location. Figma variables are generated from that source. Any change to a token value must start there, not in Figma." That one paragraph prevents months of drift.

Token sync: Figma variables and styles.

Figma supports two mechanisms for holding design token values inside the tool: styles (color, text, effect, and grid styles) and variables (a newer, more structured mechanism supporting multiple modes and type scoped collections). For the purposes of sync, the key characteristic is that both can be programmatically read and written, not just manually edited.

The token sync pipeline, whatever form it takes, does one job: it takes the authoritative token definitions and propagates them into both Figma and code without requiring a human to manually mirror the change. The pipeline is the reel. Without it, every token change requires two manual edits, and the second edit will sometimes be forgotten.

A minimal pipeline looks like this:
Tokens are stored as a structured data file (commonly a nested JSON or a TypeScript object) in version control.
A build step transforms that source into per platform outputs: CSS custom properties for web, iOS/Android equivalents if needed, and a format importable into Figma.
The Figma bound artifact is either pushed via a plugin or pulled by a team member who runs the sync step before any design review.
The code bound artifact is published as part of the system's package.

One edit to the source propagates to both renderers through the pipeline, not through a human remembering two places to edit.

There are qualitative categories of tooling that support this pipeline, token management tools, style dictionary style transformers, and Figma plugins that can import and export variable collections, but the right choice depends on your stack, your team's skills, and how frequently tokens change. What matters architecturally is that the pipeline exists and is automated enough that humans are not the sync mechanism.

A critical practical point: Figma variables support modes natively. A variable collection can define "light" and "dark" modes, with different values for each. This maps directly to the semantic token layer, a token like has one value in light mode and another in dark. If your pipeline writes into Figma variables properly, your design team gets mode switching in Figma for free, and it stays in sync with what the code produces at runtime.

Component parity: variant to prop mapping.

Tokens are the foundation, but components are where designers and engineers collide most visibly. The failure mode here is subtle: the component exists in both Figma and code, it looks roughly similar, but the set of available states is different in each place. Design has a "destructive" variant; code only has "primary" and "secondary." Code has a "loading" state; Figma doesn't model it. Figma has a "dense" size option that someone added last quarter; code never got the memo.

The fix is a literal mapping table. For every component in the system, you enumerate:
Each Figma component property and its values
The corresponding code prop and its type/values
A status column: Matched / Design only / Code only / Value mismatch

This table is not documentation for its own sake, it is the operational artifact that makes drift visible. When it is current, you can see mismatches at a glance. When it falls out of date, you update it as part of every component change (both Figma and code).

The one to one principle deserves emphasis: every Figma property value should map to exactly one code prop value, and every code prop value should map to exactly one Figma property value. There should be no Figma variants that exist "for reference only" with no code equivalent. There should be no code props that have no visual representation in Figma. When you find one of these, it is a drift item that needs resolution, either build the missing side, or explicitly deprecate and remove the side that shouldn't exist.

Naming matters here in a way that trips up even experienced teams. Figma properties and code props do not have to have identical names, a Figma property called "Style" can map to a code prop called variant. What they must have is a documented, stable correspondence. If Figma calls the values "Filled" and "Outlined" but code calls them and, that is fine as long as the mapping is written down. What kills you is when someone renames the Figma values to "Primary" and "Secondary" thinking they're aligning with code, but doesn't update the mapping table, and now the names match but the semantics are ambiguous and the pipeline breaks.

Handoff and sync tooling: qualitative reality.

There is a category of tooling that aims to close the loop between design and code, tools that inspect Figma files and output code aligned measurements, that compare a rendered component against a Figma frame and highlight discrepancies, that automate the round trip of tokens. These tools exist, they improve over time, and they solve real problems.

The key thing to understand about all of them is that they amplify your model, they don't replace it. A tool that syncs tokens between Figma and code will sync whatever is in your token file into Figma, including a badly named token, a missing alias layer, or a primitive value where a semantic one belongs. A tool that detects parity violations will surface the violations you've thought to define, and miss the ones you haven't. A tool that auto generates code from a Figma component will produce code shaped by the structure of your Figma component, if the Figma component was built inconsistently, the generated code will be inconsistent.

The model, the decisions about authoritative direction, token naming, variant mapping, has to come from you. The tooling operationalizes the model at scale. Plan your model first, then pick tooling that fits it. Never let the affordances of a specific tool dictate the shape of your token architecture.

Detecting drift.

Drift is the gap between what one side says and what the other side renders. It accumulates in four common patterns:

Pattern 1: Design only variant. A designer adds a new "inverse" variant to the Button Figma component for use on dark backgrounds. It looks great in the file. Six months later, an engineer tries to use it and finds it doesn't exist in code. Every product team using that component has been re implementing an ad hoc inverse style locally.

Pattern 2: Code only prop. An engineer adds a compact size to the Badge component to satisfy a density requirement in a data table. The Figma component is never updated. Designers keep spec'ing standard size badges in dense contexts; the product ships compact; the design file never reflects reality.

Pattern 3: Token renamed on one side only. The color gets renamed to in the token file as part of a naming convention cleanup. The CSS custom property is regenerated and deployed. The Figma variable is not updated. Now the design file is hardcoded to a name that no longer exists in code, and every new frame that references it is disconnected from the live token.

Pattern 4: Component exists in code, never published to library. An engineer builds a DateRangePicker for a high priority feature. It is solid, accessible, and tested. It is never added to the Figma component library. Designers build their own version over and over. Three product teams have three different date pickers in production.

None of these patterns require malice or negligence. They are the natural result of two fast moving teams working independently. The answer is not "be more careful", it is detection infrastructure.

Detection can be as lightweight as a standing agenda item: once a sprint, someone walks the variant mapping table and flags anything that has diverged. It can be as automated as a CI step that compares the published Figma variable collection against the token source file and fails if they differ. The right level depends on the pace of change in your system, but the key is that drift is caught at the moment of divergence, not six months later.

Parity as maintained equilibrium.

The phrase "Figma, code parity" can mislead teams into thinking it is a project that completes. It is not. It is a state you maintain, like code coverage or test reliability. The moment you stop tending it, drift begins again.

The practical implication is that your reconciliation process should be as routine as your release process. Every new component ships with both a Figma component and a code component, with the mapping table updated before the component is considered done. Every token change goes through the pipeline, not through manual edits on one side. Every designer who creates a new component property does it in coordination with the engineer who will add the corresponding prop.

The spectrum from worst to best looks like this:

Manual mirroring. Each side is maintained by its owner. No pipeline. Changes propagate when someone remembers to do it. Drift is constant, detected late, and resolved through one on one conversations. Most teams start here.

Token sync only. The token pipeline is automated; component variants are still maintained separately. Tokens stay in sync; component parity drifts. Significantly better than nothing; still has a large category of mismatches.

Full bidirectional component and token sync with drift checks. The pipeline covers tokens. The variant mapping table is maintained as a first class artifact. Drift detection runs on some cadence, automated or process based. Reconciliation is a defined step in the contribution workflow. Parity is a property the system actively holds, not a state it fell into by luck.

Getting from manual mirroring to full sync is not a single project. It is a sequence of investments, and each step is worth making even before the next step is in place.

The workflow (copy this).

Use this sequence when establishing or auditing Figma, code parity for your system.

Step 1: Declare authoritative direction.
Write down, in your system's root README or CONTRIBUTING.md, which side leads for tokens and which side leads for components. Include the reasoning, "Tokens are authored in as JSON; Figma variables are generated from that source because the engineering team is the primary contributor to the token model." A single paragraph is sufficient. Ambiguity here is the root cause of most downstream drift.

Step 2: Audit the token pipeline.
List every token category (color, type, spacing, radius, elevation, motion). For each, verify: Is the authoritative source the declared side? Is there a pipeline step that propagates changes to the other side? Is that step automated or manual? Mark anything manual as a risk item. Prioritize automating the highest change categories first, color and semantic aliases are usually the most volatile.

Step 3: Wire the Figma token import.
Ensure Figma variables and styles are generated from (or fed into) your token source, not hand authored independently. Test the pipeline: change a semantic token value in the source, run the pipeline, confirm the Figma variable updates and the CSS custom property updates from the same change. If both sides update from one edit, the pipeline is working.

Step 4: Build the variant mapping table.
For each component in the system, list every Figma component property and its allowed values. Next to each, record the code prop and its type. Add a status column. Do this in a shared document, a Notion table, a spreadsheet, a markdown file in the repo, wherever your team will actually maintain it. The format matters less than the habit of updating it.

Step 5: Resolve the first round of mismatches.
Walk the mapping table. For every "Design only" status, decide: build the code equivalent, or remove it from Figma. For every "Code only" status, decide: add it to Figma, or document why it is intentionally unexposed. For every "Value mismatch," align the values and update the table. This first pass is usually the heaviest lift.

Step 6: Set up drift detection.
Choose a cadence and method for ongoing drift checks. At minimum: a standing item in your design system review meeting, "walk the mapping table, flag anything new." Better: an automated comparison of the token source against the Figma variables export that runs in CI or on a schedule and posts a report. Better still: a contribution checklist that explicitly requires both the Figma component and the code component to be updated before any change ships.

Step 7: Define the reconciliation process.
Write down what happens when drift is detected. Who is responsible for resolving it? What is the SLA, does it block the next release, or get triaged into the backlog? Is there a severity scale (token value mismatch is higher severity than a missing documentation state in Figma)? The process doesn't need to be elaborate, but it needs to exist so drift doesn't sit in a list forever.

Step 8: Embed parity in contribution requirements.
Any new component or token added to the system should clear a parity bar before it ships: Figma component with all variants mapped, code component with corresponding props, mapping table entry added, pipeline verified. If parity is a contribution requirement, it stops being a cleanup project and becomes a property the system holds continuously.

Produce the artifact.

Below is the full artifact for this lesson: a sync direction declaration, a variant mapping table template, and a drift reconciliation process template. Copy and adapt these for your system.

Pitfalls.

Pitfall 1: No single source, both sides hand edited.
The tell: your team says "the Figma file is the source of truth" and "the code is the source of truth" in the same meeting without anyone noticing the contradiction. Both sides accept edits directly; changes on one side are mirrored manually when someone remembers.
Fix: Declare authoritative direction in writing, enforce it in your contribution process. Every change starts on one side and propagates via pipeline, not via a human trying to remember two places to edit.

Pitfall 2: Tokens synced, components not.
The tell: you have a beautiful token pipeline and your color system is perfectly in sync, but you've never looked at whether the Button's "ghost" variant in Figma corresponds to anything in code. Nobody on the engineering team knows what "ghost" maps to.
Fix: Token sync is the foundation, not the finish line. Build the variant mapping table as a separate artifact and treat it with the same rigor as the token pipeline. Component parity is a distinct maintenance surface.

Pitfall 3: Renaming on one side only.
The tell: a token cleanup project renames to in code. The CSS deploys fine. A week later, a designer notices that all their components referencing in Figma are showing "detached" variable errors.
Fix: Any rename to a token must propagate through the pipeline to both sides before it ships. Build this into the rename checklist: "After renaming, run the pipeline. Verify Figma variables are updated. Check for any Figma frames that were pointing at the old name and update them."

Pitfall 4: No drift detection, relying on memory.
The tell: the last time a parity mismatch was caught was when a developer filed a bug saying "this component looks different from the Figma." The mismatch had been there for eight months.
Fix: Implement at minimum a manual cadenced review. If you have the infrastructure, automate a comparison of your token source against a Figma variables export. The goal is to catch drift at the moment of divergence, not when a product team trips over it.

Pitfall 5: Overestimating what tooling does.
The tell: the team evaluates a design to code sync tool, sees a demo where components are automatically generated, and assumes the tooling will solve parity. Six months later they are debugging the output of auto generated components that don't match the system's architecture because the Figma file wasn't structured consistently to begin with.
Fix: Evaluate tooling against your model, not instead of it. Ask: "Given the way we have structured our Figma components and our token architecture, what specifically will this tool automate, and what will it still require a human to do?" Tools amplify your model. They cannot substitute for it.

Pitfall 6: Treating parity as a one time setup.
The tell: the team does a "parity sprint" at the start of the year, aligns everything, publishes the mapping table, and considers it done. By the following quarter, two new components were added to Figma without corresponding code components, and a major spacing token was renamed in code without updating the Figma variables.
Fix: Parity is a property you maintain, not a project you complete. The contribution checklist, the drift detection cadence, and the reconciliation process are ongoing operations. Schedule a regular parity review the same way you schedule release cuts.

Terms used.
Design system, the contract binding tokens, components, documentation, and governance into one coherent source of truth for UI, spanning design and engineering.
Drift, the slow divergence between design intent and shipped code, or between two tools rendering the same shared model differently; the core failure that parity work exists to prevent.
Design token, a named design decision stored as platform agnostic data instead of a hardcoded value, so one source feeds every platform.
Primitive token (global token), the raw, value named tier of tokens (blue 500, space 200): a flat, exhaustive palette of colors, type, spacing, radii, and elevation.
Semantic token (alias token), a token named for its role (color background danger) that points at a primitive, forming the seam along which theming happens.
Three tier token architecture, the structure primitive becomes semantic becomes component that separates raw values, role based meaning, and component scoped overrides.
Token transformation, converting one structured token source into per platform outputs (CSS custom properties, iOS, Android, JSON); the pipeline step that propagates the authoritative source into both Figma and code.
Figma variables/styles, Figma's mechanisms for holding token values so the design tool and code can share one token model. Variables support modes (light/dark) and are programmatically accessible; styles cover color, text, effect, and grid definitions.
Figma, code parity, the maintained equilibrium in which the design tool and codebase render the same tokens, components, and variants.
Authoritative direction, the documented decision of which side (design or code) is the source of truth that the sync propagates from; the most critical architectural decision in any token pipeline.
Drift detection, monitoring for divergence such as a design variant with no code equivalent or a token renamed on only one side.
Design to code handoff, tooling and process that translate design intent into code aligned output and surface mismatches; complements the token pipeline by addressing component level parity.
Variant, a named visual or behavioral version of a component (primary/secondary, sm/md/lg) modeled declaratively rather than via boolean prop sprawl; the unit of component parity between Figma and code.
Component API, the public prop surface of a component (variant, size, state) that maps to token driven styles and hides internals; the code side representation of what Figma component properties describe.
Mode, a variant within a theme such as light, dark, high contrast, or density; directly representable as Figma variable modes when the token pipeline is correctly wired.
CSS custom properties, native CSS variables, the common runtime mechanism for delivering and swapping token values on the web; the typical output format of the token pipeline for web consumers.
Adoption, the degree to which teams and surfaces consume the system instead of reinventing it; parity failures depress adoption because teams lose confidence that the system reflects what ships.

Going deeper.

Read:
Study the Figma documentation on variable collections and modes, understanding the data model Figma exposes programmatically is prerequisite knowledge for designing a pipeline that treats it as a sync target rather than a hand edited artifact.
Read the Style Dictionary documentation qualitatively (without focusing on specific version syntax) to understand the transformation model: one source, many platform outputs. The concept generalizes to any token pipeline architecture.
Look for design system post mortems and case studies from companies that have described their Figma, code sync setup. The implementation details vary, but the patterns, authoritative direction, pipeline vs. manual, variant mapping, drift cadence, recur reliably.

Practice:
Take one component in your system, pick the one with the most variants, and build its mapping table from scratch. Don't look at documentation; open Figma in one window and the component's TypeScript props in another and catalog every property. You will find at least one mismatch.
Simulate a token rename: change one semantic token name in your source, run whatever propagation step you have (or do it manually if you don't have one yet), and trace every place the old name was referenced. The friction you feel is proportional to how much manual work your current pipeline requires.
Draft a one paragraph authoritative direction declaration for your system. If writing it causes debate about which side actually leads, that debate was already happening silently and you just made it visible.

Bridge to rung 8, Accessibility Baked In by Default:
Parity work and accessibility work are closer than they appear. When you wire your token pipeline correctly, you create the infrastructure for accessibility by default: a semantic token carries the intent that this foreground will always be readable on the action primary background, a pairing decision, not just a value. When the pipeline propagates that token to both Figma and code, designers can see whether the contrast holds in Figma's built in contrast checker, and code inherits the same value at runtime. The token is the enforcement mechanism.

Rung 8 takes that infrastructure and extends it: it asks what has to be true about every component so that accessibility is a property consumers inherit rather than a responsibility they shoulder. Correct semantic HTML, keyboard navigation, focus management, ARIA attributes used only where native semantics fall short, reduced motion tokens, and accessibility gates in CI, these are the topics waiting on the next rung. The parity work you've done here means the token infrastructure is already in place. Rung 8 is about using it deliberately.


Part 12. Accessibility By Default.

Accessibility Baked In by Default.
The leverage point: an accessibility bug in a system component is replicated across every product that uses it, and so is the fix.

Tier: Advanced Lesson handle: An accessibility audit of one component against a real checklist (semantics, keyboard, focus, contrast, reduced motion), the fixes applied, and an automated a11y check wired into the component's test/review gate.

Intuition.

Picture a large apartment building constructed in the 1970s. Each unit has a tiny electric space heater bolted to the wall, not because the architect made a heating decision, but because nobody built central heat into the structure, so every tenant bought their own solution. The heaters are different brands, different capacities, some broken. Some apartments are always cold. The tenants who couldn't lift or install a heater just go cold.

Now picture the same building constructed with a central heating system. Every unit is warm by default. The tenant who uses a wheelchair, the tenant with arthritis, the tenant who moved in on a Tuesday with zero time to shop, all of them are warm. The warmth is a property of the building, not a property of each tenant's initiative.

Accessibility in a design system works exactly this way. When you put the a11y work inside the system's components, correct HTML semantics, keyboard interaction, focus management, ARIA where native falls short, contrast safe color pairings, reduced motion aware animation tokens, every product that consumes the system gets those properties for free. The product team doesn't have to make a conscious choice, hire a specialist, or even know that needs. They use, and already got that right.

The alternative is space heaters. Every product team litigates accessibility on their own. Some do it well. Many do not. Some don't do it at all. And because they're all building on the same underlying components, perhaps a component that has a broken focus trap or a color pairing that fails contrast, they're all building on the same flaw. The system amplifies both the problem and the fix.

This lesson is about building the plumbing.

What's actually happening.

The amplification effect, in both directions.

A design system is a multiplier. When a system component is used across fifteen product surfaces, any property of that component, good or bad, appears fifteen times. If your component doesn't expose a type attribute and defaults to in an implicit form context, that bug is in fifteen places simultaneously. If your modal component doesn't trap focus, every modal in your product suite leaks focus into background content when opened.

The fix has the same leverage. You patch the focus trap in one place. Every modal, everywhere, is fixed on the next release. This is not an incremental improvement, it's the force multiplier that makes a11y tractable at scale.

The consequence is equally important: if your system has no a11y guarantees, the product teams are not starting from a neutral baseline. They are starting from whatever the system did, which is often actively incorrect, using where was needed, or relying on onClick for keyboard interaction while forgetting onKeyDown. Teams inherit incorrect semantics and have to unpick them, which is harder than building right the first time.

Native semantics first, always.

The most foundational concept in system level a11y is that native HTML semantics must come first, before any ARIA consideration. Native HTML elements carry built in behavior that ARIA cannot fully replicate: a is keyboard focusable by default, fires on both Enter and Space, announces its role to assistive technology, and participates correctly in form submission. A with requires you to manually add tabindex, handle both keydown events, wire the ARIA, and verify that every browser/screen reader combination handles it. You've done more work to get a worse result.

The principle is sometimes stated as "no ARIA is better than bad ARIA." Incorrect ARIA is actively harmful, it overrides correct native semantics with wrong ones, creating an experience that is worse for screen reader users than if you had written nothing at all. The right hierarchy is: use the correct native element, then enhance with ARIA only where native falls short, never as a substitute for correct markup.

In a system context, this means your component implementation choices determine the semantic quality of every surface built on top. If your component renders its tab triggers as elements, every product team using your tabs is shipping a keyboard and screen reader failure. If it renders them as elements inside the correct ARIA tab pattern, every product team inherits the correct experience.

The auditable question for every system component is: what does the generated DOM look like, and does it use the correct semantic elements?

Keyboard interaction.

Keyboard access is the bedrock of accessibility, it serves users who cannot use a pointer device, screen reader users who navigate by keyboard, power users, and anyone using a device without a mouse. WCAG's focus on keyboard operability is extensive and specific for good reason.

For system components, keyboard interaction has two layers.

The first is basic operability: every interactive element must be reachable by Tab, and its action must be triggerable. For buttons, that means Enter and Space. For links, Enter. For form controls, the appropriate key. This is mostly handled correctly if you use native elements, native and handle this without any JavaScript.

The second is interaction patterns: composite widgets like menus, tabs, comboboxes, trees, and date pickers have defined arrow key navigation patterns. These patterns are not guesswork, the ARIA Authoring Practices Guide (APG) is a reference that specifies, for each widget type, which keys do what. A menu opened with Enter should navigate its items with the up and down arrows, should close on Escape, and should return focus to the trigger on close. A tab list should move between tabs with left and right arrows, not Tab. Getting these patterns right is genuinely complex work.

This complexity is exactly why the system is the right place to solve it. The keyboard interaction for a disclosure widget, a combobox, or a date picker needs to be implemented correctly once. Every product team should not be independently re implementing arrow key navigation for a menu, that's how you get ten different menu keyboard behaviors across your product suite, nine of which are wrong.

Focus management in overlays, menus, and dialogs.

Focus management is where teams most commonly fail in practice, and it is one of the highest impact a11y properties a system can own.

When a user opens a modal dialog, three things must happen:
Focus must move into the dialog, to a logical starting point (usually the first focusable element, or the dialog's heading).
Focus must be trapped inside the dialog, Tab and Shift+Tab must cycle only through focusable elements within the dialog, not escape to background content.
When the dialog closes, focus must return to the element that triggered it.

None of this happens automatically. All of it requires explicit implementation. If focus is not trapped, a keyboard user pressing Tab will navigate through background content while the dialog is open, visually the dialog is there, but their focus cursor has left it. Screen readers may announce background content as if the dialog isn't present. This is a severe usability failure for keyboard and screen reader users.

The same patterns apply, with variations, to dropdown menus, popovers, drawers, and tooltips. Each has defined behavior for where focus goes when opened, how it is constrained, and where it returns on close.

A system component that handles focus management correctly does something profound: product teams cannot accidentally break it. The component opens, traps focus, and returns focus on close. The product team doesn't write that code. They don't forget to write it. They don't get it half right. They just use the component.

ARIA, the finishing layer, not the foundation.

ARIA (Accessible Rich Internet Applications) is a set of HTML attributes that provide semantic information to assistive technology. The important word is "additional", ARIA can only add or override semantic meaning; it cannot change how an element behaves or make an element keyboard operable.

For a system component author, ARIA has specific legitimate uses:

Labeling: and connect an element to its label when the visual relationship is not expressed in the DOM structure. An icon button with no visible text needs an. A form field whose label is a floating label might need pointing at the label element.

Live regions: announces dynamic content changes to screen readers without a focus move, status messages, toast notifications, loading states, error messages that appear without a page navigation.

Expanded/collapsed state: communicates whether a disclosure or accordion section is open or closed.

Relationships, and express relationships between elements that are structurally separate in the DOM.

Composite widget roles: for elements that do not have a native HTML equivalent, tab lists, trees, grids, ARIA provides role, state, and property attributes that define the widget semantics when combined with correct keyboard handling.

The system author's job is to know which of these each component needs and to apply them correctly and consistently. The product team's job is to provide the content, the label text, the live region message, not to know which ARIA attributes make it work.

One specific trap for system authors: never add ARIA to paper over a broken semantic. A with that has no keyboard handler is more broken with the ARIA than without it, because now assistive technology announces it as a button but it still doesn't work with a keyboard. Fix the element first.

Token level guarantees.

Accessibility lives not only in component behavior but in the visual properties encoded in tokens. Three areas matter most.

Contrast: color combinations where text appears over a background must meet contrast ratio thresholds defined by WCAG. The specific thresholds differ by text size and weight, larger, heavier text can meet accessibility at a lower ratio than small body text. The token system is the right enforcement layer here. If your semantic tokens define color pairings, used over, then the system can pre validate those pairings at design time and at build time. The component consuming inherits a contrast safe pairing without knowing what the raw hex values are.

This means a11y contrast analysis is most efficiently done at the token level, not the component level. Validate that every defined semantic foreground/background pairing meets the appropriate threshold. Components using those pairings are then compliant automatically. Checking contrast component by component after the fact is inefficient and misses the system level leverage.

Reduced motion: some users configure their OS to prefer reduced motion, either because vestibular disorders make animation physically uncomfortable or nauseating, or simply by preference. CSS and JavaScript both provide ways to detect this preference. The right place to honor it is in your motion tokens. If your system defines transition duration and easing as tokens, you can define a reduced motion variant of those tokens that collapses durations to near zero or uses a simple opacity fade instead of translate/scale animations. Any component consuming motion tokens correctly gets this behavior for free. Product teams do not have to write queries for every animation they use.

Target size: interactive controls need to be large enough to activate reliably, especially on touch surfaces. WCAG defines minimum target size criteria. The right way to enforce this in a system is through your spacing and sizing tokens: define minimum heights and widths for interactive components at the token level, use those tokens in component styles, and document the expectation. A button component that uses inherits compliant touch targets in every product without the product team making a size decision.

Build vs. hand roll: the case for headless primitives.

The keyboard interaction patterns for composite widgets are genuinely hard to get right. Menus, comboboxes, date pickers, tree views, multi select listboxes, each has specific, nuanced keyboard requirements that vary by operating system, browser, and screen reader combination. Getting them fully correct requires extensive testing across a matrix of combinations.

Several open source libraries exist specifically to solve this problem: they supply the behavioral and accessibility layer for common widgets, keyboard handling, focus management, ARIA attributes, with no styling opinions. Your system's styled components wrap the headless primitive and provide the visual layer. This is the headless (unstyled) primitive pattern.

The argument for building on a headless primitive library rather than hand rolling these behaviors is straightforward: the maintainers of those libraries have tested across the combinations, fixed the edge cases, and track changes in browser and assistive technology behavior over time. Hand rolling a combobox keyboard handler is a substantial investment; maintaining it as browser implementations change is an ongoing one.

The argument for hand rolling is control, a headless library brings its own API shape, its own opinions about state management, and its own bundle cost. Some design systems prefer to own the full implementation.

For most teams, building on a well maintained headless library for complex interactive widgets is the responsible choice. The accessibility quality that library provides would cost significant investment to match from scratch, and the ongoing maintenance burden is real. For simpler interactive elements, buttons, checkboxes, basic form controls, native HTML handles the accessibility and there's nothing to hand roll.

The system author's decision is: for each component type, what is the right foundation? Native HTML (always the first preference), headless primitive (for complex interactive patterns), or custom implementation (for patterns not covered by available libraries)?

Automation versus manual testing.

Automated a11y tools, axe core and similar libraries, can detect a specific, well defined set of accessibility violations: missing image alt text, insufficient contrast ratios (when checking static color values), missing form labels, duplicate IDs, invalid ARIA roles or attribute combinations, elements that aren't keyboard focusable but have interactive roles. These are real bugs, and catching them automatically is valuable.

But automated tools are famously limited in coverage. Focus order, whether focus is trapped correctly in a modal, whether an ARIA live region is actually announcing at the right time, whether a keyboard pattern matches user expectations, these require human testing, ideally with actual assistive technology.

For a design system, the right testing regime has both layers. Automated axe style checks run in the component test suite and in CI, catching violations on every PR. Manual testing, with keyboard only, with a screen reader, against the component's specific interaction checklist, happens before a component ships and before any significant change to its behavior.

The automated check is the gate that prevents regressions. The manual check is how you verify the component was correct in the first place.

The critical organizational point is that these checks must be gates, not suggestions. An a11y failure in the automated check should block the PR. Not generate a warning. Not appear in a report someone reviews quarterly. Block the PR. A system that allows a11y regressions to ship has no systemic guarantee, it just has good intentions.

The spectrum.

It helps to see a11y practice as a spectrum rather than a binary:

Afterthought: a11y is fixed reactively, if at all. No checklist, no automation. The system has no a11y guarantees. Product teams are on their own.

Per component manual checks: each component is audited against a checklist before shipping. Keyboard tested. Screen reader tested. But no automation, so regressions silently accumulate between audits.

Systematic gates plus token guarantees: automated checks run on every PR and block on violations. Components are built on correct semantics and headless primitives. Token pairings are pre validated for contrast. Motion tokens encode reduced motion. Target sizes are enforced. The system provides a documented a11y guarantee.

The goal of this lesson is to help you operate at the third level, where a11y is structural rather than procedural.

The workflow (copy this).

This workflow takes one component from zero through a full a11y hardening. It is repeatable for every component in your system.

Step 1, Define the component's a11y contract

Before writing or auditing any code, write down what the component must do. Use the five checklist categories: semantics, keyboard interaction, focus management, contrast, and reduced motion. For a modal dialog, for example: correct role and aria modal, triggers must be native buttons, focus moves in on open and returns on close, Tab cycles only within, Escape closes and returns focus, all text meets contrast thresholds, enter/exit animation respects prefers reduced motion.

This contract becomes the manual audit checklist and informs what the automated check will catch.

Step 2, Audit the current implementation against each category

Inspect the generated DOM. Does the component use correct HTML elements, or is it div soup? Assign roles manually if needed, do they match what ARIA requires for this widget type?

Keyboard test in a real browser with mouse disconnected. Tab to the component. Trigger it. Navigate within it. Close it. Check: can you reach it? Can you operate it? Does focus go where expected? Does it come back?

Open a screen reader and test. Navigate to the component. Does it announce correctly? Are labels present? Are state changes announced?

Check contrast. Take the foreground and background token values this component uses and compute the ratio, or use a tool to check the rendered output.

Check animation. Set your OS to prefer reduced motion. Does the component still animate?

For each finding, note: what is broken, which category it falls in, severity.

Step 3, Fix in priority order: semantics, keyboard, focus, ARIA, tokens

Fix native semantics first. Swap for. Swap for. Any other repair depends on this foundation being correct.

Fix keyboard interaction next. For simple components, using native elements usually solves this. For composite widgets, implement the correct keyboard pattern per the APG or integrate a headless primitive.

Fix focus management. Implement the open/close focus choreography for overlays. Verify it with keyboard only testing.

Add or correct ARIA last. With correct semantics and keyboard behavior in place, ARIA fills the gaps: labels, live regions, state attributes.

Fix token level issues: update contrast failing color pairings in tokens (not in the component, fix it at the token source). Add reduced motion handling to motion tokens and verify components consume them.

Step 4, Write the automated check

Add an axe core based test (or your toolchain's equivalent) to the component's test file. At minimum: render the component in each major state (default, open, disabled, error, loading) and assert no violations. If your test runner supports it, run the check against the component's interactive states.

Wire this check into CI so it runs on every PR to this component.

Step 5, Document the a11y contract

Add an a11y section to the component's documentation. List: the keyboard interactions, the ARIA attributes the component sets, what the consumer is responsible for providing (labels, descriptions), and known limitations. This documentation is part of the component's public API.

Step 6, Establish the gate

Confirm that the automated check is configured as a required CI check, not advisory. Update the PR template or component contribution checklist to include manual a11y verification. Define what "done" means for a11y before a component is considered shippable.

Produce the artifact.

js
// Example using @axe core/react or vitest axe equivalent
import render from '@testing library/react';
import axe, toHaveNoViolations from 'jest axe';
// or your framework's equivalent

expect.extend(toHaveNoViolations);

describe(' ComponentName accessibility',  =
it('has no axe violations in default state', async  =
const container = render;
const results = await axe(container);
expect(results).toHaveNoViolations;
);

it('has no axe violations in open/active state', async  =
const container = render;
const results = await axe(container);
expect(results).toHaveNoViolations;
);

// Add one test per major state: disabled, error, loading, etc.
);

Pitfalls.

Pitfall 1: ARIA bolted over broken semantics

The tell: a component uses a structural element like or for interactive content, then wraps it in ARIA roles and attributes to "fix" it. The implementation looks like it's trying, there's a, maybe even an, but the underlying element has no keyboard behavior, no native action semantics, and the ARIA is fighting against rather than enhancing the structure.

Fix: audit the component's generated DOM before touching ARIA. Identify every interactive element and verify it uses a native HTML element with the correct built in behavior. Swap for. Only after semantics are native and correct should you add ARIA for the gaps native HTML genuinely cannot fill.

Pitfall 2: Focus not managed in overlays

The tell: opening a modal or dropdown doesn't move focus into it. Tab key navigates through background content while the overlay is visually present. Closing the overlay leaves focus on document.body or on an element unrelated to the one that triggered opening. Keyboard and screen reader users experience the overlay as either invisible or inescapable depending on what was broken.

Fix: implement explicit focus management for every overlay type component, dialogs, drawers, menus, popovers. Define the open and close choreography in the component: focus moves in on open, is constrained during open, returns to trigger on close. Test with keyboard only before shipping. Consider using a headless primitive library whose focus trap is already tested across browsers and screen readers.

Pitfall 3: Contrast checked by eye

The tell: a designer or developer looks at a color combination and judges it "readable enough." No ratio is computed. The combination looks fine on a calibrated monitor in a bright office but fails at the contrast thresholds WCAG defines. The pairing ships, and large numbers of users with low vision conditions, or anyone using the product in suboptimal conditions, experience degraded legibility.

Fix: validate contrast ratios computationally. Do this at the token level, enumerate every semantic foreground/background pairing and run a contrast calculation against the threshold appropriate for the text size and weight. Make this part of your design token build process, not a post hoc check. Color pairings that fail are corrected in the token source, which propagates the fix everywhere those tokens are used.

Pitfall 4: Reduced motion ignored

The tell: the product has rich animations, transitions, micro interactions, entrance effects. When a user with a vestibular disorder enables their OS's reduced motion preference, nothing changes. The animations continue. The user experiences discomfort, motion sickness, or worse. This is not a hypothetical, it is a real medical consideration for a real portion of your user base.

Fix: ensure your motion tokens include a reduced motion variant. Define durations at near zero (not exactly zero, a tiny duration prevents jarring snaps) and replace translate/scale animations with simple opacity transitions for the reduced motion case. Every component that uses motion tokens inherits this automatically. Add it to the a11y checklist and test it with OS reduced motion enabled before shipping any animated component.

Pitfall 5: Tiny targets with no enforcement

The tell: icon buttons, toggle controls, or compact UI elements are sized to their content with no minimum touch target applied. On mobile, users mis tap frequently. Users with motor control differences miss the target almost every time. The design looks clean but is functionally inaccessible on touch.

Fix: define minimum target size values in your spacing and sizing token system. Apply those tokens as minimum height and minimum width to all interactive controls in the component layer. Document the requirement. Include target size in the component audit checklist. This is one of the lower effort a11y wins available, a few token definitions and consistent application in component styles prevent the entire class of problem.

Pitfall 6: No automated gate, so regressions silently ship

The tell: the system had its components audited at some point in the past. The audit was thorough. But since then, a dozen PRs have modified component internals, a refactor changed how a button's inner element is structured, a new state was added without updating ARIA, a variant was added with a color pairing that no one checked. There is no automated check, so no one noticed. The a11y that existed when the audit ran may no longer exist today.

Fix: an audit without an ongoing gate is a snapshot, not a guarantee. Wire automated axe style checks into the component test suite for every component in the system, and make those checks required CI gates. The purpose is not to catch everything, automated tools have limited coverage, but to catch regressions in the things they can catch, automatically, on every change. The manual audit is how you verify initial correctness. The automated gate is how you preserve it.

Terms used.
Accessibility (a11y): the property of being usable by people with disabilities; baked into system components so every consumer inherits it.
WCAG: the Web Content Accessibility Guidelines whose success criteria (contrast, focus visibility, target size) components are held accountable to. AA is the standard practical target; specific numerical thresholds vary by criterion.
Semantics (native): using correct HTML elements so assistive technology understands a component before any ARIA is added. A communicates role, supports keyboard activation, and participates in forms; a does none of these without manual instrumentation.
ARIA: accessibility attributes used only where native HTML semantics genuinely fall short, for labeling, state, live regions, and complex widget roles. Incorrect ARIA is actively harmful; it should never substitute for correct markup.
Focus management: controlling keyboard focus correctly, especially for overlays, menus, and dialogs, moving focus in on open, trapping it during open, and returning it on close.
Contrast ratio: the measured luminance difference between foreground and background, governed by token pairings to meet accessibility thresholds. Validated computationally, not by eye.
Reduced motion: the user OS preference to minimize animation, honored through motion tokens that collapse durations and substitute less disorienting animation styles.
Target size: the minimum interactive area for a control, enforced via spacing and sizing tokens to ensure reliable activation on touch and for users with motor control differences.
Accessibility gate: an automated or manual a11y check in the test/review pipeline that blocks releases with regressions. The gate turns a one time audit into an ongoing guarantee.
Headless (unstyled) primitive: a component that supplies correct behavior and accessibility with no styling, keyboard handling, focus management, ARIA, wrapped by a thin styled layer. Used for complex interactive widgets where getting these behaviors right from scratch is high cost and high risk.
Motion tokens: duration and easing values that standardize animation across the system and encode reduced motion behavior so components inherit the preference automatically.
Interaction state: a visual state a component must handle: hover, focus, focus visible, active, disabled, loading. Each state must be keyboard and screen reader accessible, not just pointer driven.
Design system: the contract binding tokens, components, documentation, and governance into one coherent source of truth for UI, and in the context of this lesson, the amplifier that propagates both a11y bugs and a11y fixes across every consuming product.
Semantic token (alias token): a token named for its role (color text primary) that points at a primitive, the layer at which contrast guarantees are enforced by pre validating every foreground/background pairing.

Going deeper.

Read:
The ARIA Authoring Practices Guide (APG) at the W3C, it contains the authoritative keyboard interaction patterns for every composite widget type. Bookmark it. Every tab list, menu, combobox, and tree you build should trace back to it.
axe core documentation, understand what the tool can and cannot detect. The list of rules it checks is extensive and the documentation of each rule explains the underlying WCAG criterion.

Practice:
Take one system component with non trivial interaction, a dropdown menu, a modal, a combobox, and run through the full audit checklist in this lesson by hand. Then wire the automated check. The muscle memory of keyboard testing a real component is worth more than any amount of conceptual reading.
Disable all pointer devices and use your product for ten minutes. Notice every place you get stuck. Those are the highest priority keyboard gaps.
Enable a screen reader on your development machine (VoiceOver on macOS, NVDA on Windows) and navigate through one component. Hear how it announces. Compare what you hear to what a sighted user sees.

Bridge to Rung 9, Governance, Contribution, and Versioning:

The a11y work in this lesson creates a new question: who is responsible for maintaining it? When a contributor proposes a new component, who verifies it meets the a11y bar before it enters the system? When a product team wants an exception, a component that doesn't meet the standard contrast threshold because a brand color can't move, who decides? When a breaking change to a component's ARIA structure is necessary, how is it communicated and how are consumers migrated?

These are governance questions, and they are the subject of Rung 9. The a11y guarantee the system makes is only as strong as the governance model that enforces it. An accessibility gate with no one responsible for keeping it active is a gate that will be bypassed when it's inconvenient. The next rung builds the operating model, contribution standards, review roles, release process, and versioning, that keeps every guarantee the system makes, including its a11y guarantees, alive over time.


Part 13. Governance Contribution Versioning.

Governance, Contribution, and Versioning.
A system without an operating model either ossifies or sprawls, both kill it. Without governance, the system either freezes because only one team can touch it, or explodes because every team can.

Tier: Expert Lesson handle: A written governance and contribution document (inclusion bar, contribution flow, review roles, deprecation path) plus a versioning and release policy covering semver, changelogs, breaking change migration, and the distribution/packaging choice.

Intuition.

Picture a city that starts as a blank grid. A few dedicated city planners lay out the streets, the zoning districts, the utility lines. Early on it works perfectly, everything is intentional, every block reflects a coherent plan. But the city grows. New neighborhoods want new building types. The original planners are overwhelmed. Some neighborhoods just start building whatever they want because waiting for approval takes three months. Other neighborhoods submit every tiny request to the planning board and clog it for months. Eventually you have two failure modes: a city frozen in its original 2012 grid because the planning department is a bottleneck, or a city that looks like five different cities badly stitched together because everyone built however they liked.

A design system is that city. The governance model is the zoning board, the body that decides what gets built, where, to what standard, and by whom. The contribution process is the permit application, the defined flow that lets people add things without chaos. The inclusion bar is the zoning code itself, the standard a proposal must clear before it gets approved. The versioning policy is the building numbering system and permit history, the record of what changed, when, and what existing structures have to be updated to comply.

A city without a zoning board either freezes (one overworked planning team handles everything) or sprawls (everyone builds without permits). A design system without governance does exactly the same thing. The question at rung 9 is not whether you need governance, you do, but which governance model fits your org, how you write the rules clearly enough that contributors can self serve, and how you manage versioning so that every downstream consumer knows what changed and how to respond.

What's actually happening.

The core tension: stability vs. contribution.

Every mature design system lives in a permanent tension. Consumers want stability, they want to upgrade and have nothing break. Contributors want to improve things, they want to add components, fix APIs, rename tokens for clarity. Those two desires conflict constantly. Governance is the mechanism you build to manage that conflict productively rather than destructively.

Stability without contribution means the system stagnates. The product teams need a component the system doesn't have, they build it locally, that local component gets copied five times, and now you have six slightly different implementations of the same thing, which is exactly the drift problem the system exists to prevent. The system has become irrelevant because it can't keep up.

Contribution without stability means every upgrade is an adventure. Consumers never know what they're getting. Breaking changes ship unlabeled. Token names change without warning. Teams stop upgrading because they can't afford the integration cost, and you end up with a fragmented install base where half your consumers are two major versions behind, again, defeating the purpose.

The governance model, contribution process, inclusion bar, and versioning policy together form the operating model that holds this tension in a livable equilibrium. None of these are permanent, you revisit them as the org changes. But at any given moment, you need all four working together.

Governance models: three archetypes and their failure modes.

Centralized governance means a dedicated team, usually called the design systems team, owns the system, reviews all changes, and is the only one who merges to main. This model produces high consistency because every change passes through people who understand the full system. It also produces a bottleneck. The moment the org grows past a certain size, the dedicated team becomes the constraint. Product teams file tickets and wait weeks. They route around the system. The governance model that was supposed to ensure quality starts destroying adoption.

Centralized governance fits small to medium orgs where a dedicated team can keep up with demand, or very early systems where establishing strong norms matters more than throughput. Once you have more than a handful of product teams filing requests, you start hitting the ceiling.

Federated governance means product teams are permitted, even encouraged, to contribute directly to the system under shared standards. The design systems team becomes standards setters, reviewers, and maintainers of the core, but they don't write every component. Individual contributors from product teams propose, build, and iterate on components; the core team reviews for quality and system fit. This scales much better. Contribution throughput grows with org headcount rather than being capped by the core team.

The failure mode of federated governance is inconsistency and ownership ambiguity. If the standards aren't clear, you get components that technically pass review but feel like they came from different systems. If there's no clarity on who maintains a component once it ships, contributed components become orphans, nobody keeps them up to date, nobody fixes accessibility regressions, nobody handles migration when an API needs to change.

Hybrid governance blends both. The dedicated team owns the foundational layer, primitives, tokens, core components, the build pipeline, documentation infrastructure. Product teams contribute at higher levels, patterns, complex compositions, product specific components that clear an inclusion bar to be promoted. The core team sets standards, reviews, mentors contributors, and handles releases. This is the most common model for large orgs and the most durable, but it requires more explicit role definition because the line between "core team owns" and "contributors own" needs to be drawn clearly.

Matching the model to the org.

The wrong governance model for your org is worse than no model. A centralized model in a large federated org creates a bottleneck that destroys trust and drives teams to bypass the system. A federated model in a small org with weak standards produces drift so fast the system loses coherence before it ever gains critical mass.

Ask these questions: How many product teams file requests per quarter? How long can they tolerate waiting? Does the org have a culture of shared ownership, or is work strongly siloed? Does the design systems team have enough headcount to review everything centrally? Are there enough experienced contributors who understand the system deeply enough to build to its standards?

A rough heuristic: fewer than five product teams and a small dedicated systems team, start centralized. Five to fifteen product teams, move toward hybrid, define clear contribution paths for the most common request types. More than fifteen product teams, federated is the only model that scales, and your primary investment is in standards clarity and contributor tooling, not review bandwidth.

The contribution process: from request to shipped.

Regardless of model, every healthy contribution process has the same logical shape:

Proposal. Someone identifies a need. A product team needs a new component. An existing component has an API that doesn't scale. A token is named poorly. The process starts with a proposal, not a pull request, a proposal. This can be a lightweight RFC (request for comment), a GitHub discussion, a Notion doc, a one pager. The format matters less than the discipline of decoupling "should we do this?" from "here is my implementation."

The proposal stage is where the inclusion bar is applied. The system team (or whoever reviews proposals in your model) asks: does this belong in the system, or is it product local? Does it solve a problem multiple teams have, or just one? Is it general enough to be used correctly across contexts, or is it so product specific that abstraction would make it wrong?

Design review. If the proposal clears the inclusion bar, the design work happens. In Figma, the component is built aligned to the token model. The variants map to planned API props. This stage is a checkpoint: does the design reflect the system's visual language? Are tokens used correctly? Are all interaction states handled? Does it work in both light and dark mode?

Implementation. The code component is built against the approved design. In a federated or hybrid model, this might be done by the proposing team. In a centralized model, the core team builds it. Either way, implementation should follow the system's established patterns for component APIs, variant modeling, token consumption, accessibility, and testing.

Review. The system team (or a designated reviewer pool) reviews the implementation. This is not a code review in the ordinary sense, it is a system fit review. Does the API surface follow conventions? Are tokens used correctly at all three tiers? Are all interaction states handled? Does it pass accessibility gates? Is documentation co located and complete? Does it match the approved design?

Merge and release. The component lands on a release branch, not directly to main. It ships in the next scheduled release, versioned appropriately.

Rejection at any stage loops back to the prior stage rather than killing the proposal outright.

The inclusion bar: the system's immune system.

The inclusion bar is the most important governance artifact you will write, and the one that will be under the most pressure. Product teams want their problems solved now. The fastest path to their specific solution often involves getting their specific component into the system. The pressure to absorb every one off is relentless, and it kills systems in slow motion.

A component that clears the inclusion bar has most of these properties:

Multiple teams need it. If only one team has a use case, the component is not system ready. It might become system ready when a second or third team encounters the same need, at that point, pull it up. Until then, it lives locally.

It can be abstracted without being wrong. A component that is only correct for one specific product context is not a system component, it is a product component that wants to wear a system costume. If abstracting it requires so many props and escape hatches that the API becomes unmanageable, it does not belong.

It respects the token model. A component that hardcodes values, or that would need to break the three tier token architecture to work correctly, is not ready.

It can be kept up to date. Someone is committing to maintain it. If no one will own ongoing accessibility patches, API evolution, and documentation updates, the component will become a liability not an asset.

The inclusion bar is not a rejection. It is a placement decision. A component that does not clear the bar belongs in a product specific shared library, or in a documented pattern that references system primitives, until it meets the bar. Being explicit about this prevents the politics: "we're not saying no to your component, we're saying it lives locally until it proves system fit."

The recurring judgment: system vs. product local.

Even with a clear inclusion bar, you will face judgment calls regularly. A senior designer argues that the system is missing a data table component and that their product team has built a good one. Does it go into the system? A product team has built a complex filtering UI. It's polished and accessible. Does it go into the system?

The answer is always the same process, not the same verdict: apply the bar. How many teams need it? How well does it abstract? Can it be maintained? The pressure to include everything comes from a real place, teams want the credibility of being in the system, and they want other teams to use the thing they built. But the system's job is not to host every good component. Its job is to prevent drift by being the canonical answer for the things it covers. A system that covers too much becomes unmaintainable and loses the trust that makes it worth adopting.

Deprecation: how things leave the system.

Components and tokens do not live forever. APIs become outdated. A component is superseded by a better one. A token is renamed for clarity. A whole category of components gets replaced by a headless primitive that consumers style themselves. Without a deprecation path, old components linger indefinitely, consuming maintenance time, creating confusion about which version to use, and preventing the system from evolving.

A deprecation path has four stages:

Announce. In a minor release, the component or token is marked deprecated. In code, this is typically a console warning or a JSDoc annotation. In documentation, a deprecation banner appears with the reason and the migration path. Changelogs and release notes call it out explicitly.

Grace period. Consumers have a defined window, typically one to two major versions, or a defined calendar period, to migrate off the deprecated item. During this period, both the old and new versions coexist. The system team monitors adoption of the replacement and may provide migration support.

Removal. The deprecated item is removed in the next major version. This is a breaking change and is treated with all the care breaking changes require (see below). The removal is in the changelog, a migration guide is available, and ideally a codemod handles most of the mechanical work.

Documentation archive. Even after removal, keep a read only doc page for the removed item explaining what it was, why it was removed, and where to go instead. Teams on older versions may still reference it, and the history is useful context for future decisions.

A component or token is in exactly one of these states at a time, and the transitions only move forward.

Semantic versioning: the contract with consumers.

Semantic versioning, major.minor.patch, is not just a numbering convention. It is a communication protocol between you and every team consuming your system. The protocol is: a patch change fixes something without behavioral change; a minor change adds something new without breaking existing usage; a major change requires consumers to update their code.

In a design system, the semantics are slightly stricter than in a typical library because the blast radius of a breaking change is uniquely wide. When a major version of a general purpose library ships a breaking change, it affects consumers of that one library. When a design system ships a breaking change, it affects every product surface simultaneously. A button API change propagates to every button in every product. A token rename propagates to every consumer of that token across every platform. This is why breaking changes demand extraordinary care.

What counts as a breaking change in a design system:

A component prop rename or removal is breaking. Adding a required prop is breaking. Changing the default value of a prop in a way that alters visual output is breaking, even if the API is technically backward compatible, a component that suddenly renders differently is a breaking change for the consumer's design review and QA process.

A semantic token rename is breaking. Even if the value the token points to does not change, any consumer who referenced the token by name now has a broken reference. This is the token versioning pain: renaming to is a breaking change downstream for every team using that token, whether in CSS, in Figma variables, or in platform specific token outputs. Rename tokens rarely, rename them intentionally, and always treat them as major version events.

A primitive token value change that shifts the visual output across the system, say, adjusting by a meaningful amount, is a breaking change even though nothing in the API changed, because it will fail design QA for products that have approved screenshots or pixel level tests.

What does not count as a breaking change:

Adding a new optional prop with a sensible default. Adding a new token. Adding a new component. Fixing an accessibility bug that changes behavior in a small targeted way (though this should still be called out prominently in the changelog). Internal implementation changes that do not affect the public API.

Changelogs that actually communicate:

A changelog entry that says "version 4.0.0, various fixes and improvements" tells consumers nothing useful. A changelog entry that says what changed, why it changed, what the impact is, and exactly what a consumer needs to do is a first class deliverable of every release. For major releases with breaking changes, the changelog entry should link directly to the migration guide. For minor releases, it should call out each new component or token by name with a link to documentation. For patch releases, it should describe what was fixed and what was not intentionally changed (to help consumers distinguish expected from unexpected behavior changes).

Migration guides and codemods.

Every breaking change ships with a migration guide. The migration guide is not optional documentation added later, it is a release requirement. If the migration guide is not ready, the breaking change does not ship.

A good migration guide describes: what the breaking change is and why it was made; what the consumer needs to do (specifically, not vaguely); what the before and after look like in code; whether a codemod is available; and what to do if the automated codemod handles only part of the migration.

Codemods are the difference between a breaking change that teams dread and one they treat as routine. A codemod is an automated code transformation, a script that traverses a consumer's codebase and makes the mechanical parts of the migration for them. Renaming a prop? The codemod finds every usage and renames it. Renaming a token in CSS variables? The codemod finds every CSS file using the old name and updates it. A jscodeshift style codemod for a prop value rename looks like this:

It finds every usage and rewrites it in place, the mechanical rename, done once, run across every consumer's codebase instead of by hand.

Codemods do not handle everything. They handle the mechanical parts, the renames, the restructurings, the additions of required fields with inferrable defaults. They do not handle cases where human judgment is required: where a component's meaning changed in a way that might require the consumer to choose a different component entirely, or where a visual change requires design review.

Even a partial codemod is enormously valuable. If a migration from v3 to v4 involves forty changes and a codemod handles thirty five of them automatically, you have reduced a week long migration to a day of review. This is what makes the difference between consumers who stay current and consumers who freeze on a major version for eighteen months.

Token versioning pain: a special case.

Token versioning deserves its own treatment because it is the place where design systems teams most often underestimate the blast radius of changes.

When you rename a semantic token, you are changing an identifier that may be referenced in:
CSS files across multiple products on multiple platforms
Figma variables bound to components in every design file
iOS token outputs consumed by Swift code
Android token outputs consumed by Kotlin code
Documentation that refers to the token by name
Test snapshots that compare rendered output

A single token rename touches all of these simultaneously. Unlike a component API change, which manifests only in JSX or template code, a token rename is a cross layer, cross platform, cross tool breaking change.

This is why you should rename tokens rarely, rename them in major versions, and invest in tooling that detects broken token references across every consumption layer. Deprecation before removal applies here exactly as with components: mark the old name as deprecated (in token metadata, in docs, in IDE autocomplete), keep the old name pointing at the same value for one major version, then remove it in the next. Two coexisting names for one value is a small cost; a token rename that breaks three platforms without warning is a large one.

Distribution: how the system reaches consumers.

The packaging and distribution strategy determines how easily consumers can upgrade, how much they get at once, and what the upgrade ergonomics feel like in practice.

Single package is the simplest model. Everything, all tokens, all components, ships as one npm package (or platform equivalent). Consumers install one thing, upgrade one thing, and have access to everything. This is easy to maintain, easy to version, and easy to document. The downside is bundle size: consumers who use only a subset of components still pull in the full package unless tree shaking is carefully set up.

Per component packages publish each component as a separate versioned package. Consumers install only what they need. The downside is upgrade ergonomics: upgrading the system now means upgrading potentially dozens of separate packages, some of which may have independent version histories. Coordinating breaking changes across packages becomes a project management problem. This model is rarely worth the complexity at the scale of most design systems.

Monorepo with per component packages (the middle path) uses a monorepo internally so the team can develop components together, test them against each other, and coordinate breaking changes, but publishes per component packages so consumers can install selectively. Tools that manage monorepos make this tractable, but it still requires versioning discipline across every package.

Internal registry means the system is published to a private npm registry (or equivalent) rather than public npm. This is common for enterprise orgs. It does not change the structural choices above but does add operational overhead for registry maintenance and authentication.

The right choice depends on the org. For most design systems teams, a single versioned package is the right starting point. It is simple to maintain, simple to version, and simple to reason about. Move to per component or monorepo with packages only when bundle size is a documented, measured problem and the team has the capacity to manage the increased versioning complexity.

The spectrum from no governance to full federated.

Like most things in this guide, governance is not binary. There is a spectrum:

At one end: no governance. No process, no inclusion bar, no versioning, no changelogs. Every change is ad hoc. Breaking changes ship without warning. This is where most design systems start, and it works for the first few months, until consumers start getting burned.

A step up: lightweight RFC + semver. You write an RFC document for any significant change. You adopt semantic versioning and publish a changelog. You have an informal inclusion bar ("does more than one team need this?"). This is achievable in a week and dramatically improves trust with consumers.

Further: formal contribution process + deprecation policy. You write the contribution process down. You define the inclusion bar explicitly. You add a deprecation stage before removal. You define who reviews what. Consumers know what to expect and can contribute.

Full: federated model with codemods, an internal registry, automated drift detection, and a governance charter. Breaking changes ship with codemods. Token renames trigger automated cross platform detection. A governance charter defines the roles, the escalation path, the review SLA. Contribution throughput scales with the org. This is where large orgs with mature systems operate.

You do not need to start at the top. But you need to know where on the spectrum you are and where you are heading.

The workflow (copy this).

Follow these steps to produce the lesson artifact.

Step 1: Audit the current state.
Write down, honestly: How are changes to the system currently proposed? Who reviews them? Who can merge? How are releases versioned? What happens when something is deprecated? Map what actually happens today, not what you wish happened.

Step 2: Define the inclusion bar.
Write three to five criteria a component must meet to be included in the system rather than staying product local. Be specific. "Used by multiple teams" is fine; "used by at least three distinct product teams with documented use cases" is better. This document will be cited constantly, so precision reduces disputes.

Step 3: Choose a governance model.
Based on the org questions above, team count, contribution culture, core team capacity, choose centralized, federated, or hybrid. Write one paragraph explaining why this model fits the org right now, and what signal would trigger a re evaluation.

Step 4: Define the contribution flow.
Map the stages: proposal becomes design review becomes implementation becomes system review becomes merge becomes release. For each stage: who initiates it, who reviews it, what the pass criteria are, and what happens if it is rejected. Keep it short enough to fit on one page.

Step 5: Define the deprecation path.
Write the four stages (announce, grace period, removal, archive) with specifics: how long the grace period is, how deprecation is communicated in code and docs, and what triggers the removal window.

Step 6: Set the versioning policy.
Define: what counts as a breaking change in your specific system (list the cases). What counts as a minor change. What counts as a patch. When breaking changes ship (cadence or trigger). What a release requires before it ships (changelog, migration guide, codemod if breaking).

Step 7: Choose a distribution strategy.
Decide: single package, per component, or monorepo with packages. Document the rationale. Define the package name(s), the registry (public npm or internal), and the process for cutting a release.

Step 8: Write and publish the governance doc.
Combine steps 2, 5 into a single document. Publish it where contributors will find it, in the system's documentation site, in the repo's contribution guide, or both. Make it a living document with a version and a last updated date.

Produce the artifact.

Pitfalls.

Pitfall 1: No inclusion bar, so everything gets absorbed.
The tell: the system has hundreds of components, many of which are only used on one surface, APIs are inconsistent, and the team spends more time on maintenance than on improvements.
Fix: write the inclusion bar now, even retroactively. Audit existing components against it. Formally move the product specific ones to product local status, not removed, just reclassified, so the core shrinks to what the team can actually maintain.

Pitfall 2: Centralized model in a federated org.
The tell: the proposal queue has a multi week backlog. Product teams have started building their own component libraries. The system team is always context switching between reviews and their own work.
Fix: move to a hybrid model. Define the contribution path clearly enough that product teams can build to system standards without needing constant hand holding. The core team's primary job becomes standards, review, and release, not implementation.

Pitfall 3: Breaking changes with no migration path.
The tell: a major version ships and within a week the Slack channel is full of engineers asking how to upgrade. The migration guide is a stub. No codemod exists. Teams defer the upgrade indefinitely.
Fix: enforce the release requirement: no breaking change ships without a complete migration guide. Budget the time to write it and, for frequently used components, to write the codemod. A breaking change with a good migration path is a routine upgrade. A breaking change without one is a project.

Pitfall 4: Token renames shipped as minor versions.
The tell: a minor release ships, consumers update, and now CSS is broken wherever the old token name was used. Figma components lose their bound variables.
Fix: treat any token rename as a breaking change, unconditionally. Keep the old name as a deprecated alias for one major version. Document the rename in the breaking change list. Add the old name becomes new name mapping to the migration guide and, ideally, to a codemod that can do find and replace across CSS, JavaScript, and Figma variable bindings.

Pitfall 5: Per component packaging that makes upgrades painful.
The tell: upgrading the system means running a 40 package update across a monorepo, some packages have drifted to different minor versions, and no one is sure which combination is compatible.
Fix: either consolidate into a single package (simpler, more honest about the system being a coordinated whole) or invest seriously in workspace tooling that keeps per component packages synchronized. The default should be a single package; move to per component only when bundle size is a measured problem and the team can absorb the versioning overhead.

Pitfall 6: No deprecation path, so dead components linger indefinitely.
The tell: the documentation site has a "legacy" section with components that have been "use the new version" notices for three years. The old components still get filed as bugs. New engineers don't know which version is current.
Fix: run the deprecation process to completion. Mark them deprecated with a date. Set a removal target. Communicate it. Remove them. Dead components in a live system are technical debt that grows, they consume maintenance time, confuse consumers, and make the system harder to trust.

Terms used.
Governance, The operating model defining who can change the system, how, and to what standard (centralized, federated, or hybrid).
Centralized governance, A dedicated team owns and changes the system; all changes pass through them.
Federated governance, Product teams contribute to the system under shared standards; the core team sets standards and reviews rather than building everything.
Contribution process, The defined flow and review roles by which additions and changes enter the system.
Inclusion bar, The standard a request must clear to become a system component rather than staying product local.
Deprecation, The path by which a component or token is marked obsolete, migrated off, and removed; consists of announce, grace period, removal, and archive stages.
Semantic versioning (semver), The major.minor.patch scheme communicating the impact of a release, where breaking changes bump major, new features bump minor, and bug fixes bump patch.
Changelog, The record of what changed in each release so consumers can decide whether and how to upgrade; a first class release deliverable, not an afterthought.
Migration guide, Instructions, ideally paired with codemods, for moving consumers across a breaking change; required before a breaking change ships.
Codemod, An automated code transformation that migrates consumers across a breaking change, handling the mechanical parts so engineers can focus on the judgment calls.
Breaking change, A change that requires consumers to update their code; in a design system it ripples through every product simultaneously, making it uniquely high stakes.
Distribution strategy, How the system is packaged and delivered (single package vs per component, monorepo, internal registry), chosen for upgrade ergonomics.
Design token, A named design decision stored as platform agnostic data instead of a hardcoded value, so one source feeds every platform.
Semantic token (alias token), A token named for its role (color background danger) that points at a primitive; renaming one is a breaking change downstream.
Drift, The slow divergence between design intent and shipped code, or between teams solving the same problem differently; the core failure a design system exists to prevent.
Bypass, When teams route around the system rather than consume it; a diagnostic signal of governance friction, gaps in coverage, or lost trust.
Adoption, The degree to which teams and surfaces consume the system instead of reinventing it; the metric that signals a system's real health.

Going deeper.

Read:
The contribution models described in major open design systems' documentation (Material Design, Atlassian Design System, Primer) are qualitatively instructive, look at how they describe their RFC processes and inclusion criteria, not their component APIs.
RFC processes in large open source projects (the Rust RFC process, the TC39 proposal stages) are the same governance pattern applied to programming languages; the vocabulary transfers directly.

Practice:
Draft your current system's inclusion bar from memory, then test it against the last five component requests you received. How many would have been redirected to product local? Does the bar feel right, or does it need calibration?
Pick one deprecated component or token in your system and trace the full deprecation path: is there a migration guide? A codemod? A removal date? If any stage is missing, write it now.
Review the last three releases of your system. Were any breaking changes shipped as minor versions? Were all migration guides complete before the release? The gap between the answer you wish were true and the answer that is actually true is your governance debt.

Bridge to Rung 10: Governance keeps the system alive day to day. But governance alone does not answer the harder questions that eventually confront every mature system: Is the system funded correctly? Is it building the right things? Is it delivering measurable value that leadership can point to? Should this layer be built internally, adopted from an open source foundation, or replaced entirely? Rung 10 shifts from operations to strategy, running the system as a product with a roadmap, a value story, a build vs buy posture for each layer, and a set of metrics that let you make the case for continued investment (or make the honest case for a sunset).


Part 14. Running As A Product.

Running the System as a Product: Strategy, Build vs Buy, and Measuring Value.
A design system that cannot tell its value story will lose its funding: mastery means running the system as a long lived internal product, with a roadmap, a budget you must re earn, and a narrative that leadership believes.

Tier: Master Lesson handle: A design system product strategy: a layered build vs buy decision with TCO reasoning, a sequenced investment roadmap, the adoption and value metrics you would report to leadership, and a written trigger for when to sunset or re platform.

Intuition.

Imagine a city that decided, decades ago, to build its own water utility instead of connecting to the regional grid. The city engineers laid pipe, built treatment plants, hired operators, and trained crews. For years nobody asked whether the investment was worth it, the taps worked. Then a new mayor arrived. She asked a simple question: "What does this cost us per year, and what would we pay if we just bought water from the county?" Nobody had a good answer. The infrastructure was embedded. The staff was committed. The pipes were in the walls. And the city had never built a habit of measuring what the utility delivered, because everyone assumed the alternative, no running water, was too awful to contemplate.

A design system is that utility. It is infrastructure. It has customers (your product teams), a budget it must continually re earn, and embedded pipe that is expensive to rip out once teams build on it. Like any utility, it can be taken for granted when it is working and blamed loudly when it is not. Its operators, the system team, can become invisible to leadership until something breaks or the bill comes due. And like a utility that stopped modernizing its treatment plant, a system that was built for the company's last architectural moment will increasingly fail to serve the company's current one.

The master rung is not about a new technical skill. Every prior rung gave you a technical skill: tokens, theming, components, docs, Figma parity, accessibility, governance, versioning. This rung is about taking all of those dials and running them as a coherent business. You are the utility operator and the utility's advocate. You must know what you built, what it costs, what it saves, what it cannot do, and when the right move is to tear it out and connect to the county grid instead.

What's Actually Happening.

The system as a product, not a project.

Most design systems start as projects. A team has a problem, too much inconsistency, too slow to ship, too many accessibility failures, and they build something to fix it. Projects have a defined endpoint. Products do not. A product has users who depend on it, a roadmap that evolves with their needs, a backlog that is never fully empty, and stakeholders who want to see evidence that the investment is paying off.

The moment you ship a system that other teams build on, you have crossed from project to product, whether you acknowledged it or not. Teams now have a dependency. Their velocity depends partly on yours. Their quality floor depends on your quality floor. Their accessibility posture depends on yours. Treating the system as a finished project, "we shipped v1, let's staff down", is the single fastest way to kill it. The system will drift from the product, teams will route around it, and within a year you will have the same fragmentation problem you started with, plus a legacy library nobody trusts.

Running it as a product means accepting a permanent operating model: users, roadmap, iteration, measurement, stakeholder communication, and a funding argument that you rebuild at least once a year.

Users, roadmap, stakeholders, and funding.

Your users are not the end customers of your company's product. They are the engineers, designers, and product managers who build those products. They have real jobs to do. They will use your system if and only if using it is faster, more correct, and less painful than building their own. That calculus is not fixed, it shifts as the product evolves, as the org restructures, as new frameworks arrive. You must treat them like a product manager treats their users: talk to them regularly, observe where they get stuck, track where they file workarounds, and prioritize against what unblocks them most.

Your roadmap should be sequenced against that user research, against the company's architectural direction, and against your honest assessment of what is locked versus what needs to stay flexible. Rung 9 taught you how to govern contributions. This rung asks you to sequence them. Not everything a user requests should go on the roadmap. Not everything on the roadmap is equally valuable. A good roadmap argument says: here is what we are building next, here is why it matters to product teams, here is what it saves the company, and here is what we are explicitly not building and why.

Your stakeholders are anyone with budget authority or strategic interest in the system: engineering leadership, design leadership, product leadership, and sometimes finance. They are not your daily users. They will not read component documentation. They need a different communication layer: a periodic value report, a clear funding ask, and a narrative they can relay upward without misrepresenting what you do.

Funding for a design system is almost always indirect, headcount allocated to a shared platform team, not a line item someone can cut in a quarter. That indirectness makes it fragile. When the company runs a headcount reduction, shared platform teams get scrutinized hard because their output is not a shipped feature. If you have never built the habit of measuring and communicating value, you are a sitting target.

Composing the prior rungs into one coherent strategy.

Every decision from rungs 1 through 9 has a dial position. The question at the master level is: do your dial positions form a coherent whole, and does the sequence in which you locked them make sense?

Some dials should be locked early and held firmly: your token architecture (rung 2, 3), your semantic aliasing strategy (rung 3), your theming model (rung 4), and your accessibility defaults (rung 8). These are foundations. Once product teams build on them, changing them is a migration that ripples across every surface. Getting them right early is dramatically cheaper than retrofitting.

Other dials should stay flexible longer: the exact component scope (rung 5), the documentation tooling (rung 6), the Figma sync mechanism (rung 7). These are high churn surfaces. The design tool will evolve. The component library needs will shift as new product areas open. Locking these prematurely either means painful migration later or, worse, means the system can't follow the product where it goes.

A coherent strategy states, explicitly, which decisions are locked and which remain open, and why. It communicates to stakeholders that the system is not a black box of indefinite cost but a layered investment with defensible sequencing.

Build vs buy per layer, not once.

The build vs buy question is not a single decision made at the beginning of the system's life. It is a per layer, periodic decision that should be revisited when the layer's constraints change. At the master level, you need to hold three honest models in your head simultaneously.

Model A: Adopt a mature off the shelf system wholesale. You use an established open source design system, something with wide adoption, extensive documentation, and its own accessibility investment, and you layer your brand on top through theming. The value proposition is time: you skip years of foundational work. The cost is that the system was not built for your product's specific needs, your brand expression is constrained by what the off the shelf system supports, and you take on a dependency on an external roadmap you do not control. If the off the shelf project slows its accessibility coverage, you slow yours. If it makes a breaking architectural change, you absorb it.

Model B: Build on headless primitives. You adopt a behavior and accessibility layer, a library that provides correctly implemented interactive behavior (focus management, ARIA patterns, keyboard handling) with no styling opinion, and you build your own styled components on top. You own the design completely. You benefit from concentrated accessibility expertise you would struggle to replicate. The cost is that you are now responsible for every pixel, every token, every variant. You have more work than Model A and less than Model C.

Model C: Own the full stack. You build tokens, components, behavior, documentation, and tooling from scratch. This gives you the maximum control and the maximum cost. It is justified when your product has genuinely unusual interaction patterns that no off the shelf system handles, when your brand expression is too distinctive for a theming layer to accommodate, when you are at a scale where the talent and investment are available, or when a prior off the shelf choice has accumulated so much drift from your product that re platforming is cheaper than continuing to maintain the gap.

The honest mistake most teams make is choosing Model C by default, not invented here, the assumption that their product is special enough to justify owning everything, without doing the math on what that actually costs. Model C is rarely the right starting point. It is sometimes the right destination after you have outgrown Model B.

TCO reasoning.

Total cost of ownership is the concept that saves you from bad build vs buy arguments. A shallow buy argument says: "this open source library is free." A shallow build argument says: "we'll have full control." TCO forces you to add up all the costs that are easy to forget.

For a layer you buy or adopt, TCO includes: the engineering time to evaluate the library and negotiate the initial adoption decision; the ongoing work of staying current with upstream releases (often significant if the upstream team moves quickly); the effort to extend the library where it does not cover your needs; the risk exposure when it does not cover an accessibility requirement you are liable for; the eventual migration cost if the library's architecture diverges from yours; and the cost of friction, every time your developers hit a wall in the off the shelf system and spend an afternoon understanding whether to hack around it or file an upstream issue, that is a real cost that never appears on a procurement invoice.

For a layer you build, TCO includes: the initial build cost (often underestimated, especially for accessibility, theming, and documentation); the ongoing maintenance tax, the cost of keeping the layer current as browsers evolve, as your own product evolves, as new accessibility requirements emerge; the governance burden, the human cost of reviewing contributions, communicating changes, writing migration guides, and managing deprecations (everything rung 9 taught you, as a line item); the cost of drift, when you own the stack, the risk that your system drifts from the product's real needs is yours to manage, and the compounding cost of that drift is substantial; and the onboarding cost, every new engineer, designer, and product manager who joins the company needs to learn your system, and that cost is real and ongoing.

A good TCO analysis is not a precise spreadsheet. Precise numbers give false confidence. It is an honest qualitative comparison of the two or three viable options across these dimensions, with a clear statement of which assumptions are driving the conclusion.

Measuring value.

Leadership needs evidence. "The system is healthy" is not evidence. "We shipped components" is output, not outcome. You need metrics that connect the system's output to business value, and you need a reporting cadence that keeps those metrics visible.

Adoption is the foundational metric. It measures the degree to which product teams are consuming the system rather than reinventing it. You can measure it at the component level (what percentage of instances of a given UI pattern use the system's component?), at the surface level (what fraction of your product's screens are built primarily on system components?), and at the team level (how many product teams have integrated the system into their workflow?). Adoption is a leading indicator: if it is declining, everything else will eventually decline with it.

Engineering hours saved is the metric leadership most wants to see and the hardest to measure honestly. The standard approach is to estimate the time it takes to build and maintain a UI pattern from scratch versus consuming it from the system, multiply by the number of instances across the product, and derive a rough figure. The numbers will be imprecise. State the assumptions explicitly. A directionally honest number stated with clear assumptions is more credible than false precision.

Consistency is measurable but indirect. One approach is to track the number of visual or behavioral discrepancies caught in design review or QA that were caused by teams not using the system. Another is to track the ratio of "system components used" to "custom one off implementations" in code review over time. Consistency directly affects user trust, brand coherence, and the speed of future design changes.

Accessibility coverage is increasingly a compliance and legal question, not just a quality question. Track what percentage of your interactive components have passed accessibility audit. Track whether new surfaces are being built on system components (which carry a11y by default) or on custom code (which may not). This metric often resonates with legal and risk teams in ways that pure engineering metrics do not.

Time to ship a new surface is a lagging but powerful indicator. When a new product team starts a project, how long does it take them to get to their first usable UI? Teams building on a mature design system can move dramatically faster in the early phases than teams assembling their own primitives. Tracking this over time and comparing system using teams to teams who rolled their own makes the value story concrete.

Diagnosing bypass.

When teams route around the system, the natural response is frustration: they are fragmenting the product, incurring technical debt, making your metrics look bad. But bypass is not a discipline problem. It is a diagnostic signal.

Teams bypass the system for three reasons, and each has a different fix. The first is friction: consuming the system is harder than it should be. Installation is complex. Documentation is incomplete. The API requires reading source code to understand. The fix is investment in the developer experience of the system itself, the system's own onboarding, documentation, and API ergonomics.

The second is gaps: the system does not cover what they need. They have a legitimate requirement that is not in the library, and building on top of what the system provides does not get them there easily. The fix is roadmap prioritization: if this gap is real and recurring, it belongs on the roadmap. If it is genuinely one off, the fix is better guidance on when to go off system and how to do it in a way that does not fragment the token layer.

The third is trust: the system has failed them before, shipped a breaking change without warning, had an accessibility regression that burned them in a release, been so slow to respond to issues that they gave up waiting. Trust is the hardest to rebuild and the most important. The governance model from rung 9 is what prevents trust from eroding: clear versioning, reliable changelogs, a contribution process that feels fair, and a team that communicates proactively when things go wrong.

If you see bypass increasing, investigate which of these three causes is driving it before responding. Blaming teams for bypassing a system that has friction, gaps, or trust problems is the surest way to accelerate the bypass.

Knowing when to sunset, re platform, or merge.

A design system is not permanent. Its constraints were set in response to the product's situation at a specific moment. If the product's situation changes enough, new platform, major brand pivot, acquisition, architectural re platform, org restructure, the system's foundational assumptions may no longer hold. Continuing to maintain and evolve a system whose constraints no longer match the product is expensive, demoralizing, and ultimately futile.

You need written triggers: explicit conditions that, if met, mandate a formal re evaluation of whether to continue, re platform, merge, or sunset. Without written triggers, the decision to sunset or re platform is always uncomfortable and always delayed. The system has inertia. Teams depend on it. The maintainers have sunk years into it. The incentive to continue is always present; the incentive to stop requires a forcing function.

Useful triggers include: adoption falls below a threshold and has not recovered after a defined remediation window; the product undergoes a platform migration (web to native, or the reverse) that the system was not designed to support; a critical layer (accessibility coverage, token architecture, theming model) has diverged so far from the product's needs that a migration would be smaller than the ongoing maintenance tax of bridging the gap; or a consolidation event such as an acquisition brings a more mature system into the org that the existing system cannot match without a rebuild.

A sunset is not a failure. A system that served the company for five years, then was deliberately re platformed as the product moved to a new architectural moment, is a success. What is not a success is a system that is neither invested in nor retired, kept on life support, neither serving the product well nor being replaced, accumulating drift and frustration.

Organizational cost over the lifetime.

This is the number that almost no system proposal includes honestly. A design system requires permanent human investment. The minimum viable operating model for a system in active use is: at minimum one full time maintainer who treats the system as their primary job; design involvement that is not purely opportunistic; a contribution review process that does not create a bottleneck; and a documentation discipline that means new additions do not ship undocumented.

As the system grows in scope, more components, more platforms, more themes, more contributing teams, the human cost grows with it. The governance model from rung 9 is partly an answer to this scaling problem (federated models distribute the cost), but it does not eliminate it. Every federated contribution still requires review. Every breaking change still requires a migration guide and a communication plan. Every new team onboarding still costs someone time.

When building the funding argument, include this cost explicitly. Leadership that approves a design system investment without understanding the ongoing operating cost will eventually be surprised by it, and surprise creates political risk. A leadership team that approved the investment understanding the full lifetime cost is your ally when headcount pressure arrives.

The Workflow (Copy This).
Audit the current layer stack. For each layer (tokens, theming, components, documentation, tooling), document what you currently have, when it was built, under what assumptions, and whether those assumptions still hold. Note where you are on the build vs buy spectrum per layer and whether that position was deliberate or inherited.
Run a per layer build vs buy evaluation. For each layer, write a short TCO comparison of your current approach versus the realistic alternative (e.g., "continue owning our token pipeline vs. adopting a token management tool"). Include governance burden, maintenance tax, accessibility coverage, and drift risk. State the assumptions driving the recommendation. Land on a recommendation per layer.
Sequence the investment roadmap. Identify which layers need to be locked now (foundations: tokens, theming, a11y) and which should stay open. Build a roadmap with three horizons: what ships in the next quarter to unblock the most bypassed product teams; what ships in the next two to three quarters to lock the foundations; and what is deferred with an explicit re evaluation date.
Define your value metrics and baseline them. Choose four to six metrics from the set above (adoption by team, adoption by surface, engineering hours saved estimate, consistency delta, a11y coverage, time to ship comparison). Establish your current baseline for each. Commit to a reporting cadence.
Write the bypass diagnostic. List every known bypass or workaround in the product. For each, categorize it as friction, gap, or trust. Prioritize the friction and trust fixes immediately, these have the highest leverage. Prioritize the gap fixes against the roadmap.
Write the sunset/re platform triggers. Document two to four specific, observable conditions that would mandate a formal re evaluation. Share these with leadership so the criteria are agreed in advance.
Prepare the leadership pitch. One page (or one slide deck): what the system is, what it costs to run, what it saves, what the roadmap is, and what you need from leadership. The pitch should include the metrics baseline, the TCO summary, and the sunset triggers. Deliver it on a regular cadence, at minimum annually, ideally quarterly.

Produce the Artifact.

Pitfalls.

Pitfall 1: Not invented here building when buying is right
The tell: the team defaults to Model C (full stack) without running a genuine TCO analysis, citing "control" and "our product is unique" as justification. The system takes years to reach parity with available headless or off the shelf options, consuming maintainer time that could have gone to features only the internal team can build.
Fix: require a written TCO comparison before any layer is committed to a full build. State the assumptions. If "control" is the answer, be specific about what you need to control that the alternative does not provide.

Pitfall 2: No value metrics, so funding is fragile
The tell: the system team reports output ("shipped N components this quarter") but has no outcome metrics. Leadership cannot connect the investment to business value. When a headcount reduction arrives, the team cannot make a specific case for why their headcount is worth preserving.
Fix: baseline the value metrics early, before you need them for a funding argument. A baseline you established a year ago is far more credible than one you assembled in response to a budget threat.

Pitfall 3: Treating it as a finished project
The tell: after a significant v1 or v2 release, the team is staffed down, the backlog is deprioritized, and the roadmap stalls. Product teams continue to evolve. The system does not. Bypass increases. Within a year, teams are building on top of a system that doesn't cover their needs, carrying both the maintenance cost of custom code and the overhead of an underpowered shared library.
Fix: staff for the operating model, not the build phase. A system in active use requires permanent investment. Communicate this at the outset.

Pitfall 4: Ignoring bypass signals
The tell: the team notices teams routing around the system and responds with internal frustration or policy pressure ("teams must use the system"). The underlying cause, friction, gap, or trust, is not diagnosed or addressed. Resentment builds. Bypass accelerates.
Fix: treat every bypass as a product signal. Run the diagnostic. Is it friction, gap, or trust? Each has a different fix. Address it on the roadmap. Report the trend in the value metrics.

Pitfall 5: Foundations left flexible and churning
The tell: the token naming scheme, theming model, or component API is iterated on repeatedly in ways that are visible to consumers. Each iteration requires migrations. Teams lose confidence in the system's stability and begin to avoid updating dependencies to avoid churn.
Fix: lock foundations early and hold them. The three tier token architecture, the semantic aliasing strategy, and the theming model are not surfaces to experiment on in public. Spend the time to get them right before broadly shipping, then treat breaking changes to those layers as high cost, high ceremony events.

Pitfall 6: Never revisiting build vs buy as the org changes
The tell: a build vs buy decision made when the company had twenty engineers is still in force when the company has two hundred. Or a decision made for a web product is unchanged after the company ships native apps. The system is carrying a layer it no longer has the capacity to maintain well, or is missing a layer it now needs.
Fix: the sunset/re platform triggers in the product strategy are partly for this. Schedule a formal build vs buy re evaluation for each layer at least once a year, and always after a major org or product shift.

Pitfall 7: No sunset plan for a system the product outgrew
The tell: the system is obviously inadequate, coverage is low, bypass is high, maintainers are demoralized, but no one is willing to make the call to re platform or sunset because the history of investment makes it feel like a failure. The system limps along, consuming maintenance energy without serving the product, while the re platform remains a someday conversation.
Fix: the written sunset triggers remove the ambiguity. If the conditions are met, the re evaluation is mandatory. Frame the sunset as a managed lifecycle event, not a failure. A system that served the company through one architectural era and was deliberately replaced for the next one did exactly what it was supposed to do.

Terms Used.
Design system, the contract binding tokens, components, documentation, and governance into one coherent source of truth for UI, spanning design and engineering.
Drift, the slow divergence between design intent and shipped code, or between two teams solving the same problem differently; the core failure a design system exists to prevent.
Design token, a named design decision stored as platform agnostic data instead of a hardcoded value, so one source feeds every platform.
Three tier token architecture, the structure primitive becomes semantic becomes component that separates raw values, role based meaning, and component scoped overrides.
Theme, a brand or product skin implemented as a set of semantic alias bindings, leaving primitives and components untouched.
Mode, a variant within a theme such as light, dark, high contrast, or density (comfortable/compact).
Headless (unstyled) primitive, a component that supplies correct behavior and accessibility with no styling, wrapped by a thin styled layer.
Governance, the operating model defining who can change the system, how, and to what standard (centralized, federated, or hybrid).
Accessibility (a11y), the property of being usable by people with disabilities; baked into system components so every consumer inherits it.
Accessibility gate, an automated or manual a11y check in the test/review pipeline that blocks releases with regressions.
Adoption, the degree to which teams and surfaces consume the system instead of reinventing it; the metric that signals a system's real health.
Build vs buy, the per layer decision to adopt an off the shelf system, build on headless primitives, or own the full stack.
Total cost of ownership (TCO), the full lifetime cost of a system layer including governance, maintenance, accessibility, and drift, weighed in build vs buy.
Value story, the evidence backed narrative (adoption, engineering hours saved, consistency, a11y coverage) that justifies the system's funding to leadership.
Bypass, when teams route around the system rather than consume it; a diagnostic signal of friction, gaps, or lost trust.
Sunset, deliberately retiring, re platforming, or merging a system whose constraints have changed enough that maintaining it no longer pays off.
Semantic versioning (semver), the major.minor.patch scheme communicating the impact of a release, where breaking changes bump major.
Migration guide, instructions, ideally with codemods, for moving consumers across a breaking change.
Breaking change, a change that requires consumers to update their code; in a system it ripples through every product at once.
Deprecation, the path by which a component or token is marked obsolete, migrated off, and removed.
Distribution strategy, how the system is packaged and delivered (single package vs per component, monorepo, internal registry) chosen for upgrade ergonomics.

Going Deeper.

This is the capstone rung. There is no rung 11. The work from here is practice, not study.

Synthesize the ladder. Go back through rungs 1, 9 and write one sentence per rung describing the decision you made (or would make) for your actual system. Where are the inconsistencies? Where did you lock something you should have left flexible, or leave flexible something you should have locked? The product strategy artifact in this lesson is the place where those sentences become a coherent whole.

Read: Look for writing from design system practitioners who operate mature systems at scale, people who write candidly about what did not work, what they would do differently, and how the organizational dynamics of a shared platform differ from the dynamics of a product feature team. The most useful writing is usually in long form blog posts, conference talks with transcripts, or in the documentation of open source systems that have gone through multiple major versions and documented why.

Practice: Run the bypass diagnostic on a real system, yours, or one you can observe. For each bypass you find, trace it to friction, gap, or trust. Write the one page funding argument for a system you know. Force yourself to baseline the value metrics before you need them.

The capstone artifact is the product strategy doc. If you can produce a complete, honest version of the template in this lesson, with real TCO reasoning, real metrics baselines, real bypass diagnoses, and specific written sunset triggers, you have internalized the whole ladder. Everything from the primitive token palette in rung 2 to the governance model in rung 9 feeds into that document. The system is not a collection of components. It is a long lived organizational commitment, and mastery is knowing how to keep that commitment worth making.


Part 15. Debug.

Design Systems: Debugging at Staff Level.
When a design system breaks, the bug is rarely in the component you're staring at, it's in a token binding, a theme seam, a Figma and code divergence, or a version consumers pinned to three releases ago. This is the playbook for finding it fast and stabilizing it without breaking fifty products.

Debugging a design system is unlike debugging an application, because your blast radius is every product that consumes you. A logic bug in a product hurts one screen; a bad semantic token rebind or a broken focus trap in a shared component hurts every screen in every product, simultaneously, and the reports arrive from teams who have no idea they share a dependency. That fan out changes everything about how you triage: you optimize for containment and attribution before elegance, and you assume the fault lives in a seam between layers until proven otherwise.

How this layer fails, a taxonomy.

The characteristic failure modes of a design system, roughly from foundation upward:
Token resolution failures. A component renders the wrong color/spacing not because its CSS is wrong but because a semantic alias resolves to the wrong primitive, a rebind that was correct in light mode and wrong in dark, or an alias that quietly points at a raw value it should never have touched (a Rung 3 tier violation that escaped). The component is innocent; the graph is lying.
Theme/mode seam failures. The component looks right in the default theme and wrong in exactly one theme no mode cell. Almost always this means the component reached past its semantic tokens to a hardcoded value or a local media query, so it renders correctly only where that value happens to match (concepts.md, Rung 4).
Flash of wrong theme. On first paint, sharpest under server side rendering, the page renders in the wrong theme for a beat before the correct bindings apply. A timing bug in mode detection/persistence, not a styling bug.
Interaction state gaps. Hover works; doesn't, or disabled + loading together produce a nonsensical state nobody modeled (Rung 5). These hide because the happy path variant is the one everyone looks at.
Accessibility regressions. A focus trap in a modal breaks, a menu loses keyboard navigation, a contrast pairing slips under threshold. Invisible to the eye and to pixel diffing, replicated across every consumer (Rung 8).
Figma and code drift. Design and code disagree about a value, a variant, or whether a component even exists on both sides (Rung 7). Not a runtime failure, a truth failure that surfaces as "the button is wrong" from someone reading Figma.
Version/distribution failures. A consumer reports a bug that no longer exists on main because they're pinned three versions back; or a "patch" release actually broke them because a semantic token was renamed and mislabeled (Rung 9); or two components resolve to two different versions of the system in one app.
Composition only failures. The component is correct in isolation and wrong only inside a real product's cascade, an ancestor's CSS, a z index war, a real content length the workbench never showed.

The triage sequence, the first fifteen minutes.

Order matters, and it's driven by one question: how many consumers does this touch, and where in the stack did it enter? You work from widest blast radius and lowest layer upward, because a token layer fault masquerades as a hundred component bugs and you don't want to debug the same root cause a hundred times.
Establish the blast radius and the version. First, before any code: how many products/surfaces are affected, and which version(s) of the system do they run? One product = probably integration or composition. Many products at once = almost certainly a foundation layer fault (token, theme, or a shared primitive). And if the reporters are on different versions, half your "bug" may be that they're pinned to old releases, you're chasing a ghost that's already fixed. This single question routes the entire investigation and often ends it.
Reproduce in the workbench. Second, strip the bug out of the product and into Storybook. If it reproduces in isolation, it's a system bug and you own it. If it doesn't, it's a composition/integration bug and the root cause is in how the product uses the component, not in the component, a distinction worth an hour of blind flailing. This is a binary router: system vs. not system.
Walk the token chain on the live element. Third, if it's a visual/system bug, inspect the failing element in DevTools and walk the custom property chain: final value from component token from semantic alias from primitive. The bad value entered at exactly one of those links, and reading the chain tells you which, which in turn tells you whether you're fixing a component (top), a binding (middle), or a foundation value (bottom, widest blast radius).

Why this order: each step is cheaper than the next and eliminates the largest amount of search space. The version/blast radius question is free and can close the case outright. Workbench reproduction is a five minute binary that halves the problem. Only then do you spend real time walking the chain, on a bug you've already confirmed is yours and already located to a layer.

Localizing the fault, cutting the search space in half.

Design system bugs are unusually amenable to bisection because the architecture is layered by construction. Use that:
Bisect by layer, not by line. The three tier token architecture is a ready made bisection tree. Is the primitive value correct? (Yes becomes not the foundation.) Does the semantic alias point where it should? (Yes becomes not the binding.) Then it's the component or its consumption. Three checks, and you've isolated the tier, far faster than reading component code hoping to spot it.
Bisect by theme cell. When a bug appears in some theme no mode combinations and not others, the pattern of which cells fail is the diagnosis. Fails in dark only becomes a component hardcoded a light value. Fails in high contrast only becomes a pairing that only meets contrast in the default palette. Fails in one brand only becomes that brand's alias binding is wrong. The failing cells triangulate the fault.
Bisect by version. If it broke between releases, the token transformer's resolved graph diff and the changelog between those versions is a pre computed bisection, you're not ing blind, you're reading a list of what rebound and what renamed. Cross reference the symptom against that list.
Bisect by isolation boundary. Workbench vs product is a bisection: it cuts the world into "the component alone" and "everything the product wraps around it." A bug on one side of that boundary is provably not on the other.
Bisect the a11y surface. For a broken interaction, walk the states in order, keyboard reachability, focus visibility, focus order, then ARIA/announcement. The first one that fails is usually the root; the ones after it are often just downstream symptoms of the same break.

The hard bugs, the classic nightmares and how you corner each.
The flash of wrong theme heisenbug. It appears on first paint, under SSR, on a cold load, and vanishes the instant you open DevTools or reload, because now the theme is cached. You corner it by refusing to debug it interactively: reproduce with a forced cold load and throttling, and reason about the render timeline, when does the server emit markup, when does mode detection run, when do the bindings apply, and what renders in the gap? The bug lives in that gap. Interactive poking will only hide it, because your act of observing warms the cache.
The dark mode only regression. A component looks flawless in every review (everyone reviews in light mode) and is broken for the fraction of users on dark. Classic hardcoded value leak past the semantic layer. You corner it by never trusting a single theme look: render the story across the full theme no mode matrix on one screen, and the wrong cell announces itself. This is why the matrix snapshot from tools.md is set up before you need it, the nightmare version of this bug is the one that shipped because nobody looked at the other cells.
The invisible accessibility regression. A focus trap breaks or a menu loses arrow key navigation. No pixel changes, no error, no automated visual diff catches it, and it's now replicated across every consuming product. You corner it only by testing the behavior, keyboard only navigation and a screen reader, because the failure is defined by an interaction that never happens, and no amount of looking at a static render reveals a thing that isn't there.
The phantom bug fixed three versions ago. A team reports a bug you know you fixed. The bug is real, on their pinned version. You corner it by making the version question step one of triage (above), so you never spend an afternoon re fixing a fixed bug. The real work here isn't the code; it's understanding why they're pinned (a past breaking change that burned them?), which is a governance/versioning signal, not a bug (Rung 9).
The token rename ripple. Someone renamed a semantic token; downstream, unrelated looking things break in several products at once, and the symptoms don't obviously point at a rename. You corner it with the resolved graph diff: a rename shows up as a token that disappeared on one side, and every broken consumer traces back to it. Without the diff you'd be chasing five unrelated looking symptoms; with it you see one cause. This is precisely why renaming a semantic token is a breaking change even though "it's just a rename" (Rung 9).
The composition only ghost. Correct in the workbench, wrong in the product, an ancestor's inherited CSS, a z index collision with the app's chrome, an overflow the workbench's clean tree never exercised. You corner it by reproducing the composition, not the component: pull the real ancestor context into a story, or debug in the product with the token chain open, looking specifically for values injected from outside the component's own styles.

False trails, symptoms that reliably point at the wrong cause.
"The component's CSS is wrong." Usually it isn't. When a system component renders the wrong value, the overwhelmingly likely cause is a token/binding fault upstream, not the component's own styles. Editing the component to hardcode a fix creates the exact leak past semantics bug that causes the next dark mode regression. Walk the chain before you touch the component.
"It's a bug in the component", when it's the consumer's integration. A bug that only appears in one product, wrapped in that product's cascade, is an integration/composition issue wearing a component bug costume. Patching the shared component to accommodate one product's mess is how a clean system rots. Reproduce in isolation first; if it won't reproduce, the fault is in the wrapping.
"Design changed it, so code is wrong" (or vice versa). In a drift situation, the loud side isn't automatically the correct side. The question isn't "who looks right" but "which direction is authoritative" (Rung 7), and the fix is to reconcile toward the source of truth, not to make code chase whatever Figma currently shows or vice versa. Treating the reporter's side as ground truth propagates the drift instead of closing it.
"The a11y engine is green, so it's accessible." A passing automated check means "no machine detectable violations," which is a minority of what matters. Focus order, meaningful announcements, and logical keyboard interaction all pass the engine and fail the user. Green is a floor, never a certificate, the false confidence it creates is itself a trail toward shipping broken behavior.
"It's flaky / intermittent." For flash of wrong theme and cold load bugs, "intermittent" usually means "deterministic on a cold cache and invisible on a warm one." Labeling it flaky and moving on abandons a perfectly reproducible bug, you just have to reproduce the cold condition instead of the warm one you keep accidentally testing.

When to stop debugging, mitigate first, preserve evidence.

Because your blast radius is every consumer, the staff calculus tilts harder toward stabilize now, root cause later than in ordinary application debugging. The bug is compounding across every product for as long as it's live.

Stop root causing and stabilize when:
The fault is in a published release consumers are actively pulling. Every hour it's live, more products bake in the bad version. Rolling back the release, or shipping a corrected patch, stops the bleeding regardless of whether you yet understand why.
It's a breaking change mislabeled as non breaking (the renamed token, the changed prop). The mitigation, a deprecation shim that restores the old name/behavior for a version, buys every consumer time without requiring you to have fully diagnosed the ripple first.
The blast radius is widening faster than you're narrowing the cause. If reports are arriving faster than your understanding is growing, you're losing; revert to the last known good version and debug from a stable baseline.
It's an accessibility or contrast regression in a shared component. Treat it as a release blocker (Rung 8): mitigate immediately, because the failure is replicated across every consumer and some of those users are locked out right now.

How you preserve evidence while stabilizing, because a rollback that erases the repro is a rollback you'll regret:
Pin the exact broken version and capture a workbench reproduction before reverting. The story that reproduces the bug is your evidence; it survives the rollback and lets you root cause on your own schedule.
Snapshot the resolved token graph and the failing theme cells at the broken commit. The diff between broken and last good is the investigation; save it before you move the baseline out from under it.
Record which consumers, on which versions, reported what. The version distribution is itself a clue (and a governance signal), and it evaporates once everyone upgrades past the incident.
Keep the deprecation shim in place through at least one full version, not just until the fire's out, ripping it immediately re breaks the consumers who hadn't upgraded yet, turning one incident into two.

The judgment that separates staff from senior here: recognizing that in a design system, root cause and mitigation are not in tension over time, mitigate to stop the fan out, preserve the evidence so the rollback costs you nothing diagnostically, then root cause from stable ground. The failure mode is treating them as either/or and letting the bug compound across fifty products while you satisfy your need to understand it first.

See also.
Tools, the instruments this playbook reaches for, and the setup that makes fast triage possible.
Concepts ladder, the layered model whose seams these bugs live in.
Accessibility, the behavior level testing the a11y engine can't replace.
UI Visual Design, the design side vocabulary behind theme, mode, and parity.
Interface Craft, component interaction states and the details that break in composition.


Part 16. Tools.

Design Systems: Tools.
The staff engineer's instrument panel, the concrete tools that turn "we have a design system" into a pipeline you can inspect, diff, and trust, from token source to shipped component to the drift you catch before a consumer does.

A design system is a machine with a lot of moving joints: token source data, a transformation pipeline, a component library, a documentation surface, a Figma library, and a release train. Each joint has an instrument that tells you whether it is healthy. Amateurs learn one tool (usually Storybook) and treat the rest as magic. A staff engineer keeps the whole panel in view, because drift, the enemy this entire discipline exists to fight (see concepts.md, Rung 1), hides in the seams between tools, not inside any one of them.

The toolbox at a glance.

Core tools, deeply.

The token transformer (Style Dictionary and its kin).

What it is. A token transformer reads your structured token source, typically JSON, often in the DTCG (Design Tokens Community Group) shape, and emits platform specific artifacts: CSS custom properties for the web, resources for iOS and Android, whatever else consumes the values. It is the machine that makes "platform agnostic source data" (concepts.md, Rung 2) more than a slogan.

How a staff engineer actually uses it. Not as a one time build step you set up and forget. You treat the transformer as the enforcement point for your three tier architecture (primitive becomes semantic becomes component, Rung 3). The tutorial teaches you to emit CSS variables; the staff move is to make the transformer fail the build when a semantic token points at a raw value instead of aliasing a primitive, or when a primitive is referenced directly by a component tier token. You are using the pipeline to make architectural violations impossible to merge, not just to generate output. You also make the transform output itself a reviewable artifact, the generated CSS goes through diff, so a reviewer sees that renaming one alias changed 240 lines and asks the right question before it ships.

One power move. Emit a machine readable diff of the resolved token graph between two commits: for every semantic token, the primitive it resolves to, before and after. This turns "we changed some tokens" into "these 6 semantic roles rebind, these 2 are renamed (breaking), the rest are noise", which is exactly the input your versioning decision (Rung 9) needs, handed to you instead of reconstructed by hand.

Blind spot. The transformer only knows the graph is internally consistent. It cannot tell you whether on actually reads, that's a contrast question a human or a contrast checker answers. It validates structure, never meaning. A perfectly consistent token graph can be perfectly unreadable.

Storybook (the component workbench).

What it is. An isolated environment that renders each component outside your product, across a matrix of props, and doubles as the documentation surface (Rung 6) when you co locate the docs with the stories.

How a staff engineer actually uses it. The naive use is "a gallery of components." The real use is a reproduction and coverage instrument. When a bug arrives from a product team, your first move is to reproduce it as a story, stripped of product state, routing, and data fetching noise, because a bug that reproduces in Storybook is a system bug and a bug that doesn't is a product integration bug, and knowing which one you have in the first five minutes is worth an hour of blind debugging. You also read the story matrix as a coverage map: if there's no story for the disabled + loading + dark mode intersection, that intersection is untested, and untested intersections are where interaction state bugs (Rung 5) live.

One power move. Render the same story across every theme no mode combination on one screen (light/dark/high contrast no each brand). This is the single fastest way to catch a component that reaches past its semantic tokens to a hardcoded value, it looks fine in light mode and wrong in exactly one cell, and the wrong cell names the bug.

Blind spot. Isolation is the strength and the lie. Storybook shows you the component with the props you chose, in a clean tree, with no ancestor CSS, no real content lengths, no competing z index. Plenty of bugs exist only in the messy composition of the real product and will never appear here. Storybook proves the component can work; it cannot prove it works in situ.

Browser DevTools (computed styles and custom property inspection).

What it is. The ground truth inspector for what the browser actually rendered, the computed value of every property, and, critically, the chain of CSS custom properties that produced it.

How a staff engineer actually uses it. When design and code disagree, DevTools is the referee. You don't argue from the source; you inspect the running element, read the computed color, and walk the custom property chain to see which semantic token resolved to which primitive to which final value. This is how you catch the classic "means 16 in design, 15 in production" drift (Rung 7): the number is right there in the computed panel, and the custom property view tells you whether the wrong number entered at the primitive, the alias, or a hardcoded override somewhere in the cascade.

One power move. Toggle the OS level dark mode and reduced motion emulation in DevTools and watch the custom properties re resolve live. You are verifying that mode detection (Rung 4) and reduced motion (Rung 8) actually flow through the token layer rather than being faked by a component level media query, the rebinding either happens at the root or it doesn't, and this shows you which.

Blind spot. DevTools shows you this element, this state, right now. It has no memory and no coverage, it will never tell you the value is wrong in a state you didn't manually reproduce, or on a page you didn't open. It's a microscope, not a monitor.

Visual regression tooling (Chromatic, Percy, and equivalents).

What it is. A service that captures rendered snapshots of your stories/pages and flags pixel differences between commits, turning "did anything change visually?" from a hope into a gate.

How a staff engineer actually uses it. You lean on it hardest for the changes that are supposed to be invisible: a token refactor, an alias rebind, a build pipeline bump. Those are precisely the changes a human reviewer waves through and that quietly recolor a button in one product. You wire visual regression into the PR so a token change that touches 240 lines of output must show its blast radius as approved or rejected snapshots. The discipline is treating an unexpected diff as guilty until proven innocent.

One power move. Run the snapshot suite across the theme no mode matrix, not just the default theme. A token change that looks identical in light mode and shifts three components in dark mode is the exact bug that ships when you only snapshot one theme.

Blind spot. It sees pixels, not meaning or behavior. It cannot tell you a focus ring vanished for keyboard users (no pixel changes until focus), that a diff is a correct intentional change versus a regression (a human still judges every diff), or that a component is inaccessible. High diff noise also trains reviewers to rubber stamp, the tool's value decays if you let the baseline rot.

Accessibility engine (axe core and friends).

What it is. A rules engine that inspects rendered DOM and flags machine detectable accessibility violations, missing labels, insufficient contrast, broken ARIA, unreachable controls.

How a staff engineer actually uses it. Baked into the component test suite and the review gate (Rung 8), not run manually once a quarter. The reason is leverage: an accessibility bug in a system component is replicated across every product that consumes it, so you treat a new violation as a release blocker at the source. You run it per component in the workbench so a regression is attributed to the exact change that caused it.

One power move. Gate the component's own test suite on zero new violations, so the check runs before the component ever reaches a product. Catching it in the system repo costs one fix; catching it after adoption costs one fix per consumer plus the coordination to ship them all.

Blind spot. Automated engines catch a well known minority of real accessibility problems, roughly the machine checkable ones. They cannot judge whether focus order is logical, whether an ARIA live region announces something useful, whether keyboard interaction actually makes sense to a human, or whether a label is accurate rather than merely present. A green axe run means "no known automated violations," never "accessible." Manual keyboard and screen reader testing remains non optional.

Figma (variables, Dev Mode, REST API).

What it is. The design side of the shared model, where variables (Figma's tokens), styles, and component variants live, exposed to code through Dev Mode and a REST API.

How a staff engineer actually uses it. As one of two renderers of a shared model (Rung 7), never as a separate source of truth to be manually mirrored. You use the API to read the design side values and variant structure programmatically so you can compare them to code rather than eyeball them. The staff framing is authoritative direction first: you decide tokens flow one way (usually a single source feeding both Figma variables and the code pipeline) and use Figma's programmatic surface to detect where reality has diverged from that intent.

One power move. Pull the Figma component's variant/property set via the API and diff it against the code component's prop surface, producing the one to one mapping table Rung 7 asks for, and, more valuably, the mismatches: a design variant with no code prop, a prop with no design counterpart. That diff is your drift report.

Blind spot. Figma tells you what design intends, at the moment you read it. It cannot tell you what the product actually renders (only the browser knows that), and it has no notion of interaction state, focus, or runtime behavior, a Figma variant is a static frame, not a component. Parity with Figma is necessary and nowhere near sufficient.

Versioning and codemod tooling (Changesets, jscodeshift, and kin).

What it is. The release instruments: tooling that captures per change intent and semver impact and generates consumer facing changelogs, plus codemod tooling that rewrites consumer code mechanically.

How a staff engineer actually uses it. As the mechanism that makes breaking changes survivable (Rung 9). Because a breaking change in a system component ripples through every product at once, you refuse to ship one without (a) a changelog entry that tells consumers exactly what changed and (b), for anything mechanical like a renamed prop or token, a codemod that does the migration for them. The staff instinct: "if I'm about to ask fifty engineers to find and replace, I should ship the find and replace as code." You also use the versioning tool to force the semver conversation at merge time, not release time, every change declares its impact when it's fresh in the author's head.

One power move. Pair a token rename (the special agony of Rung 9, renaming a semantic token is breaking for everyone downstream) with a codemod that rewrites references and a deprecation shim that keeps the old name working for one version. Now the breaking change lands as a non event: consumers upgrade on their schedule, the codemod cleans up, the shim retires.

Blind spot. These tools manage the mechanics of change, not the wisdom of it. They'll happily version and ship a badly conceived API break. And a codemod only rewrites patterns it can statically recognize, dynamic or indirect usages slip through, so "the codemod ran" never means "every consumer is migrated."

Choosing under pressure, which tool first.
"A color/spacing is wrong in the running product." Browser DevTools first, inspect the live element, read the computed value, walk the custom property chain to find whether the bad value entered at the primitive, the alias, or a local override. Reproduce in Storybook only once you know whether it's a system or integration bug.
"Design says this doesn't match code." Figma's API/Dev Mode against the code, side by side, produce the mapping diff. Don't debate from memory or screenshots; the mismatch is machine readable.
"I'm about to change a token and I'm scared of the blast radius." Token transformer's resolved graph diff first (what rebinds, what renames), then visual regression across the theme matrix (what it does to pixels). One tells you structure, the other tells you appearance.
"An accessibility bug was reported in a shared component." Reproduce in the workbench, run the a11y engine to catch the machine checkable part, then verify by hand with the keyboard and a screen reader, because the engine will miss the half that matters most.

Setup that pays rent, instrument before you need it.

The staff move is that the incident is not the time to add the logging. For a design system, the things you must wire up before the drift arrives:
Architectural enforcement in the token pipeline. Make the transformer fail on tier violations (a semantic token pointing at a raw value, a component reaching past semantics). If you add this after the graph is already polluted, you're paying it down under fire; add it at rung 3 and it never accrues.
Visual regression on the default and alternate theme no mode matrix, from the first component. Retrofitting snapshot coverage means blessing a baseline you're no longer sure is correct. Establish it while the surface is small and the baseline is trustworthy.
The a11y engine inside the component test suite, as a blocking gate. Not a nightly report someone reads. A gate, so a violation can never reach a consumer in the first place, the whole leverage argument of Rung 8 collapses if the check is advisory.
A drift detector between Figma and code, running on a schedule. Parity is "a maintained equilibrium with monitoring" (Rung 7), not a one time reconciliation. A scheduled diff that reports new mismatches turns drift from a discovery by accident into a tracked backlog item.
Semver impact capture at merge time. Require every change to declare its consumer impact when it merges. Reconstructing "was this breaking?" at release time, across a batch of merges, is how a breaking change slips out labeled as a patch.
Adoption/consumption telemetry. Instrument which teams and surfaces actually consume the system versus reinventing it (Rung 6, Rung 10). You cannot tell the value story to leadership, or diagnose why teams bypass the system, from a number you started collecting the week you needed it.

The pattern under all six: every one of these is cheap to install while the system is small and trusted, and expensive to impossible to install after the system is large and you've lost confidence in its current state. That asymmetry is the staff instinct.

See also.
Debugging at Staff Level, how these instruments combine when the system is actively broken.
Concepts ladder, the ten rung route these tools serve.
Dictionary, precise definitions of tokens, tiers, themes, modes, and parity.


Part 17. Dictionary.

Design Systems, Building and Running the Single Source of Truth for UI, Dictionary.

Every term used across the ten rung ladder, defined in plain English and ordered roughly alphabetically so you can look up an unfamiliar word mid lesson without losing your place.
Accessibility (a11y), The property of being usable by people with disabilities, including those who rely on screen readers, keyboard navigation, or other assistive technology. Baking a11y into system components means every product team that consumes the system inherits correct behavior without extra effort.
Accessibility gate, An automated or manual accessibility check wired into the test or review pipeline that blocks a release when a regression is detected. Gates convert a11y from a best effort aspiration into an enforced constraint.
Aliasing, Pointing one token at another, specifically, binding a semantic token to a primitive token, so that re skinning a product means rebinding aliases rather than touching components or hardcoded values. It is the mechanism that makes theming tractable.
API reference, The auto generated documentation listing a component's props, their types, default values, and accepted variants. Because it is generated from the source, it cannot drift from the implementation the way hand written docs can.
ARIA, Accessibility attributes (roles, properties, and states from the WAI ARIA specification) added to HTML only where native element semantics genuinely fall short. Overusing ARIA, adding it where a plain would suffice, creates more confusion for assistive technology than it resolves.
Authoritative direction, The documented decision of which side, design tool or codebase, is the canonical source of truth that the sync pipeline propagates from. Without a declared authoritative direction, conflicts between Figma and code have no clear resolution rule.
Breaking change, A change to the system's public API (a renamed token, a removed prop, a restructured component) that requires every consuming team to update their code before they can upgrade. In a design system, breaking changes ripple across every product at once, making migration tooling and clear communication essential.
Build time theming, Generating separate per theme style artifacts at build time rather than swapping values at runtime. Each artifact is lean, but the total bundle count multiplies by the number of themes, and switching themes requires a page reload or a different URL.
Build vs buy, The per layer decision to adopt an existing off the shelf system or headless primitive library, build on top of headless primitives with custom styling, or own the full stack from scratch. The right answer differs by layer (token pipeline, primitives, component logic, documentation) and by team capacity.
Bypass, When product teams route around the system, hand rolling a button rather than importing the system's, rather than consuming it. Bypass is a diagnostic signal: it reveals friction, gaps in coverage, or eroded trust that the system team needs to address.
Changelog, The human readable record of what changed in each release, organized by version, so consumers can quickly decide whether and how to upgrade. A good changelog distinguishes bug fixes, new features, and breaking changes explicitly.
Centralized governance, A governance model in which a dedicated design system team is the sole owner and decider for changes to the system. Centralized governance gives the system a clear identity and high standards but can become a bottleneck as the org scales.
Codemod, An automated script that rewrites source code to migrate consumers across a breaking change, renaming a prop, updating an import path, or swapping a deprecated token. Codemods lower the activation energy for upgrades and are the difference between a painful migration and a nearly invisible one.
Color ramp, A graduated scale of a single hue (for example, blue 100 through blue 900) used as primitive color values. Ramps give the semantic layer a consistent, predictable palette to alias into roles.
Component API, The public prop surface of a component, its variant, size, state, and slot props, that maps to token driven styles while hiding implementation internals. A well designed API is narrow, composable, and stable across minor releases.
Component token, The optional third tier of token, scoped to a specific component (for example, ), that points at a semantic token. Component tokens let overrides stay surgical without editing shared semantic values.
Composition, A component built by combining primitive components, such as a Card assembled from Box, Text, and Image. Composition keeps primitives focused while enabling richer patterns without deep coupling.
Contrast ratio, The measured luminance difference between a foreground color and its background, governed by WCAG thresholds. Managing contrast through token pairings, so semantic tokens only pair colors that meet the required ratio, prevents violations from reaching production.
Contribution process, The defined workflow and review roles by which external additions and changes enter the system: how a request is submitted, who reviews it, what bar it must clear, and how it is merged and released. A well documented process turns the system into a collaborative platform rather than a black box.
Controlled vs. uncontrolled, Whether a component's internal state (open/closed, selected value) is owned and driven by the consumer (controlled) or managed internally by the component with an optional callback (uncontrolled). This is an explicit API decision that affects how consumers integrate the component and must be documented clearly.
CSS custom properties, Native CSS variables (declared as ) that are the common runtime mechanism for delivering and swapping design token values on the web. Because browsers resolve them at paint time, swapping a value on a root element instantly re themes every element that references it.
Deprecation, The staged path by which a component or token is marked obsolete, consumers are directed to the replacement, and the old artifact is eventually removed after a documented migration window. Skipping formal deprecation causes silent breakage.
Design system, The contract binding design tokens, components, documentation, and governance into one coherent source of truth for UI, spanning both the design tool and the codebase. Its job is to prevent drift and let teams move faster without making independent, inconsistent decisions.
Design token, A named design decision, a color, a spacing increment, a shadow, stored as platform agnostic data rather than a hardcoded value, so one source can feed every platform (web, iOS, Android, email). The name carries intent; the value is an implementation detail.
Design to code handoff, The tooling and process that translate a designer's intent into code aligned output and surface mismatches before they become production drift. Modern handoff reduces manual redline inspection and can be partially automated when Figma variables map directly to code tokens.
Distribution strategy, How the system is packaged and delivered to consumers: a single monolithic package, per component packages, an internal npm registry, or a versioned CDN artifact. The strategy determines upgrade ergonomics, bundle granularity, and how easy it is for teams to stay current.
Documentation co location, Keeping a component's documentation beside its source code (generated where possible) so the docs cannot drift from the implementation. Co location also makes contributing to docs as natural as contributing to code.
Drift, The slow divergence between design intent and shipped code, or between two teams solving the same problem differently. Drift is the core failure mode a design system exists to prevent; left unchecked, it compounds into inconsistency that erodes user trust and multiplies maintenance cost.
Elevation, The visual depth of a surface, expressed through shadow tokens. Elevation tokens standardize how depth is communicated across a UI and make it possible to adjust the system's entire shadow language in one place.
Federated governance, A governance model in which product teams can contribute to the system under shared standards and review, rather than routing all changes through a central team. Federated governance scales with org size but requires a well defined contribution process and inclusion bar to maintain coherence.
Figma, code parity, The maintained equilibrium in which the design tool and the codebase render the same tokens, components, and variants with the same names. Parity is not a one time state; it is an ongoing property maintained by sync tooling and drift detection.
Figma variables/styles, Figma's built in mechanisms for holding token values (variables for raw values, styles for composite properties like text styles and effects) so the design tool can share one token model with the codebase. Variables introduced a structured, aliasable token layer within Figma.
Flash of wrong theme, The brief visible render of the incorrect theme on first page paint, most pronounced under server side rendering, before the correct theme is applied client side. It is prevented by inlining the theme detection script before the first render or by embedding the correct theme class server side.
Focus management, Deliberately controlling where keyboard focus moves, especially when overlays open, menus expand, or dialogs appear. Correct focus management is essential for keyboard and screen reader users; system components that handle it correctly give every product the behavior for free.
Governance, The operating model defining who can propose changes to the system, how those changes are reviewed and approved, and what standards they must meet. Governance is what keeps the system a coherent whole rather than a communal dumping ground.
Headless (unstyled) primitive, A component that supplies correct behavior, accessibility semantics, and keyboard interactions with no visual styling applied, intended to be wrapped by a thin styled layer. Headless primitives let teams own visual identity while avoiding the hard work of getting interactions and a11y right.
Inclusion bar, The standard a request must clear before it becomes a system component rather than a product local one, typically requiring evidence that the pattern is needed in multiple places and cannot be composed from existing primitives. The inclusion bar protects the system from becoming a collection of one off snowflakes.
Interaction state, A visual state a component must render correctly: hover, focus, focus visible, active, disabled, and loading at minimum. System components must handle every state explicitly; leaving states unspecified creates a patchwork of ad hoc overrides across products.
Migration guide, Human readable instructions, ideally accompanied by a codemod, for moving consumers from an old version of the system to a new one across a breaking change. A thorough migration guide is the difference between an upgrade that teams defer indefinitely and one they do in an afternoon.
Mode, A variant within a theme, such as light vs. dark, high contrast, or density (comfortable vs. compact). Modes swap only the semantic alias bindings relevant to that axis while leaving other aliases and all components untouched.
Motion tokens, Duration and easing values stored as tokens so animation timing is consistent across the system and can encode the reduced motion preference by mapping to near zero durations when the user opts out.
Pattern, A reusable solution that combines multiple components into a common UI flow, a confirmation dialog, an empty state, a form validation summary. Patterns live above components in the hierarchy and codify the "how do we do this" decisions that would otherwise be solved differently by every team.
Primitive component, An atomic, single responsibility component, Button, Input, Checkbox, Badge, that is the building block for composition. Primitives expose a clean API, are fully accessible, and carry no business logic.
Primitive token (global token), The raw, value named tier of tokens (blue 500, space 200, radius sm) forming a flat, exhaustive palette of colors, type, spacing, radii, and elevation. Primitive tokens are named for what they are, not what they mean; they are never used directly in components.
Reduced motion, The user preference (exposed via the media query) to minimize animation, respected in the system by routing motion tokens through a mapping that substitutes near zero durations when the preference is active.
Runtime theming, Swapping CSS custom property values at a root element so one built bundle serves every theme and switching is instantaneous without a page reload. Runtime theming costs a small amount of extra CSS in the bundle but maximizes flexibility and supports user selectable themes.
Semantic token (alias token), A token named for its role rather than its value, that points at a primitive. Semantic tokens are the seam along which theming happens: rebinding a semantic alias to a different primitive changes a theme without touching any component.
Semantic versioning (semver), The major.minor.patch versioning scheme where patch releases fix bugs, minor releases add backward compatible features, and major releases contain breaking changes. In a design system, semver gives consuming teams a clear signal about the cost of upgrading.
Semantics (native), Using the correct HTML element for a UI control, for buttons, for navigation, for headings, so assistive technology understands the component's purpose before any ARIA is considered. Native semantics are always preferred over ARIA when an appropriate element exists.
Spacing scale, The set of spacing increments defined as tokens, often named numerically (space 100, space 200, space 400) or with t shirt sizes, used for margins, padding, and gaps throughout the UI. A consistent spacing scale prevents the "pixel pushing" that produces layouts with dozens of unique spacing values.
Storybook, A widely used tool for developing and documenting components in isolation with live, interactive examples, controls for props, and addon support for accessibility and viewport testing. Storybook is often the primary surface consumers interact with when exploring the system.
Style Dictionary, An open source token transformation tool (described here qualitatively) that reads a structured token source and generates per platform outputs: CSS custom properties, iOS Swift constants, Android XML, JSON, and others. It is one common choice for the token transformation layer.
Sunset, The deliberate decision to retire, re platform, or merge a design system whose original constraints no longer hold, the org has outgrown it, the technology stack has shifted, or a consolidation is more cost effective than maintenance. Sunsetting is a product decision that requires the same care as launching.
Target size, The minimum interactive area for a touch or click control, enforced through spacing and sizing tokens to meet accessibility thresholds. Small targets create errors for users with motor impairments; the system absorbs this concern so product teams don't have to re litigate it.
Theme, A brand or product skin implemented as a set of semantic alias rebindings, pointing at a different primitive, while leaving primitives and components completely untouched. Themes enable multi brand or white label products without forking the component library.
Three tier token architecture, The structure primitive becomes semantic becomes component that separates raw values from role based meaning from component scoped overrides. The three tiers give teams the right knobs at the right altitude: ramp edits in primitives, re theming in semantics, surgical tweaks in component tokens.
Token transformation, The process of converting a structured, platform agnostic token source into per platform output formats, CSS custom properties for web, Swift constants for iOS, XML for Android. Tools like Style Dictionary automate this step so one token file becomes the input for every platform.
Total cost of ownership (TCO), The full lifetime cost of a system layer, including initial build, ongoing governance, accessibility maintenance, documentation upkeep, and the cost of drift if the layer is abandoned. TCO is the correct frame for build vs buy decisions; initial build cost is rarely the dominant factor.
Type scale, The set of font sizes, along with related line heights and font weights, defined as tokens. A systematic type scale prevents the proliferation of one off font sizes and keeps typographic rhythm consistent across the product surface.
Usage guidelines, The do/don't and when to use documentation that tells a consumer how to apply a component correctly, which variant fits which context, what to avoid, what common mistakes look like. Guidelines require human judgment to write and are the hardest part of documentation to keep current.
Value story, The evidence backed narrative, adoption rates, engineering hours saved, a11y coverage, consistency metrics, that justifies the design system's funding and headcount to leadership. Without a value story, the system is perpetually at risk of being de prioritized.
Variant, A named visual or behavioral version of a component, such as vs., or vs. Variants should be modeled exhaustively and declaratively, through a variants engine, rather than assembled from a sprawl of unrelated boolean props.
Variants engine, A mapping layer (whether a library like class variance authority, a CSS in JS recipe, or a framework equivalent) that declares the complete, exhaustive relationship between a component's props and its resulting styles. A variants engine makes it impossible to accidentally render an undefined state.
WCAG, The Web Content Accessibility Guidelines, a set of internationally recognized success criteria for web accessibility covering color contrast, focus visibility, target size, text alternatives, and more. System components are held accountable to WCAG criteria so that products consuming the system inherit compliance.
