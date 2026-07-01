# Lineage & Reconciliation — Proving Every Record Arrived, Exactly Once

> Reliability is provable completeness — lineage tags say where each record came from, reconciliation counts catch the records that silently went missing.

**Tier:** Advanced · **Lesson handle:** A reconciliation check — the two counts, the cadence, the lineage tag, the divergence alert

---

## Intuition

Imagine you run a courier company. Every morning you hand off 1,200 packages to a third-party delivery fleet. At end of day, the fleet reports 1,180 deliveries. You have two ways to respond: shrug and say "the trucks ran without breaking down," or pull out your manifest and find the 20 packages that never arrived.

Most integration pipelines are built like the first courier company. The webhook fired, the sync job exited with code 0, the API returned 200 — so it must have worked. That logic is exactly backwards. An exit code tells you the pipe didn't catch fire. It tells you nothing about whether 1,200 records entered and 1,200 records landed on the other side.

**Every integration is guilty until monitored: assume it will fail silently, so design it to fail loud, re-run without corrupting data, and prove that every participant record arrived exactly once.** That proof is what lineage and reconciliation give you. Lineage is the chain-of-custody label on every record — source system, job ID, timestamp — that lets you trace any single row back to its origin. Reconciliation is the periodic headcount that surfaces the gap between what was sent and what arrived. Together they transform "it ran" into "it ran correctly and completely," which is the only statement that matters when the records in question are real people's survey responses, incentive payments, or biometric consent flags.

For Interpret, where the GEG panel is the product moat, losing 20 completion records silently is not a minor data-quality issue. It is a research validity problem, a participant-payment problem, and potentially a compliance problem if those records included consented video sessions. The operations leader who owns that panel does not want to trust that the sync worked. She wants a number she can check.

---

## What's actually happening

### Data lineage: the chain-of-custody label

Every record in a pipeline should carry metadata that answers three questions: where did it come from, what moved it, and when did the move happen.

In practice this usually means adding a small set of columns or a JSON metadata block to every row written downstream. A minimal lineage tag looks like:

```
source_system: "survey-platform"
job_id: "sync-completions-2026-06-20T14:00:00Z"
ingested_at: "2026-06-20T14:03:47Z"
source_record_id: "survey-platform::completion::abc123"
```

The `source_record_id` is the most important field. It is a globally unique identifier that combines the name of the originating system with that system's own primary key. When you later discover a row in your destination that looks wrong — a duplicate, a corrupted field, an orphan with no corresponding participant — you can trace it back to a specific record in a specific system at a specific moment. Without that tag, you are doing archaeology in the dark.

Lineage tags also power idempotency. If your sync job writes `source_record_id` to a unique-indexed column in the destination, a second run of the same job will fail gracefully on duplicates rather than inserting them silently. Lineage and idempotency are the same idea expressed at different layers: one is about proving provenance, the other is about preventing corruption on re-run. They reinforce each other.

In a system like Interpret's, where AI-generated glue code (Lovable, Base44, Cursor) wires SaaS tools together, lineage tags are the minimum hardening you apply to any AI-generated sync. The code may be brittle. The data it moves must be traceable.

### Reconciliation: the periodic headcount

Reconciliation is the act of comparing a count (or checksum) in the source against a count (or checksum) in the destination, on a cadence, and alerting when they diverge.

The simplest form is a row count: "the survey platform recorded 1,200 completions for the past 24 hours; our downstream Supabase table shows 1,180 completions for the same window." That 20-record gap is the reconciliation signal. It is not a proof of what went wrong — it is a proof that something did go wrong, which is the first and most important step.

Once you have the gap, lineage takes over. You query the source for all `source_record_id` values in the window. You query the destination for the same. The set difference gives you the exact IDs that are missing downstream. You can then trace those IDs through your job logs to find where in the pipeline they dropped: did the sync job never pick them up? Did it pick them up but fail to write them? Did it write them but to the wrong partition? Each of those is a different bug, and lineage is the thread you pull to unravel it.

Reconciliation can operate at multiple granularities. A coarse daily count catches drift that accumulated over 24 hours. A finer hourly count catches a sync job that silently stopped mid-run. A checksum reconciliation (summing a numeric field like `incentive_amount` on both sides) catches records that arrived but arrived wrong — the row count matches, but a value was mangled in transit. Which granularity you choose depends on how long you can tolerate a gap before it becomes a business or compliance problem. For incentive payments, that tolerance is probably measured in hours, not days.

### Exactly-once accounting vs. at-least-once delivery

It is worth being precise about what "exactly once" means here, because the phrase is used two different ways in distributed systems.

In messaging systems, "exactly-once delivery" is famously hard (sometimes impossible) and refers to the transport layer guarantee. In practice, most reliable systems settle for at-least-once delivery paired with idempotent consumers — meaning the message may arrive more than once, but the consumer is built to absorb duplicates without double-writing.

