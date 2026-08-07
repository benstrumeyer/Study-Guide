# Templates, auto, and Concepts
> **A template is not code**: it is a pattern the compiler stamps out once per type combination, type-checked only at the moment of stamping — which is why C++ generics are faster than C#'s, and why their errors are so much worse.

**Tier:** Novice  ·  **Lesson handle:** Write a generic function that works on any container, first unconstrained, and trigger a deliberate misuse to read the resulting instantiation error in full — then constrain it with a C++20 `concept` and compare the error message you now get.

---

## Intuition

Think about how a machine shop makes parts, versus how a rental shop lends them.

**The rental shop (C# generics).** There is one physical wrench on the shelf. It has an adjustable jaw. When you show up, the clerk checks your paperwork — *"this wrench fits hex bolts; do you have hex bolts?"* — and if the paperwork is in order you take the same wrench everyone else takes. One wrench. One inspection, done once, at the shelf, before anyone borrowed anything. If your paperwork is wrong, the clerk stops you at the counter with a clear reason. The wrench is slightly slower than a purpose-built one because the adjustable jaw has play in it.

**The machine shop (C++ templates).** There is no wrench. There is a *drawing* of a wrench, with the jaw dimension left blank. You bring in a bolt. The shop reads the drawing, fills in the blank with your bolt's dimensions, and mills a brand-new wrench for exactly that bolt. It fits perfectly and has zero play — it is as good as a wrench hand-forged for the job, because that is what it is. Bring a different bolt, get a different wrench, milled fresh.

But notice what the machine shop does *not* have: a clerk at the counter. Nobody checks your bolt against the drawing. The shop just starts milling. If your "bolt" is a rubber duck, the machinist gets halfway through step 14 of the drawing, discovers he cannot thread a rubber duck, and hands you a 400-line incident report describing exactly which sub-operation of which sub-assembly failed. The report is technically complete and useless, because it describes the failure at the milling machine, not at the front door where you handed over a duck.

**Concepts (C++20) hire the clerk.** The drawing now carries a spec sheet — *"input must be a bolt: threaded, rigid, hex head."* Someone reads it at the counter. Duck? Rejected in one line, at the door, before a single chip is cut. The wrench you get is still milled to order, still zero-play. You just get told at the counter when you are wrong.

Map it:

- **The drawing with a blank** is a template.
- **Milling a wrench** is *instantiation* — the compiler generating a distinct function or class per type combination.
- **The custom wrench with no play** is why templates are as fast as hand-written code.
- **No clerk** is compile-time duck typing: the template compiles against whatever type happens to support the operations it uses.
- **The 400-line incident report** is the classic template error.
- **The spec sheet** is a `concept`.

And the last piece of the analogy, the one with a real cost: the machine shop's floor fills up with wrenches. Every distinct bolt you bring produces another physical wrench. That is code bloat, and it is what you pay for the zero play.

---

## What's actually happening

### Instantiation is code generation

```cpp
template <typename T>
T max_of(T a, T b) { return a > b ? a : b; }
```

That is not a function. No machine code exists for it. It is a recipe sitting in the compiler's memory. Call it:

```cpp
max_of(3, 7);        // compiler generates: int    max_of(int, int)
max_of(3.5, 7.5);    // compiler generates: double max_of(double, double)
max_of(a, b);        // compiler generates: Widget max_of(Widget, Widget)
```

Three separate functions in your binary, with three separate symbols (after name mangling — this is why `nm` output is unreadable). Each is compiled as if you had hand-written it for that type. `max_of(int, int)` compiles to a `cmp` and a `cmov`; there is no indirection, no boxing, no vtable, nothing to inline through. It is exactly the code you would have written by hand.

`std::vector<int>` and `std::vector<Widget>` are, in the same way, **unrelated types**. Not two instances of one generic type — two distinct types, with distinct machine code, no common base, no relationship the language recognizes. You cannot pass a `vector<int>` where a `vector<double>` is expected, and there is no `vector<?>` that both satisfy.

### Why templates live in headers

This follows directly and is the single most practical consequence.

To instantiate `max_of<Widget>`, the compiler needs the **full body** of `max_of` at the point of the call. Recall L01: a translation unit is one `.cpp` plus its included text, compiled in total isolation. If `max_of`'s body lives in `max.cpp` and you call it from `main.cpp`, the compiler processing `main.cpp` has never seen the body. It cannot generate the code. The call compiles to a reference to a symbol nobody ever defined, and the *linker* tells you — `undefined reference to 'Widget max_of<Widget>(Widget, Widget)'`.

So: **template definitions go in headers.** Not declarations — full definitions. This is not a style choice, it is forced by the compilation model, and it explains:

- Why the STL is enormous headers and nearly no `.cpp` files.
- Why heavy template use destroys your build times (every TU re-parses and re-instantiates the same templates).
- Why the ODR does not fire when twenty translation units each instantiate `vector<int>`: template instantiations are implicitly `inline`-like, and the linker is required to merge identical ones and pick one.

(The `.tpp`/`-inl.h` convention — put the definitions in a separate file and `#include` it at the bottom of the header — is cosmetic. It is still textual inclusion. There is also `extern template`, which lets you explicitly suppress instantiation in most TUs and force it in one, as a build-time optimization. Neither changes the rule.)

### The deep contrast: C# generics, TypeScript generics, C++ templates

This is the section to actually absorb, because your instincts here are wrong in a specific and consequential way.

**TypeScript generics are erased.** `function f<T>(x: T): T` becomes `function f(x) { return x }`. `T` exists only during type-checking and evaporates in the emitted JS. There is exactly one function at runtime. You cannot ask what `T` is. Checking happens against the *declaration*, before anyone calls it.

**C# generics are checked once against a constraint, then shared.** `T Max<T>(T a, T b) where T : IComparable<T>` is checked at the point you *write it*, against `IComparable<T>` and nothing more. If your body calls a method not on `IComparable<T>`, you get an error immediately, in your own file, with no caller in sight. At runtime the JIT reifies a distinct specialization per *value* type (`Max<int>` gets its own code) and shares one specialization across all *reference* types (`Max<string>`, `Max<Foo>` share code, since every reference is pointer-sized). This is genuinely clever, and it means:

- Errors surface at the **definition**, blamed on the generic's author.
- The constraint is **nominal**: `T` satisfies it only if `T`'s author explicitly declared `: IComparable<T>`. A type that has a perfectly good `CompareTo` but never declared the interface does not qualify.
- One `where` clause defines the entire contract. The compiler enforces that the body uses nothing else.

**C++ templates are stamped out per type, and duck-typed structurally.**

```cpp
template <typename T>
T max_of(T a, T b) { return a > b ? a : b; }   // compiles fine, right now,
                                               // with no constraint on T at all
```

Nothing is checked here beyond syntax. There is no `where`. The requirement — "`T` must support `operator>`" — is **implicit in the body** and stated nowhere. It is discovered when someone instantiates it. And the check is **structural**: any type with a usable `operator>` qualifies, regardless of what it inherits or declares. A type from a library written in 1998 that never heard of your template works fine, if it happens to have the operator.

That is enormously powerful. It is also the whole problem:

| | TypeScript | C# | C++ (pre-20) | C++ (concepts) |
|---|---|---|---|---|
| Runtime representation | Erased — one function | Reified per value type, shared for refs | **One instantiation per type combination** | Same |
| Contract expressed as | Declared constraint | `where` clause (nominal) | **Nothing — implicit in the body** | `concept` (structural) |
| When it's checked | At the definition | At the definition | **At each instantiation** | At the call site |
| Who gets blamed | Author | Author | **Nobody useful** | Caller |
| Type must opt in? | Structural | **Yes** (must implement the interface) | No — structural | No — structural |
| Runtime cost | N/A | Small (shared code, some indirection) | **Zero** | Zero |
| Binary cost | None | Some | **Grows per instantiation** | Same |

The row that matters: **when it's checked**. C# checks the generic once, where it is written. C++ checks nothing until instantiation, then checks *everything* — every expression in the body, against your actual type, deep inside a template that may itself have instantiated four other templates. When something fails at depth 5, the compiler dutifully reports the whole chain, because it genuinely does not know which link you consider "your" code. Hence the 400 lines.

Concepts do not change the stamping. They add the clerk: a constraint checked *before* substitution, at the call site, blaming the caller.

### `auto` is not `var`, and it is definitely not `any`

`auto` deduces the type at compile time using the function-template argument deduction rules. The variable's type is fixed, static, and known. Nothing about it is dynamic. `auto x = 5;` produces an `int` as thoroughly as `int x = 5;` does — identical machine code, identical type errors.

C#'s `var` is the closest analogue and is a fair mental model. TypeScript's `any` is the *opposite* — it disables checking. `auto` disables nothing.

The rules that bite:

**Plain `auto` strips references and top-level `const`, and decays arrays/functions to pointers.**

```cpp
const std::string& get();

auto        a = get();   // std::string          -- COPY. const and & both stripped.
auto&       b = get();   // ERROR: binding a non-const lvalue ref to a const value
const auto& c = get();   // const std::string&   -- no copy
auto&&      d = get();   // const std::string&   -- forwarding ref, binds to anything
```

Line 1 is the trap, and it is silent: `auto a = get();` on a function returning `const T&` deep-copies. Reviewers miss it. Profilers find it.

**In a range-for, the same rule applies to every element.**

```cpp
for (auto x : widgets)        { }  // copies every Widget. Almost always a bug.
for (const auto& x : widgets) { }  // no copies. The default you want.
for (auto& x : widgets)       { }  // mutable alias, no copies.
```

`for (const auto& x : ...)` should be your reflex.

**`decltype(auto)`** applies `decltype` rules instead — it preserves references and `const` exactly. It exists almost entirely for perfect-forwarding wrappers:

```cpp
template <typename F, typename... Args>
decltype(auto) invoke_and_log(F&& f, Args&&... args) {
    log("calling");
    return std::forward<F>(f)(std::forward<Args>(args)...);
    // With plain `auto`, a callable returning T& would be copied to T here.
    // decltype(auto) returns T& as-is.
}
```

Rule of thumb: `const auto&` to observe, `auto` to own a copy, `auto&&` in generic forwarding code, `decltype(auto)` only when writing a wrapper whose return type must be transparent.

### Variadic templates and fold expressions

A template can take any number of type arguments:

```cpp
template <typename... Ts>          // Ts is a template parameter pack
void log_all(const Ts&... args);   // args is a function parameter pack
```

Before C++17 you unpacked packs with recursion plus a base case — three functions to do one thing. C++17 **fold expressions** collapse a pack with a binary operator directly:

```cpp
template <typename... Ts>
auto sum_all(const Ts&... args) {
    return (args + ... + 0);   // binary right fold: a + (b + (c + 0))
}

template <typename... Ts>
void print_all(const Ts&... args) {
    ((std::cout << args << ' '), ...);   // fold over the comma operator
}

template <typename... Ts>
bool all_positive(const Ts&... args) {
    return ((args > 0) && ...);   // fold over &&, short-circuits
}
```

Four forms exist: `(pack op ...)`, `(... op pack)`, `(pack op ... op init)`, `(init op ... op pack)`. The `...` sits where the expansion goes. This is how `std::format`, `emplace_back`, and every modern factory function forward an arbitrary argument list.

### `if constexpr` — branching at compile time

```cpp
template <typename T>
std::string describe(const T& v) {
    if constexpr (std::is_integral_v<T>) {
        return "integer: " + std::to_string(v);
    } else if constexpr (std::is_floating_point_v<T>) {
        return "float: " + std::to_string(v);
    } else {
        return "something else";
    }
}
```

The distinction from a regular `if` is not optimization — it is that **the untaken branch is not instantiated**. It is not even required to compile for that `T`. `describe(std::string{})` never tries `std::to_string(std::string{})`, because that branch does not exist in that instantiation. With a plain `if`, all branches must compile for every `T`, and this code would fail.

This one feature obsoleted an entire genre of C++ metaprogramming.

### SFINAE — know the name, do not write it

**Substitution Failure Is Not An Error.** When the compiler substitutes your type into a template's signature and the result is ill-formed, it does not error — it silently drops that overload from consideration. This accident of the overload rules was weaponized for fifteen years to fake constraints:

```cpp
// DO NOT WRITE THIS ANYMORE. Recognize it in old code; that is all.
template <typename T,
          typename = std::enable_if_t<std::is_integral_v<T>>>
void process(T value);
```

The mechanism: if `T` is not integral, `enable_if_t` has no `::type`, substitution fails, the overload vanishes. It works. It is unreadable, the error when *nothing* matches is worse than the error it was meant to prevent ("no matching function" with no reason given), and the technique does not compose.

Concepts replace it entirely, and `if constexpr` replaces the tag-dispatch half. You will see `enable_if` in every codebase older than 2020. Read it, do not write it.

### Concepts (C++20)

A concept is a named, compile-time boolean predicate over types:

```cpp
#include <concepts>

template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

template <typename T>
concept Hashable = requires (const T& t) {
    { std::hash<T>{}(t) } -> std::convertible_to<std::size_t>;
};
```

The `requires` expression is not code that runs. It is a list of expressions that must be **well-formed**. `{ expr } -> ConceptName;` additionally constrains the expression's type. Four kinds of requirement exist inside it: simple (`t + t;`), type (`typename T::value_type;`), compound (`{ t.size() } -> std::convertible_to<std::size_t>;`), and nested (`requires Numeric<T>;`).

Four equivalent ways to apply one — pick whichever reads best:

```cpp
template <Numeric T> void f(T v);                        // constrained parameter
template <typename T> requires Numeric<T> void f(T v);   // requires clause
template <typename T> void f(T v) requires Numeric<T>;   // trailing requires
void f(Numeric auto v);                                  // abbreviated function template
```

The last one — `Numeric auto` — is worth internalizing. It is a full template, tersely spelled, and it is the closest C++ gets to C#'s `where` in reading experience.

The standard library ships a useful set in `<concepts>` (`std::integral`, `std::convertible_to`, `std::same_as`, `std::invocable`, `std::default_initializable`) and `<ranges>` (`std::ranges::range`, `input_range`, `random_access_range`, `sized_range`). Compose from those before writing your own.

Concepts also participate in overload resolution by **subsumption**: a more-constrained overload beats a less-constrained one, with no tag dispatch and no `enable_if` gymnastics:

```cpp
void advance_it(std::input_iterator auto& it, int n);          // generic: loop
void advance_it(std::random_access_iterator auto& it, int n);  // wins for vector: it += n
```

The compiler *proves* that `random_access_iterator` subsumes `input_iterator` and picks the tighter one. This is how `std::advance` has always worked; it used to require three helper functions and a tag hierarchy.

### CTAD — class template argument deduction (C++17)

Class templates now deduce their arguments from constructor arguments:

```cpp
std::vector v{1, 2, 3};                  // std::vector<int>
std::pair p{1, 2.0};                     // std::pair<int, double>
std::lock_guard lk{mtx};                 // std::lock_guard<std::mutex>
std::array a{1, 2, 3};                   // std::array<int, 3>
```

`std::lock_guard lk{mtx}` is the one that pays daily — pre-C++17 you wrote `std::lock_guard<std::mutex> lk{mtx};` and the type was pure noise. CTAD does *not* apply to `std::unique_ptr`/`std::shared_ptr` (deliberately: `unique_ptr p{new int[10]}` could not tell you meant the array specialization), which is one more reason `make_unique` exists.

### What instantiation costs

Nothing is free. Templates trade compile-time and binary size for runtime speed, and the trade is not always good:

- **Build time.** Every TU that includes a template header re-parses and re-instantiates it. This is *the* reason C++ builds are slow, ahead of optimization. A single `#include <ranges>` can cost hundreds of milliseconds per TU; multiply by a thousand files and a hundred builds a day.
- **Binary size.** `vector<int>`, `vector<long>`, `vector<Foo>` and `vector<Foo*>` are four full copies of the machine code. Bloat compounds through template-on-template composition. The linker's identical-code-folding (`--icf=all` with lld/gold) recovers some of it; it cannot recover most.
- **Error message size.** Empirically the worst tax on the newcomer. Concepts fix this specific one.

The classic mitigation is the **thin template idiom**: put the type-independent logic in a non-template base or a `void*`-based core, and make the template a thin type-safe wrapper that inlines away. `std::unique_ptr<T>` is essentially this — the template surface is all inlined type-checking over a bare pointer.

### The dispatch decision

Templates are one of four ways to write code that works over multiple types. They are not always the right one.

| Approach | Dispatch | Speed | Binary size | Open to new types? | Types must be known when? | Use when |
|---|---|---|---|---|---|---|
| **Unconstrained template** | Compile time | Fastest — fully inlinable | Grows per type | Yes, anything structurally compatible | At compile time | Rarely. Constrain it. |
| **Concept-constrained template** | Compile time | Identical to above | Same | Yes, anything satisfying the concept | At compile time | **The default for generic code.** Same speed, readable errors, self-documenting. |
| **Virtual / abstract base** | Runtime (vtable) | One indirect call, usually unbranchable, blocks inlining | One copy, small | **Yes — at runtime**, even by a plugin `.so` loaded later | Not until runtime | The set of types is open and unbounded; plugins; dependency inversion. |
| **`std::variant` + `std::visit`** | Runtime (jump table) | Faster than virtual, no allocation, value semantics | One copy per alternative combination | **No** — the set is closed in the declaration | At compile time, but the *choice* at runtime | The set of types is known and small (an AST node, a protocol message, a state machine state). Compiler checks exhaustiveness. |

Real signposts: a JSON value is a `variant` (closed set: null/bool/number/string/array/object). A plugin interface is virtual (open set, resolved at `dlopen`). `std::sort` is a constrained template (must be as fast as hand-written; type is known at compile time). An `IShape` in a drawing app that ships new shapes in a DLL is virtual; an `IShape` where the shape list is fixed in the source is a `variant`.

The reflex to unlearn from C#: reaching for an interface + runtime polymorphism when the types are all known at compile time. In C# that is nearly free and idiomatic. In C++ it costs you an indirect call, an allocation (you now need `unique_ptr<IShape>`), and the inlining of everything downstream — for a flexibility you are not using.

---

## The workflow (copy this)

1. **Write it concretely first.** Write `sum(const std::vector<int>&)`. Get it correct. Do not start generic; you will guess the requirements wrong.

2. **Generalize by replacing the type with `typename T`.** Compile it against one real type. It works and you have learned nothing about its requirements yet.

3. **Enumerate what the body actually requires.** Read your body line by line: it needs `T` to be iterable; it needs `value_type` to be default-constructible; it needs `operator+` on `value_type`. Write that list down — it is your concept, and until now it existed only in your head.

4. **Reach for existing concepts first.** Check `<concepts>` and `<ranges>` before writing your own. `std::ranges::input_range`, `std::integral`, `std::convertible_to`, `std::default_initializable` cover most of it. Compose them with `&&` and `||`.

5. **Write the `requires` expression for what is left.** One `{ expr } -> constraint;` line per operation you actually use. If you cannot write it, you did not understand step 3.

6. **Constrain the template.** Prefer `void f(MyConcept auto x)` or `template <MyConcept T>` for readability.

7. **Prove the constraint fires.** Deliberately call it with a type that fails, and read the error. If it does not name your concept and point at your call site, the constraint is wrong or too loose.

8. **Use `if constexpr` for compile-time branches, never `enable_if`.** If you find yourself typing `std::enable_if_t`, stop — the answer is `if constexpr`, a concept, or an overload.

9. **Watch the cost.** If a template is instantiated over dozens of types and its body is large, factor the type-independent parts into a non-template function. Check with `nm -C --size-sort` if you suspect bloat.

---

## Produce the artifact

A generic sum over any container: first unconstrained, then constrained. The point of this program is the compiler output, not the runtime output.

```cpp
// generic_sum.cpp
//   Clean build:   g++ -std=c++20 -Wall -Wextra generic_sum.cpp -o generic_sum
//   Bad error:     g++ -std=c++20 -DBREAK_UNCONSTRAINED generic_sum.cpp
//   Good error:    g++ -std=c++20 -DBREAK_CONSTRAINED   generic_sum.cpp

#include <concepts>
#include <iostream>
#include <list>
#include <ranges>
#include <set>
#include <string>
#include <vector>

// ---------------------------------------------------------------------------
// VERSION 1: unconstrained.
//
// Note what is NOT here: any statement of what C must be. The requirements
// -- "iterable", "value_type is default-constructible", "value_type has
// operator+" -- exist only inside the body. They are discovered, not declared.
// This compiles right now. The compiler has checked essentially nothing.
// ---------------------------------------------------------------------------
template <typename C>
auto sum_unconstrained(const C& c) {
    std::ranges::range_value_t<C> total{};
    for (const auto& x : c) {
        total = total + x;      // <-- the requirement nobody wrote down
    }
    return total;
}

// ---------------------------------------------------------------------------
// VERSION 2: constrained with a C++20 concept.
//
// The SAME three requirements, now stated. Read it as a spec:
//   "C must be iterable, its elements must be default-constructible,
//    and two elements must be addable to something element-like."
// ---------------------------------------------------------------------------
template <typename C>
concept SummableRange =
    std::ranges::input_range<C> &&
    std::default_initializable<std::ranges::range_value_t<C>> &&
    requires (std::ranges::range_value_t<C> a, std::ranges::range_value_t<C> b) {
        { a + b } -> std::convertible_to<std::ranges::range_value_t<C>>;
    };

template <SummableRange C>
auto sum(const C& c) {
    std::ranges::range_value_t<C> total{};
    for (const auto& x : c) {
        total = total + x;
    }
    return total;
}

// Bonus: subsumption. A more-constrained overload wins automatically.
// No tag dispatch, no enable_if. The compiler PROVES sized_range is tighter.
template <SummableRange C>
void report(const C& c) {
    std::cout << "sum = " << sum(c) << " (size unknown, had to walk it)\n";
}

template <SummableRange C>
    requires std::ranges::sized_range<C>
void report(const C& c) {
    std::cout << "sum = " << sum(c)
              << " over " << std::ranges::size(c) << " elements\n";
}

int main() {
    std::vector<int>    v{1, 2, 3, 4};
    std::list<double>   l{1.5, 2.5};
    std::set<int>       s{10, 20, 30};
    std::vector<std::string> words{"gen", "eric"};   // operator+ on string: concatenation

    std::cout << "unconstrained, vector<int>:  " << sum_unconstrained(v) << '\n';
    std::cout << "constrained,   vector<int>:  " << sum(v) << '\n';
    std::cout << "constrained,   list<double>: " << sum(l) << '\n';
    std::cout << "constrained,   set<int>:     " << sum(s) << '\n';
    std::cout << "constrained,   strings:      " << sum(words) << '\n';

    report(v);   // picks the sized_range overload

    // -----------------------------------------------------------------------
    // THE DELIBERATE MISUSE.
    //
    // A vector of C strings. Plausible -- someone has a legacy API returning
    // const char*. But `const char* + const char*` is not a valid expression:
    // you cannot add two pointers. Both versions reject it. The difference is
    // ENTIRELY in how they tell you.
    // -----------------------------------------------------------------------
    std::vector<const char*> cstrings{"gen", "eric"};
    (void)cstrings;

#ifdef BREAK_UNCONSTRAINED
    std::cout << sum_unconstrained(cstrings) << '\n';
#endif

#ifdef BREAK_CONSTRAINED
    std::cout << sum(cstrings) << '\n';
#endif

    return 0;
}
```

### Step-by-step trace

**Clean build.** Five instantiations of `sum` are generated: `sum<std::vector<int>>`, `sum<std::list<double>>`, `sum<std::set<int>>`, `sum<std::vector<std::string>>`, plus `sum_unconstrained<std::vector<int>>`. Five distinct functions in the binary, five mangled symbols. `sum<std::vector<int>>` compiles to a bare accumulate loop that the optimizer will happily vectorize — there is nothing between it and the machine.

`sum(words)` works because `std::string::operator+` concatenates, and `std::convertible_to<std::string, std::string>` holds. The concept is structural: nobody told it about `std::string`. `std::string` just happens to fit the spec sheet.

`report(v)` selects the `sized_range` overload. Both overloads' constraints are satisfied by `vector`, so it is ambiguous — except that the compiler proves `SummableRange<C> && sized_range<C>` **subsumes** `SummableRange<C>`, and picks the tighter. That is a real theorem-prover on constraint expressions running in your compiler.

**`-DBREAK_UNCONSTRAINED`.** GCC 13 says, abridged (the real output runs several times this length once `<ranges>` internals are in the chain):

```
In file included from generic_sum.cpp:...
generic_sum.cpp: In instantiation of 'auto sum_unconstrained(const C&)
                 [with C = std::vector<const char*>]':
generic_sum.cpp:92:33:   required from here
generic_sum.cpp:22:23: error: invalid operands of types 'const char*' and
                              'const char* const' to binary 'operator+'
   22 |         total = total + x;
      |                 ~~~~~~^~~
generic_sum.cpp:22:23: note: candidate: 'operator+(long int, const char*)'
                             <built-in>
generic_sum.cpp:22:23: note:   no known conversion for argument 1 from
                              'const char*' to 'long int'
   ... [several more built-in operator+ candidates] ...
```

Read the shape of it, not the content:

1. The error is reported at **line 22 — inside `sum_unconstrained`**. That is *library* code from the caller's perspective. The compiler is blaming the author of the generic function for the caller's mistake.
2. `required from here` is the only breadcrumb back to the call site, and here the chain is one link deep. In real code — `sum` calling `std::accumulate` calling `std::transform` — this chain is six frames of standard library internals, and the actual error is reported inside `<bits/stl_algo.h>` at a line you did not write.
3. The compiler then helpfully lists every built-in `operator+` overload it considered, because it does not know which one you *meant*. This is the mechanism behind the 400-line error: the compiler cannot distinguish "the user made one mistake" from "the user is doing something clever with an unusual overload," so it reports everything it tried.
4. Nothing in this error says *"a container of `const char*` is not summable."* You must infer that.

**`-DBREAK_CONSTRAINED`.** Same mistake, same compiler:

```
generic_sum.cpp:96:25: error: no matching function for call to
                              'sum(std::vector<const char*>&)'
   96 |     std::cout << sum(cstrings) << '\n';
      |                  ~~~^~~~~~~~~~
generic_sum.cpp:38:6: note: candidate: 'template<class C>
                             requires SummableRange<C> auto sum(const C&)'
generic_sum.cpp:38:6: note:   template argument deduction/substitution failed:
generic_sum.cpp:38:6: note: constraints not satisfied
generic_sum.cpp:28:9: note:   in requirements with
                              'const char* a', 'const char* b'
generic_sum.cpp:31:15: note: the required expression '(a + b)' is invalid
   31 |         { a + b } -> std::convertible_to<...>;
      |           ~~^~~
```

Read the difference:

1. The error is at **line 96 — your call site**, in your file, on the line you wrote. Not inside the template.
2. `constraints not satisfied` names the failure category immediately.
3. It names **which** requirement failed and **why**: `the required expression '(a + b)' is invalid`, with `a` and `b` shown as `const char*`.
4. It is roughly eight lines, and every one carries information.

Nothing about the generated code changed. `sum` and `sum_unconstrained` compile to byte-identical machine code for `vector<int>`. The concept is not a runtime construct, not an interface, not a vtable — it costs zero. **The entire value is in the error message and the documentation.** That is why "always constrain your templates" is not a stylistic preference: the alternative is strictly worse for free.

### The subtlest correctness point

The concept above is a *lie of omission*, and finding the lie is the real lesson.

`SummableRange<C>` requires `input_range<C>` — but `sum` takes `const C&` and iterates *that*. The thing being iterated is `const C`, not `C`. For every container in the program these coincide, so the bug never fires. But a type can be a range while its `const` version is not:

```cpp
// A single-pass generator: iterating MUTATES it, so it cannot be const-iterated.
struct Generator {
    int n_ = 0;
    struct iterator { /* ... mutates the parent ... */ };
    iterator begin();        // no const overload
    iterator end();
};
// SummableRange<Generator> is satisfied.
// sum(Generator{}) fails to compile ANYWAY -- inside the template body,
// with exactly the bad error the concept was supposed to prevent.
```

The constraint claimed to describe the requirement and described a *neighbouring* one. The correct constraint is on the type actually iterated:

```cpp
template <typename C>
concept SummableRange =
    std::ranges::input_range<const C&> &&      // <-- what we actually iterate
    std::default_initializable<std::ranges::range_value_t<const C&>> &&
    requires (std::ranges::range_value_t<const C&> a,
              std::ranges::range_value_t<const C&> b) {
        { a + b } -> std::convertible_to<std::ranges::range_value_t<const C&>>;
    };
```

(C++20 ranges are precise about this: `range_value_t` and friends accept a reference type, and `input_range<const C&>` asks the right question. This is also why the standard's own range adaptors are so pedantic about `const`-iterability — `std::views::filter` is famously *not* a `const` range, for exactly this reason.)

The general principle, and the thing to actually carry away:

> **An unconstrained template's requirements are implicit but always correct — the body is the truth. A concept is an explicit restatement of those requirements, and it can be wrong.**

A too-loose concept lets bad types through to fail inside the template, which is where you started. A too-tight concept rejects types that would have worked perfectly — silently, at the call site, with a confident error message that is wrong. The second is worse, because the error *looks* authoritative.

The discipline: derive the concept from the body mechanically, expression by expression, and test it against a type you expect to *pass* as well as one you expect to fail. `static_assert(SummableRange<std::vector<int>>);` and `static_assert(!SummableRange<std::vector<const char*>>);` are one line each and belong next to every concept you write.

---

## Pitfalls

### 1. Template definition in a `.cpp` file

**Symptom:** `undefined reference to 'auto sum<std::vector<int> >(std::vector<int> const&)'` at link time. The function is right there in `sum.cpp` and you can see it.

**What happens:** The TU calling `sum` never saw the body, so it never instantiated it and emitted an external reference. The TU containing the body was never asked for `vector<int>`, so it instantiated nothing. Nobody defined the symbol.

**Fix:** Put template definitions in the header. If you genuinely need to hide the body (build times, proprietary code), use **explicit instantiation**: `template auto sum<std::vector<int>>(const std::vector<int>&);` in the `.cpp`, which forces that one instantiation and makes the symbol exist — at the cost of only supporting the types you list.

---

### 2. `auto x = expr;` silently copying

**Symptom:** A profile shows copy constructors or `memcpy` where you were sure you had a reference.

**What happens:** Plain `auto` strips references and top-level `const`. `auto row = table.getRow(i);` on a function returning `const Row&` deep-copies the row. The code is correct, reads naturally, and is O(n) where you wrote O(1).

**Fix:** `const auto&` to observe, `auto&` to mutate, plain `auto` only when you actually want an independent copy. Same rule in range-for: `for (const auto& x : c)` is the default.

---

### 3. Reading an unconstrained instantiation error from the top

**Symptom:** Twenty minutes lost inside `<bits/stl_algobase.h>` reading code you did not write.

**What happens:** The compiler reports the deepest failure first and the instantiation chain after it. The top of the message is the furthest thing from your bug.

**Fix:** Search the output for `required from here` and read the **last** one before the error — that is your code. Or use `-fmax-errors=1` / `-ferror-limit=1` to stop at the first, and `-fconcepts-diagnostics-depth=2` on GCC for concept failures. Better: constrain the template and the problem disappears.

---

### 4. Writing `enable_if` in 2026

**Symptom:** An unreadable signature, and a "no matching function" error with no explanation when it fires.

**What happens:** SFINAE removes the overload from the candidate set silently. When *every* overload is removed, the compiler can only say "nothing matched" — it cannot say why, because "why" is precisely the information SFINAE discarded.

**Fix:** A concept if you are constraining a template; `if constexpr` if you are branching inside one; an ordinary overload if that is what you meant. `enable_if` has no remaining use case in C++20 code. Recognize it in older code; do not add more.

---

### 5. Reflexive virtual inheritance for a closed type set

**Symptom:** `std::unique_ptr<IShape>` everywhere, an allocation per shape, and a profile dominated by indirect calls that the optimizer cannot inline through.

**What happens:** You ported a C# interface hierarchy directly. In C#, interface dispatch is cheap, universal, and idiomatic. In C++ it costs a vtable indirection, forces heap allocation and pointer semantics, defeats inlining, and destroys cache locality (`vector<unique_ptr<IShape>>` chases pointers; see L06).

**Fix:** If the type set is fixed at compile time, use `std::variant` + `std::visit` (value semantics, no allocation, jump-table dispatch, exhaustiveness checked) or a constrained template (zero dispatch at all). Reserve virtual for genuinely open sets: plugins, `dlopen`, types your callers define.

---

### 6. Template bloat you never measured

**Symptom:** A 40 MB binary, a 6-minute build, and a cold instruction cache.

**What happens:** Every instantiation is a full copy of the code. `Matrix<float, 3, 3>`, `Matrix<float, 4, 4>`, `Matrix<double, 3, 3>` are three complete implementations. Nested templates multiply combinatorially.

**Fix:** Factor type-independent logic out of the template into a plain function or a non-template base (the thin template idiom). Use `extern template` to instantiate common types once. Measure before acting: `nm -C --size-sort your_binary | tail -40` shows you what is actually big, and it is often not what you assumed.

---

### 7. Assuming a template is checked when you write it

**Symptom:** A template compiles for years, then blows up the first time someone instantiates a branch of it.

**What happens:** Only the non-dependent parts of a template are checked at definition. Anything depending on `T` is checked at instantiation. A member function of a class template that nobody ever calls is never instantiated and may contain arbitrary nonsense.

**Fix:** Instantiate deliberately in your tests — `template class MyContainer<int>;` forces *every* member to be instantiated and checked. Add `static_assert` on your concepts for the types you claim to support. This is the C# habit that does not transfer: there, the compiler had your back at the definition; here, it does not.

---

### 8. A concept that is too tight

**Symptom:** "constraints not satisfied" on a type that would have worked fine.

**What happens:** You constrained on what you assumed you needed rather than what the body actually uses — requiring `random_access_range` when you only walk forward, or `std::integral` when any `operator+` would do. The error is confident and wrong.

**Fix:** Derive constraints mechanically from the body, expression by expression. Write positive `static_assert`s (`static_assert(MyConcept<std::list<int>>);`) alongside the negative ones. When in doubt, constrain on the standard's concepts, which have been argued over by people who have made this mistake already.

---

## Terms used

**template**
A pattern from which the compiler generates code, parameterized by types, values, or other templates. Not itself code — no machine instructions exist for an uninstantiated template.

**instantiation**
The compiler's act of substituting concrete arguments into a template and generating the resulting function or class. Each distinct set of arguments produces a distinct entity with its own symbol and its own machine code.

**implicit instantiation**
Instantiation triggered by use. The compiler generates only the members you actually call; an uncalled member function of a class template is never checked.

**explicit instantiation**
`template class Foo<int>;` — forcing instantiation in one TU, which both checks every member and makes the symbols available for other TUs to link against.

**compile-time duck typing**
The property that a template compiles against any type structurally supporting the operations its body uses, with no declared interface. Contrast C#'s nominal `where` constraints, which require the type's author to have opted in.

**dependent name**
A name inside a template whose meaning depends on a template parameter. Dependent constructs are checked at instantiation; non-dependent ones at definition. This is why templates can hide errors for years.

**template argument deduction**
The compiler inferring template arguments from the function call's arguments, so you write `max_of(3, 7)` rather than `max_of<int>(3, 7)`.

**CTAD (class template argument deduction)**
C++17's extension of deduction to class templates: `std::vector v{1,2,3}` deduces `std::vector<int>`. Does not apply to `unique_ptr`/`shared_ptr` by design.

**`auto`**
Static type deduction using the function-template deduction rules. Strips top-level `const` and references and decays arrays. Comparable to C#'s `var`; nothing like TypeScript's `any`, which disables checking rather than inferring.

**`decltype(auto)`**
Deduction using `decltype` rules instead, preserving references and `const` exactly. Its purpose is perfect-forwarding wrappers whose return type must be transparent.

**forwarding reference (`T&&` in a deduced context)**
A reference that binds to both lvalues and rvalues, preserving value category. Combined with `std::forward` it is the basis of perfect forwarding. Distinct from an rvalue reference despite the identical spelling — the difference is whether `T` is being deduced.

**parameter pack / variadic template**
`typename... Ts` — a template parameter accepting zero or more arguments. Expanded with `...`.

**fold expression (C++17)**
`(pack op ... op init)` — collapses a parameter pack with a binary operator without recursion. Four forms, varying by associativity and whether an init value is present.

**`if constexpr` (C++17)**
A compile-time branch where the untaken branch is *not instantiated* and need not compile for the current type. Replaces most historical uses of SFINAE and tag dispatch.

**SFINAE (Substitution Failure Is Not An Error)**
The rule that an ill-formed substitution into a template's signature removes that overload from consideration rather than erroring. Weaponized via `std::enable_if` to fake constraints for fifteen years. Superseded by concepts; recognize it, do not write it.

**concept (C++20)**
A named compile-time predicate over types, checked before substitution, at the call site. Zero runtime cost; the entire benefit is error quality, self-documentation, and overload resolution by subsumption.

**`requires` expression**
`requires (T t) { t.foo(); }` — a compile-time list of expressions that must be well-formed. Not executed. Supports simple, type, compound (`{expr} -> Concept;`), and nested requirements.

**subsumption**
The compiler's ability to prove that one constraint is strictly stronger than another and prefer the more-constrained overload. Replaces tag dispatch.

**abbreviated function template**
`void f(Numeric auto x);` — a full template with terse syntax. The closest C++ comes to reading like a C# `where` constraint.

**code bloat**
Binary growth from instantiating the same template over many types. The price paid for zero-overhead abstraction. Mitigated by the thin template idiom, `extern template`, and linker ICF.

**thin template idiom**
Factoring type-independent logic into a non-template core, leaving the template as an inlinable type-safe wrapper. `std::unique_ptr<T>` is essentially this over a raw pointer.

---

## Going deeper

### Where this shows up in real systems

- **The entire STL** is templates. `std::sort` is faster than C's `qsort` — measurably, often 2-3x — for exactly this reason: `qsort` takes a function pointer it must call indirectly per comparison, while `std::sort`'s comparator is a template argument the compiler inlines into the loop body. Same algorithm, and the abstraction is *negative* cost.
- **`std::format`** (C++20) and its ancestor **fmtlib** use variadic templates plus compile-time format-string parsing to type-check `std::format("{} {}", a, b)` at compile time — a thing `printf` cannot do and C#'s string interpolation does with a compiler special case.
- **Eigen**, the linear algebra library behind large parts of robotics and ML tooling, uses *expression templates*: `a + b + c` builds a compile-time expression tree type rather than materializing intermediate matrices, then generates one fused loop. This is not achievable with C#-style shared-code generics at all.
- **Abseil** and **Boost** ship the aggressive end of this — and Abseil's own documentation is candid that heavy template use is a build-time tax they actively manage.
- **`std::ranges`** (C++20) is the standard library rebuilt on concepts, and is the reference for how to write them. When you want to know how a real concept is structured, read `std::ranges::input_range` in your standard library headers.
- **Rust's traits** and **Swift's protocols** are the "concepts done from day one" design: generics are constrained by construction, checked at the definition (like C#), *and* monomorphized per type (like C++). C++20 concepts get you to nearly the same place, minus the definition-time checking — a C++ template body is still only checked at instantiation, even when constrained.

### Common misconceptions, collected

- *"Templates are C++'s generics."* Only by analogy. Generics are one function that handles many types; templates are many functions the compiler writes for you.
- *"`auto` is dynamic / `auto` is `any`."* No. It is full static deduction, resolved at compile time, with zero runtime component.
- *"Concepts make templates slower / add checks."* Concepts are compile-time only. Constrained and unconstrained templates generate identical machine code. There is no runtime artifact.
- *"Concepts are C++ interfaces."* No. Interfaces are nominal (you declare you implement them) and dispatch at runtime. Concepts are structural (you satisfy them by accident) and dispatch at compile time. A type written in 1998 can satisfy a concept written today.
- *"The error message is bad because the compiler is bad."* The error is bad because the compiler is checking your type against a body, not against a spec, and has no way to know which link in a 6-deep instantiation chain you consider "yours." Give it a spec and the message becomes good.
- *"I should template everything for flexibility."* Every template is a build-time and binary-size cost, and it forces the definition into a header. Template what genuinely varies.

### Further reading

- [C++ Core Guidelines — Templates and Generic Programming (T.*)](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-templates) — T.10 ("specify concepts for all template arguments") and T.20–T.25 are the modern rules. Read the rationale under each; the guidelines were written after the committee had watched every one of these mistakes made at scale.
- [cppreference: Constraints and concepts](https://en.cppreference.com/w/cpp/language/constraints) — the normative reference for `requires` expressions and subsumption. Dry, and the only place the subsumption rules are stated exactly. Read it once you have written a concept that behaved unexpectedly in overload resolution.
- [cppreference: the `<concepts>` library](https://en.cppreference.com/w/cpp/concepts) — the standard concept vocabulary. Skim the whole list once; roughly 80% of the concepts you were about to write already exist here, named better.
- [Scott Meyers, *Effective Modern C++*, Items 1–6](https://www.oreilly.com/library/view/effective-modern-c/9781491908419/) — the definitive treatment of template argument deduction and the `auto` rules, including precisely why `auto` strips what it strips. Item 2 and Item 6 explain pitfall #2 better than any other source.
- [Andrei Alexandrescu, "Expect the expected" (talk)](https://www.youtube.com/results?search_query=alexandrescu+expect+the+expected) — a working demonstration of what compile-time dispatch buys and costs, from someone who spent a decade proving templates could do more than anyone believed, then arguing for restraint.
- [GCC](https://gcc.gnu.org/projects/cxx-status.html) / [Clang](https://clang.llvm.org/cxx_status.html) / [MSVC](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance) conformance status pages — concepts landed in GCC 10, Clang 10 (largely complete by 13), and MSVC 19.28ish, but the details of subsumption and error quality vary. When a concept behaves differently across compilers, check here before assuming you are wrong.
- [C++26 static reflection (P2996)](https://wg21.link/P2996) — worth knowing exists. C++26 was declared technically complete in March 2026 and brings compile-time reflection, which changes what generic code can do (generate serializers, enumerate members) without any of the macro or template metaprogramming used today. It is not shipping in your toolchain yet; read it for direction, not for practice.

### Bridge to L05

You now know what `std::vector<T>` *is*: a class template the compiler stamps out per `T`, defined entirely in a header, whose requirements on `T` are structural. That is the mechanism. L05 is the mechanism in anger.

The STL is the largest working example of everything in this lesson, and it is built on one decomposition that only templates make possible: containers hold, iterators traverse, algorithms operate on iterator ranges, and none of the three knows about the others. `std::sort` has never heard of `std::vector`. It works on a vector, a raw C array, and a `std::deque` because all three offer random-access iterators — and it refuses to compile on a `std::list` because a linked list cannot. That refusal is a concept check (`std::random_access_iterator`), and now you know exactly what the error means and why the pre-C++20 version of that error was fifty lines of `<bits/stl_algo.h>`.

The mental leap from L04 to L05 is from *"I can write a template"* to *"I can read a library that is nothing but templates, and choose from it on the basis of what the machine will actually do."*
