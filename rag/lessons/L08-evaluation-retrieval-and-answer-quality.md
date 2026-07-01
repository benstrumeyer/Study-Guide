# Evaluation: Measuring Retrieval and Answer Quality
> **You can't improve what you can't measure**: the central skill is attributing failures to the right layer — bad retrieval versus bad generation.

**Tier:** Advanced  ·  **Lesson handle:** Build a golden eval set for your corpus and stand up an automated evaluation that scores BOTH retrieval (recall@k) and generation (faithfulness, answer relevance, context precision/recall) via an LLM judge. Use it to localize one concrete failure to a specific stage, then show the metric move after you fix that stage.

---

## Intuition

Imagine you run a hospital's diagnostic lab. Patients come in with symptoms; technicians collect samples; analysts run tests; doctors issue verdicts. If diagnoses are wrong, the failure could be anywhere: the sample was collected badly (wrong tissue, wrong time), the lab ran the wrong assay, or the doctor misread a perfectly good result. Blaming "the lab" as one unit tells you nothing actionable. You need to audit each stage separately, with its own quality metric, before you can fix anything.

A RAG system has exactly the same structure. When a user gets a bad answer, the failure is in one of two places:

1. **Retrieval**: the right chunks were never surfaced — the model had nothing good to work with.
2. **Generation**: the right chunks were retrieved, but the model hallucinated, ignored them, or answered the wrong question anyway.

These two failure modes require completely different fixes. A retrieval miss is fixed by tuning your embeddings, chunking strategy, or hybrid search setup (topics from earlier lessons). A generation failure is fixed in your prompt layer — better grounding instructions, citation forcing, or abstention logic (topics from L07 and L09). If you collapse both into one overall "answer quality" score, you will chase the wrong fix every time.

The eval harness you build in this lesson is the instrument that separates the two. Every metric you wire up answers one precise question about one precise stage. The deliverable — a scored table pinpointing which stage is the bottleneck — is what turns "the system feels off" into "retrieval recall@5 is 0.52; that's the problem."

---

## What's actually happening

### The two metric families

Every RAG metric belongs to one of two families, and knowing which is which prevents a lot of confusion.

**Retrieval metrics** ask: did the retriever surface the chunks that contain the answer? They require a ground truth — you must know, for each query, which chunks *should* have been retrieved. They measure the retriever in isolation, independent of what the generator does with the results.

**Generation metrics** ask: given what was retrieved, did the model produce a faithful, relevant, complete answer? Some of these require a reference answer (ground truth); others are *reference-free* and instead ask an LLM judge to evaluate the response against the retrieved context alone. Reference-free metrics are cheaper to collect but measure a softer signal.

### Retrieval metrics, precisely defined

**Recall@k** — the fraction of relevant chunks that appear somewhere in the top-k retrieved results. If a query has 3 relevant chunks in your corpus and you retrieve 2 of them in the top 10, recall@10 = 2/3 ≈ 0.67. This is almost always the primary retrieval metric: a miss here means the generator never had a chance.

**Precision@k** — the fraction of the top-k retrieved chunks that are actually relevant. High precision means you are not burying the good stuff in noise. Precision and recall trade off: wider k improves recall but hurts precision.

**Hit rate** (also called recall@k in some tooling, confusingly) — a binary version: did *any* relevant chunk appear in the top-k? Useful for question-answering tasks where one correct chunk is sufficient. Easier to collect than full recall because you only need to label whether the question is answerable from the retrieved set.

**MRR (Mean Reciprocal Rank)** — for each query, the reciprocal of the rank at which the *first* relevant chunk appears; then averaged over queries. If the first relevant chunk is rank 1, MRR contribution is 1.0; rank 2 gives 0.5; rank 5 gives 0.2. MRR heavily rewards putting the right chunk first, which matters when you rerank (L06) or when your generator has lost-in-the-middle problems (L07).

