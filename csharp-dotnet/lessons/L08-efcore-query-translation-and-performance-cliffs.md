# EF Core: Query Translation and Performance Cliffs
> **Convenient code, pathological SQL**: Learn where EF Core silently blows up your query plan and how to see it, fix it, and know when to stop using it.

**Tier:** Expert  ·  **Lesson handle:** Capture generated SQL for a naive query, expose its N+1 or cartesian explosion, fix it with projection and the right include/split strategy, then take one hot read path to Dapper with a written justification.

---

## Intuition

Imagine you hired a translator to convert your English instructions into French for a factory floor. Most of the time the translator does a fine job. But occasionally you say something idiomatic — "round up the usual suspects" — and the translator, not knowing what you really mean, sends a worker to fetch each suspect one at a time, making a separate trip to the holding cell for every name on the list. The factory grinds to a halt not because anything crashed, but because the translation was technically correct and catastrophically inefficient.

EF Core is that translator. You write LINQ — clean, composable, C# — and EF Core converts it to SQL. When the translation is good, you get a tight query with a proper join. When it is bad, you get fifty round-trips to the database for a page of results, or a result set with ten thousand rows for data that should have been a hundred, or — worst of all — a silent fallback where filtering happens in your application process after pulling the whole table into memory.

This lesson is about building the habit of *looking at the translation*. Not trusting it. Looking at it. Then fixing it where it matters, and replacing EF Core entirely where the translation will never be good enough.

The three failure modes you will learn to recognize:

1. **N+1**: You load a list of N parents, then EF Core issues one additional query per parent to load its children. One order list page costs 51 database round-trips instead of 1.
2. **Cartesian explosion**: You eagerly load two independent collection navigations in a single query. EF Core joins them into one result set and the row count multiplies — 10 orders × 5 items × 3 notes = 150 rows for 18 pieces of data.
3. **Client evaluation**: A predicate or projection contains something EF Core cannot translate to SQL. Instead of failing, older EF versions loaded everything and filtered in memory. Newer versions throw — but only if you know to look for the warning.

---

## What's Actually Happening

### From IQueryable to SQL

When you write:

```csharp
var orders = await db.Orders
    .Where(o => o.CustomerId == customerId)
    .OrderByDescending(o => o.PlacedAt)
    .Take(20)
    .ToListAsync();
```

You are building an expression tree, not executing anything. `db.Orders` is an `IQueryable<Order>`, and every chained operator — `Where`, `OrderByDescending`, `Take` — appends a node to that tree. Nothing touches the database until a materializing call forces evaluation: `ToListAsync`, `FirstOrDefaultAsync`, `CountAsync`, `AnyAsync`, a `foreach`, `.ToList()`, and so on.

At that moment, EF Core's query pipeline walks the expression tree and emits SQL through a provider-specific translator. For SQL Server the result might be:

```sql
SELECT TOP(20) [o].[Id], [o].[CustomerId], [o].[PlacedAt], [o].[Total]
FROM [Orders] AS [o]
WHERE [o].[CustomerId] = @p0
ORDER BY [o].[PlacedAt] DESC
```

This is the happy path. The entire predicate and limit translated cleanly.

### Include and the loading strategies

When you need related data, EF Core offers three strategies:

**Eager loading** via `.Include()` fetches related data in the same query (or in a follow-up batch query with `.AsSplitQuery()`).

**Explicit loading** via `db.Entry(entity).Collection(...).LoadAsync()` fetches related data on demand for a specific entity you already have in memory.

**Lazy loading** via navigation proxies fires a database query the moment you access a navigation property. This is the factory of N+1 problems. Lazy loading is opt-in in EF Core (you must install a proxy package and configure it), but if you have it enabled and you forget about it, every loop that touches a navigation property is silently issuing queries.

### How N+1 actually executes

Suppose you do:

```csharp
var orders = await db.Orders.Take(50).ToListAsync();
foreach (var order in orders)
{
    Console.WriteLine(order.Customer.Name); // navigation access
}
```

