# Search in Product — Dictionary

**@@ match operator** — Postgres's full-text-search match operator; `tsvector @@ tsquery` returns true if the query's lexemes are found in the document's lexemes, and it's what you filter/`WHERE` on to do FTS matching.

**A/B testing** — Running two ranking or UX variants against live traffic split between them to see which produces better outcomes (clicks, conversions) before rolling one out to everyone; the way search relevance changes get validated with real users instead of gut feel.

**aggregation** — A computed summary over a result set (counts per category, min/max price, date histograms) returned alongside search results — the data that populates facet counts and filter UI.

**Algolia** — A hosted, closed-source search-as-a-service API optimized for instant, typo-tolerant, autocomplete-style search; you push records to it and query over HTTP, trading control and cost for very low setup effort and great out-of-the-box UX.

**analyzer** — The pipeline that turns raw text into searchable tokens: typically tokenization, lowercasing/normalization, stop-word removal, and stemming, applied consistently at both index time and query time so terms line up.

**approximate nearest neighbor (ANN)** — Algorithms (like HNSW) that find "close enough" nearest vectors quickly instead of the exact nearest ones, trading a small accuracy loss for speed at scale — exact nearest-neighbor search over millions of vectors is too slow to be practical.

**autocomplete** — Suggesting completions or likely queries as the user types, usually backed by a prefix index or a dedicated suggester, distinct from full search-result rendering.

**BM25** — The default relevance-ranking algorithm in Lucene-based engines (Elasticsearch, OpenSearch) and a refinement of TF-IDF; it scores how well a document matches a query using term frequency, inverse document frequency, term-frequency saturation, and document-length normalization, tuned with the parameters k1 and b.

**boosting** — Manually or programmatically increasing a field's or document's weight in scoring — e.g., matches in a title count more than matches in a body, or newer/more-popular items rank higher — layered on top of the base relevance score.

**change data capture (CDC)** — Streaming a database's write log (e.g., Postgres WAL) to downstream consumers so a search index can be updated incrementally as source data changes, instead of full batch reindexes.

**click-through rate (CTR)** — The fraction of searches where the user clicked a result; a cheap, noisy proxy signal for relevance quality, often used to detect regressions or feed relevance tuning.

**cosine similarity** — A measure of how similar two vectors are based on the angle between them (ignoring magnitude); the standard distance function for comparing embeddings in semantic/vector search.

**cursor pagination** — Paginating by asking for "the next page after this specific item" (an opaque cursor encoding a sort position) rather than an offset number; stays correct and fast even as underlying data changes or you page deep.

**debounce** — Delaying a search request until the user pauses typing (e.g., 200-300ms after the last keystroke) instead of firing a request per keystroke; cuts wasted queries and flicker in live/instant search UIs.

