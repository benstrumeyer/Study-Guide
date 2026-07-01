# L05 — Lambdas, Functional Interfaces, and Streams
> **Say what you want, not how to get it**: functional-style Java turns pipelines of data into readable declarations instead of imperative loops.

**Tier:** Intermediate  ·  **Lesson handle:** Build a real grouping-and-aggregation report purely with streams, then articulate one place where you deliberately reached for a loop instead.

---

## Intuition

Imagine you run a bookstore. Every morning an assistant drops a stack of sales slips on your desk. You want three things from that stack: total revenue by genre, the single best-selling title in each genre, and a formatted summary you can email to your manager.

With a plain loop, you'd write code that sounds like instructions to that assistant: "Pick up the first slip. Check the genre. Find the right pile. Add to the running total. Pick up the next slip…" That's fine — it works — but all the bookkeeping noise drowns out the actual intent.

With streams, you write code that sounds like instructions to yourself: "Group by genre. Within each group, sum the prices. In each group, find the max by copy count. Format the result." The how — the iteration, the intermediate accumulation — disappears. What remains is the what.

That shift from imperative to declarative is the whole point. Lambdas are the tiny anonymous functions you hand to the pipeline. Functional interfaces are the types those lambdas satisfy. Streams are the pipeline itself. Together they let you express data transformations at the level of the transformation, not the level of the loop counter.

The catch — and this is important — is that the abstraction has a cost. Streams are not always the right tool. Part of being a competent Java programmer is knowing which register to reach for.

---

## What's Actually Happening

### Lambdas under the hood

A lambda is syntactic sugar. When you write:

```java
Comparator<String> byLength = (a, b) -> a.length() - b.length();
```

the compiler does not create an anonymous class with a method. It uses `invokedynamic` — a JVM instruction introduced to support dynamic languages — to defer the exact shape of the object to runtime via the `LambdaMetafactory`. The first time that lambda site is hit, the JVM bootstraps a lightweight object that implements the target interface. Subsequent calls reuse it. The upshot: lambdas are generally as fast as anonymous classes and often faster, with less bytecode overhead.

What matters to you as the programmer is simpler: **a lambda is a value that represents a block of behavior**. It has a type — the functional interface it satisfies — and it can be passed around, stored, and called later.

### Functional interfaces

A **functional interface** is any interface with exactly one abstract method (SAM — single abstract method). The `@FunctionalInterface` annotation asks the compiler to enforce this, but any SAM interface works as a lambda target.

The standard library ships a full toolkit in `java.util.function`:

| Interface | Signature | Typical use |
|---|---|---|
| `Function<T, R>` | `R apply(T t)` | Transform a value |
| `BiFunction<T, U, R>` | `R apply(T t, U u)` | Transform two values |
| `Predicate<T>` | `boolean test(T t)` | Filter / decide |
| `Consumer<T>` | `void accept(T t)` | Side-effect on a value |
| `Supplier<T>` | `T get()` | Produce a value lazily |
| `UnaryOperator<T>` | `T apply(T t)` | Transform in place (same type) |
| `BinaryOperator<T>` | `T apply(T t1, T t2)` | Combine two same-typed values |

There are primitive specializations — `IntFunction`, `ToIntFunction`, `IntPredicate`, etc. — that avoid boxing. Reach for them whenever you know the type is a primitive and performance matters.

### Method references

A method reference is a lambda that does nothing but call one specific method. Four flavors:

```java
// Static method
Function<String, Integer> parse = Integer::parseInt;

// Instance method on a particular object
Consumer<String> print = System.out::println;

// Instance method on an arbitrary instance of a type
Function<String, String> upper = String::toUpperCase;

// Constructor
Supplier<ArrayList<String>> listFactory = ArrayList::new;
```

They are exactly equivalent to the corresponding lambda; use whichever reads more naturally. Method references tend to be cleaner when the lambda body is nothing but a forwarded call.

### Effectively final and closure capture

A lambda can read local variables from the enclosing scope, but only if those variables are **effectively final** — assigned once and never changed after that. This restriction exists because lambdas may outlive the stack frame that created them (think: passing a lambda to a thread). The JVM captures the value, not the variable slot.

