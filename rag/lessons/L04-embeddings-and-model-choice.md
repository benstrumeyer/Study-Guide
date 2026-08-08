# Embeddings and Model Choice: Turning Text Into Searchable Vectors
> **The lens sets the ceiling**: the embedding model you pick determines what "similar" means — get it wrong and no amount of indexing cleverness recovers lost recall.

**Tier:** Novice  ·  **Lesson handle:** Benchmark at least two embedding models on YOUR corpus and query set using a retrieval metric (recall@k or hit rate), then produce a short decision memo justified by accuracy-per-dollar, dimensionality, and domain fit.

---

## Intuition

Picture a vast library where every book, article, and memo has been assigned coordinates on a giant map. Books about cardiovascular surgery cluster near each other. Legal contract clauses cluster somewhere else entirely. When you walk in and ask a question, a librarian translates your question into coordinates, then walks to that neighborhood and hands you the nearby books.

That coordinate system is what an embedding model builds. It converts any chunk of text — a sentence, a paragraph, an entire document — into a list of numbers (the vector) whose position encodes meaning. Texts that mean similar things end up close together in that space. Texts that mean different things end up far apart.

The critical insight: **the librarian's map is baked in at training time**. If the map was drawn mostly from general web text, the medical cluster might be lumped vaguely near "science" with no fine-grained topology. Ask about "cardiomyopathy treatment protocols" and the librarian walks to roughly the right neighborhood but cannot distinguish a research abstract from a patient brochure. A model trained or fine-tuned on medical text draws a much sharper map — the clusters are precise, the neighborhoods are small, and retrieval is accurate.

This is why model choice is not a leaderboard lookup. The public benchmark (MTEB) measures average quality across a wide task mix on public datasets. Your RAG system lives in one specific neighborhood of that map. The model that wins the overall race might lose badly in your neighborhood.

---

## What's Actually Happening

### From tokens to vectors

An embedding model is a neural network — typically a transformer encoder — that reads your text and outputs a fixed-length list of floating-point numbers. For a 1 536-dimensional model, every chunk of text becomes a point in 1 536-dimensional space, regardless of whether the input was three words or three hundred.

A real embedding API call returns exactly that — an index and a vector of floats, wrapped in a small envelope:

```json
{
  "data": [
    {"index": 0, "embedding": [0.0123, -0.0087, 0.0451, "...1533 more floats"]}
  ],
  "model": "text-embedding-3-small",
  "usage": {"prompt_tokens": 8, "total_tokens": 8}
}
```

The numbers themselves are meaningless individually. What matters is the geometric relationships between vectors. Two vectors that are "close" in that space came from texts that the model judged semantically related during training.

### Distance metrics: cosine, dot-product, Euclidean

Three distance functions dominate:

**Cosine similarity** measures the angle between two vectors, ignoring their magnitude. Two texts can use completely different vocabulary but if they express the same idea, their vectors will point in roughly the same direction. Cosine is the default for most text retrieval because it is length-invariant: a short query and a long document can still score high if they mean the same thing.

**Dot product** is cosine times magnitude. If all your vectors are normalized to unit length (common in practice), dot product and cosine are identical. Un-normalized, dot product rewards longer, denser texts. Some newer models are trained and served using dot product because it is slightly cheaper to compute; check your model's documentation for which it expects.

**Euclidean distance** (L2) measures the straight-line distance between two points. It is sensitive to magnitude: a short text's vector might be far from a semantically identical long text's vector just because one is a smaller number. Euclidean is less common for text retrieval but shows up in some image and multimodal embedding spaces.

**Rule of thumb**: use the metric your model was trained with. Applying cosine to a model trained with dot product, or vice versa, degrades quality measurably. This is specified in the model card or API documentation.

### Dimensionality: how many numbers per vector

More dimensions generally allow the model to encode finer distinctions, but at cost:

- **Storage**: 1M chunks at 1 536 dimensions (float32) costs about 6 GB. At 3 072 dimensions, 12 GB. At 256 dimensions, 1 GB.
- **Compute**: ANN search time scales with dimensionality. Halving dimensions roughly halves query latency.
- **Quality**: fewer dimensions compress meaning; you lose subtle distinctions. But the loss is non-linear — cutting from 3 072 to 768 usually costs less quality than cutting from 768 to 192.

