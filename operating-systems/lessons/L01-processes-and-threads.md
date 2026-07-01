# Lesson 1 — Processes, Threads, and What "Running" Means

> **A program on disk is an inert recipe; a process is the meal being cooked** — same recipe, many independent kitchens, each with its own pantry and its own fire.

**Tier:** Beginner  ·  **Lesson handle:** A written breakdown of a real running program — how many processes and threads it uses, where memory is isolated versus shared, and the crash blast-radius of each boundary.

---

## Intuition

Open your kitchen cabinet and pull out a recipe card for chili. The card just sits there. It has no smell, no heat, and it does not consume any ingredients. You could photocopy it a hundred times and still have the same inert document. That recipe card is your program: a file on disk containing instructions.

Now imagine you actually cook the chili. You take out a pot, gather the ingredients, apply heat, and stir. The cooking is a living, evolving thing. Ingredients get consumed. The pot gets hot. If you walk away and it boils over, that mess is specific to *your* pot — your neighbor's chili is fine. That active, running instance is the process.

Now extend the analogy. Suppose you share an apartment with two roommates. The apartment is a process. Each roommate is a thread. You all have your own bedroom (your own private stack — your own list of tasks in progress, your own private counter of where you are in the recipe). But you share the kitchen (the heap — where long-lived ingredients and containers live), the refrigerator (global variables and shared data structures), and the front door (file descriptors: the handles to files, sockets, and pipes that the process has open).

That sharing is the whole point of threads, and it is the whole danger. One roommate knocks the soup pot off the stove and it splatters everywhere — every other roommate's dinner is ruined. One thread corrupts a shared data structure and the entire process is now operating on garbage. Contrast that with neighbors in separate apartments: if the person in 4B burns their dinner, your dinner in 4C is completely unaffected. Separate processes with their own isolated memory cannot corrupt each other through a shared variable, because there is no shared variable to corrupt.

Hold this picture. An apartment building where each apartment is a process, each apartment has its own locked front door, its own address (virtual address space), its own pantry. Threads are roommates inside one apartment: able to cooperate effortlessly because they share everything, at constant risk of stepping on each other's feet.

---

## What's actually happening

### The program file vs. the running process

A program is a file — usually an ELF binary on Linux, a PE/COFF binary on Windows, a Mach-O on macOS. It contains machine-code instructions, read-only constants, and metadata about how it wants to be loaded. It sits passively on storage. Multiple users can run the same program simultaneously (ten engineers all running `python3`), and each gets their own fully independent process. The file on disk is not consumed or altered; it is read, like a recipe being followed in multiple kitchens at once.

When you launch a program, the kernel creates a process. What does "creates a process" actually mean?

**The kernel allocates a process table entry.** Every process on the system has a slot in the kernel's internal process table. That entry records the PID (process ID), the process's parent PID, its state (running, sleeping, zombie, etc.), its open file descriptor table, accounting information, and a pointer to its memory map.

**The kernel sets up a virtual address space.** This is the private view of memory the process will use. It is divided into regions: the text segment (the machine code, mapped read-only from the binary file), the data segment (initialized global and static variables), the BSS segment (zero-initialized globals), the heap (where dynamic allocations go), and the stack (where function call frames live). More on all of those in Lessons 3 and 4; for now just know that this address space is private — another process cannot read or write it.

**The kernel creates at least one thread.** A process without a thread of execution is just a container of resources with nobody home. The first thread — often called the main thread — is started at the entry point of the program (typically the `main` function in C or its language equivalent).

**The kernel gives the process a file descriptor table.** By default, three entries are pre-populated: standard input (fd 0), standard output (fd 1), and standard error (fd 2). More in Lesson 5.

So: **process = address space + PID + fd table + at least one thread**. The process is the container of resources. The thread is what actually executes instructions.

### What a thread actually is

A thread is a flow of execution. While a process owns memory and kernel resources, a thread is what moves through that memory executing instructions. Every thread has three things that are strictly its own:

**Its own program counter (instruction pointer).** This is a register that says "I am currently executing the instruction at address X." Each thread is independently moving through the code; they can be in completely different functions at the same instant.

