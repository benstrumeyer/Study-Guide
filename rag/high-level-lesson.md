---
title: "RAG — Retrieval-Augmented Generation: The Full Ladder in One Lesson"
tags: [rag, ml, study-guide, standalone-lesson]
---

# RAG — Retrieval-Augmented Generation: The Full Ladder in One Lesson

RAG (Retrieval-Augmented Generation) is the practice of giving a language model access to an external knowledge source at inference time instead of relying only on what got baked into its weights during training. The core loop is simple to say and deep to master: **retrieve relevant text from a store, inject it into the prompt, generate an answer grounded in that text.** Every piece of that loop — chunking, embeddings, indexing, retrieval fusion, reranking, prompt assembly, evaluation, hallucination control, production architecture — has real depth, and the depth compounds: weak chunking caps what retrieval can find; weak retrieval caps what the model can ground on; weak grounding caps what evaluation can trust.

By the end of this lesson you will be able to: explain why RAG exists and when it's the wrong tool; build a working end-to-end pipeline; choose and defend a chunking strategy, an embedding model, and a vector store for a given corpus; build hybrid retrieval with reranking; construct prompts that stay grounded and cite sources; measure retrieval and generation quality independently; diagnose and fix the four classes of RAG failure; and architect a production system with a real latency and cost budget, including when to escalate beyond naive RAG.

The ten levels build on each other like a spine: L1–L2 give you the concept and the skeleton pipeline; L3–L5 build the index (chunk → embed → store); L6–L7 build the retrieval-to-answer path (hybrid search, reranking, prompt assembly); L8–L9 build the feedback loop (measure, then fix); L10 assembles everything into a defensible production architecture.

**How to use this lesson:** Read it top to bottom once for the full arc, then treat each level as a reference to revisit. Ask me to go deeper on any concept, quiz you, or role-play a design review of your own RAG system — I have the full depth behind every term here, not just the summary.

---

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why RAG exists: parametric vs. non-parametric knowledge, RAG vs. fine-tuning vs. prompt-stuffing |
| 2 | Beginner | Walk the full pipeline end to end: ingest → chunk → embed → index → retrieve → (rerank) → generate |
| 3 | Novice | Choose and justify a chunking strategy for a given document type |
| 4 | Novice | Choose and justify an embedding model on your own corpus, not a leaderboard |
| 5 | Intermediate | Choose and tune a vector store / ANN index for your scale, with metadata filtering |
| 6 | Intermediate | Build hybrid (dense + sparse) retrieval with reranking and query transformations |
| 7 | Advanced | Assemble prompts that stay grounded, cite sources, and abstain correctly |
| 8 | Advanced | Build a golden eval set and measure retrieval and generation quality separately |
| 9 | Expert | Diagnose RAG failures by class and ship the matching guardrail |
| 10 | Master | Architect a production system: latency budget, cost model, freshness, and when to escalate |

---

## Level 1 — Beginner: Why RAG Exists

**Capability:** Articulate the core problem in plain English, distinguish RAG from fine-tuning and prompt-stuffing as different tools, and name situations where RAG is the wrong answer.

**Concepts in this level's cluster:** parametric knowledge, non-parametric knowledge, hallucination, knowledge cutoff, retrieve-then-generate loop, RAG vs. fine-tuning vs. long-context stuffing.

### Teaching

Think of a language model as a brilliant analyst who read everything up to a fixed date, then had their internet access permanently revoked. Everything they know is baked into their **parametric knowledge** — the weights learned during training. That knowledge is frozen at the **knowledge cutoff**. It cannot see documents that are private, cannot see anything that happened after the cutoff, and is uneven even within its training window — niche or specialized topics may be represented thinly.

When you ask this analyst something outside their memory, they don't have an internal "I don't know" signal — they have a signal for "produce the most likely next token," and they follow it even when the most likely token is wrong. That's a **hallucination**: fluent, confident, and false. It isn't random noise; it's the model doing exactly what it was trained to do, in a situation where it lacks the material to do it correctly. Three distinct failure modes drive this: **staleness** (facts changed after the cutoff), **privacy/access** (your internal documents were never in the training corpus), and **niche depth** (thin training coverage of a specialized area).

RAG's fix is almost embarrassingly simple: before asking the question, slip the relevant page under the door. The model now reads from evidence instead of memory. This is the **retrieve-then-generate loop**: (1) take the query, (2) retrieve relevant passages from an external corpus, (3) assemble them into the context window alongside the query, (4) let the model generate conditioned on that evidence. The model itself does no searching in this loop — retrieval and generation are separate systems, each doing what it's good at. This bridges **non-parametric knowledge** (information living outside the model — in documents, databases, APIs — updatable without retraining) with the model's fixed parametric knowledge.

RAG sits in a three-way decision space, and mixing these up is the most common beginner mistake:
- **RAG** — supplies facts at inference time. Use it when the right answer would change if the underlying data changed.
- **Fine-tuning** — changes the model's behavior, style, format, or reasoning pattern. It does *not* teach updatable facts; a fine-tuned model is still frozen at its new training snapshot. If someone's problem is "the model gives wrong or out-of-style answers," ask: would the correct answer change if the data changed? If yes, that's a RAG problem, not a fine-tuning problem.
- **Prompt/context stuffing** — dumping the whole corpus into a single long prompt. Cheap and simple for small corpora; expensive and imprecise at scale, and undermined by the fact that models don't attend uniformly to everything in a long context (more on this in Level 7's "lost in the middle").

RAG is the *wrong* answer when: the corpus comfortably fits in one prompt and you don't need retrieval precision; the task is purely stylistic (write in this tone) rather than factual; your retrieval signals are so noisy they'd underperform the model's own priors; or the question requires reasoning holistically across an entire corpus rather than pulling a few specific passages (a signal that you may eventually need something like GraphRAG — covered in Level 10 — rather than flat RAG).

A critical point: RAG does not eliminate hallucination in general. A model can still ignore, misread, or contradict good context. That's why retrieval quality and generation quality must always be measured as two separate problems — a theme that recurs at every level of this ladder, most explicitly in Levels 8 and 9.

**Prove it:** Take a question an off-the-shelf model gets wrong — private, recent, or niche. Answer it correctly by hand-pasting the relevant source passage into the prompt. Write one paragraph naming what the model lacked (the parametric gap) and what the pasted context supplied (the grounding) — this manual paste is exactly what an automated retriever does at scale.

---

## Level 2 — Beginner: The Pipeline End to End

**Capability:** Walk through all seven canonical stages, distinguish the offline index-time path from the online query-time path, and describe the data contract at each handoff.

**Concepts in this level's cluster:** ingest, chunk, embed, index/vector store, top-k retrieval, (rerank), generate; the two-path architecture; embeddings as a concept.

### Teaching

A RAG system is two paths that meet at the language model. The **offline/index-time path** runs once (or whenever your corpus changes): documents → chunk → embed → store as vectors. The **online/query-time path** runs on every request: query → embed → search index → retrieve top-k chunks → (optionally rerank) → assemble prompt → generate. Every stage has a strict data contract with the next: chunking feeds the embedder a piece of text; the embedder feeds the index a vector; the index feeds the retriever a nearest-neighbor search surface; the retriever feeds the prompt builder ranked chunks; the prompt builder feeds the generator a complete prompt.

Walking the seven stages concretely:

1. **Ingest** — load raw source material (text files, PDFs, web pages, database rows) into `Document` objects carrying both `page_content` and `metadata` (source filename, page number, date). Nothing clever happens here except deciding what metadata to capture — metadata is your only path to citations later.

2. **Chunk** — split each document into passages small enough to embed coherently. A whole 40-page PDF embedded as one vector would smear meaning across too many topics to be useful. (Level 3 goes deep on strategy; for now, any reasonable fixed size like 300–500 tokens lets you see the whole pipeline work.)

