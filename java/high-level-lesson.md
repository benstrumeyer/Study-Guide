# Java — Language and JVM: The Complete Ten-Level Mini-Course

Java is a strongly typed, object-oriented language that compiles to platform-neutral bytecode and runs on the JVM — a runtime that handles memory management, JIT optimization, and cross-platform execution. Its longevity comes from strict backward compatibility even as the language grew from a verbose, ceremony-heavy baseline into a modern platform with records, sealed types, pattern matching, and virtual threads.

By the end of this lesson you will be able to: reason precisely about Java's type system and object model; write clean, encapsulated, polymorphic code with proper exception design; use generics and the collections framework with real judgment; write declarative stream pipelines; model closed domains with records, sealed types, and pattern matching; build correct concurrent systems and reason about them under the Java Memory Model; and make architecture-level decisions about modules, build tooling, and system boundaries. The ten levels build on each other — each rests on the vocabulary and judgment of the ones before it.

**How to use this lesson:** Read through once top to bottom. Each level ends with a "Prove it" hands-on exercise — the single best way to lock the level in is to actually write that code, not just read about it. Use voice Q&A with me to dig into anything that surprises you; surprises are exactly where the real gaps hide.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Primitives vs. references, the object model, equals/hashCode/toString, source→bytecode→JVM |
| 2 | Beginner | Control flow, methods, pass-by-value, encapsulation, packages, enums, basic I/O |
| 3 | Novice | Interfaces vs. abstract classes, polymorphism, composition, checked/unchecked exceptions, try-with-resources |
| 4 | Novice | Generics, wildcards/PECS, type erasure, the Collections Framework, Comparable/Comparator |
| 5 | Intermediate | Lambdas, functional interfaces, Stream pipelines, collectors, Optional |
| 6 | Intermediate | Records, sealed types, exhaustive pattern-matching switch, var, text blocks |
| 7 | Advanced | Threads, executors, Future/CompletableFuture, the j.u.c toolkit, virtual threads |
| 8 | Advanced | The Java Memory Model, happens-before, volatile vs. synchronized, safe publication |
| 9 | Expert | JVM architecture, JIT warmup, GC fundamentals and collector families, GC logs/heap dumps |
| 10 | Master | Module system, build tooling, packaging, API design, architecture for long-lived systems |

---

## Level 1 [Beginner] — Syntax, Types, and the Object Model

**Capability:** Declare primitives and references, explain autoboxing and null risk, write a class with fields/constructor/methods, distinguish static from instance, and override equals/hashCode/toString correctly. Rough mental model of source → bytecode → JVM execution.

**Cluster:** Primitives vs. references, autoboxing, the class/object/`this` model, fields vs. methods, constructors, static vs. instance, the equals/hashCode/toString contract, the everything-extends-Object reality, source-to-bytecode-to-JVM.

**Teaching.** Java's type system has exactly two worlds. **Primitives** (`int`, `long`, `double`, `boolean`, `char`, `byte`, `short`, `float`) are actual values stored directly — no heap allocation, no object header. **Reference types** (every class, interface, array, enum, record) are variables holding an *address* to an object on the heap; assignment copies the address, not the object. This is the single fact that explains most Java surprises: passing an object to a method lets that method mutate the object through the shared reference, but reassigning the parameter inside the method only rebinds the local copy of the reference — the caller's variable is untouched.

A **class** is a compile-time blueprint; an **object** is a heap-allocated runtime instance created with `new`. Inside instance methods, `this` is an implicit reference to the receiving object. **Static members** belong to the class itself — one shared copy, no `this`, accessible without an object (`Math.PI`). Trying to reach an instance field from a static context is a compile error because there is no "current object" to read from.

Java's collections work with objects, not primitives, so storing an `int` in a `List` requires **autoboxing** to `Integer` (and **unboxing** back). This is compiler-inserted sugar (`Integer.valueOf(42)` / `.intValue()`), and it has two traps: unboxing a `null` wrapper throws `NullPointerException`, and `Integer` caches small values (conventionally at least −128..127), so `==` on cached values may return `true` while larger values return `false` even with identical content — always use `.equals()` for value comparison, `==` only for reference identity or enum comparison.

Every class implicitly extends `Object`, which supplies default `equals` (reference equality), `hashCode` (identity-based), and `toString` (`ClassName@hex`). Override all three together whenever a type represents a *value* rather than an identity. The `equals` contract is a mathematical equivalence relation: reflexive, symmetric, transitive, consistent, and `null`-safe (`x.equals(null)` must return `false`, never throw). The correct pattern: `if (this == o) return true;` then `if (!(o instanceof Money other)) return false;` then compare fields. The hashCode contract is one-directional but mandatory: if `a.equals(b)` then `a.hashCode()==b.hashCode()` — break this and hash-based collections silently lose your objects. `Objects.hash(...)` is the idiomatic shorthand; `Objects.requireNonNull(v, msg)` is the idiomatic null guard.

