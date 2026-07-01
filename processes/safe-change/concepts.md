# Safe Change — Blast Radius, Reversibility & Rolling Back in a Glue Stack

Every integration in a glue stack — a webhook that fires when a participant consents, a nightly sync that writes incentive records, an OAuth token that eighteen downstream calls depend on — carries two hidden numbers every time you touch it: how far the damage spreads if you get it wrong, and how hard it is to get back to where you started. Most engineers instinctively watch the first number. The discipline in this guide is learning to watch the second one with equal intensity, because **reversibility beats blast radius: an undoable mistake is a near-miss, but an irreversible one — a leaked PII export, a sync that overwrote consent, a token rotation with no rollback — is a wound, so before any change to the integrations and data your teams depend on, ask "how do I undo this?" and don't move until the answer is real, tested, and close at hand.** The ten rungs below build that discipline from first principles up to the organizational fluency needed to make a skeptical operations leader want these controls.

```mermaid
flowchart TD
    A["Identify the change"] --> B["Score blast radius\n(how many records / integrations touched?)"]
    A --> C["Score reversibility\n(can you undo it? tested?)"]
    B --> D{"Wide AND\nirreversible?"}
    C --> D
    D -->|Yes — deadly quadrant| E["Add controls BEFORE executing:\nsnapshot · gate · two-person rule · change window"]
    D -->|No| F["Narrow + reversible:\nstage, watch metrics, proceed"]
    E --> G["Execute with approval gate\n+ audit log"]
    F --> G
    G --> H["Monitor health signals\npost-change"]
    H --> I{"Issue detected?"}
    I -->|Yes| J["Roll back — use pre-verified snapshot"]
    I -->|No| K["Advance rollout or close ticket"]
```
*The decision spine: every change passes through both axes before a single mutation runs.*

---

## Rung 1 — Beginner: The Two Axes: Blast Radius and Reversibility

**Cluster: every change carries two independent risks — how far it spreads and how hard it is to undo — and they are not the same thing.**

Blast radius is visible: it is the count of participants, integrations, downstream records, and vendor states that a change can corrupt if something goes wrong. A typo in a survey title has a blast radius of one field in one survey — you fix the typo and nobody noticed. A token rotation that silently breaks the incentives sync has a medium radius: the sync job for an entire cohort starts failing, but the token can be reissued and the missed records re-synced once you catch it. A participant-data export emailed to the wrong vendor has a small code radius — one API call, one email — but the PII is already in an inbox you don't control. People under-weight reversibility because radius is something you can count before you act, while reversibility only becomes vivid at the exact moment you need it and it isn't there.

Reversibility is the effort and possibility of returning to the state that existed before the change. It is not a binary — it lives on a spectrum from "Ctrl-Z in three seconds" to "irretrievable." The mental model that makes this actionable is a two-axis quadrant: small radius / easy to undo (a safe playground), small radius / hard to undo (dangerous despite looking minor), large radius / easy to undo (painful but survivable), large radius / hard to undo (the deadly quadrant — where careers and research programs end). Most of the craft in this guide is about dragging changes OUT of that deadly quadrant before you execute them, by shrinking the radius, manufacturing reversibility, or adding human checkpoints when you can do neither.

**Handle:** Produce a one-page worksheet that scores a real pending change on both axes — blast radius (which records, which integrations, worst-case count) and reversibility (exact undo steps, tested yes/no) — and plots it on the quadrant. Note which controls you would add if it sits in the dangerous half.

---

## Rung 2 — Beginner: One-Way Doors and Doors That Lie

**Cluster: classify each action as a one-way door (irreversible) or a two-way door (walk back through it), and learn to spot the two-way doors that are secretly one-way.**

