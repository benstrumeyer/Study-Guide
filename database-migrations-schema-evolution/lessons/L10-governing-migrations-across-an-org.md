# L10 — The Architect: Governing Migrations Across an Org

## Intuition

Everything in L01 through L09 assumed a single team, a single service, and a single engineer who understood the whole blast radius of a schema change. That assumption dies the moment an org crosses roughly 15-20 engineers or 5-6 services sharing infrastructure. At that scale you stop asking "is this migration safe" and start asking "how do we make it structurally hard for an unsafe migration to reach production without someone who understands the risk looking at it first."

This is the shift from craft to governance. A senior engineer writes a good migration. A staff engineer designs the system that makes it statistically improbable for a *bad* migration to ship, without slowing every team down to the pace of the most cautious reviewer. The job is no longer "know the right answer" — it's "build the guardrails, the shared vocabulary, and the paved road so that a mid-level engineer on a team you've never talked to gets the same safety a principal engineer would have given themselves."

Think of it like city planning versus architecture. L01-L09 taught you to design a good building. This lesson is about zoning laws, building codes, and permit review — the stuff that keeps one bad building from taking down the block, at a scale where you can no longer personally inspect every construction site.

Put concretely: a senior engineer facing a risky migration asks "how do I write this safely?" — they reach for expand-contract, they pick the right online DDL tool, they write a rollback plan. A staff engineer facing the same org-wide problem asks a different question entirely: "of the forty engineers who will write a migration like this next quarter, how many will independently reach for the right tool without being told, and what happens to the other thirty?" The senior engineer's skill doesn't transfer by osmosis — it transfers by being encoded into a process that catches the gap between what people know and what the org needs everyone to know, every time, regardless of who's on call that day.

## What's actually happening

Three forces converge as an org grows, and each one independently breaks the "trust the engineer" model that works fine on a five-person team.

**Blast radius decouples from authorship.** A migration on `orders` written by the Payments team can lock a table that Fulfillment, Analytics, and the nightly ETL job all depend on. The person writing the `ALTER TABLE` may not know those three other consumers exist. Tribal knowledge ("don't touch `orders` between 2pm and 4pm, that's when the batch job runs") doesn't scale past the handful of people who lived through the last incident.

**Review quality becomes bimodal.** Some engineers internalize L02 (locking), L05 (expand-contract), and L07 (online DDL tooling) as instinct. Others are three weeks into the job and don't know that `ALTER TABLE ... ADD COLUMN ... DEFAULT` rewrites the whole table on their particular Postgres version. Without a structural review process, migration safety becomes a function of who happened to write the PR and who happened to review it — a coin flip dressed up as engineering judgment.

**Nobody owns the shared tables.** In a monolith or a service-owns-its-database microservice world, ownership is implicit — the team that owns the service owns the schema. But most orgs have a handful of tables that don't fit that model: a central `users` table, a `feature_flags` table three teams write to, a legacy `orders` table nobody has fully decomposed yet. These tables are *everyone's* and therefore *no one's*. Migrations against them are where the worst incidents happen, because the migration author reasons about their own use case and nobody reasons about the other four.

Governance is the answer to all three: a review process that catches risk regardless of who's on either side of the PR, an ownership model that gives shared tables an actual owner (or an actual joint-review requirement), and — eventually — a self-service platform that encodes L01-L09 into tooling so the safe path is also the easy path.

A worked incident makes the abstraction concrete. Team Growth wants to add an index on `users.last_active_at` to speed up a new re-engagement query. They write a clean, correct migration using their engine's online index build — by every lesson in L02 and L07, this is a textbook-safe change. What they don't know: Team Billing runs a nightly reconciliation job that does a full table scan against `users` between 1am and 3am, and the index build, though "online" with respect to locking, still consumes significant I/O and briefly doubles write amplification on that table while it's building. The two operations collide, the reconciliation job times out, and Billing's on-call gets paged for a job that "just stopped working" with zero visibility into why. Nothing here was a mistake in the sense L01-L09 talk about — the migration itself was well-formed. The failure was purely organizational: no mechanism existed for Growth to know Billing depended on that table's I/O profile at that hour, and no mechanism existed for Billing to have a say before the change shipped. That is precisely the gap governance closes, and it's why "the migration was technically correct" is not the same question as "was this migration safe to ship."

