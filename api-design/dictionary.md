# API Design — Dictionary

Every term a reader meets across the ten-lesson ladder, defined plainly in one or two sentences. Alphabetical, grouped under headings.

---

## Numbers

**202 Accepted**
The status a long-running-operation endpoint returns when the server has recorded the job and kicked off async work but the work itself isn't finished — the response carries a job id and a poll URL, and nothing about the request blocks on completion.

**204 No Content**
The status a successful `DELETE` returns, with no response body — the resource is gone, so there's nothing left to describe. Also used by a `PUT`/`PATCH` that processes without echoing the record back.

**207 Multi-Status**
The status a best-effort batch endpoint returns when the items it processed had mixed outcomes — some succeeded, some failed. It signals the aggregate result while each item in the response body still carries its own individual outcome.

**429 Too Many Requests**
The status returned when a caller has exhausted its rate-limit allowance — an empty token bucket or an exceeded sliding-window quota — typically paired with a `Retry-After` header telling the caller when it's safe to try again.

---

## Symbols

**@external Directive**
A GraphQL Federation SDL annotation marking a field a subgraph references but does not own. The gateway resolves it by calling the owning subgraph's entity-lookup query with a representation carrying the type name and key.

**@key Directive**
A GraphQL Federation SDL annotation marking the field(s) that uniquely identify a subgraph's entity type. Any subgraph holding that key value can ask the owning subgraph to resolve the rest of the entity's fields — the mechanism that replaces foreign keys in a shared database.

---

## A

**API Gateway**
A reverse proxy every request passes through first, enforcing authentication, quotas, logging, and style rules once at a single door so upstream services never have to implement those cross-cutting concerns themselves.

**Audit Log**
The gateway's own record of every routing decision — client id, upstream, status code, any lint violations, and remaining quota — used for debugging and as the source an observability pipeline would consume.

---

## B

**Best-Effort Batch**
A batch-processing design where every item in a request is processed independently regardless of whether other items succeed or fail, returning a per-item result rather than an all-or-nothing verdict.

**Breaking vs. Safe Schema Change**
The rule for evolving a shipped schema: removing a required field, renaming a field, narrowing a type, or adding a *required* field all break existing consumers; adding an *optional* field or widening a type does not, because consumers ignore unknown keys and already-valid values keep validating.

---

## C

**Content Negotiation**
Using the `Accept` request header to let a single endpoint serve multiple representations — different formats, or a specific API version — without encoding the choice in the URL.

**Contract Test Gate**
A CI check that snapshots an API's schema and diffs it against the current shape before every deploy, failing the build if the diff violates a breaking-change rule — the mechanism that keeps a long-lived API from breaking clients that depend on it.

**Cursor / Keyset Pagination**
A pagination strategy where the client holds a pointer to the last row it saw and the server turns it into a `WHERE (created_at, id) < cursor` filter. Because position is defined by a value in the data rather than an arithmetic offset, no concurrent insert can cause a row to be skipped or duplicated.

---

## D

**Deprecation Header**
A response header (`Deprecation: <date>`) attached to an old API version's responses, stating when the decision to deprecate it was made and giving clients a machine-readable signal to start planning a migration.

---

## E

**Entity Representations**
The small JSON objects (`{ __typename, id }`) a federation gateway passes to a subgraph's entity-lookup query to ask it to resolve the rest of a field on a type it doesn't own.

**EventSource**
The browser's built-in client for Server-Sent Events. It opens the long-lived HTTP connection, parses incoming `data:` lines, and fires a `message` event for each one — no library needed.

**Exponential Backoff**
A client-retry strategy where each successive retry waits longer than the last, used by well-behaved clients polling a long-running operation so they don't hammer the poll endpoint at a fixed high rate.

---

## F

**Fail Open**
The degraded-mode behavior a gateway takes when its quota store is unreachable: quota checks default to "allowed" so requests keep flowing while style-guide linting keeps enforcing, and the health endpoint reports the degradation rather than pretending nothing is wrong.

**Field Selection Allowlist**
A server-side list of permitted column or field names that a client's `fields=` query param is checked against before it becomes a dynamic column list, keeping arbitrary client input away from query construction.

---

## G

**GraphQL Selection Set**
The `{ }`-enclosed set of fields a client names in a query, telling the server exactly the shape of data it wants back; the response mirrors the selection set field for field.