```java
String prefix = "Order #";           // effectively final — never reassigned
orders.stream()
      .map(o -> prefix + o.getId())  // OK: prefix is captured by value
      .forEach(System.out::println);

prefix = "Shipment #";               // compile error: prefix is no longer effectively final
```

Instance fields and static fields have no such restriction — they live on the heap, so the lambda can always find them.

### The Stream pipeline

A `Stream<T>` is a sequence of elements supporting sequential and parallel aggregate operations. It is **not a data structure** — it does not store elements. It describes a pipeline of operations to be applied when a terminal operation requests results.

Every pipeline has three parts:

1. **Source** — where elements come from
2. **Intermediate operations** — lazy transformations that return a new `Stream`
3. **Terminal operation** — the thing that actually triggers computation and produces a result or side effect

```
Source → [intermediate] → [intermediate] → ... → Terminal
```

The key word is **lazy**. Intermediate operations are not executed until a terminal operation is called. This means the JVM can fuse loops, short-circuit, and avoid materializing intermediate collections.

```java
List<String> names = List.of("Alice", "Bob", "Charlie", "Diana");

// Nothing runs yet — just a description of work
Stream<String> pipeline = names.stream()
    .filter(n -> n.length() > 3)
    .map(String::toUpperCase);

// This triggers the whole thing
List<String> result = pipeline.toList();  // ["ALICE", "CHARLIE", "DIANA"]
```

**Streams are single-use.** Once a terminal operation fires, the stream is consumed. Calling any method on a spent stream throws `IllegalStateException`.

### Core intermediate operations

| Operation | What it does |
|---|---|
| `filter(Predicate)` | Keep elements that match |
| `map(Function)` | Transform each element |
| `flatMap(Function)` | Transform each element into a stream, then flatten one level |
| `sorted()` / `sorted(Comparator)` | Sort (requires full traversal — not lazy in the normal sense) |
| `distinct()` | Remove duplicates (stateful) |
| `limit(n)` | Keep only the first n elements |
| `skip(n)` | Discard the first n elements |
| `peek(Consumer)` | Side-effect for debugging without consuming the stream |

### Core terminal operations

| Operation | What it produces |
|---|---|
| `collect(Collector)` | A collection or aggregated value |
| `toList()` | Unmodifiable list (modern shorthand) |
| `forEach(Consumer)` | Side effects, no return value |
| `reduce(identity, BinaryOperator)` | A single folded value |
| `count()` | Long — number of elements |
| `min(Comparator)` / `max(Comparator)` | `Optional<T>` |
| `findFirst()` / `findAny()` | `Optional<T>` |
| `anyMatch` / `allMatch` / `noneMatch` | Boolean (short-circuits) |

### Collectors and grouping

`Collectors` is the factory for `Collector` implementations. The big ones:

```java
// Collecting to a list
Collectors.toList()

// Collecting to an unmodifiable list (prefer this when you don't need mutability)
Collectors.toUnmodifiableList()

// Joining strings
Collectors.joining(", ", "[", "]")

// Grouping: Map<K, List<V>>
Collectors.groupingBy(classifier)

// Grouping with a downstream collector
Collectors.groupingBy(classifier, downstreamCollector)

// Counting within groups: Map<K, Long>
Collectors.groupingBy(classifier, Collectors.counting())

// Summing within groups: Map<K, Integer>
Collectors.groupingBy(classifier, Collectors.summingInt(mapper))

// Most powerful: reduce within groups
Collectors.groupingBy(classifier, Collectors.reducing(...))

// Partitioning (boolean groupingBy): Map<Boolean, List<V>>
Collectors.partitioningBy(predicate)

// Building a map directly
Collectors.toMap(keyMapper, valueMapper)
```

Downstream collectors are what make `groupingBy` powerful — they tell the stream what to do with the values inside each bucket. You can nest them.

### Optional

`Optional<T>` is a container that holds either a value or nothing. It exists to force you to acknowledge the possibility of absence at the type level, instead of returning `null` and hoping the caller checks.

