# C# / .NET Cheatsheet

## The one screen

```csharp
// ---- nullable reference types (enabled by default in new projects) ----
string? maybe = null;          // ? = allowed to be null
string real = maybe!;          // ! = null-forgiving, "trust me" (no runtime check)
if (maybe is not null) real = maybe;   // flow analysis narrows after a check

// ---- records vs classes vs structs ----
record Point(int X, int Y);                 // reference type, value equality, immutable by default
record struct Vec(double X, double Y);       // value type + value equality
class Box { public int N; }                  // reference type, identity equality
readonly struct Money(decimal amt) { public decimal Amt { get; } = amt; }  // value type, copied on assignment
var p2 = p with { X = 5 };                   // non-destructive mutation

// ---- pattern matching / switch expressions ----
string Describe(object o) => o switch
{
    int n when n < 0  => "negative",
    int n             => $"int {n}",
    string { Length: 0 } => "empty string",
    (0, 0)            => "origin",             // tuple pattern
    Point { X: > 0 } p => $"right of axis: {p}", // property pattern
    null              => "null",
    _                 => "other"
};

// ---- LINQ (deferred until enumerated) ----
var query = items.Where(x => x.Active).Select(x => x.Name);   // nothing runs yet
var list = query.ToList();                                     // runs now
var q2 = from x in items where x.Active select x.Name;         // query syntax, same thing

// ---- async/await ----
async Task<int> FetchAsync()
{
    using var client = new HttpClient();
    var res = await client.GetStringAsync(url);   // frees the thread while waiting
    return res.Length;
}                                                    // async void ONLY for event handlers

// ---- generics with constraints ----
T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) > 0 ? a : b;

// ---- interfaces / abstract classes ----
interface IShape { double Area(); }
abstract class ShapeBase { public abstract double Area(); protected string Tag = "shape"; }

// ---- disposal ----
using var conn = new SqlConnection(cs);   // Dispose() called at end of scope, even on throw
```

**Three answers that separate senior from junior:** LINQ queries are lazily evaluated — a `Where`/`Select` chain re-runs against the source every time you enumerate it, which silently duplicates DB queries or produces different results if the source mutates in between; `async void` swallows exceptions (they crash the process instead of being catchable) and should only exist on top-level event handlers, everything else returns `Task`; and structs are copied by value on assignment/pass/return, so mutating a struct field through a property or a `foreach` variable is either a compile error or a silent no-op on a throwaway copy.

---

*Full reference below.*

## Nullable reference types

```csharp
#nullable enable                 // project-wide via <Nullable>enable</Nullable> in .csproj

string? name = null;             // reference type explicitly nullable
string city = "Philly";          // non-null by default — compiler warns if you assign null

string Greet(string? n) => n is null ? "hi stranger" : $"hi {n}";
string Greet2(string? n) => $"hi {n ?? "stranger"}";
var len = name?.Length ?? 0;     // null-conditional + coalesce
var forced = name!;              // null-forgiving operator — suppresses the warning, no runtime check
```

NRT is a compile-time warning system, not a runtime guarantee — `!` and casts can still produce a `NullReferenceException`.

## Value types vs reference types

| | Value type (`struct`) | Reference type (`class`) |
|---|---|---|
| Storage | inline (stack, or inline in containing object) | heap, variable holds a reference |
| Assignment | copies the whole value | copies the reference |
| Default | `default` gives zeroed fields | `default` gives `null` |
| Equality (`==`) | bitwise/member by default | reference identity unless overridden |
| Passed to methods | copied unless `ref`/`in`/`out` | reference copied (still points to same object) |

```csharp
struct P { public int X; }
class C { public int X; }

void Mutate(P p) => p.X = 99;    // mutates a COPY — caller's P unchanged
void Mutate(C c) => c.X = 99;    // mutates the shared object — caller sees the change

void MutateRef(ref P p) => p.X = 99;  // ref/in/out avoid the struct copy
```

## Records & structs

```csharp
record Point(int X, int Y);                    // reference type
record Point3(int X, int Y, int Z) : Point(X, Y);  // inheritance (records only)

record struct Vec(double X, double Y);          // value type, same record features
readonly record struct ReadonlyVec(double X, double Y);  // immutable value type

var a = new Point(1, 2);
var b = new Point(1, 2);
a == b;                    // true — records compare by VALUE, not reference
var c = a with { Y = 9 };  // non-destructive copy-and-mutate
a.ToString();              // "Point { X = 1, Y = 2 }" — auto-generated

record Person
{
    public required string Name { get; init; }   // required + init: must be set at construction, then immutable
    public int Age { get; init; }
}
```

