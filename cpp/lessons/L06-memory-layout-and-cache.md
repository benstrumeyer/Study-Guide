# Memory: Stack, Heap, Layout, and Cache
> **The CPU does not fetch bytes**: it fetches 64-byte cache lines from a hierarchy that spans two orders of magnitude in latency, and where your objects live decides your performance more often than which algorithm you picked.

**Tier:** Intermediate  ·  **Lesson handle:** Benchmark the same traversal over `vector<Widget>` versus `vector<Widget*>` (shuffled), predict the ratio from cache-line reasoning first, then measure it — and separately, reorder a struct's fields to shrink `sizeof` and explain the padding you removed.

---

## Intuition

You are a line cook. There are three places your ingredients can be.

**On your cutting board**, within arm's reach. Grabbing something costs nothing — you do not even think about it. But the board is small, and when you finish a dish you sweep it clean in one motion. You do not carefully put each item away; the whole board resets at once, instantly, for free.

**In the walk-in cooler**, thirty seconds away down the hall. Enormous. Holds anything. But each trip is a trip: you walk, you find the shelf, you walk back. And crucially — you must remember to *return* what you borrowed, and exactly once. Return it twice and you have corrupted the inventory. Never return it and the cooler fills up with things nobody is using until there is no room for anything.

**On the prep shelf above the board**: a fixed set of things that were there when the restaurant opened and will be there when it closes. Salt, oil, the tasting spoons. You never allocate or free them.

Now, the part that is not obvious and that dominates everything.

When you walk to the cooler for one lemon, you do not come back with one lemon. **You come back with the whole crate.** The walk is the expensive part; the crate is free. So if the next four things you need are also in that crate, you got them for nothing. If your next four items are in four different crates on four different shelves, you make four trips.

This is the entire lesson.

- The **cutting board** is the stack: allocation is a pointer bump, deallocation is free, the whole frame resets when the function returns, and it is small (typically 1–8 MB).
- The **walk-in** is the heap: unbounded, but every allocation is a real function call into an allocator, and every one must be freed exactly once.
- The **prep shelf** is static storage: allocated before `main`, alive until after it.
- **The crate is the cache line.** 64 bytes on every x86-64 CPU you will meet. The hardware never fetches less. Arranging your data so that the things you need next are in the crate you just fetched is called **locality**, and it is worth a factor of ten in real programs.

The line cook who plates fast is not the one with a better algorithm for chopping. It is the one whose mise en place puts the next thing where the last thing was.

---

## What's actually happening

### Storage duration: where does this object live and when does it die

C++ has four storage durations. This is not an implementation detail; it is a property of every declaration you write.

| Duration | Declared as | Lives from | Lives until | Cost to create |
|---|---|---|---|---|
| **automatic** | a local variable | its declaration | end of enclosing scope | a subtraction (usually zero — folded into one frame setup) |
| **static** | namespace-scope, or `static` local | before `main` (or first use, for function-locals) | after `main` returns | zero at runtime (`.data`/`.bss`) |
| **thread_local** | `thread_local` | thread start / first use | thread exit | a TLS slot; access has an indirection |
| **dynamic** | `new` / `make_unique` / a container growing | the `new` | the matching `delete` | a call into the allocator: tens to hundreds of cycles |

And the decision table:

| | Stack (automatic) | Heap (dynamic) | Static | `thread_local` |
|---|---|---|---|---|
| Allocation cost | ~0 (pointer bump) | 20–200+ cycles typical; worse under contention or on `mmap` | 0 (at load time) | ~0 after first access |
| Deallocation cost | 0 (frame pop) | 20–100+ cycles; must happen exactly once | 0 | 0 |
| Size limit | ~1 MB (Windows default) to 8 MB (typical Linux main thread) | address space / RAM | fixed at link time | per-thread, like static |
| Size known at | compile time | runtime | compile time | compile time |
| Locality | excellent — the hot frames are always in L1 | depends entirely on the allocator and your access pattern | good | good |
| Thread safety | inherently per-thread | allocator is thread-safe; your data is not | shared — needs synchronization | inherently per-thread |
| Lifetime bugs possible | dangling reference to a dead frame | leak, double-free, use-after-free | static init order fiasco | mostly none |
| Use when | **default** — anything scoped to the call | size unknown at compile time, or must outlive the frame | genuine program-wide constants | per-thread caches, counters, RNG state |

**Default to automatic storage.** This is the single largest mental shift from C#, and it is not a micro-optimization — it is idiomatic C++.

### The stack really is a pointer bump

Here is what a stack frame costs. Consider:

```cpp
int compute(int n) {
    int scratch[64];
    Widget w;
    // ...
}
```

The compiler emits something like `sub rsp, 288` on entry and `add rsp, 288` on exit (or just `leave`). **That is the allocation.** One arithmetic instruction, and it covers `scratch`, `w`, and everything else in the frame at once. Adding a fifth local costs literally nothing beyond the constant in that `sub`.

Deallocation costs nothing at all — the frame pointer moves back. There is no free list, no bookkeeping, no metadata. And the memory you just released is the memory the *next* call will use, which means it is still hot in L1 cache. The stack is the fastest allocator that will ever exist because it is not an allocator; it is an offset.

The stack's constraints follow from this: it is LIFO (you cannot free the middle), the size must be known at compile time (there is no `int arr[n]` in standard C++ — VLAs are a C99 feature that GCC and Clang offer as an extension and MSVC does not), and it is small.

**Stack overflow** is what happens when the pointer bump walks past the end. The OS maps a **guard page** — an unmapped page just past the stack limit — and touching it traps. On Linux the kernel usually grows the stack automatically up to `RLIMIT_STACK` (`ulimit -s`, commonly 8 MB) and then delivers `SIGSEGV`. Note the failure mode: **a stack overflow is not an exception.** There is no `StackOverflowException` you can catch and log. Your process dies. Unbounded recursion and `char buffer[10 * 1024 * 1024]` as a local are the two ways to get there.

### The heap's real cost

