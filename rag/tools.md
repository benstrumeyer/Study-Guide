---
title: "RAG — Retrieval-Augmented Generation: Tools"
tags: [rag, ml, study-guide, tools]
---

# RAG: Tools

> The staff engineer's instrument panel for a retrieve-then-generate system — the handful of instruments that turn "the answer was wrong" into "the reranker dropped the gold chunk from position 3 to position 40."

A RAG pipeline is a chain of stages with strict data contracts (see [concepts.md](./concepts.md)): chunk → embed → index → retrieve → rerank → assemble → generate. The defining property of the domain is that **quality failures are silent** — nothing crashes, a fluent answer still comes out, and the only signal that retrieval collapsed is a number in an eval report or a customer complaint. Your tools therefore aren't debuggers in the stack-trace sense. They are **measurement instruments** and **stage probes**: things that let you see what each contract actually passed downstream, and score whether it was any good. This page is the panel. Learn what each dial reads before the incident, not during it.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Retrieval eval harness** (recall@k, MRR, NDCG, hit-rate over a golden set) | "Did the right chunk even come back?" | First move on any quality regression — before you touch prompts |
| **Generation eval / LLM-as-judge** (RAGAS, DeepEval; faithfulness, answer-relevance, context precision/recall) | "Given what was retrieved, did the model answer well and stay grounded?" | When retrieval looks fine but answers are wrong or hallucinated |
| **Trace / observability layer** (TruLens-style feedback + spans, or OpenTelemetry over the pipeline) | "What did each stage actually pass to the next, on this one request?" | Reproducing a single bad answer end to end |
| **The retrieval-debugger notebook** (embed the query by hand, dump top-N with scores) | "What are the raw candidates and their similarity scores, before reranking hides them?" | Any "why didn't it find X" investigation |
| **Vector-store query/explain surface** (metadata filters, index stats, distance dumps) | "Is the index healthy, and is my filter silently excluding the answer?" | Filtered-ANN misses, stale-vector suspicions, latency spikes |
| **Embedding benchmark rig** (recall@k on YOUR corpus across candidate models) | "Which embedding model actually wins for my domain?" | Model selection and any re-embedding migration decision |
| **Reranker inspector** (cross-encoder scores on the (query, chunk) pairs) | "Did the reranker help or did it bury the gold chunk?" | When adding/tuning a reranker, or when top-K quality dropped after one was added |
| **Chunk visualizer** (render boundaries, overlaps, metadata over source docs) | "Where do my chunk boundaries actually fall, and did they cut the answer in half?" | Recall problems you suspect are boundary problems |
| **Golden eval set** (the curated query→gold-chunk / query→answer corpus) | "What is 'correct' for this system, and did this change regress it?" | The substrate every other measurement tool reads from |

---

## Core tools, deeply

### The retrieval eval harness

**What it is.** A batch runner that takes your golden set — queries paired with the chunk(s) that *should* be retrieved — pushes each query through the live retriever, and computes recall@k, precision@k, MRR, NDCG, and hit-rate (the metric definitions live in [L08](./lessons/L08-evaluation-retrieval-and-answer-quality.md)). It answers the single most important diagnostic question in the domain, and it answers it about the *retrieval layer in isolation*, before the generator gets a chance to mask or invent.

**How a staff engineer actually uses it.** Not as a leaderboard number. The tutorial usage is "run it, get recall@10 = 0.82, feel good." The staff usage is to **slice**. You bucket the golden set by query type — exact-term, conceptual, multi-hop, out-of-corpus — and read recall *per bucket*, because an aggregate of 0.82 routinely hides an exact-term bucket sitting at 0.4 that a hybrid-search fix would rescue. You also run it as a **gate in CI**: every change to chunking, embedding model, or index config re-runs the harness and must not regress the buckets, so a "harmless" chunk-size tweak can't quietly cost you five points of recall in production. The harness is what makes the pipeline a system you can change safely rather than a black box you're afraid to touch.

**Power move.** Keep the retrieved chunk IDs from every eval run, not just the scores. When recall drops, diff the retrieved-ID sets between the good run and the bad run — you instantly see *which* chunks fell out and can trace them to the exact stage that changed, instead of re-deriving the failure from scratch.

