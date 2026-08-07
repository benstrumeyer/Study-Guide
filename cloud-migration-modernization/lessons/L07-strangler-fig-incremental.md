# The strangler fig and incremental modernization

> Modernizing a system you are not allowed to stop: build a facade, extract one seam at a time behind it, and accept that the messy in-between state is where you'll spend most of your project.

**Tier:** Advanced
**Lesson handle:** `L07-strangler-fig-incremental`

## TL;DR

- A strangler fig migration puts a routing facade in front of a monolith, then moves capabilities behind it one at a time — old and new run concurrently, indefinitely, until the old system has nothing left to do.
- The facade can be a reverse proxy, Azure Application Gateway, Azure Front Door, or an in-process router inside the monolith itself — pick the cheapest one that can make the routing decision you actually need (path, header, tenant, cohort).
- The whole strategy lives or dies on seam selection: a seam is a bounded capability with its own narrow data footprint and one clear owner. Pick a seam with shared writes across a shared database and you've built a distributed monolith, not a migration.
- The overlap period — old and new both live, both correct — is not a brief transitional inconvenience. It is often the longest and most complex phase of the whole program, more complex than either the before or after state, and you should plan and staff for that, not apologize for it.
- Feature flags and progressive rollout (5% → 25% → 100%, by cohort or tenant) are the actual control surface of a strangler migration — the facade routes, but flags decide who is exposed and how fast you can back out.
- The two career-limiting failure modes are the facade that quietly becomes permanent infrastructure nobody funded, and the migration that runs out of political capital around the 60% mark, leaving a portfolio that is worse than either extreme.
- Know when to stop: if the remaining piece of the old system is stable, cheap to run, and rarely touched, migrating it further is a hobby, not a business case.
- Sequence seams so the first one is a genuine, visible win — it funds the political capital for the rest, and political capital matters here more than the technical difficulty of the seam itself.

## Intuition

A strangler fig is a real plant, and the metaphor (coined by Martin Fowler in 2004) is exact, not decorative. The seed lands in the crown of a host tree — a bird drops it in a fork of the branches. The fig sends roots down the outside of the trunk, one at a time, wrapping the host without displacing it yet. Each root thickens on its own schedule. There is a long period — often the longest period in the tree's life — where the host is still fully alive, structurally sound, doing all the work it always did, and completely encased in a living lattice that is slowly taking over its job. Eventually enough roots have fused into a self-supporting trunk that the original tree, now hollow and unnecessary, can rot away inside the fig's shell and the fig keeps standing without it.

Nobody kills the host tree on day one. That's the entire point, and it's the entire point of the pattern named after it. You are migrating a system that a business currently depends on for revenue, compliance reporting, or client trust, and it cannot go down for the two years it will take to rewrite it properly. So you don't rewrite it. You wrap it. You put a routing layer in front of it that can send any given request to either the old implementation or a new one, and you migrate one bounded piece at a time, always leaving the old system fully operational for everything you haven't gotten to yet. The old system keeps running in production the entire time you're building its replacement next to it — not before, not after, concurrently, for a period measured in quarters, sometimes years.

The uncomfortable part of the metaphor, and the part most retrospectives skip: for most of the fig's life, the tree looks worse than it did before the fig arrived, and worse than it will look once the fig is self-supporting. It's got two root systems tangled together, competing for the same light and water. That is your migration at month eight. Two implementations, two operational surfaces, a routing layer to keep straight, reconciliation jobs, a support team who now has to know which system owns which client's data this month. If you promise a sponsor that the system will simplify steadily from day one, you are setting up a credibility crisis at the exact moment — mid-migration — when they most need to trust the plan.

## What's actually happening

### The facade / routing layer

Everything in this pattern depends on a layer that can inspect an incoming request and decide, per request, whether it goes to the legacy system or the new one. In Azure terms you have three broad options, and the choice is really about where in the stack you can afford to put the decision:

- **A reverse proxy / API gateway in front of everything** — Azure Application Gateway (Layer 7, path-based and header-based routing, integrates with a Web Application Firewall) or Azure API Management if the seam is API-shaped and you want request transformation, versioning, and policy enforcement as part of the same layer. Good default when the legacy system and the new system are genuinely separate deployables reachable over HTTP.
- **Azure Front Door** — when the facade needs to operate at the edge, across regions, in front of multiple backend pools, with URL-path-based routing rules and health-probe-driven failover. Reach for this when the legacy and new systems might live in different regions, or when you want the routing decision made before traffic even reaches your VNet.
- **An in-process router inside the monolith itself** — sometimes the cheapest and most honest option, especially early. If the monolith is a single ASP.NET Core app, the router can be a piece of middleware or a strategy resolved at the controller/handler level that decides, based on a flag or a cohort check, whether to call the legacy code path or delegate to a new service (in-process or over the wire). No new infrastructure, no new hop, no new DNS entry, no new thing to explain to the network team. The tradeoff is that the router lives inside the deployable you're trying to strangle, so every future in-process root has more surface area to keep straight.

The routing decision itself is usually one or a combination of:

- **Path** — `/api/orders/*` goes to the new order service, everything else stays on the monolith. Cleanest when the seam maps to a URL namespace that was already reasonably separable.
- **Header** — an internal testing header, a version header, or a header set by an upstream gateway that already knows which cohort a request belongs to. Useful when path structure doesn't map to your seam boundaries and you don't want to touch the monolith's routes.
- **Tenant** — in a multi-tenant wealth-management platform, route entire tenants to the new implementation, one firm at a time. This is often the safest axis in a regulated shop: a firm's data stays entirely on one implementation at a time, so you never have a single account split across two systems mid-transaction. Ties directly into your entitlements/feature-flag system (see the companion guide) because "which tenants are on new-service X" is exactly the kind of state a flagging system is built to hold.
- **User cohort** — internal staff first, then a pilot client group, then everyone. Standard progressive-rollout shape, useful when the seam is user-facing behavior rather than a backend capability, and when you want humans hitting the new path before its blast radius includes clients who didn't sign up to be testers.

Whichever axis you pick, the routing rule has to be data you can change without a deployment — a config value, a flag, a database row — because you will be dialing it up and down constantly, and "redeploy the gateway to adjust the rollout percentage" defeats the purpose.

```mermaid
flowchart LR
    U[Client request] --> F{Facade / router<br/>path · header · tenant · cohort}
    F -->|not yet migrated| L[Legacy monolith]
    F -->|migrated seam| N[New service]
    L --> DB1[(Shared / legacy DB)]
    N --> DB2[(New service's own store)]
    L -. still-shared tables .-> DB2
```
*The facade decides per request; the dotted line is the part that should shrink to zero as the seam matures.*

### Choosing a seam worth extracting

This is where strangler-fig projects actually succeed or fail, and it happens at the whiteboard, weeks before any code moves. A seam worth extracting has three properties:

1. **A bounded capability** — a piece of business behavior you can name in one sentence without an "and": "calculates settlement fees," not "handles orders and settlements and client notifications."
2. **A narrow data footprint** — ideally its own tables, or a small, well-understood slice of shared tables that nothing else writes to. The narrower the footprint, the less coordination the two implementations need during overlap.
3. **A clear owner** — one team, one person even, who can say yes or no to a design decision about that capability without convening four other teams first. Ownership ambiguity is invisible on a diagram and lethal in a standup.

The anti-seam — the thing that looks like a natural boundary but isn't — is a capability with a heavy shared-data footprint: something that reads and writes the same core tables as three other capabilities you haven't touched yet. Extract that, and you don't get a service; you get two processes that now have to coordinate on every write to a table they both consider theirs. You've built a distributed monolith: two deployables, doing the coordination dance of a single database transaction, over a network, with none of the atomicity a single transaction gave you for free. This is the single most common seam-selection mistake on real engagements, and it's usually made because the anti-seam was the *easiest* one to name in a planning meeting ("everything touches `Positions`, let's just start there") rather than the one with the narrowest actual footprint.

