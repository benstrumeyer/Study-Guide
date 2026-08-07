# Production C++: Performance, Profiling, and Architecture
> **Measure, or you are guessing**: in C++ the expensive things are invisible in the source, so judgment comes from instruments, and the best architectural decision is often not to write C++ at all.

**Tier:** Master  ·  **Lesson handle:** Take a measurably slow program, profile it with `perf` to find the real hotspot from data rather than intuition, apply one targeted fix, prove the improvement with a proper benchmark harness — and then write the one-paragraph honest argument for whether this component should have been C++ at all.

---

## Intuition

Consider a doctor and a patient who says "I'm tired."

The bad doctor pattern-matches. Tired means anemia; here is iron. Sometimes it works, and when it works it teaches the doctor nothing, because he never learned whether the iron was the reason. Sometimes it does not work, and now the patient has two problems.

The good doctor orders blood work first. The panel comes back and says the hemoglobin is fine but the TSH is off. The intervention is thyroid, not iron — and no amount of experience with tired patients would have produced that answer, because the actual cause is not visible from the outside. It is only visible through an instrument.

Then there is the third case, the one that separates a good doctor from a great one. The panel is unremarkable, and the real problem is that the patient works nights, drinks a pot of coffee at 4pm, and sleeps five hours. No drug fixes that. The correct treatment is a change in how the patient lives, and prescribing anything else is malpractice dressed up as helpfulness.

Map it:

- **"I'm tired"** → "the service is slow." A symptom, not a diagnosis.
- **Pattern-matching to iron** → `inline`-ing a function, replacing a `map` with an `unordered_map`, hand-unrolling a loop because it "looks hot." Guessing.
- **The blood panel** → `perf record` / `perf stat`. An instrument that reports what is actually happening, including things you cannot see by reading.
- **The unremarkable panel with an off TSH** → the hotspot is `_int_malloc`, not the loop you were staring at.
- **"You work nights"** → this component should not have been C++. No micro-optimization fixes a wrong architectural choice, and the willingness to say so is the last thing on this ladder.

The instrument is not optional here, and it matters more in C++ than anywhere you have worked. In Node or .NET, when something is slow, your instinct is usually right: it is I/O, a GC pause, or an N+1 query, and the profiler mostly confirms what you suspected. In C++ that whole class of cost is gone, and what remains — cache misses, allocations, contention, branch mispredicts — is genuinely invisible in the source text. Two loops that look identical can differ by 10x. You cannot read your way to the answer.

---

## What's actually happening

### The cost model inverts

This is the single most important reorientation in this lesson.

| Cost | Node / C# | C++ |
|---|---|---|
| Network / disk I/O | dominates almost everything | still dominates, if present |
| GC pause | real; the tail-latency villain | **does not exist** |
| N+1 query | the usual culprit | the usual culprit, if there is a DB |
| Allocation | ~free-ish (bump allocator + generational GC) | **`malloc` call, possibly a lock, ~20-100ns, and fragmentation is yours** |
| Cache miss | invisible, and usually not your problem | **~200-300 cycles; frequently the whole story** |
| Branch mispredict | invisible | ~15-20 cycles; matters in tight loops |
| Atomic contention | hidden behind the runtime | **cache-line ping-pong across cores; can be worse than a lock** |
| Virtual dispatch | JIT often devirtualizes | ~indirect call + possible I-cache miss; usually *not* your problem |

Two consequences worth sitting with.

**No GC means no GC pauses.** This is not a small thing — it is exactly why high-frequency trading systems, game engines, and databases pick C++. A GC pause is a stall you did not schedule, at a moment you did not choose, on the p99.9 request. C++ gives you back that determinism. What it charges is that fragmentation and lifetime are now your problem, permanently, and no runtime will notice when you get it wrong.

**Your profiler will not point at the network, because there is no network.** It will point at a symbol in libc. The first time you see `_int_malloc` at 30% you will not believe it. Believe it.

### Profile before optimizing: sampling vs instrumentation

Two ways to find out where time goes.