**gRPC Streaming Modes**
The four call shapes gRPC supports over its multiplexed HTTP/2 transport: unary (one request, one response), server-streaming, client-streaming, and bidirectional streaming.

---

## H

**HTTP Verb**
The method on an HTTP request carrying the semantics of the operation. The five used constantly: `GET` (safe, cacheable, no body), `POST` (create or command, not idempotent), `PUT` (full replace, idempotent), `PATCH` (partial update), `DELETE` (remove, idempotent).

**HTTP/2 Multiplexing**
HTTP/2's ability to run many independent request/response streams over a single TCP connection — the transport feature that makes gRPC's streaming modes efficient.

---

## I

**Idempotency Key**
A unique key the client mints per logical operation and resends unchanged on every retry of a non-idempotent request (typically `POST`). The server stores `key → result` the first time it sees the key and replays that stored result on every later call with the same key, so the underlying work happens exactly once.

---

## L

**Last-Event-ID**
A header the browser sends automatically when reconnecting a Server-Sent Events stream, letting the server replay any events the client missed while disconnected.

**Location Header**
A response header on a `201 Created` response pointing at the URL of the newly created resource, so the caller learns where the new thing lives without parsing the response body.

**Long-Running Operation (LRO)**
The pattern for work that can't finish inside an HTTP timeout: the create call returns `202 Accepted` immediately with a job id and a poll URL, and a separate job endpoint reports status moving `pending → running → done | failed`.

**Lost-Response Retry**
The failure idempotency keys exist to solve: the server successfully does the work, but the response back to the client is lost — dropped connection, timeout — so the client can't tell success from failure and retries the same operation.

---

## N

**N+1 Resolver Problem**
The GraphQL performance trap where a naive resolver hits the database once per item in a list because the client's query can nest arbitrarily deep. The standard fix is batching and caching all data-source calls within a single request tick.

**Nested vs. Flat Resource Routes**
The choice between `/users/3/posts` (nested — the URL itself expresses "this child belongs to that parent") and `/posts?userId=3` (flat). Nest when the child route only makes sense under the parent and the parent id is enough to scope the query; go flat when clients need the child list independent of any one parent.

---

## O

**Offset Pagination**
A pagination strategy built on `LIMIT n OFFSET k` plus a `COUNT(*)`. Trivial to implement, but if a row is inserted while a client is between pages, every subsequent row shifts — the client skips a row or sees a duplicate.

**Opaque Cursor**
The pagination pointer a cursor-based API hands back to the client, often a base64-encoded value derived from the last row seen. The client treats it as an inert token to pass back unmodified; the server decodes it into a keyset filter.

**OpenAPI Spec**
A machine-readable YAML/JSON document describing every path, parameter, and response shape of a REST API — REST's equivalent of a `.proto` schema file — that tooling can turn into compile-time types for a typed client.

---

## P

**Poll URL**
The URL returned alongside a `202 Accepted` response that a client calls repeatedly to check a long-running job's current state.

**Polling Cursor**
The `lastSeq` (or similar) value a polling client keeps between requests to an endpoint like `GET /poll?after=<seq>`, asking each time for "everything after the sequence number I last saw."

**Protobuf**
Google's binary serialization format used by gRPC. Messages are defined in a `.proto` schema file, compiled into typed client and server code, and serialized to a compact binary payload typically several times smaller than the equivalent JSON.

---

## Q

**Query Plan**
The dependency-ordered graph of subgraph fetches a federation gateway builds for an incoming query: independent fetches run in parallel, fetches that need a key from an earlier result are sequenced behind it, and subgraphs the selection set never touches are pruned from the plan entirely.

---

## R

**Redis Sorted Set Quota**
The production data structure behind a sliding-window rate limiter: a sorted set keyed by client id, scored by timestamp. A request is checked by pruning entries older than the window, adding the new entry, and counting the set — three commands pipelined into one round trip.

**Replayed Response**
The result an idempotency-protected endpoint returns when it recognizes a key it has already seen: the original stored result, returned verbatim, with no new work performed.

**REST Uniform Interface**
REST's defining discipline: the URL identifies the resource, the HTTP verb names the operation, and status codes carry semantics — the same conventions every cache layer (browser, CDN, reverse proxy) already understands without special configuration.

**Retry-After**
A response header telling a rate-limited or throttled client how long to wait before retrying — sent alongside a `429`, or usable by a backing-off client polling a long-running operation.

