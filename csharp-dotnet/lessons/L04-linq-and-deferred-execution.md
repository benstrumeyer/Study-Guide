# LINQ and Deferred Execution
> **The lazy pipeline**: LINQ queries describe *what* to do; they do not do it until something forces the walk.

**Tier:** Intermediate  ·  **Lesson handle:** Build a small data-transformation pipeline in LINQ, then prove deferred execution and the multiple-enumeration bug by instrumenting when the source is actually walked — and fix it with the right materialization.

---

## Intuition

Imagine you are writing a recipe, not cooking a meal. You write: "take the eggs, separate the whites, whisk until stiff." That piece of paper does nothing. The eggs are still in the fridge. Only when someone walks into the kitchen and reads the recipe does any work happen — and if two cooks read it at the same time, the fridge is raided twice.

LINQ works exactly the same way. When you write:

```csharp
var query = orders
    .Where(o => o.Total > 100)
    .Select(o => o.CustomerId);
```

you have written a recipe. The variable `query` holds a description of the transformation, not the transformed data. No element of `orders` has been touched. The moment you hand that description to something that *needs actual values* — a `foreach`, a call to `.Count()`, a call to `.ToList()` — the kitchen springs to life and the source is walked.

This is **deferred execution**. It is the single most important thing to internalize about LINQ, because it determines:

- when your side effects run,
- how much memory you use,
- whether you hit your database once or three times,
- and whether two innocent-looking lines of code together cause a subtle performance disaster.

The second half of the lesson introduces `IQueryable<T>`, which takes the same lazy idea one step further: instead of carrying a C# delegate that runs against in-memory objects, it carries an **expression tree** that a provider (like EF Core) can translate into SQL. The distinction between `IEnumerable<T>` and `IQueryable<T>` is the conceptual bridge that makes EF Core click, so we will land on it firmly before the lesson ends.

---

## What's Actually Happening

### The iterator pattern

C# foreach works on anything that has `GetEnumerator()`. That method returns an object with two members: `MoveNext()` (advance one step, return false when done) and `Current` (the value at the current position).

LINQ operators wrap this protocol. `Where` returns an object whose `MoveNext()` calls `MoveNext()` on the upstream source, skips elements that fail the predicate, and surfaces the next passing element. `Select` wraps that again: its `MoveNext()` calls the wrapped `MoveNext()`, and its `Current` applies the projection. The operators chain together like nested dolls, each one delegating to the one beneath it.

```mermaid
sequenceDiagram
    participant Consumer
    participant Select
    participant Where
    participant Source

    Consumer->>Select: MoveNext()
    Select->>Where: MoveNext()
    Where->>Source: MoveNext()
    Source-->>Where: Current = item
    Where->>Where: predicate(item)?
    Where-->>Select: Current = item (passed)
    Select-->>Consumer: Current = projection(item)
```

*Each `MoveNext()` call travels downstream to the source, and each `Current` value travels back up through every wrapping operator.*

Nothing executes until something calls `MoveNext()` for the first time. That caller is always one of:

- `foreach` (the compiler desugars it into a `MoveNext()` loop),
- a materializing operator: `ToList()`, `ToArray()`, `ToDictionary()`, `ToHashSet()`,
- an aggregating operator: `Count()`, `Sum()`, `Max()`, `First()`, `Single()`, `Any()`, `All()`.

All of those force a full walk (or at least the minimum walk needed — `First()` stops after finding one element, `Any()` stops at the first match).

### Yield return and how LINQ uses it internally

Many LINQ operators are implemented with `yield return`. Here is a simplified `Where`:

```csharp
public static IEnumerable<T> Where<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate)
{
    foreach (var item in source)
    {
        if (predicate(item))
            yield return item;  // pause here; resume on next MoveNext()
    }
}
```

`yield return` turns the method into a state machine. The body is suspended at `yield return` and resumes from that exact line when the consumer calls `MoveNext()` again. No array is allocated. Elements flow one at a time through the chain.

### Deferred vs. immediate execution

| Operator category | Examples | When it runs |
|---|---|---|
| Deferred streaming | `Where`, `Select`, `Take`, `Skip`, `SelectMany` | One element at a time, on demand |
| Deferred non-streaming | `OrderBy`, `GroupBy`, `Join` (on `IEnumerable`) | Must buffer before yielding first result |
| Immediate | `ToList`, `ToArray`, `Count`, `Sum`, `First`, `Any` | Right now, pulls all needed elements |

