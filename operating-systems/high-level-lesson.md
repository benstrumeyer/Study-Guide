# Operating Systems for Developers — Reading What Your Code Asks the Machine

Most developers treat the operating system as an opaque floor: code goes in, behavior comes out, and the middle is mystery. That's exactly where Docker feels like sorcery, profilers produce numbers you can't interpret, and concurrency bugs feel like bad luck. This lesson dismantles the mystery in the order it was built — from what "running" even means, up through memory, I/O, and process lifecycle, to synthesizing it all into reading a live machine. After level 10 you'll be able to look at a misbehaving containerized service and diagnose it layer by layer instead of guessing. This is not kernel development — it's learning to read what your code asks the machine, using tools like `top`, `ps`, `/proc`, `strace`, and `lsof`.

**How to use this lesson:** Read it top to bottom — each level assumes the vocabulary of the ones before it. After each level, try to explain its capability out loud before moving on; that's the skill the level rubric expects. Use the glossary at the end as a quick-reference when a term resurfaces.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain processes vs. threads and why crashes are contained differently in each |
| 2 | Beginner | Classify workloads CPU-bound vs I/O-bound; explain the scheduler's illusion of simultaneity |
| 3 | Novice | Read VSZ vs RSS; explain virtual memory, paging, and over-commit |
| 4 | Novice | Know where variables live (stack/heap/data/text) and diagnose leaks/overflows |
| 5 | Intermediate | Understand file descriptors, redirection, and `EMFILE` exhaustion |
| 6 | Intermediate | Read `strace` output; know the user/kernel boundary and canonical syscalls |
| 7 | Advanced | Explain signals, graceful shutdown, zombies, and PID 1 responsibilities |
| 8 | Advanced | Choose an IPC mechanism; handle backpressure and partial reads/writes |
| 9 | Expert | Explain blocking vs non-blocking I/O, epoll/kqueue, and the C10k problem |
| 10 | Master | Synthesize all of the above into a live diagnostic runbook, including containers |

---

## Level 1 — Processes, Threads, and What "Running" Means

**Capability:** Given a running program, say how many processes and threads it involves, point to where its memory is isolated, and explain why a crash in one process doesn't take down an unrelated one.

**Cluster:** Execution units and memory isolation — program vs. process, thread, address space, memory isolation, concurrency vs. parallelism, scheduler (preview), context switch (preview).

### Teaching

A program is an inert file on disk — an ELF binary on Linux, say — containing instructions and metadata. It has no PID, consumes no RAM, and can't crash: it's a recipe, not a meal. A **process** is what the kernel creates when you run that program: it allocates a process-table entry (PID, parent PID, state), sets up a private virtual address space (text/code, data/BSS, heap, stack — detailed in Level 4), gives it a file descriptor table pre-populated with fds 0/1/2 (Level 5), and starts at least one thread of execution. So: process = address space + PID + fd table + at least one thread. Multiple processes can run the same binary simultaneously with completely independent state — ten engineers running `python3` get ten independent processes.

A **thread** is a flow of execution inside a process. Each thread owns three things exclusively: its own program counter (which instruction it's on), its own stack (local variables, call frames — Level 4), and its own register set. Everything else in the process — heap, globals, file descriptor table, signal handlers — is *shared* across all threads. This sharing is the whole power and the whole danger of threads: cheap communication (write to a shared variable, every thread sees it), but zero protection (any thread can corrupt shared state, and the kernel can't surgically remove one bad thread — memory corruption is already done by the time a fault is detected, so a fatal thread error is a fatal *process* error).

**Isolation** is the defining property of a process, not a thread. When a process accesses unmapped memory (a null pointer, walking off an array), the MMU raises a page fault the kernel resolves as SIGSEGV, terminating *that process only* — others are completely unaffected, because their virtual address spaces are separate (mechanism detailed in Level 3). Contrast a thread: when it corrupts shared memory, there's no hardware trap — the address is valid, just wrong — so the corruption propagates silently until an unrelated thread dereferences the garbage later. The crash report blames the victim, not the perpetrator.

Think of it as a spectrum of isolation vs. ease-of-communication: single-threaded (no concurrency, dead simple) → multi-threaded single-process (fast shared-memory cooperation, but one thread's bug can take everyone down — the classic thread-per-connection server) → multi-process single-machine (Chrome puts each tab in its own process so a renderer crash doesn't kill the browser, but IPC — Level 8 — is needed to communicate, and spawning is heavier) → distributed across machines (full isolation, but coordination costs network round-trips). There is no universally right boundary; it's an architectural tradeoff every time.

Two terms often conflated: **concurrency** means multiple tasks are *in progress* over overlapping time (a single-core scheduler interleaving threads is concurrent), while **parallelism** means tasks are *literally executing simultaneously* on separate hardware cores. You can have concurrency without parallelism (one core, many threads taking turns) and, in principle, parallelism without much concurrency. More threads doesn't automatically mean more speed — that's the scheduler's story, next.

**Prove it:** For a real running program, use a process viewer (`htop`/`ps aux`/Task Manager) to count its processes and threads, note VSZ/RSS if visible, and write one paragraph on where its memory is isolated vs. shared and what that implies for crash blast-radius.

---

## Level 2 — The Scheduler: How One CPU Runs Many Things

**Capability:** Classify a workload CPU-bound or I/O-bound, predict whether more threads than cores helps or hurts, and explain why a sleeping process burns no CPU but still holds memory.

**Cluster:** Time-slicing, context switches, process states, CPU-bound vs. I/O-bound, preemption, cooperative scheduling, priorities/niceness, load average.

### Teaching

A single CPU core executes exactly one instruction stream at a time. The illusion that your laptop runs a browser, music player, and compiler "simultaneously" comes from the **scheduler** rapidly rotating threads through the core in slices (**time slices**/quanta, typically low milliseconds) — switching faster than you can perceive.

Every thread is in one of three states. **Running**: actually on a core, making progress (at most N threads running at once on N cores). **Ready**: able to run, just waiting its turn in the **ready queue**. **Blocked/sleeping**: waiting for something external — disk I/O, a network packet, a lock, a timer — and *not* competing for CPU at all; the scheduler won't even consider it until the event fires. A blocked thread consumes zero CPU, but its memory (stack, heap allocations, open fds) sits quietly in RAM the whole time — this is exactly why a server holding thousands of idle connections can sit at near-zero CPU while still using real memory (a fact that becomes central in Level 9).

```mermaid
stateDiagram-v2
    Ready --> Running: scheduler picks it
    Running --> Ready: time slice expires (preempted)
    Running --> Blocked: waits on I/O, lock, or timer
    Blocked --> Ready: awaited event fires
```

**A thread only consumes CPU while Running; a Blocked thread costs RAM (stack, fds) but zero CPU, and re-enters the Ready queue only when its event fires.**

