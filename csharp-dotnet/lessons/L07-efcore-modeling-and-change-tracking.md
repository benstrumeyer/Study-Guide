# EF Core: Modeling and Change Tracking
> **The invisible notebook**: EF Core watches every object you load, notes every change you make, and flushes exactly the right SQL when you say so — no explicit UPDATE required.

**Tier:** Advanced  ·  **Lesson handle:** Model a small domain with relationships, generate and apply a migration, mutate a tracked entity and save without an explicit `Update` call, then add a second migration for a schema change.

---

## Intuition

Imagine you walk into a library, check out three books, scribble notes in the margins of one, and return them all at the desk. The librarian doesn't ask you which book you changed — she just compares each book against the original record and stamps *only* the changed one as modified before re-shelving. You never had to tell her which one; she already knew.

EF Core's **change tracker** is that librarian. Every entity object you load through a `DbContext` gets registered with a snapshot of its original values. When you call `SaveChanges()`, EF Core walks every tracked object, diffs it against the snapshot, and emits `INSERT`, `UPDATE`, or `DELETE` only for the things that actually changed. You write plain C# property assignments; the framework figures out the SQL.

The `DbContext` itself is the **unit of work**: a short-lived object that represents one logical operation — gather some objects, do your work, save once, throw the context away. This is the shape every real EF Core application uses.

---

## What's actually happening

### The DbContext as unit of work

`DbContext` is both the **session** and the **unit of work**. It holds:

- The **change tracker** — a dictionary keyed by entity identity, storing the entity object and its original-value snapshot.
- References to **`DbSet<T>`** properties, which are the query roots for each entity type.
- Configuration of how C# types map to database tables (the **model**).

A `DbContext` is designed for one request (or one short operation) and then disposal. Holding it for too long accumulates stale snapshots and causes memory pressure. In ASP.NET Core, DI registers it as **scoped** by default, which gives one context per HTTP request — exactly right.

### Entity states

Every tracked entity has a state:

| State | Meaning | What `SaveChanges` emits |
|---|---|---|
| `Detached` | Not tracked at all | Nothing |
| `Unchanged` | Tracked, no property changed | Nothing |
| `Added` | New, will be inserted | `INSERT` |
| `Modified` | One or more properties changed | `UPDATE` |
| `Deleted` | Marked for removal | `DELETE` |

You can read any entity's state with `context.Entry(entity).State`. You can also set it explicitly, which is an escape hatch — but in normal coding you rarely need to.

```mermaid
stateDiagram-v2
    [*] --> Detached
    Detached --> Unchanged: query loads entity
    Detached --> Added: ctx.Add(entity)
    Unchanged --> Modified: property changed<br/>(detected at SaveChanges)
    Added --> Unchanged: SaveChanges<br/>(INSERT emitted)
    Modified --> Unchanged: SaveChanges<br/>(UPDATE emitted)
    Unchanged --> Deleted: ctx.Remove(entity)
    Deleted --> Detached: SaveChanges<br/>(DELETE emitted)
```
*Every tracked entity sits in exactly one state; `SaveChanges` is what moves it and emits the matching SQL.*

### How tracking actually detects changes

When you query through EF Core (e.g., `context.Orders.FirstAsync()`), it:

1. Materializes the C# object.
2. Registers it in the change tracker with a **snapshot** of all property values at that moment.
3. Returns the live object to you.

When you call `SaveChanges()`, EF Core calls `DetectChanges()` internally. This walks every tracked entity, compares current property values against the snapshot, and flips the state from `Unchanged` to `Modified` if anything differs. Because this diff happens at save time, not assignment time, you can do as many assignments as you like between load and save and EF Core still only emits one `UPDATE`.

```mermaid
sequenceDiagram
    participant App as Your code
    participant Ctx as DbContext
    participant Tracker as Change tracker
    participant DB as Database

    App->>Ctx: Authors.FirstAsync()
    Ctx->>DB: SELECT
    DB-->>Ctx: row
    Ctx->>Tracker: register entity + snapshot
    Ctx-->>App: entity (State = Unchanged)
    App->>App: loaded.Bio = "new value"
    Note over Tracker: State still Unchanged,<br/>no diff has run yet
    App->>Ctx: SaveChangesAsync()
    Ctx->>Tracker: DetectChanges()
    Tracker->>Tracker: compare current vs snapshot
    Tracker-->>Ctx: State = Modified
    Ctx->>DB: UPDATE
    Ctx->>Tracker: reset snapshot, State = Unchanged
```
*The diff happens at `SaveChanges` time, not at the moment of assignment.*

