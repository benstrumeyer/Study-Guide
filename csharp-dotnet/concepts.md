# C# / .NET — ASP.NET Core, EF Core, LINQ: CONCEPTS Ladder

The .NET platform is a managed, cross-platform runtime with C# as its primary language. This ladder moves from the ground up: language fundamentals, modern idioms, async, data querying, web APIs, configuration, persistence, query translation, runtime internals, and finally the architectural judgment that ties everything together. Each rung assumes the one below it. Verify all version-specific details against the current Microsoft docs before relying on them.

---

## Rung 1 — [Beginner] C# Foundations and the Build Loop

**Cluster:** Types vs reference types, value semantics, namespaces and `using` directives, the SDK-style project file, the build/run/test loop with the `dotnet` CLI, top-level statements, and how a .NET program goes from source to a running process.

**Handle:** Scaffold a console app with `dotnet new`, add a class library it references, and produce a build that compiles and runs from the CLI — explaining out loud what the `.csproj`, the target framework, and the resulting assembly each are.

Value types live on the stack and are copied on assignment; reference types live on the heap and share identity. Understanding this distinction early prevents an entire class of subtle mutation bugs. The `.csproj` is a declarative MSBuild description — not a makefile — and knowing how `<TargetFramework>` and `<ProjectReference>` work gives you control over the build before an IDE hides it from you.

---

## Rung 2 — [Novice] Modern C# Idioms

**Cluster:** Records and value equality, pattern matching (`switch` expressions, property/positional patterns), nullable reference types and the null-state warnings, expression-bodied members, init-only properties, immutability, and writing data-shaped types the modern way.

**Handle:** Refactor a hand-written mutable DTO-with-`Equals` class into a record with pattern-matched handling and nullable annotations enabled project-wide, then drive the warning count to zero deliberately rather than by suppressing.

Records give you structural equality, `with`-expressions, and deconstruction for free, replacing several hundred lines of boilerplate. Nullable reference types are a static-analysis overlay — enabling them project-wide forces you to reason about nullability at the API boundary rather than discovering it as a `NullReferenceException` at runtime. Pattern matching replaces chains of `is`/`as`/`if` with expressions that the compiler can exhaustiveness-check.

---

## Rung 3 — [Novice] Async/Await and the Task Model

**Cluster:** Tasks vs threads, the async state machine, awaiting and continuations, why async is about I/O concurrency not parallelism, async-all-the-way, `ConfigureAwait`, cancellation tokens, and the classic deadlock and sync-over-async traps.

**Handle:** Take a blocking I/O call path (file or HTTP) and convert it to fully async with cancellation threaded through, then demonstrate the deadlock that `.Result` would have caused and explain why the async version avoids it.

`async`/`await` compiles down to a state machine that suspends a method at each `await` and resumes it via a continuation — no extra thread is consumed during the wait. The deadlock trap arises when `.Result` or `.Wait()` blocks a thread that holds the synchronization context needed to resume the continuation; the fix is to go async all the way up the call chain, not to patch individual callsites. `CancellationToken` is not optional on library code — thread it through every I/O boundary from the start.

```mermaid
sequenceDiagram
    participant UI as UI Thread
    participant Method as Async Method
    participant IO as I/O Operation

    UI->>Method: Call, then block on .Result
    Method->>IO: await starts the I/O
    IO-->>Method: I/O completes, continuation queued
    Method-->>UI: Continuation needs the UI thread to resume
    Note over UI,Method: UI thread is stuck waiting on .Result<br/>so the continuation can never run
```

*The deadlock happens because `.Result` blocks the exact thread the continuation needs back.*

---

## Rung 4 — [Intermediate] LINQ and Deferred Execution

**Cluster:** `IEnumerable` and the iterator pattern, deferred vs immediate execution, query vs method syntax, the core operators (`Where`/`Select`/`GroupBy`/`Join`/`Aggregate`), multiple enumeration hazards, and the difference between `IEnumerable` and `IQueryable` as expression trees vs delegates.

