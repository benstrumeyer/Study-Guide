Rag. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/high-level-lesson.md)
5. [Why Rag Exists](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L01-why-rag-exists.md)
6. [The Pipeline End To End](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L02-the-pipeline-end-to-end.md)
7. [Chunking Strategies](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L03-chunking-strategies.md)
8. [Embeddings And Model Choice](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L04-embeddings-and-model-choice.md)
9. [Vector Stores And Indexing](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L05-vector-stores-and-indexing.md)
10. [Hybrid Retrieval And Reranking](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L06-hybrid-retrieval-and-reranking.md)
11. [Prompt Construction Grounding Citations](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L07-prompt-construction-grounding-citations.md)
12. [Evaluation Retrieval And Answer Quality](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L08-evaluation-retrieval-and-answer-quality.md)
13. [Hallucination Control And Failure Modes](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L09-hallucination-control-and-failure-modes.md)
14. [Architecting Production Rag](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/lessons/L10-architecting-production-rag.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/rag/dictionary.md)


Part 1. Index.

RAG, Retrieval Augmented Generation.
From "I stuffed docs into a prompt" to "I architect and evaluate production RAG systems."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: why rag exists
L02: the pipeline end to end
L03: chunking strategies
L04: embeddings and model choice
L05: vector stores and indexing
L06: hybrid retrieval and reranking
L07: prompt construction grounding citations
L08: evaluation retrieval and answer quality
L09: hallucination control and failure modes
L10: architecting production rag


Part 2. Rubric.

RAG, Retrieval Augmented Generation: Self Assessment Rubric (1, 10).

RAG is one of those topics where surface familiarity arrives fast and genuine depth arrives slowly. You can wire up a working demo in an afternoon; building a production system that is fast, honest, and measurable takes months of deliberate experience. Use this rubric as an honest mirror, not a checklist. Read each level, sit with it, and mark the highest rung where every sentence feels like second nature, not just recognizable.


Part 3. Concepts.

RAG, Retrieval Augmented Generation: Concepts Ladder.

RAG is the practice of giving a language model access to an external knowledge source at inference time, rather than relying on what was baked into its weights during training. The core loop is simple: retrieve relevant text from a store, inject it into the prompt, and generate an answer grounded in that text. In practice, every piece of that loop has depth, chunking strategy, embedding model, index structure, retrieval fusion, reranking, prompt assembly, evaluation, and failure mode engineering all compound. This ladder walks the full route from first principles to production architecture decisions.

Rung 1, Beginner Why RAG Exists: Grounding a Model in Your Data.

Cluster: The core problem RAG solves

Language models store knowledge in their parameters, what they saw during training, frozen at a cutoff date. That parametric knowledge can't see private documents, can't reflect events after the cutoff, and can hallucinate when asked about facts it never learned reliably. The retrieve then generate loop patches this: for each query, pull the relevant passage from a live, private, or up to date source and drop it into the prompt as context, giving the model the raw material it was missing. RAG sits in a three way decision space alongside fine tuning (which teaches the model new behavior or style, not a knowledge base) and naive context stuffing (which shoves everything into one giant prompt, cheap for small corpora, expensive and imprecise at scale). RAG is the wrong answer when your corpus fits comfortably in a long context window, when your retrieval signals are too noisy to outperform the model's priors, or when the question requires reasoning across the whole corpus rather than retrieving specific passages.

Handle: Take a question an off the shelf model gets wrong, private, recent, or niche. Answer it correctly by hand pasting the relevant source passage into the prompt. Write a one paragraph explanation naming what the model lacked (parametric gap) and what the pasted context supplied (grounding). That paste is the manual version of what a retriever does automatically.

Rung 2, Beginner The Pipeline End to End: Ingest to Answer.

Cluster: The seven canonical stages, offline indexing and online querying

A RAG system has two paths. The offline / index time path runs once (or on update): ingest documents, chunk them into manageable pieces, embed each chunk into a dense vector, and store those vectors in an index alongside the raw text. The online / query time path runs on every request: embed the user's query, retrieve the top k most similar chunks from the index, optionally rerank them, then assemble the chunks into a prompt and generate an answer. An embedding is a fixed length list of floating point numbers that positions a piece of text in a semantic space, nearby vectors mean similar meaning. Top k retrieval finds the k chunks whose embedding vectors are closest to the query vector, measured by cosine similarity or dot product. The retrieved chunks become the context block in the final prompt, and each stage has a strict data contract: chunking feeds the embedder, the embedder feeds the index, the index feeds the retriever, the retriever feeds the prompt builder, the prompt builder feeds the generator.

Handle: Build a minimal working RAG over a small folder of your own documents using an off the shelf embedding API and an in memory or local vector store (e.g., FAISS or ChromaDB). It must ingest, chunk, embed, retrieve top k, and return an answer with source passages visible. Draw the two path diagram, index time vs. query time, that corresponds to your code.

Rung 3, Novice Chunking Strategies: Splitting Without Destroying Meaning.

Cluster: Why chunk boundaries dominate recall

The chunk is the unit of retrieval, if the answer spans a bad boundary, it will never be retrieved regardless of how good the embedder or index is. Fixed size splitting (e.g., every 512 tokens with a small overlap) is the baseline: simple, fast, but ignorant of sentence or paragraph structure, so it routinely cuts mid thought. Recursive character splitting improves on this by trying to break at natural boundaries (paragraphs, then sentences, then words) in priority order. Structure aware splitting goes further: for Markdown it respects headings and code blocks; for PDFs it respects pages and section headers; for code it respects function boundaries. Overlap (typically repeating the last N tokens of the previous chunk in the next) reduces boundary gaps, though the right overlap size depends on document type, the old 10, 20% rule is a starting point, not a law. Semantic chunking groups sentences by embedding similarity, breaking where meaning shifts rather than at a fixed token count. Two advanced techniques address the lost context problem, where a chunk contains a pronoun or reference that only makes sense with surrounding text: Anthropic's contextual retrieval prepends an LLM generated summary of the document context to each chunk before embedding (reported to reduce top 20 retrieval failures by up to 67% when combined with reranking); Jina's late chunking embeds the entire document first to capture global context, then pools token embeddings into chunk vectors, preserving inter chunk references. Chunk metadata (source file, page number, section title, timestamps) is as important as the text itself, it feeds filtering and citation later.

Handle: Take one realistic document type (e.g., a long Markdown spec, a PDF report, or a codebase README). Re chunk it three ways: naive fixed size, recursive with overlap, and a structure aware split. Run the same query set through each, record retrieval recall, and write up which strategy won for your document type and why. Note how overlap size affected boundary failures.

Rung 4, Novice Embeddings and Model Choice: Turning Text Into Searchable Vectors.

Cluster: Semantic similarity as vector distance; the real model decision

An embedding model maps text to a point in high dimensional space such that semantically similar texts land near each other. The distance metric matters: cosine similarity measures the angle between vectors (insensitive to magnitude, good default for most retrieval), dot product is equivalent to cosine when vectors are normalized, and Euclidean distance is less common in text retrieval. Dimensionality is a key cost lever, more dimensions capture more nuance but cost more to store and compute. The Matryoshka Representation Learning (MRL) trick trains embeddings such that the first N dimensions are already a useful representation, letting you truncate to trade accuracy for cost without retraining. The MTEB (Massive Text Embedding Benchmark) leaderboard ranks models across retrieval, classification, clustering, and other tasks, but the top of leaderboard model is rarely the correct choice, because the leaderboard scores are averages over many task types and many domains. In mid 2026, top performers include Gemini Embedding 001, Qwen3 Embedding 8B (strong multilingual), Voyage 3.1, and Cohere Embed v4 (the first production multimodal embedding, handling interleaved text and images). Check current docs for exact dimensions and pricing, these change frequently. Key decision axes beyond leaderboard rank: domain fit (a model trained on code or legal text often outperforms a general model on those domains), multilingual support, multimodal support if your corpus includes images or tables, and cost of re embedding (switching models requires re embedding the entire corpus, budget for that migration). Embedding models also have a query vs. document asymmetry: many models are trained with separate encoding paths for queries and documents; always use the correct path for each.

Handle: Benchmark at least two embedding models on your own corpus and query set using a retrieval metric (recall@k or hit rate), not a public leaderboard. Produce a short decision memo recommending one, justified by accuracy per dollar, dimensionality, and domain fit. Note exact pricing and dimensions as "check current docs" since they drift.

Rung 5, Intermediate Vector Stores and Indexing: Fast Nearest Neighbor at Scale.

Cluster: ANN tradeoffs, store landscape, metadata filtering

Exact nearest neighbor search (brute force comparison to every vector) is accurate but O(n) per query, fine for thousands of vectors, impractical for millions. Approximate Nearest Neighbor (ANN) algorithms accept a small recall loss for orders of magnitude faster search. Two dominant index families: HNSW (Hierarchical Navigable Small World) builds a multi layer graph where higher layers allow coarse long range jumps and lower layers allow fine grained local search, tunable via M (number of connections per node, controls graph density) and ef search (beam width at query time, controls recall vs. latency); IVF (Inverted File Index) clusters vectors into cells at build time and searches only nearby cells at query time, tunable via nprobe (number of cells to probe). Both expose a recall vs latency curve: tighter knobs mean faster queries with lower recall; looser knobs mean more accurate but slower search. Metadata filtering (e.g., "only search documents from 2025 with tag=contracts") introduces the filtered ANN problem, naively filtering after ANN retrieval misses results if the true match was not in the approximate candidate set; better stores handle pre filtering at the index level. The store landscape as of 2026: pgvector (Postgres extension) is the default when you already run Postgres and your corpus is in the low millions of vectors, operational simplicity wins; Qdrant leads open source speed at mid scale with strong Rust performance and a generous free tier; Weaviate offers native hybrid search with built in BM25 and vectorization modules; Milvus is the choice above 100M vectors but adds operational complexity; Pinecone is managed cloud with the simplest ops story but least control. Above 50, 100M vectors, purpose built stores consistently outperform Postgres extensions on latency and throughput.

Handle: Move your pipeline onto a real vector store with an ANN index plus metadata filtering. Tune the index knobs (ef search/nprobe/M) to hit a target recall, measure the recall vs latency curve across a sweep, and write a paragraph justifying your store choice against the pgvector vs dedicated decision for your expected scale.

Rung 6, Intermediate Hybrid Retrieval and Reranking: Two Stage Precision.

Cluster: Dense + sparse fusion; cross encoder reranking; query transformations

Dense semantic retrieval excels at conceptual similarity but can miss exact product names, codes, rare acronyms, and precise numeric strings, the places where BM25 sparse retrieval shines. BM25 scores documents by term frequency weighted by inverse document frequency, reliably surfacing exact keyword matches regardless of embedding space geometry. Hybrid search runs both retrievers in parallel and fuses the ranked lists with Reciprocal Rank Fusion (RRF), which converts each document's rank in each list to a score of (where k ≈ 60 is a smoothing constant) and sums across lists, rewarding documents that rank highly in either system without requiring score normalization. This two retriever approach consistently outperforms either retriever alone on NDCG across most corpora. The recall then precision pattern then applies reranking: retrieve a large candidate set (top N, often 50, 100) via fused hybrid search, then apply a cross encoder reranker that jointly encodes the (query, document) pair, far more expressive than bi encoder dot product similarity, but too slow to run over the full index. Cross encoders shrink the candidate set to the final top K (often 5, 10) for the generation context. Reranking typically improves precision but adds 100, 400ms latency depending on the model and hardware; the N becomes K ratio and model size are the latency knobs. Query transformations can further improve recall: query rewriting (paraphrase for clarity), query expansion (add synonyms), multi query (generate N variants and merge retrieved results), and HyDE (generate a hypothetical answer and embed that instead of the raw query, useful when query and relevant document phrasing differ greatly).

Handle: Upgrade your pipeline to hybrid retrieval (dense + BM25 fused with RRF) and add a cross encoder reranker that takes top N to a reordered top K. Measure retrieval quality before and after on your eval set. Tune N and K against a latency budget. Report the precision gain and its latency cost.

Rung 7, Advanced Prompt Construction, Grounding, and Citations.

Cluster: Context assembly, lost in the middle, forced grounding, attribution

Retrieval produces chunks; prompt engineering decides how they become usable context. Context window budgeting is the first constraint: retrieved chunks compete for tokens with the system prompt, conversation history, and headroom for the answer. You must set a maximum chunk count and maximum tokens per chunk, truncating or summarizing if the budget is exceeded. Lost in the middle is a documented failure mode where models underweight information that appears in the middle of a long context, placing the most relevant chunks at the beginning or end of the context block, and the least relevant in the middle, measurably improves faithfulness. RAG vs. long context stuffing: dumping the entire document corpus into a million token context window is technically possible with some models but expensive and imprecise, selective retrieval finds the relevant needle first, then the model reads a short context. Forcing grounded answers requires explicit prompt instructions: tell the model to answer only from the provided context, to quote or cite its sources by chunk ID or document name, and to respond "I don't know" or "the provided documents do not contain this information" when the answer is absent. Citation and attribution means mapping each claim in the generated answer back to the specific chunk that supports it, either by instructing the model to include chunk references inline, or by post processing the answer with a claim to chunk grounding check. Handling conflicting sources (two chunks with incompatible facts) requires explicit prompting: instruct the model to surface the conflict rather than silently arbitrate. Some providers (e.g., Bing Grounding in Azure AI, Vertex Search grounding) offer native grounding affordances; for most setups this is prompt and post processing engineering.

Handle: Build a context assembly layer that orders chunks deliberately (most relevant first and last), fits a strict token budget, forces the model to cite source chunks inline, and abstains when evidence is absent. Demonstrate it producing a grounded, cited answer on an in corpus question AND correctly refusing on an out of corpus question.

Rung 8, Advanced Evaluation: Measuring Retrieval and Answer Quality.

Cluster: Retrieval metrics, generation metrics, LLM as judge, golden eval sets, regression gating

RAG evaluation splits across two layers that can and should fail independently. Retrieval evaluation asks: did the right chunks come back? Metrics include recall@k (fraction of queries where the gold chunk appears in the top k results), precision@k (fraction of retrieved chunks that are relevant), MRR (mean reciprocal rank, rewards putting the best chunk higher), NDCG (normalized discounted cumulative gain, rewards ranking relevant chunks above irrelevant ones), and hit rate (a binary recall@k). Generation evaluation asks: given the retrieved context, did the model answer well? The key metrics are faithfulness / groundedness (every claim in the answer is supported by a retrieved chunk, the primary hallucination guard), answer relevance (the answer addresses the question), context precision (retrieved chunks are relevant, minimal noise), and context recall (the retrieved chunks cover everything needed to answer). These are distinct failures: a model can be faithful to its context while the context itself is wrong (retrieval miss), or the context can be right while the model ignores or contradicts it (grounding failure). Reference free LLM as judge evaluation (using a judge LLM to score faithfulness and relevance) makes eval tractable without ground truth answers, but introduces judge bias and cost. Frameworks in 2026: RAGAS provides the metric science (faithfulness, answer relevance, context precision/recall) with lightweight Python setup, best for batch eval; DeepEval covers 50+ metrics with native pytest/CI integration, best for regression gating; TruLens pairs feedback functions with OpenTelemetry tracing for production monitoring. The right golden eval set samples diverse query types (in corpus, out of corpus, multi hop, exact term), captures the real failure distribution, and is rebuilt whenever the corpus changes significantly. Metric thresholds gate deploys; when a metric regresses, the eval o truncated

Handle: Build a golden eval set and stand up automated evaluation scoring both retrieval (recall@k) and generation (faithfulness, answer relevance, context precision/recall) via an LLM judge. Use it to localize one concrete failure to a specific pipeline stage, then show the metric move after fixing that stage.

Rung 9, Expert Hallucination Control and Failure Modes.

Cluster: Failure taxonomy, faithfulness vs. relevance, guardrails, corrective patterns, stale/poisoned data

RAG failures cluster into four types that require different mitigations. A retrieval miss means the correct passage was never returned, the model never had the evidence, so the answer was fabricated from parametric memory or refused; the fix is retrieval side (better chunking, hybrid search, query expansion). A grounding failure means a relevant chunk was retrieved but the model ignored, misread, or contradicted it, faithfulness drops while context recall is high; the fix is prompt side (stricter grounding instructions, citation enforcement, temperature reduction). Conflicting or stale sources means retrieved chunks disagree or are outdated, faithfulness metrics pass (the model is faithful to the context) but correctness fails; the fix is data side (freshness policies, source deduplication, conflict surfacing). Over refusal means the model abstains even when context is sufficient, a calibration issue in the grounding prompt. Faithfulness and answer relevance are distinct metrics and distinct failure modes: high faithfulness with low relevance means the model quoted the context accurately but didn't answer the question; low faithfulness with high relevance means the model gave a plausible sounding answer that the context doesn't support. Guardrail patterns include: abstention thresholds (if retrieval confidence or faithfulness score is below a threshold, refuse rather than hallucinate); claim level grounding checks (decompose the answer into atomic claims, verify each against the retrieved chunks, redact or flag unsupported claims); cite and verify (require citations, then programmatically check each cited chunk actually contains the cited claim). Corrective RAG (CRAG) adds a lightweight relevance grader after retrieval: if the top chunks score below a threshold, the system rewrites the query and retrieves again before generating. Retrieve grade regenerate is the more general pattern: grade becomes if insufficient, retrieve a truncated

Handle: Catalogue the real failure modes of your system from the eval harness, classify each failure as retrieval miss, grounding failure, source quality failure, or over refusal. Ship a targeted mitigation for the dominant class (e.g., a faithfulness gate that triggers re retrieval when faithfulness falls below threshold). Show the before/after faithfulness and abstention numbers.

Rung 10, Master Architecting Production RAG: Latency, Cost, and Advanced Patterns.

Cluster: End to end system design, latency budgets, cost modeling, freshness, when to escalate beyond naive RAG

A production RAG system has a latency budget that spans every stage: query embedding (typically fast, single model call), ANN retrieval (sub millisecond for well tuned in memory indexes, tens of milliseconds for remote stores at scale), reranking (100, 400ms depending on cross encoder size), prompt assembly (negligible), and generation (the dominant cost and latency, proportional to output tokens and model size). Identify where time is actually spent before optimizing, caching is the highest leverage early cut (cache embeddings for repeated queries, cache retrieved chunks for hot documents, cache full responses for identical queries). Cost modeling must account for: embedding API calls per ingested chunk (one time, but you pay again on re indexing), storage (vectors at typical dimensionalities are manageable; check current pricing for managed stores), reranker inference (can be batched; open weight cross encoders run locally at near zero marginal cost), and generation tokens (the largest cost at scale, every retrieved chunk you stuff into the prompt costs output side as well as input side). Freshness and incremental ingestion: most corpora are append heavy; design the ingest pipeline to handle document updates by deleting and reinserting the chunk set for a changed document (not full re index). When naive RAG is insufficient, escalate deliberately: GraphRAG structures knowledge as a knowledge graph over entities and relationships, enabling multi hop reasoning queries that flat chunk retrieval fails on ("what does X and Y have in common through Z?"), reported improvements on multi hop accuracy are significant but operational complexity is high; adopt only when relationship traversal is a first class query pattern. Agentic / multi hop retrieval shifts retrieval from a single fixed step to a tool an LLM agent calls iteratively, it retrieves, grades, decides whether to retrieve again with a refined query, and loops until satisfied; this is the dominant pa truncated

Handle: Produce an architecture decision record for a realistic production RAG: a labeled diagram of every stage, an end to end latency budget with per stage numbers, a cost per query model (check current docs for exact pricing), the freshness and incremental ingestion strategy, and a justified recommendation on whether and where to add GraphRAG, agentic retrieval, or long context routing, with each major choice defended against the alternative.

Factual grounding note: embedding model rankings (MTEB), vector store performance figures, framework APIs, and pricing all change frequently. Figures cited here reflect mid 2026 reporting. Always verify current numbers against primary docs before making architectural or cost decisions.


Part 4. High Level Lesson.

RAG, Retrieval Augmented Generation: The Full Ladder in One Lesson.

RAG (Retrieval Augmented Generation) is the practice of giving a language model access to an external knowledge source at inference time instead of relying only on what got baked into its weights during training. The core loop is simple to say and deep to master: retrieve relevant text from a store, inject it into the prompt, generate an answer grounded in that text. Every piece of that loop, chunking, embeddings, indexing, retrieval fusion, reranking, prompt assembly, evaluation, hallucination control, production architecture, has real depth, and the depth compounds: weak chunking caps what retrieval can find; weak retrieval caps what the model can ground on; weak grounding caps what evaluation can trust.

By the end of this lesson you will be able to: explain why RAG exists and when it's the wrong tool; build a working end to end pipeline; choose and defend a chunking strategy, an embedding model, and a vector store for a given corpus; build hybrid retrieval with reranking; construct prompts that stay grounded and cite sources; measure retrieval and generation quality independently; diagnose and fix the four classes of RAG failure; and architect a production system with a real latency and cost budget, including when to escalate beyond naive RAG.

The ten levels build on each other like a spine: L1, L2 give you the concept and the skeleton pipeline; L3, L5 build the index (chunk becomes embed becomes store); L6, L7 build the retrieval to answer path (hybrid search, reranking, prompt assembly); L8, L9 build the feedback loop (measure, then fix); L10 assembles everything into a defensible production architecture.

How to use this lesson: Read it top to bottom once for the full arc, then treat each level as a reference to revisit. Ask me to go deeper on any concept, quiz you, or role play a design review of your own RAG system, I have the full depth behind every term here, not just the summary.

The 10 Level Map.

Level 1, Beginner: Why RAG Exists.

Capability: Articulate the core problem in plain English, distinguish RAG from fine tuning and prompt stuffing as different tools, and name situations where RAG is the wrong answer.

Concepts in this level's cluster: parametric knowledge, non parametric knowledge, hallucination, knowledge cutoff, retrieve then generate loop, RAG vs. fine tuning vs. long context stuffing.

Teaching.

Think of a language model as a brilliant analyst who read everything up to a fixed date, then had their internet access permanently revoked. Everything they know is baked into their parametric knowledge, the weights learned during training. That knowledge is frozen at the knowledge cutoff. It cannot see documents that are private, cannot see anything that happened after the cutoff, and is uneven even within its training window, niche or specialized topics may be represented thinly.

When you ask this analyst something outside their memory, they don't have an internal "I don't know" signal, they have a signal for "produce the most likely next token," and they follow it even when the most likely token is wrong. That's a hallucination: fluent, confident, and false. It isn't random noise; it's the model doing exactly what it was trained to do, in a situation where it lacks the material to do it correctly. Three distinct failure modes drive this: staleness (facts changed after the cutoff), privacy/access (your internal documents were never in the training corpus), and niche depth (thin training coverage of a specialized area).

RAG's fix is almost embarrassingly simple: before asking the question, slip the relevant page under the door. The model now reads from evidence instead of memory. This is the retrieve then generate loop: (1) take the query, (2) retrieve relevant passages from an external corpus, (3) assemble them into the context window alongside the query, (4) let the model generate conditioned on that evidence. The model itself does no searching in this loop, retrieval and generation are separate systems, each doing what it's good at. This bridges non parametric knowledge (information living outside the model, in documents, databases, APIs, updatable without retraining) with the model's fixed parametric knowledge.

RAG sits in a three way decision space, and mixing these up is the most common beginner mistake:
RAG, supplies facts at inference time. Use it when the right answer would change if the underlying data changed.
Fine tuning, changes the model's behavior, style, format, or reasoning pattern. It does not teach updatable facts; a fine tuned model is still frozen at its new training snapshot. If someone's problem is "the model gives wrong or out of style answers," ask: would the correct answer change if the data changed? If yes, that's a RAG problem, not a fine tuning problem.
Prompt/context stuffing, dumping the whole corpus into a single long prompt. Cheap and simple for small corpora; expensive and imprecise at scale, and undermined by the fact that models don't attend uniformly to everything in a long context (more on this in Level 7's "lost in the middle").

RAG is the wrong answer when: the corpus comfortably fits in one prompt and you don't need retrieval precision; the task is purely stylistic (write in this tone) rather than factual; your retrieval signals are so noisy they'd underperform the model's own priors; or the question requires reasoning holistically across an entire corpus rather than pulling a few specific passages (a signal that you may eventually need something like GraphRAG, covered in Level 10, rather than flat RAG).

A critical point: RAG does not eliminate hallucination in general. A model can still ignore, misread, or contradict good context. That's why retrieval quality and generation quality must always be measured as two separate problems, a theme that recurs at every level of this ladder, most explicitly in Levels 8 and 9.

Prove it: Take a question an off the shelf model gets wrong, private, recent, or niche. Answer it correctly by hand pasting the relevant source passage into the prompt. Write one paragraph naming what the model lacked (the parametric gap) and what the pasted context supplied (the grounding), this manual paste is exactly what an automated retriever does at scale.

Level 2, Beginner: The Pipeline End to End.

Capability: Walk through all seven canonical stages, distinguish the offline index time path from the online query time path, and describe the data contract at each handoff.

Concepts in this level's cluster: ingest, chunk, embed, index/vector store, top k retrieval, (rerank), generate; the two path architecture; embeddings as a concept.

Teaching.

A RAG system is two paths that meet at the language model. The offline/index time path runs once (or whenever your corpus changes): documents becomes chunk becomes embed becomes store as vectors. The online/query time path runs on every request: query becomes embed becomes search index becomes retrieve top k chunks becomes (optionally rerank) becomes assemble prompt becomes generate. Every stage has a strict data contract with the next: chunking feeds the embedder a piece of text; the embedder feeds the index a vector; the index feeds the retriever a nearest neighbor search surface; the retriever feeds the prompt builder ranked chunks; the prompt builder feeds the generator a complete prompt.

Walking the seven stages concretely:
Ingest, load raw source material (text files, PDFs, web pages, database rows) into Document objects carrying both page content and metadata (source filename, page number, date). Nothing clever happens here except deciding what metadata to capture, metadata is your only path to citations later.
Chunk, split each document into passages small enough to embed coherently. A whole 40 page PDF embedded as one vector would smear meaning across too many topics to be useful. (Level 3 goes deep on strategy; for now, any reasonable fixed size like 300, 500 tokens lets you see the whole pipeline work.)
Embed, an embedding model (a transformer encoder) maps each chunk of text to a fixed length vector, e.g., 1536 floats. Semantically similar chunks land near each other in that space. You call the embedding API once per chunk at index time, and once per query at query time, the query and the chunks must be embedded with the same model, because different models produce vectors in incompatible spaces.
Index (store), persist vectors alongside their source text and metadata in a vector store. For small corpora (a few thousand chunks), an in memory exact search store is fine. At scale, approximate nearest neighbor (ANN) indexes like HNSW take over (Level 5).
Retrieve, embed the query, ask the vector store for the top k most similar chunks (k is typically 3, 6 for a small corpus; higher when a reranker sits downstream). Distances (or similarities) come back with the results, lower cosine distance means more similar.
(Optional) Rerank, a first pass retriever uses fast approximate distance; a reranker uses a slower, more precise model to re score and reorder the top k candidates (Level 6).
Generate, assemble a prompt: a system instruction to answer only from context, the retrieved chunks clearly delimited and labeled with source, and the user's question. The model reads the evidence and writes an answer; you display it alongside source metadata for a traceable citation.

The whole loop, in diagram form:

Common early mistakes: embedding the query with a different model than the chunks (the vectors live in incompatible spaces, comparing them is meaningless); re indexing on every run instead of checking whether the collection already exists (produces duplicate chunks); confusing character counts with token counts (English prose averages roughly 4 characters per token, but this varies); ignoring the actual distance/similarity values and treating every top k result as equally trustworthy; testing with a question the model could answer from its own training data, which gives false confidence that retrieval "worked"; and forgetting that an index goes stale the moment you add new documents without re indexing.

Prove it: Build a minimal working RAG over a small folder of your own documents using an off the shelf embedding API and an in memory or local vector store. It must ingest, chunk, embed, retrieve top k, and return an answer with source passages visible. Draw the two path diagram that matches your code.

Level 3, Novice: Chunking Strategies.

Capability: Explain and compare fixed size, recursive, structure aware, sentence, and semantic chunking; understand overlap and the lost context problem; know contextual retrieval and late chunking; treat chunk metadata as first class.

Concepts in this level's cluster: fixed size splitting, recursive character splitting, structure aware splitting, sentence/paragraph splitting, semantic chunking, overlap, the lost context problem, contextual retrieval, late chunking, chunk metadata, small to big retrieval.

Teaching.

The chunk is the atomic unit of retrieval. If the answer to a question spans a bad boundary, no amount of embedding model or index sophistication will ever recover it, the information that would have made the chunk findable simply isn't in the vector. This is why chunking decisions dominate recall before you even touch the retrieval algorithm, and why a 2026 benchmark found the same corpus swinging retrieval recall by a wide margin purely by changing the splitting strategy: recursive 512 token splitting hit 69% accuracy on a set of academic papers, while the fancier semantic chunking on the identical corpus only hit 54%, because the document's own structure already matched what recursive splitting preserves. There is no universally best strategy; the right strategy is a property of your document type, discovered by measurement, not assumed by sophistication.

The lost context problem is the specific failure this all revolves around: a chunk containing a pronoun ("this limitation"), a cross reference ("see the table above"), or a term defined elsewhere carries a weaker, ambiguous embedding signal when read in isolation. This is worst in legal/contract documents (defined terms in a preamble, used throughout), technical docs (terms defined in an overview), academic papers (hypotheses in the abstract, elaborated later), and long narratives.

Overlap, repeating the tail of chunk N at the head of chunk N+1, exists purely to keep a sentence that straddles a boundary from being silently stranded. The old "10, 20% overlap is always good" heuristic is a starting point, not a law: a 2026 analysis found overlap provided no measurable benefit on certain benchmarks, and it always costs index size. Calibrate to your document's actual paragraph rhythm, not a fixed ratio, and never let a fixed overlap token count survive into an experiment with much smaller chunk sizes, where it can silently duplicate the whole chunk.

The five strategies, in order of sophistication:
Fixed size (character/token count, optional overlap), trivially fast, zero configuration, but ignorant of word/sentence/paragraph boundaries. Use only as a baseline or for pre tokenized structured data like logs.
Recursive character splitting, tries paragraph breaks first, falls back to sentence breaks, then spaces, then characters, only recursing when a chunk still exceeds the size limit. This is the pragmatic default for general prose, LangChain's RecursiveCharacterTextSplitter with the separator chain, and a variant with format specific separators for Python, Markdown, HTML, etc.
Structure aware splitting, exploits the document's own hierarchy: markdown headings, HTML tags, PDF pages/paragraph blocks. Critically, you should prepend the heading path to each chunk's text before embedding (e.g., " Installation Step 3: Configure the Database"), this alone can dramatically sharpen an otherwise ambiguous chunk's embedding signal. Best for structured technical docs, wikis, markdown knowledge bases.
Sentence/paragraph splitting, split on genuine sentence boundaries (via spaCy, NLTK, or a sentence transformer's splitter), then group N sentences per chunk. A 2026 analysis found sentence based chunking matched semantic chunking in quality up to roughly 5,000 token documents at a fraction of the compute, a strong middle option.
Semantic chunking, embed every sentence, group consecutive sentences while their embedding similarity stays above a threshold, split when it drops. This aligns chunks with actual topic shifts, but it's roughly 14x slower than token based approaches, can produce very short (sub 100 token) chunks that embed poorly from insufficient context, and should be earned with metrics rather than defaulted to because it "sounds smarter."

Two modern fixes for the lost context problem, operating at different layers:

Contextual Retrieval (Anthropic, 2024), before embedding a chunk, use an LLM to generate a short (50, 100 token) blurb situating it within its source document, and prepend that blurb to the chunk before both embedding and BM25 indexing. Published results: 35% reduction in top 20 retrieval failures with contextual embeddings alone, 49% combined with contextual BM25, and 67% when a reranker is also added. The cost is one LLM call per chunk at ingest time (a one time offline cost); prompt caching can reduce this substantially by caching the document preamble across all its chunks.

Late Chunking (Jina AI, 2024), embed the entire document first with a long context embedding model, then pool token level embeddings to produce chunk level vectors. Because the attention mechanism saw the whole document before pooling, each chunk's embedding carries global context, cross chunk references and pronoun antecedents are preserved. Requires a long context embedding model; the advantage grows with document length.

Chunk metadata, source, heading path, page number, chunk index, document id, should be stored alongside every vector regardless of strategy. It serves three purposes: attribution (show users where an answer came from, Level 7), filtered retrieval (narrow the search before running ANN, Level 5), and context reconstruction (fetch neighboring chunks or the parent section when a retrieved chunk alone lacks enough context, this is small to big retrieval: retrieve at fine granularity for precision, then expand to the parent section at generation time).

Prove it: Take one realistic document type. Re chunk it three ways, naive fixed size, recursive with overlap, structure aware. Run the same query set through each, record retrieval recall, and write up which strategy won and why, noting how overlap size affected boundary failures.

Level 4, Novice: Embeddings and Model Choice.

Capability: Explain embeddings as geometric proximity encoding semantic similarity; distinguish distance metrics; understand dimensionality and Matryoshka truncation; evaluate models on your own data instead of a leaderboard.

Concepts in this level's cluster: cosine similarity, dot product, Euclidean distance, dimensionality, Matryoshka Representation Learning (MRL), MTEB leaderboard and its limits, query/document asymmetry, instruction prefixes, model landscape (proprietary vs. open weight), re embedding cost.

Teaching.

An embedding model draws a map: it converts any chunk of text into a point in high dimensional space such that semantically similar texts land near each other. Crucially, the map is baked in at training time. A model trained mostly on general web text draws a coarse map of, say, "medicine" as one vague neighborhood; a model trained or fine tuned on medical text draws a sharp map with precise sub neighborhoods. This is exactly why model choice is not a leaderboard lookup, your RAG system lives in one specific neighborhood of the map, and the model that wins the overall race can lose badly in your neighborhood.

Distance metrics. Cosine similarity measures the angle between two vectors, ignoring magnitude, the default for most text retrieval because a short query and a long document can still score high if they express the same idea. Dot product equals cosine similarity when vectors are normalized to unit length; some models are trained and served with raw dot product because it's cheaper to compute. Euclidean distance is sensitive to magnitude and less common for text. The rule: use the metric your model was trained with, mismatching it (e.g., cosine on a dot product trained model) degrades quality in ways that are hard to diagnose.

Dimensionality is a cost quality dial. More dimensions capture finer distinctions but cost more storage and compute, 1M chunks at 1,536 dimensions (float32) is roughly 6 GB; at 3,072 dimensions, 12 GB; at 256 dimensions, 1 GB. The loss from truncating is non linear: cutting from 3,072 to 768 usually costs less quality than cutting from 768 to 192.

Matryoshka Representation Learning (MRL), introduced at NeurIPS 2022, trains a model so the first N dimensions of the full vector already form a useful lower dimensional representation on their own, the loss is applied simultaneously at multiple truncation points during training. The payoff: a single 1,536 dim model can be truncated to 256 dims at inference time with only modest quality loss, no retraining required. This enables three practical moves: raw cost reduction (fewer dims = less storage and ANN compute); tiered retrieval (embed a first pass candidate set cheaply at low dims, then re score the shortlist at full dims); and faster dev loop iteration with smaller indexes. Critically, MRL truncation only works on models explicitly trained with MRL, truncating a standard model's output collapses quality because the information is distributed across all dimensions, not front loaded. Check the model card.

Query/document asymmetry. A user's query is short, telegraphic, intent bearing; the matching document chunk is long, evidence bearing, and may not even share the query's exact words. Many models handle this via contrastive training on (query, relevant document) pairs, but some open weight models (e.g., the family, ) require explicit instruction prefixes, different literal text prepended to queries versus documents (e.g., vs. ). Skipping this drops recall significantly; it's stated in the model card. Some newer families (Voyage AI's ) go further and use genuinely separate query and document encoders sharing one vector space, documents are embedded once (a sunk cost), queries are embedded per request (a cost that scales with traffic, and can dominate at high QPS).

