# Namespaces and Multitenancy
> **Hard walls, not soft filters**: namespaces are Pinecone's primary isolation primitive — a query in tenant A's namespace can never see tenant B's records.

**Tier:** Intermediate  ·  **Lesson handle:** Reorganize your data into per-tenant namespaces, prove that a query in tenant A's namespace never returns tenant B's records, and write a decision note on when you'd use namespaces vs a tenant metadata field instead.

---

## Intuition

Picture a large open-plan library. Every book sits on shelves that run from wall to wall, and a librarian roams the entire floor helping any patron find anything. That's a single-namespace index: every record is visible to every query, and relevance is determined purely by similarity score.

Now imagine the library installs floor-to-ceiling glass partitions, dividing the floor into separate reading rooms — one for each corporate tenant. A patron who walks into Room A can only see the shelves in Room A. The librarian who serves Room A never crosses into Room B, so there's no risk of accidentally returning Room B's confidential research papers. The rooms don't share staff or shelf space, so a rush of activity in Room A doesn't slow down Room B. And when a tenant's contract ends, you can clear out their room without touching any other room.

That is what a **namespace** does in Pinecone. It is a logical partition inside a single index. Every upsert, query, fetch, list, and delete operation targets exactly one namespace. There is no built-in cross-namespace query — you can't accidentally (or intentionally) leak one tenant's records into another tenant's results. The partition is enforced by the API itself, not by your application code filtering results after the fact.

This distinction matters because it changes the failure mode. With metadata filtering, the worst a bug can do is return unfiltered results — your tenant sees other tenants' data. With namespaces, a missing or wrong namespace parameter just changes which partition you're searching; the API doesn't merge namespaces for you.

---

## What's actually happening

### The anatomy of a namespace

An index in Pinecone is not a flat array of vectors. Internally it is organized into one or more **namespaces**, each of which maintains its own set of records — vectors plus their IDs and metadata. When you provision an index you don't declare namespaces upfront; they spring into existence automatically the first time you upsert records into them, and they disappear automatically once all records in them are deleted (or when you call the delete-namespace operation explicitly).

Every record lives in exactly one namespace. There is no concept of a record "belonging to multiple namespaces."

The **default namespace** is a special, unnamed partition. If you omit the `namespace` parameter on any operation, Pinecone routes the request to the default namespace. In practice, most production multitenant systems never use the default namespace — they always pass an explicit tenant-scoped name — but it exists and behaves identically to any named namespace.

```mermaid
erDiagram
    INDEX ||--o{ NAMESPACE : contains
    NAMESPACE ||--o{ RECORD : contains
    RECORD {
        string id
        floats values
        json metadata
    }
```

*Every record lives in exactly one namespace, and every namespace lives in exactly one index — a query never crosses that boundary.*

### How the API enforces isolation

Every data-plane operation accepts a `namespace` parameter:

| Operation | What `namespace` controls |
|---|---|
| `upsert` | Which partition the vectors land in |
| `query` | Which partition is scanned for nearest neighbors |
| `fetch` | Which partition is searched for the given IDs |
| `delete` | Which partition's records are deleted |
| `list` (IDs) | Which partition's IDs are enumerated |

Critically, **a query only scans the namespace you specify**. The ANN index for namespace A and the ANN index for namespace B are separate structures. A query against namespace A never reads namespace B's data, not even to exclude it. This is different from metadata filtering, where the query still scans all vectors and then discards non-matching ones.

### Namespaces and the serverless model

Under Pinecone's serverless architecture, storage and compute are separated (more on this in L06). Namespaces align naturally with this model: each namespace's records are stored as a distinct segment. When a query arrives targeting namespace A, the compute layer fetches only the segments belonging to A. This means:

- **Query cost scales with namespace size, not index size.** If you have 100 tenants with 1 GB of vectors each (100 GB total in the index), a query against one tenant's namespace costs roughly as much as scanning 1 GB — not 100 GB. If you used a single namespace with a metadata filter instead, the query would still scan all 100 GB and discard 99%.
- **Write amplification is per-namespace.** Upserts only touch the segments of the target namespace.
- **Namespace count limits depend on your plan.** Plans differ; as of 2026 the Standard and Enterprise plans support very large numbers of namespaces (into the millions for specific architectures). If you anticipate more than 100,000 namespaces, Pinecone recommends contacting support. Check the current docs for exact limits on your plan before designing your architecture.

### Cross-namespace queries: what you cannot do

This is the sharpest edge on the namespace primitive. **You cannot query multiple namespaces in a single API call.** There is no `namespaces: ["tenant-a", "tenant-b"]` parameter. If you need to search across tenants — for example, an admin dashboard that finds the most relevant documents across all customers — you must either:

1. Issue N parallel queries, one per namespace, and merge the results in your application.
2. Maintain a separate "global" namespace that mirrors all records (with appropriate metadata so you can filter within it).
3. Redesign to use metadata filtering instead of namespaces, accepting the higher per-query scan cost in exchange for the ability to query across the full corpus.

This is not a bug or oversight — it is the intentional tradeoff that makes per-namespace cost scaling possible.

---

## The workflow (copy this)

The workflow below builds a working two-tenant demo that proves isolation, then documents the design decision.

### Step 0: Prerequisites

You need a Pinecone serverless index from L02. If you don't have one, create one:

```python
import os
from pinecone import Pinecone, ServerlessSpec

pc = Pinecone(api_key=os.environ["PINECONE_API_KEY"])

pc.create_index(
    name="multitenancy-demo",
    dimension=8,          # toy dimension for demo
    metric="cosine",
    spec=ServerlessSpec(cloud="aws", region="us-east-1")
)

index = pc.Index("multitenancy-demo")
```

### Step 1: Upsert records into tenant namespaces

Notice that the only difference between tenant A's upsert and tenant B's upsert is the `namespace` argument. The vectors themselves don't need to carry any tenant identifier — the namespace handles that.

```python
# Tenant A's documents
index.upsert(
    vectors=[
        {"id": "doc-a1", "values": [0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8],
         "metadata": {"title": "Contract Alpha", "lang": "en"}},
        {"id": "doc-a2", "values": [0.9, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7],
         "metadata": {"title": "Invoice Alpha", "lang": "en"}},
    ],
    namespace="tenant-acme"
)

# Tenant B's documents  
index.upsert(
    vectors=[
        {"id": "doc-b1", "values": [0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9],
         "metadata": {"title": "Contract Beta", "lang": "fr"}},
        {"id": "doc-b2", "values": [0.8, 0.9, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6],
         "metadata": {"title": "Invoice Beta", "lang": "fr"}},
    ],
    namespace="tenant-betacorp"
)

print("Upserted records into two namespaces.")
```

### Step 2: Query inside a namespace and verify isolation

Run a query against tenant A's namespace. The results must only contain doc-a1 or doc-a2 — never doc-b1 or doc-b2.

```python
import time
time.sleep(2)  # allow index to update (may vary)

query_vector = [0.15, 0.25, 0.35, 0.45, 0.55, 0.65, 0.75, 0.85]

result_a = index.query(
    vector=query_vector,
    top_k=10,               # ask for more than exist in the namespace
    namespace="tenant-acme",
    include_metadata=True
)

print("=== Results from tenant-acme namespace ===")
for match in result_a["matches"]:
    print(f"  id={match['id']}  score={match['score']:.4f}  "
          f"title={match['metadata']['title']}")

# Assertion: no tenant-b IDs should appear
tenant_b_ids = {"doc-b1", "doc-b2"}
returned_ids = {m["id"] for m in result_a["matches"]}
assert returned_ids.isdisjoint(tenant_b_ids), (
    f"ISOLATION FAILURE: tenant B records appeared in tenant A query: "
    f"{returned_ids & tenant_b_ids}"
)
print("Isolation check PASSED — no tenant B records in tenant A results.")
```

Run the same query against tenant B's namespace:

```python
result_b = index.query(
    vector=query_vector,
    top_k=10,
    namespace="tenant-betacorp",
    include_metadata=True
)

print("\n=== Results from tenant-betacorp namespace ===")
for match in result_b["matches"]:
    print(f"  id={match['id']}  score={match['score']:.4f}  "
          f"title={match['metadata']['title']}")

tenant_a_ids = {"doc-a1", "doc-a2"}
returned_ids = {m["id"] for m in result_b["matches"]}
assert returned_ids.isdisjoint(tenant_a_ids), (
    f"ISOLATION FAILURE: tenant A records appeared in tenant B query: "
    f"{returned_ids & tenant_a_ids}"
)
print("Isolation check PASSED — no tenant A records in tenant B results.")
```

### Step 3: List your namespaces

```python
# list_namespaces() returns an iterator; convert to list for display
namespaces = list(index.list_namespaces())
print("Namespaces in this index:", namespaces)
# Expected: ['tenant-acme', 'tenant-betacorp'] (order may vary)
```

For large indexes with many namespaces, use `list_namespaces_paginated()` to page through results with a `limit` and `pagination_token`.

### Step 4: Fetch and delete within a namespace

Fetch is also namespace-scoped:

```python
fetched = index.fetch(ids=["doc-a1"], namespace="tenant-acme")
print("Fetched from tenant-acme:", fetched["vectors"].keys())

# This returns nothing — doc-a1 doesn't exist in tenant-betacorp's namespace
fetched_wrong_ns = index.fetch(ids=["doc-a1"], namespace="tenant-betacorp")
print("Fetched from tenant-betacorp:", fetched_wrong_ns["vectors"].keys())
# Expected: dict_keys([])
```