Jeff Bezos's framing maps cleanly onto a research panel's integration estate. Deleting a participant record from the GEG database is a one-way door: the consent history, the behavioral profile, the incentive ledger — gone, and rebuilding it from scratch is not a rollback, it's a reconstruction that may never be complete. Renaming a Supabase column in a migration might look like a two-way door — just rename it back — until you realize the old name is what twelve other services were reading, and they've been silently returning nulls for the six hours since your migration ran. The danger is not the one-way doors you know about; it's the two-way doors that masquerade as reversible but aren't. A soft-delete column on a participants table looks safe — you set `deleted_at`, you can clear it — until you notice the nightly purge job hard-deletes every soft-deleted row after 48 hours and it already ran. A Lovable redeploy "rollback" restores the old frontend code, but it doesn't rollback the schema migration the new deploy ran first, so the old code now faces columns it doesn't know how to read and writes orphaned rows with missing required fields. A token "rotation" where you revoke the old token and issue a new one is one-way the moment the revocation propagates — there is no re-issuing of the original token.

The test for unmasking a lying door is to ask: "If I undo this in five minutes, is the prior state truly recoverable, or just nominally?" Nominally recoverable means a command exists but the downstream state has already propagated beyond it. Truly recoverable means you can restore the exact prior state, verify it, and have every dependent system return to its pre-change behavior. The habit is to trace the full downstream chain before trusting an undo: which webhooks already fired, which syncs already propagated, which emails already sent, which vendor records already updated. If any of those are irreversible side effects, the door is one-way regardless of what the UI says.

**Handle:** Produce a classified list of 8–10 real operations in the integration estate — each tagged one-way or two-way — with the masquerade risk explicitly noted for any that appear two-way but might not be.

---

## Rung 3 — Novice: Read Before You Write

**Cluster: never mutate blind — observe the exact scope first with dry-runs, counts, and scoped selects so the blast radius is a known number, not a guess.**

The discipline is deceptively simple: before any `DELETE`, `UPDATE`, or bulk-write script runs, you run the equivalent `SELECT` with the exact `WHERE` clause first, read the rows, count them, and confirm that the count is the number you intended. An AI-generated script that updates the consent flag for "all participants added before the cohort cutoff" is subtly dangerous when the WHERE clause the model wrote uses a timezone-naive comparison that matches 40,000 participants instead of the 40 in the current cohort. A dry-run flag on a sync tool, a `terraform plan` before `terraform apply`, a `--dry-run` on a migration — these are not optional niceties, they are the moment you learn whether your mental model of the scope matches reality. In a glue stack where the AI wrote the glue, never assume the query targets what you described; read it and verify it independently.

Scoping is the active lever you pull to keep blast radius small before you even think about rollback. Instead of running the script against the full participant table, run it against a single test cohort, or a single internal account, or yesterday's records only. If the narrow run looks correct, widen one step at a time. The count-then-act loop is your reversibility insurance: if you ran a `SELECT COUNT(*)` that returned 42 and then your `UPDATE` says "42 rows affected," you know the blast was what you expected; if it says 42,000, you know immediately and can roll back before the damage propagates. One trap: if the same buggy query produced the count, the count is wrong too — verify the selector logic independently, ideally by reading a sample of the rows by hand and confirming they are what you meant.

**Handle:** Produce a before/after capture for a real mutating operation: the COUNT result and scoped SELECT output pasted alongside the intended write, confirming that scope matches intent before any mutation runs.

---

## Rung 4 — Novice: Rollback-First: Secure the Way Back Before the Risk

**Cluster: the order of operations is sacred — snapshot, verify the snapshot, THEN mutate; the way back must exist and be tested before you take the step.**

The instinct most people carry is change-then-recover: run the migration, and if something breaks, figure out how to roll back. Rollback-first inverts this entirely. The snapshot, backup, or tagged prior state is step zero, and — critically — you verify it is actually restorable before you touch production. "Verify" means you can read it: restore the snapshot to a scratch table and confirm the row count matches the production table at the moment you took it; redeploy the tagged Lovable build to a staging environment and confirm it renders without errors; read the exported OAuth config and confirm it contains the fields the downstream integrations expect. For a bulk consent-flag update on the GEG participants table, rollback-first means: export the current consent states for the affected rows, restore that export to a scratch table, confirm it matches, THEN run the update. For a token rotation, it means: document the current token's scope and expiry, confirm there is a path to re-issue if the new token fails, THEN rotate.

