# Governance, Contribution, and Versioning

> **A system without an operating model either ossifies or sprawls — both kill it.** Without governance, the system either freezes because only one team can touch it, or explodes because every team can.

**Tier:** Expert  ·  **Lesson handle:** A written governance and contribution document (inclusion bar, contribution flow, review roles, deprecation path) plus a versioning and release policy covering semver, changelogs, breaking-change migration, and the distribution/packaging choice.

---

## Intuition

Picture a city that starts as a blank grid. A few dedicated city planners lay out the streets, the zoning districts, the utility lines. Early on it works perfectly — everything is intentional, every block reflects a coherent plan. But the city grows. New neighborhoods want new building types. The original planners are overwhelmed. Some neighborhoods just start building whatever they want because waiting for approval takes three months. Other neighborhoods submit every tiny request to the planning board and clog it for months. Eventually you have two failure modes: a city frozen in its original 2012 grid because the planning department is a bottleneck, or a city that looks like five different cities badly stitched together because everyone built however they liked.

A design system is that city. The **governance model** is the zoning board — the body that decides what gets built, where, to what standard, and by whom. The **contribution process** is the permit application — the defined flow that lets people add things without chaos. The **inclusion bar** is the zoning code itself — the standard a proposal must clear before it gets approved. The **versioning policy** is the building numbering system and permit history — the record of what changed, when, and what existing structures have to be updated to comply.

A city without a zoning board either freezes (one overworked planning team handles everything) or sprawls (everyone builds without permits). A design system without governance does exactly the same thing. The question at rung 9 is not whether you need governance — you do — but which governance model fits your org, how you write the rules clearly enough that contributors can self-serve, and how you manage versioning so that every downstream consumer knows what changed and how to respond.

---

## What's actually happening

### The core tension: stability vs. contribution

Every mature design system lives in a permanent tension. Consumers want stability — they want to upgrade and have nothing break. Contributors want to improve things — they want to add components, fix APIs, rename tokens for clarity. Those two desires conflict constantly. Governance is the mechanism you build to manage that conflict productively rather than destructively.

Stability without contribution means the system stagnates. The product teams need a component the system doesn't have, they build it locally, that local component gets copied five times, and now you have six slightly-different implementations of the same thing — which is exactly the drift problem the system exists to prevent. The system has become irrelevant because it can't keep up.

Contribution without stability means every upgrade is an adventure. Consumers never know what they're getting. Breaking changes ship unlabeled. Token names change without warning. Teams stop upgrading because they can't afford the integration cost, and you end up with a fragmented install base where half your consumers are two major versions behind — again, defeating the purpose.

The governance model, contribution process, inclusion bar, and versioning policy together form the operating model that holds this tension in a livable equilibrium. None of these are permanent — you revisit them as the org changes. But at any given moment, you need all four working together.

### Governance models: three archetypes and their failure modes

**Centralized governance** means a dedicated team — usually called the design systems team — owns the system, reviews all changes, and is the only one who merges to main. This model produces high consistency because every change passes through people who understand the full system. It also produces a bottleneck. The moment the org grows past a certain size, the dedicated team becomes the constraint. Product teams file tickets and wait weeks. They route around the system. The governance model that was supposed to ensure quality starts destroying adoption.

Centralized governance fits small-to-medium orgs where a dedicated team can keep up with demand, or very early systems where establishing strong norms matters more than throughput. Once you have more than a handful of product teams filing requests, you start hitting the ceiling.

**Federated governance** means product teams are permitted — even encouraged — to contribute directly to the system under shared standards. The design systems team becomes standards-setters, reviewers, and maintainers of the core, but they don't write every component. Individual contributors from product teams propose, build, and iterate on components; the core team reviews for quality and system fit. This scales much better. Contribution throughput grows with org headcount rather than being capped by the core team.

The failure mode of federated governance is inconsistency and ownership ambiguity. If the standards aren't clear, you get components that technically pass review but feel like they came from different systems. If there's no clarity on who maintains a component once it ships, contributed components become orphans — nobody keeps them up to date, nobody fixes accessibility regressions, nobody handles migration when an API needs to change.

