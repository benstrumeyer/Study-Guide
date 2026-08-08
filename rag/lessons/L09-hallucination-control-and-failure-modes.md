# Hallucination Control and Failure Modes
> **Diagnose before you fix**: treating "hallucination" as one undifferentiated problem guarantees you apply the wrong remedy.

**Tier:** Expert  ·  **Lesson handle:** Catalogue the real failure modes from your eval harness, classify each as retrieval vs. grounding vs. source-quality failure, and ship a targeted mitigation for the dominant class. Show the post-fix faithfulness and abstention numbers.

---

## Intuition

Imagine you hire a research assistant to answer questions from a filing cabinet. When they give you a wrong answer, there are at least four completely different reasons it could have happened:

1. **The file was never in the cabinet.** They searched, found nothing useful, and guessed anyway.
2. **The file was there, but they misread it.** The right document was in their hands and they still got it wrong.
3. **The file exists but is five years out of date.** The document was accurate once; reality moved on.
4. **Someone slipped a fake memo into the cabinet.** Adversarial or accidental corruption crept into the corpus.

Each failure demands a completely different fix. If you retrain your assistant to be more careful (an analogy for prompt engineering or fine-tuning) when the problem is actually that the filing cabinet is out of date, you have wasted your effort and the answers are still wrong.

Production RAG works exactly the same way. The word "hallucination" collapses all four failure modes into one, which is why systems that treat it as a single problem never fully fix it. This lesson builds the taxonomy, teaches you to route a failure to its class, and then match each class to its appropriate guardrail.

---

## What's Actually Happening

### The failure taxonomy

Every RAG failure can be placed in one of four buckets. The classification drives everything that comes next.

**Class 1 — Retrieval miss.** The correct supporting evidence was never returned by the retriever. Either it does not exist in the index, the query embedding did not land close enough to the relevant chunks, or the metadata filter excluded it. The model then operates without grounding and either refuses (good) or fabricates (bad). Faithfulness scores for these answers are often deceptively high because the model's fabrication is internally consistent with the retrieved (irrelevant) context — the judge sees the answer tracking the context, just the wrong context.

**Class 2 — Grounding failure.** Good context was retrieved and placed in the prompt, but the model produced an answer that contradicts or ignores it. This is the pure generation-layer failure. It tends to occur when the model's parametric (training-time) knowledge conflicts with the retrieved evidence, when the relevant passage is buried late in a long context window (the lost-in-the-middle effect from L07), or when the model interprets an ambiguous instruction as license to extrapolate. Faithfulness scores are genuinely low here because the answer diverges from context that was actually present.

**Class 3 — Source quality failure.** The retriever faithfully returned the most relevant content in the index, the model faithfully summarized it, and the answer is still wrong — because the source was stale, incorrect, internally contradictory, or adversarially poisoned. This is the hardest failure mode to catch with standard RAG metrics because faithfulness (answer grounded in context) and answer relevance (answer is on-topic) can both score well while the underlying facts are false.

**Class 4 — Over-refusal.** The system abstains on questions it could have answered correctly. This is the mirror image of hallucination. It costs user trust in a different direction and becomes significant if you tighten guardrails too aggressively.

### Why the distinction matters mechanically

The standard RAG evaluation metrics from L08 — faithfulness and answer relevance — are designed to catch Class 2. They compare the answer to the retrieved context and to the question, respectively. They are blind to Class 1 (where the context is irrelevant but the answer tracks it) and blind to Class 3 (where the context is wrong). Your eval harness will give you a high faithfulness score on a system that is confidently reporting stale or poisoned information, if you only run faithfulness checks without also verifying the source layer.

This is why L08 emphasized attributing failures to the right stage. Now you will learn what to do once you have made that attribution.

### The faithfulness vs. answer-relevance split in practice

Faithfulness asks: "Is every claim in the answer supported by the retrieved context?" A pure faithfulness failure looks like an answer that states something the chunks do not say.

