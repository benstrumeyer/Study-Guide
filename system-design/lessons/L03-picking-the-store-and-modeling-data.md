# Lesson 3 — Picking the Store and Modeling the Data

> **The access pattern is the spec**: your database choice is correct if and only if your most frequent query maps to a single, direct lookup — everything else is a secondary concern.

**Tier:** Novice  ·  **Lesson handle:** The URL shortener's data model: the key/value or table design with fields and types, the dominant access pattern in one sentence, and a comparison of two short-code generation strategies naming what each trades.

---

## Intuition

Imagine you are designing the filing system for a large office building, and you have two options.

The first is a **library card catalog** — hundreds of tiny drawers labeled by subject, author, title, keyword, and cross-reference. Someone can ask "find me everything on 19th-century maritime law" and you can pull cross-referenced cards and assemble a rich answer to a question you never anticipated. The cost: every new document means deciding which drawers it belongs in and updating the index.

The second is a **coat check** — a numbered rack. Patron hands you ticket 847, you walk directly to hook 847 and retrieve the coat in seconds. No catalog, no search. The cost: you can only look things up by ticket number. "Find all coats with a red lining" means walking every hook.

Relational databases are the card catalog. Key-value and document stores are the coat check.

The engineer's temptation is to always build the card catalog, because it feels more capable and more "correct." But capability you don't exercise is complexity you pay for every day. If your system will overwhelmingly ask "given this short code, what URL does it point to?" you are paying catalog maintenance costs for a coat-check question. The coat check wins.

The insight that unlocks the rest of this lesson: **choose your store by how you will retrieve data, not by what you know or what feels familiar.** Before you name a database technology, name your dominant access pattern. The store follows from the pattern.

---

## What's actually happening

### When relational fits

A relational database organizes data into tables — rows and columns with defined types — and enforces relationships between tables through foreign keys. Its critical capability is the **join**: combining data from multiple tables at query time based on a shared value, which lets you answer questions that were not fully anticipated when the schema was designed.

Relational databases shine in three situations.

First, when the data has genuine **relationships** that need to be traversed. A user has many orders, each order has line items, each line item references a product in a category. "Which users bought an 'outdoor' product last month?" traverses three or four joins — natural for a relational database. A key-value store would need this data pre-joined at write time, which only works if you knew the question in advance.

Second, when you need **transactions** — a set of writes that all succeed or all fail, leaving no partial state. A bank transfer is the textbook case: debit A and credit B must be atomic; if the server crashes between them, the database rolls back. Relational databases provide the ACID guarantees (Atomicity, Consistency, Isolation, Durability). Most key-value stores support multi-key transactions only in limited forms, or not at all.

Third, when the **queries are varied and not fully known at write time**. Analytics dashboards, admin panels, reporting tools slice data differently depending on what the user clicks. A relational database lets you add a secondary index on any column after the fact. In a key-value store keyed by user ID, "all users who signed up in the last 30 days" is a full scan.

The tradeoffs relational databases carry: schema rigidity (altering a column across hundreds of millions of rows is painful), join resolution overhead at query time, and difficulty scaling writes horizontally without giving up some transactional guarantees. These costs are worth paying when the access patterns justify them.

### When key-value and document fit

A key-value store is as simple as its name: given the key, retrieve the value in roughly constant time. No schema enforcement, no join, no secondary query path unless you build one. The value is opaque to the database — a string, a JSON blob, a binary payload.

A document store is a mild generalization: the value is a structured document (usually JSON or BSON), and the database understands its structure enough to index nested fields and support some query operators. But the primary design assumption is still "look up a document by its identifier."

These stores excel when three things are true simultaneously.

First, **high-volume lookup by a known key**. If every read is "give me record X by its identifier" at millions of reads per second, the relational machinery of query planners and join resolution is overhead you pay for nothing. A key-value store serves the lookup as a single hash or tree probe with no planning step.

Second, a **single, stable access path**. A session store is the canonical example: you always look up by session ID — never by user email, never by creation time. The access pattern is locked. If "query all sessions created before date X" were a requirement, the session store would be the wrong home for it (or you would materialize a separate index).