`record` = reference type + compiler-generated value equality, `ToString`, deconstruction, and `with`. `record struct` gets the same features on a value type. Plain `class`/`struct` get none of that for free.

## Pattern matching & switch expressions

```csharp
// switch statement pattern matching
switch (shape)
{
    case Circle { Radius: > 0 } c: return c.Radius * c.Radius * Math.PI;
    case Rectangle(var w, var h): return w * h;   // positional pattern (needs Deconstruct)
    case null: throw new ArgumentNullException();
    default: throw new NotSupportedException();
}

// switch expression — returns a value, exhaustiveness-checked-ish (warns, doesn't error)
var area = shape switch
{
    Circle c => c.Radius * c.Radius * Math.PI,
    Rectangle(var w, var h) => w * h,
    _ => throw new NotSupportedException()
};

// pattern combinators
x is > 0 and < 100        // relational + logical
x is 1 or 2 or 3
x is not null
list is [var first, .., var last]   // list pattern (C# 11+)
```

## LINQ

```csharp
// method syntax
items.Where(x => x.Active)
     .OrderBy(x => x.Name)
     .Select(x => new { x.Id, x.Name })
     .ToList();

// query syntax — sugar for the same method calls
var q = from x in items
        where x.Active
        orderby x.Name
        select new { x.Id, x.Name };

items.GroupBy(x => x.Category);
items.Join(others, x => x.Id, o => o.ItemId, (x, o) => (x, o));
items.Aggregate(0, (acc, x) => acc + x.Amount);
items.FirstOrDefault(x => x.Active);   // null / default(T) if none, doesn't throw
items.Single(x => x.Id == id);          // throws if zero or more than one match
```

**Deferred execution:** `Where`, `Select`, `OrderBy`, etc. build an iterator — nothing runs until you enumerate (`foreach`, `ToList()`, `ToArray()`, `Count()`, `First()`...). Each enumeration re-runs the whole chain against the source.

```csharp
var q = db.Users.Where(u => u.Active);   // no query sent yet
var count = q.Count();                    // query #1 runs
var list = q.ToList();                    // query #2 runs — same filter, re-executed
```

`IEnumerable<T>` = deferred, in-memory LINQ-to-Objects. `IQueryable<T>` = deferred, translated to SQL by the provider (EF Core) — calling `.ToList()` too late means you filtered in memory instead of the database.

## async / await

```csharp
async Task<string> GetAsync(HttpClient client, string url)
{
    var response = await client.GetAsync(url);       // yields the thread, doesn't block it
    response.EnsureSuccessStatusCode();
    return await response.Content.ReadAsStringAsync();
}

await Task.WhenAll(task1, task2, task3);   // run concurrently, wait for all
await Task.WhenAny(task1, task2);           // wait for the first to finish
var result = await Task.Run(() => CpuBoundWork());   // offload CPU work to the thread pool

try { await RiskyAsync(); }
catch (HttpRequestException ex) { /* handle */ }

// cancellation
async Task DoWorkAsync(CancellationToken ct)
{
    await Task.Delay(1000, ct);   // throws OperationCanceledException if cancelled
    ct.ThrowIfCancellationRequested();
}
```

`Task` = "may complete later, may throw" (like a promise). `async` methods return `Task`, `Task<T>`, or `ValueTask<T>` (avoids an allocation for hot paths that often complete synchronously) — never `void`, except UI/event handlers where the framework requires it.

## Collections

| Type | Notes |
|---|---|
| `List<T>` | resizable array, index access |
| `Dictionary<TKey,TValue>` | hash map, unordered |
| `HashSet<T>` | unique items, O(1) contains |
| `Queue<T>` / `Stack<T>` | FIFO / LIFO |
| `T[]` | fixed-size array |
| `IEnumerable<T>` | read-only, forward-only, possibly deferred |
| `IReadOnlyList<T>` | read-only, indexable, eager |
| `ImmutableList<T>` etc. | `System.Collections.Immutable` — structural sharing, no mutation |

```csharp
var list = new List<int> { 1, 2, 3 };
var dict = new Dictionary<string, int> { ["a"] = 1, ["b"] = 2 };
foreach (var (k, v) in dict) { }         // KeyValuePair deconstructs
dict.TryGetValue("a", out var val);       // no exception on missing key
```

## Generics & constraints

```csharp
class Repo<T> where T : class, IEntity, new()   // reference type, implements IEntity, has parameterless ctor
{
    public T Create() => new T();
}

T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) > 0 ? a : b;

void Print<T>(T item) where T : notnull { }     // excludes nullable value/reference types
```

| Constraint | Meaning |
|---|---|
| `where T : class` | reference type |
| `where T : struct` | value type |
| `where T : new()` | has a public parameterless constructor |
| `where T : BaseClass` | derives from `BaseClass` |
| `where T : IInterface` | implements `IInterface` |
| `where T : notnull` | not `null` (allows non-nullable value or reference types) |

