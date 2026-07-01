# Backups, Snapshots, and Rollback-First Thinking

> **The sentence that precedes most prolonged self-inflicted outages**: "We'll figure out rollback if we need it."

**Tier:** Intermediate  ·  **Lesson handle:** A written rollback plan — made *before* the risky operation — specifying the exact backup or snapshot, how you'd verify it, the precise rollback steps, whether rollback restores behavior or data or both, what happens to writes made during the window, and the one condition that makes rollback genuinely impossible.

---

## Intuition

Imagine a trapeze artist working without a safety net. Not because they forgot it — they're experienced, they know the routine cold, they've hit this catch a thousand times. They skip the net because rigging it takes fifteen minutes and the performance starts in twelve. They'll be fine.

Now imagine the same artist, same act, same confidence — but this time someone spent those fifteen minutes rigging the net, then tugged every attachment point, bounced a sandbag off it twice, and watched it hold. The artist's skill hasn't changed. The routine hasn't changed. But one crucial thing is different: the cost of being wrong has been explicitly bounded. If they miss, the outcome is "embarrassing tumble" instead of "catastrophic injury." They haven't made the trick easier. They've made the failure survivable.

The net is not an afterthought. It is an artifact that someone built, tested, and confirmed is actually there before the leap happened. A net that has never been tested is not a safety measure — it is a belief. And beliefs get tested at the worst possible moment.

This is the whole lesson. Rollback-first thinking is the discipline of rigging the net — and tugging it — before you do the risky thing, not after it goes wrong.

When engineers skip this, they aren't being careless exactly. They're optimistic. They believe the operation will succeed (it usually does), so the rollback plan feels like overhead for an event that won't occur. But the specific feature of dangerous operations is that they are dangerous precisely because they can go wrong in ways you didn't fully anticipate. The day you need a rollback is not a day when you have spare time to construct one. It is a day when users are down, your manager is in the Slack channel, and your hands are shaking slightly. That is the worst possible moment to discover you don't actually have a net, or that the one you have has a hole in it.

---

## What's actually happening

### The rollback-first question

Before any state-changing operation that is hard to reverse, there is one question to ask — out loud, in writing, before the first command runs:

**"If this goes wrong, exactly how do I undo it, and have I confirmed that path works?"**

If you can answer that question with a crisp, specific, tested plan — two-sentence version, no hand-waving — you may proceed. If you can't, building the answer is the first work. Not the migration. Not the deploy. Not the config push. The rollback plan.

This inverts the usual order of operations. Most engineers think: do the thing, and if it breaks, figure out how to fix it. Rollback-first thinking says: figure out how to fix it first, confirm that path is real, then do the thing.

This is not timidity. Experienced engineers move fast *because* they've built this reflex. They spend a few minutes pre-flight and then execute with confidence. The alternative — rushing in and constructing a rollback under fire — is almost always slower in total clock time and orders of magnitude more stressful.

### Backups sized to the operation

"We have nightly backups" is a statement about your *general* backup posture. It is not a rollback plan for a specific dangerous operation you are about to run. Those are different things.

A rollback plan requires a backup or snapshot that is:

1. **Taken immediately before** the operation, so it captures the exact pre-change state without any of the ambiguity that accumulates over hours.
2. **Scoped to what actually changes.** A full-database snapshot works, but for a bulk update to one table, a `CREATE TABLE orders_backup AS SELECT * FROM orders` is cheaper, faster, and often more useful because it is precisely the thing you are about to touch.
3. **Verified** — more on this below.

The right artifact depends on what you are doing:

- Running a migration against a production database? Take a database snapshot or a logical dump of the affected tables before you run any DDL. Not the night before. Now.
- Deploying new code? Tag the current commit before you deploy. A tag is one-way cheap insurance and takes about three seconds.
- Pushing a config change to a service? Save a copy of the running config before you overwrite it. A timestamped file, a copy in a config version field, a comment in a PR — anything that lets you retrieve the prior state with certainty.
- Running a bulk `UPDATE` or `DELETE`? The pattern `CREATE TABLE target_backup AS SELECT * FROM target WHERE <your condition>` is a minute of work and becomes incredibly valuable if you need it.
- Applying Terraform or infrastructure changes? Review `terraform plan` and make a note of what is being destroyed or replaced, not just created. Your state file is also a form of snapshot — know where it is.