Third, **flexible or heterogeneous schema**. If records have meaningfully different shapes — user A has a shipping address, user B does not; item X has a color, item Y has a voltage — a document store handles this with no migration. Relational tables handle nullable columns clumsily and adding optional fields at scale painfully.

The tradeoff these stores carry: any query beyond the primary key is your problem. Lookup by email means maintaining a separate lookup structure, denormalizing into a secondary collection, or accepting a full scan. Every secondary access pattern you discover late becomes a refactoring project.

```mermaid
flowchart TD
    A["Name the dominant access pattern:<br/>'Given ____, retrieve ____'"] --> B{"Is it a lookup<br/>by one known key?"}
    B -- No --> R[Relational candidate]
    B -- Yes --> C{Need multi-record transactions,<br/>joins, or varied ad-hoc queries?}
    C -- Yes --> R
    C -- No --> D{Schema heterogeneous<br/>or read volume very high?}
    D -- Yes --> K[Key-value / document candidate]
    D -- No --> E[Either works — justify from<br/>secondary queries, name the tradeoff]
```

**The store choice falls out of one question — is the hot query a single-key lookup? — refined by transactions, query variety, and schema shape.**

### Naming the dominant access pattern and checking the model serves it

Before drawing a single table or key structure, write one sentence in the following form:

> "Given \_\_\_\_, retrieve \_\_\_\_."

This is your dominant access pattern. URL shortener: "Given a short code, retrieve the long URL." Social feed: "Given a user ID and a cursor, retrieve the 20 most recent posts." Session store: "Given a session ID, retrieve the session payload."

Now ask: does the proposed data model answer this sentence in a **single, direct lookup** — no join, no secondary scan, no in-application assembly? If yes, the model serves the pattern. If no, the model is fighting it, and every request pays a compound cost.

The dominant access pattern is not the only access pattern — it is the one that happens most often, at the highest volume, on the critical path of user-facing requests. Other patterns (analytics, admin lookups, background jobs) can tolerate more latency and be served by secondary structures or infrequent scans. Do not optimize the primary data model for the query that runs once a day.

> **Common misconception:** "Pick the database first, then figure out the schema." Backwards. The access pattern determines the model, and the model determines which store types are even candidates. A technology named before the access-pattern sentence is written is a guess dressed up as a decision.

### Modeling the URL shortener

The URL shortener is the canonical novice-level system design problem because the access pattern is so clean it reveals the choice almost immediately.

The functional requirements from rung 2 might look like:

- A user submits a long URL and receives a short code (e.g. `abc123`).
- Anyone who visits `short.ly/abc123` is redirected to the original long URL.
- Optionally, the creator can see how many times their link was clicked.

The dominant access pattern is: **"Given a short code, retrieve the long URL."**

Every record in your store needs:

| Field | Type | Notes |
|---|---|---|
| `short_code` | string | The key — 6-8 characters, globally unique |
| `long_url` | string | The value — the redirect destination |
| `owner_id` | string/UUID | Which user created this link |
| `created_at` | timestamp | When the link was created |
| `click_count` | integer | Incremented on each redirect |

As a **relational table**:

```sql
CREATE TABLE short_links (
  short_code  VARCHAR(10)   PRIMARY KEY,
  long_url    TEXT          NOT NULL,
  owner_id    UUID          NOT NULL,
  created_at  TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
  click_count BIGINT        NOT NULL DEFAULT 0
);
```

The primary key is `short_code`. A lookup by short code hits the primary key index directly — one query, no joins.

As a **key-value store**, the key is literally the short code and the value is the rest of the record, probably serialized as JSON:

```
key:   "abc123"
value: {
  "long_url":    "https://example.com/very/long/path",
  "owner_id":    "user_9f3a",
  "created_at":  "2024-03-15T10:22:00Z",
  "click_count": 47
}
```

