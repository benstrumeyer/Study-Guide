# Backend Engineering — From First Request to Whole-System Judgment

Backend engineering is the discipline of building the durable, shared, authoritative side of a client/server conversation: a program that listens on a port, answers requests correctly, remembers what it needs to remember, keeps out people who shouldn't be there, survives real traffic, and can be redesigned deliberately as requirements change. It is not one skill — it's roughly ten stacked skills, each of which quietly assumes the ones below it. This lesson is a full 10-level ladder, condensed into one sitting: by the end, you'll be able to trace a raw HTTP request all the way to a staff-level system-design document, and hold the whole stack in your head at once.

After Level 10 you can take an ambiguous business problem ("design a notification service at 10M users") and derive an architecture from real requirements — traffic shape, data volume, consistency needs, latency budget, failure tolerance, team size, cost — rather than pattern-matching to whatever's fashionable. You'll know when to reach for a queue, when to extract a service, when a cache will save you, and — the hardest, most senior skill of all — when to deliberately choose the simplest design and leave the clever pattern on the shelf.

**How to use this lesson:** Read it top to bottom once if you're new to backend; each level assumes fluency in the one before. If you already have real experience, skim to your frontier — the first level where something genuinely trips you up — and dig in there. Use voice to quiz yourself on the "Prove it" line at the end of each level, or to ask "why" on any claim; the Teaching sections are written to be argued with.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Foundations | Read/explain the raw HTTP request/response loop, status codes, statelessness |
| 2 | Foundations | Explain how bytes become a handler call: sockets, routing, middleware, concurrency |
| 3 | Contract | Design a REST API as a stable, versioned, validated contract |
| 4 | Persistence I | Design relational schemas, write real SQL, use transactions and isolation correctly |
| 5 | Persistence II | Choose NoSQL by access pattern; design and invalidate a cache; reason about consistency |
| 6 | Security | Build authentication, authorization, and defend the OWASP baseline |
| 7 | Async | Move work off the request path with queues, workers, and idempotent consumers |
| 8 | Architecture | Structure a system: monolith, modular monolith, microservice, event-driven |
| 9 | Operations | Make a system fast, reliable under failure, and observable in production |
| 10 | Judgment | Derive a whole system design from ambiguous requirements; own every tradeoff |

---

## Level 1 · What a Backend Is — The Request/Response Lifecycle

**Capability:** Explain, without hand-waving, everything that happens between a click and a result.

**Concept cluster:** client vs. server, request/response, HTTP as text, request anatomy (method, path, headers, query string, body), response anatomy (status, headers, body), status-code families and specific codes (200/201/301/400/401/403/404/500), methods (GET/POST/PUT/PATCH/DELETE) and intent, statelessness, the round trip, ports and localhost.

### Teaching

A **server** is nothing more mysterious than a program listening on a numbered **port**, waiting for a connection. A **client** — browser, app, another server — opens that connection and sends an HTTP request. **HTTP is deliberately plain text**: a start line (method, path, version), headers as colon-separated `Key: Value` pairs, a blank line, and an optional body. A response mirrors that shape with a status line instead. This isn't trivia — when a framework's abstraction hides a bug (a stripped header, a body that never parses), dropping back to raw text with `curl -v` is the fastest diagnostic move you have.

The **path** identifies *what* resource; the **query string** (`?include=posts`) carries optional modifiers. **Methods** are promises about intent: GET is **safe** (no side effects) and therefore **idempotent** (repeat it, same effect); PUT and DELETE are idempotent without being safe; POST is neither. Idempotency matters because it determines whether a client can safely retry after a timeout — a thread that runs through this entire ladder, resurfacing in API design (L3), messaging (L7), and reliability engineering (L9).

**Status codes** are the single densest signal in a response: they answer "whose fault is it?" 2xx = it worked. 3xx = go elsewhere. **4xx = the caller's fault** (400 malformed, 401 "I don't know you" — authentication, 403 "I know you and no" — authorization, 404 not found). **5xx = the server's fault** (500 unhandled exception). This 4xx/5xx line lets machines act automatically: retry a 503, never retry a 400; alert on 5xx spikes, not 4xx ones. Returning `200 OK` with `{"success": false}` buried in the body defeats this entire mechanism — never do it.

**HTTP is stateless by design**: the server forgets you the instant it answers. This is *why databases exist* — anything that must survive across requests (login state, a cart) must be deliberately stored somewhere. The classic beginner trap is bolting statefulness onto a stateless protocol by keeping session data in one server's local memory — it works with one instance and silently breaks the moment you run two behind a load balancer (a thread you'll pick back up in L6 and L9).

**The full round trip:** client action → DNS resolution (name → IP) → TCP/TLS handshake and network transit → the server's socket receives bytes, parses them, runs your code, maybe touches a database → response retraces the path → client renders or errors. When something's slow or broken, a senior engineer's first move is mentally walking this loop asking which step failed — not opening the application code first.

**Prove it:** Capture and annotate one full request and response byte-region by byte-region against a public API; deliberately trigger a 404 and a 4xx validation error, and explain who caused each and how the status code communicates that.

---

## Level 2 · The Web Server and the Application — From Port to Handler

**Capability:** Trace exactly how raw bytes on a port become a call into your function, and understand how one process serves many clients at once.

**Concept cluster:** sockets, TCP connections, the web server vs. the application, reverse proxies (TLS termination, static files, load balancing), routing and route parameters, handlers and request/response objects, middleware and the pipeline, concurrency models (thread-per-request, event loop, worker/prefork), blocking vs. non-blocking work, environment configuration.

### Teaching