Without lazy loading this throws a `NullReferenceException` because `Customer` was never loaded. With lazy loading enabled, each access to `order.Customer` fires:

```sql
SELECT [c].[Id], [c].[Name], ...
FROM [Customers] AS [c]
WHERE [c].[Id] = @p0
```

Fifty orders, fifty extra queries. The application works. The page loads slowly. Nobody notices until load increases and the database connection pool exhausts.

```mermaid
sequenceDiagram
    participant App
    participant DB
    App->>DB: SELECT TOP 50 orders
    DB-->>App: 50 order rows
    loop for each order
        App->>DB: SELECT Customer WHERE Id = @p
        DB-->>App: 1 customer row
    end
```

*One query to load the orders, then fifty more fired one at a time as the loop touches each navigation property.*

The "fix" people reach for is `.Include(o => o.Customer)`, which converts this to a single LEFT JOIN query. But then they add a second collection include and land in cartesian territory.

### Cartesian explosion

```csharp
var orders = await db.Orders
    .Include(o => o.LineItems)
    .Include(o => o.Notes)
    .ToListAsync();
```

EF Core translates this to a single query joining Orders, LineItems, and Notes in one result set. If an order has 10 line items and 5 notes, that order contributes 50 rows (10 × 5) to the result set — EF Core then deduplicates in memory as it hydrates the entities. For a page of 20 orders with average 8 line items and 4 notes, you are pulling 20 × 8 × 4 = 640 rows to represent 20 + 160 + 80 = 260 actual records.

```mermaid
flowchart TD
    A["Orders (1 order)"] --> J["Single JOIN query"]
    B["LineItems (10 per order)"] --> J
    C["Notes (5 per order)"] --> J
    J --> R["Result set: 10 x 5 = 50 rows<br/>for 15 actual records"]
```

*Two independent collection joins multiply against each other instead of adding.*

The fix is `.AsSplitQuery()`, which tells EF Core to issue separate queries per collection navigation instead of one giant join. The tradeoff is consistency: multiple round-trips means the data could change between them. For most read workloads this is acceptable. For financial reporting where you need a point-in-time snapshot, use a transaction or accept the single-query cartesian cost knowingly.

### Client evaluation

EF Core's SQL translator covers a large but finite surface area of .NET expressions. When it encounters something it cannot translate — a custom method, a complex string operation, an unmapped value object — it has two choices: throw, or silently evaluate that part on the client after loading data from the server.

EF Core 3.0 changed the default to throw for top-level client evaluation of predicates. But partial client evaluation in projections can still sneak through. And third-party providers may vary. The rule: always look at the SQL. Never assume the query you wrote is the query that ran.

### Parameterization and query plan reuse

When EF Core emits SQL, it parameterizes values by default:

```sql
WHERE [o].[CustomerId] = @p0
```

This is correct behavior — it enables the database to cache and reuse the query plan. But if you accidentally inline a value in a way that prevents parameterization (for example, by capturing a computed collection and using `.Contains()` with more values than the provider can handle), you can generate unique SQL strings on every call, poisoning the plan cache.

The related trap is using `EF.Functions` vs plain .NET methods. `EF.Functions.Like(col, pattern)` translates to `LIKE`. `col.Contains(value)` also translates to `LIKE` in most cases. But `string.Format(...)` inside a predicate may not translate at all.

---

## The Workflow (Copy This)

### Step 1 — Enable SQL logging

Wire up EF Core's built-in logging so you can see every query in development. The simplest form in `Program.cs`:

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString)
           .LogTo(Console.WriteLine, LogLevel.Information)
           .EnableSensitiveDataLogging()); // only in dev — logs parameter values
