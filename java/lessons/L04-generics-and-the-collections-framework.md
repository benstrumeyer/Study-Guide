# L04 — Generics and the Collections Framework
> **Type safety with purpose**: Write containers and data structures that the compiler verifies, backed by the collection that actually fits the job.

**Tier:** Novice  ·  **Lesson handle:** A generic, type-safe LRU cache backed by `LinkedHashMap`, using bounded type parameters and a wildcard bulk-load method.

---

## Intuition

Imagine a library's inter-library loan system. When you request a book, the librarian doesn't hand you a cardboard box labeled "THING" and tell you to figure out what's inside. She hands you the exact book — the type is part of the contract. If you requested a cookbook, a cookbook is what you get back; the system refuses to accidentally give you a tax manual.

Before generics (Java 1.4 and earlier), every collection was that cardboard box. You put an `Object` in, you got an `Object` back, and you had to cast it yourself. Casting is a runtime operation: the compiler trusted you, and if you were wrong, you found out when the program crashed with a `ClassCastException`. That failure is invisible at compile time and often surfaces far from the line that introduced the bug.

Generics shift that failure to compile time, where it is cheap and obvious. A `List<String>` is a list that the compiler guarantees only ever holds `String`s. No cast needed on the way out. No surprise at runtime.

The Collections Framework is the standard library's set of ready-made data structures: lists, sets, maps, queues. Understanding generics and collections together is the skill — knowing not just *that* they are type-safe, but *how* to express the bounds and wildcards that make your own generic code work across all the types you care about.

---

## What's actually happening

### Generic classes and methods

A **generic type parameter** is a placeholder declared in angle brackets. When you write:

```java
public class Box<T> {
    private T value;

    public Box(T value) { this.value = value; }
    public T get()      { return value; }
}
```

The `T` is not a class. It is a compile-time variable that will be substituted with a real type at each use site:

```java
Box<String>  strBox = new Box<>("hello");   // T = String
Box<Integer> intBox = new Box<>(42);        // T = Integer
```

The compiler checks each use independently. You cannot put an `Integer` into a `Box<String>`.

A **generic method** declares its own type parameter, independently of any class-level parameter:

```java
public static <T> List<T> listOf(T a, T b) {
    List<T> result = new ArrayList<>();
    result.add(a);
    result.add(b);
    return result;
}
```

The type is inferred from the arguments at the call site.

### Bounded type parameters

Unbounded `T` means "any type." Often you need more. A bounded type parameter constrains what `T` can be:

```java
// Upper bound: T must be a Number or a subclass of Number
public <T extends Number> double sum(List<T> list) {
    double total = 0;
    for (T item : list) total += item.doubleValue();
    return total;
}
```

`extends` here means "extends or implements" — it works for both classes and interfaces. You can stack multiple bounds:

```java
<T extends Comparable<T> & Cloneable>
```

The class bound (if any) must come first; interface bounds follow with `&`.

### Wildcards and PECS

Wildcards appear in *use sites* — parameter types, field types — where you need flexibility about what parameterization is acceptable. There are three forms:

| Syntax | Meaning | Readable as |
|--------|---------|-------------|
| `<?>` | Unknown type | "some type" |
| `<? extends T>` | T or any subtype | "T or below" |
| `<? super T>` | T or any supertype | "T or above" |

The rule for choosing between them is **PECS**: **P**roducer **E**xtends, **C**onsumer **S**uper.

- If a parameter *produces* values for you to read, use `extends`.
- If a parameter *consumes* values you supply, use `super`.

Worked example:

```java
// Copies elements from src into dst.
// src produces elements (we read from it)  -> extends
// dst consumes elements (we write into it) -> super
public static <T> void copy(List<? extends T> src, List<? super T> dst) {
    for (T item : src) dst.add(item);
}
```

This one method signature allows you to copy a `List<Integer>` into a `List<Number>` — which is correct — while preventing you from copying a `List<Number>` into a `List<Integer>` — which would be unsound.

