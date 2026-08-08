# Architecting and Leading .NET Systems
> **Defensible defaults**: Your job is no longer to make good choices — it is to set the conditions under which the team consistently makes good choices without you in the room.

**Tier:** Master  ·  **Lesson handle:** Author an architecture decision record for a non-trivial service that picks a position on each major axis from the earlier rungs (API style, data-access strategy, config/auth approach, async and performance budget) with explicit tradeoffs and the conditions under which you'd revisit each.

---

## Intuition

Picture a senior architect joining a mid-sized engineering org that has fifteen .NET services, each one a snowflake. Service A uses controllers; Service B uses Minimal APIs. Service C goes raw ADO.NET; Service D uses EF Core with lazy loading on. Service E stores secrets in `appsettings.json` committed to the repo. Nobody made bad choices exactly — they made local choices, optimized for the context in front of them at the time, with no mechanism to propagate learning laterally or forward.

The result is not fifteen well-reasoned services. It is fifteen codebases that each require a fresh orientation, each accumulate drift differently, and each require separate debugging intuition. The cumulative onboarding tax is enormous. The cognitive load of context-switching between them erodes velocity more than any individual technical choice.

Your job at the master tier is not to be the smartest engineer in the room on any one of these axes. It is to be the person who writes down *why*, who captures the conditions under which the current answer was right, who identifies which signals would invalidate it, and who creates the forcing function for the team to revisit decisions deliberately rather than by accident.

The tool for this is the **Architecture Decision Record** (ADR). An ADR is a short, structured document that records a single architectural decision: its context, the decision itself, the alternatives considered, the consequences — and critically, the revisit triggers. It is not a policy document and it is not a changelog. It is a snapshot of reasoning at a point in time, written so that future engineers can understand *why the choice was made*, not just *what the choice was*.

This lesson is about writing one. But to write it well, you need to hold all ten rungs of this ladder at once and synthesize them into a coherent system position. That synthesis is the master-tier skill.

---

## What's actually happening

### ADRs are not documentation — they are decision hygiene

The failure mode of most architecture documentation is that it describes what the system does after the fact. ADRs invert this: they are written *at decision time*, while the context is live and the alternatives are still fresh. This makes them useful in ways that post-hoc documentation never is:

- A new team member reading an ADR understands not just the current choice but the road not taken, which prevents re-litigating settled debates from scratch.
- A future engineer facing a changed context (higher load, new compliance requirement, team size doubling) can read the revisit triggers and understand whether this decision is now in scope for reconsideration.
- The act of writing the ADR forces clarity. If you cannot articulate the alternatives and why you rejected them, you have not actually made an architectural decision — you have made a habit.

### The axes that matter in a .NET service

Across the earlier rungs, five axes emerged as the ones where your choice becomes a team-level policy:

**1. API surface style (L5 revisited)**
Controllers vs. Minimal APIs is not purely a syntax preference. Controllers give you conventional grouping, built-in model binding, action filters as a cross-cutting mechanism, and an onboarding path that most .NET engineers know. Minimal APIs give you less ceremony, better performance on hot paths, and explicit routing that is easier to reason about in small services. The decision interacts with team size, API complexity, and whether you want filter pipelines or middleware for cross-cutting concerns.

**2. Data access strategy (L7, L8 revisited)**
EF Core vs. Dapper vs. raw ADO.NET is not a binary. The real decision is: where does the ORM stop earning its keep? EF Core's value is in change tracking, migrations, and the object graph for reads and writes in a domain-rich model. It starts costing you when query translation becomes opaque, when you find yourself fighting the abstraction to express what is actually simple SQL, or when the performance cliff from N+1 or cartesian explosion becomes load-bearing. Dapper earns its place for read models, reporting queries, and any case where you know the SQL and want the SQL. The policy question is: what is the default, and what is the escalation criterion?

```mermaid
flowchart TD
    Q{"Where does the ORM<br/>stop earning its keep?"}
    Q --> A["Domain-rich reads and writes,<br/>change tracking valuable"]
    Q --> B["Query translation opaque,<br/>fighting the abstraction<br/>for simple SQL"]
    Q --> C["N+1 or cartesian explosion<br/>becomes load-bearing"]
    A --> D["Default to EF Core"]
    B --> E["Escalate to Dapper"]
    C --> E
```
*The axis isn't EF Core vs. Dapper as a binary — it's naming the escalation criterion.*

