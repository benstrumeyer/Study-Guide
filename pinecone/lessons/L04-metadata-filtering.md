# Metadata Filtering: Narrowing the Search Space
> **Combine "what it means" with "what it is"**: attach structured facts to your records, then let filters enforce business constraints before similarity does the ranking.

**Tier:** Novice  ·  **Lesson handle:** Add metadata like `category`, `date`, and a boolean flag to your records, then run queries that combine semantic similarity with a metadata filter (e.g., "most similar items from 2025 in category X"). Show one query that returns fewer results purely because of the filter.

---

## Intuition

Imagine you walk into a library and ask a librarian: "Find me books that feel like *The Martian* — same vibe, same energy."

A pure vector search is exactly that request. The index scans every book, computes how close each one is to *The Martian* in meaning-space, and hands you the top-k nearest neighbors. That works beautifully — until you realize the librarian has also handed you books published in 1952, books in Mandarin, and books from the children's section, all of which happen to share some thematic coordinates with your query.

What you actually wanted was: *"Books that feel like The Martian, published after 2010, in English, from the adult science fiction section."*

The italicized constraints are not about meaning. They are about facts — structured attributes attached to the record. That is exactly what metadata filtering gives you.

Think of it as a two-stage gate:

1. **The filter gate** — a hard rule that eliminates every record that does not match your structured constraints. No similarity math required; just attribute lookup.
2. **The similarity gate** — the usual ANN search, operating only on the survivors of the first gate.

In practice, Pinecone combines these into a single query call, but the conceptual separation is real and important. The filter does not *rank* — it *includes or excludes*. The vector similarity does the ranking within whatever the filter allows through.

This lesson teaches you to design that first gate well.

---

## What's actually happening

### Metadata: structured facts attached to each record

When you upsert a vector into Pinecone, you can attach a `metadata` dictionary alongside the embedding. Pinecone stores this dictionary with the record and indexes it so that filter expressions can be evaluated efficiently at query time.

Pinecone supports five metadata value types:

| Type | Example |
|------|---------|
| String | `"category": "science-fiction"` |
| Integer | `"year": 2024` (stored as 64-bit float internally) |
| Floating-point number | `"score": 0.87` |
| Boolean | `"is_published": true` |
| List of strings | `"tags": ["rag", "retrieval", "llm"]` |

Two things that are **not** supported:
- **Null values** — do not set a key to `null`. Omit the key entirely.
- **Lists of anything other than strings** — lists of numbers or mixed lists are not supported. If you need to filter on a set of numeric IDs, store them as strings.

Each record supports up to **40 KB of metadata** (check current docs for the exact limit, as it can change). That is generous for structured attributes, but you should not embed large blobs of text directly in metadata — that is what the vector itself is for.

### The filter query language

Pinecone's filter syntax is a JSON object that mirrors the MongoDB query style. Eleven operators are available:

**Comparison operators** (work on strings, numbers, or booleans as noted):

| Operator | Meaning | Types |
|----------|---------|-------|
| `$eq` | equals | string, number, boolean |
| `$ne` | not equals | string, number, boolean |
| `$gt` | greater than | number |
| `$gte` | greater than or equal | number |
| `$lt` | less than | number |
| `$lte` | less than or equal | number |
| `$in` | value is in a list | string, number |
| `$nin` | value is not in a list | string, number |
| `$exists` | field is present on the record | string, number, boolean |

**Logical operators:**

| Operator | Meaning |
|----------|---------|
| `$and` | all sub-expressions must be true |
| `$or` | at least one sub-expression must be true |

`$and` and `$or` are the only operators allowed at the **top level** of a filter expression. You cannot put `$eq` at the top level — it must be nested inside a field expression.

A single equality filter is the simplest form:

```python
filter={"category": {"$eq": "science-fiction"}}
# shorthand — Pinecone also accepts implicit equality:
filter={"category": "science-fiction"}
```

A range filter on a number:

```python
filter={"year": {"$gte": 2020}}
```

