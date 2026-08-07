# C# / .NET — ASP.NET Core, EF Core, LINQ: The Full Ladder

This is a ten-level mini-course covering the .NET platform end to end: the C# language and build loop, modern idioms, async, LINQ, ASP.NET Core's pipeline and DI, configuration and auth, EF Core modeling and query performance, the runtime/GC, and finally the architectural judgment that ties it all together. Each level assumes the ones below it. By the end you should be able to reason about a .NET web service from `dotnet build` all the way up to writing an Architecture Decision Record that a team can execute against without you in the room.

**How to use this lesson:** Read it top to bottom the first time — the levels build on each other deliberately. After that, treat it as a reference: jump to a level when you need to refresh a concept, and use the glossary at the end for quick lookups. Ask questions aloud as you go; each level names the exact hands-on "Prove it" artifact you'd build to actually internalize the material.

Note throughout: this is a fast-moving platform. Version-specific details (exact TFMs, default thresholds, package names) should be verified against current Microsoft docs before you rely on them in production.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Scaffold, build, and run a .NET solution; explain value vs. reference types and what the compiler/runtime actually do |
| 2 | Novice | Write idiomatic modern C#: records, pattern matching, nullable reference types, immutability |
| 3 | Novice | Understand async/await as a state machine; avoid sync-over-async deadlocks; thread cancellation properly |
| 4 | Intermediate | Use LINQ fluently; understand deferred execution and the `IEnumerable` vs `IQueryable` boundary |
| 5 | Intermediate | Trace a request through ASP.NET Core's middleware pipeline and DI container; avoid captive dependencies |
| 6 | Advanced | Wire layered, validated configuration via the Options pattern; secure endpoints with authentication and policy-based authorization |
| 7 | Advanced | Model a domain in EF Core; understand the change tracker and manage schema evolution via migrations |
| 8 | Expert | Read EF Core's generated SQL; diagnose and fix N+1 and cartesian explosion; know when to drop to Dapper |
| 9 | Expert | Understand the generational GC and allocation pressure; use Span/pooling/structs; benchmark rather than guess |
| 10 | Master | Make system-level architecture decisions across all the above axes and write them down as ADRs a team can follow |

---

## Level 1 — [Beginner] C# Foundations and the Build Loop

**Capability:** Scaffold a project with `dotnet new`, write top-level statements, explain value vs. reference types, and understand what the `.csproj`, compiler, and runtime each do.

**Cluster:** Value types vs. reference types, namespaces and `using` directives, the SDK-style project file, the build/run/test loop with the `dotnet` CLI, top-level statements, source-to-running-process pipeline.

### Teaching

Two things live on your machine: the **.NET SDK** (the toolchain — Roslyn compiler, `dotnet` CLI, build targets — used while developing) and the **.NET Runtime** (the CLR, GC, base class libraries — used to actually execute compiled code). A production server needs only the runtime; your dev machine needs the SDK. `dotnet run` compiles with the SDK then hands the result straight to the runtime.

The pipeline every build runs: `.cs` files → **Roslyn** compiles them to **IL** (Intermediate Language, a platform-neutral bytecode) → the IL lives inside an **assembly** (a `.dll`, even for "executable" console apps) → at runtime the **CLR** loads the assembly and the **JIT** compiler translates IL to native machine code the first time each method is called. This two-phase design (compile once to IL, JIT per platform) is why .NET code is portable across OSes.

The **`.csproj`** is a declarative MSBuild file, not a makefile. In modern **SDK-style** format it's minimal: `Sdk="Microsoft.NET.Sdk"` pulls in hundreds of default build targets (`Microsoft.NET.Sdk.Web` for web projects); `OutputType` (`Exe` vs `Library`) decides whether you get a runnable entry point; `TargetFramework` (a TFM like `net8.0`) controls which API surface you compile against; `Nullable` and `ImplicitUsings` turn on the modern compiler conveniences covered in Level 2. Crucially, SDK-style projects auto-include every `.cs` file under the directory — you don't hand-register source files. Multiple related projects are grouped in a **solution file** (`.sln`), which the CLI and IDEs use to build everything in dependency order without you managing that order manually.

**Namespaces** prevent type-name collisions (`System.IO.File` vs. `Acme.Storage.File`); a **`using` directive** brings a namespace into scope so you can use short names. With `ImplicitUsings` enabled, the SDK auto-generates the common ones.

The **value type vs. reference type** distinction is foundational and prevents a whole class of mutation bugs. Value types (`int`, `double`, `struct`, `enum`) live inline — on the stack for locals, embedded in the containing object for fields — and assignment copies the data:
```csharp
int a = 5; int b = a; b = 99; // a is still 5
```
Reference types (`class`, `string`, arrays, delegates) live on the managed heap; a variable holds a reference (pointer), and assignment copies the *reference*, so two variables can alias the same object:
```csharp
var list1 = new List<int>{1,2,3}; var list2 = list1; list2.Add(4);
// list1.Count is now 4 — same underlying object
```
`string` is technically a reference type but is immutable, so it behaves like a value type in practice — every "modifying" operation actually returns a new string.

