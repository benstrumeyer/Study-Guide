# Backups & Disaster Recovery — RPO/RTO, Tested Restores & Point-in-Time Recovery — Dictionary

Every term used in this guide, defined in plain English and grounded in the context of protecting consented panel PII, SaaS integrations, and AI-generated glue code.

### 3-2-1 Rule
Keep three copies of your data, on two different storage media or provider types, with at least one copy offsite. No single failure — disk crash, accidental delete, ransomware, or provider outage — can destroy every copy simultaneously.

### Air-Gap
A backup copy held on a separate trust boundary that an attacker with production credentials cannot reach — physically isolated hardware or a logically separate account with no shared IAM. If your backup lives in the same Supabase project or cloud account as production, it is not air-gapped; compromised production credentials can delete it.

### Backup
An independent, separately-held, point-in-time copy of data you can restore from days or weeks later, surviving total loss of the original system. A backup is distinct from a replica or snapshot: it is deliberately decoupled so it cannot be corrupted by the same event that corrupted the source.

### Base Backup
A full physical copy of a database taken at a specific point in time, used as the starting point that WAL segments are replayed onto during point-in-time recovery. Without a base backup, WAL alone is unrestorable; without WAL, a base backup can only recover to the moment it was taken.

### Blast Radius
Everything a single failure or compromise can reach and destroy in one event — including snapshots and replicas if they share the same account, credentials, or storage bucket. Reducing blast radius means ensuring that the credentials or permissions that can destroy your production data cannot also destroy your backups.

### Code/Data Pairing
The rule that the unit of recovery is the application code (and its schema version) together with the data, not the data alone. Restoring a database to a point in time while running a newer schema version — or vice versa — can corrupt worse than the original incident. Recovery plans must track which code version matches which data snapshot.

### COPPA Exposure
Regulatory risk from holding data about minors in the panel; raises the stakes of any unrecoverable loss or unauthorized disclosure of PII from legal liability to direct human harm. COPPA exposure means Tier-0 data must have the tightest RPO, longest retention, and the strictest access controls on backup stores.

### Differential Backup
A copy of everything changed since the last full backup. Larger than an incremental but faster to restore — you need only the full backup plus the single most-recent differential, with no chain of intermediate files to verify.

### Disaster Recovery (DR)
The discipline and plan for getting systems and data back after a serious failure — fire, ransomware, data-center loss, catastrophic migration. DR is defined by RPO and RTO targets that are agreed in advance and proven by tested restores, not by vendor uptime guarantees.

### Full Backup
A complete copy of all data at a point in time — simple to restore from because nothing else is needed. Expensive and slow to capture at scale, so most strategies use one full backup periodically and cheaper incrementals or differentials in between.

### Human-Approval Gate
A required human confirmation step before any destructive or participant-facing action executes — so a single compromised token, a misconfigured sync job, or a runaway AI agent cannot mass-delete consented PII unattended. In PanelOps terms, this is the "decline before execute" checkpoint that sits between an agent's intent and its actual write to data.

### Immutability (WORM / Object Lock)
A write-once, read-many property on a backup object that prevents deletion or alteration even by someone with valid credentials. Object Lock (S3, GCS, Azure Blob) enforces this at the storage layer, so a buggy cleanup job, an over-privileged sync agent, or an attacker cannot erase the copy. Essential for ransomware resilience.

### Incremental Backup
A copy of only what changed since the last backup of any kind (full or incremental). Cheapest and fastest to capture, but restore must replay the full chain in order — if one link in the chain is corrupt or missing, everything after it is unrestorable.

### Least Privilege
Granting each job, agent, account, or integration only the access it strictly needs to perform its function. Applied to backup systems, it means the credentials used by sync jobs and AI-generated glue code cannot read or destroy backup stores, and the credentials used to write backups cannot delete or modify production data.

### Logical Backup
A dump of database contents as SQL statements or row exports (e.g., `pg_dump`). Portable across versions and easy to inspect, but it captures a consistent snapshot only at the moment of dump — it cannot rewind to an arbitrary second within a window, and large databases take long enough to dump that the backup itself has meaningful lag.