Why does this work? `List<Integer>` is NOT a subtype of `List<Number>`, even though `Integer` is a subtype of `Number`. This surprises almost everyone the first time. The reason: if it were, you could do:

```java
List<Integer> ints = new ArrayList<>();
List<Number> nums = ints;           // if this were legal...
nums.add(3.14);                     // ...this would put a Double into a List<Integer>
Integer i = ints.get(0);           // ClassCastException at runtime
```

Generics are *invariant* by default. Wildcards are the controlled, safe way to introduce covariance or contravariance at specific points.

### Type erasure

Generics are a compile-time construct. At runtime, the JVM does not know what `T` is. The compiler:

1. Checks all the types.
2. Inserts casts where needed.
3. Erases the type parameters — `List<String>` becomes `List` (the *raw type*) in bytecode.

This has concrete consequences:

- You cannot write `new T()` or `new T[10]` — the runtime doesn't know what `T` is.
- You cannot write `instanceof List<String>` — at runtime it is just `instanceof List`.
- You cannot overload on generic types: `void foo(List<String>)` and `void foo(List<Integer>)` have the same erasure and will cause a compile error.
- The `getClass()` of a `List<String>` and a `List<Integer>` is identical.

Erasure exists for backward compatibility with pre-generics bytecode. It is a design tradeoff you simply need to know about.

### The Collections Framework

The core interfaces form a hierarchy:

```
Iterable
  └── Collection
        ├── List      (ordered, index-accessible, allows duplicates)
        ├── Set       (no duplicates)
        │     └── SortedSet -> NavigableSet
        └── Queue     (head/tail access)
              └── Deque (double-ended queue)

Map               (key-value pairs; not a Collection)
  └── SortedMap -> NavigableMap
```

Key implementations and when to use each:

**List**
- `ArrayList` — random access by index in O(1), append in amortized O(1). Default choice when you need a list.
- `LinkedList` — O(1) insert/remove at ends; slower random access. Use as a `Deque`, not a `List`.
- `ArrayDeque` — faster than `LinkedList` as a stack or queue; preferred over both for that role.

**Set**
- `HashSet` — O(1) add/contains/remove. No order guaranteed. Requires correct `equals`/`hashCode`.
- `LinkedHashSet` — `HashSet` + insertion-order iteration. Slightly slower, more memory.
- `TreeSet` — O(log n) everything. Iteration in natural (or `Comparator`) order. Elements must be `Comparable` or you must supply a `Comparator`.

**Map**
- `HashMap` — O(1) average get/put. No order. The default map.
- `LinkedHashMap` — `HashMap` + insertion-order (or access-order) iteration. This is the basis for LRU caches.
- `TreeMap` — O(log n), sorted by key. Use when you need `headMap`, `tailMap`, `floorKey`, etc.

**Queue / Deque**
- `ArrayDeque` — general-purpose stack or queue; faster than `Stack` (which extends `Vector` — avoid it) and usually faster than `LinkedList`.
- `PriorityQueue` — min-heap; poll() gives the smallest element. Use when you need "next smallest/highest priority."

**Thread-safe variants** (introduced in L07 / L08):
- `ConcurrentHashMap`, `CopyOnWriteArrayList`, `LinkedBlockingQueue`, etc.
- Do not reach for `Collections.synchronizedList(...)` as a default — it has coarser locking and is usually the wrong choice.

### Iteration and the for-each contract

The for-each loop works on anything that implements `Iterable<T>`. That interface requires one method:

```java
Iterator<T> iterator();
```

`Iterator<T>` in turn requires `hasNext()` and `next()`, with an optional `remove()`. When you write:

```java
for (String s : list) { ... }
```

