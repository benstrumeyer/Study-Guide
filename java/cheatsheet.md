# Java Cheatsheet

## The one screen

```java
// ---- types ----
int long double boolean char byte short float   // primitives, stack-allocated
Integer Long Double Boolean Character            // boxed wrappers — autoboxed both ways
var x = 10;                                       // local type inference, still statically typed

// ---- records: immutable data carriers ----
record Point(int x, int y) {}                     // ctor, accessors x()/y(), equals/hashCode/toString for free
record Range(int lo, int hi) {
    Range { if (lo > hi) throw new IllegalArgumentException(); }   // compact canonical ctor validates
}

// ---- sealed types + exhaustive pattern matching ----
sealed interface Shape permits Circle, Square {}
record Circle(double r) implements Shape {}
record Square(double side) implements Shape {}

double area(Shape s) {
    return switch (s) {                            // no default needed — compiler proves exhaustiveness
        case Circle c -> Math.PI * c.r() * c.r();
        case Square sq -> sq.side() * sq.side();
    };
}

// pattern matching for instanceof
if (obj instanceof String str && str.length() > 3) { System.out.println(str); }

// ---- collections ----
List<String> l = new ArrayList<>();  List.of("a","b");        // List.of is immutable
Map<String,Integer> m = new HashMap<>();  Map.of("a",1);
Set<String> s = new HashSet<>();

// ---- streams ----
list.stream().filter(x -> x > 0).map(x -> x * 2).toList();
list.stream().collect(Collectors.groupingBy(x -> x % 2));

// ---- Optional ----
Optional<String> o = Optional.ofNullable(maybeNull);
o.map(String::toUpperCase).orElse("NONE");

// ---- try-with-resources ----
try (var in = new FileInputStream("f.txt")) { in.read(); }   // close() called automatically, even on throw

// ---- virtual threads (Java 21+) ----
try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {
    pool.submit(() -> doWork());                    // cheap, blocking-friendly, millions OK
}
```

**Three answers that separate senior from junior:** `equals`/`hashCode`/`compareTo` must stay mutually consistent or hash-based collections silently break; checked exceptions are a compile-time *contract*, not a runtime safety net, and swallowing them (`catch (Exception e) {}`) is worse than not catching; and generics are erased at runtime, so PECS (`? extends` to read, `? super` to write) exists because the compiler can't verify variance any other way once the type argument is gone.

---

*Full reference below.*

## Types & autoboxing

```java
int i = 5; Integer boxed = i;       // autobox
int back = boxed;                    // auto-unbox — NPE if boxed is null
Integer a = 127, b = 127; a == b;    // true — Integer cache, -128..127
Integer c = 200, d = 200; c == d;    // false — outside cache, different objects
```

Always use `.equals()` for boxed-type value comparison, never `==`.

## Records

```java
record User(String name, int age) {
    User {                                  // compact constructor — validate/normalize
        Objects.requireNonNull(name);
    }
    static User guest() { return new User("guest", 0); }   // static factory ok
    boolean isAdult() { return age >= 18; }                 // instance methods ok
}
```

Records are implicitly `final`, fields are `private final`, and they auto-generate `equals`/`hashCode`/`toString` based on all components. Can't extend a class (they extend `Record`), but can implement interfaces.

## Sealed interfaces & pattern matching

```java
sealed interface Result<T> permits Ok, Err {}
record Ok<T>(T value) implements Result<T> {}
record Err<T>(String message) implements Result<T> {}

// record deconstruction pattern
String describe(Result<Integer> r) {
    return switch (r) {
        case Ok<Integer>(var v) when v > 0 -> "positive: " + v;
        case Ok<Integer>(var v) -> "non-positive: " + v;
        case Err<Integer>(var msg) -> "error: " + msg;
    };
}
```

`sealed` restricts which classes may implement/extend a type (`permits` list); subtypes must be `final`, `sealed`, or `non-sealed`. Combined with pattern-matching `switch`, the compiler enforces exhaustiveness with no `default`.

## instanceof pattern matching

```java
if (obj instanceof String s) { ... }                 // binds s, scoped to the true branch
if (!(obj instanceof String s)) return; use(s);       // flow-scoping: s is usable after the early return
if (obj instanceof Point(int x, int y)) { ... }        // record deconstruction
```

## Collections framework

| Interface | Common impl | Notes |
|---|---|---|
| `List` | `ArrayList`, `LinkedList` | ordered, index access |
| `Set` | `HashSet`, `LinkedHashSet`, `TreeSet` | no dupes; `TreeSet` sorted |
| `Map` | `HashMap`, `LinkedHashMap`, `TreeMap` | key→value; `TreeMap` sorted |
| `Deque` | `ArrayDeque` | stack or queue |
| `Queue` | `PriorityQueue` | heap-ordered |

```java
List.of(1,2,3)         // immutable — throws on mutation
Map.of("a",1,"b",2)     // immutable, max 10 pairs (Map.ofEntries for more)
Collections.unmodifiableList(list)   // immutable VIEW — backing list can still change
List.copyOf(list)                     // true immutable copy
```

## Streams & collectors