**Handle:** Build a small data-transformation pipeline in LINQ, then prove deferred execution and the multiple-enumeration bug by instrumenting when the source is actually walked — and fix it with the right materialization.

A LINQ chain over `IEnumerable` builds a lazy pipeline; nothing executes until something pulls from it (a `foreach`, `ToList`, `Count`, etc.). Enumerating the same unevaluated query twice hits the source twice, which is silent and expensive. `IQueryable` replaces delegates with expression trees so a provider (EF Core, for example) can translate the query to SQL rather than pulling all rows into memory — understanding this boundary is the key to writing efficient data-access code.

---

## Rung 5 — [Intermediate] ASP.NET Core: Pipeline and Dependency Injection

**Cluster:** The host and request lifecycle, middleware ordering and short-circuiting, the built-in DI container, service lifetimes (singleton/scoped/transient) and captive-dependency bugs, controllers vs minimal APIs, model binding, and routing.

**Handle:** Stand up an API exposing the same endpoint as both a controller and a minimal API, register services across all three lifetimes, and write custom middleware that runs in a deliberately chosen position in the pipeline.

Middleware is an ordered chain of delegates; each component decides whether to call `next` or short-circuit. Lifetime mismatch — injecting a scoped service into a singleton — is a captive-dependency bug that causes stale or shared state across requests and is not caught at compile time. Controllers and minimal APIs share the same routing and DI substrate; the choice between them is about team convention and surface area, not capability.

```mermaid
flowchart TD
    Req[Incoming Request] --> M1[Middleware 1]
    M1 -->|"calls next()"| M2[Middleware 2]
    M1 -->|short-circuits| Resp1[Response]
    M2 -->|"calls next()"| Endpoint[Endpoint / Controller]
    M2 -->|short-circuits| Resp2[Response]
    Endpoint --> Resp3[Response]
```

*A middleware that short-circuits never hands control to anything later in the chain.*

---

## Rung 6 — [Advanced] Configuration, Options, and Auth

**Cluster:** The layered configuration system and providers, the options pattern (`IOptions`/`IOptionsSnapshot`/`IOptionsMonitor`) with validation, secrets handling across environments, and the authentication-vs-authorization split with schemes, token validation, and policy-based authorization.

**Handle:** Wire strongly-typed validated options bound from layered config, then secure endpoints with both authentication (a bearer scheme) and policy-based authorization, demonstrating a request that authenticates but is denied by policy.

Configuration layers (appsettings, environment variables, secrets, command-line) resolve in a defined precedence order; later providers win, which is how environment-specific overrides work without touching base files. Authentication establishes identity; authorization decides what that identity may do — conflating the two leads to security gaps. `IOptionsMonitor` reloads on change without a restart; `IOptions` is a snapshot at startup — choosing wrong causes either stale config or unnecessary overhead.

---

## Rung 7 — [Advanced] EF Core: Modeling and Change Tracking

**Cluster:** `DbContext` as unit-of-work, the change tracker and entity states, the model/mapping configuration, relationships and loading strategies (eager/explicit/lazy), `SaveChanges` semantics, and migrations as the schema-evolution workflow.

**Handle:** Model a small domain with relationships, generate and apply a migration, then add a second migration for a schema change — and demonstrate the change tracker by mutating a tracked entity and saving without an explicit `Update` call.

The change tracker records the original values of every fetched entity and diffs them on `SaveChanges`, generating the minimal SQL to reconcile state — which means calling `Update` on a fully tracked entity is redundant and can produce unnecessary writes. Migrations are code-first snapshots of your model; each migration captures the delta from the previous one, giving you a reproducible schema history. Lazy loading is convenient but the most common cause of N+1 queries; prefer explicit eager loading with `Include` until you have a reason to do otherwise.

```mermaid
flowchart TD
    A[DbContext fetches entity] --> B["Change tracker stores its original values"]
    B --> C[Entity mutated in memory, no Update call]
    C --> D["SaveChanges() called"]
    D --> E["Tracker diffs original vs current values"]
    E --> F[Minimal SQL generated for only the changed fields]
```

