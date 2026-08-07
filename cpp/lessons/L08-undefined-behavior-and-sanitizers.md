# Undefined Behavior, Sanitizers, and Debugging
> **UB is not a wrong answer, it is a false premise**: the standard imposes no requirements, and the optimizer is entitled to assume your program never does it — so it deletes the code that only makes sense if you did.

**Tier:** Advanced  ·  **Lesson handle:** Write a small program containing a real UB bug (an out-of-bounds read or a use-after-free), confirm it "works" at `-O0` and misbehaves at `-O2`, then catch it with AddressSanitizer and read the report down to the allocation site.

---

## Intuition

Think about how a proof by contradiction works. You assume something, derive a consequence, hit an absurdity, and conclude the assumption was false. The machinery is sound *only* if your premises are true. Feed a false premise into a valid proof and you can derive literally anything — that a null check is unnecessary, that a loop runs forever, that 1 = 2. The proof isn't broken. The input was.

An optimizing compiler is a theorem prover with a very specific axiom set, and one of its axioms is: **this program has defined behavior.** Not "probably." Not "mostly." It is granted as true, by the language, for free.

So when you write:

```cpp
int v = *p;
if (p == nullptr) return -1;
```

the compiler reasons: *if `p` were null, line 1 would be undefined. The program has defined behavior. Therefore `p` is not null. Therefore the branch on line 2 is dead.* It deletes the check. This is a valid derivation from its axioms. You supplied the false premise.

Now the part that makes this different from every language Ben has used. In C# the reasoning is the same shape but the axiom is *earned*: the runtime checks. `p.Field` on a null reference throws `NullReferenceException` — the runtime pays for a check on every dereference so it can guarantee the axiom holds. `arr[i]` out of range throws `IndexOutOfRangeException`. Use-after-free is not expressible; the GC won't collect what you can still reach. Every mistake you can make is *converted into an exception at the moment you make it*. The axiom "this program has defined behavior" is true because the runtime enforces it, and you pay maybe 5% for that enforcement across the board.

C++ chose the other trade. It does not check, it does not pay, and it does not enforce. It simply assumes. And when your program violates the assumption, the compiler does not find out — it has already reasoned from the false premise and shipped the conclusion.

The intuition to carry: **in C#, a bug is an event that happens at a moment. In C++, UB is a false statement about your program, and its consequences are not local, not immediate, and not necessarily anywhere near where you wrote it.** A use-after-free on line 40 can manifest as wrong output on line 900, or as a deleted null check on line 12 that ran before the free. Which is why the professional response is not "be careful." It is tooling.

---

## What's actually happening

### What the standard actually says

The definition is one sentence, and it is worth reading in its exact shape. From [defns.undefined]:

> **undefined behavior**: behavior for which this document imposes no requirements.

That is the whole thing. Not "unpredictable behavior." Not "implementation may vary." *No requirements at all.* The standard has nothing to say about a program that executes UB — not about its output, not about the code before the UB, not about whether it terminates. The program is outside the language.

The infamous note attached to this in older standards said the permissible behavior ranges from "ignoring the situation completely with unpredictable results" to "terminating a translation or execution." The nasal-demons joke comes from here, and the joke obscures the real point, which is far more mundane and far more dangerous: **the compiler does not produce demons. It produces fast, plausible, silently wrong code.**

### Undefined vs. unspecified vs. implementation-defined

These three get conflated constantly, including by experienced people, and the difference decides whether you have a portability question or a catastrophe.

| | **Undefined behavior** | **Unspecified behavior** | **Implementation-defined behavior** |
|---|---|---|---|
| **Definition** | The standard imposes **no requirements whatsoever**. The program has no meaning. | The standard gives a **set of allowed behaviors** and does not say which you get. The implementation need not document or be consistent. | An **unspecified behavior that the implementation must document** and be consistent about. |
| **Example** | `arr[10]` on `int arr[5]`; `INT_MAX + 1`; use-after-free; a data race; `*p` where `p` is null. | The order of evaluation of function arguments: `f(g(), h())` may call `h` first. Whether two identical string literals share storage. | `sizeof(int)` (4 on nearly everything, 2 on some embedded targets); whether `char` is signed; the number of bits in a byte. |
| **Is your program valid?** | **No.** It is not a C++ program in any meaningful sense. | Yes. It is valid; you just cannot predict which of the allowed outcomes you get. | Yes, and it is fully predictable *for a given compiler + target*. |
| **Portable?** | Nothing to port. There is no behavior to preserve. | Not portable if you depend on a particular choice; the same compiler may even choose differently between builds. | Portable if you check the docs, or guard with `static_assert`/`<cstdint>` fixed-width types. |
| **Does the optimizer weaponize it?** | **Yes.** This is the whole problem. It reasons *from* your UB as a premise and deletes code accordingly. | **No.** It picks one of the allowed behaviors. Your program still means something. | **No.** It picks the documented behavior. |

The load-bearing row is the last one. Unspecified and implementation-defined behavior are *portability* concerns — annoying, tractable, discoverable by testing on a second platform. Undefined behavior is a *correctness* concern of a completely different kind, because the compiler actively reasons from it. `f(g(), h())` giving you `h` first is a surprise. `INT_MAX + 1` gives the compiler license to conclude your loop is infinite.

One more that catches C# refugees: **signed integer overflow is UB; unsigned integer overflow is fully defined.** `unsigned` arithmetic wraps modulo 2^N, guaranteed, by the standard. `int` overflow is undefined. This asymmetry exists so compilers can assume `i + 1 > i` for signed `i` and thereby optimize loops. In C# both wrap by default (`unchecked` context), so the reflex "overflow just wraps" is wrong in C++ exactly half the time, and it is wrong on the half that is UB.

### The major UB categories

Know these from memory. This is the list a C++ interviewer probes:

| Category | Example | Why it's UB |
|---|---|---|
| **Out-of-bounds access** | `v[v.size()]`, `arr[-1]`, reading past a `new int[n]` | The standard defines pointer arithmetic only within an object (plus one-past-the-end, which you may form but not dereference). |
| **Use-after-free** | Using a `T*` after `delete`, or a reference into a `vector` after `push_back` reallocated | The object's lifetime ended. Accessing it has no meaning. |
| **Use-after-return / after-scope** | Returning a reference or pointer to a local; a `string_view` into a temporary | Same as above; the storage is gone. Notoriously appears to work, because the stack slot still holds the bytes. |
| **Uninitialized read** | `int x; if (x > 0)` | The value is indeterminate. Reading it is UB *through C++23*. C++26 changes this — see below. |
| **Signed integer overflow** | `INT_MAX + 1`; `abs(INT_MIN)` | Explicitly UB, on purpose, to enable loop optimization. **Unsigned wraps and is defined.** |
| **Null dereference** | `*p` where `p == nullptr` | Not "throws," not "segfaults." Undefined. Which is what lets the compiler delete your null checks. |
| **Strict aliasing violation** | Reading a `float` object through an `int*` | The compiler assumes objects of unrelated types never alias, and reorders loads/stores accordingly. Use `std::bit_cast` (C++20) or `memcpy`. |
| **Data race** | L07's whole subject | Two threads, same location, one writes, no happens-before edge. |
| **Invalid downcast** | `static_cast<Derived*>(base_ptr)` when the object is not a `Derived` | The compiler assumes the cast was valid and lays out member access accordingly. Use `dynamic_cast` when unsure — it returns null / throws. |
| **Order-of-evaluation / sequencing** | `i = i++ + 1;` `v[i] = i++;` | Two unsequenced modifications of the same scalar, or a modification unsequenced relative to a read of it. (C++17 tightened many of these; the classic `i = i++ + 1` remains UB.) |

### Time-travel optimization, and the null check that vanishes

The single most important mechanism to understand, because it explains why UB debugging is so disorienting: **UB propagates backwards.** The compiler is not simulating your program and reacting when it hits the bad line. It is reasoning about the whole function ahead of time. A consequence derived from UB on line 40 can delete code on line 12.

The canonical demonstration:

```cpp
// vanish.cpp
int check(int* p) {
    int v = *p;              // (1) dereference. UB if p is null.
    if (p == nullptr) {      // (2) the compiler proves this is dead:
        return -1;           //     if p were null, (1) would be UB;
    }                        //     the program has defined behavior;
    return v;                //     therefore p != null; therefore delete (2).
}
```

Compile with `g++ -O2 -S` and read the assembly: the comparison and branch are gone entirely. The function is `mov eax, [rdi]; ret`. At `-O0` the check is present and "works." Your defensive null check disappeared *because you dereferenced first* — and note that the deletion happens to code that runs **before** the UB would.

