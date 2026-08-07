# Value Semantics, References, and const-Correctness
> **The variable is the object**: not a handle to it, not a pointer to it — the bytes live where you declared them, and assignment copies every one of them.

**Tier:** Beginner  ·  **Lesson handle:** Instrument a class's copy constructor, move constructor, and destructor with print statements, then run a program that passes it by value, by reference, and into a `std::vector`, and predict the exact output before you run it — including where C++17's guaranteed copy elision removes a copy you expected.

---

## Intuition

You have a paper document on your desk.

Someone asks for it. You have five options, and C++ makes you pick one every time you write a function signature:

1. **Photocopy it and hand over the copy.** They can scribble on it freely; your original is untouched. Costs a trip to the copier, and the cost scales with the page count. → **pass by value**
2. **Hand them the document and stand there while they read it, then take it back.** Zero copying. They cannot write on it — you are watching. They must give it back before you leave. → **pass by `const&`**
3. **Hand them the document and let them edit it.** Zero copying. Your original changes. Still yours; still must come back. → **pass by `&`**
4. **Write down the drawer number where it lives, and hand over the note.** They might find an empty drawer (null). They might be handed a *different* drawer number later. They have to check. → **pass by `T*`**
5. **Hand it over and mean it.** It is theirs now. You do not have it. You must not refer to it again. → **pass `std::unique_ptr<T>`**

The analogy carries further, into the part that catches people:

- **The document is not the drawer.** In C#, when you write `var b = a;` for a class, you copy the *drawer number*. Two notes, one document. In C++, `Doc b = a;` runs the photocopier. Two documents. This is the inversion.
- **A reference is a nickname, not a note.** When you say "the report" and mean the specific document in drawer 4, "the report" is not a thing you can hand around that might point nowhere. It cannot be null, and you cannot later decide "the report" now means a different document. That is a C++ reference: an alias, fixed at birth.
- **`const` is a promise you made to the compiler, and it holds you to it.** Not a lock on the document — the original owner can still edit it. A promise that *you*, holding this particular view, will not.
- **The dangling reference is the one that ruins you.** You hand someone a nickname for a document, then shred the document. The nickname still "works." They read it and get whatever is now in that drawer — often, for a while, exactly the text that used to be there, because nobody has reused the space yet. It reads correctly on your desk and returns garbage on the customer's. Nothing warns you.

---

## What's actually happening

### Objects vs. handles: the core inversion

This is the rung where your C#/TypeScript instincts actively hurt, so let us make the two models explicit side by side.

**C#:**

```csharp
class Widget { public int X; }

var a = new Widget { X = 1 };
var b = a;        // copies the REFERENCE. One object, two names.
b.X = 99;
// a.X is now 99
```

**C++:**

```cpp
struct Widget { int x; };

Widget a{1};
Widget b = a;     // copies the OBJECT. Two objects, two names.
b.x = 99;
// a.x is still 1
```

Same shape, opposite meaning. In C# a variable of class type is a handle into the heap; the object lives elsewhere and the GC owns its lifetime. In C++ a variable **is** the object — `sizeof(Widget)` bytes sitting in the stack frame, exactly where you declared it — and its lifetime is the scope it lives in.

```
C#:  a ──┐                      C++:  a: [ x=1  ]   <- an actual Widget, in the frame
         ├──> [ Widget x=99 ]         b: [ x=99 ]   <- a DIFFERENT actual Widget
     b ──┘        (heap, GC)                            (independent bytes)
```

The closest thing you already know is C#'s `struct` vs `class` distinction. A C# `struct` has value semantics: assignment copies, it lives inline in its container, it is not GC'd separately. That is the right bridge — and here is the leap:

> **C++ makes *every* type behave like a C# `struct` by default.** There is no `class` keyword that opts you into reference semantics. `std::string`, `std::vector`, your own types, everything: value semantics, always, unless you explicitly ask for a reference or pointer.

C++'s `struct` and `class` differ in exactly one thing: default member access (`public` for `struct`, `private` for `class`). Nothing else. Not layout, not semantics, not allocation. If you carry over any part of the C# meaning of those two words, drop it now.

The consequence that surprises people most: copies are **deep and recursive**. Copying a `Widget` that holds a `std::string` and a `std::vector<int>` copies the string's heap buffer and the vector's heap buffer too, because those members are themselves values with their own copy constructors. There is no shallow copy unless you write one.

### Copy construction vs. copy assignment

Two different operations that look nearly identical in source:

```cpp
Widget b = a;    // COPY CONSTRUCTION: b does not exist yet; build it from a
Widget c;        // default construction
c = a;           // COPY ASSIGNMENT: c already exists; overwrite it from a
```

The distinction matters because assignment must handle an existing object: release what it currently holds, then take on the new value, and survive `c = c`. Their signatures:

```cpp
Widget(const Widget& other);              // copy constructor
Widget& operator=(const Widget& other);   // copy assignment
```

Note that `Widget b = a;` is copy *construction*, not assignment, despite the `=`. The `=` in a declaration is initialization syntax, not the assignment operator. Getting this wrong makes trace output impossible to predict, which is exactly why the artifact below prints both.

If you write neither, the compiler generates both, memberwise. For most types that is exactly right, and the guidance (the "Rule of Zero," L03) is to let it.

### Lvalues and rvalues

Every expression in C++ has a **value category** as well as a type. The two you need now:

- **lvalue**: has an identity you could take the address of. `a`, `v[0]`, `*p`, `obj.field`. Historically "left of the assignment," but the real test is: does it name a thing that persists?
- **rvalue**: a temporary with no name. `Widget{1}`, `f()` returning by value, `42`, `a + b`. It is about to die at the end of the full expression.

