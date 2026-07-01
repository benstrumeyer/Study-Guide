# C# / .NET — ASP.NET Core, EF Core, LINQ: Dictionary

Exhaustive alphabetical glossary of terms of art. Entries are kept brief (1–3 sentences) with an inline example where it clarifies meaning. Version-specific limits and pricing are described qualitatively; verify current figures in the official Microsoft docs.

---

## A

**Abstract class** — A class marked `abstract` that cannot be instantiated directly; it may contain abstract members (no body) that derived classes must implement and concrete members that they may inherit. Unlike an interface, an abstract class can hold state and constructor logic. Use when a base implementation makes sense for some methods but others must be customized per subtype.

**Action\<T\>** — A built-in generic delegate that represents a void-returning method accepting one or more typed parameters (e.g., `Action<string>` matches `void Foo(string s)`). Pairs with `Func<T, TResult>` for non-void returns.

**Action filter** — An ASP.NET Core filter that runs code before or after a controller action executes; implement `IActionFilter` or `IAsyncActionFilter`. Common uses: logging, input validation short-circuits, response shaping.

**Allocation pressure** — The rate at which managed objects are created and promoted through GC generations; high pressure triggers more frequent collections, degrading throughput. Reduce it by reusing buffers, using `Span<T>`, or leveraging object pooling.

**AOT (Ahead-of-Time) compilation** — Compiling IL to native machine code before runtime rather than via JIT; .NET supports PublishAot for console apps and some ASP.NET scenarios. AOT reduces startup time and memory at the cost of longer publish time and restricted dynamic features (e.g., unbounded reflection).

**Architecture Decision Record (ADR)** — A short document (typically a Markdown file in the repo) that records a significant architectural choice, the context that drove it, alternatives considered, and the consequences. ADRs create an auditable trail so future maintainers understand *why* a decision was made, not just *what* was decided.

**Area** — An ASP.NET Core MVC organizational construct that groups related controllers, views, and models into a sub-namespace folder hierarchy (e.g., `Areas/Admin/Controllers/`). Allows large apps to partition features without a monolithic controller directory.

**Assembly** — The compiled output of a .NET project, either a `.dll` (library) or `.exe` (executable); the fundamental unit of deployment, versioning, and security in the CLR. An assembly contains IL code, metadata, and an optional manifest listing its dependencies.

**AsNoTracking** — An EF Core query option (`dbContext.Set<T>().AsNoTracking()`) that tells the change tracker not to snapshot returned entities. Improves read-only query performance because EF skips identity resolution and state management overhead; entities cannot be updated via `SaveChanges` without re-attaching.

**Async state machine** — The compiler-generated struct or class that backs an `async` method; it stores local variables, the current await position, and the continuation delegate so execution can be suspended and resumed without blocking a thread. Each `await` becomes a state transition. Understanding it helps explain why `async void` error handling and `ConfigureAwait` matter.

**Attribute** — A declarative annotation applied to types, members, or assemblies using square-bracket syntax (`[Authorize]`, `[Required]`); the CLR stores attributes as metadata that frameworks and tools read via reflection. Custom attributes are classes deriving from `System.Attribute`.

**Authentication middleware** — The ASP.NET Core middleware (`UseAuthentication()`) that reads credentials from the request (cookie, JWT, API key, etc.) and populates `HttpContext.User` with a `ClaimsPrincipal`. Must be placed before `UseAuthorization()` in the pipeline.

**Authentication scheme** — A named configuration pairing an authentication handler with its options (e.g., `"Bearer"` → `JwtBearerHandler`). Multiple schemes can be registered; a policy or `[Authorize(AuthenticationSchemes = "...")]` attribute selects which one challenges or authenticates a given request.

**Authorization middleware** — ASP.NET Core middleware (`UseAuthorization()`) that enforces access rules after authentication; checks policies, roles, and claim requirements against `HttpContext.User` before the endpoint handler runs.

---

## B

