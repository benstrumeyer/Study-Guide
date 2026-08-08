# L08: Sharing a Design System Without Drift

> **Visual coherence versus deploy independence**: a versioned package gives compile-time safety but lets remotes drift; a runtime singleton keeps lockstep but couples deploys — and the platform team must govern either way.

**Tier:** Advanced  ·  **Lesson handle:** A chosen-and-justified design-system sharing strategy (versioned package / runtime singleton / tokens-only / web components) for a multi-remote product, naming the drift-versus-coupling tradeoff accepted and the governance the platform team must run.

---

## Intuition

Picture a restaurant chain with forty franchises spread across three states. The parent company's whole competitive premise is that you walk into any location and immediately know you're in the same place — the same red-and-white color on the walls, the same typeface on the menu boards, the same exact shape of the logo on the door. Brand coherence is not cosmetic; it is the product. A customer who sees a slightly different shade of red at one franchise, a different weight of font at another, and a completely redesigned menu layout at a third starts to wonder whether the food will also be inconsistent. Trust erodes.

Now here is the tension: each of those forty franchises is independently operated. The owner of the Milwaukee location decides when to repaint the dining room. She picks her own contractors, sets her own remodel schedule, and opens during renovations on her own timeline. The owner of the Phoenix location does the same. The parent company cannot tell them "you must all repaint simultaneously on the same Tuesday in March" — the coordination cost of synchronized shutdowns across forty independent operators would be ruinous. Some franchises would go dark for weeks. Revenue would crater.

So the parent company has to choose a strategy for how much visual prescription they enforce and at what level of detail. One approach is a brand book: a document that specifies the exact Pantone swatch, the exact typeface name and weight, the exact logo proportions. This is low-coupling — each franchise buys the approved paint and the approved sign from the approved supplier independently, on their own timeline. The brand book is like a set of design tokens: authoritative data about what the brand values are, distributed to everyone, consumed locally. Each franchise renders the brand themselves. The cost is that a franchise might lag the refresh cycle, or substitute "close enough" materials when the approved paint is backordered, and the coherence slowly blurs.

The other approach is mandatory shared fixtures. Every franchise must use the exact same approved countertop that the parent company ships from a central warehouse. The parent company controls the fixture inventory and ships updates when they decide it is time. No franchisee can install a different counter. This is high-coupling — the parent company can guarantee that every location has identical countertops, but when the parent company decides to redesign the counter, every franchise must accept the new one on the parent company's schedule, whether it is convenient for their renovation calendar or not. A single bad counter design ships everywhere at once.

Most chains end up somewhere in the middle, using the brand book for paint and fonts (low-coupling, local rendering) while requiring a small set of standard fixtures for the things where inconsistency would genuinely confuse customers — the menu board format, the branded cups, the logo shape (higher-coupling, centrally managed). The choice of what to centralize and what to leave to local discretion is not a technical decision. It is a business decision about which inconsistencies the customer would actually notice, weighed against the coordination cost of synchronizing independent operators.

That is your design system in a micro-frontend architecture. The remotes are the franchise owners. The platform team is the parent company. And "brand coherence" is the requirement that the user moves across remotes without ever feeling like they left the product.

---

## What's Actually Happening

### The Requirement That Fights Independence

The entire premise of independently deployable remotes is that Team A can push a new version of their remote on a Tuesday afternoon without coordinating with Teams B, C, or D. Independence is the point. It is what you paid the organizational and operational tax to achieve.

But a product is not a collection of independent websites. It is one product. When a user moves from the navigation remote to the dashboard remote to the settings remote, they are not aware that three separate teams built those surfaces. They see a single application and they carry a single impression of its quality. If the button in the navigation remote has square corners and the button in the dashboard remote has rounded corners, the user does not think "ah, interesting technical divergence." They think "this product feels sloppy."