```

For production diagnostics, use structured logging through `ILogger<AppDbContext>` instead of `Console.WriteLine`, and never enable `EnableSensitiveDataLogging` where parameter values (PII, credentials) would leak to logs.

Alternatively, use a profiling tool — MiniProfiler, EF Core's built-in `DbContextOptionsBuilder.UseQueryTrackingBehavior`, or a database-side profiler like SQL Server Profiler or `pg_stat_statements` — to capture what actually hits the wire.

### Step 2 — Write the naive version and capture its SQL

Start with the simplest code that produces the result. Do not optimize prematurely. Run it, capture the SQL in your logs, and count the queries.

```csharp
// Naive: loads orders, then accesses navigation in a loop
public async Task<List<OrderSummaryDto>> GetRecentOrdersNaive(int customerId)
{
    var orders = await _db.Orders
        .Where(o => o.CustomerId == customerId)
        .OrderByDescending(o => o.PlacedAt)
        .Take(20)
        .ToListAsync();

    // This loop will either throw (no lazy loading) or fire 20 queries (lazy loading on)
    return orders.Select(o => new OrderSummaryDto(
        o.Id,
        o.Customer.Name,   // navigation access — the N+1 trigger
        o.PlacedAt,
        o.LineItems.Count  // second navigation — second N+1
    )).ToList();
}
```

Log output (with lazy loading enabled):
```
-- Query 1: the main select, 20 rows
SELECT TOP(20) [o].[Id], [o].[CustomerId], [o].[PlacedAt]
FROM [Orders] AS [o]
WHERE [o].[CustomerId] = @p0
ORDER BY [o].[PlacedAt] DESC

-- Query 2..21: one per order for Customer
SELECT [c].[Id], [c].[Name] ...
FROM [Customers] AS [c]
WHERE [c].[Id] = @p1   -- different @p value each time

-- Query 22..41: one per order for LineItems count
SELECT [l].[Id] ...
FROM [LineItems] AS [l]
WHERE [l].[OrderId] = @p1
```

41 queries for a page of 20. This is the N+1 in the wild.

### Step 3 — Fix with projection

The correct fix for a read path is almost always *projection*: select exactly the columns you need in a single query, letting the database do the work.

```csharp
public async Task<List<OrderSummaryDto>> GetRecentOrdersProjected(int customerId)
{
    return await _db.Orders
        .Where(o => o.CustomerId == customerId)
        .OrderByDescending(o => o.PlacedAt)
        .Take(20)
        .Select(o => new OrderSummaryDto(
            o.Id,
            o.Customer.Name,       // EF Core translates this to a JOIN
            o.PlacedAt,
            o.LineItems.Count()    // EF Core translates this to a COUNT subquery
        ))
        .ToListAsync();
}
```

Log output:
```sql
SELECT TOP(20)
    [o].[Id],
    [c].[Name],
    [o].[PlacedAt],
    (SELECT COUNT(*) FROM [LineItems] AS [l] WHERE [l].[OrderId] = [o].[Id])
FROM [Orders] AS [o]
INNER JOIN [Customers] AS [c] ON [o].[CustomerId] = [c].[Id]
WHERE [o].[CustomerId] = @p0
ORDER BY [o].[PlacedAt] DESC
```

One query. The COUNT is a correlated subquery, which is efficient for small result sets. For larger ones you might prefer a GROUP BY approach, but this is already orders of magnitude better than 41 round-trips.

**Key insight**: When you project into a DTO inside `.Select()`, EF Core knows you do not need the full tracked entity, and it can inline navigation properties as joins rather than lazy loads. Projection is the single biggest performance lever on read paths.

### Step 4 — Add AsNoTracking for read-only paths

When you load entities and never modify them (a common case for GET endpoints), tracking is pure overhead. EF Core maintains an identity map and state snapshots for every tracked entity. On a list endpoint that returns 100 records, this is 100 entries in the `ChangeTracker` that serve no purpose.

```csharp
var orders = await _db.Orders
    .AsNoTracking()
    .Where(...)
    .ToListAsync();
