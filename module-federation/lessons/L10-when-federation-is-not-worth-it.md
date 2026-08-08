# L10: Architect-Level Judgment — When Federation Is NOT Worth It

> **The toll bridge problem**: Federation is a distributed-systems tax that buys exactly one thing of real value — independent deployability across organizational boundaries. Default to a modular monolith or build-time composition until your team topology makes that tax unavoidable, and know the exact signals that say it's time to unwind.

**Tier:** Master  ·  **Lesson handle:** A decision dossier recommending for-or-against federation for a realistic product, comparing it against modular-monolith and build-time composition on integration cost, runtime risk, and deploy independence, with explicit adopt and unwind triggers.

---

## Intuition

Picture two islands connected by a toll bridge. Each island is a sovereign territory: its own government, its own laws, its own schedule. The toll bridge makes sense — it is the only way for residents to cross, and neither island wants to be annexed by the other. You pay the toll because the alternative is no crossing at all.

Now picture a single island that someone has drawn a dotted line down the middle of. The residents on the left side and the right side share the same government, the same laws, the same water supply. Someone — maybe inspired by the architecture of the real bridge they admired — has decided to build a toll bridge across that dotted line. Residents now queue up and pay every time they walk to the other side of their own yard. The bridge required permits, engineers, ongoing maintenance. Every morning, someone from the left side has to negotiate with the bridge authority before they can deliver a package to the right side's porch. The bridge is magnificent. The bridge is a disaster.

Module Federation is the toll bridge. It is an extraordinary piece of engineering — a genuine solution to a genuine problem. But the problem it solves is specifically the problem of two independently governed islands that need a crossing. If you do not have two independently governed islands, you have built a toll bridge to your own backyard, and you will pay the toll every single day.

The architecture patterns that come before federation — a well-organized monolith, a monorepo with shared packages, build-time composition — are not inferior versions of federation. They are the right tool for the job when the job does not involve sovereign islands. They give you most of the modularity benefits at a fraction of the operational cost, with none of the runtime risk.

This lesson is about developing the judgment to tell the difference: when the org structure genuinely demands islands, and when it does not. It is also about what to do when you adopted federation prematurely and need to unwind it without setting everything on fire.

---

## What's Actually Happening

### The Tax, Named Explicitly

Federation is not free. Before you can decide whether it is worth it, you have to look the cost in the eye and refuse to blink. The tax has five line items.

**Shared-dependency coordination across teams.** Every team that exposes or consumes a remote is party to a shared version range contract for every entry in the `shared` config. When Team A wants to upgrade React from 18.x to 19.x, they cannot just upgrade. They have to coordinate with every other team consuming or exposing remotes on that share scope, verify that version negotiation will land on a mutually acceptable instance (rung 3), and confirm that the new version does not break any existing consumer. In a monorepo with build-time imports, you bump a `package.json`, run the tests, fix what breaks, ship. In a federated system, the same operation is a multi-team negotiation that touches deployment schedules. The very thing federation was supposed to remove — release coupling — reasserts itself at the dependency layer.

**Integration testing against deploy skew.** In a normal application, the code you test is the code you ship. In a federated system, the code you test in CI is the host at version N consuming remotes also at version N. The code running in production tomorrow might be the host at version N+1 consuming a remote that is still at version N because that team's deploy is delayed, or the host at version N consuming a remote at version N+1 because that team deployed first. This is deploy skew (rung 9), and it creates a class of bugs that are invisible in CI and only appear in production. Testing for this requires contract testing infrastructure — either synthetic monitoring that probes the live deployed remotes, or a staging environment that genuinely mixes versions. That infrastructure takes time to build and time to maintain.

**Observability plumbing for attribution.** When something breaks in a federated system, a stack trace may cross three teams' code. Without deliberate instrumentation — tagging errors with the remote name and version (rung 8), shipping sourcemaps from each remote's build, propagating build IDs through the error reporter — you will stare at a minified stack trace with no idea whose code threw it or which deployed version is at fault. Setting up that plumbing correctly is not complex, but it is work that does not exist in a monolith.

**Version-negotiation subtlety.** The share scope negotiation algorithm (rungs 3 and 4) is correct, but it is not obvious. `singleton: true` with `requiredVersion` that is satisfied by two installed versions picks one. `strictVersion: true` hard-fails when the negotiated version does not match. Eager sharing changes the timing semantics. The `bootstrap` split pattern is mandatory for async boundaries but easy to omit. Each of these is a subtle footgun. An engineer who does not understand the full negotiation model (rung 4) will write a config that appears to work locally — because local dev runs a single version — and breaks in production when two teams ship different minor versions. The cost is not just debugging time; it is the standing cognitive load of every engineer who touches the shared config needing to understand the rules.