A **socket** is the OS-level doorway: bind to a port, listen, and the kernel queues incoming TCP connections for you. TCP is a raw byte stream with no concept of "one request" — **HTTP is the structure imposed on top**, and something has to actually parse it. That something is the **web server**: a dedicated program (Nginx) or something built into your runtime (Node's HTTP module, Uvicorn, Kestrel) whose entire job ends the moment it hands your application a structured request object. **The web server parses; your application decides** — keep that boundary sharp, because most "why is my API doing something weird" bugs live on one specific side of it.

In production a **reverse proxy** usually sits in front of your application for TLS termination, static files, load balancing, and absorbing abuse before it reaches your code — separating "the web server" from "your app" in a way that matters operationally.

**Routing** is the pivotal mechanical idea: matching a request's method and path against a table of `(method, path pattern) → handler` mappings, often via a trie for speed. `/users/:id` matches `/users/42` and extracts `id="42"` as a **route parameter** — always a string, a classic off-by-type trap. No match at all is exactly how a 404 is produced: mechanically, a 404 is just "routing failed."

The **handler** receives the parsed request and produces a response — this is where your actual business logic lives, and everything from L3 onward is about what belongs inside it. Around handlers sits **middleware**: cross-cutting code (logging, body parsing, auth, error handling) run as an ordered **pipeline**. Each middleware can pass through, short-circuit (write a response and never call the handler — e.g., failed auth), or wrap (do work before and after downstream code runs). **Order matters**: body parsing before anything reads the body; auth before anything that assumes identity; a centralized error handler registered *last*, so it can catch everything that bubbled up before it — this is the mechanical foundation that makes L3's "consistent error envelope" possible at all.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Reverse proxy
    participant M as Middleware pipeline
    participant H as Handler
    participant D as Database
    C->>P: HTTP request (after DNS + TCP/TLS)
    P->>M: parsed, TLS-terminated request
    M->>M: log → parse body → auth (order matters)
    M->>H: request object
    H->>D: query
    D-->>H: rows
    H-->>M: response (error handler wraps all)
    M-->>P: status + headers + body
    P-->>C: response
```

**Every request walks this same loop — when something breaks, ask which hop failed before opening application code.**

**Concurrency** is how one running program serves many clients "at once." **Thread-per-request** (classic Java, Ruby) gives each request its own thread — simple, blocking-tolerant per request, but a fixed pool size caps you hard. **Event loop** (Node, Python asyncio) runs one thread that never blocks on I/O: a slow database call is *initiated* and control returns immediately, so waiting costs nothing — but a CPU-heavy or blocking call on this model freezes literally everything else, because there's only one thread. **Worker processes/prefork** run N full copies of the app, each often single-threaded, trading memory for isolation and per-core parallelism. Know which model you're on: it determines whether one slow line of code can take down every unrelated request.

Finally, **environment configuration**: read the port and secrets from environment variables (`process.env.PORT`), not hardcoded, so the same code runs unchanged in dev and production.

**Prove it:** Build a service with 3+ routes, a route parameter, and two middleware (logger, error handler); add a 3-second sleep to one handler and demonstrate whether a concurrent fast route blocks, explaining why from your runtime's concurrency model.

---

## Level 3 · Designing APIs — REST, Contracts, and Versioning

**Capability:** Design the *set* of endpoints as a deliberate, evolvable contract, not an accumulation of whatever was convenient.

**Concept cluster:** the API as contract, resource modeling, REST constraints, method safety/idempotency, status-code discipline, schema design, input validation, structured errors, content negotiation, pagination (offset vs. cursor), filtering/sorting/field selection, idempotency keys, versioning and backward compatibility, HATEOAS, GraphQL/gRPC/RPC alternatives.

### Teaching

The mental shift: an API is a **promise**. The moment someone calls it, you've committed to a shape and a stability guarantee. REST's move is to model the domain as **resources (nouns)** addressed by URLs, using HTTP methods for their real meaning — `POST /tasks`, `GET/PATCH/DELETE /tasks/{id}` — rather than verb-shaped endpoints (`POST /createTask`) that force clients to learn bespoke vocabulary per action. Actions that don't reduce to CRUD ("cancel this order") become a sub-resource (`POST /orders/42/cancellation`) or a state transition (`PATCH` with `{"status": "cancelled"}`) — pick one convention and hold it everywhere; inconsistency, not the existence of edge cases, is what actually costs you.

**Safety and idempotency** matter because they determine what's safe to retry after a timeout: GET/PUT/DELETE are idempotent, POST isn't, PATCH depends on whether the body describes a target state (idempotent) or a delta (not). For genuinely dangerous non-idempotent operations (charging a card), use an **idempotency key**: a client-generated token the server records so a retried request returns the original result instead of re-executing — the check-and-store must be atomic (an L4 transaction concern).

**Status-code discipline** means picking the *same* code for the *same* situation everywhere, every time — the discipline is consistency, not correctness in isolation. **Schema design**: never leak raw database columns, pick one naming convention, distinguish "absent" from "null" from "empty" deliberately. **Validate every input at the boundary** — server-side, always, never trusting client-side checks, and never trusting client-supplied identity fields (a user_id must come from the authenticated session, never the request body — this is a security boundary, sharpened further in L6). **Errors** get one consistent envelope (`{"error": {"code", "message", "field"}}`) with a machine-readable code, never a raw stack trace.

**Pagination**: offset (`LIMIT/OFFSET`) is simple but degrades at scale and under concurrent writes (rows shift underneath the client); **cursor pagination** (`WHERE id > <cursor>`) uses an index directly regardless of depth and is immune to shifting — the default for anything that can grow large. Filtering, sorting, and field selection need one guessable convention applied identically across every endpoint.

**Versioning** is the fallback, not the plan — the real skill is evolving *without* bumping a version: additive changes are (almost) always safe, never change an existing field's type or meaning, never remove something without a deprecation window, and be a "tolerant reader" yourself against APIs you consume. When you must version, URI versioning (`/v2/tasks`) is more operationally common than header versioning.

**HATEOAS** (responses include links to what's possible next) is REST's purist constraint, rarely fully implemented but worth knowing. **Alternatives**: GraphQL trades fixed endpoints for client-specified queries (solves over/under-fetching, costs URL-based caching and adds query-complexity risk); gRPC trades human-readability for speed and strict typing (great for internal service-to-service calls); plain RPC is honest when an action genuinely isn't a resource.

**Prove it:** Design a REST API for a real domain with 2+ resources, full CRUD, correct methods/codes, validated schemas, a consistent error envelope, cursor pagination, an idempotency-key scheme on one create endpoint, and a written plan for adding a required field a year from now without breaking clients.

---

## Level 4 · Persistence I — Relational Data, SQL, and Transactions

**Capability:** Design a schema that refuses to hold garbage, write and optimize real SQL, and reason rigorously about concurrent writes.

**Concept cluster:** tables/rows/columns/keys, primary/foreign keys, column types, constraints, normalization and denormalization, SQL (SELECT/INSERT/UPDATE/DELETE, joins, GROUP BY, subqueries), indexes and EXPLAIN, the N+1 problem, transactions and ACID, isolation levels and anomalies, optimistic vs. pessimistic locking, connection pooling, safe migrations.

### Teaching

The relational model stores data as tables of typed rows with no inherent order, connected by **keys** rather than nested references. A **primary key** should be meaningless and stable (a surrogate id, not an email); a **foreign key** forces the database itself to refuse an order pointing at no customer. Column **types matter**: use real date types, real decimal types for money (never floating point), and enums/CHECK constraints for closed sets rather than free text.

**Push invariants into the schema.** NOT NULL, UNIQUE (including composite uniqueness, e.g., `UNIQUE(tenant_id, slug)`), CHECK, and FOREIGN KEY constraints make illegal states *unrepresentable*, not just discouraged — a rule no application bug can ever violate, unlike app-layer validation, which is advisory and can be skipped by any code path, script, or future engineer.

**Normalization** stores each fact exactly once so it can't contradict itself; **denormalization** is its deliberate, eyes-open reversal for a measured, specific slow read path, with a real plan for keeping the copy consistent — never done just because normalizing was inconvenient.

**SQL fluency**: name only needed columns (never `SELECT *`); always scope UPDATE/DELETE with WHERE (run the equivalent SELECT first); **joins** build wider rows by matching keys (inner drops unmatched rows, left keeps every left-side row); **GROUP BY** collapses rows, every selected column must be grouped or aggregated, WHERE filters before aggregation and HAVING after.

**Indexes** (usually B-trees) turn a full table scan into a fast lookup, at the cost of write speed and storage — index foreign keys and frequent WHERE/ORDER BY columns. A **composite index**'s column order matters (it serves a prefix of its columns, not any subset). Read **EXPLAIN** to see the actual query plan; "sequential scan" on a large table is the signal to add an index, then re-run EXPLAIN to confirm the plan changed.

The **N+1 query problem** — one query for a list, then one per row for related data — is the single most common relational performance bug, usually hiding inside ORM lazy-loading. Fix with eager-loading joins or batched `IN` queries; find it by watching query counts scale with row count.

A **transaction** groups writes into an all-or-nothing unit under **ACID**: Atomicity (all-or-nothing), Consistency (constraints hold), Isolation (concurrent transactions don't corrupt each other), Durability (committed survives a crash). **Isolation levels** trade consistency for concurrency: read uncommitted permits **dirty reads**; read committed (Postgres's default) permits **non-repeatable reads**; repeatable read permits **phantom reads**; serializable eliminates all of them at the cost of the most blocking. A **lost update** (two transactions read-then-write the same row, one overwrite silently wins) is fixed by controlling *how* the write happens, not just picking a stricter level: **pessimistic locking** (`SELECT ... FOR UPDATE`, safe under high contention, risks deadlock) or **optimistic locking** (a version column, conditional update, retry on mismatch — scales better under low contention).

> **Common misconception:** The database's default isolation level protects you from lost updates. It doesn't — under read committed, two read-then-write transactions will happily overwrite each other with no error. You must choose a locking strategy (optimistic or pessimistic) yourself.

**Connection pooling** reuses a finite set of open connections; holding one open across a slow unrelated call (a long transaction spanning an external API call) exhausts the pool under load and looks like total service failure even though the database is healthy — keep transactions short, never hold one across a network call to something else.

**Safe migrations** use **expand/contract**: add the new column, backfill, write to both old and new during rollout, cut reads to the new one, then drop the old one later — never collapse a schema change into one step that old and new code can't both survive during a rolling deploy.

**Prove it:** Design a normalized 3+ table schema with real constraints; write a multi-join aggregation query; deliberately create then fix an N+1; show an EXPLAIN plan change after adding an index; write an atomic transfer transaction and name the isolation level and anomaly you're guarding against.

---

## Level 5 · Persistence II — NoSQL, Caching, and the Data Layer

**Capability:** Choose a data store by access pattern, not by default; design and invalidate a cache; reason about consistency without sloganeering.

**Concept cluster:** access-pattern-driven storage, NoSQL families (key-value, document, wide-column, graph), query-first modeling and single-table design, CAP and PACELC, consistency models, BASE vs. ACID, caching locations and strategies, TTL/eviction, invalidation and cache failure modes, read replicas, polyglot persistence.

### Teaching

L4 risks making everything look like a nail. This level's reframe: **stop asking "what's the correct normalized shape" and start asking "what does the code that reads this actually ask for, and how often."** Name the dominant access pattern in one sentence before naming a technology.

**Key-value stores** (Redis, DynamoDB simple) are a hash map — no query language, blazing fast, use when you always know the key (sessions, rate limiters, caches). **Document stores** (MongoDB) hold self-contained nested JSON-like blobs read as a whole, trading write-side duplication for read-side speed — the pitfall is normalizing into many small documents and losing the entire advantage. **Wide-column stores** (Cassandra) handle enormous write volume with a partition key deciding physical placement — you design a table per query, and a query you didn't plan for has no bailout join. **Graph stores** (Neo4j) make multi-hop traversal cheap where SQL would need a self-join per hop.

**Query-first modeling** (DynamoDB single-table design being the extreme case) inverts L4's priority: list every access pattern first, then shape storage — including denormalized copies — so each pattern is one direct lookup. The cost is flexibility: a new access pattern you didn't anticipate is expensive to bolt on.

**CAP** says a distributed store must choose Consistency or Availability *during a network partition*; **PACELC** is the more useful everyday frame — else (normal operation), choose Latency or Consistency, a tradeoff you're making constantly, not just during rare outages. Know, for any given read, whether it's allowed to be stale and by how much.

**Consistency models**, precisely: strong (every read sees the latest write), eventual (replicas converge over time, with a visible staleness window), read-your-writes (a client always sees its own writes), monotonic reads (never see an older value than one already seen). **BASE** (Basically Available, Soft state, Eventually consistent) is ACID's informal, equally legitimate counterpart for problems where availability and scale matter more than instant correctness.

**Caching** is the highest-leverage performance tool available, and its entire difficulty is invalidation. Location determines tradeoffs: in-process (fastest, per-instance, disagrees across instances), distributed (Redis — shared, survives restarts, a network hop), CDN edge (closest to the user, for cacheable public content). **Strategies**: cache-aside (app checks cache, populates on miss — the default, weak on first-miss and stampedes), read-through (cache owns the miss path), write-through (writes both synchronously — fresh but slower writes), write-behind (writes to cache, flushes to DB async — fast but risks losing data on a cache crash). **TTL** bounds staleness bluntly; **eviction** (LRU, LFU) decides what to drop when full.

**Failure modes to recognize on sight**: stale reads (base case); **cache stampede/thundering herd** (a popular key expires, many requests miss simultaneously and hammer the database — fixed with a lock/single-flight, jittered TTLs, or early recompute); **cache penetration** (queries for nonexistent keys always miss — cache the negative result or use a bloom filter); **hot key** (one key overwhelms its single cache shard — mitigate with local caching or replication of that key). Debugging a caching incident starts with "what just happened to the cache," not the database.

**Read replicas** scale reads cheaply, at the cost of **replication lag** — the same read-your-writes problem made concrete (a user's own update looks like it vanished). A real system is **polyglot**: a relational source of truth, a cache in front, maybe a specialized store alongside — with one unambiguous source of truth and everything else a downstream copy that can, in principle, be wrong.

**Prove it:** Add cache-aside with a TTL to your L4 schema's hottest read path; name one query you'd move to a different store family and why; describe your write-path invalidation; walk through a concrete stampede or stale-read scenario and its mitigation.

---

## Level 6 · Authentication, Authorization, and the Security Baseline

**Capability:** Build the identity layer deliberately and defend the standard attack surface as concrete mechanisms, not a checklist.

**Concept cluster:** authn vs. authz, credentials, password hashing (bcrypt/scrypt/argon2), sessions vs. JWT, cookie flags, OAuth2/OIDC, RBAC/ABAC/ownership, enforcement layer and least privilege, OWASP Top 10 (injection, XSS, CSRF, broken access control), TLS, secrets management, validation as security, rate limiting.

### Teaching

**Authentication answers "who are you"; authorization answers "what may you do."** Sequential, independent, and conflating them is the root cause of most breaches — a system that checks only "is there a valid cookie" has authn with no authz.

**Never store a password in any readable form** — not plaintext, not a fast hash like SHA-256 (GPUs compute billions/sec, making dictionary attacks trivial after a breach). Use **bcrypt, scrypt, or argon2** — deliberately slow, auto-salted algorithms purpose-built so an attacker with a stolen table can only try thousands of guesses per second, not billions. Never invent your own scheme; this is one of the few places cleverness is actively dangerous.

**Sessions vs. JWT** is a real architectural choice. Server-side **sessions** (a random ID in a cookie, mapped server-side, often in Redis) give you instant, complete **revocation** — delete the row and it's over everywhere — at the cost of a shared, always-consulted store. **JWTs** are self-contained, signed, stateless — any instance verifies independently with no lookup — but are **hard to revoke before expiry**; mitigate with short lifetimes plus a revocable refresh token, or accept the exposure window as a deliberate tradeoff. Cookies carrying either need **HttpOnly** (JS can't read it, blunting XSS theft), **Secure** (HTTPS only), and **SameSite** (Strict/Lax blocks cross-site attachment — your primary CSRF defense).

> **Common misconception:** JWTs are "more secure" than sessions. They're a different tradeoff, not an upgrade: what you gain in stateless verification you pay for in revocation — a stolen JWT stays valid until expiry unless you build back the revocation machinery sessions give you for free.

**OAuth2** is delegation: a client gets a scoped access token via the authorization-code-with-PKCE flow, never seeing the user's password. It says nothing about identity — that's **OIDC**'s job, adding a signed **ID token** with identity claims. Validate tokens' signature, audience, and expiry yourself; never trust an unvalidated JWT just because it arrived via a redirect.

**Authorization models**: RBAC (roles hold permissions — simple, auditable, rigid), ABAC (policy evaluated against attributes — flexible, harder to audit), and **ownership-based checks** (`resource.owner_id == current_user.id`) — the workhorse pattern for everyday CRUD, and the single most commonly *missing* check in real applications. **Enforce authorization in one deliberate, structural place** (middleware, or a repository scoped to the current user) — never per-handler ad hoc, never client-side only. Apply **least privilege** everywhere: a credential should only ever hold the permissions its job needs.

**OWASP concretely**: **SQL injection** — user input becomes query structure via string concatenation; fixed absolutely by **parameterized queries**, never by "sanitizing" concatenation. **XSS** — unencoded user content executes as script in another user's browser; fixed by output encoding (most frameworks auto-escape; most real XSS happens where someone bypasses that for "just one rich-text field"). **CSRF** — a malicious site rides a victim's existing cookie-based session to make an unwanted authenticated request; fixed by SameSite cookies and/or anti-CSRF tokens (pure header-based Bearer auth is naturally immune, since cross-site forms can't set arbitrary headers). **Broken access control** — the resource-fetch-with-no-ownership-check gap; requires no cryptographic sophistication to exploit (just increment an ID) or to prevent (just add the check, structurally, everywhere).

**TLS everywhere**, no exceptions. **Secrets** live in environment variables or a vault, never in source (a secret committed to git is compromised permanently, rotation required, deletion insufficient). **Input validation** is a first, cheap security layer, not a substitute for parameterization/encoding. **Rate limiting** on auth endpoints specifically defends against brute force and abuse — bcrypt's slowness alone isn't enough against a distributed guesser.

The unifying instinct: use the boring, standard mechanism, apply it uniformly, by construction — put the check somewhere skipping it is structurally impossible, rather than trusting discipline alone.

**Prove it:** Add signup/login with correctly hashed passwords, issue a session or JWT and justify the choice including revocation; enforce ownership on write endpoints from one consistent place; write a threat note on your specific defenses against SQL injection, CSRF, and broken access control.

---

## Level 7 · Work Off the Request Path — Jobs, Queues, and Messaging

**Capability:** Move slow, bursty, or crash-critical work out of the request cycle without losing or double-processing it.

**Concept cluster:** why the request path must stay fast, sync vs. async, background jobs and workers, message brokers (Redis-backed, RabbitMQ, Kafka, SQS), queue vs. pub/sub log, delivery semantics, idempotent consumers, acks and visibility timeouts, retries/backoff/DLQ, ordering and partitioning, the dual-write problem and the outbox pattern, cron jobs, backpressure, fan-out.

### Teaching

A slow handler doesn't just feel slow — it holds a thread/connection/event-loop turn for its entire duration, and under load a handful of slow requests can exhaust your whole concurrency budget for everyone. Move work off the request path when it's **slow**, **bursty**, or **must survive a crash** — not by default, since asynchrony adds a moving part and a gap between "user did X" and "X happened."

The pattern: the handler validates, records that work needs to happen, and returns immediately (often `202 Accepted`); a separate **worker** process picks the job off a **task queue** later. The queue's durability is the whole point — an in-process background thread dies with the process; a real queue survives it.

**Message brokers** aren't interchangeable: Redis-backed queues are the pragmatic default if you already run Redis (durability depends on configuring persistence); RabbitMQ gives real queue semantics (acks, dead-lettering) natively; **Kafka is an append-only, partitioned, distributed commit log**, not a queue — multiple independent consumer groups each read the whole stream at their own pace; cloud queues (SQS) are fully managed at-least-once.

**Queue vs. pub/sub log** is the conceptual fork: a queue models work to be done *once* by *one* consumer; a pub/sub log broadcasts a fact to however many independent subscribers care. Gut check: if processing twice by two systems is correct, you want pub/sub; if it's a bug, you want a queue. Kafka's **consumer groups** get you both — queue-like within a group, pub/sub-like across groups.

**Delivery semantics is the load-bearing idea of this level.** At-most-once (may lose, never duplicates) is actually the *riskier* default for most work. **At-least-once** (never lost, sometimes duplicated) is the practical default of essentially every real broker. **Exactly-once, as a transport guarantee, does not exist** — what you build instead is at-least-once plus an **idempotent consumer**, which achieves exactly-once *effect*. This is the actual solution, not a stopgap.

> **Common misconception:** A broker advertising "exactly-once" lets you skip idempotency. Those features reduce duplicates *within the broker's boundary*; your consumer's side effects (sending an email, calling an external API) sit outside it. The idempotent consumer stays mandatory.

Idempotent consumers use natural idempotency where possible (`SET status = 'shipped'`), or a **dedup key** recorded atomically with the effect (never as two separate steps — a crash between them reintroduces the bug), or a conditional write enforced by a unique constraint. **Acknowledgement** and **visibility timeouts** are the mechanism behind at-least-once: if a consumer doesn't ack in time, the broker assumes the worst and redelivers — which structurally cannot tell "crashed before working" from "finished, then crashed before acking," hence duplicates are guaranteed, not hypothetical.

**Retries need exponential backoff** (growing delay) **plus jitter** (randomization, so synchronized failures don't retry in synchronized waves that re-overwhelm a recovering dependency) — and a **dead-letter queue** for messages that exhaust their retries, so a poison message doesn't block the whole line; alert on DLQ depth.

**Ordering** isn't guaranteed across a pool of consumers by default. **Partitioning** on an entity key (account id, order id) guarantees order *within* a partition while allowing parallelism *across* partitions — don't ask for global ordering you don't need, since it caps parallelism.

The **dual-write problem**: writing to your database and separately publishing a message are two independent operations with a crash window between them where one succeeds and the other doesn't — a real, common bug, not an edge case. The **transactional outbox pattern** fixes it by writing the business row and an outbox row for the message in the *same* database transaction (one atomicity guarantee covers both), with a separate relay publishing from the outbox afterward — durability moves from "hope two systems agree" to "the DB transaction already guaranteed the message exists."

```mermaid
sequenceDiagram
    participant H as Handler
    participant DB as Database
    participant R as Relay
    participant B as Broker
    H->>DB: BEGIN: business row + outbox row, COMMIT
    Note over DB: one transaction guarantees both exist
    R->>DB: poll outbox table
    R->>B: publish message (at-least-once)
    R->>DB: mark outbox row sent
```

**The outbox pattern replaces "hope two systems agree" with one DB transaction — the message provably exists the instant the business write commits.**

**Scheduled/cron jobs** are background jobs triggered by a clock; watch for multiple scheduler instances double-firing the same job (fix with a distributed lock or a designated leader). **Backpressure** bounds unbounded queue growth rather than letting delay silently balloon; **fan-out** turns one trigger into several independent downstream tasks, via pub/sub if the channels are genuinely independent, or explicit enqueueing if it's really one owned workflow.

**Prove it:** Move one slow operation into a worker via a real queue; prove idempotency by delivering a duplicate message with no double effect; configure backoff retries and a DLQ and show a message land there; identify where the dual-write problem could occur in your flow and how an outbox closes it.

---

## Level 8 · Backend Architecture — Monolith to Microservices to Event-Driven

**Capability:** Decide where a system's boundaries should fall and why — not by fashion, but by named forces.

**Concept cluster:** architecture as managing cost of change, coupling/cohesion, the monolith as deployment style, layered architecture, dependency inversion (ports and adapters), the modular monolith and bounded contexts, real signals for microservices, the operational tax of distribution, the distributed monolith anti-pattern, event-driven architecture (commands vs. events, choreography vs. orchestration, sagas), API gateways.

### Teaching

Architecture exists to manage **the cost of change** — how much of the system a given change disturbs. The two governing forces are **coupling** (how much one part depends on another's internals — uncontrolled coupling makes systems brittle) and **cohesion** (how focused one module is — low cohesion means unrelated reasons to change live together). Every style below is a strategy for low coupling, high cohesion, at a different scale — none is inherently "more advanced."

A **monolith** is a **deployment style**: one artifact, in-process calls, one database with real cross-cutting ACID transactions. That's it — it says nothing about code quality. A monolith can be beautifully organized or a **big ball of mud**; these are orthogonal axes, and conflating "monolith" with "legacy mess" is a costly cultural reflex. The monolith is the industry's **correct default** for most systems — you need a specific reason to leave it, not a specific excuse to stay.

Structure a monolith well in three escalating steps. **Layered architecture** (presentation → business → data access, dependencies flowing one direction only) stops the worst mixing but leaves business logic entangled with a specific ORM/database. **Dependency inversion (ports and adapters / hexagonal / clean architecture)** fixes that: the domain core defines interfaces (**ports**) in its own terms; concrete implementations (**adapters**) — Postgres, Stripe, an in-memory fake for tests — plug in from outside, with every dependency pointing inward. This lets you unit-test business logic with zero database and swap infrastructure by writing a new adapter. The **modular monolith** carves the whole app into modules with enforced, narrow public interfaces (via linter rules or **fitness functions**), aligned to **bounded contexts** — boundaries where domain terms have one consistent meaning. This is the modern default: real, mechanically enforced separation with none of the network's cost.

Only extract a real **microservice** for one of three checkable signals: **independent scaling** (uncorrelated load characteristics), **independent deploy cadence**, or **autonomous team ownership** (Conway's Law used as a design tool). "The codebase feels big" or "it's modern" are not signals.

Crossing the network buys a permanent **tax**: network failure becomes a normal case (not an edge case); **no cross-service transaction** (the single biggest thing people underestimate); distributed data; distributed tracing overhead; internal versioning discipline; and permanent eventual consistency. Skip the modular-monolith boundary work first and you get the **distributed monolith** — services split across the network but still coupled (chatty synchronous calls, shared tables, lockstep deploys) — paying every cost of distribution and gaining none of its benefits. Do the boundary work while it's cheap, inside the monolith, before paying to cross the network with it.

```mermaid
flowchart TD
    A["Monolith — the industry default"] --> B{"Coupling pain?<br/>unrelated changes ripple everywhere"}
    B -- no --> A
    B -- yes --> C["Modular monolith:<br/>enforced bounded-context modules"]
    C --> D{"A named signal?<br/>independent scaling ·<br/>deploy cadence · team ownership"}
    D -- no --> C
    D -- yes --> E["Extract exactly that one service"]
    A -. "split early, skip boundary work" .-> F["Distributed monolith:<br/>every cost, no benefit"]
```

**Extraction is earned by a named signal, never by fashion — and splitting before the boundary work buys you the distributed monolith.**

**Event-driven architecture** offers a different shape entirely, built directly on L7's messaging. A **command** directs a specific recipient to act (`ProcessPayment`); an **event** broadcasts a fact that's already happened (`PaymentProcessed`) to whoever cares, with the publisher not knowing or caring who's listening — trading immediate coupling for temporal decoupling. **Choreography** (each service reacts independently, the overall flow emerging from the web of reactions) maximizes decoupling but makes the end-to-end flow invisible in any one place; **orchestration** (a central coordinator explicitly directs each step) makes the flow visible and controllable at the cost of a new coupling point. The **saga** pattern replaces the cross-service transaction you lost: each step commits locally, and a failure triggers a **compensating action** (a refund, not a true rollback) rather than an atomic undo — and the resulting eventual consistency is a UX question, not just a backend one: where does the in-between state become visible to a user?

An **API gateway** in front of multiple deployables absorbs cross-cutting concerns (routing, TLS, auth, rate limiting) so external clients never need to know your internal topology — a direct extension of L2's reverse proxy, now fronting several services.

**Prove it:** Write an ADR for your service: keep it a modular monolith or extract exactly one microservice, naming the specific signal and the resulting failure modes; then redesign one multi-step flow as an event-driven saga, labeling each step command/event, naming compensating actions, and identifying where eventual consistency becomes visible to a user.

---

## Level 9 · Performance, Scaling, Reliability, and Observability

**Capability:** Make a system fast, keep it standing under load and partial failure, and see inside it in production.

**Concept cluster:** latency vs. throughput, percentiles and Little's Law, profiling, vertical/horizontal scaling, load balancing, database scaling (replicas → sharding), reliability patterns (timeouts, retries+jitter, circuit breakers, bulkheads, graceful degradation), backpressure and rate limiting, redundancy and SPOF, observability's three pillars, SLIs/SLOs/error budgets, health checks, graceful shutdown, zero-downtime deploys.

### Teaching

**Latency** (how long one request takes) and **throughput** (work done per unit time) are different axes that don't always move together. **Little's Law** (in-flight requests ≈ arrival rate × latency) explains why a small latency regression can cascade into a total outage: slower requests pile up, consuming finite threads/connections/memory, until the pool exhausts. **Report percentiles, not averages** — a long tail hides behind a mean; **p99** is what your unhappiest users feel and usually the first thing to fall over under more load. Never average percentiles across machines; aggregate the raw distribution first.

**Find bottlenecks by profiling, not guessing** — intuition about what's slow is notoriously wrong. The recurring suspects: the **N+1 query** (L4), a **lock** serializing work that could run in parallel, a **synchronous blocking external call** (catastrophic on an event loop, merely costly on thread-per-request), and missing indexes.

**Vertical scaling** (bigger machine) is simple but bounded and buys zero fault tolerance. **Horizontal scaling** (more instances behind a load balancer) is preferred — but **requires statelessness**, which is exactly why L1's stateless HTTP and L6's externalized sessions matter concretely here; sticky sessions are a trap, not a real fix. Database scaling proceeds in order of cost: **read replicas** first (cheap, scales reads, costs replication lag), then **caching** (L5, often eliminates the need to scale the database at all), and only as a last resort **sharding** (splits data by a shard key — powerful but forfeits cross-shard transactions and is brutally hard to undo).

**Reliability patterns** assume everything fails and answer "given this call might hang or fail, how do I stop it taking down more than it must?" **Timeouts** are the single most under-implemented pattern — without one, a hung dependency ties up resources indefinitely via Little's Law. **Retries need exponential backoff and jitter** (L7's mechanics again) and are only safe on idempotent operations. A **circuit breaker** stops calling a sustained-failing dependency entirely for a cool-down, protecting both caller and dependency; retries handle a blip, breakers handle sustained brokenness. A **bulkhead** isolates one dependency's resource pool from another's so one bad dependency can't starve unrelated healthy requests. **Graceful degradation** serves a fallback for non-critical failures instead of failing the whole request — decided at design time, not during an incident. **Backpressure** and **load shedding** (deliberately rejecting some requests, often via **token-bucket rate limiting**) keep an overloaded system serving *someone*, since trying to serve everyone past capacity tends to serve no one.

**Redundancy** enables **failover**, but you can never actually eliminate a **single point of failure** — only push it further out; know exactly where yours currently sits.

**Observability** rests on three pillars: **structured logs** (machine-parseable, carrying a **correlation/trace ID** through every hop); **metrics**, organized by the **RED method** (Rate/Errors/Duration, for anything request-driven) and the **USE method** (Utilization/Saturation/Errors, for resources — tells you *why* RED looks bad); and **distributed traces** (a request's end-to-end record, made of timed **spans**), which turn a slow request from a mystery into a waterfall diagram. **SLIs** measure quality precisely; **SLOs** set a target over a window; the gap is your **error budget** — reliability reframed as a manageable tradeoff, not a moral absolute. **Alert on symptoms** (SLO breach), never on every possible internal cause, or alert fatigue buries the real 3am incident.

**Health checks** split into **liveness** (is it alive at all — failing triggers a restart) and **readiness** (can it serve traffic right now — failing removes it from rotation without killing it); conflating them causes an orchestrator to restart healthy instances over a flaky dependency blip. **Graceful shutdown** (stop new work, drain in-flight requests, then exit) combined with health checks enables **zero-downtime deploys**: rolling (replace a few at a time), blue-green (cut over all at once, instant rollback), canary (small traffic slice first, watch metrics before rolling further).

**Prove it:** Load-test the service, capture p50/p95/p99, find and fix one real bottleneck with before/after numbers; add timeout + retry-with-backoff-and-jitter + circuit breaker to one dependency and demonstrate graceful degradation when it's down; instrument one endpoint end-to-end with a correlation ID across logs/metric/trace, and define an SLI and matching SLO.

---

## Level 10 · Staff-Level Backend Judgment — Designing and Operating Whole Systems

**Capability:** Take an ambiguous business problem and derive a whole system design, defending every load-bearing decision.

**Concept cluster:** requirements-driven design, back-of-the-envelope capacity estimation, the full-stack design method, store selection per access pattern, cross-service consistency boundaries, threat modeling as a design input, sync/async decomposition, architectural blending, designing-in performance/reliability/observability, phased evolution, blast radius and reversibility, Conway's law prescriptively, ADRs and fitness functions, cost/build-vs-buy, the discipline of simplicity.

### Teaching

This level adds no new technical skill — it's holding L1–L9 at once, in service of one decision. The tell that separates staff-level design from mid-level: a mid-level design starts from a technology ("we'll use Kafka and microservices"); a **staff-level design starts from requirements and lets the technology fall out**. The requirements that always matter: **traffic shape** (steady vs. spiky, read- vs. write-heavy), **data volume and growth curve**, **consistency needs** (does a stale read cost money or nothing), **latency budget**, **failure tolerance**, **team size/topology**, and **cost**. State assumptions explicitly when the prompt is vague — never silently design against no numbers at all.

**Back-of-the-envelope estimation** exists to find out fast whether a problem needs worrying about: QPS (daily/monthly figure divided down, then multiplied by a peak factor of 3-10x, since peaks — not averages — break systems), storage (record size × count, projected forward), bandwidth, and a rough cost check to catch an accidentally expensive design. Precision doesn't matter; knowing what breaks first does.

The **full-stack method** walks the stack in a deliberate, dependency-respecting order: (1) API contract (L3) forces concreteness about what the system does; (2) data model and store selection (L4/L5), justified by the access patterns the API implies; (3) consistency and transaction boundaries — decide where a saga (L7/L8) is needed versus where eventual consistency is fine, and draw the boundary explicitly on a diagram; (4) auth and threat model (L6) as a design input, not an afterthought — sensitive data can itself justify a service boundary, independent of scaling; (5) sync vs. async decomposition (L7), driven by the latency budget; (6) architectural style (L8) — chosen *last*, once the above is known, never first; (7) performance/reliability/observability plan (L9) with concrete SLOs and named patterns per dependency, baked in from day one because retrofitting is dramatically more expensive; (8) what breaks first, and the phased evolution path. Real systems are **polyglot on purpose** and **hybrid on purpose** — mostly a modular monolith, with one or two services extracted at seams where a named signal (scaling, cadence, team, or blast radius) genuinely exists, never because a component "feels big enough."

A **phased evolution plan** for each anticipated pressure point names three things: the **trigger signal** (specific and measurable, not "if we get bigger"), the **next step** (concrete enough for a different engineer to execute later), and the **rollback cost** (cheap-to-reverse steps you can take on a hunch; expensive ones — like a sharding key — you take only once the trigger has actually fired). The **strangler-fig pattern** replaces components incrementally rather than via a risky big-bang rewrite.

Two lenses applied to the whole design: **blast radius and reversibility** — spend scrutiny in proportion to (cost of being wrong) × (cost of discovering it late), not evenly; and **Conway's Law used prescriptively** — if you want a system boundary, propose the team structure that will produce it, rather than fighting organizational gravity with architectural discipline alone.

Two habits that make judgment durable: an **architecture decision record (ADR)** captures the context, options, choice, and — critically — the condition under which you'd revisit it, so a later proposal to change course can be checked against a real trigger instead of re-litigated from scratch. A **fitness function** is the automated version — a CI check that fails the build the moment an architectural property (a dependency-direction rule, a latency budget) is violated, enforcing intent that a document alone will decay.

**Cost-awareness**: build what's your actual differentiation; buy the undifferentiated heavy lifting (payments, email deliverability, identity, log aggregation) a specialist does better and cheaper — state this reasoning explicitly rather than assuming it.

The unifying, hardest-earned skill: **most complexity is a liability**, and choosing the *simplest* design that meets the real, stated requirements is more senior than deploying every pattern you know. This isn't a permanent commitment to simplicity — it's paired with a concrete, written trigger for when you'd change your mind.

**Prove it:** Given an ambiguous prompt ("design a link shortener / ticket-booking system / notification service at 10M users"), produce a full design document: clarified requirements and assumptions; back-of-the-envelope capacity math; justified store(s) and consistency model with an explicit transaction boundary; API contract and threat posture; sync/async and architectural-style decisions with named signals; a performance/reliability/observability plan with concrete SLOs; what breaks first and the phased evolution path with trigger/step/rollback for each; and a closing paragraph naming where you deliberately chose the simpler option, and why.

---

## Glossary

**ABAC** — authorization by evaluating attributes of user/resource/context against policy; flexible, harder to audit than RBAC.
**ACID** — Atomicity, Consistency, Isolation, Durability: the four guarantees a relational transaction gives.
**Ack (acknowledgement)** — a consumer's signal that a message was processed; unacked messages get redelivered after a timeout.
**Adapter** — in ports-and-adapters, the concrete implementation (Postgres, Stripe) of a domain-owned interface.
**API Gateway** — single entry point handling routing, auth, rate limiting, TLS for one or more backend services.
**At-least-once / at-most-once / exactly-once delivery** — never-lost-but-maybe-duplicated / maybe-lost-never-duplicated / a largely illusory transport guarantee achieved in practice via at-least-once + idempotency.
**Backpressure** — a system signaling producers to slow down rather than absorbing unbounded work.
**BASE** — Basically Available, Soft state, Eventually consistent: the informal NoSQL counterpart to ACID.
**Bcrypt** — a deliberately slow, salted password-hashing function.
**Big ball of mud** — a system with no discernible architecture; orthogonal to monolith vs. microservices.
**Blast radius** — how much of a system/how many users are affected when something fails or deploys badly.
**Bounded context** — a boundary within which domain terms have one consistent meaning.
**Bulkhead** — isolating one dependency's resources so it can't starve others.
**Cache-aside / read-through / write-through / write-behind** — caching strategies differing in who populates the cache and when writes propagate.
**Cache stampede / thundering herd** — many requests missing a just-expired popular key simultaneously and hammering the source.
**Cache penetration** — repeated lookups for nonexistent keys bypassing the cache every time.
**CAP theorem** — during a partition, a distributed store must choose Consistency or Availability.
**Choreography / Orchestration** — event coordination with no central coordinator vs. an explicit one directing each step.
**Circuit breaker** — stops calling a sustained-failing dependency for a cool-down period.
**Command / Event** — an instruction to a specific recipient vs. a broadcast fact that already happened.
**Compensating action** — in a saga, the operation that semantically undoes a completed step after a later step fails.
**Connection pooling** — reusing a finite set of open DB connections instead of opening one per request.
**Consumer group** — Kafka's unit of parallel consumption; queue-like within a group, pub/sub-like across groups.
**Correlation ID (trace ID)** — a unique id propagated through logs/traces so one request can be reconstructed system-wide.
**Coupling / Cohesion** — how much a module depends on another's internals / how focused a module is on one purpose.
**CSRF** — a malicious site riding a victim's cookie-based session into an unwanted authenticated request.
**Cursor pagination** — paging via an opaque pointer to the last item seen, stable and index-friendly at scale.
**Dead-letter queue (DLQ)** — where messages land after exhausting retries, so they stop blocking the main queue.
**Dependency inversion / Ports and adapters** — infrastructure depends on the domain, not vice versa.
**Distributed monolith** — services split across the network but still tightly coupled; worst of both worlds.
**Dual-write problem** — updating a database and publishing a message as two non-atomic steps that can diverge on crash.
**Eventual consistency** — replicas converge over time, with a visible window of possible staleness.
**Exponential backoff / Jitter** — growing retry delays / randomizing them so retries don't arrive in synchronized waves.
**Fitness function** — an automated test that fails the build if an architectural property is violated.
**Foreign key** — a column constrained to match a primary key in another table.
**HATEOAS** — REST responses include links describing available next actions.
**Idempotency / Idempotency key** — repeating an operation has the same effect as doing it once / a client token making a non-idempotent op safe to retry.
**Index / EXPLAIN** — an auxiliary structure (usually B-tree) speeding lookups / the command showing a query's actual execution plan.
**Isolation level** — read uncommitted → serializable, controlling which concurrency anomalies (dirty read, non-repeatable read, phantom, lost update) are possible.
**JWT** — a signed, self-contained token of claims, stateless but hard to revoke before expiry.
**Least privilege** — granting only the permissions actually needed.
**Little's Law** — in-flight requests ≈ arrival rate × latency.
**Load balancer / Load shedding** — distributes requests across instances / deliberately rejects some requests under overload.
**Message broker** — infrastructure (Redis, RabbitMQ, Kafka, SQS) decoupling producers from consumers in time.
**Microservice / Modular monolith / Monolith** — an independently deployable service justified by a real signal / a single deployable with enforced internal module boundaries / one deployable artifact with in-process calls and shared transactions.
**Middleware** — cross-cutting code run in an ordered pipeline before/after handlers.
**Migration (expand/contract)** — a safe, staged schema change that both old and new code can survive during rollout.
**N+1 query problem** — one query per row instead of a single join/batch.
**Normalization / Denormalization** — storing each fact once / deliberately duplicating for read performance.
**OAuth2 / OIDC** — delegated authorization via scoped access tokens / an identity layer on top adding a signed ID token.
**OWASP Top 10** — the most critical, concrete web app security risks.
**Outbox pattern** — writing a message to a table in the same transaction as business data, relayed afterward, fixing the dual-write problem.
**Parameterized query** — SQL sent with placeholders and data bound separately; eliminates SQL injection.
**PACELC** — else (no partition), choose Latency or Consistency.
**Percentile (p50/p95/p99)** — the latency value below which that fraction of requests fall; reveals the tail averages hide.
**Pessimistic / Optimistic locking** — locking rows up front vs. detecting conflicts at commit via a version column.
**Primary key** — the column uniquely identifying a row.
**Queue vs. pub/sub log** — work done once by one consumer vs. a fact broadcast to every subscriber.
**RBAC** — authorization via roles holding permissions.
**RED / USE method** — Rate/Errors/Duration for request-driven services; Utilization/Saturation/Errors for resources.
**Read replica / Replication lag** — a read-only synced copy of the primary / the delay before a write appears there.
**Reverse proxy** — sits in front of your app for TLS termination, static files, load balancing.
**REST** — modeling a domain as resources addressed by URLs, manipulated via HTTP method semantics.
**Route / Routing** — matching method+path to a handler function.
**Saga** — a multi-step cross-service transaction achieved via local commits plus compensating actions instead of a distributed transaction.
**SameSite / HttpOnly / Secure** — cookie flags controlling cross-site sending / JS access / HTTPS-only transmission.
**Session** — server-side identity state referenced by a cookie id; easy to revoke, needs shared storage to scale.
**Sharding (partitioning)** — splitting a dataset across DB instances by a shard key; powerful, costly, hard to undo.
**SLI / SLO / Error budget** — a precise quality measurement / a target for it over a window / the allowed gap from 100%.
**Socket** — the OS endpoint where a program accepts network connections.
**Statelessness** — a server retaining no per-client memory between requests; the basis of easy horizontal scaling.
**Status code** — the three digits in an HTTP response indicating success/redirect/caller-fault/server-fault.
**Strangler-fig pattern** — incrementally routing behavior from an old system to a new one instead of a big-bang rewrite.
**Timeout** — an upper bound on how long to wait for an operation before giving up.
**Transaction** — a group of DB operations executed as one atomic unit.
**TTL** — an expiry duration after which a cached entry is considered stale.
**Visibility timeout** — the window a dequeued message is hidden from other consumers before redelivery.
**XSS** — injected script executing in another user's browser due to unencoded output.
**Zero-downtime deploy (rolling/blue-green/canary)** — releasing without dropping in-flight requests.

## TL;DR

| Level | The one thing to retain |
|---|---|
| 1 | HTTP is stateless plain text; status codes answer "whose fault?" — never return 200 with an error in the body |
| 2 | Web server parses, app decides; middleware order matters; know your concurrency model or one slow line freezes everything |
| 3 | An API is a promise: nouns as resources, consistent codes/errors everywhere, cursor pagination, evolve additively before versioning |
| 4 | Push invariants into the schema; read EXPLAIN; keep transactions short; lost updates need explicit locking, not just an isolation level |
| 5 | Pick stores by access pattern; caching's whole difficulty is invalidation — know stampede, penetration, and hot-key on sight |
| 6 | Authn ≠ authz; slow hashes only; enforce ownership checks structurally, in one place; parameterize, encode, SameSite |
| 7 | At-least-once + idempotent consumer is the real exactly-once; backoff + jitter + DLQ; outbox closes the dual-write window |
| 8 | Monolith is the correct default; extract a service only on a named signal (scaling, cadence, ownership) — or inherit a distributed monolith |
| 9 | Report percentiles, not averages; timeouts everywhere; alert on symptoms; liveness ≠ readiness |
| 10 | Start from requirements, choose architecture last, write the trigger for changing your mind — the simplest sufficient design is the senior one |
