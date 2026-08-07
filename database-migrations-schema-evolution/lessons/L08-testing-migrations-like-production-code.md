# L08 — Testing Migrations Like Production Code

## Intuition

You wouldn't merge an untested pull request that touches your payment logic. But most teams merge migrations — code that mutates the one thing you can't just redeploy your way out of, the database — with zero automated tests. The migration runs "fine" in a five-row dev database, ships, and then either times out acquiring a lock on a 40M-row production table, or silently corrupts data because a `NOT NULL` backfill missed a partition, or breaks the rollback because someone wrote `down()` as a stub and never checked it actually reverses `up()`.

Migrations are code. They have inputs (the current schema state, the data in the table), they have side effects (DDL, DML), and they have a failure mode that's worse than almost any other kind of bug: it's stateful and it compounds. A bad application deploy you roll back in thirty seconds. A bad migration that's half-applied against a live table can leave you with a schema no version of your code understands, data that's already been transformed, and a rollback path that itself needs to run against a wounded table.

Treating migrations like production code means: they get CI gates, they get assertions about what must be true after they run, and — for anything above a certain blast radius — they get a rehearsal against a copy of the real thing before they touch it. This lesson is about building that gate.

## What's actually happening

There are three separate correctness questions a migration has to answer, and most teams only check the first one, if that:

1. **Does it apply without erroring?** (syntax, ordering, dependency correctness)
2. **Does it produce the schema and data state you intended?** (integrity — row counts, constraints, nullability, referential integrity, no silent truncation)
3. **Does the reverse actually reverse it, and does re-applying forward still work?** (up → down → up must be a no-op relative to the first up)

CI can answer all three cheaply, on every PR, before a human ever eyeballs it. The trick is building a harness that runs migrations against a database that behaves like production — same engine, same version, same constraints — not a mock, not an in-memory SQLite stand-in for your Postgres prod (a classic false-confidence trap: SQLite silently permits things Postgres would reject, like altering a column type against a check constraint).

Data-integrity assertions are the part teams skip most often, because "did it apply" feels like enough. It isn't. A migration that runs to completion is not the same as a migration that did the right thing. Concrete examples of what "right" means and needs to be asserted explicitly:

- Row count before == row count after (for anything that isn't supposed to delete rows)
- A newly added `NOT NULL` column actually has zero NULLs across the *whole* table, not just the sample you eyeballed
- A backfilled foreign key actually resolves — no orphaned references
- A type change (e.g., `int` → `bigint`) didn't truncate or overflow any existing value
- Uniqueness/check constraints you're adding don't already have violating rows sitting in the table (this is the single most common migration-day surprise — you write `ADD CONSTRAINT ... UNIQUE`, and the migration fails at 2am in production because three rows have been duplicate since 2019 and nobody noticed until the constraint tried to enforce itself)

The third piece — production-scale dry runs — exists because CI databases lie about performance and lock behavior. A migration that finishes in 40ms on a CI table with 200 rows can hold an exclusive lock for 20 minutes on a production table with 80M rows, during which every write to that table queues up behind it (see L02 for the lock mechanics). CI tells you the migration is *correct*. Only a rehearsal against production-shaped data tells you it's *safe to run*. These are different questions and you need both gates.

One wrinkle worth naming up front: "production-shaped" doesn't have to mean "an unmasked copy of production." If the table holds PII — emails, names, payment details — restoring it verbatim into staging is its own compliance incident waiting to happen. The fix isn't to skip the rehearsal, it's to anonymize on the way in: hash or shuffle the sensitive columns while preserving row count, null distribution, and value cardinality (an anonymized `email` column still needs to be *unique* if the real one is, or you'll rehearse a uniqueness constraint against data that can't actually violate it). Most teams build this as a scheduled snapshot-and-scrub job that refreshes staging nightly or weekly, so a rehearsal is always "restore this week's scrubbed snapshot" rather than a bespoke one-off each time.

## The workflow

Step by step, for a migration of any real consequence:

1. **Write the migration** as a versioned, checked-in file (per L01), with an `up` and a `down` (per L03), following expand/contract discipline if it's a breaking change (per L05).
2. **Write the CI migration-test job first**, before you're confident the migration is right — this is TDD applied to schema. Define the assertions you expect to hold after `up` runs: row counts, constraint satisfaction, specific query results against seeded fixture data.
3. **Run the CI job locally** (or on a scratch branch) against a fresh copy of the real engine — a Dockerized Postgres/MySQL/SQL Server, migrated from a known baseline snapshot, not an empty schema. An empty schema hides every "existing data violates the new constraint" bug.
4. **CI applies `up`**, then runs the integrity assertions, then applies `down`, then re-applies `up` again and reruns the assertions. This up→down→up cycle catches the extremely common bug where `down` doesn't fully undo `up` (leftover index, orphaned column default) which then makes the second `up` fail or behave differently than the first.
5. **For anything touching a large or hot table** (rule of thumb: >1M rows, or any table on the request-critical path), don't stop at CI. Schedule or trigger a **staging rehearsal**: restore the most recent production snapshot (or an anonymized subset preserving row-count and cardinality shape) into staging, run the migration there, and time it. This is where you discover the migration that's fine on 200 rows takes 45 minutes and an exclusive lock on 80M rows.
6. **Capture the rehearsal numbers** — duration, lock type held, replication lag introduced, disk growth — and use them to decide: chunked/batched migration (per L06), online-DDL tool (per L07), or a maintenance window. This is a go/no-go gate, not a formality.
7. **Only after CI passes and (if triggered) the rehearsal is signed off** does the migration merge and get scheduled for deploy.

There's a second CI concern that's easy to miss: testing the *newest* migration in isolation isn't the same as testing that the whole ordered history still applies cleanly from scratch. A fresh environment (a new hire's laptop, a newly spun-up region, a disaster-recovery restore) has to run every migration in sequence from migration 0001 forward. If migration 0047 quietly depends on a manual step someone ran by hand in production and never captured in the migration itself, that dependency is invisible until the day a fresh database tries to bootstrap and fails on 0047 — usually during an incident, which is the worst possible time to discover it. The fix is cheap: CI should periodically (nightly, or on every merge to the migrations directory) run the *entire* migration history against an empty database, not just the newest one against a pre-seeded baseline.

