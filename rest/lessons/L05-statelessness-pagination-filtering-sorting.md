# Statelessness, Pagination, Filtering, and Sorting
> **The scalable query contract**: Statelessness lets your API scale horizontally; pagination, filtering, and sorting give clients the precise slice of a collection they actually need.

**Tier:** Intermediate  ·  **Lesson handle:** Design the collection-query contract for one large list endpoint: choose offset vs cursor pagination with a written rationale, define the filter/sort/field parameters, and show an example request plus the paginated response shape (including how the client gets the next page).

---

## Intuition

Imagine you walk into a public library. The librarian does not remember you. Every time you approach the desk, you must tell them who you are, what you are looking for, and what kind of help you need — because there is no "your tab" kept behind the counter. This is frustrating for a person, but it is a feature for a library with a thousand simultaneous visitors: any librarian at any desk can serve any patron, because the patron carries all the context.

That is statelessness. The server has no per-client session. Every HTTP request is self-contained. The consequence for scaling is profound: you can run a hundred copies of your server behind a load balancer and route any request to any instance. No sticky sessions, no session replication, no shared in-memory state that breaks when a node restarts. The horizontal scaling story for REST APIs is entirely predicated on this property.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Load Balancer
    participant S1 as Server Instance 1
    participant S2 as Server Instance 2
    C->>LB: Request 1, carries Authorization header
    LB->>S1: Route to instance 1
    S1-->>C: Response, then instance forgets everything
    C->>LB: Request 2, carries Authorization header
    LB->>S2: Route to instance 2, no session to find
    S2-->>C: Response, identity proved again from the token
```

*Any instance can serve any request because the client, not the server, carries the context.*

Now extend the analogy. That same library has two million books. You do not want all of them. You want a curated slice: mystery novels, published after 2010, sorted by average rating, twenty at a time. The library's catalog system has to give you a way to express those constraints without becoming a full query language — and it has to tell you how to get the next twenty when you are ready.

That is the collection-query contract. Statelessness sets the architectural foundation; pagination, filtering, sorting, and field selection are the practical tools that make large collections usable. This lesson delivers both.

---

## What's actually happening

### Statelessness: the architectural constraint

"Stateless" in REST means that the server holds no conversational state between requests. There is no concept of "the current user" living in server memory keyed by a session cookie. If a piece of information is required to process a request, it must be present in that request — in a header, in the path, in a query parameter, or in the body.

The practical implication is that **authentication context travels on every request**, typically as a bearer token in the `Authorization` header. The server validates the token, extracts the identity and permissions encoded in it, and uses that to process the request — then forgets it. The next request from the same client arrives fresh and proves its identity again.

This is why JWTs (JSON Web Tokens) fit naturally with REST: they are self-contained, cryptographically signed blobs that carry claims without requiring a database lookup to validate. A stateless server can verify a JWT with a secret key alone. Contrast this with a session-based approach where the server must hit a session store to look up a session ID — that store becomes a shared dependency that all instances must reach, which is exactly the kind of coupling statelessness is designed to avoid.

Statelessness has costs too. Tokens are larger than session IDs. You cannot invalidate a JWT before it expires without adding back a lookup (a blocklist), which re-introduces server state. These are genuine tradeoffs; the point is to understand that statelessness is an architectural choice with clear scaling benefits and real operational costs.

### The anatomy of a collection endpoint

A well-designed list endpoint — say `GET /orders` — needs to answer four questions from the client:

1. **Which page am I on?** (Pagination)
2. **Which subset of records do I want?** (Filtering)
3. **In what order?** (Sorting)
4. **Which fields from each record?** (Sparse fieldsets)

Each of these is expressed as a query parameter. The skill is designing a parameter set that is composable (all four can be combined independently), consistent (the same pattern works across all list endpoints), and bounded (it does not silently become a full SQL query language that leaks your schema).

### Pagination: offset/limit vs cursor/keyset

This is the central decision of collection design, and it has correctness and performance consequences at scale.

**Offset/limit** is the intuitive approach. You specify how many records to skip (`offset`) and how many to return (`limit`). Page 1 is `offset=0&limit=20`, page 2 is `offset=20&limit=20`, and so on.

```
GET /orders?offset=0&limit=20
GET /orders?offset=20&limit=20
GET /orders?offset=40&limit=20
```

The appeal is obvious: you can jump to any page directly, and the math is simple. The problems are equally clear at scale:

- **The database must count or skip N rows** before returning your page. At `offset=10000`, the database walks past ten thousand rows it will never return. This gets progressively slower as you page deeper.
- **Records shift under your feet.** If someone inserts a new order between your page 1 and page 2 fetch, the item at position 20 in the database is now the item that was at position 19 — you will either skip a record or see a duplicate, depending on the insert timing.
- **Total counts are expensive.** Computing `SELECT COUNT(*)` on a large table to tell the client "you are on page 3 of 847" often requires a full table scan.

**Cursor/keyset pagination** solves these problems by replacing the skip count with a stable pointer. Instead of "skip 20 rows," you say "give me the 20 rows whose `id` comes after `id=10042`" (or after a composite key like `(created_at, id)` if sorting by time).

```
GET /orders?limit=20
→ returns rows with ids 10001–10020, plus cursor "eyJpZCI6MTAwMjB9"