Why you care right now: this is how C++ knows when copying is unnecessary. If a value is a nameless temporary that is about to be destroyed anyway, you can **steal its contents** instead of copying them. That is move semantics (L03) and guaranteed copy elision (below), and both are grounded in value category.

The one rule to internalize now: `const Widget&` binds to **both** lvalues and rvalues. That is why `const&` is the universal "let me look at it" parameter — it accepts named variables and temporaries alike. A plain `Widget&` binds only to lvalues, which is why `f(Widget{1})` fails to compile for a `Widget&` parameter.

### References vs. pointers

A reference is an alias — another name for an existing object.

```cpp
Widget a{1};
Widget& r = a;    // r IS a. Not a copy, not a pointer to it. Another name.
r.x = 99;         // a.x is now 99
```

```
        a: [ x=99 ]
            ^   ^
            |   |
            a   r        <- one object, two names
```

The two properties that make references the default choice:

1. **A reference cannot be null.** It must be bound at initialization (`Widget& r;` does not compile) and there is no syntax to unbind it.
2. **A reference cannot be reseated.** After `Widget& r = a;`, writing `r = b;` does *not* point `r` at `b` — it copy-assigns `b` into `a`. There is no way to make `r` refer to something else, ever.

A pointer has neither property: it can be null, it can be reassigned, and it needs `*`/`->` to reach through.

| | Reference `T&` | Pointer `T*` |
|---|---|---|
| Can be null | No | Yes |
| Can be reseated | No | Yes |
| Must be initialized | Yes | No (and uninitialized is UB to read) |
| Syntax at use site | Like the object | `*p` / `p->` |
| Arithmetic | No | Yes |
| Says to the reader | "definitely there" | "might be absent, might change" |

**Coming from C#:** the closest analogue to `T&` is `ref`, and it is genuinely close — `ref` parameters alias the caller's variable and cannot be null (for value types). C++'s `&` is `ref` promoted to a first-class part of every signature. C#'s `out` has no C++ equivalent; C++ returns multiple values with a `struct`, `std::pair`, or `std::tuple` (with structured bindings, C++17):

```cpp
auto [quotient, remainder] = divide(17, 5);   // C++17 structured bindings
```

The choice between `&` and `*` in C++ is documentation as much as mechanics: **use a reference when the thing is definitely there, a pointer when absence is a real state the caller must handle.** A reviewer reading `void f(Widget&)` knows there is no null check to write. That is why `T*` in a modern codebase reads as "optional," and why a raw `T*` should almost never mean ownership (L03).

### `const` on values

`const` means "I will not modify this through this name." The compiler enforces it at compile time; it is not a runtime lock.

```cpp
const int n = 5;
n = 6;                  // error: assignment of read-only variable 'n'
```

The point is not the trivial case. The point is that `const` propagates through function signatures and gives the compiler and the reader a checked promise:

```cpp
void render(const Scene& s);   // reader knows: this cannot mutate my scene
```

**Coming from C#:** `readonly` is the near-neighbor, but it is weaker and different. `readonly` on a field prevents *reassigning the field*; it says nothing about mutating the object the field refers to (`readonly List<int> xs` — you cannot swap the list, but `xs.Add(1)` is fine). C++ `const` is deep in exactly the place C# is shallow: given `const Widget& w`, you cannot call any non-`const` member function on `w`, cannot assign to any of its members, and any reference you extract from it comes out `const` too. It is a transitive, compiler-checked contract, not a field-level flag.

### `const` on pointers: read right-to-left

The pointer cases are where people stall. There is one trick and it always works: **read the declaration right to left.**

```cpp
const char* p;          // p: pointer to char const   -> mutable pointer, const chars
char const* p;          // identical to the above (same thing, clearer spelling)
char* const p;          // p: const pointer to char   -> const pointer, mutable chars
const char* const p;    // p: const pointer to char const -> both const
```

Concretely:

```cpp
char buf[] = "hi";

const char* a = buf;
a[0] = 'H';        // ERROR: chars are const
a = nullptr;       // OK: pointer is mutable

char* const b = buf;
b[0] = 'H';        // OK: chars are mutable
b = nullptr;       // ERROR: pointer is const
```

`const char* p` — the overwhelmingly common one — is a mutable pointer to constant characters. It is what a string literal decays to, and why `char* p = "hello";` is ill-formed in C++11 and later.

Note there is no `T& const`: references are *already* non-reseatable, so const-qualifying one is meaningless (and ill-formed to write directly). `const T&` const-qualifies the *referent*, which is the useful thing.

### `const` on member functions

The trailing `const` is the one that does the most work in real code:

```cpp
class Widget {
public:
    int  get() const { return x_; }   // promises not to modify *this
    void set(int v) { x_ = v; }       // may modify *this
private:
    int x_;
};
```

The mechanism: inside a `const` member function, the implicit `this` pointer is `const Widget*`, so every member is `const` and no non-`const` member function can be called. The rule that follows:

> **You can only call `const` member functions on a `const` object.**

```cpp
void inspect(const Widget& w) {
    w.get();      // OK
    w.set(5);     // error: passing 'const Widget' as 'this' argument discards qualifiers
}
```

This is why `const`-correctness is *all or nothing* and why retrofitting it is painful: one missing `const` on an accessor deep in the codebase forces every caller up the chain to drop `const`, and it cascades. Mark every non-mutating member function `const` from the start. This is the highest-value habit in this lesson.

Member functions can also be overloaded on constness, which is how containers hand out mutable or read-only access from the same name:

```cpp
      T& operator[](std::size_t i)       { return data_[i]; }
const T& operator[](std::size_t i) const { return data_[i]; }
```

### `constexpr` vs. `const`

Different axes, routinely confused:

- **`const`** = "read-only through this name." Says nothing about *when* the value is known. `const int n = readFromFile();` is perfectly legal.
- **`constexpr`** = "computable at compile time." A stronger claim, checked by the compiler.

```cpp
const int a = someRuntimeCall();      // fine: runtime value, read-only
constexpr int b = someRuntimeCall();  // ERROR: not a constant expression
constexpr int c = 4 * 1024;           // fine: computed during compilation

constexpr int square(int x) { return x * x; }
constexpr int d = square(8);           // computed at compile time -> 64
int e = square(runtimeValue);          // same function, called at runtime. Legal.
```

A `constexpr` function is not *required* to run at compile time — it is *permitted* to, when its arguments allow. `consteval` (C++20) is the version that demands it. And `constexpr` on a variable implies `const`.

| | `const` | `constexpr` | C# `readonly` | C# `const` |
|---|---|---|---|---|
| Value known at | Any time | Compile time | Runtime (ctor) | Compile time |
| Applies to | Variables, members, member fns, pointers | Variables, functions, ctors | Fields only | Fields, locals |
| Deep / transitive | Yes | Yes | **No** | n/a |
| Usable as array bound | No | Yes | No | Yes |

The C# mapping is close enough to be a trap: C# `const` ≈ C++ `constexpr` (compile-time literal), and C# `readonly` is *not* C++ `const` — it is shallower and only applies to fields. C++ `const` has no C# equivalent at all, because the thing it protects (mutating an object through a particular alias) is not a concept C# models.

### Dangling references: the signature failure mode

The bug this lesson exists to prevent:

```cpp
const std::string& greeting() {
    std::string s = "hello";
    return s;                 // s is destroyed when this function returns
}                             // the reference now names a dead object

const std::string& r = greeting();
std::cout << r;               // UNDEFINED BEHAVIOR
```

GCC and Clang warn here (`-Wreturn-local-addr`), which is why you compile with warnings on. But the general case is undetectable — hide the return behind a couple of layers and no compiler catches it.

What makes this the *signature* failure mode is not that it crashes. It is that **it usually does not.** The stack memory holding `"hello"` is not zeroed on return; it is simply available. Read it immediately and you very likely get `"hello"` back. The program "works," passes your tests, and returns garbage the first time an intervening call reuses that stack space — which happens in release builds, under load, on the customer's machine, six weeks later.

This is why the rubric says "you can explain exactly why the 'working' version of that bug is worse than a crash." A crash is a bug report. This is a haunting.

The rule: **never return a reference or pointer to a local.** Returning a reference is only safe when the referent outlives the call — a member of `*this`, an element of a container you were handed, a static. Return by *value* instead, which — as you are about to see — usually costs nothing.

### RVO and C++17 guaranteed copy elision

"Return by value" sounds expensive. It is not, and the reason is worth understanding precisely, because most explanations of it are wrong.

Before C++17, compilers were *permitted* to elide the copy when returning a temporary — Return Value Optimization — as an explicit exception to the as-if rule (they could skip the copy constructor even though it had observable side effects). Permitted, not required. It was reliable in practice but not guaranteed, and the copy/move constructor still had to be *accessible* even when elided.

**C++17 changed the rules underneath**, and the standard mechanism is subtler than "the copy is optimized away." The Microsoft C++ team's post on this is titled *"Guaranteed Copy Elision Does Not Elide Copies"* — because the new rules are defined so that **no copy exists in the first place**:

```cpp
Widget make() { return Widget{1}; }   // returns a PRVALUE
Widget w = make();                    // constructs Widget{1} DIRECTLY into w
```

A prvalue is no longer an object that gets copied; it is now a *recipe for initializing an object*, and it is not materialized until it has a destination. `Widget{1}` inside `make` and `w` in the caller are the same object, constructed once, in place. There is no copy to elide.

The consequences are concrete:

- It is **guaranteed**, not an optimization — it works at `-O0` and you can rely on it.
- The copy/move constructor **need not exist**. A type with both deleted can still be returned by value from a factory. This is why `std::mutex` and `std::atomic` factories work.

The critical caveat, and the thing to actually remember: **this applies to prvalues only.** Returning a *named* local is NRVO, a different thing:

```cpp
Widget make() { return Widget{1}; }      // prvalue -> GUARANTEED, no copy exists
Widget make() { Widget w{1}; return w; } // NAMED local -> NRVO: permitted, NOT guaranteed
```

NRVO is still just an optimization. Every mainstream compiler does it at `-O2`, but the standard does not require it, the copy/move constructor must be accessible, and if NRVO does not happen the compiler falls back to a *move* (the returned local is treated as an rvalue). So the worst case for `return w;` is a move, not a copy — cheap, but not nothing, and observable in your trace output.

The practical rule: **return by value.** It is free for prvalues and near-free otherwise. Do not contort an API to "avoid a copy" that the language already deleted.

### The decision table

The whole lesson, operationalized. This is the table to internalize:

| Signature | Copies? | Can be null? | Meaning to the caller | Use when |
|---|---|---|---|---|
| `void f(T t)` | Yes, one | No | "I get my own; do what I like" | `T` is small and trivially copyable (`int`, `double`, `Point`, ≤ ~2 words), **or** you need a copy anyway and want the caller's choice of copy-vs-move to work |
| `void f(const T& t)` | No | No | "I will look, not touch, and not keep" | **The default** for anything bigger than a machine word. Binds lvalues and rvalues alike |
| `void f(T& t)` | No | No | "I will modify your object" | You genuinely mutate a caller-owned object (an out-param, an in-place transform) |
| `void f(T* t)` | No | **Yes** | "Might be absent; caller must check" | Absence is a real state. Never for ownership |
| `void f(std::unique_ptr<T> t)` | No (moves) | Yes | "It is mine now; you no longer have it" | Transferring ownership. The signature *is* the documentation (L03) |
| `void f(std::string_view s)` | No | No | "A read-only window into your characters" | Read-only string params. Avoids forcing a `std::string` allocation (L05) |
| `T f()` | No (prvalue) | — | "Here is a new one, yours" | **Always**, for returns. Guaranteed elision makes it free |

Two clarifications people get wrong:

- **"Pass by value if you need a copy anyway"** is the real justification for by-value parameters of non-trivial types. `void setName(std::string n) : name_(std::move(n))` lets an lvalue caller pay one copy and an rvalue caller pay zero — where `const std::string&` forces a copy in both cases. This is the "sink parameter" idiom and it is why by-value is not always a mistake.
- **`const T&` is not free for tiny types.** For an `int`, a reference is a pointer under the hood: 8 bytes and an indirection to read, versus 4 bytes in a register. Pass small trivially-copyable things by value.

---

## The workflow (copy this)

1. **Default to `const T&` for parameters** larger than a machine word. Default to by-value for `int`, `double`, pointers, and small trivially-copyable structs.
2. **Default to returning by value.** Guaranteed copy elision makes it free for prvalues. Only return a reference when the referent provably outlives the call.
3. **Mark every non-mutating member function `const`.** Do it as you write it. Retrofitting cascades.
4. **Read every pointer declaration right-to-left.** `const char*` = mutable pointer to const chars. Say it out loud until it is automatic.
5. **Use `&` when it is definitely there; `*` when absence is real.** Never a raw `T*` for ownership.
6. **Use `constexpr` when the value is genuinely compile-time**, `const` when it is merely read-only. `constexpr` implies `const`.
7. **Before returning any reference or pointer, ask: does the referent outlive this call?** If it is a local, the answer is no and the answer is always no.
8. **Compile with `-Wall -Wextra -Wpedantic`**, and add `-Wreturn-local-addr` to your mental list of warnings you never ignore.
9. **When copy counts surprise you, instrument the class.** That is not a beginner crutch; it is how experienced C++ engineers answer this question. Which is the artifact.

---

## Produce the artifact

A class that narrates its own lifetime. Compile it, predict the output, then check yourself.

```cpp
// tracer.cpp -- build: g++ -std=c++17 -Wall -Wextra -Wpedantic tracer.cpp -o tracer
#include <iostream>
#include <string>
#include <utility>
#include <vector>

// Every special member function prints. This is the standard technique for
// answering "how many copies does this actually make" -- do not guess, measure.
class Tracer {
public:
    // Ordinary constructor. `explicit` prevents a silent string -> Tracer
    // conversion. std::move on the parameter is the "sink parameter" idiom:
    // the caller's choice of copy-vs-move is preserved into name_.
    explicit Tracer(std::string name) : name_(std::move(name)) {
        std::cout << "  ctor         " << name_ << "\n";
    }

    // COPY constructor: build a new Tracer as a duplicate of `other`.
    // `other` is untouched -- hence const&.
    Tracer(const Tracer& other) : name_(other.name_) {
        std::cout << "  COPY ctor    " << name_ << "\n";
    }

    // COPY assignment: this object ALREADY EXISTS; overwrite it from `other`.
    // Returns Tracer& so that `a = b = c` chains, matching built-in types.
    Tracer& operator=(const Tracer& other) {
        name_ = other.name_;
        std::cout << "  COPY assign  " << name_ << "\n";
        return *this;
    }

    // MOVE constructor: `other` is an rvalue -- a temporary about to die, or
    // something the caller std::move'd. We may gut it. Taking Tracer&& (an
    // rvalue reference) is what says "I am allowed to steal from this."
    // `noexcept` is load-bearing: std::vector will only MOVE elements on
    // reallocation if the move ctor is noexcept, otherwise it COPIES them,
    // because it must be able to roll back if a move throws mid-way.
    Tracer(Tracer&& other) noexcept : name_(std::move(other.name_)) {
        std::cout << "  move ctor    " << name_ << "\n";
    }

    // MOVE assignment.
    Tracer& operator=(Tracer&& other) noexcept {
        name_ = std::move(other.name_);
        std::cout << "  move assign  " << name_ << "\n";
        return *this;
    }

    // Destructor: runs at end of scope, guaranteed, on every exit path.
    ~Tracer() {
        std::cout << "  dtor         " << (name_.empty() ? "<moved-from>" : name_) << "\n";
    }

    // const member function: promises not to modify *this, so it is callable
    // on a `const Tracer&`. Returns const& to avoid copying the string out.
    const std::string& name() const { return name_; }

private:
    std::string name_;
};

// Takes its OWN Tracer. Copies on the way in, destroyed on the way out.
void byValue(Tracer t)           { std::cout << "    [byValue]    sees " << t.name() << "\n"; }

// An alias. No copy, no destruction, cannot modify.
void byConstRef(const Tracer& t) { std::cout << "    [byConstRef] sees " << t.name() << "\n"; }

// An alias it may modify. No copy.
void byRef(Tracer& t)            { std::cout << "    [byRef]      sees " << t.name() << "\n"; }

// Returns a PRVALUE. Under C++17 this is not "a copy that gets elided" --
// the rules are written so no copy ever exists.
Tracer makeTracer() { return Tracer("factory"); }

int main() {
    std::cout << "-- 1. construct --\n";
    Tracer a("alpha");

    std::cout << "-- 2. copy construct --\n";
    Tracer b = a;              // `=` in a DECLARATION is construction, not assignment

    std::cout << "-- 3. copy assign --\n";
    Tracer c("gamma");         // c exists first...
    c = a;                     // ...so this is assignment

    std::cout << "-- 4. pass by value --\n";
    byValue(a);                // copy in, dtor at end of byValue

    std::cout << "-- 5. pass by const ref --\n";
    byConstRef(a);             // nothing at all

    std::cout << "-- 6. pass by ref --\n";
    byRef(a);                  // nothing at all

    std::cout << "-- 7. guaranteed copy elision (C++17) --\n";
    Tracer d = makeTracer();   // watch this one closely

    std::cout << "-- 8. move construct --\n";
    Tracer e = std::move(b);   // std::move is a CAST, not a move. b survives, gutted.

    std::cout << "-- 9. vector push_back (reserved) --\n";
    std::vector<Tracer> v;
    v.reserve(3);              // no reallocation below, so no element moves
    v.push_back(a);            // lvalue  -> copy into the vector
    v.push_back(Tracer("temp"));  // rvalue -> construct temp, MOVE it in, destroy temp
    v.emplace_back("emplaced");   // forwards args -> constructs IN PLACE, no temp

    std::cout << "-- 10. vector reallocation --\n";
    std::vector<Tracer> w;     // no reserve: capacity grows on demand
    w.emplace_back("w0");      // capacity 0 -> 1
    w.emplace_back("w1");      // capacity 1 -> 2: w0 must MOVE to the new buffer

    std::cout << "-- end of main: destructors run in reverse order --\n";
    return 0;
}
```

