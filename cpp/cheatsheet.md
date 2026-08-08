# C++ Cheatsheet

## The one screen

```cpp
// ---- RAII: the mental model ----
// A resource's lifetime is bound to an object's lifetime. Acquire in the
// constructor, release in the destructor. No manual cleanup, no leaks on
// exception — the stack unwinds and destructors run automatically.

// ---- value categories, in brief ----
// lvalue:  has a name / address, persists         int x; x
// rvalue:  temporary, about to die                42, x + 1
// std::move(x) doesn't move anything — it's a cast to rvalue reference,
// telling the compiler "you may steal this object's guts."

// ---- references vs pointers ----
int a = 1;
int& ref = a;        // must bind on init, never rebinds, never null
int* ptr = &a;        // can rebind, can be null, needs *ptr to deref
void f(const std::string& s);   // pass-by-const-ref: no copy, no ownership

// ---- rule of zero / five ----
// Prefer RAII members (vector, unique_ptr) and write NO special members —
// the compiler-generated ones are correct (rule of zero).
// If you must manage a raw resource, define all five or none:
struct Buf {
  Buf(size_t n) : data(new int[n]) {}
  ~Buf() { delete[] data; }
  Buf(const Buf&);             Buf& operator=(const Buf&);   // copy
  Buf(Buf&&) noexcept;         Buf& operator=(Buf&&) noexcept; // move
  int* data;
};

// ---- smart pointers ----
auto u = std::make_unique<Widget>();     // sole owner, moves only
auto s = std::make_shared<Widget>();     // shared owner, refcounted
std::weak_ptr<Widget> w = s;             // non-owning, breaks cycles
if (auto locked = w.lock()) { /* use */ }

// ---- templates / auto / structured bindings ----
template <typename T> T max2(T a, T b) { return a > b ? a : b; }
auto x = 5;                              // deduced type
auto [k, v] = *map.begin();              // structured binding

// ---- lambdas ----
auto add = [](int a, int b) { return a + b; };
auto byRef  = [&total]() { total++; };            // capture by reference
auto byVal  = [total]() { return total; };         // capture by copy (snapshot)
auto owning = [p = std::move(ptr)]() { p->go(); }; // init-capture, C++14+

// ---- error handling ----
try { risky(); } catch (const std::exception& e) { /* handle */ }
std::optional<int> find(int id);         // maybe a value
std::variant<int, std::string> v;        // one of several types
```

**Three answers that separate senior from junior:** `std::move` doesn't move — it's a hint that lets the *next call* choose a move constructor, and a moved-from object is valid-but-unspecified, not gone; the Rule of Zero beats the Rule of Five — if you're writing a destructor by hand, ask whether an RAII member would've made it unnecessary; and `shared_ptr` is not "the safe default" — it has refcount overhead, and a reference cycle between two `shared_ptr`s leaks silently unless one side is `weak_ptr`.

---

*Full reference below.*

## Value categories & move semantics

| Category | What it is | Example |
|---|---|---|
| lvalue | named, addressable, outlives the expression | `x`, `*p`, `arr[0]` |
| prvalue | pure temporary, no identity yet | `42`, `x + 1`, `Widget()` |
| xvalue | "expiring" — a temporary you may steal from | `std::move(x)`, function returning `T&&` |

```cpp
void f(const std::string&);   // binds to lvalue AND rvalue (const ref extends lifetime)
void f(std::string&&);        // binds to rvalue only — the move overload

std::string s = "hi";
std::string s2 = std::move(s);   // s is now valid-but-unspecified; don't read it
std::vector<int> make() { return {1,2,3}; }   // NRVO/move — no extra copy
```

`std::move` is `static_cast<T&&>` — it doesn't move anything by itself; it only makes the expression eligible for a move overload. Moving a `const` object silently falls back to copy (can't steal from `const`).

## References vs pointers

| | Reference | Pointer |
|---|---|---|
| Nullable | no | yes |
| Rebindable | no | yes |
| Needs init | yes, at declaration | no |
| Arithmetic | no | yes (`ptr++`) |
| Use for | "this is always a valid X" | optional, rebindable, arrays, ownership |