**Blind spot.** It cannot tell you whether the *answer* was good. A query can have recall@k = 1.0 (gold chunk present) and still produce a hallucinated answer because the model ignored the chunk. Retrieval eval measures the retriever's contract, full stop. Cross the boundary into the generator and this tool goes dark.

### Generation eval / LLM-as-judge (RAGAS, DeepEval)

**What it is.** The layer that scores the *answer* given the retrieved context: faithfulness/groundedness (is every claim supported by a retrieved chunk?), answer-relevance (did it address the question?), context precision (was the retrieved context low-noise?), and context recall (did the context cover what was needed?). RAGAS supplies the metric science for batch scoring; DeepEval wraps 50+ metrics with pytest/CI integration for regression gating. Both lean on **LLM-as-judge** — a judge model scores each dimension — which makes eval tractable without hand-written gold answers.

**How a staff engineer actually uses it.** The point of these four metrics is that they **decompose a wrong answer into a stage**. Faithfulness low + context-recall high means the chunk was there and the model ignored it — a grounding failure, fix the prompt. Faithfulness high + correctness low means the model faithfully repeated a wrong or stale chunk — a data failure, fix ingestion. Context-precision low means you're stuffing noise and inviting lost-in-the-middle — fix retrieval/reranking. A staff engineer doesn't read these as a scoreboard; they read them as a **decision tree that names which team owns the bug**.

**Power move.** Validate the judge before you trust it. Hand-label 30–50 examples once, then measure the judge's agreement with your labels. An unvalidated LLM judge has its own bias and failure distribution, and a pipeline gated on a miscalibrated judge will happily ship regressions the judge can't see.

**Blind spot.** The judge inherits the blind spots of an LLM. It is weak on numeric and domain-specific correctness (it will call a confidently-wrong dosage or dollar figure "faithful" if it superficially matches the chunk), and it costs money and latency per eval. It measures *plausibility of grounding*, not *ground truth*.

### The trace / observability layer (TruLens-style, OpenTelemetry)

**What it is.** Per-request instrumentation that records each stage as a span: the raw query, the transformed query, the top-N candidates with scores, the reranked top-K, the assembled prompt, and the final answer — with feedback functions (faithfulness, relevance) attached inline. TruLens pairs feedback functions with tracing for exactly this; a plain OpenTelemetry setup over your own pipeline gets you the spans.

**How a staff engineer actually uses it.** This is the tool for the *single* bad answer a customer reported — the one that doesn't reproduce in aggregate. You pull the trace and walk the contracts in order: was the query embedded on the right (query vs. document) path? Did the gold chunk appear in top-N and then get dropped by the reranker, or was it never retrieved? Did prompt assembly truncate it out under the token budget? The trace turns "the answer was wrong" into "stage 5 dropped it," which is the entire game.

**Power move.** Log the **assembled prompt verbatim**, including final chunk order. Lost-in-the-middle (L07) means the difference between a right and wrong answer is often *where* the gold chunk landed in the context block — a fact invisible unless you captured the actual assembled string, not just the chunk IDs.

**Blind spot.** Tracing shows you *what happened on one request*, never *what typically happens*. One trace is an anecdote. Reasoning about the distribution — is this the dominant failure or a one-off? — requires the eval harness, not the trace.

### The retrieval-debugger notebook

**What it is.** A throwaway scratch cell that does the rawest possible thing: embed a query by hand, run the nearest-neighbor search directly against the store, and print the top-N chunks *with their similarity scores and metadata* — before any reranker, fusion, or prompt assembly reorders or hides them.

**How a staff engineer actually uses it.** It's the "why didn't it find X" workhorse. You paste the failing query, look at the scores, and one of three things is instantly visible: the gold chunk is present with a high score (so the bug is downstream — reranker or prompt), present with a low score (an embedding/chunking problem — the meaning didn't survive), or absent entirely (a chunking or ingestion miss — it's not even in the index the way you think). Three lines of output collapse a huge search space.

**Power move.** Also embed a *paraphrase* of the query and a *known-good sentence lifted verbatim from the gold document*, and compare their scores. If the verbatim sentence retrieves the chunk but the user's phrasing doesn't, you've localized a query/document phrasing gap — the precise problem HyDE and query rewriting (L06) exist to solve.

**Blind spot.** It works one query at a time and reflects your intuition about what "should" match. It is not a measurement; a chunk that looks obviously relevant to you may be noise to the metric. Use it to form hypotheses, then confirm on the harness.