```

`AsNoTracking` tells EF Core to skip the identity map and state snapshots entirely. The entities are still materialized as C# objects; they just are not registered with the change tracker. Benchmarks typically show 20–40% throughput improvement on heavy read workloads — the exact number varies by entity complexity and result size, so measure your own scenario.

When you use projection (`.Select()` into a DTO), tracking does not apply anyway because you are not materializing tracked entity types. `AsNoTracking` only matters when you load entity instances directly.

### Step 5 — Fix cartesian explosion with AsSplitQuery

When you genuinely need two collection navigations:

```csharp
// Cartesian: one big join, row count multiplies
var orders = await _db.Orders
    .Include(o => o.LineItems)
    .Include(o => o.Notes)
    .Where(o => o.CustomerId == customerId)
    .ToListAsync();

// Split: three separate queries, no row multiplication
var orders = await _db.Orders
    .Include(o => o.LineItems)
    .Include(o => o.Notes)
    .Where(o => o.CustomerId == customerId)
    .AsSplitQuery()
    .ToListAsync();
```

The split query version issues:
1. The main Orders SELECT with a WHERE
2. A JOIN query for LineItems filtered to those order IDs
3. A JOIN query for Notes filtered to those order IDs

No row multiplication. The tradeoff is three round-trips and the possibility of seeing inconsistent data if rows change between queries — acceptable for most UI reads, not acceptable for financial or audit contexts.

You can set split query as the default for your context:

```csharp
options.UseSqlServer(connectionString, o => o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery));
```

Then opt individual queries back into single-query mode with `.AsSingleQuery()` when you need the consistency guarantee.

### Step 6 — Identify the hot path that Dapper should own

After fixing the N+1 and cartesian issues with EF Core, look at your query plan for the most-called, most-latency-sensitive endpoints. If an endpoint:

- Returns a flat projection (no object graph, no navigations)
- Requires a complex join or aggregation that EF Core translates poorly
- Is called thousands of times per minute
- Needs to stay under a tight latency SLA

...then Dapper is the right tool. Write the SQL yourself, get the plan you intend, and keep EF Core for the write side and the less-critical reads.

```mermaid
flowchart TD
    Q{"Flat projection, poor EF translation,<br/>high call volume, or tight latency SLA?"}
    Q -->|yes| D[Move this read to Dapper]
    Q -->|no| E[Keep it on EF Core]
```

*Any one of those conditions is reason enough to hand the query to Dapper.*

---

## Produce the Artifact

Build this in a test project or a minimal API alongside your EF Core context from L07.

### The domain

```csharp
// Entities (already mapped in your DbContext from L07, or add them now)
public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public Customer Customer { get; set; } = null!;
    public DateTimeOffset PlacedAt { get; set; }
    public List<LineItem> LineItems { get; set; } = new();
    public List<OrderNote> Notes { get; set; } = new();
}

public class Customer { public int Id { get; set; }; public string Name { get; set; } = ""; }
public class LineItem  { public int Id { get; set; }; public int OrderId { get; set; }; public string Sku { get; set; } = ""; public decimal Price { get; set; }; }
public class OrderNote { public int Id { get; set; }; public int OrderId { get; set; }; public string Text { get; set; } = ""; }
```

### Part A — Capture the N+1

1. Seed your database: 50 customers, 10 orders each, 5 line items per order, 3 notes per order. That is 500 orders, 2500 line items, 1500 notes.

2. Enable SQL logging with a counter middleware — wrap `LogTo` with a delegate that increments a static `int QueryCount`.

3. Write the naive method that accesses `order.Customer.Name` in a loop. Run it for one customer (10 orders). Record `QueryCount`.

4. Write the projected method using `.Select()`. Run it. Record `QueryCount`.

Document the before and after counts and the approximate timing difference. The naive version should show 1 + 10 + 10 = 21 queries minimum (or more if you access other navigations). The projected version should show 1.

### Part B — Expose and fix cartesian explosion

1. Write a query that includes both `LineItems` and `Notes` without `AsSplitQuery`. Capture the raw SQL (it will be one query with multiple joins).

2. Seed enough data that the row count matters: 10 orders × 5 items × 3 notes = 150 rows in the result set for 10 order records.

3. Add `AsSplitQuery`. Capture the three separate SQL statements and note the row counts for each.

4. Time both versions. At small scale the difference is subtle; the artifact is the SQL capture and the row-count comparison, not necessarily a dramatic speedup.

### Part C — The Dapper handoff

Identify a reporting query: "Give me, for each customer, their total spend and their most recent order date." This is a group-by aggregation across two tables. Write it as EF Core LINQ first:

```csharp
// EF Core version
var report = await _db.Orders
    .GroupBy(o => new { o.CustomerId, o.Customer.Name })
    .Select(g => new CustomerSpendDto(
        g.Key.CustomerId,
        g.Key.Name,
        g.Sum(o => o.LineItems.Sum(l => l.Price)),  // watch the translation here
        g.Max(o => o.PlacedAt)
    ))
    .ToListAsync();
