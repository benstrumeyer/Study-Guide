# C++17/20 — Modern C++ for Backend Engineers

> From "I have never written a line of C++" to "I reason about lifetime, ownership, and undefined behavior the way the language actually works."

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: the compilation model and the linker](./lessons/L01-compilation-model-and-the-linker.md)
- [L02: value semantics, references and const-correctness](./lessons/L02-value-semantics-and-const-correctness.md)
- [L03: ownership, RAII and move semantics](./lessons/L03-ownership-raii-and-move-semantics.md)
- [L04: templates, auto and concepts](./lessons/L04-templates-auto-and-concepts.md)
- [L05: the STL — containers, iterators, algorithms](./lessons/L05-the-stl-containers-iterators-algorithms.md)
- [L06: memory — stack, heap, layout and cache](./lessons/L06-memory-layout-and-cache.md)
- [L07: concurrency — threads, atomics and memory ordering](./lessons/L07-concurrency-threads-atomics-ordering.md)
- [L08: undefined behavior, sanitizers and debugging](./lessons/L08-undefined-behavior-and-sanitizers.md)
- [L09: build systems, CMake and dependencies](./lessons/L09-build-systems-cmake-and-dependencies.md)
- [L10: production C++ — performance, profiling and architecture](./lessons/L10-production-cpp-performance-and-architecture.md)

---

## An honest note on what this guide is

This guide exists because a job application asked how many years you have shipped production software on Linux/Unix in Go and C++. The honest answer for C++ is zero, and this guide does not change that. It cannot. Reading ten lessons is not production experience, and no amount of study converts into years on a resume.

What this guide *can* do is make the zero honest rather than empty. There is a real difference between "I have never used C++" and "I have never shipped C++, but I understand its object model, I know why `std::vector<bool>` is a mistake, I can explain what a data race costs in a language with no GC, and I have built and debugged real programs with sanitizers on." The second is a truthful, defensible position that opens a conversation. The first closes it.

So: use this to build genuine understanding and to write real code. Do not use it to imply experience you do not have. If a form asks for years of production C++, the answer is zero. If an interviewer asks what you know about C++, that is where this guide pays off — and where overclaiming would destroy you inside of two questions, because C++ interviewers probe lifetime and UB precisely because those are the things you cannot fake.

## Why C++ is hard coming from C#/TypeScript

Your instincts are calibrated to managed runtimes. Nearly all of them are wrong here, and they are wrong in ways that compile cleanly:

- **You have never thought about lifetime, because the GC did.** In C++ the lifetime of every object is your responsibility, and using an object after its lifetime ends is not an exception — it is undefined behavior that often appears to work.
- **You think of variables as handles to objects.** In C++ a variable *is* the object. `A = B` copies the whole thing. This one inversion drives half the language.
- **You expect errors to be caught.** C++ has no bounds checking by default, no null checks, no use-after-free detection. The compiler will happily emit a program whose behavior the standard does not define at all.
- **You expect the compiler to see your whole program.** It does not. Each `.cpp` file is compiled in isolation with no knowledge of the others, and a separate program — the linker — staples the results together and produces the most confusing errors you will ever read.

The lessons are ordered so that each of these traps is dismantled before you can build a habit on top of it.