Concretely, in a wealth-management on-prem-to-Azure context: "generate the quarterly compliance statement" is often a good seam — it reads from several places but writes almost nothing, has one business owner (compliance ops), and its failure mode is "the report is late," not "a trade settles twice." "Post a trade to the ledger" is usually a bad first seam — it's in the direct write path of the thing the whole firm cares most about, touches balances that a dozen other features also read and write, and any bug shows up as money being wrong. Start with the boring, low-blast-radius, well-owned capability. Save the ledger for when you have a working pattern and a team that trusts it.

### Running two implementations concurrently and keeping both correct

Once a seam is behind the facade, you have two live implementations of the same behavior, and both have to stay correct for every request that could land on either. Three things make this hard:

- **Shared state.** If both implementations read the same underlying tables, a write from either one has to be visible to the other, or you'll get divergent answers depending on which path served the last write. This often means the new service writes to the same database as the monolith during the overlap (not its "own" database yet), which feels like a step backward from clean service boundaries — it is, temporarily, and that's fine. Purity comes later, if at all.
- **Shared database ownership.** During overlap, "who owns this table" stops being a clean answer. The honest posture is: the legacy system remains the schema owner until the seam is fully cut over; the new service is a tenant of that schema, not yet a landlord. Migrations to that schema during overlap need sign-off from whoever still owns the legacy side, because a column rename that makes sense for the new service can silently break a legacy stored procedure nobody remembers exists.
- **Keeping both paths correct**, not just the new one. It's tempting to treat the legacy path as "the old code, it already works, don't touch it" and pour all your verification effort into the new path. But the legacy path is still serving real traffic for the un-migrated cohort, and if a routing bug sends the wrong tenant down the wrong path, or a shared-table migration breaks a legacy query, you find out from a support ticket, not a test. Both paths need monitoring, both need to be in your reconciliation story (see L08), for the entire overlap period.

### Why the overlap period is the hardest part, and why it's long

The pitch to a sponsor is usually "we'll migrate this piece, verify it, cut over, repeat" as though each seam is a clean discrete event. In practice the system is running in a hybrid state — some traffic on legacy, some on new, a routing layer deciding, a set of shared tables with two writers, and monitoring that has to cover both — for most of the calendar time the migration takes. This hybrid state is genuinely more operationally complex than the "before" state (one system, one thing to reason about) or the eventual "after" state (one *new* system, one thing to reason about again). You have two of everything: two code paths to patch for a security fix, two on-call runbooks, two places a bug can hide, and a routing layer whose failure mode ("everyone got routed to the wrong implementation") is a new incident class that didn't exist before you started.

Plan for this explicitly. Staff the overlap period like the demanding phase it is, not like a footnote between "old" and "new." Budget calendar time for it that assumes each seam's overlap lasts long enough to build real confidence — through at least one full business cycle relevant to that capability (a month-end close, a quarter-end statement run) — not just "the sprint after we deployed it."

### Feature flags, dark launches, and progressive rollout as the control surface

The facade decides *where a request can go*; flags decide *who actually goes there and how fast*. The mechanics, layered:

- **Dark launch** — call the new implementation on real traffic, but don't use its result yet, or expose it only to internal monitoring. This validates the new path can handle production load and produces plausible output before a single real client is exposed to it.
- **Shadow / dual-read** — serve the legacy response to the user, but also call the new path and diff the two, logging disagreements without acting on them. This is the bridge into the reconciliation discipline covered in L08.
- **Progressive rollout** — once shadow results look clean, start actually serving the new path's answer, gated by a flag: internal staff first, then a small client cohort or a single low-risk tenant, then a wider percentage, then everyone. Each step should have a defined bake time and defined rollback trigger before you take it, not a vibe check.
- **Kill switch** — the flag that turns a cohort back to legacy in one action, no deployment, no code change. If flipping a percentage back down requires a release, you don't have a real control surface, you have a one-way door with a label on it.

