# Ownership, RAII, and Move Semantics
> **The destructor is the guarantee**: C++ has no `finally`, no `using`, and no GC because it does not need them — cleanup is a property of the type, not of the call site.

**Tier:** Novice  ·  **Lesson handle:** Write an RAII wrapper around a raw resource (a `FILE*` or a POSIX fd) that is move-only, correctly implements the Rule of Five, and cannot leak on any exit path — then prove it by throwing an exception through it and observing the destructor run.

---

## Intuition

Think about a coat check at a theatre.

You hand over your coat and get a numbered tag. The tag is not the coat — it is a claim on the coat. Exactly one tag exists per coat. When you leave, you hand the tag back and the coat comes out. The rule that makes the system work is not politeness; it is that the tag is *physical*. You cannot leave with the coat and the tag. You cannot photocopy the tag. And when you hand the tag to a friend, you no longer have it — the claim moved.

Now consider three different theatres:

- **Theatre A (C#/Java/Go)** has a night janitor. Patrons wander off with tags in their pockets. Every so often the janitor sweeps the building, works out which coats nobody can possibly claim anymore, and returns them to storage. Coats come back eventually. Nobody knows when. If a coat is actually a *fire hose* — a resource that must be released at a specific moment, not eventually — the janitor is useless.

- **Theatre B (manual C)** has a sign: "PATRONS MUST RETURN THEIR TAG." Most do. The ones who are startled by a fire alarm on the way out do not. Those coats are lost forever.

- **Theatre C (C++ with RAII)** has turnstiles. The tag is bonded to the turnstile mechanism. You physically cannot exit the building — through the front door, the side door, or the fire exit during an alarm — without the tag being surrendered as you pass. There is no sign, because there is nothing to remember.

Map it:

- **The coat** is a resource: heap memory, a file descriptor, a socket, a mutex lock, a database connection, a GPU buffer.
- **The tag** is an object with automatic storage duration — a local variable on the stack.
- **Taking the tag** is the constructor. Acquisition *is* initialization: if you hold the object, the resource is held.
- **Surrendering the tag at the turnstile** is the destructor.
- **The fire alarm** is a thrown exception. The turnstile still takes the tag. This is stack unwinding, and it is the entire point.
- **Handing your tag to a friend** is a move: the claim transfers, and your tag stub is now blank.

RAII — Resource Acquisition Is Initialization — is a terrible name for a great idea. The idea is better described by its inverse: *destruction is release, and destruction is guaranteed*.

---

## What's actually happening

### The core guarantee

An object with **automatic storage duration** (a plain local, not `new`ed) has its destructor called when control leaves its scope. Every time. On every path:

```cpp
void f() {
    Guard a;        // ctor runs
    if (x) return;  // ~a runs here
    Guard b;        // ctor runs
    throw Boom{};   // ~b runs, then ~a runs, then the exception propagates
}                   // ~b then ~a run here on the normal path
```

Three properties fall out, and each one matters:

1. **Every exit path.** `return`, `break`, falling off the end, and a thrown exception all destroy the locals in scope.
2. **Reverse construction order.** `b` was built after `a`, so `b` dies first. This is what lets a later object safely depend on an earlier one.
3. **Deterministic.** The destructor runs *at the closing brace*, not "sometime later." You can reason about exactly when the fd closes.

The mechanism behind the exception case is **stack unwinding**: when an exception is thrown, the runtime walks back up the stack frame by frame, running the destructor of every fully-constructed automatic object it passes, until it finds a matching `catch`.

### What this replaces, and why it is better than what you know

This is the single biggest thing to internalize coming from C#.

```csharp
// C# — the cleanup contract lives at the CALL SITE
using (var f = new FileStream(path, FileMode.Open))
{
    Process(f);
}   // Dispose() called here
```

That works — when the caller remembers `using`. If someone writes `var f = new FileStream(path, ...)` without `using`, it compiles, it runs, and the handle leaks until a finalizer (maybe) runs (maybe soon). The type author cannot force correctness. The `IDisposable` contract is **opt-in at every call site**, and there are thousands of call sites.

```cpp
// C++ — the cleanup contract lives in the TYPE
{
    std::ifstream f(path);
    process(f);
}   // ~ifstream runs here. There is no way to not run it.
```

There is no keyword. There is nothing to forget. A caller who does not know `ifstream` closes files still gets a closed file.

| Mechanism | Where the contract lives | Can a caller forget? | Deterministic? | Works for non-memory resources? |
|---|---|---|---|---|
| C++ RAII destructor | The type | No | Yes | Yes |
| C# `using` / `IDisposable` | Every call site | Yes, silently | Yes, *if* used | Yes |
| C# finalizer (`~Foo`) | The type | No | **No** — GC decides, may never run | Poorly |
| Go `defer` | Every function, per call | Yes | Function-scoped | Yes |
| `try`/`finally` | Every call site, verbosely | Yes | Yes | Yes |
| GC (C#/Go/JS) | The runtime | No | **No** | **No** — memory only |

Two clarifications that trip people up:

- **C# finalizers are not destructors.** They are non-deterministic, run on a finalizer thread, may never run at all (process exit), and cannot be relied upon. C++ destructors are deterministic. The syntax `~Foo()` is the same; the semantics are not comparable.
- **Go's `defer` is closer**, but it is still per-call: you write `defer f.Close()` at each acquisition, and `defer` is function-scoped, not block-scoped (until Go 1.22-era loop fixes, `defer` in a loop was a classic leak). RAII binds the release to the type once, forever.

### Smart pointers: RAII applied to ownership itself

The standard library ships three ownership types in `<memory>`. Their differences are entirely about *who is responsible for destroying the pointee*.

**`std::unique_ptr<T>`** — exclusive ownership. Move-only. Zero overhead: with the default deleter, `sizeof(std::unique_ptr<T>) == sizeof(T*)` on every real implementation, and the destructor inlines to a null check plus `delete`. It is a raw pointer that cannot leak.

**`std::shared_ptr<T>`** — shared ownership with a reference count. Copyable. The last owner to be destroyed destroys the pointee. It costs: two pointers wide (object pointer + control block pointer), and every copy/destroy is an **atomic** increment/decrement, because `shared_ptr` must be thread-safe for the refcount even when `T` is not.

**`std::weak_ptr<T>`** — a non-owning observer of a `shared_ptr`-managed object. It does not keep the object alive. You cannot dereference it; you call `.lock()`, which atomically returns a `shared_ptr` (possibly null if the object is gone). Its job is breaking cycles.

### `shared_ptr` is not a GC

Say it out loud. `shared_ptr` is **reference counting**, and reference counting cannot collect cycles:

```cpp
struct Node {
    std::shared_ptr<Node> next;   // A -> B
    std::shared_ptr<Node> prev;   // B -> A   <-- leak
};
```

Two nodes pointing at each other each hold the other's count at 1. Both go out of scope. Neither count reaches zero. Both leak, permanently, and no sanitizer's default configuration will shout at you at the moment of the bug. A tracing GC handles this trivially because it asks "is this reachable from a root," not "does anyone point at it." Reference counting only asks the second question.

The fix is to decide which direction is *ownership* and which is *observation*:

```cpp
struct Node {
    std::shared_ptr<Node> next;   // owns the child
    std::weak_ptr<Node>   prev;   // observes the parent — no count, no cycle
};
```

Parent-owns-child, child-observes-parent is the standard shape. Trees, DOM-like structures, and observer registries all use it.

### The layouts

`unique_ptr` with the default deleter — one pointer, one allocation:

```
  stack                          heap
+-----------------+           +---------------+
| unique_ptr<T>   |           |               |
|   T* ptr  ------+---------->|      T        |
+-----------------+           |               |
   8 bytes                    +---------------+
   (empty-base-optimized      one allocation
    default_delete adds 0)
```

`shared_ptr` built with `shared_ptr<T>(new T(...))` — two pointers, **two** allocations:

```
  stack                          heap
+-----------------+           +---------------+
| shared_ptr<T>   |           |      T        |   <-- allocation #1
|   T* ptr  ------+---------->|               |
|   ctrl*   ---+  |           +---------------+
+-----------------+
                 |            +--------------------+
                 +----------->| control block      |   <-- allocation #2
                              |  strong count (n)  |   atomic
                              |  weak count   (n)  |   atomic
                              |  deleter           |
                              |  allocator         |
                              |  T* (back-pointer) |
                              +--------------------+
   16 bytes
```

`std::make_shared<T>(...)` — two pointers, **one** allocation, object embedded in the control block:

```
  stack                          heap
+-----------------+           +--------------------+
| shared_ptr<T>   |           | control block      |   <-- single allocation
|   T* ptr  ------+------+    |  strong count      |
|   ctrl*   ---+  |      |    |  weak count        |
+-----------------+      |    |  deleter/allocator |
                 |       +--->|  T (in place)      |
                 +----------->|                    |
                              +--------------------+
```

`make_shared` is one allocation instead of two, and it puts the count next to the object so touching the count warms the same cache line. That is why it is the default advice. The tradeoff is real and worth knowing: **the single block cannot be freed until the last `weak_ptr` dies**, because the counts live in the same allocation as the object. The object's destructor runs when the strong count hits zero, but a big `T`'s *bytes* stay resident as long as any `weak_ptr` observes it. For a 10 MB object with a long-lived `weak_ptr`, that is a real problem, and the two-allocation form is correct there.

`make_unique` and `make_shared` also exist for exception safety and for not writing `new`. Prefer them; the plain-`new` forms are the exception, not the rule.

### Move semantics: what `std::move` actually does

This is the most misnamed function in the standard library.

**`std::move` does not move anything.** It is a cast. It is, near enough, this:

```cpp
template <typename T>
constexpr std::remove_reference_t<T>&& move(T&& t) noexcept {
    return static_cast<std::remove_reference_t<T>&&>(t);
}
```

It produces an **rvalue reference** (`T&&`) — a value category that means "this object is expiring; you may cannibalize it." It generates zero machine instructions. All it does is change which overload the compiler picks:

```cpp
void sink(const Widget&);  // copy overload
void sink(Widget&&);       // move overload

Widget w;
sink(w);              // lvalue  -> picks const Widget&  -> copies
sink(std::move(w));   // rvalue  -> picks Widget&&       -> moves
```

The *moving* happens inside the move constructor or move assignment operator that you (or the compiler) wrote. `std::move` just makes that overload eligible. If a type has no move constructor, `std::move` on it silently produces a copy — no error, no warning.

### The moved-from state

After `auto b = std::move(a);` what is `a`?

The standard's answer for library types: **valid but unspecified**. Not destroyed. Not poisoned. Not null (necessarily). You may call any operation with no preconditions — destruction, assignment, `clear()`, `size()` — but you may not assume a value.

```cpp
std::string a = "hello";
std::string b = std::move(a);
// a is a valid std::string. It might be "". It might still be "hello"
// (small-string optimization — short strings are often copied, not stolen).
// Reading a.size() is DEFINED. Depending on the answer is a BUG.
a = "reassigned";   // fine — assignment has no precondition
```

For your *own* types you choose the moved-from state, and there is exactly one right answer: **a state whose destructor is a harmless no-op.** That is the invariant that makes the whole thing safe, and it is the subtle point the artifact below turns on.

### Rule of Zero, Three, and Five

The five "special member functions" that manage lifetime:

1. Destructor
2. Copy constructor
3. Copy assignment operator
4. Move constructor
5. Move assignment operator

**Rule of Zero** — the destination. Do not write any of them. Compose your class out of types that already manage themselves (`std::string`, `std::vector`, `std::unique_ptr`), and the compiler generates all five correctly, member-wise, for free. Most classes you write should declare none of the five.

```cpp
// Rule of Zero. Copyable, movable, leak-proof. You wrote nothing.
struct Session {
    std::string       user;
    std::vector<int>  history;
    std::unique_ptr<Connection> conn;   // this member makes Session move-only
};
```

**Rule of Three** (pre-C++11 legacy) — if you write any of destructor / copy ctor / copy assign, you almost certainly need all three, because the reason you wrote one (you own a raw resource) applies to the others.

**Rule of Five** — the modern form. If you manage a raw resource directly, define all five, and think hard about whether copying even makes sense. Often it does not, and the right answer is `= delete` on the copy operations: **move-only**. That is the shape of `unique_ptr`, `std::thread`, `std::fstream`, `std::mutex`'s lock guards, and the artifact below.

### The trap: declaring a destructor silently kills your moves

This one costs real performance in real codebases and produces no diagnostic.

The rules for implicit generation are asymmetric and unforgiving:

- Declaring **any** of destructor, copy ctor, or copy assign → move ctor and move assign are **not generated**.
- Declaring a move operation → copy operations are **deleted**.

So:

```cpp
struct Buffer {
    std::vector<char> data;   // 100 MB
    ~Buffer() { log("Buffer gone"); }   // <-- innocent-looking logging destructor
};

Buffer b = makeBuffer();
std::vector<Buffer> v;
v.push_back(std::move(b));   // COPIES 100 MB. std::move did nothing.
```

Because you declared `~Buffer()`, the move constructor was never generated. Overload resolution falls back to the copy constructor — which *is* still generated (deprecated, but generated) — and `std::move`'s rvalue binds happily to `const Buffer&`. It compiles. It is correct. It is 100 MB of memcpy per push_back, and nothing tells you.

The fixes, in order of preference:

1. **Delete the destructor.** Did you actually need it? Rule of Zero.
2. If you truly need it, declare all five explicitly, defaulting what you can:

```cpp
struct Buffer {
    std::vector<char> data;

    ~Buffer() { log("Buffer gone"); }
    Buffer(const Buffer&)            = default;
    Buffer& operator=(const Buffer&) = default;
    Buffer(Buffer&&) noexcept        = default;   // back on the menu
    Buffer& operator=(Buffer&&) noexcept = default;
};
```

`= default` is not a formality — it re-enables the member-wise implementation the compiler suppressed.

### Ownership in the signature

The payoff of all this is API design. A C++ function signature can state its lifetime contract precisely, and a reader needs no docs:

| Signature | Meaning | Caller's obligation |
|---|---|---|
| `void f(std::unique_ptr<T> p)` | **Transfers ownership in.** `f` now frees it. | Must `std::move` at the call site — the compiler enforces it. |
| `std::unique_ptr<T> f()` | **Transfers ownership out.** Caller frees it. | Keep the return value or it dies immediately. |
| `void f(std::shared_ptr<T> p)` | `f` **takes a share.** May outlive the caller. | None — but you paid an atomic refcount bump. |
| `void f(const std::shared_ptr<T>& p)` | Usually a **code smell** — means "I want to observe" but says "I might share." | Prefer `const T&`. |
| `void f(T& t)` / `void f(const T& t)` | **Borrows.** Non-owning, non-null, must outlive the call. Cannot be reseated. | Keep it alive for the duration of the call. |
| `void f(T* t)` | **Borrows, possibly absent.** Non-owning. Never `delete` a `T*` parameter. | May pass `nullptr`. |
| `void f(std::span<T>)` / `f(std::string_view)` | **Views** a contiguous range. Non-owning. | Backing store must outlive the call. |
| `void f(T t)` | **Takes a copy** (or a moved-in value). Independent object. | None. |

The rule that makes C++ reviewable: **a raw pointer or reference never owns.** If ownership is in play, a smart pointer says so. Then `delete` appears nowhere in your codebase and a reviewer can check lifetime from declarations alone.

---

## The workflow (copy this)

1. **Ask if you need to manage anything at all.** Compose from `std::string`, `std::vector`, `std::unique_ptr`, `std::fstream`. If you can, stop here — Rule of Zero, write none of the five. This is the answer roughly 95% of the time.

2. **If you own a raw resource, define the invariant first.** Write it down as a comment: "`fd_ >= 0` means we own an open descriptor; `fd_ == -1` means we own nothing and the destructor must do nothing." Every one of the five members exists to maintain this.

3. **Constructor acquires.** Do the `open`/`malloc`/`lock` in the member-init list or the body. On failure, **throw** — a constructor that throws means the object never existed, so its destructor never runs, so there is nothing to clean up.

4. **Destructor releases, and never throws.** Destructors are implicitly `noexcept`. An exception escaping a destructor during unwinding calls `std::terminate`. Swallow errors or log them; do not throw.

5. **Delete the copy operations** unless copying the resource is genuinely meaningful (what does it mean to copy a file descriptor? usually nothing good).

6. **Write the move constructor** as: steal the handle, and *leave the source in the empty state*. `std::exchange(other.fd_, -1)` does both in one expression.

7. **Write the move assignment** as: release what you currently hold, then steal. Guard self-assignment. Return `*this`.

8. **Mark both move operations `noexcept`.** They must not throw — you are only moving handles — and the standard library checks this flag to decide whether it can move during a `vector` reallocation while preserving the strong exception guarantee.

9. **Prove it.** Throw an exception through a scope holding the object and watch the destructor fire. Run under ASan/LSan and confirm zero leaks. Run under `valgrind --track-fds=yes` for fd leaks specifically.

---

## Produce the artifact

A move-only RAII wrapper around a POSIX file descriptor, implementing the Rule of Five, proven by throwing through it.

```cpp
// raii_fd.cpp
//   g++ -std=c++20 -Wall -Wextra -fsanitize=address,undefined raii_fd.cpp -o raii_fd
//   ./raii_fd

#include <fcntl.h>       // ::open, O_WRONLY, O_CREAT, O_TRUNC
#include <unistd.h>      // ::close, ::write
#include <sys/types.h>   // ssize_t, mode_t

#include <cerrno>
#include <cstddef>
#include <cstdio>
#include <stdexcept>
#include <string>
#include <string_view>
#include <system_error>
#include <utility>       // std::exchange, std::move
#include <vector>

// ---------------------------------------------------------------------------
// FileDescriptor
//
// INVARIANT:  fd_ >= 0  ==> we exclusively own an open descriptor.
//             fd_ == -1 ==> we own nothing; destruction must be a no-op.
//
// Every one of the five special members below exists to maintain that single
// invariant. Read each one asking: "does this leave both objects satisfying it?"
// ---------------------------------------------------------------------------
class FileDescriptor {
public:
    // Default: owns nothing. Valid, destructible, does nothing on death.
    FileDescriptor() noexcept : fd_(-1) {}

    // ACQUIRE. If open() fails we throw, which means this object never
    // finished construction -- so its destructor will NOT run, and there is
    // no half-built resource to clean up. That is why constructors throw
    // instead of setting an "isValid" flag: there is no invalid state to leak.
    explicit FileDescriptor(const char* path, int flags, mode_t mode = 0644)
        : fd_(::open(path, flags, mode)) {
        if (fd_ < 0) {
            throw std::system_error(errno, std::generic_category(),
                                    std::string("open failed: ") + path);
        }
        std::printf("    [ctor]        acquired fd %d  (%s)\n", fd_, path);
    }

    // RELEASE. Implicitly noexcept. Runs on EVERY exit path from the enclosing
    // scope, including stack unwinding from a thrown exception.
    ~FileDescriptor() { close_if_open(); }

    // (2)(3) Copy operations DELETED. Two owners of one fd means a double
    // close(), which in a threaded program can close a descriptor another
    // thread just reopened onto the same number. This class is move-only.
    FileDescriptor(const FileDescriptor&)            = delete;
    FileDescriptor& operator=(const FileDescriptor&) = delete;

    // (4) MOVE CONSTRUCT. std::exchange does both halves atomically-in-source:
    // read other.fd_ into ours, and write -1 back into other.fd_ so that the
    // source is left in the "owns nothing" state. Its destructor becomes a no-op.
    // noexcept because we only shuffle an int -- nothing here can fail.
    FileDescriptor(FileDescriptor&& other) noexcept
        : fd_(std::exchange(other.fd_, -1)) {
        std::printf("    [move ctor]   stole fd %d\n", fd_);
    }

    // (5) MOVE ASSIGN. Order matters: release what WE hold first (or we leak
    // it), then steal. The self-assignment guard is not paranoia -- without it,
    // `a = std::move(a)` closes our own fd and then "steals" the closed value.
    FileDescriptor& operator=(FileDescriptor&& other) noexcept {
        if (this != &other) {
            close_if_open();                     // don't leak our current fd
            fd_ = std::exchange(other.fd_, -1);  // take theirs, blank theirs
            std::printf("    [move asgn]   stole fd %d\n", fd_);
        }
        return *this;
    }

    int  get()   const noexcept { return fd_; }
    bool valid() const noexcept { return fd_ >= 0; }

    // Escape hatch: give up ownership WITHOUT closing. The caller is now
    // responsible. Mirrors unique_ptr::release(), and is equally dangerous.
    [[nodiscard]] int release() noexcept { return std::exchange(fd_, -1); }

    // Real work. write(2) is allowed to write fewer bytes than asked and to
    // fail with EINTR, so a single ::write call is a bug. Throwing from here
    // is exactly what we want to test: the fd must still close.
    void write_all(std::string_view s) {
        const char* data = s.data();
        std::size_t len  = s.size();
        while (len > 0) {
            const ssize_t n = ::write(fd_, data, len);
            if (n < 0) {
                if (errno == EINTR) continue;   // interrupted, not failed
                throw std::system_error(errno, std::generic_category(), "write failed");
            }
            data += n;
            len  -= static_cast<std::size_t>(n);
        }
    }

private:
    void close_if_open() noexcept {
        if (fd_ >= 0) {
            std::printf("    [dtor]        closing fd %d\n", fd_);
            ::close(fd_);
            fd_ = -1;   // re-establish the invariant even mid-destruction
        }
    }

    int fd_;
};

// ---------------------------------------------------------------------------
```

```mermaid
stateDiagram-v2
    [*] --> OwnsNothing: default ctor
    [*] --> OwnsFd: ctor(path) succeeds
    OwnsFd --> OwnsNothing: moved from (source)
    OwnsFd --> OwnsNothing: release()
    OwnsNothing --> OwnsFd: move ctor/assign (destination)
    OwnsFd --> [*]: dtor closes fd
    OwnsNothing --> [*]: dtor is a no-op
```

*The whole class exists to keep every transition consistent with this one invariant.*

```cpp
// raii_fd.cpp (continued)

static void risky_work(FileDescriptor& fd, bool explode) {
    fd.write_all("some payload\n");
    if (explode) {
        throw std::runtime_error("simulated mid-operation failure");
    }
}

// Two descriptors in one scope. Watch the destruction ORDER on both paths.
static void scope_demo(bool explode) {
    std::printf("  scope_demo(explode=%s) entered\n", explode ? "true" : "false");

    FileDescriptor a("/tmp/raii-demo-a.txt", O_WRONLY | O_CREAT | O_TRUNC);
    FileDescriptor b("/tmp/raii-demo-b.txt", O_WRONLY | O_CREAT | O_TRUNC);

    risky_work(b, explode);

    std::printf("  scope_demo returning normally\n");
}   // ~b then ~a -- reverse construction order, on BOTH exit paths

static void move_demo() {
    std::printf("  move_demo entered\n");

    FileDescriptor src("/tmp/raii-demo-c.txt", O_WRONLY | O_CREAT | O_TRUNC);
    std::printf("    src owns fd %d\n", src.get());

    FileDescriptor dst = std::move(src);   // move ctor
    std::printf("    after move: src.valid()=%s  dst owns fd %d\n",
                src.valid() ? "true" : "false", dst.get());
    // src is now the "owns nothing" state. Its destructor will do nothing.
    // Note: src is still a VALID FileDescriptor -- calling src.valid() is
    // well-defined. Calling src.write_all(...) would not be.

    // A move-only type in a vector. Reallocation moves rather than copies --
    // it has no choice, copying is deleted.
    std::vector<FileDescriptor> pool;
    pool.reserve(2);
    pool.push_back(std::move(dst));
    pool.emplace_back("/tmp/raii-demo-d.txt", O_WRONLY | O_CREAT | O_TRUNC);
    std::printf("    pool holds %zu descriptors\n", pool.size());
}   // ~vector destroys each element; each element closes its fd

int main() {
    std::printf("--- 1. normal exit path ---\n");
    scope_demo(false);

    std::printf("\n--- 2. exception exit path ---\n");
    try {
        scope_demo(true);
    } catch (const std::exception& e) {
        // Both destructors already ran, during unwinding, BEFORE we got here.
        std::printf("  caught in main: %s\n", e.what());
    }

    std::printf("\n--- 3. move semantics ---\n");
    move_demo();

    std::printf("\nall descriptors closed, no leaks\n");
    return 0;
}
```

### Step-by-step trace

Run it. The output is the proof:

```
--- 1. normal exit path ---
  scope_demo(explode=false) entered
    [ctor]        acquired fd 3  (/tmp/raii-demo-a.txt)
    [ctor]        acquired fd 4  (/tmp/raii-demo-b.txt)
  scope_demo returning normally
    [dtor]        closing fd 4
    [dtor]        closing fd 3

--- 2. exception exit path ---
  scope_demo(explode=true) entered
    [ctor]        acquired fd 3  (/tmp/raii-demo-a.txt)
    [ctor]        acquired fd 4  (/tmp/raii-demo-b.txt)
    [dtor]        closing fd 4
    [dtor]        closing fd 3
  caught in main: simulated mid-operation failure
```

1. `a` constructs, `::open` returns fd 3 (0/1/2 are stdin/stdout/stderr). The invariant holds: `fd_ >= 0`, we own it.
2. `b` constructs, fd 4.
3. `risky_work` throws. **No `catch` exists inside `scope_demo`.**
4. Stack unwinding begins. The runtime walks out of `risky_work`'s frame, then out of `scope_demo`'s frame, destroying every fully-constructed automatic object it passes — `b` first, then `a`, reverse construction order.
5. Both fds close. Note the ordering in the output: the destructors print **before** `caught in main`. Cleanup completed before the handler ran.
6. `main`'s `catch` receives the exception.

Read that again against the C# equivalent. Getting the same guarantee there requires `using` (or `try`/`finally`) around *both* streams at *every* call site, forever, by every future maintainer. Here it is a property of `FileDescriptor` and there is no way to opt out.

The move section shows the other half:

```
--- 3. move semantics ---
  move_demo entered
    [ctor]        acquired fd 3  (/tmp/raii-demo-c.txt)
    src owns fd 3
    [move ctor]   stole fd 3
    after move: src.valid()=false  dst owns fd 3
    [move asgn]   ...              (or [move ctor], depending on vector internals)
    [ctor]        acquired fd 4  (/tmp/raii-demo-d.txt)
    pool holds 2 descriptors
    [dtor]        closing fd 3
    [dtor]        closing fd 4
```

fd 3 was acquired **once** and closed **once**, despite living in three different objects along the way. That is the whole point: ownership moved, the resource did not.

### The subtlest correctness point

It is not `std::exchange`. It is this:

> **The moved-from state must be a state whose destructor is correct.**

Every move leaves *two* live objects. Both will be destroyed. The source's destructor runs whether you thought about it or not — moving does not end its lifetime, it just empties it. So a move operation is only correct if the state it leaves behind is one the destructor handles harmlessly.

If the move constructor were written the obvious way:

```cpp
// BROKEN
FileDescriptor(FileDescriptor&& other) noexcept : fd_(other.fd_) {}
//                                                ^^^^^^^^^^^^^^
//                                    forgot to blank other.fd_
```

it compiles, it passes a naive test, and it is a **double close**. Both objects now believe they own fd 3. Both destructors call `::close(3)`. The second close either fails harmlessly (EBADF, silently ignored) — or, in a threaded server where another thread called `::open` in between and got fd 3 back, it closes *that* thread's live socket. The bug manifests as a mysterious connection drop somewhere else entirely, under load only. This class of bug is why `std::exchange` is idiomatic here: it makes forgetting the blanking step syntactically impossible.

The same reasoning drives the `close_if_open()` call at the top of move assignment. Skip it and you do not double-close — you leak, silently, one fd per assignment, until the process hits `RLIMIT_NOFILE` and `open` starts failing hours into a run.

Two objects, one invariant, both destructors correct. That is the checklist.

---

## Pitfalls

### 1. Declaring a destructor silently deletes your move operations

**Symptom:** A `push_back(std::move(x))` or a return-by-value is inexplicably slow. Profiler shows `memcpy` or a copy constructor you thought was never called. No warning, no error.

**What happens:** Declaring a destructor (even `~Foo() = default;`, even an empty one that just logs) suppresses implicit generation of the move constructor and move assignment operator. `std::move` still compiles — the rvalue binds to `const Foo&` — so you get a copy with no diagnostic.

**Fix:** Prefer Rule of Zero and delete the destructor. If the destructor is genuinely needed, declare all five and `= default` the ones you do not need to customize. Add a compile-time assertion to lock it in: `static_assert(std::is_move_constructible_v<Foo>);`

---

### 2. Assuming a moved-from object is empty or null

**Symptom:** Works on GCC, breaks on MSVC. Or works for long strings, breaks for short ones.

**What happens:** The standard says moved-from library types are "valid but unspecified." `std::string` with small-string optimization may leave the source unchanged, because copying 15 bytes inline is cheaper than any pointer shuffle. `std::vector` typically leaves the source empty, but that is an implementation choice, not a guarantee.

**Fix:** After moving from an object, either destroy it or assign it a fresh value before reading it. Never assert on its contents. The one exception is `unique_ptr` and `shared_ptr`, where the standard *does* guarantee the source is null after a move.

---

### 3. `shared_ptr` cycles leak

**Symptom:** Memory grows without bound in a long-running process. LeakSanitizer reports blocks still reachable at exit; the objects' destructors never ran.

**What happens:** Reference counting cannot detect cycles. `A` holds a `shared_ptr` to `B`, `B` holds one back to `A`. Both counts stay at 1 forever. This is exactly the case a tracing GC handles for free, so it is a bug shape you have never had to think about.

**Fix:** Decide the ownership direction explicitly. The owner holds `shared_ptr`; the back-reference holds `weak_ptr` and calls `.lock()` to use it. If you cannot name an owner, you probably want an arena or an index-based graph instead of pointers.

---

### 4. Throwing from a destructor

**Symptom:** `terminate called without an active exception`, or process abort during error handling with no useful stack.

**What happens:** Destructors are implicitly `noexcept` since C++11. If a destructor throws while the stack is already unwinding from another exception, the runtime cannot decide which exception wins and calls `std::terminate` immediately.

**Fix:** Destructors must swallow or log, never propagate. If a resource's release can genuinely fail in a way callers must know about (a buffered flush, a transaction commit), expose an explicit `close()`/`commit()` that can throw, and have the destructor do a best-effort silent release as backstop. `std::ofstream` works exactly this way.

---

### 5. `shared_ptr` where `unique_ptr` would do

**Symptom:** Atomic contention showing up in a profile. Ownership becomes untraceable — nobody can say when an object dies, so nobody can reason about the code.

**What happens:** `shared_ptr` is reached for reflexively by people whose instinct is "a reference, like C#." Every copy is an atomic increment; every destruction an atomic decrement plus a branch. Under contention across cores, that cache line ping-pongs. Worse than the cost is the design damage: shared ownership means *nobody* owns it, and lifetime becomes emergent rather than designed.

**Fix:** Default to `unique_ptr`. Escalate to `shared_ptr` only when you can name two independent owners whose lifetimes genuinely cannot be ordered. Pass `const T&` to functions that merely need to look at the object — they do not need a share.

---

### 6. Raw `new`/`delete` and the resulting leak on the exception path

**Symptom:** A leak that only appears when an error path fires — invisible in the happy-path tests that make up your suite.

**What happens:**
```cpp
void f() {
    Widget* w = new Widget();
    mayThrow();      // <-- leaks w
    delete w;
}
```
The `delete` is skipped by unwinding. This is the C# `IDisposable` failure mode with no finalizer to bail you out.

**Fix:** `auto w = std::make_unique<Widget>();` and delete the `delete`. In modern C++ the words `new` and `delete` should appear only inside allocator and container implementations.

---

### 7. Two owners from one raw pointer

**Symptom:** `free(): double free detected in tcache 2`, or ASan's `attempting double-free`, with a stack trace pointing at a destructor that looks perfectly innocent.

**What happens:**
```cpp
Widget* raw = new Widget();
std::shared_ptr<Widget> a(raw);
std::shared_ptr<Widget> b(raw);   // SECOND, INDEPENDENT control block
```
Each `shared_ptr` created from a raw pointer makes its *own* control block. Two counts, each reaching zero, each deleting the same object.

**Fix:** Never construct a smart pointer from a raw pointer that another smart pointer already manages. Use `make_shared`/`make_unique` so the raw pointer never has a name to be reused. If you must share from inside the object, inherit `std::enable_shared_from_this<T>` and call `shared_from_this()`.

---

### 8. Move operations not marked `noexcept`

**Symptom:** `std::vector` reallocation copies instead of moving for a copyable type, quietly halving your throughput.

**What happens:** `vector` growth must preserve the strong exception guarantee: if reallocation fails partway, the original vector must be untouched. Moving elements is not undoable, so `vector` uses `std::move_if_noexcept` — it moves only if the move constructor is `noexcept` **or** the type is not copy-constructible. A copyable type with a throwing (or unmarked) move constructor gets copied.

**Fix:** Mark move constructors and move assignment `noexcept`. They almost always are — you are shuffling handles, not allocating. Assert it: `static_assert(std::is_nothrow_move_constructible_v<Foo>);` (A move-only type like `FileDescriptor` gets moved regardless, since copying is unavailable — but mark it anyway, both for correctness documentation and because the constraint may change.)

---

## Terms used

**RAII (Resource Acquisition Is Initialization)**
Binding a resource's lifetime to an object's lifetime: the constructor acquires, the destructor releases. Named badly — the guarantee that matters is on the destruction side.

**automatic storage duration**
The lifetime of an ordinary local variable: created at its declaration, destroyed at the end of its enclosing scope. This is the storage class RAII depends on.

**deterministic destruction**
The property that the destructor runs at a statically known point (the closing brace), not at a time chosen by a runtime. The contrast with GC finalization is the whole reason RAII works for non-memory resources.

**stack unwinding**
The process of walking back up the call stack after a `throw`, running the destructor of every fully-constructed automatic object encountered, until a matching handler is found.

**special member functions**
The six the compiler may generate: default constructor, destructor, copy constructor, copy assignment, move constructor, move assignment. The last five are the ones that govern lifetime.

**Rule of Zero**
Design so that you declare none of the special members — compose from self-managing types and let the compiler generate all of them correctly. The target state for almost every class.

**Rule of Three / Rule of Five**
If you manage a raw resource, you must define destructor + copy ctor + copy assign (Three, pre-C++11), plus move ctor + move assign (Five, modern). Declaring some but not all is where the bugs live.

**rvalue reference (`T&&`)**
A reference that binds to expiring values. Its presence in an overload signals "you may cannibalize this object." Distinct from an lvalue reference `T&`, which binds to named objects.

**`std::move`**
An unconditional cast to an rvalue reference. Generates no code and moves nothing; it only changes overload resolution so a move operation becomes eligible.

**moved-from state**
The state of the source object after a move. For standard library types: valid but unspecified — destructible and assignable, but with no guaranteed value. For your own types: whatever you leave, and it must be a state your destructor handles.

**`std::unique_ptr<T>`**
Exclusive-ownership smart pointer. Move-only, one pointer wide with the default deleter, zero runtime overhead over a raw pointer. The default choice for owning heap objects.

**`std::shared_ptr<T>`**
Shared-ownership smart pointer using an atomic reference count in a separately-tracked control block. Two pointers wide. Copies and destructions cost atomics. Not a garbage collector — cycles leak.

**`std::weak_ptr<T>`**
A non-owning observer of a `shared_ptr`-managed object. Does not affect the strong count. Not dereferenceable; call `.lock()` to attempt to obtain a `shared_ptr`. The tool for breaking reference cycles.

**control block**
The heap-allocated bookkeeping structure behind a `shared_ptr`: strong count, weak count, deleter, allocator. `make_shared` fuses it into the same allocation as the object; `shared_ptr(new T)` allocates it separately.

**`std::make_unique` / `std::make_shared`**
Factory functions that construct the object and its owner together. `make_shared` performs a single allocation for object plus control block. Prefer both over raw `new`.

**move-only type**
A type whose copy operations are deleted but whose move operations exist. Models a resource that cannot meaningfully be duplicated: `std::unique_ptr`, `std::thread`, `std::fstream`, the artifact above.

**`noexcept`**
A promise that a function will not throw. On move operations it is load-bearing: `std::vector` inspects it (via `move_if_noexcept`) to decide whether it may move elements during reallocation while preserving the strong exception guarantee.

**`std::exchange`**
`<utility>` function that assigns a new value to an object and returns its old value. The idiomatic one-expression way to write "steal the handle and blank the source" in a move operation.

**strong exception guarantee**
An operation either succeeds or leaves the program state exactly as it was. `std::vector::push_back` provides it, which is why it cares about `noexcept` moves.

---

## Going deeper

### Where this shows up in real systems

- **`std::lock_guard` / `std::scoped_lock`** are RAII in four lines: constructor locks the mutex, destructor unlocks. Exception in a critical section? The lock still releases. Compare to remembering `finally { mutex.ReleaseMutex(); }` at every call site.
- **`std::fstream`** closes on destruction. There is no leaked-file-handle bug shape in idiomatic C++.
- **LLVM and Clang** are built on `unique_ptr` ownership plus arena allocation; the codebase deliberately avoids `shared_ptr` in the core precisely because emergent lifetime makes a compiler hard to reason about.
- **Chromium** codifies this in its style guide: `unique_ptr` to express and transfer ownership, raw pointers for non-owning references, and `scoped_refptr`/`base::WeakPtr` for the genuinely shared cases. The rule "raw pointers never own" is enforced at review.
- **Rust's ownership model is RAII made mandatory and checked.** `Drop` is the destructor, `Box<T>` is `unique_ptr`, `Rc<T>`/`Arc<T>` are `shared_ptr` (and `Weak<T>` exists for exactly the same cycle reason). The difference is that Rust's borrow checker verifies at compile time what C++ asks you to get right by discipline. Understanding RAII is understanding most of what Rust formalized.

### Common misconceptions, collected

- *"`std::move` moves the object."* No. It is a cast. It generates zero instructions.
- *"`shared_ptr` is C++'s garbage collector."* No. It is reference counting. It leaks cycles; a tracing GC does not.
- *"A moved-from object is empty/null/dead."* Only for `unique_ptr` and `shared_ptr` is null guaranteed. Everything else is "valid but unspecified," and it is still alive — its destructor will run.
- *"RAII is just `using`/`try-finally` with different syntax."* No. Those are opt-in at the call site and can be forgotten. RAII cannot be opted out of.
- *"Smart pointers are slow."* `unique_ptr` compiles to the same code as a raw pointer at any optimization level. `shared_ptr` is the one with a real cost, and it is the one people overuse.
- *"I should write destructors to be safe."* The opposite. Every destructor you write is a chance to break the Rule of Five and silently lose your moves.

### Further reading

- [C++ Core Guidelines — Resource Management (R.*)](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-resource) — the normative rules, written by Stroustrup and Sutter. R.1 (manage resources automatically), R.3 (a raw pointer is non-owning), and R.20–R.24 (the smart pointer rules) are the ones to internalize; the reasoning under each rule is more valuable than the rule.
- [Scott Meyers, *Effective Modern C++*, Items 17–25](https://www.oreilly.com/library/view/effective-modern-c/9781491908419/) — Item 17 is the definitive treatment of the special-member-generation rules that cause pitfall #1, and Items 18–21 cover the smart pointers. Fifteen years on it remains the clearest account of why these rules are the shape they are.
- [Herb Sutter, "Guru of the Week" #100–#102 (on `unique_ptr` and value semantics)](https://herbsutter.com/gotw/) — the GotW puzzles train exactly the reflex you want: look at a signature and immediately know who owns what.
- [Raymond Chen, "Inside STL: The different types of shared\_ptr control blocks"](https://devblogs.microsoft.com/oldnewthing/20230821-00/?p=108626) — a short, concrete walk through what a real implementation actually puts in the control block and why `make_shared`'s single allocation has the weak-count tradeoff. Read it when the ASCII diagram above stops feeling like enough.
- [cppreference: `std::unique_ptr`](https://en.cppreference.com/w/cpp/memory/unique_ptr) and [`std::shared_ptr`](https://en.cppreference.com/w/cpp/memory/shared_ptr) — the normative interface, including the custom-deleter mechanics that let `unique_ptr` wrap a `FILE*` or an fd without writing the artifact class at all.
- [Sean Parent, "Better Code: Runtime Polymorphism" (talk)](https://sean-parent.stlab.cc/papers-and-presentations/) — the argument that pointer-based ownership graphs are usually a design failure, and that value semantics plus type erasure gets you further. It is the natural counter-argument to everything in this lesson, and worth holding in tension.

### Bridge to L04

The artifact you just wrote is hard-coded to `int fd_`. To wrap a `FILE*`, a socket, a mutex, or a GPU buffer you would copy the whole class and change one type — five special members duplicated per resource. That is exactly the itch templates scratch: write the ownership *pattern* once, and let the compiler stamp out a version per resource type. `std::unique_ptr<T, Deleter>` is precisely that generalization, and now that you know what it is doing, the declaration reads as a specification rather than as noise.

L04 covers what that stamping-out actually is — instantiation as code generation, not the type-erased generics you know from C#, and not the vanishing generics of TypeScript. It is where the error messages get bad, and where C++20 concepts make them good again.

The mental leap from L03 to L04 is from *"I control this object's lifetime"* to *"I write a pattern and the compiler writes the objects."*
