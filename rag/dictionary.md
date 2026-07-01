---
tags: [rag, nlp, ai, reference, dictionary]
---

# RAG Dictionary — Retrieval-Augmented Generation

A to Z glossary of every term of art used in RAG systems. Entries are alphabetically sorted. Each definition is plain-language first, with a brief example where it helps clarify. Numbers cited for benchmarks (recall thresholds, dimensionality ranges, etc.) are representative; check current library and model documentation for authoritative figures.

---

## A

**Abstention**
The behavior of an LLM declining to answer when retrieved context does not contain sufficient evidence, rather than guessing or hallucinating. A well-tuned RAG system instructs the model to say "I don't know" or "the documents don't cover this" instead of fabricating a plausible-sounding answer.

**Agentic RAG**
A RAG architecture in which an LLM agent actively decides when to retrieve, what query to issue, which tool to call, and whether to retrieve again after inspecting intermediate results. Unlike a static pipeline that always runs one fixed retrieval step, an agentic loop can plan multi-step strategies, reflect on partial answers, and abandon retrieval if the context is already sufficient. See also: *Corrective RAG*, *Multi-hop retrieval*.

**Approximate Nearest Neighbor (ANN)**
A family of algorithms that find vectors close to a query vector without comparing every vector in the index. ANN trades a small accuracy loss (some true neighbors may be missed) for dramatic speed gains — typically orders of magnitude faster than exact brute-force search. Quality is measured by *Recall@k*. Major ANN strategies include graph-based (*HNSW*), cluster-based (*IVF*), and product quantization. See also: *HNSW*, *IVF*, *Recall@k*.

**Answer Relevance**
A RAG evaluation metric measuring how well the generated answer actually addresses the user's question, independent of whether that answer is factually grounded. High answer relevance but low faithfulness means the model gave a related-sounding answer that isn't supported by the retrieved chunks. Computed in *RAGAS* via semantic similarity between the answer and the original query.

---

## B

**Bi-encoder**
A neural architecture that encodes a query and a document independently — each through a separate (or shared-weight) transformer — producing one vector per input. Because document vectors can be precomputed at index time, bi-encoders scale to millions of documents; query-time cost is just one forward pass plus a vector lookup. Bi-encoders power dense retrieval but sacrifice the deep query-document interaction that *cross-encoders* provide. See also: *Cross-encoder*, *Dense retrieval*.

**BM25**
Best Match 25 — a probabilistic sparse retrieval scoring function that ranks documents by term frequency, inverse document frequency, and document length normalization. BM25 excels at exact keyword and named-entity matches (e.g., product IDs, proper nouns) but does not understand synonyms or paraphrase. It is the backbone of classic search engines (Elasticsearch, Solr) and the sparse leg of *Hybrid search*.

---

## C

**Chunk**
A contiguous slice of text extracted from a source document and stored as an independently retrievable unit. Each chunk is typically embedded as one vector. Chunks are the atomic unit of a RAG knowledge base; their size and boundaries directly control retrieval quality and context coherence.

**Chunk overlap**
The number of tokens or characters shared between adjacent chunks. Adding overlap (e.g., the last 10–20% of one chunk is repeated at the start of the next) ensures that sentences or ideas that straddle a boundary are not silently truncated. Too much overlap inflates the index; too little causes missing context at seams.

**Chunking**
The process of splitting source documents into *chunks* before embedding and indexing. Strategy choices — chunk size, overlap, splitting unit, whether to respect document structure — significantly affect both retrieval recall and the coherence of the context fed to the LLM. Common strategies include fixed-size splits, *recursive character splitting*, *semantic chunking*, and *late chunking*.

**Citation / Attribution**
The practice of linking each claim in a generated answer back to the specific source document (and often the specific chunk or passage) that supports it. Citations allow users to verify answers, help auditors trace AI reasoning, and are a prerequisite for compliance in regulated domains.

**Context engineering**
The discipline of deliberately constructing the content, structure, and ordering of the prompt context — including retrieved chunks, system instructions, examples, and metadata — to maximize LLM output quality. Context engineering is the broader craft within which RAG is one technique; it encompasses decisions about what to include, what to omit, and how to arrange information given *context window* limits and *lost-in-the-middle* effects.

**Context precision**
A RAG evaluation metric measuring the proportion of retrieved chunks that contain information relevant to the query. High precision means the retriever is not polluting the context with off-topic passages that dilute the relevant signal and waste *context window* space.

