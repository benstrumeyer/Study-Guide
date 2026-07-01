# Message Queues & Event-Driven Architecture — Decoupling Systems in Time — Dictionary

Every term used across all ten lessons, defined in plain English in roughly alphabetical order.

---

- **Acknowledgment (ack / nack)**: A signal a consumer sends back to the broker confirming it has successfully processed a message (ack) or that something went wrong and the message should be redelivered (nack). Without an acknowledgment the broker holds the message in an in-flight state and will eventually redeliver it.

- **Additive change**: A schema change that only adds optional fields or values, leaving existing fields and their meanings intact. Consumers written before the change can ignore new fields, so the contract is not broken.

- **Amazon SQS**: A fully-managed cloud message queue offered by AWS. It provides at-least-once delivery, optional FIFO ordering, and a dead-letter queue integration; consumers poll for messages rather than subscribing to a push stream.

- **Apache Kafka**: A distributed, append-only log platform designed for high-throughput, durable event streaming. Messages are organized into topics divided into partitions; consumers track their own offsets and can replay from any point within the retention window.

- **At-least-once**: A delivery guarantee meaning the broker will keep trying until the consumer acknowledges the message, so the consumer may receive the same message more than once. The dominant guarantee in production systems.

- **At-most-once**: A delivery guarantee meaning the broker fires the message once and does not retry if the consumer fails. No duplicates, but messages can be lost; acceptable only when occasional loss is tolerable (e.g., metrics sampling).

- **Atomic local transaction**: A database transaction that commits multiple writes (e.g., a business record and an outbox row) as a single all-or-nothing unit. Used in the transactional outbox pattern to ensure a message is never written without its corresponding business change, or vice versa.

- **Auto-ack vs manual ack**: Auto-ack means the broker marks a message delivered the moment it is handed to the consumer, before the consumer has processed it — convenient but unsafe because a crash loses the work. Manual ack means the consumer explicitly signals completion, giving the broker the information it needs to redeliver on failure.

- **Asynchronous**: A communication style where the caller deposits a request and continues without waiting for the result. Decouples caller and callee in time; the caller cannot directly observe the outcome of the call.

- **Backpressure**: A mechanism by which a saturated downstream component signals upstream producers to slow down or stop sending. It prevents unbounded queue growth and memory exhaustion by propagating capacity constraints upstream.

- **Backward compatibility**: A property of a schema change where consumers built against the old schema can still read messages encoded with the new schema. New optional fields satisfy backward compatibility; removing required fields breaks it.

- **Bounded queue**: A queue with a fixed maximum capacity. When the queue is full, the system must choose a backpressure strategy (block the producer, drop messages, or reject new items) rather than growing without limit.

- **Breaking change**: A schema change that causes existing consumers to fail or misinterpret messages — for example, removing a field a consumer relies on, renaming a field, or changing a field's type. Requires coordinated consumer upgrades or a versioning strategy.

- **Broker**: The middleware component that receives messages from producers, stores them durably, and delivers them to consumers. The broker is the central point of decoupling; it holds messages when consumers are offline and enforces delivery guarantees.

- **Cardinality**: In the context of partition keys, the number of distinct values a key can take. Low-cardinality keys (e.g., a boolean flag) produce few partitions and can cause hot partitions; high-cardinality keys distribute load more evenly.

- **Change Data Capture (CDC)**: A technique that reads the database's own replication or write-ahead log to detect row-level changes and emit them as events, rather than having application code write to an outbox explicitly. CDC tools sit outside the application and stream changes with minimal latency.

- **Check-then-act race**: A concurrency bug where a system checks a condition (e.g., "does this record exist?") and then acts on it (e.g., inserts it) as two separate steps, allowing another process to change the state between the two steps. Solved by atomic conditional writes such as INSERT … ON CONFLICT or compare-and-set.

- **Choreography vs orchestration**: Two styles of coordinating multi-step distributed workflows. In choreography each service reacts to events and emits its own events, with no central director; in orchestration a single coordinator (often called a saga orchestrator) tells each service what to do and tracks overall state.

- **Command**: A message that expresses intent to make something happen — it targets a specific service and expects an action to be taken. Unlike an event, a command has a single intended recipient and implies ownership of the decision.

- **Compare-and-set (CAS)**: An atomic operation that writes a new value only if the current value matches an expected value. Used to implement optimistic locking and idempotent conditional updates without holding locks.

- **Competing consumers**: A pattern where multiple consumer instances read from the same queue, each taking a different message. This scales throughput horizontally because the workload is divided across consumers; it is the natural model for task queues.

- **Concurrency limit**: A cap on how many messages a consumer processes simultaneously. Prevents a single consumer from overwhelming downstream resources or starving other queue readers during a surge.

