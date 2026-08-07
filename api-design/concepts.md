# API Design — Concepts

**The route up.** This guide climbs in one direction: from the envelope on the wire, to the contract of a single service, to surviving retries and time, to choosing a shape and a delivery model, and finally to governing and composing many services. Each rung exists because the previous rung's design breaks under a new kind of pressure. Work the **Handle** at each level before climbing — the handle is the smallest thing you can actually build that proves you hold the rung.

```mermaid
flowchart TD
    subgraph B1["Band 1 — the contract of one service"]
        L1["L01 · HTTP verb explorer<br/>method, URL, headers, body, status"]
        L2["L02 · CRUD routes and validation<br/>one resource, every code correct"]
        L3["L03 · Resource modeling and pagination<br/>a coherent graph that survives live data"]
    end
    subgraph B2["Band 2 — surviving reality"]
        L4["L04 · Idempotency keys<br/>the retry problem"]
        L5["L05 · API versioning<br/>the time problem"]
    end
    subgraph B3["Band 3 — shape and delivery"]
        L6["L06 · Protocol tradeoffs<br/>REST vs gRPC vs GraphQL"]
        L7["L07 · Batch and long-running ops<br/>many outcomes, slow work"]
        L8["L08 · Realtime delivery<br/>who initiates, and rate limits"]
    end
    subgraph B4["Band 4 — platform"]
        L9["L09 · API gateway<br/>enforce the rules once"]
        L10["L10 · GraphQL federation<br/>compose many owners"]
    end
    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7 --> L8 --> L9 --> L10
```

---

## 1. [HTTP verb explorer](./lessons/L01-http-verb-explorer.md)

**Cluster: the request and response envelope, and the meaning carried by method, status code, and headers.**

Everything else in this guide is a convention layered on two text messages. The request carries a **method** (the semantics of the operation), a **URL** (what it applies to), **headers** (metadata — the content type you are sending, the type you will accept), and an optional **body**. The response carries a **status code** in one of five families, **headers**, and a body that is sometimes deliberately empty. The five verbs you use constantly divide cleanly: `GET` is safe and cacheable with no body, `POST` creates or commands and is not idempotent, `PUT` fully replaces, `PATCH` merges a partial change, `DELETE` removes.

The distinctions that matter are the ones you can *see on the wire*. A create returns `201` with a `Location` header naming the new resource, not a `200` with an id buried in the body. A delete returns `204` and no body, because the resource is gone. A miss returns `404` with a structured error envelope — a standard problem shape with `type`, `title`, `status`, `detail` — not silence. Headers carry out-of-band information the body should not, such as a total count alongside a list. And `PATCH` with only a `name` leaves the other fields intact while `PUT` with only a `name` nulls them out: same-looking call, different contract.

This lesson is placed first because the rest of the ladder is a sequence of decisions about *which* code, *which* header, and *which* verb — and you cannot make those decisions if the envelope is still opaque.

**Handle:** Stand up one in-memory resource with all five verbs. For each call, write down the status code you *expect* before you fire it, then open the Network panel and check. Specifically prove three things to yourself: the `Location` header appears on the create, a follow-up read after a delete returns `404` with a JSON error body, and `PATCH` with one field preserves the field you omitted while `PUT` with the same body does not.

---

## 2. [CRUD routes & input validation](./lessons/L02-crud-todos.md)

**Cluster: one resource, four operations, correct codes on every path — and a validated boundary so handlers only see clean data.**

Level 1 taught you to *read* the envelope. This level makes you *emit* it correctly under your own hand. The framework will not infer your intent: a status code other than the default has to be set explicitly, which is why `201`, `204`, and every 4xx are things you actively choose. Returning `200` on a create is wrong in a specific, checkable way — the caller cannot tell whether anything was created.

The second half is the split between the three places data arrives, which is the most common beginner confusion: a **route param** identifies *which* resource, a **query param** filters or paginates *a collection*, and a **body** carries the payload for creates and updates. Keeping them in their roles is what makes an API predictable before anyone reads its docs.

