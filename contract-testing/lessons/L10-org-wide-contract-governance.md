# L10 — Architecting Contract Testing Across an Organization

## Intuition

Every lesson before this one assumed a team that already believes in contract testing, already has a broker running, and already knows which consumer states to write. That's the easy 20%. The hard 80% is what happens when contract testing has to survive contact with an organization: forty services, twelve teams, three of whom report to a VP who wants to know why "another testing thing" needs headcount, and a provider team that just got paged at 2am because a consumer they'd never heard of broke on a field rename.

Contract testing doesn't fail technically at scale. `pact-broker can-i-deploy` scales fine to thousands of pacts. It fails *organizationally* — because nobody owns the obligation, nobody enforced the gate, nobody set a clock on the deprecation, and nobody funded the broker as if it were production infrastructure (because on the day it goes down, it effectively is).

This lesson is not about a new testing technique. Every technique was covered in L01–L09. This lesson is about the policy document, the CI gate placement, the SLA, and the budget line that turn "a discipline three senior engineers care about" into "the way this company ships APIs." Think of it the way you'd think about a linting or a security-scanning rollout: the tooling is a solved problem; the org rollout is the actual project.

## What's actually happening

There are four separate failure modes that show up only at organizational scale, each requiring a different governance answer:

**1. Ownership diffusion.** A provider team ships a change. Five consumers depend on that endpoint. Three are in the same org, two are in a different business unit that the provider team has never spoken to. When the change breaks consumer #4, whose fault is it — the provider's, for not knowing consumer #4 existed, or consumer #4's, for never registering a pact? Without an explicit ownership rule, this becomes a Slack argument every single time, and the argument itself is more expensive than the incident.

**2. Gate inconsistency.** Team A wires `can-i-deploy` into their pipeline as a hard blocker. Team B wires it as a Slack notification someone might read. Team C never wired it in at all because their pipeline predates the initiative. The org now has contract testing in name but not in enforcement — coverage without protection. This is the single most common way contract testing programs quietly die: not from being rejected, but from being *optional* everywhere except the one team that champions it.

**3. Deprecation without a clock.** A provider decides `GET /v1/orders` is superseded by `GET /v2/orders`. Nine consumers use v1. Six migrate within a month. Three don't, because their roadmap has other priorities and nobody made "still on v1" cost them anything. Eighteen months later the provider team is still running two API versions, doubling their maintenance burden indefinitely, because deprecation without a deadline is just "supporting it forever" with extra steps.

**4. Broker as afterthought infrastructure.** The pact broker (or schema registry) is deployed as a side project on someone's laptop-turned-EC2-instance, with no on-call, no backup, no upgrade path. It works fine for eight months. Then it goes down during a release freeze, `can-i-deploy` calls start failing, and thirty engineers across the org discover simultaneously that their release process has a single point of failure nobody was watching. The broker is coordination infrastructure now — it needs the same operational rigor as your CI runners or your artifact registry, because when it's down, *nobody can deploy*.

The org-wide answer to all four is the same shape: write down who's on the hook (ownership), make the gate non-optional and centrally enforced (mandatory CI gates), put a number and a date on staleness (deprecation SLA), and fund the coordination layer like production (broker as platform). None of these are technical problems. They're policy problems that happen to be enforced by technical means.

**A composite scenario, because these four rarely fail in isolation.** Picture "OrderCo," 40 services, 12 teams. The `pricing-service` team ships a field rename (`discountPct` → `discountRate`, and the semantics quietly flip from percentage-of-100 to a 0–1 fraction). Nobody on the pricing team knows that `checkout-web`, `mobile-bff`, and a third-party `partner-integrations` service all read that field, because the architecture diagram is two reorgs out of date (failure mode 1 — ownership diffusion). `checkout-web`'s pipeline has `can-i-deploy` wired in and blocks the pricing team's deploy; `mobile-bff`'s pipeline was set up before the initiative and only logs a warning to a channel nobody reads; `partner-integrations` was never onboarded to the broker at all (failure mode 2 — gate inconsistency). Pricing ships anyway, because two of three gates didn't stop them. `mobile-bff` silently starts giving customers discounts 100x too large. It takes four hours and a finance alert to notice — not a CI failure, a production incident, the exact 2am-page outcome contract testing exists to prevent. In the postmortem, someone points out this endpoint was "deprecated" eight months ago in favor of `/v2/pricing`, but the deprecation notice was a Confluence page nobody enforced, so three teams were still on `/v1/pricing` with no consequence for staying (failure mode 3). And when the platform team scrambled to check the broker's compatibility matrix during the incident to see who else was affected, the broker had been down for six days because it ran on a t3.micro nobody monitored (failure mode 4) — so even the tooling that should have made the blast radius knowable couldn't answer the question. Every governance mechanism in this lesson exists to close one specific gap this scenario exposes.