The theme is: the backup should be *obvious* to restore from. It should have a name that is unambiguous. It should be in a location you can access under stress. "The nightly backup on the backup server" is fine for recovery from physical disaster. It is not fine for rolling back a migration you ran at 2 PM on a Tuesday, because that backup is from midnight, does not include twelve hours of production writes, and may require access/credentials you do not have memorized.

### The verification truth

Here is the thing that most teams learn the hard way exactly once, and never forget:

**An unverified backup is a guess.**

You believe the backup exists. You believe it is complete. You believe it contains the right data. You believe it can be restored. All of those beliefs may be correct. But if you have never actually restored from it, they are beliefs, not knowledge.

Backups fail in quiet ways. The backup job runs but writes to a disk that is 99% full and silently truncates. The dump completes but the target database was in a degraded state and the dump is internally inconsistent. The snapshot was taken at the table level but foreign key constraints reference a second table that was not included. The restore procedure works on staging but fails on production because of a permission configuration that differs between environments. The backup is in a region that you cannot access from the location where you would actually run a restore.

None of these failures announce themselves. They wait. They wait until the moment you type the restore command and discover that the net has a hole in it.

The standard that actually protects you is: **a backup you have test-restored at least once is a verified backup; everything else is faith**. For recurring operations — weekly migrations, monthly config deployments — the test-restore is something you build into your runbook once and then you know it works. For one-off operations, you test-restore into a staging environment before you run the dangerous thing in production. You verify the row count. You verify a sample of records. You verify the schema. You do this before you need it.

This is not paranoia. It is the minimum professional standard. The cost of a test-restore is measured in minutes. The cost of discovering a corrupt backup under production pressure is measured in hours of downtime and, sometimes, in data that is permanently gone.

### Two flavors of rollback that people conflate

When engineers say "we can roll back," they almost always mean one specific thing: redeploy the prior version of the code. This is usually fast, reliable, and well-understood. Most deployment systems have a button for it. It takes a few minutes at most. It is genuinely easy.

The problem is that "roll back" can mean two completely different things, and conflating them is dangerous:

**Rollback of behavior** means redeploying the old code so the system acts the way it used to act. This is the easy one.

**Rollback of data** means restoring the database, the file store, the queue, the cache — the state — to what it was before the operation. This is frequently hard, sometimes impossible, and almost never as quick as redeploying code.

These two operations are independent and they interact. Redeploying old code does not undo anything that was written to the database. The database has the new shape (or the new records, or the deleted rows) whether you are running old code or new code.

This creates a specific trap. An engineer runs a migration that adds a new non-nullable column to a table and backfills it with a computed value. The deploy goes out. Within minutes, new writes are landing in the new schema. Two hours later, monitoring surfaces a subtle correctness bug — the backfill logic was wrong, and some percentage of the computed values are incorrect. The engineer thinks: easy, roll back the code.

But rolling back the code does not undo the migration. The column is still there. The old code does not know what to do with it — it was written before the column existed. At best, the old code ignores the column and continues working (this requires the column to be backward-compatible, which requires the column to be nullable or have a safe default). At worst, the old code errors on encountering unexpected schema.

And the data written under the new code — two hours of production writes — is now in a format the old code may not be able to read at all. Even if you restore the database to the pre-migration snapshot, you lose those two hours of production writes. You cannot have both: clean pre-migration state, and the writes that happened after the migration.

This is the **gap problem**. The gap is the period between "operation ran" and "rollback executed." Everything that happened in that gap — orders placed, accounts created, messages sent, records updated — is at risk when you roll back data. There is no elegant solution to the gap problem; there is only being honest about it in advance, so that when you have to make the call, you know exactly what you are trading away.

A complete rollback plan always answers three questions:

1. Roll back **what** — code, data, or both?
2. What are the **exact steps**, in order?
3. What happens to **writes made during the gap**, and is that acceptable?

### RPO and RTO: qualitative intuition

Two terms come up in any serious conversation about rollback and recovery.

**RPO — Recovery Point Objective** — is the maximum amount of data loss you can tolerate. If your RPO is "zero," you need a backup strategy that captures every committed write, which typically means streaming replication or continuous WAL shipping, not daily snapshots. If your RPO is "four hours," a six-hour-old backup is already out of bounds. RPO answers: *how fresh does my backup need to be?*

**RTO — Recovery Time Objective** — is the maximum amount of time you can tolerate being in a broken or degraded state. If your RTO is "twenty minutes," a restore procedure that takes three hours is not a rollback plan — it is a fantasy. RTO answers: *how fast does my rollback need to execute?*

