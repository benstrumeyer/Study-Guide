---
tags: [java, jvm, dictionary, reference]
title: Java — Language and JVM: Exhaustive Glossary
---

# Java — Language and JVM: Exhaustive Glossary

Alphabetically sorted. Every term defined plainly. Brief examples where they clarify. Version-specific limits (heap sizes, module counts, etc.) are intentionally kept qualitative — verify current numbers in the official JDK release notes and JEP index.

---

## A

**Abstract class** — A class declared with the `abstract` keyword that cannot be instantiated directly; it exists to be subclassed. It may contain a mix of concrete and abstract (body-less) methods, unlike an interface which (before default methods) could only declare contracts. Use an abstract class when subclasses genuinely share state or partial implementations.

**Access modifier** — A keyword that controls the visibility of a class, field, method, or constructor: `public` (everywhere), `protected` (same package + subclasses), package-private (no keyword, same package only), and `private` (declaring class only). Choosing the most restrictive modifier that still works is the core of encapsulation.

**Atomic** — An operation or variable that completes as an indivisible unit with respect to other threads. The `java.util.concurrent.atomic` package provides classes such as `AtomicInteger` and `AtomicReference` that use CPU-level compare-and-swap instructions to allow lock-free thread-safe updates. An atomic read-modify-write on these classes cannot be interleaved with another thread's operation on the same variable.

**AutoCloseable** — An interface in `java.lang` with a single method `close() throws Exception`. Any class implementing it can be used in a try-with-resources block, guaranteeing `close()` is called even if an exception is thrown. `Closeable` (used by I/O streams) is a more specific subtype that restricts the thrown type to `IOException`.

**Autoboxing** — The automatic conversion the compiler inserts between a primitive type and its corresponding wrapper class. Writing `Integer i = 42;` causes the compiler to emit `Integer.valueOf(42)` — the primitive `int` is "boxed" into an `Integer` object. The reverse (wrapper to primitive) is called unboxing; both carry a small runtime cost and can produce surprising `NullPointerException`s when unboxing a `null` wrapper.

---

## B

**Bounded type parameter** — A generic type variable constrained with `extends` or `super`. `<T extends Comparable<T>>` limits `T` to types that implement `Comparable`, allowing the method body to call `compareTo`. An upper bound (`extends`) restricts what types may be passed in; a lower bound (`super`) restricts in the opposite direction and appears mainly in wildcard positions.

**Bytecode** — The platform-neutral binary instruction set produced by the Java compiler (`javac`) and stored in `.class` files. The JVM interprets or JIT-compiles bytecode at runtime rather than executing it directly on the CPU. Because bytecode is standardized, languages other than Java (Kotlin, Scala, Groovy) can compile to bytecode and run on the same JVM.

---

## C

**Callable** — A functional interface in `java.util.concurrent` similar to `Runnable` but with a return value and the ability to throw a checked exception: `V call() throws Exception`. A `Callable` is typically submitted to an `ExecutorService`, which returns a `Future<V>` to retrieve the result later.

**Checked exception** — An exception that the compiler requires you to either catch or declare in the method signature with `throws`. All exceptions that extend `Exception` but not `RuntimeException` are checked (e.g., `IOException`, `SQLException`). The intent is to force callers to acknowledge recoverable error conditions, though in practice many developers find them verbose and work around them.

**Class** — The fundamental unit of object-oriented structure in Java. A class definition specifies fields (state), methods (behavior), and constructors. Every object is an instance of exactly one class (though it satisfies the types of all its superclasses and interfaces). The `class` keyword introduces the declaration; `new` creates instances.

**Class loader** — A JVM subsystem responsible for finding `.class` files or bytecode in other sources (JARs, network, generated code) and defining the corresponding `Class` objects in the JVM's method area. The three built-in loaders form a delegation hierarchy: bootstrap (core JDK classes), platform (formerly extension), and application (classpath). Custom class loaders power hot-reload frameworks, OSGi containers, and application servers.

**Classpath** — The search path the JVM and compiler use to locate `.class` files and JARs at runtime. Specified via the `-classpath`/`-cp` flag or the `CLASSPATH` environment variable. The classpath model is flat and unordered, which causes the infamous "JAR hell" of conflicting versions; the module system introduced in Java 9 addresses this with explicit module declarations.

**Closure** — In Java's context, an anonymous class or lambda that "closes over" variables from its enclosing scope. Because Java closures do not capture a mutable cell, the captured variable must be effectively final (the compiler rejects anything else). True mutable closures can be approximated by capturing a single-element array or an `AtomicReference`.

**Collector** — A terminal `Stream` operation strategy defined by the `Collector` interface, used with `Stream.collect()`. Built-in collectors in `Collectors` cover grouping (`groupingBy`), partitioning (`partitioningBy`), joining (`joining`), counting, averaging, and more. You can compose collectors or write a custom one by supplying supplier, accumulator, combiner, and finisher functions.