**Context recall**
A RAG evaluation metric measuring how much of the information needed to answer the query is present in the retrieved chunks. Low recall means the retriever missed key passages; the LLM may then hallucinate the missing pieces or abstain.

**Context stuffing**
The practice of inserting as many retrieved chunks as possible into the prompt in an attempt to maximize the chance that the answer is present. While long-context models make this increasingly feasible, stuffing can harm performance due to the *lost-in-the-middle* effect and increases latency and cost.

**Context window**
The maximum number of tokens a language model can process in a single inference call, spanning the system prompt, retrieved context, conversation history, and the model's own output. Context window size determines how many chunks can be sent to the LLM at once. Models differ widely in context window size; check current model documentation for exact limits.

**Contextual retrieval**
A chunking and indexing technique (popularized by Anthropic in 2024) that prepends a short, LLM-generated summary of where each chunk sits within its source document before embedding it. This extra context makes the chunk's embedding more informative, reducing retrieval failures caused by chunks that are ambiguous when read in isolation. Often combined with *BM25* for further gains.

**Corrective RAG (CRAG)**
A RAG pattern that evaluates retrieved documents before generating an answer, and if the retrieved context is judged insufficient or irrelevant, triggers a corrective step — such as web search, re-querying with a refined query, or flagging the result as uncertain. CRAG addresses the "garbage in, garbage out" failure mode where a naive pipeline answers confidently from bad context.

**Cosine similarity**
A measure of the angle between two vectors, computed as the dot product of their unit-normalized forms. Values range from −1 (opposite direction) to 1 (identical direction), with 0 indicating orthogonality. Cosine similarity is the default distance metric for comparing query and document embeddings in dense retrieval because it ignores vector magnitude and focuses purely on directional alignment.

**Cross-encoder**
A neural architecture that takes a query and a document concatenated together as a single input, allowing the model to attend across both simultaneously before producing a relevance score. Cross-encoders are far more accurate than *bi-encoders* but cannot precompute document representations, making them O(n) at query time and too slow for first-pass retrieval over large corpora. They are used exclusively in the *reranking* stage over a small candidate set. See also: *Reranking*, *Bi-encoder*.

---

## D

**Dense retrieval**
A retrieval approach that represents both queries and documents as dense floating-point vectors (embeddings) and finds matches by vector similarity. Contrasts with *sparse retrieval* (BM25), which uses high-dimensional, mostly-zero term-frequency vectors. Dense retrieval captures semantic similarity — synonyms and paraphrases match — but can underperform on exact keyword lookup. See also: *Bi-encoder*, *Embedding*.

**Dimensionality**
The number of floating-point values in an embedding vector. Higher dimensionality can capture more nuanced semantic distinctions but increases memory, storage, and computation costs. Common embedding dimensions range from 384 to 3072 depending on the model. *Matryoshka embeddings* allow the same model to produce useful vectors at multiple truncated dimensions.

**Dot product**
The sum of element-wise products of two vectors. When both vectors are unit-normalized, the dot product equals *cosine similarity*. Some vector stores offer dot-product similarity as a faster alternative when embeddings are pre-normalized, avoiding the explicit normalization step.

---

## E

**Embedding**
A dense vector representation of a piece of text (or other data) that encodes its semantic meaning as a point in a high-dimensional space. Texts with similar meanings land near each other in this space, enabling similarity search. Embeddings are the foundation of dense retrieval: each chunk is embedded at index time, and each query is embedded at query time.

**Embedding model**
A neural network trained specifically to produce embeddings — typically a transformer encoder fine-tuned with contrastive losses on pairs of semantically similar and dissimilar texts. Examples include OpenAI's text-embedding-3 series, Cohere Embed v4, and open-source models like BGE and Nomic Embed. Performance is benchmarked on *MTEB*.

---

## F

**Faithfulness / Groundedness**
The degree to which every claim in a generated answer can be directly verified from the retrieved context. A faithful answer contains no information beyond what the chunks support. In *RAGAS*, faithfulness is computed as the fraction of claims in the answer that are entailed by the retrieved passages. Faithfulness failures are the most dangerous RAG failure mode because they look correct but aren't.

---

## G

**Golden eval set**
A hand-curated dataset of (query, ideal answer, relevant document) triples used as the ground truth for evaluating a RAG pipeline. Building a golden set is expensive but necessary for trustworthy offline evaluation; automated metrics like *RAGAS* use it to compute *MRR*, *NDCG*, context recall, and faithfulness scores.

