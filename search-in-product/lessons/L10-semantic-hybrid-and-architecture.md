# Semantic Search, Hybrid, and Architecting Product Search
> Vector search matches meaning where BM25 matches terms; hybrid fuses both with RRF, and the real skill is architecting the whole system and naming the correct rung — not defaulting to the fanciest one.

**Tier:** 10/10 - Semantic, Hybrid, and Architecture | **Lesson handle:** `semantic-hybrid-architecture`

## Intuition

Every rung below this one shared one assumption: a match is a shared token. LIKE matches substrings, Postgres FTS and BM25-based engines match stemmed lexemes, typo tolerance matches tokens within an edit distance — but all of them are, at bottom, comparing strings. A query for "affordable running shoes" will not match a document that says "budget-friendly sneakers" no matter how good your analyzer or how tuned your BM25 is, because there is no shared token to find. The words are different. The meaning is the same.

Semantic search closes that gap by not comparing strings at all. It compares *meaning*, represented as vectors — long lists of numbers produced by an embedding model such that texts with similar meaning end up as nearby points in that numeric space. "Affordable running shoes" and "budget-friendly sneakers" land close together in vector space even though they share zero words. Search becomes a geometry problem: given a query vector, find the nearest document vectors.

But vectors have their own blind spot: they're bad at exact, literal matching. A vector search for a part number, an error code, or a proper noun like "Kubernetes" can retrieve semantically-adjacent junk instead of the document that literally contains that string, because embedding models compress specific tokens into fuzzy meaning-space and lose precision on identifiers. BM25 nails exact terms; vectors nail paraphrase and intent. Neither is a strict upgrade over the other — they fail in complementary ways. Hybrid search runs both and merges the results, typically with a technique called Reciprocal Rank Fusion (RRF), to get the strengths of each without inheriting either one's blind spot alone.

This lesson is also where the ladder ends and a different, easily-confused thing needs to be told apart from it: Retrieval-Augmented Generation (RAG). RAG uses the same embedding-and-vector-search machinery as semantic product search, which is exactly why people conflate them. But they optimize for different consumers and different success metrics, and mixing them up leads to importing the wrong tradeoffs into your architecture.

## What's actually happening

**Embeddings, concretely.** An embedding model is a neural network trained so that texts with similar meaning produce numerically similar output vectors. You feed it text, it returns a fixed-length array of floats — commonly hundreds to low thousands of dimensions, depending on the model. "Nearby" in that space is measured with cosine similarity (the angle between two vectors) or dot product. You compute one vector per document at index time and store it. At query time you embed the user's query with the *same* model and ask: which stored vectors are closest to this one?

That "which are closest" step is a nearest-neighbor search, and doing it exactly (compare the query vector to every single stored vector) doesn't scale past a small corpus. Production systems use Approximate Nearest Neighbor (ANN) algorithms — HNSW (Hierarchical Navigable Small World graphs) is the dominant one you'll see across pgvector, Elasticsearch/OpenSearch's dense vector fields, and dedicated vector databases. ANN trades a small, tunable amount of recall for a large speedup, which is the same recall/latency tradeoff you've seen everywhere else on this ladder, just applied to a different kind of index.

**Where vectors live.** You don't need a separate vector database to do this. Postgres has `pgvector`, an extension that adds a vector column type and HNSW/IVFFlat indexes — so a Postgres-based product can add semantic search without leaving Postgres, the same way it added full-text search without leaving Postgres back at rung 4. Elasticsearch and OpenSearch have native dense-vector field types and kNN search. Meilisearch and Typesense have added vector/hybrid support in recent versions. There are also vector-native databases (Pinecone, Weaviate, Qdrant, Milvus) whose entire reason to exist is fast ANN search at scale — reach for one of those only when vector search at your scale genuinely outgrows what your existing engine's vector support can do, the same "don't climb prematurely" discipline from rung 7 applies here too.

**Hybrid search and RRF.** Running BM25 and vector search separately gives you two ranked lists over possibly-different documents with incomparable scores — a BM25 score and a cosine similarity are not the same unit and you can't just add them. Reciprocal Rank Fusion sidesteps the units problem by ignoring the scores and using only the *rank position* in each list. For each document, RRF computes `1 / (k + rank)` in list A plus `1 / (k + rank)` in list B (k is a small constant, commonly 60, that dampens the influence of very top ranks) and sums those to get a fused score. A document ranked #1 by both BM25 and vector search rises to the top of the fused list; a document that only one method found still gets credit, just less of it. This is exactly the "combine differently-scored signals" problem, solved by relative position instead of absolute magnitude — it's a general trick worth recognizing, not a search-specific hack.

