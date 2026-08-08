# Architecting Production RAG: Latency, Cost, and Advanced Patterns
> **Own the whole system**: At the architect level, every choice is a defended tradeoff — not a default.

**Tier:** Master  ·  **Lesson handle:** Produce an architecture decision record for a realistic production RAG: a labeled diagram of every stage, an end-to-end latency budget and cost-per-query model, the freshness/ingestion strategy, and a justified recommendation on whether (and where) to add GraphRAG, agentic retrieval, or long-context routing — with each major choice defended against an alternative.

---

## Intuition

Imagine you are building a reference desk for a hospital. A patient's family walks up and asks a question. In the background, your assistant must:

1. Understand the question (embed it).
2. Sprint to the filing room and pull three relevant folders (retrieve).
3. Have a specialist skim those folders and flag the most important pages (rerank).
4. Bring those pages to a senior physician who reads them and dictates an answer (generate).

Each step takes time and costs money. The family is standing at the desk. If the process takes forty-five seconds, they walk away. If it costs $2 per question, you cannot afford to answer every patient. And some questions — "What is the relationship between Dr. Patel's treatment in ward 3 and the protocol introduced in the 2019 bylaws?" — cannot be answered by pulling three folders at all. They require someone who actually understands how the whole institution connects.

Production RAG is exactly this problem, scaled. The naive pipeline — embed → retrieve → generate — works fine in a Colab notebook. In production it breaks in three ways: it is too slow for real users, too expensive at real volume, and too shallow for real questions. The architect's job is to close all three gaps while staying honest about what each fix costs in complexity, latency, and money.

This lesson is about how to make those decisions on paper — with numbers — before you write a line of production code.

---

## What's actually happening

### The full stage map

A mature production RAG pipeline has more stages than the textbook sketch. Here is the complete picture with realistic latency contributions at each stage. (All numbers are illustrative order-of-magnitude estimates based on typical infrastructure in 2026; always measure your own stack.)

```
OFFLINE PATH (ingestion)
─────────────────────────────────────────────────────────
Raw documents
    │
    ▼
[1] Document parser & extractor
    │  (PDF, HTML, Markdown, DOCX → clean text + metadata)
    ▼
[2] Chunker
    │  (fixed-size / structure-aware / semantic; L3 skill)
    ▼
[3] Context enricher (optional)
    │  (prepend LLM-generated summary per chunk; adds cost at index time)
    ▼
[4] Embedding model
    │  (batch embed; most providers charge per million tokens)
    ▼
[5] Vector store upsert + metadata store write
    │  (stable doc-id and chunk-id keyed; enables incremental update)
    ▼
[6] BM25 / keyword index update (if hybrid; L6 skill)


ONLINE PATH (query)
─────────────────────────────────────────────────────────
User query
    │
    ▼
[A] Query understanding layer (optional)
    │  (rewrite / expand / classify intent; ~50–200 ms if an LLM call)
    ▼
[B] Semantic cache lookup
    │  (embed query; ANN search over cached (query, response) pairs)
    │  ← CACHE HIT: return cached response in ~10–50 ms, skip B→G
    ▼
[C] Query embedding
    │  (~10–30 ms for small models; negligible if batched or cached)
    ▼
[D] First-stage retrieval (dense + sparse / hybrid)
    │  (ANN search over vector store + optional BM25; ~20–100 ms)
    │  Retrieve N=50–200 candidates
    ▼
[E] Metadata filter (optional, applied at D or post-D)
    │  (date ranges, access-control labels, source type)
    ▼
[F] Reranker (cross-encoder)
    │  (~100–400 ms depending on N and model size)
    │  Rerank N → K=5–20 top chunks
    ▼
[G] Prompt assembly
    │  (~5–20 ms; context budget enforcement, citation markers; L7 skill)
    ▼
[H] LLM generation
    │  (dominant latency; ~500–3000 ms for typical answer length)
    ▼
[I] Response post-processing
    │  (citation extraction, abstention check, faithfulness guard; L9 skill)
    ▼
Final answer + sources
```

### Latency attribution

In 2026, for a well-tuned stack, a rough latency breakdown for a mid-complexity query with no cache hit looks like:

| Stage | Typical range | Notes |
|---|---|---|
| Query understanding (if used) | 50–300 ms | Skip if query rewrite not needed |
| Query embedding | 10–50 ms | Near-zero with cached model warm |
| First-stage retrieval | 20–150 ms | Scales with index size and HNSW params |
| Reranker | 100–500 ms | Largest non-generation cost; N matters |
| Prompt assembly | 5–30 ms | Pure compute; negligible |
| LLM generation | 500–3000 ms | Dominates; streaming hides it |
| **Total (p50 no cache)** | **700–4000 ms** | |

The generation step dominates, but it is also the hardest to cut without degrading quality. The retrieval and rerank stages are where the architect has the most leverage.

### Cost attribution per query

Cost has two components: tokens billed and compute provisioned.

**Token costs (check current provider docs for exact pricing):**
- Query embedding: tiny — a user query is rarely more than 100 tokens.
- Reranker: proportional to N × average chunk length. At N=50 and 300 tokens per chunk, that is 15,000 tokens per query through the reranker — relevant if you use an LLM-based reranker rather than a dedicated cross-encoder.
- Generation input: K chunks × 300 tokens + query + system prompt. At K=10 and a 500-token system prompt, expect 3,500–4,000 input tokens.
- Generation output: depends on answer length — typically 200–600 tokens for factual QA.

**Ingestion costs (amortized):**
- Embedding your corpus is a one-time cost paid per token at index time, then re-paid only for changed chunks. This is where batch pricing matters enormously — most providers offer significant discounts for async batch embedding jobs. Check current pricing; costs have dropped dramatically since 2023.
- Re-indexing economics: if your corpus is 10M chunks and 2% change per day, incremental ingestion means re-embedding 200K chunks daily rather than 10M. The cost difference can be an order of magnitude.

**Prompt caching:**
Both Anthropic and OpenAI offer prefix caching where repeated prefixes (system prompts, shared context documents) receive a significant per-token discount on subsequent calls — often around 90% off inputs for cached tokens. (Check current docs for exact cache eligibility rules and pricing.) For RAG systems with stable system prompts and a small number of authoritative documents included in every prompt, this can cut generation input costs substantially.

### Semantic caching: the biggest latency lever

The single highest-ROI optimization in a mature RAG system is semantic caching of complete (query, response) pairs. The mechanism:

1. At query time, embed the query and run a fast ANN search over a cache index of previous query embeddings.
2. If a sufficiently similar query is found (cosine similarity above a tunable threshold, typically 0.92–0.97), return the cached response immediately — no retrieval, no generation.
3. Cache misses proceed through the full pipeline and write their result back to the cache.

Real-world cache hit rates depend heavily on query distribution. For a customer support use case where users ask variations of the same 200 questions, cache hit rates of 40–70% are achievable, collapsing those queries to 10–50 ms responses and eliminating their generation costs entirely. For open-ended research assistants, hit rates may be below 5% and the cache overhead dominates the gain — so you should measure before committing.

### Freshness and incremental ingestion

Every production system faces the question: how stale can the index be?

**The two-lane ingestion model:**

```
Source documents
       │
   ┌───┴───────────────────┐
   │                       │
   ▼                       ▼
[Batch lane]           [Incremental lane]
Full re-index          Change detector watches
(weekly/monthly)       source; on change event,
Handles migrations,    reprocess only affected
schema changes,        chunks and upsert by
reranker updates       stable chunk ID
```

The incremental lane requires three metadata fields on every chunk:
- **Stable document ID** — tied to the source document's identity, not its content hash.
- **Stable chunk ID** — deterministic function of (document ID, chunk position or semantic boundary). Allows in-place updates.
- **Modified timestamp** — so you can query "what changed since last sync?"

Without stable IDs, incremental updates create ghost chunks: the old version lingers in the index alongside the new version, and retrieval returns both.

Full re-indexing is not optional even if you have incremental updates. Schema changes (new embedding model, new chunking strategy) require a full rebuild. The discipline is: run a shadow index, validate it, then atomic cutover with zero downtime.

---

## The workflow (copy this)

This is the procedure for producing an Architecture Decision Record (ADR) for a production RAG system.

**1. Characterize your corpus and query traffic**
Before any architecture decision, answer these four questions:
- What is the corpus size (tokens), structure (flat docs vs. deeply relational), and domain (public vs. proprietary)?
- What is the expected query volume per day and the latency SLA (p50, p95)?
- What is the acceptable cost per query (or cost per 1,000 queries)?
- How often does the corpus change, and how stale is "too stale" (minutes, hours, days)?