Both models answer the dominant access pattern in one direct lookup. The choice hinges on secondary requirements: if "show me all links created by user X" must be a first-class fast query, a relational table with an index on `owner_id` handles it cleanly. If that query is rare, a separate lookup table or background scan is acceptable and the key-value model stays simpler under high read load.

At typical interview scale, **either model is defensible**. The point is not to pick the right answer — it is to articulate the reasoning: state the dominant access pattern, show the model serves it directly, then name what secondary queries you are trading away.

### The short-code generation sub-problem

You have a data model. Now you need to produce the `short_code` field. This sounds trivial and turns into a surprisingly rich sub-problem. Three common strategies:

**Strategy 1: A global counter.**
A single auto-incrementing integer; each new link gets the next value, base-62 encoded into a short alphanumeric string. Uniqueness is guaranteed because a central authority issues each value exactly once.

The tradeoff: the counter is a **coordination bottleneck**. Every write must increment it atomically; if it is a single database row behind a lock, all writes serialize through that lock. Manageable at moderate scale, painful as write throughput climbs into the thousands per second. Pre-allocating ranges (batching N integers into application memory) mitigates this but adds complexity and can waste codes on server restart.

**Strategy 2: Hash the long URL.**
Run the long URL through a hash function (MD5, SHA-1, SHA-256) and take the first 6-8 characters. No coordination — two servers hashing the same URL independently produce the same code.

Two tradeoffs. First, **collisions**: different URLs can share a hash prefix. Low probability but not zero, so you must check whether the code exists and retry with a suffix or longer prefix. Second, **idempotency cuts both ways**: the same URL always yields the same code — nice for deduplication, but a privacy problem if it reveals that someone else already shortened the same URL.

**Strategy 3: Randomly generated code.**
Generate a random 6-8 character alphanumeric string. No coordination, no content-derived collisions.

The tradeoff: a uniqueness check before insert. With a code space large relative to the record count, collisions are rare and the check is fast — but it is still a read-before-write on the hot path, and two workers can generate the same code and both pass the check before either write lands, requiring a retry loop.

> **Common misconception:** "Random 6-character codes are so unlikely to collide that no check is needed." The birthday effect makes duplicates appear far earlier than intuition suggests as the store fills — every random-generation scheme needs a uniqueness check or a unique constraint plus retry.

For most interview discussions, the preferred approach is: **pre-generate random codes in batches, store them in a pool, and hand them out one at a time**. This amortizes the uniqueness check across the pool rather than per-request, eliminates the live counter's coordination bottleneck, and is straightforward to implement. When the pool runs low, a background worker refills it.

| Strategy | Coordination on hot path | Collision handling | Notable property |
|---|---|---|---|
| Global counter | Yes — every write | None needed | Sequential codes are guessable/enumerable |
| Hash of URL | No | Check + retry on prefix collision | Idempotent — dedup feature or privacy leak |
| Random per-request | No | Uniqueness check + retry loop | Read-before-write on hot path |
| Pre-generated pool | Minimal — pool refill only | At fill time, off the hot path | Extra pool-management infrastructure |

This sub-problem previews a recurring theme: generating globally unique identifiers at scale always trades among coordination (slow but guaranteed), collision probability (fast but needs retry logic), and predictability (sequential vs random vs content-derived).

---

## The workflow (copy this)

Use this six-step sequence every time you are asked to design a new service and need to make a storage decision.

1. **State the dominant access pattern in one sentence.** Write "Given \_\_\_\_, retrieve \_\_\_\_." If you cannot write it without hedging or listing three alternatives, you have not understood the requirements yet. Go back to the requirements phase.

2. **List the data the operations touch.** Every field the dominant read needs, every field the dominant write produces, every field secondary operations might need. Group them by the record they describe.

3. **Match the store type to the access pattern.** Is the dominant pattern a lookup by a known key? If yes, key-value or document is a candidate. Does the system need multi-record transactions, joins, or varied query dimensions? If yes, relational is a candidate. Write one sentence justifying the choice from the access pattern, not from familiarity.

