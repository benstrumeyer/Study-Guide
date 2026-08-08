Java. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/java/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/java/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/java/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/java/high-level-lesson.md)
5. [Syntax Types And The Object Model](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L01-syntax-types-and-the-object-model.md)
6. [Control Flow Methods And Clean Classes](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L02-control-flow-methods-and-clean-classes.md)
7. [Interfaces Inheritance And Exceptions](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L03-interfaces-inheritance-and-exceptions.md)
8. [Generics And The Collections Framework](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L04-generics-and-the-collections-framework.md)
9. [Lambdas Functional Interfaces And Streams](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L05-lambdas-functional-interfaces-and-streams.md)
10. [Modern Java Records Sealed Types Pattern Matching](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L06-modern-java-records-sealed-types-pattern-matching.md)
11. [Concurrency Threads Executors And Futures](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L07-concurrency-threads-executors-and-futures.md)
12. [The Java Memory Model And Correct Concurrency](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L08-the-java-memory-model-and-correct-concurrency.md)
13. [The Jvm Runtime Memory And Garbage Collection](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L09-the-jvm-runtime-memory-and-garbage-collection.md)
14. [Modules Tooling And Architecting Java Systems](https://github.com/benstrumeyer/Study-Guide/blob/main/java/lessons/L10-modules-tooling-and-architecting-java-systems.md)
15. [Cheatsheet](https://github.com/benstrumeyer/Study-Guide/blob/main/java/cheatsheet.md)
16. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/java/debug.md)
17. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/java/tools.md)
18. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/java/dictionary.md)


Part 1. Index.

Java, Language and JVM.
From "I write classes" to "I write modern Java and understand the JVM."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: syntax types and the object model
L02: control flow methods and clean classes
L03: interfaces inheritance and exceptions
L04: generics and the collections framework
L05: lambdas functional interfaces and streams
L06: modern java records sealed types pattern matching
L07: concurrency threads executors and futures
L08: the java memory model and correct concurrency
L09: the jvm runtime memory and garbage collection
L10: modules tooling and architecting java systems


Part 2. Rubric.

Java, Language and JVM: 1, 10 Self Assessment Rubric.

Java is a broad discipline. The language you write day to day is only the surface; underneath it sits a rich runtime with its own memory model, garbage collector, and JIT compiler, each of which can make or break a production system. This rubric is designed to give you an honest read on where you actually stand, not where you wish you stood. Read each level and ask: "Can I do this under mild time pressure, without looking it up?" If the answer is mostly yes, that is your floor. If the next level makes you hesitate, that is your ceiling, and your next study target.

Levels 1, 2 are the language basics everyone needs before they are useful. Levels 3, 6 are where most working Java engineers live. Levels 7, 8 require deliberate study of concurrency and are frequently undertested. Levels 9, 10 are JVM internals and systems design territory, valuable for tech leads, platform engineers, and anyone debugging production at scale.

Specifics such as exact JDK version numbers, GC flag names, and module system edge cases evolve across releases. Always verify details against the official OpenJDK or JDK release notes for your target version.


Part 3. Concepts.

Java, Language and JVM: The Concepts Ladder.

Java is one of the most widely deployed languages in the world, and its longevity comes from a deliberate design: a strongly typed object oriented language that compiles to bytecode and runs on the JVM, which handles memory management, JIT optimization, and cross platform execution. The language has grown considerably over the years, from a verbose, ceremony heavy baseline into a modern platform with records, sealed types, pattern matching, and virtual threads, while maintaining strong backward compatibility. This ladder takes you from raw Java mechanics up through the JVM internals and system architecture that separate journeyman Java programmers from engineers who can reason confidently about correctness, performance, and long term design.
Beginner Syntax, Types, and the Object Model.

Cluster: Primitives vs references, autoboxing, the class/object/this model, fields vs methods, constructors, static vs instance, equals/hashCode/toString contracts, the everything extends Object reality, and how source compiles to bytecode and runs on the JVM.

Every Java value is either a primitive (int, double, boolean, etc.) or a reference to a heap allocated object, a distinction that shapes every line you write. Classes are templates; objects are instances; this refers to the receiver; and static members belong to the class, not any instance. The equals/hashCode/toString contract is not optional: break it and collections, maps, and debugging all fail silently. Source compiles to bytecode files, which the JVM loads and executes, understanding this chain is the foundation for everything that comes later.

Handle: Write a small immutable Money or Point class by hand with correct equals, hashCode, and toString, then prove you understand the difference between reference equality  and value equality by demonstrating both in a tiny main method.
Beginner Control Flow, Methods, and Clean Classes.

Cluster: Conditionals and loops, method overloading and varargs, parameter passing (Java is always pass by value, including for references), access modifiers and encapsulation, packages and visibility, enums as full classes, and basic input/output with the standard library.

Java passes everything by value, including object references, which means a method can mutate an object's state through its reference but cannot rebind the caller's variable. Access modifiers (private, package private, protected, public) are the primary encapsulation tool; exposing fields directly is almost always wrong. Enums in Java are first class types with fields, methods, and constructors, not just named integers, a distinction that makes them far more expressive than their counterparts in many other languages.

Handle: Build a small command line program (e.g. a unit converter or tip calculator) split across a couple of packages, using an enum for the modes and at least one overloaded method, with fields private and behavior exposed only through methods.
Novice Interfaces, Inheritance, and Exceptions.

Cluster: Interfaces vs abstract classes, default and static interface methods, polymorphism and dynamic dispatch, composition over inheritance, the checked vs unchecked exception split, try/catch/finally, try with resources and AutoCloseable, and designing your own exception types.

Interfaces define contracts without implementation; abstract classes sit halfway, providing partial implementation but forcing subclasses to fill in the rest. Default interface methods (added in Java 8) blur this line somewhat, but the key difference remains: a class can implement many interfaces but only extend one abstract class, which is why composition over inheritance is the dominant design advice. Checked exceptions are a Java specific mechanism requiring callers to handle or re declare exceptional conditions at compile time, useful for recoverable conditions, but widely misused; unchecked (RuntimeException) subclasses are appropriate when the caller has no realistic way to recover.

Handle: Model a small domain with an interface and two implementations (e.g. a PaymentMethod with Card and Cash), call them polymorphically, and wire in resource handling with try with resources plus one custom checked exception that callers must handle.
Novice Generics and the Collections Framework.

Cluster: Generic classes and methods, bounded type parameters, wildcards and PECS (producer extends/consumer super), type erasure and its consequences, List/Set/Map/Queue and their key implementations, choosing the right collection, iteration and the for each contract, and Comparable vs Comparator.

Generics provide compile time type safety without runtime cost, but Java implements them through type erasure, meaning generic type information does not exist at runtime. This has real consequences: you cannot create, cannot use generic types in instanceof checks without wildcards, and heap pollution is possible with unchecked casts. The collections framework offers a rich set of implementations, ArrayList vs LinkedList, HashMap vs TreeMap vs LinkedHashMap, HashSet vs TreeSet, and choosing the right one for your access pattern (random access, ordered iteration, sorted keys, deque operations) is an everyday skill.

Handle: Write a generic, type safe container or cache (e.g. a bounded LRU map or a typed event registry) using bounded type parameters and at least one wildcard, and back it with the correct standard collection for the access pattern you need.
Intermediate Lambdas, Functional Interfaces, and Streams.

Cluster: Lambdas and method references, the standard functional interfaces (Function, Predicate, Supplier, Consumer, etc.), closures and effectively final capture, the Stream pipeline (sources, intermediate vs terminal ops, laziness), map/filter/reduce, collectors and grouping, Optional, and when streams help versus when a plain loop is clearer.

Lambdas are instances of functional interfaces, single abstract method types, which means every lambda is also an object, and the compiler infers the target type from context. Stream pipelines are lazy: intermediate operations build up a description of work; only a terminal operation triggers execution. This laziness makes short circuiting operations (findFirst, anyMatch) efficient, but it also means a stream can only be consumed once. Optional is a return type signal that a value may be absent, not a replacement for every null check in the codebase, and never appropriate as a field or parameter type.

Handle: Take a list of domain objects and produce a non trivial report purely with streams, for example group by with downstream aggregation into a Map, using collectors and Optional instead of null, then articulate one case where you deliberately chose a loop instead.
Intermediate Modern Java: Records, Sealed Types, and Pattern Matching.

Cluster: Records as transparent data carriers, sealed classes and interfaces to close a type hierarchy, switch expressions, pattern matching for instanceof and for switch (including record deconstruction patterns), var for local type inference, text blocks, and modeling data as algebraic style sum and product types.

Records are immutable, transparent data carriers: the compiler generates the constructor, accessors, equals, hashCode, and toString from the record components, eliminating boilerplate without sacrificing correctness. Sealed types let you declare exactly which classes may extend an interface or class, the compiler can then verify that a switch expression is exhaustive, giving you algebraic data type semantics without leaving the JVM. Pattern matching for switch (available in recent Java versions, verify current docs for your target version) lets you match on type, deconstruct records, and guard on conditions in a single concise expression.

Handle: Model a closed domain (e.g. a small expression tree or a set of API result variants) as a sealed interface with record implementations, then write an exhaustive switch expression with pattern matching that handles every variant with no default branch.
Advanced Concurrency: Threads, Executors, and Futures.

Cluster: Threads and the cost of creating them, the Executor and thread pool model, Runnable vs Callable and Future, CompletableFuture for composing async work, the java.util.concurrent toolkit (concurrent collections, locks, atomics, latches/semaphores), virtual threads and structured concurrency, and the failure modes of shared mutable state.

Raw threads are expensive to create and context switch; thread pools amortize that cost by reusing a fixed set of threads across many tasks. CompletableFuture lets you compose async work declaratively, chaining transformations, combining multiple futures, and handling errors, without blocking. Virtual threads (introduced in recent Java versions, verify current docs) are lightweight threads scheduled by the JVM rather than the OS, making it practical to write synchronous looking code that scales to many concurrent operations without the callback pyramid of reactive frameworks.

Handle: Build a small concurrent task runner that fans out independent work across an executor and composes the results with CompletableFuture (or virtual threads), correctly handling timeouts, exceptions in one branch, and clean shutdown of the pool.
Advanced The Java Memory Model and Correct Concurrency.

Cluster: The happens before relationship, visibility vs atomicity, why unsynchronized reads can see stale values, volatile and what it does and does not guarantee, synchronized and intrinsic locks, immutability and safe publication, data races and their consequences, and reasoning about correctness rather than testing concurrency into existence.

The Java Memory Model (JMM) defines when one thread's writes are guaranteed to be visible to another thread's reads. Without a happens before relationship, established by synchronized blocks, volatile writes/reads, thread start/join, or java.util.concurrent primitives, the compiler and CPU are free to reorder operations and cache values, meaning a reader can see arbitrarily stale data. volatile guarantees visibility of individual reads and writes but not atomicity of compound operations like check then act; synchronized provides both, at the cost of contention. Immutable objects sidestep most of this: an object that cannot change needs no synchronization after safe publication.

Handle: Take a deliberately racy class, diagnose the specific visibility or atomicity bug under the memory model, fix it with the minimal correct tool (immutability, volatile, a lock, or an atomic), and explain in happens before terms why the fix is sound.
Expert The JVM: Runtime, Memory, and Garbage Collection.

Cluster: JVM architecture (class loading, linking, the runtime data areas), the heap vs stack split and object layout, JIT compilation and warmup, garbage collection fundamentals (generational hypothesis, reachability, the major collector families and their throughput/latency tradeoffs), tuning knobs at a qualitative level, and reading GC logs, heap dumps, and flight recorder data to find leaks and pauses.

The JVM loads bytecode, links classes, and then JIT compiles hot methods to native code after profiling, which is why Java programs have a warmup phase before reaching peak throughput. The garbage collector manages the heap by reclaiming objects no longer reachable from GC roots; most objects die young (the generational hypothesis), which is why collectors divide the heap into young and old generations with different collection strategies. Modern collectors (G1, ZGC, Shenandoah, verify which are available in your target version) make different tradeoffs between throughput and pause latency; choosing one qualitatively means understanding your application's allocation rate and latency requirements, then letting GC logs and heap dumps confirm or refute your hypothesis.

Handle: Take a service or benchmark with a memory or pause problem, capture GC logs and a heap dump, identify the root cause (e.g. a retained collection or an allocation hot path), and propose a change, collector choice, heap sizing, or code fix, justified by the evidence rather than by guesswork.
Master Modules, Tooling, and Architecting Java Systems.

Cluster: The module system (module path vs classpath, exports/requires, strong encapsulation, migration realities), build tooling and dependency management (Maven/Gradle, the dependency graph, reproducible builds), packaging and runtime images, API and library design (compatibility, versioning, deprecation), JVM language interop and the broader ecosystem, and making cross cutting architectural decisions for long lived Java systems.

The Java module system (JPMS, introduced in Java 9) enforces package level encapsulation at the JVM level, a class in an unexported package is simply inaccessible to external modules, even via reflection by default. In practice, migrating existing codebases to modules is non trivial; the classpath still works and is not going away, so the migration is a deliberate engineering decision rather than a forced upgrade. Build tools (Maven and Gradle are the dominant choices, verify current best practices) manage dependency graphs, enforce reproducible builds, and integrate with CI; understanding transitive dependencies, dependency convergence, and the difference between compile, runtime, and test scopes is table stakes for any non trivial Java project.

Handle: Take a multi package application and harden it into a deliberately architected system: define clear module or package boundaries with enforced encapsulation, set up a reproducible build with a managed dependency graph, and write a short design note defending your boundary, versioning, and runtime packaging choices.


Part 4. High Level Lesson.

Java, Language and JVM: The Complete Ten Level Mini Course.

Java is a strongly typed, object oriented language that compiles to platform neutral bytecode and runs on the JVM, a runtime that handles memory management, JIT optimization, and cross platform execution. Its longevity comes from strict backward compatibility even as the language grew from a verbose, ceremony heavy baseline into a modern platform with records, sealed types, pattern matching, and virtual threads.

By the end of this lesson you will be able to: reason precisely about Java's type system and object model; write clean, encapsulated, polymorphic code with proper exception design; use generics and the collections framework with real judgment; write declarative stream pipelines; model closed domains with records, sealed types, and pattern matching; build correct concurrent systems and reason about them under the Java Memory Model; and make architecture level decisions about modules, build tooling, and system boundaries. The ten levels build on each other, each rests on the vocabulary and judgment of the ones before it.

How to use this lesson: Read through once top to bottom. Each level ends with a "Prove it" hands on exercise, the single best way to lock the level in is to actually write that code, not just read about it. Use voice Q&A with me to dig into anything that surprises you; surprises are exactly where the real gaps hide.

The 10 Level Map.

Level 1 Beginner, Syntax, Types, and the Object Model.

Capability: Declare primitives and references, explain autoboxing and null risk, write a class with fields/constructor/methods, distinguish static from instance, and override equals/hashCode/toString correctly. Rough mental model of source becomes bytecode becomes JVM execution.

Cluster: Primitives vs. references, autoboxing, the class/object/this model, fields vs. methods, constructors, static vs. instance, the equals/hashCode/toString contract, the everything extends Object reality, source to bytecode to JVM.

Teaching. Java's type system has exactly two worlds. Primitives (int, long, double, boolean, char, byte, short, float) are actual values stored directly, no heap allocation, no object header. Reference types (every class, interface, array, enum, record) are variables holding an address to an object on the heap; assignment copies the address, not the object. This is the single fact that explains most Java surprises: passing an object to a method lets that method mutate the object through the shared reference, but reassigning the parameter inside the method only rebinds the local copy of the reference, the caller's variable is untouched.

A class is a compile time blueprint; an object is a heap allocated runtime instance created with new. Inside instance methods, this is an implicit reference to the receiving object. Static members belong to the class itself, one shared copy, no this, accessible without an object (Math.PI). Trying to reach an instance field from a static context is a compile error because there is no "current object" to read from.

Java's collections work with objects, not primitives, so storing an int in a List requires autoboxing to Integer (and unboxing back). This is compiler inserted sugar ( / ), and it has two traps: unboxing a null wrapper throws NullPointerException, and Integer caches small values (conventionally at least −128.127), so on cached values may return true while larger values return false even with identical content, always use for value comparison, only for reference identity or enum comparison.

Every class implicitly extends Object, which supplies default equals (reference equality), hashCode (identity based), and toString. Override all three together whenever a type represents a value rather than an identity. The equals contract is a mathematical equivalence relation: reflexive, symmetric, transitive, consistent, and null safe ( must return false, never throw). The correct pattern: then then compare fields. The hashCode contract is one directional but mandatory: if then, break this and hash based collections silently lose your objects. is the idiomatic shorthand; is the idiomatic null guard.

