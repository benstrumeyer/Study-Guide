# REST — Designing HTTP APIs: Dictionary

> Exhaustive, alphabetically sorted glossary of terms of art for REST and HTTP API design.
> One bolded term per entry, 1–3 sentences, brief example where it helps.

---

## A

**Accept header**
A request header sent by the client listing the media types it can handle, in preference order. The server uses this to drive content negotiation and selects the best matching representation. Example: `Accept: application/json, application/xml;q=0.8`.

**API versioning**
A strategy for evolving a public API while protecting existing clients from breaking changes. Common approaches include URI versioning (`/v1/`), a custom request header (`API-Version: 2`), and media-type versioning (`Accept: application/vnd.acme.v2+json`). Each approach involves tradeoffs in cacheability, discoverability, and client coupling.

**Authentication**
The act of verifying the identity of the caller making a request. HTTP APIs commonly authenticate via Bearer tokens, API keys, or OAuth 2.0 flows. Authentication must occur before authorization can be applied.

**Authorization**
The act of deciding whether an authenticated caller is permitted to perform a specific action on a specific resource. Even after identity is established, the server must check whether the caller's scope or role allows the requested operation.

---

## B

**Backward compatibility**
The property of an API change that allows existing clients to keep working without modification. Adding optional fields to a response or adding new endpoints are typically backward-compatible; removing fields or changing their types are typically breaking changes.

**Base URL (base URI)**
The common prefix shared by all endpoints in an API, typically including the scheme, host, and a path prefix. Example: `https://api.example.com/v1`. Clients resolve all resource paths relative to this root.

**Bearer token**
An opaque or structured credential passed in the `Authorization` header as `Bearer <token>`. The server accepts (bears) the token as proof of identity without further challenge. Bearer tokens must be transmitted only over HTTPS to prevent interception.

**Breaking change**
Any API modification that causes an existing, correctly-written client to fail or behave incorrectly. Examples include removing a field, renaming a field, changing a field's type, or altering the semantics of a status code. Breaking changes typically require a new API version.

**Bulk operation**
A single API request that creates, updates, or deletes multiple resources at once to reduce round-trips. Common patterns include accepting an array in the request body or a dedicated `/batch` endpoint. Bulk operations raise questions about partial failure: the API must define whether the batch is all-or-nothing or processes items independently and reports per-item results.

---

## C

**Cache-Control**
An HTTP header (both request and response) that governs caching behavior for a resource representation. Directives include `max-age=N` (cache for N seconds), `no-store` (never cache), `private` (client cache only), and `must-revalidate`. Proper use dramatically reduces server load and latency.

**Client error (4xx)**
The class of HTTP status codes indicating the client made a request the server cannot or will not fulfil due to a problem with the request itself. The client must fix the request before retrying. Contrast with 5xx server errors, where retrying (possibly after a delay) may succeed.

**Collection resource**
A resource that represents a list of related items, typically addressable with a plural noun. Example: `GET /orders` returns all orders. Clients POST to a collection to create a new member; the collection itself is a first-class resource with its own URI.

**Conditional request**
A request that includes a precondition header (`If-None-Match`, `If-Match`, `If-Modified-Since`, etc.) so the server only performs the action if the condition is met. Used for cache validation and optimistic concurrency. A failed precondition returns `304 Not Modified` (caching) or `412 Precondition Failed` (concurrency).

**Content negotiation**
The mechanism by which a client and server agree on the format of the response representation. The client advertises preferences via `Accept`, `Accept-Language`, `Accept-Encoding`; the server picks the best match and declares the chosen format in `Content-Type`. If no acceptable format exists the server may return `406 Not Acceptable`.

**Content-Type header**
A header that identifies the media type of the payload body in a request or response. The sender uses it so the receiver knows how to parse the body. Example: `Content-Type: application/json; charset=utf-8`.

**Cursor pagination**
A pagination strategy where the server returns an opaque cursor (pointer) alongside a page of results, and the client passes that cursor to fetch the next page. More stable than offset pagination under concurrent inserts/deletes because the cursor marks a position in the dataset rather than a row count. Example: `GET /events?after=eyJpZCI6NDJ9`.

---

## D

**DELETE**
The HTTP method used to remove a resource. DELETE is idempotent: deleting a resource that is already gone should return `200 OK` or `204 No Content` (not an error) because the desired state — resource does not exist — already holds. DELETE is not safe because it changes server state.

