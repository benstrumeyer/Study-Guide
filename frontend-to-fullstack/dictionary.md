# Frontend to Fullstack — Modeling the Data and Wiring the Whole Chain — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and arranged alphabetically. Each entry links to the lesson where it does the most work.

---

- **Access pattern**: One specific way a feature reads or writes data — "get the last 20 posts from people I follow, newest first" is an access pattern, not just "posts." Modeling from access patterns instead of from a noun list is the difference between a schema that's merely correct and one that's fast under real load. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Aggregate boundary**: The line separating data that must change together, in one transaction, from data that can live in a separate table and tolerate its own timing. Drawing this line wrong means either a transaction that's too broad (locks too much) or an invariant that's unenforceable (spans two transactions). See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Append-only**: A table design where rows are only ever inserted, never updated or deleted, so the full history of what happened is preserved by construction. An events table is the classic example — it doesn't need an audit trail because it *is* one. See [L06](./lessons/L06-time-history-and-append-only.md).

- **At-least-once delivery**: The delivery guarantee most real queues and event relays make — a message will arrive one or more times, never zero, but duplicates are possible. It forces every consumer to be idempotent, because "it only runs once" was never actually true. See [L08](./lessons/L08-async-work-changes-the-model.md).

- **Atomicity**: The transaction guarantee that a group of writes either all commit or none do — there's no in-between state a failure can leave visible. It's the property that makes "charge the card and create the order" a single fact instead of two things that can disagree. See [L08](./lessons/L08-async-work-changes-the-model.md).

- **Attribute**: A single fact you store about an entity — a task's title, a booking's start time — which becomes a column on the table. Deciding an entity's attributes is deciding its type, nullability, default, and constraints all at once. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Audit log**: A record of who changed what and when, kept reliable by making it append-only rather than a "last edited by" column that a subsequent edit silently overwrites. A real audit log answers "what happened," not just "what's true now." See [L06](./lessons/L06-time-history-and-append-only.md).

- **Authorization seam**: The one place in the codebase where "is this actor allowed to do this" gets decided — ideally baked into the query itself, not scattered across handlers or, worse, hidden behind a disabled button in the UI. A system with one seam is auditable; a system with permission checks copy-pasted in ten places is not. See [L05](./lessons/L05-identity-and-permission-shape.md).

- **Backfill**: Populating a newly added column or table with values derived from existing rows, usually run in small throttled batches so it doesn't lock the table or overload the database mid-migration. Backfilling is the slow, patient half of adding a required field to a live system. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Cache invalidation**: Explicitly telling a cache or read model that a value it's holding is now wrong, versus letting it drift and hoping a TTL catches it before too long. Every duplicated value needs an invalidation path with a named owner, or "denormalized" quietly becomes "wrong." See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Capability object**: A response field like `{ canEdit: true, canDelete: false }` that tells the frontend what the current user is allowed to do with a resource, computed once on the server and simply rendered by the client — instead of the client re-deriving permission logic from a role string. See [L05](./lessons/L05-identity-and-permission-shape.md).

- **Cardinality**: How many rows on one side of a relationship correspond to how many rows on the other — one-to-one, one-to-many, or many-to-many. Getting cardinality right before you write a single `CREATE TABLE` is what decides whether you need a foreign key or a join table. See [L02](./lessons/L02-ownership-and-one-to-many.md) and [L03](./lessons/L03-many-to-many-is-an-entity.md).

- **CHECK constraint**: A database-enforced rule on a column or row — `status in ('open','done')`, `length(trim(title)) > 0` — that makes an entire category of bad data impossible to insert, no matter which code path tries. It's cheaper than remembering to validate the same rule in every service function. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Cheap-to-change decision**: A choice you can revisit later with a refactor and a deploy, not a rewrite — which web framework, which ORM, how you name a folder. Spending debate time here instead of on the schema is a common and avoidable mistake. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Composite index**: An index built across more than one column, ordered deliberately so that the leading column matches what the workload filters or sorts by first. A `(tenant_id, created_at)` index serves "recent rows for this tenant" queries; the reverse column order usually doesn't. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Composite key**: A primary key made of more than one column, most often seen on a join table — `primary key (project_id, user_id)` both identifies the row and enforces that the pairing can't be duplicated. See [L03](./lessons/L03-many-to-many-is-an-entity.md).

