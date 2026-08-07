# Strangler Fig: Evolving a Live System
> Route slices of traffic from a legacy system to its replacement behind a single facade, one capability at a time, until the old system has nothing left to do.

**Tier:** 8/10 - The Slow Replace | **Lesson handle:** `strangler-fig`

## Intuition

The pattern is named after a real plant. A strangler fig seed lands in the canopy of a host tree, sends roots down to the ground, and slowly wraps the trunk in a lattice of its own growth. The host keeps functioning the entire time — it's still standing, still doing its job — right up until one day the fig's structure is self-supporting and the original tree, now hollow inside the lattice, is no longer needed. Nobody cut the host down. It was replaced from the outside in, gradually, without a single day where nothing was standing.

That is the entire pattern. You do not stop the legacy system, freeze feature work for eighteen months, and rewrite it in a parallel branch that gets merged in one terrifying cutover. Instead you put a facade in front of the legacy system — something that intercepts every request — and you start routing individual slices of functionality to a new implementation while everything else still flows through to the old one. The facade grows a little more capable every sprint. The legacy system's share of traffic shrinks a little more every sprint. Eventually the legacy system is receiving nothing, and you delete it, and almost nobody notices the day that happens because the transition was never a single day.

The name comes from Martin Fowler, who coined "StranglerFigApplication" (originally "Strangler Application" before he corrected the botany) to describe exactly this incremental-replacement strategy, and it now sits in both the Azure Architecture Center and AWS's modernization guidance as a named pattern for legacy migration.

## What's actually happening

Three moving parts make this work, and it's worth being precise about each because people often build two of the three and wonder why the migration still feels like a big-bang rewrite.

**1. The facade.** This is a routing layer that sits in front of the legacy system and becomes the single entry point for all traffic — every client, every caller, every other service that used to talk to the legacy system directly now talks to the facade instead. This is the part people skip. If some callers still hit the legacy system directly and others hit the new system, you don't have a strangler fig, you have two systems in an inconsistent state and no single place to reroute traffic from. The facade is what makes "route this slice to new, that slice to old" a decision you can make in one place instead of a coordination problem across every caller.

**2. The slicing.** You don't rewrite the legacy system as one unit. You identify a capability — a specific endpoint, a specific business capability, a specific data domain — that can be extracted and reimplemented independently, and you migrate that slice while everything else keeps flowing through to legacy. Good slices are the ones with the fewest entanglements to the rest of the legacy system: a read-only reporting endpoint, a single well-bounded workflow, a piece of functionality that doesn't share a database transaction with six other things. The order you pick slices in is itself a design decision — start with something low-risk to prove the facade and the pattern work, then move toward higher-value or higher-pain slices once you trust the mechanism.

**3. The anti-corruption layer (ACL).** This is the part that makes the coexistence period survivable. While a slice has been migrated but its neighbors haven't, the new system and the old system typically need to talk to each other — the new payments slice needs to read customer data that still lives in the legacy database, or the legacy system needs to call the new slice for a workflow that spans both. If you let the new system absorb the legacy system's data model and conventions directly, you've imported all of legacy's technical debt into your clean new code, and the "new" system is new in name only. The anti-corruption layer is a thin translation boundary — it speaks the legacy system's model on one side and the new system's model on the other, converting between them, so the new system's domain model stays clean even while it's forced to interoperate with an old one. This term comes from Eric Evans's Domain-Driven Design, and it's the piece that keeps a strangler fig migration from becoming "the new system, but with legacy's mess smeared across the boundary."

Put together: the facade decides who gets routed where, the slicing decides what gets migrated in what order, and the ACL keeps the migrated and unmigrated parts from corrupting each other while they coexist — which, by design, could be a long time.

```mermaid
flowchart TD
    C[Clients / Callers] --> F[Facade]
    F -->|slice migrated| N[New System]
    F -->|slice not yet migrated| L[Legacy System]
    N <-->|anti-corruption layer| L
```
**One entry point, per-slice routing, and a translation boundary where new and old still have to talk.**

## The workflow (copy this)

