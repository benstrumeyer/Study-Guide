# High Availability, Disaster Recovery, and Platform Architecture

> **Survive every failure within agreed limits**: translate an RPO/RTO budget into a backup strategy, an Always On topology, and a tested restore-and-failover drill that proves you can actually recover.

**Tier:** Master  ·  **Lesson handle:** Given a business RPO/RTO target, design and document a backup-and-HA strategy — recovery model, backup schedule, and an Always On topology — then actually perform a point-in-time restore to a chosen timestamp and a failover drill to prove the design meets the stated recovery objectives.

---

## Intuition

Picture a hospital emergency department. The administrators do not wait for a patient to arrive before deciding how to respond — they have protocols, trained staff, equipment staged, and drills. They know in advance exactly how long they can hold a patient in triage before harm occurs (an implicit RPO/RTO budget), and they have redundant systems — backup generators, on-call staff, satellite pharmacies — staged to activate automatically when the primary system fails.

Your database is the patient record system inside that hospital. The business already has an implicit RPO/RTO budget whether or not anyone has written it down: the moment the database goes offline or data rolls back further than expected, someone is measuring in money and compliance. Your job at the architect level is to surface that budget explicitly, translate it into concrete mechanisms, and then *prove* the mechanisms work — not in theory, but by actually restoring data and actually failing over.

The three questions you must be able to answer before any other design decision:

1. **How much data loss is acceptable?** (RPO — Recovery Point Objective)
2. **How long can the system be down?** (RTO — Recovery Time Objective)
3. **What failure modes must I survive?** (single-instance crash, data center outage, accidental DELETE, ransomware, hardware failure)

Everything else — recovery model, backup schedule, Always On topology, secondary replicas, cloud platform choice — is a downstream consequence of those three answers.

---

## What's Actually Happening

### The Transaction Log: The Foundation of Everything

Before discussing backups or HA, you must understand what the transaction log actually is, because every recovery mechanism in SQL Server is built on it.

Every modification to SQL Server — INSERT, UPDATE, DELETE, DDL — is written to the transaction log *before* it is written to the data file. This is Write-Ahead Logging (WAL). The log is sequential, append-only, and physically durable (assuming proper storage). It contains enough information to redo any committed transaction and undo any uncommitted one.

This means the log is not just a record of what happened — it is the *raw material* of recovery. A full backup combined with a chain of log backups can reconstruct the database to any point in time within the chain, to the minute or even the second. Without an intact log chain, point-in-time recovery is impossible.

### Recovery Models

SQL Server offers three recovery models, and the choice dictates what the log does after a checkpoint.

**Simple Recovery Model**

The log is truncated automatically at each checkpoint. Space is reused. You can take full and differential backups but *never* log backups, because there is no persistent log chain to back up. Point-in-time restore is impossible — your best recovery point is the most recent full or differential backup. Simple model is appropriate only for development environments, read-only data warehouses, or databases where losing since-last-backup data is genuinely acceptable.

**Full Recovery Model**

The log is never truncated until a log backup is taken. Every transaction is fully logged. You can restore to any point in time covered by a continuous log backup chain. This is the model for any production OLTP system with a meaningful RPO. The cost is that the log file will grow indefinitely if you forget to schedule log backups — a common operational mistake.

**Bulk-Logged Recovery Model**

A narrow, situational model. Bulk operations (BULK INSERT, SELECT INTO, index rebuilds) are minimally logged — only extent allocations are recorded, not row-level changes. This dramatically reduces log growth during large data loads. The trade-off: during the window when bulk operations occurred, you cannot restore to an arbitrary point within that window; you can only restore to the end of the log backup that covers that bulk operation. Typical use: switch to bulk-logged during a nightly ETL window, then switch back to full when it completes. Never use this model as a permanent setting without understanding the recovery hole it creates.

### Backup Types and the Restore Sequence

SQL Server has three physical backup types that compose into a restore sequence:

**Full Backup**

A snapshot of the entire database at the moment it completes, plus enough of the transaction log to make it consistent. Self-contained — you can restore a full backup alone and get a consistent database, though only as of when the backup completed. Full backups are large and take the longest to write and restore. Typical cadence: weekly or daily depending on RPO.

**Differential Backup**

Contains all data pages that changed since the *most recent full backup* — not since the last differential. This matters: each successive differential is larger than the last (it accumulates changes), and the differential baseline always resets to the most recent full. Restore sequence: restore the full, then restore only the *most recent* differential (prior differentials are superseded). Typical cadence: every 12 or 24 hours.

**Log Backup**

Contains the transaction log records generated since the previous log backup. Log backups form a chain: each one picks up exactly where the previous one ended. You must apply them in strict sequence. A missing log backup breaks the chain and limits you to restoring up to the gap. Typical cadence: every 5–60 minutes, depending on RPO.

**The restore sequence for point-in-time recovery:**

