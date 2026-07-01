# Quarantine, DPO Disposition, and a Migration Culture That Can't Blow Up

> Route toxic data to an isolated quarantine for human/DPO disposition instead of auto-migrating or auto-deleting it, and make the safe migration path the default with a human-approval gate on every destructive step.

**Tier:** Master · **Lesson handle:** A completed `quarantine_disposition_log` table with at least three sample records (one marked `migrate`, one `retain_under_hold`, one `delete_approved`) — each row containing the record identifier, quarantine reason, DPO reviewer name, decision timestamp, and a cryptographic hash of the row at decision time.

---

## Intuition

Imagine you are cleaning out a deceased relative's estate. Most of the furniture goes to charity, some goes to family, some goes to the dump. But then you open a filing cabinet and find a folder labeled "legal correspondence." You do not throw it away. You do not donate it. You put it in a locked box and call the estate attorney before touching another page. Why? Because you cannot evaluate that document's legal weight in the moment, and the cost of being wrong is catastrophic and irreversible. Destroying potential evidence in an active lawsuit, or discarding records subject to a regulatory hold, is the kind of mistake that ends careers and generates penalties with commas in them.

Data migration is the same situation at scale, and Interpret's panel is the filing cabinet. The Good Entertainment Group holds consented biometric video captures, guardian-authorized records for minors, payment incentive histories, identity crosswalk tables for participants who enrolled under five different email addresses over fifteen years, and AI-generated glue code that moved data between tools in ways nobody fully documented. When you migrate that estate, you will find records that do not fit cleanly into the new schema. Some of them are pre-compliance artifacts from before COPPA hardening. Some are orphaned biometric clips whose consent record cannot be located. Some are identity collisions where two humans appear to share one row. Every one of those records is potentially toxic — and "toxic" means the cost of a wrong automated decision exceeds any efficiency gain you could possibly achieve by not pausing.

The discipline at rung ten is simple to state and genuinely hard to hold: **never auto-migrate and never auto-delete toxic data.** Route it to quarantine, require a named human to make a disposition decision, log that decision with a cryptographic receipt, and then — only then — execute the action. The safe migration path must be the default. The human-approval gate must be mandatory. The audit trail must be permanent.

---

## What's actually happening

Every migration script you write is a state machine that moves records from one shape to another. The overwhelming majority of records move cleanly: they match your mapping rules, their consent lineage is intact, their identity is unambiguous, and they load into the new schema without complaint. Your pipeline handles those automatically. But a non-trivial minority of records — in any real-world panel that has been running for fifteen-plus years across multiple SaaS tool generations — will fail one or more of your validation gates. What do you do with them?

The two tempting wrong answers are: (a) skip them silently, logging an error and moving on, or (b) auto-delete them on the grounds that bad data is worse than no data. Both answers are catastrophically wrong in a regulated-data context. Silent skips mean the record never arrives in the new system but also never gets reviewed — it vanishes into a log file that nobody reads, and the participant's data just ceases to exist without any accountable decision. Auto-delete is the one-way door applied to data: once it is gone, there is no undo, and if that record was subject to a litigation hold, a COPPA audit, or a GDPR data-subject request, you have just destroyed potentially required evidence under circumstances that look very bad to a regulator.

The correct answer is quarantine. A quarantine is an access-controlled holding area — a separate table or schema, with read permission limited to your DPO (Data Protection Officer) and the migration team lead, and with write permission locked down to the migration pipeline's service account for inserts only. Records arrive there with a structured reason code: `CONSENT_MISSING`, `BIOMETRIC_ORPHAN`, `IDENTITY_COLLISION`, `PRE_COMPLIANCE_ERA`, `SCHEMA_MAPPING_FAILURE`, `LITIGATION_HOLD_SUSPECTED`, or similar. They do not leave quarantine automatically. Ever.

Leaving quarantine requires a disposition — a formal, named, timestamped, logged decision made by an accountable human. The three canonical dispositions are: **migrate** (the record is safe to move to the new system after manual review), **retain-under-hold** (the record cannot be migrated or deleted because it is subject to a legal, regulatory, or audit hold — it stays in quarantine indefinitely with the hold reason recorded), and **delete-approved** (the record has been evaluated, found to have no legal hold, no evidentiary value, no GDPR retention requirement, and the DPO has explicitly signed off on deletion). Each of these dispositions is an entry in your `quarantine_disposition_log`, which is append-only and never modified after write.