GET /orders?after=eyJpZCI6MTAwMjB9&limit=20
→ returns rows with ids 10021–10040
```

The cursor is typically an opaque base64-encoded blob containing the stable sort key values of the last record seen. Opaque means the client treats it as a black box — it does not parse it, it just passes it back. This gives you the freedom to change what the cursor encodes without breaking clients.

Keyset pagination advantages:
- **Consistent performance at any depth.** The database uses an index seek, not a skip. `WHERE id > 10020 ORDER BY id LIMIT 20` is O(1) regardless of how many records precede it.
- **Stable results.** Inserts and deletes before the cursor position do not affect what you see next.
- **No lost or duplicated records** in the face of concurrent writes.

Keyset pagination limitations:
- **No random access to arbitrary pages.** You cannot jump to page 50 directly; you must walk from the beginning.
- **Sorting must include a unique tiebreaker.** If you sort by `created_at` alone and two records share the same timestamp, the cursor is ambiguous. The fix is always to append `id` (or another unique column) to the sort key.
- **Changing sort order mid-session is awkward.** A cursor is tied to a specific sort column set; switching sort order invalidates the cursor.

**The decision rule:**

| Use offset/limit when... | Use cursor/keyset when... |
|---|---|
| The dataset is small (thousands, not millions) | The dataset is large or unbounded |
| Users need to jump to arbitrary pages | Users page forward sequentially |
| Total count is needed and affordable | Precise total counts are not required |
| Simplicity is the priority | Correctness under concurrent writes matters |
| UI has page number controls | UI has "load more" or infinite scroll |

For most production APIs serving large data, cursor pagination is the right default. Offset pagination is fine for admin dashboards with bounded datasets and a genuine page-number UI.

```mermaid
flowchart TD
    A["Designing pagination for a list endpoint"] --> B{"Dataset size?"}
    B -->|"Thousands, bounded"| C{"Need to jump to<br/>arbitrary page numbers?"}
    B -->|"Large or unbounded"| D["Use cursor/keyset pagination"]
    C -->|"Yes, page-number UI"| E["Use offset/limit pagination"]
    C -->|"No, sequential paging<br/>or infinite scroll"| D