*Calling `Update` here would be redundant — the tracker already knows what changed.*

---

## Rung 8 — [Expert] EF Core: Query Translation and Performance Cliffs

**Cluster:** How LINQ-to-`IQueryable` becomes SQL, client vs server evaluation, the N+1 problem and the cartesian-explosion tradeoff of split vs single queries, projection and `AsNoTracking` for read paths, query plan/parameterization concerns, and the point where dropping to Dapper or raw SQL is the right call.

**Handle:** Capture the generated SQL for a deliberately naive query, expose its N+1 or cartesian blow-up, fix it with projection plus the right include/split strategy, and then take one hot read path down to Dapper with a written justification for the switch.

EF Core logs or intercepts generated SQL; always inspect it before shipping a data-access path to production, because what looks like a single LINQ expression can produce dozens of round trips. A single query with multiple `Include` paths over one-to-many relationships produces a cartesian product; split queries avoid the explosion at the cost of extra round trips — neither is universally correct. When the ORM mapping and change-tracking overhead exceeds the benefit for a pure read path, raw SQL via Dapper or `FromSqlRaw` is the right architectural choice, not a shortcut.

```mermaid
flowchart TD
    Q["LINQ query with multiple Include paths<br/>(one-to-many relationships)"] --> Strategy{Single query or split query?}
    Strategy -->|Single query| Cart["One SQL join<br/>(cartesian product across collections)"]
    Strategy -->|Split query| Multi[Separate SQL query per collection]
    Cart --> Cost1[Fewer round trips, inflated result set]
    Multi --> Cost2[More round trips, no row duplication]
```

*Single vs split is a round-trips-vs-duplication tradeoff, not a fix for the other's flaw.*

---

## Rung 9 — [Expert] The Runtime, GC, and Performance

**Cluster:** Managed memory and the generational GC, stack vs heap and allocation pressure, boxing, `Span` and pooling for allocation-free paths, value-type and struct tradeoffs, the thread pool and async scheduling under load, and measuring with a benchmarking harness instead of guessing.

**Handle:** Find an allocation-heavy hot path, benchmark it, cut allocations (e.g. via `Span`/pooling/struct choices), and show the GC-pressure and throughput improvement with numbers from a repeatable benchmark — not a stopwatch hunch.

The generational GC is optimized for short-lived small objects; the pathological case is creating many medium-lived objects that survive Gen0 and promote to Gen1/Gen2, triggering more expensive collections. `Span<T>` gives you a stack-allocated slice over any contiguous memory — array, stack allocation, or unmanaged — without a heap allocation, which is the basis of the high-throughput I/O pipelines in Kestrel. Benchmark with BenchmarkDotNet (or equivalent) and profile allocations with a memory profiler before optimizing; intuition about hot paths is wrong often enough that measurement is non-negotiable.

---

## Rung 10 — [Master] Architecting and Leading .NET Systems

**Cluster:** Boundary and layering decisions, controllers-vs-minimal-APIs and EF-vs-Dapper as system-level policy, cross-cutting concerns (resilience, observability, validation) as deliberate architecture, testing strategy across the stack, and writing the rationale that lets a team make consistent .NET decisions.

**Handle:** Author an architecture decision record for a non-trivial service that picks a position on each major axis from the earlier rungs (API style, data-access strategy, config/auth approach, async and performance budget) with explicit tradeoffs and the conditions under which you'd revisit each.

An ADR is not a preference document — it records the forces at play, the decision, and the conditions that would cause you to revisit it, so future engineers understand the reasoning rather than just the outcome. Cross-cutting concerns (structured logging, distributed tracing, resilience policies, input validation) belong in the composition root and middleware pipeline, not scattered through business logic; choosing where they live is an architectural act. The most important skill at this rung is knowing which earlier-rung decisions are load-bearing for your specific system and which are reversible — and communicating that clearly to a team.
