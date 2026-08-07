# Engineering Safely: Debugging at Staff Level

> When a dangerous operation has already gone wrong — the ordered moves for figuring out what you touched, cutting the search space, cornering the classic nightmares, and knowing the moment to stop root-causing and stabilize instead.

Everything in [the concepts ladder](./concepts.md) is about *not* getting here. This page is about the moment you're here anyway — the `DELETE` that hit more rows than you thought, the migration stuck at row three million, the rollback that made things worse, the config push that took out a region. Debugging in this domain has a distinct flavor: the "bug" is usually a *scope or reversibility error you already committed*, the clock is running against ongoing harm, and the very tools you'd reach for to investigate can widen the blast radius if you fumble them. Staff-level here means a specific ordering — stop the bleeding, preserve the evidence, then find the cause — and the judgment to know which phase you're in.

## How this layer fails

The characteristic failure modes of dangerous-operations work are not random; they cluster:

- **Scope errors** — the operation touched *more* than intended. The `UPDATE` that forgot its `WHERE`, the `DELETE` whose filter was subtly wrong, the `rm` with a stray space, the config pushed to prod instead of staging. The logic was often fine; the *reach* was wrong. These are the single most common catastrophe in the domain.
- **Reversibility surprises** — the door you thought was two-way turned out to be one-way. The "soft delete" with a zero retention window, the rollback that orphaned data written under the new code, the flag flip that couldn't flip back because the off-path had rotted.
- **Partial-completion states** — a long-running operation died halfway. A backfill stopped at row three million, a batched migration committed some batches and not others, a multi-step script interrupted between steps two and three. Now the system is in a shape *neither* the old nor the new code fully expects.
- **Wrong-environment execution** — the right command against the wrong target. Prod credentials in a shell you thought was staging; a script whose default target was production.
- **Rollout-gate failures** — the staged rollout advanced when it shouldn't have. A canary nobody watched, a timer-based ramp that hit 100% while error rates were already climbing, a halt threshold no one had defined.
- **Verification illusions** — the safety net was never real. The backup that had never been test-restored and turns out corrupt; the dry-run that was run but not *read*; the "success" that measured that the command *ran*, not that it did the *right thing*.

Naming which cluster you're in is most of the diagnosis. A scope error and a partial-completion state call for opposite first moves — one wants you to stop and assess reach, the other wants you to decide whether to finish or reverse.

## The triage sequence — the first fifteen minutes

Order matters here more than in ordinary debugging, because ongoing harm and evidence destruction are both on the clock.

**First: stop the bleeding — but only if stopping is itself safe.** Is the damage *still spreading*? A backfill still running, a bad deploy still rolling, a script still looping — halt it. This is the kill switch, the flag flip, the rollout pause. The subtlety that separates staff from panic: *halting a partial operation can itself be dangerous*. Killing a migration mid-batch may leave a worse state than letting the current batch commit. So the first question is not "how do I stop it?" but "is the system safer with this stopped, mid-flight, or completed?" — and sometimes the answer is *let this batch finish, then stop*.

**Second: freeze the evidence before you touch anything.** The instinct to immediately "fix" is how you destroy the very information that tells you what happened. Before any remediation, capture the state: what the audit log / command history / migration ledger shows, current row counts, the exact command that ran, the timestamps. You are about to change things; snapshot *now* so you can tell "what the mistake did" apart from "what my fix did." A copy of the damaged table beats a heroic memory of what it looked like.

**Third: establish the true blast radius.** *Now* you find out how far it actually reached — which is almost never your first guess. Run the read: `SELECT COUNT(*)` of the affected set, diff current state against your frozen snapshot or last backup, check whether downstream systems (caches, search indexes, replicas, other services) have already consumed the bad state. You are answering the two-axes question in reverse: how *wide* did this go, and how *reversible* is it from here?

**Fourth: only now, decide mitigate vs. root-cause.** With bleeding stopped, evidence frozen, and radius known, you make the call the rest of this page is about — stabilize first, or dig for cause first. The order is deliberate: you look at *spread* before *cause* because spread is time-sensitive and cause is not. A root cause found while data is still corrupting is a root cause found too late.