**RAG vs. product search — the actual distinction.** Both use embeddings, ANN indexes, and often the same vector database under the hood. The difference is who consumes the output and what "good" means for them:

| | Product search | RAG |
|---|---|---|
| Consumer of results | A human scanning a ranked list | An LLM reading retrieved passages to generate an answer |
| Success metric | NDCG, click-through rate, zero-result rate — did the human find it and rank quality | Faithfulness / groundedness — did the answer stay true to the retrieved text, no hallucination |
| Unit retrieved | A result (product, document, listing) the human clicks into | A passage/chunk fed into a prompt, invisible to the end user |
| Failure mode | Right thing ranked low, or user gives up scrolling | Wrong or unsupported claim in a generated answer |
| Result count that matters | Top ~10-20, because a human scrolls a page | Top ~3-10, because it must fit a context window and every irrelevant chunk risks derailing the model |

The mechanics (embed, index, ANN-search, maybe rerank) genuinely overlap, which is why teams that ship one often reuse code for the other. But if you evaluate a RAG retriever with NDCG or ship a product search box that's secretly a RAG pipeline in disguise, you're optimizing for the wrong consumer. Know which one you're building before you pick success metrics.

**A note on rerankers.** Both hybrid product search and RAG pipelines commonly add a reranking step after the initial retrieval: fetch a wider candidate set cheaply (BM25 + vector + RRF), then run a slower, more accurate cross-encoder model over just the top N to re-sort them. This is the same "wide/cheap-then-narrow/expensive" pattern as an index (cheap, approximate) narrowing candidates before a scoring function (BM25, ranking) makes the final call — it shows up at every layer of a mature search stack.

```mermaid
flowchart TD
    Q[User query] --> LEX[Lexical search: BM25 / tsvector]
    Q --> EMB[Embed query] --> VEC[Vector kNN search]
    LEX --> RRF[Reciprocal Rank Fusion]
    VEC --> RRF
    RRF --> RR{Reranker?}
    RR -->|yes, small N| CE[Cross-encoder rerank]
    RR -->|no| OUT[Final ranked list]
    CE --> OUT
```
**One takeaway: hybrid search runs lexical and vector matching in parallel and fuses them by rank, not by score.**

**Architecting the whole system.** This is the payoff of the entire ladder: given a real product, name which rung it needs and why, rather than reflexively reaching for the newest-sounding tool. The decision isn't "which is best" in the abstract — Elasticsearch and a vector database are not strictly better than Postgres FTS, they're heavier to operate and only worth that cost against a named trigger. Walk it as a sequence of questions:

```mermaid
flowchart TD
    A[New search requirement] --> B{Need to find text\nby a shared word/prefix?}
    B -->|yes, small data, low traffic| C[LIKE / ILIKE, maybe pg_trgm]
    B -->|no| D
    C --> E{Outgrowing it?\nranking, scale, typo tolerance}
    E -->|no| C
    E -->|yes| D{Postgres already\nthe source of truth?}
    D -->|yes, no named trigger yet| F[Postgres FTS: tsvector + GIN + ts_rank]
    D -->|hit a named trigger:\ntypo tolerance, facets at scale,\nranking control, load isolation| G[Dedicated engine:\nOpenSearch/Meilisearch/Typesense]
    F --> H{Query and document\nshare no words but same meaning?}
    G --> H
    H -->|yes: paraphrase, natural language,\nconversational queries| I[Add vector search,\nfuse with RRF = hybrid]
    H -->|no, term matching is enough| J[Stay lexical]
```
**One takeaway: each rung answers a named problem the previous rung couldn't — climb because you hit that problem, not because a newer technology exists.**

Concretely, here's what pulls a product toward semantic/hybrid specifically, as distinct from the rung-7 triggers that pull you toward a dedicated engine in the first place:

- **Natural-language or conversational queries.** "Something to wear to a beach wedding in October" has almost no token overlap with a product titled "Linen Blazer, Sand." Vector search is built for exactly this gap.
- **Synonym and paraphrase-heavy domains** where you can't enumerate every synonym pair by hand — vectors generalize where a synonym list doesn't.
- **Cross-lingual matching**, where multilingual embedding models can match a query in one language to documents in another without a translation layer.
- **You're already paying for embeddings elsewhere** (e.g., a RAG feature exists in the product) and can reuse the pipeline, lowering the marginal cost of adding semantic product search too.