```

*The decision hinges on dataset size first, then on whether the UI needs random access to a page.*

### Filtering

Filtering narrows the result set. The design question is how expressive to make the filter syntax before it becomes a query language.

The simplest pattern is **exact-match query parameters**:

```
GET /orders?status=shipped&customer_id=cust_42
```

Each parameter is a field name; the value is the exact match. Simple, readable, easy to document. Works for the common cases.

For range queries, you need a convention. The two most common are:

- **Suffix convention:** `created_at_gte=2024-01-01&created_at_lte=2024-12-31`
- **Bracket convention:** `created_at[gte]=2024-01-01&created_at[lte]=2024-12-31`

Suffix convention survives URL encoding without ambiguity. Bracket convention is more visually explicit but requires careful URL encoding in some clients. Pick one and apply it uniformly.

For multi-value filters (in a set):

```
GET /orders?status=shipped&status=delivered
```

or

```
GET /orders?status[]=shipped&status[]=delivered
```

Avoid building a mini SQL language. If clients need arbitrary boolean logic across many fields, that is a signal the resource might benefit from a search endpoint (`POST /orders/search` with a JSON body) or a dedicated query API like GraphQL. The REST list endpoint should cover the 80% use case; edge-case queries deserve a different interface.

### Sorting

Sorting is expressed as a parameter that names the field and direction. The most common conventions:

```
GET /orders?sort=created_at&order=desc
GET /orders?sort=-created_at          (minus prefix = descending)
GET /orders?sort_by=created_at&direction=desc
```

The minus-prefix convention (`-created_at`) is concise and composable with multi-column sorts:

```
GET /orders?sort=-created_at,id
```

This reads as: sort by `created_at` descending, then by `id` ascending as the tiebreaker. Multi-column sort is especially important when using cursor pagination, where the tiebreaker must be part of the sort key.

Document which fields are sortable. Not every field is indexed; allowing arbitrary sort fields can trigger full-table scans. Return a `400 Bad Request` with a clear error body when a client requests a sort on an unsupported field.

### Sparse fieldsets (field selection)

Sometimes clients need only a few fields from a large resource. Returning the entire object wastes bandwidth and forces clients to parse data they discard.

```
GET /orders?fields=id,status,total
```

The response objects then contain only `id`, `status`, and `total`. This is sometimes called "sparse fieldsets" — the term comes from JSON:API but the pattern is widely applicable.

Field selection is optional complexity. Implement it when you have evidence that response size is a real problem for specific clients (mobile apps on metered connections, high-throughput webhooks). Do not build it speculatively.

### The response envelope

The paginated response needs to return:
1. The array of resource objects for this page.
2. Enough information for the client to get the next page.
3. Optionally: total count, page metadata.

There are two main patterns:

**Envelope object** — all metadata lives in a wrapper:

```json
{
  "data": [ ... ],
  "pagination": {
    "limit": 20,
    "next_cursor": "eyJpZCI6MTAwMjB9",
    "has_more": true
  }
}
```

**Link headers** — metadata travels in HTTP headers, body is the raw array:

```
Link: <https://api.example.com/orders?after=eyJpZCI6MTAwMjB9&limit=20>; rel="next"
```

The envelope object is more common in practice because it is self-contained and survives API gateways and logging pipelines that strip headers. Link headers are semantically correct HTTP (RFC 5988) and used by GitHub's API, but require clients to parse header values, which is slightly less ergonomic.

A pragmatic choice: use the envelope object, include a `next` URL as a convenience, and omit total count unless you can compute it cheaply.

---

## The workflow (copy this)

Use this procedure when designing a new list endpoint.

**1. Name the resource and write the base URL.**
`GET /orders`

**2. Decide on pagination strategy.**
Answer these questions:
- Will this collection exceed tens of thousands of records in production?
- Do users need to jump to arbitrary page numbers?
- Does the UI have "load more" / infinite scroll or numbered pages?

Write down your choice and one-sentence rationale. If cursor, identify the stable sort key (usually `id` or `(created_at, id)`).

**3. Define filter parameters.**
List every field clients will realistically filter on. For each:
- Is exact match sufficient, or are range queries needed?
- Can the value be a list (multi-value)?
- Is the field indexed in the database?

Document them in a table: `parameter | type | operators | example`.

**4. Define sort parameters.**
List sortable fields (indexed only). Decide on the sort syntax (minus-prefix is recommended). Identify the mandatory tiebreaker for cursor pagination.

**5. Decide on field selection.**
Is there evidence response size is a problem? If yes, add a `fields` parameter. If no, skip it and revisit later.

**6. Design the response envelope.**
Sketch the JSON response shape:
- `data` array
- Pagination metadata (cursor or offset info, `has_more`, optional `total`)
- Optional `links.next` URL

**7. Write one complete example.**
A real request URL and a real response body, with plausible fake data. This becomes the first thing you put in your API docs.

**8. Define error cases.**
- Invalid filter value → `400` with descriptive error
- Unsupported sort field → `400` with list of valid sort fields
- `limit` above maximum → `400` or silently cap (document which)
- Invalid cursor → `400` with "cursor is invalid or expired"

**9. Validate statelessness.**
Review the request. Can it be processed without any server-side session? Does the `Authorization` header carry the identity? Does the cursor embed the sort position without requiring server-side storage?

---

## Produce the artifact

Design the query contract for `GET /orders`. Fill in every section.

```
## Collection query contract: GET /orders