**3. Configuration and secrets (L6 revisited)**
The `IOptions<T>` family is not just a pattern for organizing settings. It is the mechanism by which you get startup validation, reload semantics, and a clean boundary between infrastructure concerns and application logic. The policy question is: which options interface do you use by default (`IOptions<T>` vs. `IOptionsSnapshot<T>` vs. `IOptionsMonitor<T>`), how do you validate at startup rather than at first use, and where do secrets live in each environment?

**4. Auth model (L6 revisited)**
Authentication and authorization are not the same concern and should not be conflated in architecture. The policy question is: what token format (JWT vs. opaque vs. cookie), what authorization model (role-based vs. policy-based vs. resource-based), and how do you handle service-to-service auth vs. end-user auth? These decisions have downstream effects on your testing strategy, on how you handle multi-tenancy, and on where claims transformation happens.

**5. Async, performance, and allocation budget (L3, L9 revisited)**
Async correctness is table stakes — sync-over-async deadlocks and `Result`-blocking should be banned by convention. But beyond correctness, there is a performance posture decision: how much do you invest in allocation reduction, in `Span<T>` and `ArrayPool<T>`, in benchmark-driven optimization? The answer should depend on the service's load profile and latency SLA, not on individual engineer preference. The policy is: what is the default approach, what evidence is required before investing in lower-level optimization, and who makes that call?

### Cross-cutting concerns as deliberate architecture

The rungs covered the above five axes directly. Three more cross-cutting concerns also deserve explicit architectural positions:

**Resilience**: How does the service behave when a dependency is slow or unavailable? Polly-based retry, circuit breaker, and timeout policies should be a team default, not ad hoc per call site. The decision is: which policies apply to which dependency types, what are the retry limits and backoff curves, and how do you test resilience in CI?

**Observability**: Structured logging, distributed tracing, and metrics are not afterthoughts. They should be wired at the infrastructure level so that every service emits them by default. The decision is: what correlation ID strategy, what log level policy per environment, and what telemetry backend (OpenTelemetry is the current default to evaluate)?

**Validation**: Input validation that happens at the model binding layer is different from domain invariant enforcement inside the domain model. Both matter. The policy is where each type of validation lives, how errors are shaped at the API boundary, and whether you use a library like FluentValidation or rely on data annotations.

### Testing strategy as architecture

Testing decisions that get made file-by-file calcify into an inconsistent mess. An explicit testing policy prevents this. The questions to answer at the architectural level:

- What is the unit of a unit test in this codebase — a class, a use case, a vertical slice?
- Do you test through the HTTP layer (integration tests using `WebApplicationFactory`) or do you unit test handlers/services in isolation?
- Where is the test database? In-memory (fast, not representative) or a real container (slower, faithful)?
- How do you handle external dependencies in tests — mocks, stubs, or contract tests?
- What is the required coverage floor, and is it a gate or a guideline?

These are not questions with universal answers. They are questions that need a local answer, written down, so the team is not reinventing the strategy per PR.

---

## The workflow (copy this)

This is the process for producing an architectural position, not just an opinion.

**Step 1: Identify the decision boundaries.**
List the five primary axes plus the cross-cutting concerns above. For each, ask: does the current codebase or team already have a de facto answer? If yes, is that answer documented and intentional, or is it an artifact of whoever wrote the first service? Undocumented de facto choices are the most dangerous because they feel stable but drift on every new service.

**Step 2: Research the current state.**
Before writing any ADR, audit two or three existing services to understand the actual landscape. What patterns are already present? Where is there divergence? Where is there unexplained complexity that hints at a past decision without documentation? This prevents writing an ADR that conflicts with established practice without acknowledging the migration cost.

**Step 3: For each axis, write the decision block.**
Each axis in the ADR gets the same structure:
- **Context**: What are we deciding and why does it matter now?
- **Decision**: What is our current answer?
- **Alternatives considered**: What did we reject and why?
- **Consequences**: What does this choice make easier? What does it make harder?
- **Revisit triggers**: Under what conditions should we reconsider this?

**Step 4: Circulate for challenge, not approval.**
The ADR process is not a ratification exercise. Before finalizing, ask two or three engineers who will be most affected to actively try to break the reasoning. What did you miss? What constraint did you assume that does not hold in their service? The goal is not consensus — it is that dissent is recorded and the reasoning survives the challenge. If it does not survive, revise the decision.

**Step 5: Commit the ADR to the repository.**
ADRs live in the repo, not in a wiki. The reason is that a wiki can diverge from the code, but an ADR committed to the repo is versioned alongside the decisions it describes. A common convention is `docs/adr/` with sequential filenames: `0001-api-style.md`, `0002-data-access-strategy.md`, and so on.