**Its own stack.** When a function calls another function, the called function needs somewhere to store its local variables and to remember where to return. That somewhere is the stack. Each thread gets its own stack, typically somewhere in the process's address space but not visible to other threads (by convention, not by hardware enforcement — the hardware doesn't prevent a thread from doing pointer arithmetic to reach another thread's stack, but well-written code never does that).

**Its own register set.** The CPU registers — the general-purpose registers used for arithmetic, pointers, and intermediate values — belong to each thread individually. When a thread is paused (by the scheduler), its registers are saved; when it resumes, they are restored. This is called a context switch.

Everything else in the process is shared between all threads: the heap, the text segment, the data/BSS segments, the file descriptor table, signal handlers, the process's working directory. When thread A writes to a global variable, thread B sees that write. When thread A opens a file and stores the file descriptor in a global, thread B can use it. This sharing is both the power of threads (easy communication, no serialization overhead for large data) and their danger (any thread can corrupt shared state, and the crash takes everyone down).

### The spectrum: from single-threaded to distributed

It helps to think of this as a spectrum rather than a binary choice.

**Single-threaded single-process.** A simple script. One process, one thread. Dead simple to reason about — there is no concurrency, so there is no shared-state bug possible. But it can only do one thing at a time: if it blocks waiting for a file to load, nothing else happens.

**Multi-threaded single-process.** One process, several threads sharing memory. Threads can cooperate on a problem by dividing work and sharing results through shared memory — very fast because there is no serialization overhead. But: one thread can corrupt shared state and crash the whole process; you must use synchronization primitives (mutexes, locks) correctly or face data races. A web server that creates one thread per incoming connection is the classic example.

**Multi-process single machine.** Multiple processes, each isolated. Google Chrome famously puts each tab in its own process. If a tab's renderer crashes, the browser shell and the other tabs survive. The cost is that processes cannot share memory directly (they must use explicit IPC mechanisms), and spawning a process is heavier than spawning a thread. But fault isolation is complete: one process's segfault cannot corrupt another's memory.

**Distributed.** Processes on different machines, communicating over a network. Complete isolation — one machine can crash and the others continue. But now coordination costs network round-trips, failures become probabilistic, and you have entered the realm of distributed systems.

The choice of where to draw boundaries — within one thread, between threads in a process, between processes on one machine, across machines — is one of the most consequential architectural decisions you will make. The tradeoff is always between **ease of communication** (threads win: just write to a shared variable) and **fault isolation** (separate processes win: a crash is contained). There is no universally right answer.

### Why isolation matters

When a process accesses memory it does not own — reading a null pointer, walking off the end of an array into unmapped memory — the hardware detects it. The MMU (memory management unit) sees a page not mapped into this process's address space and raises a page fault that the kernel handles by sending the process a SIGSEGV signal (segmentation fault). The kernel then terminates the offending process. The key word is *process*. Other processes are completely unaffected. Their virtual address spaces are separate. The segfault is contained.

Now contrast with a thread. When a thread corrupts shared memory — overwrites a pointer in a shared data structure with garbage, writes past the end of a heap-allocated buffer into adjacent heap metadata — there is no hardware trap (the address is valid memory belonging to the process). The corruption propagates silently. Sometime later, a completely different thread, doing completely unrelated work, dereferences that now-garbage pointer and crashes. The crash report will show the victim thread, not the perpetrator. Debugging this is notoriously difficult.

This is why the architectural question of "thread vs. process boundary" is a serious engineering decision, not just a performance question. The fault isolation properties are fundamentally different.

### Concurrency vs. parallelism — a first look

These terms get conflated constantly. They are not the same.

**Concurrency** means more than one thing is *in progress* at the same time — started but not finished. A single barista taking orders from multiple customers, making progress on several drinks, is concurrent. At any instant they are only doing one thing, but they have multiple tasks underway.

**Parallelism** means more than one thing is *literally executing at the same instant* — on separate hardware. Two baristas each making a drink simultaneously. True parallelism requires multiple CPU cores (or hardware threads within one core).