## The workflow

Org-level migration governance is built in layers, roughly in this order, because each layer depends on the one below it existing first.

**1. Establish the migration inventory and history table as a first-class asset.** Every service's `schema_migrations` (or equivalent) table, plus a central index of *which migrations touched which tables*, becomes queryable. You cannot govern what you cannot see. If Team A doesn't know Team B ran a migration against a shared table last Tuesday, you have no coordination — you have hope.

In practice this is usually a small cross-service scraper: a scheduled job that reads each service's migration directory (or its `schema_migrations` table via a read replica) and writes a normalized record — service, table(s) touched, operation type, author, timestamp — into a central store. It doesn't need to be sophisticated. What it enables is the question that governance is built to answer: "who else has touched `users` in the last 90 days, and were any of those migrations high-risk?" Without this index, that question takes an afternoon of Slack archaeology. With it, it's a query, and it's the first thing the shared-table council (step 3) should run before approving any change.

One normalized record, written by the scraper each time a migration applies anywhere:

```json
{
  "service": "orders-service",
  "migration": "0047_drop_legacy_status",
  "tables_touched": ["orders"],
  "operation_type": "drop_column",
  "author": "j.chen",
  "applied_at": "2026-07-01T16:03:57Z",
  "tier": "high"
}
```

**2. Classify migrations by risk tier, not by size.** A one-line migration that adds a `NOT NULL` column with no default to a 200M-row table is high risk. A 40-line migration that adds three new tables nobody reads from yet is low risk. Risk tiers should be mechanically detectable where possible:

| Tier | Signal | Review requirement |
|---|---|---|
| **Low** | New table, new nullable column, additive index built online, migration touches only tables owned solely by the requesting team | Standard code review (1 approver) |
| **Medium** | Column type change, backfill under 10M rows, index rebuild on a table under moderate write load, touches a table with 2+ consumer teams | Standard review + async sign-off from a migration-literate reviewer (see rotation, below) |
| **High** | Touches a shared/central table, drops or renames a column/table, changes a constraint on a hot table, any operation without a known-safe online path on the current engine version | Synchronous review with the shared-table owner + scheduled rehearsal (L08) + rollback plan (L03) documented in the PR |

This table is the seed of the review checklist you'll produce as the artifact.

**3. Build the shared-table ownership model.** For every table with more than one consuming team, assign one of three governance modes:

- *Single owning team, others are guests.* The owning team reviews all migrations; guest teams request changes through them. Works when one team is clearly primary (e.g., Payments owns `transactions`).
- *Joint council.* No single team owns it; a standing small group (one rep per consuming team) reviews changes. Works for genuinely shared infrastructure tables like `users` or `feature_flags`.
- *Frozen / migration-only-by-platform-team.* The table is legacy, load-bearing, and too dangerous for ad hoc changes. Only a designated platform/DBA-adjacent team can migrate it, and everyone else goes through them. This is a deliberate bottleneck, chosen because the alternative (open access) has already caused an incident.

Write the mode down per table. An unwritten ownership model is the same as no ownership model the day someone new joins.

Choosing between the three modes is itself a decision worth making explicitly rather than by default:

| Signal | Choose |
|---|---|
| One team clearly created the table and still does 80%+ of the writes | Single owning team |
| Multiple teams write to it, none dominant, table is actively evolving | Joint council |
| Table is legacy, poorly understood, and has caused an incident before | Frozen / platform-only |
| Table is read by many teams but written by exactly one | Single owning team (readers don't get veto, but do get advance notice) |
| Table's schema is stable and rarely changes at all | Any mode is fine — the mode matters far less than the review checklist once change frequency is low |

The table is not permanent. A table that starts as a Frozen legacy asset because of a past incident should graduate back to Single-owner or Joint-council once it's been decomposed or stabilized — otherwise the "deliberate bottleneck" becomes an accidental one, and the platform team ends up doing every other team's migrations forever, which doesn't scale either.

**4. Stand up the review process as a gate, not a suggestion.** This usually means: a CODEOWNERS-style mechanism (or CI check) that requires sign-off from the relevant owner/council for medium+ tier migrations before merge, plus a lightweight async Slack/ticket protocol for low-tier ones so you're not creating a bottleneck for genuinely safe changes. The single biggest governance failure mode is a process so heavy that engineers route around it — so the low tier must stay fast, or people will misclassify high-risk changes as low-risk just to avoid the queue.

Staff the migration-literate reviewer role as a rotation, not a single person. A named DBA or "migration czar" becomes both a bottleneck (one person cannot review every medium-tier PR org-wide once you're past a few dozen engineers) and a single point of knowledge failure (they leave, and the org's migration safety walks out the door with them). A rotation of 4-6 senior engineers, one week on at a time, drawn from different teams, spreads the load and — as a side effect — spreads the L01-L09 knowledge itself. Rotating reviewers also naturally surface the "nobody told me this table was shared" gaps, because a reviewer from a different team will ask questions the requesting team's own reviewers wouldn't think to ask.

**5. Instrument the process so you can tell if it's working.** Track a small number of numbers monthly: the tier distribution (what fraction of migrations land in each tier — a healthy org should see the bulk in Low), median time-to-merge per tier (is Medium's 1-business-day SLA actually being met, or is it silently becoming three days), and incident count attributable to migrations (did a High-tier migration still cause a page, and if so was it despite the process or because the process missed something). These numbers are the feedback loop that keeps the tiering and checklist calibrated to reality instead of ossifying into whatever seemed right the day the doc was written.

**6. Define the escalation path before you need it.** When a migration goes bad in production — a lock that won't release, a backfill that's saturating replica I/O, a dropped column something still reads — there needs to be a pre-agreed answer to: who has the authority to kill it, what's the kill command for this specific tool (`ALTER TABLE ... ; KILL <pid>;` for a raw DDL, or `gh-ost -kill` for a shadow-table tool that's mid-copy), and who gets paged. This is L03's rollback thinking applied at the incident-response layer (see the `incident-response` and `sre-reliability-engineering` corpus guides) — decided in advance, not improvised at 2am by whoever's on call and has never seen this migration before.

**7. Invest in the self-service platform last, once you know what to encode.** Steps 1-6 are process. Once the org has run that process for a few months, you know exactly which mistakes keep recurring and exactly which checks a human is doing by rote. That's what you automate — not before, or you'll build the wrong tool.

## Produce the artifact

Below is a real org-level migration governance doc — the kind you'd publish to an internal wiki and actually enforce via CI/CODEOWNERS, not a document that exists to be read once and forgotten.

