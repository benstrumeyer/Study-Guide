# Relevance Tuning: top_k, Recall vs Precision, and the ANN Tradeoff
> **Measurement over intuition**: Stop eyeballing search results — build a labeled eval set, sweep top_k, and justify every tuning decision with evidence.

**Tier:** Advanced  ·  **Lesson handle:** Build a small labeled eval set (queries → known-relevant ids), sweep top_k across a few values, and report recall@k and a quality metric for each — then justify a chosen top_k for a RAG use case with evidence, not vibes.

---

## Intuition

Picture a librarian whose job is to hand you the five most relevant books from a library of a million. Two strategies are available.

**Strategy A — Exhaustive:** The librarian physically walks every aisle, reads the spine of every book, and returns the true five best matches. Accuracy: perfect. Time: hours.

**Strategy B — Approximate:** The librarian has memorized a rough mental map of the library — "science fiction is in row 40-60, biographies in 70-90." They jog to the most promising zones, grab the best-looking candidates from those zones, and return five books in minutes. The result is probably the best five. Occasionally book number three is actually the seventh-best in the entire library, but the first and second are always excellent.

Pinecone uses Strategy B. This is **Approximate Nearest Neighbor (ANN)** search. The "mental map" is an index structure (typically HNSW — Hierarchical Navigable Small Worlds) built when you upsert data. The tradeoff is explicit: you accept a small, controlled drop in perfect recall in exchange for millisecond latency at billion-vector scale.

Understanding this tradeoff is the entry point to relevance tuning. Once you accept that "close enough" is a deliberate engineering choice and not a bug, you can start reasoning about:

- How many candidates to retrieve (`top_k`)
- How often the truly relevant items appear in those candidates (recall@k)
- Whether the items you retrieve are actually useful for the downstream task (NDCG, MRR, precision)
- What to do when results are bad — and which layer is actually at fault

The lesson's artifact is a concrete evaluation harness: a labeled query set, a sweep over `top_k` values, and a table of metrics that turns "the search feels off" into "recall@10 is 0.61, which explains why the LLM is hallucinating — here's the fix."

---

## What's Actually Happening

### ANN vs Exact Search

When you call `index.query(vector=..., top_k=10)`, Pinecone does not compare your query vector against every vector in the index. That would be exact k-NN (also called kNN or brute-force search), and it scales linearly with index size — workable at 10k vectors, agonizing at 100M.

Instead Pinecone uses an ANN algorithm. The index structure divides the vector space into navigable regions. At query time the algorithm traverses the graph, exploring the most promising neighborhoods and pruning others early. The result set contains the approximately nearest neighbors — the true nearest neighbors with very high probability, but not a mathematical guarantee.

**What you trade away:** a small probability that a truly relevant vector is skipped because it sits in a region the traversal pruned.

**What you gain:** latency that stays roughly logarithmic with index size rather than linear, and a cost structure that makes large indexes economically viable.

The degree of approximation is controlled internally by Pinecone's infrastructure. You do not directly set HNSW parameters like `ef` in the managed service — but you influence the effective recall through `top_k` and through how you structure your data. (Check current docs for any advanced configuration knobs; the surface area evolves.)

### top_k Is Not Just "How Many Results I Want"

This is the most common misunderstanding at this level. `top_k` has two jobs:

1. **It sets the candidate pool for downstream processing.** If you retrieve 10 vectors and pass them all to an LLM as context, `top_k=10` is your precision budget — every slot is precious.
2. **It influences recall.** Because ANN traversal explores a fixed neighborhood, requesting more results forces the algorithm to explore more of the graph. A `top_k=100` query visits more candidates than a `top_k=5` query — meaning it is less likely to miss a relevant item.

This creates the core RAG tuning pattern: **retrieve wide, then narrow**. Fetch `top_k=50` to maximize recall, pass that set through a cheap reranker or metadata filter, then send the top 5 survivors to the LLM. (Reranking is covered in rung 8 — here we focus on getting the candidate pool right.)

### The Recall/Latency/Cost Triangle

Three things pull against each other:

| Want more of this | Pay with this |
|---|---|
| Recall (find all relevant items) | Larger `top_k` → more latency, more data transferred |
| Low latency | Smaller `top_k` → lower recall |
| Low cost | Fewer query units consumed per second |

