# Data Custody — Tools

Custody is a discipline, not a feeling, and every tool in this file exists to make one of the [ten lessons](./high-level-lesson.md) *checkable*. None of these tools are unique to this guide — several belong properly to [`secrets-management`](../secrets-management/_index.md), [`processes/data-migration-safety`](../processes/data-migration-safety/_index.md), or [`test-data-management`](../test-data-management/_index.md) — but a custody-holder needs to know which tool answers which question under pressure, so this file is organized around *what you're trying to prove* rather than product categories.

This is engineering guidance, not legal advice, and not an endorsement of any named vendor — these are named because the category is real and you will meet these names in a regulated shop, not because a specific feature claim was independently verified.

## Toolbox at a glance

| Tool / class | Answers the question | Lesson it serves |
|---|---|---|
| `pg_dump` / `pg_restore`, `mysqldump`, SQL Server backup/restore | "Do I have a retained, restorable copy before I touch the source?" | [L02](./lessons/L02-never-destroy-the-source.md), [L03](./lessons/L03-every-operation-is-reversible.md) |
| Postgres PITR (base backup + WAL archiving), `pg_verifybackup` | "Can I get back to any timestamp, and is the backup actually intact?" | [L03](./lessons/L03-every-operation-is-reversible.md) |
| MySQL binlog replay | "Can I replay to a point in time on MySQL?" | [L03](./lessons/L03-every-operation-is-reversible.md) |
| Row-count / checksum / aggregate-sum queries | "Did the copy actually land correctly, independently of whether the job said success?" | [L02](./lessons/L02-never-destroy-the-source.md), [L06](./lessons/L06-chain-of-custody-in-motion.md) |
| Data-diff / reconciliation tooling (custom SQL, `datafold`-style diffing) | "Do source and target agree, row for row, at scale?" | [L06](./lessons/L06-chain-of-custody-in-motion.md) |
| Masking engines (Tonic.ai, DATPROF, Broadcom Test Data Manager, Synthesized) | "Is this non-prod copy actually safe to hand to a developer?" | [L08](./lessons/L08-non-production-data.md) |
| Tokenisation vaults | "Can I keep working with an identifier without holding the real value?" | [L08](./lessons/L08-non-production-data.md) |
| Synthetic data generators | "Can I avoid touching real data at all?" | [L08](./lessons/L08-non-production-data.md) |
| Subsetting tools | "Do I need all the rows, or just enough to work?" | [L05](./lessons/L05-completing-the-list.md), [L08](./lessons/L08-non-production-data.md) |
| Secret managers (Vault, cloud KMS/Secrets Manager) | "Where does the credential live so it never lives on a laptop?" | [L07](./lessons/L07-secret-custody.md) |
| Secret scanning (Gitleaks, TruffleHog, GitHub secret scanning, GitGuardian) | "Did a secret just leave containment, and is it still alive?" | [L07](./lessons/L07-secret-custody.md) |
| Audit logging / query logging | "Who read this row, and when?" | [L05](./lessons/L05-completing-the-list.md), [L09](./lessons/L09-when-it-goes-wrong.md) |
| Transaction-scoped SQL clients (explicit `BEGIN`/inspect/`COMMIT`) | "Can I see the blast radius before it's permanent?" | [L03](./lessons/L03-every-operation-is-reversible.md), [L04](./lessons/L04-manage-blast-radius.md) |
| Dry-run / `--what-if` flags, staging harnesses | "What would this change touch, without touching it?" | [L04](./lessons/L04-manage-blast-radius.md) |

## The core tools, deeply

### Backup and restore, per engine

