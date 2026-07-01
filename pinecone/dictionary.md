---
tags: [pinecone, vector-database, glossary, dictionary]
---

# Pinecone — Vector Database: Dictionary

Exhaustive, alphabetically sorted glossary of terms of art for Pinecone and the vector search ecosystem. Entries are grounded in Pinecone's current (2025–2026) architecture and API. For exact pricing figures, quota limits, and model availability, always check [docs.pinecone.io](https://docs.pinecone.io) directly — numbers change frequently.

---

## A

**Approximate Nearest Neighbor (ANN)**
A search algorithm that finds vectors *close to* (but not guaranteed to be exactly) the true nearest neighbors, trading a small amount of recall for dramatically faster query times at scale. Pinecone's serverless index uses ANN under the hood rather than exact exhaustive search. In practice, well-tuned ANN at high recall is indistinguishable from exact search for most applications.

**Alpha (hybrid search parameter)**
A scalar weight (0.0–1.0) that controls the blend of sparse and dense scores in a hybrid query. `alpha=1.0` is pure dense (semantic) search; `alpha=0.0` is pure sparse (keyword) search; values in between blend both signals. Tuning alpha is the primary knob for adjusting recall-versus-precision tradeoffs in hybrid retrieval.

---

## B

**Background Merge (compaction)**
A continuous background process in Pinecone's serverless architecture that consolidates smaller slabs into larger, more efficiently indexed slabs. Merging applies tombstones to delete stale records, amortizes indexing cost over time, and keeps query performance steady as data accumulates. Reads and writes continue uninterrupted during compaction.

**Backfill**
The process of (re-)writing a large batch of records into an index, typically when first populating an index, migrating from another system, or re-embedding a corpus after an embedding model version change. Large backfills generate significant write-unit consumption and may temporarily affect freshness.

**BM25**
Best Match 25 — a classical probabilistic keyword ranking function that weights terms by frequency within a document (TF) penalized by document length, and by rarity across the corpus (IDF). Pinecone uses BM25-style sparse encoders to produce sparse vectors for hybrid search. BM25 values are unbounded positive floats; higher values signal stronger term relevance.

---

## C

**Cascading Retrieval**
A multi-stage retrieval pipeline where a fast, broad first stage (e.g., ANN search over a large candidate set) feeds a slower, more precise second stage (e.g., a cross-encoder reranker over the top-N candidates). The cascade trades latency for precision: the first stage maximizes recall cheaply, the second maximizes precision expensively on a small set.

**Chunking**
The practice of splitting long documents into smaller overlapping or non-overlapping segments before embedding, because most embedding models have a fixed maximum token input length. Chunk size and overlap are critical RAG hyperparameters: too small loses context; too large dilutes relevance signals. Common strategies include fixed-size, sentence-boundary, and semantic chunking.

**Context Window**
The maximum number of tokens an LLM can process in a single call, encompassing both the prompt (including retrieved passages) and the generated response. RAG systems must ensure retrieved chunks fit within this limit; chunk size and top-k together determine total retrieved-context size.

**Cosine Similarity**
A distance metric that measures the angle between two vectors, ignoring magnitude. Computed as the dot product of unit-normalized vectors: `cos(θ) = (A·B) / (|A||B|)`. Scores range from −1 (opposite) to +1 (identical direction). Most embedding models are designed so that cosine similarity reflects semantic relatedness, making it the default metric for dense semantic search.

**Cross-Encoder**
A reranking model architecture that takes a (query, document) pair concatenated as a single input and outputs a relevance score directly, rather than embedding them separately. Cross-encoders capture fine-grained interaction between query and document tokens, giving higher accuracy than bi-encoder ANN search — but at O(n) cost per candidate, so they are only applied to a small top-k shortlist. Pinecone's hosted rerankers (e.g., `pinecone-rerank-v0`, `bge-reranker-v2-m3`) use cross-encoder architectures.

---

## D

