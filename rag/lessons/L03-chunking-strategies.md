# Chunking Strategies: Splitting Without Destroying Meaning
> **The quality ceiling is set before retrieval ever runs**: how you split your corpus determines what the retriever can possibly find.

**Tier:** Novice  ·  **Lesson handle:** Take one realistic document type and re-chunk it three ways (naive fixed-size, recursive with overlap, and structure-aware). Run the same query set through each and record how retrieval recall changes. Write up which strategy won for your document type and why.

---

## Intuition

Imagine you are handed a 300-page technical manual and told to answer questions by flipping to any single page. If the book is split so that every "page" ends mid-sentence — cutting a warning label off from the component it describes, or orphaning a numbered step from its heading — you will routinely pull the wrong page, or pull the right page but lack enough context to use it. Now imagine the book is split so each "page" is exactly one complete section: heading, body, and any callout boxes that belong to it. Suddenly the right page is both findable and self-contained.

That is the entire chunking problem in miniature. A vector index retrieves the chunks you indexed. It cannot retrieve meaning that was stranded across two chunk boundaries. Every split decision is a permanent commitment about what counts as a unit of knowledge — and that decision is made long before any query arrives.

Most teams default to whatever the library's constructor defaults suggest (often 512 or 1024 tokens with 10–20% overlap) and then blame retrieval quality on the embedding model or the vector store. In practice, the same corpus can swing retrieval recall by a wide margin purely by changing the splitting strategy, without touching any other component. A 2026 benchmark across 50 academic papers found that recursive 512-token splitting achieved 69% accuracy while semantic chunking on the same corpus achieved only 54% — the more expensive strategy *lost*, because the document structure already matched what recursive splitting preserves. Your document type determines your optimal strategy, and no amount of model tuning compensates for misaligned boundaries.

---

## What's actually happening

### The indexing commitment

When you embed a chunk, you are encoding the meaning of *that exact string* into a vector. At query time, the retriever finds chunks whose vectors are nearest to the query vector. It has no knowledge of the chunks' neighbors, the section they came from, or the heading three paragraphs above. The chunk is the entire retrieval unit. Whatever context, heading, or cross-reference is missing from the chunk is missing forever from that retrieval event.

This is why chunk boundaries matter so much: they determine what information travels together into the index.

### The lost-context problem

Prose is full of forward and backward references. A paragraph may open with "This limitation" referring to something two paragraphs earlier. A bullet point may say "See the configuration table above." A code example may use a variable defined in the introductory sentence that got cut off. When a chunk contains a pronoun or reference whose antecedent lives in a neighboring chunk, the embedded vector carries a weaker, partially ambiguous signal — and the retriever scores it accordingly.

The lost-context problem is most severe for:
- Legal and contract documents (defined terms introduced in preamble, referenced throughout)
- Technical documentation (terms defined in an overview, used in subsections)
- Academic papers (hypotheses stated in the abstract, elaborated in sections)
- Long narrative documents (character or variable names introduced early)

### What "overlap" actually buys you (and when it stops helping)

Overlap copies the tail of chunk N into the head of chunk N+1. The purpose is to prevent a key sentence from stranding at a boundary where neither neighbor carries it intact. Overlap helps when the important sentence is genuinely the last sentence of a natural unit. It hurts when it bloats the index with redundant content, increases embedding costs, and introduces duplicate retrieval results that your deduplication logic must handle.

The old rule of thumb — "use 10–20% overlap" — is not wrong but it is not universal. A 512-token chunk with 20% overlap (roughly 100 tokens) copies the equivalent of a short paragraph. That is appropriate for dense technical prose. For structured markdown where sections never bleed into each other, overlap adds noise without benefit. For very short chunks (under 100 tokens), overlap can exceed the chunk itself. Calibrate overlap to your document structure, not to a fixed percentage.

### The five chunking strategies (in order of sophistication)

**1. Fixed-size (character or token count)**

Split every N tokens or characters, with optional overlap. No awareness of word, sentence, or paragraph boundaries.

- Pros: trivially fast, completely predictable, zero configuration beyond size and overlap.
- Cons: splits mid-word, mid-sentence, and mid-thought. The chunks are uniform in size but incoherent in meaning.
- When to use: as a baseline only, or for pre-tokenized structured data (tabular text, logs) where sentences are not a meaningful unit.

**2. Recursive character splitting**

LangChain's `RecursiveCharacterTextSplitter` is the canonical implementation. It tries to split on paragraph breaks (`\n\n`) first. If the resulting chunk exceeds the target size, it recurses to sentence breaks (`\n`), then spaces, then individual characters. The result is chunks that respect paragraph boundaries when possible, falling back gracefully when paragraphs are too long.