### Physical Backup
A byte-level copy of the database's files on disk. Combined with WAL, it enables point-in-time recovery to any second within the retention window. Tied to a specific database engine and version; you cannot restore a Postgres 15 physical backup onto Postgres 14.

### PITR Retention Window
The finite span — typically measured in days — within which point-in-time recovery is possible. Once WAL segments older than the window are discarded, you cannot recover to any moment before the window. The window must be longer than your worst-case time to detect a corruption or a silent data leak.

### Point-in-Time Recovery (PITR)
Restoring a base backup and then replaying the WAL forward to stop at a chosen instant — for example, the second before a bad migration dropped a column or a runaway script deleted participant records. PITR is the closest thing to an "undo button" for a running database.

### Recovery Point Objective (RPO)
The maximum acceptable amount of data loss, expressed as a time gap — the distance between your last good backup and the moment of disaster. An RPO of one hour means you can tolerate losing up to one hour of transactions. For Tier-0 panel PII, RPO should be minutes; for a rebuildable analytics cache, hours may be acceptable.

### Recovery Time Objective (RTO)
The maximum acceptable elapsed time from the moment of disaster to the moment you are fully back up and serving. RTO is a business commitment, not a technical one — it must account for detection time, decision time, restore time, and validation time, not just the speed of a database restore command.

### Replication
A live, continuous copy of data maintained for availability or failover. Replication faithfully copies every write — including a bad delete, a destructive migration, or a ransomware encryption pass — so it provides no defense against logical errors or malicious writes. Replication is for uptime; backups are for recovery.

### Restore Drill
A periodic rehearsal in which the team actually rebuilds a working system from a backup in an isolated environment, measuring whether the backup is valid, what the actual RTO is, what the actual RPO gap was, and whether the application functions correctly on the restored data. An untested backup is a guess.

### Retention
How long each tier of backup is kept before it is deleted. Retention policy must outlast your detection lag — if a slow data corruption or a quiet unauthorized access goes unnoticed for 30 days, a 7-day retention policy means the last clean backup is already gone by the time anyone looks.

### Roll-Forward
Recovering by applying a new corrective change on top of the current state rather than rolling data back to a prior point. Used when a migration is irreversible (dropped columns, changed enums) and rolling back would break the application, or when the corrective fix is simpler and safer than a full restore.

### Schema Migration
A versioned, code-controlled change to the database structure. Forward-only migrations — dropping a column, changing an enum, splitting a table — make old application code incompatible with new data and vice versa. This is why code/data pairing matters: the restore target is always (data version, schema version, app version) as a matched set.

### Snapshot
A fast point-in-time marker, often taken at the storage or platform layer. Snapshots are useful for quick undo of recent changes but are typically co-located with the live system — if the underlying storage volume, Supabase project, or cloud account is lost, the snapshots go with it. Snapshots are not a substitute for offsite backups.

### System of Record
The authoritative source of truth for a given data entity — the place that must be protected above all others. In Interpret's estate, the GEG panel database is the system of record for participant PII, consent history, and verification status; satellites (incentive platforms, survey tools, CRM) are derived views that can be re-synced only if the system of record survives intact.

### Tested Backup
A backup that has actually been restored successfully, recently, in a realistic environment, and verified to produce a working system. An untested backup is simultaneously assumed to work and unknown to work until the drill proves it — which is exactly the wrong moment to find out it was corrupt.

### Tiering
Classifying data assets by the severity of their loss — Tier 0 (irreplaceable or regulatory, e.g. panel PII and consent records), Tier 1 (important operational data, e.g. survey responses), Tier 2 (rebuildable derived data, e.g. cached analytics) — so that RPO/RTO targets, backup frequency, retention length, and immutability requirements are proportional to actual harm, not applied uniformly at maximum cost.

### Write-Ahead Log (WAL)
Postgres's continuous, append-only record of every change made to the database. When streamed offsite and combined with a base backup, WAL enables near-continuous capture and point-in-time recovery to any second within the retention window. WAL is the engine behind PITR; losing WAL continuity breaks the chain and limits recovery to the most recent base backup only.