"Exactly-once accounting" — the phrase used in this lesson — is a softer, auditable claim. It means: when you count the records that should exist in the destination, and count the records that do exist, they match. It does not require the transport layer to be perfect. It requires your lineage and dedup logic to be correct, and your reconciliation process to verify the final state. You can tolerate duplicate deliveries as long as your idempotency key prevents duplicate writes. The reconciliation count then validates that the final landed count equals the expected count, regardless of how many times each record transited the pipe.

This distinction matters for Interpret because it removes the need to solve an impossible problem (perfect delivery) and replaces it with a tractable one (auditable final state). The operations leader does not need to trust the pipe. She needs to trust the count.

---

## The workflow (copy this)

### Step 1 — Attach a lineage tag at write time

When your sync job or webhook handler writes a record to the destination, always write these fields alongside the payload:

- `source_system` — the name of the originating SaaS tool (e.g., `"survey-platform"`)
- `job_id` — the identifier of the specific sync run that moved this record
- `ingested_at` — the UTC timestamp when the record landed in the destination
- `source_record_id` — a namespaced unique ID: `"<source_system>::<entity_type>::<original_id>"`

Index `source_record_id` as unique in the destination table. This gives you idempotency for free: re-running the job on the same window will skip (or upsert) records that already landed.

### Step 2 — Define your reconciliation window and cadence

Decide the time window you will reconcile over (e.g., the previous 24 hours of completions) and the cadence (e.g., run the reconciliation check every 6 hours). Shorter windows and higher cadence = earlier detection, but also more operational noise if your source system has delayed writes.

### Step 3 — Run the reconciliation check

```sql
-- Source count (queried via API or a read replica of the source)
-- Expected: 1200 for the window 2026-06-19T00:00Z to 2026-06-20T00:00Z

-- Destination count
SELECT COUNT(*)
FROM survey_completions
WHERE source_system = 'survey-platform'
  AND ingested_at >= '2026-06-19T00:00:00Z'
  AND ingested_at < '2026-06-20T00:00:00Z';

-- If counts diverge, find the missing IDs:
SELECT source_record_id
FROM survey_completions
WHERE source_system = 'survey-platform'
  AND ingested_at >= '2026-06-19T00:00:00Z'
  AND ingested_at < '2026-06-20T00:00:00Z';
-- Diff this set against the IDs returned by the source API for the same window.
```

### Step 4 — Alert on divergence

If `|source_count - destination_count| > threshold`, emit an alert. The threshold should be zero for high-stakes data (payments, consented video records). For lower-stakes data you might tolerate a small lag window before alerting.

The alert must include: the window, the source count, the destination count, the delta, and a link to the job log. It should route to the person who owns the integration — and if that person is unavailable, to a fallback who can actually do something about it.

### Step 5 — Trace and replay

For each missing `source_record_id`, look it up in the job log. Determine whether the job attempted to write it (write failed), never fetched it (fetch gap), or fetched it but silently dropped it (mapping bug). Fix the root cause, then replay the missing records through the idempotent write path. Because your destination has a unique index on `source_record_id`, replaying already-landed records is safe.

---

### Reconciliation drift detection — the safety net beneath every sync

```mermaid
flowchart TD
    A["Source system\n1,200 completions"] --> C[Reconcile]
    B["Destination system\n1,180 completions"] --> C
    C --> D{Counts equal?}
    D -- Yes --> E[OK — log result]
    D -- No --> F["Compute missing set\n(the 20)"]
    F --> G["Trace via lineage tags\n(source_record_id)"]
    G --> H{Where did they drop?}
    H -- "Fetch gap" --> I["Job never fetched them\n→ re-fetch window"]
    H -- "Write failure" --> J["Write failed silently\n→ replay from DLQ"]
    H -- "Mapping bug" --> K["Record malformed\n→ fix mapping, replay"]
    I --> L["Raise loud alert\nQueue for replay"]
    J --> L
    K --> L
```

*Reconciliation as the after-the-fact catcher of silent failure: source and destination counts feed a compare step; divergence triggers lineage-traced root-cause analysis and loud alerting before replay.*

---

## Produce the artifact

Write a reconciliation check document (a runbook entry or a small script + alert definition) that contains all five of the following:

1. **Source count query or API call** — how you get the expected count for the window from the originating system.
2. **Destination count query** — the SQL (or equivalent) that counts landed records for the same window, filtered by `source_system` and `ingested_at`.
3. **Cadence** — how often the check runs and why that cadence fits the business tolerance for data gap.
4. **Lineage tag definition** — the four fields (`source_system`, `job_id`, `ingested_at`, `source_record_id`) with their types and the unique-index constraint.
5. **Divergence alert** — what fires, what it says, who it goes to, and what the recipient is expected to do first (check the job log for missing IDs).

This artifact is a complete operational artifact: someone who has never seen the integration before can pick it up, run the check, and know within five minutes whether the data is complete and where to look if it is not.

---

## Pitfalls