The reason you require a named DPO or team-lead signature rather than just a checkbox in a UI is accountability. "The script decided it was safe" is not a defensible position in a COPPA audit. "Our DPO, [name], reviewed record [ID] on [date] and authorized deletion under [legal basis]" is. The log entry is a legal artifact, not just an operational note. You hash the row at decision time — record ID plus disposition plus reviewer plus timestamp, run through SHA-256 — so that if someone later claims the log was altered, you can prove it was not.

The human-approval gate for quarantine dispositions is the same philosophy as the PanelOps decline-before-execute gate for participant-facing actions. You have built, throughout this guide, a migration culture where the default is to pause and verify rather than to proceed and hope. The quarantine workflow is that culture applied to the most dangerous class of data your pipeline encounters.

Beyond quarantine, the migration culture that cannot blow up requires three additional properties baked into every migration you ever run at Interpret. First, the expand/contract pattern is the only sanctioned shape change — nobody gets to `ALTER TABLE` in production without going through the full parallel-column cycle (L03). Second, every destructive step — contract/drop, quarantine deletion, identity record archival — passes a human-approval gate that generates an immutable audit log entry before the statement executes. Third, reconciliation (L07) gates every cutover. You do not flip the application to the new schema until your row-count and field-level diff report shows clean agreement between source and destination for the non-quarantined population.

Together these three properties mean the migration is never a single edit you flip on. It is a sequence of individually reversible, individually approved, individually verified steps. The quarantine mechanism is the safety valve at the end of that sequence: it catches everything the automated pipeline cannot confidently handle and holds it until a human who is accountable under your data governance structure makes an explicit, logged, irrevocable decision.

---

## The workflow (copy this)

```
Phase 0 — Pre-migration triage
  For each source table, run a validation pass before the pipeline starts:
    - Consent linkage check: every record must have a resolvable consent_record_id
    - Identity resolution check: every record must resolve to exactly one canonical UUID (see L08)
    - Minor age-check: every record where dob indicates minor at enrollment must have a guardian_consent_id
    - Biometric/video inventory: every biometric_clip row must have a consent_scope that covers biometric collection
    - Era check: flag records created before your earliest documented consent-schema date as PRE_COMPLIANCE_ERA
  Output: two populations — CLEAN (pipeline handles automatically) and SUSPECT (routes to quarantine)

Phase 1 — Quarantine insert (automated, pipeline-driven)
  For each SUSPECT record:
    INSERT INTO quarantine (
      source_table, source_id, reason_code, reason_detail,
      raw_snapshot,            -- the full record as JSON at time of quarantine
      quarantine_ts,
      pipeline_run_id
    )
  Set row-level security: INSERT only for pipeline service account, SELECT only for dpo_role + migration_lead
  Emit a quarantine receipt to your alerting channel (Slack/email) with counts by reason_code

Phase 2 — DPO disposition review (human, async)
  DPO or authorized delegate opens the quarantine review UI (or a SQL workbench with appropriate access)
  For each quarantined record:
    Review raw_snapshot, reason_code, any linked consent or identity records
    Choose disposition: migrate | retain_under_hold | delete_approved
    Optionally attach a note (legal basis, hold reference number, etc.)
    Click "Confirm disposition" — this triggers:
      a. INSERT INTO quarantine_disposition_log (
           quarantine_id, disposition, reviewer_id, reviewer_name,
           disposition_ts, legal_basis_note,
           row_hash  -- SHA-256(quarantine_id || disposition || reviewer_id || disposition_ts)
         )
      b. UPDATE quarantine SET disposition_status = <chosen>, reviewed_ts = NOW()
      c. An immutable audit event emitted to your append-only audit log

Phase 3 — Execute disposition (automated, gated by log entry)
  A disposition executor job polls for quarantine rows where disposition_status IS NOT NULL AND executed_ts IS NULL
  For each:
    IF disposition = 'migrate':
      Run the standard pipeline mapping for this record
      Verify it loads cleanly into the new schema
      Mark executed_ts, execution_run_id
    IF disposition = 'retain_under_hold':
      No action. Record stays in quarantine. Schedule periodic re-review notification to DPO.
    IF disposition = 'delete_approved':
      DELETE FROM quarantine WHERE id = <id>
      INSERT INTO deletion_receipt (quarantine_id, deleted_ts, authorized_by, row_hash_at_deletion)
      -- Note: deletion_receipt is append-only and never purged

Phase 4 — Migration close-out
  Run reconciliation (L07) against the CLEAN population
  Confirm quarantine is fully dispositioned (no rows with disposition_status = NULL remain)
  Produce a migration completion report:
    - Total records processed
    - Clean migration count
    - Quarantine breakdown by reason_code and final disposition
    - Any records in retain_under_hold (these are open items requiring future DPO review)
  Obtain sign-off from DPO and migration lead before the contract/drop step
  Archive the migration plan, all pipeline run logs, the reconciliation report, and the disposition log

Phase 5 — Contract/drop (final destructive step, human-approval gated)
  Do not execute DROP COLUMN / DROP TABLE until:
    a. Reconciliation report is signed
    b. A named approver has entered a disposition in the approval gate (same pattern as quarantine)
    c. The approval is logged with a row hash
  Only then does the executor job emit the DDL statement
```