```cpp
int& r = a;      // r IS a, forever
int* p = &a; p = &b;   // p now points elsewhere
```

## Const correctness

```cpp
const int x = 5;              // x can't change
int* const p = &x2;           // p can't repoint, *p can
const int* p2 = &x2;          // p2 can repoint, *p2 can't change
const int* const p3 = &x2;    // neither can change

class Widget {
  int get() const { return val; }         // won't mutate *this
  int& get() { return val; }              // non-const overload for mutation
};
```

`const&` parameters avoid copies without transferring ownership — the default choice for passing non-trivial types you only read.

## RAII

```cpp
class FileHandle {
  FILE* f;
public:
  FileHandle(const char* path) : f(fopen(path, "r")) {}
  ~FileHandle() { if (f) fclose(f); }     // runs even if an exception unwinds the stack
};
{
  std::lock_guard<std::mutex> lock(m);    // locks on construct, unlocks on destruct
}  // <- unlock happens here, guaranteed
```

Anything acquired (memory, file handle, lock, socket) should be wrapped so its destructor releases it. No manual `free`/`close`/`unlock` scattered through the function.

## Rule of zero / three / five

| Rule | When | What |
|---|---|---|
| Zero | default — no raw resources as members | write no special members at all |
| Three | pre-C++11, own a raw resource | destructor + copy ctor + copy assign |
| Five | C++11+, own a raw resource | + move ctor + move assign |

If a class needs a destructor to release something, it almost always needs copy/move defined too — the compiler-generated copy would double-free. Prefer composing `unique_ptr`/`vector`/`string` members so the compiler's defaults are already correct (Rule of Zero).

## Smart pointers

| Type | Ownership | Cost | Use when |
|---|---|---|---|
| `unique_ptr<T>` | sole, non-copyable, movable | zero overhead vs raw pointer | default choice for owned heap objects |
| `shared_ptr<T>` | shared, refcounted | atomic refcount + control block | object genuinely has multiple owners |
| `weak_ptr<T>` | non-owning observer of a `shared_ptr` | small | breaking cycles, caches, "does it still exist?" |

```cpp
auto u = std::make_unique<Widget>(args);
std::unique_ptr<Widget> u2 = std::move(u);   // transfer, u is now null

auto s = std::make_shared<Widget>(args);
auto s2 = s;                                  // refcount++

class Node {
  std::shared_ptr<Node> next;
  std::weak_ptr<Node> prev;    // breaks the cycle; parent owns forward, not backward
};
```

Raw pointers/references still have a place: non-owning "borrow" parameters (`void f(Widget* w)` or `Widget&`), never for expressing ownership.

## Containers

| Container | Layout | Good for |
|---|---|---|
| `vector<T>` | contiguous | default sequence container |
| `array<T,N>` | contiguous, fixed size | stack-allocated fixed arrays |
| `deque<T>` | chunked | push/pop both ends |
| `list<T>` | doubly-linked | frequent mid-sequence insert/erase (rare win in practice) |
| `map<K,V>` / `set<K>` | red-black tree, sorted | ordered keys, `O(log n)` |
| `unordered_map<K,V>` / `unordered_set<K>` | hash table | `O(1)` avg lookup, no ordering |
| `string` | contiguous chars | text |

```cpp
std::vector<int> v = {1,2,3};
v.push_back(4); v.reserve(100);   // reserve avoids reallocation churn
v.emplace_back(args...);          // constructs in place — skips a temporary + move

std::unordered_map<std::string,int> m;
m["key"] = 1;
if (auto it = m.find("key"); it != m.end()) { /* it->second */ }
```

## Iterators & ranges

```cpp
for (auto it = v.begin(); it != v.end(); ++it) { *it; }
for (const auto& x : v) { }              // range-for, preferred
for (auto& x : v) { x *= 2; }            // mutate in place

#include <algorithm>
std::sort(v.begin(), v.end());
auto it = std::find(v.begin(), v.end(), 3);

// C++20 ranges
#include <ranges>
auto evens = v | std::views::filter([](int x){ return x % 2 == 0; })
               | std::views::transform([](int x){ return x * x; });
```

Iterator categories: input < forward < bidirectional < random-access — determines what algorithms a container supports (e.g. `sort` needs random-access).

