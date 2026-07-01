# Rollback-First: Secure the Way Back Before the Risk

> Snapshot, verify the snapshot, then mutate — manufacturing reversibility before you take the step.

**Tier:** Novice · **Lesson handle:** A rollback plan with snapshot location, exact restore command, and documented evidence the snapshot was verified against a scratch target before the production change ran.

---

## Intuition

Picture a surgeon who, before the first incision, checks that the blood bank has a matching unit ready and that the anesthesiologist has confirmed the reversal drug is in-hand. The surgery might go perfectly. But the way back exists, is real, and was confirmed before the first cut. No reasonable surgeon operates on the assumption that supplies will materialize if things go sideways.

Most engineers — and most AI-generated glue scripts — operate the other way around. The change runs, and if something goes wrong, they reach for a backup that was either never taken, taken but never tested, or taken too late to be useful. The instinct is to move fast, get to the interesting part, and worry about recovery later. This lesson inverts that instinct permanently.

The rule is simple: **snapshot, verify the snapshot, then mutate.** Not snapshot-then-mutate. Not mutate-then-snapshot. The verification step — actually restoring from the snapshot to a scratch location and checking that the data is intact — is not optional polish. It is the gate. A snapshot you have not restored is a rumor. It fails exactly when you reach for it, which is exactly when you cannot afford a failure.

In Interpret's glue stack — consent flags stored in Supabase, OAuth tokens wired between a CRM and five satellite tools, Lovable-generated front-ends connected to webhook pipelines, participant PII flowing through incentives and biometric rescreening systems — this matters more than in most environments. The data is not abstract rows. It is real people's consented participation in paid research. A sync that silently overwrites a consent flag, a token rotation that orphans three downstream integrations, a deploy that replaces the only copy of a mapping table: these are not recoverable-by-Friday problems. They are breach-level and panel-trust-level problems. Reversibility is not a nice-to-have. It is how you earn the right to touch the system.

---

## What's actually happening

### The one-way door problem

Some actions are two-way doors: if the change goes wrong, you walk back through and the world is as you left it. Changing a display label on a dashboard is a two-way door. Most are two-way until they touch external state — data written to a production table, a token revoked in an OAuth provider, an email sent to 2,000 panel members, a webhook fired to an incentives platform that charged a card.

Once external state has changed, the door locks behind you. You can often approximate going back — re-send a corrected email, re-mint a token, restore from backup — but those approximations all have costs, and some have costs you cannot undo (a PII export that already left the building, a consent update that already propagated to downstream tools, a participant who already received and redeemed a payment).

The practical question before any change is: "Is this a one-way door, and if so, where is my way back?" The answer has to be a specific, tested artifact — not "we have nightly backups" but "here is the exact restore command, here is the scratch table I ran it against 20 minutes ago, and here is the row count that confirms the data arrived."

### Why verification is the whole point

"A backup you haven't restored is a rumor" sounds pithy but it describes a real failure mode. Backup jobs fail silently. Snapshot policies drift from what anyone believes they cover. Export scripts capture the wrong schema version. Restore procedures require a tool that is no longer installed, or a credential that rotated six months ago, or a flag that only a DBA knows.

The only way to know a backup works is to run the restore. Not in production — in a scratch environment: a throwaway Supabase branch, a temporary table with a `_restore_test` suffix, a staging OAuth app. You check that the row count matches, that a sample of the records looks correct, that the schema is what you expected. Then you throw the scratch environment away and proceed with the mutation. The verification cost is ten minutes. The cost of discovering at 11 PM that the backup is corrupt is incalculable.

### Manufacturing reversibility for one-way doors

The deeper skill is manufacturing two-way-ness for actions that are structurally one-way. You cannot un-send a webhook to the incentives platform, but you can:

- Snapshot the participant table to a staging table before the sync runs, so you have the prior state of every record.
- Export the OAuth configuration before rotation — client ID, scopes, redirect URIs, any custom claims — to a versioned document, so reconstruction is deterministic.
- Tag the prior Lovable build (or save its deployment ID, or export its configuration) before deploying the next version, so you can point traffic back at it.
- Write the update in a transaction with a dry-run mode that shows you exactly which rows would change, then wrap the real run in an explicit `BEGIN; ... ROLLBACK;` test before you `COMMIT`.