## Interfaces & abstract classes

```csharp
interface IShape
{
    double Area();
    double Perimeter() => 0;   // default interface method — has a body
}

abstract class ShapeBase
{
    protected string Tag = "shape";       // can hold state
    public abstract double Area();         // must be overridden
    public virtual double Perimeter() => 0; // can be overridden
}

class Circle : ShapeBase, IShape
{
    public double Radius;
    public override double Area() => Math.PI * Radius * Radius;
}
```

Interfaces: no state (fields), multiple can be implemented, define a contract. Abstract classes: can hold state and shared implementation, single inheritance only. Use an interface when unrelated types need the same capability; an abstract class when types share an "is-a" relationship and common code.

## Dependency injection & ASP.NET Core lifetimes

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<IClock, SystemClock>();
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
builder.Services.AddDbContext<AppDbContext>(opt => opt.UseSqlServer(connStr));

var app = builder.Build();
```

| Lifetime | New instance per... | Typical use |
|---|---|---|
| `Singleton` | app lifetime — one instance, ever | stateless services, caches, config |
| `Scoped` | HTTP request (or scope) | `DbContext`, per-request state |
| `Transient` | every injection | lightweight, stateless, cheap to construct |

Injecting a `Scoped` service into a `Singleton` is a captive dependency bug — the scoped instance gets pinned for the app's lifetime.

## EF Core basics

```csharp
class AppDbContext : DbContext
{
    public DbSet<User> Users => Set<User>();
    protected override void OnModelCreating(ModelBuilder b)
        => b.Entity<User>().HasIndex(u => u.Email).IsUnique();
}

// change tracking
var user = await db.Users.FindAsync(id);   // tracked
user.Name = "New Name";
await db.SaveChangesAsync();                // UPDATE emitted for tracked, changed entities

// no-tracking for read-only queries — cheaper
var names = await db.Users.AsNoTracking().Select(u => u.Name).ToListAsync();

// migrations (CLI)
// dotnet ef migrations add InitialCreate
// dotnet ef database update
```

`DbContext` is a unit of work — not thread-safe, meant to be short-lived (one per request via `Scoped` DI). Change tracker diffs entity state at `SaveChanges()` time to build the SQL.

## IDisposable / using

```csharp
using var reader = new StreamReader(path);   // Dispose() at end of enclosing scope
using (var conn = new SqlConnection(cs))     // classic block form
{
    conn.Open();
}   // Dispose() called here, even if an exception is thrown

class Resource : IDisposable
{
    public void Dispose() { /* release unmanaged resources */ }
}

await using var stream = new FileStream(path, FileMode.Open);   // IAsyncDisposable
```

## Gotchas

- **Deferred LINQ evaluation.** `IQueryable`/`IEnumerable` chains re-run on every enumeration; calling `.ToList()` too early against EF Core pulls everything into memory before filtering, too late re-queries the DB repeatedly.
- **`async void` swallows exceptions.** They can't be awaited or caught by the caller — they crash the process (or vanish). Use it only for event handlers; everything else returns `Task`.
- **`ConfigureAwait(false)`** on library code avoids resuming on the original `SynchronizationContext` (relevant in UI/ASP.NET Framework apps; largely moot in ASP.NET Core, which has no context, but still cheap insurance in library code).
- **Struct copying.** Passing/assigning/returning a struct copies it. Mutating a struct returned from a property (`list[i].X = 1` on a `List<StructType>`) is a compile error; mutating a `foreach` iteration variable is blocked or silently affects only the copy.
- **String interning.** String literals are interned and compared by value with `==`/`.Equals()`, but `ReferenceEquals` on two separately-constructed equal strings is `false` — don't rely on reference equality for strings.
- **`IDisposable` not disposed** leaks unmanaged resources (file handles, connections). Always `using`; don't rely on the GC/finalizer as a first line of defense.
- **Closures over loop variables** — fixed in modern C# (`foreach` gives a fresh variable per iteration since C# 5), but a `for` loop with `i` still captures one shared variable if you close over `i` directly.
- **Boxing.** Assigning a value type to `object`/an interface allocates on the heap and copies — costly in hot loops (`List<int>` avoids it; `ArrayList` doesn't).
- **`==` on records vs classes.** Records compare by value out of the box; plain classes compare by reference unless you override `Equals`/`GetHashCode`.
- **`DateTime` vs `DateTimeOffset`.** `DateTime.Now`/`.UtcNow` carry no reliable timezone info once serialized; prefer `DateTimeOffset` for anything crossing a boundary.