**RFC 7807 Problem Details**
The standard shape for HTTP error bodies — `type`, `title`, `status`, `detail` — used consistently across every 4xx/5xx response so clients parse one error branch instead of switching on ad-hoc message strings.

**Route Param vs. Query Param**
The split between the two places identifying information can live in a URL: a route param (`/todos/:id`) identifies *which* resource, while a query param (`?completed=false`) filters or paginates *a collection*. Mixing the two up is the most common beginner mistake.

---

## S

**Schema Composition**
The build-time step where a federation gateway reads every subgraph's partial schema, validates that shared key types agree across services, checks for conflicts, and produces the composed supergraph before any query runs against it.

**Schema Registry**
A central inventory of the rules, versions, and policies a platform enforces — the gateway's rulebook, or in federation, every subgraph's published schema and history — fetchable so callers and CI can check against it before sending traffic.

**Schema Validation at the Boundary**
Parsing and validating a request body or query param against a schema before a handler ever sees it, so the handler receives guaranteed-typed, guaranteed-valid data and a bad input returns a structured `400` instead of a runtime crash.

**Server-Sent Events (SSE)**
A one-directional push transport built on a never-ending HTTP response: the server sets `Content-Type: text/event-stream` and writes `data: <json>` lines as events occur, while the browser's native `EventSource` client consumes them. Works through most firewalls because it's standard HTTP.

**Sliding-Window Rate Limit**
A quota strategy that, for each incoming request, looks back exactly one window's worth of time and counts how many requests that client already made — avoiding the burst a fixed-window counter lets through right at its reset boundary.

**Status Code Family**
The five groupings HTTP status codes fall into: `1xx` informational, `2xx` success, `3xx` redirect, `4xx` client error, `5xx` server error. The family alone tells a client the class of outcome before it reads anything else.

**Style-Guide Lint Rule**
A convention a gateway enforces on every incoming request — a caller-identity header present, a JSON content type on mutating methods, lowercase path segments — so services behind it never see inconsistent, unattributable traffic.

**Subgraph**
An independently owned and independently deployed GraphQL service that publishes a partial schema describing the types it owns and, via `@key`/`@external`, how it extends types other subgraphs own.

**Successor-Version Link**
A `Link: </v2/users>; rel="successor-version"` response header on a deprecated API version, pointing machine-readably at its replacement so a client or its tooling can find the new endpoint without a human reading changelog notes.

**Sunset Header**
A response header (`Sunset: <date>`) stating the date an old API version will stop responding entirely, giving clients a hard deadline they can parse and alert their own on-call against.

**Supergraph**
The single composed GraphQL schema a federation gateway presents to clients, assembled from every subgraph's partial schema, so a client queries it as if it were one monolithic service.

---

## T

**Token Bucket**
A rate-limiting algorithm that gives each client a bucket of N tokens, refilled continuously at N per second. Each request spends one token; an empty bucket returns `429` with `Retry-After`. Burst-friendly by construction, because a client that was idle has accumulated tokens ready to spend all at once.

**Translation Layer**
The adapter logic in a versioned API where old-version handlers convert inbound old-shaped payloads into the canonical data model, and convert canonical records back out into the old shape on the way out — so both versions share one store instead of the data forking.

**Typed Codegen**
Generating compile-time types from a machine-readable API contract — an OpenAPI spec for REST, a `.proto` file for gRPC — so a client's calls are checked against the real shape of the API at build time instead of discovered wrong at runtime.

---

## U

**URL-Prefix Versioning**
Expressing an API's version boundary in the path itself (`/v1/users`, `/v2/users`). Every request is unambiguous without special headers, and it's the most widely used and easiest-to-route versioning strategy — at the cost of putting a representation detail in a URL that's supposed to identify a resource.

---

## V

**Version Header**
Expressing an API's version boundary in a custom request header (`Accept-Version: 1`) instead of the URL. Keeps URLs stable, at the cost of requiring every client to set the header and every proxy to inspect it in order to route traffic.

---

## W

**Webhook Signature Verification**
Checking a shared-secret signature (e.g. `X-Webhook-Signature`) on an inbound webhook POST to confirm it actually came from the registered sender before trusting its payload — necessary because a webhook reverses the normal client/server relationship and the receiver has no other way to authenticate the caller.

**WebSocket Upgrade**
The HTTP handshake (`Upgrade: websocket`) that promotes a connection from request/response into a persistent, full-duplex, framed channel where either side can send at any time — needed when a client also has to send frequent messages back, not just receive them.