This is the requirement that fights independence: the product must look and behave like one product, even though it is assembled from independently deployed pieces. Visual coherence is not optional. It is not a stretch goal. For most products, it is table stakes — especially if the product has any brand value, any design investment, or any users with expectations formed by their previous sessions.

The design system is the mechanism by which that coherence is achieved. A design system in this context is the shared library of visual rules — colors, spacing scale, typography, motion, interactive states, iconography — plus the component implementations that encode those rules into reusable UI. When every remote draws from the same design system, they look the same. When remotes diverge on which version of the design system they use, or whether they use it at all, they start to look different.

### The Central Tension, Stated Cleanly

You can share a design system in ways that range from very loose coupling to very tight coupling. The choice is not arbitrary — each point on the spectrum makes a specific bet about which coordination cost is more acceptable.

**Versioned package** (loose coupling end of the spectrum): The design system is published as a conventional versioned package to a package registry. Each remote lists the design system as a dependency in its own manifest, pins a specific version, and bundles it. The benefit is compile-time safety — the remote's build process can enforce that the version it uses actually exists and that the APIs it calls are valid. The remote can upgrade on its own schedule. The downside is drift: Remote A might pin version 2.1, Remote B pins 2.3, Remote C pins 3.0 (a breaking-change version). They each build and deploy independently. They each pass their own tests. But when a user moves through all three remotes in a single session, they see three subtly different visual implementations of the same design language. The button shape changed between 2.1 and 3.0. The color token for "warning" shifted in 2.3. None of these individual changes were wrong — each was a deliberate design decision. But the effect on the user is incoherence.

**Runtime-shared singleton** (tight coupling end of the spectrum): The design system is loaded once at the shell level and shared as a singleton to all remotes at runtime. Under Module Federation this is done by marking the design system package as a shared singleton — the host and all remotes agree that only one copy of the package will run in the browser at a given time, and all of them will use it. The benefit is visual lockstep: every remote is using exactly the same component implementations with exactly the same styles. The downside is version coupling: when the platform team ships a new version of the design system, every remote must be compatible with it before that version can be deployed. A breaking change in the design system is now a coordinated deploy event. If Remote C is incompatible with the new version, it blocks the upgrade for everyone, or risks breakage when the singleton is updated underneath it. The independence that micro-frontends are supposed to provide is meaningfully reduced.

These two extremes define the endpoints of a spectrum. Everything else is a point between them. Understanding where you want to sit on that spectrum — and why — is the decision this lesson is about.

### Tools at Different Coupling Levels

Between the two extremes sit two more patterns that deserve examination because they shift where the seam lives.

**Design tokens as the lowest-coupling layer.** Design tokens are design decisions expressed as data: a named color value, a named spacing increment, a named font weight. Rather than encoding these into component implementations, you distribute the tokens themselves — as CSS custom properties, as a JSON file that a build tool processes, as a Sass variable file. Each remote then imports and uses the tokens, but builds its own component implementations.

This is low-coupling at the design-decisions layer and higher-coupling at the component layer — because you are not sharing components at all. Each remote is responsible for writing its own `Button`, its own `Card`, its own `Input`. They all look visually consistent because they draw from the same token values (the same "red" value, the same spacing scale). But the component implementations are separate code owned by separate teams.

```json
{
  "color.brand.primary": "#1a56db",
  "color.feedback.warning": "#b45309",
  "spacing.sm": "8px",
  "spacing.md": "16px",
  "font.weight.bold": 700
}
```

```css
.button-primary {
  background: var(--color-brand-primary);
  padding: var(--spacing-sm) var(--spacing-md);
}
```

Each remote consumes the same token values but writes and owns its own `.button-primary` rule. When the platform team updates the warning color token, every remote picks it up on its own next rebuild without a synchronized deploy. The tradeoff is that component behaviors and interaction patterns can still diverge — the button shapes might differ, the focus ring styles might differ, the hover states might differ — because there is nothing enforcing that all remotes implement components identically. Tokens give you consistent brand data; they do not give you consistent component behavior.