- **Connection pool**: A fixed set of reused database connections that requests borrow and return, because opening a fresh connection per request is too slow to do at scale. A handler that holds a connection open too long — waiting on a slow third-party API inside a transaction, say — can drain the pool for every other request. See [L08](./lessons/L08-async-work-changes-the-model.md).

- **Constraint**: Any database-enforced rule — not null, unique, a foreign key, a check — that rejects a write instead of letting bad data land silently. The throughline of this whole guide is pushing rules into constraints wherever you can, because application code that's supposed to enforce a rule eventually has a code path that forgets to. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Counter column**: A denormalized value like `like_count` maintained on the parent row, updated in the same transaction as the event that changes it, so reads don't have to `count(*)` a child table every time. It trades a small amount of write complexity for a very large amount of read speed. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Covering index**: An index that includes every column a query needs, so Postgres can answer entirely from the index without a second trip to the table (an "index-only scan"). It's the difference between a fast dashboard query and one that looks fine until the table grows. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Cutover**: The moment in a migration when reads switch from the old shape to the new one and the new shape becomes the official source of truth. A well-run cutover sits behind a feature flag specifically so it can be reversed in seconds if something's wrong. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Deletion anomaly**: A symptom of an under-normalized schema where deleting one fact accidentally destroys another fact that had nowhere else to live — deleting the last note in a folder that was only ever named on that note row erases the folder's existence too. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Denormalization**: Deliberately storing the same fact in more than one place to make reads faster, accepted as a tradeoff rather than stumbled into by accident. Every denormalized value in this guide gets three things named up front: its owner, how it stays in sync, and how stale it's allowed to get. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Deny-by-default**: The posture that an action is forbidden unless something explicitly grants it, rather than allowed unless something explicitly blocks it. It's the difference between a permission bug that fails safe (a 403) and one that fails open (a stranger reading your document). See [L05](./lessons/L05-identity-and-permission-shape.md).

- **DTO (Data Transfer Object)**: The shape of data that actually crosses the wire in a request or response — deliberately different from the table shape, because a response should carry only what the client needs and never leak internal columns. (Roughly what a view model or an EF Core projection does for you automatically; here you build it by hand.) See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Dual-write migration**: A migration technique where the application writes to both the old column/table and the new one simultaneously for a period, so the new shape can be verified against real traffic before anything reads from it. It's a controlled, temporary version of the dual-write problem, done on purpose with a plan to stop. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Dual-write problem**: The failure mode where a service writes to the database and then separately does a second thing — publish an event, enqueue a job — and a crash between the two leaves them permanently out of sync. The transactional outbox exists specifically to close this gap. See [L08](./lessons/L08-async-work-changes-the-model.md).

- **Effective role**: The permission a specific user actually has on a specific resource once every source — a direct share, a workspace membership, ownership — has been resolved into one answer. Computing it is a single query the response is built from, not a client-side merge of several separate permission checks. See [L05](./lessons/L05-identity-and-permission-shape.md).

- **Entity**: A distinct thing the system needs to remember something about — a Task, a Folder, a Booking — which becomes a table in a relational model. The first and hardest step of modeling is deciding what counts as its own entity versus what's just an attribute of one. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **EXPLAIN**: The SQL command that shows how the database actually plans to execute a query — which index it'll use, whether it'll scan the whole table, where a sort will spill to disk. Reading an EXPLAIN plan is how "this query feels slow" becomes "this query is missing an index on column X." See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Event payload**: The data carried by a single row in an append-only events table — `{ documentId, actorId, eventType, payload }` — kept intentionally narrow and versioned, since old rows can never be edited once written. See [L06](./lessons/L06-time-history-and-append-only.md).

- **Eventual consistency**: The acceptance that a duplicated value — a read model, a cache, a counter — won't always match its source of truth instantly, but will catch up within a bounded, named window. It's not a bug you tolerate; it's a tradeoff you choose and document. See [L07](./lessons/L07-read-models-and-denormalization.md) and [L08](./lessons/L08-async-work-changes-the-model.md).