And here's what does *not* justify it on its own:
- Wanting "AI search" as a checkbox feature. If your users type exact product names, SKUs, or short keyword queries, BM25 already wins on those and vectors add cost without fixing a real complaint.
- A handful of literal zero-result queries that better synonyms, stemming, or typo tolerance (rung 8) would already fix more cheaply.
- Confusing "we want an LLM feature" with "we want better search" — that's a RAG or chat feature, and it has its own evaluation criteria, not NDCG/CTR.

> **Common misconception:** "Hybrid search" means BM25 and vector scores get added together, weighted, and normalized into one number. In practice, comparing raw BM25 scores to raw cosine similarities is comparing apples to a completely different fruit — the scales aren't compatible and naive weighted-sum blending is brittle across queries. RRF avoids this by discarding the scores entirely and fusing on *rank position*, which is why it's the default fusion method in most hybrid implementations (including Elasticsearch's and OpenSearch's built-in hybrid query support) rather than a score-blending formula.

> **Common misconception:** RAG and semantic product search are "the same thing with a chat UI on top." They share infrastructure, not goals. A RAG retriever is graded on whether the LLM's final answer stays faithful to what was retrieved; a product search box is graded on whether a human found and clicked the right result. You can have excellent RAG retrieval feeding a terrible product search experience and vice versa — they need separate evaluation, separate tuning, and sometimes separate indexes even when they share an embedding model.

## The workflow (copy this)

This is the process for **deciding and architecting**, not a code snippet — by this rung the "workflow" is a judgment call, which is the actual skill being taught.

1. **Name the current rung.** Write down, in one sentence, what your search does today and why it was chosen (e.g., "Postgres tsvector because we're Postgres-native and traffic is low").
2. **Name the specific complaint**, not a vague feeling. "Users search 'sneakers under $50' and get nothing" is specific. "Search feels bad" is not — go find three real failing queries before doing anything else.
3. **Classify the complaint against the ladder** you've already climbed:
   - Substring/prefix issue → still rung 2 territory, maybe pg_trgm.
   - Ranking/relevance issue with token overlap present → rung 5 (BM25 tuning) or rung 4 (weighted tsvector fields) before you touch anything new.
   - Typos → rung 8, check if your current engine's built-in fuzzy matching is even turned on before adding infrastructure.
   - Facet/filter/scale/latency issue → rung 7, dedicated engine, if you're not already on one.
   - **Zero token overlap between query and document despite matching intent** → this rung, semantic search is the actual fix.
4. **If it's genuinely a meaning gap, decide lexical-only-replacement vs. hybrid.** Pure semantic replacing lexical is rare and risky (loses exact-match precision on SKUs, names, codes) — hybrid is the default recommendation, not "vectors instead of BM25."
5. **Pick where the vector index lives**: extend the existing engine (pgvector on Postgres, native kNN on Elasticsearch/OpenSearch/Meilisearch/Typesense) before reaching for a dedicated vector database — same "lightest tool that clears the bar" discipline as rung 7.
6. **Choose an embedding model and pin it.** Document and query embeddings must come from the same model and the same dimensionality — swapping models means re-embedding your entire corpus, so treat the model choice as a migration decision, not a config toggle.
7. **Fuse with RRF**, don't hand-weight scores. Use your engine's built-in hybrid query support if it has one (Elasticsearch and OpenSearch both do) rather than building fusion yourself.
8. **Evaluate against the right metric for the right consumer** — NDCG/CTR/zero-result-rate for product search, faithfulness for any RAG-adjacent feature — and don't let one feature's metrics justify the other feature's architecture.
9. **State, out loud, in the design doc: "we are on rung N because of trigger X."** That sentence is the deliverable of the whole ladder — it's what lets the next engineer (or your future self) know whether to climb further or hold the line.

## Produce the artifact

Write a one-page **search architecture memo** for a real or hypothetical product of your choosing (e.g., "a marketplace for used camera gear"). It must contain, in this order:

1. **Current rung and why** — one sentence naming the rung and the reason it was originally sufficient.
2. **Three real or realistic failing queries**, each tagged with which rung's gap it exposes (token-overlap ranking, typo, facet/scale, or meaning-gap).
3. **The recommendation**, stated as: "escalate to [rung] because [named trigger], specifically to fix [which failing query]." If none of the three queries actually need semantic/hybrid, say so — "stay lexical, add synonyms" is a legitimate, complete answer.
4. **If hybrid is recommended:** name where the vector index will live (extend current engine vs. new component), what gets embedded (full document? title only? which fields), and how fusion happens (RRF, name the engine's built-in support if any).
5. **One explicit non-goal**: something this memo is deliberately *not* solving (e.g., "not adding a chat/RAG assistant — that's a separate feature with separate metrics").

This mirrors the actual deliverable a senior engineer produces before a search re-architecture gets approved — the memo *is* the artifact, not a working index.

## Pitfalls

- **Reaching for vectors to fix a ranking problem.** If query and document share the right words but rank in the wrong order, that's a BM25/weighting problem (rungs 4-5), and adding vector search won't touch it — you'll spend real infrastructure cost and get the same complaint back.
- **Skipping straight to hybrid without ever trying lexical improvements.** Most "AI search" initiatives at product companies would be satisfied by better analyzers, synonyms, and typo tolerance at a fraction of the cost — check rung 8 before rung 10.
- **Re-embedding drift.** If you change the embedding model version, dimension, or preprocessing and forget to re-embed the entire corpus, query vectors and document vectors stop being comparable and results silently degrade — there's no error, just quietly worse relevance.
- **No reindex strategy for vectors.** The zero-downtime alias-swap pattern from the indexing-pipeline lesson applies to vector indexes too, and gets skipped more often because teams treat vector search as "new" and forget the operational lessons already learned at rung 9.
- **Treating RRF's `k` constant and top-N candidate counts as fixed forever.** They're tuning knobs like any ranking parameter — set an initial reasonable value, then evaluate, don't assume the library default is correct for your query distribution.
- **Conflating "semantic search" with "RAG" in stakeholder conversations**, which leads to product search being judged by faithfulness (irrelevant) or a chat assistant being judged by CTR (irrelevant) — restate which consumer and which metric every time the topic comes up.
- **Standing up a dedicated vector database when your existing engine's vector support would clear the bar.** Elasticsearch, OpenSearch, Meilisearch, Typesense, and Postgres-via-pgvector all do ANN search now — a new component is only justified by a scale or feature need those don't meet, not by default.
- **Forgetting exact-match precision matters.** A pure-semantic replacement of lexical search will visibly regress on SKUs, model numbers, and proper nouns — always keep a lexical path alive, whether standalone or fused via hybrid.

## Terms used

- **Embedding** — a fixed-length numeric vector produced by a model such that semantically similar texts produce nearby vectors.
- **Vector / kNN search** — finding the stored vectors nearest to a query vector, used to retrieve semantically similar content.
- **ANN (Approximate Nearest Neighbor)** — algorithms (e.g., HNSW) that find *approximately* the nearest vectors fast, trading a small recall loss for large speed gains at scale.
- **HNSW** — Hierarchical Navigable Small World graph, the dominant ANN indexing algorithm used by pgvector, Elasticsearch/OpenSearch dense vectors, and most vector databases.
- **Cosine similarity / dot product** — the two common ways to measure "closeness" between two vectors.
- **Hybrid search** — running lexical (BM25/tsvector) and vector search together and merging the results, rather than choosing one.
- **RRF (Reciprocal Rank Fusion)** — a method for merging multiple ranked lists by summing `1/(k+rank)` per list, ignoring the lists' incomparable raw scores.
- **Reranker / cross-encoder** — a slower, more accurate model applied to a small top-N candidate set after initial retrieval, to re-sort it more precisely.
- **RAG (Retrieval-Augmented Generation)** — retrieving passages to feed an LLM's context window so it generates a grounded answer; evaluated on faithfulness, not on ranking a list for a human.
- **NDCG (Normalized Discounted Cumulative Gain)** — a ranking-quality metric that rewards relevant results appearing higher in the list, standard for evaluating product search.
- **pgvector** — a Postgres extension adding a vector column type and ANN indexes, letting semantic search live inside an existing Postgres deployment.
- **Faithfulness / groundedness** — whether an LLM's generated answer is actually supported by the retrieved passages, the core RAG quality metric.

## Going deeper

- Read your engine's own hybrid-search documentation (Elasticsearch's and OpenSearch's hybrid query docs, Meilisearch's and Typesense's vector/hybrid guides) rather than a third-party summary — fusion defaults and available knobs differ by version and are exactly the kind of detail that goes stale fast.
- pgvector's own README/docs are the ground truth for which index type (HNSW vs. IVFFlat) and distance function fit your data size, since the right choice depends on corpus size and update frequency in ways that change across releases.
- If you build or evaluate a RAG feature next, look specifically at retrieval evaluation frameworks built around faithfulness/groundedness rather than reusing search-ranking metrics — the vocabulary and tooling are genuinely different from product-search evaluation.
- Revisit rung 7 (dedicated engines) and rung 9 (indexing pipeline) before any semantic-search project — both sets of operational lessons (choosing the lightest engine, zero-downtime reindexing) apply directly and unchanged to vector indexes.

## Check yourself

1. A user searches "waterproof jacket for hiking" and your catalog has a product titled "Trail Rain Shell" with no shared words. Which rung addresses this, and why won't more BM25 tuning fix it?
2. Why does RRF fuse ranked lists by position instead of by combining BM25 scores and cosine similarities directly?
3. A team says "we added AI search," meaning they now embed every query and document and run pure vector search, dropping BM25 entirely. What's the predictable regression, and why?
4. Your product has both a search box and a new "ask a question about this product" chat feature built on the same embedding pipeline. Why can't you evaluate both with NDCG?
5. A support ticket says "searching for our SKU 'RX-4471B' now returns unrelated items since we launched semantic search." Diagnose the likely cause and the fix.

<details><summary>Answers</summary>

1. Rung 10, semantic/hybrid search. BM25 (and any lexical method) requires shared tokens between query and document; "waterproof jacket for hiking" and "Trail Rain Shell" share none, so no amount of term-frequency or ranking tuning can create a match that isn't lexically there — you need vector search to match on meaning instead of tokens.
2. Because BM25 scores and cosine similarities are different units on different scales that aren't directly comparable or reliably normalizable across queries; naive score-blending is brittle. RRF sidesteps the units problem entirely by using only each document's rank position in each list, which is comparable across any two ranking methods.
3. Exact-match precision regresses — SKUs, model numbers, and proper nouns that used to match perfectly via BM25 now get compared only in fuzzy meaning-space, where an embedding model may rank semantically-similar-but-wrong items above (or push out) the literal exact match. Pure-vector replacement drops the thing BM25 was uniquely good at.
4. Because they have different consumers and different definitions of "good." The search box's output is read by a human, so it's graded on ranking quality metrics like NDCG and CTR — did the right result appear near the top. The chat feature's retrieved passages are read by an LLM to generate an answer, so it's graded on faithfulness — did the generated answer stay true to what was retrieved. A retrieval set can be great for one and poor for the other.
5. Likely cause: semantic search replaced or is out-competing lexical matching for literal identifier strings like a SKU, which embedding models don't represent precisely — the vector for "RX-4471B" ends up near other alphanumeric-looking or semantically-adjacent product text rather than uniquely identifying that one product. Fix: keep or reinstate a lexical (BM25/exact-match) path fused via hybrid/RRF rather than relying on vectors alone, so literal identifiers still get exact-match priority.

</details>

## TL;DR

- Vector/embedding search matches on **meaning**; BM25/lexical search matches on **shared tokens** — they fail in complementary, not overlapping, ways.
- **Hybrid search** runs both and merges results, typically with **RRF (Reciprocal Rank Fusion)**, which fuses by rank position because raw BM25 scores and cosine similarities aren't comparable units.
- ANN algorithms (commonly **HNSW**) make nearest-neighbor vector search fast at scale, at a small, tunable recall cost — available inside Postgres (`pgvector`), Elasticsearch/OpenSearch, Meilisearch, and Typesense before you need a dedicated vector database.
- Escalate to semantic/hybrid for a **named meaning-gap trigger** (paraphrase, natural-language queries, synonym-heavy domain), not as a default "AI search" checkbox — most "search feels bad" complaints are still fixed by rungs 4-8.
- **RAG and product search share machinery, not goals**: product search ranks a list for a human (NDCG, CTR, zero-result rate); RAG retrieves passages for an LLM (faithfulness/groundedness). Don't evaluate one with the other's metrics.
- Keep a lexical path alive even after adding vectors — exact identifiers (SKUs, names, codes) still need BM25-grade precision.
- The actual skill at the top of this ladder is naming which rung a product needs and why, in one sentence, before writing any code.