**Delete**
The Pinecone API operation that marks one or more records for removal from an index or namespace. Under the LSM architecture, deletes write a *tombstone* rather than immediately erasing data; the record is physically removed during background merge/compaction. Delete consumes write units.

**Dense Vector**
A vector where nearly all dimensions carry non-zero values, typically produced by a neural embedding model. Dense vectors encode holistic semantic meaning and are the standard representation for ANN semantic search. Contrast with sparse vectors, which have mostly-zero dimensions and encode discrete lexical features.

**Dimension**
The number of numerical components (floats) in a vector embedding. Common embedding models produce 384, 768, 1024, 1536, or 3072 dimensions. Dimension determines storage cost (each float is typically 4 bytes) and must be declared when creating an index; all records in an index must share the same dimension. Higher dimension can capture finer-grained semantics but increases compute and storage.

**Distance Metric**
The mathematical function used to compare vectors and determine similarity or dissimilarity. Pinecone supports cosine similarity, dot product, and Euclidean distance. The metric is fixed at index creation and must match the metric the embedding model was trained with; mismatching metrics degrades retrieval quality significantly.

**Dot Product**
A distance metric computed as `Σ(aᵢ × bᵢ)` — the element-wise product summed across all dimensions. Unlike cosine, dot product is sensitive to vector magnitude, so it rewards both alignment *and* magnitude. Some embedding models (e.g., trained with in-batch negatives) are explicitly designed for dot product comparison. Pinecone indexes using dot product are often paired with non-normalized vectors.

---

## E

**Embedding Drift**
The phenomenon where the distribution of vector embeddings shifts over time, typically because the underlying embedding model is retrained or replaced. Drift means old vectors indexed under a prior model version are no longer comparable to new vectors from the updated model, degrading retrieval quality. Mitigation requires re-embedding and backfilling the entire corpus whenever the model changes. See also: *embedding model versioning*.

**Embedding Model Versioning**
The practice of tagging each stored vector with the version of the model that produced it. Essential for detecting embedding drift, planning re-embedding backfills, and safely A/B testing new models. Pinecone does not enforce model versioning natively; it is typically managed via metadata fields (e.g., `model_version: "text-embedding-3-small-v1"`).

**Euclidean Distance**
Also called L2 distance — the straight-line geometric distance between two vectors in n-dimensional space: `√(Σ(aᵢ − bᵢ)²)`. Lower values indicate greater similarity. Euclidean distance is sensitive to vector magnitude and dimensionality; it is less common in NLP embedding search (where cosine is standard) but useful in certain domain-specific applications like image embeddings.

**Evaluation Harness**
A testing framework that runs a fixed labeled query set against an index and computes retrieval metrics (NDCG@k, recall@k, MRR) to measure end-to-end search quality. An evaluation harness enables offline benchmarking before deploying changes to production — critical for validating embedding model upgrades, chunking strategy changes, or filter logic adjustments.

---

## F

**Fetch**
A Pinecone API operation that retrieves one or more records by their exact vector IDs, returning the stored vector values and metadata. Fetch is a direct key-value lookup (not a similarity search) and consumes read units. Useful for debugging, verifying upserts, and building cache layers.

**Freshness**
How quickly newly upserted or deleted records become visible to queries. Pinecone serverless indexes are *eventually consistent*: writes flow through the memtable to slabs asynchronously, so there is a brief window after a write where the change may not appear in query results. Pinecone exposes a data freshness API that lets you check whether recent writes are reflected. See also: *read-after-write*.

---

## H

**High-Cardinality Filter**
A metadata filter on a field with many distinct values (e.g., `user_id`, `document_id`). High-cardinality filters can degrade query performance compared to low-cardinality filters (e.g., `category`) because the candidate set must be narrowed across a wide value space. Pinecone's pre-filtering approach handles high-cardinality filters efficiently relative to post-filtering approaches, but very selective filters on huge namespaces may still require index tuning.

