# Point-in-Time Recovery — Rewinding to the Second Before the Mistake

> Restore the base, replay the log, and stop one second before the bad migration ran — the single most valuable recovery move for a transactional panel database.

**Tier:** Intermediate · **Lesson handle:** A written PITR recovery plan for one named system (e.g., the GEG participant database) that specifies the retention window required, how you would identify the correct target timestamp, and the verification steps you would run after restore.

---

## Intuition

Imagine you are working in a document that auto-saves every ten minutes. At 2:31 PM you accidentally paste over three hours of work and keep typing. Auto-save fires at 2:40 PM, overwriting the good version with the ruined one. The snapshot at 2:30 PM is still there — but only if your tool kept it. If it didn't, or if it purged snapshots older than an hour, that good state is gone forever.

Now raise the stakes: replace the document with the GEG participant database — names, emails, payment identifiers, consent records, biometric video linkages, COPPA flags for minor panelists. Replace the accidental paste with a migration script someone ran without a transaction wrapper. It deleted the `consent_status` column from 40,000 rows and kept running for four minutes before anyone noticed. The server never went down. Replication was healthy. Every replica dutifully copied the corruption across. The snapshot you took at midnight still exists — but it is fourteen hours stale and restoring it means losing an entire business day of survey completions and incentive payments.

Point-in-time recovery (PITR) is the answer to this exact scenario. It is not a faster snapshot. It is a fundamentally different mechanism: you restore a recent base backup, then you replay the database's own transaction log — the Write-Ahead Log (WAL) — forward through time, one committed transaction at a time, and you stop at a timestamp you choose. That timestamp can be 14:31:59 — one second before the script ran. Every legitimate transaction before that moment survives. The corruption never happened.

This is the most valuable single recovery capability a transactional panel database can have, and it is also the one most often misconfigured, under-retained, or simply assumed to exist without being verified.

---

## What's actually happening

**The WAL is the truth.** Postgres (and every serious relational database) writes every change to a sequential log before it touches the actual data files. This is how crash recovery works: if the server dies mid-write, the WAL is replayed on restart to bring the data files to a consistent state. PITR hijacks this same mechanism for a different purpose — instead of replaying from crash to consistency, you replay from a known-good base backup to a chosen timestamp.

**The base backup is the anchor.** You cannot replay the WAL from the beginning of time — that would take forever and the old WAL segments are not kept. Instead, PITR starts from a full physical base backup taken at some point in the past (say, last night at midnight), then replays only the WAL segments that were written after that backup. The further back your base backup is, the more WAL you must replay — and the longer recovery takes.

**Logical versus physical — two different tools for two different jobs.** A logical backup (what `pg_dump` produces) is a file of SQL statements: `CREATE TABLE`, `INSERT INTO`, etc. You can move it to any Postgres version, restore a single table, inspect it with a text editor. What it cannot do is give you second-level granularity. The dump captures a consistent snapshot at one moment; there is no log to replay forward from it. A physical backup is a byte-level copy of the data directory — opaque, tied to the same major Postgres version, but it pairs with the WAL to enable PITR. For a panel database that processes continuous survey completions and incentive disbursements, you almost certainly want both: logical backups for portability and surgical table-level restores, physical backups plus WAL for PITR.

**The retention window is the hard boundary.** Managed Postgres providers (Supabase, AWS RDS, Google Cloud SQL) let you configure a PITR retention window — commonly 7 days, sometimes up to 35 days on higher tiers. WAL segments older than that window are deleted. If corruption is introduced on Day 1 and not detected until Day 9, and your window is 7 days, PITR cannot help you. The base backup from before Day 1 is gone. This is not a hypothetical edge case; silent data corruption is exactly the scenario PITR is meant to address, and it is exactly the scenario where detection lag is longest.

**Silent corruption is the trap.** A server crash announces itself loudly. A script that quietly nulls out the `verified_age` field on minor panelists, or that duplicates incentive payment records, may not surface until a research team runs a report days later — or until an auditor asks a question about COPPA compliance. By then, the corruption has aged past your PITR window. This is why the retention window is not a technical default to accept blindly; it is a risk decision that must be set deliberately, matching your realistic detection lag for the worst-case silent error you can imagine.

**Choosing the target timestamp is a judgment call, not a lookup.** When you invoke PITR, you must supply a recovery target — a specific timestamp (or transaction ID, or named restore point). Getting this wrong in either direction matters. Stop too early and you lose legitimate transactions. Stop too late and you include the corruption. In practice you triangulate: application logs showing when the first anomaly appeared, database audit logs (if you have them) showing when the offending statement ran, webhook delivery records from your survey tool, timestamps on incentive payment rows. This is forensic work, not a button you push.