**GraphRAG**
A RAG variant that structures the knowledge base as an entity-relationship graph rather than a flat collection of text chunks. At retrieval time, graph traversal can follow relationships between entities, enabling multi-hop reasoning and theme-level summarization across a corpus. Microsoft's GraphRAG (open-sourced in 2024) popularized query-focused summarization by exploiting graph community structure. Useful for knowledge-intensive tasks that span multiple documents.

**Grounding**
The general property of an LLM's output being tied to, and verifiable against, external evidence. In RAG specifically, grounding means the answer is derived from retrieved documents rather than solely from the model's parametric memory. Grounding reduces hallucination and enables citation.

---

## H

**Hallucination**
The generation of text that is factually incorrect, unsupported by context, or entirely fabricated, stated with apparent confidence. Hallucination arises because LLMs learn statistical patterns rather than factual databases; they can produce fluent, plausible-sounding sentences about things that aren't true. RAG reduces hallucination by supplying relevant facts as context, but does not eliminate it — models can still ignore context or misinterpret it.

**HNSW (Hierarchical Navigable Small World)**
A graph-based ANN index algorithm that builds a multi-layer proximity graph: upper layers have fewer nodes with long-range links for fast coarse navigation, lower layers have dense local connections for precision. HNSW offers very high recall at query time and fast insertion, at the cost of higher memory usage than cluster-based indexes. It is the default index type in most production vector stores (Pinecone, Weaviate, Qdrant, pgvector).

**Hybrid search**
A retrieval strategy that runs sparse (*BM25*) and dense (embedding) searches in parallel and merges the results. Hybrid search captures both exact keyword matches (sparse strength) and semantic similarity (dense strength), outperforming either alone on most real-world queries. Results from both systems are fused using *Reciprocal Rank Fusion* or learned weighting. See also: *BM25*, *Dense retrieval*, *Reciprocal Rank Fusion (RRF)*.

**HyDE (Hypothetical Document Embeddings)**
A query-expansion technique that prompts an LLM to generate a hypothetical "ideal" answer document for the query — without concern for factual accuracy — then embeds that hypothetical document and uses it as the retrieval query. The intuition is that the hypothetical document's embedding lands closer to relevant real documents than the short, often sparse original query embedding does. Effective for short or abstract queries, though it adds one LLM call to the retrieval path.

---

## I

**Incremental ingestion**
The process of adding new or updated documents to an existing index without reprocessing the entire corpus. Practical for production systems where the knowledge base changes continuously (new articles, updated policies, fresh product data). Requires careful handling of document versioning and stale-chunk deletion.

**Index**
The data structure that organizes embedded vectors (and associated metadata) for fast similarity lookup at query time. An index can be an in-memory flat scan, an *ANN* structure (*HNSW*, *IVF*), or a combination. "Index" is sometimes used loosely to mean the entire vector store. See also: *Vector store / vector database*, *ANN*.

**Index poisoning**
An adversarial attack in which malicious documents are injected into the RAG knowledge base so that the retriever surfaces them in response to targeted queries. The poisoned chunks then manipulate the LLM's output — analogous to prompt injection but targeting the retrieval layer. A key security consideration for public or user-contributed knowledge bases.

**IVF (Inverted File Index)**
A cluster-based ANN algorithm that partitions vectors into k clusters (via k-means or similar), stores an inverted list per cluster, and at query time searches only the closest n_probe clusters. IVF is fast and memory-efficient but can miss neighbors that straddle cluster boundaries; recall can be improved by increasing n_probe at the cost of speed. Often combined with product quantization (IVF-PQ) to further compress storage.

---

## K

**Knowledge cutoff**
The date beyond which an LLM's *parametric knowledge* contains no information, because training data was collected before that point. A model with a 2024 knowledge cutoff cannot answer questions about 2025 events from memory. RAG addresses the cutoff problem by retrieving up-to-date documents at inference time.

---

## L

**Late chunking**
A chunking technique that embeds an entire document (or large passage) in one forward pass through the embedding model, then pools token-level embeddings to produce chunk-level vectors. This preserves cross-chunk context in the embeddings — earlier tokens influence later ones — unlike the standard approach of embedding each chunk independently. Introduced by JinaAI; requires an embedding model that supports long-context input.

**Latency budget**
The maximum tolerable end-to-end response time for a RAG query, apportioned across pipeline stages: query embedding, ANN lookup, reranking, LLM generation, and network overhead. Latency budget analysis drives architectural decisions such as whether to use a cross-encoder reranker (slower, more accurate) or a lighter bi-encoder second pass.

