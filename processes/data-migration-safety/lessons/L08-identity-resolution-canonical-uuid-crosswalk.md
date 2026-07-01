# Identity Resolution: One Human, Five System IDs, One Canonical UUID

> Resolve the same person across five source systems into one canonical panelist_uuid backed by an append-only crosswalk that preserves lineage forever.

**Tier:** Advanced · **Lesson handle:** A populated `panelist_crosswalk` table with at least one deterministic match, one probabilistic match routed to human review, and one deliberately un-merged near-duplicate — plus a written explanation of why the ambiguous case was not auto-merged.

---

## Intuition

Picture a researcher who has been part of the Good Entertainment Group for four years. She signed up through the CRM onboarding portal in 2021. A year later, she earned incentive payments through a separate vendor — different login, different primary key. When Interpret rolled out a behavioral-profiling tool in 2023, she created a third profile. There is a survey platform, a video rescreening system: two more rows, two more IDs. From the outside she is one human with one name, one email address, one set of verified consents. From the inside she is five disconnected rows in five systems, and none of those systems knows about the others.

This is not a data quality nuisance. It is a compliance liability. If she submits a GDPR right-to-erasure request, you have to find all five rows or the deletion is incomplete. If you run a study that caps participation at one response per person and you cannot connect her five identities, you might survey her five times and never know. If you ever have to prove to a regulator that you have her consent on file, you need to show a continuous, auditable chain from every touchpoint back to a single verified person.

Identity resolution is the process of deciding — with evidence — that these five rows are the same human, minting one canonical identifier that all downstream systems use going forward, and recording the mapping permanently so the decision can be audited, challenged, or corrected. **The hardest part is not the matching algorithm. It is resisting the temptation to auto-merge things you are not certain about, because a wrong merge is itself a data-safety incident.**

---

## What's actually happening

**Five systems, five primary keys, no shared key.** Each SaaS tool generates its own internal ID. The CRM has `crm_id = C-00441`. The incentives vendor has `incentive_id = INV-8820`. The survey tool has `survey_respondent_id = SR-2019-003`. The behavioral profiling tool has `behavior_profile_id = BEH-4471`. The video rescreening system has `rescreen_id = RS-7700`. None of these were designed to talk to each other, and none contain a reference to the others. This is the typical shape of an acquired or incrementally assembled SaaS estate.

**Resolution requires a signal.** You need something that appears in at least two systems that can plausibly identify the same human. Verified email address is the strongest signal you have: if the CRM recorded `alice@example.com` as a verified, deduplicated email, and the incentives vendor also has `alice@example.com` as the payment email on a W-9 equivalent, that is a deterministic match — two systems independently verified the same string, and the probability they refer to different humans is negligible. Verified phone number is similarly strong. Name alone is probabilistic. Name + zip code + birth year is somewhat stronger but still probabilistic. Behavioral fingerprints (device ID, IP history) are weaker still.

**Deterministic vs. probabilistic, and why ambiguous cases must not auto-merge.** A deterministic match meets a threshold where you are willing to take full legal and operational responsibility for the merge without any human review. Your threshold will depend on your data and your risk tolerance, but "verified email matches exactly in both systems" is the canonical example. A probabilistic match is anything below that threshold: name + approximate age, or email with a typo that fuzzy-matching picks up as an 85% confidence match. These must route to a human reviewer — an operations person who can look at both records and decide. The reason is not bureaucratic caution. A wrong merge collapses two different people into one identity. If those two people are both in active studies, both have consented to different things, or one is a minor and one is not, you have now created a record that is factually wrong about a real human and cannot be trusted for compliance, payment, or research validity. That is a data-safety incident, not a database correction.

**The crosswalk is the artifact.** Once you decide two records are the same person, you do two things: you mint a `panelist_uuid` (a new, system-agnostic UUID that does not come from any source system), and you write a row into `panelist_crosswalk` that says `{source_system: "crm", source_id: "C-00441", panelist_uuid: "uuid-..."}`. You write a second row for the incentives system, a third for survey, and so on. The crosswalk is append-only. You never update a row in place, you never delete a row. If you later discover the merge was wrong, you write a new row with a `resolved_at` timestamp and a `revoked: true` flag, and you create a new `panelist_uuid` for the incorrectly merged identity — but the original rows stay, forever, so you can reconstruct exactly what happened and when.

