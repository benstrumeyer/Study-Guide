# ASP.NET Core: Pipeline and Dependency Injection
> **Requests flow through a stack of middleware; dependencies get wired by the container**: understand both and you own the whole request lifecycle.

**Tier:** Intermediate  ·  **Lesson handle:** Stand up an API exposing the same endpoint as both a controller and a minimal API, register services across all three lifetimes, and write custom middleware that runs in a deliberately chosen position in the pipeline.

---

## Intuition

Imagine a restaurant kitchen. Every order that comes in passes through a fixed sequence of stations — the host checks the reservation, the runner checks the ticket, the expediter plates it, and so on — before food reaches the table. Any station can stop the order dead (the reservation is invalid, the dish is 86'd) or let it continue. On the way back, the same stations run in reverse, adding garnishes, checking the temperature.

That is ASP.NET Core's middleware pipeline. Your HTTP request enters one end, travels through a chain of components, reaches the final handler (a controller action or a minimal API delegate), and the response travels back through the same chain in reverse. Each component in the chain decides: handle it and stop, or call `next` and let it keep going.

Now extend the analogy. Every station has supplies — oil, salt, specific knives. The kitchen manager decided on day one where those supplies come from, how long they last, and who shares them. A head of salt lasts for the whole service (singleton). A ramekin of clarified butter gets made fresh for each table (scoped to a request). A single paper towel gets used once and discarded (transient). That is the dependency injection container's job: track who needs what, manufacture it at the right time, and dispose of it at the right time.

When you understand the pipeline and the container together, ASP.NET Core stops being a framework you configure by copying examples and becomes a system you can reason about from first principles.

---

## What's Actually Happening

### The Host and the WebApplication

When you call `WebApplication.CreateBuilder(args)`, you are building a *generic host* — a runtime container that manages the application's lifetime, configuration, logging, and the DI container. The `WebApplication` returned by `builder.Build()` is both an `IHost` and a request pipeline builder.

Two distinct phases happen in sequence:

1. **Service registration** — everything added to `builder.Services` before `Build()` is called. This is the *composition root*: the one place where the entire object graph is declared. After `Build()`, the container is sealed and no new registrations are accepted.
2. **Pipeline construction** — everything added via `app.Use*()` and `app.Map*()` after `Build()`. This declares the ordered chain of middleware delegates.

The host starts the Kestrel HTTP server, and from that point forward every incoming HTTP connection is handed to the pipeline as an `HttpContext`.

### The Middleware Pipeline in Detail

Middleware is just a function with this shape:

```csharp
async Task MiddlewareDelegate(HttpContext context, RequestDelegate next)
{
    // before: runs on the way IN
    await next(context);   // call the rest of the chain
    // after: runs on the way OUT (response phase)
}
```

The framework stitches these together at startup by composing them into a single `RequestDelegate` — a chain of closures where each one captures the next. The final link in the chain is the endpoint handler (or a 404 response if nothing matched).

**Short-circuiting** happens when middleware does *not* call `next`. Authentication middleware that finds an invalid token writes a 401 and returns without calling `next`. The response travels back through all the already-executed middleware before-blocks in reverse, but none of the not-yet-executed middleware ever runs.

**Ordering is not optional.** The classic ordering that almost every production app uses:

```
ExceptionHandler
HSTS / HTTPS Redirection
Static Files
Routing
Authentication
Authorization
[your custom middleware here]
Endpoints (controllers / minimal APIs)
```

Each position has a reason. `ExceptionHandler` must be first so it can catch exceptions thrown anywhere downstream. `Routing` must come before `Authorization` because authorization checks depend on knowing which endpoint was matched. `Authentication` must come before `Authorization` because authorization needs to know who the caller is. Getting any of these wrong produces bugs that are hard to reproduce and easy to miss in testing.

```mermaid
flowchart TD
    Req[Incoming request] --> A[ExceptionHandler]
    A --> B[HSTS / HTTPS Redirection]
    B --> C[Static Files]
    C --> D[Routing]
    D --> E[Authentication]
    E --> F[Authorization]
    F -->|"next() not called"| SC[Short-circuit response]
    F -->|"next() called"| G[Your custom middleware]
    G --> H[Endpoint handler]
    H --> Resp[Response travels back through the chain]
    SC --> Resp
```

*Authorization is the last gate before your code runs — skip a step out of order and this chain breaks in ways tests rarely catch.*

### The DI Container and Service Lifetimes

The built-in container (Microsoft.Extensions.DependencyInjection) resolves services by type. When a controller or middleware declares a constructor parameter of type `IMyService`, the container finds the registered implementation, creates it (or retrieves a cached instance), and injects it.

Three lifetimes govern how long an instance lives:

| Lifetime | Instance created | Instance disposed | Shared across |
|---|---|---|---|
| **Singleton** | Once per container (app lifetime) | When host shuts down | Every consumer, every request |
| **Scoped** | Once per request scope | When the request ends | Everything within one request |
| **Transient** | Every time the type is resolved | When the owning scope ends | Nothing — each consumer gets its own |

The container creates a new *scope* for each HTTP request. Scoped services are created and stored in that scope; when the scope ends (request finishes), they are disposed. Singleton services live in the root scope.

```mermaid
sequenceDiagram
    participant R1 as Request 1
    participant Container
    participant R2 as Request 2

    R1->>Container: resolve ISingletonCounter
    Container-->>R1: instance A (created once, app lifetime)
    R1->>Container: resolve IScopedRequestId
    Container-->>R1: instance S1 (new for this request)
    R1->>Container: resolve ITransientStamp
    Container-->>R1: instance T1 (new every resolve)
    Note over R1: Request 1 ends, scope disposed, S1 and T1 gone

    R2->>Container: resolve ISingletonCounter
    Container-->>R2: instance A (same instance again)
    R2->>Container: resolve IScopedRequestId
    Container-->>R2: instance S2 (fresh instance)
    R2->>Container: resolve ITransientStamp
    Container-->>R2: instance T2 (fresh instance)
```

*The singleton survives both requests unchanged; the scoped instance is new each request; the transient is new on every single resolve.*

**The captive dependency bug** is the most consequential mistake you can make with lifetimes. It happens when a singleton holds a reference to a scoped service. The singleton was created once and lives forever. But the scoped service was designed to live only for one request — it may hold a database connection, a user identity, or other per-request state. Captured inside a singleton, it never gets a new instance and never gets disposed properly. A `DbContext` captured this way will serve stale data, accumulate uncommitted changes, and eventually corrupt your application state.

```mermaid
sequenceDiagram
    participant Singleton
    participant Req1 as Request 1 scope
    participant Req2 as Request 2 scope

    Req1->>Singleton: first resolve captures scoped instance S1
    Note over Singleton: Singleton now holds a reference to S1 forever
    Req1->>Req1: request ends, scope should dispose S1
    Note over Singleton: S1 is not disposed, the singleton still holds it
    Req2->>Singleton: read the captured dependency
    Singleton-->>Req2: returns stale S1, not a fresh instance for Request 2
```

*The scoped service never gets recreated or disposed once a singleton is holding onto it.*

The framework detects this at startup in the development environment (scope validation) and throws an `InvalidOperationException`. Never disable scope validation just to make the error go away; fix the lifetime mismatch instead.

### Controllers vs. Minimal APIs

Both are endpoint handlers. The difference is where the routing and binding logic lives.

**Controllers** use attribute-based routing. The controller class and its action methods are decorated with `[Route]`, `[HttpGet]`, `[HttpPost]`, etc. The framework scans for types decorated with `[ApiController]` or inheriting from `ControllerBase`. Model binding is convention-based and automatic: `[FromQuery]`, `[FromBody]`, `[FromRoute]` attributes control where the framework looks for each parameter.

**Minimal APIs** declare routes directly on the `WebApplication` instance with lambda delegates. They are lower ceremony: `app.MapGet("/products/{id}", (int id, IProductService svc) => svc.Get(id))`. Parameters are automatically bound from the route, query string, body, or DI container depending on their type and position. They are not inherently faster or slower at steady state, but they have less startup overhead and are easier to test in isolation.

Both work with the same underlying routing and endpoint infrastructure. You can mix them in one app. The practical rule: if you have many related endpoints sharing filters, validation, or authorization policies, a controller keeps them organized. If you are building a small service or a single focused endpoint, minimal APIs reduce boilerplate.

### Model Binding

Before your action runs, the framework has already parsed the request and populated your parameters. This process — model binding — happens in this order of precedence: route data, query string, form body, JSON body (for `[FromBody]`/body parameters). `[ApiController]` on a controller class activates automatic 400 validation: if model binding produces an invalid `ModelState`, the framework returns a 400 before your action method even runs.

---

## The Workflow (copy this)

This procedure builds the artifact described below. Follow each step, verify it before moving on.

**Step 1 — Create the project**

```bash
dotnet new webapi -n PipelineDemo --use-controllers
cd PipelineDemo
dotnet run
```

Verify: `curl http://localhost:5000/weatherforecast` returns JSON. This confirms the default controller is working. Stop the server.

**Step 2 — Add the service layer with all three lifetimes**

Create `Services/RequestServices.cs`:

```csharp
namespace PipelineDemo.Services;

// Three interfaces, one per lifetime
public interface ISingletonCounter { int Next(); }
public interface IScopedRequestId { Guid Id { get; } }
public interface ITransientStamp { DateTime CreatedAt { get; } }

public class SingletonCounter : ISingletonCounter
{
    private int _count;
    public int Next() => Interlocked.Increment(ref _count);
}

public class ScopedRequestId : IScopedRequestId
{
    public Guid Id { get; } = Guid.NewGuid();
}

public class TransientStamp : ITransientStamp
{
    public DateTime CreatedAt { get; } = DateTime.UtcNow;
}
```

Register in `Program.cs` (before `builder.Build()`):

```csharp
builder.Services.AddSingleton<ISingletonCounter, SingletonCounter>();
builder.Services.AddScoped<IScopedRequestId, ScopedRequestId>();
builder.Services.AddTransient<ITransientStamp, TransientStamp>();
```

**Step 3 — Write a custom timing middleware**

Create `Middleware/TimingMiddleware.cs`:

```csharp
namespace PipelineDemo.Middleware;

public class TimingMiddleware(RequestDelegate next, ILogger<TimingMiddleware> logger)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var sw = System.Diagnostics.Stopwatch.StartNew();
        logger.LogInformation("Request starting: {Method} {Path}", 
            context.Request.Method, context.Request.Path);

        await next(context);   // hand off to the rest of the pipeline

        sw.Stop();
        logger.LogInformation("Request finished: {StatusCode} in {Ms}ms",
            context.Response.StatusCode, sw.ElapsedMilliseconds);
    }
}

// Extension method for clean registration
public static class TimingMiddlewareExtensions
{
    public static IApplicationBuilder UseRequestTiming(this IApplicationBuilder app)
        => app.UseMiddleware<TimingMiddleware>();
}
```

**Step 4 — Assemble the pipeline in the right order**

In `Program.cs`, after `builder.Build()`:

```csharp
var app = builder.Build();

if (app.Environment.IsDevelopment())
    app.UseDeveloperExceptionPage();

app.UseHttpsRedirection();

// Custom timing middleware — after exception handler, before routing
// so we time the routing + auth + endpoint phases, but exception page
// still catches any panics that happen inside our middleware.
app.UseRequestTiming();

app.UseAuthorization();

app.MapControllers();   // controller endpoints

// Minimal API endpoint — same logical route, different path segment
app.MapGet("/minimal/diagnostics", (
    ISingletonCounter counter,
    IScopedRequestId scopedId,
    ITransientStamp stamp1,
    ITransientStamp stamp2) =>
{
    return Results.Ok(new
    {
        CallNumber     = counter.Next(),
        RequestId      = scopedId.Id,
        Stamp1         = stamp1.CreatedAt,
        Stamp2         = stamp2.CreatedAt,
        StampsAreEqual = stamp1.CreatedAt == stamp2.CreatedAt   // always false — transient
    });
});

app.Run();
```

**Step 5 — Add a controller that exposes the same data**

Create `Controllers/DiagnosticsController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using PipelineDemo.Services;

namespace PipelineDemo.Controllers;

[ApiController]
[Route("controller/[controller]")]
public class DiagnosticsController(
    ISingletonCounter counter,
    IScopedRequestId scopedId,
    ITransientStamp stamp1,
    ITransientStamp stamp2) : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new
        {
            CallNumber     = counter.Next(),
            RequestId      = scopedId.Id,
            Stamp1         = stamp1.CreatedAt,
            Stamp2         = stamp2.CreatedAt,
            StampsAreEqual = stamp1.CreatedAt == stamp2.CreatedAt
        });
    }
}
```

**Step 6 — Run and observe**

```bash
dotnet run
```

Make three requests to each endpoint:

```bash
curl http://localhost:5000/controller/diagnostics
curl http://localhost:5000/controller/diagnostics
curl http://localhost:5000/minimal/diagnostics
```

What to verify:
- `CallNumber` increments across all requests (singleton, shared).
- `RequestId` changes on every request (new scoped instance per request).
- `StampsAreEqual` is always `false` (two different transient instances per resolution).
- The console shows timing logs wrapping every request.
- Both endpoints return structurally identical JSON, proving controllers and minimal APIs sit on the same infrastructure.

**Step 7 — Deliberately trigger the captive dependency error**

Temporarily add this to `Program.cs` before `builder.Build()`:

```csharp
// BAD: singleton depending on a scoped service
builder.Services.AddSingleton<IScopedRequestId>(sp =>
    sp.GetRequiredService<IScopedRequestId>());  // resolves from root scope — boom
```

Run in development mode. The startup will throw:

```
InvalidOperationException: Cannot consume scoped service 'IScopedRequestId'
from singleton 'IScopedRequestId'.
```

Read the exception message, then revert the change. The framework caught the bug at startup rather than at runtime. This is scope validation working as intended.

---

## Produce the Artifact

Below is the complete `Program.cs` for the finished artifact. It is the reference you should be able to write from memory after this lesson.

```csharp
using PipelineDemo.Middleware;
using PipelineDemo.Services;

var builder = WebApplication.CreateBuilder(args);

// --- Service Registration (composition root) ---
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();

builder.Services.AddSingleton<ISingletonCounter, SingletonCounter>();
builder.Services.AddScoped<IScopedRequestId, ScopedRequestId>();
builder.Services.AddTransient<ITransientStamp, TransientStamp>();

var app = builder.Build();

// --- Pipeline Construction (middleware order matters) ---

// 1. Exception handler — outermost, catches everything downstream
if (app.Environment.IsDevelopment())
    app.UseDeveloperExceptionPage();

// 2. Transport concerns
app.UseHttpsRedirection();

// 3. Our timing middleware — after exception handler, times the real work
app.UseRequestTiming();

// 4. Security
app.UseAuthorization();

// 5. Endpoints — controllers and minimal APIs both registered here
app.MapControllers();

app.MapGet("/minimal/diagnostics", (
    ISingletonCounter counter,
    IScopedRequestId scopedId,
    ITransientStamp stamp1,
    ITransientStamp stamp2) =>
    Results.Ok(new
    {
        CallNumber     = counter.Next(),
        RequestId      = scopedId.Id,
        Stamp1         = stamp1.CreatedAt,
        Stamp2         = stamp2.CreatedAt,
        StampsAreEqual = stamp1.CreatedAt == stamp2.CreatedAt
    }));

app.Run();
```

The artifact is complete when you can answer these questions without looking at code:

1. What happens to `CallNumber` if you restart the server?
2. Will two injections of `IScopedRequestId` in the same controller constructor produce the same or different `Guid`? Why?
3. Why does `TimingMiddleware` appear after `UseDeveloperExceptionPage` rather than before it?
4. What change to `Program.cs` would make the captive dependency checker throw on startup?

---

## Pitfalls

### Middleware order bugs are silent until they bite

**Mistake:** Adding `UseAuthentication()` after `UseAuthorization()`.

```csharp
// Wrong
app.UseAuthorization();
app.UseAuthentication();   // too late — Auth has already run without an identity
```

**Fix:** Authentication must always precede authorization. The framework does not warn you — it just silently passes unauthenticated requests through authorization middleware that then has no identity to check against, producing confusing 401/403 behavior that depends on policy defaults.

**Rule of thumb:** whenever you add a new middleware, ask "what does this need to be true about the context, and what does it need to run before it?"

---

### Calling `builder.Services` after `Build()`

**Mistake:**

```csharp
var app = builder.Build();
builder.Services.AddSingleton<IFoo, Foo>();   // throws or is silently ignored
```

**Fix:** All service registration must happen before `builder.Build()`. The container is sealed at that point. If you find yourself wanting to register services conditionally based on something only known after build, move that logic earlier and pass the condition as configuration.

---

### Injecting `IServiceProvider` to resolve services inside a singleton

**Mistake:**

```csharp
public class MySingleton(IServiceProvider sp)
{
    public void DoWork()
    {
        var db = sp.GetRequiredService<MyDbContext>();  // resolves from root scope!
        // ...
    }
}
```

When `IServiceProvider` is the root provider and you resolve a scoped service from it, you get an instance that lives forever in the root scope — same captive dependency bug, just harder to spot because the framework's scope validation does not catch it (you're not injecting the scoped type directly into the constructor).