**Web components and custom elements as a framework-agnostic distribution format.** A design system distributed as Web Components (using the Custom Elements API) can be consumed by a React remote, a Vue remote, an Angular remote, and a plain-HTML remote without framework-specific adapters. The component is defined once as a custom element registered in the browser's element registry. Every remote uses the HTML tag, which the browser resolves against the registry. This is useful in architectures where remotes are built with different frameworks — a common situation in large organizations where different teams have different toolchain histories. The tradeoff is that Web Components have a specific feel and set of constraints — styling via shadow DOM can be surprising, event-based APIs feel different from React's props model — and not all design system components map cleanly to this model.

Web Components also have a version negotiation problem if multiple remotes try to register the same custom element name at different versions. The browser's element registry does not allow re-registering a name. If Remote A registers `<ds-button>` at version 2 and Remote B tries to register `<ds-button>` at version 3, one of them will fail silently. This is a different flavor of the singleton problem, not an escape from it.

### Drift as the Core Enemy

Drift is the name for the state where different remotes are using meaningfully different versions of the design system, and the user can perceive the difference.

Drift does not happen dramatically. It happens incrementally and silently. Team A upgrades the design system package because they need a new component that was added in a recent version. Team B does not upgrade because they have no immediate need and their current version works fine. Team C is behind by several versions because their last upgrade touched something in their remote's build pipeline and they are waiting for a convenient moment to revisit it. Three months pass. The design system has evolved through a series of deliberate visual refinements — the primary button is slightly larger, the color palette shifted warm by a few degrees, a new spacing increment was standardized. None of these individual changes were breaking changes in the semantic-versioning sense. They were purely visual. But across three remotes pinning three different generations of the package, the cumulative effect is visible incoherence.

The reason drift is insidious is that it is invisible to each individual team. Team A's remote, viewed in isolation, looks correct — it matches the design system. Team B's remote, viewed in isolation, looks correct — it matches the version of the design system it is pinned to. The incoherence only manifests when a user moves between them, which is an experience no single team owns and no single team's tests can catch. A user traversing the whole product is the only integration point where drift becomes observable. Since no automated test routinely exercises that full traversal, drift accumulates until someone does a manual review and is surprised by what they find.