**Top-level statements** (C# 9+) let you skip the `class Program { static void Main }` boilerplate — the compiler synthesizes it. Only one file per project may use this form.

The everyday **CLI loop**: `dotnet new <template>` scaffolds, `dotnet build` compiles, `dotnet run` builds-then-runs, `dotnet test` runs test projects, `dotnet add reference`/`dotnet add package` wire dependencies, `dotnet publish` produces deployable output. `obj/` holds intermediate build artifacts; `bin/` holds final output. Both are regenerable — never commit them.

**Prove it:** Scaffold a console app with `dotnet new`, add a class library it references via `dotnet add reference`, and produce a build that compiles and runs from the CLI — narrating out loud what the `.csproj`, the target framework, and the resulting assembly each are.

---

## Level 2 — [Novice] Modern C# Idioms

**Capability:** Reach for `record` for value equality, use switch/property/positional pattern matching instead of if-chains, write `init`-only immutable types, and treat nullable warnings as a design signal with zero warnings left unaddressed.

**Cluster:** Records and value equality, pattern matching (switch expressions, property/positional patterns), nullable reference types and null-state warnings, expression-bodied members, init-only properties, immutability.

### Teaching

Before records, a plain `class` gave you **reference equality** — two objects are equal only if literally the same instance, even with identical field values — forcing developers to hand-write `Equals`/`GetHashCode`/`ToString`, which aged badly. A **record** (`record class`, or `record struct` for stack-allocated small data) is a type where the compiler generates all of that from the primary constructor's properties: two records are equal if their *values* are equal, full stop. `public record OrderLine(string Sku, int Quantity, decimal UnitPrice);` gets you `Equals`, `GetHashCode`, `==`, `!=`, `ToString`, and `Deconstruct` for free. The **`with` expression** (`original with { UnitPrice = 7.99m }`) produces a modified copy without mutating the original — this is the immutability story: you never mutate, you project. Watch out: records generate value equality only over primary-constructor properties, and collection properties (`List<T>`) still compare by reference since `List<T>` doesn't override `Equals` — two records holding "equal" lists can compare unequal. Also, records are wrong for EF Core entities with database identity (value equality would make two different rows with identical data compare equal) — use classes for those, records for DTOs/value objects.

**Init-only properties** (the `init` accessor) let you keep object-initializer syntax (`new Foo { Bar = 1 }`) while forbidding mutation after construction — records use `init` internally, but you can also apply it to plain classes. Watch for serializer compatibility: System.Text.Json handles `init` natively; older/third-party deserializers may not.

**Nullable reference types (NRT)**, enabled via `<Nullable>enable</Nullable>`, is a *static-analysis overlay*, not a runtime guard — the compiler tracks null-state through your code and warns (not errors) at points where a `null` might slip through unguarded. `string` is non-nullable by default; `string?` explicitly allows null. The discipline: for every warning, ask "can this actually be null here?" — if yes, annotate `T?` and handle it; if it must never be null, guard with `ArgumentNullException.ThrowIfNull`; only use the **null-forgiving operator `!`** with a comment justifying your certainty — sprinkling `!` everywhere to silence warnings is like ripping out a smoke detector. Enable NRT at the *project* level, not file-by-file — mixed enablement produces confusing cross-boundary warnings.

**Pattern matching** replaces `is`/`as`/if-chains with compiler-checked exhaustive expressions. A **switch expression** returns a value: `shape switch { Circle c => ..., _ => ... }`. **Property patterns** match on data shape (`{ Status: OrderStatus.Shipped, IsExpress: true }`), **positional patterns** deconstruct (records generate `Deconstruct` automatically, enabling `(> 0, > 0) => "first"` style matches). The compiler warns on non-exhaustive switches — always include a `_` discard arm, since even closed enums can be cast from arbitrary integers at runtime.

**Expression-bodied members** (`=>` instead of braces+return) are purely cosmetic — identical IL — use where it genuinely reads better, not to force multi-step logic into one line.

**Prove it:** Refactor a hand-written mutable DTO-with-`Equals` class into a record with pattern-matched handling and nullable annotations enabled project-wide, driving the warning count to zero deliberately rather than by suppression.

---

## Level 3 — [Novice] Async/Await and the Task Model

**Capability:** Explain `async`/`await` as a compiler-generated state machine (not extra threading), write `async Task` all the way up the call stack, thread `CancellationToken` through I/O, and explain/avoid the sync-over-async deadlock.

**Cluster:** Tasks vs. threads, the async state machine, awaiting and continuations, why async is about I/O concurrency not parallelism, async-all-the-way, `ConfigureAwait`, cancellation tokens, the deadlock and sync-over-async traps.

### Teaching

A **`Thread`** is an OS-level construct with a stack and scheduler slot — expensive to create. A **`Task`** is a promise, not a thread. Calling an async I/O method (`HttpClient.GetAsync`) hands the request to the OS's I/O completion mechanism; the calling thread is released back to the **thread pool**; when the OS signals completion, a pool thread resumes your code. Most of the time there's no dedicated thread sitting behind a pending `Task` — this is why async is about **I/O concurrency, not parallelism**: you're not running more work simultaneously, you're freeing threads during I/O waits so a server handling hundreds of concurrent requests doesn't need hundreds of idle threads.

The compiler rewrites an `async` method into an **async state machine** — a generated class implementing `IAsyncStateMachine` with a `MoveNext()` method that's effectively a `switch` over suspension points. Each `await` becomes a state transition; local variables become fields on the state machine object so they survive suspension (they can't live on the call stack, which unwinds). An **awaiter** (from `.GetAwaiter()`) exposes `IsCompleted` and `OnCompleted`; if the task is already done, execution continues synchronously with no suspension; otherwise the rest of the method is registered as a **continuation** callback.

A **`SynchronizationContext`** is an abstraction over "which thread continuations should resume on." ASP.NET Core deliberately installs none (no "UI thread" concept in a web server); older ASP.NET, WinForms, and WPF do install one. **`ConfigureAwait(false)`** tells the awaiter not to marshal back to the captured context — good practice in library code regardless of environment, and load-bearing for avoiding deadlocks where a context exists.

`await` only appears inside `async` methods, and an `async` method returns an incomplete `Task` that the caller must also `await` — this creates the **async-all-the-way** rule: propagate async from the innermost I/O call to the outermost entry point. Breaking the chain with **`.Result`** or **`.Wait()`** (**sync-over-async**) blocks a thread. In an environment with a synchronization context this causes the **classic deadlock**: `.Result` blocks the calling thread; the awaited operation completes and its continuation needs to marshal back to that same (now-blocked) thread; neither side can proceed. ASP.NET Core has no sync context so this specific deadlock is less likely there, but blocking thread-pool threads with `.Result` still causes **thread-pool starvation** under load. The fix is always the same: `await` instead of `.Result`, all the way up.

