# Concurrency & Distributed Systems

> Concurrent and distributed bugs hide during development and surface only at production scale or under partial failure — the cost of doing it right is low; the cost of getting it wrong is a data corruption incident at 2 a.m.

---

### Shared state & races

- **Read-modify-write with no transaction or optimistic lock** — Wrap in a DB transaction (`BEGIN`/`COMMIT`) or use optimistic locking (`UPDATE … WHERE version = $old_version` and check rows-affected = 1); never read then write in two separate round-trips.
- **Long-running transactions that hold locks** — Keep transactions as short as possible; move expensive computation (API calls, heavy logic) outside the transaction boundary and only commit the final write.
- **Deadlocks from inconsistent lock ordering** — Always acquire multiple locks in the same global order (e.g., by resource ID ascending) across all code paths; document the order and enforce it in code review.
- **Distributed locks without fencing tokens** — A lock alone doesn't prevent a slow/resumed holder from writing after expiry; attach a monotonically increasing fencing token to every write and reject stale tokens at the storage layer (e.g., Redis `SET NX PX` + token in payload, or use Redlock only with fencing).

```mermaid
sequenceDiagram
    participant A as Client A (slow)
    participant B as Client B
    participant S as Storage

    A->>S: acquire lock, token=1
    Note over A: A stalls (GC pause, network delay)
    S->>S: A's lease expires
    B->>S: acquire lock, token=2
    B->>S: write, token=2
    S-->>B: accepted
    A->>S: write, token=1 (resumes late)
    S-->>A: rejected, token 1 is stale
```
*The fencing token lets storage reject the stale write from the client that already lost its lease.*
- **Non-idempotent retries that double-write on partial success** — Assign a caller-generated idempotency key to every mutating request; the server deduplicates on that key so a retry is a no-op rather than a second write.

---

### Faulty assumptions

- **Assuming machine clocks are synchronized** — Never use wall-clock timestamps for ordering events across nodes; use logical clocks (Lamport, vector) or a monotonic sequence from a single source of truth (DB sequence, Snowflake ID).
- **Assuming the network is reliable** — Design every remote call to time out, retry with backoff, and handle partial responses; no call should block indefinitely (`httpClient.timeout`, circuit breaker).
- **At-most-once assumption on at-least-once queues** — SQS, Kafka (at-least-once config), and most brokers can redeliver; write every consumer to be idempotent (check-then-skip, upsert, or dedupe table) — never assume a message arrives exactly once.
- **Ignoring partial failure across multiple calls** — When a multi-step operation partially succeeds (some services OK, one down), handle the incomplete state explicitly: use sagas/compensating transactions or an outbox pattern rather than assuming all-or-nothing.

---

### Throughput & scheduling

- **Cron jobs with no overlap protection** — Gate execution with a distributed lock or DB advisory lock (`pg_try_advisory_lock`) at job start; skip the run if the lock is held rather than queueing a second copy.
- **No backpressure: fast producer + slow consumer OOMs** — Bound every queue/channel; apply backpressure by blocking or dropping the producer when the buffer is full, and size the buffer to your memory budget — never let it grow unbounded.
- **Unbounded fan-out that floods a downstream** — Cap parallelism with a semaphore or worker pool (e.g., `p-limit`, `asyncio.Semaphore`, goroutine pool); rate-limit outbound calls to respect downstream capacity.
- **Non-idempotent consumers under redelivery** — Every consumer must tolerate receiving the same message twice: upsert instead of insert, use the message ID as a dedupe key, or track processed IDs in a seen-set with a TTL.

---

## Pre-flight checklist

- [ ] Every read-modify-write is inside a transaction or uses optimistic locking with a version field.
- [ ] Transactions contain no network calls or heavy computation.
- [ ] All lock acquisitions across code paths follow the same global ordering.
- [ ] Distributed locks carry a fencing token validated at the write target.
- [ ] Every mutating API accepts and deduplicates an idempotency key.
- [ ] No event ordering logic relies on wall-clock time across machines.
- [ ] Every remote call has an explicit timeout and bounded retry with backoff.
- [ ] Queue consumers are idempotent; no assumption of exactly-once delivery.
- [ ] Multi-step distributed operations have a defined rollback or compensation path.
- [ ] Cron/scheduled jobs acquire a distributed lock before executing; duplicate runs skip cleanly.
- [ ] All queues and channels have explicit capacity limits; producers block or drop at the bound.
- [ ] Fan-out parallelism is capped; downstream rate limits are respected.