### Pagination strategy
Choice: [offset/limit | cursor/keyset]
Rationale: [one or two sentences]
Parameters:
  - limit    integer  Max records per page. Default: 20. Maximum: 100.
  - [offset: integer | after: opaque string]

### Filter parameters
| Parameter        | Type          | Operators      | Example                        |
|------------------|---------------|----------------|--------------------------------|
| status           | string        | exact, multi   | ?status=shipped                |
| customer_id      | string        | exact          | ?customer_id=cust_42           |
| created_at       | ISO 8601 date | gte, lte       | ?created_at_gte=2024-01-01     |
| total            | decimal       | gte, lte       | ?total_gte=100.00              |

### Sort parameters
Syntax: ?sort=-created_at,id
Sortable fields: created_at (desc default), total, status
Tiebreaker: id (always appended implicitly when using cursor pagination)

### Sparse fieldsets
Not implemented in v1. Revisit if mobile latency becomes a concern.

### Example request
GET /orders?status=shipped&created_at_gte=2024-01-01&sort=-created_at,id&limit=20
Authorization: Bearer eyJhbGci...

### Example response (cursor pagination)
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": "ord_9981",
      "status": "shipped",
      "customer_id": "cust_42",
      "total": "149.99",
      "created_at": "2024-03-15T10:22:00Z"
    },
    {
      "id": "ord_9944",
      "status": "shipped",
      "customer_id": "cust_17",
      "total": "89.50",
      "created_at": "2024-03-14T08:05:00Z"
    }
    // ... 18 more
  ],
  "pagination": {
    "limit": 20,
    "next_cursor": "eyJjcmVhdGVkX2F0IjoiMjAyNC0wMy0xNFQwODowNTowMFoiLCJpZCI6Im9yZF85OTQ0In0=",
    "has_more": true
  },
  "links": {
    "next": "https://api.example.com/orders?status=shipped&created_at_gte=2024-01-01&sort=-created_at,id&limit=20&after=eyJjcmVhdGVkX2F0IjoiMjAyNC0wMy0xNFQwODowNTowMFoiLCJpZCI6Im9yZF85OTQ0In0="
  }
}

### Error cases
400 Invalid filter value:
{
  "type": "https://api.example.com/errors/invalid-parameter",
  "title": "Invalid filter value",
  "detail": "'status' must be one of: pending, shipped, delivered, cancelled",
  "parameter": "status"
}

400 Unsupported sort field:
{
  "type": "https://api.example.com/errors/invalid-parameter",
  "title": "Unsupported sort field",
  "detail": "Sortable fields are: created_at, total, status",
  "parameter": "sort"
}