**Hybrid governance** blends both. The dedicated team owns the foundational layer — primitives, tokens, core components, the build pipeline, documentation infrastructure. Product teams contribute at higher levels — patterns, complex compositions, product-specific components that clear an inclusion bar to be promoted. The core team sets standards, reviews, mentors contributors, and handles releases. This is the most common model for large orgs and the most durable, but it requires more explicit role definition because the line between "core team owns" and "contributors own" needs to be drawn clearly.

### Matching the model to the org

The wrong governance model for your org is worse than no model. A centralized model in a large federated org creates a bottleneck that destroys trust and drives teams to bypass the system. A federated model in a small org with weak standards produces drift so fast the system loses coherence before it ever gains critical mass.

Ask these questions: How many product teams file requests per quarter? How long can they tolerate waiting? Does the org have a culture of shared ownership, or is work strongly siloed? Does the design systems team have enough headcount to review everything centrally? Are there enough experienced contributors who understand the system deeply enough to build to its standards?

A rough heuristic: fewer than five product teams and a small dedicated systems team — start centralized. Five to fifteen product teams — move toward hybrid, define clear contribution paths for the most common request types. More than fifteen product teams — federated is the only model that scales, and your primary investment is in standards clarity and contributor tooling, not review bandwidth.

### The contribution process: from request to shipped

Regardless of model, every healthy contribution process has the same logical shape:

**Proposal.** Someone identifies a need. A product team needs a new component. An existing component has an API that doesn't scale. A token is named poorly. The process starts with a proposal — not a pull request, a proposal. This can be a lightweight RFC (request for comment), a GitHub discussion, a Notion doc, a one-pager. The format matters less than the discipline of decoupling "should we do this?" from "here is my implementation."

The proposal stage is where the inclusion bar is applied. The system team (or whoever reviews proposals in your model) asks: does this belong in the system, or is it product-local? Does it solve a problem multiple teams have, or just one? Is it general enough to be used correctly across contexts, or is it so product-specific that abstraction would make it wrong?

**Design review.** If the proposal clears the inclusion bar, the design work happens. In Figma, the component is built aligned to the token model. The variants map to planned API props. This stage is a checkpoint: does the design reflect the system's visual language? Are tokens used correctly? Are all interaction states handled? Does it work in both light and dark mode?

**Implementation.** The code component is built against the approved design. In a federated or hybrid model, this might be done by the proposing team. In a centralized model, the core team builds it. Either way, implementation should follow the system's established patterns for component APIs, variant modeling, token consumption, accessibility, and testing.

**Review.** The system team (or a designated reviewer pool) reviews the implementation. This is not a code review in the ordinary sense — it is a system fit review. Does the API surface follow conventions? Are tokens used correctly at all three tiers? Are all interaction states handled? Does it pass accessibility gates? Is documentation co-located and complete? Does it match the approved design?

**Merge and release.** The component lands on a release branch, not directly to main. It ships in the next scheduled release, versioned appropriately.

```mermaid
flowchart TD
    A[Proposal / RFC] --> B{Clears inclusion bar?}
    B -- No --> A2[Redirect to product-local]
    B -- Yes --> C[Design review]
    C --> D{Design approved?}
    D -- No --> C
    D -- Yes --> E[Implementation]
    E --> F[System review]
    F --> G{Passes review?}
    G -- No --> E
    G -- Yes --> H[Merge and release]
```

*Rejection at any stage loops back to the prior stage rather than killing the proposal outright.*

### The inclusion bar: the system's immune system

The inclusion bar is the most important governance artifact you will write, and the one that will be under the most pressure. Product teams want their problems solved now. The fastest path to their specific solution often involves getting their specific component into the system. The pressure to absorb every one-off is relentless, and it kills systems in slow motion.

A component that clears the inclusion bar has most of these properties:

**Multiple teams need it.** If only one team has a use case, the component is not system-ready. It might become system-ready when a second or third team encounters the same need — at that point, pull it up. Until then, it lives locally.

**It can be abstracted without being wrong.** A component that is only correct for one specific product context is not a system component — it is a product component that wants to wear a system costume. If abstracting it requires so many props and escape hatches that the API becomes unmanageable, it does not belong.

**It respects the token model.** A component that hardcodes values, or that would need to break the three-tier token architecture to work correctly, is not ready.

**It can be kept up to date.** Someone is committing to maintain it. If no one will own ongoing accessibility patches, API evolution, and documentation updates, the component will become a liability not an asset.

