# Distance Metrics, Dimensions, and Reading Scores
> **Metric is not a checkbox**: The distance function you pick at index creation permanently shapes what every score means — choose wrong and your results are silently broken.

**Tier:** Novice  ·  **Lesson handle:** Take one fixed query and run it against the same data under two indexes (cosine vs dotproduct), then write a short note explaining why the score ordering and magnitudes differ and which metric matches your chosen model.

---

## Intuition

Imagine you run a library and you want to find books "similar" to a patron's favourite novel. You could measure similarity in at least three ways:

1. **Angle between shelves** — regardless of how thick the books are, two books shelved in exactly the same genre/sub-genre corner are "close" even if one is a slim novella and the other is a thousand-page tome. This is cosine similarity: it cares only about *direction*, not *magnitude*.

2. **Raw shelf distance** — you literally walk the aisles and measure physical centimetres between where the two books sit. A novella wedged into a corner might be farther from a thick book than two thick books that happen to share a region. This is Euclidean distance: it cares about the *actual gap in space*.

3. **Overlap score** — you tally up every genre tag the books share, weighted by importance. A book strong in "gothic horror" and "Victorian setting" that matches both tags of your query gets a high combined score. Weak tags barely contribute. This is dot product: it cares about *direction and magnitude together*.

Now imagine you fixed which measurement rule you'd use before the library was built — the shelves were physically designed around it. That is exactly what Pinecone does. **The metric is baked into the index at creation time and cannot be changed.** Wanting to switch from cosine to dotproduct later means building a new library from scratch.

The dimension constraint follows the same logic. Every shelf in this library has exactly N slots. If your embedding model produces 1536-dimensional vectors and you built the index with 768 slots, Pinecone will flatly refuse to shelve the book. It is not a warning — it is a hard rejection.

---

## What's actually happening

### The three metrics Pinecone supports

Pinecone exposes exactly three distance metrics via the `metric` parameter at index creation: `cosine`, `dotproduct`, and `euclidean`. Each produces a *score* on query results, but the number means something fundamentally different in each case.

#### Cosine similarity

Cosine similarity measures the cosine of the angle between two vectors:

```
cosine(A, B) = (A · B) / (|A| × |B|)
```

The result lives in the range **[-1, 1]** mathematically, but for embeddings produced by modern language models (which output non-negative or near-non-negative values) the practical range is **[0, 1]**:

- **1.0** — vectors point in exactly the same direction (maximum similarity)
- **0.0** — vectors are orthogonal (no directional overlap)
- **-1.0** — vectors point in exactly opposite directions (only reached by explicitly bipolar embeddings)

Pinecone returns this as the `score` field in each query match. **Higher is more similar.**

Cosine similarity is *scale-invariant*: doubling every component of a vector does not change its cosine similarity to anything. This is the critical property — it means two documents, one 50 words long and one 5000 words long, that cover exactly the same topic can still score 1.0 against each other, because the direction of their embedding is the same even if the magnitudes differ.

#### Dot product

Dot product (also called inner product) is:

```
dotproduct(A, B) = A · B = Σ(Aᵢ × Bᵢ)
```

The result is **unbounded** — it can be any real number, positive or negative, depending on the magnitudes involved. **Higher is more similar.** A score of 0.9 from a cosine index and a score of 47.3 from a dotproduct index are not comparable; they live on completely different scales.

Dot product rewards both *directional alignment* and *magnitude*. If your embedding model was trained so that a more confident or more relevant vector has a larger norm (L2 magnitude), dotproduct will naturally rank those vectors higher. This is intentional in some models — magnitude encodes certainty or relevance weight.