Answer relevance asks: "Does the answer actually address the question?" A pure answer-relevance failure looks like an answer that is factually grounded in the context but does not answer what was asked — often because the wrong chunks were retrieved.

A useful diagnostic heuristic: if faithfulness is low and answer relevance is reasonable, suspect Class 2 (grounding failure). If both are low, suspect Class 1 (retrieval miss pulling in off-topic chunks). If both are high but you have domain knowledge that the answer is factually wrong, suspect Class 3 (source quality).

```mermaid
flowchart TD
    A["Faithfulness score"] --> B{"Faithfulness low?"}
    B -->|No| C{"Faithfulness and relevance both high,<br/>but answer factually wrong?"}
    C -->|Yes| D["Class 3: source quality failure"]
    C -->|No| E["No failure detected"]
    B -->|Yes| F{"Answer relevance reasonable?"}
    F -->|Yes| G["Class 2: grounding failure"]
    F -->|No| H["Class 1: retrieval miss"]
```
*The diagnostic heuristic as a decision tree: faithfulness and answer relevance together route a failing case to one of the three detectable classes.*

---

## The Workflow (copy this)

This is a structured debugging and mitigation loop. Run it after you have baseline eval numbers from your harness.

**Step 1 — Pull your failure set from the eval harness.**

Filter your golden set to questions where faithfulness falls below your threshold (commonly 0.7 for general systems, 0.85+ for high-stakes domains — check current RAGAS documentation for default scoring behavior). Also pull any questions flagged by your answer-relevance judge. You now have a failure corpus to classify.

**Step 2 — Classify each failure by hand (sample at least 20–30 cases).**

For each failing question, inspect three things:
- What chunks were actually retrieved? (Log them at serve time — if you are not logging retrieved context you cannot debug this.)
- Is the right answer findable somewhere in the index? Run a targeted similarity search for the correct answer text to check.
- Does the model's answer track the retrieved chunks, or does it diverge?

Assign each case a class label: retrieval-miss, grounding-failure, source-quality, or over-refusal. Tally the distribution. Your dominant class determines where to invest first.

**Step 3 — Deploy the matching mitigation.**

Below, each class gets its mitigation. Implement the one that matches your dominant failure class before touching the others.

**Step 4 — Re-run the eval harness.**

Compare faithfulness, answer relevance, and your new abstention rate (fraction of questions where the system declines to answer) before and after. Report both directions: did faithfulness go up? Did abstention go up more than you intended?

**Step 5 — Iterate on the minority classes.**

Once the dominant class is under control, move to the next largest failure bucket. Do not try to solve all four at once — the mitigations interact, and you need clean signal to tune each.

---

## Mitigations by Failure Class

### Class 1 — Retrieval miss: abstention and retrieve-grade-regenerate

The defining characteristic of a retrieval miss is that no retrieved chunk actually supports the correct answer. Your first guardrail is an **LLM-as-judge relevance gate**: before passing chunks to the answer generator, have a fast prompt ask whether each chunk is actually relevant to the question. If none pass, abstain.

```python
RELEVANCE_GATE_PROMPT = """
You are a strict relevance judge.

Question: {question}

Candidate chunk:
\"\"\"
{chunk}
\"\"\"

Does this chunk contain information that would directly help answer the question?
Answer with a single word: YES or NO.
""".strip()

def gate_chunks(question: str, chunks: list[str], llm) -> list[str]:
    """Return only chunks that pass the relevance gate."""
    passing = []
    for chunk in chunks:
        verdict = llm.complete(
            RELEVANCE_GATE_PROMPT.format(question=question, chunk=chunk)
        ).strip().upper()
        if verdict == "YES":
            passing.append(chunk)
    return passing
```

If `gate_chunks` returns an empty list, you have strong evidence of a retrieval miss. At that point you have two options:

**Option A — Hard abstention.** Return a canned "I don't have enough information to answer this" response. Simple, safe, predictable.