There is no free lunch. Your job as an engineer is to find the operating point that satisfies your SLA. That requires measuring, not guessing.

### Measuring Relevance: The Offline Eval Set

An offline evaluation harness has three components:

**1. A labeled query set.** A collection of queries where you have manually identified the ground-truth relevant document IDs. For a RAG system this might be: 30–100 representative user questions, each annotated with the IDs of the chunks that actually answer the question.

**2. Retrieval runs at each `top_k`.** For each query and each candidate `top_k` value, run the query and record which IDs came back.

**3. Metric computation.** Compare the returned IDs against the ground-truth IDs using standard IR metrics.

#### The Metrics

**Recall@k** — the fraction of relevant items that appear in the top-k results.

```
recall@k = |relevant ∩ retrieved_top_k| / |relevant|
```

If a query has 3 relevant documents and your top-10 results contain 2 of them, recall@10 = 0.67. It tells you how much of what matters you are actually finding.

**Precision@k** — the fraction of the top-k results that are actually relevant.

```
precision@k = |relevant ∩ retrieved_top_k| / k
```

If you retrieve 10 items and 3 are relevant, precision@10 = 0.30. In RAG this maps directly to "how much noise am I sending to the LLM?"

**MRR (Mean Reciprocal Rank)** — average of 1/rank of the first relevant result across all queries.

```
MRR = (1/|Q|) * Σ (1 / rank_of_first_relevant_item)
```

MRR = 1.0 means the first result is always the most relevant document. MRR = 0.25 means on average the first relevant result shows up around rank 4. For question-answering RAG, MRR matters a lot — if the best chunk is always in position 8 of 10, the LLM may not weight it correctly.

**NDCG@k (Normalized Discounted Cumulative Gain)** — measures both whether relevant items were retrieved AND whether they are ranked near the top. Items at lower ranks are discounted (weighted less).

```
DCG@k = Σ (relevance_i / log2(i+1))  for i = 1..k
NDCG@k = DCG@k / IDCG@k
```

where IDCG@k is the DCG@k of the ideal ranking. NDCG@k ranges from 0 to 1, with 1 being perfect. This is the richest signal: it rewards getting the most relevant item into position 1 rather than position 8.

For a RAG use case, a practical minimal harness uses **recall@k** (did we find the goods?) plus **MRR** (did we find them near the top?). NDCG@k adds more signal when you have graded relevance (0/1/2 relevance labels rather than binary).

---

## The Workflow (Copy This)

### Step 1 — Build Your Labeled Query Set

Start small: 30 queries is enough to see trends; 100 gives statistical confidence. Quality beats quantity — each query needs at least one known-relevant document ID.

**Sources for labels:**
- Hand-label: have a domain expert answer each question and identify which chunks in your corpus are correct.
- Mine from logs: if users click or upvote results, those are weak positive labels.
- Synthetic: use an LLM to generate (question, relevant_chunk_id) pairs from your corpus, then spot-check.

Format: a JSON or CSV file where each row is `{query_text, relevant_ids: [id1, id2, ...]}`.

```python
# eval_set.json (simplified)
[
  {
    "query": "What is the cancellation policy for enterprise plans?",
    "relevant_ids": ["doc_42_chunk_3", "doc_42_chunk_4"]
  },
  {
    "query": "How do I reset my 2FA device?",
    "relevant_ids": ["doc_17_chunk_1"]
  }
  # ... 28 more
]
```

### Step 2 — Embed Your Queries

Use the **same model** that was used to embed your corpus. This is non-negotiable. A dimension or model mismatch is a silent killer — scores look structured but have no relationship to semantic similarity.

```python
import openai
import json

client = openai.OpenAI()
eval_set = json.load(open("eval_set.json"))

def embed(text: str) -> list[float]:
    response = client.embeddings.create(
        model="text-embedding-3-small",
        input=text
    )
    return response.data[0].embedding

for item in eval_set:
    item["query_vector"] = embed(item["query"])
```

### Step 3 — Run the Sweep

Query Pinecone at each candidate `top_k` value. A practical sweep: `[5, 10, 20, 50, 100]`. Record all returned IDs per query per `top_k`.