- **Conditional write**: A database write that succeeds only when a specified condition is met (e.g., "insert this row only if it does not already exist"). The foundation of safe idempotent upserts and compare-and-set logic.

- **Consumer**: The process or service that reads messages from a queue or log and acts on them. The consumer is responsible for acknowledging messages and for ensuring its processing is idempotent when at-least-once delivery is in use.

- **Consumer group**: A named group of consumer instances that collectively read from a topic. Kafka assigns each partition to exactly one member of the group at a time, so the group together processes every message while individual members parallelize the work.

- **Correlation ID**: A unique identifier attached to a request or event and propagated through every downstream call or message it spawns. Used to group all logs and spans belonging to one logical operation so it can be traced end-to-end.

- **Dead-letter queue (DLQ)**: A holding queue where messages are sent after failing delivery more than a configured number of times. Isolates poison messages from the live queue so they can be inspected and remediated without blocking normal processing.

- **Dedup table**: A table that records the idempotency keys of messages already processed. Before processing a message, the consumer checks this table; if the key is present the message is skipped, making the operation safe to receive twice.

- **Delivered vs processed**: The distinction between a message reaching a consumer's inbox (delivered) and the consumer successfully completing the intended work (processed). At-least-once guarantees delivery; idempotency is needed to guarantee exactly-once processing.

- **Delivery guarantee**: A contract the messaging system makes about how many times it will attempt to deliver a message and under what failure conditions it may lose or duplicate one. The three canonical levels are at-most-once, at-least-once, and exactly-once.

- **Distributed tracing**: An observability technique that follows a single logical request as it moves through multiple services, recording timing and metadata at each hop as a series of spans joined into a trace. Requires a correlation ID to stitch spans together.

- **Dual-publish**: Writing a message to two different queues or brokers in sequence without a transaction, creating a window where one write succeeds and the other fails. The same class of bug as the dual-write problem.

- **Dual-write problem**: The impossibility of atomically updating both a database record and a message broker in a single transaction when they are separate systems. A crash between the two writes leaves them inconsistent; the transactional outbox pattern is the standard solution.

- **Durability / persistence**: The property that a message survives a broker restart or crash because it was written to stable storage (disk) before the producer was acknowledged. Without durability, messages held in memory are lost on failure.

- **Event**: A record that something happened in the past — immutable, factual, and named in the past tense (e.g., `OrderPlaced`). Events have no single intended recipient; any interested consumer may react to them.

- **Event ownership**: The principle that exactly one service or bounded context is the authoritative publisher of a given event type. Clear ownership prevents conflicting schema evolution and ensures there is one place to look up the canonical definition.

- **Eventual consistency**: A consistency model where different parts of a distributed system will converge to the same state given enough time and no further writes, but may be temporarily inconsistent. The natural consequence of asynchronous messaging across service boundaries.

- **Exactly-once delivery**: A theoretical guarantee that every message is delivered to a consumer exactly one time — no duplicates, no drops. True end-to-end exactly-once across independent systems is prevented by the two-generals problem.

- **Exactly-once processing**: The achievable goal that the consumer's observable side effects happen exactly once, even if the message arrives more than once. Achieved through idempotency, not through eliminating duplicate delivery.

- **Exponential backoff**: A retry strategy where the wait time doubles (or grows by some factor) with each successive failure. This prevents a failing consumer from hammering a recovering dependency and allows transient errors time to resolve.

- **Fan-out**: A messaging pattern where one published message is delivered to multiple consumers or queues simultaneously. Typical in pub/sub systems where many subscribers listen to a single topic.

- **Fat event**: An event that carries the full current state of the entity it describes, not just a reference. Consumers can act without fetching additional data, at the cost of larger messages and tighter coupling to the producer's data model.

- **Fire-and-forget**: A messaging pattern where the producer sends a message and makes no attempt to learn whether it was received or processed. It implies at-most-once delivery semantics and is appropriate only when loss is acceptable.

- **Forward compatibility**: A property of a schema change where consumers built against the new schema can still read messages encoded with the old schema. Allows new consumers to be deployed before all producers have upgraded.

- **Hot partition**: A partition that receives a disproportionate share of messages because many keys hash to it or because a single high-volume key was chosen as the partition key. Creates a throughput bottleneck that extra consumers cannot relieve.

- **Idempotency**: The property of an operation such that applying it more than once produces the same result as applying it once. Idempotent consumers are safe to receive duplicate messages without causing duplicate side effects.

- **Idempotency key**: A unique identifier (typically a UUID or a deterministic hash of message contents) that the consumer stores on first processing and checks before processing any subsequent delivery of the same message.

- **In-flight message**: A message that has been delivered to a consumer but not yet acknowledged. The broker keeps it reserved; if the consumer does not ack within a visibility timeout, the broker redelivers it to another consumer.

