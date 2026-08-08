# L10 — Test Data as an Organizational Platform

## Intuition

Nine lessons in this guide have been about a single team's relationship with its own test data: how one codebase builds it, isolates it, resets it, seeds it, scales it, anonymizes it, freezes it into golden files, and keeps it in sync across environments. This lesson is about what happens when you zoom out to thirty teams, each of whom independently reinvented all nine of those answers — some well, most not.

Picture a mid-size engineering org, six months after a growth spurt. Team A hand-rolls SQL `INSERT` scripts in every test file. Team B built a genuinely good factory library — but only Team B knows it exists. Team C copies a snapshot of the production database to their laptops every Monday because "it's the only way to get realistic data," and nobody has asked whether that snapshot contains real customer emails. Team D's CI suite takes fourteen minutes because every test truncates and reseeds the entire schema. Team E's demo environment has been quietly diverging from what CI tests for eight months, so "works in demo" and "passes CI" have stopped meaning the same thing.

None of these are code bugs. Each team's tests pass. Each team, in isolation, made locally reasonable decisions. The failure is at a level above any single codebase: nobody owns test data as a *thing*, so nobody notices it costing the org weeks of duplicated effort, a live PII exposure risk, and a slow bleed of trust between teams who can no longer tell whether "the tests pass" means anything durable.

This is the lesson where you stop being the engineer who solves this for one team and become the person who solves it for the org: you build (or curate) shared tooling that makes the right thing the easy thing, you assign a name to who owns it, you write down the standard everyone is expected to follow, and you periodically go looking for where reality has drifted from that standard. This is the same shift design-docs-adrs asks of you when architecture decisions stop being "whatever the last person who touched this decided" and become something written down, owned, and revisited.

## What's actually happening

Three forces make test data infrastructure a genuine platform problem rather than "just testing hygiene," and understanding each one tells you what to actually build.

**It is a coordination problem, not a knowledge problem.** By the time an org has thirty engineers, someone on the team almost certainly already knows the right pattern — a senior engineer who's seen hermetic tests done well, a person who wrote a great seed script on a previous team. The problem isn't that the knowledge doesn't exist; it's that there's no mechanism for it to reach the twenty-nine people who don't have it, and no incentive for any one team to build shared infrastructure instead of a local workaround that unblocks them today. This is a classic tragedy-of-the-commons shape: shared test-data tooling is a public good that benefits everyone but whose cost falls on whichever team builds it first, so left to market forces, nobody builds it and everyone pays the tax repeatedly.

**It compounds, and the compounding is invisible until it isn't.** A team reinventing a factory library costs a few days once. Thirty teams each losing a few days is measured in engineer-weeks, but it never shows up as a line item anywhere — it's smeared across every team's velocity as "testing takes longer than it should," which is easy to shrug off individually and easy to miss entirely in aggregate, because no one person or dashboard is positioned to see the total. The PII case compounds worse: a masking gap in one seed script that copies from production is not a "someday" risk, it's a live liability sitting in however many laptops and CI logs have run that script since it was written, and it stays invisible until an audit, a breach, or a compliance review finds it — see PII-safe data (L07) for the mechanics, but the organizational point here is that without an audit function, nobody is even looking.

**Ownership without authority produces theater, and authority without service produces resentment.** A "test data working group" that writes a wiki page and has no mandate to enforce it, no roadmap, and no engineer hours allocated to build tooling produces a document nobody reads and a slow drift back to status quo — this is governance theater. The opposite failure is a platform team that mandates a tool via top-down decree without making that tool genuinely easier to use than the workaround it's replacing — teams route around it, and the mandate becomes a compliance checkbox instead of an actual adoption. The only version that works is a **service model**: a small owning team builds tooling good enough that using it is the path of least resistance, and the standard exists to codify what "good" means and to give the owning team a mandate to say no to regressions, not to give them a stick to enforce compliance with mediocre tools.

### The four org-level failure modes, named