> **Performance note**: `DetectChanges` is O(n) over tracked entities. If you load thousands of objects in a single context and never intend to save them, tell EF Core to skip tracking: `context.Orders.AsNoTracking().ToListAsync()`. Read-only queries are significantly faster with `AsNoTracking`.

### The model and mapping

EF Core builds a **model** — an in-memory description of how your C# types map to tables, columns, keys, relationships, and constraints. It does this once at startup via the `OnModelCreating` override in your `DbContext`, using a combination of:

- **Conventions** — EF Core infers a lot automatically (e.g., a property named `Id` or `<TypeName>Id` becomes the primary key, a `List<T>` navigation property implies a one-to-many relationship).
- **Data annotations** — attributes like `[Required]`, `[MaxLength(200)]`, `[ForeignKey("AuthorId")]`.
- **Fluent API** — explicit configuration via `modelBuilder.Entity<T>()` inside `OnModelCreating`. This is the most powerful and least ambiguous approach.

Conventions handle the obvious cases. Use the fluent API for anything non-obvious: composite keys, owned types, table splitting, precision on decimals, cascade delete behaviour.

### Relationships and loading strategies

EF Core has three ways to load related data:

**Eager loading** — fetch related data in the same query using `.Include()`:
```csharp
var order = await context.Orders
    .Include(o => o.Lines)
        .ThenInclude(l => l.Product)
    .FirstAsync(o => o.Id == id);
```
This generates a `JOIN` (or a second query for collections, depending on the version and configuration). You get all data in one round-trip. Use this when you know upfront which relations you need.

**Explicit loading** — load a navigation property on demand after the entity is already in memory:
```csharp
await context.Entry(order).Collection(o => o.Lines).LoadAsync();
```
Use this when you conditionally need related data and want to avoid the join when it's not needed.

**Lazy loading** — navigations load automatically the moment you access them. Requires either proxies or a special interception setup. It is convenient but dangerous in a web context because it hides N+1 query bugs — each navigation access becomes a round-trip. This lesson does not use lazy loading; treat it as a feature to understand before enabling.

```mermaid
flowchart TD
    Q{"Do you know upfront<br/>which relations you need?"}
    Q -->|Yes| Eager["Eager loading<br/>.Include() / .ThenInclude()<br/>one round-trip"]
    Q -->|No, only sometimes| Explicit["Explicit loading<br/>context.Entry(x).Collection(...).LoadAsync()<br/>load on demand"]
    Q -->|"Neither<br/>(want it automatic)"| Lazy["Lazy loading<br/>loads on first access<br/>hides N+1 bugs, not used in this lesson"]
```
*Pick the loading strategy by how much you already know about what you'll need.*

### Migrations as schema evolution

A **migration** is a pair of C# methods — `Up()` and `Down()` — that describe a forward and backward schema change. The EF Core tooling (`dotnet ef migrations add`) diffs the current model against the last recorded model snapshot and generates these methods automatically. `dotnet ef database update` applies pending migrations using a `__EFMigrationsHistory` table to track what has already run.

The workflow is:
1. Change your C# model (add a property, add an entity, change a relationship).
2. `dotnet ef migrations add <Name>` — generates the migration.
3. Inspect the generated file.
4. `dotnet ef database update` — applies it.

Never edit the model snapshot file by hand. Edit only your entity classes and the migration files themselves if you need to adjust the generated SQL.

---

## The workflow (copy this)

### Prerequisites

```bash
dotnet new webapi -n BookstoreApi
cd BookstoreApi
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet tool install --global dotnet-ef   # if not already installed
```

### Step 1 — Define your domain entities

Create a `Domain/` folder with three files.

**Domain/Author.cs**
```csharp
namespace BookstoreApi.Domain;

public class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Bio { get; set; }

    public List<Book> Books { get; } = [];
}
```

**Domain/Book.cs**
```csharp
namespace BookstoreApi.Domain;

public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int AuthorId { get; set; }

    public Author Author { get; set; } = null!;
    public List<BookTag> Tags { get; } = [];
}
```

**Domain/BookTag.cs**
```csharp
namespace BookstoreApi.Domain;

public class BookTag
{
    public int Id { get; set; }
    public string Tag { get; set; } = string.Empty;
    public int BookId { get; set; }

    public Book Book { get; set; } = null!;
}
```

This gives us: one `Author` has many `Book`s, one `Book` has many `BookTag`s.

### Step 2 — Create the DbContext

