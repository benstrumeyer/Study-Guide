# C++: Debugging at Staff Level

> Debugging C++ is not "find the wrong line." It is reasoning backward from a symptom through a language where the cause can be a thousand lines and several seconds removed, where the compiler may have deleted the evidence, and where the bug that crashed you today was written correctly and only became fatal when an unrelated change shifted the memory around it.

Most languages let you debug locally: the exception points at the line, the stack trace names the cause, the bug is where the symptom is. C++ severs that link. An out-of-bounds write corrupts a neighbor's memory and the crash happens later, elsewhere, in innocent code. A use-after-free reads a value that's still *plausible* because nothing has reused the slot yet. A data race produces the right answer until the scheduler interleaves differently under load. The distance between cause and symptom — in lines, in time, in threads — is the defining difficulty of the domain, and every technique below is a way to close that distance.

---

## How this layer fails — a taxonomy

C++'s characteristic bugs are not logic errors; they are *lifetime and memory* errors, and they cluster into a handful of shapes worth knowing by name because each has a distinct signature and a distinct tool.

- **Use-after-free / dangling reference.** You hold a pointer or reference to something whose lifetime has ended — a returned reference to a local, a `string_view` outliving its string, a pointer into a `vector` after a reallocating `push_back`. The read often *succeeds* with a stale-but-plausible value, which is what makes it insidious: the program works until the freed memory gets reused, then it doesn't. Every non-owning view from [the STL rung](./lessons/L05-the-stl-containers-iterators-algorithms.md) is a fresh way to write this.
- **Buffer overflow / out-of-bounds.** An index or pointer walks past the end of its storage and reads or writes a neighbor. There is no bounds check by default, so this is *silent* — the corruption lands on whatever happened to be adjacent, and the crash, if any, is displaced from the cause.
- **Uninitialized read.** You read a local you never wrote. Its value is whatever garbage was on the stack, which means the bug is *non-deterministic* and often changes between runs, between optimization levels, and between machines.
- **The ODR / ABI mismatch.** Two translation units compiled with different flags or standard versions disagree about a type's layout, link cleanly, and corrupt data across the boundary (see [build systems](./lessons/L09-build-systems-cmake-and-dependencies.md)). No crash at the mismatch — just wrong bytes, far downstream.
- **The data race.** Two threads touch the same memory with no happens-before edge between them (see [concurrency](./lessons/L07-concurrency-threads-atomics-ordering.md)). In C++ this is *undefined behavior*, not a lost update, so the failure can be a torn value, a vanished check, or a load hoisted out of a loop — far stranger than "stale read."
- **Iterator / reference invalidation.** You held a pointer, reference, or iterator into a container across a mutation that moved its storage. Now it points at freed or reused memory — a use-after-free wearing an iterator's clothes.
- **UB-driven miscompilation.** You wrote undefined behavior — signed overflow, a null deref before a null check, strict-aliasing violation — and the optimizer, entitled to assume UB never happens, *deleted your code* or transformed it into something that bears no resemblance to what you wrote (see [the UB rung](./lessons/L08-undefined-behavior-and-sanitizers.md)).

Notice what unites the list: in nearly every case the symptom is *displaced* from the cause. That displacement is the whole game.

---

## The triage sequence — the first fifteen minutes

Order matters here because each step either finds the bug or cheaply rules out an entire category, and the sequence is arranged cheapest-and-most-common first.

**First: reproduce it under a sanitizer.** Before you form a single hypothesis, rebuild the failing scenario with AddressSanitizer and UndefinedBehaviorSanitizer on and run it. This is first because it is *cheap* and because it directly inverts the domain's core difficulty — it turns a displaced, silent memory error into a loud, deterministic report that names the access site, the allocation, and the free. If ASan fires, your fifteen minutes are essentially over; the report *is* the diagnosis. You lead with this rather than the debugger because the debugger shows you *one run's state* while the sanitizer tells you *what rule you broke*, and for memory bugs the latter is what you actually need.

**Second: check what changed.** If the sanitizer is silent, ask what shifted. Not just "what code changed" but "what changed about the memory or the build" — a new field reordered a struct, a dependency bumped its `-std`, an allocation pattern moved. C++ bugs are notorious for being *latent*: the use-after-free was always there, and an unrelated change merely altered the memory layout enough to make the stale read finally land on something fatal. The bug you're chasing today was often introduced weeks ago and only *exposed* now, so "what exposed it" and "what caused it" are different questions.