```markdown
# Migration Governance — Engineering Org

Owner: Platform/Data Infra team. Last reviewed: quarterly, next review 2026-10-01.

## 1. Scope
Applies to any schema-changing migration (DDL, or DML that touches
>100k rows) against a production database, regardless of language or
framework. Does not apply to per-service local/dev-only migrations.

## 2. Risk tiers and required review

| Tier | Auto-detected signal (CI) | Required sign-off | SLA |
|------|---------------------------|--------------------|-----|
| Low    | Additive, single-team-owned table, no full rewrite (see L02 lock table for your engine) | 1 code reviewer | none — merge on approval |
| Medium | Type change, backfill 1k–10M rows, 2+ consumer teams | 1 code reviewer + migration-rotation reviewer | 1 business day |
| High   | Shared/frozen table, drop/rename, no known online path, backfill >10M rows | Table owner/council + migration-rotation reviewer, synchronous review meeting | scheduled, min. 2 business days notice |

CI tags the PR's tier automatically from the migration file's DDL
(see `scripts/classify_migration.py`); authors may not self-downgrade
a tier. Upgrading a tier (author believes it's riskier than detected)
is always allowed.

## 3. Required review checklist (attach to every medium/high PR)
- [ ] Migration is forward-only in prod; down-migration exists and was
      tested locally, OR rollback strategy is documented if irreversible (L03)
- [ ] Lock behavior identified for the target engine/version — metadata-only
      or full rewrite? (L02) If full rewrite on a hot table, an online
      tool (gh-ost/pt-osc or native online DDL) is used instead (L07)
- [ ] If this is a breaking schema change, it follows expand-contract —
      this PR is the additive/expand half only (L05)
- [ ] Backfills are batched, throttled, resumable, and idempotent;
      checkpoint mechanism named (L06)
- [ ] Deploy/migrate ordering confirmed compatible with N-1/N+1 code
      running against old and new schema simultaneously (L04)
- [ ] Rehearsed against a production-shaped copy (staging with real
      row counts, or explicit reasoning for why that wasn't needed) (L08)
- [ ] Blast radius named: every known table/index touched, every known
      consumer (service, ETL job, reporting query) that reads it
- [ ] Rollback/kill command for this specific migration is written out
      in the PR description, not "we'll figure it out"

## 4. Shared-table ownership registry
| Table | Mode | Owner/Council | Notes |
|---|---|---|---|
| `users` | Joint council | 1 rep each: Auth, Billing, Growth | Weekly async review thread |
| `orders` | Single owner | Payments | Others file requests via #payments-migrations |
| `feature_flags` | Joint council | 1 rep each: Platform, any team w/ active flag | High traffic table — index changes require rehearsal |
| `legacy_accounts` | Frozen | Platform/Data Infra only | Pre-2023 schema, decomposition project tracked separately |

Adding a table to this registry is required once a second team starts
writing to (not just reading from) a table it doesn't own.

## 5. Escalation path — bad migration in production
1. **Detect**: alert fires (replica lag, lock wait timeout spike, query
   latency SLO breach) or on-call notices manually.
2. **Kill authority**: the on-call engineer for the *database*, not the
   migration author, has standing authority to kill immediately —
   no approval needed to abort a running migration.
3. **Kill mechanism** (documented per tool):
   - Native DDL: identify PID via `SHOW PROCESSLIST` / `pg_stat_activity`,
     `KILL <pid>` / `pg_cancel_backend(<pid>)`.
   - gh-ost: `gh-ost -kill` panic file, or send the documented signal;
     shadow table is left behind, cleanup is a follow-up, not urgent.
   - pt-osc: triggers must be dropped manually if killed mid-run —
     runbook link: <internal>.
4. **Notify**: page the migration author + their team lead + the
   table's registered owner (section 4) within 5 minutes of kill.
5. **Postmortem**: any High-tier migration that gets killed in prod is
   an automatic postmortem, written within 2 business days, reviewed
   by the migration-rotation group. Findings feed back into section 2
   (should this class of change have been a higher tier?) and section 6.

## 6. Self-service platform roadmap
Goal: make the checklist in section 3 something the tooling verifies,
not something a human re-derives from memory every time.

- **Phase 1 (now — manual, this doc)**: risk tiers, checklist, ownership
  registry all exist as reviewed process. CI auto-tags tier.
- **Phase 2 (Q3)**: `migrate lint` CLI — static analysis of the migration
  file that flags lock-risk operations per engine/version (L02),
  detects missing down-migration, detects backfills without batching.
  Runs in CI, blocks merge on High-tier findings without an override.
- **Phase 3 (Q4)**: `migrate rehearse` — one command spins up a
  production-shaped copy (sampled/anonymized), replays the migration,
  and reports timing, lock duration, and row-count deltas into the PR
  automatically. Replaces ad hoc staging rehearsal (L08).
- **Phase 4 (next FY)**: self-service shared-table request flow — author
  fills a short form, tool routes to the correct owner/council from the
  registry (section 4), schedules the sync review, and generates the
  checklist pre-filled from static analysis. Reduces the "I didn't know
  who to ask" failure mode to zero.
- **Non-goal**: full auto-approval of High-tier migrations. The platform's
  job is to make the human review faster and better-informed, not to
  remove it — shared-table migrations keep a human in the loop indefinitely.

## 7. Ownership of this document
Platform/Data Infra owns this doc. Any team may propose changes via PR;
changes to section 2 (tiers) or section 4 (registry) require sign-off
from at least two other teams' leads, since both sections constrain
everyone's velocity.

## 8. Health metrics (reviewed monthly by Platform/Data Infra)
- Tier distribution: target 70%+ Low, <10% High. A drift toward High
  means either real risk is rising (more shared-table changes — check
  if decomposition work would help) or the classifier is over-firing.
- Median time-to-merge per tier vs. SLA in section 2. Medium tier
  consistently blowing its 1-day SLA means the rotation (section 3,
  step 4 of the workflow) is understaffed.
- Migration-caused incidents per quarter, split into "process was
  followed and still failed" vs. "process was skipped or misapplied."
  The first kind means the checklist has a gap; the second means
  enforcement (CI gating) has a gap. They get different fixes.
- Escalation-path activations: how often section 5 actually gets
  invoked, and whether the kill happened within the 5-minute notify
  window. A near-zero count for 2+ quarters is a signal to consider
  a tabletop drill — an escalation path nobody has exercised recently
  is a plan, not a capability.
```

