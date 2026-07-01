# Data Migration Safety — Expand/Contract, Backfills & Reconciliation — Rubric

## How to use this

Rate yourself 1–10 on each dimension, honestly. These map directly to the guide's ten rungs: Dimension 1 = Rung 1, and so on. A score of 1–3 means you have awareness but not reliable practice. A score of 4–7 means you apply this correctly under normal conditions but may slip under pressure or in novel situations. A score of 8–10 means the behavior is instinctive, auditable, and you can teach it. Identify your two lowest scores — those are the rungs to study first.

---

## 1. Recognizing the migration-as-outage risk

**1–3 (low):** Treats schema changes as routine edits; runs ALTER on live tables in place and is surprised when reads/writes stall or a downstream integration breaks.

**8–10 (high):** Instinctively sizes which changes lock a live table, traces the cascade into dependent satellites, and names the silent downstream-break failure before touching anything.

Moving up looks like: building the habit of asking "what holds a lock, for how long, and who else reads this table?" before writing a single line of migration SQL.

---

## 2. Reversible-steps mindset

**1–3 (low):** Plans migrations as one big edit flipped on at once, with rollback as an afterthought.

**8–10 (high):** Decomposes any change into individually reversible steps with safe stopping points, and can show that no step's back-out destroys data.

Moving up looks like: sketching the rollback path for each step on paper before executing any step forward.

---

## 3. Expand/contract execution

**1–3 (low):** Knows the phrase "parallel change" but skips phases — drops the old column before confirming nothing reads it, or never dual-writes.

**8–10 (high):** Runs all five phases in order with a deliberate dual-read/dual-write overlap, keeps schema compatible at every step, and treats contract as the one-way door it is.

Moving up looks like: treating the contract phase as requiring a separate deliberate decision — a named checkpoint, not a cleanup task bundled into the same deploy.

---

## 4. Decoupling schema from deploy

**1–3 (low):** Bundles the migration into the same deploy as the code that uses it and gets stuck when one half fails or rolls back.

**8–10 (high):** Sequences additive schema before code and destructive schema after, keeps code compatible with both schemas during overlap, and avoids long transactions across deploys.

Moving up looks like: maintaining a written rule — "schema that adds goes first, schema that removes goes last, code lives in the middle" — and enforcing it as a deploy gate.

---

## 5. Backfill safety

**1–3 (low):** Writes a single bulk UPDATE, or a loop with no throttle, no idempotency, and no way to resume after a crash.

**8–10 (high):** Backfills in cursor-keyed, throttled batches that are idempotent and resumable, with a kill switch and progress logging, and never double-writes a ledger on retry.

Moving up looks like: adding a `backfill_cursor` table or a `WHERE migrated_at IS NULL` guard before running any bulk write, so a crash mid-run is a pause, not a corruption.

---

## 6. Replayable pipeline design

**1–3 (low):** Runs a one-pass big-bang ETL; a mid-run failure means re-pulling live sources and a half-migrated mess.

**8–10 (high):** Builds a checkpointed stage→map→encrypt→load→reconcile pipeline, encrypts PII before load, re-runs any stage from durable artifacts, and keeps legacy authoritative until proven.

Moving up looks like: designing each stage so its output is a durable artifact (a file, a staging table, a log) that the next stage reads — never reading directly from a live source mid-pipeline.

---

## 7. Reconciliation discipline

**1–3 (low):** Declares success because the job "ran without errors"; no count or value comparison between source and destination.

**8–10 (high):** Gates every cutover on balanced row counts, diffed ledgers, and sampled spot-checks, halts on any unexplained discrepancy, and produces an auditable report a non-technical owner can read.

Moving up looks like: writing the reconciliation query before the migration runs, so "success" is defined by a passing assertion, not by absence of an exception.

---

## 8. Identity resolution and lineage

**1–3 (low):** Migrates each source's IDs as-is, leaving one human as five disconnected records, or merges aggressively with no audit trail.

**8–10 (high):** Mints one canonical UUID per human, routes ambiguous matches to human review, and records every {source, id} → uuid mapping in an append-only crosswalk that preserves provenance.

Moving up looks like: building the crosswalk table before touching participant records, and treating any row that cannot be cleanly resolved as a human-review queue item rather than a merge decision made in code.

---

## 9. Modeling minors and consent

**1–3 (low):** Collapses guardian and child into one record for simplicity, destroying the ability to prove who consented for whom.

**8–10 (high):** Models data subject and consent owner as separate identities joined by an explicit, scoped, revocable consent relationship, and quarantines any minor record lacking a valid consent owner.

Moving up looks like: asking "can I revoke this consent independently without touching the child's data record?" — if the answer is no, the model is wrong.

---

## 10. Toxic-data disposition

**1–3 (low):** Auto-migrates everything (importing liability) or auto-deletes anything that looks stale (an irreversible one-way door).

**8–10 (high):** Routes pre-compliance, orphaned-biometric, and check-failing data to an access-controlled quarantine for logged human/DPO disposition, never auto-deleting sensitive data.

Moving up looks like: adding a quarantine path as a first-class output of every migration pipeline — not an edge case, but a named destination alongside "migrated" and "rejected."

---

## 11. Engineering the default-safe migration culture

**1–3 (low):** Safety depends on whoever runs the migration being careful that day; controls are optional and skipped under deadline pressure.

**8–10 (high):** Wires the safe path in as the default — sanctioned expand/contract templates, templated batched backfills, reconciliation-gated cutovers, quarantine-by-policy, and a human-approval gate with full audit log on every destructive step.

Moving up looks like: making the unsafe path require deliberate override — a flag, a second approval, a documented exception — so "I was in a hurry" is never a sufficient explanation for skipping a control.

---

## 12. Translating safety to the non-technical owner

**1–3 (low):** Explains migrations only in engineering jargon; cannot tell the operations owner why her panel's data is safe.

**8–10 (high):** Can say plainly "every panelist is accounted for, nothing was deleted on a guess, and I can prove it" and back each claim with a concrete artifact (reconciliation report, crosswalk, audit log).

Moving up looks like: practicing a two-sentence plain-English summary of each completed migration step that would satisfy a non-technical owner who cares about data integrity and compliance — not uptime.
