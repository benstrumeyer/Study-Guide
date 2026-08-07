# C++: Tools — the staff engineer's instrument panel

> In a language with no runtime and no safety net, your tools *are* the safety net. The compiler, the sanitizers, the profiler, and the linker's error text are not accessories to writing C++ — they are how you see the machine at all.

Managed languages give you a runtime that watches your program and tells you when it goes wrong: a `NullReferenceException` with a stack trace, a GC that reclaims what you forgot, a JIT that reports where the time went. C++ gives you none of that by default. A use-after-free "works." A data race prints the right answer nine times and corrupts memory the tenth. A slow function looks identical to a fast one in the source. The entire discipline of professional C++ is compensating for that blindness with instruments you attach deliberately — and the staff move is attaching them *before* the incident, because at `-O0` the bug hides and at 3am the log line you needed isn't there.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **The compiler as a linter** (`-Wall -Wextra -Werror`, `clang-tidy`) | "Is there anything provably wrong or suspicious that the language *let* me write?" | Always on, every build. Cheapest bug-finder you own. |
| **AddressSanitizer (ASan)** | "Did I touch memory I don't own — out of bounds, freed, or leaked?" | Every debug and CI build. First reach for a crash or corruption. |
| **UndefinedBehaviorSanitizer (UBSan)** | "Did I do something the standard leaves undefined — signed overflow, bad shift, null deref, misaligned access?" | Alongside ASan. Cheap, catches the invisible. |
| **ThreadSanitizer (TSan)** | "Do two threads touch the same memory without a happens-before edge?" | Anything with more than one thread. The only tool that sees races. |
| **MemorySanitizer (MSan)** | "Did I read a value I never initialized?" | Deep audits; requires an instrumented libc++, so it's the specialist. |
| **A debugger** (`gdb` / `lldb`) | "What is the exact state at the moment it breaks?" | When you need to *stop time* and inspect, not just detect. |
| **Valgrind (memcheck)** | "Same as ASan, but on a binary I can't recompile." | Third-party binaries, no-rebuild situations. Slower, no source needed. |
| **A profiler** (`perf`, VTune, sampling) | "Where does the time *actually* go?" — as measured, not guessed | Before any optimization. Data over intuition, always. |
| **A microbenchmark harness** (Google Benchmark, nanobench) | "Is this change actually faster, and did the optimizer delete my test?" | Proving a specific hot-path change. Never eyeball a `chrono` diff. |
| **The build system** (CMake + `compile_commands.json`) | "What flags, standard version, and dependencies actually compiled this?" | Foundational. Wrong flags here cause ODR corruption that no other tool catches. |
| **`ccache`** | "Why is my build slow, and can I stop recompiling unchanged headers?" | The moment builds cross a minute. Free iteration speed. |

---

## Core tools, deeply

### The compiler as your first and best linter

**What it is.** GCC and Clang are not just translators; they are the most thorough static analyzers you have, and most of their power ships off by default. `-Wall -Wextra` turns on the warnings that catch real bugs — uninitialized reads, sign-comparison mismatches, fall-through in switches, unused results. `-Werror` promotes them to hard failures so they cannot rot.

**How a staff engineer actually uses it.** Not "I'll clean up warnings later" — warnings-as-errors from commit one, because a warning you tolerate is a warning you stop reading, and the real bug hides in the noise of the fifty you ignored. The staff engineer also runs the code through *both* compilers when they can: GCC and Clang disagree about what's suspicious, and the union of their warnings is strictly better than either. `clang-tidy` layers on top, encoding the C++ Core Guidelines and hundreds of bug patterns the compiler's own warnings don't cover.

**One power move.** Compile the same translation unit at `-O0` and `-O2` and diff the warnings. Optimization enables the dataflow analysis that finds use-of-uninitialized and dead-code-from-UB warnings the unoptimized build can't see — the higher optimization level is a *different* bug detector, not just faster code.

**Its blind spot.** The compiler sees one translation unit at a time (see [the compilation model](./lessons/L01-compilation-model-and-the-linker.md)). It cannot catch anything that spans the link boundary — an ODR violation between two `.cpp` files, a mismatched signature, a lifetime bug that reaches across a function it can't inline. And it cannot catch *runtime* UB: the out-of-bounds index computed from user input compiles perfectly clean.

### The sanitizers — ASan, UBSan, TSan, MSan

**What they are.** Compiler instrumentation (`-fsanitize=...`) that rewrites your program to check itself as it runs. ASan shadows every byte of memory and traps the instant you read or write something out of bounds, freed, or off the end of the stack — and reports the allocation site, the free site, and the access site by name. UBSan traps the undefined operations the compiler otherwise assumes never happen. TSan tracks the happens-before graph across threads and reports the exact two accesses that race. This is the single most important tooling category in the language; [the UB lesson](./lessons/L08-undefined-behavior-and-sanitizers.md) is built around it.

