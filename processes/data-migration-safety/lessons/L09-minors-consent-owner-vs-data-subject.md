# The Minors Modeling Problem: Consent Owner ≠ Data Subject

> Model the guardian (consent owner) and the child (data subject) as separate identities joined by an explicit consent relationship — collapsing them permanently destroys COPPA provenance.

**Tier:** Expert · **Lesson handle:** A written data model (tables or schema sketch) that separates `data_subject`, `consent_owner`, and `consent_relationship`, plus a one-paragraph quarantine rule for any child record that arrives without a verified consent owner.

---

## Intuition

Picture a hospital consent form. The patient is a seven-year-old. The signature at the bottom belongs to her mother. Those are two distinct humans. The hospital would never file the form under one name and throw the other away, because the *legal question* — "did the right adult authorize treatment for this specific child?" — requires both identities to be answerable independently. If the child later transfers care to another hospital, the records travel with her. The mother's signature stays attached. Nobody consolidates them into a single "Patient/Guardian" blob, because the moment you do that, you can no longer prove, in isolation, that the consenting adult was actually entitled to consent.

That is exactly the trap that trips engineering teams when they first model a research panel that includes minors. The instinct is efficiency: a participant is a participant, so let's put guardian information in a column on the participant row. It's simpler. It ships faster. And it is correct for adults, where the data subject and the consent owner are the same person. For a child, that collapse is a time bomb. COPPA — the Children's Online Privacy Protection Act — requires you to be able to demonstrate, on demand, that verifiable parental consent was obtained *before* collecting data from the child. "Before" is a temporal relationship. "Verifiable" means you can produce a record of who consented, when, through what mechanism, and for what scope. None of that survives if the consent owner's identity has been merged into the child's row and the original provenance records have been dropped.

---

## What's actually happening

Two distinct humans are entangled in every minor's participation in a research panel. The **data subject** is the child: the person whose behavior, opinions, video responses, and biometrics are being collected. The **consent owner** is the guardian: the adult who has legal authority to authorize that collection on the child's behalf. These two people have different legal standing, different personal data, and different rights. The child's data is what the research uses. The guardian's consent record is what makes using that data legal.

The tempting collapse looks like this in a schema: you add `guardian_name`, `guardian_email`, and `guardian_consented_at` as nullable columns directly on the `participants` table. For adult participants those columns are null. For minors they're populated. It works, right up until the moment it doesn't.

Here is what "doesn't work" looks like in practice. An auditor asks: "Show me every guardian who consented to video biometric collection before June 2024." You run a query. You get names and emails. But you cannot distinguish whether `guardian_email` was verified (did you actually confirm this person is the legal guardian?) or merely self-reported. You cannot tell if the guardian later withdrew consent for one scope — say, biometric data — but not for another. You cannot answer whether the same guardian consented for two siblings, because both child rows just repeat the same email string with no shared identity. And if your data was migrated at any point and the old source table was dropped, you cannot produce the original consent artifact at all. The proof chain is broken.

The correct model separates the three things that are actually three different things:

1. **`data_subject`** — the child, identified by their own UUID, with their own demographic attributes and participation history. No guardian data lives here.
2. **`consent_owner`** — the guardian, identified by their own UUID, with their own contact information, verification status, and identity-proofing record. No child data lives here.
3. **`consent_relationship`** — a join record that links one consent owner to one data subject, and carries the consent's metadata: scope (what data types were authorized), mechanism (email loop, signed form, SMS OTP), `granted_at`, `revoked_at` (nullable), and `verified_by` (the staff member or automated system that confirmed the guardian's identity).

This is not over-engineering. It is the minimum structure that makes a COPPA audit answerable. The consent relationship is lineage — the same concept as the crosswalk table in identity resolution (L08). Just as you never drop the crosswalk that maps old system IDs to canonical UUIDs, you never drop the consent relationship that maps guardians to children. It must survive every migration intact.

### Why the collapse feels safe until it isn't

The moment you merge guardian and child into one record and drop the source tables, several audit questions become permanently unanswerable:

- Did the guardian's identity get verified before the child's first survey response was recorded, or after?
- When a guardian withdraws consent, which child records are in scope? (If they consented for two children in the same household, you need to revoke for the right one, not both or neither.)
- Was the same guardian account used to consent for a child who aged out of the minor cohort? That guardian's consent record should have been transitioned, not deleted.
- If a guardian's email address later appears in a breach notification from a third-party vendor, which child subjects are potentially affected?

None of these questions is exotic. Every one of them can arrive from a regulator, a legal team, or a participant's family. And none of them can be answered if the data model collapsed two humans into one row.

### What the consent relationship carries

The `consent_relationship` record is not a simple boolean flag. Think of it as a typed, versioned, append-only ledger entry for a specific authorization. A minimal schema:

```
consent_relationship
  id                UUID PRIMARY KEY
  data_subject_id   UUID REFERENCES data_subject(id)
  consent_owner_id  UUID REFERENCES consent_owner(id)
  scope             TEXT[]          -- e.g. ['survey', 'video', 'biometric']
  mechanism         TEXT            -- 'email_loop' | 'signed_pdf' | 'sms_otp'
  granted_at        TIMESTAMPTZ NOT NULL
  revoked_at        TIMESTAMPTZ     -- NULL means still active
  verified_by       TEXT            -- staff ID or system name
  source_artifact   TEXT            -- URL or storage key for the original consent record
```

The `scope` array is critical. A guardian might consent to survey participation but explicitly decline video biometric collection. That is two different scopes, and they can be revoked independently. If you collapse scope into a single boolean `consented`, you lose the granularity that COPPA's "specific" consent requirement demands.

### Migration: the consent relationship is a first-class citizen

When you migrate from a legacy system where guardian data was embedded in participant rows, the consent relationship table does not emerge automatically. You have to reconstruct it. That reconstruction is itself a migration step that must be reconciled before the old schema is dropped.

The steps look like this:

1. **Extract**: Pull every row from the legacy `participants` table where `age < 18` (or however minority is flagged).
2. **Deduplicate consent owners**: Multiple child rows may share the same guardian email. Those should resolve to one `consent_owner` record, not three duplicates. Use the same identity-resolution logic from L08 — email normalization, fuzzy name matching — to produce a canonical consent owner UUID for each distinct adult.
3. **Insert data subjects**: Each child gets their own `data_subject` row with a fresh UUID, linked to their canonical panel UUID via the existing crosswalk.
4. **Insert consent relationships**: For each child row in the legacy table, insert one (or more, if scope was tracked separately) `consent_relationship` record. Populate `granted_at` from whatever timestamp the legacy system recorded — `consented_at`, `signup_date`, or, if truly absent, a sentinel value that explicitly marks the provenance gap.
5. **Verify coverage**: After insertion, run a reconciliation query: every `data_subject` where `birth_date` indicates minority at time of first participation MUST have at least one active `consent_relationship`. Any that do not get quarantined — they do not get loaded into the live panel.

Step five is the non-negotiable gate. A child record without a verifiable consent owner is not a record that needs a placeholder or a NULL foreign key. It is a record whose legal basis for collection is unproven. The safe path is quarantine, not load-and-flag-later. "Flag later" means research teams may consume that record before the flag is resolved. Quarantine means they cannot.

---

## The workflow (copy this)

```
PHASE 1 — EXTRACT & AUDIT
  1. Pull all legacy participant rows flagged as minors.
  2. Count them. Write the count to your reconciliation ledger.
  3. Identify what consent fields exist: email, name, timestamp, scope, mechanism.
  4. Flag rows where any required consent field is NULL or implausible
     (e.g., consented_at > first_survey_response_at — consent was recorded after data was taken).

PHASE 2 — DEDUP CONSENT OWNERS
  5. Normalize guardian emails (lowercase, trim).
  6. Group child rows by normalized guardian email.
  7. For each group, create one consent_owner record with a new UUID.
  8. Build a mapping: legacy_guardian_email -> consent_owner_id (this is your crosswalk).

PHASE 3 — INSERT DATA SUBJECTS
  9. Insert each child into data_subject with a new UUID.
  10. Record legacy_participant_id -> data_subject_id in the existing crosswalk.

PHASE 4 — INSERT CONSENT RELATIONSHIPS
  11. For each child row, insert consent_relationship(
        data_subject_id, consent_owner_id, scope, mechanism, granted_at,
        source_artifact pointing to the original record if it exists).
  12. If scope was not tracked in legacy, insert with scope=['unspecified']
      and add a note — do NOT infer scope.

PHASE 5 — RECONCILE
  13. Query: SELECT COUNT(*) FROM data_subject ds
        LEFT JOIN consent_relationship cr ON cr.data_subject_id = ds.id
        WHERE ds.is_minor = true AND cr.id IS NULL;
      → Must be zero to proceed. Any non-zero count goes to quarantine.
  14. Verify total data_subject count matches step-2 ledger entry.
  15. Spot-check: pull 10 random minor records and trace them
      manually through data_subject -> consent_relationship -> consent_owner.

PHASE 6 — QUARANTINE DISPOSITION
  16. All records that failed step 13 go to quarantine_minor_no_consent.
  17. Do not auto-delete. Route to DPO/legal for disposition.
  18. Notify the operations owner. These records exist; they cannot be used.
```

---

## Produce the artifact

Write the data model and the quarantine rule. Specifically:

**Part A — Schema sketch.** Define three tables in any clear notation (SQL DDL, a table-formatted description, or a typed pseudo-schema): `data_subject`, `consent_owner`, and `consent_relationship`. Include the fields listed in the "What's actually happening" section. Add one field that was not listed but that you judge necessary for your panel context, and explain why in a one-line comment.

**Part B — Quarantine rule.** Write one paragraph (five to eight sentences) that could be handed to a data engineer as a standing operating procedure: what triggers quarantine for a minor record, what the quarantine table contains, who receives notification, what information that notification must include, and what actions are and are not permitted on quarantined records while disposition is pending.

---

## Pitfalls