**Step 6: Reference the ADR from implementation code.**
The ADR is only useful if engineers can find it when they hit the decision point. A short comment referencing the ADR number and title at the relevant seam (the DI registration for EF Core, the middleware pipeline setup, the auth configuration) closes the loop.

**Step 7: Set a review cadence.**
ADRs go stale. Set a calendar reminder to review each ADR against its revisit triggers at a regular interval — quarterly for fast-moving services, annually for stable ones. The review is lightweight: has any trigger fired? If not, note the date and move on.

```mermaid
flowchart TD
    A["Step 1<br/>Identify decision boundaries"] --> B["Step 2<br/>Research current state"]
    B --> C["Step 3<br/>Write decision block per axis"]
    C --> D{"Step 4<br/>Survives challenge?"}
    D -->|No, revise| C
    D -->|Yes| E["Step 5<br/>Commit ADR to repo"]
    E --> F["Step 6<br/>Reference ADR from code"]
    F --> G["Step 7<br/>Set review cadence"]
```
*Steps 3 and 4 loop until the reasoning survives challenge — the goal is dissent recorded, not consensus reached.*

---

## Produce the artifact

Below is a full ADR for a hypothetical service: **OrderProcessing.Api**, a backend service that receives customer orders, persists them, and publishes domain events. It is non-trivial: it has a rich domain model, significant read traffic, and a latency SLA on the write path.

Fill in or adapt each section to your actual service. Every placeholder in angle brackets is a decision you must make for your context — do not leave them as defaults.

