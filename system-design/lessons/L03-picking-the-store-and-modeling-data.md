# Lesson 3 — Picking the Store and Modeling the Data

> **The access pattern is the spec**: your database choice is correct if and only if your most frequent query maps to a single, direct lookup — everything else is a secondary concern.

**Tier:** Novice  ·  **Lesson handle:** The URL shortener's data model: the key/value or table design with fields and types, the dominant access pattern in one sentence, and a comparison of two short-code generation strategies naming what each trades.

---

## Intuition

Imagine you are the facilities manager of a large office building and your job is to design the filing system for every piece of paper in the building. You have two very different options sitting in front of you.

The first is a **library card catalog** — the tall wooden cabinet with hundreds of tiny drawers, each labeled by subject, author, title, keyword, and cross-reference. If someone walks up and says "find me everything we have on 19th-century maritime law," you can open several drawers, pull cross-referenced cards, follow chains of notes, and assemble a rich picture. You can answer questions you did not anticipate when you built the catalog. The cost: maintaining all those cross-references is painstaking work. Every time you add a new document you must decide which drawers it belongs in, check for duplicates, and update the index.

The second is a **coat check** — the simple numbered rack you find at a theater. When a patron arrives you hand them a ticket with a number. When they leave they hand back the ticket and you walk directly to hook number 847 and retrieve the coat in under three seconds. There is no catalog, no cross-reference, no search. There is only: "give me the ticket, I'll give you the coat." The coat check is extraordinarily fast and extraordinarily simple. The cost: you can only look things up by ticket number. "Find me all coats with a red lining" requires you to walk every hook.

Relational databases are the library card catalog. Key-value and document stores are the coat check.

The engineer's temptation is to always build the library card catalog, because it feels more capable and more "correct." But capability you don't exercise is complexity you pay for every day. If your system will overwhelmingly ask "given this short code, what URL does it point to?" then you are paying the library catalog's maintenance costs for a coat check question. The coat check wins.

The insight that unlocks the rest of this lesson: **choose your store by how you will retrieve data, not by what you know or what feels familiar.** Before you name a database technology, name your dominant access pattern. The store follows from the pattern.

---

## What's actually happening

### When relational fits

A relational database organizes data into tables — rows and columns with defined types — and enforces relationships between tables through foreign keys. The critical capability it offers is the **join**: at query time you can combine data from multiple tables based on a shared value. This means you can answer questions that were not fully anticipated when the schema was designed, as long as the underlying facts are present.

Relational databases shine in three situations.

First, when the data has genuine **relationships** that need to be traversed. Consider a user management system: a user has many orders, each order has many line items, each line item references a product, each product belongs to a category. If you need to ask "which users bought a product in the 'outdoor' category last month?" you are traversing three or four joins. A relational database does this naturally. A key-value store would require you to have pre-joined this data at write time, which only works if you knew the question in advance.

Second, when you need **transactions** — the guarantee that a set of writes either all succeed or all fail, leaving no partial state behind. A bank transfer is the textbook case: debit account A and credit account B must be atomic. If the server crashes between the debit and the credit, the database must roll back to the state before either write. Relational databases implement this with a protocol called ACID (Atomicity, Consistency, Isolation, Durability). Most key-value stores either do not support multi-key transactions at all or support only limited forms.

Third, when the **queries are varied and not fully known at write time**. An analytics dashboard, an admin panel, a reporting system — these tools need to slice data differently depending on what the user clicks. Relational databases let you add a secondary index on any column after the fact and immediately support a new filter. If you stored the same data in a key-value store keyed by user ID, "show me all users who signed up in the last 30 days" would require a full scan.

The tradeoff relational databases carry: schema rigidity (changing a column in a table with hundreds of millions of rows is painful), the performance overhead of join resolution at query time, and the difficulty of scaling writes horizontally across many machines without giving up some transactional guarantees. These costs are entirely worth paying when the access patterns justify them.

### When key-value and document fit

A key-value store is as simple as its name: every record has a key, and given the key you retrieve the value in roughly constant time. There is no schema enforcement, no join, no secondary query path unless you build one manually. The data structure inside the value is opaque to the database — it might be a raw string, a JSON blob, a binary payload, or a rich document.

A document store is a mild generalization: the value is a structured document (usually JSON or BSON), and the database understands its internal structure well enough to index on nested fields and support some query operators. But the primary design assumption is still "look up a document by its identifier."