```
1. Restore the most recent full backup (WITH NORECOVERY)
2. Restore the most recent differential backup taken after that full (WITH NORECOVERY)
3. Restore log backups in sequence, each WITH NORECOVERY, up to the target time
4. Restore the final log backup WITH RECOVERY (or WITH STOPAT = '<timestamp>' WITH RECOVERY)
```

`WITH NORECOVERY` leaves the database in a restoring state, accepting more backups. `WITH RECOVERY` finalizes recovery and brings the database online. You can only do this once — after `WITH RECOVERY`, the chain is broken.

### Log Chains and Point-in-Time Restore

A log chain is the unbroken sequence of log backups from a specific point (typically the most recent full or differential backup) to now. The chain breaks if:

- A log backup is missing or corrupted
- The recovery model is switched to Simple (which truncates the log, severing the chain)
- The database is restored with recovery (which resets LSNs)

**Log Sequence Numbers (LSNs)** are the mechanism: each log record carries a monotonically increasing LSN, and SQL Server uses these to verify chain continuity. When you run a restore, SQL Server validates that the LSN at the end of one backup matches the start LSN of the next.

You can verify your backup chain integrity with `msdb.dbo.backupset` and `msdb.dbo.backupmediafamily`. A well-operated database has a monitoring job that alerts when a log backup has not been taken within the expected window, or when a backup job fails — because you will not know your chain is broken until you need to restore, and that is the worst possible time to discover it.

### Always On Availability Groups

Always On Availability Groups (AG) is the flagship HA/DR technology in SQL Server and the primary mechanism for keeping a system available through failure faster than any backup-and-restore strategy allows.

**The core concept:** An Availability Group is a set of user databases that fail over together as a unit. One replica is the *primary* — it handles all writes and, by default, all reads. One or more replicas are *secondaries* — they maintain synchronized copies of the databases by consuming the primary's transaction log stream.

**How synchronization works:**

The primary sends log records to secondaries over a dedicated network endpoint. Each secondary applies those log records to its local copy of the database. This is essentially streaming log shipping, but tightly integrated into the engine with health monitoring and automatic failover support.

**Synchronous vs. Asynchronous Commit:**

This is the central trade-off in AG design.

*Synchronous commit:* The primary does not acknowledge a commit to the client until the log record has been hardened (written to disk) on the secondary. This guarantees zero data loss on failover to that secondary — but adds latency equal to the round-trip to the secondary plus its disk write time. Suitable only for replicas in the same data center or connected by a very low-latency link.

*Asynchronous commit:* The primary acknowledges the commit immediately after hardening locally; the secondary catches up as fast as it can. Zero latency impact on the primary, but there is a *replication lag* — on failover, the secondary may be seconds or minutes behind, meaning some committed transactions are lost. Suitable for geographically distant replicas used for DR, not zero-data-loss HA.

```mermaid
sequenceDiagram
    participant App as Application
    participant P as Primary
    participant S as Secondary

    App->>P: COMMIT
    P->>S: send log record
    S-->>P: log hardened on disk
    P-->>App: commit acknowledged
    Note over P,S: Synchronous — primary waits for the secondary

    App->>P: COMMIT
    P-->>App: commit acknowledged
    P->>S: send log record (async)
    Note over P,S: Asynchronous — secondary catches up later
```

*Synchronous commit trades latency for zero data loss; asynchronous commit trades a lag window for speed.*

**Automatic vs. Manual Failover:**

Automatic failover requires a synchronous-commit secondary and a Windows Server Failover Cluster (WSFC) quorum. The cluster detects that the primary is unhealthy and promotes the synchronous secondary automatically, typically in seconds to a minute or two. No human in the loop.

Manual failover is used for planned maintenance (patch, upgrade) or for failing over to an asynchronous replica when you accept potential data loss and must do so deliberately. You initiate it explicitly with `ALTER AVAILABILITY GROUP ... FAILOVER` or `FORCE_FAILOVER_ALLOW_DATA_LOSS`.

**Readable Secondaries:**

You can configure one or more secondaries to accept read-only connections. This offloads reporting, analytics, and read-heavy workloads from the primary. The secondary is always slightly behind (even in synchronous mode, there is a tiny apply lag), so reads may see slightly older data — acceptable for most reporting workloads, unacceptable for reads that must be consistent with a just-committed write.

Connection routing to readable secondaries is handled by the **AG Listener** — a virtual network name and IP that clients connect to. The listener routes the connection to the primary by default; read-only intent connections (set via `ApplicationIntent=ReadOnly` in the connection string) are routed to a readable secondary automatically.

**Comparing to Related Technologies:**

*Failover Cluster Instances (FCI):* An FCI is a SQL Server instance installed across multiple cluster nodes sharing a single storage volume (typically a SAN or Storage Spaces Direct). Only one node runs the instance at a time; on failure, the instance moves to another node and mounts the shared storage. FCI protects against node failure but not storage failure — if the shared storage fails, all nodes are down. FCI and AG are complementary: you can run an AG across FCIs to get both shared-nothing replication and local HA.

