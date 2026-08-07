# Completing the List — The Full Principle Set

> Three principles were the seed. This is the rest of the list — each one stated as a commitment, and each commitment paired with the artifact that proves you kept it.

**Tier:** Intermediate
**Lesson handle:** write the team custody charter

## TL;DR

"Don't destroy the source," "make it reversible," and "manage blast radius" ([L02](./L02-never-destroy-the-source.md), [L03](./L03-every-operation-is-reversible.md), [L04](./L04-manage-blast-radius.md)) are necessary and not sufficient. Nine more commitments complete the set: least data, provenance, minimisation outside production, no silent mutation, attributable action, defined retention, lawful purpose, encryption including temporary copies, and third-party custody still being your custody — plus a tenth, right to be forgotten, that has to survive every copy you made along the way. Every one of them gets a checkable artifact. A principle nobody can check is decoration, not discipline. Then two legal corrections that engineers routinely get wrong in exactly the same direction: pseudonymised data is still personal data under GDPR, and HIPAA de-identification reduces risk, it does not eliminate it.

## Intuition

Ben's staff-level source said "list goes on" and stopped there, on purpose — it's an invitation, not a shortcut. The three seed principles are about the *mechanics* of one operation: don't burn the bridge, be able to undo, keep the damage small if you're wrong. But custody isn't one operation. It's the whole standing posture of a person who has credentials to someone else's data, across every operation, every day, whether or not anyone is watching. That posture has to answer questions the seed principles don't touch: How little did you take? Can you say where each row came from? Did you mask it before it left production? Is every change traceable to a name and a script, or did someone type an UPDATE into a GUI at 4pm on a Friday? Who read this file last month? When does it get deleted, and does "deleted" actually mean deleted everywhere? Was it under TLS the whole trip, including the fifteen minutes it sat in a dump file? If a vendor touched it, whose fault is it if they mishandle it? And if someone asks to be forgotten, does "forgotten" survive the three places you copied their row into?

None of these are new ideas to Ben — he's touched PHI, he knows what SELECT * feels like when it shouldn't. What's new is naming each one as a *commitment with a check*, the same discipline the seed three already have. That's the whole contribution of this lesson: finish the list, and make every entry answerable, not just aspirational.

## What's actually happening

Underneath all ten commitments is one repeated move: **turn a good intention into an artifact a second person can inspect without asking you.** "I was careful" is not verifiable. "The ticket lists these seven columns, and the query that ran matches them" is. This is the same move as L02's "verified" and L04's "count before you delete" — this lesson is where it gets applied across the rest of custody instead of just the copy-move-blast-radius trio.

It also matters that these are *commitments*, not *rules imposed on you*. A rule is something compliance hands you; a commitment is something you hold because you understand what's on the other end of the row. The distinction isn't cosmetic — it's why L01 framed access as a liability you accept rather than a reward you're given. Everything below is what accepting that liability actually looks like in the weeds.

```mermaid
flowchart TD
    A[Custody commitment] --> B[Checkable artifact]
    B --> C[Named checker]
    C --> D{Can a second person\nverify without asking you?}
    D -- No --> E[Not a real control —\nit's a good intention]
    D -- Yes --> F[Custody held]
```
*Every commitment below routes through the same test: artifact, checker, independently verifiable.*

## The principle, stated precisely

Ten commitments, each stated as the sentence you'd actually say out loud, then what it rules out.

**1. Least data.** *You take only the columns and rows the task requires, named explicitly before you run anything.* Rules out: `SELECT *` against any table holding PHI, account numbers, or SSNs; "I'll just grab the whole table, it's easier to filter later"; unscoped exports "just in case we need the rest."

**2. Provenance.** *Every migrated row can answer where it came from, and every migration run can answer who ran it and when.* Rules out: rows with no lineage back to source; a script that ran successfully with nobody able to say, six months later, who ran it or which version of the script.

**3. Minimisation and masking outside production.** *Personal data does not leave the production boundary unmasked, and volume is cut to what the lower environment needs.* Rules out: "we'll mask it eventually," a staging refresh that copies the whole production database because subsetting takes longer, unmasked PHI in a load-test dataset because "it's not customer-facing."

**4. No silent mutation.** *Every change to data of consequence exists as a reviewed migration file or an audited script with a recorded row count — never a hand-typed statement in a GUI.* Rules out: "I just fixed it directly in the DB," an UPDATE with no diff anyone reviewed, a fix that exists only in someone's memory of having run it.