---

## The workflow (copy this)

```mermaid
flowchart TD
    A["Restore most recent\nBASE BACKUP"] --> B["Replay WAL forward"]
    B --> C["STOP at chosen\ntarget time\n(the second before\nthe bad migration)"]
    C --> D["Verify\n(row counts, spot checks,\nintegration smoke tests)"]

    W["PITR RETENTION WINDOW\n(e.g. last 7 days)"] -.->|"boundary: WAL\nonly kept within window"| B

    E["Corruption detected\nAFTER the window"] -->|"PITR cannot\nrewind past here"| F["No PITR path back\n— fall back to\nlogical backup\nor accept loss"]

    style F fill:#c0392b,color:#fff
    style W fill:#f39c12,color:#fff
```

*PITR mechanics: the WAL replay runs forward from the base backup and halts at your chosen timestamp; corruption detected outside the retention window has no PITR path back.*

**Step 1 — Confirm PITR is enabled and know your window.** Log in to your managed Postgres provider (e.g., Supabase dashboard, AWS RDS console). Find the backup configuration. Verify that continuous WAL archiving / PITR is turned on — not just daily snapshots. Note the retention window. Write it down. This is a fact you must know before an incident, not during one.

**Step 2 — Identify the corruption event and the target timestamp.** When an incident is declared: gather application error logs, survey platform webhook logs, any database audit trail you have. Find the earliest timestamp at which bad data can be confirmed present. Your recovery target is one second before that timestamp. Document your reasoning — you may need to defend it later, especially for COPPA-covered records.

**Step 3 — Initiate PITR restore.** On a managed platform this is typically a UI action or API call: "restore to point in time", enter the timestamp. The platform provisions a new database instance, restores the base backup, and replays WAL forward to your target. Do not overwrite your production database in place — restore to a new instance first.

**Step 4 — Verify before promoting.** On the restored instance: check row counts for affected tables against your expected values. Spot-check specific participant records you know should or should not have been affected. Run your integration smoke tests against this instance (your survey tool, incentive system, CRM). Only after verification do you promote the restored instance to production or begin the cutover.

**Step 5 — Document and harden.** Write a one-page incident summary: what happened, what the target timestamp was, why you chose it, what you verified, and how long recovery took. Compare actual RTO against your stated RTO for this system. If it exceeded it, find out why. Update your retention window if detection lag analysis suggests the current window is too short.

---

## Produce the artifact

Write a PITR recovery plan for one named system — use the GEG participant database as your example. The plan must include:

1. **System name and data sensitivity classification** (e.g., PII, COPPA-scoped, biometric linkages).
2. **Current PITR window** (the actual configured value, or "unconfirmed — must verify" if you do not yet know).
3. **Required PITR window** based on your realistic worst-case detection lag for silent corruption, and your justification.
4. **How you would identify the correct recovery target timestamp** for the scenario: "a migration script ran at 14:32 and corrupted consent_status records; it was detected at 16:45."
5. **Three verification checks** you would run on the restored instance before promoting it to production.
6. **What you would do if the corruption had been introduced 10 days ago and your window is 7 days.**

One page, plain prose. No bullet-point-only lists — write full sentences that a non-technical operations owner could read and trust.

---

## Pitfalls

**Assuming PITR exists because you pay for a managed database.** Many managed Postgres tiers default to daily snapshots only, not continuous WAL archiving. Daily snapshots give you RPO of up to 24 hours and no second-level granularity. Verify explicitly that WAL archiving is enabled. The setting is often labeled "continuous backup" or "point-in-time recovery" in the provider console, and it may cost extra.

**Accepting the default retention window without analysis.** Seven days sounds like a lot until your silent corruption hides for eight. The window must be set by asking: "For the worst-case undetected error we can imagine, how long might it go unnoticed?" For a research panel where data quality questions surface during analysis cycles, that might be two or three weeks.

**Restoring over production.** Never perform a PITR restore directly onto the production database instance. Always restore to a fresh instance, verify, then cut over. The cost of provisioning a second instance for hours is trivially small compared to the cost of discovering mid-restore that you chose the wrong target timestamp.

**Choosing the target timestamp without evidence.** "Around 2 PM" is not a recovery target. A PITR restore to 14:00:00 when the corruption actually started at 13:58:12 will include the corruption. Invest the forensic time to triangulate from multiple log sources before invoking the restore.

