# Search in Product

> The escalation ladder.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What Search Is and What Good Means](./lessons/L01-what-is-search.md) | Search returns a relevance-ranked list, not a single answer; quality splits into recall (missing results) and precision/ranking (noisy or misordered results), and the box, results, and empty state are all part of the product. |
| 2 | [LIKE, ILIKE, and the Trigram Stopgap](./lessons/L02-like-ilike-ceiling.md) | Substring matching with LIKE/ILIKE has four structural limits — no ranking, no index on leading wildcards, no word-sense, no typo tolerance — and pg_trgm trigram indexes are a fuzzy, indexable patch, not a way through the ceiling. |
| 3 | [Tokenization and Analyzers](./lessons/L03-tokenization-analyzers.md) | An analysis pipeline (tokenize, normalize, drop stop-words, stem/lemmatize) run identically at index and query time decides what text can ever match, is language-specific, and has famous edge cases like C++ and stop-word swallowing. |
| 4 | [Postgres Full-Text Search](./lessons/L04-postgres-full-text-search.md) | tsvector @@ tsquery over a GIN-indexed inverted index gives real search with no new infrastructure — weighted A–D fields and ts_rank ranking — and serves the majority of products for years, so climbing past it prematurely just adds a system to operate. |
| 5 | [Relevance Ranking: BM25 Qualitatively](./lessons/L05-relevance-ranking-bm25.md) | TF-IDF weights rare terms up and common ones down; BM25 refines it with term-frequency saturation and document-length normalization, which is why dedicated engines rank better out of the box and why you can reason about any result ordering. |
| 6 | [Search UX: Debounce, Highlighting, Pagination, Zero-Results](./lessons/L06-search-ux-patterns.md) | The interface is half of search quality: debounce and cancel input requests, treat autocomplete as a distinct prefix query, highlight matches, choose cursor over deep OFFSET pagination, and design the zero-result state as a feature, not a blank page. |
| 7 | [When Postgres FTS Stops Being Enough: Dedicated Engines](./lessons/L07-escalating-to-a-search-engine.md) | Escalate off Postgres only for a named trigger — first-class typo tolerance, faceting at scale, relevance control, load isolation, or multi-node scale — then pick the lightest engine that clears it across Elasticsearch/OpenSearch, Meilisearch, Typesense, or managed Algolia. |
| 8 | [Facets, Filters, and Typo Tolerance](./lessons/L08-facets-filters-typo-tolerance.md) | Filters gate the candidate set, the query ranks it, and facets count it via aggregations; typo tolerance is bounded Levenshtein edit distance scaled to word length, rounded out with synonyms, prefix search, and n-grams. |
| 9 | [The Indexing Pipeline and Freshness](./lessons/L09-indexing-pipeline-freshness.md) | The index is a denormalized, eventually-consistent copy of the source of truth kept current via dual-write, CDC, or batch reindex; you own indexing lag and invalidation, and you reindex with zero downtime by building beside and swapping an alias. |
| 10 | [Semantic Search, Hybrid, and Architecting Product Search](./lessons/L10-semantic-hybrid-and-architecture.md) | Vector/kNN search matches meaning where BM25 matches terms, and hybrid fused by RRF gets both; product search ranks a list for a human (NDCG/CTR) whereas RAG feeds passages to an LLM (faithfulness), and mastery is architecting the whole system and naming the correct rung. |