```

Capture the generated SQL. Inspect it. Is the translation correct? Does it compute the line item sum in SQL or pull rows to the client? Does it produce a nested subquery or a double GROUP BY?

Now write the same query as Dapper:

```csharp
// Dapper version — install Dapper NuGet package
using Dapper;

public async Task<List<CustomerSpendDto>> GetCustomerSpendReport(SqlConnection conn)
{
    const string sql = """
        SELECT
            c.Id           AS CustomerId,
            c.Name,
            SUM(li.Price)  AS TotalSpend,
            MAX(o.PlacedAt) AS LastOrderDate
        FROM Customers c
        INNER JOIN Orders o    ON o.CustomerId = c.Id
        INNER JOIN LineItems li ON li.OrderId  = o.Id
        GROUP BY c.Id, c.Name
        ORDER BY TotalSpend DESC
        """;

    var rows = await conn.QueryAsync<CustomerSpendDto>(sql);
    return rows.ToList();
}
```

Time both. The written justification you must produce:

> "I switched this endpoint to Dapper because the EF Core translation of the nested `.Sum()` across a navigation collection generated [describe what you saw — e.g., a correlated subquery per order rather than a single join-and-aggregate]. The Dapper version uses a single join with one GROUP BY, matches the query plan I intend, and executes in [X ms] vs [Y ms] for the EF Core version on [N rows]. The write paths for this domain remain on EF Core because the change-tracking and concurrency token benefits outweigh the overhead there. This endpoint is read-only and called on every dashboard load, making it the right candidate for the handoff."

This written justification is the artifact. Not the code — the decision, backed by evidence.

---

## Pitfalls

### Pitfall 1: Trusting Include without looking at the SQL

**Mistake**: Adding `.Include(o => o.Customer)` and assuming the problem is solved.

**Reality**: Include only prevents lazy loading. If you also have `.Include(o => o.LineItems)` and `.Include(o => o.Notes)`, you may have introduced cartesian explosion that is worse than the original N+1 for large collections.

**Fix**: Always capture the SQL after adding includes. Count the rows in the result set, not just the query count.

---

### Pitfall 2: Materializing before filtering

```csharp
// WRONG — loads all orders into memory, then filters in C#
var recent = (await _db.Orders.ToListAsync())
    .Where(o => o.PlacedAt > cutoff)
    .Take(20);
```

The `ToListAsync()` executes the query before `Where` and `Take` can be translated. EF Core has no way to add those clauses to SQL because you already materialized the full result.

**Fix**: Keep the full chain as `IQueryable<T>` until you call the final materializing method. Every operator applied to an `IQueryable` is appended to the expression tree, not executed immediately.

```csharp
// CORRECT — the WHERE and TOP are in SQL
var recent = await _db.Orders
    .Where(o => o.PlacedAt > cutoff)
    .Take(20)
    .ToListAsync();