- **Exclusion constraint**: A Postgres constraint (`EXCLUDE ... USING gist`) that rejects a write if it would overlap an existing row on some condition — the tool that makes double-booking a room physically impossible at the database level instead of a race condition checked in application code. See [L04](./lessons/L04-state-machines-and-illegal-states.md).

- **Expand-contract**: A migration pattern that adds a new schema shape alongside the old one, runs both in parallel while backfilling and verifying, then removes the old shape only after the new one is proven — so every step is small and every step is reversible. Also called parallel-change. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Expensive-to-reverse decision**: A choice that's cheap to make and very costly to undo once real data and real clients depend on it — a primary key's type, an API contract's shape, a consistency boundary. The core discipline of this guide is spending your scrutiny here and being relaxed everywhere else. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Fan-out-on-read**: Building a feed or view at request time by querying and merging from source tables on the fly. Simple and always fresh, but expensive per request — the fallback for accounts with too many followers for fan-out-on-write to make sense. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Fan-out-on-write**: Precomputing a feed by writing a copy of a new post into every follower's read model at post time, so reading the feed later is just one cheap query against pre-built rows. It trades write cost (touching many rows per post) for read speed (one row scan per viewer). See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Foreign key**: A column whose value must match the primary key of a row in another table, enforced by the database — not a convention, a promise the database itself refuses to let you break. It's what turns "a note belongs to a folder" from a comment into a rule. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Fractional ranking**: An ordering scheme where each row stores a rank value (often lexicographic text) chosen to sit between its neighbours, so inserting an item between two existing ones needs no rewrite of any other row — unlike an integer position column, which does. See [L09](./lessons/L09-realtime-and-shared-mutable-state.md).

- **IDOR (Insecure Direct Object Reference)**: A vulnerability where an endpoint trusts an ID in the URL or payload without checking that the caller is actually allowed to access that specific object — the frontend hides the button, but curling the endpoint directly proves nothing was ever actually enforced. See [L05](./lessons/L05-identity-and-permission-shape.md).

- **Idempotency key**: A client-supplied token attached to a request (usually via a header) that the server records, so a retried request — say, a double-clicked checkout button — is recognized as the same request instead of processed twice. See [L08](./lessons/L08-async-work-changes-the-model.md).

- **Idempotent consumer**: A message or job handler written so that processing the same message twice produces the same end state as processing it once. Required, not optional, once you accept at-least-once delivery. See [L08](./lessons/L08-async-work-changes-the-model.md).

- **Illegal state**: A combination of values a schema technically allows but that should never exist — three independent booleans producing five nonsensical combinations, for instance. Good modeling narrows the schema until the illegal states can't be represented at all, rather than trusting code to avoid them. See [L04](./lessons/L04-state-machines-and-illegal-states.md).

- **Index**: A separate data structure the database maintains alongside a table so it can find matching rows without scanning every one. Every foreign key you filter on and every column you sort a list by is a candidate; an unindexed filter on a large table is where "it's slow" always starts. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Insertion anomaly**: A symptom of an under-normalized schema where you can't record one fact without inventing an unrelated fact just to fill a required column — you can't create an empty folder if "folder" only exists as a text column on a note. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Isolation level**: The database setting controlling how much of one in-progress transaction another concurrent transaction can see. It matters here mostly by contrast — the guide leans on explicit constraints and version checks rather than relying on isolation level alone to prevent conflicts. See [L09](./lessons/L09-realtime-and-shared-mutable-state.md).

- **Join table**: A table that resolves a many-to-many relationship into two one-to-many relationships, holding at minimum the primary keys of both sides. The moment you can imagine a column living on the relationship itself — a role, a joined-at timestamp — you've confirmed it needs to be a real table, not an array. See [L03](./lessons/L03-many-to-many-is-an-entity.md).