The cruellest trap in operations is the un-verified backup. It sits in a bucket, it has a timestamp, it gives a false sense that recovery is possible — and then when you reach for it at 11pm under pressure, it turns out the export was empty, or the restore script references a schema version that no longer exists, or the file is in a format your tooling can't read. "A backup you haven't restored is a rumor." Rollback-first is how you manufacture two-way-ness for an operation that would otherwise be a one-way door: you don't make the action reversible, you make the recovery pre-tested and close at hand so that the door, though one-way, leads somewhere you know how to reach back through.

**Handle:** Produce a rollback plan for a real change: exactly where the snapshot lives (storage path, bucket name, database table), the exact restore command or redeploy step, and the evidence — row count, field spot-check, render test — that you verified it works before the change ran.

---

## Rung 5 — Intermediate: Staged Rollout: Canary, Percentages, and Feature Flags

**Cluster: shrink blast radius in TIME and POPULATION — expose a change to 1% first, watch, then 10/50/100, with a flag that kills it instantly.**

Staged rollout is the primary blast-radius reducer for changes you cannot make narrower in scope at the data level. A canary is the smallest possible live exposure: one internal test participant account sees the new sync behavior before anyone in the real panel does. If the canary looks clean, you advance to 1% of the cohort, then 10%, then 50%, then 100%, with a deliberate pause at each checkpoint. Feature flags are the instant off-switch: a single boolean in configuration, decoupled from deployment, that makes the old code path active again in under a minute without a redeploy, without a Lovable rebuild, without touching the database. For Interpret's estate, this looks like: roll the new incentives-payment integration to one pilot cohort while the rest of the panel continues on the existing path; if pilot participants are paid correctly, widen to the next cohort; if any step fails, flip the flag and the old path is live again immediately.

The discipline that makes staged rollout real rather than theatrical is that you advance on metrics, not on a timer or a feeling that enough time has passed. Before the rollout begins, you define the halt-gates: error rate on the sync endpoint above X percent, webhook acknowledgement rate below Y percent, incentive-record mismatch count above zero, support tickets from pilot participants above baseline. If any gate trips, you halt and roll back — you do not push to the next stage because the meeting is over or the PM is waiting. The honest tradeoff is that staging adds plumbing and costs time; it is worth it for any change whose failure would touch more than a handful of records or fire more than a handful of webhooks. For a one-row config fix in a dev environment, it is overkill and you should say so.

**Handle:** Produce a staged-rollout plan for a real integration change: the named stages (canary, 1%, 10%, 50%, 100%), the specific metric and numeric threshold that halts each gate, and the exact rollback action if a gate trips.

---

## Rung 6 — Intermediate: Watch the Right Metrics, Not the Clock

**Cluster: a rollout is only as safe as the signal you watch — the scariest outage is the silent one, so you must know what 'healthy' looks like and detect 'broken' fast.**

A canary is useless if the dashboard you are watching shows the wrong thing. "The deploy succeeded" is not a health signal — it tells you that code was installed, not that it is working. "No errors in the log" is not a health signal in a glue stack where the scariest failure mode is a sync that returns HTTP 200 and writes nothing, or an OAuth scope quietly downgraded so records for half the panel silently stop flowing. True health signals for an integration look like: did the sync job complete and did the row count in the destination table grow by the expected amount? Did the webhooks for this cohort fire and get ACKed within the expected window? Is the queue of pending operations draining, or is it growing? Did a spot-check of three participant records end-to-end show the correct data at every stop? These are data-flow signals, not deployment signals, and they require you to know what normal looks like before the change so you can recognize abnormal after it.

Baselines matter enormously. You cannot detect "queue is growing too slowly" if you have never measured the normal drain rate. You cannot detect "sync wrote fewer rows than expected" if you have never established what expected is. The most powerful safeguard at this rung is a synthetic canary participant: an internal test account that flows through the entire integration estate on a fixed schedule — say, every fifteen minutes — and alerts if it stalls anywhere. This turns detection time into a known, bounded number rather than "however long until a researcher notices something is missing." Detection time is part of blast radius: a silent failure running undetected for a week has multiplied its damage by the number of participants and records that passed through the broken path during that week. Catching the same failure in five minutes is a near-miss. Same bug, two completely different outcomes.