Default separator chain: `["\n\n", "\n", " ", ""]`. You can customize this. The `.from_language()` class method provides language-specific separator chains for Python, Markdown, HTML, JavaScript, and others (splits on function definitions, class boundaries, heading markers, etc.).

- Pros: strong practical default. Respects natural prose boundaries. Predictable chunk sizes. Much faster than semantic methods.
- Cons: unaware of document-level structure (headings, sections). May still orphan a sentence from its heading if the paragraph containing both is long.
- When to use: the pragmatic first choice for general prose when you do not have strong structural signals.

**3. Structure-aware splitting (markdown, HTML, PDF)**

Exploit the document's own hierarchy. For markdown: split on headings (`#`, `##`, `###`), keeping each section as a unit and subdividing only when a section exceeds the size limit. For HTML: split on `<h1>/<h2>/<p>` boundaries. For PDFs: split on page boundaries or detected paragraph blocks.

LangChain exposes this via `MarkdownHeaderTextSplitter`, `HTMLHeaderTextSplitter`, and `RecursiveCharacterTextSplitter.from_language(Language.MARKDOWN)`. LlamaIndex offers `MarkdownNodeParser` and `HTMLNodeParser` with similar semantics. Other libraries (Unstructured, Docling) detect document structure from PDFs and return typed elements (Title, NarrativeText, Table, ListItem) that you can use as split boundaries.

A key technique here is **prepending metadata to each chunk**: attach the heading path to every chunk's text before embedding it. A chunk whose text begins "# Installation Guide > ## Step 3: Configure the Database" will embed with that topical signal, even if the body text alone would be ambiguous.

- Pros: boundaries align with the author's own organization. Each chunk is semantically self-contained. Heading metadata dramatically improves retrieval signal.
- Cons: requires format-specific parsing. Fails on poorly structured documents (no headings, inconsistent hierarchy, scanned PDFs). Section length can vary wildly, requiring secondary splitting for overlong sections.
- When to use: structured technical docs, wikis, markdown knowledge bases, HTML pages with semantic markup.

**4. Sentence and paragraph splitting**

