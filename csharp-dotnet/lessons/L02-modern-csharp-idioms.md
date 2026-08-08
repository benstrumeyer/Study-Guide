# Modern C# Idioms
> **From compiles to reads right**: Reshape older C# into the style current .NET teams actually write.

**Tier:** Novice  ·  **Lesson handle:** Refactor a hand-written mutable DTO-with-Equals class into a record with pattern-matched handling and nullable annotations enabled project-wide, then drive the warning count to zero deliberately rather than by suppressing.

---

## Intuition

Imagine you hire a new developer and hand them a paper form to fill out. The old-style form is a loose sheet — someone can scribble in the margins, cross things out, leave fields blank, and the form itself gives you no clue which fields are mandatory or what the valid values are. You only find out something went wrong later, when processing breaks.

Modern C# idioms are the equivalent of switching to a structured digital form. The fields are typed, the required ones are marked, and once the form is submitted you cannot go back and change it — you have to create a new one. The form's layout itself communicates intent. Someone reading it in six months knows exactly what it means without hunting for a `ToString` override or an `Equals` implementation buried fifty lines down.

That is the shift this lesson covers. You are not learning new language features for novelty's sake. You are learning a cluster of changes — records, nullable annotations, switch expressions, init-only properties — that together let the *shape of your code* carry meaning that previously had to live in documentation or convention.

The refactoring exercise that drives this lesson is deliberately unglamorous: take a real-looking piece of old C# and make it better, one decision at a time, until zero warnings remain and every choice is intentional.

---

## What's actually happening

### Records and value equality

Before records, the default C# class gave you *reference equality*: two separate objects are equal only if they are literally the same object in memory, even if every field is identical. This is almost never what you want for a data-carrying type. So developers wrote `Equals`, `GetHashCode`, and `operator ==` by hand — dozens of lines of boilerplate that aged badly and was easy to get subtly wrong.

A `record` is a reference type (a `record class`, to be precise) where the compiler generates all of that for you, based on the properties declared in the primary constructor. Two records are equal if their values are equal, full stop.

```csharp
// Compiler generates Equals, GetHashCode, ==, !=, ToString, and Deconstruct
public record OrderLine(string Sku, int Quantity, decimal UnitPrice);
```

There is also `record struct`, which puts the data on the stack rather than the heap. Reach for `record struct` when the type is small (think: a coordinate pair, a money amount) and you are creating large numbers of them in tight loops. For most DTO-style types, `record class` is the right default.

The `with` expression lets you produce a modified copy without mutating the original:

```csharp
var original = new OrderLine("ABC-1", 5, 9.99m);
var discounted = original with { UnitPrice = 7.99m };
// original is unchanged; discounted is a new instance
```

This is the immutability story: you never mutate; you project. The original record is safe to share across threads, cache, or pass to untrusted code because nothing can surprise you by changing it under your feet.

### Init-only properties

Records give you immutability through their primary constructor. But sometimes you want the object-initializer syntax (`new Foo { Bar = 1 }`) without the type being fully mutable. The `init` accessor is the answer:

```csharp
public class ShippingAddress
{
    public string Street { get; init; } = string.Empty;
    public string City   { get; init; } = string.Empty;
}

// Fine — setting during construction
var addr = new ShippingAddress { Street = "123 Elm", City = "Portland" };

// Compiler error — mutation after construction
addr.Street = "456 Oak"; // CS8852
```

`init` properties are settable in an object initializer or `with` expression, but become read-only the moment the object has been fully constructed. Records use `init` internally for their auto-generated properties; you use `init` explicitly when you need the initializer syntax on a plain class.

### Nullable reference types

Before C# 8, every reference type could hold `null` by default. This was the source of the most common runtime exception in .NET history: `NullReferenceException`. The type system had no way to express "this can be null" versus "this must never be null" — both were just `string`.

Nullable reference types (NRT) add that expressiveness at the type system level. When you enable the feature — via `<Nullable>enable</Nullable>` in your project file — the compiler tracks null state through your code and warns you at every point where a `null` might slip through unguarded.