*Log Shipping:* The predecessor to AG. A SQL Agent job copies and restores transaction log backups from a primary to one or more secondaries on a scheduled basis (typically every 15–60 minutes). It is simple, robust, and works across versions — but the secondary is always behind by at least one backup interval, failover is fully manual, and there are no readable secondaries in the AG sense (the restoring database can be opened read-only between restores with `STANDBY` mode). Log shipping is still useful in edge cases: version mismatches, very limited infrastructure, or as a belt-and-suspenders secondary beyond an AG.

### Security and Encryption (Architect-Level Overview)

At the architect level you must make deliberate choices about where data is protected at rest and in transit.

**Transparent Data Encryption (TDE):**

TDE encrypts the database files on disk — data files, log files, and backups — using a Database Encryption Key (DEK) protected by a certificate stored in the master database. It is completely transparent to applications: data is encrypted on write and decrypted on read by the storage engine, with no query or schema changes required. TDE protects against physical media theft; it does not protect against a SQL-authenticated user with SELECT permission reading the data through normal queries.

Key management is critical: if you lose the certificate protecting the DEK, you cannot restore the backup on another server. The certificate must be backed up separately and stored securely (e.g., Azure Key Vault, an HSM, or an encrypted offline store). Forgetting to back up the TDE certificate is a common and catastrophic mistake.

```sql
USE master;
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'StrongPassword!123';
CREATE CERTIFICATE TDE_Cert WITH SUBJECT = 'TDE Certificate';

USE YourDatabase;
CREATE DATABASE ENCRYPTION KEY
    WITH ALGORITHM = AES_256
    ENCRYPTION BY SERVER CERTIFICATE TDE_Cert;
ALTER DATABASE YourDatabase SET ENCRYPTION ON;
```

**Always Encrypted:**

A fundamentally different model. Encryption and decryption happen entirely inside the client application using keys that SQL Server *never sees*. The server stores ciphertext; it cannot read the plaintext even if an attacker has full DBA access. This protects against privileged insiders and compromised DBA credentials. The trade-off: the server cannot filter, sort, or index on encrypted columns in the general case (deterministic encryption supports equality comparisons; randomized encryption supports nothing). Schema and query changes are required.

**Encryption in Transit:**

Force encrypted connections by configuring the SQL Server certificate and setting `Force Encryption = Yes` in the server's network configuration, or enforce it at the listener level. Audit this — unencrypted connections to a production server are a compliance failure regardless of whether the data is encrypted at rest.

**Row-Level Security, Dynamic Data Masking, and Auditing:**

At the architect level you should be aware of these features even if the details live in a security-focused lesson. Row-Level Security filters the rows a user sees based on a predicate function — useful for multi-tenant schemas. Dynamic Data Masking obfuscates data in query results without changing the stored value, useful for limiting exposure to non-privileged users while avoiding schema changes. SQL Server Audit writes granular event records to a target (a file, the Windows event log, or Azure Monitor) and is often required for compliance.

```sql
ALTER TABLE dbo.Customers
ALTER COLUMN Email ADD MASKED WITH (FUNCTION = 'email()');
-- A non-privileged SELECT now returns 'aXXX@XXXX.com' instead of the real address
```

### Platform and Edition Trade-Offs

The "where do I run this?" question is increasingly significant and has no single correct answer.

**On-Premises SQL Server:**

Full control over hardware, networking, storage, and software configuration. You choose everything: NUMA topology, tempdb placement, instant file initialization, lock pages in memory. Highest ceiling for performance tuning. Also highest operational burden: you patch the OS, the engine, and the storage; you manage the cluster; you provision capacity ahead of demand; you physically replace failed hardware. On-prem makes sense when you have regulatory requirements for data residency, existing capital hardware, or workloads with stable, well-understood resource profiles.

**Azure SQL Database:**

A fully managed PaaS offering. Microsoft patches the engine, manages HA (built-in with automatic failover and geo-replication), handles backups, and scales compute and storage independently. You lose access to some DBA-level features (SQL Agent is limited, cross-database queries within the same instance are not available, some T-SQL surface area is absent), and you have less visibility into engine internals. Azure SQL Database is appropriate for greenfield applications where operational simplicity matters and the feature surface is sufficient.

**Azure SQL Managed Instance:**

A PaaS offering that is nearly 100% compatible with on-premises SQL Server — SQL Agent, cross-database queries, CLR, linked servers (with limitations), and most T-SQL surface area are available. It is effectively a managed SQL Server instance. You still do not patch the engine, and HA is built in. Managed Instance is the natural lift-and-shift target for on-prem workloads moving to Azure without a full application rewrite, and it supports Always On-style replication between instances for DR.