**Why append-only is a compliance requirement, not just a design preference.** GDPR Article 30, CCPA, and COPPA all create obligations around data provenance. If a regulator or a panelist's attorney asks "where did this person's data come from, and when did you decide it all belonged to the same person," you must be able to answer with receipts. An append-only crosswalk is those receipts. If you allow updates or deletes in the crosswalk, you destroy the evidence. The crosswalk also makes a deletion request answerable: query `SELECT * FROM panelist_crosswalk WHERE panelist_uuid = ?` and you get every source system and source ID you need to issue deletions against. Without it, you are doing manual forensics across five SaaS admin panels.

---

## The workflow (copy this)

```
flowchart TD
    CRM["CRM\ncrm_id = C-00441\nemail: alice@example.com (verified)"]
    INC["Incentives\nincentive_id = INV-8820\nemail: alice@example.com"]
    SRV["Survey\nsurvey_respondent_id = SR-2019-003\nname: A. Smith, zip: 90210"]
    BEH["Behavior\nbehavior_profile_id = BEH-4471\nemail: a.smith@example.com (unverified)"]
    RSC["Rescreen\nrescreen_id = RS-7700\nphone: +1-555-0142 (verified)"]

    MATCH["Matcher\nExtract signals from each source"]

    DET["Deterministic signals\nverified email / verified phone\nExact match across 2+ systems"]
    PROB["Probabilistic signals\nname + zip, fuzzy email,\nbehavioral fingerprint"]

    AUTO["Auto-merge\n(confidence = certain)"]
    REVIEW["Human review queue\n(operations team)"]
    HOLD["No merge\nAmbiguous — held pending review\nor flagged for enrichment"]

    UUID["Mint panelist_uuid\n(new system-agnostic UUID)"]

    XWALK["panelist_crosswalk\nsource_system, source_id → panelist_uuid\nresolved_at, confidence, reviewer_id\nAPPEND-ONLY — never updated, never deleted"]

    GUARDIAN["Guardian record\nconsent_owner_uuid (adult)\nDOB, verified identity, legal name"]
    CHILD["Child record\ndata_subject_uuid (minor)\nDOB, study eligibility, COPPA scope"]
    CONSENT_EDGE["Consent relationship\nscope, granted_at, revocable\n(NOT collapsed into one UUID)"]

    CRM --> MATCH
    INC --> MATCH
    SRV --> MATCH
    BEH --> MATCH
    RSC --> MATCH

    MATCH --> DET
    MATCH --> PROB

    DET --> AUTO
    PROB --> REVIEW
    REVIEW -->|"Confirmed same person"| AUTO
    REVIEW -->|"Cannot confirm"| HOLD
    REVIEW -->|"Confirmed different"| HOLD

    AUTO --> UUID
    UUID --> XWALK

    GUARDIAN -->|"separate canonical identity"| CONSENT_EDGE
    CHILD -->|"separate canonical identity"| CONSENT_EDGE
```

*Identity resolution flow: five source IDs enter the matcher, deterministic signals auto-merge, probabilistic signals route to human review, and every confirmed identity is recorded in an append-only crosswalk. Minors and their guardians are modeled as two distinct canonical UUIDs connected by a typed consent relationship — never collapsed.*

**Step 1: Extract and normalize signals.** Pull each source system's export into a staging table. Normalize email addresses (lowercase, trim, strip aliases where policy allows), normalize phone numbers (E.164 format), normalize names (Unicode NFC, trim). Do not deduplicate yet — you are building a signal table, not making decisions.

**Step 2: Run deterministic matching first.** Join on exact verified email, then exact verified phone. Every pair that matches on a deterministic signal gets a `match_confidence = 'certain'` row in a `match_candidates` table. One human will appear as multiple `(source_a, source_b)` pairs; that is expected and correct.