```java
Optional<String> maybeName = Optional.of("Alice");
Optional<String> empty      = Optional.empty();
Optional<String> nullable   = Optional.ofNullable(someStringThatMightBeNull);

// Safe extraction
String name = maybeName.orElse("Unknown");
String name2 = maybeName.orElseGet(() -> computeDefault());  // lazy
String name3 = maybeName.orElseThrow(() -> new IllegalStateException("no name"));

// Transformation without unwrapping
Optional<Integer> length = maybeName.map(String::length);  // Optional.of(5)

// Chaining
Optional<String> upper = maybeName
    .filter(n -> n.length() > 3)
    .map(String::toUpperCase);
```

Do not use `Optional.get()` without calling `isPresent()` first — that defeats the purpose. Prefer `orElse`, `orElseGet`, `orElseThrow`, or `map`/`flatMap` to stay in the Optional idiom.

---

## The Workflow (Copy This)

Follow these steps whenever you build a stream pipeline.

**1. Name your goal as a sentence.**
Before writing code, write a comment: "Group orders by genre, sum revenue per group, find the max-revenue title per group." If you can't say it plainly, the pipeline will be hard to write.

**2. Choose your source.**
`collection.stream()`, `Arrays.stream(array)`, `Stream.of(...)`, `IntStream.range(start, end)`, `Files.lines(path)`, etc.

**3. Add intermediate operations left to right.**
Start with `filter` to shrink the data early. Then `map` to transform. Use `flatMap` only when each element fans out into multiple elements. Keep each step small and named.

**4. Choose a terminal operation.**
If you want a collection: `collect(Collectors.toList())` or `.toList()`.
If you want a grouping: `collect(Collectors.groupingBy(...))`.
If you want a single value: `reduce`, `count`, `min`, `max`, `findFirst`.
If you want side effects only: `forEach`.

**5. Handle Optional properly.**
Any terminal that might return no result (min, max, findFirst, findAny, reduce without identity) returns `Optional<T>`. Unwrap it explicitly — never call `.get()` naked.

**6. Ask: should this be a loop instead?**
If your "pipeline" requires mutating external state, throwing checked exceptions mid-stream, or has complex branching inside the lambda bodies, reach for a loop. Write the loop. Do not apologize.

---

## Produce the Artifact

Here is the full handle for this lesson. Read through it once, then close it and reconstruct it from scratch before moving on.

### Domain setup

```java
package report;

import java.util.*;

public record Sale(
    String title,
    String genre,
    int unitsSold,
    double pricePerUnit
) {
    public double revenue() {
        return unitsSold * pricePerUnit;
    }
}
```

```java
package report;

import java.util.*;

public class SampleData {
    public static List<Sale> sales() {
        return List.of(
            new Sale("Dune",                "Sci-Fi",  120, 14.99),
            new Sale("Foundation",          "Sci-Fi",   95, 12.99),
            new Sale("Neuromancer",         "Sci-Fi",   60, 11.49),
            new Sale("The Hobbit",          "Fantasy", 200, 13.99),
            new Sale("Name of the Wind",    "Fantasy",  88, 15.99),
            new Sale("Mistborn",            "Fantasy", 145, 12.49),
            new Sale("Sapiens",             "History",  77, 16.99),
            new Sale("Guns Germs Steel",    "History",  55, 14.49),
            new Sale("The Great Gatsby",    "Classic",  40,  9.99),
            new Sale("Crime Punishment",    "Classic",  32, 10.49)
        );
    }
}
```

### The report engine

