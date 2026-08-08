# Vector Stores and Indexing: Fast Nearest-Neighbor at Scale
> **The approximation bargain**: at scale you trade a small slice of recall for orders-of-magnitude faster search — and every knob you turn is a point on that curve.

**Tier:** Intermediate  ·  **Lesson handle:** Move your pipeline onto a real vector store with an ANN index plus metadata filtering. Tune the index knobs to hit a target recall, measure the recall-vs-latency curve as you sweep them, and write a paragraph justifying your store choice against the Postgres-vs-dedicated decision for your scale.

---

## Intuition

Picture a library with a million books. You want the five books most similar to the one in your hand. The naïve approach: pull every book off the shelf, compare it to yours, rank them, return the top five. At a hundred books this is fine. At a million it is painfully slow. At a billion it is simply impossible.

Librarians solved this centuries ago. They organized books into sections — history, science, fiction — and within each section into sub-shelves. When you arrive with a book, a good librarian does not check every shelf. She glances at your book, says "that looks like early-twentieth-century European history," walks you to that wing, and only then scans the nearby shelves in detail. She might miss the single most similar book in the whole library if it was mis-shelved in another wing — but she will find you something excellent in a fraction of the time, and in practice the difference is invisible.

That is approximate nearest-neighbor search. The "wings" are index clusters or graph layers. The "glance" is a coarse routing step. The knobs you control decide how many nearby shelves the librarian checks before stopping — more shelves means higher confidence you have the best match, but also more time on her feet.

A vector store is the infrastructure that implements this idea in software: it holds your embedded chunks, maintains the index structure, handles persistence and updates, and exposes a query API that lets you say "give me the top-K most similar vectors to this query vector, but only among chunks tagged `source=legal-docs`."

---

## What's actually happening

### Exact vs. approximate search

Given a query vector **q** and a corpus of **N** vectors, exact nearest-neighbor (ENN) search computes the distance from **q** to every vector in the corpus and returns the true top-K. This is O(N · d) where d is dimensionality. At N = 10 million and d = 1536, that is roughly 15 billion floating-point operations per query — before batching or hardware acceleration.

Approximate nearest-neighbor (ANN) search accepts a small probability of missing the true top-K in exchange for sub-linear query time. The quality of the approximation is measured as **recall@K**: what fraction of the true top-K did the ANN search actually return? A system with recall@10 = 0.95 returns 9–10 of the real top-10 neighbors on average. For RAG this is almost always good enough — a missed neighbor rarely changes the answer, and the latency savings are enormous.

### The two dominant index families

#### HNSW — Hierarchical Navigable Small World

HNSW builds a multi-layer graph over your vectors. The top layers are sparse and span the whole space; the bottom layer is dense and contains all vectors. At query time the algorithm enters at the top, greedily walks toward the query using the few long-range links available there, then descends to progressively denser layers, refining its estimate at each step until it reaches the bottom and does a final local beam search.

The graph structure means you only evaluate a logarithmic number of nodes, not all N. HNSW is the default choice for most production RAG systems because it delivers excellent recall at low latency, supports incremental insertion of new vectors without a full rebuild, and fits entirely in memory for fast random access.

```mermaid
flowchart TD
    A["Query vector arrives"] --> B["Enter at top layer<br/>(sparse, long-range links)"]
    B --> C{"Closer neighbor<br/>found in this layer?"}
    C -->|Yes| B
    C -->|No| D{"At bottom layer?"}
    D -->|No| E["Descend to next denser layer"]
    E --> C
    D -->|Yes| F["Beam search with ef<br/>candidates in bottom layer"]
    F --> G["Return top-K nearest neighbors"]
```
*HNSW query traversal: greedy routing through sparse upper layers, then a wider beam search once the walk reaches the dense bottom layer.*

**Build-time knobs:**