Why this order and not "find the bug first"? Because in this domain the harm is often *ongoing* and the evidence is *perishable*. Ordinary debugging can afford to understand before acting; here, understanding-first can mean more rows lost while you theorize, or a fix that erases the fingerprints. Contain, preserve, measure, *then* explain.

## Localizing the fault — cutting the search space

The domain-specific question is rarely "which line of code is wrong" — it's *what got touched, and when did it go wrong*. Bisection strategies that work here:

- **Bisect by time, using the audit trail.** The command log, migration ledger, deploy history, and `git reflog` are timelines. Find the last-known-good moment and the first-known-bad, and the culprit operation lives between them. Half the incidents in this domain are solved by lining up "what changed" against "when the metrics turned" and reading off the overlap.
- **Bisect the affected set by attribute.** When a scope error hit "too much," don't inspect rows one by one — partition. Is the damage confined to one tenant, one region, one date range, one cohort? Each `SELECT ... GROUP BY` that shows the damage clustering in one dimension halves your search and often reveals the faulty filter directly (the damage clusters exactly where the wrong `WHERE` reached).
- **Bisect old-shape vs. new-shape for partial completions.** A half-done migration splits your data into "already converted" and "not yet." Count each. The boundary between them *is* the point of interruption, and comparing a converted row to an unconverted one tells you whether the conversion logic itself was correct before you decide to resume or reverse.
- **Bisect the rollout stages.** If a staged change went bad, which stage introduced it? The change was healthy at 1% and sick at 50% points at a load- or scale-dependent fault; sick from the very first canary points at a straightforward logic error. The ramp is a built-in bisection you already ran — read it.
- **Bisect code vs. data.** A perennial fork: is the *behavior* wrong (code) or is the *stored state* wrong (data)? Redeploy the old code against a copy and see if the symptom persists. If old code on bad data still misbehaves, the damage is in the data and no code rollback will save you — which is exactly the distinction [L05](./lessons/L05-backups-snapshots-rollback-first.md) warns you to make *before* you promise "we'll just roll back."

## The hard bugs

The nightmares of this domain — the ones that eat hours and reputations — and how a staff engineer corners each.

**The rollback that corrupts.** You roll the code back to stop an incident and things get *worse*, because the new code wrote data in a shape the old code can't read, so the "clean undo" orphans or misreads everything written in between. *Cornering it:* before rolling back, ask "what did the new regime *write*, and can the old regime survive it?" If the answer is uncertain, a code rollback with a *data* fence — quarantining or shimming the new-shape data rather than exposing it to old code — beats a blind revert. The tell is a symptom that *appears* only after the rollback; that's the rollback introducing new damage, not revealing old.

**The half-migrated table (partial completion).** The backfill died at row three million; part of the table is new-shape, part old, and every query now hits a mix. *Cornering it:* find the exact boundary by attribute (the batch cursor, the max converted id), decide *resume or reverse* based on whether the conversion logic itself is trustworthy, and — the staff move — only resume if the backfill is *idempotent*, so re-running the boundary batch can't double-apply. If it isn't idempotent, you cannot safely resume, and reversal from backup becomes the path.

**The corrupt or absent backup discovered mid-incident.** You reach for the way back and find the backup is empty, stale, or points at the wrong thing — because no one ever test-restored it. *Cornering it:* this is why the rehearsal in [L05](./lessons/L05-backups-snapshots-rollback-first.md) is non-negotiable, but *in* the incident: stop treating the backup as trusted, verify what it actually contains against your frozen snapshot before you restore *onto* live data, and never restore a backup you haven't just inspected — an unverified restore can overwrite recoverable good data with confirmed-bad backup data.

**The wrong-environment ghost.** The symptoms make no sense against the environment you *think* you're in — because the command ran somewhere else. Prod data changed while you were "testing in staging." *Cornering it:* when reality and your mental model of the target diverge, suspect the target itself before the logic. Check *which* environment the credentials, connection string, and context actually pointed at, not which one you believe you were in. This bug hides because you keep debugging the innocent environment.

