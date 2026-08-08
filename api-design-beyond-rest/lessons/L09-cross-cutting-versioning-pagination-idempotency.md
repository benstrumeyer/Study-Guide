# L09 — Cross-Cutting Contract Concerns: Versioning, Pagination, Idempotency

> **Every API building has the same three systems inside it**: whether the facade is GraphQL, gRPC, or tRPC, the plumbing of versioning, the wiring of pagination, and the HVAC of idempotency must still be designed — only the finish work differs.

**Tier:** Expert  ·  **Lesson handle:** A one-page, three-column spec (GraphQL | gRPC | tRPC) for one write operation and one paginated read — covering breaking/non-breaking evolution rules, pagination shape, and a single idempotency-key design that holds across all three transports.

---

## Intuition

Imagine you are a building inspector who reviews architecture drawings for a living. You have seen office towers, warehouses, and residential lofts. The exteriors could not be more different — glass curtain walls, exposed brick, concrete panels — but when you flip to the mechanical drawings you find the same three systems every single time: plumbing (water in, waste out), electrical wiring (power distribution and circuit protection), and HVAC (conditioned air moving through the structure). The names the architects use for each system differ slightly by country, the routing changes to match the floor plan, and the finish materials vary enormously. But the *obligation* is identical: a building without working plumbing is unlivable, a building without circuit protection burns down, and a building without HVAC is inhabitable only by the very determined.

API contracts have exactly the same cross-cutting obligations:

- **Versioning / evolution** is the plumbing. It manages the flow of change so that old clients keep working while the system grows. Without it you create backpressure that cracks the pipes — callers break silently, or you freeze the schema in amber.
- **Pagination** is the wiring. It distributes the load of large result sets to consumers who can only handle a circuit's worth at a time. Without it you overload the breaker — enormous payloads time out, or you serve unbounded queries to an adversarial client.
- **Idempotency** is the HVAC. It recirculates uncertainty: when a write request disappears into the network and you do not know if it landed, idempotency lets you resend safely without overheating the system with duplicate side effects. Without it you get a second charge on the credit card, a second order in the warehouse, a second email to the customer.

What makes Rung 9 expert work is recognizing that these three systems are *paradigm-independent*. Changing from REST to GraphQL does not remove your obligation to think about pagination. Choosing gRPC does not mean you get idempotency for free. Adopting tRPC does not solve your versioning problem. The transport changes the syntax you reach for; the obligation is structural.

The lesson that follows unpacks each system in depth across all three paradigms, then shows you how to design once and express the result in all three.

---

## What's actually happening

### Versioning and evolution

The professional definition of a breaking change is precise and worth internalizing: **a change is breaking if it forces any existing caller to modify their code or deployment to continue functioning correctly.** Everything else is non-breaking, also called additive.

This definition is tighter than most developers carry in their heads. Adding a new field is always non-breaking — callers who do not ask for it do not receive it, or receive it and ignore it. Removing a field, renaming a field, changing a field's type, making a nullable field non-null, changing the semantics of an existing value without changing its name — all of these are breaking. The subtlety is that *changing semantics without changing the name* is breaking even though no tooling will catch it: if a field called `price` previously returned the pre-tax amount and you change it to return post-tax, every client that did its own tax calculation is now wrong.

The three paradigms handle the mechanics of evolution quite differently.

**GraphQL evolves additively through the schema itself.** Because there is a single endpoint and the client specifies exactly which fields it wants, you can add new fields, new types, and new optional arguments to existing queries at any time without breaking anyone. The conventional practice is to mark a field `@deprecated(reason: "Use newField instead")` and give callers a migration window — typically measured in weeks or months depending on client diversity. Only after you can confirm (through usage telemetry) that no production client is requesting the deprecated field do you remove it. There are no URL versions in GraphQL. The idea of `/v2/graphql` is an anti-pattern: it forks your schema, doubles your maintenance surface, and undermines the additive-evolution model that makes GraphQL compelling in the first place. The schema itself is the contract; versioning it with URLs is like printing a new floor plan every time you move a couch.

What GraphQL teams reach for instead of URL versioning is *schema governance*: a process (often a CI lint step) that rejects any proposed schema change that would be breaking under the rules above. This makes evolution deliberate and auditable without forking.

