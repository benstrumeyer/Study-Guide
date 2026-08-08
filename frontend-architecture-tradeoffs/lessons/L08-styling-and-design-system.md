# Styling and Design System: Build vs Buy

> **The undifferentiated-work trap**: Styling and design systems are where teams quietly sink years of effort into infrastructure that could have been bought, borrowed, or deliberately avoided.

**Tier:** Advanced  ·  **Lesson handle:** Write a build-vs-buy decision record for a design system plus a styling-strategy choice, including a total-cost-of-ownership comparison and the ongoing operational/governance burden of each option.

---

## Intuition

Imagine you are opening a restaurant. You need plates. You could:

1. **Commission a ceramicist** to hand-throw every piece to your exact specification — perfectly branded, the right weight, the exact color of your walls. Six months, a full-time artisan, $40,000.
2. **Buy from a restaurant supplier** — white, heavy, stackable, dishwasher-safe, available tomorrow for $800. Put your food on them. Nobody comes for the plates.
3. **Buy and brand** — same supplier plates, but you pick the shape and add a small logo stamp. Two weeks, $2,000.

Most restaurants correctly buy plates. A few restaurants — Per Se, Noma — commission ceramics, because the plate *is* the experience and they have the budget and expertise to maintain it. Most restaurants that commission plates regret it within a year when they chip and the artisan has moved to Lisbon.

Design systems and styling strategies work the same way. The question is never "what would be ideal in a perfect world?" The question is: **"What is the minimum governed system that lets us ship product at our scale, without a dedicated team of design-system engineers to maintain it?"**

The styling layer and the component library are two separable but entangled decisions. You pick your styling strategy first (it constrains what you can use), then decide how much of the design system you build vs buy vs extend. Most teams collapse these into "we'll figure it out as we go" and discover eighteen months later that they have three ways to express a button and no one who owns the debt.

---

## What's actually happening

### The styling-strategy axis

Styling tools sit on a spectrum defined by two orthogonal pressures: **when styles are resolved** (runtime vs compile time) and **how styles are expressed** (semantic class names vs utility classes vs CSS-in-JS).

**Runtime CSS-in-JS** (styled-components, Emotion, vanilla-extract's runtime mode): styles are generated and injected into the DOM at runtime via JavaScript. The bundle includes a style-engine. Benefits: full dynamic theming, colocation of styles with components, prop-driven style logic with no extra indirection. Costs: JS parse time for the style engine, style recalculation on every theme change, hydration complexity with SSR (the server must serialize the style sheet and inject it into HTML so the client doesn't flash unstyled content), and bundle size. On a low-powered Android phone, styled-components adds ~15-30ms of scripting time before any paint — not catastrophic, but measurable and non-recoverable.

**Zero-runtime / compiled CSS-in-JS** (vanilla-extract static mode, Linaria, Panda CSS, StyleX): styles are extracted at build time to static `.css` files. The component ships with a deterministic class name; no style engine runs in the browser. Benefits: no runtime cost, full SSR/streaming compatibility, works with static site generators. Costs: you lose fully dynamic, prop-driven styles that depend on arbitrary runtime values (you can still theme via CSS custom properties, but you cannot compute a color from a JavaScript expression at runtime). The authoring model feels like CSS-in-JS but the output is vanilla CSS.

**Utility-first** (Tailwind CSS, UnoCSS): styles are expressed as atomic utility classes in markup (`className="flex items-center gap-4 text-sm font-medium"`). The build tool tree-shakes to emit only the classes your markup actually uses. Benefits: near-zero unused CSS, no naming overhead, predictable specificity (almost all utilities are single-class), excellent SSR compatibility, no runtime, well-understood performance ceiling. Costs: markup verbosity, moving logic from CSS to markup can feel regressive, large components become hard to read without abstraction (which is the point — components *are* the abstraction), and the design token layer must be configured in `tailwind.config.js` rather than CSS variables (though these can coexist).

**Plain CSS / CSS Modules**: CSS Modules scope class names at build time but otherwise emit ordinary CSS. Plain CSS with custom properties and a well-structured cascade can be highly maintainable. It has no runtime cost, full SSR compatibility, and requires no special build tooling beyond what webpack/Vite already do. It is underrated by teams chasing novelty.

### The design-system axis

Separately from *how* you write styles, you must decide *what* you build — the component vocabulary and token system your product shares.

**Build from scratch**: you implement every component — Button, Modal, Select, DatePicker, DataTable, Toast, Combobox. You define your own token schema. You own accessibility. You write your own tests. You write your own documentation. This sounds empowering. It is also 12-36 person-months of work before you have a production-grade system, and that is before maintenance, versioning, theming, and the four engineers who will eventually quit and leave no one who knows why the z-index system works the way it does.