The practical takeaway: dimensionality is a cost-quality dial, and you should measure the tradeoff on your own data rather than assuming bigger is better.

### The Matryoshka trick: front-loading meaning

Matryoshka Representation Learning (MRL), introduced at NeurIPS 2022, trains models to pack the most semantically important information into the first dimensions of the vector. The loss is applied not just on the full vector but simultaneously at multiple truncation points — say, 64, 128, 256, 512, 1 536.

The result: you can safely truncate a 1 536-dimensional embedding to 256 dimensions and retain most retrieval quality. OpenAI's `text-embedding-3-large` (3 072 dimensions), when truncated to 256 dimensions, outperforms their previous `text-embedding-ada-002` (1 536 dimensions) on the MTEB benchmark.

Why does this matter in practice?

1. **Cost reduction**: if you are storing or querying millions of vectors, dropping from 1 536 to 512 dimensions cuts your vector storage and ANN compute by two thirds.
2. **Tiered retrieval**: embed a first-pass candidate set at 256 dimensions (fast, cheap), then re-score the shortlist at full 1 536 dimensions (accurate). Two passes, one model.
3. **Faster iteration**: smaller indexes rebuild faster during development.

MRL is now standard in frontier models. `text-embedding-3-small`, `text-embedding-3-large`, and Cohere `embed-v4` all support it. If a model does not support MRL truncation, you cannot safely drop dimensions post-hoc — the information is distributed across all dimensions, not front-loaded.

### Query vs. document asymmetry

A user's query ("how do I treat cardiomyopathy in pediatric patients?") and the matching document chunk (a 300-word clinical guideline paragraph) are structurally very different. The query is short, telegraphic, and intent-bearing. The document is long, contains evidence, and may not even include the question's exact words.

Most embedding models handle this reasonably because they are trained on (query, relevant-document) pairs via contrastive learning. But the asymmetry has two practical implications:

**Instruction prefixes**: some models (especially open-weight ones like `e5-large` and the `Qwen3-Embedding` family) require you to prepend different instructions when embedding queries versus documents:
```
# When embedding a query:
"Instruct: Retrieve relevant passages for this question\nQuery: how do I treat cardiomyopathy..."

# When embedding a document chunk:
"passage: Cardiomyopathy management in pediatric populations involves..."
```
Skipping the instruction drops recall significantly on these models. Read the model card.

**Asymmetric model families**: newer entrants like Voyage AI's `voyage-4` family separate the query encoder from the document encoder — a lighter query model that shares a vector space with a heavier document model. You embed your corpus once with the expensive model, then embed queries at runtime with the cheap one. Document embedding is a one-time sunk cost; query embedding is a per-request cost that scales with traffic. At 10 000 queries per second, query embedding costs can exceed document embedding costs by an order of magnitude, so this asymmetry matters.

---

## The Model Landscape (as of mid-2026)

Rather than a complete rankings table, here are the families you need to understand. **Check current docs for all pricing and exact dimension counts** — these change frequently.

### Proprietary API models

**OpenAI `text-embedding-3-small` / `text-embedding-3-large`**
The workhorses of proprietary embedding. `text-embedding-3-small` outputs 1 536 dimensions; `text-embedding-3-large` outputs 3 072 dimensions. Both support MRL truncation natively via the `dimensions` API parameter. Pricing as of this writing: `text-embedding-3-small` at roughly $0.02/M tokens, `text-embedding-3-large` at roughly $0.13/M tokens — a 6.5x premium. Both support batch mode at half price. Straightforward integration, reliable uptime, no infrastructure to run. Check current docs for exact figures.

**Google Gemini Embedding**
As of mid-2026, Gemini Embedding holds the top position on the English MTEB leaderboard. Strong across retrieval, classification, and clustering tasks. Available via the Gemini API and Vertex AI. Relevant if your organization is already in the Google Cloud ecosystem.

**Cohere `embed-v4`**
Cohere's current flagship embedding model, released April 2025. Notable for being genuinely multimodal: it embeds text and images into the same 1 536-dimensional vector space, supporting 256, 512, 1 024, and 1 536 output dimensions via MRL. This means you can index screenshots of slides, PDF page images, figures, and tables directly alongside text chunks without converting visual content to text first. Pricing: roughly $0.12/M text tokens and $0.47/M image tokens — check current docs. Available on AWS Bedrock and Azure Marketplace. If your corpus has significant visual content (financial reports, technical diagrams, slide decks), embed-v4 deserves serious evaluation.

