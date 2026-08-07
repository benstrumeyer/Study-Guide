# The STL: Containers, Iterators, and Algorithms
> **Three parts that never met**: containers hold, iterators traverse, algorithms operate — and the STL's power comes precisely from the fact that none of the three knows the others exist.

**Tier:** Intermediate  ·  **Lesson handle:** Take a hand-written loop over a container, rewrite it with `<algorithm>` (or C++20 ranges) so intent is stated rather than implemented, then write and debug a genuine iterator-invalidation bug and catch it under AddressSanitizer.

---

## Intuition

Think about how a power drill works. There are three separate things: the **drill body** (a motor and a chuck), the **bits** (twist bit, spade bit, hole saw, screwdriver head), and the **materials** you drill into (pine, drywall, steel, tile).

The drill body knows nothing about wood. It knows how to spin a standard hex or round shank at a given torque. The bits know nothing about your drill's brand — they know how to present a standard shank on one end and cut a particular way on the other. The materials know nothing at all. And yet the combinatorics work out: `M` materials × `B` bits × `D` drills, and you only had to design `M + B + D` things, not `M × B × D`.

The thing that makes this work is the **shank standard** — the narrow, boring interface in the middle that everything agrees on.

The STL is built exactly this way:

- **The materials** are containers: `std::vector`, `std::list`, `std::map`. They know how to store things and hand out iterators. They know nothing about sorting.
- **The bits** are algorithms: `std::sort`, `std::find_if`, `std::accumulate`. They know nothing about vectors. They know how to advance an iterator and compare what it points at.
- **The shank standard** is the iterator: a small set of operations (`*it`, `++it`, `it != end`) that every container promises to provide and every algorithm promises to only use.

And the analogy carries the important caveat too. A hole saw needs a drill with enough torque; you cannot run it off a tiny precision driver. Likewise `std::sort` needs an iterator that can jump to an arbitrary offset — a **random-access** iterator. `std::list` cannot provide one (you cannot get to the 500th node of a linked list without walking 500 nodes), so `std::sort(list.begin(), list.end())` does not compile. `std::list` ships its own `sort` member function, the way a hole saw comes with its own arbor.

Alexander Stepanov designed the STL around this decomposition in the early 1990s, and it landed in the first C++ standard in 1998. It is the reason a single `std::sort` implementation works on a `vector`, a `std::deque`, a raw C array, and a pointer pair into a memory-mapped file.

---

## What's actually happening

### The half-open range `[begin, end)`

Every STL range is expressed as a pair: an iterator to the first element, and an iterator to **one past the last element**. The notation `[begin, end)` is mathematical interval notation — square bracket means inclusive, round bracket means exclusive.

```
vector<int> v = {10, 20, 30};

  index:      0     1     2     3
            +-----+-----+-----+
  storage:  | 10  | 20  | 30  |  (nothing here)
            +-----+-----+-----+
               ^                 ^
             begin()           end()
```

`end()` does not point at an element. It points at the position where the next element *would* go. **Dereferencing `end()` is undefined behavior** — there is no object there, and on a full vector it may be one byte past the allocation entirely.

Why this convention rather than `[first, last]` inclusive?

1. **Empty ranges are expressible.** `begin() == end()` means empty. With an inclusive convention you would need a special sentinel value for "no elements," and every algorithm would need to check for it.
2. **The size is a subtraction.** `end() - begin()` is the count, with no off-by-one.
3. **Splitting is seamless.** `[a, b)` and `[b, c)` partition `[a, c)` with no element counted twice and none skipped. Every divide-and-conquer algorithm depends on this.
4. **"Not found" has a natural value.** `std::find` returns `end()` when it fails — a valid iterator you can compare, not a null.

This is the same convention as Python slicing and JavaScript's `slice`. The difference is that in C++ nothing checks you.

### Iterator categories

An iterator is not one thing. It is a hierarchy of capability, and each algorithm states the minimum it needs.

| Category | Can do | Example |
|---|---|---|
| **Input** | Read once, `++`, single-pass only | `std::istream_iterator` |
| **Output** | Write once, `++`, single-pass only | `std::back_insert_iterator` |
| **Forward** | Read/write, `++`, multi-pass (you can restart) | `std::forward_list::iterator` |
| **Bidirectional** | Everything above, plus `--` | `std::list`, `std::map` |
| **Random-access** | Everything above, plus `it + n`, `it2 - it1`, `it[n]`, `<` — all O(1) | `std::deque` |
| **Contiguous** (C++20) | Random-access, *and* elements are adjacent in memory, so `&*it` gives a usable raw pointer | `std::vector`, `std::array`, `std::string` |

C++20 added **contiguous** as a distinct named category. Before C++20 it existed only as an informal promise; `std::vector`'s iterators were random-access and separately documented to be contiguous. Naming it lets library code opt into `memcpy`-style optimizations provably rather than by convention.

This hierarchy explains the `std::sort` rule directly. Introsort — the quicksort/heapsort/insertion-sort hybrid libstdc++ uses for `std::sort` — must pick a pivot at the midpoint and partition inward from both ends. That requires `first + (last - first) / 2` in O(1). A bidirectional iterator can only step one node at a time, so that midpoint computation would be O(n) and the whole sort would degrade to O(n² log n). Rather than silently give you that, the standard simply does not allow it: the constraint fails and you get a compile error.

`std::list::sort` exists because a merge sort on a linked list is genuinely good — it is O(n log n), it needs no random access, and it relinks nodes instead of moving elements, so it never invalidates an iterator.

### Containers: complexity is only half the story

Here is the table you should internalize. Read the **Layout** column as carefully as the complexity columns — in C++ that column is often the one that decides the benchmark.