### The vector-store query/explain surface

**What it is.** The store's own operational instruments — metadata-filter execution, index statistics (vector count, index type, `M`/`ef_search` or `nprobe` settings), and raw distance dumps. Every store in the L05 landscape (pgvector, Qdrant, Weaviate, Milvus, Pinecone) exposes some form of this.

**How a staff engineer actually uses it.** Two questions dominate. First, the **filtered-ANN trap**: a metadata filter ("only 2025 contracts") applied *after* approximate search can silently exclude the true match if it wasn't in the approximate candidate set — so you check whether your store pre-filters at the index level or post-filters, because that architectural detail decides whether your filters are safe. Second, **index health**: is the vector count what you expect after the last ingest (an incremental-ingestion bug shows up as a stale or missing count), and are the ANN knobs set where you think? A recall drop with no code change is often an index that silently rebuilt with looser settings.

**Power move.** Before trusting any recall number, confirm the **corpus you're querying is the corpus you think** — count vectors and spot-check a few IDs against source. A shocking share of "retrieval got worse" incidents are really "the last ingest half-failed and 20% of documents aren't indexed."

**Blind spot.** The store knows vector geometry and metadata. It has no concept of *relevance* — it will happily return the nearest vectors to a query that were embedded by the wrong model, or chunked so badly the text is meaningless. Distance is not correctness.

### The embedding benchmark rig

**What it is.** A harness that runs *your* golden set through candidate embedding models and reports recall@k / hit-rate per model — the on-your-corpus answer to the question the MTEB leaderboard only answers on average.

**How a staff engineer actually uses it.** As the antidote to leaderboard-driven decisions. The top MTEB model is an average over many domains and rarely the right pick for *yours* (L04). You run two or three candidates against your real queries and produce an accuracy-per-dollar decision, weighing domain fit, dimensionality (and whether MRL truncation buys you cost savings without losing recall), and — the cost everyone forgets — that switching models means **re-embedding the entire corpus**. The rig is what makes that a data-backed decision instead of a vibe.

**Power move.** Include the *incumbent* model in every benchmark as the baseline, and only switch if a challenger beats it by a margin that clears the re-embedding cost and migration risk. A 1-point recall gain rarely justifies re-indexing millions of vectors.

**Blind spot.** It measures retrieval quality, not the downstream answer, and only over the queries in your golden set. If your golden set under-samples a real query type, the "winner" may lose on production traffic you never tested.

### The reranker inspector

**What it is.** A view of the cross-encoder's scores on each (query, candidate) pair, so you can see how reranking reordered the fused top-N into the final top-K (L06).

**How a staff engineer actually uses it.** To answer "did the reranker earn its 100–400ms?" You watch what it did to the gold chunk: promoting a gold chunk from rank 30 to rank 3 is the reranker doing its job; *demoting* a gold chunk that hybrid search had at rank 4 down below the top-K cutoff is the reranker actively hurting you — which happens with domain mismatch or degenerate query types. You tune the N→K ratio against the latency budget with this view open.

**Power move.** Compare final answer quality *with the reranker off* on your eval set. Teams add rerankers reflexively; the inspector plus a no-reranker eval run tells you whether it's a precision win or just latency you're paying for nothing.

**Blind spot.** A cross-encoder score is the model's opinion, not truth — it can confidently misrank on out-of-distribution queries, and the inspector shows you the score, not whether the score was right.

### The chunk visualizer

**What it is.** A rendering of your chunker's output over the source documents — boundaries, overlaps, and attached metadata (source, page, section, timestamps) drawn in place.

**How a staff engineer actually uses it.** The chunk is the unit of retrieval; if the answer spans a bad boundary it can *never* be retrieved (L03). When recall is low and the debugger notebook shows the gold chunk "absent or mangled," you render the source region and look at where the boundary actually fell — mid-sentence, splitting a table from its header, orphaning a pronoun from its referent. This is how you decide between fixed-size, recursive, structure-aware, semantic chunking, or a contextual-retrieval/late-chunking fix.

**Power move.** Render the *metadata* alongside the text, not just the boundaries. A chunk with the right text but a missing or wrong `section`/`source` tag will break metadata-filtered retrieval and citations downstream even though the text looks perfect.

**Blind spot.** It shows structure, not retrievability. Boundaries can look clean and recall can still be poor because the embedding model doesn't capture your domain's semantics — a chunking view can't see an embedding problem.