3. **Embed** — an embedding model (a transformer encoder) maps each chunk of text to a fixed-length vector — e.g., 1536 floats. Semantically similar chunks land near each other in that space. You call the embedding API once per chunk at index time, and once per query at query time — **the query and the chunks must be embedded with the same model**, because different models produce vectors in incompatible spaces.

4. **Index (store)** — persist vectors alongside their source text and metadata in a **vector store**. For small corpora (a few thousand chunks), an in-memory exact-search store is fine. At scale, approximate nearest-neighbor (ANN) indexes like HNSW take over (Level 5).

5. **Retrieve** — embed the query, ask the vector store for the **top-k** most similar chunks (k is typically 3–6 for a small corpus; higher when a reranker sits downstream). Distances (or similarities) come back with the results — lower cosine distance means more similar.

6. **(Optional) Rerank** — a first-pass retriever uses fast approximate distance; a reranker uses a slower, more precise model to re-score and reorder the top-k candidates (Level 6).

7. **Generate** — assemble a prompt: a system instruction to answer only from context, the retrieved chunks clearly delimited and labeled with source, and the user's question. The model reads the evidence and writes an answer; you display it alongside source metadata for a traceable citation.

The whole loop, in diagram form:

```
INDEX PATH (offline, runs once/on change)
  Documents → Chunk → Embed → Store in vector index

QUERY PATH (online, runs per question)
  Question → Embed → Search index → Top-k chunks → Assemble prompt → LLM → Answer + Sources
```

Common early mistakes: embedding the query with a different model than the chunks (the vectors live in incompatible spaces — comparing them is meaningless); re-indexing on every run instead of checking whether the collection already exists (produces duplicate chunks); confusing character counts with token counts (English prose averages roughly 4 characters per token, but this varies); ignoring the actual distance/similarity values and treating every top-k result as equally trustworthy; testing with a question the model could answer from its own training data, which gives false confidence that retrieval "worked"; and forgetting that an index goes stale the moment you add new documents without re-indexing.

**Prove it:** Build a minimal working RAG over a small folder of your own documents using an off-the-shelf embedding API and an in-memory or local vector store. It must ingest, chunk, embed, retrieve top-k, and return an answer with source passages visible. Draw the two-path diagram that matches your code.

---

## Level 3 — Novice: Chunking Strategies

**Capability:** Explain and compare fixed-size, recursive, structure-aware, sentence, and semantic chunking; understand overlap and the lost-context problem; know contextual retrieval and late chunking; treat chunk metadata as first-class.

**Concepts in this level's cluster:** fixed-size splitting, recursive character splitting, structure-aware splitting, sentence/paragraph splitting, semantic chunking, overlap, the lost-context problem, contextual retrieval, late chunking, chunk metadata, small-to-big retrieval.

### Teaching

The chunk is the atomic unit of retrieval. If the answer to a question spans a bad boundary, no amount of embedding-model or index sophistication will ever recover it — the information that would have made the chunk findable simply isn't in the vector. This is why chunking decisions dominate recall before you even touch the retrieval algorithm, and why a 2026 benchmark found the *same corpus* swinging retrieval recall by a wide margin purely by changing the splitting strategy: recursive 512-token splitting hit 69% accuracy on a set of academic papers, while the fancier semantic chunking on the identical corpus only hit 54% — because the document's own structure already matched what recursive splitting preserves. There is no universally best strategy; the right strategy is a property of your document type, discovered by measurement, not assumed by sophistication.

**The lost-context problem** is the specific failure this all revolves around: a chunk containing a pronoun ("this limitation"), a cross-reference ("see the table above"), or a term defined elsewhere carries a weaker, ambiguous embedding signal when read in isolation. This is worst in legal/contract documents (defined terms in a preamble, used throughout), technical docs (terms defined in an overview), academic papers (hypotheses in the abstract, elaborated later), and long narratives.

**Overlap** — repeating the tail of chunk N at the head of chunk N+1 — exists purely to keep a sentence that straddles a boundary from being silently stranded. The old "10–20% overlap is always good" heuristic is a starting point, not a law: a 2026 analysis found overlap provided no measurable benefit on certain benchmarks, and it always costs index size. Calibrate to your document's actual paragraph rhythm, not a fixed ratio — and never let a fixed overlap token count survive into an experiment with much smaller chunk sizes, where it can silently duplicate the whole chunk.

**The five strategies, in order of sophistication:**

1. **Fixed-size** (character/token count, optional overlap) — trivially fast, zero configuration, but ignorant of word/sentence/paragraph boundaries. Use only as a baseline or for pre-tokenized structured data like logs.

2. **Recursive character splitting** — tries paragraph breaks first, falls back to sentence breaks, then spaces, then characters, only recursing when a chunk still exceeds the size limit. This is the pragmatic default for general prose — LangChain's `RecursiveCharacterTextSplitter` with the separator chain `["\n\n", "\n", " ", ""]`, and a `.from_language()` variant with format-specific separators for Python, Markdown, HTML, etc.

3. **Structure-aware splitting** — exploits the document's own hierarchy: markdown headings, HTML tags, PDF pages/paragraph blocks. Critically, you should **prepend the heading path to each chunk's text before embedding** (e.g., "# Installation > ## Step 3: Configure the Database") — this alone can dramatically sharpen an otherwise ambiguous chunk's embedding signal. Best for structured technical docs, wikis, markdown knowledge bases.

