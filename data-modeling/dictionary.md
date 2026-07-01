# Data Modeling & Consistency — The Schema Is the Contract That Outlives Everything — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and arranged roughly alphabetically.

---

- **ACID**: Atomicity, consistency, isolation, durability — the four guarantees a transactional database provides. Atomicity means a transaction commits fully or not at all; consistency means only valid data is written; isolation means concurrent transactions do not see each other's in-progress changes (to a degree controlled by the isolation level); durability means a committed write survives crashes.

- **Adjacency list**: A way to store a tree by giving each node a reference to its parent row. The structure is simple to write and understand but requires recursive queries (or recursive CTEs) to traverse more than one level at a time.

- **Aggregate**: A cluster of related data that changes together, shares a single consistency requirement, and is owned by exactly one transaction or write unit. The canonical example in domain-driven design is an Order together with its OrderLines — they must stay consistent as a group, not independently.

- **Aggregate boundary**: The explicit line separating what belongs inside one aggregate from data that is better kept in a separate aggregate. Crossing this boundary means choosing between a distributed transaction (expensive) or eventual consistency (complex); keeping writes inside one aggregate keeps them simple and cheap.

- **Append-only**: A modeling style in which facts are only ever inserted, never updated in place. The past remains immutable and fully auditable; current state is derived from the full history.

- **At-least-once delivery**: A messaging guarantee that a relay or broker will deliver an event at least once, which means duplicates are possible. Consumers must be idempotent to handle them safely.

- **Attribute**: A single fact stored about an entity, mapped to a column in a relational table or a field in a document. "Order total" is an attribute of an Order entity.

- **Audit log**: A record of who changed what data and when. The cleanest audit logs are append-only and immutable — they gain new rows but existing rows are never updated or deleted.

- **Backward compatibility**: Evolving a schema or event shape so that existing consumers continue to work without modification. The typical rule is to add optional fields rather than removing or repurposing existing ones.

- **Backfill**: Populating the new column or table introduced during an expand-contract migration with data from existing historical rows. Backfills are ideally run in small, throttled batches to avoid locking or overwhelming the database.

- **BCNF (Boyce-Codd Normal Form)**: A stricter variant of third normal form that addresses certain key anomalies 3NF does not catch. Every determinant in the table must be a candidate key; if any non-key column determines part of a key, BCNF is violated.

- **Bitemporal**: A modeling approach that tracks both valid-time (when a fact was true in the real world) and transaction-time (when the database recorded knowing the fact). A bitemporal model can answer "what did the system believe on date X about a fact that was true during period Y?"

- **Cardinality**: How many of one entity relate to how many of another — one-to-one, one-to-many, or many-to-many. Getting cardinality right is the first step in choosing the correct table structure for a relationship.

- **Choreography**: A saga coordination style where each service simply reacts to events published by the previous step, with no central coordinator orchestrating the sequence. Choreography is loosely coupled but harder to trace and debug than orchestration.

- **Class-table inheritance**: A polymorphic storage strategy that keeps a base table for shared columns and adds a separate table per subtype for subtype-specific columns. Structure is clean and constraints are strong, but reads that need all columns require a join.

- **Closure table**: A polymorphic tree-storage strategy using a separate table that records every ancestor-descendant pair in the tree, not just parent-child pairs. Ancestry queries are fast and flexible at the cost of additional storage and more complex writes.

- **Compensating action**: An operation that semantically undoes a previously committed saga step when a later step fails. Because the original step already committed, the compensation must be a new write (a credit, a cancellation) rather than a rollback.

- **Concrete-table inheritance**: A polymorphic storage strategy that creates a completely separate table for each concrete subtype, duplicating any shared columns. Reads require no joins, but schema changes to shared structure must be applied to every table.

- **Consistency (ACID)**: The guarantee that a committed transaction leaves the database in a state that satisfies all defined constraints, triggers, and rules — not an arbitrary or partially applied state.

- **Cutover**: The moment in an expand-contract migration when reads (and official authority) are switched from the old shape to the new. A well-executed cutover is typically gated behind a feature flag so it can be instantly reversed.

- **Dedup key**: A unique identifier — usually an event ID or idempotency token — that a consumer records in its own store after processing an event, allowing it to detect and safely discard duplicate deliveries.

- **Deletion anomaly**: A data-integrity problem in an under-normalized schema where removing one fact silently destroys another unrelated fact that happened to share the same row.

- **Denormalization**: Deliberately duplicating or precomputing data to make reads faster, at the explicit cost of having to keep copies in sync. Denormalization is a loan: the interest rate is the operational burden of maintaining consistency between copies.