The third half — and it is a full half — is **validation at the boundary**. A schema parse at the edge either hands the handler a fully-typed, guaranteed-valid value or hands you a structured failure you can return as a `400` with the specific issues listed. One parse replaces a forest of `if` statements and gives you the types for free. Without it, bad input becomes a runtime crash surfaced as an opaque `500`, which is the difference between an API a client can debug against and one they can only guess at.

**Handle:** Build a single resource with create, list, read, partial-update, and delete. Make every failure path explicit: a malformed body returns `400` with the parse issues, a missing id returns `404` with the same envelope shape as every other error, and the delete of a nonexistent id returns `404` rather than pretending to succeed. Add a boolean filter as a query param on the list route and validate it. Then check your log against a status-code table and confirm each operation lands on the right code.

---

## 3. [Resource modeling & pagination](./lessons/L03-resource-modeling.md)

**Cluster: how resources relate, how errors are shaped uniformly, and how you page through data that is changing underneath you.**

One correct resource does not make an API. This rung is where a *collection of* resources becomes coherent. The relationship question — flat (`/posts?userId=3`) or nested (`/users/3/posts`) — gets a rule instead of a preference: nest when the child route only makes sense under the parent and the parent id is enough to scope the query; go flat when clients need the child list independent of any one parent. The error question gets a rule too: the status code tells the client the *class* of problem, the envelope tells it the *details*, and every 4xx and 5xx returns the same envelope so clients parse one branch rather than switching on message strings.

Then pagination, which is where the lesson earns its place in the ladder. **Offset** pagination is `LIMIT n OFFSET k` plus a count query — trivial to write, and it silently corrupts. Insert a row while a client is between pages and every subsequent row shifts by one: the client skips a row or sees a duplicate. **Cursor** (keyset) pagination replaces arithmetic position with a value in the data — an opaque pointer to the last row seen, turned into a `WHERE (created_at, id) < cursor` filter. No concurrent insert can skip or double a row, because position is defined by the data rather than by a count. The cost is real: no random jump to page 5, and a slightly harder implementation. The tradeoff is: offset for small or static sets, cursor for anything live.

Two smaller ideas ride along, and both are about not leaking your schema. **Field selection** lets a client ask for three of your eight columns — validated against an allowlist before it becomes a dynamic column list, because user input near a query builder is exactly where injection lives. **Content negotiation** lets one URL serve multiple formats by inspecting the accept header, keeping format out of the path.

**Handle:** Model three related resources against a real database. Expose one nested route and one flat route over the same relationship and write a sentence justifying each choice. Then build one list endpoint that supports *both* pagination strategies behind a switch, with limit clamped, sort validated, and fields checked against an allowlist. Prove the ghost row: paginate to page 2 in offset mode, insert a row, and watch a row you already saw reappear — then repeat the same experiment in cursor mode and watch it not happen.

---

## 4. [Idempotency keys](./lessons/L04-idempotency-keys.md)

**Cluster: making an operation exactly-once when the method is not idempotent and the network is not reliable.**

Everything so far assumed each request arrives once. It does not. The precise failure is narrow and unavoidable: the request **succeeds on the server** and the **response is lost** — a dropped connection, a timeout. The client now cannot distinguish success from failure, and a sensible client retries. `GET`, `PUT`, and `DELETE` shrug this off by construction; `POST` means "do something new," so a retry means a duplicate charge, a duplicate order, a double send.

The fix makes the *operation* idempotent even though the method is not. The client generates a unique key per logical operation and resends the **same** key on every retry. The server keys a store on it: first time, do the work and persist `key → result`; every time after, return the stored result verbatim and do no new work. The proof is a single number — double-fire one $50 charge with one key and the ledger reads total 50, count 1, not 100.

The store being an in-process map is a teaching choice for isolation. In production it is Redis with a TTL, or a table with a uniqueness constraint on the key. The contract does not change: same key in, same result out, work done exactly once. This belongs directly after resource modeling because it is the first lesson where the *client's* behavior, not your handler, is part of the design — and it is the pattern L07's batch retry story leans on.