**Step 3: Cluster the certain matches.** Use a union-find (disjoint set) algorithm or a simple recursive CTE to collapse transitive matches: if CRM and Incentives match on email, and Incentives and Survey match on phone, all three are in the same cluster even though CRM and Survey never directly matched. Each cluster gets one `panelist_uuid`.

**Step 4: Run probabilistic matching.** For records not yet in a cluster, generate candidate pairs using fuzzy signals. Score each pair. Anything above your `certain` threshold is an error (you would have caught it in step 2). Anything in a configurable "review" band goes to the human review queue with both records displayed side by side. Anything below the review band stays unresolved — that is not a failure, it is an honest acknowledgment of uncertainty.

**Step 5: Human review queue.** Reviewers see: the two candidate records, the signals that generated the match (name similarity 87%, zip match, DOB year match), and a three-option decision: Confirm merge / Reject merge / Escalate for enrichment. Every decision is timestamped and attributed to a reviewer ID. Confirmed merges join the cluster and get the `panelist_uuid`. Rejected merges are recorded as a negative match so the algorithm does not re-propose them. Escalations enter a separate workflow to gather more data (a verification email to the panelist, for instance).

**Step 6: Write the crosswalk.** For each `(source_system, source_id)` in a confirmed cluster, insert one row into `panelist_crosswalk`:

```sql
INSERT INTO panelist_crosswalk
  (source_system, source_id, panelist_uuid, resolved_at, confidence, reviewer_id, match_signals)
VALUES
  ('crm',         'C-00441',        '<uuid>', now(), 'certain',       NULL,          '{"verified_email": true}'),
  ('incentives',  'INV-8820',       '<uuid>', now(), 'certain',       NULL,          '{"verified_email": true}'),
  ('survey',      'SR-2019-003',    '<uuid>', now(), 'human_reviewed', 'ops_user_7', '{"name_sim": 0.91, "zip": true}'),
  ('behavior',    'BEH-4471',       '<uuid>', now(), 'human_reviewed', 'ops_user_7', '{"fuzzy_email": 0.88}'),
  ('rescreen',    'RS-7700',        '<uuid>', now(), 'certain',       NULL,          '{"verified_phone": true}');
```

The table has no UPDATE or DELETE permissions granted to the application role. It is insert-only at the database level.

---

## Produce the artifact

Set up a local Postgres schema with `panelist_crosswalk` (columns: `id`, `source_system`, `source_id`, `panelist_uuid`, `resolved_at`, `confidence`, `reviewer_id`, `match_signals jsonb`, `revoked boolean default false`). Grant only INSERT and SELECT to your application role — no UPDATE, no DELETE.

Populate it with three scenarios:

1. **Deterministic match:** Two source rows (CRM + Incentives) that share an exact verified email. Auto-merged, `confidence = 'certain'`, `reviewer_id = NULL`.
2. **Probabilistic match routed to human review:** Two source rows (Survey + Behavior) where the email is a close but non-identical fuzzy match. Insert a `match_candidates` row with `confidence = 'probable'` and leave it in the review queue — do NOT auto-insert into `panelist_crosswalk` yet. Write one sentence explaining what the reviewer must confirm before you insert.
3. **Deliberately un-merged near-duplicate:** Two source rows where the name and zip match but the email domains differ (one personal, one corporate email for what might be two different staff members at the same address). Write a short explanation of why this should not be auto-merged and what additional signal would resolve it.

Include a query that, given a `panelist_uuid`, returns all source systems and IDs associated with that person — the deletion manifest.

---

## Pitfalls

**Treating a probabilistic match as deterministic because the score is high.** An 89% fuzzy email confidence sounds persuasive until you remember that the GEG has thousands of panelists. At scale, 89% means roughly one in nine merges is wrong. Route it to review. The human review queue is not overhead — it is the control.

**Using a mutable crosswalk.** If you ever UPDATE a crosswalk row to correct a merge, you silently destroy the audit trail. The old state disappears. Instead, mark the row revoked and insert the correction as a new row with a `supersedes_id` reference. The original decision remains readable forever.