- **M** — the maximum number of bidirectional edges each node maintains in the graph. A higher M (say 32 or 48 instead of the typical default of 16) increases graph connectivity, which raises recall and makes the index more robust, but also increases memory usage (roughly proportional to M) and slows index construction. For high-dimensional embeddings (1024+ dims) or when you need high recall (> 0.95), lean toward larger M. For lower-dimensional embeddings or memory-constrained deployments, a smaller M is fine.

- **efConstruction** — the size of the dynamic candidate list used while inserting each node. A higher efConstruction means the builder explores more neighbors when wiring up edges, producing a higher-quality graph, at the cost of longer build time. This parameter does not affect query latency or memory; it only affects index quality. Typical values range from 64 to 400; most practitioners default to 128–200.

**Query-time knob:**

- **ef (also called efSearch or ef_search depending on the library)** — the size of the candidate list maintained during the bottom-layer beam search. This is the primary recall/latency lever you pull at runtime. Larger ef: more candidates examined, higher recall, higher latency. Smaller ef: fewer candidates, lower recall, lower latency. Critically, ef can be changed per-query without rebuilding the index, making it safe to expose as a tunable parameter in your application.

The practical intuition: **M and efConstruction control the quality of the highway you build. ef controls how carefully you drive on it at query time.**

#### IVF — Inverted File Index

IVF takes a different approach. At build time it runs k-means clustering over your corpus to produce `nlist` centroids, then assigns each vector to its nearest centroid. At query time it computes the distance from the query to all centroids (cheap — only `nlist` comparisons), picks the closest `nprobe` centroids, and does brute-force search only within those clusters.

This reduces the per-query work from O(N) to roughly O(N / nlist × nprobe). The approximation loss comes from vectors that genuinely belong near the query but were assigned to a centroid that was not among the `nprobe` closest — a "border effect" that worsens as nprobe decreases.

**IVF knobs:**

- **nlist** — number of clusters. A standard heuristic is `sqrt(N)` for moderate N, though practitioners often use higher values. More clusters = finer partitioning = faster search per probe, but also worse border behavior for a fixed nprobe. Build time grows with nlist.

- **nprobe** — number of clusters to search at query time. This is the runtime recall/latency lever, analogous to efSearch in HNSW. A common starting point: nprobe = nlist / 10. Like efSearch, you can tune nprobe without rebuilding.

IVF has one significant advantage over HNSW for very large corpora: it is naturally amenable to product quantization (IVF-PQ) and other compression schemes that dramatically reduce memory by storing compressed approximations of the vectors rather than the full floats. This makes IVF-PQ the index of choice when you have hundreds of millions to billions of vectors and memory is the binding constraint. The tradeoff is a meaningful hit to recall compared to full-precision HNSW.

**When to choose which:**
- Tens of millions of vectors, memory available, incremental inserts needed → HNSW
- Hundreds of millions to billions of vectors, memory is the constraint → IVF-PQ
- Prototyping or corpus under ~100K → flat (brute-force) is perfectly acceptable and removes approximation error entirely

### The recall-vs-latency curve

Neither efSearch nor nprobe is a single right answer — they define a curve. As you increase either parameter, recall rises steeply at first and then flattens (diminishing returns), while latency rises roughly linearly throughout. The skilled practitioner does not pick a default and forget about it. They sweep the parameter, measure both recall and p99 latency at each point, plot the curve, and pick the operating point that satisfies their application's SLA.

A reasonable target for most RAG applications is recall@10 ≥ 0.90 at p99 latency ≤ 50 ms for a single-node deployment. Whether you can hit both simultaneously depends on your corpus size, index quality, and hardware. The only way to know is to measure.

### Metadata filtering and the filtered-ANN problem

Real applications rarely want the globally nearest neighbors. They want the nearest neighbors within a constrained subset: chunks tagged with a particular document ID, date range, user ID, or permission group. This is the filtered-ANN problem, and it is harder than it looks.

