# L09 — Test Data Across Environments

## Intuition

A play rehearses in four different rooms before it opens. First, actors run individual scenes alone in a small studio, script in hand, stopping constantly to try a line three different ways — nothing needs to resemble the real theater yet, because the only thing being checked is "does this one scene work." Then the cast runs full acts together, on tape marks on a rehearsal-room floor standing in for the real set, checking that entrances and exits actually connect. Then there's a tech rehearsal on the real stage, with the real lighting rig, the real set pieces, an invited small audience — the closest thing to opening night without being it. Then there's opening night itself, with a full house, and nobody is "testing" anymore; everyone is just watching what happens.

Test environments work the same way, and the data in each one should look as different as the studio floor looks from the real stage. A unit test's data is the scene rehearsed alone — a couple of literal values, chosen by hand, that exist to exercise one behavior. An integration test's data is the full-act rehearsal — more of it, wired together correctly, but still built by the team, still small. Staging is the tech rehearsal — this is the first place the data should actually *feel* like the real thing: the same lopsided distribution of small customers and one enormous one, the same weird timezone a Chicago clinic's front-desk clock has been wrong on for a year, the same NULL columns from a migration nobody backfilled. Production is opening night. Nobody manipulates that data to make a point; you only observe it.

"Works in test, breaks in prod" is almost always a story about which of these rooms the failure could only have shown up in. A query with a missing index looks identical in the studio (10 rows, instant) and on the real stage (10 million rows, five-second timeout) — the code never changed, only the data's *volume* did. A pagination bug caused by two rows sharing an identical `created_at` timestamp never appears when your factory increments timestamps one millisecond apart by construction, but shows up constantly in prod, where bulk imports insert a thousand rows in the same transaction with the same timestamp — the code never changed, only the data's *shape* did. This lesson is about deliberately managing that room-to-room difference instead of discovering it by accident in production.

## What's actually happening

### The tiers, and what should actually vary between them

Four properties of test data should change on purpose as you move from unit tests toward production, and teams that get bitten by environment-related bugs are almost always failing to vary at least one of these deliberately:

- **Volume** — how many rows. Ten rows can't reveal an O(n²) join, a missing index, or a slow N+1 query. A million rows can't run in a `beforeEach` hook on every commit.
- **Shape / distribution** — not just *how many* rows, but how they cluster. Real customers are rarely uniform: a handful of huge tenants, a long tail of tiny ones (a power-law/Zipfian shape, not a bell curve); most orders have 1-3 line items but a few have 200; most fields are populated but a legacy column is NULL for every row created before a certain migration date.
- **Referential complexity** — how deeply related tables actually are in practice. Prod data has orphaned-looking-but-valid edge cases (a soft-deleted parent with children still pointing at it, a record whose foreign key points at a row created under an old schema version) that hand-built fixtures rarely reproduce because nobody thinks to.
- **PII presence and governance** — whether the data is, or resembles, real people's real information, and who is allowed to look at it. This one doesn't just vary by tier, it's regulated (see L07 for the mechanics; this lesson treats it as a constraint on which tier can use which data source).

The mistake underneath most "works in test, breaks in prod" incidents is holding one of these four constant when it should have varied — most often, keeping toy volume and toy shape all the way through staging, so staging never actually rehearses on the real stage; it just does the studio rehearsal one more time in a slightly bigger room.

### Data drift: two different diseases with the same symptom

**Drift** is the general name for synthetic or staging data statistically diverging from what production actually looks like, so that tests passing against it stop being predictive of what will happen against real data. It comes in two forms that get confused with each other constantly:

1. **Schema drift** — the *structure* of your test/synthetic data falls behind the real schema. A migration adds a nullable `insurance_group_id` column; your factory doesn't know about it and always leaves it `NULL`; six months later prod has it populated for 80% of rows via a backfill job, and a null-handling bug that only triggers on populated rows has never once been exercised by a single test.
2. **Distributional drift** — the *statistical shape* of your test/synthetic data diverges from prod's shape, even though every field technically exists in both. Your factory always creates exactly one appointment per patient per test; in prod, a chronic-care patient at a busy clinic might have 40 appointments in a year, and a pagination or "most recent N" query that's correct for 1 row is subtly wrong for 40.

