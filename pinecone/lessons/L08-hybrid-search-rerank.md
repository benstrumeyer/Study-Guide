# Hybrid Search, Sparse Vectors, and Reranking
> **From demo to product**: Combine semantic and lexical signals, then rerank candidates so your system handles both "find me something like this" and "find me exactly this term."

**Tier:** Advanced  ·  **Lesson handle:** Take a query set where dense search misses on exact terms, add a sparse signal plus a reranking pass, and show measurably better top results on the keyword-heavy queries versus dense-only.

---

## Intuition

Imagine you run a medical records search. A doctor types `"SGLT2 inhibitor contraindicated in eGFR < 30"`. Your dense embedding model — trained on billions of words of general text — sees that sentence and projects it somewhere near "kidney medication caution." That's not bad. But it will also surface documents about ACE inhibitors, diuretics, and general nephrology, because those concepts are semantically neighboring. What the doctor actually wants is a document that contains the literal string "SGLT2" and a numeric threshold around 30. Dense search is brilliant at meaning; it is terrible at exact terms.

This is not a pathological edge case. It is the everyday reality of technical, legal, medical, financial, and product-catalog search. Acronyms, model numbers, drug names, legal citations, SKUs, ticker symbols — these are the vocabulary of real enterprise search, and embedding models routinely smear them into neighboring concepts. The solution is not to abandon semantic search; it is to run both signals at once.

Think of it as a two-channel microphone. One channel (dense) picks up tone and melody — the meaning. The other channel (sparse) picks up the sharp consonants — the exact words. Mixed together you get a recording that neither channel alone could produce. In search terms: sparse vectors give you BM25-style keyword recall; dense vectors give you conceptual recall; hybrid search gives you both.

Then, on top of that mix, you add a reranker — a second-stage model that reads the actual query and each candidate document together and scores how well they match. The reranker is expensive (it cannot run over millions of documents), but it is far more accurate than any first-stage retriever because it actually reads both texts in context. The architecture is therefore a funnel: retrieval casts a wide net (top 100–200 candidates), reranking refines it to the 10 you actually show the user.

---

## What's actually happening

### Sparse vectors: what they are

A dense vector is a fixed-length array of, say, 1536 floats, where every dimension encodes some latent feature. A **sparse vector** is a dictionary of `{token_id: weight}` pairs where only the tokens that appear in the text get nonzero entries. For a vocabulary of 50,000 tokens, a document about kidney disease might have only 80 nonzero entries — hence "sparse."

Traditional BM25 computes weights from term frequency (TF) and inverse document frequency (IDF): common words get low weight, rare words in a matching document get high weight. Pinecone's hosted sparse model — **`pinecone-sparse-english-v0`** — goes further. Built on the DeepImpact architecture, it uses a transformer to estimate each token's contextual importance, so "SGLT2" in a nephrology passage gets a high weight even if the model has seen SGLT2 rarely. Compared to classical BM25, Pinecone's own benchmarks report significant NDCG@10 gains on TREC datasets (check current docs for exact figures, as benchmarks are updated). At query time, sparse retrieval scores a document by summing the weights of every query token that appears in the document — a dot product over the nonzero intersection of two sparse vectors.

### The hybrid index constraint

Pinecone enforces one hard rule: **a hybrid (sparse-dense) index must use the `dotproduct` distance metric.** This is not arbitrary. The dot product is the operation that makes sparse-dense combination well-defined — both signals reduce to a dot product, and you can add them together in a single number. Cosine similarity cannot be combined with sparse scores in a principled way without additional normalization.

When you upsert a vector into a hybrid index, you provide both a `values` list (dense) and a `sparse_values` object containing `indices` and `values` arrays (sparse). When you query, you provide both a dense `vector` and a `sparse_vector`. Pinecone then computes the combined score:

```
score = alpha * dense_dot_product + (1 - alpha) * sparse_dot_product
```

The `alpha` parameter is not a Pinecone API parameter — it is a client-side operation you implement by scaling the vector values before sending the query. You multiply the dense vector by `alpha` and the sparse values by `(1 - alpha)`. This convex combination lets you tune the balance between semantic and lexical signals per query.