These stores excel when three things are true simultaneously.

The first is **high volume lookup by a known key**. If your system will perform millions of reads per second and every read follows the exact same pattern — "give me record X by its identifier" — then the relational machinery of indexes, query planners, and join resolution is overhead you are paying for nothing. A key-value store can serve these lookups with very low latency because the retrieval path is a single hash or tree lookup with no planning step.

The second is a **single, stable access path**. A session store is a canonical example: you always look up a session by its session ID, never by the user's email, never by creation time, never by any other dimension. The access pattern is locked. There is no "and sometimes we want to query all sessions created before date X" — if that requirement existed, the session store would be the wrong place for it (or you would need a separate index materialized elsewhere).

The third is **flexible or heterogeneous schema**. If different records in the collection have meaningfully different shapes — user A has a shipping address and user B does not, item X has a color attribute and item Y has a voltage attribute — a document store handles this without any schema migration. Each document carries only the fields it needs. Relational tables handle nullable columns clumsily and handle adding new optional fields at scale painfully.

The tradeoff document and key-value stores carry: the burden of any query beyond the primary key falls on you. If you need to look up users by email, you either maintain a separate lookup structure (an inverted index from email to user ID), denormalize the data into a secondary collection, or accept a full scan. Neither option is free. Every secondary access pattern you discover late becomes a refactoring project.

### Naming the dominant access pattern and checking the model serves it

Before drawing a single table or key structure, write one sentence in the following form:

> "Given \_\_\_\_, retrieve \_\_\_\_."

This sentence is your dominant access pattern. For a URL shortener: "Given a short code, retrieve the long URL." For a social feed: "Given a user ID and a cursor, retrieve the 20 most recent posts." For a session store: "Given a session ID, retrieve the session payload."

Now ask: does the proposed data model answer this sentence in a **single, direct lookup** with no join, no secondary scan, no in-application assembly? If yes, the model serves the access pattern. If no, the model is fighting the access pattern and every request will pay a compound cost.

The dominant access pattern is not the only access pattern — it is the one that will happen most often, at the highest volume, on the critical path of user-facing requests. Other access patterns (analytics queries, admin lookups, background jobs) can tolerate more latency and can be served by secondary structures, offline pipelines, or direct database scans that run infrequently. Do not optimize the primary data model for the query that runs once a day.

### Modeling the URL shortener

The URL shortener is the canonical novice-level system design problem because the access pattern is so clean that it reveals the choice almost immediately.

The functional requirements from rung 2 might look like:

- A user submits a long URL and receives a short code (e.g. `abc123`).
- Anyone who visits `short.ly/abc123` is redirected to the original long URL.
- Optionally, the creator can see how many times their link was clicked.

The dominant access pattern is: **"Given a short code, retrieve the long URL."**

Now model the data around that sentence. Every record in your store needs:

| Field | Type | Notes |
|---|---|---|
| `short_code` | string | The key — 6-8 characters, globally unique |
| `long_url` | string | The value — the redirect destination |
| `owner_id` | string/UUID | Which user created this link |
| `created_at` | timestamp | When the link was created |
| `click_count` | integer | Incremented on each redirect |

If you map this to a **relational table**, it looks like:

```sql
CREATE TABLE short_links (
  short_code  VARCHAR(10)   PRIMARY KEY,
  long_url    TEXT          NOT NULL,
  owner_id    UUID          NOT NULL,
  created_at  TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
  click_count BIGINT        NOT NULL DEFAULT 0
);
```

The primary key is `short_code`. A lookup by short code hits the clustered index directly. This is one query, no joins.

If you map this to a **key-value store**, the key is literally the short code and the value is the rest of the record, probably serialized as JSON:

```
key:   "abc123"
value: {
  "long_url":    "https://example.com/very/long/path",
  "owner_id":    "user_9f3a",
  "created_at":  "2024-03-15T10:22:00Z",
  "click_count": 47
}
```

Both models answer the dominant access pattern in one direct lookup. The choice between them hinges on the secondary requirements. If you need "show me all links created by user X" as a first-class fast query, a relational table with an index on `owner_id` handles it cleanly. If that query is rare, a separate lookup table or a background scan is acceptable, and the key-value model stays simpler under high read load.

For a URL shortener at typical interview scale, **either model is defensible**. The point of this exercise is not to pick the right answer — it is to articulate the reasoning. State the dominant access pattern, show the model serves it directly, then name what secondary queries you are trading away.