Both kinds of drift are silent by default — nothing fails, nothing alerts, the test suite stays green — until either a real bug slips through because no test ever exercised the shape that triggers it, or (the other direction) staging becomes so unlike prod that a genuinely broken feature looks fine in every rehearsal and only falls over on opening night.

### A worked example: the same latent bug in four rooms

Say Orbit ships a "recent appointments" widget for a clinic's front-desk dashboard: `SELECT * FROM appointments WHERE patient_id = ? ORDER BY scheduled_at DESC LIMIT 5`, with no index on `(patient_id, scheduled_at)`. Watch the same latent defect produce a different result in each room, without the code ever changing:

- **Unit test**: the factory builds one patient with one appointment. The query returns instantly regardless of the missing index — a table scan over 1 row is indistinguishable from an indexed lookup. The test is green and tells you nothing about the index.
- **Integration test**: the seed baseline gives each of 20 fixture patients 2-3 appointments each. Still fast; still green. The missing index is invisible at dozens of rows per patient.
- **Staging**: because staging was subsetted from real clinics (including the deliberately-included large ones), a handful of chronic-care patients here really do have 30-40 appointments, matching prod's actual shape. The query is measurably slower for those specific patients — a QA engineer clicking into the "busiest" clinic's dashboard notices a half-second delay and files it as a performance bug. This is staging doing its job: catching the shape-dependent defect before it reaches real users.
- **Production**: without the staging catch, the same query would have gone out fine for the 95% of patients with few appointments, then quietly gotten slower and slower as the appointments table grew, showing up first as a vague "dashboard feels slow sometimes" complaint with no clear reproduction — the worst kind of incident to trace back to a root cause, because nothing in the deploy looks suspicious.

The only reason staging caught it here is that its data had prod's actual distribution (a few patients with dozens of appointments), not prod's row *count* alone. A staging environment subsetted down to the right number of rows but built with a uniform "everyone gets 2 appointments" shape would have sailed through exactly like the unit and integration tiers did, and the bug would have shipped.

| Symptom in the wild | Which kind of drift, usually |
|---|---|
| A NOT NULL / new-column bug ships and nobody's tests touched it | Schema drift — generator wasn't updated when schema changed |
| Query is instant in staging, times out in prod | Distributional/volume drift — staging never had prod's row counts |
| "Top 10 most active" feature returns wrong order only for a handful of real customers | Distributional drift — synthetic data has no long-tail power users |
| A CSV/report export chokes only on prod, not staging | Distributional or encoding drift — real free-text fields have characters/locale variety your generator never produces |
| Feature flag rollout looks safe in staging, breaks for one large real tenant | Distributional drift — staging subset under-represents that tenant's scale or config |
| Billing calculation is off by a cent only for prod accounts opened before 2022 | Schema drift — a since-changed default value or migration path your seed doesn't replicate |

### Staging is the tier that decays fastest, and the one everyone assumes is fine

Unit and integration data get regenerated fresh on every run (L04, L05) — they can't rot, because they don't persist. Staging is different: it's a long-lived, mutable environment that's supposed to be a faithful, current stand-in for prod, and by default nothing keeps it that way. Two forces push staging toward drift constantly: (1) prod keeps evolving — new customers, new data shapes, new scale — while staging's snapshot is frozen at whenever it was last refreshed; (2) staging accumulates cruft from being used as a real environment — QA manually creates test accounts, a demo gets set up and never torn down, a load test leaves ten thousand junk rows behind.

This is why **refresh cadence** and **subsetting** are the two load-bearing decisions for staging specifically, and why they trade against each other:

- Refresh too rarely, and staging's shape drifts further from prod every week — the tech rehearsal stops resembling opening night, and bugs that only show up at current prod scale/shape go unnoticed until they're actually in prod.
- Refresh too often (or too bluntly — "just copy everything"), and you pay real costs: the copy operation itself (time, load on prod), PII exposure (a fresh anonymization pass has to run correctly every single time, see L07), and collateral damage to anything long-lived that was set up *in* staging (a demo account someone was using for a sales call, a long-running manual QA session, a fixture a load test depends on existing).
- Copying *all* of prod is usually not an option anyway — cost, time, and PII exposure surface area all scale with it. **Subsetting** — deliberately pulling a smaller, still-referentially-intact slice of prod — is how most teams resolve this, at the cost of a new failure mode: a naive `LIMIT 1000` on the biggest table leaves orphaned foreign keys everywhere, because a `LIMIT`-truncated `orders` table doesn't check whether its `customer_id`s still exist in the truncated `customers` table.