**Post-filtering** (the naïve approach): run ANN search to get top-K candidates, then discard any that fail the metadata predicate. This works when the filter is not very selective — if 80% of vectors pass the filter, you only need to retrieve K / 0.8 candidates to expect K survivors. But if the filter is highly selective (say, only 1% of vectors match), you would need to retrieve 100× K candidates, which collapses back toward brute-force and may still miss relevant results if your beam is not wide enough.

**Pre-filtering**: evaluate the metadata predicate first to get a candidate set, then do ANN search only within that set. This is fast when the filtered subset is large enough to support efficient ANN (a few thousand vectors or more). When the filtered subset is tiny (hundreds of vectors), brute-force over the subset is usually the right call.

**Integrated filtering** (what modern dedicated stores do): engines like Qdrant implement a filterable HNSW where the graph traversal itself is aware of the filter predicate and skips non-matching nodes. Weaviate's ACORN algorithm uses a similar expanded-neighborhood strategy. This approach avoids the over-retrieval problem of post-filtering and the subset-size sensitivity of pre-filtering, at the cost of implementation complexity. When you are choosing a vector store, the quality of its integrated filtering implementation is often more important than its peak unfiltered QPS benchmark.

The key mental model: **metadata filters and ANN search interact — designing your metadata schema and choosing a store that handles filtering well are part of the same decision.**

### Persistence, updates, and re-indexing

Unlike a relational database table, an HNSW index is an in-memory graph structure. How that graph is persisted and updated matters enormously in production.

**Persistence**: most dedicated stores (Qdrant, Weaviate, Milvus) write-ahead-log every insertion and periodically snapshot the index to disk, so a restart does not require a full rebuild. pgvector stores the index as a Postgres relation, benefiting from Postgres's WAL by default.

**Incremental inserts**: HNSW supports inserting new vectors without a full rebuild — the new node is wired into the existing graph. Quality degrades very slowly over time as the graph accumulates suboptimal edges from insertions; periodic re-indexing (a full graph rebuild from current data) restores quality. How often you need to re-index depends on your insert rate and quality requirements — for most RAG corpora that grow slowly, monthly re-indexing is more than sufficient.

**IVF and re-indexing**: IVF centroids are computed once at build time. If your corpus distribution shifts significantly (e.g., you add a whole new domain of documents), the old centroids may no longer partition the space well, and recall silently degrades. IVF corpora should be re-indexed whenever the distribution changes materially.

**Deletes**: soft-delete (mark-and-skip) is typical. True deletion from an HNSW graph is expensive because it requires rewiring neighbors; most engines defer physical deletion to the next compaction or re-index cycle.

### Sizing from thousands to billions

| Corpus size | Practical approach |
|---|---|
| < 100K vectors | Flat (exact) search; any store works including in-memory libraries |
| 100K – 10M | HNSW in a single node; pgvector or Qdrant/Weaviate single-instance |
| 10M – 100M | Dedicated engine with HNSW and NVMe-backed memory; Qdrant, Weaviate, or Milvus |
| 100M – 1B+ | IVF-PQ or disk-resident HNSW; Milvus distributed, Pinecone serverless, or Weaviate scaled cluster |

These are rough orders of magnitude. Always benchmark on your actual data — dimensionality, distribution, and query patterns all shift the numbers.

---

## The workflow (copy this)

This workflow assumes you have a working pipeline from L02 (embed + store + query) and want to move it onto a real ANN index and measure what you get.

**1. Instrument your baseline.**
Before touching the index, establish a ground truth. Take a sample of 500–1000 query vectors from your workload. For each query, compute the true top-10 neighbors using brute-force (exact) search. Record these as your gold set. This is your recall denominator.

```python
# pseudocode — adapt to your embedding library
from numpy.linalg import norm
import numpy as np

def brute_force_top_k(query_vec, all_vecs, k=10):
    # cosine similarity: dot product of normalized vectors
    norms = norm(all_vecs, axis=1, keepdims=True)
    normed = all_vecs / norms
    q = query_vec / norm(query_vec)
    sims = normed @ q
    return np.argsort(sims)[::-1][:k]
```

