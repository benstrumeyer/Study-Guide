# Lesson 1 — Processes, Threads, and What "Running" Means

> **A program on disk is an inert recipe; a process is the meal being cooked** — same recipe, many independent kitchens, each with its own pantry and its own fire.

**Tier:** Beginner  ·  **Lesson handle:** A written breakdown of a real running program — how many processes and threads it uses, where memory is isolated versus shared, and the crash blast-radius of each boundary.

---

## Intuition

A recipe card for chili just sits in the cabinet. It has no heat, consumes no ingredients, and you could photocopy it a hundred times without changing anything. That card is your program: a file on disk containing instructions.

Actually cooking the chili is different. Ingredients get consumed, the pot gets hot, and if it boils over, the mess is specific to *your* pot — your neighbor's chili is fine. That active, running instance is the process.

Now extend the analogy. You share an apartment with two roommates. The apartment is a process. Each roommate is a thread. Each of you has your own bedroom (your private stack — your own list of tasks in progress, your own place in the recipe). But you share the kitchen (the heap), the refrigerator (global variables and shared data structures), and the front door (file descriptors: the handles to files, sockets, and pipes the process has open).

That sharing is the whole point of threads, and the whole danger. One roommate knocks the soup pot off the stove and everyone's dinner is ruined — one thread corrupts a shared data structure and the entire process is now operating on garbage. Neighbors in separate apartments are safe from each other: separate processes with isolated memory cannot corrupt each other through a shared variable, because there is no shared variable.

Hold this picture: an apartment building where each apartment is a process with its own locked door and its own address (virtual address space); threads are roommates inside one apartment — able to cooperate effortlessly because they share everything, at constant risk of stepping on each other's feet.

---

## What's actually happening

### The program file vs. the running process

A program is a file — an ELF binary on Linux, PE/COFF on Windows, Mach-O on macOS. It contains machine-code instructions, read-only constants, and metadata about how it wants to be loaded. It sits passively on storage. Ten engineers can all run `python3` simultaneously; each gets a fully independent process, and the file on disk is read, not consumed — a recipe followed in many kitchens at once.

When you launch a program, the kernel creates a process. Concretely:

**The kernel allocates a process table entry.** Every process has a slot in the kernel's internal process table recording the PID (process ID), the parent PID, its state (running, sleeping, zombie, etc.), its open file descriptor table, accounting information, and a pointer to its memory map.

**The kernel sets up a virtual address space.** This is the process's private view of memory, divided into regions: the text segment (machine code, mapped read-only from the binary), the data segment (initialized globals and statics), the BSS segment (zero-initialized globals), the heap (dynamic allocations), and the stack (function call frames). More on these in Lessons 3 and 4; for now, know that this address space is private — another process cannot read or write it.

**The kernel creates at least one thread.** A process without a thread is a container of resources with nobody home. The first thread — the main thread — starts at the program's entry point (typically `main` in C or its language equivalent).

**The kernel gives the process a file descriptor table.** By default, three entries are pre-populated: standard input (fd 0), standard output (fd 1), and standard error (fd 2). More in Lesson 5.

So: **process = address space + PID + fd table + at least one thread**. The process is the container of resources. The thread is what actually executes instructions.

### What a thread actually is

A thread is a flow of execution. While a process owns memory and kernel resources, a thread moves through that memory executing instructions. Every thread has three things strictly its own:

**Its own program counter (instruction pointer).** A register that says "I am currently executing the instruction at address X." Threads move through the code independently; they can be in completely different functions at the same instant.

**Its own stack.** When a function calls another function, the callee needs somewhere to store local variables and remember where to return. Each thread gets its own stack, somewhere in the process's address space but private to it by convention, not hardware enforcement — nothing stops a thread from doing pointer arithmetic into another thread's stack, but well-written code never does.

**Its own register set.** The general-purpose CPU registers belong to each thread individually. When the scheduler pauses a thread, its registers are saved; when it resumes, they are restored. This is a context switch.

Everything else is shared between all threads in the process: the heap, the text segment, the data/BSS segments, the file descriptor table, signal handlers, the working directory. When thread A writes to a global, thread B sees it. This sharing is both the power of threads (easy communication, no serialization overhead) and their danger (any thread can corrupt shared state, and the crash takes everyone down).

