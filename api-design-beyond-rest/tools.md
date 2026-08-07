# API Design Beyond REST: Tools

> The staff engineer's instrument panel for GraphQL, gRPC, and tRPC — what to reach for when a contract misbehaves, and what to wire up long before it does.

Every paradigm in this guide ships its own toolbox, and the tools are not interchangeable because the *contracts* aren't. A GraphQL problem is a query-shape problem; a gRPC problem is a wire-and-schema problem; a tRPC problem is a TypeScript-build problem. The staff move is knowing which lens each instrument gives you — and, crucially, which question it *can't* answer — so you don't burn twenty minutes pointing a protobuf tool at a resolver bug. This page is the panel. Read [concepts.md](./concepts.md) first if the vocabulary (resolvers, field tags, inferred types, connections) isn't yet second nature; the tools only make sense once you know what they're measuring.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **GraphQL introspection / schema explorer** (GraphiQL, Apollo Studio, Playground) | "What can this graph actually do, and what's the exact shape of a type?" | Onboarding to an unfamiliar graph; verifying a field exists before you blame the client |
| **Per-request query tracing** (Apollo-style field timing, OpenTelemetry spans per resolver) | "Which resolver in this tree is slow, and is it an N+1?" | Any GraphQL latency complaint; confirming a DataLoader is actually batching |
| **DataLoader instrumentation** (batch-call counters, per-request logs) | "How many backend calls did one query issue?" | Suspected N+1; validating a batching fix before and after |
| **Query cost / depth analyzer** | "Can a single request do unbounded work?" | Before exposing a graph publicly; investigating a load spike from one client |
| **`grpcurl` + server reflection** | "What does this gRPC service expose, and what does it return for this call?" | Poking a service by hand with no generated client; reproducing a bad RPC |
| **`buf` (lint + breaking-change detection)** | "Is this `.proto` change going to break existing callers?" | Every proto PR; gating schema evolution in CI |
| **HTTP/2 wire inspection** (Wireshark, proxy logs, `curl --http2`) | "Is this a framing/transport problem or an application problem?" | gRPC calls that fail before your handler runs; gRPC-Web bridge issues |
| **TypeScript compiler (`tsc --noEmit`)** | "Does the client still agree with the server's contract?" | tRPC — this *is* the contract check; run it in CI as a hard gate |
| **Load generator** (k6, Vegeta, ghz for gRPC) | "How does this contract behave under concurrency, not on my laptop?" | Before launch; reproducing a prod-only slowdown |
| **Schema/contract registry + contract tests** | "Did a producer ship a change no consumer agreed to?" | Any multi-team boundary; federated GraphQL governance |

---

## Core tools, deeply

### GraphQL introspection and the schema explorer

**What it is.** GraphQL's schema is queryable *as data* — the same server that answers `user { name }` will answer a query about its own types. Tools like GraphiQL, Apollo Studio, and the various Playground UIs ride that introspection to render an autocompleting, self-documenting explorer over any graph.

**How a staff engineer actually uses it.** Not as a query scratchpad — as the *first* stop when a client team reports "the API is wrong." Nine times out of ten the schema explorer settles the argument in thirty seconds: the field is nullable and they assumed non-null, or the field they're asking for was deprecated two releases ago, or the type is a union and they forgot the inline fragment. You use introspection to move the debate from "your server is broken" to "here is the contract, here is line where your query diverges from it." You also diff introspection output across environments — staging exposes a field prod doesn't — to catch deploy skew before it becomes an incident.

**One power move.** Snapshot the introspection result into version control and diff it in CI. A schema diff is a *contract* diff; a field going from `String!` to `String`, or a field disappearing, shows up as a reviewable line instead of a runtime surprise a client discovers for you.

**Blind spot.** Introspection tells you the *shape* of the contract, never the *behavior* behind it. It cannot tell you a resolver is slow, that it's issuing an N+1, that it returns stale data, or that it throws under a specific argument. The schema can be flawless and every resolver behind it on fire.

### Per-request query tracing

**What it is.** Instrumentation that records, for a single GraphQL operation, how long each field's resolver took and how the execution tree unfolded — Apollo's field-level timing, or OpenTelemetry spans emitted per resolver.

**How a staff engineer actually uses it.** GraphQL latency is deceptive because one endpoint hides a tree of work. Averages lie: the p50 is fine and one nested field is melting at p99. You pull the trace for a slow operation and read the flame shape. The tell for an N+1 is unmistakable — the same child resolver fires dozens of times, sibling by sibling, each with its own backend span, instead of once. You're not looking at total time first; you're looking at *fan-out*. That distinction is what separates "the database is slow" (scale the DB) from "we forgot to batch" (add a loader).

**One power move.** Tag each trace with the operation name and the client that sent it. When one mobile release starts hammering a expensive field, you can attribute the load to a specific caller and go fix (or rate-limit) it, rather than staring at aggregate graphs.