`OrderBy` is deferred in the sense that it does not execute when you call it, but it is non-streaming because once it does execute, it must see every element before it can yield the first (you cannot know the minimum without reading everything). The key insight: calling `OrderBy` stores the sort key selector in the pipeline; calling `foreach` on the result forces the sort.

### Multiple enumeration

Because a query object is just a recipe, enumerating it twice runs the recipe twice against the source. If the source is a `List<T>`, that is wasteful but harmless. If the source is a network stream, a file reader, or a database query, enumerating twice hits the external resource twice — or blows up on the second pass because the stream is already at EOF.

Roslyn analyzers (and tools like ReSharper) flag this as "Possible multiple enumeration of IEnumerable." The fix is straightforward: materialize once with `ToList()` or `ToArray()`, then use the materialized collection freely.

```mermaid
sequenceDiagram
    participant Consumer
    participant Query as query (recipe)
    participant Source

    Consumer->>Query: foreach (1st enumeration)
    Query->>Source: walk every element
    Source-->>Query: elements
    Query-->>Consumer: results

    Consumer->>Query: foreach (2nd enumeration)
    Query->>Source: walk every element, again
    Source-->>Query: elements, again
    Query-->>Consumer: results, again
```

*The query variable holds no data, so each enumeration re-runs the whole recipe against the source.*

### IEnumerable vs. IQueryable

`IEnumerable<T>` is the in-memory pull interface. Its LINQ operators live in `System.Linq.Enumerable` as extension methods that take `Func<T, bool>` — compiled delegates.

`IQueryable<T>` extends `IEnumerable<T>` but adds `Expression` and `Provider`. Its LINQ operators live in `System.Linq.Queryable` as extension methods that take `Expression<Func<T, bool>>` — uncompiled expression trees. The provider reads that tree at runtime and translates it into something else: SQL, OData, Elasticsearch DSL, whatever the provider implements.

This is why in EF Core you can write:

```csharp
var results = db.Orders
    .Where(o => o.Total > 100)
    .Select(o => o.CustomerId)
    .ToList();
```

and EF Core emits `SELECT CustomerId FROM Orders WHERE Total > 100` rather than loading every row into memory and filtering in C#. The lambda `o => o.Total > 100` was never compiled into a delegate — it was captured as an expression tree and handed to the SQL translator.

The moment you call `.AsEnumerable()` or `.ToList()` on an `IQueryable<T>`, you switch to the in-memory world. Any further LINQ operators after that point run as delegates in C#, with whatever rows were already fetched. Accidentally doing this mid-query is the "client-side evaluation" trap covered in L08.

```mermaid
flowchart TD
    Start{"Calling .Where() on..."}
    Start -->|"IEnumerable&lt;T&gt;"| A["Lambda compiles to a Func delegate"]
    A --> B["Delegate runs in-memory, per element"]
    Start -->|"IQueryable&lt;T&gt;"| C["Lambda captured as an Expression tree"]
    C --> D["Provider translates the tree<br/>(e.g. to SQL)"]
    D --> E["Translated query executes at the source"]
```

*Same `.Where()` call, two different fates — the interface, not the syntax, decides whether the filter runs in C# or at the source.*

### Query syntax vs. method syntax

LINQ has two surface forms. The compiler translates query syntax into method syntax before compilation — they are identical at the IL level.

```csharp
// Query syntax
var q = from o in orders
        where o.Total > 100
        orderby o.PlacedAt descending
        select o.CustomerId;

// Method syntax — exactly equivalent
var q = orders
    .Where(o => o.Total > 100)
    .OrderByDescending(o => o.PlacedAt)
    .Select(o => o.CustomerId);
```

Query syntax shines for multi-source joins and grouped projections, where it reads more like SQL. Method syntax is more composable — you can build it up in variables, pass pipeline fragments around as `IEnumerable<T>`, and chain in operators that have no query-syntax keyword (`Skip`, `Take`, `Zip`). Modern C# teams tend to use method syntax for most things and reach for query syntax only when a join or multi-let expression becomes hard to follow in fluent form.

---

## The Workflow (copy this)

This is the procedure for every LINQ feature you build or debug.

**1. Define the domain.** Start with real-looking objects so the code stays readable.