**2. Draw the stage diagram**
Adapt the diagram in the previous section to your system. Label every stage with its expected p50 latency. This forces you to find the latency budget before committing to a design.

**3. Set a latency budget and allocate it**
Example: if your SLA is 2,000 ms p50, allocate:
- Semantic cache check: 30 ms
- Query embedding: 20 ms
- First-stage retrieval: 80 ms
- Reranker: 200 ms
- Generation (streaming, time to first token): 400 ms
- Network / serialization: 70 ms
- **Reserve: 1,200 ms** (you will need it)

If any stage is over budget, you have three levers: smaller model, fewer candidates (N), or skip the stage for simple queries.

**4. Build the cost-per-query model**
Make a spreadsheet with columns: stage, tokens in, tokens out, unit price, cost per query. Sum to a total. Multiply by your daily query volume to get monthly cost. This tells you where to invest in optimization.

**5. Decide on caching**
- If query distribution is clustered (support bots, FAQ systems): implement semantic caching first — highest ROI.
- If distribution is highly varied (research, open-ended): skip semantic caching; focus on generation cost reduction (smaller models for simple queries, prompt caching for stable prefixes).

**6. Decide on freshness strategy**
Map your corpus change rate to an ingestion lane:
- Real-time changes (news, live databases): incremental lane with event-driven triggers (webhook → queue → indexer).
- Daily changes (internal docs, wikis): batch incremental on a cron schedule.
- Rarely changes: periodic full re-index is fine.

**7. Evaluate whether naive RAG is sufficient**
Answer these diagnostic questions:
- Do queries require synthesizing information across multiple documents that don't share keywords? → Consider GraphRAG.
- Do queries require multi-step reasoning ("find X, then use X to find Y")? → Consider agentic RAG.
- Is your corpus smaller than ~2M tokens and does it change rarely? → Consider long-context routing for hard queries.
- None of the above? → Naive RAG with hybrid retrieval and a reranker is likely sufficient.

```mermaid
flowchart TD
    Q["Incoming query"] --> A{"Requires synthesis across<br/>docs with no shared keywords?"}
    A -->|Yes| B["Route to GraphRAG"]
    A -->|No| C{"Requires multi-step reasoning<br/>(find X, then use X to find Y)?"}
    C -->|Yes| D["Route to agentic RAG"]
    C -->|No| E{"Corpus is small and static,<br/>and query needs cross-document detail?"}
    E -->|Yes| F["Route to long-context"]
    E -->|No| G["Route to naive hybrid RAG plus reranker"]
```
*The escalation-path decision from Step 7: default to naive RAG, and only add architectural complexity where a diagnosed query pattern demands it.*

**8. Write the ADR**
For each major decision, record: the decision, the alternatives considered, the key tradeoff, and the trigger for revisiting. See the artifact section below.

---

## Produce the artifact

Fill in this Architecture Decision Record template. This is the concrete deliverable for this lesson.

