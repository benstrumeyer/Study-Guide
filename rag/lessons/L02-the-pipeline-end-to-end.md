# The Pipeline End to End: Ingest to Answer
> **Wire it up first, optimize later**: Build the smallest working RAG loop so every stage is concrete before you touch any single knob.

**Tier:** Beginner  ·  **Lesson handle:** Build a minimal working RAG over a small folder of your own documents using an off-the-shelf embedding API and an in-memory local vector store. It must ingest, chunk, embed, retrieve top-k, and answer a question with the sources visible. Draw the two-path diagram (index-time vs. query-time) that matches your code.

---

## Intuition

Imagine you are a research assistant handed a stack of a thousand academic papers and asked to answer questions about them. You cannot read all thousand papers every time someone asks a question — that would take hours and cost a fortune. So instead, before the questions arrive, you do preparatory work: you read each paper, write a short index card summarising what is in it, and file the cards in a cabinet organised by topic. Now when a question arrives, you pull the three most relevant cards from the cabinet, skim those specific sections of the papers they point to, and draft an answer. You are fast and accurate because you already built the index.

RAG is exactly this two-phase design. The **index phase** (also called the offline or ingest path) happens once, or whenever your corpus changes. You read your documents, break them into passages, translate each passage into a mathematical vector, and store every vector alongside its source text in a vector store. The **query phase** (the online or retrieval path) happens on every user question. You translate the question into a vector using the same method, find the passages whose vectors are closest to the question vector, pull the raw text of those passages, and hand them to the language model along with the question. The model reads the retrieved evidence and writes an answer — it does not need to remember anything from training; you fed it what it needs.

The shape of the whole system is two paths that meet at the language model:

```
INDEX PATH (runs once, offline)
  Documents → Chunk → Embed → Store in vector index

QUERY PATH (runs per question, online)
  Question → Embed → Search index → Top-k chunks → [Prompt] → LLM → Answer + Sources
```

Everything in this lesson is about making both paths concrete and connected. Once you have held all seven stages in your hands, the later lessons — which teach you to make each stage better — will snap into place.

---

## What's actually happening

### Stage 1 — Ingest

You load raw source material into memory. This might be plain text files, PDFs, web pages, or database rows. At this stage you are just reading bytes and producing a list of `Document` objects, each carrying a `page_content` string and a `metadata` dict (source filename, page number, URL, date — whatever will help a user trace an answer back to its origin later).

Nothing clever happens here. The only decision is what metadata to capture, because metadata is the only way to show citations at the end.

A `Document` object at this stage is nothing more than the text plus that metadata dict:

```json
{
  "page_content": "Refunds for enterprise customers are processed within 10 business days of the cancellation request being confirmed in writing.",
  "metadata": {
    "source": "refund_policy_v3.md",
    "page": null,
    "date": "2025-06-01"
  }
}
```

### Stage 2 — Chunk

A language model's embedding is computed over a fixed-length window. A full 40-page PDF cannot be embedded as one unit — it would have to be truncated, and the resulting vector would smear meaning across too many topics to be useful for retrieval. You split each document into smaller passages (chunks) that are semantically coherent enough to stand alone as evidence.

The simplest strategy: split on natural paragraph boundaries, then fall back to sentence boundaries if a paragraph is still too long, then fall back to word boundaries. This is what `RecursiveCharacterTextSplitter` in LangChain does. You also choose a **chunk overlap** — a small number of tokens that repeats at the boundary between adjacent chunks — so that a sentence that lands at a split point is not silently cut in half and lost.

Chunk size is typically measured in tokens (the units your embedding model counts) even though you set it in characters when using text-splitter libraries. A common starting size is 300–500 tokens. You will tune this in Lesson 3; for now, any reasonable value lets you observe the full pipeline.

### Stage 3 — Embed

An embedding model is a neural network that maps a piece of text to a high-dimensional numeric vector — a list of, say, 1536 floating-point numbers. Two passages that are about similar things will have vectors that point in roughly the same direction in that 1536-dimensional space. Two passages about completely different topics will point in different directions. This is the magic that makes semantic search possible: you never do keyword matching; you measure geometric closeness.

At inference time you send a string to an embedding API and receive a list of floats. OpenAI's `text-embedding-3-small` model returns 1536-dimensional vectors by default; you can request smaller vectors (e.g., 512 dimensions) via the `dimensions` parameter, which uses Matryoshka representation learning to truncate the embedding with modest quality loss. **Check the current OpenAI pricing page for exact token costs** — the model has been very inexpensive (on the order of fractions of a cent per thousand tokens), making it practical for large corpora.

