# Hybrid Retrieval and Reranking: Two-Stage Precision
> **Dense alone leaves money on the table**: BM25 catches what semantics miss, and a cross-encoder reranker scores candidates far more accurately than the first-pass retriever — combining them is now the production standard.

**Tier:** Intermediate  ·  **Lesson handle:** Upgrade retrieval to hybrid (dense + BM25 fused with RRF), add a cross-encoder reranker, measure the precision lift and its latency cost.

---

## Intuition

Imagine you are trying to find one specific memo in a company archive of 50,000 documents. You have two librarians.

**Librarian A — the semanticist.** She reads for meaning. Ask her for documents about "headcount reduction" and she returns everything about layoffs, downsizing, restructuring, workforce optimization — great. But if you ask for "the Q3 memo with SKU-4471 budget figures," she shrugs. She has never memorized part numbers. She works by feeling, not by exact recall.

**Librarian B — the keyword hunter.** He has a card catalog sorted by exact term frequency. He will find every document that literally contains "SKU-4471" in milliseconds. But ask him something vague like "documents about our strategy for growing in Asia," and he is lost — there is no single exact phrase to index.

The answer is obvious: send both librarians, merge their lists, and then have a third person — an expert reviewer — skim the merged shortlist and sort it by true relevance to your actual need.

That is hybrid retrieval with reranking. Librarian A is your **dense retriever** (bi-encoder + vector index). Librarian B is **BM25** (sparse inverted index). The expert reviewer is the **cross-encoder reranker**. You retrieve a wide net of N candidates cheaply, then rerank down to a precise K expensively.

This two-stage architecture is now the production baseline. Recent benchmarks consistently show it outperforming either retriever alone, and the precision lift — typically 5-15 NDCG points on general corpora, more on lexically hard domains — is large enough to be the difference between a RAG system that fabricates and one that cites accurately.

---

## What's actually happening

### Why dense retrieval alone misses things

A bi-encoder converts a query and a document into fixed-length vectors independently, then measures cosine similarity at query time. The vectors encode *semantic neighborhood* — words and phrases that mean similar things cluster near each other in vector space.

This is powerful, but it creates two classes of failures:

1. **Exact-term misses.** If the query contains a specific identifier — a model number, a person's name, a ticker symbol, a medical code like "ICD-10 E11.65" — the embedding of that string might land near semantically related terms but not near the exact document that *contains* that string verbatim. The embedding model smears meaning; it cannot guarantee retrieval of exact token matches.

2. **Out-of-distribution vocabulary.** Domain-specific jargon, newly coined acronyms, or rare technical terms may not appear meaningfully in the embedding model's training data. Their vectors will be unreliable, and documents that use them will not be returned.

### Why BM25 is still relevant

BM25 (Best Match 25) is a classic sparse retrieval function from the 1990s that scores documents based on term frequency (TF) and inverse document frequency (IDF), with length normalization. It answers a simple question: "How many times do the query terms appear in this document, weighted by how rare they are across the whole corpus?"

BM25 has no understanding of meaning — it cannot know that "car" and "automobile" are related. But it is extremely fast (an inverted index lookup), and for queries containing rare or exact tokens, it often outperforms embedding-based retrieval — including, notably, strong commercial models like `text-embedding-3-large` on financial or legal documents where domain-specific terminology is dense. In 2026 research benchmarks, BM25 outperforms dense retrieval with top-tier commercial embeddings on most metrics when the corpus is terminology-heavy.

### Hybrid search: fusing two ranked lists

The core problem with combining BM25 and dense retrieval is that their scores are incomparable. BM25 returns a float based on term statistics; the dense retriever returns a cosine similarity bounded between -1 and 1 (or 0 and 1 with normalized embeddings). You cannot just add them.

**Reciprocal Rank Fusion (RRF)** solves this elegantly by ignoring raw scores entirely and working only on ranks.

For each document `d`, across `m` retrieval systems:

```
RRF_score(d) = Σ  1 / (k + rank_i(d))
```

where `rank_i(d)` is the position of document `d` in retrieval system `i`'s result list (1-indexed), and `k` is a smoothing constant (conventionally 60, though this is tunable).

If a document appears at rank 1 in BM25 and rank 3 in dense, its score is `1/(60+1) + 1/(60+3)`. If it does not appear in a list at all, it contributes 0 from that system. Documents that rank highly in *both* retrievers get the highest fused scores — RRF rewards agreement.

The value of `k=60` is chosen to dampen the effect of top ranks relative to lower ranks. A smaller `k` amplifies rank differences; a larger `k` makes the function flatter. The original RRF paper (Cormack et al., 2009) showed the formula is remarkably robust to `k` value, which is why it dominates in practice — no calibration needed.