```markdown
# RAG Architecture Decision Record
**System:** [Name / description]
**Date:** [Date]
**Author:** [You]

---

## System Characterization

| Dimension | Value |
|---|---|
| Corpus size | [e.g., 500K chunks / ~150M tokens] |
| Corpus structure | [flat docs / relational / mixed] |
| Query volume | [e.g., 10K queries/day] |
| Latency SLA | [e.g., p50 < 1,500 ms, p95 < 4,000 ms] |
| Cost budget | [e.g., < $0.05 per query] |
| Corpus change rate | [e.g., ~1% of docs change daily] |
| Staleness tolerance | [e.g., updates visible within 4 hours] |

---

## Stage Diagram

[Copy and annotate the diagram from the lesson. Label each stage with its expected p50 latency.]

---

## Latency Budget

| Stage | Allocated (ms) | Measured (ms) | Notes |
|---|---|---|---|
| Semantic cache check | | | |
| Query rewrite (if used) | | | |
| Query embedding | | | |
| First-stage retrieval | | | |
| Reranker | | | |
| Prompt assembly | | | |
| LLM generation (TTFT) | | | |
| Network / overhead | | | |
| **Total p50** | | | |

---

## Cost-Per-Query Model

| Stage | Tokens in | Tokens out | Unit cost | Cost/query |
|---|---|---|---|---|
| Query embedding | | | | |
| Reranker (if LLM-based) | | | | |
| Generation input | | | | |
| Generation output | | | | |
| **Total** | | | | |

Monthly cost at [X] queries/day: $___

---

## Freshness & Ingestion Strategy

**Decision:** [Batch full re-index / incremental only / two-lane hybrid]

**Change detection mechanism:** [Webhook / polling / content hash diff]

**Re-index trigger for full rebuild:** [New embedding model / schema change / quarterly]

**Metadata schema on chunks:**
- `doc_id`: [how generated]
- `chunk_id`: [how generated, must be deterministic]
- `modified_at`: [source field or ingestion timestamp]

---

## Caching Strategy

**Decision:** [Semantic cache / exact cache / no cache / prompt cache only]

**Threshold:** [Similarity cutoff for cache hit, e.g., cosine ≥ 0.94]

**TTL policy:** [How long cached responses are valid]

**Rationale:** [Why this level of caching given your query distribution]

---

## Advanced Pattern Evaluation

### GraphRAG

**Decision:** [Adopt / Defer / Reject]

**Trigger for adoption:** [What query pattern would cause you to add this]

**Rationale:** Microsoft's GraphRAG extracts entities and relationships into a knowledge graph, uses community detection to create hierarchical summaries, and retrieves graph-structured context. It excels when queries require holistic understanding across an entire corpus — "what are the themes in all of these documents?" — rather than lookup of specific facts. The cost: index build time is significantly higher (LLM calls per entity/relationship extraction), and query latency is higher. Reject if your queries are primarily factual lookup. Adopt if your corpus is relationship-dense (legal agreements, org charts, research literature with citations) and users ask synthesis questions.

### Agentic / Multi-hop RAG

**Decision:** [Adopt / Defer / Reject]

**Trigger for adoption:** [What query pattern would cause you to add this]

**Rationale:** Agentic RAG allows the system to plan a sequence of retrievals, evaluate whether retrieved context is sufficient, and re-retrieve if not. The cost: multiple round-trips to the LLM for planning and evaluation (2–5× the latency and cost of a single-pass retrieval). Justified when a meaningful fraction of user queries cannot be answered from a single retrieval round — for example, "compare the budget allocations in Q1 and Q3 reports and identify the largest shift." Start with naive RAG and measure what fraction of queries result in poor answers; if multi-hop failures are the dominant failure mode (from your eval harness, L8 skill), add agentic retrieval selectively via query routing.

### Long-Context Routing

**Decision:** [Adopt / Defer / Reject]

**Trigger for adoption:** [What query pattern would cause you to add this]

**Rationale:** Long-context models (128K–1M+ token context windows) allow you to stuff an entire small document set into the prompt and skip retrieval altogether for certain queries. ICML 2025's LaRA benchmark found that RAG dominates when corpora exceed ~2M tokens or when freshness matters; long-context wins for small static corpora with complex cross-document reasoning. Long-context is 8–82× more expensive than RAG at scale (check current provider pricing for your specific model and token volumes). The correct pattern is a router: classify the incoming query and its likely document span, then route simple factual lookups to RAG and small-corpus synthesis queries to long-context. Only build the router if you have a clear bimodal query distribution that maps cleanly to these two regimes.

---

## Build vs. Buy Decision

| Component | Build | Buy / OSS | Decision | Rationale |
|---|---|---|---|---|
| Chunker | Custom parser | LlamaIndex / Unstructured | | |
| Embedding model | Fine-tune in-house | API (OpenAI, Cohere, etc.) | | |
| Vector store | Self-hosted Qdrant/Weaviate | Managed Pinecone/pgvector | | |
| Reranker | Cross-encoder in-house | Cohere Rerank / Jina | | |
| Semantic cache | GPTCache / custom | Managed cache layer | | |
| LLM | Self-hosted open weights | API | | |

---

## Decision Log

| Decision | Alternatives | Key tradeoff | Revisit trigger |
|---|---|---|---|
| [e.g., Use hybrid retrieval (BM25 + dense)] | [Dense only] | [+5% recall, +40ms latency] | [If latency SLA tightens below 1s] |
| | | | |

---

## Open Questions

- [List anything you could not resolve without production data]
```

---

## Pitfalls

**Pitfall 1: Optimizing latency without measuring it first.**
Teams routinely add a reranker, then decide it is "too slow" and remove it — without ever measuring what it contributed to recall. Before you cut any stage, instrument it. The reranker typically adds 100–400 ms and 15–20% precision improvement; whether that tradeoff is worth it depends on your SLA, not your intuition. Measure first, then decide.