1. **Put a facade in front of legacy, routing everything to legacy unchanged.** This step alone is valuable and low-risk — you're not migrating anything yet, just proving that all traffic can flow through one interceptable point without behavior changing. If this step breaks something, you've learned that before any migration risk was added.
2. **Pick the first slice.** Favor a capability that is bounded (few dependencies on the rest of legacy), observable (you can tell if it's working), and reversible (you can route it back to legacy without drama if it's wrong). Resist the urge to start with the scariest or most valuable piece — prove the mechanism first.
3. **Build the new implementation of that slice**, including whatever anti-corruption layer it needs to read/write legacy's data or call legacy's APIs during coexistence.
4. **Route that slice's traffic to new, at whatever granularity you can control** — all-at-once if the blast radius is small, or a percentage/canary rollout if you want a gradual soak. The facade is what makes this a config change instead of a code change everywhere.
5. **Watch it in production against the same signal legacy was judged on** (error rate, latency, business-correctness checks) with the old path still live and instantly reachable.
6. **Roll back to legacy if it's wrong; leave it on new and move to the next slice if it's right.** This reversibility is the point — a bad slice migration is a routing change, not a rollback deploy.
7. **Repeat per slice** until legacy is receiving no traffic for a given capability. Retire that piece of legacy — or, since legacy may still be serving other unmigrated slices, just stop calling that piece.
8. **When every slice has moved, decommission legacy** and delete the facade's routing logic (or keep the facade as a permanent API gateway, which is a very common outcome — the facade doesn't have to be temporary even though the migration was).

```mermaid
stateDiagram-v2
    [*] --> AllLegacy: facade installed, 100% -> legacy
    AllLegacy --> SliceMigrating: pick a slice, build new impl
    SliceMigrating --> SliceOnNew: route slice to new, verify
    SliceMigrating --> AllLegacy: verification fails, route back
    SliceOnNew --> AllLegacy: more slices remain, pick next
    SliceOnNew --> Strangled: last slice migrated
    Strangled --> [*]: legacy decommissioned
```
**Each slice is its own small state machine — migrate, verify, keep or revert — and the loop repeats until legacy is empty.**

## Produce the artifact

Take a system you know (real or the one from your resilience-failure-handling exercises) and write a one-page strangler fig plan:

- **The facade decision**: what technology sits at the boundary (API gateway, reverse proxy, a routing layer you write, a feature-flagged branch in the old codebase itself) and what makes it the *single* entry point — name every caller and confirm each one goes through it.
- **A slice inventory**: list 4-6 candidate slices with a one-line note on each: bounded or entangled, observable or opaque, cheap or expensive to roll back. Order them by which you'd migrate first and why.
- **One slice's ACL sketch**: for your first slice, name the one or two things the new implementation needs from legacy during coexistence (a table, an API, a message topic) and describe the translation the ACL performs — what shape does legacy hand over, what shape does new code want, what converts between them.
- **The kill switch**: state explicitly how you route a slice back to legacy if it's wrong in production, and how fast that switch is (config flag vs. redeploy vs. DNS change) — a strangler fig without a fast, cheap kill switch is just a risky rewrite with extra steps.

## Pitfalls

- **No real facade — a "soft" strangler fig.** Some callers hit the facade, some still hit legacy directly "just for now." Now there is no single place to route from, migrated slices can be called by two paths with two behaviors, and you've built the hardest part of the pattern (the routing layer) without getting its actual benefit.
- **Slicing by convenience of the org chart instead of by the domain.** Picking slices because "that's team A's code" rather than because the capability is genuinely bounded produces slices with hidden shared state (same database, same transaction, same cache) — the migration looks incremental but the actual coupling means you can't really move one without the other.
- **Skipping the anti-corruption layer.** Letting the new system directly query legacy's tables or adopt legacy's field names and enums "temporarily" — the temporary coupling calcifies, the new codebase inherits legacy's technical debt at the seams, and by the time legacy is finally gone the new system has legacy's shape baked into its domain model anyway.
- **No rollback path per slice.** If routing a slice back to legacy requires a redeploy, a data backfill, or a maintenance window, you haven't reduced migration risk versus a big-bang rewrite — you've just spread the same all-or-nothing risk across more calendar time.
- **Letting the coexistence period run forever with no forcing function.** Strangler fig migrations can stall indefinitely at "80% migrated" because the remaining slices are the hard, entangled ones nobody wants to touch — without an explicit plan (and often executive pressure) for the last mile, the org ends up maintaining two systems permanently instead of one.
- **Using it when a rewrite is actually cheap and safe.** If the system is small, has few callers, has no uptime requirement during the swap, or genuinely needs a different architecture end-to-end that a facade can't straddle, the ceremony of facade + slicing + ACL is pure overhead — strangler fig earns its cost on systems that must stay live and where the scope is too large or too risky to cut over atomically. For a weekend-sized internal tool, just rewrite it.
- **Treating the facade as free.** The facade itself is now a critical-path system that needs the health-endpoint monitoring, timeout/retry/circuit-breaker resilience, and on-call ownership of anything else in the request path — it doesn't inherit those properties automatically just because it's "just routing."

