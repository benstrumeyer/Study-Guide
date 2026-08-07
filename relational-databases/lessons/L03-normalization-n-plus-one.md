# Normalization & the N+1 problem

> Normalization organizes data so each fact lives in exactly one place; the N+1 problem is what happens when you forget that relationships between those places need to be traversed efficiently.

## Intuition

Imagine a contact list in a shared spreadsheet. Every row is a phone call. For each call you wrote down the caller's name, email address, and department — on every single row. Now the caller changes departments. You have to hunt down and update 47 rows. Miss one and your data lies.

**Normalization** is moving the caller's details into a separate *Contacts* sheet with a single row per person, and putting just a contact ID on each call row. Now a department change is one edit.

The **N+1 problem** is what happens when you forget to use that relationship efficiently. You load all the contacts (1 trip to the Contacts sheet), then for each one you flip over to the Calls sheet to find their calls (1 more trip *per contact* = N more trips). With 3 contacts that's 4 trips. With 1 000 it's 1 001. A JOIN is flipping both sheets open at once and reading them together — always 1 trip.

## What's actually happening

### Normalization

**1NF (First Normal Form):** every column holds one atomic value — no comma-separated lists in a cell.

**2NF:** no partial dependency — every non-key column depends on the *whole* primary key, not just part of it. (Relevant when the key is composite.)

**3NF:** no transitive dependency — non-key columns depend on the key, not on each other. In `flat_posts`, `author_bio` depends on `author_email`, which itself depends on `id`. That transitive chain breaks 3NF.

The fix: pull `author_name`, `author_email`, and `author_bio` into an `authors` table. Posts keep only `author_id` as a foreign key. Now `author_bio` is stored once. A `UNIQUE` constraint on `authors.email` enforces that no two rows describe the same person.

**Deliberate denormalization** is the reverse: you *choose* to duplicate a fact for read performance, usually in analytical workloads where joins are expensive and data rarely changes. But you do it consciously, not by accident.

### Indexes

When Postgres looks up `posts WHERE author_id = 42`, without an index it reads every row in `posts` (a sequential scan). With a **B-tree index** on `author_id` it navigates the index tree in O(log n) steps. The foreign key doesn't create the index automatically — you add it. With the N+1 pattern you're paying that scan cost *N times*; with a JOIN you pay it once (or zero times if the planner finds a smarter path).

### The N+1 pattern

It appears in ORM code like:

```ts
const authors = await Author.findAll();       // 1 query
for (const a of authors) {
  const posts = await a.getPosts();           // 1 query per author!
}
```

ORMs generate this silently. The total query count scales with the number of parent rows, so in development (with 5 rows) it's invisible; in production (with 50 000 rows) it causes timeouts.

### The fix: a JOIN

```sql
SELECT a.id, a.name, p.id, p.title
FROM authors a
JOIN posts p ON p.author_id = a.id
ORDER BY a.id, p.id;
```

One round-trip. Postgres fetches both tables and matches rows as it goes. The application then groups the flat result by `author_id` — a trivial in-memory pass.

## Walkthrough

The PoC runs against real Postgres (`server.ts`) and has four routes under `/api/pocs/relational-databases.L03`:

**`GET /seed`** — idempotent setup. Creates two schemas side by side:
- `flat_posts` — one table with all author and post columns mixed together (duplicates and all).
- `authors` + `posts` — the normalized pair, with a `REFERENCES` foreign key enforcing referential integrity.

Seed inserts 3 authors and 8 posts, then re-derives the normalized data from the flat table so they're always in sync.

**`GET /flat`** — queries `flat_posts` and returns all rows plus `queryCount: 1`. The *Flat* tab renders the raw rows; the duplicated `email` and `bio` columns are highlighted in rose to make the redundancy visible.

**`GET /n-plus-one`** — runs exactly the ORM anti-pattern:
1. `SELECT * FROM authors` (1 query)
2. A JavaScript `for` loop that fires `SELECT … WHERE author_id = $1` for each author (N queries)
It returns the grouped result and a `queryCount` of `1 + N`. With 3 authors that's 4.

**`GET /join`** — one SQL `JOIN` query returns every author and post row. The server groups them into the same shape as the N+1 response. `queryCount` is always `1`.

The UI has three tabs. Each tab shows a fetch button and, after fetching, the result plus a **query badge** (green for 1, red for many). When both the N+1 and JOIN tabs have been fetched, a side-by-side comparison card appears showing the raw numbers — the point where the concept clicks.

All routes degrade gracefully: if Postgres isn't running they return `503` with a `hint` telling you to run `npm run up:sql`. The UI surfaces this in an amber warning banner.

## Tools

- **PostgreSQL** — the actual engine; normalization, foreign keys, and indexes are database-level constructs, not application-level.
- **`pg` (node-postgres)** — raw SQL driver; used here specifically so the generated SQL is visible and unambiguous, unlike an ORM that hides it.
- **`REFERENCES` / `FOREIGN KEY`** — declares the relationship between `posts.author_id` and `authors.id`; Postgres enforces it, making orphaned posts impossible.
- **`UNIQUE` constraint** — on `authors.email`; prevents two author rows describing the same person, the database-level enforcement of 3NF.
- **`EXPLAIN`** / **`EXPLAIN ANALYZE`** — shows the query plan; use it to see whether Postgres chose a sequential scan or an index scan, and what the actual vs estimated row counts are. Run on the N+1 inner query to see the scan cost per iteration.
- **`psql`** — connect directly (`psql postgres://poc:poc@localhost:5432/poc`) and run `\d authors`, `\d posts`, `\d flat_posts` to inspect the schema. Run `EXPLAIN SELECT ...` by hand to see plans.
- **`pg_stat_statements`** — a Postgres extension that tracks how many times each query has been executed; the fastest way to catch N+1 in a running app (look for a query with a very high `calls` count and low `mean_exec_time`).
- **ORM query logging** — in Prisma (`log: ['query']`), Sequelize (`logging: console.log`), or Drizzle (built-in), enable SQL logging in development to see every generated query. The N+1 is usually obvious the moment you read the log.
- **Docker (`npm run up:sql`)** — spins up the Postgres instance the routes connect to; everything 503s until it's running.