Modern OS schedulers are **preemptive**: a hardware timer interrupt fires at regular intervals, and the kernel forcibly evicts the running thread — mid-loop, mid-function, without consultation — to let something else run. This contrasts with **cooperative scheduling**, where a thread runs until it voluntarily yields; a misbehaving thread can then starve everyone else. JavaScript's event loop is cooperative in exactly this sense: your callback runs to completion before the next one starts, which is why "don't block the event loop" is a cardinal rule (fully explored in Level 9).

A **context switch** — saving the outgoing thread's registers/program counter and restoring the incoming thread's — is not free. The raw mechanics take microseconds, but the *indirect* costs (evicting useful data from CPU caches, flushing the TLB, disrupting branch predictors) are often larger. Switch too rarely and responsiveness suffers; switch too often and you spend more time shuffling state than doing work — this is **thrashing** when you oversubscribe CPU-bound threads.

The single most practically useful idea here: **CPU-bound vs I/O-bound**. CPU-bound work (compression, crypto, sorting) spends nearly all its time executing instructions — the thread is almost always running, rarely blocked. I/O-bound work (a web server awaiting a DB response) spends nearly all its time blocked, waking briefly to process a small amount then blocking again. The threading rule follows directly: for CPU-bound work, useful parallelism tops out at the number of physical cores — more threads than that just adds context-switch overhead and can make throughput *worse*. For I/O-bound work, you can run far more threads than cores, because blocked threads cost nothing — limited mainly by memory (each thread needs a stack) rather than CPU.

> **Common misconception:** "More threads = more speed." For CPU-bound work, threads beyond the core count add only context-switch and cache-eviction overhead — throughput can go *down*. Extra threads pay off only when most of them are blocked.

**Niceness/priority** lets you hint to the scheduler that a process is less urgent (`nice -n 19` on Linux, range -20 to 19) — useful for deprioritizing background batch work. **Load average** counts threads in the running-or-uninterruptible-sleep state over 1/5/15 minutes; it doesn't distinguish CPU saturation from I/O saturation — a high load with low CPU% and high iowait means I/O is the bottleneck, not compute (Amdahl's Law intuition: a serial bottleneck caps your speedup no matter how much you parallelize the rest).

**Prove it:** Classify three real workloads as CPU-bound or I/O-bound, predict for each whether more threads than cores helps or hurts, and confirm by watching CPU utilization and observing what "blocked" time actually looks like.

---

## Level 3 — Virtual Memory and Paging

**Capability:** Explain the difference between VSZ and RSS in `top`, say why VSZ can be huge without consuming much RAM, and describe what a page fault does.

**Cluster:** Address translation, pages, page tables, the MMU, page faults (minor/major), over-commit, swapping, copy-on-write, VSZ vs RSS.

### Teaching

Every process is told a comforting lie: that it owns a vast, private, contiguous slice of memory. In reality, the kernel plus a hardware unit called the **MMU** (Memory Management Unit) translate every **virtual address** your code uses into a scattered **physical address** in RAM, via a per-process **page table**, in fixed-size chunks called **pages** (almost universally 4 KB). This translation — **address translation** — happens on *every* memory access, transparently. Two processes can both use virtual address 0x400000 and land in completely different physical RAM, because each has its own page table. This is the actual mechanism behind the memory isolation promised in Level 1.