**2. Instrument the source.** Wrap your data source in a method that logs before yielding each element. This makes deferred execution *visible* rather than theoretical.

**3. Build the query without materializing.** Write the chain of operators and assign it to a variable. Confirm nothing has logged yet.

**4. Force a first enumeration.** Call `foreach` or `ToList()`. Watch the log messages appear in order. Count them — often fewer than you expect because `Take` or `First` short-circuits.

**5. Force a second enumeration without materializing.** Enumerate the same query variable again. Watch the log print again. This is the multiple-enumeration proof.

**6. Fix with a single materialization.** Call `.ToList()` on the query once, store the result, use the list twice. Confirm the log prints only once total.

**7. Switch the source to IQueryable and observe the difference.** Use `AsQueryable()` to simulate a provider boundary. Note that filtering now happens before elements reach C# (in a real EF context, that means SQL WHERE — here it means expression-tree routing).

---

## Produce the Artifact

Create a new console project:

```
dotnet new console -n LinqLab
cd LinqLab
```

Replace `Program.cs` with the following. Read every comment; they are part of the lesson.

```csharp
// LinqLab/Program.cs
// Demonstrates: deferred execution, multiple enumeration, materialization, IQueryable boundary.

using System.Linq.Expressions;

// ── 1. Domain ─────────────────────────────────────────────────────────────────

record Order(int Id, string CustomerId, decimal Total, DateTimeOffset PlacedAt);

// ── 2. Instrumented source ────────────────────────────────────────────────────
// This method yields orders one at a time and prints a log message for each.
// If the query is lazy, you will see these messages only when something iterates.
// If the query were eager, you would see all messages the moment you assigned the variable.

static IEnumerable<Order> InstrumentedOrders(IEnumerable<Order> source)
{
    foreach (var order in source)
    {
        Console.WriteLine($"  [source] yielding Order#{order.Id}");
        yield return order;
    }
}

// ── 3. Sample data ────────────────────────────────────────────────────────────

var raw = new List<Order>
{
    new(1, "alice", 250m, DateTimeOffset.UtcNow.AddDays(-10)),
    new(2, "bob",    50m, DateTimeOffset.UtcNow.AddDays(-9)),
    new(3, "alice",  90m, DateTimeOffset.UtcNow.AddDays(-8)),
    new(4, "carol", 400m, DateTimeOffset.UtcNow.AddDays(-7)),
    new(5, "bob",   310m, DateTimeOffset.UtcNow.AddDays(-6)),
    new(6, "carol",  30m, DateTimeOffset.UtcNow.AddDays(-5)),
};

// ── 4. Build the query — nothing runs yet ─────────────────────────────────────

Console.WriteLine("=== Building query (no source walk yet) ===");

IEnumerable<string> query = InstrumentedOrders(raw)
    .Where(o => o.Total > 100)
    .OrderByDescending(o => o.PlacedAt)
    .Select(o => $"{o.CustomerId.ToUpper()} — ${o.Total:N2}");

Console.WriteLine("Query assigned. Source has NOT been walked.\n");

// ── 5. First enumeration ──────────────────────────────────────────────────────

Console.WriteLine("=== First foreach ===");
foreach (var line in query)
    Console.WriteLine($"  > {line}");

Console.WriteLine();

// ── 6. Second enumeration — source walked again ───────────────────────────────
// If InstrumentedOrders were a DB connection or a stream this would be a real problem.

Console.WriteLine("=== Second foreach (MULTIPLE ENUMERATION — source walked AGAIN) ===");
foreach (var line in query)
    Console.WriteLine($"  > {line}");

Console.WriteLine();

// ── 7. Fix: materialize once ──────────────────────────────────────────────────

Console.WriteLine("=== Materialized with ToList — source walked ONCE ===");
List<string> materialized = InstrumentedOrders(raw)
    .Where(o => o.Total > 100)
    .OrderByDescending(o => o.PlacedAt)
    .Select(o => $"{o.CustomerId.ToUpper()} — ${o.Total:N2}")
    .ToList();   // <-- single walk happens here

Console.WriteLine("\nNow using the list (no further source walk):");
foreach (var line in materialized)
    Console.WriteLine($"  > {line}");

Console.WriteLine($"\nCount from list: {materialized.Count}");   // no extra walk
Console.WriteLine($"Any?            {materialized.Any()}");      // no extra walk
Console.WriteLine();

// ── 8. Short-circuit proof ─────────────────────────────────────────────────────
// First() stops after the first match. The source is not walked to exhaustion.

Console.WriteLine("=== First() short-circuits ===");
Order? first = InstrumentedOrders(raw)
    .FirstOrDefault(o => o.Total > 100);

Console.WriteLine($"Found: Order#{first?.Id}\n");

// ── 9. GroupBy ────────────────────────────────────────────────────────────────

Console.WriteLine("=== GroupBy: customer spend totals ===");
var customerTotals = raw
    .GroupBy(o => o.CustomerId)
    .Select(g => new
    {
        Customer = g.Key,
        Total    = g.Sum(o => o.Total),
        Count    = g.Count(),
    })
    .OrderByDescending(x => x.Total);

foreach (var ct in customerTotals)
    Console.WriteLine($"  {ct.Customer,-8} {ct.Count} orders  ${ct.Total:N2}");

Console.WriteLine();

// ── 10. Aggregate (manual fold) ────────────────────────────────────────────────

decimal grandTotal = raw.Aggregate(0m, (acc, o) => acc + o.Total);
Console.WriteLine($"Grand total via Aggregate: ${grandTotal:N2}\n");

// ── 11. SelectMany ─────────────────────────────────────────────────────────────
// Flatten a sequence of sequences into one sequence.

var customers = new[]
{
    new { Name = "alice", Tags = new[] { "vip", "wholesale" } },
    new { Name = "bob",   Tags = new[] { "retail" }           },
    new { Name = "carol", Tags = new[] { "vip", "new" }       },
};

var allTags = customers
    .SelectMany(c => c.Tags, (c, tag) => $"{c.Name}:{tag}")
    .Distinct();

Console.WriteLine("=== SelectMany: all customer tags ===");
foreach (var tag in allTags)
    Console.WriteLine($"  {tag}");

Console.WriteLine();

// ── 12. IQueryable boundary ────────────────────────────────────────────────────
// AsQueryable() wraps an in-memory list in an IQueryable facade.
// In real EF Core, the provider translates the expression tree to SQL.
// Here we show the type difference and that the pipeline still works.

Console.WriteLine("=== IQueryable boundary ===");
IQueryable<Order> queryable = raw.AsQueryable();

// This Where receives an Expression<Func<Order, bool>>, NOT a compiled delegate.
IQueryable<Order> filtered = queryable.Where(o => o.Total > 200);

Console.WriteLine($"Type of filtered: {filtered.GetType().Name}");
Console.WriteLine($"Expression: {filtered.Expression}");
Console.WriteLine();

// Calling ToList() here is where a real DB provider would emit SQL.
// Against AsQueryable() it just materializes from memory using the expression.
var filteredList = filtered.ToList();
Console.WriteLine($"Results ({filteredList.Count}):");
foreach (var o in filteredList)
    Console.WriteLine($"  Order#{o.Id}  ${o.Total:N2}");

Console.WriteLine();

// ── 13. The classic mistake: AsEnumerable() too early ─────────────────────────
// Uncommenting the AsEnumerable() call below would pull ALL rows into memory
// before filtering — the equivalent of a table scan in EF Core.
// The filter still works correctly, but it runs in C# instead of in the DB.

// var wrong = queryable
//     .AsEnumerable()           // <-- switches to IEnumerable; filter is now a delegate
//     .Where(o => o.Total > 200)
//     .ToList();

Console.WriteLine("Done. Review the [source] lines to understand when each walk occurred.");
```