**Option B — Corrective RAG (CRAG) pattern.** Rewrite the query and try again. The CRAG architecture, introduced in a 2024 paper, scores retrieved documents as CORRECT, INCORRECT, or AMBIGUOUS using a lightweight evaluator, and on INCORRECT or AMBIGUOUS triggers a fallback: usually a web search or a broader index query with a rewritten query. If the fallback also fails the gate, then abstain.

```python
def corrective_rag(question: str, retriever, web_search, llm) -> str:
    chunks = retriever.retrieve(question)
    passing = gate_chunks(question, chunks, llm)

    if not passing:
        # rewrite query and try web search fallback
        rewritten = llm.complete(f"Rewrite this query for a web search: {question}")
        web_chunks = web_search(rewritten)
        passing = gate_chunks(question, web_chunks, llm)

    if not passing:
        return "I don't have enough information to answer this reliably."

    return generate_answer(question, passing, llm)
```

The key metric to track here is **retrieval recall on your golden set** — the fraction of questions for which at least one correct chunk was in the top-K results. If this is below ~0.80, fix retrieval before adding generation-layer guardrails; you are pouring water into a leaking bucket.

### Class 2 — Grounding failure: faithfulness check and citation enforcement

The model had good context and ignored or contradicted it. Two tools address this directly.

**Tool A — Post-generation faithfulness check using NLI or LLM judge.**

After generating the answer, decompose it into atomic claims (one sentence or sub-clause each) and verify each claim against the retrieved chunks. This is the claim-level grounding check.

```python
CLAIM_CHECK_PROMPT = """
You are a strict fact-checker.

Source documents:
\"\"\"
{context}
\"\"\"

Claim to verify: "{claim}"

Is this claim fully supported by the source documents above?
Answer: SUPPORTED, CONTRADICTED, or NOT_MENTIONED.
""".strip()

def check_faithfulness(answer: str, context: str, llm) -> dict:
    claims = split_into_claims(answer, llm)  # another LLM call
    results = {}
    for claim in claims:
        verdict = llm.complete(
            CLAIM_CHECK_PROMPT.format(context=context, claim=claim)
        ).strip()
        results[claim] = verdict
    
    unsupported = [c for c, v in results.items() if v != "SUPPORTED"]
    faithfulness_score = 1.0 - len(unsupported) / max(len(claims), 1)
    return {"score": faithfulness_score, "unsupported_claims": unsupported}
```

If `faithfulness_score` falls below your threshold, you have two options: strip the unsupported claims and return the remainder, or gate the entire answer and abstain.

This is essentially what RAGAS's faithfulness metric automates. Using it inline (at serve time, not just in offline eval) turns an evaluation metric into an operational guardrail.

**Tool B — Citation enforcement.**

Require the model to cite the specific chunk for every factual claim. A claim with no citation is automatically flagged for the faithfulness checker. This also creates an audit trail users can inspect.

```
ANSWER_PROMPT = """
Answer the question below using ONLY the provided sources.
For each factual claim in your answer, include a citation like [Source 1] or [Source 2].
If no source supports a claim, omit the claim entirely.
If no sources answer the question, say: "I cannot answer based on available information."

Sources:
{context_with_numbered_labels}

Question: {question}
""".strip()
```

Structural citation enforcement reduces grounding failures because the model must resolve each claim to a source during generation, not after. It is cheaper (no post-hoc NLI pass) but less rigorous.

**Tool C — Retrieve-grade-regenerate loop.**

If the faithfulness check fails, trigger a second generation pass with a stronger grounding instruction, or with the unsupported claims explicitly called out:

```python
def faithful_generate(question, context, llm, max_retries=2):
    for attempt in range(max_retries):
        answer = generate_answer(question, context, llm)
        result = check_faithfulness(answer, context, llm)
        
        if result["score"] >= FAITHFULNESS_THRESHOLD:
            return answer, result["score"]
        
        if attempt < max_retries - 1:
            # Feed back the failures and regenerate
            feedback = "The following claims were not supported: " + \
                       "; ".join(result["unsupported_claims"])
            question = question + f"\n\n[Correction needed: {feedback}]"
    
    # After retries, abstain rather than return a known-unfaithful answer
    return ABSTENTION_MESSAGE, 0.0
```

