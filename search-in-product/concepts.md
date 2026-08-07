---
title: "Search in Product: Concepts Ladder"
tags: [search, search-in-product, full-text-search, information-retrieval, study-guide, concepts]
---

# Search in Product: Concepts Ladder

Every product eventually grows a search box, and almost every team builds it wrong in one of two directions: they over-engineer (standing up Elasticsearch for a table of 5,000 rows a `WHERE` clause would serve) or under-engineer (nursing a `LIKE '%term%'` query years past the point where users are silently failing to find things). The through-line of this guide is an **escalation ladder** — `LIKE`/`ILIKE` → Postgres full-text search → a dedicated engine → semantic and hybrid — where each rung fixes a specific pain the previous one caused, and the master skill is knowing exactly which rung a given product needs and when it has genuinely outgrown the current one.

This ladder is about **search whose results a human reads and clicks** — product catalogs, document search, dashboards, admin panels. That is deliberately *not* RAG. RAG reuses much of the same retrieval machinery (tokenizing, BM25, embeddings, hybrid fusion) but pipes passages into an LLM to synthesize an answer; here the ranked list itself is the product. Rung 10 draws that boundary sharply. Everything before it is the retrieval and UX craft the two disciplines share.

---

## Rung 1 — [Beginner] What Search Is and What "Good" Means

**Cluster: Exact lookup vs. relevance-ranked retrieval; recall vs. precision; search as a product surface**

An exact lookup answers a closed question — "give me the row where `id = 42`" — and there is exactly one correct answer. **Search** answers an open one — "show me things relevant to *wireless headphones*" — and there is no single right answer, only a *ranked list* that is better or worse depending on whether the good results land near the top. This reframing is the whole game: search quality is a ranking problem, not a matching problem. Users feel two distinct failures. **Recall** failures are *missing* results — the thing they wanted exists but never showed up. **Precision/ranking** failures are *noisy or misordered* results — what they wanted was on page 3 under junk. These trade off against each other: loosen matching to catch more (recall up) and you admit more noise (precision down). Finally, search is a **product surface**, not just a query: the input box, the ranked results, the highlighting that shows *why* something matched, and the empty state when nothing does are all part of "search," and each is a place the experience succeeds or fails.

**Handle:** Search returns a *ranked list*, not *the answer*. Take any product you use, run three searches, and for each write down one recall failure (something missing) and one ranking failure (something good buried below something worse). You now see search the way its builders must.

---

## Rung 2 — [Beginner] LIKE, ILIKE, and the Trigram Stopgap

**Cluster: Substring matching, its four structural limits, and pg_trgm as a patch**

The universal first version of search is `WHERE title LIKE '%term%'` (or `ILIKE` for the case-insensitive form). It works on day one and hides four structural problems that guarantee it will fail as a product search. **No ranking:** every match is equally "good", so results come back in whatever order the database happens to return them — there is no notion of *most relevant*. **No index usage:** a leading-wildcard pattern like `'%term%'` cannot use a normal B-tree index, so Postgres falls back to a **sequential scan** that reads every row — fine at 5,000 rows, a latency cliff at 5 million. **No linguistic matching:** searching "run" will not find "running", "ran", or "runs" because it is pure character substring matching with no concept of words. **No typo tolerance:** "hedphones" finds nothing. The common stopgap is the **`pg_trgm`** extension, which breaks text into overlapping three-character **trigrams** ("cat" → `cat`, and with padding ` c`, ` ca`, `at `), lets a GIN/GiST index accelerate `LIKE '%...%'`, and adds a `similarity()` function for fuzzy matching. It is a real improvement and a legitimate tool for autocomplete or fuzzy name lookup — but it still has no ranking model and no linguistic understanding. It is a patch on the ceiling, not a way through it.

**Handle:** `LIKE '%x%'` is a character-substring hack with no ranking, no index, no word-sense, and no typo tolerance. Write one and watch it work; then add `pg_trgm` and watch it get fuzzy and fast — and notice it *still* can't tell you which result is best. That gap is why the ladder continues.

---

## Rung 3 — [Novice] Tokenization and Analyzers

