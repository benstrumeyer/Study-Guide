# HTTP Methods and Status Codes: Honoring the Contract
> **The contract you can't break**: HTTP methods and status codes are load-bearing promises — clients, proxies, and caches all bet their correctness on them.

**Tier:** Novice  ·  **Lesson handle:** Build a status-code + method decision table for one resource's full lifecycle (create, read, update, replace, delete, plus three failure cases like 'not found', 'validation failed', 'duplicate'). Mark each method safe/idempotent/neither and state why.

---

## Intuition

Imagine you're a courier company and you've issued every driver a laminated card with five instructions on it: **Look**, **Create**, **Replace**, **Update**, **Delete**. Those five words are HTTP methods. The card also says what each instruction guarantees: *Look* never changes anything at the warehouse, so dispatchers can send two drivers to Look at the same shelf and neither trip causes a problem. *Replace* can be sent twice by accident and the shelf ends up in exactly the same state either way. *Update* is different — sending it twice might apply the same delta twice, which could corrupt the shelf.

Now imagine a second card: **the status report**. Every driver returns one. "200 — found it and here it is." "201 — created a new bin, here's its address." "404 — that bin number doesn't exist." "409 — someone else already took that slot." The warehouse manager, the dispatcher, and the automated retry system all read this card and decide what to do next. If a driver lies on the card — writes "200 OK" when the shelf was actually empty — the retry system concludes everything is fine and stops trying. The error is silent.

That laminated card is the HTTP specification. Every piece of infrastructure between your client and your server — load balancers, reverse proxies, CDN edge nodes, service meshes, SDK retry logic — has memorized those cards and acts on them. When your API honors the contract, all of that infrastructure works *for* you. When you break it — returning 200 for an error, using POST where PUT belongs, or ignoring idempotency — the infrastructure silently works *against* you.

---

## What's Actually Happening

### The Five Core Methods and What They Promise

HTTP defines a small vocabulary of methods (sometimes called "verbs"), each with a precise behavioral contract defined in RFC 9110 (the current HTTP semantics specification). You don't need to memorize the RFC, but you do need to internalize two key properties each method either has or lacks.

**Safe**: A method is safe if it is defined to not change the state of the server. Clients and intermediaries are allowed to initiate a safe method on behalf of the user without asking for confirmation. Browsers prefetch safe requests. Google's crawler follows safe links without user consent. If you make a GET endpoint that has side effects, you've opted in to all of that.

**Idempotent**: A method is idempotent if making the same request N times has the same effect as making it once. This is what retry logic depends on. A network timeout is ambiguous — the server might have received the request or it might not. If the method is idempotent, the client can safely resend without fear of double-processing. Note that safe implies idempotent (if nothing changes, repeating changes nothing), but idempotent does not imply safe.

Here is the complete picture for the five methods you'll use constantly:

| Method | Safe | Idempotent | What it means |
|--------|------|------------|----------------|
| GET | Yes | Yes | Retrieve a resource or collection. Never a side effect. |
| HEAD | Yes | Yes | Same as GET but no body — used for existence checks and cache validation. |
| POST | No | No | Submit data to be processed; creates a new resource or triggers an action. |
| PUT | No | Yes | Replace the entire resource with the provided representation. |
| PATCH | No | No* | Partially update a resource. Not idempotent unless carefully designed. |
| DELETE | No | Yes | Remove the resource. Deleting something twice leaves it deleted. |

*PATCH can be designed to be idempotent (e.g., "set field X to value Y") but is not guaranteed to be idempotent by specification. A PATCH that says "increment count by 1" is not idempotent. Because the spec makes no guarantee, clients and retry logic cannot assume idempotency.

### Why Safe Matters Beyond Ethics

When a browser encounters a link, it may speculatively prefetch it. When a CDN sees a GET, it may cache the response and serve it to the next thousand clients without ever hitting your server. When a developer pastes a URL into Slack, Slack's link preview bot fetches it.

If your GET endpoint has a side effect — say, `GET /emails/123/mark-as-read` — all of those automated systems are triggering your side effect. You've broken the safety contract. The fix is: side effects belong on POST, PUT, PATCH, or DELETE. If marking an email read is a meaningful state change, it belongs on `POST /emails/123/read` or `PATCH /emails/123` with `{"read": true}`.

### Why Idempotent Matters for Retries

Consider an order creation endpoint. The client sends `POST /orders` with a $500 charge. The network times out. The client doesn't know if the order was created. What happens next?

