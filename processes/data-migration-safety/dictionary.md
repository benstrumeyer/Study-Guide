# Data Migration Safety — Expand/Contract, Backfills & Reconciliation — Dictionary

Every term used in this guide, defined plainly so you can speak precisely under pressure.

### Append-only crosswalk

A mapping table that records the link between each source system's local ID and the canonical UUID for that human. Rows are only ever inserted — never updated or deleted — so the lineage of every identity decision is permanent and auditable even after source systems are retired.

### Backfill

The process of populating a newly added column or table with values derived from data that already exists in the database. A safe backfill runs in throttled, idempotent, resumable batches rather than one giant statement so it cannot lock the table, cannot be interrupted without loss of progress, and can be retried safely if it fails midway.

### Big-bang migration

A migration strategy that cuts every system over to the new shape in a single pass. It is the high-risk anti-pattern because a partial failure during the cutover leaves the estate in an inconsistent state with no clean rollback path — especially dangerous when PII and consent records are involved.

### Blast radius

The scope of damage if a change goes wrong: could be a single row, a single integration, a single tool, or the entire GEG panel estate. Expand/contract discipline and human-approval gates exist specifically to keep blast radius small and contained at each step.

### Canonical UUID (panelist_uuid)

The single, stable, system-generated identifier minted for one real human after identity resolution has concluded. It becomes the foreign key that all satellite systems (incentives, survey, video, CRM) reference, so the panel record stays coherent across the whole SaaS estate even if source-system IDs change.

### Consent owner

The person who legally authorized data collection for a given record. For a minor, the consent owner is the guardian, not the child. The consent owner must be modeled as a distinct entity from the data subject so that COPPA provenance can be proved and so that the guardian relationship survives any restructuring of the panelist record.

### Contract phase

The final step of an expand/contract migration, in which the old schema shape is stopped and removed only after the new shape has been fully validated in production. It is effectively a one-way door: you pass through it only once you are certain you never need to go back.

### COPPA provenance

The auditable chain of evidence proving that a legal guardian explicitly and validly consented to a specific child's participation in data collection. If guardian and child records are collapsed into a single row during a migration, this chain is destroyed and cannot be reconstructed, creating legal exposure for the GEG panel.

### Cursor (keyset pagination)

An ordered key — typically a primary key or timestamp — used to walk a large table in stable, resumable batches. It is preferred over OFFSET pagination because OFFSET performance degrades as the table grows and because a cursor can be persisted so a crashed job restarts exactly where it stopped rather than from the beginning.

### Data subject

The person whose data is actually collected — for a minor panelist, the child. The data subject must be modeled separately from the consent owner so that rights requests (access, erasure) and COPPA obligations can be handled correctly for each party independently.

### DPO (Data Protection Officer)

The human accountable for data-protection decisions at an organization. In a migration, the DPO is the person who dispositions quarantined or sensitive records — deciding whether they are migrated, deleted, or retained under legal hold — rather than allowing that decision to happen automatically.

### Dual-read

A migration phase in which application code reads from the new schema shape but falls back to the old shape if the new one returns an unexpected result. It lets you validate the new path under real traffic without breaking reads if something is wrong, and it can be switched off cleanly once confidence is established.

### Dual-write

A migration phase in which every write goes to both the old schema shape and the new one simultaneously. Either shape can serve as authoritative during this window, which means a rollback requires only flipping a flag rather than reversing data transformations — an essential safety property when participant payment records are in flight.

### Expand/contract (parallel change)

A safe schema-change pattern with four stages: (1) expand — add the new shape alongside the old; (2) backfill — populate the new shape from existing data; (3) switch — move reads then writes onto the new shape; (4) contract — remove the old shape. Every stage is independently reversible up until the contract phase, which is why it is the standard for any migration touching live panelist data.

### Forward/backward compatibility

The property of application code that allows it to work correctly with both the old schema shape and the new one during the migration overlap window. It means schema changes and code deployments can be sequenced independently, so a bad code deploy does not force an emergency schema rollback and vice versa.

### Human-approval gate

A required human sign-off that must be recorded before any destructive or participant-facing migration step executes. The decision — approve or decline — is logged with timestamp and identity. This is the decline-before-execute philosophy applied to data: no automated process can unilaterally touch PII, delete records, or trigger participant payments without a human in the loop.

### Idempotent

Describes an operation that produces the same outcome no matter how many times it is run. A backfill that inserts a row only if it does not already exist is idempotent; one that always inserts is not. Idempotency is what makes it safe to retry or resume a failed migration without fear of double-writing incentive payments or duplicating consent records.

### Identity resolution

The process of determining that two or more records in different source systems represent the same real human being and assigning them a single canonical UUID. It is the prerequisite step before any cross-system consolidation can happen safely, and its outputs are permanent decisions that must be logged.