**Deprecation**
The process of signalling to API consumers that a feature, endpoint, or version will be removed in the future. Common mechanisms include a `Deprecation` response header, documentation notices, and sunset dates. Good deprecation gives clients ample time to migrate before removal.

---

## E

**ETag**
An HTTP response header whose value is an opaque token (often a hash or version number) uniquely identifying the current state of a resource's representation. Clients store the ETag and send it in subsequent `If-None-Match` or `If-Match` headers to enable cache validation and optimistic concurrency. Example: `ETag: "a1b2c3d4"`.

**Endpoint**
An addressable combination of an HTTP method and a URI that the server recognizes and handles. Example: `PUT /users/{id}` is one endpoint. The word is informal — the REST specification talks about resources and uniform interfaces, but "endpoint" is universally understood in practice.

**Error response**
A response with a 4xx or 5xx status code that carries a body explaining what went wrong. The `application/problem+json` format (RFC 9457) is the standard structure for machine-readable error details. A good error response includes a human-readable message, a machine-readable error type, and enough context for the client to diagnose the problem.

---

## F

**Filtering**
Narrowing a collection response to items that match client-supplied criteria, typically via query parameters. Example: `GET /products?category=shoes&in_stock=true`. The API should document which fields are filterable; unsupported filter keys should return a clear error rather than silently returning unfiltered results.

**Functional idempotency**
See *Idempotent method*. Sometimes used to distinguish the HTTP-protocol guarantee (repeated requests have the same server-side effect) from an application-level guarantee that may need an idempotency key.

---

## G

**GET**
The HTTP method for retrieving the current representation of a resource. GET is both safe (no side effects) and idempotent (repeated calls return the same result). Responses to GET are typically cacheable. GET must not carry a request body that alters server state.

**GraphQL**
A query language and runtime for APIs, developed by Meta, where clients send a typed query describing exactly the data they need and the server returns precisely that shape. Contrast with REST, where the server defines fixed resource shapes. GraphQL uses a single endpoint and solves over-fetching and under-fetching at the cost of more complex caching and tooling.

**gRPC**
A high-performance RPC framework from Google that uses HTTP/2 for transport and Protocol Buffers for serialization. Strongly typed, supports streaming, and generates client/server stubs from `.proto` schema files. Often chosen over REST for internal microservice communication where performance and strict contracts matter more than human readability.

---

## H

**HATEOAS (Hypermedia as the Engine of Application State)**
The REST constraint that says responses should include hypermedia links describing what actions are available and how to take them, so clients navigate the API by following links rather than hardcoding URIs. Level 3 of the Richardson Maturity Model. In practice, full HATEOAS is rare in JSON APIs but the principle of self-describing responses remains valuable.

**Header versioning**
An API versioning strategy where the client signals the desired version via a custom request header (e.g., `API-Version: 2`) rather than in the URI. Keeps URIs stable but is less visible in browser-based tooling and logs.

**HTTP method (verb)**
One of the standardized action tokens in HTTP — GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, etc. — that declares the intended operation on the target resource. Correct method selection underpins REST's uniform interface constraint and determines cacheability, idempotency, and safe-method semantics.

**Hypermedia**
Content that includes links or controls pointing to related resources or available actions, making it self-describing. HTML is hypermedia; JSON is not unless the API deliberately embeds links (e.g., HAL, JSON:API, Siren). See HATEOAS.

---

## I

**Idempotency key**
A client-generated unique token (often a UUID) sent in a request header (e.g., `Idempotency-Key: <uuid>`) so that a non-idempotent operation (typically POST) can be safely retried. The server stores the key and, if it sees a duplicate within a time window, returns the original response instead of processing again. Prevents duplicate charges, duplicate orders, etc.

**Idempotent method**
An HTTP method where making the same request multiple times produces the same server-side state as making it once. GET, HEAD, PUT, DELETE, OPTIONS, and TRACE are idempotent by specification. POST is not. Idempotency enables safe retries after network failures.

**If-Match**
A conditional request header containing one or more ETags. The server performs the operation only if the resource's current ETag matches one of the supplied values; otherwise it returns `412 Precondition Failed`. Used to implement optimistic concurrency: prevent overwriting a resource that another client has already modified.

**If-None-Match**
A conditional request header containing ETags; the server returns `304 Not Modified` if the resource's current ETag matches, allowing the client to use its cached copy. Used for cache revalidation. The complement of `If-Match`.

---

## J

