# L04 — The Stack, the Heap, and Where Your Variables Live

> **Every variable has an address, a landlord, and an eviction date**: understanding those three things turns mysterious crashes, leaks, and OOM errors into predictable, diagnosable events.

**Tier:** Novice  ·  **Lesson handle:** An annotated small program marking which values live on the stack vs heap, what happens to each at function return, and one realistic leak scenario and one stack overflow scenario described inline.

---

## Intuition

Picture two storage systems inside the same building — the building being one process's virtual address space (you mapped that territory in L03).

The first is a **stack of plates** in a diner. Every time a cook starts a new task, a plate goes on top; when the task finishes, the plate comes off the top. Strict last-in, first-out — you never pull a plate from the middle. The cook never thinks about cleanup: the moment the task ends, the plate is gone automatically. Fast and self-managing, but only because the discipline is absolute — you cannot keep a plate after the task that owns it ends, and you cannot stack more plates than the stack is tall.

The second is a **warehouse with numbered shelves**. You tell the manager how many shelves you need, she hands you a ticket, and the space is yours until you hand the ticket back — across many task completions, across the whole life of the process. But shelves are finite, and if you lose your ticket (drop the pointer) without handing it back, those shelves are locked forever. Nobody reclaims them. The warehouse is the heap: flexible, long-lived, but requiring conscious management — by you or by a garbage collector acting as an automatic ticket-returner.

The stack and the heap are not competing designs. They serve two fundamentally different kinds of lifetime:

- **Automatic lifetime**: the variable lives exactly as long as the function call that created it. Stack.
- **Managed lifetime**: the variable must outlive the function that allocated it, or its size is unknown at compile time, or it is intentionally shared across many call frames. Heap.

Everything else in this lesson follows from that one distinction.

---

## What's actually happening

### The regions inside the virtual address space

In L03 you learned that the kernel hands each process a private virtual address space, translated to physical RAM by the MMU one page at a time. That space is not a uniform blob — when your program loads, the OS and runtime carve it into regions with different rules:

**Text segment (code segment).** The compiled machine instructions. Read-only after loading — writing to it triggers a segmentation fault. Typically shared: ten copies of the same program map the same physical pages for text, a significant RAM saving. Calling a function jumps the CPU's instruction pointer into this region. It never grows or shrinks during execution.

**Data segment and BSS.** Global and static variables. The data segment holds those initialized with a non-zero value at compile time (baked into the executable binary); BSS (historical name, from "block started by symbol") holds zero-initialized or uninitialized globals, which the OS zero-fills lazily so they consume no disk space in the executable. Both are fixed in size once the program starts. A global counter, a static lookup table, a module-level string constant — those live here, not on the stack or heap.