Under the hood: `javac` compiles source to **bytecode** in `.class` files — a platform-neutral instruction set, not native machine code. The **JVM** loads, verifies, and runs bytecode, either interpreting it or, for hot paths, compiling it to native code via the **JIT** (Just-In-Time) compiler — which is why Java programs often speed up after a warmup period. JVM memory splits into the **stack** (per-thread, holds method frames with local variables and references — popped automatically on return, never GC'd) and the **heap** (where all objects live, reclaimed by the **garbage collector** when no reference reaches them anymore).

**Prove it:** Write a small immutable `Money` (or `Point`) class by hand with correct `equals`, `hashCode`, and `toString`; in a `main` method, demonstrate `==` (reference equality) returning `false` for two distinct-but-equal objects and `true` for an aliased reference, alongside `.equals()` returning `true` for both.

---

## Level 2 [Beginner] — Control Flow, Methods, and Clean Classes

**Capability:** Clear conditionals/loops, confident overloading and varargs, explain why Java is always pass-by-value even for references, apply access modifiers for encapsulation, organize packages, model fixed value-sets as enums with fields and methods.

**Cluster:** Conditionals and loops, method overloading and varargs, pass-by-value semantics, access modifiers and encapsulation, packages and visibility, enums as full classes, basic I/O.

**Teaching.** Java's `if`/`switch`/loops are standard, with one wrinkle worth internalizing: modern **switch expressions** (`case X -> expr`) produce a value, eliminate fall-through entirely, and — when every enum constant is covered — are **exhaustive** without needing `default`; the classic colon-and-`break` `switch` statement still exists but its silent fall-through is a notorious footgun.

**Method overloading** means multiple methods sharing a name but differing in parameter types/count (not return type alone — that alone doesn't compile); the compiler resolves the call statically from the declared argument types. **Varargs** (`Type... name`) let a method accept a variable count of arguments, collected into an array by the compiler; must be the last parameter, at most one per method.

**Pass-by-value is Java's only argument-passing mechanism, with zero exceptions.** For primitives, the bits are copied. For objects, the *reference* is copied — both caller and callee hold copies of the same address. So mutating the object through the parameter (`sb.append("!")`) is visible to the caller, but reassigning the parameter (`sb = new StringBuilder(...)`) only rebinds the local copy and never touches the caller's variable. This single rule resolves essentially every "but I passed it by reference" confusion.

**Encapsulation** is enforced through four access levels: `private` (class only), package-private (no keyword; same package), `protected` (package + subclasses), `public` (everywhere). Keeping fields `private` and exposing only intentional behavior methods means you can change internal representation, add validation, or add caching without breaking any caller — a `public` field makes every caller a hostage to the current implementation. Prefer behavior methods (`toFahrenheit()`) over raw getters when possible.

A **package** is a namespace (`package com.example.foo;`) mirrored by directory structure; besides namespacing, it defines package-private visibility — a useful middle ground between `private` and `public`.

**Enums** in Java are real classes, not integer constants: they can carry fields, constructors (implicitly private), and methods, support `values()`/`valueOf()` for free, and — critically — give the compiler exhaustiveness checking in switch expressions. This eliminates the class of bugs where a new mode is added but some switch statement silently falls through to a wrong default.

Basic I/O: `Scanner` for reading `System.in` line-by-line; `System.out.printf`/`println` for output; `System.err` for error messages so piping/redirection isn't polluted.

**Prove it:** Build a small CLI (e.g., a unit converter) split across two packages, using an enum for modes, at least one overloaded method, private fields, and a deliberate `main`-level demonstration of all three pass-by-value cases (primitive copy, object mutation through a shared reference, and a failed rebind).

---

## Level 3 [Novice] — Interfaces, Inheritance, and Exceptions

**Capability:** Choose interface vs. abstract class deliberately, use default/static interface methods, explain dynamic dispatch, prefer composition over deep inheritance, distinguish checked from unchecked exceptions, use try-with-resources/AutoCloseable, design a meaningful custom exception.

**Cluster:** Interfaces vs. abstract classes, default/static interface methods, polymorphism and dynamic dispatch, composition-over-inheritance, checked vs. unchecked exceptions, try/catch/finally, try-with-resources and AutoCloseable, designing custom exception types.

**Teaching.** An **interface** declares a contract — method signatures a class promises to fulfill — with no instance state (only `public static final` constants). Modern Java enriches interfaces with **default methods** (a body, inherited but overridable — lets you evolve an interface without breaking implementors), **static methods** (utility methods on the interface name, not inherited), and **private methods** (helpers shared between defaults, invisible outside). An **abstract class** sits between: it can hold shared state and a mix of concrete/abstract methods, but a class can extend only one. The decision rule: use an interface for a behavior contract unrelated classes can satisfy (unlimited implementation); use an abstract class when subclasses genuinely share state or partial implementation. The dominant guidance is **composition over inheritance**: if class A merely *uses* capability B rather than *being* a B in a deep semantic sense, give A a field of type B and delegate — inheritance is Java's tightest coupling, exposing subclass internals to superclass changes in ways that are hard to detect.

**Dynamic dispatch** is the JVM resolving, at runtime, which actual implementation a virtual method call invokes, based on the object's runtime type rather than the reference's declared type — implemented efficiently via a per-class **vtable** (virtual method table). This is the mechanism that makes polymorphism work: code holding a `PaymentMethod` reference can call `charge()` without knowing or caring whether the runtime object is a `Card` or `Cash`.

Java's exception hierarchy is rooted at `Throwable`, splitting into `Error` (JVM catastrophes — don't catch) and `Exception`. Within `Exception`, subclasses of `RuntimeException` are **unchecked** — the compiler doesn't require handling; use these for programming errors or unrecoverable conditions. Everything else under `Exception` is **checked** — the compiler forces callers to catch or re-declare (`throws`); use these when the failure is domain-meaningful and the caller genuinely has a recovery path (card declined → offer another method). The test is always: *can the caller do anything meaningful when this happens?* Overusing checked exceptions creates "exception pollution" where every signature declares `throws` and nobody actually handles it.

Design custom exceptions when a failure has specific domain meaning, callers might want to react differently to it than to any other failure, or you want to attach domain data (amount attempted, error code). Always chain the original cause when translating a low-level exception into a domain one (`throw new PaymentException(msg, amount, cause)`) — dropping the cause destroys your only debugging clue.

Any class managing an external resource should implement **AutoCloseable** (`close() throws Exception`) or the narrower **Closeable** (`close() throws IOException`). **try-with-resources** guarantees `close()` runs on exit, normal or exceptional, and correctly handles the tricky case where both the body and `close()` throw: the close exception becomes a **suppressed exception** attached to the primary, retrievable via `getSuppressed()` — writing this correctly by hand in `finally` is genuinely error-prone, which is exactly why the feature exists. Multiple resources close in reverse declaration order.

**Prove it:** Model a small domain with an interface and two implementations (e.g., `PaymentMethod` with `Card` and `Cash`), call them polymorphically, and wire in try-with-resources plus one custom checked exception that callers must handle.

---

## Level 4 [Novice] — Generics and the Collections Framework

**Capability:** Write generic classes/methods with bounded type parameters, apply PECS wildcard rules, explain why erasure forbids `new T[]` at runtime, choose the right collection by access pattern, implement Comparable/Comparator.

**Cluster:** Generic classes and methods, bounded type parameters, wildcards and PECS, type erasure and consequences, List/Set/Map/Queue and key implementations, iteration and the for-each contract, Comparable vs. Comparator.

**Teaching.** A **generic type parameter** (`class Box<T>`) is a compile-time placeholder substituted per use-site; the compiler checks each use independently so a `Box<Integer>` can never receive a `String`. A **generic method** declares its own type parameter independent of any class-level one, inferred from call-site arguments.

**Bounded type parameters** constrain what a type variable may be: `<T extends Number>` (upper bound — works for both classes and interfaces despite the `extends` keyword) restricts what can be passed in. **Wildcards** appear at use sites for flexibility: `<?>` (unknown), `<? extends T>` (T or subtype — read-only), `<? super T>` (T or supertype — write-only). The selection rule is **PECS: Producer Extends, Consumer Super** — if a parameter *produces* values you read, use `extends`; if it *consumes* values you supply, use `super`. This matters because generics are **invariant**: `List<Integer>` is *not* a subtype of `List<Number>`, even though `Integer` is a subtype of `Number` — allowing that would let you insert a `Double` into what's actually backed by a `List<Integer>`, causing a `ClassCastException` on retrieval. Wildcards are the controlled, safe way to introduce covariance/contravariance at specific points.

**Type erasure**: generics are compile-time only. The compiler checks types, inserts casts, then erases parameters — `List<String>` becomes raw `List` in bytecode. Consequences: you cannot write `new T()` or `new T[]` (the runtime doesn't know what T is — workaround: accept a `Supplier<T>` or a `Class<T>` token), cannot `instanceof List<String>` (only `instanceof List`), and cannot overload methods that differ only in generic type argument.

The **Collections Framework** core hierarchy: `Iterable → Collection → {List, Set, Queue/Deque}`, plus `Map` (key-value, not a `Collection`). Choose by access pattern: **List** — `ArrayList` (default; O(1) random access), `LinkedList` (rare; use as a `Deque` not a `List`), `ArrayDeque` (best stack/queue). **Set** — `HashSet` (O(1), no order), `LinkedHashSet` (+ insertion order), `TreeSet` (O(log n), sorted, needs `Comparable`/`Comparator`). **Map** — `HashMap` (default), `LinkedHashMap` (+ insertion or access order — the basis for LRU caches via `removeEldestEntry`), `TreeMap` (sorted, `floorKey`/`ceilingKey`/etc.). **Queue** — `PriorityQueue` (min-heap). Declare fields/parameters as the *interface* type, assign the concrete implementation at construction, so callers stay decoupled from your choice.

The for-each loop works on anything implementing `Iterable<T>` (one method: `iterator()`), desugaring to explicit `hasNext()`/`next()` calls. Structurally modifying a collection during for-each iteration (other than via `Iterator.remove()`) throws `ConcurrentModificationException` — use `it.remove()` or `Collection.removeIf(...)` instead.

**Comparable<T>** is implemented by the class itself to define natural order (`compareTo`, contract: negative/zero/positive, use type-specific `compare` methods like `Integer.compare` rather than subtraction, which can overflow). **Comparator<T>** is an external ordering strategy, useful when the class isn't yours or you need multiple/alternate orderings; composes via `thenComparing`.

**Prove it:** Write a generic, type-safe container (e.g., a bounded LRU map backed by access-order `LinkedHashMap`, or a typed event registry) using bounded type parameters and at least one PECS wildcard, backed by the correct standard collection for your access pattern.

---

## Level 5 [Intermediate] — Lambdas, Functional Interfaces, and Streams

**Capability:** Write lambdas/method references fluently, use standard functional interfaces, understand effectively-final capture, build filter→map→collect pipelines without confusing intermediate/terminal ops, use Optional correctly, know when a loop beats a stream.

**Cluster:** Lambdas and method references, standard functional interfaces, closures and effectively-final capture, the Stream pipeline (source/intermediate/terminal, laziness), map/filter/reduce, collectors and grouping, Optional, streams-vs-loop judgment.

**Teaching.** A **lambda** is syntactic sugar for an instance of a **functional interface** — an interface with exactly one abstract method (SAM). The compiler doesn't build an anonymous class; it uses the `invokedynamic` bytecode instruction and `LambdaMetafactory` to bootstrap the implementation at runtime lazily, which is generally as fast as or faster than a hand-written anonymous class. What matters practically: a lambda is a value representing a block of behavior, typed by the interface it satisfies. `java.util.function` supplies the standard vocabulary: `Function<T,R>` (transform), `Predicate<T>` (filter/decide), `Consumer<T>` (side-effect), `Supplier<T>` (produce lazily), `BiFunction`, `UnaryOperator`, `BinaryOperator`, plus primitive specializations (`IntFunction`, etc.) that avoid boxing overhead.

**Method references** are shorthand for a lambda that only forwards to one existing method — static (`Integer::parseInt`), bound instance (`obj::method`), unbound instance (`String::toUpperCase`), or constructor (`ArrayList::new`) — semantically identical to the equivalent lambda.

Lambdas can only capture **effectively final** local variables — those assigned exactly once — because the lambda may outlive the stack frame that created it; the JVM captures the *value*, not the variable slot. Instance/static fields have no such restriction since they live on the heap.

A **Stream** is *not a data structure* — it's a lazy description of a pipeline: a **source** (a collection, array, `Stream.of`, etc.), zero or more **intermediate operations** (`filter`, `map`, `flatMap`, `sorted`, `distinct`, `limit`, `skip` — all lazy, returning a new stream), and exactly one **terminal operation** (`collect`, `forEach`, `reduce`, `count`, `min`/`max`, `findFirst`/`findAny`, `anyMatch`/`allMatch`) that actually triggers execution. Laziness lets the JVM fuse operations and short-circuit — but it also means **a stream is single-use**; calling anything on an already-consumed stream throws `IllegalStateException`.

**Collectors** (via the `Collectors` factory) do the heavy lifting: `toList`, `joining`, and especially `groupingBy(classifier, downstreamCollector)` which produces a `Map<K, List<V>>` or, with a downstream collector like `summingDouble`/`counting`/`maxBy`, a richer aggregation per group. `partitioningBy` is a boolean-keyed groupingBy. `toMap` throws on duplicate keys by default unless you supply a merge function.

**Optional<T>** forces callers to acknowledge that a value may be absent at the *type* level rather than trusting them to null-check. Use `orElse`/`orElseGet`/`orElseThrow`/`map`/`flatMap` to stay inside the idiom; never call `.get()` without first proving presence, and never use `Optional` as a field or parameter type — it exists for return types.

Knowing when a plain loop wins matters as much as fluency with streams: if the body needs a mutable accumulator, must call a method that throws a checked exception, or has genuinely complex branching, write the loop and comment why — a stream fighting the abstraction is worse than honest imperative code. Also: `peek` is for debugging only (not guaranteed to fire for every element under all optimizations); `sorted()` is stateful and requires full traversal, so place it late in the pipeline; parallel streams are not automatically faster — they split work on the shared `ForkJoinPool`, which pays off only for CPU-bound work on large datasets, and blocking calls inside `supplyAsync`/parallel streams starve that shared pool.

**Prove it:** Take a list of domain objects and produce a non-trivial report purely with streams — group-by with downstream aggregation into a Map, using collectors and Optional instead of null — then articulate one case where you deliberately chose a loop instead.

---

## Level 6 [Intermediate] — Modern Java: Records, Sealed Types, and Pattern Matching

**Capability:** Model immutable data with records, close a hierarchy with sealed/permits, use switch expressions with pattern matching (including record deconstruction), use var and text blocks appropriately, think in sum-and-product types.

**Cluster:** Records as transparent data carriers, sealed classes/interfaces, switch expressions, pattern matching for instanceof and switch (including deconstruction), var for local inference, text blocks, algebraic sum-and-product modeling.

**Teaching.** A **record** (`record Point(int x, int y) {}`) is compiler-generated sugar with precise semantics: a `final` class extending `java.lang.Record`, a canonical constructor, accessors named after components (`x()`, not `getX()`), and structural `equals`/`hashCode`/`toString` — all derived automatically. Records cannot hold extra instance fields beyond their declared components (a `static` field is fine for caches) and are implicitly `final`, making them ideal leaves for a closed hierarchy. A **compact constructor** (`Temperature { if (celsius < -273.15) throw ... }`) lets you validate without re-declaring the parameter list.

**Sealed types** (`sealed interface Shape permits Circle, Rectangle, Triangle {}`) close a hierarchy: only the listed types may directly extend/implement it, and each permitted type must be `final` (a leaf), `sealed` (an interior node with its own `permits`), or explicitly `non-sealed` (deliberately reopened to arbitrary extension). Because the compiler now knows every possible variant, a **switch expression** covering every permitted type is provably **exhaustive** and needs no `default` — critically, if you later add a new permitted subtype, every such switch across the whole codebase becomes a compile error until updated. This is the core guarantee: completeness enforced at compile time, not convention.

Records + sealed types together give Java something close to **algebraic data types**: sealed is the **sum type** ("exactly one of these shapes"), record is the **product type** ("this shape has exactly these fields") — the same idea as Haskell ADTs or Rust/Kotlin enums.

**Pattern matching for instanceof** collapses the classic cast-after-check idiom: `if (obj instanceof String s)` binds `s`, in scope only where the compiler can prove the match held (flow-typed scoping). **Record deconstruction patterns** extend this into switch: `case Circle(var r) -> Math.PI * r * r` pulls a record's components directly into local bindings without calling accessors, and these can nest (`case Add(Num(var a), Num(var b))`). **Guarded patterns** add a boolean condition via `when` (`case Circle c when c.radius() > 100 -> ...`); guarded arms must precede unguarded arms for the same type or the guarded one becomes unreachable. The single most common mistake here: adding a `default` arm to a switch over a sealed type defeats the entire exhaustiveness guarantee — a future addition to the hierarchy will silently fall through at runtime instead of failing to compile.

**`var`** is local type inference, not dynamic typing — the type is fixed at compile time from the initializer, just unwritten. Use it when the right-hand side makes the type obvious (`var shapes = new ArrayList<Shape>();`); avoid it when the inferred type would surprise a reader (an interface-returning method call). `var` cannot be used for fields, parameters, or return types.

**Text blocks** (`"""..."""`) are multi-line string literals; the compiler strips leading whitespace based on the closing delimiter's indentation and normalizes line endings — useful for embedded JSON/SQL/HTML without escape-sequence noise.

**Prove it:** Model a closed domain (e.g., a small expression tree or a set of API-result variants) as a sealed interface with record implementations, then write an exhaustive switch expression using pattern matching that handles every variant with no default branch — then add a new variant and watch every switch fail to compile until fixed.

---

## Level 7 [Advanced] — Concurrency: Threads, Executors, and Futures

**Capability:** Understand why raw Thread creation is costly, use ExecutorService and thread-pool variants, submit Callable and handle Future, compose async work with CompletableFuture, use the j.u.c toolkit appropriately, describe virtual threads/structured concurrency conceptually.

**Cluster:** Threads and thread-creation cost, the Executor/thread-pool model, Runnable vs. Callable vs. Future, CompletableFuture composition, the java.util.concurrent toolkit (concurrent collections, locks, atomics, latches/semaphores), virtual threads and structured concurrency, failure modes of shared mutable state.

**Teaching.** A Java `Thread` wraps an OS thread — creating one costs a system call, a stack allocation (roughly a megabyte by default; verify per JDK), and scheduling overhead. That cost is fine at modest concurrency but breaks down at thousands of simultaneous I/O-bound tasks, which shaped Java concurrency's entire history. `start()` schedules; `join()` blocks the caller until completion — the foundational primitive everything else builds on.

**Executor** separates *submitting* work from *running* it. `ExecutorService` adds lifecycle control (`shutdown`, `awaitTermination`) and `submit()` for `Callable` tasks. `Executors` factories: `newFixedThreadPool(n)` (bounded threads, unbounded queue — good for known CPU-bound parallelism), `newCachedThreadPool()` (grows on demand — bursty I/O), `newSingleThreadExecutor()` (ordered, one at a time), `newScheduledThreadPool(n)` (periodic/delayed jobs). No factory is universally correct — match it to your work profile.

**Runnable** has no return value and can't throw checked exceptions; **Callable<V>** returns a value and can throw. Submitting a `Callable` yields a **Future<V>** — a handle you can poll (`isDone()`), cancel, or block on via `get()`. Always prefer the timed overload, `get(timeout, unit)`, over the bare `get()`, which can hang forever if a task never completes.

**CompletableFuture<T>** fixes `Future`'s core limitation — you can only block and wait — by being both a `Future` and a manually-completable promise with a rich combinator API: `thenApply` (transform, like map), `thenCompose` (chain a dependent async step, like flatMap), `thenCombine` (merge two independent futures), `allOf`/`anyOf` (fan-in), `exceptionally`/`handle` (recover from failure), `orTimeout`/`completeOnTimeout` (attach a deadline). Without an explicit executor, it defaults to the shared `ForkJoinPool.commonPool()` — in server code, always pass your own executor so you control the thread budget and can shut it down.

The **java.util.concurrent** toolkit beyond executors/futures: **concurrent collections** — `ConcurrentHashMap` (fine-grained locking, far better than `Collections.synchronizedMap` under contention), `CopyOnWriteArrayList` (lock-free reads, copy-on-write, good for read-heavy lists), `BlockingQueue` (bounded producer/consumer hand-off). **Locks** — `ReentrantLock` (tryLock, timed/interruptible acquisition), `ReadWriteLock`, `StampedLock` (optimistic reads). **Atomics** — `AtomicInteger`/`AtomicLong`/`AtomicReference` via CPU compare-and-swap, `LongAdder` for high-contention counters. **Coordination** — `CountDownLatch` (one-shot wait-for-N-events), `CyclicBarrier` (reusable rendezvous), `Semaphore` (bound concurrent access to N), `Phaser` (flexible multi-phase).

**Virtual threads** (Project Loom, standard since Java 21) are JVM-managed lightweight threads multiplexed onto a small pool of OS "carrier" threads — cheap enough to spawn in the hundreds of thousands, eliminating the historical reason to avoid blocking calls. `Executors.newVirtualThreadPerTaskExecutor()` lets you write plain blocking-style code that scales like async code. **Structured concurrency** (`StructuredTaskScope`, preview status — verify current JDK) scopes subtask lifetimes to a block: all forked tasks complete or are cancelled together before the block exits, eliminating the class of bug where a task outlives the code that started it.

Failure modes to know by name: **race condition** (unsynchronized read-modify-write), **visibility failure** (a write never observed by another thread's stale cache — full treatment in Level 8), **deadlock** (circular lock waits), **thread leak** (an executor never shut down — non-daemon threads block JVM exit), **starvation** (a thread perpetually denied CPU/lock).

**Prove it:** Build a small concurrent task runner that fans out independent work across an executor and composes results with CompletableFuture (or virtual threads), correctly handling per-task timeouts, exceptions in one branch without killing the others, and clean shutdown (`shutdown()` → `awaitTermination()` → `shutdownNow()` if it doesn't drain).

---

## Level 8 [Advanced] — The Java Memory Model and Correct Concurrency

**Capability:** Reason from happens-before to determine cross-thread visibility, know what volatile does and doesn't guarantee, know why double-checked locking needs volatile, understand how synchronized provides both mutual exclusion and a memory barrier, design for immutability and safe publication rather than testing concurrency into existence.

**Cluster:** The happens-before relationship, visibility vs. atomicity, why unsynchronized reads see stale values, volatile's guarantees and limits, synchronized and intrinsic locks, immutability and safe publication, data races, principled reasoning over empirical testing.

**Teaching.** Each CPU core caches values it writes; another core reading the same variable may read its own stale cache rather than main memory — this is not a hardware bug, it's what makes modern CPUs fast. The **Java Memory Model (JMM)**, formalized in JLS Chapter 17, doesn't promise perfect shared memory; it defines a partial order of **happens-before** edges, and visibility is guaranteed *only* across those edges. Four sources create them: (1) **program order** within one thread; (2) **monitor unlock → subsequent lock** of the same monitor; (3) **volatile write → subsequent volatile read** of the same variable; (4) **`Thread.start()`** happens-before any action in the started thread, and all actions in a thread happen-before its **`join()`** returns. Everywhere else — an unsynchronized read of a field another thread just wrote — there is *no guarantee at all*; the compiler, JIT, and CPU may reorder, cache, or speculate freely.

The core mindset shift: **a concurrent program is not correct because it passes testing.** Testing reveals the presence of bugs, never their absence, because timing-dependent failures can hide for millions of runs and surface on a different JVM, GC, or CPU. Correctness means being able to point to an explicit happens-before chain covering every shared write and its subsequent read.

**Visibility** and **atomicity** are distinct problems, frequently conflated. Visibility asks: can thread B ever see thread A's write? Atomicity asks: does an operation complete as one indivisible unit? `volatile` solves visibility completely but *not* atomicity — `count++` is read-increment-write, three steps; two threads can both read the same stale value and lose an update even with `count` declared `volatile`. A **data race** — two threads accessing a variable, at least one a write, with no happens-before edge between them — gives the program **unspecified behavior** for those accesses under the JMM (not memory corruption, but arbitrary logical values).

**`volatile`** guarantees every read/write hits main memory (never cached in a register), establishes write-happens-before-subsequent-read, and prevents reordering across that access — but never makes compound operations atomic. Appropriate for one-writer/many-readers flags or references. **`synchronized`** acquires/releases the monitor, guarantees mutual exclusion, and establishes a happens-before edge across the unlock/lock pair — giving you both visibility *and* atomicity, at the cost of contention. The proof pattern to internalize: "Thread A writes X then releases lock L; Thread B acquires L (happens-after A's release) then reads X; unlock-happens-before-lock, so B is guaranteed to see A's write." Every accessor of shared state — reads included — must acquire the *same* lock, or the guarantee is void.

**Immutability and safe publication** sidestep most of this. The JMM gives `final` fields a special guarantee: once a constructor returns normally, any thread obtaining a reference sees the correctly initialized `final` fields with no further synchronization — *provided the reference wasn't leaked during construction* (never pass `this` to another thread or register it on an event bus before the constructor finishes). **Safe publication** mechanisms: a `static` field set during class init (JVM handles synchronization), a `volatile` field, a field guarded by a lock the reader also acquires, or a `java.util.concurrent` structure that documents the guarantee. Storing a mutable reference in a plain field and reading it from another thread is *not* safe, even if the object is never mutated afterward.

`java.util.concurrent.atomic` classes (`AtomicInteger`, etc.) wrap a single variable with CAS-based compound operations that are both atomic and establish happens-before — often faster than a full lock for single-variable work. `ReentrantLock` matches `synchronized`'s memory semantics with extra capability (timed/interruptible acquisition). The classic **double-checked locking** bug — checking a `static` singleton field without `volatile` — lets a reader observe a non-null reference to a partially-constructed object because the JIT may reorder the field write before the constructor finishes; fix with `volatile` or the initialization-on-demand holder idiom (a nested static class, relying on the JVM's guaranteed-atomic class initialization).

**Prove it:** Take a deliberately racy class, diagnose the specific visibility or atomicity bug in happens-before terms, fix it with the *minimal* correct tool (immutability, volatile, a lock, or an atomic), and explain in one paragraph why the fix is sound — naming the exact happens-before chain.

---

## Level 9 [Expert] — The JVM: Runtime, Memory, and Garbage Collection

**Capability:** Explain class loading/linking, heap-vs-stack, why object layout matters; understand JIT warmup and why benchmarks must account for it; compare GC families qualitatively; read GC logs and heap dumps to distinguish allocation storms from true leaks.

**Cluster:** JVM architecture (class loading, linking, runtime data areas), heap-vs-stack and object layout, JIT compilation and warmup, GC fundamentals (generational hypothesis, reachability, collector families and tradeoffs), qualitative tuning, reading GC logs/heap dumps/flight-recorder data.

**Teaching.** The mental model for this whole level: **the JVM knows nothing about your intent; it only knows reachability.** Every pause, leak, and tuning decision traces back to that one rule.

**Class loading** happens in three phases — load (read the `.class` bytes), link (verify, prepare, resolve), initialize (`<clinit>`) — performed lazily, which explains part of production warmup behavior. The JVM process contains the **heap** (all `new`'d objects, GC-managed, shared across threads), **Metaspace** (off-heap class metadata — leaking class loaders during hot-deploy grows this unboundedly toward a native OOM), per-thread **stacks** (method frames, popped on return, never GC'd — exhausting one throws `StackOverflowError`), and the **PC register** (tracks the executing bytecode instruction per thread).

Every object begins with a **mark word** (hash code, lock state, GC age) and a **class pointer** — together the **object header**, typically 12–16 bytes before your own fields, which is why primitive arrays dramatically outperform boxed collections for large numeric datasets. **Compressed oops** shrink 64-bit addresses into 32-bit slots below a heap-size threshold; crossing that threshold silently doubles reference size. Generational collectors split the heap into **young generation** (Eden + two Survivor spaces, collected by cheap frequent **minor GCs**, with survivors **promoted** to old gen after enough cycles) and **old generation** (collected by expensive, rarer **major/full GCs**) — this exploits the **generational hypothesis**: most objects die young.

**JIT compilation**: HotSpot interprets bytecode first, profiles it, then compiles hot methods — C1 (fast, modest optimization) first under **tiered compilation**, then C2 (slow, aggressive: inlining, loop unrolling, escape analysis, lock elision) for the hottest methods. **Escape analysis** can eliminate heap allocation entirely for objects proven never to escape their creating method. **Warmup** is the pre-C2 period; always discard early benchmark iterations (use JMH, which handles this correctly) and expect the first minutes of production traffic to look artificially slow.

GC works by **reachability tracing** from **GC roots** (thread-stack locals, static fields, JNI references) — anything unreached is garbage. A **Stop-the-World (STW) pause** halts all application threads for GC safety; your p99 latency spikes are these pauses directly. The fundamental tradeoff is **throughput vs. latency**: throughput-oriented collectors batch work in large STW pauses (good for batch jobs); latency-oriented collectors do most work concurrently for a steady CPU tax but millisecond-range pauses (good for services). Collector families (verify availability/defaults per your JDK): **Serial** (single-threaded, tiny heaps only), **Parallel** (multi-threaded STW, throughput-oriented), **G1** (region-based, mostly-concurrent old-gen collection, tunable via `MaxGCPauseMillis`, often the modern default), **ZGC**/**Shenandoah** (near-fully-concurrent, sub-millisecond pause targets regardless of heap size, at some CPU cost). Decision process: start with the default, measure, only switch when GC logs show the collector itself — not your code — is the bottleneck.

Reading a **GC log** line like `76M->24M(256M) 8.432ms` means heap-before → heap-after (total heap) in an 8.4ms pause; a `Pause Full` entry running seconds means Allocation Failure — the old gen couldn't find space fast enough, from a leak, undersized heap, or promotion storms. Key signals: pause duration trend, whether heap-after-GC keeps climbing (a leak) vs. stabilizing (fine but maybe undersized), Full GC frequency (any in a latency-sensitive service is a red flag). A **heap dump** (`jmap -dump:live,...`) captures every object; tools like Eclipse MAT surface a **dominator tree** — which objects retain the most memory — and a **leak suspects** report. Classic leak patterns: an unbounded static collection, a listener registered but never deregistered, a `ThreadLocal` never cleared in a pooled thread. **JFR (Flight Recorder)** provides low-overhead continuous profiling (memory, code hotspots, thread states, GC) viewable in JDK Mission Control.

The disciplined workflow: define the symptom precisely → enable GC logging (and `HeapDumpOnOutOfMemoryError`) → parse the log for pause/frequency/heap-trend → if leaking, capture and analyze a heap dump, tracing the dominator tree back to a GC root → if pausing without leaking, use JFR to find allocation hot paths or undersized-heap concurrent-mark overruns → propose a fix *justified by the evidence*, never by "everyone uses ZGC now" → verify with the same load test.

**Prove it:** Take a service or benchmark with a memory or pause problem, capture GC logs and a heap dump, identify the root cause (a retained collection, an allocation hot path), and propose a change — collector choice, heap sizing, or code fix — justified by the evidence.

---

## Level 10 [Master] — Modules, Tooling, and Architecting Java Systems

**Capability:** Navigate the module system (module-path vs. classpath, exports/requires/opens, migration realities), make deliberate build-tooling decisions (dependency graph hygiene, reproducible builds), reason about API compatibility/versioning, make cross-cutting architectural decisions for long-lived multi-team systems.

**Cluster:** The module system, build tooling and dependency management, packaging and runtime images, API and library design, JVM language interop, cross-cutting architectural decisions.

**Teaching.** This level shifts the question from "how does this code work?" to "how does this system hold together over years, across teams, through dozens of dependency upgrades?" — architecture is largely the discipline of deciding *what cannot touch what, and why, in writing.*

The **module system** (JPMS, standard since Java 9) adds a unit above the package: a **module**, declared in `module-info.java`, naming what it `requires` and `exports`. Before modules, `public` meant visible to the entire classpath; modules add a real boundary — a type can be `public` within its module yet entirely invisible outside it if its package isn't exported. `exports pkg to specificModule` gives a qualified, friend-module-only export. Migration is not forced: code on the **classpath** with no `module-info.java` runs in the **unnamed module** (reads everything, old behavior preserved); a non-modular JAR placed on the **module path** becomes an **automatic module** (synthetic name, grants full read access) — the ramp for libraries not yet modularized. The module system also blocks reflective access to non-exported packages by default; frameworks doing deep reflection (Spring, Hibernate, serializers) need explicit `opens` declarations or `--add-opens` — the single most common migration pain point. Remember: `exports` is compile-time visibility; `opens` is runtime reflective access — a package can have either, both, or neither.

**Build tooling**: **Maven** (declarative `pom.xml`, fixed lifecycle compile→test→package→install→deploy, "nearest wins" dependency resolution that can silently downgrade a transitive dependency) and **Gradle** (Groovy/Kotlin DSL, DAG-of-tasks model enabling incremental builds, dependency **locking** that pins every resolved version to a committed lock file for a truly **reproducible build**). Both support importing a **BOM** (Bill of Materials — a curated version set, e.g. Spring Boot's) so large orgs avoid version-skew without hand-pinning every dependency. Auditing the dependency graph (`mvn dependency:tree` / `gradle dependencies`) surfaces version conflicts and unwanted transitive pulls, fixable via `<exclusion>`/`exclude` and pinned `<dependencyManagement>`.

**Packaging** options: a **fat/uber JAR** (all dependencies repacked into one artifact — simple but risks resource-name collisions like duplicate `META-INF/services` entries, fixable via a merge-service-files transformer); a **thin JAR + layered dependencies** (Docker-friendly — the dependency layer changes rarely and caches well, only the small app layer changes per deploy); a **jlink custom runtime image** (a minimal self-contained JRE with only the modules you use — requires full modularization); or a **GraalVM native image** (instant startup, low memory, but every reflective/dynamic-proxy/resource use must be declared in reachability metadata).

**API design** for code other teams or external consumers depend on: follow **semantic versioning** (patch = fixes, minor = additive/compatible, major = breaking) and actually document the policy; deprecate with `@Deprecated(since=..., forRemoval=...)` and always name the replacement; a `sealed interface` in a public API is a deliberate commitment that the hierarchy is closed — only use it when you own every implementation, and use `non-sealed` to deliberately reopen a branch; distinguish **source compatibility** (still compiles against the old API) from **binary compatibility** (old compiled callers still link correctly) — removing a method breaks both, changing a return type from `int` to `long` is usually source-compatible but binary-incompatible; tools like `japicmp` automate this check in CI.

**JVM language interop**: Kotlin compiles to the same bytecode and interoperates with Java almost seamlessly (a few annotation conventions like `@JvmStatic` smooth the edges; Kotlin's nullable/non-nullable distinction surfaces as null checks at Java call sites); Scala and Groovy are usable from Java but need more deliberate adapter layers due to Scala-specific runtime types and Groovy's dynamic dispatch.

**Architecture for long-lived systems** is the practice of deciding — and recording — dependency direction. Module boundaries are the *hard* enforcement (compiler-checked); package conventions plus **ArchUnit** tests (JUnit tests asserting structural rules like "domain must not depend on infrastructure," running in CI) are the *soft*, incrementally-adoptable enforcement. **ADRs** (Architectural Decision Records) — short, written close to the decision — capture context, the decision, alternatives considered, and consequences; an ADR written months after the fact is archaeology, not memory. The practical workflow: draw the boundary map on paper first, add module descriptors (or ArchUnit rules if not modularizing yet), audit and pin the dependency graph, enable locking, choose and justify a packaging strategy, add one ArchUnit test per architectural rule, and write the ADR. Common failure modes to avoid: over-modularizing prematurely (twenty modules that should be three), letting ArchUnit rules go stale by skipping them in CI, and assuming classpath-era reflection tricks will survive a move to the module path unchanged.

**Prove it:** Take a multi-package application and harden it into a deliberately architected system — clear module or package boundaries with enforced encapsulation, a reproducible build with a managed dependency graph, and a short ADR defending your boundary, versioning, and runtime-packaging choices.

---

## Glossary

**Abstract class** — Non-instantiable class mixing concrete and abstract methods; used when subclasses share real state or partial implementation.

**Access modifier** — `public`/`protected`/package-private/`private`; controls visibility of a class, field, or method.

**Atomic** — An operation completing as an indivisible unit with respect to other threads; `java.util.concurrent.atomic` provides CAS-based lock-free atomics.

**AutoCloseable / Closeable** — Single-method interfaces (`close()`) enabling try-with-resources; `Closeable` narrows the thrown type to `IOException`.

**Autoboxing / Unboxing** — Compiler-inserted conversion between a primitive and its wrapper class, and back.

**Bounded type parameter** — A generic type variable constrained with `extends`/`super`.

**Bytecode** — The platform-neutral instruction set `javac` emits into `.class` files, executed by the JVM.

**Callable / Future** — `Callable<V>` returns a value and may throw checked; submitting one yields a `Future<V>` handle to the eventual result.

**Checked / Unchecked exception** — Checked (non-`RuntimeException` subclasses of `Exception`) requires caller handling; unchecked (`RuntimeException`/`Error`) does not.

**Class loader** — JVM subsystem locating and defining `.class` bytecode; bootstrap/platform/application form a delegation hierarchy.

**CompletableFuture** — A `Future` that can be completed manually and composed via `thenApply`/`thenCompose`/`exceptionally`/`allOf` without blocking.

**Composition over inheritance** — Prefer a "has-a" delegating field over an "is-a" subclass relationship unless the semantic is-a is genuine.

**Data race** — Concurrent access to shared memory, at least one write, no happens-before edge; behavior is unspecified under the JMM.

**Dynamic dispatch** — Runtime resolution of which method implementation runs, based on actual object type; the mechanism behind polymorphism.

**Enum** — A full Java class whose instances are a fixed, compile-time-known set; can carry fields, constructors, methods.

**Equals/hashCode contract** — Equal objects must share a hash code; violating it silently corrupts hash-based collections.

**Executor / ExecutorService** — Decouples task submission from execution; the latter adds lifecycle management and `Callable` submission.

**Functional interface** — An interface with exactly one abstract method; the valid target type for a lambda or method reference.

**Garbage collection (GC)** — Automatic reclamation of heap memory unreachable from any GC root.

**Generational hypothesis** — Most objects die young; motivates dividing the heap into young/old generations with different collection strategies.

**Generics / Type erasure** — Compile-time type parameterization; erased to raw types in bytecode, so `new T[]` and generic `instanceof` are illegal.

**Happens-before** — The JMM's partial order over program actions; A happens-before B guarantees B sees A's writes.

**Heap / Stack** — Heap: shared, GC-managed, holds all objects. Stack: per-thread, holds method frames, popped on return, never GC'd.

**Immutability / Safe publication** — An object whose state can't change after construction; safely published (via volatile, final field, lock, or concurrent structure) needs no further synchronization.

**JIT (Just-In-Time) compilation** — Runtime compilation of hot bytecode to native code, via tiered C1 (fast) then C2 (optimizing) compilers.

**JVM** — The runtime engine loading, verifying, and executing bytecode; manages memory, GC, and JIT compilation.

**Lambda / Method reference** — An anonymous function value satisfying a functional interface; a method reference is shorthand for a lambda that only forwards a call.

**Module (JPMS)** — A named, versioned set of packages declared via `module-info.java`, with `exports`/`requires`/`opens` controlling cross-module visibility.

**Optional<T>** — A container signaling possible absence at the type level; a return-type tool, never a field or parameter type.

**Pattern matching** — Testing a value against a shape (type, structure, condition) and binding matched parts; includes `instanceof` patterns and record deconstruction in switch.

**PECS** — Producer Extends, Consumer Super: the rule for choosing `? extends T` vs `? super T` wildcards.

**Polymorphism** — One method call producing different behavior depending on the actual runtime type of the receiver.

**Record** — A compiler-generated immutable data carrier with canonical constructor, accessors, and structural equals/hashCode/toString.

**Sealed class/interface** — Restricts which types may directly extend/implement it via `permits`, enabling compiler-verified exhaustive switches.

**Stream** — A lazy pipeline (source → intermediate ops → terminal op) over a sequence; not a data structure, single-use.

**Synchronized / volatile** — `synchronized` provides mutual exclusion + a happens-before edge (visibility + atomicity); `volatile` provides visibility only, not compound atomicity.

**Thread pool / Virtual thread** — A reusable set of OS threads amortizing creation cost; a virtual thread is a JVM-scheduled lightweight thread multiplexed onto few OS carrier threads.

**Try-with-resources** — A `try` guaranteeing `close()` on every exit path, attaching close-time exceptions as suppressed exceptions on the primary.

**Wildcard** — A `?` generic type argument (unbounded, `? extends T`, or `? super T`) enabling controlled covariance/contravariance at a use site.

---

*Version-specific details (exact JDK numbers, GC flag names, preview-feature status) evolve across releases — verify against current OpenJDK/JDK release notes and JEP index for your target version.*