**JSON Merge Patch (RFC 7396)**
A PATCH format where the client sends a JSON object containing only the fields to change; `null` values signal field deletion. Simple and readable for shallow objects but cannot express operations on array elements or distinguish "set to null" from "delete". Media type: `application/merge-patch+json`.

**JSON Patch (RFC 6902)**
A PATCH format that expresses a sequence of operations (`add`, `remove`, `replace`, `move`, `copy`, `test`) on a JSON document using JSON Pointer paths. More expressive than JSON Merge Patch — supports array manipulation and conditional operations — but more verbose. Media type: `application/json-patch+json`.

**JWT (JSON Web Token)**
A compact, URL-safe token format (RFC 7519) consisting of a Base64URL-encoded header, payload, and cryptographic signature, separated by dots. Commonly used as Bearer tokens: the payload encodes claims (user ID, roles, expiry) that the server can verify without a database lookup. Verify the signature and expiry on every request; treat the payload as untrusted input until verified.

---

## L

**Link relation**
A semantic label (e.g., `self`, `next`, `prev`, `related`) that describes the relationship between the current resource and a linked resource. Standardized link relations are registered with IANA; custom ones should use a URI. Used in HATEOAS-style APIs so clients know the meaning of a link, not just its target.

---

## M

**Media type (MIME type)**
A standardized identifier for the format of a payload body, composed of a type and subtype (e.g., `application/json`, `image/png`, `application/problem+json`). Registered with IANA. The `Content-Type` and `Accept` headers carry media types to drive content negotiation.

**Media-type versioning**
An API versioning strategy where the version is encoded in a custom media type sent via the `Accept` header. Example: `Accept: application/vnd.acme.v2+json`. Cleanly separates versioning from URIs but is invisible in browser address bars and less commonly supported by off-the-shelf tooling.

---

## O

**OAuth 2.0**
An authorization framework (RFC 6749) that lets a resource owner grant a third-party client limited access to their resources without sharing credentials. The client obtains an access token (usually a Bearer token) from an authorization server after the owner consents. OAuth 2.0 defines several grant types (Authorization Code, Client Credentials, etc.) for different use cases; verify current best practices with the latest security BCP.

**Offset/limit pagination**
A pagination strategy where the client specifies a starting position (`offset`) and page size (`limit`) as query parameters. Example: `GET /items?offset=40&limit=20` returns items 41–60. Simple to implement but can return inconsistent results under concurrent writes (rows shift) and becomes slow at high offsets on large datasets.

**OpenAPI**
A language-agnostic, machine-readable specification format (YAML or JSON) for describing REST APIs — their endpoints, request/response schemas, authentication requirements, and more. Formerly bundled with Swagger; version 3.x is the current major line. Tools can generate documentation, client SDKs, server stubs, and test suites from an OpenAPI document.

**Optimistic concurrency**
A strategy for handling concurrent edits where no lock is taken; instead, the client reads a resource (capturing its ETag or version), modifies it, and sends the update with an `If-Match` precondition. If another client updated the resource in between, the server rejects the write with `412 Precondition Failed` and the client must re-read and retry. Preferable to pessimistic locking for most HTTP APIs.

---

## P

**PATCH**
The HTTP method for applying a partial update to a resource. The client sends only the fields that should change, not the full representation. PATCH is neither safe nor guaranteed idempotent by spec (though specific patch formats can be idempotent). Common body formats: JSON Merge Patch and JSON Patch.

**Path parameter**
A variable segment embedded directly in the URI path, typically enclosed in curly braces in URI templates. Used to identify a specific resource or sub-resource. Example: in `/users/{userId}/orders/{orderId}`, `{userId}` and `{orderId}` are path parameters.

**POST**
The HTTP method for creating a new resource or triggering a non-idempotent action. Typically sent to a collection URI; the server creates the resource, assigns its URI, and returns `201 Created` with a `Location` header. POST is neither safe nor idempotent.

**problem+json (RFC 9457)**
A standardized media type (`application/problem+json`) for machine-readable error responses. A problem detail object includes at minimum `type` (a URI identifying the error class) and `title` (a short description); optional fields include `status`, `detail`, and `instance`. Replaces ad-hoc error schemas and enables generic error-handling tooling.

**PUT**
The HTTP method for creating or replacing a resource at a known URI with the full representation provided in the request body. PUT is idempotent: sending the same PUT twice leaves the resource in the same state as sending it once. If the resource does not yet exist, the server may create it and return `201 Created`; if it replaces an existing resource, return `200 OK` or `204 No Content`.

---

## Q