---

## Produce the artifact

Create a `quarantine_disposition_log` table in your migration sandbox (any Postgres-compatible environment). Populate it with three rows:

1. A record quarantined as `BIOMETRIC_ORPHAN`, dispositioned as `retain_under_hold` by the DPO, with a legal basis note referencing an active audit hold.
2. A record quarantined as `PRE_COMPLIANCE_ERA`, dispositioned as `migrate` after the DPO confirmed the participant's re-consent was captured in the new system.
3. A record quarantined as `CONSENT_MISSING`, dispositioned as `delete_approved` after the DPO confirmed no legal hold applies and the participant is not a minor.

For each row, compute the `row_hash` manually: concatenate the `quarantine_id`, `disposition`, `reviewer_id`, and `disposition_ts` as a pipe-delimited string and run it through `encode(digest(..., 'sha256'), 'hex')` in Postgres (or the equivalent in your environment). Verify that changing any field changes the hash. Keep a screenshot or exported CSV as your artifact.

---

## Pitfalls

**Treating quarantine as a temporary staging table you empty before go-live.** Quarantine is not a cleanup task to rush through before the cutover deadline. Records in `retain_under_hold` may live there for years — as long as the hold is active. Design the quarantine table and its access controls to be permanent infrastructure, not a temporary artifact you drop when the migration is "done."

**Auto-escalating stale quarantine records.** A common "helpfulness" mistake is building a job that automatically promotes records from quarantine to the migration queue after N days of no DPO action. This recreates the auto-migration problem you were trying to avoid. Stale records must generate alerts, not automatic promotions. The DPO's inbox should get louder, not bypassed.

**Soft-deleting disposition log entries.** Any mechanism that allows a `quarantine_disposition_log` row to be marked inactive, updated, or hidden undermines the entire audit purpose. The table must be append-only and ideally written to a log sink (e.g., Postgres with row-level triggers that RAISE EXCEPTION on UPDATE/DELETE) that makes modification structurally impossible, not just policy-prohibited.

**Running quarantine review under deadline pressure without the DPO.** When a migration is behind schedule, the temptation is for the engineering team to "just make a call" on borderline records rather than wait for the DPO. This is exactly when the process fails. The value of the human-approval gate is that it holds even under pressure. If the deadline is at risk because DPO review is slow, the right answer is to extend the deadline or to go-live with the CLEAN population only and leave quarantine records pending — not to bypass the gate.

**Not including a raw snapshot in the quarantine row.** If you quarantine a record by ID only, and the source system is later modified or decommissioned, you lose the ability to review the record. Always capture a full JSON snapshot of the record at quarantine time. Storage is cheap; reconstructing destroyed data is impossible.

**Conflating quarantine with error handling.** Quarantine is a governance mechanism for data whose legal and compliance status is ambiguous. It is not the place for records that failed because of a transient database connection error or a malformed JSON field in your pipeline. Those belong in a retry queue with standard engineering error handling. Mix them together and the DPO's review queue fills with noise, dispositions get rushed, and the important records get missed.

---

## Terms used

**Quarantine** — An access-controlled holding area where records with ambiguous legal, consent, or identity status are isolated pending explicit human disposition. Records do not leave quarantine automatically.

**Disposition** — A formal, named, timestamped decision by an authorized human (typically the DPO or migration lead) specifying what happens to a quarantined record: migrate, retain-under-hold, or delete-approved.

**DPO (Data Protection Officer)** — The individual accountable for an organization's data privacy compliance. Under GDPR, organizations meeting certain thresholds are required to designate one. In a COPPA-adjacent context like GEG, the DPO or equivalent role is the human whose name appears on sensitive data decisions.