- **Keyset pagination**: Paginating by remembering the last row's sort key and asking for rows after it (`where (score, id) < ($1, $2)`), instead of counting in from the start with `OFFSET`. It stays correct and fast even as rows are inserted mid-scroll, which offset pagination does not. See [L06](./lessons/L06-time-history-and-append-only.md) and [L07](./lessons/L07-read-models-and-denormalization.md).

- **Link table**: A join table that stays permanently attribute-free — it only ever connects two IDs and never grows a column of its own, unlike a join table whose relationship acquires meaning (a role, a status). Tags-on-things is the usual example. See [L03](./lessons/L03-many-to-many-is-an-entity.md).

- **Lost update**: A concurrency bug where two writers each read a row, each computes a change based on what they read, and the second write silently overwrites the first writer's change without either writer knowing. A version column with an optimistic-concurrency check is the standard fix. See [L03](./lessons/L03-many-to-many-is-an-entity.md) and [L09](./lessons/L09-realtime-and-shared-mutable-state.md).

- **Materialized view** *(see also: read model)*: A stored, precomputed query result the database or an application process refreshes on a schedule or on write, trading refresh overhead for fast reads. This guide mostly builds hand-rolled read models instead, for finer control over the sync path. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Middleware**: A function in the request-handling chain that runs before the route handler — resolving a session into a user ID, parsing a body, logging a request — shared across many routes instead of repeated in each one. It's where cross-cutting concerns like authentication typically live. See [L02](./lessons/L02-ownership-and-one-to-many.md) and [L05](./lessons/L05-identity-and-permission-shape.md).

- **Monotonic sequence**: A number that only ever increases, assigned per board or per stream, used so a reconnecting client can ask "what happened after sequence 4172" and get exactly the events it missed, in order. See [L09](./lessons/L09-realtime-and-shared-mutable-state.md).

- **N+1 query problem**: The pattern where fetching a list of N rows is followed by one extra query per row to load related data, turning what should be one or two round trips into N+1 of them. Fixed with a join or a batched query, not a loop. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Natural key**: A primary key drawn from real-world data — an email, a title — that looks convenient but is risky because real-world values change, get reused, or turn out not to be as unique as assumed. A task's title is a textbook bad key. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Noisy neighbour**: In a shared multi-tenant system, one tenant's heavy usage degrading performance for every other tenant sharing the same database, index, or connection pool. It's a scaling concern tenancy design has to account for even when isolation is otherwise solid. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Normalization**: Organizing a schema so each fact is stored in exactly one place, which is what makes a single update touch a single row instead of requiring you to hunt down every copy. The default posture of this guide; denormalization is the deliberate, named exception. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Offset pagination**: Paginating with `LIMIT/OFFSET`, which is simple to write but shifts under you — a row inserted while a user is scrolling shifts every subsequent page, causing skipped or duplicated rows. See [L06](./lessons/L06-time-history-and-append-only.md).

- **Optimistic concurrency**: Detecting a write conflict at commit time — usually by checking a version column — rather than locking a row up front, on the assumption that most concurrent writes don't actually collide. See [L09](./lessons/L09-realtime-and-shared-mutable-state.md).

- **Optimistic update**: Updating the UI immediately, before the server has confirmed the write, on the assumption it will usually succeed — with an explicit rollback path for when it doesn't. It's the frontend half of the same tradeoff optimistic concurrency makes on the backend. See [L04](./lessons/L04-state-machines-and-illegal-states.md).

- **ORM (Object-Relational Mapper)**: A library that maps between rows and application objects and generates SQL from a typed API — Prisma or Drizzle in this guide's examples. (What EF Core does for you in C#.) It's explicitly a cheap-to-change decision here; the schema underneath it is what actually matters. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Ownership predicate**: The `where owner_id = $1` (or equivalent) clause that appears in every query touching a user's data — never trusted to the URL alone, always re-derived from the authenticated session. Once you've written it once correctly, it should appear, unchanged in spirit, in every query for the rest of the system. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Partial unique index**: A unique constraint that only applies to rows matching a condition — `unique (slug) where deleted_at is null` — which is what lets a soft-deleted record's slug be reused by a new record without dropping uniqueness altogether. See [L06](./lessons/L06-time-history-and-append-only.md).