**NDCG@k (Normalized Discounted Cumulative Gain)** — a richer variant that supports *graded* relevance (e.g., "highly relevant," "somewhat relevant," "not relevant") rather than binary. It discounts the gain from relevant chunks that appear lower in the list, using a log scale. NDCG@k is the metric of choice when your relevance judgments are not binary — for example, when a chunk partially answers the question.

### Generation metrics, precisely defined

**Faithfulness** (also called groundedness) — does every claim in the generated answer follow from the retrieved context? RAGAS operationalizes this as: decompose the answer into atomic claims; for each claim, ask an LLM whether it is supported by the retrieved chunks; faithfulness = supported claims / total claims. A score of 1.0 means every sentence in the answer has an explicit warrant in the context. A score of 0.4 means the model fabricated more than half its content.

**Answer relevance** — does the answer actually address the question asked? This sounds obvious, but a perfectly faithful answer can still be off-topic — for instance, the model answers a related but different question, or gives a technically true non-answer. RAGAS measures this by having an LLM generate synthetic questions that the given answer would be a good answer *to*, then measuring the cosine similarity of those generated questions to the original query. If the generated questions cluster near the real query, the answer is relevant.

**Context precision** — among the chunks that were retrieved, how many of the *relevant* ones are ranked near the top (as opposed to buried at the bottom behind irrelevant chunks)? RAGAS computes this as the mean of precision@k for each k in the retrieved set, where relevance is determined by whether the chunk contributed to the ground-truth answer. High context precision means the generator sees the good material early, reducing lost-in-the-middle risk.

**Context recall** — do the retrieved chunks collectively cover all the information needed to produce the reference answer? RAGAS operationalizes this by decomposing the reference answer into atomic claims, then asking an LLM whether each claim can be attributed to at least one retrieved chunk. Context recall = attributable claims / total reference claims. A low score here means the retriever missed something the correct answer depends on. This is a generation-side view of the same gap that retrieval recall@k measures from the retrieval-side view.

### Reference-free vs. ground-truth-required metrics

| Metric | Ground truth needed | What you need to label |
|---|---|---|
| Recall@k, Precision@k, MRR, NDCG@k | Yes — relevant chunks per query | Which corpus chunks are relevant for each query |
| Context recall | Yes — reference answer | A correct answer for each query |
| Context precision | Yes — relevant chunks per query | Which corpus chunks are relevant for each query |
| Faithfulness | No (reference-free) | Nothing — uses retrieved context + LLM judge |
| Answer relevance | No (reference-free) | Nothing — uses query + LLM judge |

Reference-free metrics let you run evals on production queries without building a labeled set. But they have a ceiling: an LLM judge can be fooled, disagrees with human raters on edge cases, and cannot tell you whether the retrieved context itself was the *right* context to retrieve. You need at least a small ground-truth set to anchor your retrieval metrics.

### The golden eval set

A golden eval set is a labeled collection of `(query, relevant_chunk_ids, reference_answer)` triples. "Golden" means a human (or a carefully audited generation process) has verified each triple. It is the ground truth against which all your ground-truth-required metrics are computed.

Building one from scratch is labor-intensive. The pragmatic path is to use a tool like RAGAS's `TestsetGenerator` to synthesize candidates — it builds a knowledge graph from your documents and generates queries of varied complexity (single-hop, multi-hop, conditional) — and then have a human spot-check and filter the output. Even 50–100 verified triples is enough to get directionally reliable retrieval metrics. A set of 200–500 triples is sufficient for regression testing across deploys.

### Frameworks