### The short-code generation sub-problem

You have a data model. Now you need to produce the `short_code` field. This sounds trivial and turns into a surprisingly rich sub-problem.

There are three common strategies, each with a different tradeoff.

**Strategy 1: A global counter.**
Maintain a single auto-incrementing integer counter. Each new link gets the next integer, converted to a short alphanumeric string (base-62 encoding turns large integers into short strings). The codes are guaranteed unique because a central authority — the counter — issues each one exactly once.

The tradeoff: the counter is a **coordination bottleneck**. Every write must contact the counter service and increment it atomically. Under high concurrency this becomes a point of contention. If the counter service is a single database row protected by a lock, you are serializing all writes through that lock. This is manageable at moderate scale but becomes painful when write throughput climbs into the thousands per second. You can mitigate it by pre-allocating ranges (batch N integers at a time into application memory), but now you have more complexity and potentially wasted codes if a server restarts.

**Strategy 2: Hash the long URL.**
Take the long URL, run it through a hash function (MD5, SHA-1, SHA-256), take the first 6-8 characters of the output. No coordination needed — two servers independently computing the same hash for the same URL produce the same short code.

The tradeoffs are two-fold. First, **collisions**: different long URLs can produce the same hash prefix. The probability is low but not zero, and you must handle it — typically by checking whether the code already exists and appending a suffix or retrying with a longer prefix if it does. Second, **idempotency as a potential feature**: the same long URL always produces the same short code, which might be desirable (deduplicating identical links) or might be a privacy problem (a user wants a private link and you reveal that the same URL was previously shortened by someone else).

**Strategy 3: Randomly generated code.**
Generate a random 6-8 character string from the alphanumeric alphabet. No coordination, no hash collisions in the mathematical sense.

The tradeoff: you must check whether the code already exists before inserting it (a uniqueness check against the store). If the code space is large relative to the number of records, collisions are rare and the check is almost always fast. But the check is still a read-before-write on the hot path, and under very high concurrency you can have two workers independently generate the same random code and both pass the uniqueness check before either completes the write, requiring a retry loop.

For most interview discussions, the preferred approach is: **pre-generate random codes in batches, store them in a pool, and hand them out one at a time**. This amortizes the uniqueness check across the pool rather than per-request, eliminates the coordination bottleneck of a live counter, and is straightforward to implement. When the pool runs low, a background worker refills it.

The short-code generation sub-problem is a preview of a theme that recurs throughout system design: generating globally unique identifiers at scale always involves a tradeoff between coordination (slow but guaranteed), collision probability (fast but requires retry logic), and predictability (sequential vs random vs content-derived).

---

## The workflow (copy this)

Use this six-step sequence every time you are asked to design a new service and need to make a storage decision.

1. **State the dominant access pattern in one sentence.** Write "Given \_\_\_\_, retrieve \_\_\_\_." If you cannot write this sentence without hedging or listing three alternatives, you have not yet understood the requirements well enough. Go back to the requirements phase.

2. **List the data the operations touch.** Write down every field that the dominant read needs, every field the dominant write produces, and every field that secondary operations might need. Group them by the record they describe.

3. **Match the store type to the access pattern.** Ask: is the dominant access pattern a lookup by a known key? If yes, key-value or document is a candidate. Does the system need multi-record transactions, joins across entities, or varied query dimensions? If yes, relational is a candidate. Write one sentence justifying the choice from the access pattern, not from familiarity.

4. **Sketch keys, tables, and fields with types.** If relational: one `CREATE TABLE` block per entity with column names and types. If key-value: a key structure and a sample value showing the field names and types. Keep it simple — this is a data model sketch, not production DDL.

5. **Verify the hot query maps to one direct lookup.** Read your data model and ask: does the dominant access pattern from step 1 resolve to a single primary key lookup? If it requires a join, a secondary index scan, or multiple round trips, revise the model until it resolves in one lookup. If it genuinely cannot, call that out and name the tradeoff.

6. **Decide ID generation.** For every entity that needs a generated identifier (short codes, user IDs, post IDs), name the strategy: counter, hash, random, or pre-generated pool. State what each trades — coordination overhead, collision handling, predictability.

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
The tell: your justification for the database choice uses phrases like "I'm most comfortable with MySQL" or "we always use Postgres at work." The store selection is entirely about familiarity rather than the access pattern.
Fix: write the access pattern sentence first, before naming any technology. Then ask which store type serves that sentence in one direct lookup. If the store you know does not match, say so and explain what you would need to learn or what the team's existing expertise buys you as a practical tradeoff.