**Hybrid Scenarios:**

AG replicas can span on-prem and Azure (cloud witness, Azure replica for DR). This is a common architecture for organizations migrating incrementally or needing an off-site DR copy without a second data center.

**Edition Trade-Offs:**

- *Developer Edition:* Full feature set, not licensed for production.
- *Express Edition:* Free, limited database size and no SQL Agent. For small embedded workloads only.
- *Standard Edition:* Core features, limited to a cap on memory and cores used by the engine. AG is available in Standard with restrictions (fewer replicas, no readable secondaries in older versions — verify current docs for your version).
- *Enterprise Edition:* No artificial resource limits. Full AG feature set including multiple readable secondaries, partitioning, in-memory OLTP at full scale, advanced compression. Required for large-scale HA/DR designs.

### Capacity Planning

Capacity planning at the architect level means sizing three things: compute, storage, and network.

**Compute:** Profile peak concurrent workload. Key metrics are CPU utilization, memory (buffer pool hit ratio, page life expectancy), and IOPS. Buffer pool should fit the working set — the frequently accessed pages. Undersized memory means constant physical reads; oversized memory is waste. NUMA-aware sizing matters on large servers: SQL Server is NUMA-aware but misconfiguration (soft-NUMA, maxdop misalignment) degrades throughput.

**Storage:** Size for data growth (with room to spare — log file autogrowth events under load are a performance hazard), backup landing zones, and tempdb. Separate spindles or volumes for data, log, tempdb, and backups is still best practice even on all-flash arrays because it enables independent I/O prioritization and avoids contention. Log writes are sequential; data reads are random — they benefit from different storage characteristics.

**Network:** AG synchronous replicas need low-latency, high-bandwidth links. Measure round-trip latency and available bandwidth before committing to synchronous commit — even a few milliseconds of additional round-trip translate directly into commit latency on a busy OLTP system. Asynchronous replicas are more tolerant of higher-latency links.

---

## The Workflow (Copy This)

This is the end-to-end sequence for designing, implementing, and proving an HA/DR architecture. Work through it in a lab environment before applying it to production.

### Phase 1: Gather the Requirements

**Step 1.** Interview the business stakeholders and document explicit answers to:
- What is the maximum acceptable data loss? (minutes, hours, zero) — this is your RPO.
- What is the maximum acceptable downtime per incident? — this is your RTO.
- What failure modes must be survived automatically vs. manually?
- Are there compliance requirements (SOC 2, HIPAA, PCI) that mandate specific controls?
- What is the maintenance window, if any?

Write these down as a table. Do not proceed until they are explicit and signed off.

### Phase 2: Choose the Recovery Model and Backup Schedule

**Step 2.** Map RPO to recovery model:
- RPO = zero data loss: Full recovery model, synchronous AG replica.
- RPO = minutes: Full recovery model, log backups every N minutes.
- RPO = hours: Full or bulk-logged, differential backups.
- RPO = daily: Simple model is potentially acceptable (but think carefully).

**Step 3.** Design the backup schedule. A typical production schedule for a full-recovery OLTP database:
- Full backup: Weekly (Sunday night, off-peak)
- Differential backup: Daily (every night except the full-backup night)
- Log backup: Every 15 minutes (or every 5 minutes if RPO demands it)

Document retention: keep enough backups to restore to any point within your required retention window (often 30 days for compliance). Store backups off-site or in a different availability zone — a backup on the same SAN as the primary does not protect against storage failure.

**Step 4.** Set the recovery model:

```sql
ALTER DATABASE [YourDatabase] SET RECOVERY FULL;
```

Immediately take a full backup after changing the recovery model — changing from Simple to Full starts a new log chain, but the chain is not usable for PITR until after a full backup completes.

**Step 5.** Create backup jobs (SQL Agent or a backup tool of your choice):

```sql
-- Full backup
BACKUP DATABASE [YourDatabase]
TO DISK = N'\\backup-share\YourDatabase\FULL\YourDatabase_FULL_20240101.bak'
WITH COMPRESSION, STATS = 10, CHECKSUM;

-- Differential backup
BACKUP DATABASE [YourDatabase]
TO DISK = N'\\backup-share\YourDatabase\DIFF\YourDatabase_DIFF_20240101.bak'
WITH DIFFERENTIAL, COMPRESSION, STATS = 10, CHECKSUM;

-- Log backup
BACKUP LOG [YourDatabase]
TO DISK = N'\\backup-share\YourDatabase\LOG\YourDatabase_LOG_20240101_0000.bak'
WITH COMPRESSION, STATS = 10, CHECKSUM;
```

Always use `WITH CHECKSUM` — it writes a checksum that `RESTORE VERIFYONLY` can validate without actually restoring. Run `RESTORE VERIFYONLY` on a sample of backups regularly.

### Phase 3: Perform a Point-in-Time Restore Drill