## The workflow

Rolling out org-wide contract governance is itself a project with phases — you don't write a policy doc and expect compliance to appear.

**Step 1 — Inventory the actual dependency graph.**
Before writing any policy, find out what's really talking to what. Don't trust the architecture diagram; it's stale. Two credible sources:
- Broker-derived: if any pacts already exist, `pact-broker matrix` / the broker's network graph shows real, exercised relationships.
- Traffic-derived: service mesh telemetry (Envoy/Istio access logs), API gateway logs, or even distributed tracing (Jaeger/Datadog APM service maps) show who actually calls whom in production, which is the ground truth "the contract is defined by what a real consumer depends on" from L01.

Reconcile the two. Anything calling a provider without a corresponding pact is your rollout backlog — not a set of teams doing something wrong, just teams who haven't been onboarded yet.

**Step 2 — Define ownership on paper, one sentence per provider.**
For every provider service, one team is *accountable* for its contract obligations — meaning they run provider verification in their pipeline, they respond to `can-i-deploy` failures, and they own the deprecation clock for their own deprecated versions. This doesn't mean they write every consumer's pact (consumers still own recording their own expectations per CDC, L05) — it means when the matrix says "provider X breaks consumer Y," team X is who gets paged, not a shared inbox nobody watches. Make this legible with a one-row-per-service table in the service catalog rather than prose, because prose ownership statements rot silently while a required catalog field at least fails visibly when left blank:

| Service | Owning team | On-call | Consumers (from broker matrix) |
|---|---|---|---|
| pricing-service | Pricing | #pricing-oncall | checkout-web, mobile-bff, partner-integrations |
| checkout-service | Checkout | #checkout-oncall | order-history-ui, mobile-bff |

This table *is* the artifact that makes "who gets paged" a lookup instead of a Slack argument, and it's exactly what was missing in the OrderCo scenario above.

**Step 3 — Decide gate placement and make it uniform.**
Pick exactly one place in the pipeline where `can-i-deploy` (or your registry-equivalent compatibility check) runs, and make every team's pipeline look the same at that point. Typically:
- Provider CI: after provider verification tests pass, before the deploy job, run `can-i-deploy --pacticipant ProviderX --version $GIT_SHA --to-environment production` as a **blocking** step, not advisory.
- Consumer CI: after a new pact is published, before the consumer's own deploy, the same check in reverse — is the version of each provider currently in production compatible with what I just recorded?

The policy sentence that makes this real: *"No service deploys to any shared environment without a passing can-i-deploy gate. This applies to every team, with no opt-out, enforced centrally in the shared pipeline template, not copy-pasted per-repo."* Centralizing this in a shared CI template (a reusable GitHub Actions workflow, a shared Jenkins library, a Spinnaker stage template) is what prevents Team C from quietly never wiring it in — they inherit the gate by using the standard deploy pipeline at all.

**Step 4 — Attach a deprecation SLA to every breaking or superseding change.**
When a provider needs to retire a schema version or a field, the org sets a fixed clock, not a vibe. A workable default:

| Phase | Duration | What happens |
|---|---|---|
| Announce | Day 0 | Provider publishes new version alongside old (expand). Broker/registry tags old version `deprecated`, records a `sunset_date`. |
| Migrate | Day 0–60 | Consumers move to new version. Provider dashboard tracks % of consumers still on old version by name. |
| Warn | Day 45 | Automated reminder to any consumer team still on the deprecated version, cc their EM. |
| Contract | Day 60 | Old version support ends. `can-i-deploy` for the old version starts failing by policy — this is the enforcement mechanism, not a calendar reminder. |
| Escalate (if needed) | Day 60+ | Any consumer not migrated is now a cross-team incident, escalated to both EMs, not a provider-team problem to just keep patching around. |

