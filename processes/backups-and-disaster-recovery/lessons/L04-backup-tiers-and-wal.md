# Backup Tiers — Full, Incremental, Differential, and the WAL

> How copies are actually taken so they can be both frequent enough to hit your RPO and affordable enough to keep.

**Tier:** Novice · **Lesson handle:** A written backup schedule (full cadence + WAL/continuous, or full + differential cadence) with the exact restore sequence steps for the GEG panel database, plus one sentence naming what breaks if any single backup file in that sequence is corrupt.

---

## Intuition

Think about how you might back up a filing cabinet full of participant consent forms. The brute-force option is to photocopy every single sheet every night and store the stack offsite. That is a full backup. It is simple: to restore, you grab the most recent stack and you are done. But if you have ten thousand consents and they rarely change, you are spending enormous time and paper to re-copy things that have not moved since last Tuesday.

So you get smarter. After your Sunday-night full copy, each weeknight you only copy the sheets that changed that day. Monday night you copy Monday's changes. Tuesday night you copy Tuesday's changes. That is an incremental strategy: cheap, fast, and — on a good day — perfectly adequate. The catch arrives on the day you need to restore. You cannot just grab Tuesday's pile. You have to grab Sunday's full copy, then layer Monday's changes on top, then Tuesday's, then Wednesday's. Every link in that chain must exist and be uncorrupted. If Monday's pile was left in the rain and the ink ran, your Tuesday restore is dead before it starts.

The differential is the compromise filing clerk. After Sunday's full, each weeknight she copies everything that changed since Sunday — not just today's changes, but the running total since the last full. Monday night is thin (just Monday's changes). By Friday night the pile is fatter (the whole week's drift), but restoring is always two steps: grab Sunday's full, layer Friday's differential, done. You can never get into a situation where losing a mid-week backup breaks a later restore. That resilience costs storage — the differential grows all week — but it pays back in restore simplicity and safety.

Now forget paper. Your GEG panel's participant data lives in a Postgres database (likely via Supabase). Participant records, consent timestamps, screening answers, incentive status — it all changes constantly as surveys run, webhooks fire, and your AI-generated integration glue shuffles records between the CRM hub and its satellites. A weekly full backup might give you acceptable storage costs, but it leaves you with a week's worth of potential loss if something goes wrong on a Saturday morning. That is not an acceptable RPO for PII you have promised to steward.

The write-ahead log (WAL) is Postgres's answer to this problem, and it is the mechanism that makes near-zero data loss possible without copying the whole database every few minutes.

---

## What's actually happening

**Full backups** capture a consistent snapshot of the entire database at one moment in time. In Postgres, the canonical tool is `pg_dump` (logical, produces SQL) or `pg_basebackup` (physical, copies the actual data files). A full is self-contained: given only that one file, you can restore a complete database. Restores are fast and simple. The cost is time and storage: a multi-gigabyte panel database takes meaningful time to dump and meaningful space to store, especially if you want to keep several generations.

**Incremental backups** record only the blocks or rows that changed since the last backup of any kind — full or incremental. The restore procedure is: apply the full, then replay each incremental in chronological order. The chain is only as strong as its weakest link. One corrupted or missing incremental file in the middle of a chain makes every subsequent incremental in that chain unrestorable. In practice, long incremental chains — days or weeks without a new full — are a meaningful operational risk, especially when backups are automated and nobody is verifying them daily.