The compiler rewrites it to:

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    ...
}
```

You may not structurally modify a collection during a for-each loop (adding or removing elements) unless through the iterator itself via `it.remove()`. Doing otherwise throws `ConcurrentModificationException`.

### Comparable vs Comparator

`Comparable<T>` is implemented *by the class itself* to define its **natural order**:

```java
public class Temperature implements Comparable<Temperature> {
    private final double celsius;

    @Override
    public int compareTo(Temperature other) {
        return Double.compare(this.celsius, other.celsius);
    }
}
```

The contract: return negative if `this < other`, zero if equal, positive if `this > other`. Always implement in terms of type-specific comparison methods (`Double.compare`, `Integer.compare`, etc.) rather than subtraction — subtraction overflows.

`Comparator<T>` is an **external** ordering, defined separately from the class. Use it when:
- The class is not yours and has no natural order (or the wrong one for your context).
- You need multiple orderings for the same type.

```java
Comparator<String> byLength = Comparator.comparingInt(String::length)
                                        .thenComparing(Comparator.naturalOrder());
```

`Collections.sort`, `List.sort`, `TreeSet`, and `TreeMap` all accept a `Comparator`. `Arrays.sort` does too.

---

## The workflow (copy this)

1. **Identify the access pattern first.** Before writing a single line of code, answer: Do you need index access? Order? Unique keys? Lookup by key? That answer picks your collection.

2. **Pick the collection, not the implementation.** Declare fields and parameters as `List<T>`, `Map<K,V>`, `Set<T>` — interfaces — not `ArrayList`, `HashMap`, `HashSet`. Assign the concrete type at construction. This decouples callers from implementation.

3. **Write your generic class with the narrowest useful bound.** If you need `T` to be comparable, write `<T extends Comparable<T>>`. If `T` just needs to be an object with no constraints, leave it unbounded. Avoid over-constraining.

4. **Apply PECS at every method boundary that passes a collection.** Any method that reads from a collection parameter should take `? extends T`. Any method that writes to a collection parameter should take `? super T`. Both actions in one method: use a plain `<T>` type variable.

5. **Do not suppress unchecked warnings without a comment.** If you must cast from a raw type (e.g., when deserializing from a non-generic API), document why the cast is safe and annotate `@SuppressWarnings("unchecked")` on the narrowest scope.

6. **Write a toString, equals, and hashCode for keys.** If your type will live in a `HashSet` or as a key in a `HashMap`, its `equals` and `hashCode` must obey the contract from L01. A broken `hashCode` causes silent data loss in hash-based collections.

7. **Test the edge cases.** Empty collection, single element, exactly-at-capacity, over-capacity, null keys/values (decide your policy and enforce it).

---

## Produce the artifact

### The LRU Cache

An LRU (Least Recently Used) cache evicts the entry that was accessed least recently when the cache reaches capacity. `LinkedHashMap` with **access-order** mode does exactly this: it relinks an entry to the tail on every `get` or `put`, so the head is always the oldest-accessed. Override `removeEldestEntry` to trigger eviction automatically.

```java
package com.example.cache;

import java.util.Collections;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Objects;

/**
 * A fixed-capacity LRU cache.
 *
 * <p>Type parameters:
 * <ul>
 *   <li>{@code K} - key type; must have correct equals/hashCode.
 *   <li>{@code V} - value type; no constraint needed here.
 * </ul>
 *
 * <p>Not thread-safe. Wrap with {@link Collections#synchronizedMap} only if
 * you need coarse-grained safety; prefer a dedicated concurrent cache for
 * high-throughput scenarios.
 */
public class LruCache<K, V> {

    private final int capacity;
    private final Map<K, V> store;