**2. Build an HNSW index with sensible defaults.**
Use your chosen store (see Step 5 for the choice; Qdrant is used here as an example).

```python
from qdrant_client import QdrantClient
from qdrant_client.models import (
    Distance, VectorParams, HnswConfigDiff, OptimizersConfigDiff
)

client = QdrantClient(url="http://localhost:6333")

client.recreate_collection(
    collection_name="my_rag_corpus",
    vectors_config=VectorParams(
        size=1536,          # match your embedding model's output dim
        distance=Distance.COSINE,
    ),
    hnsw_config=HnswConfigDiff(
        m=16,               # start with the default
        ef_construct=128,   # build-time quality
        full_scan_threshold=10_000,  # brute-force for small filtered subsets
    ),
)
```

Upload your vectors with metadata payloads:

```python
from qdrant_client.models import PointStruct

points = [
    PointStruct(
        id=i,
        vector=embedding,
        payload={
            "source": chunk.source,
            "date": chunk.date,
            "doc_id": chunk.doc_id,
            "text": chunk.text,   # store text for retrieval
        }
    )
    for i, (chunk, embedding) in enumerate(zip(chunks, embeddings))
]
client.upsert(collection_name="my_rag_corpus", points=points)
```

**3. Sweep ef_search and measure recall and latency.**
This is the core calibration step. Sweep ef from low to high, measuring at each point.

```python
import time

def measure_recall_at_k(client, query_vec, gold_ids, ef, k=10):
    from qdrant_client.models import SearchParams
    start = time.perf_counter()
    results = client.search(
        collection_name="my_rag_corpus",
        query_vector=query_vec,
        limit=k,
        search_params=SearchParams(hnsw_ef=ef, exact=False),
    )
    latency_ms = (time.perf_counter() - start) * 1000
    retrieved_ids = {r.id for r in results}
    recall = len(retrieved_ids & set(gold_ids)) / k
    return recall, latency_ms

ef_values = [16, 32, 64, 128, 256, 512]
results = []
for ef in ef_values:
    recalls, latencies = [], []
    for qvec, gold in zip(sample_queries, gold_sets):
        r, l = measure_recall_at_k(client, qvec, gold, ef=ef)
        recalls.append(r)
        latencies.append(l)
    results.append({
        "ef": ef,
        "recall@10": sum(recalls)/len(recalls),
        "p50_ms": sorted(latencies)[len(latencies)//2],
        "p99_ms": sorted(latencies)[int(len(latencies)*0.99)],
    })

for row in results:
    print(f"ef={row['ef']:4d}  recall={row['recall@10']:.3f}  "
          f"p50={row['p50_ms']:.1f}ms  p99={row['p99_ms']:.1f}ms")
```

**4. Add a metadata filter and re-measure.**
Pick a representative filter (e.g., `source = "legal"`, which matches ~20% of your corpus) and repeat the sweep. Note how recall and latency change with filtering.

```python
from qdrant_client.models import Filter, FieldCondition, MatchValue

filtered_results = client.search(
    collection_name="my_rag_corpus",
    query_vector=query_vec,
    query_filter=Filter(
        must=[FieldCondition(key="source", match=MatchValue(value="legal"))]
    ),
    limit=10,
    search_params=SearchParams(hnsw_ef=128),
)
```

If recall drops significantly under the filter, increase ef, or check that the filtered subset is large enough for ANN to work (Qdrant automatically falls back to brute-force when `full_scan_threshold` is exceeded — verify this is set correctly for your selectivity).

**5. Pick your operating point.**
Plot recall vs. ef and latency vs. ef. Choose the smallest ef that meets your recall target (e.g., ≥ 0.92) without exceeding your latency budget (e.g., p99 ≤ 50 ms). Set this as your application default.

**6. Write your store-choice justification paragraph** (see "Produce the artifact").