**LLM-as-judge**
An evaluation pattern in which a capable LLM (often a frontier model) is used to score RAG system outputs — rating faithfulness, answer relevance, or factual correctness — in lieu of human annotators or rule-based metrics. LLM-as-judge scales cheaply and correlates reasonably well with human judgment, but is susceptible to biases (verbosity preference, self-preference) and is not a substitute for a *golden eval set*.

**Long-context**
Describes models or architectures capable of processing very large context windows (tens of thousands to millions of tokens). Long-context models reduce pressure on the RAG chunking and retrieval strategy — in principle you could stuff an entire document — but the *lost-in-the-middle* phenomenon means raw stuffing is not always effective. Retrieval remains useful even with long-context models to focus attention on the relevant subset.

**Lost in the middle**
An empirical failure mode where LLMs tend to under-utilize information placed in the middle of a long context, while better attending to the very beginning and end. First described in a 2023 Stanford/UC Berkeley paper. Mitigated by placing the most critical chunks first and last, and by reranking to surface the best evidence before insertion.

---

## M

**Matryoshka embeddings**
Embeddings produced by models trained with Matryoshka Representation Learning (MRL), a technique that enforces the property that the first N dimensions of the full vector form a useful lower-dimensional representation on their own. Named after the Russian nesting dolls. This means a single model can produce 3072-dim embeddings for maximum quality or 256-dim embeddings for minimum cost, without retraining — allowing operators to trade accuracy for storage and speed. Now the standard in most frontier embedding models.

**Metadata filtering**
The use of structured metadata fields (document date, author, category, language, etc.) stored alongside vectors to pre-filter or post-filter retrieval results before or after ANN search. Filtering narrows the search space to semantically relevant candidates and prevents the retriever from returning chunks from irrelevant data partitions (e.g., returning French-language results to an English query).

**MRR (Mean Reciprocal Rank)**
An information retrieval metric that averages, across queries, the reciprocal of the rank at which the first relevant document appears. MRR = 1/k if the first relevant result is at rank k. An MRR of 1.0 means the top result is always relevant; 0.5 means the first relevant result is on average at rank 2. Used to evaluate retriever quality in RAG pipelines.

**MTEB (Massive Text Embedding Benchmark)**
An open, multi-task benchmark for evaluating text embedding models across dozens of tasks (retrieval, reranking, classification, clustering, semantic similarity, etc.) and multiple languages. The public MTEB leaderboard is the standard reference for comparing embedding models. Top-performing models change frequently; check huggingface.co/spaces/mteb/leaderboard for current standings.

**Multi-hop retrieval**
A retrieval strategy that chains multiple retrieval steps, where the result of one lookup informs the query for the next. Required for questions whose answer depends on combining facts from separate documents (e.g., "Who founded the company that acquired Acme Corp?" — step 1 finds the acquirer, step 2 finds the founder). Multi-hop retrieval is naturally expressed in *agentic RAG* but can also be implemented in structured pipeline graphs.

**Multi-query retrieval**
A query-expansion strategy that uses an LLM to generate several paraphrases or sub-questions from the original user query, runs retrieval for each, and deduplicates and merges the results. The intuition is that different phrasings match different chunks; combining them improves recall. The merged candidate set can then be passed to a *reranker*.

---

## N

**NDCG (Normalized Discounted Cumulative Gain)**
An information retrieval metric that rewards retrievers for placing more relevant documents higher in the ranked list, with a logarithmic discount for lower positions. NDCG ranges from 0 to 1; a score of 1 means the perfect ranking. Unlike *MRR*, NDCG accounts for graded relevance (a chunk can be highly relevant, partially relevant, or irrelevant) and evaluates the full ranking rather than just the first hit.

**Non-parametric / external knowledge**
Information that lives outside the model's weights — in a document store, database, or real-time API — and is retrieved at inference time. Non-parametric knowledge can be updated without retraining: add new documents to the index and the system can immediately answer questions about them. RAG is fundamentally a technique for blending an LLM's parametric knowledge with non-parametric external sources.

---

## P

**Parametric knowledge**
The factual information, world knowledge, and language patterns encoded in an LLM's trained weights. Parametric knowledge is fixed at training time and cannot be updated without retraining or fine-tuning. It is the "what the model remembers" — as opposed to *non-parametric knowledge* injected at inference time via RAG.

---

## Q

**Query rewriting / expansion**
Transforming the raw user query into one or more alternative formulations better suited to retrieval. Includes spelling correction, rephrasing for keyword density, generating sub-questions, adding domain-specific synonyms, or using *HyDE*. Query rewriting addresses the vocabulary mismatch problem: users phrase questions colloquially, but documents use formal or technical language.