**Step 6.** Choose a restore target time. Use a time in the middle of a recent window (not right at a backup boundary). Document it: `TARGET_TIME = '2024-01-15 14:37:22'`.

**Step 7.** Identify the backup chain that covers your target time by querying `msdb`:

```sql
SELECT bs.database_name, bs.backup_start_date, bs.backup_finish_date,
       bs.type, bmf.physical_device_name,
       bs.first_lsn, bs.last_lsn
FROM msdb.dbo.backupset bs
JOIN msdb.dbo.backupmediafamily bmf
    ON bs.media_set_id = bmf.media_set_id
WHERE bs.database_name = 'YourDatabase'
  AND bs.backup_start_date >= DATEADD(day, -7, GETDATE())
ORDER BY bs.backup_start_date;
```

Identify: the most recent full before `TARGET_TIME`, the most recent differential after that full and before `TARGET_TIME`, and all log backups from that differential through `TARGET_TIME`.

**Step 8.** Restore to a test server (never restore over production in a drill):

```sql
-- 1. Restore full
RESTORE DATABASE [YourDatabase_Drill]
FROM DISK = N'\\backup-share\...\FULL\...'
WITH MOVE 'YourDatabase' TO 'D:\Data\YourDatabase_Drill.mdf',
     MOVE 'YourDatabase_log' TO 'L:\Log\YourDatabase_Drill_log.ldf',
     NORECOVERY, STATS = 10;

-- 2. Restore differential
RESTORE DATABASE [YourDatabase_Drill]
FROM DISK = N'\\backup-share\...\DIFF\...'
WITH NORECOVERY, STATS = 10;

-- 3. Restore log backups in sequence (repeat for each log backup)
RESTORE LOG [YourDatabase_Drill]
FROM DISK = N'\\backup-share\...\LOG\...'
WITH NORECOVERY, STATS = 10;

-- 4. Final restore to exact point in time, then bring online
RESTORE LOG [YourDatabase_Drill]
FROM DISK = N'\\backup-share\...\LOG\...'
WITH STOPAT = '2024-01-15 14:37:22', RECOVERY, STATS = 10;
```

**Step 9.** Validate the restored database: query a table, check row counts against expectations, verify the timestamp of the most recent record is before your target time. Document what you found and whether it meets the RPO.

### Phase 4: Configure Always On Availability Groups

**Step 10.** Prerequisites:
- Windows Server Failover Clustering (WSFC) configured with all nodes as cluster members.
- SQL Server installed on all replica nodes with the same edition and a compatible version.
- Endpoints created on each instance for AG communication:

```sql
CREATE ENDPOINT [Hadr_endpoint]
    STATE = STARTED
    AS TCP (LISTENER_PORT = 5022)
    FOR DATA_MIRRORING (ROLE = ALL, ENCRYPTION = REQUIRED ALGORITHM AES);

GRANT CONNECT ON ENDPOINT::[Hadr_endpoint] TO [domain\SQLServiceAccount];
```

**Step 11.** On the primary replica, create the Availability Group:

```sql
CREATE AVAILABILITY GROUP [AG_Production]
WITH (
    AUTOMATED_BACKUP_PREFERENCE = SECONDARY,
    DB_FAILOVER = ON,
    FAILURE_CONDITION_LEVEL = 3
)
FOR DATABASE [YourDatabase]
REPLICA ON
    N'SQL-PRIMARY' WITH (
        ENDPOINT_URL = N'TCP://SQL-PRIMARY.domain.com:5022',
        AVAILABILITY_MODE = SYNCHRONOUS_COMMIT,
        FAILOVER_MODE = AUTOMATIC,
        SEEDING_MODE = AUTOMATIC,
        SECONDARY_ROLE (ALLOW_CONNECTIONS = NO)
    ),
    N'SQL-SECONDARY' WITH (
        ENDPOINT_URL = N'TCP://SQL-SECONDARY.domain.com:5022',
        AVAILABILITY_MODE = SYNCHRONOUS_COMMIT,
        FAILOVER_MODE = AUTOMATIC,
        SEEDING_MODE = AUTOMATIC,
        SECONDARY_ROLE (ALLOW_CONNECTIONS = READ_ONLY)
    ),
    N'SQL-DR' WITH (
        ENDPOINT_URL = N'TCP://SQL-DR.domain.com:5022',
        AVAILABILITY_MODE = ASYNCHRONOUS_COMMIT,
        FAILOVER_MODE = MANUAL,
        SEEDING_MODE = AUTOMATIC,
        SECONDARY_ROLE (ALLOW_CONNECTIONS = READ_ONLY)
    );
```

**Step 12.** On each secondary, join the AG:

```sql
ALTER AVAILABILITY GROUP [AG_Production] JOIN;
ALTER AVAILABILITY GROUP [AG_Production] GRANT CREATE ANY DATABASE;
```