Who runs which gate also matters for how fast feedback comes back:

| Gate | Runs on | Cadence | Blocks merge? |
|---|---|---|---|
| Full up/down/up CI job (single migration) | Every PR touching `migrations/` | Every push | Yes |
| Full history from empty DB | Migrations directory changes | Nightly + on merge | No (alerts, doesn't block) |
| Staging rehearsal | Migrations flagged by the decision table | Before scheduled deploy | Yes, for flagged migrations |

A decision table for how much of this pipeline a given migration needs:

| Migration shape | CI up/down test | Integrity assertions | Staging rehearsal |
|---|---|---|---|
| Add nullable column, no default | Required | Row count only | Skip |
| Add `NOT NULL` column with backfill | Required | Row count + null-check | Required if table >1M rows |
| Add unique/check constraint | Required | Row count + violation scan pre-apply | Required if table >100K rows |
| Type change on existing column | Required | Row count + value-fidelity spot check | Required always |
| Drop column/table | Required | Confirm no live reads (see L05 contract phase) | Required if any doubt |
| Index add/drop | Required (syntax only) | N/A | Required if table is large (lock/duration risk, per L02) |

## Produce the artifact

**Part 1 — CI migration-test job.** Example using a Postgres-flavored migration tool (the pattern below is framework-agnostic — Flyway, Liquibase, Alembic, Rails, Prisma Migrate, Knex, golang-migrate all support "apply one migration, run SQL, apply another" scripting):

```yaml
# .github/workflows/migration-test.yml
name: migration-test

on:
  pull_request:
    paths:
      - 'migrations/**'

jobs:
  migration-up-down-up:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16          # pin to the SAME major version as prod
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_DB: app_test
        ports: ['5432:5432']
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-retries 10
    steps:
      - uses: actions/checkout@v4

      - name: Restore baseline schema + fixture data
        run: |
          psql "$DATABASE_URL" -f fixtures/baseline_schema.sql
          psql "$DATABASE_URL" -f fixtures/seed_data.sql   # includes deliberate edge cases:
                                                            # near-duplicate rows, NULLs, max-int values

      - name: Snapshot pre-migration row counts
        run: ./scripts/snapshot_row_counts.sh "$DATABASE_URL" > /tmp/counts_before.json

      - name: Apply UP
        run: migrate -database "$DATABASE_URL" -path migrations up 1

      - name: Run integrity assertions
        run: ./scripts/assert_integrity.sh "$DATABASE_URL" /tmp/counts_before.json

      - name: Apply DOWN
        run: migrate -database "$DATABASE_URL" -path migrations down 1

      - name: Assert DOWN fully reverses UP
        run: ./scripts/assert_schema_matches_baseline.sh "$DATABASE_URL"

      - name: Re-apply UP (idempotency / re-entrancy check)
        run: migrate -database "$DATABASE_URL" -path migrations up 1

      - name: Run integrity assertions again
        run: ./scripts/assert_integrity.sh "$DATABASE_URL" /tmp/counts_before.json
```

`assert_integrity.sh` is the part that actually matters — it's where the migration's *intent* gets encoded as checkable fact, not just "did the SQL error out":

```bash
#!/usr/bin/env bash
# assert_integrity.sh — run after `up`, fails the build (non-zero exit) on any violation
set -euo pipefail
DB_URL="$1"
COUNTS_BEFORE="$2"

# 1. Row count didn't silently drop (adjust tolerance for intentional deletes)
before=$(jq -r '.orders' "$COUNTS_BEFORE")
after=$(psql "$DB_URL" -tAc "SELECT count(*) FROM orders")
if [ "$before" -ne "$after" ]; then
  echo "FAIL: orders row count changed unexpectedly ($before -> $after)"; exit 1
fi

# 2. New NOT NULL column has zero nulls across the full table
nulls=$(psql "$DB_URL" -tAc "SELECT count(*) FROM orders WHERE shipping_zone_id IS NULL")
if [ "$nulls" -ne 0 ]; then
  echo "FAIL: $nulls rows have NULL shipping_zone_id after backfill"; exit 1
fi

# 3. New foreign key resolves — no orphans introduced by the migration
orphans=$(psql "$DB_URL" -tAc \
  "SELECT count(*) FROM orders o LEFT JOIN shipping_zones z ON o.shipping_zone_id = z.id WHERE z.id IS NULL")
if [ "$orphans" -ne 0 ]; then
  echo "FAIL: $orphans orders reference a nonexistent shipping_zone_id"; exit 1
fi

# 4. Uniqueness constraint we're about to add doesn't already have violators
dupes=$(psql "$DB_URL" -tAc \
  "SELECT count(*) FROM (SELECT customer_id, order_number FROM orders GROUP BY 1,2 HAVING count(*) > 1) d")
if [ "$dupes" -ne 0 ]; then
  echo "FAIL: $dupes duplicate (customer_id, order_number) pairs would violate new UNIQUE constraint"; exit 1
fi

echo "OK: all integrity assertions passed"
```

**Part 2 — Staging rehearsal runbook.** This is a checklist a human (or a scheduled job) walks through before a large/risky migration ships:

```markdown
# Staging Rehearsal Runbook — Migration <NNNN_description>

Trigger: migration touches a table >1M rows, adds a constraint to a live
table, or changes a column type. (See CI decision table in L08.)

## 1. Prep
- [ ] Restore latest production snapshot into staging (must be <7 days old)
- [ ] Confirm staging table row counts are within 10% of production
- [ ] Confirm staging Postgres/MySQL major version matches production exactly
- [ ] Note current staging replication lag (if replicas exist) as baseline

## 2. Rehearse
- [ ] Record start time
- [ ] Apply the migration exactly as it will run in the real deploy
      (same tool, same flags, same batch size if backfilling per L06)
- [ ] Record end time, lock type held (query pg_locks / SHOW ENGINE INNODB
      STATUS during the run), and peak replication lag
- [ ] Run the same CI integrity assertion script against staging

## 3. Evaluate
- [ ] Duration acceptable for planned deploy window? (target: <5 min for
      online DDL, or fits an explicit maintenance window otherwise)
- [ ] Lock type is the one you expected from L02's analysis, not a
      surprise full-table lock?
- [ ] Replication lag stayed under alerting threshold?
- [ ] Integrity assertions all passed on production-shaped data?

## 4. Decision
- [ ] All boxes checked -> approve for production deploy, schedule window
- [ ] Any box unchecked -> back to L06 (batch it) or L07 (use an online
      schema-change tool) before re-rehearsing

## 5. Sign-off
Rehearsed by: __________  Date: __________  Approved by: __________
```

## Pitfalls

- **Testing against SQLite when prod is Postgres/MySQL.** SQLite's relaxed typing and lock model will pass migrations that fail — or lock catastrophically — on the real engine. Always test against the exact engine and major version you run in production.
- **Empty-schema CI databases.** A fresh, empty test database can't reveal "existing data violates the new constraint" bugs, which are the majority of real migration incidents. Seed fixtures with deliberately messy edge-case data: NULLs, duplicates, boundary values, orphaned foreign keys.
- **Testing `up` and never actually running `down`.** Teams write `down()` as an afterthought and it silently bit-rots — an index it should drop is left behind, a column default isn't restored. The first time anyone discovers `down` is broken is during a real incident, which is the worst possible time to find out.
- **Row-count assertions with no shape assertions.** Row count matching before/after doesn't catch a migration that changed *values* — truncated a `bigint` down to `int`, silently coerced a string, dropped precision on a decimal. Assert on specific values for known fixture rows, not just counts.
- **Rehearsing on a stale or synthetic snapshot.** A staging DB seeded six months ago, or generated with `faker`, doesn't have production's real cardinality, skew, or bad data (that duplicate row from 2019). It will tell you the migration is fast and safe when it isn't. Rehearsals only earn their keep against genuinely production-shaped data.
- **Treating CI green as sufficient for a >1M-row table.** CI proves correctness on a small fixture; it says nothing about duration or lock behavior at scale. Skipping the staging rehearsal for a "it passed CI" migration is exactly how a 20-minute table lock reaches production unannounced.
- **No idempotency check on backfills.** If a backfill migration is interrupted (deploy timeout, pod restart) and re-run, does it double-process rows or error? CI should re-apply `up` and confirm it's a no-op the second time (see the up→down→up cycle above), and backfills specifically need a checkpoint/resume test (see L06).
- **Assertions that only check the happy path.** "Constraint added successfully" isn't the same as "constraint added successfully AND rejects the exact bad row it's meant to reject." Add a negative test: attempt an insert that should now fail, and assert that it does.

Named failure modes worth recognizing on sight, because each has bitten a real team and each is exactly what the CI job and rehearsal runbook above are built to catch:

- **The silent truncation.** `ALTER COLUMN price TYPE int` on a column that actually holds values like `19999.99` (stored as `numeric`) doesn't error — it truncates to `19999`, quietly, for every row. Caught by a value-fidelity assertion comparing a sample of before/after values, never by a row-count check.
- **The constraint time bomb.** `ADD CONSTRAINT uq_customer_order UNIQUE (customer_id, order_number)` fails at migration time in production — not in CI, because CI's fixture data was clean — because three real rows have been duplicates since a bug shipped two years ago. Caught by a pre-apply violation scan, which is why the assertion script checks for it *before* trusting the constraint will succeed.
- **The vanishing rollback.** `down()` is written once, never executed, and six months later a bad forward migration needs to be reversed under incident pressure — and `down` throws because it references a column a *later* migration already dropped, or because it was never updated to match `up`'s final form. Caught only by actually running `down` in CI on every PR, not by code review reading it and assuming it's correct.
- **The clean-CI, catastrophic-prod lock.** The migration passes every CI assertion in 300ms against a 500-row fixture, then takes an `ACCESS EXCLUSIVE` lock for 25 minutes against the real 60M-row table, stalling every write and tripping the on-call pager. Caught only by the staging rehearsal timing the actual lock duration against production-shaped row counts — this is precisely the gap CI alone cannot close, no matter how good the assertions are.

## Terms used

- **Migration-testing-and-rehearsal**: the two-tier gate — cheap, fast CI correctness tests on every PR, plus a heavier production-shaped staging rehearsal for high-risk migrations before deploy.
- **Data-integrity assertions**: explicit, automated checks (row counts, null checks, orphan checks, constraint-violation scans, value-fidelity checks) that verify a migration produced the intended data state, not just that it ran without erroring.
- **Production-scale dry-run**: applying the migration against a copy of the database that matches production's real row counts, data skew, and engine version, in order to measure lock duration, lock type, and replication impact before the real deploy.
- **Up/down pair**: the forward (`up`) and reverse (`down`) halves of a migration; tested together via an up→down→up cycle to confirm the reverse is complete and the forward is re-entrant (see L03).
- **Fixture data**: deliberately seeded test rows — including edge cases like NULLs, duplicates, and boundary values — used in CI to surface bugs that an empty schema would hide.
- **Idempotency / re-entrancy**: the property that re-running a migration (or a backfill step within it) produces the same end state without erroring or double-applying, important when deploys can retry or restart mid-migration.

## Going deeper

- Precedes this lesson: L06 (backfills — the batching/checkpointing this lesson's rehearsal step validates) and L07 (online schema-change tooling — what a rehearsal's lock-duration numbers push you toward).
- Follows this lesson: L09 (cutover — dual writes and shadow reads are, in effect, a live production rehearsal that runs continuously instead of once) and L10 (org-wide governance — who owns the rehearsal runbook, and what tooling investment makes this cheap enough to do on every risky migration, not just the scary ones).
- Related corpus guides: [[../testing-in-ci/_index.md]] for general CI-gate design patterns this lesson specializes for schema changes; [[../cicd-pipelines/_index.md]] for wiring a migration-test job into a broader pipeline; [[../release-management/_index.md]] for how a staging rehearsal sign-off fits into a release-approval process; [[../incident-response/_index.md]] for what happens when a migration gets to production without this gate and something breaks anyway; [[../database-internals/_index.md]] and [[../indexes/_index.md]] for the engine-level mechanics (locking, MVCC, index rebuild cost) that make production-scale rehearsal necessary rather than optional; [[../sre-reliability-engineering/_index.md]] for the broader discipline of rehearsing risky operations (game days, chaos testing) that this lesson's runbook borrows from.