### Pinecone Inference: hosted models so you don't run your own

Pinecone's **integrated inference** service lets you generate dense embeddings, sparse embeddings, and reranking scores through the same Pinecone API key, with models running on Pinecone's infrastructure. This removes the operational burden of hosting your own embedding server and reranker. The relevant inference calls are:

- `pc.inference.embed(model="...", inputs=[...], parameters={...})` — generates dense or sparse embeddings
- `pc.inference.rerank(model="...", query="...", documents=[...], ...)` — reranks a list of documents against a query

Available models include Pinecone's own `pinecone-sparse-english-v0` for sparse, several dense embedding models, and rerankers including `pinecone-rerank-v0`, `cohere-rerank-3.5`, and `bge-reranker-v2-m3`. Check the current docs for the full model catalog and any additions, since the list expands over time.

### Reranking: the cross-encoder second stage

A **cross-encoder** takes a (query, document) pair as a single concatenated input and outputs a relevance score. Unlike a bi-encoder (which embeds query and document separately and compares the embeddings), the cross-encoder sees both texts jointly, so it can detect subtle relevance signals like negation, entity co-reference, and numerical range agreement. The cost is that cross-encoders are O(n) in the candidate set — you cannot run them over millions of documents. The practical ceiling is typically 100–500 candidates.

The two-stage architecture therefore looks like:

```
Full index (millions of docs)
        ↓  sparse-dense hybrid retrieval → top 100–200 candidates
        ↓  cross-encoder reranker        → top 5–20 results shown to user
```

The reranker is a precision layer. It does not change recall (whatever the first stage missed is gone), but it dramatically improves the ranking of what the first stage found.

### Reciprocal Rank Fusion (RRF)

An alternative to the convex combination (alpha weighting) is **Reciprocal Rank Fusion**. RRF fuses two ranked lists by summing `1 / (k + rank)` for each document across both lists, where k is a smoothing constant (commonly 60). RRF is attractive because it operates on ranks, not raw scores, so you never have to worry about sparse and dense scores being on different scales. The downside is that you need both retrieval passes to complete before fusing — it is slightly more complex to implement than the convex combination. Both approaches are valid; the convex combination with alpha is simpler and tunable per-query, while RRF is more robust to score-scale drift.

---

## The workflow (copy this)

**Prerequisites:** You have a Pinecone account, a project, and the Python SDK installed (`pip install pinecone`). You completed L07 and understand top-k, recall, and evaluation harnesses.

### Step 1 — Create a hybrid (sparse-dense) index

```python
from pinecone import Pinecone, ServerlessSpec

pc = Pinecone(api_key="YOUR_API_KEY")

pc.create_index(
    name="hybrid-search-demo",
    dimension=1536,          # must match your dense embedding model
    metric="dotproduct",     # required for hybrid — no exceptions
    spec=ServerlessSpec(cloud="aws", region="us-east-1")
)

index = pc.Index("hybrid-search-demo")
```

**Why dotproduct is mandatory:** sparse and dense scores are both dot products; summing them only makes mathematical sense under this metric.

### Step 2 — Encode your corpus with both dense and sparse embeddings

```python
texts = [
    "SGLT2 inhibitors are contraindicated when eGFR falls below 30 mL/min.",
    "ACE inhibitors reduce blood pressure by blocking angiotensin conversion.",
    "eGFR measurement guidelines for chronic kidney disease staging.",
    "Metformin dosing adjustment in renal impairment.",
    "SGLT2 inhibitor cardiovascular benefits in heart failure patients.",
]

# Dense embeddings via Pinecone Inference
dense_response = pc.inference.embed(
    model="multilingual-e5-large",   # check current docs for available dense models
    inputs=texts,
    parameters={"input_type": "passage", "truncate": "END"}
)
dense_vectors = [item["values"] for item in dense_response]

# Sparse embeddings via Pinecone Inference
sparse_response = pc.inference.embed(
    model="pinecone-sparse-english-v0",
    inputs=texts,
    parameters={"input_type": "passage", "truncate": "END"}
)
sparse_vectors = [item for item in sparse_response]
```