**`CancellationToken`** is a lightweight cooperative-cancellation signal, created via `CancellationTokenSource` (often with a timeout) and passed through every async call in the chain — not optional on library code. If cancelled, downstream awaits that respect the token throw `OperationCanceledException`. Forgetting to pass the token to one call in the chain means cancellation isn't observed at that point.

Common pitfalls: `async void` (only legitimate for framework event handlers — exceptions are unobservable and crash the process otherwise, so prefer `async Task`); inconsistent `ConfigureAwait(false)` placement (apply it to every await in library code, not just the first); using `Task.Run` for I/O work (wastes a thread pool thread — reserve `Task.Run` for CPU-bound work); awaiting in tight loops without periodic `ct.ThrowIfCancellationRequested()` checks; and ignoring a returned Task ("fire and forget" without observing exceptions).

**Prove it:** Convert a blocking I/O call chain to fully async with cancellation threaded through, then demonstrate the deadlock `.Result` would have caused and explain precisely why the async version avoids it.

---

## Level 4 — [Intermediate] LINQ and Deferred Execution

**Capability:** Use core LINQ operators fluently, prove and fix deferred-execution/multiple-enumeration bugs by instrumenting a source, and articulate why `IQueryable` (expression trees) differs from `IEnumerable` (compiled delegates).

**Cluster:** `IEnumerable` and the iterator pattern, deferred vs. immediate execution, query vs. method syntax, core operators (`Where`/`Select`/`GroupBy`/`Join`/`Aggregate`), multiple enumeration hazards, `IEnumerable` vs. `IQueryable`.

### Teaching

`foreach` works on anything exposing `GetEnumerator()`, returning an object with `MoveNext()` (advance, or return false when exhausted) and `Current`. LINQ operators wrap this: `Where`'s enumerator calls the upstream enumerator's `MoveNext()`, skips failing elements, surfaces the next pass. Many operators are literally implemented with **`yield return`**, which turns a method into a state machine that suspends at the yield and resumes exactly there on the next `MoveNext()` — no intermediate array, elements flow one at a time.

This is **deferred execution**: writing a LINQ chain builds a description of work — a "recipe" — that does nothing until something pulls from it. That "something" is always a materializing/aggregating call: `foreach`, `ToList()`, `ToArray()`, `Count()`, `Sum()`, `First()`, `Any()`, etc. Operators split into three buckets: **streaming/deferred** (`Where`, `Select`, `Take`, `Skip` — process one element at a time on demand), **non-streaming/deferred** (`OrderBy`, `GroupBy`, `Join` on `IEnumerable` — must buffer the *entire* input before yielding the first result, because e.g. a sort can't know the minimum without seeing everything), and **immediate** (`ToList`, `Count`, `First`, `Any` — force the walk right now). `First()`/`Any()`/`Take(n)` **short-circuit**: they stop pulling from the source the instant they have enough information.

Because a query is just a recipe, enumerating it twice re-runs the whole pipeline against the source — this is **multiple enumeration**. Harmless-but-wasteful against a stable in-memory `List<T>`; dangerous against a database query, network stream, or file reader (can hit the resource twice, or throw on the second pass if the stream is exhausted). The fix is always to materialize once (`.ToList()`) and reuse the concrete collection. A related mistake: calling `.Count()` then `foreach`-ing the same unmaterialized `IEnumerable` walks the source twice when a single `.ToList()` plus `.Count` (a property, O(1)) would do it once.

`IEnumerable<T>`'s LINQ operators (in `System.Linq.Enumerable`) take compiled `Func<T,...>` delegates and run in-process against objects already in memory. `IQueryable<T>` extends `IEnumerable<T>` with an `Expression` and a `Provider`; its operators (in `System.Linq.Queryable`) take `Expression<Func<T,...>>` — **uncompiled expression trees**, inspectable data rather than executable bytecode. A provider (EF Core) reads that tree at materialization time and translates the *whole* composed query into something else — SQL, in EF Core's case — rather than pulling all rows into memory and filtering in C#. This is the conceptual bridge that makes EF Core click: `db.Orders.Where(...).Select(...).ToList()` never compiles the lambda into a delegate; it's captured as a tree and handed to the SQL translator. The moment you call `.AsEnumerable()` on an `IQueryable`, you switch to the in-memory world — any further operators run as C# delegates against whatever rows were already fetched. Doing this before you've finished filtering is the classic "accidental table scan" mistake (formalized further in Level 8).

**Query syntax** (`from x in source where ... select ...`) and **method syntax** (`.Where(...).Select(...)`) compile to identical IL — the compiler desugars query syntax into method calls. Query syntax reads well for multi-source joins; method syntax composes better and supports operators with no query keyword (`Skip`, `Take`, `Aggregate`).

**Prove it:** Build a small data-transformation LINQ pipeline, then prove deferred execution and the multiple-enumeration bug by instrumenting exactly when the source is walked — and fix it with the right materialization.

---

## Level 5 — [Intermediate] ASP.NET Core: Pipeline and Dependency Injection

**Capability:** Trace a request from `WebApplication.CreateBuilder` through middleware to a handler and back, register services with correct lifetimes, and explain why injecting scoped into singleton is a bug.

**Cluster:** Host and request lifecycle, middleware ordering and short-circuiting, the built-in DI container, service lifetimes (singleton/scoped/transient) and captive dependencies, controllers vs. minimal APIs, model binding, routing.

### Teaching

`WebApplication.CreateBuilder(args)` builds a **generic host** (`IHost`) — the runtime container managing app lifetime, configuration, logging, and DI. Two distinct phases run in sequence: **service registration** (everything added to `builder.Services` before `Build()` — the **composition root**, the single place the whole object graph is declared; the container is sealed after `Build()`, so registering later throws or is ignored) and **pipeline construction** (everything added via `app.Use*()`/`app.Map*()` after `Build()` — the ordered middleware chain).

**Middleware** is a delegate of the shape `async Task(HttpContext ctx, RequestDelegate next)`: code before `await next(ctx)` runs on the way in, code after runs on the way out (response phase). The framework composes registered middleware into one chained `RequestDelegate`. **Short-circuiting** happens when middleware doesn't call `next` — e.g. auth middleware rejecting an invalid token with a 401 without ever reaching downstream middleware or the endpoint. **Ordering is load-bearing**, not stylistic: `ExceptionHandler` first (to catch everything downstream), then transport concerns, `Routing` before `Authorization` (authorization needs to know which endpoint matched), `Authentication` before `Authorization` (authorization needs to know *who's asking* before deciding what they can do). Getting this wrong produces bugs that are hard to reproduce, not compile errors.