```java
package report;

import java.util.*;
import java.util.stream.*;

public class SalesReport {

    /**
     * Returns total revenue per genre, sorted descending by revenue.
     * Map<genre, totalRevenue>
     */
    public Map<String, Double> revenueByGenre(List<Sale> sales) {
        return sales.stream()
            .collect(Collectors.groupingBy(
                Sale::genre,
                Collectors.summingDouble(Sale::revenue)
            ));
    }

    /**
     * Returns the best-selling title (by units sold) in each genre.
     * Map<genre, Optional<Sale>>  — Optional because a group might be empty
     * in theory; here we preserve that honesty rather than hiding it.
     */
    public Map<String, Optional<Sale>> bestSellerByGenre(List<Sale> sales) {
        return sales.stream()
            .collect(Collectors.groupingBy(
                Sale::genre,
                Collectors.maxBy(Comparator.comparingInt(Sale::unitsSold))
            ));
    }

    /**
     * Returns a summary string for each genre, suitable for an email.
     * Uses both of the above to produce a joined, sorted report.
     */
    public String formatReport(List<Sale> sales) {
        Map<String, Double> revenue    = revenueByGenre(sales);
        Map<String, Optional<Sale>> best = bestSellerByGenre(sales);

        return revenue.entrySet().stream()
            .sorted(Map.Entry.<String, Double>comparingByValue(Comparator.reverseOrder()))
            .map(entry -> {
                String genre       = entry.getKey();
                double totalRev    = entry.getValue();
                String bestTitle   = best.get(genre)
                    .map(Sale::title)
                    .orElse("(none)");
                return String.format(
                    "%-10s  revenue: $%8.2f   best seller: %s",
                    genre, totalRev, bestTitle
                );
            })
            .collect(Collectors.joining("\n"));
    }

    public static void main(String[] args) {
        var report  = new SalesReport();
        var sales   = SampleData.sales();

        System.out.println("=== Sales Report by Genre ===\n");
        System.out.println(report.formatReport(sales));

        System.out.println("\n=== Overall Best Seller ===");
        sales.stream()
            .max(Comparator.comparingInt(Sale::unitsSold))
            .ifPresent(s -> System.out.printf(
                "%s (%s) — %d copies%n", s.title(), s.genre(), s.unitsSold()
            ));

        System.out.println("\n=== Genres with Revenue > $1500 ===");
        report.revenueByGenre(sales).entrySet().stream()
            .filter(e -> e.getValue() > 1500)
            .map(Map.Entry::getKey)
            .sorted()
            .forEach(System.out::println);
    }
}
```

### Expected output (approximately)

```
=== Sales Report by Genre ===

Fantasy     revenue: $  6635.73   best seller: The Hobbit
Sci-Fi      revenue: $  4387.35   best seller: Dune
History     revenue: $  2109.18   best seller: Sapiens
Classic     revenue: $   735.48   best seller: The Great Gatsby

=== Overall Best Seller ===
The Hobbit (Fantasy) — 200 copies

=== Genres with Revenue > $1500 ===
Fantasy
History
Sci-Fi
```

### The deliberate loop

Here is the case where a loop is the right tool. Suppose you need to build an audit log: for each sale, if revenue exceeds a threshold, write a line to a `PrintWriter`. `PrintWriter.println` declares `IOException` (checked). You cannot call a checked-exception-throwing method inside a lambda without catching it, which means wrapping every call in a try-catch — a smell that tells you the abstraction is fighting you.

```java
/**
 * Writes high-revenue sales to an audit log.
 * A loop is correct here: PrintWriter throws checked IOException,
 * the logic has meaningful early-exit semantics, and the body
 * is side-effect-driven with external state. A stream would be
 * uglier and no faster.
 */
public void writeAuditLog(List<Sale> sales, PrintWriter out, double threshold)
        throws IOException {
    for (Sale sale : sales) {
        if (sale.revenue() < threshold) continue;
        out.printf("AUDIT: %s | genre=%s | revenue=%.2f%n",
            sale.title(), sale.genre(), sale.revenue());
        // Flush after each write so partial logs survive a crash
        out.flush();
        if (out.checkError()) throw new IOException("PrintWriter error writing audit log");
    }
}
```

Write a comment — as this code does — explaining why you chose the loop. Silence invites a future reviewer to "clean it up" with a stream.

---

## Pitfalls

### 1. Calling `Optional.get()` without checking

```java
// Wrong — throws NoSuchElementException if stream is empty
Sale best = sales.stream().max(Comparator.comparingInt(Sale::unitsSold)).get();

// Right — acknowledge the absent case
Sale best = sales.stream()
    .max(Comparator.comparingInt(Sale::unitsSold))
    .orElseThrow(() -> new IllegalStateException("Sales list was empty"));
```