**Benchmarking** — Measuring the performance of code under controlled, repeatable conditions. In .NET, BenchmarkDotNet is the standard library: it handles warmup, multiple iterations, statistical analysis, and reports mean/median/allocations. Never rely on `Stopwatch` in a tight loop for micro-benchmarks without understanding JIT warmup and GC interference.

**Boxing** — The implicit conversion of a value type (struct, enum, primitive) to `object`, which allocates a heap wrapper around the value. Boxing is expensive because it causes a heap allocation and a copy; unboxing (casting back) involves a type check and another copy. Common sources: passing `int` to an `object` parameter, storing structs in non-generic collections.

**Builder pattern** — A fluent construction idiom used throughout ASP.NET Core (`WebApplicationBuilder`, `IHostBuilder`, `DbContextOptionsBuilder`) where options are accumulated before the object is finalized. Separates configuration from construction and enables extension-method–based extensibility.

---

## C

**CancellationToken** — A struct passed through async call chains to signal that an operation should be abandoned cooperatively. The caller creates a `CancellationTokenSource`, calls `.Cancel()` when needed, and passes `.Token` into methods that call `token.ThrowIfCancellationRequested()` or pass it to awaitable I/O. Always accept and forward `CancellationToken` in library methods.

**Captive dependency** — A bug where a longer-lived service holds a reference to a shorter-lived one, causing the shorter-lived service to outlive its intended scope. Classic example: a singleton service injected with a scoped `DbContext`; the `DbContext` is never disposed and accumulates stale state. ASP.NET Core's default DI container throws `InvalidOperationException` at construction time when it detects this in `ValidateOnBuild` mode.

**Cartesian explosion** — A query performance problem in EF Core that occurs when multiple collection navigations are loaded via `Include` in a single SQL query using JOINs, producing a result set whose row count is the product of the collection sizes. For example, an order with 10 lines and 10 tags produces 100 rows per order. Mitigated by using split queries.

**Change tracker** — EF Core's internal bookkeeper that snapshots entity property values at query time and compares them against current values during `SaveChanges` to generate INSERT/UPDATE/DELETE SQL. Every `DbContext` instance owns one; it is why `DbContext` should be short-lived (scoped per request).