**Protocol Buffers evolve through field number stability.** The protobuf wire format does not encode field names — it encodes field numbers (also called tags). A message on the wire is a sequence of `(tag, value)` pairs. The receiving runtime looks up each tag in the generated code and populates the corresponding field. This means you can rename a field in the `.proto` file without any wire-level impact, as long as the tag number stays the same. Conversely, you must never reuse a tag number for a different field, even after removing the original field. The danger is innocent: a developer deletes `string email = 3;` and later adds `int32 retry_count = 3;`. Any client that encoded `retry_count` will have the value decoded as a string `email` by an old server, and vice versa. The result is silent data corruption.

The correct removal procedure is to mark the field `reserved` and optionally reserve its name as well:

```protobuf
message UserProfile {
  reserved 3;
  reserved "email";
  string display_name = 1;
  string phone = 2;
  int32 retry_count = 4;  // starts at 4, skipping 3
}
```

This causes the protobuf compiler to emit an error if anyone tries to reuse that tag or name. Forward compatibility is handled automatically: when a newer client sends a field the old server has never seen, the old server stores it as unknown fields and passes it through. This "unknown fields" preservation behavior is what makes adding a new field non-breaking in both directions.

URL versioning in gRPC takes the form of the package name in the `.proto` file: `package myservice.v1;` and `package myservice.v2;` can coexist in the same server binary, letting you evolve aggressively in `v2` without disturbing `v1` clients. This is a legitimate use of versioning for large, disruptive changes rather than the incremental tag-safe evolution described above.

**tRPC surfaces breaking changes as compile-time type errors.** The entire premise of tRPC is that the server and the client share a TypeScript build. The router on the server exposes inferred types; the client imports those types directly. If you rename a procedure, change an input's required fields, or alter a return type, the TypeScript compiler refuses to build. This is the strictest evolution model of the three: no runtime surprises, no deprecated-field grace periods, no silent wire corruption. The tradeoff is the constraint it implies — the shared build requirement means this model works beautifully inside a monorepo with a single, coordinated deployment, and breaks down badly across organizational boundaries where different teams ship at different cadences.

The practical implication for evolution: in tRPC you cannot quietly deprecate a procedure and wait for callers to migrate on their own schedule, because the callers are in the same build and "migrating" means updating the code in the same PR. For teams that find this constraint acceptable, the type-safety payoff is extraordinary. For teams that need to support external clients on a separate release cycle, tRPC's shared-build model is disqualifying, and the conversation shifts to GraphQL or gRPC.

A useful mental model for all three: think of the evolution constraint as a dial that goes from "loose but flexible" to "tight but safe." GraphQL sits toward loose — additive changes are silent, breaking changes need governance tooling to catch. Protobuf sits in the middle — the tag numbering rules enforce a hard constraint on the most dangerous kind of change (field reuse) while allowing a lot of structural flexibility. tRPC sits at the tightest end — the type system enforces every change mechanically, at the cost of coupling deployment to the build.

---

### Pagination

Every API that returns a collection of records larger than can fit comfortably in a single response faces the same fundamental question: how do you give the caller a window into a sequence they cannot see all at once? The question predates every paradigm on this ladder. The cursor-based answer is paradigm-independent; the syntax is not.

The core insight of cursor-based (also called keyset) pagination is that you do not paginate by *position* (page 3, offset 60) — you paginate by *identity* (give me everything after the record whose stable key is X). Position-based pagination is fragile because the position of a record changes when other records are inserted or deleted. If you ask for page 3 and a record was deleted from page 1 since your last request, page 3 is now different. Keyset pagination is stable: "after this record" means "after this record" regardless of what happened to the records before it. At the cost of not being able to jump to arbitrary pages, you get stable, consistent traversal — which is almost always what production systems actually need.

**GraphQL codified a specific pagination shape** in the Relay Cursor Connections specification, which the broader GraphQL community has adopted as a de facto standard. The shape looks like this:

```graphql
type Query {
  orders(first: Int, after: String, last: Int, before: String): OrderConnection!
}

type OrderConnection {
  edges: [OrderEdge!]!
  pageInfo: PageInfo!
}

type OrderEdge {
  node: Order!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}
```