```markdown
# ADR-0001: System Architecture Position — OrderProcessing.Api

**Status:** Accepted  
**Date:** <YYYY-MM-DD>  
**Authors:** <team lead names>  
**Reviewers:** <names of challengers>

---

## Context

OrderProcessing.Api is a service that:
- Accepts order creation and amendment requests from multiple upstream clients (web, mobile, B2B partner APIs)
- Persists order state to a PostgreSQL database
- Publishes `OrderCreated` and `OrderAmended` domain events to a message broker
- Serves order status reads at roughly 10:1 read-to-write ratio
- Has a P99 write latency SLA of <200ms under expected peak load

This ADR records the architectural positions for the five primary axes (API style, data access, config/auth, async/performance budget) and the three cross-cutting concerns (resilience, observability, validation). It supersedes any implicit decisions in earlier service prototypes.

---

## Decision 1: API Surface Style

**Decision:** Minimal APIs with explicit route grouping.

**Rationale:**  
This service has a small, well-defined API surface: four order endpoints and two admin endpoints. The controller abstraction adds ceremony without adding value at this surface area. Minimal APIs allow us to co-locate route definition, handler registration, and middleware attachment in a way that is easier to trace for a reader unfamiliar with MVC conventions.

Cross-cutting concerns (auth, validation, logging) are handled in middleware and endpoint filters, not action filters, which is consistent with the Minimal API model and does not require controller inheritance.

**Alternatives considered:**
- *Controllers*: Rejected for this service size. The conventional grouping that controllers offer is not valuable when the entire API fits in six endpoints. If the service grows beyond ~20 endpoints or requires complex filter pipelines with polymorphic behavior, controllers become the better default.
- *gRPC*: Rejected because upstream clients are browser-based or operate in environments where HTTP/2 is not guaranteed. Considered for the internal B2B partner path; deferred to a future ADR if partner volume justifies it.

**Consequences:**
- Easier: Fast endpoint tracing, explicit route registration, lower per-request overhead on hot paths.
- Harder: Engineers used to MVC conventions will face a brief adjustment. Action filter patterns from existing services do not port directly.

**Revisit triggers:**
- The API surface grows beyond 20 endpoints or requires polymorphic filter behavior across grouped routes.
- A new client type (gRPC, GraphQL) justifies a protocol-specific surface.
- Team grows to a size where convention-over-configuration saves more onboarding time than the ceremony costs.

---

## Decision 2: Data Access Strategy

**Decision:** EF Core for the write model and domain reads; Dapper for the read model and reporting queries.

**Rationale:**  
The write path involves a rich order aggregate with line items, discounts, and state transitions. EF Core's change tracking eliminates boilerplate mutation SQL and keeps the domain model decoupled from persistence concerns. Migrations give us a schema evolution story that the team can review and roll back.

The read path serves order status at high volume, and the queries are well-understood projections that map cleanly to SQL. Dapper is appropriate here: the queries are explicit, the results are DTOs not tracked entities, and we avoid the risk of accidental lazy loading or cartesian explosion on the read path.

The escalation rule is: if a write-path query requires raw SQL to express correctly, write it in Dapper and annotate the decision. If an EF Core query generates SQL that cannot be explained in a code review, it is a bug, not a feature.

**Alternatives considered:**
- *EF Core exclusively*: Rejected because the read model queries are complex enough that the SQL translation layer becomes a liability. Observed N+1 patterns in prototype benchmarks on the order list endpoint.
- *Dapper exclusively*: Rejected because the write path aggregate complexity makes hand-written mutation SQL error-prone and hard to review. Change tracking earns its keep here.
- *Raw ADO.NET*: Not appropriate at this domain complexity. Reserved for future micro-optimization of specific hot paths if benchmarks demand it.

**Consequences:**
- Easier: Clear separation of read and write data access concerns. Write path benefits from EF Core safety rails.
- Harder: Two data access paradigms to maintain. Engineers must understand which to use and when, documented by this ADR.

**Revisit triggers:**
- A profiling session reveals EF Core change tracking overhead on the write path at scale (benchmark evidence required, not intuition).
- The read model evolves to require streaming or cursor-based pagination patterns that Dapper handles more naturally than EF Core.
- A new persistence backend (e.g., document store for order history) makes EF Core's relational model a poor fit.

---

## Decision 3: Configuration and Secrets

**Decision:** `IOptions<T>` with `ValidateOnStart()` for all service configuration; secrets via environment variables injected at deploy time, never committed to source.

**Rationale:**  
`IOptions<T>` (not `IOptionsSnapshot` or `IOptionsMonitor`) is the default because this service does not require hot reload of configuration. The single-registration `IOptions<T>` is simplest and avoids the footgun of a scoped `IOptionsSnapshot<T>` being consumed in a singleton.

`ValidateOnStart()` with `DataAnnotations` or `FluentValidation` on the options class ensures misconfiguration surfaces at startup rather than at the first request that uses the bad value. Every required external endpoint, connection string, and secret reference must be validated at startup.

Secrets (database credentials, API keys, broker credentials) are injected as environment variables by the deployment platform. In local development, `dotnet user-secrets` is the approved mechanism — never `appsettings.Development.json` containing real credentials.

**Alternatives considered:**
- *`IOptionsSnapshot<T>`*: Considered for future hot-reload scenarios. Rejected for now because this service is deployed as an immutable container; configuration changes require redeployment. Revisit if the team moves to a model where config updates must not trigger restarts.
- *A centralized config service (e.g., Azure App Configuration)*: On the roadmap for when the service count grows. Not adopted now because the operational complexity of a new dependency outweighs the benefit for a single service.
- *Committed `appsettings.*.json` with secrets*: Explicitly banned. No exceptions.

**Consequences:**
- Easier: Misconfiguration is loud and fast, not silent and late. Local dev setup is reproducible without sharing secrets.
- Harder: Onboarding requires a secrets setup step (user-secrets initialization). This is documented in the repo README.

**Revisit triggers:**
- Service count exceeds five and centralizing config management becomes cheaper than per-service secrets management.
- Compliance requirement mandates a specific secrets vault (HashiCorp Vault, Azure Key Vault, AWS Secrets Manager).

---

## Decision 4: Authentication and Authorization

**Decision:** JWT bearer authentication for end-user requests; mTLS for service-to-service calls. Authorization via ASP.NET Core policy-based model, not role strings scattered in controllers.

**Rationale:**  
JWT bearer is the standard for stateless client-to-service auth at this tier. Tokens are issued by a dedicated identity provider (to be specified in a separate ADR); this service only validates them. The service does not issue tokens.

mTLS for service-to-service calls removes the token management overhead on internal paths and is enforced at the infrastructure level (service mesh or load balancer). Application code does not manually validate client certificates — the infrastructure presents a verified client identity as a header.

Authorization uses named policies registered at startup. No endpoint uses `[Authorize(Roles = "admin")]` with raw role strings — all role logic is encapsulated in a named policy, which can be updated without touching endpoint code.

**Alternatives considered:**
- *Opaque tokens with introspection*: Rejected for end-user path because introspection adds a network round-trip on every request and introduces a dependency on the token introspection endpoint's availability.
- *API keys for service-to-service*: Rejected in favor of mTLS because API key rotation is operationally fragile and does not give strong identity guarantees.
- *Role-based authorization with raw strings*: Rejected because it scatters authorization logic across endpoints, making it difficult to audit or update.

**Consequences:**
- Easier: Authorization logic is centralized, auditable, and testable in isolation from endpoint code.
- Harder: mTLS setup requires infrastructure configuration that may not be available in all environments. Local development uses a bypass mode (configured via an explicit dev-only flag, not inferred from environment).

**Revisit triggers:**
- Multi-tenancy requirements emerge that require claims transformation or tenant-aware resource authorization (move to resource-based authorization).
- The identity provider changes token format or signing algorithm.
- Service mesh is not adopted org-wide, making mTLS operationally unfeasible.

---

## Decision 5: Async and Performance Budget

**Decision:** All I/O is async by default. Sync-over-async is a build-breaking violation (enforced via analyzer rules). Allocation optimization requires benchmark evidence before investment.

**Rationale:**  
At the write latency SLA of <200ms P99, the service cannot afford synchronous I/O on the request path. Every database call, broker publish, and HTTP call to a downstream service is awaited with a `CancellationToken` plumbed through from the request context.

The `ConfigureAwait(false)` rule: library code uses it; application code does not. Mixing the convention is worse than consistency in either direction.

Allocation optimization (Span, ArrayPool, value types in hot paths) is not a default practice — it is an investment triggered by evidence. The evidence standard is: a BenchmarkDotNet run showing a specific allocation pattern contributing meaningfully to GC pressure under load-representative input. Gut feel is not sufficient. The production profiling tool is <to be specified>.

The sync-over-async ban is enforced by the `AsyncFixer` and `Microsoft.VisualStudio.Threading.Analyzers` Roslyn analyzer packages added to the solution's `Directory.Build.props`. This is a zero-tolerance rule because the failure mode (thread pool starvation under load) is catastrophic and non-obvious in development.

**Alternatives considered:**
- *Sync endpoints for simple reads*: Rejected. The performance gain of sync on a simple read is marginal; the risk of propagating sync patterns that cause deadlocks on more complex paths is not worth it. Async all the way is the simpler rule to enforce.
- *Aggressive allocation optimization from day one*: Rejected. Premature optimization of allocation patterns creates code that is harder to read and maintain. The team's time is better spent on correctness and domain logic. Optimize when measured, not when assumed.

**Consequences:**
- Easier: Async correctness is enforced mechanically, not by code review vigilance.
- Harder: Onboarding engineers unfamiliar with async/await patterns need explicit ramp-up time. The L3 lesson in this curriculum is the assigned prerequisite.

**Revisit triggers:**
- Latency SLA tightens to sub-50ms P99 — at that point, allocation budgets become load-bearing and warrant systematic investment.
- A new runtime version provides sync-safe I/O primitives that change the calculus.

---

## Cross-Cutting Concern 1: Resilience

**Decision:** Polly-based resilience policies on all outbound calls (database, broker, downstream HTTP). Standard policy set: retry with exponential backoff (capped), circuit breaker, and timeout. No custom retry logic in application code.

**Policy defaults (validate against current Polly docs):**
- HTTP calls: 3 retries, exponential backoff starting at ~500ms, circuit breaker opening after 5 failures in 30 seconds, per-request timeout of 5 seconds.
- Database calls: 2 retries on transient failures (EF Core execution strategy handles this), no circuit breaker (connection pool provides equivalent protection), timeout via `CancellationToken`.
- Broker publish: 3 retries, no circuit breaker (outbox pattern handles durability — see below).

The outbox pattern is used for broker publishes on the write path: the event is written to an `OutboxMessages` table in the same transaction as the domain write. A background worker reads and publishes pending messages. This prevents the dual-write problem.

**Revisit triggers:**
- A dependency has a known rate-limiting behavior that requires different backoff curves.
- Retry amplification is observed at scale (many clients retrying simultaneously amplifies load on a struggling dependency — add jitter if this occurs).

---

## Cross-Cutting Concern 2: Observability

**Decision:** OpenTelemetry for traces and metrics; structured logging via Serilog with a JSON sink in production. Correlation IDs propagated via W3C `traceparent` header.

**Log level policy:**
- `Trace`/`Debug`: Dev only. Never in production.
- `Information`: Key business events (order created, event published). Use sparingly — every Information log in production has a cost.
- `Warning`: Recoverable unexpected states (retry triggered, fallback used).
- `Error`: Unrecovered failures that require investigation.
- `Critical`: Service-level failures requiring immediate response.

Structured logging fields are defined in a shared `LoggingConstants` class to prevent key name drift across the service.

**Revisit triggers:**
- Telemetry backend changes (new org-wide APM tool).
- Log volume at scale makes current Information-level policy too expensive — tighten to Warning default.

---

## Cross-Cutting Concern 3: Validation

**Decision:** FluentValidation for request validation at the API boundary; domain invariant enforcement inside domain model constructors and methods, not in validators.

**Rationale:**  
Request validation (correct format, required fields, value ranges) belongs at the boundary, before the request enters the domain. FluentValidation's rule syntax is more readable and testable than DataAnnotations for complex rules.

Domain invariants (an order cannot be amended after it is shipped) are enforced by the domain model itself — not by validators, not by the service layer. The domain model throws a typed exception or returns a Result type when an invariant is violated. This keeps invariant logic co-located with the domain behavior it protects.

**Consequences:**
- Easier: Validation logic is testable in isolation. Domain invariants are not duplicated across call sites.
- Harder: Two validation layers means engineers must be deliberate about where a rule belongs. This ADR and code review comments are the enforcement mechanism.

**Revisit triggers:**
- Minimal API endpoint filters provide a sufficiently ergonomic validation integration that FluentValidation adds more than it gives.

---

## Testing Strategy

**Decision:** Three testing layers with explicit scope boundaries.

**Layer 1 — Unit tests (xUnit):**  
Scope: Domain model logic and pure computation. No I/O, no framework dependencies. Fast, many. Test the domain aggregate's state transitions, invariant enforcement, and event emission in isolation.

**Layer 2 — Integration tests (xUnit + WebApplicationFactory):**  
Scope: HTTP endpoints through the full ASP.NET Core pipeline against a real PostgreSQL database in a container (Testcontainers). Covers the request/response contract, middleware behavior, auth enforcement, and EF Core mapping. Slower than unit tests, but the most valuable layer for catching integration failures.

**Layer 3 — Contract tests:**  
Scope: The shape of events published to the broker and the API surface exposed to upstream clients. Uses Pact or a schema registry to ensure contract compatibility does not regress silently.

**Coverage policy:**  
Coverage percentage is a lagging indicator, not a goal. The goal is: every domain invariant has a unit test; every endpoint has at least one happy-path and one unhappy-path integration test; every published event has a contract test. Coverage is measured but not gated below 70% — gaps below 70% are a team conversation, not an automatic build failure.

**Revisit triggers:**
- Test suite exceeds a runtime that makes the feedback loop painful (target: unit tests <5s, integration tests <2 minutes in CI).
- A production incident reveals a class of failure that none of the three layers would have caught — add a layer or expand scope accordingly.

---

## Migration Path from Existing Services

This ADR describes the target state. Existing services are not required to migrate immediately. The migration expectation is:

- New services start from this position.
- Existing services adopt these positions when they are next materially modified (new feature, significant refactor).
- Divergence from this ADR in an existing service requires a comment in the code and a note in the service's own ADR explaining the delta.

No "big bang" migrations. Incremental convergence is the goal.

---

## Appendix: Assigned Readings Per Decision

Each decision maps to one or more rungs in the team's study curriculum. Engineers disputing a decision should complete the relevant rung before the debate — these are not opinions, they are established .NET engineering knowledge.

| Decision | Curriculum Rung |
|---|---|
| API style | L5 — ASP.NET Core: Pipeline and DI |
| Data access | L7 (EF Core Modeling), L8 (Query Performance) |
| Config/secrets | L6 — Configuration, Options, and Auth |
| Auth model | L6 — Configuration, Options, and Auth |
| Async/performance | L3 (Async/Await), L9 (Runtime and GC) |
| Resilience | L5 (middleware), L3 (CancellationToken) |
| Observability | L5 (pipeline), L9 (performance awareness) |
| Validation | L2 (modern C# idioms), L5 (model binding) |
```

