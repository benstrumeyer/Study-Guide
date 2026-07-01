# API Design Beyond REST — GraphQL, gRPC & tRPC: The Route Up

REST is the default, and for good reason — but it is one point in a design space, not the whole space. This ladder is the other half of the REST guide: it starts from the failure modes that push teams past REST, then climbs through the three paradigms that answer those failures (GraphQL for client-driven queries, gRPC for typed internal calls, tRPC for end-to-end TypeScript safety), and ends at the architect's judgment of which contract belongs at which boundary. Each rung builds on the last. The cross-cutting problems — versioning, pagination, idempotent writes — are deliberately saved for the top, because you cannot reason about them well until you understand all three paradigms. Work the handles in order.

---

## 1. [Beginner] Why REST Isn't Always the Answer

**Cluster: The failure modes that push teams past REST.**

A REST endpoint returns a fixed representation. That is its strength (cacheable, predictable, broadly tooled) and its weakness: a mobile screen that needs three fields downloads the whole object (over-fetching), while a dashboard that needs data from five resources makes five round-trips (under-fetching). Neither is fatal, but at scale — many heterogeneous clients, tight latency budgets, typed internal meshes — they compound. The response is not to abandon REST but to recognize it as one *contract paradigm* among several, each optimizing different things.

The three alternatives covered here are not competing frameworks; they are different answers to "how do the two sides agree on shapes and operations?" GraphQL lets the client describe exactly the data it wants from a typed graph. gRPC defines strict typed service contracts for fast machine-to-machine calls. tRPC makes the server's TypeScript types *become* the client's types with no separate contract artifact. The skill at this rung is naming the failure mode in front of you and matching it to the paradigm built to solve it — without yet implementing any of them.

**Handle:** Take one real screen or feature you've built against a REST API. Document the over-fetching (fields downloaded but unused) and under-fetching (number of round-trips to assemble it). Then write one sentence each on how GraphQL, gRPC, and tRPC would change that picture.

---

## 2. [Beginner] The Shape of a Query Language: GraphQL Basics

**Cluster: The response mirrors the query.**