Delete all records in a namespace (e.g., tenant offboarding):

```python
# Option 1: delete_all wipes the entire namespace
index.delete(delete_all=True, namespace="tenant-betacorp")

# Verify the namespace is gone (or empty)
namespaces_after = list(index.list_namespaces())
print("Namespaces after deletion:", namespaces_after)
# Expected: ['tenant-acme'] only
```

For large namespaces, prefer deleting IDs in batches rather than `delete_all=True` in one shot — see Pitfalls below.

---

## Produce the artifact

After running the workflow, produce two artifacts:

### Artifact 1: The isolation proof

A short printout (or notebook cell output) showing:

```
=== Results from tenant-acme namespace ===
  id=doc-a1  score=0.9987  title=Contract Alpha
  id=doc-a2  score=0.9743  title=Invoice Alpha
Isolation check PASSED — no tenant B records in tenant A results.

=== Results from tenant-betacorp namespace ===
  id=doc-b1  score=0.9991  title=Contract Beta
  id=doc-b2  score=0.9812  title=Invoice Beta
Isolation check PASSED — no tenant A records in tenant B results.
```

### Artifact 2: The design decision note

Fill in this template honestly based on your application's actual access patterns. This is the document you bring to a design review.

```markdown
## Namespace vs Metadata Filtering — Decision Note

**Application:** [describe your system]
**Date:** [today]

### Access patterns
- [ ] Queries are always scoped to a single tenant
- [ ] Queries sometimes span multiple tenants (admin, analytics, cross-tenant search)
- [ ] Expected number of tenants: ___
- [ ] Estimated records per tenant: ___
- [ ] Estimated total index size: ___

### Decision: [NAMESPACES / METADATA FILTERING / HYBRID]

**Chosen because:**
- [Reason 1]
- [Reason 2]

**Accepted tradeoffs:**
- [What you're giving up]

### Namespace naming convention
`[environment]-[tenant-id]`
Example: `prod-tenant-acme`, `staging-tenant-acme`

### Offboarding procedure
1. Retrieve all record IDs via `index.list(namespace=...)`
2. Delete in batches of ~200 records
3. Confirm namespace no longer appears in `list_namespaces()`
4. Remove tenant entry from your tenant registry
```

---

## Pitfalls

### Pitfall 1: Using the wrong (or no) namespace in production

**Mistake:** Your application omits `namespace` on a query, accidentally searching the default namespace, which is empty — or worse, contains records from initial testing that were upserted without a namespace.

**Fix:** Make the namespace parameter mandatory in your wrapper layer. A simple guard:

```python
def query_for_tenant(index, tenant_id: str, vector, top_k=10):
    if not tenant_id:
        raise ValueError("tenant_id must not be empty — namespace would be wrong")
    return index.query(
        vector=vector,
        top_k=top_k,
        namespace=f"tenant-{tenant_id}",
        include_metadata=True
    )
```

Never let `namespace` default to `""` or `None` in production code paths.

### Pitfall 2: Choosing namespaces when you need cross-tenant queries later

**Mistake:** You pick namespaces for isolation (good), then six months later product wants an admin search that spans all tenants. Now you're issuing 500 parallel queries and merging results in your application — slow, expensive, and hard to paginate correctly.

**Fix:** If there's any chance you'll need cross-tenant search, use metadata filtering from the start. Add a `tenant_id` field to every record's metadata, and always pass `filter={"tenant_id": {"$eq": tenant_id}}` in tenant-scoped queries. You give up the cost-per-query savings of namespaces, but you gain the ability to search across the full corpus when you need it.

If you're unsure, default to metadata filtering. You can always add namespaces later for a specific high-volume tenant; you can't retroactively collapse namespaces into metadata without re-upsetting all records.

### Pitfall 3: Treating `delete_all=True` as instantaneous on large namespaces

**Mistake:** A tenant cancels, you call `index.delete(delete_all=True, namespace="tenant-bigcorp")` on a namespace with 2 million vectors, and then assume it's done. Subsequent queries against that namespace still return results for a short window.

**Fix:** For large namespaces, delete in ID batches (enumerate via `index.list(namespace=...)`, delete in chunks of ~100–200 IDs at a time, with a small pause between batches). Only then verify the namespace is gone via `list_namespaces()`. Pinecone's own documentation recommends this batched approach for large deletes.

### Pitfall 4: Namespace naming collisions across environments

**Mistake:** Your dev and prod indexes share namespace names like `tenant-acme`. A bug in a migration script accidentally upserts dev data into production.