**Heap.** Starting just above data/BSS (exact layout chosen by OS and linker), an expandable region for dynamic allocation, growing upward toward higher addresses. The runtime (libc's malloc, the JVM, the Go runtime, the Python interpreter) manages it. When it needs more raw memory it asks the kernel via the `brk` or `mmap` syscall (properly covered in L06), then sub-allocates that chunk into the individual objects your code requests. Your code calls `malloc` / `new` / `make` / builds an object; the actual kernel touch is rare and batched.

**Stack (per thread).** At the high end of the address space, growing downward. Every thread gets its own stack, allocated at thread creation. The stack pointer register (RSP on x86-64, SP on ARM) tracks the current top. As execution descends into function calls the stack pointer moves down; as calls return, it moves back up. Stack and heap grow toward each other; if they collide, you have a stack overflow or heap exhaustion, and the process cannot continue.

```mermaid
graph TD
    S["Stack — per thread, grows DOWN<br/>(high addresses)"] --- G["unmapped gap<br/>(stack and heap grow toward each other)"]
    G --- H["Heap — grows UP, managed by runtime allocator"]
    H --- B["BSS — zero-initialized globals"]
    B --- D["Data segment — initialized globals"]
    D --- T["Text segment — code, read-only<br/>(low addresses)"]
```

**One address space, five regions: code and globals are fixed, heap grows up, each thread's stack grows down.**

### The call stack: frames, locals, and the return address

Every function call needs a place to store:

- The **arguments** passed to the function
- The **local variables** declared inside it
- The **return address**: where execution jumps back to when the function finishes
- Saved values of CPU registers the function uses temporarily

All of that, for one call, is a **stack frame**. On call, a frame is pushed: the stack pointer moves down by the frame's size and those items are written into the newly claimed memory. On return, the stack pointer moves back up — the frame is "popped." That memory is not zeroed or freed in any OS sense; it is simply no longer in use, and the next call will overwrite it.

Concrete consequence: **local variables do not exist after the function that owns them returns.** The bytes are still physically there, but the stack pointer has moved past them and the next call will overwrite them. A dangling pointer — a pointer to a local that you stashed somewhere and read after the function returned — reads whatever garbage the next call wrote there. This is one of the most common sources of undefined behavior in C and C++. Languages with ownership systems (Rust) or value semantics prevent it at compile time; in C/C++ nothing stops you.

> **Common misconception:** popping a frame erases its memory. It doesn't — only the stack pointer moves. The old bytes linger until overwritten, which is why dangling-pointer code often "works" in testing and then breaks when a different call path lands on the same memory.

Trace a concrete sequence: `main` calls `process`, which calls `parse`. While `parse` executes, the stack (bottom/high-address to top/low-address) looks like:

```
[ main's frame:    argc, argv, local vars of main, return address to OS ]
[ process's frame: its arguments, its local vars, return address into main ]
[ parse's frame:   its arguments, its local vars, return address into process ]
  <-- stack pointer is here
```

When `parse` returns, its frame is popped, the stack pointer moves up to the end of `process`'s frame, and execution resumes at the saved return address. Every local `parse` declared is gone.

**Stack overflow.** The stack is a fixed-size region — commonly several megabytes per thread on Linux, varying by OS and runtime — and it does not expand on demand the way the heap does. Two things exhaust it:

1. **Deep or infinite recursion.** Each call adds a frame. Recursion that never reaches its base case keeps pushing frames until the stack pointer moves into memory the OS has not mapped for the stack — a segmentation fault, typically reported as a stack overflow. Even a correct recursive algorithm overflows if input depth exceeds what the stack holds.

2. **Large stack allocations.** A large local array lives inside the frame. In C, `char buffer[1048576]` puts one megabyte on the stack — fine once, but recursed or on a tiny stack it overflows immediately. The fix is to move large allocations to the heap.

The call stack is the runtime record of how you got here. A debugger's stack trace is exactly these frames read from memory, return addresses decoded back to function names.

### The heap: dynamic allocation, manual free, and garbage collection

The heap exists for data whose lifetime does not follow call boundaries, whose size is unknown until runtime, or that is shared across many parts of a program.

**Manual allocation and deallocation (C/C++ model).** `malloc(n)` (or `new` in C++) returns a pointer to `n` bytes of heap memory, yours until you call `free(ptr)` (or `delete`). The allocator maintains bookkeeping — typically a free list of available blocks and header metadata before each allocation — to track what is in use. On free, it marks the block available and may merge it with adjacent free blocks (coalescing) to reduce fragmentation.

**Fragmentation.** After many allocations and frees of varying sizes, small free blocks end up scattered among live allocations: total free space may suffice for a new large allocation, but no single contiguous block is big enough. In long-running servers this causes apparent memory growth even when every allocation is eventually freed, because the runtime expanded the heap to satisfy requests that could not fit in existing free space. Worth knowing, but rarely the first thing you diagnose — look for actual leaks first.

**Garbage collection.** Many languages (Java, Go, Python, JavaScript, C#, Ruby) manage heap lifetimes automatically. The GC periodically traces live references from known roots (globals, stack frames, CPU registers) and reclaims any heap object it cannot reach. This eliminates use-after-free, double-free, and forgetting to free. It does not eliminate all memory issues:

- **Retained reference leaks.** A reference you keep but no longer need — in a cache, a list, an event listener, a closure — keeps the object reachable, so the GC can never collect it. Idiomatic GC-land leaks: a cache that grows without bound, a listener list that never shrinks, a closure capturing a large object past its useful life. Real leaks, GC running or not.
- **GC pauses.** Tracing and compacting a large heap takes time; latency-sensitive applications tune GC carefully. Deeper than this rung requires, but know the GC is not free.

> **Common misconception:** "garbage-collected" means "cannot leak." The GC only frees what is *unreachable*. Anything you still hold a reference to — however forgotten — is reachable and lives forever.

The manual-to-automatic spectrum runs roughly: C/C++ (fully manual) → Rust (ownership/borrow checker enforces lifetimes at compile time, no runtime GC) → Go (GC, but escape analysis keeps many values on the stack) → Java/C# (full generational GC) → Python/Ruby (reference counting plus a cycle collector). Every point has tradeoffs; none removes the need to understand heap lifetime.

### The kernel connection: where memory actually comes from

The architectural fact that surprises many developers: calling `malloc`, or constructing an object in Java, almost never makes a syscall. The runtime obtained a large chunk of address space from the kernel at startup (asking for more when low) and sub-allocates it entirely in user space. The free lists, allocation headers, and GC metadata all run in your process without crossing the kernel boundary.

The syscalls involved are `brk` (adjusts the top of the heap segment) and `mmap` (maps a new anonymous region). Both are heavyweight relative to a `malloc` call, so the allocator amortizes them by requesting memory in large increments (pages are typically 4 KB; the allocator might grab megabytes at once) and serving small allocations from its internal pool. You will study syscalls properly in L06; for now: malloc is fast because the kernel is largely not involved in each call.

This is also why the RSS reading from L03 can stay high after you free objects. Freed memory usually stays in the allocator's pool — still mapped — because you are likely to allocate again soon, and returning pages to the OS costs another syscall. The OS sees a large RSS; the application sees that memory as available in the free pool. This is normal, not a leak. A true leak is memory that can *never* be reclaimed: pointer lost without freeing (manual), or a live reference retained forever (GC).

### The spectrum: where does a variable actually end up?

The clean model — stack for locals, heap for dynamic allocation — is accurate but incomplete. Real runtimes decide more finely:

**Value-on-stack.** A local integer, float, boolean, or small struct with compile-time-known size whose address never escapes the function lives in a register or the stack frame. Costs nothing to allocate, nothing to free. The fastest possible storage.

**Heap with a stack pointer.** A dynamically allocated object lives on the heap; the local variable is a pointer to it, living on the stack. When the function returns, the pointer is gone but the heap object lives on — exactly what you want when passing ownership, building a data structure, or returning the object to a caller.

**Escape analysis.** Some compilers and runtimes (Go is a prominent example) determine whether a pointer to a local value escapes the function (returned, stored in a global, passed to another goroutine, etc.). If it never escapes, what looks like a heap allocation can be placed on the stack; if it escapes, it is promoted to the heap automatically. You do not control this directly, but it explains surprising profiler allocation patterns.

```mermaid
flowchart TD
    Q1{"Size known at<br/>compile time?"} -->|no| HEAP["Heap"]
    Q1 -->|yes| Q2{"Global or static?"}
    Q2 -->|yes| DATA["Data / BSS segment"]
    Q2 -->|no| Q3{"Must it outlive the call,<br/>or does its address escape?"}
    Q3 -->|yes| HEAP
    Q3 -->|no| STACK["Stack frame (or register)"]
```

**The decision rule: lifetime first — data that outlives the call frame needs the heap; call-scoped, fixed-size data belongs on the stack.**

Per-language details vary considerably. The portable insight: think about lifetime first. Outlives the current call frame → heap (or other persistent storage). Lives and dies within the call → stack or register.

---

## The workflow (copy this)

Use this five-step process when debugging a memory issue or onboarding to an unfamiliar codebase's allocation patterns.

**Step 1: Identify the language and its memory model.**
Manual (C/C++)? Ownership-checked (Rust)? Garbage-collected (Java, Go, Python, JS)? This determines the possible failure modes. Manual = use-after-free, double-free, explicit leak. GC = retained-reference leak, GC pause pressure. All = stack overflow, fragmentation.

**Step 2: Find every local variable in the function you are examining.**
For each: Is its size known at compile time? Does a pointer to it escape (returned, stored somewhere, passed to a goroutine/thread)? Fixed size and nothing escapes → almost certainly stack. Escapes, or explicitly heap-allocated (`malloc`, `new`, `make`, constructor) → heap.

**Step 3: Trace one call/return cycle manually.**
Pick a function, name its caller. Walk through: frame pushed on call (what goes in it?), function executes, frame popped on return. Which locals are valid after return? If any code holds a reference to a stack local after the return, mark it as a dangling pointer bug.

**Step 4: Identify every heap allocation.**
Look for `malloc`/`new`/`make`/constructors. For each, trace the pointer: returned to a caller who owns it? Stored in a data structure? Passed to a thread? Is there a matching `free`/`delete`/`close`/`dispose`? In a GC language: does any long-lived container (list, map, cache, set) keep a reference?

**Step 5: Describe the leak scenario, if any.**
A leak has a simple shape: something allocates, nothing ever deallocates or drops the last reference, and the allocations repeat (per loop, per request, per event). Write it out explicitly: "On each incoming HTTP request, a `Context` object is allocated and added to `activeRequests`. `activeRequests` is never pruned. After N requests, RSS is N times the object size and grows forever." That sentence is your leak report.

---

## Produce the artifact

Copy this template into the file or code review you are annotating. One row per significant variable (or allocation site). The goal is a concrete, scannable record of every storage decision.

```
MEMORY ANNOTATION — [function or file name]
==============================================

Variable / Allocation    | Region  | Lifetime                   | Notes
-------------------------|---------|----------------------------|-----------------------------
argc, argv (C main)      | stack   | life of main()             | pointer into OS-provided data
local int counter        | stack   | life of enclosing function | gone at return
local char buf[256]      | stack   | life of enclosing function | watch size; overflow risk
malloc(n) result         | heap    | until free() is called     | own the pointer; free or leak
new Foo() (Java/C#)      | heap    | until GC collects          | hold no ref = collectable
static/global table      | data    | life of process            | always accessible; always RSS
string literal "hello"   | text    | life of process (read-only)| pointer into code segment
-----

CALL/RETURN TRACE
Function: _________________  Caller: _________________
  On call:   frame pushed; locals allocated in frame
  During:    [describe what heap allocations happen, if any]
  On return: frame popped; all locals GONE
  After:     [are any pointers to locals held elsewhere? if yes: DANGLING POINTER BUG]

-----

LEAK SCENARIO (if applicable)
  Trigger:     [what action causes an allocation — request, event, loop iteration]
  Allocation:  [what is allocated — object type / size estimate]
  Retention:   [what holds a reference, or what drops the pointer without freeing]
  Growth rate: [per request? per second? bounded or unbounded?]
  Observable:  [RSS grows, OOM killer fires, process crashes with "out of memory"]

OVERFLOW SCENARIO (if applicable)
  Trigger:     [what input or code path drives deep recursion or a large stack array]
  Depth:       [estimated frames before overflow, or size of stack array]
  Observable:  [segfault / stack overflow exception / SIGSEGV]
```

---

## Pitfalls

**Pitfall 1: Returning a pointer to a stack local.**
The tell: a function returns the address of a local (C: `return &local_var;`), or a reference to a local escapes into a longer-lived structure. The caller uses the pointer after return and reads garbage — or worse, reads the next call's data written into the same memory, producing subtly wrong results rather than a crash.
Fix: anything that must outlive the frame must be heap-allocated (or returned by copy). In C, return small structs by value, or have the caller pass in a buffer they own. Ownership-system languages refuse to compile escaping references to stack data.

**Pitfall 2: Assuming GC means no leaks.**
The tell: RSS climbs steadily over hours or days in a GC language; the app uses a cache, listener registry, or static collection that never shrinks. Heap profiling shows many objects of one type that should be long gone.
Fix: audit every long-lived container. Caches need eviction policies (LRU, TTL, max size). Listener lists need deregistration. Closures should not capture large objects they do not need. "The GC will handle it" is true only for objects with no live reference; if you hold the reference, the GC is powerless.

**Pitfall 3: Blaming the OS for high RSS after freeing.**
The tell: you free a large structure (clear a cache, drain a queue, finish a big batch) and RSS does not drop, so you assume a leak.
Fix: understand the two-layer model. Your allocator (`malloc`, JVM, Go runtime) holds freed memory in its own pool rather than returning pages to the OS — intentionally, since returning pages costs a syscall and you will likely allocate again. RSS reflects memory mapped into the process, not memory live in your data structures. Measure live heap objects with a heap profiler (Valgrind's massif, JVM heap dump, Go's `pprof`, Python's `tracemalloc`). RSS is a lagging indicator.

**Pitfall 4: Large stack allocations in recursive functions.**
The tell: a recursive parser or tree traversal allocates a significant work buffer as a local on each call. Fine on small inputs; crashes (SIGSEGV / stack overflow) on deep inputs, with the same function appearing dozens or hundreds of times in the trace.
Fix: move the buffer to the heap (allocate once outside the recursion, pass a pointer), or convert the recursion to an explicit heap-allocated stack so call depth stays shallow. Rule: if a function might recurse deeply, its frame should be small — mostly pointers, not arrays.

**Pitfall 5: Confusing stack overflow with heap exhaustion / OOM.**
The tell: the process crashes with a memory-looking error and the first instinct is "we ran out of RAM." But the signals differ. Stack overflow: a segfault with a recognizable repeating pattern in the stack trace. Heap OOM: the allocator cannot obtain more memory (`malloc` returning null, `new` throwing `OutOfMemoryError`), or the kernel's OOM killer terminates the process — logged distinctly in kernel messages.
Fix: read the error carefully. Same function hundreds of times in the trace = stack overflow. Failed allocation or sudden kernel-logged death = heap OOM. Different causes, fixes, and diagnostics.

**Pitfall 6: Forgetting that threads multiply stack usage.**
The tell: an app spawns many threads (thread-per-connection, large pool) and memory usage exceeds what its data structures warrant.
Fix: each thread gets its own stack, reserved as virtual address space at creation (whether physically backed or not). A thousand threads at default stack size can reserve gigabytes of virtual address space. Set a smaller stack size (`ulimit -s`, or platform thread-creation options) when threads are stack-light, or prefer event-loop architectures (covered in L09) for thousands of concurrent connections.

---

## Terms used

- **Address space**: the range of virtual memory addresses available to a process. Divided into segments with different purposes and permissions.
- **Text/code segment**: the read-only region of the address space containing the compiled machine instructions of the program.
- **Data segment (BSS)**: the region holding global and static variables. Initialized globals go in the data segment; zero-initialized or uninitialized globals go in BSS.
- **Heap**: the dynamically expandable region of the address space where long-lived or variable-size allocations are made. Grows upward. Managed by the runtime allocator.
- **Stack**: the region of the address space used for function call frames. Grows downward. Per-thread. Automatically managed by push-on-call / pop-on-return.
- **Stack frame**: the block of stack memory allocated for one function call, containing that function's arguments, local variables, return address, and saved registers.
- **Call stack**: the sequence of active stack frames at any point in execution, representing the chain of nested function calls currently in progress.
- **Stack overflow**: a crash that occurs when the stack pointer moves outside the mapped stack region, caused by excessively deep (or infinite) recursion or very large stack allocations.
- **Dynamic allocation**: requesting heap memory at runtime, when size or lifetime is not known at compile time. The allocator returns a pointer to the reserved block.
- **Garbage collection**: automatic reclamation of heap memory by a runtime that traces live references and frees unreachable objects. Eliminates manual free/delete.
- **Memory leak**: a situation in which heap memory is allocated and never reclaimed — either because the pointer is lost (manual allocation) or because a live reference is retained longer than necessary (GC language).
- **Fragmentation**: the condition where the heap has sufficient total free space but cannot satisfy a large allocation because free blocks are non-contiguous, scattered between live allocations.
- **Dangling pointer**: a pointer that refers to memory that has been freed (heap) or is no longer valid (stack frame after return). Reading through it produces undefined behavior.
- **Escape analysis**: a compiler/runtime optimization that determines whether a heap allocation is necessary by checking if the pointer to the data escapes the current function scope. If not, the data may be placed on the stack instead.
- **RSS (resident set size)**: the amount of physical RAM currently backing a process's virtual address space. Does not drop immediately after freeing because the allocator retains pages in its free pool.
- **VSZ (virtual size)**: the total virtual address space reserved by a process, including regions not yet backed by physical RAM.
- **mmap**: a syscall that maps a region of virtual address space, used by allocators to obtain large chunks of heap memory from the kernel.
- **brk**: a syscall that adjusts the end of the heap segment, another mechanism allocators use to grow the heap.
- **Page**: the unit of virtual memory management (typically 4 KB). The MMU translates virtual addresses to physical addresses one page at a time.
- **MMU**: the Memory Management Unit, a hardware component that performs virtual-to-physical address translation using the process's page table.
- **Segmentation fault (SIGSEGV)**: a crash triggered when a process accesses a virtual address it is not permitted to access — including stack overflow (accessing memory past the mapped stack), dereferencing a null pointer, or writing to a read-only region.

---

## Check yourself

1. A C function returns `&local_buf` where `local_buf` is a local array. The caller reads through the pointer and it works in tests but fails in production. Explain both behaviors.
2. Your Java service's RSS grows for days. The team says "impossible, Java has a GC." Name the two distinct explanations you would check, and how you would tell them apart.
3. Why does `malloc` almost never make a syscall, and which two syscalls does the allocator use when it does need more memory from the kernel?
4. A recursive tree traversal crashes with SIGSEGV on large trees but not small ones. What is happening, and name two fixes.
5. Where do each of these live: a global config table, a local `int`, the machine code of `main`, and an object returned from a constructor in a GC language?

<details><summary>Answers</summary>

1. Returning a stack-local address is a dangling pointer. After the function returns, the frame is popped but the bytes are not erased — so if no other call has reused that stack memory yet, reads "work." Any different call path that pushes a frame over the same memory overwrites it, and the pointer reads garbage. Undefined behavior either way.
2. (a) A retained-reference leak: a cache, listener list, or static collection holds references so the GC cannot collect — a heap profiler shows one object type accumulating. (b) Allocator retention: memory was freed to the runtime's pool but not returned to the OS — the heap profiler shows live objects flat while RSS stays high. Profile live objects; RSS alone cannot distinguish them.
3. The runtime allocator obtains large chunks of address space from the kernel up front and sub-allocates them entirely in user space, so individual allocations never cross the kernel boundary. When it needs more, it uses `brk` (extend the heap segment) or `mmap` (map a new anonymous region).
4. Stack overflow: each recursive call pushes a frame, and deep trees exceed the fixed stack size (especially if frames are large). Fixes: move large local buffers to the heap and pass pointers; or convert the recursion to iteration with an explicit heap-allocated stack. (Raising the stack limit is a third, blunter option.)
5. Global config table → data segment (or BSS if zero-initialized). Local `int` → stack frame or register. Machine code of `main` → text segment. Constructed object in a GC language → heap, live until unreachable.

</details>

---

## Going deeper

**Read:**
- The `valgrind --leak-check=full` tool (C/C++) instruments every malloc/free and reports unreachable allocations at process exit, along with the stack trace of the allocation site. Running your C program under Valgrind once is more instructive than reading about leaks for an hour.
- For GC languages, look at your runtime's heap profiler: `jmap`/VisualVM for JVM, `go tool pprof` with `heap` profile for Go, Python's `tracemalloc` module. Each shows live object counts by type — the clearest way to spot a retained-reference leak.
- The `ulimit -s` shell command shows the default stack size limit on your system. Experimenting with a small recursive C program and varying this limit makes the stack overflow pitfall concrete and unforgettable.

**Practice:**
- Take a short C program (or any language with explicit allocation). Annotate every variable using the template from "Produce the artifact." Then compile with a sanitizer (`-fsanitize=address` in GCC/Clang) and deliberately trigger a stack-local escape or a heap leak to see the sanitizer's report.
- In a GC language you use daily, find one cache or collection populated during request handling. Ask: is there a code path where entries accumulate without eviction? Trace what holds the reference.
- Run `top` or `htop` on a long-running process and watch RSS over time under a load test. Whether RSS grows proportionally to load, plateaus, or climbs indefinitely tells you a great deal before you open a profiler.

**Bridge to Rung 5:**
You have now mapped where data lives inside a process. But processes do not live in isolation — they read files, open network connections, receive input, write output. In L05 you will learn about **file descriptors**: small integers that name not just files but every I/O channel a process can touch. The heap and stack tell you where your data lives in memory; file descriptors tell you how your process connects to the world outside its address space. Just as forgetting to `free` leaks memory, forgetting to `close` leaks file descriptors — and the failure mode ("too many open files") is just as real and just as diagnosable once you know the model.

**Depends on:** L03 (virtual memory, address spaces, MMU, VSZ vs RSS) · L01 (processes, threads, why each thread has its own stack)

---

## TL;DR

| Question | Stack | Heap |
|---|---|---|
| Lifetime | Exactly the enclosing call | Until freed / unreachable |
| Managed by | Push/pop, automatic | Allocator (manual) or GC |
| Size | Fixed per thread (a few MB) | Expands via `brk`/`mmap` |
| Failure mode | Stack overflow (deep recursion, big local arrays) | Leak, fragmentation, OOM |

- Address space layout: text (code, read-only) → data/BSS (globals) → heap growing up → gap → per-thread stacks growing down.
- Popped frames are not erased — dangling pointers to stack locals read whatever the next call writes there.
- `malloc`/`new` almost never syscalls: the allocator sub-allocates big kernel-granted chunks in user space.
- GC eliminates use-after-free, not leaks — any retained reference (cache, listener, closure) keeps an object alive forever.
- High RSS after freeing is usually the allocator's free pool, not a leak; profile live objects, not RSS.
- Decision rule: outlives the call frame or unknown size → heap; call-scoped and fixed size → stack.