Every term here carries a specific meaning. The `connection` is the paginated list type. An `edge` is a wrapper that pairs a `node` (the actual data record) with its `cursor` (an opaque string that identifies its position in the sequence). `pageInfo` carries the navigation metadata: `hasNextPage` tells the client whether there is more data in the forward direction, `endCursor` is the cursor to pass as `after` in the next request. Cursors are opaque — callers treat them as black boxes, never constructing or parsing them. The server encodes whatever stable key it needs (often a base64-encoded database row ID or a timestamp plus ID composite) and decodes it on receipt.

The verbosity of the connection shape is intentional: the `edge` wrapper exists to carry per-edge metadata (relevance score, relationship label) without needing to pollute the `node` type. Teams that do not need per-edge metadata sometimes skip the edge layer and put the cursor directly on the node, but this breaks compatibility with Relay and other generic pagination clients that expect the full connection shape.

**gRPC offers two idiomatic pagination patterns**, and the right one depends on whether the result set is bounded and static or potentially unbounded and live.

For bounded result sets, the standard pattern is *page tokens*: the server returns a `next_page_token` field (an opaque string, just like a cursor) alongside the data, and the client passes it as `page_token` in the next request. The Google Cloud API design guide formalizes this as `page_size` (client hint for how many results per page) and `page_token` (opaque continuation token). The mechanics are identical to GraphQL cursors — the token encodes a stable position marker, the server decodes it, and the response includes the next token or an empty string to signal end-of-results.

For potentially unbounded or live data, *server-streaming* is the more natural fit. The server opens a stream and pushes records to the client continuously, applying backpressure when the client cannot keep up. This is appropriate for event feeds, log tails, or large exports where "pagination" becomes meaningless — you are not paging through a snapshot, you are consuming a flow. The tradeoff is that streaming requires the caller to manage a long-lived connection, handle stream interruptions, and implement reconnection logic with a resume position (which is, again, a cursor).

**tRPC ports the cursor pattern into a typed procedure.** Because tRPC is TypeScript all the way through, the cursor type is explicit rather than opaque:

```typescript
// on the server router
orders: publicProcedure
  .input(z.object({
    limit: z.number().min(1).max(100).default(20),
    cursor: z.string().optional(),  // or z.number() if using numeric IDs
  }))
  .query(async ({ input }) => {
    const items = await db.orders.findMany({
      take: input.limit + 1,
      cursor: input.cursor ? { id: input.cursor } : undefined,
      orderBy: { createdAt: 'desc' },
    });
    const hasMore = items.length > input.limit;
    const data = hasMore ? items.slice(0, -1) : items;
    return {
      items: data,
      nextCursor: hasMore ? data[data.length - 1].id : undefined,
    };
  });
```

The client receives a fully-typed response where `nextCursor` is `string | undefined` — no need to check a string for emptiness or parse a magic sentinel value. The TypeScript compiler enforces that the caller handles both the cursor-present and cursor-absent cases. The underlying keyset logic (take one extra, check if more exist, return the last ID as the next cursor) is identical across all three paradigms. Only the type annotations change.

The paradigm-independent insight: **design your cursor encoding once, at the database layer, and port the same logic into each paradigm's idiom.** A cursor that encodes `createdAt` + `id` as a base64 JSON string is the same cursor whether it lives in a GraphQL `endCursor`, a gRPC `next_page_token`, or a tRPC `nextCursor`. You are not designing three pagination systems; you are expressing one pagination system in three syntaxes.

---

### Idempotency

Network failure is a fact of life. A client sends a write request. The request reaches the server. The server processes it and commits the side effect. Then the response gets lost in transit. From the client's perspective, the request timed out. The client does not know whether the server succeeded or failed. What does the client do?

If the client gives up, it may abandon an operation that already succeeded — leaving the user confused ("Did my order go through?"). If the client retries without any coordination mechanism, it may duplicate the side effect — charging the credit card twice, creating two orders, sending two confirmation emails. Neither outcome is acceptable.