**Hosted Embedding Model**
An embedding model served by Pinecone's Inference API, removing the need for clients to run their own embedding infrastructure. As of 2025–2026, Pinecone hosts several embedding models including `multilingual-e5-large`. Model availability changes; check `docs.pinecone.io/reference/api/inference/list_models` for the current list.

**Hybrid Search**
A retrieval strategy that combines dense vector search (semantic similarity) with sparse vector search (keyword/lexical matching) in a single query. Pinecone supports hybrid search via sparse-dense vectors stored in the same record. The relative weight of each signal is controlled by the alpha parameter. Hybrid search outperforms either modality alone on most retrieval benchmarks, especially for domain-specific terminology.

---

## I

**Index**
Pinecone's top-level container for storing and querying vectors. An index has a fixed dimension, distance metric, and index type (serverless or pod-based). All records in an index share these properties. An index can contain multiple namespaces for logical partitioning. Creating an index requires choosing these parameters upfront; they cannot be changed later.

**Integrated Inference**
Pinecone's feature that allows embedding generation and reranking to happen inside the Pinecone API call, rather than requiring a separate round-trip to an external embedding service. With integrated inference, you pass raw text to Pinecone and it handles embedding internally before upserting or querying. This reduces application complexity and latency for simple pipelines.

---

## L

**Labeled Query Set**
A curated set of queries paired with ground-truth relevant document IDs, used to evaluate retrieval quality offline. Building a labeled query set is the foundation of an evaluation harness. Labels can come from human annotation, click logs, or LLM-generated pseudo-labels. Quality of the labeled set directly determines the reliability of retrieval metrics.

**LSM Tree (Log-Structured Merge Tree)**
The storage data structure underlying Pinecone's serverless index. All writes are sequential appends to new immutable files rather than random in-place modifications, making writes extremely fast and enabling concurrent reads. Over time, background merges compact smaller files (slabs) into larger ones, trading write amplification for improved read performance. LSM trees are a proven pattern borrowed from databases like RocksDB and Cassandra.

---

## M

**Memtable**
An in-memory write buffer used by Pinecone's index builder. When a write request arrives, data (vector values, metadata, sequence number) is written first to the memtable for fast acknowledgment. Periodically, the memtable is flushed to persistent object storage as a new slab. The memtable is the source of the brief freshness window between a write and its visibility in queries.

**Metadata**
Arbitrary key-value data attached to each record alongside the vector. Pinecone supports string, number, boolean, and array-of-string metadata fields. Metadata is used for filtering queries (e.g., filter by `category`, `date`, `user_id`) and for returning contextual information with results without a separate database lookup. Metadata is stored inline with the record and counts toward storage consumption.

**Metadata Filtering**
The ability to restrict a vector query to records that satisfy a boolean condition on metadata fields (e.g., `{"category": {"$eq": "finance"}, "year": {"$gte": 2023}}`). Pinecone uses pre-filtering: the metadata condition is evaluated before the ANN search, not after. Supported operators include `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$and`, `$or`.

**MRR (Mean Reciprocal Rank)**
An information retrieval metric defined as the mean across queries of the reciprocal rank of the first relevant result: `MRR = (1/|Q|) × Σ(1/rankᵢ)`. MRR = 1.0 means the correct answer is always ranked first. MRR is most informative when there is exactly one correct answer per query (e.g., question answering). It does not capture multi-relevant-document scenarios well; use NDCG@k for those cases.

**Multitenancy**
The pattern of serving multiple distinct users or customers from a single shared Pinecone index, with strict data isolation between tenants. Pinecone recommends using *namespaces* for physical tenant isolation (one namespace per tenant) rather than metadata filtering, since namespaces provide stronger data separation and equivalent or better query performance.

---

## N