4. **Sketch keys, tables, and fields with types.** If relational: one `CREATE TABLE` block per entity. If key-value: a key structure and a sample value with field names and types. This is a sketch, not production DDL.

5. **Verify the hot query maps to one direct lookup.** Does the pattern from step 1 resolve to a single primary key lookup? If it requires a join, a secondary index scan, or multiple round trips, revise the model. If it genuinely cannot resolve in one lookup, call that out and name the tradeoff.

6. **Decide ID generation.** For every entity needing a generated identifier, name the strategy — counter, hash, random, or pre-generated pool — and state what it trades: coordination overhead, collision handling, predictability.

---

## Produce the artifact

Below is the artifact template for the URL shortener. Fill in the bracketed sections in your own answer.

```
=== URL SHORTENER DATA MODEL ===

Dominant access pattern:
  Given a short_code, retrieve the long_url (and optionally increment click_count).

Store choice: [relational table | key-value store]
Justification (one sentence from access pattern, not familiarity):
  [e.g. "The dominant access pattern is a single-key lookup with no joins needed
   on the hot path, and a relational table with short_code as primary key serves
   this directly while still supporting owner-based queries via a secondary index."]

Data model:

  Table: short_links   (or key-value equivalent)
  -----------------------------------------------
  short_code   VARCHAR(10)   PRIMARY KEY
  long_url     TEXT          NOT NULL
  owner_id     UUID          NOT NULL
  created_at   TIMESTAMPTZ   NOT NULL
  click_count  BIGINT        DEFAULT 0

  Hot query:
    SELECT long_url FROM short_links WHERE short_code = 'abc123';
    -- One primary key lookup. No join. O(log n) via clustered index.

=== SHORT-CODE GENERATION COMPARISON ===

Strategy A: Global counter
  How it works: single auto-incrementing integer, base-62 encoded.
  Uniqueness guarantee: yes — centrally issued.
  Coordination required: yes — every write serializes through the counter.
  Collision handling: none needed.
  Key tradeoff: counter becomes a write bottleneck at high concurrency;
                mitigated by range pre-allocation but adds complexity.

Strategy B: Pre-generated random pool
  How it works: background worker generates random codes, checks uniqueness,
                stores valid ones in a pool table; application pops from pool on each write.
  Uniqueness guarantee: yes — uniqueness check happens at pool-fill time, not request time.
  Coordination required: minimal — only when pool runs low (background process).
  Collision handling: at pool-fill time; rare with sufficient code space.
  Key tradeoff: requires a pool management job and slightly more infrastructure;
                in return, hot write path has no coordination overhead.

Chosen strategy for this design: [A | B]
Reason: [one sentence tying the choice to the scale from the back-of-envelope in rung 2]
```

---

## Pitfalls

**Pitfall 1: Choosing the database you already know**
The tell: your justification uses phrases like "I'm most comfortable with MySQL" or "we always use Postgres at work" — the selection is about familiarity, not the access pattern.
Fix: write the access pattern sentence first, before naming any technology. Then ask which store type serves that sentence in one direct lookup. If the store you know does not match, say so — and if team expertise is a real practical tradeoff, name it as one.

**Pitfall 2: Modeling for the imagined query, not the frequent one**
The tell: the primary key is optimized for a "nice to have" query — keying on `created_at` for imagined time-based reports — while the actual dominant query (lookup by short code) now needs a secondary index scan on every user-facing request.
Fix: return to step 1. The dominant access pattern drives the primary key. Every other query is secondary and can pay the cost of a secondary index or separate structure.

**Pitfall 3: Over-normalizing a key-value workload**
The tell: a simple record decomposed into three related tables ("URLs table, Users table, URL_User junction table") for a system where every read is a single-entity lookup and no many-to-many relationship is ever traversed.
Fix: normalize for relationships that genuinely need traversal at query time. If the dominant read touches one entity and related data can be embedded without update anomalies, embed it. Normalization is a tool against redundancy and inconsistency — not a correctness requirement for every system.