**Fix:** Inject `IServiceScopeFactory` and create an explicit scope:

```csharp
public class MySingleton(IServiceScopeFactory scopeFactory)
{
    public async Task DoWork()
    {
        await using var scope = scopeFactory.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<MyDbContext>();
        // db lives and dies with this scope
        await db.SaveChangesAsync();
    }
}
```

---

### Forgetting that middleware runs for every request, including static files

**Mistake:** Adding expensive middleware (database lookups, remote calls) unconditionally at the top of the pipeline.

**Fix:** Place `UseStaticFiles()` early, before your expensive middleware, so static asset requests never reach it. For dynamic routes, consider using `app.MapWhen()` or `app.UseWhen()` to branch the pipeline:

```csharp
app.UseWhen(
    ctx => ctx.Request.Path.StartsWithSegments("/api"),
    branch => branch.UseRequestTiming());
```

---

### Resolve-in-constructor vs. resolve-in-method confusion

**Mistake:** Assuming the container resolves constructor arguments lazily (at the time the method runs).

**Reality:** Constructor injection is eager. When the DI container creates your controller or service, it resolves and instantiates all constructor parameters immediately. If you inject `ITransientStamp` in the constructor and call the method ten minutes later, `CreatedAt` reflects when the controller was constructed, not when the method ran. If you need fresh values per-method-call, inject `IServiceScopeFactory` and resolve inside the method, or redesign the service so the value is computed per call rather than per construction.