**Namespace**
A logical partition within a Pinecone index that provides physical isolation of records. Each namespace is stored and queried independently; a query against namespace `tenant-A` never touches records in namespace `tenant-B`. Namespaces are the primary mechanism for multitenancy and for organizing data by category, time window, or user. Namespaces are created implicitly on first upsert and do not require pre-declaration.

**Nearest Neighbor Search**
The problem of finding the vector(s) in a corpus that are most similar (by a given distance metric) to a query vector. Exact nearest neighbor search is O(n) per query and impractical at scale; Pinecone uses approximate nearest neighbor (ANN) algorithms to return results in sub-linear time at the cost of a small, tunable reduction in recall.

**NDCG@k (Normalized Discounted Cumulative Gain at k)**
A graded retrieval metric that measures ranking quality: it awards more credit for relevant documents that appear earlier in the result list, discounted logarithmically by rank. Normalized to [0, 1] against an ideal ordering. NDCG@k handles multi-relevant-document scenarios and graded relevance judgments; it is the standard metric for benchmarking retrieval systems when relevance is not binary.

**Normalization**
The process of scaling a vector to unit length (L2 norm = 1) so that dot product and cosine similarity produce identical results. Pinecone recommends normalizing vectors before indexing when using cosine distance, as some embedding models output non-unit vectors. The Python SDK and many embedding libraries provide utility functions for normalization. Unnormalized vectors in a cosine index will still return correct rankings, but pre-normalizing can improve numeric precision.

---

## O

**Object Storage**
The underlying persistence layer for Pinecone's serverless index, backed by distributed blob storage (e.g., Amazon S3). Object storage provides virtually unlimited scalability and high availability at low cost. Slabs (immutable vector data files) are stored in object storage and fetched by compute nodes on demand. This separation of storage from compute is the key architectural difference that enables Pinecone serverless to scale to billions of vectors without pre-provisioning.

---

## P

**Pod-Based Index**
Pinecone's legacy index type, where compute and storage are co-located on dedicated provisioned pods (s1, p1, p2 types). Pod-based indexes offer predictable, reserved capacity and are still available but considered legacy as of 2026; Pinecone's current default is serverless. Pod-based indexes are suitable when you need guaranteed latency SLAs backed by dedicated resources and when serverless cost-per-query economics are unfavorable at your access pattern.

**Post-Filtering**
A filtering strategy where the ANN search runs first across all records, and then the filter condition is applied to the result set after retrieval. Post-filtering is simpler to implement but can return fewer than k results (if many top-k results are filtered out) and is less accurate than pre-filtering for selective filters. Pinecone does *not* use post-filtering by default; it uses pre-filtering.

**Precision**
In retrieval evaluation, the fraction of returned results that are actually relevant: `precision = relevant_retrieved / total_retrieved`. High precision means few irrelevant results in the returned set. Precision and recall trade off: tight metadata filters increase precision but can lower recall. In ANN systems, precision at k is often reported as "precision@k."

**Pre-Filtering**
A filtering strategy where the metadata condition is evaluated *before* the ANN search, constraining the candidate pool to only qualifying records. Pinecone applies filters pre-ANN, which avoids the under-recall problem of post-filtering. Pinecone's serverless architecture uses a learned metadata index to evaluate filters efficiently at query time (described in Pinecone's ICML 2025 paper on metadata filtering).

---

## Q

**Query**
The primary Pinecone API operation for similarity search. A query takes a dense vector (and optionally a sparse vector for hybrid search), a top-k count, optional metadata filters, and an optional namespace, and returns the k most similar records with their scores. Queries consume read units proportional to the namespace size being searched.

**Quota**
A per-plan limit on Pinecone resource consumption — covering dimensions such as number of indexes, total storage, read units per month, and write units per month. Quota levels differ by plan (Starter/Standard/Enterprise). Exceeding a quota may throttle or reject requests. Check `docs.pinecone.io/reference/quotas-and-limits` for current plan-specific figures.

---

## R