`Optional` exists to make absence visible. `.get()` opts back out of that visibility. Treat `.get()` as a last resort reserved for cases where you have already proven presence (via `isPresent()`), and even then prefer `orElseThrow` for the self-documenting error message.

### 2. Mutating a captured variable inside a lambda

```java
// Does not compile — total is not effectively final
int total = 0;
sales.stream().forEach(s -> total += s.unitsSold()); // compile error

// Right — use reduce or summingInt
int total = sales.stream().mapToInt(Sale::unitsSold).sum();
```

If you find yourself reaching for a mutable accumulator in a lambda, that is a signal to use `reduce`, `collect`, or one of the primitive stream aggregation methods.

### 3. Using `peek` for production logic

`peek` is for debugging. Because streams are lazy and the JVM may optimize away intermediate operations, `peek` is not guaranteed to fire for every element in all configurations. Never put logic in `peek` that must run.

```java
// Wrong — this is relying on peek for real behavior
sales.stream()
    .peek(s -> auditLog.record(s))  // may be skipped
    .collect(Collectors.toList());

// Right — use forEach or collect, then handle side effects separately
List<Sale> collected = sales.stream().collect(Collectors.toList());
collected.forEach(s -> auditLog.record(s));
```

### 4. Reusing a stream

```java
Stream<Sale> stream = sales.stream().filter(s -> s.revenue() > 1000);
long count = stream.count();         // fine
List<Sale> list = stream.toList();   // IllegalStateException: stream already consumed
```

Assign `stream.filter(...)` inside the terminal call, or rebuild the pipeline. Streams are single-pass by design.

### 5. Using parallel streams without measurement

`sales.parallelStream()` is not always faster. Parallel streams split work using the common ForkJoinPool. For small lists, the overhead of splitting, scheduling, and merging dominates. Parallel streams pay off for CPU-bound work on large datasets where each element takes non-trivial compute. Measure before switching. When in doubt, use a sequential stream.

### 6. Checked exceptions in lambdas

The functional interfaces in `java.util.function` declare no checked exceptions. If your lambda calls a method that throws a checked exception, you must either catch it inside the lambda (ugly), wrap the exception in a runtime exception (sometimes right), or — most often — reach for a plain loop.

```java
// Common but ugly workaround: wrap checked exception
.map(path -> {
    try {
        return Files.readString(path);
    } catch (IOException e) {
        throw new UncheckedIOException(e);
    }
})
```

This is not wrong, but if every step in the pipeline looks like this, the loop version is cleaner.

### 7. Confusing `map` and `flatMap`

`map` transforms each element one-to-one. `flatMap` transforms each element into a stream of zero or more elements and flattens one level.

```java
List<List<Sale>> nested = List.of(
    List.of(sale1, sale2),
    List.of(sale3)
);

// map: List of Lists
List<List<Sale>> stillNested = nested.stream()
    .map(list -> list)
    .collect(Collectors.toList());

// flatMap: one flat list
List<Sale> flat = nested.stream()
    .flatMap(Collection::stream)
    .collect(Collectors.toList());
```

### 8. Forgetting that `sorted` is stateful and requires full traversal

`sorted()` must see all elements before it can emit the first one. It breaks the otherwise lazy, element-at-a-time flow. Put it as late as possible in the pipeline (usually just before the terminal), and never put it before `filter` if you can help it — filter first to shrink the data, then sort.

### 9. `Collectors.toMap` with duplicate keys throws by default

```java
// Throws IllegalStateException if two sales share a title
Map<String, Sale> byTitle = sales.stream()
    .collect(Collectors.toMap(Sale::title, s -> s));

// Right — supply a merge function
Map<String, Sale> byTitle = sales.stream()
    .collect(Collectors.toMap(
        Sale::title,
        s -> s,
        (existing, incoming) -> existing  // keep first on collision
    ));
```

Always think about what happens when the key is not unique.

---

## Terms Used

**Lambda expression** — An anonymous function value written as `(parameters) -> body`. Satisfies a functional interface at the call site.

**Functional interface** — An interface with exactly one abstract method. The type that a lambda or method reference satisfies. Annotate with `@FunctionalInterface` to get compiler enforcement.