**Data/BookstoreContext.cs**
```csharp
using BookstoreApi.Domain;
using Microsoft.EntityFrameworkCore;

namespace BookstoreApi.Data;

public class BookstoreContext : DbContext
{
    public BookstoreContext(DbContextOptions<BookstoreContext> options)
        : base(options) { }

    public DbSet<Author> Authors => Set<Author>();
    public DbSet<Book>   Books   => Set<Book>();
    public DbSet<BookTag> Tags   => Set<BookTag>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Author>(e =>
        {
            e.HasKey(a => a.Id);
            e.Property(a => a.Name).IsRequired().HasMaxLength(200);
            e.Property(a => a.Bio).HasMaxLength(2000);
        });

        modelBuilder.Entity<Book>(e =>
        {
            e.HasKey(b => b.Id);
            e.Property(b => b.Title).IsRequired().HasMaxLength(300);
            e.Property(b => b.Price).HasColumnType("decimal(10,2)");

            e.HasOne(b => b.Author)
             .WithMany(a => a.Books)
             .HasForeignKey(b => b.AuthorId)
             .OnDelete(DeleteBehavior.Cascade);
        });

        modelBuilder.Entity<BookTag>(e =>
        {
            e.HasKey(t => t.Id);
            e.Property(t => t.Tag).IsRequired().HasMaxLength(50);

            e.HasOne(t => t.Book)
             .WithMany(b => b.Tags)
             .HasForeignKey(t => t.BookId)
             .OnDelete(DeleteBehavior.Cascade);
        });
    }
}
```

### Step 3 — Register the context in DI

In **Program.cs**, add before `builder.Build()`:

```csharp
builder.Services.AddDbContext<BookstoreContext>(opts =>
    opts.UseSqlite("Data Source=bookstore.db"));
```

### Step 4 — Generate the first migration

```bash
dotnet ef migrations add InitialCreate
```

Inspect the generated file in `Migrations/`. You should see `CreateTable` calls for `Authors`, `Books`, and `Tags`, with foreign key constraints. Look at the snapshot file — this is what EF Core diffs against next time.

```bash
dotnet ef database update
```

The `bookstore.db` file now exists with the three tables and a `__EFMigrationsHistory` row.

### Step 5 — Demonstrate the change tracker (the core artifact)

Create a minimal endpoint — or a quick console block — that proves a tracked mutation saves without an explicit `Update` call:

**Program.cs** (after `var app = builder.Build();`, before `app.Run()`):

```csharp
// Seed + demonstrate change tracking
using (var scope = app.Services.CreateScope())
{
    var ctx = scope.ServiceProvider.GetRequiredService<BookstoreContext>();

    // --- Seed if empty ---
    if (!ctx.Authors.Any())
    {
        var author = new Author { Name = "Ursula K. Le Guin", Bio = "Science fiction author." };
        ctx.Authors.Add(author);

        var book = new Book { Title = "The Left Hand of Darkness", Price = 12.99m, Author = author };
        ctx.Books.Add(book);

        ctx.Tags.Add(new BookTag { Tag = "sci-fi", Book = book });
        ctx.Tags.Add(new BookTag { Tag = "classic", Book = book });

        await ctx.SaveChangesAsync();
        Console.WriteLine($"Seeded. Author Id={author.Id}, Book Id={book.Id}");
    }

    // --- Change-tracker demonstration ---
    // Load the author through a tracking query (default)
    var loaded = await ctx.Authors.FirstAsync();

    // Inspect state before mutation
    var entryBefore = ctx.Entry(loaded);
    Console.WriteLine($"State before change: {entryBefore.State}"); // Unchanged

    // Mutate — no ctx.Update() call, no explicit state assignment
    loaded.Bio = "Winner of multiple Hugo and Nebula awards.";

    // State has NOT flipped yet — DetectChanges hasn't run
    Console.WriteLine($"State immediately after assignment: {entryBefore.State}"); // Still Unchanged

    // SaveChanges internally calls DetectChanges, which diffs and flips the state
    await ctx.SaveChangesAsync();

    // After save, the entity is back to Unchanged with the new snapshot
    Console.WriteLine($"State after SaveChanges: {entryBefore.State}"); // Unchanged again
    Console.WriteLine("Bio updated with no explicit Update call — change tracker did it.");
}
```

Run the app: `dotnet run`. Watch the console output confirm the state transitions.

### Step 6 — Add a second migration for a schema change

The product owner wants an `ISBN` field on `Book`. Add it:

**Domain/Book.cs** — add one property:
```csharp
public string? Isbn { get; set; }
```

