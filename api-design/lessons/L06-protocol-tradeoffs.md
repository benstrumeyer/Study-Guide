# Protocol choice: REST vs gRPC vs GraphQL

> Three very different answers to the question "how should two programs talk to each other?" — and the real tradeoff isn't which one is best; it's which one fits your situation.

## Intuition

Imagine three restaurants.

**REST** is a diner with a menu. You walk in, say "give me table 5's order" (GET /orders/5) or "add an item to table 5" (POST /orders/5/items). The menu is standardized — every waiter knows that GET means "fetch" and POST means "add." Anyone walking in off the street can figure out how to order.

**gRPC** is a military-grade radio channel. Before anyone transmits, both sides agree to a codebook (a Protobuf `.proto` schema). Every message is compressed into binary frames and routed over a persistent multiplexed connection. You can't tune in casually — you need the codebook — but when you're sending ten thousand messages per second between services you know, that's exactly right.

**GraphQL** is a custom-order chef. You hand in a query that describes the *exact* shape of data you want — "give me just the title and author, not the full book object" — and the server assembles it. Useful when many different clients (mobile, web, partner API) each need a different slice of your data model.

## What's actually happening

### REST

REST is a *style* built on top of HTTP, not a protocol. It uses HTTP's uniform interface deliberately:

- **URL = resource identity** (`/books/42` is always that book)
- **Verb = operation** (GET fetches, POST creates, PUT replaces, DELETE removes)
- **Status codes carry semantics** (200 OK, 201 Created, 404 Not Found, 409 Conflict)
- **Stateless** — each request carries full context; the server keeps no client session

Because REST rides plain HTTP, every cache layer (browser, CDN, reverse proxy) already knows how to handle it: a `GET` with a `Cache-Control` header just works. This is REST's killer advantage for public APIs. The cost: you over-fetch (the server decides what fields come back) and related data needs multiple round-trips.

### gRPC

gRPC is a binary, contract-first RPC framework from Google. Its mental model:

- **Schema-first:** You define your API in a `.proto` file. The compiler generates client stubs and server skeletons in any language. Types are enforced at compile time — you can't send a field that doesn't exist in the schema.
- **Protobuf encoding:** Messages are serialized to compact binary, not JSON. A typical Protobuf message is 2–10× smaller than equivalent JSON.
- **HTTP/2 transport:** HTTP/2 multiplexes many streams over one connection. gRPC uses this for four streaming modes: unary, server-streaming, client-streaming, bidirectional streaming. This is why gRPC is the go-to for internal microservice calls — especially when you need real-time data flowing between services.
- **No URL-per-operation:** All calls POST to a single endpoint (`/PackageName.ServiceName/MethodName`). URLs are not meaningful to humans; the schema is.

The cost: binary + HTTP/2 means you can't just `curl` it. You need a `.proto` file and a generated client. Browser support requires a proxy (gRPC-Web).

### GraphQL

GraphQL decouples the data graph from how clients consume it:

- **Single endpoint:** everything goes through `POST /graphql` (or `GET` for queries).
- **Client-driven shape:** the client writes a query that names exactly the fields it needs — `{ book(id: 42) { title author } }`. No over-fetching.
- **Strongly typed schema** (SDL): introspectable at runtime; `__schema` queries give you the full type system. Tools like GraphQL Code Generator produce typed hooks.
- **N+1 gotcha:** because clients can nest arbitrarily deep (`books { author { country { population } } }`), a naive resolver hits the database once per item. The standard fix is *DataLoader* — batch + cache all DB calls in a single request tick.

The cost: HTTP-level caching breaks (mutations look like POST queries). Client-side caching is complex — you need a normalized cache like Apollo's InMemoryCache. Overkill for simple CRUD; the right tool when many clients with different data needs consume the same backend.

### OpenAPI + typed codegen