Use an NLP tokenizer (spaCy, NLTK, or the `sentence-transformers` library's built-in sentence splitter) to split on genuine sentence boundaries, then group N sentences per chunk. Variants include sliding-window grouping (sentences 1–5, then 3–7, then 5–9, etc.) for high-overlap retrieval.

A January 2026 analysis found sentence-based chunking matched semantic chunking in retrieval quality up to around 5,000-token documents at a small fraction of the compute cost — making it a strong alternative to semantic chunking for medium-length documents.

- Pros: no mid-sentence splits. Cleaner embeddings than fixed-size. Fast.
- Cons: sentences vary enormously in information density. A five-sentence chunk from a legal document may be three times the tokens of a five-sentence chunk from a news article.
- When to use: conversational text, news, support tickets — anywhere sentence integrity matters more than size uniformity.

**5. Semantic chunking**

Embed every sentence individually, then group consecutive sentences into chunks as long as their embedding cosine similarity stays above a threshold. When similarity drops sharply, start a new chunk. The intuition is that a topic shift produces a measurable vector distance jump.

- Pros: chunks align with actual topic shifts rather than arbitrary boundaries. Excellent for documents with many short, varied sections.
- Cons: roughly 14x slower than token-based approaches (measured in 2026 benchmarks). Requires a full embedding pass over the corpus before indexing. Can produce very short chunks (the 2026 benchmark saw an average of 43 tokens) that embed poorly due to insufficient context. Can produce very long chunks when topics are sustained.
- When to use: when you have measured a retrieval quality problem that fixed/recursive splitting does not solve, and when your corpus size makes the compute cost acceptable. Do not default to it; earn it with metrics.

### The modern fixes: contextual retrieval and late chunking

These two techniques address the lost-context problem at different layers.

**Contextual Retrieval (Anthropic, September 2024)**

Before embedding a chunk, use an LLM to generate a short context blurb (typically 50–100 tokens) that situates the chunk within its source document. The blurb is prepended to the chunk text before both embedding and BM25 indexing. Example blurb: *"This excerpt is from the PostgreSQL 16 administration manual, in the chapter on replication. It describes the `wal_level` configuration parameter and its effect on streaming replication."*

Published results show this technique reduced top-20 retrieval failure rates by:
- 35% with contextual embeddings alone (5.7% → 3.7%)
- 49% combined with contextual BM25 (5.7% → 2.9%)
- 67% when also adding a reranker (5.7% → 1.9%)

The cost is one LLM call per chunk at ingest time — a one-time offline cost, not a per-query cost. Prompt caching (available in the Claude API) can reduce this cost substantially by caching the document preamble across all its chunks.

**Late Chunking (Jina AI, 2024)**

A different architectural approach: embed the *entire document* first using a long-context embedding model (Jina's `jina-embeddings-v2-base-en` supports up to 8,192 tokens), then extract the chunk-level embeddings by pooling the relevant token positions from the full-document embedding. Each chunk's embedding carries the global document context because the attention mechanism saw the whole document before pooling.

The result is chunk embeddings that are aware of cross-chunk references, pronoun antecedents, and document-level topics. BEIR benchmark gains grow with document length — late chunking's advantage is most pronounced on longer documents where contextual loss is greatest.

Requires a long-context embedding model; does not work with standard embedding APIs that truncate input. Jina publishes both models and reference code under an open license.

### Chunk metadata as a first-class citizen

Regardless of splitting strategy, every chunk should carry metadata that is stored alongside the vector:

- `source`: file path or URL
- `heading_path`: the sequence of headings above this chunk (e.g., `"Installation > Linux > Step 3"`)
- `page_number` (for PDFs)
- `chunk_index`: position within the document
- `document_id`: for grouping chunks at retrieval time

A stored chunk record with this metadata attached looks like:

```json
{
  "text": "The wal_level parameter controls how much information is written to the WAL, from minimal to logical.",
  "source": "postgres_admin_manual.md",
  "heading_path": "Replication > Configuration > wal_level",
  "page_number": null,
  "chunk_index": 42,
  "document_id": "doc_postgres_admin_v16"
}
```

This metadata serves three purposes:
1. **Attribution**: show users where the answer came from (covered in L07).
2. **Filtered retrieval**: narrow the vector search to a specific document or section before running ANN (covered in L05).
3. **Context reconstruction**: fetch neighboring chunks when the retrieved chunk alone lacks enough context for generation.

---

## The workflow (copy this)

This procedure takes you from a single real document to a measured comparison of three chunking strategies.

**Step 0 — Pick your document and tool stack**

Choose one realistic document from your domain: a markdown wiki page, a PDF technical spec, an HTML documentation page, or a legal contract. Aim for 5,000–20,000 tokens — long enough that strategy differences show up, short enough to run quickly.

Install: `pip install langchain langchain-community sentence-transformers faiss-cpu`

**Step 1 — Prepare a query set (10–20 questions)**

Write 10–20 questions whose answers appear in the document. Mix:
- Questions answered in a single paragraph (easy)
- Questions answered across a section boundary (hard for naive splitting)
- Questions using terms defined elsewhere in the document (hard for context-free splitting)

For each question, note the exact passage in the document that answers it. This is your ground truth.

**Step 2 — Chunk strategy A: naive fixed-size**

```python
from langchain.text_splitter import CharacterTextSplitter

splitter_a = CharacterTextSplitter(
    separator="",        # no separator — pure token count
    chunk_size=500,      # tokens (approximate via characters)
    chunk_overlap=0,
)
chunks_a = splitter_a.split_text(document_text)
```

Record: number of chunks, average chunk length, any obviously broken splits (mid-word, mid-sentence).

**Step 3 — Chunk strategy B: recursive with overlap**

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter_b = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50,    # ~10% overlap
    separators=["\n\n", "\n", " ", ""],
)
chunks_b = splitter_b.split_text(document_text)
```

Record: number of chunks, average chunk length, whether paragraph boundaries are respected.

**Step 4 — Chunk strategy C: structure-aware**

For a markdown document:

```python
from langchain.text_splitter import MarkdownHeaderTextSplitter, RecursiveCharacterTextSplitter

header_splitter = MarkdownHeaderTextSplitter(
    headers_to_split_on=[
        ("#", "h1"),
        ("##", "h2"),
        ("###", "h3"),
    ]
)
sections = header_splitter.split_text(document_text)

# Secondary split for overlong sections
secondary = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks_c = secondary.split_documents(sections)
# Each chunk_c.metadata now carries {"h1": "...", "h2": "...", "h3": "..."}
```

For HTML, substitute `HTMLHeaderTextSplitter`. For PDFs with Unstructured:

```python
from unstructured.partition.pdf import partition_pdf
elements = partition_pdf("your_doc.pdf")
# filter to NarrativeText, Title; group by Title boundaries
```

Record: number of chunks, whether each chunk starts at a logical section boundary, metadata attached.

**Step 5 — Build three indexes and run retrieval**

```python
from sentence_transformers import SentenceTransformer
import faiss, numpy as np

model = SentenceTransformer("all-MiniLM-L6-v2")  # fast local model for the experiment

def build_index(chunks):
    embeddings = model.encode(chunks, show_progress_bar=True)
    embeddings = np.array(embeddings).astype("float32")
    faiss.normalize_L2(embeddings)
    index = faiss.IndexFlatIP(embeddings.shape[1])
    index.add(embeddings)
    return index, chunks

index_a, texts_a = build_index(chunks_a)
index_b, texts_b = build_index(chunks_b)
index_c, texts_c = build_index([c.page_content for c in chunks_c])

def retrieve(query, index, texts, k=5):
    q_vec = model.encode([query]).astype("float32")
    faiss.normalize_L2(q_vec)
    _, idxs = index.search(q_vec, k)
    return [texts[i] for i in idxs[0]]
```

**Step 6 — Score recall**

For each question, retrieve the top-5 chunks from each index. A chunk *hits* if it contains (or substantially overlaps with) the ground-truth passage you noted in step 1. Record hit/miss for each (question, strategy) pair.

```
| Question | Strategy A hit? | Strategy B hit? | Strategy C hit? |
|----------|-----------------|-----------------|-----------------|
| Q1       | N               | Y               | Y               |
| Q2       | N               | N               | Y               |
| ...      |                 |                 |                 |
| Recall   | 40%             | 65%             | 80%             |
```

**Step 7 — Diagnose the misses**

For every miss, open the document and find the answer passage. Then look at how each strategy chunked that region. Ask:
- Did the passage straddle a boundary?
- Was the heading that names the topic cut off from the body?
- Did the passage contain a reference whose antecedent is in another chunk?

This diagnosis is more valuable than the recall number. It tells you *why* a strategy failed, which tells you whether switching strategies or adding contextual retrieval would fix it.

**Step 8 — Write up your findings**

Complete the artifact template in the next section.

---

## Produce the artifact

Fill in this template with your results. Keep it under one page; precision matters more than length.

```markdown
## Chunking experiment: [document name]

**Document type:** [markdown / PDF / HTML / plain text]
**Document length:** [tokens or words]
**Query set size:** [N questions]

### Results

| Strategy          | Chunks | Avg length (tokens) | Recall @ 5 |
|-------------------|--------|---------------------|------------|
| A: Fixed-size 500 |        |                     |            |
| B: Recursive 500/50 |      |                     |            |
| C: Structure-aware |       |                     |            |

### Winning strategy: [name]

**Why it won:**
[1–2 sentences explaining which document property made this strategy fit better:
heading structure, paragraph density, cross-references, etc.]

**Representative failure in losing strategy:**
[Paste one question where strategy A or B missed. Paste the two chunks the
boundary fell between. Show what the winning strategy produced instead.]

**What I would try next:**
[Contextual retrieval / late chunking / shorter chunks / sentence splitter —
and the specific reason based on what the diagnosis showed.]
```

---

## Pitfalls

**Defaulting to 512 tokens with 10% overlap because the tutorial used it**

This is the single most common mistake. The tutorial's example document happens to match those parameters. Your document probably does not. Before picking a size, read 10 representative passages from your corpus, measure their natural paragraph lengths, and start from there.

Fix: instrument chunk length distribution before indexing. If your paragraphs average 200 tokens and your chunk size is 512, you are grouping unrelated paragraphs together. If your paragraphs average 800 tokens and your chunk size is 512, you are cutting every paragraph in half.

**Using semantic chunking because it sounds smarter**

Semantic chunking is slower — benchmarks show roughly a 14x cost versus token-based splitting — and it can produce very short fragments (sub-100-token chunks) that embed poorly because they lack sufficient context. A 2026 benchmark found recursive splitting outperforming semantic chunking on academic paper corpora at less than 1/10 the compute time.

Fix: start with recursive splitting. If measured recall still misses a target, diagnose the failures first. If the failures are topical boundary mismatches (the model is retrieving off-topic but structurally similar chunks), *then* evaluate semantic chunking on a held-out validation set before committing.

**Forgetting to attach heading metadata**

You split a 100-page technical manual into 400 chunks. Every chunk from chapter 7 begins mid-sentence because the heading that gives the section its topic was put in its own chunk by the splitter, and no metadata was propagated. The retriever finds body-text chunks with no topical signal.

Fix: use `MarkdownHeaderTextSplitter` or equivalent and verify that every chunk in `chunk.metadata` carries the heading path. If your splitter does not support this natively, post-process: walk the document, track the current heading stack, and stamp it on every chunk you produce.

**Setting overlap larger than the chunk itself**

This happens easily when chunk size is small (say, 100 tokens) and overlap is set to 20% by habit. 20% of 512 tokens is reasonable; 20% of 100 tokens means 20 tokens of overlap — probably fine. But teams sometimes carry over a fixed overlap token count across experiments, and 100 tokens of overlap on 100-token chunks means every chunk is 100% duplicated in its neighbor.

Fix: think in ratios, not absolute token counts, and cap overlap at 15–20% of chunk size.

**Treating the chunk as the retrieval unit and the generation unit simultaneously**

You retrieve a 200-token chunk, send it directly to the LLM, and the LLM says "I cannot determine the answer from this excerpt." The answer was in the surrounding 400 tokens that the retrieval unit excluded.

Fix: decouple retrieval granularity from generation context. Retrieve at the small-chunk level for precision, then expand context at generation time by fetching neighboring chunks or the parent section. LlamaIndex calls this "small-to-big retrieval." Store parent document IDs in chunk metadata so you can do this cheaply.

**Never measuring**

Most teams never run a controlled comparison like the one in this lesson. They pick a strategy, build a demo, and move on. When the demo is wrong, they adjust parameters by intuition.

Fix: the 30-minute experiment in the workflow section is not optional polish — it is how you determine whether your strategy fits your corpus. Do it before you build the rest of the pipeline.

---

## Terms used

**Chunk**
The unit of text that gets embedded and stored in the vector index. Every retrieval event returns chunks, not documents.

**Fixed-size splitting**
Splitting by a hard character or token count, ignoring linguistic boundaries. Fast and predictable; semantically incoherent.

**Recursive character splitting**
Splitting that tries larger separators first (`\n\n`, `\n`, ` `) and falls back to smaller ones when chunks exceed the size limit. The practical default for prose.

**Structure-aware splitting**
Splitting that exploits a document's own hierarchy (headings, HTML tags, page markers) to produce chunks that align with sections. Requires format-specific parsing.

**Semantic chunking**
Splitting by detecting topic-shift boundaries via embedding similarity drops between consecutive sentences. Expensive but alignment-aware.

**Overlap**
Copying the last N tokens of chunk K into the beginning of chunk K+1 to reduce the probability of a key sentence stranding at a boundary.

**Lost-context problem**
The condition where a chunk contains a reference (pronoun, defined term, numbered step) whose antecedent is in a different chunk, weakening the chunk's embedding signal.

**Contextual Retrieval**
Anthropic's technique (2024) of prepending an LLM-generated situating blurb to each chunk before embedding, reducing retrieval failures by 35–67% depending on whether reranking is also used.

**Late Chunking**
Jina AI's technique (2024) of embedding the full document with a long-context model first, then pooling token positions to produce per-chunk embeddings that carry global document context.

**Chunk metadata**
Structured fields stored alongside each chunk's vector: source path, heading path, page number, chunk index. Used for attribution, filtered retrieval, and context reconstruction.

**Recall @ K**
The fraction of questions for which at least one of the top-K retrieved chunks contains the ground-truth answer passage. The primary metric for evaluating retrieval quality.

**Small-to-big retrieval**
Retrieving at fine-grained chunk granularity for precision, then expanding to the parent section or document at generation time for sufficient context. Requires chunk metadata linking chunks to parents.

---

## Going deeper

**Immediate next reading**

- Anthropic's Contextual Retrieval cookbook (platform.claude.com/cookbook) walks the prompt template for chunk context generation and shows how to use prompt caching to reduce the per-chunk LLM cost.
- Jina AI's late-chunking blog post (jina.ai/news/late-chunking-in-long-context-embedding-models) explains the pooling math and includes open-source code.
- LangChain text splitter docs (docs.langchain.com) enumerate every splitter class with its parameters and the `.from_language()` variants.

**What to benchmark next**

Once you have strategy C working, run contextual retrieval on top of it: generate a 50-token context blurb per chunk using Claude Haiku or a small local model, prepend it to each chunk's text, and re-embed. Compare recall to your structure-aware baseline. The improvement (or lack thereof) will tell you whether lost context or boundary misalignment is your dominant failure mode.

**Bridge to L04**

You now control what goes into each chunk. L04 asks a different question: once a chunk is a string, what does it mean to embed it — how does a model turn text into a vector, what do the numbers represent, and why the choice of embedding model sets the ceiling on everything retrieval can achieve regardless of how cleanly you chunked.