> **Common misconception:** strangler fig means "microservices" or "the new system must be smaller/simpler than legacy." It doesn't — it's a *migration strategy* orthogonal to what the new architecture looks like. You can strangler-fig your way from a monolith to a better-designed monolith, from on-prem to cloud, or from one cloud to another. The pattern is about *how you cut over without stopping the world*, not about what you're cutting over to.

## Terms used

- **Facade**: the single routing/entry-point layer that intercepts all traffic and decides, per request or per slice, whether it goes to the new system or the legacy system.
- **Slice**: a bounded capability, endpoint, or data domain chosen as the unit of migration — small enough to build, verify, and roll back independently.
- **Anti-corruption layer (ACL)**: a translation boundary (from Domain-Driven Design) that converts between the legacy system's data model/conventions and the new system's domain model, so the new system doesn't absorb legacy's technical debt while the two must interoperate during coexistence.
- **Coexistence period**: the (potentially long) span during which both legacy and new systems are live and serving real traffic simultaneously, for different slices.
- **Big-bang rewrite**: the alternative this pattern avoids — building the whole replacement in isolation and switching over in one all-or-nothing cutover.
- **Kill switch / rollback path**: the mechanism (ideally a config change, not a redeploy) for routing a slice's traffic back to legacy if the new implementation proves wrong in production.

## Going deeper

- Martin Fowler's original writeup, "StranglerFigApplication," is the canonical source for the name and the core idea — worth reading directly for his framing of why incremental replacement beats rewrites for live systems.
- Eric Evans's *Domain-Driven Design* is where the anti-corruption layer concept comes from; it's a general pattern for protecting a clean domain model at any boundary with a messier external system, not specific to migrations.
- The Azure Architecture Center's Strangler Fig entry and AWS's modernization/migration guidance both document this as a named cloud design pattern with implementation notes for API gateway-based facades — useful for the specific plumbing (routing rules, canary percentages) once the strategy itself is understood.
- This lesson assumed you already have the resilience-failure-handling reflexes (timeout, retry, circuit breaker) — the facade and the new system's calls back into legacy through the ACL need exactly those, since legacy is now a dependency the new system calls over the network instead of a monolith calling itself in-process.

## Check yourself

1. Why does the pattern require a single facade rather than letting some callers reach the new system and others reach legacy directly?
2. What specifically does the anti-corruption layer protect, and what breaks if you skip it during a long coexistence period?
3. What makes a slice a *good* first candidate for migration, and why start there instead of with the highest-value piece?
4. Name two conditions under which strangler fig is overkill and a direct rewrite is the better call.
5. What is the concrete difference between a fast kill switch and a slow one, and why does that difference determine whether this pattern actually reduced your risk?

<details>
<summary>Answers</summary>

1. Because the facade is what makes "route this slice to new vs. old" a single decision point. If callers can bypass it, you can't control routing centrally, migrated and unmigrated behavior can be inconsistent depending on which path a given caller uses, and you've lost the mechanism that makes the migration reversible per slice.
2. It protects the new system's domain model from absorbing legacy's data shapes, naming conventions, and technical debt while the two systems must interoperate during coexistence. Skip it and the "new" system quietly inherits legacy's mess at every point it had to talk to legacy, so by the time legacy is gone, its shape lives on inside the replacement.
3. A good first slice is bounded (few entanglements with the rest of legacy), observable (you can tell if it's working correctly), and cheap to roll back. Starting there proves the facade and the migration mechanism work under low risk, before you spend that trust on the slices that actually matter most.
4. Any two of: the system is small/simple enough that a direct rewrite is cheap; there's no uptime requirement forcing you to stay live during the swap; the system has few enough callers that coordinating a cutover isn't risky; or the new architecture is different enough end-to-end that a facade can't meaningfully straddle old and new pieces.
5. A fast kill switch is a config/routing change (flip a flag, adjust a percentage) that takes effect in seconds with no deploy; a slow one requires a redeploy, data backfill, or maintenance window. If rollback is slow, a bad slice migration carries the same blast radius and recovery time as a failed big-bang cutover — the pattern only reduces risk if reverting a slice is actually cheap and fast.

</details>

## TL;DR

Strangler fig replaces a live system without ever fully stopping it: put a single facade in front of everything, migrate one bounded slice at a time behind it, protect the new system from legacy's mess with an anti-corruption layer during the (possibly long) coexistence period, and keep every slice's rollback cheap enough that a bad migration is a routing change, not an incident. It's the right tool when the system must stay live and is too large or risky to cut over atomically — and pure overhead when a direct rewrite would be cheap and safe.