**Cluster: The analysis pipeline that decides what can ever match — tokenize, normalize, stop-words, stem**

Before any real search engine stores or queries text, it runs that text through an **analysis pipeline**, and this pipeline — far more than the ranking algorithm — decides what is capable of matching at all. The stages: **tokenization** splits a string into terms (usually on whitespace and punctuation), so "Wireless Headphones, 2024!" becomes `wireless`, `headphones`, `2024`. **Normalization** folds case ("Headphones" → "headphones") and often strips accents ("café" → "cafe"), so surface variation doesn't block matches. **Stop-word removal** drops ultra-common words ("the", "a", "of", "and") that appear everywhere and carry no discriminating signal. **Stemming** or **lemmatization** reduces words to a common root — "running", "runs", "ran" → "run" — so a query and a document meet on that root even when their surface forms differ (stemming is a crude rule-based chop, lemmatization is dictionary-aware and cleaner). The non-negotiable rule: **the same analyzer must run at index time and at query time**, or the transformed query terms won't match the transformed document terms and *nothing* comes back. Analyzers are also **language-specific** — an English stemmer produces nonsense on German or Arabic — and they have famous edge cases: stop-word lists can swallow the "US" in "US visa", and symbol-heavy tokens like "C++" or "C#" get mangled unless the analyzer is configured to protect them.

**Handle:** Search matches *analyzed terms*, not raw text — and the analyzer runs on both sides. Take one sentence and hand-run it through tokenize → lowercase → drop stop-words → stem. The lexemes you're left with are the *only* things that can ever match. Whatever the analyzer throws away is invisible to search forever.

---

## Rung 4 — [Novice] Postgres Full-Text Search

**Cluster: tsvector, tsquery, the inverted index, GIN, ts_rank and field weights**