Under the hood: javac compiles source to bytecode in files, a platform neutral instruction set, not native machine code. The JVM loads, verifies, and runs bytecode, either interpreting it or, for hot paths, compiling it to native code via the JIT (Just In Time) compiler, which is why Java programs often speed up after a warmup period. JVM memory splits into the stack (per thread, holds method frames with local variables and references, popped automatically on return, never GC'd) and the heap (where all objects live, reclaimed by the garbage collector when no reference reaches them anymore).

Prove it: Write a small immutable Money (or Point) class by hand with correct equals, hashCode, and toString; in a main method, demonstrate (reference equality) returning false for two distinct but equal objects and true for an aliased reference, alongside returning true for both.

Level 2 Beginner, Control Flow, Methods, and Clean Classes.

Capability: Clear conditionals/loops, confident overloading and varargs, explain why Java is always pass by value even for references, apply access modifiers for encapsulation, organize packages, model fixed value sets as enums with fields and methods.

Cluster: Conditionals and loops, method overloading and varargs, pass by value semantics, access modifiers and encapsulation, packages and visibility, enums as full classes, basic I/O.

Teaching. Java's if/switch/loops are standard, with one wrinkle worth internalizing: modern switch expressions  produce a value, eliminate fall through entirely, and, when every enum constant is covered, are exhaustive without needing default; the classic colon and break switch statement still exists but its silent fall through is a notorious footgun.

Method overloading means multiple methods sharing a name but differing in parameter types/count (not return type alone, that alone doesn't compile); the compiler resolves the call statically from the declared argument types. Varargs  let a method accept a variable count of arguments, collected into an array by the compiler; must be the last parameter, at most one per method.

Pass by value is Java's only argument passing mechanism, with zero exceptions. For primitives, the bits are copied. For objects, the reference is copied, both caller and callee hold copies of the same address. So mutating the object through the parameter  is visible to the caller, but reassigning the parameter  only rebinds the local copy and never touches the caller's variable. This single rule resolves essentially every "but I passed it by reference" confusion.

Encapsulation is enforced through four access levels: private (class only), package private (no keyword; same package), protected (package + subclasses), public (everywhere). Keeping fields private and exposing only intentional behavior methods means you can change internal representation, add validation, or add caching without breaking any caller, a public field makes every caller a hostage to the current implementation. Prefer behavior methods (toFahrenheit) over raw getters when possible.

A package is a namespace  mirrored by directory structure; besides namespacing, it defines package private visibility, a useful middle ground between private and public.

Enums in Java are real classes, not integer constants: they can carry fields, constructors (implicitly private), and methods, support values/valueOf for free, and, critically, give the compiler exhaustiveness checking in switch expressions. This eliminates the class of bugs where a new mode is added but some switch statement silently falls through to a wrong default.

Basic I/O: Scanner for reading System.in line by line; System.out.printf/println for output; System.err for error messages so piping/redirection isn't polluted.

Prove it: Build a small CLI (e.g., a unit converter) split across two packages, using an enum for modes, at least one overloaded method, private fields, and a deliberate main level demonstration of all three pass by value cases (primitive copy, object mutation through a shared reference, and a failed rebind).

Level 3 Novice, Interfaces, Inheritance, and Exceptions.

Capability: Choose interface vs. abstract class deliberately, use default/static interface methods, explain dynamic dispatch, prefer composition over deep inheritance, distinguish checked from unchecked exceptions, use try with resources/AutoCloseable, design a meaningful custom exception.

Cluster: Interfaces vs. abstract classes, default/static interface methods, polymorphism and dynamic dispatch, composition over inheritance, checked vs. unchecked exceptions, try/catch/finally, try with resources and AutoCloseable, designing custom exception types.

Teaching. An interface declares a contract, method signatures a class promises to fulfill, with no instance state (only constants). Modern Java enriches interfaces with default methods (a body, inherited but overridable, lets you evolve an interface without breaking implementors), static methods (utility methods on the interface name, not inherited), and private methods (helpers shared between defaults, invisible outside). An abstract class sits between: it can hold shared state and a mix of concrete/abstract methods, but a class can extend only one. The decision rule: use an interface for a behavior contract unrelated classes can satisfy (unlimited implementation); use an abstract class when subclasses genuinely share state or partial implementation. The dominant guidance is composition over inheritance: if class A merely uses capability B rather than being a B in a deep semantic sense, give A a field of type B and delegate, inheritance is Java's tightest coupling, exposing subclass internals to superclass changes in ways that are hard to detect.

Dynamic dispatch is the JVM resolving, at runtime, which actual implementation a virtual method call invokes, based on the object's runtime type rather than the reference's declared type, implemented efficiently via a per class vtable (virtual method table). This is the mechanism that makes polymorphism work: code holding a PaymentMethod reference can call charge without knowing or caring whether the runtime object is a Card or Cash.

Java's exception hierarchy is rooted at Throwable, splitting into Error (JVM catastrophes, don't catch) and Exception. Within Exception, subclasses of RuntimeException are unchecked, the compiler doesn't require handling; use these for programming errors or unrecoverable conditions. Everything else under Exception is checked, the compiler forces callers to catch or re declare (throws); use these when the failure is domain meaningful and the caller genuinely has a recovery path (card declined becomes offer another method). The test is always: can the caller do anything meaningful when this happens? Overusing checked exceptions creates "exception pollution" where every signature declares throws and nobody actually handles it.

Design custom exceptions when a failure has specific domain meaning, callers might want to react differently to it than to any other failure, or you want to attach domain data (amount attempted, error code). Always chain the original cause when translating a low level exception into a domain one, dropping the cause destroys your only debugging clue.

Any class managing an external resource should implement AutoCloseable  or the narrower Closeable. try with resources guarantees close runs on exit, normal or exceptional, and correctly handles the tricky case where both the body and close throw: the close exception becomes a suppressed exception attached to the primary, retrievable via getSuppressed, writing this correctly by hand in finally is genuinely error prone, which is exactly why the feature exists. Multiple resources close in reverse declaration order.

Prove it: Model a small domain with an interface and two implementations (e.g., PaymentMethod with Card and Cash), call them polymorphically, and wire in try with resources plus one custom checked exception that callers must handle.

Level 4 Novice, Generics and the Collections Framework.

Capability: Write generic classes/methods with bounded type parameters, apply PECS wildcard rules, explain why erasure forbids at runtime, choose the right collection by access pattern, implement Comparable/Comparator.

Cluster: Generic classes and methods, bounded type parameters, wildcards and PECS, type erasure and consequences, List/Set/Map/Queue and key implementations, iteration and the for each contract, Comparable vs. Comparator.

Teaching. A generic type parameter  is a compile time placeholder substituted per use site; the compiler checks each use independently so a can never receive a String. A generic method declares its own type parameter independent of any class level one, inferred from call site arguments.

Bounded type parameters constrain what a type variable may be: (upper bound, works for both classes and interfaces despite the extends keyword) restricts what can be passed in. Wildcards appear at use sites for flexibility: (unknown), (T or subtype, read only), (T or supertype, write only). The selection rule is PECS: Producer Extends, Consumer Super, if a parameter produces values you read, use extends; if it consumes values you supply, use super. This matters because generics are invariant: is not a subtype of, even though Integer is a subtype of Number, allowing that would let you insert a Double into what's actually backed by a, causing a ClassCastException on retrieval. Wildcards are the controlled, safe way to introduce covariance/contravariance at specific points.

Type erasure: generics are compile time only. The compiler checks types, inserts casts, then erases parameters, becomes raw List in bytecode. Consequences: you cannot write or (the runtime doesn't know what T is, workaround: accept a or a token), cannot (only ), and cannot overload methods that differ only in generic type argument.

The Collections Framework core hierarchy, plus Map (key value, not a Collection). Choose by access pattern: List, ArrayList (default; O(1) random access), LinkedList (rare; use as a Deque not a List), ArrayDeque (best stack/queue). Set, HashSet (O(1), no order), LinkedHashSet (+ insertion order), TreeSet (O(log n), sorted, needs Comparable/Comparator). Map, HashMap (default), LinkedHashMap (+ insertion or access order, the basis for LRU caches via removeEldestEntry), TreeMap (sorted, floorKey/ceilingKey/etc.). Queue, PriorityQueue (min heap). Declare fields/parameters as the interface type, assign the concrete implementation at construction, so callers stay decoupled from your choice.

The for each loop works on anything implementing (one method: iterator), desugaring to explicit hasNext/next calls. Structurally modifying a collection during for each iteration (other than via ) throws ConcurrentModificationException, use or instead.

Comparable is implemented by the class itself to define natural order (compareTo, contract: negative/zero/positive, use type specific compare methods like Integer.compare rather than subtraction, which can overflow). Comparator is an external ordering strategy, useful when the class isn't yours or you need multiple/alternate orderings; composes via thenComparing.

Prove it: Write a generic, type safe container (e.g., a bounded LRU map backed by access order LinkedHashMap, or a typed event registry) using bounded type parameters and at least one PECS wildcard, backed by the correct standard collection for your access pattern.

Level 5 Intermediate, Lambdas, Functional Interfaces, and Streams.

Capability: Write lambdas/method references fluently, use standard functional interfaces, understand effectively final capture, build filter becomes map becomes collect pipelines without confusing intermediate/terminal ops, use Optional correctly, know when a loop beats a stream.

Cluster: Lambdas and method references, standard functional interfaces, closures and effectively final capture, the Stream pipeline (source/intermediate/terminal, laziness), map/filter/reduce, collectors and grouping, Optional, streams vs loop judgment.

Teaching. A lambda is syntactic sugar for an instance of a functional interface, an interface with exactly one abstract method (SAM). The compiler doesn't build an anonymous class; it uses the invokedynamic bytecode instruction and LambdaMetafactory to bootstrap the implementation at runtime lazily, which is generally as fast as or faster than a hand written anonymous class. What matters practically: a lambda is a value representing a block of behavior, typed by the interface it satisfies. java.util.function supplies the standard vocabulary: (transform), (filter/decide), (side effect), (produce lazily), BiFunction, UnaryOperator, BinaryOperator, plus primitive specializations (IntFunction, etc.) that avoid boxing overhead.

Method references are shorthand for a lambda that only forwards to one existing method, static, bound instance, unbound instance, or constructor, semantically identical to the equivalent lambda.

Lambdas can only capture effectively final local variables, those assigned exactly once, because the lambda may outlive the stack frame that created it; the JVM captures the value, not the variable slot. Instance/static fields have no such restriction since they live on the heap.

A Stream is not a data structure, it's a lazy description of a pipeline: a source (a collection, array, Stream.of, etc.), zero or more intermediate operations (filter, map, flatMap, sorted, distinct, limit, skip, all lazy, returning a new stream), and exactly one terminal operation (collect, forEach, reduce, count, min/max, findFirst/findAny, anyMatch/allMatch) that actually triggers execution. Laziness lets the JVM fuse operations and short circuit, but it also means a stream is single use; calling anything on an already consumed stream throws IllegalStateException.

Collectors (via the Collectors factory) do the heavy lifting: toList, joining, and especially which produces a or, with a downstream collector like summingDouble/counting/maxBy, a richer aggregation per group. partitioningBy is a boolean keyed groupingBy. toMap throws on duplicate keys by default unless you supply a merge function.

Optional forces callers to acknowledge that a value may be absent at the type level rather than trusting them to null check. Use orElse/orElseGet/orElseThrow/map/flatMap to stay inside the idiom; never call without first proving presence, and never use Optional as a field or parameter type, it exists for return types.

Knowing when a plain loop wins matters as much as fluency with streams: if the body needs a mutable accumulator, must call a method that throws a checked exception, or has genuinely complex branching, write the loop and comment why, a stream fighting the abstraction is worse than honest imperative code. Also: peek is for debugging only (not guaranteed to fire for every element under all optimizations); sorted is stateful and requires full traversal, so place it late in the pipeline; parallel streams are not automatically faster, they split work on the shared ForkJoinPool, which pays off only for CPU bound work on large datasets, and blocking calls inside supplyAsync/parallel streams starve that shared pool.

Prove it: Take a list of domain objects and produce a non trivial report purely with streams, group by with downstream aggregation into a Map, using collectors and Optional instead of null, then articulate one case where you deliberately chose a loop instead.

Level 6 Intermediate, Modern Java: Records, Sealed Types, and Pattern Matching.

Capability: Model immutable data with records, close a hierarchy with sealed/permits, use switch expressions with pattern matching (including record deconstruction), use var and text blocks appropriately, think in sum and product types.

Cluster: Records as transparent data carriers, sealed classes/interfaces, switch expressions, pattern matching for instanceof and switch (including deconstruction), var for local inference, text blocks, algebraic sum and product modeling.

Teaching. A record  is compiler generated sugar with precise semantics: a final class extending java.lang.Record, a canonical constructor, accessors named after components (x, not getX), and structural equals/hashCode/toString, all derived automatically. Records cannot hold extra instance fields beyond their declared components (a static field is fine for caches) and are implicitly final, making them ideal leaves for a closed hierarchy. A compact constructor  lets you validate without re declaring the parameter list.

Sealed types  close a hierarchy: only the listed types may directly extend/implement it, and each permitted type must be final (a leaf), sealed (an interior node with its own permits), or explicitly (deliberately reopened to arbitrary extension). Because the compiler now knows every possible variant, a switch expression covering every permitted type is provably exhaustive and needs no default, critically, if you later add a new permitted subtype, every such switch across the whole codebase becomes a compile error until updated. This is the core guarantee: completeness enforced at compile time, not convention.

Records + sealed types together give Java something close to algebraic data types: sealed is the sum type ("exactly one of these shapes"), record is the product type ("this shape has exactly these fields"), the same idea as Haskell ADTs or Rust/Kotlin enums.

Pattern matching for instanceof collapses the classic cast after check idiom: binds s, in scope only where the compiler can prove the match held (flow typed scoping). Record deconstruction patterns extend this into switch: pulls a record's components directly into local bindings without calling accessors, and these can nest. Guarded patterns add a boolean condition via when; guarded arms must precede unguarded arms for the same type or the guarded one becomes unreachable. The single most common mistake here: adding a default arm to a switch over a sealed type defeats the entire exhaustiveness guarantee, a future addition to the hierarchy will silently fall through at runtime instead of failing to compile.

var is local type inference, not dynamic typing, the type is fixed at compile time from the initializer, just unwritten. Use it when the right hand side makes the type obvious; avoid it when the inferred type would surprise a reader (an interface returning method call). var cannot be used for fields, parameters, or return types.

Text blocks  are multi line string literals; the compiler strips leading whitespace based on the closing delimiter's indentation and normalizes line endings, useful for embedded JSON/SQL/HTML without escape sequence noise.

Prove it: Model a closed domain (e.g., a small expression tree or a set of API result variants) as a sealed interface with record implementations, then write an exhaustive switch expression using pattern matching that handles every variant with no default branch, then add a new variant and watch every switch fail to compile until fixed.

Level 7 Advanced, Concurrency: Threads, Executors, and Futures.

Capability: Understand why raw Thread creation is costly, use ExecutorService and thread pool variants, submit Callable and handle Future, compose async work with CompletableFuture, use the j.u.c toolkit appropriately, describe virtual threads/structured concurrency conceptually.

Cluster: Threads and thread creation cost, the Executor/thread pool model, Runnable vs. Callable vs. Future, CompletableFuture composition, the java.util.concurrent toolkit (concurrent collections, locks, atomics, latches/semaphores), virtual threads and structured concurrency, failure modes of shared mutable state.

Teaching. A Java Thread wraps an OS thread, creating one costs a system call, a stack allocation (roughly a megabyte by default; verify per JDK), and scheduling overhead. That cost is fine at modest concurrency but breaks down at thousands of simultaneous I/O bound tasks, which shaped Java concurrency's entire history. start schedules; join blocks the caller until completion, the foundational primitive everything else builds on.

Executor separates submitting work from running it. ExecutorService adds lifecycle control (shutdown, awaitTermination) and submit for Callable tasks. Executors factories: (bounded threads, unbounded queue, good for known CPU bound parallelism), newCachedThreadPool (grows on demand, bursty I/O), (ordered, one at a time), (periodic/delayed jobs). No factory is universally correct, match it to your work profile.

Runnable has no return value and can't throw checked exceptions; Callable returns a value and can throw. Submitting a Callable yields a Future, a handle you can poll (isDone), cancel, or block on via get. Always prefer the timed overload, over the bare get, which can hang forever if a task never completes.

CompletableFuture fixes Future's core limitation, you can only block and wait, by being both a Future and a manually completable promise with a rich combinator API: thenApply (transform, like map), thenCompose (chain a dependent async step, like flatMap), thenCombine (merge two independent futures), allOf/anyOf (fan in), exceptionally/handle (recover from failure), orTimeout/completeOnTimeout (attach a deadline). Without an explicit executor, it defaults to the shared, in server code, always pass your own executor so you control the thread budget and can shut it down.

The java.util.concurrent toolkit beyond executors/futures: concurrent collections, ConcurrentHashMap (fine grained locking, far better than Collections.synchronizedMap under contention), CopyOnWriteArrayList (lock free reads, copy on write, good for read heavy lists), BlockingQueue (bounded producer/consumer hand off). Locks, ReentrantLock (tryLock, timed/interruptible acquisition), ReadWriteLock, StampedLock (optimistic reads). Atomics, AtomicInteger/AtomicLong/AtomicReference via CPU compare and swap, LongAdder for high contention counters. Coordination, CountDownLatch (one shot wait for N events), CyclicBarrier (reusable rendezvous), Semaphore (bound concurrent access to N), Phaser (flexible multi phase).

Virtual threads (Project Loom, standard since Java 21) are JVM managed lightweight threads multiplexed onto a small pool of OS "carrier" threads, cheap enough to spawn in the hundreds of thousands, eliminating the historical reason to avoid blocking calls. lets you write plain blocking style code that scales like async code. Structured concurrency (StructuredTaskScope, preview status, verify current JDK) scopes subtask lifetimes to a block: all forked tasks complete or are cancelled together before the block exits, eliminating the class of bug where a task outlives the code that started it.

Failure modes to know by name: race condition (unsynchronized read modify write), visibility failure (a write never observed by another thread's stale cache, full treatment in Level 8), deadlock (circular lock waits), thread leak (an executor never shut down, non daemon threads block JVM exit), starvation (a thread perpetually denied CPU/lock).

Prove it: Build a small concurrent task runner that fans out independent work across an executor and composes results with CompletableFuture (or virtual threads), correctly handling per task timeouts, exceptions in one branch without killing the others, and clean shutdown (shutdown becomes awaitTermination becomes shutdownNow if it doesn't drain).

Level 8 Advanced, The Java Memory Model and Correct Concurrency.

Capability: Reason from happens before to determine cross thread visibility, know what volatile does and doesn't guarantee, know why double checked locking needs volatile, understand how synchronized provides both mutual exclusion and a memory barrier, design for immutability and safe publication rather than testing concurrency into existence.

Cluster: The happens before relationship, visibility vs. atomicity, why unsynchronized reads see stale values, volatile's guarantees and limits, synchronized and intrinsic locks, immutability and safe publication, data races, principled reasoning over empirical testing.

Teaching. Each CPU core caches values it writes; another core reading the same variable may read its own stale cache rather than main memory, this is not a hardware bug, it's what makes modern CPUs fast. The Java Memory Model (JMM), formalized in JLS Chapter 17, doesn't promise perfect shared memory; it defines a partial order of happens before edges, and visibility is guaranteed only across those edges. Four sources create them: (1) program order within one thread; (2) monitor unlock becomes subsequent lock of the same monitor; (3) volatile write becomes subsequent volatile read of the same variable; (4) happens before any action in the started thread, and all actions in a thread happen before its join returns. Everywhere else, an unsynchronized read of a field another thread just wrote, there is no guarantee at all; the compiler, JIT, and CPU may reorder, cache, or speculate freely.

The core mindset shift: a concurrent program is not correct because it passes testing. Testing reveals the presence of bugs, never their absence, because timing dependent failures can hide for millions of runs and surface on a different JVM, GC, or CPU. Correctness means being able to point to an explicit happens before chain covering every shared write and its subsequent read.

Visibility and atomicity are distinct problems, frequently conflated. Visibility asks: can thread B ever see thread A's write? Atomicity asks: does an operation complete as one indivisible unit? volatile solves visibility completely but not atomicity, is read increment write, three steps; two threads can both read the same stale value and lose an update even with count declared volatile. A data race, two threads accessing a variable, at least one a write, with no happens before edge between them, gives the program unspecified behavior for those accesses under the JMM (not memory corruption, but arbitrary logical values).

volatile guarantees every read/write hits main memory (never cached in a register), establishes write happens before subsequent read, and prevents reordering across that access, but never makes compound operations atomic. Appropriate for one writer/many readers flags or references. synchronized acquires/releases the monitor, guarantees mutual exclusion, and establishes a happens before edge across the unlock/lock pair, giving you both visibility and atomicity, at the cost of contention. The proof pattern to internalize: "Thread A writes X then releases lock L; Thread B acquires L (happens after A's release) then reads X; unlock happens before lock, so B is guaranteed to see A's write." Every accessor of shared state, reads included, must acquire the same lock, or the guarantee is void.

Immutability and safe publication sidestep most of this. The JMM gives final fields a special guarantee: once a constructor returns normally, any thread obtaining a reference sees the correctly initialized final fields with no further synchronization, provided the reference wasn't leaked during construction (never pass this to another thread or register it on an event bus before the constructor finishes). Safe publication mechanisms: a static field set during class init (JVM handles synchronization), a volatile field, a field guarded by a lock the reader also acquires, or a java.util.concurrent structure that documents the guarantee. Storing a mutable reference in a plain field and reading it from another thread is not safe, even if the object is never mutated afterward.

java.util.concurrent.atomic classes (AtomicInteger, etc.) wrap a single variable with CAS based compound operations that are both atomic and establish happens before, often faster than a full lock for single variable work. ReentrantLock matches synchronized's memory semantics with extra capability (timed/interruptible acquisition). The classic double checked locking bug, checking a static singleton field without volatile, lets a reader observe a non null reference to a partially constructed object because the JIT may reorder the field write before the constructor finishes; fix with volatile or the initialization on demand holder idiom (a nested static class, relying on the JVM's guaranteed atomic class initialization).

Prove it: Take a deliberately racy class, diagnose the specific visibility or atomicity bug in happens before terms, fix it with the minimal correct tool (immutability, volatile, a lock, or an atomic), and explain in one paragraph why the fix is sound, naming the exact happens before chain.

Level 9 Expert, The JVM: Runtime, Memory, and Garbage Collection.

Capability: Explain class loading/linking, heap vs stack, why object layout matters; understand JIT warmup and why benchmarks must account for it; compare GC families qualitatively; read GC logs and heap dumps to distinguish allocation storms from true leaks.

Cluster: JVM architecture (class loading, linking, runtime data areas), heap vs stack and object layout, JIT compilation and warmup, GC fundamentals (generational hypothesis, reachability, collector families and tradeoffs), qualitative tuning, reading GC logs/heap dumps/flight recorder data.

Teaching. The mental model for this whole level: the JVM knows nothing about your intent; it only knows reachability. Every pause, leak, and tuning decision traces back to that one rule.

Class loading happens in three phases, load (read the bytes), link (verify, prepare, resolve), initialize, performed lazily, which explains part of production warmup behavior. The JVM process contains the heap (all new'd objects, GC managed, shared across threads), Metaspace (off heap class metadata, leaking class loaders during hot deploy grows this unboundedly toward a native OOM), per thread stacks (method frames, popped on return, never GC'd, exhausting one throws StackOverflowError), and the PC register (tracks the executing bytecode instruction per thread).

Every object begins with a mark word (hash code, lock state, GC age) and a class pointer, together the object header, typically 12, 16 bytes before your own fields, which is why primitive arrays dramatically outperform boxed collections for large numeric datasets. Compressed oops shrink 64 bit addresses into 32 bit slots below a heap size threshold; crossing that threshold silently doubles reference size. Generational collectors split the heap into young generation (Eden + two Survivor spaces, collected by cheap frequent minor GCs, with survivors promoted to old gen after enough cycles) and old generation (collected by expensive, rarer major/full GCs), this exploits the generational hypothesis: most objects die young.

JIT compilation: HotSpot interprets bytecode first, profiles it, then compiles hot methods, C1 (fast, modest optimization) first under tiered compilation, then C2 (slow, aggressive: inlining, loop unrolling, escape analysis, lock elision) for the hottest methods. Escape analysis can eliminate heap allocation entirely for objects proven never to escape their creating method. Warmup is the pre C2 period; always discard early benchmark iterations (use JMH, which handles this correctly) and expect the first minutes of production traffic to look artificially slow.

GC works by reachability tracing from GC roots (thread stack locals, static fields, JNI references), anything unreached is garbage. A Stop the World (STW) pause halts all application threads for GC safety; your p99 latency spikes are these pauses directly. The fundamental tradeoff is throughput vs. latency: throughput oriented collectors batch work in large STW pauses (good for batch jobs); latency oriented collectors do most work concurrently for a steady CPU tax but millisecond range pauses (good for services). Collector families (verify availability/defaults per your JDK): Serial (single threaded, tiny heaps only), Parallel (multi threaded STW, throughput oriented), G1 (region based, mostly concurrent old gen collection, tunable via MaxGCPauseMillis, often the modern default), ZGC/Shenandoah (near fully concurrent, sub millisecond pause targets regardless of heap size, at some CPU cost). Decision process: start with the default, measure, only switch when GC logs show the collector itself, not your code, is the bottleneck.

Reading a GC log line like means heap before becomes heap after (total heap) in an 8.4ms pause; a entry running seconds means Allocation Failure, the old gen couldn't find space fast enough, from a leak, undersized heap, or promotion storms. Key signals: pause duration trend, whether heap after GC keeps climbing (a leak) vs. stabilizing (fine but maybe undersized), Full GC frequency (any in a latency sensitive service is a red flag). A heap dump  captures every object; tools like Eclipse MAT surface a dominator tree, which objects retain the most memory, and a leak suspects report. Classic leak patterns: an unbounded static collection, a listener registered but never deregistered, a ThreadLocal never cleared in a pooled thread. JFR (Flight Recorder) provides low overhead continuous profiling (memory, code hotspots, thread states, GC) viewable in JDK Mission Control.

The disciplined workflow: define the symptom precisely becomes enable GC logging (and HeapDumpOnOutOfMemoryError) becomes parse the log for pause/frequency/heap trend becomes if leaking, capture and analyze a heap dump, tracing the dominator tree back to a GC root becomes if pausing without leaking, use JFR to find allocation hot paths or undersized heap concurrent mark overruns becomes propose a fix justified by the evidence, never by "everyone uses ZGC now" becomes verify with the same load test.

Prove it: Take a service or benchmark with a memory or pause problem, capture GC logs and a heap dump, identify the root cause (a retained collection, an allocation hot path), and propose a change, collector choice, heap sizing, or code fix, justified by the evidence.

Level 10 Master, Modules, Tooling, and Architecting Java Systems.

Capability: Navigate the module system (module path vs. classpath, exports/requires/opens, migration realities), make deliberate build tooling decisions (dependency graph hygiene, reproducible builds), reason about API compatibility/versioning, make cross cutting architectural decisions for long lived multi team systems.

Cluster: The module system, build tooling and dependency management, packaging and runtime images, API and library design, JVM language interop, cross cutting architectural decisions.

Teaching. This level shifts the question from "how does this code work?" to "how does this system hold together over years, across teams, through dozens of dependency upgrades?", architecture is largely the discipline of deciding what cannot touch what, and why, in writing.

The module system (JPMS, standard since Java 9) adds a unit above the package: a module, declared in, naming what it requires and exports. Before modules, public meant visible to the entire classpath; modules add a real boundary, a type can be public within its module yet entirely invisible outside it if its package isn't exported. gives a qualified, friend module only export. Migration is not forced: code on the classpath with no runs in the unnamed module (reads everything, old behavior preserved); a non modular JAR placed on the module path becomes an automatic module (synthetic name, grants full read access), the ramp for libraries not yet modularized. The module system also blocks reflective access to non exported packages by default; frameworks doing deep reflection (Spring, Hibernate, serializers) need explicit opens declarations or, the single most common migration pain point. Remember: exports is compile time visibility; opens is runtime reflective access, a package can have either, both, or neither.

Build tooling: Maven (declarative pom.xml, fixed lifecycle compile becomes test becomes package becomes install becomes deploy, "nearest wins" dependency resolution that can silently downgrade a transitive dependency) and Gradle (Groovy/Kotlin DSL, DAG of tasks model enabling incremental builds, dependency locking that pins every resolved version to a committed lock file for a truly reproducible build). Both support importing a BOM (Bill of Materials, a curated version set, e.g. Spring Boot's) so large orgs avoid version skew without hand pinning every dependency. Auditing the dependency graph ( / ) surfaces version conflicts and unwanted transitive pulls, fixable via /exclude and pinned.

Packaging options: a fat/uber JAR (all dependencies repacked into one artifact, simple but risks resource name collisions like duplicate entries, fixable via a merge service files transformer); a thin JAR + layered dependencies (Docker friendly, the dependency layer changes rarely and caches well, only the small app layer changes per deploy); a jlink custom runtime image (a minimal self contained JRE with only the modules you use, requires full modularization); or a GraalVM native image (instant startup, low memory, but every reflective/dynamic proxy/resource use must be declared in reachability metadata).

API design for code other teams or external consumers depend on: follow semantic versioning (patch = fixes, minor = additive/compatible, major = breaking) and actually document the policy; deprecate with and always name the replacement; a in a public API is a deliberate commitment that the hierarchy is closed, only use it when you own every implementation, and use to deliberately reopen a branch; distinguish source compatibility (still compiles against the old API) from binary compatibility (old compiled callers still link correctly), removing a method breaks both, changing a return type from int to long is usually source compatible but binary incompatible; tools like japicmp automate this check in CI.

JVM language interop: Kotlin compiles to the same bytecode and interoperates with Java almost seamlessly (a few annotation conventions like smooth the edges; Kotlin's nullable/non nullable distinction surfaces as null checks at Java call sites); Scala and Groovy are usable from Java but need more deliberate adapter layers due to Scala specific runtime types and Groovy's dynamic dispatch.

Architecture for long lived systems is the practice of deciding, and recording, dependency direction. Module boundaries are the hard enforcement (compiler checked); package conventions plus ArchUnit tests (JUnit tests asserting structural rules like "domain must not depend on infrastructure," running in CI) are the soft, incrementally adoptable enforcement. ADRs (Architectural Decision Records), short, written close to the decision, capture context, the decision, alternatives considered, and consequences; an ADR written months after the fact is archaeology, not memory. The practical workflow: draw the boundary map on paper first, add module descriptors (or ArchUnit rules if not modularizing yet), audit and pin the dependency graph, enable locking, choose and justify a packaging strategy, add one ArchUnit test per architectural rule, and write the ADR. Common failure modes to avoid: over modularizing prematurely (twenty modules that should be three), letting ArchUnit rules go stale by skipping them in CI, and assuming classpath era reflection tricks will survive a move to the module path unchanged.

Prove it: Take a multi package application and harden it into a deliberately architected system, clear module or package boundaries with enforced encapsulation, a reproducible build with a managed dependency graph, and a short ADR defending your boundary, versioning, and runtime packaging choices.

Glossary.

Abstract class, Non instantiable class mixing concrete and abstract methods; used when subclasses share real state or partial implementation.

Access modifier, public/protected/package private/private; controls visibility of a class, field, or method.

Atomic, An operation completing as an indivisible unit with respect to other threads; java.util.concurrent.atomic provides CAS based lock free atomics.

AutoCloseable / Closeable, Single method interfaces (close) enabling try with resources; Closeable narrows the thrown type to IOException.

Autoboxing / Unboxing, Compiler inserted conversion between a primitive and its wrapper class, and back.

Bounded type parameter, A generic type variable constrained with extends/super.

Bytecode, The platform neutral instruction set javac emits into files, executed by the JVM.

Callable / Future, returns a value and may throw checked; submitting one yields a handle to the eventual result.

Checked / Unchecked exception, Checked (non RuntimeException subclasses of Exception) requires caller handling; unchecked (RuntimeException/Error) does not.

Class loader, JVM subsystem locating and defining bytecode; bootstrap/platform/application form a delegation hierarchy.

CompletableFuture, A Future that can be completed manually and composed via thenApply/thenCompose/exceptionally/allOf without blocking.

Composition over inheritance, Prefer a "has a" delegating field over an "is a" subclass relationship unless the semantic is a is genuine.

Data race, Concurrent access to shared memory, at least one write, no happens before edge; behavior is unspecified under the JMM.

Dynamic dispatch, Runtime resolution of which method implementation runs, based on actual object type; the mechanism behind polymorphism.

Enum, A full Java class whose instances are a fixed, compile time known set; can carry fields, constructors, methods.

Equals/hashCode contract, Equal objects must share a hash code; violating it silently corrupts hash based collections.

Executor / ExecutorService, Decouples task submission from execution; the latter adds lifecycle management and Callable submission.

Functional interface, An interface with exactly one abstract method; the valid target type for a lambda or method reference.

Garbage collection (GC), Automatic reclamation of heap memory unreachable from any GC root.

Generational hypothesis, Most objects die young; motivates dividing the heap into young/old generations with different collection strategies.

Generics / Type erasure, Compile time type parameterization; erased to raw types in bytecode, so and generic instanceof are illegal.

Happens before, The JMM's partial order over program actions; A happens before B guarantees B sees A's writes.

Heap / Stack, Heap: shared, GC managed, holds all objects. Stack: per thread, holds method frames, popped on return, never GC'd.

Immutability / Safe publication, An object whose state can't change after construction; safely published (via volatile, final field, lock, or concurrent structure) needs no further synchronization.

JIT (Just In Time) compilation, Runtime compilation of hot bytecode to native code, via tiered C1 (fast) then C2 (optimizing) compilers.

JVM, The runtime engine loading, verifying, and executing bytecode; manages memory, GC, and JIT compilation.

Lambda / Method reference, An anonymous function value satisfying a functional interface; a method reference is shorthand for a lambda that only forwards a call.

Module (JPMS), A named, versioned set of packages declared via, with exports/requires/opens controlling cross module visibility.

Optional, A container signaling possible absence at the type level; a return type tool, never a field or parameter type.

Pattern matching, Testing a value against a shape (type, structure, condition) and binding matched parts; includes instanceof patterns and record deconstruction in switch.

PECS, Producer Extends, Consumer Super: the rule for choosing vs wildcards.

Polymorphism, One method call producing different behavior depending on the actual runtime type of the receiver.

Record, A compiler generated immutable data carrier with canonical constructor, accessors, and structural equals/hashCode/toString.

Sealed class/interface, Restricts which types may directly extend/implement it via permits, enabling compiler verified exhaustive switches.

Stream, A lazy pipeline (source becomes intermediate ops becomes terminal op) over a sequence; not a data structure, single use.

Synchronized / volatile, synchronized provides mutual exclusion + a happens before edge (visibility + atomicity); volatile provides visibility only, not compound atomicity.

Thread pool / Virtual thread, A reusable set of OS threads amortizing creation cost; a virtual thread is a JVM scheduled lightweight thread multiplexed onto few OS carrier threads.

Try with resources, A try guaranteeing close on every exit path, attaching close time exceptions as suppressed exceptions on the primary.

Wildcard, A generic type argument (unbounded, or ) enabling controlled covariance/contravariance at a use site.

Version specific details (exact JDK numbers, GC flag names, preview feature status) evolve across releases, verify against current OpenJDK/JDK release notes and JEP index for your target version.


Part 5. Syntax Types And The Object Model.

L01, Syntax, Types, and the Object Model.
Everything is an object (almost): Java's type system has exactly two worlds, primitives and references, and every design decision in the language follows from that split.

Tier: Beginner Lesson handle: Write a small immutable Money class by hand with correct equals, hashCode, and toString, then prove you understand the difference between reference equality  and value equality  by demonstrating both in a tiny main method.

Intuition.

Think about the difference between a house and an address.

If you hand someone a house, they have the actual thing. If they paint a wall inside it, your wall is now painted too, because there is only one house, and you both have it. But if you hand someone an address written on paper, they have a reference to something that lives elsewhere. Copying the address does not duplicate the house. Two different slips of paper can carry the same address (pointing to the same house), or two different addresses can happen to describe houses with identical floor plans.

Java works exactly like the address model for almost everything you will ever write. When you create an object with new, Java builds the house somewhere in memory (the heap) and gives you back an address (a reference). Variables do not contain objects, they contain references to objects. This one fact explains more Java surprises than any other.

The only exception is primitives: int, long, double, boolean, char, byte, short, and float. These eight types are the actual values, the house, not the address. When you write, the variable x contains the number 5 directly. When you copy, you get two independent 5s.

Every other type, every class, array, interface, enum, and record, is a reference type. The variable holds an address. Two variables can point to the same object. An uninitialized reference holds null, meaning "no address."

This split is the bedrock of the Java object model. The rest of this lesson builds on it.

What's Actually Happening.

Primitives under the hood.

Primitives map directly to hardware representations. An int is a 32 bit two's complement integer stored inline in the variable. There is no object header, no heap allocation, no garbage collection. When you pass a primitive to a method, the runtime copies the bits. The called method cannot affect the caller's copy. This is the physical reason Java is called pass by value for primitives.

The eight primitive types and their key properties:

Reference types under the hood.

When you write:

three things happen:
The JVM allocates a block of memory on the heap large enough to hold a String object (plus its internal or byte array, depending on JVM version).
The String constructor initializes that block.
The variable s receives the memory address of that block, a reference.

The reference itself is typically a machine word wide value (32 or 64 bits, possibly compressed by the JVM). It is not a C style pointer you can do arithmetic on; Java hides the actual address from you deliberately.

The class, the object, and this.

A class is a blueprint, a static description of what fields an object will have and what methods it will respond to. An object is a live instance of that blueprint, created at runtime with new. You can have a thousand Point objects from one Point class, each holding its own x and y.

Inside every instance method, the keyword this is an implicit parameter that holds a reference to the object the method was called on. When you write this.x, you are reading the field x of the specific object that received this method call. The compiler often lets you omit this when there is no ambiguity, but understanding that it is always there is important.

Static vs. instance.

Instance members (the default) belong to an object. Each Point has its own x and y. You reach them through a reference.

Static members belong to the class itself, there is one copy, shared by all instances and accessible without any object. Math.PI is static. main is static. Static methods have no this because there is no "current object."

A common mistake is to try to access an instance field from a static method. The compiler refuses: "non static field x cannot be referenced from a static context." The error message is correct, there is no object, so there is no x to reference.

Autoboxing and the primitive/reference gap.

Java's collections (ArrayList, HashMap, etc.) work with objects, not primitives. If you want to store int values in a List, you need the wrapper class Integer, which is an object that wraps a single int.

Java performs autoboxing (primitive becomes wrapper) and unboxing (wrapper becomes primitive) automatically in most contexts:

This is syntactic sugar. Under the hood, is called to produce an object, and is called to extract the int. The magic is invisible until it causes a NullPointerException (unboxing a null wrapper crashes) or a subtle comparison fails.

The trap with Integer: The JVM caches Integer objects for small values (the exact range is implementation defined but by convention includes at least −128 to 127). So may return true (same cached object), while returns false (two distinct objects). This is a trap. Use for value comparison, always.

equals, hashCode, and toString, the holy trinity.

Every class in Java ultimately extends Object. This is not optional and not stated explicitly, the compiler adds it. Object provides default implementations of several methods, three of which matter most:

toString returns a human readable description of the object. The default implementation returns something like, the class name and the object's identity hash code in hex. This is almost never what you want. Override it.

determines value equality. The default implementation uses, reference equality. Two distinct objects with identical field values are not equal by default. This is the right default for identity based types (threads, connections), but wrong for value types (money, coordinates, dates). Override it when two objects with the same data should be considered the same.

hashCode returns an integer used by hash based collections (HashMap, HashSet, HashTable). The contract is: if is true, then must also be true. The inverse is not required, two unequal objects may share a hash code (a hash collision). But if you override equals without overriding hashCode, your objects will silently malfunction in any hash based collection. Always override both together.

The equals contract is a mathematical equivalence relation. It must be:
Reflexive: is always true.
Symmetric: if, then.
Transitive: if and, then.
Consistent: repeated calls on unchanged objects return the same result.
Null safe: must return false, never throw.

A correct equals implementation follows a fixed pattern:

Note: modern Java (check your JDK version) lets you use pattern matching in instanceof to collapse the cast, covered fully in L06.

From source to bytecode to JVM.

When you run, the compiler translates your source into bytecode, a compact, platform neutral instruction set stored in files. Bytecode is not native machine code; it runs on the Java Virtual Machine (JVM).

The JVM is an abstract computing machine. It loads files, verifies their bytecode for safety, then either interprets bytecode directly or, more commonly in production, compiles hot paths to native machine code via the Just In Time (JIT) compiler. The JIT watches which methods are called most often and compiles them to highly optimized native code at runtime, which is why Java programs often run faster after a warm up period.

Memory inside the JVM is divided into regions. The two you need to know now:
Stack: Each thread has its own stack. Each method call pushes a frame holding local variables and the operand stack. When the method returns, the frame is popped. Primitive local variables and references live here, but not the objects they point to.
Heap: All objects live here. The garbage collector periodically scans the heap, identifies objects that no living reference can reach, and reclaims their memory. You never call free in Java; the GC handles it.

This is why a local variable of type Point does not "contain" a Point object, the variable (on the stack) holds a reference, while the object lives on the heap.

The Workflow (copy this).

Follow these steps every time you write a value class:
Declare your fields. Immutability eliminates entire classes of bugs. If the state can never change after construction, you never need to worry about one caller mutating data another caller is still using.
Write a constructor that validates and assigns. Check preconditions first. Use for reference fields, throw IllegalArgumentException for numeric range violations. Then assign to this.field.
Write accessor methods (getters) but no setters. Callers can read, not modify. If you need a "changed" version, return a new instance.
Override equals. Follow the exact pattern: fast path, instanceof type check, cast, field comparison. Use for primitives, for references (or for null safe comparison).
Override hashCode in the same edit. Use as a starting point. Ensure every field used in equals is also included in hashCode.
Override toString. Return enough information for debugging. Include the class name and all significant fields. or string concatenation both work; choose whichever is clearer.
Write a main method (or a test) that proves the contracts hold. Demonstrate returning false for two distinct objects with equal content, and returning true. Confirm the hash codes match. Confirm toString is readable.

Produce the Artifact.

Below is a skeleton. Fill it in completely, then run it and read the output.

Expected output (run this and verify line by line):

If any line surprises you, re read the corresponding section above before moving on. Every surprise is a gap in the mental model.

Pitfalls.
Overriding equals but not hashCode.

What breaks: You put a Money into a HashSet and can never find it again. You put it in a HashMap as a key, and lookup always misses. The contract is violated silently, no compiler error, no runtime exception, just wrong answers.

Fix: Always override both in the same commit. Let your IDE or a static analysis tool enforce this. is the shortest correct implementation.
Using to compare strings (or any reference type).

What breaks: Currency comparisons silently fail. Two Money objects with the same currency string compare as unequal.

Fix: Use for all reference comparisons. The only time on references is correct is when you are deliberately testing object identity (rare) or comparing enum values (safe because enums are singletons).
Mutating a field that participates in hashCode after insertion.

What breaks: The object is lost inside the collection. This is why value types should be immutable.

Fix: Make fields final. The compiler will then prevent mutation. This is the deeper reason the lesson uses.
The overload trap.

The Object.equals signature is. If you write, you have added a new method rather than overriding the existing one. Collections call, so they will use the broken default. The annotation exists to catch this: add it, and the compiler will error if you didn't actually override anything.

Fix: Always write and always annotate with.
Forgetting the null check in equals.

The equals contract requires returning false for null, not throwing. Use the instanceof pattern, instanceof returns false for null arguments, so this handles both the null case and the wrong type case in one line.
Comparing float or double fields with in equals.

Floating point arithmetic can produce values that are mathematically equal but not bit for bit identical (e.g., in floating point). For this reason, the Money class in this lesson uses long (integer cents) rather than double. When you must compare double fields, either use (which handles NaN and correctly) or reconsider your representation.
Autoboxing a null and then unboxing it.

This compiles, the compiler sees the unboxing as. At runtime, calling on null throws. The fix is to never let a wrapper variable be null when you expect to unbox it, or to use the primitive type directly if nullability is not required.

Terms Used.

Primitive type, One of eight built in types (int, long, double, boolean, char, byte, short, float) whose values are stored directly in variables. Not objects; have no methods.

Reference type, Any class, interface, enum, array, or record. Variables of reference type hold a reference (address) to an object on the heap, not the object itself.

Reference, An opaque value that identifies an object's location in memory. Copying a reference does not copy the object.

null, A special reference value meaning "no object." Attempting to dereference null produces a NullPointerException.

Heap, The region of JVM memory where objects live. Managed by the garbage collector.

Stack (thread stack), Per thread LIFO memory holding method frames. Each frame holds local variables and intermediate computation values. Popped when the method returns.

Garbage collector (GC), The JVM subsystem that automatically reclaims heap memory occupied by objects no longer reachable by any live reference.

Class, A compile time blueprint describing fields, methods, and constructors. Not itself an object (though Class objects exist at runtime for reflection).

Object, A runtime instance of a class, allocated on the heap by new.

Constructor, A special method like block with no return type, named the same as the class, invoked by new to initialize a fresh object.

this, An implicit reference to the current object, available inside all instance methods and constructors.

Static member, A field or method that belongs to the class itself, not to any instance. Shared across all instances; accessible without an object.

Instance member, A field or method that belongs to a specific object. Each object has its own copy of instance fields.

Immutability, The property of an object whose state cannot change after construction. Achieved in Java primarily by declaring fields final and providing no mutating methods.

final field, A field that can be assigned exactly once (in the constructor or at declaration) and never changed afterward. Enables immutability and safe sharing., The Object method that defines value equality. Override it to make two distinct objects with the same data compare as equal.

hashCode, The Object method that returns an integer hash of the object's state. Must be consistent with equals: equal objects must have equal hash codes.

toString, The Object method that returns a human readable description. Called implicitly by string concatenation and System.out.println.

Autoboxing, Automatic conversion from a primitive to its corresponding wrapper class (e.g., int becomes Integer), performed by the compiler.

Unboxing, Automatic conversion from a wrapper object to its primitive (e.g., Integer becomes int). Can throw NullPointerException if the wrapper is null.

Wrapper class, An object counterpart to a primitive: Integer, Long, Double, Boolean, Character, Byte, Short, Float. Live in java.lang.

Bytecode, The intermediate, platform neutral instruction set produced by javac. Stored in files and executed by the JVM.

JVM (Java Virtual Machine), The runtime engine that loads, verifies, and executes bytecode, manages memory, and provides GC.

JIT (Just In Time compiler), The JVM subsystem that compiles frequently executed bytecode to native machine code at runtime for performance., An annotation that tells the compiler "this method must override an inherited one." If the signatures don't match, the compiler errors rather than silently creating an overload., A utility method in java.util.Objects that computes a combined hash from multiple values. The idiomatic shorthand for implementing hashCode., A utility method that throws NullPointerException with the given message if value is null. The idiomatic null guard in constructors.

Pass by value, Java's argument passing mechanism. Primitive arguments pass a copy of their bits; reference arguments pass a copy of the reference. The called method cannot replace the caller's variable, but it can mutate the object the reference points to.

Identity equality, Whether two variables point to the exact same object. Tested with on reference types.

Value equality, Whether two objects represent the same logical value. Tested with on reference types.

Going Deeper.

What to study next for this rung:
Read the Object class Javadoc (ship with the JDK). Observe that equals, hashCode, and toString are all public and defined on every object.
Read Effective Java (Bloch), Items 10, 13. These four items give the authoritative treatment of the equals/hashCode contract with worked counterexamples. Even reading just Item 10 will deepen your understanding significantly.
Look up java.util.Objects in the Javadoc and note every method. requireNonNull, hash, equals, and toString will appear constantly in production code.
Experiment with the Integer cache boundary. Verify with your specific JVM what the cached range actually is, and confirm that flips from true to false as you increase x.
Explore what shows you, the actual bytecode the JVM will execute for your equals method. You don't need to understand every instruction now, but seeing that your equals logic compiles to a sequence of discrete comparison opcodes builds intuition for the next rungs.

Bridge to L02, Control Flow, Methods, and Clean Classes:

Now that you have the mental model for what an object is and how value equality works, the next lesson shapes how you write methods and classes, what makes a method "do one thing," how to use enum as a real type instead of an int constant, and what pass by value means when the argument is a reference. The Money class you just wrote will serve as a worked example for encapsulation and the distinction between a mutable and immutable API.


Part 6. Control Flow Methods And Clean Classes.

Control Flow, Methods, and Clean Classes.
Shape your code, not just your logic: Turn isolated syntax into well structured programs where every method does one thing, every class hides its state, and enums replace raw constants.

Tier: Beginner Lesson handle: A multi package CLI unit converter using an enum for conversion modes, overloaded conversion methods, private fields, and a deliberate demonstration of pass by value.

Intuition.

Think of a well run restaurant kitchen. The chef doesn't walk out to greet guests, take orders, and also mop the floor. There's a strict division: the front of house manages interaction, the kitchen manages food, the dishwasher manages cleanup. Each person has a single responsibility and talks to the others only through agreed upon channels, you don't reach into the kitchen and stir someone else's pot.

That's what this lesson is about. In rung 1 you learned how Java's type system works and what a class looks like on the inside. Now you learn how to shape classes into well behaved citizens:
Methods that do exactly one thing and don't surprise you.
Access modifiers that act as the kitchen door, the public interface is narrow and intentional; the implementation is hidden.
Enums that replace "magic numbers" and String constants with first class types the compiler can reason about.
Control flow that's legible rather than clever.
Pass by value semantics that work the same everywhere, once you understand it, you stop fighting it.

The handle for this rung is a small command line unit converter. It's intentionally boring, because boring problems let you focus on structure rather than domain logic.

What's actually happening.

Control flow: the full picture.

Java's control structures are nearly identical to C and C, but a few details matter.

if / / else, the workhorse. The condition must be a boolean (not an int, Java refuses when x is an int).

switch statements come in the classic fall through form and the modern expression form. Prefer the expression form (introduced in modern Java) when each branch produces a value:

The modern form is safer and more expressive. When every enum constant is covered, the compiler does not require a default, if you later add a new enum constant and forget to handle it, the compiler tells you.

Loops, for, while, and the enhanced for each:

The break and continue keywords work as in most languages. Use them sparingly; nested loops with breaks are a readability hazard.

Methods: signatures, overloading, and varargs.

A method signature in Java is the method's name plus the types of its parameters (not the return type). Two methods with the same name but different parameter types are overloaded, the compiler picks the right one at compile time based on the argument types.

Overloading is useful when you're doing conceptually the same operation on different input shapes. Misuse it when you're doing different things, that's a different method name, not an overload.

Varargs  let a method accept a variable number of arguments of the same type. Under the hood, Java wraps them in an array:

Rules: varargs must be the last parameter; a method can have at most one varargs parameter.

Pass by value: the one rule that breaks beginners.

Java has exactly one argument passing mechanism: pass by value. Always. No exceptions.

The confusion arises because "the value" of an object variable is a reference (think: a card with the object's address on it), not the object itself.

The mental model: imagine the caller writes the address on a sticky note and gives you a copy of that note. You can go to that address and rearrange the furniture (mutate the object), and the caller sees the rearrangement. But if you throw away your sticky note and write a new address on it, you haven't changed the caller's note at all.

This rule never changes in Java. Internalize examples 2 and 3, the confusion always lives at the boundary between "I mutated the object" vs. "I rebound the reference."

Access modifiers and encapsulation.

Java has four access levels. You'll use two constantly and touch the others occasionally:

Encapsulation means making fields private and exposing only the behavior that genuinely belongs in the public contract. The goal isn't ceremony, it's changeability. When a field is private, you can rename it, change its type, or compute it on the fly without breaking any caller. When it's public, every caller is a hostage to your current implementation.

The second version lets you add validation, change the storage format (store as Kelvin internally, expose Celsius), or add caching, all without touching a single caller.

Getters vs. behavior: notice toFahrenheit above is a behavior method, not a "getFahrenheit" getter that returns a raw field. Prefer behavior methods when possible. Getters are fine but they're a yellow flag that you might be leaking implementation details.

Packages and visibility.

A package is a namespace, a folder based grouping of related classes. The convention is reverse domain name: com.example.converter. The declaration goes at the very top of the file, before imports:

Packages serve two purposes:
Namespacing, com.example.model.User and com.thirdparty.model.User can coexist.
Package private visibility, classes and members with no access modifier are visible within the package but hidden outside. This is a useful middle ground between private (too tight) and public (too loose).

For a small CLI project, two packages are enough: one for the model/logic (model) and one for the entry point and CLI parsing (cli). The model package should not know the CLI package exists.

Enums as full classes.

In C or older Java, you'd use integer constants to represent modes:

Java enums fix this completely. An enum is a class whose instances are fixed and known at compile time:

But enums in Java are real classes. They can have fields, constructors, and methods:

Enums give you:
Type safety: a ConversionMode parameter can't receive a stray integer.
Exhaustive switching: the compiler warns when you add a constant but forget a switch arm.
Built in utilities: returns all constants; parses a string.
Identity: works correctly (enum constants are singletons).

This is the rung where enums stop feeling like a minor convenience and start feeling like the obvious right tool.

Basic I/O with the standard library.

For a CLI, you'll read from System.in and write to System.out. The standard idiom for line based input is Scanner:

For output, System.out.println for a full line, System.out.printf for formatted output:

System.err is for error messages, it's a separate stream from System.out, so errors don't mix with normal output when the program is piped.

The workflow (copy this).

Follow these steps in order to build the artifact from scratch.

1. Lay out the package structure before writing a line of code.

Decide what belongs where. For this project:
com.example.converter.model, ConversionMode enum, Converter class
com.example.converter.cli, Main class, CliParser class

Write each source file in the matching directory path. The directory path must mirror the package name.

2. Define the enum first.

The enum is the vocabulary the rest of the program speaks. Defining it first forces you to name the modes precisely before you implement anything.

Add a label field and a static fromArg method that maps a CLI string to a constant. This keeps CLI parsing logic out of your model classes.

3. Write the Converter class with private state and public behavior.

The converter's job is arithmetic, it knows nothing about the CLI. Its fields (if any) are private. Its methods take inputs and return outputs; they do not print to the console.

Write at least two overloads of the conversion method: one that takes a double, and one that takes a formatted String (and parses it internally). This gives you a concrete reason to use overloading rather than inventing one artificially.

4. Write the CliParser class.

This class reads arguments from or from Scanner. It knows about the CLI but delegates all arithmetic to Converter. It should not contain any conversion formulas.

5. Write Main.

should be short: create a parser, parse the input, call the converter, print the result. It orchestrates; it does not calculate.

6. Write a deliberate pass by value demonstration.

Add a small static method in Main or a dedicated Demo class that shows all three cases: primitive copy, object mutation through a copied reference, and failed rebind. Print before and after. Run it. The output will be more convincing than any explanation.

7. Compile and run from the command line (not just your IDE).

Compiling by hand at least once forces you to understand what the classpath and the flag actually do.

Produce the artifact.

Below is the full skeleton. Fill in the blanks marked..

Compile and run.

Expected output for:

Read each line and make sure you can explain it without looking at the code.

Extend it yourself.

Once the base program compiles and runs, try these extensions before moving on:
Add a MILES TO KILOMETERS / KILOMETERS TO MILES pair to ConversionMode. Notice that the switch in immediately flags as incomplete until you add the new arms. This is the exhaustiveness guarantee in action.
Add a convertAverage command that accepts multiple values:

Wire it to.
Add a flag that controls how many decimal places to print. Put the parsing logic in CliParser and the formatting in Main. Notice that Converter doesn't change at all, it never should, because it's not responsible for display.

Pitfalls.

Pitfall 1: Switch fall through in the classic form.

Fix: use the modern switch expression with arrows. Fall through is impossible in the arrow form.

Pitfall 2: Thinking reassigning a parameter changes the caller's variable.

This trips people up because String is an object. But Java still passes the reference by value. rebinds the local copy of the reference; it doesn't affect what x points to. If you need a method to "return" a modified value, use a return statement.

Pitfall 3: Public fields.

Make fields private. Expose them via constructor parameters (validated) or behavior methods. The extra keystrokes pay off the first time you need to add validation without changing every call site.

Pitfall 4: Enums parsed with string constants instead of valueOf or a custom method.

Write a fromArg (or fromString) factory method on your enum. It centralizes parsing and lets you accept human friendly input  rather than forcing callers to know Java's internal constant names.

Pitfall 5: Logic in Main.

Main should orchestrate: parse, delegate, output. Any formula in Main is a sign that some logic belongs in a model class. The payoff: if you add a GUI or a REST API later, you import the model classes and ignore Main entirely.

Pitfall 6: Catching Exception too broadly.

Catch the narrowest exception type that makes sense. IllegalArgumentException is for bad input; NumberFormatException is for unparseable numbers. Catching Exception swallows null pointer bugs, logic errors, and out of memory errors with the same "something went wrong" message. Rung 3 covers exception design in depth.

Pitfall 7: Overloading on return type.

Java does not support overloading on return type alone:

Overloads must differ in their parameter types or count. If you need both a double and an int result, use different method names (convertToInt) or let the caller cast.

Terms used.

Access modifier, A keyword (public, protected, private, or absent) that controls which code can see a class, method, or field. The absent case is called package private.

Encapsulation, The practice of hiding implementation details behind a narrow, intentional public interface, typically by making fields private and exposing behavior through methods.

Enum, A Java type whose complete set of instances is defined at compile time as named constants. Enums in Java are full classes with fields, constructors, and methods.

Exhaustive switch, A switch expression (or, in rung 6, a pattern matching switch) where every possible input value is covered. When switching over an enum with arrows and no default, the compiler enforces exhaustiveness.

Fall through, The behavior in a classic switch statement where execution continues into the next case's body when break is absent. The arrow form switch expression eliminates fall through.

Method overloading, Defining multiple methods with the same name but different parameter types or counts. The compiler selects the correct overload at compile time.

Method signature, The combination of a method's name and its parameter types (not the return type). Signatures must be unique within a class.

Package, A named namespace grouping related classes. Declared with package at the top of a source file; maps to a directory path on disk.

Package private, The default visibility when no access modifier is written. The member is visible to all classes in the same package and invisible outside it.

Pass by value, Java's single argument passing mechanism. The value of the argument expression is copied into the parameter. For primitives, the primitive value is copied. For objects, the reference (address of the object) is copied, not the object itself.

Varargs, A special parameter syntax  that lets a method accept zero or more arguments of the same type. The compiler collects them into an array. Varargs must be the last parameter.

System.out / System.err, The standard output and standard error streams, respectively. Write normal output to System.out; write error messages to System.err so that piping and redirection work correctly.

Going deeper.

To solidify this rung:
Read Effective Java (Bloch) items on overloading (item 52), minimizing accessibility (item 15), and using enums (items 34, 38). These are the canonical treatment of the topics in this lesson.
Experiment with package private classes: write a class without any access modifier and verify that classes outside the package genuinely cannot see it.
Add a mode that uses Scanner to read conversions in a loop until the user types quit. This gives you real practice with while loops and Scanner.

Bridge to rung 3: Your converter's fromArg throws IllegalArgumentException when it receives an unknown mode. That's appropriate for programming errors, but what about user errors versus internal errors? How should the program distinguish between "the user typed by accident" and "the converter encountered a null mode because of a bug"? Rung 3, Interfaces, Inheritance, and Exceptions, introduces the exception hierarchy, checked vs. unchecked exceptions, and the pattern that keeps resource cleanup from being accidentally skipped. It also shows you how to program to abstractions (interface) rather than implementations, so that your converter could swap in a different engine without the CLI knowing.


Part 7. Interfaces Inheritance And Exceptions.

Interfaces, Inheritance, and Exceptions.
Program to abstractions, fail deliberately: Model behavior with interfaces, share structure with inheritance only when warranted, and treat exceptions as a part of your API, not an afterthought.

Tier: Novice Lesson handle: A PaymentMethod interface with Card and Cash implementations, called polymorphically, wired with and a custom checked PaymentException.

Intuition.

Imagine you are running a coffee shop. When a customer reaches the counter, you do not care how they are going to pay, card, cash, phone tap, you care only that payment happens and that you receive a receipt. Your cashier operates the same way regardless of which method the customer chooses. The customer hands over their payment method; the cashier calls "charge"; the result comes back.

That is the core idea behind programming to an interface. Your Cashier class does not need to know the difference between Card and Cash. It knows only that whatever it receives can. The concrete type is decided at runtime, the customer's choice, and the cashier's code stays clean and unchanging.

Now imagine two failure scenarios. The first: the card is declined. That is a domain meaningful failure, the caller absolutely must handle it; you cannot just ignore it and print a receipt as though nothing happened. The second: the card reader's USB cable falls out of the machine mid transaction. That is a programming environment failure, unexpected and usually unrecoverable at the call site.

Java's exception model was designed with this distinction in mind: checked exceptions for deliberate, recoverable failure paths that callers must acknowledge; unchecked exceptions for bugs or infrastructure failure that callers usually cannot do anything about.

Put those two ideas together, polymorphic abstraction and deliberate failure, and you have the whole lesson in a sentence: write code that does not care which implementation it holds, and write code that cannot ignore the ways that implementation can fail.

What's actually happening.

Interfaces: contracts without implementation.

An interface in Java declares a contract, a set of method signatures that any implementing class promises to fulfill. Before Java 8, interfaces could contain only abstract method declarations and constants. Modern Java enriched them with:
default methods: a method body provided by the interface itself, which implementing classes inherit but can override. Useful for adding new behavior to an existing interface without breaking every implementation in the codebase.
static methods: utility methods scoped to the interface type, called on the interface name directly (e.g., ). Not inherited by implementing classes.
private methods (since Java 9): helpers shared among default and static methods inside the interface, invisible to the outside world.

When you write, you are making a compile time promise: "Every abstract method declared in PaymentMethod will have an implementation in Card." If you break that promise, the compiler refuses to build.

An interface does not carry any instance state. It cannot have instance fields (only constants). This is why interfaces model behavior, not data.

Inheritance: shared structure, not shared everything.

extends lets one class inherit the fields and methods of another. This is the right tool when two things share not just a behavior contract but a common implementation, when you find yourself duplicating real code. The canonical example: InputStream and its family of subclasses all need a that delegates to read. That delegation logic lives once in the abstract base class.

The rule of thumb: prefer composition over inheritance. If you want class A to have capability B, the first question is whether A is a B in a meaningful semantic sense, or whether A merely uses B. If it merely uses B, give A a field of type B and delegate. Inheritance creates the strongest coupling Java has, subclass internals are exposed to superclass internals, and changing the superclass can silently break subclasses in ways that are hard to detect.

Use when you want to:
Share state (fields) across implementations
Provide some methods complete and some as abstract stubs
Enforce that a class cannot be instantiated directly

Use an interface when you want to:
Define a contract that unrelated classes can satisfy (a Printable might be implemented by both a Document and a Photo)
Let a class participate in multiple contracts (Java has single inheritance but unlimited interface implementation)
Keep the abstraction as thin as possible, with no forced coupling on state

Dynamic dispatch.

When the JVM calls a method through a reference typed to an interface or superclass, it determines at runtime which actual class's method to invoke. This is called dynamic dispatch (or virtual dispatch). The reference type tells the compiler which methods are legal to call; the runtime type of the object determines which implementation runs.

The JVM uses a structure called a vtable (virtual method table) per class to make this fast, it is a direct function pointer lookup, not a slow search.

The checked/unchecked split.

Java exceptions form a hierarchy rooted at Throwable:
Error, JVM level catastrophes (stack overflow, out of memory). Do not catch these in normal code.
Exception, the main branch.
RuntimeException and its subclasses: unchecked. The compiler does not require callers to declare or handle them. Used for programming errors (NullPointerException, IllegalArgumentException) and situations where recovery at the call site is impractical.
Everything else under Exception: checked. The compiler requires that callers either catch the exception or declare it with throws. Used for expected failure modes that the caller can and should handle, file not found, network timeout, payment declined.

The checked/unchecked line runs through RuntimeException, not through Exception itself, anything below RuntimeException is unchecked, everything else under Exception is checked.

The checked/unchecked debate is real in the Java community. The modern tendency is to use checked exceptions sparingly, only when the caller genuinely has a meaningful recovery path. Overuse of checked exceptions creates "exception pollution," where every method in a call stack declares and no one actually handles it.

Design your own exception types when:
The failure has a specific meaning in your domain (not just "something went wrong")
Callers might want to catch that specific failure and react differently than to any other failure
You want to attach domain specific data to the failure (e.g., the attempted amount, the decline code)

Extend Exception for checked; extend RuntimeException for unchecked.

try with resources and AutoCloseable.

Any class that manages an external resource, a file, a network connection, a database cursor, should implement AutoCloseable (or its subinterface Closeable). AutoCloseable requires exactly one method.

The statement guarantees that close is called when the block exits, regardless of whether it exits normally or by throwing an exception:

This is syntactic sugar for a block, but it handles the tricky case where both doWork and close throw, the try with resources suppresses the close exception and attaches it to the primary exception as a suppressed exception, retrievable via. Writing this correctly by hand in a finally block is surprisingly error prone, which is why exists.

You can open multiple resources in one statement, separated by semicolons. They are closed in the reverse order of declaration (last opened, first closed), mirroring how you would close a stack of open files.

Exception chaining.

When you catch a low level exception and re throw a higher level, domain specific one, always pass the original as the cause:

This preserves the full stack trace and root cause, which is invaluable when debugging. Without it, the original failure is silently swallowed, and you get a bug report that says "payment failed" with no clue why.

The workflow (copy this).

Follow these steps when designing a new polymorphic domain with exception handling:
Identify the behavior contract. What is the one thing all implementations must do? Name it as a verb noun pair (e.g., ). Write it as an interface.
Identify the failure modes. For each method in the interface, ask: what can go wrong that the caller must acknowledge? Those are candidates for checked exceptions. What can go wrong due to programmer error or unrecoverable environment failure? Those are candidates for unchecked exceptions or to be left to propagate naturally.
Design the exception type before the implementation. The exception is part of the API surface. Give it the fields callers will need (amount attempted, error code, etc.) and a constructor that accepts a cause.
Write the interface with on the appropriate methods.
Write two concrete implementations. Make them as simple as possible, you are testing the design, not building production code.
Write the consuming code, the class that holds a PaymentMethod reference and calls charge, before you think about the implementations. If the call site is awkward, the design is wrong.
Identify any resource that needs cleanup. Implement AutoCloseable on it, and consume it with at the call site.
Write a main that exercises both implementations and forces the exception path.

Produce the artifact.

Below is the complete skeleton. Read every comment, fill it in, and run the program. You are done when it prints a success receipt for cash, a decline message for a card you deliberately mark as declined, and a gateway error message for a card you mark as "gateway down", all without any unhandled exception.

Amount.java.

PaymentException.java.

PaymentReceipt.java.

PaymentGateway.java.

PaymentMethod.java.

Card.java.

Cash.java.

Cashier.java.

Main.java.

Expected output (approximately).

Notice that in Scenario 4, appears even though an exception was thrown inside submitCharge. That is guaranteeing cleanup. Without it, a network exception would leak the connection.

Pitfalls.
Catching Exception (or Throwable) to silence the compiler.

This is the Java equivalent of lying. The checked exception exists because the compiler wants to force you to think about what to do when payment fails. If you catch it and do nothing, you have told the compiler "I handled it" when you have not. Always either log and rethrow, translate to a domain exception, or genuinely recover.
Dropping the cause on re throw.

The root cause stack trace is your only clue in production. Dropping it is almost always a mistake.
Implementing close that throws unchecked exceptions.

If close throws and the try body also threw, the try with resources machinery suppresses the close exception and attaches it to the primary. This is correct behavior. But if close throws a checked exception, callers of must now declare or catch it, which is annoying. Prefer close that logs and swallows errors when cleanup failure is non fatal, and documents the failure clearly.
Using inheritance where composition fits better.

The inheritance version exposes every ArrayList method (add, remove, sort.) on Card, which is almost certainly not what you want.
Making every exception checked.

The test is: can the caller do anything meaningful when this happens?
Card declined? Yes, caller can ask for another payment method. Checked.
NullPointerException in your own code? No, the caller cannot recover; this is a bug. Unchecked.
File not found? Yes, caller can fall back to a default. Checked.
Array index out of bounds? No, this is a programmer error. Unchecked.

If you make everything checked, callers add everywhere, which defeats the purpose.
Forgetting that default methods are inherited, not injected.

If you add a default method to an interface and a class already has a method with the same signature from a parent class, the class wins. If a class implements two interfaces that both provide a default with the same signature, the class is required to override it and choose one explicitly. The compiler will tell you; do not be surprised by it.
Closing a resource in finally instead of.
Widening access in overrides, but not narrowing exception declarations.

An overriding method can declare fewer checked exceptions than the interface (or declare none), but it cannot declare new checked exceptions. does not throw anything, which is fine, callers programming to PaymentMethod still see and must handle it. This is correct and deliberate: the interface contract says "this might fail"; a specific implementation saying "mine never does" is a compatible promise.

Terms used.

interface, A named type that declares method signatures (and optionally default/static implementations) without instance state. Classes implement interfaces.

abstract class, A class that cannot be instantiated and may contain both implemented and abstract (stub) methods. Used when implementations share state or partial logic.

default method, A method with a body declared in an interface. Implementing classes inherit it but may override it.

static interface method, A method with a body declared in an interface, called on the interface name. Not inherited by implementing classes.

dynamic dispatch (virtual dispatch), The JVM's mechanism of determining at runtime which method implementation to call, based on the actual type of the object rather than the declared reference type.

polymorphism, The ability to call the same method on different objects and get different behavior based on each object's actual type.

composition over inheritance, The design principle that says: if A merely uses B rather than truly being B, give A a field of type B rather than extending B.

checked exception, A subclass of Exception that is not a RuntimeException. The compiler requires callers to either catch it or declare throws.

unchecked exception, A subclass of RuntimeException (or Error). The compiler does not require callers to handle it. Used for bugs or unrecoverable situations.

AutoCloseable, A single method interface  that makes an object eligible for.

Closeable, Like AutoCloseable but narrows close to throw only IOException. Both work with., A try statement with a resource declaration. Guarantees close is called on the resource when the block exits, whether normally or by exception.

suppressed exception, When both the try body and close throw, attaches the close exception as a suppressed exception on the primary exception. Accessible via.

exception chaining, Passing the original exception as the cause when constructing a new exception. Preserves the root cause stack trace.

throws clause, Declared on a method signature to indicate which checked exceptions the method may throw. Callers are required to handle or re declare them.

vtable (virtual method table), A per class data structure the JVM uses to implement dynamic dispatch efficiently; a lookup table mapping method signatures to implementing code addresses.

Going deeper.

Sealed types and pattern matching (L06): Once you are comfortable with interfaces and inheritance, the next evolution is sealed hierarchies, interfaces or abstract classes that enumerate exactly which implementations are allowed. Combined with Java's switch expressions and pattern matching, the compiler can verify that you have handled every variant. This is the modern Java answer to "how do I model a closed set of types without relying on convention?" L06 covers exactly this.

What to study now:
Read the official Java tutorial sections on interfaces and on exceptions. The sections on default methods and are worth reading word for word.
Add a third PaymentMethod implementation, e.g., a DigitalWallet that has a balance and throws PaymentException when the balance is insufficient. Note how Cashier requires zero changes.
Experiment with getSuppressed: force both submitCharge and close to throw, catch the PaymentException in Main, and print the suppressed exceptions. Understand exactly what you would lose if you had used a finally block instead.
Look at java.io.Closeable vs java.lang.AutoCloseable, understand why Closeable narrows the exception type and when that matters.
Read about the Liskov Substitution Principle (LSP). Every design decision in this lesson, why can omit, why you program to the interface, why you should not add arbitrary methods to subclasses, flows from LSP. It is the theoretical backbone of good polymorphic design.

Bridge to L04: You now have a typed, polymorphic domain, but all the collections that hold PaymentMethod objects are raw. L04 introduces generics and the collections framework, giving you the vocabulary to say precisely: "this is a, not a raw List," and the judgment to choose between a List, a Set, and a Map when you build the next feature.


Part 8. Generics And The Collections Framework.

L04, Generics and the Collections Framework.
Type safety with purpose: Write containers and data structures that the compiler verifies, backed by the collection that actually fits the job.

Tier: Novice Lesson handle: A generic, type safe LRU cache backed by LinkedHashMap, using bounded type parameters and a wildcard bulk load method.

Intuition.

Imagine a library's inter library loan system. When you request a book, the librarian doesn't hand you a cardboard box labeled "THING" and tell you to figure out what's inside. She hands you the exact book, the type is part of the contract. If you requested a cookbook, a cookbook is what you get back; the system refuses to accidentally give you a tax manual.

Before generics (Java 1.4 and earlier), every collection was that cardboard box. You put an Object in, you got an Object back, and you had to cast it yourself. Casting is a runtime operation: the compiler trusted you, and if you were wrong, you found out when the program crashed with a ClassCastException. That failure is invisible at compile time and often surfaces far from the line that introduced the bug.

Generics shift that failure to compile time, where it is cheap and obvious. A is a list that the compiler guarantees only ever holds Strings. No cast needed on the way out. No surprise at runtime.

The Collections Framework is the standard library's set of ready made data structures: lists, sets, maps, queues. Understanding generics and collections together is the skill, knowing not just that they are type safe, but how to express the bounds and wildcards that make your own generic code work across all the types you care about.

What's actually happening.

Generic classes and methods.

A generic type parameter is a placeholder declared in angle brackets. When you write:

The T is not a class. It is a compile time variable that will be substituted with a real type at each use site:

The compiler checks each use independently. You cannot put an Integer into a.

A generic method declares its own type parameter, independently of any class level parameter:

The type is inferred from the arguments at the call site.

Bounded type parameters.

Unbounded T means "any type." Often you need more. A bounded type parameter constrains what T can be:

extends here means "extends or implements", it works for both classes and interfaces. You can stack multiple bounds:

The class bound (if any) must come first; interface bounds follow with.

Wildcards and PECS.

Wildcards appear in use sites, parameter types, field types, where you need flexibility about what parameterization is acceptable. There are three forms:

The rule for choosing between them is PECS: Producer Extends, Consumer Super.
If a parameter produces values for you to read, use extends.
If a parameter consumes values you supply, use super.

Worked example:

This one method signature allows you to copy a into a, which is correct, while preventing you from copying a into a, which would be unsound.

Why does this work? is NOT a subtype of, even though Integer is a subtype of Number. This surprises almost everyone the first time. The reason: if it were, you could do:

Generics are invariant by default. Wildcards are the controlled, safe way to introduce covariance or contravariance at specific points.

Type erasure.

Generics are a compile time construct. At runtime, the JVM does not know what T is. The compiler:
Checks all the types.
Inserts casts where needed.
Erases the type parameters, becomes List (the raw type) in bytecode.

This has concrete consequences:
You cannot write or, the runtime doesn't know what T is.
You cannot write, at runtime it is just.
You cannot overload on generic types: and have the same erasure and will cause a compile error.
The getClass of a and a is identical.

Erasure exists for backward compatibility with pre generics bytecode. It is a design tradeoff you simply need to know about.

The Collections Framework.

The core interfaces form a hierarchy:

Key implementations and when to use each:

List
ArrayList, random access by index in O(1), append in amortized O(1). Default choice when you need a list.
LinkedList, O(1) insert/remove at ends; slower random access. Use as a Deque, not a List.
ArrayDeque, faster than LinkedList as a stack or queue; preferred over both for that role.

Set
HashSet, O(1) add/contains/remove. No order guaranteed. Requires correct equals/hashCode.
LinkedHashSet, HashSet + insertion order iteration. Slightly slower, more memory.
TreeSet, O(log n) everything. Iteration in natural (or Comparator) order. Elements must be Comparable or you must supply a Comparator.

Map
HashMap, O(1) average get/put. No order. The default map.
LinkedHashMap, HashMap + insertion order (or access order) iteration. This is the basis for LRU caches.
TreeMap, O(log n), sorted by key. Use when you need headMap, tailMap, floorKey, etc.

Queue / Deque
ArrayDeque, general purpose stack or queue; faster than Stack (which extends Vector, avoid it) and usually faster than LinkedList.
PriorityQueue, min heap; poll gives the smallest element. Use when you need "next smallest/highest priority."

Thread safe variants (introduced in L07 / L08):
ConcurrentHashMap, CopyOnWriteArrayList, LinkedBlockingQueue, etc.
Do not reach for as a default, it has coarser locking and is usually the wrong choice.

Iteration and the for each contract.

The for each loop works on anything that implements. That interface requires one method:

in turn requires hasNext and next, with an optional remove. When you write:

The compiler rewrites it to:

You may not structurally modify a collection during a for each loop (adding or removing elements) unless through the iterator itself via. Doing otherwise throws ConcurrentModificationException.

Comparable vs Comparator.

is implemented by the class itself to define its natural order:

The contract: return negative if, zero if equal, positive if. Always implement in terms of type specific comparison methods (Double.compare, Integer.compare, etc.) rather than subtraction, subtraction overflows.

is an external ordering, defined separately from the class. Use it when:
The class is not yours and has no natural order (or the wrong one for your context).
You need multiple orderings for the same type.

Collections.sort, List.sort, TreeSet, and TreeMap all accept a Comparator. Arrays.sort does too.

The workflow (copy this).
Identify the access pattern first. Before writing a single line of code, answer: Do you need index access? Order? Unique keys? Lookup by key? That answer picks your collection.
Pick the collection, not the implementation. Declare fields and parameters as, interfaces, not ArrayList, HashMap, HashSet. Assign the concrete type at construction. This decouples callers from implementation.
Write your generic class with the narrowest useful bound. If you need T to be comparable, write. If T just needs to be an object with no constraints, leave it unbounded. Avoid over constraining.
Apply PECS at every method boundary that passes a collection. Any method that reads from a collection parameter should take. Any method that writes to a collection parameter should take. Both actions in one method: use a plain type variable.
Do not suppress unchecked warnings without a comment. If you must cast from a raw type (e.g., when deserializing from a non generic API), document why the cast is safe and annotate on the narrowest scope.
Write a toString, equals, and hashCode for keys. If your type will live in a HashSet or as a key in a HashMap, its equals and hashCode must obey the contract from L01. A broken hashCode causes silent data loss in hash based collections.
Test the edge cases. Empty collection, single element, exactly at capacity, over capacity, null keys/values (decide your policy and enforce it).

Produce the artifact.

The LRU Cache.

An LRU (Least Recently Used) cache evicts the entry that was accessed least recently when the cache reaches capacity. LinkedHashMap with access order mode does exactly this: it relinks an entry to the tail on every get or put, so the head is always the oldest accessed. Override removeEldestEntry to trigger eviction automatically.

A generic utility: bounded copy helper.

To practice a standalone generic method with both PECS positions:

Exercise: extend the cache.

Once the above compiles and basic gets/puts work, add:
A method that removes an entry explicitly.
A method that computes and caches a value on miss. This previews the lambda material from L05 without requiring you to understand it deeply yet.
A Comparator based mostRecentKeys method that returns keys sorted by most recently accessed order (hint: LinkedHashMap in access order iterates LRU to MRU; reverse the iteration).

Pitfalls.

Pitfall 1: Using raw types.

Raw types exist only for legacy compatibility. Treat a raw type warning as an error in new code.

Pitfall 2: Assuming is a.

This trips up almost every developer once. Whenever you get a compile error about incompatible types in a collection parameter, ask: "Is this a covariance problem? Should I use extends?"

Pitfall 3: Trying to instantiate T.

Workarounds: accept a (previewed in L05), or pass a and use reflection via. The approach is almost always cleaner.

Pitfall 4: Modifying a collection while iterating.

Pitfall 5: Subtraction in compareTo.

Every numeric type has a static compare method. Use it.

Pitfall 6: Putting mutable objects in a HashSet or as HashMap keys.

Either make keys/set elements immutable, or base hashCode only on fields that never change.

Pitfall 7: Reaching for ArrayList by reflex.

Before you write, ask:
Do I need O(1) contains/add/remove? becomes HashSet / LinkedHashSet
Am I using this as a stack or queue? becomes ArrayDeque
Do I need sorted iteration? becomes TreeSet / TreeMap
Do I need key becomes value lookup? becomes HashMap

ArrayList is correct for indexed, ordered sequences where duplicates matter. It is wrong everywhere else.

Pitfall 8: Suppressing unchecked warnings without justification.

The cast may genuinely be safe if you control the serialization, but future maintainers can't tell. Add a comment explaining why:

Terms used.

Type parameter, A placeholder type variable declared in angle brackets  that is substituted with a concrete type at each use site. Checked at compile time.

Bounded type parameter, A type parameter with a constraint: means T must be Foo or a subtype (or implementor) of Foo. Multiple bounds use.

Wildcard, A in a use site type that stands for an unknown type. Three flavors: unbounded, upper bounded, lower bounded.

PECS, Producer Extends, Consumer Super. The rule for choosing between extends and super wildcards based on whether you are reading from or writing to a collection parameter.

Type erasure, The compile time mechanism by which generic type parameters are removed from bytecode. At runtime, and are both just List. Generics are enforced only by the compiler.

Raw type, A generic type used without type parameters, e.g., List instead of. Exists for legacy compatibility; defeats type safety and should not appear in new code.

Invariance, is not a subtype of even though Integer is a subtype of Number. Generics are invariant by default; wildcards provide controlled covariance or contravariance.

Covariance, Allowing a where a is expected; safe for reads, unsafe for writes.

Contravariance, Allowing a where a is expected; safe for writes, limited for reads.

Iterable / Iterator, The two interfaces that power the for each loop. Iterable produces an Iterator; Iterator has hasNext, next, and remove.

ConcurrentModificationException, Thrown when a collection is structurally modified during iteration (other than through the iterator itself). A fail fast signal that you have a structural bug, not a thread safety problem per se.

Comparable, An interface a class implements to define its own natural ordering via compareTo. Used by TreeSet, TreeMap, Collections.sort without an explicit comparator.

Comparator, An external ordering object passed to sort, TreeSet, TreeMap, etc. Allows multiple orderings for the same type, or ordering of types you don't own.

Natural order, The default ordering a class defines via Comparable, e.g., Integer orders by numeric value, String orders lexicographically.

LRU eviction, Least Recently Used: when a cache reaches capacity, the entry that was accessed furthest in the past is discarded. LinkedHashMap in access order mode implements this naturally.

Access order LinkedHashMap, A LinkedHashMap constructed with. Every get or put moves the accessed entry to the tail of the internal doubly linked list, making the head always the LRU entry.

Going deeper.

Practice first. Before moving on, make sure you can:
Write a generic class with at least one bounded type parameter and compile it.
Write a loadAll method that uses correctly and verify it accepts subtypes at the call site.
Pick HashMap, LinkedHashMap, TreeMap, and ArrayDeque and articulate in one sentence why each was chosen for a concrete scenario.
Explain type erasure to someone, including why is illegal and what the workaround is.

Collections deep dives worth your time:
Read the Javadoc for LinkedHashMap.removeEldestEntry, the LRU trick in this lesson is documented there directly.
Read NavigableMap to understand floorKey, ceilingKey, headMap, tailMap, methods that make TreeMap far more powerful than just a sorted HashMap.
Look at ArrayDeque vs PriorityQueue to understand when you want FIFO vs priority based ordering.
Read Collections utility methods: unmodifiableList, singletonList, nCopies, frequency, disjoint. These replace a lot of hand written loops.

On generics:
Angelika Langer's Java Generics FAQ (freely available online) is the authoritative reference if you want to reason through complex wildcard scenarios rigorously.
Bloch's Effective Java, items on generics (especially the PECS item and the item on eliminating unchecked warnings), are the canonical industry guidance.

Bridge to L05, Lambdas, Functional Interfaces, and Streams:
L05 takes everything you built here and adds a declarative pipeline on top. Streams are generic, their terminal operations take functional interfaces, and the collectors produce maps and lists you'll recognize from this lesson. The boundary between "pick the right collection" and "express the right pipeline" is where the two lessons meet. A groupingBy collector, for instance, produces a, and you now understand exactly what that type means.

Next lesson: L05, Lambdas, Functional Interfaces, and Streams


Part 9. Lambdas Functional Interfaces And Streams.

L05, Lambdas, Functional Interfaces, and Streams.
Say what you want, not how to get it: functional style Java turns pipelines of data into readable declarations instead of imperative loops.

Tier: Intermediate Lesson handle: Build a real grouping and aggregation report purely with streams, then articulate one place where you deliberately reached for a loop instead.

Intuition.

Imagine you run a bookstore. Every morning an assistant drops a stack of sales slips on your desk. You want three things from that stack: total revenue by genre, the single best selling title in each genre, and a formatted summary you can email to your manager.

With a plain loop, you'd write code that sounds like instructions to that assistant: "Pick up the first slip. Check the genre. Find the right pile. Add to the running total. Pick up the next slip." That's fine, it works, but all the bookkeeping noise drowns out the actual intent.

With streams, you write code that sounds like instructions to yourself: "Group by genre. Within each group, sum the prices. In each group, find the max by copy count. Format the result." The how, the iteration, the intermediate accumulation, disappears. What remains is the what.

That shift from imperative to declarative is the whole point. Lambdas are the tiny anonymous functions you hand to the pipeline. Functional interfaces are the types those lambdas satisfy. Streams are the pipeline itself. Together they let you express data transformations at the level of the transformation, not the level of the loop counter.

The catch, and this is important, is that the abstraction has a cost. Streams are not always the right tool. Part of being a competent Java programmer is knowing which register to reach for.

What's Actually Happening.

Lambdas under the hood.

A lambda is syntactic sugar. When you write:

the compiler does not create an anonymous class with a method. It uses invokedynamic, a JVM instruction introduced to support dynamic languages, to defer the exact shape of the object to runtime via the LambdaMetafactory. The first time that lambda site is hit, the JVM bootstraps a lightweight object that implements the target interface. Subsequent calls reuse it. The upshot: lambdas are generally as fast as anonymous classes and often faster, with less bytecode overhead.

What matters to you as the programmer is simpler: a lambda is a value that represents a block of behavior. It has a type, the functional interface it satisfies, and it can be passed around, stored, and called later.

Functional interfaces.

A functional interface is any interface with exactly one abstract method (SAM, single abstract method). The annotation asks the compiler to enforce this, but any SAM interface works as a lambda target.

The standard library ships a full toolkit in java.util.function:

There are primitive specializations, IntFunction, ToIntFunction, IntPredicate, etc., that avoid boxing. Reach for them whenever you know the type is a primitive and performance matters.

Method references.

A method reference is a lambda that does nothing but call one specific method. Four flavors:

They are exactly equivalent to the corresponding lambda; use whichever reads more naturally. Method references tend to be cleaner when the lambda body is nothing but a forwarded call.

Effectively final and closure capture.

A lambda can read local variables from the enclosing scope, but only if those variables are effectively final, assigned once and never changed after that. This restriction exists because lambdas may outlive the stack frame that created them (think: passing a lambda to a thread). The JVM captures the value, not the variable slot.

Instance fields and static fields have no such restriction, they live on the heap, so the lambda can always find them.

The Stream pipeline.

A is a sequence of elements supporting sequential and parallel aggregate operations. It is not a data structure, it does not store elements. It describes a pipeline of operations to be applied when a terminal operation requests results.

Every pipeline has three parts:
Source, where elements come from
Intermediate operations, lazy transformations that return a new Stream
Terminal operation, the thing that actually triggers computation and produces a result or side effect

The key word is lazy. Intermediate operations are not executed until a terminal operation is called. This means the JVM can fuse loops, short circuit, and avoid materializing intermediate collections.

Streams are single use. Once a terminal operation fires, the stream is consumed. Calling any method on a spent stream throws IllegalStateException.

Core intermediate operations.

Core terminal operations.

Collectors and grouping.

Collectors is the factory for Collector implementations. The big ones:

Downstream collectors are what make groupingBy powerful, they tell the stream what to do with the values inside each bucket. You can nest them.

Optional.

is a container that holds either a value or nothing. It exists to force you to acknowledge the possibility of absence at the type level, instead of returning null and hoping the caller checks.

Do not use without calling isPresent first, that defeats the purpose. Prefer orElse, orElseGet, orElseThrow, or map/flatMap to stay in the Optional idiom.

The Workflow (Copy This).

Follow these steps whenever you build a stream pipeline.

1. Name your goal as a sentence.
Before writing code, write a comment: "Group orders by genre, sum revenue per group, find the max revenue title per group." If you can't say it plainly, the pipeline will be hard to write.

2. Choose your source., etc.

3. Add intermediate operations left to right.
Start with filter to shrink the data early. Then map to transform. Use flatMap only when each element fans out into multiple elements. Keep each step small and named.

4. Choose a terminal operation.
If you want a collection: or.
If you want a grouping.
If you want a single value: reduce, count, min, max, findFirst.
If you want side effects only: forEach.

5. Handle Optional properly.
Any terminal that might return no result (min, max, findFirst, findAny, reduce without identity) returns. Unwrap it explicitly, never call naked.

6. Ask: should this be a loop instead?
If your "pipeline" requires mutating external state, throwing checked exceptions mid stream, or has complex branching inside the lambda bodies, reach for a loop. Write the loop. Do not apologize.

Produce the Artifact.

Here is the full handle for this lesson. Read through it once, then close it and reconstruct it from scratch before moving on.

Domain setup.

The report engine.

Expected output (approximately).

The deliberate loop.

Here is the case where a loop is the right tool. Suppose you need to build an audit log: for each sale, if revenue exceeds a threshold, write a line to a PrintWriter. PrintWriter.println declares IOException (checked). You cannot call a checked exception throwing method inside a lambda without catching it, which means wrapping every call in a try catch, a smell that tells you the abstraction is fighting you.

Write a comment, as this code does, explaining why you chose the loop. Silence invites a future reviewer to "clean it up" with a stream.

Pitfalls.
Calling without checking.

Optional exists to make absence visible. opts back out of that visibility. Treat as a last resort reserved for cases where you have already proven presence (via isPresent), and even then prefer orElseThrow for the self documenting error message.
Mutating a captured variable inside a lambda.

If you find yourself reaching for a mutable accumulator in a lambda, that is a signal to use reduce, collect, or one of the primitive stream aggregation methods.
Using peek for production logic.

peek is for debugging. Because streams are lazy and the JVM may optimize away intermediate operations, peek is not guaranteed to fire for every element in all configurations. Never put logic in peek that must run.
Reusing a stream.

Assign inside the terminal call, or rebuild the pipeline. Streams are single pass by design.
Using parallel streams without measurement.

is not always faster. Parallel streams split work using the common ForkJoinPool. For small lists, the overhead of splitting, scheduling, and merging dominates. Parallel streams pay off for CPU bound work on large datasets where each element takes non trivial compute. Measure before switching. When in doubt, use a sequential stream.
Checked exceptions in lambdas.

The functional interfaces in java.util.function declare no checked exceptions. If your lambda calls a method that throws a checked exception, you must either catch it inside the lambda (ugly), wrap the exception in a runtime exception (sometimes right), or, most often, reach for a plain loop.

This is not wrong, but if every step in the pipeline looks like this, the loop version is cleaner.
Confusing map and flatMap.

map transforms each element one to one. flatMap transforms each element into a stream of zero or more elements and flattens one level.
Forgetting that sorted is stateful and requires full traversal.

sorted must see all elements before it can emit the first one. It breaks the otherwise lazy, element at a time flow. Put it as late as possible in the pipeline (usually just before the terminal), and never put it before filter if you can help it, filter first to shrink the data, then sort.
Collectors.toMap with duplicate keys throws by default.

Always think about what happens when the key is not unique.

Terms Used.

Lambda expression, An anonymous function value written as. Satisfies a functional interface at the call site.

Functional interface, An interface with exactly one abstract method. The type that a lambda or method reference satisfies. Annotate with to get compiler enforcement.

SAM (Single Abstract Method), The defining characteristic of a functional interface. Any interface with one abstract method is a valid lambda target.

Method reference, Shorthand for a lambda that does nothing but call a named method. Written as or.

Effectively final, A local variable that is assigned exactly once and never changed. Lambdas may only capture effectively final locals.

java.util.function, The standard package of functional interfaces: Function, Predicate, Consumer, Supplier, BiFunction, UnaryOperator, BinaryOperator, and their primitive specializations.

Stream, A lazily evaluated sequence of elements supporting aggregate operations. Not a data structure, describes a pipeline of work.

Source, Where a stream's elements originate: a collection, an array, a file, a generator, etc.

Intermediate operation, A stream operation that returns another stream and is evaluated lazily. Examples: filter, map, flatMap, sorted, distinct, limit, skip.

Terminal operation, A stream operation that triggers evaluation and produces a result or side effect. Examples: collect, forEach, reduce, count, min, max, findFirst, anyMatch.

Laziness, The property that intermediate operations do not execute until a terminal operation is called, enabling the JVM to fuse loops and short circuit.

Collector, An object that describes how to fold stream elements into a mutable result container. Created via the Collectors factory.

Collectors.groupingBy, A collector that partitions elements into a by a classifier function, optionally with a downstream collector.

Downstream collector, A secondary collector applied to the values within each group produced by groupingBy. Enables nested aggregation., A container that either holds a value or is empty, forcing callers to handle the absent case explicitly rather than receiving null.

flatMap, The stream (and Optional) operation that maps each element to a stream of results and flattens one level, collapsing nested streams into a single stream.

invokedynamic, A JVM bytecode instruction used to bootstrap lambda implementations at runtime, enabling efficient and flexible dispatch without anonymous class overhead.

parallelStream, A stream that splits work across the common ForkJoinPool. Only appropriate for CPU bound work on large datasets; measure before using.

Going Deeper.

Collectors in depth. The standard Collectors factory has more than a dozen collectors. Study teeing (introduced in a recent Java version), mapping, collectingAndThen, and toUnmodifiableMap. Each one composes cleanly with groupingBy.

Primitive streams. IntStream, LongStream, and DoubleStream avoid boxing overhead. mapToInt, mapToLong, mapToDouble, and their reverse (boxed, mapToObj) are how you cross between object and primitive streams. IntStream.range and IntStream.rangeClosed replace in functional contexts.

Custom collectors. Implement the interface directly when none of the standard collectors fit. You provide a supplier (creates the accumulation container), an accumulator (folds one element in), a combiner (merges two containers for parallel streams), and a finisher (transforms the container into the result).

Stream.generate and Stream.iterate. These create infinite streams. is an infinite counter; makes it finite. Combined with takeWhile (added in a recent Java version), you can express generator patterns declaratively.

Spliterator. The low level abstraction under streams. Understanding Spliterator explains how parallel streams split work and how to write a custom stream source. You won't write one often, but knowing it exists helps when debugging parallel stream behavior.

Bridge to L06. The next rung, records, sealed types, and pattern matching, will give you domain types so clean and data model precise that stream pipelines over them become even more expressive. When your data model is a sealed hierarchy of records, a groupingBy classifier becomes a type switch: exhaustive, compiler checked, and impossible to forget a case on.

Verify all API details (collector names, method signatures, primitive stream behavior) against the current JDK documentation for your target Java version, the standard library has grown meaningfully across recent releases.


Part 10. Modern Java Records Sealed Types Pattern Matching.

Modern Java: Records, Sealed Types, and Pattern Matching.
The compiler as your co author: model your domain as closed, typed, exhaustive, and let the compiler prove you handled every case.

Tier: Intermediate Lesson handle: Model a closed domain as a sealed interface with record implementations, then write an exhaustive switch expression with pattern matching that the compiler itself verifies is complete.

Intuition.

Imagine you are designing a vending machine that can dispense exactly four things: a drink, a snack, a combo, or nothing (sold out). There is no fifth option. The machine does not accept mystery inputs. If someone writes the code to handle what the machine returns, they must handle all four possibilities, not three, not "three plus a catch all default" that silently swallows future bugs.

Before modern Java, expressing this guarantee was painful. You would reach for an abstract class hierarchy, write a half dozen boilerplate methods (equals, hashCode, toString, constructors), and then, in the switch that consumed the hierarchy, you would be forced to add a default branch even when you had genuinely covered every case. The compiler could not tell. It just knew there was a class hierarchy, open to the world, and it could not assume someone hadn't subclassed VendingResult in another package.

Modern Java gives you three interlocking features that together solve this:
Records, declare a transparent data carrier in one line; the compiler generates the constructor, accessors, equals, hashCode, and toString for free.
Sealed types, declare a type hierarchy that is closed: here are the permitted subtypes, no others, ever. The compiler now knows every case.
Pattern matching in switch, consume a sealed hierarchy with a switch expression that matches on type, deconstructs fields, and is statically verified exhaustive when you cover every permitted subtype.

Together they give Java something close to algebraic data types: the sum type (sealed = "one of these shapes") and the product type (record = "this shape has these fields"). This is the same idea Haskell calls ADTs, Rust calls enums, and Kotlin calls sealed classes. It is now idiomatic Java.

The payoff: when you add a new permitted subtype to your sealed hierarchy, every exhaustive switch in the entire codebase turns into a compile error until you handle the new case. The compiler enforces completeness. No runtime surprises.

What's actually happening.

Records.

A record declaration is syntactic sugar, but it is sugar with precise semantics the language specification enforces:

The compiler emits:
A final class that.
A canonical constructor that sets the fields.
Accessor methods x and y (not getX).
equals that compares all components structurally.
hashCode consistent with equals.
toString that prints.

Because records are final by default (they cannot be subclassed), they are perfect building blocks for a sealed hierarchy's leaves.

You can add methods to a record. You cannot add instance fields beyond the declared components. You can add a compact canonical constructor (validation without re declaring the parameter list) or override the canonical constructor. You cannot make a record mutable (the components are implicitly ).

Sealed types.

The sealed modifier on a class or interface requires you to list every permitted direct subtype in the same compilation unit (same file, or same package in some configurations, verify current JDK rules):

Every listed type must either be final, sealed (to continue the closed hierarchy), or (to deliberately re open that branch). This gives you three choices at each node:

If you want a record as a permitted subtype, records are implicitly final, so they satisfy the final requirement automatically.

permits closes the hierarchy at compile time, no fourth implementer can exist anywhere in the codebase.

That is a complete, closed type hierarchy in four lines. In pre records Java this would have been fifty lines of boilerplate.

Switch expressions and exhaustiveness.

Java has had switch statements for decades. Modern Java adds switch expressions, a switch that produces a value, and arrow case syntax that eliminates fall through:

When you switch on a sealed type and cover every permitted subtype with a type pattern, the compiler knows the switch is exhaustive and does not require a default branch:

This is the key guarantee: if you later add Hexagon to the permitted list, every exhaustive switch that does not cover Hexagon becomes a compile error. Your IDE and CI catch it before runtime.

Pattern matching for instanceof.

Before this feature, you wrote:

With pattern matching for instanceof, the cast and binding are folded into the test:

The binding variable s is only in scope where the compiler can prove the pattern matched. This is "flow typed" binding, the scope is shaped by control flow.

Record deconstruction patterns.

When the switch target is a record, you can deconstruct its components directly in the pattern:

This pulls the component values out of the record without you having to call the accessor methods. The names are local to the branch; they do not need to match the component names.

Guarded patterns.

A when clause (the "guard") adds a boolean condition to a pattern arm:

Arms are tested top to bottom. A more specific guarded arm must come before the unguarded catch all arm for the same type (the compiler will warn or error if the order is wrong).

var for local type inference.

var infers the type of a local variable from its initializer. It is not dynamic typing, the type is fixed at compile time, you just don't have to write it when the compiler can see it:

Use var when the type is obvious from context (the right hand side says exactly what it is) and when it reduces noise without losing clarity. Do not use it when the inferred type would be surprising or when the variable type is the thing a reader needs to understand.

Text blocks.

Text blocks are multi line string literals delimited by. The compiler strips common leading whitespace and handles line endings:

The content starts after the newline following the opening. The closing determines the indentation baseline: content is stripped of as many leading spaces as the closing delimiter has. Text blocks are useful for embedded JSON, SQL, HTML, or multi line error messages in tests.

The workflow (copy this).

Goal: build a sealed expression tree domain and an exhaustive evaluator that the compiler verifies is complete.
Sketch the closed domain. Write down every variant. Ask: "Is this list finite and under my control?" If yes, a sealed hierarchy is appropriate. For this lesson: a simple arithmetic expression tree with Num (a literal), Add, Mul, and Neg.
Declare the sealed interface. Write listing exactly the variants you identified.
Implement each variant as a record. Each record holds the fields that variant needs (a Num holds a double; an Add holds two Expr children).
Compile at this point. Verify the sealed hierarchy compiles before writing the switch.
Write an exhaustive switch expression. Cover every permitted subtype. Leave out default. If the compiler accepts it, you are exhaustive.
Try adding a new variant (e.g., Sub). Observe the compile error on your switch. Add the missing arm. Appreciate the guarantee.
Add a guarded arm to demonstrate when (e.g., special case a Mul where one factor is ).
Try var and text blocks. Use var for at least one local and a text block for the test output display.
Write at least three unit tests covering evaluation of nested expressions.

Produce the artifact.

Here is a complete, runnable worked example. Study the structure, then produce your own domain (the instructions after the code block describe what to build).

The sealed hierarchy.

The exhaustive evaluator.

A pretty printer (same pattern, different output).

A main that ties it together with a text block.

Expected output:

Unit tests.

Your task.

Build a different closed domain, do not just copy the expression tree. Good choices:
An HTTP response type: where each record carries the relevant payload (body string, error code, message).
A payment event type: where each record carries amount, timestamp, reference.
A shape type as used in the intuition section: Circle, Rectangle, Triangle.

For your chosen domain:
Declare the sealed interface and all record implementations.
Write at least two exhaustive switch expressions that consume the hierarchy, one that computes a value (like eval), one that formats a string (like print).
Include at least one guarded when arm.
Use var in at least two local variable declarations.
Use a text block for the final output display.
Write four unit tests.

Verify: remove one arm from your switch. The code must fail to compile. Restore it. Add a new permitted subtype. Every switch must fail to compile until you add the missing arm.

Pitfalls.

Pitfall 1: Forgetting permits exhausts the compile time check, default defeats it.

If you add a default arm to a switch over a sealed type, the compiler no longer requires you to cover every variant. A future addition to the sealed hierarchy will silently fall through to default at runtime instead of failing at compile time. This is the most common mistake.

Fix: Omit default from switches over sealed types. If you genuinely need a fallback (e.g., you are switching on a branch), acknowledge it explicitly in a comment so a future reader knows it is intentional.

Pitfall 2: Arm ordering with guarded patterns.

Guarded arms  must appear before unguarded arms for the same type. If the unguarded arm appears first, it matches every Foo and the guarded arm is unreachable, the compiler will warn or error.

Pitfall 3: Mutating a record via reflection.

Records look immutable, and their components are, but Java reflection can bypass access controls. Do not rely on a record being truly immutable in adversarial contexts; for normal application code, treat them as immutable and enjoy the simplicity.

Pitfall 4: Using var where it harms clarity.

var is a tool for reducing clutter when the type is obvious. It is not a shorthand for "I do not want to think about types." Avoid it when the inferred type is an interface (the reader cannot see which implementation), when the initializer is a method call with a non obvious return type, or when you are declaring a field (fields cannot use var, it is local variable only).

Pitfall 5: Nesting sealed hierarchies and forgetting inner permits.

If a permitted subtype is itself sealed, it must list its own permits. A sealed class that lists no permits is a compile error. Think of sealed hierarchies as trees: every interior node must be explicitly labeled.

Pitfall 6: Text block indentation surprises.

The indentation of the closing determines how much leading whitespace is stripped from the content. If the closing is at column 0, no whitespace is stripped. If it is indented 8 spaces, 8 spaces are stripped from every line. Align the closing with the content to get predictable output.

Pitfall 7: Record components vs. fields.

Records have components (declared in the header) and no other instance fields. If you try to add an instance field:

The fix is to use a static field (shared across all instances, fine for caches) or to rethink whether this data really belongs in the record. If you need mutable state, a record is the wrong tool, use a regular class.

Pitfall 8: Confusing switch expressions and switch statements.

Switch expressions produce a value and must be exhaustive (the compiler enforces it). Switch statements do not produce a value and do not need to be exhaustive (but that also means they offer no exhaustiveness guarantee). Prefer switch expressions when you want the compiler's help. Use switch statements only when you deliberately want fall through behavior or when you are executing side effects and do not need a value, and even then, prefer arrow cases to avoid accidental fall through.

Terms used.

Record, A final class declared with a compact syntax that defines a set of named, typed components. The compiler automatically generates the canonical constructor, accessor methods, equals, hashCode, and toString based on those components. Records are intended for transparent data carriers.

Component (of a record), One of the declared fields in the record header. Each component gets a field and a public accessor method of the same name. has two components: x and y.

Canonical constructor, The constructor generated (or declared) that takes exactly the record's components as parameters, in order. You can override it or write a compact form (omitting the parameter list) to add validation.

Sealed type, A class or interface that restricts which other types may directly extend or implement it. The permitted subtypes are listed in the permits clause. This closes the type hierarchy to the compiler's knowledge.

permits clause, The part of a sealed declaration that lists allowed direct subtypes., A modifier applied to a permitted subtype to re open that branch to arbitrary further extension, opting that subtree out of the closed hierarchy guarantee.

Pattern matching, A language feature that tests whether a value fits a shape (a type, a structure, a condition), and if so, binds sub parts to named variables in scope.

Type pattern, The simplest pattern: matches any value that is a Circle and binds it to c.

Record deconstruction pattern, A pattern that matches a record type and simultaneously extracts its components: matches a Circle and binds its radius component to r.

Guarded pattern, A pattern with an additional boolean condition. Both the type match and the condition must be true for the arm to match.

Switch expression, A switch that produces a value. Uses arrow cases  or traditional colon cases with yield. Must be exhaustive when the compiler can verify it (sealed types, enums).

Arrow case, A syntax in a switch that does not fall through and does not require break.

yield, The keyword used inside a block arm of a switch expression to produce the expression's value. Analogous to return but for switch expressions only.

Exhaustiveness, The property of a switch that every possible input value is handled by some arm. When switching on a sealed type and covering all permitted subtypes, the compiler verifies exhaustiveness and you can omit default.

var, A reserved type name for local type inference. The compiler infers the concrete type from the initializer. Applies only to local variables (including for loop variables and lambda parameters in some positions). The variable is still statically typed, var is not Object or dynamic.

Text block, A multi line string literal delimited by. The compiler normalizes line endings and strips common leading whitespace based on the indentation of the closing delimiter.

Algebraic data type (ADT), A type theory concept: a "sum type" is a type that is exactly one of a fixed set of variants (modeled in Java by sealed); a "product type" is a type whose values are tuples of component values (modeled by record). Modern Java allows composing these to represent closed, typed domains.

Sum type, A type whose values are exactly one of a finite set of named shapes. is a sum type: every Expr is exactly one of those four.

Product type, A type whose values are a fixed collection of named, typed fields. is a product type: every Add is exactly one left and one right.

Going deeper.

Extend the expression tree.

Add a Div variant and observe every switch fail to compile. Add a Sub variant. Notice that adding variants is additive, each switch must grow but nothing existing breaks silently. Now try making Mul non sealed and see what the compiler says about exhaustiveness.

Nested sealed hierarchies.

Real domains often need interior nodes. Try modeling an API response where the top level is and Failure is itself. The switch can nest: at the top level (Java collapses across the hierarchy for pattern purposes, verify this behavior against current JDK documentation).

Pattern matching depth.

Deconstruction patterns can nest: matches an Add whose both children are literals and binds their values directly. This keeps the switch arms flat even for deeply structured data.

When records are wrong.

Records are for data. If your type needs complex invariants (components that are valid only in combination with each other), mutable state, or inheritance from a non record class, a regular class is still the right tool. Records shine for DTOs, value objects, and the leaves of a sealed hierarchy, they are not a universal replacement for classes.

The next rung: Concurrency.

You now know how to model data correctly and how the compiler proves structural completeness. Rung 7 shifts focus from data modeling to execution: how Java runs work in parallel, how threads coordinate without corrupting shared state, and how CompletableFuture and executors let you compose async results into the fan out/fan in pattern that dominates real concurrent code. The sealed and records toolkit from this rung will appear there too, a is a natural way to model partial failure in a concurrent fan out.


Part 11. Concurrency Threads Executors And Futures.

Concurrency: Threads, Executors, and Futures.
Parallel without panic: run independent work simultaneously, compose the results, and shut everything down cleanly, without corrupting state or leaking threads.

Tier: Advanced Lesson handle: Build a fan out/fan in task runner that composes async results with CompletableFuture, survives partial failure and timeouts, and shuts the pool down cleanly.

Intuition.

Imagine a restaurant kitchen. One cook doing everything, chopping, boiling, grilling, plating, is the single threaded model. It works for low volume. Under load it falls apart: the grill sits idle while the cook chops, and the customer waits for every step to finish before the next one begins.

The real kitchen has a brigade: a prep cook, a grill cook, a saucier, an expediter. Each does their own work in parallel. The expediter (your main thread) fans the orders out, waits for each station to signal "ready," and assembles the plate from the pieces. If the grill cook drops a steak, the expediter doesn't pretend it didn't happen, they flag the plate, handle the error, and keep the rest of the kitchen moving.

That is the fan out/fan in pattern. It is the everyday shape of real concurrent code:
Decompose work into independent tasks.
Submit them all to a pool, not one by one with raw threads.
Compose the results as they arrive.
Handle failures in individual branches without killing the others.
Shut the pool down when you are done.

Fan out submits every task before blocking on any result; fan in waits for all of them and handles each failure locally so one bad task can't sink the rest.

Everything in this lesson serves that shape. Threads are the cooks. The ExecutorService is the brigade model. Future and CompletableFuture are the expediter's ticket system. The java.util.concurrent toolkit is the kitchen equipment that makes coordination safe. Virtual threads (Project Loom) are the staffing model that eliminates the cost constraint that made all of this complicated in the first place.

What's actually happening.

Threads and their cost.

A Java Thread wraps an OS thread. Creating one involves a system call, allocating a stack (typically one megabyte by default, verify against your JDK version), and scheduling overhead. Under modest concurrency this is fine. Under high concurrency, thousands of simultaneous I/O bound tasks, you run out of OS threads long before you run out of CPU. That is the cost that shaped the whole history of Java concurrency.

start schedules the thread; join blocks until it completes. This is the primitive. Everything else is built on top of it.

The Executor model.

Executor separates submitting work from running work. You hand a Runnable to an Executor; it decides which thread runs it and when. The canonical implementation is ExecutorService, which adds lifecycle control (shutdown, awaitTermination) and the ability to submit Callable tasks that return values.

Executors is a factory for common pool shapes:

The right choice depends on your work profile. Fixed pools prevent unbounded thread growth. Cached pools prevent unbounded queue growth. Neither is universally correct.

Runnable vs Callable vs Future.

Runnable has no return value and cannot throw checked exceptions. returns a value and can throw. When you submit a Callable, you get back a, a handle to a computation that may not have finished yet.

has two important overloads:
get, blocks indefinitely (dangerous in practice)., throws TimeoutException if the task does not finish in time. Always prefer this.

Future can also tell you whether the task is done (isDone), and you can cancel it ( attempts to interrupt the thread running it).

CompletableFuture: async composition.

Future is limited: you can only block and wait. You cannot say "when this finishes, do that." fixes this. It is both a Future and a promise you can complete manually, and it provides a rich API for chaining, combining, and transforming results without blocking.

Key combinators:

Without an explicit executor, CompletableFuture uses the common ForkJoinPool. In server applications, pass your own executor explicitly so you control the thread budget and can shut it down cleanly.

The java.util.concurrent toolkit.

Beyond executors and futures, java.util.concurrent (j.u.c) provides:

Concurrent collections, thread safe data structures that do not require external locking, fine grained striped locking; much faster than Collections.synchronizedMap under contention., reads are lock free; writes copy the array. Good for read heavy, rarely written lists.
(e.g. LinkedBlockingQueue, ArrayBlockingQueue), producer/consumer hand off with optional bounded capacity.

Locks, more expressive than synchronized:
ReentrantLock, tryLock with timeout, interruptible lock acquisition, fairness option.
ReadWriteLock / ReentrantReadWriteLock, multiple concurrent readers, exclusive writer.
StampedLock, adds optimistic reads (check a stamp rather than acquiring the lock at all).

Atomics, lock free single variable updates via compare and set (CAS):
AtomicInteger, AtomicLong, AtomicReference, the workhorses.
LongAdder, high throughput counter under heavy contention (better than AtomicLong when many threads increment simultaneously).

Coordination utilities, synchronize multiple threads without shared mutable state, let threads wait until n events have occurred. One shot; cannot be reset., let n threads rendezvous at a point, then all proceed. Reusable., limit concurrent access to a resource to at most n threads.
Phaser, flexible multi phase barrier; can be registered/deregistered dynamically.

Virtual threads and structured concurrency.

Java 21 made virtual threads (Project Loom) a permanent feature. A virtual thread is an extremely lightweight thread managed by the JVM rather than the OS. You can create hundreds of thousands of them, the JVM multiplexes them onto a small pool of carrier (OS) threads automatically.

Virtual threads change the calculus: the reason to avoid blocking calls (because they tie up an expensive OS thread) largely disappears. You can write plain blocking code, JDBC queries, HTTP calls, and get concurrency "for free" from the JVM's scheduling.

Structured concurrency (StructuredTaskScope, still in preview as of recent LTS releases, verify current status before using in production) builds on virtual threads to make the fan out/fan in pattern explicit and safe: if one subtask fails, the scope cancels the others; the scope cannot exit until all subtasks are done. It eliminates the class of bugs where a task outlives the code that started it.

Failure modes of shared mutable state.

Before the toolkit, a brief catalogue of what goes wrong without it:

Race condition, two threads read modify write the same variable without synchronization. The interleaving that loses an update is usually rare in testing and common under load.

Visibility failure, one thread writes a value; another thread's CPU cache holds a stale copy and never sees the write. This is not hypothetical: the JVM and hardware are permitted to reorder and cache unless you provide synchronization. (The memory model is the subject of L08; for now, know that j.u.c classes handle visibility for you.)

Deadlock, thread A holds lock 1 and waits for lock 2; thread B holds lock 2 and waits for lock 1. Both wait forever.

Thread leak, tasks submitted to an executor that is never shut down, or threads started that are never joined. The JVM cannot exit until all non daemon threads finish.

Starvation, a thread that never gets scheduled because others always hold the lock or the CPU.

The toolkit solves most of these structurally. Use it; do not roll your own locking unless you have a very specific reason.

The workflow (copy this).
Identify independent work. Ask: "Which of my subtasks do not depend on each other's results?" Those are candidates for parallelism. Tasks with dependencies must be chained, not parallelized.
Choose a thread model.
CPU bound tasks: fixed pool sized to (or slightly above).
I/O bound tasks: virtual thread per task executor (Java 21+) or a larger fixed pool on older versions.
If you are on a pre 21 JVM and need thousands of concurrent I/O tasks: consider reactive libraries (not covered here) or reconsider whether you need that scale.
Create the executor explicitly, not via a static global. Pass it into the code that needs it. This makes it easy to shut down and easy to test with a single threaded executor.
Submit tasks as. Collect the futures in a list immediately, do not block inside the submission loop.
Fan in with. Then extract results from each individual future. Handle exceptionally or handle per future if you want partial results; otherwise one failure propagates through allOf.
Apply timeouts per task with orTimeout or on the aggregate. Never call bare get in production code.
Shut down the executor in a finally block or a try with resources pattern. Call shutdown first (no new tasks), then awaitTermination with a reasonable timeout, then shutdownNow (interrupt running tasks) if it still has not drained. Log whether it drained cleanly.
Test with failure injection. Make one of your tasks throw. Verify the others complete and the executor shuts down.

Produce the artifact.

The handle for this lesson is a ConcurrentTaskRunner that fans out a list of independent string fetching tasks, composes the results, handles partial failure, applies a per task timeout, and shuts down cleanly. Build this in full; understand every line.

Expected output (elapsed time will be around 2,000 ms, bounded by the timeout, not the 3,000 ms task):

Exercises to deepen the handle.

Exercise 1, Virtual threads. If you are on Java 21+, replace the fixed pool with. Submit ten thousand tasks that each sleep 50 ms. Observe that it completes in roughly 50 ms rather than in batches. Notice that orTimeout and handle work identically, the API does not change, only the thread model underneath.

Exercise 2, Structured concurrency (preview). Rewrite runAll using StructuredTaskScope.ShutdownOnFailure. Observe how the scope automatically cancels remaining tasks when one fails, rather than letting you absorb failures manually.

Exercise 3, Bounded concurrency with a semaphore. Suppose your tasks call a rate limited external API (max 3 concurrent calls). Add a and acquire it inside the supplyAsync lambda, releasing it in a finally block. Verify with logging that no more than 3 tasks run simultaneously.

Exercise 4, Concurrent accumulation. Instead of returning, accumulate results into a keyed by task name. Notice that you do not need external locking because ConcurrentHashMap.put is thread safe. Compare with a plain HashMap and note why that would be a data race.

Exercise 5, Shutdown under load. Call (zero second wait) while tasks are still running. Observe shutdownNow being called, tasks receiving InterruptedException, and the abandoned task count being nonzero. This is the failure mode you must handle in any long running service.

Pitfalls.

Pitfall 1: Calling get without a timeout.

A hanging task will hang your thread. In a server, that means all request handling threads eventually pile up waiting, and the service stops responding. Always pass a timeout. is cleaner than a manual get with timeout because it propagates the timeout as an exceptional completion through the chain.

Pitfall 2: Forgetting to shut down the executor.

Non daemon threads prevent JVM exit. Your main method returns but the process keeps running. Always shut down the pool, even in test code. A common safe pattern:

Java 19+ introduced ExecutorService extending AutoCloseable, so works directly on newer JDK versions, verify this against your target version.

Pitfall 3: Submitting tasks one at a time and blocking immediately.

The wrong version is purely sequential, you get no parallelism at all.

Pitfall 4: Swallowing InterruptedException.

Thread pools use interruption as the signal for shutdownNow. If your tasks swallow InterruptedException, they will not stop when asked, and your pool will not drain.

Pitfall 5: Using the common ForkJoinPool for blocking tasks.

The common ForkJoinPool is shared across the JVM (including parallel streams). Blocking tasks in it starve other users. Always pass an explicit executor for I/O bound or blocking work. Reserve the common pool for CPU bound, non blocking tasks.

Pitfall 6: Sharing mutable state between tasks without synchronization.

The canonical pattern is to return values from tasks (via Callable/Future/CompletableFuture) and aggregate them in the calling thread after joining. That avoids shared mutable state entirely.

Pitfall 7: Creating a new executor per request.

Thread pools are expensive to create and must be explicitly shut down. Create them once at application startup (or injected as a dependency) and reuse them for the lifetime of the application.

Pitfall 8: CompletableFuture.allOf with no timeout on the aggregate.

Even if you timeout individual tasks, the allOf join has no deadline:

In the artifact above, per task handle ensures no future stays incomplete; the allOf will always complete. If you remove the handle, you need an aggregate timeout or you risk blocking forever.

Terms used.

Thread, A unit of execution with its own stack, sharing heap memory with other threads in the same JVM process. In standard Java, one to one with an OS thread.

Virtual thread, A JVM managed lightweight thread (Project Loom, Java 21+) that does not map one to one with an OS thread. Enables blocking code at massive scale.

ExecutorService, An abstraction that decouples task submission from thread management. Manages a pool of threads and a queue of pending tasks.

Runnable, A functional interface for a task with no return value and no checked exception.

Callable, A functional interface for a task that returns a value and may throw a checked exception.

Future, A handle to an async computation. Provides get to block for the result, cancel to attempt cancellation, and isDone to poll.

CompletableFuture, A Future that can be completed manually and supports a rich combinator API for chaining, combining, and error handling async computations without blocking.

Fan out/fan in, A concurrency pattern: submit N independent tasks simultaneously (fan out), then wait for all and combine their results (fan in).

Thread pool, A fixed set of reusable threads that pick up tasks from a queue. Avoids the cost of creating and destroying threads per task.

Daemon thread, A thread that does not prevent JVM exit. Non daemon threads do.

Race condition, A bug where program behavior depends on the unpredictable interleaving of concurrent operations on shared mutable state.

ConcurrentHashMap, A thread safe hash map with fine grained internal locking, allowing concurrent reads and segmented writes without a global lock.

BlockingQueue, A thread safe queue where producers block when the queue is full and consumers block when it is empty. The backbone of producer/consumer designs.

AtomicInteger / AtomicLong, Lock free single variable wrappers that use CPU level compare and set (CAS) operations for thread safe updates.

CountDownLatch, A one shot synchronization aid: threads call await and block until another thread has called countDown n times.

Semaphore, A synchronization aid that limits concurrent access to a resource to at most n threads.

InterruptedException, The checked exception thrown when a thread is interrupted while blocked. Must never be silently swallowed in thread pool code.

shutdown / shutdownNow, shutdown stops accepting new tasks but lets current tasks finish. shutdownNow attempts to interrupt running tasks and returns the list of tasks that never started.

awaitTermination, Blocks the calling thread until the pool has drained, or a timeout expires, or the thread is interrupted.

Structured concurrency, A programming model (preview in recent Java) where subtasks are scoped to a lexical block; the scope cannot exit until all its tasks are done, and failure in one cancels the rest.

orTimeout / completeOnTimeout, CompletableFuture methods (Java 9+) that attach a deadline to an async computation: orTimeout completes exceptionally on deadline; completeOnTimeout substitutes a default value.

ForkJoinPool.commonPool, The default executor for CompletableFuture.supplyAsync (no executor argument) and parallel streams. Shared across the JVM; not suitable for blocking tasks.

Going deeper.

This lesson taught you to use concurrency correctly, pick the right executor, compose futures, handle failures, shut down cleanly. What it did not teach is why any of this is correct at the memory level.

The next rung (L08, The Java Memory Model and Correct Concurrency) answers that question rigorously. You will learn what "happens before" means and why it is the only guarantee you get about visibility between threads. You will diagnose a real race condition in happens before terms, understand exactly why synchronized, volatile, and j.u.c classes provide safety (and why naive code does not), and apply the minimal correct fix with a written proof of why it is sufficient. The insight from that rung will change how you read every piece of concurrent code, including the ConcurrentTaskRunner you just built.

Recommended study before L08:
Re read the ConcurrentTaskRunner and ask: "What prevents results from being partially visible to the main thread after?" The answer is in the happens before guarantee of CompletableFuture, you will prove it in L08.
Read the java.util.concurrent package Javadoc introduction, it has a concise statement of the happens before relationships the package guarantees. It is short and precise.
Experiment with vs a plain in a shared counter scenario and observe the difference in results under contention. That experiment will motivate L08 more than any explanation.


Part 12. The Java Memory Model And Correct Concurrency.

The Java Memory Model and Correct Concurrency.
Principled reasoning over trial and error: understand exactly why a concurrent program is broken, then apply the minimal fix that the memory model actually guarantees.

Tier: Advanced Lesson handle: Take a deliberately racy class, diagnose the specific visibility or atomicity bug under the memory model, fix it with the minimal correct tool (immutability, volatile, a lock, or an atomic), and explain in happens before terms why the fix is sound.

Intuition.

Imagine two engineers working on the same whiteboard, but they each have a private scratch pad. When engineer A writes a note on their scratch pad, engineer B cannot see it, B only sees what A explicitly copies onto the shared whiteboard. And even then, there is a question of when A gets around to copying it, and whether B was paying attention at that exact moment.

That is roughly the situation your Java threads are in.

Each CPU core maintains its own caches, L1, L2, sometimes L3, and the values it writes may sit in those caches for an arbitrarily long time before being flushed to main memory. Another core reading the same variable is under no obligation to go to main memory either; it may read from its own cache, which was last populated at some earlier moment. The result: two threads can observe different values for the same field at the same time, and this is not a bug in the hardware. It is by design, because those caches are what make modern CPUs fast.

The Java Memory Model (JMM) is the formal contract that sits on top of this hardware reality. It does not say "threads share memory perfectly." It says: certain program actions create happens before edges, and across those edges, visibility is guaranteed. Everywhere else, it is not. The JMM is defined in the Java Language Specification; verify the current edition for any precise wording.

The practical consequence: a concurrent program is not correct because it "seems to work" under testing. It is correct when you can point to a happens before chain that covers every shared write and every subsequent read.

That is the mindset shift this lesson is about.

What's Actually Happening.

The Memory Model in One Paragraph.

The JMM defines a partial order over program actions (reads, writes, locks, unlocks, volatile accesses, thread start/join). An action A happens before action B means: if A writes a value and B reads the same variable, B is guaranteed to see A's write (or something even later). Without a happens before edge, the read may see any value ever written to that variable, including values from the distant past, or even a value that was never written by any thread, in rare cases of aggressive compiler reordering. The canonical source is Chapter 17 of the Java Language Specification; read it when you are ready for the formal treatment.

The Four Sources of Happens Before Edges.

1. Program order within a single thread.
Within one thread, every action happens before every action that follows it in source order. This is not controversial, it just means single threaded code behaves as you expect.

2. Monitor lock/unlock (intrinsic locks, synchronized).
An unlock of monitor M happens before every subsequent lock of M. "Subsequent" means in wall clock time across threads. This is the guarantee that synchronized actually provides: not mutual exclusion alone, but memory visibility across the unlock/lock pair.

3. Volatile writes and reads.
A write to a volatile variable V happens before every subsequent read of V. "Subsequent" again means in real time. Volatile is not just about preventing compiler caching, it creates a genuine happens before edge that flushes writes and establishes visibility.

4. Thread start, join, and completion.
happens before any action in the started thread. All actions in a thread happen before returns. These edges are what make it safe to publish data to a new thread before calling start, or to read results after join.

Everything else, reading a field that another thread just wrote, without any synchronization, gives you no guarantee at all. The compiler, the JIT, and the CPU are all permitted to reorder, cache, or speculate in ways that break your assumptions.

Visibility vs. Atomicity: Two Distinct Problems.

These are commonly conflated, and confusing them leads to wrong fixes.

Visibility is the question: can thread B see the value thread A wrote? Without synchronization, the answer is: eventually maybe, but not necessarily ever during the program's lifetime.

Atomicity is the question: does a given operation complete as a single, indivisible unit? Even if visibility were perfect, a compound operation like check then act or read modify write can be interleaved with another thread's operations, producing a result that no sequential execution could have produced.

A volatile write/read solves visibility. It does not solve atomicity. The classic mistake:

Two threads calling increment concurrently can both read, both compute, and both write, leaving the counter at instead of. The visibility guarantee means they see each other's writes eventually, but the compound operation is not atomic.

Data Races and Their Consequences.

A data race occurs when two or more threads access the same variable, at least one access is a write, and there is no happens before relationship between the accesses. The JMM says a program with a data race has unspecified behavior for those accesses. Not "undefined behavior" in the C sense, Java gives you stronger base guarantees (no memory corruption, no security boundary violations for primitive types of at most 32 bits), but the values observed can be arbitrary from the perspective of the program's logic.

One specific consequence worth naming: long and double non atomicity. On 32 bit platforms (and historically on some JVMs), a write to a long or double field may not be atomic at the hardware level, it can be split into two 32 bit operations. Another thread may read the high word from one write and the low word from another, seeing a value that was never stored. Declaring such fields volatile restores atomicity. On modern 64 bit JVMs this is rarely observed in practice, but the spec permits it.

volatile: What It Does and Does Not Guarantee.

A volatile field:
Is never cached in a register or thread local store. Every read goes to "main memory" (in the JMM sense), every write goes there too.
Creates a happens before edge: write happens before all subsequent reads.
Prevents the JIT from reordering that access relative to other accesses (more precisely: it acts as a memory barrier).
Does not make compound operations (check then act, read modify write) atomic.
Is appropriate when one thread writes and others only read, or when a flag is set once and read repeatedly.

synchronized: What It Does and Does Not Guarantee.

A synchronized block or method:
Acquires the monitor lock on entry and releases it on exit.
Guarantees mutual exclusion: only one thread holds a given monitor at a time.
Creates a happens before edge across the unlock/lock pair: everything done inside the block before unlock is visible to the next thread that acquires the same lock.
Is heavier than volatile, there is a lock acquisition cost and it serializes threads.
Is appropriate when you need both visibility and atomicity for compound operations.

Immutability and Safe Publication.

An immutable object, all fields final, no mutable state, sidesteps most concurrency problems entirely. The JMM has a special rule for final fields: once an object is fully constructed (the constructor returns normally), any thread that obtains a reference to it is guaranteed to see the correctly initialized values of its final fields, without any other synchronization, provided the reference was not leaked during construction.

This is called safe publication: the act of making an object reference visible to other threads in a way that guarantees they see a fully constructed object.

Safe publication mechanisms include:
Storing the reference in a static field during class initialization (the class loader handles the synchronization).
Storing the reference in a volatile field.
Storing the reference in a field guarded by a lock that the reader also acquires.
Storing the reference in a final field of a properly constructed object.
Using a java.util.concurrent data structure that documents safe publication guarantees (e.g., ConcurrentHashMap, BlockingQueue).

Storing a mutable object reference in a plain non volatile field and reading it from another thread is not safe publication, even if the object itself is never modified after construction.

The java.util.concurrent.atomic Package.

For simple numeric counters and flags, the java.util.concurrent.atomic package provides classes like AtomicInteger, AtomicLong, AtomicBoolean, and AtomicReference. These wrap a single variable and expose compound operations, getAndIncrement, compareAndSet, etc., that are guaranteed atomic and create appropriate happens before edges. They are implemented using CPU level compare and swap instructions, making them typically faster than a full synchronized block for single variable operations.

java.util.concurrent.locks.ReentrantLock.

ReentrantLock is an explicit lock from the java.util.concurrent.locks package. It provides the same mutual exclusion and memory visibility guarantees as synchronized, but with additional capabilities: timed lock attempts, interruptible lock acquisition, and try lock semantics. It requires explicit lock and unlock calls, typically in a try finally block to ensure unlock always happens. For most straightforward cases, synchronized is simpler; ReentrantLock earns its keep when you need the extra capabilities.

The Workflow (Copy This).

When you encounter a concurrency bug, or are asked to review concurrent code, follow this sequence:

Step 1: Identify all shared mutable state.
List every field or variable that is written by one thread and read by another. This is the complete set of things that need to be reasoned about.

Step 2: For each piece of shared state, ask: "Is there a happens before chain from every write to every read?"
Trace the chain: does the writing thread hold a lock that the reading thread subsequently acquires? Is the field volatile? Is there a or that bridges them? If you cannot name the chain, there is no guarantee.

Step 3: Classify the bug as a visibility problem, an atomicity problem, or both.
Visibility only: one thread writes, multiple threads read, but there is no happens before edge. Fix: volatile (if reads are simple) or a lock.
Atomicity only: the operation is compound (check then act, read modify write), but each individual read/write might already be visible. Fix: a lock or an atomic class.
Both: compound operation with no visibility guarantee. Fix: a lock (which provides both), or an atomic class.

Step 4: Apply the minimal correct fix.
Do not reach for synchronized everywhere out of fear. That introduces contention, obscures intent, and can cause deadlocks if misused.
Single write, multiple reads, simple flag or reference: volatile or a final field on an immutable object.
Counter or single variable read modify write: AtomicInteger / AtomicLong.
Compound condition over multiple variables: a lock (either synchronized or ReentrantLock).
Read only after construction: immutability + safe publication.

Step 5: Explain the fix in happens before terms.
Do not consider the fix done until you can say: "Thread A writes X, then releases lock L. Thread B acquires lock L (which happens after A's release), then reads X. The unlock of L happens before the lock of L, so B is guaranteed to see A's write." This is what "principled" means.

Produce the Artifact.

Below is a deliberately racy class, followed by a diagnosis and three progressively correct fixes. Study the diagnosis before looking at the fixes.

The Racy Class.

Usage pattern:

Diagnosis.

Bug 1, Visibility on done:
The writer thread sets. The reader thread reads done in a spin loop. There is no happens before edge between the write and the read. The reader thread may spin forever, never seeing the updated value, the JIT is within its rights to cache done in a register and never reload it.

In happens before terms: there is no synchronization action between the writer's write to done and the reader's read of done. The write does not happen before the read. The behavior is unspecified.

Bug 2, Atomicity on:
is not atomic. It compiles to a read, an increment, and a write. If two threads called increment concurrently (this example only has one writer, so this particular atomicity bug is latent, it would manifest with multiple writers), they could interleave and lose increments.

Bug 3, Visibility on count:
Even with one writer, the reader may not see the final value of count at the point it checks getCount. The writer's writes to count and the reader's read of count have no happens before relationship. The reader could print any value from 0 to 1,000,000.

Fix A: volatile for the flag, synchronized for the counter (single writer case).

This is workable but mixing volatile and synchronized on the same object is easy to get wrong. The lock release inside finish before the volatile write is subtle. Let's improve.

Fix B: Fully synchronized, simple, correct, clear.

Why this is correct in happens before terms:
The writer calls increment, which acquires the monitor, increments count, then releases the monitor.
The reader calls isDone, which acquires the same monitor, reads done, then releases it.
The JMM guarantees: the unlock of a monitor M happens before every subsequent lock of M.
Therefore: the writer's unlock of this (inside finish) happens before the reader's lock of this (inside isDone).
By transitivity of happens before: all writes performed by the writer before its unlock, including the write to done and all previous writes to count, are visible to the reader after it acquires the lock.
When the reader sees isDone return true, it then calls getCount, acquiring the same lock again. At this point, the final write to count (which happened before finish which happened before the unlock that the reader's isDone lock happened after) is also visible.

The chain is complete. This fix is correct.

The happens before edge is the unlock then lock pair on the same monitor, not the synchronized keyword by itself, a different lock object would break the chain.

The cost: every read and write now takes a lock, which serializes threads. For a hot counter, this is measurable overhead.

Fix C: AtomicInteger + volatile, idiomatic for single writer counters.

Why this is correct in happens before terms:
Within the writer thread, all calls happen before the write to done (program order within a thread is a happens before edge).
The write to done (volatile) happens before every subsequent read of done (volatile read rule).
Therefore: all count increments happen before the reader's read of done.
When the reader sees, it reads. Because all increments happened before the volatile write, and the volatile write happened before this read, the reader is guaranteed to see the final count.

The chain: increment calls becomes volatile write to done becomes volatile read of done becomes. Every link is a happens before edge. The chain is complete.

Bonus: The Immutable Version (if mutation is unnecessary).

If the counter's final value is only needed once at the end, and you control the threading:

creates a happens before edge from all actions in the joined thread to the line after join. No volatile, no lock, no atomic needed, because the happens before edge is provided by the join itself. This is clean design: do not share state if you can avoid it.

Pitfalls.

Pitfall 1: "It works in testing, so it's correct.".

Concurrency bugs are timing dependent. Your test might pass a million times and fail on the millionth and first under a different JVM, a different GC, a different JIT optimization level, or a different CPU architecture. Testing can reveal the presence of bugs, never their absence. Correctness requires reasoning, not just testing.

Fix: Reason about happens before chains. If you cannot construct one that covers every write read pair, the code is not correct, regardless of test results.

Pitfall 2: Using volatile to fix an atomicity bug.

The volatile guarantees visibility of each individual read and write, but is three operations. Two threads can both read the same stale value, both increment, and both write back, losing an update.

Fix: Use or wrap in synchronized.

Pitfall 3: Synchronizing on this in some methods but not others.

The lock only helps if both the writer and the reader acquire it. An unsynchronized read bypasses the happens before guarantee entirely.

Fix: Every access to the guarded state, reads and writes both, must acquire the same lock.

Pitfall 4: Synchronizing on different objects.

The unlock of lockA does not happen before the lock of lockB. They are different monitors.

Fix: All accesses to the same shared state must synchronize on the same object.

Pitfall 5: Publishing a mutable object unsafely.

Even if MyData is effectively immutable after construction, the reference data is published without synchronization. The reader may see a non null but partially constructed object (fields not yet written to main memory), or it may see null when the writer has already assigned it.

Fix: Declare data as volatile, or publish it through a synchronized accessor, or use a final field populated at construction time.

Pitfall 6: Double checked locking without volatile.

Without volatile, a thread can observe a non null instance that points to a partially constructed object, because the JIT is allowed to reorder the write to instance before the completion of Singleton's constructor.

Fix: Declare instance as volatile. Or use the initialization on demand holder idiom, which relies on the class loader's guarantee that class initialization is atomic:

The Holder class is initialized the first time getInstance is called, and the JVM guarantees that class initialization is performed with appropriate synchronization. No explicit lock or volatile needed.

Pitfall 7: Thinking final makes everything thread safe.

final on a field guarantees that after the constructor returns, all threads see the correct value of that field without additional synchronization, but only if the object reference is not leaked during construction (this is not passed to another thread before the constructor completes). If you call an overridable method from a constructor, or register this with an event bus inside the constructor, you risk exposing a partially constructed object.

Fix: Never leak this from a constructor. Complete construction before sharing the reference.

Terms Used.

Happens before: A partial order over program actions defined by the JMM. If action A happens before action B, then any write by A is guaranteed visible to B, and A is guaranteed to have completed before B begins with respect to the memory model.

Data race: A situation where two threads access the same variable, at least one access is a write, and there is no happens before relationship between them. Programs with data races have unspecified behavior under the JMM for those accesses.

Visibility: Whether a write performed by one thread can be seen by a read in another thread. Without synchronization, visibility is not guaranteed.

Atomicity: Whether an operation completes as a single, indivisible unit with respect to other threads. volatile does not provide atomicity for compound operations.

Memory barrier (fence): A CPU or compiler directive that prevents reordering of memory operations across the barrier. Volatile accesses and lock operations emit memory barriers.

Monitor: The object level synchronization primitive in Java. Every object has one. acquires obj's monitor.

Intrinsic lock: The implicit lock associated with every Java object, used by synchronized blocks and methods.

Safe publication: The act of making an object reference visible to other threads in a way that guarantees they see a fully constructed object. Requires a happens before edge from the end of the constructor to the reader's first access.

volatile: A field modifier that prevents the JIT and CPU from caching reads/writes and establishes a happens before edge between writes and subsequent reads of that field.

AtomicInteger / AtomicLong / AtomicReference: Classes in java.util.concurrent.atomic that wrap a single value and expose compound operations (get and increment, compare and set) that are both atomic and establish happens before edges.

ReentrantLock: An explicit lock from java.util.concurrent.locks with the same memory semantics as synchronized but additional features (timed lock, try lock, interruptible lock).

Initialization on demand holder idiom: A pattern for lazy singleton initialization that relies on the JVM's guarantee that class initialization is atomic, avoiding the need for explicit synchronization or volatile.

final field guarantee: The JMM guarantee that all threads see the correctly initialized values of an object's final fields after the constructor returns normally, without additional synchronization, provided the object reference was not leaked during construction.

Program order: The total order of actions within a single thread as they appear in source code. Every action in a thread happens before every later action in the same thread.

Going Deeper.

Read the Java Language Specification, Chapter 17, this is the authoritative, formal treatment of the JMM. It is dense, but after this lesson you have all the vocabulary to read it productively. Pay particular attention to the formalization of happens before and the discussion of final fields.

Explore java.util.concurrent, the java.util.concurrent package (often called JUC) provides thread safe collections (ConcurrentHashMap, CopyOnWriteArrayList), synchronizers (CountDownLatch, Semaphore, CyclicBarrier, Phaser), and blocking queues. Each is documented with its memory visibility guarantees. These are the building blocks of correct concurrent programs, and learning their contracts is the practical application of everything in this lesson.

Study StampedLock, introduced to provide optimistic read locking with lower overhead than ReentrantReadWriteLock. Its correctness model is subtle and a good exercise in applying happens before reasoning to a real API.

Investigate lock free algorithms, is the foundation. Lock free stacks, queues, and accumulators built on compare and swap are a deep and rewarding study in reasoning about concurrent correctness without mutual exclusion.

Bridge to the next rung (L09, The JVM: Runtime, Memory, and Garbage Collection): Once your concurrent code is correct, the next question is whether it is fast. The JVM's garbage collector is itself a concurrent system that competes with your application threads for memory bandwidth. Understanding GC pauses, heap regions, and object allocation rates is essential for building concurrent systems that meet latency requirements, and that story starts by opening the box the JMM runs inside.


Part 13. The Jvm Runtime Memory And Garbage Collection.

The JVM: Runtime, Memory, and Garbage Collection.
Open the box: understand why your Java program pauses, leaks, or warms up slowly, then fix it with evidence.

Tier: Expert Lesson handle: Diagnose a memory or pause problem from GC logs and a heap dump; propose a remediation justified by measurement.

Intuition.

Imagine a restaurant kitchen. The dining room is your Java code, it orders dishes, hands plates around, and discards empty ones. The kitchen is the JVM. Customers (your code) never see the kitchen directly, but everything about their experience, how fast food arrives, whether anything goes wrong, whether the kitchen runs out of space, is determined entirely by what happens back there.

When your service spikes to 2 second pauses every few minutes, or memory climbs steadily until an OutOfMemoryError kills the process, the bug is almost never in your business logic. It is in the kitchen: the wrong pot was left on the stove, the dishwasher is running at the wrong time, the pantry is hoarding ingredients that will never be used again.

This lesson opens the kitchen door. By the end you will be able to:
Describe the JVM's major runtime data areas and what lives in each.
Explain why GC pauses happen and roughly how long different collectors tolerate them.
Read GC logs and a heap dump to identify a real problem.
Propose a fix, collector choice, heap sizing, or code change, and explain why that fix addresses the root cause.

The mental model to carry through the whole lesson: the JVM knows nothing about your intent; it only knows about reachability. If an object is reachable from a live root, it stays. If it is not, it is garbage. Every GC pause, every leak, and every tuning decision is ultimately a consequence of that single rule.

What's Actually Happening.

JVM Architecture in One Map.

The JVM is a process. When you run, the OS launches a JVM process that contains:

Class Loading happens in three phases: loading (reading the file), linking (verification, preparation, resolution), and initialization (running ). Classes are loaded lazily, your 2,000 class application does not load everything at startup. This explains some of the warmup behavior you observe in production.

The Heap is where every object you new lands. It is the territory GC manages. Everything else is either stack allocated (primitives, references living in a stack frame) or off heap (Metaspace, direct ByteBuffers, JVM internals).

Metaspace (the successor to PermGen, removed in Java 8) holds class metadata, the structural description of each class, its methods, constant pool, and annotations. It is not on the heap; it lives in native memory. When you leak class loaders (common with hot deploy in application servers), Metaspace grows unboundedly and eventually causes a native OutOfMemoryError.

Thread Stacks hold stack frames. Each frame holds local variables and operand stack slots for the currently executing method. Stack frames are popped on method return, there is no GC involved. A StackOverflowError means you exhausted a thread's stack, usually from runaway recursion.

The PC (Program Counter) Register tracks which bytecode instruction the thread is executing. It flips between JVM bytecode addresses (when interpreting) and native addresses (when in JIT compiled code).

Object Layout and the Heap Divided.

On a typical 64 bit HotSpot JVM, every object begins with a mark word (stores identity hash code, lock state, and GC age) and a class pointer (points into Metaspace). Together these form the object header, usually 12 or 16 bytes before you reach your own fields. An object with a single int field may consume 16 bytes; an Integer wrapping that same value costs far more than the primitive. This is why primitive arrays outperform boxed collections for large number sets.

Compressed Oops (ordinary object pointers) is an optimization the JVM enables by default for heaps below a certain size threshold (verify current JDK docs for the exact limit). It encodes 64 bit heap addresses in 32 bit slots, cutting memory use significantly. If your heap grows above the threshold, the JVM disables compressed oops and reference sizes double, a sudden jump in memory use that surprises many teams.

The heap is partitioned. The exact layout differs by collector, but the generational collectors (historically the dominant family) divide it into:
Young generation (Eden + Survivor spaces S0 and S1): short lived objects live here. Minor GCs collect it. Survivors are copied between S0 and S1 on each collection; objects that survive enough minor GCs are promoted to old gen.
Old generation (Tenured space): long lived objects. Major/full GCs reclaim it. These are the pauses you care about.

An object is in exactly one region at a time; every arrow out of a live state is a GC pass that either copies it forward or reclaims it.

The generational hypothesis is the empirical observation that most objects die young. If that holds for your workload, the collector spends most time in cheap, fast minor GCs, and major GCs are rare.

JIT Compilation and Warmup.

The JVM does not compile your entire program before running it. It interprets bytecode first, then profiles execution, then compiles hot paths. HotSpot has two JIT compilers:
C1 (client compiler): fast compilation, modest optimization. Good for startup.
C2 (server compiler): aggressive optimization, inlining, loop unrolling, escape analysis, lock elision. Slower to compile, but generates much faster code. Most server apps settle into C2 compiled steady state.

Tiered compilation (the default since Java 8) runs C1 first for quick gains, then re compiles hot methods with C2. A method becomes "hot" after a configurable number of invocations (check current JDK docs for default thresholds, they have changed across releases).

Escape analysis is why you sometimes see surprising performance: if the JVM can prove a new object never escapes the method that created it, it may eliminate the heap allocation entirely and put the data on the stack or in registers. This is why micro benchmarks that allocate objects can outperform your intuition.

Warmup is the period before C2 kicks in. In benchmarks, always discard early iterations. In production, your first few minutes of traffic look slower than steady state, not because of load, but because the JIT is still compiling.

Garbage Collection: The Fundamentals.

GC is the process of finding and reclaiming objects whose memory can safely be reused. "Safe" means "not reachable from any GC root."

GC roots include:
Local variables and operand stack slots in all thread stacks
Static fields of loaded classes
JNI references (native code holding Java objects)
Objects referenced from internal JVM structures

Reachability tracing is a graph traversal: start from every root, follow every reference, mark everything you reach. Anything not marked is garbage.

A Stop the World (STW) pause is when the JVM halts all application threads to do GC work safely. During a pause, no Java code runs. Your p99 latency spikes correspond directly to these pauses. Modern concurrent collectors minimize STW work but cannot eliminate it entirely, they still need brief STW phases for root scanning and final remarking.

Throughput vs. latency is the fundamental GC tradeoff:
A throughput oriented collector does GC work in large batches during STW pauses. Your application runs at full speed between GCs, but pauses can be seconds long. Good for batch jobs.
A latency oriented collector does most work concurrently with the application, paying a steady CPU overhead but keeping pauses in the millisecond range. Good for services.

The Major Collector Families.

JVM garbage collectors have evolved substantially. The following describes the major families available in current LTS and recent JDKs. Always verify the exact name and status (experimental vs. production) against your JDK version's release notes.

Serial GC: Single threaded stop the world collection of both young and old generation. Minimal overhead, appropriate for small single threaded applications or containers with very small heaps. Never use for a server handling concurrent requests.

Parallel GC: Multiple threads for young and old generation collection, all STW. Maximizes throughput by doing GC fast, but pauses can still be hundreds of milliseconds to seconds on large heaps. This was the server default in many older JDK releases; verify your JDK's default. Good for batch processing and throughput bound workloads.

G1 GC (Garbage First): The default collector in many modern JDK releases (verify for your version). G1 divides the heap into equal sized regions (typically a few megabytes each), making both young and old gen region based. Young collection is STW; old collection is largely concurrent. The key knob is, a soft target G1 tries to respect by adjusting how many regions it collects per cycle. G1 works well for heaps from a few gigabytes up to tens of gigabytes with modest latency requirements (pause targets in the tens to hundreds of milliseconds).

ZGC: A scalable, low latency collector targeting sub millisecond pauses regardless of heap size. It does nearly all work concurrently, including compaction. Available production ready in recent LTS releases (check your JDK docs). Excellent for latency sensitive services. Costs somewhat more CPU for concurrent GC threads.

Shenandoah GC: Similar goals to ZGC, sub millisecond pauses through concurrent compaction. Available in OpenJDK; check availability for your distribution and version.

The practical decision tree for most teams:
Start with the JDK default (often G1 in recent releases).
If you need batch throughput and don't care about pauses: Parallel GC.
If p99 latency is critical and your JDK supports it: ZGC or Shenandoah.
Measure before switching. "Everyone uses ZGC now" is not a reason.

Reading GC Logs.

Enable GC logging with unified logging (JDK 9+):

For JDK 8 (legacy):

A typical G1 minor GC entry looks like:

Reading it, JVM uptime when GC started., 42nd GC event., minor collection, young generation only., heap before becomes heap after (total heap size)., STW pause duration.

A concurrent GC cycle in G1 looks like multiple lines, Remark (STW), Cleanup (STW). The Remark and Cleanup pauses are usually short. If Remark is long, your concurrent marking did not finish before the next allocation wave, a sign the heap is too small or allocation rate too high.

A Full GC entry is alarming:

That 4 second pause means every application thread froze for 4 seconds. "Allocation Failure" means the collector could not find space fast enough, typically the old generation is nearly full. Root causes: memory leak retaining old gen objects, heap sized too small for the workload, or promotion storms (short lived objects being promoted before they die).

Key metrics to extract from logs:
Pause duration, median and p99. Look for outliers.
Heap before/after, the difference is the amount reclaimed. If reclaimed amount is shrinking over time while heap use grows, you have a leak.
Collection frequency, GCs every few seconds means high allocation rate or small heap.
Full GC frequency, any Full GC in a latency sensitive service is a problem to investigate.

Heap Dumps and Object Retention.

A heap dump is a snapshot of every object on the heap: its type, size, field values, and references to other objects. Tools like Eclipse Memory Analyzer (MAT) or VisualVM can open a heap dump and show you:
Retained heap: how much memory would be freed if an object were garbage collected (i.e., everything it holds onto transitively).
Dominator tree: which objects are responsible for retaining the most memory.
Leak suspects: MAT's automated analysis of objects with unexpectedly large retained heaps.

Capture a heap dump without restarting the process:

Or trigger automatically on OOM:

The live flag forces a full GC before the dump, so dead objects are already collected, the dump shows only what is genuinely retained.

Common patterns in the dominator tree:
A HashMap or ArrayList with millions of entries that you expected to be short lived, you have a cache that was never bounded, or a listener/observer that was never deregistered.
ClassLoader chains growing without bound, hot deployment is leaking class loaders; each carries its entire class metadata.
Thread local maps accumulating entries, a ThreadLocal was set but never removed, and the thread lives in a pool.
Event listeners / callbacks registered but never unregistered, classic in GUI and message bus code.

JVM Flight Recorder.

Java Flight Recorder (JFR) captures a continuous ring buffer of JVM and application events with very low overhead (typically well under 2% CPU). It is included in OpenJDK without extra license cost (verify current terms for your distribution).

Start a recording:

Or at startup:

Open the file in JDK Mission Control (JMC). Key views:
Memory tab: heap usage over time, GC pauses, allocation rate by class.
Code tab: method profiling, where is CPU time going? Where are hot allocations?
Threads tab: thread states over time, are threads blocked, waiting, or running?
GC tab: detailed per GC pause breakdown.

JFR allocation profiling is particularly powerful: it samples allocations and tells you which code path is allocating the most objects of which type. If you see from String operations consuming 40% of allocations, you know where to look for boxing or unnecessary string creation.

The Workflow (Copy This).

This is the procedure for diagnosing a memory or pause problem end to end.

1. Define the symptom precisely.
Before touching any tool, write down: "Pauses of N ms occurring every X minutes" or "Heap climbs from Y MB to Z MB over W hours without releasing." Vague complaints ("it feels slow") lead to unfocused investigation.

2. Enable GC logging in production (or a load test environment).
Add to JVM flags:

For JDK 8, use.
Enable heap dumps on OOM:

Run under load for long enough to reproduce the symptom.

3. Parse the GC log.
Use GCEasy (web tool), GCViewer, or just grep. Extract:
Max pause duration and when it occurred.
Full GC frequency (any Full GC is a red flag for latency services).
Heap usage trend over time: is it returning to a stable baseline after each GC, or climbing?

4. If you see a leak (heap not returning to baseline), capture a heap dump.

If the process is already OOM killed, check for the auto dump file from HeapDumpOnOutOfMemoryError.

5. Open the heap dump in Eclipse MAT.
Run "Leak Suspects" report. Read the first suspect carefully.
Open the "Dominator Tree" view. Sort by retained heap descending.
Find the top retainer. Identify what it is, a class, a collection, a cache.
Right click becomes "List Objects" becomes "with incoming references" to trace who holds it.
Keep following references upward until you reach a GC root (a static field, a thread, a JNI reference).

6. Identify the root cause from the reference chain.
Examples of what you will find:
Static HashMap field that grows without eviction.
Listener registered on an event bus, never deregistered when the subscriber is done.
ThreadLocal set inside a servlet handler but never cleaned up; the thread pool keeps it alive.

7. For pause problems without a leak, use JFR.

Open in JMC. In the GC view, find the pause events. In the Code/Memory view, find allocation hot paths. Long concurrent mark pauses mean the heap is too small for the allocation rate; consider increasing or switching to a lower latency collector.

8. Propose a fix and justify it.
Your fix must trace back to evidence:
"The dominator tree shows a static EventRegistry retaining 1.2 GB. The reference chain terminates at AppServer.eventBus (static field). Fix: add deregistration in the subscriber's close method and assert in tests that the registry is empty after cleanup."
"GC logs show G1 Full GC every 8 minutes, each 3, 4 seconds, due to allocation failure. Heap is 2 GB; heap after GC is 1.7 GB, so the application genuinely needs more space. Fix: increase to 4 GB and monitor for a week before considering a collector switch."
"JFR shows 60% of allocations are created by String.format inside the hot serialization path. Fix: replace with StringBuilder or a pre allocated buffer; re measure allocation rate."

9. Verify the fix.
Run the same load test. Collect new GC logs. Compare max pause and heap trend to baseline. Only declare victory when numbers improve.

Produce the Artifact.

Below is a worked example: a deliberately broken service, the diagnostic evidence, and the justified fix. Study the structure; replicate it for your own system.

The Broken Service.

Under load (1000 req/s), after 30 minutes:
Heap climbs from 512 MB to 2 GB without recovering.
Then Full GC every 5 minutes, each 4, 6 seconds.
Eventually.

GC Log Evidence.

Note: heap after Full GC is 1850, 1870 MB and climbing. This is a leak, legitimate data would not grow this way.

Heap Dump Analysis (Simulated MAT Output).

The dominator tree is unambiguous: 85% of the heap is one static ConcurrentHashMap. It contains 8.7 million RequestTracker objects, one per request, never freed.

The Fix.

Justification: The heap dump directly shows EventBus.listeners (static field, GC root) retaining 85% of heap via RequestTracker instances that accumulate one per request. The fix ensures unsubscribe is called in a finally block, which runs even on exception. No collector change, no heap increase, those would delay the OOM, not fix it. The root cause is an unbounded static reference, and the fix eliminates the reference.

Verification.

After deploying the fix and running the same load test:

The fix worked. The evidence justified it. No guessing.

Starter Benchmark to Run Yourself.

If you want to practice reading GC logs without a production incident, use this skeleton to create a controlled leak:

Run it with:

Within a few minutes you will see GC frequency increase, pause duration grow, and eventually a Full GC followed by an OOM and a heap dump file. Open the heap dump in MAT and find the HashMap dominating the dominator tree. Practice following the reference chain to the static field.

Pitfalls.

Pitfall 1: Increasing heap size to "fix" a leak.
Symptom: Full GCs stop for a while after is doubled. Root cause: the leak is still there; you just delayed the OOM. Fix: distinguish between a leak (heap after GC grows over time) and genuinely insufficient heap (heap stabilizes but is near the limit). Increasing heap is only correct for the latter.

Pitfall 2: Switching collectors without measuring.
"G1 is old, everyone uses ZGC now." Switching collectors changes pause characteristics but does not fix code level problems. If your application has a 2 second Full GC because of a leak, ZGC will give you shorter pauses up until the point it runs out of memory, then you still OOM. Measure first; switch only when the GC log shows the collector itself is the bottleneck (e.g., pauses at modest heap occupancy, high allocation rate with short lived objects).

Pitfall 3: Trusting micro benchmarks that skip warmup.
If you benchmark a method 100 times and take the average, the first 50 iterations are JVM warmup, interpreted, then C1, then C2 compiling. The average is meaningless. Use JMH (Java Microbenchmark Harness), which handles warmup properly with configurable warm up iterations and forks.

Pitfall 4: Mistaking Metaspace exhaustion for heap exhaustion.
is not a heap problem. It is a class loader leak, often caused by deploying new versions of a web application without properly unloading the old class loader. Fix: audit the application server's class loading isolation; ensure the old ClassLoader becomes unreachable after undeploy.

Pitfall 5: Reading heap dumps from a live process without the live flag.
(without live) dumps everything including dead objects not yet collected. The result is enormous and misleading, MAT will show objects as suspects that are actually unreachable. Always use live unless you specifically want to see uncollected garbage.

Pitfall 6: Ignoring allocation rate.
A common cause of GC pressure is not a leak but a very high allocation rate, the application creates and discards so many short lived objects that GC is constantly running. This shows up in JFR as a high allocation rate and in GC logs as frequent minor GCs with very short pauses but high combined overhead. Fix: use JFR allocation profiling to find the hot path and reduce allocations (avoid boxing, reuse buffers, prefer primitives).

Pitfall 7: Over tuning GC flags.
It is tempting to add ten flags copied from a blog post. Most GC tuning knobs are best left at defaults unless measurement shows a specific problem. For G1, the only flag most applications need to consider is. For Parallel GC, throughput goals. For ZGC, heap sizing. Avoid cargo culting flag lists. Verify every flag against current JDK documentation, flags are renamed, deprecated, and changed across releases.

Pitfall 8: Not knowing your JDK version.
GC behavior, defaults, and available collectors depend strongly on your JDK version. G1 became the default at different releases for different distributions. ZGC and Shenandoah have different production readiness milestones. Always run and read the release notes for your specific JDK before drawing conclusions from blog posts written for a different version.

Terms Used.

Allocation Failure, A GC trigger indicating the JVM could not allocate a new object because no space was available in the target generation.

C1 / C2, HotSpot's two JIT compilers. C1 compiles quickly with moderate optimization; C2 compiles slowly with aggressive optimization.

Class Loading, The three phase process (load, link, initialize) by which the JVM reads files and makes them executable.

Compressed Oops, An optimization that stores 64 bit heap addresses in 32 bit slots to reduce memory use for heaps below a size threshold.

Dominator Tree, A heap dump visualization where a node A is an ancestor of B if every path from the GC roots to B passes through A. The dominator tree identifies what "owns" the most memory.

Eden Space, The area in the young generation where new objects are initially allocated.

Escape Analysis, JIT optimization that detects when a newly allocated object cannot "escape" its creating method, allowing stack allocation or elimination.

Flight Recorder (JFR), A low overhead JVM profiling and diagnostic framework that continuously records events into a ring buffer.

Full GC, A stop the world collection of the entire heap (young + old generations). Pauses can be seconds long on large heaps.

G1 GC (Garbage First), A region based, mostly concurrent collector targeting predictable pause times; often the default in recent JDK releases.

GC Root, An object or reference that is always considered live: thread stack variables, static fields, JNI references.

Generational Hypothesis, The empirical observation that most objects die young, which motivates dividing the heap into young and old generations.

Happens Before (in GC context), Not directly GC specific but relevant: GC roots are established at the STW pause boundary, which provides the consistent view of all references.

Heap Dump, A binary snapshot of all objects on the JVM heap, used for offline analysis of leaks and retention.

JIT Compilation, Just in time compilation of interpreted bytecode into native machine code during program execution.

Major GC, A GC that reclaims the old generation, often (but not always) stop the world.

Mark Word, The first word of every object header, storing GC age, identity hash code, and lock state.

Metaspace, The off heap memory region (replacing PermGen) that stores class metadata.

Minor GC, A GC that collects only the young generation. Usually short and frequent.

Object Header, The metadata prefix of every heap object, containing the mark word and class pointer.

Old Generation (Tenured Space), The heap region holding objects that survived enough minor GCs.

Parallel GC, A throughput oriented collector using multiple threads for STW collection of both generations.

Promotion, Moving a surviving object from young generation to old generation after it passes an age threshold.

Reachability, An object is reachable if there exists any reference path from a GC root to it. Only reachable objects are kept alive.

Retained Heap, The amount of memory that would be freed if a given object were collected, including all objects it transitively retains.

Serial GC, A single threaded stop the world collector suitable only for small or single threaded applications.

Shenandoah GC, A concurrent, low pause collector from Red Hat available in OpenJDK.

Stop the World (STW) Pause, A period when all application threads are halted so the GC can safely inspect or modify the heap.

Survivor Spaces (S0, S1), Two equal sized areas in the young generation; survivors of Eden collection are copied between them until promotion.

Tiered Compilation, The default HotSpot compilation strategy: interpret, then C1, then C2 for progressively hotter code.

Young Generation, The heap region (Eden + Survivors) where new objects are allocated and short lived objects are collected.

ZGC, A scalable, low latency collector targeting sub millisecond pauses, available in recent LTS JDK releases.

Going Deeper.

Immediately actionable:
Enable GC logging on your current service (even in dev) and read one week's worth. You will learn more from real logs than from any tutorial.
Download Eclipse MAT, take a heap dump of any running Java process, and run the Leak Suspects report. Even a healthy process is instructive.
Read the official JVM specification's chapter on the runtime data areas, it is dense but precise.

To go further:
"Java Performance" by Scott Oaks (O'Reilly), the most practical deep dive on GC tuning and JIT behavior available in book form. Verify edition for your JDK version.
The HotSpot GC tuning guides in OpenJDK documentation, especially the G1 tuning guide.
Aleksey Shipilev's blog and talks on JVM internals, particularly his series on the Java Memory Model (which connects directly to rung 8's happens before material) and his deep dives on JIT optimization.
JEPs (JDK Enhancement Proposals) for ZGC and Shenandoah, reading the motivating problem statements gives you the engineering reasoning behind collector design decisions.

Bridge to rung 10: Once you can diagnose what is happening inside a single JVM process, rung 10 lifts the view to the whole system: how Java's module system enforces architectural boundaries, how reproducible builds are structured, and how multi service architectures are designed to evolve without accumulating coupling. The skills you practiced here, reading evidence, justifying decisions, distinguishing cause from symptom, are exactly the skills an architect applies at system scale.


Part 14. Modules Tooling And Architecting Java Systems.

Modules, Tooling, and Architecting Java Systems.
Architect level: The unit of concern is the whole system, its boundaries, its build graph, and its evolution over years.

Tier: Master Lesson handle: Take a multi package application and harden it into a deliberately architected system: define clear module or package boundaries with enforced encapsulation, set up a reproducible build with a managed dependency graph, and write a short design note defending your boundary, versioning, and runtime packaging choices.

Intuition.

Every lesson up to this point has focused on what the JVM executes: types, control flow, generics, streams, concurrency, memory models, garbage collection. This lesson shifts the frame entirely. Now the question is not "how does this code work?" but "how does this system hold together over years, across teams, and through dozens of dependency upgrades?"

Think of a city. Individual buildings are well engineered, concrete is poured correctly, wiring is done to code. But a city is not just a pile of well built buildings. It has zoning laws (modules), a road network (dependency graph), building codes enforced at permit time (the compiler and build tool), and neighborhood boundaries that ensure a hospital does not share a loading dock with a nightclub (encapsulation). When any of those systemic constraints are absent, the city degrades: roads become impassable, utility lines cross in dangerous ways, and expanding one district breaks another.

Java systems degrade the same way. A codebase that started as a tidy three layer application becomes, over five years, a ball of mud where any class can reach any other class, nobody knows which transitive dependency is pulling in an old version of a logging library, and no one dares change a public utility class because forty unrelated modules depend on its internals. The module system, deliberate build tooling, and architectural discipline exist to prevent exactly that outcome.

The rung you are climbing here is the one where you stop being the person who adds features and start being the person who decides what is allowed to touch what, and why.

What's actually happening.

The Module System.

Java's module system (introduced in a major Java release as Project Jigsaw, now a stable part of the language, check current JDK docs for the version your team targets) adds a new unit above the package: the module. A module is a named, versioned collection of packages, declared in a file called at the source root.

Before modules existed, the JVM's only encapsulation boundary was on individual members. But public meant visible to the entire world, every JAR on the classpath could reach every public type. Modules close that gap. A type can be public within its module but entirely invisible outside it, because the package it lives in is not exported.

Two module access modes exist, makes the package readable by any module that requires this one., makes the package readable only by the named module. This is qualified export, useful for friend module relationships inside a multi module application.

The classpath still works. You do not have to convert your entire application to modules on day one. The JVM supports a migration path:
Code compiled and run on the classpath  runs in the unnamed module, which can read everything. Old behavior is preserved.
Named modules on the module path  get the encapsulation guarantees.
A automatic module is a non modular JAR placed on the module path. The JVM synthesizes a module name from the JAR filename and grants it requires access to everything. This is the migration ramp for libraries that have not yet added.

Reflection and encapsulation: The module system blocks reflective access to non exported packages by default. Code that used to do deep reflection into JDK internals (common in frameworks like Spring, Hibernate, and serialization libraries) must now be explicitly permitted with opens in the module descriptor, or on the command line. This is the most common source of pain when migrating to a modular build.

Build Tooling and the Dependency Graph.

The two dominant build tools in Java are Maven and Gradle. Both manage the same fundamental problem: your code depends on libraries, those libraries depend on other libraries, and you need to know exactly which version of every transitive dependency ends up on the classpath at runtime.

Maven uses a declarative XML model (pom.xml). The build lifecycle (compile becomes test becomes package becomes install becomes deploy) is fixed; plugins attach to lifecycle phases. Dependency resolution follows a "nearest wins" rule: when two paths in the dependency graph lead to different versions of the same artifact, Maven picks the one closest to the project root in the tree. This is deterministic once the tree is resolved, but the result can surprise you if a transitive dependency is quietly downgraded.

Gradle uses a Groovy or Kotlin DSL (build.gradle / build.gradle.kts). It models the build as a DAG of tasks rather than lifecycle phases, which makes incremental builds faster, Gradle can skip any task whose inputs and outputs have not changed. Dependency locking  pins every resolved version to a lock file, which is committed to source control. A build that resolves identically on every machine, forever, is called a reproducible build. Gradle's locking mechanism is one of the cleanest ways to achieve it for Java projects.

The Bill of Materials (BOM): Both Maven and Gradle support importing a BOM, a special POM that declares a curated set of dependency versions. Spring Boot, Quarkus, and other platforms publish BOMs. When you import a BOM, you list dependencies without specifying versions; the BOM's curated versions are used. This is how large organizations avoid version skew across dozens of microservices: one canonical BOM, maintained centrally, governs all downstream version choices.

Packaging and Runtime Images.

A Java application can be packaged in several ways:
Fat JAR (uber JAR): All dependencies are unpacked and repacked into a single JAR. Simple to deploy, but loses module boundaries, risks resource name collisions (two libraries with ), and creates large artifacts.
Thin JAR + dependency layer: The application JAR is kept small; dependencies are on a separate classpath or a separate Docker layer. This is the pattern Docker optimized Spring Boot builds use: a layer changes infrequently (dependencies), while a layer changes often (your code). Docker caches the dependency layer, so a code only change produces a tiny image push.
jlink custom runtime image: The jlink tool (part of the JDK) assembles a custom JRE containing only the JDK modules your application actually uses, plus your own modules. The result is a self contained directory, no separate JDK installation needed, and can be significantly smaller than shipping the full JRE. Requires your application to be modular (all modules on the module path with ). Check current jlink documentation for flags and constraints.
Native image (GraalVM): Ahead of time compilation to a native binary. Instant startup, low memory, but requires careful configuration for reflection, dynamic proxies, and resources (anything not visible at compile time must be declared in config files). Check GraalVM's current native image documentation for the reachability metadata format and tooling.

API and Library Design.

When you are writing code that other teams or external consumers will depend on, you are building an API. APIs have a different lifecycle than internal code:
Semver discipline: Use semantic versioning. A patch release fixes bugs without changing behavior; a minor release adds backward compatible features; a major release is allowed to break compatibility. Declare your versioning policy, follow it, and document it. Consumers build automation around these signals.
@Deprecated with a replacement: When you deprecate an API, always say what to use instead. A deprecation without a migration path is just noise. In modern Java, gives tooling and humans both the signal they need.
Sealed and non sealed types as API contracts: A in your public API tells consumers exactly which implementations exist. This is a deliberate commitment: you are saying "this hierarchy is closed." Use it when you own all implementations. Use when you want to re open a branch of the hierarchy to external extension. (See L6 for sealed types.)
Binary vs. source compatibility: A change that compiles against the old API (source compatibility) may still break at link time if the class file signatures changed (binary incompatibility). Removing a method is both source and binary incompatible. Changing a method's return type from int to long is source compatible (usually) but binary incompatible. Tools like the japicmp Maven plugin or the clirr plugin can automate binary compatibility checking in CI.

JVM Language Interop.

The JVM runs more than Java. Kotlin, Scala, Groovy, and Clojure all compile to JVM bytecode and can call Java code and be called from Java with varying degrees of friction:
Kotlin is the closest to Java. Kotlin code compiles to the same bytecode; Kotlin and Java files can coexist in the same Gradle project and call each other directly. Kotlin's type system distinguishes nullable and non nullable types, which means a Kotlin function declared to return String (non nullable) will add a null check at the call site when called from Java. The interop is generally seamless, with a few annotation conventions (, ) that smooth rough edges.
Scala compiles to JVM bytecode but uses many Scala specific runtime types (tuples, options, collections) that have no direct Java equivalent. Calling Scala from Java is possible but awkward without explicit Java friendly adapter layers.
Groovy is dynamically typed by default. It compiles to JVM bytecode; its classes are usable from Java, but the dynamic dispatch means the type system does not help you.

The practical architect level takeaway: Kotlin+Java interop is smooth enough to mix in a single multi module build without heroics. Other JVM languages are better treated as separate compilation units with explicitly designed interop boundaries.

Making Architectural Decisions for Long Lived Systems.

Architecture is largely the practice of deciding what cannot touch what, and why, and writing it down. The tools for this in Java:
Module boundaries (hard: enforced by the compiler and JVM)
Package conventions (soft: enforced by team discipline and optionally by ArchUnit tests)
ADRs (Architectural Decision Records): short prose documents, typically kept in source control alongside the code, that record a decision, its context, the alternatives considered, and the rationale. Not a design document, not forward looking. A record of a decision already made, and why.

ArchUnit deserves special mention. It is a library that lets you write JUnit tests that assert structural properties of your codebase:

These tests run in CI and fail the build if someone violates an architectural rule. They are a lightweight alternative to hard module enforcement, particularly useful when migrating an existing codebase toward cleaner boundaries incrementally.

The workflow (copy this).

This is the procedure for hardening a multi package application into an intentionally architected system.

1. Draw the boundary map first, on paper.

Before touching code, list every package in your application and assign it a layer: api, domain, application, infrastructure, or whatever layering makes sense for your domain. Draw the allowed dependency arrows (typically: api from domain from application from infrastructure, with domain having zero outward dependencies on infrastructure). Any arrow that goes the wrong direction is a violation you need to fix or justify.

2. Add files (or ArchUnit rules if not modularizing yet).

For each logical module (matching a Maven/Gradle subproject), create:

If your dependencies are not yet modular (common with older libraries), place them on the module path as automatic modules and document which ones you expect to migrate.

3. Audit the dependency graph.

Run or. Look for:
Version conflicts (two versions of the same library on the graph).
Unexpected transitive dependencies (a library pulling in something you did not intend).
compile scoped dependencies that should be runtime or test.

Add (Maven) or exclude (Gradle) for transitive dependencies you explicitly do not want. Pin versions via or a BOM.

4. Enable dependency locking.

In Gradle, add and run. Commit the lock files. Now every build resolves identically. In Maven, use the 's in combination with a pinned block to achieve similar determinism.

5. Set up reproducible build flags.

In Maven, add and enable the 's reproducible mode. In Gradle, enable. Check current Maven and Gradle documentation for the exact flags, this area evolves as tools mature.

6. Choose a packaging strategy and justify it.

Decide: fat JAR, thin JAR + layers, jlink image, or native image. Write down the decision and its rationale (see step 8). Build the packaging step into your build file explicitly, not as an afterthought.

7. Add ArchUnit tests for every architectural rule.

One test per rule. Keep them in a dedicated test class (ArchitectureTest.java). The tests are documentation and enforcement simultaneously. They should cover:
Layer dependency directions.
Naming conventions (all classes in implement an interface from ).
Any rule you would otherwise put in a wiki page that nobody reads.

8. Write the design note (ADR).

A single short file  covering:
Context: What shape is the system? Who are its consumers? What is the expected lifespan?
Decision: What module/packaging/dependency management approach did you choose?
Alternatives considered: What else was on the table?
Rationale: Why this choice over the alternatives?
Consequences: What does this decision make easy? What does it make harder?

Produce the artifact.

Below is a skeleton of the deliverable: a two module Gradle project (Kotlin DSL), with for each module, an ArchUnit test, and an ADR stub. Fill in the domain logic; the structure is what matters here.

Project layout.

settings.gradle.kts.

Root build.gradle.kts...

Pitfalls.

Pitfall 1: Putting in a subpackage.

The file must be at the root of the source tree for the module (e.g., ), not inside a package directory. If you place it inside a package (e.g., ), the compiler either rejects it or treats it as a regular file. Fix: always place it at the source root.

Pitfall 2: Assuming "it compiles on the classpath" means "it will work on the module path."

Many libraries use reflection to access internal JDK types (sun.misc.Unsafe, etc.). These worked on the classpath under the old regime but fail with InaccessibleObjectException on the module path. Fix: audit your dependency tree before migrating; add as a stopgap while filing issues with the upstream libraries for proper modular support.

Pitfall 3: Version conflicts hidden by "nearest wins."

Maven's nearest wins resolution can silently downgrade a transitive dependency to an older version. You discover this at runtime, not compile time. Fix: run and inspect. Use to explicitly pin the version you want, overriding the resolution algorithm. In Gradle, is the equivalent.

Pitfall 4: Fat JAR resource collisions.

When two libraries each include, packing them into a fat JAR loses one silently. The JVM finds only the first one. Fix: use the Maven Shade Plugin's or the Gradle Shadow Plugin's mergeServiceFiles transformer to concatenate service files rather than clobber them. Or avoid fat JARs and use layered packaging instead.

Pitfall 5: Treating ArchUnit tests as optional.

Teams often add ArchUnit rules, then let them become stale or skip them in CI. The rules only work if they run on every merge. Fix: keep ArchUnit tests in the same test source set as unit tests so they run unconditionally. If a rule becomes obsolete, delete it explicitly (and write a note in the commit message explaining why the rule was removed).

Pitfall 6: Writing an ADR after the decision is reversed.

ADRs are only useful if they are written close to the time the decision is made, when context is fresh. A document written six months later is archaeology, not memory. Fix: establish a team norm that any significant structural decision (module boundary, packaging strategy, library addition for a new concern) triggers a short ADR before or during the PR that implements it.

Pitfall 7: Over modularizing prematurely.

Fine grained modules add overhead: each needs a, its own build configuration, and careful export decisions. A system with twenty modules that should be three is harder to work with than a monolith. Fix: start with coarse grained modules aligned to major architectural layers (domain, infrastructure, api). Split only when a module grows so large it has distinct consumers with different access needs.

Pitfall 8: Forgetting that opens is a runtime concept, not compile time.

exports controls compile time visibility. opens controls runtime reflective access (needed for frameworks that use reflection to wire dependencies, deserialize JSON, etc.). You can have a package that is exported (visible to compile against) but not opened (not reflectively accessible at runtime), or opened but not exported (only reflective, not direct code access). Fix: know what your framework actually needs. Most annotation processing frameworks need opens; most code only libraries need only exports.

Terms used.

Module (Java): A named set of packages with an explicit declaring what it requires and what it exports. The fundamental encapsulation unit above the package.: The descriptor file for a Java module. Must be at the source root. Declares the module's name, its requires, exports, and opens clauses.

Named module: A module with a. Gets full encapsulation guarantees on the module path.

Unnamed module: All code on the classpath. Can read everything; has no encapsulation. Exists for backward compatibility.

Automatic module: A non modular JAR placed on the module path. Gets a synthetic module name (derived from the JAR filename), can read everything, can be required by other modules. A migration ramp for libraries not yet modular.

exports: Grants compile time and runtime access to a package to other modules. Optionally qualified to specific named modules.

opens: Grants reflective access to a package at runtime. Does not grant compile time access. Used for framework reflection.

Classpath vs. module path: Two different ways to present JARs to the JVM. Classpath: old behavior, everything visible, unnamed module. Module path: new behavior, encapsulation enforced, named modules.

Dependency graph: The directed acyclic graph of all direct and transitive dependencies of your project, resolved to specific versions.

BOM (Bill of Materials): A special POM that curates a set of dependency versions. Consumers import it to get a consistent, pre validated set of versions without specifying each individually.

Reproducible build: A build that produces bit for bit identical output given the same source, regardless of machine, timestamp, or environment. Achieved via dependency locking, reproducible archive settings, and fixed toolchain versions.

Dependency locking: Recording the exact resolved version of every dependency in a lock file, committed to source control. Prevents silent version drift.

Fat JAR (uber JAR): A single JAR containing the application and all its dependencies, unpacked and repacked together.

jlink: A JDK tool that assembles a custom runtime image containing only the JDK modules your application uses. Produces a self contained, smaller runtime directory.

ArchUnit: A library for writing JUnit tests that assert structural properties of Java code (package dependencies, naming conventions, class hierarchy rules). Tests run in CI to enforce architecture automatically.

ADR (Architectural Decision Record): A short document recording a significant architectural decision: its context, the decision made, alternatives considered, and the rationale. Kept in source control.

Semantic versioning (semver): A versioning scheme (MAJOR.MINOR.PATCH) where patch = bug fixes, minor = backward compatible additions, major = breaking changes. A published commitment to consumers about compatibility.

Binary compatibility: Whether code compiled against an old version of a library will link and run correctly against a new version without recompilation. Distinct from source compatibility.

japicmp: A tool for detecting binary and source compatibility breaks between two versions of a library. Can be run as a Maven plugin or standalone.

Ports and adapters (hexagonal architecture): An architectural pattern where the domain defines ports (interfaces) and infrastructure provides adapters (implementations). Keeps domain logic independent of I/O, frameworks, and databases.

Going deeper.

Java Module System deep dive: The official JDK documentation on the module system (java.lang.module, jlink, jmod) is the authoritative source. The Project Jigsaw design documents explain the rationale for each design choice. Read them before making module boundary decisions for a large system.

Gradle and Maven official docs: Both tools evolve rapidly. Gradle's dependency locking, version catalogs, and convention plugins are the areas most likely to have changed since any book was written, go to the official docs.

ArchUnit user guide: The ArchUnit library has thorough documentation with patterns for common architectural styles (layered, hexagonal, onion). Worth reading end to end before writing your first rule set.

Semantic versioning specification: semver.org is the canonical reference. Read it fully, the edge cases around pre release versions and build metadata matter when you are publishing a library.

GraalVM native image reachability metadata: As native compilation matures, the ecosystem around declarative reflection config is stabilizing. The GraalVM documentation on reachability metadata and the GraalVM reachability metadata repository are the current references.

ADR practice: Michael Nygard's original ADR proposal (widely available as a blog post) is the concise canonical form. The CLI automates the file creation workflow. Thoughtworks Technology Radar has covered ADRs favorably for years, their entries provide good justification language.

This is the final rung of the Java, Language and JVM curriculum. You have traveled from primitive types and the object model (L1) through the JVM's runtime internals (L9) and now to the architectural concerns that determine whether a Java system is maintainable a decade from now. The next body of knowledge to pursue is platform specific: Spring or Quarkus for application frameworks, Kafka or gRPC for distributed systems, or Kubernetes for runtime operations, each of which assumes the language and JVM mastery you now carry.


Part 15. Cheatsheet.

Java Cheatsheet.

The one screen.

Three answers that separate senior from junior: equals/hashCode/compareTo must stay mutually consistent or hash based collections silently break; checked exceptions are a compile time contract, not a runtime safety net, and swallowing them  is worse than not catching; and generics are erased at runtime, so PECS ( to read, to write) exists because the compiler can't verify variance any other way once the type argument is gone.

Full reference below.

Types & autoboxing.

Always use for boxed type value comparison, never.

Records.

Records are implicitly final, fields are, and they auto generate equals/hashCode/toString based on all components. Can't extend a class (they extend Record), but can implement interfaces.

Sealed interfaces & pattern matching.

sealed restricts which classes may implement/extend a type (permits list); subtypes must be final, sealed, or. Combined with pattern matching switch, the compiler enforces exhaustiveness with no default.

instanceof pattern matching.

Collections framework.

Streams & collectors.

Streams are lazy, nothing runs until a terminal op (toList, collect, forEach, reduce, count). A stream can only be consumed once.

Optional.

Never call without checking first, that's just NPE with extra steps. Don't use Optional for fields, parameters, or collections, only return types.

Generics & wildcards (PECS).

PECS: Producer Extends, Consumer Super, if you only pull values out, use; if you only push values in, use. Generics are erased at runtime, and don't compile.

Exceptions.

try with resources.

equals/hashCode contract.

Rules: reflexive, symmetric, transitive, consistent; if then (not the reverse). Break this and HashMap/HashSet silently lose entries. Records generate both correctly for free.

Concurrency.

synchronized blocks/methods for mutual exclusion; java.util.concurrent.locks.ReentrantLock for tryLock/timeouts; ConcurrentHashMap/CopyOnWriteArrayList for thread safe collections without external locking.

Gotchas.
vs on boxed types: Integer caches, so "works" by accident in that range and breaks outside it. Always use.
Autoboxing NPE: unboxing a null Integer/Boolean throws NullPointerException at the unbox point, not where the null was assigned.
Mutable state in streams: don't mutate an external variable inside / (not thread safe, breaks with parallel streams, and non effectively final vars won't even compile in a lambda).
ConcurrentModificationException: mutating a List/Map while iterating it with a for each throws this. Use an, removeIf, or a CopyOnWriteArrayList/ConcurrentHashMap.
String immutability + in loops: repeated builds a new String each time, use StringBuilder in loops.
/ are immutable: any mutating call throws UnsupportedOperationException.
Checked exceptions in lambdas: functional interfaces like Function don't declare throws, so a checked exception inside a lambda won't compile without wrapping it in a or a custom throwing functional interface.
switch fallthrough in classic statements is still there unless you use arrow  syntax, which doesn't fall through.


Part 16. Debug.

Java & the JVM: Debugging at Staff Level.
Debugging Java is a game of layers, most of the hardest bugs aren't in your code at all, but in the runtime beneath it, and winning means knowing which layer to interrogate before you touch anything.

A junior engineer debugging a Java problem opens the file where the exception was thrown. A staff engineer first asks which layer is even failing, the language, the memory model, the collector, the JIT, the class loader, the thread scheduler, because in a mature JVM system the stack trace is very often pointing at the victim, not the culprit. This playbook is about that discipline: reading the failure's shape before its contents, cutting the search space in half at every step, and knowing the specific nightmare bugs this platform is famous for so you recognize them by silhouette. It assumes you know the instruments from tools.md; here we're about judgment, not tooling.

How this layer fails.

The JVM's failure modes are distinctive enough that experienced engineers recognize most of them by symptom alone. Learn this taxonomy and half your debugging is pattern matching:
Memory model failures (invisible visibility bugs). A thread writes a value; another thread never sees it, or sees a half constructed object. Nothing throws. The program is simply, occasionally, wrong, a stale flag that never flips, a counter that loses increments, an object published before its constructor finished. These are the deepest bugs in the language because the code looks correct and passes every test on your machine; the JMM permits the compiler and CPU to reorder and cache in ways that only bite under real contention on real hardware. (Grounded in L08.)
Liveness failures (deadlock, livelock, starvation). Threads stop making progress. Deadlock is the clean version, a cycle of locks the JVM will actually name for you in a thread dump. Livelock (threads busily retrying and undoing each other) and starvation (one thread perpetually losing the race for a resource) are nastier because the process looks alive, CPU may even be high, while achieving nothing.
Retention failures (leaks in a garbage collected language). "Java can't leak, it has a GC" is the most expensive misconception on the platform. It leaks constantly, not by forgetting to free, but by forgetting to forget: a static collection that only grows, a listener never unregistered, a ThreadLocal on a pooled thread that outlives its request, a cache with no eviction. The GC dutifully keeps every reachable object alive; the bug is that you made garbage reachable.
Collector induced latency (the stop the world tax). The application is correct and even fast on average, but every so often the collector pauses every thread and your p99 spikes into the seconds. This is not a bug in your code at all, it's the runtime doing its job at an inconvenient time, which is exactly why it fools people into rewriting perfectly good application logic.
Warmup and JIT cliffs. Java code is slow until the JIT compiles the hot paths, then fast, so the first thousand requests after a deploy behave differently from the millionth. Benchmarks that ignore this lie; production incidents right after a restart often aren't bugs, just cold code. Occasionally the JIT deoptimizes a hot method back to the interpreter (a type assumption was violated) and throughput falls off a cliff mid run.
Class loading and dependency failures. NoSuchMethodError, ClassNotFoundException, LinkageError, and the dreaded two versions of the same library on the classpath. These are build/packaging bugs wearing runtime clothing: the code compiled against one version and is running against another. The exception fires far from the cause.
Exception discipline failures. Swallowed exceptions, exceptions logged three times as they bubble, or a finally block that throws and eats the original. The bug isn't the failure, it's that the evidence of the failure was destroyed on the way out.
Boundary and contract failures. A broken equals/hashCode pair so objects vanish inside a HashMap; a Comparator that isn't a total order so sorts throw or corrupt; mutable objects used as map keys; autoboxing turning into an identity comparison that's true for small integers and false for large ones. Silent, data dependent, and maddening.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the layer or rules one out, and doing them out of order wastes the most precious commodity in an incident: the state of the live process before it's restarted.
Read the failure's shape before its text. Is it a hang (no progress), a crash (OutOfMemoryError, StackOverflowError, a killed process), a wrongness (bad output, no exception), or a slowness (correct but late)? Each points at a different layer, and the shape is visible in seconds. A hang is a liveness/pool problem; a crash is memory or recursion; wrongness with no exception is very often the memory model or a broken contract; slowness is the collector or a hot path. You have now cut the entire problem space into quarters before reading a single line.
Preserve the evidence before you fix or restart. If the process is still alive and misbehaving, capture the perishable artifacts now, a thread dump (three, seconds apart), and a heap dump if memory is involved. The instant you restart, the crime scene is gone forever. Staff engineers have a reflex here that juniors lack: the live broken process is the most valuable thing in the room, and it is about to be destroyed.
Read the whole stack trace, including "Caused by", bottom to top, then top to bottom. The last "Caused by" is usually the root; the top frame is where it surfaced. The gap between them is the story. And an OutOfMemoryError's stack trace is a liar, it blames whichever allocation happened to be the straw, not the code that filled the heap. Never chase the frame in an OOM stack; go to the heap dump instead.
Check what changed. Nine incidents in ten correlate with a deploy, a config change, a traffic shift, or a dependency bump. Before descending into JVM internals, ask "what's different since it worked?", a flag that ergonomics resolved differently on new hardware, a library version bump, a heap size change. This one question resolves more production incidents than any profiler.
Only now, descend into the layer the shape pointed at. Hang becomes thread dump analysis. Crash becomes heap dump or recursion trace. Wrongness becomes reasoning about the memory model / contracts. Slowness becomes GC log correlation, then a flame graph. You entered the layer deliberately, with evidence already in hand.

The through line: the first fifteen minutes are about localization and preservation, not fixing. Every minute spent narrowing the layer saves an hour spent debugging the wrong one, and every artifact captured before the restart is one you won't wish you had later.

Localizing the fault, cutting the search space in half.

Java gives you unusually sharp bisection tools. The art is choosing the axis to cut along.
Bisect across the layer boundary first. The highest value cut is "is this my code or the runtime?" A CPU flame graph splits it instantly: if the widest plateaus are in JDK/GC/framework frames, it's a runtime or usage pattern problem; if they're in your packages, it's your logic. One glance halves the entire investigation.
Bisect the timeline with GC pause correlation. For any latency problem, overlay GC pause timestamps on the latency spikes. They either line up (collector's fault, now bisect allocation with an allocation flame graph) or they don't (application stall, go find the intermittent block). This single overlay divides all latency bugs into two disjoint worlds.
Bisect the heap by retention, not by size. In a leak, MAT's dominator tree is a bisection engine: start at the largest retained object and walk up the retention chain, at each step asking "who keeps this alive?" You converge on the one bad reference in a handful of hops instead of reading the whole object graph.
Bisect dependencies with the dependency tree. For a NoSuchMethodError or LinkageError, the build tool's dependency tree view shows every version of every library and how it got pulled in. The bug is almost always two versions converging; the tree shows you which transitive dependency dragged in the wrong one. This is a build time bisection for a run time symptom.
Bisect concurrency by shrinking the concurrent surface. You can't step through a race, but you can cut the search space: force the suspect code single threaded and see if the bug vanishes (confirms it's a concurrency bug, not a logic bug), then reintroduce contention on one shared field at a time. The goal is to isolate the one unsynchronized access, because in the JMM there is almost always exactly one missing happens before edge.
Bisect history with against a reproducing test. When "it worked last month," a bisecting run over commits, driven by a test that reliably reproduces the failure, finds the exact commit that introduced it, even when you have no theory at all. The precondition is a reliable reproducer, which is precisely what the hard bugs below deny you.

The hard bugs, and how a staff engineer corners each.

These are the ones that eat weeks. Each has a signature and a counter strategy.

1. The data race / visibility heisenbug. Symptom: intermittent wrong values, works in the debugger, works under light load, fails in production under contention. The heisenbug property is causal: observing it (a breakpoint, a log line, single threading) adds synchronization that hides it. How to corner it: abandon the debugger entirely, it changes timing and will lie to you. Instead, reason from the memory model: find every field shared across threads and ask, for each, "what establishes happens before between the write and the read?" The bug is the shared field with no answer. You don't reproduce your way to this fix; you reason your way to it, then prove the fix sound in happens before terms. This is the one class of bug where staff engineers deliberately close the debugger and open the JMM.

2. The slow leak that only kills prod after hours. Symptom: heap creeps up over hours or days until OutOfMemoryError; never reproduces in a short test. How to corner it: don't wait for the crash. Take two heap dumps hours apart and diff them, the object counts that grew are the leak, and the difference cancels out all the legitimately retained baseline that would otherwise drown the signal. Then walk the dominator tree of the growing class up to its retaining root. The usual culprits announce themselves: an ever growing static collection, a ThreadLocal on pooled threads, an unbounded cache, a listener list nobody unregisters.

3. The GC pause latency tail. Symptom: averages are fine, p99/p999 is terrible, and it comes in bursts. How to corner it: first prove it's GC with pause timestamp correlation (don't assume, half the time the tail is a lock or a pool, not the collector). Once proven, the fix is almost always to reduce allocation rate rather than to fiddle with collector flags, find where garbage is born with an allocation flame graph and stop making it. Collector tuning is the last resort, not the first, because reducing the garbage helps every collector.

4. The prod only / environment dependent bug. Symptom: flawless in staging, broken in production, same code. How to corner it: the code is identical, so the environment differs, and the JVM will tell you exactly how. Pull the effective VM flags from both live processes and diff them; ergonomic defaults (heap size, collector choice, thread pool sizing) are chosen from the machine's cores and memory, so a bigger prod box quietly runs a different configuration. The bug lives in that diff far more often than in the code.

5. The classpath phantom (NoSuchMethodError at runtime on code that compiled). Symptom: it compiled fine, and then at runtime a method that clearly exists "doesn't." How to corner it: this is definitionally a version skew, compiled against version A, running against version B. Don't read the calling code; read the dependency tree and find the two converging versions of the library. The method exists in the version you compiled against and not in the one that won the classpath. The fix is in the build, never in the source.

False trails, symptoms that reliably point at the wrong cause.

Every domain has symptoms that seduce you toward the wrong culprit. In Java these are so consistent they're almost diagnostic in reverse:
The OutOfMemoryError stack trace. It names the allocation that finally failed, often something tiny and innocent, not the code retaining the heap. Engineers spend hours "optimizing" the frame in the trace while the actual leak sits untouched in a static map. The OOM stack is noise; the heap dump is signal.
"The GC is the problem, let's change collectors." Pause complaints send people straight to collector flags, when the real driver is usually the allocation rate their code produces. Swapping collectors reshuffles the symptom; cutting garbage cures it. Prove causation before touching a single GC knob.
The right after deploy slowdown. The first burst of traffic after a restart is slow because the JIT hasn't warmed up, not because the deploy introduced a regression. People roll back good deploys chasing a "performance bug" that was just cold code reaching steady state a minute later. Check whether it stays slow before believing it.
The exception in the logs that isn't the one that matters. A swallowed root cause exception plus a noisy secondary one (a NullPointerException downstream of the real failure) leads everyone to debug the symptom. When the trace makes no sense, suspect that the real exception was caught and eaten upstream, and go hunting for the empty catch block.
"It's slow, must be the database / the network." The reflexive blame for latency is always I/O, but a flame graph frequently shows the time going to allocation, serialization, a pathological equals/hashCode, or lock contention entirely inside the JVM. Measure before you blame the thing across the wire.
The debugger that "fixes" the concurrency bug. Attach a debugger to a race and it often vanishes, tempting you to conclude the code is fine or the bug is elsewhere. It's not fixed, you've added synchronization that hides it. A bug that disappears under observation is confirming it's a race, not denying it.

When to stop debugging, stabilize first, root cause later.

The hardest judgment in this domain is knowing when to stop understanding and start stabilizing. Root causing is a luxury; a burning production system is an emergency, and the two have different jobs.

Stop root causing and mitigate when: users are actively harmed and a known safe lever exists. If a bad deploy correlates with the incident, roll back first and diagnose the artifact afterward, the rollback restores service in minutes; the root cause can wait for daylight. If a JVM is thrashing the collector toward OOM, a rolling restart buys hours to investigate a leak that would otherwise take the site down now. Mitigation is not defeat; it is refusing to hold users hostage to your curiosity.

The discipline that separates staff from senior: preserve the evidence while you stabilize. The failure mode is restarting the process to stop the bleeding and destroying the only copy of the bug in the same motion. So before the rollback or restart, spend the sixty seconds to capture the perishable artifacts, a heap dump from the leaking JVM, three thread dumps from the hung one, the tail of the JFR recording, then restart. Now you have both: users are safe and the crime scene is on disk for the post incident investigation. The engineers who do this resolve the next occurrence in an hour instead of rediscovering everything from scratch.

And know when the root cause isn't worth it. Not every bug earns a full investigation. A crash that happens once a quarter, is fully mitigated by a restart, and would cost a week to root cause may rationally be left as a monitored known issue rather than a hunt. Staff judgment includes deciding that this bug is cheaper to survive than to solve, and being honest, in writing, that you made that trade.

See also.
tools.md, the instruments this playbook wields.
concepts.md, the concepts ladder these failures map onto.
L08: The Java Memory Model and correct concurrency and L09: The JVM, runtime, memory, and garbage collection, the two lessons behind the hardest bugs here./debugging/ index.md, the cross language discipline of systematic debugging./garbage collection/ index.md and./concurrency/ index.md, deeper on the collector and on concurrency failures generally.


Part 17. Tools.

Java & the JVM: Tools.
The staff engineer's instrument panel, the small set of instruments that turn "the JVM is misbehaving" into "here is the object retaining 3 GB, and here is the line that allocated it."

Most Java tutorials teach you the language and stop at the edge of the JVM, as if the runtime were a black box you feed bytecode into and hope. That is exactly backwards. The language is the easy part; the hard, career defining problems live one layer down, in the heap, the collector, the thread scheduler, the JIT, the class loader. This page is about the instruments that let you see into that layer. If concepts.md is the map of the territory, this is the toolkit you carry into it.

A theme runs through everything here: the JVM is one of the most observable runtimes ever shipped. It will dump its entire heap, print every thread's stack, record every allocation and lock and GC pause with microsecond precision, but only if you know which lever to pull. A journeyman reaches for System.out.println and a profiler they don't understand. A staff engineer reaches for the specific instrument that answers the specific question, reads its output fluently, and, critically, has already wired the important ones up before the incident (see Setup that pays rent).

The toolbox at a glance.

Read that table as a decision tree, not a catalog. The columns that matter are the middle two, the question and the moment. Staff level tool use is almost entirely about matching the question you actually have to the one instrument that answers it directly, instead of flailing across five that answer it indirectly.

Core tools, deeply.

jcmd, the universal remote for a running JVM.

What it is. A single command line utility that sends diagnostic commands to a live JVM by process id. It is the modern front door that has quietly absorbed the jobs of several older, single purpose tools. Ask a JVM what commands it will accept and it will list them back to you, heap dumps, thread dumps, class histograms, live GC invocation, flight recorder control, the full set of VM flags in effect.

How a staff engineer actually uses it. Not as ten memorized incantations, but as one memorized entry point. The tutorial teaches jmap for this and jstack for that and jinfo for the other; the staff move is to reach for jcmd first because it works uniformly across all of them and is the least likely to have been deprecated out from under you. On an unfamiliar box at 3 a.m., tells you exactly what this JVM version supports rather than making you guess. It is also the safe way to trigger a heap dump or start a recording on a process you must not restart.

One power move. Ask a running process for its effective VM flags, the full set the JVM actually resolved, including the ergonomic defaults it chose for you based on the machine's cores and memory. Ninety percent of "why is prod behaving differently from staging" turns out to be a flag, a heap size, or a collector that ergonomics picked differently on differently sized hardware, and this is how you see it without a restart.

Its blind spot. It is a series of snapshots and commands, not a continuous record. It tells you the state now or dumps a pile now; it cannot tell you what happened five minutes ago when the incident actually started. For history you need JFR or logs that were already running.

jstack / Thread.print, the freeze frame of every thread.

What it is. A full thread dump: every live thread, its current stack trace, its state (runnable, blocked, waiting, timed waiting), the lock it holds, and the lock it is waiting on. Crucially, the JVM will also detect and print deadlock cycles for you.

How a staff engineer actually uses it. They take three dumps a few seconds apart, not one. A single dump is a photograph; three in a row is a movie, and the movie is what tells you whether a thread is stuck (same frame every time) or merely busy (different frames, it's making progress). This one habit separates people who diagnose hangs in minutes from people who stare at a wall of stacks. They also read thread states first, not stack contents: a hundred threads all BLOCKED on the same monitor is a lock convoy story that the stacks merely confirm.

One power move. When a service "hangs" but CPU is near zero, the thread dump almost always shows a fleet of threads parked WAITING on the same connection pool or executor queue, the smoking gun for pool exhaustion, which no amount of profiling would have found because nothing was running.

Its blind spot. It sees threads, not throughput. It cannot tell you a thread is slow, only what it is doing at the instant of the snapshot; a method that is genuinely CPU bound and correct looks identical to one caught mid catastrophe. And it says nothing about memory.

Heap dumps + Eclipse Memory Analyzer (MAT), the autopsy.

What it is. A heap dump is a complete snapshot of every object on the heap and every reference between them. MAT is the tool that makes that snapshot navigable: it computes retained size (how much memory would be freed if this object died) and the dominator tree (who is ultimately responsible for keeping what alive), and it runs a "leak suspects" report that points at the biggest retainers automatically.

How a staff engineer actually uses it. They ignore shallow size and live entirely in retained size and the dominator tree. The object using the most memory is rarely the villain, the villain is the one small object (a static cache, a listener list, a thread local) whose single reference is retaining a giant graph underneath it. MAT's dominator tree walks you straight up the retention chain to that reference. The staff question is never "what is big" but "what is keeping the big thing alive, and why hasn't it let go."

One power move. Capturing the heap dump automatically at the moment of OutOfMemoryError (see setup below) gives you the crime scene exactly as it died, instead of a dump you took afterward when the evidence has already shifted.

Its blind spot. It is a single frozen moment. It shows you what is retained but not the allocation history that produced it, you can see a million retained by a cache, but not the code path that put them there over the last hour. Pair it with an allocation profiler to close that gap.

GC logs, the collector's flight log.

What it is. A structured, timestamped record of every garbage collection event: what triggered it, how long it paused the application, how much it reclaimed, and how the generations moved. Modern JVMs emit this through unified logging (the family) at negligible overhead.

How a staff engineer actually uses it. As the first thing they turn on and the last thing they turn off, GC logging is nearly free and answers a disproportionate share of latency questions. They read it for two numbers above all: pause duration (is the collector stopping the world long enough to matter for our SLO?) and frequency (are collections so frequent that allocation pressure is the real story?). A rising old generation floor across successive collections is the classic signature of a leak, visible in the log long before the OutOfMemoryError.

One power move. Correlate GC pause timestamps against your latency tail alerts. When p99 spikes line up one for one with GC pauses, you have proven the collector is the cause and can stop hunting through application code entirely.

Its blind spot. GC logs tell you the collector is working hard; they do not tell you which code is generating the garbage. They diagnose the symptom precisely and the cause not at all, for cause you go to an allocation profile.

JDK Flight Recorder + JDK Mission Control, the always on black box.

What it is. JFR is a profiling and event collection engine built into the JVM, designed to run continuously in production at very low overhead. It records CPU samples, allocation, lock contention, GC, exceptions, I/O, and more into a single recording file. JDK Mission Control (JMC) is the GUI that reads those recordings.

How a staff engineer actually uses it. As a black box recorder that is already running before the incident, configured to keep a rolling window so that when something goes wrong, the evidence for the moments before the alert is already captured. This is the single biggest leverage tool for production performance work precisely because it defeats the fundamental problem of every snapshot tool: by the time you attach, the interesting moment is over. JFR was already watching.

One power move. One recording answers questions that would otherwise take four separate tools, you can pivot from "CPU is high" to "because of allocation" to "in this method" to "which is triggering GC that causes the pauses" without attaching anything new, because JFR captured all of those event streams together with correlated timestamps.

Its blind spot. It is sampling based for CPU, so extremely short lived or rare events can slip between samples, and its allocation view is statistical rather than a complete census. For a total allocation accounting you drop to async profiler; for exact object retention you go to a heap dump.

async profiler, the flame graph that tells the truth.

What it is. A low overhead sampling profiler that produces flame graphs for CPU time and, separately, for allocation. Because it samples using OS/CPU level mechanisms, it avoids the "safepoint bias" that makes naive Java profilers systematically blame the wrong methods.

How a staff engineer actually uses it. They read a flame graph by width, at the top. Width is time (or allocation volume); the top of each tower is where the work actually happens. The instinct to read top to bottom like a stack trace is exactly wrong, you scan left to right for the widest plateaus, because those are where your program spends itself. For an allocation mystery, they switch it to allocation mode and the same visual grammar now shows where garbage is born, which is the missing half of every GC log investigation.

One power move. Running it in allocation mode turns "the GC logs say we allocate 2 GB/s" into "and here is the exact method doing it", closing the loop that GC logs alone can never close.

Its blind spot. Sampling means it shows you the common case, not the rare one. A pathological path that fires once an hour and causes an outage may never appear in the flame graph at all. Profilers are for the steady state; the tail belongs to JFR events and logs.

JMH, the only honest way to benchmark.

What it is. The Java Microbenchmark Harness: a framework, built by the JDK team, for measuring small pieces of code correctly. It exists because naive Java benchmarks lie, the JIT will warm up, inline, and dead code eliminate your benchmark into meaninglessness, and a hand rolled timing loop will happily report that your code runs in zero nanoseconds because the compiler proved the result was never used.

How a staff engineer actually uses it. As the mandatory referee for any "I made it faster" claim below the level of a whole request. They know that measuring the JVM means measuring it warm, after the JIT has compiled the hot path, and JMH's warmup iterations exist precisely so the number reflects steady state performance rather than the interpreter. They also treat its blackhole/consume mechanism as non negotiable, because that is what stops the optimizer from deleting the very thing being measured.

One power move. Before optimizing anything, write the JMH benchmark first and watch it fail to show a difference, half of proposed micro optimizations evaporate the moment they're measured warm, saving you from shipping complexity that buys nothing.

Its blind spot. It measures the small and the isolated. A microbenchmark that is faster in a JMH harness can be slower in the real application because of cache effects, allocation pressure, or contention that only appear at scale. Microbenchmarks inform; end to end load tests decide.

The debugger, precision for reproducible logic.

What it is. The JVM speaks a debugging protocol (JDWP) that lets an IDE attach, locally or to a remote process, and inspect exact program state: variable values, the call stack, the contents of any object, evaluated on demand.

How a staff engineer actually uses it. They rarely single step. Stepping is for beginners; the staff moves are conditional breakpoints ("stop only when ", so you skip the 10,000 iterations that work fine and land on the one that doesn't) and field watchpoints ("stop when anyone writes to this field", which finds the mystery mutator you'd never locate by reading code). The debugger is a scalpel for bugs you can reproduce and localize to a thread.

One power move. A field watchpoint on a value that is "somehow getting corrupted" will halt execution at the exact assignment that corrupts it, turning an afternoon of code reading into a thirty second answer.

Its blind spot. It is useless for anything timing dependent. Attaching a debugger changes scheduling, and a breakpoint stops one thread while others run, so the very act of observing a race relocates or hides it. Concurrency bugs are debugged by reasoning and logging, not by breakpoints (see debug.md).

Choosing under pressure.

When the pager goes off, you do not have time to run everything. Match the symptom to the first instrument:
"The service is hung / not responding, but CPU is low." Thread dump first, three times, a few seconds apart. You are looking for threads parked WAITING/BLOCKED on a shared resource, pool exhaustion or a deadlock, both of which the dump names outright. Do not start with a profiler; there is nothing to profile when nothing is running.
"Memory is climbing / we're getting OutOfMemoryError." GC log first to confirm the shape (a rising old gen floor across collections = leak, not just a small heap), then a heap dump into MAT and straight to the dominator tree. The GC log tells you whether it's a leak; MAT tells you what is retained.
"Latency has a bad tail, p50 fine, p99 terrible." GC log first, and correlate pause timestamps against the latency spikes. If they line up, it's the collector and you're now in a tuning/allocation problem. If they don't, reach for JFR to find the intermittent stall that isn't GC.
"It's just slow / CPU is pinned." A CPU flame graph (async profiler or JFR). Read it by width at the top, find the widest plateau, and that is where the time goes. Resist theorizing about the cause first, the flame graph will tell you, and it is very often not where you guessed.

The meta move: in every one of these, the first instrument is chosen to confirm which layer the problem lives in (threads, heap, collector, CPU) before spending any effort inside a layer. Misdiagnosing the layer is how people lose hours.

Setup that pays rent.

The incident is not the time to add logging. Everything below is configured before you need it, so that when the pager fires the evidence is already waiting for you. This is the single highest leverage habit in JVM operations, and it is almost entirely about defeating the snapshot problem: snapshot tools can only capture the present, so the interesting past must have been recorded in advance.
Dump the heap automatically on OutOfMemoryError. The JVM can be told to write a full heap dump at the instant it runs out of memory. This captures the crime scene as it died, the single most valuable artifact for a leak investigation, instead of a dump you scramble to take afterward when the graph has already changed. Configure the dump path to point at storage with room for a full heap. This is table stakes; there is no excuse for a production JVM without it.
Keep GC logging on, always, with rotation. Unified GC logging ( and friends) costs almost nothing and is the first thing you'll read in half of all incidents. Turn it on with file rotation so it's continuously available and self limiting. A production JVM with GC logging off is one that has thrown away the answer to its most common question.
Run JFR as a rolling always on recording. Configure Flight Recorder to run continuously with a bounded rolling buffer, so that at any moment you have the last chunk of history, CPU, allocation, locks, GC, already captured. This is what lets you investigate the moments before an alert instead of only the moments after you attach. It is the closest thing the JVM has to an aircraft black box, and the overhead is designed to be acceptable in production.
Fail the build on the bugs a machine can find. Wire warnings, plus a static analyzer (Error Prone and/or SpotBugs), into CI as build failures, not advisory noise. The cheapest possible bug is the one the compiler or analyzer refuses to let merge, null dereference patterns, broken equals/hashCode contracts, format string mismatches, resource leaks. Every one caught here is one you never debug in production.
Standardize how you take dumps and recordings. Have the jcmd invocations for a thread dump, a heap dump, and a JFR dump written down in the runbook before the incident, tested against your actual deployment (containerized JVMs need the command to run in the right namespace/pid). Fumbling jcmd syntax while the site is down is a self inflicted wound.
Make heap dumps retrievable. A heap dump of a large production JVM can be many gigabytes. Decide in advance where it lands and how you get it off the box, because discovering during an outage that the dump filled the disk, or that you can't copy a 10 GB file out of a locked down container, turns one incident into two.

The pattern behind all six: pre instrument the runtime so that history exists. The engineers who resolve JVM incidents fastest are almost never the ones with the deepest live debugging reflexes, they're the ones whose JVMs were already recording the answer before anyone asked the question.

See also.
concepts.md, the concepts ladder these tools operate on.
debug.md, the staff level debugging playbook that puts these instruments to work.
L07: Concurrency, threads, executors, and futures and L08: The Java Memory Model, where the thread dump and reasoning over breakpoints discipline pay off.
L09: The JVM, runtime, memory, and garbage collection, the runtime internals behind heap dumps and GC logs./garbage collection/ index.md and./profiling benchmarking/ index.md, cross language deep dives on the collector and on measuring correctly.


Part 18. Dictionary.

Java, Language and JVM: Exhaustive Glossary.

Alphabetically sorted. Every term defined plainly. Brief examples where they clarify. Version specific limits (heap sizes, module counts, etc.) are intentionally kept qualitative, verify current numbers in the official JDK release notes and JEP index.

A.

Abstract class, A class declared with the abstract keyword that cannot be instantiated directly; it exists to be subclassed. It may contain a mix of concrete and abstract (body less) methods, unlike an interface which (before default methods) could only declare contracts. Use an abstract class when subclasses genuinely share state or partial implementations.

Access modifier, A keyword that controls the visibility of a class, field, method, or constructor: public (everywhere), protected (same package + subclasses), package private (no keyword, same package only), and private (declaring class only). Choosing the most restrictive modifier that still works is the core of encapsulation.

Atomic, An operation or variable that completes as an indivisible unit with respect to other threads. The java.util.concurrent.atomic package provides classes such as AtomicInteger and AtomicReference that use CPU level compare and swap instructions to allow lock free thread safe updates. An atomic read modify write on these classes cannot be interleaved with another thread's operation on the same variable.

AutoCloseable, An interface in java.lang with a single method. Any class implementing it can be used in a try with resources block, guaranteeing close is called even if an exception is thrown. Closeable (used by I/O streams) is a more specific subtype that restricts the thrown type to IOException.

Autoboxing, The automatic conversion the compiler inserts between a primitive type and its corresponding wrapper class. Writing causes the compiler to emit, the primitive int is "boxed" into an Integer object. The reverse (wrapper to primitive) is called unboxing; both carry a small runtime cost and can produce surprising NullPointerExceptions when unboxing a null wrapper.

B.

Bounded type parameter, A generic type variable constrained with extends or super. limits T to types that implement Comparable, allowing the method body to call compareTo. An upper bound (extends) restricts what types may be passed in; a lower bound (super) restricts in the opposite direction and appears mainly in wildcard positions.

Bytecode, The platform neutral binary instruction set produced by the Java compiler (javac) and stored in files. The JVM interprets or JIT compiles bytecode at runtime rather than executing it directly on the CPU. Because bytecode is standardized, languages other than Java (Kotlin, Scala, Groovy) can compile to bytecode and run on the same JVM.

C.

Callable, A functional interface in java.util.concurrent similar to Runnable but with a return value and the ability to throw a checked exception. A Callable is typically submitted to an ExecutorService, which returns a to retrieve the result later.

Checked exception, An exception that the compiler requires you to either catch or declare in the method signature with throws. All exceptions that extend Exception but not RuntimeException are checked (e.g., IOException, SQLException). The intent is to force callers to acknowledge recoverable error conditions, though in practice many developers find them verbose and work around them.

Class, The fundamental unit of object oriented structure in Java. A class definition specifies fields (state), methods (behavior), and constructors. Every object is an instance of exactly one class (though it satisfies the types of all its superclasses and interfaces). The class keyword introduces the declaration; new creates instances.

Class loader, A JVM subsystem responsible for finding files or bytecode in other sources (JARs, network, generated code) and defining the corresponding Class objects in the JVM's method area. The three built in loaders form a delegation hierarchy: bootstrap (core JDK classes), platform (formerly extension), and application (classpath). Custom class loaders power hot reload frameworks, OSGi containers, and application servers.

Classpath, The search path the JVM and compiler use to locate files and JARs at runtime. Specified via the / flag or the CLASSPATH environment variable. The classpath model is flat and unordered, which causes the infamous "JAR hell" of conflicting versions; the module system introduced in Java 9 addresses this with explicit module declarations.

Closure, In Java's context, an anonymous class or lambda that "closes over" variables from its enclosing scope. Because Java closures do not capture a mutable cell, the captured variable must be effectively final (the compiler rejects anything else). True mutable closures can be approximated by capturing a single element array or an AtomicReference.

Collector, A terminal Stream operation strategy defined by the Collector interface, used with. Built in collectors in Collectors cover grouping (groupingBy), partitioning (partitioningBy), joining (joining), counting, averaging, and more. You can compose collectors or write a custom one by supplying supplier, accumulator, combiner, and finisher functions.

Collections Framework, The unified architecture in java.util for representing and manipulating groups of objects. Core interfaces: Collection, List, Set, Queue, Deque, Map. Key implementations: ArrayList, LinkedList, HashSet, TreeSet, HashMap, TreeMap, ArrayDeque, PriorityQueue. Utility operations live in Collections (sort, shuffle, unmodifiable views) and Arrays.

CompletableFuture, A class in java.util.concurrent that implements both Future and CompletionStage, allowing asynchronous pipelines to be composed without blocking. Methods like thenApply, thenCompose, and thenCombine chain stages; exceptionally and handle deal with errors. Unlike a plain Future, a CompletableFuture can be completed manually and supports non blocking callbacks.

Composition over inheritance, A design principle favoring building behavior by delegating to collaborator objects rather than extending a class hierarchy. Inheritance is a rigid, compile time relationship ("is a"); composition is flexible and testable ("has a"). In Java this often means programming to interfaces and injecting dependencies rather than subclassing concrete classes.

Concurrency, The ability of a program to have multiple computations in progress at the same time, either through true parallelism (multiple CPU cores) or interleaved execution on a single core. Java's concurrency toolkit spans java.util.concurrent, synchronized blocks, volatile, the Fork/Join framework, CompletableFuture, and (from recent JDK releases) virtual threads and structured concurrency.

Constructor, A special method like block invoked with new to initialize an object. A constructor has the same name as the class, no return type, and runs after the object's memory is allocated. Constructors may be chained within a class  or to the superclass; the superclass chain is always called, explicitly or implicitly.

D.

Data race, A concurrency bug where two or more threads access the same memory location concurrently, at least one access is a write, and there is no happens before relationship between them. Java's memory model does not define the behavior of a program containing a data race; you must use volatile, synchronized, or an atomic class to eliminate them.

Default method, A method in an interface that carries a body, introduced in Java 8. Default methods allow interfaces to be evolved (new methods added) without breaking all existing implementors. They are declared with the default keyword; a class can override a default method, and diamond conflict rules specify which default wins when multiple interfaces provide competing defaults.

Dependency graph, In the context of build tools, a directed acyclic graph of all modules/artifacts a project depends on, including transitive dependencies. Maven and Gradle resolve this graph to produce a set of JARs on the classpath. Cycles, version conflicts, and duplicate classes all appear as problems in the dependency graph.

Dynamic dispatch, The runtime selection of which method implementation to call based on the actual (runtime) type of the object, not the declared (compile time) type. Virtual method calls in Java use dynamic dispatch by default; private, static, and final methods do not. Dynamic dispatch is the mechanism that makes polymorphism work.

E.

Effectively final, A local variable or parameter that is never assigned after its initial assignment, even if it lacks the final keyword. The Java compiler allows lambdas and anonymous classes to capture variables that are effectively final (just as they can capture explicitly final ones). Assigning to such a variable after capture is a compile error.

Encapsulation, The practice of hiding internal implementation details behind a public interface so that the internals can change without affecting callers. In Java, encapsulation is enforced through access modifiers: fields are typically private, and public getters/setters (or fluent accessors) control the surface. Records enforce encapsulation by making all fields private and final automatically.

Enum, A special class type declared with enum whose set of instances is fixed at compile time. Enum constants are singletons; the compiler prevents instantiation via new. Enums can carry fields, constructors, and methods, and can implement interfaces. They support switch natively and provide values and valueOf for free. Use enums instead of int constants for type safety.

Equals/hashCode contract, The agreement between and hashCode that must hold for correctness in hash based collections: (1) if then; (2) equals must be reflexive, symmetric, transitive, and consistent; (3) must return false. Violating this contract causes objects to silently disappear from HashMap and HashSet.

Exception, An object representing an abnormal condition thrown with throw and caught with catch. Java's exception hierarchy: Throwable becomes Error (JVM level, generally unrecoverable) and Exception (application level). RuntimeException and its subclasses are unchecked; everything else under Exception is checked. The finally block runs regardless of whether an exception occurred.

Executor, An object that runs Runnable tasks decoupled from the submission mechanism. The Executor interface has a single method. The richer ExecutorService sub interface adds lifecycle management (shutdown, awaitTermination) and submit for Callable tasks. Prefer ExecutorService over raw Thread creation for managed concurrency.

F.

Final, A modifier with three uses: a final variable cannot be reassigned after initialization; a final method cannot be overridden; a final class cannot be subclassed. final fields in an object that is safely published are guaranteed to be visible to other threads without synchronization (per the Java Memory Model).

Functional interface, An interface with exactly one abstract method, which can therefore be the target of a lambda expression or method reference. The annotation asks the compiler to enforce this. java.util.function provides a rich set of standard functional interfaces, and more.

Future, A handle to an asynchronous computation's eventual result. provides get (blocking), cancel, isDone, and isCancelled. Plain Future cannot be completed programmatically or chained; CompletableFuture adds those capabilities. get throws ExecutionException wrapping any exception thrown by the task.

G.

Garbage collection (GC), Automatic reclamation of heap memory occupied by objects that are no longer reachable from any GC root (thread stacks, static fields, JNI references). The JVM provides multiple GC algorithms (Serial, Parallel, G1, ZGC, Shenandoah, check current JDK docs for which are production ready in your release). No GC is guaranteed to run at a specific time; is a hint only.

GC log, A diagnostic log the JVM emits (enabled via JVM flags) recording each garbage collection event: collection type, pause duration, heap before and after, and more. GC logs are essential for tuning pause times and diagnosing OutOfMemoryError. Tools like GCEasy or the JDK's own jhsdb and JMC help visualize them.

Generational hypothesis, The empirical observation that most objects die young ("infant mortality"). Generational GCs exploit this by dividing the heap into a young generation (short lived objects) and an old generation (long lived survivors). Minor GCs collect only the young generation (cheap, frequent); major/full GCs collect the old generation (expensive, less frequent).

Generics, A mechanism for parameterizing classes, interfaces, and methods over types, enabling compile time type safety without casting. is a list that the compiler knows holds Strings. Generics are erased at runtime (see type erasure), so and are the same runtime class. Introduced in Java 5.

Gradle, A build automation tool that uses a Groovy or Kotlin based DSL to define builds. Gradle is the dominant build system for Android and is widely used for JVM projects. It features incremental builds, a rich plugin ecosystem, and a dependency resolution engine. Configuration lives in build.gradle (Groovy) or build.gradle.kts (Kotlin).

H.

Happens before, A formal ordering relationship in the Java Memory Model (JMM). If action A happens before action B, the JVM guarantees that A's effects (memory writes) are visible to B. Key happens before edges: unlock of a monitor becomes subsequent lock of the same monitor; write to a volatile becomes subsequent read of the same variable; becomes any action in the started thread; task completion in an executor becomes retrieval via.

Heap, The region of JVM memory where all objects and arrays live. The heap is managed by the garbage collector and is shared across all threads. Its size is controlled by (initial) and (maximum) JVM flags. Objects that cannot be referenced are eventually collected; those that are referenced indefinitely (memory leaks) grow the live set until OutOfMemoryError.

Heap dump, A snapshot of all objects in the JVM heap at a point in time, captured by tools like jmap, jcmd, or triggered automatically on OutOfMemoryError. Heap dumps are analyzed with tools such as Eclipse MAT or VisualVM to find memory leaks, bloated caches, or unexpected object retention.

I.

Immutability, The property of an object whose observable state cannot change after construction. Truly immutable objects (all fields final, no mutable references exposed) are inherently thread safe and easy to reason about. String, boxed numeric types, and java.time classes are immutable. Records encourage immutability by making fields private and final by default.

Instance, A concrete object created from a class with new. Each instance has its own copy of instance fields. Class (static) fields are shared across all instances. "Instance" and "object" are often used interchangeably; "instance" emphasizes the relationship to a specific class.

Interface, A reference type that declares a contract: a set of method signatures (and optionally constants, default methods, static methods, and private methods). A class implements one or more interfaces, promising to provide concrete implementations for all abstract methods. Interfaces support multiple inheritance of type in Java, whereas classes support only single implementation inheritance.

J.

JIT compilation (Just In Time), The process by which the JVM translates frequently executed bytecode ("hot code") into native machine code at runtime, dramatically improving throughput. The HotSpot JVM uses a tiered strategy: interpreted initially, then compiled by a fast C1 compiler, then recompiled by the optimizing C2 compiler for heavily used methods. JIT compiled code can be deoptimized if assumptions (e.g., class hierarchy) change.

JVM (Java Virtual Machine), The runtime engine that loads, verifies, and executes Java bytecode. The JVM provides a uniform execution environment across operating systems, manages memory (heap and stack allocation, garbage collection), enforces type safety, and offers services like class loading, reflection, and JIT compilation. Popular implementations include HotSpot (the reference), GraalVM, OpenJ9, and Azul Zing.

L.

Lambda, An anonymous function literal introduced in Java 8, used as a concise implementation of a functional interface. is a lambda matching any functional interface with two parameters and a return type compatible with int. Lambdas capture the enclosing scope by reference but only to effectively final variables. Under the hood the compiler uses invokedynamic rather than generating an anonymous class per call site.

M.

Maven, A build and dependency management tool for JVM projects using a declarative XML format (pom.xml). Maven defines a standard build lifecycle (compile, test, package, install, deploy) and resolves dependencies from repositories like Maven Central. It pioneered the concept of a structured dependency coordinate  that Gradle and other tools also adopted.

Method reference, A shorthand notation for a lambda that simply calls an existing method: is equivalent to. Four forms: static method, instance method on a particular object, instance method on an arbitrary object of a type, and constructor.

Module, The unit of encapsulation above the package level, introduced by the Java Platform Module System (JPMS) in Java 9. A module is a named, versioned set of packages with an explicit that declares which packages it exports and which other modules it requires. Modules allow the JDK itself to be decomposed and enable tools like jlink to build minimal runtime images.

Module path, The JVM/compiler search path for module artifacts (JARs with ), specified via. Replaces or supplements the classpath when running modularized applications. JARs on the module path that lack a become "automatic modules"; JARs on the plain classpath form the "unnamed module."

O.

Object identity, The property that distinguishes one object from another regardless of their content. In Java, on reference types tests identity (same heap address), not equality. Two calls produce objects that are equal (equals returns true) but not identical ( returns false). Identity is used by IdentityHashMap and matters for lock semantics (synchronized on an object uses its identity).

Optional, A container type  representing a value that may or may not be present, introduced in Java 8. Intended to replace null returns in API design. Methods include isPresent, get, orElse, map, flatMap, and ifPresent. Avoid using Optional as a field type or method parameter; it is primarily a return type to force callers to handle absence.

P.

Package, A namespace grouping related classes and interfaces, declared at the top of source files with. Packages control the default (package private) visibility of types and members. Conventionally mirrored in directory structure. In the module system, modules export specific packages to control cross module access.

Pass by value, Java always passes arguments by value. For primitive types this means a copy of the value. For objects this means a copy of the reference, the caller's variable and the parameter hold copies of the same pointer. Reassigning the parameter inside a method does not affect the caller's variable, but mutating the object through the parameter does.

Pattern matching, The ability to test an expression against a pattern and, upon a successful match, extract or bind parts of it. Java introduced pattern matching incrementally: instanceof patterns in Java 16, switch patterns in later releases, and record deconstruction patterns. See also: switch expression, sealed class.

PECS (Producer Extends, Consumer Super), A mnemonic for choosing wildcard bounds in generic APIs. Use when a collection produces (is read from as) T; use when a collection consumes (is written to as) T. Example, src produces T, dest consumes T.

Polymorphism, The ability of a single method call or variable to refer to objects of different types and invoke behavior appropriate to the actual type. Java supports subtype polymorphism (a Shape variable holding a Circle) and ad hoc polymorphism (method overloading). Runtime polymorphism (overriding + dynamic dispatch) is the workhorse of object oriented design.

Primitive type, One of the eight built in non object types: boolean, byte, short, int, long, float, double, char. Primitives are stored directly (no object header overhead), live on the stack or inline in arrays/objects, and are passed by value. They cannot be null, cannot be used as generic type arguments, and require boxing to be stored in collections.

R.

Record, A concise immutable data carrier declared with record, introduced as a standard feature in Java 16. automatically generates a canonical constructor, accessors (x, y), equals, hashCode, and toString. Records cannot extend classes (they implicitly extend java.lang.Record) but can implement interfaces. Custom compact constructors allow validation without boilerplate.

Reference type, Any type that is not a primitive, classes, interfaces, arrays, enums, records, and annotations. Variables of reference type hold a reference (pointer) to an object on the heap, or null. Assignment copies the reference, not the object. The JVM tracks references to determine reachability for garbage collection.

Runtime image, A custom, minimal JRE built with the jlink tool by selecting only the JDK modules an application actually needs. The resulting image is self contained, typically smaller than a full JRE, and suitable for container or embedded deployment. Requires that the application (and all dependencies) be fully modularized or placed on the module path.

S.

Safe publication, Making an object visible to other threads in a way that guarantees they see a fully constructed state. An object is safely published by: storing it in a volatile field, storing it in an AtomicReference, storing it in a properly synchronized field, or publishing it in a final field of a properly constructed object. Publishing through a non synchronized field can expose a partially constructed object.

Sealed class, A class or interface that restricts which other classes may extend or implement it, declared with sealed and a permits clause (Java 17+). means no other class may extend Shape. Sealed classes work with pattern matching in switch to enable exhaustiveness checks at compile time, bringing algebraic data type safety to Java.

Semantic versioning, A versioning scheme (MAJOR.MINOR.PATCH) where: incrementing MAJOR signals breaking API changes, incrementing MINOR signals backward compatible new features, and incrementing PATCH signals backward compatible bug fixes. Maven and Gradle dependency resolution uses semantic versioning conventions to express compatibility ranges, though enforcement relies on discipline rather than tooling.

Stack, Per thread memory storing method activation frames (local variables, operand stack, return address). When a method is called, a frame is pushed; when it returns, the frame is popped. Stack memory is not garbage collected, it is reclaimed automatically on frame pop. A StackOverflowError occurs when recursion (or infinite mutual calls) exceeds the stack depth. Unlike the heap, the stack is not shared between threads.

Static, A modifier meaning "belonging to the class rather than any instance." Static fields are shared across all instances; static methods can be called without an object; static nested classes do not hold a reference to the enclosing instance. Static initializers  run once when the class is loaded. Static members cannot access instance fields or this.

Stream, A lazy pipeline over a sequence of elements, introduced in Java 8 via java.util.stream. Streams support intermediate operations (filter, map, sorted, distinct, limit) that transform the pipeline and terminal operations (collect, forEach, reduce, count, findFirst) that trigger execution. Streams are not data structures, they do not store elements, and are consumed once. Parallel streams split work across the common fork join pool.

Structured concurrency, A paradigm (incubating/preview in recent JDK releases, verify current status) where the lifetimes of concurrent subtasks are scoped to a block: all tasks started within a StructuredTaskScope are guaranteed to complete (or be cancelled) before the block exits. This mirrors structured programming's guarantee that control always returns from a called block, making concurrent code easier to reason about and debug.

Switch expression, An extension of the traditional switch statement (standard in Java 14) that produces a value. Arrow label form  eliminates fall through bugs and requires exhaustiveness for expressions. Switch expressions work with sealed classes and pattern matching to provide compile time exhaustiveness checking.

Synchronized, A keyword that makes a block or method mutually exclusive: only one thread may execute within the monitored region at a time. acquires the intrinsic (monitor) lock on lock before entering and releases it on exit. Instance method synchronization uses this as the lock; class method synchronization uses the Class object. Synchronization also establishes happens before edges.

T.

Text block, A multi line string literal introduced in Java 15 (standard), delimited by triple double quotes. Leading indentation is automatically stripped based on the position of the closing. Text blocks simplify embedding JSON, SQL, HTML, or other structured text in source code without escape sequences. Line endings are normalized to.

Thread pool, A managed collection of worker threads that pick up tasks from a queue, avoiding the overhead of creating and destroying threads for each task. creates a pool of n threads. Thread pools bound resource usage, improve throughput for short tasks, and allow back pressure via bounded queues. The Fork/Join pool is a specialized work stealing pool used by parallel streams and CompletableFuture.

Try with resources, A try statement that declares one or more resources (variables of AutoCloseable type) in its header; the JVM guarantees each resource's close method is called when the block exits, whether normally or via exception. Suppressed exceptions (from close when another exception is already in flight) are attached to the primary exception and accessible via getSuppressed.

Type erasure, The process by which the Java compiler removes generic type information from bytecode, replacing type parameters with their bounds (or Object if unbounded). At runtime, and are both just List. This preserves binary compatibility with pre generics code but prevents generic type information from being inspected via reflection and prohibits certain patterns (e.g., ).

U.

Unchecked exception, An exception that the compiler does not require you to catch or declare: all subclasses of RuntimeException (e.g., NullPointerException, IllegalArgumentException, IndexOutOfBoundsException) and Error. Unchecked exceptions represent programming errors or unrecoverable JVM conditions. Modern APIs often prefer unchecked exceptions to avoid the verbosity burden of checked exceptions.

V.

Var, A type inference keyword (introduced in Java 10 for local variables) that lets the compiler infer the variable's type from the initializer. is equivalent to. var is not a type; it cannot be used for fields, parameters, or return types. It reduces verbosity without sacrificing static typing.

Virtual thread, A lightweight thread managed by the JVM rather than the OS, introduced as a standard feature in Java 21 (Project Loom). Virtual threads are cheap enough to create in the millions; they are parked and unparked by the JVM scheduler, which multiplexes them onto a small pool of OS "carrier" threads. They enable blocking style code to scale like async code without callbacks or reactive frameworks.

Volatile, A field modifier guaranteeing that reads and writes to the field are always performed from/to main memory rather than a thread local cache. Writing to a volatile variable happens before every subsequent read of that variable. volatile prevents visibility bugs but does not make compound actions (check then act, read modify write) atomic, use synchronized or atomics for those.

W.

Wildcard, A generic type argument written as, representing an unknown type. accepts a list of any element type (useful for read only code). Upper bounded wildcards  allow reading as T; lower bounded wildcards  allow writing T. Wildcards enable API flexibility without sacrificing type safety; see PECS for the selection rule.

Additional Terms.

Annotation, Metadata attached to code elements (classes, methods, fields, parameters) using syntax, defined as. Annotations can be processed at compile time (annotation processors, e.g., for code generation) or at runtime via reflection. Common built in annotations.

Assertion, A compile time optional runtime check written as. Assertions are disabled by default in production (must be enabled with JVM flag) and are intended for debugging invariants, not input validation. Do not use assertions to validate public API arguments, use IllegalArgumentException instead.

Cast, An explicit instruction to treat a reference or primitive as a different type. A narrowing reference cast that fails at runtime throws ClassCastException. Use instanceof (or pattern matching instanceof) before casting to avoid this. Primitive casts follow numeric widening/narrowing rules defined by the JLS.

Classpath hell (JAR hell), The class of problems arising from the flat, unversioned classpath model: multiple JARs providing the same class, incompatible versions of a library on the classpath, or classes from different loaders that appear identical but are actually distinct. The module system mitigates this through explicit module declarations and strong encapsulation.

Comparable, A functional interface in java.lang declaring. A class implementing Comparable defines its natural ordering, which is used by Collections.sort, Arrays.sort, TreeMap, and TreeSet by default. The contract: compareTo must be consistent with equals (though violations are tolerated with a warning in the Javadoc).

Comparator, A separate ordering strategy for objects, defined by the functional interface. Multiple comparators can be defined for the same class, and they compose via thenComparing. builds a comparator from a key extractor. Prefer Comparator over Comparable when you need alternate or ad hoc orderings.

Concurrency utilities, The classes in java.util.concurrent, java.util.concurrent.atomic, and java.util.concurrent.locks that provide high level concurrency abstractions: thread pools, concurrent collections (ConcurrentHashMap, CopyOnWriteArrayList), synchronizers (CountDownLatch, Semaphore, CyclicBarrier, Phaser), atomic variables, and locks (ReentrantLock, StampedLock, ReadWriteLock).

Constructor chaining, Calling one constructor from another within the same class using, or calling the superclass constructor using. The chained call must be the first statement in the constructor body. Constructor chaining eliminates duplicated initialization logic and ensures the inheritance chain is properly initialized.

ConcurrentModificationException, An exception thrown when a collection is structurally modified while being iterated (e.g., adding or removing elements from an ArrayList inside a for each loop). To avoid it: use an Iterator's remove, use removeIf, use a CopyOnWriteArrayList, or use a concurrent collection.

Daemon thread, A thread marked with that the JVM does not wait for when all non daemon threads have finished. Background services (garbage collector, JIT compiler) run as daemon threads. If only daemon threads remain, the JVM exits, potentially terminating them abruptly, do not use daemon threads for tasks requiring clean shutdown.

Default constructor, A no argument constructor the compiler automatically provides if a class declares no constructors. If any constructor is declared, the default constructor is not generated. The default constructor calls super implicitly, which may fail if the superclass has no no arg constructor.

Delegation, A design pattern in which an object forwards method calls to a collaborator rather than implementing behavior itself. Delegation achieves code reuse without inheritance. Java's standard library uses delegation extensively (e.g., Collections.unmodifiableList wraps a list and delegates all reads while blocking writes).

Dependency injection (DI), A design pattern where an object's collaborators are provided (injected) by an external mechanism rather than created internally. DI decouples objects from their dependencies, making code testable and configurable. In Java, DI frameworks (Spring, CDI, Guice) typically use constructor injection, field injection (via annotations), or setter injection.

Deserialization, The process of reconstructing an object from a byte stream (reverse of serialization). Java's built in serialization (ObjectInputStream) is historically a source of security vulnerabilities (gadget chains enabling remote code execution). Prefer purpose built formats (JSON via Jackson/Gson, Protocol Buffers) over Java's native serialization for new code.

Enclosing class, The outer class that contains a nested class. A non static nested class (inner class) holds an implicit reference to its enclosing instance, allowing it to access the enclosing class's fields and methods. This reference can prevent the enclosing object from being garbage collected; prefer static nested classes when the inner class does not need access to the enclosing instance.

Finalize, A method  inherited from Object that the GC historically called before reclaiming an object. finalize is deprecated and removed in modern JDK releases because its execution is unpredictable and it can resurrect objects. Use Cleaner or try with resources for deterministic cleanup instead.

Fork/Join framework, A work stealing thread pool (ForkJoinPool) designed for divide and conquer tasks. Tasks (ForkJoinTask, RecursiveTask, RecursiveAction) split themselves into subtasks, which idle threads steal and execute. The common pool is used by parallel streams and CompletableFuture. Work stealing minimizes thread idle time in unbalanced workloads.

Generic method, A method with its own type parameter(s) independent of the enclosing class's type parameters. Type parameters are declared before the return type. The compiler typically infers the type argument from the call site.

Inner class, A non static member class defined inside another class. It holds an implicit reference to the enclosing instance (OuterClass.this) and can access the enclosing class's private members. Inner classes cannot declare static members. For most cases, prefer a static nested class to avoid the accidental retention of the enclosing instance.

Instanceof, An operator that tests whether an object is an instance of a given type. Returns false for null. Since Java 16, the pattern matching form binds s in the true branch, eliminating the subsequent cast.

Iterator, An object that traverses a collection one element at a time via hasNext and next. The enhanced for each loop desugars to an Iterator. safely removes the current element during iteration; calling directly from inside a for each throws ConcurrentModificationException.

JDK (Java Development Kit), The full toolkit for developing Java applications, including the compiler (javac), the JVM (java), standard libraries, debugging tools (jdb, jcmd, jmap, jstack, jstat), and documentation generator (javadoc). The JRE (Java Runtime Environment) historically included only the JVM and libraries; modern JDK distributions bundle everything.

JEP (JDK Enhancement Proposal), The formal mechanism for proposing, discussing, and tracking significant changes to the JDK. Each JEP has a number, a status (Draft, Candidate, Proposed to Target, Targeted, Integrated, Completed), and describes motivation, description, and risks. Following JEPs is the best way to track what is experimental, preview, or standard in a given JDK release.

JVM flag, A command line option to the JVM controlling behavior: heap size, GC algorithm, JIT settings, diagnostic output, etc. Flags prefixed are non standard and may change between JDK releases. Always verify flag availability and semantics against the JDK version in use.

Lock, A synchronization mechanism that allows mutual exclusion and condition waiting. The built in intrinsic lock (monitor) is used via synchronized. java.util.concurrent.locks.Lock provides an explicit, more flexible alternative: tryLock, timed lock acquisition, interruptible lock acquisition, and Condition variables for fine grained wait/notify.

Memory leak, A condition where objects remain reachable (and thus not garbage collected) longer than necessary, causing heap growth over time. Common Java memory leaks: static collections that grow unboundedly, inner class instances holding enclosing references, unclosed resources, and listeners that are never deregistered. Heap dumps are the primary diagnostic tool.

Monitor, The per object lock and wait/notify mechanism used by synchronized and /notify/notifyAll. Every Java object has an associated monitor. When a thread enters a synchronized block, it acquires the monitor; other threads block until it is released. Reentrant: the same thread may acquire the same monitor multiple times without deadlock.

Nested class, A class defined inside another class. Four kinds: static nested class (most common; no enclosing reference), inner class (non static; holds enclosing reference), local class (defined inside a method), and anonymous class (local class with no name, used inline). Records and interfaces can have static nested types.

Null, A special literal representing the absence of an object reference. Any reference variable can hold null. Dereferencing null throws NullPointerException. Helpful NPE messages (introduced in recent JDK versions) identify which variable was null. Prefer Optional in return types and / annotations to document nullability intentions.

Object, The root of Java's class hierarchy; every class implicitly extends java.lang.Object if no superclass is declared. Object provides equals, hashCode, toString, clone, finalize, wait, notify, and. Its methods form the baseline contract that all Java objects must honor.

Overloading, Defining multiple methods with the same name but different parameter lists in the same class. The compiler selects the most specific applicable overload at compile time based on the declared types of the arguments (not the runtime types). Overloading is resolved statically; overriding is resolved dynamically.

Overriding, Providing a new implementation of a method inherited from a superclass or interface. The overriding method must have the same signature and a return type that is equal or a subtype (covariant return). Overriding is the mechanism of dynamic dispatch. The annotation asks the compiler to verify that the method actually overrides something, catching typos.

Primitive wrapper, One of eight classes that box a primitive value into an object: Boolean, Byte, Short, Integer, Long, Float, Double, Character. They provide utility methods (parsing, bit manipulation), enable use in generics and collections, and are the targets of autoboxing. Note that Integer.valueOf caches small values (range varies by implementation, check docs); on cached values may return true when you expect false.

Reflection, A runtime API (java.lang.reflect) that allows a program to inspect and manipulate classes, fields, methods, and constructors dynamically. Reflection powers frameworks (Spring, Hibernate, JUnit) but is slow, bypasses access control (with appropriate permissions), and breaks encapsulation. The module system restricts setAccessible unless the module explicitly opens packages.

Runnable, A functional interface with a single method representing a task without a return value. Passed to Thread constructors and. For tasks that return a value or throw checked exceptions, use Callable instead.

Serialization, The process of converting an object's state into a byte stream for persistence or transmission. Classes must implement java.io.Serializable (a marker interface); a serialVersionUID field controls version compatibility. Native Java serialization has significant security and maintainability issues; prefer structured data formats for new code.

String interning, The JVM maintains a pool of unique String literals; is true because both literals refer to the same interned object. creates a new object outside the pool. adds a string to the pool. Generally, rely on equals for string comparison rather than, regardless of interning.

StringBuilder / StringBuffer, Mutable sequences of characters used to build strings efficiently. StringBuilder is not thread safe and is preferred in single threaded contexts; StringBuffer is synchronized. Concatenating strings with in a loop historically created many intermediate objects; modern JDK versions compile loops to use StringBuilder automatically, but explicit StringBuilder is still idiomatic for complex construction.

Superclass, The class a given class directly extends. Java supports single implementation inheritance: each class has at most one direct superclass (defaulting to Object). The super keyword accesses the superclass's members or constructor from a subclass. The full chain of superclasses forms the class hierarchy.

Thread, The unit of concurrent execution in Java. Each thread has its own stack, program counter, and thread local storage. Threads share the heap. The Thread class and Runnable interface are the low level API; prefer ExecutorService and virtual threads for modern code. Thread states: NEW, RUNNABLE, BLOCKED, WAITING, TIMED WAITING, TERMINATED.

Throwable, The root of Java's exception hierarchy. Only Throwable (and its subclasses) can be thrown and caught. Direct subclasses: Error (serious JVM problems, OutOfMemoryError, StackOverflowError) and Exception (application level conditions). Catching Throwable or Error is almost always a mistake.

Type inference, The compiler's ability to deduce a type from context without an explicit annotation. Java supports type inference in generic method calls (since Java 5), diamond operator for constructor type arguments (Java 7), var for local variables (Java 10), and lambda parameter types. Type inference reduces verbosity while preserving static typing.

Unboxing, The automatic conversion from a wrapper object to its corresponding primitive, inserted by the compiler. unboxes the Integer to int. Unboxing a null reference throws NullPointerException. See also: autoboxing.

Unicode, Java's char type and String are based on UTF 16 encoding, with char holding a single 16 bit code unit. Supplementary Unicode characters (those outside the Basic Multilingual Plane) require two char values (a surrogate pair). APIs like and Character.isHighSurrogate handle full Unicode correctly. Text blocks and string formatting use Unicode throughout.