*Fix:* Add a latency trace (OpenTelemetry or a simple timer dict) around every stage in your pipeline from day one. Make the per-stage breakdown visible in your monitoring dashboard before you optimize anything.

---

**Pitfall 2: Deploying semantic caching without tuning the similarity threshold.**
Too high a threshold (0.99) means almost no cache hits — you effectively pay for a cache that does nothing. Too low a threshold (0.85) means you return cached responses to semantically different questions, which produces confidently wrong answers and is worse than no cache.

*Fix:* Tune the threshold on a held-out sample of your real query traffic. For each threshold value, measure: cache hit rate, and accuracy on a manually verified set of similar-but-not-identical query pairs. Pick the highest threshold that keeps accuracy above your bar.

---

**Pitfall 3: Choosing GraphRAG because it sounds impressive.**
GraphRAG's index build involves LLM calls to extract every entity and relationship in your corpus. For a 500K-chunk corpus, this can take hours and cost significantly more than standard embedding. The runtime query also involves graph traversal and community summarization calls, which add latency.

*Fix:* Only adopt GraphRAG if you have confirmed that your users actually ask synthesis questions that naive RAG fails on — and you have the eval numbers to prove it. The diagnostic is: run your eval harness (L8 skill), look at the failure cases, and classify them. If fewer than 10–15% of failures are "required cross-document synthesis," GraphRAG is not your bottleneck.

---

**Pitfall 4: Ignoring the ingestion side of the latency budget.**
Teams focus entirely on query latency but ignore that a slow ingestion pipeline means stale answers in production. A 24-hour ingestion lag is invisible in a notebook but catastrophic in a product where users ask about things that happened this morning.

*Fix:* Treat the ingestion SLA as a first-class requirement alongside the query SLA. Measure end-to-end: how long from document change to the new version being retrievable? Build the incremental lane before you need it, not after your first freshness incident.

---

**Pitfall 5: Ghost chunks from missing stable IDs.**
If you update a document by deleting the old chunk and inserting a new one without a stable chunk ID, old versions of chunks accumulate in the vector store. Retrieval starts returning outdated information alongside new information, and the model synthesizes contradictions without flagging them.

*Fix:* Every chunk must have a deterministic ID derived from (document ID, chunk position) that is stable across re-ingestion. On update, use an upsert operation (insert-or-replace by ID), not delete-then-insert. Audit your index periodically for duplicate chunk IDs pointing to the same document position.

---

**Pitfall 6: Treating "add an agent loop" as a free upgrade.**
Agentic multi-hop retrieval multiplies your LLM calls — a two-hop query may involve one planning call, two retrieval rounds, one synthesis call, and one verification call, totaling 5× the latency and cost of a single-pass query. Deployed unconditionally, this destroys your latency SLA and cost budget.

*Fix:* Use a router. Classify queries by complexity before they enter the pipeline. Simple factual lookups go to single-pass RAG. Only queries classified as "multi-hop required" enter the agent loop. Keep the agent loop timeout-bounded so a runaway reasoning trace cannot blow past your p95 latency target.

---

**Pitfall 7: Confusing "long context window available" with "use it by default."**
Large context windows are seductive — just dump everything in and skip the complexity of retrieval. But long-context inference is dramatically more expensive per query, and latency grows with context length. At scale, the cost differential between RAG and long-context approaches can be an order of magnitude.

*Fix:* Long-context routing is a selective escalation path, not a default mode. Use it only when retrieval provably fails — typically, when the query requires reasoning across a small, bounded document set that you can identify in advance. Build the router on top of an already-working RAG baseline; do not build long-context as the primary path.

---

## Terms used

**Architecture Decision Record (ADR):** A document that records a significant architectural decision, the context in which it was made, the alternatives considered, and the rationale for the choice. ADRs create an audit trail that lets future engineers understand why the system is designed as it is.

**Latency budget:** The allocation of a total latency SLA across individual pipeline stages. Each stage is allocated a maximum millisecond budget; if any stage exceeds its budget, you must cut it or cut another stage to compensate.

**Cost-per-query model:** A spreadsheet-style breakdown of every token cost and compute cost incurred by processing one user query end to end. Used to project monthly infrastructure spend and identify the highest-cost stages.