That document is deliberately short enough to read in ten minutes and specific enough to enforce in CI. Everything in sections 2 and 3 traces back to a concept from L01-L09 — governance isn't a new body of knowledge, it's packaging the earlier lessons into something an org can run without every engineer having independently read this whole guide.

## Pitfalls

**Writing a governance doc nobody enforces.** A checklist that lives in a wiki and isn't wired into CODEOWNERS or CI is a suggestion, and suggestions get skipped under deadline pressure — which is exactly when they're needed most. If section 2's tiers aren't mechanically gating the PR, you don't have governance, you have a reading assignment.

**Over-tiering everything to High.** The failure mode opposite to "no process" is "so much process nothing ships." If every migration requires synchronous review, engineers will either stop making necessary schema changes or start doing them outside the process (raw SQL run by hand against prod — the single worst outcome). Keep the Low tier genuinely fast, and audit the tier distribution quarterly; if 80% of migrations are landing in Medium/High, your classifier or your table-ownership boundaries are wrong.

**Ownership registry that's stale.** Teams reorg, tables get new consumers, old owners move on. A registry that isn't reviewed on a cadence (quarterly, tied to a specific owning team) silently degrades into the same "everyone's table, no one's table" problem it was built to solve. Put a review date on the document itself, as in the example above.

**No kill authority granted in advance.** If the escalation path requires the migration author's approval to abort — and the author is asleep, in a meeting, or the one who introduced the bug and is now panicking — you've built an escalation path that doesn't escalate. Kill authority has to sit with the on-call rotation for the database, independent of who wrote the migration.

**Building the self-service platform before you have the process.** Teams with more platform-engineering appetite than governance discipline sometimes jump straight to "let's build a migration tool" without first having lived through a few incidents and a few months of manual review. The tool ends up encoding guesses about what matters instead of the actual recurring failure modes. Phase the roadmap the way the artifact does — process first, automation second, and let the automation's scope be dictated by what you've actually seen go wrong.

**Treating the shared-table council as a rubber stamp.** A joint-review group that approves everything because no one wants to be the blocker is worse than no review — it creates false confidence. The council's job includes saying no, and that has to be a survivable outcome for the requesting team (i.e., there's a path to get an urgent change through faster, like an expedited High-tier review, rather than a hard no with no alternative).

**Ignoring the "why did this take three sign-offs for a one-line change" complaint.** If engineers are frustrated by the process, that's signal, not noise. Sometimes it means the tiering is miscalibrated (fix the classifier). Sometimes it means the underlying tooling (Phase 2/3 in the roadmap) hasn't caught up yet and humans are doing what a linter should. Either way, governance that isn't periodically revisited against real complaints ossifies into bureaucracy that people build workarounds for.

**Classifying by author instead of by change.** It's tempting to wave a senior engineer's migration through without the checklist because "they know what they're doing." This defeats the entire point of a mechanical risk tier — a senior engineer is exactly as capable of missing a shared consumer they've never worked with as a junior one, and a review process with informal seniority carve-outs will, over time, train your most experienced people to skip the parts of the checklist (blast-radius naming, rollback documentation) that exist precisely to catch what an individual can't see alone. The tier should be a property of the migration, never of who's submitting it.