You do not need to have formally calculated your RPO and RTO to use these concepts. The useful practice is to ask: if I execute this rollback, how much data will I lose (is that acceptable?), and how long will it take (is that acceptable?). If either answer is "more than we can accept," the rollback plan is incomplete — either the backup is too stale, or the restore procedure is too slow, or both.

Point-in-time recovery (PITR) is a capability offered by most managed database services that lets you restore to any specific moment within a retention window rather than just the most recent snapshot. It does not make rollback free — restoring to a point in time still takes real time, and everything after that point is lost — but it gives you precision that a snapshot-only strategy cannot. Knowing whether PITR is available and what the retention window is (one day? seven days? thirty days?) is part of knowing your rollback options honestly.

### When rollback is genuinely impossible

Sometimes you work through the rollback-first checklist and arrive at an honest answer: there is no viable rollback path. The operation, once started, cannot be undone without data loss that exceeds your RPO, or without a restore time that exceeds your RTO, or without some other constraint that makes "roll back" a word rather than a plan.

This is important information. It does not mean you cannot do the operation. It means the operation is a **one-way door** — as discussed in Rung 3 — and it should be treated with the ceremony that one-way doors require: heavier review, a smaller initial rollout, explicit acknowledgment from stakeholders that no rollback is available, and possibly a change window chosen to minimize the blast radius of a problem.

The reclassification from "reversible" to "one-way door" is one of the most useful outputs of rollback-first thinking. An operation that seems routine but has no viable rollback path is not routine. It is more dangerous than an operation that seems dangerous but has a tested, fast rollback. Rollback-first thinking gives you a framework to see this clearly before you have committed to the action.

---

## The workflow (copy this)

Before any operation you would classify as risky or hard to reverse, work through these steps in order. Write the answers down — in a PR description, a runbook, a Slack message to yourself, anywhere that is not just in your head.

**Step 1 — Name what you are about to do.**
One sentence. "I am running a migration that adds a non-nullable column to the `users` table in production." Being specific about the scope and the environment is not bureaucracy; it is how you catch "wait, I'm pointed at prod" before you type the command.

**Step 2 — Ask the rollback question.**
"If this goes wrong, exactly how do I undo it, and have I confirmed that path works?" Write the answer. If you cannot write a crisp answer, stop. Building the answer is Step 3.

**Step 3 — Take and verify the backup or snapshot.**
Identify what backup or snapshot is appropriate for this specific operation. Take it now, immediately before you proceed. Then verify it — at minimum, confirm it exists and is non-empty. For high-stakes operations, test-restore it to a non-production environment and verify a sample of the data.

**Step 4 — Specify the rollback steps, in order.**
Not "restore from backup." The actual steps: which backup, how you invoke the restore, how long it takes, what you check to confirm it succeeded. This should be specific enough that a colleague could execute it without asking you questions.

**Step 5 — Identify the two flavors.**
Does rolling back require code, data, or both? If data, what is the gap — how long is the window in which new writes would be lost? Is that loss acceptable?

**Step 6 — State the one condition that makes rollback impossible.**
What would have to happen for you to be unable to roll back? Data written under a new incompatible schema for too long? A downstream system that consumed and acted on the output? A point-in-time recovery window that has elapsed? Name it. If that condition is likely to be reached quickly, note the deadline: "rollback is viable for approximately four hours after the migration completes, after which point the data volume makes restore time exceed RTO."

**Step 7 — Now execute the operation.**
With the plan written and the backup verified, proceed. If something goes wrong and rollback is needed, you are not constructing a plan under fire — you are executing the one you already built.

---

## Produce the artifact

Copy this template before any risky operation. Fill in every field. Leave nothing as "TBD."