Elasticsearch ships a native `rrf` retriever, OpenSearch supports RRF in its hybrid pipeline, Weaviate uses it as the default fusion for hybrid queries, and Qdrant, Pinecone, and most production vector stores either natively support it or make it easy to implement client-side.

```mermaid
flowchart TD
    Q["User query"] --> D["Dense retrieval: top-N by cosine similarity"]
    Q --> B["BM25 retrieval: top-N by term score"]
    D --> F["Reciprocal Rank Fusion (RRF)"]
    B --> F
    F --> C["Cross-encoder reranks fused candidates"]
    C --> K["Top-K forwarded to prompt"]
```
*Two retrievers run in parallel, RRF fuses their ranked lists on rank alone, then the cross-encoder re-scores the fused candidates for a precise final ranking.*

### The cross-encoder reranker

After hybrid retrieval you have N candidates (typically 20-100). Now you rerank them with a **cross-encoder**.

Unlike a bi-encoder, a cross-encoder concatenates the query and candidate document together and passes both through a single transformer forward pass:

```
input:  [CLS] query [SEP] document [SEP]
output: a single relevance score
```

Because the model sees both texts simultaneously, it can attend to fine-grained token-level interactions — it can notice when a query term appears in a specific syntactic context in the document, or when a document superficially matches the query's vocabulary but actually answers a different question. This joint scoring is fundamentally more powerful than comparing independently computed embeddings.

The cost: you cannot precompute anything. Every (query, document) pair requires a fresh forward pass at inference time. For a corpus of millions of documents this is completely impractical as a first-stage retriever. But for re-scoring 50 candidates? It typically adds 50-200 ms on CPU or under 50 ms on GPU — acceptable for most applications.

The retrieval quality gain is substantial. A typical production pipeline sees NDCG@10 improve by 5-15 points over dense-only retrieval, and on lexically hard datasets like legal, medical, or financial corpora, improvements of 20+ points have been documented.

### Popular reranker options (verify current availability in docs)

**Open-source cross-encoders:**
- `BAAI/bge-reranker-v2-m3` — multilingual, strong on English, widely used as a default
- `jinaai/jina-reranker-v2-base-multilingual` — good multilingual coverage
- `mixedbread-ai/mxbai-rerank-large-v1` — competitive on BEIR benchmarks
- All accessible via `sentence-transformers` or the `rerankers` unified package

**API-based rerankers:**
- **Cohere Rerank 3 / Rerank 3 Nimble** — production-grade, "Nimble" optimized for latency. Pricing per API call; check current Cohere docs.
- **Jina Reranker API** — REST endpoint, competitive performance

**Lightweight CPU options:**
- **FlashRank** — optimized for sub-20 ms CPU reranking of ~50 candidates, low dependency footprint

The `rerankers` Python package (AnswerDotAI) provides a unified API across all of the above and is worth considering to avoid lock-in.

### Query transformations: feeding better inputs to the retriever

Even the best two-stage pipeline is limited by what the retriever actually receives. Query transformation techniques improve the *input* before retrieval:

**Query rewriting.** Pass the raw user question to an LLM with a prompt like: "Rewrite this question to be more specific and suitable for document retrieval." This is especially useful when users write conversational or ambiguous queries.

**Query expansion.** Add related terms or synonyms to the query before BM25 indexing — "cardiovascular disease OR heart disease OR CVD" broadens keyword coverage.

**Multi-query.** Generate several distinct reframings of the original question (e.g., three different ways to ask it), run retrieval for each, deduplicate, and fuse the union. This reduces the risk of missing relevant documents that are phrased in a way the original query does not cover. LangChain's `MultiQueryRetriever` is a ready-made implementation.

**HyDE (Hypothetical Document Embeddings).** Ask an LLM to write a *hypothetical* answer to the query — even a plausible but invented one — then embed that answer and use it as the retrieval vector instead of the query. The intuition is that an answer document lives in a different embedding neighborhood than a question, and you want to retrieve other answer-shaped documents. HyDE works well when the query is short and question-like, but can introduce "knowledge leakage" — the LLM recalls training data and confuses it with retrieval — so use it where you trust the query type.

These techniques compose. A production pipeline might rewrite the query once, then run multi-query with three variants across both BM25 and dense, then RRF the union, then rerank.

---

## The workflow (copy this)

This is a concrete end-to-end procedure. Adapt to your stack as needed.