**Query parameter**
A key-value pair appended to a URI after `?`, used to pass optional input that does not identify the resource itself. Common uses: filtering (`?status=active`), sorting (`?sort=created_at`), pagination (`?page=2&limit=25`), and sparse fieldsets (`?fields=id,name`). Multiple parameters are separated by `&`.

---

## R

**Rate limiting**
Server-side enforcement of a maximum number of requests a client may make in a given time window, to protect backend capacity and ensure fair usage. Responses include headers (e.g., `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`) so clients can self-throttle. When the limit is exceeded the server returns `429 Too Many Requests`.

**Representation**
The current state of a resource serialized into a particular format (media type) for transmission. A single resource can have multiple representations (JSON, XML, CSV) negotiated via `Accept`. The representation is what travels over the wire — the resource itself is a conceptual entity on the server.

**Resource**
Any named thing of interest that a client can interact with through the API — a user, an order, a file, a search result, even an abstract concept. Resources are identified by URIs and manipulated via representations. A resource is not the data itself; it is the conceptual target of a request.

**Retry-After**
A response header accompanying a `429 Too Many Requests` or `503 Service Unavailable` response that tells the client how long to wait before retrying. The value may be a number of seconds or an HTTP-date. Clients that ignore this header and hammer the server anyway are considered misbehaving.

**Richardson Maturity Model**
A model (described by Leonard Richardson) that grades REST APIs by how fully they adopt REST constraints: Level 0 — single URI, single method (RPC-over-HTTP); Level 1 — multiple URIs (resources) but single method; Level 2 — multiple URIs plus correct use of HTTP methods and status codes; Level 3 — Level 2 plus HATEOAS. Most production JSON APIs target Level 2.

---

## S

**Safe method**
An HTTP method that is defined to have no side effects on the server — it only retrieves information. GET, HEAD, and OPTIONS are safe. Clients and intermediaries (proxies, prefetch agents) can freely call safe methods without risk of mutation. Safe methods are also idempotent, but the converse is not required.

**Schema-first vs code-first**
Two philosophies for creating an API contract. Schema-first: write the OpenAPI (or other) specification before any code; generate stubs from the spec. Code-first: write the implementation and derive the spec from it (annotations, reflection). Schema-first encourages deliberate API design and better alignment between teams; code-first is faster to start but can produce awkward contracts.

**Scope**
In OAuth 2.0, a string (or space-delimited set of strings) that declares the specific permissions an access token grants. Example: `read:orders write:orders`. The authorization server encodes granted scopes in the token; the resource server checks scopes on every request to enforce least-privilege access.

**Singleton resource**
A resource of which only one instance exists within its context, accessed without an ID. Example: `GET /me` returns the currently authenticated user; `GET /cart` returns the current session's cart. Contrast with collection members, which are identified by a key.

**Sorting**
Ordering a collection response by one or more fields, typically expressed via query parameters. Common conventions include `?sort=created_at` for ascending or `?sort=-created_at` for descending (leading minus). Multiple sort keys are often expressed as a comma-separated list.

**Statelessness**
The REST constraint that each request from a client to a server must contain all information needed to understand and process it; the server holds no session state between requests. Authentication credentials, pagination cursors, and context must be sent with every request. Statelessness enables horizontal scaling and simplifies server design.

**Status code**
A three-digit integer in the HTTP response that concisely conveys the outcome of the request. The first digit indicates the class: 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error. Correct status codes let clients branch on outcome without parsing the body.

**Sub-resource**
A resource whose identity is meaningful only in relation to a parent resource. Accessed via a nested path. Example: `/orders/{orderId}/items/{itemId}` — an order item is a sub-resource of an order. Use sub-resources when the child cannot exist independently of the parent.

**Swagger**
The original name for what became the OpenAPI Specification; the name is now used for the Swagger toolset (Swagger UI, Swagger Editor, Swagger Codegen) that works with OpenAPI documents. "Swagger" and "OpenAPI" are sometimes used interchangeably in conversation, but OpenAPI is the specification standard.

---

## T

**Trailing slash**
The presence or absence of a `/` at the end of a URI path. Choose one convention and enforce it consistently across all endpoints; redirect the non-canonical form with a `301 Moved Permanently` rather than treating both as valid. Inconsistency causes duplicate-cache entries and client confusion.

---

## U

**Uniform interface**
One of the core REST architectural constraints, requiring that all resources are accessed through a consistent, standardized interface (HTTP methods, URIs, headers, media types). This decouples clients from server implementations and enables generic tooling such as proxies, caches, and API gateways.