```mermaid
graph TD
    subgraph P["Process (one address space, one PID)"]
        subgraph Shared["Shared by all threads"]
            H[Heap]
            G[Globals / data + BSS]
            T[Text segment - code]
            F[File descriptor table]
        end
        subgraph T1["Thread 1"]
            S1[Stack]
            PC1[Program counter]
            R1[Registers]
        end
        subgraph T2["Thread 2"]
            S2[Stack]
            PC2[Program counter]
            R2[Registers]
        end
    end
    T1 --> Shared
    T2 --> Shared
```

**The diagram's takeaway: each thread privately owns only its stack, program counter, and registers — everything else in the process is shared by all threads.**

> **Common misconception:** "Threads are just lightweight processes." No — the difference is categorical, not a matter of degree. A process gets its own isolated address space; a thread never does. "Lightweight" refers only to creation and switching cost, not isolation.

### The spectrum: from single-threaded to distributed

Think of this as a spectrum rather than a binary choice.

| Architecture | Communication | Fault isolation | Classic example |
|---|---|---|---|
| Single-threaded process | N/A — no concurrency, no shared-state bugs possible | Whole program is one blast radius, but nothing to corrupt it | A simple script |
| Multi-threaded process | Fastest — shared memory, no serialization | None between threads; one bad thread kills all | Thread-per-connection web server |
| Multi-process, one machine | Explicit IPC required; spawning is heavier | Complete — a segfault in one process cannot touch another | Chrome (one process per tab/component) |
| Distributed (many machines) | Network round-trips; failures become probabilistic | Complete, even against machine death | Any networked service |

A single-threaded process can only do one thing at a time: if it blocks waiting on a file, nothing else happens. Threads fix that but must synchronize (mutexes, locks) correctly or face data races. Separate processes fix the isolation problem at the cost of communication. Distributed systems buy machine-level fault tolerance at the cost of network coordination.

The choice of where to draw boundaries — within one thread, between threads, between processes, across machines — is one of the most consequential architectural decisions you will make. The tradeoff is always **ease of communication** (threads win: just write to a shared variable) versus **fault isolation** (separate processes win: a crash is contained). There is no universally right answer.

### Why isolation matters

When a process accesses memory it does not own — dereferencing a null pointer, walking off the end of an array into unmapped memory — the hardware detects it. The MMU (memory management unit) sees a page not mapped into this process's address space and raises a fault; the kernel responds by sending the process a SIGSEGV signal (segmentation fault) and terminating it. The key word is *process*. Other processes, with their separate address spaces, are completely unaffected.

Now contrast a thread. When a thread corrupts shared memory — overwrites a pointer in a shared structure with garbage, writes past the end of a heap buffer into adjacent metadata — there is no hardware trap, because the address is valid memory belonging to the process. The corruption propagates silently. Sometime later, a completely different thread doing unrelated work dereferences the now-garbage pointer and crashes. The crash report shows the victim, not the perpetrator. Debugging this is notoriously difficult.

This is why "thread vs. process boundary" is a serious engineering decision, not just a performance question. The fault isolation properties are fundamentally different.

### Concurrency vs. parallelism — a first look

These terms get conflated constantly. They are not the same.

**Concurrency** means more than one thing is *in progress* at the same time — started but not finished. A single barista juggling several drink orders is concurrent: at any instant they do one thing, but multiple tasks are underway.

**Parallelism** means more than one thing is *literally executing at the same instant* — two baristas each making a drink. True parallelism requires multiple CPU cores (or hardware threads within one core).

You can have concurrency without parallelism: a single-core machine running a multi-threaded server interleaves threads via the scheduler but never runs two at the same clock cycle. You can have parallelism without concurrency: two CPUs each running completely independent programs that never interact.

At Rung 1, you need only the intuition: concurrency is a design property of your program; parallelism is a hardware property of the machine. More threads does not automatically mean more speed — Rung 2 (the scheduler) explains why, and Rung 3 (virtual memory) explains the isolation machinery.

---

## The workflow (copy this)

This is a repeatable exercise. Do it with at least one real program before moving to Rung 2.

**Step 1 — Open a process viewer.**