**The inclusion bar is not a rejection.** It is a placement decision. A component that does not clear the bar belongs in a product-specific shared library, or in a documented pattern that references system primitives, until it meets the bar. Being explicit about this prevents the politics: "we're not saying no to your component, we're saying it lives locally until it proves system fit."

### The recurring judgment: system vs. product-local

Even with a clear inclusion bar, you will face judgment calls regularly. A senior designer argues that the system is missing a data table component and that their product team has built a good one. Does it go into the system? A product team has built a complex filtering UI. It's polished and accessible. Does it go into the system?

The answer is always the same process, not the same verdict: apply the bar. How many teams need it? How well does it abstract? Can it be maintained? The pressure to include everything comes from a real place — teams want the credibility of being in the system, and they want other teams to use the thing they built. But the system's job is not to host every good component. Its job is to prevent drift by being the canonical answer for the things it covers. A system that covers too much becomes unmaintainable and loses the trust that makes it worth adopting.

### Deprecation: how things leave the system

Components and tokens do not live forever. APIs become outdated. A component is superseded by a better one. A token is renamed for clarity. A whole category of components gets replaced by a headless primitive that consumers style themselves. Without a deprecation path, old components linger indefinitely — consuming maintenance time, creating confusion about which version to use, and preventing the system from evolving.

A deprecation path has four stages:

**Announce.** In a minor release, the component or token is marked deprecated. In code, this is typically a console warning or a JSDoc `@deprecated` annotation. In documentation, a deprecation banner appears with the reason and the migration path. Changelogs and release notes call it out explicitly.

**Grace period.** Consumers have a defined window — typically one to two major versions, or a defined calendar period — to migrate off the deprecated item. During this period, both the old and new versions coexist. The system team monitors adoption of the replacement and may provide migration support.

**Removal.** The deprecated item is removed in the next major version. This is a breaking change and is treated with all the care breaking changes require (see below). The removal is in the changelog, a migration guide is available, and ideally a codemod handles most of the mechanical work.

**Documentation archive.** Even after removal, keep a read-only doc page for the removed item explaining what it was, why it was removed, and where to go instead. Teams on older versions may still reference it, and the history is useful context for future decisions.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Deprecated: Announced in minor release
    Deprecated --> Removed: Grace period ends, major release ships
    Removed --> Archived: Doc page preserved
    Archived --> [*]