**5. Attributable action.** *Every read and write against sensitive data traces to an individual, not a shared account, and the trace is queryable.* Rules out: a shared `app_readonly` login used by four engineers, "the service account did it" as an answer to "who accessed this," any credential nobody can attribute to a person.

**6. Defined retention and deletion.** *Every data class has a written retention period, and deletion is a job whose output proves what it deleted — including backups, exports, logs, and analytics copies.* Rules out: "we keep everything forever because storage is cheap," a deletion request satisfied in the primary table while three downstream copies still hold the row.

**7. Lawful basis and purpose limitation.** *Data collected for one purpose is not repurposed without a fresh justification.* Rules out: treatment data quietly feeding a marketing analytics pipeline because the columns happened to be sitting right there.

**8. Encryption in transit and at rest, including temporary copies.** *Nothing sensitive moves or rests unencrypted, and every temporary artifact has an owner and a deletion date the moment it's created.* Rules out: TLS on the API but a plaintext dump file sitting on `~/Downloads` with no owner and no expiry.

**9. Third-party custody is still your custody.** *Handing data to a vendor, contractor, or SaaS tool does not transfer your accountability for it.* Rules out: "the vendor lost it, not us" as a complete answer; onboarding a data processor with no contractual or technical check on how they hold what you gave them.

**10. Right to be forgotten survives every copy.** *A deletion or erasure request is not honoured until it reaches every denormalised copy, cache, and search index the row was ever written into.* Rules out: deleting from the system of record while a search index, a read replica, or an analytics warehouse still serves the row.

## The workflow (copy this)

Run this as a pass over any system before you'd call its custody "held," not just once at onboarding:

1. **List the data classes it touches** (PHI, PANs, PII, financials) and confirm each has a written retention period — commitment 6.
2. **Pull the last migration or bulk-load script** and confirm it carries explicit columns, not `*` — commitment 1 — and that migrated rows carry `source_system` / `source_id` / `load_run_id` — commitment 2.
3. **Check the lower environments** (staging, QA, analytics) for that data class with a targeted scan — commitment 3.
4. **Grep recent change history** for direct GUI edits vs. reviewed migration files — commitment 4.
5. **Run the "who read this" query** against the audit log for a specific record — commitment 5.
6. **Find one temporary artifact** (a dump, an export, a CSV) currently sitting somewhere and check it has an owner and a deletion date — commitment 8.
7. **Pick one vendor** with access to this data class and confirm there's a documented control on their handling of it — commitment 9.
8. **Trace one deletion** all the way to every denormalised copy — commitment 10.

If any step has no answer, that's not a hypothetical gap — it's the item to fix before the next migration touches that data class.

## How you prove you held it

Each commitment above maps to a specific, runnable check.

**Least data** — the ticket or PR names the columns; compare against the query:

```sql
-- The query that ran should match the ticket's stated column list exactly.
-- If the ticket says "name, dob, plan_id" and the query says SELECT *,
-- that's a finding, not a nitpick.
SELECT patient_name, date_of_birth, plan_id
FROM patients
WHERE migration_batch = 'batch_2026_08_05';
```

**Provenance** — every migrated row and every run is traceable:

```sql
-- Every migrated row carries its lineage.
ALTER TABLE patients_target
  ADD COLUMN source_system TEXT NOT NULL,
  ADD COLUMN source_id TEXT NOT NULL,
  ADD COLUMN load_run_id UUID NOT NULL;

-- The run log answers who/when/what-version independent of the data itself.
-- run_id | operator | started_at | script_version | rows_affected
-- a1b2.. | jsmith    | 2026-08-05 | v1.4.2         | 18422
```

**Minimisation and masking outside production** — a clean scan of non-prod for sensitive patterns:

```sql
-- Run against the staging copy. Any hits here are a violation, not a warning.
SELECT COUNT(*) FROM patients_staging
WHERE date_of_birth IS NOT NULL
  AND ssn !~ '^XXX-XX-';  -- masked SSNs carry a known placeholder prefix
```

**No silent mutation** — the change exists in version control with a recorded count:

```sql
-- Every production UPDATE of consequence is preceded by a count,
-- runs inside a transaction, and the count is recorded before COMMIT.
BEGIN;
SELECT COUNT(*) FROM claims WHERE status = 'pending_review'; -- record this number
UPDATE claims SET status = 'reviewed' WHERE status = 'pending_review' AND reviewed_by IS NOT NULL;
-- compare affected rows to the count above before COMMIT
COMMIT;
```

**Attributable action** — the query every custody review should be able to answer on demand:

```sql
SELECT accessed_by, accessed_at, action, record_id
FROM access_log
WHERE record_id = 'patient_48213'
  AND accessed_at >= now() - interval '30 days'
ORDER BY accessed_at DESC;
```

If this query can't be written because there's no per-user access log — that's the finding.

**Defined retention and deletion** — the deletion job's own output is the proof:

```sql
-- The deletion job logs what it deleted, not just that it ran.
-- deletion_run_id | table_name       | rows_deleted | ran_at
-- d001            | patients         | 1            | 2026-08-05
-- d001            | patients_backup  | 1            | 2026-08-05
-- d001            | analytics_export | 1            | 2026-08-05
-- d001            | audit_log_export | 1            | 2026-08-05
```

A retention job that only reports "success: true" hasn't proven anything — see the same trap called out in [L02](./L02-never-destroy-the-source.md)'s treatment of "the job said success."

**Lawful basis and purpose limitation** — the checkable form is a review question, not a query: *"What was this data collected for, and does the current use match that purpose? If not, is there a fresh, documented basis for the new use?"*

**Encryption including temporary copies** — the checkable artifact is a registry entry, not a feeling:

```
dump_file: /staging/exports/patients_2026_08_05.sql.gz
owner: jsmith
created: 2026-08-05T14:02:00Z
deletion_due: 2026-08-12T00:00:00Z
encrypted_at_rest: yes (disk-level)
```

A temp file with no line in a registry like this is, by definition, nobody's responsibility — which means it's everybody's risk.

**Third-party custody** — a documented control, not a shrug: does the contract or integration specify data handling terms, and can you point to the clause?

**Right to be forgotten surviving copies** — a traced deletion, checked against every known copy:

```sql
-- After a deletion request, confirm zero rows across every copy, not just the primary.
SELECT 'primary' AS location, COUNT(*) FROM patients WHERE patient_id = 'p_48213'
UNION ALL
SELECT 'search_index_shadow', COUNT(*) FROM search_index_patients WHERE patient_id = 'p_48213'
UNION ALL
SELECT 'analytics_warehouse', COUNT(*) FROM analytics.patients_denorm WHERE patient_id = 'p_48213';
```

## Produce the artifact

Write your team's custody charter — one page, ten sections, one per commitment above. For each section: the commitment in one sentence, the artifact that proves it, and the named role (not person) who checks it before credentials are handed out for that data class. This is the document a new hire reads before they get their first production login, and the document a reviewer points to when a migration PR skips a step. Keep it to one page — a charter nobody reads because it's twelve pages is worse than no charter.

## Pitfalls

- **Treating masking as a substitute for subsetting.** Masking a full production-sized copy for staging still leaves you moving an unnecessarily large volume of data through more systems than needed. Subset first, then mask what's left.
- **Confusing "reversible" (L03) with "pseudonymised."** A tokenised or pseudonymised field is deliberately reversible by design — that's a property of the field, not of your migration process. Don't let the vocabulary overlap convince you pseudonymisation satisfies your reversibility commitment from L03; it's a separate axis entirely.
- **Writing the retention schedule and never testing the deletion job against it.** A retention policy with no deletion job that actually runs is a document, not a control.
- **Assuming provenance columns are enough without a run log.** `source_system`/`source_id` tell you where a row came from. They don't tell you who moved it or when — that's the run log's job, and skipping it leaves half the lineage question unanswerable.
- **Trusting a vendor's SOC 2 badge as the entire commitment-9 check.** A certification is evidence, not a substitute for knowing what data you actually sent them and under what terms.

## Common misconception

> "We anonymised the data, so GDPR doesn't apply anymore."

Almost always what happened is pseudonymisation, not anonymisation — and the two are not interchangeable. Under GDPR Art. 4(5), pseudonymised data has had identifiers replaced with a token or key that *can* be reversed with additional information held somewhere. That reversibility means pseudonymised data **remains personal data**, fully in scope for GDPR, no matter how well-disguised it looks. Genuine anonymisation — irreversible, with no key anywhere that could re-link it — is the only thing that exits GDPR scope entirely. EU supervisory authorities have taken enforcement action specifically against organisations that labelled data "anonymised" when re-identification was still technically feasible. If there's a vault, a mapping table, or a key anywhere, call it pseudonymised and keep treating it as personal data. This is engineering guidance, not legal advice — get counsel to confirm the classification on anything that matters.

> "We ran de-identification, so the data is safe now."