### Class 3 — Source quality failure: index hygiene and source verification

This is the hardest class to handle because the problem is upstream of the retriever. Your mitigations live at the index layer, not the generation layer.

**Staleness detection.** Attach a `last_updated` timestamp to every document at ingest. At query time, flag chunks older than your staleness threshold and either exclude them or downweight them in ranking. For time-sensitive domains (news, financial data, drug interactions), refresh your index on a schedule and treat uncrawled documents as expired after their TTL expires.

```python
def filter_by_freshness(chunks: list[dict], max_age_days: int) -> list[dict]:
    cutoff = datetime.now() - timedelta(days=max_age_days)
    fresh = [c for c in chunks if c.get("last_updated", datetime.min) >= cutoff]
    if not fresh:
        # All context is stale — flag this to the caller
        return []
    return fresh
```

**Conflict detection.** When retrieved chunks contradict each other on the same claim, this is a signal of either source quality problems or a genuinely contested factual area. You can detect this with a cheap LLM prompt before sending to the generator:

```python
CONFLICT_PROMPT = """
Do any of the following passages contradict each other on factual claims?
Answer YES or NO, and if YES, identify the conflicting claim.

Passages:
{passages}
""".strip()
```

If conflicts are detected, your options are: surface the conflict to the user explicitly ("sources disagree on X"), retrieve additional sources to resolve it, or abstain if the conflict cannot be resolved.

**Index poisoning defense.** Adversarial injection of false documents into a RAG corpus is an active research area (PoisonedRAG, MIRAGE, and related 2024–2025 papers demonstrate real attack vectors). Practical defenses include:

- **Source provenance filtering:** only ingest documents from trusted, allowlisted sources. Reject user-submitted content from the retrieval corpus unless it goes through a review pipeline.
- **Ingestion-time semantic deduplication:** flag newly ingested documents that make novel high-confidence factual claims not present elsewhere in the corpus. These are candidates for human review.
- **Consistency scoring:** when a retrieved chunk contradicts the majority of other retrieved chunks on the same claim, downweight it. The RAGRank paper (2025) applies a PageRank-like trust propagation over the corpus graph for this purpose.
- **Signed provenance:** in high-stakes systems, require cryptographic signatures on ingested documents so the lineage of every chunk is auditable.

### Class 4 — Over-refusal: threshold tuning and graduated responses

If your abstention rate is too high, you are degrading utility unnecessarily. The fix is to tune your relevance gate and faithfulness threshold on a held-out calibration set, not to remove the guardrails entirely.

Also consider **graduated responses** rather than binary abstain/answer. A system can say "I found partial information — here is what I know, but my sources may be incomplete" rather than refusing outright. This preserves utility while signaling uncertainty honestly.

```python
def generate_with_confidence(question, context, llm):
    if not context:
        return {"answer": ABSTENTION_MESSAGE, "confidence": "none"}
    
    answer = generate_answer(question, context, llm)
    faith = check_faithfulness(answer, context, llm)
    
    if faith["score"] >= 0.85:
        return {"answer": answer, "confidence": "high"}
    elif faith["score"] >= 0.60:
        hedged = hedge_answer(answer, faith["unsupported_claims"], llm)
        return {"answer": hedged, "confidence": "partial"}
    else:
        return {"answer": ABSTENTION_MESSAGE, "confidence": "none"}
```

---

## Produce the Artifact

Below is the skeleton of a complete failure-mode audit and mitigation report. Fill it in using your own harness numbers.