```

---

### Pitfall 3: Client evaluation hiding behind a method call

```csharp
// This may not translate — depends on the method
.Where(o => o.GetEffectiveStatus() == "Active")
```

`GetEffectiveStatus()` is a C# method on the entity. EF Core cannot call C# methods in SQL. In EF Core 3+, this throws at runtime with a helpful message. But if you wrap it inside a navigation or a less-obvious expression, the error message can be cryptic.

**Fix**: Keep predicates to simple property accesses, comparisons, and EF.Functions. If you need complex logic, compute the discriminating value before the query and pass it in as a parameter, or use a database computed column or view.

---

### Pitfall 4: Forgetting AsNoTracking on list endpoints

**Mistake**: Using entity-returning queries (`ToListAsync<Order>()`) for read-only API responses without `AsNoTracking`.

**Cost**: Every entity is registered in the `ChangeTracker`. On a list endpoint returning 200 entities, you pay for 200 state snapshots that will never be used. Under load this adds measurable GC pressure and CPU cost.

**Fix**: Apply `AsNoTracking()` to every query that does not intend to modify entities, or configure `QueryTrackingBehavior.NoTracking` as the context default and opt individual write-path queries back in with `AsTracking()`.

---

### Pitfall 5: AsSplitQuery on a query inside a transaction boundary expecting consistency

**Mistake**: Enabling split queries globally and forgetting that the three SELECT statements run independently. If a concurrent write commits between query 1 and query 3, you can read a partially-updated order graph.

**Fix**: For queries that require point-in-time consistency, use `.AsSingleQuery()` explicitly, or wrap in a `SERIALIZABLE` or `SNAPSHOT` transaction. Document the decision — this is a tradeoff, not a bug.

---

### Pitfall 6: Switching to Dapper for the wrong reasons

**Mistake**: Reaching for Dapper the moment a query is slightly complex, before looking at what EF Core actually generates.

**Reality**: EF Core's translation has improved substantially across versions. Many queries that once required raw SQL now translate cleanly. Switching to Dapper adds a maintenance cost — raw SQL strings, manual mapping, schema-rename blindspots.

**Fix**: Look at the SQL first. If EF Core generates something reasonable, keep it. Switch to Dapper only when you have captured evidence that the translation is wrong or the overhead is measurable. Your justification for the switch should cite specific generated SQL and timing numbers.

---

### Pitfall 7: Using sensitive data logging in production

```csharp
options.EnableSensitiveDataLogging(); // logs actual parameter values
```

This will log user IDs, order amounts, customer names — anything passed as a query parameter — to your logging infrastructure. In production, this is a data leak.

**Fix**: `EnableSensitiveDataLogging` is for development only. Gate it on environment:

```csharp
if (builder.Environment.IsDevelopment())
    options.EnableSensitiveDataLogging();
