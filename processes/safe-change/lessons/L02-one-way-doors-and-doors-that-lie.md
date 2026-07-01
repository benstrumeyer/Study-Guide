# One-Way Doors and Doors That Lie

> Classifying actions as reversible or not — and unmasking the 'two-way' doors that are secretly one-way.

**Tier:** Beginner · **Lesson handle:** A tagged catalog of 8–10 real ops from the integrations estate, each marked one-way or two-way with the masquerade risk called out explicitly.

---

## Intuition

Picture a revolving door. You push through, and if you want back in, you just push the other way. Now picture a turnstile at an airport security checkpoint — once you walk through, a guard has to escort you back. Both look like "doors." Both involve a threshold you cross. But only one of them lets you reverse without asking permission from the universe.

Jeff Bezos made this framing famous for business decisions. It works just as well for operations on a live integrations estate. A **two-way door** is a change you can walk back through — cancel, restore, revert — without losing anything material. A **one-way door** is a change where the prior state is gone, or where walking back costs something irreplaceable: time, data, trust, a consent record, a sent email that cannot be unsent.

The trap isn't the obvious one-way doors. Nobody thinks "delete all PII records" is reversible. The trap is the **masquerade door**: the operation that looks two-way because it has an "undo" button, a soft-delete flag, a rollback script, a transaction wrapper — but when you actually pull the lever, you discover the undo doesn't reach all the way back. Something already escaped downstream. Something was hard-purged overnight. Something in the new schema can't be read by the old code. The label said "two-way." The door was a turnstile.

The throughline of this entire guide is: **reversibility beats blast radius — an undoable mistake is a near-miss, but an irreversible one is a wound.** This lesson is where you build the instinct to interrogate the label before you trust the door.

---

## What's actually happening

### The two-way door, honestly defined

A change is genuinely two-way if and only if you can restore the prior state — completely, correctly, and within a time window that matters — without needing to undo side effects that have already propagated outside your control. That's a high bar. Three things can silently disqualify a "reversible" operation:

**1. Retention is shorter than you think.** Many systems implement soft-delete: a row gets a `deleted_at` timestamp, a `is_active = false` flag, an archival status. The UI hides it. To a casual observer, the record is "just hidden" and could be restored. But underneath, a nightly or weekly hard-purge job scans for soft-deleted rows and `DELETE`s them permanently. The window between "looks reversible" and "actually gone" might be as short as a few hours if your batch job runs at midnight. If you soft-delete a GEG panel participant record at 11 PM and discover the mistake at 2 AM, the hard-purge may have already run. The two-way door closed while you were sleeping.

**2. The rollback orphans data created after the change.** You migrate a database schema — add columns, rename a field, change a data type. Something breaks. You roll back the migration. But in the window between the migration and the rollback, new data was written using the new schema. The rollback script drops those columns. Now rows written by the new code have no home in the old schema, or worse, the values that lived in the renamed field are silently lost. A rollback that destroys newer data isn't a clean two-way door; it's a door that cuts something off on the way back through.

**3. Webhooks, emails, and syncs already fired.** This is the one that catches the most people. You update a participant's status in the CRM — say you mark them as ineligible for a study. Within milliseconds, the CRM fires a webhook to the incentives platform, which puts their pending payment on hold. The survey tool also received the webhook and archived their in-progress survey responses. You then realize the status change was wrong and revert the CRM record. The CRM record is back. But the webhook is not un-fireable. The incentives hold is still in place unless someone manually clears it. The archived survey responses may or may not be automatically restored. A revert in one system is not a revert in the ecosystem.

### The unmasking test

Before you trust a "two-way" label, apply this test:

> Can I restore the prior state in five minutes, with certainty, using steps I have already verified work?

"In five minutes" is deliberate. It's not "theoretically possible given a week of engineering work." It's not "we could reconstruct it from logs probably." It's: I have a snapshot, I have a script, I know it works, and five minutes from now the system will be in the prior state. If the answer to that question is anything other than a clean "yes," the door is one-way until proven otherwise.

### The downstream chain

Every operation on an integrations estate has a downstream chain — the sequence of side effects that ripple out from the action. Before you treat any operation as reversible, you must trace that chain:

- What webhooks does this action trigger, and to what systems?
- What sync jobs run on a schedule that might pick up this change and propagate it further?
- What emails or notifications get sent to participants, staff, or vendors?
- What derived data — aggregate counts, eligibility flags, quota trackers — gets recomputed from this record?

An undo that only touches the origin system is a partial undo. If the downstream chain has already fired, you don't have a two-way door; you have a one-way door with a cosmetic "undo" sticker on it.

---

## The workflow (copy this)

### Unmasking a candidate "reversible" operation

```mermaid
flowchart TD
    A([Candidate 'reversible' op]) --> B{Undo it in 5 min —\nis prior state truly\nrecoverable?}
    B --> C{Retention exists?\nNo hard-purge will\nrun before restore?}
    C -->|No — purge already\nran or window is short| Z([ACTUALLY ONE-WAY\ntreat as irreversible])
    C -->|Yes| D{Old code can still\nread any new-schema\nrows written after\nthe change?}
    D -->|No — rollback\norphans newer data| Z
    D -->|Yes| E{Downstream webhooks,\nsyncs, emails not yet\nfired — or all\nare reversible too?}
    E -->|No — side effects\nalready propagated| Z
    E -->|Yes| F{Snapshot exists\nand has been\nverified to restore\ncorrectly?}
    F -->|No — no tested\nsnapshot in hand| Z
    F -->|Yes| G([GENUINELY TWO-WAY\nsafe to proceed with\nnormal caution])
```

*Walk every "reversible" op through this tree before you trust it. Any single "No" branch routes to the one-way treatment — irreversible until proven otherwise.*

---

## Produce the artifact

Build a **door catalog** for the integrations estate. For each operation, state the door type and the specific masquerade risk that could make it secretly one-way. Below is a reference catalog structured around the Interpret GEG estate shape — adapt it to your actual environment.

| # | Operation | Door type | Masquerade risk |
|---|-----------|-----------|-----------------|
| 1 | Soft-delete a GEG panel participant record | Looks two-way | Hard-purge job may run within hours; after purge, record is permanently gone |
| 2 | Rotate an OAuth token for the incentives/payments integration | One-way | Once rotated, the old token is invalidated immediately; any service still holding the old token breaks without warning, and you cannot un-rotate |
| 3 | Mark a participant ineligible in the CRM | Looks two-way | Webhook fires to survey tool and incentives platform within seconds; downstream state may not auto-restore when CRM record is reverted |
| 4 | Run a backfill migration that renames a column in the participant profile table | Looks two-way | A rollback drops the renamed column; any rows written by new code between migration and rollback lose those values permanently |
| 5 | Export a PII-containing respondent file to a vendor's SFTP | One-way | File has left your control perimeter; you can delete your copy but cannot un-deliver theirs; GDPR/COPPA exposure is already materialized |
| 6 | Send a recruitment email to a GEG panel segment | One-way | Emails are in inboxes; no recall mechanism exists; participant expectations are already set |
| 7 | Disable a webhook endpoint in the CRM | Looks two-way | Events fired while the endpoint was disabled are not replayed when you re-enable; the receiving system silently missed them |
| 8 | Update the consent version flag on participant records in bulk | One-way (treat as) | Consent records are legal artifacts; overwriting them destroys the audit trail of what participants actually agreed to at what time |
| 9 | Archive a survey in the survey tool | Looks two-way | Some survey platforms hard-delete response data after a configurable retention window; "archived" may mean "30 days until gone" |
| 10 | Redeploy an AI-generated integration script with a breaking change | Looks two-way via git revert | A git revert restores the code but not the data state; any records mutated by the bad deploy remain mutated; the "revert" is code-only |

Your actual artifact: reproduce this table for your specific estate, replacing generic entries with the real tool names, real job schedules, and real downstream systems in your environment. Add a "time-to-no-return" column where you know it.

---

## Pitfalls

**Trusting the UI label.** "Archive," "deactivate," "soft delete," "hide" — these words carry an implicit promise of reversibility. That promise lives in the UI, not in the database. Always verify what the underlying operation actually does, particularly whether a background job will later hard-delete the record.