### Step 3 — Upsert sparse-dense records

```python
records = []
for i, (text, dense, sparse) in enumerate(zip(texts, dense_vectors, sparse_vectors)):
    records.append({
        "id": f"doc-{i}",
        "values": dense,                          # dense float list
        "sparse_values": {
            "indices": sparse["sparse_indices"],  # list of int token IDs
            "values":  sparse["sparse_values"],   # list of float weights
        },
        "metadata": {"text": text, "source": "medical-guidelines"}
    })

index.upsert(vectors=records, namespace="medical")
```

### Step 4 — Build the alpha-weighting helper

```python
def scale_for_hybrid(dense_vec, sparse_indices, sparse_values, alpha: float):
    """
    Apply convex combination weighting before the query.
    alpha=1.0  → pure dense
    alpha=0.0  → pure sparse
    alpha=0.5  → equal weight
    """
    scaled_dense   = [v * alpha          for v in dense_vec]
    scaled_sparse  = [v * (1.0 - alpha)  for v in sparse_values]
    return scaled_dense, {"indices": sparse_indices, "values": scaled_sparse}
```

### Step 5 — Run a hybrid query

```python
query = "SGLT2 inhibitor kidney function threshold"
alpha = 0.5   # start here; tune based on your query type

# Encode the query (same models as passage encoding, but input_type="query")
q_dense = pc.inference.embed(
    model="multilingual-e5-large",
    inputs=[query],
    parameters={"input_type": "query", "truncate": "END"}
)[0]["values"]

q_sparse = pc.inference.embed(
    model="pinecone-sparse-english-v0",
    inputs=[query],
    parameters={"input_type": "query", "truncate": "END"}
)[0]

scaled_dense, scaled_sparse = scale_for_hybrid(
    q_dense,
    q_sparse["sparse_indices"],
    q_sparse["sparse_values"],
    alpha=alpha
)

results = index.query(
    namespace="medical",
    vector=scaled_dense,
    sparse_vector=scaled_sparse,
    top_k=20,               # retrieve more than you'll show — reranker will prune
    include_metadata=True
)

candidates = [
    {"id": m["id"], "text": m["metadata"]["text"]}
    for m in results["matches"]
]
print("Before reranking:", [c["text"][:60] for c in candidates])
```

### Step 6 — Rerank the candidates

```python
rerank_response = pc.inference.rerank(
    model="pinecone-rerank-v0",          # or "cohere-rerank-3.5", "bge-reranker-v2-m3"
    query=query,
    documents=[c["text"] for c in candidates],
    top_n=5,                             # return only the top 5 after reranking
    return_documents=True
)

print("\nAfter reranking (top 5):")
for item in rerank_response.data:
    print(f"  [{item.score:.4f}] {item.document['text'][:80]}")
```

### Step 7 — Compare dense-only vs hybrid+rerank

Build a small test set: 10 queries where the answer contains an exact term (drug name, acronym, number). Run each query three ways: (a) dense-only, (b) hybrid, (c) hybrid + rerank. Record whether the correct document appears in top-3. The shift in hit rate from (a) to (c) is your measurable improvement — the artifact this lesson asks you to produce.

---

## Produce the artifact

Create `hybrid_eval.py` that runs the three-way comparison below. Fill in the `CORPUS` and `QUERY_SET` with real data from your domain (medical, legal, product catalog — wherever exact terms matter most).