**Actual output** (verified — compiled with `clang++ -std=c++17 -Wall -Wextra -Wpedantic`, clean, no warnings):

```
-- 1. construct --
  ctor         alpha
-- 2. copy construct --
  COPY ctor    alpha
-- 3. copy assign --
  ctor         gamma
  COPY assign  alpha
-- 4. pass by value --
  COPY ctor    alpha
    [byValue]    sees alpha
  dtor         alpha
-- 5. pass by const ref --
    [byConstRef] sees alpha
-- 6. pass by ref --
    [byRef]      sees alpha
-- 7. guaranteed copy elision (C++17) --
  ctor         factory
-- 8. move construct --
  move ctor    alpha
-- 9. vector push_back (reserved) --
  COPY ctor    alpha
  ctor         temp
  move ctor    temp
  dtor         <moved-from>
  ctor         emplaced
-- 10. vector reallocation --
  ctor         w0
  ctor         w1
  move ctor    w0
  dtor         <moved-from>
-- end of main: destructors run in reverse order --
  dtor         w0
  dtor         w1
  dtor         alpha
  dtor         temp
  dtor         emplaced
  dtor         alpha
  dtor         factory
  dtor         alpha
  dtor         <moved-from>
  dtor         alpha
```

### Step-by-step trace

1. **`Tracer a("alpha")`** — one ordinary construction.
2. **`Tracer b = a;`** — copy *construction*, not assignment. `b` did not exist. One `COPY ctor`.
3. **`Tracer c("gamma"); c = a;`** — two lines, two events: `ctor gamma` then `COPY assign`. `c` existed, so `operator=` ran and overwrote it. This is the pair that proves construction and assignment are different operations.
4. **`byValue(a)`** — `COPY ctor` on the way in (the parameter is a full duplicate), then the body, then `dtor` when the parameter leaves scope. **Three lines for one call.** This is the cost of by-value that C# never charged you.
5. **`byConstRef(a)`** — **nothing.** No ctor, no dtor. The parameter is an alias.
6. **`byRef(a)`** — also nothing. The only difference from step 5 is what the compiler *permits* inside, not what it costs.
7. **`Tracer d = makeTracer();`** — **one line: `ctor factory`.** This is the point of the exercise. Naively you would predict `ctor` inside `makeTracer`, then a move or copy out to `d`, then a `dtor` for the temporary — three lines. You get one. There is no temporary. `Tracer("factory")` was constructed *directly into `d`'s storage*. See below.
8. **`Tracer e = std::move(b);`** — `move ctor`. `b` is not destroyed here; it is left valid-but-unspecified and destroyed normally at the end of `main` (the `<moved-from>` near the end of the dtor list).
9. **`push_back` with `reserve(3)`** — three different costs from three call shapes:
   - `v.push_back(a)` — `a` is an lvalue → `COPY ctor`.
   - `v.push_back(Tracer("temp"))` — three lines: `ctor temp` (the temporary), `move ctor temp` (into the vector, because a temporary is an rvalue), `dtor <moved-from>` (the gutted temporary dies at the end of the statement).
   - `v.emplace_back("emplaced")` — **one line**. The arguments are forwarded and the object is constructed directly in the vector's storage. No temporary at all. This is `emplace_back`'s entire reason to exist.
10. **Reallocation** — `w0` and `w1` are constructed, and then `move ctor w0` appears out of nowhere: growing from capacity 1 to 2 allocated a new buffer and relocated the existing element. `dtor <moved-from>` is the husk in the old buffer. **This is why `reserve` matters**, and why the `noexcept` on the move constructor is load-bearing: strip it and this line becomes `COPY ctor w0`, because `std::vector` cannot risk a throwing move it can't roll back.
11. **Destructors run in reverse declaration order**: `w`, `v`, `e`, `d`, `c`, `b`, `a`. Trace them against the output — `dtor factory` is `d`, the `<moved-from>` is `b`. Guaranteed by the language, on every exit path, including an exception (L03).