**Pitfall 2: Modeling for the imagined query, not the frequent one**
The tell: the primary key of your design is optimized for a query that appears in the "nice to have" column of the requirements — for example, keying on `created_at` because you imagine running time-based reports — while the actual dominant query (lookup by short code) now requires a secondary index scan on every user-facing request.
Fix: return to step 1 of the workflow. The dominant access pattern drives the primary key. Every other query is secondary and can pay the cost of a secondary index or a separate structure.

**Pitfall 3: Over-normalizing a key-value workload**
The tell: you have decomposed a simple record into three related tables ("URLs table, Users table, URL_User junction table") for a system where every read is a single-entity lookup and there is no meaningful many-to-many relationship to traverse.
Fix: normalize for relationships that genuinely need to be traversed at query time. If the dominant read touches only one entity and the related entity's data can be embedded in the document without causing update anomalies, embed it. Normalization is a tool against redundancy and inconsistency — it is not a correctness requirement for every system.

**Pitfall 4: Ignoring ID generation until it bites**
The tell: the data model sketch shows a `short_code` field but the candidate says "we'll figure out ID generation later" or treats it as an implementation detail outside the scope of system design. The interviewer then asks how two servers simultaneously handle a request and the candidate has no answer.
Fix: address ID generation at the time you finalize the data model. It takes thirty seconds to say "we'll use a pre-generated random pool, checked for uniqueness at fill time, so the hot path has no coordination." That sentence closes a concurrency question before it is asked.

**Pitfall 5: Assuming NoSQL means no modeling**
The tell: the candidate chooses a document store and then says "we don't need to worry about the schema because it's schema-less." The data model sketch is empty or hand-wavy. The discussion of secondary queries is deferred with "we can just query the collection."
Fix: schema-less means the database does not enforce the schema, not that you do not need one. Your application enforces the schema implicitly every time it reads a record. A key-value or document store requires at least as much thought about the shape of the data as a relational store — the difference is that your application code becomes the schema enforcer. Sketch the field names and types anyway. "Schema-less" is a property of the enforcement mechanism, not a license to skip modeling.

**Pitfall 6: Treating the dominant access pattern as the only access pattern**
The tell: the candidate builds a data model perfectly optimized for the hot read but has no answer when asked "how does a user see all the links they created?" The secondary access path was simply not considered.
Fix: after optimizing for the dominant access pattern, list every other query the system must support and briefly say how each is served — secondary index, separate lookup table, eventual background aggregation, or accepted full scan on a small dataset. Name the tradeoff explicitly rather than leaving it as a gap.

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

## Going deeper

**Read:**
- Any introductory chapter on the relational model will deepen your intuition for normalization and joins — focus on understanding why foreign keys and third normal form exist, not just the syntax.
- For key-value and document stores, look for writing on "single-table design" patterns — this counterintuitive idea (putting multiple entity types in one table, keyed deliberately) illustrates how access-pattern-first thinking changes data modeling entirely.
- The original DynamoDB paper (freely available as an academic paper) is an excellent account of why a major system chose a specific storage model from operational constraints — worth reading once you are comfortable with the basics.

**Practice:**
- Take the social feed system (posts, follows, timelines) and write the dominant access pattern sentence for each of the three main reads: load a user's feed, look up a single post, look up a user's profile. For each, sketch a table or key structure and verify that the hot query resolves in one lookup. Note where the models conflict — a post that must be retrieved by ID (key-value friendly) but also queried by author (needs a secondary path).
- Try modeling a ride-hailing system's trip record. A trip has a driver, a rider, a start location, an end location, a status, and a fare. Write two different schemas — one relational, one document — and list one access pattern each model handles better than the other.

**Bridge to Rung 4:**
You now have a data model and a primary key. Your dominant access pattern resolves to a single lookup on that primary key. In rung 4 you will discover that "single lookup" is not automatically fast — a primary key lookup on a large table still requires the database to find the row, and without the right physical structure that search degrades. Rung 4 is about **indexes**: the B-tree structures that turn a linear scan of millions of rows into a logarithmic search of a few hundred, and the write overhead and storage cost you pay to maintain them. The model you just built is the foundation; the index is what makes the hot query fast at scale.