- **Inbox pattern**: The consumer-side complement to the transactional outbox. An incoming message is written to a local inbox table in the same database transaction as the business change it triggers, ensuring the message is processed exactly once even if the handler crashes and the message is redelivered.

- **Jitter**: Randomness added to a retry delay to prevent many consumers that failed at the same time from all retrying simultaneously. Jitter spreads retries over time, reducing the thundering-herd effect on a recovering dependency.

- **Jitter**: Randomness added to backoff delays so that multiple retrying consumers do not all wake up at the same moment. A small random offset turns a synchronized thundering herd into a staggered, manageable trickle.

- **Load shedding**: A deliberate strategy of dropping or rejecting requests when a system is saturated, rather than queuing them indefinitely. Preserves the health of the system for the requests it can actually serve.

- **Log**: A durable, append-only sequence of messages in which each entry is assigned an offset. Unlike a queue, the log does not remove entries on read; consumers maintain their own offsets and can replay from any point within the retention window.

- **Lost call stack**: The absence of a synchronous call stack in event-driven systems. When a downstream failure occurs inside a consumer, there is no direct way to surface that error to the original producer; observability tools (correlation IDs, distributed tracing) must substitute for what a stack trace provides in synchronous code.

- **Message relay**: A background process that reads from the outbox table and publishes each row to the message broker, then marks the row as sent. It is the "bridge" component of the transactional outbox pattern.

- **Natural vs synthetic key**: A natural idempotency key is derived from the business data itself (e.g., an order ID + event type). A synthetic key is a generated UUID attached at message creation time. Natural keys are more durable across retries because the same logical event always produces the same key.

- **Network partition**: A scenario in distributed systems where two groups of nodes cannot communicate with each other due to a network failure. CAP theorem shows that during a partition a system must choose between consistency and availability.

- **Observability**: The degree to which the internal state of a system can be inferred from its external outputs — logs, metrics, and distributed traces. High observability is essential in async systems where failures do not produce synchronous error responses.

- **Offset**: An integer that identifies a message's position within a log partition. Consumers advance their offset as they process messages; storing the offset (committing it) is how a consumer records its progress and resumes after a restart.

- **Optimistic UI**: A front-end technique where the UI shows the expected result of an action immediately, before the server confirms it, then reconciles with the actual result when it arrives. Used to mask the latency inherent in eventual consistency.

- **Ordering guarantee**: A promise that messages will be delivered in the order they were produced. In Kafka, ordering holds within a single partition; across partitions there is no global ordering guarantee.

- **Outbox table**: A database table, in the same schema as the business data, that stores messages waiting to be published. Writing to it in the same local transaction as the business operation ensures the two are always in sync.

- **Partition**: A shard of a topic. Each partition is an independent ordered log; adding partitions increases the topic's parallelism. Within a partition, messages retain their production order; across partitions, they do not.

- **Partition key**: A value extracted from a message (e.g., a customer ID) that the broker hashes to determine which partition receives the message. Using the same key for related messages routes them to the same partition, preserving their relative order.

- **Permanent / poison message**: A message that cannot be processed successfully regardless of how many times it is retried, usually because it is malformed, violates a business rule, or triggers a bug in the consumer. It must be moved to a DLQ rather than retried indefinitely.

- **Polling publisher**: A message relay implementation where a scheduled job periodically queries the outbox table for unsent rows and publishes them. Simple to implement but adds latency proportional to the polling interval.

- **Prefetch**: The number of unacknowledged messages a broker is willing to push to a consumer at once. A high prefetch improves throughput by keeping the consumer busy; a low prefetch prevents a slow consumer from starving other instances.

- **Producer**: The service or process that creates messages and sends them to the broker. The producer is responsible for choosing topics, partition keys, and whether to wait for durable acknowledgment from the broker before continuing.

- **Provenance**: The recorded origin and lineage of an event: who produced it, from what system, at what time, and in response to what prior event. Good provenance metadata enables audit trails and debugging of complex async flows.

- **Queue**: A data structure (and the service that implements it) that holds messages in order and delivers each message to exactly one consumer. Once a consumer acknowledges a message, the queue removes it.

- **RabbitMQ**: A widely-used open-source message broker that implements the AMQP protocol. It routes messages through exchanges to queues using binding rules; consumers subscribe to queues and receive push-based delivery.

- **Read-your-own-writes**: A consistency guarantee that after a client performs a write, any subsequent read by that same client reflects that write. Difficult to provide in eventually consistent systems; often faked by the optimistic UI pattern.

- **Rebalancing**: The process by which a Kafka consumer group redistributes partition assignments among its members, triggered when a consumer joins, leaves, or crashes. During a rebalance, consumption pauses briefly for the affected partitions.