**Collapsing guardian and child into one panelist_uuid.** If a parent enrolls their minor child, the parent has one identity (consent owner) and the child has a separate identity (data subject). Merging them because "they share an address and the parent's email" is a COPPA violation in disguise — you lose the ability to prove you had verified parental consent for the child's data specifically, at the scope and time required. Model them as two UUIDs with an explicit consent relationship edge.

**Allowing the source system IDs to be the canonical key.** If the CRM ever re-platforms or rekeys its users, your `crm_id` references break. The `panelist_uuid` must be system-agnostic, generated by your infrastructure, and stable across any upstream replatforming.

**Skipping negative match recording.** If your review queue decides two records are NOT the same person, write that decision down. Without it, the next batch run will re-propose the same pair, waste a reviewer's time, and risk a different reviewer making a different call — creating an inconsistent identity graph.

**Running resolution as a one-time batch instead of an ongoing process.** New records arrive daily. Every new row in every source system is a potential new identity or a new signal that resolves a previously ambiguous case. The resolution pipeline needs to be a recurring job, not a migration script that runs once and is deleted.

---

## Terms used

**panelist_uuid** — A system-agnostic UUID minted by your infrastructure to represent one canonical human panelist. Never sourced from any upstream system. Stable across replatforming.

**crosswalk / identity crosswalk** — A mapping table that records every `{source_system, source_id} → panelist_uuid` association with provenance metadata. Append-only by design and database-enforced permission.

**deterministic match** — A match based on a signal whose collision probability is low enough to justify auto-merge without human review. Verified email and verified phone number are the canonical examples.

**probabilistic match** — A match based on signals that correlate but do not uniquely identify. Requires human review before a merge is committed to the crosswalk.

**union-find (disjoint set union)** — A data structure algorithm used to cluster transitive matches: if A=B and B=C, then A=C. Used in step 3 of the workflow to collapse pairwise match evidence into identity clusters.

**negative match** — A recorded decision that two specific records (source_a_id, source_b_id) have been reviewed and confirmed to be different people. Prevents re-proposal and inconsistent decisions across reviewers.

**consent relationship** — In the minors context, a typed edge between a guardian's `consent_owner_uuid` and a child's `data_subject_uuid`, recording the scope of consent, the grant timestamp, and the revocation mechanism. Not a merged record.

**deletion manifest** — The output of querying the crosswalk for a given `panelist_uuid`: the complete list of source systems and source IDs that must be contacted to honor a right-to-erasure request.

**revoked crosswalk row** — A row in `panelist_crosswalk` with `revoked = true` and a `revoked_at` timestamp, indicating that the merge decision it records was later determined to be incorrect. The original row is never deleted or updated — the revocation is a new fact added to the log.

---

## Going deeper

The field has a name: **entity resolution** (also called record linkage or deduplication). Fellegi and Sunter's 1969 paper on probabilistic record linkage is the mathematical foundation. For practical implementation at scale, the open-source library `splink` (by the UK Ministry of Justice) implements the Fellegi-Sunter model with Expectation-Maximization parameter estimation and is worth studying — not because you will necessarily use it at Interpret's scale, but because it makes the probability model explicit and auditable.

The crosswalk pattern is related to the concept of a **surrogate key** in dimensional data warehousing, but with an important difference: a warehouse surrogate key is usually mutable and managed by an ETL tool. The identity crosswalk is immutable by design because it carries compliance obligations, not just analytical convenience.

For the minors problem specifically (which Rung 9 covers in depth), COPPA's verifiable parental consent requirement means the consent owner's identity verification and the child's data subject record must remain separable in your data model. The consent relationship edge must carry: the scope of consent (what studies, what data types), the verification method used to confirm the guardian's identity, the grant timestamp, and whether it is revocable and under what conditions. This is not a foreign key — it is a typed relationship with its own attributes.

Finally: the append-only crosswalk is also your operational recovery tool. If a bug in the matcher auto-merges two people it should not have, you do not need to reconstruct history from backups. You set `revoked = true` on the bad rows, insert corrected rows, and re-run any downstream processes that consumed the wrong UUID. The crosswalk is not just compliance infrastructure — it is the undo button for a class of mistake that would otherwise be catastrophic.