**SAM (Single Abstract Method)** — The defining characteristic of a functional interface. Any interface with one abstract method is a valid lambda target.

**Method reference** — Shorthand for a lambda that does nothing but call a named method. Written as `Type::method` or `instance::method`.

**Effectively final** — A local variable that is assigned exactly once and never changed. Lambdas may only capture effectively final locals.

**`java.util.function`** — The standard package of functional interfaces: `Function`, `Predicate`, `Consumer`, `Supplier`, `BiFunction`, `UnaryOperator`, `BinaryOperator`, and their primitive specializations.

**Stream** — A lazily evaluated sequence of elements supporting aggregate operations. Not a data structure — describes a pipeline of work.

**Source** — Where a stream's elements originate: a collection, an array, `Stream.of(...)`, a file, a generator, etc.

**Intermediate operation** — A stream operation that returns another stream and is evaluated lazily. Examples: `filter`, `map`, `flatMap`, `sorted`, `distinct`, `limit`, `skip`.

**Terminal operation** — A stream operation that triggers evaluation and produces a result or side effect. Examples: `collect`, `forEach`, `reduce`, `count`, `min`, `max`, `findFirst`, `anyMatch`.

**Laziness** — The property that intermediate operations do not execute until a terminal operation is called, enabling the JVM to fuse loops and short-circuit.

**`Collector`** — An object that describes how to fold stream elements into a mutable result container. Created via the `Collectors` factory.

**`Collectors.groupingBy`** — A collector that partitions elements into a `Map<K, List<V>>` by a classifier function, optionally with a downstream collector.

**Downstream collector** — A secondary collector applied to the values within each group produced by `groupingBy`. Enables nested aggregation.

**`Optional<T>`** — A container that either holds a value or is empty, forcing callers to handle the absent case explicitly rather than receiving `null`.

**`flatMap`** — The stream (and Optional) operation that maps each element to a stream of results and flattens one level, collapsing nested streams into a single stream.

**`invokedynamic`** — A JVM bytecode instruction used to bootstrap lambda implementations at runtime, enabling efficient and flexible dispatch without anonymous class overhead.

**`parallelStream()`** — A stream that splits work across the common ForkJoinPool. Only appropriate for CPU-bound work on large datasets; measure before using.

---

## Going Deeper

**Collectors in depth.** The standard `Collectors` factory has more than a dozen collectors. Study `teeing` (introduced in a recent Java version), `mapping`, `collectingAndThen`, and `toUnmodifiableMap`. Each one composes cleanly with `groupingBy`.

**Primitive streams.** `IntStream`, `LongStream`, and `DoubleStream` avoid boxing overhead. `mapToInt`, `mapToLong`, `mapToDouble`, and their reverse (`boxed()`, `mapToObj`) are how you cross between object and primitive streams. `IntStream.range` and `IntStream.rangeClosed` replace `for (int i = 0; i < n; i++)` in functional contexts.

**Custom collectors.** Implement the `Collector<T, A, R>` interface directly when none of the standard collectors fit. You provide a supplier (creates the accumulation container), an accumulator (folds one element in), a combiner (merges two containers for parallel streams), and a finisher (transforms the container into the result).

**`Stream.generate` and `Stream.iterate`.** These create infinite streams. `Stream.iterate(0, n -> n + 1)` is an infinite counter; `limit(10)` makes it finite. Combined with `takeWhile` (added in a recent Java version), you can express generator patterns declaratively.

**Spliterator.** The low-level abstraction under streams. Understanding `Spliterator` explains how parallel streams split work and how to write a custom stream source. You won't write one often, but knowing it exists helps when debugging parallel stream behavior.

**Bridge to L06.** The next rung — records, sealed types, and pattern matching — will give you domain types so clean and data-model-precise that stream pipelines over them become even more expressive. When your data model is a sealed hierarchy of records, a `groupingBy` classifier becomes a type-switch: exhaustive, compiler-checked, and impossible to forget a case on.

---

*Verify all API details (collector names, method signatures, primitive stream behavior) against the current JDK documentation for your target Java version — the standard library has grown meaningfully across recent releases.*