- If the endpoint is not idempotent (which POST is not), retrying creates a second $500 order. The customer is charged twice.
- This is why payment systems, at minimum, layer an idempotency key mechanism on top of POST (covered in rung 7). For now, the lesson is: the non-idempotent nature of POST is not a bug — it's the correct behavior for creation — but it means you need a strategy for handling retries.

For PUT, the calculation is different. `PUT /orders/123` with a full order body: if it arrives twice, the second write simply overwrites the first with the same data. The result is the same. Retry logic can safely resend.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: POST /orders ($500 charge)
    Note over C,S: Network times out
    C->>S: Retry, POST /orders ($500 charge)
    S-->>C: 201 Created, second order
    Note over C: Customer charged twice

    C->>S: PUT /orders/123, full body
    Note over C,S: Network times out
    C->>S: Retry, PUT /orders/123, full body
    S-->>C: 200 OK, same state
    Note over C: Safe to retry
```

*POST retries can double-charge; PUT retries overwrite the same data and land on the same state either way.*

### Choosing the Right Method

A heuristic: ask what the HTTP method says about your operation.

- **Fetching data?** GET.
- **Creating a new resource where the server assigns the ID?** POST to the collection: `POST /orders`. The response should include a Location header pointing to the newly created resource.
- **Creating or replacing a resource where the client knows or controls the ID?** PUT to the specific resource: `PUT /orders/123`.
- **Replacing an entire resource in full?** PUT. You send every field; fields you omit get erased or set to defaults.
- **Changing one or a few fields without touching the rest?** PATCH.
- **Removing a resource?** DELETE.

The most common mistake is using POST for everything because "it's the one that sends a body." That discards the entire behavioral contract the spec provides. If an operation is idempotent and you use POST, you've told every retry system in the world it's unsafe to retry — even though it actually is. Use the right method.

```mermaid
flowchart TD
    A{"Read or write?"} -->|Read| GET["GET (or HEAD)"]
    A -->|Write| B{"Creating, updating,<br/>or removing?"}
    B -->|Removing| DELETE["DELETE"]
    B -->|"Creating, server assigns ID"| POST["POST to the collection"]
    B -->|"Creating or replacing,<br/>client controls ID"| PUT["PUT to the resource"]
    B -->|"Updating some fields only"| PATCH["PATCH"]
```

*The method falls out of two questions: read or write, and if write, whose ID is it and how much of the resource changes.*

---

### Status Codes: Speaking the Protocol's Language

Status codes are three-digit integers grouped by their leading digit:

- **1xx** — Informational (rarely seen in REST APIs; `100 Continue` is the only common one)
- **2xx** — Success
- **3xx** — Redirection
- **4xx** — Client error (the client sent something wrong)
- **5xx** — Server error (the server failed to fulfill a valid request)

The grouping matters independently of the specific code. A client that doesn't recognize `418 I'm a Teapot` can still treat it as a 4xx and know the request was bad. This is called the "generic code" fallback and you should design around it: never invent a code in the wrong family.

#### The 2xx Family: Success Isn't One Thing

**200 OK** — The generic success. Used when you're returning a body with the result. GET responses, successful PATCH responses, and successful PUT responses all use 200.

**201 Created** — A new resource was created. Use this on POST (and sometimes PUT) when creation occurred. You must include a `Location` header pointing to the new resource's URL. Many clients and frameworks rely on Location to know where the new thing lives.

```
HTTP/1.1 201 Created
Location: /orders/9f3a2c1d
Content-Type: application/json

{ "id": "9f3a2c1d", "status": "pending", ... }
```

**204 No Content** — Success, but there is no body to return. Use this for DELETE (you deleted it, there's nothing to send back) and sometimes for PUT/PATCH when the client already has all the information it needs. Do not return a body with 204 — the spec forbids it and some clients will error.

**202 Accepted** — The request was received and will be processed asynchronously. Used for long-running operations. The response body or a Location header should point to a status resource the client can poll.

```mermaid
flowchart TD
    A{"Processed asynchronously?"} -->|Yes| ACC["202 Accepted<br/>+ status URL to poll"]
    A -->|No| B{"New resource created?"}
    B -->|Yes| C["201 Created<br/>+ Location header"]
    B -->|No| D{"Body to return?"}
    D -->|Yes| E["200 OK"]
    D -->|No| F["204 No Content"]
```

*Four success codes, one question each: is it async, did you create something, and is there a body to send back.*

#### The 4xx Family: Client Errors, Precisely Named

This is where most of the nuance lives, because most bugs in REST APIs involve using the wrong 4xx code.

**400 Bad Request** — The request is malformed: missing required field, wrong type, unparseable JSON. This is the generic "you sent something broken" code. Use it when you can't even begin to interpret the request.

**401 Unauthorized** — Despite the name, this means *unauthenticated*. The client has not provided credentials, or the credentials are invalid/expired. The implication is: please authenticate and try again. The response should include a `WWW-Authenticate` header telling the client how to authenticate.

**403 Forbidden** — The client is authenticated but is not allowed to perform this action. The distinction from 401 is crucial: 401 says "I don't know who you are," 403 says "I know exactly who you are and you're not allowed." Retrying with better credentials won't help (unless the user's permissions change). This is an authorization failure, not an authentication failure.