**Voyage AI `voyage-4` family**
Specializes in asymmetric retrieval. Strong on code and long-document retrieval. Used widely in legal, financial, and code-search applications where domain vocabulary is dense. A credible alternative to OpenAI and Gemini for teams that need non-Google, non-Microsoft APIs for data-residency reasons.

### Open-weight models

**`Qwen3-Embedding` family (Alibaba)**
As of mid-2026, the 8B parameter variant scores around 70.58 on MTEB v2 — competitive with proprietary leaders. Available in 0.6B, 1.8B, and 8B variants under an open license. Requires instruction prefixes for queries. Strong multilingual support. Good choice when you need high quality with no per-token cost (you run it on your own GPU) and your data contains non-English text.

**Microsoft `Harrier-OSS-v1`**
A 27B open-weight model scoring around 74.3 on MTEB v2 — among the highest open-weight scores recorded. MIT license. Requires serious GPU memory (A100 or H100 class). If you have the infrastructure, this is the open-weight ceiling as of mid-2026.

**NVIDIA `Llama-Embed-Nemotron-8B`**
Currently tops the multilingual MTEB. Fully open-weight, built on a Llama base. The strongest free option for genuinely multilingual corpora (multiple languages mixed in the same index).

**`Jina v5` family**
Apache 2.0 license. The text-small variant (677M parameters) scores 71.7 on MTEB v2, offering a strong quality-to-parameter-count ratio — useful when you want to self-host but have constrained GPU memory.

### The MTEB leaderboard and why it misleads

MTEB (Massive Text Embedding Benchmark) is the de-facto public benchmark. It aggregates performance across tasks: retrieval, classification, clustering, semantic textual similarity, summarization. A model's overall MTEB score is an average across all these task types and all these datasets.

Your RAG system is not an average. It is one specific retrieval task on one specific corpus. The problems with relying on MTEB rank:

1. **Task mismatch**: a model that excels at clustering might be mediocre at retrieval. MTEB's averaged score hides this.
2. **Domain mismatch**: MTEB datasets are predominantly English, general-domain, and publicly available. A model trained partially on your domain's text (medical, legal, financial, code) will outperform a higher-MTEB model that never saw that vocabulary.
3. **Version discontinuity**: MTEB v2 (current as of 2026) scores are not comparable to MTEB v1 scores. A model that was "top" under v1 may rank differently under v2. Comparing across versions produces meaningless conclusions.
4. **Contamination risk**: some models may have trained on MTEB evaluation datasets, making their scores inflated.

The correct move: treat MTEB as a shortlist filter, not a final answer. Use it to find three to five plausible candidates, then evaluate those candidates on your own data.

---

## The Workflow (Copy This)

### Step 1: Characterize your corpus and queries

Before touching code, answer these questions:

- What language(s)? (One language → any strong model; multiple languages → prioritize multilingual models like Nemotron-8B or Qwen3)
- Does the corpus contain images, tables, or figures that carry essential information? (Yes → evaluate multimodal models like Cohere embed-v4)
- What is the domain? (General web text → any strong model; specialized vocabulary → prioritize fine-tuned or domain-adapted models)
- How many chunks will you index at launch? How many at peak? (Millions → storage and ANN cost matter; thousands → you can afford larger dimensions)
- What is your query volume per day? (High → query embedding cost and latency matter; low → optimize for quality first)
- Do you have an existing index you would need to re-embed if you switch models? (Yes → factor re-embedding cost into the decision)

### Step 2: Assemble a golden evaluation set

This is the most important step and the one most teams skip. You need:

- **50 to 200 representative queries** drawn from actual user questions or realistic synthetic ones. More is better; fewer than 30 produces noisy results.
- **For each query, the relevant chunk(s)** — the passages that correctly answer it. These are your ground-truth labels.

How to get them:
- Pull real queries from logs if you have a prototype running.
- Write them by hand based on your domain knowledge.
- Use a language model to generate (query, relevant chunk) pairs from your corpus and manually filter the obviously wrong ones. This is faster than pure manual annotation.