For REST, OpenAPI (formerly Swagger) is the machine-readable contract equivalent to a `.proto` file. You write (or generate) a YAML/JSON spec describing every path, parameter, and response shape. Tools like `openapi-typescript` turn that into TypeScript types at build time; `openapi-fetch` wraps `fetch` with those types so every call is checked at compile time. You get gRPC-style type safety with standard HTTP semantics.

## Walkthrough

This PoC exposes the **same book catalogue** over two surfaces so you can compare them directly.

**Server (`server.ts`).** Fastify mounts all routes under `/api/pocs/api-design.L06`:

- *REST surface* (`/rest/*`): `GET /rest/books`, `GET /rest/books/:id`, `POST /rest/books`. Each uses an appropriate HTTP verb and status code. A `GET /rest/openapi.json` endpoint returns the OpenAPI 3.0 spec — the codegen artefact.
- *RPC surface* (`/rpc`): a single `POST /rpc` that accepts `{ method, params }`. Three methods mirror the REST operations: `ListBooks`, `GetBook`, `CreateBook`. All responses are wrapped in `{ result }` or `{ error: { code, message } }` — exactly like a gRPC response envelope.
- `POST /reset` restores the catalogue to its seed data.

Zod validates both surfaces. REST returns bare objects with HTTP status codes. RPC always returns HTTP 200 with the error in the body — because the transport layer (HTTP) is separate from the application layer error.

**Client (`Demo.tsx`).** Three tabs:

- **Tradeoffs** — a side-by-side table covering semantics, type safety, caching, network efficiency, and best-fit scenarios across REST, gRPC, and GraphQL.
- **Live** — buttons that fire the actual REST and RPC endpoints. The request log shows the protocol, operation, response time in ms, and response size in bytes side by side. Notice REST uses different URLs and verbs; RPC always hits the same URL with a different method field. Both get the same result — but the *wire format* and *URL semantics* are completely different.
- **OpenAPI Spec** — fetches and displays the live OpenAPI JSON the server is serving, with a callout explaining how `openapi-typescript` would consume it to produce a typed client.

**Key observation:** the RPC surface returns `{ result: [...] }` where REST returns `[...]` directly. In real gRPC the wrapper is the Protobuf message; here it's JSON, but the contract is the same. The single-endpoint model means HTTP caching on the RPC surface is impossible — every call is a `POST`.

**Creating a book:** fill in the fields and click `POST /books` (REST) or `CreateBook()` (RPC). Both add to the shared in-memory catalogue. This shows the same backend operation expressed in two idioms.

## Tools

- **Fastify** — HTTP server; use it to register REST routes (path + verb) and the unified `/rpc` POST route.
- **Zod** — validates request bodies for both surfaces, including the RPC envelope's `method` enum; catches bad inputs at the boundary.
- **openapi-typescript** — in a real project, run `npx openapi-typescript openapi.json -o types.ts` to generate TypeScript types from the OpenAPI spec; zero-runtime compile-time safety for REST clients.
- **openapi-fetch** — a tiny fetch wrapper that takes the generated types and gives you a fully-typed `client.GET('/books/{id}', …)` call.
- **Protobuf / protoc** — the `.proto` compiler for real gRPC; generates client stubs and server skeletons from a schema file.
- **grpc-js** — the Node.js gRPC runtime; the production equivalent of the `/rpc` endpoint in this PoC.
- **curl / HTTPie** — smoke-test REST routes directly (`curl -X POST /rest/books -d '{"title":…}'`) and poke the RPC endpoint with a method field.
- **Chrome DevTools → Network panel** — compare REST vs RPC requests: REST shows different URLs and methods; RPC always shows `POST /rpc` with a method field in the payload. Inspect `Content-Type: application/json` headers and response sizes.
- **Apollo Studio / GraphQL Playground** — introspect and query a GraphQL endpoint interactively; the equivalent of curl for GraphQL.
- **Postman / Insomnia** — save REST and RPC call collections to quickly re-test the API as it evolves.