**404 Not Found** — The resource does not exist at this URI. Importantly, this says nothing about *why* — the resource might have never existed, might have been deleted, or might exist but you're choosing to hide it (for security reasons, hiding a 403 as a 404 is sometimes correct). Use this for path parameters that don't match any record.

**405 Method Not Allowed** — The resource exists but doesn't support this HTTP method. For example, `DELETE /orders` (you can delete an individual order, but not the whole collection). The response must include an `Allow` header listing the methods that are permitted.

**409 Conflict** — The request conflicts with the current state of the resource. Classic uses: trying to create a resource that already exists (duplicate), trying to transition a state machine to an invalid state (canceling an already-delivered order), or optimistic concurrency conflicts. The body should explain what the conflict is.

**410 Gone** — Like 404 but permanent and definitive. Use this if you know the resource existed and was intentionally deleted and will never return. Useful for clients and search engines to stop indexing the URL.

**415 Unsupported Media Type** — The client sent a Content-Type the server doesn't support. For example, sending XML to an endpoint that only accepts JSON.

**422 Unprocessable Entity** (or Unprocessable Content in newer HTTP specs) — The request is syntactically valid (parseable JSON, correct Content-Type) but semantically invalid. A business rule or validation constraint failed: the end date is before the start date, the quantity is negative, the email doesn't match the regex. This is the "your JSON parsed fine, but the data inside it is wrong" code. 400 vs 422 is a judgment call: the most important thing is consistency within your API.

**429 Too Many Requests** — Rate limited. Include a `Retry-After` header (either a delay in seconds or an HTTP date) so the client knows when to try again.

#### The 5xx Family: Server Errors

**500 Internal Server Error** — Something unexpected went wrong on the server. The client did nothing wrong; this is your fault. Use as a catch-all for unhandled exceptions. The response body should not leak stack traces or internal paths.

**502 Bad Gateway / 503 Service Unavailable / 504 Gateway Timeout** — These typically come from infrastructure (load balancers, proxies) rather than your application code. They signal that your upstream is down or overloaded. Clients should treat these as retriable.

#### The Capital Sin: 200 With an Error Body

```json
HTTP/1.1 200 OK
{ "success": false, "error": "User not found" }
```

This pattern is everywhere and it is always wrong. The entire retry/caching/monitoring ecosystem reads the status code, not your body. Datadog will mark this request as successful. Your load balancer health check will pass. Your CDN may cache the "error." The client's SDK retry logic will not retry it. GraphQL uses this pattern for historical reasons and pays for it with extra complexity everywhere. REST has no such excuse.

**Rule:** If something went wrong, the status code must be 4xx or 5xx. No exceptions.

---

### The Location Header on Creation

When you create a resource via POST, the response must include a `Location` header pointing to the canonical URL of the new resource. This is not optional — it's the mechanism by which the client discovers where the new thing lives.

```
HTTP/1.1 201 Created
Location: https://api.example.com/v1/orders/9f3a2c1d
Content-Type: application/json
```

