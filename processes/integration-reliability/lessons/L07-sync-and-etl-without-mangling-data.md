# Sync & ETL — Moving Data in Bulk Without Mangling It on the Way In

> Bulk syncs need a schema contract at the door, an explicit field map, and resumability — or one mid-run death skips or double-processes thousands of panelists.

**Tier:** Advanced · **Lesson handle:** An ingest contract — the validation schema, the field-mapping table, and the mid-run resume strategy

---

## Intuition

Imagine you run a nightly van service that shuttles panelists' demographic records from a survey vendor into your central panel database. Each run picks up 10,000 passenger records, drives them across town, and drops them at the destination. Now imagine the van blows a tire at passenger 4,000. What happens to the other 6,000? Did you drop them, or are they already on the curb waiting to be picked up again? And when you send a replacement van, do you pick up everyone — including the first 4,000 who already arrived — and drop them off a second time? If those first 4,000 have changed addresses since the first trip, does the second drop-off undo those changes?

That is bulk sync. Every anxiety in that analogy maps to a real failure mode: partial runs, double-processing, silent overwrites of fresher data. The difference between a team that sleeps well and one that discovers on a Tuesday that 6,000 panelist incentive eligibility flags are wrong is one thing: **a sync pipeline with a contract at the door, a translation table in the middle, and a checkpoint at every mile marker.**

This lesson is about building that pipeline so that when the van breaks down — and it will — you know exactly where it stopped, you can resume from that mile marker, and the destination ends up with exactly the right records, not one more and not one fewer.

---

## What's actually happening

### ETL: Extract, Transform, Load

A sync pipeline has three phases, and each one is a distinct failure surface.

**Extract** is pulling data from the source system. For Interpret's GEG panel, that might mean calling a survey vendor's export API, pulling a CSV drop from an incentives platform, or reading a database snapshot. The key risk here is completeness: did you get all the records for the window you care about, or did pagination cut off, an auth token expire, or a rate limit kick in and silently truncate the result set? Good extraction is defensive — it validates that the record count from the source matches what you fetched before moving on.

**Transform** is where the data gets reshaped to fit your system's schema. This is the most dangerous phase in an AI-glue stack. When Lovable or Base44 generated the sync job, it made assumptions about which field maps to which. The survey vendor calls the participant `participant_id`. Your panel database calls them `panelist_uuid`. Those two identifiers are probably not the same format and definitely not the same value. The transform step must contain an explicit, documented mapping: every source field, its destination field, any type conversion (string to integer, ISO date to epoch), and what to do when a source field is null or missing. If that mapping lives only in the AI-generated code comment, and that code is deleted and regenerated six months later, you have lost the translation table and are now writing garbage into production.

**Load** is writing the transformed records into the destination. The critical choice here is whether you do a blind insert, an upsert, or a merge. A blind insert is the worst option for sync: if a record was already loaded in a prior run, you get duplicates. An upsert (insert-or-update on a unique key) is the correct primitive — it is inherently idempotent. If the same panelist record arrives twice, the second arrival overwrites the first with identical data; no harm done. The unique key must be the stable cross-system identifier — the thing the field mapping produced.

### Schema validation: the contract at the door

Before any transform or load happens, every incoming record must pass through a schema validator. Think of it as a bouncer at the door of your panel database. The bouncer has a list of exactly what a valid panelist record looks like: which fields are required, what types they must be, what value ranges are acceptable. Any record that fails the check does not enter the main room. It goes into a quarantine table — a dead-letter holding area for bad records — with the original payload, the validation error, and the timestamp. The sync job continues with the records that passed.

This matters especially for PII. If your schema says `date_of_birth` is a required ISO-8601 date string and the vendor sends `dob` as a Unix timestamp integer, you do not want that landing silently in a `date_of_birth` column as a number somewhere between 1970 and now. You want that record flagged immediately, because a wrong birthdate on a panelist who is supposed to be a verified minor is a COPPA-adjacent risk, not just a data quality annoyance.