4. **Sentence/paragraph splitting** — split on genuine sentence boundaries (via spaCy, NLTK, or a sentence-transformer's splitter), then group N sentences per chunk. A 2026 analysis found sentence-based chunking matched semantic chunking in quality up to roughly 5,000-token documents at a fraction of the compute — a strong middle option.

5. **Semantic chunking** — embed every sentence, group consecutive sentences while their embedding similarity stays above a threshold, split when it drops. This aligns chunks with actual topic shifts, but it's roughly 14x slower than token-based approaches, can produce very short (sub-100-token) chunks that embed poorly from insufficient context, and should be earned with metrics rather than defaulted to because it "sounds smarter."

**Two modern fixes for the lost-context problem, operating at different layers:**

**Contextual Retrieval** (Anthropic, 2024) — before embedding a chunk, use an LLM to generate a short (50–100 token) blurb situating it within its source document, and prepend that blurb to the chunk before both embedding and BM25 indexing. Published results: 35% reduction in top-20 retrieval failures with contextual embeddings alone, 49% combined with contextual BM25, and 67% when a reranker is also added. The cost is one LLM call per chunk at ingest time (a one-time offline cost); prompt caching can reduce this substantially by caching the document preamble across all its chunks.

**Late Chunking** (Jina AI, 2024) — embed the *entire document* first with a long-context embedding model, then pool token-level embeddings to produce chunk-level vectors. Because the attention mechanism saw the whole document before pooling, each chunk's embedding carries global context — cross-chunk references and pronoun antecedents are preserved. Requires a long-context embedding model; the advantage grows with document length.

**Chunk metadata** — `source`, `heading_path`, `page_number`, `chunk_index`, `document_id` — should be stored alongside every vector regardless of strategy. It serves three purposes: attribution (show users where an answer came from, Level 7), filtered retrieval (narrow the search before running ANN, Level 5), and context reconstruction (fetch neighboring chunks or the parent section when a retrieved chunk alone lacks enough context — this is **small-to-big retrieval**: retrieve at fine granularity for precision, then expand to the parent section at generation time).

**Prove it:** Take one realistic document type. Re-chunk it three ways — naive fixed-size, recursive-with-overlap, structure-aware. Run the same query set through each, record retrieval recall, and write up which strategy won and why, noting how overlap size affected boundary failures.

---

## Level 4 — Novice: Embeddings and Model Choice

**Capability:** Explain embeddings as geometric proximity encoding semantic similarity; distinguish distance metrics; understand dimensionality and Matryoshka truncation; evaluate models on your own data instead of a leaderboard.

**Concepts in this level's cluster:** cosine similarity, dot product, Euclidean distance, dimensionality, Matryoshka Representation Learning (MRL), MTEB leaderboard and its limits, query/document asymmetry, instruction prefixes, model landscape (proprietary vs. open-weight), re-embedding cost.

### Teaching

An embedding model draws a map: it converts any chunk of text into a point in high-dimensional space such that semantically similar texts land near each other. Crucially, **the map is baked in at training time.** A model trained mostly on general web text draws a coarse map of, say, "medicine" as one vague neighborhood; a model trained or fine-tuned on medical text draws a sharp map with precise sub-neighborhoods. This is exactly why model choice is not a leaderboard lookup — your RAG system lives in one specific neighborhood of the map, and the model that wins the overall race can lose badly in your neighborhood.

**Distance metrics.** **Cosine similarity** measures the angle between two vectors, ignoring magnitude — the default for most text retrieval because a short query and a long document can still score high if they express the same idea. **Dot product** equals cosine similarity when vectors are normalized to unit length; some models are trained and served with raw dot product because it's cheaper to compute. **Euclidean distance** is sensitive to magnitude and less common for text. The rule: use the metric your model was trained with — mismatching it (e.g., cosine on a dot-product-trained model) degrades quality in ways that are hard to diagnose.

**Dimensionality** is a cost-quality dial. More dimensions capture finer distinctions but cost more storage and compute — 1M chunks at 1,536 dimensions (float32) is roughly 6 GB; at 3,072 dimensions, 12 GB; at 256 dimensions, 1 GB. The loss from truncating is non-linear: cutting from 3,072 to 768 usually costs less quality than cutting from 768 to 192.

**Matryoshka Representation Learning (MRL)**, introduced at NeurIPS 2022, trains a model so the first N dimensions of the full vector already form a useful lower-dimensional representation on their own — the loss is applied simultaneously at multiple truncation points during training. The payoff: a single 1,536-dim model can be truncated to 256 dims at inference time with only modest quality loss, no retraining required. This enables three practical moves: raw cost reduction (fewer dims = less storage and ANN compute); **tiered retrieval** (embed a first-pass candidate set cheaply at low dims, then re-score the shortlist at full dims); and faster dev-loop iteration with smaller indexes. Critically, **MRL truncation only works on models explicitly trained with MRL** — truncating a standard model's output collapses quality because the information is distributed across all dimensions, not front-loaded. Check the model card.

**Query/document asymmetry.** A user's query is short, telegraphic, intent-bearing; the matching document chunk is long, evidence-bearing, and may not even share the query's exact words. Many models handle this via contrastive training on (query, relevant-document) pairs, but some open-weight models (e.g., `e5-large`, the `Qwen3-Embedding` family, `instructor-*`) require explicit **instruction prefixes** — different literal text prepended to queries versus documents (e.g., `"Instruct: Retrieve relevant passages...\nQuery: ..."` vs. `"passage: ..."`). Skipping this drops recall significantly; it's stated in the model card. Some newer families (Voyage AI's `voyage-4`) go further and use genuinely separate query and document encoders sharing one vector space — documents are embedded once (a sunk cost), queries are embedded per-request (a cost that scales with traffic, and can dominate at high QPS).

**The MTEB leaderboard** (Massive Text Embedding Benchmark) aggregates performance across retrieval, classification, clustering, and other tasks on largely English, general-domain, public datasets. Your RAG system is not an average across those tasks — it's one retrieval task on one specific corpus. Four reasons MTEB rank misleads: task mismatch (a model can be great at clustering, mediocre at retrieval — the average hides this); domain mismatch (a model that saw your domain's vocabulary in training beats a higher-ranked general model); version discontinuity (v1 and v2 scores are not comparable); and contamination risk. The correct use of MTEB: a **shortlist filter** to find three to five plausible candidates, then benchmark those candidates on your own corpus and query set.

**Model landscape (mid-2026, verify current docs)**: proprietary APIs include OpenAI's `text-embedding-3-small`/`large` (MRL-native via the `dimensions` parameter), Google's Gemini Embedding (top of English MTEB as of writing), Cohere's `embed-v4` (the first production **multimodal** embedding — text and images in one 1,536-dim space, useful when your corpus has screenshots, slide decks, or diagrams), and Voyage AI's `voyage-4` (asymmetric, strong on code and long documents). Open-weight options include the `Qwen3-Embedding` family (strong multilingual, requires instruction prefixes), Microsoft's `Harrier-OSS-v1` (highest open-weight MTEB score but needs serious GPU memory), NVIDIA's `Llama-Embed-Nemotron-8B` (tops multilingual MTEB, fully open), and the `Jina v5` family (strong quality-per-parameter for constrained GPU budgets).

The evaluation discipline: assemble 50–200 representative (query, relevant-chunk) pairs as your golden set; embed your corpus with two to four candidate models; compute **recall@k** (fraction of relevant chunks appearing in top-k) or the simpler **hit rate@k** (did *any* relevant chunk appear in top-k — a binary per-query pass/fail); then build an accuracy-per-dollar table factoring in corpus embedding cost, monthly query cost, and dimensions. The winner is rarely the highest raw score — it's the model that clears your quality bar at a cost you can sustain. Always separately account for **re-embedding cost**: switching models later means re-processing your entire corpus, which can be thousands of dollars and weeks of engineering at scale — factor this into the decision now, not after you've shipped 50M chunks.

A critical diagnostic discipline that recurs throughout this ladder: if end-to-end answer quality is poor, don't assume the embedding model is at fault before isolating retrieval. Measure recall@k independently first. If it's high, the problem is downstream (prompting or generation); if it's low, the model or chunking is the lever to pull.

**Prove it:** Benchmark at least two embedding models on your own corpus and query set using recall@k or hit rate. Produce a short decision memo recommending one, justified by accuracy-per-dollar, dimensionality, and domain fit — note pricing and dimensions as "check current docs" since they drift.

---

## Level 5 — Intermediate: Vector Stores and Indexing

**Capability:** Explain exact vs. approximate nearest-neighbor search; compare HNSW and IVF; tune the recall-vs-latency curve; handle the filtered-ANN problem; choose a store for your scale.

**Concepts in this level's cluster:** exact vs. ANN search, HNSW (M, efConstruction, ef/ef_search), IVF (nlist, nprobe), IVF-PQ, recall-vs-latency curve, filtered-ANN problem (post-filtering, pre-filtering, integrated filtering), persistence/incremental inserts/re-indexing, store landscape (pgvector, Qdrant, Weaviate, Milvus, Pinecone).

### Teaching

Exact nearest-neighbor search compares the query vector to every vector in the corpus — accurate, but O(N·d): at 10 million vectors and 1,536 dimensions, that's roughly 15 billion floating-point operations per query before any hardware acceleration. **Approximate Nearest Neighbor (ANN)** search accepts a small, bounded chance of missing the true top-K in exchange for sub-linear query time — the standard bargain at any real scale. Quality is measured as **recall@K**: what fraction of the true top-K did the ANN search actually return? A recall@10 of 0.95 means 9–10 of the real top-10 neighbors come back on average, and for RAG that's usually more than good enough — a missed neighbor rarely changes the final answer, and the latency savings are enormous.

**HNSW (Hierarchical Navigable Small World)** builds a multi-layer graph: sparse upper layers give fast long-range jumps across the whole space, a dense bottom layer gives fine local search. A query enters at the top, greedily walks toward the target using the few long-range links, descends layer by layer, and does a final local beam search at the bottom. This is the default in most production stores because it delivers excellent recall at low latency, supports incremental insertion without a full rebuild, and lives entirely in memory. Its knobs: **M** (build-time — max bidirectional edges per node; higher M raises recall and robustness but increases memory and build time — think of M and efConstruction as "how good is the highway you build"); **efConstruction** (build-time candidate list size when wiring each node — higher means better graph quality, longer build); **ef/efSearch** (query-time — the beam width during the bottom-layer search — the primary recall/latency lever, tunable per-query without rebuilding — "how carefully do you drive on the highway at query time").