You call the embedding API once per chunk during indexing, and once per query at retrieval time. The query embedding and the chunk embeddings must come from the same model, because different models live in different vector spaces and their vectors cannot be compared.

### Stage 4 — Index (store)

You persist the vectors alongside their source text (and metadata) in a **vector store**. At query time the vector store's job is to find, among potentially millions of stored vectors, the ones closest to the query vector — without comparing to every single one. For small corpora (a few thousand chunks) an in-memory exact-search store is fine. For large corpora, approximate nearest-neighbour (ANN) indexes like HNSW are used. You will learn the trade-offs in Lesson 5.

For this lesson you will use **ChromaDB**, which runs entirely in-process with no separate server. You create a collection, add your chunks (text + embeddings + metadata + IDs), and it persists to a local directory so you do not have to re-embed on every run.

ChromaDB's core API is deliberately small:
- `client.get_or_create_collection(name)` — create or open a named collection
- `collection.add(documents=[...], embeddings=[...], metadatas=[...], ids=[...])` — store chunks
- `collection.query(query_embeddings=[...], n_results=k)` — retrieve the top-k nearest chunks

### Stage 5 — Retrieve

At query time you embed the user's question, then call `collection.query()` asking for the top-k most similar chunks. `k` is typically 3–6 for a small corpus. The vector store returns the chunk texts, their metadata, and their distance scores. Lower distance = more similar. You now have a ranked list of the most relevant passages from your corpus.

### Stage 6 — (Optional) Rerank

A first-pass retriever uses fast approximate distance. A reranker uses a slower but more precise cross-encoder model to re-score the top-k candidates and possibly reorder them. For a minimal pipeline you skip this step. It is covered in Lesson 6.

### Stage 7 — Generate

You assemble a prompt that contains:
1. A system instruction telling the model to answer only from the provided context.
2. The retrieved chunk texts, clearly delimited and labelled with their source.
3. The user's question.