```

*A component or token is in exactly one of these states at a time, and the transitions only move forward.*

### Semantic versioning: the contract with consumers

Semantic versioning — major.minor.patch — is not just a numbering convention. It is a communication protocol between you and every team consuming your system. The protocol is: a patch change fixes something without behavioral change; a minor change adds something new without breaking existing usage; a major change requires consumers to update their code.

In a design system, the semantics are slightly stricter than in a typical library because the blast radius of a breaking change is uniquely wide. When a major version of a general-purpose library ships a breaking change, it affects consumers of that one library. When a design system ships a breaking change, it affects every product surface simultaneously. A button API change propagates to every button in every product. A token rename propagates to every consumer of that token across every platform. This is why breaking changes demand extraordinary care.

**What counts as a breaking change in a design system:**

A component prop rename or removal is breaking. Adding a required prop is breaking. Changing the default value of a prop in a way that alters visual output is breaking — even if the API is technically backward compatible, a component that suddenly renders differently is a breaking change for the consumer's design review and QA process.

A semantic token rename is breaking. Even if the value the token points to does not change, any consumer who referenced the token by name now has a broken reference. This is the token versioning pain: renaming `color-background-danger` to `color-surface-critical` is a breaking change downstream for every team using that token, whether in CSS, in Figma variables, or in platform-specific token outputs. Rename tokens rarely, rename them intentionally, and always treat them as major-version events.

A primitive token value change that shifts the visual output across the system — say, adjusting `blue-500` by a meaningful amount — is a breaking change even though nothing in the API changed, because it will fail design QA for products that have approved screenshots or pixel-level tests.

**What does not count as a breaking change:**

Adding a new optional prop with a sensible default. Adding a new token. Adding a new component. Fixing an accessibility bug that changes behavior in a small targeted way (though this should still be called out prominently in the changelog). Internal implementation changes that do not affect the public API.

**Changelogs that actually communicate:**

A changelog entry that says "version 4.0.0 — various fixes and improvements" tells consumers nothing useful. A changelog entry that says what changed, why it changed, what the impact is, and exactly what a consumer needs to do is a first-class deliverable of every release. For major releases with breaking changes, the changelog entry should link directly to the migration guide. For minor releases, it should call out each new component or token by name with a link to documentation. For patch releases, it should describe what was fixed and what was not intentionally changed (to help consumers distinguish expected from unexpected behavior changes).

### Migration guides and codemods

Every breaking change ships with a migration guide. The migration guide is not optional documentation added later — it is a release requirement. If the migration guide is not ready, the breaking change does not ship.

A good migration guide describes: what the breaking change is and why it was made; what the consumer needs to do (specifically, not vaguely); what the before and after look like in code; whether a codemod is available; and what to do if the automated codemod handles only part of the migration.

**Codemods** are the difference between a breaking change that teams dread and one they treat as routine. A codemod is an automated code transformation — a script that traverses a consumer's codebase and makes the mechanical parts of the migration for them. Renaming a prop? The codemod finds every usage and renames it. Renaming a token in CSS variables? The codemod finds every CSS file using the old name and updates it. A jscodeshift-style codemod for a prop value rename looks like this:

```javascript
// codemods/rename-ghost-to-tertiary.js
module.exports = function transformer(file, api) {
  const j = api.jscodeshift;
  return j(file.source)
    .find(j.JSXAttribute, { name: { name: "variant" } })
    .filter((path) => path.node.value.value === "ghost")
    .forEach((path) => { path.node.value.value = "tertiary"; })
    .toSource();
};
```

It finds every `variant="ghost"` usage and rewrites it in place — the mechanical rename, done once, run across every consumer's codebase instead of by hand.

Codemods do not handle everything. They handle the mechanical parts — the renames, the restructurings, the additions of required fields with inferrable defaults. They do not handle cases where human judgment is required: where a component's meaning changed in a way that might require the consumer to choose a different component entirely, or where a visual change requires design review.

Even a partial codemod is enormously valuable. If a migration from v3 to v4 involves forty changes and a codemod handles thirty-five of them automatically, you have reduced a week-long migration to a day of review. This is what makes the difference between consumers who stay current and consumers who freeze on a major version for eighteen months.

### Token versioning pain: a special case

Token versioning deserves its own treatment because it is the place where design systems teams most often underestimate the blast radius of changes.

When you rename a semantic token, you are changing an identifier that may be referenced in:
- CSS files across multiple products on multiple platforms
- Figma variables bound to components in every design file
- iOS token outputs consumed by Swift code
- Android token outputs consumed by Kotlin code
- Documentation that refers to the token by name
- Test snapshots that compare rendered output

A single token rename touches all of these simultaneously. Unlike a component API change — which manifests only in JSX or template code — a token rename is a cross-layer, cross-platform, cross-tool breaking change.

This is why you should rename tokens rarely, rename them in major versions, and invest in tooling that detects broken token references across every consumption layer. Deprecation-before-removal applies here exactly as with components: mark the old name as deprecated (in token metadata, in docs, in IDE autocomplete), keep the old name pointing at the same value for one major version, then remove it in the next. Two coexisting names for one value is a small cost; a token rename that breaks three platforms without warning is a large one.

### Distribution: how the system reaches consumers

The packaging and distribution strategy determines how easily consumers can upgrade, how much they get at once, and what the upgrade ergonomics feel like in practice.

**Single package** is the simplest model. Everything — all tokens, all components — ships as one npm package (or platform equivalent). Consumers install one thing, upgrade one thing, and have access to everything. This is easy to maintain, easy to version, and easy to document. The downside is bundle size: consumers who use only a subset of components still pull in the full package unless tree-shaking is carefully set up.

**Per-component packages** publish each component as a separate versioned package. Consumers install only what they need. The downside is upgrade ergonomics: upgrading the system now means upgrading potentially dozens of separate packages, some of which may have independent version histories. Coordinating breaking changes across packages becomes a project management problem. This model is rarely worth the complexity at the scale of most design systems.

**Monorepo with per-component packages** (the middle path) uses a monorepo internally so the team can develop components together, test them against each other, and coordinate breaking changes — but publishes per-component packages so consumers can install selectively. Tools that manage monorepos make this tractable, but it still requires versioning discipline across every package.

**Internal registry** means the system is published to a private npm registry (or equivalent) rather than public npm. This is common for enterprise orgs. It does not change the structural choices above but does add operational overhead for registry maintenance and authentication.

The right choice depends on the org. For most design systems teams, a single versioned package is the right starting point. It is simple to maintain, simple to version, and simple to reason about. Move to per-component or monorepo-with-packages only when bundle size is a documented, measured problem and the team has the capacity to manage the increased versioning complexity.

### The spectrum from no governance to full federated

Like most things in this guide, governance is not binary. There is a spectrum:

At one end: **no governance.** No process, no inclusion bar, no versioning, no changelogs. Every change is ad hoc. Breaking changes ship without warning. This is where most design systems start, and it works for the first few months — until consumers start getting burned.

A step up: **lightweight RFC + semver.** You write an RFC document for any significant change. You adopt semantic versioning and publish a changelog. You have an informal inclusion bar ("does more than one team need this?"). This is achievable in a week and dramatically improves trust with consumers.

Further: **formal contribution process + deprecation policy.** You write the contribution process down. You define the inclusion bar explicitly. You add a deprecation stage before removal. You define who reviews what. Consumers know what to expect and can contribute.

Full: **federated model with codemods, an internal registry, automated drift detection, and a governance charter.** Breaking changes ship with codemods. Token renames trigger automated cross-platform detection. A governance charter defines the roles, the escalation path, the review SLA. Contribution throughput scales with the org. This is where large orgs with mature systems operate.

You do not need to start at the top. But you need to know where on the spectrum you are and where you are heading.

---

## The workflow (copy this)

Follow these steps to produce the lesson artifact.

**Step 1: Audit the current state.**
Write down, honestly: How are changes to the system currently proposed? Who reviews them? Who can merge? How are releases versioned? What happens when something is deprecated? Map what actually happens today, not what you wish happened.

**Step 2: Define the inclusion bar.**
Write three to five criteria a component must meet to be included in the system rather than staying product-local. Be specific. "Used by multiple teams" is fine; "used by at least three distinct product teams with documented use cases" is better. This document will be cited constantly, so precision reduces disputes.

**Step 3: Choose a governance model.**
Based on the org questions above — team count, contribution culture, core team capacity — choose centralized, federated, or hybrid. Write one paragraph explaining why this model fits the org right now, and what signal would trigger a re-evaluation.

**Step 4: Define the contribution flow.**
Map the stages: proposal → design review → implementation → system review → merge → release. For each stage: who initiates it, who reviews it, what the pass criteria are, and what happens if it is rejected. Keep it short enough to fit on one page.

**Step 5: Define the deprecation path.**
Write the four stages (announce, grace period, removal, archive) with specifics: how long the grace period is, how deprecation is communicated in code and docs, and what triggers the removal window.

**Step 6: Set the versioning policy.**
Define: what counts as a breaking change in your specific system (list the cases). What counts as a minor change. What counts as a patch. When breaking changes ship (cadence or trigger). What a release requires before it ships (changelog, migration guide, codemod if breaking).

**Step 7: Choose a distribution strategy.**
Decide: single package, per-component, or monorepo with packages. Document the rationale. Define the package name(s), the registry (public npm or internal), and the process for cutting a release.

**Step 8: Write and publish the governance doc.**
Combine steps 2–5 into a single document. Publish it where contributors will find it — in the system's documentation site, in the repo's contribution guide, or both. Make it a living document with a version and a last-updated date.

---

## Produce the artifact

```markdown
# [System Name] Governance and Contribution Document
_Version: 1.0 — Last updated: [date]_

