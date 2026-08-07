# C++17/20 — Modern C++ for Backend Engineers: Exhaustive Dictionary

> Alphabetically sorted glossary of every significant term of art in modern C++. Each entry is defined plainly in 1–3 sentences with a brief example where it clarifies. Version-specific details, library API surface, and compiler conformance are stated qualitatively — verify current figures against [cppreference.com](https://en.cppreference.com/) and your toolchain's conformance page, as they move every release.

---

## A

**ABI (Application Binary Interface)**
The binary-level contract between compiled code: how types are laid out, how functions are called, how names are mangled, how exceptions propagate. C++ has no standard ABI, so code built with different compilers, standard libraries, or even different flags may link successfully and then corrupt memory at runtime.

**Aggregate initialization**
Initializing a class with no user-declared constructors, no private/protected non-static members, no virtual functions, and no base classes (rules vary by standard version) directly from a brace list: `Point p{1, 2};`. C++20 adds designated initializers: `Point p{.x = 1, .y = 2};`.

**Alignment**
The requirement that an object's address be a multiple of some value, reported by `alignof(T)`. The compiler inserts padding inside and after structs to satisfy it. Misaligned access is slow on some architectures and undefined behavior on others.

**`alignas`**
A specifier that raises a type's or object's alignment: `alignas(64) int counter;` forces a counter onto its own cache line. The standard tool for fixing false sharing.

**AddressSanitizer (ASan)**
A compiler-instrumented runtime detector (`-fsanitize=address`) for out-of-bounds access, use-after-free, use-after-return, and leaks. It surrounds allocations with poisoned "redzones" tracked in shadow memory. Roughly 2x slowdown and ~2-3x memory; it only catches bugs on code paths you actually execute.

**Argument-dependent lookup (ADL)**
The rule that unqualified function calls also search the namespaces of their arguments' types. It is why `swap(a, b)` finds a user-defined `swap`, and why `std::` names sometimes resolve in surprising ways.

**Arena allocator**
An allocation strategy that carves objects out of one large pre-allocated block and frees the whole block at once, rather than tracking individual objects. Extremely fast allocation and deallocation, at the cost of no individual frees. See also `std::pmr::monotonic_buffer_resource`.

**`auto`**
A placeholder that deduces a variable's type from its initializer at compile time. It is fully static — nothing like TypeScript's `any` or a dynamic `var`. By default it strips references and top-level `const`, so `auto x = someConstRef;` gives you a mutable copy; use `const auto&` to bind without copying.

**Automatic storage duration**
The lifetime of a local (non-`static`) variable: it is created at its declaration and destroyed when its enclosing scope exits, on every exit path including an exception. Colloquially "on the stack." Allocation is a pointer bump and costs effectively nothing.

---

## B

**Brace initialization / uniform initialization**
Initializing with `{}`: `int x{5};`, `std::vector<int> v{1,2,3};`. It forbids narrowing conversions, which is why it is preferred. The trap: for containers, `{}` prefers an `initializer_list` constructor, so `std::vector<int> v(10, 0)` (ten zeros) and `std::vector<int> v{10, 0}` (the elements 10 and 0) mean different things.

---

## C

**Cache line**
The unit of transfer between memory and CPU cache — 64 bytes on x86-64 and most contemporary ARM. The CPU never fetches a single byte; it fetches the whole line. This is why contiguous data is fast and pointer chasing is slow, and why two threads writing adjacent variables contend (see *false sharing*).

**CTAD (Class Template Argument Deduction)**
A C++17 feature letting you omit template arguments when the compiler can deduce them from the constructor: `std::vector v{1, 2, 3};` deduces `std::vector<int>`. Reduces noise; occasionally deduces something you did not intend.

**Concept (C++20)**
A named, compile-time predicate over types used to constrain a template: `template <std::integral T> void f(T);`. Concepts move constraint failures from deep inside a template instantiation to the call site, converting a wall of errors into "constraint not satisfied."

**`condition_variable`**
A synchronization primitive letting threads wait until notified that some condition may have become true. Always use the predicate overload — `cv.wait(lock, []{ return ready; })` — because spurious wakeups are permitted and a bare `wait` will return without the condition holding.

**`const`**
A qualifier meaning "this cannot be modified through this access path." On a member function (`int size() const;`) it means the function does not modify the object and can be called on `const` instances. Read pointer declarations right-to-left: `const char* p` is a mutable pointer to constant chars; `char* const p` is a constant pointer to mutable chars.

**`const_cast`**
The cast that adds or removes `const`. Removing `const` and then writing through it is undefined behavior if the underlying object is genuinely `const`. Almost always a design smell.

**`constexpr`**
Marks a variable or function as usable in constant expressions, i.e. potentially evaluated at compile time. Unlike `const` (which only means "not modifiable"), `constexpr` is about *when the value is computed*. `consteval` (C++20) forces compile-time evaluation; `constinit` (C++20) requires static initialization without requiring immutability.

**Contracts (C++26)**
Language-level preconditions (`[pre:]`), postconditions (`[post:]`), and `contract_assert`, adopted for C++26. They express and check function-interface invariants with defined violation semantics, unlike C's `assert` macro.

**Control block**
The heap-allocated bookkeeping object behind a `std::shared_ptr`, holding the strong reference count, the weak count, and the deleter. `std::make_shared` allocates the control block and the object together in one allocation; `shared_ptr<T>(new T)` makes two.

**Copy elision**
The compiler omitting a copy or move entirely, constructing the object directly in its destination. Since C++17 it is *guaranteed* for prvalue initialization (returning a temporary), which means the copy/move constructor need not even exist. See also *RVO*.

**Copy constructor / copy assignment**
`T(const T&)` and `T& operator=(const T&)` — the operations that duplicate an object. The compiler generates them implicitly (memberwise) unless you suppress them. In C++, `a = b` for class types calls copy assignment and duplicates the whole object; it does not alias it.

**Core Guidelines**
The C++ Core Guidelines, edited by Bjarne Stroustrup and Herb Sutter — a large body of prescriptive advice for modern C++, partially machine-enforceable via clang-tidy. The reference answer to "what is idiomatic."

---

## D

**Dangling reference / dangling pointer**
A reference or pointer to an object whose lifetime has ended. Using it is undefined behavior. The classic sources: returning a reference to a local, holding an iterator across a reallocation, and a `string_view`/`span` outliving its buffer. It frequently appears to work, which is what makes it lethal.

**Data race**
Two threads accessing the same memory location concurrently, at least one access being a write, with no synchronization between them. In C++ this is **undefined behavior**, not merely a lost update — the compiler may assume no data race exists and optimize on that premise.

**Declaration vs. definition**
A declaration introduces a name and its type (`int f(int);`); a definition additionally provides the body or storage (`int f(int x) { return x; }`). You may declare an entity many times but must define it exactly once (see *ODR*). Headers carry declarations; source files carry definitions.

**`decltype` / `decltype(auto)`**
`decltype(e)` yields the declared type of an expression, preserving references and `const` (unlike `auto`). `decltype(auto)` deduces using those rules, and is the tool for perfectly forwarding a return type.

**Destructor**
`~T()` — the function invoked when an object's lifetime ends. It runs deterministically: at scope exit for automatic objects, at `delete` for dynamic ones, in reverse order of construction, on every exit path including stack unwinding. This determinism is what makes RAII work. Declaring a destructor suppresses the implicit move operations, silently degrading moves into copies.

**Deducing this (C++23)**
An explicit object parameter (`template <typename Self> auto&& value(this Self&& self)`) letting one member function template handle all the `const`/ref-qualified overloads. Removes a large class of boilerplate.

---

## E

**`explicit`**
A specifier that prevents a constructor or conversion operator from being used for implicit conversions. Apply it to any single-argument constructor unless implicit conversion is genuinely intended, or the type will silently convert in surprising places.

**`extern "C"`**
Disables C++ name mangling for a declaration, giving it C linkage so it can be called from C or across an FFI boundary. The foundation of stable plugin and shared-library interfaces, because it avoids depending on the C++ ABI.

**`std::expected` (C++23)**
A vocabulary type holding either a value or an error (`std::expected<T, E>`), with monadic operations (`and_then`, `or_else`, `transform`). The standard's answer to error returns without exceptions — roughly Rust's `Result`.

---

## F

**False sharing**
A performance pathology where two threads write to distinct variables that happen to occupy the same cache line, forcing the line to bounce between cores. Fix by separating them with padding or `alignas(64)`. See also `std::hardware_destructive_interference_size` (C++17, unevenly supported).

**Fold expression (C++17)**
A concise way to apply a binary operator across a parameter pack: `(args + ...)` sums them. Replaces the recursive-template boilerplate that variadic templates previously required.

**Forward declaration**
Declaring that a type exists (`class Widget;`) without defining it, so you can use pointers and references to it without including its header. The primary tool for cutting compile-time coupling. See also *PIMPL*.

---

## H

**Happens-before**
The ordering relation in the C++ memory model that determines which writes a read is guaranteed to see. It is established by synchronization: a release store *synchronizes-with* an acquire load that reads its value, and everything sequenced before the release becomes visible to everything sequenced after the acquire. Without such an edge, concurrent access is a data race.

**Header guard**
An `#ifndef`/`#define`/`#endif` wrapper (or the non-standard but universally supported `#pragma once`) that prevents a header's contents from being textually inserted more than once into a single translation unit, which would otherwise be a redefinition error.

**Hardened standard library**
An implementation mode that adds bounds and precondition checks to standard containers (`vector`, `span`, `string`). Google reported roughly 0.3% runtime overhead and over 1,000 bugs found in deployment. C++26 standardizes hardening.

---

## I

**`if constexpr` (C++17)**
A compile-time branch inside a template: the untaken branch is discarded and never instantiated, so it need not even be valid for the given type. The readable replacement for most SFINAE and tag dispatch.

**Implementation-defined behavior**
Behavior the standard leaves to the implementation but *requires it to document and to choose consistently* — e.g. `sizeof(int)`. Portable code must not assume a particular choice, but the choice is knowable. Contrast *unspecified* and *undefined*.

**`inline`**
Originally a hint to inline a function body; in practice its meaningful effect is to *permit multiple identical definitions across translation units*, which is why function definitions in headers must be `inline` (or be templates or class-body member functions). C++17 extends this to `inline` variables.

**Iterator**
A generalized pointer abstraction for traversing a range. Categories — input, output, forward, bidirectional, random-access, and C++20's contiguous — describe what operations an iterator supports, which determines which algorithms accept it. `std::sort` requires random access, which is why `std::list` provides its own `sort` member.

**Iterator invalidation**
The rule set describing which operations render existing iterators, pointers, and references into a container unusable. A `vector::push_back` that reallocates invalidates all of them; using one afterward is undefined behavior with no diagnostic. Unlike C#, which throws `InvalidOperationException`, C++ says nothing.

---

## L

**Lambda**
An anonymous function object: `[capture](params) { body }`. The capture list is explicit and load-bearing — `[=]` copies, `[&]` captures by reference, and a `[&]` capture that outlives its enclosing scope is a dangling reference and undefined behavior.

**Linker**
The program that combines object files and libraries into an executable, resolving every referenced symbol to exactly one definition. "Undefined reference" means declared-but-never-defined (or you forgot to link the object/library); "multiple definition" means the ODR was violated.

**Lvalue / rvalue / prvalue / xvalue**
Value categories. Roughly: an *lvalue* has identity and cannot be moved from (a named variable); a *prvalue* is a pure temporary; an *xvalue* has identity and can be moved from (the result of `std::move`). `T&` binds lvalues; `T&&` binds rvalues. This taxonomy exists to let the compiler know when it is safe to steal from an object.

---

## M

**Mangling (name mangling)**
The compiler encoding a function's namespace, class, and parameter types into its linker symbol, which is how C++ supports overloading over a linker that only knows flat names. `nm -C` demangles. `extern "C"` disables it.

**`std::memory_order`**
The enumeration controlling the ordering guarantees of atomic operations: `relaxed` (atomicity only, no ordering), `consume` (specified but discouraged — every real implementation strengthens it to `acquire`), `acquire`, `release`, `acq_rel`, and `seq_cst` (the default: one total order all threads agree on). Default to `seq_cst` and weaken only with a benchmark that justifies it.

**Memory model**
The standard's specification of which writes are visible to which reads across threads, defined in terms of happens-before. Its central rule for practitioners: anything not ordered by a synchronization edge is a data race, and a data race is undefined behavior.

**Modules (C++20)**
A replacement for textual `#include` that compiles an interface once and imports its symbols directly, eliminating repeated parsing and macro leakage. Standardized in C++20, implemented by all three major compilers, supported non-experimentally by CMake since 3.28 — and still not the default in 2026, because most third-party libraries ship headers rather than module interfaces.

**`std::move`**
A cast, not an operation. `std::move(x)` is `static_cast<T&&>(x)` — it moves nothing; it merely marks `x` as an rvalue so that overload resolution selects a move constructor or move assignment. Whether anything is actually stolen is up to that constructor.

**Move constructor / move assignment**
`T(T&&)` and `T& operator=(T&&)` — operations that transfer a resource out of a source object rather than duplicating it, turning an O(n) copy into an O(1) pointer transfer. This is what makes value semantics affordable.

**Moved-from state**
The condition of an object after it has been moved from: **valid but unspecified**. You may destroy it or assign a new value to it; you may not assume anything else about its contents. Standard library types generally leave a moved-from object empty, but that is a guarantee only where documented.

---

## N

**`nullptr`**
The typed null pointer literal (type `std::nullptr_t`), introduced to replace `NULL` and literal `0`, which are integers and therefore pick the wrong overload. Dereferencing a null pointer is undefined behavior — not an exception.

---

## O

**ODR (One Definition Rule)**
Exactly one definition of each function, variable, class, or template specialization may exist across the entire program, and all definitions of an entity must be token-for-token identical. Violating it is undefined behavior and the linker is not required to diagnose it — which is why mixing translation units built with different flags or standard versions produces corruption rather than an error.

**Object file**
The compiler's output for one translation unit (`.o`/`.obj`): machine code plus a symbol table marking which symbols it defines and which it merely references, left for the linker to resolve.

**`std::optional`**
A vocabulary type (C++17) holding either a value or nothing. Expresses "may be absent" in the type system without a sentinel or a null pointer. Dereferencing a disengaged `optional` with `*` or `->` is undefined behavior; `.value()` throws instead.

---

## P

**Padding**
Unused bytes the compiler inserts inside and after a struct so every member meets its alignment requirement. It is why `sizeof` a struct usually exceeds the sum of its members' sizes and why reordering fields from largest to smallest often shrinks the struct.

**PIMPL (pointer to implementation)**
An idiom that moves a class's private members into a forward-declared implementation struct held by a `unique_ptr`, so the header exposes no implementation detail. Cuts compile-time coupling and stabilizes the ABI, at the cost of one heap allocation and one indirection.

**Placement new**
`new (address) T(args)` — constructs an object at a caller-supplied address rather than allocating. The mechanism underneath arenas, containers, and `std::optional`. You must call the destructor explicitly; nothing does it for you.

**`std::pmr`**
The C++17 polymorphic memory resource library: allocators chosen at runtime through a `memory_resource` base class, so `std::pmr::vector` can draw from a `monotonic_buffer_resource` (an arena) without changing its type. The standard way to swap allocation strategy without infecting every type signature.

**Preprocessor**
The first compilation phase, which performs pure text manipulation: `#include` splices a file's text in literally, `#define` substitutes tokens, `#ifdef` deletes regions. It has no knowledge of C++ syntax or types, which is why macros are hazardous and why headers behave the way they do.

---

## R

**RAII (Resource Acquisition Is Initialization)**
C++'s central idiom: bind a resource's lifetime to an object's lifetime — acquire in the constructor, release in the destructor — so the language's guaranteed destruction handles cleanup on every exit path, including exceptions. Unlike C#'s `using`/`IDisposable` or Go's `defer`, which the *caller* must remember, RAII is enforced by the *type*.

**Reference (`T&`)**
An alias for an existing object. It cannot be null, cannot be reseated after initialization, and requires no dereference syntax. Use a reference for "definitely present, borrowed"; use a pointer for "may be absent or may be rebound."

**Reflection (C++26)**
Static, compile-time introspection of program entities, adopted for C++26 — described by Herb Sutter as the biggest addition since templates. It lets C++ describe itself and generate code at compile time, replacing a generation of macro and template metaprogramming hacks.

**`reinterpret_cast`**
The cast that reinterprets a bit pattern as another type. It makes almost no guarantees and is the usual way people violate strict aliasing. For type punning, use `std::bit_cast` (C++20) or `memcpy`.

**Rule of Zero / Three / Five**
*Zero:* design classes that own no raw resources, so the compiler generates all special members correctly — the goal. *Three:* if you define a destructor, copy constructor, or copy assignment, you probably need all three. *Five:* with move semantics, the set is destructor, copy constructor, copy assignment, move constructor, move assignment.

**RVO / NRVO (Return Value Optimization)**
Constructing a returned object directly in the caller's storage instead of copying it. Since C++17, RVO for prvalues is guaranteed by the standard; NRVO (returning a *named* local) remains an optional optimization that compilers usually perform.

---

## S

**SFINAE ("Substitution Failure Is Not An Error")**
The rule that an invalid substitution during template argument deduction removes a candidate from overload resolution rather than erroring. It was the pre-C++20 mechanism for constraining templates (usually via `std::enable_if`), it is notoriously unreadable, and concepts replace it. Learn to recognize it; do not write new code with it.

**`std::shared_ptr`**
A smart pointer implementing shared ownership via an atomic reference count in a heap-allocated control block; the object is destroyed when the last owner goes away. It is not garbage collection: reference cycles never reach zero and leak, which is what `std::weak_ptr` exists to break. The atomic refcount is a real cost — prefer `unique_ptr` unless ownership is genuinely shared.

**`std::span` (C++20)**
A non-owning view over a contiguous sequence: a pointer and a length. It makes zero-copy APIs natural and makes dangling easy — unlike C#'s `Span<T>`, nothing tracks the underlying buffer's lifetime for you.

**Special member functions**
The six operations the compiler can generate: default constructor, destructor, copy constructor, copy assignment, move constructor, move assignment. Their implicit generation is governed by interlocking rules — notably, declaring a destructor suppresses the implicit move operations, silently turning moves into copies.

**Stack unwinding**
The process by which a thrown exception propagates outward, destroying every automatic object in each abandoned scope in reverse construction order. It is the mechanism that makes RAII exception-safe. A destructor that throws during unwinding calls `std::terminate`, which is why destructors must not throw.

**Static storage duration**
The lifetime of globals, namespace-scope variables, and `static` locals: the whole program run. Initialization order across translation units is unspecified, which is the "static initialization order fiasco"; function-local statics are initialized on first use and are thread-safe since C++11.

**`std::string_view` (C++17)**
A non-owning view over a character sequence — a pointer and a length, with no allocation and no null-terminator guarantee. Ideal for parameters that only read a string. The trap: binding one to a temporary (`std::string_view sv = get_string();`) dangles immediately.

**Strict aliasing**
The rule that an object may only be accessed through an lvalue of its own type (or a few permitted exceptions like `char`/`std::byte`). Violating it via `reinterpret_cast` is undefined behavior, and optimizers rely on the rule heavily. Use `memcpy` or `std::bit_cast` instead.

**Symbol visibility**
Whether a symbol in a shared library is exported to consumers. `-fvisibility=hidden` plus explicit export annotations shrinks the dynamic symbol table, speeds up loading, and prevents accidental ABI surface. Default-visible symbols are a common source of ODR collisions between libraries.

---

## T

**Template**
A pattern from which the compiler generates code, once per distinct set of template arguments. `std::vector<int>` and `std::vector<Widget>` are unrelated types with separately generated machine code. This is *instantiation*, not erasure (TypeScript) and not shared-code generics (C#), and it explains both the performance and the build-time cost.

**Template instantiation**
The act of the compiler generating a concrete class or function from a template for specific arguments. Because it needs the full definition, templates must live in headers. Because it happens per-type, it inflates compile time and binary size — and because errors surface at instantiation rather than at the call site, unconstrained templates produce infamous error cascades.

**Thread-local storage**
Storage duration where each thread gets its own instance of a variable, declared `thread_local`. Useful for per-thread caches and buffers; access is slightly more expensive than a plain global, and destruction happens at thread exit.

**ThreadSanitizer (TSan)**
A runtime data-race detector (`-fsanitize=thread`) that tracks happens-before relations across memory accesses. Roughly 5–15x slowdown, cannot be combined with ASan, and only detects races on interleavings that actually execute — a clean TSan run is evidence, not proof.

**Translation unit (TU)**
The actual unit of C++ compilation: one source file after preprocessing, meaning the file plus the full recursive text of every header it includes — often hundreds of thousands of lines. The compiler sees exactly one TU at a time and knows nothing about any other file in your project.

**Trivially copyable**
A type that can be correctly duplicated with `memcpy` — no user-provided copy/move operations, no virtual functions, trivial destructor. Such types are cheap to pass by value and are the ones worth passing by value rather than by `const&`.

---

## U

**UBSan (UndefinedBehaviorSanitizer)**
A family of cheap runtime checks (`-fsanitize=undefined`) for signed overflow, misaligned access, invalid casts, null dereference, and more. Low enough overhead that some projects ship it in production with `-fsanitize-trap`.

**Undefined behavior (UB)**
Behavior for which the standard imposes **no requirements whatsoever**. Operationally, the optimizer treats UB as a premise it may assume is false: if you dereference a pointer and then test it for null, the compiler may delete the test. This is why UB deletes code, propagates backwards, and produces "works at `-O0`, breaks at `-O2`." C++26 reduces the surface by making reads of uninitialized locals erroneous rather than undefined.

**`std::unique_ptr`**
A smart pointer expressing exclusive ownership, move-only, with zero space or time overhead over a raw pointer for the default deleter. The correct default for owning a heap object. Construct with `std::make_unique`.

**Unspecified behavior**
Behavior where the standard permits several outcomes and does not require the implementation to document its choice — e.g. the order of evaluation of function arguments. The program remains well-formed; you simply cannot rely on which outcome occurs. Distinct from *implementation-defined* (documented) and *undefined* (no requirements at all).

**Usage requirements (CMake)**
Properties a target propagates to its consumers — include directories, compile definitions, compile features, link libraries — declared `PUBLIC` (used by me and my consumers), `PRIVATE` (used only by me), or `INTERFACE` (used only by my consumers). Getting these right is the whole of modern CMake; directory-scoped legacy commands leak globally and defeat it.

---

## V

**Value semantics**
The rule that a variable *is* an object, not a handle to one, so assignment and parameter passing copy. This is the single deepest divergence from C#/Java/TypeScript, where class-typed variables are references. It is why C++ needs copy constructors, move semantics, and `const&` parameters at all.

**`std::variant`**
A type-safe tagged union (C++17) holding exactly one of a fixed set of alternatives. Visit it with `std::visit`. The compile-time-closed alternative to virtual dispatch: no heap allocation and no vtable, at the cost of a fixed alternative set.

**`std::vector`**
The default sequence container: contiguous storage, amortized O(1) `push_back`, random access. It outperforms `std::list` and `std::map` on many workloads where asymptotic complexity predicts otherwise, because contiguity and prefetching dominate at realistic sizes.

**`std::vector<bool>`**
A specialization that packs bits and therefore is *not* a container of `bool` — `operator[]` returns a proxy object rather than a `bool&`, so `auto` deduces the proxy, you cannot take a real reference or pointer to an element, and generic code silently misbehaves. A widely acknowledged standard-library mistake; use `std::vector<char>`, `std::bitset`, or `std::deque<bool>` instead.

**Virtual function / vtable**
A function dispatched on the object's dynamic type, implemented via a per-class table of function pointers reached through a hidden pointer in each polymorphic object. Cost: one indirection, an inlining barrier, and 8 bytes per object. A class used polymorphically needs a `virtual` destructor, or `delete` through a base pointer is undefined behavior.

**`volatile`**
Tells the compiler not to optimize away accesses to an object, for memory-mapped I/O and signal handlers. **It is not a threading primitive in C++**: it provides no atomicity and no ordering. This is a genuine trap for people arriving from C# or Java, where `volatile` does carry acquire/release semantics. Use `std::atomic`.

---

## W

**`std::weak_ptr`**
A non-owning observer of a `shared_ptr`-managed object that does not contribute to the strong count. Call `.lock()` to attempt to obtain a `shared_ptr`, which fails if the object is gone. Its main jobs: breaking reference cycles and safely observing caches.

---

## Z

**Zero-cost abstraction**
The design principle that an abstraction should cost no more than the equivalent hand-written code, and that you do not pay for what you do not use. Templates, RAII, and `unique_ptr` largely deliver on it. Exceptions and virtual dispatch deliver on it conditionally — hence "zero-cost when not thrown" and the ongoing arguments about both.

---

*Last updated: 2026-07-16. C++23 is ISO/IEC 14882:2024; C++26 was declared technically complete by WG21 in March 2026 and is in ISO ballot. Verify library API surface, version-specific behavior, and compiler conformance against [cppreference.com](https://en.cppreference.com/) and your toolchain's status page, as they evolve every release.*