```python
# hybrid_eval.py
# Demonstrates the lift from dense-only → hybrid → hybrid+rerank
# on a keyword-heavy query set.

import os
from pinecone import Pinecone, ServerlessSpec

pc = Pinecone(api_key=os.environ["PINECONE_API_KEY"])

# ── Configuration ─────────────────────────────────────────────────────────────
INDEX_NAME   = "hybrid-eval-demo"
NAMESPACE    = "eval"
DENSE_MODEL  = "multilingual-e5-large"   # verify against current Pinecone docs
SPARSE_MODEL = "pinecone-sparse-english-v0"
RERANK_MODEL = "pinecone-rerank-v0"
DIMENSION    = 1024   # match DENSE_MODEL — check current docs
ALPHA        = 0.5

CORPUS = [
    # Fill in 20–50 documents from your domain.
    # Include documents that contain specific acronyms, codes, or exact terms.
    {"id": "d1", "text": "SGLT2 inhibitors are contraindicated when eGFR falls below 30 mL/min."},
    {"id": "d2", "text": "ACE inhibitors reduce blood pressure by blocking angiotensin conversion enzyme."},
    {"id": "d3", "text": "Metformin should be dose-adjusted when creatinine clearance is below 45."},
    # ... add more
]

QUERY_SET = [
    # Each entry: query string + the document ID that is the correct answer.
    {"query": "SGLT2 contraindication eGFR threshold", "correct_id": "d1"},
    {"query": "metformin renal dose adjustment creatinine",  "correct_id": "d3"},
    # ... add more keyword-heavy queries
]

# ── Index setup (idempotent) ───────────────────────────────────────────────────
if INDEX_NAME not in [i.name for i in pc.list_indexes()]:
    pc.create_index(
        name=INDEX_NAME,
        dimension=DIMENSION,
        metric="dotproduct",
        spec=ServerlessSpec(cloud="aws", region="us-east-1")
    )

index = pc.Index(INDEX_NAME)

# ── Encode and upsert corpus ───────────────────────────────────────────────────
corpus_texts = [d["text"] for d in CORPUS]
corpus_ids   = [d["id"]   for d in CORPUS]

dense_embs  = pc.inference.embed(
    model=DENSE_MODEL,
    inputs=corpus_texts,
    parameters={"input_type": "passage", "truncate": "END"}
)
sparse_embs = pc.inference.embed(
    model=SPARSE_MODEL,
    inputs=corpus_texts,
    parameters={"input_type": "passage", "truncate": "END"}
)

records = []
for doc_id, text, de, se in zip(corpus_ids, corpus_texts, dense_embs, sparse_embs):
    records.append({
        "id": doc_id,
        "values": de["values"],
        "sparse_values": {"indices": se["sparse_indices"], "values": se["sparse_values"]},
        "metadata": {"text": text}
    })
index.upsert(vectors=records, namespace=NAMESPACE)

# ── Helper ─────────────────────────────────────────────────────────────────────
def scale_hybrid(dense_vec, sparse_indices, sparse_values, alpha):
    return (
        [v * alpha         for v in dense_vec],
        {"indices": sparse_indices, "values": [v * (1 - alpha) for v in sparse_values]}
    )

def hit_at_3(matches, correct_id):
    ids = [m["id"] for m in matches[:3]]
    return correct_id in ids

# ── Evaluate three strategies ──────────────────────────────────────────────────
results = {"dense_only": [], "hybrid": [], "hybrid_rerank": []}

for item in QUERY_SET:
    q = item["query"]
    cid = item["correct_id"]

    # Encode query
    qd = pc.inference.embed(DENSE_MODEL, [q], {"input_type": "query", "truncate": "END"})[0]["values"]
    qs = pc.inference.embed(SPARSE_MODEL, [q], {"input_type": "query", "truncate": "END"})[0]

    # (a) Dense only
    r_dense = index.query(namespace=NAMESPACE, vector=qd, top_k=20, include_metadata=True)
    results["dense_only"].append(hit_at_3(r_dense["matches"], cid))

    # (b) Hybrid
    sd, ss = scale_hybrid(qd, qs["sparse_indices"], qs["sparse_values"], ALPHA)
    r_hybrid = index.query(namespace=NAMESPACE, vector=sd, sparse_vector=ss, top_k=20, include_metadata=True)
    results["hybrid"].append(hit_at_3(r_hybrid["matches"], cid))

    # (c) Hybrid + rerank
    candidates = [m["metadata"]["text"] for m in r_hybrid["matches"]]
    rr = pc.inference.rerank(
        model=RERANK_MODEL, query=q, documents=candidates, top_n=5, return_documents=True
    )
    # Map reranked positions back to IDs for hit@3 check
    reranked_ids = []
    for ritem in rr.data:
        orig_idx = ritem.index  # position in the candidates list
        reranked_ids.append(r_hybrid["matches"][orig_idx]["id"])
    results["hybrid_rerank"].append(cid in reranked_ids[:3])

# ── Report ─────────────────────────────────────────────────────────────────────
for strategy, hits in results.items():
    pct = sum(hits) / len(hits) * 100
    print(f"{strategy:20s}: {pct:.1f}% hit@3  ({sum(hits)}/{len(hits)})")
```