### In-place schema change

Altering a live table's structure directly with a DDL statement such as `ALTER TABLE`. On large tables this is dangerous because the database may hold a lock for the full duration of the rewrite, blocking all reads and writes — potentially taking the entire panel integration offline — and because there is no rollback once the alter completes.

### Kill switch

A mechanism to stop a running backfill or migration pipeline immediately and cleanly when monitoring signals turn bad. It might be a feature flag, a database row checked at the top of each batch loop, or a queue drain. Without one, a runaway job can continue consuming database resources or corrupting data long after the problem is spotted.

### Ledger reconciliation

Summing every money-touching record — incentive payments, gift card issuances, reward credits — across source and destination and diffing the totals. Any discrepancy is treated as a bug to be investigated, not rounding error to be dismissed, because underpaying or double-paying panelists is both a financial and a trust failure.

### Lineage

The traceable record of where each piece of data came from: which source system, which original ID, which crosswalk entry, and which consent relationship authorized its collection. Lineage is preserved through the append-only crosswalk and must survive every migration step so that audit questions years later can still be answered.

### Locking statement

A DDL or DML statement that holds an exclusive lock on a table for the entire duration of its execution. Because the lock duration scales with the number of rows, a locking statement on a large panelist table can block every other query — surveys, incentive lookups, profile reads — for minutes or longer.

### Long-running operation

Any migration job whose runtime grows with data size rather than remaining fixed. Long-running operations require batching to avoid locks, throttling to avoid starving live traffic, progress tracking to enable monitoring, resumability to survive crashes, and a kill switch to stop safely when something goes wrong.

### Probabilistic match

An identity-resolution decision based on fuzzy similarity — matching on name, email pattern, or behavioral signals — rather than a verified shared key. Probabilistic matches are always routed to human review before a canonical UUID is assigned; they are never auto-merged, because incorrectly collapsing two real people destroys consent provenance for both.

### Quarantine

An isolated, access-controlled holding area where records that fail migration checks are placed instead of being auto-migrated or auto-deleted. Records in quarantine await explicit human or DPO disposition. Quarantine exists so that pre-compliance PII, orphaned biometric data, and check-failing records cannot silently disappear or silently enter the new system.

### Reconciliation

The explicit, re-runnable process of proving that source and destination agree — by row count, by ledger sum, by sampled spot checks — before the migration is trusted and before the old shape is removed. Reconciliation is not a one-time checkpoint; it should be re-run after every significant batch and again immediately before the contract phase.

### Replayable pipeline

A migration built from discrete, checkpointed stages where each stage reads from a durable artifact (a staged export, a checkpoint file, a queue) rather than directly from the live source. Any stage can be re-run independently without re-touching live production systems, which means a failure in stage 4 does not require re-exporting from the CRM at 2 a.m.

### Resumable

A backfill or migration job that persists its current cursor position to durable storage after each batch. If the job crashes or is killed, it restarts from the last saved cursor rather than from row zero, so no batch is re-processed unnecessarily and no progress is lost.

### Reversibility

The property of a migration step that allows it to be undone cleanly without data loss or inconsistency. The expand/contract pattern is designed so that each step — adding a column, backfilling, switching reads, switching writes — is individually reversible until the final contract phase. A step that cannot be reversed should not be taken without a human-approval gate and documented rollback plan.

### Row-count reconciliation

Verifying that the total number of source records equals the sum of successfully migrated records, intentionally skipped records, and quarantined records, with zero unexplained difference. An unexplained gap means a record was lost in transit — potentially a panelist's consent record or payment history.

### Staging area

A dedicated location — typically a separate schema, bucket, or database — where each source system's raw export is landed verbatim and left untouched. Transformations and migrations read from the staging area, not from live sources, so the production CRM, survey tool, or incentive platform is read only once and is not hit repeatedly by a long-running pipeline.

### Switch reads / switch writes

The two middle phases of expand/contract. Switch reads moves application read queries from the old shape to the new one while still writing to both. Switch writes then moves write queries to the new shape only. Separating these two switches means a read-side problem can be rolled back without touching write behavior, and vice versa.

### Throttle

A deliberate pause between backfill batches — measured in milliseconds or seconds — so that the migration job does not consume all available database I/O and starve live queries. On a panel platform where survey responses and incentive lookups are happening continuously, an unthrottled backfill can look identical to a denial-of-service attack from the database's perspective.

### Toxic data

Records that cannot safely be auto-migrated or auto-deleted: pre-compliance PII collected before a privacy policy applied, biometric video with no surviving consent chain, or records that fail referential-integrity checks. Toxic data goes to quarantine for DPO disposition; it is never silently dropped and never silently moved into the new system.