| Refresh cadence | What it buys you | What it costs you |
|---|---|---|
| Real-time / continuous sync | Near-zero drift, staging always current | Highest infra cost; highest PII exposure surface (anonymization pipeline must run flawlessly, constantly); hardest to keep any long-lived staging fixture stable |
| Weekly / monthly scheduled | Drift bounded to a known, small window; predictable load on prod during the pull | Some drift accumulates between refreshes; feature-newer-than-last-refresh gaps need synthetic overlay |
| On-demand only ("refresh before the big demo") | Cheapest; no scheduled load on prod | Drift grows unbounded between asks; relies on someone remembering to trigger it, which is exactly the "nobody owns it" failure mode this lesson warns about |
| Never (staging seeded once, years ago) | Zero ongoing cost | Staging stops being predictive of anything; effectively becomes an integration environment wearing a staging label |

## The workflow

**1. Inventory your environments before designing anything.** For each tier your system actually has (commonly: unit/local, integration/CI, staging, load/perf, prod — not every system has all five, and some split staging into more), write down who uses it and what decision it's meant to support. A unit test supports "did I break this one function." Staging supports "will this feature survive contact with real-shaped data and a human clicking through it." Load/perf supports "will this survive current prod *scale*." These are different jobs, and the data strategy should be derived from the job, not copied uniformly across tiers because it's less effort.