With `SEEDING_MODE = AUTOMATIC` (direct seeding), SQL Server seeds the secondary databases automatically over the network without requiring you to restore a backup manually first. On large databases, this is slow — for very large databases, use manual seeding (restore a backup and then join).

**Step 13.** Create the AG Listener:

```sql
ALTER AVAILABILITY GROUP [AG_Production]
ADD LISTENER N'AG-Listener' (
    WITH IP ((N'10.0.0.100', N'255.255.255.0')),
    PORT = 1433
);
```

Application connection strings should point to the listener name, not individual server names. This is how failover is transparent to the application.

**Step 14.** Monitor AG health:

```sql
-- Overall replica health
SELECT ag.name, ar.replica_server_name,
       ars.role_desc, ars.operational_state_desc,
       ars.connected_state_desc, ars.synchronization_health_desc
FROM sys.availability_groups ag
JOIN sys.availability_replicas ar ON ag.group_id = ar.group_id
JOIN sys.dm_hadr_availability_replica_states ars ON ar.replica_id = ars.replica_id;

-- Database-level synchronization state
SELECT DB_NAME(drs.database_id) AS database_name,
       ar.replica_server_name,
       drs.synchronization_state_desc,
       drs.synchronization_health_desc,
       drs.log_send_queue_size,    -- KB behind on primary
       drs.redo_queue_size,        -- KB not yet applied on secondary
       drs.log_send_rate,
       drs.redo_rate
FROM sys.dm_hadr_database_replica_states drs
JOIN sys.availability_replicas ar ON drs.replica_id = ar.replica_id;
```

`log_send_queue_size` and `redo_queue_size` are your replication lag indicators. If these are consistently large, the secondary cannot keep up — a signal of a network or I/O bottleneck on the secondary.

### Phase 5: Perform a Failover Drill

**Step 15.** Verify synchronization health before the drill — both synchronous replicas should show `SYNCHRONIZED`.

**Step 16.** Planned manual failover (used for maintenance, zero data loss):

```sql
-- Run on the TARGET secondary you are failing over TO
ALTER AVAILABILITY GROUP [AG_Production] FAILOVER;
```

This performs a clean handover: the primary quiesces writes, flushes the log to the secondary, the secondary applies remaining log, and then promotes itself to primary. The original primary becomes a secondary. Connection time lost is typically a few seconds to under a minute.

**Step 17.** Verify post-failover state: which node is now primary? Are all replicas reconnected and synchronizing?

**Step 18.** Fail back (optional, if you want to restore the original layout):

```sql
-- Run on the original primary (now secondary), failing it back to primary
ALTER AVAILABILITY GROUP [AG_Production] FAILOVER;
```

**Step 19.** Document the drill: time from initiating failover to application reconnection, any errors observed, and whether actual RTO was within budget. This documentation is the deliverable that proves your design works.

---

## Produce the Artifact

Fill in this template for your target database. This is the HA/DR design document you hand to an operations team or include in a runbook.

```
=== HA/DR DESIGN DOCUMENT ===

Database: [Name]
Date of last review: [Date]
Reviewer: [Name]

--- REQUIREMENTS ---
RPO (max data loss):          [e.g., 5 minutes]
RTO (max downtime):           [e.g., 30 seconds for automatic failover, 4 hours for DR site]
Failure modes covered:
  - Single node failure:      [Automatic / Manual]
  - Data center failure:      [Automatic / Manual / Not covered]
  - Accidental data deletion: [PITR to N minutes]
  - Ransomware/corruption:    [Offline backup at N hours old]
Compliance requirements:      [e.g., SOC 2 Type II — 30-day retention]

--- RECOVERY MODEL ---
Model: FULL
Rationale: [Required for log backups and PITR to meet N-minute RPO]

--- BACKUP SCHEDULE ---
Full backup:        Weekly, Sunday 02:00 UTC
                    Retention: 4 weeks
                    Destination: \\backup-server\prod\FULL (also replicated to Azure Blob)
Differential:       Daily (Mon–Sat) 02:00 UTC
                    Retention: 7 days
                    Destination: \\backup-server\prod\DIFF
Log backup:         Every 15 minutes, 24x7
                    Retention: 7 days
                    Destination: \\backup-server\prod\LOG
Verify:             RESTORE VERIFYONLY on random sample weekly (automated)
Off-site:           Azure Blob Storage, GRS redundancy, immutable blob policy

--- ALWAYS ON TOPOLOGY ---
Availability Group: AG_Production
Listener:           AG-Listener.domain.com, port 1433

Replica 1 (Primary):
  Server:           SQL-PRIMARY (FCI on nodes SQL-01, SQL-02)
  Site:             Primary Data Center
  Commit mode:      Synchronous
  Failover mode:    Automatic
  Readable:         No

Replica 2 (Local HA):
  Server:           SQL-SECONDARY
  Site:             Primary Data Center (different rack)
  Commit mode:      Synchronous
  Failover mode:    Automatic
  Readable:         Yes (reporting workloads)

Replica 3 (DR):
  Server:           SQL-DR
  Site:             Secondary Data Center / Azure
  Commit mode:      Asynchronous
  Failover mode:    Manual (force failover with data loss accepted)
  Readable:         Yes (off-hours reporting)

Expected RPO at DR failover: Replication lag at time of failure (monitor redo_queue_size)
Expected RTO at DR failover: ~15 minutes (manual, DNS TTL flush, app reconnect)

--- PITR DRILL (last performed) ---
Date:               [Date]
Target timestamp:   [Timestamp]
Restored to:        [Test server name]
Duration:           [Minutes from start to database online]
Data validated:     [Yes/No — what was checked]
Result:             [PASS / FAIL — met RPO?]

--- FAILOVER DRILL (last performed) ---
Date:               [Date]
Type:               [Planned manual / Forced]
From:               [Replica name]
To:                 [Replica name]
Application outage: [Seconds]
Data loss:          [None / N rows / N seconds of transactions]
Result:             [PASS / FAIL — met RTO?]

--- OUTSTANDING RISKS ---
[List anything not covered: e.g., "No automatic failover to DR site — manual runbook required"]
[List monitoring gaps: e.g., "No alert on log_send_queue_size > 500 MB"]
```

