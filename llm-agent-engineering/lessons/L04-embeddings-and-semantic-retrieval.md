# L04 — Embeddings & Semantic Retrieval

> **The enabling move**: convert meaning into geometry — then search that geometry. Embeddings let you find the text that is relevant to a query even when it shares no keywords with it.

**Tier:** Novice · **Lesson handle:** Build a minimal RAG pipeline — chunk five documents, embed them, store locally, retrieve top-3 chunks for five test queries, and evaluate whether the retrieved chunks are actually what each query needed.

---

## Intuition

Imagine a library where books are not sorted by title or author but by meaning. Books about "machine learning" and books about "neural networks" sit near each other even if those exact words never appear in the other's title. A query for "deep learning" retrieves both, and also books on "backpropagation" — because they share conceptual territory.

That is what a vector store does. An embedding model converts any piece of text into a point in a very high-dimensional space (768 to 3072 dimensions is typical). The geometry of that space is trained so that text with similar meaning lands in the same neighborhood. Cosine similarity between two points measures how close they are — and close means semantically related.

The retrieval loop: at indexing time, split documents into chunks, embed each chunk, store the vectors. At query time, embed the query, find the nearest vectors in the store, return the corresponding text chunks. Inject those chunks into the model's context. The model answers grounded in retrieved evidence rather than in statistical memory.

This pattern — Retrieval-Augmented Generation — is the dominant architecture for knowledge-intensive LLM applications. See [RAG](../../rag/_index.md) for full treatment.

```mermaid
flowchart TD
    A["Documents"] --> B["Chunk"]
    B --> C["Embed each chunk"]
    C --> D[("Vector store")]
    Q["Query"] --> E["Embed query"]
    E --> F["Search vector store<br/>(top-k ANN)"]
    D --> F
    F --> G{"Re-rank?"}
    G -->|"yes"| H["Cross-encoder re-rank<br/>top-50 to top-5"]
    G -->|"no"| I["Inject chunks into context"]
    H --> I
    I --> J["Model generates<br/>grounded answer"]
```

*Indexing (left) happens once per document; the query path (right) runs on every request and optionally re-ranks before injection.*

---

## What's Actually Happening

### What Is an Embedding?

An embedding model is a transformer trained with a different objective than a generative LLM. Rather than predicting the next token, it is trained to produce representations where semantically similar texts are close in cosine distance. The output is a fixed-length vector — a list of floats — regardless of input length.

Popular embedding models:
- **OpenAI text-embedding-3-small / large**: Strong quality, SaaS only, $0.020/M tokens (small)
- **Cohere embed-v3**: Strong multilingual quality, SaaS
- **BGE-M3**: Open-weight, runs locally, excellent multilingual quality, good choice when you need on-premise
- **E5-mistral-7b**: Larger open-weight, very strong on benchmarks

The output dimensionality matters for storage and search cost. 1536 dimensions (text-embedding-3-small) requires 6KB per chunk as float32. At 1M chunks, that is 6GB of vectors — manageable in most stores.

### Chunking

Embedding models have their own context limits (typically 512–8192 tokens). Large documents must be split into chunks before embedding. Chunking strategy is a critical quality knob:

**Fixed-size chunking**: Split every N tokens with M tokens of overlap. Simple to implement. Works for most cases. Overlap prevents information loss at chunk boundaries.

**Semantic chunking**: Split on sentence or paragraph boundaries rather than token counts. Produces more coherent chunks. Worth the complexity for high-quality retrieval applications.

**Document-structure chunking**: Use the document's own structure (headings, sections, list items). Best for structured documents (technical docs, legal contracts). Requires parsing.

Typical defaults: 256–512 token chunks, 50 token overlap. Tune these for your specific content type and test retrieval quality.

### Vector Stores

A vector store indexes embedding vectors and provides efficient approximate nearest-neighbor (ANN) search. Options:

- **FAISS (local)**: Facebook's open-source library. No server required. Good for prototyping and batch processing.
- **pgvector**: Postgres extension. If you are already on Postgres, this is the lowest-friction path.
- **Pinecone**: Managed SaaS, easy to get started, generous free tier, strong for production. See [Pinecone guide](../../pinecone/_index.md).
- **Qdrant**: Open-source with managed option. Strong filtering support (metadata filters combined with vector search).
- **Weaviate**: Open-source with managed option. Built-in hybrid search.

For a panel company: respondent profiles, survey question banks, interview transcripts, and tagged response corpora are all natural vector store candidates. A profile search like "find respondents similar to this description" is precisely what dense retrieval is built for.

A stored chunk is a vector plus metadata, keyed by an ID you control:

```json
{
  "id": "handbook_pdf_chunk_007",
  "values": [0.0123, -0.0456, 0.0891, "... 1536 floats total"],
  "metadata": { "source": "handbook.pdf", "chunk_index": 7, "text": "..." }
}
```

Querying returns the nearest neighbors with their metadata attached, ready to inject into context:

```python
results = index.query(vector=query_embedding, top_k=3, include_metadata=True)
```

### Cosine Similarity

The standard similarity metric for text embeddings. Given two vectors A and B:

```
cos(θ) = (A · B) / (|A| × |B|)
```

Result ranges from -1 (opposite) to 1 (identical). In practice, text embeddings cluster in positive space (0.7–1.0 for related texts, 0.3–0.6 for unrelated). Most vector stores return similarity scores alongside results; set a threshold to filter low-quality matches.

### Dense vs. Sparse vs. Hybrid Retrieval

**Dense (embedding-based)**: Catches semantic similarity. Misses exact keyword matches when the keywords are rare or domain-specific. Fails when the query uses vocabulary not in the embedding model's training distribution.

**Sparse (BM25, keyword)**: Catches exact keyword matches. Fast. Misses paraphrases and synonyms. Classic search engine approach.

**Hybrid**: Run both, merge result lists (with Reciprocal Rank Fusion or a learned combiner). Almost always outperforms either alone for real-world document corpora where queries are a mix of keyword and semantic.

For production use, always evaluate whether hybrid outperforms dense-only on your data. The overhead is modest; the quality improvement can be significant.

### Re-ranking

First-pass retrieval (ANN search) is approximate and optimizes for recall. Re-ranking is a second pass that computes more precise relevance scores for the top-K candidates and re-orders them.

Cross-encoder re-rankers (Cohere Rerank, BGE re-ranker) process the query and each candidate together, allowing fine-grained interaction between them. They are too slow to run over the full corpus but fast enough to score 20–100 candidates. A typical pipeline: retrieve top-50 with ANN, re-rank to get top-5, inject top-5 into context.

Re-ranking is a significant quality upgrade for complex queries and is underused in most RAG implementations.

---

## The Workflow

**Step 1: Load and chunk your documents.**
Split each document into chunks of your target size with overlap. Store each chunk with its metadata (source document, chunk index, any relevant attributes).

**Step 2: Embed each chunk.**
Call the embedding model API (or run locally) for each chunk. This is a one-time or infrequent batch operation — only re-embed when documents change.

**Step 3: Store vectors in a vector store.**
Insert vectors with their metadata. For FAISS (local): build the index. For managed stores: upsert with a unique ID.

**Step 4: At query time, embed the query.**
Use the same embedding model as indexing. Query and document embeddings must be from the same model and dimensionality.

**Step 5: Search the vector store.**
Retrieve top-k results. Start with k=5; tune later.

**Step 6: (Optional) Re-rank.**
If using a re-ranker, pass the query and top-k chunks through it. Take the top 3–5 re-ranked results.

**Step 7: Inject into the model context.**
Format retrieved chunks clearly (with source labels), inject into the prompt. Tell the model to cite which chunk supports each claim.

**Step 8: Evaluate retrieval quality.**
For each test query, check: was the relevant chunk in the top-k? This is the recall metric. A retrieval failure upstream means the generator cannot possibly give a correct answer.

---

## Produce the Artifact