**Pitfall 4: Ignoring ID generation until it bites**
The tell: the sketch shows a `short_code` field but the candidate says "we'll figure out ID generation later." The interviewer asks how two servers handle simultaneous requests and there is no answer.
Fix: address ID generation when you finalize the data model. It takes thirty seconds to say "pre-generated random pool, checked for uniqueness at fill time, so the hot path has no coordination" — and that sentence closes the concurrency question before it is asked.

**Pitfall 5: Assuming NoSQL means no modeling**
The tell: the candidate picks a document store, says "we don't worry about schema because it's schema-less," and the data model sketch is empty.
Fix: schema-less means the database does not enforce the schema — your application enforces it implicitly on every read. A document store requires at least as much thought about data shape as a relational one; the difference is who checks it. Sketch the field names and types anyway.

> **Common misconception:** "Schema-less" is a license to skip modeling. It is a property of the enforcement mechanism, not of the data — a schema always exists; the only question is whether the database or your application code is the enforcer.

**Pitfall 6: Treating the dominant access pattern as the only access pattern**
The tell: a model perfectly optimized for the hot read, and no answer to "how does a user see all the links they created?"
Fix: after optimizing for the dominant pattern, list every other query the system must support and say how each is served — secondary index, separate lookup table, background aggregation, or accepted full scan on a small dataset. Name the tradeoff explicitly rather than leaving a gap.

---

## Terms used

- **Relational database**: a database that organizes data into tables of rows and columns, enforces relationships between tables via foreign keys, and supports flexible queries including joins across multiple tables. Examples: PostgreSQL, MySQL, SQLite.

- **Key-value store**: a database whose entire interface is "put a value at this key" and "give me the value at this key." Lookups by any dimension other than the key require additional structure. Examples: Redis, DynamoDB (in its simplest use), Memcached.

- **Document store**: a key-value store where values are structured documents (typically JSON), and the database can index fields within the document to support some query operators beyond the primary key. Examples: MongoDB, Firestore, CouchDB.

- **NoSQL**: an umbrella term for databases that do not use the relational table model as their primary data structure. Includes key-value stores, document stores, wide-column stores, and graph databases. The term describes what these systems are not (not relational/SQL) rather than a coherent property they share.

- **Schema**: the defined structure of data — field names, types, constraints, and relationships. In a relational database the schema is enforced by the database engine. In a document store the schema is enforced by the application. In both cases, a schema exists; the difference is who checks it.

- **Access pattern**: the specific question a query asks of the data, expressed as "given X, retrieve Y." The dominant access pattern is the question asked most often, at highest volume, on the critical user-facing path.

- **Primary key**: the field (or combination of fields) that uniquely identifies a record and determines how the database physically organizes and indexes it. In a relational table: `PRIMARY KEY`. In a key-value store: the key itself.

- **Transaction**: a set of database operations that execute as a unit — either all succeed or all fail, with no partial state persisted. Essential for maintaining consistency when multiple records must change together.

- **Join**: a relational database operation that combines rows from two or more tables based on a shared field value. Enables answering questions that span multiple entities. Has no direct equivalent in pure key-value stores.

- **Normalization**: the process of organizing a relational schema to reduce redundancy and anomalies by decomposing data into separate tables connected by foreign keys. Normalized schemas trade query flexibility for write simplicity and consistency.

- **Collision**: in the context of ID generation, a collision occurs when two different inputs (or two independent random draws) produce the same output identifier, threatening uniqueness. Collision handling strategies include retry loops, longer identifiers, or coordination.

- **ID generation**: the mechanism by which new records receive unique identifiers. Common strategies: auto-incrementing counter (coordinated), hashing input data (deterministic, collision-prone at prefix), random generation (uncoordinated, requires uniqueness check), and pre-generated pools (amortized uniqueness check, no hot-path coordination).

---

## Check yourself