```java
Stream.of(1,2,3).map(x -> x*2).filter(x -> x>2).toList();
stream.sorted(Comparator.comparing(User::name).reversed());
stream.reduce(0, Integer::sum);
stream.collect(Collectors.toMap(User::id, Function.identity()));
stream.collect(Collectors.groupingBy(User::dept, Collectors.counting()));
stream.collect(Collectors.partitioningBy(u -> u.age() >= 18));
stream.collect(Collectors.joining(", ", "[", "]"));
IntStream.range(0, 10).sum();
```

Streams are lazy — nothing runs until a terminal op (`toList`, `collect`, `forEach`, `reduce`, `count`). A stream can only be consumed once.

## Optional

```java
Optional<User> u = repo.findById(id);
u.map(User::name).orElse("unknown");
u.orElseThrow(() -> new NoSuchElementException());
u.ifPresent(user -> log(user));
u.filter(x -> x.isAdult()).ifPresentOrElse(this::process, this::skip);
```

Never call `.get()` without checking `.isPresent()` first — that's just NPE with extra steps. Don't use `Optional` for fields, parameters, or collections — only return types.

## Generics & wildcards (PECS)

```java
class Box<T> { T value; }
class Box<T extends Comparable<T>> { ... }             // bounded type param

void printAll(List<? extends Number> list) { ... }     // Producer Extends — read-only, covariant
void addNumbers(List<? super Integer> list) { list.add(1); }  // Consumer Super — write-only, contravariant

<T> T first(List<T> list) { return list.get(0); }       // generic method
```

**PECS**: *Producer Extends, Consumer Super* — if you only pull values out, use `? extends T`; if you only push values in, use `? super T`. Generics are erased at runtime — `new T()` and `list instanceof List<String>` don't compile.

## Exceptions

```java
class AppException extends Exception { AppException(String m, Throwable c) { super(m, c); } }  // checked
class AppRuntimeException extends RuntimeException { ... }                                       // unchecked

try {
    risky();
} catch (IOException | SQLException e) {     // multi-catch
    throw new AppRuntimeException("wrapped", e);
} finally {
    cleanup();
}
```

| | Checked | Unchecked |
|---|---|---|
| Extends | `Exception` (not `RuntimeException`) | `RuntimeException` |
| Must declare/catch | yes — compiler enforced (`throws`) | no |
| Use for | recoverable, expected conditions (I/O, parsing) | programmer errors, invariant violations |
| Examples | `IOException`, `SQLException` | `NullPointerException`, `IllegalArgumentException` |

## try-with-resources

```java
class Conn implements AutoCloseable {
    public void close() { /* release */ }
}
try (var a = new Conn(); var b = new Conn()) {
    use(a, b);
}                          // closed in reverse order, even if an exception is thrown
```

## equals/hashCode contract

```java
@Override public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof User u)) return false;
    return age == u.age && Objects.equals(name, u.name);
}
@Override public int hashCode() { return Objects.hash(name, age); }
```

Rules: reflexive, symmetric, transitive, consistent; **if `a.equals(b)` then `a.hashCode() == b.hashCode()`** (not the reverse). Break this and `HashMap`/`HashSet` silently lose entries. Records generate both correctly for free.

## Concurrency

```java
// ExecutorService
try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
    Future<Integer> f = pool.submit(() -> compute());
    f.get();                                  // blocks for result
}

// CompletableFuture
CompletableFuture.supplyAsync(() -> fetch())
    .thenApply(x -> transform(x))
    .thenCompose(x -> fetchMore(x))           // chain another async step
    .exceptionally(ex -> fallback())
    .join();

// virtual threads (Java 21+)
try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {
    for (var task : tasks) pool.submit(task);
}                                              // one virtual thread per task, cheap to block
```

`synchronized` blocks/methods for mutual exclusion; `java.util.concurrent.locks.ReentrantLock` for tryLock/timeouts; `ConcurrentHashMap`/`CopyOnWriteArrayList` for thread-safe collections without external locking.

## Gotchas

- **`==` vs `.equals()` on boxed types**: `Integer` caches `-128..127`, so `==` "works" by accident in that range and breaks outside it. Always use `.equals()`.
- **Autoboxing NPE**: unboxing a `null` `Integer`/`Boolean` throws `NullPointerException` at the unbox point, not where the null was assigned.
- **Mutable state in streams**: don't mutate an external variable inside `.forEach`/`.map` (not thread-safe, breaks with parallel streams, and non-effectively-final vars won't even compile in a lambda).
- **`ConcurrentModificationException`**: mutating a `List`/`Map` while iterating it with a for-each throws this. Use an `Iterator.remove()`, `removeIf()`, or a `CopyOnWriteArrayList`/`ConcurrentHashMap`.
- **String immutability + `+` in loops**: repeated `+` builds a new `String` each time — use `StringBuilder` in loops.
- **`List.of(...)` / `Map.of(...)` are immutable**: any mutating call throws `UnsupportedOperationException`.
- **Checked exceptions in lambdas**: functional interfaces like `Function` don't declare `throws`, so a checked exception inside a lambda won't compile without wrapping it in a `try/catch` or a custom throwing functional interface.
- **`switch` fallthrough** in classic `case:` statements is still there unless you use arrow (`->`) syntax, which doesn't fall through.