The fundamental insight is that **the problem is not retrying — retrying is correct and necessary. The problem is that a naive retry of a non-idempotent operation creates a duplicate effect.** The fix is to make the operation idempotent: given the same logical intent, no matter how many times it executes, the effect occurs exactly once.

The standard mechanism is the **idempotency key**: a unique identifier generated by the client before the first attempt, sent with every retry of the same logical operation, and stored server-side to detect duplicates. The server maintains a deduplication store (a fast cache or a database table) keyed by the idempotency key. When a request arrives:

1. Check the dedup store for this key.
2. If found and the original operation completed, return the stored result without re-executing.
3. If found and the original operation is still in progress, return an "in progress" response (or wait, depending on the semantics).
4. If not found, execute the operation, store the result under the key, then return the result.

```mermaid
stateDiagram-v2
    [*] --> Checking: request arrives with idempotency key
    Checking --> NotFound: key absent from dedup store
    Checking --> InProgress: key present, operation not finished
    Checking --> Completed: key present, operation finished
    NotFound --> Executing: run operation
    Executing --> Completed: store result with TTL
    InProgress --> Completed: original attempt finishes
    Completed --> [*]: return stored result
    Completed --> Expired: TTL elapses
    Expired --> [*]: next attempt treated as new operation
```
*A retry with the same key never re-executes the side effect — it only ever reads whatever state the first attempt left behind.*

This is not "at-most-once delivery" — the network may still deliver the request multiple times. It is **exactly-once effect under at-least-once delivery**: the transport can retry as many times as it likes, but the side effect (the charge, the order, the email) happens once.

A few design details matter enormously in practice.

**The key must be client-generated.** If the server generates the key, there is no coordination point before the first attempt. The client needs to generate a UUID (or similar) before issuing the first request and include it in every retry. The key is typically sent as an HTTP header (`Idempotency-Key: <uuid>`), a request message field in gRPC, or an explicit input field in tRPC.

**The deduplication window must be bounded.** Storing every idempotency key forever is not feasible. The window should be long enough that all reasonable retry sequences complete (including the client-side retry backoff), but short enough that the store remains manageable. Common values are 24 hours to 7 days for payment operations, shorter for lower-stakes writes. After the window expires, a client that retries with the same key is treated as a new operation — which is acceptable because a client that is still retrying after 7 days has a problem that is not the server's responsibility to solve.

**An idempotency key without a bounded window is an unbounded store.** This is a common production failure mode: the team adds idempotency keys, stores them in Redis without a TTL, and six months later the Redis instance is gigabytes of stale keys. Always set the TTL at write time.

**The key must be scoped to the operation type.** A key that was generated for a "place order" operation should not collide with a key for a "cancel order" operation, even if they happen to share a UUID. In practice this means including the endpoint or operation name in the dedup store key: `place_order:550e8400-e29b-41d4-a716-446655440000` rather than just the UUID.

Now, how does this play out across the three paradigms?

**In GraphQL**, idempotency is not a first-class concept in the spec, but the pattern fits cleanly. A mutation carries the idempotency key as an argument or as a directive-like convention. The HTTP layer does not help you here — GraphQL mutations typically go over POST, which the HTTP spec does not treat as idempotent. You are responsible for end-to-end deduplication in your mutation resolver logic. The key is that the *obligation* exists regardless of what the spec says.

**In gRPC**, the temptation is to assume that because gRPC uses HTTP/2 with reliable transport-layer acknowledgment, the idempotency problem goes away. This is a dangerous confusion of layers. Transport-layer reliability means the TCP segment was acknowledged; it says nothing about whether the application-level operation committed. A gRPC channel can be interrupted after the server processed the RPC but before the response reached the client. The retry policy in gRPC (configured in the service config) specifies which status codes are safe to retry and how many times — but this only helps for operations that the service has declared idempotent. For operations with real side effects, you still need the idempotency-key pattern, typically encoded as a `string idempotency_key = N;` field in the request message.

**In tRPC**, the pattern is the same: an explicit field in the mutation input. The TypeScript type system helps here because you can define an `IdempotentMutation<T>` input type that makes the key required, preventing callers from forgetting it at compile time.