**IVF (Inverted File Index)** clusters vectors into `nlist` centroids at build time (via k-means), then at query time computes distance to all centroids (cheap), picks the closest `nprobe` of them, and brute-forces only within those clusters. This reduces per-query work from O(N) to roughly O(N/nlist × nprobe). The approximation loss is a "border effect": true neighbors assigned to a centroid outside your `nprobe` closest are missed. IVF's big advantage is compatibility with **product quantization (IVF-PQ)**, which compresses stored vectors dramatically — the standard choice above hundreds of millions to billions of vectors when memory, not compute, is the binding constraint. Rule of thumb: tens of millions of vectors with memory available and incremental inserts needed → HNSW; hundreds of millions to billions with memory as the constraint → IVF-PQ; under ~100K vectors → flat brute-force is perfectly fine and removes approximation error entirely.

Neither ef_search nor nprobe has one right value — each defines a **recall-vs-latency curve**: recall rises steeply then flattens with diminishing returns as you increase the knob; latency rises roughly linearly throughout. The discipline is to sweep the parameter, measure recall and p99 latency at each point, and pick the operating point that satisfies your SLA — a reasonable target for many RAG applications is recall@10 ≥ 0.90 at p99 ≤ 50ms on a single node, but only measurement tells you if that's achievable on your data.

**The filtered-ANN problem.** Real queries usually want the nearest neighbors *within* a constrained subset — a document ID, date range, permission group. **Post-filtering** (ANN first, discard non-matches after) works fine when the filter is not very selective, but collapses toward brute-force (or under-recalls) when the filter is highly selective. **Pre-filtering** (identify the matching subset first, then ANN within it) is efficient when that subset is large, but degrades when it's tiny. **Integrated filtering** — what modern dedicated stores implement (Qdrant's filterable HNSW, Weaviate's ACORN) — makes the graph traversal itself filter-aware, avoiding both the over-retrieval of post-filtering and the subset-size sensitivity of pre-filtering, at the cost of implementation complexity. When choosing a store, the quality of its integrated filtering often matters more than its peak unfiltered QPS benchmark.

**Persistence and re-indexing**: HNSW is fundamentally an in-memory graph; dedicated stores write-ahead-log every insertion and snapshot periodically. HNSW supports incremental inserts (wiring a new node into the existing graph) but quality degrades slowly as suboptimal edges accumulate from insertions — periodic full re-indexing restores quality (monthly is typical for slow-growing corpora). IVF centroids are fixed at build time; if your corpus distribution shifts materially (a whole new document domain added), the old centroids stop partitioning the space well and recall silently degrades — re-index when that happens.

**Store landscape (2026, verify current docs and pricing)**: **pgvector** — the zero-new-infrastructure starting point if you already run Postgres and your corpus is under roughly 10M vectors; operational simplicity wins early. **Qdrant** — Rust-built, leads open-source speed at mid-scale with strong filterable HNSW and a generous free tier. **Weaviate** — native hybrid search with built-in BM25 and vectorization modules, ACORN filtering. **Milvus** — the choice above ~100M vectors, distributed, supports HNSW/IVF/DiskANN/GPU indexes, but adds operational complexity. **Pinecone** — fully managed, fastest time to production, least infrastructure to run, cost grows with scale. Above roughly 50–100M vectors, purpose-built engines consistently beat Postgres extensions on latency and throughput — but don't reach for a dedicated engine before you need it; the migration path is straightforward when your own recall calibration tells you you've hit pgvector's limits.

**Prove it:** Move your pipeline onto a real vector store with an ANN index plus metadata filtering. Tune the index knobs to hit a target recall, measure the recall-vs-latency curve across a sweep, and write a paragraph justifying your store choice against the pgvector-vs-dedicated decision for your expected scale.

---

## Level 6 — Intermediate: Hybrid Retrieval and Reranking

**Capability:** Design a hybrid dense+sparse pipeline fused with RRF, add a cross-encoder reranker, and use query transformations deliberately (not by default).

**Concepts in this level's cluster:** BM25, sparse vs. dense retrieval, hybrid search, Reciprocal Rank Fusion (RRF), bi-encoder vs. cross-encoder, recall-then-precision two-stage pattern, query rewriting, query expansion, multi-query, HyDE.

### Teaching