400 Invalid cursor:
{
  "type": "https://api.example.com/errors/invalid-cursor",
  "title": "Invalid or expired cursor",
  "detail": "The 'after' cursor is malformed or no longer valid. Start from the beginning."
}
```

---

## Pitfalls

### Pitfall 1: Using offset pagination on large tables

**The mistake:** Defaulting to `?page=3&per_page=20` (which translates to `OFFSET 40`) because it is familiar, then wondering why the orders list page becomes slow as the table grows.

**The fix:** Use cursor/keyset pagination for any collection that will realistically grow beyond a few thousand rows. If you already shipped offset pagination and need to migrate, you can support both: if `after` is present, use cursor logic; if `offset` is present, use offset logic with a deprecation warning header.

---

### Pitfall 2: Cursor tied to a non-unique sort key

**The mistake:** Sorting by `created_at` and encoding only `created_at` in the cursor. Two orders created in the same second produce an ambiguous cursor, and records are silently skipped or duplicated.

**The fix:** Always include a unique field (typically `id`) as the tiebreaker in the sort, and encode both values in the cursor: `{"created_at": "2024-03-14T08:05:00Z", "id": "ord_9944"}`. The database query becomes `WHERE (created_at, id) < ('2024-03-14T08:05:00Z', 'ord_9944')`.

---

### Pitfall 3: Stateful pagination — storing cursor server-side

**The mistake:** Generating a short cursor token (like a UUID), storing the actual sort position in a server-side cache keyed by that UUID, and returning the UUID to the client. This feels clean but violates statelessness and introduces a new dependency: the cache must be shared across all server instances, it can expire, and it grows without bound.

**The fix:** Encode the sort position directly in the cursor value (base64 is fine). The cursor is self-contained. No server-side storage required. The client owns the cursor; the server only validates and decodes it.

```mermaid
flowchart LR
    subgraph Mistake["Stateful cursor, anti-pattern"]
        A1["Client requests page"] --> A2["Server generates a UUID token"]
        A2 --> A3["Server stores sort position<br/>in a shared cache"]
        A3 --> A4["Server returns the UUID to client"]
    end
    subgraph Fix["Stateless cursor, correct"]
        B1["Client requests page"] --> B2["Server encodes sort position<br/>directly in a base64 cursor"]
        B2 --> B3["Server returns the cursor to client"]
    end
```

*The anti-pattern reintroduces a shared dependency; the fix keeps the sort position traveling with the client.*

---

### Pitfall 4: Returning total count always

**The mistake:** Every list response includes `"total": 4829341`, computed via `SELECT COUNT(*)`. At the beginning this is free. As the table grows and the filter gets complex, the count query takes seconds and your list endpoint becomes slow.

**The fix:** Separate total count from pagination. Do not return it unless the client explicitly requests it (`?include_total=true`). When you do return it, consider returning an estimated count (available cheaply in PostgreSQL via `pg_class.reltuples`) for informational display, and a precise count only for export/reporting flows where accuracy matters. Document the distinction.

---

### Pitfall 5: Leaking schema through filter parameter names

**The mistake:** Filter parameters are exact database column names: `created_at`, `customer_id`, `line_item_quantity`. When you rename a column or move to a different data store, you must version the API.

**The fix:** Treat filter parameter names as part of your public API contract, not your database schema. They may coincidentally match column names, but they are chosen for the domain, not the implementation. When the internal column changes, keep the external parameter name stable via a mapping layer.

---

### Pitfall 6: Not validating and bounding `limit`

**The mistake:** Accepting `?limit=100000` and faithfully executing `SELECT ... LIMIT 100000`, returning a 50 MB response and hammering the database.

**The fix:** Enforce a maximum limit server-side. Return a `400` if the client asks for more than the maximum, or silently cap it (both are defensible; pick one and document it). A common pattern is to cap silently and include the effective limit in the response:

```json
"pagination": {
  "limit": 100,
  "requested_limit": 5000,
  "next_cursor": "..."
}
```

---

### Pitfall 7: Forgetting that filters must also apply to the cursor query

**The mistake:** Page 1: `GET /orders?status=shipped&limit=20` works correctly. Page 2: the client sends the cursor but forgets to include `status=shipped`, or the server forgets to apply the filter to the cursor query. The client gets unfiltered results from position N.

**The fix:** Filters are not encoded in the cursor — they are passed alongside it on every request. The server must apply both the filter and the cursor position to every query. Document clearly that clients must repeat all filter and sort parameters on every page request. Alternatively, encode the entire query context in the cursor, but this trades simplicity for coupling.

---

### Pitfall 8: Designing an unbounded filter language

**The mistake:** Adding nested filter expressions: `?filter[and][0][status]=shipped&filter[and][1][or][0][total_gte]=100&filter[and][1][or][1][customer_id]=cust_42`. Now you have a query language in your URL parameters. Clients struggle to construct it; your server struggles to validate it; documentation becomes a nightmare.

**The fix:** Serve the 80% use case with simple flat parameters. When clients need complex boolean queries, provide a dedicated search endpoint that accepts a JSON body:

```
POST /orders/search
Content-Type: application/json