### The subtlest point: why step 7 prints one line, not three

This is where almost everyone's prediction is wrong, and the usual explanation ("the compiler optimizes the copy away") is wrong too.

Pre-C++17, `Tracer d = makeTracer();` conceptually did three things: construct a `Tracer` inside `makeTracer`, copy/move it into the return slot, copy/move that into `d`. Compilers were *permitted* to elide both steps as a special exception to the as-if rule — permitted, despite the elided constructors having observable side effects (our `cout` lines). It nearly always happened. It was not guaranteed, and the copy/move constructor still had to be accessible even when elided.

C++17 did not make the optimization mandatory. It **changed what a prvalue is**. A prvalue is no longer an object — it is an *initializer*, a recipe, not materialized until something needs initializing. `return Tracer("factory");` does not create an object and hand it back; it hands back the recipe, and the recipe is executed exactly once, directly into `d`'s storage. Hence the MSVC blog title: *Guaranteed Copy Elision Does Not Elide Copies* — there is no copy to elide.

Two things you can now rely on:

- **It is guaranteed.** It happens at `-O0`. It is not an optimizer favor.
- **The copy and move constructors need not even exist.** Delete both from `Tracer` and `Tracer d = makeTracer();` still compiles. This is why factory functions returning `std::mutex`-like non-movable types work.

And the caveat that matters most in practice:

```cpp
Tracer makeTracer() { return Tracer("factory"); }      // prvalue -> GUARANTEED
Tracer makeTracer() { Tracer t("factory"); return t; } // named   -> NRVO: permitted, NOT guaranteed
```

Change the artifact's factory to the second form and the output *probably* stays one line at `-O2` (every mainstream compiler does NRVO) — but the standard does not require it, and the fallback is a **move**, not a copy, since C++11 treats the returned local as an rvalue. So the worst case is `ctor factory` + `move ctor factory` + `dtor <moved-from>`.

Try it. Compile both forms at `-O0` and `-O2` and compare. The difference between "guaranteed by the value-category rules" and "your compiler is being nice" is exactly the difference between knowing C++ and reciting it.

---

## Pitfalls

### 1. Returning a reference or pointer to a local

**Symptom:** Correct results in debug, garbage in release or under load. Often correct for *months*.

**What happens:** The local is destroyed at the end of the function; the reference names dead stack memory. Reading it is UB. The memory usually still holds the old bytes until something reuses the frame — so the bug *appears to work*, which is why it survives code review and testing.

**Fix:** Return by value. Guaranteed copy elision means it is free. Return a reference only when the referent outlives the call (a member of `*this`, an element of a container you were given, a static). Compile with `-Wall -Wextra`; GCC/Clang catch the direct case with `-Wreturn-local-addr`, and ASan (L08) catches the indirect ones at runtime.

---

### 2. Accidental copies in a range-for loop

**Symptom:** A loop that reads a container is inexplicably slow; a loop that writes to elements silently does nothing.

**What happens:** `for (auto x : v)` copies **every element**. For `std::vector<std::string>` that is a heap allocation per iteration. And `x.field = 1` modifies the copy, then throws it away.

**Fix:** `for (const auto& x : v)` to read, `for (auto& x : v)` to modify. Make `const auto&` your reflex and deviate deliberately. This is the single most common accidental-copy bug in C++ and the one your C# habits create directly — in C#, `foreach (var x in list)` copies the *reference*, so the same code has the opposite meaning.

---

### 3. Forgetting `const` on a member function

**Symptom:** `error: passing 'const Widget' as 'this' argument discards qualifiers [-fpermissive]`, on a getter that obviously does not modify anything.

**What happens:** You (or someone) omitted the trailing `const`, so it cannot be called on a `const` object. Every caller holding a `const&` is now blocked, and the pressure is to drop `const` at the call site — which cascades outward through the codebase.

**Fix:** Add the `const` where it belongs — at the getter, not by removing `const` from the caller. Mark every non-mutating member function `const` as you write it. Retrofitting `const`-correctness into a large codebase is genuinely expensive; that is why it is a from-the-start discipline.

---

### 4. Misreading a pointer declaration

**Symptom:** `error: assignment of read-only location '*p'` when you thought the pointer was the const part, or vice versa.

**What happens:** `const char* p` and `char* const p` are different types and the English reading of the source order misleads you.

**Fix:** Read right-to-left, always. `const char* p` → "p is a pointer to a char that is const." `char* const p` → "p is a const pointer to a char." Prefer writing `char const* p` — putting `const` on the right makes right-to-left reading uniform, at the cost of looking unusual to most C++ programmers.

---

### 5. Thinking `std::move` moves something

**Symptom:** "I moved it and it is still there," or the opposite: "I used a variable after `std::move` and got an empty string; I thought move was just a hint."

**What happens:** `std::move` is a **cast**, nothing more. `static_cast<T&&>`. It produces an rvalue, which makes the compiler *select* a move constructor/assignment if one exists. If the selected operation is a copy (no move ctor, or the type is trivially copyable), nothing is stolen and the source is untouched. If a move does run, the source is left **valid but unspecified**.

**Fix:** Read `std::move(x)` as "I am done with `x`; whoever takes it may steal from it." Do not read `x` afterwards except to assign to it or destroy it. Note that the artifact's `<moved-from>` output relies on libstdc++/libc++ leaving a moved-from `std::string` empty — that is *not guaranteed*; "valid but unspecified" means you may not rely on it. Full treatment in L03.