    public LruCache(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException("capacity must be > 0");
        this.capacity = capacity;
        // accessOrder=true: get() and put() move the entry to the tail.
        // When removeEldestEntry returns true, LinkedHashMap drops the head (LRU entry).
        this.store = new LinkedHashMap<>(capacity, 0.75f, /* accessOrder= */ true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
                return size() > LruCache.this.capacity;
            }
        };
    }

    /** Returns the cached value, or {@code null} if absent. */
    public V get(K key) {
        return store.get(Objects.requireNonNull(key, "key"));
    }

    /** Inserts or updates a value. Evicts the LRU entry if over capacity. */
    public void put(K key, V value) {
        store.put(
            Objects.requireNonNull(key,   "key"),
            Objects.requireNonNull(value, "value")
        );
    }

    /** Returns true if the cache holds an entry for this key. */
    public boolean contains(K key) {
        return store.containsKey(key);
    }

    /** Current number of entries. */
    public int size() { return store.size(); }

    /** Maximum entries before eviction occurs. */
    public int capacity() { return capacity; }

    /**
     * Bulk-loads entries from a source map.
     *
     * <p>The wildcard {@code ? extends K} / {@code ? extends V} lets callers
     * pass a {@code Map<String, Integer>} where a {@code Map<Object, Number>}
     * is expected, without unsafe casts.
     *
     * <p>PECS: source is a producer (we read from it), so we use {@code extends}.
     */
    public void loadAll(Map<? extends K, ? extends V> source) {
        Objects.requireNonNull(source, "source");
        for (Map.Entry<? extends K, ? extends V> entry : source.entrySet()) {
            put(entry.getKey(), entry.getValue());
        }
    }

    /**
     * Drains all current entries into a consumer map.
     *
     * <p>PECS: destination is a consumer (we write into it), so we use {@code super}.
     */
    public void drainTo(Map<? super K, ? super V> destination) {
        Objects.requireNonNull(destination, "destination");
        destination.putAll(store);
    }

    @Override
    public String toString() {
        return "LruCache{capacity=" + capacity + ", entries=" + store + "}";
    }
}
```

### A generic utility: bounded copy helper

To practice a standalone generic method with both PECS positions:

```java
package com.example.cache;

import java.util.List;

public final class CollectionUtils {

    private CollectionUtils() {}

    /**
     * Appends all elements of {@code src} into {@code dst}.
     *
     * src is a producer -> extends
     * dst is a consumer -> super
     */
    public static <T> void appendAll(List<? extends T> src, List<? super T> dst) {
        for (T item : src) dst.add(item);
    }

    /**
     * Returns the maximum of a non-empty list according to natural order.
     * T must implement Comparable<T> — the upper bound enforces that.
     */
    public static <T extends Comparable<T>> T max(List<T> list) {
        if (list.isEmpty()) throw new IllegalArgumentException("list is empty");
        T best = list.get(0);
        for (int i = 1; i < list.size(); i++) {
            if (list.get(i).compareTo(best) > 0) best = list.get(i);
        }
        return best;
    }
}
```

### Exercise: extend the cache

Once the above compiles and basic gets/puts work, add:

1. A method `invalidate(K key)` that removes an entry explicitly.
2. A method `getOrLoad(K key, java.util.function.Function<K, V> loader)` that computes and caches a value on miss. This previews the lambda material from L05 without requiring you to understand it deeply yet.
3. A `Comparator`-based `mostRecentKeys()` method that returns keys sorted by most-recently-accessed order (hint: `LinkedHashMap` in access-order iterates LRU-to-MRU; reverse the iteration).

---

## Pitfalls

### Pitfall 1: Using raw types

```java
// BAD — raw type, no compile-time safety
List list = new ArrayList();
list.add("hello");
String s = (String) list.get(0);   // cast needed, can fail silently

// GOOD
List<String> list = new ArrayList<>();
list.add("hello");
String s = list.get(0);            // no cast, compiler guarantees type
```

Raw types exist only for legacy compatibility. Treat a raw-type warning as an error in new code.

### Pitfall 2: Assuming `List<Integer>` is a `List<Number>`

```java
List<Integer> ints = List.of(1, 2, 3);
// List<Number> nums = ints;   // COMPILE ERROR — and correctly so