{
  "filter": {
    "and": [
      { "status": "shipped" },
      { "or": [
          { "total": { "gte": 100 } },
          { "customer_id": "cust_42" }
      ]}
    ]
  }
}
```

A structured body is the right tool for structured queries. Query parameters are the right tool for simple, flat filters.

---

## Terms used

**Statelessness**
The REST constraint that each request must contain all information necessary for the server to process it. No server-side session is maintained between requests. Enables horizontal scaling because any server instance can handle any request.

**Bearer token**
An opaque or self-contained credential carried in the `Authorization: Bearer <token>` header on every request. The server validates it without consulting per-client session storage.

**JWT (JSON Web Token)**
A compact, self-contained token format. A JWT encodes claims (identity, permissions, expiration) in a signed JSON blob. The server validates the signature without a database lookup, making it naturally suited to stateless architectures. Claims and exact supported algorithms vary by provider; verify current docs.

**Offset pagination**
Pagination strategy where clients specify how many records to skip (`offset`) before the records they want. Simple but degrades in performance and correctness at large offsets.

**Cursor pagination (keyset pagination)**
Pagination strategy where clients specify a stable pointer (cursor) derived from the sort key values of the last record seen. The server translates this to an indexed range query. Consistent performance at any depth; stable under concurrent writes.

**Opaque cursor**
A cursor value whose internal encoding is not part of the API contract. Clients treat it as a black box and pass it back unchanged. Allows the server to change what the cursor encodes without a breaking change.

**Sparse fieldsets**
A convention where the client specifies which fields to include in the response (e.g., `?fields=id,status,total`), reducing payload size. Sometimes called field selection or field projections.

**Tiebreaker**
A secondary sort key, typically a unique column like `id`, appended to any non-unique sort field to ensure a deterministic, unambiguous ordering. Required for correct cursor pagination.

**Envelope object**
A JSON wrapper that contains both the resource data (`data` array) and metadata (pagination info, links). Makes responses self-describing at the cost of one extra nesting level.

**Keyset query**
The SQL pattern underlying cursor pagination: `WHERE (sort_col, id) > (last_sort_val, last_id) ORDER BY sort_col, id LIMIT N`. Uses an index and avoids row skipping.

**Link header**
An HTTP response header (`Link: <url>; rel="next"`) used to express relationships between resources, including pagination navigation, as defined in RFC 5988. An alternative to embedding pagination links in the response body.

**Range filter**
A filter that selects records where a field value falls within a range. Typically expressed via suffix operators (`_gte`, `_lte`) or bracket notation (`[gte]`, `[lte]`).

---

## Going deeper

**Conditional requests and ETags (rung 6):** Now that you have a well-designed collection endpoint, the next layer is caching and concurrency. Rung 6 covers `Cache-Control`, `ETag`, `If-None-Match`, and `If-Match` — the machinery that lets clients avoid redundant fetches and lets servers prevent lost updates when multiple clients write to the same resource. The same stateless-request model you internalized here is what makes conditional requests compose cleanly: the validator travels in a header on each request, not in a server-side session.

**Further reading:**
- RFC 5988 (Web Linking) — the standard behind `Link: rel="next"` pagination headers.
- PostgreSQL documentation on index scans vs sequential scans — helps build intuition for why `OFFSET` degrades and keyset pagination does not.
- JSON:API specification (`jsonapi.org`) — a fully specified standard for JSON envelopes, sparse fieldsets, sorting, and filtering that you can adopt wholesale or mine for conventions.
- Stripe API docs — a real-world example of opaque cursor pagination done well, with `has_more` and `starting_after`/`ending_before` parameters.
- GitHub REST API docs — examples of offset pagination with `Link` headers and `X-Total-Count`.