- **Linux (terminal):** `htop` (install with your package manager if missing) or `ps aux`.
- **macOS (terminal):** `htop` or `ps aux`; Activity Monitor in the GUI.
- **Windows:** Task Manager (Ctrl+Shift+Esc) → Details tab; or Process Explorer (Sysinternals).

**Step 2 — Choose a program you use regularly.**

Good candidates: your terminal emulator, a text editor, a web browser, a database server you run locally, your language runtime (Python, Node.js, the JVM). Pick something already running right now.

**Step 3 — Count the processes.**

In your process viewer, filter or search by the program name. How many processes appear? A simple CLI tool will have one. A web browser will have several (often one per tab or component). A database like PostgreSQL will have a cluster of worker processes.

Write down: the program name, and the number of processes you see.

**Step 4 — Expand to see threads.**

- **htop:** press `H` to toggle display of threads (they appear under the parent process).
- **ps:** `ps -eLf | grep <program-name>` shows each thread as a separate line with its own LWP id.
- **macOS Activity Monitor:** View → All Processes, Hierarchically; select a process and use Sample to see its threads.
- **Windows:** in Task Manager's Details tab, right-click the column headers → Select columns → check **Threads** to add a thread-count column; or use Process Explorer, whose process properties include a full Threads tab.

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

Fill in this template for the program you observed. Keep it honest — write what you actually saw, not what you expect. The paragraph of analysis at the end is the most important part.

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

A completed artifact for a Node.js server you run locally might note: one process, one main thread (the event loop thread), plus a handful of worker threads in the libuv thread pool for file I/O; if any thread crashes (or the main event loop throws an uncaught exception), the entire server goes down.

---

## Pitfalls

**Pitfall 1: Conflating the program file with the process** — The tell: you say "the process is on disk" or talk about the binary as if it has state (memory usage, a PID). Fix: the binary is a recipe with no memory usage. Only the running instance — the process — has a PID, consumes RAM, and can crash. Multiple processes can run from the same binary simultaneously, each with completely independent state.

**Pitfall 2: Thinking threads are "just lightweight processes"** — The tell: you treat threads as if they have process-like isolation, or expect a thread crash to be contained. Fix: threads share the process's entire memory; the distinction from processes is categorical, not a matter of degree. "Lightweight" refers to the cost of creating and switching them (no new address space, no fd-table copy), not to isolation.

**Pitfall 3: Assuming more threads means more speed** — The tell: a program is slow, so you add threads and are surprised when it gets slower or barely changes. Fix: more threads only help if work can proceed in parallel and cores are available. I/O-bound work where a thread mostly waits: more threads can help. CPU-bound work with no free cores: more threads mostly add context-switch overhead. Heavy contention on a shared lock: more threads can make throughput *worse* — they wait for the lock instead of working. Thread count is a design choice with real costs, not a free-speed dial.

**Pitfall 4: Believing a crash always takes the whole application down** — The tell: you see a process crash in the logs and assume the user-visible application is dead. Fix: it depends on whether the crash was in a thread or a process, and what recovery logic exists. A multi-process architecture (a browser, a microservice mesh) can survive individual process crashes if an orchestrator restarts them. A single-process multi-threaded app typically takes everything down when one thread hits an unrecoverable error. The boundary matters.

**Pitfall 5: Conflating concurrency with parallelism** — The tell: you say "I made it concurrent so it runs faster" or "only one core, so there's no concurrency." Fix: concurrency is program structure — do multiple tasks make progress in overlapping windows? Parallelism is simultaneous hardware execution. You can be concurrent on a single core (interleaved threads) and parallel without much concurrency (two cores running independent batch jobs). Performance depends on which bottleneck you address.

**Pitfall 6: Assuming the kernel can always contain thread damage** — The tell: "the OS will just kill the bad thread." Fix: the kernel terminates a *process* on a fatal signal like SIGSEGV; it has no way to surgically remove one thread and leave the process healthy — the memory corruption is already done by the time the fault is detected. Some runtimes (the JVM, the CLR) add their own isolation layer between application threads, but that is the runtime's work, not the kernel's. At the OS level, a fatal thread error is a fatal process error.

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

You now have the foundational picture: program vs. process, process vs. thread, the cost and benefit of each boundary, and what crash isolation really means. The natural next question: you said threads "run," but if there are more threads than CPU cores, how does that work? Whose turn is it? How long do they get?