---

### 6. `const&` parameter to a small type

**Symptom:** No symptom. Slightly worse codegen, forever, everywhere.

**What happens:** `void f(const int& x)` passes an 8-byte address and forces an indirection to read a 4-byte value that would have fit in a register. It also blocks some optimizations, because the compiler must consider that `x` might alias something else the function touches.

**Fix:** Pass by value for `int`, `double`, pointers, and small trivially-copyable structs (the usual threshold: two machine words or fewer, trivially copyable). `const&` for everything larger. The rule is "`const&` by default *for big things*," not "`const&` by default."

---

### 7. A `const` object of a type with a non-`const` accessor

**Symptom:** You accept `const std::vector<Widget>&` and then cannot call anything useful on the widgets.

**What happens:** `const` is transitive. `v[0]` on a `const vector` returns `const Widget&`, so any non-`const` member of `Widget` is unreachable. If `Widget`'s API is not `const`-correct, a `const` container of them is nearly useless.

**Fix:** Fix `Widget`'s `const`-correctness. If you find yourself reaching for `const_cast`, stop: casting away `const` and then *writing* through it is UB if the underlying object is genuinely `const`. `const_cast` is for interfacing with legacy C APIs that forgot `const`, not for winning arguments with the compiler.

---

### 8. Assuming pass-by-value is always a mistake

**Symptom:** `const std::string&` on a constructor parameter that stores its argument — and a copy on every single call, including from callers that passed a temporary.

**What happens:** `Widget(const std::string& n) : name_(n) {}` copies `n` into `name_` unconditionally. A caller doing `Widget w(std::string("x"))` or `Widget w(std::move(s))` handed you something they were finished with, and you copied it anyway.

**Fix:** For a "sink" parameter you are going to store, take it **by value** and `std::move` it into place: `Widget(std::string n) : name_(std::move(n)) {}`. Lvalue callers pay one copy (same as before), rvalue callers pay zero. This is why the artifact's `Tracer` constructor is written that way. The heuristic "always `const&`" is wrong precisely here.

---

## Terms used

**value semantics**
The model where a variable *is* an object rather than a handle to one: assignment copies, the object lives inline where declared, and its lifetime is its scope. The default and only model for C++ types.

**object**
A region of storage with a type and a lifetime. In C++ a variable of class type is an object, not a reference to one.

**copy constructor**
`T(const T&)` — builds a new object as a duplicate of an existing one. Called when an object is initialized from an lvalue of the same type.

**copy assignment operator**
`T& operator=(const T&)` — overwrites an *already-constructed* object from another. Distinct from copy construction; must handle self-assignment and releasing existing state.

**move constructor**
`T(T&&) noexcept` — builds a new object by taking ownership of a temporary's guts. The `noexcept` is what lets `std::vector` move rather than copy on reallocation.

**lvalue**
An expression naming an object with identity that persists — something you could take the address of. `a`, `v[0]`, `*p`.

**rvalue**
A temporary without a name, about to expire. `T{1}`, `f()` returning by value, `42`. Safe to steal from.

**value category**
The lvalue/rvalue (and prvalue/xvalue) classification of an expression, orthogonal to its type. Determines whether a copy or a move is selected, and drives guaranteed copy elision.

**reference (`T&`)**
An alias for an existing object. Cannot be null, must be initialized, cannot be reseated. Not an object itself and usually has no storage of its own.

**rvalue reference (`T&&`)**
A reference that binds only to rvalues. The parameter type that says "this is expiring; I may steal from it." Fully covered in L03.

**`const`**
A compile-time promise not to modify through a given name. Transitive: a `const` object yields `const` members and only permits `const` member function calls.

**`const` member function**
A member function with trailing `const`, making `this` a `const T*`. The only kind callable on a `const` object. Overloadable against its non-`const` twin.

**`constexpr`**
A claim that a value or function is usable in compile-time constant evaluation. Stronger than `const`, which it implies for variables. A `constexpr` function may still be called at runtime.

**dangling reference**
A reference or pointer whose referent's lifetime has ended. Using it is undefined behavior — and typically appears to work, which is what makes it the signature C++ bug.

**copy elision**
Omitting a copy/move. Pre-C++17 an optimizer permission (an explicit exception to the as-if rule); since C++17, prvalue initialization is defined so no copy exists to omit.

**prvalue**
A "pure rvalue" — since C++17, an initializer rather than an object, materialized only when a destination exists. The reason returning by value is free.

**RVO / NRVO**
Return Value Optimization (returning a prvalue — guaranteed since C++17) and Named RVO (returning a named local — still only permitted, never guaranteed; falls back to a move).

**sink parameter**
A by-value parameter that the function stores, moving from it (`T(std::string n) : n_(std::move(n))`). Lets lvalue callers pay one copy and rvalue callers pay none.

**`std::move`**
A cast to an rvalue reference. Moves nothing itself; it enables the compiler to select a move operation. Leaves the source valid but unspecified if a move actually runs.

---

## Going deeper

### The one-sentence model

**In C++, a variable is the object; a reference is another name for one; a pointer is a nullable, reseatable note about where one lives; and `const` is a compiler-checked promise about what you will do through a given name.** Everything in this lesson is a corollary.

### C# / TypeScript translation table

