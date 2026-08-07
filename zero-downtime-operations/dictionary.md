# Zero-Downtime Operations — Dictionary

## A

**abort criteria** — The pre-agreed, objective conditions ("error rate above X%", "p99 latency above Yms") that trigger stopping a rollout or migration mid-flight, decided before the change ships so the decision isn't made under panic.

**additive change** — A change that only adds new capability (a new column, a new optional field, a new endpoint) without touching or removing anything existing code depends on. The building block of expand-contract because old and new code can both keep working.

**API versioning** — Giving an API's shape a version identifier (in the URL, a header, or the payload) so multiple client generations can talk to the same service using the contract they were built against, letting you change the API without breaking callers you can't force to update at the same moment.

## B

**backfill** — A batch job that fills in a new column or field for existing rows after the column has been added, since the new column starts empty (or has only a default) for rows written before the change.

**backward compatibility** — New code can correctly handle data or requests produced by old code. Needed so that during a rolling deploy, new-version instances don't choke on old-version writes/messages still in flight.

**batching** — Doing a large data change in small chunks (e.g., 1,000 rows at a time) instead of one giant statement, so each chunk finishes quickly, holds locks briefly, and can be paused or rate-limited between chunks.

**big-bang migration** — A migration or cutover done in a single all-at-once step instead of expand-contract phases — everything changes together. High risk (no partial rollback, no mixed-version window) but sometimes unavoidable; the opposite discipline from everything else in this guide.

**blast radius** — How much of the system (how many users, requests, or services) is affected if a given change or deploy step goes wrong. Zero-downtime techniques (canary, batching, feature flags) exist largely to keep blast radius small.

**blue-green deployment** — Running two complete, identical production environments ("blue" = current, "green" = new); traffic is switched from blue to green all at once (usually at a load balancer or router), and blue is kept warm as an instant rollback target.

**breaking change** — A change that an existing caller, consumer, or older code version cannot safely handle — e.g., removing a field, renaming a column outright, changing a type. The thing expand-contract is designed to avoid ever having to ship as a single step.

## C

**canary deployment** — Rolling the new version out to a small slice of traffic or instances first, watching health/error signals, and only then progressively increasing the slice — as opposed to blue-green's instant full switch.

**checkpointing** — Recording progress through a long-running job (e.g., "backfilled through row ID 500,000") so that if the job crashes or is paused, it can resume from the checkpoint instead of restarting from scratch.

**coexistence window** — The period during a migration when both the old and new schema/API/code shapes are live and valid simultaneously — the defining condition that expand-contract and parallel change are built around.

**column rename** — Changing a column's name. Can never be done as a single atomic rename with zero downtime when old code is still reading/writing the old name; done instead as expand-contract: add new column, dual-write, backfill, cut reads over, then drop the old column.