The syntax uses `?` to annotate a type as nullable:

```csharp
string  name   = "Alice";   // non-nullable — compiler expects this never to be null
string? middle = null;      // explicitly nullable — null is fine here
```

The key word is *warns*, not *errors*. The feature is a static analysis layer, not a runtime guard. A `string` annotated as non-nullable can still receive `null` at runtime if the null originates from a library that has no NRT annotations, from reflection, or from a deliberate unsafe cast. The warnings are your early-warning system; they are not a proof of safety.

When you enable NRT project-wide on an existing codebase, you typically get a flood of warnings. The discipline this lesson teaches is to process each warning as a *question*, not an annoyance. For every warning, ask:

- Can this actually be null here? If yes, annotate the type as `T?` and handle the null case.
- Should this never be null? Then add a guard (`ArgumentNullException.ThrowIfNull`, a `??` fallback, or a `!` null-forgiving operator with a comment explaining why you are certain).

```mermaid
flowchart TD
    W["Nullable warning appears"] --> Q1{"Can this value actually be null here?"}
    Q1 -->|Yes| A1["Annotate as T?<br/>and handle the null case"]
    Q1 -->|No, must never be null| Q2{"Guard it"}
    Q2 --> A2["ThrowIfNull, a ?? fallback,<br/>or ! with a justifying comment"]
```

*Every warning is a question, not an annoyance — this is the fork you resolve for each one.*

The null-forgiving operator (`!`) tells the compiler "trust me, this is not null." Use it sparingly and always leave a comment explaining the basis for your certainty. Sprinkling `!` everywhere to silence warnings is the equivalent of disabling the smoke detector because the beeping is annoying.

### Pattern matching and switch expressions

Classic `if`/`else if` chains and `switch` statements work, but they obscure structure. When you are deciding behavior based on the *shape* of data, pattern matching makes that shape explicit in the syntax.

A switch expression returns a value:

```csharp
string Describe(Shape shape) => shape switch
{
    Circle c    => $"Circle with radius {c.Radius}",
    Rectangle r => $"{r.Width} × {r.Height} rectangle",
    _           => "Unknown shape"
};
```

Property patterns let you match on what the data *contains*, not just what type it is:

```csharp
string ClassifyOrder(Order o) => o switch
{
    { Status: OrderStatus.Cancelled }                      => "cancelled",
    { Status: OrderStatus.Shipped, IsExpress: true }       => "express in transit",
    { Status: OrderStatus.Shipped }                        => "standard in transit",
    { Total: > 1000 }                                      => "high-value pending",
    _                                                       => "standard pending"
};
```

```mermaid
flowchart TD
    O["Order o"] --> C1{"Status: Cancelled?"}
    C1 -->|Yes| R1["cancelled"]
    C1 -->|No| C2{"Status: Shipped<br/>and IsExpress?"}
    C2 -->|Yes| R2["express in transit"]
    C2 -->|No| C3{"Status: Shipped?"}
    C3 -->|Yes| R3["standard in transit"]
    C3 -->|No| C4{"Total > 1000?"}
    C4 -->|Yes| R4["high-value pending"]
    C4 -->|No| R5["standard pending"]
```

*Arms are tried top to bottom — the first pattern that matches wins, so order encodes priority.*

Positional patterns work on types that expose a `Deconstruct` method — which records generate automatically:

```csharp
public record Point(int X, int Y);

string Quadrant(Point p) => p switch
{
    (> 0, > 0) => "first",
    (< 0, > 0) => "second",
    (< 0, < 0) => "third",
    (> 0, < 0) => "fourth",
    _          => "on an axis"
};
```

The compiler warns you when a switch expression is not exhaustive — when there are possible inputs that no arm covers. Treat that warning as a prompt to think about what the unhandled case should mean, not as noise to dismiss.

### Expression-bodied members

When a method or property body is a single expression, the fat arrow syntax removes the braces and `return`, reducing visual noise:

```csharp
// Statement-bodied
public string FullName()
{
    return $"{First} {Last}";
}

// Expression-bodied — same semantics, less ceremony
public string FullName() => $"{First} {Last}";
```

This is purely cosmetic — the IL produced is identical. Use it where it genuinely reads better. Avoid forcing multi-step logic into a single expression just to use the syntax; a three-line method with braces is always cleaner than a convoluted one-liner.

---

## The workflow (copy this)

This is the exact sequence to follow when modernizing a piece of C# code. Do it step by step; resist the urge to do everything at once.

**1. Enable NRT in the project file.**

Open the `.csproj` and set:

```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <WarningsAsErrors>CS8600;CS8601;CS8602;CS8603;CS8604</WarningsAsErrors>
</PropertyGroup>
```

`<Nullable>enable</Nullable>` turns on the analysis. The `WarningsAsErrors` line is optional but recommended for a fresh project — it forces you to deal with null warnings immediately rather than accumulating technical debt. On a large existing codebase you may want to omit this line at first and handle warnings in batches.

Run `dotnet build` and note the warning count. Write it down. Your goal is to reach zero.

**2. Convert DTO classes to records.**

For each class that:
- Carries data without behavior
- Has an `Equals`/`GetHashCode` override, or should have one
- Is only set during construction and never mutated afterward

Replace it with a record. Start with the primary constructor form — properties that must always be supplied:

```csharp
// Before
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }

    public override bool Equals(object? obj) { /* ... */ }
    public override int GetHashCode() { /* ... */ }
}

// After
public record Product(int Id, string Name, decimal Price);
```

Build and verify the compiler still accepts every call site. The primary constructor parameters become `init`-only properties — if any code tried to mutate them after construction, you will see a compile error now, which is the point.

**3. Walk every nullable warning.**

`dotnet build 2>&1 | grep warning` (or use the IDE Errors/Warnings pane) to list all nullable warnings. For each one:

- If the field or parameter *can* be null in a valid state, add `?` to the type annotation and update calling code to handle the null case explicitly (null check, `??`, pattern match on null).
- If the field or parameter *must never* be null, add a guard. For method parameters: `ArgumentNullException.ThrowIfNull(param)`. For record primary constructor parameters: add a validation factory method or use `required` properties.
- If you are calling into a library that has no NRT annotations (returns `string` but could actually return `null`), use `!` *with a comment* explaining why you believe it is safe.

Never add `#nullable disable` to silence a file. That is surrendering. Address each warning.

**4. Replace imperative type-dispatching with switch expressions.**

Look for patterns like:

```csharp
if (obj is Circle)
{
    var c = (Circle)obj;
    // ...
}
else if (obj is Rectangle)
{
    // ...
}
```

Or `switch` statements that set a variable and then return it. Collapse these into switch expressions. Use property patterns for conditions on the data inside the type, positional patterns for record deconstruction.

**5. Apply expression-bodied members selectively.**

Once the logic is correct, scan for methods and properties whose bodies are a single `return` statement. Convert those to expression bodies. Stop when readability degrades — a good rule of thumb is that if you cannot read the expression comfortably in one pass, leave the braces.

**6. Final build — confirm zero warnings.**

```
dotnet build --no-incremental
```

Every warning that remains is a decision you have not made yet. Make it. Then stop.

---

## Produce the artifact

Below is the before and after code you will produce during this lesson. Work through the before version, applying each step in the workflow, until you arrive at the after version. Do not paste the after version — produce it yourself.

### Before (your starting point)

Create a new class library project and paste in these three files.

**OrderStatus.cs**
```csharp
namespace Orders;

public enum OrderStatus
{
    Pending,
    Processing,
    Shipped,
    Delivered,
    Cancelled
}
```