Some APIs skip this and put the URL in the body. That works in practice but breaks convention: HTTP-aware tools (like curl's `--location` flag) know how to follow Location headers. Some clients parse them automatically. Including both (Location header plus URL in the body) is perfectly fine and generous.

---

## The Workflow (Copy This)

Use this procedure whenever you're designing an endpoint or reviewing one:

1. **Name the operation in plain English.** "The client wants to change the shipping address on an existing order." Don't reach for a method yet.

2. **Identify the resource.** What noun is being acted on? `/orders/{id}`. Is it the resource itself or a sub-resource? In this case, the shipping address is a field on the order, so the resource is still `/orders/{id}`.

3. **Ask: does this operation read or write?** Read → GET (or HEAD). Write → proceed to step 4.

4. **Ask: does this operation replace the whole resource or just part of it?** Replace entirely → PUT. Change some fields → PATCH. Create new → POST. Remove → DELETE.

5. **Ask: is this operation idempotent in practice?** If it's PUT or DELETE, yes. If it's PATCH, think carefully: is your patch instruction "set field to value" (idempotent) or "apply a delta" (not idempotent)? If you need PATCH to be safe to retry, design the instruction to be absolute, not relative.

6. **Choose the success status code.** Did you create something new? 201 + Location. Is there something meaningful to return? 200. Is there nothing to return? 204.

7. **Enumerate failure modes and assign codes.** For each thing that can go wrong: is it the client's fault or the server's? Client → 4xx. Which 4xx captures it most precisely? Write these down.

8. **Check: does any error case return a 200?** If yes, fix it.

9. **Check: does your choice of method match the safety/idempotency contract?** If you marked something idempotent but used POST, reconsider.

---

## Produce the Artifact

Here is a decision table for a `POST /orders` → `/orders/{id}` resource lifecycle. Fill in a table like this for every resource you design.

```
Resource: Order
Base path: /orders
Sub-resource: /orders/{id}
```

| Operation | Method | Path | Success Code | Notes on Success | Safe | Idempotent |
|-----------|--------|------|--------------|-----------------|------|------------|
| Create order | POST | /orders | 201 Created | Body: new order; Location: /orders/{id} | No | No |
| List orders | GET | /orders | 200 OK | Body: array + pagination metadata | Yes | Yes |
| Get one order | GET | /orders/{id} | 200 OK | Body: full order representation | Yes | Yes |
| Replace order | PUT | /orders/{id} | 200 OK | Body: updated order (full representation) | No | Yes |
| Partial update | PATCH | /orders/{id} | 200 OK | Body: updated order | No | Depends |
| Delete order | DELETE | /orders/{id} | 204 No Content | No body | No | Yes |

**Failure cases — same resource:**

| Scenario | Method | Status | Why This Code |
|----------|--------|--------|----------------|
| Order ID does not exist | GET/PUT/PATCH/DELETE | 404 Not Found | Resource absent at this URI |
| JSON body is malformed | POST/PUT/PATCH | 400 Bad Request | Request unparseable, can't proceed |
| Quantity field is -5 | POST/PUT/PATCH | 422 Unprocessable Entity | Parseable but semantically invalid |
| Order number already taken | POST | 409 Conflict | State conflict: duplicate unique key |
| Canceling a delivered order | PATCH | 409 Conflict | Invalid state machine transition |
| No auth token provided | any | 401 Unauthorized | Identity unknown; prompt authentication |
| Token valid but wrong role | any | 403 Forbidden | Identity known; access denied |

**Fill this in for your own resource now.** Pick any domain you're working in — users, products, invoices, bookings — and produce both tables from scratch. The artifact is your decision tables, annotated with your reasoning for each status code choice.

---

## Pitfalls

### Pitfall 1: Using POST for Everything

**Mistake:** Every endpoint is `POST /doSomething`, regardless of whether it reads, replaces, or deletes.

**Why it hurts:** Clients can't safely retry. Caches can't cache. The operation's semantics are opaque. You've thrown away the entire protocol contract.

**Fix:** Ask "what is the closest HTTP verb?" for every operation. Most "actions" map to a state change on a resource, which maps to PUT or PATCH. If it genuinely doesn't map to a resource (e.g., "send invoice"), use POST to a noun: `POST /invoices/{id}/send-actions` or `POST /invoices/{id}/deliveries`.

### Pitfall 2: Returning 200 for Errors

**Mistake:** `{"status": "error", "message": "not found"}` with HTTP 200.

**Why it hurts:** Every system that reads status codes — monitoring, load balancers, CDNs, SDK retry logic, APM tools — sees a success. Your error is invisible.

**Fix:** The status code *is* the machine-readable signal. Use 4xx/5xx for errors, always. Put the human-readable detail in the body.

### Pitfall 3: Confusing 401 and 403

**Mistake:** Returning 403 when the user isn't logged in, or 401 when the user is logged in but lacks permission.

**Why it hurts:** Clients and security tools use these to decide next steps. A 401 means "go get credentials." A 403 means "these credentials are insufficient for this action." Mixing them breaks auth flows.

**Fix:** Ask "does the server know who this user is?" No credentials or invalid credentials → 401. Valid credentials, insufficient permissions → 403.

### Pitfall 4: DELETE Returns 404 After the First Call

**Mistake:** `DELETE /orders/123` succeeds the first time, returns 204. On a retry (network glitch), the server returns 404 because the order is now gone.

**Why it hurts:** DELETE is idempotent, meaning the *effect* of repeating it should be the same. If a client retries and gets 404, it may treat that as an error when it shouldn't — the desired end state (order deleted) was achieved.

**Fix:** There are two defensible positions: return 204 for all deletes of a resource that did exist (treating "already deleted" as success), or return 404 only if the resource never existed. Many teams choose the former for simplicity. Be consistent and document your choice.

### Pitfall 5: Omitting the Location Header on 201

**Mistake:** Returning 201 with the new resource in the body but no Location header.

**Why it hurts:** The client has to parse your body to discover the canonical URL, and that parsing logic is now coupling the client to your body shape. HTTP gives you a standard mechanism — use it.

**Fix:** Always include `Location: /resource/{new-id}` when returning 201. Include the new resource in the body too — that's not redundant, it saves a round trip.

### Pitfall 6: Treating PUT as a Patch

**Mistake:** `PUT /orders/123` with a partial body (only the fields you want to change), expecting the other fields to be preserved.

**Why it hurts:** PUT semantically replaces the entire resource. If your server code merges rather than replaces, you've made PUT behave like PATCH — which confuses clients who read the spec. A client that sends a full PUT to reset a resource will find its "reset" gets merged instead.

**Fix:** PUT should accept and require a complete representation. If the client omits a field, that field should be erased or set to its default. For partial updates, use PATCH. If you want the convenience of partial updates via PUT, document the deviation prominently — but consider just using PATCH.

### Pitfall 7: Using 422 for Authentication/Authorization Failures

**Mistake:** Returning 422 with "invalid token" or "permission denied."

**Why it hurts:** 422 means the data is semantically invalid — the business logic rejected the payload. Auth failures are a different category entirely (401/403).

**Fix:** Reserve 422 for data validation failures. Auth failures always get 401 or 403.

### Pitfall 8: Leaking Internal Errors in 500 Bodies

**Mistake:** Returning stack traces, database error messages, or file paths in 500 responses.

**Why it hurts:** This is an information disclosure vulnerability. Attackers use stack traces to fingerprint your stack and find exploit paths.

**Fix:** Log the full error internally (with a correlation ID). Return a sanitized body: `{"error": "internal_error", "trace_id": "abc123"}`. The trace ID lets support correlate the incident without exposing internals.

---

## Terms Used

**Safe method** — An HTTP method that is defined to have no observable side effects on the server. The client (and intermediaries) may initiate it without user action. GET and HEAD are safe.

**Idempotent method** — An HTTP method where making the same request multiple times has the same effect as making it once. PUT, DELETE, GET, and HEAD are idempotent. POST is not. PATCH is not guaranteed to be.

**201 Created** — HTTP status code indicating a new resource was successfully created. Must be accompanied by a Location header.

**204 No Content** — HTTP status code indicating success with no response body. Used for DELETE and sometimes PUT/PATCH.

**400 Bad Request** — Client sent a malformed or unparseable request.

**401 Unauthorized** — The client is not authenticated. Despite the name, this is an authentication failure.

**403 Forbidden** — The client is authenticated but lacks permission. An authorization failure.

**404 Not Found** — No resource exists at the requested URI.

**409 Conflict** — The request conflicts with the current state of the resource (duplicate, invalid state transition).

**422 Unprocessable Entity** — The request is syntactically valid but semantically invalid (business rule or validation failure).

**Location header** — An HTTP response header that provides the URL of a newly created or redirected resource. Required with 201.

**WWW-Authenticate header** — An HTTP response header accompanying a 401 that tells the client what authentication scheme is required.

**RFC 9110** — The current HTTP semantics specification (published 2022), which defines method properties and status code meanings.

**Generic code fallback** — The behavior of an HTTP client that encounters an unrecognized status code: treat it as the generic code for its class (e.g., treat 418 as a 400).

---

## Going Deeper

**RFC 9110** (HTTP Semantics) is surprisingly readable for a standards document — skim sections 9 (methods) and 15 (status codes) to see the authoritative definitions.

**PATCH semantics** open up into a design question: what format do you use to describe a partial update? JSON Merge Patch (RFC 7396) is simple but can't express "delete this field." JSON Patch (RFC 6902) is precise but verbose. Rung 7 covers this in detail alongside idempotency keys for non-idempotent POST operations.

**Representations and Content Negotiation** (rung 4) is the natural next step: now that you know which method and code to use, rung 4 covers what goes in the body and how clients negotiate the format they want. The same principle applies — respect the HTTP contract for Accept and Content-Type headers, and you get format negotiation for free.