AI-generated glue code is a classic point of schema contract failure. The code was generated against the vendor's API schema at a point in time. The vendor then added a new required field, deprecated an old one, or changed a field's type. The glue code does not know. The sync runs. Records that fail the old assumptions either crash the job entirely — which at least makes noise — or, worse, get coerced silently into the wrong type and written to the database as plausible-looking garbage. Schema validation on ingest is the circuit breaker that catches this before the load.

### The half-dead job

A sync job that processes 4,000 of 10,000 records and then crashes is not merely a retry problem — it is a resume problem. If you restart the job naively from the beginning, you re-process records 1 through 4,000. If your load is idempotent (upsert on stable key), that is safe but wasteful. If your load is not idempotent, those 4,000 records get written twice. If any of those records represent payment triggers or survey invitations, you have just sent 4,000 panelists a duplicate payment or a duplicate email.

The solution is checkpointing: persisting the progress of the job to durable storage as it runs, so a resume can pick up from the last committed checkpoint rather than the beginning. A checkpoint is simply a record of how far the job got — typically the last successfully loaded batch number, or the ID of the last successfully processed record. When the job restarts, it reads the checkpoint and skips everything before it. The checkpoint must be written atomically with the batch it marks — otherwise a crash between "loaded batch N" and "wrote checkpoint N" means you resume at batch N-1, reprocessing batch N (safe if idempotent), or you crash after "wrote checkpoint N" but before confirming the load, which means you skip batch N entirely. Checkpointing and idempotency are not alternatives — they work together. Idempotency makes it safe to reprocess; checkpointing makes it efficient.

### The field mapping as load-bearing infrastructure

The field mapping table is the most underrated artifact in a sync pipeline. It is the source of truth for which vendor concept corresponds to which internal concept. It is also the most likely thing to be implicit — buried in code, assumed in a comment, or lost when the AI-generated script was regenerated.

A field mapping table should be an explicit, human-readable document (or database table) that lists, at minimum: the source system name, the source field name, the destination system name, the destination field name, the transformation rule, and who approved the mapping. For Interpret, this means that if the incentives platform calls the panel member `ext_participant_id` and your Supabase panel table calls them `panelist_uuid`, that fact is written down somewhere that is not inside the Python function that does the mapping. When the vendor's API changes next year and `ext_participant_id` becomes `external_pid`, someone can look at the mapping table, see the relationship, and update the code intentionally rather than discovering the silent corruption six weeks later when 3,000 panelists vanish from eligible-to-pay queries because their join key stopped matching.

---

## The workflow (copy this)

```mermaid
flowchart TD
    A["Extract from source\n(API / export / snapshot)"] --> B{"Validate schema\non ingest"}
    B -- "Passes contract" --> C["Map fields\nparticipant_id → panelist_uuid\n+ type conversions"]
    B -- "Fails contract" --> Q["Quarantine table\n(payload + error + timestamp)"]
    C --> D["Idempotent upsert\n(on stable key)"]
    D --> E["Write checkpoint\n(batch N committed)"]
    E --> F{"More batches?"}
    F -- "Yes" --> A
    F -- "No" --> G["Reconcile\nsource count vs destination count"]
    G -- "Match" --> H["Tag lineage\n(source / job_id / run_timestamp)"]
    G -- "Mismatch" --> AL["Alert:\ncount drift detected"]
    Q --> AL2["Alert:\nN records quarantined"]
    H --> DONE["Sync complete"]
```

*The ETL pipeline from extract to reconcile: validate before transform, quarantine failures without stopping the run, checkpoint after each batch, and verify count parity at the end before tagging lineage.*

**Step 0 — Define the contract before you run anything.** Write the schema (required fields, types, allowed nulls) and the field mapping table. Get them approved and stored somewhere durable — not in a code comment.