```python
from pinecone import Pinecone

pc = Pinecone(api_key="YOUR_KEY")
index = pc.Index("your-index-name")

top_k_values = [5, 10, 20, 50, 100]
results = {}  # {top_k: [{query, relevant_ids, returned_ids}]}

for k in top_k_values:
    results[k] = []
    for item in eval_set:
        response = index.query(
            vector=item["query_vector"],
            top_k=k,
            include_metadata=False,
            namespace="your-namespace"
        )
        returned_ids = [match.id for match in response.matches]
        results[k].append({
            "query": item["query"],
            "relevant_ids": set(item["relevant_ids"]),
            "returned_ids": returned_ids
        })
```

### Step 4 — Compute Metrics

```python
def recall_at_k(relevant: set, returned: list) -> float:
    if not relevant:
        return 0.0
    hits = sum(1 for r in returned if r in relevant)
    return hits / len(relevant)

def reciprocal_rank(relevant: set, returned: list) -> float:
    for i, r in enumerate(returned, start=1):
        if r in relevant:
            return 1.0 / i
    return 0.0

def ndcg_at_k(relevant: set, returned: list, k: int) -> float:
    import math
    dcg = 0.0
    for i, r in enumerate(returned[:k], start=1):
        if r in relevant:
            dcg += 1.0 / math.log2(i + 1)
    # ideal: all relevant items at top positions
    ideal_hits = min(len(relevant), k)
    idcg = sum(1.0 / math.log2(i + 1) for i in range(1, ideal_hits + 1))
    return dcg / idcg if idcg > 0 else 0.0

# Aggregate
import statistics

print(f"{'top_k':>6} | {'recall@k':>9} | {'MRR':>7} | {'NDCG@k':>8}")
print("-" * 40)

for k in top_k_values:
    recalls, rrs, ndcgs = [], [], []
    for row in results[k]:
        recalls.append(recall_at_k(row["relevant_ids"], row["returned_ids"]))
        rrs.append(reciprocal_rank(row["relevant_ids"], row["returned_ids"]))
        ndcgs.append(ndcg_at_k(row["relevant_ids"], row["returned_ids"], k))
    print(
        f"{k:>6} | {statistics.mean(recalls):>9.3f} | "
        f"{statistics.mean(rrs):>7.3f} | {statistics.mean(ndcgs):>8.3f}"
    )
```

### Step 5 — Read the Table and Choose

A real output might look like this:

```
top_k  |  recall@k |     MRR |   NDCG@k
----------------------------------------
     5 |     0.541 |   0.712 |    0.634
    10 |     0.743 |   0.718 |    0.701
    20 |     0.871 |   0.720 |    0.745
    50 |     0.924 |   0.721 |    0.761
   100 |     0.941 |   0.722 |    0.769
```

**What this table tells you:**

- Recall jumps from 0.54 → 0.87 as you go from `top_k=5` to `top_k=20`. That's a big win.
- Beyond `top_k=50`, recall is nearly flat (0.924 → 0.941). Diminishing returns.
- MRR barely moves after `top_k=10`. The first relevant result stabilizes — the relevant items are consistently appearing in the top 10 when they appear at all.

**Justified choice:** For a RAG pipeline that sends up to 5 chunks to the LLM, a rational operating point is `top_k=20` (retrieve wide for recall), apply a lightweight reranker to pick the top 5 (which gets you the MRR/precision benefit). You can show this table in any design review and defend the choice with data.

### Step 6 — Diagnose Bad Results

If your recall@10 is below 0.5, the problem is rarely "Pinecone is broken." Use this checklist:

| Symptom | Likely cause | Investigation |
|---|---|---|
| Relevant doc exists in index but never retrieved | Wrong metric for the model | Check: did you set `metric=cosine` and the model outputs normalized embeddings? |
| Scores all cluster around 0.5–0.6, no clear winners | Dimension mismatch or wrong model at query time | Embed a doc verbatim as a query and check if score ≈ 1.0 |
| Relevant doc exists but in wrong namespace | Namespace routing bug | Query with `namespace=""` (all namespaces) and check |
| Good results for broad queries, bad for specific ones | Chunks are too large; specific info is diluted | Reduce chunk size or try semantic chunking |
| Good results for specific queries, bad for paraphrases | Query phrasing mismatch | Add HyDE (Hypothetical Document Embeddings) or query rewriting |
| Filter removes everything | Filter over-restricts the candidate pool | Test query without filter first; check metadata values match exactly |