Store these as a JSON list:
```json
[
  {
    "query": "what is the maximum dose of metformin for adults?",
    "relevant_chunk_ids": ["chunk_042", "chunk_118"]
  },
  ...
]
```

### Step 3: Embed with candidate models

Pick two to four candidates based on your Step 1 answers. For most teams, a reasonable starting shortlist is:
- One cheap proprietary model (e.g., `text-embedding-3-small`)
- One strong proprietary model (e.g., `text-embedding-3-large` or Gemini Embedding)
- One open-weight model appropriate to your domain (e.g., Qwen3-Embedding-8B)

Embed your full corpus with each model. Store the vectors separately (one index per model candidate). This does not have to be production infrastructure — a local FAISS index or even numpy dot-product search is fine for evaluation.

```python
import numpy as np
from openai import OpenAI

client = OpenAI()

def embed_chunks(chunks: list[str], model: str) -> np.ndarray:
    response = client.embeddings.create(input=chunks, model=model)
    return np.array([e.embedding for e in response.data])

# Embed with both candidates
vecs_small = embed_chunks(corpus_chunks, "text-embedding-3-small")
vecs_large = embed_chunks(corpus_chunks, "text-embedding-3-large")
```

### Step 4: Measure recall@k and hit rate

For each query in your golden set, embed the query with the same model, retrieve the top-k chunks by cosine similarity, and check whether the relevant chunks appear in those top-k.

**Recall@k**: of the N relevant chunks for this query, how many appeared in the top-k results? Averaged across all queries.

**Hit rate@k** (simpler and more common in practice): for each query, did at least one relevant chunk appear in the top-k? Averaged across all queries. This is a binary per-query pass/fail.

```python
def cosine_similarity(a: np.ndarray, b: np.ndarray) -> np.ndarray:
    a_norm = a / np.linalg.norm(a)
    b_norm = b / np.linalg.norm(b, axis=1, keepdims=True)
    return b_norm @ a_norm

def hit_rate_at_k(
    query_embeddings: np.ndarray,
    doc_embeddings: np.ndarray,
    golden: list[dict],
    chunk_ids: list[str],
    k: int = 5
) -> float:
    hits = 0
    for i, item in enumerate(golden):
        scores = cosine_similarity(query_embeddings[i], doc_embeddings)
        top_k_ids = [chunk_ids[j] for j in np.argsort(scores)[::-1][:k]]
        if any(cid in top_k_ids for cid in item["relevant_chunk_ids"]):
            hits += 1
    return hits / len(golden)
```

Run this for each candidate model at your chosen k (k=5 and k=10 are typical starting points).

### Step 5: Compute accuracy-per-dollar

For each candidate:

```
Embedding cost = (total corpus tokens / 1_000_000) * price_per_M_tokens
Re-embedding cost = embedding cost  # you pay this again every time you switch models
Query cost per month = (queries_per_day * 30 * avg_query_tokens / 1_000_000) * price_per_M_tokens
```

Build a simple table:

| Model | Hit rate@5 | Corpus cost (one-time) | Query cost/month | Dimensions |
|---|---|---|---|---|
| text-embedding-3-small | 0.78 | $X | $Y | 1536 (MRL: 256–1536) |
| text-embedding-3-large | 0.84 | $X | $Y | 3072 (MRL: 256–3072) |
| Qwen3-Embedding-8B | 0.86 | GPU cost | $0 (self-hosted) | 4096 |

The winner is rarely the highest raw score. It is the model that delivers acceptable quality at a cost you can sustain.

### Step 6: Test MRL truncation if applicable

If your winner supports MRL, repeat Step 4 at reduced dimensions (e.g., 512 and 256) and plot the quality-vs-dimension curve. You may find that 512 dimensions costs 70% less storage while losing only 1-2 percentage points of hit rate — a trade worth taking.

### Step 7: Document your decision

Write the memo (see next section).

---

## Produce the Artifact

Fill in this decision memo template. Keep it short — one page maximum.