**Handle:** Build a create-style endpoint that takes a client-supplied key alongside its payload, and back it with a ledger you can inspect. Fire two concurrent requests with the same key and make the response tell you which one did the work and which one replayed. Then check the ledger total. Change the store from a map to Redis or a table with a unique constraint and confirm the endpoint's contract did not move.

---

## 5. [API versioning](./lessons/L05-api-versioning.md)

**Cluster: evolving a shipped contract when you cannot update every client at once.**

L04 handled the failure that happens in seconds. This one handles the failure that happens over months. The moment you rename, split, or remove a field, every client reading that field breaks — and you cannot push a fix to all of them simultaneously, because some are mobile apps in an app-store review queue and some belong to teams you do not control. So the old shape stays alive behind a **version boundary** while new clients move to the new one.

There are three ways to express that boundary, and they trade the same currency differently:

```mermaid
flowchart TD
    START["A field must change<br/>shape in a shipped response"] --> Q1{"Where should the<br/>version boundary live?"}
    Q1 -->|"In the path"| URL["URL prefix: /v1/users<br/>unambiguous, trivial to route and log<br/>cost: the URL now names a representation"]
    Q1 -->|"In a request header"| HDR["Version header<br/>URLs stay stable<br/>cost: every client must set it,<br/>proxies must inspect headers to route"]
    Q1 -->|"In content negotiation"| CN["Accept: application/vnd.…v2+json<br/>closest to HTTP's original intent<br/>cost: verbose"]
    URL --> TL["Translation layer:<br/>old handlers adapt old inputs to the<br/>canonical model and old outputs from it"]
    HDR --> TL
    CN --> TL
    TL --> ONE["One data store, two shapes —<br/>never a forked database"]
    ONE --> SIG["Signal the runway on every old response:<br/>Deprecation date, Sunset date,<br/>Link to the successor version"]
```

The **translation layer** is the part people skip and regret. Both versions share one canonical store; the old version's handlers adapt inbound old-shaped payloads into the canonical model and adapt canonical records back out into the old shape. Forking storage per version is how you end up with two divergent products.

The **deprecation signal** is what turns "we'll remove it someday" into something a client can automate against: a deprecation date, a sunset date after which the endpoint stops responding, and a machine-readable link to the replacement. A client can parse the sunset date and alert its own on-call before the deadline instead of discovering it in an outage.

**Handle:** Take one resource and make a genuinely breaking change to it — split one field into two, or add a field the old shape did not have. Serve both versions live under all three boundary strategies against a single shared store. Attach deprecation, sunset, and successor-link headers to the old version only, and confirm from the response headers that the new version carries none of them. Then write the schema diff in two lines and use it to explain why the old version cannot simply be deleted.

---

## 6. [Protocol choice: REST vs gRPC vs GraphQL](./lessons/L06-protocol-tradeoffs.md)

**Cluster: three answers to "how should two programs talk," and the situations each one actually fits.**

Up to here, HTTP-shaped REST was an assumption. This rung turns it into a decision. The point is not which is best — it is which fits.

**REST** is a style on top of HTTP that uses HTTP's uniform interface on purpose: the URL is identity, the verb is the operation, status codes carry semantics, and every request is self-contained. Because it rides plain HTTP, every cache layer that already exists — browser, CDN, reverse proxy — understands it for free. That is REST's decisive advantage for public APIs. The cost is that the server decides which fields come back, so clients over-fetch, and related data takes extra round-trips.

**gRPC** is contract-first and binary. The schema file is the API; a compiler generates client stubs and server skeletons, so you cannot send a field the schema does not have. Messages serialize to compact binary rather than JSON, and the transport multiplexes many streams over one connection, which is what enables unary, server-streaming, client-streaming, and bidirectional modes. There is no meaningful URL per operation — all calls hit a single path derived from service and method name. The cost is that you cannot casually inspect it from a terminal, and browsers need a proxy layer.

**GraphQL** decouples the data graph from how clients consume it. One endpoint, and the client's query names exactly the fields it needs, so over-fetching disappears. The schema is strongly typed and introspectable at runtime, which is what makes its tooling so good. Two costs: arbitrary nesting invites the N+1 resolver trap (the fix is batching and caching all data-source calls within a request tick), and HTTP-level caching effectively breaks because everything is a POST — you need a normalized client-side cache instead.