De-identification reduces risk; it does not eliminate it. HIPAA recognises two pathways. **Safe Harbor** removes a defined list of 18 identifier categories from the dataset (say "18 categories" — don't enumerate them from memory; verify the current list against HHS guidance before quoting it), combined with no actual knowledge that what remains could re-identify someone. It's mechanical and lower-effort. **Expert Determination** has a qualified expert apply statistical methods and certify, in a documented and dated report, that re-identification risk is "very small" — this path can retain more granular data (partial dates, regional geography) but demands real expertise and governance. HHS OCR itself acknowledges neither pathway eliminates re-identification risk — both just bring it down to a "low and acceptable" level. Treat de-identified data with continuing care, not as data that has graduated out of custody obligations. This is engineering guidance, not legal advice.

## Check yourself

<details>
<summary>A migration script pulls `SELECT * FROM patients` into a staging table "to be safe, in case we need extra columns later." Which commitment does this violate, and what's the fix?</summary>

Least data (commitment 1). The fix is naming the exact columns the task needs in the ticket before the query is written, and writing the query to match. "In case we need it later" is not a data-minimisation justification — if a future task needs more columns, that's a new, explicitly justified pull.
</details>

<details>
<summary>A teammate says "I just ran a quick UPDATE directly against production to fix the bad rows, it was faster than writing a migration." What's missing, and why does it matter even though the fix worked?</summary>

Commitment 4, no silent mutation. What's missing is a reviewed migration file or an audited script with a recorded row count — the change exists only in the teammate's memory and the database's current state, with nobody else able to verify what changed, confirm the row count matched expectations, or reproduce it if it needs to run again elsewhere. "It worked" isn't the standard; "a second person can verify what happened" is.
</details>

<details>
<summary>Someone tells you "the data's pseudonymised, so we're fine to send it to the analytics team without a fresh privacy review." Is that correct?</summary>

No. Pseudonymised data is still personal data under GDPR Art. 4(5) because it remains reversible with the right key. Sending it to a new team for a new purpose (analytics vs. the original treatment purpose) also raises commitment 7, purpose limitation — a fresh justification is needed regardless of pseudonymisation status.
</details>

<details>
<summary>A deletion request comes in and the engineer deletes the row from the primary `patients` table, confirms zero rows, and closes the ticket. What's likely still missing?</summary>

Commitment 10 — the row may still exist in a search index, a read replica, an analytics warehouse, or a backup. "Deleted" isn't honoured until every denormalised copy is checked, which is why the checkable artifact is a query across every known copy, not just the system of record.
</details>

<details>
<summary>A vendor handling your PHI for an integration has a data breach. Your team's first instinct is "that's on them, we had a contract." Is that the correct posture?</summary>

No — commitment 9, third-party custody is still your custody. A contract may allocate liability, but it doesn't transfer your accountability to the people whose data it was, and it doesn't answer whether you had a technical or contractual control in place before handing the data over. The check is: did you know what you sent, to whom, and under what terms — before the breach, not after.
</details>

<details>
<summary>Why does a retention job that logs "deletion job completed successfully: true" fail to satisfy commitment 6, even if it actually did delete the right rows?</summary>

Because the artifact doesn't let a second person verify it. The commitment requires the job's output to show *what* it deleted — table by table, row by row, including backups, exports, logs, and analytics copies — the same "the job said success only means it didn't throw" trap named in L02. A boolean flag is not evidence; a row-level deletion log is.
</details>

## Terms used

Pseudonymisation, anonymisation, Safe Harbor, Expert Determination, provenance, purpose limitation, retention schedule, blast radius, data class — see [../dictionary.md](../dictionary.md) for definitions.

## Going deeper

- [L02 — Never Destroy the Source](./L02-never-destroy-the-source.md) — the verification discipline this lesson's artifacts borrow from.
- [L04 — Manage Blast Radius](./L04-manage-blast-radius.md) — the containment half of custody; this lesson is the completeness half.
- [L06 — Chain of Custody in Motion](./L06-chain-of-custody-in-motion.md) — what happens to provenance and encryption commitments once data is actively moving between systems.
- [L07 — Secret Custody](./L07-secret-custody.md) — the credential itself as a tenth kind of sensitive data.
- [L08 — Non-Production Data](./L08-non-production-data.md) — the full masking/tokenisation/subsetting technique set behind commitment 3.
- [../../data-privacy-pii-lifecycle/_index.md](../../data-privacy-pii-lifecycle/_index.md) — what PII is and its lifecycle (not re-taught here).
- [../../privacy-compliance-law/_index.md](../../privacy-compliance-law/_index.md) — the legal regimes behind GDPR and HIPAA in full.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) — how secrets are actually stored, referenced from commitment 8's temporary-copy discipline.