A page table entry stores not just the physical frame number but permission bits (read/write/execute) and a *present* bit. When the present bit is zero, the MMU raises a **page fault** — not an error, a signal to the kernel: "handle this." Three outcomes: a **minor fault** (the page just isn't mapped yet — e.g. first touch after `malloc`; the kernel zero-fills or finds it, costs ~a microsecond, and is completely normal, happening thousands of times per process); a **major fault** (the page exists but isn't in RAM — it's on swap or an unread part of a memory-mapped file; the kernel must do a disk read, orders of magnitude slower); or the access is genuinely illegal (unmapped, or violates permissions), producing **SIGSEGV** — the segmentation fault from Level 1, now explained mechanically.

```mermaid
flowchart TD
    A[Memory access] --> B{Present bit set?}
    B -- yes --> C[MMU translates, access proceeds]
    B -- no --> D{Why is it absent?}
    D -- "mapped but never touched" --> E["Minor fault: kernel maps/zero-fills a page (~microsecond, normal)"]
    D -- "evicted to swap / file page not read yet" --> F["Major fault: disk read (orders of magnitude slower)"]
    D -- "not mapped, or permission violated" --> G[SIGSEGV — process terminated]
```

**Every page fault takes one of three exits: minor (cheap, routine), major (disk-slow — the thing to hunt when a machine swaps), or SIGSEGV (a genuine bug).**

This indirection buys **over-commit**: the kernel happily grants virtual address space far exceeding physical RAM, promising to materialize pages only when actually touched (**demand paging**). A `malloc(1 GB)` call doesn't zero out a gigabyte — it just updates bookkeeping. This is why programs that reserve big buffers but use a fraction pay almost nothing physically. The risk: if the system has promised more than it can ever deliver and processes actually touch what they were promised, the kernel's last resort is the **OOM killer**, which selects and terminates a process to reclaim memory.

**Swapping** is what happens when RAM fills: the kernel evicts cold pages to a disk-backed swap area, clearing the present bit; accessing that page again is a major fault requiring a disk read. Occasional swapping is coping; continuous swapping (**thrashing**) is a death spiral — evict, immediately fault back, evict something else, immediately fault back — that collapses effective throughput near zero.

**Copy-on-write (COW)** is the elegant payoff of this indirection: when `fork` creates a child (Level 7), the kernel doesn't copy the parent's memory — it marks the shared physical pages read-only in both page tables. Only when either side *writes* does the kernel copy that single page, giving the writer a private copy. This makes `fork` cheap, especially when followed immediately by `execve`.

For reading the numbers: **VSZ (virtual size)** is the total size of a process's virtual address space — everything mapped, whether touched or not, including shared library code and reserved-but-untouched heap. It can be huge (a JVM showing 4–8 GB VSZ on a 16 GB machine) and this is almost always benign. **RSS (resident set size)** is the physical RAM actually backing the process right now — the number that matters for memory pressure — though RSS double-counts shared pages across processes (a more accurate but less commonly used metric, PSS, divides shared pages proportionally). The gap between VSZ and RSS is usually large and usually fine; panic about *RSS* growing unboundedly, not VSZ being large.

> **Common misconception:** A huge VSZ means a memory leak. VSZ is address-space *promises* (reserved, shared, untouched); only RSS is physical RAM. A leak's fingerprint is RSS trending upward over time, not a large VSZ snapshot.

**Prove it:** Read a process's VSZ and RSS from `top` or `/proc/<pid>/status`, explain why they differ, describe what a page fault does, and reason about what happens to performance if the machine starts swapping under memory pressure.

---

## Level 4 — The Stack, the Heap, and Where Your Variables Live

**Capability:** Given a small program, say which values live on the stack vs heap, explain what happens to each at function return, and describe one realistic leak and one stack overflow.

**Cluster:** Address-space regions (text/data/BSS/heap/stack), the call stack and stack frames, dynamic allocation, garbage collection, memory leaks, fragmentation, escape analysis.

### Teaching

Inside the virtual address space from Level 3, memory is organized into distinct regions. The **text/code segment** holds compiled instructions, read-only, and is typically shared physically across processes running the same binary. The **data segment and BSS** hold global/static variables — initialized ones in data, zero-initialized ones in BSS — fixed in size once the program starts. The **heap** grows upward from just above data/BSS: an expandable region the runtime allocator manages for dynamic allocation. The **stack**, one per thread, grows downward from high addresses: it holds function call frames and is managed automatically.

Every function call pushes a **stack frame** holding arguments, local variables, the return address, and saved registers; every return pops it. This is why **local variables cease to exist the moment their function returns** — the memory isn't zeroed, just no longer considered in-use, and the next call will overwrite it. Returning a pointer to a stack local produces a **dangling pointer**: reading it later reads garbage, or worse, the next function's data. A **stack overflow** happens when the stack — a fixed-size region, not elastic like the heap — is exhausted, typically by unbounded/deep recursion or oversized local arrays; the OS delivers SIGSEGV when the stack pointer touches an unmapped guard page.

The **heap** is for data whose lifetime doesn't cleanly follow function-call boundaries. In manual-memory languages (C/C++), you `malloc`/`free` explicitly; the allocator tracks free blocks and can suffer **fragmentation** — enough total free space, but no single block large enough for a new request, because live allocations are scattered among small gaps. In garbage-collected languages (Java, Go, Python, JS), a collector traces reachability from roots and frees the unreachable — eliminating use-after-free and most manual-management bugs, but *not* all leaks: a **memory leak** in GC-land is a **retained reference** — a cache, listener list, or closure that keeps something reachable long after it's logically dead. "The GC will handle it" is only true for objects with no live reference.

A crucial architectural fact: calling `malloc` almost never touches the kernel. The runtime obtained a large chunk of address space up front (via `brk` or `mmap` — syscalls properly introduced in Level 6) and sub-allocates it itself in user space. This is why allocation is fast, why `free()` doesn't instantly shrink RSS (the allocator keeps freed memory in its own pool for reuse rather than paying a syscall to return it), and why RSS can stay high after your program logically released objects — that's not automatically a leak; check the *trend* over time, not one snapshot.

Where a variable actually lands isn't purely "locals-on-stack, dynamic-on-heap" in every language: **escape analysis** (notably in Go) lets a compiler determine whether a pointer to a local ever "escapes" the function; if not, it can live on the stack even though the code looks like a heap allocation. The universal principle regardless of language: think about lifetime first — data that must outlive the current call frame needs the heap (or equivalent persistent storage); data that lives and dies within the call is ideal on the stack.

**Prove it:** For a small program, annotate which values live on stack vs heap, trace what happens to each across a call/return, and describe one concrete way it could leak heap memory and one way it could overflow the stack.

---

## Level 5 — File Descriptors and the "Everything Is a File" Model

**Capability:** Given a server crashing with "too many open files," explain what a file descriptor is, what likely exhausted the table, where to look, and how the limit is set.

**Cluster:** The fd table, open-file descriptions, standard streams, redirection/piping, file offsets, EMFILE/ENFILE, fd inheritance across exec.

### Teaching

A **file descriptor (fd)** is a small non-negative integer — a coat-check ticket — that a process uses to reference an open kernel resource: a file, a socket, a pipe, a terminal, a device. The genius is uniformity: `read`/`write`/`close` work identically regardless of what's behind the number, which is what Unix people mean by "everything is a file." Two levels of indirection matter: a per-process **file descriptor table** maps small integers to pointers, and those pointers reference **open-file descriptions** in the kernel, which record the actual resource, the current **file offset**, and access flags. Multiple fds — even across processes, after `fork` or `dup2` — can point to the *same* open-file description and therefore share an offset; this is exactly how pipes and `2>&1` work.

Every process starts with three fds by convention: **fd 0 (stdin)**, **fd 1 (stdout)**, **fd 2 (stderr)**. A subtlety that trips up nearly everyone: stdout is typically buffered (fully when piped/redirected, line-buffered to a terminal) while stderr is typically unbuffered — so if a program crashes before flushing, the last chunk of stdout output can simply vanish while stderr appears fine.

**Redirection and piping are pure fd-table rewiring done before `exec`**, not runtime interception. `myprogram > output.txt` works by the shell forking, opening the file to get some fd, calling `dup2(that_fd, 1)` to copy the open-file description into slot 1 (replacing the terminal), closing the temporary fd, then `execve`-ing the program — which never knows fd 1 isn't a terminal. `2>&1` duplicates fd 1 into fd 2 (order matters: `> file 2>&1` differs from `2>&1 > file`). A shell pipe `|` creates a kernel pipe (two fds), `dup2`s the write end into the left program's fd 1 and the read end into the right program's fd 0 (fully detailed in Level 8).

The fd table is finite: **RLIMIT_NOFILE** (`ulimit -n`) sets a per-process soft limit (raisable up to a hard limit) and there's a rarer system-wide limit too. Exceeding the per-process limit fails new opens with **EMFILE**; exceeding the system-wide ceiling gives **ENFILE**. A long-running server that opens connections/files and forgets to close them **leaks fds** — often gradually, across error paths that `return` early without cleanup — until it eventually hits the wall. Diagnosis: `lsof -p <pid>` or `ls /proc/<pid>/fd` to inventory what's open, compared against the limit; watch the count trend over time rather than a single snapshot.

Fds **survive `execve` by default** — a child inherits all open fds, not just 0/1/2, unless you explicitly `close()` them first or open with **O_CLOEXEC**, which tells the kernel to auto-close on exec. Forgetting this can leak sensitive sockets or files into unrelated child processes.

**Prove it:** Inspect a running process's open fds, identify what each standard stream points to, demonstrate a redirection, and explain in writing how a descriptor leak leads to "too many open files" and where you'd look to find it.

---

## Level 6 — Syscalls: The Only Door Between Your Code and the Kernel

**Capability:** Given `strace` output, narrate what a program is doing at the OS level, identify a failing syscall by its errno, and conclude whether slowness is "too many syscalls" or "one slow syscall."

**Cluster:** User/kernel boundary, mode switch, canonical syscalls, `strace`, errno values.

### Teaching

Your program runs in **user space** with no direct authority over hardware, other processes, or the network — this boundary, enforced by the CPU hardware itself (privilege rings; ring 3 for user code, ring 0 for the kernel), is the entire security and stability model. Any privileged operation — reading a file, sending network bytes, allocating memory from the OS, creating a process — requires a **system call (syscall)**: your code executes a special instruction that triggers a **mode switch** into kernel space, the kernel validates and performs the operation, then switches back. A syscall costs meaningfully more than a plain function call — hundreds of nanoseconds to microseconds versus a few nanoseconds — because of the mode switch, register save/restore, and potential scheduling decisions in between.

The canonical syscalls cluster into families you'll recognize from earlier levels. **I/O family** (Level 5's fds in action): `open`/`read`/`write`/`close`, `lseek`, `stat`/`fstat`. **Memory family** (Levels 3–4): `mmap` (maps virtual address space, optionally file-backed — the mechanism behind large heap allocations and dynamic linking), `munmap`, `brk`/`sbrk` (adjusts the heap boundary — historically used by `malloc`), `mprotect` (changes page permissions — how COW pages become writable). **Process family** (forward reference to Level 7): `fork`, `execve`, `wait4`/`waitpid`, `clone` (the general primitive behind threads — a `pthread` is a `clone` with shared-memory flags), `exit_group`. **Networking family** (forward reference to Level 8): `socket`, `connect`, `bind`, `listen`, `accept`, `send`/`recv`.