**Handle:** Produce a "health signals" list for one real integration: the 3–5 specific signals that prove it is truly working, what normal looks like for each (baseline), where each signal is observed, and what the alert threshold is.

---

## Rung 7 — Advanced: Guarded, Idempotent Scripts and the Force-Push Class

**Cluster: write changes that are safe to re-run and hard to misfire — guards, idempotency, confirmation prompts — and treat the destroy/replace/force class as a different animal.**

Idempotency means running the script a second time produces the same result as running it once — no participant is paid twice, no consent record is double-toggled, no duplicate row is created. An idempotency key is usually an external ID or a unique constraint: "only insert this incentive record if no record with this participant ID and this cohort ID already exists." Guards are the script's own self-defense: it checks the environment before acting (`if ENV != 'production': abort`), it counts the rows it is about to affect and aborts if the count exceeds a threshold (`if affected > 100: abort and print count`), and it requires a typed confirmation before the mutation runs (`type 'UPDATE 42 PARTICIPANTS' to continue`). AI-generated glue code is often neither idempotent nor guarded — it was optimized for correctness on the first run in a clean environment, not for safety under pressure in a messy one. Hardening it is the job, not a nice-to-have.

The force-push class is a separate animal that deserves its own reflex. Any command that contains the words `force`, `destroy`, `replace`, `truncate`, `cascade`, `purge`, or `--no-confirm` is in this class. `git push --force` overwrites the remote branch history; `git push --force-with-lease` first checks that nobody else moved the branch since you last fetched — use the lease. A Terraform or migration plan that shows `destroy` or `replace` next to a database resource is not updating the database; it is silently recreating it empty before repopulating it, and if the repopulation step fails you have an empty database. A `DROP TABLE` with `CASCADE` will silently delete every foreign-key-dependent row across every related table. The reflex is: stop, re-read the full plan, highlight every instance of the danger words, trace what each one actually touches, and do not proceed until you can explain to a second person exactly what will be destroyed.

**Handle:** Produce a hardened version of a real (or representative AI-generated) script: add a guard that checks the environment, an idempotency check, an affected-row-count abort threshold, and a typed-confirmation gate. Show the before and after.

---

## Rung 8 — Advanced: Premortems, Change Windows, and the Two-Person Rule

**Cluster: for wide-and-irreversible operations, add human process — imagine the failure before it happens, pick a low-stakes time, and require a second pair of eyes.**

A premortem is a five-minute exercise you run before a high-radius change: assume it has already failed catastrophically, and write down how. Not "what could go wrong" in the abstract — "it is 9am tomorrow, the sync is broken, participants are not being paid, the research team is blocked; what specifically went wrong and why?" This surfaces the masquerade door you hadn't considered, the missing backup, the alert that wasn't configured, while all of those things are still cheap to fix. It also forces you to name the exact blast radius ("two thousand participants in the current payout run") and the exact recovery time ("four hours to restore from last night's snapshot and re-run the sync manually") — numbers that make the risk concrete and the mitigation proportional. Change windows are the temporal equivalent: you do not rotate the payments integration token at 5pm on a Friday before a panel payout run because the people who can respond are about to leave, the participants who are about to be paid will not be, and the vendor's support line is closed. You do it Tuesday morning when the team is awake, the payout run is two days away, and recovery time is available.

The two-person rule is the human analog of `--force-with-lease`: any operation that is both wide in radius and hard to undo requires a second person to read the exact command or migration plan before it runs. Not a description of what you're doing — the literal command, the literal plan output, the literal export that will be deleted. A second person catches the typo in the WHERE clause that you have been staring at so long you can't see it anymore. The honest calibration: this is friction, and it is worth reserving for the deadly quadrant. Applying it to every change breeds resentment and shadow workarounds, which is worse than no rule at all. The credibility of the two-person rule comes from its proportionality — the team trusts it because they know it only appears when the stakes truly justify it.

**Handle:** Produce a premortem document for a real high-radius change: the catastrophic failure story (specific, not generic), the gaps it revealed, the mitigations added, the change-window selection with reasoning, and the name of the second reviewer.

---

