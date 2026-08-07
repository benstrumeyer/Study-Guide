# Design Systems — Building and Running the Single Source of Truth for UI

A design system is the contract that binds design and engineering into one coherent source of truth for a product's UI. Anyone can publish a Figma file of buttons or an npm package with a `<Button>` component — the systems that survive years of real product teams are the ones engineered so a designer's decision and an engineer's shipped output stay the same decision, expressed twice. This lesson climbs ten levels: from naming what a design system actually is, through building the token foundation, layering semantics and theming on top, shipping real components with documentation and accessibility, keeping design and code in sync, and finally governing and running the whole thing as a product that has to justify its budget every year. After level 10 you'll be able to reason about a design system the way its most experienced builders do — diagnosing why one is thriving or dying, and making the sequenced, defensible calls that keep it alive.

Each level depends on the ones beneath it: you cannot theme without a semantic layer, you cannot govern what you haven't documented, and you cannot make a build-vs-buy case without every technical dial beneath it already understood.

**How to use this lesson:** Read it top to bottom once, or jump to any level for a refresher — each level is self-contained enough to make sense on its own, but the vocabulary compounds, so if a term feels unfamiliar check the Glossary at the end. Use it conversationally: ask "why," ask for the failure mode, ask "what would you do differently at my company," and use the Level Map to orient where a question sits.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain what a design system actually is — a contract spanning tokens, components, docs, governance — versus a component library, UI kit, CSS framework, or brand guideline |
| 2 | Beginner | Build a primitive (global) token set — color, type, spacing, radius, elevation — as platform-agnostic data with one platform export |
| 3 | Novice | Build a three-tier token architecture (primitive → semantic → component) covering every category, naming by role not value |
| 4 | Novice | Implement themes and modes (light/dark, brand, density) by rebinding semantic aliases only, with mode detection, persistence, and flash-of-wrong-theme handling |
| 5 | Intermediate | Design components with a clean, small API — variant, size, state — via a variants engine, full interaction states, and a rule for system vs. product-local |
| 6 | Intermediate | Treat documentation as a first-class deliverable and engineer adoption as a metric, not a hope |
| 7 | Advanced | Treat Figma and code as two renderers of one shared model; declare authority, map variants 1:1, detect and reconcile drift |
| 8 | Advanced | Bake accessibility into components and tokens by default so every consumer inherits it, with gates that block regressions |
| 9 | Expert | Design the governance, contribution, and versioning operating model that keeps the system alive without ossifying or sprawling |
| 10 | Master | Run the system as a product — build-vs-buy per layer with TCO reasoning, a sequenced roadmap, a value story for leadership, and sunset triggers |

---

## Level 1 — What a Design System Actually Is

**Capability:** Explain that a design system is a contract spanning tokens, components, documentation, and governance — not just a component library, UI kit, CSS framework, or brand guideline — and name the layers and the drift each one prevents.

**Cluster:** the contract, not the component library; the layered model (foundations/tokens → primitives → compositions → patterns → docs → governance); what a design system is *not*.

### Teaching

The core enemy every design system exists to fight is **drift**: the slow divergence between design intent and shipped reality, and between two teams solving the same problem differently. Drift isn't caused by carelessness — it's caused by the absence of a shared, canonical source of truth. When there's no canonical answer, people make local decisions, and local decisions diverge. A hundred screens built by four teams over three years, with no shared contract, will look like they were each assembled from a slightly different memory of the same reference photo.

Because the term gets conflated constantly, it's worth being precise about what a design system is *not*. A **component library** is real and valuable but is only the middle layer — without tokens underneath and governance on top, it's a pile of opinions with no enforcement mechanism, and it drifts. A **UI kit** (a Figma library) is a design-side artifact of intent with no code counterpart and no sync process — when code diverges silently, the kit starts contributing to drift rather than preventing it. A **CSS framework** is someone else's opinions delivered as a stylesheet; it's a foundation choice, not your design language — it encodes nobody's brand colors or accessibility requirements. A **brand guideline** captures intent (a PDF saying "our blue is #0057FF") but is not implementable, cannot enforce contrast, and cannot propagate a change anywhere automatically.

A design system is a **contract** — a word chosen precisely. A contract has named parties (design, engineering, product), defined terms (token names, component APIs, contribution process), an enforcement mechanism (governance, linting, CI), and a revision process (versioning, migration guides, deprecation). Missing any of those elements, it's a suggestion, and suggestions drift.

The system is layered, and each layer prevents a specific kind of drift:
- **Foundations/tokens** — named design decisions as data. Prevents *value drift* (the blue in Figma vs. the blue in CSS).
- **Primitives** — atomic components (Button, Input, Checkbox). Prevents *behavioral drift* (three teams each forgetting a different interaction state).
- **Compositions** — components built from primitives (Card, Modal, Dropdown). Prevents *structural drift* (inconsistent padding, varying hierarchy).
- **Patterns** — reusable multi-component solutions (a confirmation flow, an empty state). Prevents *interaction drift* (the same user problem solved differently per surface).
- **Documentation** — usage guidelines, live examples, API references. Prevents *intent drift* (an engineer guessing which variant to use).
- **Governance** — who can change what, and how. Prevents *ownership drift* (quality degrading as undirected contributions accumulate, or the system bloating with one-offs).