The SLA duration is a business decision (60 days is a reasonable default for internal services; external partner APIs often need 6–12 months), but the *shape* — announce, track, warn, hard-cut, escalate — is what prevents "deprecated" from meaning "supported forever."

```mermaid
stateDiagram-v2
    [*] --> Announce
    Announce --> Migrate: new version published,<br/>old tagged deprecated
    Migrate --> Warn: day 45, still on old version
    Migrate --> Contract: all consumers migrated
    Warn --> Contract: day 60, sunset date
    Contract --> Escalate: consumer still not migrated
    Contract --> [*]: fully retired
    Escalate --> [*]: resolved cross-team
```
*The deprecation SLA as a lifecycle with a technical enforcement point at Contract, not a calendar reminder.*

**Step 5 — Fund and operate the broker like platform infrastructure.**
Concretely this means: it's in the platform/infra team's service catalog, not a side project; it has an on-call rotation or at minimum a paging alert on downtime; it's backed up; it has an upgrade cadence; and — critically — its *downtime has a documented fallback*. A common fallback: if the broker is unreachable, `can-i-deploy` gate failures degrade to a manual sign-off from a release manager rather than blocking all deploys org-wide, so a broker outage becomes "deploys are slower today," not "the company can't ship."

**Step 6 — Instrument outcome metrics, not just adoption metrics.**
Adoption metrics ("% of services with pacts") tell you rollout progress. Outcome metrics tell you whether the investment is paying for itself:
- Count of production incidents caused by an integration break that a contract test *would have* caught (post-incident review tags this).
- Count of incidents contract tests *did* catch pre-deploy (broker's `can-i-deploy` rejection count over time — this is your saved-incident count).
- Mean time from "provider wants to deploy a breaking change" to "all consumers migrated" (your deprecation SLA's actual performance vs. its target).
- Shared-staging deploy-standoff incidents (L07) — should trend to zero as contract tests replace staging as the coordination point.

## Produce the artifact

**One-page org contract-testing standard.** This is the actual deliverable a staff engineer would put in the platform team's internal wiki and socialize at a tech-leads sync. It should fit on one page — if it needs three, it won't get read, and an unread policy is not a policy.

```markdown
# Contract Testing Standard — [Org Name]
Owner: Platform Engineering  |  Status: Mandatory  |  Reviewed: quarterly

## Ownership
- Every service with ≥1 consumer MUST have a designated owning team for
  provider verification obligations, recorded in the service catalog
  (`owner` field) alongside on-call rotation.
- Consumers own writing and maintaining their own pact/contract
  expectations. Providers do not write consumer contracts.
- When a provider change breaks a consumer, the owning provider team is
  accountable for the fix or rollback — not the consumer team, and not
  a shared "integrations" backlog.

## Mandatory CI gates (no per-team opt-out)
1. Provider pipeline: provider verification tests run against every
   PR touching the provider's API surface. Blocking, not advisory.
2. Provider pipeline: `can-i-deploy` to target environment is a
   blocking step immediately before the deploy job.
3. Consumer pipeline: on every pact publish, `can-i-deploy` runs in
   reverse (is the live provider version compatible with what I just
   recorded?) before the consumer deploys.
4. Both gates are inherited automatically via the shared deploy
   pipeline template — not copy-pasted per repo, not maintained
   per-team.
5. Schema-diff / breaking-change linter runs on every PR that touches
   a published schema (OpenAPI/proto/GraphQL SDL); a detected breaking
   change without a corresponding major-version bump fails the build.

## Deprecation SLA
- Every deprecated schema version gets: an announce date, a published
  sunset date (default 60 days for internal services, 180+ for
  external/partner APIs), and automated tracking of which named
  consumers remain on the old version.
- At day 45 (75% through the window): automated reminder to lagging
  consumer teams + their EM.
- At sunset date: `can-i-deploy` for the old version starts failing.
  This is the enforcement mechanism — not a calendar note.
- Any consumer not migrated by sunset becomes a cross-team incident,
  escalated to both EMs, tracked to resolution.

## Broker / registry as platform infrastructure
- Owned by Platform Engineering, in the production service catalog,
  with on-call paging on downtime — same tier as CI runners.
- Documented fallback for broker downtime: gate degrades to manual
  release-manager sign-off, never to "deploys unblocked with no check."
- Backed up, version-pinned, upgraded on a published cadence.

## Outcome metrics (reviewed quarterly)
- Incidents prevented: count of `can-i-deploy` rejections that blocked
  a would-be-breaking deploy (target: trending up as adoption grows,
  then stabilizing).
- Incidents missed: production breaks that contract tests should have
  caught but didn't (target: zero; each one is a process-gap review).
- Deprecation SLA adherence: % of deprecations that hit their sunset
  date without an escalation (target: >90%).
- Shared-staging deploy standoffs (L07): target zero — contract tests
  should have fully replaced staging as the integration coordination
  point.

## The economic case (for a deadline-pressured exec)
Cost: N engineer-weeks to onboard existing services, plus one platform
engineer's ongoing time to run the broker and chase SLA adherence.
Return: this is insurance priced against your last cross-team
integration incident. If a single broken-contract production incident
costs [X hours of 3 teams' time, decreased trust with the customer that
saw the outage, and an incident review], and it currently happens
roughly [N times per quarter], contract testing converts an unplanned
2am multi-team incident into a **failed CI check at 2pm** that one
engineer fixes before merge. It doesn't add a release step so much as
it moves an inevitable cost from "production incident, worst possible
time, most people involved" to "build failure, best possible time,
fewest people involved." The break was always going to happen — the
question this standard answers is only *when* you find out.
```

That last paragraph — the economic defense — is worth rehearsing verbatim before you present this standard, because it's the one paragraph a VP actually reads. Executives don't push back on "should we test integrations correctly." They push back on "why does shipping take longer now." The honest answer is that it doesn't take longer in aggregate — it moves the cost from an unscheduled, expensive, all-hands incident to a scheduled, cheap, one-engineer CI failure. Lead with that reframe, not with the testing philosophy.

## Pitfalls

**Writing the standard but not centralizing gate enforcement.** If "run `can-i-deploy` before deploy" lives only in a wiki page, some teams will do it and some won't, and six months later you'll have partial coverage that gives false confidence — "we do contract testing here" while a third of services silently don't gate on it. Put the gate in the shared pipeline template so using the standard deploy path *is* compliance, not a checklist item a team can skip under deadline pressure.

**Deprecation SLA with no enforcement mechanism, just a calendar reminder.** A Slack bot that pings "hey you're still on v1" is not a deprecation SLA — it's a suggestion. The mechanism has to be technical: the old version's `can-i-deploy` starts returning false past the sunset date. If there's no consequence, "deprecated" quietly means "permanently supported," and the provider team pays for two versions forever.

**Treating the broker as a pet project.** The broker/registry becomes single-point-of-failure infrastructure the moment more than two teams depend on `can-i-deploy` to unblock deploys. Running it on a personal instance, an unmonitored container, or without backups is fine for a pilot and a liability the day it's load-bearing for org-wide release velocity. Migrate it to platform ownership *before* it becomes critical, not after the outage that proves it was.

**Ownership assigned to "the API team" as a catch-all.** A generic "integrations" or "API team" that owns provider verification for services it doesn't actually operate creates a responsibility gap — they get paged for things they can't fix and don't have context on. Ownership should map to the team that owns the deploy button for that service, full stop.

**Rolling out the gate as blocking everywhere on day one.** If you flip `can-i-deploy` to hard-blocking for every service simultaneously, and half of them don't have pacts recorded yet, you've just broken every deploy in the company. Roll out in advisory (non-blocking, logged) mode first, drive pact coverage up, then flip to blocking per-service once coverage is real — otherwise the rollout itself becomes the incident that makes people distrust the whole initiative.

**Confusing adoption metrics for outcome metrics.** "% of services with a broker entry" looks great in a slide and tells you nothing about whether contract testing is actually preventing incidents. Track incidents-prevented and incidents-missed, or you're optimizing for the appearance of governance rather than governance.

**No fallback for broker downtime.** If the only failure mode you've designed for the broker is "it's always up," the first outage either blocks every deploy in the org (bad) or someone quietly disables the gate under pressure and never re-enables it (worse — now you've silently regressed to no coverage). Design the degraded-mode path (manual sign-off) as part of the standard, not as an improvisation during the incident.

**Selling the standard on testing philosophy instead of economics.** Pitching this to leadership as "correctness" or "best practice" invites a values debate you can lose to deadline pressure. Pitch it as insurance against a cost that's already being paid in the form of production incidents and cross-team firefighting — a cost that's currently invisible because it's distributed across incident reviews rather than aggregated into one line item. If you can't name the last integration-break incident and its cost in engineer-hours, gather that before you pitch, not after someone asks for it in the room.

## Terms used

- **Org-wide contract governance** — the policy layer (ownership, mandatory gates, deprecation SLAs, platform-funded broker, outcome metrics) that makes contract testing an enforced organizational default rather than a practice a few teams opt into.
- **Provider obligation** — a provider team's accountability to verify and maintain compatibility for every consumer that depends on it, tracked per-service in a catalog, not per-incident.
- **Mandatory CI gate** — a `can-i-deploy` or breaking-change-linter check that is centrally enforced (via shared pipeline templates) and blocking, with no per-team opt-out.
- **Deprecation SLA** — a fixed timeline (announce date, sunset date, escalation trigger) attached to any schema version being retired, with a technical enforcement mechanism (the gate starts failing) rather than a calendar reminder alone.
- **Expand-contract pattern** (recap from concepts ladder) — the safe migration sequence: expand the schema to support both old and new shape, migrate consumers at their own pace within the SLA window, then contract by removing the old shape once the sunset date passes.
- **Broker as platform infrastructure** — treating the pact broker or schema registry with the same operational rigor (on-call, backups, documented downtime fallback, upgrade cadence) as CI runners or artifact registries, because deploys across the org depend on its availability.
- **Outcome metrics vs. adoption metrics** — adoption measures rollout progress (% of services onboarded); outcome measures whether the practice is actually preventing incidents (incidents prevented vs. missed, SLA adherence, standoff frequency).
- **Deploy standoff** (recap from L07) — the shared-staging failure mode where two teams' deploys are mutually blocked pending manual integration verification; the standard's success is measured partly by this trending to zero.

## Going deeper

- Read the org's own `pact-broker` (or Pactflow) analytics dashboard docs on network graphs and deployment tracking — most of "Step 1: inventory the dependency graph" and "Step 6: outcome metrics" are built-in features you don't need to hand-roll.
- Look at how `../release-management/_index.md` handles versioning and deprecation policy for prior art on SLA structuring outside the contract-testing context specifically — deprecation timelines for public APIs (Stripe's, GitHub's) are a good outside benchmark for what "generous but finite" looks like.
- Cross-reference `../cicd-pipelines/_index.md` for how to structure a shared/reusable pipeline template — the mechanism that makes "mandatory gate" actually mandatory rather than aspirational is a CI/CD platform concern, not a contract-testing concern.
- `../microservices/_index.md` and `../distributed-systems/_index.md` cover the ownership-boundary problems (who owns what, Conway's Law effects on API boundaries) that make "provider obligation to N consumers" a real organizational design question, not just a policy sentence.
- For the economic-defense framing, look at how security teams justify SAST/DAST gates to execs — "shift left" cost arguments (cheap-early-catch vs. expensive-late-catch) are structurally identical to the contract-testing pitch and often already have exec buy-in you can borrow language from.
- If your org is large enough to have multiple brokers (per business unit) rather than one shared instance, research federation patterns — Pactflow and modern schema registries (Confluent Schema Registry, Buf Schema Registry) increasingly support cross-org federation, which becomes relevant past roughly 50+ services.