The MTEB leaderboard (Massive Text Embedding Benchmark) aggregates performance across retrieval, classification, clustering, and other tasks on largely English, general domain, public datasets. Your RAG system is not an average across those tasks, it's one retrieval task on one specific corpus. Four reasons MTEB rank misleads: task mismatch (a model can be great at clustering, mediocre at retrieval, the average hides this); domain mismatch (a model that saw your domain's vocabulary in training beats a higher ranked general model); version discontinuity (v1 and v2 scores are not comparable); and contamination risk. The correct use of MTEB: a shortlist filter to find three to five plausible candidates, then benchmark those candidates on your own corpus and query set.

Model landscape (mid 2026, verify current docs): proprietary APIs include OpenAI's /large (MRL native via the dimensions parameter), Google's Gemini Embedding (top of English MTEB as of writing), Cohere's (the first production multimodal embedding, text and images in one 1,536 dim space, useful when your corpus has screenshots, slide decks, or diagrams), and Voyage AI's (asymmetric, strong on code and long documents). Open weight options include the family (strong multilingual, requires instruction prefixes), Microsoft's (highest open weight MTEB score but needs serious GPU memory), NVIDIA's (tops multilingual MTEB, fully open), and the family (strong quality per parameter for constrained GPU budgets).

The evaluation discipline: assemble 50, 200 representative (query, relevant chunk) pairs as your golden set; embed your corpus with two to four candidate models; compute recall@k (fraction of relevant chunks appearing in top k) or the simpler hit rate@k (did any relevant chunk appear in top k, a binary per query pass/fail); then build an accuracy per dollar table factoring in corpus embedding cost, monthly query cost, and dimensions. The winner is rarely the highest raw score, it's the model that clears your quality bar at a cost you can sustain. Always separately account for re embedding cost: switching models later means re processing your entire corpus, which can be thousands of dollars and weeks of engineering at scale, factor this into the decision now, not after you've shipped 50M chunks.

A critical diagnostic discipline that recurs throughout this ladder: if end to end answer quality is poor, don't assume the embedding model is at fault before isolating retrieval. Measure recall@k independently first. If it's high, the problem is downstream (prompting or generation); if it's low, the model or chunking is the lever to pull.

Prove it: Benchmark at least two embedding models on your own corpus and query set using recall@k or hit rate. Produce a short decision memo recommending one, justified by accuracy per dollar, dimensionality, and domain fit, note pricing and dimensions as "check current docs" since they drift.

Level 5, Intermediate: Vector Stores and Indexing.

Capability: Explain exact vs. approximate nearest neighbor search; compare HNSW and IVF; tune the recall vs latency curve; handle the filtered ANN problem; choose a store for your scale.

Concepts in this level's cluster: exact vs. ANN search, HNSW (M, efConstruction, ef/ef search), IVF (nlist, nprobe), IVF PQ, recall vs latency curve, filtered ANN problem (post filtering, pre filtering, integrated filtering), persistence/incremental inserts/re indexing, store landscape (pgvector, Qdrant, Weaviate, Milvus, Pinecone).

Teaching.

Exact nearest neighbor search compares the query vector to every vector in the corpus, accurate, but O(N d): at 10 million vectors and 1,536 dimensions, that's roughly 15 billion floating point operations per query before any hardware acceleration. Approximate Nearest Neighbor (ANN) search accepts a small, bounded chance of missing the true top K in exchange for sub linear query time, the standard bargain at any real scale. Quality is measured as recall@K: what fraction of the true top K did the ANN search actually return? A recall@10 of 0.95 means 9, 10 of the real top 10 neighbors come back on average, and for RAG that's usually more than good enough, a missed neighbor rarely changes the final answer, and the latency savings are enormous.

HNSW (Hierarchical Navigable Small World) builds a multi layer graph: sparse upper layers give fast long range jumps across the whole space, a dense bottom layer gives fine local search. A query enters at the top, greedily walks toward the target using the few long range links, descends layer by layer, and does a final local beam search at the bottom. This is the default in most production stores because it delivers excellent recall at low latency, supports incremental insertion without a full rebuild, and lives entirely in memory. Its knobs: M (build time, max bidirectional edges per node; higher M raises recall and robustness but increases memory and build time, think of M and efConstruction as "how good is the highway you build"); efConstruction (build time candidate list size when wiring each node, higher means better graph quality, longer build); ef/efSearch (query time, the beam width during the bottom layer search, the primary recall/latency lever, tunable per query without rebuilding, "how carefully do you drive on the highway at query time").

IVF (Inverted File Index) clusters vectors into nlist centroids at build time (via k means), then at query time computes distance to all centroids (cheap), picks the closest nprobe of them, and brute forces only within those clusters. This reduces per query work from O(N) to roughly O(N/nlist no nprobe). The approximation loss is a "border effect": true neighbors assigned to a centroid outside your nprobe closest are missed. IVF's big advantage is compatibility with product quantization (IVF PQ), which compresses stored vectors dramatically, the standard choice above hundreds of millions to billions of vectors when memory, not compute, is the binding constraint. Rule of thumb: tens of millions of vectors with memory available and incremental inserts needed becomes HNSW; hundreds of millions to billions with memory as the constraint becomes IVF PQ; under 100K vectors becomes flat brute force is perfectly fine and removes approximation error entirely.

Neither ef search nor nprobe has one right value, each defines a recall vs latency curve: recall rises steeply then flattens with diminishing returns as you increase the knob; latency rises roughly linearly throughout. The discipline is to sweep the parameter, measure recall and p99 latency at each point, and pick the operating point that satisfies your SLA, a reasonable target for many RAG applications is recall@10 ≥ 0.90 at p99 ≤ 50ms on a single node, but only measurement tells you if that's achievable on your data.

The filtered ANN problem. Real queries usually want the nearest neighbors within a constrained subset, a document ID, date range, permission group. Post filtering (ANN first, discard non matches after) works fine when the filter is not very selective, but collapses toward brute force (or under recalls) when the filter is highly selective. Pre filtering (identify the matching subset first, then ANN within it) is efficient when that subset is large, but degrades when it's tiny. Integrated filtering, what modern dedicated stores implement (Qdrant's filterable HNSW, Weaviate's ACORN), makes the graph traversal itself filter aware, avoiding both the over retrieval of post filtering and the subset size sensitivity of pre filtering, at the cost of implementation complexity. When choosing a store, the quality of its integrated filtering often matters more than its peak unfiltered QPS benchmark.

Persistence and re indexing: HNSW is fundamentally an in memory graph; dedicated stores write ahead log every insertion and snapshot periodically. HNSW supports incremental inserts (wiring a new node into the existing graph) but quality degrades slowly as suboptimal edges accumulate from insertions, periodic full re indexing restores quality (monthly is typical for slow growing corpora). IVF centroids are fixed at build time; if your corpus distribution shifts materially (a whole new document domain added), the old centroids stop partitioning the space well and recall silently degrades, re index when that happens.

Store landscape (2026, verify current docs and pricing): pgvector, the zero new infrastructure starting point if you already run Postgres and your corpus is under roughly 10M vectors; operational simplicity wins early. Qdrant, Rust built, leads open source speed at mid scale with strong filterable HNSW and a generous free tier. Weaviate, native hybrid search with built in BM25 and vectorization modules, ACORN filtering. Milvus, the choice above 100M vectors, distributed, supports HNSW/IVF/DiskANN/GPU indexes, but adds operational complexity. Pinecone, fully managed, fastest time to production, least infrastructure to run, cost grows with scale. Above roughly 50, 100M vectors, purpose built engines consistently beat Postgres extensions on latency and throughput, but don't reach for a dedicated engine before you need it; the migration path is straightforward when your own recall calibration tells you you've hit pgvector's limits.

Prove it: Move your pipeline onto a real vector store with an ANN index plus metadata filtering. Tune the index knobs to hit a target recall, measure the recall vs latency curve across a sweep, and write a paragraph justifying your store choice against the pgvector vs dedicated decision for your expected scale.

Level 6, Intermediate: Hybrid Retrieval and Reranking.

Capability: Design a hybrid dense+sparse pipeline fused with RRF, add a cross encoder reranker, and use query transformations deliberately (not by default).

Concepts in this level's cluster: BM25, sparse vs. dense retrieval, hybrid search, Reciprocal Rank Fusion (RRF), bi encoder vs. cross encoder, recall then precision two stage pattern, query rewriting, query expansion, multi query, HyDE.

Teaching.