---

## Produce the artifact

Fill in this template for your specific situation. The numbers and choices will differ; the reasoning structure should not.

---

**Recall calibration results** (sample table — replace with your measurements):

| ef_search | recall@10 | p50 latency | p99 latency |
|---|---|---|---|
| 16 | 0.74 | 3 ms | 8 ms |
| 32 | 0.84 | 5 ms | 12 ms |
| 64 | 0.91 | 9 ms | 21 ms |
| 128 | **0.95** | 16 ms | 38 ms |
| 256 | 0.97 | 30 ms | 71 ms |
| 512 | 0.98 | 58 ms | 135 ms |

*Operating point chosen: ef=128 (recall@10 = 0.95, p99 = 38 ms — within 50 ms budget)*

---

**Store-choice justification paragraph** (fill in for your project):

> *We chose [store] over [alternative] for the following reasons. Our corpus is [N] vectors at [d] dimensions, growing at roughly [rate]. [Store] was selected because [reason tied to scale/ops/filtering/cost]. We rejected [alternative] because [specific tradeoff — e.g., "pgvector's recall degraded to 0.81 at our corpus size without DiskANN support" or "Pinecone's managed cost at our volume exceeded self-hosting by $X/month"]. Our HNSW index uses M=[M], efConstruction=[ec], and a query-time ef=[ef]. We index [metadata fields] and use pre/post/integrated filtering. We expect to re-index [frequency] as the corpus grows.*

---

**Example filled-in paragraph** (fictional but realistic):

> We chose Qdrant (self-hosted, single node, NVMe-backed) over pgvector because our corpus of 4.2 million legal-document chunks at 1536 dimensions was approaching the practical recall ceiling of pgvector's HNSW at our query pattern — recall@10 was 0.84 at p99 = 45 ms, and filtered queries (by `practice_area`) dropped to 0.71. Qdrant's filterable HNSW brought filtered recall to 0.93 at similar latency. We rejected Pinecone because the managed cost at our expected query volume would exceed the operational cost of a single Qdrant instance. Our index uses M=32, efConstruction=200, and ef=128 at query time. We re-index monthly or whenever a data migration adds more than 500K new chunks.

---

## Pitfalls

**Pitfall 1: Treating ef_search as "set it and forget it."**
Many teams set ef to some number during development and never revisit it. As the corpus grows, the recall-vs-latency curve shifts — a setting that gave recall@10 = 0.95 at 1M vectors may give 0.88 at 5M vectors with the same M, because the graph gets harder to navigate. Run your calibration sweep at each order-of-magnitude growth in corpus size.

*Fix: Add recall measurement to your integration test suite so regressions surface automatically.*

---

**Pitfall 2: Ignoring the filtering interaction.**
Teams benchmark their index on unfiltered queries, hit their recall target, and ship — then discover that filtered queries have 20% worse recall in production. Filtered ANN is a different problem from unfiltered ANN. A store that benchmarks well on raw QPS may have mediocre filtered-query recall.

*Fix: Always include representative filtered queries in your recall calibration. If recall drops more than 5 percentage points under filtering, investigate whether your store's filtering implementation is integrated (graph-aware) or naïve (post-filter). Increase ef or switch to brute-force on highly selective filters.*

---

**Pitfall 3: Choosing a store based on leaderboard benchmarks that don't match your workload.**
Published benchmarks usually test unfiltered search on standardized datasets (e.g., ANN-Benchmarks, VectorDBBench). Your corpus may be domain-specific with a different distribution, your queries may be filtered, and your hardware may be different.

*Fix: Benchmark candidates on a sample of your own data and your own query patterns before committing. A few hours of testing will tell you more than any published comparison.*

---

**Pitfall 4: Storing only the vector, not the text.**
You retrieve vectors at query time, but what you actually need is the chunk text to put in the prompt. If you only store vectors in the vector store and keep text elsewhere, you need a second round-trip (vector store → get IDs → database → get text) that adds latency and failure modes.