**2. For each tier, decide four things explicitly and write them down** (this becomes the artifact's table):
   - **Data source**: inline literal / factory / synthetic-at-scale (L06) / anonymized-or-pseudonymized prod subset (L07)?
   - **Volume + shape target**: toy, or deliberately shaped to match prod's distribution?
   - **Refresh cadence**: never (regenerated per run), or on a schedule?
   - **PII policy**: none allowed, or governed access to anonymized/pseudonymized data?

**3. Build the subsetting strategy for staging with referential closure, not a row-count cutoff.** The correct order of operations is: pick your subsetting *key* first (usually tenant/customer, sometimes a time window), then pull every row across every table that's reachable from that key by following foreign keys outward — not "grab the first N rows of each table independently."

```sql
-- Step 1: choose a representative sample of tenants — mix scale, don't just take
-- the first N by id (that biases toward old, possibly-inactive accounts).
CREATE TEMP TABLE sample_clinics AS
  (SELECT id FROM clinics ORDER BY random() LIMIT 40)          -- broad random sample
  UNION
  (SELECT id FROM clinics ORDER BY patient_count DESC LIMIT 5); -- + the biggest ones on purpose

-- Step 2: pull every row that's reachable from those clinics, in FK order.
CREATE TABLE staging.clinics    AS SELECT * FROM prod.clinics    WHERE id IN (SELECT id FROM sample_clinics);
CREATE TABLE staging.patients   AS SELECT * FROM prod.patients   WHERE clinic_id IN (SELECT id FROM sample_clinics);
CREATE TABLE staging.providers  AS SELECT * FROM prod.providers  WHERE clinic_id IN (SELECT id FROM sample_clinics);
CREATE TABLE staging.appointments AS SELECT * FROM prod.appointments WHERE patient_id IN (SELECT id FROM staging.patients);
CREATE TABLE staging.claims      AS SELECT * FROM prod.claims      WHERE appointment_id IN (SELECT id FROM staging.appointments);
CREATE TABLE staging.payments    AS SELECT * FROM prod.payments    WHERE claim_id IN (SELECT id FROM staging.claims);
-- ... continue outward through the FK graph; stop only when a table has no
-- FK dependency on anything already pulled (reference/lookup tables can be copied whole).
```

Deliberately include a few of the *largest* real tenants (step 1's second `UNION` branch), not only a random sample — a pure random sample under-represents the shape that actually breaks systems (the one enormous customer), which defeats the point of subsetting from real data in the first place. This raw pull is the *input* to anonymization (L07), not the final staging dataset — real names/emails/SSNs get pseudonymized or masked as a required next step before the data lands anywhere staging-accessible, never as an optional cleanup pass.

**4. Set refresh cadence by tier, and make it a scheduled job, not a person's memory.**

| Tier | Typical refresh trigger |
|---|---|
| Unit/integration | Every run — not "refresh," fully regenerated (L04, L05) |
| Staging | Scheduled (commonly weekly or monthly) + on-demand before a major manual QA push |
| Load/perf | Regenerated when the schema changes or prod scale crosses a meaningful threshold (2x row count, new sharding, etc.) |
| Prod | Never "refreshed" — it *is* the source |

Weekly-or-monthly is a starting point, not a law — the right cadence is "often enough that the last major schema/feature change is reflected before it causes a staging-vs-prod surprise," which is a judgment call your team should revisit, not a number to cargo-cult.

**5. Instrument drift detection so you find out about divergence on a dashboard, not in an incident review.** Compare *aggregate statistics* from your synthetic/staging data against *aggregate statistics* pulled from prod — never raw prod rows in this comparison, only counts, percentiles, null-rates, and cardinalities, which carry no PII on their own. This is the artifact below.

**6. Feed drift findings back into the earlier lessons, not into staging alone.** If the drift check finds your synthetic generator (L06) always produces exactly 1.0 appointments per patient while prod's real distribution has a long tail out to 40+, the fix is updating the generator's distribution, not a one-off staging patch — otherwise the same gap reopens the next time staging refreshes.

**7. Name an owner for each tier's data lifecycle, not just for the code that runs in it.** "Who's on call for the staging refresh job failing" and "who signs off that a new schema field made it into the anonymization pipeline" are questions that need a name attached before the first incident, not discovered during one. A tier with no data owner is the tier that drifts first — this is the single most common reason staging degrades faster than any other environment: the *application* has an on-call rotation, the *data* usually doesn't.

## Produce the artifact

**Part 1 — Environment-by-environment test-data strategy, for Orbit** (a multi-tenant appointment-scheduling + billing platform for healthcare clinics: clinics, patients, providers, appointments, insurance claims, payments):

| Environment | Purpose | Data source | Volume / shape target | Refresh cadence | PII policy | Reset behavior |
|---|---|---|---|---|---|---|
| Unit (local + CI) | Isolate one function/behavior | Inline literals + factories (L01, L02) | 1-20 rows; minimal, just enough to hit the branch under test | N/A — built fresh per test | No real PII, ever; synthetic names/DOBs only | Per-test, transactional rollback (L04) |
| Integration (CI) | Verify real DB/queue wiring across components | Factories + a deterministic seeded baseline (L05) | 100s-1000s of rows; referentially valid, a couple of intentionally "large" fixture clinics to catch pagination/N+1 bugs early | Regenerated every CI run (ephemeral container, L04) | Synthetic only | Full teardown after each run |
| Staging | Manual QA, demos, last rehearsal before prod, exploratory testing | Anonymized/pseudonymized subset of prod (L07), refreshed via referential-closure pull, overlaid with synthetic data for any feature newer than the last refresh | 3-5% of prod row counts, deliberately including the 5 largest real clinics plus a broad random sample of the rest | Monthly scheduled refresh + on-demand before major QA pushes | Anonymized/pseudonymized; access-controlled, audited (L07) | Full replace on refresh; long-running demo/QA accounts get flagged and excluded from the wipe |
| Load/perf | Validate behavior at current prod scale before a launch or after a schema change | Synthetic data generated at scale (L06), fit to match prod's measured distributions (clinic-size skew, appointments-per-patient tail, claim-status mix) | 100-150% of current prod row counts, per table | Regenerated when schema changes or prod crosses a growth threshold | Synthetic only — no need for real PII to validate scale | Fully disposable; torn down and rebuilt each run |
| Production | The real system | Real | N/A | N/A | Real PII, fully governed (HIPAA-relevant here — clinics + patients) | Never reset; observed, never manipulated for test purposes |

**Part 2 — A drift-detection check: synthetic shape vs. a real prod aggregate sample.**

The check compares statistics only — never raw rows — computed identically on both sides, then flags any metric that's moved past a threshold.

```sql
-- Run against BOTH the synthetic/staging dataset and prod, producing
-- identically-shaped output rows. Only aggregates leave the prod side.
SELECT
  'appointments_per_patient' AS metric,
  percentile_disc(0.50) WITHIN GROUP (ORDER BY appt_count) AS p50,
  percentile_disc(0.90) WITHIN GROUP (ORDER BY appt_count) AS p90,
  percentile_disc(0.99) WITHIN GROUP (ORDER BY appt_count) AS p99,
  MAX(appt_count) AS max_val
FROM (
  SELECT patient_id, COUNT(*) AS appt_count
  FROM appointments GROUP BY patient_id
) per_patient

UNION ALL

SELECT
  'claim_insurance_group_id_null_rate',
  ROUND(100.0 * COUNT(*) FILTER (WHERE insurance_group_id IS NULL) / COUNT(*), 2),
  NULL, NULL, NULL
FROM claims

UNION ALL

SELECT
  'clinic_size_skew_top5_share_of_patients',
  ROUND(100.0 * (SELECT SUM(cnt) FROM (
      SELECT COUNT(*) cnt FROM patients GROUP BY clinic_id
      ORDER BY cnt DESC LIMIT 5) top5) / (SELECT COUNT(*) FROM patients), 2),
  NULL, NULL, NULL;
```

```python
# check_data_drift.py — compares two aggregate-stat exports (never raw rows)
# and fails CI / pages a channel if any metric drifted past its threshold.

THRESHOLDS = {
    "appointments_per_patient.p90":            0.30,  # 30% relative delta allowed
    "appointments_per_patient.p99":            0.30,
    "claim_insurance_group_id_null_rate":      10.0,  # absolute percentage-point delta
    "clinic_size_skew_top5_share_of_patients": 15.0,
}

def relative_delta(synthetic, prod):
    if prod == 0:
        return 0.0 if synthetic == 0 else float("inf")
    return abs(synthetic - prod) / prod

def check(synthetic_stats: dict, prod_stats: dict) -> list[str]:
    alerts = []
    for key, limit in THRESHOLDS.items():
        s, p = synthetic_stats[key], prod_stats[key]
        delta = relative_delta(s, p) if limit < 1 else abs(s - p)
        if delta > limit:
            alerts.append(
                f"DRIFT: {key} synthetic={s} prod={p} "
                f"(delta={delta:.2f}, threshold={limit})"
            )
    return alerts
```

Example finding this check would actually catch at Orbit: `appointments_per_patient.p99` synthetic = **1** (the factory always builds exactly one appointment), prod = **34** (chronic-care patients at busy clinics). That's an infinite relative delta — an immediate, loud signal that no test in the suite has ever exercised a patient with a large appointment history, right before that gap ships a "recent appointments" query with an unindexed sort that's fine at p99=1 and falls over at p99=34. The fix threads back to L06: widen the synthetic generator's distribution to match the measured prod shape, not just patch the one staging dataset.

## Pitfalls

- **Staging never refreshed, and nobody owns noticing.** Without a scheduled job and a named owner, staging silently ages until it represents prod from a year ago — the last rehearsal stops resembling opening night, and everyone finds out during opening night.
- **"Refresh staging" means copying raw prod, PII and all.** The most common way a test-data process becomes a compliance incident. Anonymization/pseudonymization (L07) must be a mandatory step in the same pipeline as the refresh, never a manual follow-up someone might forget to run.
- **Naive subsetting breaks referential integrity.** `SELECT * FROM orders LIMIT 1000` followed by `SELECT * FROM customers LIMIT 1000` independently produces an `orders` table full of `customer_id`s that don't exist in the truncated `customers` table — tests and manual QA then trip over "missing" data that's actually a subsetting artifact, not a real bug.
- **Load/perf data sized right but shaped wrong.** Generating a million rows with a uniform distribution when prod is Zipfian (a few huge tenants, a long tail of tiny ones) validates the wrong thing — the query that's slow is the one hitting the one giant tenant, and a uniform-shaped million rows never reproduces that.
- **Synthetic generators silently falling behind schema changes.** A new nullable column gets added; the generator wasn't updated and always leaves it NULL; a real backfill job later populates it for most prod rows; the null-handling branch of the code has never been exercised by a single test in any environment below prod.
- **Assuming "staging = prod parity" without anyone actually keeping it that way.** Parity isn't a property that persists on its own; it decays continuously and needs the refresh + drift-check loop from this lesson to hold, the same way "hermetic" (L03) doesn't hold on its own either.
- **Environment leakage — staging pointed at real external services.** Staging with anonymized patient data is still a compliance and safety problem if it's wired to the real payment processor or the real appointment-reminder SMS/email provider; those integrations need their own sandboxed/test-mode equivalents, independent of how well the *database* data is handled.
- **Small-volume tiers hiding scale bugs until staging or prod.** N+1 queries, missing indexes, and unpaginated "load everything" endpoints are invisible at 20 rows and only surface once volume matches L06-scale synthetic data or real prod traffic — if load/perf is skipped or under-resourced, staging (or prod) becomes the first place these are ever found.
- **Drift checks that compare raw data instead of aggregates.** Pulling real rows into a comparison script to "see the difference" reintroduces the exact PII exposure the subsetting/anonymization step exists to prevent — the check in this lesson works because it only ever moves counts, percentiles, and null-rates, never identifiable rows.
- **Treating this as a one-time setup instead of a maintained loop.** The strategy table and the drift check both go stale the moment the schema or the customer base changes meaningfully; they need the same ongoing ownership as the system's actual monitoring, not a one-off project.

## Terms used

- **Environment tier** — a distinct stage a codebase runs in (unit/local, CI/integration, staging, load/perf, production), each with a different audience and a different job the data needs to do.
- **Environment parity** — how closely a lower tier's data (and infrastructure) resembles production; not a binary, a spectrum that decays without active maintenance.
- **Data drift** — synthetic or staging data statistically diverging from what production actually looks like, over time, making tests against it less predictive of real behavior.
- **Schema drift** — a specific kind of drift where the *structure* of test/synthetic data falls behind real schema changes (new columns, changed defaults, new constraints).
- **Distributional drift** — a specific kind of drift where the *statistical shape* (percentiles, skew, cardinality, null-rates) of test/synthetic data diverges from prod's shape, even when the structure matches.
- **Subsetting** — pulling a smaller slice of production data while preserving referential integrity across every table that slice touches, as opposed to independently limiting each table.
- **Referential closure** — the property that a subset includes every row reachable by foreign key from its chosen starting rows, so nothing in the subset references something excluded from it.
- **Refresh cadence** — how often a long-lived environment's data (typically staging) is regenerated or re-pulled from a current source.
- **Distributional fidelity** — how well a dataset's shape (skew, tails, clustering) matches a real reference distribution, distinct from simply matching row counts (full depth in L06).
- **Zipfian / power-law distribution** — a shape where a small number of entities account for a disproportionate share of volume (a few huge tenants, many tiny ones); the common real-world shape that uniform synthetic data fails to reproduce.
- **Anonymization / pseudonymization** — techniques for stripping or replacing identifying information before real data is used outside production (full depth in L07).
- **Load/perf environment** — a tier whose entire purpose is validating behavior at or above current production scale, distinct from staging's purpose of validating behavior with realistic *shape*.

## Going deeper

- [L06 — Synthetic Data at Scale](./L06-synthetic-data-at-scale.md) — where distributional fidelity and referential integrity generation techniques (referenced but not built here) are covered in depth
- [L07 — PII-Safe Synthetic Data](./L07-pii-safe-synthetic-data.md) — the anonymization/pseudonymization/masking mechanics that any staging refresh from prod must run through
- [L05 — Seeding Known-Good Baselines](./L05-seeding-known-good-baselines.md) — the deterministic-seeding discipline that unit/integration tiers rely on, contrasted here against staging's prod-derived approach
- [L04 — Resetting Database State Between Tests](./L04-resetting-database-state-between-tests.md) — the reset mechanics underneath the unit/integration rows of this lesson's environment table
- [L10 — Test Data as an Organizational Platform](./L10-test-data-as-organizational-platform.md) — turns this lesson's per-system strategy table into shared, self-service tooling and governance across many teams
- ../environments/_index.md — the broader environment-topology concerns (infra, config, secrets) this lesson specializes into the data dimension
- ../data-engineering-warehousing/_index.md — techniques for computing and monitoring distributional statistics at scale, relevant to building the drift-check pipeline beyond the toy version shown here
- ../privacy-compliance-law/_index.md — the regulatory backdrop (HIPAA-relevant for the Orbit example) that makes "just copy prod to staging" a liability, not a shortcut
- ../cicd-pipelines/_index.md — where the drift-check script and staging-refresh job actually get scheduled and wired to alerts
- ../design-docs-adrs/_index.md — the ADR format for recording a team's environment data strategy once it's formalized (see L10)
- ../relational-databases/_index.md — the foreign-key mechanics that subsetting-by-referential-closure depends on