Tie the flag's axis to your seam's routing axis. If you routed by tenant, your flag state should be "which tenants are on new," not a global percentage — a global percentage rollout when your data model is tenant-partitioned invites exactly the kind of mid-migration inconsistency (some of a firm's data on old, some on new) that a tenant-scoped flag avoids by construction.

## The workflow (copy this)

1. **Inventory the monolith's capabilities**, not its code modules. Name each one in a sentence. This is a business-capability list, not a class diagram — use the discovery/assessment work from L02 as raw material, but re-cut it along "what does this do for the business," not "what package is it in."
2. **Score each capability on data footprint and ownership clarity.** Narrow footprint + one clear owner = candidate seam. Heavy shared writes or ambiguous ownership = defer, or flag as needing decomposition work before it's extractable at all.
3. **Pick the first seam for political value, not just technical ease.** Favor something visible enough that a win registers with the sponsor, small enough that it can actually ship in a reasonable window, and low-risk enough that a rollback is boring rather than a fire drill. A perfect technical seam that nobody outside engineering notices getting migrated buys you nothing politically.
4. **Stand up the facade before writing the new implementation.** Prove the routing layer can send a known request down each path and log which path served it, using a dummy/no-op new endpoint if necessary. You want the facade's plumbing de-risked independent of the business logic behind it.
5. **Build the new implementation against the shared data as a tenant, not a landlord.** Assume the legacy schema owner has final say on any change to shared tables during overlap; get their sign-off as a real step, not a courtesy CC.
6. **Dark-launch, then shadow, then progressively roll forward** using flags scoped to your chosen routing axis (tenant, cohort, whatever you picked in step 3-4). Define the bake time and rollback trigger for each rollout step before you take it.
7. **Reconcile continuously during overlap**, not once at the end — row counts, checksums, business control totals comparing legacy and new outputs for the same inputs (full mechanics in L08). Treat unexplained disagreement as a stop condition, not noise.
8. **Cut the seam over fully** once a full relevant business cycle has run clean on the new path. Remove the routing branch for that seam — don't leave a permanent if/else "just in case."
9. **Decommission the legacy code for that capability**, and just as importantly, decommission or repurpose any shared-table structures that existed only to serve it, once nothing else depends on them.
10. **Repeat from step 3** for the next seam, reusing the facade and the flagging infrastructure — this is why building them well the first time pays for every seam after it.
11. **Reassess the remaining legacy surface at each cycle.** If what's left is stable, rarely changed, and cheap to run, stop. Migrating it further is optional work competing with real priorities, not a foregone conclusion.

## Produce the artifact

Build a **seam-scoring worksheet** — the artifact that turns "which piece do we extract first" from a whiteboard argument into a documented decision a sponsor can see. One row per candidate capability:

```markdown
| Capability | Data footprint (Narrow/Medium/Heavy) | Shared tables written by others? | Owner (name/team) | Visible to sponsor? (Y/N) | Rollback blast radius (Low/Med/High) | Seam score | Decision |
|---|---|---|---|---|---|---|---|
| Quarterly compliance statement generation | Narrow (read-mostly, writes to its own report-run log) | No | Compliance Ops (J. Alvarez) | Y | Low | Go — seam 1 | Extract first |
| Client statement PDF rendering | Narrow | No | Reporting team | Y | Low | Go — seam 2 | Extract second |
| Trade posting to ledger | Heavy | Yes (Positions, Balances, AuditLog) | Ambiguous — Trading + Ops both claim it | Y | High | No-go (for now) | Defer — needs schema decomposition first |
| Nightly batch fee calculation | Medium | Partially (reads Positions, writes own FeeRun table) | Fee Ops | N | Medium | Conditional | Extract after seam 1-2, once facade is proven |
```

Score = weighted read of the first three columns; the point of the worksheet isn't the arithmetic, it's forcing every candidate through the same explicit questions before anyone commits to a seam. Pair this with a one-page **routing decision record** per seam once chosen: which axis (path/header/tenant/cohort), which flag key controls it, what the rollback trigger is, and who can pull it. That second document is what turns "we have feature flags" into an actual, exercised control surface instead of a config value nobody remembers how to use under pressure.

## Pitfalls

- **The anti-seam trap.** Picking the capability with the heaviest shared-data footprint because it's the most "central" or because leadership wants the big scary thing solved first. The tell: your design doc for the new service has a section titled "coordination with legacy system on writes" that's longer than the section describing the new service's own logic.
- **The facade that becomes permanent infrastructure.** Nobody ever schedules time to remove a routing rule once the seam behind it is fully migrated — it just sits there, an if-branch or a gateway rule pointing at a legacy path that hasn't served traffic in eight months, until someone finally asks "wait, do we still need this?" during an unrelated incident. The tell: your routing config has more inactive rules than active ones, and nobody can say with confidence which.
- **Shared-table drift.** The legacy system's owner ships a schema change to "their" table without looping in the new service that's been quietly reading from it during overlap. The tell: a field that used to always be non-null starts showing up null in the new service's logs, and nobody connected it to last week's legacy release.
- **Running out of political capital around 60%.** The first two or three seams go well, get real wins, generate goodwill — and then the program hits the capability that's actually hard (the anti-seam you deferred, now unavoidable), momentum stalls, the sponsor who championed this has moved to a different priority, and the portfolio ends up frozen half-migrated: paying to operate two systems, capturing the benefit of neither. The tell: the migration roadmap hasn't had a completed seam land in two quarters, and the conversation about it has shifted from "when's the next one" to "do we still need to finish this."
- **Confusing "shipped the new code" with "cut over."** Teams sometimes declare victory when the new implementation exists and passes its own tests, while the facade is still routing the overwhelming majority of production traffic to legacy. The tell: ask what percentage of real traffic the new path serves today, not whether it exists.
- **No defined rollback trigger before the rollout step, not during it.** Deciding whether to roll back a cohort while you're two hours into watching it misbehave means you're deciding under sunk-cost pressure. The tell: the rollback conversation starts with "let's give it a bit longer" instead of a pre-written threshold being checked.
- **Treating shadow-mode disagreements as noise because "the new system is probably right."** Early in a seam's life the new system is unproven by definition; a disagreement is a signal to investigate, not a bug report against legacy. The tell: shadow-diff alerts get silently muted because they're "expected" without anyone having actually characterized what's expected.

## Common misconception

> "Once we stand up the new service, the migration for that piece is basically done — we just need to point traffic at it."

Pointing traffic at it is the start of the overlap period, not the end of the migration. The seam isn't done until the old implementation and its dedicated data structures are actually decommissioned, which typically requires a full relevant business cycle of clean reconciliation first. Treating cutover as completion is how programs end up quietly running two implementations of the same capability for years, paying the operational cost of both, having captured the benefit of neither.

> "The routing layer is a temporary scaffold — we'll rip it out once everything's migrated."

Maybe. But scaffolds that aren't explicitly owned and scheduled for removal have a way of becoming load-bearing. If the facade is doing real work — WAF policy, TLS termination, a routing decision that's now embedded in how clients discover the service — "rip it out" competes with every other backlog item and usually loses. Decide up front whether the facade is genuinely temporary or is becoming permanent platform infrastructure, and resource it accordingly either way; don't let the answer default by neglect.

## Check yourself

<details><summary>Why is a capability with a heavy shared-data footprint a bad first seam, mechanically — not just "it's harder"?</summary>

Because extracting it means the new service and the legacy monolith both need to write to (or coordinate around) the same tables during overlap, and a network call plus two independent write paths cannot give you the atomicity a single in-process transaction gave you for free. You end up building coordination logic — locking, compensating actions, careful ordering — between two services just to preserve guarantees the monolith already had implicitly. That's a distributed monolith: two deployables paying network and coordination cost for behavior that used to be free.
</details>

<details><summary>Name three concrete axes a facade can use to decide whether a request goes to legacy or new, and one situation where each is the natural choice.</summary>

Path (when the seam maps cleanly to a URL namespace, e.g. `/api/orders/*`), tenant (when the data model is multi-tenant and you want to avoid a single firm's data split across two systems mid-migration), and cohort/user (when the seam is user-facing behavior and you want humans — internal staff, then a pilot group — exposed before the general client population). Header is a fourth valid axis for cases where path structure doesn't map to the seam boundary.
</details>

<details><summary>Why is the overlap period often more complex than either the "before" or "after" state, and what does that imply for staffing and schedule?</summary>

Because during overlap you're running two implementations, two data-write paths sharing schema ownership questions, a routing layer with its own failure modes, and monitoring/reconciliation across both — genuinely more moving parts than either a single legacy system or a single fully-migrated new system. It implies the overlap period needs to be staffed and scheduled as its own demanding phase — with real calendar time for reconciliation across a full business cycle — rather than treated as a brief, thin bridge between two "real" states.
</details>

<details><summary>What's the difference between dark launch, shadow/dual-read, and progressive rollout, in the order you'd actually run them?</summary>

Dark launch: call the new implementation on real traffic but don't use or expose its result yet, to prove it can handle load and produce plausible output. Shadow/dual-read: serve the legacy answer to users but also call the new path and diff the two, logging disagreements without acting on them, to build confidence in correctness. Progressive rollout: once shadow results are clean, start actually serving the new path's answer to an increasing, flag-gated slice of real traffic (internal staff, then a pilot cohort, then wider), each step with a pre-defined bake time and rollback trigger.
</details>

<details><summary>Give a concrete, mechanism-based "tell" that a migration is running out of political capital around 60% complete, rather than just "things feel slow."</summary>

The migration roadmap hasn't had a completed seam land in a couple of quarters, the org is paying to operate two implementations of one or more capabilities with no completion date attached, and conversation about the program has shifted from "when's the next seam" to "do we actually still need to finish this" — a sign the sponsor's attention (and the schedule/budget that attention protects) has moved on before the remaining, harder seams got done.
</details>

<details><summary>When is it correct to stop a strangler-fig migration before every legacy capability has been extracted?</summary>

When the remaining legacy surface is stable (rarely changes), cheap to operate, and low-risk — migrating it further would cost real engineering time to eliminate a system that isn't actually causing pain. Continuing to extract seams past that point is optional work justified by "we should finish what we started" rather than by any business case; recognizing that point and stopping deliberately is itself the sign of good program judgment, not of an incomplete migration.
</details>

## Terms used

- Strangler fig pattern — see [../dictionary.md](../dictionary.md)
- Seam — see [../dictionary.md](../dictionary.md)
- Facade / routing layer — see [../dictionary.md](../dictionary.md)
- Dark launch — see [../dictionary.md](../dictionary.md)
- Shadow traffic / dual-read — see [../dictionary.md](../dictionary.md)
- Feature flag — see [../dictionary.md](../dictionary.md)
- Progressive rollout — see [../dictionary.md](../dictionary.md)
- Distributed monolith — see [../dictionary.md](../dictionary.md)
- Bounded capability — see [../dictionary.md](../dictionary.md)

## Going deeper

- Companion lesson [L08-dual-run-and-reconciliation.md](./L08-dual-run-and-reconciliation.md) covers the reconciliation mechanics (row counts, checksums, control totals, tolerance definitions) that make the overlap period trustworthy rather than just tolerated.
- Companion lesson [L09-cutover.md](./L09-cutover.md) covers the discipline of the final cutover moment for a whole application — the same rollback-trigger-before-not-during-the-decision principle applies at the seam level here.
- Companion lesson [L10-program-level-judgment.md](./L10-program-level-judgment.md) covers sequencing a whole portfolio of applications, including pilot selection for political value — the same logic this lesson applies to choosing a first seam, one level up.
- [../../domain-driven-design/_index.md](../../domain-driven-design/_index.md) — bounded contexts are the conceptual tool for finding real seams; a strangler-fig seam that isn't also a decent bounded context is usually the anti-seam in disguise.
- [../../microservices/_index.md](../../microservices/_index.md) — what you're building behind each extracted seam, and the distributed-monolith failure mode this lesson warns about in miniature.
- [../../feature-flags-and-entitlements/_index.md](../../feature-flags-and-entitlements/_index.md) — the mechanics of the flag system that gives progressive rollout its actual control surface.
- [../../cloud-design-patterns/_index.md](../../cloud-design-patterns/_index.md) — the strangler fig sits alongside other structural patterns (gateway routing, anti-corruption layer) worth knowing as a set.
