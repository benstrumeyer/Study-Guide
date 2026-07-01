# L04 — The Stack, the Heap, and Where Your Variables Live

> **Every variable has an address, a landlord, and an eviction date**: understanding those three things turns mysterious crashes, leaks, and OOM errors into predictable, diagnosable events.

**Tier:** Novice  ·  **Lesson handle:** An annotated small program marking which values live on the stack vs heap, what happens to each at function return, and one realistic leak scenario and one stack overflow scenario described inline.

---

## Intuition

Picture two storage systems sitting side by side inside the same building — the building being one process's virtual address space (you mapped that territory in L03).

The first system is a **stack of plates** in a diner. Every time a cook starts a new task, a plate goes on top. When the task finishes, the plate comes off the top. There is a strict last-in, first-out discipline: you never pull a plate from the middle. The cook never has to think about cleanup — the moment the task ends, the plate is gone, automatically, by the very act of removing it. The stack of plates is fast and self-managing, but it only works because the discipline is absolute. You cannot keep a plate once the task that owns it ends, and you cannot own more plates than the stack is tall.

The second system is a **warehouse with numbered shelves**. You walk in, tell the warehouse manager how many shelves you need, she hands you a ticket with a shelf number, and that space is yours until you hand the ticket back. You can keep it as long as you like — across many task completions, across the whole life of the process. But the warehouse has a finite number of shelves, and if you lose your ticket (drop the pointer) without handing it back, those shelves are locked forever. Nobody reclaims them. The warehouse is the heap: flexible, long-lived, but requiring conscious management — either by you or by a garbage collector standing in as an automatic ticket-returner.

The stack and the heap are not competing designs. They are complementary tools for two fundamentally different kinds of lifetime:

- **Automatic lifetime**: the variable lives exactly as long as the function call that created it. Stack.
- **Managed lifetime**: the variable needs to outlive the function that allocated it, or its size is unknown at compile time, or you are intentionally sharing it across many call frames. Heap.

Everything else in this lesson follows from that one distinction.

---

## What's actually happening

### The regions inside the virtual address space

In L03 you learned that the kernel hands each process a private virtual address space — a range of addresses the process believes it owns, translated to physical RAM by the MMU one page at a time. That address space is not a uniform blob. When your program is loaded, the OS and runtime carve it into distinct regions with different rules:

**Text segment (code segment).** The compiled machine instructions of your program live here. This region is read-only after loading; any attempt to write to it triggers a segmentation fault. It is also typically shared: if you launch ten copies of the same program, all ten map the same physical pages for the text segment — a significant RAM saving. When you call a function, the CPU's instruction pointer jumps into this region. The text segment does not grow or shrink during execution.

**Data segment and BSS.** Global variables and static variables live here. The data segment holds those that are initialized with a non-zero value at compile time (their values are baked into the executable binary itself). BSS (the name is historical, from "block started by symbol") holds zero-initialized or uninitialized globals — the OS zero-fills these pages lazily, so they do not actually consume disk space in the executable. These regions are fixed in size once the program starts; you do not allocate into them at runtime. A global counter, a static lookup table, a module-level string constant — those live here, not on the stack or heap.