**OrderLine.cs**
```csharp
namespace Orders;

// Old-style mutable DTO with hand-written equality
public class OrderLine
{
    public string Sku { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public string Notes { get; set; }  // optional — could be null

    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        Sku = sku;
        Quantity = quantity;
        UnitPrice = unitPrice;
    }

    public decimal LineTotal()
    {
        return Quantity * UnitPrice;
    }

    public override bool Equals(object obj)
    {
        if (obj is OrderLine other)
        {
            return Sku == other.Sku
                && Quantity == other.Quantity
                && UnitPrice == other.UnitPrice;
        }
        return false;
    }

    public override int GetHashCode()
    {
        return HashCode.Combine(Sku, Quantity, UnitPrice);
    }

    public override string ToString()
    {
        return $"{Quantity}x {Sku} @ {UnitPrice:C}";
    }
}
```

**Order.cs**
```csharp
namespace Orders;

public class Order
{
    public int Id { get; set; }
    public string CustomerName { get; set; }
    public List<OrderLine> Lines { get; set; }
    public OrderStatus Status { get; set; }
    public string CancellationReason { get; set; }  // only set if cancelled

    public Order(int id, string customerName)
    {
        Id = id;
        CustomerName = customerName;
        Lines = new List<OrderLine>();
    }

    public decimal Total()
    {
        decimal total = 0;
        foreach (var line in Lines)
            total += line.LineTotal();
        return total;
    }

    public string Describe()
    {
        if (Status == OrderStatus.Cancelled)
            return $"Order {Id} cancelled: {CancellationReason}";
        else if (Status == OrderStatus.Shipped)
            return $"Order {Id} shipped to {CustomerName}";
        else if (Status == OrderStatus.Delivered)
            return $"Order {Id} delivered to {CustomerName}";
        else
            return $"Order {Id} for {CustomerName} ({Status})";
    }
}
```

**Program.cs**
```csharp
using Orders;

var line1 = new OrderLine("SKU-001", 3, 19.99m);
var line2 = new OrderLine("SKU-002", 1, 49.99m);

var order = new Order(42, "Alice");
order.Lines.Add(line1);
order.Lines.Add(line2);
order.Status = OrderStatus.Shipped;

Console.WriteLine(order.Describe());
Console.WriteLine($"Total: {order.Total():C}");
Console.WriteLine($"Lines equal: {line1 == line2}");
```

Enable `<Nullable>enable</Nullable>` and run `dotnet build`. Note the warnings.

---

### After (what you are building toward)

**OrderLine.cs** — record replaces the class; `Notes` is explicitly nullable; `LineTotal` becomes expression-bodied; the hand-written equality and ToString disappear entirely.

```csharp
namespace Orders;

public record OrderLine(string Sku, int Quantity, decimal UnitPrice, string? Notes = null)
{
    public decimal LineTotal() => Quantity * UnitPrice;
}
```

**Order.cs** — `CustomerName` is non-nullable (it is required); `CancellationReason` is explicitly `string?` because it genuinely can be absent; `Describe` becomes a switch expression; `Total` uses LINQ (which you will formalize in L04, but a single `.Sum()` is readable here).

```csharp
namespace Orders;

public record Order(int Id, string CustomerName, OrderStatus Status = OrderStatus.Pending)
{
    // Mutable collection — records can have mutable members, the record itself is value-equal on constructor params
    public List<OrderLine> Lines { get; init; } = [];

    public string? CancellationReason { get; init; }

    public decimal Total() => Lines.Sum(l => l.LineTotal());

    public string Describe() => Status switch
    {
        OrderStatus.Cancelled => $"Order {Id} cancelled: {CancellationReason ?? "no reason given"}",
        OrderStatus.Shipped   => $"Order {Id} shipped to {CustomerName}",
        OrderStatus.Delivered => $"Order {Id} delivered to {CustomerName}",
        _                     => $"Order {Id} for {CustomerName} ({Status})"
    };
}
```

**Program.cs** — `with` expression demonstrates immutable projection.