| Failure mode | What it looks like | Root cause | Fix pattern |
|---|---|---|---|
| **Reinvention tax** | Every team builds its own factory/seed/reset layer from scratch | No shared tooling exists, or exists but is undiscoverable | Build and *market* a shared test-data toolkit (see below) |
| **Silent PII drift** | Seed/demo data traces back to a prod copy nobody re-audited after the last schema change | No ownership of "who checks this," no recurring audit cadence | Assign an owner, put a masking/anonymization gate in the pipeline that a data change can't bypass |
| **Standard-without-teeth** | A wiki page says "use factories, not inline literals" — half the codebase ignores it | No enforcement mechanism, no review gate, written once and never revisited | ADR with a linter/CI check backing it, not just prose |
| **Environment truth divergence** | CI green, demo broken, or vice versa, and nobody can say which environment is "right" | No single owner of environment parity (see L09), each environment maintained independently | Same seed contract across environments, owned centrally, audited on a cadence |

### The maturity curve

Most orgs don't jump straight to a fully staffed platform team. It's a ladder, and naming the rung you're actually on prevents both overbuilding (a five-person startup does not need a dedicated test-data platform team) and underbuilding (a three-hundred-engineer org still doing L1-L5 per-team is bleeding money it doesn't see).

1. **Ad hoc.** Every team does its own thing. Fine below roughly ten engineers or one team — the coordination cost of a platform isn't yet worth paying.
2. **Shared library, no owner.** Someone open-sourced a factory package internally; it's good, but nobody's job is to maintain it, so it rots the day its author changes teams.
3. **Named owner, no standard.** A person or small group is accountable for the toolkit, but there's no written expectation of what other teams must do, so adoption is voluntary and patchy.
4. **Standard + toolkit, no audit.** An ADR exists, the toolkit is solid and documented, most new code follows it — but nobody ever checks whether *existing* code still does, so drift silently reaccumulates.
5. **Platform with governance.** Owned toolkit, written standard enforced via CI/lint where feasible, and a recurring audit that finds and tracks drift back to the standard. This is the rung this lesson targets.

You do not need to build rung 5 from scratch on day one. You need to be able to say, honestly, which rung the org is on right now, and what the next rung costs versus what staying put costs.

## The workflow