You can have concurrency without parallelism: a single-core machine running a multi-threaded server is interleaving threads (the scheduler rapidly switches between them) but never literally running two threads at the same clock cycle. You can have parallelism without concurrency if — in the extreme case — two CPUs each run completely independent programs that never interact.

At Rung 1, you need only the intuition. The scheduler (Rung 2) handles the mechanics of how one CPU runs many things. Virtual memory (Rung 3) explains the isolation mechanism in detail. For now: concurrency is a design property of your program; parallelism is a hardware property of the machine. More threads does not automatically mean more speed — we will see why in Rung 2.

---

## The workflow (copy this)

This is a repeatable exercise. Do it with at least one real program before moving to Rung 2.

**Step 1 — Open a process viewer.**

- **Linux (terminal):** `htop` (install with your package manager if missing) or `ps aux`.
- **macOS (terminal):** `htop` or `ps aux`; Activity Monitor in the GUI.
- **Windows:** Task Manager (Ctrl+Shift+Esc) → Details tab; or Process Explorer (Sysinternals).

**Step 2 — Choose a program you use regularly.**

Good candidates: your terminal emulator, a text editor, a web browser, a database server you run locally, your language runtime (Python, Node.js, the JVM). Pick something that is already running right now.

**Step 3 — Count the processes.**

In your process viewer, filter or search by the program name. How many processes appear? A simple CLI tool will have one. A web browser will have several (often one per tab or component). A database like PostgreSQL will have a cluster of worker processes.

Write down: the program name, and the number of processes you see.

**Step 4 — Expand to see threads.**

- **htop:** press `H` to toggle display of threads (they appear indented under the parent process).
- **ps:** `ps -eLf | grep <program-name>` shows each thread as a separate line with its own LWPID.
- **macOS Activity Monitor:** View → All Processes, Hierarchically; right-click a process → Sample to see threads.
- **Windows Task Manager:** Details tab, right-click a process → Go to thread (or use Process Explorer for a tree view).

Write down the thread count for each process you identified.

**Step 5 — Note the memory columns.**

Look for VSZ (virtual size) and RSS (resident set size) — the total claimed virtual memory and the actual physical RAM in use. These numbers will make much more sense after Rung 3, but noting them now gives you a baseline.

**Step 6 — Ask the blast-radius question.**

For each boundary you can see:
- If one of these *threads* crashes, what happens to the other threads in the same process? (Answer: they likely all go down — they share the same address space and the kernel will terminate the process.)
- If one of these *processes* crashes, what happens to the other processes? (Answer: they survive — each has its own isolated address space.)

Write one sentence describing the blast radius you observed.

**Step 7 — Produce the artifact (see next section).**

---

## Produce the artifact

Fill in this template for the program you observed. Keep it honest — write what you actually saw, not what you expect. One paragraph of analysis at the end is the most important part.

```
Program Breakdown: <program name and version if visible>
Date observed: <date>
Observer: <your name>

--- Process inventory ---
Process 1:
  PID: ___
  Thread count: ___
  VSZ (if visible): ___
  RSS (if visible): ___
  Notes: ___

Process 2 (if present):
  PID: ___
  Thread count: ___
  VSZ (if visible): ___
  RSS (if visible): ___
  Notes: ___

(add rows as needed)

--- Isolation map ---
Memory isolated between processes: YES — each process has its own address space.
Memory shared between threads within a process: YES — all threads in a process share the heap,
  globals, and file descriptor table.
Specific shared resources I can infer: ___
  (e.g., "all threads in the main process share the same database connection pool stored on the heap")

--- Crash blast radius ---
If one THREAD in the main process crashes:
  Expected impact: ___
  (e.g., "the whole process likely terminates, taking all other threads with it")

If one PROCESS crashes (for multi-process programs):
  Expected impact: ___
  (e.g., "the other processes survive; users lose only the tab/component handled by that process")

--- Analysis (3-5 sentences) ---
<Why do you think this program was designed with this number of processes?
What does the thread count suggest about how it handles concurrent work?
Is there a clear fault-isolation story you can see?>
```