---

## Inclusion Bar

A component or token is promoted to the system when it meets the following criteria:

1. **Multi-team need.** At least [N] distinct product teams have a documented use case.
2. **Abstraction viability.** The component can be abstracted without requiring so many escape hatches that the API becomes unmanageable.
3. **Token model alignment.** The component consumes tokens at the semantic layer; no hardcoded values.
4. **Ownership commitment.** A named owner (person or team) commits to ongoing maintenance, accessibility, and documentation updates.
5. **[Additional org-specific criterion]**

Items that do not clear this bar are **product-local** and may be documented as patterns referencing system primitives.

---

## Contribution Flow

| Stage | Who initiates | Who reviews | Pass criteria | On rejection |
|---|---|---|---|---|
| **Proposal (RFC)** | Any team | Core team + stakeholders | Inclusion bar cleared, scope agreed | Redirect to product-local with written rationale |
| **Design review** | Proposing designer | Core design lead | Token alignment, variant coverage, all states, mode compatibility | Iterate and resubmit |
| **Implementation** | Proposing team or core team | Core engineering lead | API conventions, token usage, a11y gate, test coverage | Fix and resubmit |
| **System review** | PR author | Full core team | Docs co-located, changelog entry drafted, parity with design | Fix and resubmit |
| **Merge + release** | Core team | — | All prior stages clear | — |

