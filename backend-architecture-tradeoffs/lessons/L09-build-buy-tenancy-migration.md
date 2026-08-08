# Build vs Buy, Tenancy, and Safe Migration
> **The money, blast-radius, and reversibility rung**: These are the decisions a staff engineer is paid to get right — not because they're the hardest to code, but because they're the hardest to undo.

**Tier:** Expert  ·  **Lesson handle:** Write a build-vs-buy memo with a TCO and lock-in/exit analysis and a recommendation, plus an expand-contract migration plan for one schema or service change that lets the system run both old and new paths and roll back at any step.

---

## Intuition

Imagine you're opening a restaurant. You need a point-of-sale system. You could spend six months building a custom one that fits your workflow perfectly, buy an off-the-shelf product like Toast for $120/month, or hire a managed service that handles the hardware, software, and PCI compliance for you. The code question — "can we build it?" — is never the right question. You obviously can. The right questions are: "What does building it actually cost over three years? What does it cost to leave if we pick wrong? And what is the blast radius if the vendor goes down at 7 PM on a Saturday?"

That is build vs buy. The answer is almost never build, and yet teams build constantly — because engineers are optimists about their own output and pessimists about vendors.

The tenancy question is the restaurant's physical layout: do each of your corporate clients get their own private dining room (silo), a reserved section of the main floor (bridge), or a seat at the shared tables (pool)? The answer shapes your costs, your isolation guarantees, and the blast radius when something catches fire.

The migration question is: once you've made a decision, how do you change it without taking the restaurant dark? The answer is you never close the kitchen — you run the old line and the new line in parallel, test the new one under real load, and only cut over when you trust it. You leave the old burners live until you're certain you'll never need them again.

These three questions — build/buy, tenancy, and safe migration — are the ones that turn into multi-quarter incidents when answered carelessly. This lesson gives you a repeatable method for answering all three.

---

## What's Actually Happening

### Build vs Buy: The Real Costs

The surface trade is capability vs control. The real trade is **total cost of ownership (TCO) vs strategic leverage**.

**TCO has five components:**

1. **Build cost** — engineering time to design, implement, test, and document. Teams chronically underestimate this by 2-4x. A feature that "should take a sprint" is rarely done in a sprint when you count the edge cases, the operational runbook, and the first two outages.

2. **Operational cost** — the ongoing burden once it's live. On-call rotations, monitoring, patching, capacity planning, incident response. For most homegrown infrastructure, this is 30-50% of the original build cost *per year*, forever.

3. **Opportunity cost** — what your team *didn't* build while building this. For a 4-engineer team spending 6 months on a homegrown job queue, the opportunity cost is 6 months of product features. This is almost never in the spreadsheet. It is almost always the decisive number.

4. **Vendor cost** — the sticker price of the bought option, plus seats, plus the support tier you'll actually need when things go wrong at 2 AM. Vendors price for your growth, which means the $500/month line at seed becomes $8,000/month at Series B.

5. **Exit cost** — the cost to leave. Schema migration, data export, retraining, rebuild time. This is the asymmetric risk that makes "just try it" expensive in hindsight.

**Undifferentiated heavy lifting** is the concept that makes the build-vs-buy answer almost always "buy" for infrastructure. If your company's moat is the business logic — the matching algorithm, the pricing model, the recommendation engine — then the queue, the email delivery system, the search index, and the auth layer are all undifferentiated. You get zero strategic advantage from building them better than Kafka, Sendgrid, Elasticsearch, and Auth0. You only get the cost of building them wrong.

The phrase comes from Werner Vogels and it is load-bearing: the question isn't "can we build a better message queue" but "should we?" The answer is almost never yes unless messaging *is* your product.

**Lock-in has three flavors:**

- **API lock-in** — your code calls vendor APIs directly. Exit requires rewriting those call sites. Moderate reversibility; the blast radius is bounded to integration code.
- **Data lock-in** — your data lives in a proprietary format or system with no clean export path. High exit cost. AWS Aurora is fairly portable. A vendor's proprietary graph database with no standard export format is not.
- **Operational lock-in** — your team has optimized entirely around one vendor's tooling, alerting, and deployment model. Switching requires retraining and process change, not just code change. Often underestimated.