**Heap.** Starting just above the data/BSS region (the exact layout is chosen by the OS and linker), the heap is an expandable region for dynamic allocation. It grows upward toward higher addresses. The runtime (libc's malloc, the JVM, the Go runtime, the Python interpreter — whichever runtime owns your process) manages this region. When it needs more raw memory it asks the kernel for another chunk via the `brk` or `mmap` syscall (you will meet those properly in L06); it then sub-allocates that chunk into the individual objects your code requests. From your code's perspective you call `malloc` / `new` / `make` / `box` / build an object — a high-level API. Under the hood, the actual kernel touch is rare and batched.

**Stack (per thread).** At the high end of the address space, growing downward toward lower addresses, sits the stack. Every thread gets its own stack — a private region allocated when the thread is created. The stack pointer register (RSP on x86-64, SP on ARM) tracks the current top of the stack. As execution descends into function calls, the stack pointer moves down; as calls return, it moves back up. The stack and heap grow toward each other; if they ever collide, you have either a stack overflow or heap exhaustion, and the process cannot continue.

The picture in your head should be: low addresses at the bottom — text, then data/BSS, then heap growing upward — empty space in the middle — stack growing downward from high addresses at the top. Each region has a job, and confusing the jobs is where bugs are born.

### The call stack: frames, locals, and the return address

Every time your code calls a function, the CPU needs a place to store several things:

- The **arguments** passed to the function
- The **local variables** declared inside the function
- The **return address**: where execution should jump back to when this function finishes
- Saved values of any CPU registers the function needs to use temporarily

The collection of all of that, for one function call, is a **stack frame**. When the call happens, a new frame is pushed onto the stack: the stack pointer moves down by the size of the frame, and all those things are written into the newly claimed memory. When the function returns, the stack pointer moves back up by the same amount — the frame is "popped." That memory is not zeroed or freed in any OS sense; it is simply no longer considered in use. The next function call will overwrite it.

This has a very concrete consequence: **local variables do not exist after the function that owns them returns.** The memory is still there physically, but the stack pointer has moved past it, and any subsequent call will cheerfully overwrite it. A dangling pointer — a pointer to a local variable that you stashed somewhere and tried to read after the function returned — will read whatever garbage the next call wrote into that memory. This is one of the most common sources of undefined behavior in C and C++. In languages with ownership systems (Rust) or value semantics (Go, many others) the compiler or runtime prevents this; in C/C++ nothing stops you from making this mistake.

Let's trace a concrete call sequence. Imagine three functions: `main` calls `process`, which calls `parse`. At the moment `parse` is executing, the stack (from bottom/high-address to top/low-address) looks something like:

```
[ main's frame:    argc, argv, local vars of main, return address to OS ]
[ process's frame: its arguments, its local vars, return address into main ]
[ parse's frame:   its arguments, its local vars, return address into process ]
  <-- stack pointer is here
```

When `parse` returns, its frame is popped, the stack pointer moves up to where `process`'s frame ends, and execution resumes at the return address that was saved in `parse`'s frame. The locals `parse` declared — integers, small structs, pointers — are all gone.

**Stack overflow.** The stack is a fixed-size region. The default size varies by OS and runtime (commonly somewhere in the range of several megabytes per thread on Linux), but it is not infinite and it does not expand on demand the way the heap does. Two things push you toward exhaustion:

1. **Deep or infinite recursion.** Each call adds a frame. A recursive function that never reaches its base case keeps pushing frames until the stack pointer tries to move into memory the OS has not mapped for the stack — which triggers a segmentation fault, typically reported as a stack overflow. Even a correct recursive algorithm with a very large input can overflow if the input depth exceeds what the stack can hold.

2. **Large stack allocations.** Declaring a large array as a local variable allocates it on the stack, inside the frame. In C, `char buffer[1048576]` in a function body puts one megabyte on the stack. In many runtimes this is fine once, but if called recursively or with a tiny default stack size, it overflows immediately. The fix is to move large allocations to the heap.

The call stack is the runtime record of how you got here. When a debugger shows you a stack trace — the sequence of function calls from `main` down to the crash point — it is reading exactly these frames from memory and decoding the return addresses back to function names.

### The heap: dynamic allocation, manual free, and garbage collection

The heap exists for data whose lifetime does not cleanly follow function call boundaries, whose size is not known until runtime, or that needs to be shared across many parts of a program.

**Manual allocation and deallocation (C/C++ model).** You call `malloc(n)` (or `new` in C++) and get back a pointer to `n` bytes of heap memory. That memory is yours until you call `free(ptr)` (or `delete`). The runtime's allocator maintains bookkeeping structures — typically something like a free list of available blocks, header metadata before each allocation — to track which parts of the heap are in use. When you free a block, the allocator marks it available and may merge it with adjacent free blocks (coalescing) to reduce fragmentation.

**Fragmentation.** After many allocations and frees of varying sizes, the heap can end up with lots of small free blocks scattered among live allocations. The total free space may be sufficient for a new large allocation, but no single contiguous free block is big enough. This is heap fragmentation. In long-running servers it can cause apparent memory growth over time even if every allocation is eventually freed, because the runtime has expanded the heap to satisfy requests that could not fit in existing free space. Fragmentation is worth knowing about, but it is rarely the first thing you diagnose — usually you are first looking for actual leaks.

**Garbage collection.** Many languages (Java, Go, Python, JavaScript, C#, Ruby) manage heap lifetimes automatically. The garbage collector periodically traces live references starting from known roots (globals, stack frames, CPU registers) and reclaims any heap object it cannot reach. This eliminates a whole class of bugs (use-after-free, double-free, forgetting to free). But it does not eliminate all memory issues:

- **Retained reference leaks.** If you keep a reference to an object you no longer need — in a cache, a list, an event listener, a closure — the GC cannot collect it. The object is technically reachable, so it lives forever. Idiomatic GC-land leaks look like a cache that grows without bound, a list of listeners that never shrinks, a closure capturing a large object that outlives its useful purpose. These are real leaks even though the GC is running.
- **GC pauses.** Tracing and compacting a large heap takes time. Latency-sensitive applications tune GC behavior carefully to avoid long pauses. This is a deeper topic than this rung requires, but it is worth knowing the GC is not free.

The spectrum between manual and automatic runs roughly: C/C++ (fully manual) → Rust (ownership/borrow checker enforces correct lifetimes at compile time, no runtime GC) → Go (GC, but values can still live on the stack via escape analysis) → Java/C# (full GC with generational collection) → Python/Ruby (reference-counted GC with a cycle collector). Every point on this spectrum has tradeoffs; none eliminates the need to understand heap lifetime.

### The kernel connection: where memory actually comes from

Here is the architectural fact that surprises many developers: calling `malloc` in your C program, or constructing an object in Java, almost never makes a syscall to the kernel. The runtime obtained a large chunk of address space from the kernel at startup (and will ask for more when it runs low), and it sub-allocates that chunk itself, entirely in user space. The bookkeeping — the free lists, the allocation headers, the GC metadata — all runs in your process without crossing the kernel boundary.

The syscalls involved are `brk` (which adjusts the top of the heap segment) and `mmap` (which maps a new anonymous memory region). Both are heavyweight relative to a simple `malloc` because they involve mode switches and kernel memory management operations. The allocator amortizes their cost by requesting memory in large increments (pages are typically 4 KB; the allocator might grab megabytes at once) and then serving individual small allocations from its internal pool. You will study syscalls properly in L06; for now the key point is: malloc is fast because the kernel is largely not involved in each individual call.

This is also why the RSS reading you learned about in L03 can stay high after you free objects. When you free memory back to the allocator, the allocator usually holds onto it — keeping the heap region mapped — because it expects you to allocate again soon. Returning pages to the OS requires another syscall and is often not worth the round-trip cost for short-lived spikes. From the OS's perspective the process still has a large RSS; from the application's perspective all that memory is in the allocator's free pool. This is normal behavior, not a leak. A true leak is memory that can never be reclaimed because either the pointer is gone (unreachable-never-freed in manual allocation) or a reachable reference is kept alive forever (retained reference in GC).

### The spectrum: where does a variable actually end up?

The clean mental model — stack for locals, heap for dynamic allocation — is accurate but incomplete. Real runtimes make more nuanced decisions:

**Value-on-stack.** A local integer, float, boolean, or small struct whose size is known at compile time and whose address never escapes the function typically lives entirely in a CPU register or on the stack frame. It costs nothing to allocate and nothing to free. This is the fastest possible storage.

**Heap with a stack pointer.** A dynamically allocated object lives on the heap; the local variable in your function is a pointer (or reference) to it, and that pointer lives on the stack. When the function returns, the pointer is gone, but the heap object lives on — which is exactly what you want when you are passing ownership elsewhere, building a data structure, or returning the object to a caller.

**Escape analysis.** Some compilers and runtimes (Go is a prominent example) perform escape analysis: they figure out whether a pointer to a local value escapes the current function (by being returned, stored in a global, passed to another goroutine, etc.). If the pointer never escapes, the compiler can allocate the object on the stack even if you wrote code that looks like a heap allocation. If it does escape, the compiler promotes it to the heap automatically. This is an optimization detail you do not need to control, but it explains why profilers sometimes show surprising allocation patterns.

The per-language details vary considerably and some of them are quite intricate. The universally portable insight is this: think about lifetime first. If a piece of data needs to outlive the current call frame, it needs heap (or some other persistent storage). If it lives and dies within the call, the stack (or a register) is ideal.

---

## The workflow (copy this)

Use this five-step process whenever you are debugging a memory issue or onboarding yourself to an unfamiliar codebase's allocation patterns.

**Step 1: Identify the language and its memory model.**
Is it manual (C/C++)? Ownership-checked (Rust)? Garbage-collected (Java, Go, Python, JS)? This tells you which failure modes are possible. Manual = possible use-after-free, double-free, explicit leak. GC = possible retained-reference leak, GC pause pressure. All = possible stack overflow, possible fragmentation.

**Step 2: Find every local variable in the function you are examining.**
For each one, ask: Is its size known at compile time? Does a pointer to it escape this function (returned, stored somewhere, passed to a goroutine/thread)? If size is fixed and nothing escapes, it is almost certainly on the stack. If it escapes, or if it is heap-allocated by explicit syntax (`malloc`, `new`, `make`, constructor), it is on the heap.

**Step 3: Trace one call/return cycle manually.**
Pick a function. Name its caller. Walk through: frame is pushed on call (what goes in it?), function executes, frame is popped on return. What happens to each local? Which ones are valid after return? If any code holds a reference to a stack local after the return, mark it as a dangling pointer bug.

**Step 4: Identify every heap allocation.**
Look for `malloc`/`new`/`make`/constructors. For each one, trace the pointer: is it returned to a caller who owns it? Stored in a data structure? Passed to a thread? Is there a matching `free`/`delete`/`close`/`dispose`? In a GC language: is there any long-lived container (list, map, cache, set) that keeps a reference?

**Step 5: Describe the leak scenario, if any.**
A leak has a simple shape: something allocates, nothing ever deallocates or drops the last reference, and the allocations repeat (in a loop, per request, per event). Write that out explicitly: "On each incoming HTTP request, a `Context` object is allocated and added to `activeRequests`. `activeRequests` is never pruned. After N requests, RSS is N times the object size and grows forever." That sentence is your leak report.

---

## Produce the artifact

Copy this template into the file or code review you are annotating. Fill in one row per significant variable in the function (or per allocation site). The goal is a concrete, scannable record of every storage decision.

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
The tell: a function returns the address of a local variable (C: `return &local_var;`), or a reference to a local escapes into a longer-lived data structure. The caller uses the pointer after the function returns and reads garbage — or, worse, reads the next function's data that was written into the same memory, producing subtly wrong results rather than a crash.
Fix: anything that must outlive the current frame must be heap-allocated (or the value itself must be returned by copy, not by pointer). In C, return structs by value for small types, or require the caller to pass in a buffer they own. In languages with ownership systems, the compiler refuses to compile escaping references to stack data.

**Pitfall 2: Assuming GC means no leaks.**
The tell: process RSS climbs steadily over hours or days in a GC language; the application uses a cache, event listener registry, or static collection that never shrinks. Heap profiling shows a large number of objects of one type that should have been discarded long ago.
Fix: audit every long-lived container. Caches need eviction policies (LRU, TTL, max size). Listener lists need deregistration. Closures in callbacks should not capture large objects they do not need. "The GC will handle it" is true only for objects that have no live reference; if you hold the reference, the GC is powerless.

**Pitfall 3: Blaming the OS for high RSS after freeing.**
The tell: you free a large data structure (clear a cache, drain a queue, finish processing a big batch), and RSS does not drop. Alarm bells ring. You assume there is a leak.
Fix: understand the two-layer model. Your allocator (`malloc`, JVM, Go runtime) holds freed memory in its own free pool, ready for reuse, rather than immediately returning pages to the OS. This is intentional — returning pages requires a syscall, and you are likely to allocate again soon. RSS reflects memory mapped into the process, not memory currently live in your data structures. Use a heap profiler (Valgrind's massif, the JVM's heap dump, Go's `pprof`, Python's `tracemalloc`) to measure live heap objects, not just RSS. RSS is a lagging indicator.

**Pitfall 4: Large stack allocations in recursive functions.**
The tell: a recursive parser, tree traversal, or algorithm allocates a significant work buffer as a local variable on each call. Works fine on small inputs, crashes (SIGSEGV / stack overflow) on deep inputs. The stack trace at crash time shows the function appearing dozens or hundreds of times.
Fix: move the large buffer to the heap (allocate once outside the recursion, pass a pointer), or convert the recursion to an explicit stack (a heap-allocated stack data structure) so the call depth stays shallow. As a rule: if a function might recurse deeply, its frame should be small — mostly pointers, not arrays.

**Pitfall 5: Confusing stack overflow with heap exhaustion / OOM.**
The tell: the process crashes with what looks like a memory error, and the first instinct is "we ran out of RAM." But stack overflow and heap OOM produce different signals. Stack overflow is typically a segmentation fault very early in a deep call chain, often with a recognizable repeating pattern in the stack trace. Heap OOM (or the OOM killer firing) happens when the allocator cannot obtain more virtual address space, or when the kernel's OOM killer terminates the process for consuming too much RAM — the kernel logs record this distinctly.
Fix: read the error carefully. A segfault with a stack trace that shows the same function hundreds of times = stack overflow. A failed allocation (`malloc` returning null, `new` throwing `OutOfMemoryError`) or a sudden process death logged in kernel messages = heap OOM. They have different causes, different fixes, and different diagnostics.

**Pitfall 6: Forgetting that threads multiply stack usage.**
The tell: an application spawns many threads (thread-per-connection, large thread pool) and memory usage is higher than the sum of its data structures warrants.
Fix: each thread gets its own stack, typically sized at program startup and reserved as virtual address space (whether physically backed by RAM or not). A thousand threads with the default stack size each can add up to gigabytes of virtual address space reservation. Use `ulimit -s` or platform-specific thread creation options to set a smaller stack size when you know threads are stack-light, or prefer event-loop architectures (covered in L09) when you genuinely need thousands of concurrent connections.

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

## Going deeper

**Read:**
- The `valgrind --leak-check=full` tool (C/C++) instruments every malloc/free and reports unreachable allocations at process exit, along with the stack trace of the allocation site. Running your C program under Valgrind once is more instructive than reading about leaks for an hour.
- For GC languages, look at your runtime's heap profiler: `jmap`/VisualVM for JVM, `go tool pprof` with `heap` profile for Go, Python's `tracemalloc` module. Each shows you live object counts by type — the clearest way to spot a retained-reference leak.
- The `ulimit -s` shell command shows the default stack size limit on your system. Experimenting with a small recursive C program and varying this limit makes the stack overflow pitfall concrete and unforgettable.

**Practice:**
- Take a short C program (or any language with explicit allocation). Annotate every variable using the template from "Produce the artifact." Then compile with a sanitizer (`-fsanitize=address` in GCC/Clang) and deliberately trigger a stack-local escape or a heap leak to see the sanitizer's report.
- In a GC language you use daily, find one cache or collection that is populated during request handling. Ask: is there a code path where entries accumulate without being evicted? Trace what holds the reference.
- Run `top` or `htop` on a long-running process and watch RSS over time. Start a load test. Observe whether RSS grows proportionally to load, plateaus, or climbs indefinitely. That observation alone will tell you a great deal about the allocation behavior before you open a profiler.

**Bridge to Rung 5:**
You have now mapped where data lives inside a process. But processes do not live in isolation — they read files, open network connections, receive input, write output. In L05 you will learn about **file descriptors**: small integers that name not just files but every I/O channel a process can touch. The heap and stack tell you where your data lives in memory; file descriptors tell you how your process connects to the world outside its address space. Just as forgetting to `free` leaks memory, forgetting to `close` leaks file descriptors — and the failure mode ("too many open files") is just as real and just as diagnosable once you know the model.

**Depends on:** L03 (virtual memory, address spaces, MMU, VSZ vs RSS) · L01 (processes, threads, why each thread has its own stack)