**URI (Uniform Resource Identifier)**
The address that uniquely identifies a resource within an API. Composed of a scheme, authority, path, optional query string, and optional fragment. In REST, URIs are nouns (things), not verbs (actions): `/invoices/42` is preferred over `/getInvoice?id=42`.

**URI versioning**
An API versioning strategy that embeds the version number directly in the URI path. Example: `https://api.example.com/v2/users`. Highly visible, easy to test in a browser, and straightforward for routing, but results in multiple base URLs and complicates HATEOAS link generation across versions.

---

## W

**Webhook**
An HTTP callback: a consumer registers a URL with a provider, and the provider POSTs a notification to that URL when a specified event occurs. Webhooks invert the request/response model — the server initiates the call to the client. Implementations must handle delivery guarantees, signature verification (to authenticate the provider's POST), and idempotent event handling (events may be delivered more than once).

---

## 2 / 3 / 4 / 5 (Status Code Classes)

**2xx (Success)**
The class of status codes indicating the server successfully received, understood, and accepted the request. Key members: `200 OK`, `201 Created`, `202 Accepted`, `204 No Content`.

**3xx (Redirection)**
The class of status codes indicating the client must take further action, typically following a new URI. Key members: `301 Moved Permanently` (permanent redirect, update bookmarks), `302 Found` / `307 Temporary Redirect` (temporary), `304 Not Modified` (cache valid).

**4xx (Client Error)**
The class of status codes indicating the client sent a request the server cannot process due to a problem with the request. Retrying the identical request without modification will not succeed. Key members: `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `422 Unprocessable Entity`, `429 Too Many Requests`.

**5xx (Server Error)**
The class of status codes indicating the server encountered an error or is incapable of performing the request. The client may retry after a delay. Key members: `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`.

**200 OK**
The generic success status: the request succeeded and the response body contains the result. Returned for successful GET, PUT, PATCH, and DELETE operations that produce a body.

**201 Created**
Returned after a successful resource creation (typically POST or PUT to a new URI). The response should include a `Location` header pointing to the new resource's URI and typically includes the created resource representation in the body.

**204 No Content**
Indicates success with no body to return. Common after DELETE or a PATCH/PUT that the server processes without returning the updated resource. Clients must not expect a body; some HTTP client libraries may reject unexpected bodies on 204.

**304 Not Modified**
Returned in response to a conditional GET when the resource has not changed since the client's cached copy (matched via `If-None-Match` or `If-Modified-Since`). The client reuses its cache; no body is sent. Reduces bandwidth significantly for frequently polled resources.

**400 Bad Request**
The catch-all for malformed or invalid requests: missing required fields, invalid JSON, type mismatches, constraint violations the server can detect syntactically. The response body should explain what was wrong.

**401 Unauthorized**
Despite its name, indicates the request lacks valid authentication credentials. The response should include a `WWW-Authenticate` header describing the required authentication scheme. The client should authenticate and retry.

**403 Forbidden**
The caller is authenticated but lacks permission to perform the requested action on the resource. Unlike 401, re-authenticating will not help. Return 403 (not 404) only when acknowledging the resource exists is acceptable; use 404 to hide existence entirely.

**404 Not Found**
The requested resource does not exist at the given URI, or the server deliberately refuses to reveal its existence. The safest default when a resource cannot be found; sometimes used intentionally instead of 403 to avoid leaking information.

**409 Conflict**
The request conflicts with the current state of the resource. Common scenarios: attempting to create a resource that already exists (duplicate unique key), a version mismatch in optimistic concurrency, or a state machine transition that is not allowed. The response body should explain the conflict.

**412 Precondition Failed**
A conditional request's precondition (`If-Match`, `If-Unmodified-Since`) was not met — the resource was modified by another client since the client last read it. The client must re-read the current state before retrying. The backbone of optimistic concurrency control.

**422 Unprocessable Entity**
The request is syntactically valid (parseable) but semantically invalid — the server understands what was sent but cannot process it due to business rule violations. Example: creating an order with a negative quantity. Use 400 for parse failures; use 422 for validation failures.

**429 Too Many Requests**
The client has exceeded the server's rate limit. The response should include a `Retry-After` header and optionally rate-limit headers explaining the current quota. Clients must back off and respect the retry guidance.

**503 Service Unavailable**
The server is temporarily unable to handle the request, usually due to overload or maintenance. Should include a `Retry-After` header. Clients should implement exponential backoff with jitter when retrying 503 responses.