An exit analysis asks: if we had to leave in 90 days, what would that actually take? The answer to that question sets the floor on how much leverage the vendor has over you.

### Multi-Tenancy Models

Multi-tenancy is the strategy for serving multiple customers (tenants) from a shared system. There are three canonical models:

**Pool (shared everything)**
All tenants share the same database, the same application instances, and the same infrastructure. Tenant isolation is enforced entirely in application logic — a `tenant_id` column on every table, query filters in every repository method, and very careful access control.

- Cost: lowest — one cluster to run, one database to manage, linear scaling with tenant count
- Isolation: weakest — a query bug, a missing WHERE clause, or a noisy neighbor can affect every tenant simultaneously
- Blast radius: maximum — one bad migration or one runaway query can take down all customers at once
- Right for: early-stage products, SMB SaaS, situations where tenants are low-risk and the team is small

**Silo (isolated everything)**
Each tenant gets their own database instance, their own application deployment, and often their own infrastructure stack. Tenant isolation is physical, not logical.

- Cost: highest — N tenants means N databases, N monitoring setups, N deployment targets
- Isolation: strongest — a data breach at one tenant cannot physically reach another
- Blast radius: minimum — a bad migration on one tenant affects one tenant
- Right for: enterprise SaaS with compliance requirements (SOC2, HIPAA, FedRAMP), high-value accounts willing to pay for dedicated infrastructure, situations where one tenant's load could meaningfully affect others

**Bridge (hybrid)**
Most real systems land here. Small tenants share a pool; large enterprise tenants get silo. The application routes requests to the correct backend based on tenant tier. The bridge is sometimes called "pod architecture" when taken to its logical extreme (Slack uses this).

- Cost: moderate — you pay for the silo tenants' dedicated infra and the pool tenants' shared infra
- Isolation: tiered — enterprise gets physical isolation, SMB gets logical isolation
- Blast radius: tiered — a pool incident affects all pool tenants, a silo incident affects one
- Right for: SaaS products with a meaningful enterprise motion, situations where the top 20% of revenue needs stronger guarantees than the bottom 80%

The decision is partly technical and partly commercial. Your enterprise contracts will tell you what you need. The question "do we need SOC 2 Type II?" often decides silo vs pool before you write a line of code.

### Safe Migration: The Expand-Contract Pattern

The most dangerous migrations are the ones that try to do everything atomically: rename the column, update the application, ship it all at once. These fail because the old schema and the new code have a window of incompatibility, and if you need to roll back, you're stuck.

The expand-contract pattern (also called parallel-change or parallel run) eliminates the atomic window. It works in three phases:

**Phase 1 — Expand**
Add the new thing without removing the old thing. Add the new column alongside the old one. Add the new service endpoint alongside the old one. Add the new table alongside the old one. At the end of this phase, both old and new exist simultaneously. The system is backward compatible: old code still works, new code also works.

**Phase 2 — Migrate**
Dual-write: every write goes to both old and new. Backfill: bring existing data forward into the new shape. Shadow-read: read from new, compare to old, log discrepancies, don't trust the new read yet. Feature-flag cutover: flip traffic from old to new in a controlled way, one cohort at a time, with the flag as your rollback lever.

**Phase 3 — Contract**
Once the new path is trusted and old-path traffic is zero, remove the old thing. Delete the old column, retire the old endpoint, drop the old table. This is the cleanup phase, and it should be treated as a separate deploy, not bundled with anything else.

The key property: **you can roll back at any step in phases 1 and 2**. Rolling back from phase 3 is expensive (you dropped the old thing), so treat phase 3 entry as a one-way door and require explicit sign-off.