The built-in **DI container** (`Microsoft.Extensions.DependencyInjection`) resolves services by declared constructor-parameter type. Three **service lifetimes**: **Singleton** (one instance for the app's whole life, shared by everyone — must be thread-safe), **Scoped** (one instance per request/scope — `DbContext` is the canonical example), **Transient** (a new instance every resolution). The container creates a new **scope** per HTTP request automatically.

The **captive dependency** bug is the most consequential lifetime mistake: a singleton holding a reference to a scoped service. The singleton lives forever, so the scoped service (which may hold per-request state like a DB connection) never gets refreshed or disposed — a captured `DbContext` serves stale data and accumulates uncommitted changes indefinitely. The framework's **scope validation** (development mode) detects this at startup and throws `InvalidOperationException` rather than letting it fail silently at runtime — never disable scope validation to make the error go away; fix the lifetime instead. A subtler variant: injecting `IServiceProvider` into a singleton and resolving a scoped service from it manually — scope validation won't catch this because you're not injecting the scoped type directly. The correct pattern for a singleton that occasionally needs scoped services is injecting `IServiceScopeFactory` and creating an explicit scope (`await using var scope = scopeFactory.CreateAsyncScope();`).

**Controllers** use attribute-based routing (`[Route]`, `[HttpGet]`, `[ApiController]`) with convention-driven model binding (`[FromQuery]`, `[FromBody]`, `[FromRoute]`); `[ApiController]` also activates automatic 400 responses on invalid `ModelState`. **Minimal APIs** declare routes directly on `WebApplication` with lambdas (`app.MapGet("/x/{id}", (int id, ISvc svc) => svc.Get(id))`) — lower ceremony, less startup overhead, easier isolated testing. Both share the same routing/DI substrate and can coexist; the choice is about team convention and API surface size (many related endpoints sharing filters → controllers; a small focused service → minimal APIs), not raw capability. **Model binding** parses route data, query string, form body, then JSON body in that precedence order. A common trap: simple types (`string`, `int`) bind from route/query by default, *not* the body — you need `[FromBody]` or a wrapper record for a simple type to come from a JSON body.

**Prove it:** Stand up an API exposing the same endpoint as both a controller and a minimal API, register services across all three lifetimes, and write custom middleware placed deliberately in the pipeline — then trigger the captive-dependency error on purpose and read what the framework tells you.

---

## Level 6 — [Advanced] Configuration, Options, and Auth

**Capability:** Layer configuration sources correctly, bind strongly-typed validated options with the right interface for the consumer's lifetime, and secure endpoints with authentication *and* policy-based authorization, understanding the difference between the two.

**Cluster:** Layered configuration system and providers, the options pattern (`IOptions`/`IOptionsSnapshot`/`IOptionsMonitor`) with validation, secrets handling across environments, authentication vs. authorization, schemes, token validation, policy-based authorization.

### Teaching

ASP.NET Core configuration is a **layered key-value store**: providers stack in order and later ones win for the same key — `appsettings.json` (base, committed) → `appsettings.{Environment}.json` → environment variables (`Jwt__Issuer` maps to JSON key `Jwt:Issuer` — double underscore because colons aren't valid in many shells) → command-line args → User Secrets (development only, never committed). `IConfiguration` gives raw string-typed access (`config["Jwt:Issuer"]`) but no type safety, validation, or reload behavior.

The **options pattern** binds a config section to a strongly-typed POCO and injects it, with three interfaces distinguished by reload behavior: **`IOptions<T>`** reads once at first access and never refreshes (fine for values fixed for the process's life); **`IOptionsSnapshot<T>`** re-reads per request/scope (for scoped services that should see changes between requests); **`IOptionsMonitor<T>`** reflects the current value on every `.CurrentValue` access and supports `.OnChange(...)` callbacks (for singletons/background services needing live config). Pick based on the *consumer's* lifetime, not just whether you want change-sensitivity — an `IOptionsSnapshot<T>` injected into a singleton is a footgun. Validation matters as much as binding: `.ValidateDataAnnotations()` (via `[Required]`, `[MinLength]`, etc. on the options class) plus `.ValidateOnStart()` makes the app **crash at startup** with a descriptive error if config is malformed — far better than discovering a missing secret twenty minutes into a deploy via a 500 on first use.

**Authentication** establishes *who* is asking — it populates `HttpContext.User` with a `ClaimsPrincipal` built from **claims** (name/value facts like `sub`, `department`, `role`). **Authorization** decides *what that identity may do* by reading `HttpContext.User` against policies. These are deliberately separate systems: a request can authenticate perfectly and still be denied. The **JWT bearer** flow: client sends `Authorization: Bearer <token>`; middleware extracts it, validates the signature against the configured signing key, validates issuer/audience/expiry (with a configured **clock skew** tolerance), and on success builds the `ClaimsPrincipal`; on failure it short-circuits with 401 — but only for endpoints that actually require authentication, since authentication middleware itself doesn't enforce anything.

**Policy-based authorization** registers named policies composed of requirements (`AddPolicy("EngineeringOnly", p => p.RequireClaim("department", "engineering"))`), evaluated by `IAuthorizationHandler` implementations that call `context.Succeed()`/`Fail()`. This is preferred over inline role-string checks because it centralizes and audits authorization logic. The **401 vs. 403 distinction** is the clearest proof the two systems are separate: 401 means "I don't know who you are" (re-authenticate); 403 means "I know exactly who you are, and the answer is no" (a new token won't help — this is a permission gap, not an identity gap). Clients should handle these differently rather than lumping them together as "auth error."

Secrets never belong in `appsettings.json` (which is typically committed) — use User Secrets locally and environment variables or a secrets manager (Key Vault, Secrets Manager) in production, gated behind `[Required]` + `ValidateOnStart()` so a missing secret fails loudly at deploy time rather than serving silently-empty values.

**Prove it:** Wire strongly-typed validated options bound from layered config, then secure endpoints with both bearer authentication and policy-based authorization, demonstrating a request that authenticates successfully but is still denied by policy (a 403, not a 401).

---

## Level 7 — [Advanced] EF Core: Modeling and Change Tracking

**Capability:** Treat `DbContext` as a unit-of-work, understand entity states and how `SaveChanges` diffs and emits SQL, configure relationships and loading strategies deliberately, and evolve schema through migrations.

**Cluster:** `DbContext` as unit-of-work, the change tracker and entity states, model/mapping configuration, relationships and loading strategies (eager/explicit/lazy), `SaveChanges` semantics, migrations as schema-evolution workflow.

### Teaching

`DbContext` is both the **session** and the **unit of work**: it holds the **change tracker** (a dictionary of tracked entities keyed by identity, each with an original-value snapshot), the `DbSet<T>` query roots, and the compiled **model** describing how types map to tables. It's designed for one short logical operation and then disposal — in ASP.NET Core it's registered **scoped** by default (one per request), which is exactly right; registering it as a singleton is a serious bug (not thread-safe, accumulates state forever, corrupts concurrent requests' data).

Every tracked entity carries an **entity state**: `Detached` (not tracked), `Unchanged` (tracked, nothing changed), `Added` (→ `INSERT`), `Modified` (→ `UPDATE`), `Deleted` (→ `DELETE`). When you query through EF Core, it materializes the object and registers a **snapshot** of every property value. Mutating a tracked entity's properties does *not* immediately flip its state — the diff happens lazily, inside `SaveChanges()`'s internal **`DetectChanges()`** call, which walks every tracked entity, compares current values against the snapshot, and flips `Unchanged`→`Modified` for anything that differs. This is why calling `ctx.Update(entity)` on an already-tracked entity is not just redundant but actively harmful: it force-marks *every* property `Modified`, generating an UPDATE that overwrites columns you never touched (a risk for concurrent writes to other fields) — instead, load through a tracking query, mutate only what changed, and let `SaveChanges` do the diff. `DetectChanges` is O(n) over tracked entities, so read-only queries that don't intend to save should use **`AsNoTracking()`** to skip the identity map and snapshot overhead entirely — but a query loaded with `AsNoTracking()` and then mutated silently does nothing on `SaveChanges` (no error, no UPDATE), because it was never registered.

The **model** — how C# types map to tables/columns/keys/relationships — is built once at startup in `OnModelCreating`, from a mix of **conventions** (e.g. `Id` or `<Type>Id` inferred as primary key), **data annotations** (`[Required]`, `[MaxLength]`), and the **Fluent API** (`modelBuilder.Entity<T>()...`), which is the most powerful and explicit approach for anything non-obvious (composite keys, owned types, cascade behavior, decimal precision — always configure decimal precision explicitly; provider defaults vary and can silently truncate).

Three **loading strategies** for relationships: **Eager loading** via `.Include()`/`.ThenInclude()` fetches related data in the same query (a JOIN, or a follow-up batch query) — use when you know upfront what you need. **Explicit loading** (`context.Entry(entity).Collection(...).LoadAsync()`) fetches on demand for an entity already in memory — good when you conditionally need related data. **Lazy loading** (navigation proxies) fires a query automatically the instant you access an unread navigation property — convenient but the single most common cause of N+1 query bugs (detailed in Level 8), since it silently issues one round-trip per access inside a loop.

A **migration** is a generated pair of `Up()`/`Down()` C# methods describing one incremental, reversible schema delta, produced by `dotnet ef migrations add <Name>` diffing your current model against the last recorded **model snapshot**. `dotnet ef database update` applies pending migrations, tracked in a `__EFMigrationsHistory` table. Never hand-edit the snapshot file; never delete or modify an *already-applied* migration (it desyncs the snapshot from reality — roll back with `dotnet ef database update <PreviousName>` then `dotnet ef migrations remove` instead). Always inspect generated migrations before applying — the tooling can misinterpret ambiguous models (e.g. two navigation properties between the same types).

**Prove it:** Model a small domain with relationships, generate and apply a migration, then add a second migration for a schema change — demonstrating the change tracker along the way by mutating a tracked entity and saving without any explicit `Update` call, and observing that the state is `Unchanged` both immediately after the property assignment and again after `SaveChanges` completes.

---

## Level 8 — [Expert] EF Core: Query Translation and Performance Cliffs

**Capability:** Read EF Core's generated SQL, diagnose and fix N+1 and cartesian explosion, apply `AsNoTracking`/projection for read paths, and make an evidence-based call about dropping to Dapper.

**Cluster:** LINQ-to-`IQueryable` → SQL translation, client vs. server evaluation, N+1 vs. cartesian-explosion tradeoff (split vs. single queries), projection and `AsNoTracking` for reads, query plan/parameterization, when Dapper/raw SQL is the right call.

### Teaching

Writing `db.Orders.Where(...).OrderByDescending(...).Take(20)` builds an expression tree; nothing touches the database until a materializing call (`ToListAsync`, `FirstOrDefaultAsync`, `foreach`) forces it. At that moment EF Core's provider-specific translator walks the tree and emits SQL. The **N+1 problem**: loading N parent rows then firing one additional query per parent for related data — typically via lazy-loading a navigation property inside a loop. A page of 20 orders accessing `order.Customer.Name` and `order.LineItems.Count` in a loop can generate **41 queries** (1 + 20 + 20) instead of 1. **Cartesian explosion**: eagerly including two independent one-to-many navigations in a single query (`.Include(o => o.LineItems).Include(o => o.Notes)`) produces one JOIN-heavy query whose row count is the *product* of the collection sizes — 10 orders × 8 line items × 4 notes = 320 rows to represent what's conceptually ~180 records, with EF Core deduplicating in memory as it hydrates. **Client evaluation**: when a predicate/projection contains something untranslatable (a custom C# method call, an unmapped operation), modern EF Core (3.0+) throws for top-level predicates rather than silently pulling the whole table and filtering in-process — but partial client evaluation inside projections can still sneak through, so the rule is always: *look at the SQL, never assume the query you wrote is the query that ran.*

The fix for N+1 on read paths is almost always **projection**: `.Select()` into a DTO inside the `IQueryable` chain, letting EF Core translate navigation accesses into JOINs or correlated subqueries rather than triggering per-row round-trips — this is the single biggest read-path performance lever, because once EF Core knows you don't need the full tracked entity graph, it can inline everything into one SQL statement. The fix for cartesian explosion is **`.AsSplitQuery()`**, which issues one query per collection navigation instead of one giant join — trading more round-trips for no row multiplication; the tradeoff is consistency (data could change between the separate round-trips, acceptable for most UI reads but not for a point-in-time financial snapshot, where `.AsSingleQuery()` or an explicit transaction is the right call instead). **`AsNoTracking()`** on read-only queries skips the identity map and state snapshots entirely — typically a real (if workload-dependent) throughput improvement on heavy read paths; note it's moot once you're projecting into a DTO, since you're not materializing tracked entity types at all.

**Materializing before filtering** is a related trap: calling `.ToListAsync()` and *then* `.Where(...)` in C# pulls the whole table first — keep the full chain as `IQueryable<T>` until the single final materializing call, so filters/limits land in SQL. **Parameterization** matters for query-plan reuse: EF Core parameterizes values by default (`WHERE [o].[CustomerId] = @p0`), enabling the database to cache and reuse execution plans; accidentally generating unique SQL text per call (e.g. via certain `.Contains()` patterns with variable-length collections) poisons the plan cache.

The escalation to **Dapper** (a lightweight micro-ORM that maps SQL result sets to POCOs but generates no SQL, tracks no changes, runs no migrations) or raw SQL (`FromSqlRaw`/`ExecuteSqlRaw`, always parameterized to avoid injection) is the right architectural call — not a concession — when a read path returns a flat projection with no object graph, needs a join/aggregation EF Core translates poorly, is called at high frequency, and sits under a tight latency SLA. The discipline is: look at the generated SQL first; if it's reasonable, keep EF Core; switch only with captured evidence (actual SQL + timing numbers), and keep the justification in writing, not just in your head. Never enable `EnableSensitiveDataLogging()` (which logs literal parameter values — PII, amounts) outside development.

**Prove it:** Capture the generated SQL for a deliberately naive query, expose its N+1 or cartesian blow-up with real row/query counts, fix it with projection plus the right include/split strategy, then take one hot read path down to Dapper with a written justification citing the actual SQL and timing evidence.

---

## Level 9 — [Expert] The Runtime, GC, and Performance

**Capability:** Understand the generational GC and allocation pressure, use `Span<T>`/pooling/struct choices to eliminate unnecessary allocations, and benchmark with a real harness rather than a stopwatch hunch.

**Cluster:** Managed memory and the generational GC, stack vs. heap and allocation pressure, boxing, `Span`/pooling for allocation-free paths, value-type/struct tradeoffs, thread pool and async scheduling under load, benchmarking discipline.

### Teaching

The .NET GC divides the managed heap into **generations**: **Gen 0** (the nursery — small, collected frequently and cheaply; most short-lived objects die here), **Gen 1** (buffer zone for Gen-0 survivors), **Gen 2** (long-lived objects — a Gen 2 collection is a **full GC**, scanning the entire heap, and can pause for tens of milliseconds under allocation-heavy load), and the **Large Object Heap (LOH)** for objects above roughly 85 KB (verify the current threshold), collected alongside Gen 2 and historically prone to fragmentation since it wasn't compacted by default. **Allocation pressure** — the rate of new memory handed out — drives a chain reaction: high pressure means frequent Gen 0 collections, which promote more survivors, which fill Gen 1 then Gen 2, triggering the expensive full GCs. "Allocate less" is the universal first fix.

**Value types** (structs, primitives) as local variables live on the **thread stack** — not GC-tracked at all; the stack frame popping on method return reclaims them for free. **Reference types** always live on the heap. The boundary gets subtle: a struct field *inside* a class lives on the heap as part of that object; a value type **boxed** into `object` or an interface is a separate heap allocation. **Boxing** is invisible in source and easy to trigger accidentally (`object boxed = someInt;`, passing a struct to a non-generic API, storing structs in non-generic collections) — in a tight loop processing millions of records, repeated boxing causes a proportional number of heap allocations.

**`Span<T>`** is a stack-only **ref struct** — a zero-copy view over contiguous memory (a heap array, `stackalloc` stack memory, or unmanaged memory) that eliminates allocation for common operations like string slicing (`line.AsSpan()[..comma]` instead of `Substring`, which allocates a new string). Because it's a ref struct, the compiler forbids storing it on the heap, boxing it, or capturing it in an `async` method's state machine (which *is* heap-allocated) — for values that must cross an `await`, use **`Memory<T>`** instead, a heap-safe wrapper you can convert to a `Span<T>` within synchronous sections. **Object pooling** (`ArrayPool<T>.Shared.Rent()`/`.Return()` in a try/finally, or `Microsoft.Extensions.ObjectPool` for arbitrary objects) reuses expensive-to-create buffers instead of allocating and discarding them per call — always return pooled arrays, or the pool silently falls back to fresh allocation and memory climbs.

**Structs vs. classes** for small, short-lived data: converting a class to a struct eliminates a heap allocation, but value types are *copied* on every assignment and method call — a large struct (rule of thumb: above roughly 16 bytes, verify current guidance) passed through several method calls can be slower than a class (which always passes an 8-byte pointer regardless of the object's size). Use `readonly struct` to let the compiler enforce immutability and enable `in`-parameter optimization, and reach for struct only when the data is genuinely small and short-lived.

The **thread pool** dynamically sizes itself via a **hill-climbing algorithm** — it injects threads slowly, backs off when throughput plateaus. **Thread pool starvation** occurs when synchronous blocking (`.Result`, `Thread.Sleep`, blocking I/O) occupies all pool threads; async continuations queue up and latency spikes even though CPU looks idle. Recovery is slow (seconds), so the fix is always to write truly async I/O paths and never block synchronously inside pool threads.

**BenchmarkDotNet** is the standard benchmarking library — it handles JIT warmup, statistical reporting, and (via `[MemoryDiagnoser]`) reports allocated bytes and GC generation counts per operation, with `[Benchmark(Baseline = true)]` for ratio comparisons. A `Stopwatch` in a tight loop is almost never reproducible because it doesn't account for JIT warmup or GC interference — always run benchmarks in **Release** mode; Debug-mode numbers are close to meaningless for performance claims. Before optimizing anything, profile first (`dotnet-trace`, a memory profiler) to find the *actual* hot path — allocation-heavy startup code is almost never the bottleneck; per-request hot loops almost always are. And even after measuring: not every allocation reduction is worth the added code complexity — ask whether the path runs thousands of times per second, whether the benchmark shows a meaningful (10%+) gain, and whether the optimized code stays readable and testable.

**Prove it:** Find an allocation-heavy hot path, benchmark it with BenchmarkDotNet, cut allocations via Span/pooling/struct choices, and show the GC-pressure and throughput improvement with actual numbers from a repeatable benchmark — not a stopwatch hunch.

---

## Level 10 — [Master] Architecting and Leading .NET Systems

**Capability:** Make system-level boundary and policy decisions across every axis from the earlier levels, and write the rationale — an Architecture Decision Record — that lets a team make consistent decisions without you in the room.

**Cluster:** Boundary/layering decisions, controllers-vs-minimal-APIs and EF-vs-Dapper as system-level policy, cross-cutting concerns (resilience, observability, validation) as deliberate architecture, testing strategy across the stack, writing rationale that scales beyond one person.

### Teaching

At this tier, the job is no longer "make a good individual choice" — it's "set the conditions under which the whole team consistently makes good choices without you in the room." Fifteen .NET services each making locally-reasonable but undocumented choices (Controllers here, Minimal APIs there; EF Core here, raw ADO.NET there; secrets in `appsettings.json` somewhere) don't add up to fifteen well-reasoned services — they add up to fifteen codebases each requiring fresh orientation, with drift nobody can reason about. The tool for fixing this is the **Architecture Decision Record (ADR)**: a short, structured document recording *one* decision — its context, the decision, alternatives considered, consequences, and critically, **revisit triggers** (concrete, observable conditions that would warrant reopening it). ADRs are decision hygiene, not documentation: written *at* decision time while context is live, not as after-the-fact archaeology. "When the team grows" is a weak trigger; "when the API surface exceeds 20 endpoints" is a real one. An ADR without any revisit trigger is a decree, not a decision — it calcifies into tribal law nobody questions even after the context has changed.

Five axes recur from the earlier levels and become **team-level policy** at this tier, not per-engineer preference:

**API surface style** (Level 5): Controllers give conventional grouping, action filters, and a widely-known onboarding path; Minimal APIs give lower ceremony and less startup overhead. The real policy question is the escalation criterion — e.g. "Minimal APIs by default; move to controllers once the surface exceeds ~20 endpoints or needs polymorphic filter behavior."

**Data access strategy** (Levels 7–8): Not a binary EF-vs-Dapper choice but "where does the ORM stop earning its keep?" EF Core's change tracking and migrations earn their place on rich, mutation-heavy write models; Dapper earns its place on read models and reporting queries where you already know the exact SQL you want and don't want to fight translation. The escalation rule should be explicit and evidence-gated: e.g. "if an EF Core query generates SQL that can't be explained in code review, that's a bug, not a feature — move it to Dapper with a written justification," echoing Level 8's discipline.

**Configuration and secrets** (Level 6): Which options interface is the *default* (usually `IOptions<T>` for immutable-per-deploy services, `IOptionsMonitor<T>` only where hot-reload is a real requirement), how startup validation is enforced (`ValidateOnStart()` non-negotiable for anything security-critical), and where secrets live per environment (User Secrets locally, environment variables or a vault in production — never committed JSON).

**Auth model** (Level 6): Token format (JWT vs. opaque vs. cookie) and authorization model (policy-based, not scattered role strings) as an explicit, centralized decision — plus how service-to-service auth (e.g. mTLS) differs from end-user auth.

**Async and performance budget** (Levels 3 and 9): Async correctness is table stakes and should be *mechanically enforced* (Roslyn analyzers like AsyncFixer treating sync-over-async as a build error, not a review comment) rather than left to individual vigilance, because the failure mode — thread-pool starvation under load — is catastrophic and non-obvious in dev. Allocation optimization, by contrast, should require benchmark evidence before investment — premature Span/pooling optimization everywhere makes code harder to maintain for marginal gain; the policy is "optimize when measured, not when assumed," with the evidence bar being a specific BenchmarkDotNet result showing a real GC-pressure contribution, not a hunch.

Three **cross-cutting concerns** deserve their own explicit architectural position rather than being bolted on ad hoc: **resilience** (a standard Polly-based retry/circuit-breaker/timeout policy set applied uniformly to outbound calls, not improvised per call site — inconsistent per-call retry logic causes unpredictable behavior under partial failure, including retry amplification against a struggling dependency); **observability** (structured logging, distributed tracing, and metrics wired at the infrastructure level by default, with an explicit log-level policy per environment, so instrumentation isn't an afterthought bolted onto individual features); **validation** (request-shape validation at the API boundary is a different concern from domain-invariant enforcement inside the domain model itself — conflating them, e.g. putting business-rule enforcement only in a validator, means the domain object can be constructed in an invalid state anywhere the validator isn't called, such as a test, migration script, or background job).

**Testing strategy** is itself an architectural decision, not something that should calcify file-by-file: what counts as the unit of a unit test (a class? a use case? a vertical slice?); whether you test through the HTTP layer (`WebApplicationFactory` integration tests) or unit-test handlers in isolation; whether the test database is in-memory (fast, less representative) or a real container (slower, faithful); how external dependencies are handled (mocks, stubs, contract tests); and whether coverage is a hard gate or a guideline conversation.

The **ADR-writing process** itself matters: audit existing services before writing anything (undocumented de facto choices are the most dangerous kind — they feel stable but drift on every new service); write each decision with Context/Decision/Alternatives/Consequences/Revisit-triggers; circulate for *challenge*, not approval or consensus (an ADR requiring universal sign-off calcifies into the safest, least-opinionated — and often most expensive — option; record dissent as input, not veto); commit ADRs to the repo (`docs/adr/0001-...md`), not a wiki that can drift from the code; reference the ADR number from the actual seam in the code it governs; and set a review cadence against the revisit triggers.

**Prove it:** Author an Architecture Decision Record for a non-trivial service that takes a position on every major axis from the earlier levels — API style, data-access strategy, config/auth approach, async and performance budget — with explicit tradeoffs, named alternatives you rejected, and the concrete conditions under which you'd revisit each decision.

---

## Glossary

**Assembly** — Compiled `.dll`/`.exe` containing IL plus metadata; the .NET unit of deployment and versioning.

**Async state machine** — The compiler-generated class backing an `async` method; suspends at each `await`, resumes via continuation; local variables live as fields, not stack locals.

**AsNoTracking** — EF Core query option that skips change-tracker registration for returned entities; faster reads, cannot be saved without re-attaching.

**AsSplitQuery / AsSingleQuery** — EF Core directives to issue separate queries per collection navigation (avoiding cartesian explosion) vs. one combined query (consistency at the cost of row multiplication).

**Boxing** — Implicit heap-allocating conversion of a value type to `object`; invisible in source, costly in tight loops.

**Captive dependency** — A longer-lived DI service (singleton) holding a reference to a shorter-lived one (scoped), preventing correct disposal/refresh.

**Cartesian explosion** — Multiplying row counts from joining multiple one-to-many EF Core `Include` navigations in one query.

**Change tracker** — EF Core's subsystem snapshotting entity values at load time and diffing at `SaveChanges` to emit minimal SQL.

**ClaimsPrincipal / Claim** — The authenticated-identity object (`HttpContext.User`) and the name/value facts (department, sub, role) it carries.

**ConfigureAwait(false)** — Tells an awaiter not to marshal back to the captured synchronization context; standard in library code.

**DbContext** — EF Core's session + unit-of-work class; scoped per request; owns the change tracker and `DbSet<T>` query roots.

**Deferred execution** — LINQ queries build a description of work that runs only when enumerated, not when defined.

**Entity state** — `Detached`/`Unchanged`/`Added`/`Modified`/`Deleted` — EF Core's lifecycle label per tracked entity.

**Expression tree** — Code represented as inspectable data (not compiled delegates); how `IQueryable<T>` lets providers translate LINQ to SQL.

**Generational GC** — Gen 0 (frequent, cheap) → Gen 1 → Gen 2/LOH (rare, expensive full GC); optimized around "most objects die young."

**IEnumerable\<T\> vs IQueryable\<T\>** — Compiled delegate + in-memory iteration vs. expression tree + provider translation (e.g. to SQL).

**IL (Intermediate Language)** — Platform-neutral bytecode Roslyn compiles C# into; JIT-compiled to native code at runtime.

**init accessor** — Property accessor settable only during construction/object-initializer syntax; enables immutability with initializer ergonomics.

**IOptions\<T\> / IOptionsSnapshot\<T\> / IOptionsMonitor\<T\>** — Singleton-cached / per-scope-refreshed / live-reloading options-pattern interfaces, chosen by consumer lifetime.

**Lazy loading** — Navigation properties auto-fetch on first access; convenient, but the primary cause of N+1 query bugs.

**Middleware / Pipeline / Short-circuiting** — The ordered chain of request-processing delegates; a component that doesn't call `next` stops the chain.

**Migration** — A generated `Up()`/`Down()` pair describing one incremental, reversible EF Core schema change.

**N+1 problem** — One query for N parents plus N additional queries for each parent's related data.

**Nullable reference types (NRT)** — Compiler static-analysis overlay (`<Nullable>enable</Nullable>`) tracking and warning on potential null dereferences; not a runtime guard.

**Pattern matching / switch expression** — Compiler-checked, exhaustive matching on type/shape/position, replacing `if`/`as` chains; returns a value.

**Projection** — `.Select()` into a DTO shape; in EF Core, lets navigation accesses translate into JOINs instead of triggering separate round-trips.

**Record** — A type (`record class`/`record struct`) with compiler-generated value equality, `ToString`, `Deconstruct`, and `with`-expression support.

**Scoped / Singleton / Transient** — DI service lifetimes: per-request, per-app-lifetime, and per-resolution respectively.

**Span\<T\> / Memory\<T\>** — Stack-only zero-copy memory view (cannot cross `await`) vs. its heap-safe, async-crossable counterpart.

**Sync-over-async / deadlock** — Blocking a thread on `.Result`/`.Wait()`; deadlocks when the blocked thread is also needed to run the pending continuation.

**Task** — A promise of eventual completion, not a thread; async I/O releases the calling thread back to the pool while awaiting.

**ADR (Architecture Decision Record)** — A structured document capturing one architectural decision's context, alternatives, consequences, and revisit triggers.

---

*This lesson consolidates the full csharp-dotnet ladder (concepts, rubric, dictionary, and all ten lesson bodies). Version-specific details — exact TFMs, default thresholds, package names — should be verified against current Microsoft documentation before production use.*