**Sampling** (`perf record`, VTune's hotspot analysis, Instruments): the profiler interrupts the process on a timer or a hardware event, records the call stack, and moves on. Overhead is low (a few percent), the program runs at production-ish speed, and the result is statistical — you get "roughly 31% of samples landed in `_int_malloc`," not an exact call count. This is what you want almost always.

**Instrumentation** (Callgrind, `-finstrument-functions`, manual timers): every function entry/exit is recorded. You get exact counts, and you pay 10-50x slowdown, which changes the program's behavior — cache and timing effects vanish under it. Callgrind's numbers are *simulated*, not measured. Useful for "how many times is this called," useless for "how long does it take."

Use sampling to find where time goes. Use instrumentation to answer a specific counting question you already have.

### `perf`, concretely

`perf` is a Linux kernel-integrated profiler and it has no real equivalent in the C#/JS world at this level. `dotnet-trace` and Chrome's profiler are runtime-level; `perf` reads the CPU's own performance monitoring unit and sees everything — your code, libc, the kernel, and the interrupts.

```bash
# Build for profiling: optimized, WITH symbols, WITH frame pointers.
# -O2 -g is not a contradiction. -g adds debug info; it does not disable
# optimization. -fno-omit-frame-pointer is what makes call stacks walkable.
g++ -std=c++20 -O2 -g -fno-omit-frame-pointer aggregate.cpp -o aggregate

# 1. The 30-second triage. Counters, no profile. Start here, always.
perf stat ./aggregate

# 2. Hardware counters: is this a cache problem or a branch problem?
perf stat -e cycles,instructions,cache-references,cache-misses,\
branch-instructions,branch-misses,L1-dcache-load-misses ./aggregate

# 3. Sample with call graphs.
perf record -g --call-graph=fp -F 999 ./aggregate
#   -F 999   : 999 Hz, deliberately not 1000 -- avoids lock-stepping with
#              anything else on a round millisecond
#   -g       : record call stacks
#   fp       : use frame pointers (fast; needs -fno-omit-frame-pointer)
#              use --call-graph=dwarf if you cannot rebuild without FPs;
#              it is far slower and produces huge perf.data files

# 4. Read it.
perf report --stdio --sort=symbol           # flat, self time
perf report --stdio -g graph,0.5,caller     # with call graph, 0.5% threshold
perf report                                 # interactive TUI; this is the good one

# 5. Flame graph (perf has had a built-in since ~5.8):
perf script report flamegraph -i perf.data
# or the classic Brendan Gregg pipeline:
perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg
```

If `perf record` refuses:

```bash
sudo sysctl kernel.perf_event_paranoid=1   # -1 for kernel symbols too
sudo sysctl kernel.kptr_restrict=0
```

### Reading `perf stat`, and telling a hotspot from noise

`perf stat` gives you two numbers that orient everything:

- **IPC (instructions per cycle).** A modern x86 core can retire ~4/cycle. IPC above ~2 means you are compute-bound — the CPU is busy doing work. **IPC below ~1 means you are stalled**, and the usual reason is memory. This one number tells you which half of the optimization world you are in, before you profile anything.
- **cache-miss rate.** `cache-misses / cache-references`. Above ~10% on a workload that should be streaming means your data layout is wrong (see L06).

Then, in `perf report`, distinguishing signal from noise:

1. **Look at the shape, not the numbers.** One symbol at 30% is a hotspot. Twenty symbols at 3% each is a *flat profile*, and a flat profile means there is no hotspot to fix — your problem is architectural, or your program is genuinely doing that much work. Recognizing a flat profile and stopping is a skill.
2. **Run it more than once.** If a symbol moves from 31% to 8% across runs, it was noise or your input varied. Real hotspots are stable.
3. **Self time vs children.** `perf report` defaults to *self* time. A symbol with 2% self and 60% children is a router, not a hotspot. Do not optimize routers.
4. **Watch for the profile lying about inlined code.** At `-O2`, your hot function may have been inlined into its caller and vanished from the report. `perf report` can attribute to the inline frames if the DWARF is there (`--inline`, on by default in recent versions), but sometimes you have to check the disassembly (`perf annotate`) to see what actually happened.
5. **Beware the profiler's own skid.** Sampled instruction pointers land a few instructions past the event on x86 unless you use precise events (`perf record -e cycles:pp`). Do not over-read a single line's attribution.

### Benchmarking properly

Here is a hand-rolled timer, and here is why it measures nothing:

```cpp
// BROKEN. Do not do this.
auto t0 = std::chrono::steady_clock::now();
for (int i = 0; i < 1'000'000; ++i) {
    int x = expensive(i);          // result unused
}
auto t1 = std::chrono::steady_clock::now();
```

Four things went wrong, and all four are common:

1. **Dead-code elimination.** `x` is unused and `expensive` has no side effects, so the optimizer deletes the call, then the loop. You measured an empty loop. The classic tell is a timing that does not change when you increase the work.
2. **Constant folding / hoisting.** If `expensive(i)` is `constexpr`-evaluable or loop-invariant, the compiler computes it once — or at compile time — and your loop measures a register copy.
3. **No warmup.** The first iterations pay page faults, cold I-cache, cold branch predictors, and possibly a CPU frequency ramp. If your loop is short, warmup *is* your measurement.
4. **One sample, no variance.** You have a number with no error bar. It is not a measurement; it is an anecdote.

A real harness (Google Benchmark, or nanobench if you want a single header) fixes all four: it runs enough iterations to exceed timer resolution, warms up, repeats, reports variance, and gives you optimizer barriers.

```cpp
benchmark::DoNotOptimize(value);  // forces `value` into memory/a register;
                                  // on GCC/Clang it acts as a read/write
                                  // barrier for global memory
benchmark::ClobberMemory();       // forces all pending writes to global memory
```

Know the exact limitation, because it is the one people get wrong: **`DoNotOptimize(expr)` does not prevent optimization of `expr` itself.** It prevents the *result* being discarded. If `expr` is already constant-foldable, it is still folded, and you still measure nothing. The pattern for a container mutation is: escape the container with `DoNotOptimize(v)` *before* the operation, and `ClobberMemory()` after, so the write cannot be sunk.

**And microbenchmarks lie about cache state.** A benchmark that hammers the same 4KB of data a million times gets a 100% L1 hit rate that your production code — where that data was last touched 200µs and 40 cache-evicting function calls ago — will never see. A microbenchmark that shows a 3x win and a production deploy that shows nothing is the single most common outcome in this entire discipline. Microbenchmarks compare two implementations under identical artificial conditions. They do not predict production. Only production predicts production.

### Throughput vs tail latency

These are different problems with different fixes, and conflating them is a career-long trap.

- **Throughput** is requests/second in aggregate. Batching, buffering, and amortization improve it.
- **Tail latency** is p99 / p999 — the slowest 1% and 0.1%. Batching and buffering usually make it *worse*.

The tail is what users feel. A page that assembles from 20 backend calls hits the p99 of *something* on nearly every load — if each call independently has a 1% chance of being slow, the odds that all 20 are fast are 0.99²⁰ ≈ 82%. Your "1% slow" backend is an 18%-slow page. Median latency is nearly useless as a health metric; it is the number that looks best, which is why it is the one that gets reported.

C++'s structural advantage here is precisely the absence of a GC. There is no stop-the-world pause to show up as a 40ms spike at p999 on a service whose p50 is 400µs. That does not mean C++ is automatically tail-friendly — `malloc` can take a lock, a page fault can hit, a `std::mutex` can be contended — but the largest single source of unscheduled stalls in managed runtimes is simply gone.

### The real cost model, honestly

| Thing | Rough cost | When it actually matters |
|---|---|---|
| L1 cache hit | ~4 cycles | never your problem |
| L2 hit | ~12 cycles | rarely |
| **Main memory (L3 miss)** | **~200-300 cycles** | **constantly, at any scale, once data exceeds cache** |
| Branch mispredict | ~15-20 cycles | tight inner loops on unpredictable data |
| **`malloc`/`free` pair** | **~20-100ns, more under contention** | **any hot path that allocates per item** |
| Uncontended atomic | ~10-20 cycles | rarely |
| **Contended atomic / false sharing** | **hundreds of cycles, worse with core count** | **any shared counter in a hot multithreaded path** |
| Virtual call | ~indirect branch, often predicted | **almost never; this is the most over-blamed cost in C++** |
| `std::function` call | indirect + possible heap alloc | hot paths; and it is worse than a virtual call, which is ironic |

The honest guidance nobody gives you: **at small scale, none of this matters and you should not think about it.** If your service handles 200 requests/second and talks to Postgres, the C++ cost model is irrelevant; you are I/O-bound, exactly as you were in Node. These costs start to dominate when you are doing millions of operations per second on data that does not fit in cache, which is a real regime — it is where ClickHouse and RocksDB live — but it is not most software.

Note also what is *low* on the list. Virtual dispatch is the thing people rip out first and it is almost never the problem. Devirtualizing a call that runs 10,000 times a second saves you microseconds a day. Meanwhile the allocation in the same function costs 100x more, and the cache miss costs 100x more than that.

### Allocation strategy, and why the answer is usually "not yet"

When the profiler genuinely says allocation is the hotspot, in rough order of what to try:

1. **Allocate less.** `reserve()` your vectors. Reuse a buffer across iterations instead of constructing one per call. Take `std::string_view` instead of `const std::string&` so callers stop materializing strings. This is free, and it is usually enough. The fix in this lesson's artifact is exactly this.
2. **Object pool.** Keep a free list of a fixed type. Cheap to write; works when your objects are uniform and long-lived-ish.
3. **Arena / bump allocator.** Allocate a big block; hand out pointers by incrementing an offset; free the entire block at once. Individual `free` becomes a no-op. Perfect for per-request or per-frame lifetimes — allocate everything for one request, drop the whole arena when the response goes out. This is what game engines do per frame and what compilers do per translation unit.
4. **`std::pmr`** (C++17 polymorphic memory resources) — this is the standard-library-blessed way to do (3) with normal containers:

```cpp
#include <memory_resource>
#include <vector>
#include <string>

void handle_request(std::string_view body) {
    // A 64KB arena on the stack. No malloc at all for anything below.
    std::byte buffer[64 * 1024];
    std::pmr::monotonic_buffer_resource arena{buffer, sizeof buffer};

    // These containers allocate from `arena`, not the global heap.
    std::pmr::vector<std::pmr::string> tokens{&arena};
    tokens.reserve(128);
    // ... parse into tokens ...

    // No deallocation loop. monotonic_buffer_resource never frees individual
    // allocations; the whole arena is dropped when it goes out of scope, and
    // it falls back to the upstream resource if 64KB runs out.
}
```

The tradeoff `pmr` makes: the allocator is type-erased behind a virtual `memory_resource*`, so `std::pmr::vector<T>` is a **different type** from `std::vector<T>`, and every allocation is an indirect call. You trade a virtual dispatch (~free) for a `malloc` (~expensive). Usually a good trade, when you need it.

But "when you need it" is the operative clause. **The answer is usually "not yet."** A custom allocator is a permanent complexity tax on every type that touches it, it fragments your codebase into pmr and non-pmr halves, and it is only ever worth it against a profile that says allocation is the hotspot. Reach for step 1, measure again, and stop.

### API design: make lifetime bugs hard to write

This is the architectural half of mastery, and it is worth more than every micro-optimization in this lesson combined.

C++ will not check your lifetimes. Given that, the leverage is in making the wrong thing **unwriteable, or at least unmissable in review**. The mechanism is simple: put ownership in the signature, so the declaration alone answers "who frees this?"

```cpp
// TRANSFER: I am giving you ownership. You free it. I cannot use it after.
void enqueue(std::unique_ptr<Job> job);

// SHARE: genuinely shared ownership; nobody knows who is last. Costs an
// atomic refcount. Use only when you cannot answer "who owns this?"
void subscribe(std::shared_ptr<Session> s);

// BORROW, mutable: I keep ownership. Must outlive the call. Cannot be null.
void normalize(Config& cfg);

// BORROW, const: same, read-only.
double distance(const Route& r);

// OPTIONAL BORROW: might be absent. Caller keeps ownership.
void attach(Logger* log);      // nullptr means "no logger"

// VIEW: non-owning window onto contiguous data. Must not outlive the source.
std::size_t count_words(std::string_view text);
void sum(std::span<const double> xs);
```

Read that list as a vocabulary. A reviewer scanning `void enqueue(std::unique_ptr<Job>)` knows instantly that the caller's pointer is dead afterward — the type system said so, and calling it without `std::move` will not compile. A reviewer scanning `void enqueue(Job* job)` knows nothing at all, and the only way to find out is to read the body and every other caller.

The corollaries that matter:

- **Never take `std::shared_ptr<T>` when you mean "borrow."** `void f(std::shared_ptr<const T> p)` when `f` does not extend the lifetime is a lie in the signature plus two atomic RMWs per call. Take `const T&`.
- **Never take `const std::string&` when you mean "read some characters."** It forces callers holding a `char*` or a `string_view` to allocate. Take `std::string_view`.
- **`string_view`/`span` are the trade you make consciously.** They make zero-copy natural and dangling easy. The rule: **views are for parameters, not for members and not for return values** — unless you document the lifetime contract explicitly and loudly. `std::string_view f()` returning a view into a temporary is a dangling bug that compiles and often "works."
- **A raw `T*` in a modern C++ signature means exactly one thing: a non-owning, nullable borrow.** If it means anything else, you have failed to communicate.

The goal is not that lifetime bugs are discouraged. The goal is that writing one requires going out of your way.

### PIMPL as compile-time architecture

```cpp
// engine.hpp -- consumers include this. Note what it does NOT name.
#include <memory>
class Engine {
public:
    Engine();
    ~Engine();                          // MUST be out-of-line: see below
    Engine(Engine&&) noexcept;
    Engine& operator=(Engine&&) noexcept;
    void run();
private:
    struct Impl;                        // incomplete type
    std::unique_ptr<Impl> p_;
};
```

```cpp
// engine.cpp
#include "engine.hpp"
#include <boost/asio.hpp>   // 100k lines that consumers never parse
struct Engine::Impl { /* ... */ };
Engine::Engine() : p_(std::make_unique<Impl>()) {}
Engine::~Engine() = default;            // defined HERE, where Impl is complete
Engine::Engine(Engine&&) noexcept = default;
Engine& Engine::operator=(Engine&&) noexcept = default;
```

What you bought: consumers no longer parse `<boost/asio.hpp>`, and changing `Impl`'s members does not rebuild them. What you paid: one heap allocation and one indirection per `Engine`, and no inlining across the boundary. It is also the standard technique for **ABI stability** in a shared library — `sizeof(Engine)` is one pointer forever, so you can add members to `Impl` without breaking consumers who were compiled against the old header. That is a real, load-bearing property, and it connects directly to the ABI discussion in L09.

The trap: `~Engine() = default;` **in the header** does not compile, or worse, compiles into a `delete` of an incomplete type. `unique_ptr`'s destructor needs `Impl` complete, and the header does not have it. The destructor (and the move operations) must be defined in the `.cpp`. Every PIMPL tutorial mentions this because everyone hits it.

### Exceptions vs error codes vs `std::expected`

| | Exceptions | Error codes (`int`, `errno`, `std::error_code`) | `std::expected<T, E>` (C++23) |
|---|---|---|---|
| Cost when no error | **zero** (table-driven unwinding; not a single instruction on the happy path) | a branch per call, always | a branch per call; return object is `sizeof(T)`-ish + a discriminant |
| Cost when error | **expensive** — µs-scale: unwind tables, RTTI lookup, and a **global lock** in the libstdc++ unwinder | same as happy path | same as happy path |
| Ignorable? | no — propagates automatically | **yes, silently** — the #1 source of ignored failures | no in practice (`[[nodiscard]]`) |
| Visible in the signature? | no (`noexcept` only says "never") | yes | **yes, and in the type** |
| Composes through generic code | yes, automatically | badly — every layer must forward manually | via monadic ops (`and_then`, `transform`, `or_else`) |
| Works with constructors | **yes — the only mechanism that does** | no | no |
| Binary size | unwind tables (often can be reclaimed) | small | small |
| Allowed everywhere? | **no** — banned in a lot of real code | yes | yes |

The honest tradeoff, stated plainly: **exceptions are the fastest option for errors that are actually exceptional, and the worst option for errors that are routine.** A parse function that fails on 30% of inputs and throws is a performance disaster — and note that the libstdc++ throw path takes a global mutex, so throwing from many threads at once serializes them. The same function returning `std::expected<Ast, ParseError>` is fine.

Where each is right:

- **Exceptions**: constructor failure (there is no other mechanism — a constructor has no return value), truly rare conditions, and code that must compose through templates you do not control. This is what the standard library does.
- **Error codes**: C ABI boundaries, embedded targets with no unwinder, and anywhere the toolchain builds with `-fno-exceptions`.
- **`std::expected<T, E>`**: routine, expected failure in modern code — parsing, lookups, validation, I/O. It is the right default for new code where you have C++23. It is what `Result<T, E>` is in Rust and what a discriminated union return type is in TypeScript, and the mental model transfers directly.

And the part that is not a technical tradeoff at all: **exceptions are banned in a lot of real C++.** The Google C++ Style Guide forbids them, and is explicit that the reason is not that exceptions are bad in principle but that Google's existing code was not written to be exception-safe and converting it is infeasible. Most AAA game engines (including Unreal, historically) and most embedded/safety-critical codebases disable them too, for binary size, determinism, and the unwinder's cost. If you join a codebase built with `-fno-exceptions`, this table collapses to one column, and arguing about it is not a good use of your first month.

Availability check before you reach for it: `std::expected` is C++23, in libstdc++ from GCC 12 and libc++ from Clang 16 — verify against your actual toolchain's status page rather than trusting this line.

### FFI and the DLL boundary

The rule, stated as a rule because it has no interesting exceptions: **do not expose C++ types across a shared library boundary you do not control both sides of.**

Why. `std::string`, `std::vector`, and every other C++ type have no standardized ABI. Their layout depends on the standard library, its version, and the flags it was built with — exactly the `_GLIBCXX_USE_CXX11_ABI` problem from L09. Passing a `std::string` across a `.so`/`.dll` boundary means both sides must have been built with an identical toolchain and identical flags. If you can guarantee that (one repo, one build), fine. If a customer loads your plugin with *their* compiler, you have shipped a landmine. Worse: `new` in your DLL and `delete` in theirs means allocating from one heap and freeing into another, which on Windows is corruption, not an error.

The portable boundary is C:

```cpp
// api.h -- consumable from C, C#, Python, Node, anything.
#ifdef __cplusplus
extern "C" {
#endif

typedef struct geo_engine geo_engine;   // opaque handle; no layout exposed

geo_engine* geo_engine_create(void);
void        geo_engine_destroy(geo_engine*);          // WE free what WE allocated
int         geo_engine_run(geo_engine*, const char* input, double* out_km);

#ifdef __cplusplus
}
#endif
```

`extern "C"` disables name mangling and pins the calling convention. What crosses: primitives, pointers, and opaque handles. What does not cross: C++ types, exceptions (an exception escaping an `extern "C"` function is undefined behavior — catch everything at the boundary and convert to an error code), and ownership ambiguity (whoever allocates, frees). Every C++ library with a real plugin story — and every C++ library callable from another language — has this shape underneath, because it is the only thing that works.

### When C++ is the wrong answer

This section is the point of the tier, so it gets argued rather than hedged.

C++ buys you exactly three things, and charges enormously for them:

1. **Deterministic latency.** No GC, no JIT warmup, no runtime deciding when to stall you. You can hit a hard p999.
2. **Control over memory.** Layout, allocation, and footprint are yours. You can run in 4MB, or lay out a struct so a hot loop streams through cache.
3. **Direct access.** Hardware, SIMD intrinsics, the kernel, existing C/C++ libraries with no FFI tax.

If your problem does not need at least one of those, **C++ is a liability** and the honest answer is to use something else. Here is the ledger:

| Dimension | C++ | The alternative you should have used |
|---|---|---|
| Time to first working version | slow | Go/TS/Python: hours vs days |
| Memory safety | **you, manually, with no net** | Rust (checked), Go/C#/TS (GC'd) |
| Concurrency safety | data race = UB, caught only if you run TSan | Go (still racy, but a race is a race, not UB); Rust (prevented at compile time) |
| Dependency management | genuinely bad (see L09) | `go get`, `npm i`, `cargo add`, `dotnet add` |
| Build times | minutes to hours | seconds |
| Hiring | small, expensive, senior pool | large |
| Onboarding a mid-level engineer | months before they can be trusted with lifetime | weeks |
| Deterministic latency | **best in class** | Rust ties; Go's GC is good but nonzero; C#/Java worse; Node worse still |
| Memory footprint | **best in class** (Rust ties) | Go ~2x; managed runtimes much more |
| Hardware / SIMD / kernel | **native** | FFI tax, or impossible |
| Existing C++ ecosystem | **native** | wrapper hell |

Where C++ genuinely earns it, with real examples:

- **Databases and query engines.** ClickHouse and RocksDB are C++ because they are memory-layout machines: vectorized execution, custom allocators, and cache-aware data structures are the product, not an optimization.
- **Compilers and toolchains.** LLVM is C++, and Chromium/V8 are C++, and both are also honest cautionary tales about what a multi-million-line C++ codebase costs to maintain — Chromium's own security data has repeatedly put ~70% of its serious bugs in memory safety, which is why Chrome and Android are both actively moving new code to Rust.
- **Game engines.** Unreal Engine is C++, for frame-budget determinism and hardware access, and it is another honest example: Epic layers UnrealScript-descendant Blueprints on top precisely because most gameplay code should not be C++.
- **High-frequency trading.** The one domain where microseconds are money and a GC pause is a business loss. C++ (and increasingly Rust) is the only serious answer.
- **Embedded and real-time.** 64KB of RAM and no allocator. There is no debate here.

And be careful with the counterexample everyone reaches for: **PostgreSQL is C, not C++.** So is Redis, so is SQLite, so is the Linux kernel, so is Git. "Systems software is written in C++" is folklore; a great deal of the most important systems software is C, and some of the most demanding new work in this space (Firecracker, parts of Android, the Linux kernel's new drivers) is Rust. If you are writing a greenfield systems component in 2026 and the only reason for C++ is "it's fast," the honest answer is that Rust is also fast and will not let you write a use-after-free. The strongest remaining reason to pick C++ for something new is the one nobody likes to say out loud: **the ecosystem and the team you already have.** That is a real reason. It is just not a technical one, and you should know which kind of reason you are giving.

---

## The workflow (copy this)

1. **State the goal as a number before you touch anything.** "p99 under 5ms at 10k rps," not "make it faster." Without a target you cannot know when to stop, and optimization without a stopping condition is a hobby.
2. **Reproduce it with a load that resembles production.** Real data sizes, real cardinality, real access patterns. A benchmark on 100 rows tells you about L1 cache, not about your service.
3. **`perf stat` first.** Read IPC. Below ~1 means memory-bound; above ~2 means compute-bound. This costs 30 seconds and eliminates half the possibilities.
4. **`perf record -g` and read the report.** Find the top self-time symbol. If the profile is flat, stop — your problem is architectural, and no local change will help.
5. **Form a hypothesis you could be wrong about.** "31% of samples are in `_int_malloc` because `add()` constructs a `std::string` per call." Write it down before you fix it, so you can be shown wrong.
6. **Change exactly one thing.** Not three. If you change three and it gets 2x faster, you have learned nothing and you cannot revert the two that hurt.
7. **Prove it with a real harness.** Google Benchmark or nanobench, with `DoNotOptimize`, warmup, and repetitions. Report the variance, not just the mean.
8. **Re-profile.** The hotspot moved. It always moves. Either you are now fast enough (go back to step 1's number) or there is a new top symbol.
9. **Verify in production, not in the benchmark.** The microbenchmark said 3x. Production is the only thing that gets a vote.
10. **Ask the last question honestly.** Now that you know where the time goes — should this have been C++ at all? Sometimes the profile's real message is "you built the wrong thing in the wrong language."

---

## Produce the artifact

A measurably slow program, profiled with `perf`, fixed with one targeted change, proven with Google Benchmark.

### The program

```cpp
// aggregate.cpp -- sums a value per key over a stream of events.
// This is the shape of a real metrics rollup: high volume, modest cardinality.
#include <cstdint>
#include <cstdio>
#include <map>
#include <random>
#include <string>
#include <string_view>
#include <vector>

struct Event {
    std::string   key;
    std::uint64_t value;
};

// Build a synthetic event stream: `n` events over `distinct` keys.
std::vector<Event> make_events(std::size_t n, std::size_t distinct) {
    std::vector<std::string> keys;
    keys.reserve(distinct);
    for (std::size_t i = 0; i < distinct; ++i) {
        char buf[64];
        // 25 characters. This length is DELIBERATE: libstdc++'s std::string
        // stores up to 15 chars inline (SSO). At 25, every copy of this key
        // is a heap allocation. That single fact is what this lesson is about.
        std::snprintf(buf, sizeof buf, "user_session_metric_%05zu",
                      static_cast<std::size_t>(i));
        keys.emplace_back(buf);
    }

    std::mt19937_64 rng{42};                       // fixed seed: reproducible
    std::uniform_int_distribution<std::size_t> pick(0, distinct - 1);

    std::vector<Event> events;
    events.reserve(n);
    for (std::size_t i = 0; i < n; ++i)
        events.push_back(Event{keys[pick(rng)], 1});
    return events;
}

// ---------------------------------------------------------------------------
// VERSION A -- the slow one. Looks completely reasonable.
// ---------------------------------------------------------------------------
class CopyingAggregator {
public:
    void add(std::string_view key, std::uint64_t v) {
        // std::map's comparator is std::less<std::string>, which can only
        // compare std::strings. So operator[] must MATERIALISE a std::string
        // from the view -- a 25-byte heap allocation -- on EVERY call,
        // including the ~99.99% of calls where the key already exists and
        // the temporary is destroyed microseconds later.
        totals_[std::string(key)] += v;
    }
    const std::map<std::string, std::uint64_t>& data() const { return totals_; }
private:
    std::map<std::string, std::uint64_t> totals_;
};

// ---------------------------------------------------------------------------
// VERSION B -- the fix. ONE change: a transparent comparator.
// ---------------------------------------------------------------------------
class ViewAggregator {
public:
    void add(std::string_view key, std::uint64_t v) {
        // std::less<> (i.e. std::less<void>) is a TRANSPARENT comparator: it
        // has a member type `is_transparent`, which is the opt-in signal that
        // unlocks std::map's template find() overload -- the one that accepts
        // any type comparable with the key. So this find() compares the
        // string_view directly against the stored strings. No temporary.
        // No allocation.
        if (auto it = totals_.find(key); it != totals_.end()) {
            it->second += v;
            return;
        }
        // Only on first sight of a key do we allocate and store an owning
        // copy -- which we must, because the map owns its keys and the
        // string_view does not own anything.
        totals_.emplace(std::string(key), v);
    }
    const std::map<std::string, std::uint64_t, std::less<>>& data() const {
        return totals_;
    }
private:
    std::map<std::string, std::uint64_t, std::less<>> totals_;
};

#ifndef GEO_BENCH_MAIN
int main() {
    const auto events = make_events(5'000'000, 500);
    CopyingAggregator agg;
    for (const auto& e : events) agg.add(e.key, e.value);

    std::uint64_t total = 0;
    for (const auto& [k, v] : agg.data()) total += v;
    std::printf("keys=%zu total=%llu\n", agg.data().size(),
                static_cast<unsigned long long>(total));
    return 0;
}
#endif
```

### Step 1: build for profiling and triage

```bash
g++ -std=c++20 -O2 -g -fno-omit-frame-pointer aggregate.cpp -o aggregate
perf stat ./aggregate
```

The shape of what comes back (your numbers will differ; the *shape* is the point):

```
 Performance counter stats for './aggregate':

          2,914.31 msec task-clock                #    0.999 CPUs utilized
    10,982,441,203      cycles                    #    3.768 GHz
     8,102,556,918      instructions              #    0.74  insn per cycle
     1,631,004,772      branches                  #  559.665 M/sec
        49,338,215      branch-misses             #    3.02% of all branches
```

**IPC is 0.74.** That is the first real datum: below 1 means this program is *stalled*, not computing. It is waiting on memory. Branch misses at 3% are unremarkable and not the story. Do not go optimize branches.

### Step 2: find the hotspot

```bash
perf record -g --call-graph=fp -F 999 ./aggregate
perf report --stdio --sort=symbol --percent-limit=2
```

The report shape:

```
# Overhead  Symbol
# ........  ..............................................................
#
    28.41%  [.] _int_malloc
    16.90%  [.] _int_free
    11.02%  [.] std::_Rb_tree<...>::_M_get_insert_hint_unique_pos
     9.77%  [.] malloc
     8.13%  [.] operator new(unsigned long)
     6.44%  [.] cfree
     5.02%  [.] std::_Rb_tree<...>::find
     ...
```

Sit with this. **Roughly 70% of the time is in the allocator.** Not in the tree. Not in string comparison. Not in anything you wrote. There is no line in `add()` that says "allocate" — the allocation is inside the implicit conversion from `string_view` to `std::string` in `totals_[std::string(key)]`, and it is the entire program.

You would not have found this by reading. You would have stared at the `std::map` and swapped it for `std::unordered_map`, which would have helped a little and left 70% of the time on the table, and you would have "learned" that hash maps are faster. This is exactly the doctor prescribing iron.

Confirm the hypothesis by looking at callers:

```bash
perf report --stdio -g graph,0.5,caller --symbol-filter=_int_malloc
```

which walks the stack back through `operator new` → `std::string::_M_construct` → `CopyingAggregator::add`. Now you have a mechanism, not a correlation.

### Step 3: one targeted fix

Switch `CopyingAggregator` to `ViewAggregator`. That is the entire change: `std::less<>` as the comparator, and `find`/`emplace` instead of `operator[]`. Nothing else moves.

Why it works: with a transparent comparator, `find(std::string_view)` resolves to `std::map`'s template overload and compares the view directly against stored keys. The 5,000,000 lookups do zero allocations. Only the 500 first-sights allocate.

Why `operator[]` cannot be fixed the same way: `operator[]` must be able to *insert*, which means it must construct an owning `Key`, so it takes `const Key&`/`Key&&` and has no heterogeneous overload — even in C++23. Heterogeneous lookup exists for `find`, `count`, `contains`, `equal_range`, `lower_bound`, and `upper_bound`. `find`-then-`emplace` is the pattern precisely because of this.

### Step 4: prove it

```cpp
// bench.cpp
#define GEO_BENCH_MAIN
#include "aggregate.cpp"
#include <benchmark/benchmark.h>

namespace {
constexpr std::size_t kEvents   = 1'000'000;
constexpr std::size_t kDistinct = 500;

// Built once, outside the timed loop. Generating input INSIDE the loop is a
// classic way to measure your random number generator instead of your code.
const std::vector<Event>& events() {
    static const std::vector<Event> e = make_events(kEvents, kDistinct);
    return e;
}
}  // namespace

template <typename Agg>
static void BM_Aggregate(benchmark::State& state) {
    const auto& ev = events();
    for (auto _ : state) {
        Agg agg;
        for (const auto& e : ev) agg.add(e.key, e.value);
        // Without these two, the optimizer is entitled to observe that `agg`
        // is never read and delete the entire loop. That is not a hypothetical
        // -- it is the single most common way hand-rolled benchmarks report
        // "infinitely fast".
        benchmark::DoNotOptimize(agg);
        benchmark::ClobberMemory();
    }
    state.SetItemsProcessed(static_cast<std::int64_t>(state.iterations()) *
                            static_cast<std::int64_t>(ev.size()));
}

BENCHMARK_TEMPLATE(BM_Aggregate, CopyingAggregator)
    ->Unit(benchmark::kMillisecond)->Repetitions(10)->ReportAggregatesOnly(true);
BENCHMARK_TEMPLATE(BM_Aggregate, ViewAggregator)
    ->Unit(benchmark::kMillisecond)->Repetitions(10)->ReportAggregatesOnly(true);

BENCHMARK_MAIN();
```

```cmake
# add to the L09 project's CMakeLists.txt
include(FetchContent)
FetchContent_Declare(benchmark
  GIT_REPOSITORY https://github.com/google/benchmark.git
  GIT_TAG        v1.9.5
  GIT_SHALLOW    TRUE
  SYSTEM)
# Google Benchmark's own tests want GTest. We are not running them.
set(BENCHMARK_ENABLE_TESTING OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(benchmark)

add_executable(geo_bench bench.cpp)
target_link_libraries(geo_bench PRIVATE benchmark::benchmark geo_options)
```

```bash
cmake --build build --target geo_bench
# Benchmark on a quiet machine. CPU frequency scaling will otherwise show up
# as variance you will misread as a real effect.
sudo cpupower frequency-set --governor performance   # if available
./build/geo_bench --benchmark_repetitions=10
```

Output shape:

```
Benchmark                                    Time      Items/s
------------------------------------------------------------------
BM_Aggregate<CopyingAggregator>_mean      118 ms      8.47M/s
BM_Aggregate<CopyingAggregator>_stddev    2.1 ms
BM_Aggregate<ViewAggregator>_mean          41 ms     24.4M/s
BM_Aggregate<ViewAggregator>_stddev       0.9 ms
```

Read the stddev, not just the mean. A 2.9x gap with ~2% standard deviation is real. A 5% gap with 8% stddev is nothing, and reporting it would be dishonest.

Then re-profile. `perf report` on the fixed binary shows `_int_malloc` collapsed out of the top and `_Rb_tree::find` now on top — the new hotspot is tree traversal, which is what the code was always *supposed* to be doing. That is your signal that this fix is finished. The next fix, if you need one, is a different question (`unordered_map`? a flat sorted vector? interning the keys to integers upstream?), and it needs its own profile.

### The subtlest correctness point: this fix does nothing for short keys

The whole win depends on the keys being 25 characters.

libstdc++'s `std::string` has a **15-character inline buffer** (SSO — the small string optimization). If your keys were `"cpu"` and `"mem"`, `std::string(key)` allocates *nothing*: it memcpy's three bytes into the object's own storage. The profile would show no `_int_malloc` at all, this "optimization" would measure as zero, and you would have added a transparent comparator and a `find`/`emplace` dance for nothing.

That is not a footnote. It is the lesson:

- **The same source code has a completely different cost profile depending on runtime data you cannot see.** Nothing in `totals_[std::string(key)]` tells you whether it allocates. Key length decides, and key length lives in production, not in your editor.
- **The SSO threshold is not standardized.** 15 in libstdc++, 22 in libc++, 15 in MSVC. Your fix's value changes with your standard library.
- **This is precisely why you profile with production-shaped data.** Benchmark this with 8-character keys and you conclude the optimization is worthless. Benchmark with 25 and you conclude it is a 3x win. Both are correct measurements of different programs, and only one of them is yours.

If you take one thing from this lesson: the profiler is not a way to confirm what you already believed. It is the only reason you know anything at all.

---

## Pitfalls

### 1. Optimizing without profiling

**Symptom:** Two days of work, a more complicated codebase, and a 1% improvement. Or a regression.

**What happens:** You optimized what you could see. In C++, the expensive things — allocation, cache misses, contention — are not visible in the source. The loop you were staring at was 3% of runtime; the implicit `std::string` construction next to it was 70%.

**Fix:** `perf stat` then `perf record` before touching anything. Write the hypothesis down before the fix so you can be proven wrong. If the profile is flat, stop: there is no hotspot, and your problem is architectural.

---

### 2. The hand-rolled timer that measures an empty loop

**Symptom:** Your optimized version and your unoptimized version take the same time. Or something takes 0.3ns. Or the time does not change when you double the work.

**What happens:** The result was unused, so dead-code elimination deleted the call and then the loop. You timed nothing. This is not rare — it is the default outcome at `-O2`.

**Fix:** Use Google Benchmark or nanobench. Use `benchmark::DoNotOptimize` on the result and `ClobberMemory()` after mutations. And know the limit: `DoNotOptimize(expr)` stops the *result* being discarded, not `expr` itself from being constant-folded. Sanity-check by doubling the input and confirming the time roughly doubles.

---

### 3. Believing the microbenchmark

**Symptom:** The benchmark said 3x. Production shows nothing.

**What happens:** The benchmark hammered the same few KB in a tight loop with a 100% L1 hit rate and a perfectly trained branch predictor. Production touches that data once every 200µs with a cold cache, between forty other function calls that evicted it. You measured a machine state that does not occur.

**Fix:** Treat microbenchmarks as a comparison between two implementations under identical artificial conditions — which is what they are good at — never as a prediction of production. Validate with production-shaped data at production cardinality, then with production itself.

---

### 4. Optimizing the median when the tail is the problem

**Symptom:** p50 improved 20%. Users report no change, or complain more.

**What happens:** You batched, or you added a cache, or you buffered. All three improve throughput and average latency, and all three *add* tail latency — the unlucky request now waits for a batch to fill or a cache to refill. Users experience the tail: fan out to 20 backends and you hit somebody's p99 on nearly every page load.

**Fix:** Measure p99 and p999 and make them the goal. Use histograms (HdrHistogram or equivalent), never averages — an average latency cannot represent a bimodal distribution, and every real latency distribution is bimodal. Ask of every optimization: what does this do to the tail?

---

### 5. Reaching for a custom allocator too early

**Symptom:** A `pmr`-ified codebase, split into pmr and non-pmr halves, that is not measurably faster.

**What happens:** Allocation was 4% of runtime. You bought a permanent complexity tax — `std::pmr::vector<T>` is a different type from `std::vector<T>`, every allocator call is virtual, and lifetime bugs around a `memory_resource` that outlives its buffer are now possible — for 4%.

**Fix:** Exhaust "allocate less" first: `reserve()`, reuse buffers, take `string_view` instead of `const string&`. Those are free. Reach for arenas/`pmr` only against a profile that says the allocator is the hotspot, and only where the lifetime is genuinely scoped (per-request, per-frame).

---

### 6. Blaming virtual dispatch

**Symptom:** A CRTP refactor that made the code unreadable and the benchmark identical.

**What happens:** Virtual dispatch is the most over-blamed cost in C++. An indirect call through a well-predicted vtable pointer is a handful of cycles. Meanwhile the `std::string` allocation in the same function costs 100x that, and the L3 miss costs 100x again. Devirtualizing a call that runs 10k times a second saves microseconds per day.

**Fix:** Profile. Virtual dispatch matters when it prevents inlining of a *tiny* function called millions of times in a tight loop — a real but narrow case. If that is genuinely your profile, CRTP or `std::variant` + `std::visit` are the tools. If it is not, leave the vtable alone.

---

### 7. Throwing exceptions on a routine path

**Symptom:** p99 latency spikes under load, and the spikes get dramatically worse as you add threads.

**What happens:** Exceptions are zero-cost on the happy path and expensive on the throw path — microseconds, involving unwind-table lookup and RTTI. In libstdc++ the unwinder takes a **global lock**, so many threads throwing at once serialize on it. A validation layer that throws on 30% of requests is a scalability bug wearing an error-handling costume.

**Fix:** Exceptions are for exceptional conditions. Routine, expected failure returns `std::expected<T, E>` (C++23) or an error code. Reserve throwing for constructor failure — where there is no alternative — and for genuinely rare conditions.

---

### 8. Passing C++ types across a shared-library boundary

**Symptom:** A plugin works with your build and corrupts memory with a customer's. Or `free(): invalid pointer` on shutdown.

**What happens:** `std::string` has no standardized ABI; its layout depends on the standard library, its version, and flags like `_GLIBCXX_USE_CXX11_ABI` (see L09). Two sides built with different toolchains disagree about layout and link anyway. Separately: `new` in your DLL and `delete` in theirs allocates from one heap and frees into another.

**Fix:** `extern "C"` at every boundary you do not control both sides of. Pass primitives, pointers, and opaque handles. Whoever allocates, frees — export a `destroy` function. Catch every exception at the boundary and convert it to an error code; letting one escape an `extern "C"` function is undefined behavior.

---

## Terms used

**sampling profiler**
Interrupts the process periodically (timer or hardware event) and records the call stack. Low overhead (a few percent), statistically accurate, does not distort the program's timing. `perf record`, VTune. The default choice.

**instrumenting profiler**
Records every function entry and exit for exact counts, at 10-50x slowdown that destroys the cache and timing behavior you were trying to measure. Callgrind's costs are *simulated*, not measured.

**IPC (instructions per cycle)**
Retired instructions divided by cycles, from `perf stat`. Above ~2 means compute-bound; below ~1 means stalled, usually on memory. The fastest single diagnostic you have.

**flame graph**
A visualization where width is aggregate time and vertical stacking is call depth. Wide plateaus are hotspots. Best for spotting cost spread across many callers, which a flat report hides.

**flat profile**
A report with no dominant symbol — twenty things at 3% each. It means there is no hotspot to fix and your problem is architectural. Recognizing one and stopping is a skill.

**self time vs children time**
Self time is spent in the function's own instructions; children time includes callees. `perf report` sorts by self by default. A symbol with 2% self and 60% children is a router, not a hotspot.

**dead-code elimination**
The optimizer removing computation whose result is never observed. The reason a naive benchmark loop measures nothing, and the reason `benchmark::DoNotOptimize` exists.

**`benchmark::DoNotOptimize` / `ClobberMemory`**
Google Benchmark's optimizer barriers. `DoNotOptimize(x)` forces `x` into memory or a register and acts as a read/write barrier for global memory; `ClobberMemory()` forces pending writes out. Neither prevents `x`'s own expression from being constant-folded.

**tail latency (p99 / p999)**
The 99th and 99.9th percentile of the latency distribution. What users experience, because any page fanning out to N backends hits somebody's tail. Averages cannot represent it; use histograms.

**cache line**
The unit the CPU actually moves between memory and cache — 64 bytes on x86-64. You never load one byte. Everything about data layout follows from this.

**false sharing**
Two threads writing different variables that share a cache line, forcing coherence traffic on every write. Looks like contention with no lock. Fixed with padding or `alignas(std::hardware_destructive_interference_size)`.

**SSO (small string optimization)**
`std::string` storing short contents inside the object rather than on the heap. 15 chars in libstdc++, 22 in libc++, 15 in MSVC — not standardized. Determines whether a string copy allocates, which determines whether this lesson's fix does anything.

**transparent comparator**
A comparator with a nested `is_transparent` type (e.g. `std::less<>`), which opts an associative container into heterogeneous lookup — `find`/`contains`/`count` overloads that accept anything comparable with the key, so no temporary key is constructed. C++14 for ordered containers; C++20 for unordered.

**arena / bump allocator**
Allocate one large block, hand out pointers by incrementing an offset, free the whole block at once. Individual frees are no-ops. Ideal for per-request or per-frame lifetimes.

**`std::pmr`** (C++17)
Polymorphic memory resources: containers taking a runtime `memory_resource*` instead of a compile-time allocator type. `std::pmr::monotonic_buffer_resource` is the standard arena. Costs a virtual call per allocation and makes `std::pmr::vector<T>` a distinct type from `std::vector<T>`.

**`std::expected<T, E>`** (C++23)
A return type holding either a value or an error, with monadic composition (`and_then`, `transform`, `or_else`). The C++ equivalent of Rust's `Result` and of a discriminated-union return in TypeScript. libstdc++ from GCC 12, libc++ from Clang 16 — verify against your toolchain.

**PIMPL**
Hiding private members behind an opaque `unique_ptr<Impl>` so the header never names their types. Cuts rebuild fan-out and freezes `sizeof` for ABI stability. Requires the destructor and move operations to be defined out-of-line, where `Impl` is complete.

**`extern "C"`**
Disables name mangling and pins the calling convention, producing a C-compatible symbol. The only portable boundary for a shared library, because C++ types have no standardized ABI.

**zero-cost exceptions**
The table-driven unwinding model: no instructions on the non-throwing path, and an expensive table lookup (plus, in libstdc++, a global lock) when a throw occurs. "Zero-cost" describes the happy path only, which is exactly the ambiguity that gets misread.

---

## Going deeper

### Common misconceptions worth killing

- **"C++ is fast."** C++ *permits* fast. A `std::string` allocation in a hot loop is slow in any language, and idiomatic C++ written without a profiler routinely loses to Go. The speed is available; it is not free, and it is not the default.
- **"I'll optimize later."** Local optimizations, yes. Data layout is not a local optimization — you cannot retrofit struct-of-arrays or a `span`-based API onto a codebase that returns `shared_ptr<vector<shared_ptr<Widget>>>` everywhere. Some decisions are architectural and their cost is paid at design time or not recoverable.
- **"`unordered_map` is faster than `map`."** Often, but it is a node-based hash map with a bucket array of pointers, so it cache-misses on every lookup, and the standard's iterator-stability requirement effectively forbids the open-addressing layout that makes hash maps fast. `absl::flat_hash_map` beats both, frequently by a lot, and a sorted `std::vector` beats all three at small N.
- **"Zero-cost exceptions are free."** Free when not thrown. Microseconds and a global lock when thrown. The name describes one path.
- **"Rust is C++ but safe, so C++ is obsolete."** For greenfield systems work, that argument is much stronger than C++ advocates like to admit. It collapses against a 20-million-line existing C++ codebase and a team that knows it — which is most real C++ work, and a legitimate reason, just not a technical one.

### Variations worth building

1. **Take the artifact further.** Swap `std::map` for `std::unordered_map` with a transparent hash (needs both `is_transparent` on the hasher *and* on the equality — C++20). Then try interning keys to `uint32_t` upstream so the hot loop touches no strings at all. Profile after each. Note which one the profile actually rewarded.
2. **Rerun the artifact with 8-character keys.** Watch the entire optimization evaporate. This is the SSO lesson, felt rather than read.
3. **Build the false-sharing demo.** Two threads incrementing adjacent `std::atomic<int>`s in one struct, then the same with `alignas(64)`. Measure with `perf stat -e cache-misses`. The ratio will surprise you.
4. **Measure the throw path.** Benchmark a function that returns `std::expected` against one that throws, at 0%, 1%, and 50% failure rates, single-threaded and on 8 threads. The crossover point and the threading behavior are both worth seeing once with your own eyes.
5. **Write the C ABI.** Take the L09 `geo` library and wrap it in an `extern "C"` layer with an opaque handle. Then call it from Node via `ffi-napi` or from C# via `DllImport`. The boundary discipline becomes obvious the moment you have to hand-marshal a string.

### Further reading

- **[Brendan Gregg's `perf` examples](https://www.brendangregg.com/perf.html)** — the single most useful page on Linux profiling that exists, by the person who invented flame graphs. Bookmark it; you will return to it for the exact command line every time, and nobody memorizes these flags.
- **[Agner Fog's optimization manuals](https://www.agner.org/optimize/)** — the primary source for what x86 instructions and micro-architectures actually cost, maintained for decades. Read manual 1; consult 3 and 4 when you need a number rather than a vibe.
- **[Google Benchmark user guide](https://google.github.io/benchmark/user_guide.html)** — read the "Preventing Optimization" section specifically, because that is where the `DoNotOptimize`/`ClobberMemory` semantics and their limits are stated precisely. Most benchmark bugs you will write are already documented there.
- **[Chandler Carruth, "Efficiency with Algorithms, Performance with Data Structures"](https://www.youtube.com/watch?v=fHNmRkzxHWs)** (CppCon 2014) — the clearest single explanation of why the C++ cost model is about memory rather than instruction counts, from someone who spent years on Clang's optimizer. Still the best 60 minutes available on this.
- **[Google C++ Style Guide: Exceptions](https://google.github.io/styleguide/cppguide.html#Exceptions)** — worth reading not for the rule but for the *reasoning*, which is unusually honest: they say plainly that exceptions would be fine in a new codebase and that their ban is about existing code. It is a good model of how real engineering constraints beat language ideology.
- **[ClickHouse's architecture overview](https://clickhouse.com/docs/en/development/architecture)** — a rare document where a production C++ system explains *why* its data layout is what it is. Read it as the answer to "what does it actually look like when the C++ cost model is the product."

---

## Closing the guide

You have reached the end of ten lessons, and the honest accounting matters more here than a summary would.

What you have now is a real model of how this language works. You know that a variable *is* the object and that assignment copies. You know that the compiler sees one translation unit and the linker staples the rest together on trust. You know that RAII is the best idea in the language and that `std::move` does not move anything. You know that undefined behavior is not unpredictable output but a premise the optimizer is allowed to assume is false, which is why your null check disappeared. You know that a data race is UB rather than a lost update. You know that `_int_malloc` at 30% is a normal profile and that a cache miss costs 200 cycles. You know why two TUs built with different flags link cleanly and corrupt memory in production.

That is not nothing. It is, genuinely, more than some people who list C++ on a resume can say.

And it is not experience. Read `_index.md` again if you need the reminder: this guide exists because an application asked for years of production C++, and the honest answer is still zero. Ten lessons did not change that and could not have. Understanding is not experience — understanding is knowing *why* the use-after-free happens; experience is having shipped the bug, been paged at 3am, spent six hours reading a core dump that pointed at the victim instead of the culprit, and carrying the scar that makes you write the API differently forever. Nothing on a page does that.

But "zero years, and here is what I actually understand about lifetime, UB, and the memory model" is a defensible, respectable position. It is a real answer to a real question, and a C++ engineer will engage with it — because the things you now understand are exactly the things they use to sort people. Overclaiming does the opposite, and fast: a C++ interviewer probes lifetime and UB precisely because those cannot be faked, and two questions is all it takes. "Zero, but let me tell you what I know" survives that conversation. "About two years" does not survive the follow-up.

What genuine experience would require next is unglamorous and unavoidable:

- **Ship something real.** Not an exercise — something with users, a deadline, and a constraint you did not choose.
- **Maintain it.** Come back to your own code in six months, after the requirements moved, and pay for the design decisions you made when you did not know better. This is where most of the actual learning lives.
- **Debug it in production, under load.** A core dump from a machine you cannot attach to, a heisenbug that vanishes under ASan, a corruption whose stack trace is a lie. Nothing else teaches the discipline this lesson describes, because nothing else makes the cost of skipping it real.
- **Work alongside someone who has done it for a decade.** They will show you, in five minutes, three things this guide got approximately right and one it got wrong.

Do that for a couple of years and the answer stops being zero. Until then, the answer is zero, and you now have something worth saying right after it.