**Blind spot.** Tracing shows you *where* time went, not *why the shape is legal*. It won't tell you the query was allowed to be that deep in the first place — that's a cost-analysis concern — and it won't tell you whether the expensive query is one a real client actually needs or an accident you could persist away.

### DataLoader instrumentation

**What it is.** The batching layer from the N+1 rung ([L04](./lessons/L04-resolvers-and-the-n-plus-one-problem.md)), plus the counters and logs that prove it's working.

**How a staff engineer actually uses it.** A DataLoader that isn't batching is worse than none — it adds a caching layer and the appearance of a fix while still issuing N calls. So you don't trust that the loader helped; you *count*. Instrument the backend call site, run the query for N=50, and read the number. Two calls means the batch fired. Fifty-one means the loader is being constructed per-field instead of per-request, or you're awaiting inside the loop and defeating the tick-based collection. The count is the ground truth; the code review is the hypothesis.

**One power move.** Assert the call count in a test. "Fetching 50 users with posts issues exactly 2 backend calls" is a regression test that will fail the day someone refactors the resolver and reintroduces the N+1 — which is exactly the day it's cheapest to catch.

**Blind spot.** A loader batches within a *single request tick*. It says nothing about load *across* requests — a hundred concurrent clients each issuing their well-batched 2 calls still means 200 calls. Per-request batching and cross-request caching are different problems; the loader solves only the first.

### `grpcurl` and server reflection

**What it is.** `grpcurl` is the `curl` of gRPC — a command-line client that can call a service by hand. Paired with server reflection (the service advertising its own schema), it lets you list methods, describe message types, and invoke an RPC without generating a stub or writing any code.

**How a staff engineer actually uses it.** When a service-to-service call is failing, the first question is *which side is wrong*. `grpcurl` lets you cut the client out entirely: hit the server directly with a known-good payload. If your hand-crafted call succeeds, the server is fine and the bug is in the calling service's stub, config, or serialization. If it fails the same way, you've isolated it to the server. It's also how you reproduce a bad RPC from a bug report — you reconstruct the exact call and watch the failure in a controlled place. Because protobuf is binary and unreadable on the wire, reflection-driven tooling is often the *only* way to see what a service actually accepts without cracking open its `.proto`.

**One power move.** Use it against production replicas (read-only calls) to confirm the deployed contract matches the `.proto` in your repo. Reflection reports what's *actually running*, which catches the "we shipped an old build" class of incident that a repo diff never will.

**Blind spot.** It speaks native gRPC. It will not reproduce a *browser's* experience, because browsers don't speak native gRPC — they go through gRPC-Web or a Connect-style proxy ([L07](./lessons/L07-grpc-at-the-edges.md)). A call that works in `grpcurl` and fails from the browser is a translation-layer bug, and this tool is blind to it by construction.

### `buf` — proto linting and breaking-change detection

**What it is.** A modern toolchain for Protocol Buffers whose two load-bearing capabilities are a linter (style and correctness rules over `.proto` files) and a breaking-change detector that compares a proposed schema against a baseline and flags anything wire-incompatible.

**How a staff engineer actually uses it.** The whole gRPC contract rests on a rule from [L07](./lessons/L07-grpc-at-the-edges.md): never reuse or renumber a field tag, never change a type incompatibly, remove only via `reserved`. Humans forget this under deadline pressure. `buf`'s breaking-change check makes forgetting impossible to merge — you wire it into CI against the previous release, and a PR that renumbers a field or recycles a tag fails the build with the exact violation named. This is the difference between treating the `.proto` as "just a file" and treating it as a versioned contract with an enforced ledger. The staff engineer doesn't rely on the reviewer catching the tag reuse; they make the machine catch it every time.

**One power move.** Baseline the breaking-change check against the *last released* schema, not the previous commit. What matters isn't whether you changed the file since yesterday — it's whether the change breaks a caller running the version that's actually deployed.

**Blind spot.** It validates the *schema's* evolution rules, not your *semantics*. Adding a field is wire-safe, so `buf` passes it — but if old servers now silently ignore a field the new client considers required, that's a behavioral break the tool cannot see. Wire-compatible and behavior-compatible are not the same promise.

### The TypeScript compiler as the tRPC contract check

**What it is.** For tRPC there is no `.proto`, no SDL, no registry — the contract *is* the inferred types flowing from server to client through the shared build ([L08](./lessons/L08-trpc-end-to-end-type-safety.md)). Which means the contract-checking tool is `tsc` itself.

**How a staff engineer actually uses it.** You stop thinking of type-checking as a dev-time nicety and start treating `tsc --noEmit` as the *contract test suite*. Change a procedure's return type on the server, and every client call site that's now wrong is a compile error — but only if something actually runs the compiler across the whole monorepo. So the staff move is making that run a hard, non-skippable CI gate over the entire workspace, not per-package. The moment someone can merge with the client and server type-checked in isolation, the guarantee evaporates and you're back to runtime surprises tRPC exists to prevent.

