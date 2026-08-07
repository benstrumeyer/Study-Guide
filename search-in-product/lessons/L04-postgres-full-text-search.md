# Postgres Full-Text Search
> `tsvector @@ tsquery` over a GIN index turns your existing database into a real search engine — no new infrastructure, weighted fields, and ranked results.

**Tier:** 4/10 - Postgres Full-Text Search | **Lesson handle:** `postgres-full-text-search`

## Intuition

Picture the index at the back of a textbook. It doesn't store "page 214 contains the sentence 'the mitochondria is the powerhouse of the cell'" — it stores `mitochondria -> pages 12, 89, 214` and `powerhouse -> pages 45, 214`. When you look up a word, you jump straight to the pages, no scanning required. That inverted structure — term to list of locations — is the entire trick behind every search system in this guide, from `pg_trgm` up through Elasticsearch.

Postgres full-text search (FTS) builds exactly that index, natively, inside the database you already run. A column gets converted into a `tsvector` — a sorted list of normalized word stems, each tagged with its position — and a GIN index turns "find rows containing this word" from a table scan into an index lookup. Your query becomes a `tsquery`, and the `@@` operator asks "does this document's tsvector match this query?"

The previous lesson covered *how* text gets normalized (tokenize, lowercase, stem, drop stop-words). This lesson is about *where that normalized text lives* and *how it gets searched fast*: a real inverted index, sitting in Postgres, with zero new services to deploy. For the large majority of products — a blog search box, a support-ticket search, an internal admin panel, most SaaS "search my stuff" features — this is not a stepping stone to something better. It's the destination. It'll serve you for years.

## What's actually happening

### The two halves: `tsvector` and `tsquery`

A `tsvector` is the indexed, analyzed form of a document. Feed it text, and Postgres runs the analysis pipeline from the last lesson — tokenize, lowercase, remove stop-words, stem — and produces a sorted set of lexemes with position information:

```sql
SELECT to_tsvector('english', 'The quick foxes are jumping over lazy dogs');
-- 'dog':9 'fox':3 'jump':5 'lazi':8 'quick':2
```