```markdown
# Embedding Model Decision Memo

**Date:** YYYY-MM-DD
**Corpus:** [brief description — e.g., "42 000 chunks from internal legal contracts, English only"]
**Query set:** [e.g., "120 golden query-passage pairs assembled from analyst questions"]
**Evaluated at:** k=5 and k=10

## Results

| Model | Hit rate@5 | Hit rate@10 | Corpus embed cost | Query cost/month (est.) | Dimensions used |
|---|---|---|---|---|---|
| [Model A] | | | | | |
| [Model B] | | | | | |
| [Model C] | | | | | |

Pricing as of [date] — check current docs before re-running cost estimates.

## MRL truncation result (if tested)

[e.g., "text-embedding-3-large at 512 dimensions achieves hit rate@5 of 0.81 vs 0.84 at 3072 dims,
saving 83% of storage at a 3-point quality cost. Acceptable."]

## Recommendation

**Selected model:** [name]
**Dimensions:** [full or truncated]
**Metric:** [distance function — cosine/dot-product]

**Justification:**
- Accuracy: [how it compared to alternatives]
- Cost: [corpus cost + monthly query cost at expected volume]
- Domain fit: [why it fits this corpus specifically]
- Operational: [API vs. self-hosted, latency profile, MRL support]

## Re-embedding cost if we switch later

[Corpus size in tokens] × [new model price] = $[X] one-time cost.
[Note: factor this into future model-upgrade decisions.]

## What we did NOT choose and why

- [Model X]: [one sentence reason — e.g., "Higher MTEB score but 6.2x the corpus cost for only
  a 1-point hit rate improvement; not worth it at current volume."]
```

---

## Pitfalls

### Pitfall 1: Choosing based on MTEB rank alone

**What happens**: you pick the current #1 on MTEB, embed your corpus, and hit rate@10 is worse than a cheaper model you dismissed.

**Fix**: always run your own benchmark on your own corpus and query set. MTEB is a shortlist filter, not the answer. A model that trained on text from your domain will typically outperform a higher-ranked general-purpose model.

---

### Pitfall 2: Mixing metrics from different MTEB versions

**What happens**: you compare "Model A scored 65 on MTEB" with "Model B scored 71 on MTEB" and assume B is better, but A was scored under v1 and B under v2.

**Fix**: only compare MTEB scores within the same benchmark version. If you are reading a model card that does not specify the version, treat the score with suspicion. Run your own benchmark.

---

### Pitfall 3: Forgetting instruction prefixes on instruction-tuned open-weight models

**What happens**: you embed queries and documents with the same generic call. Recall drops 10–20 percentage points. You conclude the model is weak and switch to a proprietary API.

**Fix**: read the model card for every open-weight model you evaluate. Models like `e5-large`, `Qwen3-Embedding`, and the `instructor-*` family require different text prefixes for queries versus documents. The README will specify the exact strings. Apply them consistently.

---

### Pitfall 4: Using MRL truncation on a model not trained with MRL

**What happens**: you take a standard embedding model, truncate the output vector from 1 536 to 256 dimensions to save cost, and retrieval quality collapses because the information is distributed across all dimensions, not front-loaded.

**Fix**: only truncate dimensions on models explicitly trained with MRL (Matryoshka Representation Learning). This is stated in the model card. OpenAI's `text-embedding-3-*` family, Cohere `embed-v4`, and models fine-tuned with the `sentence-transformers` MRL loss support it. Everything else does not.

---

### Pitfall 5: Ignoring re-embedding cost when planning

**What happens**: you pick a model to ship with, build a production index with 50M chunks, then discover six months later that a new model meaningfully improves quality. Re-embedding 50M chunks at the new model's price costs thousands of dollars and weeks of engineering.

**Fix**: at decision time, explicitly estimate re-embedding cost as part of your model selection. If two models are close in quality, the one with lower per-token pricing is cheaper not just now but also when you upgrade. Document this in your decision memo so the team has the estimate when it is needed.

---

### Pitfall 6: Not separating retrieval quality from generation quality when something goes wrong

**What happens**: the end-to-end answer quality is poor. You assume the embedding model is weak and spend time replacing it, but the actual problem was bad chunking (from L03) causing the right content to be split across chunks that individually score low.

**Fix**: always isolate the retrieval layer before blaming the model. Run your recall@k measurement independently before evaluating end-to-end answer quality. If recall@k is high (the right chunks are retrieved), the problem is downstream — in prompt construction or generation. If recall@k is low, then model or chunking is the lever to pull.