| You wrote | You meant | In C++ |
|---|---|---|
| `var b = a;` (class) | Alias one object | `Widget& b = a;` |
| `var b = a;` (struct) | Copy | `Widget b = a;` — the C++ **default** |
| `void f(Widget w)` | Pass a handle, no copy | `void f(const Widget& w)` |
| `void f(ref int x)` | Alias caller's variable | `void f(int& x)` |
| `void f(out int x)` | Return an extra value | Return a `struct`/`tuple`; use structured bindings |
| `readonly List<int> xs` | Cannot reassign field | `std::vector<int> const& xs` is *stronger* — also blocks `push_back` |
| `const int N = 10;` | Compile-time literal | `constexpr int N = 10;` |
| `Widget w = null;` | Absent | `Widget* w = nullptr;` or `std::optional<Widget>` (L05) |
| GC handles lifetime | — | You do. That is L03. |

The row worth staring at is the second: `var b = a;` means *alias* for a C# class and *copy* for a C# struct. C++ has only the second meaning. Every type. Always.

### Common misconceptions, collected

- **"Pass by `const&` is always faster."** False for small trivially-copyable types, where it adds an indirection and inhibits optimization. And false for sink parameters, where by-value + `std::move` is strictly better.
- **"`const` makes it thread-safe."** No. `const` means *you* will not modify through this name. Another thread holding a non-`const` reference to the same object can modify it under you. `const` is not `readonly`-across-threads, and it is not `std::atomic` (L07).
- **"`std::move` moves."** It casts. See pitfall 5.
- **"Guaranteed copy elision optimizes away the copy."** It defines the rules so there is no copy. Different claim, and the difference is observable: elision applies at `-O0` and works for types with deleted copy/move constructors.
- **"NRVO is guaranteed too."** No. Only prvalue returns. Named locals fall back to a move.
- **"`const` and `constexpr` are basically the same."** Different axes: read-only-ness vs. compile-time-ness.
- **"A reference is just a pointer with nicer syntax."** Semantically no: it cannot be null or reseated, and those two guarantees are the whole reason to prefer it. (Implementations usually *do* use a pointer under the hood, and the standard neither requires nor forbids it.)

### Try these

- Compile the artifact at `-O0` and `-O2` and diff the output. Note that step 7 is identical in both — that is what "guaranteed" buys you.
- Delete the copy constructor (`Tracer(const Tracer&) = delete;`) and confirm `Tracer d = makeTracer();` **still compiles**, while `Tracer b = a;` no longer does.
- Remove `noexcept` from the move constructor and re-run. Step 10 turns from `move ctor` into `COPY ctor`, and step 9's temporary gets copied too. One keyword, real cost.
- Change `makeTracer` to `Tracer t("factory"); return t;` and compare `-O0` against `-O2`. That gap is NRVO not being guaranteed.
- Delete the `reserve(3)` in step 9 and count the extra moves. That is `std::vector`'s growth policy, made visible.

### Further reading

- ["Guaranteed Copy Elision Does Not Elide Copies" — Microsoft C++ Team Blog](https://devblogs.microsoft.com/cppblog/guaranteed-copy-elision-does-not-elide-copies/) — the clearest explanation of why C++17's change is about value categories rather than optimization. Read it if step 7 still feels like magic; it is the correction to the explanation almost every tutorial gives.
- [cppreference: Copy elision](https://en.cppreference.com/w/cpp/language/copy_elision) — the normative rules, including the exact list of situations where elision is guaranteed versus merely permitted. The place to check the prvalue/NRVO boundary rather than trusting memory.
- [C++ Core Guidelines: F.15–F.21 (parameter passing)](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#f-functions) — the committee-adjacent version of this lesson's decision table, with the size thresholds spelled out and justified. Short, and worth reading as a checklist.
- [C++ Core Guidelines: Con.1–Con.5 (`const` and `constexpr`)](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-const) — the case for `const` by default, including the argument for `const` member functions that the rest of the codebase depends on.
- [Herb Sutter, GotW #88: "A Candidate For the 'Most Important const'"](https://herbsutter.com/2008/01/01/gotw-88-a-candidate-for-the-most-important-const/) — lifetime extension of temporaries bound to `const&`, which is the one place a reference to a temporary is *not* a dangling bug. The exception that makes the rule precise.
- [Matt Godbolt's Compiler Explorer](https://godbolt.org/) — put `Tracer` in it and watch the copy constructor calls appear and vanish in the assembly as you toggle `-O0`/`-O2` and C++14/C++17. The fastest way to make elision concrete rather than believed.

### Bridge to L03

You now know that a variable is an object, that assignment copies, that `const&` borrows without copying, and that returning by value is free. That dismantles the biggest of the four false assumptions from the guide's intro — *that a variable is a handle*.

What you do **not** yet have is an answer to the question this creates. Value semantics work beautifully for objects that own only memory managed by the standard library. But what about a file descriptor, a socket, a mutex, a database handle — things that must be released exactly once, on every exit path including a thrown exception? And what about the copy cost you just watched: if every copy is deep, how does anyone write fast C++?

L03 answers both with the language's central idea. **RAII** ties every resource to an object's lifetime: acquire in the constructor, release in the destructor, and lean on the guarantee you saw at the end of the artifact's output — destructors of automatic objects run on *every* exit path, in reverse construction order, including during stack unwinding from an exception. No `finally`, no `using`, no `defer`, no GC — and unlike a GC, it works for every resource, not just memory. **Move semantics** is the other half: the `move ctor` lines you saw are what make value semantics affordable, turning an O(n) copy into an O(1) transfer of guts. You will meet `std::unique_ptr`, `std::shared_ptr`, the Rule of Zero/Three/Five, and the reason declaring a destructor silently suppresses your move operations and quietly turns every move in your program back into a copy.

The mental leap from L02 to L03 is from *"how many copies did that make"* to *"who owns this, and when exactly does it get released."*