Drift is not just visual. It includes interaction behavior drift (the dropdown component in two remotes handles keyboard navigation differently because the implementations diverged), accessibility drift (focus management was updated in a later version of the design system and some remotes did not inherit it), and documentation drift (the design spec says one thing but the older remote's component is doing something else and nobody is sure which is canonical).

### Governance the Platform Team Must Run

No sharing strategy governs itself. The platform team — the team that owns the design system and the shared infrastructure — has to run explicit governance processes for whichever strategy is chosen. Without governance, every sharing strategy degrades toward incoherence over time.

The minimum governance surface for a design system in a micro-frontend architecture:

**Version windows.** A version window is the range of design system versions that the platform team will actively support and into which they will backport critical fixes. Publishing a new version is not sufficient governance. The platform team must also define how long older versions remain supported, and communicate that window clearly so consuming teams can plan upgrades within it. Without version windows, teams feel no urgency to upgrade, and the oldest pinned version in the estate ages indefinitely.

**Deprecation policy.** A deprecation policy defines the lifecycle of a design system API change: when something is marked deprecated, what migration guide exists, when the deprecated item is removed. A deprecation mark with no follow-through teaches teams that deprecations are cosmetic. A removal that happens without a prior deprecation announcement teaches teams that the design system is unsafe to depend on. Neither is the behavior you want.

**Visual regression gates.** A visual regression gate is an automated check that compares rendered screenshots of components against a baseline and fails if the visual difference exceeds a threshold. Run at the design system package level, this gate catches unintentional visual changes before they are published. Run at the product level against a composition of all remotes, this gate can catch drift — a CI job that assembles the shell with all current remote deployments and screenshots a representative set of surfaces, comparing against a known-good baseline.

**Drift detection.** Beyond visual regression at release time, the platform team should have a mechanism to inventory what version of the design system each remote currently has deployed in production. This is often as simple as a dashboard that reads each remote's deployed manifest and reports the pinned version. When the dashboard shows that Remote C is three major versions behind while Remotes A and B are current, the platform team can reach out to Team C proactively rather than waiting for a user to file a visual inconsistency report.

**Owned upgrade path.** When a new version of the design system ships, the platform team should own the migration documentation, the codemods where practical, and the support channel for teams doing the upgrade. The platform team cannot own the upgrades themselves — that code lives in each remote — but they can reduce the friction of upgrading to the point where teams do not avoid it.

### The Honest Non-Existence of a Free Lunch

There is no configuration of a micro-frontend design system that gives you both perfect visual coherence across all remotes at all times and perfect deployment independence for all teams at all times. These two goals are in direct tension with each other. The only question is which coordination cost you are willing to accept.

If you choose the versioned package strategy and do nothing else, you get deployment independence and you accept visual drift as the cost. If you choose the runtime singleton strategy, you get visual lockstep and you accept deploy coupling as the cost. If you choose tokens-only, you get maximum independence and you accept that component behavior may diverge even if brand colors do not. If you choose Web Components, you get framework-agnostic distribution and you accept the constraints of the custom element model and its own singleton hazards.

Every team that has built a mature micro-frontend product has eventually confronted this and made a pragmatic choice. The pragmatic choice is almost never the theoretically purest point on the spectrum. It is the point where the coordination costs are bearable and the user-visible coherence is acceptable for that product's specific brand requirements and organizational realities.

### Decision Guidance

**Tokens-only** is the right choice when: different remotes are built in genuinely different frameworks that share no component format, brand coherence at the level of color and spacing is sufficient, and component behavior divergence is either acceptable or managed by a shared interaction spec rather than shared code. It is also the right default for the earliest stages of a micro-frontend migration, before the platform team has built the infrastructure to govern anything more tightly.

**Versioned package with active governance** is the most common choice for mature architectures with remotes in the same framework family. It gives each team a concrete dependency they can reason about and test against, while the governance layer — version windows, deprecation policy, drift detection — keeps the estate from straying too far. The key word is "active": a versioned package without governance is just tokens-only with more bundle weight.

**Runtime singleton** is the right choice when: brand coherence is genuinely non-negotiable (luxury brands, regulated industries, products where visual inconsistency would confuse users in a consequential way), remotes are in the same framework so the singleton does not cause framework-version conflicts, and the organization has the discipline to run design system releases as coordinated events. The coupling it introduces is real and should be treated as a known cost, not a surprise.

**Web components** is the right choice when the framework heterogeneity problem is real and the design system components can be expressed cleanly as custom elements. It solves the distribution format problem but does not eliminate the version negotiation problem — it just moves it to the browser's element registry.

### Tie to Rung 5: The Singleton in the Contract

At Rung 5, you learned that the shell-remote contract is a published API. A runtime-shared design system is a shared singleton, and shared singletons are one of the most consequential items in that contract. When the shell declares the design system as a singleton in its Module Federation configuration, it is making a promise to every remote: "we will run exactly one copy of this library in this browser context, and all of you will use it." That promise is only as good as the version negotiation backing it.

Version skew in a singleton design system is the same hazard as version skew in any other singleton (like a shared state library or a shared router). If the shell expects version 3.x and Remote C was built against version 2.x, and those two versions have incompatible runtime behavior, the integration breaks — not at build time, not at compile time, but at runtime, when the user loads Remote C in the shell. This is the same failure mode described in Rung 5, now applied to visual components. The design system singleton is not a special case; it is one more item in the version negotiation surface of the contract.

---

## The Workflow (Copy This)

Follow these steps to make and document your design-system sharing decision for a multi-remote product.

**Step 1: Decide how much visual coherence is non-negotiable.**

Before choosing a technical strategy, define what you are actually protecting. Walk through your product's surfaces and ask: if the button radius were different in section A versus section B, would users notice? Would it matter? If the color temperature shifted slightly between sections, would it confuse anyone? For some products — consumer brand products, products competing on design quality, regulated interfaces where visual consistency is part of trust — the answer is yes, it would matter. For others — internal tools, developer dashboards, heavily utilitarian interfaces — users are more tolerant of mild visual variation. The answer shapes which coordination cost you can accept.

Write down a one-sentence coherence requirement: "Users must not perceive visual inconsistency in [these specific surfaces / across the whole product], because [this is the consequence if they do]." This sentence is the governing constraint for your choice.

**Step 2: Inventory the framework and team landscape.**

List every remote that exists or is planned, the framework it uses, and who owns it. If all remotes are in the same framework, the versioned package and runtime singleton strategies are both technically viable. If remotes span multiple frameworks, tokens-only or Web Components become necessary unless you are willing to accept framework-specific adapters. Note the team size and cadence for each remote — teams that ship rarely will lag upgrades; teams that ship daily can absorb more coupling.

**Step 3: Pick a sharing layer on the coupling ladder.**

Using the coherence requirement from Step 1 and the landscape from Step 2, choose one of: tokens-only, versioned package, runtime singleton, Web Components. For most teams, this is a choice between tokens-only and versioned package, with runtime singleton reserved for the specific case where visual lockstep is non-negotiable and the org is prepared to pay the coupling cost.

Write down the coupling tradeoff you are accepting: "We are choosing [strategy]. This gives us [coherence benefit] at the cost of [coupling or drift cost]."

**Step 4: Define version windows and deprecation policy.**

Regardless of which strategy you chose, you need to define the temporal dimension:
- If versioned package: what is the supported version window? (Example: "The current major version and one prior major version are supported. Older versions receive no bug fixes and are removed from the registry after a stated deprecation period.")
- If runtime singleton: what is the upgrade protocol? (Example: "Major version bumps require a coordinated release window. Remotes must verify compatibility in staging before the shell promotes the new version to production.")
- If tokens-only: what is the token change policy? (Example: "Token names are stable across minor versions. Renamed tokens are deprecated with the old name aliased for one quarter before removal.")

Write these down as policy, not intention. Policy can be cited in code review; intention cannot.

**Step 5: Stand up visual regression and drift detection.**

Pick a visual regression tool and configure it to run against the design system at publish time and against a representative composition of the product at integration time. Agree on a threshold below which diffs are ignored (pixel-level anti-aliasing noise) and above which the build fails. Assign someone — a member of the platform team — to own the baseline and triage failures.

Stand up drift detection: a mechanism that inventories the design system version each remote has deployed in production and surfaces that inventory in a dashboard or report. This does not need to be sophisticated — even a simple script that reads each remote's deployed manifest and writes the results to a shared document is vastly better than nothing.

**Step 6: Assign platform-team ownership.**

Name the team responsible for: publishing new design system versions, maintaining the deprecation policy, running the visual regression gate, triaging drift reports, and supporting consuming teams during upgrades. If this team does not exist, you are running a governance policy with no enforcement mechanism, and the policy will rot.

---

## Produce the Artifact

The artifact for this lesson is a design-system sharing strategy document. Write it once per product — or once per significant cluster of remotes if the product has genuinely heterogeneous sections. Here is a template:

```markdown
# Design System Sharing Strategy
**Product:** <name>
**Date:** <date>
**Owner:** <platform team or named person>

---

## Coherence Requirement

Users must not perceive visual inconsistency in <specific surfaces or "the whole product">,
because <consequence if they do>.

Acceptable incoherence: <any surfaces or dimensions where drift is tolerable, e.g.,
"internal admin tools may lag by up to one major version without user impact">.

---

## Remote Landscape

| Remote        | Team         | Framework | Current DS Version | Deploy Cadence |
|---------------|--------------|-----------|-------------------|----------------|
| <remote name> | <team name>  | <React>   | <2.3.1>           | <weekly>       |
| ...           | ...          | ...       | ...               | ...            |

---

## Chosen Sharing Strategy

**Strategy:** <Tokens-only / Versioned package / Runtime singleton / Web Components>

**Rationale:** <2-4 sentences connecting the coherence requirement and remote landscape to this
choice>

**Tradeoff accepted:** We gain <coherence benefit>. We accept <coupling or drift cost>.

---

## Version Policy

**Supported version window:** <definition>

**Deprecation policy:** <definition — when deprecated, what notice period, when removed>

**Breaking change protocol:** <how breaking changes are communicated and coordinated>

---

## Governance Mechanisms

| Mechanism              | What It Does                                      | Owner         | Cadence     |
|------------------------|---------------------------------------------------|---------------|-------------|
| Visual regression gate | Screenshots components at publish; fails on diff  | Platform team | Every build |
| Integration smoke      | Screenshots product composition; flags drift      | Platform team | Daily       |
| Drift dashboard        | Shows DS version per remote in production         | Platform team | Continuous  |
| Deprecation log        | Tracks deprecated APIs and their removal dates    | Platform team | Per release |

---

## Upgrade Protocol

When a new design system version is published:
1. Platform team publishes release notes and migration guide.
2. Each consuming team has <N weeks / N months> to upgrade within the supported window.
3. Remotes outside the window by <date> will receive <remediation — e.g., platform team files
   upgrade PR, or remote is flagged in the drift dashboard>.
4. For breaking changes: <coordination steps — e.g., canary period, staged rollout>.

---

## Escalation

If a remote cannot upgrade within the version window due to <specific constraint>:
Contact <platform team channel> to request an extension or discuss options.
```

Fill this out fully. A completed version of this document is the artifact you produce at Rung 8. It should be reviewable by any engineer joining the project who needs to understand why the design system sharing works the way it does.

---

## Pitfalls

**Pitfall 1: Versioned Package with No Version-Window Governance**

The tell: Remotes across the product span three or more major versions of the design system. Nobody is sure which version is "current." The platform team has not published a supported version window. Individual teams upgrade when they happen to have a reason, which means some never upgrade at all.

Fix: Define and publish the version window before this situation develops. Once it has developed, do a one-time audit to document the current state of the estate, then set a deadline for remotes to reach the window. Assign a named owner (on the platform team) to track progress. The version window does not need to be strict on day one — even "we support the last two major versions" is enough to create the expectation that drift is bounded.

**Pitfall 2: Runtime Singleton Without Version Negotiation**

The tell: The shell and most remotes are running design system version 3.x. Remote C was built and last tested against version 2.x. Nobody noticed because Remote C's team does not share a release process with the platform team. A user who visits Remote C experiences broken layout or missing interactive states because the runtime is now providing APIs or component shapes that version 2.x did not expect.

Fix: Before adopting the runtime singleton strategy, establish the version negotiation protocol. Every remote must declare its expected singleton version range. The integration CI job must verify that all deployed remotes are within the range of the current singleton version. A remote outside the range blocks the singleton upgrade, not the other way around — this forces the upgrade conversation to happen before breakage, not after.

**Pitfall 3: Sharing Whole Components When Tokens Would Suffice**

The tell: The team chose to share a full component library as a versioned package because they wanted to share colors and spacing. But the components themselves bring in dependencies, carry opinions about interaction behavior, and require peer dependencies that conflict across remotes. The component library became a dependency management problem even though the only thing any team actually needed was the token values.

Fix: Separate the design system into two published artifacts: a tokens package (CSS custom properties or JSON data, zero runtime dependencies) and a component library package (the full implementation). Any remote that needs only the visual brand can depend on the tokens package. Remotes that want the shared components can opt into the heavier package. This separation reduces coupling for the majority of consumers while keeping the full component library available for teams that want it.

**Pitfall 4: No Visual Regression Gate So Drift Ships Invisibly**

The tell: The platform team ships a new version of the design system. The release passes unit tests and component-level screenshots. Six weeks later, a product manager doing a walkthrough of the full product notices that the dashboard remote's buttons look different from the navigation remote's buttons. The difference shipped six weeks ago and nobody caught it. No automated check runs against a full product composition.

Fix: Add a visual regression check to the integration layer — not just at the component level, but at the level of a real product composition with the shell and all remotes assembled. This does not need to be a full end-to-end test suite; a set of representative screenshots of the key shared surfaces (the main navigation, a primary action button in each remote, the modal or dialog pattern) is enough to catch the most egregious drift. Run this check on every design system publish and on every remote deploy.

**Pitfall 5: No Deprecation Policy So Upgrades Never Land**

The tell: The design system has a `deprecated` comment on several components that were superseded two years ago. Consuming remotes are still using those components because there is no removal date, no migration guide, and no expectation that anything will change. The platform team has been politely asking teams to migrate for months with no result. Because there is no policy, there is no deadline, and because there is no deadline, there is no urgency.

Fix: Publish a deprecation policy with teeth. "Deprecated" means: a migration guide exists, the item will be removed after the next major version, and the platform team will not backport fixes to it. A deprecation marker without a removal date is a suggestion, not a policy. The policy creates the urgency that drives upgrades. Without it, technical debt accumulates not because teams are lazy but because they are rationally prioritizing work with deadlines over work without them.

**Pitfall 6: Expecting Both Coherence and Independence for Free**

The tell: The architecture decision document says "we use micro-frontends to achieve deploy independence and a shared design system to achieve visual coherence." It does not mention any coordination cost. When the platform team tries to ship a breaking change to the design system, they discover that there is no protocol for coordinating across remotes and no escalation path for teams that cannot upgrade in time. The "shared design system" is doing all the work of visual coherence but nobody accounted for the coupling that required.

Fix: Make the tradeoff explicit before you choose the strategy. Write down, in the architecture decision, which coordination cost you are accepting and how you will manage it. If you are using a versioned package, write down that drift is the accepted risk and name the governance that bounds it. If you are using a runtime singleton, write down that coupling is the accepted cost and describe the version negotiation protocol. The absence of this documentation is not just a documentation problem — it is a sign that the tradeoff was never actually decided.

---

## Terms Used

**Design system**: The shared library of visual rules — colors, spacing, typography, motion, interactive states — plus the component implementations that encode those rules into reusable UI. The design system is what makes independently deployed remotes look like one product.

**Design tokens**: Design decisions expressed as named data: a specific color value, a specific spacing increment, a specific font weight. Tokens are the lowest-coupling layer of a design system — they express what the brand values are without prescribing how components are implemented.

**Versioned package**: A design system (or any shared library) published to a package registry with a semantic version number. Each consuming remote pins a specific version in its dependency manifest and bundles that version independently. Upgrades happen on each remote's own schedule.

**Runtime-shared singleton**: A dependency shared at runtime across the shell and all remotes, with only one copy running in the browser at a given time. In Module Federation, configured via the `shared` option with `singleton: true`. Provides lockstep consistency at the cost of deploy coupling.

**Drift**: The state where different remotes are running meaningfully different versions of the design system, and the user can perceive the resulting visual or behavioral inconsistency. Drift accumulates silently and is visible only at the integration layer.

**Governance**: The set of processes and policies that keep a shared resource (like a design system) healthy across independent consumers over time — including version windows, deprecation policy, drift detection, and owned upgrade paths.

**Version window**: The range of versions of a shared package that the owning team actively supports and into which they will backport critical fixes. Defines when old versions are removed from support, creating urgency for consuming teams to upgrade.

**Deprecation window**: The period between when a design system API is marked deprecated and when it is actually removed. Gives consuming teams time to migrate without indefinitely preserving old APIs.

**Visual regression testing**: An automated check that compares rendered screenshots of UI components or product surfaces against a stored baseline and fails if the visual difference exceeds a threshold. Used to catch unintended visual changes at both the component level and the product composition level.

**Web Components / Custom elements**: A browser-native component format defined by the Custom Elements API. Framework-agnostic: a component defined as a custom element can be consumed by React, Vue, Angular, or plain HTML without adapters. Useful for distributing design system components across remotes with different frameworks.

**Platform team**: The team responsible for the shared infrastructure and shared libraries (including the design system) that stream-aligned teams depend on. In a micro-frontend architecture, the platform team governs the design system strategy and the integration layer.

**Singleton dependency**: A shared dependency that should have only one instance running in the browser context at a given time. The design system, the router, and the authentication library are common examples. Version negotiation is required to ensure all remotes agree on which version the singleton runs.

**Version negotiation**: The process by which the shell and remotes agree, before runtime, on which version of a shared singleton will be used. Explicit version negotiation catches incompatibilities before users encounter them; absent version negotiation, version skew can cause silent runtime failures.

**Version skew**: The state where the running code in one part of the application was built against a different version of a shared dependency than another part is currently using. In a runtime singleton, skew between what a remote expects and what the singleton provides causes integration failures.

**Bundle duplication**: The situation where the same library is included in multiple independently built bundles and loaded multiple times by the browser. Relevant to design systems — without singleton sharing, every remote may bundle its own copy of the full component library, increasing load time.

**Component library**: The layer of a design system above tokens — the actual component implementations (Button, Input, Modal, etc.) built using the token values. Higher coupling than tokens alone; provides behavior consistency as well as visual consistency.

---

## Going Deeper

**Read:**
- The W3C Web Components specifications (Custom Elements, Shadow DOM) for a grounding in how browser-native component distribution actually works — particularly the element registry's first-registration-wins behavior, which is the source of the singleton hazard in Web Components.
- The Module Federation documentation on the `shared` option and singleton configuration — understanding the exact semantics of `requiredVersion`, `strictVersion`, and `singleton` flags is essential before relying on a runtime-shared design system.
- "Tokens, not components" writing in the design systems community — there is a substantial body of practitioner experience on separating token distribution from component distribution, and the tradeoffs are well-documented.

**Practice:**
- Take a product you know and inventory its design system state: list each consuming surface, its current version, and how far it is from the latest. Calculate the "drift spread" — the number of versions between oldest and newest. This exercise usually surfaces the governance gap faster than any theoretical discussion.
- Write a version window policy for a design system you own or could own. What is the window? What is the deprecation period? What happens when a team misses the window? Pressure-test it against the actual deploy cadence of your team.
- Set up a simple visual regression check against a component. Tools exist in this space (pixel-comparison based, snapshot-based) — the specifics matter less than the habit of running a comparison on every release.

**Bridge to Rung 9:**
Rung 8 is about keeping the design system coherent across remotes. Rung 9 expands that question to the whole product: how do you know the integrated whole is working, who is responsible when it breaks, and what does "working" even mean when no single team can see the full picture? The visual regression practice you established in Rung 8 is one part of that answer. Rung 9 adds contract testing (verifying the shell-remote API boundary holds as code changes), integration smoke tests (proving the assembled product works for critical user paths), cross-remote session correlation (connecting a user's journey through multiple remotes in a single trace), and error attribution (knowing which team's remote produced the error a user reported). The drift detection and visual regression gates you built in Rung 8 plug directly into the observability strategy you will build in Rung 9 — they are early instances of the cross-boundary monitoring that becomes the subject of the next lesson.