That last point generalizes into the sharpest observation in the lesson: **a single-endpoint model always POSTs, which is exactly why it cannot be HTTP-cached.** Protocol choice is largely a choice about who gets to decide the response shape and what you give up in the caching layer to get it.

Finally, **OpenAPI** is REST's machine-readable contract — the analogue of a schema file — and generating types from it gives a REST client compile-time safety without abandoning standard HTTP semantics.

**Handle:** Expose the *same* small catalogue over two surfaces at once: a resource-oriented surface with real verbs and status codes, and a single-endpoint RPC surface that takes a method name and params and always returns HTTP 200 with success or error in the body. Fire the same logical operation against both and log protocol, operation, latency, and response size side by side. Then write down, from your own log, two things: what the RPC envelope costs you at the caching layer, and what the resource surface costs you in round-trips. Serve a machine-readable spec from the resource surface and describe what a generated typed client would buy you.

---

## 7. [Batch endpoints & long-running operations](./lessons/L07-batch-lro.md)

**Cluster: many outcomes in one response, and work that cannot finish inside the request.**

Now that the protocol is a choice, the *shape* of an operation becomes one too. Two shapes break the one-request-one-outcome assumption.

**Batch with partial failure.** Send N items and some succeed while others do not. Three designs exist: all-or-nothing transactional (simple, but you lose five good items over one bad one), first-failure abort (predictable and wasteful), and best-effort (process each item independently, return a result *per item*). Best-effort is usually right, and it needs the status code to describe the *aggregate*: all succeeded, mixed via a multi-status code, all failed. Per-item errors use the same standard problem shape from L01 and L03, so a client machine-reads the failure instead of string-matching a message. And the retry story points straight back at L04: the successful items are already committed, so a client re-submits only the failed ids — which is only safe if those creates carry idempotency keys.

**Long-running operations.** Report generation, transcoding, large exports, inference — work that will not finish inside an HTTP timeout. The pattern separates acceptance from completion: the create returns `202 Accepted` immediately with a job id and a poll URL, having only recorded the job and kicked off async work; a job endpoint reports state moving `pending → running → done | failed` with a progress value and eventually a result or an error; and a well-behaved client backs off rather than hammering. `202` is not an error — it is a deliberate handoff.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant W as Worker
    C->>S: POST /export
    S->>W: enqueue job, start async work
    S-->>C: 202 Accepted, jobId + pollUrl
    Note over C,S: nothing blocks, the request is already over
    C->>S: GET /jobs/:id
    S-->>C: status running, progress 40
    Note over C: back off before asking again
    W->>S: job finished
    C->>S: GET /jobs/:id
    S-->>C: status done, result
    Note over C,S: on failure the same poll returns<br/>status failed with a machine-readable error,<br/>never a timeout
```

The simulated timers and in-process job map are stand-ins. Swap them for a durable queue and a real table and the poll API is unchanged — which is the design's whole point.

**Handle:** Build a batch endpoint that takes a bounded list, validates the envelope before touching any item, then processes each item independently and returns a per-item result with a standard problem shape on failures. Craft an input that mixes successes and failures and confirm the aggregate status code differs from both the all-success and all-failure cases. Then build an async job: return acceptance immediately with a poll URL, drive progress in the background, poll it from a client, and make sure the failure path surfaces a real error rather than a hang. Launch several jobs at once and watch them race.

---

## 8. [Realtime delivery](./lessons/L08-realtime-event-streams.md)

**Cluster: four transports for getting server events to a client, plus the two controls that keep the endpoint alive — rate limiting and a contract gate.**

L07 ended with a client that has to keep asking. This rung is about who initiates, and it is a genuine four-way tradeoff rather than a ranking.

```mermaid
flowchart TD
    Q0{"Who needs to initiate,<br/>and how fresh must it be?"}
    Q0 -->|"Client asks on a timer"| P["Polling<br/>a cursor per client, give me everything after seq N<br/>trivial behind any load balancer<br/>latency bounded by the interval, not by the event"]
    Q0 -->|"Server pushes, one direction"| SSE["Server-Sent Events<br/>a never-ending HTTP response of data: lines<br/>native browser client, passes most firewalls<br/>replays missed events on reconnect via last-event id"]
    Q0 -->|"Both sides speak often"| WS["WebSockets<br/>protocol upgrade to a framed full-duplex channel<br/>lowest per-message overhead<br/>cost: proxies and load balancers need explicit config"]
    Q0 -->|"Another system, across the internet"| WH["Webhooks<br/>server POSTs outbound to a registered URL<br/>cost: needs retries with backoff<br/>and signature verification to be trustworthy"]
    P --> RL["Every transport sits behind a rate limiter"]
    SSE --> RL
    WS --> RL
    WH --> RL
    RL --> TB["Token bucket: N tokens, refilled at N per second<br/>empty bucket returns 429 with Retry-After<br/>burst-friendly by construction<br/>share it across instances by moving it to Redis"]