**PostgreSQL.** `pg_dump` to a file (not a streamed pipe you can't inspect or retain) is the baseline retained artifact for [L02](./lessons/L02-never-destroy-the-source.md)'s copy-then-verify discipline. For real point-in-time recovery, the mechanism is a base backup plus continuous WAL archiving, replayed to any target timestamp. `pg_verifybackup` checks a backup's structural integrity without doing a full restore — cheap enough to run on every backup, not just the ones you're about to rely on.

```bash
# retained, inspectable dump — not a pipe you can't re-run
pg_dump -Fc -f /custody/staging/claims_2026-08-05.dump mydb

# verify the backup is structurally sound before you trust it
pg_verifybackup /var/backups/pgbase/2026-08-05
```

**Power move:** `pg_verifybackup` catches a corrupt or truncated backup *before* the day you need it, which is the only day that matters.
**Blind spot:** it verifies the backup file is intact — it says nothing about whether the backup is *current enough*, or whether your WAL archive actually has continuous coverage back to that base backup. A gap in WAL archiving is invisible until you try to replay through it.

**MySQL.** Base backup plus binlog replay covers PITR the same way conceptually — a base snapshot, then a sequence of committed events replayed forward to the target moment.

**SQL Server.** SQL Server also supports point-in-time recovery via full, differential, and transaction-log backup chains. Ben works in SQL Server day to day, but the exact mechanics of that chain were not independently re-verified for this guide — treat any specific claim about SQL Server PITR as needing a check against current Microsoft documentation before you rely on it in a real incident.

**The habit that actually matters more than the mechanism:** a backup you have never restored is a hypothesis, not a control. [L03](./lessons/L03-every-operation-is-reversible.md) covers the restore-drill discipline in depth — restore into a throwaway scratch database on a schedule, compare row counts against a known-good reference, spot-check a handful of records you can name in advance, then tear the scratch environment down. The tool here is unglamorous: a script that runs the restore, runs the comparison queries, and writes a dated pass/fail line somewhere a second person can see it.

### Row-count, checksum, and aggregate-sum verification

This is the tool that turns "the job said success" into an actual claim. Four techniques, used together, not as alternatives:

```sql
-- row counts, source vs target — any variance must trace to a named rule (dedup, filter)
SELECT COUNT(*) FROM source_db.claims;
SELECT COUNT(*) FROM target_db.claims;

-- checksum over key fields — cheap way to catch silent corruption or reordering
SELECT SHA2(CONCAT_WS('|', claim_id, member_id, amount_cents, service_date), 256) AS row_hash
FROM claims
ORDER BY claim_id;

-- aggregate sums on money columns — catches truncation, sign flips, currency mistakes
SELECT SUM(amount_cents) FROM source_db.claims;
SELECT SUM(amount_cents) FROM target_db.claims;

-- null-rate comparison per column — a silently-failed coercion often shows up
-- as a column that used to be ~2% null and is now ~40% null
SELECT
  SUM(CASE WHEN diagnosis_code IS NULL THEN 1 ELSE 0 END) * 1.0 / COUNT(*) AS null_rate
FROM target_db.claims;
```

**Power move:** run all four (counts, checksums, sums, null-rates) as one reconciliation query file that lives next to the migration script, not as ad-hoc queries someone types once and forgets.
**Blind spot:** a matching checksum tells you the bytes agree, not that the *mapping* was correct — two systems can independently checksum-match a wrong-but-consistent transformation if the bug was in the transformation logic both sides trust. Checksums verify transfer integrity, not business-rule correctness; you still need referential-integrity checks and a few end-to-end spot-checks of records you can name and reason about by hand.

### Data-diff and reconciliation tooling

At real scale, hand-written comparison queries stop being honest — nobody re-runs a 40-line SQL script by hand every deploy. The category here is purpose-built data-diff tooling that automates row-count, checksum, and column-level comparison across two data stores, and reports variances instead of requiring someone to notice them. [L06](./lessons/L06-chain-of-custody-in-motion.md) treats automation at scale as mandatory, not optional, for exactly this reason: manual reconciliation neither scales nor stays honest under deadline pressure.

**Power move:** wiring reconciliation into the pipeline itself (fail the migration job if row counts or checksums don't reconcile) turns "someone should check this" into "the job won't finish until this checks out."
**Blind spot:** diff tooling reports what differs, not why — you still need someone who understands the transformation rules to look at every reported variance and either explain it or treat it as a real defect. A diff tool that's ignored because "it always flags a few rows" is worse than no diff tool.

### Masking, tokenisation, and synthetic data generation

Three different answers to "this non-prod environment needs realistic-looking data without holding the real thing," covered in depth in [L08](./lessons/L08-non-production-data.md):

- **Masking / obfuscation** (Tonic.ai, DATPROF, Broadcom Test Data Manager, Synthesized are active examples of the category) — irreversible substitution of realistic fake values for sensitive fields. Right for non-prod because it isn't meant to be reversed.
- **Tokenisation** (vault-backed) — replaces an identifier with a token that maps back to the real value via a vault, for someone with the right access. Standard for payment card numbers; systems that hold only tokens and can't de-tokenise or affect the cardholder data environment can be considered out of PCI scope.
- **Synthetic data generation** — statistically representative fake data, generated rather than derived from real records. Increasingly the answer where even masked real data is considered too risky, notably for AI training sets.

**Power move:** treat masking and subsetting as two separate controls, not one. A fully masked copy of the entire production table is still a minimisation failure if nobody needed the full volume — [L05](./lessons/L05-completing-the-list.md) names least-data as its own commitment.
**Blind spot:** masking a table doesn't mask the copies of that table that already exist — a masking pipeline that runs on the primary refresh does nothing for the CSV a developer exported last quarter, or the log line that captured a raw value before masking ran. This is the "shadow data" problem named in [L08](./lessons/L08-non-production-data.md): point-in-time masking doesn't close gaps in logs, analytics tables, or backups.

### Database subsetting

A distinct control from masking: reducing *volume*, not just sensitivity. A masked copy of ten million rows is still ten million rows of blast radius if a hundred would have done the job. Subsetting tools (several of the same vendors above cover this — DATPROF and Broadcom Test Data Manager both market subsetting alongside masking) select a referentially-consistent slice of a database rather than the whole thing.

**Power move:** subsetting shrinks every other risk multiplicatively — a smaller non-prod copy is a smaller thing to leak, a smaller thing to scan, a smaller thing to mask incompletely.
**Blind spot:** naive subsetting (e.g., `WHERE created_at > X`) can break referential integrity across tables if foreign keys aren't respected in the selection — the subset has to be relationship-aware or you'll ship a non-prod environment full of orphaned rows and broken joins, which developers will "fix" by loosening constraints, which quietly becomes the new normal.

### Secret managers and secret scanning

Storage mechanics belong to [`secrets-management`](../secrets-management/_index.md); this guide's angle, in [L07](./lessons/L07-secret-custody.md), is that a credential is data you're in custody of and gets the same discipline — checked out for a task, scoped, expiring, not resting anywhere permanent.

The current practiced tooling stack for the scanning side:

- **Gitleaks** — pre-commit and CI scanning for secret patterns before they land in a commit at all.
- **TruffleHog** — verified scanning across full git history, including commits that predate the current scanning setup.
- **GitHub native secret scanning** — free on public repos, with partner integrations that auto-revoke certain registered token types the moment they're detected.
- **GitGuardian** — enterprise-grade governance, dashboards, and incident workflow for organizations that need to prove a secret-handling process, not just run one.

**Power move:** none of this matters without the correction stated hard in [L07](./lessons/L07-secret-custody.md) — deleting a secret from git history (BFG, `git filter-repo`, force-push) does not invalidate the credential. It's still valid at the issuing system and already held by anyone who cloned or scraped the repo before cleanup. The order is always rotate first, clean history second.
**Blind spot:** secret scanners catch what looks like a secret in a diff. They don't catch a credential pasted into a Slack thread, embedded in a screenshot, or sitting in a saved connection profile in a desktop SQL client — the scanning tools cover the git-shaped part of the leak surface, not the whole surface.

### Audit logging

Answers the question a custody incident always eventually asks: who read this, and when? [L05](./lessons/L05-completing-the-list.md) names attributable action as its own commitment — individual accounts (never a shared login), session logging, and a query log that can actually answer "who read this patient's record last month?" without someone reconstructing it from memory.

**Power move:** the value of audit logging is almost entirely in whether it's ever tested *before* an incident — running the "who read this row last month" query as a drill, not just having the logging enabled and hoping it works when needed.
**Blind spot:** logging is usually turned on at the row/table level but not at the export or copy level — the log answers "who ran a query touching this table" but not "did that query's result set leave the system," which is the question that actually matters when a copy goes missing.

### Transaction-scoped SQL clients and the inspect-before-commit habit

Not a product — a posture, made real by explicit transaction boundaries with a pause for human inspection between the write and the commit. This is the cheapest, highest-leverage tool in this entire file, and it costs nothing but the discipline to type three extra lines.

```sql
BEGIN;

UPDATE claims
SET status = 'archived'
WHERE tenant_id = 42 AND filed_at < '2025-01-01';

-- STOP. Look at what actually changed before deciding.
SELECT COUNT(*) FROM claims
WHERE tenant_id = 42 AND filed_at < '2025-01-01' AND status = 'archived';

-- only then:
COMMIT;
-- or, if the count is wrong:
-- ROLLBACK;
```

**Power move:** this single habit — never running a mutating statement outside an explicit transaction you inspect before committing — closes most of the "one lost clause" failure mode named in [L04](./lessons/L04-manage-blast-radius.md), because the inspection step is where a missing `WHERE tenant_id = 42` gets caught while it's still free to undo.
**Blind spot:** some engines and drivers auto-commit by default, and some ORMs abstract the transaction away entirely — the habit only works if you know your tool isn't silently committing for you. Verify the autocommit setting before you trust the pause.

### Dry-run modes and staging harnesses

A dry-run flag (`--dry-run`, `--what-if`, a mode that logs intended changes without applying them) and a staging environment that mirrors production closely enough to be a meaningful rehearsal are the tools behind the blast-radius escalation ladder in [L04](./lessons/L04-manage-blast-radius.md): count, then sample, then a small transactional batch you inspect, then a throttled full run with a tested kill switch.

**Power move:** a dry-run mode you actually run — not one that exists in the tool's help text and has never been exercised — turns "I think this will affect about ten thousand rows" into a number you can verify before you commit to it.
**Blind spot:** a dry run against staging only tells you what would happen to staging's data — if staging is stale, subsetted differently than production, or missing the one edge-case row that breaks your query, the dry run passes clean and the real run doesn't. This is why [L08](./lessons/L08-non-production-data.md)'s masking/subsetting discipline matters even for staging environments used purely for rehearsal.

## Choosing under pressure

**"I have to move this data today — what do I reach for, in what order?"**

1. **Scope the credential first, not last.** Before you touch anything: read-only if you're only reading, scoped to the schema/tenant you actually need, checked out for this task rather than a standing grant. This is cheap to get right at the start and expensive to retrofit after ([L04](./lessons/L04-manage-blast-radius.md), [L07](./lessons/L07-secret-custody.md)).
2. **Take the retained backup before you write anything.** `pg_dump`/equivalent to a file with an owner and a name, not a pipe. This is the artifact that makes "never destroy the source" ([L02](./lessons/L02-never-destroy-the-source.md)) actually true rather than aspirational.
3. **Run the count-first ladder before the real operation.** `COUNT(*)` with your exact predicate, then `SELECT ... LIMIT 10` and actually read the rows, then a small transactional batch you inspect before committing. Don't skip straight to the full run because you're confident — confidence is exactly the condition under which this ladder catches the one-clause mistake ([L04](./lessons/L04-manage-blast-radius.md)).
4. **Move through a named staging area, not wherever's convenient.** The dump file, the CSV, the export — give it an owner and a destruction deadline the moment it's created, not after ([L06](./lessons/L06-chain-of-custody-in-motion.md)).
5. **Verify with more than "the job didn't throw."** Row counts, checksums, aggregate sums, null-rate comparison, referential integrity, and at least one end-to-end spot-check of a record you can name in advance ([L02](./lessons/L02-never-destroy-the-source.md), [L06](./lessons/L06-chain-of-custody-in-motion.md)).
6. **Only then, on a later day, remove the source** — gated on the verification artifact existing and a second person being able to independently agree with it ([L02](./lessons/L02-never-destroy-the-source.md)).
7. **If the destination is non-production, mask and subset before anything real lands there** — this is the step that's easiest to skip under deadline pressure and the one regulators and incident post-mortems return to most often ([L08](./lessons/L08-non-production-data.md)).

The temptation under a real deadline is to compress this list — skip the dry run, skip the retained backup, "just this once" run the full operation without the sampling step. [L10](./lessons/L10-building-a-custody-culture.md) names this directly: these controls are the first thing proposed for removal near a deadline, and holding the line means naming a concrete, honestly-costed safer alternative, not a bare refusal.

## Setup that pays rent

Configured once, these keep paying off on every future operation without anyone having to remember to be careful:

- **A verified restore drill, on a documented schedule.** Restore a real backup into a throwaway scratch database, compare row counts and spot-check known records against a reference, tear it down, write down the date and result. This is the only thing that turns "we have backups" from a hope into a fact ([L03](./lessons/L03-every-operation-is-reversible.md)).
- **A masked non-prod refresh, run automatically on every environment sync.** Masking that happens by default on refresh means no developer has to remember to ask for it, and no unmasked production data enters a lower environment by omission ([L08](./lessons/L08-non-production-data.md)).
- **Secret scanning wired into CI, not just pre-commit.** Pre-commit hooks get bypassed (`--no-verify`, a rushed contributor); a CI gate that fails the build on a detected secret is the backstop. Pair it with a documented rotation runbook so a detection actually leads to a dead credential, not just a removed line in history ([L07](./lessons/L07-secret-custody.md)).
- **A reconciliation query template that ships with every migration.** Row counts, checksums, aggregate sums, null-rates, referential integrity — as a file next to the migration script, not reinvented from memory each time ([L02](./lessons/L02-never-destroy-the-source.md), [L06](./lessons/L06-chain-of-custody-in-motion.md)).
- **A pre-flight custody checklist before any bulk operation or any handoff of production credentials.** A short, written list walked through and answered before someone is trusted with access — the artifact that makes "custody is earned" checkable rather than a slogan ([L01](./lessons/L01-custody-is-earned-not-granted.md), [L10](./lessons/L10-building-a-custody-culture.md)).

## See also

- [`processes/data-migration-safety`](../processes/data-migration-safety/_index.md) — the runbook mechanics of a safe migration; this guide owns the custody ethic and the auditable record, not the step-by-step procedure.
- [`secrets-management`](../secrets-management/_index.md) — where and how secrets are actually stored and rotated; this guide covers the posture of holding one.
- [`test-data-management`](../test-data-management/_index.md) — the broader discipline of non-production data, of which masking/subsetting/synthetic generation are the tools.
- [`database-migrations-schema-evolution`](../database-migrations-schema-evolution/_index.md) — schema change mechanics, distinct from the data-custody questions this guide covers.
- [`data-privacy-pii-lifecycle`](../data-privacy-pii-lifecycle/_index.md) — what PII is and how it moves through its lifecycle, prerequisite context this guide assumes rather than re-teaches.
- [`privacy-compliance-law`](../privacy-compliance-law/_index.md) — the legal regimes (GDPR, HIPAA, PCI) referenced throughout; this guide treats them qualitatively, not as legal advice.
- [`incident-response`](../incident-response/_index.md) — handling from the moment a custody incident is declared onward; [L09](./lessons/L09-when-it-goes-wrong.md) covers only the recognition-and-containment moment before declaration.
