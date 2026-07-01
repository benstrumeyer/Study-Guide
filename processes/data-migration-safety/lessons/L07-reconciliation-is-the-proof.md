# Reconciliation Is the Proof It Worked

> Prove correctness with balanced row counts and diffed ledgers before trusting the new store or contracting the old — a clean run is not a correct run.

**Tier:** Advanced · **Lesson handle:** A reconciliation report showing source count, destination count, quarantine count, ledger sum diff, and spot-check pass/fail — with every panelist accounted for and a signed green-light or a documented halt.

---

## Intuition

Imagine you are a bank auditor handed two printouts at the end of the day: the teller's log and the vault ledger. Your job is not to trust either one. Your job is to make them agree — down to the penny — before you sign off. If they agree, the day closed clean. If they are off by even one dollar, you do not call it close enough; you stop, find the discrepancy, and refuse to let the next day's trading open until the prior day balances.

A data migration is exactly this audit, and reconciliation is the moment you do it. The migration has already run: the expand phase added a new column or table, the backfill swept records across, the staging pipeline landed raw data in a destination schema. Everything looks fine from the outside. Rows are there. The new app is reading them. But "looks fine" is not the same as "is correct." Counts can match while values are scrambled. A webhook that fired twice could have doubled a record and then deleted the original, leaving you with the right row count and entirely wrong content. A character-encoding bug could have silently corrupted every name that contained an accented character — and if you never diff the values, you will never know.

**Reconciliation is the structured, mandatory step that transforms "the migration ran" into "the migration is correct."** It is not a confidence check you do if you have time. It is the gate. Nothing — no read-switch, no write-switch, no contract/drop of the legacy column — happens until reconciliation passes. When it passes, you have an auditable report you can hand to the non-technical operations owner and say: every panelist is accounted for. When it fails, legacy stays authoritative, the migration is halted, and you investigate before taking another step.

---

## What's actually happening

Reconciliation has three distinct layers, and you need all three. They catch different classes of error.

**Layer 1: Row-count reconciliation.** Every record that existed in the source must appear in exactly one of three buckets in the destination: migrated successfully, intentionally skipped (with a documented reason), or quarantined (flagged as unmigratable with a reason). The invariant is:

```
source_count = migrated_count + skipped_count + quarantined_count
```

If this equation does not balance to zero unexplained difference, you have lost or duplicated records. This is the coarsest check and the easiest to automate. But it is also the easiest to pass while still being wrong, because it says nothing about the content of the rows.

**Layer 2: Ledger/value reconciliation for money-touching and key aggregate fields.** For any field that carries financial or high-stakes semantic meaning — incentive balances, payment totals, consent timestamps, completion counts — you sum both sides and diff. If panelist reward balances in the source sum to $47,823.14 and in the destination they sum to $47,823.13, that one-cent drift is a bug. Not a rounding note. Not "close enough." A bug. The same discipline that governs a financial close governs a migration of payment data. One cent of drift means one row was written incorrectly, and you do not know which one.

This is the layer most teams skip because it feels excessive for non-financial data. Do not skip it. Even for non-money fields, summing a numeric aggregate (survey completion counts, consent version numbers, age values) and diffing both sides catches transformation errors that row counts will never surface.

**Layer 3: Spot-check sampling.** Even when counts balance and aggregate sums match, you can have systematic scrambling: all the email addresses landed in the phone field and all the phone numbers landed in the email field — the counts are right, the sums are vacuously right, and every single record is wrong. Spot-checking a statistically meaningful random sample of records (or a deterministic sample: every Nth row, plus every record in a special category like minors or international panelists) and doing a field-by-field diff catches this class of error. The sample does not need to be exhaustive; it needs to be large enough that a systematic error would appear in it.

The output of all three layers feeds a single decision node: do all checks balance within their defined thresholds? If yes, you get the green light to proceed with the cutover sequence. If any check fails, the migration halts and legacy remains authoritative. There is no partial green-light. A failed spot-check halts just as firmly as a failed row count.

---

## The workflow (copy this)