`new` is not a pointer bump. `operator new` calls `malloc`, and `malloc` (glibc's, say) does something like:

1. Round the request up to a size class and add its own header.
2. Check the **thread cache** (glibc's `tcache`, since 2.26) — a per-thread array of free-list bins. A hit here is a few dozen cycles with no lock. This is the fast path and it is why modern allocators are much better than their reputation.
3. On a miss, go to the arena's bins. **This takes a lock**, or an atomic operation on a per-arena lock. Under multi-threaded allocation pressure this is real contention.
4. If no free block fits, ask the OS for more: `brk` to extend the heap, or `mmap` for large requests (glibc's default threshold is 128 KB). That is a **syscall** — thousands of cycles — plus the returned pages are not backed by physical memory until you touch them, so your first write to each 4 KB page takes a **page fault**.

So the honest cost of `new` is: tens of cycles on the fast path, hundreds when it misses, thousands when it goes to the kernel, and unbounded when threads contend. Compare that to `sub rsp, 288`.

Then there is the part you never had to think about: `free` must happen **exactly once**, on **exactly the pointer** `malloc` returned. Not once-ish. Not eventually. Twice is a double-free (heap corruption). Zero times is a leak. And unlike a tracing GC, a C++ heap **fragments** — there is no compaction, ever. Nothing moves your objects to close the gaps, because C++ hands out raw addresses and moving an object would invalidate every pointer to it. A long-running process with mixed allocation sizes can end up with plenty of free bytes and no contiguous block large enough to use.

This is the actual, unglamorous trade for having no GC. You get deterministic destruction and no pause times; you pay with fragmentation and manual correctness. Neither side is free.

**Why you should not write `new`/`delete`.** A raw `new` puts you one early `return` or one thrown exception away from a leak, because the `delete` you wrote does not run on that path. Use `std::make_unique<T>()`, `std::make_shared<T>()`, or a container. L03 covers why in full. The only places raw `new` is defensible in modern C++ are inside a resource-owning class you are implementing, and in the placement-new form below.

### Object layout, alignment, and padding

Every type has a **size** (`sizeof`) and an **alignment** (`alignof`). Alignment is a requirement: an object of type `T` may only live at an address that is a multiple of `alignof(T)`. On x86-64, `char` is 1, `int` is 4, `double` and `void*` are 8. A struct's alignment is the max of its members'; its size is always rounded up to a multiple of its own alignment (so arrays of it stay aligned).

Alignment exists because hardware fetches memory in aligned chunks. On x86-64 a misaligned scalar load is *legal* and merely slow (it may straddle two cache lines, costing two fetches). On some ARM configurations and for SIMD types it is a hardware fault. In C++ the language rule is simpler and stricter than either: **creating a misaligned object is undefined behavior**, full stop, regardless of what your particular CPU tolerates.

The consequence is **padding**: the compiler inserts unnamed bytes so every member lands on a legal offset. It may not reorder your members — the standard requires that members with the same access control be laid out in declaration order — so *you* control the padding, and you control it entirely through field order.

Here is the same data, declared two ways:

```cpp
struct Bad {
    char   flag;    // 1 byte
    double value;   // 8 bytes, needs 8-byte alignment
    char   tag;     // 1 byte
    int    count;   // 4 bytes, needs 4-byte alignment
};
static_assert(sizeof(Bad) == 24);
static_assert(alignof(Bad) == 8);
```

```
Bad — sizeof = 24, alignof = 8

offset:  0    1                             8                    16   17        20            24
        +----+-----------------------------+--------------------+----+---------+-------------+
        |flag|  ///// 7 bytes padding ///// |       value        |tag | /// 3 //|    count    |
        +----+-----------------------------+--------------------+----+---------+-------------+
          1B            WASTED                      8B            1B    WASTED        4B

why:  `value` needs alignof(double)==8, so it cannot sit at offset 1. Compiler
      pads to offset 8. `count` needs alignof(int)==4, so it cannot sit at
      offset 17. Compiler pads to offset 20. Total: 10 of 24 bytes are holes.
```

Now reorder — largest alignment first:

```cpp
struct Good {
    double value;   // 8 bytes
    int    count;   // 4 bytes
    char   flag;    // 1 byte
    char   tag;     // 1 byte
};
static_assert(sizeof(Good) == 16);
static_assert(alignof(Good) == 8);
```

```
Good — sizeof = 16, alignof = 8

offset:  0                    8             12   13   14            16
        +--------------------+-------------+----+----+-------------+
        |       value        |    count    |flag|tag | //// 2 //// |
        +--------------------+-------------+----+----+-------------+
                 8B                4B        1B   1B     TAIL PAD

why:  every member now lands naturally. The only remaining hole is 2 bytes of
      TAIL padding, which exists because sizeof must be a multiple of alignof(8)
      so that Good[2] keeps element 1 aligned. 2 of 16 bytes wasted, not 10.
```

**24 → 16. A 33% reduction, from reordering two fields, changing no logic.**

That is not cosmetic. A `std::vector` of a million of these went from 24 MB to 16 MB — and, more importantly, from 2.6 objects per cache line to 4. Every traversal now makes a third fewer trips to memory.

The rule of thumb: **declare members in descending order of alignment.** Doubles and pointers first, then ints, then shorts, then chars and bools. It is right often enough to be a default. GCC and Clang have `-Wpadded` to report every hole (it is noisy — use it as an audit, not a permanent warning).

Two adjacent tools:

- **`alignas(N)`** over-aligns a type or member. `alignas(64) struct Foo {...}` forces every `Foo` onto a cache-line boundary. This is the false-sharing fix below.
- **`#pragma pack(1)`** (non-standard, but universal) removes padding entirely. Use it only for structs mapped onto a wire format or a file header — never for working data, because you have just made every member access potentially misaligned, which is slow on x86 and UB by the language rule.

### The cache hierarchy

Between your CPU's registers and DRAM sit three levels of cache. Ballpark numbers for a modern x86-64 server core — **treat these as order-of-magnitude, not specifications**; they vary by microarchitecture, clock, and whether you are crossing a socket:

| Level | Typical size | Ballpark latency | Shared with |
|---|---|---|---|
| Registers | ~1 KB | 0 cycles | nobody |
| **L1d** | 32–48 KB per core | **~4–5 cycles** (≈1 ns) | nobody |
| **L2** | 512 KB – 2 MB per core | **~12–20 cycles** (≈4–6 ns) | nobody (usually) |
| **L3** | 8–64 MB | **~40–80 cycles** (≈15–30 ns) | all cores on the socket |
| **DRAM** | GBs | **~200–350 cycles** (≈60–100 ns) | everything |

The number to burn in: **an L1 hit is ~4 cycles and a DRAM trip is ~250. That is roughly 60×.** In those 250 cycles a modern out-of-order core could have retired something like a thousand instructions. This is why "reduce the number of operations" is frequently the wrong optimization and "reduce the number of memory trips" is frequently the right one — and why Big-O, which counts operations and assumes they cost the same, mispredicts real programs so often.

Verify these for your own machine rather than trusting the table: `lscpu -C` on Linux shows your cache sizes, and Intel's and AMD's optimization manuals give per-microarchitecture latencies.

### Cache lines

The unit of transfer between every level is a **cache line**: **64 bytes on every x86-64 CPU** (Apple's M-series uses 128; check `sysctl hw.cachelinesize` if you care). This is not adjustable and not observable from the language, and it is the most important constant in performance work.

You never load 4 bytes. You load 64 and use 4.

```
Reading one int from a vector<int>:

  address:  0x1000                                                    0x1040
            |<------------------- ONE 64-BYTE CACHE LINE ------------------>|
            +----+----+----+----+----+----+----+----+----+----+----+----+---+
            | i0 | i1 | i2 | i3 | i4 | i5 | i6 | i7 | i8 | i9 |i10 |i11 |...|
            +----+----+----+----+----+----+----+----+----+----+----+----+---+
              ^
              you asked for this one.
              You got all sixteen. i1..i15 are now free.
```

Two consequences with names:

- **Spatial locality**: if you touch address X, you will probably want X+4 soon. The line delivers it. Contiguous traversal is 1 miss per 16 ints instead of 1 per int — a 16× reduction in memory trips, for free, just from layout.
- **Temporal locality**: if you touch X now, you will probably touch X again soon. It stays cached.

And one more, which is where the factors of ten actually come from:

- **Hardware prefetching.** The CPU watches your access pattern. If you walk memory with a constant stride, the prefetcher recognizes it and starts loading lines *before you ask*, hiding the DRAM latency entirely. A sequential array scan can run at nearly L1 speed off DRAM-resident data, because the prefetcher is always ahead of you. The prefetcher **cannot** follow a pointer — it sees only addresses, not the values you are about to load — so a pointer chase gets no prefetching at all. It also gives up on random access patterns.

This is the whole `vector<Widget>` vs `vector<Widget*>` story in two sentences.

### Array-of-structs vs. struct-of-arrays

```cpp
// AoS — array of structs (the natural, OO way)
struct Particle { float x, y, z, vx, vy, vz; };   // 24 bytes
std::vector<Particle> particles;

// SoA — struct of arrays
struct Particles {
    std::vector<float> x, y, z, vx, vy, vz;
};
```

If your loop reads every field of every particle, AoS wins — one line brings you 2.6 whole particles.

If your loop only reads `x` (say, to compute a bounding box), AoS is catastrophic: every 64-byte line you fetch contains 2.6 particles' worth of `x` — about 10 useful bytes — and 54 bytes of velocity you did not want. You are running at 16% of your memory bandwidth. SoA packs 16 `x` values per line and gets 100%, and it vectorizes cleanly because those 16 floats are exactly what a SIMD register wants.

The rule: **lay data out along the axis you traverse.** Game engines, physics simulations, and columnar databases (Parquet, ClickHouse, DuckDB) are all SoA for exactly this reason — an analytical query touching 3 of 40 columns reads 3 columns' worth of bytes, not 40.

### `vector<Widget>` vs `vector<Widget*>`: the picture

```
CONTIGUOUS — std::vector<Widget>, Widget = 8 bytes
one heap block. Sequential stride. Prefetcher locks on immediately.

  cache line 0            cache line 1            cache line 2
+-----------------------+-----------------------+-----------------------+
|w0 w1 w2 w3 w4 w5 w6 w7|w8 w9 wA wB wC wD wE wF|...                    |
+-----------------------+-----------------------+-----------------------+
 ^^^^^^^^^^^^^^^^^^^^^^^
 ONE miss delivers EIGHT widgets.
 And by the time you reach line 1, the prefetcher already fetched it.

 => ~1 memory trip per 8 elements, and most of those trips are hidden.


SCATTERED — std::vector<Widget*>, shuffled
the pointer array streams nicely; the widgets it points at do not.

  pointer array (contiguous, prefetches fine):
  +-----------------------+
  | p0 p1 p2 p3 p4 p5 p6 p7|   8 pointers per line
  +--|--|--|--|--|--|--|--+
     |  |  |  |  |  |  |  |
     |  |  |  |  |  |  |  +--------------------------------+
     |  |  |  |  |  |  +--------------------+              |
     |  |  |  |  |  +------+                |              |
     v  |  |  |  |         v                v              v
 ...  [w3]  |  |  |   ...  [w6]  ...  [w1]  ...  [w7]  ...  [w0]  ...
      ^^^^  |  |  |        ^^^^       ^^^^       ^^^^       ^^^^
   line 812 |  |  |     line 40311  line 6  line 92004  line 71
            v  v  v
       (three more lines, somewhere else entirely)

 => ~1 memory trip per element, and the prefetcher cannot help:
    it sees the addresses only AFTER you load the pointer.
```

### The C#/TypeScript angle: in C++ the default is the fast thing

This section is where "why is my C++ faster than I expected, or slower" gets answered.

In C#, a `class` instance is **always** on the heap, always. `var w = new Widget()` gives you a reference. And that heap object is not just your fields — the CLR prepends an **object header**: a sync block index and a method table pointer, 16 bytes of overhead on 64-bit before your first field. So:

```csharp
class Widget { public uint Id; public uint Value; }   // 8 bytes of data
List<Widget> widgets = ...;                            // a Widget[] of REFERENCES
```

`List<Widget>` is not a list of widgets. It is a contiguous array of 8-byte **references** pointing at 24-byte heap objects (16 header + 8 data) scattered wherever the GC put them. **`List<Widget>` in C# has exactly the memory shape of `std::vector<Widget*>` in C++** — the slow one in the diagram above.

Two large caveats that make C# better than this sounds, and one that makes it worse:

- The GC's bump allocator means objects allocated together are usually *adjacent*, so a freshly-built list traverses better than a shuffled C++ pointer vector. And the generational collector **compacts**, which re-densifies the heap and can restore locality that fragmentation destroyed. C++ never does this for you.
- A C# `struct` is the closest thing to a C++ value type: no header, no indirection, lives inline in its container. `List<Point>` where `Point` is a struct genuinely is contiguous, and that is precisely why performance-sensitive .NET code (and the whole `Span<T>`/`stackalloc` direction of the last few years) pushes toward structs. If you have ever wondered why .NET added `struct` generics, `ref struct`, and `Span<T>`, the answer is the diagram above.
- But: you cannot escape the header on a `class`, you cannot put a `class` on the stack, and the GC may pause you at times you did not choose.

In C++ this is inverted. **The default is the fast one:**

```cpp
struct Widget { std::uint32_t id, value; };   // exactly 8 bytes. No header. Ever.
std::vector<Widget> widgets;                   // genuinely N*8 contiguous bytes
```

No object header (C++ objects carry no metadata at all unless they have virtual functions, in which case they carry one vptr — and that is opt-in, and it is why virtual dispatch has a cost you can see). No indirection. `Widget w;` inside a function is 8 bytes on the stack and costs nothing to create or destroy. You have to work to get the slow layout.

That is the whole trade. C# guarantees you cannot corrupt memory and takes away layout control. C++ hands you layout control and takes away the guarantee.

And JavaScript/TypeScript? **Cache reasoning is not available to you there at all.** A JS object is conceptually a hash map. V8 makes it fast with hidden classes (shapes) and inline caches, so a monomorphic property access is close to a struct field load — but the shape is inferred, it changes when you add a property, and adding a field in a different order gives you a different hidden class. An array of objects is an array of pointers to heap objects with headers, and you have no control over any of it — no layout, no alignment, no `sizeof`, no ability to make it contiguous. `TypedArray`/`ArrayBuffer` is the one escape hatch and it exists precisely because everything else is unreachable.

So: in TypeScript the answer to "why is this slow" is almost never layout, because layout is not yours. In C++ it very often is, because it is entirely yours. That is a genuinely new axis of thinking, and it is this lesson's actual content.

### False sharing

Here is the counterintuitive one. Two threads. Two *different* counters. No shared variable, no data race, no bug — and it can run several times slower than one thread doing both.

```cpp
struct Counters {
    std::atomic<std::uint64_t> a{0};   // thread 1 increments only this
    std::atomic<std::uint64_t> b{0};   // thread 2 increments only this
};   // sizeof == 16. Both fit in ONE cache line.
```

```
FALSE SHARING — one 64-byte line, two cores fighting over it

                       ONE CACHE LINE (64 bytes)
        +--------+--------+------------------------------------+
        |   a    |   b    |         (48 bytes unused)          |
        +--------+--------+------------------------------------+
             ^        ^
             |        |
        Core 0        Core 1
        writes a      writes b

  Core 0: "I need this line EXCLUSIVE to write a."   -> takes it, Core 1's copy INVALIDATED
  Core 1: "I need this line EXCLUSIVE to write b."   -> takes it, Core 0's copy INVALIDATED
  Core 0: "I need this line EXCLUSIVE to write a."   -> takes it, Core 1's copy INVALIDATED
  Core 1: ...

  The line ping-pongs across the interconnect on EVERY write. Each transfer is
  an L3-or-worse round trip (~40-100 cycles) instead of an L1 hit (~4).
  The two counters never actually touch. The hardware cannot tell.
```

The cause is the **cache coherence protocol** (MESI and its variants). Coherence is maintained at cache-line granularity, because tracking it per byte would be absurdly expensive. The hardware's rule is "only one core may hold this *line* in the Modified state." It has no idea that Core 0 only cares about bytes 0–7 and Core 1 only about bytes 8–15. From the protocol's point of view, they are contending for the same thing. Hence *false* sharing: the sharing is an artifact of layout, not of your program's logic.

The fix is to force the counters onto separate lines:

```cpp
#include <atomic>
#include <cstddef>
#include <cstdint>
#include <new>

#ifdef __cpp_lib_hardware_interference_size
inline constexpr std::size_t kCacheLine = std::hardware_destructive_interference_size;
#else
inline constexpr std::size_t kCacheLine = 64;   // every x86-64 CPU; ARM varies
#endif

struct alignas(kCacheLine) PaddedCounter {
    std::atomic<std::uint64_t> value{0};
};
static_assert(sizeof(PaddedCounter) == kCacheLine);

struct Counters {
    PaddedCounter a;   // now on its own line
    PaddedCounter b;   // now on its own line
};   // sizeof == 128. Wasting 112 bytes buys back a multiple in throughput.
```

**About `std::hardware_destructive_interference_size`** (C++17, `<new>`): it is the standard's answer to "what should I pad to," and its support is genuinely uneven — which is why the `#ifdef` above is the correct idiom rather than defensive noise.

- libstdc++ (GCC 12+) provides it, but GCC **warns** on any use of its value in a header or module export, because the value is not ABI-stable and can vary with `-mtune`. Two translation units built with different flags could disagree about a struct's layout — an ODR violation that links cleanly and corrupts silently (see L09). You can silence it with `-Wno-interference-size` once you are confident the type never crosses a build boundary.
- libc++ went years without implementing it at all, which is why so much real code just writes `64`.
- The committee has published papers (P1119) acknowledging that the ABI problem makes the constant hard to use as specified.

The practical guidance: use the `#ifdef` fallback shown above, keep padded types out of public library headers, and know that `64` is right on x86-64 and 128 on Apple silicon. Note also that padding to 64 may not be enough on some Intel parts, which prefetch in **adjacent line pairs** — which is exactly why the standard's own note suggests the destructive size may exceed the line size, and why folly and some other libraries pad to 128.

Also note what is *not* false sharing: two threads writing **different elements of the same `std::vector<T>`** is explicitly well-defined and safe (for every `T` except `bool` — see L05). It may be *slow* if those elements share a line, but it is not a data race. False sharing is a performance bug, never a correctness bug. That distinction matters: you fix it with a benchmark in hand, not with a sanitizer.

### Placement new and arenas (conceptually)

Sometimes you want to separate *getting memory* from *constructing an object in it*. That is what **placement new** does:

```cpp
#include <memory>
#include <new>

alignas(Widget) unsigned char buffer[sizeof(Widget)];

Widget* w = new (buffer) Widget{1, 2};   // construct IN buffer. No allocation happens.
w->~Widget();                            // you must call the destructor BY HAND.
                                         // Never `delete w` — nothing was allocated.
```

This is the primitive under the whole standard library. `std::vector::reserve` allocates raw bytes; `push_back` placement-news each element into them. That is precisely why `reserve(1000)` does not construct 1000 objects while `resize(1000)` does. `std::optional` is a buffer plus a bool plus placement new. So is `std::variant`, and the small-buffer optimization inside `std::string` and `std::function`.

An **arena** (or bump allocator, or region) takes this further: grab one large block up front, hand out pieces by incrementing a pointer, and free the *whole block* at once. You have reinvented the stack, on the heap, with a lifetime you choose. Allocation becomes a pointer bump; deallocation becomes free (for trivially-destructible types); fragmentation disappears; and everything you allocated is contiguous, so it traverses fast. The cost is that you cannot free individual objects.

This is the right shape for a request handler (allocate everything for one request, drop the arena at the end), a compiler pass (allocate AST nodes, drop them all when the pass ends — LLVM's `BumpPtrAllocator` does exactly this), and a game frame. `std::pmr::monotonic_buffer_resource` (C++17) is the standard's version, and `std::pmr` containers can be pointed at it.

Do not build one yet. Know it exists, know the shape of the problem it solves, and reach for it when a profiler tells you allocation is your hotspot. L10 covers the judgment.

---

## The workflow (copy this)

1. **Put objects on the stack by default.** `Widget w;` not `auto w = std::make_unique<Widget>();`. Reach for the heap only when the size is unknown at compile time, the object must outlive the frame, or it is genuinely too large for the stack.

2. **Order struct members by descending alignment.** Doubles and pointers, then ints, then shorts, then chars and bools. Check with `static_assert(sizeof(T) == N)` so a future edit that regresses it fails the build.

3. **Prefer `vector<T>` to `vector<T*>` and `vector<unique_ptr<T>>`.** Store objects, not pointers to objects. Use pointers only when you need polymorphism, stable addresses across growth, or genuinely optional elements.

4. **Traverse along the axis your data is laid out on.** If your hot loop reads one field of many objects, ask whether SoA is the right shape.

5. **Predict before you measure.** Count the cache lines your loop must touch. Write the predicted ratio down *first*. When the measurement disagrees, you have learned something specific; when you skipped the prediction, you have learned nothing.

6. **Measure with `std::chrono::steady_clock`, and consume the result.** Never `system_clock` (it can jump backwards when NTP adjusts). Accumulate into a value you print, or the optimizer will delete the loop you are timing.

7. **Only pad against false sharing when a benchmark shows contention.** `alignas(64)` on every struct is cargo cult; it wastes cache in the 99% of cases where the line is not contended.

---

## Produce the artifact

Two experiments in one program: the layout benchmark, and the field-reordering exercise.

**Do the prediction before you read the code's output.** Write your number down.

### Predicting the ratio

Setup: `N = 8'000'000` widgets, `sizeof(Widget) == 8`.

*Contiguous* (`vector<Widget>`): 8M × 8 B = 64 MB in one block. At 64 B per line, that is **1,000,000 lines**. Stride is constant, so the hardware prefetcher stays ahead and most of that DRAM latency is hidden. Call it 1M memory trips, largely overlapped.

*Scattered* (shuffled `vector<Widget*>`): the pointer array is 8M × 8 B = 64 MB, also 1M lines, also prefetched fine. But each pointer then leads to an individually-`new`'d 8-byte widget. glibc's minimum chunk is 32 bytes, so ~2 widgets per line, and the shuffle means consecutive iterations land on unrelated lines. Call it **~8,000,000 lines**, none prefetchable.

So the naive miss count says **~9M vs ~1M ≈ 9×**.

Now the honest correction, and this is the part that separates reasoning from reciting. The measured ratio will usually be **lower** than 9× — expect something like **3–6×**. The reason is **memory-level parallelism**: the widget addresses come from an array the CPU can read ahead of, so it can have a dozen or more independent cache misses in flight simultaneously. Out-of-order execution overlaps them. The misses are expensive but they are *not serialized*.

Which tells you exactly why `std::list` is worse than this benchmark: in a linked list, you cannot compute the address of node N+1 until node N's load *returns*. That is a **dependent chain**, and no amount of out-of-order execution can overlap it. Each element costs a full, unhidden DRAM round trip. That is where the 10–20× numbers come from.

Write down: *"I predict 3–6×, from ~8× more cache lines, discounted by memory-level parallelism."* Then run it.

```cpp
// cache_lesson.cpp
// Build:  g++ -std=c++20 -O2 -Wall -Wextra -o cache_lesson cache_lesson.cpp
//
// Run it a few times. Do not trust a single run; do not run it on a busy laptop
// or one that is thermally throttling.
#include <algorithm>
#include <chrono>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <memory>
#include <random>
#include <vector>

// ---------------------------------------------------------------------------
// Experiment 1: layout
// ---------------------------------------------------------------------------

struct Widget {
    std::uint32_t id;
    std::uint32_t value;
};
static_assert(sizeof(Widget) == 8, "8 widgets per 64-byte cache line");
static_assert(alignof(Widget) == 4);

constexpr std::size_t kN = 8'000'000;   // 64 MB of widgets: bigger than any L3

// Both traversals do IDENTICAL arithmetic: read one field, add it. The ONLY
// difference is where the bytes are. That is the point of the experiment —
// if the work is the same and the time is not, the difference is memory.

std::uint64_t sum_contiguous(const std::vector<Widget>& widgets) {
    std::uint64_t sum = 0;
    for (const Widget& w : widgets) {
        sum += w.value;
    }
    return sum;
}

std::uint64_t sum_scattered(const std::vector<Widget*>& pointers) {
    std::uint64_t sum = 0;
    for (const Widget* w : pointers) {
        sum += w->value;   // one dereference to a random address
    }
    return sum;
}

// steady_clock is monotonic and cannot jump. system_clock CAN move backwards
// when NTP corrects the wall clock, which will hand you a negative duration.
template <typename Fn>
double time_ms(Fn&& fn, std::uint64_t& sink) {
    const auto t0 = std::chrono::steady_clock::now();
    sink += fn();                       // <-- consuming the result is what keeps
    const auto t1 = std::chrono::steady_clock::now();   //     the loop alive
    return std::chrono::duration<double, std::milli>(t1 - t0).count();
}

void experiment_layout() {
    // --- contiguous: one heap block, kN widgets back to back -----------------
    std::vector<Widget> contiguous;
    contiguous.reserve(kN);
    for (std::uint32_t i = 0; i < kN; ++i) {
        contiguous.push_back(Widget{i, i % 97});
    }

    // --- scattered: kN individual heap allocations, pointers shuffled --------
    // owners keeps them alive; `pointers` is the thing we traverse.
    std::vector<std::unique_ptr<Widget>> owners;
    owners.reserve(kN);
    std::vector<Widget*> pointers;
    pointers.reserve(kN);
    for (std::uint32_t i = 0; i < kN; ++i) {
        owners.push_back(std::make_unique<Widget>(Widget{i, i % 97}));
        pointers.push_back(owners.back().get());
    }

    // Without this shuffle the allocations are nearly sequential and the
    // benchmark measures almost nothing. THE SHUFFLE IS THE EXPERIMENT — it
    // simulates the heap you actually have after a program has been running
    // for a while, allocating and freeing objects of mixed sizes.
    std::mt19937_64 rng{12345};   // fixed seed: the benchmark must be repeatable
    std::shuffle(pointers.begin(), pointers.end(), rng);

    // `sink` is why the optimizer cannot delete our loops. At -O2 a compiler
    // that can prove a result is unused is entitled to remove the entire
    // computation, and it will. Benchmarks that "prove" a loop takes 0.0ns
    // are almost always measuring an empty binary. Defeating the optimizer
    // without accidentally measuring your anti-optimization is a real skill;
    // this is the cheapest correct version of it. (Google Benchmark's
    // benchmark::DoNotOptimize is the industrial one — see L10.)
    std::uint64_t sink = 0;

    // Warm up: first touch of a fresh mmap'd page costs a page fault, which
    // has nothing to do with cache and would pollute the first measurement.
    time_ms([&] { return sum_contiguous(contiguous); }, sink);
    time_ms([&] { return sum_scattered(pointers); }, sink);

    const double t_contig = time_ms([&] { return sum_contiguous(contiguous); }, sink);
    const double t_scatter = time_ms([&] { return sum_scattered(pointers); }, sink);

    std::printf("  vector<Widget>   (contiguous) : %8.2f ms\n", t_contig);
    std::printf("  vector<Widget*>  (shuffled)   : %8.2f ms\n", t_scatter);
    std::printf("  ratio                         : %8.2fx\n", t_scatter / t_contig);
    std::printf("  (sink = %llu — printed only so the optimizer keeps the work)\n",
                static_cast<unsigned long long>(sink));
}

// ---------------------------------------------------------------------------
// Experiment 2: field ordering
// ---------------------------------------------------------------------------

struct Bad {
    char   flag;    // offset 0    | then 7 bytes of padding
    double value;   // offset 8
    char   tag;     // offset 16   | then 3 bytes of padding
    int    count;   // offset 20
};                  // sizeof 24, 10 bytes of holes

struct Good {
    double value;   // offset 0
    int    count;   // offset 8
    char   flag;    // offset 12
    char   tag;     // offset 13   | then 2 bytes of TAIL padding
};                  // sizeof 16, 2 bytes of holes

static_assert(sizeof(Bad) == 24);
static_assert(sizeof(Good) == 16);
static_assert(alignof(Bad) == 8 && alignof(Good) == 8);

void experiment_layout_size() {
    std::printf("  sizeof(Bad)  = %2zu  (alignof %zu) — 10 bytes of padding\n",
                sizeof(Bad), alignof(Bad));
    std::printf("  sizeof(Good) = %2zu  (alignof %zu) —  2 bytes of padding\n",
                sizeof(Good), alignof(Good));
    std::printf("  offsetof-equivalents, Bad : flag=%zu value=%zu tag=%zu count=%zu\n",
                offsetof(Bad, flag), offsetof(Bad, value),
                offsetof(Bad, tag), offsetof(Bad, count));
    std::printf("  offsetof-equivalents, Good: value=%zu count=%zu flag=%zu tag=%zu\n",
                offsetof(Good, value), offsetof(Good, count),
                offsetof(Good, flag), offsetof(Good, tag));
    std::printf("  1e6 of them: Bad = %zu MB, Good = %zu MB\n",
                sizeof(Bad) * 1'000'000 / (1024 * 1024),
                sizeof(Good) * 1'000'000 / (1024 * 1024));
    std::printf("  per 64B cache line: Bad fits %zu, Good fits %zu\n",
                64 / sizeof(Bad), 64 / sizeof(Good));
}

int main() {
    std::printf("=== Experiment 2: field ordering ===\n");
    experiment_layout_size();
    std::printf("\n=== Experiment 1: layout and cache ===\n");
    experiment_layout();
    return 0;
}
```

`offsetof` comes from `<cstddef>`, which is already included.

### Step-by-step trace

1. **Experiment 2 runs first** because it is instant and it primes you. `sizeof(Bad) == 24`, `sizeof(Good) == 16`. Same four fields, same types, different order. The `offsetof` output makes the holes visible: `Bad::value` sits at offset 8 despite being the second member, which is the compiler telling you it skipped seven bytes.

2. **Experiment 1 builds the contiguous vector.** `reserve(kN)` makes one 64 MB allocation; the `push_back` loop placement-news each widget into it. One block, no fragmentation, perfect stride.

3. **It builds the scattered version.** 8 million separate `make_unique` calls. Each takes glibc's fast path, and because they are all the same size and requested back to back, the addresses come out **nearly sequential**. If you traversed them in allocation order the benchmark would show almost no difference — which is itself an important result to know about.

4. **The shuffle is the experiment.** It converts "allocated in order" into "allocated in whatever order a long-running process actually produced," which is what your real heap looks like after an hour of mixed allocation and free. The fixed seed means the run is repeatable.

5. **The warm-up pass runs both traversals and throws the timing away.** The first touch of freshly-`mmap`'d memory takes a page fault — a kernel round trip to back the page with physical RAM. That is a real cost, but it is not the cost we are measuring, and it would land entirely on whichever traversal ran first.

6. **The measured passes run.** On a typical desktop you will see something in the neighborhood of 15–25 ms contiguous and 60–140 ms scattered — a ratio around **3–6×**.

7. **`sink` is printed.** Delete that line and rebuild at `-O2` and both traversals may drop to zero — the compiler proves `sum` is unused, deletes the loop, and you have benchmarked nothing.

If your measured ratio came in around 3–6×, your prediction was right and your model of the machine is working. If it came in near 1×, check that the shuffle is running and that `kN` is large enough to blow past your L3 (`lscpu -C` will tell you; if your L3 is 64 MB you may need a bigger `kN`).

### The subtlest point: defeating the optimizer is itself the skill

The `sink` variable looks like noise. It is the most important line in the file.

At `-O2` the compiler does exact dataflow analysis. If a value is never observed, the computation producing it is dead code and it is deleted — *the whole loop*, not just the addition. Timers around a deleted loop measure the timer. This produces the single most common category of wrong benchmark: the kind that reports a suspiciously round, suspiciously fast number and gets quoted in a design doc.

And the fix is a genuine tightrope, not a formality:

- **Too weak** and the compiler still deletes your work. `volatile int x = f();` on some compilers, in some positions, still allows the store's *inputs* to be folded away.
- **Too strong** and you have measured your own barrier. A `volatile` in the wrong place forces a store to memory on every iteration, or an `asm volatile("" ::: "memory")` clobber forbids keeping anything in registers across it — so now you are timing spills, and the "optimized" version you are trying to prove looks no better than the naive one because you have banned the optimization you were measuring.
- **Wrong scope**: hoisting matters. If the compiler can prove `sum_contiguous(contiguous)` is pure and the argument unchanged, calling it twice may execute it once. Our warm-up-then-measure pattern is vulnerable to exactly this in principle; here the calls are separated by `steady_clock::now()`, which is an opaque external call the compiler cannot see through, so the work stays put. That is luck we should not depend on in serious work.

Which is why the real answer is a library. Google Benchmark gives you `benchmark::DoNotOptimize(x)` and `benchmark::ClobberMemory()` — carefully-tuned inline-asm constraints that make a value observable without forcing it to memory — plus statistical repetition, warm-up, and outlier detection. nanobench does the same with less ceremony and reports cache misses and branch mispredicts from performance counters.

For learning, `sink` is correct and honest. For any number you intend to act on, use a real harness. L10 covers this properly.

The general principle is worth stating plainly, because it applies far beyond benchmarking: **your measurement apparatus is part of the system under measurement.** In C++ this is not philosophy — the compiler will actively restructure your program in response to how you observe it.

---

## Pitfalls

### 1. Benchmarking a loop the optimizer deleted

**Symptom:** A traversal of 8 million elements takes 0.00 ms. The "optimized" version is infinitely faster.

**What happens:** At `-O2` the compiler proved the result was never observed and removed the entire computation. You timed two calls to `steady_clock::now()`.

**Fix:** Consume the result — accumulate into a variable you print, or use `benchmark::DoNotOptimize`. Sanity-check every benchmark against physics: 8M dependent DRAM accesses cannot take 0 ms. If a number is impossible, it is.

---

### 2. Assuming heap allocation is "just a bit slower"

**Symptom:** A tight loop calling `make_unique` per iteration is 50× slower than the stack version, far more than expected.

**What happens:** Each `new` is a real call: a size-class lookup, a thread-cache probe, possibly a locked arena walk, possibly a `brk`/`mmap` syscall, possibly a page fault on first touch. The stack version was one `sub rsp`, amortized across every local in the frame.

**Fix:** Default to automatic storage. Where you must allocate in a loop, hoist the allocation out (`reserve` the vector, reuse a buffer). Where allocation is genuinely the hotspot and cannot be hoisted, that is when an arena earns its complexity — and only then.

---

### 3. Large arrays as locals

**Symptom:** Immediate segfault on entering a function, with no useful stack trace. Or a crash only in a thread, only in production, only under load.

**What happens:** `char buffer[8 * 1024 * 1024];` as a local walks the stack pointer straight past the guard page. The main thread on Linux typically gets 8 MB; **spawned threads often get far less by default**, which is why this can pass every test and die in a worker. Stack overflow is not an exception — you cannot catch it, and the process dies.

**Fix:** Anything above a few kilobytes goes on the heap: `std::vector<char> buffer(8 * 1024 * 1024);`. `ulimit -s` shows your limit; `pthread_attr_setstacksize` sets a thread's.

---

### 4. Returning a reference or pointer to a local

**Symptom:** Plausible-looking garbage. Works at `-O0`, breaks at `-O2`. Works until you add an unrelated function call.

**What happens:** The frame is gone the moment the function returns, and stack memory is reused *immediately* by the next call — far faster than freed heap memory gets reused. So this corrupts more aggressively and more confusingly than a heap dangle.

**Fix:** Return by value (guaranteed copy elision, C++17, means it is free — see L02). `-Wreturn-stack-address` catches direct cases; ASan's `detect_stack_use_after_return=1` catches the indirect ones.

---

### 5. `alignas(64)` on everything

**Symptom:** Memory use jumps, and traversals get *slower* rather than faster.

**What happens:** Padding a 16-byte struct to 64 bytes means one element per cache line instead of four. You have quadrupled your memory traffic to solve a contention problem you do not have. False sharing only occurs when **multiple threads write** to the same line; a single-threaded traversal is pure loss.

**Fix:** Pad only where a benchmark shows contended writes from different threads. Everywhere else, packing tighter is the optimization.

---

### 6. Using `std::hardware_destructive_interference_size` in a public header

**Symptom:** GCC warns (`-Winterference-size`). Or worse: no warning, and a struct silently gets different layouts in two translation units built with different `-mtune`, producing corruption that links cleanly.

**What happens:** The value is not ABI-stable and can vary with tuning flags. A struct whose layout depends on it is an ODR violation waiting to happen the moment two builds disagree (L09).

**Fix:** Use it only in types that never cross a build boundary. Use the `#ifdef __cpp_lib_hardware_interference_size` guard with a `64` fallback, since libc++ may not define it. Keep padded types out of library interfaces.

---

### 7. `#pragma pack(1)` on working data

**Symptom:** Reads are slower than the unpacked version. Or a `SIGBUS` on ARM. Or UBSan reports a misaligned load.

**What happens:** Packing removes the padding that made members legally addressable. On x86-64 a misaligned scalar load is legal-but-slow and may straddle two cache lines; on other targets it faults. By the C++ rule, forming a misaligned object is undefined behavior regardless of what your CPU tolerates. And taking a pointer or reference to a packed member is exactly how you get there.

**Fix:** Use packing only for structs mapped onto a wire protocol or file format. Copy the fields out into a naturally-aligned struct before working on them (`std::memcpy` into a properly-aligned local is the correct, well-defined way to do this).

---

### 8. Reasoning about locality without measuring

**Symptom:** A "cache-friendly" refactor lands and the benchmark is unchanged, or worse.

**What happens:** The effect you predicted was real but was not the bottleneck; the working set already fit in L2; the prefetcher was already handling it; or you traded misses for branch mispredicts. Cache effects are real *and* the interactions are beyond anyone's ability to predict reliably.

**Fix:** Predict, then measure — in that order, and always both. `perf stat -e cache-misses,cache-references,instructions,cycles ./prog` tells you whether you actually reduced misses. `perf record`/`perf report` tells you where. A prediction without a measurement is folklore; a measurement without a prediction teaches you nothing.

---

## Terms used

**storage duration**
When an object's storage is allocated and released: automatic (scope), static (program), thread (thread), or dynamic (explicit). A property of the declaration, not the type.

**automatic storage**
Locals. Allocated by moving the stack pointer on frame entry, released on frame exit. Effectively free. The C++ default and the reason idiomatic C++ is fast.

**stack pointer bump**
The mechanism: `sub rsp, N` on entry allocates the whole frame in one instruction; restoring `rsp` frees it. No bookkeeping, no metadata, no free list.

**guard page**
An unmapped page just past the stack limit. Touching it traps, turning silent stack corruption into a `SIGSEGV`. This is why stack overflow crashes rather than corrupting the heap.

**`sizeof` / `alignof` / `alignas`**
`sizeof(T)` is bytes occupied, including padding, always a multiple of `alignof(T)`. `alignof(T)` is the required address multiple. `alignas(N)` forces stricter alignment.

**padding**
Unnamed bytes the compiler inserts between members so each lands on a legal offset. The compiler may not reorder members, so you control padding through declaration order. **Tail padding** rounds `sizeof` up to a multiple of the alignment so arrays stay aligned.

**cache line**
The unit of transfer between memory and cache: **64 bytes** on all x86-64, 128 on Apple silicon. You never load less than a line. The most important constant in performance work.

**spatial locality**
Nearby addresses get used near in time. Rewarded automatically because the line you fetched brought the neighbors along.

**temporal locality**
The same address gets reused soon. Rewarded because it is still cached.

**hardware prefetcher**
The CPU detecting a constant-stride access pattern and fetching lines before you request them, hiding DRAM latency. Cannot follow pointers — it sees addresses, not the values you are about to load. This is why sequential beats random by more than the miss count alone predicts.

**memory-level parallelism (MLP)**
The CPU keeping many independent cache misses in flight at once, overlapping their latency. Why a shuffled *array of pointers* is bad but a *linked list* is much worse: the list's next address depends on the current load's result, so nothing can overlap.

**AoS / SoA**
Array-of-structs (`vector<Particle>`) vs struct-of-arrays (`struct { vector<float> x, y, z; }`). AoS wins when you touch every field; SoA wins when you touch one field of many objects, and vectorizes better. Columnar databases are SoA.

**false sharing**
Two threads writing different variables that share a cache line, causing the line to ping-pong between cores via the coherence protocol. Costs an L3-or-worse round trip per write instead of an L1 hit. A performance bug, never a correctness bug.

**cache coherence (MESI)**
The protocol keeping cores' caches consistent. Operates at **line** granularity, not byte — which is exactly why false sharing exists. Only one core may hold a line in the Modified state.

**`std::hardware_destructive_interference_size`**
C++17, `<new>`. The minimum offset between objects to avoid false sharing. Support is uneven and the value is not ABI-stable; guard with `__cpp_lib_hardware_interference_size` and fall back to 64.

**object header**
Per-object runtime metadata. C# `class` instances carry ~16 bytes of it (sync block + method table pointer). **C++ objects carry none** unless they have virtual functions, in which case they carry one vptr. This is why a C++ `struct { uint32_t a, b; }` is exactly 8 bytes.

**fragmentation**
Free memory scattered in pieces too small to satisfy a request, despite sufficient total free bytes. C++ heaps fragment permanently because nothing compacts — moving an object would invalidate every raw pointer to it. A tracing GC's compaction is a real advantage C++ gives up.

**placement new**
`new (buffer) T{...}` — construct an object in memory you already have, allocating nothing. You must call `~T()` by hand and must not `delete`. The primitive under `vector::reserve`, `optional`, `variant`, and the small-buffer optimization.

**arena / bump allocator**
Grab one large block, hand out pieces by incrementing a pointer, free the whole block at once. Allocation becomes a pointer bump and results are contiguous; you give up freeing individual objects. `std::pmr::monotonic_buffer_resource` is the standard version; LLVM's `BumpPtrAllocator` is the famous one.

---

## Going deeper

### Immediately relevant

- **`perf stat` is the first tool to learn.** `perf stat -e cycles,instructions,cache-references,cache-misses,LLC-load-misses ./cache_lesson` on the artifact above will show the scattered traversal's miss count at roughly the ratio you predicted. Seeing your prediction confirmed by a hardware counter, rather than by a wall-clock number that could be anything, is what converts this from belief into knowledge.

- **`lscpu -C`** prints your actual cache sizes. Use them; do not use the table in this lesson. If your L3 is larger than `kN * sizeof(Widget)` the experiment measures nothing.

- **`pahole`** (from the `dwarves` package) reads your binary's debug info and prints every struct with its holes annotated and the byte counts summed. It is the mechanical version of the diagram above and it will find padding in your codebase in about four seconds. `-Wpadded` in GCC/Clang is the compile-time equivalent.

### Variations worth building

1. **Vary `kN` across the cache hierarchy.** Run the benchmark at 4 KB, 256 KB, 8 MB, and 64 MB of widgets. Plot time-per-element. You will see distinct plateaus with cliffs between them, and the cliffs will land at your L1, L2, and L3 sizes. You have just measured your own cache hierarchy with nothing but a loop and a clock.

2. **Add a `std::list<Widget>` traversal** to the benchmark. Predict it will be worse than the shuffled pointer vector before you run it, and predict *why* (dependent chain, no MLP). Then confirm. This is the experiment that retires the "but `list` has O(1) insert" instinct permanently.

3. **Build the false-sharing benchmark.** Two threads incrementing `std::atomic<uint64_t>` counters, once with the counters adjacent and once with `alignas(64)`. Predict the ratio. The result is often 3–10×, from a change that adds nothing but padding. This is also L07's on-ramp.

4. **Run the AoS/SoA experiment.** A `Particle` with six floats; one loop reading all six, one reading only `x`. Do it both ways. AoS wins the first, SoA wins the second by roughly the ratio of bytes-you-wanted to bytes-you-fetched.

### Further reading

- [Ulrich Drepper, "What Every Programmer Should Know About Memory" (2007)](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) — the canonical 114-page reference. The hardware specifics are dated; the mental model is not, and nothing since has replaced it. Read sections 3 (CPU caches) and 6 (what programmers can do) even if you never read the rest.
- [Scott Meyers, "CPU Caches and Why You Care" (2014)](https://www.youtube.com/watch?v=WDIkqP4JbkE) — the single best 75-minute introduction to why layout beats complexity, with the measurements to back it. If you watch one talk on this lesson, watch this one.
- [Chandler Carruth, "Efficiency with Algorithms, Performance with Data Structures" (CppCon 2014)](https://www.youtube.com/watch?v=fHNmRkzxHWs) — the source of "`std::vector` is the default container" as a considered position rather than a slogan, with the benchmark that makes the case.
- [Agner Fog's optimization manuals](https://www.agner.org/optimize/) — instruction latencies, cache behavior, and microarchitecture details per CPU generation, maintained for decades and more accurate than the vendors' own docs in places. This is where you go when you need a real number instead of a ballpark.
- [Google Benchmark](https://github.com/google/benchmark) and [nanobench](https://nanobench.ankerl.com/) — the two harnesses that solve the optimizer problem properly. Read `DoNotOptimize`'s implementation; it is a dozen lines of inline asm and it will teach you more about what the compiler is allowed to do than any prose.
- [P1119R0: ABI for `hardware_destructive_interference_size`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1119r0.html) — short, and the clearest explanation of why a constant that looks trivial turned out to be nearly unusable as specified. A good introduction to how ABI constraints shape the standard.

### Bridge to L07

False sharing is the door into the next lesson, and it is worth noticing what kind of door it is.

Everything in L06 was about a **single** thread and a **performance** question. Wrong layout made your program slow; it never made it wrong. You could ship a cache-hostile program and it would produce correct answers, just fewer of them per second.

L07 changes both halves of that. Once a second thread touches the same memory, layout stops being only a performance question and the coherence protocol stops being an implementation detail you can ignore. The same cache line that merely ping-ponged in the false-sharing example is the physical mechanism underneath the entire C++ memory model — `memory_order_acquire` and `memory_order_release` are, at the hardware level, statements about when a core's writes become visible to other cores' caches. You have already seen the machinery; L07 names it.

And the stakes invert. In C++, two threads accessing the same memory without synchronization, at least one of them writing, is a **data race**, and a data race is **undefined behavior** — not a lost update, not a stale read, but the same category of thing as a use-after-free. The compiler is entitled to assume your program has no data races and to optimize on that premise, which means a racy program can do things a race in C# or Java simply cannot: delete a check you wrote, hoist a load out of a loop so it never re-reads, or tear a 64-bit value in half.

That is the leap: from *"where do the bytes live"* to *"when does another core see my write, and what is the compiler allowed to assume if I never said."*