---

## Governance Model

**Model:** [Centralized / Federated / Hybrid]

**Rationale:** [One paragraph explaining why this fits the org now.]

**Review SLA:** Proposals receive a written response within [N] business days.

**Escalation path:** Disputes escalate to [role or forum] for final decision.

**Re-evaluation trigger:** [Signal — e.g., "proposal queue exceeds N items per quarter" or "core team capacity drops below N"]

---

## Deprecation Path

1. **Announce** (minor release): Item marked `@deprecated` in code; deprecation banner in docs with reason and migration pointer; changelog entry.
2. **Grace period**: [N] major versions (or [N] calendar months) during which old and new coexist.
3. **Removal** (next major release): Item removed; migration guide and codemod (if applicable) shipped; changelog entry.
4. **Archive**: Read-only doc page preserved explaining the item, its removal reason, and where to go instead.

---

## Versioning and Release Policy

**Versioning scheme:** Semantic versioning (major.minor.patch).

**Breaking change definition (this system):**
- Renaming or removing a component prop
- Adding a required prop without a default
- Renaming a semantic or component token
- Changing a primitive token value that alters visual output measurably
- Removing a component or token
- Changing a component's default visual output in a way that fails screenshot / design QA

**Minor change definition:** Adding an optional prop with a sensible default; adding a new component; adding a new token; non-visual bug fixes; performance improvements.

**Patch change definition:** Typo fixes; doc updates; internal refactors that do not affect the public API; fixing a bug where the broken behavior was never intentional.

**Breaking change requirements before shipping:**
- [ ] Migration guide written and reviewed
- [ ] Codemod available (or documented reason why one is not feasible)
- [ ] Changelog entry complete
- [ ] Communication plan ready (Slack, email, office hours)

**Release cadence:** [Scheduled cadence: e.g., minor releases monthly, major releases [N] times per year; or event-driven with defined process]

---

## Distribution Strategy

**Packaging:** [Single package / per-component / monorepo with packages]

**Package name(s):** `@[org]/[system-name]` (or list per-component names)

**Registry:** [Public npm / internal registry at [url]]