**denormalization** — Storing redundant, pre-joined data directly on indexed documents (e.g., embedding an author's name on every post) so search queries don't need runtime joins — join-free reads are the norm in search engines, unlike relational databases.

**document-length normalization** — The part of BM25/TF-IDF scoring that discounts term-frequency scores for longer documents, since a term appearing 3 times in a 20-word doc is more significant than 3 times in a 2000-word doc.

**edit distance** — A general term for the number of single-character edits (insertions, deletions, substitutions, sometimes transpositions) needed to turn one string into another; the basis for typo tolerance and fuzzy matching. Levenshtein distance is the most common specific metric.

**Elasticsearch** — A distributed, JSON-document search and analytics engine built on Lucene; the most widely used dedicated full-text search engine, offering sharding, replication, aggregations, and rich query DSL, but with real operational overhead (cluster management, JVM tuning, cost).

**embedding** — A dense numeric vector representation of text (or an image, etc.) produced by a machine-learning model, positioned in a high-dimensional space such that semantically similar inputs land close together; the basis of vector/semantic search.

**empty/zero-result state** — See zero-result state.

**eventual consistency** — The property that a search index reflects the source-of-truth database only after some lag, not instantly; a document you just created may not appear in search results for seconds to minutes depending on the indexing pipeline, unlike a direct DB read which is immediately consistent.

**facet** — A dimension of a result set that can be counted and filtered on (e.g., category, brand, price range), shown to the user as clickable counts alongside results.

**faceted navigation** — The overall UX pattern of browsing/narrowing results by clicking facet values (checkboxes, ranges) rather than typing more query text — common in e-commerce and file/document search.

**field weights** — Per-field multipliers applied when ranking, so a match in a "title" field contributes more to the score than the same match in a "body" field. In Postgres FTS this is done via `setweight()` labels (A/B/C/D) combined into a weighted `ts_rank`.

**filter** — A hard yes/no constraint on results (e.g., `in_stock = true`, `category = 'shoes'`) that narrows the candidate set without affecting relevance scoring, as opposed to a query term that affects ranking.

**fuzzy matching** — Matching strings that are similar but not identical, typically using edit distance under some threshold, so a query with a typo still finds the intended term.

**GIN index** — Postgres's Generalized Inverted Index; the standard index type for `tsvector` full-text search and for `pg_trgm` trigram search on larger tables — fast lookups, slower to update, and the one you reach for FTS in Postgres.

**GiST index** — Postgres's Generalized Search Tree index; an alternative to GIN for `tsvector`/trigram data that builds/updates faster but is lossy and generally slower to query — used when write throughput matters more than read speed.

**highlighting** — Marking the matched query terms within a returned result's text (usually bold or `<mark>` tags) so the user can see why a result matched.

**HNSW (Hierarchical Navigable Small World)** — The most common ANN algorithm used for vector search; builds a multi-layer graph of vectors that lets you traverse to near neighbors quickly. Used by pgvector, Elasticsearch/OpenSearch, and dedicated vector databases.

**hybrid search** — Combining lexical/keyword search (like BM25) with vector/semantic search and merging their result sets (often via something like Reciprocal Rank Fusion), because keyword and semantic search catch different kinds of relevant matches and neither alone is reliably best.

**ILIKE** — Postgres's case-insensitive variant of `LIKE`; same wildcard and performance characteristics, just folds case before comparing.

**index alias** — A named pointer to one or more actual indices in engines like Elasticsearch/OpenSearch; lets you rebuild a new index in the background and atomically swap the alias to it with zero downtime, instead of writing to a live index in place.

**inverted index** — The core data structure behind full-text search: a mapping from each token/term to the list of documents (and positions) it appears in, so a query for a term can jump straight to matching documents instead of scanning every document's text.

**kNN (k-nearest neighbors)** — Finding the k vectors closest to a query vector by some distance metric (e.g., cosine similarity); the fundamental operation vector search performs, done exactly for small datasets or approximately (ANN) at scale.

**lemmatization** — Reducing a word to its dictionary base form (lemma) using vocabulary and grammar rules — "better" → "good", "ran" → "run" — more linguistically accurate than stemming but heavier and less commonly used in search engines, which mostly stem instead.

**Levenshtein distance** — The specific edit-distance metric counting the minimum insertions, deletions, and substitutions to transform one string into another; the most common metric underlying typo tolerance features.

**LIKE** — SQL's basic pattern-matching operator using `%` and `_` wildcards; case-sensitive, and for anything but a leading-anchored pattern on an indexed column it forces a sequential scan — it is not full-text search, it's substring/pattern matching.

**Lucene** — The open-source Java search library that underlies Elasticsearch, OpenSearch, and Solr; provides the inverted index, tokenization, and BM25 scoring machinery those engines wrap with distributed infrastructure and APIs.

**mapping** — In Elasticsearch/OpenSearch, the schema for an index: which fields exist, their types, and how each should be analyzed/indexed (text vs keyword vs numeric, which analyzer to use, etc.) — roughly the search-engine analog of a table schema.

**Meilisearch** — An open-source, Rust-based search engine designed for simplicity and speed with strong typo-tolerance and instant-search defaults out of the box; a lighter-weight, easier-to-self-host alternative to Elasticsearch for small-to-mid-scale product search.

**MRR (Mean Reciprocal Rank)** — A relevance-quality metric that averages, across many queries, the reciprocal of the rank position of the first relevant result (1/1 if it's first, 1/2 if second, etc.) — rewards getting at least one good result near the top quickly.

**n-gram** — A contiguous sequence of n characters (or words) extracted from text, used to support partial/fuzzy/prefix matching; e.g., trigrams ("cat" → "ca", "at") are the basis of `pg_trgm` similarity search.

**NDCG (Normalized Discounted Cumulative Gain)** — A relevance-quality metric that scores a ranked result list by how relevant each result is, discounted by its position (relevant results lower down count less), normalized against the best possible ordering — the standard metric for evaluating whether search ranking is good.

**normalization** — Standardizing text before indexing/matching — lowercasing, removing accents/punctuation, unifying Unicode forms — so that superficially different strings ("Café" vs "cafe") are treated as equivalent.

**offset pagination** — Paginating with `LIMIT`/`OFFSET` (page number × page size); simple but gets slower and can return duplicate/skipped rows as the underlying data changes, especially deep into results.

**OpenSearch** — A community-driven, Apache-2.0-licensed fork of Elasticsearch (created after Elastic changed its license), API-compatible in most respects; the open-source path when you want Elasticsearch-like capability without Elastic's licensing terms.

**pgvector** — A Postgres extension adding a vector column type and similarity search (including HNSW/IVFFlat indexes) directly inside Postgres, so you can do embedding-based semantic search without standing up a separate vector database — reasonable up to moderate scale.

**pg_trgm** — A Postgres extension that breaks text into trigrams to support fuzzy/similarity matching and fast `ILIKE '%term%'`-style substring search via a GIN or GiST trigram index; the standard way to get typo-tolerant-ish search in plain Postgres.

**precision** — Of the results returned, what fraction are actually relevant; high precision means few false positives (junk results) but says nothing about how much relevant content was missed.

**prefix search** — Matching terms that start with the given input (e.g., "run" matches "running", "runner"); the mechanism behind most autocomplete/type-ahead features.

**query suggestion** — Proposing alternative or related search queries to the user (e.g., "did you mean," related searches), distinct from autocomplete's character-level completion — usually driven by query logs or a curated synonym/suggestion index.

**Reciprocal Rank Fusion (RRF)** — An algorithm for merging multiple ranked result lists (e.g., a lexical BM25 list and a vector-similarity list) into one combined ranking by summing each document's `1/(k + rank)` across lists — the standard, simple way to combine hybrid search results without needing to normalize disparate score scales.

**recall** — Of all the actually relevant documents that exist, what fraction were returned; high recall means few false negatives (missed relevant results) but says nothing about how much junk came along with them. Precision and recall trade off against each other.

**reindexing** — Rebuilding a search index from source data, either fully (all documents) or incrementally; needed after mapping/schema changes, analyzer changes, or to recover from drift — often done into a new index behind an alias to avoid downtime.

**relevance score** — The numeric value a search engine assigns a document for how well it matches a query, produced by an algorithm like TF-IDF or BM25 plus any boosting; used to order (rank) results.

**relevance tuning** — The ongoing, usually iterative process of adjusting field weights, boosts, synonyms, and ranking parameters based on metrics (NDCG, CTR, A/B tests) to make search results better match user intent.

**search_after** — Elasticsearch/OpenSearch's cursor-based pagination mechanism: you pass the sort values of the last result seen to fetch the next page, avoiding the deep-pagination cost and instability of offset-based paging.

**semantic search** — Search that matches by meaning rather than exact keywords, using embeddings and vector similarity, so a query like "affordable laptop for school" can surface a document that says "budget student notebook" without sharing any literal words.

**sequential scan** — A Postgres query plan that reads every row of a table to find matches, because no usable index applies; what `LIKE '%term%'` (leading wildcard) typically forces, and the main reason `LIKE` doesn't scale as a search solution.

**shard** — A horizontal partition of an index in a distributed search engine (Elasticsearch/OpenSearch); splitting an index into shards spreads it across nodes for scale and parallelism, at the cost of needing to merge results across shards for global ranking/aggregations.

**snippet** — A short excerpt of a matched document shown in results, usually centered on and highlighting the matching terms, so the user can judge relevance without opening the full document.

**stemming** — A rule-based, often crude reduction of a word to a root form by stripping suffixes — "running" → "run", "runs" → "run" — cheaper than lemmatization and what most search engines (including Postgres FTS) actually use.

**stop words** — Very common words ("the," "is," "and") that are typically dropped during analysis because they carry little discriminating power for relevance and would otherwise bloat the index and clutter matches.

**synonyms** — A mapping of equivalent or related terms (e.g., "couch" ↔ "sofa") configured into an analyzer so a query using one term also matches documents containing the other; requires curation and goes stale if not maintained.

**term frequency** — How many times a given term appears in a document; a raw input into TF-IDF/BM25 scoring — more occurrences generally suggest more relevance to that term, up to a point.

**term-frequency saturation** — BM25's correction that term frequency should have diminishing returns — a document mentioning a term 20 times isn't necessarily twice as relevant as one mentioning it 10 times — controlled by the k1 parameter.

**text search configuration** — In Postgres, the named bundle (e.g., `english`) that specifies which tokenizer, stop-word list, and stemming dictionaries `to_tsvector`/`to_tsquery` should use for a given language.

**TF-IDF (Term Frequency–Inverse Document Frequency)** — A classic relevance scoring formula that weights a term's importance to a document by how often it appears in that document (term frequency) divided by how common it is across all documents (inverse document frequency), so rare, distinguishing terms score higher than common ones. BM25 is a refinement of this idea.

**token** — A single unit (typically a word, sometimes a number or symbol) produced by breaking text apart during tokenization; the atomic unit the search index is built from.

**tokenization** — The process of splitting raw text into individual tokens (roughly, words) as the first step of an analyzer, before normalization/stemming are applied.

**to_tsvector** — The Postgres function that converts raw text into a `tsvector` (a normalized, stemmed, position-tagged list of lexemes) using a given text search configuration; the indexing-side half of Postgres FTS.

**trigram** — A specific 3-character n-gram; the unit `pg_trgm` uses to compute string similarity and support fuzzy/substring matching.

**tsquery** — Postgres's parsed representation of a search query (lexemes plus boolean operators like AND/OR/NOT) that gets matched against a `tsvector` with the `@@` operator.

**tsvector** — Postgres's data type for a preprocessed, indexable document: a sorted list of normalized lexemes with position information, produced by `to_tsvector` and matched against a `tsquery`.

**ts_rank** — Postgres's built-in function for scoring how well a `tsvector` matches a `tsquery`, optionally accounting for field weights (setweight labels); Postgres FTS's rough analog to BM25, but notably simpler and not as tunable.

**Typesense** — An open-source, typo-tolerant search engine built for speed and simple ops, similar in spirit to Meilisearch/Algolia; a self-hostable option when you want Algolia-like instant search UX without the hosted cost.

**typo tolerance** — A search engine's ability to still match the intended term when the query contains a spelling mistake, implemented via edit-distance/fuzzy matching, n-grams, or trigram similarity.

**vector search** — Querying by nearest-neighbor distance over embeddings rather than by keyword match; the mechanism semantic search runs on.

**websearch_to_tsquery** — A Postgres function that parses a query the way a web search engine would (supporting quoted phrases, `OR`, `-exclusion`, and tolerating malformed input without erroring) and produces a `tsquery` — the friendlier, more forgiving alternative to `to_tsquery` for user-facing search boxes.

**wildcard** — A pattern-matching placeholder character (`%` for any sequence, `_` for a single character in SQL `LIKE`) letting a pattern match variable text; leading wildcards (`%term`) are what defeat normal B-tree indexes and force a sequential scan.

**zero-result state** — The UI/UX handling of a search that returns nothing — showing a clear message, suggesting broader terms, showing popular/related items, or offering query suggestions — instead of leaving the user at a blank page, which is one of the most common and costly search UX failures.

---

**Note on scope: search vs. RAG.** Search in this guide means ranking and retrieving existing records/documents for a human to read and choose among (with pagination, facets, highlighting). RAG (retrieval-augmented generation) is a different consumer: it retrieves a small set of relevant chunks specifically to feed as context into an LLM prompt, optimizing for what helps generation quality rather than for what a human wants to browse. They often share retrieval infrastructure (embeddings, vector search) but serve different UX and correctness goals.

**Note on the Postgres FTS ceiling.** `tsvector`/`tsquery` full-text search stops being enough once you need: relevance ranking competitive with BM25 at scale (ts_rank is coarser and harder to tune), sub-100ms latency on tens of millions of documents, faceted navigation with fast aggregations across many dimensions, typo tolerance beyond what pg_trgm approximates, horizontal scale-out (Postgres FTS runs on one primary), or semantic/hybrid search beyond what pgvector on the same instance can comfortably carry. At that point, a dedicated engine (Elasticsearch/OpenSearch/Meilisearch/Typesense) or a managed service (Algolia) becomes the right move.