GraphQL exposes a single endpoint (conventionally `POST /graphql`) and accepts a query that names exactly the fields the client wants; the response comes back in the same shape. Ask for a user's name and their last three post titles, and that — and only that — is what you get back. This single property directly cures over-fetching (you never receive fields you didn't ask for) and under-fetching (you assemble one screen's worth of data in one request, traversing the graph). The mental model shifts from "URLs that return documents" to "one typed graph you query into."

There are exactly three operation types. A **query** reads data and is conceptually side-effect-free. A **mutation** writes data and returns the result of the write. A **subscription** opens a long-lived stream the server pushes updates over (typically across a WebSocket). The schema is the contract that makes all this possible: it declares every type, every field, and every operation, and the server enforces it. At this rung you are a fluent reader and writer of queries, not yet a schema author.

**Handle:** Write three GraphQL operations against an imagined blog graph — one query that fetches a user with their posts and each post's comment count, one mutation that creates a post, and one subscription that listens for new comments. Annotate which is read, which writes, and which streams, and show the predicted response shape for the query.

---

## 3. [Novice] GraphQL Schema and Type System

**Cluster: The schema is the contract — author it deliberately.**

GraphQL's Schema Definition Language (SDL) is where the contract lives. You declare object types with fields, scalars (`Int`, `String`, `Boolean`, `ID`, plus custom ones), enums, input types (the argument-shaped cousins of object types), interfaces (shared field sets), and unions (a value that is one of several types). Three special root types — `Query`, `Mutation`, `Subscription` — are the entry points clients can start from. Fields take arguments, which is how a single `posts` field serves filtering, sorting, and pagination.

Two design decisions deserve real thought. **Nullability**: `String` is nullable, `String!` is non-null, and `[Post!]!` is a non-null list of non-null posts — each `!` is a promise to the client and a constraint on the server, and getting it wrong either lies to clients or makes the whole response collapse to null on one bad field. **Graph shape vs resource tree**: REST models a tree of resources addressed by URL; GraphQL models a connected graph where the same `User` type is reachable from many directions. The schema is also introspectable — clients and tools can query the schema itself — which is what powers GraphQL's tooling and its security concerns alike.

**Handle:** Write the SDL schema for a small domain (users, posts, comments, tags) including at least one enum, one interface or union, one input type, and deliberate nullability on every field. Add a one-line comment on three fields explaining why each is nullable or non-null.

---

## 4. [Novice] Resolvers and the N+1 Problem

**Cluster: How GraphQL executes, and the performance trap waiting in it.**

Behind every field is a **resolver**: a function that, given its parent value and arguments, returns that field's value. GraphQL execution walks the query tree depth-first, calling resolvers as it descends. This per-field model is what makes the graph flexible — but it has a notorious failure mode. Resolve a list of N users, and if each user's `posts` field independently queries the database, you have issued 1 query for the users plus N queries for their posts: the **N+1 problem**. It does not show up in development with three rows; it melts the database in production with three thousand.

The standard cure is a **DataLoader-style** batching layer. Within a single execution tick, the loader collects all the keys requested (all N user IDs), then issues one batched backend call (`WHERE user_id IN (...)`), and caches results per request so the same key is never fetched twice. The lesson is not the library but the pattern: defer-and-batch turns 1+N calls into 2. Recognizing an N+1 in a resolver tree, and knowing where to insert batching, is the core competence here.

**Handle:** Write a naive resolver set for `users { name posts { title } }` that exhibits an N+1, count the backend calls for N=50, then rewrite the `posts` resolver to use a batching loader and recount. State the call count before and after.

---

## 5. [Intermediate] GraphQL Operational Reality: Caching Loss, Errors, Security

**Cluster: The bills GraphQL's flexibility comes due on.**

GraphQL's flexibility is not free. Because every operation is a `POST` with a body to one URL, **HTTP's caching layer largely stops working** — shared caches, CDNs, and `ETag`/`304` machinery key on URL+method and can't see into the query. Caching moves elsewhere: a normalized client store (cache by object identity), or persisted/allow-listed queries that can be cached and `GET`-ted. The **error model** also differs: a GraphQL response can carry both `data` and `errors` simultaneously (partial success — one field failed, the rest resolved), which does not map onto a single HTTP status code, so error handling becomes a body concern, not a status-code concern.

GraphQL also opens a **denial-of-service surface** that REST does not have. A malicious or careless client can send a deeply nested query (`user { friends { friends { friends ... } } }`) or one that fans out enormously, doing huge work in one request. The mitigations are a layered set: query **depth limiting**, **complexity/cost scoring** with a budget, **persisted queries** (only pre-registered queries allowed), and **disabling introspection** in production so the schema isn't a public map. The skill is holding all three concerns — caching loss, partial errors, query-cost defense — as the standing cost of GraphQL's expressiveness.

**Handle:** For one GraphQL service, write a one-page operational note covering: where caching now lives (and why HTTP caching no longer helps), how you surface a partial failure to clients, and the concrete DoS mitigations you'd enable in production with a one-line rationale for each.

---

## 6. [Intermediate] gRPC and Protocol Buffers: Typed Contracts Over HTTP/2

**Cluster: A binary, schema-required contract for machine-to-machine speed.**

gRPC starts from a `.proto` file: you define `message` types (the data shapes) and `service` definitions (the RPC methods), then a compiler generates typed client and server stubs in your languages. **Protocol Buffers** is the serialization format — binary, compact, and schema-required (you cannot parse a protobuf payload without the schema). The single most important idea is that **field numbers (tags), not names, are the wire identity**: `string email = 2;` is stored on the wire as field 2, so the tag is sacred and the name is just for humans. This is what makes protobuf so evolvable, and what makes renumbering catastrophic.

gRPC runs over **HTTP/2**, which buys it multiplexed streams over one connection and supports four call shapes: **unary** (one request, one response — the familiar case), **server-streaming** (one request, a stream of responses), **client-streaming** (a stream of requests, one response), and **bidirectional streaming** (both stream independently). The combination — binary payloads, strict typing, generated stubs, multiplexed streams, low latency — is why gRPC dominates internal service-to-service traffic in polyglot fleets. Its weaknesses are the flip side: payloads aren't human-readable, and it doesn't speak the browser's native HTTP nicely (the subject of the next rung).

**Handle:** Write a `.proto` for one small service (e.g., an account service with a unary `GetAccount` and a server-streaming `WatchBalance`), with at least two message types and explicit field numbers. Annotate which call type each method is and why, and write one sentence on why you'd pick gRPC over REST for this boundary.

---

## 7. [Advanced] gRPC at the Edges: Browsers, Streaming, and Protobuf Evolution

**Cluster: Where gRPC meets the real world — and how its contract survives change.**

Native gRPC **does not run directly in browsers** because browser JavaScript cannot control HTTP/2 framing the way gRPC requires. The bridges are **gRPC-Web** (a slightly different protocol that a proxy translates to real gRPC) and Connect-style protocols that speak gRPC, gRPC-Web, and a plain-HTTP mode from one server so browsers and services can share a contract. Knowing this boundary — and that "just call gRPC from React" is a trap — is the difference between an architecture that ships and one that stalls. Streaming, too, must be designed, not defaulted: each of the four modes fits specific shapes (server-streaming for live feeds, client-streaming for uploads, bidirectional for chat-like protocols), and each carries backpressure and connection-lifecycle concerns you reason about qualitatively.

The deeper advanced skill is **protobuf schema evolution**. Because the wire identity is the field tag, the rules are strict and unforgiving: never reuse a tag number, never renumber an existing field, never change a field's type incompatibly. To remove a field you mark its tag (and ideally its name) `reserved` so no future engineer can recycle it. Adding a new field with a new tag is safe and backward-compatible — old readers ignore unknown tags, new readers see defaults for missing ones. Treating the `.proto` as a long-lived contract under change control, with the tag space as a permanent ledger, is what keeps a service mesh from breaking on deploy.

**Handle:** Take the `.proto` from rung 6 and evolve it twice: add a field (safely) and remove a field (with `reserved`). Write the before/after, mark every tag, and write three sentences stating the rules you followed and the breakage each rule prevents. Separately, pick one streaming mode and justify it against a concrete use case.

---

## 8. [Advanced] tRPC and End-to-End Type Safety

**Cluster: When the types are the contract — no schema, no codegen.**

tRPC takes a radically different stance: there is **no schema language and no code-generation step**. You define a router of procedures in TypeScript on the server, and the client *infers* its types directly from the server's types through the shared build. Change a procedure's return type on the server, and the client call site that's now wrong becomes a **compile-time type error** — the contract is enforced by the type checker, not by a separate artifact you keep in sync. This collapses the usual gap between server and client types to zero and makes refactors across the boundary feel like refactors within one program.

The power comes with a hard constraint: tRPC requires **TypeScript on both ends sharing a build** (a monorepo or shared package). It is superb for full-stack TypeScript products and useless for polyglot fleets or public third-party APIs that can't import your types. Place it correctly against its siblings: GraphQL's contract is the SDL, gRPC's is the `.proto`, tRPC's "contract" is the inferred types themselves — which means there is no language-agnostic artifact to hand a non-TS consumer. Because inferred types vanish at runtime, you still validate untrusted input at the boundary with a runtime schema-validation library; the types guarantee the *shape* the compiler sees, not the *bytes* an attacker sends.

**Handle:** Write a small tRPC router (two procedures: one query, one mutation with input validation) and a client call site, then describe — in prose — exactly what breaks and where if you change the mutation's return type. State the build/language constraint that makes this work and one scenario where tRPC is the wrong choice.

---

## 9. [Expert] Cross-Cutting Contract Concerns: Versioning, Pagination, Idempotency

**Cluster: The hard problems that recur in every paradigm — solved once, ported everywhere.**

Three problems show up no matter which contract you choose, and the expert carries the reasoning across stacks instead of re-learning it per framework. **Versioning/evolution**: a breaking change is anything that forces existing callers to change. GraphQL evolves additively with no URL versions, deprecating fields via `@deprecated` and removing them only after migration; protobuf evolves via new tags and `reserved` removals; tRPC surfaces a break as a type error at compile time across the shared build. **Pagination**: GraphQL conventionally uses the connections pattern (edges, nodes, cursors, `pageInfo`); gRPC paginates with page tokens or streams; tRPC ports the same cursor logic into a typed procedure. The underlying cursor/keyset reasoning from the REST guide is paradigm-independent — only the wrapping changes.

**Idempotency** is the one most often dropped. A network failure can leave the client unsure whether a write landed, so it retries — and a non-idempotent mutation or RPC then duplicates its side effect (a double charge, a double order) regardless of transport. The fix is the same everywhere: a client-generated idempotency key that the server deduplicates within a window, plus designing writes for exactly-once *effect* even under at-least-once *delivery*. The skill at this rung is recognizing that transport choice does not exempt you from these three concerns — it only changes the syntax in which you address them.

**Handle:** Pick one write operation and one paginated read, and specify both across all three paradigms: the breaking-vs-non-breaking evolution rule for each, the pagination shape for each, and a single idempotency-key design that works regardless of transport. One page, three columns.

---

## 10. [Master] Paradigm Selection and Federated Architecture

**Cluster: The contract paradigm is an architecture decision made per boundary.**

A mature system is rarely one paradigm. The master designs **per boundary**: gRPC between internal services where latency and typing dominate; GraphQL for diverse external clients that over/under-fetch against the same data; tRPC inside a single full-stack TypeScript product where a shared build makes inferred types free; and REST where broad interoperability, human debuggability, and HTTP caching win. The decision is driven by explicit criteria — client diversity, latency budget, team language homogeneity, caching needs, public vs internal exposure, streaming requirements, and operational maturity — not by familiarity or fashion. Defending a *heterogeneous* design, and the seams between paradigms (a GraphQL gateway in front of gRPC services, say), is the architect's work.

At scale, GraphQL itself federates: multiple teams own **subgraphs** that a gateway composes into one **supergraph**, so clients see a unified graph while teams ship independently. This buys organizational scaling at the cost of a composition layer, cross-team **schema governance** (naming, ownership, shared types, deprecation policy), and new failure modes. The capstone skill is staging a **contract migration** — moving a boundary from one paradigm to another, or evolving a federated schema — so that no client breaks: run old and new in parallel, deprecate with communicated timelines, and cut over only when telemetry says it's safe. The master writes both the decision memo and the migration plan.

**Handle:** For a hypothetical company with internal services, a web dashboard, a mobile app, and public partners, produce a one-page architecture memo assigning a contract paradigm to each boundary with explicit criteria-based rationale. Then sketch a staged migration plan for moving one existing REST boundary to GraphQL (or a service boundary to gRPC) such that no client breaks during the transition.