Programs sit on a spectrum of syscall usage. **Pure-compute** programs (sorting an in-memory array) make almost none — if slow, the fix is algorithmic, not syscall-related. **Chatty I/O** programs make an enormous number of tiny syscalls (writing one byte at a time), where per-call mode-switch overhead dominates — the fix is **buffering**: accumulate data in a user-space buffer and make one large `write()` instead of thousands of tiny ones (which is exactly what `stdio`/language I/O libraries do by default, and why syscall counts often don't match your application-level call counts). **Blocked-in-one-syscall** programs make few calls, but one of them takes a long time because it's waiting on something external — the fix is asynchrony or faster hardware, not batching. Diagnosing which regime you're in is the core skill this level unlocks.

**`strace`** (via the kernel's `ptrace` mechanism) intercepts every syscall a process makes and prints it: `syscall_name(args) = return_value`. A failure shows `-1` plus an **errno** name — the universal POSIX failure vocabulary. Know these on sight: **ENOENT** (no such file/directory — bad path), **EACCES** (permission denied), **EAGAIN/EWOULDBLOCK** (non-blocking call would have blocked — "try again," central to Level 9), **EMFILE/ENFILE** (fd exhaustion, from Level 5), **EPIPE** (wrote to a pipe/socket with no reader — pairs with SIGPIPE, Level 7), **EINTR** (interrupted by a signal — usually retry). Useful flags: `strace -c` (summary table: which syscall dominates time and count — instantly tells you "many small calls" vs "one slow call"), `strace -T` (per-call timing), `strace -e trace=file|network` (filter noise), `strace -f` (follow forks), `strace -p PID` (attach live). Caution: `strace` can slow a hot process by 10x or more — never leave it attached to production without understanding that cost; prefer `strace -c` or eBPF-based tools for lighter-weight tracing.

**Prove it:** Run `strace` on a small program, narrate its OS-level behavior, find a failing syscall and read its errno, and conclude whether any slowness is "too many syscalls" or "one blocking syscall."

---

## Level 7 — Signals and the Process Lifecycle

**Capability:** Explain why `docker stop` sends SIGTERM then SIGKILL, why PID 1 in a container needs to handle signals and reap children, and how a graceful-shutdown handler should be structured.

**Cluster:** Asynchronous signals, catchable vs. uncatchable, `fork`/`execve`/`wait`, zombies, orphans, async-signal-safety, graceful shutdown, PID 1.

### Teaching

A **signal** is an asynchronous notification the kernel (or another process) delivers to a process — it can arrive at almost any instant, hijacking the instruction stream, unlike a normal synchronous request your code polls for on its own schedule. The vocabulary you need cold: **SIGINT** (Ctrl-C; default terminates, catchable), **SIGTERM** (the polite "please stop," `kill`'s default, catchable — the foundation of graceful shutdown), **SIGKILL** (signal 9, delivered directly by the kernel, **cannot be caught, blocked, or ignored** — an architectural guarantee so a rogue process can always be ended), **SIGSTOP/SIGCONT** (pause/resume, SIGSTOP also uncatchable — the basis of shell job control), **SIGHUP** (originally "terminal hung up," repurposed by daemons as "reload config"), **SIGCHLD** (a parent's notification that a child changed state — default is ignore, but servers catch it to reap zombies), **SIGSEGV** (illegal memory access, from Level 3), **SIGPIPE** (writing to a pipe/socket whose reader is gone — default terminates, which is why long-running servers typically ignore it and check the `EPIPE` return value instead, from Level 6). Every signal has a default action if unhandled (usually terminate, sometimes ignore or core-dump), and can be given a custom handler or explicitly ignored — except SIGKILL/SIGSTOP, which bypass all of that, including a per-thread signal mask you can otherwise use to block signals during critical sections.

A profound and easy-to-miss constraint: **signal handlers execute asynchronously and can interrupt anything**, including a `malloc` call mid-execution holding an internal lock — if your handler also calls `malloc`, you can deadlock or corrupt the heap. POSIX defines a short list of **async-signal-safe** functions (raw `write`, `_exit`, `signal`, `kill`, a handful more); `malloc`, `printf`, and `stdio` in general are *not* on it. The safe pattern: a handler sets a `volatile sig_atomic_t` flag and returns immediately; your main loop polls the flag and does the real work in normal, unconstrained code.

The **process lifecycle**: `fork()` clones the calling process (child gets return value 0, parent gets the child's PID; memory is shared copy-on-write per Level 3, so `fork` is cheap especially before an immediate `execve`). `execve()` replaces the process's memory image with a new program — same PID, same open fds (unless O_CLOEXEC), everything else replaced. This `fork`+`exec` dance is the universal Unix recipe for launching a child. When a process calls `exit`, it doesn't vanish instantly — the kernel retains a stub (PID, exit status) so the parent can collect it; until collected, the dead process is a **zombie** (`Z` state in `ps`, `<defunct>`). The parent calls **`wait`/`waitpid`** to **reap** it, removing the table entry. A parent that never reaps accumulates zombies, eventually exhausting PID space. An **orphan** is the mirror case: the parent exits first, and the kernel automatically reparents the child to **PID 1** (the init process), whose job includes eventually reaping such orphans.

```mermaid
stateDiagram-v2
    [*] --> Running: fork()
    Running --> Running: execve() — same PID, new program image
    Running --> Zombie: exit()
    Zombie --> [*]: parent calls wait()/waitpid() (reaped)
    note right of Zombie
        If the parent died first, the kernel
        reparents the child to PID 1,
        which must do the reaping.
    end note
```

**A dead process lingers as a zombie until someone calls `wait` — reaping is the parent's job, and PID 1 inherits it for orphans.**

> **Common misconception:** You can `kill -9` a zombie. You can't — it's already dead; the `Z` entry is just an uncollected exit status. The fix is to make the *parent* reap (or kill the parent so PID 1 inherits and reaps).

This is where containers stop being magic: `docker stop` sends SIGTERM, waits a grace period, then sends SIGKILL if the process hasn't exited — so a well-behaved service traps SIGTERM, stops accepting new work, drains in-flight requests with a bounded timeout, releases resources in dependency order, and exits. Because the first process in a container is **PID 1**, it inherits special kernel treatment: the default action for SIGTERM delivered to PID 1 is to be *ignored* unless a handler is explicitly registered (the kernel assumes PID 1 is an init system) — so an app running naively as PID 1 simply won't respond to `docker stop` until the grace period expires and SIGKILL lands. PID 1 must also reap any orphans reparented to it or zombies will accumulate inside the container. The fix in practice: use `exec` as the last line of an entrypoint script (so the app itself becomes PID 1, receiving signals directly) or use a minimal init like `tini`/`dumb-init` (`docker run --init`) that forwards signals and reaps for you.

**Prove it:** Write (or describe) a graceful-shutdown handler that traps SIGTERM, drains in-flight work, and exits — then explain why SIGKILL can't be trapped, what a zombie is, and why PID 1 in a container has special signal/reaping responsibilities.

---

## Level 8 — Pipes, Sockets, and Inter-Process Communication

**Capability:** Given a multi-process design, choose an appropriate IPC mechanism, justify it against alternatives, and explain how backpressure and partial reads/writes will be handled.

**Cluster:** IPC mechanisms and tradeoffs, shell pipelines, backpressure, partial reads/writes, message framing.

### Teaching

Isolated processes (Level 1) are safe but useless if they can't cooperate, so the OS offers a spectrum of communication mechanisms, each trading directionality, throughput, and required trust for simplicity. **Anonymous pipes** are created with `pipe()`, returning two fds (read end, write end) backed by a kernel ring buffer — this is literally the fd machinery from Level 5, just with a pipe as the resource. They only work between **related processes**, because the only way to share the fds is inheritance across `fork`. **Named pipes (FIFOs)** behave identically once open but exist as filesystem paths (`mkfifo`), so unrelated processes can rendezvous by opening the same name; opening a FIFO blocks until both ends are present.

**Unix domain sockets** are bidirectional, addressed by a filesystem path, and share the exact same `read`/`write`/`send`/`recv` API as network sockets — meaning everything you learn here applies directly to networking. They're extremely common for same-host IPC (PostgreSQL, Docker's daemon socket) because they're faster than TCP loopback and, crucially, respect filesystem permissions rather than opening a network port. **Network sockets** use the same API across a network interface (`AF_INET`/`AF_INET6` vs. `AF_UNIX`); for same-host IPC they're usually the wrong choice due to TCP/IP overhead and exposed ports. **Shared memory** is the fastest mechanism — zero copies, since both processes map the same physical pages directly — but the kernel provides no synchronization; you must coordinate with mutexes/semaphores yourself, and getting that right (including crash recovery of a lock held by a dead process) is genuinely hard. **Signals** (Level 7) are the degenerate case: zero-payload pure notification, useful only when no data needs to transfer.

The shell pipeline `a | b | c` is these primitives made concrete: the shell calls `pipe()` twice, `fork()`s three children, and in each uses `dup2()` to rewire the fd-table slots so stdin/stdout point at the pipe ends instead of the terminal, then `execve()`s each program — which never knows it's connected to a pipe rather than a terminal. This is the exact mechanism from Level 5's redirection section, chained.

Two realities dominate correct IPC code. First, **backpressure**: every buffered channel is finite, so if the reader is slower than the writer, the writer eventually blocks on `write()` — this is *flow control by design*, not a bug, and ignoring it either deadlocks (classic case: two processes each writing a full pipe while refusing to drain the other direction — neither can proceed) or lets memory balloon unboundedly. With non-blocking I/O, a full buffer instead returns **EAGAIN** immediately, making backpressure your explicit problem: buffer locally, drop, or propagate the slowdown upstream. Second, **partial reads and partial writes**: a stream (pipe, TCP socket) is a byte stream with **no inherent message boundaries** — a single `read()` may return fewer bytes than requested, and `write()` may accept fewer than offered, with no error. Correct code always loops until the desired amount is transferred (or EOF/error), and never assumes a `read()` returns one "message." Since the stream itself carries no boundaries, you must impose **message framing** yourself: length-prefix (send a fixed-size header stating body length), delimiter (newline, null byte — fragile if the delimiter can appear in content), fixed-size messages, or a self-describing format (HTTP's `Content-Length`).

**Prove it:** For a multi-process design (a worker pool, a sidecar, or a shell pipeline), choose an IPC mechanism and justify it against the alternatives, then describe how your code handles backpressure from a slow reader and partial reads/writes on the stream.

---

## Level 9 — I/O Models: Blocking, Non-Blocking, and Event Loops

**Capability:** For a server holding tens of thousands of mostly-idle connections, explain why thread-per-connection fails, how an epoll event loop serves them with a few threads, and what workload would still stall the loop.

**Cluster:** Blocking vs. non-blocking I/O, readiness multiplexing (select/poll/epoll/kqueue), the event loop, the C10k problem, hidden thread pools, "don't block the event loop."

### Teaching

When a program asks to read from a socket with no data yet, something has to give. In **blocking I/O**, the calling thread sleeps (the "blocked" state from Level 2) until data arrives — simple to reason about, but it ties up one thread per in-flight operation, and each thread costs a stack (a megabyte or more by default) plus scheduler overhead (Levels 2 and 4). In **non-blocking I/O** (`fcntl(fd, F_SETFL, O_NONBLOCK)`), the call returns immediately — with data if ready, or with **EAGAIN/EWOULDBLOCK** (Level 6) if not — but naively looping on that alone just busy-spins a thread at 100% CPU doing no useful work, arguably worse than blocking.

The breakthrough is **readiness multiplexing**: hand the kernel a whole set of fds and ask "wake me when any of these is ready," then actually sleep until that happens. **`select`** is the oldest — a bitmask of fds, limited to roughly 1024 fd numbers (`FD_SETSIZE`), and it must rescan the entire set every call (O(n)). **`poll`** removes the fd-number limit using an array of `pollfd` structs, but is still O(n) per call — the kernel scans everything every time even if only a few fds are active. **`epoll`** (Linux) fixes this: you register interest once per fd with `epoll_ctl()` (O(1)), and `epoll_wait()` returns *only the fds that actually became ready* (O(k), where k is the ready count, not the total watched) — for ten thousand connections with ten active at once, that's ten units of work, not ten thousand. **`kqueue`** (BSD/macOS) plays the identical role with a different API; Windows has IOCP, which is completion-based rather than readiness-based but achieves the same scale.

An **event loop** wraps this into a programmable pattern: register fds with callbacks, call `epoll_wait()` (sleep efficiently), dispatch the callback for each fd that fired, repeat. This is the engine behind nginx, Node.js/libuv, and async runtimes generally. One thread can now shepherd thousands of idle connections at negligible cost — each costs roughly a fd table entry and a small kernel-side registration, not a whole thread and stack.

This directly explains the historical **C10k problem**: a thread-per-connection server trying to hold ten thousand mostly-idle connections collapses under memory (ten thousand stacks) and scheduling overhead (constant context-switching among threads that mostly have nothing to do), while an epoll-driven event loop handles the same load on a handful of threads, because idle connections cost almost nothing when they aren't tying up a thread.

But there is no free lunch, and knowing *where the work actually hides* separates understanding from cargo-culting. "Async" I/O still bottoms out in the kernel doing the same real work (copying bytes, waking the process); the difference is your thread isn't frozen waiting for it. Some operations genuinely can't be made readiness-based on most systems — regular file I/O (epoll reports a file fd as always "ready," which isn't meaningful) and synchronous DNS resolution (`getaddrinfo`, which can take hundreds of milliseconds) — so runtimes quietly push these onto a **hidden thread pool** (libuv defaults to four threads) behind the async-looking API. That pool has finite size and can itself become a bottleneck under concurrent load.

The **cardinal rule**: an event loop is cooperative, not preemptive (recall Level 2) — it cannot forcibly interrupt a running callback. One CPU-heavy callback that doesn't return (a big JSON parse, a synchronous crypto call, a regex with catastrophic backtracking) freezes *every* connection the loop is serving for the duration. `await`/async syntax does not protect you here — awaiting a synchronous CPU-bound function still runs it to completion on the loop thread.

> **Common misconception:** `async`/`await` makes code concurrent-safe or offloads work. It only yields at genuine I/O suspension points; synchronous CPU-bound code inside an async function still monopolizes the loop thread until it finishes. The fix is to explicitly offload: dispatch to a worker thread pool (appropriate for medium CPU-bound work), a separate worker process (for heavy or memory-intensive work, avoiding GC interference, using IPC from Level 8 to communicate back), or partition the architecture so a dedicated service handles compute-heavy work while the event-loop service only aggregates and routes I/O.

**Prove it:** For a server holding tens of thousands of mostly-idle connections, explain why thread-per-connection fails, how an epoll-based event loop serves them with a few threads, and identify a CPU-heavy callback that would still stall the loop and how you'd offload it.

---

## Level 10 — Reading the Machine: Synthesizing the Whole Stack

**Capability:** Given a misbehaving containerized service, write a layer-by-layer diagnostic runbook — which tool reveals which fact — ending with ranked likely root causes and the evidence that confirms each.

**Cluster:** Tool-driven diagnosis, `/proc`, containers as namespaces + cgroups, OOM and CPU throttling.

### Teaching

The summit isn't a new mechanism — it's the fusion of the previous nine into a disciplined diagnostic method: form a hypothesis, pick the *one* measurement that would confirm or kill it, take it, and iterate — like a physician taking a pulse before ordering a CT scan, not the reverse. Jumping straight to `strace` on a hunch, before checking `top`, wastes time and (in production) risks doing real harm.

The tools map directly onto the ladder. **`top`/`htop`** reads Levels 2–3: %CPU near 100% with low iowait means CPU-bound; RSS climbing steadily over hours is the fingerprint of a leak; VIRT/VSZ being huge with modest RSS is normal and not a leak signal; load average tracks run-queue depth, not CPU utilization, so high load with low CPU% points to I/O congestion, not compute. **`ps`** and **`/proc/<pid>/`** read Levels 1 and 3: the state letter compresses the scheduler model — `R` running/ready, `S` interruptible sleep (normal resting state), `D` **uninterruptible sleep** (blocked inside an uninterruptible kernel operation, almost always disk/NFS — can't even be SIGKILLed until the operation finishes; sustained `D` state means the storage layer is stalled, not the application), `Z` zombie (Level 7), `T` stopped. `/proc/<pid>/status`, `/proc/<pid>/maps`, `/proc/<pid>/smaps` (per-region PSS and Private_Dirty — the true owned-and-modified cost, versus RSS which includes shared library pages), and `/proc/<pid>/limits` (RLIMIT_NOFILE, from Level 5) round out the ground truth. **`lsof`** and `/proc/<pid>/fd` read Level 5 directly: count vs. limit predicts an imminent EMFILE. **`strace`** reads Level 6: attach briefly (never leave it running on a hot production process — the `ptrace` overhead can be lethal), using the flags from Level 6 (`-c` summary, `-T` per-call timing, `-e trace=` filters).

A symptom-to-rung translation table for quick triage: CPU% near 100% with low iowait → Level 2 (CPU-bound), check `top`. RSS growing steadily → Levels 3–4 (leak), check RSS trend then `smaps`. Many processes in `D` state with high iowait → Levels 2/6 (blocked in a storage syscall), check `iostat` and `strace -T`. Fd count near the limit → Level 5, check `lsof`/`/proc/<pid>/limits`. Hundreds of zombies → Level 7 (parent not reaping), check `ps` for `Z` and `pstree` for the parent. Swap in use → Level 3, check `vmstat` si/so. Unexpected signal-9 exit → OOM kill, check `dmesg | grep -i oom`. Won't respond to SIGTERM → Level 7 signal/PID-1 problem.

The final demystification: **a Linux container is not a lightweight VM — it is ordinary processes** (Level 1 applies completely) running under two kernel restraints. **Namespaces** restrict what a process can *see*: the **PID namespace** makes the container's first process appear as PID 1 from inside (with all the signal/reaping obligations from Level 7 — many "container won't stop" bugs are exactly a PID-1-with-no-SIGTERM-handler problem, often because a shell entrypoint script never `exec`s into the real app, leaving the shell as PID 1 not forwarding signals); the **mount namespace** gives it its own filesystem view (so a path that "exists" inside might not exist at that path on the host, explaining confusing `ENOENT`s when tracing from host context); the **network namespace** gives it its own interfaces and routing table (its sockets appear via veth pairs on the host, which is why host-side `lsof`/`netstat` show container-internal addresses that need `nsenter` to interpret); the **UTS namespace** gives it its own hostname; the **user namespace** maps container UIDs to different host UIDs. **Cgroups** restrict what a process can *use*: a **CPU cgroup** enforces a quota (e.g., `--cpus 0.5`) — exceeding it doesn't error, it **throttles**: the scheduler suspends the process until the next accounting period even if the host has idle cores, which looks from inside like the app is just slow, with the confirming evidence being nonzero and growing `throttled_time` in `cpu.stat` (this is Level 2's scheduler, just with an artificial quota layered on); a **memory cgroup** enforces a ceiling — exceeding it triggers the same OOM killer from Level 3, but scoped to the cgroup, with `dmesg` showing the kill and the diagnostic question being whether the limit is simply too tight or the app is genuinely leaking (compare RSS trend before assuming either).

Every container-specific symptom thus resolves to a rung you already know: exit code 137 (SIGKILL) after climbing memory → OOM kill, a Level 3 story wearing a cgroup costume; slow despite idle host CPUs → CPU throttle, a Level 2 story; won't stop cleanly → Level 7's PID 1 problem; "too many open files" inside the container → Level 5's RLIMIT_NOFILE, still enforced per-process inside the namespace.

**Prove it:** Take a misbehaving containerized service (high CPU, climbing memory, or stalls) and write a layer-by-layer diagnostic runbook — which tool reveals which fact, mapped to the ladder — ending with a ranked list of likely root causes (leak, CPU-bound work, swapping, fd exhaustion, cgroup OOM/throttle, blocked syscall) and the specific evidence confirming each.

---

## Glossary

- **Address space** — The full range of memory addresses a process may reference; mostly unmapped on 64-bit systems, carved into text/data/heap/stack regions.
- **Address translation** — The MMU's conversion of a virtual address to a physical one, via the page table, on every memory access.
- **Anonymous pipe** — An in-memory, nameless pipe between a parent and child, created by the shell's `|`; disappears once both ends close.
- **Async-signal-safety** — The property of functions safe to call inside a signal handler; `malloc`/`printf` are not on the (short) safe list.
- **Backpressure** — A slow consumer causing a fast producer to block or receive EAGAIN, via finite kernel buffers — flow control, not a bug.
- **Blocked/sleeping state** — A thread waiting on an external event, consuming zero CPU, not yet in the ready queue.
- **Blocking I/O** — A call that doesn't return until data/space is available; the calling thread sleeps.
- **brk** — Syscall that moves the heap boundary; `malloc` uses it (or `mmap`) under the hood.
- **Buffering** — Accumulating writes in user-space memory to amortize syscall overhead.
- **C10k problem** — The historical challenge of ten thousand simultaneous connections, which broke thread-per-connection and motivated readiness multiplexing.
- **Call stack** — The live chain of function activation frames from program start to the current call.
- **cgroup** — Linux mechanism enforcing collective CPU/memory/etc. limits on a group of processes; the resource half of containers.
- **Container** — Ordinary processes isolated via namespaces (visibility) and cgroups (resource limits); not a VM.
- **Context switch** — Saving one task's CPU state and restoring another's; has direct and cache/TLB-disruption cost.
- **Cooperative scheduling** — Threads yield voluntarily rather than being preempted; used in event loops.
- **Concurrency** — Multiple tasks in progress over overlapping time; doesn't require multiple cores.
- **Copy-on-write** — Parent/child (or other sharers) share physical pages until a write forces a private copy.
- **CPU-bound** — Bottlenecked on computation; more threads than cores doesn't help.
- **CPU throttling** — A cgroup pausing a process once its CPU quota for the period is exhausted.
- **Data segment (BSS)** — Region holding global/static variables; BSS is the zero-initialized subset.
- **Default signal action** — What the kernel does with an unhandled signal (usually terminate).
- **Don't block the event loop** — The rule that a long callback stalls every other connection the loop serves.
- **Dynamic allocation** — Runtime heap allocation (`malloc`/`new`/GC-managed).
- **EACCES** — Permission denied.
- **EAGAIN/EWOULDBLOCK** — Non-blocking op would have blocked; try again, not a real failure.
- **EMFILE/ENFILE** — Per-process / system-wide fd limit exhausted ("too many open files").
- **ENOENT** — No such file or directory.
- **epoll** — Linux's scalable readiness API: O(1) registration, O(k) wakeup.
- **errno** — Thread-local code set by a failing syscall explaining why.
- **Event loop** — Register fds+callbacks, sleep via epoll/kqueue, dispatch ready callbacks, repeat.
- **execve** — Replaces a process's program image; same PID, new memory/code.
- **File descriptor** — Small integer handle to an open kernel resource; uniform across files/sockets/pipes/devices.
- **File descriptor table** — Per-process array mapping fd numbers to open-file descriptions.
- **File offset** — Position for the next read/write on an open file; independent per open-file description.
- **fork** — Creates a near-clone child process via copy-on-write; parent gets child PID, child gets 0.
- **Fragmentation** — Free heap space scattered into pieces too small to satisfy a request.
- **Garbage collection** — Automatic reclamation of unreachable heap memory; doesn't prevent retained-reference leaks.
- **Graceful shutdown** — Trap a termination signal, stop new work, drain in-flight work, exit cleanly.
- **Heap** — Region for dynamic, runtime-lifetime allocations, managed by the runtime allocator.
- **init process** — PID 1, ancestor of all processes, responsible for reaping orphans.
- **Inter-process communication (IPC)** — Pipes, sockets, shared memory, signals — how isolated processes cooperate.
- **I/O-bound** — Bottlenecked on waiting for I/O; benefits from more threads than cores.
- **Kernel space** — Privileged execution region where the OS runs; reached only via syscalls.
- **kqueue** — BSD/macOS readiness API, epoll's counterpart.
- **Load average** — Moving average of runnable + uninterruptible-sleep processes; doesn't distinguish CPU vs I/O saturation.
- **lsof** — Lists a process's open files/sockets/pipes.
- **Memory isolation** — One process cannot read/write another's memory; enforced by per-process page tables.
- **Memory leak** — Heap memory never reclaimed — unreachable-and-unfree'd (manual) or retained-reference (GC).
- **Message framing** — Application-level convention marking message boundaries in a boundary-less byte stream.
- **MMU** — Hardware unit translating virtual to physical addresses via page tables.
- **mmap** — Maps a file or anonymous region into a process's address space.
- **Mode switch** — CPU transition between user and kernel privilege, triggered by syscalls/interrupts.
- **Mount namespace** — Isolates a process's view of the filesystem mount table.
- **Named pipe (FIFO)** — Filesystem-visible pipe usable by unrelated processes.
- **Namespace** — Kernel partitioning of a resource category (PID, mount, network, etc.) so a process sees its own view.
- **Network namespace** — Isolated interfaces, routes, and ports.
- **Network socket** — Fd for a TCP/UDP connection over IP.
- **Niceness/priority** — Scheduler hint on relative importance (-20 to 19 on Linux).
- **Non-blocking I/O** — Returns immediately with EAGAIN rather than sleeping.
- **open/read/write/close** — The four fundamental file I/O syscalls.
- **OOM killer** — Kernel subsystem that kills a process to reclaim memory when RAM+swap (or a cgroup limit) is exhausted.
- **Orphan process** — Parent exited first; reparented to PID 1.
- **Over-commit** — Granting virtual memory beyond physical RAM+swap, betting not all of it is touched.
- **Page** — Fixed-size (typically 4 KB) unit of virtual/physical memory management.
- **Page fault (minor/major)** — Interrupt on accessing an unmapped page; minor resolves in-kernel, major requires disk I/O.
- **Page table** — Per-process kernel structure mapping virtual to physical pages.
- **Parallelism** — Tasks literally executing simultaneously on separate cores; a subset of concurrency.
- **Partial read/write** — Transferring fewer bytes than requested without erroring; correct code loops.
- **Physical memory (RAM)** — The actual finite, shared silicon memory.
- **PID 1** — The first process in a (host or container) PID namespace; special signal/reaping duties.
- **PID namespace** — Isolated view of PID numbering.
- **Pipe (shell |)** — Anonymous-pipe-backed connection between two commands' stdout/stdin.
- **poll** — Readiness syscall without select's fd-count limit, still O(n) per call.
- **Preemption** — Forcible removal of a running thread by the scheduler at time-slice end.
- **Process** — A running program instance: isolated address space, fd table, PID, ≥1 thread.
- **Process lifecycle** — fork → run → exit → zombie → reap (or orphan → reparent → reap).
- **Program vs. process** — Static file on disk vs. the live, resource-consuming instance of it.
- **ps** — Non-interactive process-table snapshot tool.
- **Readiness multiplexing** — Asking the kernel which of many fds are ready, instead of blocking on each.
- **Ready queue** — Runnable threads waiting for a free core.
- **Reaping** — Parent calling `wait` to collect a child's exit status and free its zombie slot.
- **Redirection** — Shell rewiring of standard fds via `dup2` before exec.
- **RSS (resident set size)** — Physical RAM currently backing a process; the number that matters for memory pressure.
- **Running state** — Actively executing on a core right now.
- **Scheduler** — Kernel subsystem deciding which thread runs where, for how long.
- **Segmentation fault (SIGSEGV)** — Signal from an illegal memory access; default terminates the process.
- **select** — Oldest readiness syscall; bitmask-based, FD_SETSIZE-limited, O(n) per call.
- **Semaphore/mutex** — Synchronization primitives for shared-resource access.
- **Shared memory** — Zero-copy IPC via mapping the same physical pages; requires manual synchronization.
- **Signal** — Asynchronous kernel-delivered notification; can interrupt execution at any point.
- **Signal handler** — Registered function invoked on signal delivery; must be async-signal-safe.
- **SIGCHLD** — Sent to a parent when a child changes state; default ignore.
- **SIGHUP** — Originally terminal-disconnect; repurposed by daemons as "reload config."
- **SIGINT** — Ctrl-C; default terminate, catchable.
- **SIGKILL** — Uncatchable, unignorable immediate termination.
- **SIGPIPE** — Sent on writing to a pipe/socket with no reader; default terminate.
- **SIGSTOP/SIGCONT** — Uncatchable pause / resume; basis of job control.
- **SIGTERM** — The catchable "please stop" signal; default for `kill` and container stop commands.
- **socket/connect/accept** — Core networking syscalls: create, initiate, accept-a-connection.
- **Stack** — Per-thread region for call frames; fixed size, grows/shrinks automatically.
- **Stack frame** — One function call's chunk of stack memory (args, locals, return address).
- **Stack overflow** — Crash from exceeding the stack's fixed size (deep recursion, huge locals).
- **Standard input/output/error (fd 0/1/2)** — The three fds every process starts with.
- **strace** — Traces and prints every syscall a process makes.
- **Swapping** — Evicting cold pages to disk to free RAM; heavy swapping causes thrashing.
- **System call (syscall)** — The only legitimate user-to-kernel-space request mechanism.
- **Text/code segment** — Read-only, often-shared region holding compiled instructions.
- **Thread** — Execution flow inside a process; own stack/registers/PC, shares everything else.
- **Thread pool** — Reused fixed threads avoiding per-task spawn/destroy overhead.
- **Thread-per-connection** — One thread per connection; simple but doesn't scale to many idle connections.
- **Time slice (quantum)** — Max CPU time granted before the scheduler reconsiders.
- **top/htop** — Interactive live process/resource monitors.
- **ulimit/RLIMIT_NOFILE** — Per-process fd-count limit (soft/hard).
- **Uninterruptible sleep (D state)** — Blocked in an uninterruptible kernel op, usually disk/NFS; can't even be SIGKILLed until it returns.
- **Unix domain socket** — Filesystem-path-addressed, bidirectional local socket.
- **User space** — Unprivileged execution region where application code runs.
- **Virtual memory** — The illusion of a large, private, contiguous address space per process.
- **VSZ (virtual size)** — Total mapped virtual address space, including untouched/shared regions; often far larger than RSS.
- **wait** — Syscall a parent uses to block for and collect a child's exit status, reaping it.
- **Zombie process** — Exited but unreaped child; a process-table entry, no other resources.
- **/proc filesystem** — Linux virtual filesystem exposing kernel/process state as readable files.
- **Observability** — Inferring a running system's internal state from its external outputs (metrics, logs, traces, tool output).

## TL;DR

- A **process** = isolated address space + PID + fd table + ≥1 thread. Threads share everything except stack/registers, so one bad thread kills the whole process; processes crash alone.
- **Scheduler:** blocked threads cost RAM, not CPU. CPU-bound parallelism tops out at core count; I/O-bound work can oversubscribe threads heavily.
- **Virtual memory:** VSZ is promises, RSS is physical reality. Minor faults are routine; major faults hit disk; sustained swapping is a death spiral; the OOM killer is over-commit's bill coming due.
- **Stack** dies at function return; **heap** is for lifetimes beyond the call. GC leaks are retained references; `free()` doesn't immediately shrink RSS — judge leaks by RSS *trend*.
- **Fds** are uniform handles to files/sockets/pipes; redirection is `dup2` rewiring before `exec`. Leaked fds end in `EMFILE` — compare `lsof` count against `ulimit -n`.
- **Syscalls** are the only door to the kernel. `strace -c` distinguishes "thousands of tiny calls" (fix: buffer) from "one slow blocking call" (fix: async/faster hardware).
- **SIGTERM** is catchable — trap it, drain, exit. **SIGKILL** isn't. Zombies are unreaped children; **PID 1** must handle signals and reap, which explains most "container won't stop" bugs.
- **IPC:** pipes for related processes, FIFOs/Unix sockets for unrelated same-host, shared memory for speed (DIY synchronization). Streams have no message boundaries — frame explicitly, loop on partial reads/writes, respect backpressure.
- **epoll event loops** serve tens of thousands of idle connections on a few threads, but are cooperative: one CPU-heavy callback stalls everything — offload it to a worker.
- **Containers are ordinary processes:** namespaces limit what they *see*, cgroups what they *use*. Exit 137 with climbing RSS → cgroup OOM; slow despite idle host CPUs → CPU throttling (`cpu.stat`).