- **Derived value**: A value that can be computed from other stored data — for example, a subtotal derived from quantity times unit price. A derived value that drifts is merely a stale cache; a source-of-truth value that drifts is silent corruption.

- **Destructive lock**: A schema-change operation (such as adding a NOT NULL column without a default on a large table) that acquires a lock blocking all reads or writes until the operation completes. Zero-downtime migrations are designed to sequence around destructive locks.

- **Dirty read**: Reading another transaction's uncommitted data. If that transaction later rolls back, the reader acted on data that never officially existed — a violation only possible at READ UNCOMMITTED.

- **Document model**: A storage model in which data is kept as self-contained, nested documents (JSON, BSON, etc.) optimized for reading and writing a whole aggregate in a single operation. Relationships between aggregates require application-level joins.

- **Dual-write**: Writing the same change to two destinations — for example, the old and new columns during a migration. Dual-write is fragile: a crash between the two writes leaves them inconsistent.

- **Dual-write problem**: The failure mode that arises when a service writes to a database and then separately publishes an event, and a crash between the two leaves them out of sync. The transactional outbox pattern is the standard fix.

- **Eager loading**: Fetching related data up front in one query (or a small fixed number of queries) so the application does not need to issue a query per row when it accesses that data later. The antidote to the N+1 problem.

- **Entity**: A thing in the domain that you need to store data about — a User, an Order, a Product. In a relational model an entity becomes a table; in a document model it becomes a document or a collection.

- **Event sourcing**: Storing the sequence of state-changing events as the primary source of truth, and deriving current state by replaying those events. The history is immutable and fully auditable; rebuilding state from scratch is always possible.

- **Event versioning**: Assigning explicit version identifiers to event schemas so that consumers can detect which shape they are receiving and evolve independently when the shape changes.

- **Eventual consistency**: A model in which replicas, caches, or services are not required to be consistent at the instant of a write but are guaranteed to converge to a consistent state after some finite delay. Tolerating that delay is the price of high availability without distributed transactions.

- **Exclusive arc**: A polymorphic technique that places multiple nullable typed foreign keys on a row (one per possible target type) and enforces with a check constraint that exactly one is non-null. It avoids a polymorphic column but widens the table for each new type added.

- **Expand-contract**: A safe migration pattern that first adds the new shape alongside the old (expand), runs both shapes in parallel while backfilling and verifying, and finally removes the old shape (contract). Every step is reversible; also called parallel-change.

- **Explicit lock**: A deliberately acquired database lock on specific rows or tables — such as SELECT FOR UPDATE — used to serialize access in cases where the isolation level's implicit protection is insufficient.

- **Feature flag**: A runtime configuration switch that toggles a code path or data path on or off without a deployment. In migrations, feature flags gate the cutover so it can be reversed instantly if anything goes wrong.

- **First normal form (1NF)**: The baseline normalization rule: each column holds a single atomic value, and there are no repeating groups or multi-valued attributes. A table with a comma-separated tags column violates 1NF.

- **Foreign key**: A column (or set of columns) in one table that references the primary key of another table. A foreign key is an enforceable promise: the database can reject writes that would leave the reference pointing at a non-existent row.

- **Hard delete**: Physically removing a row from the table, reclaiming storage and keeping queries simple. Contrast with soft delete, which merely marks the row.

- **Idempotency**: The property that applying the same operation or delivering the same event more than once produces the same final state as applying it once. Systems built for at-least-once delivery must be idempotent.

- **Insertion anomaly**: A data-integrity problem in an under-normalized schema where you cannot record one fact without also inventing an unrelated fact to fill required columns in the same row.

- **Isolation level**: The database setting that controls how much of one concurrent transaction's in-progress state is visible to another. Higher levels prevent more anomalies but reduce concurrency; lower levels are faster but expose more inconsistency.

- **Join table**: An intermediary table (sometimes called a bridge or association table) that resolves a many-to-many relationship into two one-to-many relationships. A join table typically holds the primary keys of both sides and may carry additional attributes of the relationship itself.

- **Lazy loading**: Deferring the fetch of related data until the moment it is accessed in application code. Convenient to write but dangerous at scale because each access in a loop triggers a new database round trip, causing N+1.

- **Materialized path**: A tree-storage strategy where each node stores the full path from the root to itself as a delimited string. Subtree reads are fast (a LIKE prefix query), but moving a node requires updating the stored path for the entire subtree.

- **Materialized view**: A stored, precomputed query result that the database (or an application process) refreshes on a schedule or on write. Reads are fast; the cost is refresh overhead and a configurable staleness window.