The structural point bears repeating: **changing the transport does not change the obligation.** gRPC's reliable delivery does not give you exactly-once effect. GraphQL's POST semantics do not prevent duplicate mutations. tRPC's type safety does not deduplicate writes. These are separate layers of the system, and the idempotency layer is yours to build regardless of which contract paradigm you chose.

---

### Transport changes syntax, not obligation

The three cross-cutting concerns above share a deep structure that is worth making explicit before moving to the workflow.

A breaking change is a breaking change whether you express your contract in SDL, `.proto`, or TypeScript types. The definition — a change that forces existing callers to modify their code — is not a property of the paradigm. It is a property of the change itself.

A cursor is a cursor whether you call it `endCursor`, `next_page_token`, or `nextCursor`. The stable-key semantics, the take-one-extra trick, the opaque encoding — these are the same algorithm expressed in three different idioms.

An idempotency key is an idempotency key whether it travels as an HTTP header, a protobuf field, or a TypeScript input property. The client-generation rule, the dedup store, the TTL — these are the same pattern with different syntax.

When you have internalized this, you stop designing three parallel systems and start designing one system that happens to have three output formats.

---

## The workflow (copy this)

This workflow turns a proposed API change into a verified, cross-paradigm spec. Work through all four steps for any new operation or schema change.

**Step 1 — Classify the change as breaking or non-breaking in each paradigm.**

Take your proposed change and ask, for each paradigm:

- *GraphQL*: Does it add a new field, type, or optional argument? Non-breaking. Does it remove a field, rename a field, change a type, make a nullable field non-null, or change the semantics of a field whose name stays the same? Breaking — requires a deprecation window before removal.
- *gRPC / protobuf*: Does it add a new message field with a new tag number? Non-breaking (unknown fields are preserved). Does it remove a field without marking it `reserved`? Breaking (tag reuse risk). Does it change the type of an existing field? Breaking. Does it renumber a tag? Breaking, and dangerous — reserved the old tag instead.
- *tRPC*: Will the TypeScript compiler accept the change without modification to any callsite? Non-breaking. Will it refuse to compile? Breaking — coordinate the callsite update in the same PR.

Write the classification explicitly before proceeding. "This is non-breaking in GraphQL but breaking in tRPC" is a valid and useful output — it tells you that if you are running all three in parallel (a federation scenario), the change needs different handling per surface.

**Step 2 — Choose the pagination wrapper per paradigm, using one shared cursor design.**

First, design the cursor at the data layer, independently of any paradigm:

- What is the stable, unique key that identifies a record's position in the sequence? (Usually a monotonic ID, a timestamp + ID composite, or a content hash.)
- What is the correct serialization? (Usually base64-encoded JSON for opaque opacity, or a plain string if the key is already a UUID.)
- What edge cases exist? (Records with identical timestamps requiring the ID as a tiebreaker; deleted records that should not appear but whose position in the sequence must still be preserved.)

Then express this cursor design in each paradigm's idiom:
- GraphQL: `OrderConnection` / `OrderEdge` / `pageInfo.endCursor` following the Relay Connections shape.
- gRPC: `next_page_token` string field in the response message, `page_token` in the request, optional `page_size` hint.
- tRPC: typed `cursor` input field and `nextCursor` return field using the same underlying type.

**Step 3 — Design the idempotency key and deduplication window once, then verify it in each transport.**

Decide:
- Key format: UUID v4 is the default. Include a namespace prefix if needed to prevent cross-operation collisions.
- Dedup window: choose a duration appropriate to your retry policy and operation stakes (minutes to days).
- Storage: a fast key-value store with TTL support (Redis is common) keyed as `<operation_name>:<idempotency_key>`.
- Stored value: the full response, so a retry receives the same deterministic result.

Then verify:
- *GraphQL*: is the key an explicit mutation argument? Is it documented in the schema description? Is the resolver checking the dedup store before executing?
- *gRPC*: is the key a field in the request message? Is the retry policy configured to retry only on genuinely idempotent status codes? Is the RPC handler checking the dedup store?
- *tRPC*: is the key required in the mutation input type? Is the procedure checking the dedup store? Does the TypeScript type of the key enforce non-emptiness (`z.string().uuid()` not `z.string()`)?