```csharp
using Orders;

var line1 = new OrderLine("SKU-001", 3, 19.99m);
var line2 = new OrderLine("SKU-002", 1, 49.99m);
var line1Discounted = line1 with { UnitPrice = 14.99m };

var order = new Order(42, "Alice", OrderStatus.Shipped)
{
    Lines = [line1, line2]
};

Console.WriteLine(order.Describe());
Console.WriteLine($"Total: {order.Total():C}");

// Value equality — prints True because Sku/Quantity/UnitPrice/Notes all match
var line1Copy = new OrderLine("SKU-001", 3, 19.99m);
Console.WriteLine($"line1 == line1Copy: {line1 == line1Copy}");

// Demonstrates with-expression — original unchanged
Console.WriteLine($"Discounted unit price: {line1Discounted.UnitPrice:C}");
Console.WriteLine($"Original unit price:   {line1.UnitPrice:C}");
```

Run `dotnet build --no-incremental`. The warning count should be zero. If not, process each remaining warning as described in step 3 of the workflow.

---

## Pitfalls

### Pitfall 1: Using `record` for entities with database identity

Records use value equality across all primary constructor parameters. If you use a record for an EF Core entity, two rows with the same `Id` but in different states will incorrectly compare as equal — and two rows with different `Id`s but identical data will also compare as equal. This is semantically wrong for entities.

**Fix:** Use records for read-side DTOs, API response models, value objects (things like `Money`, `Address`, `DateRange`). Use classes for EF Core entities. The distinction between *value objects* and *entities* is a domain-driven design concept worth learning; for now, the heuristic is: if a row in a database tracks it, use a class.

```mermaid
flowchart TD
    Q{"Does a row in a database track this type?"}
    Q -->|Yes, it has identity| C["Use a class<br/>(reference equality)"]
    Q -->|No, it is a value object or DTO| R["Use a record<br/>(value equality)"]
```

*Same `Id`, different state should not compare equal — that rules out records for entities.*

### Pitfall 2: The `!` null-forgiving operator as a habit

When the nullable warnings first appear, the fastest way to silence them is to append `!` everywhere. This compiles, suppresses the warnings, and tells you nothing useful. It is the moral equivalent of ripping the warning light out of your dashboard.

**Fix:** Treat every `!` as a debt that needs a comment. The comment must say *why* you are certain the value cannot be null at that point. If you cannot write that comment, you are not certain — and you should handle the null case instead.

### Pitfall 3: Mutable collections in records and shallow equality

Records generate value equality for their primary constructor properties, but collection equality checks reference equality for `List<T>` — because `List<T>` does not override `Equals`. So two records with different `List<T>` instances containing identical elements will compare as not equal.

```csharp
var a = new Order(1, "Alice") { Lines = [new OrderLine("X", 1, 5m)] };
var b = new Order(1, "Alice") { Lines = [new OrderLine("X", 1, 5m)] };
Console.WriteLine(a == b); // False — different List instances
```

**Fix:** If deep equality across collections matters for your use case, implement `IEquatable<T>` manually. More often, the fix is to recognize that a type with a mutable list is not a pure value object and should not be compared this way — use a class instead, or make the collection immutable (`ImmutableArray<T>` or `IReadOnlyList<T>` backed by an array).

### Pitfall 4: Switch expression — forgetting the discard arm

If a switch expression does not cover all possible inputs, the compiler emits a warning (and at runtime throws `SwitchExpressionException`). Forgetting the `_` discard arm on an `object` or `string` switch is an easy mistake.

**Fix:** Always end a switch expression with a `_` arm unless the type is a small closed enum where the compiler can verify exhaustiveness for you. Even then, adding a `_ => throw new InvalidOperationException(...)` arm is good defensive practice because enums can be cast from arbitrary integer values at runtime.

### Pitfall 5: `init` vs `set` — not understanding the difference during deserialization

`init` properties cannot be set after construction — including by deserializers that use property setters. System.Text.Json supports `init` properties natively. Some older or third-party deserializers do not, and you will get silently empty objects.

**Fix:** Verify your serializer handles `init`. For System.Text.Json, `init` works out of the box. For Newtonsoft.Json, you may need a constructor with matching parameter names, or a custom converter. Check this early when mixing records with serialization.