---

## Pitfalls

### Pitfall 1: Writing ADRs after the fact as documentation

An ADR written six months after the decision is largely archaeology. The alternatives you rejected are no longer fresh, the constraints that shaped the choice may have changed, and the document will inevitably be incomplete. The discipline is to write the ADR *when you are at the decision point*, even if the service does not yet exist. A one-page ADR written before the first line of code is more valuable than a five-page post-mortem written after the first incident.

**Fix:** Treat the ADR as a pre-commit artifact for architectural decisions, not a post-commit artifact. Make it part of the definition of done for any work that touches an axis listed in this lesson.

---

### Pitfall 2: Making the ADR a consensus document

ADRs that require universal agreement calcify into lowest-common-denominator choices. If everyone must sign off, the pressure is toward the safest, least-opinionated option — which is often the most expensive to maintain.

**Fix:** ADRs require a decision maker, not a committee. Record dissenting opinions, but record them as input to the decision, not as vetoes. The revisit trigger mechanism is the outlet for well-reasoned dissent: if you disagree, write down the condition under which you'd be proven right.

---

### Pitfall 3: Choosing EF Core everywhere by default, without reasoning

EF Core is a powerful tool with a steep performance cliff that is easy to drive off. Taking it as a default without examining the read model, query complexity, or load profile is a common source of production incidents. The N+1 and cartesian explosion patterns from L8 are not exotic — they appear in ordinary code written by competent engineers who did not know to look for them.