```

The **token bucket** is worth understanding precisely, because it is why the limiter feels fair: a rigid per-second window punishes a client that was idle and then needs a burst, while a bucket that refills continuously lets that client spend accumulated tokens at once and still bounds sustained throughput.

The second control is the one that outlives everything else in this guide: the **contract gate**. An API contract is a promise to every consumer, and it can only change under one rule — be liberal in what you accept, be conservative in what you remove. Removing a field, renaming one, narrowing a type, and adding a *required* field are all breaking, because consumers crash on what is missing or fail to validate what changed. Adding an *optional* field and widening a type are safe, because consumers ignore unknown keys and existing values still validate. Snapshot the schema, diff it in CI, and fail the build on any breaking rule. That is the mechanism behind L05's whole story: versioning is what you do when the gate legitimately has to be crossed.

**Handle:** Publish a stream of events from a server into a small ring buffer and consume the same stream two ways at once — a cursor-based poll loop and a streaming push connection — with both logs on screen. Fire a manual event and watch the latency gap directly. Put a token bucket in front of both endpoints and hammer one until you see the rejection status and its retry header. Then serve your event schema from an endpoint, write down five candidate changes to it, and for each one decide whether a CI gate should pass or fail — and say why in one sentence.

---

## 9. [API gateway platform](./lessons/L09-api-gateway-platform.md)

**Cluster: enforcing auth, identity, quotas, and style rules once at a single door instead of in every service.**

Every control so far lived inside one service. Multiply that by an organization and the controls drift: one service uses mixed-case paths, another never sends a caller identity, a third re-implements quotas slightly differently. A **gateway** is a reverse proxy that every request passes through first, so upstreams only ever see pre-vetted, pre-stamped requests and never implement cross-cutting concerns themselves.

```mermaid
flowchart TD
    REQ["Incoming request"] --> LINT["Style-guide lint pipeline<br/>rules run in order"]
    LINT --> R1{"Caller identity<br/>header present?"}
    R1 -->|"No"| V422["422 with the full violation list,<br/>each entry naming its rule id<br/>and a human-readable detail"]
    R1 -->|"Yes"| R2{"Mutating method declares<br/>a JSON content type?"}
    R2 -->|"No"| V422
    R2 -->|"Yes"| R3{"Path segments<br/>all lowercase?"}
    R3 -->|"No"| V422
    R3 -->|"Yes"| QUOTA["Sliding-window quota check"]
    QUOTA --> ZS["Sorted set keyed by client:<br/>prune below the window start,<br/>add a timestamped entry, count the set —<br/>pipelined into one round trip"]
    ZS --> OVER{"Over the limit?"}
    OVER -->|"Yes"| V429["429 with Retry-After"]
    OVER -->|"No"| FWD["Forward to the chosen upstream,<br/>stamp remaining-quota and client headers<br/>on the way back"]
    ZS -.->|"quota store unreachable"| OPEN["Fail open: quota allows,<br/>linting still enforces,<br/>health endpoint reports the degradation"]
    OPEN --> FWD
    FWD --> AUDIT["Append to the audit log:<br/>client, upstream, status,<br/>violations, quota remaining"]
    V422 --> AUDIT
    V429 --> AUDIT
