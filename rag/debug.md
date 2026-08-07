---
title: "RAG — Retrieval-Augmented Generation: Debugging at Staff Level"
tags: [rag, ml, study-guide, debugging]
---

# RAG: Debugging at Staff Level

> The defining challenge of debugging RAG is that nothing throws — a fluent, confident, wrong answer looks exactly like a fluent, confident, right one, so your first job is always to make the failure *measurable* before you make it *stop*.

Debugging RAG is not stack-trace work. The pipeline (chunk → embed → index → retrieve → rerank → assemble → generate; see [concepts.md](./concepts.md)) rarely errors — it *degrades*. The bug is a number that dropped, or a class of question that quietly returns garbage while everything else works. This playbook is about localizing degradation across a chain of silent stages, using the instruments on [tools.md](./tools.md).

---

## How this layer fails

RAG failures cluster into a small taxonomy, and naming the class *is* half the fix, because each class lives in a different stage and has a different owner (L09 develops this in depth):

- **Retrieval miss.** The correct passage was never returned. The model never had the evidence, so it fabricated from parametric memory or refused. The failure is *upstream of the model entirely* — chunking, embedding, index, or query. This is the most common RAG bug and the one people most often misdiagnose as "the model is dumb."
- **Grounding failure.** The right chunk *was* retrieved, and the model ignored, misread, or contradicted it. Faithfulness drops while context-recall stays high. The evidence was on the table; the model didn't use it. A prompt/generation problem, not a retrieval one.
- **Source-quality failure (stale / conflicting / poisoned).** The retrieved chunk is outdated, wrong, or contradicts another retrieved chunk. Faithfulness metrics *pass* — the model is faithful to bad context — but correctness fails. The nastiest class, because every retrieval and grounding metric looks green.
- **Over-refusal / under-refusal (calibration).** The model abstains when the context was sufficient, or answers confidently when it should have abstained. A tuning problem in the grounding prompt and abstention threshold.
- **Boundary failure.** The answer spans a chunk boundary, so it is un-retrievable no matter how good the embedder — a chunking-config bug masquerading as a retrieval-quality bug.
- **Filtered-ANN exclusion.** A metadata filter applied after approximate search silently drops the true match because it wasn't in the approximate candidate set — an index-architecture bug that presents as an intermittent, filter-correlated retrieval miss.
- **Ingestion / freshness drift.** A document updated but its old chunks still sit in the index (delete-and-reinsert didn't run), or a half-failed ingest left part of the corpus un-indexed. Presents as "it used to know this" or a sudden recall drop with no code change.

The through-line: **the same symptom — a wrong answer — maps to any of these**, and they live in different stages. You cannot fix by symptom. You must classify first.

---

## The triage sequence

The first fifteen minutes have a fixed order, and the order exists because each step *cheaply rules out a whole stage* so the next step searches a smaller space.

1. **Make it a golden case first (2 min).** Capture the exact failing query and its expected answer into your eval set. You cannot debug a moving target, and "I fixed it" is meaningless without a case that proves it. This also converts a one-off complaint into a permanent regression guard.
2. **Split retrieval from generation — the single most important cut (5 min).** Run generation eval on the failing case and read **faithfulness against context-recall**. High context-recall + low faithfulness = the chunk was there and the model ignored it → **grounding failure, go to the prompt.** Low context-recall = the chunk wasn't there → **retrieval miss, go to the retriever.** This one comparison decides which *half* of the pipeline you spend the next hour in. Doing anything before this cut risks fixing the wrong layer entirely.
3. **If retrieval-side: check the store's health before its algorithm (3 min).** Confirm the corpus is the corpus you think — vector count matches the last ingest, spot-checked IDs resolve. A shocking fraction of "retrieval got worse" is really "the last ingest half-failed." Ruling this out costs one query and saves you from tuning knobs on a broken index.
4. **Drop to the retrieval-debugger notebook (5 min).** Embed the failing query by hand and dump top-N with raw scores. Gold chunk present-high → downstream (reranker/assembly). Present-low → embedding/chunking. Absent → chunking/ingestion. Three lines of output collapse the search space to one stage.

The logic of the order: step 2 halves the problem, step 3 rules out the cheapest and most common retrieval-side cause, step 4 pinpoints the exact stage within the surviving half. You never tune before you've localized.

---

## Localizing the fault

RAG is a *linear chain*, which is a gift — you can bisect it. The strategies:

- **Bisect the pipeline at the retrieval/generation seam.** This is the master cut (triage step 2). Everything upstream of the seam is "did the right context arrive"; everything downstream is "did the model use it." Establish which side owns the bug before subdividing.
- **Bisect the retriever by injecting the gold chunk.** Manually place the known-correct chunk directly into the context and regenerate. If the answer is now right, retrieval was the whole problem and the generator is fine — you've proven the fault is upstream without touching a single embedding. If it's *still* wrong, you have a grounding failure and just saved yourself a fruitless retrieval investigation.
- **Bisect dense vs. sparse.** On a hybrid system (L06), run dense-only and BM25-only separately. If BM25 finds the chunk and dense doesn't, it's an exact-term/embedding problem (rare acronym, product code, number); if dense finds it and BM25 doesn't, it's a phrasing/conceptual gap. The RRF fusion was hiding which retriever was carrying the query.
- **Bisect before/after the reranker.** Compare top-N (pre-rerank) against top-K (post-rerank) for the gold chunk. Present in N, absent in K = the reranker demoted it — the reranker is the bug, not the retriever.
- **Bisect the corpus by query type.** Run the eval harness sliced by bucket (exact-term / conceptual / multi-hop / out-of-corpus). A failure confined to one bucket names the fix: exact-term collapse → add sparse retrieval; multi-hop collapse → the query needs decomposition or GraphRAG, not better chunks.
- **Bisect the timeline.** Diff retrieved-chunk-ID sets between a known-good eval run and the current one. The chunks that *fell out* trace directly to whatever config changed between the runs.

The unifying idea: every bisection **removes a stage from suspicion at the cost of one experiment**. Injecting the gold chunk is the highest-leverage of these — it cleanly separates "wrong context" from "wrong use of context" in a single regeneration.

---

## The hard bugs

**The stale/poisoned source that passes every metric.** A document was updated; the old chunks were never deleted; retrieval returns the outdated chunk; the model faithfully reports it. Faithfulness = green, context-recall = green, answer = wrong. No retrieval or grounding metric can catch this because the model *is* being faithful — to bad data. **How a staff engineer corners it:** you stop trusting faithfulness and check the chunk's *provenance metadata* — source timestamp, document version. The tell is a faithful answer that's factually stale. The systemic fix is a freshness policy and delete-and-reinsert on document update (L10), plus surfacing source timestamps into the answer so staleness is visible, not silent.

**Lost-in-the-middle.** The gold chunk *is* in the context, retrieval eval is perfect, and the answer is still wrong — because the chunk landed in the middle of a long context block where models measurably underweight it (L07). This bug is invisible to everything that stops at chunk IDs. **How you corner it:** you must log and inspect the *verbatim assembled prompt* including final chunk order, then re-run with the gold chunk moved to the front or end. If the answer flips to correct, you've proven a positional failure — fix by ordering most-relevant chunks first and last and tightening the token budget so the middle isn't a dumping ground.

**The filtered-ANN heisenbug.** Retrieval works in your notebook (no filter) and fails in production (with a metadata filter), or fails intermittently as the corpus grows. The filter is being applied *after* approximate search, silently excluding the true match when it falls outside the approximate candidate set (L05). It reproduces only under the exact filter + corpus-size conditions, which is why it feels non-deterministic. **How you corner it:** reproduce with the filter explicitly present, then check whether your store pre-filters at the index level or post-filters. The fix is architectural (a store/config that pre-filters), not a knob tweak.

**The query/document phrasing gap.** A whole class of user phrasings retrieves nothing, while a verbatim sentence from the source retrieves the chunk perfectly. The embedding space simply places the user's words far from the document's words. It hides because your golden set was authored by someone who phrased queries like the documents. **How you corner it:** in the debugger notebook, score the user phrasing against a verbatim gold sentence. If verbatim works and natural phrasing doesn't, it's a phrasing gap — the fix is query rewriting, multi-query, or HyDE (L06), and a golden set rebuilt from *real* user phrasings.

**The re-embedding mismatch.** After a partial embedding-model migration, some vectors were produced by the old model and some by the new one, sharing an index. Similarity across the two populations is meaningless, so retrieval degrades in a way that correlates with *which* documents were re-embedded — an incomprehensible, document-dependent failure. **How you corner it:** you check the per-vector model/config metadata (which is exactly why tools.md insists you record it at write time). The tell is that recall is fine for recently-ingested docs and broken for old ones, or vice versa. The fix is a full, atomic re-embed — never a mixed index.

---

## False trails

- **"The model is hallucinating, so it's a model problem."** Usually it's a retrieval miss — the model had no evidence and filled the void. Reaching for a better model, lower temperature, or sterner prompt wastes days on a retrieval bug. Run the retrieval/generation split before believing the model is at fault.
- **"Recall dropped, so our retrieval algorithm regressed."** More often the index is stale or a half-failed ingest left documents un-indexed. Check corpus health before touching `ef_search`/`nprobe`/chunking.
- **"Faithfulness is high, so the answer is correct."** Faithfulness only means the answer matches the *retrieved context*. If the context is stale, wrong, or conflicting, a perfectly faithful answer is perfectly wrong. High faithfulness with failing correctness points at source quality, not the model.
- **"The top MTEB model will fix our recall."** Leaderboard rank is an average across domains; it frequently loses to a domain-fit model on *your* corpus, and switching costs a full re-embed. Benchmark on your own golden set before migrating.
- **"Adding a reranker will improve quality."** A reranker can *demote* the gold chunk below the top-K cutoff on out-of-distribution queries. If quality dropped after you added one, the reranker is a prime suspect, not an assumed improvement.
- **"It works in my notebook."** The notebook query has no metadata filter and runs against a small local index. Production has both — the filtered-ANN trap and scale-dependent ANN recall live precisely in the gap between the two environments.

---

## When to stop debugging

Root-causing a silent RAG degradation can take hours, and hours of degraded or hallucinated answers is real harm — to users trusting the output and to the product's credibility. A staff engineer knows when to stop diagnosing and start stabilizing.

**Mitigate-first / rollback-first triggers.** If the failure is *widespread* (a whole query class or a large traffic share affected) rather than a single query, or if the answers are *confidently wrong on a high-stakes domain* (anything users act on — medical, legal, financial, safety), stabilize immediately. The cheapest stabilizers, in order: **roll back** the last change (new embedding model, chunking config, index rebuild, prompt edit) if the regression correlates with a deploy — this is almost always right when a green system just went red. If rollback isn't clean, **raise the abstention threshold** so the system refuses ("the provided documents do not contain this information") rather than hallucinates — a correct refusal is vastly less harmful than a confident fabrication in any domain where the answer is trusted. As a last resort, **route the affected query class** to a safe fallback (a human, a canned response, or plain search) until the root cause is fixed.

**Preserve evidence while you stabilize.** Rolling back must not erase the crime scene. Before or as you roll back: snapshot the failing queries and their full traces (raw query, top-N with scores, assembled prompt, answer) into the golden set; record the exact config that was live during the failure (embedding model, chunk params, index knobs, prompt version); and keep the bad index/version rather than overwriting it, so you can reproduce off-line. The discipline is that **stabilization changes what production serves, not what you can still investigate** — you mitigate on the hot path and root-cause on a preserved copy. Then the fix ships behind the eval gate that the new golden case now guards, so the same failure can never silently return.

---

## See also
- [Tools](./tools.md) — the instruments this playbook drives
- [Concepts ladder](./concepts.md) — the stages and contracts being debugged
- [L08: evaluation, retrieval and answer quality](./lessons/L08-evaluation-retrieval-and-answer-quality.md) — the metrics that make failures measurable
- [L09: hallucination control and failure modes](./lessons/L09-hallucination-control-and-failure-modes.md) — the failure taxonomy in depth
- [../llm-app-evaluation/_index.md](../llm-app-evaluation/_index.md) — eval discipline for LLM apps
- [../incident-response/_index.md](../incident-response/_index.md) — the mitigate-first / preserve-evidence stance, generalized