**Release process:** [Branch strategy, who cuts the release, how changelogs are published]
```

---

## Pitfalls

**Pitfall 1: No inclusion bar, so everything gets absorbed.**
The tell: the system has hundreds of components, many of which are only used on one surface, APIs are inconsistent, and the team spends more time on maintenance than on improvements.
Fix: write the inclusion bar now, even retroactively. Audit existing components against it. Formally move the product-specific ones to product-local status — not removed, just reclassified — so the core shrinks to what the team can actually maintain.

**Pitfall 2: Centralized model in a federated org.**
The tell: the proposal queue has a multi-week backlog. Product teams have started building their own component libraries. The system team is always context-switching between reviews and their own work.
Fix: move to a hybrid model. Define the contribution path clearly enough that product teams can build to system standards without needing constant hand-holding. The core team's primary job becomes standards, review, and release — not implementation.

**Pitfall 3: Breaking changes with no migration path.**
The tell: a major version ships and within a week the Slack channel is full of engineers asking how to upgrade. The migration guide is a stub. No codemod exists. Teams defer the upgrade indefinitely.
Fix: enforce the release requirement: no breaking change ships without a complete migration guide. Budget the time to write it and, for frequently-used components, to write the codemod. A breaking change with a good migration path is a routine upgrade. A breaking change without one is a project.

**Pitfall 4: Token renames shipped as minor versions.**
The tell: a minor release ships, consumers update, and now CSS is broken wherever the old token name was used. Figma components lose their bound variables.
Fix: treat any token rename as a breaking change, unconditionally. Keep the old name as a deprecated alias for one major version. Document the rename in the breaking-change list. Add the old-name → new-name mapping to the migration guide and, ideally, to a codemod that can do find-and-replace across CSS, JavaScript, and Figma variable bindings.

**Pitfall 5: Per-component packaging that makes upgrades painful.**
The tell: upgrading the system means running a 40-package update across a monorepo, some packages have drifted to different minor versions, and no one is sure which combination is compatible.
Fix: either consolidate into a single package (simpler, more honest about the system being a coordinated whole) or invest seriously in workspace tooling that keeps per-component packages synchronized. The default should be a single package; move to per-component only when bundle size is a measured problem and the team can absorb the versioning overhead.

**Pitfall 6: No deprecation path, so dead components linger indefinitely.**
The tell: the documentation site has a "legacy" section with components that have been "use the new version" notices for three years. The old components still get filed as bugs. New engineers don't know which version is current.
Fix: run the deprecation process to completion. Mark them deprecated with a date. Set a removal target. Communicate it. Remove them. Dead components in a live system are technical debt that grows — they consume maintenance time, confuse consumers, and make the system harder to trust.

---

## Terms used

- **Governance** — The operating model defining who can change the system, how, and to what standard (centralized, federated, or hybrid).
- **Centralized governance** — A dedicated team owns and changes the system; all changes pass through them.
- **Federated governance** — Product teams contribute to the system under shared standards; the core team sets standards and reviews rather than building everything.
- **Contribution process** — The defined flow and review roles by which additions and changes enter the system.
- **Inclusion bar** — The standard a request must clear to become a system component rather than staying product-local.
- **Deprecation** — The path by which a component or token is marked obsolete, migrated off, and removed; consists of announce, grace period, removal, and archive stages.
- **Semantic versioning (semver)** — The major.minor.patch scheme communicating the impact of a release, where breaking changes bump major, new features bump minor, and bug fixes bump patch.
- **Changelog** — The record of what changed in each release so consumers can decide whether and how to upgrade; a first-class release deliverable, not an afterthought.
- **Migration guide** — Instructions, ideally paired with codemods, for moving consumers across a breaking change; required before a breaking change ships.
- **Codemod** — An automated code transformation that migrates consumers across a breaking change, handling the mechanical parts so engineers can focus on the judgment calls.
- **Breaking change** — A change that requires consumers to update their code; in a design system it ripples through every product simultaneously, making it uniquely high-stakes.
- **Distribution strategy** — How the system is packaged and delivered (single package vs per-component, monorepo, internal registry), chosen for upgrade ergonomics.
- **Design token** — A named design decision stored as platform-agnostic data instead of a hardcoded value, so one source feeds every platform.
- **Semantic token (alias token)** — A token named for its role (color-background-danger) that points at a primitive; renaming one is a breaking change downstream.
- **Drift** — The slow divergence between design intent and shipped code, or between teams solving the same problem differently; the core failure a design system exists to prevent.
- **Bypass** — When teams route around the system rather than consume it; a diagnostic signal of governance friction, gaps in coverage, or lost trust.
- **Adoption** — The degree to which teams and surfaces consume the system instead of reinventing it; the metric that signals a system's real health.

---

## Going deeper

**Read:**
- The contribution models described in major open design systems' documentation (Material Design, Atlassian Design System, Primer) are qualitatively instructive — look at how they describe their RFC processes and inclusion criteria, not their component APIs.
- RFC processes in large open-source projects (the Rust RFC process, the TC39 proposal stages) are the same governance pattern applied to programming languages; the vocabulary transfers directly.

**Practice:**
- Draft your current system's inclusion bar from memory, then test it against the last five component requests you received. How many would have been redirected to product-local? Does the bar feel right, or does it need calibration?
- Pick one deprecated component or token in your system and trace the full deprecation path: is there a migration guide? A codemod? A removal date? If any stage is missing, write it now.
- Review the last three releases of your system. Were any breaking changes shipped as minor versions? Were all migration guides complete before the release? The gap between the answer you wish were true and the answer that is actually true is your governance debt.

**Bridge to Rung 10:** Governance keeps the system alive day to day. But governance alone does not answer the harder questions that eventually confront every mature system: Is the system funded correctly? Is it building the right things? Is it delivering measurable value that leadership can point to? Should this layer be built internally, adopted from an open-source foundation, or replaced entirely? Rung 10 shifts from operations to strategy — running the system as a product with a roadmap, a value story, a build-vs-buy posture for each layer, and a set of metrics that let you make the case for continued investment (or make the honest case for a sunset).