```mermaid
flowchart TD
    Start["Recall@10 below 0.5"] --> Q1{"Relevant doc never<br/>retrieved at all?"}
    Q1 -->|"Yes"| C1["Check metric matches model<br/>(cosine vs dotproduct vs euclidean)"]
    Q1 -->|"No"| Q2{"Scores cluster tightly<br/>with no clear winners?"}
    Q2 -->|"Yes"| C2["Check for dimension mismatch<br/>or wrong model at query time"]
    Q2 -->|"No"| Q3{"Relevant doc exists but<br/>in the wrong namespace?"}
    Q3 -->|"Yes"| C3["Check namespace routing logic"]
    Q3 -->|"No"| Q4{"Broad queries fine,<br/>specific queries fail?"}
    Q4 -->|"Yes"| C4["Chunks likely too large<br/>reduce chunk size"]
    Q4 -->|"No"| Q5{"Filter removes<br/>almost everything?"}
    Q5 -->|"Yes"| C5["Filter over-restricts<br/>test without the filter"]
    Q5 -->|"No"| C6["Query phrasing may not match<br/>document phrasing, try HyDE"]
```

*Work the table top to bottom before touching `top_k` — most retrieval failures trace to the pipeline, not the ANN algorithm.*

---

## Produce the Artifact

Below is a self-contained eval harness you can drop into any project. Fill in the five placeholders marked with `# <--`.

```python
"""
eval_harness.py — Pinecone top_k sweep with recall@k, MRR, NDCG@k
"""

import json
import math
import statistics
from pinecone import Pinecone
import openai

# ── Configuration ─────────────────────────────────────────────────────────────
PINECONE_API_KEY = "YOUR_KEY"              # <-- fill in
INDEX_NAME = "your-index"                  # <-- fill in
NAMESPACE = "your-namespace"               # <-- fill in (or "" for default)
EMBED_MODEL = "text-embedding-3-small"     # <-- must match your corpus model
EVAL_FILE = "eval_set.json"               # <-- path to your labeled query file
TOP_K_VALUES = [5, 10, 20, 50, 100]
# ──────────────────────────────────────────────────────────────────────────────


def embed(text: str, client: openai.OpenAI) -> list[float]:
    resp = client.embeddings.create(model=EMBED_MODEL, input=text)
    return resp.data[0].embedding


def recall_at_k(relevant: set, returned: list) -> float:
    if not relevant:
        return 0.0
    return sum(1 for r in returned if r in relevant) / len(relevant)


def reciprocal_rank(relevant: set, returned: list) -> float:
    for i, r in enumerate(returned, start=1):
        if r in relevant:
            return 1.0 / i
    return 0.0


def ndcg_at_k(relevant: set, returned: list, k: int) -> float:
    dcg = sum(
        1.0 / math.log2(i + 1)
        for i, r in enumerate(returned[:k], start=1)
        if r in relevant
    )
    ideal_hits = min(len(relevant), k)
    idcg = sum(1.0 / math.log2(i + 1) for i in range(1, ideal_hits + 1))
    return dcg / idcg if idcg > 0 else 0.0


def main():
    oai = openai.OpenAI()
    pc = Pinecone(api_key=PINECONE_API_KEY)
    index = pc.Index(INDEX_NAME)

    eval_set = json.load(open(EVAL_FILE))
    print(f"Loaded {len(eval_set)} queries.")

    # Pre-embed all queries
    for item in eval_set:
        item["vector"] = embed(item["query"], oai)

    print(f"\n{'top_k':>6} | {'recall@k':>9} | {'MRR':>7} | {'NDCG@k':>8}")
    print("-" * 42)

    for k in TOP_K_VALUES:
        recalls, rrs, ndcgs = [], [], []
        for item in eval_set:
            resp = index.query(
                vector=item["vector"],
                top_k=k,
                namespace=NAMESPACE,
                include_metadata=False,
            )
            returned = [m.id for m in resp.matches]
            relevant = set(item["relevant_ids"])

            recalls.append(recall_at_k(relevant, returned))
            rrs.append(reciprocal_rank(relevant, returned))
            ndcgs.append(ndcg_at_k(relevant, returned, k))

        print(
            f"{k:>6} | {statistics.mean(recalls):>9.3f} | "
            f"{statistics.mean(rrs):>7.3f} | {statistics.mean(ndcgs):>8.3f}"
        )


if __name__ == "__main__":
    main()
```

