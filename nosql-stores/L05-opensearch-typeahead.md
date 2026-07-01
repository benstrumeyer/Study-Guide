# OpenSearch typeahead

> A search index isn't a database you forgot to normalize — it's an entirely different data structure built from the ground up to answer "which documents contain this word?" in milliseconds, ranked by how well they match.

## Intuition

Imagine a book index at the back of a textbook. Instead of reading every page to find "B-tree," you flip to the B section, find "B-tree: pp. 42, 117, 203," and go straight there. That's an **inverted index**: for every token (word), it stores the list of documents that contain it — along with position information so multi-word phrases still work.

Now imagine the index also sorts results by how *useful* each page is for your query. A page where "B-tree" appears in the title and ten times in the body ranks higher than a page that mentions it once in a footnote. That ranking is **relevance scoring**. OpenSearch does both — the index structure and the ranking — while a SQL `LIKE '%tree%'` has to scan every row sequentially with no ranking at all.

## What's actually happening

**Inverted index.** When you index a document, OpenSearch runs it through an **analyzer pipeline**: tokenize (split on whitespace/punctuation), lowercase, remove accents (ASCII folding), and optionally stem. "Designing Data-Intensive Applications" becomes tokens `["designing", "data", "intensive", "applications"]`. Each token gets an entry in the inverted index pointing to this document. At query time, your search term gets the *same* analysis applied, then OpenSearch looks up the token list — O(1) lookup, not a table scan.

**BM25 relevance scoring.** The default scorer is BM25 (Best Match 25), a probabilistic ranking function. Its two key ideas: *term frequency saturation* (ten occurrences of "data" is good, but not ten times as good as one) and *field-length normalization* (a word in a short title is more significant than the same word buried in a long body). In this PoC, title matches are boosted 3–5× over author matches, so "Introduction to Algorithms" beats a book whose author happens to be named "Algorithm Smith."

**Filtering vs. scoring.** A **filter** clause is binary: does the document match or not? Filters run on a keyword field (not analyzed), are cached by OpenSearch, and cost almost nothing. A **query** clause does the same matching but also computes a score. The key design choice: use filters for structured data (tags, dates, IDs), use query clauses for free-text relevance. Mixing them — `must` + `filter` in a `bool` query — gives you "relevant *and* in this category" efficiently.

**Edge-ngram analyzer.** Standard analysis tokenizes "applications" as one token. An `edge_ngram` filter additionally generates `["ap", "app", "appl", ...]`. This makes prefix matching fast without a full-text wildcard scan — each prefix keystroke hits the inverted index directly. The `title.prefix` subfield uses this analyzer; `title` uses standard analysis for search. Two representations of the same data serving two different query patterns.

**Aggregations.** The `/tags` endpoint runs a `terms` aggregation — OpenSearch counts documents per distinct tag value without returning any documents at all. It reads the doc-value column for `tags` (a sorted, columnar structure separate from the inverted index), counts by value, and returns the buckets. This is how faceted navigation ("15 results in 'distributed systems'") works at search scale.

## Walkthrough

A Fastify backend connects to OpenSearch and manages a `poc_books` index. A React client shows live typeahead with a mode toggle and tag-facet filtering.

**Index setup (server.ts).** On startup, `ensureIndex` checks whether `poc_books` exists. If not, it creates it with a custom analyzer (`typeahead_analyzer`: standard + lowercase + asciifolding) and an `edge_ngram` subfield on `title.prefix`. Then it bulk-indexes 15 programming books in one round trip (`refresh: 'true'` forces the segment to be visible immediately — safe for a small seed, expensive in production). The index mapping declares `tags` as `keyword` (not analyzed), making it filterable and aggregatable.

**`GET /search`** accepts `q`, `mode` (`relevance` | `filter`), and optional `tag`.
- In **relevance mode**, the query is a `bool` with three `should` clauses: a `multi_match` with `fuzziness: AUTO` (typo tolerance), a `match_phrase_prefix` on `title` (exact prefix, highest boost), and a `match_phrase_prefix` on `title.prefix`. If a `tag` is provided it goes in a `filter` clause — outside the scoring path, cached.
- In **filter mode**, the query uses `phrase_prefix` matching with no fuzziness and no field boosting. All matching documents get score 1.0. This lets you see the ranking difference directly.

**`GET /tags`** runs a zero-hit aggregation: `size: 0` tells OpenSearch not to return any documents, just the `terms` bucket aggregation over the `tags` field. The result is every distinct tag with its document count — exactly what you need for facet navigation.

**Demo.tsx — the UI has three interactive layers:**
1. **Search input** (debounced 180 ms) fires `GET /search` on every keystroke. Each result card shows title, author, tag pills, and — in relevance mode — the raw BM25 score and a bar showing it relative to the top hit. Click a tag pill to add a tag filter without losing your text query.
2. **Mode toggle** (relevance / filter) re-runs the current query in the other mode. Try typing "dist" in both modes: relevance floats "Distributed Systems" and "Designing Data-Intensive Applications" to the top based on score; filter mode returns phrase-prefix matches in index order with equal scores.
3. **Tag facets sidebar** (right panel) shows every tag with doc counts. Click a tag to apply it as a filter. The count updates based on what's in the index, not what's currently in your result set.

**Edge cases handled:**
- OpenSearch not running → `status.ok: false` on boot → the UI renders an amber warning with the exact `docker compose` command to run. No crash, no infinite spinner.
- Empty query with an active tag → query defaults to `*` so the filter still returns results.
- Score bar: `maxScore` is taken from the first hit (highest score by definition in a sorted result); all other bars are normalized to that. If all scores are equal (filter mode), bars are all 100%.

## Tools

- **OpenSearch** (`@opensearch-project/opensearch`) — the search engine; the JS client wraps the OpenSearch REST API. Use its `client.search()`, `client.indices.create()`, and `client.bulk()` methods. Check the [OpenSearch docs](https://opensearch.org/docs/) for mapping reference.
- **Fastify** — HTTP server; routes are registered with `registerRoutes(app)` following the platform contract. `app.addHook('onReady')` is the right place to connect to OpenSearch — the server is already listening, so a failed connection degrades gracefully without crashing boot.
- **Zod** — validates query parameters (`q`, `mode`, `tag`) at the route boundary; bad inputs return a 400 before hitting OpenSearch.
- **OpenSearch DevTools (Kibana/OpenSearch Dashboards `GET _cat/indices`)** — list indexes, check document counts, verify analyzer output. Run `GET poc_books/_analyze` with `{"analyzer":"typeahead_analyzer","text":"Data-Intensive"}` to see exactly what tokens are stored.
- **`GET poc_books/_search` via curl** — send raw Elasticsearch/OpenSearch query JSON directly to verify your `bool` query before wiring it to the route. Faster feedback than the UI during development.
- **Chrome DevTools → Network** — watch the debounced requests fire; inspect the JSON response to see `hits[].\_score` and `took` (OpenSearch's internal timing, not round-trip).
- **`explain: true` parameter** — add `"explain": true` to the OpenSearch search body to get a full breakdown of how BM25 computed each document's score (tf, idf, field norms). Invaluable for debugging unexpected ranking.
- **`GET poc_books/_mapping`** — inspect the live mapping to confirm your analyzer and `edge_ngram` subfield landed correctly. Any mapping mismatch (e.g., analyzed vs keyword) will silently produce wrong results.