---

### Not disposing `IDisposable` services

**Mistake:** Manually newing up a service inside a method and forgetting to dispose it.

```csharp
public IActionResult Get()
{
    var svc = new MyExpensiveService();   // no DI, no disposal
    return Ok(svc.Compute());
}
```

**Fix:** Register everything with the DI container. When the container manages the lifetime, it calls `Dispose()` on `IDisposable` implementations at the right time (scope end for scoped/transient, host shutdown for singletons). Manual construction bypasses this entirely.

---

### Minimal API parameter binding ambiguity

**Mistake:** Expecting a `string` parameter to come from the body:

```csharp
app.MapPost("/echo", (string message) => message);
```

Simple types bind from the route or query string by default, not the body. The framework will return 400 if `message` is not in the query string.

**Fix:** Use an explicit wrapper type or annotate:

```csharp
app.MapPost("/echo", ([FromBody] string message) => message);
// or use a record:
app.MapPost("/echo", (EchoRequest req) => req.Message);
record EchoRequest(string Message);
```

Complex types (classes, records) bind from the JSON body automatically. Simple types bind from route/query. This asymmetry trips up almost everyone the first time.

---

## Terms Used

**Host (Generic Host)**
The runtime container that manages application lifetime, configuration, logging, and the DI container. `WebApplication` is a specialization of the generic host that adds HTTP request handling.