A completed artifact for, say, Google Chrome might note: the main browser process, several renderer processes (one per tab group), a GPU process, and possibly a network service process; each renderer has multiple threads; if a renderer crashes only the affected tabs die, not the browser or other tabs; the GPU process is isolated so a driver crash does not take down the UI.

A completed artifact for a Node.js server you run locally might note: one process, one main thread (the event loop thread), possibly a handful of worker threads in the libuv thread pool for file I/O; if any thread crashes (or the main event loop throws an uncaught exception), the entire server goes down.

---

## Pitfalls

**Pitfall 1: Conflating the program file with the process** — The tell: you say "the process is on disk" or you talk about the binary as if it has state (memory usage, a PID). Fix: remind yourself that the binary is a recipe. The recipe has no memory usage. Only the running instance — the process — has a PID, consumes RAM, and can crash. Multiple processes can run from the same binary simultaneously; each has completely independent state.

**Pitfall 2: Thinking threads are "just lightweight processes"** — The tell: you treat threads as if they have the same isolation properties as processes, or you expect a thread crash to be contained. Fix: threads are not isolated from each other. They are separate execution flows that *share* the process's entire memory. The distinction is not a matter of degree — it is categorical. A separate process gets its own address space; a thread never does. The "lightweight" part refers to the cost of creating and switching between them (no new address space, no copy of the fd table), not to isolation.

**Pitfall 3: Assuming more threads means more speed** — The tell: a program is slow, so you add more threads and are surprised when it gets slower or barely changes. Fix: more threads only helps if the bottleneck is that work can be done truly in parallel and there are available CPU cores to do it. If the work is I/O-bound and a single thread is mostly waiting, more threads can help. If the work is CPU-bound on a machine with one free core, more threads mostly adds context-switch overhead. If the threads contend heavily on a shared lock, adding threads can make throughput *worse* — they spend most of their time waiting for the lock rather than working. Thread count is not a dial you turn up for free speed; it is a design choice with real costs.

**Pitfall 4: Believing a crash always takes the whole application down** — The tell: you see a process crash in the logs and assume the user-visible application is dead. Fix: it depends entirely on whether the crash happened in a thread or a process, and on what recovery logic exists. A multi-process architecture (like a browser or a microservice mesh) can survive individual process crashes gracefully if the orchestrator notices and restarts. A single-process multi-threaded app will typically take everything down when one thread causes an unrecoverable error. The boundary matters.

**Pitfall 5: Conflating concurrency with parallelism** — The tell: you say "I made it concurrent so it runs faster" or "I'm using threads but only one core, so there's no concurrency." Fix: concurrency is about the structure of the program — do multiple things make progress in overlapping time windows? Parallelism is about simultaneous execution on hardware. You can be concurrent on a single core (the scheduler interleaves threads). You can be parallel without much concurrency (two cores each running a batch job with no shared state). Performance depends on which bottleneck you're addressing.

**Pitfall 6: Assuming the kernel can always contain thread damage** — The tell: "the OS will just kill the bad thread." Fix: the kernel terminates a *process* when it receives a fatal signal like SIGSEGV. The kernel has limited ability to surgically remove one thread and leave the process healthy — memory corruption is already done by the time the fault is detected. Some runtimes (the JVM, the CLR) add their own layer of isolation between application threads, but that is the runtime's work, not the kernel's. At the OS level, a fatal thread error is a fatal process error.

---

## Terms used

- **Program** — A static file on disk (binary or script) containing instructions for the CPU. It has no PID, no memory usage, and no state. It is the recipe, not the meal.

- **Process** — A running instance of a program. The kernel gives it a PID, a virtual address space, a file descriptor table, and at least one thread of execution. It is the meal being cooked: it consumes resources, has live state, and can crash.

- **Thread** — A single flow of execution inside a process. It has its own stack, its own program counter, and its own register set. It shares the heap, globals, file descriptors, and all other process resources with every other thread in the same process.