**Third: characterize determinism.** Does it fail every time, or sometimes? This single bit routes the rest of the investigation. Deterministic → a memory or logic bug you can corner with ASan and a debugger. Intermittent → suspect a race (go to TSan), an uninitialized read (go to MSan or valgrind), or a timing/ordering dependency. You establish this early because reaching for a debugger on a nondeterministic bug wastes the fifteen minutes — attaching it changes the timing and hides the very thing you're hunting.

The *why* of this order: sanitizers are the highest-signal, lowest-cost instrument and they attack the domain's signature failures directly; "what changed" localizes in time before you localize in space; and determinism tells you which of your remaining tools can even see the bug. Only after these three do you open a debugger — and by then you usually know what you're looking for.

---

## Localizing the fault — cutting the search space in half

The universal debugging skill is bisection: halve the space of possible causes with each move. C++ gives you specific axes to bisect along.

- **Bisect in space with the sanitizer's shadow.** ASan doesn't just say "crash" — it hands you two addresses (the bad access and the memory it belongs to) and their allocation/free stacks. That collapses "somewhere in the program" to "this object, allocated here, freed here, touched there" in one shot. Start there before manual bisection; it's already done most of the halving for you.
- **Bisect in time with `git bisect`.** When a bug appeared and you don't know which commit exposed it, `git bisect` binary-searches your history: it's O(log n) commits to the culprit. The nuance for C++ is that bisect finds the commit that *exposed* the bug, which may not be the commit that *wrote* it — but knowing what tipped it over is usually enough to see the latent cause.
- **Bisect the optimization level.** "Works at `-O0`, fails at `-O2`" is not one fact, it's a bisection axis. Walk the optimization levels; the level where it breaks tells you which class of optimization is exploiting your UB, and often which UB. If it also fails at `-O0` once sanitizers are on, it's a straightforward memory bug, not a UB-miscompilation.
- **Bisect the build.** For an ODR/ABI mismatch, halve the *build configuration*: compile everything with one uniform flag set and see if the corruption vanishes. If it does, you've localized to a flag or standard-version disagreement between translation units, and you re-introduce differences until it returns.
- **Bisect concurrency by serializing.** Force the suspect section single-threaded (or under one global lock). If the bug disappears, it lived in the interleaving — a race — and TSan will name the two accesses. If it persists, it wasn't concurrency at all, and you've eliminated an entire category.
- **Shrink the input.** Minimize the failing input until removing any more makes the failure vanish. A one-line reproducer turns a mystery into something you can reason about exhaustively — and a fuzzer under a sanitizer will often find and shrink it for you.

---

## The hard bugs