**RAGAS** is the most widely adopted reference for RAG-specific metrics. It defines the four-metric vocabulary (faithfulness, answer relevance, context precision, context recall) that has become standard terminology across the field. Its `evaluate()` function takes a `Dataset` with columns `question`, `answer`, `contexts`, and `ground_truth` and returns all four scores. It also ships `TestsetGenerator` for synthetic golden-set creation. RAGAS uses an LLM (configured by you) as the internal judge for all its metrics. Check the [current RAGAS docs](https://docs.ragas.io/en/stable/) for the latest API, as the interface has evolved across versions.

**DeepEval** (by Confident AI) covers the same metric territory with a pytest-native interface, making it the strongest choice for CI/CD regression gates. You write test cases as `LLMTestCase` objects, decorate test functions with `@pytest.mark`, and assertion failures block deployments. DeepEval's faithfulness implementation leans toward pragmatic interpretation (does the answer mislead?) where RAGAS leans toward strict logical entailment (is every claim supported?). For production gates, DeepEval's CI/CD integration is its main advantage.

**TruLens** (by TruEra, now part of Snowflake) frames evaluation as observability. It wraps your RAG pipeline with an OpenTelemetry-based tracing layer and records spans for each stage. The "RAG Triad" — context relevance, groundedness, answer relevance — maps closely to RAGAS's vocabulary. As of 2025 TruLens is introducing a unified `Metric` class API and has expanded to cover agentic pipelines beyond classic RAG. It is the best choice when you want per-query traces in a dashboard alongside metric scores, rather than a batch eval report.

All three frameworks use an LLM as the internal judge for generation metrics. The quality of the judge matters: use the most capable model you can afford for evaluation (it does not have to be the same model as your generator). Check current pricing/availability for exact judge model choices.

---

## The workflow (copy this)

### Phase 1 — Instrument first, evaluate later

**Step 1: Define your logging schema.**
Every query your system handles should emit a structured log with at minimum:
```
query_id, query_text, retrieved_chunk_ids[], retrieved_chunk_texts[],
generated_answer, latency_ms, timestamp
```
Wire this before you write a single eval metric. You cannot retroactively recover what was retrieved.

**Step 2: Pick your eval framework.**
Start with RAGAS if you want the metric vocabulary and a batch report. Add DeepEval if you need a pytest gate. Add TruLens if you want per-query traces in a dashboard.

### Phase 2 — Build your golden eval set

**Step 3: Identify 5–10 representative query types.**
Cluster by intent: factoid lookups, multi-hop reasoning, comparison questions, out-of-scope queries. You want coverage, not volume — 10 diverse queries reveal more than 100 similar ones.

**Step 4: Generate candidates with RAGAS TestsetGenerator (or manually).**
```python
from ragas.testset import TestsetGenerator
from ragas.llms import LangchainLLMWrapper
from langchain_openai import ChatOpenAI, OpenAIEmbeddings

generator_llm = LangchainLLMWrapper(ChatOpenAI(model="gpt-4o-mini"))
embeddings = OpenAIEmbeddings()

generator = TestsetGenerator(llm=generator_llm, embedding_model=embeddings)
dataset = generator.generate_with_langchain_docs(
    documents,           # your LangChain Document objects
    testset_size=50,
)
df = dataset.to_pandas()
# columns: user_input, reference_contexts, reference, synthesizer_name
```

**Step 5: Human-review every generated triple.**
For each row: (a) is the question reasonable? (b) do the reference contexts actually answer it? (c) is the reference answer correct and complete? Remove or rewrite any that fail. Target: 50–200 verified triples. Save as a CSV or Hugging Face Dataset.

**Step 6: Annotate relevant chunk IDs for retrieval metrics.**
For each query in your golden set, record which chunk IDs from your corpus are relevant. This is the ground truth for recall@k, precision@k, MRR, and NDCG. If your corpus is large, restrict human annotation to the top-20 candidates from a first retrieval pass.

### Phase 3 — Wire up retrieval metrics

**Step 7: Run your retriever over the golden set and collect results.**
```python
results = []
for row in golden_set:
    retrieved = retriever.invoke(row["query"])  # returns list of Documents
    results.append({
        "query_id": row["query_id"],
        "retrieved_ids": [doc.metadata["chunk_id"] for doc in retrieved],
        "relevant_ids": row["relevant_chunk_ids"],  # from your annotation
    })
```

**Step 8: Compute retrieval metrics.**
```python
def recall_at_k(retrieved_ids, relevant_ids, k):
    top_k = set(retrieved_ids[:k])
    relevant = set(relevant_ids)
    if not relevant:
        return None
    return len(top_k & relevant) / len(relevant)

def hit_rate_at_k(retrieved_ids, relevant_ids, k):
    return int(bool(set(retrieved_ids[:k]) & set(relevant_ids)))

def mrr(retrieved_ids, relevant_ids):
    relevant = set(relevant_ids)
    for rank, chunk_id in enumerate(retrieved_ids, start=1):
        if chunk_id in relevant:
            return 1.0 / rank
    return 0.0

# Aggregate over your golden set
import numpy as np
recalls = [recall_at_k(r["retrieved_ids"], r["relevant_ids"], k=5) for r in results]
print(f"Recall@5: {np.nanmean(recalls):.3f}")
mrrs = [mrr(r["retrieved_ids"], r["relevant_ids"]) for r in results]
print(f"MRR: {np.mean(mrrs):.3f}")
```

### Phase 4 — Wire up generation metrics with RAGAS

**Step 9: Build the RAGAS evaluation dataset.**
```python
from ragas import EvaluationDataset, SingleTurnSample

samples = []
for row in golden_set:
    retrieved = retriever.invoke(row["query"])
    answer = generator.invoke(row["query"], contexts=retrieved)
    samples.append(SingleTurnSample(
        user_input=row["query"],
        response=answer,
        retrieved_contexts=[doc.page_content for doc in retrieved],
        reference=row["reference_answer"],
    ))

eval_dataset = EvaluationDataset(samples=samples)
```

**Step 10: Run RAGAS evaluate.**
```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall,
)
from ragas.llms import LangchainLLMWrapper
from langchain_openai import ChatOpenAI

judge_llm = LangchainLLMWrapper(ChatOpenAI(model="gpt-4o"))  # use a capable judge

results = evaluate(
    dataset=eval_dataset,
    metrics=[faithfulness, answer_relevancy, context_precision, context_recall],
    llm=judge_llm,
)
print(results)
# returns a dict: {"faithfulness": 0.82, "answer_relevancy": 0.91, ...}
df = results.to_pandas()
```

### Phase 5 — Diagnose the bottleneck

**Step 11: Read the score table, not the average.**
Look at per-query rows in `df`, not just the aggregate. A query with faithfulness = 0.3 and context_recall = 0.9 has a generation problem (the context was there; the model drifted). A query with faithfulness = 0.9 and context_recall = 0.2 has a retrieval problem (the model was faithful to bad context; the right context was never retrieved).

**Step 12: Fix the failing stage only.**
Make one targeted change (e.g., increase chunk overlap, switch embedding model, add a reranker). Re-run the eval. The metric for that stage should move; the other metrics should stay roughly flat. If multiple metrics move, your change has side effects worth understanding.

**Step 13: Set regression thresholds and gate deploys.**
```python
THRESHOLDS = {
    "faithfulness": 0.80,
    "answer_relevancy": 0.85,
    "context_recall": 0.75,
    "recall_at_5": 0.70,
}
for metric, threshold in THRESHOLDS.items():
    score = scores[metric]
    assert score >= threshold, f"{metric} = {score:.3f} below threshold {threshold}"
```
Run this check in CI on every deploy. A regression in one metric with the others stable immediately tells you which stage the new code broke.

---

## Produce the artifact

Below is the full eval harness skeleton. Fill in the four `# TODO` sections with your corpus, retriever, and generator.

```python
"""
rag_eval_harness.py
A minimal but complete RAG evaluation harness.
Outputs: retrieval metrics (recall@k, MRR) + generation metrics (RAGAS).
"""

import json
import numpy as np
import pandas as pd
from ragas import evaluate, EvaluationDataset, SingleTurnSample
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall,
)
from ragas.llms import LangchainLLMWrapper
from langchain_openai import ChatOpenAI

# ── 1. Load your golden eval set ──────────────────────────────────────────────
# Schema: list of dicts with keys:
#   query_id (str), query (str), relevant_chunk_ids (list[str]),
#   reference_answer (str)
with open("golden_set.json") as f:
    golden_set = json.load(f)

# ── 2. Wire your retriever ────────────────────────────────────────────────────
# TODO: replace with your actual retriever
def retrieve(query: str, k: int = 5):
    """Returns list of dicts: {"chunk_id": str, "text": str}"""
    raise NotImplementedError

# ── 3. Wire your generator ────────────────────────────────────────────────────
# TODO: replace with your actual generator
def generate(query: str, contexts: list[str]) -> str:
    """Returns the generated answer string."""
    raise NotImplementedError

# ── 4. Configure your LLM judge ───────────────────────────────────────────────
# TODO: use the most capable model you can afford for the judge
judge_llm = LangchainLLMWrapper(ChatOpenAI(model="gpt-4o"))

# ── Retrieval metrics ─────────────────────────────────────────────────────────
def recall_at_k(retrieved_ids, relevant_ids, k):
    top_k = set(retrieved_ids[:k])
    relevant = set(relevant_ids)
    return len(top_k & relevant) / len(relevant) if relevant else None

def mrr(retrieved_ids, relevant_ids):
    relevant = set(relevant_ids)
    for rank, cid in enumerate(retrieved_ids, start=1):
        if cid in relevant:
            return 1.0 / rank
    return 0.0

# ── Run eval ──────────────────────────────────────────────────────────────────
retrieval_rows = []
ragas_samples = []

for row in golden_set:
    chunks = retrieve(row["query"], k=10)
    chunk_ids = [c["chunk_id"] for c in chunks]
    chunk_texts = [c["text"] for c in chunks]

    answer = generate(row["query"], chunk_texts[:5])  # pass top-5 to generator

    # Retrieval metrics
    retrieval_rows.append({
        "query_id": row["query_id"],
        "recall@5": recall_at_k(chunk_ids, row["relevant_chunk_ids"], k=5),
        "recall@10": recall_at_k(chunk_ids, row["relevant_chunk_ids"], k=10),
        "mrr": mrr(chunk_ids, row["relevant_chunk_ids"]),
    })

    # RAGAS sample
    ragas_samples.append(SingleTurnSample(
        user_input=row["query"],
        response=answer,
        retrieved_contexts=chunk_texts[:5],
        reference=row["reference_answer"],
    ))

# Retrieval summary
ret_df = pd.DataFrame(retrieval_rows)
print("=== Retrieval Metrics ===")
print(ret_df[["recall@5", "recall@10", "mrr"]].agg(["mean", "min"]).round(3))

# Generation metrics (RAGAS)
ragas_result = evaluate(
    dataset=EvaluationDataset(ragas_samples),
    metrics=[faithfulness, answer_relevancy, context_precision, context_recall],
    llm=judge_llm,
)
print("\n=== Generation Metrics (RAGAS) ===")
gen_df = ragas_result.to_pandas()
print(gen_df[["faithfulness", "answer_relevancy",
              "context_precision", "context_recall"]].agg(["mean", "min"]).round(3))

# ── Regression gate ───────────────────────────────────────────────────────────
THRESHOLDS = {
    "recall@5": 0.70,
    "faithfulness": 0.80,
    "answer_relevancy": 0.85,
    "context_recall": 0.75,
    "context_precision": 0.70,
}

scores = {
    "recall@5": ret_df["recall@5"].mean(),
    **{m: gen_df[m].mean() for m in
       ["faithfulness", "answer_relevancy", "context_precision", "context_recall"]},
}

print("\n=== Regression Gate ===")
all_pass = True
for metric, threshold in THRESHOLDS.items():
    status = "PASS" if scores[metric] >= threshold else "FAIL"
    if status == "FAIL":
        all_pass = False
    print(f"  {metric}: {scores[metric]:.3f} (threshold {threshold}) [{status}]")

if not all_pass:
    raise SystemExit(1)
```

**Golden set format** (`golden_set.json`):
```json
[
  {
    "query_id": "q001",
    "query": "What is the maximum context window of Claude 3.5 Sonnet?",
    "relevant_chunk_ids": ["chunk_042", "chunk_043"],
    "reference_answer": "Claude 3.5 Sonnet supports a context window of 200,000 tokens."
  },
  {
    "query_id": "q002",
    "query": "How does HNSW indexing trade recall for speed?",
    "relevant_chunk_ids": ["chunk_117"],
    "reference_answer": "HNSW builds a hierarchical graph of nodes; during search it navigates the graph greedily, skipping exact comparisons in exchange for logarithmic-time approximate nearest neighbor lookup. The ef_construction and M parameters control how many candidate links are explored, directly trading index build time and recall against query latency."
  }
]
```

---

## Pitfalls

**Pitfall 1: One overall score hides the failing stage.**
A composite "RAG score" that averages retrieval and generation metrics will move in the right direction but will never tell you *which* stage to fix. Always report metrics by layer and look at per-query breakdowns before aggregates.

*Fix:* Structure your dashboard as two rows: retrieval metrics on top, generation metrics on bottom. Never average across rows.

**Pitfall 2: Evaluating on training queries.**
If your golden set was generated from the same documents you used to tune your chunking or embeddings, you get overfitted results. The retriever has been indirectly optimized against these queries.

*Fix:* Hold out a random 20% of your golden set from any tuning decisions. Only run regression gates on this held-out partition.

**Pitfall 3: Trusting a weak LLM judge.**
A small or instruction-tuned model used as a judge will give inconsistent faithfulness scores, especially on borderline cases. It will also agree with whatever the generator said rather than cross-checking against the context.

*Fix:* Use the most capable model available for your judge, separate from your generator. Run a one-time inter-rater reliability check: have two different judge models score the same 20 samples, and spot-check any cases where they disagree by more than 0.3.

**Pitfall 4: Treating context recall as a retrieval metric.**
Context recall (RAGAS) is a *generation-side* metric — it measures whether the retrieved chunks cover the reference answer, using an LLM to decompose the answer. It will be 0 for queries that have no reference answer in your golden set. Retrieval recall@k is the true retrieval-side metric and requires chunk-level annotation, not answer-level annotation.

*Fix:* Keep these metrics in separate columns with clear labels. When retrieval recall@k is low but context recall is not-applicable (no annotation), you have a gap in your golden set, not a retrieval problem.

**Pitfall 5: Golden set drift.**
Your corpus changes. New documents are ingested; old ones are deleted. A golden set built six months ago will reference chunk IDs that no longer exist.

*Fix:* Version your golden set alongside your corpus snapshot. When your corpus changes substantially, re-verify or re-generate the golden set. Track `corpus_version` as a field in your golden set metadata.

**Pitfall 6: Evaluating only the happy path.**
Golden sets built from documents that exist in the corpus won't test how the system handles out-of-scope queries — questions for which no good answer exists and the correct behavior is to say "I don't know."

*Fix:* Add 10–15% "unanswerable" queries to your golden set where `reference_answer` is `null` or `"I don't know"`. Verify that faithfulness stays high (the model doesn't fabricate) and answer relevance gracefully degrades rather than confabulating an answer.

**Pitfall 7: Setting thresholds from vibes.**
Thresholds of 0.8 for faithfulness and 0.7 for recall@5 are reasonable starting points, but they are not universal. A legal contract Q&A system needs faithfulness near 1.0; a creative brainstorming assistant can tolerate more drift.

*Fix:* Calibrate thresholds against a human-rated sample. Take 30 queries, have a domain expert rate the answers as acceptable or unacceptable, and find the metric cutoff that best separates the two groups on your data.

---

## Terms used

**Recall@k** — the fraction of all relevant chunks for a query that appear somewhere in the top-k retrieved results. The primary retrieval metric.

**Precision@k** — the fraction of top-k retrieved chunks that are actually relevant. Trades off against recall as k increases.

**Hit rate** — binary recall: did at least one relevant chunk appear in the top-k? Simpler to annotate than full recall@k.

**MRR (Mean Reciprocal Rank)** — average of 1/rank-of-first-relevant-chunk across queries. Rewards surfacing the right chunk as high as possible.

**NDCG@k (Normalized Discounted Cumulative Gain)** — a position-weighted relevance score supporting graded (non-binary) relevance judgments.

**Faithfulness** — the fraction of claims in the generated answer that are supported by the retrieved context. Measures whether the model stayed grounded. Also called *groundedness*.

**Answer relevance** — whether the generated answer addresses the question that was actually asked.

**Context precision** — among retrieved chunks, are the relevant ones ranked near the top? Measures retriever ordering quality.

**Context recall** — do the retrieved chunks collectively cover all information needed to produce the reference answer? Measures retrieval completeness from the generation side.

**Reference-free metric** — a metric that evaluates output quality without requiring a human-written ground-truth answer, using an LLM judge instead. Examples: faithfulness, answer relevance.

**Ground-truth-required metric** — a metric that compares system output against a human-verified correct answer or set of relevant chunks. Examples: context recall, recall@k, NDCG.

**Golden eval set** — a curated, human-verified collection of `(query, relevant_chunk_ids, reference_answer)` triples used as ground truth for evaluation.

**LLM-as-judge** — the practice of using a capable language model to score outputs against defined criteria, in place of (or alongside) human raters.

**Regression gate** — a threshold check run in CI that blocks a deploy if any metric falls below its threshold, ensuring changes don't silently degrade the system.

**RAGAS** — an open-source Python library defining the canonical four-metric RAG evaluation vocabulary: faithfulness, answer relevance, context precision, context recall. Also provides `TestsetGenerator` for synthetic golden-set creation.

**DeepEval** — an open-source evaluation library with a pytest-native interface optimized for CI/CD regression gating of LLM applications including RAG.

**TruLens** — an evaluation and observability library that wraps RAG pipelines with OpenTelemetry-based tracing and scores the "RAG Triad" (context relevance, groundedness, answer relevance).

**Context window budget** — the token limit available for retrieved chunks in a prompt. Relevant to evaluation because cramming too many low-quality chunks into the prompt degrades generation metrics independently of retrieval quality.

---

## Going deeper

**What to study next:**

- Read the RAGAS paper ("RAGAS: Automated Evaluation of Retrieval Augmented Generation") for the mathematical definitions behind the four metrics. The intuitions above are accurate but the paper gives the exact formulas and the ablations that motivated the design choices.
- Read the Weaviate blog post "Evaluation Metrics for Search and Recommendation Systems" for a thorough treatment of NDCG and its relationship to MAP (Mean Average Precision), which you will encounter in information-retrieval literature.
- Explore the DeepEval docs (confident-ai.com) to see how `@pytest.mark.parametrize` integrates with LLM test cases for CI gating.
- Review TruLens's RAG Triad documentation (trulens.org) if you want span-level traces showing exactly which retrieval call produced which context, rather than a batch report.
- Study the "LLM-as-a-Judge" paper (Zheng et al., 2023) and the follow-up "Judge as a Judge" (2025) for the failure modes of LLM judges: positional bias, verbosity bias, and self-preference bias. These directly affect how you should interpret your faithfulness scores.

**Bridge to the next rung:**

You now have a harness that *measures* where failures occur. Lesson 9 — "Hallucination Control and Failure Modes" — takes the output of your eval as input: when your faithfulness score is low, it teaches you exactly which guardrail to deploy (abstention, claim verification, or self-correcting re-retrieval) to close the gap your metrics just revealed.