**Step 1 — Extract with completeness verification.** Fetch the source data for your window. Before moving on, confirm the record count from the source API or file matches what you received. If pagination cut off or a timeout truncated the result, fail loud here rather than silently loading an incomplete set.

**Step 2 — Validate on ingest, quarantine failures.** Run every record through your schema validator. Pass-through records move to transform. Failed records go to the quarantine table with the reason. Emit an alert if the quarantine count exceeds a threshold (e.g., more than 1% of the batch fails validation — that suggests a schema change at the source, not a handful of bad records).

**Step 3 — Map fields explicitly.** Apply the field mapping table. Every source field gets its destination field. Type conversions are explicit. Missing optional fields get their defined defaults. Missing required fields that survived validation are a bug in your validator — surface that.

**Step 4 — Upsert in batches, checkpoint after each.** Load records in fixed-size batches (e.g., 500 at a time). Each batch is an upsert on the stable key. After each batch commits successfully, write the checkpoint to a durable store. If the job crashes mid-run, restart reads the checkpoint and begins at the next uncommitted batch.

**Step 5 — Reconcile at the end.** After all batches complete, compare: records extracted from source minus records quarantined should equal records upserted in destination (for new records) or updated (for existing ones). A count mismatch means something was lost between validation and load. Alert on any mismatch.

**Step 6 — Tag lineage.** On every loaded record, write (or update) the lineage fields: `source_system`, `sync_job_id`, `last_synced_at`. This is the breadcrumb that lets you answer "where did this panelist record come from and when was it last touched?" — which Rung 8 on reconciliation depends on.

---

## Produce the artifact

Your ingest contract has three parts. Write them all.

**Part 1 — Validation schema.** List every field in the incoming payload. For each field: is it required or optional? What type? What constraints (e.g., `date_of_birth` must be a valid ISO-8601 date, `email` must match a basic email pattern, `age` must be an integer between 0 and 120)? What happens on failure — reject and quarantine, or coerce with a warning? This can be a JSON Schema document, a Zod schema, a Pydantic model, or even a well-structured table in a doc. The format matters less than the fact that it is explicit and version-controlled.

**Part 2 — Field mapping table.** A table with columns: Source System | Source Field | Destination System | Destination Field | Transformation | Nullable? | Notes. Include every field that crosses the wire, even passthrough ones. Flag the identity field (the cross-system join key) explicitly. If any field is not mapped — present in the source but deliberately not loaded — say so and say why. "We don't load `vendor_internal_score` because we don't have a validated semantic equivalent" is a documented decision; silently dropping it is a silent data loss.

**Part 3 — Resume strategy.** A short written description (or code comment block) of: where checkpoints are stored, what a checkpoint contains, how the job reads the checkpoint on startup, and what happens to in-flight records if the job crashes mid-batch (are they safe to re-run because of idempotency, or is there a partial-batch rollback step?). One paragraph is enough, but it must exist.

---

## Pitfalls

**The mapping lives only in code.** AI-generated sync scripts encode the field mapping as implicit variable assignments. When the script is regenerated or the vendor changes a field name, the mapping is silently wrong. The fix: extract the mapping to a data structure (a config file, a database table, a documented constant) that survives code regeneration.

**Treating quarantine as a black hole.** Records land in the quarantine table and no one looks. The quarantine only helps if it generates an alert with the count and at least one example error. Otherwise it is just a place where data goes to die quietly — exactly the failure mode you were trying to prevent.

**Using record position instead of stable ID as checkpoint.** "I processed rows 1–4000" is fragile if the source can reorder or re-paginate results. The checkpoint should be the last stable ID you successfully loaded, not an offset, because offsets change when the source data changes.

**Idempotency on the wrong key.** If your upsert key is an auto-incrementing database ID rather than the cross-system identifier, every re-run creates duplicate rows. The upsert key must be the stable, meaningful join key — the thing you derive from the field mapping, not the thing your database auto-assigned.