Notice: "the," "are," "over" are gone (stop-words). "foxes" became "fox," "jumping" became "jump," "lazy" became "lazi" (stemmed, not always a real word — that's expected, stems are index keys, not display text). Each lexeme keeps its word position (`fox` was the 3rd token), which lets Postgres later care about proximity and phrase matching.

A `tsquery` is the same normalization applied to the search input, structured as a small boolean expression:

```sql
SELECT to_tsquery('english', 'fox & dog');
-- 'fox' & 'dog'
SELECT websearch_to_tsquery('english', 'fox dog -lazy');
-- 'fox' & 'dog' & !'lazi'
```

`websearch_to_tsquery` is the one you want for a user-facing search box — it accepts plain text, quoted phrases, and a leading `-` for exclusion, the way people already type into Google. `plainto_tsquery` ANDs every term together with no operators. `to_tsquery` expects you to build the boolean expression yourself (useful for programmatic queries, error-prone for raw user input — a stray `&` with nothing after it throws a syntax error).

Matching is the `@@` operator:

```sql
SELECT * FROM articles
WHERE to_tsvector('english', body) @@ websearch_to_tsquery('english', 'fox dog');
```

This works today, on any table, with zero schema changes. It also does a full sequential scan every time, running `to_tsvector` on every row on every query — fine for a thousand rows, a disaster for a million. That's what the index fixes.

### Why you materialize the tsvector, and why GIN

You don't want to recompute `to_tsvector(body)` at query time for every row — that's real CPU work happening on the hot path. So you store it: add a `tsvector` column, populate it, index it.

```sql
ALTER TABLE articles ADD COLUMN search_vector tsvector;
UPDATE articles SET search_vector = to_tsvector('english', title || ' ' || body);
CREATE INDEX articles_search_idx ON articles USING GIN (search_vector);
```

GIN (Generalized Inverted Index) is the index type built for this: it maps each lexeme to the list of rows containing it, exactly like the textbook index. Postgres also offers GiST for tsvector, which is smaller and faster to build but slower to query and prone to false positives it has to double-check — GIN is the right default for search; reach for GiST only if you have a specific write-heavy, index-size-constrained reason to.

Now the query is an index lookup, not a scan:

```sql
SELECT * FROM articles
WHERE search_vector @@ websearch_to_tsquery('english', 'fox dog');
```

Keeping `search_vector` in sync with `title`/`body` is your job. Three options, in order of how much they cost you operationally:

1. **Trigger** — a `BEFORE INSERT OR UPDATE` trigger calling `tsvector_update_trigger()` (or a custom function) keeps the column current automatically. Simple, but it's write-path work on every insert/update, and it's easy to forget it exists six months later when someone adds a new searchable column.
2. **Generated column** (Postgres 12+) — declare `search_vector` as `GENERATED ALWAYS AS (to_tsvector('english', title || ' ' || body)) STORED`. Postgres maintains it for you, and it's self-documenting in the schema — nobody can forget it exists because it's right there in `\d articles`. This is the default choice for new tables.
3. **Application-side** — set `search_vector` explicitly in your app's write path alongside `title`/`body`. More control (e.g., you want different weights per field, computed conditionally), more places it can drift out of sync if someone bypasses that code path (a bulk `UPDATE` from a migration script, an admin console, a data-fix one-liner).

> **Common misconception:** "I added a GIN index on my `text` column, so full-text search is fast now." A GIN index on a plain `text` or `varchar` column speeds up `LIKE`/`ILIKE` only if paired with `pg_trgm` (trigram indexing) — it does nothing for `@@`/`tsvector` matching, which needs a GIN index *on a tsvector column or expression*. These are two different indexing strategies solving two different problems, and mixing them up is one of the most common Postgres search bugs: the query "works" (returns correct results) but silently falls back to a sequential scan because the index Postgres actually needs isn't there.

### Weighting: A, B, C, D

Real search has fields that matter differently — a match in the title should usually outrank a match buried in paragraph four. Postgres gives you four weight labels, `A` through `D` (A highest, D lowest, and D is also the default if you don't assign one), via `setweight()`:

```sql
UPDATE articles SET search_vector =
  setweight(to_tsvector('english', title), 'A') ||
  setweight(to_tsvector('english', COALESCE(summary, '')), 'B') ||
  setweight(to_tsvector('english', body), 'C');
```

The `||` operator concatenates tsvectors, adjusting lexeme positions so they don't collide. The weights are stored as tiny tags on each lexeme — `'fox':3A` — cheap to store, and read back at rank time.

Weights don't affect *whether* a row matches — a term with weight D still matches `@@` just as well as one with weight A. They only affect *ranking order*, via `ts_rank`.

### Ranking: `ts_rank` and `ts_rank_cd`

`ts_rank` scores each matching row by how well it matches the query — driven mostly by which weight class the matching lexemes fall in and how many of them there are (with the actual formula folding in a term-frequency style component; the underlying reasoning about why frequent, well-positioned terms should score higher is exactly the intuition covered qualitatively in the BM25 lesson). `ts_rank_cd` additionally rewards matched terms appearing close together (cover density) — better when phrase-like proximity matters to your users, at some extra CPU cost.

```sql
SELECT title, ts_rank(search_vector, query) AS rank
FROM articles, websearch_to_tsquery('english', 'fox dog') query
WHERE search_vector @@ query
ORDER BY rank DESC
LIMIT 20;
```

This is real relevance ranking — not "newest first," not "alphabetical" — computed inside the database, with an index doing the filtering and a function doing the scoring, in one SQL query. That's the headline feature of this rung: search quality that used to require a separate service, for the cost of a column and an index.

### The end-to-end shape

```mermaid
flowchart TD
    A["Row written: title, body"] --> B["to_tsvector('english', ...)\ntokenize -> normalize -> stem"]
    B --> C["setweight() per field, concatenated"]
    C --> D["search_vector column\n(trigger / generated / app-side)"]
    D --> E["GIN index"]
    F["User types query"] --> G["websearch_to_tsquery('english', ...)"]
    E --> H["search_vector @@ tsquery\n(GIN-indexed lookup)"]
    G --> H
    H --> I["ts_rank(search_vector, tsquery)\nORDER BY rank DESC"]
    I --> J["Ranked results"]
```
**One pipeline runs at write time (build the indexed vector), one runs at read time (build the query and rank against it) — they must use the same text-search configuration or nothing matches.**

## The workflow (copy this)

This is the concrete path from a plain table to indexed, weighted, ranked search.

1. **Add the column.** Prefer a generated column so it can't drift out of sync:
   ```sql
   ALTER TABLE articles ADD COLUMN search_vector tsvector
     GENERATED ALWAYS AS (
       setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
       setweight(to_tsvector('english', coalesce(body, '')), 'C')
     ) STORED;
   ```
2. **Index it.**
   ```sql
   CREATE INDEX CONCURRENTLY articles_search_idx ON articles USING GIN (search_vector);
   ```
   Use `CONCURRENTLY` on a live table with real traffic — it takes longer but doesn't hold a lock that blocks writes.
3. **Query it, ranked, with pagination:**
   ```sql
   SELECT id, title, ts_rank(search_vector, query) AS rank
   FROM articles, websearch_to_tsquery('english', $1) query
   WHERE search_vector @@ query
   ORDER BY rank DESC, id DESC
   LIMIT 20 OFFSET $2;
   ```
   (The Search UX lesson covers why `OFFSET` pagination breaks down at scale and what to use instead — noted here only so you don't wire it in as if it's the final answer.)
4. **Highlight matches for the UI** with `ts_headline`, which returns a snippet with matched terms wrapped in markers:
   ```sql
   SELECT ts_headline('english', body, websearch_to_tsquery('english', $1),
                       'StartSel=<mark>, StopSel=</mark>, MaxWords=30, MinWords=15')
   FROM articles WHERE id = $3;
   ```
   Run this only on the page of results you're displaying, never over the whole table — it's real text processing, not an index lookup.
5. **Sanity-check with `EXPLAIN ANALYZE`** that the GIN index is actually being used (`Bitmap Index Scan` on `articles_search_idx`), not a sequential scan.
6. **Decide your text search configuration deliberately.** `'english'` bakes in English stemming and stop-words — wrong choice for multilingual content (see the Tokenization lesson). If your product serves multiple languages, you likely need a per-row configuration or a per-language column, not one global `'english'` call.

## Produce the artifact

Take one real, already-existing table in a project you control (or a scratch table if you don't have one handy) and produce:

1. A migration that adds a **generated** `search_vector` column with at least two weighted fields (e.g., title at `A`, body at `C`) and a `CREATE INDEX CONCURRENTLY ... USING GIN`.
2. A single parameterized query that: takes user input, builds a `tsquery` with `websearch_to_tsquery`, filters with `@@`, ranks with `ts_rank`, and paginates with `LIMIT`/`OFFSET`.
3. The `EXPLAIN ANALYZE` output for that query, with the `Bitmap Index Scan` line highlighted or annotated, proving the GIN index is doing the work.
4. One `ts_headline` call producing a highlighted snippet for a single result row.

If you don't have a live database handy, do this against a throwaway local Postgres (or even `psql` against a scratch DB) with a small seeded table — the point is producing real, runnable SQL and a real `EXPLAIN` plan, not prose describing what you'd do.

## Pitfalls

- **Indexing the raw text column instead of a tsvector column.** `CREATE INDEX ON articles USING GIN (body)` either errors (no default GIN opclass for `text`) or, if you've installed `pg_trgm` and used `gin_trgm_ops`, silently builds a trigram index — which does not power `@@` matching at all. The index you need is on a `tsvector`, full stop.
- **Forgetting the index and calling `to_tsvector()` inline in the WHERE clause on every query.** This *works* — `@@` still returns correct results — but Postgres recomputes the tsvector for every row on every query, which is an unindexed sequential scan wearing a search-shaped costume. Confirm with `EXPLAIN ANALYZE`; don't assume.
- **Config mismatch between index time and query time.** If the generated column uses `to_tsvector('english', ...)` but a query elsewhere calls `to_tsquery('simple', ...)`, lexemes won't line up (stemmed `'jump'` vs. unstemmed `'jumping'`) and matches silently disappear. Keep the configuration name in one place, or pass it as a parameter everywhere.
- **Concatenating fields with `||` before calling `to_tsvector` instead of after.** `to_tsvector(title || ' ' || body)` loses weight granularity — you can't `setweight()` title differently from body once they're already merged into one string. Convert each field to its own tsvector, weight it, *then* concatenate the tsvectors with `||`.
- **NULL fields breaking the whole vector.** `to_tsvector(title || ' ' || body)` returns `NULL` if either `title` or `body` is `NULL`, silently dropping the row from all future search results. Wrap each field in `COALESCE(field, '')`.
- **Reaching for `CREATE INDEX` without `CONCURRENTLY` on a live table.** A plain `CREATE INDEX` takes an exclusive lock that blocks writes for the duration of the build — on a large table that can be minutes of downtime. `CONCURRENTLY` avoids the lock (at the cost of not being usable inside a transaction block, and needing a cleanup pass if it fails partway).
- **Treating `ts_rank` as globally comparable across different queries.** Rank scores are meaningful for ordering results *within* one query's result set. Don't store them, compare them across searches, or treat "0.6" as an absolute quality bar — there's no such threshold, it's a relative ranking signal.
- **Assuming FTS gives you typo tolerance.** It does not. `to_tsquery('english', 'fxo')` matches nothing — stemming normalizes word *form*, it doesn't correct spelling. If your users mistype, you need `pg_trgm` similarity as a fallback/hybrid, or you need to escalate to an engine (Lesson 7) that does bounded edit-distance matching natively.
- **Escalating prematurely.** The single biggest real-world mistake at this rung is leaving it too early. A team hits one imperfect ranking on one query, assumes "Postgres FTS isn't good enough," and stands up Elasticsearch for a workload that GIN and `ts_rank` were handling fine. Tune weights, tune the query construction, check your `EXPLAIN` plan, before you conclude you've hit the ceiling — and read Lesson 7 for what an actual, named trigger to leave looks like.

## Terms used

- **tsvector** — Postgres's type for a normalized, searchable representation of text: a sorted set of lexemes with position and optional weight information.
- **tsquery** — Postgres's type for a parsed search query: lexemes combined with `&` (AND), `|` (OR), `!` (NOT), and `<->` (followed by, for phrases).
- **Lexeme** — a normalized word form stored in a tsvector (e.g., "jumping" → "jump"); the unit the inverted index is built on.
- **GIN (Generalized Inverted Index)** — the Postgres index type that maps each lexeme to the rows/positions containing it; the structure that makes `@@` fast.
- **GiST (Generalized Search Tree)** — an alternative index type for tsvector; smaller and faster to build, slower and lossier to query. Rarely the right default for search.
- **`@@`** — the match operator: `tsvector @@ tsquery` returns true if the document matches the query.
- **`setweight()`** — tags a tsvector's lexemes with a weight class (A/B/C/D) reflecting which field they came from, used later by `ts_rank`.
- **`ts_rank` / `ts_rank_cd`** — functions that score a tsvector's match quality against a tsquery; `_cd` (cover density) additionally rewards term proximity.
- **`ts_headline`** — generates a highlighted text snippet around matched terms, for display in a UI; expensive per-row, only run on the visible result page.
- **Text search configuration** (e.g., `'english'`, `'simple'`) — the named bundle of parser + stop-word list + stemmer that `to_tsvector`/`to_tsquery` apply; must match between index time and query time.
- **Generated column** — a Postgres column whose value is computed automatically from other columns (`GENERATED ALWAYS AS (...) STORED`), guaranteeing it can't drift out of sync.
- **Sequential scan** — Postgres reading every row in a table to evaluate a condition, the thing an index exists to avoid; visible in `EXPLAIN ANALYZE` output as `Seq Scan`.

## Going deeper

- Postgres official docs, [Chapter 12: Full Text Search](https://www.postgresql.org/docs/current/textsearch.html) — the primary source; covers configuration objects, dictionaries, and the ranking functions in full.
- `EXPLAIN ANALYZE` on your own queries is the single highest-leverage habit at this rung — it's the difference between "I added an index" and "I confirmed the index is used."
- If you're weighing whether you've actually outgrown this rung, read Lesson 7 first — it names the specific triggers (typo tolerance as a first-class feature, faceting at scale, load isolation, multi-node scale) rather than "ranking felt slightly off once."

## Check yourself

1. You add a GIN index directly on a `text` column (not a `tsvector` column) hoping to speed up full-text search. What actually happens, and why doesn't it help `@@` queries?
2. Why does concatenating `title` and `body` into one string *before* calling `to_tsvector` prevent you from weighting them differently later?
3. Two rows both match a `tsquery`. Row A's matching term has weight `A`, row B's has weight `D`. Does row B still show up in the `@@` results? What changes between them?
4. A user searches "resturant" (misspelled) and gets zero results even though "restaurant" appears in ten rows. Is this a bug in your `tsvector`/`tsquery` setup? What would actually fix it?
5. Your team wants to leave Postgres FTS for Elasticsearch because one query's ranking looked off. What should you check before agreeing to that migration?

<details><summary>Answers</summary>

1. A GIN index on a plain `text` column either fails to create (no default opclass) or, if `pg_trgm`'s `gin_trgm_ops` is used, builds a trigram index for `LIKE`/similarity matching — not a tsvector inverted index. `@@` needs an index on an actual `tsvector` (a column or an indexed expression); without one, `@@` queries fall back to a sequential scan that recomputes `to_tsvector()` per row.
2. `setweight()` operates on lexemes within a tsvector, tagging them with a weight class. Once title and body are merged into a single string and converted to one tsvector, there's no way to tag "these lexemes came from the title" separately — you'd have to convert each field to its own tsvector, `setweight()` each independently, then concatenate the tsvectors with `||`.
3. Yes — weight has no effect on whether `@@` matches, only on ranking. Both rows satisfy the match. What changes is `ts_rank`: row A (weight A term) scores higher than row B (weight D term), so row A sorts above row B when ordering `ORDER BY rank DESC`.
4. Not a bug — it's expected behavior. Stemming normalizes word *form* ("running" → "run"), not spelling; "resturant" and "restaurant" are entirely different lexemes to the tsvector/tsquery machinery. Fixing it requires typo tolerance, which Postgres FTS doesn't provide: add `pg_trgm` similarity as a fallback or hybrid signal, or escalate to a dedicated engine with native fuzzy/edit-distance matching.
5. Check, in order: is the GIN index actually being hit (`EXPLAIN ANALYZE`, not a seq scan)? Are index-time and query-time text search configurations consistent? Are fields weighted (A–D) to reflect their real importance? Is `ts_rank_cd` (proximity-aware) a better fit than `ts_rank`? Only after tuning these and still hitting a named, structural limit — not just "one result felt off" — does leaving for a dedicated engine make sense (see Lesson 7).

</details>

## TL;DR

- `tsvector` is the indexed, normalized form of your text; `tsquery` is the same normalization applied to search input; `@@` matches them.
- Store the `tsvector` in a column (prefer `GENERATED ALWAYS AS (...) STORED` so it can't drift) and index it with `CREATE INDEX ... USING GIN` — that's what makes `@@` an index lookup instead of a sequential scan.
- `setweight('A'..'D')` per field plus `||` to combine tsvectors gives you field-importance weighting; `ts_rank`/`ts_rank_cd` turns that into a sortable relevance score.
- `websearch_to_tsquery` is the right entry point for a plain-text search box — it accepts quotes and `-exclusion` the way users already type.
- `ts_headline` produces highlighted snippets — run it only on the displayed page of results, never over the full table.
- Always confirm with `EXPLAIN ANALYZE` that the GIN index is actually in use; a working `@@` query with no index still "works," just as an unindexed sequential scan.
- This rung has no typo tolerance — stemming fixes word *form*, not spelling; that gap is what eventually motivates `pg_trgm` fallbacks or an engine (Lesson 7).
- This is not a temporary stop. For most products, this is where search lives permanently — leave only for a named trigger, not a vague sense that ranking could be better.