**The standing cost of a multi-team contract.** Every exposed module is a public API contract. Changing a prop name, moving a file, renaming an export — any of these is a breaking change that must be versioned and communicated (rung 8). A monolith changes the same thing in one PR and the TypeScript compiler catches every consumer. A federated system requires a deprecation cycle, cross-team communication, and a contract-versioning policy. Without governance, the contract rots silently: teams change exports they think are internal and discover three months later that another team's remote was consuming them.

### What the Tax Buys

One thing. Exactly one thing of genuine value.

**Independent deployability across organizational boundaries.**

That is it. The ability for Team A to deploy their remote at any time, without coordinating with Team B, without merging to a shared branch, without waiting for a shared release train. Each team is the sole owner of their artifact's deploy lifecycle.

This is a real and valuable thing. In large organizations, shared deploy cadences are a genuine bottleneck. Teams waiting on each other to ship, engineers blocked because an unrelated team's change introduced a regression on a shared branch, product managers negotiating about which features can make the next release window — these are real costs that federation can genuinely eliminate.

But notice what the payoff requires: it requires that the teams actually need to deploy independently. It requires that the boundary between Team A and Team B is a real, durable organizational boundary — not a temporary project division, not a notional team split, not an aspirational "we might have separate teams someday." The payoff is proportional to the friction it replaces. If the teams already coordinate happily on a monorepo, federation replaces low-friction coordination with a distributed-systems tax and buys no meaningful independence in return.

### The Honest Default

Before federation, the honest default is one of two things, depending on your team size and codebase structure.

