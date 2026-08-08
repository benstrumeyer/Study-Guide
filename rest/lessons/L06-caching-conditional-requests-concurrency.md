# Caching, Conditional Requests, and Optimistic Concurrency

> **HTTP is not a dumb pipe**: its built-in caching and concurrency model saves bandwidth, reduces server load, and prevents lost updates — if you actually use it.

**Tier:** Intermediate  ·  **Lesson handle:** Add HTTP caching to one read endpoint (set Cache-Control + emit an ETag, then demonstrate a 304 on a conditional re-request) and add optimistic concurrency to its update endpoint (require If-Match, return 412 on a stale write). Document the full request/response for each.

---

## Intuition

Picture a reference book at a library. When you visit, the librarian checks your card and says: "You have the March edition. We got an April update — here it is." If the April edition hasn't arrived yet, she says: "Nothing new, you still have the latest." You walked in, asked a question, and left without carrying a new book. That's a 304 Not Modified.

Now picture two people who both checked out the same manuscript to make edits. Person A submits her changes. Person B submits his changes an hour later — but Person B was working from the original, so his version doesn't include Person A's edits. When Person B submits, he has silently overwritten Person A's work. That's a **lost update**, and it's one of the most insidious bugs in distributed systems because it leaves no error trace — the data just quietly changes to something wrong.

HTTP gives you the machinery to solve both problems using the same concept: a **validator**. A validator is a fingerprint (or timestamp) that names a specific version of a resource. Send the fingerprint on a GET and the server skips the body if nothing changed. Send it on a PUT and the server refuses to apply your write if someone else got there first.

The key insight is that **ETags are version tokens, not just cache optimizers**. Everything you learn about caching in this rung transfers directly to concurrency control — same headers, same mental model, two different use cases.

---

## What's actually happening

### The caching layer stack

Before diving into headers, you need to know *where* caching happens. There are three places:

1. **Client cache** — the browser (or HTTP client library) stores responses and reuses them for repeat requests to the same URL without hitting the network at all.
2. **Shared/CDN cache** — a reverse proxy like Nginx, Varnish, Cloudflare, or AWS CloudFront sits between your clients and origin server. One client's response can be reused to serve thousands of other clients. This is the big win for public data.
3. **Reverse proxy at the origin** — an internal proxy like Nginx in front of your app servers that absorbs traffic before it hits your application code.

The `Cache-Control` header governs all three. Whether a response is eligible for each layer depends on the directives you set.

### Cache-Control directives

