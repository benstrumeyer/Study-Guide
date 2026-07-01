# Your First Index: Create, Upsert, Query
> **Hands on keyboard**: provision an index, write vectors, read them back by similarity — end to end in one sitting.

**Tier:** Beginner  ·  **Lesson handle:** Create a serverless index, upsert ~20 records you embedded yourself, and run a query that returns the top-5 nearest matches with their scores. Confirm that re-upserting an existing id replaces it rather than duplicating.

---

## Intuition

Picture a library where every book has been reduced to a single GPS coordinate in a very large building. "Similar books" means "nearby coordinates." When you walk in and say "I want something like *this*," the librarian doesn't scan titles — she just finds the cluster of coordinates nearest yours and hands you those books.

Pinecone is the building. Your job in this lesson is to:

1. **Lay out the building** — create an index with the right dimensions and distance rule.
2. **Place the books** — upsert records, each one a coordinate plus a label.
3. **Ask a question** — query with a new coordinate and get back the nearest books with scores.

Everything else in the Pinecone universe is commentary on this three-step loop.

One more analogy worth locking in: upsert is short for *update-or-insert*. If the id already exists, the record is **replaced**. If it doesn't, it's **inserted**. There is no separate "update" verb. This is intentional — vectors and their metadata are treated as atomic units.

---

## What's Actually Happening

### The object hierarchy

Pinecone organizes resources in four nested layers:

```
Organization
  └── Project
        └── Index
              └── Namespace (covered in L05)
```