When you run this against a query set rich in exact terms, you should see a clear step-up from dense-only to hybrid, and another step-up from hybrid to hybrid+rerank. Document those numbers — they are your proof that the architecture earns its complexity.

---

## Pitfalls

### 1. Creating the index with cosine or euclidean metric

**Symptom:** You attempt to upsert records with `sparse_values` and get an error, or sparse values are silently ignored.

**Fix:** Hybrid indexes must use `metric="dotproduct"`. There is no workaround. If you already created the index with a different metric, you must delete and recreate it.

---

### 2. Using `input_type="passage"` for queries (or vice versa)

**Symptom:** Relevance is lower than expected even with hybrid enabled.

**Fix:** Many embedding models are trained with asymmetric encoding — passages and queries go through slightly different transformations. Always pass `input_type="query"` when encoding the user's search string and `input_type="passage"` when encoding corpus documents. The sparse model also distinguishes these modes.

---

### 3. Alpha = 1.0 "to test dense only" on a hybrid index

**Symptom:** You set `alpha=1.0` expecting pure dense behavior, but your scaled sparse vector still has structure because you forgot to zero it out entirely.

**Fix:** When `alpha=1.0`, the sparse values multiply by `0.0`, which correctly zeroes them. This actually works — but be aware that sending a sparse vector of all zeros is not the same as omitting it. If you want a clean dense-only baseline, query a dense-only index rather than tweaking alpha.

---

### 4. Sending the full corpus to the reranker

**Symptom:** Reranking calls time out or cost more than expected.

**Fix:** The reranker is a precision layer, not a retrieval layer. Always retrieve a large-ish candidate set first (top 50–200), then rerank only those candidates. Never pass thousands of documents to the reranker — it is O(n) and intended for shortlists.

---

### 5. Forgetting to check `return_documents=True` and then indexing into the response

**Symptom:** `ritem.document` is `None` even though you see a score.

**Fix:** The reranker returns scores by default but only includes the document text if you set `return_documents=True`. When you need to display or further process the text, always include this flag.

---

### 6. Not normalizing scores before the convex combination

**Symptom:** Even with `alpha=0.5`, one signal dominates because the raw scores are on different scales.

**Detail:** With `dotproduct` and well-trained models, dense scores typically range roughly 0–1 for normalized vectors and sparse scores can range higher or lower depending on document length and vocabulary. The convex combination (`alpha * dense + (1-alpha) * sparse`) is implemented by scaling the vector values themselves — so Pinecone computes the dot products independently and the scale of your pre-scaled vectors determines the effective weighting. If you observe that sparse always swamps dense even at `alpha=0.7`, try normalizing your dense vectors to unit length before scaling, or inspect the raw score magnitudes.

---

### 7. Evaluating only on semantic queries

**Symptom:** You measure hit@3 and see no improvement from adding sparse, so you conclude hybrid isn't worth the complexity.

**Fix:** Hybrid search's value only shows on **keyword-heavy queries** — exact terms, acronyms, codes, rare nouns. If your test set is all paraphrase-style queries ("tell me about kidney function"), dense alone will win. Build your evaluation set deliberately to include queries where exact matching matters.

---

### 8. Misreading reranker indices after filtering

**Symptom:** After calling `pc.inference.rerank(...)`, you use `ritem.index` to look up the original document ID, but the index is off by one or pointing to the wrong document.

**Fix:** The `index` field in the reranker response refers to the position of the document in the `documents` list you passed in — zero-based. Make sure the order of `candidates` you pass to the reranker matches the order of `r_hybrid["matches"]` exactly. If you filter or sort candidates before reranking, rebuild the mapping explicitly.

---

## Terms used