```
## Rollback Plan — [Operation Name]
**Date / Engineer:** [date] / [your name]
**Environment:** [production / staging / etc]
**What I'm about to do:** [one specific sentence]

---

### Backup / Snapshot
- **Type:** [DB snapshot / table backup / tagged commit / saved config / other]
- **Command or method used to take it:** [exact command or steps]
- **Where it lives:** [exact location — S3 path, snapshot ID, filename, commit hash]
- **Taken at:** [timestamp]
- **Verification performed:** [what you checked — e.g., "row count matches prod: 2,847,203 rows; sampled 10 rows, data looks correct; test-restore to staging succeeded"]

---

### Rollback Steps
1. [Step 1 — exact command or action]
2. [Step 2]
3. [Step 3 — include how you confirm success]
- **Estimated time to complete rollback:** [minutes]
- **Who can execute it (if not me):** [name / role]

---

### What Gets Rolled Back
- **Code rollback:** [yes/no — if yes, how: redeploy tag X via Y]
- **Data rollback:** [yes/no — if yes, which tables/resources and from which backup]
- **Both required:** [yes/no — explain dependency if yes]

---

### The Gap Problem
- **Window of risk:** [from when to when could writes be lost]
- **Estimated writes in that window:** [approximate volume or "unknown"]
- **Acceptable to lose those writes?** [yes / no / conditional — explain]

---

### RPO / RTO Check
- **Backup age at time of restore:** [how old will the backup be when we restore from it]
- **Within acceptable RPO?** [yes / no / unknown — explain]
- **Estimated restore time:** [minutes / hours]
- **Within acceptable RTO?** [yes / no / unknown — explain]

---

### When Rollback Becomes Impossible
- **Condition:** [the specific thing that would make rollback infeasible or unacceptably costly]
- **Deadline (if applicable):** [e.g., "after approximately 4 hours, data volume makes restore exceed RTO"]
- **If that condition is reached:** [this becomes a one-way door; escalate to X]

---

### Go / No-Go
- [ ] Backup taken and verified
- [ ] Rollback steps written and specific
- [ ] Gap problem acknowledged
- [ ] RPO/RTO checked
- [ ] One-way door condition named
```

---

## Pitfalls

**Pitfall 1: The backup as faith** — "We have backups" treated as sufficient without ever having confirmed you can restore from them.

The tell: the team knows backups run nightly and the job shows green, but no one can name the last time they did a test-restore, or describe what it verified.

Fix: Add a test-restore to your runbook. For routine operations, do it once on staging and document the result. For one-off high-stakes operations, do it as part of the pre-flight. The test-restore can be narrow — restore to a staging instance, count rows, sample records, verify schema — but it must be real.

---

**Pitfall 2: Planning code rollback but not data rollback** — Treating "redeploy the old version" as a complete rollback plan for an operation that also modifies data.

The tell: the rollback plan says "revert the deploy" but the dangerous operation is a migration or a bulk data change, and no snapshot of the data was taken.

Fix: Every time the operation modifies persistent state, the rollback plan must include a data artifact — a table backup, a database snapshot, a config file copy. Code rollback and data rollback are separate tasks that must be listed separately.

---

**Pitfall 3: Ignoring the gap** — Knowing you have a snapshot but not thinking through what happens to writes made between the snapshot and the rollback execution.

The tell: the rollback plan says "restore from snapshot" without any mention of what the acceptable data loss is, or whether the business can tolerate losing the transactions that came in during the incident window.

Fix: Always name the gap explicitly in the rollback plan. State what would be lost and whether that loss is acceptable. If it is not acceptable, the plan needs a strategy for replaying or recovering gap writes — which may require more design work before the operation proceeds.

---

**Pitfall 4: Backup pointed at the wrong environment or region** — The backup exists, but it is not the one you would actually restore from, or it is not accessible from where you would run the restore.

The tell: the backup job is configured for `us-east-1` but the production database you just ran the migration on is in `eu-west-1` — discovered at restore time.

Fix: When you take the backup, write down its exact location — the full path, region, snapshot ID, or identifier — and confirm you can access it from the machine you would use to restore. If cross-region access requires special steps or elevated credentials, note those in the rollback plan now while you have time.

---

**Pitfall 5: Assuming a snapshot is instant and free** — Treating "take a snapshot" as a zero-cost, zero-latency operation and being surprised when it affects performance or takes significant time.

The tell: engineer says "I'll just snapshot real quick before we run this" without checking how large the dataset is or whether the snapshot mechanism has any performance impact on the running system.

Fix: Know your snapshot mechanism. For managed databases, snapshots are typically fast to initiate and run in the background without locking, but they still consume I/O and storage. For manual table-copy backups (`CREATE TABLE ... AS SELECT ...`), the operation locks nothing in modern databases but does run a full table scan — on a 500 million row table, that takes real time. Know what you are invoking before you invoke it in a production window.

---

**Pitfall 6: "PITR exists" as a substitute for a plan** — Knowing that point-in-time recovery is available and treating that as equivalent to having a rollback plan.

The tell: when asked "what's the rollback plan," the answer is "we have PITR on the database" without any specification of the target time, the restore procedure, how long the restore takes, what the retention window is, or who has credentials to execute it.