`Cache-Control` is a response header (it can also appear on requests, but you're designing the server side here). The directives that matter most:

| Directive | Meaning |
|---|---|
| `max-age=N` | Cache the response for N seconds. After that, the cached copy is stale. |
| `no-store` | Do not cache at all, anywhere. For sensitive data. |
| `no-cache` | May store the response, but must revalidate with the origin before using it. Sounds like "don't cache" but actually means "cache, then always check." |
| `private` | Only the end client (browser) may cache. Shared CDN caches must not store this. Use for user-specific responses. |
| `public` | Any cache, including CDNs, may store this. |
| `must-revalidate` | Once stale, the cache must revalidate before serving. No serving stale under any circumstance. |
| `s-maxage=N` | Like `max-age`, but applies only to shared caches (CDNs). Overrides `max-age` for shared caches. |
| `immutable` | The response will never change for its lifetime. The browser won't even try to revalidate. Best for versioned assets with content-hash filenames. |

Common combinations:

```
# Public data, cache for 60 seconds at CDN and client
Cache-Control: public, max-age=60

# User-specific response, 5 minutes client-only
Cache-Control: private, max-age=300

# Never cache — auth tokens, financial transactions
Cache-Control: no-store

# Cache but always revalidate (conditional request every time)
Cache-Control: no-cache
```

### ETags: the validator

An **ETag** (entity tag) is an opaque string that uniquely identifies one version of a resource. The server generates it however it likes; the client just stores it and sends it back. Common generation strategies:

- **Hash of the response body** — `ETag: "d4e5f6a7b8"` — deterministic, works across server instances, but costs a hash computation.
- **Version counter** — `ETag: "42"` — cheap if you have a version column in your database.
- **Last-modified timestamp as a string** — works, but has one-second resolution (more on that shortly).

Strong vs. weak ETags:

- **Strong ETag**: `"abc123"` — byte-for-byte identical responses only. Safe for range requests.
- **Weak ETag**: `W/"abc123"` — semantically equivalent but maybe not byte-identical (e.g., gzip vs. identity). Can differ in whitespace or encoding.

For the caching and concurrency use cases in this lesson, strong ETags are what you want.

### Last-Modified: the timestamp validator

`Last-Modified` is an alternative validator — a date string instead of a hash. It has lower resolution (HTTP dates are second-granular) and is less reliable when resources can change multiple times per second, but it's simpler to generate from a database `updated_at` column.

```
Last-Modified: Sat, 14 Jun 2026 10:30:00 GMT
```

You can emit both `ETag` and `Last-Modified`. If the client sends both conditional headers, the server should prefer the ETag check.

### Conditional GET: If-None-Match and If-Modified-Since

On subsequent requests, the client sends a **conditional request** using the validator it stored:

- `If-None-Match: "abc123"` — "Give me the resource, but only if its ETag is *not* `abc123`."
- `If-Modified-Since: Sat, 14 Jun 2026 10:30:00 GMT` — "Give me the resource, but only if it changed after this date."

If the condition is false (meaning the resource hasn't changed), the server returns `304 Not Modified` with no body — just headers. The client reuses its cached copy. This saves the bandwidth of re-transmitting the full response body.

```
Client → GET /articles/42
         If-None-Match: "d4e5f6a7b8"

Server → HTTP/1.1 304 Not Modified
         ETag: "d4e5f6a7b8"
         Cache-Control: public, max-age=60
```

The response body is empty. No bytes wasted retransmitting something the client already has.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: GET /articles/42
    Server-->>Client: 200 OK, ETag "abc", body

    Note over Client: stores ETag "abc" with cached response

    Client->>Server: GET /articles/42, If-None-Match "abc"
    alt resource unchanged
        Server-->>Client: 304 Not Modified, ETag "abc"
        Note over Client: reuses cached body, no bytes retransmitted
    else resource changed
        Server-->>Client: 200 OK, ETag "def", new body
    end
```
*A conditional GET either confirms the client's cached copy is still good or delivers the new version.*

### Conditional write: If-Match and optimistic concurrency

The same ETag the client stored for cache revalidation can be sent on a write operation:

- `If-Match: "abc123"` — "Apply this update, but only if the resource's current ETag is *exactly* `abc123`."

If the ETag has changed since the client fetched the resource — because another writer got there first — the server returns `412 Precondition Failed`. The client now knows: "My write was rejected because the data changed. I need to fetch the latest version, reapply my changes, and try again."

```
Client A → GET /articles/42           → 200 OK, ETag: "v1"
Client B → GET /articles/42           → 200 OK, ETag: "v1"

Client A → PUT /articles/42
           If-Match: "v1"             → 200 OK, ETag: "v2"  (A's write lands)

Client B → PUT /articles/42
           If-Match: "v1"             → 412 Precondition Failed
                                         (server's ETag is now "v2", not "v1")
```

Client B's update doesn't silently clobber Client A's work. The API has **prevented a lost update** using only standard HTTP.

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as Server
    participant B as Client B

    A->>S: GET /articles/42
    S-->>A: 200 OK, ETag "v1"
    B->>S: GET /articles/42
    S-->>B: 200 OK, ETag "v1"

    A->>S: PUT /articles/42, If-Match "v1"
    S-->>A: 200 OK, ETag "v2" (write lands)

    B->>S: PUT /articles/42, If-Match "v1"
    S-->>B: 412 Precondition Failed (server ETag is now "v2")
```
*Both clients read the same version, but only the first write to arrive succeeds — the second is rejected instead of silently overwriting it.*

This is called **optimistic concurrency control** because it assumes conflicts are rare. You don't hold a lock during editing — you let both clients work freely, then resolve the conflict at write time if one actually happens. Compare to pessimistic locking (holding a database lock for the duration of editing), which doesn't translate well to stateless HTTP.

### Where 412 vs. 428 differ

Two status codes are easy to confuse here:

- **412 Precondition Failed** — A precondition you *provided* was evaluated and was *false*. You sent `If-Match: "v1"` and the server's current ETag is `"v2"`.
- **428 Precondition Required** — You didn't provide a precondition *at all*, but the server requires one. Use this to enforce that clients always send `If-Match` on unsafe write operations.

Using 428 as a guard means clients can't accidentally clobber data by forgetting the concurrency header — the server rejects writes without it outright.

```mermaid
flowchart TD
    A["Write request arrives"] --> B{"If-Match header present?"}
    B -->|No| C["428 Precondition Required"]
    B -->|Yes| D{"If-Match value equals<br/>current ETag?"}
    D -->|No| E["412 Precondition Failed"]
    D -->|Yes| F["Apply the write, return 200<br/>with new ETag"]
```
*Two different failures look similar but mean different things: 428 is a missing precondition, 412 is a failed one.*

---

## The workflow (copy this)

### Step 1 — Identify the read endpoint to cache

Pick one resource endpoint that returns data which changes infrequently enough to be worth caching. A good first candidate: a single-item GET like `GET /articles/{id}`.

Ask:
- Can multiple users share this response? → Use `public`. Is it user-specific? → Use `private`.
- How stale can clients tolerate? → Sets your `max-age`.
- Do you need CDN caching separate from client caching? → Use `s-maxage`.

### Step 2 — Generate and emit an ETag

In your handler, after you load the resource:

```python
import hashlib, json

def get_article(article_id):
    article = db.get(article_id)          # load from database
    body = {
        "id": article.id,
        "title": article.title,
        "body": article.body,
        "updated_at": article.updated_at.isoformat(),
    }
    body_bytes = json.dumps(body, sort_keys=True).encode()
    etag = '"' + hashlib.sha256(body_bytes).hexdigest()[:16] + '"'

    return Response(
        body=body_bytes,
        headers={
            "Content-Type": "application/json",
            "ETag": etag,
            "Cache-Control": "public, max-age=60",
            "Last-Modified": http_date(article.updated_at),
        }
    )
```

Key detail: the ETag must be wrapped in double-quotes — `"abc123"` not `abc123`. That's the HTTP spec.

### Step 3 — Handle the conditional GET (If-None-Match)

Before building the response body, check the incoming conditional header:

```python
def get_article(article_id, request):
    article = db.get(article_id)
    body = build_body(article)
    etag = compute_etag(body)

    # Conditional GET check
    if_none_match = request.headers.get("If-None-Match")
    if if_none_match and if_none_match == etag:
        return Response(
            status=304,
            headers={
                "ETag": etag,
                "Cache-Control": "public, max-age=60",
            }
        )

    return Response(
        status=200,
        body=body,
        headers={
            "Content-Type": "application/json",
            "ETag": etag,
            "Cache-Control": "public, max-age=60",
            "Last-Modified": http_date(article.updated_at),
        }
    )
```

Note: you still load the resource from the database to compute the current ETag. The saving is in not transmitting the body, not in skipping the DB query. (You *can* skip the DB query if you store the ETag independently, but that's an optimization to add later.)

### Step 4 — Add If-Match to the write endpoint

On your `PUT /articles/{id}` handler:

```python
def update_article(article_id, request):
    # 1. Require the If-Match header
    if_match = request.headers.get("If-Match")
    if not if_match:
        return Response(
            status=428,
            body={"error": "Precondition Required",
                  "detail": "Include If-Match header with the current ETag."}
        )

    # 2. Load current resource and compute its ETag
    article = db.get(article_id)
    if not article:
        return Response(status=404)

    current_body = build_body(article)
    current_etag = compute_etag(current_body)

    # 3. Check precondition
    if if_match != current_etag:
        return Response(
            status=412,
            headers={"ETag": current_etag},
            body={"error": "Precondition Failed",
                  "detail": "Resource has been modified since you last fetched it."}
        )

    # 4. Apply the update
    updated = db.update(article_id, request.body)
    new_body = build_body(updated)
    new_etag = compute_etag(new_body)

    return Response(
        status=200,
        body=new_body,
        headers={
            "Content-Type": "application/json",
            "ETag": new_etag,
            "Cache-Control": "public, max-age=60",
        }
    )
```

### Step 5 — Document the full request/response sequences

Write these down in your API docs or OpenAPI spec. See "Produce the artifact" below.

### Step 6 — Test the flows manually

Use curl to exercise all four cases:

```bash
# Initial fetch
curl -i GET /articles/42

# Conditional re-fetch (same ETag — expect 304)
curl -i -H 'If-None-Match: "<etag-from-step-1>"' GET /articles/42

# Update with correct ETag (expect 200)
curl -i -X PUT /articles/42 \
  -H 'If-Match: "<etag-from-step-1>"' \
  -H 'Content-Type: application/json' \
  -d '{"title": "Updated title"}'

# Update with stale ETag (expect 412)
curl -i -X PUT /articles/42 \
  -H 'If-Match: "stale-etag-that-no-longer-matches"' \
  -H 'Content-Type: application/json' \
  -d '{"title": "Lost update attempt"}'
```

---

## Produce the artifact

Document the following four request/response pairs for your chosen endpoint. These become your caching and concurrency contract, suitable for inclusion in API docs.

---

### Flow 1 — Initial GET (cache miss)

**Request:**
```http
GET /articles/42 HTTP/1.1
Host: api.example.com
Accept: application/json
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json
ETag: "d4e5f6a7b8c9d0e1"
Last-Modified: Sat, 14 Jun 2026 10:30:00 GMT
Cache-Control: public, max-age=60
Content-Length: 312

{
  "id": 42,
  "title": "How REST Caching Works",
  "body": "...",
  "updated_at": "2026-06-14T10:30:00Z"
}
```

**What happens:** Server loads the article, serializes it, computes an ETag, and returns the full body with caching headers. The client (and any CDN in the path) stores the response for up to 60 seconds.

---

### Flow 2 — Conditional GET (cache revalidation, no change)

**Request:**
```http
GET /articles/42 HTTP/1.1
Host: api.example.com
Accept: application/json
If-None-Match: "d4e5f6a7b8c9d0e1"
```

**Response:**
```http
HTTP/1.1 304 Not Modified
ETag: "d4e5f6a7b8c9d0e1"
Cache-Control: public, max-age=60
```

**What happens:** Server computes current ETag, finds it matches `If-None-Match`, returns 304 with no body. Client reuses its cached copy and resets the max-age timer. Zero body bytes transmitted.

---

### Flow 3 — Conditional PUT (concurrent write, correct ETag)

**Request:**
```http
PUT /articles/42 HTTP/1.1
Host: api.example.com
Content-Type: application/json
If-Match: "d4e5f6a7b8c9d0e1"

{
  "title": "How REST Caching Really Works",
  "body": "..."
}
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json
ETag: "f7a8b9c0d1e2f3a4"
Cache-Control: public, max-age=60

{
  "id": 42,
  "title": "How REST Caching Really Works",
  "body": "...",
  "updated_at": "2026-06-14T11:00:00Z"
}
```

**What happens:** Client's ETag matches the server's current ETag. The update is applied. The new ETag reflects the new version. The client should store the new ETag for any future conditional operations.

---

### Flow 4 — Conditional PUT (concurrent write, stale ETag)

**Request:**
```http
PUT /articles/42 HTTP/1.1
Host: api.example.com
Content-Type: application/json
If-Match: "d4e5f6a7b8c9d0e1"

{
  "title": "My conflicting edit",
  "body": "..."
}
```

**Response:**
```http
HTTP/1.1 412 Precondition Failed
Content-Type: application/json
ETag: "f7a8b9c0d1e2f3a4"

{
  "error": "Precondition Failed",
  "detail": "Resource was modified after your last fetch. Retrieve the latest version and retry."
}
```

**What happens:** Between the client's last GET and this PUT, another writer updated the article. The server's current ETag (`f7a8b9c0d1e2f3a4`) doesn't match the client's `If-Match` value (`d4e5f6a7b8c9d0e1`). The server rejects the write with 412 and includes the current ETag in the response so the client can decide whether to re-fetch and merge.

---

## Pitfalls

### Pitfall 1 — Forgetting the double quotes around ETags

**Wrong:**
```
ETag: abc123
```
**Right:**
```
ETag: "abc123"
```

The HTTP spec requires ETags to be quoted strings. Many clients and proxies will silently accept the unquoted form, but some won't — and you'll get mysterious cache misses that are a nightmare to debug. Always quote.

---

### Pitfall 2 — Using `no-cache` when you mean `no-store`

`no-cache` does not mean "do not cache." It means "cache this, but always revalidate before using it." If you send a user's bank balance with `Cache-Control: no-cache`, a CDN may store it and serve it to another user (after revalidating with the origin — but the origin might still return it as fresh). For truly sensitive data that must never be stored anywhere, use `no-store`.

| Directive | Stores the response? | Must revalidate? |
|---|---|---|
| `no-store` | No | — |
| `no-cache` | Yes | Always |
| `max-age=0` | Yes | When stale (immediately) |

When in doubt about sensitive data: `Cache-Control: no-store, private`.

---

### Pitfall 3 — Computing ETags from mutable fields

If your ETag is a hash of the response body and your response body includes a `view_count` that increments on every GET, your ETag will change on every request, making caching useless. ETags should reflect the data that *matters* for the resource's meaningful content. Consider excluding volatile, low-signal fields from the hash input, or hashing only the stable fields.

---

### Pitfall 4 — Not including Cache-Control on 304 responses

When you return 304, you must still include `Cache-Control` (and ideally `ETag`) in the response headers. The 304 tells the client to reuse its cached body, but the headers on the 304 *update* the cached headers. If you omit `Cache-Control`, the client may not know when to revalidate again — it might treat the cached copy as stale immediately or hold it forever.

---

### Pitfall 5 — Treating If-Match as optional on writes

If your PUT/PATCH endpoint accepts writes without `If-Match`, you're back to the lost-update problem. Return `428 Precondition Required` for writes that arrive without the header. Yes, it's slightly more friction for clients. That friction is what prevents silent data corruption.

Some teams compromise: require `If-Match` only on resources known to have concurrent writers. This is acceptable, but document the decision explicitly. Inconsistency without documentation is just a future bug.

---

### Pitfall 6 — Caching private data in public caches

If you return `Cache-Control: public` on a response that contains user-specific data (profile info, order history, authentication state), CDNs will cache that response and potentially serve it to other users. Always use `private` for user-scoped responses, and `no-store` for responses containing credentials or tokens.

A useful heuristic: if the response would be the same regardless of which authenticated user requests it, `public` may be appropriate. If it varies by user identity, use `private` at minimum.

---

### Pitfall 7 — Race condition between ETag check and write

There's a classic TOCTOU (time-of-check/time-of-use) race: you load the record, compute the ETag, check `If-Match`, decide to proceed — and then between that check and your `UPDATE`, another writer commits a change. The correct fix is to perform the ETag check inside a database transaction, ideally by including the version in the `WHERE` clause of your `UPDATE`:

```sql
UPDATE articles
SET title = $1, body = $2, version = version + 1
WHERE id = $3 AND version = $4   -- version = the one the ETag encoded
```

If the `UPDATE` affects 0 rows, you know a concurrent write won. Return 412. If it affects 1 row, you won the race — return 200.

This moves the check into the database engine, which has proper concurrency control, rather than relying on application-level timing.

---

### Pitfall 8 — Wildcard If-Match

The HTTP spec allows `If-Match: *`, which means "apply this write as long as the resource *exists*" (i.e., it's not a new resource). This is useful for DELETE — you want to confirm the resource exists but don't care what version it's at. Don't use `If-Match: *` on PUT/PATCH for existing resources you're editing; you lose the lost-update protection entirely. Use `*` only when you deliberately don't care about concurrent edits.

---

### Pitfall 9 — ETags that differ across server instances

If you run multiple application server instances and compute ETags by hashing the response body, you may get different ETags for the same resource if the serialization order changes between instances (e.g., `json.dumps` without `sort_keys`, map iteration order, locale-sensitive formatting). Use `sort_keys=True` (Python) or equivalent in your JSON serializer, and ensure timestamps are serialized to a canonical format (ISO 8601 UTC). ETags must be deterministic across instances.

---

### Pitfall 10 — Caching error responses

Caches will sometimes cache 4xx and 5xx responses, particularly 404. If a resource temporarily doesn't exist and you return `404` without `Cache-Control: no-store`, a CDN might cache that 404 and keep serving it even after the resource is created. Add `Cache-Control: no-store` (or at minimum a very short `max-age`) to all error responses.

---

## Terms used

**Cache-Control** — An HTTP response (and request) header that directives governing how and for how long a response may be cached. The primary mechanism for instructing clients, CDNs, and proxies.

**CDN (Content Delivery Network)** — A distributed network of proxy servers that cache content close to end users. Governed by the `public` / `s-maxage` directives.

**Conditional request** — An HTTP request that includes a precondition header (`If-None-Match`, `If-Modified-Since`, `If-Match`) asking the server to evaluate that condition before responding.

**ETag (Entity Tag)** — An opaque string, wrapped in double quotes, that identifies a specific version of a resource. The server generates it; the client stores and sends it back in conditional headers.

**If-Match** — A conditional request header used on writes. "Apply this operation only if the resource's current ETag matches one of these values." Returns 412 if the condition is false.

**If-Modified-Since** — A conditional GET header using a timestamp instead of an ETag. "Return the resource only if it changed after this date." Returns 304 if unchanged.

**If-None-Match** — A conditional GET header. "Return the resource only if its ETag is not in this list." Returns 304 if the ETag matches (meaning: nothing new to send).

**Last-Modified** — A response header carrying the date the resource was last changed. The timestamp validator, used by clients in `If-Modified-Since` headers.

**Lost update** — A concurrency bug where Client B's write overwrites Client A's prior write because B was working from a stale version of the resource.

**max-age** — A `Cache-Control` directive specifying how many seconds a cached response remains fresh before it must be revalidated.

**no-cache** — A `Cache-Control` directive meaning "cache this response but always revalidate before serving it." Confusingly, does not mean "do not cache."

**no-store** — A `Cache-Control` directive meaning "do not store this response anywhere." The correct directive for sensitive data.

**Optimistic concurrency control** — A concurrency strategy that allows concurrent reads and writes freely, but rejects a write if the underlying data changed since the client last read it. Implemented in HTTP via `If-Match` + ETag.

**Precondition** — A condition embedded in a request header that the server must evaluate before processing the request. The operation proceeds only if the condition is true.

**private** — A `Cache-Control` directive restricting storage to the end client's cache only; shared/CDN caches must not store.

**public** — A `Cache-Control` directive allowing any cache, including shared CDN caches, to store the response.

**304 Not Modified** — The response status a server returns when a conditional GET's precondition is false (i.e., the resource hasn't changed). Body is empty; client uses its cached copy.

**412 Precondition Failed** — The response status when a provided precondition (e.g., `If-Match`) evaluated to false. The operation was not performed.

**428 Precondition Required** — The response status when a server requires a precondition header that the client did not include.

**s-maxage** — A `Cache-Control` directive like `max-age`, but applies only to shared caches (CDNs). Overrides `max-age` for shared caches.

**Strong ETag** — An ETag indicating byte-for-byte identity (`"abc123"`). Used for safe range requests and precise concurrency control.

**TOCTOU (Time-of-Check / Time-of-Use)** — A class of race condition where the state you checked is no longer valid by the time you act on it. Resolved in ETag concurrency by embedding the check in the database write.

**Validator** — A piece of metadata — ETag or Last-Modified — that identifies a version of a resource and can be used to build conditional requests.

**Weak ETag** — An ETag indicating semantic equivalence but not byte identity (`W/"abc123"`). Two responses with the same weak ETag have the same "meaning" but may differ in encoding.

---

## Going deeper

**Within this rung:** The flows above use a single ETag per resource. Real APIs sometimes need per-field granularity — a large document where clients only care about one section. Look into **sparse fieldsets** (covered in L05's filtering patterns) combined with ETags scoped to the projected representation, not the full resource.

**Database-level versioning:** If your ORM supports optimistic locking (Hibernate's `@Version`, ActiveRecord's `lock_version`, SQLAlchemy's `version_id_col`), use it rather than computing ETags from hashes. Let the database own the version counter; map it to ETag strings in your API layer.

**CDN-specific features:** Major CDN providers expose their own `Cache-Tag` or `Surrogate-Key` headers for tag-based cache invalidation. When a resource changes, you can purge all cached responses tagged with that resource's ID — a much more targeted invalidation than waiting for `max-age` to expire. Verify your CDN's specific implementation against its current documentation.

**Vary header:** `Cache-Control` tells caches *whether* to cache; `Vary` tells them *which request headers* produce different responses. `Vary: Accept-Encoding` means "cache a separate copy per encoding (gzip, br, identity)." `Vary: Accept` means "cache per content type." Without `Vary`, a cache might serve a gzipped response to a client that didn't request gzip, or serve JSON to a client that asked for XML. Set `Vary` correctly on any endpoint that does content negotiation (covered in L04).

**The next rung (L07 — Idempotency Keys, PATCH, Bulk Ops, and Error Formats):** This rung's concurrency story assumed the client retries after a 412 by fetching fresh data and resubmitting. But retries in general are perilous — a network timeout on a `POST /orders` might mean the order was created or wasn't. The next rung introduces **idempotency keys**, which let clients retry any operation safely because the server recognizes a replayed request and returns the original result instead of executing the operation twice. The mental model extends naturally: where ETags prevent lost updates from stale data, idempotency keys prevent duplicate effects from retried requests.