**RAG (Retrieval-Augmented Generation)**
An LLM application pattern where relevant documents are retrieved from a vector database and injected into the LLM prompt before generation, grounding the model's response in factual external knowledge. The retrieval step (Pinecone query) provides context; the generation step (LLM) synthesizes an answer. RAG is the dominant use case for production Pinecone deployments.

**Read-After-Write**
A consistency property: after a successful write acknowledgment, can a subsequent read from the same client immediately see the new data? Pinecone serverless is *eventually consistent*, not read-after-write consistent in the strict sense. There is a brief delay (typically seconds) between a successful upsert and that record appearing in query results. Use the data freshness API if you need to verify a write has propagated before querying.

**Read Units (RUs)**
Pinecone's billing unit for query, fetch, and list operations on serverless indexes. RU consumption scales with namespace size: each query uses 1 RU per GB of namespace searched, with a minimum charge per query (check current docs for exact minimums). Read units are the dominant cost driver for read-heavy workloads. Reducing namespace size (via namespaces, metadata filtering, or data expiration) is the primary lever for reducing RU costs.

**Recall**
In ANN search, the fraction of true nearest neighbors that an approximate search returns: `recall = |ANN results ∩ exact results| / k`. Higher recall means fewer missed relevant results. Recall@k (e.g., recall@10) measures whether the true top-10 nearest neighbors all appear in the ANN top-10 result set. ANN indexes involve a recall-latency tradeoff: higher recall requires more computation.

**Recall@k**
A retrieval metric measuring whether the true relevant result(s) appear within the top-k returned results. `recall@10 = 1` if at least one relevant document is in the top 10. Averaged across a labeled query set, recall@k gives the fraction of queries where retrieval was successful at depth k. Common benchmarking depths are @1, @5, @10, @100.

**Record**
The atomic unit of data stored in a Pinecone index. A record consists of: a unique vector ID, a dense vector (required), optionally a sparse vector, and optionally a metadata object. Records are the unit of upsert, fetch, and delete operations. Each record in a serverless index must have a unique ID within its namespace.

**Region**
The cloud provider geographic region where a Pinecone index is hosted (e.g., `us-east-1` on AWS, `us-central1` on GCP). Choosing a region co-located with your application reduces network latency and data egress costs. Some features or model availability may vary by region; check current docs for per-region support.

**Reranking**
A post-retrieval step that re-scores a small candidate set (typically the top-50 to top-200 ANN results) using a more expensive but more accurate model (typically a cross-encoder). Reranking is the second stage of cascading retrieval: the first stage maximizes recall cheaply, reranking maximizes precision expensively on the shortlist. Pinecone's Inference API provides hosted rerankers (`pinecone-rerank-v0`, `cohere-rerank-3.5`, `bge-reranker-v2-m3`).

---

## S

**Serverless Index**
Pinecone's current default index type, where storage and compute are fully decoupled: vectors are persisted in object storage, and compute scales automatically with query load. There are no pre-provisioned pods or reserved capacity; you pay per read and write unit consumed. Serverless indexes support virtually unlimited record counts and scale to zero when idle. As of 2026, serverless is the recommended index type for all new Pinecone projects.

**Slab**
The fundamental immutable storage file unit in Pinecone's serverless architecture. Each slab is a self-contained set of files holding vector data, metadata, and the index structures needed to answer queries over its records. Slabs are written to object storage and never modified; updates and deletes create new records or tombstones that are resolved during background merge. Larger, older slabs typically use more sophisticated ANN index structures than freshly created small slabs.

**Sparse Vector**
A vector where the vast majority of dimensions are zero, with only a small number of non-zero entries representing specific features (e.g., token IDs and their BM25-style weights). Sparse vectors encode lexical/keyword signals cheaply and efficiently. In Pinecone, sparse vectors accompany dense vectors in the same record for hybrid search. Sparse values are represented as a dict of `{index: value}` pairs rather than a full float array.