**Litigation hold** — A legal directive to preserve records potentially relevant to current or anticipated litigation. Records under a litigation hold cannot be deleted regardless of data minimization or retention policies. Quarantine with `retain_under_hold` is the safe response to suspected holds.

**Row hash** — A cryptographic hash (typically SHA-256) computed over the fields of a log entry at write time. It allows later verification that the log entry was not modified. Not a substitute for database-level write protection, but a useful belt-and-suspenders integrity check.

**Reason code** — A structured, enumerated label attached to a quarantine record explaining why it could not be auto-migrated: e.g., `CONSENT_MISSING`, `BIOMETRIC_ORPHAN`, `IDENTITY_COLLISION`, `PRE_COMPLIANCE_ERA`.

**Expand/contract** — The only sanctioned pattern for schema changes in a live system: add the new column/table, backfill it, switch reads then writes, then drop the old shape only after reconciliation confirms correctness. Covered in depth in L03.

**Decline-before-execute** — The architectural philosophy (originating in PanelOps) that no participant-facing or destructive action executes until a human has explicitly approved it. Applied to data migration: no destructive DDL or quarantine deletion runs without an approval gate entry in the audit log.

**Append-only audit log** — A log table or log sink configured so that rows can be inserted but never updated or deleted. The structural guarantee, not just a policy, is what makes it trustworthy as a legal artifact.

**Migration completion report** — A signed document produced at the end of a migration summarizing total records processed, clean migration counts, quarantine breakdown by reason and disposition, and any open retain-under-hold items. Required before the contract/drop step is authorized.

---

## Going deeper

The quarantine pattern described here is an instance of the broader principle of **explicit over implicit** in regulated-data systems. The opposite of quarantine is silent failure: a record that does not migrate, is not flagged, and disappears into a log file. Silent failure is unacceptable not because the data is necessarily important but because you cannot know whether it is important without reviewing it. The quarantine forces that review to happen.

In practice, the volume of quarantined records in a mature panel migration is often small — a few percent of the total, sometimes less. The investment in building the quarantine infrastructure is not justified by the volume; it is justified by the asymmetry of consequences. One incorrectly auto-deleted record that was subject to a COPPA audit, a litigation hold, or a GDPR data-subject access request can trigger regulatory scrutiny that costs far more than the entire migration project. The quarantine is insurance.

For Interpret specifically, the highest-risk reason codes are likely `BIOMETRIC_ORPHAN` and anything touching the minor-participant population. Biometric data — video captures from rescreening tools, voice recordings, facial analysis outputs — sits at the intersection of CCPA, BIPA (Illinois Biometric Information Privacy Act), and any state-level biometric privacy law where the participant resided at capture time. Orphaned biometric records, where the consent record cannot be located, cannot be migrated (importing liability) and cannot be deleted without DPO sign-off (potential evidence). They must live in quarantine under `retain_under_hold` until counsel advises otherwise.

For records touching minors, recall L09: the consent owner (guardian) and the data subject (child) are separate entities. A quarantine reason code of `MINOR_GUARDIAN_MISMATCH` — where the guardian record exists but the child record does not resolve, or vice versa — is especially sensitive. Do not attempt to reconstruct the relationship algorithmically under migration time pressure. Quarantine it, flag it for DPO review, and let a human who understands the legal implications decide.

The cultural dimension of this lesson is as important as the technical one. Migration culture that cannot blow up is not a set of scripts — it is a shared norm that the team internalizes: the safe path is the default, the human gate is non-negotiable, and the audit trail is permanent. That culture is expressed in code (the quarantine table, the disposition log, the approval gate), but it is sustained by behavior — the migration lead who refuses to extend a script's permissions under deadline pressure, the engineer who pages the DPO instead of making a judgment call on a borderline record, the team that adds a new reason code to the enum when they encounter a data shape they have not seen before rather than shoehorning it into the nearest existing category.

When you sit across from the operations leader who owns Interpret's SaaS estate and PII obligations and she asks how you handle data that doesn't fit cleanly into your migration plan, the answer is not "we handle it case by case" and it is not "the script filters it out." The answer is: we route it to a controlled holding area, we require a named accountable human to make an explicit decision, we log that decision with a cryptographic receipt, and we never execute a destructive action without that log entry existing first. Your data does not become my mess. I change it safely, I prove it worked, and when something is too sensitive to automate, I stop and ask a human before I touch it.

That is the promise. The quarantine is how you keep it.