**One governance doc trying to serve every engine and every team's tooling.** An org running Postgres, MySQL, and SQL Server side by side cannot have a single lock-behavior appendix — L02's "does this rewrite the table" answer differs by engine and version. If the governance doc hand-waves this ("check if the operation is safe" with no per-engine detail), engineers on the less-common engine will either guess wrong or ignore the doc entirely because it clearly wasn't written with them in mind. Either maintain per-engine appendices or scope the doc explicitly to the engines it actually covers and say so.

## Terms used

- **Org-level migration governance** — the combination of risk tiering, review process, ownership model, and tooling investment that makes migration safety a property of the *system* rather than of whichever individual happens to be involved in a given PR.
- **Cross-team shared-database coordination** — the practice of explicitly tracking which teams consume a table they don't own, and routing schema changes to that table through a process all consumers have visibility into, rather than relying on the author to independently know every downstream reader.
- **Migration review process** — the mechanized gate (CI tiering, required reviewers, checklists, SLAs) that determines how much scrutiny a given migration gets before it merges, calibrated by risk rather than by size or by who wrote it.
- **Self-service migration platform** — tooling (linting, automated rehearsal against production-shaped data, request routing to the correct owner) that encodes the org's accumulated migration-safety knowledge so that a correct, safe migration is also the path of least resistance, without removing human review from genuinely high-risk changes.
- **Shared-table ownership model** — the explicit assignment of one of a small set of governance modes (single owner, joint council, frozen/platform-only) to any table with more than one consuming team, written down and periodically reviewed.
- **Risk tier** — a classification (e.g., low/medium/high) applied to a migration based on mechanically detectable signals (lock behavior, table sharing, row counts, reversibility) that determines the required review depth, distinct from and more useful than classifying by line count or author seniority.
- **Escalation path** — the pre-agreed sequence of detection, kill authority, kill mechanism, and notification that governs what happens when a migration goes wrong in production, designed so no one is improvising authority or commands during an incident.

## Going deeper

- Every concept referenced in the checklist and pitfalls sections traces back to an earlier rung in this guide: locking (`./L02-reading-the-lock-behind-the-alter.md`), reversibility (`./L03-writing-migrations-you-can-undo.md`), deploy/migrate decoupling (`./L04-decoupling-deploy-from-migrate.md`), expand-contract (`./L05-the-expand-contract-pattern.md`), backfills (`./L06-backfills-moving-data-safely.md`), online DDL tooling (`./L07-choosing-online-schema-change-mechanism.md`), migration testing (`./L08-testing-migrations-like-production-code.md`), and cutover mechanics (`./L09-the-cutover-dual-writes-shadow-reads.md`). If any checklist item above feels unfamiliar, that's the lesson to go back and read — this one assumes you've internalized all nine.
- Start with `./L01-what-a-migration-actually-is.md` if you're arriving at governance without the foundational model of what a migration is and why it's versioned code in the first place.
- For the incident-response mechanics referenced in the escalation path (paging, postmortem structure, on-call authority), see `../incident-response/_index.md` and `../sre-reliability-engineering/_index.md` — this lesson only covers what's migration-specific.
- For how release trains, feature-flag rollout, and deploy pipelines interact with the deploy/migrate decoupling this whole guide depends on, see `../release-management/_index.md` and `../cicd-pipelines/_index.md`.
- For how to design services and shared tables so fewer things end up needing a joint-review council in the first place, see `../backend-architecture-patterns/_index.md`, `../microservices/_index.md`, and `../data-modeling/_index.md` — good service boundaries and good schema design are governance's best force multiplier, because they shrink the set of tables that need the heaviest tier of review.
- For the CI-gate mechanics (automated migration linting, gating merges on generated checks) see `../testing-in-ci/_index.md`.
- For engine-specific lock behavior referenced by the classifier in section 2 of the artifact, see `../postgresql/_index.md`, `../sql-server/_index.md`, and `../database-internals/_index.md`.
- If your org runs backfills or migration jobs through an async worker system rather than inline in the deploy, see `../background-jobs/_index.md` for how to govern *those* the same way — the risk-tiering logic in this lesson applies just as well to a backfill queued as a job as to one run via a migration file.