**Fix:** Prefix namespace names with environment: `prod-acme`, `staging-acme`, `dev-acme`. Better yet, use entirely separate indexes for production and non-production environments (the index is the billing and quota boundary anyway).

### Pitfall 5: Forgetting that `fetch` is also namespace-scoped

**Mistake:** You store a record in `namespace="tenant-acme"` but later call `index.fetch(ids=["doc-a1"])` without a namespace argument, get an empty result, and conclude the upsert failed.

**Fix:** Always pass the same namespace to `fetch` that you used for `upsert`. The ID `doc-a1` in namespace `tenant-acme` is a different record (doesn't exist at all) from `doc-a1` in the default namespace.

### Pitfall 6: Assuming high namespace counts are free on any plan

**Mistake:** You design a system with one namespace per end-user (not just per company-level tenant), leading to millions of small namespaces, without verifying plan limits.

**Fix:** Check current Pinecone plan limits before committing to this design. As of mid-2026, very high namespace counts are supported on Standard and Enterprise plans, but Pinecone recommends contacting support if you expect to exceed 100,000 namespaces. For ultra-fine-grained isolation (user-level, not tenant-level), metadata filtering combined with coarser namespaces is often the better design.

---

## Terms used

**Namespace**
A named logical partition inside a single Pinecone index. Every upsert, query, fetch, and delete targets exactly one namespace. Records in different namespaces are fully isolated from one another at the API level.

**Default namespace**
The unnamed partition that Pinecone routes operations to when no `namespace` parameter is supplied. Identified by the empty string `""`. In multitenant systems, it should generally go unused — always pass an explicit namespace.

**Multitenancy**
An architecture where a single deployed system (here, a single Pinecone index) serves multiple independent customers (tenants) whose data must be isolated from each other.

**Namespace-per-tenant**
The multitenancy pattern where each customer gets their own namespace. Provides hard query isolation and cost-efficient scoped queries, but prevents cross-namespace queries.

**Metadata-tag-per-tenant**
The alternative multitenancy pattern where all tenants share a single namespace and a metadata field (e.g., `{"tenant_id": "acme"}`) is used to filter queries. Allows cross-tenant search but scans the full namespace on every query regardless of filter.

**Cross-namespace query**
A query that searches multiple namespaces simultaneously. Pinecone does not support this natively in a single API call. You must issue separate queries per namespace and merge results in your application.

**`delete_all=True`**
The parameter that wipes all records in a namespace in one operation. Use with caution on large namespaces; prefer batched ID deletes for production offboarding.

**`list_namespaces()`**
Python SDK method that returns an iterator over all namespace names in an index. Use `list_namespaces_paginated()` for manual pagination on indexes with very many namespaces.

**Tenant offboarding**
The process of removing all of a departing tenant's data. With namespaces, this is a clean operation: delete all records in their namespace (batched), verify the namespace is gone from `list_namespaces()`.

**Segment**
The internal storage unit in Pinecone's serverless architecture that maps roughly to a namespace's data. A query scans only the segments belonging to the target namespace, which is why namespace-scoped queries cost proportionally to namespace size rather than total index size.

---

## Going deeper

### The cost arithmetic (work it out for your numbers)

The key cost insight is worth making concrete. Suppose you have T tenants, each with N vectors, for a total of T×N vectors in your index.

- **With namespaces:** each tenant query scans N vectors → cost ∝ N
- **With metadata filtering (one namespace):** each tenant query scans T×N vectors, then discards (T-1)×N → cost ∝ T×N

At 10 tenants this is a 10× cost difference per query. At 1,000 tenants it's 1,000×. The savings compound enormously at scale — which is exactly why namespace-per-tenant is the recommended pattern for most multitenant SaaS products. But only if you never need to search across tenants.

### When a hybrid approach makes sense

Some systems genuinely need both: isolated tenant search (namespaces) AND occasional cross-tenant analytics (one global namespace). A viable pattern:

- Upsert every record into **two** places: the tenant's namespace and a shared global namespace with a `tenant_id` metadata field.
- Tenant-scoped queries hit the namespace; admin queries hit the global namespace with a metadata filter or no filter at all.
- You pay double the storage cost. Acceptable if cross-tenant queries are rare; unsustainable if they're frequent.

Document this decision explicitly in your architecture notes — it surprises engineers who join later.

### What to study next

**Rung 6 — The Serverless Model: Storage/Compute Separation and Where Latency Comes From** builds directly on namespaces. Now that you know namespaces map to distinct storage segments, the next rung explains how those segments are fetched and scored by the compute layer, why "cold" namespaces (rarely queried) have higher first-query latency, and how to reason about write amplification and the economics of pay-per-use vs pre-provisioned capacity. Everything in L06 will make more sense because you now understand that a namespace is not just a label — it is a physical boundary in the storage tier.