**Forgetting the clock.** Even a genuinely two-way door can become one-way with time pressure. A soft-delete that purges at midnight is two-way at noon and one-way at 11:58 PM. Your classification needs a time dimension, not just a yes/no.

**Reversing only the origin.** The most common mistake: you revert the CRM record and declare success. You didn't revert the webhook. You didn't revert the sync. You reverted one node in a distributed system and left the rest in the post-change state. Always enumerate the full downstream chain before you declare an undo complete.

**Treating token rotation as low-stakes.** Token rotation looks administrative and safe. In practice, rotating an OAuth token for a production integration is a one-way door with a very short blast window — every service holding the old token breaks immediately and silently. Unless you have a tested credential rotation runbook that touches every dependent service atomically, treat rotation as irreversible and change it during a planned window with all owners present.

**Assuming git = rollback.** Git revert restores code. It does not restore data. If a deploy ran for two hours and mutated ten thousand rows in the participant profile table, a git revert of the code does not unmutate those rows. Code rollback and data rollback are separate operations that must both be planned.

**Not checking the purge schedule before acting.** Before any soft-delete operation on data you might need to recover, find out when the hard-purge job runs. If it runs at midnight and it's 10 PM, you have a two-hour window, not infinite time.

---

## Terms used

**One-way door** — an operation whose prior state cannot be recovered completely, correctly, and quickly. The action is permanent in some meaningful sense.

**Two-way door** — an operation where prior state is fully recoverable within a time window that matters, using steps already verified to work, with no unrecoverable downstream side effects.

**Masquerade door** — an operation that carries a reversibility label (soft-delete, archive, rollback) but is actually one-way once the full chain of conditions is examined.

**Soft-delete** — marking a record as deleted in the application layer (a flag, a timestamp) without removing the underlying database row. Appears reversible; becomes one-way after a hard-purge job runs.

**Hard-purge** — a background job that permanently `DELETE`s rows flagged for soft-deletion after a retention window. The moment this runs, the soft-delete becomes irreversible.

**Downstream chain** — the sequence of side effects triggered by an operation: webhooks fired, syncs propagated, emails sent, derived data recomputed. A true undo must address the entire chain, not just the origin.

**Orphaned data** — rows or records that were created under a new schema (or after a state change) and are left in an inconsistent or inaccessible state when a rollback restores the prior schema or state. A rollback that creates orphans is not a clean two-way door.

**Token rotation** — replacing an active credential (OAuth token, API key, secret) with a new one, invalidating the old. One-way by design: the old credential stops working immediately and cannot be restored.

**Five-minute test** — the practical unmasking check: can prior state be restored in five minutes using already-verified steps? If no, treat the operation as one-way.

**Reversibility axis** — one of the two independent risk dimensions for any change (the other being blast radius). A change can have small blast radius but be irreversible, or large blast radius but be easily undone. They must be assessed separately.

---

## Going deeper

The Bezos one-way/two-way door framing appears in his 2015 shareholder letter and is widely cited in engineering decision-making literature — worth reading in the original for the organizational context.

For database-layer reversibility, study how your specific platform (Supabase/Postgres in Interpret's likely case) handles schema migrations. Tools like Flyway and Liquibase maintain migration version history; understand the difference between "revert the migration script" and "restore the data state." They are not the same.

For webhook side effects, look at whether your CRM or integration hub supports event replay — the ability to re-fire missed webhooks to a receiver that was temporarily down. If it does, disabling and re-enabling a webhook endpoint may be genuinely two-way. If it doesn't, missed events are gone.

For consent records specifically, consult your legal or compliance team before assuming any operation on consent data is reversible. Many privacy frameworks (GDPR, COPPA) treat consent records as append-only legal artifacts. Overwriting them — even to "correct" them — may itself be a compliance event.

For token rotation, the safe pattern is: generate the new token, deploy the new token to all dependent services, verify each service is operational on the new token, then revoke the old one. This turns a synchronous one-way door into a staged, verifiable process. The old token stays alive until you confirm every consumer has migrated — never rotate and revoke in a single atomic step.

The next lesson (L03 — Read Before You Write) builds directly on this: once you've classified an operation, the pre-flight check for anything two-way-but-risky is to observe the exact scope before you mutate. Classification tells you how careful to be; the dry-run tells you what exactly you're touching.