**Data/BookstoreContext.cs** — add mapping inside the `Book` entity configuration:
```csharp
e.Property(b => b.Isbn).HasMaxLength(20);
```

Generate and apply the migration:
```bash
dotnet ef migrations add AddIsbnToBook
dotnet ef database update
```

Open the new migration file. You should see a single `AddColumn` call for `Isbn` on the `Books` table, and its `Down()` should have `DropColumn`. The first migration is untouched. This is the schema-evolution workflow: each migration is an incremental, reversible unit.

---

## Produce the artifact

Your deliverable has four observable proofs:

**Proof 1 — Relationships exist in the schema.** Open the SQLite file (e.g., with the VS Code SQLite extension or DB Browser for SQLite). Confirm `Books` has an `AuthorId` column with a foreign key to `Authors`, and `Tags` has a `BookId` column. Confirm cascade delete is set.

**Proof 2 — First migration applied cleanly.** `__EFMigrationsHistory` has one row: `InitialCreate`.

**Proof 3 — Change tracker demo.** Console output shows:
```
State before change: Unchanged
State immediately after assignment: Unchanged
State after SaveChanges: Unchanged
Bio updated with no explicit Update call — change tracker did it.
```
The second line (`Unchanged` after assignment) is the key insight: the diff happens at save time, not at assignment time. If you queried the database directly after `SaveChangesAsync`, the `Bio` column would have the new value.

**Proof 4 — Second migration applied cleanly.** `__EFMigrationsHistory` now has two rows. The `Books` table has an `Isbn` column. The first migration's files are unchanged.

---

## Pitfalls

### Pitfall 1: Using the same DbContext across requests

`DbContext` is not thread-safe and accumulates tracked objects over its lifetime. If you register it as a **singleton**, every request shares one instance. Concurrent requests corrupt each other's tracked state, and the context never releases its object graph. It should always be **scoped** (one per request in web apps).

**Fix:** Let ASP.NET Core DI do the right thing — `AddDbContext` registers it as scoped by default. Never call `services.AddSingleton<BookstoreContext>()`.

### Pitfall 2: Calling `ctx.Update(entity)` on an already-tracked entity

`ctx.Update(entity)` forcibly marks **every** property as `Modified`, not just the ones that changed. This emits an `UPDATE` that overwrites every column — including ones you never touched — and can clobber concurrent writes to other fields.

**Fix:** Load through a tracking query, mutate only what you need, and call `SaveChanges`. Let the change tracker do the diff. Reserve `ctx.Update()` for disconnected scenarios where you receive a detached entity from outside (e.g., from a PUT request body) and truly want to overwrite the full record — and even then, consider `ExecuteUpdate` for targeted column updates.

### Pitfall 3: `AsNoTracking` on a query you then try to save

If you load an entity with `.AsNoTracking()`, EF Core does not register it in the change tracker. Mutating it and calling `SaveChanges()` does nothing — no UPDATE is emitted, no error is thrown.

**Fix:** Only use `AsNoTracking` for read-only queries. If you need to save changes, either use a tracking query or re-attach the entity via `ctx.Attach(entity)` and manually set state.

### Pitfall 4: N+1 queries from not using Include

```csharp
var books = await ctx.Books.ToListAsync();
foreach (var b in books)
{
    Console.WriteLine(b.Author.Name); // Each access hits the database — N extra queries
}
```

Without `.Include(b => b.Author)`, accessing `b.Author` with lazy loading enabled fires one query per book. Without lazy loading, it throws a `NullReferenceException` because the navigation was never loaded.

**Fix:** `.Include(b => b.Author)` in your initial query. This lesson deliberately omits lazy loading to make this pitfall visible. Always be explicit about what you're loading.

### Pitfall 5: Editing or deleting migration files after they've been applied

If you delete or modify a migration that already ran against a real database, EF Core's model snapshot becomes inconsistent with reality. The next migration will be generated against the wrong baseline and the resulting SQL will be wrong or throw errors.

**Fix:** Never delete applied migrations. If you need to undo one in development, run `dotnet ef database update <PreviousMigrationName>` to roll back, then `dotnet ef migrations remove` to delete the latest migration file cleanly.

### Pitfall 6: Not configuring decimal precision

By convention, EF Core maps `decimal` to a database type without specifying precision, which can cause data loss warnings or errors depending on the provider. For example, SQL Server defaults to `decimal(18,2)` but SQLite stores numbers without scale enforcement.

**Fix:** Always configure precision explicitly: `.HasColumnType("decimal(10,2)")` in the fluent API, or use `.HasPrecision(10, 2)` (available in recent EF Core versions). Verify the generated migration SQL matches your intent.