**Prerequisites:** You completed L05 (vector store + ANN index). You have a corpus chunked and embedded. You have an eval set with queries and relevant document labels (from L08 prep work — borrow a small sample now, even 20-30 labeled queries is enough to see signal).

### Step 1 — Baseline: measure dense-only retrieval

Before touching anything, record your current retrieval quality. Run your eval queries against the existing dense-only index. Compute:

- **Recall@N** — of the N documents you retrieve, what fraction are in the ground-truth relevant set?
- **Precision@K** — of the top-K results you return to the LLM, what fraction are relevant?
- **MRR (Mean Reciprocal Rank)** — average of 1/rank for the first correct result
- **NDCG@K** — normalized discounted cumulative gain, the standard IR metric

Record latency per query (wall-clock). These are your control numbers.

```python
# Pseudocode — adapt to your vector store's API
results = vector_store.query(query_embedding, top_k=50)
precision = evaluate_precision(results[:10], ground_truth)
recall = evaluate_recall(results[:50], ground_truth)
```

### Step 2 — Add a BM25 index over your chunks

If you are using **Elasticsearch** or **OpenSearch**, your text is likely already BM25-indexed — just enable the hybrid query. If you are using a pure vector store, you need a parallel BM25 index:

```python
# Using rank_bm25
from rank_bm25 import BM25Okapi

# At index build time
tokenized_corpus = [chunk.text.lower().split() for chunk in chunks]
bm25 = BM25Okapi(tokenized_corpus)

# At query time
query_tokens = query.lower().split()
bm25_scores = bm25.get_scores(query_tokens)  # array, one score per chunk
bm25_ranked = sorted(enumerate(bm25_scores), key=lambda x: x[1], reverse=True)[:N]
```