**Fix:** The data access decision in your ADR should name the read model explicitly and commit to either Dapper for read paths or explicit `AsNoTracking()` + projection discipline for EF Core on reads. Do not leave "EF Core everywhere" as an undifferentiated default.

---

### Pitfall 4: Treating async as a style preference

Some teams treat `async`/`await` as optional — some engineers use it, some don't, depending on what they're used to. This is not a style difference. Sync-over-async on a thread-pool-backed server is a latent time bomb that appears under load. The decision must be enforced mechanically (via analyzers) not by code review convention.

**Fix:** Add `AsyncFixer` and the `VS Threading Analyzers` package to `Directory.Build.props` with `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`. Make sync-over-async a build error, not a review comment.

---

### Pitfall 5: Resilience as per-call-site improvisation

If each engineer decides independently whether to add a retry, how many retries, what the backoff is, and whether there is a timeout, the result is a service that behaves unpredictably under partial failure. Some calls will retry aggressively and amplify load on a struggling dependency. Others will have no timeout and accumulate blocked threads indefinitely.

**Fix:** Define the standard policy set in your ADR and register it via a named `ResiliencePipeline` (Polly v8+) or `IHttpClientFactory` extension. Call sites opt in to a named policy; they do not configure retry behavior themselves.

---

### Pitfall 6: ADRs that have no revisit triggers