**Step 4 — Produce the three-column spec and verify it holds across all surfaces.**

Write the artifact below. If any cell is blank, that is a gap — fill it before shipping.

---

## Produce the artifact

The artifact for this lesson is a one-page, three-column spec. Pick one write operation and one paginated read from a domain you know. Fill every cell. The example below uses an e-commerce domain (place order / list orders) to show the shape, but replace with your own domain.

```
## API Cross-Cutting Spec: Place Order (write) + List Orders (read)
## Domain: E-commerce / Orders
## Date: YYYY-MM-DD

### Evolution rules

| Concern          | GraphQL                                      | gRPC / protobuf                                  | tRPC                                            |
|------------------|----------------------------------------------|--------------------------------------------------|-------------------------------------------------|
| Add field        | Non-breaking. Add to schema, no action req.  | Non-breaking. New tag, never reuse old tags.     | Non-breaking if TS compiles w/ no callsite edits|
| Remove field     | Breaking. @deprecated first, remove after    | Breaking. Mark reserved, never reuse tag.        | Breaking. Compile error at callsites.           |
| Rename field     | Breaking (remove+add). Use @deprecated path. | Wire-safe (tag unchanged), but rename only.      | Breaking. Compile error at callsites.           |
| Change type      | Breaking.                                    | Breaking.                                        | Breaking (compile error).                       |
| Add op/rpc/proc  | Non-breaking. New field on Query/Mutation.   | Non-breaking. New rpc in service.                | Non-breaking if no callsite yet.                |
| Change semantics | Breaking (even if name unchanged).           | Breaking (even if tag unchanged).                | Breaking if return type shape changes.          |

### Pagination shape: List Orders

| Element          | GraphQL                                      | gRPC                                             | tRPC                                            |
|------------------|----------------------------------------------|--------------------------------------------------|-------------------------------------------------|
| Request args     | first: Int, after: String (cursor)           | page_size: int32, page_token: string             | limit: number, cursor: string (optional)        |
| Response wrapper | OrderConnection { edges, pageInfo }          | ListOrdersResponse { orders[], next_page_token } | { items: Order[], nextCursor: string | undef }  |
| Per-item cursor  | OrderEdge { node: Order!, cursor: String! }  | n/a (cursor on response, not per-item)           | n/a (cursor on response, not per-item)          |
| End indicator    | pageInfo.hasNextPage: Boolean!               | next_page_token == "" (empty string)             | nextCursor == undefined                         |
| Cursor encoding  | base64(JSON { createdAt, id })               | base64(JSON { createdAt, id }) — same encoding   | base64(JSON { createdAt, id }) — same encoding  |

### Idempotency: Place Order

| Element          | GraphQL                                      | gRPC                                             | tRPC                                            |
|------------------|----------------------------------------------|--------------------------------------------------|-------------------------------------------------|
| Key location     | Mutation arg: idempotencyKey: String!        | Request field: string idempotency_key = 5;       | Input field: idempotencyKey: z.string().uuid()  |
| Key format       | UUID v4 (client-generated before 1st try)    | UUID v4 (same)                                   | UUID v4 (same)                                  |
| Dedup store key  | place_order:<uuid>                           | place_order:<uuid>                               | place_order:<uuid>                              |
| Dedup window     | 24 hours (TTL set at write time)             | 24 hours (TTL set at write time)                 | 24 hours (TTL set at write time)                |
| Stored value     | Full mutation response (serialized JSON)     | Full RPC response (serialized proto)             | Full procedure return value (serialized JSON)   |
| On duplicate hit | Return stored result, skip execution         | Return stored result, skip execution             | Return stored result, skip execution            |
| On window expiry | Treat as new operation, re-execute           | Treat as new operation, re-execute               | Treat as new operation, re-execute              |
```

Fill this template with your own operation and domain. Every blank cell is a design decision you have deferred — the spec is only complete when every cell has content.

---

## Pitfalls