**A modular monolith** is a single deployable artifact that is internally organized with strict module boundaries — clear public API surfaces, enforced dependency rules (tools like `eslint-plugin-import` or `nx`'s project boundaries enforce this statically), and a domain structure that would make a future split possible without rewrites. It co-deploys everything, but the internal structure is disciplined enough that teams can own their domains cleanly. You get the organizational clarity of boundaries without the runtime cost of crossing them over a network. The tests run against a single artifact. The TypeScript compiler catches every broken contract. Deploy is one step.

**Build-time composition via a shared component package** — often a monorepo where application teams consume a shared UI library through npm-style package imports — is another strong option for the case where teams genuinely own different surfaces but share design-system components. Each team publishes a versioned artifact; consumers upgrade on their own schedule by bumping a dependency. The integration happens at build time, not at runtime in the browser. You get versioned contracts, independent schedules, and a clear public API, with zero runtime risk and no share-scope negotiation.

Neither of these is a compromise. They are the correct architecture for the majority of frontend systems. Federation is the specialized tool for the minority of cases where the org structure genuinely creates islands.

### The Alternatives Compared on Three Axes

It helps to be explicit. The three axes that matter for this decision:

- **Integration cost**: the effort to wire pieces together, keep contracts current, and test the integrated system
- **Runtime risk**: the surface area for things to break in production that cannot be caught in CI
- **Deploy independence**: how freely each team can ship without coordinating with other teams

**Build-time package composition (npm/monorepo shared-library model)**
Integration cost is low-to-medium. Bumping a package version is the integration point; the build catches breaks. Contract changes are TypeScript errors. The operational overhead is publishing packages (trivial with a monorepo + Nx or Turborepo). Runtime risk is minimal — the integrated artifact is tested as a whole before it ships. Deploy independence is medium — teams can ship their own applications independently, but consuming a new shared package version requires a build and deploy of the consuming app. If the goal is "ship a new button variant without rebuilding the host app," this model does not achieve it. If the goal is "teams own their own app surfaces and share a design system," this model works perfectly.

**Modular monolith**
Integration cost is the lowest of all — you are working in a single codebase with a single compiler and a single test run. Conway's Law is the primary risk: without discipline, the module boundaries erode and you end up with a big ball of mud rather than a modular monolith. Runtime risk is essentially zero; there is one artifact. Deploy independence is zero — all teams ship together. This is the right trade-off when the teams are small, closely coordinating, or when the product is not yet mature enough to know where the real boundaries are.

**Iframes**
Iframes deliver genuine runtime isolation — the embedded document is a completely separate browsing context, immune to JavaScript errors and style conflicts in the host. The integration cost is high: communication requires `postMessage`, shared authentication is awkward, deep-linking is painful, and UX polish across the frame boundary (focus management, scroll, modals that need to escape the frame) requires ongoing work. Runtime risk for the host is low (a crashed iframe does not crash the host), but the user experience risk is real — iframes are notoriously difficult to make feel native. Deploy independence is complete — each iframe target is its own deploy. Iframes are underrated for true third-party widget embedding but are a poor fit for first-party application composition where UX coherence matters.

**Web components**
Web components offer a browser-native component model with strong encapsulation via the Shadow DOM. They can be consumed by any framework, which makes them appealing for truly cross-framework sharing. Integration cost is medium — authoring good web components is not trivial, and interoperability with framework state management requires explicit bridging. Runtime risk is low if the components are well-encapsulated, but styling leakage and the Shadow DOM's CSS isolation tradeoffs require care. Deploy independence is similar to the npm-package model: you can publish a new version of a web component package, but consumers need to adopt it. They do not get the "host fetches the latest at runtime" behavior of federation without additional infrastructure.

**Module Federation**
Integration cost is high — the shared config, the async boundary, the contract versioning policy, the observability plumbing, the deploy-skew testing all add up. Runtime risk is the highest of the group — a slow or failing network, a version-negotiation miss, a stale remoteEntry, a CORS misconfiguration — all of these are live production failure modes that do not exist in build-time models. Deploy independence is the highest of the group — a remote team can ship a new version of their remote to their CDN and it is live in the host without the host doing anything. This is the payoff, and it is real. The question is whether your org needs it badly enough to absorb the cost and risk.

### Trigger Conditions: When Federation Earns Its Cost

State these in advance, in writing, before you start the federation migration. If you cannot articulate a clear match to at least one of these conditions, do not federate.

**Condition 1: Multiple teams are genuinely blocked on a shared deploy cadence.** Not "sometimes inconvenient." Blocked. Teams miss release windows because they are waiting for other teams. Hotfixes are delayed because they require a shared build. Org leadership is escalating about velocity. This is the primary signal.

**Condition 2: Product surfaces must version independently.** A checkout flow embedded in a partner's host app that the partner cannot redeploy. A micro-frontend shell that hosts remotes owned by business units with different release schedules. A widget marketplace where third-party teams ship into a host they do not control. These are cases where the organizational boundary is not just real but externally imposed.

**Condition 3: Acquired or legacy applications that cannot feasibly be merged.** A company acquires a product team running a different stack. Rewriting it into the main monolith is a year of work. Federation lets both apps continue existing and share only the surfaces that genuinely need to be shared, as a bridge toward eventual consolidation or as a permanent integration point.

**Condition 4: Compliance or security isolation requirements.** Rare in practice, but real: a payment widget that must be isolated by contractual or regulatory requirement from the host's JavaScript environment. (In this case, an iframe may actually be more appropriate.)

If none of these conditions is true, the honest answer is: start with a modular monolith or build-time composition, and set explicit trigger conditions that would prompt a revisit.

```mermaid
flowchart TD
    A["Any trigger condition true?<br/>(blocked cadence, independent versioning,<br/>unmergeable acquisition, compliance isolation)"] -->|No| B["Modular monolith or<br/>build-time composition"]
    A -->|Yes| C{"Does the org boundary<br/>match the proposed federation boundary?<br/>(Conway's Law check)"}
    C -->|No — same team/manager/standup| B
    C -->|Yes — genuinely separate orgs| D["Federation, with governance:<br/>shared-range owner, versioned contracts,<br/>deploy-skew testing, quarterly retro"]
```
*The trigger-condition check and the Conway's Law check are both required — a real trigger with a fake boundary still says no.*

### Conway's Law: The Architecture Must Match the Org

Conway's Law — the observation that systems tend to mirror the communication structures of the organizations that build them — is not a suggestion. It is an architectural force. If you federate a frontend but the teams still share a sprint, a deploy pipeline, a shared Slack channel for breaking-change announcements, and a weekly cross-team sync to coordinate releases, you have not created organizational independence. You have created the paperwork of organizational independence while the reality remains tightly coupled. The federation infrastructure adds cost and risk; it buys nothing, because the coordination overhead it was supposed to eliminate is still present.

The flip side is also true and often overlooked: if your organization genuinely has separate teams with separate roadmaps, separate deploy schedules, and separate product accountability, a monolith will be a constant source of friction even if it is technically well-organized. Conway's Law will reassert itself through merge conflicts, slow code review queues, and release-train negotiations. In that org structure, federation earns its cost.

This means the architecture decision is fundamentally downstream of the org decision. Decide how the teams are actually structured — not how you wish they were structured, not how they will be structured after "the reorg next quarter." Then pick the architecture that matches reality.

### Unwind Signals: When to Migrate Off Federation

Premature federation is not a one-time mistake that you live with forever. It is a mistake you can correct, but only if you recognize it. Watch for these signals.

**Chronic version-drift fire drills.** Every quarter, the React version gap between remotes has widened to the point where someone needs to spend a week coordinating upgrades across teams. The shared-dependency coordination that was supposed to be a minor overhead has become a recurring major incident. This is not a sign that you need better governance — it is a sign that the teams are too tightly coupled for federation to be a net positive. The coupling that federation was supposed to dissolve has reasserted itself at the shared-dependency layer.

**Integration bugs that only appear in production.** Your CI passes consistently. Your staging environment finds very little. But every few weeks, production users experience something that turns out to be a deploy-skew interaction between a freshly shipped remote and a slightly stale host. The observability plumbing is not catching it early enough because the failure mode is too subtle or too environment-specific. This is the runtime risk of federation materializing. At some point the expected cost of these incidents exceeds the value of independent deployability.

**A shared-dependency upgrade that forces lockstep movement.** This is the sharpest irony: the very coupling that federation was supposed to remove has reappeared. A major version of a shared dependency — a router, a state management library, a component framework — cannot be upgraded in one remote without breaking the version negotiation for others. All teams must coordinate, must align on a timeline, must test together before anyone ships. You are back to a shared release train, but with more infrastructure and more failure modes. This is the clearest signal of premature federation: you have all the cost and none of the payoff.

**The organizational boundary has dissolved.** The two teams that needed independent deploy cadences have merged, or the acquired product has been fully integrated into the host team's codebase. The reason federation was adopted is no longer true. But the federation infrastructure remains, adding cost and complexity to a codebase that would be better served by a modular monolith.

When one or more of these signals is present, seriously evaluate consolidating remotes back into the host. The migration path is: make the remote's exposed modules into internal modules in the host, remove the remote entry from the `remotes` config, convert the dynamic imports to static imports, and delete the remote's build infrastructure. This is uncomfortable work, but it is bounded and survivable. Carrying premature federation forward indefinitely is neither.

### Governance That Keeps an Adopted Federation From Rotting

If you have assessed your situation honestly, matched a trigger condition, and decided that federation is genuinely the right call, the work is not done. Federation without governance decays. The shared ranges drift, the exposed contracts change without announcement, the deploy-skew testing falls behind, and within a year you have a system that is worse than the monolith you started with.

The minimum viable governance for a federated system has four components.

**Ownership of shared version ranges.** Someone — a platform team, a tech lead council, a designated architect — is accountable for the shared config. When a team wants to change a version range in `shared`, there is a process: they propose it, the owner evaluates the impact across all consumers, a coordinated upgrade plan is produced. This does not need to be bureaucratic; it can be a single Slack channel with a lightweight RFC format. But the accountability must exist or the config will be edited by whoever needs to ship this week, with no consideration for anyone else.

**Versioned and deprecated exposed contracts.** Every entry in `exposes` is a public API. When the interface of an exposed module changes, there is a process: the old interface is deprecated with a sunset date, the new interface is shipped alongside it, consuming teams are notified, the old interface is removed after the sunset date. This mirrors the discipline you would apply to a published npm package, because an exposed module is functionally equivalent to one. Without this discipline, breaking changes will be shipped silently, and the consuming team will discover them in production.

**Deploy-skew testing in the integration environment.** At minimum: a staging environment that runs the real deployed remotes (not build-time copies), with synthetic monitoring that exercises the critical paths. Ideally: contract tests that verify the host's expected remote interface against the remote's actual exposed interface, run on every deploy of either party. The investment required here scales with the number of remotes and the criticality of the integration paths. Skimping on this is how deploy-skew bugs reach production.

**A regular retrospective on the federation decision itself.** Quarterly is a good cadence. Ask: are the trigger conditions still true? Are the unwind signals present? Is the governance holding? Is the team still paying a federation tax that is producing a positive return? The decision to federate is not permanent. It should be revisited with the same rigor as any other architectural commitment.

### Sequencing an Adoption (or a Migration Off)

**Adopting federation incrementally.** The safest path is: start with a modular monolith, organized with clear domain boundaries. When a genuine organizational boundary appears — a new team with a separate deploy cadence, an acquired product, an external partnership — extract that domain into a remote. Extract only that domain. Run the rest as a host that imports the new remote. Validate that the governance model works for two parties before expanding. Add remotes only when additional genuine organizational boundaries appear.

This approach means you are never more federated than your org structure requires. It also means you build the federation infrastructure incrementally, discovering the operational costs in small doses rather than all at once.

**Migrating off federation.** If you have inherited a premature or rotting federation, the consolidation sequence is: identify which remotes correspond to genuine organizational boundaries and which do not. For the ones that do not, consolidate first — move their exposed modules into the host, remove them from the `remotes` config, convert imports. Work from the lowest-value remotes first. This preserves the highest-value federation while reducing the overall tax. If all remotes are being consolidated, the final step is deleting the `ModuleFederationPlugin` config entirely and restoring a clean monolithic build.

The consolidation work is surprisingly survivable. The toughest part is usually cultural — teams that have become accustomed to owning their own remote artifact feel like they are losing autonomy. Having the data (the unwind signals) makes the conversation easier. The goal is not a monolith for its own sake; it is the right architecture for the current org structure.

---

## The Workflow (Copy This)

This is the workflow for producing the decision dossier artifact. Run it for any product where federation is being considered or has already been adopted.

**Step 1: Describe the product and team topology.**
Write one paragraph on what the product is and who owns what. How many teams? Do they share a sprint and deploy pipeline, or operate on separate schedules? Are there external parties (partners, acquired teams, third-party integrators) involved? Be honest about the current reality, not the aspirational org chart.

**Step 2: State the trigger condition check.**
Go through the four trigger conditions (blocked deploy cadence, independently-versioned surfaces, acquired/legacy apps, compliance isolation) one by one. For each: is it currently true? Would it be true in the next six months with high confidence, or is it speculative? Mark each as TRUE / FALSE / SPECULATIVE.

**Step 3: Score the alternatives on the three axes.**
Fill out the comparison table (see artifact below) for your specific situation. The scores should reflect your team's actual operational capacity — a small team with no platform engineering experience scores federation's integration cost higher than a team with existing CDN infrastructure and contract testing tooling.

**Step 4: Write the recommendation.**
Based on Steps 1-3, state the recommended architecture clearly. If the recommendation is "not federation," name the alternative and state what would need to change for federation to become the right answer. If the recommendation is "federation," state which trigger condition justifies it.

**Step 5: If recommending federation — list the adopt triggers.**
Adopt triggers are the conditions that must be true before a new remote is extracted. Example: "A team with a separate deploy cadence exists AND the surface area is large enough to justify a separate build." These triggers exist so that future engineers do not add remotes for convenience and erode the governance model.

**Step 6: List the unwind signals.**
Unwind signals are the observable conditions that should prompt a re-evaluation. Name them specifically for your product. Example: "Quarterly shared-dep upgrade takes more than X person-days of coordination across teams."

**Step 7: If adopting federation — write the governance plan.**
Name the owner of shared version ranges. Name the exposed-contract versioning process. Name the deploy-skew testing strategy. Name the retrospective cadence. Keep it short enough to fit on one page; if it does not fit on one page, it will not be followed.

---

## Produce the Artifact

The decision dossier. Copy this template, fill it in for your product, and share it with the team before any federation work begins (or continues).

```markdown
# Federation Decision Dossier
**Product:** [name]
**Date:** [date]
**Author:** [name]
**Reviewers:** [names]

---

## 1. Team Topology

[One paragraph: teams, ownership, deploy cadences, external parties.]

---

## 2. Trigger Condition Check

| Condition | Status | Notes |
|---|---|---|
| Teams blocked on shared deploy cadence | TRUE / FALSE / SPECULATIVE | |
| Surfaces must version independently | TRUE / FALSE / SPECULATIVE | |
| Acquired / legacy apps cannot be merged | TRUE / FALSE / SPECULATIVE | |
| Compliance / security isolation required | TRUE / FALSE / SPECULATIVE | |

**Trigger conditions met:** [count] / 4

---

## 3. Architecture Comparison

| Option | Integration Cost | Runtime Risk | Deploy Independence | Notes |
|---|---|---|---|---|
| Modular monolith | Low | Very Low | None | |
| Build-time package composition | Low–Medium | Very Low | Medium | |
| iframes | High | Low (host) | High | |
| Web components | Medium | Low | Medium | |
| Module Federation | High | High | High | |

*Scores calibrated to this product's team capacity and operational context.*

---

## 4. Recommendation

**Recommended architecture:** [name]

**Justification:** [2–4 sentences connecting the trigger condition check and comparison scores to the recommendation]

**What would change this recommendation:** [specific conditions that would prompt a revisit]

---

## 5. Adopt Triggers (if recommending non-federation)

Federation should be adopted when ALL of the following are true:

- [ ] [Trigger 1]
- [ ] [Trigger 2]
- [ ] [Trigger 3]

---

## 6. Unwind Signals (if federation is adopted)

Re-evaluate federation if any of the following occur:

- [ ] [Signal 1: e.g., shared-dep upgrade coordination > X person-days per quarter]
- [ ] [Signal 2: e.g., deploy-skew integration bugs in production > Y incidents per quarter]
- [ ] [Signal 3: e.g., organizational boundary that justified a remote dissolves]
- [ ] [Signal 4: e.g., all teams blocked on a single remote's version for more than Z sprints]

---

## 7. Governance Plan (if adopting federation)

**Owner of shared version ranges:** [name / team]
**Exposed-contract versioning process:** [brief description]
**Deploy-skew testing strategy:** [brief description — staging env, contract tests, synthetic monitoring]
**Retrospective cadence:** [quarterly / per-half / etc.]
**New-remote adoption criteria:** [restate adopt triggers]
```

---

## Pitfalls

**Pitfall 1: Adopting federation for resume or trend reasons.**
The tell: the justification for federation is "it's the modern approach" or "everyone is doing micro-frontends" rather than a specific, named trigger condition. The team is more excited about the architecture than about the problem it solves. Federation blog posts are cited; the org chart is not.
Fix: require a written trigger condition check (as in the dossier above) before any federation work begins. If no trigger condition is met, the work does not start. If someone cannot articulate which specific organizational problem federation solves for this product, that is the answer.

**Pitfall 2: Ignoring Conway's Law.**
The tell: the federation boundary does not map to a real organizational boundary. Two engineers on the same team own the host and the remote. The teams that own different remotes still coordinate on every deploy. The "team separation" exists on a slide deck from a reorg six months ago that never materialized.
Fix: draw the proposed federation boundary on an org chart, not an architecture diagram. If the same manager owns both sides of the boundary, or if the teams sit in daily standups together, the boundary is not real enough to justify federation's cost. Match the architecture to the org reality, not the aspiration.

**Pitfall 3: "We might split teams someday" as justification.**
The tell: the decision is phrased as future-proofing. "When we hire more engineers, we'll want independent deployability." "If we ever get acquired, we'll need this flexibility." These are speculative, unbounded hedges. The cost of federation is paid today and every day after. The speculative payoff may never arrive.
Fix: treat "we might split teams" the same way you treat "we might need to scale to a billion users" — acknowledge it, document it as a trigger condition for a future decision, and do not pay the infrastructure cost until the condition is actually true. Build the modular monolith with clean domain boundaries, which makes a future federation extraction straightforward when the org change actually happens.

**Pitfall 4: No governance, so shared ranges rot.**
The tell: the `shared` config has accrued version ranges that nobody fully understands. Some entries have `requiredVersion` from three years ago that no longer reflects what any team is actually shipping. Two remotes specify different acceptable ranges for the same library and nobody knows which one wins. Engineers edit the shared config to unblock their own work without consulting anyone.
Fix: assign explicit ownership of the shared config on day one of federation adoption. Make changes to it a pull-request-with-review operation, not a one-engineer edit. The governance plan in the dossier should name this owner and this process. Without it, the shared config becomes a liability rather than a coordination mechanism.

**Pitfall 5: Never revisiting a premature adoption.**
The tell: the federation infrastructure is treated as permanent. Nobody asks whether the trigger conditions are still true. The unwind signals are accumulating — coordination overhead is high, deploy-skew bugs are recurring — but the response is to add more tooling rather than to question the architecture. "We can't go back now" is the explanation, even though the consolidation path is actually bounded and survivable.
Fix: put the retrospective on the calendar at the time of adoption, not after problems appear. Make "is this still the right architecture?" a regular agenda item, not an emergency question. The decision to federate is not permanent. Architectural commitments that cannot be revisited are liabilities.

**Pitfall 6: Conflating code modularity with deploy independence.**
The tell: the argument for federation is that it "forces good module boundaries" or "makes teams think about their public API." These are real benefits — but they do not require runtime composition. A well-organized monorepo with strict lint rules enforcing module boundaries achieves the same modularity benefit at build time, with no runtime risk and no share-scope negotiation.
Fix: distinguish clearly between two separate goals. Code modularity is cheap — it is a matter of file structure, import discipline, and static analysis. Deploy independence is expensive — it requires runtime composition, shared-dep coordination, contract versioning, and observability plumbing. If the goal is code modularity, use code modularity tools. Only reach for federation when the goal is deploy independence across a real organizational boundary.

---

## Terms Used

**Module Federation**: A Webpack 5 (and now Rspack/Vite) feature allowing one built JavaScript application (a remote) to expose modules that another built application (a host) can load and execute at runtime, without the host being rebuilt.

**host**: The application that consumes exposed modules from one or more remotes at runtime. The host declares a `remotes` config listing where to find each remote's container.

**remote**: The application that builds and publishes a `remoteEntry` and declares an `exposes` config listing which of its modules are available for other applications to consume.

**remoteEntry**: The manifest file emitted by a remote's build that the host fetches at runtime to discover available modules and their chunk URLs.

**exposes**: The `ModuleFederationPlugin` config key on a remote that lists which internal modules are made available for external consumption, mapped to public-facing import keys.

**remotes**: The `ModuleFederationPlugin` config key on a host that lists the known remotes by name and URL, so the host knows where to fetch each remote's `remoteEntry`.

**shared**: The `ModuleFederationPlugin` config key on both host and remote that declares which npm dependencies should be negotiated at runtime to produce a single shared instance rather than loading duplicates.

**share scope**: The runtime registry where all loaded Module Federation containers register their available shared module versions and negotiate which version each consumer gets.

**singleton**: A `shared` config option (`singleton: true`) that instructs the share scope to use only one instance of a dependency across all consumers, rather than loading multiple versions.

**requiredVersion**: A `shared` config option specifying the semver range that a consumer declares as acceptable for a given shared dependency; used during version negotiation to determine compatibility.

**strictVersion**: A `shared` config option that causes a hard runtime error if the negotiated shared version does not satisfy the consumer's `requiredVersion`, rather than falling back silently.

**version negotiation**: The runtime process by which the share scope selects which installed version of a shared dependency to use, balancing `requiredVersion` constraints across all registered consumers.

**eager sharing**: A `shared` config mode where the shared dependency is included in the initial chunk rather than being loaded lazily, allowing synchronous access but increasing initial bundle size.

**lazy sharing**: The default `shared` config mode where shared dependencies are loaded on demand, requiring the async boundary (`bootstrap` split) pattern for entry points.

**bootstrap split**: The pattern of moving application startup code into a `bootstrap.js` file dynamically imported from `index.js`, required to allow Module Federation to perform lazy share-scope initialization before any module code runs.

**async boundary**: The point in a federated application where a dynamic `import()` call crosses from the host's synchronous execution context into a lazily-loaded module, allowing the runtime to initialize sharing before code runs.

**ModuleFederationPlugin**: The Webpack 5 plugin that implements Module Federation, accepting the `name`, `filename`, `exposes`, `remotes`, and `shared` configuration.

**MF2 runtime**: The Module Federation 2.0 runtime API, introduced to provide programmatic control over remote registration (`registerRemotes`), loading (`loadRemote`), and lifecycle hooks (runtime plugins), decoupling the federation runtime from the Webpack build.

**manifest**: In MF2, a JSON file emitted alongside the `remoteEntry` that describes available modules, their versions, and chunk metadata, enabling richer runtime decisions about which remote version to load.

**runtime plugin**: In MF2, a lifecycle hook mechanism allowing custom logic to intercept and modify remote loading, sharing, and error handling at runtime.

**loadRemote**: The MF2 API for programmatically loading a module from a registered remote at runtime, returning a promise that resolves to the module's exports.

**registerRemotes**: The MF2 API for dynamically registering remote entries (name + URL) at runtime, enabling the host to defer remote discovery until runtime config or an API call provides the URLs.

**dynamic remote**: A remote whose URL is not known at host build time but is resolved at runtime from environment config, an API call, or a feature flag system.

**static remote**: A remote whose URL is hardcoded in the host's `remotes` config at build time.

**build-time composition**: The pattern of assembling an application from its constituent parts at build time — via imports, npm packages, or monorepo workspace references — producing a single deployable artifact. Contrast with runtime composition.

**runtime composition**: The pattern of assembling application parts in the browser at runtime, where the host fetches and executes remote code after the initial page load. Module Federation implements this pattern.

**modular monolith**: A single deployable application organized internally with strict domain boundaries, enforced module interfaces, and clear ownership — achieving code modularity without runtime composition.

**independent deployability**: The ability for a team to ship a new version of their artifact to production without coordinating the timing with any other team's deploy. The primary value proposition of Module Federation.

**deploy skew**: The condition where the host and one or more remotes are running different versions in production simultaneously, because they were deployed at different times. A class of integration bugs unique to federated systems.

**contract versioning**: The practice of explicitly versioning the public interface of an exposed module, maintaining backwards compatibility or communicating breaking changes with deprecation cycles, analogous to versioning an npm package's public API.

**exposed contract**: The public API surface of a remote's exposed module — its exported function signatures, component props, and module structure — as consumed by host applications.

**breaking change**: A change to an exposed contract that makes it incompatible with existing consumers — removing an export, changing a prop type, renaming a module — requiring coordinated adoption across teams.

**shared-version drift**: The gradual divergence of shared dependency version ranges across remotes over time, producing an increasingly complex version negotiation landscape and increasing the risk of negotiation failures.

**stale remoteEntry**: A cached `remoteEntry` file that no longer corresponds to the latest deployed version of a remote, causing the host to load outdated module references or request chunk URLs that no longer exist.

**content-addressed chunk**: A JavaScript chunk whose filename includes a hash of its content, making it immutable and safely cacheable indefinitely. When content changes, the hash changes and a new URL is produced.

**immutable deploy**: A deployment strategy where each version of an artifact is published at a stable, permanent URL (typically content-addressed), so that consumers loading a specific version always get the same code regardless of when they load it.

**cache invalidation**: The process of ensuring that clients stop serving a cached version of a resource and fetch an updated one. In federation, managing cache invalidation for the `remoteEntry` (which must be fresh) versus chunks (which can be immutable) requires different cache headers.

**chunk 404**: A runtime error where the host or remote attempts to load a JavaScript chunk whose URL no longer exists, typically because a new deploy replaced the content-addressed chunks and the old `remoteEntry` references are now stale.

**CORS**: Cross-Origin Resource Sharing — the browser security mechanism that restricts which origins can load resources from a given server. Remote assets served from a different origin than the host must include appropriate `Access-Control-Allow-Origin` headers, or the host will fail to load them.

**error boundary**: A React component that catches JavaScript errors in its child tree and renders a fallback UI, preventing a single component failure from propagating and crashing the entire application.

**suspense**: A React mechanism for declaratively specifying loading states while asynchronous data or components are being resolved, typically used in federation to handle the async nature of remote imports.

**fallback**: The UI rendered by an error boundary or Suspense when the primary content has failed or is loading. A well-designed fallback preserves as much host functionality as possible and clearly communicates the failure to the user.

**blast radius**: The scope of a failure — which parts of the application or user experience are affected. In federation, the blast radius of a remote failure can be contained to one surface by a well-placed error boundary, or can expand to the entire host if boundaries are absent.

**Conway's Law**: The observation that organizations tend to design systems that mirror their own communication structures. Relevant to federation architecture: the federation topology should reflect the actual org topology, or the architecture will fight the org.

**team topology**: The structure of how engineering teams are organized, what they own, how they communicate, and what their deploy cadences are. The primary input to the federation architecture decision.

**npm package**: A versioned artifact published to an npm-compatible registry, consumed by other projects via `package.json` dependencies. A build-time composition primitive, in contrast to the runtime composition of Module Federation.

**iframe**: An HTML element that embeds a separate browsing context (a separate HTML document) inside a host page. Provides strong runtime isolation but high UX integration cost.

**web component**: A suite of browser-native APIs (Custom Elements, Shadow DOM, HTML Templates) enabling encapsulated, reusable components consumable by any framework. A potential alternative to federation for cross-framework sharing.

**monorepo**: A single version-controlled repository containing multiple related packages or applications, enabling build-time composition with shared tooling and unified versioning. Often the right alternative to federation for co-owned codebases.

**governance**: The explicit policies, ownership assignments, and processes that maintain a federated system's health over time — including shared version range ownership, contract versioning, deploy-skew testing, and regular architectural retrospectives.

**trigger condition**: A specific, observable, pre-agreed organizational or technical condition that justifies adopting federation. Should be documented in advance and verified before adoption, not assumed.

**unwind signal**: A specific, observable condition that indicates a federated system is no longer producing a net positive return and should be evaluated for consolidation back into a modular monolith.

**distributed system**: A system whose components run on multiple independent processes or hosts, communicating over a network. Module Federation makes a frontend application a distributed system in miniature — with all the attendant failure modes of network latency, partial availability, and version skew.

**public API contract**: The explicit, versioned interface between a remote's exposed modules and their host consumers. Must be treated with the same discipline as an API between microservices.

**Invalid hook call**: A React runtime error thrown when React hooks are called from a component that is using a different React instance than the one that rendered its ancestors. The classic symptom of a missing `singleton: true` on the `react` shared dependency in a federated system.

**TTFB**: Time to First Byte — the elapsed time from a navigation request to when the browser receives the first byte of the response. Used as a performance indicator in SSR and CDN discussions.

**SSR**: Server-Side Rendering — the pattern of rendering a React (or other framework) application on the server and sending HTML to the client, improving TTFB and SEO. Creates additional complexity in federation due to the need for separate server and browser share scopes.

**feature flag**: A runtime configuration switch that enables or disables a feature for a subset of users. In dynamic federation, feature flags can be used to control which remote version is loaded for which users, enabling gradual rollouts.

---

## Going Deeper

This is the capstone rung. It does not point forward to a rung 11 because there is no rung 11 — this is the architect's judgment seat, where everything from the ladder converges. The "going deeper" here is synthesis: returning to the earlier rungs with the perspective of this one.

**Read (synthesis by rung):**
- Rung 3 (shared singletons) and Rung 4 (version negotiation): These are where the "shared-dependency coordination across teams" line item of the tax lives in code. Understanding them deeply gives you the ability to evaluate whether your team has the operational discipline to manage the shared config over time.
- Rung 5 (dynamic remotes) and Rung 9 (deployment topology): These are where independent deployability actually gets implemented. The complexity here is the practical face of the payoff. If implementing these feels like a disproportionate amount of infrastructure for your team size and product maturity, that is signal.
- Rung 7 (failure modes) and Rung 8 (observability): These are where the runtime risk lives. Before adopting federation, read these rungs and honestly ask: do we have the operational capacity to instrument and recover from these failure modes? If the answer is no, the architecture is ahead of the team's operational maturity.

**Practice:**
- Take a real product you work on or know well. Fill out the decision dossier template with honest scores. If you are already in a federated system, fill out the unwind signals section and assess whether any are currently true.
- Find a federated open-source codebase (many exist as reference implementations). Read its `shared` config and its error boundary structure. Would you score its governance as adequate? What would you change?
- Write the governance plan for a hypothetical two-team federation. Include: owner of shared config, contract versioning process, deploy-skew testing strategy, retrospective cadence. Keep it to one page. If you cannot keep it to one page, simplify the governance model until you can — a governance model nobody can hold in their head will not be followed.

**Bridge (capstone synthesis):**
There is no rung 12 to bridge to. This rung is the bridge in the other direction — back down through the whole ladder, now with the question "was all of this necessary?" The engineer who can answer that question with honest analysis, backed by a decision dossier rather than a gut feeling or a trend-following impulse, is the engineer whose architectural decisions age well. The ladder taught you how federation works. This rung teaches you when to build it, when to hold off, and when to take it apart. That judgment is the whole point.