An ADR without revisit triggers is a decree, not a decision record. Decrees calcify into tribal law: people follow them without knowing why, and they become too sacred to challenge even when the context has changed.

**Fix:** Every decision in an ADR must have at least one revisit trigger — a concrete, observable condition that would warrant reopening the decision. "When the team grows" is weak. "When the API surface exceeds 20 endpoints" is concrete.

---

### Pitfall 7: Validation logic in the wrong layer

Putting domain invariant enforcement in validators (FluentValidation or DataAnnotations) creates a subtle coupling: the domain model's correctness depends on the validator being called. If someone calls the domain model directly (in a test, in a migration script, in a background job), the invariant is not enforced. The invariant violation makes it to the database.

**Fix:** Request validation (format, presence, range) belongs in validators. Invariant enforcement (business rules about what state transitions are legal) belongs in the domain model. The domain model should be correct by construction — it should be impossible to put it in an invalid state, regardless of whether a validator ran.

---

## Terms used

**ADR (Architecture Decision Record):** A short, structured document capturing a single architectural decision, its context, alternatives considered, consequences, and revisit triggers. Not a design doc; not a changelog. A snapshot of reasoning.

**Revisit trigger:** A concrete, observable condition named in an ADR that would warrant reopening the decision. Prevents ADRs from becoming permanent decrees.

**Write model / Read model (CQRS-adjacent):** Separating the data access path for mutations (write model, typically EF Core with change tracking) from the path for queries (read model, typically Dapper with DTOs). Does not require a full CQRS implementation; is a useful distinction for data access strategy even in a traditional request/response API.

**Outbox pattern:** Writing a domain event to an `OutboxMessages` table in the same database transaction as the domain write, then publishing asynchronously from a background worker. Solves the dual-write problem (atomically update state and publish the event) without distributed transactions.

```mermaid
sequenceDiagram
    participant App as Domain write
    participant DB as Database transaction
    participant Outbox as OutboxMessages table
    participant Worker as Background worker
    participant Broker as Message broker

    App->>DB: Begin transaction
    DB->>DB: Write domain state
    DB->>Outbox: Write event, same transaction
    DB->>App: Commit
    Worker->>Outbox: Poll for pending messages
    Worker->>Broker: Publish event
    Worker->>Outbox: Mark as published
```
*State change and event are committed atomically; the publish happens later, out of band.*