### The golden eval set

**What it is.** Not a runtime tool — the *substrate* every measurement tool above reads from. A curated corpus of queries paired with gold chunks and/or gold answers, sampled to cover in-corpus, out-of-corpus, multi-hop, and exact-term query types in roughly the proportion your real traffic hits them.

**How a staff engineer actually uses it.** As the definition of "correct" for the whole system. Its composition *is* your quality policy: if it under-samples out-of-corpus queries, your abstention behavior goes untested and over-refusal (or worse, hallucination) ships. A staff engineer treats the golden set as a living asset — every real production failure gets distilled into a new golden case so the same bug can never regress unnoticed, and the set is rebuilt whenever the corpus changes materially.

**Power move.** Mine the golden set from **real logged failures**, not from imagination. Hand-authored queries encode what you *think* users ask; production logs encode what they *actually* ask, including the messy phrasings and out-of-scope questions that break systems.

**Blind spot.** Every number you trust is only as representative as this set. A golden set that doesn't match the production query distribution gives you confident, precise, *wrong* measurements — the most dangerous failure mode of all, because it feels like rigor.

---

## Choosing under pressure

**"An answer was wrong and a customer noticed."** Trace first (the single request), not the harness. Pull the one request's spans and walk the contracts in order to localize the stage, *then* reproduce it as a golden case and confirm on the harness whether it's systemic. One anecdote → one localized stage → is it the distribution?

**"Recall dropped after a deploy."** Store health check first. Before blaming code, confirm the index count and knobs (`ef_search`/`nprobe`/`M`) are what you expect — half-failed ingests and silent index rebuilds cause more "retrieval regressions" than algorithm changes do. Only once the store is confirmed healthy do you diff retrieved-ID sets on the harness.

**"Answers are fluent but hallucinating."** Generation eval first, specifically faithfulness vs. context-recall. That one comparison splits the two utterly different bugs — the model ignoring a present chunk (prompt fix) versus the chunk never being retrieved (retrieval fix). Reaching for prompt tweaks before you've made this split is how teams burn a week fixing the wrong layer.

**"We're choosing/switching an embedding model."** Benchmark rig on your own corpus, incumbent included as baseline. Never the MTEB leaderboard, and never without pricing the re-embedding migration into the decision.

---

## Setup that pays rent

The incident is not the time to add logging. RAG's silent-failure nature makes pre-instrumentation non-negotiable — you cannot retroactively trace a request whose stages you never recorded.

- **Stand up the golden eval set on day one**, before you optimize anything. Without it, every "improvement" is a guess and every regression is invisible. It is the single highest-leverage artifact in the whole system, and it only gets more expensive to build the longer you wait, because you'll be reconstructing "what correct meant" from memory.
- **Instrument every stage as a span from the start**, capturing raw query, transformed query, top-N candidates *with scores*, reranked top-K, the verbatim assembled prompt, and the final answer. Retrofitting this mid-incident means you can't diagnose the failure that's happening right now.
- **Wire the retrieval + generation eval into CI as a gate** so chunking, embedding, and index changes can't silently regress recall or faithfulness. Pick per-bucket thresholds, not a single aggregate that hides a collapsed query type.
- **Persist retrieved chunk IDs and scores for a sampled slice of production traffic.** This is what lets you build golden cases from real failures and diff good-vs-bad runs later — the data you most wish you had is the data you have to start collecting *before* the incident.
- **Validate your LLM judge once, and re-validate when you change judge models.** A gate built on an uncalibrated judge is theater.
- **Record which embedding model and chunking config produced each vector.** When you eventually migrate, this is the difference between a clean re-embed and a corpus of mixed, silently-incompatible vectors.

---

## See also
- [Debugging at Staff Level](./debug.md) — using these instruments to corner the hard bugs
- [Concepts ladder](./concepts.md) — the stages and contracts these tools measure
- [Dictionary](./dictionary.md) — every term used here
- [../llm-app-evaluation/_index.md](../llm-app-evaluation/_index.md) — eval discipline beyond retrieval
- [../llm-app-patterns/_index.md](../llm-app-patterns/_index.md) — where RAG sits among LLM app architectures
- [../ai-safety-and-guardrails/_index.md](../ai-safety-and-guardrails/_index.md) — grounding and abstention as safety controls