**CLR (Common Language Runtime)** — The virtual machine that executes .NET IL code; it provides JIT compilation, garbage collection, type safety, exception handling, and threading services. All managed .NET code (C#, F#, VB.NET) runs on the CLR.

**Client evaluation** — In older EF Core versions, translating part of a LINQ query in-memory after fetching data from the database because EF couldn't produce SQL for a given expression. This silently fetched entire tables and filtered client-side. Modern EF Core (v3+) throws an exception for untranslatable top-level predicates, forcing explicit `AsEnumerable()` or rewriting.

**Covariance / contravariance** — Type-parameter variance annotations (`out T` for covariance, `in T` for contravariance) on generic interfaces and delegates that allow assignment compatibility along the inheritance chain. `IEnumerable<Derived>` is assignable to `IEnumerable<Base>` because `IEnumerable<out T>` is covariant.

**ConfigureAwait(false)** — Called on a `Task` or `ValueTask` to tell the awaiter not to capture and resume on the original `SynchronizationContext` (e.g., the UI thread or ASP.NET Classic request context). In library code that doesn't need the original context, using `ConfigureAwait(false)` avoids deadlocks and reduces context-switching overhead. In ASP.NET Core there is no `SynchronizationContext`, so the deadlock risk is lower, but it remains a good library habit.

**Configuration provider** — A pluggable source in the ASP.NET Core `IConfiguration` system that supplies key-value pairs; built-in providers include JSON files, environment variables, command-line args, Azure Key Vault, and user secrets. Providers are layered, with later registrations overriding earlier ones for the same key.

**Controller** — In ASP.NET Core MVC, a class (conventionally suffixed `Controller`) that groups action methods handling related HTTP requests. It inherits from `ControllerBase` (API) or `Controller` (MVC + view support) and receives dependencies via constructor injection.

**Claim** — A name-value pair inside a `ClaimsPrincipal` representing a fact about the authenticated user (e.g., `email`, `role`, `sub`). Claims are set during authentication and read during authorization; they decouple identity data from the request pipeline.

**ClaimsPrincipal** — The security identity object stored on `HttpContext.User`; it holds one or more `ClaimsIdentity` objects (one per authentication scheme) each containing a collection of `Claim` instances.

---

## D

**Dapper** — A lightweight micro-ORM (open source, maintained by the Stack Overflow team) that extends `IDbConnection` with methods like `QueryAsync<T>` and `ExecuteAsync`. It maps SQL result sets to POCOs but does not generate SQL, track changes, or manage migrations — you write raw SQL and Dapper handles the tedious mapping.

**DbContext** — The primary EF Core class that represents a session with the database; it exposes `DbSet<T>` properties for each entity and coordinates the change tracker, query execution, and `SaveChanges`. Should be registered as a scoped service (one per HTTP request) and never stored in a singleton.

**DbSet\<T\>** — A property on a `DbContext` representing the collection of all entities of type `T` in the database; it implements `IQueryable<T>` so LINQ queries against it are translated to SQL.

**Deadlock** — A situation where two or more threads block on each other indefinitely. The common .NET flavor is *sync-over-async deadlock* (see that entry), but traditional lock-ordering deadlocks also occur when multiple threads acquire locks in different orders.

**Deferred execution** — The behavior of LINQ sequences (both `IEnumerable<T>` and `IQueryable<T>`) where the query pipeline is built lazily and only evaluated when the sequence is actually iterated (via `foreach`, `.ToList()`, etc.). This means query operators like `Where` and `Select` do not execute immediately; they compose a description of work.

**Delegate** — A type-safe function pointer in C#; an object that holds a reference to a method (or multiple methods via multicasting). `Action`, `Func`, and `Predicate` are built-in generic delegate types. Lambdas are syntactic sugar that the compiler converts into delegate instances or expression trees.

**Dependency injection (DI)** — A design pattern where an object's dependencies are supplied from outside rather than created internally; ASP.NET Core has a built-in IoC container accessed via `IServiceCollection`. DI improves testability (swap real services for fakes) and decouples construction from usage.

**Discriminated union** — A type that can hold exactly one of several named variants; C# approximates this with abstract record hierarchies and exhaustive `switch` expressions, though a first-class `union` keyword is under ongoing language design discussion.

---

## E

**Eager loading** — Loading related entities in the same database round-trip as the parent by using EF Core's `.Include(...)` / `.ThenInclude(...)` methods, which generate a SQL JOIN. Contrast with lazy loading (separate query on navigation access) and explicit loading (manual second query).

**EF Core migration** — A C#-generated file pair (snapshot + migration class) produced by `dotnet ef migrations add` that describes a schema change (table creation, column addition, index) as `Up()` and `Down()` methods. Applied to the database with `dotnet ef database update` or at runtime via `MigrateAsync()`.

**Endpoint** — In ASP.NET Core, a route-matched unit of work that handles an HTTP request; endpoints are registered in `UseEndpoints` (or implicitly via `MapControllers`, `MapGet`, etc.) and carry metadata such as authorization policies and response types.

**Entity state** — EF Core's classification of a tracked entity: `Added`, `Modified`, `Deleted`, `Unchanged`, or `Detached`. The change tracker assigns state automatically (Unchanged after query, Added after `Add()`, etc.) and `SaveChanges` uses state to decide which SQL statements to emit.

**Expression tree** — An in-memory data structure (`Expression<Func<T, bool>>`) that represents code as inspectable data rather than executable bytecode. EF Core translates expression trees to SQL; this is why `IQueryable<T>` can generate database queries while `IEnumerable<T>` cannot — the latter receives a compiled delegate, not an inspectable tree.

---

## F

**Filter pipeline** — The layered request-processing chain in ASP.NET Core MVC/Razor Pages consisting of authorization filters, resource filters, action filters, exception filters, and result filters. Each layer can short-circuit the pipeline by writing a result without calling the next filter.

**Fluent API** — EF Core's code-based model configuration written in `OnModelCreating` using chainable method calls (e.g., `modelBuilder.Entity<Order>().HasKey(o => o.Id).Property(o => o.Total).HasPrecision(18, 2)`). Preferred over data annotations for complex mappings because it doesn't pollute the domain model.

**Func\<T, TResult\>** — A built-in generic delegate representing a method that takes one or more typed parameters and returns `TResult`. Commonly used in LINQ operators (`Where(Func<T, bool> predicate)`), factory methods, and callbacks.

---

## G

**Garbage collection (GC)** — The CLR's automatic memory manager that reclaims objects no longer reachable from application roots. The .NET GC is generational (see generational GC) and concurrent; it runs on background threads to minimize stop-the-world pauses.

**Generational garbage collection** — An optimization based on the observation that most objects die young; the heap is split into Generation 0 (short-lived), Generation 1 (medium), and Generation 2 (long-lived, including the Large Object Heap). Gen 0 is collected frequently and cheaply; Gen 2 collections are rare but expensive. Minimizing Gen 2 promotions is a key performance goal.

**Generic type constraint** — A restriction on a type parameter using the `where` clause (e.g., `where T : class, IDisposable, new()`). Constraints allow the compiler to know which members are available on `T` and help avoid unsafe casts.

**Global using** — A C# feature (introduced in C# 10) where `global using Foo;` in any file makes the namespace available project-wide without repeating the `using` directive in every file. Reduces boilerplate; defined in a centralized `GlobalUsings.cs` by convention.

---

## H

**Health check** — An ASP.NET Core endpoint (`/healthz`, `/ready`) that reports whether the application and its dependencies (DB, cache, downstream services) are operational. Registered via `AddHealthChecks()` and `MapHealthChecks()`; used by orchestrators (Kubernetes liveness/readiness probes) to route traffic.

**Host** — The .NET Generic Host (`IHost`) that owns the application's lifetime, configuration, logging, and DI container. `WebApplication` in ASP.NET Core is a thin wrapper around the Generic Host that adds HTTP request handling. The host starts background `IHostedService` implementations and handles graceful shutdown.

**HttpContext** — The per-request object in ASP.NET Core that provides access to `Request`, `Response`, `User`, `Items`, connection info, and the service scope for that request. It must not be stored across requests or accessed from background threads without using `IHttpContextAccessor`.

---

## I

**IActionResult** — The return type interface for ASP.NET Core action methods; implementations include `OkObjectResult`, `NotFoundResult`, `RedirectResult`, etc. Returning an `IActionResult` lets the action choose status code and body at runtime; `ActionResult<T>` is the generic form that also enables OpenAPI type inference.

**IDisposable / IAsyncDisposable** — Interfaces signaling that a type holds unmanaged resources (file handles, DB connections, sockets) that should be released deterministically via `Dispose()` or `DisposeAsync()`. Use a `using` statement or declaration to guarantee disposal even on exceptions.

**IEnumerable\<T\>** — The core pull-iteration abstraction in .NET; exposes `GetEnumerator()` so callers can iterate a sequence with `foreach`. It represents an in-memory (or streamable) sequence evaluated lazily; LINQ operators on `IEnumerable<T>` use compiled delegates and run in the process.

**IHostedService** — An interface with `StartAsync` and `StopAsync` methods that the Generic Host manages; implementing it lets you run background work (polling, message consumption, scheduled tasks) tied to the application lifetime. `BackgroundService` is an abstract base class that simplifies the pattern.

**IL (Intermediate Language)** — The CPU-agnostic bytecode emitted by the C# compiler (and other .NET languages); the CLR's JIT compiler translates IL to native machine code at runtime (or AOT at publish time). Inspecting IL (via ildasm or ILSpy) can reveal boxing, hidden allocations, and compiler transforms.

**Immutability** — A design property where an object's state cannot change after construction. In C#, `record` types with `init`-only properties and `readonly` fields support immutability. Immutable objects are inherently thread-safe and easier to reason about; they incur allocation cost when "updates" require new instances.

**Init-only property** — A property declared with the `init` accessor (introduced C# 9) that can be set only during object initialization syntax (`new Foo { Name = "x" }`) or a constructor, not afterward. Enables immutable data objects while still supporting object initializer syntax.

**IOptions\<T\>** — The simplest options-pattern interface; resolves the configuration section once at startup and exposes it as a singleton-scoped value via `.Value`. Does not pick up configuration changes at runtime; use `IOptionsSnapshot<T>` or `IOptionsMonitor<T>` for that.

**IOptionsMonitor\<T\>** — An options-pattern interface that resolves the current value of a configuration section on every call to `.CurrentValue` and notifies subscribers of changes via `.OnChange(...)`. Suitable for singleton services that need live configuration updates (e.g., feature flags, rate-limit thresholds).

**IQueryable\<T\>** — An `IEnumerable<T>` extension that carries an `Expression` and an `IQueryProvider`; LINQ operators called on it build an expression tree rather than executing immediately, allowing the provider (EF Core, for example) to translate the whole query to SQL. Materializing (`.ToList()`, `.FirstOrDefault()`) sends the SQL and returns objects.

**IServiceCollection** — The DI registration container in ASP.NET Core; you call `.AddSingleton<T>()`, `.AddScoped<T>()`, `.AddTransient<T>()` etc. during startup to declare what the container can create and inject. After `Build()` is called, the collection is frozen into an `IServiceProvider`.

**IServiceProvider** — The runtime DI container from which services are resolved; accessible via `HttpContext.RequestServices` (scoped per request) or `app.Services` (root provider). Direct use of `IServiceProvider.GetService<T>()` (service locator) should be avoided in application code; prefer constructor injection.

---

## J

**JIT (Just-in-Time) compilation** — The CLR process of compiling IL to native code the first time a method is called. Subsequent calls use the native code directly. Tiered compilation means methods start with quick unoptimized code and are recompiled with full optimizations if called frequently.

---

## K

**Kestrel** — The cross-platform, high-performance web server built into ASP.NET Core; it handles HTTP/1.1, HTTP/2, and HTTP/3 directly. In production it often sits behind a reverse proxy (nginx, IIS, Azure Front Door) for TLS termination and edge features, but can serve traffic directly.

---

## L

**Lazy loading** — EF Core feature where navigation properties are loaded from the database automatically the first time they are accessed on a tracked entity, issuing a new SQL query per access. Requires either proxies (`UseLazyLoadingProxies()`) or injected `ILazyLoader`. Convenient but prone to N+1 queries; prefer eager loading in read-heavy scenarios.

**LINQ (Language Integrated Query)** — A set of C# language features and extension methods on `IEnumerable<T>` / `IQueryable<T>` that allow declarative, composable data queries using familiar method-chain or query-comprehension syntax (`from x in source where x.Age > 18 select x`). Works over in-memory collections, databases (EF Core), XML, and custom providers.

**Lock** — A synchronization primitive (C# `lock` statement, which wraps `Monitor.Enter`/`Monitor.Exit`) that ensures only one thread executes a block of code at a time. Overuse causes contention; avoid holding locks during I/O or awaits.

---

## M

**Managed heap** — The region of memory managed by the GC where reference-type objects are allocated. The heap is partitioned into small-object heap (generations 0, 1, 2) and large-object heap (LOH, for objects above a threshold). Objects on the managed heap are automatically collected when unreachable.

**Middleware pipeline** — The chain of delegates in ASP.NET Core that processes an HTTP request and builds a response; each middleware can inspect/modify the request, call the next middleware, and inspect/modify the response. Registered in order via `app.Use...()` calls; short-circuiting (not calling `next`) stops further processing.

**Minimal API** — An ASP.NET Core programming model (introduced in .NET 6) that defines HTTP endpoints directly on `WebApplication` using `app.MapGet(...)`, `app.MapPost(...)`, etc. without controllers or MVC. Ideal for microservices and APIs that don't need the full MVC feature set.

**Model binding** — The ASP.NET Core process of reading data from an HTTP request (route values, query string, form body, JSON body, headers) and mapping it to action method parameters or page model properties. Driven by `[FromRoute]`, `[FromQuery]`, `[FromBody]`, etc. attributes; a custom `IModelBinder` handles non-standard sources.

**Model validation** — The automatic checking of bound model objects against data annotations (`[Required]`, `[Range]`, `[MaxLength]`) or `IValidatableObject` implementations; in MVC/API controllers, `ModelState.IsValid` reflects results. Minimal APIs require explicit validation or a validation middleware/filter.

---

## N

**N+1 query** — A database access anti-pattern where one query loads N parent entities and then N additional queries load each entity's related data, typically triggered by lazy loading inside a loop. Fix with eager loading (`.Include()`), a join projection, or a second bulk query with `.Contains()`.

**Nullable reference types (NRT)** — A C# 8+ feature (enabled project-wide via `<Nullable>enable</Nullable>`) that treats reference types as non-nullable by default; `string?` explicitly allows null. The compiler performs null-state analysis and emits warnings for potential null dereferences, catching bugs at compile time.

**Null-conditional operator (`?.`)** — Shorthand for a null check before member access: `foo?.Bar?.Baz` returns `null` if any step is null instead of throwing `NullReferenceException`. Pairs with the null-coalescing operator `??` for defaults: `foo?.Name ?? "unknown"`.

**Null-coalescing operator (`??`)** — Returns the left operand if it is non-null, otherwise the right: `string name = input ?? "default"`. The assignment variant `??=` assigns only when the left side is null.

**Null-state analysis** — The compiler's flow-sensitive tracking of whether a nullable-reference-type variable is in a "not null", "maybe null", or "null" state at each point in the code. Used to emit warnings for `CS8600`–`CS8629` family; suppressible with the `!` (null-forgiving) operator when you know better than the compiler.

---

## O

**Object pooling** — Reusing a fixed set of expensive-to-create objects (e.g., `StringBuilder`, byte arrays, DB connections) from a pool rather than allocating and GC-ing them on each use. .NET provides `ObjectPool<T>` (`Microsoft.Extensions.ObjectPool`) and `ArrayPool<T>` (`System.Buffers`) for this purpose. Reduces allocation pressure and GC pauses.

**Options pattern** — The ASP.NET Core convention of binding a configuration section to a strongly typed POCO class and injecting it via `IOptions<T>`, `IOptionsSnapshot<T>`, or `IOptionsMonitor<T>`. Registered with `services.Configure<MyOptions>(configuration.GetSection("MySection"))`.

**Owned entity** — An EF Core concept where one entity type is owned exclusively by another and has no independent identity (no separate table by default, no `DbSet`). Configured with `.OwnsOne()` or `.OwnsMany()`; often used to model value objects in DDD.

---

## P

**Pattern matching** — A C# language feature that tests a value against a shape and extracts data in one expression. Includes type patterns (`obj is string s`), property patterns (`obj is { Name: "x" }`), positional patterns (with deconstruct), list patterns (`[first, .., last]`), and guards (`when`). Foundational to expressive `switch` expressions.

**Policy-based authorization** — An ASP.NET Core authorization model where named policies (`services.AddAuthorization(o => o.AddPolicy("AdminOnly", p => p.RequireRole("Admin")))`) encapsulate one or more requirements checked by `IAuthorizationHandler` implementations. More flexible than simple role checks; supports resource-based and custom claim logic.

**Primary constructor** — A C# 12 feature allowing constructor parameters to be declared directly on the class or struct declaration (`class Service(ILogger logger)`); the parameters are in scope throughout the type body. Reduces boilerplate for DI-heavy classes; the parameters are *not* automatically stored as fields unless you assign them.

**Projection** — A LINQ operation (`.Select(...)`) that transforms each element of a sequence into a new shape, often a DTO or anonymous type. In EF Core, projections that avoid loading full entity graphs (e.g., `select new { o.Id, o.Total }`) produce leaner SQL and bypass the change tracker.

**Protocol buffers (Protobuf)** — A binary serialization format used by gRPC; schemas are defined in `.proto` files and compiled to C# classes. More efficient than JSON but requires schema sharing between client and server.

---

## R

**Raw SQL** — Executing hand-written SQL through EF Core (`FromSqlRaw`, `ExecuteSqlRaw`) or Dapper when LINQ translation is insufficient or a stored procedure is required. Always use parameterized queries (`FromSqlInterpolated` or Dapper's parameter object) to prevent SQL injection.

**Record type** — A C# 9+ reference type (or `record struct` in C# 10) whose primary purpose is holding data; the compiler generates `Equals`, `GetHashCode`, `ToString`, and a `Deconstruct` method based on declared positional or nominal properties. Records are immutable by default when declared with positional parameters and support non-destructive mutation via `with` expressions.

**Reflection** — The ability to inspect and invoke types, members, and attributes at runtime via `System.Reflection`. Powerful but slow; modern .NET provides source generators and `System.Reflection.Emit` alternatives for hot paths.

**Repository pattern** — An abstraction layer over data access that exposes domain-oriented methods (`GetOrderByIdAsync`, `SaveAsync`) and hides the underlying store. Common in DDD; with EF Core it is sometimes considered redundant since `DbSet` already acts as a collection abstraction, but it aids testability with in-memory fakes.

**Resilience** — The ability of an application to handle transient failures (timeouts, throttling, partial outages) gracefully. In .NET, `Microsoft.Extensions.Resilience` (built on Polly v8) provides retry, circuit breaker, timeout, and bulkhead pipeline primitives. Resilience policies are composed and registered on `HttpClient` via `AddResilienceHandler`.

**Result filter** — An ASP.NET Core MVC filter that runs before and after the action result is executed (before and after the response is written). Useful for adding response headers, modifying the result, or caching output.

---

## S

**Scoped service** — A DI service lifetime where one instance is created per request (or per explicit scope). In ASP.NET Core, each HTTP request creates a scope; `DbContext` is the canonical scoped service. Scoped services must not be captured by singletons (captive dependency).

**Service lifetime** — The policy controlling when a DI-registered service instance is created and disposed: `Singleton` (one instance for the application's lifetime), `Scoped` (one per request/scope), or `Transient` (new instance every time it is resolved). Choosing the wrong lifetime causes bugs ranging from stale data to thread-safety issues.

**Shadow property** — An EF Core entity property that exists in the database schema and EF model but is not defined on the C# class. Accessed via `entry.Property("CreatedAt").CurrentValue`. Useful for audit columns that domain objects should not expose.

**Singleton service** — A DI service lifetime where one instance is created the first time it is requested and reused for every subsequent resolution for the lifetime of the application. Must be thread-safe; must not depend on scoped or transient services.

**Source generator** — A Roslyn compiler extension that runs during compilation and emits additional C# source files based on the existing source and attributes. Used by ASP.NET Core (for minimal API route handler generation), EF Core (compiled models), System.Text.Json (serializer context), and many libraries to eliminate runtime reflection overhead.

**Span\<T\>** — A stack-allocated, ref struct slice over contiguous memory (array segment, stack memory, or unmanaged memory) that allows efficient, allocation-free processing of data. `ReadOnlySpan<T>` is the immutable variant. Span cannot be stored on the heap or used in async methods; use `Memory<T>` for those cases.

**Split query** — An EF Core strategy (`.AsSplitQuery()`) that issues one SQL query per collection navigation instead of a single JOIN-heavy query, avoiding cartesian explosion. Trades more round-trips for smaller, predictable result sets; consider when the combined row count of a JOIN would be very large.

**Switch expression** — A C# 8+ expression form of `switch` that returns a value: `result = value switch { 1 => "one", 2 => "two", _ => "other" }`. Combined with pattern matching it enables concise, exhaustive branching that the compiler checks for completeness.

**Sync-over-async deadlock** — A classic ASP.NET (Classic) bug where calling `.Result` or `.Wait()` on a `Task` blocks the calling thread while the continuation needs that same thread to resume, creating a deadlock. In ASP.NET Core there is no single-threaded `SynchronizationContext`, so the risk is reduced, but blocking the thread pool with `.Result` in high-throughput code can still cause thread-pool starvation.

---

## T

**Target framework** — A moniker (TFM) in a `.csproj` file (e.g., `net8.0`, `net9.0`, `netstandard2.1`) that specifies the .NET API surface and runtime the project compiles against. Multi-targeting (`<TargetFrameworks>`) lets a library ship one NuGet package that works on multiple runtimes.

**Task** — `System.Threading.Tasks.Task` (non-generic, for void-returning async operations) and `Task<T>` (for value-returning ones) are the primary promise types in .NET async programming. `await` on a Task suspends the method and schedules continuation when the Task completes. Do not block on Tasks with `.Result` or `.Wait()` in async contexts.

**Thread pool** — The CLR's managed pool of reusable threads; the default executor for `Task.Run`, async continuations, and thread-pool work items. The thread pool dynamically adjusts its size; starving it (blocking threads with synchronous waits) causes queue build-up and latency spikes. `async`/`await` avoids holding thread-pool threads during I/O.

**Transient service** — A DI service lifetime where a new instance is created every time the service is resolved from the container. Suitable for lightweight, stateless services. Beware of transient `IDisposable` services; the root container may not dispose them unless they are resolved inside a scope.

---

## U

**Unit of work** — A pattern that groups a set of related database operations into a single transaction that either all commit or all roll back. EF Core's `DbContext` implements the unit-of-work pattern: changes are accumulated in the change tracker and committed atomically with `SaveChanges` / `SaveChangesAsync`.

**Unmanaged resource** — A resource outside the CLR's management (file handles, sockets, native memory, COM objects); must be freed explicitly via `Dispose()` or finalizers because the GC only manages the managed heap. Always wrap in `using` statements or `IDisposable` wrappers.

---

## V

**Value equality** — Equality based on the contents of an object rather than its reference identity. C# `record` types implement value equality automatically: two records of the same type with identical property values are `==` and `Equals()` returns `true`. Contrast with reference equality, where two different object instances are never equal regardless of content.

**Value type** — A type that stores data inline (on the stack or embedded in containing objects) rather than via a heap reference; includes `struct`, `enum`, and primitives. Value types are copied on assignment; they cannot be `null` unless wrapped in `Nullable<T>` (the `?` suffix).

**ValueTask** — A struct-based alternative to `Task<T>` optimized for operations that frequently complete synchronously, avoiding a heap allocation when no actual asynchronous work occurs. Used heavily in hot I/O paths (`IValueTaskSource`). Do not `await` the same `ValueTask` more than once; convert to `Task` if you need that.

---

## W

**WebApplication** — The top-level object in the ASP.NET Core minimal hosting model (`var app = builder.Build()`) that provides both the `IApplicationBuilder` (middleware registration) and `IEndpointRouteBuilder` (route registration) interfaces. Replaced the older `Startup.cs` pattern in .NET 6+.

**WebApplicationBuilder** — The pre-build configuration object (`var builder = WebApplication.CreateBuilder(args)`) where services, configuration, and logging are set up before the application is built. Accessing `builder.Services`, `builder.Configuration`, and `builder.Logging` is the standard startup pattern.

**with expression** — A C# 9+ syntax for non-destructive mutation of `record` types: `var updated = original with { Name = "New" }` creates a copy of `original` with only the specified property changed. All other properties are copied from the original. Also works with `struct` records and anonymous types (C# 10+).

---

## X

**xUnit / NUnit / MSTest** — The three mainstream .NET test frameworks. xUnit is the most common in modern .NET projects (used by the ASP.NET Core team internally); it uses `[Fact]` for single-case tests and `[Theory]` with `[InlineData]` for parameterized tests. All three integrate with `dotnet test` and the Visual Studio/VS Code test runners.

---

## Z

**Zero-allocation pattern** — A design approach for high-throughput paths that eliminates or minimizes heap allocations per operation by using `Span<T>`, `ArrayPool<T>`, `stackalloc`, `struct` types, and source-generated serializers. Measured with BenchmarkDotNet's `MemoryDiagnoser` attribute to confirm allocations drop to zero bytes.

---

*Last updated: 2026-06-13. Verify version-specific behavior against the current Microsoft documentation.*