**Dual-write problem:** The risk that a write to a database and a publish to a message broker succeed or fail independently, leaving the two systems inconsistent. The outbox pattern resolves this.

**`ValidateOnStart()`:** An ASP.NET Core options API method that runs options validation at application startup rather than at first use. Makes misconfiguration immediately visible instead of silently failing on the first request.

**Sync-over-async:** Calling asynchronous code synchronously (via `.Result`, `.Wait()`, or `GetAwaiter().GetResult()`). On ASP.NET Core, this risks thread-pool starvation under load and can cause deadlocks in certain synchronization contexts.

**AsyncFixer:** A Roslyn analyzer package that detects common async/await anti-patterns and reports them as compiler diagnostics. Used to enforce async correctness mechanically.

**OpenTelemetry:** A vendor-neutral observability framework providing APIs and SDKs for distributed tracing, metrics, and logs. The current standard for emitting telemetry from .NET services.

**Polly:** A .NET resilience and transient-fault-handling library. Provides retry, circuit breaker, timeout, bulkhead, and fallback policies. In Polly v8+, these are composed into a `ResiliencePipeline`.

**FluentValidation:** A .NET library for building strongly-typed validation rules. Rules are defined in a separate `AbstractValidator<T>` class rather than as attributes on the model.

**WebApplicationFactory<T>:** An ASP.NET Core test fixture that creates an in-memory test server running the full application pipeline. Used for integration tests that exercise the HTTP layer without deploying to a real server.

**Testcontainers:** A .NET library that spins up Docker containers (databases, message brokers, etc.) in test setup and tears them down in teardown. Used for integration tests against real infrastructure.

**mTLS (Mutual TLS):** A TLS handshake in which both client and server present and verify certificates, providing strong mutual identity guarantees. Used for service-to-service auth in preference to API keys.

**Policy-based authorization:** ASP.NET Core's authorization model in which authorization logic is encapsulated in named policies registered at startup, rather than scattered as role strings on individual endpoints.

**`Directory.Build.props`:** An MSBuild file placed at the solution root that applies to all projects in the solution. Used to enforce solution-wide analyzer rules, package versions, and build settings without repeating them in each project file.

---

## Going deeper

### What to study next

**Distributed systems patterns at large scale:** This lesson covers the decisions for a single service with multiple axes. At the multi-service level, the decisions become: how do services discover each other, how do you enforce API contracts across service boundaries, how do you handle distributed transactions, and how do you design for failure at the network level. The books *Designing Distributed Systems* (Burns) and *Building Microservices* (Newman) are the standard references.

**Domain-Driven Design for complex domains:** The ADR in this lesson gestures at a domain model and an aggregate without defining them formally. DDD gives you the vocabulary and patterns (aggregate roots, value objects, domain events, bounded contexts) for designing domain models that encode business rules correctly. *Domain-Driven Design* (Evans) is the canonical text; *Implementing Domain-Driven Design* (Vernon) is the practical companion.

**Event sourcing and CQRS at depth:** The outbox pattern and read/write model split in this lesson are adjacent to CQRS. If your domain has audit requirements, complex query projections, or temporal queries ("what was the state at time T?"), event sourcing becomes a candidate. Understanding when it earns its operational complexity is a natural next architectural decision.

**Platform engineering and developer experience:** At the team-lead level, the ADR is only part of the job. The other part is making the right path the easy path — golden templates, shared libraries for the standard policy set, CI pipelines that enforce the ADR rules automatically. The field of platform engineering is the systematic version of this work.

**Architecture fitness functions:** Evolutionary Architecture (Ford, Parsons, Kua) introduces fitness functions — automated tests that verify architectural properties over time. Instead of relying on ADR reviews to catch drift, fitness functions catch it in CI. For example: a test that fails if any non-domain-layer code takes a dependency on EF Core entities directly. This is the mechanized enforcement of the architecture.

### Bridge to what comes after this ladder

You have now held the entire .NET stack at once — from the runtime's garbage collector and thread scheduling, through async correctness and LINQ execution models, through EF Core's change tracking and query translation, through ASP.NET Core's middleware pipeline and DI system, through configuration, auth, and options, and now up to the system-level decisions that tie them together into a coherent architecture. The next frontier is not a technology — it is the organizational and systemic level: how do you build the conditions where a team of twenty engineers consistently makes decisions of this quality without a single architect holding all the context? That is the work of staff and principal engineering, and it is what this entire curriculum was preparing you to do.