**The heisenbug.** It vanishes the moment you look at it — a printf makes it disappear, the debugger never catches it, it only happens in release. This is the signature of UB or a race: the observation *perturbs the thing that triggered it* (timing, memory layout, register allocation). You do not corner a heisenbug by looking harder in the debugger, because looking is what hides it. You corner it by changing tools: run it under TSan (which detects the race's *possibility* regardless of whether it happened to fire this run) or ASan/UBSan (which detect the rule violation, not the crash). The staff move is to stop trying to *observe* the failure and start trying to *prove the violation* — a categorically different act.

**Use-after-free that "works."** The freed memory hasn't been reused yet, so the stale read returns a value that looks right, and the program limps along until an allocation elsewhere reclaims the slot and the value turns to garbage. The cause and the visible corruption can be thousands of operations apart. You corner it with ASan, whose "quarantine" holds freed memory poisoned for a while precisely so the use-after-free trips a trap *at the access* instead of surviving to mislead you later. The report's free-site stack usually points straight at the lifetime mistake.

**The ODR/ABI mismatch.** The one that "makes no sense": every file compiles, everything links, tests pass, and production corrupts a `std::string` because two translation units disagree on its layout. No tool fires at the mismatch because nothing is *wrong* within any single translation unit — the disagreement lives in the gap between them, which is exactly where sanitizers and debuggers have the least visibility. You corner it by suspecting it whenever corruption is layout-shaped and the code looks correct, then bisecting the build configuration until one uniform flag set makes it vanish. Prevention (one enforced toolchain) is dramatically cheaper than diagnosis here, which is why it's a setup item in [the tools guide](./tools.md).

**The race that only shows under load.** Correct on your laptop, wrong at production concurrency, because the interleaving that triggers it needs contention you can't reproduce at a two-thread scale. Do not try to reproduce the load — reproduce the *access pattern* under TSan, which reasons about happens-before edges rather than requiring the unlucky timing to actually occur. TSan will report the race from a run that produced the *right* answer, which is the entire point: it sees the latent defect, not just the manifested one.

**The corruption with no crash.** Silent wrong output, no segfault, tests occasionally red. This is the hardest because you have no crash address to anchor on — the out-of-bounds write landed on live data instead of unmapped memory, so the program keeps running with a poisoned value. You corner it by giving yourself a crash: run under ASan (which makes the out-of-bounds write itself trap) or set a hardware *watchpoint* on the corrupted location in the debugger and let the program run to the exact instruction that clobbers it. You're converting "wrong data, no anchor" into "trap at the write site," which is a bug you can actually fix.

---

## False trails

Some symptoms in C++ reliably point people at the wrong cause. Knowing them saves hours.

- **"It must be a compiler bug."** Almost never. "Works in debug, breaks in release" feels like the optimizer betrayed you, and it did — but because it acted on *your* undefined behavior, which it is entitled to assume never happens. The bug is in your code; the optimizer merely stopped hiding it. Suspect your UB long before you suspect GCC.
- **The crash location.** The line where it segfaults is where the *corrupted* memory got used, not where it got corrupted. Debugging the crash site directly leads you in circles through innocent code; the out-of-bounds write that caused it happened somewhere else entirely, earlier, and that's what ASan points at.
- **"The last commit broke it."** The commit `git bisect` fingers often only *exposed* a latent bug by shifting memory layout or allocation timing. Reverting it makes the symptom disappear and teaches you nothing, because the real defect — the dangling pointer, the missing initialization — is still there, waiting for the next layout change to re-expose it.
- **Blaming the third-party library.** When corruption appears at a library boundary, the instinct is that the library is buggy. Far more often *you* passed it a dangling view, a moved-from object, or a container you mutated out from under it — or you and the library were compiled with mismatched flags. Suspect the ABI boundary and your own lifetimes before the vendor's code.
- **The sanitizer's *first* report on a threaded program.** Under TSan, the first reported race is not necessarily the one causing your symptom; races cascade, and fixing an upstream one can change what's reported downstream. Read all of them before concluding.
- **"Adding a print fixed it."** It didn't fix anything — the print changed timing or stack layout enough to hide the UB. The bug is still there and more dangerous now because it's invisible. Treat a fix-by-observation as a *confirmation of UB*, not a resolution.

---

## When to stop debugging

Root-causing is a means, not an end. A staff engineer knows that when a bug is actively burning production, the first job is to make the burning stop, and the second — separate — job is to understand it. Confusing the two keeps the fire going while you satisfy your curiosity.

**Mitigate or roll back first when the bug is in production and hurting users.** If the failure is a memory-corruption crash or data corruption, every minute of live root-causing is a minute of continued damage, and C++ corruption bugs can take *hours* to fully understand. Roll back to the last known-good build, or disable the feature flag, or shed the load — stabilize, then investigate on your own clock. The tell that it's time to stop root-causing: you're more than a few iterations deep with no converging hypothesis while the incident is still live. Diminishing returns on understanding are not worth compounding returns on damage.

**Preserve the evidence while you stabilize.** This is the discipline that separates a rollback from a lost bug. Before you revert: capture a *core dump* of the crashed process (which is why you emit debug symbols in release builds — see [the tools guide](./tools.md)), save the exact build's binary and its `compile_commands.json` so you can reproduce the same layout later, snapshot the logs and the input that triggered it, and record the commit SHA and build flags. A core dump plus symbols lets you do the entire post-mortem *offline*, at leisure, without the pressure of live traffic — you get the stability of a rollback and the diagnosability of a live repro at the same time. The failure mode to avoid is rolling back so cleanly that the bug becomes unreproducible and sails right back into the next release.

**Then reproduce it off the critical path.** With the core dump and a pinned build, rebuild under sanitizers in a scratch environment and let the tooling do what it couldn't do under incident pressure. The bug that took hours to understand live takes minutes to understand once ASan is pointed at a faithful reproduction — and now no one is bleeding while you read the report.

---

## See also

- [Tools — the instrument panel](./tools.md) — the sanitizers, debugger, and profiler these moves depend on
- [Concepts ladder](./concepts.md) — the object, lifetime, and memory models the bugs violate
- [L08: undefined behavior and sanitizers](./lessons/L08-undefined-behavior-and-sanitizers.md) · [L07: concurrency, threads and atomics](./lessons/L07-concurrency-threads-atomics-ordering.md) · [L03: ownership, RAII and move semantics](./lessons/L03-ownership-raii-and-move-semantics.md)
- [debugging (general practice)](../debugging/_index.md) · [concurrency](../concurrency/_index.md) · [memory hierarchy and CPU caches](../memory-hierarchy-cpu-caches/_index.md)
