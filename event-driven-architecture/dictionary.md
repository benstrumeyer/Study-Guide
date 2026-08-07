# Event-Driven Architecture — Dictionary

Every term used across the ten rungs, defined in plain English in roughly alphabetical order.

---

- **At-least-once delivery**: A delivery guarantee where the broker keeps retrying until it receives an acknowledgment, so a consumer may see the same message more than once. Combined with an idempotent consumer, this is the honest, achievable path to an effectively-once outcome.

- **At-most-once delivery**: A delivery guarantee where a message is sent once with no retry on failure — no duplicates, but messages can be silently lost. Rarely acceptable outside of best-effort telemetry.

- **Aggregate rehydration**: In event sourcing, the process of reconstructing an aggregate's current state by replaying its full event history (or a snapshot plus the events since it) from the log.

- **Broker**: The middleware component that receives messages from producers, stores them durably, and delivers them to consumers, decoupling the two in time and space.

- **Choreography**: A saga coordination style where each service reacts to events from other services with no central coordinator. Trades a single point of complexity for distributed coupling and reduced visibility into the overall flow.

- **Command**: A message that is an order about the future, addressed to exactly one owner who is expected to carry it out. Contrasted with an event, which is a fact with any number of listeners.

- **Commutative event design**: Designing events so that processing them in a different order than they were produced still yields the same final state, reducing a consumer's sensitivity to disorder.

- **Compensating transaction**: A new forward action that semantically undoes the effect of an earlier step in a saga. Not a database rollback — the original transaction already committed, so the compensation must actively counteract it (e.g., issuing a refund rather than deleting a payment).

- **Consumer**: A process that reads messages from a broker or log and acts on them.

- **Consumer group**: A set of consumers that share the work of reading a topic, with each partition assigned to exactly one consumer within the group at a time. Kafka's mechanism for parallelizing consumption while preserving per-partition ordering.

- **Coupling**: The degree to which one system's design depends on another's. Event notification decouples producers from consumers more loosely than commands do, because the producer doesn't need to know who is listening or what they'll do.

- **Dead letter queue (DLQ)**: A holding area for messages that failed processing (typically after exhausting retries), carrying enough metadata — source, offset, error, attempt count — that an operator can diagnose and replay them without blocking the messages behind them.

- **Dedup(lication) check**: The lookup a consumer performs against its processed-messages record to determine whether an incoming message (by idempotency key) has already been handled, so it can be discarded rather than reprocessed.

- **Distributed transaction (2PC)**: A protocol (two-phase commit) for atomically committing a transaction across multiple independent systems. Doesn't survive contact with real microservices because it requires all participants to be simultaneously available and holds locks across a network round trip — sagas exist specifically to avoid it.

- **Dual-write problem**: The hazard of writing to two separate systems (e.g., a database and a message broker) as if they were one operation, when no ordering of the two writes can be made safe — one write can succeed while the other fails, leaving the systems inconsistent.

- **Effectively-once**: The practical outcome of pairing at-least-once delivery with an idempotent consumer: duplicates may arrive, but they have no additional effect, so the observed result looks like exactly-once processing even though the delivery mechanism isn't.

- **Event**: A fact about something that has already happened, published without knowledge of who — if anyone — is listening. Any number of consumers can subscribe to the same event.

- **Event-carried state transfer**: An event style where the event payload itself carries enough data (a "fat" event) for consumers to keep a local, usable replica of the relevant state, without calling back to the source for details.

- **Event notification**: The thin-event style where a message announces that something happened but carries little data, expecting interested consumers to call back to the source system for details if they need them.

- **Event sourcing**: An architecture where the event log is the system of record and current state is derived by folding over the full history of events, rather than being stored directly.

- **Eventual consistency**: The property that replicas or projections built from an event stream will converge to a correct state over time, but may be temporarily stale or out of sync immediately after a change.

- **Exactly-once delivery**: A delivery guarantee that a message is delivered and processed exactly one time, with no duplicates and no loss. Considered a myth across independently-operated systems; Kafka's "exactly-once semantics" only hold within the boundary of Kafka-to-Kafka transactions.

- **Expand-migrate-contract**: A schema-evolution strategy for events: first expand the schema to support both old and new shapes, migrate producers and consumers over incrementally, then contract by removing support for the old shape once nothing depends on it.

- **Forward compatibility**: A property of a schema change where consumers built against the new schema can still process messages encoded with the old schema.

- **Full compatibility**: A schema change that satisfies both backward and forward compatibility simultaneously, so producers and consumers can be deployed in any order without breaking each other.