| Container | Lookup | Insert (middle) | Insert (end) | Layout | Iterator invalidation on grow | Use it when |
|---|---|---|---|---|---|---|
| `std::vector` | O(n) scan, O(log n) if sorted + `binary_search` | O(n) | Amortized O(1) | One contiguous heap block | **Everything** invalidated on realloc | Default. Always start here. |
| `std::array<T,N>` | O(n) scan | — | — | Inline, no heap at all | Never (fixed size) | Size known at compile time |
| `std::deque` | O(1) by index | O(n) | O(1) | Array of fixed-size chunks | Iterators invalidated; **references stay valid** | Push/pop at both ends, and you need reference stability |
| `std::list` | O(n) | O(1) *given an iterator* | O(1) | Individually heap-allocated nodes, doubly linked | Only the erased element's | You genuinely splice, or need every reference to survive every mutation |
| `std::map` / `std::set` | O(log n) | O(log n) | O(log n) | Red-black tree, nodes on heap | Only the erased element's | You need sorted iteration or `lower_bound` range queries |
| `std::unordered_map` / `_set` | O(1) average, O(n) worst | O(1) average | O(1) average | Bucket array + node chains | Iterators invalidated on rehash; **references stay valid** | Pure key lookup, no ordering needed |
| `std::flat_map` (C++23) | O(log n) | **O(n)** | O(n) | Two sorted `vector`s (keys, values) | Everything, like a vector | Lookup-heavy, mutation-rare, and you care about cache |

Three things in that table deserve elaboration.

**`std::vector` is the default, and it wins more than Big-O predicts.** Inserting into the middle of a `vector` is O(n) — it moves every subsequent element — while `std::list` does it in O(1). Big-O says `list` should win. In practice, for element counts in the thousands and elements of a few dozen bytes, `vector` usually still wins, because moving 5,000 contiguous bytes is a handful of streamed cache lines while the `list` version paid a heap allocation and will pay a cache miss on every future traversal. This is not a rounding error; it is routinely an order of magnitude. **L06 is the full explanation** — the short version is that Big-O counts operations and assumes they all cost the same, and on real hardware they cost between 1 and 300 cycles depending entirely on where the bytes are.

**`map` vs `unordered_map` is a real decision, not a preference.** `std::map` is required by the standard to be an ordered associative container with O(log n) operations; every implementation uses a red-black tree, so each element is its own heap node with two child pointers, a parent pointer, and a color bit — roughly 32 bytes of overhead per element, and a traversal is a pointer chase. `std::unordered_map` is a hash table with **mandated bucket-chaining semantics** (the standard requires a bucket interface and forward-iterable buckets), which means it too allocates a node per element. This is why `absl::flat_hash_map` from Google's Abseil, and `folly::F14` from Meta, exist and beat `std::unordered_map` by large factors: they use open addressing, which the standard's specification forbids `std::unordered_map` from doing. If you need `map` semantics, use `map`. If you need a fast hash map and can take a dependency, do not use `std::unordered_map`.

**`std::flat_map` (C++23)** is the "sorted vector" idiom finally standardized — Boost.Container has shipped `flat_map` for over a decade and large codebases have hand-rolled it forever. It is a *container adaptor* over two sorted sequences. Lookup is a binary search over a contiguous array (cache-friendly), but insertion is O(n) because it shifts. GCC 15's libstdc++ ships it; support elsewhere is still filling in, so check your toolchain before reaching for it.

### Iterator invalidation: the rules you must memorize

This is the rung's non-negotiable content. Getting it wrong produces undefined behavior with no diagnostic.

| Container | Operation | Iterators | Pointers/references |
|---|---|---|---|
| `vector` | `push_back`/`insert` **causing realloc** | All invalid | All invalid |
| `vector` | `push_back` with `size() < capacity()` | Only `end()` | All still valid |
| `vector` | `insert` in middle, no realloc | Invalid at/after the insertion point | Invalid at/after |
| `vector` | `erase` | Invalid at/after the erase point | Invalid at/after |
| `vector` | `reserve` growing capacity | All invalid | All invalid |
| `vector` | `clear` | All invalid | All invalid |
| `deque` | `push_front`/`push_back` | **All iterators invalid** | **References stay valid** |
| `deque` | `insert`/`erase` in middle | All invalid | All invalid |
| `list` / `forward_list` | `insert`, `splice` | None invalid | None invalid |
| `list` | `erase` | Only the erased element's | Only the erased element's |
| `map`/`set` | `insert` | None invalid | None invalid |
| `map`/`set` | `erase` | Only the erased element's | Only the erased element's |
| `unordered_map`/`set` | `insert` **causing rehash** | **All iterators invalid** | **References stay valid** |
| `unordered_map`/`set` | `insert` without rehash | None invalid | None invalid |
| `unordered_map`/`set` | `erase` | Only the erased element's | Only the erased element's |

The `deque` and `unordered_map` rows are the ones that surprise people: **iterators die but references live**. That is because the elements themselves do not move — only the index structure (the deque's map-of-chunks, the hash table's bucket array) is rebuilt. The node holding your element stays exactly where it was.

The `vector` row is the one that bites everyone, and it is the subject of this lesson's artifact.

### The C#/TypeScript trap: your safety net is gone

You have written this in C#:

```csharp
foreach (var item in list) {
    if (item.IsStale) list.Remove(item);   // throws InvalidOperationException
}
```

.NET catches this. `List<T>` keeps a `_version` counter, bumps it on every structural mutation, and the enumerator compares its captured version on every `MoveNext()`. Mismatch throws `InvalidOperationException: Collection was modified; enumeration operation may not execute`. You have almost certainly seen that message. It is annoying, and it is a gift: it is a **deterministic, loud, immediate** failure that points at the exact line.

The direct C++ translation:

```cpp
for (auto it = v.begin(); it != v.end(); ++it) {
    if (it->stale) v.push_back(replacement_for(*it));   // realloc -> `it` dangles
}
```

There is no version counter. There is no check. `it` now points into a heap block that `operator delete` has already reclaimed. The loop keeps going, reading and comparing bytes that the allocator may have handed to something else. This program will often **appear to work** — the freed block usually still holds the old bytes for a while — and then produce garbage in production under a different allocation pattern, or on a different machine, or after you add an unrelated feature that changes the heap.

Internalize the asymmetry:

| | C# | C++ |
|---|---|---|
| Mutate while enumerating | `InvalidOperationException`, immediately | Undefined behavior, silently |
| Index out of bounds | `IndexOutOfRangeException` | UB (`operator[]`) — `at()` throws, but nobody uses it |
| Read a freed object | Impossible; GC keeps it alive | UB, usually reads plausible stale bytes |
| Detection | Free, always on | Only if you run a sanitizer |

The last row is the actionable one. C++ does not give you the check for free, but it does give you a tool that finds it: **AddressSanitizer**. Turning ASan on in debug and CI is the closest thing C++ has to `InvalidOperationException`, and it is strictly your responsibility to switch it on.

### `<algorithm>`: state intent, don't implement it

`<algorithm>` gives you ~100 named operations over iterator ranges. The reason to use them is not performance (a hand loop compiles to the same thing) — it is that `std::find_if` announces *what* and a `for` loop only shows *how*, and the named version cannot have an off-by-one.

```cpp
// how
bool found = false;
for (std::size_t i = 0; i < v.size(); ++i)
    if (v[i].id == target) { found = true; break; }

// what
bool found = std::any_of(v.begin(), v.end(),
                         [target](const Order& o) { return o.id == target; });
```

The ones worth knowing cold: `find_if`, `any_of`/`all_of`/`none_of`, `count_if`, `copy_if`, `transform`, `accumulate` (in `<numeric>`, not `<algorithm>`), `sort`, `stable_sort`, `lower_bound`, `partition`, `remove_if`, `unique`, `min_element`/`max_element`.

**The erase-remove idiom** is the one that looks wrong until you understand it. `std::remove_if` is an *algorithm*, so by the shank-standard rule it cannot know about the container and **cannot change its size**. All it can do is shuffle the surviving elements to the front and return an iterator to the new logical end. The junk is still there; `v.size()` is unchanged. You must call `erase` yourself:

```cpp
v.erase(std::remove_if(v.begin(), v.end(), pred), v.end());   // C++98..C++17
std::erase_if(v, pred);                                        // C++20 — do this instead
```

C++20's `std::erase_if` is a free function that knows about the container and does both steps. Use it.

### Lambdas and captures

```cpp
[capture](params) -> ReturnType { body }
```