- **Presence state**: Who's currently online or active on a shared resource — a cursor position, a "Dana is typing." It's explicitly modeled as ephemeral (kept in something like Redis) rather than durable, because losing it on a restart is fine and persisting it in Postgres would be a mistake. See [L09](./lessons/L09-realtime-and-shared-mutable-state.md).

- **Primary key**: The column (or columns) that uniquely identifies a row, expected to be stable and never reused after a row is gone. Choosing its type and shape is one of the most expensive-to-reverse decisions in a schema, because every foreign key elsewhere in the system inherits that choice. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Query builder**: A library that lets you construct SQL with typed, composable function calls instead of writing raw strings, while still keeping the generated SQL visible and predictable — Drizzle's approach, as contrasted with a heavier ORM. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Query plan**: The concrete sequence of steps — index scan, join strategy, sort — a database chooses to execute a given query, visible via EXPLAIN. Reading one is how you move from guessing about performance to knowing. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Read model**: A table (or view) shaped specifically for how a feature reads data, kept separate from the normalized source-of-truth tables and updated deliberately — by fan-out-on-write, by a trigger, by a job — rather than queried live from first principles every time. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Reconciliation**: The process of correcting a duplicated value that's drifted from its source of truth — a background job that recomputes a like_count from the actual rows and fixes any discrepancy — the safety net that makes denormalization survivable. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Referential integrity**: The database-enforced guarantee that every foreign key value actually points at a row that exists. Without it, "dangling" references — a note pointing at a deleted folder — accumulate silently and corrupt every query that assumes the join will succeed. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Relationship**: A connection between two entities — a note belongs to a folder, a user belongs to many projects — characterized by its cardinality and typically enforced with a foreign key or a join table. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Repository**: A layer of code whose only job is talking to the database for one entity, so the service layer above it calls `findById` or `insert` instead of writing SQL inline. Kept thin in this guide's examples — a name for a pattern, not a mandate to abstract prematurely. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Response shape**: The specific JSON structure an API returns, deliberately designed rather than being whatever the ORM happened to produce — flat versus nested, which fields are included, how errors are represented. It's the contract the frontend is written against. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Row-level security (RLS)**: A Postgres feature that attaches a filtering policy directly to a table, so even a query that forgets to filter by tenant is still blocked from seeing another tenant's rows at the database level. The backstop for the query someone will eventually forget to write correctly. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Schema migration**: A versioned, applied change to a database's structure — adding a column, an index, a constraint — run through a tool that tracks which migrations have already been applied. Trivial in isolation; the hard part this guide covers is sequencing migrations so a live system with real traffic never sees a broken intermediate state. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Service layer**: The code between the route handler and the database — where defaults get applied, business rules get enforced, and the actual "what does this operation mean" logic lives, distinct from both HTTP concerns and SQL. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Session**: The mechanism by which a server recognizes which authenticated user is making a request across multiple requests — typically a cookie or token resolved by middleware into a user ID before a handler ever runs. The session, never a URL parameter or a client-supplied header, is where tenant and user identity for authorization should come from. See [L05](./lessons/L05-identity-and-permission-shape.md) and [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Shadow read**: A migration verification technique where the application reads from both the old and new data paths and compares the results, surfacing discrepancies before the new path is trusted as authoritative. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Soft delete**: Marking a row as logically gone with a `deleted_at` timestamp instead of physically removing it. Preserves history, but taxes every subsequent query and unique constraint with the obligation to account for it — a cost this guide asks you to weigh honestly, not assume away. See [L06](./lessons/L06-time-history-and-append-only.md).

- **Staleness window**: How out of date a denormalized value or read model is allowed to be before it's considered wrong — a product decision, not a technical one, and one every duplicated fact in this guide is required to state explicitly. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **State machine**: A model of an entity's lifecycle as a fixed set of named states plus the legal transitions between them, replacing a pile of independent boolean flags that can combine into states that were never meant to exist. See [L04](./lessons/L04-state-machines-and-illegal-states.md).

- **Surrogate key**: A generated identifier — a UUID or auto-increment integer — used as a primary key instead of any value drawn from the domain, chosen specifically because it never changes and carries no meaning to leak or invalidate. (What `[Key]` on an auto-generated `Guid` or `int` gives you by default in EF Core.) See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Tenant isolation**: The guarantee that one customer's data is never visible to another in a multi-tenant system, enforced ideally at more than one layer — the query's own filter, an index that makes the filter cheap, and row-level security as the backstop. See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **tenant_id**: The column carried on every table — including child and leaf tables, not just top-level ones — that identifies which tenant a row belongs to. The single most common tenancy bug is a table that's missing it because a join was assumed to be "close enough." See [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md).

- **Third normal form (3NF)**: A normalization rule stating that every non-key column depends directly on the primary key and nothing else — no column determining another column that isn't itself part of the key. The formal name for "don't store a fact that could contradict itself." See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **Transaction**: A group of database writes that commit or roll back together as a single unit, guaranteeing that a partial failure never leaves visible half-finished state — the domain change and its outbox row landing together, or not at all. See [L06](./lessons/L06-time-history-and-append-only.md) and [L08](./lessons/L08-async-work-changes-the-model.md).

- **Transaction boundary**: The explicit start and end of a transaction in code — deciding what's inside it (and therefore atomic) versus what happens before or after (and therefore isn't). Drawing this boundary too wide holds locks and drains connection pools; too narrow, and you lose atomicity you actually needed. See [L08](./lessons/L08-async-work-changes-the-model.md).