This is not a hypothetical. It is [CVE-2009-1897](https://nvd.nist.gov/vuln/detail/CVE-2009-1897) in the Linux kernel: `tun_chr_poll` dereferenced `tun->sk` and *then* checked `tun` for null. GCC removed the null check as provably dead, converting a defensive check into an exploitable null-pointer dereference. The kernel developers were not careless; they wrote a check. The compiler was not buggy; it made a valid deduction. The premise was false.

The signed-overflow twin:

```cpp
bool will_overflow(int x) {
    return x + 100 < x;      // -O0: computes it, wraps, returns true for large x.
}                            // -O2: folds to `return false;` — signed overflow is UB,
                             //      so the compiler proves x + 100 > x always.
```

And the loop version, which is why `-Wall` will not save you here:

```cpp
for (int i = 0; i <= n; ++i) { ... }   // if n == INT_MAX, i <= n is always true.
                                       // The compiler may prove the loop never exits.
```

### Why `-O0` works and `-O2` crashes

Now the pattern should be obvious. At `-O0` the compiler translates roughly statement-by-statement and does very little deduction, so most UB "does the naive thing": the out-of-bounds read reads whatever byte is there, the deleted null check isn't deleted, the overflow wraps like the hardware does. At `-O2` the compiler reasons hard, and every deduction it makes from your false premise is another place your program diverges from what you wrote.

Hence the rule from the rubric, stated flatly: **"works in debug, crashes in release" is the signature of undefined behavior, not of a compiler bug.** Compiler bugs exist and are rare; you will encounter roughly one for every two hundred times you suspect one. When debug/release diverge, the prior is overwhelming that your program has UB, and the release build is telling you the truth about it.

The corollary is the mental shift this entire lesson exists for:

> **In C++, "my tests pass" is not evidence of correctness.**

In C#/TypeScript it is decent evidence, because the runtime converts your mistakes into exceptions that your tests observe. In C++ a program with a use-after-free can pass every test, at every optimization level, for three years, and then break when you upgrade the compiler, add an unrelated function, or change a struct field's order — because any of those can change the deduction or the memory layout. Passing tests tell you your program did not visibly misbehave on the paths you ran, under the exact code the compiler generated today. That is a much weaker claim than you are used to it being.

### Sanitizers: what each one actually does

Sanitizers are compiler instrumentation plus a runtime library. They convert UB from "silent, deferred, and weaponized" into "loud, immediate, and located." This is the professional answer, and it is not optional.

**AddressSanitizer (ASan)** — `-fsanitize=address`. Catches memory-safety errors. Two mechanisms:
- **Redzones**: every allocation is padded with poisoned bytes on both sides, so a small overflow lands in a redzone rather than in the neighbouring object.
- **Shadow memory**: a 1/8th-scale side table where each byte describes the addressability of 8 bytes of real memory. Every load and store is instrumented to check the shadow byte first.
- **Quarantine**: freed memory is not returned to the allocator immediately, so a use-after-free hits poisoned memory rather than a recycled object.

Cost: ~2x slowdown, ~3x memory. Cheap enough to run on your whole test suite. `-fsanitize=address,undefined` combines ASan and UBSan, which is the default posture for a debug/CI build.

**UndefinedBehaviorSanitizer (UBSan)** — `-fsanitize=undefined`. A family of small, cheap checks for the UB that isn't memory-safety: signed overflow, shifts past the bit width, misaligned access, null dereference through a reference, invalid enum/bool values, invalid downcasts (with `-fsanitize=vptr`). Overhead is small — often under 20%, sometimes negligible. Add `-fno-sanitize-recover=all` so it aborts rather than printing and continuing. There is almost no reason not to run UBSan.

**ThreadSanitizer (TSan)** — `-fsanitize=thread`. L07's tool. Maintains vector clocks per thread and detects the *absence of a happens-before edge* between conflicting accesses. Also finds lock-order inversions. Cost: ~5–15x slowdown and ~5–10x memory. Requires the race to actually execute, and generally requires all code compiled with `-fsanitize=thread` to avoid false results.

**MemorySanitizer (MSan)** — `-fsanitize=memory`, Clang only. Catches reads of uninitialized memory — the one thing ASan does not do. It is enormously useful in principle and blocked in practice by one requirement: **every dependency must be instrumented**, including libstdc++/libc++. One uninstrumented library and you get false positives. In practice this means building your entire dependency tree with MSan, which most projects will not do. Know it exists; know why you probably aren't running it.

**Valgrind (memcheck)** — not a sanitizer. It runs your unmodified binary under a dynamic binary translator, so it needs no recompilation and catches errors in libraries you cannot rebuild. It also catches uninitialized reads (MSan's specialty) without instrumentation. The price is 10–50x slowdown, and it misses stack and global overflows that ASan catches easily, because it only knows about heap allocations.

### The sanitizer comparison table

| | **ASan** | **UBSan** | **TSan** | **MSan** | **Valgrind** |
|---|---|---|---|---|---|
| **Catches** | Heap/stack/global overflow, use-after-free, use-after-return, use-after-scope, double-free, leaks (`detect_leaks=1`) | Signed overflow, bad shifts, misalignment, null deref via reference, invalid enum/bool, invalid downcast (`vptr`) | Data races, lock-order inversions | Reads of uninitialized memory | Heap overflow, use-after-free, uninitialized reads, leaks |
| **Overhead** | ~2x CPU, ~3x RAM | ~1.0–1.2x | ~5–15x CPU, ~5–10x RAM | ~3x | ~10–50x |
| **Needs recompile** | Yes | Yes | Yes (all code) | Yes (**all deps**) | **No** |
| **Cannot catch** | Uninitialized reads; races; logic errors; anything on an unexecuted path | Memory-safety errors; races | Races on unexecuted paths; false sharing (not a race); anything single-threaded | Anything but uninitialized reads; needs full instrumentation or it lies | Stack and global overflows; races (memcheck) |
| **Combines with** | UBSan ✔ | ASan ✔, TSan ✔, MSan ✔ | UBSan ✔ | UBSan ✔ | — |
| **Mutually exclusive with** | **TSan, MSan** | — | **ASan, MSan** | **ASan, TSan** | — |
| **Compilers** | GCC, Clang, MSVC (`/fsanitize=address`) | GCC, Clang | GCC, Clang | **Clang only** | Linux/macOS, any binary |

**ASan, TSan, and MSan are mutually exclusive.** All three rewrite memory accesses and maintain incompatible shadow-memory schemes; the compiler will reject the combination outright. UBSan is compatible with each of them because its checks are local and shadow-free. So the practical CI matrix is two or three binaries:

```
-fsanitize=address,undefined   # the workhorse. Run this on the whole test suite.
-fsanitize=thread,undefined    # a second binary, for anything concurrent.
```

### The honest caveat, stated plainly

**Sanitizers are dynamic tools. They find bugs only on the code paths you actually execute.** They are not static analysis and they are not proof. An ASan build that passes your test suite tells you: "on the paths these tests exercised, with these inputs, no memory-safety error occurred." It says nothing whatsoever about the branch your tests never took.

This is why sanitizers pair with **fuzzing** (libFuzzer, AFL++) — a fuzzer's job is to manufacture the paths, and the sanitizer's job is to notice when one of them is wrong. ASan + libFuzzer is a genuinely powerful combination, and ASan alone on a thin test suite is a comfort blanket. Be precise about which one you have.

Never claim a codebase is memory-safe because it is sanitizer-clean. Claim that the exercised paths are clean, and know your coverage.

### The rest of the toolchain

**Warnings, as errors.** `-Wall -Wextra -Wpedantic -Werror`. `-Wall` is not "all warnings" (a historical misnomer); `-Wextra` adds a second tranche. Worth adding: `-Wshadow`, `-Wconversion` (noisy but catches real narrowing bugs), `-Wnull-dereference`, `-Wold-style-cast`. Turning warnings into errors is the cheapest correctness win in C++ and the one most often skipped because the initial cleanup hurts. Do it on day one of a project; do it file-by-file on an existing one.

**clang-tidy and the C++ Core Guidelines.** clang-tidy is a static analyzer with a large check library. The `cppcoreguidelines-*` and `bugprone-*` sets encode the Core Guidelines (Stroustrup and Sutter's rule set) — things like `bugprone-use-after-move`, `cppcoreguidelines-owning-memory`, `bugprone-dangling-handle` (the `string_view`-into-a-temporary trap from L05). Being static, it catches things on paths you never run — the complement to sanitizers. Wire it to `compile_commands.json` (L09) and run it in CI.

**Debugging with actual intent.** Breakpoints are the shallow end.
- **Watchpoints** — `watch g_counter` in GDB breaks when a *value changes*, not when a line runs. This is the correct tool for "something is corrupting this field and I don't know who." It is the single highest-leverage debugger feature most people never learn.
- **`rr`** (Mozilla) — records an execution and replays it deterministically, *backwards*. `reverse-continue` from the crash to the corruption. For a heisenbug you can reproduce once in a hundred runs, `rr` turns a week into an afternoon. Linux/x86 only.
- **Core dumps** — `ulimit -c unlimited`, then `gdb ./prog core`. Production crashes are the ones that matter, and they do not come with a debugger attached.
- **`-g` in release builds.** Debug info does not slow anything down; it only makes the binary bigger. Build `-O2 -g` and strip separately if size matters. A release crash without symbols is a wasted incident.

### C++26: the ground is moving

Two changes worth knowing, both verified against current sources:

**Standard library hardening.** C++26 turns a set of preconditions in the standard library into runtime-checked contract violations — `vector::operator[]` out of range, dereferencing `end()`, `optional::operator*` on an empty optional, and similar. Note the deliberate scoping: the paper is explicit that it covers *memory-safety preconditions only*, and that checking all preconditions is an explicit non-goal. The evidence behind it is the strongest data point in the modern C++ safety argument: Google deployed hardened libc++ across hundreds of millions of lines of production C++ and measured an average **~0.30% performance overhead** — while the checks surfaced **over 1,000 bugs**, including security-critical ones, and a reported **~30% reduction in baseline segfault rates**. That is the number to keep in your pocket: the historical objection to bounds checking was cost, and at scale the cost measured at one third of one percent. You do not have to wait for C++26 — libc++ ships hardening modes today (`_LIBCPP_HARDENING_MODE`), and libstdc++ has `_GLIBCXX_ASSERTIONS`. Turn them on.

**Erroneous behavior for uninitialized reads (P2795).** C++26 introduces a new behavior category sitting between "defined" and "undefined." Reading an uninitialized variable of automatic storage duration is no longer UB; it is **erroneous behavior**. The variable gets an implementation-specified value, reading it is a diagnosable error the implementation is encouraged to report — but crucially, **the optimizer may no longer reason from it**. Your program stays well-defined. GCC implements this by effectively enabling `-ftrivial-auto-var-init=zero` under `-std=c++26`. There is an opt-out attribute, `[[indeterminate]]`, for the cases where you genuinely want uninitialized storage (a large buffer you're about to `read()` into) — and a variable so marked, read uninitialized, is UB again.

Why this matters more than it looks: it is the first time the committee has removed an entire UB category from the language rather than adding a tool to detect it. Combined with hardening, contracts (`[pre:]`, `[post:]`, `contract_assert`), and the safety pressure from Rust and from government memory-safety guidance, the direction is unmistakable: the axiom "the program has defined behavior" is slowly being *earned* rather than merely assumed. C++26 was declared technically complete by WG21 in March 2026 and is in ISO ballot. Compiler support, as always, lags unevenly — check your compiler's status page rather than trusting this paragraph.

### Common misconceptions

- *"UB means the program crashes."* No. Crashing is the *best* outcome and the rarest. The common outcome is silently wrong code.
- *"It's UB but it works on my compiler, so it's fine."* It works on your compiler *today*, at this optimization level, with this surrounding code. Every one of those is a variable.
- *"Signed and unsigned overflow both wrap."* Unsigned wraps and is defined. Signed is UB. This asymmetry exists specifically to let the optimizer assume it away.
- *"A segfault means a null pointer."* It means you touched a page the MMU objected to. UB causes segfaults at addresses unrelated to the bug, frequently.
- *"Sanitizers prove my code is safe."* They report on executed paths only. Coverage is the whole question.
- *"The compiler is being malicious."* It is not. It made a valid deduction from an axiom the language granted it. Treating it as adversarial obscures the mechanism.
- *"Debug/release divergence means a compiler bug."* Almost never. It means UB. Assume UB until you have reduced it to a ten-line reproducer and read the assembly.

---

## The workflow (copy this)

1. **Turn the tools on before you write the code, not after a bug.** A new project's very first commit should have `-Wall -Wextra -Wpedantic -Werror` and a sanitizer preset. Retrofitting is an order of magnitude more work.

2. **Make the sanitizer build the default local build.**
   ```
   g++ -std=c++20 -O1 -g -fno-omit-frame-pointer \
       -fsanitize=address,undefined -fno-sanitize-recover=all \
       prog.cpp -o prog_asan
   ```
   `-O1` because ASan reports are clearer with some inlining but not aggressive optimization. `-fno-omit-frame-pointer` for readable stacks. `-fno-sanitize-recover=all` so UBSan aborts instead of printing and carrying on.

3. **Build a second binary for concurrency.** `-fsanitize=thread,undefined`. It cannot be the same binary; ASan and TSan are mutually exclusive.

4. **Run both in CI, on the full test suite.** ASan's ~2x is affordable. TSan's ~5–15x may need a subset — pick the concurrent tests deliberately rather than dropping TSan.

5. **When debug and release disagree, stop and assume UB.** Do not "fix" it by changing optimization level, adding a `volatile`, or moving a variable. Those make the symptom move, which is worse than the symptom. Reduce it to a minimal reproducer, run the sanitizers, read the assembly if you must.

6. **Read the sanitizer report top to bottom, especially the bottom.** The error type and the faulting access are the top. The **allocation site** and (for use-after-free) the **free site** are further down, and they are where the actual bug usually lives. The faulting access is only where the bug became visible.

7. **Reach for a watchpoint before a breakpoint** when a value is wrong and you don't know who wrote it. `watch obj.field` in GDB. If you can reproduce it only rarely, reach for `rr` and reverse-continue.

8. **Add static analysis for the paths you never run.** clang-tidy with `bugprone-*` and `cppcoreguidelines-*`, in CI, against `compile_commands.json`.

9. **Turn on library hardening today.** `-D_GLIBCXX_ASSERTIONS` (libstdc++) or `-D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_FAST` (libc++). Google measured 0.3%. Your service will not notice.

---

## Produce the artifact

One file, two bugs. The first is a heap out-of-bounds read — the lesson handle. The second is a signed-overflow check that demonstrates `-O0`/`-O2` divergence *reliably*, because — and this is itself part of the lesson — the out-of-bounds read's divergence is **not** guaranteed on your machine, and that unreliability is exactly why you cannot test for UB.

```cpp
// ub.cpp — undefined behavior you can watch change under -O2.
//
//   g++ -std=c++20 -O0 -g ub.cpp -o ub_O0     && ./ub_O0
//   g++ -std=c++20 -O2 -g ub.cpp -o ub_O2     && ./ub_O2
//   g++ -std=c++20 -O1 -g -fno-omit-frame-pointer \
//       -fsanitize=address,undefined -fno-sanitize-recover=all \
//       ub.cpp -o ub_asan                     && ./ub_asan

#include <cstdio>
#include <cstdlib>
#include <climits>

// ---------------------------------------------------------------------------
// BUG 1: heap out-of-bounds read. The lesson handle.
//
// sum_all is documented to sum n elements. The loop condition is `<=`, so it
// reads data[n] -- one past the end of the allocation.
//
// Forming the address `data + n` (one-past-the-end) is LEGAL. Dereferencing
// it is UNDEFINED. That distinction is why this compiles without a warning
// and why -Warray-bounds cannot see it: n is a runtime value, so there is
// nothing for the compiler to notice at this site.
// ---------------------------------------------------------------------------
int sum_all(const int* data, int n) {
    int total = 0;
    for (int i = 0; i <= n; ++i) {   // BUG: should be i < n
        total += data[i];            // at i == n: heap-buffer-overflow READ
    }
    return total;
}

// ---------------------------------------------------------------------------
// BUG 2: signed integer overflow, used as an overflow check.
//
// This is the reliable -O0 vs -O2 divergence, and a self-defeating idiom:
// the only way this returns true is via signed overflow, which is UB, which
// the compiler is entitled to assume never happens. So at -O2 it proves
// x + 100 > x unconditionally and folds the whole function to `return false`.
//
// The check that detects overflow is deleted BECAUSE it detects overflow.
// (Unsigned overflow would be fine here -- unsigned arithmetic wraps and is
// fully defined. The asymmetry is deliberate: it exists so the optimizer can
// assume signed arithmetic never wraps.)
// ---------------------------------------------------------------------------
bool will_overflow(int x) {
    return x + 100 < x;   // UB when x > INT_MAX - 100
}

int main() {
    // ---- Bug 1 ----
    const int n = 8;
    int* data = new int[n];
    for (int i = 0; i < n; ++i) {
        data[i] = i + 1;                    // 1..8 -> the correct sum is 36
    }

    const int s = sum_all(data, n);
    std::printf("sum_all      = %d   (expected 36)\n", s);

    delete[] data;

    // ---- Bug 2 ----
    const int big = INT_MAX - 50;           // x + 100 overflows for this x
    std::printf("will_overflow(INT_MAX-50) = %s\n",
                will_overflow(big) ? "true" : "false");

    return EXIT_SUCCESS;
}
```

### Step-by-step trace

**`./ub_O0`** typically prints:

```
sum_all      = 36   (expected 36)
will_overflow(INT_MAX-50) = true
```

Bug 1 "works." `new int[8]` requests 32 bytes; glibc's allocator rounds the chunk up, so `data[8]` lands in allocator slack that happens to be zeroed. Adding 0 to the total changes nothing. The test passes. Ship it.

Bug 2 returns `true`: at `-O0` the compiler emits an actual `add` and an actual `cmp`, the hardware wraps to a negative number, and the comparison is true.

**`./ub_O2`** typically prints:

```
sum_all      = 36   (expected 36)
will_overflow(INT_MAX-50) = false
```

Bug 2 has now flipped, deterministically and permanently. Confirm it directly:

```
g++ -std=c++20 -O2 -S -o - ub.cpp | grep -A3 '_Z13will_overflowi'
```

The function body is `xor eax, eax; ret` — it returns false with no arithmetic and no comparison at all. Your overflow check is not slow or subtly wrong. It has been **deleted**, because it was only reachable via UB.

Bug 1 probably still prints 36. **This is the most important sentence in the lesson:** the out-of-bounds read did not visibly change, so nothing told you it was there, and whether it ever misbehaves depends on the allocator's rounding, the surrounding allocations, the optimizer's decision to vectorize the loop, and your libc version. Change any of those — add a field to a struct, upgrade the compiler, allocate something else nearby, ship to a different distro — and `data[8]` lands somewhere with a nonzero byte in it, and you get a wrong answer or a segfault, in code you did not touch, in a release you did not think was risky.

You cannot test for this. Bug 2 announced itself the moment you looked. Bug 1 sat there quietly and will surface on a Tuesday in eighteen months. That asymmetry is why the answer to UB is instrumentation, not vigilance.

**`./ub_asan`** — and now the bug is not a matter of luck:

```
=================================================================
==51204==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000030
              at pc 0x55b39a2c31d1 bp 0x7ffd3c8a5f10 sp 0x7ffd3c8a5f00
READ of size 4 at 0x602000000030 thread T0
    #0 0x55b39a2c31d0 in sum_all(int const*, int) ub.cpp:21
    #1 0x55b39a2c32f4 in main ub.cpp:57
    #2 0x7f2c4a029d8f in __libc_start_call_main (libc.so.6+0x29d8f)
    #3 0x55b39a2c30b4 in _start (ub_asan+0x20b4)

0x602000000030 is located 0 bytes after 32-byte region [0x602000000010,0x602000000030)
allocated by thread T0 here:
    #0 0x7f2c4a4b6357 in operator new[](unsigned long) (libasan.so.8+0xb6357)
    #1 0x55b39a2c3268 in main ub.cpp:52
    #2 0x7f2c4a029d8f in __libc_start_call_main (libc.so.6+0x29d8f)

SUMMARY: AddressSanitizer: heap-buffer-overflow ub.cpp:21 in sum_all(int const*, int)
Shadow bytes around the buggy address:
  0x0c047fff7fb0: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0c047fff7fc0: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0c047fff7fd0: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0c047fff7fe0: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x0c047fff7ff0: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
=>0x0c047fff8000: fa fa 00 00 00 00[fa]fa fa fa fa fa fa fa fa fa
  0x0c047fff8010: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
Shadow byte legend (one shadow byte represents 8 application bytes):
  Addressable:           00
  Heap left redzone:       fa
  Freed heap region:       fd
==51204==ABORTING
```

Read it in five moves, in this order:

1. **The error type** — `heap-buffer-overflow`. Not a generic segfault. ASan names the category: heap overflow, stack-buffer-overflow, use-after-free (`heap-use-after-free`), use-after-return, double-free, and so on. The name alone narrows the search enormously.

2. **The access** — `READ of size 4 at 0x602000000030 thread T0`, with a stack trace ending at `ub.cpp:21`. That is `total += data[i];`. Size 4 = one `int`. A read, not a write. Thread T0 = the main thread.

3. **The relationship to a known object** — `is located 0 bytes after 32-byte region [0x602000000010,0x602000000030)`. This is the sentence that does the work. ASan knows exactly which allocation you missed and by how much: zero bytes past the end of a 32-byte block. 32 bytes = 8 `int`s = your `new int[8]`. "0 bytes after" is the signature of a classic off-by-one — `<=` where you meant `<`.

4. **The allocation site** — `allocated by thread T0 here: ... operator new[] ... main ub.cpp:52`. This is where the object was born, which is usually where you learn what the object *is*. On a `heap-use-after-free` there is a third stack here — the **free site**, `freed by thread T0 here` — and that triple (access / allocation / free) is nearly always enough to see the lifetime bug without a debugger. This is why you read to the bottom of the report.

5. **The shadow bytes** — the map. Each shadow byte describes 8 application bytes. `00` = fully addressable. `fa` = redzone (poisoned padding around allocations). `fd` = freed. Reading the marked line: `fa fa [00 00 00 00] [fa] fa fa ...` — four `00`s covering your 32 valid bytes, and the byte in brackets, `[fa]`, is the shadow byte you touched: a redzone. You read the padding. If that byte were `fd` you'd be reading freed memory, and the report would say `heap-use-after-free` instead.

Fix the `<=` to `<`, rebuild, and ASan is silent. Note what changed in the non-sanitized build: **nothing.** `./ub_O0` printed 36 before the fix and prints 36 after. The bug was invisible to every observation except the one instrumented for it — which is the entire argument for the instrumentation.

### The subtlest point: ASan found this only because the loop ran

`sum_all` was called, with `n == 8`, on this run. ASan is instrumentation, not analysis. It checked the shadow byte for an access that actually happened.

Put the same off-by-one inside `if (rare_condition) { ... }` and run a test suite that never satisfies `rare_condition`, and ASan reports nothing at all. It is not being lenient; it is being accurate about the only thing it measures, which is executed accesses.

So a green ASan run supports exactly one claim: *the memory accesses these tests performed were all in-bounds and in-lifetime.* It does not support "this code is memory-safe." The gap between those two statements is precisely your test coverage — and coverage in C++ is a *safety* metric, not just a quality metric, which is not true in C#.

This is why the pairing matters: fuzz the input space (libFuzzer, AFL++) so paths get generated rather than hand-written; run clang-tidy so the never-executed paths get *some* scrutiny; and turn on library hardening so the checks are in the shipping binary and not just the test one. Each covers a different part of what the others structurally cannot see. None of them, together, is a proof.

---

## Pitfalls

### 1. "Works in debug, crashes in release" treated as a compiler bug

**Symptom:** Tests pass at `-O0`. The release build segfaults, or returns a wrong value, or hangs. Someone proposes shipping `-O1`, or filing a GCC bug.

**What happens:** The program has UB. At `-O0` the compiler deduces almost nothing and the UB "does the naive thing." At `-O2` it reasons from your false premise and the deductions diverge from your intent. Compiler bugs are real and roughly two orders of magnitude rarer than this.

**Fix:** Treat the divergence as a UB diagnosis, not a mystery. Run `-fsanitize=address,undefined` first — it finds it most of the time. If not, bisect toward a minimal reproducer and read the `-O2` assembly. Never "fix" it by lowering the optimization level or sprinkling `volatile`: the UB is still there, you have only hidden the tell.

---

### 2. Assuming signed overflow wraps

**Symptom:** An overflow check never fires. A loop with a signed induction variable doesn't terminate. A bounds check compiled away.

**What happens:** You brought the C# reflex (both signed and unsigned wrap in an `unchecked` context) into C++, where *unsigned* wraps and is fully defined but *signed* overflow is UB. Any expression whose truth requires signed overflow is provably false to the compiler, so it folds the check to `false` and deletes it — the `will_overflow` bug in the artifact.

**Fix:** Never detect overflow by causing it. Check *before*: `if (x > INT_MAX - 100) { ... }`. Or use the builtins — `__builtin_add_overflow` (GCC/Clang) — or C++26's `<numeric>` checked arithmetic where available. Run UBSan; `-fsanitize=signed-integer-overflow` catches this class immediately and costs almost nothing.

---

### 3. Reading the sanitizer report only to the first stack trace

**Symptom:** You fix the line ASan pointed at, the report moves somewhere else, and you conclude ASan is noisy.

**What happens:** The first stack is the *faulting access* — where the bug became visible. For a `heap-use-after-free`, the actual bug is almost always in the relationship between the **allocation site** and the **free site**, both of which are printed further down. Fixing the access site is fixing the symptom; you've moved the corruption, not removed it.

**Fix:** Read every stack in the report, bottom included. For use-after-free specifically, the three stacks (access / allocated / freed) tell the whole lifetime story. The `is located N bytes after/inside a M-byte region` sentence tells you which object, and by how much — that alone often identifies the off-by-one without a debugger.

---

### 4. Trying to combine ASan and TSan

**Symptom:** `clang: error: invalid argument '-fsanitize=address' not allowed with '-fsanitize=thread'`. Or, if you force it through a build system, nonsense results.

**What happens:** ASan, TSan, and MSan each rewrite every memory access and maintain their own incompatible shadow-memory mapping. They cannot coexist in one binary, by construction.

**Fix:** Build separate binaries. `-fsanitize=address,undefined` is the workhorse for the full suite; `-fsanitize=thread,undefined` is a second binary for the concurrent tests. UBSan combines with either, because its checks are local and shadow-free. Budget for two CI jobs.

---

### 5. Treating a green sanitizer run as proof

**Symptom:** "ASan is clean, so we're memory-safe." Six months later a customer's input reaches a branch your tests never took, and it's a CVE.

**What happens:** Sanitizers are dynamic. They instrument accesses that execute. A bug on a path you never ran is a bug they never saw. This is not a weakness in the tool — it is the tool's definition.

**Fix:** Be precise in what you claim: "the exercised paths are clean." Then close the gap deliberately — fuzz with libFuzzer/AFL++ under ASan so the paths get generated rather than imagined; add clang-tidy for static coverage of unexecuted code; enable library hardening (`_GLIBCXX_ASSERTIONS` / `_LIBCPP_HARDENING_MODE`) so checks ship in the production binary at ~0.3% cost. Track coverage as a safety metric.

---

### 6. Dereferencing first and null-checking after

**Symptom:** A null check that is present in the source and absent from the binary. A crash at an address near zero in a function whose source visibly guards against null.

**What happens:** Time-travel optimization. The dereference proves the pointer non-null in any program with defined behavior, so the later check is dead code and gets deleted — including when the check runs *earlier* than the dereference in some paths. This is CVE-2009-1897 in the Linux kernel, verbatim.

**Fix:** Check before you dereference, always, in that order. Read `-O2 -S` output when a check seems to have no effect. Prefer references (`T&`) over pointers when null is not a legal input — a reference declares "cannot be null" in the signature, so the question does not arise. `-Wnull-dereference` catches some cases; UBSan's `-fsanitize=null` catches more at runtime.

---

### 7. `string_view` / `span` outliving what they view

**Symptom:** Correct-looking string data that is garbage, or subtly truncated, or occasionally correct. Works at `-O0`.

**What happens:** From L05: `std::string_view` and `std::span` are non-owning. `std::string_view sv = get_name() + "!";` views a temporary destroyed at the end of the full-expression. The bytes usually survive on the stack or in the freed-but-not-reused allocation for a while, so it reads correctly right up until it doesn't. This is a use-after-free wearing a modern-C++ hat, and it is the most common way a C# refugee writes one — because in C# a `string` reference keeps the object alive, and here it does not.

**Fix:** Never bind a view to a temporary. ASan's `-fsanitize=address` with `detect_stack_use_after_return=1` catches the stack cases; clang-tidy's `bugprone-dangling-handle` catches many statically. The design rule from the rubric: put ownership in the signature, and treat every `string_view`/`span` as borrowing from something whose lifetime you can name out loud.

---

### 8. Uninitialized locals "working" because they were zero

**Symptom:** `int count;` used before assignment. Works on every machine you own. Fails in production, or after an unrelated function is added above it.

**What happens:** The stack slot held whatever the previous call frame left there. If that was zero, your uninitialized read returned zero and looked correct. Add a function call, change a local's order, switch compilers, and the garbage changes. Through C++23 this is UB, so the compiler may also simply assume the variable has any value convenient for optimization — including different values at different reads of the same variable.

**Fix:** Always initialize: `int count = 0;` or `int count{};`. Enable `-Wuninitialized` / `-Wmaybe-uninitialized` (in `-Wall`, and worth `-Werror`-ing despite the false-positive rate). MSan catches it at runtime if you can instrument all deps; Valgrind catches it without recompiling if you can afford 10–50x. Under `-std=c++26` this becomes *erroneous behavior* rather than UB — a diagnosable error with an implementation-specified value, and no longer something the optimizer may reason from.

---

## Terms used

**undefined behavior (UB)**
Behavior for which the standard imposes *no requirements at all*. Operationally: a premise the optimizer is allowed to assume is false, and to derive conclusions from. Not "unpredictable output" — the program has no defined meaning.

**unspecified behavior**
The standard provides a set of allowed behaviors and does not say which you get; the implementation need not document or be consistent. Argument evaluation order is the classic example. Your program is still valid; you just cannot depend on the choice.

**implementation-defined behavior**
Unspecified behavior that the implementation must document and be consistent about. `sizeof(int)`, the signedness of `char`. Predictable per compiler+target, and portable if you check or `static_assert`.

**erroneous behavior**
C++26's new category (P2795), between defined and undefined. Reading an uninitialized automatic variable produces an implementation-specified value and is a diagnosable error — but the program remains well-defined and the optimizer may not reason from it. Opt out with `[[indeterminate]]`, which restores UB.

**time-travel optimization**
The consequence of UB propagating *backwards*: because the compiler reasons about a whole function before emitting code, a deduction made from UB on a later line can delete or transform earlier lines. The vanishing null check is the canonical case.

**strict aliasing**
The rule that objects of unrelated types are assumed never to refer to the same memory, which lets the compiler reorder loads and stores freely. Violating it (reading a `float` through an `int*`) is UB. Use `std::bit_cast` (C++20) or `memcpy`.

**shadow memory**
A side table maintained by ASan/MSan/TSan describing the state of application memory — for ASan, one byte per 8 application bytes, encoding addressability. Every instrumented access checks the shadow byte first. This is the mechanism behind ASan's ~2x cost and ~3x memory.

**redzone**
Poisoned padding ASan places on both sides of every allocation, so that a small overflow lands in unaddressable memory and is reported rather than silently hitting a neighbouring object.

**quarantine**
ASan's delay before returning freed memory to the allocator, so a use-after-free hits poisoned bytes instead of a recycled and plausibly-valid object.

**AddressSanitizer (ASan)**
`-fsanitize=address`. Catches heap/stack/global overflow, use-after-free, use-after-return/scope, double-free, and leaks. ~2x CPU, ~3x RAM. Mutually exclusive with TSan and MSan.

**UndefinedBehaviorSanitizer (UBSan)**
`-fsanitize=undefined`. A family of cheap local checks: signed overflow, bad shifts, misalignment, null deref via reference, invalid enum/bool, invalid downcast. Near-zero overhead. Combines with everything. Pair with `-fno-sanitize-recover=all`.

**ThreadSanitizer (TSan)**
`-fsanitize=thread`. Detects data races via per-thread vector clocks — it finds *missing happens-before edges*, not wrong values — plus lock-order inversions. ~5–15x CPU. Needs the race to execute.

**MemorySanitizer (MSan)**
`-fsanitize=memory`, Clang only. Catches reads of uninitialized memory. Requires *all* dependencies instrumented, including the standard library, which is the practical blocker on most projects.

**Valgrind (memcheck)**
A dynamic binary translator, not compiler instrumentation. Needs no recompilation and catches uninitialized reads and heap errors in libraries you cannot rebuild. 10–50x slowdown, and blind to stack and global overflows.

**watchpoint**
A debugger break on a *value changing* rather than a line executing (`watch x` in GDB). The correct tool for "something is corrupting this field and I don't know who," and the debugger feature most people never learn.

**rr**
Mozilla's record-and-replay debugger. Records an execution once, then replays it deterministically and lets you run *backwards* (`reverse-continue`). Turns a once-in-a-hundred heisenbug into a tractable afternoon. Linux/x86 only.

**standard library hardening**
Converting library preconditions (`vector::operator[]` bounds, dereferencing `end()`) into runtime-checked contract violations. Standardized in C++26, memory-safety preconditions only, and available today via `_GLIBCXX_ASSERTIONS` / `_LIBCPP_HARDENING_MODE`. Google measured ~0.30% overhead across production and found 1,000+ bugs.

---

## Going deeper

### Where this actually shows up

- **Google's libc++ hardening rollout** is the strongest empirical result in modern C++ safety: hundreds of millions of lines, ~0.30% average overhead, 1,000+ bugs surfaced, ~30% fewer baseline segfaults. It ended the "bounds checking is too expensive" argument with data.
- **Chromium and Firefox** both run ASan/TSan/MSan fleets continuously against fuzzers (ClusterFuzz, respectively OSS-Fuzz). The lesson embedded in their infrastructure: the sanitizer is half of the system; the fuzzer generating paths is the other half.
- **OSS-Fuzz** has found tens of thousands of bugs across open-source C/C++ by pairing libFuzzer with ASan/UBSan/MSan. If you ship a C++ library, this is a free service and there is no good reason not to be in it.
- **CVE-2009-1897** (Linux `tun_chr_poll`) is the null-check deletion, in production, exploitable. It is the reason "the compiler removed my check" is a security topic and not a curiosity.
- **The US CISA / NSA memory-safety guidance** and the resulting industry pressure are the political backdrop for C++26's hardening and profiles work. Whatever you think of the framing, it is why the committee is moving on UB now after thirty years of not.

### Things worth building next

1. **Read the assembly.** `g++ -O2 -S -o - ub.cpp` and find `will_overflow`. Seeing `xor eax, eax; ret` where you wrote a comparison is worth more than any paragraph here. Then do the same with the vanishing null check. Compiler Explorer (godbolt.org) makes this a ten-second loop.

2. **Turn Bug 1 into a use-after-free.** Move the `delete[] data;` above the `sum_all` call. Re-run under ASan and compare the reports: you now get `heap-use-after-free` and a *third* stack trace — the free site. Learn to read the access/allocation/free triple, because that is the report you will actually meet in production.

3. **Prove the coverage caveat to yourself.** Wrap the `sum_all` call in `if (argc > 5)`. Run `./ub_asan` with no arguments. Silence. The bug did not change; only the path did.

4. **Fuzz it.** Write a five-line libFuzzer harness that feeds `sum_all` a size and a buffer, build with `-fsanitize=address,fuzzer`, and watch it find the off-by-one in under a second. This is the shape of the real workflow.

5. **Turn hardening on in something you own.** Add `-D_GLIBCXX_ASSERTIONS` to a project and run its benchmarks before and after. You are re-running Google's experiment at small scale; the number will surprise you.

### Further reading

- [Chris Lattner, "What Every C Programmer Should Know About Undefined Behavior" (LLVM blog, 3 parts)](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html) — written by LLVM's author, explaining from the *optimizer's* side why UB exists and what it buys. The single best thing to read on this topic; it converts "the compiler is being hostile" into "the compiler is being logical," which is the mental shift that makes UB debuggable.
- [P2795R4: Erroneous behaviour for uninitialized reads](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2795r4.html) — the C++26 paper. Read it for the design discussion of *why* a third behavior category was needed rather than just defining the reads: it is a clear window into how the committee trades safety against performance.
- [P3471R1: Standard library hardening](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3471r1.html) — the C++26 hardening proposal, including the explicit non-goal of checking all preconditions. Worth reading for the scoping argument alone.
- [Retrofitting spatial safety to hundreds of millions of lines of C++ (Google Security Blog)](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html) — where the 0.3% / 1,000-bugs numbers come from, with the methodology. This is the citation to have at hand when someone claims checks are too expensive.
- [AddressSanitizer — Clang documentation](https://clang.llvm.org/docs/AddressSanitizer.html) — the flags that matter (`detect_leaks`, `detect_stack_use_after_return`, `ASAN_OPTIONS`), the suppression mechanism, and the explicit statement of what ASan does not catch. Read it once properly rather than copying flags from Stack Overflow.
- [ThreadSanitizer C++ manual](https://github.com/google/sanitizers/wiki/threadsanitizercppmanual) — L07's companion, and the clearest statement of why TSan must see all your code compiled with `-fsanitize=thread`.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Stroustrup and Sutter's rule set, and the source of clang-tidy's `cppcoreguidelines-*` checks. Do not read it front to back; read the Lifetime and Resource Management sections, which are exactly this lesson expressed as rules a machine can enforce.

### Bridge to L09

There is one UB category this lesson deliberately did not cover, because it is not in your code at all.

Take two translation units. Compile one with `-std=c++17` and the other with `-std=c++20`. Or `-DNDEBUG` in one and not the other. Or link a library built against libstdc++ into a binary built against libc++. Each translation unit now believes something different about the layout of `std::string`, the size of a `std::vector`, or which inline function definition is the real one. The linker does not complain — it cannot; it sees mangled names, and the names match. It picks one definition arbitrarily and staples the program together.

That is an **ODR violation**, and it is undefined behavior with the same character as everything in this lesson: silent, deferred, and weaponized. But no sanitizer will find it, because there is nothing wrong with any individual line — the bug lives in the *disagreement between builds*. ASan will report corruption at an address that makes no sense, in a function that is obviously correct, and you will lose a week. The rubric calls this out as the single most common cause of inexplicable production crashes in C++, and it is not an exaggeration.

L09 is the build: modern target-based CMake and usage requirements, what an ABI actually is, symbol visibility, dependency management, and why C++ builds are slow and what genuinely fixes it. It is the least glamorous lesson in the ladder and it prevents a category of bug that all the tooling in this one cannot see.

The mental leap from L08 to L09 is from *"I can find the UB in my code"* to *"I can prevent the UB that lives between my code and everyone else's."*
