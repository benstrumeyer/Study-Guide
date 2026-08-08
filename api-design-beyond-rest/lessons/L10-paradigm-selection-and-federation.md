# Paradigm Selection and Federated Architecture

> **Contract paradigm is a per-boundary decision, not a per-company religion**: the architect's job is to match the right protocol to each seam in the system, then compose those seams safely.

**Tier:** Master  ·  **Lesson handle:** A one-page architecture memo assigning a paradigm per boundary with criteria-based rationale, plus a staged migration plan for one boundary — written so no client breaks.

---

## Intuition

Think about how a city builds its roads.

A city does not pave every street the same way. The interstate highway between two distant cities is wide, fast, strictly one-directional, and optimized for bulk movement — trucks, buses, high-volume traffic at regulated speeds. Getting on or off requires a proper on-ramp; you cannot just pull over and wander. That highway is your **gRPC channel** between internal services: typed, binary, high-throughput, not welcoming to casual visitors.

The downtown grid is different. The streets are finer-grained, they run in multiple directions, and the same intersection serves a delivery van, a tourist on a bicycle, a pedestrian who just wants to cross, and a food truck that needs to park for twenty minutes. Drivers decide their own routes by consulting the map rather than following a fixed schedule. That flexible, self-describing urban grid is your **GraphQL layer**: many different clients (the web dashboard, the mobile app, the operations team's internal tool) each take exactly the route they need through the same city, and the city does not need to know which buildings each visitor cares about before they arrive.

Two houses that share a private driveway have something different still. They both own it, they both maintain it, they know each other, they can change the surface material on a Tuesday afternoon without notifying the city. No curb cuts, no permit process, no signage for strangers. That private driveway is your **tRPC connection** between a Next.js front end and the Node.js API it owns in the same monorepo: no schema file, no code generation, just TypeScript types flowing end-to-end because both ends are the same team's code.

And then there are the well-marked public streets that every visitor already knows how to use — standard lanes, standard signs, predictable behavior. Your partners do not want to install a gRPC stub to call your billing endpoint; they want to send an HTTP request and get JSON back. That is **REST**: familiar, well-documented, cacheable, and appropriate wherever you are publishing to the world and do not control the client.

A city that paved everything as interstate highway would be unusable for pedestrians. A city that turned every road into a pedestrian plaza would grind cargo to a halt. The senior architect's job is not to pick one road type and apply it everywhere. It is to draw the right road on each part of the map, then design the interchanges — the seams where one type meets another — so traffic can cross between them without crashing.

---

## What's actually happening

### Per-boundary decision, not per-company

The most common mistake at the architect level is framing the question as "which API technology should we use?" when the question should be "which technology fits *this particular boundary* and what are the explicit criteria driving that fit?"

A boundary is any seam in the system where two things talk to each other: a mobile app talking to a backend, two microservices talking to each other, a third-party partner calling your platform, a web dashboard talking to a BFF (backend-for-frontend). Each boundary has its own character. The clients are different, the latency tolerances are different, the teams involved are different, the caching behavior matters differently.

Heterogeneous architecture — using different paradigms at different boundaries — is not a sign of indecision. It is the correct response to a heterogeneous system. The architect earns their role by having a principled written rationale for each choice rather than drifting toward "we use GraphQL everywhere" because someone on the team went to a GraphQL conference.

### The decision criteria

Before scoring a boundary, you need a consistent set of criteria. These are the dimensions that actually change the answer:

**Client diversity.** Are there one or two clients that you own entirely, or are there many clients with very different data needs that you do not control? High client diversity pushes toward GraphQL — each client can select exactly what it needs without you shipping a new endpoint. Low client diversity (two internal services, both written in Go) does not need that flexibility and pays an unnecessary cost for it.

**Latency budget.** How tight is the performance requirement? A real-time game server, a trading system, a high-frequency internal service-to-service call — these want gRPC's binary framing, HTTP/2 multiplexing, and the absence of JSON parsing overhead. A public-facing web endpoint where the bottleneck is a database query and fifty milliseconds of extra serialization cost is invisible? That latency budget is loose enough that the protocol choice does not dominate.

**Team language homogeneity.** gRPC's code generation story works beautifully when both services are in the same language, or at least when you can maintain the stub libraries in a controlled set of languages. If your consumer is a browser JavaScript app, gRPC-Web adds a proxy translation layer and operational complexity. If your consumer is an unknown public partner who might be writing Python, Ruby, or Kotlin, the stub distribution problem is severe. tRPC requires TypeScript on both ends in a shared build — valuable inside a monorepo, a non-starter across team boundaries.

**Caching needs.** GraphQL loses HTTP caching almost entirely — every query hits the same POST endpoint with a different body, and CDNs cannot cache by body. REST over GET requests with stable URLs can be cached aggressively at every layer. gRPC over HTTP/2 is connection-oriented and not designed for CDN caching. If you are building a read-heavy public API where CDN caching is a meaningful cost and latency optimization, REST wins this criterion clearly.

**Public vs. internal.** Public boundaries need to be approachable by partners who use tools, languages, and conventions you cannot predict. REST is the universal adapter. Internal boundaries, where you own both ends and can mandate tooling, can afford the tighter contracts of gRPC or the zero-ceremony simplicity of tRPC.

**Streaming requirements.** Does this boundary need to push a continuous stream of data? gRPC's four call types — unary, server-streaming, client-streaming, and bidirectional streaming — are first-class. GraphQL subscriptions exist but they require WebSocket or SSE infrastructure on top of your existing server and are operationally heavier to run reliably. REST over long-polling is the most awkward option.

**Operational maturity.** Federation, schema governance, per-field tracing on GraphQL resolvers, and protobuf schema evolution all require operational investment. A three-person team shipping fast does not need a federated supergraph. A team of twenty with six independent service owners absolutely does. Match the operational complexity to what the team can actually sustain.

### Typical assignments and why

These are patterns that appear repeatedly across real organizations, not rules:

The **web dashboard** and **mobile app** calling a core platform commonly get a **GraphQL layer** at the boundary. Client diversity is high (mobile wants different fields from web), the development team changes the UI frequently and does not want to coordinate new REST endpoints for each screen, and the schema acts as a living contract that lets frontend and backend evolve semi-independently.

**Service-to-service calls** inside a backend — between the payments service and the fraud service, between the inventory service and the shipping service — commonly get **gRPC**. Both ends are owned by engineering, the teams can coordinate on protobuf schemas, latency matters, and the binary contract catches breaking changes at compile time rather than at runtime.

The **BFF and its collocated frontend** in a TypeScript monorepo commonly use **tRPC**. No schema file to maintain, no codegen step, refactors propagate instantly because TypeScript's type system catches breakage at the IDE. The constraint is total: this only works when both ends are TypeScript and in the same build.

The **public partner API** — the one your enterprise customers' engineering teams call — commonly stays **REST**. It is the interface you document publicly, version explicitly, and support for years. Partners are unlikely to generate gRPC stubs or understand GraphQL introspection. A well-designed REST API over HTTPS with clear versioning is the most universally accessible contract you can offer.

### Seams between paradigms

A heterogeneous architecture creates a new problem: the seams between paradigms. The most common seam in a mature product organization is a **GraphQL gateway sitting in front of gRPC services**.

The reasoning is natural: your backend services have migrated to gRPC for performance and typed contracts between service teams, but your web and mobile clients want the flexibility of GraphQL. The gateway acts as a translation layer — it receives GraphQL queries, fans them out to the appropriate gRPC services (sometimes batching via DataLoader to solve the N+1 problem), assembles the results, and returns the shaped JSON the client asked for. The client never knows that downstream services speak a different protocol.

This pattern works well. Its cost is that the gateway becomes a piece of infrastructure you operate and tune. It adds a network hop, it adds a layer where errors can originate, and its failure modes are distinct from both GraphQL and gRPC. You must instrument it carefully so you can distinguish "this resolver is slow" from "the gRPC service it calls is slow."

```typescript
// Gateway resolver — a GraphQL field backed by a downstream gRPC call
const resolvers = {
  Query: {
    account: async (_parent, { id }, { loaders }) => {
      // Batched across the request; see rung 4's DataLoader pattern
      return loaders.accountById.load(id);
    },
  },
};

// One gRPC unary call per batch, not one per resolver invocation
async function batchGetAccounts(ids, grpcClient) {
  const { accounts } = await grpcClient.batchGetAccounts({ ids });
  return ids.map(id => accounts.find(a => a.accountId === id));
}
```

### GraphQL federation — teams own subgraphs, a gateway composes a supergraph

When a single GraphQL schema grows large enough that multiple teams are contributing to it, you hit a coordination problem. Everyone is editing the same file (or the same codebase), naming conflicts emerge, and the team that owns the User type is blocking the team that owns the Order type.

Federation solves this by splitting the schema into **subgraphs**. Each subgraph is an independently deployable service that owns a portion of the overall type space. A team that owns billing owns the Billing subgraph; a team that owns inventory owns the Inventory subgraph. Each subgraph publishes its own SDL.

A **gateway** (also called a router in some implementations) pulls together all the subgraph schemas and composes them into a single **supergraph** — the unified schema that clients query against. When a query arrives, the gateway plans which subgraphs to call, fans out the requests, and assembles the result. To the client, there is one endpoint and one schema; the federation machinery is invisible.

Subgraphs can reference each other's types through entity resolution. If the Order subgraph needs to include a User object, it does not duplicate the User type — it declares a reference to the User entity, and the gateway knows to call the User subgraph to resolve those fields. This is the mechanism that lets the supergraph feel unified even though its data lives across independent services.

### The costs of federation

Federation is powerful and genuinely complex. The costs are real and deserve explicit treatment:

**The composition layer is new infrastructure.** The gateway is a new service to deploy, operate, and monitor. It has its own failure modes: if the gateway crashes, all clients lose access even if every subgraph is healthy.

**Cross-team schema governance becomes mandatory.** Without governance, teams will independently name a type `User` in one subgraph and `Account` in another when they mean the same concept. They will deprecate fields without communicating to consumers. They will make breaking changes on Friday afternoons. A federated architecture requires a schema governance process: agreed naming conventions, a deprecation policy with enforced timelines, a review step when a subgraph schema changes, and tooling that checks composition before deployment.

**Shared types are politically hard.** When two teams both need to extend a core entity — say, both the Analytics team and the Billing team need to add fields to the User type — there are ownership questions. Who is the source of truth? Who approves changes? Who is on call when that entity's resolver fails? These are organizational questions that technology cannot answer, only surface.

**New failure modes.** A field resolution error in one subgraph produces a null in the response for fields owned by that subgraph, while fields owned by other subgraphs succeed. Debugging a partial failure in a federated graph requires tracing across multiple services and understanding which subgraph owns which field. Per-field distributed tracing is not optional — it is the only way to make this debuggable.

### Staging a contract migration so no client breaks

At some point you will need to migrate a boundary — moving a REST endpoint to GraphQL, moving a service-to-service REST call to gRPC, or moving a monolith's internal calls out to a new service. The cardinal sin of migrations is the hard cutover: flipping a switch and turning off the old interface on the same day the new one goes live.

Clients break. Partners break. Mobile app versions that have not been updated break. The hard cutover is the engineering equivalent of demolishing a bridge while people are still crossing it.

The safe pattern has five stages:

**Stage one: parallel run.** Bring the new contract online alongside the old one. Both exist simultaneously, both return correct responses. No client is yet required to change. This gives you time to build confidence in the new implementation and to communicate the migration to consumers.

**Stage two: deprecation with a communicated timeline.** Mark the old contract as deprecated — using `@deprecated` on a GraphQL field, adding a `Deprecation` header to a REST response, or sending an explicit notice to partner developers. Set a public end-of-life date. Six months is a common minimum for public-facing APIs; internal APIs can move faster if team communication is good. The timeline should be conservative enough that even slow-moving consumers can plan and ship.

**Stage three: telemetry-gated monitoring.** Instrument both the old and new interfaces. Watch which clients are still hitting the old interface, at what volume, and how recently. You want hard evidence that traffic on the deprecated interface is declining toward zero before you consider cutting it over. Assertions like "the mobile team said they deployed the new version" are not sufficient — your telemetry is the authoritative signal.

**Stage four: active outreach to long tail.** As the end-of-life date approaches, identify clients still calling the deprecated interface from your telemetry and reach out to the teams responsible for them. Some will have forgotten. Some will be stuck on an old mobile release. Some will be surprised to hear there is a new version. This is an operations step, not an engineering step — it requires communication, not code.

**Stage five: cutover only when safe.** Retire the old interface only after telemetry shows negligible traffic and you have no outstanding unresolved consumer concerns. Keep it in a disabled but recoverable state for a window after the nominal end-of-life date in case you missed something. Delete it only after that grace period.

### The architect writes both the decision memo and the migration plan

The deliverable at this rung is not code. It is two documents:

The **architecture decision memo** captures, for each boundary in the system, which paradigm was chosen and exactly why. It names the criteria that drove the decision, scores the boundary against those criteria, and states the rationale in plain language. This document is valuable for the same reason that any written decision is valuable: it forces precision, it can be reviewed and challenged, and in eighteen months when someone asks "why are we using gRPC here?", the answer exists.

The **migration plan** captures the staged rollout for moving one boundary from its current contract to its target contract. It names the parallel-run period, the deprecation timeline, the telemetry signals that gate each stage, and the responsible teams at each step. It is not a project plan with Gantt charts — it is a clear decision framework for when to proceed and when to stop.

Together, these two documents are what distinguishes a senior architect from an engineer who has an opinion about protocols.

---

## The workflow (copy this)

**Step 1: Enumerate every boundary.**
List every seam in the system where two things exchange data. Include: mobile app ↔ backend, web dashboard ↔ backend, service A ↔ service B, partner integration ↔ your API, internal tooling ↔ your API. Don't skip the ones that seem obvious.

**Step 2: Score each boundary against the criteria.**
For each boundary, explicitly score these dimensions: client diversity (low / medium / high), latency budget (tight / moderate / loose), team language homogeneity (homogeneous / mixed), caching needs (critical / nice-to-have / unimportant), public vs. internal, streaming requirements (yes / no), operational maturity of the team.

**Step 3: Assign a paradigm with written rationale.**
Based on the scoring, assign REST, GraphQL, gRPC, or tRPC to each boundary. Write one paragraph per boundary explaining which criteria dominated the decision. If the criteria point in conflicting directions, name the conflict and explain which criterion you weighted most heavily and why.

**Step 4: Identify seams needing a gateway or bridge.**
If adjacent boundaries use different paradigms (e.g., a GraphQL layer in front of gRPC services), name the seam, describe the translation layer, and note its operational requirements and new failure modes.

**Step 5: For any boundary being migrated, design the full staged plan.**
Name the current state and target state. Design the parallel-run period (how long, what both contracts look like). Write the deprecation notice (what you will say, to whom, with what timeline). Name the telemetry signals that gate each transition. Name the responsible team for active consumer outreach in the long tail. Name the grace period after nominal end-of-life before final deletion.

---

## Produce the artifact

```
ARCHITECTURE DECISION MEMO
Project: [Your system name]
Author:  [Name]
Date:    [Date]
Status:  Proposed / Approved

─────────────────────────────────────────────────────────────────────
SECTION 1 — BOUNDARY PARADIGM ASSIGNMENTS
─────────────────────────────────────────────────────────────────────

| Boundary                        | Paradigm   | Key Criteria                            | Rationale                                                                                                                  |
|---------------------------------|------------|-----------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| Mobile app ↔ Core API           | GraphQL    | High client diversity; loose latency    | iOS and Android clients have divergent data needs per screen. GraphQL lets each client select exactly what it needs without new endpoints per view. CDN caching is not critical here; response times are dominated by DB queries, not serialization. |
| Web dashboard ↔ Core API        | GraphQL    | High client diversity; shared gateway  | Web shares the same GraphQL gateway as mobile. Dashboard-specific views are handled via dedicated queries. Single gateway reduces operational surface. |
| Payments service ↔ Fraud service | gRPC      | Tight latency; homogeneous (Go/Go); internal | Sub-5ms p99 budget. Both services are Go. Binary protobuf eliminates JSON parsing overhead. Four-field contract is stable and small. Schema evolution via reserved tags. |
| Inventory service ↔ Shipping service | gRPC  | Internal; streaming requirements        | Shipping subscribes to real-time inventory level changes via server-streaming. gRPC server-streaming is first-class; GraphQL subscriptions would require additional WebSocket infra. |
| Next.js BFF ↔ Node API (same repo) | tRPC   | Monorepo; TypeScript both ends; zero ceremony | No codegen, no schema file. TypeScript types propagate end-to-end. Refactors catch breakage at compile time. Hard constraint: both ends must stay TypeScript in the same build — satisfied today, would require re-evaluation if the backend were extracted. |
| Partner / public API            | REST       | Public; heterogeneous consumers; caching | Enterprise partners write in Python, Ruby, Java — gRPC stubs are a distribution problem. GraphQL introspection is unfamiliar to most integration teams. REST over HTTPS with versioned URLs is universally accessible and CDN-cacheable for read endpoints. |

─────────────────────────────────────────────────────────────────────
SECTION 2 — SEAMS AND GATEWAY TOPOLOGY
─────────────────────────────────────────────────────────────────────

Seam: GraphQL gateway → gRPC services
  - Gateway receives GraphQL queries from mobile and web clients.
  - Gateway resolvers call downstream gRPC services (Payments, Inventory, etc.)
    via generated stubs.
  - DataLoader batching applied at the gateway to prevent N+1 fan-out to gRPC.
  - New failure mode: gateway crash = total client outage even if all services
    are healthy. Mitigations: redundant gateway replicas, health checks,
    per-subgraph circuit breakers.
  - Instrumentation requirement: per-field distributed traces must span gateway
    → subgraph to distinguish slow resolvers from slow downstream services.

─────────────────────────────────────────────────────────────────────
SECTION 3 — STAGED MIGRATION PLAN
Migrating: Public Partner API (REST v1) → GraphQL (for select internal consumers)
─────────────────────────────────────────────────────────────────────

Target state: Internal consumers (web dashboard, mobile) migrate off REST v1
onto the GraphQL gateway. External partners remain on REST indefinitely.

Stage 1 — Parallel run (Weeks 1–4)
  - GraphQL gateway live alongside REST v1. Both return correct responses.
  - Internal consumers begin migrating queries to GraphQL in staging.
  - No client required to change in production yet.
  - Success gate: GraphQL gateway handles 100% of staging traffic with
    error rate < 0.1%.

Stage 2 — Deprecation notice (Week 4)
  - REST v1 endpoints consumed only by internal clients marked @deprecated in
    API documentation.
  - Deprecation header added to REST v1 responses.
  - Internal teams notified with end-of-life date: 12 weeks from today.
  - External partner REST endpoints NOT deprecated — they remain on REST
    permanently.

Stage 3 — Telemetry-gated monitoring (Weeks 4–14)
  - Dashboard: daily volume on deprecated REST v1 endpoints by client.
  - Success signal: internal client traffic on REST v1 at < 1% of peak
    and declining for ≥ 2 consecutive weeks.

Stage 4 — Active outreach (Weeks 10–14)
  - Identify teams still calling REST v1 from telemetry.
  - Direct outreach to engineering leads with remaining volume numbers.
  - Offer migration support / pairing.

Stage 5 — Cutover and grace period (Week 14+)
  - Disable REST v1 endpoints for internal consumers only.
  - 4-week grace period: endpoints return 410 Gone with a migration notice
    rather than being deleted, so stragglers get a clear error rather than
    a silent failure.
  - Final deletion: Week 18, if no active traffic observed in telemetry
    during grace period.
  - Partner REST endpoints: unchanged. Continue operating indefinitely.

─────────────────────────────────────────────────────────────────────
OPEN QUESTIONS / RISKS
─────────────────────────────────────────────────────────────────────
1. Gateway as SPOF: redundancy strategy needs an approved runbook before
   production launch.
2. tRPC boundary: if the Node API is ever extracted to a separate repo or
   team, this boundary must be re-evaluated immediately — tRPC's shared-build
   constraint would be violated.
3. Federation readiness: current architecture is a single GraphQL gateway,
   not a federated supergraph. If the number of contributing teams grows past
   three, revisit federation with full schema governance process in place first.
```

---

## Pitfalls

**Pitfall 1: Standardizing on one paradigm company-wide**
The tell: every API discussion ends with "but we use GraphQL for everything" (or gRPC, or REST). Nobody writes down why a specific boundary fits a specific paradigm — they just cite the company standard.
Fix: Require a written rationale per boundary that names at least three decision criteria and how each scored. "Company standard" is not a criterion. If the standard wins on every real criterion, the rationale will show it — and if it doesn't, the rationale will surface the exception before it becomes a production incident.

**Pitfall 2: Federating before you have multiple teams**
The tell: a two-team organization with a single coherent schema starts splitting it into subgraphs because federation "scales better." The composition layer, schema governance process, and cross-subgraph entity resolution are introduced before there is any coordination problem to solve.
Fix: Defer federation until the coordination problem is real and painful. A monolithic GraphQL schema with clear module directories and code review is far simpler to operate. Add federation when you have distinct teams who cannot safely coordinate schema changes at the pace they need to ship.

**Pitfall 3: Migrating with a hard cutover**
The tell: the migration plan has exactly two dates: launch date (new contract) and end-of-life date (old contract). There is no parallel-run period, no telemetry gate, and no grace period. Consumers are expected to migrate by the EOL date or break.
Fix: Replace hard cutovers with the five-stage staged migration. Accept that some consumers will miss the EOL date — telemetry will tell you who and how much traffic is left. Cut over only when volume is negligible, not on a calendar date.

**Pitfall 4: No schema governance in a federated architecture**
The tell: each subgraph team names types and fields independently. After six months there is a `UserProfile` type, a `User` type, an `AccountUser` type, and a `Member` type — all referring to different aspects of the same real-world entity. Deprecations happen without announcement. Breaking changes ship on Fridays. The gateway composition fails in CI with cryptic errors.
Fix: Establish schema governance before the second subgraph is built. This means: a shared naming convention document, a required review step for schema changes, a deprecation policy with enforced timelines, and tooling that validates composition in CI. It is organizational, not technical — assign an owner.

**Pitfall 5: Ignoring the gateway as a new single point of failure**
The tell: a federated GraphQL gateway is deployed as a single instance with no redundancy, no health checks, and no fallback behavior. When it crashes, every web and mobile client loses the entire API simultaneously — even though every underlying subgraph is healthy.
Fix: Treat the gateway as critical path infrastructure: multiple replicas, health checks, and a runbook for degraded-mode operation. Consider whether the gateway can return cached responses or serve a partial schema when one subgraph is down rather than returning a complete failure.

**Pitfall 6: Choosing by team familiarity instead of criteria**
The tell: a team chooses gRPC because the tech lead used it at a previous job. Another team chooses GraphQL because someone watched a conference talk. Nobody writes down the decision criteria for the actual boundary being built. Eighteen months later, gRPC is serving a public partner API that no partner knows how to call, and GraphQL is serving two internal services that share a codebase and would have been fine with direct function calls.
Fix: Make familiarity an explicit criterion alongside the others — "team familiarity reduces ramp-up time and operational incidents" is a real point in favor of a technology. But it should be named and weighed against the other criteria, not silently used as the only criterion while the others go unexamined.

**Pitfall 7: Underestimating federation's operational cost**
The tell: a team reads the federation documentation, sees that it is elegant in theory, and estimates it as a medium-effort project. They do not account for the distributed tracing setup, the schema governance process, the cross-team coordination for entity resolution, the new CI step for composition validation, or the debugging overhead of partial subgraph failures.
Fix: Budget federation as a platform project with sustained operational investment, not as a feature sprint. The technology works; the cost is in operating it well over time. If the team cannot sustain that investment, a monolithic GraphQL schema is a better choice.

---

## Terms used

- **Boundary**: a seam in the system where two things exchange data — any pair of communicating components, services, or clients that need a defined contract between them.

- **Decision criteria**: the explicit dimensions (client diversity, latency budget, team language homogeneity, caching needs, public vs. internal, streaming requirements, operational maturity) used to score a boundary before assigning it a contract paradigm.

- **Federation**: a GraphQL architecture pattern in which multiple independently deployable services each own a subgraph, and a gateway composes those subgraphs into a single unified supergraph that clients query.

- **Subgraph**: an individual GraphQL service that owns a portion of the overall type space in a federated architecture; deployed and operated independently by its owning team.

- **Supergraph**: the unified GraphQL schema produced by composing all subgraphs; the single schema that clients see and query, even though the data lives across independent services.

- **Gateway**: the composition and routing layer in a federated architecture that accepts incoming client queries, plans which subgraphs to call, fans out requests, and assembles the unified response; also used more generally for any proxy layer that translates between paradigms (e.g., a GraphQL gateway in front of gRPC services).

- **Schema stitching**: an earlier technique for combining multiple GraphQL schemas into one, largely superseded by federation; still encountered in legacy architectures.

- **Schema governance**: the organizational process for managing schema evolution in a shared or federated GraphQL architecture — naming conventions, ownership rules, deprecation policies, and review gates for schema changes.

- **Parallel run**: the migration stage in which both the old and new contract exist simultaneously, both return correct responses, and no client is yet required to change; builds confidence and allows a safe transition window.

- **Deprecation window**: the announced period during which an old API contract is marked deprecated and consumers are expected to migrate before end-of-life; should be long enough that even slow-moving consumers can plan and ship a migration.

- **Telemetry-gated cutover**: a migration approach in which the decision to retire an old contract is driven by observed traffic volume in telemetry rather than by calendar date alone; the old contract is not removed until the telemetry confirms negligible remaining usage.

- **Single point of failure (SPOF)**: a component whose failure causes total failure of the capability it supports, with no fallback; in a federated GraphQL architecture, an under-replicated gateway is a classic SPOF.

- **Heterogeneous architecture**: a system design that uses different contract paradigms at different boundaries, matching the protocol to the specific characteristics of each seam rather than applying one protocol everywhere.

---

## Going deeper

**Read:** The canonical source on GraphQL federation is the Apollo Federation documentation. Verify the current version against the Apollo docs directly — federation has evolved through multiple major versions with significant differences in how entity resolution and composition work. Read specifically about the `@key` directive, entity resolvers, and the composition validation step, as these are where federation's complexity concentrates.

**Read:** For the governance side of federation, look for writing on platform engineering and API governance practices in large engineering organizations. The technical machinery is straightforward; the organizational machinery — naming conventions, deprecation enforcement, schema review processes — is where federated architectures succeed or fail in practice.

**Practice:** Take a real or imagined system with at least five distinct boundaries (mobile client, web client, two internal services, one partner integration). Write the full boundary scoring table for each one. Do not skip the written rationale column. Notice where the criteria give a clean answer and where they conflict — the conflicts are the interesting cases that require architect judgment.

**Practice:** Write a migration plan for one boundary in that system. Force yourself to name specific telemetry signals (not "traffic is low" but "fewer than 50 requests per hour over a 72-hour window") and specific grace period durations. The precision of the plan is where vague thinking becomes visible.

**Bridge to capstone synthesis:** This rung is the capstone of the API Design Beyond REST guide. Return to the decision memo you would have written after Rung 1 — when you could only name the failure modes of REST — and compare it to the one you can write now. The vocabulary has expanded across ten rungs: you can name the N+1 problem and how DataLoader solves it, the partial-success error model in GraphQL, the tag-based wire identity of protobuf, the shared-build constraint of tRPC, the idempotency-key pattern for safe retries, and the staged migration process for moving contracts without breaking clients. The Rung 10 artifact is a synthesis of all of it: one document that shows you can hold the whole map in mind and draw the right road on each part of it.

**Bridge to the REST guide:** If you have worked through the REST API Design guide alongside this one, revisit its Rung 10 decision memo now. REST is not replaced by GraphQL, gRPC, and tRPC — it remains the correct answer for several boundaries in almost every real system. Reconciling both halves of the decision memo (when to use REST vs. when to use something beyond REST) is the full architect-level picture.