- **Transaction-time**: The point at which the database recorded that it knew a fact, as distinct from when the fact became true in the real world (valid-time). Tracking it is what lets you answer "what did the system believe on this date," not just "what's true now." See [L06](./lessons/L06-time-history-and-append-only.md).

- **Transactional outbox**: A pattern that solves the dual-write problem by writing the domain change and an outgoing event row in the same local transaction, then using a separate relay process to publish that event — guaranteeing a committed change always eventually produces its event, with no window where the two can disagree. See [L08](./lessons/L08-async-work-changes-the-model.md).

- **Update anomaly**: A symptom of an under-normalized schema where the same fact is duplicated across rows, so updating it in one place without updating the others leaves the data contradicting itself — renaming a folder that's stored as a text column on every note in it. See [L02](./lessons/L02-ownership-and-one-to-many.md).

- **UNIQUE constraint**: A database-enforced rule that no two rows can share the same value (or combination of values) in a given column set, preventing a specific conflict — like Dana joining the same project twice — more cheaply than any application-level check could. See [L03](./lessons/L03-many-to-many-is-an-entity.md).

- **Validation at the boundary**: Checking that incoming data is well-formed and meets basic rules (types, required fields, ranges) at the edge of the system — typically with a schema library like zod in a route handler — before it ever reaches business logic or the database. Rejects garbage early with a clear 400 instead of letting it surface as a confusing failure three layers deep. See [L01](./lessons/L01-one-table-and-the-whole-chain.md).

- **Valid-time**: The period during which a fact was actually true in the real world, independent of when the database happened to record it. A booking's valid-time is the reserved time range; that's different from when the booking row was inserted. See [L06](./lessons/L06-time-history-and-append-only.md).

- **Version column**: An integer column bumped on every update, used to implement optimistic concurrency — `update ... where id = $1 and version = $2` — where zero rows affected means someone else got there first and the write should be treated as a conflict. See [L09](./lessons/L09-realtime-and-shared-mutable-state.md).

- **Workload**: The full set of access patterns a system actually runs against its schema, including how often each one happens and its read/write ratio. Modeling from the workload — not the entity list alone — is what tells you where to denormalize and where to index. See [L07](./lessons/L07-read-models-and-denormalization.md).

- **Write skew**: A concurrency anomaly where two transactions each read a shared set of rows, each independently concludes its own write is safe, and the combined result violates an invariant that neither write violated alone. One of the reasons this guide reaches for explicit constraints (exclusion constraints, version columns) rather than trusting isolation level alone. See [L04](./lessons/L04-state-machines-and-illegal-states.md) and [L09](./lessons/L09-realtime-and-shared-mutable-state.md).