---

### Pitfall 7: Applying the wrong distance metric

**What happens**: you store embeddings from a model trained with dot product similarity, then configure your vector store to use cosine similarity. Ranking order is subtly wrong; quality degrades in ways that are hard to diagnose.

**Fix**: look up the recommended similarity metric in the model's documentation and configure your vector store to match. Most libraries default to cosine; some models require dot product. This is a one-line configuration but it matters.

---

## Terms Used

**Embedding**: a fixed-length list of floating-point numbers that represents a piece of text as a point in high-dimensional space. Texts with similar meanings end up close together.

**Vector space**: the mathematical space in which embeddings live. "Close" in this space means semantically similar.

**Cosine similarity**: a measure of the angle between two vectors, ranging from -1 to 1. 1 means identical direction (very similar meaning); 0 means perpendicular (unrelated); -1 means opposite.

**Dot product**: the sum of element-wise products of two vectors. Equivalent to cosine similarity when both vectors are unit-length (normalized). Often used as the default in models that normalize output.

**Euclidean distance** (L2 distance): the straight-line distance between two points in vector space. Sensitive to vector magnitude; less common for text retrieval.

**Dimensionality**: the number of floating-point numbers in each embedding vector. Higher dimensions encode finer distinctions at greater cost.

**Matryoshka Representation Learning (MRL)**: a training technique that front-loads the most important semantic information into the first dimensions of the vector, enabling quality-preserving truncation. Named after Russian nesting dolls.

**MTEB** (Massive Text Embedding Benchmark): the standard public benchmark for embedding models, aggregating performance across retrieval, classification, clustering, and other tasks. Useful for shortlisting candidates; not a substitute for domain-specific evaluation.

**Recall@k**: the fraction of relevant documents that appear in the top-k retrieved results. Measures how much relevant content you surface.

**Hit rate@k** (also called Precision@k in some literature): the fraction of queries for which at least one relevant document appears in the top-k results. A binary pass/fail per query, averaged across all queries.

**Query vs. document asymmetry**: the structural difference between a short user query (intent-bearing, telegraphic) and a long document passage (evidence-bearing, verbose). Good embedding models and retrieval systems account for this difference.

**Instruction prefix**: a task-specific string prepended to text before embedding, used by instruction-tuned models to signal whether the input is a query or a document. Required for correct behavior on models like `e5`, `Qwen3-Embedding`, and `instructor-*`.

**Contrastive learning**: the training objective used by most embedding models, which trains the model to pull (query, relevant-document) pairs close together and push (query, irrelevant-document) pairs apart.

**Multimodal embedding**: an embedding model that maps text and images (and sometimes other modalities) into the same vector space, enabling cross-modal retrieval.

**Re-embedding cost**: the one-time cost of re-processing your entire corpus through a new embedding model when you switch or upgrade. A hidden but significant factor in model selection decisions.

---

## Going Deeper

**MTEB leaderboard**: browse the current rankings at huggingface.co/spaces/mteb/leaderboard. Filter by task type (Retrieval only) and by language to get a more relevant shortlist than the overall ranking.

**Sentence Transformers library**: the de-facto library for running open-weight embedding models locally. The documentation covers MRL fine-tuning, instruction prefixes, and evaluation utilities. Relevant if you are evaluating or fine-tuning open-weight models.

**MRL paper**: "Matryoshka Representation Learning" (Kusupati et al., NeurIPS 2022) — the original technical paper explaining why front-loading dimensions works and the multi-granularity loss formulation.

**Domain fine-tuning**: if none of the off-the-shelf models score acceptably on your golden set, the next move is fine-tuning an open-weight model on (query, relevant chunk) pairs from your domain using contrastive loss. The `sentence-transformers` library supports this. Expect a meaningful recall improvement on specialized corpora.

**Hybrid retrieval (L06 preview)**: even a well-chosen embedding model can miss exact-keyword matches — a user who searches for a specific product SKU or legal citation number relies on lexical matching. Lesson 6 covers how to combine dense vector retrieval with BM25 sparse retrieval into a two-stage hybrid pipeline, and how a cross-encoder reranker then re-scores the combined candidate set to produce a precise final ranking. Good model choice here in L04 makes the dense half of that hybrid as strong as possible.