Dense retrieval (bi encoders + vector search) is excellent at conceptual similarity but structurally weak on two things: exact term misses (a product code, a person's name, an ICD 10 code, a ticker symbol, the embedding smears meaning and doesn't guarantee an exact token match) and out of distribution vocabulary (domain jargon or rare acronyms poorly represented in the embedding model's training data). This is exactly where BM25, a sparse retrieval function scoring documents by term frequency weighted by inverse document frequency, with length normalization, shines: it has zero understanding of meaning but is extremely fast and reliably surfaces exact keyword matches. In 2026 research, BM25 outperforms even strong commercial embeddings on lexically dense domains like legal and financial text.

Hybrid search runs both retrievers in parallel and fuses the two ranked lists. The core obstacle: BM25 scores and cosine similarities are on completely incompatible scales, so you can't just add them (even after normalization, one retriever tends to dominate). Reciprocal Rank Fusion (RRF) sidesteps this by working purely on rank position, not raw score:

summed across each retrieval system i that returned document d, where k (conventionally 60) is a smoothing constant. A document that ranks highly in both systems gets the highest fused score, RRF rewards agreement between retrievers. The original RRF paper (Cormack et al., 2009) showed this formula is remarkably robust to the exact value of k, which is why it dominates production hybrid search with essentially no calibration needed. Most major stores and search engines (Elasticsearch, OpenSearch, Weaviate, Qdrant) ship native RRF support.

After hybrid fusion you have N candidates (typically 20, 100). The recall then precision pattern applies a cross encoder reranker to shrink this to the final top K (5, 10) for the generation context. A bi encoder (the first stage retriever) encodes query and document independently, letting document vectors be precomputed, fast, scalable, but it sacrifices deep query document interaction. A cross encoder concatenates query and document as one input  and passes both through a single transformer forward pass, letting the model attend across both texts simultaneously, far more expressive, because it can notice when a query term appears in a specific syntactic context, or when a document superficially matches vocabulary but answers a different question. The cost: no precomputation is possible, so a cross encoder is O(n) at query time and completely impractical as a first stage retriever over millions of documents, but scoring 50 candidates typically adds only 100, 400ms and yields real gains: 5, 15 NDCG points over dense only on general corpora, 20+ points on lexically hard domains like legal or medical text. Notable rerankers: open source; API based Cohere Rerank 3; lightweight CPU option FlashRank for sub 20ms reranking.

Query transformations improve what the retriever receives, before retrieval even runs: query rewriting (an LLM rephrases an ambiguous or conversational query into something more retrieval suitable); query expansion (add synonyms/related terms, e.g. broaden "heart disease" to also match "cardiovascular disease OR CVD"); multi query (generate several distinct reframings, retrieve for each, deduplicate and union, LangChain's MultiQueryRetriever implements this); and HyDE (Hypothetical Document Embeddings), ask an LLM to write a plausible but not necessarily true hypothetical answer, then embed that and use it as the retrieval vector, on the intuition that an answer shaped document lives closer to other answer shaped documents than a short question does. HyDE is not a free win: it can introduce "knowledge leakage" where the LLM recalls its own training data and confuses it with the actual retrieval intent, and a 2026 benchmark found HyDE underperforming vanilla dense retrieval in some settings, ablate, don't assume.

Practical pitfalls worth internalizing: using raw scores instead of ranks for fusion (defeats the entire purpose of RRF); setting N too small before reranking (the reranker can only reorder what it's given, if the right document never made the first stage cut, no reranking rescues it; keep N at least 3, 5 no your final K); forgetting to deduplicate before reranking (multi query expansion can return the same chunk multiple times, wasting reranker passes); and evaluating only end to end answer quality, which can mask a retrieval regression that the model happens to compensate for by improvising.

Prove it: Upgrade your pipeline to hybrid retrieval (dense + BM25 fused with RRF) and add a cross encoder reranker that takes top N to a reordered top K. Measure retrieval quality before and after on your eval set. Tune N and K against a latency budget. Report the precision gain and its latency cost.

Level 7, Advanced: Prompt Construction, Grounding, and Citations.

Capability: Assemble retrieved chunks into a prompt that respects the token budget, mitigates lost in the middle, forces citation, and abstains correctly when evidence is absent.

Concepts in this level's cluster: context window budgeting, lost in the middle, RAG vs. long context stuffing, parametric vs. contextual knowledge, citation/attribution, abstention vs. fabrication, conflicting sources, provider native grounding affordances.

Teaching.

Retrieval finds the evidence; prompt engineering decides whether the model actually uses it well. This is the last mile of RAG, and getting it wrong wastes everything upstream.

Context window budgeting is a hard constraint, not a guideline. Retrieved chunks compete for tokens with the system prompt, conversation history, and headroom for the generated answer itself. Even as context windows grow into the hundreds of thousands of tokens, three practical facts keep you from just stuffing everything in: cost scales with input tokens, latency scales with input tokens (time to first token rises with prompt length), and a large window does not mean uniform attention. You must set explicit limits, a maximum chunk count, a maximum token budget per chunk, and truncate or trim to fit, deterministically, not "as many chunks as happen to fit."

Lost in the middle (Liu et al., 2023) is the empirical finding that LLMs show a U shaped attention curve over context position: content at the very beginning or very end of the context is recalled more reliably than content buried in the middle. This has been partially mitigated by newer training but not eliminated. The practical implication: place your highest confidence, most relevant chunks at the start (and optionally the second most relevant at the very end), and put lower confidence supporting evidence in the middle.

RAG vs. long context stuffing is a real design tension, not a settled question, even with very large context windows available, selective retrieval usually outperforms dumping a whole corpus into the prompt, because it reduces distraction (fewer chances for lost in the middle to bite) and reduces generation cost (the model pays output side and input side for every token you stuff in).

Every model has two sources of knowledge available at generation time: parametric knowledge (baked into weights, always present, not auditable, subject to hallucination and cutoff) and contextual knowledge (text supplied in the current prompt, inspectable, traceable, overridable). A grounded RAG prompt's whole job is to make contextual knowledge dominate, and this requires explicit instruction, because models do not automatically prefer supplied context over their own priors. Without a clear directive, the model blends both sources freely and you lose the ability to verify which one drove any given claim.

Citations are a structural contract, not decoration: "this claim can be traced back to this specific chunk." They serve three functions, auditability (a human or automated checker can verify a claim against its source), hallucination pressure (the model has to find support before making a claim, and citation enforcement gives it a graceful exit when it can't: "I don't have evidence for that"), and user trust (readers can click through and judge for themselves).

Abstention vs. fabrication is the fork the model faces when retrieved chunks don't cover the question. Fabrication is the default behavior absent instruction; abstention must be explicitly licensed and even rewarded via prompt design. But the risk cuts both ways, models can also over abstain, refusing questions the context actually does support. Calibrating this is an active area; your prompt instructions are the primary lever, and giving examples of what counts as "sufficient evidence" (rather than an abstract rule) works better in practice.

Conflicting sources, two retrieved chunks asserting different facts, require explicit handling: instruct the model to surface the conflict ("Source 1 says X, but Source 2 says Y") rather than silently picking one. Some providers offer native grounding infrastructure, Anthropic's Citations API accepts documents in a structured format and returns citation objects linking generated text directly to source sentence spans, avoiding regex parsing free text footnotes, but this ties you to that provider's implementation; a manual approach is provider agnostic.

The concrete assembly procedure (the actual pipeline you build): receive reranked chunks in relevance order becomes compute a token budget (total window minus system prompt, query, answer buffer, citation formatting overhead) becomes greedily pack chunks in relevance order, stopping when the budget runs out (never skip a large chunk to squeeze in a smaller lower relevance one, that scrambles rank order) becomes assign sequential citation IDs and store a mapping from ID to source metadata becomes optionally reorder for lost in the middle (second most relevant chunk placed last) becomes deduplicate near identical chunks before formatting (prevents the model from double citing the same fact as independent evidence) becomes format with clear structural markers (XML tags like work reliably) becomes write an explicit system prompt covering: answer only from sources, cite inline as, abstain with an exact detectable phrase when insufficient, surface conflicts explicitly, never fabricate a citation ID becomes assemble system becomes sources becomes query (query last, in the high attention end of context zone) becomes post process the output by parsing citation markers and resolving them to real source metadata for a references section.

Prove it: Build a context assembly layer that orders chunks deliberately, fits a strict token budget, forces the model to cite source chunks inline, and abstains when evidence is absent. Demonstrate it producing a grounded, cited answer on an in corpus question AND correctly refusing on an out of corpus question.

Level 8, Advanced: Evaluation.

Capability: Split evaluation cleanly into retrieval and generation layers with distinct metrics for each, build a golden eval set, and use it to localize failures to a specific stage.

Concepts in this level's cluster: recall@k, precision@k, MRR, NDCG, hit rate; faithfulness/groundedness, answer relevance, context precision, context recall; reference free vs. ground truth required metrics; LLM as judge; golden eval set; RAGAS, DeepEval, TruLens; regression gating.

Teaching.

Every RAG failure sits in one of two layers, and they require completely different fixes: a retrieval failure means the right chunks were never surfaced, the generator never had a chance, and the fix lives in chunking, embeddings, or hybrid search. A generation failure means the right chunks were retrieved but the model hallucinated, ignored them, or answered the wrong question anyway, the fix lives in the prompt layer. Collapsing both into one "overall answer quality" score guarantees you chase the wrong fix, because you can't tell which stage actually broke. This is the single organizing idea of this level: every metric answers one precise question about one precise stage.

Retrieval metrics require ground truth (you must know, for each query, which chunks should come back):
Recall@k, of all truly relevant chunks for a query, what fraction appear in the top k results? This is almost always the primary retrieval metric: a miss here means the generator never had a chance regardless of how good it is.
Precision@k, of the top k retrieved chunks, what fraction are actually relevant? Trades off against recall as k grows.
Hit rate, a binary version of recall: did any relevant chunk appear in the top k? Simpler to annotate.
MRR (Mean Reciprocal Rank), the reciprocal of the rank at which the first relevant chunk appears, averaged over queries. Heavily rewards putting the right chunk first, matters a lot once you're reranking (Level 6) or worried about lost in the middle (Level 7).
NDCG@k, supports graded relevance (highly relevant / somewhat relevant / not relevant) rather than binary, with a logarithmic discount for lower ranked items. The metric of choice when relevance isn't all or nothing.

Generation metrics ask, given what was retrieved, did the model answer well:
Faithfulness/groundedness, does every claim in the generated answer follow from the retrieved context? RAGAS computes this by decomposing the answer into atomic claims and checking each against the retrieved chunks: faithfulness = supported claims / total claims. This is the primary hallucination guard.
Answer relevance, does the answer actually address the question asked, independent of whether it's grounded? A perfectly faithful answer can still be off topic. RAGAS estimates this by generating synthetic questions the given answer would be a good answer to, and measuring their similarity to the real query.
Context precision, among retrieved chunks, are the relevant ones ranked near the top (not buried behind noise)?
Context recall, do the retrieved chunks collectively cover everything needed to produce the reference answer? This is the generation side view of the same gap retrieval recall@k measures from the retrieval side, but it needs a reference answer, not chunk level annotation, so don't confuse the two: a low context recall with no annotation just means a gap in your golden set, not necessarily a retrieval failure.

These four failures are genuinely distinct, and a useful diagnostic pattern: faithfulness low + relevance reasonable becomes suspect a generation layer grounding failure. Both low becomes suspect a retrieval miss that pulled in off topic chunks the model then faithfully (but uselessly) tracked. Both high but you know from domain expertise the answer is wrong becomes suspect the underlying sources themselves are bad (this is Level 9's Class 3).

Reference free metrics (faithfulness, answer relevance) need no human labeled ground truth, an LLM judge scores them directly, making eval tractable on live production queries, but they introduce judge bias (verbosity preference, self preference) and cost, and can't tell you whether the retrieved context was even the right context. Ground truth required metrics (recall@k, context recall) need a human verified answer or relevant chunk set, higher signal, more expensive to build.

The golden eval set, a curated, human verified collection of triples, is the single most important investment in a RAG project, and the step most teams skip. The pragmatic path: use a tool like RAGAS's TestsetGenerator to synthesize candidate queries of varied complexity (single hop, multi hop, conditional) from your own documents, then have a human spot check and filter. Even 50, 100 verified triples give directionally reliable retrieval metrics; 200, 500 is enough for regression testing across deploys. Include 10, 15% deliberately unanswerable queries so you can verify the system abstains gracefully rather than confabulating.

Frameworks: RAGAS is the most widely adopted reference for the four metric vocabulary above, best for batch eval with a lightweight setup. DeepEval covers 50+ metrics with a native pytest interface, the strongest choice for CI/CD regression gating. TruLens frames evaluation as observability, wrapping your pipeline with OpenTelemetry tracing and its own "RAG Triad" (context relevance, groundedness, answer relevance), best when you want per query traces in a dashboard rather than a batch report. All three use an LLM as the internal judge for generation metrics, use the most capable model you can afford for the judge, and it doesn't need to be the same model as your generator.

The operational discipline: log retrieved chunk IDs and texts on every query from day one (you cannot retroactively recover what was retrieved for past failures); read per query rows, not just the aggregate score, a single average hides which stage is failing; set numeric thresholds per metric and gate deploys on regressions in CI; and always hold out part of your golden set from any tuning decisions, since a set generated from the same documents you used to tune chunking or embeddings gives overfitted, falsely optimistic results.

Prove it: Build a golden eval set and stand up automated evaluation scoring both retrieval (recall@k) and generation (faithfulness, answer relevance, context precision/recall) via an LLM judge. Use it to localize one concrete failure to a specific pipeline stage, then show the metric move after fixing that stage.

Level 9, Expert: Hallucination Control and Failure Modes.

Capability: Use a precise four class failure taxonomy, deploy the matching guardrail for the dominant failure class, and manage index hygiene against staleness and poisoning.

Concepts in this level's cluster: retrieval miss, grounding failure, conflicting/stale sources (source quality failure), over refusal; abstention thresholds, claim level grounding checks, citation verification, Corrective RAG (CRAG), retrieve grade regenerate; staleness detection, conflict detection, index poisoning.

Teaching.

The word "hallucination" collapses at least four structurally different failures into one label, and treating it as a single problem guarantees you apply the wrong fix. The taxonomy:

Class 1, Retrieval miss. The correct supporting evidence was never returned. The model operates without grounding and either refuses (fine) or fabricates (bad). Here's the trap: faithfulness scores for these answers are often deceptively high, because the model's fabrication is internally consistent with whatever irrelevant context it did retrieve, the judge sees the answer tracking the (wrong) context and scores it faithful. This is exactly why Level 8 insisted on checking answer relevance alongside faithfulness, not faithfulness alone.

Class 2, Grounding failure. Good context was retrieved and placed in the prompt, but the model ignored, misread, or contradicted it. This is the pure generation layer failure, it happens when the model's parametric knowledge conflicts with the evidence, when the relevant passage is buried mid context (lost in the middle, Level 7), or when an ambiguous instruction is read as license to extrapolate. Faithfulness scores are genuinely low here.

Class 3, Source quality (conflicting/stale) failure. Retrieval faithfully returned the most relevant indexed content, the model faithfully summarized it, and the answer is still wrong, because the source itself was stale, incorrect, internally contradictory, or adversarially poisoned. This is the hardest to catch with standard metrics, because faithfulness and answer relevance can both score well while the underlying facts are false. The fix lives upstream of the retriever entirely, at the index/data layer.

Class 4, Over refusal. The system abstains on questions it could have answered correctly, the mirror image of hallucination, costing trust in the opposite direction, usually from over tightened guardrails.

A useful diagnostic heuristic when you're staring at a low faithfulness score: if faithfulness is low and answer relevance is reasonable, suspect Class 2. If both are low, suspect Class 1 (an off topic retrieval the model faithfully tracked). If both are high but domain knowledge tells you the answer is wrong, suspect Class 3.

Mitigations, matched to class, implement the one for your dominant class first, not all four at once:

Class 1 fix, relevance gating and CRAG. Before generation, run each retrieved chunk through a fast LLM as judge relevance gate ("does this chunk help answer the question? YES/NO"). If none pass, you have strong evidence of a retrieval miss. Option A is hard abstention (return a canned "I don't have enough information"). Option B is Corrective RAG (CRAG), a 2024 pattern that scores retrieved documents as CORRECT/INCORRECT/AMBIGUOUS with a lightweight evaluator, and on a bad score, rewrites the query and retries (often against a broader index or a web search fallback) before generating; if the fallback also fails the gate, abstain. Track retrieval recall on your golden set as the key metric here, if it's below roughly 0.80, fix retrieval before layering on generation side guardrails; you're pouring water into a leaking bucket.

Class 2 fix, faithfulness checks and citation enforcement. A claim level grounding check decomposes the generated answer into atomic claims and verifies each against the retrieved chunks (SUPPORTED / CONTRADICTED / NOT MENTIONED), computing a faithfulness score as supported claims over total claims, this is essentially RAGAS's faithfulness metric turned into a live operational guardrail rather than an offline eval number. Citation enforcement requires the model to cite a specific source for every claim during generation itself, cheaper than a post hoc check but less rigorous, a claim with no citation is automatically flagged. A retrieve grade regenerate loop re generates with explicit correction feedback ("the following claims were not supported.") when the faithfulness check fails, up to a retry limit, then abstains rather than returning a known unfaithful answer.

Class 3 fix, index hygiene, upstream of generation entirely. Staleness detection: attach a last updated timestamp to every document at ingest, and filter or downweight chunks past a staleness threshold at query time, critical for time sensitive domains like news or financial data. Conflict detection: a cheap LLM prompt checking whether retrieved passages contradict each other on the same claim; when conflicts surface, either flag them to the user, retrieve more sources to resolve them, or abstain if unresolvable. Index poisoning defense: adversarial injection of false documents into the corpus is an active research area (PoisonedRAG, MIRAGE papers, 2024, 2025). Practical defenses: source provenance filtering (only ingest from allowlisted, trusted sources), ingestion time semantic deduplication flagging novel high confidence claims for human review, consistency scoring (downweight a chunk that contradicts the majority of other retrieved chunks on the same claim, the RAGRank 2025 paper applies PageRank style trust propagation for this), and signed provenance for high stakes systems.

Class 4 fix, threshold tuning and graduated responses. If abstention is too aggressive, you're destroying utility unnecessarily. Tune the relevance gate and faithfulness thresholds against a held out calibration set rather than removing guardrails wholesale. Consider graduated responses, "I found partial information, but my sources may be incomplete", instead of a binary answer/abstain choice, preserving utility while signaling uncertainty honestly.

Pitfalls worth internalizing at this level: treating all unsupported claims as hallucinations (background knowledge like "the Eiffel Tower is in France" may not appear verbatim in any chunk but isn't a fabrication, an overly aggressive claim checker drives abstention too high); running expensive post generation faithfulness checks on every single query when only a minority actually fail (gate the expensive check behind a cheap proxy signal); and reaching for generation layer fixes when the index is the real problem, if 40% of your failures are Class 3, a faithfulness checker will faithfully report wrong answers, because the model genuinely is being faithful to bad sources. Always log retrieved context in production, you cannot classify failures after the fact if you didn't capture what was actually retrieved.

Prove it: Catalogue the real failure modes of your system from the eval harness, classify each as retrieval miss, grounding failure, source quality failure, or over refusal. Ship a targeted mitigation for the dominant class. Show the before/after faithfulness and abstention numbers.

Level 10, Master: Architecting Production RAG.

Capability: Design an end to end system with a full latency budget and cost model, a freshness/incremental ingestion strategy, and a defended decision on whether and where to escalate beyond naive RAG.

Concepts in this level's cluster: end to end latency budgeting, cost per query modeling, semantic caching, prompt/KV caching, freshness and incremental ingestion (stable IDs, two lane ingestion), GraphRAG, agentic/multi hop RAG, long context routing, build vs buy.

Teaching.

A naive embed retrieve generate pipeline works fine in a notebook. In production it breaks in three ways simultaneously: it's too slow for real users, too expensive at real volume, and too shallow for the hardest real questions. The architect's job is closing all three gaps while being explicit, on paper, with numbers, about what each fix costs in complexity, latency, and money.

The full stage map has more steps than the textbook sketch. Offline: document parsing becomes chunking (L3) becomes optional context enrichment (contextual retrieval, L3) becomes embedding (L4) becomes vector store upsert + BM25 index update (L5, L6). Online: optional query understanding (rewrite/expand/classify) becomes semantic cache lookup (on a hit, skip everything downstream) becomes query embedding becomes first stage hybrid retrieval (L6) becomes optional metadata filter (L5) becomes cross encoder reranking (L6) becomes prompt assembly (L7) becomes LLM generation becomes response post processing (citation extraction, abstention check, faithfulness guard, L9).

Latency attribution (illustrative 2026 order of magnitude figures, always measure your own stack): query understanding 50, 300ms if used; query embedding 10, 50ms; first stage retrieval 20, 150ms; reranker 100, 500ms (the largest non generation cost, scaling with N); prompt assembly 5, 30ms (negligible); LLM generation 500, 3000ms (dominant, but streaming hides much of the user perceived cost). Generation dominates but is the hardest stage to cut without quality loss, retrieval and reranking are where the architect has the most leverage.

Cost attribution has token costs and provisioned compute costs. Token costs scale with: query embedding (tiny), reranker (N no average chunk length, matters if you're using an LLM based reranker rather than a dedicated cross encoder), generation input (K chunks no their length + system prompt), and generation output (the largest line item at real scale, every chunk you stuff into the prompt costs on both the input and output side). Ingestion cost is amortized and dominated by re embedding economics: if 2% of a 10M chunk corpus changes daily, incremental ingestion re embeds 200K chunks a day instead of 10M, an order of magnitude cost difference, which is exactly why the freshness strategy below matters. Prompt/KV caching (Anthropic and OpenAI both offer prefix caching) gives a large per token discount, often around 90% off, on repeated prefixes like stable system prompts or a small set of always included authoritative documents; check current docs for exact eligibility and pricing.

Semantic caching is usually the single highest ROI latency lever. Embed the query, run a fast ANN search over a cache index of previous (query, response) pairs, and return the cached response immediately on a hit above a similarity threshold (typically 0.92, 0.97), skipping retrieval and generation entirely. Real hit rates depend entirely on query distribution: a customer support bot answering variations of the same 200 questions can hit 40, 70% cache rates, collapsing those queries to 10, 50ms with zero generation cost; an open ended research assistant might see under 5%, where the cache overhead isn't worth it. Measure your own traffic before committing, and tune the similarity threshold carefully, too high (0.99) and the cache almost never fires; too low (0.85) and you return confidently wrong cached answers to genuinely different questions, which is worse than no cache at all.

Freshness and incremental ingestion. Every production system must answer: how stale can the index be? The standard pattern is a two lane ingestion model, a batch lane doing full re index (weekly/monthly, for schema changes, new embedding models, or reranker updates) running alongside an incremental lane (a change detector watching sources; on a change event, reprocess and upsert only the affected chunks). The incremental lane depends on three metadata fields being present on every chunk: a stable document ID tied to the source's identity (not a content hash), a stable chunk ID deterministically derived from (document ID, chunk position), and a modified timestamp. Without stable IDs, updates create ghost chunks, the old version lingers in the index alongside the new one, and the model synthesizes contradictions between stale and current data without ever flagging the conflict. Use upsert (insert or replace by ID), never delete then insert.

When naive RAG is insufficient, escalate deliberately, never by default:

GraphRAG structures the corpus as an entity relationship graph rather than flat chunks, using community detection to build hierarchical summaries, enabling multi hop and synthesis queries flat retrieval fails on ("what do X and Y have in common through Z?"). The cost is real: index build requires LLM calls per extracted entity/relationship (hours and real money on a large corpus), and query time graph traversal adds latency. Adopt only when your eval harness (Level 8/9) shows a meaningful share of failures are genuinely cross document synthesis questions, if fewer than 10, 15% of failures fit that pattern, GraphRAG is not your bottleneck; it's premature complexity.

Agentic/multi hop RAG shifts retrieval from a single fixed step to a tool an LLM agent invokes iteratively, it retrieves, grades sufficiency, decides whether to retrieve again with a refined query, and loops until satisfied or bounded. A two hop query can involve a planning call, two retrieval rounds, a synthesis call, and a verification call, 2, 5 no the latency and cost of single pass RAG. The fix for unconditional cost blowup is a query router: classify incoming queries by complexity, send simple factual lookups to single pass RAG, and only route "multi hop required" queries into the agent loop, with the loop timeout bounded so a runaway reasoning trace can't blow your p95 SLA.

Long context routing sends queries needing small corpus synthesis to a model that ingests the entire relevant document set directly, skipping retrieval. A 2025 benchmark (LaRA) found RAG dominates once corpora exceed roughly 2M tokens or when freshness matters, while long context wins for small, static, complex cross document reasoning cases, but long context inference can be an order of magnitude more expensive per query at scale. Build a router only if you have a clear bimodal query distribution that maps cleanly onto these two regimes; build it on top of an already working RAG baseline, never as the primary path.

The Architecture Decision Record (ADR) discipline ties all of this together: characterize corpus size/structure/domain, query volume, latency SLA (p50/p95), cost budget, and staleness tolerance; draw the labeled stage diagram; allocate the latency budget across stages explicitly (with a reserve); build a cost per query spreadsheet; decide on caching strategy based on query distribution measurement, not assumption; decide the freshness/ingestion lane mapping; evaluate GraphRAG/agentic/long context against concrete trigger conditions, not vibes; make and defend build vs buy calls per component (chunker, embedding model, vector store, reranker, cache, LLM); and keep a decision log recording alternatives considered, the key tradeoff, and the trigger for revisiting each choice.

Recurring pitfalls at this level: optimizing (or removing) a stage without ever measuring what it contributed, instrument every stage with a latency trace before touching anything; treating "the model has a huge context window" as license to skip retrieval by default, when long context is a selective escalation path, not a default mode; and focusing entirely on query side latency while ignoring that a slow ingestion pipeline means stale answers in production, treat ingestion SLA as a first class requirement alongside the query SLA, and build the incremental lane before your first freshness incident, not after.

Prove it: Produce an architecture decision record for a realistic production RAG: a labeled diagram of every stage, an end to end latency budget with per stage numbers, a cost per query model, the freshness and incremental ingestion strategy, and a justified recommendation on whether and where to add GraphRAG, agentic retrieval, or long context routing, with each major choice defended against the alternative.

Glossary.

Abstention, A model declining to answer when retrieved context is insufficient, rather than fabricating a plausible sounding answer.

Agentic RAG, A RAG architecture where an LLM agent actively decides when to retrieve, what to query, and whether to retrieve again after inspecting intermediate results, rather than running one fixed retrieval step.

ANN (Approximate Nearest Neighbor), Algorithms that find near matches to a query vector without comparing to every vector in the index, trading a small recall loss for large speed gains.

Answer relevance, Whether a generated answer addresses the question actually asked, independent of whether it's factually grounded.

Bi encoder, An architecture encoding query and document independently into separate vectors, enabling precomputed document embeddings and fast retrieval at scale.

BM25, A sparse retrieval scoring function ranking documents by term frequency, inverse document frequency, and length normalization; excels at exact keyword/entity matches.

Chunk / Chunking / Chunk overlap, A contiguous retrievable slice of a document; the process of producing such slices; the tokens/characters repeated between adjacent chunks to avoid stranding meaning at a boundary.

Citation / Attribution, Linking a claim in a generated answer back to the specific source chunk that supports it.

Context engineering, The broader discipline of deliberately constructing prompt content, structure, and ordering (of which RAG is one technique).

Context precision / Context recall, Evaluation metrics for, respectively, whether retrieved chunks are relevant (not noisy) and whether they collectively cover everything needed to answer.

Context window, The maximum tokens a model processes in one call, spanning system prompt, retrieved context, history, and output.

Contextual retrieval, Anthropic's technique of prepending an LLM generated situating summary to each chunk before embedding, to fight the lost context problem.

Corrective RAG (CRAG), A pattern that grades retrieved documents before generation and triggers query rewriting or a fallback source on a bad grade.

Cosine similarity, The angle between two vectors, ignoring magnitude; the default text retrieval distance metric.

Cross encoder, An architecture that jointly encodes a (query, document) pair in one forward pass for high accuracy relevance scoring; too slow for first pass retrieval, used only in reranking.

Dense retrieval, Retrieval via embedding vector similarity, as opposed to sparse (term based) retrieval.

Dimensionality, The number of floats in an embedding vector; a cost/quality dial.

Dot product, Sum of element wise vector products; equals cosine similarity when vectors are normalized.

Embedding / Embedding model, A fixed length vector representing text's meaning as a point in high dimensional space; the neural network that produces such vectors.

Faithfulness / Groundedness, The fraction of claims in a generated answer that are supported by the retrieved context; the primary hallucination guard metric.

Golden eval set, A hand curated (query, relevant chunks, reference answer) dataset used as ground truth for evaluation.

GraphRAG, A RAG variant structuring the knowledge base as an entity relationship graph, enabling multi hop and cross document synthesis queries.

Grounding, The property of an output being tied to and verifiable against external evidence rather than parametric memory alone.

Hallucination, Fluent, confident, factually unsupported or fabricated model output.

HNSW (Hierarchical Navigable Small World), A graph based ANN index using a multi layer proximity graph for fast, high recall search.

Hybrid search, Running sparse and dense retrieval in parallel and fusing the ranked results.

HyDE (Hypothetical Document Embeddings), Generating a hypothetical answer with an LLM and embedding that as the retrieval query.

Incremental ingestion, Adding or updating only changed documents in an index rather than rebuilding the whole thing.

Index / Vector store, The data structure/database organizing embedded vectors (and metadata) for fast similarity search.

Index poisoning, Adversarial injection of malicious documents into a RAG corpus to manipulate retrieval and generation.

IVF (Inverted File Index), A cluster based ANN algorithm partitioning vectors into cells and searching only the nearest few at query time.

Knowledge cutoff, The date beyond which a model's parametric knowledge contains nothing, due to the training data boundary.

Late chunking, Embedding a full document first, then pooling token embeddings into chunk level vectors that carry global document context.

Latency budget, The allocation of a total response time SLA across pipeline stages.

LLM as judge, Using a capable LLM to score outputs (faithfulness, relevance) in place of human annotators.

Long context, Models/architectures handling very large context windows; does not eliminate the value of retrieval due to lost in the middle effects.

Lost in the middle, The empirical tendency of LLMs to underweight information placed in the middle of a long context versus the beginning or end.

Matryoshka embeddings (MRL), Embeddings trained so the first N dimensions form a useful representation alone, enabling quality preserving truncation.

Metadata filtering, Using structured fields to pre/post filter retrieval results by document attributes.

MRR (Mean Reciprocal Rank), The average, across queries, of the reciprocal of the rank at which the first relevant result appears.

MTEB (Massive Text Embedding Benchmark), The standard public multi task embedding leaderboard; a shortlist filter, not a decision oracle.

Multi hop retrieval, Chaining retrieval steps where one lookup's result informs the next query.

Multi query retrieval, Generating several paraphrases of a query, retrieving for each, and merging results.

NDCG (Normalized Discounted Cumulative Gain), A ranking metric rewarding relevant documents placed higher, supporting graded (non binary) relevance.

Non parametric / external knowledge, Information outside a model's weights, retrievable and updatable without retraining.

Parametric knowledge, Information encoded in a model's weights at training time; fixed until retraining/fine tuning.

Query rewriting / expansion, Transforming a raw query into forms better suited to retrieval.

RAGAS, An open source reference free RAG evaluation framework defining faithfulness, answer relevance, context precision, and context recall.

Recall@k, The fraction of truly relevant documents appearing in the top k retrieved results.

Reciprocal Rank Fusion (RRF), A rank based (not score based) algorithm for fusing multiple retrieval result lists.

Recursive character splitting, Chunking that tries progressively smaller separators (paragraph becomes sentence becomes word becomes character) until chunks fit a size threshold.

Re indexing, Rebuilding a vector index from scratch, typically after a model, chunking, or schema change.

Reranking, A second retrieval stage re scoring a small candidate set with a more precise (usually cross encoder) model.

Retrieval Augmented Generation (RAG), Augmenting LLM generation with information retrieved from an external source at inference time; embed query becomes retrieve chunks becomes insert as context becomes generate.

Semantic chunking, Splitting text where embedding similarity between consecutive sentences drops sharply, aligning chunks to topic shifts.

Sparse retrieval, Retrieval via high dimensional, mostly zero term frequency vectors (e.g., BM25); fast, exact on keywords, blind to synonyms.

Top k retrieval, Retrieving the k vectors nearest the query vector.


Part 5. Why Rag Exists.

Why RAG Exists: Grounding a Model in Your Data.
The frozen library problem: A language model knows only what it learned during training, pasting the right source passage into the prompt is the simplest possible proof of what retrieval fixes.

Tier: Beginner Lesson handle: Take a question an off the shelf model gets wrong (private, recent, or niche), then answer it correctly by hand pasting the right source passage into the prompt. Write a one paragraph explanation of why that paste fixed it, naming what the model lacked and what the context supplied.

Intuition.

Imagine you hired a brilliant research analyst. Before their first day they read every book, paper, and article they could get their hands on, millions of them, and memorized the patterns, facts, and reasoning styles across all of it. Then, on their first day, they walked into your office and you confiscated their phone, revoked their internet access, and locked the door.

That analyst is a large language model.

They are genuinely knowledgeable, impressively so, but everything they know is frozen at the moment they finished reading. They cannot look anything up. They cannot read the internal memo you wrote last Tuesday. They have never seen your company's proprietary dataset. If a fact changed after their "last day of reading," they do not know it changed.

When you ask this analyst a question, two things can happen. If the answer lives in their memory, they give it to you fluently. If it does not, because the fact is too new, too private, or too niche, they do the worst thing a confident expert can do: they make something up that sounds plausible. This is called a hallucination, and it is not a bug to be patched so much as a structural consequence of how these models work.

RAG, Retrieval Augmented Generation, is the simplest possible fix: before asking the analyst a question, you slip a printed page of relevant source material under the door. Now they can answer from evidence rather than memory. The answer is grounded. It can be checked against the source. And if the source is wrong, at least you know where the wrong answer came from.

That slip of paper is the retrieved context. Everything else in RAG is engineering around the question of which pages to slip under the door, and how to do it fast and cheaply at scale.

What's actually happening.

Parametric knowledge vs. non parametric knowledge.

Researchers use a useful vocabulary distinction here. A model's parametric knowledge is the information baked into its weights during training, the billions of numerical parameters that encode, in a distributed and opaque way, everything the model learned from its training corpus. You cannot update this knowledge without retraining or fine tuning the model. It is expensive, slow, and once done it is frozen again.

Non parametric knowledge (sometimes called external or retrieval knowledge) lives outside the model entirely, in documents, databases, files, APIs. It is not baked into weights. It can be updated by changing the documents, not the model. RAG is the technique of bridging these two: keeping the model's reasoning and language abilities in the parameters, while supplying the facts from external storage at query time.

The original RAG paper (Lewis et al., 2020, "Retrieval Augmented Generation for Knowledge Intensive NLP Tasks") framed this explicitly: the system combines a parametric memory (the language model) with a non parametric memory (a retrieval corpus, in that paper a dense index over Wikipedia). The retriever selects relevant documents; the generator conditions on both the query and the retrieved documents to produce output. Every modern RAG system follows this same basic architecture, though the components have gotten much more sophisticated.

Why models hallucinate.

"Hallucination" is not random noise. It is the model doing exactly what it was trained to do, produce fluent, plausible text conditioned on the input, in a situation where it lacks the information to produce a correct answer. The model has no internal signal that says "I don't know this." It has a signal for "produce the next most likely token," and it follows that signal even when the most likely token is factually wrong.

There are three failure modes that RAG specifically addresses:
Staleness. The model's training data has a cutoff date. Facts about the world after that date simply do not exist in its weights. Ask it about a product release, a policy change, or an event that happened after its cutoff and it either refuses or confabulates.
Privacy and access. Your internal documents, your proprietary database, your customer records, none of these were in the training corpus (and should not have been). The model has zero knowledge of them no matter how capable it is.
Niche depth. Even within its training window, coverage is uneven. Widely discussed topics are represented richly; obscure, specialized, or domain specific knowledge may be present only thinly or not at all. The model sounds equally confident either way.

RAG does not fix hallucination in general, a model can still hallucinate even when given context, especially if the context is irrelevant or contradictory. But it gives the model an evidence base to work from, and it gives you as a builder an auditable source to point to.

The retrieve then generate loop.

At inference time, when a user asks a question, a RAG system does roughly the following:
Take the user's query.
Use a retrieval mechanism (today, typically a vector similarity search) to find the passages from your corpus that are most relevant to that query.
Assemble those passages into the model's context window, alongside the original query and any system instructions.
Let the model generate its answer, now conditioned on the retrieved evidence.

The model is not doing any searching itself in this loop. It receives evidence pre assembled and generates from it. The retriever and the generator are separate systems, each doing what it does best.

This is the full loop in its simplest form. Later lessons will dig into every stage, how you chunk your documents (L02, L03), how you turn text into searchable vectors (L04), how you index those vectors for fast retrieval (L05), how you combine search strategies and rerank (L06), how you assemble the final prompt (L07), and how you measure whether any of it is working (L08). But the core insight is simple enough to hold in one sentence: fetch relevant text at query time, put it in the prompt, let the model read from evidence rather than memory.

The workflow (copy this).

This lesson's deliverable is not code, it is a conceptual experiment you can run right now in any chat interface. The goal is to feel the difference between a model answering from parametric memory versus answering from provided context.

Step 1: Find a question the model gets wrong.

Pick a question in one of these three categories:
Private: Something only your organization knows. ("What is our refund policy for enterprise customers as of last month's policy update?")
Recent: Something that happened after the model's training cutoff. If you are using a model with a known cutoff, pick a news event or product release after that date.
Niche: Something so specialized the model is likely to be thin on it. A specific regulation number, an internal codename, a hyper local fact.

Ask the model the question cold, with no context. Record the answer. Note whether it is wrong, vague, or a confident sounding confabulation.

Step 2: Find the true source.

Locate the actual document, webpage, memo, or database entry that contains the correct answer. This could be a policy PDF, an internal wiki page, a news article, anything.

Step 3: Paste the source into the prompt.

Start a fresh conversation. Before asking your question, paste the relevant passage from your source. Wrap it clearly so the model knows it is context:

Step 4: Observe the difference.

The model should now answer correctly, or at least answer from the evidence rather than from confabulated memory. Notice: you did not retrain the model. You did not fine tune it. You gave it a piece of paper.

Step 5: Write your one paragraph explanation.

This is the lesson artifact. In one paragraph, explain what just happened. Your paragraph must name:
What the model lacked (parametric knowledge gap: staleness, privacy, or niche depth)
What the context supplied (the specific non parametric evidence)
Why the answer changed (the model generates conditioned on what is in the context window; given correct evidence, it produces a correct answer)

Keep it concrete. Bad paragraph: "The model didn't know and now it does." Good paragraph: "The model's training data did not include our internal refund policy document, so when asked cold it fabricated a plausible sounding but incorrect policy. When I pasted the actual policy text, the model had the correct terms in its context window and generated an answer directly citing them, it no longer needed to guess from memory because the evidence was present."

Produce the artifact.

Here is an example walkthrough at each step, using a realistic but fictional scenario, so you can see what a completed artifact looks like before you produce your own.

Example scenario: Company product pricing.

The question: "What is the price of the Acme DataSync Pro plan as of the Q3 2025 price update?"

Step 1, Cold model response (parametric failure):
"Based on my knowledge, Acme DataSync Pro is priced at $299/month for the standard tier. However, I may not have the most current pricing information."

The model invented a number. Acme DataSync Pro is a fictional product; even for real products, pricing changes constantly and the model's training snapshot may be months or years stale.

Step 2, The true source:

Suppose the actual internal pricing memo reads:
Effective Q3 2025, Acme DataSync Pro is priced as follows: Starter, $149/month (up to 5 seats); Growth, $399/month (up to 25 seats); Enterprise, contact sales. Previous pricing: Starter $129, Growth $349.

Step 3, Prompted with context:

Model response (context grounded):
"According to the Q3 2025 pricing memo, the Acme DataSync Pro Growth plan is $399/month for up to 25 seats."

Step 5, One paragraph explanation:

The model's parametric knowledge did not include this internal pricing document, it was never part of any public training corpus, and even if similar documents existed at training time, the Q3 2025 update postdates the model's knowledge cutoff. Without context, the model fell back on what it knew about software pricing in general and confabulated a plausible but entirely wrong number. When I pasted the pricing memo into the prompt, the correct figures were present in the model's context window. The model generated its answer by reading the provided evidence rather than retrieving from its weights, the same way a person would read a document and relay what it says. The fix required no retraining, no fine tuning, and no new model: only the right text in the right place at the right moment.

Now produce your own version. Your scenario does not need to be elaborate. The point is to experience the mechanism firsthand before the rest of the curriculum layers engineering on top of it.

Pitfalls.

Pitfall 1: Assuming RAG solves all hallucination.

RAG reduces a specific failure mode: answering from stale or absent parametric memory. It does not prevent the model from misreading context, ignoring context in favor of strongly weighted parametric beliefs, or producing confident errors when the retrieved context is itself wrong or irrelevant. You will always need evaluation (L08) alongside retrieval.

Fix: Keep retrieval and generation quality as separate concerns. Measure them separately. A retrieval failure (wrong chunks returned) is a different problem from a generation failure (right chunks returned, model still hallucinates). Treat them as two distinct bugs.

Pitfall 2: Reaching for fine tuning when you need RAG.

Fine tuning is often the first instinct when a model gives wrong or out of style answers. But fine tuning teaches the model behavior, how to reason, what format to use, what tone to adopt, what domain vocabulary to expect. It does not teach the model facts that can be updated. A fine tuned model is still frozen at its new training snapshot.

Fix: Apply the "frozen library" test. Ask: "Would the right answer change if the underlying data changed?" If yes, prices change, policies update, new documents get added, you need retrieval, not fine tuning. Fine tuning is the right tool when you need the model to do something differently, not to know something it currently does not know.

Pitfall 3: Assuming a bigger context window makes RAG obsolete.

Modern models offer context windows in the hundreds of thousands of tokens, large enough to stuff an entire product documentation site or legal corpus into a single prompt. This tempts people to skip the retrieval stage entirely. For prototyping and small corpora, this can work. In production it rarely makes sense: long context prompts are significantly more expensive per query, and model accuracy measurably degrades when relevant information is buried in the middle of a very long context (a phenomenon sometimes called "lost in the middle" or "context rot"). RAG is not made obsolete by long context; it complements it by ensuring only the relevant content occupies the context window rather than everything.

Fix: Use long context for prototyping and ad hoc tasks where corpus size is small and you want simplicity. Use RAG when you need cost efficient, scalable, production grade retrieval over large or growing corpora. Most serious production deployments in 2025, 2026 use retrieval to select what goes into the context window, not raw stuffing.

Pitfall 4: Conflating RAG with a specific technology.

RAG is an architecture pattern, not a product or library. The retriever can be a vector database, a BM25 search index, a SQL full text search, a web search API, or a plain file lookup. The generator can be any capable language model. Do not let vendor marketing attach the term to any single tool. The pattern is: retrieve evidence, inject into prompt, generate.

Fix: Stay architecture first. Understand the pipeline stages before picking tools. Tools come and go; the retrieve then generate pattern is the stable idea you are learning.

Pitfall 5: Pasting context without clear demarcation.

When you hand paste context into a prompt (as in this lesson's workflow), or when your system assembles context automatically, the model needs to understand what is source material versus what is the question versus what are the instructions. Without clear demarcation, the model may treat context as part of the question, or the question as something it should summarize rather than answer.

Fix: Use explicit structural markers. A simple convention:

Or equivalent XML style, heading style, or delimiter style markers. What matters is consistency and clarity. You will build this into a proper prompt layer in L07.

Terms used.

Parametric knowledge
The information encoded in a model's weights during training. It is "parametric" because it lives in the parameters of the neural network. It is fixed until the model is retrained or fine tuned. A model's parametric knowledge is its memory.

Non parametric knowledge
Information stored outside the model in documents, databases, or other external systems. "Non parametric" because it is not encoded in neural parameters. It can be updated without touching the model. RAG is the technique of accessing non parametric knowledge at inference time.

Training cutoff
The date at which a model's training data was frozen. Events, documents, and facts after this date do not exist in the model's parametric knowledge. A major motivation for retrieval.

Hallucination
A model generating text that is fluent and confident but factually incorrect or unsupported. In RAG contexts, hallucination often refers specifically to the model answering from confabulated memory rather than provided evidence. Not all hallucination is retrieval related; a model can also misread its provided context.

Retrieve then generate
The two stage pattern at the heart of RAG: first fetch relevant passages from an external corpus (retrieve), then condition the language model on those passages to produce an answer (generate).

Context window
The maximum amount of text a model can receive as input at one inference call. Retrieved passages are placed into the context window alongside the query and instructions. Context windows have token limits; retrieval is in part a strategy for fitting only the most relevant content within those limits.

Grounding
Conditioning a model's output on provided evidence such that claims in the output can be traced back to the source material. A grounded answer cites or reflects its evidence; an ungrounded answer comes from parametric memory or inference with no traceable source.

Fine tuning
A training procedure that adjusts a model's weights on a new dataset, typically to change the model's behavior, style, or domain fluency. Distinct from RAG: fine tuning changes what the model does; RAG changes what the model knows at query time.

Inference time
The moment a trained model is asked to generate output in response to an input. RAG's retrieval step happens at inference time, it is not a training time operation.

Going deeper.

Once the mental model is solid, the model is a frozen library, retrieval is slipping pages under the door, the natural next question is: how do you build the door slipping mechanism properly?

Conceptually, read the original RAG paper (Lewis et al., 2020) to see how the idea was first formalized. It is readable even without a machine learning background.

Practically, the next rung (L02, The Pipeline End to End) wires up every stage of a working RAG system in code. You will build an ingest path that chunks and embeds a small corpus, and a query path that embeds a question, retrieves nearest passages, and sends them to a model for generation. The whole loop, concrete, before anything is optimized.

The key bridging insight: what you did by hand in this lesson, finding the relevant passage, putting it in the prompt, watching the model read from evidence, is exactly what the automated pipeline does. The only thing that changes is who does the finding. In L02, a vector similarity search does the finding. Everything else is the same loop.


Part 6. The Pipeline End To End.

The Pipeline End to End: Ingest to Answer.
Wire it up first, optimize later: Build the smallest working RAG loop so every stage is concrete before you touch any single knob.

Tier: Beginner Lesson handle: Build a minimal working RAG over a small folder of your own documents using an off the shelf embedding API and an in memory local vector store. It must ingest, chunk, embed, retrieve top k, and answer a question with the sources visible. Draw the two path diagram (index time vs. query time) that matches your code.

Intuition.

Imagine you are a research assistant handed a stack of a thousand academic papers and asked to answer questions about them. You cannot read all thousand papers every time someone asks a question, that would take hours and cost a fortune. So instead, before the questions arrive, you do preparatory work: you read each paper, write a short index card summarising what is in it, and file the cards in a cabinet organised by topic. Now when a question arrives, you pull the three most relevant cards from the cabinet, skim those specific sections of the papers they point to, and draft an answer. You are fast and accurate because you already built the index.

RAG is exactly this two phase design. The index phase (also called the offline or ingest path) happens once, or whenever your corpus changes. You read your documents, break them into passages, translate each passage into a mathematical vector, and store every vector alongside its source text in a vector store. The query phase (the online or retrieval path) happens on every user question. You translate the question into a vector using the same method, find the passages whose vectors are closest to the question vector, pull the raw text of those passages, and hand them to the language model along with the question. The model reads the retrieved evidence and writes an answer, it does not need to remember anything from training; you fed it what it needs.

The shape of the whole system is two paths that meet at the language model:

Everything in this lesson is about making both paths concrete and connected. Once you have held all seven stages in your hands, the later lessons, which teach you to make each stage better, will snap into place.

What's actually happening.

Stage 1, Ingest.

You load raw source material into memory. This might be plain text files, PDFs, web pages, or database rows. At this stage you are just reading bytes and producing a list of Document objects, each carrying a page content string and a metadata dict (source filename, page number, URL, date, whatever will help a user trace an answer back to its origin later).

Nothing clever happens here. The only decision is what metadata to capture, because metadata is the only way to show citations at the end.

A Document object at this stage is nothing more than the text plus that metadata dict:

Stage 2, Chunk.

A language model's embedding is computed over a fixed length window. A full 40 page PDF cannot be embedded as one unit, it would have to be truncated, and the resulting vector would smear meaning across too many topics to be useful for retrieval. You split each document into smaller passages (chunks) that are semantically coherent enough to stand alone as evidence.

The simplest strategy: split on natural paragraph boundaries, then fall back to sentence boundaries if a paragraph is still too long, then fall back to word boundaries. This is what RecursiveCharacterTextSplitter in LangChain does. You also choose a chunk overlap, a small number of tokens that repeats at the boundary between adjacent chunks, so that a sentence that lands at a split point is not silently cut in half and lost.

Chunk size is typically measured in tokens (the units your embedding model counts) even though you set it in characters when using text splitter libraries. A common starting size is 300, 500 tokens. You will tune this in Lesson 3; for now, any reasonable value lets you observe the full pipeline.

Stage 3, Embed.

An embedding model is a neural network that maps a piece of text to a high dimensional numeric vector, a list of, say, 1536 floating point numbers. Two passages that are about similar things will have vectors that point in roughly the same direction in that 1536 dimensional space. Two passages about completely different topics will point in different directions. This is the magic that makes semantic search possible: you never do keyword matching; you measure geometric closeness.

At inference time you send a string to an embedding API and receive a list of floats. OpenAI's model returns 1536 dimensional vectors by default; you can request smaller vectors (e.g., 512 dimensions) via the dimensions parameter, which uses Matryoshka representation learning to truncate the embedding with modest quality loss. Check the current OpenAI pricing page for exact token costs, the model has been very inexpensive (on the order of fractions of a cent per thousand tokens), making it practical for large corpora.

You call the embedding API once per chunk during indexing, and once per query at retrieval time. The query embedding and the chunk embeddings must come from the same model, because different models live in different vector spaces and their vectors cannot be compared.

Stage 4, Index (store).

You persist the vectors alongside their source text (and metadata) in a vector store. At query time the vector store's job is to find, among potentially millions of stored vectors, the ones closest to the query vector, without comparing to every single one. For small corpora (a few thousand chunks) an in memory exact search store is fine. For large corpora, approximate nearest neighbour (ANN) indexes like HNSW are used. You will learn the trade offs in Lesson 5.

For this lesson you will use ChromaDB, which runs entirely in process with no separate server. You create a collection, add your chunks (text + embeddings + metadata + IDs), and it persists to a local directory so you do not have to re embed on every run.

ChromaDB's core API is deliberately small, create or open a named collection, store chunks, retrieve the top k nearest chunks

Stage 5, Retrieve.

At query time you embed the user's question, then call asking for the top k most similar chunks. k is typically 3, 6 for a small corpus. The vector store returns the chunk texts, their metadata, and their distance scores. Lower distance = more similar. You now have a ranked list of the most relevant passages from your corpus.

Stage 6, (Optional) Rerank.

A first pass retriever uses fast approximate distance. A reranker uses a slower but more precise cross encoder model to re score the top k candidates and possibly reorder them. For a minimal pipeline you skip this step. It is covered in Lesson 6.

Stage 7, Generate.

You assemble a prompt that contains:
A system instruction telling the model to answer only from the provided context.
The retrieved chunk texts, clearly delimited and labelled with their source.
The user's question.

You send this to a chat completion API (e.g., OpenAI's or any model you prefer). The model reads the evidence in the prompt and writes an answer. It cannot use its training time knowledge to embellish, because you instructed it not to, and crucially, the relevant knowledge is right there in the context, so it does not need to.

You then display the answer alongside the source filenames from the metadata, giving the user a traceable citation.

The two path diagram.

Draw this before you write any code. It is worth keeping next to you as a reference while you build.

Keep this diagram. Every later lesson zooms into one box and asks: how do we make this box better?

The workflow (copy this).

Follow these steps exactly the first time. Each step has a concrete check so you know it worked before moving on.

Before you start: Create a folder called with three to five plain text or Markdown files that together contain a few thousand words. Anything works, personal notes, copied documentation pages, a short story, some product specs. Call the folder.

Step 0, Install dependencies.

Set your OpenAI API key as an environment variable:

Check: should print ok.

Step 1, Ingest: load documents.

Check: The print statement shows the number of files you put in.

Step 2, Chunk: split into passages.

Check: Each document should produce several chunks. If you get one chunk per document, your files are short, reduce chunk size to 300.

Step 3, Embed: turn text into vectors.

Check: The dimension printed should be 1536 (the default for ). The number of embeddings should equal the number of chunks.

Step 4, Index: store in ChromaDB.

Check: matches your chunk count. A directory will have appeared.

Step 5, Retrieve: find the relevant chunks.

Check: The returned chunks should look topically relevant to your question. Distances below 0.5 (for cosine) indicate a reasonable match.

Step 6, Generate: answer with grounded context.

Check: The answer should be grounded in your documents and end with a line. If it says "I don't have enough information," your documents probably do not contain the answer, ask a different question that you know the answer to.

Produce the artifact.

Here is the complete single file version you should be able to run end to end. Fill in your folder and replace the example question.

Run it twice: the second time index docs skips ingest because the collection already exists. That is the offline/online split made visible in your own code.

Pitfalls.
Embedding the wrong thing at query time.

Mistake: Using a different embedding model to embed the query than you used to embed the chunks. The vectors live in different spaces and cosine distance between them is meaningless noise.

Fix: Store the model name as metadata on the collection (or hard code it as a constant shared between ingest and query). The EMBED MODEL constant in the template above enforces this.
Re indexing on every run.

Mistake: Calling every time the script starts, producing duplicate IDs or duplicate chunks.

Fix: Check before indexing, as in the template. When your corpus actually changes, either delete and recreate the collection or use with stable IDs.
Token counting with character limits.

Mistake: Setting characters and assuming that fits in a 512 token embedding window. Characters per token varies, English prose averages roughly 4 characters per token, but code and some languages are denser.

Fix: For this lesson, characters are close enough to get started. In Lesson 3 you will switch to token aware chunking using a tokenizer's encode call directly.
Ignoring distances in retrieval.

Mistake: Treating all top k results as equally useful. A cosine distance of 0.08 and one of 0.72 are very different: the second result may be almost irrelevant but still makes the top k because your corpus is small.

Fix: Print the distances when debugging. Add a threshold: skip any result above a maximum distance (e.g., ). You will design this more carefully in Lesson 8 when you measure recall.
The LLM ignores the context and answers from training.

Mistake: Asking a question whose answer exists in the model's training data (e.g., "What is Python?"). The model may answer correctly without ever reading your documents, giving you false confidence that retrieval is working.

Fix: Use questions whose answers are only in your specific documents, a custom product spec, your own notes, something the model definitely cannot know. This makes retrieval failure visible and obvious.
Forgetting that the index is stale.

Mistake: Adding new files to without re indexing, then wondering why the answers do not reflect new content.

Fix: For a simple local setup: delete and re run. For production you need a document ingestion pipeline that detects changes. That design is in Lesson 10.

Terms used.

Chunk, A fragment of a source document, typically 200, 600 tokens, produced by splitting. The atomic unit that gets embedded and stored.

Chunk overlap, A small number of characters/tokens repeated at the boundary between adjacent chunks, so content at a split boundary appears in two chunks rather than being silently cut.

Cosine similarity / cosine distance, A metric measuring the angle between two vectors. Cosine similarity near 1 means nearly identical direction (very similar content); cosine distance near 0 means the same. in most vector store conventions.

Dimension, The number of components in an embedding vector. defaults to 1536. Higher dimensionality generally means more expressiveness at the cost of more storage and slower search.

Embedding, A numeric vector (list of floats) that represents the semantic meaning of a piece of text. Produced by an embedding model.

Embedding model, A neural network trained to map text to vectors such that semantically similar texts are close in vector space. You must use the same model for indexing and querying.

Index path / offline path, The preparatory pipeline that ingests documents, chunks them, embeds the chunks, and stores the results in a vector store. Runs before any user queries.

Ingest, Loading raw source documents into the pipeline, typically attaching metadata (filename, URL, date) to each.

Metadata, Arbitrary key value pairs attached to each chunk in the vector store. Used for citations ("the answer came from report.pdf, chunk 7") and for filtered search (covered in Lesson 5).

Query path / online path, The live pipeline that embeds a user question, searches the vector store, assembles a prompt, and calls the LLM. Runs on every question.

Top k retrieval, Asking the vector store for the k chunks nearest to the query vector. k is a parameter you set (commonly 3, 6 for a small corpus).

Vector, A list of floating point numbers. In RAG the vector is the output of an embedding model and lives in high dimensional space where direction encodes semantic meaning.

Vector store, A database that stores vectors and supports approximate or exact nearest neighbour search. ChromaDB, FAISS, Pinecone, and pgvector are examples.

Going deeper.

You now have a working loop. Every later lesson improves one box in the diagram you drew.

Next, Lesson 3: Chunking Strategies. The chunk you produce in Stage 2 is the most important input to everything downstream. Fixed size character splitting is where most early RAG systems leave quality on the table. Lesson 3 shows you the full menu: structure aware splitting (by heading, by sentence), semantic splitting (split where meaning changes, not where the character count overflows), and the modern trick of prepending a per chunk LLM generated summary so the embedding captures the chunk's role in the larger document rather than just its local vocabulary. You will learn to choose a strategy that respects the natural boundaries of your content, and measure the before/after retrieval difference to confirm it.

Sources used in writing this lesson:
OpenAI Embeddings API documentation: https://developers.openai.com/api/docs/guides/embeddings
ChromaDB usage guide: https://docs.trychroma.com/guides
LangChain RecursiveCharacterTextSplitter reference: https://reference.langchain.com/python/langchain text splitters/character/RecursiveCharacterTextSplitter


Part 7. Chunking Strategies.

Chunking Strategies: Splitting Without Destroying Meaning.
The quality ceiling is set before retrieval ever runs: how you split your corpus determines what the retriever can possibly find.

Tier: Novice Lesson handle: Take one realistic document type and re chunk it three ways (naive fixed size, recursive with overlap, and structure aware). Run the same query set through each and record how retrieval recall changes. Write up which strategy won for your document type and why.

Intuition.

Imagine you are handed a 300 page technical manual and told to answer questions by flipping to any single page. If the book is split so that every "page" ends mid sentence, cutting a warning label off from the component it describes, or orphaning a numbered step from its heading, you will routinely pull the wrong page, or pull the right page but lack enough context to use it. Now imagine the book is split so each "page" is exactly one complete section: heading, body, and any callout boxes that belong to it. Suddenly the right page is both findable and self contained.

That is the entire chunking problem in miniature. A vector index retrieves the chunks you indexed. It cannot retrieve meaning that was stranded across two chunk boundaries. Every split decision is a permanent commitment about what counts as a unit of knowledge, and that decision is made long before any query arrives.

Most teams default to whatever the library's constructor defaults suggest (often 512 or 1024 tokens with 10, 20% overlap) and then blame retrieval quality on the embedding model or the vector store. In practice, the same corpus can swing retrieval recall by a wide margin purely by changing the splitting strategy, without touching any other component. A 2026 benchmark across 50 academic papers found that recursive 512 token splitting achieved 69% accuracy while semantic chunking on the same corpus achieved only 54%, the more expensive strategy lost, because the document structure already matched what recursive splitting preserves. Your document type determines your optimal strategy, and no amount of model tuning compensates for misaligned boundaries.

What's actually happening.

The indexing commitment.

When you embed a chunk, you are encoding the meaning of that exact string into a vector. At query time, the retriever finds chunks whose vectors are nearest to the query vector. It has no knowledge of the chunks' neighbors, the section they came from, or the heading three paragraphs above. The chunk is the entire retrieval unit. Whatever context, heading, or cross reference is missing from the chunk is missing forever from that retrieval event.

This is why chunk boundaries matter so much: they determine what information travels together into the index.

The lost context problem.

Prose is full of forward and backward references. A paragraph may open with "This limitation" referring to something two paragraphs earlier. A bullet point may say "See the configuration table above." A code example may use a variable defined in the introductory sentence that got cut off. When a chunk contains a pronoun or reference whose antecedent lives in a neighboring chunk, the embedded vector carries a weaker, partially ambiguous signal, and the retriever scores it accordingly.

The lost context problem is most severe for:
Legal and contract documents (defined terms introduced in preamble, referenced throughout)
Technical documentation (terms defined in an overview, used in subsections)
Academic papers (hypotheses stated in the abstract, elaborated in sections)
Long narrative documents (character or variable names introduced early)

What "overlap" actually buys you (and when it stops helping).

Overlap copies the tail of chunk N into the head of chunk N+1. The purpose is to prevent a key sentence from stranding at a boundary where neither neighbor carries it intact. Overlap helps when the important sentence is genuinely the last sentence of a natural unit. It hurts when it bloats the index with redundant content, increases embedding costs, and introduces duplicate retrieval results that your deduplication logic must handle.

The old rule of thumb, "use 10, 20% overlap", is not wrong but it is not universal. A 512 token chunk with 20% overlap (roughly 100 tokens) copies the equivalent of a short paragraph. That is appropriate for dense technical prose. For structured markdown where sections never bleed into each other, overlap adds noise without benefit. For very short chunks (under 100 tokens), overlap can exceed the chunk itself. Calibrate overlap to your document structure, not to a fixed percentage.

The five chunking strategies (in order of sophistication).

1. Fixed size (character or token count)

Split every N tokens or characters, with optional overlap. No awareness of word, sentence, or paragraph boundaries.
Pros: trivially fast, completely predictable, zero configuration beyond size and overlap.
Cons: splits mid word, mid sentence, and mid thought. The chunks are uniform in size but incoherent in meaning.
When to use: as a baseline only, or for pre tokenized structured data (tabular text, logs) where sentences are not a meaningful unit.

2. Recursive character splitting

LangChain's RecursiveCharacterTextSplitter is the canonical implementation. It tries to split on paragraph breaks  first. If the resulting chunk exceeds the target size, it recurses to sentence breaks, then spaces, then individual characters. The result is chunks that respect paragraph boundaries when possible, falling back gracefully when paragraphs are too long.

Default separator chain. You can customize this. The class method provides language specific separator chains for Python, Markdown, HTML, JavaScript, and others (splits on function definitions, class boundaries, heading markers, etc.).
Pros: strong practical default. Respects natural prose boundaries. Predictable chunk sizes. Much faster than semantic methods.
Cons: unaware of document level structure (headings, sections). May still orphan a sentence from its heading if the paragraph containing both is long.
When to use: the pragmatic first choice for general prose when you do not have strong structural signals.

3. Structure aware splitting (markdown, HTML, PDF)

Exploit the document's own hierarchy. For markdown: split on headings (, ), keeping each section as a unit and subdividing only when a section exceeds the size limit. For HTML: split on boundaries. For PDFs: split on page boundaries or detected paragraph blocks.

LangChain exposes this via MarkdownHeaderTextSplitter, HTMLHeaderTextSplitter, and. LlamaIndex offers MarkdownNodeParser and HTMLNodeParser with similar semantics. Other libraries (Unstructured, Docling) detect document structure from PDFs and return typed elements (Title, NarrativeText, Table, ListItem) that you can use as split boundaries.

A key technique here is prepending metadata to each chunk: attach the heading path to every chunk's text before embedding it. A chunk whose text begins " Installation Guide Step 3: Configure the Database" will embed with that topical signal, even if the body text alone would be ambiguous.
Pros: boundaries align with the author's own organization. Each chunk is semantically self contained. Heading metadata dramatically improves retrieval signal.
Cons: requires format specific parsing. Fails on poorly structured documents (no headings, inconsistent hierarchy, scanned PDFs). Section length can vary wildly, requiring secondary splitting for overlong sections.
When to use: structured technical docs, wikis, markdown knowledge bases, HTML pages with semantic markup.

4. Sentence and paragraph splitting

Use an NLP tokenizer (spaCy, NLTK, or the library's built in sentence splitter) to split on genuine sentence boundaries, then group N sentences per chunk. Variants include sliding window grouping (sentences 1, 5, then 3, 7, then 5, 9, etc.) for high overlap retrieval.

A January 2026 analysis found sentence based chunking matched semantic chunking in retrieval quality up to around 5,000 token documents at a small fraction of the compute cost, making it a strong alternative to semantic chunking for medium length documents.
Pros: no mid sentence splits. Cleaner embeddings than fixed size. Fast.
Cons: sentences vary enormously in information density. A five sentence chunk from a legal document may be three times the tokens of a five sentence chunk from a news article.
When to use: conversational text, news, support tickets, anywhere sentence integrity matters more than size uniformity.

5. Semantic chunking

Embed every sentence individually, then group consecutive sentences into chunks as long as their embedding cosine similarity stays above a threshold. When similarity drops sharply, start a new chunk. The intuition is that a topic shift produces a measurable vector distance jump.
Pros: chunks align with actual topic shifts rather than arbitrary boundaries. Excellent for documents with many short, varied sections.
Cons: roughly 14x slower than token based approaches (measured in 2026 benchmarks). Requires a full embedding pass over the corpus before indexing. Can produce very short chunks (the 2026 benchmark saw an average of 43 tokens) that embed poorly due to insufficient context. Can produce very long chunks when topics are sustained.
When to use: when you have measured a retrieval quality problem that fixed/recursive splitting does not solve, and when your corpus size makes the compute cost acceptable. Do not default to it; earn it with metrics.

The modern fixes: contextual retrieval and late chunking.

These two techniques address the lost context problem at different layers.

Contextual Retrieval (Anthropic, September 2024)

Before embedding a chunk, use an LLM to generate a short context blurb (typically 50, 100 tokens) that situates the chunk within its source document. The blurb is prepended to the chunk text before both embedding and BM25 indexing. Example blurb: "This excerpt is from the PostgreSQL 16 administration manual, in the chapter on replication. It describes the wal level configuration parameter and its effect on streaming replication."

Published results show this technique reduced top 20 retrieval failure rates by:
35% with contextual embeddings alone (5.7% becomes 3.7%)
49% combined with contextual BM25 (5.7% becomes 2.9%)
67% when also adding a reranker (5.7% becomes 1.9%)

The cost is one LLM call per chunk at ingest time, a one time offline cost, not a per query cost. Prompt caching (available in the Claude API) can reduce this cost substantially by caching the document preamble across all its chunks.

Late Chunking (Jina AI, 2024)

A different architectural approach: embed the entire document first using a long context embedding model (Jina's supports up to 8,192 tokens), then extract the chunk level embeddings by pooling the relevant token positions from the full document embedding. Each chunk's embedding carries the global document context because the attention mechanism saw the whole document before pooling.

The result is chunk embeddings that are aware of cross chunk references, pronoun antecedents, and document level topics. BEIR benchmark gains grow with document length, late chunking's advantage is most pronounced on longer documents where contextual loss is greatest.

Requires a long context embedding model; does not work with standard embedding APIs that truncate input. Jina publishes both models and reference code under an open license.

Chunk metadata as a first class citizen.

Regardless of splitting strategy, every chunk should carry metadata that is stored alongside the vector:
source: file path or URL
heading path: the sequence of headings above this chunk (e.g., )
page number (for PDFs)
chunk index: position within the document
document id: for grouping chunks at retrieval time

A stored chunk record with this metadata attached looks like:

This metadata serves three purposes:
Attribution: show users where the answer came from (covered in L07).
Filtered retrieval: narrow the vector search to a specific document or section before running ANN (covered in L05).
Context reconstruction: fetch neighboring chunks when the retrieved chunk alone lacks enough context for generation.

The workflow (copy this).

This procedure takes you from a single real document to a measured comparison of three chunking strategies.

Step 0, Pick your document and tool stack

Choose one realistic document from your domain: a markdown wiki page, a PDF technical spec, an HTML documentation page, or a legal contract. Aim for 5,000, 20,000 tokens, long enough that strategy differences show up, short enough to run quickly.

Install:

Step 1, Prepare a query set (10, 20 questions)

Write 10, 20 questions whose answers appear in the document. Mix:
Questions answered in a single paragraph (easy)
Questions answered across a section boundary (hard for naive splitting)
Questions using terms defined elsewhere in the document (hard for context free splitting)

For each question, note the exact passage in the document that answers it. This is your ground truth.

Step 2, Chunk strategy A: naive fixed size

Record: number of chunks, average chunk length, any obviously broken splits (mid word, mid sentence).

Step 3, Chunk strategy B: recursive with overlap

Record: number of chunks, average chunk length, whether paragraph boundaries are respected.

Step 4, Chunk strategy C: structure aware

For a markdown document:

For HTML, substitute HTMLHeaderTextSplitter. For PDFs with Unstructured:

Record: number of chunks, whether each chunk starts at a logical section boundary, metadata attached.

Step 5, Build three indexes and run retrieval

Step 6, Score recall

For each question, retrieve the top 5 chunks from each index. A chunk hits if it contains (or substantially overlaps with) the ground truth passage you noted in step 1. Record hit/miss for each (question, strategy) pair.

Step 7, Diagnose the misses

For every miss, open the document and find the answer passage. Then look at how each strategy chunked that region. Ask:
Did the passage straddle a boundary?
Was the heading that names the topic cut off from the body?
Did the passage contain a reference whose antecedent is in another chunk?

This diagnosis is more valuable than the recall number. It tells you why a strategy failed, which tells you whether switching strategies or adding contextual retrieval would fix it.

Step 8, Write up your findings

Complete the artifact template in the next section.

Produce the artifact.

Fill in this template with your results. Keep it under one page; precision matters more than length.

Pitfalls.

Defaulting to 512 tokens with 10% overlap because the tutorial used it

This is the single most common mistake. The tutorial's example document happens to match those parameters. Your document probably does not. Before picking a size, read 10 representative passages from your corpus, measure their natural paragraph lengths, and start from there.

Fix: instrument chunk length distribution before indexing. If your paragraphs average 200 tokens and your chunk size is 512, you are grouping unrelated paragraphs together. If your paragraphs average 800 tokens and your chunk size is 512, you are cutting every paragraph in half.

Using semantic chunking because it sounds smarter

Semantic chunking is slower, benchmarks show roughly a 14x cost versus token based splitting, and it can produce very short fragments (sub 100 token chunks) that embed poorly because they lack sufficient context. A 2026 benchmark found recursive splitting outperforming semantic chunking on academic paper corpora at less than 1/10 the compute time.

Fix: start with recursive splitting. If measured recall still misses a target, diagnose the failures first. If the failures are topical boundary mismatches (the model is retrieving off topic but structurally similar chunks), then evaluate semantic chunking on a held out validation set before committing.

Forgetting to attach heading metadata

You split a 100 page technical manual into 400 chunks. Every chunk from chapter 7 begins mid sentence because the heading that gives the section its topic was put in its own chunk by the splitter, and no metadata was propagated. The retriever finds body text chunks with no topical signal.

Fix: use MarkdownHeaderTextSplitter or equivalent and verify that every chunk in chunk.metadata carries the heading path. If your splitter does not support this natively, post process: walk the document, track the current heading stack, and stamp it on every chunk you produce.

Setting overlap larger than the chunk itself

This happens easily when chunk size is small (say, 100 tokens) and overlap is set to 20% by habit. 20% of 512 tokens is reasonable; 20% of 100 tokens means 20 tokens of overlap, probably fine. But teams sometimes carry over a fixed overlap token count across experiments, and 100 tokens of overlap on 100 token chunks means every chunk is 100% duplicated in its neighbor.

Fix: think in ratios, not absolute token counts, and cap overlap at 15, 20% of chunk size.

Treating the chunk as the retrieval unit and the generation unit simultaneously

You retrieve a 200 token chunk, send it directly to the LLM, and the LLM says "I cannot determine the answer from this excerpt." The answer was in the surrounding 400 tokens that the retrieval unit excluded.

Fix: decouple retrieval granularity from generation context. Retrieve at the small chunk level for precision, then expand context at generation time by fetching neighboring chunks or the parent section. LlamaIndex calls this "small to big retrieval." Store parent document IDs in chunk metadata so you can do this cheaply.

Never measuring

Most teams never run a controlled comparison like the one in this lesson. They pick a strategy, build a demo, and move on. When the demo is wrong, they adjust parameters by intuition.

Fix: the 30 minute experiment in the workflow section is not optional polish, it is how you determine whether your strategy fits your corpus. Do it before you build the rest of the pipeline.

Terms used.

Chunk
The unit of text that gets embedded and stored in the vector index. Every retrieval event returns chunks, not documents.

Fixed size splitting
Splitting by a hard character or token count, ignoring linguistic boundaries. Fast and predictable; semantically incoherent.

Recursive character splitting
Splitting that tries larger separators first (, ) and falls back to smaller ones when chunks exceed the size limit. The practical default for prose.

Structure aware splitting
Splitting that exploits a document's own hierarchy (headings, HTML tags, page markers) to produce chunks that align with sections. Requires format specific parsing.

Semantic chunking
Splitting by detecting topic shift boundaries via embedding similarity drops between consecutive sentences. Expensive but alignment aware.

Overlap
Copying the last N tokens of chunk K into the beginning of chunk K+1 to reduce the probability of a key sentence stranding at a boundary.

Lost context problem
The condition where a chunk contains a reference (pronoun, defined term, numbered step) whose antecedent is in a different chunk, weakening the chunk's embedding signal.

Contextual Retrieval
Anthropic's technique (2024) of prepending an LLM generated situating blurb to each chunk before embedding, reducing retrieval failures by 35, 67% depending on whether reranking is also used.

Late Chunking
Jina AI's technique (2024) of embedding the full document with a long context model first, then pooling token positions to produce per chunk embeddings that carry global document context.

Chunk metadata
Structured fields stored alongside each chunk's vector: source path, heading path, page number, chunk index. Used for attribution, filtered retrieval, and context reconstruction.

Recall @ K
The fraction of questions for which at least one of the top K retrieved chunks contains the ground truth answer passage. The primary metric for evaluating retrieval quality.

Small to big retrieval
Retrieving at fine grained chunk granularity for precision, then expanding to the parent section or document at generation time for sufficient context. Requires chunk metadata linking chunks to parents.

Going deeper.

Immediate next reading
Anthropic's Contextual Retrieval cookbook (platform.claude.com/cookbook) walks the prompt template for chunk context generation and shows how to use prompt caching to reduce the per chunk LLM cost.
Jina AI's late chunking blog post (jina.ai/news/late chunking in long context embedding models) explains the pooling math and includes open source code.
LangChain text splitter docs (docs.langchain.com) enumerate every splitter class with its parameters and the variants.

What to benchmark next

Once you have strategy C working, run contextual retrieval on top of it: generate a 50 token context blurb per chunk using Claude Haiku or a small local model, prepend it to each chunk's text, and re embed. Compare recall to your structure aware baseline. The improvement (or lack thereof) will tell you whether lost context or boundary misalignment is your dominant failure mode.

Bridge to L04

You now control what goes into each chunk. L04 asks a different question: once a chunk is a string, what does it mean to embed it, how does a model turn text into a vector, what do the numbers represent, and why the choice of embedding model sets the ceiling on everything retrieval can achieve regardless of how cleanly you chunked.


Part 8. Embeddings And Model Choice.

Embeddings and Model Choice: Turning Text Into Searchable Vectors.
The lens sets the ceiling: the embedding model you pick determines what "similar" means, get it wrong and no amount of indexing cleverness recovers lost recall.

Tier: Novice Lesson handle: Benchmark at least two embedding models on YOUR corpus and query set using a retrieval metric (recall@k or hit rate), then produce a short decision memo justified by accuracy per dollar, dimensionality, and domain fit.

Intuition.

Picture a vast library where every book, article, and memo has been assigned coordinates on a giant map. Books about cardiovascular surgery cluster near each other. Legal contract clauses cluster somewhere else entirely. When you walk in and ask a question, a librarian translates your question into coordinates, then walks to that neighborhood and hands you the nearby books.

That coordinate system is what an embedding model builds. It converts any chunk of text, a sentence, a paragraph, an entire document, into a list of numbers (the vector) whose position encodes meaning. Texts that mean similar things end up close together in that space. Texts that mean different things end up far apart.

The critical insight: the librarian's map is baked in at training time. If the map was drawn mostly from general web text, the medical cluster might be lumped vaguely near "science" with no fine grained topology. Ask about "cardiomyopathy treatment protocols" and the librarian walks to roughly the right neighborhood but cannot distinguish a research abstract from a patient brochure. A model trained or fine tuned on medical text draws a much sharper map, the clusters are precise, the neighborhoods are small, and retrieval is accurate.

This is why model choice is not a leaderboard lookup. The public benchmark (MTEB) measures average quality across a wide task mix on public datasets. Your RAG system lives in one specific neighborhood of that map. The model that wins the overall race might lose badly in your neighborhood.

What's Actually Happening.

From tokens to vectors.

An embedding model is a neural network, typically a transformer encoder, that reads your text and outputs a fixed length list of floating point numbers. For a 1 536 dimensional model, every chunk of text becomes a point in 1 536 dimensional space, regardless of whether the input was three words or three hundred.

A real embedding API call returns exactly that, an index and a vector of floats, wrapped in a small envelope:

The numbers themselves are meaningless individually. What matters is the geometric relationships between vectors. Two vectors that are "close" in that space came from texts that the model judged semantically related during training.

Distance metrics: cosine, dot product, Euclidean.

Three distance functions dominate:

Cosine similarity measures the angle between two vectors, ignoring their magnitude. Two texts can use completely different vocabulary but if they express the same idea, their vectors will point in roughly the same direction. Cosine is the default for most text retrieval because it is length invariant: a short query and a long document can still score high if they mean the same thing.

Dot product is cosine times magnitude. If all your vectors are normalized to unit length (common in practice), dot product and cosine are identical. Un normalized, dot product rewards longer, denser texts. Some newer models are trained and served using dot product because it is slightly cheaper to compute; check your model's documentation for which it expects.

Euclidean distance (L2) measures the straight line distance between two points. It is sensitive to magnitude: a short text's vector might be far from a semantically identical long text's vector just because one is a smaller number. Euclidean is less common for text retrieval but shows up in some image and multimodal embedding spaces.

Rule of thumb: use the metric your model was trained with. Applying cosine to a model trained with dot product, or vice versa, degrades quality measurably. This is specified in the model card or API documentation.

Dimensionality: how many numbers per vector.

More dimensions generally allow the model to encode finer distinctions, but at cost:
Storage: 1M chunks at 1 536 dimensions (float32) costs about 6 GB. At 3 072 dimensions, 12 GB. At 256 dimensions, 1 GB.
Compute: ANN search time scales with dimensionality. Halving dimensions roughly halves query latency.
Quality: fewer dimensions compress meaning; you lose subtle distinctions. But the loss is non linear, cutting from 3 072 to 768 usually costs less quality than cutting from 768 to 192.

The practical takeaway: dimensionality is a cost quality dial, and you should measure the tradeoff on your own data rather than assuming bigger is better.

The Matryoshka trick: front loading meaning.

Matryoshka Representation Learning (MRL), introduced at NeurIPS 2022, trains models to pack the most semantically important information into the first dimensions of the vector. The loss is applied not just on the full vector but simultaneously at multiple truncation points, say, 64, 128, 256, 512, 1 536.

The result: you can safely truncate a 1 536 dimensional embedding to 256 dimensions and retain most retrieval quality. OpenAI's (3 072 dimensions), when truncated to 256 dimensions, outperforms their previous (1 536 dimensions) on the MTEB benchmark.

Why does this matter in practice?
Cost reduction: if you are storing or querying millions of vectors, dropping from 1 536 to 512 dimensions cuts your vector storage and ANN compute by two thirds.
Tiered retrieval: embed a first pass candidate set at 256 dimensions (fast, cheap), then re score the shortlist at full 1 536 dimensions (accurate). Two passes, one model.
Faster iteration: smaller indexes rebuild faster during development.

MRL is now standard in frontier models., and Cohere all support it. If a model does not support MRL truncation, you cannot safely drop dimensions post hoc, the information is distributed across all dimensions, not front loaded.

Query vs. document asymmetry.

A user's query ("how do I treat cardiomyopathy in pediatric patients?") and the matching document chunk (a 300 word clinical guideline paragraph) are structurally very different. The query is short, telegraphic, and intent bearing. The document is long, contains evidence, and may not even include the question's exact words.

Most embedding models handle this reasonably because they are trained on (query, relevant document) pairs via contrastive learning. But the asymmetry has two practical implications:

Instruction prefixes: some models (especially open weight ones like and the family) require you to prepend different instructions when embedding queries versus documents:

Skipping the instruction drops recall significantly on these models. Read the model card.

Asymmetric model families: newer entrants like Voyage AI's family separate the query encoder from the document encoder, a lighter query model that shares a vector space with a heavier document model. You embed your corpus once with the expensive model, then embed queries at runtime with the cheap one. Document embedding is a one time sunk cost; query embedding is a per request cost that scales with traffic. At 10 000 queries per second, query embedding costs can exceed document embedding costs by an order of magnitude, so this asymmetry matters.

The Model Landscape (as of mid 2026).

Rather than a complete rankings table, here are the families you need to understand. Check current docs for all pricing and exact dimension counts, these change frequently.

Proprietary API models.

OpenAI /
The workhorses of proprietary embedding. outputs 1 536 dimensions; outputs 3 072 dimensions. Both support MRL truncation natively via the dimensions API parameter. Pricing as of this writing: at roughly $0.02/M tokens, at roughly $0.13/M tokens, a 6.5x premium. Both support batch mode at half price. Straightforward integration, reliable uptime, no infrastructure to run. Check current docs for exact figures.

Google Gemini Embedding
As of mid 2026, Gemini Embedding holds the top position on the English MTEB leaderboard. Strong across retrieval, classification, and clustering tasks. Available via the Gemini API and Vertex AI. Relevant if your organization is already in the Google Cloud ecosystem.

Cohere
Cohere's current flagship embedding model, released April 2025. Notable for being genuinely multimodal: it embeds text and images into the same 1 536 dimensional vector space, supporting 256, 512, 1 024, and 1 536 output dimensions via MRL. This means you can index screenshots of slides, PDF page images, figures, and tables directly alongside text chunks without converting visual content to text first. Pricing: roughly $0.12/M text tokens and $0.47/M image tokens, check current docs. Available on AWS Bedrock and Azure Marketplace. If your corpus has significant visual content (financial reports, technical diagrams, slide decks), embed v4 deserves serious evaluation.

Voyage AI family
Specializes in asymmetric retrieval. Strong on code and long document retrieval. Used widely in legal, financial, and code search applications where domain vocabulary is dense. A credible alternative to OpenAI and Gemini for teams that need non Google, non Microsoft APIs for data residency reasons.

Open weight models.

family (Alibaba)
As of mid 2026, the 8B parameter variant scores around 70.58 on MTEB v2, competitive with proprietary leaders. Available in 0.6B, 1.8B, and 8B variants under an open license. Requires instruction prefixes for queries. Strong multilingual support. Good choice when you need high quality with no per token cost (you run it on your own GPU) and your data contains non English text.

Microsoft
A 27B open weight model scoring around 74.3 on MTEB v2, among the highest open weight scores recorded. MIT license. Requires serious GPU memory (A100 or H100 class). If you have the infrastructure, this is the open weight ceiling as of mid 2026.

NVIDIA
Currently tops the multilingual MTEB. Fully open weight, built on a Llama base. The strongest free option for genuinely multilingual corpora (multiple languages mixed in the same index).

family
Apache 2.0 license. The text small variant (677M parameters) scores 71.7 on MTEB v2, offering a strong quality to parameter count ratio, useful when you want to self host but have constrained GPU memory.

The MTEB leaderboard and why it misleads.

MTEB (Massive Text Embedding Benchmark) is the de facto public benchmark. It aggregates performance across tasks: retrieval, classification, clustering, semantic textual similarity, summarization. A model's overall MTEB score is an average across all these task types and all these datasets.

Your RAG system is not an average. It is one specific retrieval task on one specific corpus. The problems with relying on MTEB rank:
Task mismatch: a model that excels at clustering might be mediocre at retrieval. MTEB's averaged score hides this.
Domain mismatch: MTEB datasets are predominantly English, general domain, and publicly available. A model trained partially on your domain's text (medical, legal, financial, code) will outperform a higher MTEB model that never saw that vocabulary.
Version discontinuity: MTEB v2 (current as of 2026) scores are not comparable to MTEB v1 scores. A model that was "top" under v1 may rank differently under v2. Comparing across versions produces meaningless conclusions.
Contamination risk: some models may have trained on MTEB evaluation datasets, making their scores inflated.

The correct move: treat MTEB as a shortlist filter, not a final answer. Use it to find three to five plausible candidates, then evaluate those candidates on your own data.

The Workflow (Copy This).

Step 1: Characterize your corpus and queries.

Before touching code, answer these questions:
What language(s)? (One language becomes any strong model; multiple languages becomes prioritize multilingual models like Nemotron 8B or Qwen3)
Does the corpus contain images, tables, or figures that carry essential information? (Yes becomes evaluate multimodal models like Cohere embed v4)
What is the domain? (General web text becomes any strong model; specialized vocabulary becomes prioritize fine tuned or domain adapted models)
How many chunks will you index at launch? How many at peak? (Millions becomes storage and ANN cost matter; thousands becomes you can afford larger dimensions)
What is your query volume per day? (High becomes query embedding cost and latency matter; low becomes optimize for quality first)
Do you have an existing index you would need to re embed if you switch models? (Yes becomes factor re embedding cost into the decision)

Step 2: Assemble a golden evaluation set.

This is the most important step and the one most teams skip. You need:
50 to 200 representative queries drawn from actual user questions or realistic synthetic ones. More is better; fewer than 30 produces noisy results.
For each query, the relevant chunk(s), the passages that correctly answer it. These are your ground truth labels.

How to get them:
Pull real queries from logs if you have a prototype running.
Write them by hand based on your domain knowledge.
Use a language model to generate (query, relevant chunk) pairs from your corpus and manually filter the obviously wrong ones. This is faster than pure manual annotation.

Store these as a JSON list:

Step 3: Embed with candidate models.

Pick two to four candidates based on your Step 1 answers. For most teams, a reasonable starting shortlist is:
One cheap proprietary model (e.g., )
One strong proprietary model (e.g., or Gemini Embedding)
One open weight model appropriate to your domain (e.g., Qwen3 Embedding 8B)

Embed your full corpus with each model. Store the vectors separately (one index per model candidate). This does not have to be production infrastructure, a local FAISS index or even numpy dot product search is fine for evaluation.

Step 4: Measure recall@k and hit rate.

For each query in your golden set, embed the query with the same model, retrieve the top k chunks by cosine similarity, and check whether the relevant chunks appear in those top k.

Recall@k: of the N relevant chunks for this query, how many appeared in the top k results? Averaged across all queries.

Hit rate@k (simpler and more common in practice): for each query, did at least one relevant chunk appear in the top k? Averaged across all queries. This is a binary per query pass/fail.

Run this for each candidate model at your chosen k (k=5 and k=10 are typical starting points).

Step 5: Compute accuracy per dollar.

For each candidate:

Build a simple table:

The winner is rarely the highest raw score. It is the model that delivers acceptable quality at a cost you can sustain.

Step 6: Test MRL truncation if applicable.

If your winner supports MRL, repeat Step 4 at reduced dimensions (e.g., 512 and 256) and plot the quality vs dimension curve. You may find that 512 dimensions costs 70% less storage while losing only 1 2 percentage points of hit rate, a trade worth taking.

Step 7: Document your decision.

Write the memo (see next section).

Produce the Artifact.

Fill in this decision memo template. Keep it short, one page maximum.

Pitfalls.

Pitfall 1: Choosing based on MTEB rank alone.

What happens: you pick the current number 1 on MTEB, embed your corpus, and hit rate@10 is worse than a cheaper model you dismissed.

Fix: always run your own benchmark on your own corpus and query set. MTEB is a shortlist filter, not the answer. A model that trained on text from your domain will typically outperform a higher ranked general purpose model.

Pitfall 2: Mixing metrics from different MTEB versions.

What happens: you compare "Model A scored 65 on MTEB" with "Model B scored 71 on MTEB" and assume B is better, but A was scored under v1 and B under v2.

Fix: only compare MTEB scores within the same benchmark version. If you are reading a model card that does not specify the version, treat the score with suspicion. Run your own benchmark.

Pitfall 3: Forgetting instruction prefixes on instruction tuned open weight models.

What happens: you embed queries and documents with the same generic call. Recall drops 10, 20 percentage points. You conclude the model is weak and switch to a proprietary API.

Fix: read the model card for every open weight model you evaluate. Models like, and the family require different text prefixes for queries versus documents. The README will specify the exact strings. Apply them consistently.

Pitfall 4: Using MRL truncation on a model not trained with MRL.

What happens: you take a standard embedding model, truncate the output vector from 1 536 to 256 dimensions to save cost, and retrieval quality collapses because the information is distributed across all dimensions, not front loaded.

Fix: only truncate dimensions on models explicitly trained with MRL (Matryoshka Representation Learning). This is stated in the model card. OpenAI's family, Cohere, and models fine tuned with the MRL loss support it. Everything else does not.

Pitfall 5: Ignoring re embedding cost when planning.

What happens: you pick a model to ship with, build a production index with 50M chunks, then discover six months later that a new model meaningfully improves quality. Re embedding 50M chunks at the new model's price costs thousands of dollars and weeks of engineering.

Fix: at decision time, explicitly estimate re embedding cost as part of your model selection. If two models are close in quality, the one with lower per token pricing is cheaper not just now but also when you upgrade. Document this in your decision memo so the team has the estimate when it is needed.

Pitfall 6: Not separating retrieval quality from generation quality when something goes wrong.

What happens: the end to end answer quality is poor. You assume the embedding model is weak and spend time replacing it, but the actual problem was bad chunking (from L03) causing the right content to be split across chunks that individually score low.

Fix: always isolate the retrieval layer before blaming the model. Run your recall@k measurement independently before evaluating end to end answer quality. If recall@k is high (the right chunks are retrieved), the problem is downstream, in prompt construction or generation. If recall@k is low, then model or chunking is the lever to pull.

Pitfall 7: Applying the wrong distance metric.

What happens: you store embeddings from a model trained with dot product similarity, then configure your vector store to use cosine similarity. Ranking order is subtly wrong; quality degrades in ways that are hard to diagnose.

Fix: look up the recommended similarity metric in the model's documentation and configure your vector store to match. Most libraries default to cosine; some models require dot product. This is a one line configuration but it matters.

Terms Used.

Embedding: a fixed length list of floating point numbers that represents a piece of text as a point in high dimensional space. Texts with similar meanings end up close together.

Vector space: the mathematical space in which embeddings live. "Close" in this space means semantically similar.

Cosine similarity: a measure of the angle between two vectors, ranging from 1 to 1. 1 means identical direction (very similar meaning); 0 means perpendicular (unrelated); 1 means opposite.

Dot product: the sum of element wise products of two vectors. Equivalent to cosine similarity when both vectors are unit length (normalized). Often used as the default in models that normalize output.

Euclidean distance (L2 distance): the straight line distance between two points in vector space. Sensitive to vector magnitude; less common for text retrieval.

Dimensionality: the number of floating point numbers in each embedding vector. Higher dimensions encode finer distinctions at greater cost.

Matryoshka Representation Learning (MRL): a training technique that front loads the most important semantic information into the first dimensions of the vector, enabling quality preserving truncation. Named after Russian nesting dolls.

MTEB (Massive Text Embedding Benchmark): the standard public benchmark for embedding models, aggregating performance across retrieval, classification, clustering, and other tasks. Useful for shortlisting candidates; not a substitute for domain specific evaluation.

Recall@k: the fraction of relevant documents that appear in the top k retrieved results. Measures how much relevant content you surface.

Hit rate@k (also called Precision@k in some literature): the fraction of queries for which at least one relevant document appears in the top k results. A binary pass/fail per query, averaged across all queries.

Query vs. document asymmetry: the structural difference between a short user query (intent bearing, telegraphic) and a long document passage (evidence bearing, verbose). Good embedding models and retrieval systems account for this difference.

Instruction prefix: a task specific string prepended to text before embedding, used by instruction tuned models to signal whether the input is a query or a document. Required for correct behavior on models like e5, and.

Contrastive learning: the training objective used by most embedding models, which trains the model to pull (query, relevant document) pairs close together and push (query, irrelevant document) pairs apart.

Multimodal embedding: an embedding model that maps text and images (and sometimes other modalities) into the same vector space, enabling cross modal retrieval.

Re embedding cost: the one time cost of re processing your entire corpus through a new embedding model when you switch or upgrade. A hidden but significant factor in model selection decisions.

Going Deeper.

MTEB leaderboard: browse the current rankings at huggingface.co/spaces/mteb/leaderboard. Filter by task type (Retrieval only) and by language to get a more relevant shortlist than the overall ranking.

Sentence Transformers library: the de facto library for running open weight embedding models locally. The documentation covers MRL fine tuning, instruction prefixes, and evaluation utilities. Relevant if you are evaluating or fine tuning open weight models.

MRL paper: "Matryoshka Representation Learning" (Kusupati et al., NeurIPS 2022), the original technical paper explaining why front loading dimensions works and the multi granularity loss formulation.

Domain fine tuning: if none of the off the shelf models score acceptably on your golden set, the next move is fine tuning an open weight model on (query, relevant chunk) pairs from your domain using contrastive loss. The library supports this. Expect a meaningful recall improvement on specialized corpora.

Hybrid retrieval (L06 preview): even a well chosen embedding model can miss exact keyword matches, a user who searches for a specific product SKU or legal citation number relies on lexical matching. Lesson 6 covers how to combine dense vector retrieval with BM25 sparse retrieval into a two stage hybrid pipeline, and how a cross encoder reranker then re scores the combined candidate set to produce a precise final ranking. Good model choice here in L04 makes the dense half of that hybrid as strong as possible.


Part 9. Vector Stores And Indexing.

Vector Stores and Indexing: Fast Nearest Neighbor at Scale.
The approximation bargain: at scale you trade a small slice of recall for orders of magnitude faster search, and every knob you turn is a point on that curve.

Tier: Intermediate Lesson handle: Move your pipeline onto a real vector store with an ANN index plus metadata filtering. Tune the index knobs to hit a target recall, measure the recall vs latency curve as you sweep them, and write a paragraph justifying your store choice against the Postgres vs dedicated decision for your scale.

Intuition.

Picture a library with a million books. You want the five books most similar to the one in your hand. The naïve approach: pull every book off the shelf, compare it to yours, rank them, return the top five. At a hundred books this is fine. At a million it is painfully slow. At a billion it is simply impossible.

Librarians solved this centuries ago. They organized books into sections, history, science, fiction, and within each section into sub shelves. When you arrive with a book, a good librarian does not check every shelf. She glances at your book, says "that looks like early twentieth century European history," walks you to that wing, and only then scans the nearby shelves in detail. She might miss the single most similar book in the whole library if it was mis shelved in another wing, but she will find you something excellent in a fraction of the time, and in practice the difference is invisible.

That is approximate nearest neighbor search. The "wings" are index clusters or graph layers. The "glance" is a coarse routing step. The knobs you control decide how many nearby shelves the librarian checks before stopping, more shelves means higher confidence you have the best match, but also more time on her feet.

A vector store is the infrastructure that implements this idea in software: it holds your embedded chunks, maintains the index structure, handles persistence and updates, and exposes a query API that lets you say "give me the top K most similar vectors to this query vector, but only among chunks tagged."

What's actually happening.

Exact vs. approximate search.

Given a query vector q and a corpus of N vectors, exact nearest neighbor (ENN) search computes the distance from q to every vector in the corpus and returns the true top K. This is O(N d) where d is dimensionality. At N = 10 million and d = 1536, that is roughly 15 billion floating point operations per query, before batching or hardware acceleration.

Approximate nearest neighbor (ANN) search accepts a small probability of missing the true top K in exchange for sub linear query time. The quality of the approximation is measured as recall@K: what fraction of the true top K did the ANN search actually return? A system with recall@10 = 0.95 returns 9, 10 of the real top 10 neighbors on average. For RAG this is almost always good enough, a missed neighbor rarely changes the answer, and the latency savings are enormous.

The two dominant index families.

HNSW, Hierarchical Navigable Small World.

HNSW builds a multi layer graph over your vectors. The top layers are sparse and span the whole space; the bottom layer is dense and contains all vectors. At query time the algorithm enters at the top, greedily walks toward the query using the few long range links available there, then descends to progressively denser layers, refining its estimate at each step until it reaches the bottom and does a final local beam search.

The graph structure means you only evaluate a logarithmic number of nodes, not all N. HNSW is the default choice for most production RAG systems because it delivers excellent recall at low latency, supports incremental insertion of new vectors without a full rebuild, and fits entirely in memory for fast random access.

HNSW query traversal: greedy routing through sparse upper layers, then a wider beam search once the walk reaches the dense bottom layer.

Build time knobs:
M, the maximum number of bidirectional edges each node maintains in the graph. A higher M (say 32 or 48 instead of the typical default of 16) increases graph connectivity, which raises recall and makes the index more robust, but also increases memory usage (roughly proportional to M) and slows index construction. For high dimensional embeddings (1024+ dims) or when you need high recall ( 0.95), lean toward larger M. For lower dimensional embeddings or memory constrained deployments, a smaller M is fine.
efConstruction, the size of the dynamic candidate list used while inserting each node. A higher efConstruction means the builder explores more neighbors when wiring up edges, producing a higher quality graph, at the cost of longer build time. This parameter does not affect query latency or memory; it only affects index quality. Typical values range from 64 to 400; most practitioners default to 128, 200.

Query time knob:
ef (also called efSearch or ef search depending on the library), the size of the candidate list maintained during the bottom layer beam search. This is the primary recall/latency lever you pull at runtime. Larger ef: more candidates examined, higher recall, higher latency. Smaller ef: fewer candidates, lower recall, lower latency. Critically, ef can be changed per query without rebuilding the index, making it safe to expose as a tunable parameter in your application.

The practical intuition: M and efConstruction control the quality of the highway you build. ef controls how carefully you drive on it at query time.

IVF, Inverted File Index.

IVF takes a different approach. At build time it runs k means clustering over your corpus to produce nlist centroids, then assigns each vector to its nearest centroid. At query time it computes the distance from the query to all centroids (cheap, only nlist comparisons), picks the closest nprobe centroids, and does brute force search only within those clusters.

This reduces the per query work from O(N) to roughly O(N / nlist no nprobe). The approximation loss comes from vectors that genuinely belong near the query but were assigned to a centroid that was not among the nprobe closest, a "border effect" that worsens as nprobe decreases.

IVF knobs:
nlist, number of clusters. A standard heuristic is for moderate N, though practitioners often use higher values. More clusters = finer partitioning = faster search per probe, but also worse border behavior for a fixed nprobe. Build time grows with nlist.
nprobe, number of clusters to search at query time. This is the runtime recall/latency lever, analogous to efSearch in HNSW. A common starting point: nprobe = nlist / 10. Like efSearch, you can tune nprobe without rebuilding.

IVF has one significant advantage over HNSW for very large corpora: it is naturally amenable to product quantization (IVF PQ) and other compression schemes that dramatically reduce memory by storing compressed approximations of the vectors rather than the full floats. This makes IVF PQ the index of choice when you have hundreds of millions to billions of vectors and memory is the binding constraint. The tradeoff is a meaningful hit to recall compared to full precision HNSW.

When to choose which:
Tens of millions of vectors, memory available, incremental inserts needed becomes HNSW
Hundreds of millions to billions of vectors, memory is the constraint becomes IVF PQ
Prototyping or corpus under 100K becomes flat (brute force) is perfectly acceptable and removes approximation error entirely

The recall vs latency curve.

Neither efSearch nor nprobe is a single right answer, they define a curve. As you increase either parameter, recall rises steeply at first and then flattens (diminishing returns), while latency rises roughly linearly throughout. The skilled practitioner does not pick a default and forget about it. They sweep the parameter, measure both recall and p99 latency at each point, plot the curve, and pick the operating point that satisfies their application's SLA.

A reasonable target for most RAG applications is recall@10 ≥ 0.90 at p99 latency ≤ 50 ms for a single node deployment. Whether you can hit both simultaneously depends on your corpus size, index quality, and hardware. The only way to know is to measure.

Metadata filtering and the filtered ANN problem.

Real applications rarely want the globally nearest neighbors. They want the nearest neighbors within a constrained subset: chunks tagged with a particular document ID, date range, user ID, or permission group. This is the filtered ANN problem, and it is harder than it looks.

Post filtering (the naïve approach): run ANN search to get top K candidates, then discard any that fail the metadata predicate. This works when the filter is not very selective, if 80% of vectors pass the filter, you only need to retrieve K / 0.8 candidates to expect K survivors. But if the filter is highly selective (say, only 1% of vectors match), you would need to retrieve 100 no K candidates, which collapses back toward brute force and may still miss relevant results if your beam is not wide enough.

Pre filtering: evaluate the metadata predicate first to get a candidate set, then do ANN search only within that set. This is fast when the filtered subset is large enough to support efficient ANN (a few thousand vectors or more). When the filtered subset is tiny (hundreds of vectors), brute force over the subset is usually the right call.

Integrated filtering (what modern dedicated stores do): engines like Qdrant implement a filterable HNSW where the graph traversal itself is aware of the filter predicate and skips non matching nodes. Weaviate's ACORN algorithm uses a similar expanded neighborhood strategy. This approach avoids the over retrieval problem of post filtering and the subset size sensitivity of pre filtering, at the cost of implementation complexity. When you are choosing a vector store, the quality of its integrated filtering implementation is often more important than its peak unfiltered QPS benchmark.

The key mental model: metadata filters and ANN search interact, designing your metadata schema and choosing a store that handles filtering well are part of the same decision.

Persistence, updates, and re indexing.

Unlike a relational database table, an HNSW index is an in memory graph structure. How that graph is persisted and updated matters enormously in production.

Persistence: most dedicated stores (Qdrant, Weaviate, Milvus) write ahead log every insertion and periodically snapshot the index to disk, so a restart does not require a full rebuild. pgvector stores the index as a Postgres relation, benefiting from Postgres's WAL by default.

Incremental inserts: HNSW supports inserting new vectors without a full rebuild, the new node is wired into the existing graph. Quality degrades very slowly over time as the graph accumulates suboptimal edges from insertions; periodic re indexing (a full graph rebuild from current data) restores quality. How often you need to re index depends on your insert rate and quality requirements, for most RAG corpora that grow slowly, monthly re indexing is more than sufficient.

IVF and re indexing: IVF centroids are computed once at build time. If your corpus distribution shifts significantly (e.g., you add a whole new domain of documents), the old centroids may no longer partition the space well, and recall silently degrades. IVF corpora should be re indexed whenever the distribution changes materially.

Deletes: soft delete (mark and skip) is typical. True deletion from an HNSW graph is expensive because it requires rewiring neighbors; most engines defer physical deletion to the next compaction or re index cycle.

Sizing from thousands to billions.

These are rough orders of magnitude. Always benchmark on your actual data, dimensionality, distribution, and query patterns all shift the numbers.

The workflow (copy this).

This workflow assumes you have a working pipeline from L02 (embed + store + query) and want to move it onto a real ANN index and measure what you get.

1. Instrument your baseline.
Before touching the index, establish a ground truth. Take a sample of 500, 1000 query vectors from your workload. For each query, compute the true top 10 neighbors using brute force (exact) search. Record these as your gold set. This is your recall denominator.

2. Build an HNSW index with sensible defaults.
Use your chosen store (see Step 5 for the choice; Qdrant is used here as an example).

Upload your vectors with metadata payloads:

3. Sweep ef search and measure recall and latency.
This is the core calibration step. Sweep ef from low to high, measuring at each point.

4. Add a metadata filter and re measure.
Pick a representative filter (e.g., which matches 20% of your corpus) and repeat the sweep. Note how recall and latency change with filtering.

If recall drops significantly under the filter, increase ef, or check that the filtered subset is large enough for ANN to work (Qdrant automatically falls back to brute force when full scan threshold is exceeded, verify this is set correctly for your selectivity).

5. Pick your operating point.
Plot recall vs. ef and latency vs. ef. Choose the smallest ef that meets your recall target (e.g., ≥ 0.92) without exceeding your latency budget (e.g., p99 ≤ 50 ms). Set this as your application default.

6. Write your store choice justification paragraph (see "Produce the artifact").

Produce the artifact.

Fill in this template for your specific situation. The numbers and choices will differ; the reasoning structure should not.

Recall calibration results (sample table, replace with your measurements):

Operating point chosen: ef=128 (recall@10 = 0.95, p99 = 38 ms, within 50 ms budget)

Store choice justification paragraph (fill in for your project):
We chose store over alternative for the following reasons. Our corpus is N vectors at d dimensions, growing at roughly rate. Store was selected because reason tied to scale/ops/filtering/cost. We rejected alternative because specific tradeoff, e.g., "pgvector's recall degraded to 0.81 at our corpus size without DiskANN support" or "Pinecone's managed cost at our volume exceeded self hosting by $X/month". Our HNSW index uses M= M, efConstruction= ec, and a query time ef= ef. We index metadata fields and use pre/post/integrated filtering. We expect to re index frequency as the corpus grows.

Example filled in paragraph (fictional but realistic):
We chose Qdrant (self hosted, single node, NVMe backed) over pgvector because our corpus of 4.2 million legal document chunks at 1536 dimensions was approaching the practical recall ceiling of pgvector's HNSW at our query pattern, recall@10 was 0.84 at p99 = 45 ms, and filtered queries (by practice area) dropped to 0.71. Qdrant's filterable HNSW brought filtered recall to 0.93 at similar latency. We rejected Pinecone because the managed cost at our expected query volume would exceed the operational cost of a single Qdrant instance. Our index uses M=32, efConstruction=200, and ef=128 at query time. We re index monthly or whenever a data migration adds more than 500K new chunks.

Pitfalls.

Pitfall 1: Treating ef search as "set it and forget it."
Many teams set ef to some number during development and never revisit it. As the corpus grows, the recall vs latency curve shifts, a setting that gave recall@10 = 0.95 at 1M vectors may give 0.88 at 5M vectors with the same M, because the graph gets harder to navigate. Run your calibration sweep at each order of magnitude growth in corpus size.

Fix: Add recall measurement to your integration test suite so regressions surface automatically.

Pitfall 2: Ignoring the filtering interaction.
Teams benchmark their index on unfiltered queries, hit their recall target, and ship, then discover that filtered queries have 20% worse recall in production. Filtered ANN is a different problem from unfiltered ANN. A store that benchmarks well on raw QPS may have mediocre filtered query recall.

Fix: Always include representative filtered queries in your recall calibration. If recall drops more than 5 percentage points under filtering, investigate whether your store's filtering implementation is integrated (graph aware) or naïve (post filter). Increase ef or switch to brute force on highly selective filters.

Pitfall 3: Choosing a store based on leaderboard benchmarks that don't match your workload.
Published benchmarks usually test unfiltered search on standardized datasets (e.g., ANN Benchmarks, VectorDBBench). Your corpus may be domain specific with a different distribution, your queries may be filtered, and your hardware may be different.

Fix: Benchmark candidates on a sample of your own data and your own query patterns before committing. A few hours of testing will tell you more than any published comparison.

Pitfall 4: Storing only the vector, not the text.
You retrieve vectors at query time, but what you actually need is the chunk text to put in the prompt. If you only store vectors in the vector store and keep text elsewhere, you need a second round trip (vector store becomes get IDs becomes database becomes get text) that adds latency and failure modes.

Fix: Store the chunk text in the vector store's metadata/payload alongside the vector, or at minimum store the primary key needed to retrieve it. Most dedicated stores (Qdrant, Weaviate, Milvus) support arbitrary payload fields; use them.

Pitfall 5: Not accounting for HNSW memory requirements.
HNSW keeps the entire graph in RAM. A rough estimate: 1 million vectors at 1536 float32 dimensions ≈ 6 GB just for the raw vectors. The HNSW graph structure adds roughly 4 no M no N no 4 bytes on top, at M=16 and N=1M that is another 256 MB. At 10M vectors you need 60, 70 GB RAM plus graph overhead, which requires careful instance sizing.

Fix: Estimate your memory requirements before provisioning. For memory constrained deployments, consider IVF PQ (which compresses vectors), or vector quantization options available in engines like Qdrant (scalar quantization, binary quantization). Verify compression's recall cost on your data.

Pitfall 6: Silent recall degradation after bulk inserts.
HNSW supports incremental inserts, but each insertion wires the new node into the existing graph using neighbors available at insert time. A large bulk insert (e.g., doubling the corpus overnight) can introduce many suboptimally connected nodes, quietly degrading recall.

Fix: After any bulk data migration, run your recall calibration suite and compare against the pre migration baseline. If recall dropped more than your threshold, trigger a full re index.

Pitfall 7: Choosing a dedicated engine before you need it.
Teams reach for Qdrant or Weaviate on day one when their corpus is 50K vectors and a Postgres instance already exists. This adds operational complexity (another service to run, monitor, back up) that is not yet justified.

Fix: Start with pgvector if you already run Postgres and your corpus is under a few million vectors. The migration path to a dedicated store is straightforward when you hit its limits, and you will know when you hit them because your recall calibration will tell you.

Terms used.

ANN (Approximate Nearest Neighbor search), A class of algorithms that trade a small, bounded probability of missing the true nearest neighbors for dramatically reduced query time compared to exact search.

Recall@K, The fraction of the true top K nearest neighbors that an ANN search actually returns. Recall@10 = 0.95 means 9, 10 of the true top 10 are returned on average. The standard quality metric for ANN indexes.

HNSW (Hierarchical Navigable Small World), A graph based ANN index that organizes vectors into a multi layer proximity graph, enabling logarithmic time greedy search. The dominant index choice for in memory ANN in 2025, 2026.

M, HNSW build time parameter. The maximum number of bidirectional edges each node maintains. Controls graph connectivity, memory usage, and build time. Does not affect query latency directly.

efConstruction, HNSW build time parameter. The candidate list size used while inserting each node. Higher values produce better quality graphs at the cost of longer build time.

ef / efSearch / ef search, HNSW query time parameter. The candidate list size maintained during the bottom layer beam search. The primary recall/latency lever at query time; adjustable without rebuilding the index.

IVF (Inverted File Index), A partition based ANN index that clusters vectors into nlist coarse cells and searches only nprobe of them at query time. Memory efficient with compression (IVF PQ); a natural fit for very large corpora.

nlist, IVF build time parameter. Number of clusters. Controls partitioning granularity.

nprobe, IVF query time parameter. Number of clusters to probe at query time. The recall/latency lever, analogous to efSearch in HNSW.

IVF PQ (IVF with Product Quantization), A variant of IVF that compresses stored vectors using product quantization, dramatically reducing memory at the cost of some recall. Standard choice for billion scale corpora.

Filtered ANN, Nearest neighbor search restricted to a subset of vectors that satisfy a metadata predicate. Harder than unfiltered ANN because naïve strategies either over retrieve or under recall on selective filters.

Post filtering, Filter ANN results after retrieval. Simple but degrades badly on highly selective predicates.

Pre filtering, Identify matching vectors by metadata, then search that subset. Efficient when the subset is large; degrades when it is tiny.

Integrated filtering, Graph aware filtering where the ANN traversal itself skips non matching nodes. Implemented by engines like Qdrant (filterable HNSW) and Weaviate (ACORN). The most robust approach.

pgvector, A Postgres extension that adds a vector column type, cosine/dot/L2 distance operators, and both HNSW and IVFFlat indexes. The low friction first choice when you already run Postgres and your corpus is under roughly 10M vectors.

Qdrant, A Rust built, open source dedicated vector store known for high throughput, strong filterable HNSW, and flexible deployment (self host or managed cloud). Benchmarks among the fastest for filtered and unfiltered QPS at mid scale.

Weaviate, An open source vector store with built in embedding modules (raw text in, vectors out), strong hybrid search, and multi tenant support. Uses ACORN for filtered ANN.

Milvus, A distributed, open source vector store designed for very large corpora. Supports HNSW, IVF, DiskANN, and GPU indexes. Suited for hundred million to billion vector workloads.

Pinecone, A fully managed, serverless vector store. Fastest time to production; no infrastructure to operate. Cost grows with scale, making self hosted alternatives economically attractive at large volumes. Check current pricing at their site.

Full scan threshold, A store level setting (present in Qdrant and others) that triggers automatic fallback to brute force search when the filtered subset is smaller than a configured number of vectors. Prevents recall collapse on highly selective filters.

Re indexing, Rebuilding the ANN index from scratch using all current data. Restores graph quality after large bulk inserts or corpus distribution shifts. For HNSW, typically scheduled periodically (e.g., monthly); for IVF, triggered by distribution changes.

Scalar / Binary Quantization, Compression techniques that reduce per vector memory by storing quantized approximations (e.g., 8 bit integers or single bits) instead of 32 bit floats. Supported by Qdrant and others as an alternative to IVF PQ. Trades some recall for major memory reduction.

Going deeper.

What to study next:
ANN Benchmarks (ann benchmarks.com), the canonical open benchmark for ANN algorithms; study the recall vs queries per second pareto curves for HNSW, IVF, and their variants on different datasets. This concretizes the abstract tradeoffs.
Qdrant documentation on filtering, their filterable HNSW writeup explains the integrated approach in implementation detail. Read it alongside the ACORN paper (Weaviate) for two perspectives on the same problem.
pgvector changelog and DiskANN, pgvector v0.8.0 (released late 2024) added performance improvements for HNSW and IVFFlat query planning. Keep an eye on DiskANN support (available in the pgvector ecosystem as of early 2026) for disk resident search at larger scales without leaving Postgres.
Product quantization, if you are approaching a corpus where memory becomes the binding constraint, understand PQ before you need it. The FAISS documentation and the original Jégou et al. (2011) paper are the canonical references.
VectorDBBench, a more recent, more workload realistic benchmark than ANN Benchmarks; run it yourself on your hardware with your own vectors.

Bridge to Lesson 6 (Hybrid Retrieval and Reranking):

You now know how to retrieve the nearest vectors quickly and accurately. But "nearest in embedding space" is not the same as "most relevant to the user." Some relevant chunks use precise terminology that embeddings smear into nearby but not identical vectors; others rank highly on semantics but turn out to be generic. Lesson 6 addresses this directly: you will add BM25 lexical retrieval alongside your ANN retrieval (capturing the exact term matches your vectors miss), merge the two result sets, and then run a cross encoder reranker to re score the combined candidate pool with far higher precision than either retriever achieves alone, measuring the precision lift and its latency cost explicitly.


Part 10. Hybrid Retrieval And Reranking.

Hybrid Retrieval and Reranking: Two Stage Precision.
Dense alone leaves money on the table: BM25 catches what semantics miss, and a cross encoder reranker scores candidates far more accurately than the first pass retriever, combining them is now the production standard.

Tier: Intermediate Lesson handle: Upgrade retrieval to hybrid (dense + BM25 fused with RRF), add a cross encoder reranker, measure the precision lift and its latency cost.

Intuition.

Imagine you are trying to find one specific memo in a company archive of 50,000 documents. You have two librarians.

Librarian A, the semanticist. She reads for meaning. Ask her for documents about "headcount reduction" and she returns everything about layoffs, downsizing, restructuring, workforce optimization, great. But if you ask for "the Q3 memo with SKU 4471 budget figures," she shrugs. She has never memorized part numbers. She works by feeling, not by exact recall.

Librarian B, the keyword hunter. He has a card catalog sorted by exact term frequency. He will find every document that literally contains "SKU 4471" in milliseconds. But ask him something vague like "documents about our strategy for growing in Asia," and he is lost, there is no single exact phrase to index.

The answer is obvious: send both librarians, merge their lists, and then have a third person, an expert reviewer, skim the merged shortlist and sort it by true relevance to your actual need.

That is hybrid retrieval with reranking. Librarian A is your dense retriever (bi encoder + vector index). Librarian B is BM25 (sparse inverted index). The expert reviewer is the cross encoder reranker. You retrieve a wide net of N candidates cheaply, then rerank down to a precise K expensively.

This two stage architecture is now the production baseline. Recent benchmarks consistently show it outperforming either retriever alone, and the precision lift, typically 5 15 NDCG points on general corpora, more on lexically hard domains, is large enough to be the difference between a RAG system that fabricates and one that cites accurately.

What's actually happening.

Why dense retrieval alone misses things.

A bi encoder converts a query and a document into fixed length vectors independently, then measures cosine similarity at query time. The vectors encode semantic neighborhood, words and phrases that mean similar things cluster near each other in vector space.

This is powerful, but it creates two classes of failures:
Exact term misses. If the query contains a specific identifier, a model number, a person's name, a ticker symbol, a medical code like "ICD 10 E11.65", the embedding of that string might land near semantically related terms but not near the exact document that contains that string verbatim. The embedding model smears meaning; it cannot guarantee retrieval of exact token matches.
Out of distribution vocabulary. Domain specific jargon, newly coined acronyms, or rare technical terms may not appear meaningfully in the embedding model's training data. Their vectors will be unreliable, and documents that use them will not be returned.

Why BM25 is still relevant.

BM25 (Best Match 25) is a classic sparse retrieval function from the 1990s that scores documents based on term frequency (TF) and inverse document frequency (IDF), with length normalization. It answers a simple question: "How many times do the query terms appear in this document, weighted by how rare they are across the whole corpus?"

BM25 has no understanding of meaning, it cannot know that "car" and "automobile" are related. But it is extremely fast (an inverted index lookup), and for queries containing rare or exact tokens, it often outperforms embedding based retrieval, including, notably, strong commercial models like on financial or legal documents where domain specific terminology is dense. In 2026 research benchmarks, BM25 outperforms dense retrieval with top tier commercial embeddings on most metrics when the corpus is terminology heavy.

Hybrid search: fusing two ranked lists.

The core problem with combining BM25 and dense retrieval is that their scores are incomparable. BM25 returns a float based on term statistics; the dense retriever returns a cosine similarity bounded between 1 and 1 (or 0 and 1 with normalized embeddings). You cannot just add them.

Reciprocal Rank Fusion (RRF) solves this elegantly by ignoring raw scores entirely and working only on ranks.

For each document d, across m retrieval systems:

where is the position of document d in retrieval system i's result list (1 indexed), and k is a smoothing constant (conventionally 60, though this is tunable).

If a document appears at rank 1 in BM25 and rank 3 in dense, its score is. If it does not appear in a list at all, it contributes 0 from that system. Documents that rank highly in both retrievers get the highest fused scores, RRF rewards agreement.

The value of is chosen to dampen the effect of top ranks relative to lower ranks. A smaller k amplifies rank differences; a larger k makes the function flatter. The original RRF paper (Cormack et al., 2009) showed the formula is remarkably robust to k value, which is why it dominates in practice, no calibration needed.

Elasticsearch ships a native rrf retriever, OpenSearch supports RRF in its hybrid pipeline, Weaviate uses it as the default fusion for hybrid queries, and Qdrant, Pinecone, and most production vector stores either natively support it or make it easy to implement client side.

Two retrievers run in parallel, RRF fuses their ranked lists on rank alone, then the cross encoder re scores the fused candidates for a precise final ranking.

The cross encoder reranker.

After hybrid retrieval you have N candidates (typically 20 100). Now you rerank them with a cross encoder.

Unlike a bi encoder, a cross encoder concatenates the query and candidate document together and passes both through a single transformer forward pass:

Because the model sees both texts simultaneously, it can attend to fine grained token level interactions, it can notice when a query term appears in a specific syntactic context in the document, or when a document superficially matches the query's vocabulary but actually answers a different question. This joint scoring is fundamentally more powerful than comparing independently computed embeddings.

The cost: you cannot precompute anything. Every (query, document) pair requires a fresh forward pass at inference time. For a corpus of millions of documents this is completely impractical as a first stage retriever. But for re scoring 50 candidates? It typically adds 50 200 ms on CPU or under 50 ms on GPU, acceptable for most applications.

The retrieval quality gain is substantial. A typical production pipeline sees NDCG@10 improve by 5 15 points over dense only retrieval, and on lexically hard datasets like legal, medical, or financial corpora, improvements of 20+ points have been documented.

Popular reranker options (verify current availability in docs).

Open source cross encoders, multilingual, strong on English, widely used as a default, good multilingual coverage, competitive on BEIR benchmarks
All accessible via or the rerankers unified package

API based rerankers:
Cohere Rerank 3 / Rerank 3 Nimble, production grade, "Nimble" optimized for latency. Pricing per API call; check current Cohere docs.
Jina Reranker API, REST endpoint, competitive performance

Lightweight CPU options:
FlashRank, optimized for sub 20 ms CPU reranking of 50 candidates, low dependency footprint

The rerankers Python package (AnswerDotAI) provides a unified API across all of the above and is worth considering to avoid lock in.

Query transformations: feeding better inputs to the retriever.

Even the best two stage pipeline is limited by what the retriever actually receives. Query transformation techniques improve the input before retrieval:

Query rewriting. Pass the raw user question to an LLM with a prompt like: "Rewrite this question to be more specific and suitable for document retrieval." This is especially useful when users write conversational or ambiguous queries.

Query expansion. Add related terms or synonyms to the query before BM25 indexing, "cardiovascular disease OR heart disease OR CVD" broadens keyword coverage.

Multi query. Generate several distinct reframings of the original question (e.g., three different ways to ask it), run retrieval for each, deduplicate, and fuse the union. This reduces the risk of missing relevant documents that are phrased in a way the original query does not cover. LangChain's MultiQueryRetriever is a ready made implementation.

HyDE (Hypothetical Document Embeddings). Ask an LLM to write a hypothetical answer to the query, even a plausible but invented one, then embed that answer and use it as the retrieval vector instead of the query. The intuition is that an answer document lives in a different embedding neighborhood than a question, and you want to retrieve other answer shaped documents. HyDE works well when the query is short and question like, but can introduce "knowledge leakage", the LLM recalls training data and confuses it with retrieval, so use it where you trust the query type.

These techniques compose. A production pipeline might rewrite the query once, then run multi query with three variants across both BM25 and dense, then RRF the union, then rerank.

The workflow (copy this).

This is a concrete end to end procedure. Adapt to your stack as needed.

Prerequisites: You completed L05 (vector store + ANN index). You have a corpus chunked and embedded. You have an eval set with queries and relevant document labels (from L08 prep work, borrow a small sample now, even 20 30 labeled queries is enough to see signal).

Step 1, Baseline: measure dense only retrieval.

Before touching anything, record your current retrieval quality. Run your eval queries against the existing dense only index. Compute:
Recall@N, of the N documents you retrieve, what fraction are in the ground truth relevant set?
Precision@K, of the top K results you return to the LLM, what fraction are relevant?
MRR (Mean Reciprocal Rank), average of 1/rank for the first correct result
NDCG@K, normalized discounted cumulative gain, the standard IR metric

Record latency per query (wall clock). These are your control numbers.

Step 2, Add a BM25 index over your chunks.

If you are using Elasticsearch or OpenSearch, your text is likely already BM25 indexed, just enable the hybrid query. If you are using a pure vector store, you need a parallel BM25 index:

For production, prefer a proper search engine (Elasticsearch, OpenSearch, Typesense, or your vector store's built in BM25 if it has one) over an in memory BM25, it handles tokenization, stopwords, and stemming more carefully.

Step 3, Implement RRF fusion.

Step 4, Add the cross encoder reranker.

Or using the unified rerankers package:

Step 5, Measure the lift.

Re run your eval set through the full hybrid + reranked pipeline. Record the same metrics (Precision@K, Recall@N, NDCG@K, MRR) and compare to baseline. Also record:
Total latency per query: BM25 lookup + dense lookup + RRF + reranker forward passes
Latency breakdown: what fraction of total latency does the reranker consume?

Build a small table:

Step 6, Tune N and K against your latency budget.

N is how many candidates you retrieve (and pass to the reranker). K is how many you forward to the LLM context. The reranker's cost scales linearly with N.

Run a sweep: N ∈ 20, 50, 100 no K ∈ 5, 10, 20. Plot NDCG@K vs. latency. Find the N that captures most of the recall gain without blowing your budget. For most applications, N=50 and K=10 is the sweet spot, but your corpus and reranker hardware will determine the curve.

Produce the artifact.

Fill in this template for your system. This is your deliverable.

Pitfalls.

Pitfall 1: Using raw scores instead of ranks for fusion.
BM25 scores and cosine similarity scores live on completely different scales. If you try to add them directly, even after min max normalization, you will find that one retriever dominates on queries where it is confident, drowning out the other. RRF sidesteps this entirely by discarding raw scores. Use ranks.

Pitfall 2: Setting N too small before reranking.
The reranker can only promote documents that the first stage retrieved. If the relevant document is not in your N candidates, no amount of reranking rescues it. A common mistake is setting N=10 (the same as K) and then reranking, you have not given the reranker any room to reorder. Start with N at least 3 5 no your K. For critical applications, N=50 100 for K=5 10 is reasonable.

Pitfall 3: Forgetting to deduplicate before reranking.
Multi query expansion can return the same document multiple times (once per query variant). If you feed duplicates to the reranker, you waste forward passes and may accidentally promote a document by its count rather than its quality. Deduplicate by document ID before calling the reranker.

Pitfall 4: Evaluating only end to end answer quality.
If you run your test suite against the final generated answer, a regression in retrieval can be masked by the LLM's ability to improvise. Always measure retrieval metrics (Recall@N, NDCG@K) separately, on labeled queries, before drawing conclusions about your pipeline. A bad retrieval number that coincides with a decent answer score means the model is starting to hallucinate.

Pitfall 5: Applying HyDE blindly.
HyDE generates a hypothetical answer using your LLM. If your LLM's training data overlaps with your corpus topic, it may generate a confident answer from memory, and then retrieve documents that match that hallucinated answer rather than the user's actual intent. HyDE works best for question to document bridging in knowledge domains where the LLM's training data is not a confound. If you are RAG ing over proprietary internal documents the model has never seen, HyDE is safer.

Pitfall 6: Treating the reranker as free.
A cross encoder reranker scales linearly with N and with average document length. On CPU with N=50, latency is typically 100 300 ms per query. This is usually fine for a chat interface with a human reading the result, but it blows through latency budgets for high throughput batch pipelines. For those cases, consider FlashRank, a lighter API reranker, or reducing N aggressively. Always benchmark on your actual hardware.

Pitfall 7: Over relying on the default k=60 in RRF.
k=60 is a well validated default, but it encodes an assumption: that the top ranked results from each retriever are roughly equally trustworthy. If you have one retriever that is dramatically stronger on your corpus, or if you want to weight sparse vs. dense differently, you can use weighted RRF, multiply each term by a weight w i before summing, or switch to a learned linear combiner. Measure first; the default is usually fine.

Pitfall 8: Chunking mismatch between BM25 and dense indexes.
If you have already done chunking experiments (L03) and your chunks use semantic or structural splitting, make sure the BM25 index is built on the same chunks as the dense index. It sounds obvious but is easy to get wrong when you are adding BM25 to an existing pipeline, the two indexes must cover the exact same document units or your ID based fusion will produce incorrect results.

Terms used.

BM25 (Best Match 25), A classic sparse retrieval function that scores documents by term frequency, inverse document frequency, and document length normalization. Does not require embeddings; operates on an inverted index of exact tokens.

Sparse retrieval, Retrieval based on explicit token level matching (term frequency, IDF). The representation is "sparse" because most tokens in the vocabulary have zero weight for any given document.

Dense retrieval, Retrieval based on vector embeddings of query and document, computed by a neural encoder. Captures semantic similarity but may miss exact token matches.

Hybrid search, Combining sparse and dense retrieval results for a single query, then fusing the ranked lists before returning results.

Reciprocal Rank Fusion (RRF), A rank aggregation algorithm that fuses multiple result lists by summing for each document across all lists, where k is a smoothing constant (conventionally 60). Works on ranks, not raw scores.

Bi encoder, A neural architecture that encodes query and document independently into embeddings. Enables precomputing document embeddings; fast at retrieval time. Used in the first stage retriever.

Cross encoder, A neural architecture that takes a (query, document) pair as joint input and outputs a single relevance score. Much more accurate than a bi encoder at scoring relevance, but cannot precompute and must run a forward pass per candidate at query time.

Reranker, A second stage model (typically a cross encoder) that re scores and reorders a shortlist of retrieved candidates. Applied after first stage retrieval to improve precision.

Two stage retrieval, The pattern of using a fast first stage retriever to collect N candidates, then a slow but precise second stage reranker to select K from those N.

N (candidates), The number of documents retrieved in the first stage and passed to the reranker.

K (top K), The number of documents forwarded to the LLM's context window after reranking.

Recall@N, Fraction of ground truth relevant documents that appear in the top N retrieved results. Measures first stage retrieval coverage.

Precision@K, Fraction of the top K returned documents that are actually relevant. Measures final output quality.

NDCG@K, Normalized Discounted Cumulative Gain at K. The standard IR metric; penalizes relevant documents appearing later in the ranked list.

MRR (Mean Reciprocal Rank), Average of 1/(rank of first correct result) across queries. Sensitive to whether the top answer is correct.

Query rewriting, Using an LLM to rephrase a user query into a form more suitable for document retrieval before sending it to the retriever.

Multi query expansion, Generating multiple distinct versions of a query, running retrieval for each, and taking the union (with deduplication) before reranking.

HyDE (Hypothetical Document Embeddings), Generating a hypothetical answer to the query with an LLM, embedding that answer, and using its embedding as the retrieval vector to bridge the query document space gap.

IDF (Inverse Document Frequency), A weight that increases for terms that appear in few documents; rewards rare, distinctive terms in BM25 scoring.

Inverted index, A data structure that maps each token to the list of documents containing it. The backbone of BM25 and all sparse retrieval.

FlashRank, A lightweight Python library for fast CPU based reranking, designed for low latency environments.

Going deeper.

Measure before you optimize. The biggest mistake at this stage is adding complexity without measuring. Implement the baseline measurement from Step 1 before touching anything else. Many pipelines show that most of the precision improvement comes from hybrid fusion alone, and the reranker is additive, others show the opposite. Your corpus decides.

SPLADE as an alternative to BM25. SPLADE (Sparse Lexical and Expansion Model) is a learned sparse retrieval model that produces dense like semantic generalization but in a sparse, inverted index compatible format. It closes much of the gap between BM25 and dense retrieval while remaining compatible with standard IR infrastructure. Worth benchmarking if BM25 is your bottleneck.

ColBERT and late interaction. ColBERT is a retrieval model that stores per token embeddings (rather than a single CLS vector) and computes relevance via a MaxSim operation. It achieves cross encoder level quality at closer to bi encoder speed by deferring interaction to index time. Relevant if your reranker latency is unacceptable.

Contextual chunk enrichment. If you completed L03 (chunking), you may already be prepending LLM generated context to chunks. This boosts BM25 specifically by adding semantically rich prose that contains terms a short chunk might otherwise lack.

The next rung (L07), Prompt Construction, Grounding, and Citations, assumes you now have a high quality top K from your hybrid + reranked pipeline. The problem shifts from which documents to retrieve to how to assemble them into a prompt that keeps the LLM grounded, respects a token budget, and produces answers a reader can trace back to sources. Retrieval quality is the ceiling; prompt construction is where you decide how much of that ceiling you actually reach.


Part 11. Prompt Construction Grounding Citations.

Prompt Construction, Grounding, and Citations.
The last mile of RAG: Retrieving the right chunks is wasted if the prompt buries or misuses them, placement, budget, and instructions decide whether the model stays grounded.

Tier: Advanced Lesson handle: Engineer a context assembly + prompt layer that orders chunks deliberately, fits a token budget, forces answers to cite their source chunks, and abstains when evidence is missing. Demonstrate it producing a grounded, cited answer AND correctly refusing on an out of corpus question.

Intuition.

Imagine a law clerk preparing a brief for a judge. The clerk has retrieved fifteen relevant case files from the archive (that was L05 and L06's job). Now comes a different problem: the judge only has two hours to read, and the stack of files is thick. If the most important precedent is buried on page nine, the judge may rule from memory instead of evidence. If the brief gives no footnotes, no one can verify the argument. If the clerk says nothing when a question has no supporting case law, the judge may invent one.

Your RAG prompt layer is that clerk. Its job is not to find evidence, retrieval already did that. Its job is to:
Order the stack so the best evidence is where the judge actually looks.
Trim the stack so it fits in the two hour read window.
Annotate every claim with a footnote to a specific file.
Say "no supporting case law" rather than guessing.

Get any one of those four wrong and the retrieved evidence is wasted, or worse, the answer looks authoritative while being wrong.

What's actually happening.

The token budget is a hard constraint, not a guideline.

A language model processes a fixed length context window. As of mid 2026, frontier models advertise very large windows (100k, 1M tokens), but three practical facts cut that number down:
Cost scales with input tokens. Stuffing 200k tokens into every query is economically non trivial at production volume.
Latency scales with input tokens. Time to first token rises with prompt length regardless of model.
Long context ≠ perfect recall. Even with a large window, models do not attend uniformly to all positions. Check current provider documentation for exact window sizes and pricing, they change frequently.

The result: you almost always want a prompt that is smaller than the maximum possible, and you need an explicit strategy to decide what goes in and what does not.

The lost in the middle effect.

Research published by Liu et al. (2023) and confirmed by subsequent work identified a systematic attention bias: LLMs show a U shaped performance curve over context position. Relevant content placed at the very beginning or very end of the context is recalled more reliably than content buried in the middle. This effect has been partially mitigated by improvements in positional encoding and training, but it has not been eliminated, as of 2026 it remains a practical concern for prompts with more than a handful of retrieved chunks.

The practical implication: do not place your most important chunk in the middle of a long context block. Place high confidence, high relevance chunks at the start or the end. Reserve the middle for supporting, lower confidence evidence.

Parametric vs. contextual knowledge.

A language model has two sources of knowledge available during generation:
Parametric knowledge: facts baked into model weights during training. Always present, cannot be audited, subject to hallucination and cutoff.
Contextual knowledge: text supplied in the current prompt. Inspectable, traceable, overridable.

A RAG prompt's job is to make contextual knowledge dominate. This requires explicit instruction, models do not automatically prefer the context. Without clear directives, a model will blend parametric and contextual knowledge freely, making it impossible to verify which source drove any given claim.

Citations as a structural contract.

A citation is not decoration. It is a structural promise: "this claim can be traced back to this specific chunk of text." Enforcing citations serves three functions:
Auditability: a human or automated checker can verify the claim against the source.
Hallucination pressure: the model has to find supporting text before making a claim. If it cannot, citation enforcement gives it a graceful exit ("I don't have evidence for that").
User trust: readers can click through to the source document and form their own judgment.

Abstention vs. fabrication.

When retrieved chunks do not cover the question, the model faces a fork: fabricate an answer from parametric memory, or abstain. Fabrication is the default behavior without instruction. Abstention must be explicitly licensed and even rewarded via prompt design. The risk runs in both directions, models can also over abstain, refusing to answer questions that the context does support. Calibrating abstention is an active area of research; your prompt instructions are the primary knob.

Provider specific grounding affordances.

Some providers have built citation infrastructure directly into their APIs. Anthropic's Citations API (released January 2025, generally available) accepts documents in a structured format and returns responses where Claude automatically links generated text back to the specific source sentences it used. Rather than parsing free text footnotes from the model's output, you receive structured citation objects. This does not eliminate the need for good prompt instructions, but it offloads the extraction and format enforcement step. Other providers have analogous features under various names, check current documentation.

The workflow (copy this).

This is the standard context assembly + prompt construction procedure. Execute it in order for every query.

Step 1, Receive reranked chunks
Take the output of your retrieval + reranking stage (L06): an ordered list of tuples, most relevant first. Do not re sort here; the reranker already did that.

Step 2, Set your token budget
Define a hard limit for the context block, for example:

This is your available space for chunk text. Adjust the answer buffer for your use case, long form answers need more headroom.

Step 3, Pack chunks greedily
Walk the reranked list from most relevant to least. For each chunk, count its tokens. If it fits in the remaining budget, include it. Stop when the budget is exhausted. This greedy packing preserves relevance rank while respecting the budget.

Note: do not skip a large chunk and try the next smaller one. That scrambles relevance rank, putting lower confidence evidence above higher confidence evidence. Accept the cutoff where the budget runs out.

Step 4, Assign citation identifiers
Number each packed chunk sequentially (.). Store a mapping from number to for post processing. These numbers are what the model will use in its answer.

Step 5, Order for lost in the middle mitigation
If you have N chunks, the default greedy pack already puts the most relevant first (position 1). That is correct, it lands in the high attention zone at the start of the context. If you want to exploit the end of context bias too, place the second most important chunk last:

This is a secondary optimization. Apply it only if your eval data shows it helps on your specific model and query distribution.

Step 6, Deduplicate before formatting
Before writing the context block, check for near duplicate chunks (same source document, overlapping text windows). Deduplication prevents the model from citing the same information twice under different numbers, which inflates apparent evidence without adding information. A simple approach: hash each chunk and drop exact duplicates; use character level n gram overlap for near duplicates.

Step 7, Format the context block
Use a consistent, unambiguous structure. XML tags work reliably with models trained on structured input:

The title and doc id attributes give the model metadata it can include in citations without you needing to repeat them in the chunk text.

Step 8, Write the system prompt
This is where grounding discipline lives. Be explicit and complete:

Step 9, Assemble the full prompt

The query goes at the end. This is standard for instruction following models and places the question in the high attention end of context zone.

Step 10, Post process the output
Parse citation markers  from the model's response. For each marker, look up the source mapping from Step 4 and attach the actual source metadata (title, URL, page number, doc id) to the answer. This is where you build the footnote block or the "References" section that users see.

The call sequence behind query rag: pack, format, generate, then resolve citation markers back to real source metadata.

Produce the artifact.

Below is a minimal but complete implementation. It demonstrates a grounded, cited answer and a correct abstention. Fill in your retriever and tokenizer; the prompt layer is ready to use.

Expected output, Test 1:

Expected output, Test 2:

Using Anthropic's Citations API (alternative approach).

If you are on the Anthropic API, you can use the native Citations feature instead of parsing citation markers from free text. The API accepts documents in a structured format and returns citation objects that link generated text spans directly to source sentence spans. This is more robust than regex parsing and handles edge cases like partial quotes. See the Anthropic Citations API documentation for the current request format, the interface is stable but details evolve.

The trade off: Citations API ties you to Anthropic's implementation. The manual approach above is provider agnostic. For most production systems on Anthropic, the native API is preferable.

Pitfalls.

Pitfall 1: Dumping all chunks without a budget
Symptom: you send every retrieved chunk and wonder why the answer quality degrades at scale.
Fix: enforce a token budget at assembly time. Greedy pack in relevance order and stop at the limit. Never send "as many chunks as fit" without measuring, measure explicitly.

Pitfall 2: Sorting chunks by relevance score in the final prompt
Symptom: you pass chunks to the model ordered by cosine similarity, and coherence suffers when chunks from the same document appear non sequentially.
Fix: pack in relevance order (to decide which chunks to include), but within chunks from the same source document, restore their original document order. The reader, model or human, processes narrative text better in its original sequence.

Pitfall 3: No explicit instruction to abstain
Symptom: the model answers questions that have no supporting evidence by drawing on parametric knowledge.
Fix: add a concrete abstention instruction and an exact phrase the model should use. Make the phrase distinctive enough to detect programmatically so downstream systems can route "I don't know" responses to a fallback path (escalation, human review, etc.).

Pitfall 4: Underspecified citation format
Symptom: the model sometimes writes, sometimes, sometimes, and your post processing regex misses half of them.
Fix: show one concrete example of the expected format in the system prompt. Models follow examples more reliably than abstract rules.

Pitfall 5: Ignoring conflicting sources
Symptom: two chunks assert different values for the same fact (for example, two earnings report versions with different revenue figures). The model picks one silently.
Fix: instruct the model to surface conflicts explicitly. Add a rule: "If two sources disagree on a fact, state both and note the conflict." In your knowledge base, label documents by version or date so the model has metadata to reason over.

Pitfall 6: Citation without verification
Symptom: the model outputs for a claim, but Source 3 does not actually say what the claim asserts. The citation is present but wrong.
Fix: this is the grounding failure problem addressed in L09. At the prompt level, you can partially mitigate it by instructing the model to quote briefly from the source alongside the citation: Short inline quotes are harder to fabricate than bare citation markers.

Pitfall 7: Putting the query in the middle of the context block
Symptom: you sandwich the user question between chunks, and the model loses track of what it is actually answering.
Fix: always put the query last (or first, for some model families, test this). The standard pattern for instruction following models is system becomes sources becomes query.

Pitfall 8: Not deduplicating chunks
Symptom: overlapping text windows from the same document appear as two separate "sources," and the model cites both as independent evidence for the same claim, inflating apparent support.
Fix: hash deduplicate exact chunks before packing. For near duplicates (high character n gram overlap), keep only the longer or more contextually complete one.

Pitfall 9: Over abstention from overly strict instructions
Symptom: the model refuses to answer questions that the sources clearly support, citing lack of evidence.
Fix: calibrate the abstention instruction with examples of what counts as sufficient evidence. "Answer if you can derive the answer from the sources, even if the sources don't use the exact words in the question" is often more useful than "Answer only if the sources directly state the answer."

Terms used.

Token budget: The maximum number of tokens allocated to the retrieved context block within a prompt, computed by subtracting system prompt, query, answer buffer, and formatting overhead from the model's total context window.

Lost in the middle effect: The empirically observed tendency of language models to attend more reliably to content at the beginning and end of the context than to content in the middle, producing a U shaped recall curve over context position.

Parametric knowledge: Facts encoded in a model's weights during training. Present at all times, not auditable from the prompt, and subject to the model's training cutoff and hallucination tendencies.

Contextual knowledge: Text provided in the current prompt. Inspectable and overridable, and the intended source of truth in a grounded RAG system.

Grounded answer: An answer where every factual claim traces back to a specific piece of supplied context, as opposed to parametric memory.

Citation: An inline or footnoted reference that links a claim in the model's output to the specific source chunk that supports it.

Abstention: A model response that explicitly declines to answer because the supplied context does not contain sufficient evidence, rather than fabricating an answer from parametric knowledge.

Greedy packing: A strategy for filling the context budget by iterating chunks in relevance order and including each one if it fits, stopping when the budget is exhausted.

Context assembly pipeline: The sequence of steps, budget calculation, greedy packing, deduplication, ordering, formatting, that transforms a list of retrieved chunks into a well formed prompt context block.

Citation API: A provider level feature (e.g., Anthropic's Citations API) that handles citation extraction and formatting natively, returning structured citation objects rather than requiring the consumer to parse citation markers from free text.

Over abstention: A failure mode where a model declines to answer questions that the context does in fact support, often caused by overly strict abstention instructions.

Conflicting sources: Two or more retrieved chunks that assert different or contradictory values for the same fact, requiring explicit handling in the prompt and in the model's output.

Going deeper.

What to study next:
Lost in the middle paper (Liu et al., 2023): the original empirical study. Read it to understand the experimental methodology, not just the headline result, the setup reveals how to design your own positional sensitivity tests.
Anthropic Citations API documentation: if you are on Claude, this is worth integrating. It handles the structural contract between generation and sources more robustly than DIY regex parsing.
"Calibrating Positional Attention Bias Improves Long Context Utilization" (2024): a follow up showing that the U curve can be shifted with calibration, useful context for understanding how much the placement heuristics matter on newer model generations.
FaithfulRAG and ALCE: academic systems that treat citation as a first class optimization target rather than a post hoc formatting step. Good for understanding what the ceiling looks like.
Prompt injection and adversarial context: retrieved chunks can contain attacker controlled text that attempts to override your system prompt instructions. This is out of scope for L07 but directly relevant to the grounding problem, understand it before deploying a public facing RAG system.

Bridge to L08, Evaluation:
You now have a prompt layer that produces grounded, cited answers and abstains when evidence is missing. The next question is: how do you know it is working? Measuring retrieval quality and answer quality are distinct problems, and attributing failures to the right layer, bad retrieval versus a bad prompt layer, requires a disciplined eval harness. That is the subject of L08.


Part 12. Evaluation Retrieval And Answer Quality.

Evaluation: Measuring Retrieval and Answer Quality.
You can't improve what you can't measure: the central skill is attributing failures to the right layer, bad retrieval versus bad generation.

Tier: Advanced Lesson handle: Build a golden eval set for your corpus and stand up an automated evaluation that scores BOTH retrieval (recall@k) and generation (faithfulness, answer relevance, context precision/recall) via an LLM judge. Use it to localize one concrete failure to a specific stage, then show the metric move after you fix that stage.

Intuition.

Imagine you run a hospital's diagnostic lab. Patients come in with symptoms; technicians collect samples; analysts run tests; doctors issue verdicts. If diagnoses are wrong, the failure could be anywhere: the sample was collected badly (wrong tissue, wrong time), the lab ran the wrong assay, or the doctor misread a perfectly good result. Blaming "the lab" as one unit tells you nothing actionable. You need to audit each stage separately, with its own quality metric, before you can fix anything.

A RAG system has exactly the same structure. When a user gets a bad answer, the failure is in one of two places:
Retrieval: the right chunks were never surfaced, the model had nothing good to work with.
Generation: the right chunks were retrieved, but the model hallucinated, ignored them, or answered the wrong question anyway.

These two failure modes require completely different fixes. A retrieval miss is fixed by tuning your embeddings, chunking strategy, or hybrid search setup (topics from earlier lessons). A generation failure is fixed in your prompt layer, better grounding instructions, citation forcing, or abstention logic (topics from L07 and L09). If you collapse both into one overall "answer quality" score, you will chase the wrong fix every time.

The eval harness you build in this lesson is the instrument that separates the two. Every metric you wire up answers one precise question about one precise stage. The deliverable, a scored table pinpointing which stage is the bottleneck, is what turns "the system feels off" into "retrieval recall@5 is 0.52; that's the problem."

What's actually happening.

The two metric families.

Every RAG metric belongs to one of two families, and knowing which is which prevents a lot of confusion.

Retrieval metrics ask: did the retriever surface the chunks that contain the answer? They require a ground truth, you must know, for each query, which chunks should have been retrieved. They measure the retriever in isolation, independent of what the generator does with the results.

Generation metrics ask: given what was retrieved, did the model produce a faithful, relevant, complete answer? Some of these require a reference answer (ground truth); others are reference free and instead ask an LLM judge to evaluate the response against the retrieved context alone. Reference free metrics are cheaper to collect but measure a softer signal.

Retrieval metrics, precisely defined.

Recall@k, the fraction of relevant chunks that appear somewhere in the top k retrieved results. If a query has 3 relevant chunks in your corpus and you retrieve 2 of them in the top 10, recall@10 = 2/3 ≈ 0.67. This is almost always the primary retrieval metric: a miss here means the generator never had a chance.

Precision@k, the fraction of the top k retrieved chunks that are actually relevant. High precision means you are not burying the good stuff in noise. Precision and recall trade off: wider k improves recall but hurts precision.

Hit rate (also called recall@k in some tooling, confusingly), a binary version: did any relevant chunk appear in the top k? Useful for question answering tasks where one correct chunk is sufficient. Easier to collect than full recall because you only need to label whether the question is answerable from the retrieved set.

MRR (Mean Reciprocal Rank), for each query, the reciprocal of the rank at which the first relevant chunk appears; then averaged over queries. If the first relevant chunk is rank 1, MRR contribution is 1.0; rank 2 gives 0.5; rank 5 gives 0.2. MRR heavily rewards putting the right chunk first, which matters when you rerank (L06) or when your generator has lost in the middle problems (L07).

NDCG@k (Normalized Discounted Cumulative Gain), a richer variant that supports graded relevance (e.g., "highly relevant," "somewhat relevant," "not relevant") rather than binary. It discounts the gain from relevant chunks that appear lower in the list, using a log scale. NDCG@k is the metric of choice when your relevance judgments are not binary, for example, when a chunk partially answers the question.

Generation metrics, precisely defined.

Faithfulness (also called groundedness), does every claim in the generated answer follow from the retrieved context? RAGAS operationalizes this as: decompose the answer into atomic claims; for each claim, ask an LLM whether it is supported by the retrieved chunks; faithfulness = supported claims / total claims. A score of 1.0 means every sentence in the answer has an explicit warrant in the context. A score of 0.4 means the model fabricated more than half its content.

Answer relevance, does the answer actually address the question asked? This sounds obvious, but a perfectly faithful answer can still be off topic, for instance, the model answers a related but different question, or gives a technically true non answer. RAGAS measures this by having an LLM generate synthetic questions that the given answer would be a good answer to, then measuring the cosine similarity of those generated questions to the original query. If the generated questions cluster near the real query, the answer is relevant.

Context precision, among the chunks that were retrieved, how many of the relevant ones are ranked near the top (as opposed to buried at the bottom behind irrelevant chunks)? RAGAS computes this as the mean of precision@k for each k in the retrieved set, where relevance is determined by whether the chunk contributed to the ground truth answer. High context precision means the generator sees the good material early, reducing lost in the middle risk.

Context recall, do the retrieved chunks collectively cover all the information needed to produce the reference answer? RAGAS operationalizes this by decomposing the reference answer into atomic claims, then asking an LLM whether each claim can be attributed to at least one retrieved chunk. Context recall = attributable claims / total reference claims. A low score here means the retriever missed something the correct answer depends on. This is a generation side view of the same gap that retrieval recall@k measures from the retrieval side view.

Reference free vs. ground truth required metrics.

Reference free metrics let you run evals on production queries without building a labeled set. But they have a ceiling: an LLM judge can be fooled, disagrees with human raters on edge cases, and cannot tell you whether the retrieved context itself was the right context to retrieve. You need at least a small ground truth set to anchor your retrieval metrics.

The golden eval set.

A golden eval set is a labeled collection of triples. "Golden" means a human (or a carefully audited generation process) has verified each triple. It is the ground truth against which all your ground truth required metrics are computed.

Building one from scratch is labor intensive. The pragmatic path is to use a tool like RAGAS's TestsetGenerator to synthesize candidates, it builds a knowledge graph from your documents and generates queries of varied complexity (single hop, multi hop, conditional), and then have a human spot check and filter the output. Even 50, 100 verified triples is enough to get directionally reliable retrieval metrics. A set of 200, 500 triples is sufficient for regression testing across deploys.

Frameworks.

RAGAS is the most widely adopted reference for RAG specific metrics. It defines the four metric vocabulary (faithfulness, answer relevance, context precision, context recall) that has become standard terminology across the field. Its evaluate function takes a Dataset with columns question, answer, contexts, and ground truth and returns all four scores. It also ships TestsetGenerator for synthetic golden set creation. RAGAS uses an LLM (configured by you) as the internal judge for all its metrics. Check the current RAGAS docs for the latest API, as the interface has evolved across versions.

DeepEval (by Confident AI) covers the same metric territory with a pytest native interface, making it the strongest choice for CI/CD regression gates. You write test cases as LLMTestCase objects, decorate test functions with, and assertion failures block deployments. DeepEval's faithfulness implementation leans toward pragmatic interpretation (does the answer mislead?) where RAGAS leans toward strict logical entailment (is every claim supported?). For production gates, DeepEval's CI/CD integration is its main advantage.

TruLens (by TruEra, now part of Snowflake) frames evaluation as observability. It wraps your RAG pipeline with an OpenTelemetry based tracing layer and records spans for each stage. The "RAG Triad", context relevance, groundedness, answer relevance, maps closely to RAGAS's vocabulary. As of 2025 TruLens is introducing a unified Metric class API and has expanded to cover agentic pipelines beyond classic RAG. It is the best choice when you want per query traces in a dashboard alongside metric scores, rather than a batch eval report.

All three frameworks use an LLM as the internal judge for generation metrics. The quality of the judge matters: use the most capable model you can afford for evaluation (it does not have to be the same model as your generator). Check current pricing/availability for exact judge model choices.

The workflow (copy this).

Phase 1, Instrument first, evaluate later.

Step 1: Define your logging schema.
Every query your system handles should emit a structured log with at minimum:

Wire this before you write a single eval metric. You cannot retroactively recover what was retrieved.

Step 2: Pick your eval framework.
Start with RAGAS if you want the metric vocabulary and a batch report. Add DeepEval if you need a pytest gate. Add TruLens if you want per query traces in a dashboard.

Phase 2, Build your golden eval set.

Step 3: Identify 5, 10 representative query types.
Cluster by intent: factoid lookups, multi hop reasoning, comparison questions, out of scope queries. You want coverage, not volume, 10 diverse queries reveal more than 100 similar ones.

Step 4: Generate candidates with RAGAS TestsetGenerator (or manually).

Step 5: Human review every generated triple.
For each row: (a) is the question reasonable? (b) do the reference contexts actually answer it? (c) is the reference answer correct and complete? Remove or rewrite any that fail. Target: 50, 200 verified triples. Save as a CSV or Hugging Face Dataset.

Step 6: Annotate relevant chunk IDs for retrieval metrics.
For each query in your golden set, record which chunk IDs from your corpus are relevant. This is the ground truth for recall@k, precision@k, MRR, and NDCG. If your corpus is large, restrict human annotation to the top 20 candidates from a first retrieval pass.

Phase 3, Wire up retrieval metrics.

Step 7: Run your retriever over the golden set and collect results.

Step 8: Compute retrieval metrics.

Phase 4, Wire up generation metrics with RAGAS.

Step 9: Build the RAGAS evaluation dataset.

Step 10: Run RAGAS evaluate.

Phase 5, Diagnose the bottleneck.

Step 11: Read the score table, not the average.
Look at per query rows in df, not just the aggregate. A query with faithfulness = 0.3 and context recall = 0.9 has a generation problem (the context was there; the model drifted). A query with faithfulness = 0.9 and context recall = 0.2 has a retrieval problem (the model was faithful to bad context; the right context was never retrieved).

Step 12: Fix the failing stage only.
Make one targeted change (e.g., increase chunk overlap, switch embedding model, add a reranker). Re run the eval. The metric for that stage should move; the other metrics should stay roughly flat. If multiple metrics move, your change has side effects worth understanding.

Step 13: Set regression thresholds and gate deploys.

Run this check in CI on every deploy. A regression in one metric with the others stable immediately tells you which stage the new code broke.

Produce the artifact.

Below is the full eval harness skeleton. Fill in the four sections with your corpus, retriever, and generator.

Golden set format (golden set.json):

Pitfalls.

Pitfall 1: One overall score hides the failing stage.
A composite "RAG score" that averages retrieval and generation metrics will move in the right direction but will never tell you which stage to fix. Always report metrics by layer and look at per query breakdowns before aggregates.

Fix: Structure your dashboard as two rows: retrieval metrics on top, generation metrics on bottom. Never average across rows.

Pitfall 2: Evaluating on training queries.
If your golden set was generated from the same documents you used to tune your chunking or embeddings, you get overfitted results. The retriever has been indirectly optimized against these queries.

Fix: Hold out a random 20% of your golden set from any tuning decisions. Only run regression gates on this held out partition.

Pitfall 3: Trusting a weak LLM judge.
A small or instruction tuned model used as a judge will give inconsistent faithfulness scores, especially on borderline cases. It will also agree with whatever the generator said rather than cross checking against the context.

Fix: Use the most capable model available for your judge, separate from your generator. Run a one time inter rater reliability check: have two different judge models score the same 20 samples, and spot check any cases where they disagree by more than 0.3.

Pitfall 4: Treating context recall as a retrieval metric.
Context recall (RAGAS) is a generation side metric, it measures whether the retrieved chunks cover the reference answer, using an LLM to decompose the answer. It will be 0 for queries that have no reference answer in your golden set. Retrieval recall@k is the true retrieval side metric and requires chunk level annotation, not answer level annotation.

Fix: Keep these metrics in separate columns with clear labels. When retrieval recall@k is low but context recall is not applicable (no annotation), you have a gap in your golden set, not a retrieval problem.

Pitfall 5: Golden set drift.
Your corpus changes. New documents are ingested; old ones are deleted. A golden set built six months ago will reference chunk IDs that no longer exist.

Fix: Version your golden set alongside your corpus snapshot. When your corpus changes substantially, re verify or re generate the golden set. Track corpus version as a field in your golden set metadata.

Pitfall 6: Evaluating only the happy path.
Golden sets built from documents that exist in the corpus won't test how the system handles out of scope queries, questions for which no good answer exists and the correct behavior is to say "I don't know."

Fix: Add 10, 15% "unanswerable" queries to your golden set where reference answer is null or. Verify that faithfulness stays high (the model doesn't fabricate) and answer relevance gracefully degrades rather than confabulating an answer.

Pitfall 7: Setting thresholds from vibes.
Thresholds of 0.8 for faithfulness and 0.7 for recall@5 are reasonable starting points, but they are not universal. A legal contract Q&A system needs faithfulness near 1.0; a creative brainstorming assistant can tolerate more drift.

Fix: Calibrate thresholds against a human rated sample. Take 30 queries, have a domain expert rate the answers as acceptable or unacceptable, and find the metric cutoff that best separates the two groups on your data.

Terms used.

Recall@k, the fraction of all relevant chunks for a query that appear somewhere in the top k retrieved results. The primary retrieval metric.

Precision@k, the fraction of top k retrieved chunks that are actually relevant. Trades off against recall as k increases.

Hit rate, binary recall: did at least one relevant chunk appear in the top k? Simpler to annotate than full recall@k.

MRR (Mean Reciprocal Rank), average of 1/rank of first relevant chunk across queries. Rewards surfacing the right chunk as high as possible.

NDCG@k (Normalized Discounted Cumulative Gain), a position weighted relevance score supporting graded (non binary) relevance judgments.

Faithfulness, the fraction of claims in the generated answer that are supported by the retrieved context. Measures whether the model stayed grounded. Also called groundedness.

Answer relevance, whether the generated answer addresses the question that was actually asked.

Context precision, among retrieved chunks, are the relevant ones ranked near the top? Measures retriever ordering quality.

Context recall, do the retrieved chunks collectively cover all information needed to produce the reference answer? Measures retrieval completeness from the generation side.

Reference free metric, a metric that evaluates output quality without requiring a human written ground truth answer, using an LLM judge instead. Examples: faithfulness, answer relevance.

Ground truth required metric, a metric that compares system output against a human verified correct answer or set of relevant chunks. Examples: context recall, recall@k, NDCG.

Golden eval set, a curated, human verified collection of triples used as ground truth for evaluation.

LLM as judge, the practice of using a capable language model to score outputs against defined criteria, in place of (or alongside) human raters.

Regression gate, a threshold check run in CI that blocks a deploy if any metric falls below its threshold, ensuring changes don't silently degrade the system.

RAGAS, an open source Python library defining the canonical four metric RAG evaluation vocabulary: faithfulness, answer relevance, context precision, context recall. Also provides TestsetGenerator for synthetic golden set creation.

DeepEval, an open source evaluation library with a pytest native interface optimized for CI/CD regression gating of LLM applications including RAG.

TruLens, an evaluation and observability library that wraps RAG pipelines with OpenTelemetry based tracing and scores the "RAG Triad" (context relevance, groundedness, answer relevance).

Context window budget, the token limit available for retrieved chunks in a prompt. Relevant to evaluation because cramming too many low quality chunks into the prompt degrades generation metrics independently of retrieval quality.

Going deeper.

What to study next:
Read the RAGAS paper ("RAGAS: Automated Evaluation of Retrieval Augmented Generation") for the mathematical definitions behind the four metrics. The intuitions above are accurate but the paper gives the exact formulas and the ablations that motivated the design choices.
Read the Weaviate blog post "Evaluation Metrics for Search and Recommendation Systems" for a thorough treatment of NDCG and its relationship to MAP (Mean Average Precision), which you will encounter in information retrieval literature.
Explore the DeepEval docs (confident ai.com) to see how integrates with LLM test cases for CI gating.
Review TruLens's RAG Triad documentation (trulens.org) if you want span level traces showing exactly which retrieval call produced which context, rather than a batch report.
Study the "LLM as a Judge" paper (Zheng et al., 2023) and the follow up "Judge as a Judge" (2025) for the failure modes of LLM judges: positional bias, verbosity bias, and self preference bias. These directly affect how you should interpret your faithfulness scores.

Bridge to the next rung:

You now have a harness that measures where failures occur. Lesson 9, "Hallucination Control and Failure Modes", takes the output of your eval as input: when your faithfulness score is low, it teaches you exactly which guardrail to deploy (abstention, claim verification, or self correcting re retrieval) to close the gap your metrics just revealed.


Part 13. Hallucination Control And Failure Modes.

Hallucination Control and Failure Modes.
Diagnose before you fix: treating "hallucination" as one undifferentiated problem guarantees you apply the wrong remedy.

Tier: Expert Lesson handle: Catalogue the real failure modes from your eval harness, classify each as retrieval vs. grounding vs. source quality failure, and ship a targeted mitigation for the dominant class. Show the post fix faithfulness and abstention numbers.

Intuition.

Imagine you hire a research assistant to answer questions from a filing cabinet. When they give you a wrong answer, there are at least four completely different reasons it could have happened:
The file was never in the cabinet. They searched, found nothing useful, and guessed anyway.
The file was there, but they misread it. The right document was in their hands and they still got it wrong.
The file exists but is five years out of date. The document was accurate once; reality moved on.
Someone slipped a fake memo into the cabinet. Adversarial or accidental corruption crept into the corpus.

Each failure demands a completely different fix. If you retrain your assistant to be more careful (an analogy for prompt engineering or fine tuning) when the problem is actually that the filing cabinet is out of date, you have wasted your effort and the answers are still wrong.

Production RAG works exactly the same way. The word "hallucination" collapses all four failure modes into one, which is why systems that treat it as a single problem never fully fix it. This lesson builds the taxonomy, teaches you to route a failure to its class, and then match each class to its appropriate guardrail.

What's Actually Happening.

The failure taxonomy.

Every RAG failure can be placed in one of four buckets. The classification drives everything that comes next.

Class 1, Retrieval miss. The correct supporting evidence was never returned by the retriever. Either it does not exist in the index, the query embedding did not land close enough to the relevant chunks, or the metadata filter excluded it. The model then operates without grounding and either refuses (good) or fabricates (bad). Faithfulness scores for these answers are often deceptively high because the model's fabrication is internally consistent with the retrieved (irrelevant) context, the judge sees the answer tracking the context, just the wrong context.

Class 2, Grounding failure. Good context was retrieved and placed in the prompt, but the model produced an answer that contradicts or ignores it. This is the pure generation layer failure. It tends to occur when the model's parametric (training time) knowledge conflicts with the retrieved evidence, when the relevant passage is buried late in a long context window (the lost in the middle effect from L07), or when the model interprets an ambiguous instruction as license to extrapolate. Faithfulness scores are genuinely low here because the answer diverges from context that was actually present.

Class 3, Source quality failure. The retriever faithfully returned the most relevant content in the index, the model faithfully summarized it, and the answer is still wrong, because the source was stale, incorrect, internally contradictory, or adversarially poisoned. This is the hardest failure mode to catch with standard RAG metrics because faithfulness (answer grounded in context) and answer relevance (answer is on topic) can both score well while the underlying facts are false.

Class 4, Over refusal. The system abstains on questions it could have answered correctly. This is the mirror image of hallucination. It costs user trust in a different direction and becomes significant if you tighten guardrails too aggressively.

Why the distinction matters mechanically.

The standard RAG evaluation metrics from L08, faithfulness and answer relevance, are designed to catch Class 2. They compare the answer to the retrieved context and to the question, respectively. They are blind to Class 1 (where the context is irrelevant but the answer tracks it) and blind to Class 3 (where the context is wrong). Your eval harness will give you a high faithfulness score on a system that is confidently reporting stale or poisoned information, if you only run faithfulness checks without also verifying the source layer.

This is why L08 emphasized attributing failures to the right stage. Now you will learn what to do once you have made that attribution.

The faithfulness vs. answer relevance split in practice.

Faithfulness asks: "Is every claim in the answer supported by the retrieved context?" A pure faithfulness failure looks like an answer that states something the chunks do not say.

Answer relevance asks: "Does the answer actually address the question?" A pure answer relevance failure looks like an answer that is factually grounded in the context but does not answer what was asked, often because the wrong chunks were retrieved.

A useful diagnostic heuristic: if faithfulness is low and answer relevance is reasonable, suspect Class 2 (grounding failure). If both are low, suspect Class 1 (retrieval miss pulling in off topic chunks). If both are high but you have domain knowledge that the answer is factually wrong, suspect Class 3 (source quality).

The diagnostic heuristic as a decision tree: faithfulness and answer relevance together route a failing case to one of the three detectable classes.

The Workflow (copy this).

This is a structured debugging and mitigation loop. Run it after you have baseline eval numbers from your harness.

Step 1, Pull your failure set from the eval harness.

Filter your golden set to questions where faithfulness falls below your threshold (commonly 0.7 for general systems, 0.85+ for high stakes domains, check current RAGAS documentation for default scoring behavior). Also pull any questions flagged by your answer relevance judge. You now have a failure corpus to classify.

Step 2, Classify each failure by hand (sample at least 20, 30 cases).

For each failing question, inspect three things:
What chunks were actually retrieved? (Log them at serve time, if you are not logging retrieved context you cannot debug this.)
Is the right answer findable somewhere in the index? Run a targeted similarity search for the correct answer text to check.
Does the model's answer track the retrieved chunks, or does it diverge?

Assign each case a class label: retrieval miss, grounding failure, source quality, or over refusal. Tally the distribution. Your dominant class determines where to invest first.

Step 3, Deploy the matching mitigation.

Below, each class gets its mitigation. Implement the one that matches your dominant failure class before touching the others.

Step 4, Re run the eval harness.

Compare faithfulness, answer relevance, and your new abstention rate (fraction of questions where the system declines to answer) before and after. Report both directions: did faithfulness go up? Did abstention go up more than you intended?

Step 5, Iterate on the minority classes.

Once the dominant class is under control, move to the next largest failure bucket. Do not try to solve all four at once, the mitigations interact, and you need clean signal to tune each.

Mitigations by Failure Class.

Class 1, Retrieval miss: abstention and retrieve grade regenerate.

The defining characteristic of a retrieval miss is that no retrieved chunk actually supports the correct answer. Your first guardrail is an LLM as judge relevance gate: before passing chunks to the answer generator, have a fast prompt ask whether each chunk is actually relevant to the question. If none pass, abstain.

If gate chunks returns an empty list, you have strong evidence of a retrieval miss. At that point you have two options:

Option A, Hard abstention. Return a canned "I don't have enough information to answer this" response. Simple, safe, predictable.

Option B, Corrective RAG (CRAG) pattern. Rewrite the query and try again. The CRAG architecture, introduced in a 2024 paper, scores retrieved documents as CORRECT, INCORRECT, or AMBIGUOUS using a lightweight evaluator, and on INCORRECT or AMBIGUOUS triggers a fallback: usually a web search or a broader index query with a rewritten query. If the fallback also fails the gate, then abstain.

The key metric to track here is retrieval recall on your golden set, the fraction of questions for which at least one correct chunk was in the top K results. If this is below 0.80, fix retrieval before adding generation layer guardrails; you are pouring water into a leaking bucket.

Class 2, Grounding failure: faithfulness check and citation enforcement.

The model had good context and ignored or contradicted it. Two tools address this directly.

Tool A, Post generation faithfulness check using NLI or LLM judge.

After generating the answer, decompose it into atomic claims (one sentence or sub clause each) and verify each claim against the retrieved chunks. This is the claim level grounding check.

If faithfulness score falls below your threshold, you have two options: strip the unsupported claims and return the remainder, or gate the entire answer and abstain.

This is essentially what RAGAS's faithfulness metric automates. Using it inline (at serve time, not just in offline eval) turns an evaluation metric into an operational guardrail.

Tool B, Citation enforcement.

Require the model to cite the specific chunk for every factual claim. A claim with no citation is automatically flagged for the faithfulness checker. This also creates an audit trail users can inspect.

Structural citation enforcement reduces grounding failures because the model must resolve each claim to a source during generation, not after. It is cheaper (no post hoc NLI pass) but less rigorous.

Tool C, Retrieve grade regenerate loop.

If the faithfulness check fails, trigger a second generation pass with a stronger grounding instruction, or with the unsupported claims explicitly called out:

Class 3, Source quality failure: index hygiene and source verification.

This is the hardest class to handle because the problem is upstream of the retriever. Your mitigations live at the index layer, not the generation layer.

Staleness detection. Attach a last updated timestamp to every document at ingest. At query time, flag chunks older than your staleness threshold and either exclude them or downweight them in ranking. For time sensitive domains (news, financial data, drug interactions), refresh your index on a schedule and treat uncrawled documents as expired after their TTL expires.

Conflict detection. When retrieved chunks contradict each other on the same claim, this is a signal of either source quality problems or a genuinely contested factual area. You can detect this with a cheap LLM prompt before sending to the generator:

If conflicts are detected, your options are: surface the conflict to the user explicitly ("sources disagree on X"), retrieve additional sources to resolve it, or abstain if the conflict cannot be resolved.

Index poisoning defense. Adversarial injection of false documents into a RAG corpus is an active research area (PoisonedRAG, MIRAGE, and related 2024, 2025 papers demonstrate real attack vectors). Practical defenses include:
Source provenance filtering: only ingest documents from trusted, allowlisted sources. Reject user submitted content from the retrieval corpus unless it goes through a review pipeline.
Ingestion time semantic deduplication: flag newly ingested documents that make novel high confidence factual claims not present elsewhere in the corpus. These are candidates for human review.
Consistency scoring: when a retrieved chunk contradicts the majority of other retrieved chunks on the same claim, downweight it. The RAGRank paper (2025) applies a PageRank like trust propagation over the corpus graph for this purpose.
Signed provenance: in high stakes systems, require cryptographic signatures on ingested documents so the lineage of every chunk is auditable.

Class 4, Over refusal: threshold tuning and graduated responses.

If your abstention rate is too high, you are degrading utility unnecessarily. The fix is to tune your relevance gate and faithfulness threshold on a held out calibration set, not to remove the guardrails entirely.

Also consider graduated responses rather than binary abstain/answer. A system can say "I found partial information, here is what I know, but my sources may be incomplete" rather than refusing outright. This preserves utility while signaling uncertainty honestly.

Produce the Artifact.

Below is the skeleton of a complete failure mode audit and mitigation report. Fill it in using your own harness numbers.

Pitfalls.

Pitfall 1, Using faithfulness as the only signal and missing Class 1 entirely.

If a retrieval miss pulls in plausible but irrelevant chunks, the model's answer can faithfully track those chunks while still being factually wrong. Faithfulness score is high. You conclude the system is working. It is not. Fix: always inspect answer relevance alongside faithfulness, and periodically audit whether the retrieved chunks actually contain the correct answer.

Pitfall 2, Treating all unsupported claims as hallucinations.

Some claims are background knowledge that no single chunk will explicitly state. "The Eiffel Tower is in France" may not appear verbatim in any chunk about Paris tourism, but it is not a hallucination. Aggressive NLI based claim checking will flag these as unsupported and drive abstention too high. Fix: tune your claim checker on domain specific calibration examples, and consider a "background knowledge" exemption tier for uncontroversial facts.

Pitfall 3, Post generation faithfulness checks doubling your latency.

Running a multi call NLI or LLM judge pipeline after every generation is expensive. At scale this can 2x, 3x your per query cost. Fix: profile your failure distribution first. If only 15% of queries fail the faithfulness threshold, gate the expensive check behind a fast cheap proxy (e.g., a lightweight classifier on the retrieved chunks' relevance scores) and only run the full check when the proxy signals risk.

Pitfall 4, Fixing the generation layer when the index is the actual problem.

It is tempting to add more generation layer guardrails because the retriever feels like a black box. But if 40% of your failures are source quality, adding a faithfulness checker will faithfully report wrong answers without catching them, because the model is faithfully tracking incorrect sources. Fix: audit your index. Pull the actual documents that were retrieved for your worst performing queries and read them. You will immediately see whether the source layer is the problem.

Pitfall 5, Not logging retrieved context in production.

You cannot classify failures in production if you did not log what was retrieved. Many teams log only the question and answer, which makes it impossible to distinguish retrieval miss from grounding failure after the fact. Fix: log the top K retrieved chunks (with their source IDs) alongside every query answer pair. Index these logs so you can replay them through your eval harness.

Pitfall 6, Setting a faithfulness threshold without calibrating it on your domain.

A threshold of 0.7 might be appropriate for general Q&A and catastrophically low for clinical or legal applications. Conversely, a threshold of 0.95 on a casual consumer product will over refuse on every answer that hedges slightly. Fix: build a small calibration set of known good and known bad answers, score them with your faithfulness judge, and find the threshold that maximizes your domain's precision recall trade off for the abstention decision.

Pitfall 7, Ignoring adversarial surface area at ingest.

If your pipeline ingests user submitted content, crawls open web pages, or pulls from a shared document store with broad write permissions, your corpus is potentially poisonable. Fix: treat the ingest pipeline as a security surface. Apply allowlisting of trusted sources, anomaly detection for newly ingested documents that make extreme claims, and periodic audits of the most retrieved chunks.

Terms Used.

Retrieval miss. A failure class where the correct supporting evidence was never returned by the retriever, leaving the generator to work without grounding.

Grounding failure. A failure class where relevant context was retrieved and placed in the prompt, but the generator produced an answer that contradicts or ignores it.

Source quality failure. A failure class where retrieval and generation both worked correctly, but the underlying source documents contain stale, incorrect, or adversarially injected information.

Over refusal. A failure class where the system abstains on questions it could have answered correctly, due to overly conservative guardrails.

Faithfulness. A metric quantifying the degree to which every claim in the generated answer is supported by the retrieved context. Computed by decomposing the answer into atomic claims and checking each against the context.

Answer relevance. A metric quantifying the degree to which the generated answer actually addresses the question asked, independent of factual correctness.

Abstention. The system's decision to decline to answer rather than risk producing an unfaithful or unsupported response. Good abstention is a feature; over abstention is a failure.

Claim level grounding check. A post generation verification step that decomposes the answer into individual factual claims and verifies each claim against the retrieved context, typically using an NLI model or LLM judge.

NLI (Natural Language Inference). A classification task where a model determines whether a premise entails, contradicts, or is neutral to a hypothesis. Used in RAG to determine whether source documents support or contradict a generated claim.

CRAG (Corrective RAG). An architecture pattern that introduces a retrieval quality evaluator before generation; on detecting poor retrieval, it triggers corrective actions such as query rewriting and fallback to web search before generating an answer.

Retrieve grade regenerate loop. A pattern where a generated answer is checked for faithfulness and, if it fails, the system either rewrites the query and retrieves again, or regenerates with explicit correction guidance, looping up to a fixed number of retries before abstaining.

Index poisoning. An adversarial or accidental corruption of the retrieval corpus in which false or misleading documents are injected, causing the retriever to surface them and the generator to produce incorrect answers based on them.

Staleness. The condition of a document in the index whose facts were once accurate but no longer reflect current reality, due to the passage of time or changes in the domain.

Source provenance. The tracked origin of a document in the index, who created it, where it came from, and when it was ingested, used for trust filtering and audit.

Relevance gate. A fast prompt or classifier applied to retrieved chunks before generation that discards chunks that do not address the question, reducing the risk of retrieval misses being silently passed to the generator.

Graduated response. A response strategy where the system returns partial information with an explicit uncertainty signal rather than choosing between full confidence answers and hard abstention.

Going Deeper.

The paper trail. The CRAG paper (Yan et al., 2024) is the canonical reference for the retrieve grade regenerate pattern. MedRAGChecker (2025) demonstrates claim level verification in a high stakes domain. The PoisonedRAG and MIRAGE papers (2024, 2025) are the clearest treatments of index poisoning attacks and practical defenses.

NLI models. For the claim level faithfulness check, models fine tuned on textual entailment datasets (such as those from the MNLI or Fever benchmarks) can replace the LLM judge for lower latency at some accuracy cost. Check current Hugging Face model hub for the latest lightweight NLI options, as this landscape changes frequently.

RAGAS in production. The RAGAS library (check the current docs at docs.ragas.io) supports both offline eval and online monitoring, including asynchronous faithfulness scoring against live traffic. If you are not yet logging faithfulness scores on production queries, this is the next thing to add.

The bridge to L10. Once you have your guardrail layer working and your dominant failure class under control, you will start hitting the architectural limits of a naive RAG pipeline: per query latency budgets, cost per thousand queries, and freshness SLAs that your current index refresh cadence cannot meet. L10, Architecting Production RAG, treats these as first class design constraints and introduces when relationship aware retrieval (GraphRAG), agentic multi hop, and long context routing earn their complexity. The question "should I tighten my faithfulness guardrail or speed up my retrieval?" is fundamentally a cost latency quality optimization problem, and that is exactly where L10 begins.


Part 14. Architecting Production Rag.

Architecting Production RAG: Latency, Cost, and Advanced Patterns.
Own the whole system: At the architect level, every choice is a defended tradeoff, not a default.

Tier: Master Lesson handle: Produce an architecture decision record for a realistic production RAG: a labeled diagram of every stage, an end to end latency budget and cost per query model, the freshness/ingestion strategy, and a justified recommendation on whether (and where) to add GraphRAG, agentic retrieval, or long context routing, with each major choice defended against an alternative.

Intuition.

Imagine you are building a reference desk for a hospital. A patient's family walks up and asks a question. In the background, your assistant must:
Understand the question (embed it).
Sprint to the filing room and pull three relevant folders (retrieve).
Have a specialist skim those folders and flag the most important pages (rerank).
Bring those pages to a senior physician who reads them and dictates an answer (generate).

Each step takes time and costs money. The family is standing at the desk. If the process takes forty five seconds, they walk away. If it costs $2 per question, you cannot afford to answer every patient. And some questions, "What is the relationship between Dr. Patel's treatment in ward 3 and the protocol introduced in the 2019 bylaws?", cannot be answered by pulling three folders at all. They require someone who actually understands how the whole institution connects.

Production RAG is exactly this problem, scaled. The naive pipeline, embed becomes retrieve becomes generate, works fine in a Colab notebook. In production it breaks in three ways: it is too slow for real users, too expensive at real volume, and too shallow for real questions. The architect's job is to close all three gaps while staying honest about what each fix costs in complexity, latency, and money.

This lesson is about how to make those decisions on paper, with numbers, before you write a line of production code.

What's actually happening.

The full stage map.

A mature production RAG pipeline has more stages than the textbook sketch. Here is the complete picture with realistic latency contributions at each stage. (All numbers are illustrative order of magnitude estimates based on typical infrastructure in 2026; always measure your own stack.)

Latency attribution.

In 2026, for a well tuned stack, a rough latency breakdown for a mid complexity query with no cache hit looks like:

The generation step dominates, but it is also the hardest to cut without degrading quality. The retrieval and rerank stages are where the architect has the most leverage.

Cost attribution per query.

Cost has two components: tokens billed and compute provisioned.

Token costs (check current provider docs for exact pricing):
Query embedding: tiny, a user query is rarely more than 100 tokens.
Reranker: proportional to N no average chunk length. At N=50 and 300 tokens per chunk, that is 15,000 tokens per query through the reranker, relevant if you use an LLM based reranker rather than a dedicated cross encoder.
Generation input: K chunks no 300 tokens + query + system prompt. At K=10 and a 500 token system prompt, expect 3,500, 4,000 input tokens.
Generation output: depends on answer length, typically 200, 600 tokens for factual QA.

Ingestion costs (amortized):
Embedding your corpus is a one time cost paid per token at index time, then re paid only for changed chunks. This is where batch pricing matters enormously, most providers offer significant discounts for async batch embedding jobs. Check current pricing; costs have dropped dramatically since 2023.
Re indexing economics: if your corpus is 10M chunks and 2% change per day, incremental ingestion means re embedding 200K chunks daily rather than 10M. The cost difference can be an order of magnitude.

Prompt caching:
Both Anthropic and OpenAI offer prefix caching where repeated prefixes (system prompts, shared context documents) receive a significant per token discount on subsequent calls, often around 90% off inputs for cached tokens. (Check current docs for exact cache eligibility rules and pricing.) For RAG systems with stable system prompts and a small number of authoritative documents included in every prompt, this can cut generation input costs substantially.

Semantic caching: the biggest latency lever.

The single highest ROI optimization in a mature RAG system is semantic caching of complete (query, response) pairs. The mechanism:
At query time, embed the query and run a fast ANN search over a cache index of previous query embeddings.
If a sufficiently similar query is found (cosine similarity above a tunable threshold, typically 0.92, 0.97), return the cached response immediately, no retrieval, no generation.
Cache misses proceed through the full pipeline and write their result back to the cache.

Real world cache hit rates depend heavily on query distribution. For a customer support use case where users ask variations of the same 200 questions, cache hit rates of 40, 70% are achievable, collapsing those queries to 10, 50 ms responses and eliminating their generation costs entirely. For open ended research assistants, hit rates may be below 5% and the cache overhead dominates the gain, so you should measure before committing.

Freshness and incremental ingestion.

Every production system faces the question: how stale can the index be?

The two lane ingestion model:

The incremental lane requires three metadata fields on every chunk:
Stable document ID, tied to the source document's identity, not its content hash.
Stable chunk ID, deterministic function of (document ID, chunk position or semantic boundary). Allows in place updates.
Modified timestamp, so you can query "what changed since last sync?"

Without stable IDs, incremental updates create ghost chunks: the old version lingers in the index alongside the new version, and retrieval returns both.

Full re indexing is not optional even if you have incremental updates. Schema changes (new embedding model, new chunking strategy) require a full rebuild. The discipline is: run a shadow index, validate it, then atomic cutover with zero downtime.

The workflow (copy this).

This is the procedure for producing an Architecture Decision Record (ADR) for a production RAG system.

1. Characterize your corpus and query traffic
Before any architecture decision, answer these four questions:
What is the corpus size (tokens), structure (flat docs vs. deeply relational), and domain (public vs. proprietary)?
What is the expected query volume per day and the latency SLA (p50, p95)?
What is the acceptable cost per query (or cost per 1,000 queries)?
How often does the corpus change, and how stale is "too stale" (minutes, hours, days)?

2. Draw the stage diagram
Adapt the diagram in the previous section to your system. Label every stage with its expected p50 latency. This forces you to find the latency budget before committing to a design.

3. Set a latency budget and allocate it
Example: if your SLA is 2,000 ms p50, allocate:
Semantic cache check: 30 ms
Query embedding: 20 ms
First stage retrieval: 80 ms
Reranker: 200 ms
Generation (streaming, time to first token): 400 ms
Network / serialization: 70 ms
Reserve: 1,200 ms (you will need it)

If any stage is over budget, you have three levers: smaller model, fewer candidates (N), or skip the stage for simple queries.

4. Build the cost per query model
Make a spreadsheet with columns: stage, tokens in, tokens out, unit price, cost per query. Sum to a total. Multiply by your daily query volume to get monthly cost. This tells you where to invest in optimization.

5. Decide on caching
If query distribution is clustered (support bots, FAQ systems): implement semantic caching first, highest ROI.
If distribution is highly varied (research, open ended): skip semantic caching; focus on generation cost reduction (smaller models for simple queries, prompt caching for stable prefixes).

6. Decide on freshness strategy
Map your corpus change rate to an ingestion lane:
Real time changes (news, live databases): incremental lane with event driven triggers (webhook becomes queue becomes indexer).
Daily changes (internal docs, wikis): batch incremental on a cron schedule.
Rarely changes: periodic full re index is fine.

7. Evaluate whether naive RAG is sufficient
Answer these diagnostic questions:
Do queries require synthesizing information across multiple documents that don't share keywords? becomes Consider GraphRAG.
Do queries require multi step reasoning ("find X, then use X to find Y")? becomes Consider agentic RAG.
Is your corpus smaller than 2M tokens and does it change rarely? becomes Consider long context routing for hard queries.
None of the above? becomes Naive RAG with hybrid retrieval and a reranker is likely sufficient.

The escalation path decision from Step 7: default to naive RAG, and only add architectural complexity where a diagnosed query pattern demands it.

8. Write the ADR
For each major decision, record: the decision, the alternatives considered, the key tradeoff, and the trigger for revisiting. See the artifact section below.

Produce the artifact.

Fill in this Architecture Decision Record template. This is the concrete deliverable for this lesson.

Pitfalls.

Pitfall 1: Optimizing latency without measuring it first.
Teams routinely add a reranker, then decide it is "too slow" and remove it, without ever measuring what it contributed to recall. Before you cut any stage, instrument it. The reranker typically adds 100, 400 ms and 15, 20% precision improvement; whether that tradeoff is worth it depends on your SLA, not your intuition. Measure first, then decide.

Fix: Add a latency trace (OpenTelemetry or a simple timer dict) around every stage in your pipeline from day one. Make the per stage breakdown visible in your monitoring dashboard before you optimize anything.

Pitfall 2: Deploying semantic caching without tuning the similarity threshold.
Too high a threshold (0.99) means almost no cache hits, you effectively pay for a cache that does nothing. Too low a threshold (0.85) means you return cached responses to semantically different questions, which produces confidently wrong answers and is worse than no cache.

Fix: Tune the threshold on a held out sample of your real query traffic. For each threshold value, measure: cache hit rate, and accuracy on a manually verified set of similar but not identical query pairs. Pick the highest threshold that keeps accuracy above your bar.

Pitfall 3: Choosing GraphRAG because it sounds impressive.
GraphRAG's index build involves LLM calls to extract every entity and relationship in your corpus. For a 500K chunk corpus, this can take hours and cost significantly more than standard embedding. The runtime query also involves graph traversal and community summarization calls, which add latency.

Fix: Only adopt GraphRAG if you have confirmed that your users actually ask synthesis questions that naive RAG fails on, and you have the eval numbers to prove it. The diagnostic is: run your eval harness (L8 skill), look at the failure cases, and classify them. If fewer than 10, 15% of failures are "required cross document synthesis," GraphRAG is not your bottleneck.

Pitfall 4: Ignoring the ingestion side of the latency budget.
Teams focus entirely on query latency but ignore that a slow ingestion pipeline means stale answers in production. A 24 hour ingestion lag is invisible in a notebook but catastrophic in a product where users ask about things that happened this morning.

Fix: Treat the ingestion SLA as a first class requirement alongside the query SLA. Measure end to end: how long from document change to the new version being retrievable? Build the incremental lane before you need it, not after your first freshness incident.

Pitfall 5: Ghost chunks from missing stable IDs.
If you update a document by deleting the old chunk and inserting a new one without a stable chunk ID, old versions of chunks accumulate in the vector store. Retrieval starts returning outdated information alongside new information, and the model synthesizes contradictions without flagging them.

Fix: Every chunk must have a deterministic ID derived from (document ID, chunk position) that is stable across re ingestion. On update, use an upsert operation (insert or replace by ID), not delete then insert. Audit your index periodically for duplicate chunk IDs pointing to the same document position.

Pitfall 6: Treating "add an agent loop" as a free upgrade.
Agentic multi hop retrieval multiplies your LLM calls, a two hop query may involve one planning call, two retrieval rounds, one synthesis call, and one verification call, totaling 5 no the latency and cost of a single pass query. Deployed unconditionally, this destroys your latency SLA and cost budget.

Fix: Use a router. Classify queries by complexity before they enter the pipeline. Simple factual lookups go to single pass RAG. Only queries classified as "multi hop required" enter the agent loop. Keep the agent loop timeout bounded so a runaway reasoning trace cannot blow past your p95 latency target.

Pitfall 7: Confusing "long context window available" with "use it by default."
Large context windows are seductive, just dump everything in and skip the complexity of retrieval. But long context inference is dramatically more expensive per query, and latency grows with context length. At scale, the cost differential between RAG and long context approaches can be an order of magnitude.

Fix: Long context routing is a selective escalation path, not a default mode. Use it only when retrieval provably fails, typically, when the query requires reasoning across a small, bounded document set that you can identify in advance. Build the router on top of an already working RAG baseline; do not build long context as the primary path.

Terms used.

Architecture Decision Record (ADR): A document that records a significant architectural decision, the context in which it was made, the alternatives considered, and the rationale for the choice. ADRs create an audit trail that lets future engineers understand why the system is designed as it is.

Latency budget: The allocation of a total latency SLA across individual pipeline stages. Each stage is allocated a maximum millisecond budget; if any stage exceeds its budget, you must cut it or cut another stage to compensate.

Cost per query model: A spreadsheet style breakdown of every token cost and compute cost incurred by processing one user query end to end. Used to project monthly infrastructure spend and identify the highest cost stages.

Semantic cache: A cache layer that stores (query embedding, response) pairs and returns cached responses to new queries whose embeddings are sufficiently similar to a cached query, as measured by cosine similarity above a threshold. Eliminates retrieval and generation cost for repeated or near repeated queries.

KV cache / prefix cache: A server side optimization in LLM inference where the key value attention matrices for a repeated prefix (system prompt, shared documents) are computed once and reused across calls. Reduces both latency and input token cost for stable prompt prefixes.

Incremental ingestion: An ingestion strategy that processes only documents that have changed since the last ingestion run, rather than rebuilding the entire index. Requires stable document IDs, stable chunk IDs, and a change detection mechanism.

Ghost chunk: A stale chunk in a vector store that was not properly deleted or replaced when its source document was updated, causing the index to contain multiple versions of the same content.

GraphRAG: A retrieval architecture in which the corpus is pre processed to extract entities and relationships into a knowledge graph, with community detection used to generate hierarchical summaries. Enables synthesis queries that require understanding relationships across the entire corpus. Introduced in published form by Microsoft Research in mid 2024.

Agentic RAG: A retrieval architecture in which an LLM reasoning loop decides whether the current context is sufficient to answer the query, and if not, plans and executes additional retrieval steps. Enables multi hop queries at the cost of additional LLM calls per query.

Long context routing: A query routing strategy that sends queries requiring small corpus synthesis to a long context LLM (which receives the full document set in its context window) rather than through the standard retrieval pipeline. Appropriate for bounded corpora where retrieval precision is insufficient.

Two lane ingestion: An ingestion architecture that runs a batch full re index lane (for schema changes and large migrations) in parallel with an incremental update lane (for day to day document changes), ensuring both correctness and freshness.

HNSW: Hierarchical Navigable Small World, the approximate nearest neighbor index structure used by most vector stores. Tunable via ef construction and m (index quality) and ef search (query recall/latency tradeoff). Covered in depth in L5.

Cross encoder reranker: A model that takes (query, candidate chunk) pairs and produces a relevance score by processing both together, as opposed to a bi encoder which processes them separately. More accurate but more expensive, used in the second stage of a two stage retrieval pipeline. Covered in L6.

Shadow index: A full replica of the vector index built in parallel with the production index, used to validate schema changes (new embedding model, new chunker) before atomic cutover.

Atomic cutover: A deployment pattern in which the old index and new index are swapped in a single operation (e.g., alias update in Elasticsearch or Pinecone), ensuring zero downtime migrations.

Query router: A lightweight classifier that assigns incoming queries to a processing path, for example, cache becomes single pass RAG becomes agentic RAG becomes long context, based on predicted complexity, query type, or corpus scope.

Going deeper.

What to study next:
Microsoft GraphRAG repository and paper (github.com/microsoft/graphrag), the canonical reference for knowledge graph extraction, community detection, and hierarchical summarization. Read the paper alongside the code to understand the indexing pipeline's cost structure.
LangGraph and LlamaIndex Workflows, the two dominant frameworks for building agentic RAG with controllable multi hop loops. Study how they implement planning, tool use, and cycle detection to bound agent loops.
OpenTelemetry for LLM observability, production RAG without distributed tracing is flying blind. Learn how to instrument every stage so your latency budget is measured, not estimated.
Prompt caching documentation for your chosen provider, check Anthropic's and OpenAI's current docs for exact cache eligibility rules, minimum prefix lengths, and pricing. This is one of the highest ROI cost optimizations available and the details change frequently.
RAGAS and TruLens, the eval frameworks introduced in L8. Running your ADR through a full eval harness before committing to a production architecture is the discipline that separates architects from optimists. Every claim in your ADR should be backed by a number from your eval.

Bridge to what comes after this curriculum:

This lesson is the capstone of the RAG track. The natural next horizon is full agentic systems, architectures where RAG is one tool among many that an LLM orchestrator can invoke, alongside code execution, API calls, and memory stores. In that world, everything you learned here, latency budgeting, cost modeling, grounding, hallucination control, becomes a module inside a larger system. The same discipline applies: draw the stage diagram, budget each stage, measure before you optimize, and defend every choice against an alternative.

The architect who built a RAG system and can explain every tradeoff on the whiteboard is ready for that world.


Part 15. Debug.

RAG: Debugging at Staff Level.
The defining challenge of debugging RAG is that nothing throws, a fluent, confident, wrong answer looks exactly like a fluent, confident, right one, so your first job is always to make the failure measurable before you make it stop.

Debugging RAG is not stack trace work. The pipeline (chunk becomes embed becomes index becomes retrieve becomes rerank becomes assemble becomes generate; see concepts.md) rarely errors, it degrades. The bug is a number that dropped, or a class of question that quietly returns garbage while everything else works. This playbook is about localizing degradation across a chain of silent stages, using the instruments on tools.md.

How this layer fails.

RAG failures cluster into a small taxonomy, and naming the class is half the fix, because each class lives in a different stage and has a different owner (L09 develops this in depth):
Retrieval miss. The correct passage was never returned. The model never had the evidence, so it fabricated from parametric memory or refused. The failure is upstream of the model entirely, chunking, embedding, index, or query. This is the most common RAG bug and the one people most often misdiagnose as "the model is dumb."
Grounding failure. The right chunk was retrieved, and the model ignored, misread, or contradicted it. Faithfulness drops while context recall stays high. The evidence was on the table; the model didn't use it. A prompt/generation problem, not a retrieval one.
Source quality failure (stale / conflicting / poisoned). The retrieved chunk is outdated, wrong, or contradicts another retrieved chunk. Faithfulness metrics pass, the model is faithful to bad context, but correctness fails. The nastiest class, because every retrieval and grounding metric looks green.
Over refusal / under refusal (calibration). The model abstains when the context was sufficient, or answers confidently when it should have abstained. A tuning problem in the grounding prompt and abstention threshold.
Boundary failure. The answer spans a chunk boundary, so it is un retrievable no matter how good the embedder, a chunking config bug masquerading as a retrieval quality bug.
Filtered ANN exclusion. A metadata filter applied after approximate search silently drops the true match because it wasn't in the approximate candidate set, an index architecture bug that presents as an intermittent, filter correlated retrieval miss.
Ingestion / freshness drift. A document updated but its old chunks still sit in the index (delete and reinsert didn't run), or a half failed ingest left part of the corpus un indexed. Presents as "it used to know this" or a sudden recall drop with no code change.

The through line: the same symptom, a wrong answer, maps to any of these, and they live in different stages. You cannot fix by symptom. You must classify first.

The triage sequence.

The first fifteen minutes have a fixed order, and the order exists because each step cheaply rules out a whole stage so the next step searches a smaller space.
Make it a golden case first (2 min). Capture the exact failing query and its expected answer into your eval set. You cannot debug a moving target, and "I fixed it" is meaningless without a case that proves it. This also converts a one off complaint into a permanent regression guard.
Split retrieval from generation, the single most important cut (5 min). Run generation eval on the failing case and read faithfulness against context recall. High context recall + low faithfulness = the chunk was there and the model ignored it becomes grounding failure, go to the prompt. Low context recall = the chunk wasn't there becomes retrieval miss, go to the retriever. This one comparison decides which half of the pipeline you spend the next hour in. Doing anything before this cut risks fixing the wrong layer entirely.
If retrieval side: check the store's health before its algorithm (3 min). Confirm the corpus is the corpus you think, vector count matches the last ingest, spot checked IDs resolve. A shocking fraction of "retrieval got worse" is really "the last ingest half failed." Ruling this out costs one query and saves you from tuning knobs on a broken index.
Drop to the retrieval debugger notebook (5 min). Embed the failing query by hand and dump top N with raw scores. Gold chunk present high becomes downstream (reranker/assembly). Present low becomes embedding/chunking. Absent becomes chunking/ingestion. Three lines of output collapse the search space to one stage.

The logic of the order: step 2 halves the problem, step 3 rules out the cheapest and most common retrieval side cause, step 4 pinpoints the exact stage within the surviving half. You never tune before you've localized.

Localizing the fault.

RAG is a linear chain, which is a gift, you can bisect it. The strategies:
Bisect the pipeline at the retrieval/generation seam. This is the master cut (triage step 2). Everything upstream of the seam is "did the right context arrive"; everything downstream is "did the model use it." Establish which side owns the bug before subdividing.
Bisect the retriever by injecting the gold chunk. Manually place the known correct chunk directly into the context and regenerate. If the answer is now right, retrieval was the whole problem and the generator is fine, you've proven the fault is upstream without touching a single embedding. If it's still wrong, you have a grounding failure and just saved yourself a fruitless retrieval investigation.
Bisect dense vs. sparse. On a hybrid system (L06), run dense only and BM25 only separately. If BM25 finds the chunk and dense doesn't, it's an exact term/embedding problem (rare acronym, product code, number); if dense finds it and BM25 doesn't, it's a phrasing/conceptual gap. The RRF fusion was hiding which retriever was carrying the query.
Bisect before/after the reranker. Compare top N (pre rerank) against top K (post rerank) for the gold chunk. Present in N, absent in K = the reranker demoted it, the reranker is the bug, not the retriever.
Bisect the corpus by query type. Run the eval harness sliced by bucket (exact term / conceptual / multi hop / out of corpus). A failure confined to one bucket names the fix: exact term collapse becomes add sparse retrieval; multi hop collapse becomes the query needs decomposition or GraphRAG, not better chunks.
Bisect the timeline. Diff retrieved chunk ID sets between a known good eval run and the current one. The chunks that fell out trace directly to whatever config changed between the runs.

The unifying idea: every bisection removes a stage from suspicion at the cost of one experiment. Injecting the gold chunk is the highest leverage of these, it cleanly separates "wrong context" from "wrong use of context" in a single regeneration.

The hard bugs.

The stale/poisoned source that passes every metric. A document was updated; the old chunks were never deleted; retrieval returns the outdated chunk; the model faithfully reports it. Faithfulness = green, context recall = green, answer = wrong. No retrieval or grounding metric can catch this because the model is being faithful, to bad data. How a staff engineer corners it: you stop trusting faithfulness and check the chunk's provenance metadata, source timestamp, document version. The tell is a faithful answer that's factually stale. The systemic fix is a freshness policy and delete and reinsert on document update (L10), plus surfacing source timestamps into the answer so staleness is visible, not silent.

Lost in the middle. The gold chunk is in the context, retrieval eval is perfect, and the answer is still wrong, because the chunk landed in the middle of a long context block where models measurably underweight it (L07). This bug is invisible to everything that stops at chunk IDs. How you corner it: you must log and inspect the verbatim assembled prompt including final chunk order, then re run with the gold chunk moved to the front or end. If the answer flips to correct, you've proven a positional failure, fix by ordering most relevant chunks first and last and tightening the token budget so the middle isn't a dumping ground.

The filtered ANN heisenbug. Retrieval works in your notebook (no filter) and fails in production (with a metadata filter), or fails intermittently as the corpus grows. The filter is being applied after approximate search, silently excluding the true match when it falls outside the approximate candidate set (L05). It reproduces only under the exact filter + corpus size conditions, which is why it feels non deterministic. How you corner it: reproduce with the filter explicitly present, then check whether your store pre filters at the index level or post filters. The fix is architectural (a store/config that pre filters), not a knob tweak.

The query/document phrasing gap. A whole class of user phrasings retrieves nothing, while a verbatim sentence from the source retrieves the chunk perfectly. The embedding space simply places the user's words far from the document's words. It hides because your golden set was authored by someone who phrased queries like the documents. How you corner it: in the debugger notebook, score the user phrasing against a verbatim gold sentence. If verbatim works and natural phrasing doesn't, it's a phrasing gap, the fix is query rewriting, multi query, or HyDE (L06), and a golden set rebuilt from real user phrasings.

The re embedding mismatch. After a partial embedding model migration, some vectors were produced by the old model and some by the new one, sharing an index. Similarity across the two populations is meaningless, so retrieval degrades in a way that correlates with which documents were re embedded, an incomprehensible, document dependent failure. How you corner it: you check the per vector model/config metadata (which is exactly why tools.md insists you record it at write time). The tell is that recall is fine for recently ingested docs and broken for old ones, or vice versa. The fix is a full, atomic re embed, never a mixed index.

False trails.
"The model is hallucinating, so it's a model problem." Usually it's a retrieval miss, the model had no evidence and filled the void. Reaching for a better model, lower temperature, or sterner prompt wastes days on a retrieval bug. Run the retrieval/generation split before believing the model is at fault.
"Recall dropped, so our retrieval algorithm regressed." More often the index is stale or a half failed ingest left documents un indexed. Check corpus health before touching ef search/nprobe/chunking.
"Faithfulness is high, so the answer is correct." Faithfulness only means the answer matches the retrieved context. If the context is stale, wrong, or conflicting, a perfectly faithful answer is perfectly wrong. High faithfulness with failing correctness points at source quality, not the model.
"The top MTEB model will fix our recall." Leaderboard rank is an average across domains; it frequently loses to a domain fit model on your corpus, and switching costs a full re embed. Benchmark on your own golden set before migrating.
"Adding a reranker will improve quality." A reranker can demote the gold chunk below the top K cutoff on out of distribution queries. If quality dropped after you added one, the reranker is a prime suspect, not an assumed improvement.
"It works in my notebook." The notebook query has no metadata filter and runs against a small local index. Production has both, the filtered ANN trap and scale dependent ANN recall live precisely in the gap between the two environments.

When to stop debugging.

Root causing a silent RAG degradation can take hours, and hours of degraded or hallucinated answers is real harm, to users trusting the output and to the product's credibility. A staff engineer knows when to stop diagnosing and start stabilizing.

Mitigate first / rollback first triggers. If the failure is widespread (a whole query class or a large traffic share affected) rather than a single query, or if the answers are confidently wrong on a high stakes domain (anything users act on, medical, legal, financial, safety), stabilize immediately. The cheapest stabilizers, in order: roll back the last change (new embedding model, chunking config, index rebuild, prompt edit) if the regression correlates with a deploy, this is almost always right when a green system just went red. If rollback isn't clean, raise the abstention threshold so the system refuses ("the provided documents do not contain this information") rather than hallucinates, a correct refusal is vastly less harmful than a confident fabrication in any domain where the answer is trusted. As a last resort, route the affected query class to a safe fallback (a human, a canned response, or plain search) until the root cause is fixed.

Preserve evidence while you stabilize. Rolling back must not erase the crime scene. Before or as you roll back: snapshot the failing queries and their full traces (raw query, top N with scores, assembled prompt, answer) into the golden set; record the exact config that was live during the failure (embedding model, chunk params, index knobs, prompt version); and keep the bad index/version rather than overwriting it, so you can reproduce off line. The discipline is that stabilization changes what production serves, not what you can still investigate, you mitigate on the hot path and root cause on a preserved copy. Then the fix ships behind the eval gate that the new golden case now guards, so the same failure can never silently return.

See also.
Tools, the instruments this playbook drives
Concepts ladder, the stages and contracts being debugged
L08: evaluation, retrieval and answer quality, the metrics that make failures measurable
L09: hallucination control and failure modes, the failure taxonomy in depth./llm app evaluation/ index.md, eval discipline for LLM apps./incident response/ index.md, the mitigate first / preserve evidence stance, generalized


Part 16. Tools.

RAG: Tools.
The staff engineer's instrument panel for a retrieve then generate system, the handful of instruments that turn "the answer was wrong" into "the reranker dropped the gold chunk from position 3 to position 40."

A RAG pipeline is a chain of stages with strict data contracts (see concepts.md): chunk becomes embed becomes index becomes retrieve becomes rerank becomes assemble becomes generate. The defining property of the domain is that quality failures are silent, nothing crashes, a fluent answer still comes out, and the only signal that retrieval collapsed is a number in an eval report or a customer complaint. Your tools therefore aren't debuggers in the stack trace sense. They are measurement instruments and stage probes: things that let you see what each contract actually passed downstream, and score whether it was any good. This page is the panel. Learn what each dial reads before the incident, not during it.

The toolbox at a glance.

Core tools, deeply.

The retrieval eval harness.

What it is. A batch runner that takes your golden set, queries paired with the chunk(s) that should be retrieved, pushes each query through the live retriever, and computes recall@k, precision@k, MRR, NDCG, and hit rate (the metric definitions live in L08). It answers the single most important diagnostic question in the domain, and it answers it about the retrieval layer in isolation, before the generator gets a chance to mask or invent.

How a staff engineer actually uses it. Not as a leaderboard number. The tutorial usage is "run it, get recall@10 = 0.82, feel good." The staff usage is to slice. You bucket the golden set by query type, exact term, conceptual, multi hop, out of corpus, and read recall per bucket, because an aggregate of 0.82 routinely hides an exact term bucket sitting at 0.4 that a hybrid search fix would rescue. You also run it as a gate in CI: every change to chunking, embedding model, or index config re runs the harness and must not regress the buckets, so a "harmless" chunk size tweak can't quietly cost you five points of recall in production. The harness is what makes the pipeline a system you can change safely rather than a black box you're afraid to touch.

Power move. Keep the retrieved chunk IDs from every eval run, not just the scores. When recall drops, diff the retrieved ID sets between the good run and the bad run, you instantly see which chunks fell out and can trace them to the exact stage that changed, instead of re deriving the failure from scratch.

Blind spot. It cannot tell you whether the answer was good. A query can have recall@k = 1.0 (gold chunk present) and still produce a hallucinated answer because the model ignored the chunk. Retrieval eval measures the retriever's contract, full stop. Cross the boundary into the generator and this tool goes dark.

Generation eval / LLM as judge (RAGAS, DeepEval).

What it is. The layer that scores the answer given the retrieved context: faithfulness/groundedness (is every claim supported by a retrieved chunk?), answer relevance (did it address the question?), context precision (was the retrieved context low noise?), and context recall (did the context cover what was needed?). RAGAS supplies the metric science for batch scoring; DeepEval wraps 50+ metrics with pytest/CI integration for regression gating. Both lean on LLM as judge, a judge model scores each dimension, which makes eval tractable without hand written gold answers.

How a staff engineer actually uses it. The point of these four metrics is that they decompose a wrong answer into a stage. Faithfulness low + context recall high means the chunk was there and the model ignored it, a grounding failure, fix the prompt. Faithfulness high + correctness low means the model faithfully repeated a wrong or stale chunk, a data failure, fix ingestion. Context precision low means you're stuffing noise and inviting lost in the middle, fix retrieval/reranking. A staff engineer doesn't read these as a scoreboard; they read them as a decision tree that names which team owns the bug.

Power move. Validate the judge before you trust it. Hand label 30, 50 examples once, then measure the judge's agreement with your labels. An unvalidated LLM judge has its own bias and failure distribution, and a pipeline gated on a miscalibrated judge will happily ship regressions the judge can't see.

Blind spot. The judge inherits the blind spots of an LLM. It is weak on numeric and domain specific correctness (it will call a confidently wrong dosage or dollar figure "faithful" if it superficially matches the chunk), and it costs money and latency per eval. It measures plausibility of grounding, not ground truth.

The trace / observability layer (TruLens style, OpenTelemetry).

What it is. Per request instrumentation that records each stage as a span: the raw query, the transformed query, the top N candidates with scores, the reranked top K, the assembled prompt, and the final answer, with feedback functions (faithfulness, relevance) attached inline. TruLens pairs feedback functions with tracing for exactly this; a plain OpenTelemetry setup over your own pipeline gets you the spans.

How a staff engineer actually uses it. This is the tool for the single bad answer a customer reported, the one that doesn't reproduce in aggregate. You pull the trace and walk the contracts in order: was the query embedded on the right (query vs. document) path? Did the gold chunk appear in top N and then get dropped by the reranker, or was it never retrieved? Did prompt assembly truncate it out under the token budget? The trace turns "the answer was wrong" into "stage 5 dropped it," which is the entire game.

Power move. Log the assembled prompt verbatim, including final chunk order. Lost in the middle (L07) means the difference between a right and wrong answer is often where the gold chunk landed in the context block, a fact invisible unless you captured the actual assembled string, not just the chunk IDs.

Blind spot. Tracing shows you what happened on one request, never what typically happens. One trace is an anecdote. Reasoning about the distribution, is this the dominant failure or a one off?, requires the eval harness, not the trace.

The retrieval debugger notebook.

What it is. A throwaway scratch cell that does the rawest possible thing: embed a query by hand, run the nearest neighbor search directly against the store, and print the top N chunks with their similarity scores and metadata, before any reranker, fusion, or prompt assembly reorders or hides them.

How a staff engineer actually uses it. It's the "why didn't it find X" workhorse. You paste the failing query, look at the scores, and one of three things is instantly visible: the gold chunk is present with a high score (so the bug is downstream, reranker or prompt), present with a low score (an embedding/chunking problem, the meaning didn't survive), or absent entirely (a chunking or ingestion miss, it's not even in the index the way you think). Three lines of output collapse a huge search space.

Power move. Also embed a paraphrase of the query and a known good sentence lifted verbatim from the gold document, and compare their scores. If the verbatim sentence retrieves the chunk but the user's phrasing doesn't, you've localized a query/document phrasing gap, the precise problem HyDE and query rewriting (L06) exist to solve.

Blind spot. It works one query at a time and reflects your intuition about what "should" match. It is not a measurement; a chunk that looks obviously relevant to you may be noise to the metric. Use it to form hypotheses, then confirm on the harness.

The vector store query/explain surface.

What it is. The store's own operational instruments, metadata filter execution, index statistics (vector count, index type, M/ef search or nprobe settings), and raw distance dumps. Every store in the L05 landscape (pgvector, Qdrant, Weaviate, Milvus, Pinecone) exposes some form of this.

How a staff engineer actually uses it. Two questions dominate. First, the filtered ANN trap: a metadata filter ("only 2025 contracts") applied after approximate search can silently exclude the true match if it wasn't in the approximate candidate set, so you check whether your store pre filters at the index level or post filters, because that architectural detail decides whether your filters are safe. Second, index health: is the vector count what you expect after the last ingest (an incremental ingestion bug shows up as a stale or missing count), and are the ANN knobs set where you think? A recall drop with no code change is often an index that silently rebuilt with looser settings.

Power move. Before trusting any recall number, confirm the corpus you're querying is the corpus you think, count vectors and spot check a few IDs against source. A shocking share of "retrieval got worse" incidents are really "the last ingest half failed and 20% of documents aren't indexed."

Blind spot. The store knows vector geometry and metadata. It has no concept of relevance, it will happily return the nearest vectors to a query that were embedded by the wrong model, or chunked so badly the text is meaningless. Distance is not correctness.

The embedding benchmark rig.

What it is. A harness that runs your golden set through candidate embedding models and reports recall@k / hit rate per model, the on your corpus answer to the question the MTEB leaderboard only answers on average.

How a staff engineer actually uses it. As the antidote to leaderboard driven decisions. The top MTEB model is an average over many domains and rarely the right pick for yours (L04). You run two or three candidates against your real queries and produce an accuracy per dollar decision, weighing domain fit, dimensionality (and whether MRL truncation buys you cost savings without losing recall), and, the cost everyone forgets, that switching models means re embedding the entire corpus. The rig is what makes that a data backed decision instead of a vibe.

Power move. Include the incumbent model in every benchmark as the baseline, and only switch if a challenger beats it by a margin that clears the re embedding cost and migration risk. A 1 point recall gain rarely justifies re indexing millions of vectors.

Blind spot. It measures retrieval quality, not the downstream answer, and only over the queries in your golden set. If your golden set under samples a real query type, the "winner" may lose on production traffic you never tested.

The reranker inspector.

What it is. A view of the cross encoder's scores on each (query, candidate) pair, so you can see how reranking reordered the fused top N into the final top K (L06).

How a staff engineer actually uses it. To answer "did the reranker earn its 100, 400ms?" You watch what it did to the gold chunk: promoting a gold chunk from rank 30 to rank 3 is the reranker doing its job; demoting a gold chunk that hybrid search had at rank 4 down below the top K cutoff is the reranker actively hurting you, which happens with domain mismatch or degenerate query types. You tune the N becomes K ratio against the latency budget with this view open.

Power move. Compare final answer quality with the reranker off on your eval set. Teams add rerankers reflexively; the inspector plus a no reranker eval run tells you whether it's a precision win or just latency you're paying for nothing.

Blind spot. A cross encoder score is the model's opinion, not truth, it can confidently misrank on out of distribution queries, and the inspector shows you the score, not whether the score was right.

The chunk visualizer.

What it is. A rendering of your chunker's output over the source documents, boundaries, overlaps, and attached metadata (source, page, section, timestamps) drawn in place.

How a staff engineer actually uses it. The chunk is the unit of retrieval; if the answer spans a bad boundary it can never be retrieved (L03). When recall is low and the debugger notebook shows the gold chunk "absent or mangled," you render the source region and look at where the boundary actually fell, mid sentence, splitting a table from its header, orphaning a pronoun from its referent. This is how you decide between fixed size, recursive, structure aware, semantic chunking, or a contextual retrieval/late chunking fix.

Power move. Render the metadata alongside the text, not just the boundaries. A chunk with the right text but a missing or wrong section/source tag will break metadata filtered retrieval and citations downstream even though the text looks perfect.

Blind spot. It shows structure, not retrievability. Boundaries can look clean and recall can still be poor because the embedding model doesn't capture your domain's semantics, a chunking view can't see an embedding problem.

The golden eval set.

What it is. Not a runtime tool, the substrate every measurement tool above reads from. A curated corpus of queries paired with gold chunks and/or gold answers, sampled to cover in corpus, out of corpus, multi hop, and exact term query types in roughly the proportion your real traffic hits them.

How a staff engineer actually uses it. As the definition of "correct" for the whole system. Its composition is your quality policy: if it under samples out of corpus queries, your abstention behavior goes untested and over refusal (or worse, hallucination) ships. A staff engineer treats the golden set as a living asset, every real production failure gets distilled into a new golden case so the same bug can never regress unnoticed, and the set is rebuilt whenever the corpus changes materially.

Power move. Mine the golden set from real logged failures, not from imagination. Hand authored queries encode what you think users ask; production logs encode what they actually ask, including the messy phrasings and out of scope questions that break systems.

Blind spot. Every number you trust is only as representative as this set. A golden set that doesn't match the production query distribution gives you confident, precise, wrong measurements, the most dangerous failure mode of all, because it feels like rigor.

Choosing under pressure.

"An answer was wrong and a customer noticed." Trace first (the single request), not the harness. Pull the one request's spans and walk the contracts in order to localize the stage, then reproduce it as a golden case and confirm on the harness whether it's systemic. One anecdote becomes one localized stage becomes is it the distribution?

"Recall dropped after a deploy." Store health check first. Before blaming code, confirm the index count and knobs (ef search/nprobe/M) are what you expect, half failed ingests and silent index rebuilds cause more "retrieval regressions" than algorithm changes do. Only once the store is confirmed healthy do you diff retrieved ID sets on the harness.

"Answers are fluent but hallucinating." Generation eval first, specifically faithfulness vs. context recall. That one comparison splits the two utterly different bugs, the model ignoring a present chunk (prompt fix) versus the chunk never being retrieved (retrieval fix). Reaching for prompt tweaks before you've made this split is how teams burn a week fixing the wrong layer.

"We're choosing/switching an embedding model." Benchmark rig on your own corpus, incumbent included as baseline. Never the MTEB leaderboard, and never without pricing the re embedding migration into the decision.

Setup that pays rent.

The incident is not the time to add logging. RAG's silent failure nature makes pre instrumentation non negotiable, you cannot retroactively trace a request whose stages you never recorded.
Stand up the golden eval set on day one, before you optimize anything. Without it, every "improvement" is a guess and every regression is invisible. It is the single highest leverage artifact in the whole system, and it only gets more expensive to build the longer you wait, because you'll be reconstructing "what correct meant" from memory.
Instrument every stage as a span from the start, capturing raw query, transformed query, top N candidates with scores, reranked top K, the verbatim assembled prompt, and the final answer. Retrofitting this mid incident means you can't diagnose the failure that's happening right now.
Wire the retrieval + generation eval into CI as a gate so chunking, embedding, and index changes can't silently regress recall or faithfulness. Pick per bucket thresholds, not a single aggregate that hides a collapsed query type.
Persist retrieved chunk IDs and scores for a sampled slice of production traffic. This is what lets you build golden cases from real failures and diff good vs bad runs later, the data you most wish you had is the data you have to start collecting before the incident.
Validate your LLM judge once, and re validate when you change judge models. A gate built on an uncalibrated judge is theater.
Record which embedding model and chunking config produced each vector. When you eventually migrate, this is the difference between a clean re embed and a corpus of mixed, silently incompatible vectors.

See also.
Debugging at Staff Level, using these instruments to corner the hard bugs
Concepts ladder, the stages and contracts these tools measure
Dictionary, every term used here./llm app evaluation/ index.md, eval discipline beyond retrieval./llm app patterns/ index.md, where RAG sits among LLM app architectures./ai safety and guardrails/ index.md, grounding and abstention as safety controls


Part 17. Dictionary.

RAG Dictionary, Retrieval Augmented Generation.

A to Z glossary of every term of art used in RAG systems. Entries are alphabetically sorted. Each definition is plain language first, with a brief example where it helps clarify. Numbers cited for benchmarks (recall thresholds, dimensionality ranges, etc.) are representative; check current library and model documentation for authoritative figures.

A.

Abstention
The behavior of an LLM declining to answer when retrieved context does not contain sufficient evidence, rather than guessing or hallucinating. A well tuned RAG system instructs the model to say "I don't know" or "the documents don't cover this" instead of fabricating a plausible sounding answer.

Agentic RAG
A RAG architecture in which an LLM agent actively decides when to retrieve, what query to issue, which tool to call, and whether to retrieve again after inspecting intermediate results. Unlike a static pipeline that always runs one fixed retrieval step, an agentic loop can plan multi step strategies, reflect on partial answers, and abandon retrieval if the context is already sufficient. See also: Corrective RAG, Multi hop retrieval.

Approximate Nearest Neighbor (ANN)
A family of algorithms that find vectors close to a query vector without comparing every vector in the index. ANN trades a small accuracy loss (some true neighbors may be missed) for dramatic speed gains, typically orders of magnitude faster than exact brute force search. Quality is measured by Recall@k. Major ANN strategies include graph based (HNSW), cluster based (IVF), and product quantization. See also: HNSW, IVF, Recall@k.

Answer Relevance
A RAG evaluation metric measuring how well the generated answer actually addresses the user's question, independent of whether that answer is factually grounded. High answer relevance but low faithfulness means the model gave a related sounding answer that isn't supported by the retrieved chunks. Computed in RAGAS via semantic similarity between the answer and the original query.

B.

Bi encoder
A neural architecture that encodes a query and a document independently, each through a separate (or shared weight) transformer, producing one vector per input. Because document vectors can be precomputed at index time, bi encoders scale to millions of documents; query time cost is just one forward pass plus a vector lookup. Bi encoders power dense retrieval but sacrifice the deep query document interaction that cross encoders provide. See also: Cross encoder, Dense retrieval.

BM25
Best Match 25, a probabilistic sparse retrieval scoring function that ranks documents by term frequency, inverse document frequency, and document length normalization. BM25 excels at exact keyword and named entity matches (e.g., product IDs, proper nouns) but does not understand synonyms or paraphrase. It is the backbone of classic search engines (Elasticsearch, Solr) and the sparse leg of Hybrid search.

C.

Chunk
A contiguous slice of text extracted from a source document and stored as an independently retrievable unit. Each chunk is typically embedded as one vector. Chunks are the atomic unit of a RAG knowledge base; their size and boundaries directly control retrieval quality and context coherence.

Chunk overlap
The number of tokens or characters shared between adjacent chunks. Adding overlap (e.g., the last 10, 20% of one chunk is repeated at the start of the next) ensures that sentences or ideas that straddle a boundary are not silently truncated. Too much overlap inflates the index; too little causes missing context at seams.

Chunking
The process of splitting source documents into chunks before embedding and indexing. Strategy choices, chunk size, overlap, splitting unit, whether to respect document structure, significantly affect both retrieval recall and the coherence of the context fed to the LLM. Common strategies include fixed size splits, recursive character splitting, semantic chunking, and late chunking.

Citation / Attribution
The practice of linking each claim in a generated answer back to the specific source document (and often the specific chunk or passage) that supports it. Citations allow users to verify answers, help auditors trace AI reasoning, and are a prerequisite for compliance in regulated domains.

Context engineering
The discipline of deliberately constructing the content, structure, and ordering of the prompt context, including retrieved chunks, system instructions, examples, and metadata, to maximize LLM output quality. Context engineering is the broader craft within which RAG is one technique; it encompasses decisions about what to include, what to omit, and how to arrange information given context window limits and lost in the middle effects.

Context precision
A RAG evaluation metric measuring the proportion of retrieved chunks that contain information relevant to the query. High precision means the retriever is not polluting the context with off topic passages that dilute the relevant signal and waste context window space.

Context recall
A RAG evaluation metric measuring how much of the information needed to answer the query is present in the retrieved chunks. Low recall means the retriever missed key passages; the LLM may then hallucinate the missing pieces or abstain.

Context stuffing
The practice of inserting as many retrieved chunks as possible into the prompt in an attempt to maximize the chance that the answer is present. While long context models make this increasingly feasible, stuffing can harm performance due to the lost in the middle effect and increases latency and cost.

Context window
The maximum number of tokens a language model can process in a single inference call, spanning the system prompt, retrieved context, conversation history, and the model's own output. Context window size determines how many chunks can be sent to the LLM at once. Models differ widely in context window size; check current model documentation for exact limits.

Contextual retrieval
A chunking and indexing technique (popularized by Anthropic in 2024) that prepends a short, LLM generated summary of where each chunk sits within its source document before embedding it. This extra context makes the chunk's embedding more informative, reducing retrieval failures caused by chunks that are ambiguous when read in isolation. Often combined with BM25 for further gains.

Corrective RAG (CRAG)
A RAG pattern that evaluates retrieved documents before generating an answer, and if the retrieved context is judged insufficient or irrelevant, triggers a corrective step, such as web search, re querying with a refined query, or flagging the result as uncertain. CRAG addresses the "garbage in, garbage out" failure mode where a naive pipeline answers confidently from bad context.

Cosine similarity
A measure of the angle between two vectors, computed as the dot product of their unit normalized forms. Values range from −1 (opposite direction) to 1 (identical direction), with 0 indicating orthogonality. Cosine similarity is the default distance metric for comparing query and document embeddings in dense retrieval because it ignores vector magnitude and focuses purely on directional alignment.

Cross encoder
A neural architecture that takes a query and a document concatenated together as a single input, allowing the model to attend across both simultaneously before producing a relevance score. Cross encoders are far more accurate than bi encoders but cannot precompute document representations, making them O(n) at query time and too slow for first pass retrieval over large corpora. They are used exclusively in the reranking stage over a small candidate set. See also: Reranking, Bi encoder.

D.

Dense retrieval
A retrieval approach that represents both queries and documents as dense floating point vectors (embeddings) and finds matches by vector similarity. Contrasts with sparse retrieval (BM25), which uses high dimensional, mostly zero term frequency vectors. Dense retrieval captures semantic similarity, synonyms and paraphrases match, but can underperform on exact keyword lookup. See also: Bi encoder, Embedding.

Dimensionality
The number of floating point values in an embedding vector. Higher dimensionality can capture more nuanced semantic distinctions but increases memory, storage, and computation costs. Common embedding dimensions range from 384 to 3072 depending on the model. Matryoshka embeddings allow the same model to produce useful vectors at multiple truncated dimensions.

Dot product
The sum of element wise products of two vectors. When both vectors are unit normalized, the dot product equals cosine similarity. Some vector stores offer dot product similarity as a faster alternative when embeddings are pre normalized, avoiding the explicit normalization step.

E.

Embedding
A dense vector representation of a piece of text (or other data) that encodes its semantic meaning as a point in a high dimensional space. Texts with similar meanings land near each other in this space, enabling similarity search. Embeddings are the foundation of dense retrieval: each chunk is embedded at index time, and each query is embedded at query time.

Embedding model
A neural network trained specifically to produce embeddings, typically a transformer encoder fine tuned with contrastive losses on pairs of semantically similar and dissimilar texts. Examples include OpenAI's text embedding 3 series, Cohere Embed v4, and open source models like BGE and Nomic Embed. Performance is benchmarked on MTEB.

F.

Faithfulness / Groundedness
The degree to which every claim in a generated answer can be directly verified from the retrieved context. A faithful answer contains no information beyond what the chunks support. In RAGAS, faithfulness is computed as the fraction of claims in the answer that are entailed by the retrieved passages. Faithfulness failures are the most dangerous RAG failure mode because they look correct but aren't.

G.

Golden eval set
A hand curated dataset of (query, ideal answer, relevant document) triples used as the ground truth for evaluating a RAG pipeline. Building a golden set is expensive but necessary for trustworthy offline evaluation; automated metrics like RAGAS use it to compute MRR, NDCG, context recall, and faithfulness scores.

GraphRAG
A RAG variant that structures the knowledge base as an entity relationship graph rather than a flat collection of text chunks. At retrieval time, graph traversal can follow relationships between entities, enabling multi hop reasoning and theme level summarization across a corpus. Microsoft's GraphRAG (open sourced in 2024) popularized query focused summarization by exploiting graph community structure. Useful for knowledge intensive tasks that span multiple documents.

Grounding
The general property of an LLM's output being tied to, and verifiable against, external evidence. In RAG specifically, grounding means the answer is derived from retrieved documents rather than solely from the model's parametric memory. Grounding reduces hallucination and enables citation.

H.

Hallucination
The generation of text that is factually incorrect, unsupported by context, or entirely fabricated, stated with apparent confidence. Hallucination arises because LLMs learn statistical patterns rather than factual databases; they can produce fluent, plausible sounding sentences about things that aren't true. RAG reduces hallucination by supplying relevant facts as context, but does not eliminate it, models can still ignore context or misinterpret it.

HNSW (Hierarchical Navigable Small World)
A graph based ANN index algorithm that builds a multi layer proximity graph: upper layers have fewer nodes with long range links for fast coarse navigation, lower layers have dense local connections for precision. HNSW offers very high recall at query time and fast insertion, at the cost of higher memory usage than cluster based indexes. It is the default index type in most production vector stores (Pinecone, Weaviate, Qdrant, pgvector).

Hybrid search
A retrieval strategy that runs sparse (BM25) and dense (embedding) searches in parallel and merges the results. Hybrid search captures both exact keyword matches (sparse strength) and semantic similarity (dense strength), outperforming either alone on most real world queries. Results from both systems are fused using Reciprocal Rank Fusion or learned weighting. See also: BM25, Dense retrieval, Reciprocal Rank Fusion (RRF).

HyDE (Hypothetical Document Embeddings)
A query expansion technique that prompts an LLM to generate a hypothetical "ideal" answer document for the query, without concern for factual accuracy, then embeds that hypothetical document and uses it as the retrieval query. The intuition is that the hypothetical document's embedding lands closer to relevant real documents than the short, often sparse original query embedding does. Effective for short or abstract queries, though it adds one LLM call to the retrieval path.

I.

Incremental ingestion
The process of adding new or updated documents to an existing index without reprocessing the entire corpus. Practical for production systems where the knowledge base changes continuously (new articles, updated policies, fresh product data). Requires careful handling of document versioning and stale chunk deletion.

Index
The data structure that organizes embedded vectors (and associated metadata) for fast similarity lookup at query time. An index can be an in memory flat scan, an ANN structure (HNSW, IVF), or a combination. "Index" is sometimes used loosely to mean the entire vector store. See also: Vector store / vector database, ANN.

Index poisoning
An adversarial attack in which malicious documents are injected into the RAG knowledge base so that the retriever surfaces them in response to targeted queries. The poisoned chunks then manipulate the LLM's output, analogous to prompt injection but targeting the retrieval layer. A key security consideration for public or user contributed knowledge bases.

IVF (Inverted File Index)
A cluster based ANN algorithm that partitions vectors into k clusters (via k means or similar), stores an inverted list per cluster, and at query time searches only the closest n probe clusters. IVF is fast and memory efficient but can miss neighbors that straddle cluster boundaries; recall can be improved by increasing n probe at the cost of speed. Often combined with product quantization (IVF PQ) to further compress storage.

K.

Knowledge cutoff
The date beyond which an LLM's parametric knowledge contains no information, because training data was collected before that point. A model with a 2024 knowledge cutoff cannot answer questions about 2025 events from memory. RAG addresses the cutoff problem by retrieving up to date documents at inference time.

L.

Late chunking
A chunking technique that embeds an entire document (or large passage) in one forward pass through the embedding model, then pools token level embeddings to produce chunk level vectors. This preserves cross chunk context in the embeddings, earlier tokens influence later ones, unlike the standard approach of embedding each chunk independently. Introduced by JinaAI; requires an embedding model that supports long context input.

Latency budget
The maximum tolerable end to end response time for a RAG query, apportioned across pipeline stages: query embedding, ANN lookup, reranking, LLM generation, and network overhead. Latency budget analysis drives architectural decisions such as whether to use a cross encoder reranker (slower, more accurate) or a lighter bi encoder second pass.

LLM as judge
An evaluation pattern in which a capable LLM (often a frontier model) is used to score RAG system outputs, rating faithfulness, answer relevance, or factual correctness, in lieu of human annotators or rule based metrics. LLM as judge scales cheaply and correlates reasonably well with human judgment, but is susceptible to biases (verbosity preference, self preference) and is not a substitute for a golden eval set.

Long context
Describes models or architectures capable of processing very large context windows (tens of thousands to millions of tokens). Long context models reduce pressure on the RAG chunking and retrieval strategy, in principle you could stuff an entire document, but the lost in the middle phenomenon means raw stuffing is not always effective. Retrieval remains useful even with long context models to focus attention on the relevant subset.

Lost in the middle
An empirical failure mode where LLMs tend to under utilize information placed in the middle of a long context, while better attending to the very beginning and end. First described in a 2023 Stanford/UC Berkeley paper. Mitigated by placing the most critical chunks first and last, and by reranking to surface the best evidence before insertion.

M.

Matryoshka embeddings
Embeddings produced by models trained with Matryoshka Representation Learning (MRL), a technique that enforces the property that the first N dimensions of the full vector form a useful lower dimensional representation on their own. Named after the Russian nesting dolls. This means a single model can produce 3072 dim embeddings for maximum quality or 256 dim embeddings for minimum cost, without retraining, allowing operators to trade accuracy for storage and speed. Now the standard in most frontier embedding models.

Metadata filtering
The use of structured metadata fields (document date, author, category, language, etc.) stored alongside vectors to pre filter or post filter retrieval results before or after ANN search. Filtering narrows the search space to semantically relevant candidates and prevents the retriever from returning chunks from irrelevant data partitions (e.g., returning French language results to an English query).

MRR (Mean Reciprocal Rank)
An information retrieval metric that averages, across queries, the reciprocal of the rank at which the first relevant document appears. MRR = 1/k if the first relevant result is at rank k. An MRR of 1.0 means the top result is always relevant; 0.5 means the first relevant result is on average at rank 2. Used to evaluate retriever quality in RAG pipelines.

MTEB (Massive Text Embedding Benchmark)
An open, multi task benchmark for evaluating text embedding models across dozens of tasks (retrieval, reranking, classification, clustering, semantic similarity, etc.) and multiple languages. The public MTEB leaderboard is the standard reference for comparing embedding models. Top performing models change frequently; check huggingface.co/spaces/mteb/leaderboard for current standings.

Multi hop retrieval
A retrieval strategy that chains multiple retrieval steps, where the result of one lookup informs the query for the next. Required for questions whose answer depends on combining facts from separate documents (e.g., "Who founded the company that acquired Acme Corp?", step 1 finds the acquirer, step 2 finds the founder). Multi hop retrieval is naturally expressed in agentic RAG but can also be implemented in structured pipeline graphs.

Multi query retrieval
A query expansion strategy that uses an LLM to generate several paraphrases or sub questions from the original user query, runs retrieval for each, and deduplicates and merges the results. The intuition is that different phrasings match different chunks; combining them improves recall. The merged candidate set can then be passed to a reranker.

N.

NDCG (Normalized Discounted Cumulative Gain)
An information retrieval metric that rewards retrievers for placing more relevant documents higher in the ranked list, with a logarithmic discount for lower positions. NDCG ranges from 0 to 1; a score of 1 means the perfect ranking. Unlike MRR, NDCG accounts for graded relevance (a chunk can be highly relevant, partially relevant, or irrelevant) and evaluates the full ranking rather than just the first hit.

Non parametric / external knowledge
Information that lives outside the model's weights, in a document store, database, or real time API, and is retrieved at inference time. Non parametric knowledge can be updated without retraining: add new documents to the index and the system can immediately answer questions about them. RAG is fundamentally a technique for blending an LLM's parametric knowledge with non parametric external sources.

P.

Parametric knowledge
The factual information, world knowledge, and language patterns encoded in an LLM's trained weights. Parametric knowledge is fixed at training time and cannot be updated without retraining or fine tuning. It is the "what the model remembers", as opposed to non parametric knowledge injected at inference time via RAG.

Q.

Query rewriting / expansion
Transforming the raw user query into one or more alternative formulations better suited to retrieval. Includes spelling correction, rephrasing for keyword density, generating sub questions, adding domain specific synonyms, or using HyDE. Query rewriting addresses the vocabulary mismatch problem: users phrase questions colloquially, but documents use formal or technical language.

R.

RAGAS
An open source framework for reference free evaluation of RAG pipelines. RAGAS computes a suite of metrics, faithfulness, answer relevance, context precision, context recall, using LLM as judge techniques that do not require human annotation for every test case. The framework has expanded to include multimodal metrics, response groundedness, and rubric based scoring. See ragas.io for the current metric catalog.

Recall@k
The fraction of truly relevant documents that appear in the top k results returned by a retriever. A Recall@10 of 0.9 means 90% of the gold standard relevant documents were found in the first 10 results. The primary quality metric for evaluating ANN indexes and dense retrievers; higher k improves recall at the cost of passing more candidates to downstream stages.

Reciprocal Rank Fusion (RRF)
A score free rank merging algorithm used in hybrid search to combine results from multiple retrieval systems (e.g., BM25 and dense). Each document receives a score of 1/(k + rank) from each system, where rank is its position in that system's result list and k is a smoothing constant (commonly 60); scores across systems are summed. RRF avoids the scale incompatibility problem of directly mixing BM25 and cosine similarity scores.

Recursive character splitting
A chunking strategy that repeatedly tries to split text on a hierarchy of separators, paragraph breaks, then sentence boundaries, then whitespace, then individual characters, stopping at each level only when the chunk exceeds a size threshold. This produces chunks that respect natural language boundaries as much as possible rather than cutting at fixed character positions.

Re indexing
Rebuilding the vector index from scratch, re chunking, re embedding, and re inserting all documents. Triggered when the embedding model changes, chunking strategy is revised, or document metadata schema is updated. Re indexing is expensive for large corpora and motivates careful planning before deploying a production system.

Reranking
A second retrieval stage that takes a small candidate set (e.g., top 50 from ANN search) and re scores each candidate against the query using a more powerful but slower model, typically a cross encoder. Reranking dramatically improves precision because the cross encoder can model fine grained query document interaction, and it operates over a small enough set to be computationally feasible. The top k reranked documents are then passed to the LLM.

Retrieval Augmented Generation (RAG)
A technique that augments an LLM's generation with relevant information retrieved from an external knowledge source at inference time. The pipeline: (1) embed the user query, (2) retrieve similar chunks from a vector store, (3) insert those chunks into the LLM prompt as context, (4) generate an answer grounded in that context. RAG reduces hallucination, overcomes knowledge cutoff limitations, and enables citation. First formally described in Lewis et al. (2020) and now the dominant pattern for enterprise LLM applications.

S.

Semantic chunking
A chunking strategy that determines split boundaries by detecting semantic discontinuities in the text, e.g., comparing cosine similarity between successive sentence embeddings and splitting where similarity drops sharply. The goal is to produce chunks that each cover one coherent idea, rather than splitting arbitrary fixed sizes. Produces more semantically coherent chunks but is slower and more complex than recursive character splitting.

Sparse retrieval
Retrieval based on high dimensional, mostly zero vectors where each dimension corresponds to a term in the vocabulary. The canonical algorithm is BM25. Sparse methods are fast, exact on keywords, and interpretable, but cannot match paraphrases or understand semantic similarity. See also: Dense retrieval, Hybrid search.

T.

Top k retrieval
The retrieval of the k most similar vectors to the query vector from the index. k is a pipeline hyperparameter; too small and relevant chunks are missed; too large and irrelevant noise is passed to the LLM (or reranker), increasing latency and cost. Typical values range from 5, 100 depending on whether a reranker is present downstream.

V.

Vector
A list of floating point numbers encoding some feature of a data point. In RAG, vectors are produced by embedding models and represent the semantic content of text chunks. Two vectors are "close" if their texts are semantically similar. See also: Embedding, Cosine similarity, Dimensionality.

Vector store / vector database
A database purpose built to store and query dense vectors at scale. Core operations: insert vectors with metadata, run ANN search given a query vector, filter by metadata. Examples include Pinecone, Weaviate, Qdrant, Chroma, pgvector (PostgreSQL extension), and Milvus. Traditional relational or document databases lack efficient ANN support; vector stores fill that gap.

Notes on Currency.

Precise figures for context window sizes, embedding dimensions, MTEB scores, and RAGAS metric definitions change with each model and library release. The definitions above describe behavior as of mid 2025; verify exact parameters against current documentation before building or benchmarking a system.