**One power move.** Fail CI on the *first* type error across the shared build, and never let `// @ts-expect-error` or `any` sit unreviewed at a boundary call site — each one is a hole punched straight through the only contract you have.

**Blind spot.** Inferred types vanish at runtime. The compiler guarantees the shape *your code* sees; it guarantees nothing about the *bytes an attacker sends*. tRPC input still needs runtime validation at the boundary, and `tsc` will happily green-light a procedure that trusts unvalidated input. Type safety is not input safety.

### Load generators and contract-testing registries

**What they are.** A load generator (k6, Vegeta for HTTP, `ghz` for gRPC) drives realistic concurrency at a contract; a contract-test/registry setup verifies that what a producer publishes matches what consumers agreed to consume.

**How a staff engineer actually uses them.** The laptop lies — batching, connection pooling, HTTP/2 multiplexing, and cache behavior all look different at one request than at a thousand. Before a boundary ships, you drive it under concurrency and watch for the failure that only appears there: connection exhaustion, a loader that batches per-request but overwhelms the DB across requests, a streaming RPC with no backpressure. The registry side answers a different question — in a multi-team or federated-GraphQL world ([L10](./lessons/L10-paradigm-selection-and-federation.md)), it catches a producer shipping a change no consumer signed off on, *before* the consumer finds out in production.

**One power move.** Run the contract test in the *producer's* pipeline, gated on the consumers' expectations. The team making the change is the team that should be blocked by it — that's what turns "schema governance" from a wiki page into an enforced policy.

**Blind spot.** Load tests tell you about the traffic *you modeled*. The incident is usually the traffic you didn't — the pathological query, the one client that retries in a tight loop, the fan-out you never simulated. A green load test is evidence, not a guarantee.

---

## Choosing under pressure

**"A client says the API returns the wrong data."** Introspection / schema explorer *first*. Settle whether the contract even promises what they expect before you touch server code. Most of these end at the schema. Only if the shape is correct do you move to tracing (is a resolver returning stale or partial data?).

**"GraphQL is slow."** Per-request tracing first, to read the fan-out shape. If you see a repeated child resolver, it's an N+1 — jump to DataLoader instrumentation and count calls. If you see one genuinely slow resolver, it's a backend/query problem, not a batching one, and the GraphQL tools have done their job by pointing you out of GraphQL.

**"A gRPC call is failing between two services."** `grpcurl` first, to isolate which side. Hand-call the server: success means the caller's stub/config is wrong; same failure means the server is. Only reach for HTTP/2 wire inspection if the call fails *before your handler runs* — that's a transport or framing problem, not application logic.

**"A schema change might break someone."** For gRPC, `buf` breaking-change detection against the last release. For tRPC, `tsc` across the whole build. For GraphQL, an introspection diff plus consumer contract tests. In every case the tool runs in CI so the answer arrives *before* merge, not after deploy.

---

## Setup that pays rent

The staff insight is that the incident is not the time to add the instrument — under pressure you get the data you wired up in calm. Configure these *before* you need them:

- **Per-resolver tracing, always on in staging and sampled in prod.** When the latency complaint arrives, you want to pull an existing trace, not deploy instrumentation into a fire. A resolver tree with no timing data is a black box exactly when you can least afford one.
- **DataLoader call-count assertions in the test suite.** Encode "this query issues N backend calls" as a test the day you fix an N+1, so the regression fails in CI forever after instead of in prod once.
- **`buf` breaking-change detection as a required CI check**, baselined against the released schema. The tag-space ledger only holds if the machine guards it; a human reviewer will eventually wave through a renumber.
- **`tsc --noEmit` over the entire monorepo as a non-skippable gate.** tRPC's whole guarantee is that the compiler catches boundary breaks — which is worthless if the compiler isn't run across both ends together on every change.
- **Schema snapshots (introspection JSON, `.proto` files, tRPC router types) in version control**, diffed in CI. A contract change you can *review as a diff* is a contract change that can't surprise you.
- **Query cost and depth limits configured before public exposure**, not after the first abusive query. The mitigations from [L05](./lessons/L05-graphql-operational-reality.md) are cheap to add on day zero and frantic to add mid-incident.
- **Reflection enabled on internal gRPC services** (and deliberately *disabled* on public ones) so `grpcurl` works the moment you need to hand-probe a service.

The pattern across all of these: the tool that saves the incident is the one you installed when nothing was wrong. Instrument the contract while it's calm, and debugging becomes reading data instead of hunting for it.

---

## See also

- [debug.md](./debug.md) — the staff-level debugging playbook that puts these instruments to work
- [concepts.md](./concepts.md) — the concept ladder these tools measure against
- [contract-testing](../contract-testing/_index.md) — deeper on producer/consumer contract verification across a boundary
- [backend-performance](../backend-performance/_index.md) — the profiling and latency reasoning behind the tracing tools
- [distributed-systems](../distributed-systems/_index.md) — why the wire, retries, and partial failure make these contracts hard