```
reconciliation-gate:

STEP 1 — Count the source
  SELECT COUNT(*) FROM source_table
  WHERE migrated_at IS NULL OR migrated_at >= :migration_start
  -- capture: source_count

STEP 2 — Count the destination buckets
  SELECT
    COUNT(*) FILTER (WHERE status = 'migrated')   AS migrated_count,
    COUNT(*) FILTER (WHERE status = 'skipped')    AS skipped_count,
    COUNT(*) FILTER (WHERE status = 'quarantined') AS quarantine_count
  FROM migration_log
  WHERE migration_run_id = :run_id
  -- capture: migrated_count, skipped_count, quarantine_count

STEP 3 — Balance the equation
  unexplained = source_count
              - (migrated_count + skipped_count + quarantine_count)
  ASSERT unexplained == 0
    ELSE: HALT — log discrepancy, keep legacy authoritative

STEP 4 — Ledger diff (for every money/key aggregate field)
  source_sum      = SELECT SUM(reward_balance) FROM source_panelists
  destination_sum = SELECT SUM(reward_balance) FROM new_panelists
  drift = ABS(source_sum - destination_sum)
  ASSERT drift <= :allowed_threshold  -- typically $0.00 for money
    ELSE: HALT — log field, drift value, keep legacy authoritative

STEP 5 — Spot-check sample
  sample_ids = SELECT id FROM source_table ORDER BY random() LIMIT :n
               UNION ALL
               SELECT id FROM source_table WHERE is_minor = true LIMIT :m
  FOR each id in sample_ids:
    source_row = fetch from source
    dest_row   = fetch from destination
    diff       = field_by_field_compare(source_row, dest_row)
    IF diff is non-empty: log it, increment failure_count
  ASSERT failure_count == 0
    ELSE: HALT — attach diff samples to report, keep legacy authoritative

STEP 6 — Emit auditable report
  report = {
    run_id, timestamp, run_by,
    source_count, migrated_count, skipped_count, quarantine_count,
    unexplained_diff,
    ledger_fields: [{ field, source_sum, dest_sum, drift }],
    spot_check: { sample_size, failure_count, failure_samples },
    verdict: GREEN | HALTED,
    next_action: "switch reads" | "investigate [field/run/id]"
  }
  WRITE report to: audit_log table + human-readable export
  IF verdict == GREEN: proceed to cutover sequence
  IF verdict == HALTED: page on-call, open incident, do not proceed
```

The reconciliation script must be **re-runnable**. Run it once before you switch reads. Run it again after you switch reads but before you switch writes. Run it a final time before you contract legacy. Each run is a separate, timestamped report entry in the audit log.

---

## The reconciliation gate (diagram)

```mermaid
flowchart TD
    A["Source counts"] --> D{"All balance\nwithin threshold?"}
    B["Destination counts"] --> D
    C["Ledger sums"] --> D
    E["Sample spot-check"] --> D
    D -- Yes --> F["Green-light:\nswitch reads, switch writes,\nthen contract legacy"]
    D -- No --> G["HALT:\nkeep legacy authoritative,\ninvestigate discrepancy"]
    F --> H["Auditable reconciliation report\n(non-technical owner can read)"]
    G --> H
```

*Every input must independently pass before the gate opens; a single failure halts the entire cutover regardless of which layer caught it.*

---

## Produce the artifact

Write a reconciliation script (SQL + a thin orchestration layer in whatever language your stack uses — Python, Node, a shell script) that:

1. Accepts a `migration_run_id` as input.
2. Executes all three layers: count balance, ledger diff on at least one key numeric field, and a random spot-check of at least 50 records.
3. Emits a single JSON or Markdown report with every field listed in the workflow above.
4. Exits with a non-zero status code when verdict is HALTED so that a CI pipeline or deployment script can gate on it.
5. Writes the report to a durable, append-only location (a database audit table, an S3 bucket with object lock, a signed file) so it is available for post-incident review.

The report must be readable by a non-technical operations owner. That means: plain English verdict at the top, numbers in human-readable format, and a clear statement of what was checked and what was found. Avoid internal jargon in the report body; save technical detail for an appendix.

---

## Pitfalls

**Pitfall 1: Treating a clean run as a correct run.** The migration pipeline completed without errors. No exceptions were raised. You declare victory. But the pipeline could have silently dropped records that failed a soft validation, or written nulls where values were expected, or double-written records that were later deduplicated — leaving you with the right count and wrong data. A clean run only proves the code did not crash. Reconciliation proves the data is correct.

**Pitfall 2: Reconciling against a moving source.** If the source database is still accepting writes during migration, your source count at time T1 will not match your source count at time T2 when reconciliation runs. You need to either freeze writes to the source during reconciliation (acceptable for a short migration window), or reconcile against a point-in-time snapshot, or account for the delta by reconciling only records with `created_at <= :cutoff`. Define your reconciliation boundary before migration starts, not after.

**Pitfall 3: Allowing thresholds where thresholds do not belong.** For money-touching fields, the allowed drift threshold is zero. Teams sometimes set a tolerance like "within 0.01%" because they assume some rounding is unavoidable. This is almost always wrong: if you know a transformation will produce rounding, encode that rounding rule explicitly and reconcile against the expected rounded value. A non-zero threshold for financial data means you have accepted that some amount of money is unaccounted for. That is not a tradeoff; that is a bug you have decided to live with.

