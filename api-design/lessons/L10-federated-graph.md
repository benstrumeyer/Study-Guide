# GraphQL Federation

> Multiple independently-owned GraphQL services — each knowing only its own slice of the world — composed by a gateway into one schema that clients query as if it were a single monolith.

## Intuition

Imagine three departments in a company: HR owns the employee directory, Warehouse owns the product catalog, and Customer Service owns the reviews. Each team runs their own database and their own service. A customer asks: "Who wrote the worst review for the standing desk, and who owns that product listing?" Without federation, you'd either build a monolith that knows everything, or make the client stitch together three separate API calls. Federation gives you a third option: a **gateway** that speaks to all three departments behind the scenes and hands the client one seamless answer.

The key innovation is that each department publishes a **partial schema** that describes their types — and critically, how to extend types owned by other departments. "I don't own `User`, but I can hang `reviews` off it if you give me the user's ID." The gateway composes those partials into a **supergraph** and knows the recipe for resolving any field.

## What's actually happening

**The `@key` directive.** Each subgraph marks the field(s) that uniquely identify its entities. `type User @key(fields: "id")` tells the composition engine: "if you have a `User.id`, you can ask the Users subgraph to resolve any `User` field." This is how cross-subgraph references work — not foreign keys in a shared DB, but a protocol: "pass me the key, I'll give you the data."

**The query plan.** When the gateway receives a query, it builds a **query plan** — a directed graph of subgraph fetches, sequenced by data dependencies. Fetching `products` is independent; fetching each product's `owner` depends on having `ownerId` first; fetching `reviews` is parallel with the owner fetch if there's no dependency between them. The gateway issues these fetches, receives JSON fragments, and merges them into one response tree matching the client's selection set.

**`@external` and entity representations.** When the Products subgraph says `owner: User! @external`, it means "I reference this type but I don't own it." The gateway resolves it by calling the Users subgraph with a special `_entities` query, passing `representations: [{ __typename: "User", id: "u1" }]`. The Users subgraph recognizes this as an entity lookup and returns the fields the gateway needs. The client never sees any of this — it just asked for `owner { name }`.

**Schema composition.** Before any of this runs at query time, the gateway (Apollo Router, Hive Gateway, or a custom router) runs **schema composition**: it reads each subgraph's SDL, validates that `@key` types match across services, checks for conflicts, and produces the supergraph SDL. This is a build-time artifact — which is why a schema registry + schema linting in CI matters: you catch breaking changes before they reach production.

**Ownership.** Each subgraph is **independently deployed**. The Users team ships to production without coordinating with the Products team. Federation is the contract that makes that independence safe.

## Walkthrough

Three in-process "subgraphs" (Users, Products, Reviews) share a Fastify backend for this PoC — in production each would be a separate deployed service.

**Explorer tab.** Four preset queries cover the full resolution surface:
- *All products + owner + reviews* — the gateway hits all three subgraphs: Products for the root list, Users for each `owner`, Reviews for each `reviews`, then Users again for each `review.author`. The Query Plan panel shows every fetch in order, animating them as they resolve.
- *All users + their products* — Users subgraph first, Products subgraph second. Reviews subgraph is never called because the query doesn't select any review fields — the gateway prunes unused fetches from the plan.
- *Single product by @key* — entity lookup by `id`; three fetches: Products → Users (owner) → Reviews, then Users again (review authors).
- *Single user by @key* — two fetches: Users → Products (owned products).

The **Query Plan** panel on the right animates each fetch as it resolves. Each row shows: which subgraph, which operation, and what arguments (the `@key` representations) were passed. The badges at the top show which subgraphs were actually hit — notice that the users query never touches Reviews.

**Schema tab.** The composed supergraph SDL — what clients see and query against. Note `@key` annotations and `@external` fields showing which subgraph owns what.

**Subgraphs tab.** Each subgraph's partial schema, URL (where it would live in production), and the types it owns.

**`server.ts`** implements three routes:
- `GET /schema` — returns the composed supergraph SDL.
- `POST /graphql` — hand-rolled query executor that replicates what a real gateway does: parse the selection set, build the fetch sequence, resolve cross-service references by passing entity IDs between "subgraph" resolvers, merge results.
- `GET /subgraphs` — returns subgraph metadata for the Subgraphs tab.

The query executor deliberately logs every "subgraph fetch" as a `FetchEvent` so the UI can visualize the query plan. Real gateways (Apollo Router) emit this as the `queryPlan` extension on the response — this PoC mirrors that shape.

## Tools

- **Apollo Router** — the production-grade gateway for Apollo Federation; reads the supergraph SDL, builds query plans, and executes them against subgraphs. Use it when you need federation at scale with subscription support, progressive override, and OTEL tracing.
- **Apollo Federation SDL (`@key`, `@external`, `@requires`, `@provides`)** — the declarative contract that tells the composition engine how entities cross subgraph boundaries. Understand these four directives and you can reason about any federated schema.
- **Hive Gateway / GraphQL Mesh** — alternative gateways; Hive Gateway is schema-registry-native, Mesh handles non-GraphQL sources (REST, gRPC) in the mesh, useful when subgraphs aren't all GraphQL.
- **Apollo Rover CLI** — the tool for schema composition (`rover supergraph compose`) and schema checks (`rover graph check`). Use in CI to catch breaking changes before they reach the gateway.
- **Apollo Studio / Hive Schema Registry** — stores published subgraph schemas, runs composition, tracks schema history, and surfaces breaking-change diffs on every PR. The schema registry is the deployment gatekeeper.
- **`rover dev`** — runs a local supergraph from subgraph SDL files without a running schema registry; use it while developing a new subgraph in isolation.
- **Apollo Sandbox / GraphiQL** — browser IDE for exploring the supergraph; use the Query Plan tab in Sandbox to see the exact fetch sequence the gateway would execute for your query.
- **Chrome DevTools → Network** — inspect the single request to the gateway vs what you'd need without federation (N separate XHRs); confirms the gateway is the only HTTP hop the client makes.
- **Fastify** — the HTTP server for both the gateway and each subgraph in this PoC; in production each subgraph runs as its own Fastify/Express/whatever service.
- **Zod** — validates the GraphQL request body (`{ query, variables }`) at the gateway edge so malformed requests are rejected before the query planner runs.
- **curl / HTTPie** — test federation behavior directly: `curl -X POST .../graphql -d '{"query":"{ products { owner { name } } }"}` and inspect the `extensions.queryPlan` field to see the fetch sequence without the UI.