- **Address space** — The full range of memory addresses a process can potentially use. On a 64-bit system this is an astronomically large range; the OS and hardware enforce that one process cannot access another's address space.

- **Memory isolation** — The property that one process cannot read or write the memory of another process. Enforced by the MMU and the kernel's virtual memory system. Threads within the same process do *not* have memory isolation from each other.

- **Concurrency** — Multiple tasks being in progress during overlapping time periods. Does not require multiple CPU cores. A single-threaded event loop is concurrent; it has multiple tasks started but not finished.

- **Parallelism** — Multiple tasks literally executing at the same instant on separate hardware (CPU cores, hardware threads). Requires more than one execution unit.

- **Scheduler** — The kernel component that decides which thread runs on which CPU core at any given moment. Covered in depth in Lesson 2.

- **Context switch** — The act of pausing one thread (saving its registers and program counter to memory) and resuming another (restoring a different thread's registers and program counter). Enables the illusion of many things running at once on limited hardware.

- **Segmentation fault (SIGSEGV)** — A signal sent to a process when it accesses a memory address not mapped into its address space (or mapped without the required permissions). Typically terminates the process. Cannot directly affect other processes.

- **Program counter (instruction pointer)** — A CPU register holding the address of the instruction currently being executed by a thread. Each thread has its own.

- **Stack** — A region of memory used to store a thread's function call frames — local variables, return addresses, and saved registers for each level of function calls currently active. Each thread has its own stack.

- **Heap** — A region of memory used for dynamic allocations that outlive the function call that created them. Shared by all threads in a process. Where `malloc`/`new`/`make` and their language-level equivalents draw memory from.

- **PID** — Process identifier. A unique integer the kernel assigns to each process. Used to refer to the process in signals, `/proc` entries, `ps` output, and system calls.

---

## Going deeper

You now have the foundational picture: program vs. process, process vs. thread, the cost and benefit of each boundary, and what crash isolation really means. The natural next question is the one you have been dancing around: you said threads "run," but if there are more threads than CPU cores, how does that work? Whose turn is it? How long do they get?

That is exactly what **Rung 2 — The Scheduler** answers. The scheduler is the kernel subsystem that decides, moment to moment, which thread gets the CPU. It maintains a ready queue of threads that are not blocked, time-slices them (giving each a short turn called a quantum before preempting it and giving another thread a turn), and uses priority information to make fairness decisions. Understanding the scheduler makes the CPU-bound vs. I/O-bound distinction concrete: a CPU-bound thread never voluntarily gives up the CPU (it is always ready to run), while an I/O-bound thread spends most of its time in the blocked/sleeping state waiting for data, voluntarily yielding the CPU for other threads to use. That distinction predicts whether adding more threads will help performance or not.

A second thread to pull on: you have heard that processes have isolated memory, but the mechanism behind that isolation — virtual memory — is its own fascinating story. Why can two processes both have a variable at address `0x7fff...something` without conflicting? Why can you allocate more virtual memory than you have physical RAM? Why does a fresh `fork()` not immediately double your memory usage? Those are the questions of **Rung 3 — Virtual Memory and Paging**. For now, treat isolation as a given; Rung 3 explains the machinery underneath it.

A third forward-reference: you noted that threads share file descriptors. A file descriptor is not just for files — it is a handle to any kernel-managed I/O object: a socket, a pipe, a terminal. The "everything is a file" model is **Rung 5**, and it will make many confusing error messages suddenly legible.

**Read:** The classic treatment of this material is in *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau), which is freely available online. Chapters on Processes and Threads are the natural companion to this lesson.

**Practice:** Run the workflow in this lesson against three different kinds of programs: a simple CLI tool (one process, one thread), a language runtime serving a workload (one process, multiple threads), and a program with process-level isolation (a browser, a database cluster, or a containerized microservice). Write a completed artifact for each. The differences will make the spectrum feel real.

**Bridge to Rung 2:** After completing your artifacts, stare at the thread counts. If a program has twenty threads but you have eight cores, how do all twenty threads make progress? That question is the door to the scheduler.