**Minimal eval_set.json shape:**

```json
[
  {
    "query": "How do I cancel my subscription?",
    "relevant_ids": ["chunk_abc123", "chunk_abc124"]
  },
  {
    "query": "Is there a free trial?",
    "relevant_ids": ["chunk_xyz789"]
  }
]
```

You can run this against any Pinecone index. The output is a table you can paste into a design doc or a PR description.

---

## Pitfalls

### Pitfall 1 — Using `top_k` as Both Retrieval Width and Final Context Size

**Mistake:** Setting `top_k=5` because "the LLM prompt only fits 5 chunks" — and then wondering why quality is poor.

**Fix:** Decouple retrieval from context assembly. Retrieve 20–50 candidates for recall, then trim to 5 for the LLM. The cost of the larger retrieval is small compared to the LLM call itself.

### Pitfall 2 — Treating Pinecone Score as an Absolute Threshold

**Mistake:** Writing `if score > 0.85: include_in_context` without understanding that thresholds vary dramatically by model, metric, and domain.

**Fix:** Never hard-code a score threshold without calibrating it against your eval set. A cosine similarity of 0.78 can be excellent for one model and mediocre for another. Use your eval metrics, not raw scores, to evaluate quality.

### Pitfall 3 — Building an Eval Set on Your Own Test Queries

**Mistake:** Writing the eval queries yourself, from memory of what documents are in the corpus. You'll unconsciously phrase them to match the text that's already there — creating an artificially high baseline.

**Fix:** Have a different person (or an LLM with blind generation) write the queries. Better: mine them from real user logs. The whole point is to simulate the distribution of queries you'll actually receive.

### Pitfall 4 — Ignoring the Chunking Variable

**Mistake:** Tuning `top_k` for hours while the real problem is that your chunks are 2,000 tokens each and the relevant sentence is buried in the middle of one.

**Fix:** Before tuning `top_k`, verify chunking is sensible. A quick diagnostic: take a known-relevant chunk, embed it directly as a query, and check whether it returns itself at score ≈ 1.0. If it doesn't even find itself, the problem is not `top_k` — it's the embedding pipeline.

### Pitfall 5 — Filter Over-Restriction Killing Recall

**Mistake:** Adding a metadata filter (`language == "en" AND tenant_id == "acme"`) and not realizing it has reduced the eligible pool to 50 vectors, making ANN traversal degenerate.

**Fix:** Always test recall with and without the filter. If recall drops dramatically with the filter applied, the metadata values may not match what you think (encoding issues, casing, whitespace). Log the actual metadata values and inspect them directly.

### Pitfall 6 — Evaluating on a Single Query

**Mistake:** Manually running three queries, eyeballing the results, and declaring the system "good" or "broken."

**Fix:** You need at minimum 20–30 queries to get a metric that isn't dominated by noise. Individual queries behave inconsistently — the aggregate tells the story.

### Pitfall 7 — Changing Two Things at Once

**Mistake:** Adjusting both the chunk size and the `top_k` between eval runs, then attributing the improvement to one or the other.

**Fix:** Change one variable per experiment. Log the exact configuration (chunk_size, embed_model, top_k, filter, namespace) alongside each metric snapshot. A simple experiment log in a CSV is enough.

### Pitfall 8 — Conflating ANN Recall with System Recall

**Mistake:** "Pinecone has 99.9% recall on the ANN benchmark, so retrieval isn't my problem."