**Adopt headless / unstyled primitives** (Radix UI, React Aria, Headless UI, Ariakit): you get fully accessible, keyboard-navigable behavior for complex interactive components, with no opinions on visual appearance. You bring your own styling strategy. This is the most powerful pattern for product teams that need bespoke visuals but cannot afford to reimplement focus trapping, ARIA roles, and keyboard navigation for every modal and combobox from scratch.

**Extend a pre-styled component library** (shadcn/ui on top of Radix, Chakra UI, Mantine, Ant Design): you copy or install components that are both behavioral and visual, then customize. This trades visual flexibility for a much lower floor — you can ship a polished UI on day one. The risk is the "escape velocity" problem: once the library's opinions diverge from your product direction, you are fighting the library's CSS specificity or prop API on every feature.

**Adopt a full design system** (Material UI, Ant Design, Spectrum/Adobe): a complete, opinionated design language. Best for internal tools, enterprise dashboards, or apps where visual differentiation is low priority. Worst for consumer products where the "MUI look" undercuts brand.

### Total Cost of Ownership (TCO)

This is the staff-level framing. The question is not "how long does it take to build v1?" The question is: **"What does this choice cost to maintain for three years, including all indirect costs?"**

For a bespoke system, TCO includes:
- Initial build time (commonly underestimated by 2-4x)
- Accessibility audits and fixes (ongoing)
- Documentation maintenance
- Consumer friction when APIs change (internal migration cost)
- The cost of engineer time spent maintaining the system instead of shipping features
- Design-engineer sync overhead for every new component

For an adopted system, TCO includes:
- Integration and customization time upfront
- Cost of upstream breaking changes (major version migrations — Chakra v2→v3, MUI v4→v5 are both multi-week migrations at scale)
- The "escape velocity" cost when the library's design language diverges from yours
- Runtime cost of a library you only use 30% of (if it cannot be tree-shaken)
- Governance: who decides when to upgrade? Who tests the upgrade? Who communicates breaking changes to consumers?

Neither is free. The analysis must be honest about both.

### Governance burden

This is the hidden weight of the build option that teams systematically ignore. A design system is not a library you write once; it is a product with consumers, versioning, a changelog, a deprecation policy, and release cadence. Someone must own it. The moment you ship a component that other teams use, you have taken on a support contract. That contract costs attention, and attention is the scarcest resource in engineering.

The governance questions that must be answered before you build:
- Who is the design system's product owner?
- What is the release cadence?
- How are breaking changes communicated?
- What is the contribution model — can any engineer add a component, or does it go through review?
- What is the deprecation policy?
- Who writes the docs?
- Who owns accessibility?

If you cannot answer all of these before you start, you are not building a design system. You are building a component dumping ground with no owner.

---

## The workflow (copy this)

Use this procedure when you need to make (or audit) a styling-strategy and design-system decision.

**Step 1. Establish your non-negotiables.**
List the hard constraints before evaluating options. Common non-negotiables: SSR/streaming required (rules out most runtime CSS-in-JS), bundle size budget (rules out heavy style engines), accessibility compliance level (rules out any option without tested primitives), theming across tenant brands (requires CSS custom properties or a compile-time token system), existing team CSS expertise (raises the cost of a full paradigm shift).

**Step 2. Map your product's visual differentiation need.**
Ask: "Does our UI need to look like *us*, or does it need to work well?" These are not opposites, but they determine how much you should invest in a bespoke system. An internal operations dashboard has low differentiation need. A consumer app where the UI *is* the product has high differentiation need. A B2B SaaS product sits somewhere in the middle — recognizable but not precious.

**Step 3. Estimate real TCO for each option.**
For each candidate option, estimate in person-weeks:
- Initial implementation to "production-ready v1"
- Ongoing maintenance per quarter (patches, new components, docs updates)
- Major migration cost when the option's major version changes or you need to escape
- Accessibility debt you are inheriting or creating

Be honest. If you have never built a production-grade Select component with full keyboard navigation and screen-reader support, budget two weeks for that one component alone.

**Step 4. Identify the governance model required.**
For any option that involves building, name the owner, release model, and contribution process. If you cannot fill these in, the build option is not viable regardless of the technical argument.

**Step 5. Run the options through the reversibility filter (from L04).**
Styling strategy is a one-way door — migrating from runtime CSS-in-JS to utility-first across a large codebase is a multi-month effort with no automated path. Design system adoption is slightly more reversible but still expensive. Weight these decisions accordingly: they deserve the full evaluation method, not a Slack vote.