1. **Establish the ownership model before writing anything.** Decide, explicitly, who is accountable for test-data infrastructure org-wide. The realistic options, in order of how most orgs actually staff this:
   - A **platform/DevEx team** takes it on as one of several shared-infra responsibilities (most common at 50-300 engineers).
   - A **rotating or volunteer guild** of senior ICs from different teams, meeting biweekly, with one person as the accountable lead (works when there's no dedicated platform team yet).
   - A **single named owner** (a staff engineer) who builds and maintains the toolkit as a documented side-of-desk responsibility, with explicit sponsorship from their manager to spend real time on it (works at smaller scale — the rung 3 case above).
   What must never happen: "everyone owns it," which in practice means no one does. Write the owner's name in the ADR itself.

2. **Audit before you standardize.** Do not write the standard from an armchair. Walk into three to six representative teams' repos and read their actual test-data code: how do they build data, reset state, seed baselines, handle PII, freeze golden files? You're building a census of what already exists, not designing in a vacuum. This audit is also the artifact you'll produce below — do it once, formally, and it pays for the whole exercise.

3. **Name the worst offenders, not the whole spectrum.** An audit that tries to grade every team on every one of the nine prior lessons produces a report nobody reads. Pick the three problems causing the most actual damage — measured by engineer-hours lost, incident/compliance risk, or CI flakiness/duration — and go deep on those three instead of shallow on twenty.

4. **Design the toolkit around the worst offenders, not a wishlist.** If the audit says "every team hand-rolls SQL inserts," the toolkit's first deliverable is a factory/builder library (L02) with adapters for the org's 2-3 dominant stacks, not a fully general data platform with seventeen features nobody asked for. Ship the smallest thing that removes the reinvention tax for the most teams.

5. **Write the standard as an ADR, not a style guide.** A style guide is prose that describes preference; an ADR is a decision with a rationale, a scope, and consequences the org has agreed to live with (see design-docs-adrs). Include: what's mandatory vs. recommended, what tooling implements the mandatory parts, who to ask, and — critically — an explicit statement of what happens when a team can't comply (an exception process, not silent non-compliance).

6. **Make compliance the path of least resistance, and back it with something automatable where you can.** A linter rule that flags raw `INSERT`/fixture literals in test files. A CI check that fails a build if a new seed script doesn't call the shared "safe target" guard from L05. A PR template checklist item. None of these replace human judgment, but they turn "please remember to do X" into "the build tells you when you didn't."

```js
// eslint-rule-no-raw-pii-literals.js (simplified sketch)
module.exports = {
  create(context) {
    return {
      ObjectExpression(node) {
        const keys = node.properties.map((p) => p.key?.name);
        if (['email', 'ssn', 'org_id'].some((k) => keys.includes(k))) {
          context.report(node, 'Use @org/test-data-kit factories instead of a raw literal.');
        }
      },
    };
  },
};
```

7. **Roll out in waves, starting with a design partner team.** Pick one team with a real pain point the toolkit solves, work with them directly, fix what's rough, then use their before/after as the case study that sells the next five teams. A platform team that mandates adoption org-wide on day one before anyone has used the thing in anger will ship something nobody wants.

8. **Establish a recurring audit cadence, not a one-time report.** Quarterly or twice-yearly, re-run the audit process from step 2 against a sample of teams (weighted toward teams that haven't been checked recently, and toward anything touching PII). Track findings over time — the value isn't the snapshot, it's the trend line showing drift is caught and closed, not just documented once and forgotten.

9. **Report up, in numbers a VP of Engineering will act on.** "Team C's demo data hasn't been re-masked since the last schema migration" doesn't move budget. "We found three teams with unmasked PII in shared environments, and closing all three costs 2 engineer-weeks" does. Translate audit findings into the currency of risk and cost every time.

## Produce the artifact

The artifact for this lesson has two parts: the standard (what the org commits to) and the audit (proof you checked reality against it). Real orgs write these as two linked documents; a smaller org can fold the audit findings into the ADR's "current state" section.

### Part 1 — the ADR / one-pager

```markdown
# ADR-014: Org-Wide Test Data Standard

Status: Accepted
Date: 2026-07-01
Owner: Platform/DevEx team (accountable: @priya-platform-lead)

## Context

An audit of 6 teams (Payments, Checkout, Search, Admin, Notifications,
Reporting) in June 2026 found no two teams building test data the same
way. Reinvention cost is estimated at 3-4 engineer-weeks/quarter across
the org. One team's demo-seed script sources from an unmasked production
snapshot — see Audit Finding #1, a compliance risk, not just a
duplication cost.

## Decision

1. All new test suites use the shared `@org/test-data-kit` factory
   library (extends L02's builder pattern) for entity construction.
   Raw SQL inserts and hand-built literal objects in test files are
   disallowed for anything beyond a single scalar override.

2. All seed scripts (local/CI/demo) call `assertSafeTarget()` from
   `@org/test-data-kit/guard` before any write, and are keyed by
   natural keys with upsert semantics (see L05).

3. Any test data pipeline that reads from a production-derived source
   MUST run through `@org/pii-mask` (see L07) before landing in any
   non-production environment. This is enforced by a CI check that
   scans new seed/fixture files for common PII field-name patterns
   (email, ssn, dob, phone) and fails the build if unmasked values are
   detected outside an explicit allowlist.

4. CI, demo, and local environments seed from the *same* contract file
   (see L09); environment-specific forks of seed logic require written
   sign-off from the test-data platform owner.

## Ownership

- `@org/test-data-kit` and `@org/pii-mask`: built and maintained by
  Platform/DevEx (1.0 FTE allocated).
- Standard enforcement (linter rules, CI gates): Platform/DevEx.
- Per-team seed contracts and test suites: each team owns their own
  content, but must build it using the shared toolkit.

## Audit cadence

Full audit re-run every 6 months (Jan/Jul). Findings tracked in
[[test-data-audit-log]]. PII-related findings get a P1 SLA (fix within
2 weeks); non-PII findings get a P3 SLA (fix within the following
quarter's roadmap).

## Exception process

A team that cannot comply (e.g., a legacy system with no realistic
migration path within 2 quarters) files a documented exception with
Platform/DevEx, including a target remediation date. Undocumented
non-compliance found in audit is not an exception — it's a finding.

## Consequences

- New test suites are faster to write (shared factories) but teams
  lose the freedom to invent their own patterns.
- The linter/CI gate will produce false positives on legitimate edge
  cases (e.g., a test intentionally checking literal SQL injection
  handling); the allowlist mechanism exists for this.
- Migrating existing suites to the toolkit is opt-in with a 2-quarter
  target, not a hard cutover — see rollout plan in the tracking doc.
```

### Part 2 — the audit, naming the three worst problems

```markdown
# Test Data Audit — June 2026

Scope: 6 teams. Method: repo read-through of test-data-relevant code
(seed scripts, factories/fixtures, CI config) plus a 30-min interview
per team lead.

## Finding #1 — Unmasked PII in demo seed source (Checkout team) [P1]

Checkout's demo environment is seeded from a nightly `pg_dump` of a
production replica, filtered to a date range, with no anonymization
step. Real customer emails and shipping addresses are present in an
environment 40+ people (including sales, during customer-facing demos)
can access.

Migration path:
1. Week 1-2: stand up `@org/pii-mask` against Checkout's schema,
   validate masked output preserves referential integrity (order →
   customer → address chains stay linked to the same masked identity).
2. Week 3: run masked pipeline in parallel with the old one, diff row
   counts and shape.
3. Week 4: cut demo seeding over to the masked pipeline; delete the
   unmasked nightly dump job.
Owner: Checkout team + Platform/DevEx pairing. Target: 2026-08-01.

## Finding #2 — No shared factory library; 6 teams, 6 reinvented
patterns [P3]

Payments hand-writes SQL inserts. Search uses inline object literals
with 40% duplicated boilerplate across test files. Admin built a
genuinely good builder library in isolation — unused by any other
team. Estimated reinvention + duplicated-maintenance cost: ~3.5
engineer-weeks/quarter across the 6 teams sampled (extrapolated
org-wide: likely 15-20 weeks/quarter across ~30 teams).

Migration path:
1. Fork Admin's existing builder library as the seed for
   `@org/test-data-kit` (don't build from scratch — it's already good).
2. Add adapters for Payments' and Search's ORMs.
3. Design-partner rollout: Search first (most duplication, most to
   gain), then Payments, then the remaining 4 teams over 2 quarters.
4. Add the CI lint rule from ADR-014 §1, gated to new files only at
   first (don't break existing suites on rollout day).
Owner: Platform/DevEx. Target: toolkit v1 by 2026-09-01, Search
migrated by 2026-10-01.

## Finding #3 — CI and demo seed from diverged contracts (Reporting
team) [P2]

Reporting's CI seed script and demo seed script are two different
files that were identical at creation (March 2025) and have drifted:
demo has 3 report templates CI doesn't test against, CI has an edge
case (zero-row report) demo has never seen. A bug shipped in April
2026 that only reproduced in demo because CI's seed never exercised
the zero-template-set path in combination with the new templates.

Migration path:
1. Week 1: diff the two seed files line-by-line, produce a merged
   contract that's a superset of both (see L09's contract pattern).
2. Week 2: point both CI and demo at the single merged seed script;
   parameterize only scale (CI: subset for speed; demo: full set),
   never shape.
3. Week 3: delete the orphaned duplicate file; add a repo-level check
   that fails if a second seed entrypoint is added without going
   through the shared contract.
Owner: Reporting team, reviewed by Platform/DevEx. Target: 2026-07-22.

## Not flagged this cycle (tracked, lower priority)

- Notifications team's fixtures are verbose but not actively harmful;
  revisit next audit cycle.
- Admin's builder library (source for Finding #2's fix) has no tests
  of its own — fine for now given limited current usage, becomes a
  blocker once it's promoted to org-wide shared infra.
```

## Pitfalls

- **Writing the standard before doing the audit.** A standard designed from assumptions instead of evidence either bans patterns that are actually fine somewhere, or misses the actual worst offenders, and it shows the first time a team pushes back with "that's not how our problem looks."
- **Boiling the ocean instead of naming three problems.** An audit that tries to comprehensively grade every team against every lesson in this guide produces a report so long nobody reads past the executive summary, and no one problem gets fixed because attention is spread across twenty. Pick the worst three and go deep.
- **Governance with no service behind it.** Publishing the ADR without also shipping a toolkit that makes compliance easier than the status quo gets you a document people nod at in the all-hands and ignore in their IDE the next day. The standard and the tooling ship together, or the standard doesn't ship.
- **A platform team that never uses its own toolkit.** If the team that owns `@org/test-data-kit` doesn't dogfood it on a real service, they'll ship an API that's clean in the abstract and painful in practice — the classic gap between infra built by people who consume infra vs. people who only produce it.
- **Mandating a hard cutover instead of an opt-in migration.** Forcing every team to rip out working (if suboptimal) test infrastructure on a fixed date, instead of a design-partner rollout with a realistic multi-quarter migration window, produces resentment and a rushed, low-quality migration that recreates the exact problems the standard was meant to fix.
- **No exception process.** Every standard meets a legitimate edge case — a legacy system, a third-party integration with its own constraints. Without a documented, lightweight way to request and grant an exception, teams either quietly ignore the standard (worse than an exception, because it's invisible) or waste a sprint forcing compliance where it doesn't actually help.
- **One-time audit, no cadence.** An audit that's never repeated is a historical snapshot, not governance. Drift reaccumulates the moment nobody's checking — new hires don't know the standard exists, new services get built the old way, and eighteen months later you're re-discovering Finding #1 all over again, possibly after it's caused real damage.
- **Treating the audit as a blame exercise.** An audit framed as "which team screwed up" makes teams defensive and incentivizes hiding problems from the next audit instead of surfacing them. Frame findings around systemic cause ("no shared tooling existed yet, so of course six teams built six versions") and a clear remediation path, not individual fault.
- **Ownership assigned to a team with no allocated time.** "The platform team also owns test-data infra" without a real FTE allocation means it's the first thing dropped when a P0 incident needs the platform team's attention — and it drops silently, with no one tracking that it dropped.
- **Confusing "we have a standard" with "we have compliance."** The ADR getting merged is not the same as the org following it. Only the audit closes that loop — treat the ADR as a hypothesis about org behavior and the audit as the test of that hypothesis.

## Terms used

- **Test-data-as-a-platform** — treating shared test-data tooling (factories, seed contracts, masking pipelines) as owned infrastructure with a maintainer, a roadmap, and a support relationship to consuming teams, rather than something each team builds independently.
- **Data ownership model** — the explicit answer to "whose job is this," ranging from a dedicated platform team to a single named accountable engineer; the thing that must exist before a standard can have any teeth.
- **ADR (Architecture Decision Record)** — a written decision with context, the decision itself, and its consequences, used here to formalize the org-wide test-data standard as something agreed-to and revisitable rather than tribal knowledge (see design-docs-adrs).
- **Governance theater** — a standard or working group that exists on paper (a wiki page, a committee) with no enforcement mechanism and no service backing it, producing the appearance of control without the substance.
- **Audit (test-data)** — a recurring, structured review of actual team practice against the written standard, producing named findings with severity and a remediation path, as distinct from a one-time report.
- **Reinvention tax** — the aggregate engineering cost of multiple teams independently building solutions to the same test-data problem because no shared tooling exists or is discoverable.
- **Design-partner rollout** — introducing new shared infrastructure to one real team first, iterating based on their actual usage, before mandating org-wide adoption.
- **Exception process** — a documented, lightweight mechanism for a team to formally deviate from the standard with a stated reason and remediation timeline, as opposed to silent non-compliance.
- **Drift** — the gap that opens over time between what a written standard says and what teams actually do, absorbed by nobody until an audit or an incident surfaces it.

## Going deeper

- L01 [Test Data as a Controlled Variable](./L01-test-data-as-a-controlled-variable.md) — the single-team version of the discipline this lesson scales to an org.
- L02 [Factories, Builders, and a Shared Test-Data Toolkit](./L02-factories-builders-shared-toolkit.md) — the toolkit pattern this lesson's ADR mandates org-wide.
- L05 [Seeding Known-Good Baselines](./L05-seeding-known-good-baselines.md) — the `assertSafeTarget` guard and upsert/natural-key pattern referenced in the standard.
- L07 [PII-Safe Synthetic Data](./L07-pii-safe-synthetic-data.md) — the masking mechanics behind the audit's Finding #1 and the ADR's `@org/pii-mask` requirement.
- L09 [Test Data Across Environments](./L09-test-data-across-environments.md) — the single-contract-across-environments pattern behind the audit's Finding #3.
- Existing corpus: [design-docs-adrs](../../design-docs-adrs/_index.md) — ADR format and rationale this lesson's artifact follows directly.
- Existing corpus: [quality-assurance](../../quality-assurance/_index.md) — where org-wide test-data governance sits inside a broader QA strategy function.
- Existing corpus: [privacy-compliance-law](../../privacy-compliance-law/_index.md) — the compliance stakes behind treating PII findings as P1, not P3.
- Existing corpus: [testing-in-ci](../../testing-in-ci/_index.md) — where the CI enforcement gates (linter rules, PII scan) from the standard actually get wired in.
- Existing corpus: [testing-strategy](../../testing-strategy/_index.md) — the broader org-level test strategy that a test-data platform is one pillar of.
