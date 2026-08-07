# Data Custody — Rubric

Ten levels, matched to the ten rungs. Each names what you can do **unaided**, what you **cannot yet** do, and the **behavioural observable** — the thing someone watching you work would actually see. Custody is judged by behaviour under pressure, not by what you can recite, so the observables matter more than the knowledge claims.

Map: [_index.md](./_index.md) · concepts: [concepts.md](./concepts.md) · vocabulary: [dictionary.md](./dictionary.md) · tooling: [tools.md](./tools.md) · failure modes: [debug.md](./debug.md).

> This rubric assesses engineering practice, not legal competence. Nothing here qualifies you to make a legal determination — that stays with counsel.

---

## Level 1 — Access-aware
**Unaided:** You can state whose data you are holding and why you have access to it. You do not browse production out of curiosity, and you can explain why "I have access" is not the same as "I am trusted."
**Not yet:** You take the safe path when it is pointed out to you, not because you spotted the risk yourself. You would not notice an unsafe operation in someone else's plan.
**Observable:** Asked why you ran a query against production, you can name the task it served. You have never screenshotted a real record into chat.
**Rung:** [L01](./lessons/L01-custody-is-earned-not-granted.md)

## Level 2 — Copies, never moves
**Unaided:** You structure data-moving work as copy → verify → remove, with the removal as a separate later step. You retain the source until the destination is proven, and you know that "the job succeeded" is not proof.
**Not yet:** Your verification is shallow — a row count and a glance. You would miss a silently-failed type coercion showing up as a newly-null column.
**Observable:** There is a retained source snapshot and a verification output in the ticket before anything is deleted. You have said out loud, at least once, "let's leave the old table for a week."
**Rung:** [L02](./lessons/L02-never-destroy-the-source.md)

## Level 3 — Reversible by default
**Unaided:** You write the undo before the do and can answer "if this is wrong in an hour, what exactly do I run?" with a command, not a plan to figure it out. You use soft delete, explicit transaction boundaries, and pre-change row snapshots as routine.
**Not yet:** You rely on backups you have not personally restored. You have not timed a recovery.
**Observable:** Rollback commands appear in your tickets before execution. You pause between a write and its commit to check the affected count.
**Rung:** [L03](./lessons/L03-every-operation-is-reversible.md)

## Level 4 — Blast-radius conscious
**Unaided:** You count before you delete, `LIMIT` before you scan, run against 1% before 100%, and batch with a throttle and a stop condition. You request the narrowest credential the task needs and give it back.
**Not yet:** You manage blast radius in your own work but do not yet design systems so that *other people's* mistakes are bounded.
**Observable:** Your destructive work leaves a trail of counts at each escalation step. You have declined a standing production credential in favour of a scoped, time-bounded one.
**Rung:** [L04](./lessons/L04-manage-blast-radius.md)

## Level 5 — Principled, with proof
**Unaided:** You can state the full principle set — least data, provenance, minimisation, no silent mutation, attributable action, retention and deletion, lawful basis, encryption including temporary copies, third-party custody, deletion that survives the architecture — and pair each with the artifact that proves it. You correctly distinguish pseudonymisation from anonymisation and do not claim masking removes GDPR scope.
**Not yet:** You hold the principles personally but have not made them checkable for anyone else.
**Observable:** You push back on a `SELECT *` against a sensitive table and offer the column list instead. You ask "what is the lawful basis for this use?" before building the analytics query.
**Rung:** [L05](./lessons/L05-completing-the-list.md)

## Level 6 — Custodian in motion
**Unaided:** You run a cross-system move that leaves a movement record: counts with variances explained by named rules, checksums, aggregate and null-rate comparison, referential integrity re-checked, every temporary copy inventoried and confirmed destroyed. You verify during the move as well as after it.
**Not yet:** Your reconciliation is partly manual and would not hold at ten times the volume.
**Observable:** After a migration you can point at a document, not a memory, that says what moved and where every copy went. No orphan dump files exist on your machine.
**Rung:** [L06](./lessons/L06-chain-of-custody-in-motion.md)

## Level 7 — Trusted with the keys
**Unaided:** You treat credentials as sensitive data in their own right — scoped, checked out, expiring, never at rest on a laptop. You rotate on a schedule and have timed it. On a leak you rotate first and clean history second, and you know that scrubbing git history invalidates nothing.
**Not yet:** You handle your own secret hygiene well but have not yet built the organisational rotation routine or the scanning pipeline.
**Observable:** You are the person who says "rotate it now, we'll deal with the commit after." Your shell history and `.env` files contain no production credentials.
**Rung:** [L07](./lessons/L07-secret-custody.md)

## Level 8 — Ends the prod-copy habit
**Unaided:** You can prove, with a query rather than a belief, whether a lower environment holds real personal data — and you drive it to a state where it does not. You choose correctly between masking, tokenisation, subsetting and synthetic generation for a given use, and you treat subsetting as a required minimisation control rather than an optimisation. You hunt shadow data in logs, analytics tables and backups.
**Not yet:** You can fix the environments in front of you; you have not yet made "no unmasked production data leaves the boundary" an enforced property of the pipeline.
**Observable:** You have personally killed a staging refresh that copied production raw, and replaced it with something usable. You ask "what's in the logs?" during design, not after.
**Rung:** [L08](./lessons/L08-non-production-data.md)

## Level 9 — Discloses under pressure
**Unaided:** You recognise the moment you have exceeded your custody, including the quiet versions. You contain without destroying evidence, and you disclose immediately to a named person — before you fully understand it, before you have a fix, and knowing that notification clocks may already be running and the operative rule is the shortest applicable deadline.
**Not yet:** You behave correctly in an incident but have not yet built the conditions that make *other* people report early.
**Observable:** You have told someone about your own mistake within the hour, in writing, with no minimising language. You did not "just quietly fix it first."
**Rung:** [L09](./lessons/L09-when-it-goes-wrong.md)

## Level 10 — Sets the standard
**Unaided:** You write a team's custody principles in checkable form, move as many as possible into automation (secret scanning, non-prod sensitivity scans, migrations gated on a rollback file, expiring credentials), and run the pre-flight review before anyone is handed production credentials — with a recorded decision. You teach reflexes by performing them visibly, especially when inconvenient. You hold the line when delivery pressure argues for the shortcut, and you do it with a concrete safer alternative and an honest cost rather than a refusal.
**Not yet:** Nothing at this level is finished — the culture decays without maintenance, and the observable is whether it survives your absence.
**Observable:** Someone else on the team catches an unsafe operation using a checklist you wrote. A junior who has never been coached by you directly still counts before deleting. You have said "not today" in a room where it cost you something, and you were still the person they handed the credential to next quarter.
**Rung:** [L10](./lessons/L10-building-a-custody-culture.md)

---

**How to use this.** Self-assess honestly at the level where the *observable* is true of your last three months, not the level whose description you agree with. The gap between "I know I should write the undo first" and "my last three tickets contain undo commands" is the entire subject of this guide. Related standards of practice: [engineering-safely](../engineering-safely/_index.md), [risk-management](../risk-management/_index.md), [incident-response](../incident-response/_index.md).