```markdown
# RAG Failure Mode Audit — [Your System Name]

## Baseline numbers (pre-fix)
- Faithfulness (RAGAS): ___
- Answer relevance: ___
- Abstention rate: ___  (fraction of queries returning no answer)
- Eval set size: ___ questions

## Failure classification (manual review of N=___ low-scoring cases)

| Class | Count | % of failures | Example question |
|---|---|---|---|
| Retrieval miss | ___ | ___% | "..." |
| Grounding failure | ___ | ___% | "..." |
| Source quality | ___ | ___% | "..." |
| Over-refusal | ___ | ___% | "..." |

## Dominant failure class: [name]

## Mitigation shipped

**What was changed:** [describe the guardrail or fix]

**Where it lives in the pipeline:** [retriever / context filter / prompt / post-generation check]

**Implementation notes:** [anything non-obvious]

## Post-fix numbers

- Faithfulness (RAGAS): ___  (delta: +___)
- Answer relevance: ___  (delta: +___)
- Abstention rate: ___  (delta: +/- ___)

## Interpretation

[Did faithfulness improve? Did abstention spike? Was the trade-off acceptable?]

## Next target failure class

[Which class is now the biggest remaining problem?]
```

---

## Pitfalls

**Pitfall 1 — Using faithfulness as the only signal and missing Class 1 entirely.**

If a retrieval miss pulls in plausible but irrelevant chunks, the model's answer can faithfully track those chunks while still being factually wrong. Faithfulness score is high. You conclude the system is working. It is not. Fix: always inspect answer relevance alongside faithfulness, and periodically audit whether the retrieved chunks actually contain the correct answer.

**Pitfall 2 — Treating all unsupported claims as hallucinations.**

Some claims are background knowledge that no single chunk will explicitly state. "The Eiffel Tower is in France" may not appear verbatim in any chunk about Paris tourism, but it is not a hallucination. Aggressive NLI-based claim checking will flag these as unsupported and drive abstention too high. Fix: tune your claim checker on domain-specific calibration examples, and consider a "background knowledge" exemption tier for uncontroversial facts.

**Pitfall 3 — Post-generation faithfulness checks doubling your latency.**