```markdown
## RAG Pipeline Build Log

**Documents used:** [list]
**Chunking strategy:** [fixed-size / semantic / structure-based]
**Chunk size:** [N tokens] | **Overlap:** [M tokens]
**Embedding model:** [name]
**Vector store:** [FAISS / pgvector / Pinecone / other]

### Test queries and retrieval results
| Query | Top-3 chunks retrieved | Correct chunk in top-3? | Notes |
|-------|----------------------|------------------------|-------|
| Q1 | chunk 3, chunk 7, chunk 1 | Yes | |
| Q2 | ... | No — correct chunk was #8 | Chunk boundary issue? |

**Retrieval recall @3:** X/5

**Observations:**
[What worked? What failed? Any patterns in the failures?]

**One change you'd make to improve retrieval:**
[Based on what you observed]
```

---

## Pitfalls

**Pitfall 1: Chunking too large.**
The tell: retrieved chunks contain the relevant sentence plus 400 tokens of irrelevant surrounding content. The model answers correctly but wastes context budget on noise. Fix: smaller chunks (128–256 tokens) with metadata about the source. Or use parent-document retrieval: index small chunks but return the parent paragraph.

---

**Pitfall 2: Chunking too small.**
The tell: retrieved chunks are single sentences with no surrounding context. The model cannot interpret them without the surrounding passage. Fix: ensure chunks are coherent semantic units, not isolated sentences. Minimum ~100 tokens.

---

**Pitfall 3: Mismatched embedding models.**
The tell: you index with one embedding model version and query with another. Cosine distances are no longer meaningful. Fix: track which embedding model produced each batch of vectors. Re-embed when changing models.

---

**Pitfall 4: Not evaluating retrieval quality separately from generation quality.**
The tell: your RAG pipeline gives wrong answers, and you tune the generative prompt without checking whether the retrieval is returning the right chunks. Fix: evaluate retrieval (was the right chunk in the top-k?) as a separate metric from generation (was the final answer correct?). Retrieval failures cannot be fixed with prompting.

---

**Pitfall 5: k=5 for all queries.**
The tell: simple queries need one chunk; complex queries need ten; you hardcode k=5 for all of them. Under-retrieval misses relevant content; over-retrieval stuffs the context with noise. Fix: tune k per query type. For simple factual queries, k=2–3. For synthesis questions, k=8–12.

---

## Terms Used

- **Embedding**: A dense vector encoding the semantic meaning of a piece of text, produced by an embedding model.
- **Cosine similarity**: A measure of the angle between two vectors, used to assess semantic similarity. Range -1 to 1; higher is more similar.
- **Vector store**: A database that indexes embedding vectors and supports approximate nearest-neighbor search.
- **ANN (Approximate Nearest Neighbor)**: An efficient algorithm for finding the most similar vectors in a large database without an exhaustive search.
- **Chunking**: Splitting documents into fixed or semantic units before embedding, because embedding models have context limits.
- **RAG (Retrieval-Augmented Generation)**: An architecture that retrieves relevant text chunks at query time and injects them into the model's context.
- **Hybrid retrieval**: Combining dense (embedding) and sparse (keyword) retrieval and merging results.
- **Re-ranking**: A second-pass precision step that scores the top-k retrieved candidates more precisely and reorders them.
- **BM25**: A classic keyword-based retrieval algorithm that scores documents by term frequency and inverse document frequency.

---

## Going Deeper

**Read:** The [RAG guide](../../rag/_index.md) for full depth on chunking strategies, retrieval evaluation, and advanced patterns.

**Read:** The [Pinecone guide](../../pinecone/_index.md) for managed vector store setup and production patterns.

**Practice:** Swap your chunking strategy (fixed → semantic) and re-run your retrieval eval. Measure whether recall improves. Tune chunk size.

**Practice:** Add BM25 hybrid retrieval alongside your dense retrieval. Compare recall on queries that contain rare domain terms.

**Bridge to L05 — Tool Calling:**
Embeddings and retrieval let the model access knowledge stored at index time. But some tasks need live data — current database state, real-time calculations, external APIs. Tool calling is how the model requests that live data (or takes actions). L05 covers the tool-calling pattern.