**Collections Framework** — The unified architecture in `java.util` for representing and manipulating groups of objects. Core interfaces: `Collection`, `List`, `Set`, `Queue`, `Deque`, `Map`. Key implementations: `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, `HashMap`, `TreeMap`, `ArrayDeque`, `PriorityQueue`. Utility operations live in `Collections` (sort, shuffle, unmodifiable views) and `Arrays`.

**CompletableFuture** — A class in `java.util.concurrent` that implements both `Future` and `CompletionStage`, allowing asynchronous pipelines to be composed without blocking. Methods like `thenApply`, `thenCompose`, and `thenCombine` chain stages; `exceptionally` and `handle` deal with errors. Unlike a plain `Future`, a `CompletableFuture` can be completed manually and supports non-blocking callbacks.

**Composition over inheritance** — A design principle favoring building behavior by delegating to collaborator objects rather than extending a class hierarchy. Inheritance is a rigid, compile-time relationship ("is-a"); composition is flexible and testable ("has-a"). In Java this often means programming to interfaces and injecting dependencies rather than subclassing concrete classes.

**Concurrency** — The ability of a program to have multiple computations in progress at the same time, either through true parallelism (multiple CPU cores) or interleaved execution on a single core. Java's concurrency toolkit spans `java.util.concurrent`, `synchronized` blocks, `volatile`, the Fork/Join framework, `CompletableFuture`, and (from recent JDK releases) virtual threads and structured concurrency.

**Constructor** — A special method-like block invoked with `new` to initialize an object. A constructor has the same name as the class, no return type, and runs after the object's memory is allocated. Constructors may be chained within a class (`this(...)`) or to the superclass (`super(...)`); the superclass chain is always called, explicitly or implicitly.

---

## D

**Data race** — A concurrency bug where two or more threads access the same memory location concurrently, at least one access is a write, and there is no happens-before relationship between them. Java's memory model does not define the behavior of a program containing a data race; you must use `volatile`, `synchronized`, or an atomic class to eliminate them.

**Default method** — A method in an interface that carries a body, introduced in Java 8. Default methods allow interfaces to be evolved (new methods added) without breaking all existing implementors. They are declared with the `default` keyword; a class can override a default method, and diamond-conflict rules specify which default wins when multiple interfaces provide competing defaults.

**Dependency graph** — In the context of build tools, a directed acyclic graph of all modules/artifacts a project depends on, including transitive dependencies. Maven and Gradle resolve this graph to produce a set of JARs on the classpath. Cycles, version conflicts, and duplicate classes all appear as problems in the dependency graph.

**Dynamic dispatch** — The runtime selection of which method implementation to call based on the actual (runtime) type of the object, not the declared (compile-time) type. Virtual method calls in Java use dynamic dispatch by default; `private`, `static`, and `final` methods do not. Dynamic dispatch is the mechanism that makes polymorphism work.

---

## E

**Effectively final** — A local variable or parameter that is never assigned after its initial assignment, even if it lacks the `final` keyword. The Java compiler allows lambdas and anonymous classes to capture variables that are effectively final (just as they can capture explicitly `final` ones). Assigning to such a variable after capture is a compile error.

**Encapsulation** — The practice of hiding internal implementation details behind a public interface so that the internals can change without affecting callers. In Java, encapsulation is enforced through access modifiers: fields are typically `private`, and public getters/setters (or fluent accessors) control the surface. Records enforce encapsulation by making all fields private and final automatically.

**Enum** — A special class type declared with `enum` whose set of instances is fixed at compile time. Enum constants are singletons; the compiler prevents instantiation via `new`. Enums can carry fields, constructors, and methods, and can implement interfaces. They support `switch` natively and provide `values()` and `valueOf()` for free. Use enums instead of `int` constants for type safety.

**Equals/hashCode contract** — The agreement between `equals(Object)` and `hashCode()` that must hold for correctness in hash-based collections: (1) if `a.equals(b)` then `a.hashCode() == b.hashCode()`; (2) `equals` must be reflexive, symmetric, transitive, and consistent; (3) `equals(null)` must return `false`. Violating this contract causes objects to silently disappear from `HashMap` and `HashSet`.

**Exception** — An object representing an abnormal condition thrown with `throw` and caught with `catch`. Java's exception hierarchy: `Throwable` → `Error` (JVM-level, generally unrecoverable) and `Exception` (application-level). `RuntimeException` and its subclasses are unchecked; everything else under `Exception` is checked. The `finally` block runs regardless of whether an exception occurred.

**Executor** — An object that runs `Runnable` tasks decoupled from the submission mechanism. The `Executor` interface has a single method `execute(Runnable)`. The richer `ExecutorService` sub-interface adds lifecycle management (`shutdown`, `awaitTermination`) and `submit` for `Callable` tasks. Prefer `ExecutorService` over raw `Thread` creation for managed concurrency.

---

## F

**Final** — A modifier with three uses: a `final` variable cannot be reassigned after initialization; a `final` method cannot be overridden; a `final` class cannot be subclassed. `final` fields in an object that is safely published are guaranteed to be visible to other threads without synchronization (per the Java Memory Model).

**Functional interface** — An interface with exactly one abstract method, which can therefore be the target of a lambda expression or method reference. The `@FunctionalInterface` annotation asks the compiler to enforce this. `java.util.function` provides a rich set of standard functional interfaces: `Function<T,R>`, `Predicate<T>`, `Consumer<T>`, `Supplier<T>`, `BiFunction<T,U,R>`, and more.

**Future** — A handle to an asynchronous computation's eventual result. `Future<V>` provides `get()` (blocking), `cancel()`, `isDone()`, and `isCancelled()`. Plain `Future` cannot be completed programmatically or chained; `CompletableFuture` adds those capabilities. `get()` throws `ExecutionException` wrapping any exception thrown by the task.

---

## G

**Garbage collection (GC)** — Automatic reclamation of heap memory occupied by objects that are no longer reachable from any GC root (thread stacks, static fields, JNI references). The JVM provides multiple GC algorithms (Serial, Parallel, G1, ZGC, Shenandoah — check current JDK docs for which are production-ready in your release). No GC is guaranteed to run at a specific time; `System.gc()` is a hint only.

**GC log** — A diagnostic log the JVM emits (enabled via JVM flags) recording each garbage collection event: collection type, pause duration, heap before and after, and more. GC logs are essential for tuning pause times and diagnosing `OutOfMemoryError`. Tools like GCEasy or the JDK's own `jhsdb` and JMC help visualize them.

**Generational hypothesis** — The empirical observation that most objects die young ("infant mortality"). Generational GCs exploit this by dividing the heap into a young generation (short-lived objects) and an old generation (long-lived survivors). Minor GCs collect only the young generation (cheap, frequent); major/full GCs collect the old generation (expensive, less frequent).

**Generics** — A mechanism for parameterizing classes, interfaces, and methods over types, enabling compile-time type safety without casting. `List<String>` is a list that the compiler knows holds `String`s. Generics are erased at runtime (see type erasure), so `List<String>` and `List<Integer>` are the same runtime class. Introduced in Java 5.

**Gradle** — A build automation tool that uses a Groovy- or Kotlin-based DSL to define builds. Gradle is the dominant build system for Android and is widely used for JVM projects. It features incremental builds, a rich plugin ecosystem, and a dependency resolution engine. Configuration lives in `build.gradle` (Groovy) or `build.gradle.kts` (Kotlin).

---

## H

**Happens-before** — A formal ordering relationship in the Java Memory Model (JMM). If action A happens-before action B, the JVM guarantees that A's effects (memory writes) are visible to B. Key happens-before edges: unlock of a monitor → subsequent lock of the same monitor; write to a `volatile` → subsequent read of the same variable; `Thread.start()` → any action in the started thread; task completion in an executor → retrieval via `Future.get()`.

**Heap** — The region of JVM memory where all objects and arrays live. The heap is managed by the garbage collector and is shared across all threads. Its size is controlled by `-Xms` (initial) and `-Xmx` (maximum) JVM flags. Objects that cannot be referenced are eventually collected; those that are referenced indefinitely (memory leaks) grow the live set until `OutOfMemoryError`.

**Heap dump** — A snapshot of all objects in the JVM heap at a point in time, captured by tools like `jmap`, `jcmd`, or triggered automatically on `OutOfMemoryError` (`-XX:+HeapDumpOnOutOfMemoryError`). Heap dumps are analyzed with tools such as Eclipse MAT or VisualVM to find memory leaks, bloated caches, or unexpected object retention.

---

## I

**Immutability** — The property of an object whose observable state cannot change after construction. Truly immutable objects (all fields `final`, no mutable references exposed) are inherently thread-safe and easy to reason about. `String`, boxed numeric types, and `java.time` classes are immutable. Records encourage immutability by making fields private and final by default.

**Instance** — A concrete object created from a class with `new`. Each instance has its own copy of instance fields. Class (static) fields are shared across all instances. "Instance" and "object" are often used interchangeably; "instance" emphasizes the relationship to a specific class.

**Interface** — A reference type that declares a contract: a set of method signatures (and optionally constants, default methods, static methods, and private methods). A class `implements` one or more interfaces, promising to provide concrete implementations for all abstract methods. Interfaces support multiple inheritance of type in Java, whereas classes support only single implementation inheritance.

---

## J

**JIT compilation (Just-In-Time)** — The process by which the JVM translates frequently executed bytecode ("hot code") into native machine code at runtime, dramatically improving throughput. The HotSpot JVM uses a tiered strategy: interpreted initially, then compiled by a fast C1 compiler, then recompiled by the optimizing C2 compiler for heavily used methods. JIT-compiled code can be deoptimized if assumptions (e.g., class hierarchy) change.

**JVM (Java Virtual Machine)** — The runtime engine that loads, verifies, and executes Java bytecode. The JVM provides a uniform execution environment across operating systems, manages memory (heap and stack allocation, garbage collection), enforces type safety, and offers services like class loading, reflection, and JIT compilation. Popular implementations include HotSpot (the reference), GraalVM, OpenJ9, and Azul Zing.

---

## L

**Lambda** — An anonymous function literal introduced in Java 8, used as a concise implementation of a functional interface. `(x, y) -> x + y` is a lambda matching any functional interface with two parameters and a return type compatible with `int`. Lambdas capture the enclosing scope by reference but only to effectively final variables. Under the hood the compiler uses `invokedynamic` rather than generating an anonymous class per call site.

---

## M

**Maven** — A build and dependency management tool for JVM projects using a declarative XML format (`pom.xml`). Maven defines a standard build lifecycle (compile, test, package, install, deploy) and resolves dependencies from repositories like Maven Central. It pioneered the concept of a structured dependency coordinate (`groupId:artifactId:version`) that Gradle and other tools also adopted.

**Method reference** — A shorthand notation for a lambda that simply calls an existing method: `String::toUpperCase` is equivalent to `s -> s.toUpperCase()`. Four forms: static method (`ClassName::method`), instance method on a particular object (`instance::method`), instance method on an arbitrary object of a type (`ClassName::method`), and constructor (`ClassName::new`).

**Module** — The unit of encapsulation above the package level, introduced by the Java Platform Module System (JPMS) in Java 9. A module is a named, versioned set of packages with an explicit `module-info.java` that declares which packages it `exports` and which other modules it `requires`. Modules allow the JDK itself to be decomposed and enable tools like `jlink` to build minimal runtime images.

**Module-path** — The JVM/compiler search path for module artifacts (JARs with `module-info.class`), specified via `--module-path`. Replaces or supplements the classpath when running modularized applications. JARs on the module-path that lack a `module-info` become "automatic modules"; JARs on the plain classpath form the "unnamed module."

---

## O

**Object identity** — The property that distinguishes one object from another regardless of their content. In Java, `==` on reference types tests identity (same heap address), not equality. Two `new String("hello")` calls produce objects that are equal (`equals` returns `true`) but not identical (`==` returns `false`). Identity is used by `IdentityHashMap` and matters for lock semantics (`synchronized` on an object uses its identity).

**Optional** — A container type (`java.util.Optional<T>`) representing a value that may or may not be present, introduced in Java 8. Intended to replace `null` returns in API design. Methods include `isPresent()`, `get()`, `orElse()`, `map()`, `flatMap()`, and `ifPresent()`. Avoid using `Optional` as a field type or method parameter; it is primarily a return type to force callers to handle absence.

---

## P

**Package** — A namespace grouping related classes and interfaces, declared at the top of source files with `package com.example.foo`. Packages control the default (package-private) visibility of types and members. Conventionally mirrored in directory structure. In the module system, modules export specific packages to control cross-module access.

**Pass-by-value** — Java always passes arguments by value. For primitive types this means a copy of the value. For objects this means a copy of the reference — the caller's variable and the parameter hold copies of the same pointer. Reassigning the parameter inside a method does not affect the caller's variable, but mutating the object through the parameter does.

**Pattern matching** — The ability to test an expression against a pattern and, upon a successful match, extract or bind parts of it. Java introduced pattern matching incrementally: `instanceof` patterns in Java 16 (`if (obj instanceof String s) { ... }`), switch patterns in later releases, and record deconstruction patterns. See also: switch expression, sealed class.

**PECS (Producer Extends, Consumer Super)** — A mnemonic for choosing wildcard bounds in generic APIs. Use `? extends T` when a collection produces (is read from as) `T`; use `? super T` when a collection consumes (is written to as) `T`. Example: `Collections.copy(List<? super T> dest, List<? extends T> src)` — `src` produces `T`, `dest` consumes `T`.

**Polymorphism** — The ability of a single method call or variable to refer to objects of different types and invoke behavior appropriate to the actual type. Java supports subtype polymorphism (a `Shape` variable holding a `Circle`) and ad-hoc polymorphism (method overloading). Runtime polymorphism (overriding + dynamic dispatch) is the workhorse of object-oriented design.

**Primitive type** — One of the eight built-in non-object types: `boolean`, `byte`, `short`, `int`, `long`, `float`, `double`, `char`. Primitives are stored directly (no object header overhead), live on the stack or inline in arrays/objects, and are passed by value. They cannot be `null`, cannot be used as generic type arguments, and require boxing to be stored in collections.

---

## R

**Record** — A concise immutable data carrier declared with `record`, introduced as a standard feature in Java 16. `record Point(int x, int y) {}` automatically generates a canonical constructor, accessors (`x()`, `y()`), `equals`, `hashCode`, and `toString`. Records cannot extend classes (they implicitly extend `java.lang.Record`) but can implement interfaces. Custom compact constructors allow validation without boilerplate.

**Reference type** — Any type that is not a primitive — classes, interfaces, arrays, enums, records, and annotations. Variables of reference type hold a reference (pointer) to an object on the heap, or `null`. Assignment copies the reference, not the object. The JVM tracks references to determine reachability for garbage collection.

**Runtime image** — A custom, minimal JRE built with the `jlink` tool by selecting only the JDK modules an application actually needs. The resulting image is self-contained, typically smaller than a full JRE, and suitable for container or embedded deployment. Requires that the application (and all dependencies) be fully modularized or placed on the module-path.

---

## S

**Safe publication** — Making an object visible to other threads in a way that guarantees they see a fully constructed state. An object is safely published by: storing it in a `volatile` field, storing it in an `AtomicReference`, storing it in a properly synchronized field, or publishing it in a `final` field of a properly constructed object. Publishing through a non-synchronized field can expose a partially constructed object.

**Sealed class** — A class or interface that restricts which other classes may extend or implement it, declared with `sealed` and a `permits` clause (Java 17+). `sealed class Shape permits Circle, Rectangle {}` means no other class may extend `Shape`. Sealed classes work with pattern matching in `switch` to enable exhaustiveness checks at compile time, bringing algebraic data type safety to Java.

**Semantic versioning** — A versioning scheme (`MAJOR.MINOR.PATCH`) where: incrementing MAJOR signals breaking API changes, incrementing MINOR signals backward-compatible new features, and incrementing PATCH signals backward-compatible bug fixes. Maven and Gradle dependency resolution uses semantic versioning conventions to express compatibility ranges, though enforcement relies on discipline rather than tooling.

**Stack** — Per-thread memory storing method activation frames (local variables, operand stack, return address). When a method is called, a frame is pushed; when it returns, the frame is popped. Stack memory is not garbage collected — it is reclaimed automatically on frame pop. A `StackOverflowError` occurs when recursion (or infinite mutual calls) exceeds the stack depth. Unlike the heap, the stack is not shared between threads.

**Static** — A modifier meaning "belonging to the class rather than any instance." Static fields are shared across all instances; static methods can be called without an object; static nested classes do not hold a reference to the enclosing instance. Static initializers (`static { }`) run once when the class is loaded. Static members cannot access instance fields or `this`.

**Stream** — A lazy pipeline over a sequence of elements, introduced in Java 8 via `java.util.stream`. Streams support intermediate operations (`filter`, `map`, `sorted`, `distinct`, `limit`) that transform the pipeline and terminal operations (`collect`, `forEach`, `reduce`, `count`, `findFirst`) that trigger execution. Streams are not data structures — they do not store elements — and are consumed once. Parallel streams split work across the common fork-join pool.

**Structured concurrency** — A paradigm (incubating/preview in recent JDK releases — verify current status) where the lifetimes of concurrent subtasks are scoped to a block: all tasks started within a `StructuredTaskScope` are guaranteed to complete (or be cancelled) before the block exits. This mirrors structured programming's guarantee that control always returns from a called block, making concurrent code easier to reason about and debug.

**Switch expression** — An extension of the traditional `switch` statement (standard in Java 14) that produces a value. Arrow-label form (`case X -> expr`) eliminates fall-through bugs and requires exhaustiveness for expressions. Switch expressions work with sealed classes and pattern matching to provide compile-time exhaustiveness checking.

**Synchronized** — A keyword that makes a block or method mutually exclusive: only one thread may execute within the monitored region at a time. `synchronized(lock) { ... }` acquires the intrinsic (monitor) lock on `lock` before entering and releases it on exit. Instance method synchronization uses `this` as the lock; class method synchronization uses the `Class` object. Synchronization also establishes happens-before edges.

---

## T

**Text block** — A multi-line string literal introduced in Java 15 (standard), delimited by triple double-quotes. Leading indentation is automatically stripped based on the position of the closing `"""`. Text blocks simplify embedding JSON, SQL, HTML, or other structured text in source code without escape sequences. Line endings are normalized to `\n`.

**Thread pool** — A managed collection of worker threads that pick up tasks from a queue, avoiding the overhead of creating and destroying threads for each task. `Executors.newFixedThreadPool(n)` creates a pool of `n` threads. Thread pools bound resource usage, improve throughput for short tasks, and allow back-pressure via bounded queues. The Fork/Join pool is a specialized work-stealing pool used by parallel streams and `CompletableFuture`.

**Try-with-resources** — A `try` statement that declares one or more resources (variables of `AutoCloseable` type) in its header; the JVM guarantees each resource's `close()` method is called when the block exits, whether normally or via exception. Suppressed exceptions (from `close()` when another exception is already in flight) are attached to the primary exception and accessible via `getSuppressed()`.

**Type erasure** — The process by which the Java compiler removes generic type information from bytecode, replacing type parameters with their bounds (or `Object` if unbounded). At runtime, `List<String>` and `List<Integer>` are both just `List`. This preserves binary compatibility with pre-generics code but prevents generic type information from being inspected via reflection and prohibits certain patterns (e.g., `new T()`, `instanceof List<String>`).

---

## U

**Unchecked exception** — An exception that the compiler does not require you to catch or declare: all subclasses of `RuntimeException` (e.g., `NullPointerException`, `IllegalArgumentException`, `IndexOutOfBoundsException`) and `Error`. Unchecked exceptions represent programming errors or unrecoverable JVM conditions. Modern APIs often prefer unchecked exceptions to avoid the verbosity burden of checked exceptions.

---

## V

**Var** — A type-inference keyword (introduced in Java 10 for local variables) that lets the compiler infer the variable's type from the initializer. `var list = new ArrayList<String>();` is equivalent to `ArrayList<String> list = ...`. `var` is not a type; it cannot be used for fields, parameters, or return types. It reduces verbosity without sacrificing static typing.

**Virtual thread** — A lightweight thread managed by the JVM rather than the OS, introduced as a standard feature in Java 21 (Project Loom). Virtual threads are cheap enough to create in the millions; they are parked and unparked by the JVM scheduler, which multiplexes them onto a small pool of OS "carrier" threads. They enable blocking-style code to scale like async code without callbacks or reactive frameworks.

**Volatile** — A field modifier guaranteeing that reads and writes to the field are always performed from/to main memory rather than a thread-local cache. Writing to a `volatile` variable happens-before every subsequent read of that variable. `volatile` prevents visibility bugs but does not make compound actions (check-then-act, read-modify-write) atomic — use `synchronized` or atomics for those.

---

## W

**Wildcard** — A generic type argument written as `?`, representing an unknown type. `List<?>` accepts a list of any element type (useful for read-only code). Upper-bounded wildcards (`? extends T`) allow reading as `T`; lower-bounded wildcards (`? super T`) allow writing `T`. Wildcards enable API flexibility without sacrificing type safety; see PECS for the selection rule.

---

## Additional Terms

**Annotation** — Metadata attached to code elements (classes, methods, fields, parameters) using `@` syntax, defined as `@interface`. Annotations can be processed at compile time (annotation processors, e.g., for code generation) or at runtime via reflection. Common built-in annotations: `@Override`, `@Deprecated`, `@SuppressWarnings`, `@FunctionalInterface`.

**Assertion** — A compile-time-optional runtime check written as `assert condition : "message"`. Assertions are disabled by default in production (must be enabled with `-ea` JVM flag) and are intended for debugging invariants, not input validation. Do not use assertions to validate public API arguments — use `IllegalArgumentException` instead.

**Cast** — An explicit instruction to treat a reference or primitive as a different type: `(String) obj`. A narrowing reference cast that fails at runtime throws `ClassCastException`. Use `instanceof` (or pattern matching `instanceof`) before casting to avoid this. Primitive casts follow numeric widening/narrowing rules defined by the JLS.

**Classpath hell (JAR hell)** — The class of problems arising from the flat, unversioned classpath model: multiple JARs providing the same class, incompatible versions of a library on the classpath, or classes from different loaders that appear identical but are actually distinct. The module system mitigates this through explicit module declarations and strong encapsulation.

**Comparable** — A functional interface in `java.lang` declaring `compareTo(T other)`. A class implementing `Comparable` defines its natural ordering, which is used by `Collections.sort`, `Arrays.sort`, `TreeMap`, and `TreeSet` by default. The contract: `compareTo` must be consistent with `equals` (though violations are tolerated with a warning in the Javadoc).

**Comparator** — A separate ordering strategy for objects, defined by the `Comparator<T>` functional interface (`int compare(T a, T b)`). Multiple comparators can be defined for the same class, and they compose via `thenComparing`. `Comparator.comparing(Person::getName)` builds a comparator from a key extractor. Prefer `Comparator` over `Comparable` when you need alternate or ad-hoc orderings.

**Concurrency utilities** — The classes in `java.util.concurrent`, `java.util.concurrent.atomic`, and `java.util.concurrent.locks` that provide high-level concurrency abstractions: thread pools, concurrent collections (`ConcurrentHashMap`, `CopyOnWriteArrayList`), synchronizers (`CountDownLatch`, `Semaphore`, `CyclicBarrier`, `Phaser`), atomic variables, and locks (`ReentrantLock`, `StampedLock`, `ReadWriteLock`).

**Constructor chaining** — Calling one constructor from another within the same class using `this(...)`, or calling the superclass constructor using `super(...)`. The chained call must be the first statement in the constructor body. Constructor chaining eliminates duplicated initialization logic and ensures the inheritance chain is properly initialized.

**ConcurrentModificationException** — An exception thrown when a collection is structurally modified while being iterated (e.g., adding or removing elements from an `ArrayList` inside a for-each loop). To avoid it: use an `Iterator`'s `remove()`, use `removeIf`, use a `CopyOnWriteArrayList`, or use a concurrent collection.

**Daemon thread** — A thread marked with `setDaemon(true)` that the JVM does not wait for when all non-daemon threads have finished. Background services (garbage collector, JIT compiler) run as daemon threads. If only daemon threads remain, the JVM exits, potentially terminating them abruptly — do not use daemon threads for tasks requiring clean shutdown.

**Default constructor** — A no-argument constructor the compiler automatically provides if a class declares no constructors. If any constructor is declared, the default constructor is not generated. The default constructor calls `super()` implicitly, which may fail if the superclass has no no-arg constructor.

**Delegation** — A design pattern in which an object forwards method calls to a collaborator rather than implementing behavior itself. Delegation achieves code reuse without inheritance. Java's standard library uses delegation extensively (e.g., `Collections.unmodifiableList` wraps a list and delegates all reads while blocking writes).

**Dependency injection (DI)** — A design pattern where an object's collaborators are provided (injected) by an external mechanism rather than created internally. DI decouples objects from their dependencies, making code testable and configurable. In Java, DI frameworks (Spring, CDI, Guice) typically use constructor injection, field injection (via annotations), or setter injection.

**Deserialization** — The process of reconstructing an object from a byte stream (reverse of serialization). Java's built-in serialization (`ObjectInputStream`) is historically a source of security vulnerabilities (gadget chains enabling remote code execution). Prefer purpose-built formats (JSON via Jackson/Gson, Protocol Buffers) over Java's native serialization for new code.

**Enclosing class** — The outer class that contains a nested class. A non-static nested class (inner class) holds an implicit reference to its enclosing instance, allowing it to access the enclosing class's fields and methods. This reference can prevent the enclosing object from being garbage collected; prefer `static` nested classes when the inner class does not need access to the enclosing instance.

**Finalize** — A method (`protected void finalize()`) inherited from `Object` that the GC historically called before reclaiming an object. `finalize` is deprecated and removed in modern JDK releases because its execution is unpredictable and it can resurrect objects. Use `Cleaner` or try-with-resources for deterministic cleanup instead.

**Fork/Join framework** — A work-stealing thread pool (`ForkJoinPool`) designed for divide-and-conquer tasks. Tasks (`ForkJoinTask`, `RecursiveTask`, `RecursiveAction`) split themselves into subtasks, which idle threads steal and execute. The common pool is used by parallel streams and `CompletableFuture`. Work stealing minimizes thread idle time in unbalanced workloads.

**Generic method** — A method with its own type parameter(s) independent of the enclosing class's type parameters. Type parameters are declared before the return type: `public <T> T identity(T value) { return value; }`. The compiler typically infers the type argument from the call site.

**Inner class** — A non-static member class defined inside another class. It holds an implicit reference to the enclosing instance (`OuterClass.this`) and can access the enclosing class's private members. Inner classes cannot declare static members. For most cases, prefer a static nested class to avoid the accidental retention of the enclosing instance.

**Instanceof** — An operator that tests whether an object is an instance of a given type: `obj instanceof String`. Returns `false` for `null`. Since Java 16, the pattern matching form `obj instanceof String s` binds `s` in the true branch, eliminating the subsequent cast.

**Iterator** — An object that traverses a collection one element at a time via `hasNext()` and `next()`. The enhanced for-each loop desugars to an `Iterator`. `Iterator.remove()` safely removes the current element during iteration; calling `collection.remove()` directly from inside a for-each throws `ConcurrentModificationException`.

**JDK (Java Development Kit)** — The full toolkit for developing Java applications, including the compiler (`javac`), the JVM (`java`), standard libraries, debugging tools (`jdb`, `jcmd`, `jmap`, `jstack`, `jstat`), and documentation generator (`javadoc`). The JRE (Java Runtime Environment) historically included only the JVM and libraries; modern JDK distributions bundle everything.

**JEP (JDK Enhancement Proposal)** — The formal mechanism for proposing, discussing, and tracking significant changes to the JDK. Each JEP has a number, a status (Draft, Candidate, Proposed to Target, Targeted, Integrated, Completed), and describes motivation, description, and risks. Following JEPs is the best way to track what is experimental, preview, or standard in a given JDK release.

**JVM flag** — A command-line option to the JVM controlling behavior: heap size (`-Xmx`, `-Xms`), GC algorithm (`-XX:+UseZGC`), JIT settings, diagnostic output, etc. Flags prefixed `-XX:` are non-standard and may change between JDK releases. Always verify flag availability and semantics against the JDK version in use.

**Lock** — A synchronization mechanism that allows mutual exclusion and condition waiting. The built-in intrinsic lock (monitor) is used via `synchronized`. `java.util.concurrent.locks.Lock` provides an explicit, more flexible alternative: `tryLock()`, timed lock acquisition, interruptible lock acquisition, and `Condition` variables for fine-grained wait/notify.

**Memory leak** — A condition where objects remain reachable (and thus not garbage collected) longer than necessary, causing heap growth over time. Common Java memory leaks: static collections that grow unboundedly, inner class instances holding enclosing references, unclosed resources, and listeners that are never deregistered. Heap dumps are the primary diagnostic tool.

**Monitor** — The per-object lock and wait/notify mechanism used by `synchronized` and `Object.wait()`/`notify()`/`notifyAll()`. Every Java object has an associated monitor. When a thread enters a `synchronized` block, it acquires the monitor; other threads block until it is released. Reentrant: the same thread may acquire the same monitor multiple times without deadlock.

**Nested class** — A class defined inside another class. Four kinds: static nested class (most common; no enclosing reference), inner class (non-static; holds enclosing reference), local class (defined inside a method), and anonymous class (local class with no name, used inline). Records and interfaces can have static nested types.

**Null** — A special literal representing the absence of an object reference. Any reference variable can hold `null`. Dereferencing `null` throws `NullPointerException`. Helpful NPE messages (introduced in recent JDK versions) identify which variable was `null`. Prefer `Optional` in return types and `@NonNull`/`@Nullable` annotations to document nullability intentions.

**Object** — The root of Java's class hierarchy; every class implicitly extends `java.lang.Object` if no superclass is declared. `Object` provides `equals`, `hashCode`, `toString`, `clone`, `finalize`, `wait`, `notify`, and `notify­All`. Its methods form the baseline contract that all Java objects must honor.

**Overloading** — Defining multiple methods with the same name but different parameter lists in the same class. The compiler selects the most specific applicable overload at compile time based on the declared types of the arguments (not the runtime types). Overloading is resolved statically; overriding is resolved dynamically.

**Overriding** — Providing a new implementation of a method inherited from a superclass or interface. The overriding method must have the same signature and a return type that is equal or a subtype (covariant return). Overriding is the mechanism of dynamic dispatch. The `@Override` annotation asks the compiler to verify that the method actually overrides something, catching typos.

**Primitive wrapper** — One of eight classes that box a primitive value into an object: `Boolean`, `Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`, `Character`. They provide utility methods (parsing, bit manipulation), enable use in generics and collections, and are the targets of autoboxing. Note that `Integer.valueOf` caches small values (range varies by implementation — check docs); `==` on cached values may return `true` when you expect `false`.

**Reflection** — A runtime API (`java.lang.reflect`) that allows a program to inspect and manipulate classes, fields, methods, and constructors dynamically. Reflection powers frameworks (Spring, Hibernate, JUnit) but is slow, bypasses access control (with appropriate permissions), and breaks encapsulation. The module system restricts `setAccessible` unless the module explicitly opens packages.

**Runnable** — A functional interface with a single method `void run()` representing a task without a return value. Passed to `Thread` constructors and `ExecutorService.execute()`. For tasks that return a value or throw checked exceptions, use `Callable` instead.

**Serialization** — The process of converting an object's state into a byte stream for persistence or transmission. Classes must implement `java.io.Serializable` (a marker interface); a `serialVersionUID` field controls version compatibility. Native Java serialization has significant security and maintainability issues; prefer structured data formats for new code.

**String interning** — The JVM maintains a pool of unique `String` literals; `"hello" == "hello"` is `true` because both literals refer to the same interned object. `new String("hello")` creates a new object outside the pool. `String.intern()` adds a string to the pool. Generally, rely on `equals` for string comparison rather than `==`, regardless of interning.

**StringBuilder / StringBuffer** — Mutable sequences of characters used to build strings efficiently. `StringBuilder` is not thread-safe and is preferred in single-threaded contexts; `StringBuffer` is synchronized. Concatenating strings with `+` in a loop historically created many intermediate objects; modern JDK versions compile loops to use `StringBuilder` automatically, but explicit `StringBuilder` is still idiomatic for complex construction.

**Superclass** — The class a given class directly extends. Java supports single implementation inheritance: each class has at most one direct superclass (defaulting to `Object`). The `super` keyword accesses the superclass's members or constructor from a subclass. The full chain of superclasses forms the class hierarchy.

**Thread** — The unit of concurrent execution in Java. Each thread has its own stack, program counter, and thread-local storage. Threads share the heap. The `Thread` class and `Runnable` interface are the low-level API; prefer `ExecutorService` and virtual threads for modern code. Thread states: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED.

**Throwable** — The root of Java's exception hierarchy. Only `Throwable` (and its subclasses) can be thrown and caught. Direct subclasses: `Error` (serious JVM problems — `OutOfMemoryError`, `StackOverflowError`) and `Exception` (application-level conditions). Catching `Throwable` or `Error` is almost always a mistake.

**Type inference** — The compiler's ability to deduce a type from context without an explicit annotation. Java supports type inference in generic method calls (since Java 5), diamond operator `<>` for constructor type arguments (Java 7), `var` for local variables (Java 10), and lambda parameter types. Type inference reduces verbosity while preserving static typing.

**Unboxing** — The automatic conversion from a wrapper object to its corresponding primitive, inserted by the compiler. `int x = Integer.valueOf(5)` unboxes the `Integer` to `int`. Unboxing a `null` reference throws `NullPointerException`. See also: autoboxing.

**Unicode** — Java's `char` type and `String` are based on UTF-16 encoding, with `char` holding a single 16-bit code unit. Supplementary Unicode characters (those outside the Basic Multilingual Plane) require two `char` values (a surrogate pair). APIs like `String.codePoints()` and `Character.isHighSurrogate` handle full Unicode correctly. Text blocks and string formatting use Unicode throughout.