- **Handler idempotency**: The design property, owned by the consumer's processing logic rather than by the transport layer, that ensures reprocessing the same message produces no additional effect.

- **Head-of-line blocking**: A situation where a failed message stuck at the front of a partition (being retried in place) prevents every message behind it in that partition from being processed until it is resolved.

- **Idempotency key**: A unique identifier attached to a message or request that lets a consumer recognize it has already processed that exact operation, enabling it to safely discard duplicates.

- **Idempotent consumer**: A consumer designed so that receiving and processing the same message more than once has the same effect as processing it exactly once.

- **Log compaction**: A Kafka retention strategy that, instead of deleting messages after a fixed time window, retains only the latest message for each key, discarding superseded older versions.

- **Manufactured idempotency**: Idempotency achieved deliberately through mechanisms like a dedup check and idempotency keys, as opposed to natural idempotency that falls out of the operation's own semantics.

- **Message**: The general unit of communication between producers and consumers in an event-driven system; both events and commands are kinds of messages.

- **Natural idempotency**: Idempotency that arises automatically from an operation's own semantics — for example, a "set to value" write, which produces the same end state no matter how many times it's applied.

- **Offset**: A per-partition, monotonically increasing pointer that identifies a message's position in a Kafka log. Consumers track which offset they've processed up to (their committed offset) independent of the log's own retention.

- **Orchestration**: A saga coordination style where a central state machine or coordinator issues commands to each participating service and tracks progress, trading distributed coupling for a single, more visible point of control (and complexity).

- **Outbox table**: A database table written in the same local transaction as a business change, holding the event to be published; a separate relay process reads and publishes rows from it, giving reliable, at-least-once event publication without a dual write.

- **Partition**: A subdivision of a Kafka topic that is itself an ordered, append-only log. Ordering guarantees hold only within a single partition, not across partitions.

- **Partition key**: The value used to decide which partition a message is routed to; messages with the same key always land in the same partition, which is what makes per-key ordering possible.

- **Pivot step**: The point in a saga after which the outcome is decided and earlier steps can no longer be compensated — before the pivot, failures trigger compensation; after it, the saga must move forward to completion.

- **Poison pill**: A message that fails deterministically no matter how many times it is retried, because the failure is in the message itself or the handler logic rather than a transient condition.

- **Polling relay**: An implementation of the outbox pattern where a background process periodically queries the outbox table for unpublished rows and publishes them to the broker.

- **Processed-messages table**: The durable record a consumer uses to track which idempotency keys it has already handled; the dedup check against this table and the corresponding business write must commit in the same local transaction to avoid a race.

- **Producer**: A process that creates and sends messages (events or commands) into a broker or log.

- **Projection**: A read-optimized view built by consuming and folding over a stream of events, kept separate from the event log itself, which remains the source of truth in event sourcing.

- **Rebalancing**: The process by which a Kafka consumer group reassigns partitions among its active consumers, typically triggered when consumers join, leave, or fail.

- **Repartitioning**: Changing the number of partitions on a topic, which can change which partition a given key maps to and thereby disrupt previously-relied-upon per-key ordering.

- **Retry taxonomy**: The classification of failures into transient (worth retrying, often with backoff) versus permanent (will never succeed no matter how many retries, and should be dead-lettered instead).

- **Retry topic**: A separate topic used to hold messages that failed processing, so they can be retried later — often with increasing backoff — without blocking the main topic's throughput the way in-place retries do.

- **Saga**: A sequence of local transactions, each publishing the trigger for the next, used in place of a single distributed transaction; failures are handled by running compensating transactions for the steps already completed.

- **Schema evolution**: The practice of changing an event's shape over time in a way that accounts for producers and consumers being deployed independently and at different times.

- **Schema registry**: A central service that stores and enforces the schemas events must conform to, checking compatibility rules before a new schema version is allowed to be published.

- **Snapshot**: A saved copy of an aggregate's state at a particular point in its event history, used to avoid replaying the entire log from the beginning during rehydration.

- **Tombstone**: A special marker message (typically a key with a null value) in a compacted Kafka topic that signals the key's prior value should be considered deleted and eventually removed during compaction.

- **Topic**: A named, append-only log in Kafka to which producers write and from which consumers read, subdivided into partitions.

- **Transactional outbox**: See Outbox table — the pattern of writing an event to a table in the same local transaction as the business change it describes, so publication can be made reliable without a dual write.

- **TTL (time to live) on dedup state**: An expiration policy on entries in a processed-messages table, bounding how long duplicate-detection state is retained so it doesn't grow unbounded.

- **Upcasting**: Transforming an older version of an event's schema into a newer version at read time, so consumers only need to understand the current schema even when reading historical events.