For production, prefer a proper search engine (Elasticsearch, OpenSearch, Typesense, or your vector store's built-in BM25 if it has one) over an in-memory BM25 — it handles tokenization, stopwords, and stemming more carefully.

### Step 3 — Implement RRF fusion

```python
def reciprocal_rank_fusion(rankings: list[list[str]], k: int = 60) -> list[str]:
    """
    rankings: list of result lists, each list is doc IDs ordered by rank (best first)
    returns: merged list of doc IDs ordered by fused RRF score
    """
    scores: dict[str, float] = {}
    for result_list in rankings:
        for rank, doc_id in enumerate(result_list, start=1):
            scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank)
    return sorted(scores, key=scores.get, reverse=True)

# Usage
dense_ids  = [doc.id for doc in dense_results]   # top-N from vector store
bm25_ids   = [chunks[i].id for i, _ in bm25_ranked]  # top-N from BM25

fused_ids  = reciprocal_rank_fusion([dense_ids, bm25_ids], k=60)
candidates = [chunk_by_id[doc_id] for doc_id in fused_ids[:N]]
```

### Step 4 — Add the cross-encoder reranker

```python
from sentence_transformers import CrossEncoder

reranker = CrossEncoder("BAAI/bge-reranker-v2-m3")

# pairs: [(query, doc_text), ...] — one pair per candidate
pairs = [(query, candidate.text) for candidate in candidates]

# score returns a numpy array, one score per pair
scores = reranker.predict(pairs)

# sort candidates by reranker score, descending
reranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)
top_k    = [doc for doc, score in reranked[:K]]
```

Or using the unified `rerankers` package:

```python
from rerankers import Reranker

# swap the model string to use Cohere, Jina, FlashRank, etc.
ranker = Reranker("BAAI/bge-reranker-v2-m3", model_type="cross-encoder")
results = ranker.rank(query=query, docs=[c.text for c in candidates])
top_k = [candidates[r.doc_id] for r in results.top_k(K)]
```

### Step 5 — Measure the lift

Re-run your eval set through the full hybrid + reranked pipeline. Record the same metrics (Precision@K, Recall@N, NDCG@K, MRR) and compare to baseline. Also record:

- **Total latency per query**: BM25 lookup + dense lookup + RRF + reranker forward passes
- **Latency breakdown**: what fraction of total latency does the reranker consume?

Build a small table:

| Stage | Precision@10 | Recall@50 | NDCG@10 | P50 latency |
|---|---|---|---|---|
| Dense only | — | — | — | — |
| Dense + BM25 (RRF) | — | — | — | — |
| Dense + BM25 + Reranker | — | — | — | — |

### Step 6 — Tune N and K against your latency budget

N is how many candidates you retrieve (and pass to the reranker). K is how many you forward to the LLM context. The reranker's cost scales linearly with N.

Run a sweep: N ∈ {20, 50, 100} × K ∈ {5, 10, 20}. Plot NDCG@K vs. latency. Find the N that captures most of the recall gain without blowing your budget. For most applications, N=50 and K=10 is the sweet spot — but your corpus and reranker hardware will determine the curve.

---

## Produce the artifact

Fill in this template for your system. This is your deliverable.

```markdown
## Hybrid Retrieval + Reranker: Experiment Report

**Date:**
**Corpus:** [name, size, domain]
**Eval set:** [N queries, how ground truth was labeled]

### Configuration
- Dense retriever: [model name, e.g., text-embedding-3-small]
- BM25 implementation: [rank_bm25 / Elasticsearch / Typesense / ...]
- RRF k value: [default 60, note any tuning]
- Reranker: [model name or API]
- N (candidates passed to reranker):
- K (top results forwarded to LLM):

### Results

| Stage | Precision@K | Recall@N | NDCG@K | P50 latency |
|---|---|---|---|---|
| Dense only | | | | |
| Dense + BM25 (RRF) | | | | |
| Full (hybrid + reranker) | | | | |

### Analysis
- Largest single gain came from: [hybrid fusion / reranking / both roughly equal]
- Query types where BM25 helped most: [e.g., named entities, IDs, jargon]
- Query types where dense retrieval still dominated:
- Reranker latency as % of total query latency:
- Chosen operating point: N=__  K=__  — rationale:

### Query transformations tested
- [ ] Query rewriting (prompt: ...)
- [ ] Multi-query (N variants: ...)
- [ ] HyDE (model used: ...)
- Measured delta from transformations:
```

---

## Pitfalls

**Pitfall 1: Using raw scores instead of ranks for fusion.**
BM25 scores and cosine similarity scores live on completely different scales. If you try to add them directly — even after min-max normalization — you will find that one retriever dominates on queries where it is confident, drowning out the other. RRF sidesteps this entirely by discarding raw scores. Use ranks.

**Pitfall 2: Setting N too small before reranking.**
The reranker can only promote documents that the first-stage retrieved. If the relevant document is not in your N candidates, no amount of reranking rescues it. A common mistake is setting N=10 (the same as K) and then reranking — you have not given the reranker any room to reorder. Start with N at least 3-5× your K. For critical applications, N=50-100 for K=5-10 is reasonable.

**Pitfall 3: Forgetting to deduplicate before reranking.**
Multi-query expansion can return the same document multiple times (once per query variant). If you feed duplicates to the reranker, you waste forward passes and may accidentally promote a document by its count rather than its quality. Deduplicate by document ID before calling the reranker.

**Pitfall 4: Evaluating only end-to-end answer quality.**
If you run your test suite against the final generated answer, a regression in retrieval can be masked by the LLM's ability to improvise. Always measure retrieval metrics (Recall@N, NDCG@K) separately, on labeled queries, before drawing conclusions about your pipeline. A bad retrieval number that coincides with a decent answer score means the model is starting to hallucinate.

**Pitfall 5: Applying HyDE blindly.**
HyDE generates a hypothetical answer using your LLM. If your LLM's training data overlaps with your corpus topic, it may generate a confident answer from memory — and then retrieve documents that match that hallucinated answer rather than the user's actual intent. HyDE works best for question-to-document bridging in knowledge domains where the LLM's training data is not a confound. If you are RAG-ing over proprietary internal documents the model has never seen, HyDE is safer.

**Pitfall 6: Treating the reranker as free.**
A cross-encoder reranker scales linearly with N and with average document length. On CPU with N=50, latency is typically 100-300 ms per query. This is usually fine for a chat interface with a human reading the result, but it blows through latency budgets for high-throughput batch pipelines. For those cases, consider FlashRank, a lighter API reranker, or reducing N aggressively. Always benchmark on your actual hardware.

**Pitfall 7: Over-relying on the default k=60 in RRF.**
k=60 is a well-validated default, but it encodes an assumption: that the top-ranked results from each retriever are roughly equally trustworthy. If you have one retriever that is dramatically stronger on your corpus, or if you want to weight sparse vs. dense differently, you can use **weighted RRF** — multiply each term by a weight `w_i` before summing — or switch to a learned linear combiner. Measure first; the default is usually fine.

**Pitfall 8: Chunking mismatch between BM25 and dense indexes.**
If you have already done chunking experiments (L03) and your chunks use semantic or structural splitting, make sure the BM25 index is built on the *same* chunks as the dense index. It sounds obvious but is easy to get wrong when you are adding BM25 to an existing pipeline — the two indexes must cover the exact same document units or your ID-based fusion will produce incorrect results.

---

## Terms used

**BM25 (Best Match 25)** — A classic sparse retrieval function that scores documents by term frequency, inverse document frequency, and document length normalization. Does not require embeddings; operates on an inverted index of exact tokens.

**Sparse retrieval** — Retrieval based on explicit token-level matching (term frequency, IDF). The representation is "sparse" because most tokens in the vocabulary have zero weight for any given document.

**Dense retrieval** — Retrieval based on vector embeddings of query and document, computed by a neural encoder. Captures semantic similarity but may miss exact-token matches.

**Hybrid search** — Combining sparse and dense retrieval results for a single query, then fusing the ranked lists before returning results.

**Reciprocal Rank Fusion (RRF)** — A rank aggregation algorithm that fuses multiple result lists by summing `1/(k + rank)` for each document across all lists, where k is a smoothing constant (conventionally 60). Works on ranks, not raw scores.

**Bi-encoder** — A neural architecture that encodes query and document independently into embeddings. Enables precomputing document embeddings; fast at retrieval time. Used in the first-stage retriever.

**Cross-encoder** — A neural architecture that takes a (query, document) pair as joint input and outputs a single relevance score. Much more accurate than a bi-encoder at scoring relevance, but cannot precompute and must run a forward pass per candidate at query time.

**Reranker** — A second-stage model (typically a cross-encoder) that re-scores and reorders a shortlist of retrieved candidates. Applied after first-stage retrieval to improve precision.

**Two-stage retrieval** — The pattern of using a fast first-stage retriever to collect N candidates, then a slow but precise second-stage reranker to select K from those N.

**N (candidates)** — The number of documents retrieved in the first stage and passed to the reranker.

**K (top-K)** — The number of documents forwarded to the LLM's context window after reranking.

**Recall@N** — Fraction of ground-truth relevant documents that appear in the top-N retrieved results. Measures first-stage retrieval coverage.

**Precision@K** — Fraction of the top-K returned documents that are actually relevant. Measures final output quality.

**NDCG@K** — Normalized Discounted Cumulative Gain at K. The standard IR metric; penalizes relevant documents appearing later in the ranked list.

**MRR (Mean Reciprocal Rank)** — Average of 1/(rank of first correct result) across queries. Sensitive to whether the top answer is correct.

**Query rewriting** — Using an LLM to rephrase a user query into a form more suitable for document retrieval before sending it to the retriever.

**Multi-query expansion** — Generating multiple distinct versions of a query, running retrieval for each, and taking the union (with deduplication) before reranking.

**HyDE (Hypothetical Document Embeddings)** — Generating a hypothetical answer to the query with an LLM, embedding that answer, and using its embedding as the retrieval vector to bridge the query-document space gap.

**IDF (Inverse Document Frequency)** — A weight that increases for terms that appear in few documents; rewards rare, distinctive terms in BM25 scoring.

**Inverted index** — A data structure that maps each token to the list of documents containing it. The backbone of BM25 and all sparse retrieval.

**FlashRank** — A lightweight Python library for fast CPU-based reranking, designed for low-latency environments.

---

## Going deeper

**Measure before you optimize.** The biggest mistake at this stage is adding complexity without measuring. Implement the baseline measurement from Step 1 before touching anything else. Many pipelines show that most of the precision improvement comes from hybrid fusion alone, and the reranker is additive — others show the opposite. Your corpus decides.

**SPLADE as an alternative to BM25.** SPLADE (Sparse Lexical and Expansion Model) is a learned sparse retrieval model that produces dense-like semantic generalization but in a sparse, inverted-index-compatible format. It closes much of the gap between BM25 and dense retrieval while remaining compatible with standard IR infrastructure. Worth benchmarking if BM25 is your bottleneck.

**ColBERT and late interaction.** ColBERT is a retrieval model that stores per-token embeddings (rather than a single CLS vector) and computes relevance via a MaxSim operation. It achieves cross-encoder-level quality at closer to bi-encoder speed by deferring interaction to index time. Relevant if your reranker latency is unacceptable.

**Contextual chunk enrichment.** If you completed L03 (chunking), you may already be prepending LLM-generated context to chunks. This boosts BM25 specifically by adding semantically rich prose that contains terms a short chunk might otherwise lack.

**The next rung (L07) — Prompt Construction, Grounding, and Citations** — assumes you now have a high-quality top-K from your hybrid + reranked pipeline. The problem shifts from *which documents to retrieve* to *how to assemble them into a prompt* that keeps the LLM grounded, respects a token budget, and produces answers a reader can trace back to sources. Retrieval quality is the ceiling; prompt construction is where you decide how much of that ceiling you actually reach.