- **MVCC (Multi-Version Concurrency Control)**: An implementation technique in which the database keeps multiple versions of a row so that readers can see a consistent historical snapshot without blocking concurrent writers. Most modern relational databases use MVCC under the hood.

- **Natural key**: A primary key drawn from real-world domain data, such as an email address or a government ID. Natural keys carry meaningful information but are risky because real-world values can change, be reused, or contain privacy-sensitive data.

- **Nested set**: A tree-storage strategy that encodes subtree membership by assigning left and right bound integers to each node such that all descendants of a node fall within its bounds. Subtree reads are very fast; inserts and moves require renumbering and are expensive.

- **Non-repeatable read**: An anomaly where a transaction reads the same row twice and gets different values because another concurrent transaction committed an update between the two reads.

- **Normalization**: The process of organizing data so that each fact lives in exactly one place, eliminating redundancy form by form. The goal is to ensure that a single update to a fact only needs to touch one row in one table.

- **N+1 query problem**: The performance anti-pattern where fetching a list of N rows is followed by one additional query per row to load a related entity, producing N+1 round trips instead of a small fixed number.

- **Optimistic concurrency**: A strategy for preventing conflicting concurrent writes by detecting the conflict at commit time — typically by checking a version column or a hash — rather than acquiring a lock at read time. Works well when conflicts are rare.

- **Orchestration**: A saga coordination style where a central coordinator (an orchestrator service or process) explicitly directs each participant to execute its local step and handles failures by issuing compensating actions. Easier to trace than choreography; introduces a coordinator as a dependency.

- **Parallel-change**: Another name for the expand-contract migration pattern, emphasizing that the old and new shapes run simultaneously for a period before the old one is retired.

- **Phantom read**: An anomaly where a transaction re-executes the same WHERE clause and gets a different set of rows because another concurrent transaction committed an insert or delete that fell inside the clause.

- **Polyglot persistence**: The architectural approach of using different storage technologies — relational, document, key-value, graph, time-series — for different parts of a system, matching each technology to the access patterns it handles best.

- **Polymorphic association**: A relationship where a single foreign-key-like reference can point to rows in any of several different entity tables, determined at runtime by a type discriminator column. Flexible but not enforceable with a standard foreign key constraint.

- **Precomputed aggregate**: A stored running total, count, or summary value maintained in the database alongside the raw data to avoid recomputing the aggregate on every read. A precomputed aggregate is a denormalization that trades write overhead for fast read performance.

- **Primary key**: The attribute or minimal set of attributes that uniquely identifies a row in a table. A primary key must be unique, stable (not expected to change), and never reused after a row is deleted.

- **READ COMMITTED**: An isolation level that prevents dirty reads but still allows non-repeatable reads and (depending on the engine) phantom reads. It is the default isolation level in many production databases.

- **READ UNCOMMITTED**: The loosest isolation level, which allows transactions to read uncommitted data from concurrent transactions. Rarely used outside of specific diagnostic scenarios because dirty reads can produce nonsensical results.

- **Read-your-writes**: A consistency guarantee that a client always sees its own most recent writes, regardless of which replica serves the read. Without this guarantee, a client can write data and then read from a replica that has not yet received the write.

- **Read/write ratio**: The proportion of read operations to write operations in a workload. A heavily read-skewed ratio is the main signal that selective denormalization or caching is worth the consistency overhead.

- **Referential integrity**: The guarantee, enforced by the database, that every foreign key value points to a row that actually exists in the referenced table. Without it, dangling references accumulate silently.

- **Relational model**: A data model in which facts are stored in normalized tables connected by keys and foreign keys. The relational model is optimized for data integrity, ad-hoc querying, and preventing redundancy.

- **Relationship**: A connection between two (or more) entities, characterized by its cardinality and optionality, and typically enforced in a relational schema via a foreign key or a join table.

- **REPEATABLE READ**: An isolation level that forbids dirty reads and non-repeatable reads. Behavior on phantom reads varies by database engine; some prevent phantoms at this level using range locks or MVCC, others do not.

- **Runbook**: A written, step-by-step operational plan for executing a migration or other risky change. A good runbook states the expected outcome of each step, a way to verify it succeeded, and the rollback action to take if it did not.

- **Saga**: A pattern for maintaining correctness across multiple services by breaking a logical transaction into a sequence of local transactions, each publishing an event or message, with compensating actions defined for each step to handle failures downstream.

- **Schema contract**: The durable agreement that a schema and its published events represent to all consuming services and clients. The schema outlives any individual piece of code; breaking it silently causes failures in consumers that were never redeployed.