**The silent downstream propagation.** You fixed the source of truth, but the bad state already flowed into caches, search indexes, read replicas, exported reports, or another team's copy — and it keeps resurfacing because those weren't in your blast-radius map. *Cornering it:* enumerate every consumer of the affected data *as part of establishing blast radius*, not after the third recurrence. The recurring symptom that returns after you "fixed it" is the signature of an un-invalidated downstream copy.

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The dry-run was clean, so scope wasn't the problem."** The dry-run may have been *run* but not *read*, or it ran against a slightly different snapshot than the real command a moment later. A clean preview nobody studied is not evidence of correct scope — it's theater. Re-derive the actual reach from the audit log, not from the fact that a preview existed.
- **"The deploy is the obvious culprit because the timing lines up."** Timing correlation is seductive and often right — but in this domain a *data* problem written days ago can surface the instant a deploy makes the system finally read that data. Confirm code-vs-data (old code on the current data) before you pin it on the deploy and roll back something innocent.
- **"Rolling back fixed it, so the code was the cause."** Sometimes the rollback *masks* the symptom (the new code path stopped running) while the *data* it corrupted sits there waiting. Symptom gone is not cause found. Verify the stored state is actually clean, not just that the loud error stopped.
- **"Success — the command exited zero."** Exit code and "the migration ran" measure that the operation *completed*, not that it did the *right thing*. A backfill that ran perfectly and computed the wrong value reports success all the way down. Verify the *outcome* against an independent expectation, not the process.
- **"It only broke at 50%, so it's a scaling/infra issue."** Maybe — but a rollout that's healthy small and sick large can also be a plain logic bug that only *some* cohort triggers, and your small slice happened to exclude them. Check whether the failing population shares an attribute before you go hunting capacity limits.

## When to stop debugging

The hardest staff judgment in this domain is knowing that *root-causing is a luxury paid for with time you may not have while harm is ongoing.* The rule of thumb: **if damage is still spreading or still reversible-but-slipping-away, mitigate first and understand later.** You stop root-causing and stabilize when:

- The blast radius is still *growing* — every minute of investigation is more rows, more users, more irreversibility. Halt or roll back now; the post-mortem can find the cause tomorrow from the evidence you froze.
- The way back is *closing* — a backup window is about to age out, a retention clock is ticking, replicas are about to overwrite the last good copy. Preserve the recovery path *before* it's gone; a root cause is worthless if the data to restore is not.
- You're *guessing under pressure* — three plausible theories, no clean way to test them fast, and the safe fallback (flag off, roll back to known-good, restore from verified backup) is available. Take the known-good state; a confident human theorizing on a live incident is the most dangerous entity in the room, exactly as [L09](./lessons/L09-premortems-change-windows-two-person-rule.md) warns.

Mitigate-first does *not* mean evidence-blind. The staff engineer stabilizes *while preserving the ability to understand later*: snapshot the damaged state before restoring over it, keep the exact commands and timestamps, copy the corrupted table rather than fixing it in place, and note what you changed during remediation so the post-incident review can separate "the mistake" from "the response." You stabilize the system and *freeze* the crime scene in the same motion. And you invoke the two-person rule *hardest* here — the recovery operation is itself often a wide-and-irreversible action performed by a stressed human, which is precisely when a second set of eyes on the target, the scope, and the restore source earns its keep.

The exit test: you keep root-causing only while the system is *stable and the evidence is safe*. The moment either is at risk, you switch to stabilize-and-preserve, and you go back to understanding once the bleeding has stopped.

## See also

- [Tools](./tools.md) — the instruments that prevent, and help investigate, these failures
- [Concepts ladder](./concepts.md) — the ten rungs on blast radius and reversibility
- [../incident-response/_index.md](../incident-response/_index.md) — the broader incident-management discipline this feeds into
- [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) — reliability practice and blameless post-mortems
- [../database-migrations-schema-evolution/_index.md](../database-migrations-schema-evolution/_index.md) — cornering the half-migrated-table class in depth