### Pitfall 6: Enabling NRT in one file but not the project

You might see `#nullable enable` at the top of a single file, which only activates the analysis for that file. If the *rest* of the project does not have it enabled, code crossing the boundary between nullable-enabled and nullable-disabled files will produce confusing warnings because nullable annotations from one side are ignored by the other.

**Fix:** Enable NRT at the project level in the `.csproj`. Consistency across the project is what makes the analysis meaningful. If you are onboarding an existing large project, enable it in the `.csproj` but suppress existing violations with `#pragma warning disable` in bulk, then chip away at them file by file — but always with project-level enablement as the goal.

---

## Terms used

**Record** — A reference type (`record class`) or value type (`record struct`) where the compiler generates value-based `Equals`, `GetHashCode`, `==`, `!=`, `ToString`, and `Deconstruct` from the primary constructor parameters.

**Primary constructor** — The constructor declared inline in the type declaration (`record Point(int X, int Y)`). Its parameters become the type's properties automatically for records.

**Value equality** — Two objects are equal if their field/property values are equal, regardless of whether they are the same object in memory. Contrast with *reference equality*, the default for `class`.

**`with` expression** — Creates a copy of a record with one or more properties changed. The original is not mutated.

**`init` accessor** — A property accessor that allows setting during construction (including object-initializer syntax) but forbids mutation afterward.

**Nullable reference types (NRT)** — A compiler analysis feature (enabled via `<Nullable>enable</Nullable>`) that tracks null state and warns when a potentially-null value is dereferenced without a guard.

**Null-forgiving operator (`!`)** — A postfix `!` that tells the compiler to treat an expression as non-null. Does not add a runtime check. Use with caution and always with a justifying comment.

**Switch expression** — A C# expression (not a statement) that matches input against patterns and returns a value. Exhaustiveness is checked at compile time.

**Property pattern** — A pattern that matches when specified properties of an object satisfy nested patterns (e.g., `{ Status: OrderStatus.Shipped }`).

**Positional pattern** — A pattern that deconstructs an object and matches against the deconstructed components positionally. Works automatically with records.

**Expression-bodied member** — A method, property, or operator whose body is a single expression written with `=>` instead of braces and a `return` statement.

**Discard (`_`)** — The wildcard pattern in a switch expression or deconstruction that matches anything and discards the value.

**`required` modifier** — Applied to a property to mandate that it be set in an object initializer or constructor. Available from C# 11 onward.

---

## Going deeper

The patterns you practiced here — value types, null discipline, exhaustive switches — appear throughout the next rungs as load-bearing idioms, not decorative ones.

**Rung 3 (Async/Await and the Task Model)** uses `record` types as the immutable messages passed between async stages, and NRT annotations become critical when a Task can return `null`. The null-discipline habits you built here directly reduce async bugs.

**Rung 4 (LINQ and Deferred Execution)** extends the `switch` expression intuition: LINQ operators are themselves a declarative pipeline over sequences, and the same preference for expressions over imperative loops applies. The `Total()` method you rewrote as `Lines.Sum(...)` was a preview of that lesson.

**Further reading to pursue now:**

- The Microsoft C# documentation section on "Records" and "Pattern matching" — read both the concept pages and the language reference. The concept pages explain *why*; the language reference explains every pattern form available.
- The "Nullable reference types" migration guide in the official docs — it describes the four nullable contexts (`enable`, `disable`, `warnings`, `annotations`) and the recommended migration strategy for existing codebases.
- The "Deconstruct" documentation — records generate this automatically, but you can add it to any class. Understanding it lets you use positional patterns on types you do not own.
- Eric Lippert's archived blog series on "Fabulous Adventures in Coding" covers the design rationale for many of these features. Reading the *why* behind the design makes the edge cases memorable rather than arbitrary.

The next rung is **Rung 3: Async/Await and the Task Model**. Everything you write there will be built on the types you shaped here. When a Task-returning method has a nullable result, or when you pattern-match on the outcome of an async operation, you will already know the right syntax and the right instinct.