1. What one-sentence template captures a dominant access pattern, and what test does your data model have to pass against it?
2. Name the three situations where a relational database is the right fit, and the three conditions under which key-value/document stores excel.
3. For the URL shortener, why is either a relational table or a key-value store defensible — and what actually decides between them?
4. Compare the global counter and the pre-generated random pool for short-code generation: what does each trade?
5. Why does "schema-less" not mean "no schema"?

<details><summary>Answers</summary>

1. "Given \_\_\_\_, retrieve \_\_\_\_." The model passes if that sentence resolves to a single, direct lookup — no join, no secondary scan, no in-application assembly.
2. Relational: traversable relationships (joins), multi-record transactions (ACID), varied queries not known at write time. Key-value/document: high-volume lookup by a known key, a single stable access path, flexible/heterogeneous schema.
3. Both serve "given short code, retrieve long URL" in one primary-key lookup. The deciding factor is secondary requirements — e.g. whether "all links by user X" must be a first-class fast query (favors relational with an `owner_id` index) versus maximal simplicity under high read load (favors key-value).
4. Counter: guaranteed uniqueness with no collision handling, but every write serializes through a coordination point (mitigated by range pre-allocation at the cost of complexity). Pool: no hot-path coordination because uniqueness is checked at fill time, but you need pool-management infrastructure and a background refill job.
5. The schema still exists — field names, types, expectations — but the application enforces it implicitly on every read instead of the database enforcing it on write. You must still model the data.

</details>

---

## Going deeper

**Read:**
- Any introductory chapter on the relational model will deepen your intuition for normalization and joins — focus on understanding why foreign keys and third normal form exist, not just the syntax.
- For key-value and document stores, look for writing on "single-table design" patterns — this counterintuitive idea (putting multiple entity types in one table, keyed deliberately) illustrates how access-pattern-first thinking changes data modeling entirely.
- Amazon's original Dynamo paper (2007, freely available; the design ancestor of DynamoDB) is an excellent account of why a major system chose a specific storage model from operational constraints — worth reading once you are comfortable with the basics.

**Practice:**
- Take the social feed system (posts, follows, timelines) and write the dominant access pattern sentence for each of the three main reads: load a user's feed, look up a single post, look up a user's profile. For each, sketch a table or key structure and verify that the hot query resolves in one lookup. Note where the models conflict — a post that must be retrieved by ID (key-value friendly) but also queried by author (needs a secondary path).
- Try modeling a ride-hailing system's trip record. A trip has a driver, a rider, a start location, an end location, a status, and a fare. Write two different schemas — one relational, one document — and list one access pattern each model handles better than the other.

**Bridge to Rung 4:**
You now have a data model and a primary key, and your dominant access pattern resolves to a single lookup on that key. In rung 4 you will discover that "single lookup" is not automatically fast — without the right physical structure, even a primary-key search degrades on a large table. Rung 4 is about **indexes**: the B-tree structures that turn a linear scan of millions of rows into a logarithmic search, and the write overhead and storage cost you pay to maintain them. The model is the foundation; the index is what makes the hot query fast at scale.

---

## TL;DR

- Write the dominant access pattern first: "Given \_\_\_\_, retrieve \_\_\_\_." The store follows from the pattern, never from familiarity.
- The model is correct when the hot query resolves in **one direct lookup** — no join, no secondary scan, no in-app assembly.
- Relational fits: traversable relationships, ACID transactions, varied/unknown-at-write-time queries. Costs: schema rigidity, join overhead, harder horizontal write scaling.
- Key-value/document fits: high-volume single-key lookups, one stable access path, heterogeneous schema. Cost: every secondary query path is yours to build.
- URL shortener: `short_code` is the primary key; both relational and key-value models are defensible — secondary queries ("all links by user X") decide.
- Short-code generation trades coordination vs collisions vs predictability: counter (coordinated, guessable), hash (idempotent, prefix collisions, privacy leak), random (uniqueness check on hot path), **pre-generated pool (preferred: checks amortized off the hot path)**.
- "Schema-less" moves schema enforcement from the database to your application — it never removes the need to model.
- Always name ID generation and secondary-query handling explicitly; they are the two questions interviewers use to probe an otherwise clean model.