### Pitfall 7: Forgetting to inspect generated migrations

The tooling is not infallible. If your model is ambiguous (two navigation properties between the same types, for instance), EF Core may generate unexpected foreign keys or drop columns it shouldn't.

**Fix:** Treat generated migrations the same way you treat generated code: always read them before applying. They are C# files you own and can edit. If the `Up()` method does something wrong, fix it before running `database update`.

---

## Terms used

**Change tracker** — The internal EF Core component that registers every tracked entity and its original-value snapshot, then diffs at `SaveChanges` time to determine what SQL to emit.

**DbContext** — The central class in EF Core: both the session (connection, transaction) and the unit of work (accumulate changes, flush once). Scoped to one logical operation.

**DbSet\<T\>** — A query root inside a `DbContext` that represents a table. You write LINQ against `DbSet<T>` to build database queries.

**DetectChanges** — The internal method (called automatically by `SaveChanges`) that walks tracked entities, compares current vs. snapshot values, and flips entity states accordingly.

**Entity state** — The lifecycle label EF Core assigns to each tracked object: `Detached`, `Unchanged`, `Added`, `Modified`, or `Deleted`.

**Eager loading** — Loading a navigation property in the same query via `.Include()` / `.ThenInclude()`.

**Explicit loading** — Loading a navigation property on demand after the root entity is already in memory, via `context.Entry(entity).Collection(...).LoadAsync()` or `.Reference(...).LoadAsync()`.

**Lazy loading** — Navigation properties load automatically on first access. Convenient but hides N+1 bugs; requires extra setup and should be enabled deliberately.

**Migration** — A pair of C# `Up()` / `Down()` methods representing one incremental, reversible schema change. Generated by the EF Core tooling from the model diff.

**Model** — EF Core's in-memory description of how C# types map to database tables, columns, keys, and relationships. Built once at startup from conventions, data annotations, and fluent API configuration.

**Model snapshot** — The `*ModelSnapshot.cs` file generated alongside migrations. Records the full model as of the last migration so the next diff is correct. Never edit by hand.

**OnModelCreating** — The `DbContext` override where you write fluent API configuration. Called once during model construction.

**Owned type** — An entity type that belongs to a parent and has no independent identity (e.g., an address embedded in a customer). Configured with `.OwnsOne()` / `.OwnsMany()`.

**Unit of work** — A pattern: gather changes across multiple operations, then flush to the database once in a single transaction. `DbContext` is EF Core's built-in implementation.

**`AsNoTracking()`** — A query modifier that tells EF Core not to register the returned entities in the change tracker. Faster for read-only queries; those entities cannot be saved implicitly.

**`SaveChanges` / `SaveChangesAsync`** — The flush method. Calls `DetectChanges`, opens a transaction, emits all pending SQL, commits, and resets entity states to `Unchanged`.

**`__EFMigrationsHistory`** — The table EF Core maintains in the target database to record which migrations have been applied.

---

## Going deeper

This lesson deliberately focused on a small, readable domain so every mechanism was visible. The next natural extensions are:

**Owned types and value objects** — Model an `Address` as part of a `Customer` without giving it its own table. This is where DDD value objects land in EF Core.

**Concurrency tokens** — Add a `[Timestamp]` or `[ConcurrencyCheck]` column so EF Core detects when another process has modified a row between your load and your save, throwing a `DbUpdateConcurrencyException` rather than silently overwriting.

**Interceptors and `SaveChanges` overrides** — Implement audit columns (`CreatedAt`, `UpdatedAt`) centrally by overriding `SaveChangesAsync` and inspecting `ChangeTracker.Entries()` before the flush.

**Table splitting and complex key scenarios** — Map two entity types to one table, or use composite primary keys, both configured entirely through the fluent API.

**Seeding with `HasData`** — Provide static seed data in `OnModelCreating` so migrations include `INSERT` statements for reference data, keeping schema and data in sync.

**What to study next — Rung 8:** Once you trust how EF Core tracks and saves, the next question is *what SQL it's actually generating* and whether that SQL is any good. Rung 8 — "EF Core: Query Translation and Performance Cliffs" — teaches you to capture the generated SQL, identify the patterns that produce N+1 queries or missing indexes, and make the evidence-backed call about when to drop out of LINQ and write raw SQL or switch to Dapper for a given query. The change tracker you now understand is also the source of the most common performance mistake at that level — loading tracked entities at scale — so Rung 7 is the direct prerequisite.
