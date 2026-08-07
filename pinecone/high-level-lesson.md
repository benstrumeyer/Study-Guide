# Pinecone: The Complete Vector Search Mini-Course

Pinecone is a managed vector database purpose-built for similarity search. A relational database answers "which rows equal this value?" A vector database answers "which stored items are most similar in *meaning* to this one?" That single shift in the question being asked is the engine underneath semantic search, RAG (retrieval-augmented generation) pipelines, recommendation systems, and anything that needs to reason about closeness rather than equality.

By the end of this lesson you will be able to: explain why vector search beats keyword search for meaning-based queries; provision a Pinecone index and run the upsert/query/fetch/delete loop; choose the right distance metric and read scores correctly; filter and partition data for multi-user systems; reason about Pinecone's serverless architecture and where latency and cost come from; measure and tune relevance with real evaluation metrics; combine dense and sparse (keyword) search with reranking; keep a production index fresh and affordable; and architect the full retrieval layer of a production RAG system, defensibly.

**How to use this lesson:** The ten levels build on each other — each assumes the concepts before it. Read straight through once, then use it as a reference: ask to go deeper on any level, request worked examples, or quiz yourself against the Glossary at the end.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain what an embedding is and why "nearby means similar" |
| 2 | Beginner | Create an index, upsert records, run a query end to end |
| 3 | Novice | Choose the right distance metric and read scores correctly |
| 4 | Novice | Filter queries with structured metadata |
| 5 | Intermediate | Partition data with namespaces for multitenancy |
| 6 | Intermediate | Reason about the serverless storage/compute architecture and latency |
| 7 | Advanced | Tune top-k and measure relevance with recall/NDCG/MRR |
| 8 | Advanced | Combine dense + sparse hybrid search with reranking |
| 9 | Expert | Keep an index fresh at scale and control cost |
| 10 | Master | Architect a full production RAG retrieval layer |

---

## Level 1 — Vectors, Embeddings, and "Nearby Means Similar"

**Capability:** Explain what an embedding is — a fixed-length list of floats produced by a model that encodes meaning so similar inputs land geometrically close together — and why this beats keyword matching for semantic tasks.

**Concepts in this level's cluster:** embedding, vector, dimension, embedding model, similarity/nearest-neighbor search, ANN, cosine similarity vs. Euclidean distance (preview), vector database vs. relational database, the anatomy of a Pinecone record (id/values/metadata).

**Teaching**

An **embedding** is a list of numbers — a **vector** — produced by a machine-learning model that encodes the *meaning* of a piece of content (text, image, audio) so that items with similar meaning land geometrically close together in a high-dimensional space. Picture sorting a library not by title but by *what the book is about*: cookbooks near cookbooks, thrillers near thrillers. An embedding model does this at scale, using hundreds or thousands of dimensions instead of a 2D floor plan. Each dimension quietly represents some aspect of meaning that the model learned from statistical patterns in huge amounts of training data — nobody hand-designs these axes.

The length of the vector is its **dimension** (or dimensionality). Modern text models commonly output 384, 768, 1024, 1536, or 3072 dimensions — for example OpenAI's `text-embedding-3-small` outputs 1,536-dimensional vectors, and `all-MiniLM-L6-v2` from Sentence-Transformers outputs 384. More dimensions is not automatically better: a well-trained 384-dim model can outperform a poorly-trained 3,072-dim one. Choose models based on benchmark performance on tasks like yours (e.g. the MTEB leaderboard), not by chasing the largest number.

The famous demonstration that embedding spaces encode *structured relationships*, not just raw similarity, is `king − man + woman ≈ queen` (from Word2Vec, 2013). "King" and "queen" share contexts (crowns, courts, thrones); "man" and "woman" share different but analogous contexts. Subtracting king's vector from man's vector isolates a direction meaning roughly "add royalty." Adding that direction to "woman" lands you near "queen." Nobody programmed this — the model discovered it purely from co-occurrence statistics. Vector arithmetic becomes concept arithmetic because language itself has algebraic structure the model absorbed.

This is why vector search matters: a user typing "my stomach hurts after eating" will find articles about food intolerance even without shared vocabulary, because *meaning*, not characters, is what's being compared. A relational database is built for exact and range queries (`country = 'France'`, `price < 100`) using B-trees and hash indexes on discrete values. Finding the closest of 50 million vectors to a query vector doesn't fit that model at all — comparing against every stored vector is computationally prohibitive at scale. Vector databases solve this with **Approximate Nearest Neighbor (ANN)** algorithms: specialized index structures that find near-closest neighbors in a fraction of the time exhaustive comparison would take, at the cost of occasionally missing the mathematically exact best match. In practice this approximation is indistinguishable from exact search for real applications.

A preview of similarity metrics: **cosine similarity** measures the angle between two vectors, ignoring magnitude — the standard choice for most text embeddings. **Euclidean distance** measures straight-line distance and is sensitive to magnitude — better for embeddings where vector length itself carries meaning (some image models). **Dot product** is a raw inner product, equivalent to cosine when vectors are normalized. The rule that matters here: the metric must match how the embedding model was trained. Rung 3 goes deep on this.

Every record you store in Pinecone has three parts: an **ID** (a unique string you choose), **values** (the embedding vector itself), and optional **metadata** (a key-value dictionary describing the source content — used for filtering, covered in rung 4, not for similarity computation). This id/values/metadata triple is the atom of everything else in Pinecone.

A subtlety worth internalizing early: real embedding spaces have hundreds or thousands of dimensions, not the 2 or 3 you can picture. Human geometric intuition — "if A is close to B and B is close to C, then A must be close to C" — doesn't always hold in high dimensions. This is the **curse of dimensionality**, and it's one reason ANN algorithms exist rather than naive brute-force scanning.

**Prove it:** Write a one-paragraph plain-English explanation of why `king − man + woman ≈ queen` works, and sketch three labeled points in 2D — two semantically close items and one semantically distant one — with a query point and a note on which items would be returned.

---

## Level 2 — Your First Index: Create, Upsert, Query

**Capability:** Create a serverless index by specifying `name`, `dimension`, `metric`, and a `spec` (cloud + region); perform the three daily verbs (`upsert`, `query`, `fetch`/`delete`); run a full round trip end to end.

**Concepts in this level's cluster:** the object hierarchy (organization → project → index → namespace), record shape, `upsert`/`query`/`fetch`/`delete`, serverless vs. pod-based indexes, dimension/metric declared at creation, `ServerlessSpec` (cloud + region).

**Teaching**

Pinecone organizes resources in four nested layers: **Organization** (your billing boundary) → **Project** (a logical workspace; API keys belong to a project) → **Index** (the actual vector store — think of it as one table, but every row is a high-dimensional point) → **Namespace** (a partition inside an index, covered fully in rung 5; you use the unnamed default namespace until then).