- **Organization** — your account or team's billing boundary.
- **Project** — a logical workspace inside an org. API keys belong to a project.
- **Index** — the actual vector store. This is the main object you'll work with. Think of it as one table in a relational database, but every row is a high-dimensional point.
- **Namespace** — a partition inside an index (optional at this rung; you'll use the default namespace for now).

When you call `pc.create_index(...)`, you are provisioning a new Index inside your current Project.

### What a record is

Every record stored in Pinecone has exactly this shape:

```
{
  "id":       "some-unique-string",   # required, the primary key
  "values":   [0.12, -0.44, ...],     # required, the vector
  "metadata": { "key": "value", ... } # optional, arbitrary key-value pairs
}
```

- `id` is your primary key. It must be unique within a namespace. Pinecone does not auto-generate ids — you own them.
- `values` is the dense float vector. Its length **must match the dimension you declared when you created the index**. This is the most common source of errors for newcomers.
- `metadata` is a flat dictionary of strings, numbers, booleans, or lists of strings. Metadata is what lets you filter results later (L04). For now, use it to label your records so you can read query results like a human.

### The three daily verbs

| Verb | What it does |
|------|-------------|
| `upsert` | Write one or more records. Replace any existing record with the same id. |
| `query` | Find the top-k records nearest to a given vector. Returns ids, scores, and optionally values/metadata. |
| `fetch` | Retrieve one or more records by exact id — no similarity involved. |
| `delete` | Remove records by id (or by metadata filter, covered in L04). |

You will use `upsert` and `query` constantly. `fetch` is useful for debugging ("what did I actually store for this id?"). `delete` is used for data lifecycle management.

### Serverless vs. pod-based indexes

Pinecone offers two index types: **serverless** and **pod-based**. Serverless is the default for new users and is what you'll create here. In serverless:

- You don't provision compute capacity upfront — you pay for what you use.
- You specify a **cloud provider** (e.g., `aws`) and a **region** (e.g., `us-east-1`).
- Pinecone handles scaling, replication, and infrastructure entirely.

Pod-based indexes (covered conceptually in L06) give more explicit control over hardware but require capacity planning. For learning and most production RAG workloads, serverless is the right starting point.

### Dimension and metric: why they must match your embedding model

When you create an index you must declare:

- **`dimension`** — the length of every vector you'll store. If your embedding model outputs 1536-dimensional vectors, every record must have exactly 1536 floats. Mismatch = error at upsert time.
- **`metric`** — the distance function used to compare vectors. Options are `cosine`, `euclidean`, and `dotproduct`. The metric must be appropriate for your embedding model.

The table below covers the three options at a practical level:

| Metric | Formula intuition | When to use |
|--------|------------------|-------------|
| `cosine` | Angle between vectors; ignores magnitude | Most text embedding models (OpenAI, Cohere, etc.). The model normalizes vectors; you care about direction, not length. |
| `dotproduct` | Magnitude × cosine; rewards long vectors | Models that are trained to be compared via inner product (e.g., bi-encoder retrieval models trained with dot-product loss). Check your model card. |
| `euclidean` | Straight-line distance in N-D space | Image embeddings, or models trained with Euclidean distance objectives. Less common for text. |

**The rule:** look up your embedding model's documentation, find what similarity function it was trained with, and use that. Using the wrong metric will silently return plausible-looking but wrong results — one of the hardest bugs to notice.

For this lesson we'll use `text-embedding-3-small` from OpenAI, which outputs **1536 dimensions** and should be compared with **cosine** similarity.

---

## The Workflow (copy this)

### Prerequisites

```bash
pip install pinecone openai
```

You need:
- A Pinecone account (free tier is sufficient). Get an API key from the Pinecone console under your project's "API Keys" section.
- An OpenAI API key (for generating embeddings). Any embedding model works — adjust `dimension` and `metric` to match.

### Step 1 — Connect to Pinecone

```python
from pinecone import Pinecone, ServerlessSpec

pc = Pinecone(api_key="YOUR_PINECONE_API_KEY")
```

`Pinecone(...)` is the client. All operations go through this object. Your API key determines which Project you're working in.

### Step 2 — Create a serverless index

```python
INDEX_NAME = "lesson-02-demo"
DIMENSION  = 1536      # must match your embedding model's output size
METRIC     = "cosine"  # must match how your model was trained

if INDEX_NAME not in pc.list_indexes().names():
    pc.create_index(
        name=INDEX_NAME,
        dimension=DIMENSION,
        metric=METRIC,
        spec=ServerlessSpec(
            cloud="aws",
            region="us-east-1"
        )
    )
```

The `if ... not in` guard makes this script idempotent — safe to re-run. Index creation is asynchronous; for a quick script, add a short wait or poll `describe_index` until status is `Ready`. For this lesson the index is typically ready within a few seconds.

```python
import time

while not pc.describe_index(INDEX_NAME).status["ready"]:
    print("Waiting for index to be ready...")
    time.sleep(2)

print("Index is ready.")
```

### Step 3 — Generate embeddings for your records

We'll embed 20 short sentences spanning a few topic clusters so the query results are clearly meaningful.

```python
from openai import OpenAI

oai = OpenAI(api_key="YOUR_OPENAI_API_KEY")

SENTENCES = [
    # Cooking
    "How to make a perfect omelette",
    "French cooking techniques for beginners",
    "The science of caramelization in onions",
    "Tips for seasoning a cast iron pan",
    "Why resting meat after cooking matters",
    # Space
    "The formation of black holes explained",
    "How the James Webb telescope captures infrared light",
    "What happens inside a neutron star",
    "The difference between a meteor and a meteorite",
    "How rocket engines generate thrust in a vacuum",
    # Programming
    "Understanding Python list comprehensions",
    "What is the difference between a stack and a queue",
    "How garbage collection works in modern languages",
    "Recursion versus iteration: when to use each",
    "What does Big-O notation actually measure",
    # History
    "The causes of the First World War",
    "How the Roman Empire managed its provinces",
    "The role of the printing press in the Reformation",
    "Why did the Byzantine Empire last so long",
    "The economic roots of the French Revolution",
]

def embed_batch(texts: list[str]) -> list[list[float]]:
    response = oai.embeddings.create(
        input=texts,
        model="text-embedding-3-small"
    )
    return [item.embedding for item in response.data]

vectors = embed_batch(SENTENCES)
print(f"Got {len(vectors)} embeddings, each {len(vectors[0])} dimensions.")
```

### Step 4 — Upsert records into the index

```python
index = pc.Index(INDEX_NAME)

records = []
for i, (sentence, vector) in enumerate(zip(SENTENCES, vectors)):
    records.append({
        "id":     f"sentence-{i:02d}",
        "values": vector,
        "metadata": {
            "text":  sentence,
            "topic": ["cooking", "space", "programming", "history"][i // 5]
        }
    })

# Pinecone recommends batching upserts; for 20 records one batch is fine.
upsert_response = index.upsert(vectors=records)
print(upsert_response)
# -> {'upserted_count': 20}
```

`upserted_count` confirms how many records were written. If you upsert the same ids again, the count still reflects the number processed — the records are replaced, not added again.

### Step 5 — Query for nearest neighbors

Let's ask: "What is the best way to cook eggs?" — a question in the cooking cluster.

```python
QUERY_TEXT = "What is the best way to cook eggs?"

query_vector = embed_batch([QUERY_TEXT])[0]

results = index.query(
    vector=query_vector,
    top_k=5,
    include_metadata=True
)

print("\nTop 5 results:")
for match in results["matches"]:
    print(f"  [{match['score']:.4f}]  {match['id']}  —  {match['metadata']['text']}")
```

Expected output (scores will vary, order should be consistent):

```
Top 5 results:
  [0.8821]  sentence-00  —  How to make a perfect omelette
  [0.8643]  sentence-01  —  French cooking techniques for beginners
  [0.8401]  sentence-02  —  The science of caramelization in onions
  [0.8209]  sentence-04  —  Why resting meat after cooking matters
  [0.8187]  sentence-03  —  Tips for seasoning a cast iron pan
```

All five cooking sentences surface. No space, programming, or history records appear in the top 5 — the semantic clusters are working.

### Step 6 — Verify upsert-replaces (not duplicates)

```python
# Change the text of sentence-00 and re-upsert it.
new_vector = embed_batch(["How to scramble eggs perfectly"])[0]

index.upsert(vectors=[{
    "id":     "sentence-00",
    "values": new_vector,
    "metadata": {
        "text":  "How to scramble eggs perfectly",
        "topic": "cooking"
    }
}])

# Fetch by id to confirm the replacement.
fetched = index.fetch(ids=["sentence-00"])
record = fetched["vectors"]["sentence-00"]
print(record["metadata"]["text"])
# -> "How to scramble eggs perfectly"
```

The original "How to make a perfect omelette" is gone. `sentence-00` now holds the new vector and new metadata. There is still only one record with that id — upsert never duplicates.

### Step 7 — Clean up (optional)

```python
pc.delete_index(INDEX_NAME)
```

Deletes the index and all its data permanently. Omit this if you want to keep experimenting.

---

## Produce the Artifact

Here is the complete standalone script. Fill in your API keys and run it.

```python
"""
L02 artifact: create index, upsert 20 records, query top-5, verify upsert-replace.
"""

import time
from pinecone import Pinecone, ServerlessSpec
from openai import OpenAI

# ── Config ──────────────────────────────────────────────────────────────────
PINECONE_API_KEY = "YOUR_PINECONE_API_KEY"
OPENAI_API_KEY   = "YOUR_OPENAI_API_KEY"
INDEX_NAME       = "lesson-02-demo"
DIMENSION        = 1536
METRIC           = "cosine"

SENTENCES = [
    "How to make a perfect omelette",
    "French cooking techniques for beginners",
    "The science of caramelization in onions",
    "Tips for seasoning a cast iron pan",
    "Why resting meat after cooking matters",
    "The formation of black holes explained",
    "How the James Webb telescope captures infrared light",
    "What happens inside a neutron star",
    "The difference between a meteor and a meteorite",
    "How rocket engines generate thrust in a vacuum",
    "Understanding Python list comprehensions",
    "What is the difference between a stack and a queue",
    "How garbage collection works in modern languages",
    "Recursion versus iteration: when to use each",
    "What does Big-O notation actually measure",
    "The causes of the First World War",
    "How the Roman Empire managed its provinces",
    "The role of the printing press in the Reformation",
    "Why did the Byzantine Empire last so long",
    "The economic roots of the French Revolution",
]

# ── Clients ─────────────────────────────────────────────────────────────────
pc  = Pinecone(api_key=PINECONE_API_KEY)
oai = OpenAI(api_key=OPENAI_API_KEY)

# ── Embed ────────────────────────────────────────────────────────────────────
def embed(texts):
    resp = oai.embeddings.create(input=texts, model="text-embedding-3-small")
    return [item.embedding for item in resp.data]

# ── Create index ─────────────────────────────────────────────────────────────
if INDEX_NAME not in pc.list_indexes().names():
    pc.create_index(
        name=INDEX_NAME,
        dimension=DIMENSION,
        metric=METRIC,
        spec=ServerlessSpec(cloud="aws", region="us-east-1")
    )
    while not pc.describe_index(INDEX_NAME).status["ready"]:
        print("Waiting for index..."); time.sleep(2)

index = pc.Index(INDEX_NAME)

# ── Upsert ───────────────────────────────────────────────────────────────────
vecs  = embed(SENTENCES)
topic = ["cooking"] * 5 + ["space"] * 5 + ["programming"] * 5 + ["history"] * 5
records = [
    {"id": f"sentence-{i:02d}", "values": v, "metadata": {"text": s, "topic": t}}
    for i, (s, v, t) in enumerate(zip(SENTENCES, vecs, topic))
]
resp = index.upsert(vectors=records)
print(f"Upserted: {resp}")

# ── Query ────────────────────────────────────────────────────────────────────
query_vec = embed(["What is the best way to cook eggs?"])[0]
results   = index.query(vector=query_vec, top_k=5, include_metadata=True)
print("\nTop 5 matches:")
for m in results["matches"]:
    print(f"  [{m['score']:.4f}]  {m['id']}  —  {m['metadata']['text']}")

# ── Verify upsert-replace ────────────────────────────────────────────────────
new_vec = embed(["How to scramble eggs perfectly"])[0]
index.upsert(vectors=[{
    "id":     "sentence-00",
    "values": new_vec,
    "metadata": {"text": "How to scramble eggs perfectly", "topic": "cooking"}
}])
fetched = index.fetch(ids=["sentence-00"])
print("\nAfter re-upsert, sentence-00 text:",
      fetched["vectors"]["sentence-00"]["metadata"]["text"])

# ── Cleanup (comment out to keep the index) ───────────────────────────────────
# pc.delete_index(INDEX_NAME)
```

**Success criteria:**
- `upserted_count` is 20 after the first upsert.
- Top-5 query results are all cooking sentences.
- After re-upsert, `fetch("sentence-00")` returns the new text, not the old one.

---

## Pitfalls

### 1. Dimension mismatch at upsert time

**Symptom:** `PineconeApiException: dimension X does not match index dimension Y`

**Cause:** You created the index with `dimension=1536` but generated vectors with a different model that outputs, say, 768 dimensions, or vice versa.

**Fix:** The dimension is immutable after index creation. Either use the embedding model you intended, or delete and recreate the index with the correct dimension. Always declare the dimension constant next to the model name so they're visually coupled:

```python
EMBED_MODEL = "text-embedding-3-small"
DIMENSION   = 1536  # <-- belongs to the model above; change both together
```

### 2. Wrong metric for your model

**Symptom:** Results look plausible but rankings feel off — queries return semantically unrelated results near the top.

**Cause:** Using `euclidean` when the model was trained with cosine similarity, or `dotproduct` when vectors are not unit-normalized.

**Fix:** Consult your model card. For virtually all OpenAI and Cohere text embedding models, `cosine` is correct. The metric is also immutable after index creation — recreate the index if you chose wrong.

### 3. Calling `index.query()` before the index is ready

**Symptom:** `index.query(...)` returns an error or empty results immediately after `create_index`.

**Cause:** Index provisioning is asynchronous.

**Fix:** Poll `pc.describe_index(INDEX_NAME).status["ready"]` before sending any data plane calls, as shown in Step 2 above.

### 4. Expecting upsert to fail on duplicate ids

**Symptom:** You upsert the same id twice expecting an error, but instead the record silently changes.

**Cause:** This is the intended behavior — upsert is a replace-or-insert operation by design.

**Fix:** This isn't a bug to fix; it's semantics to internalize. If you need to detect "this id already exists," use `fetch` before upserting.

### 5. Forgetting `include_metadata=True` in query

**Symptom:** `results["matches"][0]["metadata"]` throws a `KeyError`.

**Cause:** Metadata is not returned by default — you must opt in with `include_metadata=True`.

**Fix:** Add the parameter. Similarly, `include_values=True` is required to get raw vector floats back in query results (you rarely need this for application logic, but it's useful for debugging).

### 6. Upserting too many vectors in a single call

**Symptom:** `PineconeApiException: Request body too large` or timeouts.

**Cause:** A single upsert call has a maximum payload size (check current docs for the exact limit — it is subject to change, but typically 1,000 vectors or 2 MB, whichever is smaller).

**Fix:** Batch your upserts:

```python
BATCH_SIZE = 100

for i in range(0, len(records), BATCH_SIZE):
    batch = records[i : i + BATCH_SIZE]
    index.upsert(vectors=batch)
```

### 7. Index name conflicts across projects

**Symptom:** `create_index` succeeds but you're writing to the wrong data.

**Cause:** Index names are scoped to a project. If you have multiple projects under one org, make sure your API key belongs to the project you intend to use.

**Fix:** Verify with `pc.describe_index(INDEX_NAME)` and check the `host` URL — it encodes the project name.

---

## Terms Used

**Index**
The primary Pinecone storage object. Analogous to a table in a relational database. Holds records and is queryable by vector similarity. Created once with fixed `dimension` and `metric`.

**Record**
The atomic unit stored in an index. Consists of an `id` (string), `values` (float list), and optional `metadata` (dict).

**Dimension**
The length of every vector stored in an index. Must be identical across all records in the index and must match the output size of your embedding model.

**Metric**
The distance function used to compare vectors. Options: `cosine`, `euclidean`, `dotproduct`. Chosen at index creation time and cannot be changed afterward.

**Upsert**
The write verb in Pinecone. Inserts a record if the id is new; replaces the record entirely if the id already exists. There is no separate "update."

**Query**
The similarity-search verb. Takes a vector and returns the top-k nearest records from the index, along with a score for each.

**Fetch**
An exact-lookup verb. Returns specific records by id with no similarity computation.

**Score**
A floating-point value returned per match indicating similarity to the query vector. For `cosine`, higher is more similar (range roughly 0–1 for normalized vectors). For `euclidean`, lower is more similar (it's a distance). Always interpret scores relative to the metric in use.

**top_k**
The maximum number of results to return from a query. The actual number may be lower if the index contains fewer records than `top_k`.

**ServerlessSpec**
The Python SDK object used to configure a serverless index during creation. Accepts `cloud` and `region` arguments.

**Upserted count**
The number returned by `index.upsert()` confirming how many records were processed in the call.

**Namespace**
A partition within an index. All data in this lesson lands in the default namespace. Covered in depth in L05.

---

## Going Deeper

You now own the complete read/write cycle against a live vector database. The natural next question is: "How do I know my results are *actually* good?" That means understanding what the score numbers really mean, when cosine versus dotproduct versus euclidean is the right choice, and what a dimension-mismatch failure looks like in a real system.

**L03 — Distance Metrics, Dimensions, and Reading Scores** picks up exactly here: it takes the `metric` parameter from a checkbox you filled in to a deliberate engineering decision you can defend, teaches you to read scores correctly for each metric, and shows you the two bugs — wrong metric and dimension mismatch — that silently wreck relevance before you ever realize it.