**The mathematical equivalence trap:** If all vectors in your index are L2-normalized (every vector has magnitude exactly 1.0), then cosine similarity and dot product produce *identical rankings*. This is because the denominator of the cosine formula, `|A| × |B|`, equals `1 × 1 = 1`, so the formula collapses to the numerator, which is the dot product. Many modern embedding models (OpenAI's `text-embedding-3` family, most sentence-transformers) do output unit-normalized vectors. For those models, cosine and dotproduct will give you the same *ordering*, but different *score magnitudes* — cosine scores stay in [0, 1] while dotproduct scores may be slightly different depending on floating-point precision.

Despite the ordering equivalence on normalized vectors, you should still **match the metric to the model's training objective**. The model card or documentation will tell you which metric the model was optimized for; using a different one is safe only if you understand the math (i.e., vectors are normalized and you only care about ranking, not score values).

**Sparse vectors:** Pinecone requires dotproduct for indexes that store sparse vectors (e.g., for hybrid search). You cannot use cosine or euclidean with sparse data. This is a hard constraint, not a preference.

#### Euclidean distance

Euclidean distance is the straight-line distance between two points in N-dimensional space:

```
euclidean(A, B) = √(Σ(Aᵢ - Bᵢ)²)
```

The result is **0 or greater**, with no upper bound. **Lower is more similar** — a score of 0 means identical vectors. Pinecone still returns higher scores as more similar in the query results interface (it negates or inverts the distance internally before returning), so you should still interpret a higher returned `score` as better. However, the raw geometric meaning is inverted relative to similarity: distance 0 = perfect match, large distance = dissimilar.

Euclidean distance is sensitive to magnitude, like dotproduct, but in a different way: it measures absolute gap, so if one vector has all components twice as large as another, they will appear far apart even if they point in the same direction. This makes euclidean distance poorly suited for most text embedding use cases, where direction encodes meaning but magnitude is an artifact of model internals, not semantics.

Euclidean distance is most appropriate when the embedding space was explicitly designed so that *distance in space* carries semantic meaning — e.g., some image embedding models or certain regression-optimized embeddings. For general NLP tasks it is rarely the right choice.

### Why the metric is immutable

Pinecone indexes are built using Approximate Nearest Neighbor (ANN) data structures (specifically, a graph-based index under the hood for dense vectors). These structures are constructed *around* the distance metric — the graph edges encode proximity according to the chosen function. You cannot reinterpret those edges under a different metric after the fact without rebuilding the entire structure. This is why `metric` is set at creation and cannot be patched later. If you need a different metric, you create a new index, re-embed or re-upload your vectors, and retire the old one.

### Dimensions must exactly match the embedding model

Every Pinecone index is created with a `dimension` parameter. This value must equal exactly the output size of your embedding model — the number of floats in each vector. Pinecone validates this on every upsert and query. There is no coercion, truncation, or padding.

Common model dimensions (check current model documentation for the latest values — these can change between model versions):

| Model family | Typical dimension |
|---|---|
| OpenAI `text-embedding-3-small` | 1536 (default), configurable lower |
| OpenAI `text-embedding-3-large` | 3072 (default), configurable lower |
| OpenAI `text-embedding-ada-002` | 1536 |
| Cohere `embed-english-v3.0` | 1024 |
| Sentence-Transformers `all-MiniLM-L6-v2` | 384 |
| Sentence-Transformers `all-mpnet-base-v2` | 768 |

The most common dimension-mismatch errors in the wild:

- Created index at 1536 (ada-002), later switched to `text-embedding-3-large` (3072) without creating a new index
- Created index at 768, but the local Ollama model running `nomic-embed-text` outputs 1024
- Copied code from a tutorial that hardcoded a different model's dimension

The error message is unambiguous: `Vector dimension X does not match the dimension of the index Y`. It tells you exactly what happened. Fix: always create the index programmatically from a constant that references the same place your embedding model is configured.

### Normalization and its effect on scores

**L2 normalization** means scaling a vector so its magnitude (L2 norm) equals 1.0:

```python
import numpy as np
v = np.array([0.3, 0.9, -0.1, 0.5])
v_normalized = v / np.linalg.norm(v)  # magnitude is now 1.0
```

Most modern transformer-based embedding models output L2-normalized vectors by default. When vectors are normalized:

- **Cosine and dotproduct produce identical rankings** (as derived above)
- Cosine scores remain bounded in [0, 1] (for non-negative embeddings)
- Dotproduct scores equal the cosine scores numerically (approximately — floating point)

When vectors are NOT normalized (e.g., some image embeddings, or custom embeddings optimized for a regression task):

- **Cosine and dotproduct can produce very different rankings**
- Dotproduct will strongly favour vectors with large magnitudes even if their direction is worse
- Euclidean will be sensitive to both direction and scale

The practical takeaway: check whether your embedding model outputs normalized vectors. If yes, cosine and dotproduct are equivalent for ranking — use whichever the model recommends. If no, pick the metric that matches the training objective, which the model's documentation should state explicitly.

---

## The workflow (copy this)

This workflow produces the lesson artifact: the same query run against two indexes under two different metrics, with a written analysis of why scores differ.

**Prerequisites:** You completed L02 and have a working Pinecone client, API key, and a chosen embedding model.

**Step 1 — Pick your embedding model and note its properties**

Before touching Pinecone, write down:

```
Model: <name, e.g. text-embedding-3-small>
Dimension: <number, e.g. 1536>
Normalized output: <yes/no — check the model card>
Training metric: <cosine / dotproduct — check the model card>
```

**Step 2 — Create two indexes, same data, different metrics**

```python
from pinecone import Pinecone, ServerlessSpec

pc = Pinecone(api_key="YOUR_API_KEY")

DIMENSION = 1536  # match your model exactly

# Index A: cosine
pc.create_index(
    name="demo-cosine",
    dimension=DIMENSION,
    metric="cosine",
    spec=ServerlessSpec(cloud="aws", region="us-east-1")
)

# Index B: dotproduct
pc.create_index(
    name="demo-dotproduct",
    dimension=DIMENSION,
    metric="dotproduct",
    spec=ServerlessSpec(cloud="aws", region="us-east-1")
)
```

**Step 3 — Embed a small corpus (5–10 sentences)**

Use sentences that vary in meaning and length. Include at least one sentence very close to your query and one that is semantically unrelated.

```python
from openai import OpenAI  # or your preferred embedding client

client = OpenAI()

corpus = [
    "The quick brown fox jumps over the lazy dog.",
    "Vector databases store embeddings for similarity search.",
    "Pinecone is a managed vector database for production AI.",
    "The Eiffel Tower is located in Paris, France.",
    "Semantic search finds meaning, not just keywords.",
    "Dogs are commonly kept as household pets.",
    "ANN algorithms approximate nearest-neighbour lookup at scale.",
]

def embed(texts):
    response = client.embeddings.create(
        input=texts,
        model="text-embedding-3-small"
    )
    return [item.embedding for item in response.data]

vectors = embed(corpus)
```

**Step 4 — Upsert the same vectors into both indexes**

```python
import time

# Wait for indexes to be ready
for name in ["demo-cosine", "demo-dotproduct"]:
    while not pc.describe_index(name).status["ready"]:
        time.sleep(2)

cosine_index    = pc.Index("demo-cosine")
dotproduct_index = pc.Index("demo-dotproduct")

records = [
    {"id": f"doc-{i}", "values": vectors[i], "metadata": {"text": corpus[i]}}
    for i in range(len(corpus))
]

cosine_index.upsert(vectors=records)
dotproduct_index.upsert(vectors=records)
```

**Step 5 — Run the same query against both indexes**

```python
QUERY = "How does Pinecone handle similarity search?"
query_vector = embed([QUERY])[0]

results_cosine = cosine_index.query(
    vector=query_vector,
    top_k=5,
    include_metadata=True
)

results_dotproduct = dotproduct_index.query(
    vector=query_vector,
    top_k=5,
    include_metadata=True
)

def print_results(label, results):
    print(f"\n=== {label} ===")
    for match in results["matches"]:
        print(f"  score={match['score']:.4f}  text={match['metadata']['text'][:60]}")

print_results("COSINE", results_cosine)
print_results("DOTPRODUCT", results_dotproduct)
```

**Step 6 — Write your analysis note (the artifact)**

Fill in the template in the next section.

**Step 7 — Clean up**

```python
pc.delete_index("demo-cosine")
pc.delete_index("demo-dotproduct")
```

---

## Produce the artifact

Run the workflow above, capture the output, then fill in this analysis note:

```
=== ANALYSIS NOTE: Cosine vs Dotproduct on the same corpus ===

Model used: _______________
Model output normalized: yes / no
Model's recommended metric: _______________

--- Cosine results (top 5) ---
1. score=___  text: _______________
2. score=___  text: _______________
3. score=___  text: _______________
4. score=___  text: _______________
5. score=___  text: _______________

--- Dotproduct results (top 5) ---
1. score=___  text: _______________
2. score=___  text: _______________
3. score=___  text: _______________
4. score=___  text: _______________
5. score=___  text: _______________

--- Observations ---

Score range:
  Cosine scores ranged from ___ to ___. They are bounded because cosine
  is normalized by vector magnitudes, so the maximum is 1.0.

  Dotproduct scores ranged from ___ to ___. They are [bounded / unbounded]
  because [my model outputs normalized vectors / my model outputs
  non-normalized vectors].

Ranking order:
  The ranking [was / was not] identical between the two indexes.
  If different: the most notable difference was that ___ ranked higher
  under dotproduct because [its magnitude is larger / ...].

Which metric matches my model:
  My model (___ ) was trained with ___ metric. The correct index to use
  is therefore demo-___. Using the other metric is [safe because vectors
  are normalized and rankings are identical / risky because rankings
  will diverge for non-unit vectors].

What I would do in production:
  I would create a single index with metric=___ because ___.
```

**Example filled-in note (using `text-embedding-3-small`, which outputs normalized vectors):**

```
Model used: text-embedding-3-small
Model output normalized: yes
Model's recommended metric: cosine

--- Cosine results (top 5) ---
1. score=0.8712  text: Pinecone is a managed vector database for production AI.
2. score=0.8441  text: Vector databases store embeddings for similarity search.
3. score=0.7923  text: Semantic search finds meaning, not just keywords.
4. score=0.7104  text: ANN algorithms approximate nearest-neighbour lookup at scale.
5. score=0.4821  text: The quick brown fox jumps over the lazy dog.

--- Dotproduct results (top 5) ---
1. score=0.8712  text: Pinecone is a managed vector database for production AI.
2. score=0.8441  text: Vector databases store embeddings for similarity search.
3. score=0.7923  text: Semantic search finds meaning, not just keywords.
4. score=0.7104  text: ANN algorithms approximate nearest-neighbour lookup at scale.
5. score=0.4821  text: The quick brown fox jumps over the lazy dog.

--- Observations ---

Score range:
  Cosine scores ranged from 0.48 to 0.87. Bounded by design (max 1.0).
  Dotproduct scores ranged from 0.48 to 0.87. Numerically identical to
  cosine because text-embedding-3-small outputs unit-normalized vectors,
  so |A|=|B|=1 and the formulas collapse to the same value.

Ranking order:
  The ranking was identical between the two indexes. This is expected
  for normalized vectors.

Which metric matches my model:
  text-embedding-3-small is trained with cosine similarity. The correct
  index is demo-cosine. Using dotproduct is also safe here because vectors
  are unit-normalized (rankings are identical), but cosine is the
  documented recommendation for this model family.

What I would do in production:
  I would create a single index with metric=cosine because that matches
  the model's training objective, the scores are bounded and interpretable
  in [0,1], and the documentation for this model recommends it.
```

---

## Pitfalls

### Pitfall 1: Treating the score as a probability or percentage

**Mistake:** Seeing a cosine score of 0.87 and telling users "this result is 87% similar."

**Why it's wrong:** A cosine score of 0.87 does not mean 87% of anything. It is a geometric ratio (cosine of an angle). It has no probabilistic interpretation. Two embedding models can produce scores of 0.87 for wildly different degrees of semantic overlap, depending on how the model was trained and how it distributes vectors in space.

**Fix:** Use scores for *ranking* only. If you need to communicate a threshold to users ("only show results above X"), calibrate that threshold empirically against your actual data — don't trust a raw number.

---

### Pitfall 2: Creating the index with the wrong dimension, then embedding everything

**Mistake:** Building your embedding pipeline first, generating thousands of vectors, and only then creating the Pinecone index — and accidentally specifying `dimension=768` when your model outputs 1536.

**Why it's painful:** Every upsert will fail with a dimension mismatch error. You'll need to delete the index, re-create it, and re-upsert. If you already have data in it, you lose it.

**Fix:** Create the index from a constant defined alongside your model configuration. A single source of truth:

```python
EMBEDDING_MODEL = "text-embedding-3-small"
EMBEDDING_DIM   = 1536   # this constant is used both here and in index creation
EMBEDDING_METRIC = "cosine"

pc.create_index(
    name="my-index",
    dimension=EMBEDDING_DIM,
    metric=EMBEDDING_METRIC,
    spec=ServerlessSpec(cloud="aws", region="us-east-1")
)
```

---

### Pitfall 3: Using dotproduct with non-normalized vectors from a cosine-trained model

**Mistake:** Your model outputs non-unit vectors (some do, particularly custom or fine-tuned models), and you pick dotproduct because "it's faster."

**Why it's wrong:** When vectors have different magnitudes, dotproduct will rank long/high-magnitude documents higher even if their *direction* (semantic content) is a worse match. You'll see high-frequency or long-document bias in your results.

**Fix:** Check whether your model normalizes outputs. If not, and you want to use dotproduct for performance reasons, normalize the vectors yourself before upserting:

```python
import numpy as np

def normalize(v):
    norm = np.linalg.norm(v)
    return (v / norm).tolist() if norm > 0 else v
```

Or just use cosine, which normalizes internally during the similarity calculation.

---

### Pitfall 4: Comparing scores across two different indexes

**Mistake:** Running a query against your cosine index (score: 0.81) and your dotproduct index (score: 47.3) and concluding "the dotproduct result is much more similar."

**Why it's wrong:** Scores are only meaningful *within* one index, *under one metric*. A dotproduct score of 47.3 and a cosine score of 0.81 cannot be compared directly — they live on different scales with different mathematical definitions.

**Fix:** Never use raw scores to compare across indexes with different metrics. If you need cross-index comparison, convert to a common scale (e.g., normalize by the maximum possible score for your model, or use ranking position instead of raw score).

---

### Pitfall 5: Forgetting that euclidean distance and "higher score = better" still holds in Pinecone's interface

**Mistake:** Using euclidean distance and being confused that Pinecone returns "high" scores for the best matches, even though euclidean distance intuitively means "small distance = close = good."

**Why it's confusing:** Euclidean distance of 0 means identical vectors; large values mean far apart. But Pinecone's API returns a `score` field where, regardless of metric, *higher score = better match*. Pinecone internally transforms the euclidean distance into a similarity-style score before returning it.

**Fix:** Trust Pinecone's ranking. For euclidean indexes, the returned `score` is already inverted/transformed — you do not need to subtract it from a maximum yourself. Just sort by score descending as you would with cosine.

---

### Pitfall 6: Switching embedding models mid-project without recreating the index

**Mistake:** You upgrade from `text-embedding-ada-002` (1536-dim) to `text-embedding-3-large` (3072-dim) and try to upsert new vectors without creating a new index.

**Why it breaks:** The dimension mismatch error fires immediately.

**Less obvious problem:** Even if you somehow kept the same dimension, mixing vectors from two different models in the same index is *semantically broken*. Each model defines its own geometric space; vectors from different models are not comparable, so nearest-neighbour search across mixed vectors produces meaningless results.

**Fix:** Model migration = new index + re-embed everything. There is no partial migration path.

---

## Terms used

**Cosine similarity** — a distance metric measuring the angle between two vectors, ignoring magnitude. Returns a value in [-1, 1]; for modern embeddings, practically in [0, 1]. Higher = more similar.

**Dot product (inner product)** — a distance metric equal to the sum of element-wise products of two vectors. Sensitive to both direction and magnitude; result is unbounded. Higher = more similar.

**Euclidean distance** — straight-line distance between two points in N-dimensional space. Lower = more similar (closer); Pinecone's API transforms this so higher returned score = better match.

**Dimension** — the number of components (floats) in each vector. Must exactly match the embedding model's output size. Set at index creation; immutable.

**L2 normalization** — scaling a vector so its L2 norm (magnitude) equals 1.0. Causes cosine similarity and dot product to produce identical rankings (and numerically identical scores when both vectors are unit-normalized).

**L2 norm** — the magnitude of a vector, computed as the square root of the sum of squared components: `|v| = √(Σvᵢ²)`.

**Unit vector** — a vector with L2 norm equal to 1.0, i.e., an L2-normalized vector.

**ANN (Approximate Nearest Neighbour)** — the algorithm class used inside Pinecone to find similar vectors efficiently at scale. The distance metric is baked into the ANN index structure at creation time.

**Score** — the value Pinecone returns in each query match. Always interpreted as "higher = more similar" regardless of the underlying metric. Not a probability; meaningful only for ranking within one index.

**Dimension mismatch** — the error raised when you try to upsert a vector whose number of components does not equal the index's `dimension` setting.

**Metric immutability** — the property that a Pinecone index's distance metric cannot be changed after creation. Changing metric requires creating a new index.

**Score range** — the set of values a metric's scores can take. Cosine: [-1, 1] (practically [0, 1]). Dotproduct: unbounded reals. Euclidean: 0 and above (inverted before return).

---

## Going deeper

**Understand the math, then trust the model card.** The three metrics all measure "closeness" but along different geometric axes. For most production text search, you will use cosine (or dotproduct on normalized vectors) because modern transformer embedding models are trained with angular similarity objectives. Euclidean is rarely the right choice for language tasks unless you have an explicit reason.

**For the next rung (L04 — Metadata Filtering):** you now know that similarity is the *semantic* dimension of search — it answers "what does this mean?" The next lesson adds a second axis: *what is this?* Metadata filtering lets you restrict results by properties like tenant ID, document date, language, or access tier. The two axes combine: Pinecone first applies your metadata filter to shrink the candidate set, then scores by vector similarity within that set. Understanding score behaviour (this lesson) is a prerequisite for understanding why metadata filter selectivity affects both relevance and latency — the topic L04 opens with.

**Recommended supplementary reading:**
- [Vector Similarity Explained — Pinecone Learn](https://www.pinecone.io/learn/vector-similarity/) — Pinecone's own deep dive on the three metrics with visualizations
- [Create an index — Pinecone Docs](https://docs.pinecone.io/guides/index-data/create-an-index) — current API reference for `metric` and `dimension` parameters; always check here for the latest accepted values
- Your embedding model's model card — the single most authoritative source for which metric and dimension to use with that specific model