A lambda is not a function pointer. The compiler generates an unnamed class with an `operator()` and the captures as data members — a **closure type**. That is why lambdas inline perfectly into `std::sort` (the comparator's type is known at compile time, so the call is direct) while a `qsort`-style function pointer cannot be inlined at all. It is also why `std::function<bool(int)>` is *not* free: it type-erases the closure into a heap-allocating, virtual-dispatching wrapper. Take a template parameter or a `std::function` deliberately, never by reflex.

Capture forms:

| Form | Meaning |
|---|---|
| `[x]` | Copy `x` into the closure |
| `[&x]` | Store a **reference** to `x` — `x` must outlive the closure |
| `[=]` | Copy everything used (avoid; hides what you captured) |
| `[&]` | Reference everything used (avoid; hides a dangling risk) |
| `[this]` | Capture the enclosing object's `this` **pointer** — the object must outlive the closure |
| `[x = expr]` | Init-capture (C++14): compute and store; how you move into a lambda (`[p = std::move(p)]`) |

The dangling-capture bug:

```cpp
std::function<int()> make_counter() {
    int count = 0;
    return [&count]() { return ++count; };   // count dies at return; the lambda dangles
}
```

In JavaScript this is a closure and it is completely fine — the runtime promotes `count` to the heap and keeps it alive. In C++ `count` is an automatic variable that ceases to exist when `make_counter` returns, and the returned lambda holds a reference to reclaimed stack. Compilers will often warn (`-Wreturn-stack-address` catches simple cases) but not through indirection. `[&]` inside a lambda that outlives its scope is the single most common way a C++ programmer with a JS background creates undefined behavior.

For a lambda passed *immediately* to an algorithm and not stored, `[&]` is safe and idiomatic — the closure dies before the referents do. The rule is about escape, not about the syntax.

### `string_view` and `span`: views with no seatbelt

`std::string_view` (C++17) is a pointer and a length pointing at characters somebody else owns. `std::span<T>` (C++20) is the same idea for any contiguous sequence. Both are non-owning, both are cheap to copy, both make zero-copy APIs natural:

```cpp
// Before: every caller with a const char* or a std::string_view pays a std::string allocation
void log(const std::string& msg);

// After: accepts std::string, const char*, string_view, a slice of any of them — zero copies
void log(std::string_view msg);
```

And both dangle trivially:

```cpp
std::string_view sv = std::string("hello") + " world";  // temporary dies at the semicolon
std::cout << sv;                                         // UB
```

```cpp
std::span<int> s;
{
    std::vector<int> v = {1, 2, 3};
    s = v;             // s points into v's buffer
}                      // v destroyed
s[0] = 42;             // UB
```

**This is the trap with no C# analogue.** C# has `Span<T>` and `ReadOnlySpan<char>` and they look identical in signature. They are not the same risk. `Span<T>` is a `ref struct`: the compiler forbids storing it in a field, in a lambda closure, on the heap, or in an `async` method — precisely so it cannot outlive its referent. And when it points at managed memory, the GC tracks it and keeps the array alive. `Span<T>` in C# is a *safe* abstraction enforced by the type system.

`std::span` is a struct with a pointer and a size. You can store it in a member, return it from a function, put it in a `vector`, and capture it in a lambda that outlives everything. Nothing stops you. Same name, same shape, opposite safety story.

The rule: **views are parameters, not members.** Take `string_view`/`span` as function parameters (where the caller's argument provably outlives the call). Store `std::string`/`std::vector` in members. Deviating from that requires you to prove the lifetime yourself, in a comment, for the next reader.

### C++20 ranges: the closest thing to LINQ

Ranges do two things. First, they let you pass a container instead of two iterators — `std::ranges::sort(v)` rather than `std::sort(v.begin(), v.end())`, which also eliminates the mismatched-iterator bug (`std::sort(v.begin(), w.end())` compiles and is UB; the ranges version cannot be written). Second — the interesting part — **views**: lazy, composable adaptors joined by `|`.

```cpp
auto result = orders
            | std::views::filter([](const Order& o) { return !o.shipped; })
            | std::views::transform([](const Order& o) { return o.total; })
            | std::views::take(10);
```

If you read LINQ, you read this. And the semantics genuinely match: like `IEnumerable<T>`, a view is lazy — nothing runs until you iterate — and composing adaptors does no work and allocates nothing.

But do not import the LINQ cost model wholesale:

| | LINQ (`IEnumerable<T>`) | `<algorithm>` | C++20 ranges views |
|---|---|---|---|
| Evaluation | Lazy | **Eager** | Lazy |
| Per-element cost | Interface dispatch through `IEnumerator<T>` | Direct, inlined | Direct, inlined (types composed statically) |
| Allocation | Iterator state machine object per stage | None | None |
| `Where(...).ToList()` | New heap `List<T>` | `std::sort` sorts **in place** | Terminal op is yours to choose |

The row that matters is the third-from-last: `<algorithm>` is **eager and often in-place**. `std::sort(v)` mutates `v`. `orderBy` in LINQ returns a new sequence and leaves the source untouched. A C# engineer's reflex — "these operations are pure, they return new collections" — is false for `<algorithm>`, and `std::remove_if`'s behavior (mutate the range, return an iterator, don't resize) makes no sense at all until you drop that reflex.

Views also carry a lifetime hazard exactly like `span`, and for the same reason — a view holds a reference to its source range:

```cpp
auto bad = [] {
    std::vector<int> v = {1, 2, 3};
    return v | std::views::filter(is_even);   // returns a view of a dead vector
}();   // UB on first iteration
```

The `owning_view` machinery handles the case where you pipe an rvalue container directly (`get_vector() | views::filter(...)` takes ownership), but a view returned from a function that referenced a local does not.

### `optional`, `variant`, `expected`

Three vocabulary types that finally give C++ what you already had.

**`std::optional<T>`** (C++17): a `T` or nothing, with the `T` stored **inline** — no heap allocation, no null pointer. This is `T?` in C#, but unlike a C# nullable reference type it is enforced by the type system rather than by a nullability analyzer, and unlike `T*` it cannot be confused with "a pointer to one element." `*opt` and `opt->` are UB when empty; `opt.value()` throws `std::bad_optional_access`. Use `if (opt)` or `opt.value_or(fallback)`.

**`std::variant<A, B, C>`** (C++17): a type-safe tagged union — exactly one alternative is active, and it knows which. This is a discriminated union, the thing TypeScript gives you for free with `A | B | C` and narrowing. C++ has no narrowing, so you visit:

```cpp
std::visit([](auto&& x) { handle(x); }, v);
```

Unlike TypeScript's structural unions, `std::variant<int, int>` has two distinct alternatives distinguished only by index — the discrimination is positional, not structural.

**`std::expected<T, E>`** (C++23): a `T` or an error `E`, in the return type. This is Rust's `Result<T, E>`, and it is the standard's answer to "exceptions are the wrong tool for expected failures." GCC 13 and Clang 16 ship it. Before C++23 the field used `tl::expected` or `absl::StatusOr`. It composes via `.and_then()`/`.transform()` monadically, so error propagation reads like a pipeline rather than a nest of `if`s.

### The `std::vector<bool>` mistake

`std::vector<bool>` is a **specialization** — a completely different class that happens to share the name. It packs elements one per *bit*, so 8 bools fit in a byte.

That means there is no `bool` object at index 3. There is a bit. And you cannot form a reference or a pointer to a bit. So `operator[]` cannot return `bool&`; it returns a **proxy object** that remembers a word address and a bit mask, and whose `operator=` does the read-modify-write.

Consequences, all real:

```cpp
std::vector<bool> v(10);

bool& r = v[0];             // does not compile: cannot bind bool& to a proxy
auto  x = v[0];             // x is std::vector<bool>::reference, NOT bool.
                            // x is still bound to v[0]. Assigning to x mutates v.
bool* p = &v[0];            // does not compile: operator& returns a proxy address, not bool*
```

Worse, it silently breaks generic code. A template written against `std::vector<T>` that does `T& ref = v[i];` compiles for every `T` in your test suite and then fails to compile — or, with `auto`, compiles and behaves differently — the day someone instantiates it with `bool`. And because a write to bit 3 is a read-modify-write of the whole enclosing word, two threads writing `v[0]` and `v[1]` **are a data race**, even though for every other `vector<T>` writing distinct elements from distinct threads is explicitly safe.

`std::vector<bool>` does not satisfy the standard's own `Container` requirements. It is the canonical example of "premature optimization baked into an ABI," and Howard Hinnant — who implemented it — has said publicly it was a mistake to make it the default rather than a separately-named type.

**The fix:** use `std::vector<char>`, `std::vector<std::uint8_t>`, or `std::deque<bool>` when you want a container of bools; use `std::bitset<N>` when N is a compile-time constant and you actually want the bit packing. Reach for `std::vector<bool>` only when you deliberately want a bit-packed dynamic bitset and have read this section.

---

## The workflow (copy this)

1. **Default to `std::vector`.** Choose otherwise only when you can name the specific guarantee you need: reference stability across growth (`deque`, `list`, node-based maps), sorted iteration (`map`), O(1) keyed lookup (`unordered_map`), splicing (`list`).

2. **Before writing a loop, search `<algorithm>`.** If a named algorithm exists, use it. The name is documentation the compiler checks.

3. **Prefer the `std::ranges::` overload** when your toolchain has it. `std::ranges::sort(v)` cannot be given mismatched iterators.

4. **Never hold an iterator, pointer, or reference across a mutation.** If you must mutate while iterating, either (a) collect indices/keys in a first pass and mutate in a second, (b) use `std::erase_if`, or (c) use the `it = v.erase(it)` return value, which hands you a valid iterator.

5. **Take views (`string_view`, `span`) as parameters; store owners (`string`, `vector`) as members.** If you break this rule, prove the lifetime in a comment.

6. **Capture by value by default.** Use `[&]` only for a lambda that is consumed before the enclosing scope exits — i.e. one passed straight to an algorithm.

7. **Build with `-fsanitize=address -g -fno-omit-frame-pointer` in debug and CI.** This is not optional. It is the version counter C++ does not give you.

---

## Produce the artifact

One program, three parts: a hand loop, its `<algorithm>` rewrite, its ranges rewrite, and then a genuine invalidation bug we will catch under ASan.

```cpp
// stl_lesson.cpp
// Build (normal):  g++ -std=c++20 -O2 -Wall -Wextra -o stl_lesson stl_lesson.cpp
// Build (ASan):    g++ -std=c++20 -O1 -g -fno-omit-frame-pointer \
//                      -fsanitize=address -o stl_asan stl_lesson.cpp
#include <algorithm>
#include <cstdio>
#include <numeric>
#include <ranges>
#include <string>
#include <vector>

struct Order {
    int         id;
    std::string customer;
    double      total;
    bool        shipped;
};

// ---------------------------------------------------------------------------
// Part 1: the hand-written loop. It says HOW. Every index is yours to get wrong.
// ---------------------------------------------------------------------------
double unshipped_total_loop(const std::vector<Order>& orders) {
    double sum = 0.0;
    for (std::size_t i = 0; i < orders.size(); ++i) {
        if (!orders[i].shipped) {
            sum += orders[i].total;
        }
    }
    return sum;
}

// ---------------------------------------------------------------------------
// Part 2: <algorithm>. It says WHAT. std::accumulate lives in <numeric>, which
// is a wart you simply have to remember.
// Note the lambda takes `const Order&` — taking `Order` by value would copy a
// std::string per element for no reason (see L02).
// ---------------------------------------------------------------------------
double unshipped_total_algo(const std::vector<Order>& orders) {
    return std::accumulate(
        orders.begin(), orders.end(), 0.0,
        [](double acc, const Order& o) { return o.shipped ? acc : acc + o.total; });
}

// ---------------------------------------------------------------------------
// Part 3: C++20 ranges. The pipeline separates "which rows" from "which field"
// from "combine them" — the three concerns the hand loop had fused together.
// Nothing here allocates and nothing runs until we iterate.
// ---------------------------------------------------------------------------
double unshipped_total_ranges(const std::vector<Order>& orders) {
    auto totals = orders
                | std::views::filter([](const Order& o) { return !o.shipped; })
                | std::views::transform([](const Order& o) { return o.total; });

    // This works because `orders` is a common_range, so the view's begin() and
    // end() have the same type and std::accumulate's iterator pair is valid.
    // C++23 gives the direct spelling: std::ranges::fold_left(totals, 0.0, std::plus{}).
    return std::accumulate(totals.begin(), totals.end(), 0.0);
}

// ---------------------------------------------------------------------------
// Part 4: THE BUG. This is the one the rubric asks you to have debugged.
// ---------------------------------------------------------------------------
void invalidation_bug_reliable() {
    std::vector<int> v = {1, 2, 3};   // capacity is typically exactly 3

    auto it = v.begin();              // iterator into the heap block

    v.push_back(4);                   // size 3 == capacity 3, so this REALLOCATES:
                                      //   1. allocate a bigger block
                                      //   2. move the 3 elements over
                                      //   3. operator delete the old block   <-- `it` now dangles

    std::printf("v[0] via stale iterator = %d\n", *it);   // heap-use-after-free
}

// ---------------------------------------------------------------------------
// Part 5: the same bug, but it "works" first. This version is the reason
// invalidation bugs reach production.
// ---------------------------------------------------------------------------
void invalidation_bug_intermittent() {
    std::vector<int> v = {1, 2, 3};
    v.reserve(4);                     // capacity >= 4 now

    int* p = &v[0];

    v.push_back(4);                   // size 3 -> 4, still within capacity: NO realloc.
    std::printf("still fine = %d\n", *p);   // genuinely valid. This is not luck.

    v.push_back(5);                   // size 4 == capacity 4: REALLOCATES. p dangles.
    std::printf("now broken = %d\n", *p);   // heap-use-after-free
}

// ---------------------------------------------------------------------------
// Part 6: the fixes.
// ---------------------------------------------------------------------------
void fixed_by_index() {
    std::vector<int> v = {1, 2, 3};
    std::size_t idx = 0;               // an index is not invalidated by realloc
    v.push_back(4);
    std::printf("v[0] via index = %d\n", v[idx]);   // always correct
}

void fixed_by_refetch() {
    std::vector<int> v = {1, 2, 3};
    v.push_back(4);
    auto it = v.begin();               // fetch the iterator AFTER the mutation
    std::printf("v[0] via fresh iterator = %d\n", *it);
}

void fixed_by_erase_if() {
    std::vector<Order> orders;
    orders.push_back({1, "ada",   10.0, false});
    orders.push_back({2, "grace", 20.0, true});
    orders.push_back({3, "alan",  30.0, false});

    // WRONG: erasing inside a range-for invalidates the loop's own iterator.
    // RIGHT: std::erase_if knows about the container and does the whole job.
    std::erase_if(orders, [](const Order& o) { return o.shipped; });

    std::printf("after erase_if: %zu unshipped orders remain\n", orders.size());
}

int main() {
    std::vector<Order> orders;
    orders.push_back({1, "ada",   10.50, false});
    orders.push_back({2, "grace", 99.99, true});
    orders.push_back({3, "alan",  25.25, false});
    orders.push_back({4, "edsger", 5.00, false});

    std::printf("loop   : %.2f\n", unshipped_total_loop(orders));
    std::printf("algo   : %.2f\n", unshipped_total_algo(orders));
    std::printf("ranges : %.2f\n", unshipped_total_ranges(orders));

    fixed_by_index();
    fixed_by_refetch();
    fixed_by_erase_if();

    invalidation_bug_intermittent();   // ASan fires here
    invalidation_bug_reliable();       // (unreached under ASan — it aborts above)
    return 0;
}
```

### Step-by-step trace

1. The three `unshipped_total_*` functions all print `40.75` (10.50 + 25.25 + 5.00). Compiled at `-O2`, all three produce nearly identical machine code — the lambdas inline, the view adaptors compose into a single loop, and there is no abstraction penalty. The difference is entirely in what a reader has to reconstruct.

2. `invalidation_bug_intermittent` runs `reserve(4)`, so `v` holds one heap block with capacity 4. `p` points at its first `int`.

3. The first `push_back(4)` writes into slot 3 of that same block. Capacity is unchanged, no reallocation happens, and `p` is **still valid** — the standard says so explicitly. `still fine = 1` prints, correctly.

4. The second `push_back(5)` finds `size() == capacity()`. `std::vector` allocates a new, larger block (libstdc++ doubles), moves the four `int`s across, and calls `operator delete` on the old block. `p` still holds the old address.

5. `*p` reads from a freed heap block. Without ASan, this typically prints `1` — the allocator has not yet reused those bytes, so the stale data is still sitting there. **The program appears to work.** That is the whole problem.

6. Under ASan, `operator delete` poisons the freed region in shadow memory. The load through `p` checks the shadow byte, finds it poisoned, and reports:

```
=================================================================
==84213==ERROR: AddressSanitizer: heap-use-after-free on address 0x603000000010
  at pc 0x0000004018e2 bp 0x7ffd3c8a4a10 sp 0x7ffd3c8a4a08
READ of size 4 at 0x603000000010 thread T0
    #0 0x4018e1 in invalidation_bug_intermittent() /home/ben/stl_lesson.cpp:104:44
    #1 0x401b3c in main /home/ben/stl_lesson.cpp:145:5
    #2 0x7f2c4e029d8f in __libc_start_call_main (/lib/x86_64-linux-gnu/libc.so.6)

0x603000000010 is located 0 bytes inside of 16-byte region [0x603000000010,0x603000000020)
freed by thread T0 here:
    #0 0x7f2c4e6b9c67 in operator delete(void*, unsigned long)
    #1 0x401f21 in std::vector<int, std::allocator<int> >::_M_realloc_insert<int const&>
                   (__gnu_cxx::__normal_iterator<int*, ...>, int const&)
                   /usr/include/c++/13/bits/vector.tcc:500:4
    #2 0x4018bd in invalidation_bug_intermittent() /home/ben/stl_lesson.cpp:103:7

previously allocated by thread T0 here:
    #0 0x7f2c4e6b9007 in operator new(unsigned long)
    #1 0x402044 in std::vector<int, std::allocator<int> >::reserve(unsigned long)
                   /usr/include/c++/13/bits/vector.tcc:78:23
    #2 0x401862 in invalidation_bug_intermittent() /home/ben/stl_lesson.cpp:98:7

SUMMARY: AddressSanitizer: heap-use-after-free /home/ben/stl_lesson.cpp:104:44
         in invalidation_bug_intermittent()
Shadow bytes around the buggy address:
  0x0c067fff7ff0: fa fa fd fd fa fa 00 00 fa fa fd fd fa fa fd fd
=>0x0c067fff8000: fa fa[fd]fd fa fa fa fa fa fa fa fa fa fa fa fa
  0x0c067fff8010: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
Shadow byte legend (one shadow byte represents 8 application bytes):
  Addressable:           00
  Heap left redzone:     fa
  Freed heap region:     fd
==84213==ABORTING
```

**Read this report top to bottom, and read all three stack traces.** That is the skill.

- The **first** trace is where you touched the memory — line 104, the `printf`.
- The **"freed by"** trace is the cause, and it is the line that matters most: it names `_M_realloc_insert`, libstdc++'s internal reallocation path, called from line 103 — your `push_back`. The report is telling you, in as many words, *this pointer was killed by that push_back*.
- The **"previously allocated by"** trace tells you which block it was: the one `reserve` allocated on line 98.

Most people read the first trace, see "line 104 is a printf, that can't be wrong," and get stuck. The cause is always in the second trace.

The shadow bytes are ASan's internal map: it keeps one byte of metadata per eight bytes of your program's memory. `fd` means "this was heap memory and it has been freed"; `fa` is a redzone ASan inserts around every allocation to catch overflows. The `[fd]` in brackets is the exact byte you touched.

### The subtlest point: `capacity()` is why this bug is intermittent

The correctness rule is not "`push_back` invalidates iterators." The rule is "**`push_back` invalidates iterators if and only if it reallocates**, and it reallocates if and only if `size() == capacity()`."

That conditional is what makes iterator invalidation such a durable production bug. Your test uses four elements; capacity happens to cover it; the test passes forever. Production uses forty; the fifth `push_back` crosses a growth boundary; the pointer dangles; the read still returns plausible bytes; you get a wrong number rather than a crash, three layers away from the cause.

And you cannot fix it by reasoning about capacity, because capacity growth is **not specified by the standard**. The standard only requires that `push_back` be amortized O(1), which implies geometric growth but pins no factor. libstdc++ and libc++ double. MSVC's STL grows by 1.5×. Change your compiler and your bug changes shape.

The only defensible rule is the unconditional one: **assume any operation that can grow a vector invalidates everything**. Do not reason about whether this particular call reallocates. Hold indices, not iterators — or call `reserve` up front and still hold indices.

---

## Pitfalls

### 1. Holding an iterator across `push_back`

**Symptom:** Wrong values, or a crash far from the cause, or nothing at all until you change an unrelated allocation. Under ASan: `heap-use-after-free`.

**What happens:** `push_back` hit `size() == capacity()`, allocated a new block, moved the elements, and freed the old one. Your iterator still points into the freed block.

**Fix:** Hold an index, not an iterator. Or `reserve()` the final size up front *and still hold indices*, since you cannot know the growth policy. Never reason about whether a specific call will reallocate.

---

### 2. Erasing while iterating

**Symptom:** Elements skipped, elements processed twice, or `heap-use-after-free` under ASan. In C# the same code throws `InvalidOperationException`, which is why the reflex to write it is so strong.

**What happens:** `v.erase(it)` invalidates `it` and everything after it. The loop's `++it` then advances a dead iterator.

**Fix:** `std::erase_if(v, pred)` (C++20) does the whole thing. If you need per-element control, use the return value: `it = v.erase(it);` on erase, `++it;` otherwise. Never `++it` after erasing.

---

### 3. Forgetting `erase` after `remove_if`

**Symptom:** `v.size()` is unchanged after "removing" elements; the tail contains duplicates or moved-from garbage.

**What happens:** `std::remove_if` is an algorithm and cannot resize a container it knows nothing about. It compacts survivors to the front and returns the new logical end. That is all it can do.

**Fix:** `v.erase(std::remove_if(v.begin(), v.end(), pred), v.end())`, or just `std::erase_if(v, pred)` in C++20. Note that `[[nodiscard]]` on `remove_if` in newer standard libraries will now warn you.

---

### 4. `std::string_view` bound to a temporary

**Symptom:** Garbage strings, intermittently. Often prints correctly on the developer's machine.

**What happens:** `std::string_view sv = s1 + s2;` — the concatenation creates a temporary `std::string` that is destroyed at the end of the full expression. Lifetime extension does **not** apply: it only extends a temporary bound directly to a `const T&`, and `string_view` is a value that merely copied a pointer out of the temporary.

**Fix:** Bind the temporary to a named `std::string` first, or take the `string_view` only as a function parameter where the caller's argument outlives the call. `-Wdangling-gsl` catches the simple cases in Clang and GCC; do not rely on it.

---

### 5. `[&]` capture on a lambda that outlives its scope

**Symptom:** A stored callback returns garbage or crashes when invoked later.

**What happens:** The closure holds references to automatic variables that have been destroyed. In JavaScript this is a working closure; in C++ it is a use-after-free of stack memory. Stack memory is *always* reused immediately, so this corrupts faster and more confusingly than a heap dangle.

**Fix:** Capture by value (`[x]`), or by init-capture with a move (`[p = std::move(p)]`). Reserve `[&]` for lambdas passed directly to an algorithm and never stored.

---

### 6. Assuming `std::vector<bool>` is a container of `bool`

**Symptom:** `bool* p = &v[0];` does not compile. Or `auto x = v[0]; x = true;` unexpectedly mutates the vector. Or a template that works for every other `T` fails to compile for `bool`.

**What happens:** `std::vector<bool>` is a bit-packed specialization. `operator[]` returns a proxy reference, not `bool&`, because there is no `bool` object to refer to.

**Fix:** Use `std::vector<char>` or `std::vector<std::uint8_t>` for a container of booleans; `std::bitset<N>` for compile-time-sized bit packing. Only use `std::vector<bool>` when you specifically want a dynamic bitset and know what you are getting.

---

### 7. Mismatched iterators from different containers

**Symptom:** Under ASan, a wild out-of-bounds read; without it, silent corruption or a hang.

**What happens:** `std::sort(a.begin(), b.end())` compiles. Both are `std::vector<int>::iterator`; the type system has no idea they come from different objects. The algorithm walks from `a`'s buffer toward `b`'s end pointer, which is an unrelated address.

**Fix:** Use the `std::ranges::` overloads — `std::ranges::sort(a)` takes the container and makes the bug unwriteable. Where you must use iterator pairs, keep them adjacent and obviously paired on one line.

---

### 8. Reaching for `std::list` because insertion is O(1)

**Symptom:** The "optimized" version is measurably slower than the `vector` it replaced.

**What happens:** `list`'s O(1) insert is only O(1) *once you already hold an iterator to the position* — finding it is O(n), and it is an O(n) pointer chase, not an O(n) scan. Every node is a separate allocation, so every traversal misses cache on nearly every element, and each node carries two pointers of overhead on top of a tiny payload.

**Fix:** Measure before switching. `std::vector` wins nearly every list-shaped workload below tens of thousands of elements. Choose `list` when you specifically need reference stability across mutation or genuine O(1) splice — not for insertion complexity. L06 explains the mechanism.

---

## Terms used

**container**
A class template that owns and stores elements and exposes `begin()`/`end()`. Knows nothing about algorithms.

**iterator**
A generalized pointer: an object supporting `*`, `++`, and comparison, that abstracts position within a range. The interface that lets algorithms and containers stay ignorant of each other.

**half-open range `[begin, end)`**
The STL's universal range convention: `begin` points at the first element, `end` points one past the last. `end()` is not dereferenceable. Makes empty ranges natural, size a subtraction, and splitting seamless.

**iterator category**
The capability tier of an iterator: input, output, forward, bidirectional, random-access, and (C++20) contiguous. Each algorithm requires a minimum tier; `std::sort` requires random-access.

**contiguous iterator**
C++20's named category for iterators whose elements are adjacent in memory, so `&*it` yields a usable raw pointer over the whole range. `vector`, `array`, and `string` provide them.

**iterator invalidation**
When a container mutation makes an existing iterator, pointer, or reference unusable. Using an invalidated one is undefined behavior with no diagnostic. Rules differ per container and per operation.

**reallocation**
When `std::vector` exceeds `capacity()`: allocate a bigger block, move elements over, free the old one. Invalidates every iterator, pointer, and reference into the vector. The growth factor is unspecified (2× in libstdc++/libc++, 1.5× in MSVC).

**erase-remove idiom**
`v.erase(std::remove_if(v.begin(), v.end(), pred), v.end())`. Necessary because algorithms cannot resize containers. Superseded by `std::erase_if` in C++20.

**lambda / closure type**
`[capture](args){...}`. The compiler generates an unnamed class with `operator()` and the captures as members. Its type is unique, which is why lambdas inline into algorithms and function pointers do not.

**init-capture**
`[x = expr]` (C++14). Computes an expression and stores the result in the closure. The only way to move a value into a lambda.

**`std::string_view` / `std::span`**
Non-owning views: a pointer plus a length, referring to characters or a contiguous sequence someone else owns. Cheap to copy, trivially dangling. Unlike C#'s `Span<T>`, nothing prevents them outliving their referent.

**view (ranges)**
A lazy, cheap-to-copy range adaptor composed with `|`. Does no work and allocates nothing until iterated. The closest C++ has to LINQ, but with a reference to its source and therefore a lifetime hazard.

**eager vs. lazy**
`<algorithm>` is eager and frequently in-place (`std::sort` mutates its argument). LINQ and ranges views are lazy. Importing the LINQ assumption that operations are pure and return new sequences will mislead you.

**`std::optional<T>`**
A `T` or nothing, stored inline with no heap allocation. `*opt` on an empty optional is UB; `opt.value()` throws `std::bad_optional_access`.

**`std::variant<Ts...>`**
A type-safe tagged union: exactly one alternative is active and it tracks which. Accessed with `std::visit`. Discrimination is positional, not structural like a TypeScript union.

**`std::expected<T, E>`**
C++23. A value or an error, in the return type. Rust's `Result`. Composes monadically via `and_then`/`transform`. GCC 13+, Clang 16+.

**proxy reference**
An object that stands in for a reference to something that has no address of its own — the thing `std::vector<bool>::operator[]` returns. Breaks the assumption that `v[i]` yields a `T&`.

**AddressSanitizer (ASan)**
A compiler instrumentation pass (`-fsanitize=address`) that maintains shadow memory tracking which bytes are addressable, catching use-after-free, buffer overflows, and use-after-return at roughly 2× slowdown. C++'s substitute for the runtime checks a managed language gives you free.

**shadow memory**
ASan's parallel metadata region — one byte per eight bytes of program memory — encoding addressability. `fd` = freed heap, `fa` = redzone, `00` = fully addressable.

---

## Going deeper

### Immediately relevant

- **Turn on ASan and UBSan now, not later.** `-fsanitize=address,undefined -fno-omit-frame-pointer -g` in your debug preset and your CI. Every bug in this lesson is caught by it and by nothing else. This is L08's whole subject, and it is worth front-loading.

- **`-D_GLIBCXX_ASSERTIONS`** (libstdc++) or `-D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_EXTENSIVE` (libc++) turns on bounds checking inside the standard library itself, catching out-of-range `operator[]` at low cost. This is the precursor to C++26's hardened standard library — Google reported roughly 0.3% overhead in production and found over a thousand latent bugs deploying it.

- **Read the invalidation table until it is boring.** It is the most directly load-bearing memorization in this lesson.

### Variations worth building

1. **Break the ranges lifetime rule on purpose.** Write a function that returns `v | std::views::filter(...)` where `v` is a local, iterate it, and watch ASan report a stack-use-after-return. It is the same bug as the `string_view` case, wearing modern clothes.

2. **Benchmark `map` vs. `unordered_map` vs. a sorted `vector` + `std::lower_bound`** for 10, 1,000, and 1,000,000 elements. The crossover points will not be where you expect, and the sorted vector will win at small N by more than seems reasonable. Then read L06 to understand why.

3. **Write the `vector<bool>` trap into a template.** Write `template <typename T> void f(std::vector<T>& v) { T& r = v[0]; ... }`, instantiate it with `int` and with `bool`, and read the error. Then do the same with `auto&&` and observe that it compiles and does something else.

### Further reading

- [cppreference: Containers library](https://en.cppreference.com/w/cpp/container) — the invalidation rules are stated per-container per-operation here, and this is the page you will actually keep open. Everything else is commentary on it.
- [Chandler Carruth, "Efficiency with Algorithms, Performance with Data Structures" (CppCon 2014)](https://www.youtube.com/watch?v=fHNmRkzxHWs) — the canonical talk on why `std::vector` beats `std::list` where Big-O says it should not. Watch it before L06 rather than after; it turns that lesson from theory into recall.
- [Eric Niebler's ranges-v3 documentation](https://ericniebler.github.io/range-v3/) — the reference implementation that became C++20 ranges, and still the clearest explanation of view composition and why views are cheap.
- [Matt Kulukundis, "Designing a Fast, Efficient, Cache-friendly Hash Table" (CppCon 2017)](https://www.youtube.com/watch?v=ncHmEUmJZf4) — how Abseil's `flat_hash_map` works, and precisely which clauses of the standard prevent `std::unordered_map` from doing the same. The best available answer to "why is the standard hash map slow."
- [Howard Hinnant on `vector<bool>`](https://howardhinnant.github.io/onvectorbool.html) — the implementer's own retrospective. Worth reading because the nuance ("the data structure is good, making it the default for `bool` was the error") is more useful than the meme.
- [P0429: `std::flat_map`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0429r6.pdf) — the C++23 proposal. The motivation section is a compact argument for the whole layout-over-complexity thesis.

### Bridge to L06

Everything unexplained in this lesson comes down to one fact: **`std::vector` wins because of the cache**, and Big-O cannot see the cache.

You have now been told several times that contiguous memory beats pointer chasing — that `vector` beats `list` at middle-insertion despite O(n) vs O(1), that a sorted `vector` beats `std::map` at small N despite O(n) insert vs O(log n), that `absl::flat_hash_map` beats `std::unordered_map` by using a flat array instead of chained nodes. Each time, the reason was deferred.

L06 collects the debt. The CPU does not fetch bytes; it fetches **64-byte cache lines**, and it does so from a hierarchy where L1 costs about 4 cycles and DRAM costs a few hundred. A `std::vector<Widget>` traversal loads eight small widgets per line and the hardware prefetcher sees the stride coming and fetches ahead. A `std::list<Widget>` traversal has an address dependency at every node — the CPU cannot even *start* the next load until the current one lands — so it eats the full DRAM latency, serially, per element, and nothing can prefetch it. That is a factor of tens, and it is why the asymptotically-worse container is usually the faster one.

L06 also gives you the tool to stop taking this on faith: you will predict the ratio from cache-line arithmetic and then measure it.

The mental leap from L05 to L06 is from *"which container has the right complexity"* to *"where do these bytes actually live, and how many cache lines does touching them cost."*