Running a multi-call NLI or LLM-judge pipeline after every generation is expensive. At scale this can 2x–3x your per-query cost. Fix: profile your failure distribution first. If only 15% of queries fail the faithfulness threshold, gate the expensive check behind a fast cheap proxy (e.g., a lightweight classifier on the retrieved chunks' relevance scores) and only run the full check when the proxy signals risk.

**Pitfall 4 — Fixing the generation layer when the index is the actual problem.**

It is tempting to add more generation-layer guardrails because the retriever feels like a black box. But if 40% of your failures are source quality, adding a faithfulness checker will faithfully report wrong answers without catching them — because the model is faithfully tracking incorrect sources. Fix: audit your index. Pull the actual documents that were retrieved for your worst-performing queries and read them. You will immediately see whether the source layer is the problem.

**Pitfall 5 — Not logging retrieved context in production.**

You cannot classify failures in production if you did not log what was retrieved. Many teams log only the question and answer, which makes it impossible to distinguish retrieval miss from grounding failure after the fact. Fix: log the top-K retrieved chunks (with their source IDs) alongside every query-answer pair. Index these logs so you can replay them through your eval harness.

**Pitfall 6 — Setting a faithfulness threshold without calibrating it on your domain.**

A threshold of 0.7 might be appropriate for general Q&A and catastrophically low for clinical or legal applications. Conversely, a threshold of 0.95 on a casual consumer product will over-refuse on every answer that hedges slightly. Fix: build a small calibration set of known-good and known-bad answers, score them with your faithfulness judge, and find the threshold that maximizes your domain's precision-recall trade-off for the abstention decision.

**Pitfall 7 — Ignoring adversarial surface area at ingest.**

If your pipeline ingests user-submitted content, crawls open web pages, or pulls from a shared document store with broad write permissions, your corpus is potentially poisonable. Fix: treat the ingest pipeline as a security surface. Apply allowlisting of trusted sources, anomaly detection for newly ingested documents that make extreme claims, and periodic audits of the most-retrieved chunks.

---

## Terms Used

**Retrieval miss.** A failure class where the correct supporting evidence was never returned by the retriever, leaving the generator to work without grounding.

**Grounding failure.** A failure class where relevant context was retrieved and placed in the prompt, but the generator produced an answer that contradicts or ignores it.

**Source quality failure.** A failure class where retrieval and generation both worked correctly, but the underlying source documents contain stale, incorrect, or adversarially injected information.

**Over-refusal.** A failure class where the system abstains on questions it could have answered correctly, due to overly conservative guardrails.

**Faithfulness.** A metric quantifying the degree to which every claim in the generated answer is supported by the retrieved context. Computed by decomposing the answer into atomic claims and checking each against the context.

**Answer relevance.** A metric quantifying the degree to which the generated answer actually addresses the question asked, independent of factual correctness.

**Abstention.** The system's decision to decline to answer rather than risk producing an unfaithful or unsupported response. Good abstention is a feature; over-abstention is a failure.

**Claim-level grounding check.** A post-generation verification step that decomposes the answer into individual factual claims and verifies each claim against the retrieved context, typically using an NLI model or LLM judge.

**NLI (Natural Language Inference).** A classification task where a model determines whether a premise entails, contradicts, or is neutral to a hypothesis. Used in RAG to determine whether source documents support or contradict a generated claim.

**CRAG (Corrective RAG).** An architecture pattern that introduces a retrieval quality evaluator before generation; on detecting poor retrieval, it triggers corrective actions such as query rewriting and fallback to web search before generating an answer.

**Retrieve-grade-regenerate loop.** A pattern where a generated answer is checked for faithfulness and, if it fails, the system either rewrites the query and retrieves again, or regenerates with explicit correction guidance, looping up to a fixed number of retries before abstaining.

**Index poisoning.** An adversarial or accidental corruption of the retrieval corpus in which false or misleading documents are injected, causing the retriever to surface them and the generator to produce incorrect answers based on them.

**Staleness.** The condition of a document in the index whose facts were once accurate but no longer reflect current reality, due to the passage of time or changes in the domain.

**Source provenance.** The tracked origin of a document in the index — who created it, where it came from, and when it was ingested — used for trust filtering and audit.

**Relevance gate.** A fast prompt or classifier applied to retrieved chunks before generation that discards chunks that do not address the question, reducing the risk of retrieval misses being silently passed to the generator.

**Graduated response.** A response strategy where the system returns partial information with an explicit uncertainty signal rather than choosing between full-confidence answers and hard abstention.

---

## Going Deeper

**The paper trail.** The CRAG paper (Yan et al., 2024) is the canonical reference for the retrieve-grade-regenerate pattern. MedRAGChecker (2025) demonstrates claim-level verification in a high-stakes domain. The PoisonedRAG and MIRAGE papers (2024–2025) are the clearest treatments of index poisoning attacks and practical defenses.

**NLI models.** For the claim-level faithfulness check, models fine-tuned on textual entailment datasets (such as those from the MNLI or Fever benchmarks) can replace the LLM judge for lower latency at some accuracy cost. Check current Hugging Face model hub for the latest lightweight NLI options, as this landscape changes frequently.

**RAGAS in production.** The RAGAS library (check the current docs at docs.ragas.io) supports both offline eval and online monitoring, including asynchronous faithfulness scoring against live traffic. If you are not yet logging faithfulness scores on production queries, this is the next thing to add.

**The bridge to L10.** Once you have your guardrail layer working and your dominant failure class under control, you will start hitting the architectural limits of a naive RAG pipeline: per-query latency budgets, cost per thousand queries, and freshness SLAs that your current index refresh cadence cannot meet. L10 — Architecting Production RAG — treats these as first-class design constraints and introduces when relationship-aware retrieval (GraphRAG), agentic multi-hop, and long-context routing earn their complexity. The question "should I tighten my faithfulness guardrail or speed up my retrieval?" is fundamentally a cost-latency-quality optimization problem, and that is exactly where L10 begins.