// If you need to read numbers from it, use a wildcard:
void printAll(List<? extends Number> nums) { ... }
printAll(ints);   // fine
```

This trips up almost every developer once. Whenever you get a compile error about incompatible types in a collection parameter, ask: "Is this a covariance problem? Should I use `extends`?"

### Pitfall 3: Trying to instantiate `T`

```java
public class Repository<T> {
    // BAD — won't compile; the runtime has no idea what T is
    public T createNew() { return new T(); }
}
```

Workarounds: accept a `Supplier<T>` (previewed in L05), or pass a `Class<T>` and use reflection via `clazz.getDeclaredConstructor().newInstance()`. The `Supplier<T>` approach is almost always cleaner.

### Pitfall 4: Modifying a collection while iterating

```java
List<String> names = new ArrayList<>(List.of("Alice", "Bob", "Carol"));

// BAD — throws ConcurrentModificationException at runtime
for (String name : names) {
    if (name.startsWith("B")) names.remove(name);
}

// GOOD — use iterator.remove()
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    if (it.next().startsWith("B")) it.remove();
}

// OR — removeIf (previewed here, explained fully in L05)
names.removeIf(name -> name.startsWith("B"));
```

### Pitfall 5: Subtraction in `compareTo`

```java
// BAD — overflows for extreme values; e.g. Integer.MIN_VALUE - 1 wraps positive
public int compareTo(MyInt other) {
    return this.value - other.value;
}

// GOOD
public int compareTo(MyInt other) {
    return Integer.compare(this.value, other.value);
}
```

Every numeric type has a static `compare` method. Use it.

### Pitfall 6: Putting mutable objects in a `HashSet` or as `HashMap` keys

```java
class Point {
    int x, y;
    // equals/hashCode based on x and y
}