Organizations invest in this stack for consistency (coherence users don't consciously notice but definitely notice the absence of), velocity (decisions already made compound across every team and sprint), accessibility by default, and reduced decision fatigue. None of it is free — a system only pays off if the org treats it as a product with ongoing investment, not a one-time launch. And it exists on a spectrum: a three-person team might need only a shared, documented stylesheet; a multi-brand enterprise needs the whole stack. The right question isn't "do we have a design system" — it's "what level of investment matches our current scale, and what's the next most valuable layer to add."

**Prove it:** A one-page anatomy of a real or chosen design system, labeling each layer (tokens → primitives → compositions → patterns → docs → governance) and naming the specific drift each layer prevents.

---

## Level 2 — Design Tokens: The Primitive Layer

**Capability:** Define a design token, build a complete primitive (global) token set across color, type, spacing, radius, and elevation, and understand token transformation to platform outputs.

**Cluster:** design decisions stored as data; the problem tokens solve (magic numbers, grep-and-pray rebrands); platform-agnostic source + transformation; the primitive/global tier; naming discipline; what primitives are *not* responsible for.

### Teaching

A **design token** is a named design decision stored as platform-agnostic data instead of a hardcoded value — `space-400` instead of `16px` scattered across two hundred files. Unpack the definition: it's *named* (the name is the contract every consumer references and what survives when the value changes); it represents a *design decision* (not every number deserves to be a token — a token answers "what is our answer to this design variable"); it's *stored as data* (a structured JSON/YAML source, not buried in a stylesheet or a designer's memory); and it's *separate from where it's used* (a button doesn't own its background color — it references a name).

The problem this solves is the grep-and-pray scenario: without tokens, a brand-blue rebrand means hunting every hex variant across web, iOS, Android, and email, hoping you caught them all. With tokens, the value lives once; every consumer holds a reference, not a copy.

What makes tokens genuinely powerful is that the **source is platform-agnostic and a transformation step produces platform-idiomatic output**: one JSON file, no `px`/`sp`/`pt` units baked in, transformed by a build tool (Style Dictionary is a commonly cited example, described qualitatively) into CSS custom properties for web, Swift constants for iOS, XML for Android. One source, many targets — you author once, the tool does the mechanical translation.

At this rung you're building only the **primitive (global) tier**: an exhaustive, *value-named* catalog. `blue-500` is correct; `primary-blue` is not — that bakes semantic meaning into what should be a raw value, and it will bite you later when your dark theme needs a different "primary blue" but the token's name is fused to its purpose. A complete primitive set covers five categories: **color ramps** (graduated scales per hue, typically nine to eleven steps from light to dark, including neutrals and semantic hues like red/green/yellow — you're not yet saying red means danger, just stocking reds); **type scale** (font sizes, weights, line-heights, letter-spacing); **spacing scale** (margins/padding/gaps, following a consistent base-unit multiple); **radii** (border-radius values, few in number); **elevation** (shadow tokens expressing depth hierarchy).

Naming discipline matters enormously because names propagate everywhere: be *consistent* (one pattern per category, no mixing), and be *complete* (a gap in the spacing scale forces a hardcoded magic number downstream — a gap is a bug, not an edge case). There's a real tradeoff between numeric scales (`space-100`...`space-1000` — extensible, machine-sortable) and t-shirt sizes (`space-sm`...`space-xl` — more readable but eventually cannot grow without ugly names like `space-2xl`). A common pragmatic pattern: numeric at the primitive source, readable aliases at the semantic tier.

Crucially, the primitive tier is **not responsible for meaning**. `blue-500` is not "the primary action color" — that assignment is the semantic layer's job (Level 3). Keep that boundary clean now; it's the architecture that makes theming sane later.

**Prove it:** A complete primitive token set (color ramps, type scale, spacing, radius, elevation) authored as structured data with a consistent naming scheme, plus one platform export — e.g. CSS custom properties.

---

## Level 3 — Semantic Token Layers and Aliasing

**Capability:** Build a three-tier token architecture (primitive → semantic → component), naming by role rather than value, covering every token category, and defend the indirection with a written rule.

**Cluster:** the three tiers precisely defined; why the indirection earns its keep; naming by role not value; full category coverage (color, typography, spacing, sizing, radius, border width, elevation, z-index, motion); which categories live at which tier; the earns-an-alias rule.

### Teaching

A mature architecture has three tiers, each with a distinct job. **Primitives** (Tier 1) are the exhaustive, value-named inventory — `red-600`, `space-400` — and consumers should almost never reference them directly. **Semantic tokens** (Tier 2) are named for what they *mean* — `color-background-danger`, `space-inset-md` — and each points at a primitive; this is the aliasing tier, the seam along which theming happens. Change one alias binding and every component consuming that semantic name updates simultaneously, on every platform. **Component tokens** (Tier 3, optional) are scoped to one component — `button-background-primary` — pointing at a semantic token, used sparingly for surgical, typically white-label-style overrides.

The indirection costs something (a newcomer has to trace through another layer), but pays for itself the moment you need more than one theme, dark mode or density modes, or want the token name to communicate intent that a raw value can't. If you're single-brand, single-mode, and moving fast, a thin two-tier setup (primitives plus color-only semantics) is entirely legitimate — don't build three tiers on principle alone.

The single most important discipline is: **the semantic name must describe the role, never the value.** `color-text-primary` can point at `gray-900` in light mode and `gray-100` in dark mode and the name remains true in both. `color-gray-900` or `color-dark-text` leaked as a semantic name is a primitive in disguise — it lies the moment the theme changes.

Full category coverage matters — stopping at color is the most common mistake. **Color** needs the deepest semantic coverage: background (surface, sunken, overlay, danger, warning, success, info), foreground/text (primary, secondary, disabled, inverse, link), border, interactive (fill, hover, pressed, disabled). **Typography** gets semantic role names (`font-size-heading-lg`) over a primitive scale. **Spacing** may or may not need heavy aliasing depending on variability — inset/stack/inline roles if it does. **Sizing**, **border radius** (`radius-interactive`, `radius-card`), and **border width** get lighter treatment. **Elevation/shadow** gets role names like `elevation-modal`. **Z-index** is the most commonly forgotten category — raw integers hardcoded per component cause a tooltip-behind-modal collision; named semantic layers (`z-index-modal`, `z-index-toast`) end that permanently. **Motion** (duration + easing) is largely primitive at the easing level (a curve is a physics concept) but semantic at the duration-role level (`duration-modal-entrance`), and this is also where **reduced-motion** accessibility lives: a semantic duration token can resolve to near-zero when `prefers-reduced-motion` is active, baking the accommodation into data rather than relying on every component author to remember a media query.

Write down **the earns-an-alias rule** and hold contributors to it: a semantic token earns its place only if the indirection buys (1) theming — the value differs across themes/modes, (2) reuse — multiple components share the role, or (3) clarity — the role name communicates intent the primitive can't. A token that is a 1:1 rename of a primitive with no variation ever planned (`color-background-white` always mapping to `white-100`) is noise, not a token — delete it or generalize it.

**Prove it:** A flat primitive set refactored into a three-tier architecture (primitive → semantic → component) covering all token categories, with a written rule for what earns a semantic alias.

---

## Level 4 — Theming and Modes

**Capability:** Implement multiple themes and modes by rebinding only semantic aliases — never forking components — with runtime vs. build-time tradeoffs, mode detection, persistence, and flash-of-wrong-theme mitigation.

**Cluster:** theme vs. mode as distinct axes; the cardinal rule (rebind aliases, never fork components); runtime vs. build-time theming; the theme × mode matrix and spectrum; mode detection and priority order; the flash-of-wrong-theme problem and its fixes.

### Teaching

A **theme** is a brand/product skin; a **mode** is a variant within a theme — light/dark, high-contrast, density. They're independent axes: your consumer theme might have light, dark, and high-contrast modes; your enterprise theme might have just light and dark. Each theme×mode cell is a complete set of semantic alias bindings.

The **cardinal rule**: a theme or mode rebinds only semantic aliases. Primitives and components never change. If you catch yourself writing `if (theme === 'enterprise') { borderRadius = '2px' }` inside a component, you've broken the rule and forked that component by stealth — multiply across forty components and three themes and you have 120 invisible components hiding in forty files. The three-tier architecture from Level 3 exists precisely to prevent this: every visual difference between themes should already be a *data* difference (which alias points where), not a *code* difference.

**Runtime theming** — swapping CSS custom property values at a root element via a `data-theme`/`data-mode` attribute — is the common default: one bundle serves every theme, switching is instant, no reload. The cost is shipping every theme's values up front, usually trivial. **Build-time theming** generates separate per-theme artifacts, each leaner but multiplied by theme count, at the cost of real operational complexity (CDN routing, SSR needing to know the theme pre-render, switching requiring a reload). Start with runtime; move to build-time only when bundle size is a measured problem or white-labeling genuinely demands isolation between customers' tokens.

Theming has a spectrum: **Level 1** (one theme, light/dark modes) is the sweet spot for most products; **Level 2** (two-three themes with modes) needs discipline to keep primitives shared; **Level 3** (dynamic/user-generated themes) is a significant undertaking to scope carefully. Start at Level 1.

**Mode detection** juggles three sources of truth with a clear priority: persisted user override > OS preference (`prefers-color-scheme: dark` via `matchMedia`) — "follow system" means the override is cleared. Add a `change` listener so live OS toggling updates the mode in real time when no override exists.

The **flash-of-wrong-theme** problem hits nearly every team on their first SSR implementation: the server renders a default theme, paints it, then client JS reads the real preference a frame late and swaps — a visible flash, jarring especially for vestibular-sensitive users. The reliable fix is a tiny **synchronous inline script in `<head>`** that reads localStorage/cookie and sets the `data-mode` attribute before any paint (it blocks the parser briefly, which is exactly the point). A cookie/HTTP-header approach lets the server itself render the correct attribute with zero client script. A pure `prefers-color-scheme` CSS media query gives a flash-free baseline for the no-override case. Most teams combine the media query as baseline with the inline script for persisted overrides.

**Prove it:** A working light/dark (and one alternate brand) theming setup driven entirely by rebinding semantic aliases, including mode detection, user override, persistence, and a flash-of-wrong-theme mitigation.

---

## Level 5 — Components and Variants

**Capability:** Design a small, deliberate component API — variant, size, state — via a variants engine, classify components correctly, cover every interaction state, and make the controlled/headless decisions explicitly.

**Cluster:** the prop surface as public API; primitives vs. compositions vs. patterns; the over-inclusion danger and inclusion question; variants engine over boolean sprawl; interaction states; controlled vs. uncontrolled; headless + styled separation.

### Teaching

A component is a **public API first, markup second**. The prop surface should be a small, deliberate button panel — typically `variant` (the most important prop, naming a communicative role: primary/secondary/destructive/ghost), `size` (when genuine size differences exist), careful state handling, and standard HTML passthrough. What the API must *not* become is a mechanism for arbitrary customization: props like `backgroundColor` or `paddingX` are the internals leaking out, inviting call-site CSS in disguise and coupling consumers to implementation details the token layer should own.

**Classification** matters for placement decisions: **primitives** (Button, Input, Checkbox) are atomic and belong in the system almost by definition; **compositions** (Card, Modal, Menu) are assembled from primitives and earn a system place when the same shape recurs across many surfaces with no meaningful variation; **patterns** (a confirmation flow, an empty state) are often better *documented* than *packaged* since they need product-specific customization at their interior.

The **over-inclusion danger** is the most common early-momentum mistake: a product-specific component gets pulled into the system because it "seemed reusable," and now the system owns something one team needs and can't evolve without negotiation. The question that should gate inclusion isn't "could this be reused" — it's "is this already being solved in three or more places with visible drift, and is the shape stable?" When in doubt, stay product-local; you can always pull something up later, but pushing something back out is much harder.

Model variants with a **variants engine** (a recipe/class-variance-style declarative mapping), not a pile of booleans. Boolean explosion (`isPrimary`, `isSmall`, `isLoading`...) creates combinatorial impossibility (32 combinations from 5 booleans, most meaningless) and no exhaustiveness guarantee. A variants engine makes the prop-to-style relationship declarative, exhaustive, and reviewable — impossible combinations simply aren't expressible.

Cover **every interaction state**, all token-driven, never hardcoded: hover, focus, **focus-visible** (the WCAG-required visible indicator for keyboard navigation specifically, distinct from plain focus), active, disabled (must exit tab order), and loading (the most commonly forgotten — block double-submission, avoid layout jump).

Make the **controlled vs. uncontrolled** decision explicitly and document it — controlled means the consumer owns the value via `value`+`onChange`; uncontrolled means the component manages its own state with an optional `defaultValue`. The worst outcome is an ambiguous hybrid that flickers. For form inputs, offering both (idiomatic on the web) serves the widest range of consumers.

For components with hard behavior — dropdown menus, comboboxes, date pickers — recognize that **behavior and accessibility are the hard, stable part; styling is the easy, variable part** (most teams have this backwards). A **headless (unstyled) primitive** library supplies correct keyboard handling, focus management, and ARIA with zero visual opinion; your system wraps it in a thin styled layer. This is usually the responsible choice for complex interactive components, while simple primitives (a Button) are fine to build bespoke.

**Prove it:** Two or three components — at least one primitive and one composition — built with a variants-engine API, full interaction states, token-only styling, and a written rule for what does and does not earn a place in the system.

---

## Level 6 — Documentation, Examples, and Adoption

**Capability:** Treat documentation as a first-class, co-located deliverable and engineer adoption deliberately rather than hoping for it.

**Cluster:** the four documentation layers (usage guidelines, live examples, API reference, a11y notes); co-location as non-negotiable; the tooling landscape; adoption as engineered friction-reduction; instrumenting adoption; changelog and migration guidance.

### Teaching

Most engineers who will ever use your component will never read its source — they land on a documentation page and, within thirty seconds, decide "I can use this" or "I'll just write a div." If they choose the div, no ticket gets filed; drift just silently happens. **Your real competitor is not another design system — it's the engineer who's faster writing it wrong than learning it right.** Documentation is the weapon that wins that comparison.

Good docs have **four layers**, each doing a distinct job. **Usage guidelines** are the judgment layer — when to use this, when *not* to, and the do/don't pairs that communicate by contrast far better than prose alone. **Live, interactive examples** let a consumer see a real render, adjust props, and copy working code — a screenshot or static snippet is not a live example. **API reference** should be *generated*, not hand-authored, from type annotations and JSDoc — a hand-copied reference drifts from the code within one sprint; a generated one cannot, because it *is* the code. **Accessibility notes** state what the component handles for free (focus ring, ARIA) and what the consumer must still supply (a meaningful `aria-label`, real error text).

**Co-location is non-negotiable**: docs live beside the code, in the same repository, changed in the same PR. A separate wiki decouples the documentation lifecycle from the code lifecycle and decays at the rate of contributors who remember to update it — which is low. Tools like Storybook are widely used because the "story" format naturally co-locates a component with its variations and renders them live; what matters is not the specific tool but that it co-locates, generates what can be generated, and produces a bookmarkable URL.

**Adoption is engineered, not hoped for.** The failure mode: a genuinely good system (correct tokens, solid components, real accessibility) still sees low adoption, and the team blames "culture" or "buy-in" — when the actual problem is almost always **friction**, the gap between "I heard about this" and "I'm using it productively." If first integration takes more than fifteen minutes to a working result, you lose a meaningful fraction of adopters right there. Trim mercilessly: a one-line install, a default import that works with no unexplained provider wrapper, a first copy-paste example that renders with zero extra configuration, actionable error messages.

**Instrument adoption** — component-count-published is a vanity supply metric; the real question is what percentage of a surface's UI primitives are system components vs. hand-rolled equivalents. Approaches range from import-graph analysis to periodic manual audits to component-level telemetry. At minimum, know which teams installed the package, which upgraded recently, and which needed to migrate off a component you changed.

Finally, **changelog and migration guidance** honor the implicit deal every consuming team made with you: use your component, and you won't break them without warning. A changelog entry written for the consumer ("Renamed `variant='ghost'` to `'tertiary'`; codemod available") beats one written for internal record-keeping. Breaking changes deserve a full migration guide, and codemods (automated transforms) cut migration time dramatically and prevent the fear-of-upgrading that leads to twelve-month version gaps.

**Prove it:** A documentation page for one component containing usage guidelines, live examples, an auto-generated API reference, accessibility notes, and a changelog entry — plus a defined adoption metric and how you would measure it.

---

## Level 7 — Figma ↔ Code Parity

**Capability:** Treat Figma and the codebase as two renderers of one shared model, declare an authoritative direction, map components 1:1, and maintain drift detection and reconciliation as an ongoing operation.

**Cluster:** the two-renderer model; authoritative direction (design leads / code leads / neutral source); token sync via Figma variables and styles; component parity via the variant mapping table; the four drift patterns; parity as maintained equilibrium, not a project.

### Teaching

The original sin of design systems is drift between the design tool and the codebase — a color nudged in Figma but not in code, a variant existing in one but not the other. The advanced reframe: stop thinking of design handoff as translation (designer produces a thing, engineer re-implements it) and start thinking of Figma and code as **two renderers of one shared model** — the same tokens, the same component structure, the same variant definitions. Engineer the pipeline, not the hand-mirroring.

The most important architectural decision is **authoritative direction** — pick a side and write it down. Three legitimate options: **design leads, code follows** (Figma is the token source of truth; works when design is large and fast-moving); **code leads, design follows** (tokens defined in code, exported into Figma; works when engineering drives); **neutral source, both follow** (a repo-owned JSON/YAML file that neither side owns directly — the most rigorous, most setup-intensive). What's universally wrong is *not deciding* — undeclared authority means both sides are simultaneously authoritative and neither is trustworthy.

**Token sync** rides on Figma's own token-holding mechanisms — **styles** (color/text/effect/grid) and **variables** (structured, mode-aware, programmatically accessible). A minimal pipeline: tokens stored as structured data in version control, a build step emitting per-platform outputs plus a Figma-importable format, propagated via plugin or scripted pull. Figma variables natively support modes (light/dark), which maps directly onto the semantic token layer — if the pipeline writes into variables properly, designers get mode-switching in Figma for free, staying in sync with runtime behavior.

**Component parity** is where design and engineering collide most visibly, and the fix is a literal **variant mapping table**: for every component, every Figma property and its values, the corresponding code prop and type, and a status (Matched / Design-only / Code-only / Value-mismatch). The one-to-one principle: every Figma value maps to exactly one code value and vice versa — no Figma variants existing "for reference only," no code props with no Figma representation. Names don't have to match exactly (Figma's "Style" can map to code's `variant`) but the correspondence must be documented and stable.

Handoff and sync tooling exists and helps, but it **amplifies your model, it doesn't replace it** — a token sync tool will faithfully sync a badly-named token; a drift detector will only catch the violations you've thought to define. Plan the model first, then pick tooling that fits it.

**Drift** accumulates in four recurring patterns: a **design-only variant** nobody built in code (teams re-implement it locally, ad hoc); a **code-only prop** never reflected in Figma (designers keep spec'ing the wrong thing); a **token renamed on one side only** (Figma shows a "detached variable" error); and a **component built in code but never published to the library** (three teams build three date pickers). None require malice — they're the natural result of two fast teams moving independently. The fix is detection infrastructure: as lightweight as a standing sprint agenda item, or as automated as a CI diff between the token source and the Figma variables export.

The crucial mental shift: **parity is a maintained equilibrium, not a project that completes.** The moment you stop tending it, drift resumes. Build it into the contribution workflow — every new component ships with both a Figma component and a code component, mapping table updated, before it's "done."

**Prove it:** A documented token-and-component sync setup naming the authoritative direction, a one-to-one mapping table from Figma component variants/properties to code component props, and a written process for detecting and reconciling drift.

---

## Level 8 — Accessibility Baked In by Default

**Capability:** Make accessibility a property of the system rather than a per-product chore — correct semantics, keyboard interaction, focus management, ARIA only where needed, and token-level contrast/motion/target-size guarantees — enforced by automated gates.

**Cluster:** the amplification effect (both directions); native semantics before ARIA; keyboard interaction (basic + composite-widget patterns); focus management in overlays; ARIA as the finishing layer; token-level guarantees (contrast, reduced motion, target size); build-vs-hand-roll via headless primitives; automated gates as blocking, not advisory.

### Teaching

A design system is a multiplier in both directions: if a `<Modal>` used across fifteen surfaces doesn't trap focus, every modal everywhere leaks focus into background content — but fix it once, and every modal is fixed on the next release. This **amplification effect** is why accessibility belongs at the system level, not re-litigated per product team.

The foundational hierarchy: **native semantics come before ARIA, always.** A `<button>` is keyboard-focusable, fires on Enter and Space, announces its role, and participates in forms — all for free. A `<div role="button">` requires you to manually replicate all of that, and imperfectly. "No ARIA is better than bad ARIA" — incorrect ARIA actively overrides correct native behavior with wrong signals, which is worse than nothing. The auditable question for every component: what does the generated DOM actually use?

**Keyboard interaction** has two layers: basic operability (every interactive element reachable by Tab, triggerable by Enter/Space — mostly free with native elements) and composite-widget patterns (menus, tabs, comboboxes, date pickers have specific arrow-key/Home/End/Escape behaviors defined by the ARIA Authoring Practices Guide). This complexity is exactly why the system, not each product team, should solve it once.

**Focus management** is where teams fail most in practice and is one of the highest-leverage properties a system can own. Opening a modal must: move focus to a logical starting point, trap it inside (Tab/Shift+Tab cycle only within), and return it to the trigger on close. None of this happens automatically — it requires explicit implementation, and a system component that gets it right means product teams literally cannot break it by accident.

**ARIA** is the finishing layer, not the foundation — used for labeling (`aria-label`/`aria-labelledby` when the visual relationship isn't in the DOM), live regions (`aria-live` for dynamic announcements), expanded/collapsed state, relationships (`aria-describedby`, `aria-controls`), and composite widget roles where no native element exists. Never bolt ARIA onto a broken semantic to paper over it — fix the element first.

Accessibility also lives at the **token level**, and this is where system leverage is highest. **Contrast**: validate every semantic foreground/background pairing computationally against WCAG thresholds *once, at the token level* — every component consuming that pairing is then compliant automatically, which is far more efficient than checking component-by-component after the fact. **Reduced motion**: motion tokens can define a reduced-motion variant (near-zero duration, opacity fades instead of translate/scale) that every component consuming motion tokens inherits automatically, honoring `prefers-reduced-motion` without any product team writing a media query. **Target size**: minimum interactive-area tokens applied consistently prevent small-target failures for touch and motor-impaired users.

For genuinely hard composite widgets, the responsible **build-vs-hand-roll** choice is usually a well-maintained **headless primitive library** — the behavioral/accessibility layer solved and tested across combinations by specialists, wrapped in your own styled, token-driven layer. Hand-rolling a combobox's keyboard handling is a significant investment to get right and an ongoing one to maintain as browsers and screen readers evolve.

Finally, **automated checks must be gates, not suggestions** — an axe-core-style check wired into CI should *block* a PR on violation, not generate a report someone reviews quarterly. Automated tools catch a real but limited class of bugs (missing alt text, contrast, invalid ARIA); focus order, actual trap correctness, and live-region timing still need manual and screen-reader testing before shipping. The gate preserves what the manual audit established.

**Prove it:** An accessibility audit of one existing component against a real checklist (semantics, keyboard, focus, contrast, reduced-motion), the fixes applied, and an automated a11y check wired into the component's test/review gate.

---

## Level 9 — Governance, Contribution, and Versioning

**Capability:** Design the operating model — governance archetype, contribution flow, inclusion bar, deprecation path — and a versioning/release policy (semver, changelogs, migration, distribution) that keeps the system alive without ossifying or sprawling.

**Cluster:** the core tension (stability vs. contribution); three governance archetypes and their failure modes; the contribution flow; the inclusion bar as immune system; deprecation's four stages; semantic versioning and what counts as breaking; codemods; token versioning's special pain; distribution strategy.

### Teaching

A system without an operating model either **ossifies** (one overworked team is the only path to change, so product teams build locally and drift resumes) or **sprawls** (everyone can change anything, coherence erodes, one-offs accumulate). Governance is the deliberate mechanism for holding stability-vs-contribution tension productively.

Three governance archetypes, each with a real failure mode. **Centralized**: a dedicated team owns and reviews everything — high consistency, but becomes a bottleneck past a certain team count, and product teams start bypassing. **Federated**: product teams contribute directly under shared standards, with the core team as standards-setter and reviewer — scales with headcount, but risks inconsistency and orphaned contributed components if standards or ownership are unclear. **Hybrid**: the core team owns foundations (tokens, primitives, pipeline) while product teams contribute at higher levels (patterns, compositions) that clear an inclusion bar — the most durable model for large orgs, requiring explicit role boundaries. A rough heuristic: under five product teams, start centralized; five-to-fifteen, move toward hybrid; beyond fifteen, federated is the only model that scales, with your investment shifting to standards clarity rather than review bandwidth.

The **contribution flow** has a consistent shape regardless of archetype: proposal (an RFC, decoupling "should we do this" from "here's my implementation" — this is where the inclusion bar is applied) → design review → implementation → system review (a *system-fit* review: API conventions, all three token tiers used correctly, all interaction states, a11y gates, co-located docs) → merge and release.

The **inclusion bar** is the system's immune system and the artifact under the most constant pressure, because product teams always want their specific problem solved now. A component clears the bar when: multiple teams genuinely need it, it can be abstracted without becoming an unmanageable pile of escape hatches, it respects the token model, and someone commits to maintaining it. Not clearing the bar isn't rejection — it's a placement decision: stay product-local until evidence of real convergence (three-plus independent implementations with visible drift) accumulates.

**Deprecation** has four stages: **announce** (marked `@deprecated`, a docs banner, a changelog entry), **grace period** (old and new coexist for a defined window), **removal** (a breaking change treated with the care that entails, ideally with a codemod), and **archive** (a read-only doc page explaining what it was and where to go instead, since teams on old versions may still reference it).

**Semantic versioning** (major.minor.patch) is a communication protocol whose stakes are uniquely high in a design system, because a breaking change here ripples across *every product surface at once* — not just one library's consumers. What counts as breaking: a prop rename/removal, a required prop with no default, a semantic token rename (even if the underlying value is unchanged — every consumer's reference is now broken across CSS, Figma variables, iOS/Android outputs, and tests simultaneously), or a primitive value shift big enough to fail visual QA. What doesn't: new optional props with sensible defaults, new tokens, new components, targeted a11y fixes.

**Migration guides are a release requirement, not optional follow-up documentation** — if the guide isn't ready, the breaking change doesn't ship. **Codemods** — automated transforms that handle the mechanical parts of a migration (renames, restructurings) — are the difference between a dreaded breaking change and a routine one; even a codemod that handles most of the work turns a week-long migration into an afternoon of review.

**Token versioning** deserves special respect: a single semantic token rename touches CSS across platforms, Figma variable bindings in every design file, iOS/Android outputs, docs, and test snapshots — simultaneously. Rename tokens rarely, treat renames as major-version events, and deprecate-before-removing exactly as with components.

**Distribution strategy** shapes upgrade ergonomics: a **single package** is the simplest to maintain and version (the right starting point for most systems); **per-component packages** let consumers install selectively but turn upgrading into a coordination problem across dozens of independent version histories; a **monorepo with per-component publishing** is the common middle path once bundle size is a measured, real problem.

**Prove it:** A written governance and contribution document — inclusion bar, contribution flow, review roles, deprecation path — plus a versioning and release policy covering semver, changelogs, breaking-change migration, and the distribution/packaging choice.

---

## Level 10 — Running the System as a Product

**Capability:** Compose every prior decision into one coherent strategy — build-vs-buy per layer with honest TCO, a sequenced investment roadmap, adoption/value metrics for leadership, a bypass diagnostic, and written sunset triggers.

**Cluster:** system as product, not project; users/roadmap/stakeholders/funding; composing prior dials into a coherent strategy (lock foundations early, keep high-churn surfaces flexible); build-vs-buy per layer (adopt wholesale / build on headless / own the stack); TCO reasoning; measuring value (adoption, engineering-hours saved, consistency, a11y coverage, time-to-ship); diagnosing bypass (friction / gap / trust); sunset/re-platform triggers; organizational cost over the lifetime.

### Teaching

Most systems start as **projects** with a defined endpoint; the moment other teams build on it, it has become a **product**, whether anyone acknowledged it or not — with users who depend on it, a roadmap, a backlog that's never empty, and stakeholders who need evidence the investment is paying off. Treating it as a finished project after v1 ("we shipped it, let's staff down") is the single fastest way to kill it: it will drift from the product, teams will route around it, and within a year you're back to the fragmentation the system was built to solve.

Your **users** are the engineers, designers, and PMs building on your system — they'll use it if and only if doing so is faster and less painful than rolling their own, and that calculus shifts as the product and org change. Your **stakeholders** (engineering/design/product leadership, sometimes finance) need a different communication layer entirely: a periodic value report and a funding ask, not component docs. **Funding is almost always indirect** — shared-platform headcount, not a line item — which makes it fragile under any headcount pressure; if you've never built the habit of measuring and communicating value, you're a target.

The master-level skill is **composing every prior level's dial position into one coherent strategy**. Some dials should be **locked early and held firmly**: token architecture, semantic aliasing strategy, theming model, and accessibility defaults — because retrofitting them after product teams have built on them is a painful migration. Other dials should **stay flexible longer**: exact component scope, documentation tooling, the Figma sync mechanism — high-churn surfaces that need room to follow the product.

**Build-vs-buy is a per-layer, periodic decision**, not a single upfront choice, and you should hold three models honestly in mind. **Model A — adopt wholesale**: use a mature off-the-shelf system, theme it as your brand; you skip years of foundational work but take on an external roadmap you don't control and constrained brand expression. **Model B — build on headless primitives**: own the design fully, inherit concentrated accessibility expertise for behavior; more work than A, less than C. **Model C — own the full stack**: maximum control, maximum cost, justified only by genuinely unusual interaction needs, unusually distinctive brand expression, or having outgrown Model B's constraints. The common mistake is defaulting to Model C via not-invented-here reflex without running the math.

**TCO (total cost of ownership) reasoning** is what saves you from shallow arguments on either side. Buying/adopting has hidden costs: evaluation time, staying current with upstream, extending gaps, liability when it doesn't cover an accessibility requirement, eventual migration if it diverges, and constant low-grade friction cost. Building has hidden costs too: an initial build cost that's usually underestimated (especially a11y, theming, docs), an ongoing maintenance tax, the governance burden (everything from Level 9, as a line item), the compounding cost of drift, and onboarding cost for every new hire. A good TCO analysis is an honest qualitative comparison with explicit assumptions, not false spreadsheet precision.

**Measuring value** for leadership requires outcome metrics, not output metrics. **Adoption** (component-, surface-, and team-level) is the foundational leading indicator. **Engineering-hours saved** is what leadership most wants and is hardest to measure honestly — estimate build-vs-consume time per pattern, multiply by instance count, and state your assumptions explicitly rather than faking precision. **Consistency** can be tracked via discrepancies caught in QA or the ratio of system components to custom one-offs over time. **Accessibility coverage** increasingly resonates with legal/risk teams as much as engineering. **Time-to-ship a new surface** is a powerful lagging indicator comparing system-using teams to teams building from scratch.

When teams **bypass** the system, resist the instinct to blame discipline — bypass is a diagnostic signal with three distinct causes, each needing a different fix: **friction** (the system itself is hard to consume — fix the developer experience), **gaps** (a legitimate need isn't covered — fix the roadmap), or **trust** (the system burned them before with an unannounced breaking change or an a11y regression — fix it via the governance discipline from Level 9: reliable versioning, changelogs, proactive communication).

Finally, write explicit **sunset/re-platform triggers** in advance — a system is not permanent, and without written, pre-agreed conditions (adoption falling below a threshold with no recovery, a platform migration the system wasn't built for, a core layer drifting so far that bridging costs more than re-platforming, a consolidation event like an acquisition), the decision to retire or rebuild is always uncomfortable and always delayed by sunk-cost inertia. A sunset executed deliberately is a success story, not a failure — what's not a success is a system kept on life support, serving nobody well and blocking nothing from being replaced. Account honestly for the **organizational cost over the system's whole lifetime**: at minimum one full-time maintainer, real design involvement, a non-bottlenecked review process, and a documentation discipline — costs that grow with scope and that a leadership team who understood them up front will still back you on when headcount pressure arrives.

**Prove it:** A design-system product strategy: a layered build-vs-buy decision with TCO reasoning, a sequenced investment roadmap, the adoption/value metrics you would report to leadership, and a written trigger for when to sunset or re-platform.

---

## Glossary

- **Accessibility (a11y)** — usability by people with disabilities, including those using screen readers or keyboard navigation; baked into system components so every consumer inherits it for free.
- **Accessibility gate** — an automated or manual a11y check wired into test/review that blocks a release on regression, converting a11y from aspiration to enforced constraint.
- **Aliasing** — pointing a semantic token at a primitive so re-skinning means rebinding aliases, not touching components or hardcoded values; the mechanism that makes theming tractable.
- **API reference** — auto-generated docs listing a component's props, types, defaults, and variants; generated so it cannot drift from the implementation.
- **ARIA** — accessibility attributes added only where native HTML semantics fall short; overuse creates more confusion for assistive tech than it resolves.
- **Authoritative direction** — the documented decision of which side (design tool or codebase) is the canonical source the sync pipeline propagates from.
- **Breaking change** — a change to public API (renamed token, removed prop, restructured component) requiring every consumer to update; in a design system it ripples across every product at once.
- **Build-time theming** — generating separate per-theme style artifacts at build, each leaner but multiplied by theme count; switching requires a reload.
- **Build-vs-buy** — the per-layer decision to adopt off-the-shelf, build on headless primitives, or own the full stack.
- **Bypass** — when product teams route around the system rather than consume it; a diagnostic signal of friction, gaps, or eroded trust.
- **Changelog** — the human-readable record of what changed per release, distinguishing bug fixes, features, and breaking changes.
- **Centralized governance** — a dedicated team is sole owner/decider; high consistency, risk of bottleneck at scale.
- **Codemod** — an automated script that rewrites consumer code to migrate across a breaking change.
- **Color ramp** — a graduated scale of one hue (e.g. blue-100 through blue-900) as primitive color values.
- **Component API** — a component's public prop surface (variant, size, state, slots) mapping to token-driven styles while hiding internals.
- **Component token** — the optional third tier, scoped to one component, pointing at a semantic token for surgical overrides.
- **Composition** — a component built from primitives (e.g. Card from Box, Text, Image).
- **Contrast ratio** — the measured luminance difference between foreground and background, governed by WCAG thresholds.
- **Contribution process** — the defined workflow and review roles by which changes enter the system.
- **Controlled vs. uncontrolled** — whether a component's internal state is owned by the consumer (controlled) or the component itself (uncontrolled); an explicit, documented API decision.
- **CSS custom properties** — native CSS variables (`--token-name: value`), the common runtime mechanism for delivering and swapping token values on the web.
- **Deprecation** — the staged path (announce, grace period, removal, archive) by which a component or token is retired.
- **Design system** — the contract binding tokens, components, documentation, and governance into one coherent source of truth, spanning design and engineering, whose job is preventing drift.
- **Design token** — a named design decision stored as platform-agnostic data so one source feeds every platform.
- **Design-to-code handoff** — tooling/process translating design intent into code-aligned output and surfacing mismatches.
- **Distribution strategy** — how the system is packaged and delivered (single package, per-component, registry), determining upgrade ergonomics.
- **Documentation co-location** — keeping docs beside source code (generated where possible) so they cannot drift from the implementation.
- **Drift** — the slow divergence between design intent and shipped code, or between two teams' independent solutions; the core failure a design system exists to prevent.
- **Elevation** — visual depth expressed through shadow tokens.
- **Federated governance** — product teams contribute under shared standards rather than routing all changes through a central team; scales with size but needs a clear inclusion bar.
- **Figma–code parity** — the maintained equilibrium in which the design tool and codebase render the same tokens, components, and variants; not a one-time state.
- **Figma variables/styles** — Figma's mechanisms for holding token values, sharing one token model with code; variables support modes natively.
- **Flash-of-wrong-theme** — the brief visible render of the wrong theme on first paint (sharpest under SSR), prevented by an inline head script or server-rendered theme attribute.
- **Focus management** — deliberately controlling keyboard focus, especially for overlays, menus, and dialogs.
- **Governance** — the operating model defining who can propose/review/approve changes and to what standard.
- **Headless (unstyled) primitive** — a component supplying correct behavior/accessibility with no styling, wrapped by a thin styled layer.
- **Inclusion bar** — the standard a request must clear to become a system component rather than staying product-local.
- **Interaction state** — hover, focus, focus-visible, active, disabled, loading — the states every component must handle explicitly, token-driven.
- **Migration guide** — instructions, ideally with a codemod, for moving consumers across a breaking change.
- **Mode** — a variant within a theme (light/dark, high-contrast, density) swapping only the relevant alias bindings.
- **Motion tokens** — duration/easing values standardizing animation and encoding reduced-motion behavior.
- **Pattern** — a reusable solution combining multiple components into a common flow (confirmation dialog, empty state).
- **Primitive component** — an atomic, single-responsibility component (Button, Input, Checkbox).
- **Primitive token (global token)** — the raw, value-named tier of tokens, a flat exhaustive palette, never used directly by components.
- **Reduced motion** — the `prefers-reduced-motion` preference, honored by routing motion tokens through near-zero durations.
- **Runtime theming** — swapping CSS custom properties at a root element so one bundle serves every theme, switching instantly.
- **Semantic token (alias token)** — a token named for its role, pointing at a primitive; the seam along which theming happens.
- **Semantic versioning (semver)** — major.minor.patch, signaling patch/feature/breaking impact to consumers.
- **Semantics (native)** — using the correct HTML element so assistive tech understands purpose before any ARIA is considered.
- **Spacing scale** — spacing increments as tokens, preventing ad hoc pixel-pushing.
- **Storybook** — a widely used tool for developing/documenting components in isolation with live examples and controls.
- **Style Dictionary** — a token transformation tool (described qualitatively) generating per-platform outputs from one structured source.
- **Sunset** — the deliberate decision to retire, re-platform, or merge a system whose original constraints no longer hold.
- **Target size** — the minimum interactive area for touch/click controls, enforced through spacing/sizing tokens.
- **Theme** — a brand/product skin implemented as semantic-alias rebindings, leaving primitives and components untouched.
- **Three-tier token architecture** — primitive → semantic → component, separating raw values, role-based meaning, and component-scoped overrides.
- **Token transformation** — converting a platform-agnostic token source into per-platform output formats.
- **Total cost of ownership (TCO)** — the full lifetime cost of a system layer, the correct frame for build-vs-buy.
- **Type scale** — font sizes/line-heights/weights defined as tokens.
- **Usage guidelines** — do/don't and when-to-use documentation requiring human judgment to write and keep current.
- **Value story** — the evidence-backed narrative (adoption, hours saved, a11y coverage) justifying the system's funding to leadership.
- **Variant** — a named visual/behavioral version of a component, modeled exhaustively via a variants engine.
- **Variants engine** — a mapping layer declaring the complete relationship between props and styles, preventing undefined-state rendering.
- **WCAG** — the Web Content Accessibility Guidelines success criteria (contrast, focus visibility, target size) system components are held accountable to.