---

## R

**RAGAS**
An open-source framework for reference-free evaluation of RAG pipelines. RAGAS computes a suite of metrics — *faithfulness*, *answer relevance*, *context precision*, *context recall* — using LLM-as-judge techniques that do not require human annotation for every test case. The framework has expanded to include multimodal metrics, response groundedness, and rubric-based scoring. See ragas.io for the current metric catalog.

**Recall@k**
The fraction of truly relevant documents that appear in the top-k results returned by a retriever. A Recall@10 of 0.9 means 90% of the gold-standard relevant documents were found in the first 10 results. The primary quality metric for evaluating ANN indexes and dense retrievers; higher k improves recall at the cost of passing more candidates to downstream stages.

**Reciprocal Rank Fusion (RRF)**
A score-free rank merging algorithm used in *hybrid search* to combine results from multiple retrieval systems (e.g., BM25 and dense). Each document receives a score of 1/(k + rank) from each system, where rank is its position in that system's result list and k is a smoothing constant (commonly 60); scores across systems are summed. RRF avoids the scale incompatibility problem of directly mixing BM25 and cosine similarity scores.

**Recursive character splitting**
A chunking strategy that repeatedly tries to split text on a hierarchy of separators — paragraph breaks, then sentence boundaries, then whitespace, then individual characters — stopping at each level only when the chunk exceeds a size threshold. This produces chunks that respect natural language boundaries as much as possible rather than cutting at fixed character positions.

**Re-indexing**
Rebuilding the vector index from scratch — re-chunking, re-embedding, and re-inserting all documents. Triggered when the embedding model changes, chunking strategy is revised, or document metadata schema is updated. Re-indexing is expensive for large corpora and motivates careful planning before deploying a production system.

**Reranking**
A second retrieval stage that takes a small candidate set (e.g., top-50 from ANN search) and re-scores each candidate against the query using a more powerful but slower model — typically a *cross-encoder*. Reranking dramatically improves precision because the cross-encoder can model fine-grained query-document interaction, and it operates over a small enough set to be computationally feasible. The top-k reranked documents are then passed to the LLM.

**Retrieval-Augmented Generation (RAG)**
A technique that augments an LLM's generation with relevant information retrieved from an external knowledge source at inference time. The pipeline: (1) embed the user query, (2) retrieve similar chunks from a vector store, (3) insert those chunks into the LLM prompt as context, (4) generate an answer grounded in that context. RAG reduces *hallucination*, overcomes *knowledge cutoff* limitations, and enables *citation*. First formally described in Lewis et al. (2020) and now the dominant pattern for enterprise LLM applications.

---

## S

**Semantic chunking**
A chunking strategy that determines split boundaries by detecting semantic discontinuities in the text — e.g., comparing cosine similarity between successive sentence embeddings and splitting where similarity drops sharply. The goal is to produce chunks that each cover one coherent idea, rather than splitting arbitrary fixed sizes. Produces more semantically coherent chunks but is slower and more complex than recursive character splitting.

**Sparse retrieval**
Retrieval based on high-dimensional, mostly-zero vectors where each dimension corresponds to a term in the vocabulary. The canonical algorithm is *BM25*. Sparse methods are fast, exact on keywords, and interpretable, but cannot match paraphrases or understand semantic similarity. See also: *Dense retrieval*, *Hybrid search*.

---

## T

**Top-k retrieval**
The retrieval of the k most similar vectors to the query vector from the index. k is a pipeline hyperparameter; too small and relevant chunks are missed; too large and irrelevant noise is passed to the LLM (or reranker), increasing latency and cost. Typical values range from 5–100 depending on whether a reranker is present downstream.

---

## V

**Vector**
A list of floating-point numbers encoding some feature of a data point. In RAG, vectors are produced by embedding models and represent the semantic content of text chunks. Two vectors are "close" if their texts are semantically similar. See also: *Embedding*, *Cosine similarity*, *Dimensionality*.

**Vector store / vector database**
A database purpose-built to store and query dense vectors at scale. Core operations: insert vectors with metadata, run ANN search given a query vector, filter by metadata. Examples include Pinecone, Weaviate, Qdrant, Chroma, pgvector (PostgreSQL extension), and Milvus. Traditional relational or document databases lack efficient ANN support; vector stores fill that gap.

---

## Notes on Currency

Precise figures for context window sizes, embedding dimensions, MTEB scores, and RAGAS metric definitions change with each model and library release. The definitions above describe behavior as of mid-2025; verify exact parameters against current documentation before building or benchmarking a system.