## Templates & auto

```cpp
template <typename T>
T max2(T a, T b) { return a > b ? a : b; }

template <typename T> class Box { T value; };

template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;   // C++20
template <Numeric T> T square(T x) { return x * x; }

auto x = 5;              // int
auto& r = x;              // int&
const auto y = f();       // deduced + const
auto f() -> int { return 1; }   // trailing return type
```

`auto` deduces like template argument deduction: drops references/const unless you write `auto&` / `const auto&`.

## Structured bindings (C++17)

```cpp
auto [a, b] = std::pair{1, 2};
auto [k, v] = *myMap.begin();
for (const auto& [key, val] : myMap) { }
auto [it, inserted] = myMap.insert({1, "x"});   // map::insert returns pair<iterator,bool>
```

## Lambdas

```cpp
[]() { }                        // no capture
[&]() { }                       // capture everything by reference
[=]() { }                       // capture everything by value (copy)
[&x, y]() { }                   // x by ref, y by value
[x = std::move(p)]() { }        // init-capture (C++14+) — move into the closure
[](auto x) { return x + 1; }    // generic lambda (C++14+)
mutable auto f = [x]() mutable { x++; return x; };  // allows mutating captured copy
```

`[&]` is dangerous for anything that outlives the current scope (async callback, stored `std::function`) — the referenced locals may already be gone when it runs.

## optional / variant / string_view

```cpp
std::optional<int> find(int id) {
  if (found) return value;
  return std::nullopt;
}
if (auto v = find(1)) { use(*v); }
int x = find(1).value_or(-1);

std::variant<int, std::string> v = 5;
std::visit([](auto&& x) { /* handles either type */ }, v);
if (auto* p = std::get_if<int>(&v)) { }

void print(std::string_view s);   // non-owning view, no allocation — for read-only params
```

`string_view` is a borrow, not an owner — never store one that outlives the buffer it points into (e.g. a `string` temporary).

## Error handling

```cpp
throw std::runtime_error("message");
try { risky(); }
catch (const std::exception& e) { /* handle, log */ }
catch (...) { /* last resort */ }

void f() noexcept;   // promises not to throw; throwing here calls std::terminate

// alternative to exceptions for expected failure paths:
std::optional<T>              // maybe absent
std::expected<T, E>           // C++23: value or error, no throw
```

Exceptions for exceptional/unexpected failure; `optional`/error-code return for expected, recoverable "not found" style results.

## Gotchas

- **Dangling references**: returning a reference/pointer to a local, or a `const&` bound to a temporary that then goes out of scope (e.g. storing `const string&` from a function return).
- **Iterator invalidation**: `vector::push_back` can reallocate and invalidate *all* iterators/pointers/references; `erase` invalidates from that point onward — always use the iterator `erase` returns.
- **Object slicing**: assigning a derived object to a base-by-value variable/parameter drops the derived part. Pass/store polymorphic types by reference or pointer, not by value.
- **Rule of Zero violated silently**: adding a destructor without copy/move ctors means the compiler-generated copy still runs — double-free or use-after-free on copy.
- **Use-after-move**: reading a moved-from object's value (not just assigning to it) is a logic bug even though it's not UB — it's "valid but unspecified."
- **Uninitialized locals**: `int x;` has garbage value — unlike Java/C#, no default zero-init for locals.
- **Signed/unsigned comparison**: `int i = -1; unsigned u = 1; if (i < u)` — `i` converts to a huge unsigned value, comparison is false.
- **Dangling `shared_ptr` cycles**: two objects holding `shared_ptr` to each other never hit refcount zero — leak. Break with `weak_ptr`.
- **Returning `&&`-qualified temporaries**: binding a non-const reference to a prvalue doesn't compile, but `const&`/`&&` to a temporary silently extends its lifetime only for that one variable, not for a member you store it in.
- **Undefined behaviour classics**: out-of-bounds indexing (`v[i]` on `vector`, no check — use `.at(i)` for a bounds-checked throw), dereferencing a null/dangling pointer, signed integer overflow, reading an uninitialized variable, modifying an object through two pointers of unrelated types (strict aliasing).