None of these actions prevent the one-way door from existing. They create a verified escape route alongside it. The door is still one-way. You just know exactly where the emergency exit is, and you checked that the handle works before you walked in.

---

## The workflow (copy this)

Before any change that touches production data, tokens, or deployed code, run through this gate in order. Do not skip steps.

```mermaid
flowchart TD
    A([Start]) --> B{Is this a one-way door?}
    B -- No --> Z([Proceed with normal care])
    B -- Yes --> C{Snapshot taken?}
    C -- No --> D[Take snapshot / export now]
    D --> C
    C -- Yes --> E{Snapshot verified?\nRestored to scratch?}
    E -- No --> F[Run restore to scratch target]
    F --> G{Restore succeeded?\nRow counts match?}
    G -- No --> H([STOP — backup is broken.\nDo not proceed.])
    G -- Yes --> E
    E -- Yes --> I{Way back is real\nand close at hand?}
    I -- No --> J[Document: location, restore command,\nverification evidence]
    J --> I
    I -- Yes --> K([Proceed to mutate])
```

*Decision flow before mutating: the snapshot-verify loop is a hard gate — a failed restore sends you to STOP, not to "try anyway."*

**Step 1 — Classify the action.** Ask: does this touch data that can't be un-written, tokens that will be revoked, or a deployed artifact that will be replaced? If yes, it is a one-way door.

**Step 2 — Take the snapshot before anything else.** Export the participant rows to a staging table. Export the OAuth config to a doc. Save the Lovable build ID or tag the Git commit. The snapshot happens before you open any migration file, before you log into the OAuth provider, before you touch anything.

**Step 3 — Verify the snapshot.** Restore it to a scratch location. Check row counts against the production count you noted in Step 2. Spot-check a sample of records. If this is a config export, confirm you can reconstruct from it. If restore fails for any reason — wrong credentials, schema mismatch, export was empty — stop. Do not proceed. Fix the snapshot mechanism first.

**Step 4 — Document the way back.** Write down: where the snapshot lives (exact path or table name), the exact restore command (not paraphrased — the actual command), and the evidence of verification (row count, timestamp, who ran it). This is your rollback plan. It should be a real document another person could execute without asking you a question.

**Step 5 — Mutate.** Only now do you make the change. Keep the snapshot in place until you have confirmed the change is stable (not "seems fine" — confirmed by checking the downstream integrations still work, the counts are what you expected, and any monitoring is green).

---

## Produce the artifact

Write a rollback plan for a real or realistic change you are about to make. It must contain:

1. **Change description** — one sentence: what you are about to do and why it is a one-way door.
2. **Snapshot location** — exact path, table name, or storage location (e.g., `participants_consent_snapshot_20260620` in the staging Supabase project; `oauth-config-export-2026-06-20.json` in the team's shared drive).
3. **Restore command** — the exact command or procedure another engineer could run cold. No hand-waving.
4. **Verification evidence** — what you checked and what you saw: row count (expected vs. observed), sample record spot-check, timestamp of the verification run, who ran it.
5. **Rollback trigger** — the specific condition that would cause you to roll back rather than push forward (e.g., "if downstream incentives webhook stops receiving events within 10 minutes of token rotation").

If you are writing this for the interview context, use a concrete glue-stack scenario: consent-flag batch update for 800 GEG participants, OAuth token rotation for the CRM-to-survey-tool integration, or a Lovable build deploy that changes the screener logic.

---

## Pitfalls

**Taking the snapshot after you start.** The moment you open the migration file or log into the OAuth provider, the window for a clean snapshot has narrowed. A snapshot taken mid-change may reflect a partially-mutated state. Step zero means step zero.

**Trusting the backup schedule.** "We have nightly Supabase backups" is not a rollback plan. Nightly backups cover the whole database; restoring one to recover a 200-row consent update will take longer than you have, may be blocked by your platform's restore process, and may overwrite other legitimate changes made since midnight. Purpose-built snapshots scoped to exactly the data you are touching are faster, safer, and lower-risk.

**Skipping verification because you're in a hurry.** This is the most common pitfall. The change window is open, stakeholders are watching, and verification feels like overhead. The correct answer is: if there is no time to verify the snapshot, there is no time to run the change. A failed restore discovered during an incident is not a recoverable situation.

**Keeping the rollback plan in your head.** A rollback plan that only exists in the executor's head cannot be handed off, cannot be audited, and is subject to adrenaline degradation under incident stress. Write it down before you start. If you are too rushed to write it down, you are too rushed to make the change.

**Destroying the snapshot too early.** Keep the snapshot in place until the change has been confirmed stable — integrations verified, monitoring green, downstream systems checked. "Stable" has a time component: for a consent-flag update, you may want to wait until the next survey send confirms the flags are being respected correctly before dropping the staging table.

**Confusing a test environment snapshot with a production snapshot.** Restoring a staging-environment export will not help you recover production data. The snapshot must be taken from the environment you are about to change.

---

## Terms used

**Snapshot** — A point-in-time copy of the data, configuration, or artifact you are about to mutate, taken before the mutation and stored in a location you control. Distinct from an automated backup in that it is scoped, intentional, and timed to the specific change.

**Restore** — The act of reconstituting a snapshot into a usable state — writing it back to a table, re-importing a config, re-pointing traffic at a prior build. Restore is the only proof that a snapshot works.

**Scratch target** — A throwaway environment used to verify a restore: a temporary Supabase table, a staging OAuth app, a local database. It is discarded after verification; its only purpose is to confirm the snapshot is intact.

**One-way door** — An action whose effects cannot be cleanly reversed: revoked tokens, sent emails, overwritten data without a prior snapshot, deployed code that replaced an untagged build.

**Rollback plan** — A documented procedure for undoing a change: snapshot location, exact restore command, verification evidence, and the trigger condition that would activate it. It is a real artifact, not a mental note.

**Rollback trigger** — The specific observable condition that tells you the change has failed and rollback should begin. Without a pre-defined trigger, the decision to roll back is made under pressure, by feel, too late.

**Optimistic locking / if_sha256** — A pattern for safe writes in systems like mindex: read the current state, capture its hash, write back only if the hash still matches, to avoid clobbering concurrent changes. The same mental model applies to production data: "is the state I'm about to mutate still the state I snapshotted?"

**Idempotency** — A property of an operation: running it multiple times produces the same result as running it once. Snapshots should be idempotent (re-running the export should produce the same data); restore scripts should be idempotent (re-running the restore to scratch should not corrupt the scratch table).

---

## Going deeper

The rollback-first pattern generalizes to anything with irreversible external effects. In OAuth token rotation, the pre-rotation export is your snapshot; the rollback is re-importing the old config and re-issuing a token from it (where the provider allows). In a Lovable deployment, the prior build ID is your snapshot; rollback is pointing the CDN or routing config back at the prior artifact. In a Supabase migration, running the migration in a transaction and calling `ROLLBACK` before `COMMIT` is a live verification: if the migration fails mid-run, the database returns to its prior state automatically.

The deeper discipline this lesson is building toward is documented in Rung 7 (idempotent, guarded scripts) and Rung 8 (premortems). A rollback plan is a pre-written premortem for the specific failure mode of "the change broke something." The premortem asks "what could go wrong?" The rollback plan answers "and here is exactly what we do when it does."

For Interpret's integration estate specifically, the rollback-first habit addresses the scariest class of failure: the silent one. A consent flag overwrote by a sync job that ran without a snapshot does not announce itself. It propagates quietly into survey sends, incentive calculations, and biometric session filters until a researcher notices that participants who opted out are appearing in active panels. At that point, the question "what was the state of these 800 rows three hours ago?" has no answer without a snapshot. The rollback plan is not just a safety net — it is the only mechanism by which you can answer that question with certainty and act on the answer fast enough to matter.

Make the snapshot non-negotiable. Make the verification non-skippable. Make the rollback plan a real document. Then move.