**Reconciling the wrong window.** Source systems often have delayed writes — a survey completion recorded at 23:58 might not be queryable via the API until 00:05. If your reconciliation window closes exactly at midnight, you will see a phantom gap every night. The fix is to reconcile with a lag: check yesterday's window at noon today, not at midnight.

**Counting by ingested_at when you should count by source event time.** If your destination filters by `ingested_at` and your source filters by `completed_at`, you will get count mismatches that look like missing records but are actually timing windows. Align both sides on the same event timestamp.

**Treating a count match as proof of correctness.** A count match proves completeness, not correctness. If a record arrived but with a corrupted `participant_id`, the count is right but the data is wrong. Add a checksum reconciliation on at least one high-stakes field (like `incentive_amount`) to catch value-level corruption.

**Alerting on divergence without actionable context.** An alert that says "counts differ" without providing the window, the delta, and a link to the job log generates more fear than it resolves. The alert is only valuable if the person who receives it can act on it within minutes, not hours of investigation.

**Forgetting that the source API may paginate.** When you pull the source count via API, a naive call may return only the first page (e.g., 100 records) even if 1,200 exist. Always assert that your source count query is complete — check for pagination headers, use a count endpoint if the API offers one, or verify that a direct DB read of the source is available.

**Assuming lineage tags are immutable.** If your sync job writes a lineage tag and then a later migration removes or renames that column, you lose the audit trail retroactively. Treat lineage columns as append-only, schema-locked fields that require an explicit migration review before any change.

---

## Terms used

**Chain of custody** — The documented sequence of systems and transformations a record has passed through, from origin to destination, with timestamps at each step.

**Data lineage** — Metadata attached to a record that identifies its source system, the job that moved it, and when it arrived. Enables root-cause tracing when data is missing or corrupted.

**Destination count** — The number of records the downstream system holds for a given time window. Compared against the source count during reconciliation.

**Divergence** — The condition where source count and destination count for the same window do not match, indicating that some records are missing, duplicated, or misdirected.

**Exactly-once accounting** — The auditable guarantee that the final landed count of records in the destination equals the expected count from the source, achieved via idempotent writes and reconciliation — not via a transport-layer guarantee.

**Idempotency key / source_record_id** — A unique identifier that is stable across re-runs, used to prevent duplicate writes when a record is delivered or processed more than once.

**Lineage tag** — The set of metadata fields (`source_system`, `job_id`, `ingested_at`, `source_record_id`) attached to every record at write time.

**Missing set** — The set of `source_record_id` values present in the source but absent from the destination for a given reconciliation window. The delta you investigate after detecting divergence.

**Phantom gap** — A false divergence signal caused by timing misalignment between source and destination queries, not by actual missing records.

**Reconciliation** — The periodic comparison of record counts (and optionally checksums) between source and destination to detect silent data loss or corruption.

**Reconciliation cadence** — How frequently the reconciliation check runs. Should be chosen based on how long the business can tolerate an undetected data gap.

**Silent failure** — An integration failure that produces no error, no alert, and no visible symptom — only a gap in the data, discoverable only by active monitoring.

**Source count** — The number of records the originating system holds for a given time window. The expected baseline for reconciliation.

---

## Going deeper

The core idea in this lesson is not novel — it is double-entry bookkeeping applied to software. Accountants have reconciled ledgers for centuries. Every debit has a corresponding credit; every closing balance must match the prior balance plus net activity. When it does not, you find the discrepancy before you close the books. Integration engineers are slower to adopt this discipline than accountants, which is why silent data loss is so common.

If you want to build a more rigorous lineage system, look at the open-source data observability tools that have emerged to formalize these ideas: Great Expectations (data quality assertions), dbt tests (schema and row-count checks as first-class CI artifacts), and Monte Carlo or Anomalo (statistical drift detection that goes beyond simple counts). These tools let you encode reconciliation checks as tested, versioned code rather than ad-hoc scripts.

For Interpret specifically, the highest-leverage place to start is the GEG completion-to-incentive pipeline. If a participant completes a survey and the completion record is lost in transit before the incentive system sees it, that participant does not get paid. That is a trust violation with a real human who volunteered their time and data. A daily reconciliation check on that pipeline — source completions vs. incentive-system records — with a zero-divergence alert threshold is the single most concrete thing you can build to protect that relationship.

The PanelOps human-approval gate extends this logic in one direction: before any destructive or participant-facing action is executed, a human sees it and can decline. Reconciliation extends the same logic in the other direction: after any sync or webhook handler runs, a count check verifies it completed correctly. Together they bracket the integration with human oversight on both ends — which is exactly what "I won't make your data my mess" looks like in practice.

One honest tradeoff to name: reconciliation adds operational complexity. You now have a check that can alert, and alerts that can page people at inconvenient hours. The answer is not to skip reconciliation but to tune the alert threshold carefully, suppress known-good timing lags, and route alerts to people who have the context and access to act. A badly tuned reconciliation alert that cries wolf every night is almost as bad as no alert — it trains the team to ignore it. Start with a conservative threshold (allow for a small lag window) and tighten it as you learn the system's normal behavior.