*Fix: Store the chunk text in the vector store's metadata/payload alongside the vector, or at minimum store the primary key needed to retrieve it. Most dedicated stores (Qdrant, Weaviate, Milvus) support arbitrary payload fields; use them.*

---

**Pitfall 5: Not accounting for HNSW memory requirements.**
HNSW keeps the entire graph in RAM. A rough estimate: 1 million vectors at 1536 float32 dimensions ≈ 6 GB just for the raw vectors. The HNSW graph structure adds roughly 4 × M × N × 4 bytes on top — at M=16 and N=1M that is another ~256 MB. At 10M vectors you need ~60–70 GB RAM plus graph overhead, which requires careful instance sizing.

*Fix: Estimate your memory requirements before provisioning. For memory-constrained deployments, consider IVF-PQ (which compresses vectors), or vector quantization options available in engines like Qdrant (scalar quantization, binary quantization). Verify compression's recall cost on your data.*

---

**Pitfall 6: Silent recall degradation after bulk inserts.**
HNSW supports incremental inserts, but each insertion wires the new node into the existing graph using neighbors available at insert time. A large bulk insert (e.g., doubling the corpus overnight) can introduce many suboptimally connected nodes, quietly degrading recall.

*Fix: After any bulk data migration, run your recall calibration suite and compare against the pre-migration baseline. If recall dropped more than your threshold, trigger a full re-index.*

---

**Pitfall 7: Choosing a dedicated engine before you need it.**
Teams reach for Qdrant or Weaviate on day one when their corpus is 50K vectors and a Postgres instance already exists. This adds operational complexity (another service to run, monitor, back up) that is not yet justified.

*Fix: Start with pgvector if you already run Postgres and your corpus is under a few million vectors. The migration path to a dedicated store is straightforward when you hit its limits — and you will know when you hit them because your recall calibration will tell you.*

---

## Terms used

**ANN (Approximate Nearest-Neighbor search)** — A class of algorithms that trade a small, bounded probability of missing the true nearest neighbors for dramatically reduced query time compared to exact search.

**Recall@K** — The fraction of the true top-K nearest neighbors that an ANN search actually returns. Recall@10 = 0.95 means 9–10 of the true top-10 are returned on average. The standard quality metric for ANN indexes.

**HNSW (Hierarchical Navigable Small World)** — A graph-based ANN index that organizes vectors into a multi-layer proximity graph, enabling logarithmic-time greedy search. The dominant index choice for in-memory ANN in 2025–2026.

**M** — HNSW build-time parameter. The maximum number of bidirectional edges each node maintains. Controls graph connectivity, memory usage, and build time. Does not affect query latency directly.

**efConstruction** — HNSW build-time parameter. The candidate list size used while inserting each node. Higher values produce better-quality graphs at the cost of longer build time.

**ef / efSearch / ef_search** — HNSW query-time parameter. The candidate list size maintained during the bottom-layer beam search. The primary recall/latency lever at query time; adjustable without rebuilding the index.

**IVF (Inverted File Index)** — A partition-based ANN index that clusters vectors into `nlist` coarse cells and searches only `nprobe` of them at query time. Memory-efficient with compression (IVF-PQ); a natural fit for very large corpora.

**nlist** — IVF build-time parameter. Number of clusters. Controls partitioning granularity.

**nprobe** — IVF query-time parameter. Number of clusters to probe at query time. The recall/latency lever, analogous to efSearch in HNSW.

**IVF-PQ (IVF with Product Quantization)** — A variant of IVF that compresses stored vectors using product quantization, dramatically reducing memory at the cost of some recall. Standard choice for billion-scale corpora.

**Filtered ANN** — Nearest-neighbor search restricted to a subset of vectors that satisfy a metadata predicate. Harder than unfiltered ANN because naïve strategies either over-retrieve or under-recall on selective filters.