An `$in` filter (matches if the record's field value is any one of the listed values):

```python
filter={"language": {"$in": ["en", "es", "fr"]}}
```

Note the important limit: `$in` and `$nin` each accept a maximum of **10,000 values**. For most use cases this is more than enough; for very large allow-lists you may need a different strategy (see Pitfalls).

Combining multiple constraints with `$and`:

```python
filter={
    "$and": [
        {"category": {"$eq": "science-fiction"}},
        {"year": {"$gte": 2020}},
        {"is_published": {"$eq": True}}
    ]
}
```

Using `$or` to accept multiple categories:

```python
filter={
    "$or": [
        {"category": {"$eq": "science-fiction"}},
        {"category": {"$eq": "speculative-fiction"}}
    ]
}
# cleaner with $in:
filter={"category": {"$in": ["science-fiction", "speculative-fiction"]}}
```

Nested `$and` inside `$or`:

```python
filter={
    "$or": [
        {"$and": [{"category": "science-fiction"}, {"year": {"$gte": 2020}}]},
        {"is_featured": True}
    ]
}
```

### Filtering on list-of-strings fields

If a record has `"tags": ["rag", "retrieval", "llm"]`, then `{"tags": {"$eq": "rag"}}` matches — Pinecone checks whether the value appears *anywhere* in the list. This is the correct behavior for tag-style fields, but it also means `$eq` on a list field is really "contains," not "exactly equals the whole list."

Similarly, `{"tags": {"$in": ["rag", "agents"]}}` matches if the list contains "rag" OR "agents" (or both).

### Pre-filtering: why Pinecone's approach is different from naive post-filtering

A naive implementation of "similarity search + filter" would be:

1. Run ANN search, get top-1000 results.
2. Apply the filter to those 1000 results.
3. Return the top-k survivors.

This is **post-filtering** and it has a fundamental problem: if your filter is selective (removes 95% of candidates), you might end up with far fewer than k results — or even zero — even though the full index has plenty of matching records. You asked for 10 results and got 2, not because 2 is the right answer, but because the ANN scan happened to surface mostly records that didn't match.

Pinecone uses **pre-filtering**: the metadata filter is applied *before* the ANN search begins (or tightly integrated with it), so the similarity scan operates only over the filtered candidate set. This means:

- **You reliably get k results** (assuming k matching records exist).
- **Latency is often lower than unfiltered search** for selective filters, because the search space is genuinely smaller.
- The score you get back reflects similarity among the matching records, not among all records.

This is a meaningful architectural choice. It means your filter is a hard gate, not a soft hint.

```mermaid
flowchart TD
    Q["Query vector + filter arrive"] --> P{"Post-filter or pre-filter?"}
    P -->|"Naive post-filter<br/>(not what Pinecone does)"| A["Run ANN search over full index<br/>get top-1000 by similarity"]
    A --> B["Apply metadata filter<br/>to those results"]
    B --> C["Return survivors<br/>(may be fewer than top_k)"]
    P -->|"Pinecone's pre-filter"| D["Apply metadata filter first<br/>shrink the candidate set"]
    D --> E["Run ANN search only<br/>over matching records"]
    E --> F["Return top_k<br/>(reliable count)"]
```

*Pinecone narrows the candidate set before the similarity scan runs, instead of scanning everything and discarding non-matches afterward.*

### Indexed fields and performance

By default, Pinecone indexes all metadata fields for filtering. This is the right default for most workloads.

For large-scale production systems with extensive metadata, you can configure which fields are indexed at index or namespace creation time. You do this by specifying a `schema` with `"filterable": true` on the fields you actually query:

```json
{
  "schema": {
    "fields": {
      "category": { "filterable": true },
      "year": { "filterable": true },
      "is_published": { "filterable": true }
    }
  }
}
```

Fields not marked as filterable are still stored with the record, but they won't benefit from the indexing optimization. **This choice cannot be changed after the index or namespace is created**, so plan it before you provision.

The practical rule: if you will filter on a field in queries, mark it filterable. If it is just display data you return to the user (like `"author_bio"` or `"thumbnail_url"`), there is no need to index it.

---

## The workflow (copy this)

**Goal:** Insert articles with structured metadata, then run queries that combine semantic similarity with metadata filters. Verify that a selective filter genuinely narrows the result set.

**Prerequisites:** A Pinecone index from L02 (cosine metric, 1536 dimensions for `text-embedding-3-small`) or a fresh one. Python environment with `pinecone` and `openai` packages installed.

---

**Step 1 — Connect and confirm your index**

```python
from pinecone import Pinecone

pc = Pinecone(api_key="YOUR_PINECONE_API_KEY")
index = pc.Index("my-index")
print(index.describe_index_stats())
```

---

**Step 2 — Define a metadata schema for your records**

Think of a domain with natural structured attributes. We will use a corpus of tech articles. Each article gets:

| Field | Type | Purpose |
|-------|------|---------|
| `category` | string | topic area — "ml", "infra", "security" |
| `year` | integer | publication year |
| `is_published` | boolean | draft vs. live |
| `language` | string | "en", "es", "fr", etc. |
| `tags` | list of strings | free-form topic tags |

This schema gives us equality filters, range filters, boolean filters, and list-membership filters — one of each kind to practice.

---

**Step 3 — Embed and upsert records with metadata**

```python
import openai

client = openai.OpenAI(api_key="YOUR_OPENAI_API_KEY")

articles = [
    {
        "id": "art-001",
        "text": "How transformer attention mechanisms work under the hood",
        "metadata": {
            "category": "ml",
            "year": 2025,
            "is_published": True,
            "language": "en",
            "tags": ["transformers", "attention", "deep-learning"]
        }
    },
    {
        "id": "art-002",
        "text": "Kubernetes networking deep dive for platform engineers",
        "metadata": {
            "category": "infra",
            "year": 2024,
            "is_published": True,
            "language": "en",
            "tags": ["kubernetes", "networking", "platform"]
        }
    },
    {
        "id": "art-003",
        "text": "Building RAG pipelines with vector databases",
        "metadata": {
            "category": "ml",
            "year": 2025,
            "is_published": True,
            "language": "en",
            "tags": ["rag", "retrieval", "llm"]
        }
    },
    {
        "id": "art-004",
        "text": "Construyendo sistemas de recuperacion con vectores",
        "metadata": {
            "category": "ml",
            "year": 2025,
            "is_published": True,
            "language": "es",
            "tags": ["rag", "retrieval"]
        }
    },
    {
        "id": "art-005",
        "text": "Zero trust security architecture for cloud workloads",
        "metadata": {
            "category": "security",
            "year": 2023,
            "is_published": True,
            "language": "en",
            "tags": ["zero-trust", "cloud", "security"]
        }
    },
    {
        "id": "art-006",
        "text": "Fine-tuning large language models on domain data",
        "metadata": {
            "category": "ml",
            "year": 2024,
            "is_published": False,  # draft — should not appear in published-only queries
            "language": "en",
            "tags": ["llm", "fine-tuning", "training"]
        }
    },
]

# Embed all texts in one batch call
texts = [a["text"] for a in articles]
response = client.embeddings.create(
    model="text-embedding-3-small",
    input=texts
)

# Build upsert payload
vectors = []
for article, embedding_obj in zip(articles, response.data):
    vectors.append({
        "id": article["id"],
        "values": embedding_obj.embedding,
        "metadata": article["metadata"]
    })

index.upsert(vectors=vectors)
print(f"Upserted {len(vectors)} records")
```

---

**Step 4 — Run an unfiltered query (baseline)**

```python
query_text = "retrieval augmented generation with language models"
query_response = client.embeddings.create(
    model="text-embedding-3-small",
    input=[query_text]
)
query_vector = query_response.data[0].embedding

results_unfiltered = index.query(
    vector=query_vector,
    top_k=6,
    include_metadata=True
)

print("=== Unfiltered results ===")
for match in results_unfiltered.matches:
    m = match.metadata
    print(f"  [{match.score:.4f}] {match.id} | {m['category']} | {m['year']} | published={m['is_published']}")
```

You will likely see art-003, art-004, and art-006 near the top — all semantically close to "RAG with LLMs." Notice that art-006 (the draft) appears, and art-004 (Spanish) appears.

---

**Step 5 — Add a category filter**

```python
results_ml_only = index.query(
    vector=query_vector,
    top_k=6,
    include_metadata=True,
    filter={"category": {"$eq": "ml"}}
)

print("\n=== Filtered: category = ml ===")
for match in results_ml_only.matches:
    m = match.metadata
    print(f"  [{match.score:.4f}] {match.id} | {m['category']} | {m['year']} | lang={m['language']}")
```

Only ml articles appear. The infra and security articles are gone regardless of how close they might be to your query vector.

---

**Step 6 — Add recency and publication status**

```python
results_recent_published = index.query(
    vector=query_vector,
    top_k=6,
    include_metadata=True,
    filter={
        "$and": [
            {"category": {"$eq": "ml"}},
            {"year": {"$gte": 2025}},
            {"is_published": {"$eq": True}},
            {"language": {"$eq": "en"}}
        ]
    }
)

print("\n=== Filtered: ml + year>=2025 + published + English ===")
for match in results_recent_published.matches:
    m = match.metadata
    print(f"  [{match.score:.4f}] {match.id} | {m['year']} | lang={m['language']}")
```

With only 6 records in the index, this filter should return exactly 1 result: art-003. The draft (art-006) is excluded by `is_published`. The Spanish article (art-004) is excluded by `language`. Older articles are excluded by `year`. The infra and security articles are excluded by `category`.

This is the key demonstration: **the filter returned fewer results than top_k because fewer than top_k records matched the constraints.**

---

**Step 7 — Practice with $in and $exists**

```python
# Find articles in either ml or security, published in 2023 or 2024
results_multiyear = index.query(
    vector=query_vector,
    top_k=6,
    include_metadata=True,
    filter={
        "$and": [
            {"category": {"$in": ["ml", "security"]}},
            {"year": {"$in": [2023, 2024]}}
        ]
    }
)

print("\n=== Filtered: (ml or security) AND (year 2023 or 2024) ===")
for match in results_multiyear.matches:
    m = match.metadata
    print(f"  [{match.score:.4f}] {match.id} | {m['category']} | {m['year']}")
```

```python
# Find articles that have the "rag" tag
results_rag_tag = index.query(
    vector=query_vector,
    top_k=6,
    include_metadata=True,
    filter={"tags": {"$eq": "rag"}}
)

print("\n=== Filtered: tags contains 'rag' ===")
for match in results_rag_tag.matches:
    m = match.metadata
    print(f"  [{match.score:.4f}] {match.id} | tags={match.metadata['tags']}")
```

---

## Produce the artifact

Here is the finished query pattern you should be able to write from memory after this lesson. Fill in the `<placeholders>`:

```python
from pinecone import Pinecone
import openai

pc = Pinecone(api_key="<PINECONE_KEY>")
index = pc.Index("<INDEX_NAME>")
oai = openai.OpenAI(api_key="<OPENAI_KEY>")

def filtered_search(query_text: str, category: str, min_year: int, top_k: int = 5):
    """Return the top_k most semantically similar published English articles
    in the given category published on or after min_year."""

    # 1. Embed the query
    embedding = oai.embeddings.create(
        model="text-embedding-3-small",
        input=[query_text]
    ).data[0].embedding

    # 2. Build the filter
    filt = {
        "$and": [
            {"category": {"$eq": category}},
            {"year": {"$gte": min_year}},
            {"is_published": {"$eq": True}},
            {"language": {"$eq": "en"}}
        ]
    }

    # 3. Query
    results = index.query(
        vector=embedding,
        top_k=top_k,
        include_metadata=True,
        filter=filt
    )

    return results.matches


matches = filtered_search(
    query_text="how to build a retrieval system",
    category="ml",
    min_year=2025
)

for m in matches:
    print(f"[{m.score:.4f}] {m.id} — {m.metadata}")
```

The pattern: embed → build filter dict → query with both → iterate results.

---

## Pitfalls

### 1. Using null to remove a metadata field

**Mistake:**
```python
metadata={"category": "ml", "year": None}
```
Pinecone does not support null metadata values. The upsert will succeed (the SDK may silently drop or error on null), but your filter behavior will be unpredictable.

**Fix:** Omit keys you do not have values for. If you need to check "does this field exist at all," use `$exists`:
```python
filter={"year": {"$exists": True}}
```

---

### 2. Trying to filter on a list field with exact-match semantics

**Mistake:** expecting `{"tags": {"$eq": "rag"}}` to return *only* records whose entire tags list is exactly `["rag"]`.

**Reality:** On a list-of-strings field, `$eq` means "the list contains this value." A record with `"tags": ["rag", "retrieval", "llm"]` will match.

**Fix:** This behavior is usually what you want for tag-style fields. If you need strict set equality, store a separate string field encoding the canonical tag set, and filter on that instead.

---

### 3. Using an array directly as a filter value

**Mistake:**
```python
filter={"genre": ["comedy", "documentary"]}   # INVALID
filter={"genre": {"$eq": ["comedy", "documentary"]}}  # ALSO INVALID
```

**Fix:** Use `$in` for multi-value membership tests:
```python
filter={"genre": {"$in": ["comedy", "documentary"]}}
```

---

### 4. Expecting post-filter behavior — getting fewer than top_k results and being surprised

**Mistake:** Asking for `top_k=10` and getting 2 results, then assuming Pinecone is broken.

**Reality:** Pinecone pre-filters the candidate set. If only 2 records in your index match the filter, you get 2 results. This is correct behavior.

**Fix:** This is a signal that your filter is very selective relative to your data. Either expand the filter (relax a constraint, use `$gte` instead of `$eq` on year, etc.) or accept that fewer results exist and handle a short result list in your application code.

---

### 5. Filtering on a high-cardinality field with a broad range

**Scenario:** You have a `user_id` field on every record (millions of distinct values) and you filter with `{"user_id": {"$nin": ["u-1234"]}}` — meaning "everything except this one user." This filter is almost unselective (it passes through nearly everything) and forces Pinecone to evaluate the filter expression against a huge fraction of the index.

**Fix:** Unselective filters on high-cardinality fields are expensive. Design your schema so that filters you actually run are *selective* (they substantially reduce the candidate set). For user-level isolation, namespaces (L05) are often the better tool — they provide physical separation rather than relying on filter logic.

---

### 6. Forgetting that metadata indexing configuration is permanent

**Mistake:** Creating your index with the default "index all fields," then realizing six months later that you added a high-cardinality field that is dragging down query latency — and trying to un-index it.

**Fix:** Plan your metadata schema before creating the index. Decide up front which fields will be filtered on and configure `"filterable": true` only for those. Fields you only use for display (e.g., `author_photo_url`, `full_body_text`) should not be indexed for filtering.

---

### 7. Trying to use a float/number list as a metadata value

**Mistake:**
```python
metadata={"embedding_preview": [0.12, -0.34, 0.56]}  # INVALID type
```

**Fix:** Only lists of strings are supported as metadata values. If you need numeric arrays alongside the vector, reconsider your architecture — the vector itself is the numeric array.

---

### 8. Putting $eq or a comparison operator at the top level

**Mistake:**
```python
filter={"$eq": "ml"}  # INVALID — operator at top level
```

**Fix:** Operators must be nested inside a field name:
```python
filter={"category": {"$eq": "ml"}}
```
Or use `$and`/`$or` at the top level to combine multiple field expressions.

---

## Terms used

**Metadata**
Structured key-value data attached to a vector record at upsert time. Stored alongside the vector and used to filter query results. Pinecone supports strings, numbers, booleans, and lists of strings as values.

**Metadata filter**
A JSON expression passed to a query that restricts which records are eligible to appear in results. Records that do not match the filter are excluded entirely before similarity scoring.

**Pre-filtering**
Pinecone's approach to combined filtered search: the filter is applied before (or tightly integrated with) the ANN traversal, so similarity is computed only over the matching subset. Contrast with post-filtering, where ANN results are computed first and filtered afterward.

**Post-filtering**
An alternative approach (not what Pinecone uses) where ANN search runs over the full index and the filter is applied to the result list. Problematic because it can return fewer than top_k results for selective filters.

**$eq, $ne, $gt, $gte, $lt, $lte**
Comparison filter operators. `$gt`/`$gte`/`$lt`/`$lte` are for numbers only; the equality operators work on strings, numbers, and booleans.

**$in / $nin**
Set membership operators. `$in` passes records whose field value appears in a given list; `$nin` passes records whose field value does not appear in the list. Maximum 10,000 values per expression (check current docs for exact limit).

**$exists**
Passes records that have the specified metadata key present (regardless of value).

**$and / $or**
Logical operators that combine multiple filter sub-expressions. The only operators permitted at the top level of a filter expression.

**Filterable field**
A metadata field that has been indexed for filter evaluation. By default all fields are indexed. For production workloads, you can configure which fields are filterable at index/namespace creation time — this cannot be changed afterward.

**High-cardinality field**
A metadata field with many distinct values (e.g., `user_id`, `document_uuid`). Useful for equality filters but expensive for unselective range or `$nin` filters. For strict per-entity isolation, namespaces are usually a better tool.

**Selectivity**
How much a filter narrows the candidate set. A highly selective filter passes very few records; a low-selectivity (unselective) filter passes most records. Selective filters are cheaper and faster because they reduce the ANN search space.

**Metadata size limit**
Pinecone supports up to 40 KB of metadata per record. Check current documentation for the authoritative figure as limits can be updated.

---

## Going deeper

You now know how to attach structured facts to records and enforce business constraints at query time. The natural next question is: what happens when those constraints need to *isolate data entirely* rather than just filter it — especially in a multitenant system where one tenant's data should never appear in another's results?

That is the job of **namespaces**, and it is the subject of **L05: Namespaces and Multitenancy**. You will learn that metadata filtering and namespaces solve overlapping but distinct problems: filters let you slice within a shared space, while namespaces create physically separate spaces. The right choice between them — and when to combine both — is a design decision that comes up in every real production system.

Further reading:
- [Pinecone: Filter by metadata](https://docs.pinecone.io/guides/search/filter-by-metadata) — canonical operator reference
- [Pinecone: Non-indexed field filter issues](https://docs.pinecone.io/troubleshooting/non-indexed-field-filter-issues) — when to configure selective field indexing
- [Pinecone: Namespaces vs. metadata filtering](https://docs.pinecone.io/troubleshooting/namespaces-vs-metadata-filtering) — the tradeoff you will need for L05