```

Three ideas here are the actual content. First, **fail fast with structure**: a lint violation returns a code that names the class of problem plus a list of exactly which rules were broken, so the caller fixes it without a support ticket — and the rulebook itself is fetchable, so a caller can learn the rules before sending anything. Second, **sliding window beats fixed window**: a fixed counter that resets at a sharp boundary lets a client fire a full quota just before the reset and another immediately after, sneaking double the intended rate across the seam; looking back exactly one window per request removes the seam entirely. Third, **degrade on purpose**: when the quota store is unreachable, the gateway keeps serving with quota checks failing open while linting continues, and it says so on its health endpoint rather than pretending.

The supporting surface is what makes it a *platform* rather than a proxy: a registry endpoint publishing the rules, a quota-inspection endpoint that does not consume a slot, an audit log of every decision, a dry-run linter so callers can test a request without routing it, and a health endpoint a load balancer can use to pull an instance from rotation.

**Handle:** Put a gateway in front of two stub upstreams. Enforce three ordered style rules and return a structured rejection listing every violation, not just the first. Add a sliding-window quota keyed by caller and flood it with more concurrent requests than the limit — confirm from the audit log that the first batch succeeds and the remainder are rejected with a retry header. Expose the rulebook, a non-consuming quota inspector, and a health endpoint. Then kill the quota store and confirm the gateway still lints, still serves, and still tells you it is degraded.

---

## 10. [GraphQL Federation](./lessons/L10-federated-graph.md)

**Cluster: composing independently-owned services into one schema clients query as if it were a monolith.**

The gateway solved governance but left the client doing composition — it still has to know which service holds which piece. Federation is the last rung because it only makes sense once everything below it holds: independently deployed services (L09), a protocol whose schema is the contract (L06), and a hard rule about breaking changes (L08) enforced in CI.

Each service publishes a **partial schema** describing the types it owns and how it extends types it does not. The mechanism is a protocol, not a shared database. A subgraph marks its identifying field with a key directive, which declares: *give me this key and I will resolve any field of this type*. A subgraph that references a type it does not own marks that field external — "I point at this, I do not own it" — and the gateway resolves it by calling the owning subgraph with entity representations carrying the type name and the key. The client never sees any of this; it asked for a nested field and got one.

At query time the gateway builds a **query plan**: a dependency-ordered graph of subgraph fetches. Independent fetches run in parallel; a fetch that needs a key from an earlier result is sequenced behind it; and a subgraph is **pruned entirely** when the selection set never touches its fields — ask for users and their products and the reviews service is never called at all. The fragments come back as JSON and get merged into one response tree matching the client's selection set.

Before any of that runs, **composition** happens at build time: the router reads each subgraph's schema, validates that key types agree across services, checks for conflicts, and produces the composed supergraph. That build-time artifact is precisely why a schema registry and schema checks in CI are the deployment gate — you catch a breaking change before it reaches the gateway, not after.

And the reason to accept all this machinery is **ownership**: each subgraph deploys independently, without coordinating with the others. Federation is the contract that makes that independence safe.

**Handle:** Stand up three small services that each own their own types, where two of them reference a type owned by a third. Mark the identifying fields and the external references. Then write four queries that exercise different resolution paths — a full traversal touching every service, one that deliberately never selects fields from one of them, and two single-entity lookups by key. For each, predict the fetch sequence *before* you run it, then log the actual fetches and compare. Confirm the unused service is never called. Finally, describe what composition would have rejected at build time if two services disagreed about a key.

---

## Where to go from here

- [Rubric](./rubric.md) — score yourself rung by rung, including the honest signal for being stuck between two levels.
- [Tools](./tools.md) — the servers, validators, clients, and inspection tools these lessons use.
- [Debugging](./debug.md) — what to do when a route, a header, or a stream is not behaving.
- [High-level lesson](./high-level-lesson.md) — the whole subject in one pass.