**Pitfall 1: Re-solving cursors per stack instead of porting one design.**
The tell: your GraphQL `endCursor` and your gRPC `next_page_token` encode different things, use different stability properties, and were designed by different people at different times. The systems cannot be compared or correlated.
Fix: design the cursor encoding at the data layer first, in isolation from any API paradigm. Document the encoding format and the stability guarantee. Then wire it into each paradigm's idiom. The three cursor implementations should be wrappers around one cursor library, not three separate systems.

**Pitfall 2: Calling an additive GraphQL field a "breaking change" and blocking the release.**
The tell: a code review comment that says "adding `estimatedDelivery` to the `Order` type is a breaking change, we need a major version bump."
Fix: revisit the definition. A field addition is non-breaking in GraphQL because clients specify exactly the fields they want. A client that does not request `estimatedDelivery` will never see it. Only removals, type changes, nullability changes, and semantic changes are breaking. Save the versioning machinery for things that actually break callers.

**Pitfall 3: Renumbering a protobuf tag during a "version bump."**
The tell: a developer cleans up a `.proto` file by renumbering all the fields to be sequential after several removals. The file looks tidy. Old clients start silently misreading fields.
Fix: tag numbers are permanent wire identities, not aesthetic choices. They never get renumbered. Removed fields get their tags reserved. If the file looks untidy because of gaps, that is correct — it reflects the history of the contract. Document the reason for each reserved tag with a comment so future developers understand the constraint.

**Pitfall 4: Dropping idempotency because "gRPC is reliable."**
The tell: the PR adds a `PlaceOrder` RPC with no idempotency key field. The rationale is that gRPC handles retries in the service config, and HTTP/2 is a reliable transport.
Fix: transport-layer reliability ensures the segment was acknowledged, not that the application-level effect did not duplicate. If a gRPC channel is interrupted after the server committed the order but before the response frame reached the client, the client's retry policy will re-issue the RPC. Without an idempotency key, this creates a second order. The reliable transport reduces the frequency of this failure; it does not eliminate it.

**Pitfall 5: Idempotency key with no expiry window.**
The tell: idempotency keys are stored in Redis with no TTL. Six months after launch, the Redis instance is gigabytes of stale keys that will never be accessed again.
Fix: set the TTL at the moment you write the key to the dedup store, not on a separate cleanup job. Choose a window appropriate to your retry policy (if your client gives up after 1 hour, a 24-hour TTL is conservative but safe). Document the window in your API contract so clients know how long a key remains "live."

**Pitfall 6: Assuming at-least-once delivery means at-least-once effect is acceptable.**
The tell: a comment in the codebase that says "message queues guarantee at-least-once delivery, so the consumer might process this twice — that's fine, the operation is just an update."
Fix: at-least-once delivery is a transport guarantee. At-least-once effect means the side effect may execute more than once. Whether that is acceptable depends entirely on what the side effect is. For idempotent operations (setting a status flag to a fixed value) it is fine. For non-idempotent operations (charging a card, decrementing inventory, sending an email) it causes data corruption. The contract design must distinguish these cases and protect non-idempotent operations with explicit deduplication.

---

## Terms used

- **Breaking change**: a modification to an API contract that forces any existing caller to change their code or deployment in order to continue functioning correctly. The key word is "forces" — optional adaptations are not breaking.

- **Non-breaking (additive) change**: a modification that existing callers can safely ignore. Adding a new field, new operation, or new optional argument is the canonical example. Existing callers continue operating without modification.

- **@deprecated directive**: a GraphQL SDL directive that marks a field or enum value as scheduled for removal, typically carrying a `reason` argument explaining the migration path. Fields marked `@deprecated` remain functional during the migration window.

- **Reserved tag**: a protobuf `.proto` declaration (`reserved N;`) that permanently retires a field number, preventing future reuse. Optionally also reserves the field name (`reserved "fieldName";`). The compiler enforces this at code-generation time.

- **Connection (pagination)**: in the GraphQL Relay Connections specification, a connection is a paginated list type that wraps a collection of edges and pageInfo. The pattern is `<Type>Connection { edges: [<Type>Edge!]!, pageInfo: PageInfo! }`.

- **Edge**: in a GraphQL connection, an edge is a wrapper object that pairs a node (the data record) with its cursor (its stable position identifier). The edge layer exists to carry per-relationship metadata without polluting the node type.