**Fix:** ANN recall benchmarks measure how often the index returns the mathematically nearest vectors. Your system recall measures how often the semantically relevant documents for your actual queries are returned. These are completely different. The embedding model, chunking strategy, query phrasing, and metadata filters all sit between you and "the right answer" — the ANN algorithm is usually the smallest contributor to retrieval failures.

---

## Terms Used

**ANN (Approximate Nearest Neighbor):** A family of algorithms that find vectors close to a query vector without exhaustively checking the entire index. They trade a small, controlled drop in perfect accuracy for dramatically lower latency at scale.

**Exact k-NN (kNN / brute-force search):** A search strategy that compares the query vector against every vector in the index. Guarantees the mathematically nearest results. Impractical for large indexes due to linear time complexity.

**HNSW (Hierarchical Navigable Small Worlds):** A graph-based ANN index structure commonly used in vector databases. Builds a multi-layer proximity graph at upsert time; traverses it at query time to find approximate nearest neighbors in roughly logarithmic time.

**top_k:** The parameter passed to `index.query()` that specifies how many results to return. Controls both the size of the candidate pool and (indirectly) the coverage of the ANN graph traversal.

**Recall@k:** The fraction of all known-relevant documents that appear within the top-k returned results. Measures whether the retrieval system finds the goods.

**Precision@k:** The fraction of the top-k returned results that are actually relevant. Measures the noise level in the retrieved set.

**MRR (Mean Reciprocal Rank):** The average of 1/(rank of first relevant result) across all queries. Rewards systems that surface a relevant result near the top of the list.

**NDCG@k (Normalized Discounted Cumulative Gain):** An IR metric that measures both coverage and ranking quality, discounting results that appear at lower ranks. A score of 1.0 means the ideal ranking was achieved.

**DCG (Discounted Cumulative Gain):** The unnormalized sum of relevance scores, each divided by log2(rank+1). The foundation of NDCG.

**IDCG (Ideal Discounted Cumulative Gain):** The DCG score that would be achieved by a perfect ranking. Used as the normalizing denominator in NDCG.

**Offline evaluation:** Assessing retrieval quality against a pre-built labeled dataset, without running a live system or users. Enables repeatable, fast comparison of configurations.

**Recall/latency/cost triangle:** The three-way tradeoff in vector search: higher recall requires larger `top_k` (more latency, more cost); lower latency requires smaller `top_k` (lower recall); lower cost conflicts with both.

**HyDE (Hypothetical Document Embeddings):** A query-expansion technique where an LLM generates a hypothetical relevant document for the query, which is then embedded and used as the query vector instead of (or alongside) the original query. Improves recall when queries and documents phrase things differently.

**Retrieve wide, then narrow:** The RAG retrieval pattern of fetching a large candidate pool (e.g., `top_k=50`) for high recall, then reranking or filtering to a smaller set (e.g., top 5) for high precision before sending to the LLM.

---

## Going Deeper

**What to study next:**

- **The Pinecone offline evaluation guide** (docs.pinecone.io/learn/offline-evaluation) — Pinecone's own walkthrough of setting up an evaluation framework with standard IR metrics. Worth reading after completing this lesson.

- **ANN Benchmarks (ann-benchmarks.com)** — An independent benchmark suite that measures recall vs. latency across different index types. Useful for understanding how HNSW parameters translate to real-world tradeoffs, even though you don't set them directly in Pinecone.

- **NDCG in depth** — Wikipedia's treatment of Normalized Discounted Cumulative Gain is unusually good. Work through the formula by hand once on a toy example; it makes the metric intuitive rather than mysterious.

- **HyDE paper (Gao et al., 2022)** — "Precise Zero-Shot Dense Retrieval without Relevance Labels" describes the technique of using LLM-generated hypothetical documents as query vectors to bridge query-document phrasing gaps.

**Bridge to rung 8:**

Once your eval harness is running and you have a recall@k baseline, you'll notice that even at `top_k=50`, some queries return candidates where the truly best document is buried at rank 40. The next rung — Hybrid Search, Sparse Vectors, and Reranking — addresses exactly this: combining dense semantic search with lexical (sparse) signals, and adding a cross-encoder reranker that re-scores your candidate pool to push the truly best results to the top. Your eval harness carries forward unchanged; you'll just see MRR and NDCG improve dramatically when a reranker is in the loop.