- **Second normal form (2NF)**: A normalization step that eliminates partial dependencies — cases where a non-key column depends on only part of a composite primary key. A table with a single-column primary key automatically satisfies 2NF.

- **SERIALIZABLE**: The strictest isolation level, which guarantees that the result of concurrent transactions is equivalent to running them in some serial order. Prevents all standard anomalies including write skew, at the cost of reduced concurrency.

- **Shadow read**: A migration verification technique where the application reads from both the old and new data paths and compares results, surfacing any discrepancies before the cutover is made official.

- **Single-table inheritance**: A polymorphic storage strategy that places all subtypes in one wide table with nullable columns for subtype-specific attributes. Reads require no joins, but the table fills with nulls and constraints cannot be applied per subtype.

- **Snapshot isolation**: An MVCC-based isolation level that gives each transaction a consistent snapshot of the data as it existed at the transaction's start time. Prevents dirty, non-repeatable, and phantom reads but is susceptible to write skew.

- **Soft delete**: Marking a row as logically deleted — typically by setting a deleted_at timestamp — rather than physically removing it. Soft deletes preserve history but impose a performance and correctness cost: every query and unique constraint must account for the deleted flag.

- **Source of truth**: The authoritative, canonical copy of a fact. When a value is duplicated across two places, only one is the source of truth; the other is a derivative that must be kept in sync. If they diverge and neither is designated authoritative, the discrepancy is silent corruption.

- **Staleness window**: The period of time during which a denormalized copy, materialized view, or cache may lag behind the source of truth. The acceptable staleness window is a product decision, not a technical one.

- **Strong consistency**: A model in which every read reflects the most recent committed write, with no lag. Strong consistency is simpler to reason about but typically requires coordination overhead that limits throughput or availability.

- **Surrogate key**: A generated identifier — an auto-increment integer or a UUID — used as the primary key instead of any natural value from the domain. Surrogate keys are stable and never carry meaning, which makes them safe from the risks natural keys face.

- **Temporal data**: Data modeled with time as a first-class dimension so that historical states can be queried, not just the current state. Temporal modeling distinguishes at minimum between when something was true in the real world and when the system recorded knowing it.

- **Third normal form (3NF)**: A normalization step that eliminates transitive dependencies — cases where a non-key column determines another non-key column. After 3NF, every non-key column depends directly and only on the primary key.

- **Tombstone**: A marker left in a store to represent a logically deleted record. In soft-delete schemas, the tombstone is a deleted_at value; in distributed key-value and log-structured stores, a tombstone is an explicit deletion record that prevents a deleted key from reappearing during compaction or replication.

- **Transaction**: A group of database operations that commit or roll back as a single atomic unit. Transactions provide the ACID guarantees and are the fundamental building block for maintaining correctness in a relational system.

- **Transaction-time**: The time at which the database recorded that it knew a particular fact — distinct from when the fact was actually true in the real world. Tracking transaction-time allows a system to reconstruct what its database contained at any past moment.

- **Transactional outbox**: A pattern that solves the dual-write problem by writing both the domain change and an outgoing-event row in the same local transaction, then using a separate relay process to publish the event. The relay reads the outbox table and forwards rows to the message broker, guaranteeing that a committed change always eventually produces its event.

- **Unique constraint**: A schema-level rule that prevents two rows from having the same value for a column or combination of columns. A unique constraint is often a more precise and cheaper tool for preventing a specific conflict than raising the transaction isolation level.

- **Update anomaly**: A data-integrity problem in an under-normalized schema where the same fact is stored in multiple rows, and changing it in one row without changing the others leaves the database in a contradictory state.

- **Vacuum**: The process by which a database (most notably PostgreSQL) cleans up obsolete row versions created by MVCC. Long-running transactions hold back the vacuum horizon, causing table bloat as dead versions accumulate.

- **Valid-time**: The period during which a fact was actually true in the real world, independent of when the database recorded it. A salary increase effective January 1 has a valid-time start of January 1 even if the record was entered on December 15.

- **Workload**: The full aggregate of access patterns a system executes against the schema, including their relative frequencies and the overall read/write ratio. Understanding the workload is the prerequisite for any denormalization or index decision.

- **Write skew**: A concurrency anomaly where two transactions each read a shared set of rows, each concludes it is safe to write, and their combined writes violate an invariant that neither write violated individually. Write skew is prevented by SERIALIZABLE isolation or by using explicit locks.

- **Zero-downtime migration**: A schema change executed without taking the system offline or blocking traffic, typically by following the expand-contract pattern — adding the new shape first, backfilling, verifying, then removing the old shape only after traffic has fully moved.