**Pitfall 4: Reconciling counts but not values.** Row-count reconciliation is necessary but not sufficient. A migration that maps column A to column B and column B to column A will pass every count check and fail every spot-check. If you only automate count checks, you will ship this class of error to production.

**Pitfall 5: The non-re-runnable reconciliation script.** If your reconciliation script has side effects (deletes temp tables, marks records as reconciled-do-not-recheck) you cannot safely re-run it. Write it to be idempotent: running it twice produces the same report with the same verdict. This matters because you will want to re-run it after investigating a failure, and you do not want the second run to see a different state than the first.

**Pitfall 6: Keeping the report in a local file.** A reconciliation report that lives on an engineer's laptop is not auditable. The operations owner cannot read it. It disappears when the laptop is wiped. Write the report to a durable, shared, append-only location from the start. This is not bureaucracy; it is the artifact that proves — to the operations owner, to a future auditor, to yourself six months from now — that the migration was done correctly.

---

## Terms used

**Reconciliation** — The structured process of proving that a migration is correct by balancing record counts, diffing aggregate values, and spot-checking individual records. A reconciliation gate is the decision point at which this process either clears the way for cutover or halts the migration.

**Row-count reconciliation** — Verifying that every source record is accounted for in exactly one of three buckets: migrated, intentionally skipped, or quarantined. The counts must sum to the source total with zero unexplained difference.

**Ledger diff** — Summing a numeric field on both the source and destination and computing the absolute difference. Used for money-touching or high-stakes aggregate fields where any nonzero drift indicates a transformation error.

**Spot-check sampling** — Selecting a random or deterministic sample of individual records and doing a field-by-field comparison between source and destination. Catches systematic value-scrambling errors that aggregate checks miss.

**Reconciliation gate** — The explicit decision node at which reconciliation results determine whether the migration proceeds (green-light) or halts (keep legacy authoritative). Nothing in the cutover sequence happens before the gate opens.

**Quarantine** — A holding bucket for source records that could not be migrated cleanly (failed validation, missing required fields, ambiguous identity). Quarantined records are counted, documented with a reason, and routed to human review. They do not silently disappear.

**Auditable report** — A durable, timestamped, re-runnable-reproducible output of the reconciliation run. Contains enough information for a non-technical operations owner to confirm that every record is accounted for, and enough detail for an engineer to reproduce the check independently.

**Migration run ID** — A unique identifier for a specific execution of the migration pipeline. Ties together every log entry, every reconciliation result, and every quarantine record from that run, making post-incident investigation tractable.

**Green-light** — The reconciliation verdict that permits the cutover sequence to proceed: switch reads to the new store, switch writes to the new store, then contract (drop) legacy. Issued only when all three reconciliation layers pass.

**HALT** — The reconciliation verdict that freezes the migration in place and keeps legacy authoritative. Issued when any reconciliation layer fails. Investigation and remediation must complete before reconciliation is re-run.

---

## Going deeper

The financial-close analogy runs deeper than it might seem. Double-entry bookkeeping — every debit has a corresponding credit, and the books must balance to zero — is reconciliation applied to every individual transaction rather than just at migration time. If you are migrating payment or incentive data for the GEG panel, consider whether you can apply a similar invariant: for every row in the source, emit a corresponding "migration debit" and "migration credit" entry, and reconcile that sub-ledger to zero. This gives you a per-record audit trail rather than just an aggregate one.

For large panels where a full spot-check of all records is impractical, stratified sampling is more reliable than pure random sampling. Partition the source by cohort (minors vs. adults, active vs. inactive, domestic vs. international, high-value vs. standard incentive tier) and sample from each stratum. This ensures that a transformation error that only affects one stratum — say, a timezone bug that only manifests for panelists in a specific region — does not escape detection by landing outside your random sample.

Re-runnability deserves its own engineering investment. The reconciliation script should be version-controlled alongside the migration code, accept the same `migration_run_id` parameter every time, and produce deterministic output given the same database state. Treat it as a first-class artifact of the migration: it is the proof that the work was done correctly, and it should be as carefully maintained as the migration itself.

Finally: the reconciliation report is a communication artifact, not just a technical output. The non-technical operations owner needs to be able to read it and understand what it says without asking an engineer to interpret it. Write the verdict in plain English at the top. Summarize what was checked, what passed, and what (if anything) was quarantined. Save the raw numbers for a table further down. A report that requires a technical translator to interpret is a report that will not be trusted — and a migration whose correctness cannot be communicated to the person who owns the data is a migration that has not, in any meaningful sense, been signed off on.