Fix: PITR is a capability, not a plan. A plan says: "If we need to roll back, we would restore to T-minus-5-minutes using [specific procedure], which takes approximately [N] minutes, and would require [credentials/access]." If you do not know those specifics, you do not have a plan — you have a hope.

---

## Terms used

- **Backup**: A copy of data taken at a specific point in time, preserved for the purpose of recovery. A backup is only as useful as your ability to restore from it.

- **Snapshot**: A point-in-time capture of system state — typically a database, a volume, or a configuration — that can be used to restore that system to exactly that state. In managed cloud databases, snapshots are usually incremental and fast to initiate.

- **Rollback**: The act of returning a system to a prior known-good state after a change has gone wrong. May refer to code rollback, data rollback, or both.

- **Rollback-first thinking**: The discipline of answering "how exactly do I undo this, and have I confirmed it works?" before executing a risky operation — and treating the absence of a crisp answer as a blocker.

- **Rollback of behavior vs data**: Two distinct kinds of rollback. Behavior rollback means redeploying old code so the system acts as it used to. Data rollback means restoring persistent state to a prior snapshot. The two are independent; changing one does not change the other.

- **Test-restore**: The act of actually executing a restore from a backup, into a non-production environment, and verifying the result. A backup you have test-restored is a verified backup; anything else is faith.

- **Verified backup**: A backup that has been confirmed to be complete, intact, restorable, and pointed at the right data — typically by having been test-restored at least once.

- **The gap problem**: The writes, transactions, and state changes that occur between the moment a backup was taken (or a dangerous operation was run) and the moment a rollback is executed. Gap data is lost in a data rollback.

- **RPO (Recovery Point Objective)**: The maximum amount of data loss — measured in time — that an organization can tolerate. Drives the required freshness of a backup.

- **RTO (Recovery Time Objective)**: The maximum amount of time a system can be in a degraded or broken state before recovery is completed. Drives the required speed of a restore procedure.

- **One-way door**: An action that cannot be practically undone once taken — either because there is no rollback path, or because the cost of rolling back exceeds what is acceptable. Requires heavier ceremony than reversible operations.

- **Backfill**: The process of computing and writing values into newly-added database columns (or other new data structures) for rows that already existed before the change.

- **Irreversible action**: Any operation whose effects cannot be undone without data loss, significant cost, or both.

- **Point-in-time recovery (PITR)**: A database capability that allows restoring to any specific moment within a retention window, rather than only to the most recent snapshot. Useful but requires knowing the procedure, timing, and retention window to be a real plan.

- **Blast radius**: The scope of users, data, or systems affected if an operation goes wrong. A rollback plan does not shrink blast radius before the fact; it bounds the cost of recovery after the fact.

- **Production**: The live system serving real users. All of these habits are especially critical here.

- **Write operation**: Any command that modifies persistent state — INSERT, UPDATE, DELETE, ALTER, destructive config push, etc. Gap writes are the writes that happen between a dangerous operation and its rollback.

---

## Going deeper

**Read:**
- The concept of change risk classification — how organizations grade changes by their rollback complexity, not just their likelihood of failure — is covered informally in most SRE practice literature. The core question they formalize is exactly this one: "is this reversible, and how fast?"
- Database-specific documentation for your platform's snapshot and PITR capabilities. Managed services vary significantly in retention windows, cross-region restore behavior, and estimated restore times. Know your platform's specifics — they are not the same.

**Practice:**
- Pick any migration or bulk-update script you have run or plan to run. Work through the rollback template above for it, filling in every field. Notice which fields you cannot answer with confidence. Those are your gaps.
- With a non-production database, run a test-restore from a backup you have. Verify the row count. Verify a sample of records. Time the operation. That experience will make the process feel concrete rather than theoretical.
- Review the last five deploys or migrations your team did and ask: was a verified rollback plan in place before each one? If not, what would it have looked like?

**Bridge to Rung 6:**
Rollback-first thinking addresses what happens *after* something goes wrong: you have a tested net, and when you fall, the cost is bounded. Rung 6 — staged rollout: canary, percentages, and blast-radius control — addresses what happens *before and during*: you deliberately expose the change to a small fraction of traffic first, so that if something goes wrong, the number of users affected is small and the pressure to execute a rollback quickly is reduced. These two tools complement each other. A rollback plan bounds the severity of a full-blast failure. Staged rollout shrinks the probability and scope of that failure before it reaches full blast. Together they form the core of operating dangerous changes professionally: a tested escape hatch, and a strategy to minimize how many people need it.