```mermaid
stateDiagram-v2
    [*] --> Expand
    Expand --> Migrate: new column or table added, old path still works
    Migrate --> Expand: rollback, flip cutover flag off
    Migrate --> Contract: shadow reads clean, cutover at 100 percent
    Contract --> [*]: old column or table dropped, no rollback
```
*The system is only ever in one phase at a time, and every arrow except the last one is reversible.*

**Dual writes** are the mechanism that keeps both paths alive during phase 2. When a write comes in, you write to both the old table and the new table (or service). You can make this synchronous (write to both in the same transaction, strong consistency, higher latency) or asynchronous (write to old first, emit an event, write to new via the event pipeline, eventual consistency, lower latency, but with a reconciliation problem if the event is lost). The choice depends on whether you can tolerate a window of inconsistency between old and new.

**Shadow reads** let you validate the new path under real production load without exposing its bugs to users. You read from old (that's what the user sees), also read from new in the background, diff the results, and log when they disagree. This is the equivalent of running a new pilot in the jump seat before they fly solo. You accumulate confidence before you commit.

**Feature-flagged cutover** means the switch from old to new is controlled by a runtime flag, not a deploy. You can cut over 1% of traffic, watch the error rate, cut over 10%, watch again, cut over 100%. If anything looks wrong, flip the flag back. No deploy required. This is the difference between a reversible cutover and a prayer.

---

## The Workflow (copy this)

### Part A: Build vs Buy Decision

**Step 1 — Name what you're deciding.**
Write one sentence: "We are deciding whether to build/buy/use a managed service for [X] to serve [use case]." If you can't write that sentence, you're not ready to evaluate.

**Step 2 — Generate at least three options.**
Minimum: build it yourself, buy an off-the-shelf product, use a managed/cloud service. Often there's a fourth: use an open-source project you operate yourself. Don't anchor on the first option anyone suggested.

**Step 3 — Run the TCO for each option over 3 years.**
For each option, estimate:
- Year 0 build/integration cost (in engineer-weeks, converted to salary cost)
- Year 1-3 operational cost (on-call burden, upgrades, incidents, scaling work)
- Year 1-3 vendor cost (if applicable, with growth assumptions)
- Opportunity cost: what does your team *not* build if they build this?

Be honest about the last one. It is always the most important number and teams always leave it blank.

**Step 4 — Run the exit analysis.**
For each option: if you had to leave in 90 days, what would it take? List: data export format, migration effort, retraining, rebuild cost. Score lock-in as Low / Medium / High with a one-sentence justification.

**Step 5 — Score against your criteria.**
Use the criteria sheet from L03. Score each option on the dimensions that actually matter for your system (latency, compliance, team expertise, etc.).

**Step 6 — Write the memo.**
One page. State the decision, the options considered, the TCO comparison (a table is fine), the lock-in scores, the criteria scores, and the recommendation with its two or three decisive factors. Include the dissenting case: what would have to be true for the losing option to be right?

### Part B: Migration Plan

**Step 1 — Define start state and end state precisely.**
"We have a `users.address` text column. We want a normalized `addresses` table with a foreign key." Don't describe the journey yet. Just pin both ends.

**Step 2 — List all the code paths that touch the old shape.**
Read paths, write paths, background jobs, event consumers, reporting queries, external API contracts. If you don't know all of them, find them before you plan the migration.

**Step 3 — Write the expand phase.**
What do you add without removing anything? Write the exact migration script and the exact application change. Test: does old code still work? Does new code also work?

**Step 4 — Write the migrate phase.**
- Dual-write plan: where does the dual-write live (application layer? CDC event? trigger?), and is it sync or async?
- Backfill plan: what SQL or job backfills old data into the new shape? How long does it run? Does it lock tables? Can it run in batches?
- Shadow-read plan: which service, which flag, which metric tells you the new read is correct?
- Cutover plan: what feature flag controls the switch? What percentage ladder do you use (1% → 10% → 50% → 100%)? What metric triggers a rollback?

**Step 5 — Write the contract phase.**
What do you delete? What deploy contains the deletion? Who signs off that old-path traffic is zero before you flip this switch?

**Step 6 — Write the rollback procedure for each phase.**
Phase 1 rollback: revert the migration and the app change. Phase 2 rollback: flip the feature flag, stop the dual write, run a reverse backfill if needed. Phase 3 has no rollback — that's why it requires explicit sign-off.

---

## Produce the Artifact

### Artifact 1: Build vs Buy Memo (skeleton)

```
BUILD VS BUY MEMO
Decision: [What capability are we acquiring?]
Date: [YYYY-MM-DD]
Author: [name]
Status: DRAFT / DECIDED

## Options Considered
1. Build in-house
2. [Vendor/product name]
3. [Managed cloud service]
(add a fourth if relevant)

## TCO Table (3-year horizon)

| Cost Component        | Build      | Buy (Vendor X) | Managed SVC |
|-----------------------|------------|----------------|-------------|
| Year 0 build/integrate| $[eng-wks] | $[eng-wks]     | $[eng-wks]  |
| Year 1 operations     | $[est]     | $[est]         | $[est]      |
| Year 2 operations     | $[est]     | $[est]         | $[est]      |
| Year 3 operations     | $[est]     | $[est]         | $[est]      |
| Vendor fees (Y1-Y3)   | $0         | $[contract]    | $[contract] |
| Opportunity cost      | $[est]     | $[est]         | $[est]      |
| 3-Year Total          | $[sum]     | $[sum]         | $[sum]      |

Notes on opportunity cost: [explain what the team does NOT build in each scenario]

## Lock-In / Exit Analysis

| Option       | Lock-In Type   | Exit Cost | Exit Time | Score  |
|--------------|----------------|-----------|-----------|--------|
| Build        | None           | Low       | N/A       | Low    |
| Vendor X     | API + Data     | [est]     | [est]     | High   |
| Managed SVC  | Operational    | [est]     | [est]     | Medium |

Exit scenario: "If we had to migrate off in 90 days..."
[Write one paragraph per option describing the exit scenario concretely.]

## Criteria Scores (from criteria sheet)

| Criterion          | Weight | Build | Vendor X | Managed SVC |
|--------------------|--------|-------|----------|-------------|
| [Criterion 1]      | [H/M/L]| [1-5] | [1-5]    | [1-5]       |
| [Criterion 2]      | [H/M/L]| [1-5] | [1-5]    | [1-5]       |
| [Criterion 3]      | [H/M/L]| [1-5] | [1-5]    | [1-5]       |

## Recommendation
[State the choice in one sentence.]

Decisive factors:
1. [Most important reason]
2. [Second reason]
3. [Third reason]

Dissenting case: [What would have to be true for the losing option to be right?
This is not devil's advocate theater — it is the honest conditions under which you'd reverse the call.]

## Open Questions / Spikes Needed
- [Any score marked as a guess that a spike should resolve]

## Reviewed by
[Names, dates]
```

### Artifact 2: Expand-Contract Migration Plan (skeleton)

```
MIGRATION PLAN
Change: [One sentence describing start state → end state]
Date: [YYYY-MM-DD]
Author: [name]
Risk level: Low / Medium / High
Rollback owner: [name]

## Affected Code Paths
- [Service/file/query that reads the old shape]
- [Service/file/query that writes the old shape]
- [Background jobs, event consumers, external contracts]

## Phase 1 — Expand (additive only, nothing removed)

Migration script:
  [SQL or code that adds new column/table/endpoint]

Application change:
  [Code that writes to both old and new]

Verify:
  - Old code still passes: [test command]
  - New code also works: [test command]

Rollback:
  - Revert migration: [script]
  - Revert app code: [git revert / flag off]

## Phase 2 — Migrate

### Dual-Write
  Location: [application layer / CDC / DB trigger]
  Mode: sync / async
  Failure handling: [if new write fails, do we fail the whole request or continue?]

### Backfill
  Script: [INSERT INTO new_table SELECT ... FROM old_table WHERE ...]
  Batch size: [rows per batch to avoid table locks]
  Estimated run time: [N hours at M rows/sec]
  Idempotent: yes/no — [explain]

### Shadow Reads
  Flag name: [feature_flag_name]
  What we measure: [metric — diff rate, error rate, latency delta]
  Acceptance threshold: [e.g., <0.01% diff rate sustained over 24h]

### Cutover Ladder
  Step 1: 1% of traffic → watch [metric] for [duration]
  Step 2: 10% of traffic → watch [metric] for [duration]
  Step 3: 50% of traffic → watch [metric] for [duration]
  Step 4: 100% of traffic → watch [metric] for [duration]

Rollback trigger: [if error rate > X% or diff rate > Y%, flip flag back]
Rollback procedure: [flip flag to 0%, stop dual write, run reverse backfill if needed]

## Phase 3 — Contract (one-way door — requires explicit sign-off)

Pre-conditions before entering phase 3:
  - [ ] Old-path traffic at 0% for at least [N days]
  - [ ] Shadow-read diff rate at 0% for at least [N days]
  - [ ] Dual-write stopped and confirmed
  - [ ] Sign-off from: [name(s)]

Cleanup:
  [SQL / code that removes old column / table / endpoint]

Post-verify:
  [Test command confirming old path no longer exists and system is healthy]

Note: There is no rollback from phase 3.
```

---

## A Worked Example

**Scenario:** Your team runs a B2B SaaS product. You currently use a homegrown email delivery system — a Python script that calls SMTP directly, with a queue in Postgres. It's been reliable enough but it has no analytics, bounce handling is manual, and the team spends about 4 hours per week maintaining it. You're evaluating whether to keep it, switch to SendGrid, or switch to AWS SES.

**Build option (status quo):**
- Year 0 cost: already sunk, but the refactor to add analytics would be ~3 engineer-weeks ($15k at blended rate)
- Year 1-3 ops: 4 hr/week × 52 weeks × 3 years × $75/hr = ~$47k
- Opportunity cost: those 3 engineer-weeks could have been spent on a feature customers are asking for
- Lock-in: none — you own the code
- Exit cost: nothing — you built it

**SendGrid:**
- Year 0 integration: 1 engineer-week ($5k)
- Year 1-3 vendor cost: ~$400/month at your current volume, growing to ~$800/month by year 3 = ~$18k total
- Year 1-3 ops: ~1 hr/week (monitoring, occasional support tickets) = ~$12k
- Opportunity cost: lower, since integration is faster
- Lock-in: API lock-in (medium) — exit would require rewriting send/event/webhook integration code, ~1 week
- Exit cost: low; data (bounce lists, unsubscribes) exportable in standard formats

**AWS SES:**
- Year 0 integration: 1.5 engineer-weeks ($7.5k) — more config, but closer to your existing AWS infrastructure
- Year 1-3 vendor cost: ~$0.10/1000 emails — likely ~$3k total at your volume
- Year 1-3 ops: ~1.5 hr/week = ~$18k
- Lock-in: operational lock-in (medium) — AWS ecosystem dependency, but APIs are well-documented and data is yours
- Exit cost: medium — reconfiguring DNS records, bounce webhook handling

**TCO summary:**
- Status quo (build): ~$62k + lost product opportunity
- SendGrid: ~$35k total, no opportunity loss
- SES: ~$28.5k total, slightly more ops burden

**Recommendation:** SendGrid. The TCO is favorable, the integration is the fastest of the three options, and the lock-in risk is low — one week to exit if needed. SES is cheaper but adds AWS operational complexity that isn't already amortized in your team's skill set. The status quo is losing on every dimension: it costs more, has no analytics, and consumes engineering time that should go to product.

**Dissenting case:** If you anticipate reaching 50M emails/month within 18 months, SES's per-email pricing becomes meaningfully cheaper than SendGrid's volume tiers and the operational investment pays back.

---

**Migration scenario:** Your `users` table has a `full_name` text column. You're migrating to `first_name` and `last_name` as separate columns. You have a Rails API, a React frontend, and a nightly reporting job.

**Phase 1 — Expand:**
```sql
ALTER TABLE users ADD COLUMN first_name VARCHAR(255);
ALTER TABLE users ADD COLUMN last_name VARCHAR(255);
```
Application change: UserModel writes to `full_name` AND parses it into `first_name`/`last_name` on every write.
Verify: existing tests pass, new columns populated on new writes.

**Phase 2 — Migrate:**
- Dual-write: application layer, synchronous. If the split-name write fails, surface the error (don't silently swallow it).
- Backfill: `UPDATE users SET first_name = split_part(full_name, ' ', 1), last_name = split_part(full_name, ' ', 2) WHERE first_name IS NULL;` Run in batches of 5,000 rows overnight.
- Shadow reads: Add a `shadow_name_split` flag. When on, read from `first_name`/`last_name` in the background, compare against `full_name` parse, log diffs. Run for 48 hours.
- Cutover ladder: 1% → 10% → 100% of user-facing reads. Rollback trigger: any diff rate above 0.5% in production.

**Phase 3 — Contract (after 7 days at 100% with zero diffs):**
```sql
ALTER TABLE users DROP COLUMN full_name;
```
Pre-condition: reporting job has been updated to use `first_name || ' ' || last_name`, confirmed by QA.

---

## Pitfalls

**Pitfall: The TCO spreadsheet omits opportunity cost.**
Every homegrown system comparison leaves the opportunity cost blank because it's hard to quantify. This is the mistake. When a 3-engineer team spends 6 months building a search index, the opportunity cost is approximately 18 engineer-months of product work. Convert that to revenue impact. Even a rough estimate is better than zero.

**Fix:** Force yourself to write one sentence: "If we build this, we don't build X." Then ask whether your business would rather have the homegrown infrastructure or X. That sentence usually decides the question.

**Pitfall: Treating all lock-in as equivalent.**
Teams either dismiss lock-in entirely ("we can always migrate") or treat any vendor dependency as catastrophic. Both are wrong. API lock-in is usually recoverable in weeks. Data lock-in in a proprietary format without export tooling can be a multi-year problem.

**Fix:** Score lock-in by type and by exit cost, not as a single dimension. A vendor with well-documented data export APIs and standard formats has low data lock-in even if the API surface is large.

**Pitfall: Skipping the exit analysis because you're excited about the vendor.**
Vendor demos are optimized to make you excited. The exit analysis is the question you ask when you're not excited — when you're annoyed, overcharged, and need to leave in 90 days.

**Fix:** Write the exit analysis before the vendor demo, not after.

**Pitfall: Pool tenancy with missing tenant filters.**
The most common pool-tenancy bug is a query that forgets the `tenant_id` WHERE clause. This is a data breach. It happens in code review, in one-off scripts, in reporting queries written by people who aren't thinking about multi-tenancy.

**Fix:** Push tenant scoping into the ORM or query builder so it's impossible to forget. In Rails: default scopes on every model. In Django: custom managers. In raw SQL shops: row-level security in Postgres. Make the safe path the easy path.

**Pitfall: Running the contract phase without confirming old-path traffic is zero.**
Teams are impatient. They flip the cutover to 100%, wait two days, and delete the old column. Then a background job that runs monthly hits the missing column. Or an external partner's API integration that nobody knew about starts failing.

**Fix:** Don't enter phase 3 until you have explicit confirmation that every code path touching the old shape has been updated. Search the codebase. Check your API analytics. Check your event consumers. Check your batch jobs. Then wait the full N-day confirmation window before you drop anything.

**Pitfall: Async dual-writes without reconciliation.**
If you dual-write asynchronously and the event is lost, the new datastore diverges silently. You discover this during the shadow-read phase (or worse, after phase 3 cleanup when you discover the new table has 3% fewer rows than you expected).

**Fix:** Either use synchronous dual-writes (simpler, slightly slower), or build a reconciliation job that periodically counts and spot-checks the two stores and alerts on divergence.

**Pitfall: Feature flags that can't be rolled back quickly.**
If your cutover flag requires a deploy to flip, it's not a feature flag — it's a config variable. In an incident, a deploy takes 15-20 minutes. A real feature flag flips in under a second.

**Fix:** Use a proper feature flag system (LaunchDarkly, Unleash, Flipt, or a simple Redis-backed flag) that evaluates at runtime without a deploy. Your rollback SLA is only as fast as your flag flip.

---

## Terms Used

- **TCO (total cost of ownership)** — The full cost of a system over its lifetime: build, operational, vendor fees, and opportunity costs. Not just the sticker price.
- **Undifferentiated heavy lifting** — Infrastructure work that is necessary but provides no competitive advantage because everyone needs it (queues, auth, email delivery, search). The canonical reason to buy rather than build.
- **Lock-in** — The degree to which switching away from a vendor or architecture requires costly migration. Comes in API, data, and operational flavors.
- **Exit analysis** — A concrete description of what it would take to leave a vendor or architecture in a fixed time window (e.g., 90 days). The forcing function for honest lock-in assessment.
- **Opportunity cost** — What your team gives up by spending time on one thing instead of another. Almost always the most important TCO line and almost always left blank.
- **Pool tenancy** — A multi-tenancy model where all tenants share the same database and infrastructure, isolated only by application logic.
- **Silo tenancy** — A multi-tenancy model where each tenant gets dedicated, physically isolated infrastructure.
- **Bridge tenancy** — A hybrid multi-tenancy model routing tenants to pool or silo based on tier or requirements.
- **Expand-contract pattern** — A migration strategy that adds new things before removing old things, keeping both valid simultaneously and enabling rollback at every step. Also called parallel-change.
- **Dual write** — Writing to both the old and new data stores or schemas simultaneously during migration, to keep them in sync during the transition window.
- **Shadow read** — Reading from the new path in the background while still serving the user from the old path, used to validate correctness under real production load without user impact.
- **Feature-flagged cutover** — Moving traffic from old to new via a runtime flag rather than a deploy, so rollback takes seconds rather than minutes.
- **Backfill** — A job that migrates existing data from the old shape into the new shape, typically run in batches to avoid table locks or performance impact.
- **Blast radius** — The scope of impact if something goes wrong. Silo tenancy has a small blast radius (one tenant); pool tenancy has a large one (all tenants).

---

## Going Deeper

**On build vs buy:** Read "The Build-vs-Buy Decision" chapter in Will Larson's *An Elegant Puzzle*. For TCO modeling, Brendan Burns' notes on platform engineering TCO are practical and unsentimental. For lock-in specifically, Martin Fowler's bliki entry "Vendor Lock-In" is the canonical framing.

**On multi-tenancy:** The AWS SaaS Factory whitepapers are detailed and vendor-neutral enough to be useful regardless of your stack. Notion's engineering blog post on their database architecture is a good case study in pool-to-silo evolution as enterprise requirements emerged.

**On migrations:** Martin Fowler's *Refactoring Databases* (Pramod Sadalage co-authored) is the textbook. The expand-contract pattern is covered in depth. For zero-downtime database migrations specifically, Braintree's engineering blog series on Postgres migrations under load is practical and battle-tested.

**Practice:** Take a dependency in your current system — a third-party API, a library, a managed service — and write the exit analysis for it. How long would it take to leave? What does that tell you about your current lock-in posture? Then find one schema migration in your backlog and write the expand-contract plan for it, including the feature flag and the rollback trigger.

**Bridge to L10:** Every decision in this lesson — build vs buy, tenancy model, migration path — is now an input to the final rung. In L10, you will bring the full set of architectural decisions together into a single defensible case, sequence the decisions that are coupled to each other, and stand in front of a tough review owning every dial position you chose and why. The skill you built here — writing down your reasoning before you're asked for it — is exactly what separates a good architecture review from a great one.