```

---

## Terms Used

**IQueryable\<T\>**: An interface representing a composable, lazily-evaluated query whose expression tree has not yet been sent to the data source. Contrasted with `IEnumerable<T>`, which evaluates locally.

**Expression tree**: A data structure that represents code (predicates, projections) as inspectable objects rather than compiled IL. EF Core walks the expression tree to generate SQL.

**Materialization**: The act of executing a query and converting database rows into C# objects. Triggered by `ToListAsync`, `FirstOrDefaultAsync`, `foreach`, and similar calls.

**Eager loading**: Fetching related entities in the same database operation as the root entity, typically via `.Include()`. The data comes in one query (or a small fixed number of split queries).

**Lazy loading**: Automatically fetching a related entity when its navigation property is first accessed. Requires proxy configuration. The leading cause of N+1 query problems.

**Explicit loading**: Manually fetching related entities for a specific tracked entity via `db.Entry(entity).Collection(...).LoadAsync()`. Fine-grained but requires the entity to already be in memory.

**N+1 problem**: A query pattern where one query fetches N root records, then N additional queries fetch related data for each root — totaling N+1 queries instead of 1.

**Cartesian explosion**: The result of joining multiple one-to-many relationships in a single SQL query, causing row count to multiply (M × N × P) even though the actual data is M + N + P records.

**AsSplitQuery**: An EF Core directive that breaks a multi-collection Include into separate SQL queries instead of one large join, avoiding cartesian explosion at the cost of multiple round-trips.

**AsNoTracking**: Disables EF Core's change tracking for a query, eliminating the identity map and state snapshot overhead for entities that will not be modified.

**Projection**: Mapping a query result to a specific shape — typically a DTO — using `.Select()`. When done inside `IQueryable`, the projection is translated to SQL column selection, enabling joins and aggregations to execute on the database rather than in C# memory.

**Client evaluation**: Executing part of a query predicate or projection in application memory after fetching data from the database, because the expression could not be translated to SQL. Can cause full table scans.

**Query plan**: The execution strategy the database engine selects for a given SQL statement. Plans are cached by parameterized query text; unique SQL strings (e.g., inlined literal values) bypass the cache.

**Parameterization**: Replacing literal values in SQL with named parameters (`@p0`, `@p1`). Enables plan caching and prevents SQL injection.

**Dapper**: A lightweight micro-ORM for .NET. Provides strongly-typed mapping from SQL result sets to C# objects without the query translation layer. You write SQL; Dapper maps rows to objects.

**Change tracker**: The EF Core subsystem that records the state (Added, Modified, Deleted, Unchanged) of every tracked entity, enabling automatic UPDATE/INSERT/DELETE generation on `SaveChanges`.

**Correlated subquery**: A SQL subquery that references columns from the outer query, re-evaluated for each outer row. Can be efficient for small result sets but becomes a table scan per row at scale.

---

## Going Deeper

**Query interception and diagnostics**: EF Core exposes `IDbCommandInterceptor`, which lets you capture every command before and after execution in production without changing application logging level. This is the foundation for slow-query alerting. Study `SaveChangesInterceptor` too — it gives you the same hook on the write side.

**Compiled queries**: For hot paths that run thousands of times per second, EF Core's expression-tree compilation overhead becomes measurable. `EF.CompileAsyncQuery(...)` pre-compiles the expression tree once and reuses the result, saving the translation cost on every invocation.

**Global query filters**: `.HasQueryFilter(e => !e.IsDeleted)` adds a WHERE clause to every query on that entity type without you needing to repeat it. Powerful for soft-delete and multi-tenancy — but also a source of subtle bugs if you forget the filter exists and wonder why a record seems missing. Always pair with documentation in the DbContext.

**Execution strategies and retry**: For transient failures (connection resets, deadlocks), EF Core's `IExecutionStrategy` interface wraps queries in retry logic. SQL Server's `EnableRetryOnFailure` configures this. Understand how it interacts with explicit transactions — a retry that re-runs a transaction is only safe if the transaction is idempotent.

**Raw SQL in EF Core**: You do not have to leave EF Core entirely to write SQL. `dbContext.Orders.FromSqlRaw(...)` returns an `IQueryable<Order>` that you can further compose. `dbContext.Database.ExecuteSqlRawAsync(...)` runs non-query SQL. These let you write the critical SQL yourself while keeping entity mapping and the change tracker.

**Dapper beyond queries**: Dapper also handles multi-mapping (splitting a flat join result into a nested object graph using `splitOn`), multi-result sets via `QueryMultipleAsync`, and stored procedure execution. When you move a hot path to Dapper, learn these patterns to avoid hand-rolling mapping logic.

**The next rung — L09: The Runtime, GC, and Performance**: Now that you can see and fix database-level performance problems, the next layer is the runtime itself. L09 is about what happens in memory and on CPU between the query returning and the response going out: allocation patterns, GC pressure, pooling, and `Span<T>` / `Memory<T>` for zero-copy processing. The discipline is the same — measure first, name what is allocating, prove the fix with benchmarks — applied to C# process internals rather than SQL round-trips.