**Semantic cache:** A cache layer that stores (query embedding, response) pairs and returns cached responses to new queries whose embeddings are sufficiently similar to a cached query, as measured by cosine similarity above a threshold. Eliminates retrieval and generation cost for repeated or near-repeated queries.

**KV cache / prefix cache:** A server-side optimization in LLM inference where the key-value attention matrices for a repeated prefix (system prompt, shared documents) are computed once and reused across calls. Reduces both latency and input token cost for stable prompt prefixes.

**Incremental ingestion:** An ingestion strategy that processes only documents that have changed since the last ingestion run, rather than rebuilding the entire index. Requires stable document IDs, stable chunk IDs, and a change detection mechanism.

**Ghost chunk:** A stale chunk in a vector store that was not properly deleted or replaced when its source document was updated, causing the index to contain multiple versions of the same content.

**GraphRAG:** A retrieval architecture in which the corpus is pre-processed to extract entities and relationships into a knowledge graph, with community detection used to generate hierarchical summaries. Enables synthesis queries that require understanding relationships across the entire corpus. Introduced in published form by Microsoft Research in mid-2024.

**Agentic RAG:** A retrieval architecture in which an LLM reasoning loop decides whether the current context is sufficient to answer the query, and if not, plans and executes additional retrieval steps. Enables multi-hop queries at the cost of additional LLM calls per query.

**Long-context routing:** A query routing strategy that sends queries requiring small-corpus synthesis to a long-context LLM (which receives the full document set in its context window) rather than through the standard retrieval pipeline. Appropriate for bounded corpora where retrieval precision is insufficient.

**Two-lane ingestion:** An ingestion architecture that runs a batch full-re-index lane (for schema changes and large migrations) in parallel with an incremental update lane (for day-to-day document changes), ensuring both correctness and freshness.

**HNSW:** Hierarchical Navigable Small World — the approximate nearest-neighbor index structure used by most vector stores. Tunable via `ef_construction` and `m` (index quality) and `ef_search` (query recall/latency tradeoff). Covered in depth in L5.

**Cross-encoder reranker:** A model that takes (query, candidate chunk) pairs and produces a relevance score by processing both together, as opposed to a bi-encoder which processes them separately. More accurate but more expensive — used in the second stage of a two-stage retrieval pipeline. Covered in L6.

**Shadow index:** A full replica of the vector index built in parallel with the production index, used to validate schema changes (new embedding model, new chunker) before atomic cutover.

**Atomic cutover:** A deployment pattern in which the old index and new index are swapped in a single operation (e.g., alias update in Elasticsearch or Pinecone), ensuring zero-downtime migrations.

**Query router:** A lightweight classifier that assigns incoming queries to a processing path — for example, cache → single-pass RAG → agentic RAG → long-context — based on predicted complexity, query type, or corpus scope.

---

## Going deeper

**What to study next:**

1. **Microsoft GraphRAG repository and paper** (github.com/microsoft/graphrag) — the canonical reference for knowledge graph extraction, community detection, and hierarchical summarization. Read the paper alongside the code to understand the indexing pipeline's cost structure.

2. **LangGraph and LlamaIndex Workflows** — the two dominant frameworks for building agentic RAG with controllable multi-hop loops. Study how they implement planning, tool use, and cycle detection to bound agent loops.

3. **OpenTelemetry for LLM observability** — production RAG without distributed tracing is flying blind. Learn how to instrument every stage so your latency budget is measured, not estimated.

4. **Prompt caching documentation** for your chosen provider — check Anthropic's and OpenAI's current docs for exact cache eligibility rules, minimum prefix lengths, and pricing. This is one of the highest-ROI cost optimizations available and the details change frequently.

5. **RAGAS and TruLens** — the eval frameworks introduced in L8. Running your ADR through a full eval harness before committing to a production architecture is the discipline that separates architects from optimists. Every claim in your ADR should be backed by a number from your eval.

**Bridge to what comes after this curriculum:**

This lesson is the capstone of the RAG track. The natural next horizon is **full agentic systems** — architectures where RAG is one tool among many that an LLM orchestrator can invoke, alongside code execution, API calls, and memory stores. In that world, everything you learned here — latency budgeting, cost modeling, grounding, hallucination control — becomes a module inside a larger system. The same discipline applies: draw the stage diagram, budget each stage, measure before you optimize, and defend every choice against an alternative.

The architect who built a RAG system and can explain every tradeoff on the whiteboard is ready for that world.