Postgres ships a genuine full-text search engine, so the first real rung up from `LIKE` needs *no new infrastructure*. `to_tsvector('english', body)` runs the analysis pipeline from Rung 3 and produces a **`tsvector`** — a sorted list of normalized **lexemes** with their positions. On the query side, `to_tsquery`, `plainto_tsquery`, and `websearch_to_tsquery` (which accepts Google-style `"quoted phrases"` and `-exclusions`) parse user input into a **`tsquery`**. The **`@@`** operator tests whether a `tsvector` matches a `tsquery`. The reason this is fast is the **inverted index**: instead of scanning every document for a term, the engine keeps a map from each term to the list of documents that contain it — so a query is a lookup, not a scan. In Postgres that structure is provided by a **GIN index** on the `tsvector` column (typically a stored/generated column so it's precomputed, not recomputed per query). You rank results with **`ts_rank`** (or `ts_rank_cd`, which accounts for term proximity), and you assign **weights** — the labels **A/B/C/D** applied via `setweight` — so a match in the title (weight A) outranks the same match in the body (weight D). The honest headline: **Postgres FTS is enough for the large majority of products for years.** If your corpus is in the low millions of rows, you don't need faceting-at-scale, and your relevance needs are modest, reaching past Postgres is premature optimization that buys you an extra system to operate.

**Handle:** `tsvector @@ tsquery`, GIN-indexed, weighted A–D, ranked by `ts_rank` — that's a real search engine inside the database you already run. Build it on a real table, weight title above body, and rank the results. If it serves your users, *stop climbing* — the next rungs cost you a whole new system.

---

## Rung 5 — [Intermediate] Relevance Ranking: BM25 Qualitatively

**Cluster: TF-IDF, then BM25 — term-frequency saturation and document-length normalization**

Ranking is what turns matching into search, and nearly every modern engine ranks with **BM25** or a close relative — worth understanding qualitatively even if you never implement it. Start with **TF-IDF**, the intuition BM25 refines. **Term frequency (TF):** a document that uses the query term more is probably more about it. **Inverse document frequency (IDF):** a term that appears in *few* documents is more discriminating than one that appears everywhere — matching "photosynthesis" tells you far more than matching "the", so rare terms are weighted up and common ones down. Multiply them and common words stop dominating. **BM25** is the battle-tested improvement, and it fixes two places raw TF-IDF is naive. **Term-frequency saturation:** the 2nd occurrence of a word says a lot more than the 1st, but the 20th says almost nothing new — BM25 applies diminishing returns instead of counting linearly, so keyword-stuffed documents can't game their way to the top. **Document-length normalization:** a term appearing in a 20-word title is a much stronger signal than the same term buried in a 5,000-word article, so BM25 discounts long documents. This is why a dedicated engine "just ranks better" than Postgres out of the box — Postgres `ts_rank` is a simpler model without BM25's saturation and length handling (though the `pg_search`/BM25 extension ecosystem is closing that gap; check current options). Understanding BM25 lets you look at any ranked result list and reason about *why* each result sits where it does.

**Handle:** BM25 = "rare words matter more (IDF), but repeating a word has diminishing returns (saturation), and shorter documents win ties (length normalization)." Hold those three levers in your head and you can explain almost any result ordering — and diagnose almost any complaint that "the ranking is wrong."

---

## Rung 6 — [Intermediate] Search UX: Debounce, Highlighting, Pagination, Zero-Results

**Cluster: The interface half of search quality — input, feedback, paging, and the empty state**

A perfect ranker behind a bad interface is a bad search. **Debounce** the input so you fire a query after the user pauses (~150–300ms) rather than on every keystroke — this cuts backend load by an order of magnitude and avoids racing responses; pair it with request cancellation so a slow earlier response can't overwrite a newer one. **Autocomplete/typeahead** is a *different* query than full search — it's prefix-matching on a small set of fields optimized for sub-50ms response, not the full ranked query. **Highlighting and snippets** show the user *why* a result matched by bolding the matched terms inside a contextual excerpt — this is a top driver of perceived quality because it lets users trust the list at a glance. **Pagination** must be chosen deliberately: classic `OFFSET N LIMIT M` is simple but degrades on deep pages because the engine still computes and discards everything skipped (the "deep pagination" problem), and it double-shows or skips rows when the underlying data shifts between pages — **cursor/keyset pagination** (Elasticsearch's `search_after`, or ordering by a stable sort key) is the scalable, stable alternative, at the cost of no random page jumps. And the highest-leverage, most-neglected screen in all of search is the **zero-result state**: never a blank page. Show what was searched, offer spelling-relaxed or broadened matches, suggest popular queries or categories, and give a path forward — a large fraction of searches return nothing, and this screen decides whether the user recovers or leaves.

**Handle:** Search quality is half backend, half interface. Ship the four UX primitives — debounce the box, highlight the matches, paginate with a cursor when it gets deep, and design the zero-result page as a *feature*, not an error. The empty state is where the most users are, and it's the screen most teams forget.

---

## Rung 7 — [Advanced] When Postgres FTS Stops Being Enough: Dedicated Engines

**Cluster: The escalation decision, its concrete triggers, and the engine landscape**

This is the load-bearing judgment of the whole guide: **when has a product genuinely outgrown Postgres full-text search?** Not "when we might scale someday" — the specific triggers are: (1) **typo tolerance / fuzzy matching** as a first-class, always-on feature rather than an occasional `pg_trgm` fallback; (2) **faceted navigation with live counts** over large result sets, which needs fast aggregations Postgres does poorly at scale; (3) **relevance requirements** — synonyms, per-language analyzers, custom boosting, BM25-quality ranking — that `ts_rank` can't express; (4) **search load competing with transactional load** — heavy search traffic contending with your primary DB's writes/reads, which you want to isolate onto a separate system; or (5) **scale beyond a single node** or corpus sizes where GIN index maintenance and query latency degrade. If *none* of these bite, staying on Postgres is the correct senior decision, not laziness. When they do, the landscape: **Elasticsearch** and its open-source fork **OpenSearch** are Lucene-based, the most powerful and flexible (arbitrary analyzers, aggregations, distributed sharding) and the heaviest to operate — you manage shards, replicas, mappings, and JVM tuning. **Meilisearch** and **Typesense** are lighter, developer-friendly engines with typo tolerance and instant-search defaults built in, ideal when you want great search without an ops team. **Algolia** is a fully managed SaaS — fastest to ship and fastest at query time, priced per operation/record, with the least control and a real vendor-lock consideration. The build-vs-buy call turns on team size, ops appetite, scale, and how much relevance control you need — and every choice carries a migration and re-indexing switching cost.

**Handle:** You escalate off Postgres for a *named reason* — typo tolerance, faceting-at-scale, relevance control, load isolation, or multi-node scale — not a vibe. Write down which trigger your product actually hits. If you can't name one, the answer is "stay on Postgres." If you can, pick the lightest engine that clears it.

---

## Rung 8 — [Advanced] Facets, Filters, and Typo Tolerance

**Cluster: Structured search — filters vs. query, facets via aggregation, bounded edit distance, synonyms**

A dedicated engine unlocks the structured-search surface users expect from any mature catalog. First, separate two things people conflate. A **filter** is a hard boolean constraint — "in stock", "price under $50", "brand = Sony" — that *narrows the candidate set* and typically does **not** affect the relevance score; it's a yes/no gate. The **query** is what *ranks* what survives the filters. Keeping them distinct matters for both correctness and performance (filters can be cached and applied cheaply). **Facets** are the category/brand/price sidebar with live counts ("Sony (42)", "Bose (18)") that update as the user narrows — they're powered by **aggregations** computed over the current filtered result set, and this counting-and-grouping workload is precisely what dedicated engines optimize and what Postgres struggles to do quickly at scale. **Typo tolerance** is bounded **edit distance** — the Levenshtein distance (insertions, deletions, substitutions) between the typed term and an indexed term — usually configured as *0 typos allowed for very short words, 1 for medium, 2 for long*, because allowing typos on 3-letter words matches everything. It has a real cost (the engine must consider many near-neighbor terms) which is why it's bounded. Round it out with **synonyms** — two-way ("laptop" ⇄ "notebook") or one-way expansion ("nyc" → "new york") — configured as rules the analyzer applies, and **prefix search** for as-you-type matching. **N-grams** are an alternate fuzzy mechanism (index all substrings of length n) that trades index size for match flexibility.

**Handle:** Filters *gate*, the query *ranks*, facets *count*. Typo tolerance is just bounded edit distance — more typos allowed the longer the word. Build a faceted result page with filters and 1–2 character typo tolerance, and you've delivered the search UX users unconsciously expect from every store they've used.

---

## Rung 9 — [Expert] The Indexing Pipeline and Freshness

**Cluster: Getting data from the source of truth into the index and keeping it current — sync strategies, consistency, zero-downtime reindex**

The moment search lives in a separate engine, you own the hardest operational problem in the field: the source of truth is still your primary database, and the search index is a *derived copy* that must be kept correct and current. The **sync strategies**, in ascending robustness: **dual-write** — the application writes to the DB and the index in the same code path; simple, but the two stores silently drift whenever one write succeeds and the other fails, and there's no built-in reconciliation. **Change data capture (CDC)** — tail the database's write-ahead log (via Debezium, logical replication, or similar) and stream every committed change into the index; this is the robust default at scale because it can't miss a committed write and it decouples indexing from the request path. **Periodic batch reindex** — rebuild the index on a schedule from a query; dead simple, but stale between runs. Underlying all of them is **eventual consistency**: there is always a lag between a write committing and it becoming searchable, and you must decide what that means for users ("I just created this — why can't I find it?") — sometimes you read-through to the primary DB for the just-written record. Search documents are **denormalized** — flat, joined-ahead copies that fold in related data (a product doc carries its brand name and category, not foreign keys) so a query needs no joins — which means you own **invalidation**: when the brand is renamed, every product document referencing it must be updated. Finally, when the schema (mapping) or analyzer changes, you can't edit in place — you perform a **zero-downtime reindex**: build a fresh index alongside the live one, backfill it, then atomically repoint an **index alias** from old to new so search never sees downtime and rollback is one alias swap away.

**Handle:** The index is a *denormalized, eventually-consistent copy* of your real data, and keeping it honest is the real job. Know your three sync options (dual-write, CDC, batch), expect and design for indexing lag, and never reindex in place — build beside, then swap the alias. This is the unglamorous work that separates a search demo from a search system.

---

## Rung 10 — [Master] Semantic Search, Hybrid, and Architecting Product Search

**Cluster: Vector/kNN retrieval, hybrid fusion, the precise RAG boundary, evaluation, relevance tuning, and whole-system architecture**

The top of the escalation ladder is **semantic search**: embed each document and the query into a vector (a list of numbers encoding meaning) and retrieve by **nearest-neighbor** search — exact kNN for small sets, **approximate nearest neighbor (ANN)** like **HNSW** at scale, measured by **cosine similarity**. This catches matches lexical search *cannot*: "laptop bag" finds "notebook sleeve", a question finds a differently-worded answer — meaning, not keywords. Its weakness is the mirror image: pure vector search can *miss* exact terms, product codes, names, and rare tokens that BM25 nails. Which is why the production answer is **hybrid search** — run lexical (BM25) and vector retrieval in parallel and fuse the two ranked lists with **Reciprocal Rank Fusion (RRF)**, which scores each result by `1/(k + rank)` across lists and needs no score normalization — consistently beating either retriever alone. Now the **distinction from RAG**, drawn precisely: this entire guide is about search whose **ranked list is the product** — a human scans results, clicks one, and success is measured by **NDCG/MRR** offline and **click-through rate, conversion, and A/B tests** online. **RAG** reuses the *same retrieval spine* (analyzers, BM25, embeddings, hybrid) but pipes the retrieved passages into an **LLM to synthesize a written answer**, and its success metric is **faithfulness/groundedness** of that generated answer, not click position. Same machinery, different surface, different metric — don't conflate them. Architecting the whole system means owning: a **latency budget** across query → retrieve → rank → render; an **evaluation practice** built on a golden query set (offline NDCG/MRR) plus online behavioral signals, feeding a continuous **relevance-tuning** loop (boosting, synonym curation, analyzer fixes); and a defensible **build-vs-buy** position across the full stack. Mastery is the judgment to look at any product and name the correct rung — `LIKE`, Postgres FTS, a dedicated [truncated]

**Handle:** Vector search matches *meaning*, BM25 matches *terms*, and **hybrid (fused by RRF) gets both** — that's the ceiling of product search. RAG borrows the same retrieval and hands it to an LLM; product search hands the ranked list to a *human*. Produce one architecture: the escalation rung you'd choose for a real product, a latency budget, an evaluation plan, and a build-vs-buy call — each defended against the rung above and below.

---

*Grounding note: engine feature sets, default rankers and analyzers, ANN implementations, and managed-service pricing all change over time. Specifics here (Elasticsearch/OpenSearch, Meilisearch, Typesense, Algolia, pgvector, Postgres FTS/`ts_rank`, BM25 extensions) reflect the landscape as of mid-2026. Verify current defaults, limits, and pricing against primary docs before making architectural or cost decisions.*

## The Route Up — Lesson Index

1. [What Search Is and What Good Means](./lessons/L01-what-is-search.md)
2. [LIKE, ILIKE, and the Trigram Stopgap](./lessons/L02-like-ilike-ceiling.md)
3. [Tokenization and Analyzers](./lessons/L03-tokenization-analyzers.md)
4. [Postgres Full-Text Search](./lessons/L04-postgres-full-text-search.md)
5. [Relevance Ranking: BM25 Qualitatively](./lessons/L05-relevance-ranking-bm25.md)
6. [Search UX: Debounce, Highlighting, Pagination, Zero-Results](./lessons/L06-search-ux-patterns.md)
7. [When Postgres FTS Stops Being Enough: Dedicated Engines](./lessons/L07-escalating-to-a-search-engine.md)
8. [Facets, Filters, and Typo Tolerance](./lessons/L08-facets-filters-typo-tolerance.md)
9. [The Indexing Pipeline and Freshness](./lessons/L09-indexing-pipeline-freshness.md)
10. [Semantic Search, Hybrid, and Architecting Product Search](./lessons/L10-semantic-hybrid-and-architecture.md)