- **Redelivery**: The act of a broker sending a message to a consumer again because the previous delivery was not acknowledged within the visibility timeout. The primary source of duplicate messages in at-least-once systems.

- **Redrive / replay**: Sending messages from a DLQ back into the main processing queue for another attempt, typically after a bug has been fixed. Redrive is a bulk operation; replay in a log context means resetting a consumer's offset to re-read historical messages.

- **Replay**: Re-reading messages from a log by resetting an offset to an earlier position. Unique to log-based systems; enables re-processing historical events, rebuilding derived state, and onboarding new consumers against past data.

- **Retention**: How long a broker keeps messages available. In a queue, messages are removed on acknowledgment; in a log, messages are kept for a configured retention period (time- or size-based) and deleted by garbage collection afterward.

- **Retention / GC window**: The span of time (or total size) over which a log retains messages before deleting them. A consumer that falls behind the GC window will miss messages it has not yet read; sizing the window is a key operational decision.

- **Retry**: Attempting to process a failed message again after a delay, in the hope that a transient error has resolved. Retries are safe only when the processing is idempotent.

- **Saga**: A pattern for managing long-running distributed transactions by breaking them into a sequence of local transactions, each publishing an event or command that triggers the next step. If a step fails, compensating transactions undo the prior steps.

- **Schema**: A formal definition of the structure, field names, types, and constraints of a message. A schema is the contract between producer and consumer; changes to it must be managed carefully to avoid breaking existing consumers.

- **Schema evolution**: The practice of changing a schema over time in a controlled way that does not break existing producers or consumers. Requires a versioning strategy and a preference for additive, backward-compatible changes.

- **Schema registry**: A centralized service that stores versioned schema definitions. Producers register schemas before publishing; consumers look up schemas by ID embedded in the message. The registry enforces compatibility rules and acts as the single source of truth for the contract layer.

- **Serialization format**: The encoding used to turn an in-memory message object into bytes for transport and storage (e.g., JSON, Avro, Protobuf, MessagePack). The format determines binary size, schema enforcement capability, and language portability.

- **Span / trace**: In distributed tracing, a span is a single timed unit of work (e.g., a handler processing one message). A trace is the complete tree of spans representing one logical request as it flows through multiple services, stitched together by a shared trace ID.

- **Strong consistency**: A consistency model where every read reflects the most recent write, as if all operations happen on a single node in strict order. Requires coordination across nodes and is in tension with availability during network partitions.

- **Synchronous**: A communication style where the caller blocks until the callee responds. Couples caller and callee in time; the caller is idle during the callee's processing and immediately aware of failures.

- **Temporal (time) coupling**: A dependency where one service must be available and responsive at the exact moment another service makes a call. Synchronous HTTP calls create temporal coupling; messaging breaks it by letting the producer proceed whether or not the consumer is running.

- **Thin event**: An event that carries only a reference (e.g., an entity ID and event type) rather than full state. Consumers fetch the current state separately, keeping messages small but adding a network round-trip and a read-your-own-writes concern.

- **Thundering herd**: A surge in load caused by many consumers or clients retrying or reconnecting simultaneously, often after a shared failure. Jitter and staggered reconnect logic are the standard mitigations.

- **Topic**: A named channel in a log-based system (like Kafka) to which producers write and from which consumers read. A topic is divided into one or more partitions for scalability.

- **Transactional boundary**: The scope within which a set of operations are treated as a single atomic unit — all succeed or all roll back together. The key challenge in event-driven systems is that a database and a message broker usually cannot share a transactional boundary.

- **Transactional outbox**: A pattern that eliminates the dual-write problem by writing the outgoing message to an outbox table in the same local database transaction as the business change, then relaying it to the broker in a separate, retryable step.

- **Transient failure**: A failure that is temporary and self-correcting — a brief network blip, a momentary resource exhaustion, or a dependency restart. Transient failures justify retry; permanent failures do not.

- **Two-generals problem**: A thought experiment demonstrating that two parties communicating over an unreliable channel can never achieve guaranteed mutual agreement, because any final confirmation message might itself be lost. It proves that truly guaranteed exactly-once delivery across independent systems is theoretically impossible.

- **Unique constraint**: A database rule that prevents two rows from sharing the same value for a given column or column combination. Used as the enforcement mechanism for idempotency: inserting a duplicate idempotency key fails cleanly rather than silently processing twice.

- **Upsert**: A combined insert-or-update operation ("insert if not exists, otherwise update") executed atomically by the database. A common building block for idempotent write operations.

- **Versioning**: Assigning a version identifier to a schema so that consumers can determine which schema definition to use when deserializing a message. Versioning may be embedded in the message itself, stored in a registry, or encoded in the topic name.