**How a staff engineer actually uses it.** Sanitizers are not a debugging tool you reach for once — they are a *build configuration you run continuously*. ASan+UBSan on every local debug build and on the CI test suite, so the bug is caught by the machine on the pull request, not by a customer in production. TSan gets its own CI job because it's incompatible with ASan in the same binary and because concurrency bugs are exactly the ones that never reproduce on a developer's laptop. The staff engineer treats a sanitizer report as a *test failure*, not a curiosity: a green suite under ASan is a meaningfully different claim than a green suite without it.

**One power move.** Point the sanitized build at your existing test suite and your fuzzers. A sanitizer's job is to turn latent, silent UB into a loud, deterministic crash — so the more code paths you exercise under it, the more of your iceberg surfaces. Google's deployment of hardened, checked builds found over a thousand bugs this way at roughly 0.3% overhead; the lesson is that the bugs were *already there*, just invisible.

**Its blind spot.** Sanitizers only see the paths you execute — they are dynamic, not static, so an unexercised branch with a use-after-free stays hidden. ASan does not catch reads of uninitialized memory (that's MSan's job, and MSan needs an instrumented standard library to avoid false positives, which is why it's the least-used of the four). TSan only reports races on code that actually ran interleaved the way the race requires. And none of them make a racy or UB-laden program *correct* — they make it *loud*, which is different.

### The debugger — gdb and lldb

**What it is.** The instrument that stops the program mid-execution and lets you inspect the exact state: variable values, the call stack, memory contents, register state. Compile with `-g` for debug symbols and the debugger maps addresses back to your source lines and names.

**How a staff engineer actually uses it.** Not as a step-through crutch for logic they could read, but for the three things logging can't give you: a *conditional breakpoint* that fires only when the corrupt value appears, a *watchpoint* that stops the instant a specific memory location changes (which is how you catch "who is clobbering this field?" without guessing), and *post-mortem analysis of a core dump* from a crash you can't reproduce live. The staff engineer also knows the debugger lies at `-O2`: inlining and register allocation scramble the mapping between source and machine, so serious debugging happens on a build with optimization dialed down enough that the state is legible.

**One power move.** The data watchpoint. When a value is being corrupted and you have no idea by whom, set a hardware watchpoint on its address and let the program run — the debugger stops at the exact instruction of the offending write, across any function, any thread. It's the closest thing C++ has to a time machine for "how did this get this way?"

**Its blind spot.** A debugger shows you *one* execution's state; it cannot tell you a race is *possible*, only what happened this run — and attaching it often perturbs timing enough that the heisenbug vanishes (see [the debugging playbook](./debug.md)). It also can't reason about UB the way the optimizer did: the debugger shows source that the compiler may have deleted or reordered, so at high optimization the state it reports can be genuinely confusing.

### The profiler — perf and friends

**What it is.** A sampling profiler like Linux `perf` interrupts your program hundreds or thousands of times a second and records where it was, building a statistical picture of where time is spent — rendered as a flame graph, it shows you the hot stacks at a glance. It can also read the CPU's hardware performance counters: cache misses, branch mispredictions, instructions-per-cycle.

**How a staff engineer actually uses it.** As the *mandatory first step* of any optimization, because the cost model in C++ is invisible in the source (see [production C++](./lessons/L10-production-cpp-performance-and-architecture.md)). The expensive things — a cache miss, a heap allocation, a branch mispredict, atomic contention — do not look expensive in the code, and human intuition about hotspots is wrong often enough that guessing is malpractice. The staff move is to distinguish *sampling* (cheap, low-distortion, "where is time spent") from *instrumentation* (exact call counts, but heavy and distorting) and reach for the former first. And crucially: profile a release build, because the thing you'd profile at `-O0` is a program that doesn't exist in production.

**One power move.** Read the hardware counters, not just the wall-clock samples. A function can be "hot" because it runs a lot or because every iteration stalls on a last-level cache miss — and those demand opposite fixes (algorithmic change vs. data-layout change, per [memory and cache](./lessons/L06-memory-layout-and-cache.md)). The cache-miss and IPC counters tell you *which*, turning "this is slow" into "this is memory-bound."

**Its blind spot.** A sampling profiler shows you where time goes on average; it is weak on *tail latency* — the p99 stall that happens once in a thousand requests may never get sampled, yet it's what wakes you up. It also flattens concurrency: a flame graph of a contended program shows the lock-wait but not the lock-ordering logic that caused it. And it measures the workload you gave it, so a profile from an unrepresentative input optimizes the wrong thing with total confidence.

### The build system — CMake and the toolchain

**What it is.** CMake is the de facto standard for describing how C++ compiles and links (see [build systems](./lessons/L09-build-systems-cmake-and-dependencies.md)). The modern style is target-based: each target declares its usage requirements as `PUBLIC` (consumers need it too), `PRIVATE` (only I need it), or `INTERFACE` (consumers need it, I don't), and those propagate transitively.

**How a staff engineer actually uses it.** They treat the build configuration as a *correctness* concern, not a chore — because the most dangerous C++ bugs of all live here. Two translation units compiled with different flags, a different `-std` version, or a different standard-library implementation can silently disagree about the memory layout of a `std::string`, link without a single warning, and corrupt data in production while every test passes. This is an ODR violation, it is the leading cause of C++ crashes that "make no sense," and no sanitizer or debugger reliably catches it — the only defense is a build system that guarantees one consistent set of flags across the whole program. The staff engineer also emits `compile_commands.json` so that clang-tidy, the language server, and every other tool see the *exact* flags used, not a guess.

**One power move.** Generate and commit the discipline of a single toolchain definition, then wire `ccache` in front of the compiler. Builds stop recompiling unchanged translation units, and the multi-minute rebuild that was killing your iteration loop drops to seconds — the cheapest productivity win in the language.

**Its blind spot.** CMake tells you *how* things were built, not *whether the design is sound*. It will faithfully build an architecture whose headers force a full rebuild on every change; the fix for that is design (PIMPL, forward declarations) not configuration. And it cannot solve the ecosystem's genuinely fragmented dependency story — there is no `npm install` here, and that is a real, permanent cost of the language, not a gap in your setup.

---

## Choosing under pressure

**A crash, a segfault, or memory corruption.** ASan first, every time. It will name the access, the allocation, and (for use-after-free) the free site, which usually *is* the diagnosis. Reach for the debugger and a core dump only when ASan can't reproduce it — meaning the bug lives on a path your run didn't take, which reframes the hunt as "how do I exercise that path?"

**Wrong answer only sometimes, or only under load.** Assume a data race until proven otherwise and run TSan. Intermittent correctness in multithreaded C++ is a race far more often than it is logic, and no amount of debugger stepping will find it because the act of stepping serializes the threads and hides it. TSan is the one tool that reasons about the *possibility* of a race rather than one observed run.

**"It's too slow."** Profiler first, before touching a line. Get a flame graph, find the real hotspot from data, then read the hardware counters to learn *why* it's hot (compute-bound vs. memory-bound vs. contention-bound) before choosing a fix. Optimizing before profiling in C++ is how you spend a day speeding up code that wasn't the bottleneck.

**"Works in debug, crashes in release."** This is a UB signature, almost never a compiler bug. Turn on UBSan and ASan (they run at any optimization level) and rebuild — the divergence exists because the optimizer acted on a UB premise it's allowed to assume is false. The sanitizers catch the UB the optimizer exploited; chasing it in the debugger at `-O2` chases a ghost, because the code you're stepping through may have been deleted or reordered out from under you.

---

## Setup that pays rent

The incident is not the time to add logging, and the crash is not the time to discover your CI never ran a sanitizer. Everything below is configured *before* you need it, so that when something breaks the instrument is already pointed at it.

- **Warnings-as-errors from commit one.** `-Wall -Wextra -Werror` on every target. Adding it to a mature codebase means wading through hundreds of accumulated warnings; adding it at the start means you never accumulate them, and the one real bug never hides in the noise.
- **A sanitized CI build as a first-class job.** ASan+UBSan running the full test suite on every pull request, and a separate TSan job for anything threaded. The goal is that a memory or concurrency bug fails the machine's check on the PR, not a customer's session in production. A green suite that never ran under a sanitizer is a weaker guarantee than it looks.
- **`-g` and frame pointers in your release builds too.** Debug symbols cost disk, not speed, and keeping frame pointers lets `perf` walk the stack. A production crash with a symbolicated core dump is a diagnosis; the same crash stripped is a shrug. Decide this before the crash, because you cannot symbolicate a dump after the fact if the symbols were never emitted.
- **`compile_commands.json` wired into the tree.** One flag in CMake, and suddenly clang-tidy, your editor's language server, and every analysis tool see the true compile flags. Without it they guess, and their diagnostics quietly drift from what actually built.
- **One consistent toolchain, enforced.** A single definition of compiler, standard version, and standard library across the whole build, so the ODR-violation-by-mismatched-flags failure mode simply cannot occur. This is the highest-leverage preventive setup in the language precisely because the bug it prevents is the one no runtime tool will catch for you.
- **`ccache` in front of the compiler and a benchmark harness in the tree.** The first keeps your iteration loop fast enough that you actually re-run the sanitized build; the second means that when you *do* claim a performance win, you can prove it with a harness that defeats the optimizer instead of eyeballing a timer.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook these instruments serve
- [Concepts ladder](./concepts.md) — the reasoning the tools make visible
- [L08: undefined behavior and sanitizers](./lessons/L08-undefined-behavior-and-sanitizers.md) — the sanitizer discipline in depth
- [L10: production C++ — performance and profiling](./lessons/L10-production-cpp-performance-and-architecture.md) — the profiler in its natural habitat
- [debugging (general practice)](../debugging/_index.md) · [memory hierarchy and CPU caches](../memory-hierarchy-cpu-caches/_index.md) · [profiling and benchmarking](../profiling-benchmarking/_index.md)