---

## Pitfalls

**Pitfall 1: Switching from Simple to Full and assuming PITR is immediately available.**

Changing `RECOVERY FULL` starts logging all transactions, but there is no log chain yet. You cannot perform a PITR until *after* the first full backup completes under the new model. If you change the model and then wait a week for the next scheduled full, you have a week-long blind spot. Fix: always take an immediate full backup after switching to Full recovery.

**Pitfall 2: Forgetting to back up the TDE certificate.**

If you enable TDE and later need to restore the database to a new server, you will need the certificate that encrypted the DEK. SQL Server will refuse to restore without it. The certificate is stored in the master database; if you only back up user databases, it is not included. Fix: add a job that backs up the TDE certificate (and its private key with a strong password) to a secure, separate location whenever the certificate is created or rotated.

**Pitfall 3: Treating a log backup failure as a minor alert.**

If a log backup fails and no one notices, the log chain breaks silently. The next time you need PITR, you can only restore to the last successful log backup before the gap — which may be hours before the failure. Fix: make log backup failures a P1 alert, not a warning email. The log chain is the most critical piece of your recovery infrastructure.

**Pitfall 4: Log file growing unboundedly on a Full recovery database.**

Switching to Full recovery without scheduling log backups causes the log to never truncate. The VLFs fill up, autogrowth events fire, and eventually you run out of disk space. Fix: schedule log backups before switching the recovery model in production. If you discover an unexpectedly large log file, do not simply shrink it — take a log backup first (to truncate the inactive portion), then shrink if needed, and investigate why backups were not running.

**Pitfall 5: Configuring synchronous commit to a high-latency replica.**

Adding a DR replica in a geographically distant data center as synchronous commit adds the full round-trip latency (plus disk write) to every commit. A 40ms round-trip becomes 40ms of commit overhead — catastrophic for an OLTP system doing thousands of commits per second. Fix: distant DR replicas must be asynchronous commit. Only co-located or near-datacenter replicas should be synchronous. Design the topology with explicit latency measurements before committing.

**Pitfall 6: Relying on application-level connection strings that bypass the AG Listener.**

If applications connect directly to the primary server name rather than the AG Listener, failover is not transparent — the application will fail to connect until it is reconfigured to point at the new primary. Fix: mandate the AG Listener in all connection strings. Use the `MultiSubnetFailover=True` connection string parameter for faster failover detection across subnets.

**Pitfall 7: Never actually running a restore or failover drill.**

The most dangerous pitfall. Many organizations configure backups and AGs and then never test them. The backup jobs run for months; the AGs stay green. Then a real failure occurs and the team discovers: the backup destination ran out of space six weeks ago, the chain is broken, or the failover works but the application cannot reconnect because the listener was misconfigured. Fix: schedule mandatory restore drills quarterly and failover drills semi-annually, with documented results. Treat a failed drill the same as a production incident.

**Pitfall 8: Misunderstanding `AUTOMATED_BACKUP_PREFERENCE`.**

Setting `AUTOMATED_BACKUP_PREFERENCE = SECONDARY` in the AG definition does not automatically move backups to the secondary — it only sets a preference that your backup jobs must check and honor. If your backup scripts do not query `sys.fn_hadr_backup_is_preferred_replica()`, they will still run on the primary. Fix: include a check in every backup script that skips execution if the local instance is not the preferred replica for backups.

```sql
IF sys.fn_hadr_backup_is_preferred_replica('YourDatabase') = 0
BEGIN
    PRINT 'Not the preferred replica — skipping backup.';
    RETURN;
END
```