**Sparse-Dense Vector**
A record that carries both a dense embedding and a sparse embedding, enabling hybrid search in a single index. The dense component handles semantic similarity; the sparse component handles keyword matching. Pinecone stores both in the same record and queries both simultaneously, blending their scores via the alpha parameter.

**Storage-Compute Separation**
The architectural principle, central to Pinecone serverless, of storing data (vectors, metadata, slab files) in cheap, durable object storage while running compute (ANN search, reranking, metadata filtering) on elastic, stateless nodes. This allows storage to scale independently of compute throughput, eliminates the need to pre-provision capacity, and enables cost-efficient scaling to billions of records.

---

## T

**Tenant Isolation**
The guarantee that one tenant's data cannot be accessed or contaminated by another tenant's queries or writes. In Pinecone, namespace-based multitenancy provides physical data separation (each namespace is stored and queried independently). Metadata-filtering-based multitenancy is logically isolated but requires application code to always include the tenant filter — a footgun if the filter is accidentally omitted.

**Tombstone**
A write record indicating that a specific vector ID has been deleted, used internally by Pinecone's LSM storage. Rather than immediately removing data from immutable slabs, delete operations append a tombstone. Tombstones are applied during background merge, and the stale record is removed when the slab is compacted. Too many tombstones can trigger proactive slab rebuilds to reclaim space.

**Top-k**
The parameter specifying how many results to return from a query. A query with `top_k=10` returns the 10 most similar records to the query vector in the searched namespace (subject to metadata filters). Larger top-k values increase result set completeness for downstream reranking but also increase read unit consumption proportionally.

---

## U

**Upsert**
The Pinecone API operation for inserting or updating records. If a record with the given ID already exists in the namespace, it is fully replaced (vector values, sparse values, and metadata); if it does not exist, it is created. Upsert is the primary write operation. Partial update (changing only metadata without re-providing the vector) is handled by a separate `update` operation. Upsert consumes write units.

---

## V

**Vector Embedding**
A numerical representation of a piece of data (text, image, audio, code, etc.) as a fixed-length array of floating-point numbers, produced by an embedding model. The embedding encodes semantic meaning such that similar items map to nearby regions of the vector space. Pinecone stores and searches these vectors; the embedding model itself lives outside Pinecone (or is accessed via Pinecone's Inference API).

**Vector ID**
The unique string identifier for a record within a Pinecone namespace. Vector IDs are user-supplied at upsert time and must be unique within their namespace (not globally unique across all namespaces). IDs are used for fetch, update, and delete operations. Choosing meaningful, stable IDs (e.g., content hash or document chunk slug) simplifies backfill and incremental update workflows.

---

## W

**Write Units (WUs)**
Pinecone's billing unit for upsert, update, and delete operations on serverless indexes. Write units measure the storage and compute resources consumed by writes, including the cost of persisting data to object storage and building index structures. Large backfills generate substantial write-unit consumption. Check `docs.pinecone.io/guides/manage-cost/understanding-cost` for current per-unit pricing.

---

## See Also

- [Pinecone Architecture Docs](https://docs.pinecone.io/guides/get-started/database-architecture)
- [Serverless Architecture Deep Dive](https://www.pinecone.io/blog/serverless-architecture/)
- [Slab Architecture](https://www.pinecone.io/learn/slab-architecture/)
- [Hybrid Search Guide](https://docs.pinecone.io/guides/search/hybrid-search)
- [Metadata Filtering](https://www.pinecone.io/learn/vector-search-filtering/)
- [Integrated Inference](https://docs.pinecone.io/guides/inference/understanding-inference)
- [Multitenancy Guide](https://docs.pinecone.io/guides/index-data/implement-multitenancy)
- [Quotas and Limits](https://docs.pinecone.io/reference/quotas-and-limits)
- [Cost Management](https://docs.pinecone.io/guides/manage-cost/understanding-cost)
- [Evaluation Metrics](https://www.pinecone.io/learn/offline-evaluation/)