## Rung 9 — Expert: Controls Wired Into the Tools: The Human-Approval Gate

**Cluster: the safe path must be the DEFAULT, not a discipline you remember — bake least-privilege, approval gates, and audit logging into the tooling itself.**

Discipline doesn't scale and tired people skip steps. The durable move — the one that survives a bad week, a new team member, and a 2am incident — is to make the unsafe action impossible by default without removing the ability to do it when justified. This is the PanelOps thesis: an agent or script is provisioned with least-privilege OAuth scopes (read-only on participant records unless the specific workflow requires write; no access to the biometric store unless the task is biometric-related), and any action that is participant-facing or destructive hits a human-approval gate before it executes. The gate shows the approver the full payload — "this will update the consent flag for 847 participants in cohort Q3-2025 from `opted-in` to `opted-out`; here are 5 sample rows" — and requires a deliberate approval before the write runs. Every action, approved or declined, lands in an append-only audit log with the actor, the timestamp, the payload, and the outcome. The agent can draft the consent update; a human approves before it writes.

This rung is the synthesis of the whole ladder, and the design becomes clear when you see it that way. The approval gate operationalizes read-before-write (the gate computes and shows the count before the approver decides), rollback-first (the gate can require confirmation that a snapshot exists), the two-person rule (the gate IS the second person, always, without relying on anyone remembering), and metrics (the audit log is the detection trail that tells you what ran, when, and what it changed). The design skill is in calibration: gate the dangerous 5% of actions (bulk writes, destructive operations, PII exports, participant-facing changes) and let the safe 95% flow without friction. An approval gate on every read query is theater, not safety, and it will be bypassed. An approval gate on every bulk mutation is the line between a near-miss and a wound.

**Handle:** Produce a design sketch of an approval gate for one real action in the integration estate: what information it shows the approver (count, sample rows, diff), what it logs (actor, timestamp, payload, decision), what it blocks by default and how it is unlocked, and what the audit trail looks like for a declined action.

---

## Rung 10 — Master: Selling Calibrated Friction to a Skeptical Leader

**Cluster: a safety culture only survives if its owner believes the friction makes the team FASTER, not slower — you must defend it in her language: fewer fires, owned breakage, un-break-able systems.**

The highest skill in this discipline is not the technical execution — it is making a non-technical operations leader want the controls. The pitch is not "this is the responsible engineering practice." It is: the friction is calibrated, which means it is heaviest exactly where the danger lives (wide-radius, irreversible, participant PII) and invisible everywhere else, so the team moves faster overall because they are not spending every other Friday cleaning up a sync that silently corrupted three thousand incentive records and needs to be re-run manually. Translate each rung into an outcome she owns: read-before-write means no researcher discovers a bulk update hit the wrong cohort a week later; rollback-first means the recovery from a bad token rotation takes twenty minutes instead of a full weekend; staged rollout means a payment-integration bug affects twelve pilot participants, not twelve hundred; the approval gate means her audit trail is complete and clean when the next compliance review arrives. The one sentence she must believe is: "I won't make your integrations and your data my mess — I build for reliability, I change safely, and when something breaks I own it and make it un-break-able."

The objection you will hear is "this sounds slow." The velocity argument is the answer: teams that skip these controls are not faster, they are fast until the first irreversible mistake, and then they are very, very slow — for days, for weeks, sometimes permanently if the data can't be recovered. The concrete near-miss story is your best tool: walk through a real (or structurally real) scenario where the controls turned what would have been a catastrophic leak or a corrupted panel into a ten-minute rollback and a post-mortem, not a client call and a breach notification. Then right-size honestly: over-applying gates breeds shadow workarounds, which is the worst outcome because the controls are bypassed exactly when the stakes are highest. Your credibility as the person who owns this comes entirely from proportionality — the team and the leader trust the system because it asks for a second signature only when the second signature genuinely matters.

**Handle:** Produce a one-page pitch to the skeptical operations leader: a table mapping each control (read-before-write, rollback-first, staged rollout, approval gate, audit log) to the specific business risk it removes, written in plain operational English — no jargon, no acronyms — with the velocity argument stated explicitly and the calibration principle closing it.