---

## Terms Used

**RPO (Recovery Point Objective):** The maximum amount of data loss (measured in time) a business is willing to accept. An RPO of 15 minutes means you must be able to restore to within 15 minutes of a failure.

**RTO (Recovery Time Objective):** The maximum acceptable downtime after a failure. An RTO of 30 seconds requires automatic failover; an RTO of 4 hours allows for manual DR procedures.

**Recovery model:** A database-level setting (Simple, Full, Bulk-Logged) that controls whether the transaction log is truncated automatically or preserved for log backups and PITR.

**Full backup:** A complete snapshot of the database at a point in time, including enough log to make it consistent. Self-contained for restore.

**Differential backup:** Contains all data pages changed since the most recent full backup. Must be preceded by a full restore.

**Log backup:** Contains transaction log records since the previous log backup. Forms a chain that enables point-in-time recovery.

**Log chain:** An unbroken sequence of log backups. Breaking the chain (missing backup, switching to Simple) limits recovery to the point before the break.

**LSN (Log Sequence Number):** A monotonically increasing number assigned to each log record. SQL Server uses LSNs to verify log chain continuity during restore.

**Point-in-Time Restore (PITR):** Restoring a database to a specific timestamp within a valid log chain, using `WITH STOPAT`.

**Always On Availability Group (AG):** A SQL Server HA/DR feature that replicates a group of databases to one or more secondary replicas via log stream synchronization, with automatic or manual failover support.

**Synchronous commit:** An AG commit mode that guarantees zero data loss — the primary waits for the secondary to harden the log before acknowledging the commit. Adds latency.

**Asynchronous commit:** An AG commit mode where the primary acknowledges commits without waiting for the secondary. No latency impact, but potential data loss on failover equal to replication lag.

**AG Listener:** A virtual network name and IP that routes client connections to the current primary (or a readable secondary for read-intent connections) regardless of which node is currently primary.

**Readable secondary:** An AG secondary configured to accept read-only connections, offloading reporting workloads from the primary.

**Failover Cluster Instance (FCI):** A SQL Server instance spread across cluster nodes sharing storage. Protects against node failure; does not protect against storage failure.

**Log shipping:** A legacy HA mechanism that periodically copies and restores log backups from a primary to secondaries. Simple but slow to fail over and always behind by at least one interval.

**TDE (Transparent Data Encryption):** Encrypts database files on disk using a key hierarchy rooted in a certificate. Transparent to applications; protects against physical media theft.

**Always Encrypted:** Client-side encryption where the server never sees plaintext. Protects against privileged insiders. Requires application and schema changes.

**Direct seeding:** An AG seeding mode where the engine automatically seeds secondary databases over the network without a manual backup-and-restore step.

**WSFC (Windows Server Failover Cluster):** The Windows clustering layer that AG and FCI depend on for quorum, health monitoring, and automatic failover coordination.

**Quorum:** The WSFC mechanism for determining whether enough cluster nodes are healthy to allow automatic failover. Losing quorum prevents failover and can take the cluster offline.

**Azure SQL Managed Instance:** A fully managed PaaS SQL Server deployment on Azure with near-complete on-premises compatibility, including SQL Agent, cross-database queries, and most T-SQL surface area.

---

## Going Deeper

You have reached the top of the SQL Server curriculum. The skills that compound most from here:

**Production operations:** Study wait statistics deeply — `sys.dm_os_wait_stats` and `sys.dm_exec_requests` tell you what the server is waiting for in real time. Bob Ward's "SQL Server Internals" series and Paul Randal's work on waits and latches are the canonical references.

**Azure SQL:** If you are moving workloads to the cloud, study Azure SQL Managed Instance's built-in HA architecture (it uses AG internally, but the topology is managed for you), geo-replication, and auto-failover groups. Microsoft's "Mission Critical" tier in Azure SQL Database provides a three-replica synchronous AG under the hood.

**Kubernetes and containers:** SQL Server runs on Linux and in containers. The operational model for containerized SQL Server (persistent volumes, operator-managed AGs via the SQL Server Operator for Kubernetes) is a growing deployment pattern — worth understanding if your organization is Kubernetes-native.

**Chaos engineering:** The ultimate test of a resilient system is deliberate failure injection. Study tools and practices for injecting failures in a controlled way — killing replicas, corrupting network links, saturating I/O — and verifying that your system recovers within stated objectives. An architecture that has never been deliberately broken is an architecture you do not truly trust.

**The bridge to what comes after this curriculum:** SQL Server mastery is a foundation, not a ceiling. The architects who operate the most critical systems spend as much time on process as on technology — change management, runbook discipline, blameless post-mortems, and capacity forecasting. The technical skills you have built through this curriculum are the prerequisite; the operating discipline is what makes those skills matter in production.