Every record has exactly the shape from rung 1: `{"id": "some-string", "values": [floats...], "metadata": {...}}`. The `id` is your primary key, unique within a namespace — Pinecone never auto-generates it. The `values` length **must exactly match** the `dimension` you declared when creating the index; this is the single most common source of beginner errors.

The four verbs you'll use constantly:

| Verb | What it does |
|---|---|
| `upsert` | Write one or more records; replace any existing record sharing that id |
| `query` | Find the top-k nearest records to a given vector, returning ids + scores |
| `fetch` | Retrieve records by exact id — no similarity math involved |
| `delete` | Remove records by id (or, as you'll see in rung 4/9, by metadata filter) |

`upsert` is short for update-or-insert. There is no separate "update" verb for full records — if an id already exists, the entire record (values *and* metadata) is replaced, not duplicated. This is intentional: vectors and metadata are treated as one atomic unit. Re-upserting the same id twice never grows your record count.

Pinecone offers two index types. **Serverless** is the current default: you don't provision compute capacity — you declare a **cloud** (`aws`, `gcp`, `azure`) and a **region** (e.g. `us-east-1`) via a `ServerlessSpec`, and Pinecone scales storage and compute automatically. **Pod-based** indexes (legacy, covered architecturally in rung 6) require pre-sized fixed capacity and are no longer available to new customers as of 2025.

At creation you must declare `dimension` (matching your embedding model's output size exactly) and `metric` (`cosine`, `dotproduct`, or `euclidean` — matching how your model was trained). Both are **immutable** after creation — get either wrong and you must delete and recreate the index. A good discipline: define `EMBEDDING_MODEL`, `DIMENSION`, and `METRIC` as constants together in your code so they can't drift apart.

The end-to-end loop looks like: connect with an API key → create the index (idempotently, checking `pc.list_indexes()` first) → wait for `describe_index(...).status["ready"]` since creation is asynchronous → embed your content with your chosen model → upsert records in batches (there's a per-call size limit, typically ~1,000 vectors or 2 MB — check current docs) → query with `include_metadata=True` (metadata is *not* returned by default) → read back `match.id`, `match.score`, `match.metadata`.

**Prove it:** Create a serverless index, embed ~20 documents with any embedding model, upsert them, and run a query returning the top-5 nearest matches with scores. Confirm re-upserting an existing id replaces rather than duplicates it (record count stays the same).

---

## Level 3 — Distance Metrics, Dimensions, and Reading Scores

**Capability:** Know the three metrics Pinecone supports, that the metric is fixed at creation and can't change, that dimension must exactly equal the model's output size, and how to read a score correctly per metric.

**Concepts in this level's cluster:** cosine similarity, dot product, Euclidean distance, metric immutability, the normalization/equivalence trap, dimension mismatch, L2 normalization, score interpretation (never a probability).

**Teaching**

Pinecone supports exactly three distance metrics, chosen once at index creation and **never changeable afterward** — changing metric means building a new index from scratch, because the ANN graph structures are built *around* the chosen metric.

**Cosine similarity**: `cos(θ) = (A·B) / (|A||B|)`. Mathematically ranges [-1, 1]; practically [0, 1] for modern embeddings. Higher = more similar. It is *scale-invariant* — doubling every component of a vector doesn't change its cosine similarity to anything, because only the angle matters, not the magnitude. A 50-word document and a 5,000-word document on the same topic can still score 1.0 against each other. This makes cosine the default for most text embedding use cases, since vector length in those models is usually an artifact, not semantic signal.

**Dot product**: `Σ(Aᵢ×Bᵢ)`. Unbounded — can be any real number. Higher = more similar. Unlike cosine, it rewards *both* directional alignment and magnitude, which matters for models explicitly trained to exploit magnitude as a confidence signal. Sparse-vector indexes (rung 8) *require* dotproduct — this is a hard constraint, not a preference.

**Euclidean distance**: `√(Σ(Aᵢ−Bᵢ)²)`. Zero or above; mathematically, lower means more similar (0 = identical). But Pinecone inverts this internally before returning the `score` field, so — regardless of metric — you always interpret Pinecone's returned score as "higher = better." Euclidean is sensitive to both direction and magnitude in a different way than dot product: it measures absolute gap, so components twice as large make vectors appear far apart even pointing the same direction. It's rarely right for text; more common for image embeddings or models explicitly optimized for it.

**The normalization equivalence trap**: if every vector in your index is L2-normalized (magnitude exactly 1.0), then cosine and dot product produce *identical rankings*, because cosine's denominator collapses to 1×1=1. Many modern models (OpenAI's `text-embedding-3` family, most sentence-transformers) output unit-normalized vectors by default — for those, cosine and dotproduct give the same ordering, though score *magnitudes* may differ slightly by floating-point precision. Despite the equivalence, you should still match the metric to the model's stated training objective — safe deviation requires you to understand the math, not just guess.

**Dimension** must exactly equal your embedding model's output size — no coercion, no truncation, no padding, and it's validated on every upsert and query. Common dimensions worth memorizing the shape of (check current docs for exact current values, as models update): `text-embedding-3-small` → 1536 (configurable lower); `text-embedding-3-large` → 3072; `text-embedding-ada-002` → 1536; Cohere `embed-english-v3.0` → 1024; `all-MiniLM-L6-v2` → 384; `all-mpnet-base-v2` → 768. The error you'll see on mismatch is unambiguous: `Vector dimension X does not match the dimension of the index Y`.

Critically: **scores are never comparable across indexes with different metrics.** A cosine score of 0.92 and a dotproduct score of 47.3 tell you nothing relative to each other — they're different mathematical quantities on different scales. And a score is never a probability or a percentage — a 0.87 cosine score doesn't mean "87% similar" in any calibrated sense; it's a geometric ratio, useful only for *ranking within one index*. If you need a user-facing threshold, calibrate it empirically against your own data.

A subtler failure mode: mixing vectors from two different embedding models in one index — even if by coincidence they share a dimension count — is semantically broken. Each model defines its own geometric space; comparing across them produces meaningless similarity scores. A model migration always means a new index (rung 9 covers this rollout in depth).

**Prove it:** Take one fixed query, run it against the same data indexed under `cosine` and under `dotproduct`, and write a note explaining why score ordering may (or may not) differ and why magnitudes definitely differ — then identify which metric matches your chosen embedding model.

---

## Level 4 — Metadata Filtering: Narrowing the Search Space

**Capability:** Attach structured metadata to records and filter query results with equality, range, set-membership, and logical operators — understanding that Pinecone applies filters *before* (not after) the similarity search.

**Concepts in this level's cluster:** metadata types and limits, the filter query language (`$eq`,`$ne`,`$gt`,`$gte`,`$lt`,`$lte`,`$in`,`$nin`,`$exists`,`$and`,`$or`), pre-filtering vs. post-filtering, list-of-strings field semantics, filterable-field indexing configuration, selectivity.

**Teaching**

Think of vector similarity as answering "what does this mean?" and metadata filtering as answering the second, orthogonal question: "what *is* this?" Pinecone lets you attach a `metadata` dictionary to each record with five supported value types: string, integer, float, boolean, and list-of-strings. Two things are explicitly unsupported: null values (omit the key instead) and lists of anything other than strings (no numeric arrays — store numeric sets as strings if you must filter on them). Each record supports up to roughly 40 KB of metadata (verify current limit) — plenty for structured attributes, not meant for large text blobs (that's what the vector encodes).

The filter language mirrors MongoDB-style JSON. Comparison operators: `$eq`, `$ne` (any type), `$gt`/`$gte`/`$lt`/`$lte` (numbers only), `$in`/`$nin` (set membership, capped at roughly 10,000 values per expression), `$exists` (field presence regardless of value). Logical operators `$and` and `$or` are the *only* operators permitted at the top level — you cannot write `filter={"$eq": "ml"}`; equality must be nested under a field name, e.g. `filter={"category": {"$eq": "ml"}}` (Pinecone also accepts the shorthand `filter={"category": "ml"}`).

On a list-of-strings field like `"tags": ["rag", "retrieval", "llm"]`, `$eq` means "the list *contains* this value" — not "the list exactly equals this array." This is almost always the behavior you want for tag-style fields; if you need strict set equality, store a separate canonical string field for that.

The most important architectural fact in this level: **Pinecone pre-filters.** A naive "similarity then filter" implementation (post-filtering) runs ANN search first, gets its top-N candidates, and *then* discards non-matching ones — which means a selective filter can leave you with far fewer than `top_k` results even when plenty of matching records exist elsewhere in the index. Pinecone instead evaluates the metadata condition before or tightly integrated with the ANN traversal, so the similarity scan operates only over the already-filtered candidate set. This means you reliably get `k` results (when `k` matching records exist), filtered queries are often *faster* than unfiltered ones because the search space is genuinely smaller, and the score you get back reflects similarity *among the matching records*, not the whole index.

By default all metadata fields are indexed for filtering. For large production systems you can restrict which fields are `"filterable": true` at index/namespace creation — a choice that is **permanent** once made. Plan your schema (which fields you'll actually filter on vs. which are just display payload) before provisioning.

**Selectivity** matters for both correctness and cost. A highly selective filter (few matching records) narrows the candidate pool efficiently. An *unselective* filter on a high-cardinality field (e.g. `{"user_id": {"$nin": ["u-1234"]}}`, which passes nearly everything through) forces evaluation against most of the index — expensive without much payoff. For strict per-entity isolation at scale, namespaces (next rung) are usually the better tool than filtering.

**Prove it:** Add metadata fields like `category` (string), `published_year` (number), and `is_verified` (boolean); run three queries combining semantic similarity with filters (e.g. "similar articles from 2025 in category 'finance' where is_verified is true"); show one query where the filter demonstrably reduces the result count versus the unfiltered baseline.

---

## Level 5 — Namespaces and Multitenancy

**Capability:** Partition an index with namespaces so every operation targets exactly one namespace, with hard physical isolation between them; know when to use namespaces vs. a `tenant_id` metadata field instead.

**Concepts in this level's cluster:** namespace anatomy, default namespace, per-operation namespace scoping, cross-namespace query limitation, namespace-per-tenant vs. metadata-tag-per-tenant, segment-level cost scaling, tenant offboarding.

**Teaching**

Picture an open-plan library floor versus one divided by floor-to-ceiling glass partitions into separate reading rooms. A single-namespace index is the open floor: every record is visible to every query, ranked purely by similarity. A **namespace** installs the partition: it's a logical partition inside one index, and every `upsert`, `query`, `fetch`, `list`, and `delete` operation targets exactly one namespace. Records in different namespaces are fully isolated — a query against namespace A cannot return namespace B's records, not even to exclude them, because the ANN index structures for A and B are entirely separate. This is a fundamentally stronger guarantee than metadata filtering, where the query still technically scans everything and discards non-matches: a missing metadata filter can leak data across tenants, but a namespace query simply can't see the other partition at all.

Namespaces are not pre-declared — they spring into existence on first upsert and vanish once emptied (or via explicit delete). The **default namespace** is the unnamed partition (`""`) that operations route to when you omit the `namespace` parameter; production multitenant systems should generally avoid ever using it, always passing an explicit tenant-scoped name.

Under the serverless architecture, each namespace's records are stored as a distinct storage **segment**. A query against namespace A only ever fetches A's segments. This produces a powerful cost property: **query cost scales with namespace size, not index size.** With T tenants of N vectors each (T×N total), a namespace-scoped query costs roughly proportional to N; the same query under metadata-filtering-in-one-namespace costs proportional to T×N because the whole namespace gets scanned and (T-1)×N of it discarded. At 1,000 tenants that's a 1,000× cost difference per query — the reason namespace-per-tenant is the recommended default pattern for multitenant SaaS.

The sharpest edge on this primitive: **you cannot query multiple namespaces in one API call.** There's no `namespaces: [...]` parameter. If you need cross-tenant search (an admin dashboard, say), you must either issue N parallel queries and merge results in your application, maintain a duplicate "global" namespace mirroring everything with a `tenant_id` metadata field, or abandon namespaces for metadata filtering entirely and accept the higher per-query scan cost. This is the central **decision** at this level: namespace-per-tenant gives hard isolation and cheap scoped queries but sacrifices cross-tenant querying; a shared namespace with a `tenant_id` metadata field allows cross-tenant analytics but scans the full shared space every time and relies on application code never forgetting the filter — a footgun if omitted. If you're unsure which you'll need, default to metadata filtering — you can always carve out namespaces later for a high-volume tenant, but you can't retroactively collapse namespaces into metadata without re-upserting everything.

Tenant offboarding with namespaces is clean: for small namespaces call `delete(delete_all=True, namespace=...)`; for large ones (millions of vectors), delete in ID batches (~100–200 at a time) rather than trusting `delete_all` to be instantaneous, then confirm removal via `list_namespaces()`. Also watch for namespace naming collisions across environments (prefix with `prod-`/`staging-`/`dev-`) and namespace sprawl (one namespace per end-user rather than per tenant can balloon into millions of tiny namespaces — check plan limits, and consider combining coarser namespaces with metadata filtering for ultra-fine-grained isolation).

**Prove it:** Reorganize your rung-2 data into two tenant namespaces; prove a query against tenant A's namespace never surfaces tenant B's records; write a short decision note on namespaces vs. `tenant_id` metadata for your own access pattern.

---

## Level 6 — The Serverless Model: Storage/Compute Separation and Latency

**Capability:** Describe how serverless Pinecone separates storage from compute, trace the write and read paths, and reason about where latency and cost actually come from.

**Concepts in this level's cluster:** storage-compute separation, object storage, LSM-style write path (WAL → slabs → compaction), freshness layer, cache hierarchy (RAM → SSD → object storage), geometric partitioning, cold starts, cloud/region choice, Dedicated Read Nodes, RU/WU/storage billing.

**Teaching**

Two operating models, one analogy: **pod-based (legacy)** is a permanently rented private reading room — fixed shelves, a live-in librarian, fixed monthly rent regardless of use, immediate service because everything's on hand, but you must move to a bigger room (or split across rooms) if your collection outgrows it. **Serverless (current default)** is a warehouse library: books live in a vast archive (object storage, e.g. S3), a shared pool of librarians is dispatched on demand, frequently-requested books sit on a rolling cart near the front (local SSD cache), you pay only for what you store and retrieve, and capacity scales automatically — but the very first fetch of a rarely-requested book might take longer while it's retrieved from the archive.

Pod-based indexes co-located compute and storage on dedicated VMs (`s1`, `p1`, `p2` types); the whole index lived in RAM, delivering roughly 30ms P99 latency, but cost was fixed regardless of usage and scaling meant manual resizing. As of 2025 pods are legacy and unavailable to new customers.

**The write path** follows an LSM (Log-Structured Merge tree) philosophy, the same family of techniques used by RocksDB and Cassandra: (1) the upsert is first written to a durable **Write-Ahead Log (WAL)** on object storage, and Pinecone acknowledges the request (in well under 100ms) right after this — before any indexing happens; (2) an index builder writes WAL entries into an immutable **L0 slab** using fast, approximate indexing (scalar quantization, random projections) — speed over optimality; (3) L0 slabs are **immediately queryable** the moment they're prewarmed to executors — there's no "rebuild" gate; (4) background **compaction** merges roughly 10 L0 slabs into a better-indexed **L1 slab** (graph/partition-based structures), and L1s merge into L2s, each level producing fewer, larger, better-recall files, with the new merged slab prewarmed before the old ones retire. This produces **write amplification**: each vector gets physically rewritten at each compaction level it passes through — the architectural cost of getting both fast ingestion and good query performance. A small in-memory **freshness layer** holds vectors from the WAL not yet promoted to L0, so queries can merge it in and see fresh writes with minimal delay without write-blocking.

**The read path**: a query is routed to an executor for your index/namespace; the executor enumerates which slabs belong to that namespace (namespace isolation is cheap precisely because there's no cross-namespace data to wade through); **geometric partitioning** means only slabs whose spatial regions plausibly contain the top-k neighbors get loaded, not the whole index; for each slab needed, the executor checks a cache hierarchy — RAM (fastest) → local SSD (fast) → object storage (slow — this is the **cold-start** scenario and the primary source of tail latency); multiple executors may scatter-gather across partitions in parallel and merge to a global top-k.

Cloud and region (`aws`/`gcp`/`azure`, e.g. `us-east-1`) are chosen at index creation and are **permanent**. Co-locate your application and index in the same region — a mismatch (e.g. app in `us-east-1`, index in `eu-west-1`) adds tens of milliseconds of pure network penalty on every single query, invisibly, until you check P99. Region choice also affects data residency compliance and egress cost.

Late 2025 introduced **Dedicated Read Nodes (DRN)**: provisioned, exclusive read capacity layered on top of the serverless write/storage foundation — writes and storage stay serverless, but reads get dedicated RAM/SSD/compute for consistent low latency at sustained high QPS. Pricing is hourly and fixed per node rather than per read unit, which changes the economics for high, steady read volume (versus bursty traffic, where on-demand serverless wins).

**Billing** has three dimensions mapping directly onto the architecture: **storage** (per GB/month for vectors + metadata at rest — cheap, object storage is the least expensive tier), **Write Units (WU)** (per KB of upsert payload, with a per-request minimum — meaning many small upserts are proportionally pricier than batched ones), and **Read Units (RU)** (scales with namespace size searched, with a per-query minimum — larger namespaces cost more per query because more slabs must be consulted, directly tying namespace design back to your bill). Always check current pricing pages for exact figures; the architecture is stable, the numbers are not.

**Prove it:** Diagram the serverless write path (upsert → WAL → L0 slab → immediate queryability → compaction to L1/L2) and read path (query → executor → cache hierarchy → scatter-gather → merge); write a paragraph on when serverless saves money over fixed pods (bursty traffic) and one scenario where latency spikes (a cold, infrequently-queried namespace with no DRN).

---

## Level 7 — Relevance Tuning: top-k, Recall vs. Precision, and the ANN Tradeoff

**Capability:** Understand ANN's approximate-not-exact tradeoff, tune `top_k` deliberately, and measure relevance with a real offline evaluation harness rather than eyeballing results.

**Concepts in this level's cluster:** ANN vs. exact k-NN, HNSW (conceptually), top-k's dual role, the recall/latency/cost triangle, labeled query sets, recall@k, precision@k, MRR, NDCG@k, "retrieve wide then narrow," diagnosing bad results.

**Teaching**

At the scale of millions to billions of vectors, exact nearest-neighbor search — comparing a query against every stored vector — is computationally prohibitive. Pinecone instead performs **Approximate Nearest Neighbor (ANN)** search: internally, index structures (graph-based approaches such as HNSW are the general technique in this space) divide the vector space into navigable regions, and at query time the algorithm traverses toward promising neighborhoods while pruning others early. You trade a small, controlled probability of missing a truly-nearest vector for latency that stays roughly logarithmic rather than linear with index size — a deliberate, defensible engineering tradeoff, not a bug.

`top_k` does two jobs at once, and conflating them is the most common mistake at this level. First, it's your **precision budget**: if you retrieve 10 vectors and hand all of them to an LLM as context, every slot matters. Second, it **influences recall mechanically**: because ANN traversal explores a fixed neighborhood, asking for more results forces the algorithm to explore more of the graph, making it less likely to miss a relevant item. This is why the standard RAG pattern is **retrieve wide, then narrow**: fetch `top_k=50` to maximize recall, then rerank or filter down to the 5 you actually use (reranking is rung 8's subject).

Three things pull against each other — the **recall/latency/cost triangle**: more recall wants a larger `top_k`, which costs latency and data transfer; lower latency wants a smaller `top_k`, which costs recall; lower cost fights both. There's no free lunch; your job is finding the operating point that satisfies your actual SLA, and that requires *measuring*, not guessing.

An offline **evaluation harness** has three parts: (1) a **labeled query set** — queries paired with manually- or log-derived ground-truth relevant document IDs (30 queries shows trends; 100 gives confidence); (2) retrieval runs at each candidate `top_k`; (3) metric computation. The metrics:

- **Recall@k** = |relevant ∩ retrieved_top_k| / |relevant| — the fraction of what matters that you actually found.
- **Precision@k** = |relevant ∩ retrieved_top_k| / k — the fraction of what you retrieved that's actually relevant; in RAG this is literally "how much noise am I feeding the LLM."
- **MRR (Mean Reciprocal Rank)** = mean of 1/(rank of first relevant result) across queries — rewards surfacing a relevant item near the top; most informative when there's one clearly-correct answer per query.
- **NDCG@k (Normalized Discounted Cumulative Gain)** = DCG@k / IDCG@k, where DCG discounts relevant items logarithmically by rank — rewards both finding relevant items *and* ranking them high; the richest signal when relevance is graded rather than binary.

A practical minimal harness uses recall@k (did we find the goods) plus MRR (did we surface them near the top); NDCG@k adds more signal with graded labels. A realistic sweep table often shows steep recall gains from `top_k=5` to `top_k=20`, then diminishing returns beyond `top_k=50` — a pattern you can use to defend a chosen operating point ("retrieve wide at 20-50, rerank to 5") with numbers, not vibes, in a design review.

When results look bad, the ANN algorithm is rarely the culprit. A diagnostic checklist: relevant doc never retrieved → check metric matches your model; scores all cluster mid-range with no clear winners → check dimension/model mismatch (embed a doc verbatim as a query — it should score near 1.0 against itself); good doc exists but in the wrong namespace → check namespace routing; broad queries fine but specific ones bad → chunks are too large; specific queries fine but paraphrases bad → query phrasing mismatch (consider HyDE — Hypothetical Document Embeddings — which embeds an LLM-generated hypothetical answer instead of the raw question to bridge the phrasing gap); filter removes everything → the filter is over-restricting the candidate pool. A key distinction: Pinecone's internal ANN recall benchmark (how often it finds the mathematically nearest vectors) is a completely different number from your *system* recall (how often the semantically relevant documents for your real queries come back) — embedding model choice, chunking, query phrasing, and filters sit between you and the right answer, and are almost always the bigger contributors to failure than the ANN algorithm itself.

**Prove it:** Build a labeled eval set of at least 10 queries with known-relevant ids; sweep `top_k` across [5, 10, 20, 50]; compute recall@k at each value; justify a chosen `top_k` for a RAG use case using the numbers.

---

## Level 8 — Hybrid Search, Sparse Vectors, and Reranking

**Capability:** Recognize where dense-only search fails (exact terms, codes, acronyms) and architect a retrieve-wide-then-rerank pipeline combining dense and sparse signals.

**Concepts in this level's cluster:** sparse vectors, `pinecone-sparse-english-v0`, the hybrid-index dotproduct requirement, alpha weighting, integrated inference (`pc.inference.embed`/`rerank`), cross-encoder reranking, Reciprocal Rank Fusion.

**Teaching**

Dense embedding models are trained on general text and excel at meaning, but they routinely smear exact terms — product codes, drug names, legal citations, rare acronyms — into semantically neighboring but wrong concepts. A doctor searching "SGLT2 inhibitor contraindicated in eGFR < 30" wants the literal string "SGLT2" and a numeric threshold near 30; dense search alone might surface ACE inhibitors and general nephrology because those concepts are nearby in embedding space. This isn't an edge case — it's the everyday reality of technical, legal, medical, and product-catalog search.

A **sparse vector** is the fix: a dictionary of `{token_id: weight}` pairs where only tokens actually present in the text get nonzero entries — out of a 50,000-token vocabulary, a document might have only 80 nonzero entries. Classic BM25 computes weights from term frequency and inverse document frequency. Pinecone's hosted sparse model, **`pinecone-sparse-english-v0`**, goes further: built on the DeepImpact architecture, it uses a transformer to estimate each token's *contextual* importance, so a rare term like "SGLT2" gets appropriately high weight even without much training exposure to it. At query time, sparse retrieval scores a document by summing weights of every query token present in it — mathematically a dot product over the nonzero intersection of two sparse vectors.

**Hybrid search** runs dense and sparse queries together and fuses the scores. Pinecone enforces one hard rule here: **a hybrid index must use `metric="dotproduct"`** — not arbitrary, since both dense and sparse scores reduce to dot products and can only be principled combined that way; cosine can't be combined with sparse scores without extra normalization. When upserting, you provide both `values` (dense) and `sparse_values` (`{indices, values}`). The combined score is `alpha * dense_dot_product + (1 - alpha) * sparse_dot_product`. **Alpha is not a Pinecone API parameter** — you implement it client-side by scaling the dense vector by `alpha` and the sparse values by `(1 - alpha)` before sending the query. `alpha=1.0` is pure dense, `alpha=0.0` is pure sparse; tune per query type, starting around 0.5–0.75 and dropping toward 0.5 for jargon-heavy domains.

**Integrated inference** (`pc.inference.embed(...)`, `pc.inference.rerank(...)`) lets you generate dense embeddings, sparse embeddings, and reranking scores through the same Pinecone API key and infrastructure — no separate model server to run. Available models include `pinecone-sparse-english-v0`, several dense models, and rerankers like `pinecone-rerank-v0`, `cohere-rerank-3.5`, and `bge-reranker-v2-m3` (check current docs — the catalog expands). A subtlety: many models encode passages and queries asymmetrically, so always pass `input_type="query"` for the user's search string and `input_type="passage"` for corpus documents.

A **cross-encoder** reranker takes a (query, document) pair as one concatenated input and outputs a single relevance score, seeing both texts jointly — it catches subtleties like negation and numeric-range agreement that a bi-encoder (which embeds separately) misses entirely. The cost is O(n) per candidate, so it only runs over a shortlist, typically 100–500 candidates, never the full index. The resulting two-stage architecture (a **cascading retrieval** pattern): full index → hybrid retrieval → top 100–200 candidates → cross-encoder rerank → top 5–20 shown to the user. Reranking is a precision layer — it cannot recover recall the first stage already lost, but it dramatically improves the *ranking* of what was found.

An alternative fusion technique to alpha-weighting is **Reciprocal Rank Fusion (RRF)**: sum `1/(k + rank)` for each document across both ranked lists (k commonly 60). RRF operates on ranks rather than raw scores, so it sidesteps any concern about dense and sparse scores living on different scales — at the cost of needing both retrieval passes to finish before fusing, and being slightly more complex to implement than the convex alpha combination.

Critically, hybrid search's value only shows up on **keyword-heavy queries** — exact terms, codes, acronyms. If your evaluation set is all paraphrase-style queries, dense-only will look just as good, and you'll wrongly conclude hybrid isn't worth the complexity. Build your evaluation set deliberately to include the query types where exact matching actually matters.

**Prove it:** Identify a query set where dense-only search measurably fails on exact-term queries; add a sparse signal (hosted or BM25) plus a reranking pass; show the keyword-heavy queries now rank the correct result higher versus dense-only.

---

## Level 9 — Freshness, Updates at Scale, and Cost Control

**Capability:** Design an update strategy for a continuously-changing corpus (incremental upserts, metadata-only updates, deletes, full model migrations) and build a cost model naming every billing driver with concrete levers to reduce spend.

**Concepts in this level's cluster:** full vs. partial update, bulk operations by metadata filter, delete by ID, read-after-write / eventual consistency, the Import API, the shadow-index model-migration pattern, storage/WU/RU cost drivers, dimension as the biggest cost lever.

**Teaching**

Every record has three mutable parts — ID, values, metadata — and the right update mechanism depends on which one changed. **Full replacement via `upsert`** is idempotent on ID: an existing id gets entirely overwritten (values *and* metadata). This is correct when the source content changed and needs a fresh embedding, or when you're swapping models. **Partial update via `update`** with `set_metadata` changes *only* specified metadata fields, leaving values untouched and — critically — skipping the embedding API call entirely. Treating every changed record as a full upsert when most changes are metadata-only (e.g. a `status` flip from draft to published) is the single most common source of wasted embedding spend in production; classify changes before processing them. Pinecone also supports **bulk operations by metadata filter** — update-by-metadata, delete-by-metadata, fetch-by-metadata — useful for cohort operations like tenant offboarding or content moderation sweeps, versus **delete by ID** for precise single-record removal. (Note from rung 10: serverless does *not* support delete-by-metadata in all configurations for access-revocation flows — track an explicit `{doc_id → [chunk_ids]}` mapping in your ingest log so you can always fall back to ID-based deletes.)

Pinecone is **eventually consistent**: an upsert returning HTTP 200 means the data was *received*, not necessarily *indexed and queryable* yet. Newly upserted records typically become queryable within seconds, but this window isn't formally guaranteed and can stretch under heavy write load. Practically: don't write-then-immediately-query in a tight synchronous loop expecting determinism; build a short polling window for critical paths; treat flaky "just-written" integration tests as expected behavior requiring a wait, not a race-condition bug.

For large-scale ingestion — initial backfills, full re-embeds, nightly batch refreshes — the per-record `upsert` API isn't the right tool; per-call overhead adds up. The **Import API** reads Parquet files directly from S3-compatible object storage as an asynchronous job, bypassing per-call HTTP overhead, at reportedly much lower cost per record than upsert-based ingestion (Pinecone has cited figures like ~6x — verify current numbers). Constraints to know: roughly 1 TB or 100M records per job (whichever hits first), up to ~100 namespaces per job via Parquet subdirectory structure, and a minimum job duration around 10 minutes even for small datasets — so it's the right tool above a size threshold (roughly 100K+ records), not for small daily deltas.

**Model migration** is the highest-stakes update event: old and new-model vectors cannot coexist meaningfully in one index (even if dimensions happen to match, the coordinate spaces are unrelated and similarity between them is meaningless). The rollout pattern is the **shadow index**: (1) provision a new index for the new model's dimension/metric, versioned in its name (e.g. `articles-v2`); (2) re-embed the full corpus into it via the Import API while the live index keeps serving production traffic; (3) keep applying daily incremental updates to *both* indexes so the shadow doesn't fall behind during a multi-day re-embed; (4) validate the shadow against your L7 evaluation harness, gating cutover on a minimum quality delta; (5) atomic cutover — flip a config/alias, not a code deploy; (6) monitor and hold the old index warm for 24–48 hours in case of rollback; (7) decommission the old index once confident.

The **serverless cost model** has three axes, purely consumption-based with no pre-provisioned capacity to size: **storage** (per GB/month — a function of record count × dimension × 4 bytes/float + metadata overhead, plus extra overhead for indexed metadata fields); **write units (WU)** (per upsert/update/delete, roughly proportional to data written, with per-request minimums that penalize many tiny writes over batched ones); **read units (RU)** (per query, dominated by **namespace size** searched — a query against a 10 GB namespace costs roughly 10× a query against 1 GB, because more data must be traversed). A subtlety worth internalizing: reducing `top_k` does *not* proportionally reduce RU cost, because RU is driven by namespace size scanned, not results returned — it reduces payload size and downstream reranking compute, but the cost lever for RU is namespace size, not top_k. **Dimension is the single most powerful architectural cost lever**: halving dimension roughly halves storage and write cost and meaningfully reduces read cost too — worth evaluating a learned projection (PCA or a trained linear layer) down from, say, 3072 to 1024 dimensions if quality holds.

**Prove it:** Design an update strategy for a corpus with daily changes — what gets upserted, what gets deleted, how a full model migration rolls out without downtime — plus a cost model naming each driver and one concrete lever (e.g. reducing dimension, pruning namespaces) that would meaningfully cut spend.

---

## Level 10 — Architecting Production Vector Search Inside a RAG System

**Capability:** Integrate every prior concept into a single, defensible production RAG retrieval architecture — chunking, embedding model choice, index/namespace/metadata schema, hybrid retrieval + reranking pipeline, access control, evaluation loop, freshness, and a cost/latency budget.

**Concepts in this level's cluster:** the full retrieval pipeline (embed → ANN → fuse → rerank → assemble context), chunking strategy, embedding model versioning, index/namespace topology as access-control design, metadata schema design, two-layer access control, offline + online evaluation, ingest pipeline design, latency and cost budgets, failure modes, Pinecone vs. alternatives.

**Teaching**

A production retrieval layer is not one API call — it's a pipeline of transformations, each with its own failure mode and cost center: user query → query pre-processing (rewriting, HyDE, sparse encoding) → dense (+ sparse) embedding → Pinecone retrieval (namespace routing, metadata pre-filter, ANN search, hybrid blending) → reranking (cross-encoder narrows top-50 to top-5) → context assembly (dedup, parent-document fetch, citation attachment, token-budget enforcement) → LLM prompt → answer with citations. Every arrow is a decision point you should be able to defend explicitly at a design review.

**Chunking** is the highest-leverage decision in the whole stack — get it wrong and no embedding model or reranker fixes it. Rules of thumb: prose gets 300–600 tokens with 10–15% overlap (overlap prevents severing context at boundaries); code/FAQs/tables get smaller chunks (100–300 tokens), ideally at function/class boundaries rather than raw token counts; long-form documents benefit from **hierarchical chunking** — index both a fine paragraph-level chunk (for precise retrieval) and a coarser section-level summary (fetched as parent context after retrieval); tables should stay as Markdown tables in the chunk, not be stripped. Store position metadata (doc ID, section title, chunk index) alongside every vector for citation and parent-fetch. Validate a sample of chunks with a human or LLM judge asking "is this self-contained enough to be usefully retrieved?" — fix the chunker if more than ~20% fail.

**Embedding model choice** is a load-bearing architectural constraint, not a config knob — like a database schema, changing it later means re-embedding everything. Selection criteria: the dimensionality/latency tradeoff (higher dims carry more signal but cost more per query and per stored vector); MTEB benchmark fit for your specific domain (general leaders can underperform on legal/medical/code corpora — check domain-specific BEIR subsets); input token limit (constrains max chunk size); vendor lock-in surface (hosted APIs vs. self-hosted models like BGE/E5-Mistral, trading per-token cost for operational burden). Version-pin every vector's metadata with `embedding_model: "name-v1"`, and on model upgrade use the shadow-index pattern from rung 9 with an atomic alias swap — never mix vectors from two model versions in one index. Monitor for **embedding drift** by tracking the production distribution of top-1 cosine scores; a sudden shift (e.g. mean dropping from 0.82 to 0.71) signals either query-distribution shift or a model change underneath you.

**Index and namespace topology *is* your access-control design.** For most systems, use **one index per embedding model** (never per-tenant or per-product — that's what namespaces are for), because cross-index queries require application-level fan-out and merging, while all vectors sharing one index guarantees they're comparable in the same coordinate space. A namespace pattern like `{tenant_id}__{product_line}__{env}` gives hard tenant isolation with no filter required to prevent cross-tenant bleed, clean namespace-level offboarding, and safe staging/prod separation — at the cost of needing application-level fan-out for any cross-tenant search, which should be designed into the API contract explicitly rather than bolted on later.

A well-designed **metadata schema** is a versioned contract: keep low-cardinality fields (`language`, `content_type`, `access_level`, `tenant_id`) as your filter fields; store timestamps as Unix epoch integers (Pinecone's numeric range filters work on numbers, not ISO strings); carry `embedding_model` for migration safety; carry a `chunk_hash` (e.g. SHA-256 of the chunk text) so your ingest pipeline can skip re-embedding unchanged content — this is the single most effective ingest-side cost lever. Respect the metadata size limit (~40 KB — verify current figure) by keeping long free text in your source-of-truth store and referencing it by ID.

**Access control in RAG is a security boundary, not a relevance hint.** Enforce it in two layers: namespace routing (primary — computed server-side from the authenticated session, never trusted from client input) restricts which partition is even queried; a metadata filter on `access_level` (secondary) catches cases where one namespace holds mixed access tiers. Never let a client supply the namespace or filter values directly. Deletion for access revocation requires an ID-based approach (serverless doesn't reliably support delete-by-metadata-filter for this) — design your ID scheme with a `{doc_id → [chunk_ids]}` mapping from day one so revocation is always executable.

**The evaluation loop is non-negotiable, not optional polish.** Offline: build a golden dataset of 200–500 (query, expected_chunk_ids) pairs; track recall@k as your primary metric (target ≥0.80 at k=5 is a reasonable bar), MRR, and NDCG for graded relevance; run this before every embedding model upgrade, chunking change, and alpha change, and gate CI deploys on regressions. Online: track implicit signals (latency, thumbs-up/down, rapid rephrasing as an implicit failure signal), sample production traffic through an LLM-as-judge for faithfulness and relevance (frameworks like RAGAS help, but have documented failure modes on adversarial/ambiguous cases — never gate deploys on LLM-judge scores alone; use human-labeled golden sets as ground truth and LLM-judge only as a cheap continuous signal), and log the cosine-score distribution to catch drift.

The **ingest pipeline** is an engineering surface equal in importance to retrieval: detect changes via a `last_modified` timestamp (not a full-scan poll), deduplicate via chunk-hash lookup before re-embedding, batch embeddings (100–500 chunks per call), and propagate deletes when source documents or chunks disappear — tracked explicitly, not assumed. Set and measure a freshness SLA (e.g. "queryable within 5 minutes of a CMS update").

Finally, write down a **latency budget** (e.g. p50 target ~150ms: query rewriting ~20ms, dense embedding ~30ms, sparse encoding ~5ms, Pinecone query ~40ms, reranking ~80ms, context assembly ~5ms — note that in practice the reranker, not Pinecone itself, is almost always the bottleneck) and a **cost budget** (Pinecone read units, storage, embedding API, reranker API, each with a named lever — deduplicate at ingest, cache repeat-query embeddings, tune top_k down as far as recall allows, use a smaller embedding model where the domain permits). Know the common failure modes cold: mixing embedding model versions in one index (meaningless cross-model scores — always shadow-index and swap); trusting client-supplied namespace/filter values (a security hole); setting top_k too low before reranking (the reranker can only ever surface the best of what it's given); underestimating reranker latency (100–200ms is common and easy to miss until load testing); no delete-on-revocation path; evaluating only at launch and never again as data and query distributions drift.

Pinecone is the right tool when you need managed, scalable ANN search without operating infrastructure yourself, with enterprise compliance built in. Evaluate alternatives — pgvector (Postgres-native, simple ops, tight SQL integration), Qdrant (self-hosted, fast, more control), Weaviate (built-in hybrid search, graph capabilities), Chroma — when you need lower cost at very high volume, tighter latency guarantees, or more control over the ANN algorithm itself. The pipeline stages you've designed here are largely portable across all of them; only the client SDK changes.

**Prove it:** Produce an architecture document covering: (1) a full pipeline diagram (ingest → embed → index → hybrid retrieve → rerank → context assembly); (2) the index/namespace/metadata schema with access-control design; (3) embedding model and metric choice with rationale; (4) the eval plan (metrics, labeled set, cadence); (5) the freshness/update strategy; (6) a cost and latency budget with tradeoffs — written to survive a skeptical staff engineer's questions.

---

## Glossary

**Alpha (hybrid search parameter)** — A 0.0–1.0 weight blending sparse and dense scores in a hybrid query; 1.0 is pure dense, 0.0 is pure sparse. Implemented client-side by scaling vector values, not as a native API parameter.

**ANN (Approximate Nearest Neighbor)** — A search algorithm class finding vectors close to (not guaranteed exactly) the true nearest neighbors, trading a small recall loss for large speed gains at scale.

**Background Merge (compaction)** — Pinecone's continuous process consolidating smaller slabs into larger, better-indexed ones; applies tombstones and amortizes indexing cost.

**Backfill** — (Re-)writing a large batch of records, typically at first index population or after a model version change.

**BM25** — Best Match 25; a classical TF/IDF-style keyword ranking function underlying sparse retrieval.

**Cascading Retrieval** — A multi-stage pipeline where a fast broad first stage (ANN) feeds a slower precise second stage (reranking).

**Chunking** — Splitting long documents into smaller segments before embedding, because embedding models have fixed max input length. Chunk size/overlap are critical RAG hyperparameters.

**Cold start** — A latency spike when a needed slab isn't cached on SSD/RAM and must be fetched from object storage.

**Context window** — The max tokens an LLM can process per call, including prompt and retrieved passages.

**Cosine similarity** — Distance metric measuring the angle between vectors, ignoring magnitude; `(A·B)/(|A||B|)`; range roughly [0,1] for text embeddings; higher = more similar.

**Cross-encoder** — A reranking architecture taking a (query, document) pair as one input and outputting a relevance score directly; more accurate than bi-encoders, far slower — used only on shortlists.

**Default namespace** — The unnamed partition (`""`) operations route to when no namespace is specified.

**Delete** — Marks records for removal; writes a tombstone under the LSM architecture rather than immediate erasure.

**Dense vector** — A vector where nearly all dimensions are nonzero, encoding holistic semantic meaning.

**Dimension** — The number of floats in a vector; must exactly match the index's declared dimension; immutable after index creation.

**Distance metric** — The function comparing vectors: cosine, dot product, or Euclidean in Pinecone. Fixed at index creation.

**Dot product** — `Σ(Aᵢ×Bᵢ)`; sensitive to magnitude as well as direction; unbounded; required for sparse/hybrid indexes.

**Embedding** — A numerical vector representation of content produced by a model, encoding semantic meaning as geometric position.

**Embedding drift** — Distribution shift in embeddings over time, typically from model retraining/replacement, degrading retrieval quality for the mismatched vectors.

**Embedding model versioning** — Tagging stored vectors with the model version that produced them, typically via metadata, to manage drift and migrations.

**Euclidean distance (L2)** — Straight-line distance; lower raw value = more similar; Pinecone inverts this before returning `score` so higher-returned-score-is-better still holds.

**Evaluation harness** — A framework running a labeled query set against an index and computing recall@k/NDCG@k/MRR for offline benchmarking.

**Fetch** — Exact-ID lookup, no similarity math; namespace-scoped like all other operations.

**Freshness** — How quickly upserted/deleted records become visible to queries; Pinecone is eventually consistent, typically within seconds.

**High-cardinality filter** — A metadata filter on a field with many distinct values (e.g. `user_id`); can be expensive when unselective.

**Hosted embedding model** — A model served via Pinecone's Inference API so you don't run your own embedding infrastructure.

**Hybrid search** — Combining dense (semantic) and sparse (lexical) retrieval in one query, fused via alpha-weighting or RRF.

**Index** — Pinecone's top-level storage container; fixed dimension, metric, and type; can hold multiple namespaces.

**Integrated inference** — Pinecone's feature letting embedding generation and reranking happen via the same API, without a separate inference provider.

**Labeled query set** — Queries paired with ground-truth relevant document IDs, used for offline evaluation.

**LSM Tree** — Log-Structured Merge tree; the storage pattern underlying Pinecone serverless, where writes are sequential appends later compacted in the background.

**Memtable** — The in-memory write buffer used before data flushes to a persistent slab.

**Metadata** — Key-value data attached to a record (string/number/boolean/list-of-strings) used for filtering, not similarity.

**Metadata filtering** — Restricting query results to records matching a boolean condition on metadata; Pinecone pre-filters before the ANN search.

**MRR (Mean Reciprocal Rank)** — Mean across queries of 1/(rank of first relevant result); best for single-correct-answer scenarios.

**Multitenancy** — Serving multiple distinct customers from one shared index with strict data isolation, typically via namespaces.

**Namespace** — A logical partition inside an index providing physical isolation; every operation targets exactly one; cannot be queried cross-namespace in one call.

**Nearest Neighbor Search** — Finding the vector(s) most similar to a query vector; exact search is O(n) and impractical at scale, hence ANN.

**NDCG@k** — Normalized Discounted Cumulative Gain; rewards relevant documents appearing earlier, handling graded and multi-relevant scenarios.

**Normalization (L2)** — Scaling a vector to unit length so cosine and dot product produce identical rankings.

**Object storage** — The underlying blob-storage persistence layer (e.g. S3) for serverless indexes; enables storage/compute separation.

**Pod-based Index** — Legacy index type with co-located compute/storage on dedicated pods; unavailable to new customers as of 2025.

**Post-filtering** — Applying a filter after ANN search runs (not Pinecone's approach); can return fewer than top_k results for selective filters.

**Precision** — Fraction of returned results that are actually relevant; trades off against recall.

**Pre-filtering** — Pinecone's approach: metadata filter applied before/during the ANN search, avoiding post-filtering's under-recall problem.

**Query** — The similarity-search operation; takes a vector (+ optional sparse vector, filter, namespace) and returns top-k scored matches.

**Quota** — Per-plan limits on indexes, storage, RU/WU consumption; check current docs for figures.

**RAG (Retrieval-Augmented Generation)** — Retrieving relevant documents from a vector database and injecting them into an LLM prompt to ground generation in external knowledge.

**Read-After-Write** — Whether a write is immediately visible to a subsequent read; Pinecone is eventually consistent, not strictly read-after-write.

**Read Units (RUs)** — Billing unit for query/fetch/list ops; scales primarily with namespace size searched.

**Recall** — Fraction of true nearest neighbors an approximate search actually returns.

**Recall@k** — Fraction of relevant documents appearing within the top-k results, averaged across a labeled query set.

**Record** — The atomic stored unit: ID + dense vector (+ optional sparse vector) + optional metadata.

**Region** — The cloud provider's geographic hosting location for an index; chosen at creation, permanent; affects latency and compliance.

**Reranking** — A post-retrieval step re-scoring a shortlist with a more expensive, more accurate model (typically a cross-encoder).

**Serverless Index** — Pinecone's current default index type; storage and compute fully decoupled and elastic; billed per unit consumed.

**Slab** — The immutable storage file unit in serverless architecture, holding vectors, metadata, and index structures for its records.

**Sparse Vector** — A vector where most dimensions are zero, representing lexical/keyword features as `{index: value}` pairs.

**Sparse-Dense Vector** — A record carrying both dense and sparse embeddings for hybrid search.

**Storage-Compute Separation** — The architectural principle of storing data cheaply in object storage while running elastic, stateless compute separately.

**Tenant Isolation** — The guarantee that one tenant's data can't be accessed via another tenant's queries; strongest via namespaces, weaker (filter-dependent) via metadata tagging.

**Tombstone** — An internal marker recording a deleted vector ID, resolved during background slab compaction.

**Top-k** — The number of results a query returns; larger values increase recall opportunity and downstream reranking material at the cost of more data transferred.

**Upsert** — Insert-or-fully-replace by ID; the primary write operation; no separate "update" verb for full records (use `update` for metadata-only changes).

**Vector Embedding** — See Embedding.

**Vector ID** — The user-supplied unique string identifying a record within a namespace.

**Write Units (WUs)** — Billing unit for upsert/update/delete operations on serverless indexes; scales with payload size, with a per-request minimum.