**Forgetting that replicas are not PITR.** Read replicas stream the same WAL from primary — they faithfully reproduce every corruption the primary writes. Having three replicas does not give you three independent recovery paths; it gives you three copies of the same problem.

**Neglecting the schema/code coupling.** PITR rewinds data to an earlier state. If your application code has already been deployed with a migration that added a new column or changed a constraint, the restored database may not match what the current application expects. This is covered deeply in L08, but keep it in mind here: a data restore is not a full system restore unless the application tier is also compatible.

**Not testing it.** A PITR configuration that has never been exercised is a hypothesis, not a capability. See L07 for the restore drill discipline.

---

## Terms used

**WAL (Write-Ahead Log):** The sequential transaction log Postgres writes before modifying data files. Every committed change is in here. WAL archiving is what makes PITR possible.

**Base backup:** A full physical copy of the database data directory at a single point in time, used as the starting point for WAL replay. Typically taken daily or more frequently in managed environments.

**WAL replay / WAL streaming:** The process of applying WAL segments to a restored base backup to advance the database state forward through time, transaction by transaction.

**Recovery target time:** The timestamp you supply to a PITR restore, telling the system "stop replaying WAL when you reach this moment." Everything committed before this moment is visible; everything after is not.

**PITR retention window:** The configured duration for which WAL segments are retained by the backup system. Defines how far back in time you can travel. Setting it requires deliberate analysis of detection lag, not acceptance of a default.

**Logical backup:** A backup expressed as SQL statements (INSERT, CREATE TABLE) produced by tools like `pg_dump`. Portable and human-readable; does not support second-level PITR.

**Physical backup:** A byte-level copy of database files. Opaque and version-tied, but the only kind that pairs with WAL for true PITR.

**Silent corruption:** Data damage that does not trigger an alert, error log, or outage — it simply causes wrong values to be stored and read. The hardest corruption to detect quickly, and therefore the one that most often exceeds PITR windows.

**RPO (Recovery Point Objective):** The maximum acceptable data loss expressed as time. PITR's effective RPO is the age of the most recently archived WAL segment before the incident — often seconds to minutes on a healthy managed platform.

**Promote (restore promotion):** The act of making a restored database instance the new production primary, after verification confirms it is in the correct state.

---

## Going deeper

**Understand WAL at one level below the abstraction.** You do not need to write WAL tooling, but understanding that WAL segments are immutable, sequentially numbered files — and that PITR works by feeding them to the `recovery.conf` (or `postgresql.auto.conf`) mechanism — helps you reason about what can go wrong. If a WAL segment is missing or corrupt, replay stops. Managed providers handle this, but it is worth knowing.

**Read your provider's specific PITR documentation.** Supabase, AWS RDS, Google Cloud SQL, and Azure Database for PostgreSQL all implement PITR, but they differ in how you configure the window, how you initiate a restore, how long provisioning takes, and what the SLA on WAL durability is. The exact steps for L05's workflow must be confirmed against whichever platform Interpret's GEG database runs on — never assume one provider's workflow transfers verbatim.

**Consider named restore points for planned risky operations.** Postgres supports `SELECT pg_create_restore_point('before-migration-20260620');` — a named label you can write into the WAL immediately before a dangerous operation. This gives you a human-readable, unambiguous PITR target that requires no forensic timestamp hunting. Make it a pre-migration checklist item.

**Pair PITR with logical exports at key milestones.** Before a significant data operation — a bulk import of new panelists, a consent status backfill, a schema migration — take an explicit `pg_dump` of the affected tables. This gives you a logical safety net that does not depend on the PITR window, is portable, and can be restored surgically to a single table without spinning up a full PITR instance.

**Detection lag is a product problem, not just a database problem.** The PITR window is only as useful as your ability to detect corruption within it. Invest in monitoring: row-count anomaly alerts on critical tables, reconciliation jobs that compare incentive payment records against survey completion records, dashboards that surface unexpected nulls in consent fields. The faster you detect, the more of your PITR window you have available.

**The panel's operational owner needs to know the number.** When you brief the director who owns the GEG, you do not need to explain WAL segments. You need to say: "If a script corrupts participant data, we can rewind to one second before it ran, as long as we catch it within N days. Our current window is X days. Based on how our team detects problems, I recommend we increase it to Y days. Here is what that costs per month." That is the conversation PITR enables — and it is the conversation a confident systems director should be able to lead.