Point p = new Point(1, 2);
Set<Point> set = new HashSet<>();
set.add(p);
p.x = 99;                        // mutation changes hashCode
set.contains(p);                 // returns false — p is in the wrong bucket now
```

Either make keys/set elements immutable, or base `hashCode` only on fields that never change.

### Pitfall 7: Reaching for `ArrayList` by reflex

Before you write `new ArrayList<>()`, ask:
- Do I need O(1) contains/add/remove? → `HashSet` / `LinkedHashSet`
- Am I using this as a stack or queue? → `ArrayDeque`
- Do I need sorted iteration? → `TreeSet` / `TreeMap`
- Do I need key→value lookup? → `HashMap`

`ArrayList` is correct for indexed, ordered sequences where duplicates matter. It is wrong everywhere else.

### Pitfall 8: Suppressing unchecked warnings without justification

```java
@SuppressWarnings("unchecked")
List<String> list = (List<String>) deserialize(bytes);  // suppress without comment
```

The cast may genuinely be safe if you control the serialization, but future maintainers can't tell. Add a comment explaining why:

```java
// Safe: serialize() always writes List<String>; protocol is internal only.
@SuppressWarnings("unchecked")
List<String> list = (List<String>) deserialize(bytes);
```

---

## Terms used

**Type parameter** — A placeholder type variable declared in angle brackets (`<T>`, `<K, V>`) that is substituted with a concrete type at each use site. Checked at compile time.

**Bounded type parameter** — A type parameter with a constraint: `<T extends Foo>` means T must be Foo or a subtype (or implementor) of Foo. Multiple bounds use `&`.

**Wildcard** — A `?` in a use-site type that stands for an unknown type. Three flavors: unbounded `<?>`, upper-bounded `<? extends T>`, lower-bounded `<? super T>`.

**PECS** — Producer Extends, Consumer Super. The rule for choosing between `extends` and `super` wildcards based on whether you are reading from or writing to a collection parameter.

**Type erasure** — The compile-time mechanism by which generic type parameters are removed from bytecode. At runtime, `List<String>` and `List<Integer>` are both just `List`. Generics are enforced only by the compiler.

**Raw type** — A generic type used without type parameters, e.g., `List` instead of `List<String>`. Exists for legacy compatibility; defeats type safety and should not appear in new code.

**Invariance** — `List<Integer>` is not a subtype of `List<Number>` even though `Integer` is a subtype of `Number`. Generics are invariant by default; wildcards provide controlled covariance or contravariance.

**Covariance** — Allowing a `List<? extends Number>` where a `List<Number>` is expected; safe for reads, unsafe for writes.

**Contravariance** — Allowing a `List<? super Integer>` where a `List<Integer>` is expected; safe for writes, limited for reads.

**Iterable / Iterator** — The two interfaces that power the for-each loop. `Iterable` produces an `Iterator`; `Iterator` has `hasNext()`, `next()`, and `remove()`.

**ConcurrentModificationException** — Thrown when a collection is structurally modified during iteration (other than through the iterator itself). A fail-fast signal that you have a structural bug, not a thread safety problem per se.

**Comparable** — An interface a class implements to define its own natural ordering via `compareTo`. Used by `TreeSet`, `TreeMap`, `Collections.sort` without an explicit comparator.

**Comparator** — An external ordering object passed to `sort`, `TreeSet`, `TreeMap`, etc. Allows multiple orderings for the same type, or ordering of types you don't own.

**Natural order** — The default ordering a class defines via `Comparable`, e.g., `Integer` orders by numeric value, `String` orders lexicographically.

**LRU eviction** — Least Recently Used: when a cache reaches capacity, the entry that was accessed furthest in the past is discarded. `LinkedHashMap` in access-order mode implements this naturally.

**Access-order `LinkedHashMap`** — A `LinkedHashMap` constructed with `accessOrder=true`. Every `get` or `put` moves the accessed entry to the tail of the internal doubly-linked list, making the head always the LRU entry.

---

## Going deeper

**Practice first.** Before moving on, make sure you can:
- Write a generic class with at least one bounded type parameter and compile it.
- Write a `loadAll` method that uses `? extends` correctly and verify it accepts subtypes at the call site.
- Pick `HashMap`, `LinkedHashMap`, `TreeMap`, and `ArrayDeque` and articulate in one sentence why each was chosen for a concrete scenario.
- Explain type erasure to someone, including why `new T()` is illegal and what the workaround is.

**Collections deep dives worth your time:**
- Read the Javadoc for `LinkedHashMap.removeEldestEntry` — the LRU trick in this lesson is documented there directly.
- Read `NavigableMap` to understand `floorKey`, `ceilingKey`, `headMap`, `tailMap` — methods that make `TreeMap` far more powerful than just a sorted `HashMap`.
- Look at `ArrayDeque` vs `PriorityQueue` to understand when you want FIFO vs priority-based ordering.
- Read `Collections` utility methods: `unmodifiableList`, `singletonList`, `nCopies`, `frequency`, `disjoint`. These replace a lot of hand-written loops.

**On generics:**
- Angelika Langer's *Java Generics FAQ* (freely available online) is the authoritative reference if you want to reason through complex wildcard scenarios rigorously.
- Bloch's *Effective Java*, items on generics (especially the PECS item and the item on eliminating unchecked warnings), are the canonical industry guidance.

**Bridge to L05 — Lambdas, Functional Interfaces, and Streams:**
L05 takes everything you built here and adds a declarative pipeline on top. Streams are generic (`Stream<T>`), their terminal operations take functional interfaces, and the collectors produce maps and lists you'll recognize from this lesson. The boundary between "pick the right collection" and "express the right pipeline" is where the two lessons meet. A `groupingBy` collector, for instance, produces a `Map<K, List<V>>` — and you now understand exactly what that type means.

---

*Next lesson: [L05 — Lambdas, Functional Interfaces, and Streams](./L05-lambdas-functional-interfaces-and-streams.md)*