Dense retrieval (bi-encoders + vector search) is excellent at conceptual similarity but structurally weak on two things: **exact-term misses** (a product code, a person's name, an ICD-10 code, a ticker symbol — the embedding smears meaning and doesn't guarantee an exact-token match) and **out-of-distribution vocabulary** (domain jargon or rare acronyms poorly represented in the embedding model's training data). This is exactly where **BM25** — a sparse retrieval function scoring documents by term frequency weighted by inverse document frequency, with length normalization — shines: it has zero understanding of meaning but is extremely fast and reliably surfaces exact keyword matches. In 2026 research, BM25 outperforms even strong commercial embeddings on lexically dense domains like legal and financial text.

**Hybrid search** runs both retrievers in parallel and fuses the two ranked lists. The core obstacle: BM25 scores and cosine similarities are on completely incompatible scales, so you can't just add them (even after normalization, one retriever tends to dominate). **Reciprocal Rank Fusion (RRF)** sidesteps this by working purely on rank position, not raw score:

```
RRF_score(d) = Σ 1 / (k + rank_i(d))
```

summed across each retrieval system `i` that returned document `d`, where `k` (conventionally 60) is a smoothing constant. A document that ranks highly in *both* systems gets the highest fused score — RRF rewards agreement between retrievers. The original RRF paper (Cormack et al., 2009) showed this formula is remarkably robust to the exact value of `k`, which is why it dominates production hybrid search with essentially no calibration needed. Most major stores and search engines (Elasticsearch, OpenSearch, Weaviate, Qdrant) ship native RRF support.

After hybrid fusion you have N candidates (typically 20–100). The **recall-then-precision** pattern applies a **cross-encoder reranker** to shrink this to the final top-K (5–10) for the generation context. A **bi-encoder** (the first-stage retriever) encodes query and document independently, letting document vectors be precomputed — fast, scalable, but it sacrifices deep query-document interaction. A **cross-encoder** concatenates query and document as one input (`[CLS] query [SEP] document [SEP]`) and passes both through a single transformer forward pass, letting the model attend across both texts simultaneously — far more expressive, because it can notice when a query term appears in a specific syntactic context, or when a document superficially matches vocabulary but answers a different question. The cost: no precomputation is possible, so a cross-encoder is O(n) at query time and completely impractical as a first-stage retriever over millions of documents — but scoring 50 candidates typically adds only 100–400ms and yields real gains: 5–15 NDCG points over dense-only on general corpora, 20+ points on lexically hard domains like legal or medical text. Notable rerankers: open-source `BAAI/bge-reranker-v2-m3`, `jinaai/jina-reranker-v2-base-multilingual`; API-based Cohere Rerank 3; lightweight CPU option FlashRank for sub-20ms reranking.

**Query transformations** improve what the retriever receives, before retrieval even runs: **query rewriting** (an LLM rephrases an ambiguous or conversational query into something more retrieval-suitable); **query expansion** (add synonyms/related terms, e.g. broaden "heart disease" to also match "cardiovascular disease OR CVD"); **multi-query** (generate several distinct reframings, retrieve for each, deduplicate and union — LangChain's `MultiQueryRetriever` implements this); and **HyDE (Hypothetical Document Embeddings)** — ask an LLM to write a plausible but not-necessarily-true hypothetical answer, then embed *that* and use it as the retrieval vector, on the intuition that an answer-shaped document lives closer to other answer-shaped documents than a short question does. HyDE is not a free win: it can introduce "knowledge leakage" where the LLM recalls its own training data and confuses it with the actual retrieval intent, and a 2026 benchmark found HyDE underperforming vanilla dense retrieval in some settings — ablate, don't assume.

Practical pitfalls worth internalizing: using raw scores instead of ranks for fusion (defeats the entire purpose of RRF); setting N too small before reranking (the reranker can only reorder what it's given — if the right document never made the first-stage cut, no reranking rescues it; keep N at least 3–5× your final K); forgetting to deduplicate before reranking (multi-query expansion can return the same chunk multiple times, wasting reranker passes); and evaluating only end-to-end answer quality, which can mask a retrieval regression that the model happens to compensate for by improvising.

**Prove it:** Upgrade your pipeline to hybrid retrieval (dense + BM25 fused with RRF) and add a cross-encoder reranker that takes top-N to a reordered top-K. Measure retrieval quality before and after on your eval set. Tune N and K against a latency budget. Report the precision gain and its latency cost.

---

## Level 7 — Advanced: Prompt Construction, Grounding, and Citations

**Capability:** Assemble retrieved chunks into a prompt that respects the token budget, mitigates lost-in-the-middle, forces citation, and abstains correctly when evidence is absent.

**Concepts in this level's cluster:** context window budgeting, lost-in-the-middle, RAG vs. long-context stuffing, parametric vs. contextual knowledge, citation/attribution, abstention vs. fabrication, conflicting sources, provider-native grounding affordances.

### Teaching

Retrieval finds the evidence; prompt engineering decides whether the model actually uses it well. This is the last mile of RAG, and getting it wrong wastes everything upstream.

**Context window budgeting is a hard constraint, not a guideline.** Retrieved chunks compete for tokens with the system prompt, conversation history, and headroom for the generated answer itself. Even as context windows grow into the hundreds of thousands of tokens, three practical facts keep you from just stuffing everything in: cost scales with input tokens, latency scales with input tokens (time-to-first-token rises with prompt length), and a large window does not mean uniform attention. You must set explicit limits — a maximum chunk count, a maximum token budget per chunk — and truncate or trim to fit, deterministically, not "as many chunks as happen to fit."

**Lost-in-the-middle** (Liu et al., 2023) is the empirical finding that LLMs show a U-shaped attention curve over context position: content at the very beginning or very end of the context is recalled more reliably than content buried in the middle. This has been partially mitigated by newer training but not eliminated. The practical implication: place your highest-confidence, most relevant chunks at the start (and optionally the second-most-relevant at the very end), and put lower-confidence supporting evidence in the middle.

**RAG vs. long-context stuffing** is a real design tension, not a settled question — even with very large context windows available, selective retrieval usually outperforms dumping a whole corpus into the prompt, because it reduces distraction (fewer chances for lost-in-the-middle to bite) and reduces generation cost (the model pays output-side and input-side for every token you stuff in).

Every model has two sources of knowledge available at generation time: **parametric knowledge** (baked into weights, always present, not auditable, subject to hallucination and cutoff) and **contextual knowledge** (text supplied in the current prompt — inspectable, traceable, overridable). A grounded RAG prompt's whole job is to make contextual knowledge dominate — and this requires *explicit instruction*, because models do not automatically prefer supplied context over their own priors. Without a clear directive, the model blends both sources freely and you lose the ability to verify which one drove any given claim.

**Citations are a structural contract**, not decoration: "this claim can be traced back to this specific chunk." They serve three functions — auditability (a human or automated checker can verify a claim against its source), hallucination pressure (the model has to find support before making a claim, and citation enforcement gives it a graceful exit when it can't: "I don't have evidence for that"), and user trust (readers can click through and judge for themselves).

**Abstention vs. fabrication** is the fork the model faces when retrieved chunks don't cover the question. Fabrication is the default behavior absent instruction; abstention must be explicitly licensed and even rewarded via prompt design. But the risk cuts both ways — models can also **over-abstain**, refusing questions the context actually does support. Calibrating this is an active area; your prompt instructions are the primary lever, and giving examples of what counts as "sufficient evidence" (rather than an abstract rule) works better in practice.

**Conflicting sources** — two retrieved chunks asserting different facts — require explicit handling: instruct the model to surface the conflict ("Source 1 says X, but Source 2 says Y") rather than silently picking one. Some providers offer native grounding infrastructure — Anthropic's Citations API accepts documents in a structured format and returns citation objects linking generated text directly to source sentence spans, avoiding regex-parsing free-text footnotes — but this ties you to that provider's implementation; a manual approach is provider-agnostic.

**The concrete assembly procedure** (the actual pipeline you build): receive reranked chunks in relevance order → compute a token budget (total window minus system prompt, query, answer buffer, citation formatting overhead) → **greedily pack** chunks in relevance order, stopping when the budget runs out (never skip a large chunk to squeeze in a smaller lower-relevance one — that scrambles rank order) → assign sequential citation IDs and store a mapping from ID to source metadata → optionally reorder for lost-in-the-middle (second-most-relevant chunk placed last) → deduplicate near-identical chunks before formatting (prevents the model from double-citing the same fact as independent evidence) → format with clear structural markers (XML tags like `<sources><source id="1" title="...">...</source></sources>` work reliably) → write an explicit system prompt covering: answer only from sources, cite inline as `[Source N]`, abstain with an exact detectable phrase when insufficient, surface conflicts explicitly, never fabricate a citation ID → assemble system → sources → query (query last, in the high-attention end-of-context zone) → post-process the output by parsing citation markers and resolving them to real source metadata for a references section.

**Prove it:** Build a context-assembly layer that orders chunks deliberately, fits a strict token budget, forces the model to cite source chunks inline, and abstains when evidence is absent. Demonstrate it producing a grounded, cited answer on an in-corpus question AND correctly refusing on an out-of-corpus question.

---

## Level 8 — Advanced: Evaluation

**Capability:** Split evaluation cleanly into retrieval and generation layers with distinct metrics for each, build a golden eval set, and use it to localize failures to a specific stage.

**Concepts in this level's cluster:** recall@k, precision@k, MRR, NDCG, hit rate; faithfulness/groundedness, answer relevance, context precision, context recall; reference-free vs. ground-truth-required metrics; LLM-as-judge; golden eval set; RAGAS, DeepEval, TruLens; regression gating.

### Teaching

Every RAG failure sits in one of two layers, and they require completely different fixes: a **retrieval failure** means the right chunks were never surfaced — the generator never had a chance, and the fix lives in chunking, embeddings, or hybrid search. A **generation failure** means the right chunks were retrieved but the model hallucinated, ignored them, or answered the wrong question anyway — the fix lives in the prompt layer. Collapsing both into one "overall answer quality" score guarantees you chase the wrong fix, because you can't tell which stage actually broke. This is the single organizing idea of this level: **every metric answers one precise question about one precise stage.**

**Retrieval metrics** require ground truth (you must know, for each query, which chunks *should* come back):
- **Recall@k** — of all truly relevant chunks for a query, what fraction appear in the top-k results? This is almost always the primary retrieval metric: a miss here means the generator never had a chance regardless of how good it is.
- **Precision@k** — of the top-k retrieved chunks, what fraction are actually relevant? Trades off against recall as k grows.
- **Hit rate** — a binary version of recall: did *any* relevant chunk appear in the top-k? Simpler to annotate.
- **MRR (Mean Reciprocal Rank)** — the reciprocal of the rank at which the *first* relevant chunk appears, averaged over queries. Heavily rewards putting the right chunk first — matters a lot once you're reranking (Level 6) or worried about lost-in-the-middle (Level 7).
- **NDCG@k** — supports *graded* relevance (highly relevant / somewhat relevant / not relevant) rather than binary, with a logarithmic discount for lower-ranked items. The metric of choice when relevance isn't all-or-nothing.

**Generation metrics** ask, given what was retrieved, did the model answer well:
- **Faithfulness/groundedness** — does every claim in the generated answer follow from the retrieved context? RAGAS computes this by decomposing the answer into atomic claims and checking each against the retrieved chunks: faithfulness = supported claims / total claims. This is the primary hallucination guard.
- **Answer relevance** — does the answer actually address the question asked, independent of whether it's grounded? A perfectly faithful answer can still be off-topic. RAGAS estimates this by generating synthetic questions the given answer would be a good answer to, and measuring their similarity to the real query.
- **Context precision** — among retrieved chunks, are the relevant ones ranked near the top (not buried behind noise)?
- **Context recall** — do the retrieved chunks collectively cover everything needed to produce the reference answer? This is the generation-side view of the same gap retrieval recall@k measures from the retrieval side — but it needs a reference answer, not chunk-level annotation, so don't confuse the two: a low context-recall with no annotation just means a gap in your golden set, not necessarily a retrieval failure.

These four failures are genuinely distinct, and a useful diagnostic pattern: faithfulness low + relevance reasonable → suspect a generation-layer grounding failure. Both low → suspect a retrieval miss that pulled in off-topic chunks the model then faithfully (but uselessly) tracked. Both high but you know from domain expertise the answer is wrong → suspect the underlying sources themselves are bad (this is Level 9's Class 3).

**Reference-free metrics** (faithfulness, answer relevance) need no human-labeled ground truth — an LLM judge scores them directly — making eval tractable on live production queries, but they introduce judge bias (verbosity preference, self-preference) and cost, and can't tell you whether the retrieved context was even the *right* context. **Ground-truth-required metrics** (recall@k, context recall) need a human-verified answer or relevant-chunk set — higher signal, more expensive to build.

**The golden eval set** — a curated, human-verified collection of `(query, relevant_chunk_ids, reference_answer)` triples — is the single most important investment in a RAG project, and the step most teams skip. The pragmatic path: use a tool like RAGAS's `TestsetGenerator` to synthesize candidate queries of varied complexity (single-hop, multi-hop, conditional) from your own documents, then have a human spot-check and filter. Even 50–100 verified triples give directionally reliable retrieval metrics; 200–500 is enough for regression testing across deploys. Include 10–15% deliberately unanswerable queries so you can verify the system abstains gracefully rather than confabulating.

**Frameworks**: **RAGAS** is the most widely adopted reference for the four-metric vocabulary above, best for batch eval with a lightweight setup. **DeepEval** covers 50+ metrics with a native pytest interface, the strongest choice for CI/CD regression gating. **TruLens** frames evaluation as observability, wrapping your pipeline with OpenTelemetry tracing and its own "RAG Triad" (context relevance, groundedness, answer relevance) — best when you want per-query traces in a dashboard rather than a batch report. All three use an LLM as the internal judge for generation metrics — use the most capable model you can afford for the judge, and it doesn't need to be the same model as your generator.

The operational discipline: log retrieved chunk IDs and texts on every query from day one (you cannot retroactively recover what was retrieved for past failures); read per-query rows, not just the aggregate score — a single average hides which stage is failing; set numeric thresholds per metric and gate deploys on regressions in CI; and always hold out part of your golden set from any tuning decisions, since a set generated from the same documents you used to tune chunking or embeddings gives overfitted, falsely optimistic results.

**Prove it:** Build a golden eval set and stand up automated evaluation scoring both retrieval (recall@k) and generation (faithfulness, answer relevance, context precision/recall) via an LLM judge. Use it to localize one concrete failure to a specific pipeline stage, then show the metric move after fixing that stage.

---

## Level 9 — Expert: Hallucination Control and Failure Modes

**Capability:** Use a precise four-class failure taxonomy, deploy the matching guardrail for the dominant failure class, and manage index hygiene against staleness and poisoning.

**Concepts in this level's cluster:** retrieval miss, grounding failure, conflicting/stale sources (source quality failure), over-refusal; abstention thresholds, claim-level grounding checks, citation verification, Corrective RAG (CRAG), retrieve-grade-regenerate; staleness detection, conflict detection, index poisoning.

### Teaching

The word "hallucination" collapses at least four structurally different failures into one label, and treating it as a single problem guarantees you apply the wrong fix. The taxonomy:

**Class 1 — Retrieval miss.** The correct supporting evidence was never returned. The model operates without grounding and either refuses (fine) or fabricates (bad). Here's the trap: faithfulness scores for these answers are often *deceptively high*, because the model's fabrication is internally consistent with whatever irrelevant context it did retrieve — the judge sees the answer tracking the (wrong) context and scores it faithful. This is exactly why Level 8 insisted on checking answer relevance alongside faithfulness, not faithfulness alone.

**Class 2 — Grounding failure.** Good context was retrieved and placed in the prompt, but the model ignored, misread, or contradicted it. This is the pure generation-layer failure — it happens when the model's parametric knowledge conflicts with the evidence, when the relevant passage is buried mid-context (lost-in-the-middle, Level 7), or when an ambiguous instruction is read as license to extrapolate. Faithfulness scores are genuinely low here.

**Class 3 — Source quality (conflicting/stale) failure.** Retrieval faithfully returned the most relevant indexed content, the model faithfully summarized it, and the answer is still wrong — because the source itself was stale, incorrect, internally contradictory, or adversarially poisoned. This is the hardest to catch with standard metrics, because faithfulness and answer relevance can both score well while the underlying facts are false. The fix lives upstream of the retriever entirely, at the index/data layer.

**Class 4 — Over-refusal.** The system abstains on questions it could have answered correctly — the mirror image of hallucination, costing trust in the opposite direction, usually from over-tightened guardrails.

A useful diagnostic heuristic when you're staring at a low faithfulness score: if faithfulness is low and answer relevance is reasonable, suspect Class 2. If both are low, suspect Class 1 (an off-topic retrieval the model faithfully tracked). If both are high but domain knowledge tells you the answer is wrong, suspect Class 3.

**Mitigations, matched to class — implement the one for your dominant class first, not all four at once:**

**Class 1 fix — relevance gating and CRAG.** Before generation, run each retrieved chunk through a fast LLM-as-judge relevance gate ("does this chunk help answer the question? YES/NO"). If none pass, you have strong evidence of a retrieval miss. Option A is hard abstention (return a canned "I don't have enough information"). Option B is **Corrective RAG (CRAG)** — a 2024 pattern that scores retrieved documents as CORRECT/INCORRECT/AMBIGUOUS with a lightweight evaluator, and on a bad score, rewrites the query and retries (often against a broader index or a web search fallback) before generating; if the fallback also fails the gate, abstain. Track retrieval recall on your golden set as the key metric here — if it's below roughly 0.80, fix retrieval before layering on generation-side guardrails; you're pouring water into a leaking bucket.

**Class 2 fix — faithfulness checks and citation enforcement.** A **claim-level grounding check** decomposes the generated answer into atomic claims and verifies each against the retrieved chunks (SUPPORTED / CONTRADICTED / NOT_MENTIONED), computing a faithfulness score as supported claims over total claims — this is essentially RAGAS's faithfulness metric turned into a live operational guardrail rather than an offline eval number. **Citation enforcement** requires the model to cite a specific source for every claim during generation itself, cheaper than a post-hoc check but less rigorous — a claim with no citation is automatically flagged. A **retrieve-grade-regenerate loop** re-generates with explicit correction feedback ("the following claims were not supported: ...") when the faithfulness check fails, up to a retry limit, then abstains rather than returning a known-unfaithful answer.

**Class 3 fix — index hygiene, upstream of generation entirely.** **Staleness detection**: attach a `last_updated` timestamp to every document at ingest, and filter or downweight chunks past a staleness threshold at query time — critical for time-sensitive domains like news or financial data. **Conflict detection**: a cheap LLM prompt checking whether retrieved passages contradict each other on the same claim; when conflicts surface, either flag them to the user, retrieve more sources to resolve them, or abstain if unresolvable. **Index poisoning defense**: adversarial injection of false documents into the corpus is an active research area (PoisonedRAG, MIRAGE papers, 2024–2025). Practical defenses: source provenance filtering (only ingest from allowlisted, trusted sources), ingestion-time semantic deduplication flagging novel high-confidence claims for human review, consistency scoring (downweight a chunk that contradicts the majority of other retrieved chunks on the same claim — the RAGRank 2025 paper applies PageRank-style trust propagation for this), and signed provenance for high-stakes systems.

**Class 4 fix — threshold tuning and graduated responses.** If abstention is too aggressive, you're destroying utility unnecessarily. Tune the relevance gate and faithfulness thresholds against a held-out calibration set rather than removing guardrails wholesale. Consider **graduated responses** — "I found partial information, but my sources may be incomplete" — instead of a binary answer/abstain choice, preserving utility while signaling uncertainty honestly.

Pitfalls worth internalizing at this level: treating all unsupported claims as hallucinations (background knowledge like "the Eiffel Tower is in France" may not appear verbatim in any chunk but isn't a fabrication — an overly aggressive claim checker drives abstention too high); running expensive post-generation faithfulness checks on every single query when only a minority actually fail (gate the expensive check behind a cheap proxy signal); and reaching for generation-layer fixes when the index is the real problem — if 40% of your failures are Class 3, a faithfulness checker will faithfully report wrong answers, because the model genuinely is being faithful to bad sources. Always log retrieved context in production — you cannot classify failures after the fact if you didn't capture what was actually retrieved.

**Prove it:** Catalogue the real failure modes of your system from the eval harness — classify each as retrieval miss, grounding failure, source-quality failure, or over-refusal. Ship a targeted mitigation for the dominant class. Show the before/after faithfulness and abstention numbers.

---

## Level 10 — Master: Architecting Production RAG

**Capability:** Design an end-to-end system with a full latency budget and cost model, a freshness/incremental-ingestion strategy, and a defended decision on whether and where to escalate beyond naive RAG.

**Concepts in this level's cluster:** end-to-end latency budgeting, cost-per-query modeling, semantic caching, prompt/KV caching, freshness and incremental ingestion (stable IDs, two-lane ingestion), GraphRAG, agentic/multi-hop RAG, long-context routing, build-vs-buy.

### Teaching

A naive embed-retrieve-generate pipeline works fine in a notebook. In production it breaks in three ways simultaneously: it's too slow for real users, too expensive at real volume, and too shallow for the hardest real questions. The architect's job is closing all three gaps while being explicit — on paper, with numbers — about what each fix costs in complexity, latency, and money.

**The full stage map** has more steps than the textbook sketch. Offline: document parsing → chunking (L3) → optional context enrichment (contextual retrieval, L3) → embedding (L4) → vector store upsert + BM25 index update (L5, L6). Online: optional query understanding (rewrite/expand/classify) → **semantic cache lookup** (on a hit, skip everything downstream) → query embedding → first-stage hybrid retrieval (L6) → optional metadata filter (L5) → cross-encoder reranking (L6) → prompt assembly (L7) → LLM generation → response post-processing (citation extraction, abstention check, faithfulness guard, L9).

**Latency attribution** (illustrative 2026 order-of-magnitude figures — always measure your own stack): query understanding 50–300ms if used; query embedding 10–50ms; first-stage retrieval 20–150ms; reranker 100–500ms (the largest non-generation cost, scaling with N); prompt assembly 5–30ms (negligible); LLM generation 500–3000ms (dominant, but streaming hides much of the user-perceived cost). Generation dominates but is the hardest stage to cut without quality loss — retrieval and reranking are where the architect has the most leverage.

**Cost attribution** has token costs and provisioned-compute costs. Token costs scale with: query embedding (tiny), reranker (N × average chunk length — matters if you're using an LLM-based reranker rather than a dedicated cross-encoder), generation input (K chunks × their length + system prompt), and generation output (the largest line item at real scale — every chunk you stuff into the prompt costs on both the input and output side). Ingestion cost is amortized and dominated by re-embedding economics: if 2% of a 10M-chunk corpus changes daily, incremental ingestion re-embeds 200K chunks a day instead of 10M — an order-of-magnitude cost difference, which is exactly why the freshness strategy below matters. **Prompt/KV caching** (Anthropic and OpenAI both offer prefix caching) gives a large per-token discount — often around 90% off — on repeated prefixes like stable system prompts or a small set of always-included authoritative documents; check current docs for exact eligibility and pricing.

**Semantic caching is usually the single highest-ROI latency lever.** Embed the query, run a fast ANN search over a cache index of previous (query, response) pairs, and return the cached response immediately on a hit above a similarity threshold (typically 0.92–0.97) — skipping retrieval and generation entirely. Real hit rates depend entirely on query distribution: a customer-support bot answering variations of the same 200 questions can hit 40–70% cache rates, collapsing those queries to 10–50ms with zero generation cost; an open-ended research assistant might see under 5%, where the cache overhead isn't worth it. Measure your own traffic before committing, and tune the similarity threshold carefully — too high (0.99) and the cache almost never fires; too low (0.85) and you return confidently wrong cached answers to genuinely different questions, which is worse than no cache at all.

**Freshness and incremental ingestion.** Every production system must answer: how stale can the index be? The standard pattern is a **two-lane ingestion model** — a batch lane doing full re-index (weekly/monthly, for schema changes, new embedding models, or reranker updates) running alongside an incremental lane (a change detector watching sources; on a change event, reprocess and upsert only the affected chunks). The incremental lane depends on three metadata fields being present on every chunk: a **stable document ID** tied to the source's identity (not a content hash), a **stable chunk ID** deterministically derived from (document ID, chunk position), and a **modified timestamp**. Without stable IDs, updates create **ghost chunks** — the old version lingers in the index alongside the new one, and the model synthesizes contradictions between stale and current data without ever flagging the conflict. Use upsert (insert-or-replace by ID), never delete-then-insert.

**When naive RAG is insufficient, escalate deliberately — never by default:**

**GraphRAG** structures the corpus as an entity-relationship graph rather than flat chunks, using community detection to build hierarchical summaries, enabling multi-hop and synthesis queries flat retrieval fails on ("what do X and Y have in common through Z?"). The cost is real: index build requires LLM calls per extracted entity/relationship (hours and real money on a large corpus), and query-time graph traversal adds latency. Adopt only when your eval harness (Level 8/9) shows a meaningful share of failures are genuinely cross-document synthesis questions — if fewer than 10–15% of failures fit that pattern, GraphRAG is not your bottleneck; it's premature complexity.

**Agentic/multi-hop RAG** shifts retrieval from a single fixed step to a tool an LLM agent invokes iteratively — it retrieves, grades sufficiency, decides whether to retrieve again with a refined query, and loops until satisfied or bounded. A two-hop query can involve a planning call, two retrieval rounds, a synthesis call, and a verification call — 2–5× the latency and cost of single-pass RAG. The fix for unconditional cost blowup is a **query router**: classify incoming queries by complexity, send simple factual lookups to single-pass RAG, and only route "multi-hop required" queries into the agent loop, with the loop timeout-bounded so a runaway reasoning trace can't blow your p95 SLA.

**Long-context routing** sends queries needing small-corpus synthesis to a model that ingests the entire relevant document set directly, skipping retrieval. A 2025 benchmark (LaRA) found RAG dominates once corpora exceed roughly 2M tokens or when freshness matters, while long-context wins for small, static, complex-cross-document-reasoning cases — but long-context inference can be an order of magnitude more expensive per query at scale. Build a router only if you have a clear bimodal query distribution that maps cleanly onto these two regimes; build it on top of an already-working RAG baseline, never as the primary path.

**The Architecture Decision Record (ADR) discipline** ties all of this together: characterize corpus size/structure/domain, query volume, latency SLA (p50/p95), cost budget, and staleness tolerance; draw the labeled stage diagram; allocate the latency budget across stages explicitly (with a reserve); build a cost-per-query spreadsheet; decide on caching strategy based on query-distribution measurement, not assumption; decide the freshness/ingestion lane mapping; evaluate GraphRAG/agentic/long-context against concrete trigger conditions, not vibes; make and defend build-vs-buy calls per component (chunker, embedding model, vector store, reranker, cache, LLM); and keep a decision log recording alternatives considered, the key tradeoff, and the trigger for revisiting each choice.

Recurring pitfalls at this level: optimizing (or removing) a stage without ever measuring what it contributed — instrument every stage with a latency trace before touching anything; treating "the model has a huge context window" as license to skip retrieval by default, when long-context is a selective escalation path, not a default mode; and focusing entirely on query-side latency while ignoring that a slow ingestion pipeline means stale answers in production — treat ingestion SLA as a first-class requirement alongside the query SLA, and build the incremental lane before your first freshness incident, not after.

**Prove it:** Produce an architecture decision record for a realistic production RAG: a labeled diagram of every stage, an end-to-end latency budget with per-stage numbers, a cost-per-query model, the freshness and incremental ingestion strategy, and a justified recommendation on whether and where to add GraphRAG, agentic retrieval, or long-context routing — with each major choice defended against the alternative.

---

## Glossary

**Abstention** — A model declining to answer when retrieved context is insufficient, rather than fabricating a plausible-sounding answer.

**Agentic RAG** — A RAG architecture where an LLM agent actively decides when to retrieve, what to query, and whether to retrieve again after inspecting intermediate results, rather than running one fixed retrieval step.

**ANN (Approximate Nearest Neighbor)** — Algorithms that find near-matches to a query vector without comparing to every vector in the index, trading a small recall loss for large speed gains.

**Answer relevance** — Whether a generated answer addresses the question actually asked, independent of whether it's factually grounded.

**Bi-encoder** — An architecture encoding query and document independently into separate vectors, enabling precomputed document embeddings and fast retrieval at scale.

**BM25** — A sparse retrieval scoring function ranking documents by term frequency, inverse document frequency, and length normalization; excels at exact keyword/entity matches.

**Chunk / Chunking / Chunk overlap** — A contiguous retrievable slice of a document; the process of producing such slices; the tokens/characters repeated between adjacent chunks to avoid stranding meaning at a boundary.

**Citation / Attribution** — Linking a claim in a generated answer back to the specific source chunk that supports it.

**Context engineering** — The broader discipline of deliberately constructing prompt content, structure, and ordering (of which RAG is one technique).

**Context precision / Context recall** — Evaluation metrics for, respectively, whether retrieved chunks are relevant (not noisy) and whether they collectively cover everything needed to answer.

**Context window** — The maximum tokens a model processes in one call, spanning system prompt, retrieved context, history, and output.

**Contextual retrieval** — Anthropic's technique of prepending an LLM-generated situating summary to each chunk before embedding, to fight the lost-context problem.

**Corrective RAG (CRAG)** — A pattern that grades retrieved documents before generation and triggers query rewriting or a fallback source on a bad grade.

**Cosine similarity** — The angle between two vectors, ignoring magnitude; the default text-retrieval distance metric.

**Cross-encoder** — An architecture that jointly encodes a (query, document) pair in one forward pass for high-accuracy relevance scoring; too slow for first-pass retrieval, used only in reranking.

**Dense retrieval** — Retrieval via embedding vector similarity, as opposed to sparse (term-based) retrieval.

**Dimensionality** — The number of floats in an embedding vector; a cost/quality dial.

**Dot product** — Sum of element-wise vector products; equals cosine similarity when vectors are normalized.

**Embedding / Embedding model** — A fixed-length vector representing text's meaning as a point in high-dimensional space; the neural network that produces such vectors.

**Faithfulness / Groundedness** — The fraction of claims in a generated answer that are supported by the retrieved context; the primary hallucination-guard metric.

**Golden eval set** — A hand-curated (query, relevant chunks, reference answer) dataset used as ground truth for evaluation.

**GraphRAG** — A RAG variant structuring the knowledge base as an entity-relationship graph, enabling multi-hop and cross-document synthesis queries.

**Grounding** — The property of an output being tied to and verifiable against external evidence rather than parametric memory alone.

**Hallucination** — Fluent, confident, factually unsupported or fabricated model output.

**HNSW (Hierarchical Navigable Small World)** — A graph-based ANN index using a multi-layer proximity graph for fast, high-recall search.

**Hybrid search** — Running sparse and dense retrieval in parallel and fusing the ranked results.

**HyDE (Hypothetical Document Embeddings)** — Generating a hypothetical answer with an LLM and embedding that as the retrieval query.

**Incremental ingestion** — Adding or updating only changed documents in an index rather than rebuilding the whole thing.

**Index / Vector store** — The data structure/database organizing embedded vectors (and metadata) for fast similarity search.

**Index poisoning** — Adversarial injection of malicious documents into a RAG corpus to manipulate retrieval and generation.

**IVF (Inverted File Index)** — A cluster-based ANN algorithm partitioning vectors into cells and searching only the nearest few at query time.

**Knowledge cutoff** — The date beyond which a model's parametric knowledge contains nothing, due to the training data boundary.

**Late chunking** — Embedding a full document first, then pooling token embeddings into chunk-level vectors that carry global document context.

**Latency budget** — The allocation of a total response-time SLA across pipeline stages.

**LLM-as-judge** — Using a capable LLM to score outputs (faithfulness, relevance) in place of human annotators.

**Long-context** — Models/architectures handling very large context windows; does not eliminate the value of retrieval due to lost-in-the-middle effects.

**Lost in the middle** — The empirical tendency of LLMs to underweight information placed in the middle of a long context versus the beginning or end.

**Matryoshka embeddings (MRL)** — Embeddings trained so the first N dimensions form a useful representation alone, enabling quality-preserving truncation.

**Metadata filtering** — Using structured fields to pre/post-filter retrieval results by document attributes.

**MRR (Mean Reciprocal Rank)** — The average, across queries, of the reciprocal of the rank at which the first relevant result appears.

**MTEB (Massive Text Embedding Benchmark)** — The standard public multi-task embedding leaderboard; a shortlist filter, not a decision oracle.

**Multi-hop retrieval** — Chaining retrieval steps where one lookup's result informs the next query.

**Multi-query retrieval** — Generating several paraphrases of a query, retrieving for each, and merging results.

**NDCG (Normalized Discounted Cumulative Gain)** — A ranking metric rewarding relevant documents placed higher, supporting graded (non-binary) relevance.

**Non-parametric / external knowledge** — Information outside a model's weights, retrievable and updatable without retraining.

**Parametric knowledge** — Information encoded in a model's weights at training time; fixed until retraining/fine-tuning.

**Query rewriting / expansion** — Transforming a raw query into forms better suited to retrieval.

**RAGAS** — An open-source reference-free RAG evaluation framework defining faithfulness, answer relevance, context precision, and context recall.

**Recall@k** — The fraction of truly relevant documents appearing in the top-k retrieved results.

**Reciprocal Rank Fusion (RRF)** — A rank-based (not score-based) algorithm for fusing multiple retrieval result lists.

**Recursive character splitting** — Chunking that tries progressively smaller separators (paragraph → sentence → word → character) until chunks fit a size threshold.

**Re-indexing** — Rebuilding a vector index from scratch, typically after a model, chunking, or schema change.

**Reranking** — A second retrieval stage re-scoring a small candidate set with a more precise (usually cross-encoder) model.

**Retrieval-Augmented Generation (RAG)** — Augmenting LLM generation with information retrieved from an external source at inference time; embed query → retrieve chunks → insert as context → generate.

**Semantic chunking** — Splitting text where embedding-similarity between consecutive sentences drops sharply, aligning chunks to topic shifts.

**Sparse retrieval** — Retrieval via high-dimensional, mostly-zero term-frequency vectors (e.g., BM25); fast, exact on keywords, blind to synonyms.

**Top-k retrieval** — Retrieving the k vectors nearest the query vector.