You send this to a chat completion API (e.g., OpenAI's `gpt-4o-mini` or any model you prefer). The model reads the evidence in the prompt and writes an answer. It cannot use its training-time knowledge to embellish, because you instructed it not to — and crucially, the relevant knowledge is right there in the context, so it does not need to.

You then display the answer alongside the source filenames from the metadata, giving the user a traceable citation.

---

## The two-path diagram

Draw this before you write any code. It is worth keeping next to you as a reference while you build.

```
┌─────────────────────────────────────────────────────────────┐
│  INDEX PATH  (offline — runs once or on corpus changes)      │
│                                                             │
│  [Documents]                                                │
│       │                                                     │
│       ▼                                                     │
│  [Ingest]  ──── read files, attach metadata                 │
│       │                                                     │
│       ▼                                                     │
│  [Chunk]   ──── split into ~400-token passages              │
│       │                                                     │
│       ▼                                                     │
│  [Embed]   ──── call embedding API → list[float]            │
│       │                                                     │
│       ▼                                                     │
│  [Vector Store]  ──── persist (text, vector, metadata)      │
│                                                             │
└─────────────────────────────────────────────────────────────┘

              ← index is now queryable →

┌─────────────────────────────────────────────────────────────┐
│  QUERY PATH  (online — runs on every user question)          │
│                                                             │
│  [User Question]                                            │
│       │                                                     │
│       ▼                                                     │
│  [Embed question]  ──── same model as index path            │
│       │                                                     │
│       ▼                                                     │
│  [Vector Store search]  ──── top-k nearest chunks           │
│       │                                                     │
│       ▼                                                     │
│  [Assemble prompt]  ──── chunks + question + instructions   │
│       │                                                     │
│       ▼                                                     │
│  [LLM]  ──── generate grounded answer                      │
│       │                                                     │
│       ▼                                                     │
│  [Answer + Sources]                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

Keep this diagram. Every later lesson zooms into one box and asks: how do we make this box better?

---

## The workflow (copy this)

Follow these steps exactly the first time. Each step has a concrete check so you know it worked before moving on.

**Before you start:** Create a folder called `my_rag/` with three to five plain-text or Markdown files that together contain a few thousand words. Anything works — personal notes, copied documentation pages, a short story, some product specs. Call the folder `docs/`.

### Step 0 — Install dependencies

```
pip install openai chromadb langchain-text-splitters
```

Set your OpenAI API key as an environment variable:

```
export OPENAI_API_KEY="sk-..."
```

**Check:** `python -c "import openai, chromadb, langchain_text_splitters; print('ok')"` should print `ok`.

### Step 1 — Ingest: load documents

```python
# ingest.py
import os

def load_docs(folder: str) -> list[dict]:
    docs = []
    for fname in os.listdir(folder):
        path = os.path.join(folder, fname)
        if not os.path.isfile(path):
            continue
        with open(path, "r", encoding="utf-8") as f:
            text = f.read()
        docs.append({"text": text, "source": fname})
    return docs

docs = load_docs("docs/")
print(f"Loaded {len(docs)} documents")
```

**Check:** The print statement shows the number of files you put in `docs/`.

### Step 2 — Chunk: split into passages

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1200,      # characters, not tokens — close enough for a first pass
    chunk_overlap=150,    # characters repeated at each boundary
    separators=["\n\n", "\n", " ", ""],
)

chunks = []
for doc in docs:
    pieces = splitter.split_text(doc["text"])
    for i, piece in enumerate(pieces):
        chunks.append({
            "text": piece,
            "source": doc["source"],
            "chunk_index": i,
            "id": f"{doc['source']}__chunk{i}",
        })

print(f"Split into {len(chunks)} chunks")
```

**Check:** Each document should produce several chunks. If you get one chunk per document, your files are short — reduce `chunk_size` to 300.

### Step 3 — Embed: turn text into vectors

```python
from openai import OpenAI

client = OpenAI()  # reads OPENAI_API_KEY from environment

def embed_batch(texts: list[str], model="text-embedding-3-small") -> list[list[float]]:
    response = client.embeddings.create(input=texts, model=model)
    return [item.embedding for item in response.data]

# Embed in batches to avoid large single requests
BATCH_SIZE = 100
embeddings = []
for i in range(0, len(chunks), BATCH_SIZE):
    batch_texts = [c["text"] for c in chunks[i : i + BATCH_SIZE]]
    embeddings.extend(embed_batch(batch_texts))

print(f"Created {len(embeddings)} embeddings, each of dimension {len(embeddings[0])}")
```

**Check:** The dimension printed should be 1536 (the default for `text-embedding-3-small`). The number of embeddings should equal the number of chunks.

### Step 4 — Index: store in ChromaDB

```python
import chromadb

chroma_client = chromadb.PersistentClient(path="./chroma_db")
collection = chroma_client.get_or_create_collection(
    name="my_rag",
    metadata={"hnsw:space": "cosine"},  # use cosine similarity
)

collection.add(
    documents=[c["text"] for c in chunks],
    embeddings=embeddings,
    metadatas=[{"source": c["source"], "chunk_index": c["chunk_index"]} for c in chunks],
    ids=[c["id"] for c in chunks],
)

print(f"Collection now has {collection.count()} chunks")
```

**Check:** `collection.count()` matches your chunk count. A `chroma_db/` directory will have appeared.

### Step 5 — Retrieve: find the relevant chunks

```python
def retrieve(question: str, k: int = 4) -> list[dict]:
    q_embedding = embed_batch([question])[0]
    results = collection.query(
        query_embeddings=[q_embedding],
        n_results=k,
        include=["documents", "metadatas", "distances"],
    )
    hits = []
    for doc, meta, dist in zip(
        results["documents"][0],
        results["metadatas"][0],
        results["distances"][0],
    ):
        hits.append({"text": doc, "source": meta["source"], "distance": dist})
    return hits

question = "What is the main topic of the documents?"   # replace with something relevant to YOUR docs
hits = retrieve(question, k=4)
for h in hits:
    print(f"  [{h['source']}] distance={h['distance']:.3f}")
    print(f"  {h['text'][:120]}...")
    print()
```

**Check:** The returned chunks should look topically relevant to your question. Distances below 0.5 (for cosine) indicate a reasonable match.

### Step 6 — Generate: answer with grounded context

```python
def build_prompt(question: str, hits: list[dict]) -> str:
    context_blocks = []
    for i, h in enumerate(hits):
        context_blocks.append(f"[Source {i+1}: {h['source']}]\n{h['text']}")
    context = "\n\n---\n\n".join(context_blocks)

    return f"""You are a helpful assistant. Answer the question using ONLY the context below.
If the answer is not in the context, say "I don't have enough information."
Always end your answer with a "Sources:" line listing which sources you used.

CONTEXT:
{context}

QUESTION: {question}

ANSWER:"""

def ask(question: str, k: int = 4) -> str:
    hits = retrieve(question, k=k)
    prompt = build_prompt(question, hits)
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        temperature=0,
    )
    return response.choices[0].message.content

answer = ask(question)
print(answer)
```

**Check:** The answer should be grounded in your documents and end with a `Sources:` line. If it says "I don't have enough information," your documents probably do not contain the answer — ask a different question that you know the answer to.

---

## Produce the artifact

Here is the complete single-file version you should be able to run end to end. Fill in your `docs/` folder and replace the example question.

```python
# rag_minimal.py
import os
import chromadb
from openai import OpenAI
from langchain_text_splitters import RecursiveCharacterTextSplitter

# ── Config ────────────────────────────────────────────────────────────────────
DOCS_FOLDER   = "docs"
CHROMA_PATH   = "./chroma_db"
COLLECTION    = "my_rag"
EMBED_MODEL   = "text-embedding-3-small"
CHAT_MODEL    = "gpt-4o-mini"
CHUNK_SIZE    = 1200   # characters
CHUNK_OVERLAP = 150
TOP_K         = 4

# ── Clients ───────────────────────────────────────────────────────────────────
oai    = OpenAI()
chroma = chromadb.PersistentClient(path=CHROMA_PATH)
col    = chroma.get_or_create_collection(COLLECTION, metadata={"hnsw:space": "cosine"})

# ── Helpers ───────────────────────────────────────────────────────────────────
def embed(texts: list[str]) -> list[list[float]]:
    r = oai.embeddings.create(input=texts, model=EMBED_MODEL)
    return [i.embedding for i in r.data]

splitter = RecursiveCharacterTextSplitter(
    chunk_size=CHUNK_SIZE,
    chunk_overlap=CHUNK_OVERLAP,
    separators=["\n\n", "\n", " ", ""],
)

# ── INDEX PATH ────────────────────────────────────────────────────────────────
def index_docs():
    if col.count() > 0:
        print(f"Index already contains {col.count()} chunks — skipping ingest.")
        return

    chunks, metas, ids = [], [], []
    for fname in os.listdir(DOCS_FOLDER):
        path = os.path.join(DOCS_FOLDER, fname)
        if not os.path.isfile(path):
            continue
        text = open(path, encoding="utf-8").read()
        for i, piece in enumerate(splitter.split_text(text)):
            uid = f"{fname}__chunk{i}"
            chunks.append(piece)
            metas.append({"source": fname, "chunk_index": i})
            ids.append(uid)

    print(f"Indexing {len(chunks)} chunks...")
    BATCH = 100
    all_embeddings = []
    for i in range(0, len(chunks), BATCH):
        all_embeddings.extend(embed(chunks[i : i + BATCH]))

    col.add(documents=chunks, embeddings=all_embeddings, metadatas=metas, ids=ids)
    print(f"Done. Collection now has {col.count()} chunks.")

# ── QUERY PATH ────────────────────────────────────────────────────────────────
def ask(question: str) -> str:
    q_vec = embed([question])[0]
    results = col.query(
        query_embeddings=[q_vec],
        n_results=TOP_K,
        include=["documents", "metadatas", "distances"],
    )
    hits = list(zip(
        results["documents"][0],
        results["metadatas"][0],
        results["distances"][0],
    ))

    context = "\n\n---\n\n".join(
        f"[Source: {m['source']}, chunk {m['chunk_index']}]\n{doc}"
        for doc, m, _ in hits
    )
    prompt = (
        "Answer using ONLY the context below. "
        "If the answer is absent, say so. "
        "End with 'Sources:' listing which files you used.\n\n"
        f"CONTEXT:\n{context}\n\nQUESTION: {question}\n\nANSWER:"
    )
    resp = oai.chat.completions.create(
        model=CHAT_MODEL,
        messages=[{"role": "user", "content": prompt}],
        temperature=0,
    )
    return resp.choices[0].message.content

# ── Main ──────────────────────────────────────────────────────────────────────
if __name__ == "__main__":
    index_docs()
    while True:
        q = input("\nQuestion (or 'quit'): ").strip()
        if q.lower() in ("quit", "exit", "q"):
            break
        print("\n" + ask(q))
```

Run it twice: the second time `index_docs()` skips ingest because the collection already exists. That is the offline/online split made visible in your own code.

---

## Pitfalls

### 1. Embedding the wrong thing at query time

**Mistake:** Using a different embedding model to embed the query than you used to embed the chunks. The vectors live in different spaces and cosine distance between them is meaningless noise.

**Fix:** Store the model name as metadata on the collection (or hard-code it as a constant shared between ingest and query). The `EMBED_MODEL` constant in the template above enforces this.

### 2. Re-indexing on every run

**Mistake:** Calling `collection.add()` every time the script starts, producing duplicate IDs or duplicate chunks.

**Fix:** Check `col.count() > 0` before indexing, as in the template. When your corpus actually changes, either delete and recreate the collection or use `collection.upsert()` with stable IDs.

### 3. Token-counting with character limits

**Mistake:** Setting `chunk_size=1200` characters and assuming that fits in a 512-token embedding window. Characters-per-token varies — English prose averages roughly 4 characters per token, but code and some languages are denser.

**Fix:** For this lesson, characters are close enough to get started. In Lesson 3 you will switch to token-aware chunking using a tokenizer's `encode()` call directly.

### 4. Ignoring distances in retrieval

**Mistake:** Treating all top-k results as equally useful. A cosine distance of 0.08 and one of 0.72 are very different: the second result may be almost irrelevant but still makes the top-k because your corpus is small.

**Fix:** Print the distances when debugging. Add a threshold: skip any result above a maximum distance (e.g., `if dist > 0.5: continue`). You will design this more carefully in Lesson 8 when you measure recall.

### 5. The LLM ignores the context and answers from training

**Mistake:** Asking a question whose answer exists in the model's training data (e.g., "What is Python?"). The model may answer correctly without ever reading your documents, giving you false confidence that retrieval is working.

**Fix:** Use questions whose answers are only in your specific documents — a custom product spec, your own notes, something the model definitely cannot know. This makes retrieval failure visible and obvious.

### 6. Forgetting that the index is stale

**Mistake:** Adding new files to `docs/` without re-indexing, then wondering why the answers do not reflect new content.

**Fix:** For a simple local setup: delete `chroma_db/` and re-run. For production you need a document ingestion pipeline that detects changes. That design is in Lesson 10.

---

## Terms used

**Chunk** — A fragment of a source document, typically 200–600 tokens, produced by splitting. The atomic unit that gets embedded and stored.

**Chunk overlap** — A small number of characters/tokens repeated at the boundary between adjacent chunks, so content at a split boundary appears in two chunks rather than being silently cut.

**Cosine similarity / cosine distance** — A metric measuring the angle between two vectors. Cosine similarity near 1 means nearly identical direction (very similar content); cosine distance near 0 means the same. `distance = 1 - similarity` in most vector store conventions.

**Dimension** — The number of components in an embedding vector. `text-embedding-3-small` defaults to 1536. Higher dimensionality generally means more expressiveness at the cost of more storage and slower search.

**Embedding** — A numeric vector (list of floats) that represents the semantic meaning of a piece of text. Produced by an embedding model.

**Embedding model** — A neural network trained to map text to vectors such that semantically similar texts are close in vector space. You must use the same model for indexing and querying.

**Index path / offline path** — The preparatory pipeline that ingests documents, chunks them, embeds the chunks, and stores the results in a vector store. Runs before any user queries.

**Ingest** — Loading raw source documents into the pipeline, typically attaching metadata (filename, URL, date) to each.

**Metadata** — Arbitrary key-value pairs attached to each chunk in the vector store. Used for citations ("the answer came from `report.pdf`, chunk 7") and for filtered search (covered in Lesson 5).

**Query path / online path** — The live pipeline that embeds a user question, searches the vector store, assembles a prompt, and calls the LLM. Runs on every question.

**Top-k retrieval** — Asking the vector store for the k chunks nearest to the query vector. `k` is a parameter you set (commonly 3–6 for a small corpus).

**Vector** — A list of floating-point numbers. In RAG the vector is the output of an embedding model and lives in high-dimensional space where direction encodes semantic meaning.

**Vector store** — A database that stores vectors and supports approximate or exact nearest-neighbour search. ChromaDB, FAISS, Pinecone, and pgvector are examples.

---

## Going deeper

You now have a working loop. Every later lesson improves one box in the diagram you drew.

**Next — Lesson 3: Chunking Strategies.** The chunk you produce in Stage 2 is the most important input to everything downstream. Fixed-size character splitting is where most early RAG systems leave quality on the table. Lesson 3 shows you the full menu: structure-aware splitting (by heading, by sentence), semantic splitting (split where meaning changes, not where the character count overflows), and the modern trick of prepending a per-chunk LLM-generated summary so the embedding captures the chunk's role in the larger document rather than just its local vocabulary. You will learn to choose a strategy that respects the natural boundaries of your content — and measure the before/after retrieval difference to confirm it.

---

*Sources used in writing this lesson:*
- *OpenAI Embeddings API documentation: https://developers.openai.com/api/docs/guides/embeddings*
- *ChromaDB usage guide: https://docs.trychroma.com/guides*
- *LangChain RecursiveCharacterTextSplitter reference: https://reference.langchain.com/python/langchain-text-splitters/character/RecursiveCharacterTextSplitter*