Run it:

```
dotnet run
```

### What you should see and what it proves

**Building query** prints before any `[source]` lines. This proves that assigning the query variable does zero work.

**First foreach** causes every `[source]` line to print. `OrderBy` must buffer everything before it can yield the first result in descending order, so all six source yields appear before any `>` output line.

**Second foreach** prints all six `[source]` lines again. The source was walked a second time. With a real DB connection this would be a second round trip.

**ToList section** prints `[source]` lines exactly once, then uses the list freely without any further source output. `Count` and `Any` on a `List<T>` are O(1) — no iteration.

**First() section** prints `[source]` lines only until it hits the first passing element (Order#1, total $250). Orders after that are never visited.

**IQueryable section** shows a type name like `EnumerableQuery\`1` and prints the expression tree as a string — proof that the lambda was not compiled into a delegate but captured as a data structure.

---

## Pitfalls

### 1. Enumerating an IEnumerable multiple times

**Mistake:**

```csharp
IEnumerable<Order> results = GetOrdersFromDatabase(); // returns IQueryable or lazy stream
if (results.Any())
    ProcessAll(results);
```

`Any()` triggers one query. `ProcessAll` triggers a second query. If the data changed between calls you get inconsistent results. If the source is a one-shot stream (network, file) the second call throws.

**Fix:** Materialize first.

```csharp
var results = GetOrdersFromDatabase().ToList();
if (results.Any())
    ProcessAll(results);
```

### 2. Side effects inside LINQ operators

**Mistake:**

```csharp
int counter = 0;
var query = source.Where(x => { counter++; return x.IsActive; });
// ...time passes, other code runs...
var list = query.ToList();
// When did counter increment? Not when you think.
```

Putting side effects (logging, incrementing, writing) inside deferred operators makes code whose behavior depends on exactly when and how many times the query is forced. The instrumented source in this lesson is an intentional teaching device — in production code, keep operators pure.

**Fix:** Move side effects outside the pipeline, or force materialization at the point where you need the side effect to happen.

### 3. Calling .Count() when you already have the list

**Mistake:**

```csharp
IEnumerable<Order> orders = GetExpensiveQuery();
int count = orders.Count();   // walks the whole sequence
foreach (var o in orders)     // walks it AGAIN
    Process(o);
```

**Fix:** `var list = orders.ToList(); int count = list.Count;` — `List<T>.Count` is a property, O(1), no walk.

### 4. Forgetting that OrderBy is non-streaming

**Mistake:** Assuming you can stream an ordered sequence one element at a time without buffering. You cannot — the sort requires seeing everything. If you have a 10 million-row query with `OrderBy` against an in-memory source, you are buffering 10 million objects.

**Fix:** Prefer sorting at the database (where it can use an index) rather than in C# with LINQ-to-objects on large collections.

### 5. Putting filtering after AsEnumerable() against IQueryable

**Mistake (in EF Core context):**

```csharp
var orders = db.Orders
    .AsEnumerable()           // fetches every row
    .Where(o => o.Total > 100)
    .ToList();
```

This issues `SELECT * FROM Orders` and filters in C#. On a large table this can load gigabytes.

**Fix:** Keep all filters on the `IQueryable` side before any materialization:

```csharp
var orders = db.Orders
    .Where(o => o.Total > 100)
    .ToList();
```

### 6. Using query syntax for operators that have no query keyword

**Mistake:** Trying to write `Take`, `Skip`, `Zip`, or `Aggregate` in query syntax — they have no keyword equivalent, so you end up wrapping a query in a method call, which defeats the readability goal.

**Fix:** Use method syntax for pipelines that rely on these operators, or wrap only the unsupported part:

```csharp
var page = (from o in orders
            where o.Total > 100
            select o)
           .Skip(pageIndex * pageSize)
           .Take(pageSize)
           .ToList();
```

### 7. Comparing IEnumerable and IQueryable results as if they are the same type

**Mistake:**

```csharp
IEnumerable<Order> a = db.Orders.Where(o => o.Total > 100);   // IQueryable, lazy DB
IEnumerable<Order> b = localList.Where(o => o.Total > 100);   // IEnumerable, lazy in-memory
```

Both compile. Both look the same. Only one hits the database when enumerated. Because both are typed as `IEnumerable<T>`, the caller cannot tell from the type alone.

**Fix:** Be explicit in signatures. Return `IQueryable<T>` from repository methods that compose further DB queries. Return `IReadOnlyList<T>` or `IReadOnlyCollection<T>` from methods that have already materialized. Avoid returning raw `IEnumerable<T>` from public API surfaces where the caller does not know whether enumeration is safe to call multiple times.

---

## Terms Used

**Deferred execution**
The property of a LINQ query whereby no elements are processed at query-definition time. Processing begins only when a consumer forces enumeration.

**Iterator / enumerator**
An object that implements `IEnumerator<T>`: `MoveNext()` advances to the next element and returns `false` when exhausted; `Current` holds the current value. `GetEnumerator()` on a collection or a LINQ query returns one.

**Streaming operator**
A LINQ operator that yields one element at a time without buffering the entire input — e.g., `Where`, `Select`, `Take`, `Skip`.

**Non-streaming (buffering) operator**
A LINQ operator that must see the full input before yielding its first output — e.g., `OrderBy`, `GroupBy`, `Reverse`.

**Immediate execution operator**
An operator that forces complete enumeration and returns a concrete result: `ToList`, `ToArray`, `Count`, `Sum`, `First`, `Any`, `All`, `ToDictionary`.

**Multiple enumeration**
Enumerating the same `IEnumerable<T>` query object more than once, causing the source to be walked that many times. Harmless on a stable in-memory list; dangerous on a database query or stream.

**Materialization**
The act of forcing a lazy `IEnumerable<T>` into a concrete, in-memory collection (via `ToList()`, `ToArray()`, etc.) so it can be safely enumerated multiple times.

**IEnumerable\<T\>**
The pull-based iteration interface. LINQ operators on it take compiled `Func<T, …>` delegates and run against in-memory objects.

**IQueryable\<T\>**
Extends `IEnumerable<T>` with an `Expression` and a `Provider`. LINQ operators on it take `Expression<Func<T, …>>` — uncompiled expression trees — which the provider translates (e.g., to SQL).

**Expression tree**
A data structure that represents code as inspectable objects rather than compiled machine instructions. The LINQ-to-SQL translation path depends on expression trees: a provider reads the tree and emits the equivalent query in the target language.

**Query syntax**
The `from … where … select` surface form of LINQ, which the compiler transforms into method-syntax calls before compilation.

**Method syntax (fluent syntax)**
The chained extension-method form: `.Where(…).Select(…).OrderBy(…)`. This is what the compiler produces from query syntax and what most teams write directly.

**yield return**
A C# keyword that turns a method into a state machine implementing `IEnumerable<T>`. The method body suspends at `yield return` and resumes on the next `MoveNext()` call. Most streaming LINQ operators are implemented this way.

**Short-circuit**
The behaviour of operators like `First()`, `Any()`, and `Take(n)` that stop enumerating the source the moment they have enough information. A source of ten thousand elements may yield only one element to a `First()` call.

**AsEnumerable()**
An extension method that casts an `IQueryable<T>` to `IEnumerable<T>`, switching subsequent LINQ operators from provider-translated expression trees to in-memory C# delegates. After this call, filtering happens in C# on whatever rows were already fetched.

**AsQueryable()**
An extension method that wraps an `IEnumerable<T>` in an `IQueryable<T>` facade backed by the `EnumerableQuery` provider. Used in tests or demos to simulate a provider boundary without a real database.

**SelectMany**
A LINQ operator that projects each element to a sequence and then flattens all those sequences into one. The query-syntax equivalent is a second `from` clause. Essential for one-to-many relationships.

**Aggregate**
A LINQ operator that applies a function cumulatively to a sequence, carrying a running accumulator — the general form of operations like `Sum`, `Max`, and `string.Join`.

---

## Going Deeper

**Understand the yield state machine.** Compile a method with `yield return` and decompile it with SharpLab (sharplab.io). The generated class has a `state` integer and a `MoveNext()` that is essentially a `switch` over all the suspension points. Seeing this once makes the laziness tangible.

**Read the LINQ source.** The .NET runtime is open source. The `System.Linq` namespace in `dotnet/runtime` is readable C#. The actual `Where` and `Select` have a handful of optimizations (like a fast path for `List<T>`) but the core logic is what you built above.

**Roslyn analyzers for multiple enumeration.** Tools like ReSharper, Rider, and some open-source Roslyn analyzers flag `IEnumerable<T>` parameters or variables that are enumerated more than once in the same scope. Add one to the project from the previous rungs; watch what lights up.

**The IQueryable contract.** Read the MSDN documentation for `IQueryable<T>` and `IQueryProvider`. Understanding `Execute(Expression)` vs. `CreateQuery(Expression)` clarifies why an EF Core `DbSet<T>` can compose operators lazily across method boundaries — each call builds a bigger expression tree, and `ToList()` is the single `Execute` call that translates the whole tree.

**Bridge to L05 — ASP.NET Core Pipeline and DI.** The deferred-execution pattern appears again in middleware pipelines: a request flows through a chain of delegates, each deciding whether to call `next()`. The mental model is the same — building a description of the pipeline at startup, executing it per request. Understanding LINQ's lazy chain makes the middleware chain feel familiar rather than mysterious.