**Middleware**
A component in the request processing pipeline. Receives an `HttpContext` and a `RequestDelegate` (the rest of the chain), performs work, and optionally calls the next delegate.

**Pipeline**
The ordered chain of middleware components through which every HTTP request passes. Order is determined by the sequence of `app.Use*()` calls.

**Short-circuiting**
When a middleware component handles the request entirely and does *not* call `next`, preventing any further middleware from running.

**Composition root**
The single place in an application where all DI registrations are declared — `builder.Services` before `Build()`. Having one composition root prevents scattering construction logic throughout the codebase.

**Service lifetime**
Controls how long a DI-managed instance lives and how it is shared. The three lifetimes are: singleton (one instance for the app's lifetime), scoped (one instance per request scope), and transient (new instance every time the type is resolved).

**Scope**
A bounded region created by the DI container. The framework creates one scope per HTTP request. Scoped services are tied to their scope; resolving the same scoped type twice within one scope returns the same instance.

**Captive dependency**
A bug where a longer-lived service holds a reference to a shorter-lived service, preventing the shorter-lived service from being disposed or refreshed correctly. Classic case: singleton holding a scoped service.

**Scope validation**
A development-environment check the DI container performs at startup that detects captive dependencies (scoped services resolved from the root or consumed by singletons) and throws `InvalidOperationException`.

**`RequestDelegate`**
The core delegate type in ASP.NET Core: `Func<HttpContext, Task>`. The pipeline is ultimately a composed chain of `RequestDelegate` instances.

**`IApplicationBuilder`**
The builder interface for constructing the middleware pipeline. `WebApplication` implements it; its `Use` methods append middleware to the pipeline.

**Model binding**
The process by which the framework extracts and converts values from an HTTP request (route data, query string, headers, body) into the typed parameters of an action method or minimal API delegate.

**`[ApiController]`**
An attribute that activates several conventions for a controller class: automatic model validation with 400 responses, inferred `[FromBody]` for complex types, and improved problem details formatting.

**Endpoint**
A matched route plus a handler delegate plus metadata (authorization policies, response type hints, etc.). Both controllers and minimal APIs register endpoints into the same endpoint routing infrastructure.

**`IServiceScopeFactory`**
A singleton service provided by the framework that can create new dependency injection scopes on demand. The correct tool when a singleton needs to resolve scoped services without creating a captive dependency.

---

## Going Deeper

### What to study next

**Configuration and the Options pattern** (L06): you now understand how services are registered and consumed. The next question is: where do the *values* those services need come from, and how do you validate them at startup rather than discovering bad configuration at runtime? The Options pattern (`IOptions<T>`, `IOptionsMonitor<T>`) is the idiomatic answer.

**EF Core modeling** (L07): your scoped `DbContext` is the textbook example of a scoped service — one per request, disposed at the end. Everything you learned about scoped lifetimes here maps directly to why `DbContext` is always registered as scoped and why it must never be a singleton.

**Auth middleware specifically** (L06): `UseAuthentication()` and `UseAuthorization()` are middleware like any other. Once you understand the Options pattern and claims-based identity, the auth system becomes as legible as the timing middleware you just wrote.

### One-line bridge to L06

The middleware pipeline gives you control over *when* code runs; the Options pattern gives you control over *what values* that code operates on — and like lifetimes, picking the wrong options interface gives you stale configuration that reloads correctly in theory and silently serves old values in practice.

### Recommended exercises before moving on

1. Add a second `ITransientStamp` injection to the controller and confirm the two instances have different timestamps. Then change it to `IScopedRequestId` and confirm the two injections return the same `Guid`. Write down why.

2. Move `UseRequestTiming()` to *before* `UseDeveloperExceptionPage()`. Throw an intentional exception in an endpoint. Observe whether the timing log's `StatusCode` is 500 or 200. Explain why.

3. Register a service that implements `IDisposable`. Add a `Console.WriteLine` in `Dispose()`. Run the server, make a request, then shut down cleanly with Ctrl+C. Observe when the dispose message appears for each lifetime.

4. Read the ASP.NET Core source for `WebApplication.CreateBuilder` on GitHub (it is short). Trace from `CreateBuilder` to where Kestrel is registered. The goal is not memorization — it is confirming that the host is not magic, just code that calls the same `builder.Services.Add*` methods you are calling.