That is what **Rung 2 — The Scheduler** answers. The scheduler is the kernel subsystem that decides, moment to moment, which thread gets the CPU. It maintains a ready queue of runnable threads, time-slices them (each gets a short turn called a quantum before being preempted), and uses priority to make fairness decisions. The scheduler makes the CPU-bound vs. I/O-bound distinction concrete: a CPU-bound thread never voluntarily gives up the CPU, while an I/O-bound thread spends most of its time blocked waiting for data, yielding the CPU to others. That distinction predicts whether adding threads will help performance.

A second thread to pull on: the mechanism behind process isolation — virtual memory — is its own fascinating story. Why can two processes both have a variable at address `0x7fff...something` without conflicting? Why can you allocate more virtual memory than physical RAM? Why does a fresh `fork()` not immediately double your memory usage? Those are the questions of **Rung 3 — Virtual Memory and Paging**. For now, treat isolation as a given; Rung 3 explains the machinery.

A third forward-reference: threads share file descriptors, and a file descriptor is not just for files — it is a handle to any kernel-managed I/O object: a socket, a pipe, a terminal. The "everything is a file" model is **Rung 5**, and it will make many confusing error messages suddenly legible.

**Read:** The classic treatment of this material is in *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau), freely available online. The chapters on Processes and Threads are the natural companion to this lesson.

**Practice:** Run the workflow in this lesson against three kinds of programs: a simple CLI tool (one process, one thread), a language runtime serving a workload (one process, multiple threads), and a program with process-level isolation (a browser, a database cluster, or a containerized microservice). Write a completed artifact for each. The differences will make the spectrum feel real.

**Bridge to Rung 2:** After completing your artifacts, stare at the thread counts. If a program has twenty threads but you have eight cores, how do all twenty make progress? That question is the door to the scheduler.

---

## Check yourself

1. A binary on disk and three running instances of it: how many PIDs, address spaces, and copies of the file exist?
2. Name the three things a thread owns privately, and three things all threads in a process share.
3. Thread A writes past the end of a heap buffer. Why does the crash often appear in thread B, and why can't the kernel just kill thread A?
4. A single-core machine runs a 10-thread web server. Is that concurrency, parallelism, both, or neither?
5. Why does Chrome use a process per tab instead of a thread per tab?

<details><summary>Answers</summary>

1. Three PIDs and three address spaces (one per process), but only **one** file on disk — the binary is read, not consumed, and holds no state.
2. Private: stack, program counter, register set. Shared: heap, globals (data/BSS), text segment, file descriptor table (also signal handlers, working directory).
3. The overwrite lands in valid process memory, so no hardware trap fires — the corruption spreads silently until some other thread dereferences the garbage. The kernel can only terminate the whole process on the eventual fatal signal; it cannot surgically remove one thread because the shared memory is already corrupted.
4. Concurrency only. The scheduler interleaves the threads so many requests are in progress at once, but with one core, no two threads ever execute at the same instant.
5. Fault isolation: a renderer segfault kills only that tab's process; the browser shell and other tabs have separate address spaces and survive. Threads sharing one address space would let one bad tab corrupt or crash the whole browser.

</details>

---

## TL;DR

- Program = inert file on disk (recipe). Process = running instance with live state (the meal being cooked).
- Process = address space + PID + fd table + at least one thread. The process holds resources; threads execute instructions.
- Each thread privately owns its stack, program counter, and registers; all threads share the heap, globals, code, and file descriptors.
- Threads vs. processes is categorical: processes get isolated address spaces (MMU-enforced), threads never do. "Lightweight" means cheap to create/switch, not safe.
- Cross-process memory violations trap immediately (SIGSEGV kills that one process); cross-thread corruption spreads silently and crashes an innocent thread later.
- The architecture spectrum trades ease of communication (threads win) against fault isolation (processes/machines win). No universal right answer.
- Concurrency = multiple tasks in progress (program structure). Parallelism = simultaneous execution (hardware). One core can be concurrent but never parallel.
- More threads is not free speed: it helps I/O-bound waiting, hurts CPU-bound work with no free cores, and can worsen lock-contended workloads.
- A fatal thread error is a fatal process error at the OS level; only multi-process designs (or runtime-level sandboxes) contain the blast radius.