**Post-filtering** — Filter ANN results after retrieval. Simple but degrades badly on highly selective predicates.

**Pre-filtering** — Identify matching vectors by metadata, then search that subset. Efficient when the subset is large; degrades when it is tiny.

**Integrated filtering** — Graph-aware filtering where the ANN traversal itself skips non-matching nodes. Implemented by engines like Qdrant (filterable HNSW) and Weaviate (ACORN). The most robust approach.

**pgvector** — A Postgres extension that adds a `vector` column type, cosine/dot/L2 distance operators, and both HNSW and IVFFlat indexes. The low-friction first choice when you already run Postgres and your corpus is under roughly 10M vectors.

**Qdrant** — A Rust-built, open-source dedicated vector store known for high throughput, strong filterable HNSW, and flexible deployment (self-host or managed cloud). Benchmarks among the fastest for filtered and unfiltered QPS at mid-scale.

**Weaviate** — An open-source vector store with built-in embedding modules (raw text in, vectors out), strong hybrid search, and multi-tenant support. Uses ACORN for filtered ANN.

**Milvus** — A distributed, open-source vector store designed for very large corpora. Supports HNSW, IVF, DiskANN, and GPU indexes. Suited for hundred-million-to-billion-vector workloads.

**Pinecone** — A fully managed, serverless vector store. Fastest time to production; no infrastructure to operate. Cost grows with scale, making self-hosted alternatives economically attractive at large volumes. Check current pricing at their site.

**Full scan threshold** — A store-level setting (present in Qdrant and others) that triggers automatic fallback to brute-force search when the filtered subset is smaller than a configured number of vectors. Prevents recall collapse on highly selective filters.

**Re-indexing** — Rebuilding the ANN index from scratch using all current data. Restores graph quality after large bulk inserts or corpus distribution shifts. For HNSW, typically scheduled periodically (e.g., monthly); for IVF, triggered by distribution changes.

**Scalar / Binary Quantization** — Compression techniques that reduce per-vector memory by storing quantized approximations (e.g., 8-bit integers or single bits) instead of 32-bit floats. Supported by Qdrant and others as an alternative to IVF-PQ. Trades some recall for major memory reduction.

---

## Going deeper

**What to study next:**

- **ANN-Benchmarks** (ann-benchmarks.com) — the canonical open benchmark for ANN algorithms; study the recall-vs-queries-per-second pareto curves for HNSW, IVF, and their variants on different datasets. This concretizes the abstract tradeoffs.

- **Qdrant documentation on filtering** — their filterable HNSW writeup explains the integrated approach in implementation detail. Read it alongside the ACORN paper (Weaviate) for two perspectives on the same problem.

- **pgvector changelog and DiskANN** — pgvector v0.8.0 (released late 2024) added performance improvements for HNSW and IVFFlat query planning. Keep an eye on DiskANN support (available in the pgvector ecosystem as of early 2026) for disk-resident search at larger scales without leaving Postgres.

- **Product quantization** — if you are approaching a corpus where memory becomes the binding constraint, understand PQ before you need it. The FAISS documentation and the original Jégou et al. (2011) paper are the canonical references.

- **VectorDBBench** — a more recent, more workload-realistic benchmark than ANN-Benchmarks; run it yourself on your hardware with your own vectors.

**Bridge to Lesson 6 (Hybrid Retrieval and Reranking):**

You now know how to retrieve the nearest vectors quickly and accurately. But "nearest in embedding space" is not the same as "most relevant to the user." Some relevant chunks use precise terminology that embeddings smear into nearby-but-not-identical vectors; others rank highly on semantics but turn out to be generic. Lesson 6 addresses this directly: you will add BM25 lexical retrieval alongside your ANN retrieval (capturing the exact-term matches your vectors miss), merge the two result sets, and then run a cross-encoder reranker to re-score the combined candidate pool with far higher precision than either retriever achieves alone — measuring the precision lift and its latency cost explicitly.