**Skipping reconciliation because "the job finished without errors."** A job can finish without errors and still have loaded fewer records than were in the source, if the quarantine silently ate a large fraction. Reconciliation is not optional; it is the proof that the source count and destination count agree.

**Running the sync and the downstream consumer simultaneously.** If a report or a payment job reads from the panel table while a sync is half-done, it sees a mix of old and new records. For large syncs, consider loading into a staging table and doing an atomic swap — or at minimum, load new records without deleting old ones until reconciliation passes.

---

## Terms used

**ETL (Extract, Transform, Load):** The three-phase pattern for moving data between systems in bulk — pull from source, reshape to fit destination schema, write to destination.

**Schema validation:** Checking that an incoming data record conforms to an expected structure (required fields present, correct types, valid value ranges) before allowing it into the system.

**Quarantine table:** A holding area for records that failed validation. Stores the original payload and the reason for rejection. Enables human review and replay without blocking the main sync.

**Field mapping:** An explicit table or document recording which source field corresponds to which destination field, including type conversions and transformation rules.

**Upsert:** A write operation that inserts a record if it does not exist or updates it if it does, based on a unique key. Inherently idempotent for sync workloads.

**Checkpoint:** A durable record of how far a batch job has progressed. Enables resume from the last committed batch rather than restarting from the beginning.

**Resumability:** The property of a sync job that allows it to restart mid-run without reprocessing everything from the beginning or skipping records that were not yet loaded.

**Reconciliation:** Comparing the source record count against the destination record count after a sync to verify that no records were lost in transit. See Rung 8 for depth.

**Lineage tag:** Metadata written to each loaded record recording where it came from (source system), which job loaded it (job_id), and when it was last touched (timestamp).

**Idempotent upsert:** An upsert whose result is the same regardless of how many times it is applied — the correct primitive for bulk sync loads.

**Half-dead job:** A sync job that processes part of the dataset and then crashes, leaving the destination in a partially-updated state.

**Staging table:** A temporary destination table used to land records during load before an atomic swap into the production table, avoiding reads against a half-loaded dataset.

---

## Going deeper

The checkpoint-and-resume pattern is essentially the batch analogue of the at-least-once delivery guarantee from Rung 4 (Idempotency) — the same logic that protects webhook redelivery protects bulk sync restart. If you wired those lessons together, you already have the mental model; this rung applies it at scale.

The field mapping problem is closely related to what the data engineering world calls a **semantic layer** — a single authoritative definition of what each field means that sits above the individual systems. For Interpret, that would be a canonical panelist schema that every integration must translate to and from. It is ambitious infrastructure, but even a simple shared glossary doc that the ops team owns is better than implicit mappings scattered across AI-generated scripts.

The quarantine-and-alert pattern connects directly to Rung 6 (Dead-Letter Queues): a quarantine table is the ETL equivalent of a DLQ. The same operational question applies — who reviews it, how quickly, and what is the replay path? If quarantined records can be corrected (e.g., a date format issue) and replayed, that replay must also go through validation and the same idempotent load path.

Rung 8 (Lineage & Reconciliation) extends this lesson: once you tag every record with its lineage, you can answer "which panelists were last updated by the broken sync job from two weeks ago?" and target a re-sync at exactly that population rather than reprocessing all 10,000. That is the operational payoff for the lineage investment you make here.

For the PanelOps lens: a bulk sync that touches participant-facing data — incentive eligibility flags, contact preferences, age-verification status — is exactly the kind of operation that should pass through a human-approval gate before the load phase commits. Not because every sync needs a human to click approve, but because a sync that will update more than N panelists' eligibility status, or that involves any field tagged as PII-sensitive, should require an explicit acknowledgment that the mapping was reviewed and the run is intentional. The audit log that PanelOps writes for that approval is also the audit log that proves, in a compliance review, that the data movement was authorized.