**Pitfall 1 — Treating "no timestamp" as "consented at signup."** Legacy systems often recorded a guardian email but not a consent timestamp. The temptation is to backfill `granted_at` with the participant's `created_at`. Do not do this. You are manufacturing a compliance record. Use a sentinel (e.g., `'1970-01-01'`) and flag it explicitly so auditors know the timestamp is unknown, not known-to-be-that-date.

**Pitfall 2 — One consent_relationship per child, forever.** Consent can be withdrawn and re-granted. A guardian who withdrew video consent and then re-consented six months later should have two consent_relationship rows — one with `revoked_at` set, one active. If you overwrite, you lose the withdrawal event. Append; do not update.

**Pitfall 3 — Assuming guardian email = guardian identity.** The same email address can belong to different people over time (shared family accounts, email address reuse after account deletion). Guardian identity should be verified by the mechanism field plus whatever identity-proofing artifact the system captured, not inferred from email alone. When deduplicating consent owners, flag cases where the same email appears with different names — that is a data quality issue requiring human review, not a merge.

**Pitfall 4 — Migrating the child record but not the consent artifact.** If the original consent was a signed PDF stored in an S3 bucket, the `source_artifact` column should point to that object. If the migration moves the child's participation data but does not preserve that pointer — or worse, if the S3 bucket is decommissioned — the source artifact is gone. Audit the storage references before you drop anything.

**Pitfall 5 — Loading quarantined records into read-only views "just for reporting."** Quarantine means the record's legal basis is unresolved. Surfacing it in a reporting view, even read-only, means a researcher can act on it. "We only looked, we didn't use it" is not a COPPA defense. Quarantine must mean the record is inaccessible to all research tooling until disposition is complete.

---

## Terms used

**COPPA** — Children's Online Privacy Protection Act. US federal law requiring verifiable parental consent before collecting personal information from children under 13. Applies to operators of websites and online services directed at children or where the operator has actual knowledge of a child's age.

**Consent owner** — The adult with legal authority to authorize data collection on a minor's behalf. A distinct identity from the data subject; their consent record is the legal basis for the child's participation.

**Consent relationship** — The join record that links a consent owner to a data subject, carrying scope, mechanism, timestamps, and provenance. Append-only; never overwrite a revocation or re-grant.

**Data subject** — The individual whose personal data is being collected. For minors in a research panel, this is the child. In GDPR terminology, the data subject holds rights (access, erasure, portability) even when they cannot exercise those rights directly due to age.

**Mechanism** — How consent was captured: email loop (guardian clicks a link), signed PDF, SMS OTP, or similar. Required in the consent relationship because different mechanisms carry different legal weight in different jurisdictions.

**Quarantine** — The state of a record that cannot be proven compliant and therefore cannot be loaded into live research systems. Quarantined records are preserved (not deleted), flagged, and routed to a human decision-maker.

**Scope** — The set of data types or processing activities for which consent was granted. Granular scope tracking is necessary because a guardian can consent to some activities (surveys) and not others (video biometrics).

**Source artifact** — A pointer to the original consent record: a PDF URL, a signed-form storage key, an audit log entry. The source artifact is what makes consent "verifiable" under COPPA rather than just asserted.

**Verifiable parental consent** — COPPA's standard: the operator must make reasonable efforts to ensure the consenting person is actually the child's parent or legal guardian, using a mechanism proportionate to the sensitivity of the data.

---

## Going deeper

The consent-owner/data-subject separation is an instance of a broader modeling principle: **never collapse two legally distinct parties into one record because it is convenient.** The same principle applies to authorized representatives in healthcare (HIPAA), to power-of-attorney relationships in financial services, and to delegated account access in enterprise SaaS. Every time two humans have legally distinct roles in a single transaction, they need distinct identities in the data model, joined by an explicit relationship that carries the terms of that delegation.

For Interpret's panel specifically, the stakes compound because the consent relationship is not just a legal artifact — it is also operational. When a guardian withdraws consent, the operations team needs to know immediately which child subjects are affected, which active studies those subjects are enrolled in, and which pending payments or incentives need to be voided or issued before participation ceases. That cascade is only automatable if the data model makes the guardian-to-child relationship traversable in both directions. If consent ownership is buried in a column, that cascade requires a human to manually identify every affected row.

A migration that gets this right treats the consent_relationship table as a first-class deliverable of the migration — not a detail to be handled after the main participant data is loaded. The reconciliation step that verifies every minor has a linked valid consent owner is not a nice-to-have quality check; it is the gate that determines whether the migration is done. A migration that has moved a thousand child records but left two hundred without verified consent owners is not ninety percent complete. It is a compliance exposure that has been industrialized into the new system at scale.

The throughline of this entire guide applies with particular force here: a migration is a sequence of small, individually reversible steps where old and new shapes coexist until reconciliation proves the new one is correct. For minor records, "correct" is not just "the data matches" — it is "the legal basis for every data subject is provably intact and attached." Until that proof exists, the quarantine gate holds, and the old system stays live. There is no acceptable shortcut.