**Sparse vector** — A vector representation where most dimensions are zero, stored as a dictionary of `{token_id: weight}` pairs. Enables exact keyword matching within the vector database framework.

**Dense vector** — A fixed-length array of floats where every dimension carries a learned feature. Encodes semantic meaning but not precise token presence.

**BM25** — Best Match 25. A classic information-retrieval ranking function that weights terms by their frequency in a document relative to their frequency across the entire corpus. The conceptual ancestor of sparse retrieval.

**`pinecone-sparse-english-v0`** — Pinecone's hosted sparse embedding model, built on the DeepImpact architecture. Uses a transformer to estimate contextual token importance rather than raw term frequency.

**Hybrid index** — A Pinecone index that stores both dense and sparse values per record and scores queries using a combination of both signals. Requires `metric="dotproduct"`.

**Alpha (α)** — A weighting parameter in the convex combination `alpha * dense_score + (1 - alpha) * sparse_score`. Implemented client-side by scaling vector values before the query. `alpha=1.0` is pure dense; `alpha=0.0` is pure sparse.

**Convex combination** — A weighted average of two signals where the weights are non-negative and sum to 1. Used to blend dense and sparse scores in hybrid search.

**Reciprocal Rank Fusion (RRF)** — A rank-fusion algorithm that combines multiple ranked lists by summing `1 / (k + rank)` across lists. Scale-invariant alternative to the convex combination.

**Reranking** — A second retrieval stage where a cross-encoder model reads the (query, document) pair jointly and produces a refined relevance score. Operates on a shortlist (top 50–200) rather than the full index.

**Cross-encoder** — A neural architecture that takes a (query, document) pair concatenated into a single input and outputs a single relevance score. More accurate than bi-encoders (which embed separately) but far slower.

**Bi-encoder** — An architecture that encodes the query and document independently into vectors and scores them by similarity. Used for first-stage retrieval at scale.

**Integrated inference** — Pinecone's hosted service that provides embedding and reranking models through the same API key and infrastructure as the database, accessed via `pc.inference.embed(...)` and `pc.inference.rerank(...)`.

**`pinecone-rerank-v0`** — Pinecone's first-party reranking model, accessible through integrated inference.

**NDCG@10** — Normalized Discounted Cumulative Gain at rank 10. A standard information-retrieval metric that rewards correct answers appearing earlier in the ranking.

**Hit@k** — The fraction of queries for which the correct answer appears in the top-k results. A simpler evaluation metric than NDCG; good for quick diagnostic comparisons.

**DeepImpact** — The neural architecture underlying `pinecone-sparse-english-v0`. Assigns contextually-informed weights to tokens at index time, so query-time sparse retrieval requires no inference — just tokenization and lookup.

**First-stage retrieval** — The initial retrieval pass over the full index, optimized for recall. Returns a large candidate set cheaply.

**Second-stage retrieval (reranking)** — A precision-focused pass over a shortlist returned by first-stage retrieval. Expensive per document but highly accurate.

---

## Going deeper

**Reciprocal Rank Fusion in practice:** The [Pinecone cascading retrieval blog post](https://www.pinecone.io/blog/cascading-retrieval/) walks through RRF as an alternative fusion strategy with concrete tradeoffs versus convex combination — worth reading once you have alpha tuning working.

**Model selection for reranking:** `pinecone-rerank-v0`, `cohere-rerank-3.5`, and `bge-reranker-v2-m3` have different latency/accuracy profiles. Check the [current inference docs](https://docs.pinecone.io/guides/inference/rerank) for updated benchmarks before committing to a model in production.

**Building a real evaluation harness:** L07 introduced offline evaluation and NDCG; revisit those techniques and apply them here. A hybrid+rerank system with no evaluation harness is not production-grade — you are flying blind on every tuning decision.

**Bridge to L09 — Freshness, Updates at Scale, and Cost Control:** Now that your retrieval pipeline is accurate, you need it to stay accurate as your corpus changes. L09 covers continuous upserts, deletes, and the cost structure of a live hybrid index — treating storage, write amplification, and read costs as first-class engineering constraints rather than billing surprises.