**Differential backups** record everything changed since the most recent full. The restore is always two-step: full plus one differential. The differential grows in size across the week (because it accumulates the week's total changes), but the restore path is always exactly two files. You cannot get stranded by a corrupted mid-chain file. This makes differentials notably more robust than incrementals for environments where restore reliability matters more than storage efficiency.

**The write-ahead log (WAL)** is a different category entirely. WAL is not a scheduled backup — it is a continuous stream. Before Postgres writes any change to the actual data files on disk, it first records that change in the WAL: a sequential, append-only log of every insert, update, delete, and schema change. This is how Postgres guarantees durability even during a crash — if the server dies mid-write, the WAL contains the intent and the database can recover by replaying it. Supabase exposes this same mechanism for backup purposes.

The power of WAL for disaster recovery is that you can combine a **base backup** (a full physical snapshot taken at a known point in time) with the **WAL stream** that followed it. To reconstruct the database to any moment after the base backup, you replay the WAL up to that moment. Want the database as it was at 14:37:22 on a Tuesday, two minutes before a webhook integration wrote garbage participant records to the panel? Replay the WAL to 14:37:20 and stop. That is point-in-time recovery (PITR), covered in detail in L05. WAL is the mechanism; PITR is what you do with it.

**Practical implications for the GEG stack.** The panel database is the crown jewel — it holds verified participant identities, consent records, and COPPA-relevant minor flags. An RPO of hours is dangerous; an RPO of days is unthinkable. The realistic schedule for a Supabase-hosted panel database is continuous WAL archiving (Supabase handles this by default in paid tiers) plus a periodic full base backup — weekly is a common baseline. The WAL handles the gap between fulls, giving you the ability to restore to almost any second in between. The weekly full limits how much WAL you must replay (a full WAL replay from six months ago is slow; from seven days ago is manageable).

For lower-stakes systems in the stack — an internal dashboard, a config store for integration scripts, a staging environment — weekly or even daily full backups without WAL may be entirely acceptable, because the data either changes rarely or can be reconstructed from source systems. This is the per-system RPO tiering from L03 made concrete: not every system needs continuous WAL, but your PII store almost certainly does.

**The fragility argument for periodic fulls.** Even if you commit to WAL-based continuous backup, you still want periodic base backups for two reasons. First, a very long WAL chain is slow to replay — restoring from a base backup taken last week is faster than replaying six months of WAL from the beginning of time. Second, WAL files themselves can be corrupted or lost if your archiving pipeline has a gap. A recent full is insurance against gaps in your WAL archive. A sensible cadence: daily or weekly full base backup, continuous WAL archiving in between. The WAL fills the gaps; the full caps the replay distance and provides a clean starting point.

---

## The workflow (copy this)

This is the decision and documentation sequence you would run when choosing and recording a backup strategy for a specific system in the Interpret stack — for example, the GEG panel database.

**Step 1: Name the system and its RPO.**
Write it down. "GEG panel database. RPO = 15 minutes. Owner: [Operations lead]. Hosted: Supabase (production project)."

**Step 2: Choose the backup tier strategy.**
- RPO under 1 hour → continuous WAL archiving required; pair with weekly base backup.
- RPO 1–24 hours → daily full or daily full + incremental chain (verify chain integrity weekly).
- RPO 24+ hours → weekly full may be sufficient; document what data is acceptable to lose.

For the panel database: continuous WAL + weekly full base backup.

**Step 3: Write the restore sequence before you need it.**
For a WAL + weekly-full strategy, the restore steps look like this (write your actual paths/commands, not placeholders):

1. Identify the target restore point (e.g., "Tuesday 14:37:20").
2. Locate the most recent base backup taken before that point.
3. Restore the base backup to a clean Postgres instance.
4. Configure Postgres recovery to replay WAL from the base backup timestamp up to the target restore point.
5. Start Postgres in recovery mode; confirm it replays and halts at the right point.
6. Promote the instance (make it writable).
7. Verify: spot-check participant records, consent timestamps, and incentive statuses.
8. Cut over or export the restored data as needed.

**Step 4: Name the single point of failure.**
For a WAL strategy: "If the WAL archive is missing files between the base backup and the restore target, recovery halts at the gap. Partial data is not loaded; the restore fails at that segment." Write that sentence into your runbook. It focuses future monitoring on the WAL archiving pipeline.

For an incremental chain: "If any incremental file in the chain is corrupt or missing, all subsequent incrementals in that chain are unrestorable." That is your reminder to keep chain lengths short and validate files automatically.

**Step 5: Schedule and log.**
Document when the next full base backup is expected, where it is stored, and how you confirm it completed. This is the seed of the runbook covered in L10.

---

## Produce the artifact

Write one page (can be a document, a Notion page, a README in the backup tooling repo — whatever the operations owner will actually read) that contains:

1. **The strategy chosen** for the GEG panel database and the reason (continuous WAL + weekly full, because RPO is under 15 minutes and WAL is what makes that achievable without copying the entire database every fifteen minutes).
2. **The restore sequence** in numbered steps, written for someone who did not set up the backup system and is reading it under stress at 2 a.m.
3. **The single-point-of-failure sentence**: what breaks if one file in the sequence is corrupted or missing, and what that implies about monitoring.
4. **The backup cadence for one lower-stakes system** in the stack (pick any satellite — the incentives/payments integration config, a staging environment, an internal dashboard) and explain in one sentence why a simpler strategy is justified there.

This artifact is not a technical spec — it is an operational document. If the operations owner cannot read step 2 and understand roughly what happens, rewrite it.

---

## Pitfalls

**Treating the WAL archive as "someone else's problem."** Supabase and managed Postgres providers do handle WAL archiving automatically on paid tiers, but that does not mean you can ignore it. You need to know: where do the WAL files go, how long are they retained, and what happens to your PITR window if you downgrade or the archiving silently fails? Managed does not mean invisible.

**Long incremental chains without validation.** Teams often set up incremental backup jobs and never verify that the chain is intact. The backup job succeeds (it ran and produced a file) but the file is internally corrupt. You only discover this during a restore. If you use incrementals, build an automated restore-validation job that actually replays the chain on a test instance monthly.

**Confusing backup frequency with RPO assurance.** Running a backup every hour does not guarantee an RPO of one hour unless you have also verified the backup completed successfully and is restorable. A backup that ran but wrote a corrupt file gives you the false confidence of a completed job with none of the protection.

**Taking the first full backup and never updating it.** A weekly-full-plus-WAL strategy where the "weekly full" has not run in three months because the job silently errored means your WAL replay window is three months long. That is slow to restore, and if any WAL files in that window are missing, your restore window collapses. Monitor for full backup recency, not just backup-job completion.

**Skipping the restore sequence documentation.** The sequence seems obvious when you set up the system. Six months later, when the person who set it up is unavailable and the person running the restore has never done it before, "obvious" becomes a four-hour fumble. Write the steps. Name the files. Include the commands.

**Assuming differential and incremental are interchangeable terms.** In practice, different tools use these words differently. Confirm what your specific tool actually does: does "incremental" mean "since the last backup of any kind" or "since the last full"? Read the docs. The distinction matters when you are writing the restore sequence.

---

## Terms used

**Full backup** — A complete copy of the database at a single point in time. Self-contained; restores without any other files.

**Incremental backup** — A copy of only the data that changed since the last backup of any kind (full or incremental). Requires the full plus every incremental in the chain to restore.

**Differential backup** — A copy of everything changed since the most recent full backup. Restores using the full plus one differential; immune to mid-chain corruption.

**WAL (Write-Ahead Log)** — Postgres's continuous, sequential record of every change made to the database. Written before changes hit the data files; used for crash recovery and as the foundation for point-in-time recovery.

**Base backup** — A full physical snapshot of the Postgres data directory, taken at a known point in time, intended to be paired with the WAL stream for PITR. Not the same as a `pg_dump` logical backup.

**RPO (Recovery Point Objective)** — The maximum acceptable data loss, expressed as time. Covered in L02; revisited here because it is what drives the choice between full, differential, incremental, and WAL strategies.

**PITR (Point-in-Time Recovery)** — Restoring the database to a specific moment in the past by replaying WAL up to that timestamp. Covered in depth in L05.

**WAL archiving** — The process of copying completed WAL segment files to durable offsite storage so they are available for PITR. Managed Postgres providers often handle this automatically on paid tiers.

**Restore chain** — The ordered sequence of backup files required to reconstruct the database. For incrementals: full + every incremental. For differentials: full + one differential. For WAL: base backup + WAL segments.

**Chain fragility** — The property of a restore chain where a single missing or corrupt file renders all subsequent files in the chain unrestorable.

---

## Going deeper

**L05 — Point-in-Time Recovery** picks up exactly where this lesson leaves off: given a base backup and a WAL stream, how do you actually execute a restore to a specific second, and what does the Postgres recovery configuration look like?

**L07 — The Restore Drill** addresses the uncomfortable truth that none of this matters until you have actually run the restore on a real (or realistic) copy of the database and confirmed it produces the right data. The restore sequence you wrote in the artifact above is your input to that drill.

**L10 — The Recovery Runbook** is the synthesis: all the per-system restore sequences, contact lists, and verification steps collected into a document that a non-technical owner can read, trust, and hand to someone else in a crisis.

On the tooling side: Supabase's documentation on Point in Time Recovery is the most direct reference for how WAL archiving works in that specific managed environment — check whether your project tier includes it before assuming it is active. For bare or self-managed Postgres, the official documentation on Continuous Archiving and Point-in-Time Recovery (the `pg_basebackup` + `archive_command` + `recovery.conf` path) is dense but authoritative. pgBackRest is a widely used open-source tool that handles all three tiers (full, differential, incremental) plus WAL archiving in one place and is worth knowing by name even if you are on a managed host.

The core principle to carry forward: the backup tier you choose is a bet on how much data you can afford to lose (RPO), how fast you need to be back (RTO), and how much complexity you can reliably execute under pressure. WAL-based continuous archiving is the right answer for PII you have promised to steward — but only if the archiving pipeline is monitored, the base backups are refreshed on schedule, and the restore sequence has been proven at least once before the day you actually need it.