- **Node**: the actual data record inside a GraphQL edge. In `OrderEdge { node: Order!, cursor: String! }`, `Order` is the node.

- **pageInfo**: the navigation metadata object in a GraphQL connection, containing `hasNextPage`, `hasPreviousPage`, `startCursor`, and `endCursor`. Clients use `hasNextPage` to decide whether to fetch more, and `endCursor` as the `after` argument in the next request.

- **Cursor**: an opaque string that identifies a specific record's stable position within a paginated sequence. Clients treat it as a black box — they pass it back to the server without constructing or parsing it. The server encodes whatever stable key it needs into the cursor (often base64-encoded JSON).

- **Page token**: gRPC's idiomatic name for what GraphQL calls a cursor. A `next_page_token` field in a response message serves the same function: an opaque continuation marker the client passes as `page_token` in the next request.

- **Keyset pagination**: a pagination strategy that advances position by stable record identity rather than numeric offset. "Give me records after the record with ID X" rather than "give me records at offset 60." Stable under insertions and deletions that would shift offset-based positions.

- **Idempotency key**: a client-generated unique identifier (typically a UUID) that accompanies a write request and all its retries. The server uses it to deduplicate repeat executions of the same logical operation, ensuring the side effect occurs at most once despite multiple delivery attempts.

- **Exactly-once effect**: the guarantee that a logical operation's side effect (charge, order creation, email) executes exactly one time, regardless of how many times the request was delivered to the server. Achieved by combining at-least-once delivery with server-side deduplication keyed on the idempotency key.

- **At-least-once delivery**: a transport guarantee stating that a message will be delivered to the recipient one or more times. Does not say anything about application-level effect count. Common in message queues, retry policies, and resilient HTTP clients.

- **Deduplication window**: the duration for which an idempotency key is retained in the server's dedup store. Requests that arrive with the same key within the window return the stored result without re-execution. Requests after the window expires are treated as new operations. The TTL must be set at write time.

---

## Going deeper

**Read:**
- The GraphQL Cursor Connections specification (relay.dev/graphql/connections.htm) — the canonical definition of connection, edge, node, pageInfo, and cursor. It is short, precise, and worth reading word for word. Every term in the GraphQL pagination section above traces to this document.
- Google Cloud API Design Guide, chapter on List pagination — formalizes the `page_size` / `page_token` / `next_page_token` pattern for gRPC services. Useful as a reference for the exact field names and semantics the ecosystem has converged on.
- Stripe's idempotency key documentation — the most widely cited production example of the client-generated key pattern. Read the section on what happens when the dedup window expires and when keys are scoped.

**Practice:**
- Take a list of ten proposed API changes (five for GraphQL, five for protobuf) and classify each as breaking or non-breaking, stating your reasoning. Include at least one semantic change whose name stays the same — the hardest case. Exchange with a colleague and discuss disagreements.
- Implement the take-one-extra cursor pattern in whatever database you use most. Verify that the cursor is stable under concurrent inserts (insert a record mid-page and confirm the next-page request returns no duplicates and no gaps). Then expose it through all three paradigm idioms — the exercise of wiring the same cursor logic three ways will cement the "one algorithm, three syntaxes" mental model.
- Design an idempotency key scheme for an existing write operation in a system you own. Write out the dedup store key format, the TTL choice and its rationale, the stored value format, and what happens on window expiry. Present it to a teammate without using the word "idempotent" and see if they can describe the behavior correctly from your spec alone.

**Bridge to Rung 10 — Paradigm Selection and Federated Architecture:**
The concerns in this lesson (versioning, pagination, idempotency) apply within a single paradigm. Rung 10 asks a harder question: when you have multiple services with different contract paradigms — a GraphQL gateway, several gRPC microservices, and a tRPC monorepo — how do you maintain consistent evolution rules, pagination contracts, and idempotency guarantees across the seams? Federated GraphQL (the supergraph / subgraph model) adds a new surface: a schema change in one subgraph can propagate breaking changes to the composed supergraph without touching the subgraph's own clients. The cross-cutting discipline from this lesson is not merely reused in Rung 10 — it becomes the load-bearing structure that prevents federation from collapsing under schema drift.