**Step 6. Make the call, write the record.**
Use the decision record template below. The record must include the TCO comparison, the governance plan (or explicit acknowledgment that you are deferring to a vendor's governance), and the trigger conditions that would cause you to revisit the decision.

---

## Produce the artifact

Below is a filled-in decision record for a hypothetical mid-stage B2B SaaS product: a project management tool, six engineers, no dedicated design-system team, a brand that needs to feel distinct but not precious, SSR via Next.js, with a 200 kB JS budget (total, not per-route).

---

### Decision Record: Styling Strategy and Design System — ProjectFlow v2

**Status:** Accepted  
**Date:** 2025-03-10  
**Authors:** @kira-eng (staff frontend), @dom-design (lead designer)  
**Deciders:** Engineering Lead, Design Lead, VP Product  

---

#### Context

ProjectFlow's current stack (v1) uses styled-components throughout. We are rebuilding the frontend on Next.js 14 with App Router and React Server Components. We have identified three problems with the current approach:

1. The styled-components runtime (~15 kB gzipped) and style serialization cost 20-40 ms on first paint on mid-tier devices, confirmed by WebPageTest traces on Motorola G Power hardware.
2. SSR with styled-components requires `ServerStyleSheet`, which is incompatible with React streaming (renderToPipeableStream). We are blocked from adopting streaming without a styling migration.
3. We have ~80 custom components of varying quality, no shared token system, and no one who owns the component library. Three engineers have left in the past year who knew why certain z-index values exist.

We evaluated three options:

---

#### Option A: Stay on styled-components, patch SSR

Keep the existing component library. Wrap styled-components in a compatibility layer for streaming. Invest 3 weeks in documenting the current components.

**TCO estimate (3 years):**
- Migration to streaming-compatible mode: 3 weeks
- Ongoing maintenance of ~80 custom components: ~1.5 engineer-weeks/quarter
- Continued runtime cost: 20-40 ms paint penalty, unrecovered
- Accessibility debt: extensive; we have 12 open a11y bugs on interactive components; budget ~6 weeks to close
- Major risk: styled-components v6 introduced breaking changes that took us 3 weeks to absorb; v7 is pending

**Total estimated: ~130 engineer-weeks over 3 years**

**Governance:** No owner identified. Same dumping-ground risk as today.

---

#### Option B: Migrate to Tailwind CSS + Radix UI primitives + shadcn/ui as the copy-paste base

Adopt Tailwind for all new components. Use Radix UI for complex interactive primitives (Select, Dialog, DropdownMenu, DatePicker). Use shadcn/ui as a reference implementation and copy-paste base — components live in our repo and we own the source.

**TCO estimate (3 years):**
- Initial migration: 8 weeks (new token config in tailwind.config.ts, migrate 20 highest-traffic components, leave legacy components until they are touched)
- Ongoing Tailwind/Radix upgrades: ~0.5 engineer-weeks/quarter (both have strong stability records)
- Accessibility: Radix handles ARIA roles, keyboard navigation, and focus management for all interactive primitives — estimated 8 weeks of a11y debt eliminated
- New component development: faster authoring (no CSS file to maintain, no naming decisions), estimated 20% reduction in component development time
- Risk: Tailwind major upgrades (v3→v4) required configuration changes; migrating the token layer took 1 week

**Total estimated: ~65 engineer-weeks over 3 years**

**Governance:** Tailwind config and the `components/ui/` directory are owned by the frontend platform sub-team (2 engineers on rotation). shadcn/ui components are ours to modify; no upstream dependency after copy.

---

#### Option C: Adopt Mantine (full component library with built-in styles)

Use Mantine's full component suite. Customize the theme via Mantine's token system.

**TCO estimate (3 years):**
- Initial integration: 4 weeks (theme setup, migrate existing screens)
- Per-component escape cost: Mantine uses CSS Modules internally; customization requires `classNames` prop overrides, which become unmaintainable at scale for heavily customized components. Estimated 20% of components will require escape-hatch styling.
- Mantine v6→v7 migration took consuming teams 2-4 weeks; major versions arrive roughly annually
- Bundle: Mantine core is ~35 kB gzipped. With tree-shaking, real-world usage lands around 18-22 kB for a medium app.
- Accessibility: strong, audited. Saves ~6 weeks of a11y work.

**Total estimated: ~90 engineer-weeks over 3 years**

**Governance:** Mantine OSS team governs; we follow their cadence. Upside: no maintenance burden for the component API. Downside: no control over breaking change timing.

---

#### Decision: Option B

**Reasoning:**

Option B has the lowest 3-year TCO at ~65 engineer-weeks, eliminates the SSR/streaming blocker immediately, and resolves the primary performance regression. Radix UI is the industry-standard choice for accessible headless primitives; the a11y savings are real and independently verified by our accessibility consultant.

The Tailwind-vs-Mantine tradeoff comes down to visual differentiation. ProjectFlow's brand requires a distinct visual language — our research shows users cite the UI as a key differentiator vs competitors. Mantine's escape-velocity cost at 20% of components would compound annually. The utility-first model keeps us in full control of visual output.

The shadcn/ui copy-paste model is a deliberate governance choice: we own the component source, we are not subject to upstream breaking changes, and we have a clear contribution model (PR to `components/ui/`, reviewed by platform sub-team).

**What we are explicitly not doing:**
- We are not building a published, versioned design system. Components live in the app repo. If we spin up a second product, we will revisit.
- We are not writing Storybook docs for every component on day one. We will add them when a component has more than two consumers.
- We are not migrating all 80 legacy styled-components immediately. We migrate on touch, tracking progress in the `design-system-migration` label.

**Risks accepted:**
- Tailwind's verbosity in complex components. Mitigation: abstract into named components aggressively; the className string never leaks out of the component file.
- Radix Primitives API stability. Mitigation: Radix has an explicit stability guarantee; we pin to minor versions and review the changelog before upgrading.

**Trigger conditions for revisiting:**
- We spin up a second product that needs to share components → evaluate a proper monorepo design system
- Tailwind v5 introduces breaking changes that require > 2 weeks of migration → evaluate alternative
- Radix is abandoned or forks unrecoverably → evaluate React Aria as a drop-in replacement (we already use it for the DatePicker)

---

*End of decision record.*

---

## Pitfalls

**Pitfall 1: Conflating "we have a design system" with "we have a component library."**
A component library is a collection of reusable UI primitives. A design system is a governed product with tokens, documentation, contribution rules, versioning, and an owner. Many teams build the former, announce the latter, and then wonder why the system fragments. Fix: before you call it a design system, fill out the governance section of the decision record. If it has no owner, it is a component library. Name it correctly.

**Pitfall 2: Choosing a styling strategy based on DX alone.**
"Styled-components feels great to write" is a real argument, but it belongs in the authoring-ergonomics row of your TCO table — it is worth maybe a 5-10% weight. Runtime cost, SSR compatibility, and bundle size belong in the same table. Teams that choose styled-components for DX and then discover the streaming incompatibility six months into an App Router migration have paid a high price for the DX preference. Fix: always run the full criteria evaluation from L02, including the non-negotiables check, before weight-of-DX arguments are allowed onto the table.

**Pitfall 3: Building a design system without a dedicated team.**
The build option is seductive because it feels like ownership. But a design system maintained as a side project by engineers who also ship features will always lose to feature work under deadline pressure. The system stagnates, consumers fork components to add the prop they need, and you get N variants of Button within 18 months. Fix: if you do not have at least one engineer who spends 50%+ of their time on the system, default to buy or extend. The staff move is to recognize when your org is not ready to pay the maintenance tax.

**Pitfall 4: Adopting a full pre-styled library and then fighting it.**
The tell is when you see `!important` in component overrides, or when 30% of your PR comments are about how to escape the library's default styles. This is the escape-velocity problem made real. Fix: if your visual differentiation need is high, do not adopt a pre-styled library. Use headless primitives and bring your own styling. The upfront investment is higher but the long-term cost is lower.

**Pitfall 5: Migrating a styling strategy as a single big-bang effort.**
Runtime-to-utility migrations across large codebases take months if done as a separate project and often stall. Fix: adopt the "migrate on touch" policy. Any component touched in a feature sprint is migrated as part of that sprint. Track migration progress separately. Set a kill date for the old system (e.g., "legacy styled-components components must be migrated before v3 launch") to create urgency without a dedicated migration sprint.

**Pitfall 6: Forgetting that CSS custom properties are the theming bridge.**
Teams often overcomplicate multi-theme support by reaching for JavaScript-driven theme engines. In most cases, a well-designed CSS custom property schema (e.g., `--color-brand-primary`, `--spacing-md`) toggled by a `data-theme` attribute on the root element is sufficient, works with every styling strategy, has zero runtime cost, and survives SSR. Fix: define your token schema in CSS custom properties first. Let your styling strategy consume them. Keep the theme switch in CSS unless you have a specific requirement that demands JavaScript.

```css
:root {
  --color-brand-primary: #2f6fed;
  --spacing-md: 1rem;
}

[data-theme="dark"] {
  --color-brand-primary: #7fa8ff;
}

.button {
  background: var(--color-brand-primary);
  padding: var(--spacing-md);
}
```
*Toggling `data-theme` on the root element re-resolves every `var()` reference — no JS theme engine, no runtime cost.*

**Pitfall 7: Treating accessibility as a separate phase.**
"We'll add accessibility after launch" is how you accumulate four engineer-weeks of remediation for every month of ignoring it, plus the risk of an ADA complaint on a public product. The headless primitives approach (Radix, React Aria) makes accessibility the default rather than the retrofit. Fix: include accessibility cost in the TCO analysis explicitly, as shown above. If you are building custom interactive components from scratch, budget two to three times what you think the implementation will cost.

---

## Terms used

- **Runtime CSS-in-JS**: A styling approach where styles are generated and injected into the DOM by a JavaScript engine at runtime (e.g., styled-components, Emotion). Enables dynamic prop-driven styles but adds bundle size and paint latency.

- **Zero-runtime CSS-in-JS**: A styling approach that uses CSS-in-JS authoring syntax but extracts all styles to static CSS at build time (e.g., vanilla-extract, Linaria, Panda CSS). No style engine runs in the browser.

- **Utility-first CSS**: A styling model where styles are composed from small, single-purpose utility classes in markup (e.g., Tailwind CSS). The build tool emits only the classes actually used.

- **CSS Modules**: A build-time scoping mechanism that renames class names to be locally unique per file, preventing style collisions. Compatible with all styling strategies that output CSS.

- **Headless / unstyled primitives**: Component libraries that provide accessible interactive behavior (focus management, ARIA attributes, keyboard navigation) without any visual styles (e.g., Radix UI, React Aria, Headless UI). You bring the styles.

- **Design system**: A governed product consisting of tokens, components, documentation, contribution rules, versioning, and an owner. Distinct from a component library, which is just a collection of reusable components without the governance infrastructure.

- **Token system / design tokens**: Named, semantic values for visual properties (color, spacing, typography, shadow) that act as the shared language between design tools and code. Examples: `--color-text-primary`, `--spacing-sm`.

- **Total Cost of Ownership (TCO)**: The full cost of an option over a defined time horizon, including initial build, ongoing maintenance, migration costs, and indirect costs like engineer attention and governance overhead.

- **Escape velocity**: The point at which a team's customizations to an adopted library become so extensive that they are spending more effort working around the library than they would have spent building custom components. A signal to stop adopting and start building.

- **shadcn/ui**: A distribution model (not a library) where component source code is copied into your project and becomes yours to modify. Eliminates upstream breaking-change risk while providing a high-quality reference implementation.

- **CSS custom properties (CSS variables)**: Native CSS variables defined with `--name: value` syntax, accessible via `var(--name)`. The standard mechanism for CSS-side theming; zero runtime cost, works with every styling strategy.

- **Governance burden**: The ongoing cost of owning a shared system: releases, deprecation, consumer communication, documentation, contribution review. Often the largest hidden cost of the build option.

- **Streaming SSR incompatibility**: A class of problem where a styling library's SSR implementation (e.g., style serialization via a `ServerStyleSheet`) conflicts with React's streaming render model (`renderToPipeableStream`), because streaming sends HTML in chunks before the full style sheet is known.

---

## Going deeper

The practical next step after this lesson is to price a real migration. If your current project uses a runtime CSS-in-JS library and you are on or moving to React Server Components, spend one hour reading the React team's notes on CSS-in-JS compatibility (available in the Next.js App Router documentation) and then run the TCO table above with real numbers from your codebase — count your components, estimate migration effort per component, and see where the crossover is.

For the design system question, read the Radix UI and React Aria documentation side by side. The difference in API philosophy is instructive: Radix optimizes for developer ergonomics on React; React Aria optimizes for accessibility-first correctness and framework agnosticism. That comparison will sharpen your intuition for what "headless" means in practice.

On governance, Brad Frost's *Atomic Design* remains the best framing for design token hierarchy, even though the implementation ecosystem has evolved substantially since it was written.

The next rung — **L09: System Boundaries: Monolith, Micro-Frontends, and Where Auth Lives** — applies the same total-cost-of-ownership and governance-burden framing to the largest-blast-radius decisions in frontend architecture: how you split (or don't split) the application itself, and where authentication state lives across those splits. Everything you practiced here about resisting premature investment and naming the maintenance tax applies directly to the micro-frontend question, where the costs are an order of magnitude larger.