**concurrent index build** — Building a database index using an option (e.g., Postgres's `CREATE INDEX CONCURRENTLY`) that avoids taking a long-held exclusive lock on the table, at the cost of being slower and not fully atomic.

**connection draining** — Letting in-flight requests/connections on an instance finish naturally before that instance is removed from rotation or shut down, instead of killing them mid-request.

**consumer-driven contract** — A contract test suite written from the consumer's expectations of a producer's API/event shape, run against the producer to catch breaking changes before they ship — flips the usual "producer defines the contract" direction.

**contract phase** — The second half of expand-contract: once every reader/writer has moved to the new shape, remove the old shape (drop the old column, delete the old code path) to close the coexistence window. Only safe to do after confirming nothing still depends on the old shape.

**cutover** — The moment traffic, reads, or writes are switched from the old path to the new path (e.g., reads now come from the new column instead of the old one). The point where the coexistence window effectively ends for that piece.

## D

**DDL** — Data Definition Language: the subset of SQL that changes schema structure (`CREATE`, `ALTER`, `DROP`), as opposed to DML which changes data. Zero-downtime migrations are mostly about running DDL without disrupting live traffic.

**deploy vs release** — A deploy pushes new code onto infrastructure; a release is the act of making a feature visible/active to users (often via a feature flag). Decoupling them means code can be deployed dark and released independently, which is what makes feature-flagged cutover possible.

**dependency ordering** — The requirement that migration/deploy steps happen in a specific sequence because a later step depends on an earlier one having completed (e.g., the new column must exist before code can dual-write to it).

**deprecation window** — The announced period during which an old API version, field, or column is still supported but flagged for removal, giving consumers time to migrate before the contract phase actually removes it.

**dual-read** — Reading from both the old and new source (column, table, service) during a migration and comparing or preferring one, used to validate the new source is correct before fully cutting over.

**dual-write** — Writing every change to both the old and new location (old and new column, old and new datastore) simultaneously during the coexistence window, so both stay in sync while reads are still (or newly) coming from either side.

## E

**event schema** — The defined shape of a message/event payload published to a queue or stream. Needs the same backward/forward-compatibility discipline as an API, but is harder to fix retroactively because past events are already persisted/consumed.

**expand-contract** — The core migration pattern: first *expand* the system to support both old and new shapes side by side, migrate everything over while both work, then *contract* by removing the old shape. Splits one risky breaking change into several safe additive/subtractive ones.

## F

**feature flag** — A runtime toggle that turns a code path on or off without a deploy, used to decouple deploying code from releasing behavior and to enable instant kill-switch rollback.

**forward compatibility** — Old code can correctly handle data or requests produced by new code (the mirror of backward compatibility). Needed when new-version instances start producing data before every old-version instance is gone.

## G

**graceful shutdown** — A process, on receiving a stop signal, stops accepting new work, finishes in-flight work, and only then exits — as opposed to being killed immediately. The application-level behavior that connection draining depends on.

## H

**health check** — An endpoint or probe an orchestrator polls to decide whether an instance is functioning, used to drive both liveness and readiness decisions.

**hot path** — The most frequently executed, latency-sensitive code path in a system (e.g., the main read query on a hot table). Migrations touching the hot path need extra caution because even a small slowdown or lock is amplified by volume.

## I

**idempotency** — A property of an operation where running it multiple times has the same effect as running it once. Required for backfills, dual-writes, and retried jobs so that retries after a crash or timeout don't corrupt data by double-applying.

**in-flight request** — A request that has already started processing on an instance at the moment a deploy, shutdown, or drain begins, and needs to be allowed to complete rather than dropped.

## K

**kill switch** — A feature flag (or similar toggle) whose specific purpose is emergency disable — flip it and the risky new behavior stops immediately, without a rollback deploy.

## L

**liveness probe** — A health check asking "is this process alive/not deadlocked?" — failing it gets the instance restarted. Distinct from a readiness probe, which asks "is it ready to serve traffic right now?"

**lock contention** — Multiple operations competing for the same database lock, causing queueing/blocking. The core risk DDL and large batch updates create on live tables, and the reason for non-locking migration techniques.

## M

**maintenance window** — A scheduled period where a system is taken offline or degraded on purpose to make a change — the thing zero-downtime operations exists to avoid needing.

**migration ordering** — See dependency ordering — specifically the sequencing of schema/data migration steps relative to code deploy steps so that at every moment, whichever code version is running can work with whichever schema version exists.

**mixed-version fleet** — The normal state during a rolling deploy where some instances are running the old code version and some the new, simultaneously serving live traffic — the reason backward/forward compatibility matter.

## N

**N-1 compatibility** — A specific compatibility contract: the current version must remain compatible with the immediately preceding version (not all historical versions), which is usually sufficient for rolling deploys since at most two versions coexist at once.

**non-locking migration** — A schema migration written or sequenced specifically to avoid taking a long or exclusive lock on a live table (e.g., adding a nullable column instead of one with a default that forces a rewrite, or using concurrent index builds).

**NOT NULL constraint** — A column constraint requiring every row to have a value. Adding one to an existing column on some databases requires scanning/validating every row, which can lock the table — so it's typically added as a separate, later, non-blocking step after backfill completes.

**nullable column** — A column that's allowed to be empty (no `NOT NULL`). Adding a nullable column is typically a fast, non-locking metadata-only change, which is why the expand phase of a migration usually adds new columns as nullable first, constraining them only after backfill.

## P

**parallel change** — Another name for the expand-contract pattern (the term Martin Fowler uses), emphasizing that old and new implementations run in parallel during the migration rather than switching atomically.

**point of no return** — The step in a migration or cutover after which rollback is no longer simple or safe (e.g., after the old column has been dropped), making it critical to identify in advance and defer as long as possible.

**producer-consumer compatibility** — The general requirement that whatever produces a message/event/API response and whatever consumes it can both evolve independently without either side breaking the other, underlying event schema and API versioning concerns.

## R

**readiness probe** — A health check asking "is this instance ready to receive traffic right now?" — failing it removes the instance from load-balancer rotation without restarting it, used to avoid sending requests to an instance that's still starting up or draining.

**recreate deploy** — A deploy strategy that stops all old instances before starting new ones — simplest to implement, but causes downtime, which is why it's the strategy zero-downtime deploys explicitly avoid.

**reconciliation** — A process that compares the old and new data sources (during a dual-write/dual-read window) to detect and fix drift or inconsistency between them before fully trusting the new source.

**replication lag** — The delay between a write landing on a primary database and that write becoming visible on a replica. Matters for zero-downtime work because reads served from a lagging replica during a migration can see stale or inconsistent data relative to what was just written.

**resumable job** — A long-running job (like a backfill) designed so that if it's interrupted, it can pick back up from its last checkpoint instead of restarting, rather than needing to run start-to-finish in one shot.

**roll forward** — Responding to a problem by shipping a fix on top of the current version rather than reverting to the previous one — the alternative to a rollback, often chosen once rollback has become unsafe (past the point of no return).

**rollback plan** — The concrete, pre-written procedure for undoing a deploy or migration step if it goes wrong, including what's actually reversible at each stage — a plan is only real if it's been decided before the change ships, not improvised after.

**rolling deploy** — A deploy strategy that replaces old instances with new ones gradually, a few at a time, keeping the service available throughout — the standard technique for zero-downtime deploys, and the reason mixed-version fleets exist.

## S

**schema registry** — A service that stores and validates event/message schemas (and their compatibility rules) centrally, so producers and consumers can check a schema change against prior versions before it's published, catching breaking event changes early.

**shadow read** — Issuing a read against the new system/path in addition to the real read from the old system, purely to compare results and surface discrepancies, without letting the shadow read's result affect what's returned to the caller.

## T

**table rewrite** — A schema change that forces the database to rewrite every row of a table on disk (e.g., certain `ALTER COLUMN TYPE` changes, or adding a column with a non-null default on some engines), which can hold a heavy lock for the duration on a large table — one of the main things non-locking migration technique tries to avoid.

**throttling** — Deliberately limiting the rate of a batch job or dual-write path (rows per second, requests per second) so it doesn't overload the database or compete too hard with live traffic.

**tolerant reader** — Code that reads data/messages defensively — ignoring unknown fields, tolerating missing optional fields — so that upstream additive changes (or changes from a newer producer) don't break it. The client-side habit that makes forward compatibility actually work in practice.

## Z

**zero-downtime deployment** — Deploying new code (or migrating schema/data) without any window where the service is unavailable to users — achieved through some combination of rolling/blue-green/canary deploys, connection draining, and expand-contract migrations rather than any single technique alone.
