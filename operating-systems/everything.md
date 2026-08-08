Operating Systems. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/high-level-lesson.md)
5. [Processes And Threads](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L01-processes-and-threads.md)
6. [The Scheduler](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L02-the-scheduler.md)
7. [Virtual Memory And Paging](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L03-virtual-memory-and-paging.md)
8. [Stack Heap And Allocation](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L04-stack-heap-and-allocation.md)
9. [File Descriptors](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L05-file-descriptors.md)
10. [Syscalls And Strace](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L06-syscalls-and-strace.md)
11. [Signals And Process Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L07-signals-and-process-lifecycle.md)
12. [Pipes Sockets And Ipc](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L08-pipes-sockets-and-ipc.md)
13. [Io Models And Event Loops](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L09-io-models-and-event-loops.md)
14. [Reading The Machine](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/lessons/L10-reading-the-machine.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/operating-systems/dictionary.md)


Part 1. Index.

Operating Systems for Developers, Reading What Your Code Asks the Machine.
Enough OS to read what your code actually asks the machine, processes, memory, syscalls, signals, and I/O, until Docker, profilers, and concurrency stop being magic.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)
High level lesson (the whole story in one pass)

Lessons.
L01: processes, threads, and what "running" means
L02: the scheduler, how one cpu runs many things
L03: virtual memory and paging, why every process thinks it owns the machine
L04: the stack, the heap, and where your variables live
L05: file descriptors and the "everything is a file" model
L06: syscalls, the only door between your code and the kernel
L07: signals and the process lifecycle
L08: pipes, sockets, and inter process communication
L09: i/o models, blocking, non blocking, and event loops
L10: reading the machine, synthesizing the whole stack


Part 2. Rubric.

Operating Systems for Developers, Reading What Your Code Asks the Machine: Self Assessment Rubric (1, 10).

How to use this.

Read each level description and find the highest rung where you can honestly say "yes, I can do that without looking it up." That's your score. The descriptions are anchored to concrete capability, what you can observe, explain, and do under pressure, not to whether a term sounds familiar. Knowing that epoll exists is not the same as being able to explain why a server uses it instead of a thread per connection. This is an OS guide for application developers, not kernel hackers: the goal is to make the machine your code runs on legible, so that Docker, profilers, and concurrency stop feeling like magic. Be honest; the rubric only helps if you resist the urge to round up.

Specifics such as exact default limits, signal numbers on a given platform, syscall names across operating systems, and tool flags change over time and differ between Linux, macOS, BSD, and Windows, treat any precise figures here as illustrative and verify against current documentation for your platform before relying on them operationally.


Part 3. Concepts.

Operating Systems for Developers, Reading What Your Code Asks the Machine: CONCEPTS Ladder.

Most developers treat the operating system as an opaque floor: code goes in the top, behavior comes out, and the middle is mystery. That mystery is exactly where Docker feels like sorcery, profilers produce numbers you can't interpret, and concurrency bugs feel like bad luck. This ladder dismantles the mystery in the order it was built: what "running" means (processes and threads), how one CPU fakes doing many things at once (the scheduler), how every program is fooled into thinking it owns all the memory (virtual memory), where your variables actually live (stack and heap), how your program names every resource it touches (file descriptors), the single doorway to the kernel (syscalls), how processes are born, talk, and die (signals, lifecycle, IPC), how high performance servers wait on thousands of things at once (I/O models), and finally how to read a live machine and recognize a container as these same primitives wearing a costume. Each rung gives you the vocabulary the next one assumes, work it top to bottom, in order. This is not kernel development; it is learning to read what your code asks the machine.

Every rung builds on the one above it: master processes and memory first, and containers at the bottom become nothing new.
Beginner Processes, Threads, and What "Running" Means.

Cluster: Execution units and memory isolation

A program is a passive file on disk; a process is that program brought to life, given a private virtual address space, an entry in the kernel's process table, open file descriptors, and at least one thread of execution. The single most important property of a process is isolation: the kernel gives each one its own memory, so one process cannot reach into another's variables, and a crash in one does not corrupt an unrelated neighbor. A thread is a flow of execution inside a process, its own stack, registers, and program counter, but threads in the same process share the heap, globals, and open files. That sharing makes threads cheap to communicate between and dangerous to get wrong: two threads touching the same variable with no coordination is the root of an entire class of bugs. The mental picture: a process is an apartment with locked doors (isolation); threads are roommates sharing the kitchen (shared memory, shared risk).

Every later concept attaches to this one. Scheduling schedules threads. Virtual memory is per process. Signals are delivered to processes. File descriptors live in a per process table. Containers isolate processes. Without a crisp picture of "a process owns memory; threads share it," nothing above will land cleanly.

Handle: For a real running program (your editor, a web server, a script), determine how many processes and threads it comprises using a process viewer, then write a paragraph explaining where its memory is isolated from other programs and where its threads share memory, and what that implies for crash blast radius.
Beginner The Scheduler, How One CPU Runs Many Things.

Cluster: Time slicing, context switches, and process states

A single CPU core executes one instruction stream at a time. Your laptop runs a browser, a music player, and a compiler "simultaneously" because the scheduler rotates them through the core in slices measured in milliseconds, switching so fast the seams are invisible. Each context switch means saving the registers and state of the outgoing task and restoring the incoming one's; it isn't free, and a system that switches too much spends real time shuffling state instead of doing work. Every task lives in one of a few states: running (on a core right now), ready (waiting for a turn), or blocked/sleeping (waiting on disk, network, a timer, a lock, and deliberately not scheduled until it's ready). A sleeping process burns zero CPU, which is why a server holding thousands of idle connections can sit at near zero CPU.

The crucial developer distinction is CPU bound versus I/O bound. A CPU bound task (hashing, image resizing, number crunching) is limited by raw compute, so it benefits from more cores and is hurt by more threads than cores. An I/O bound task (waiting on a database, a file, a network call) spends most of its life blocked, so concurrency lets one core stay busy while each task waits. Confusing the two is the single most common reason developers add threads and get slower.

Handle: Classify three real workloads as CPU bound or I/O bound, predict for each whether adding more threads than cores would help or hurt, then verify by watching CPU utilization and explaining what "blocked" time you observe.
Novice Virtual Memory and Paging, Why Every Process Thinks It Owns the Machine.

Cluster: Address translation, pages, faults, and over commit

Every process is told a comforting lie: that it has a vast, private, contiguous block of memory all to itself. In reality the kernel and a hardware unit called the MMU translate virtual addresses into scattered physical RAM through per process page tables, in fixed size chunks called pages. This indirection buys three enormous things: isolation (a process literally cannot name another's physical memory), flexibility (physical pages can be moved, shared copy on write, or backed by a file), and over commit (the system can promise more memory than physically exists, materializing pages only when touched). A page fault is the event raised when a process accesses a page not currently in RAM, the kernel either fetches it (from a file, from swap, or a fresh zero page) or, if the access was genuinely illegal, sends the process a segmentation fault.

The practical payoff is reading memory numbers correctly. Virtual size (VSZ) is how much address space the process has mapped, which can be gigantic and mostly untouched. Resident set size (RSS) is how much physical RAM it occupies right now; a process can show huge VSZ and modest RSS because most mapped pages were never faulted in. Swapping, pushing cold pages to disk to reclaim RAM, is what makes a memory starved machine grind: every access to a swapped out page becomes a slow disk read disguised as a memory read.

Handle: Read a process's VSZ and RSS from a tool like top or, explain in writing why they differ, describe what a page fault does, and reason about what would happen to performance if the machine started swapping under memory pressure.
Novice The Stack, the Heap, and Where Your Variables Live.

Cluster: Address space layout, call stack, dynamic allocation, leaks

Inside that virtual address space, memory is organized into regions with distinct jobs. The text (code) segment holds compiled instructions, usually read only. The data segment holds globals and statics. The stack grows and shrinks automatically with function calls: each call pushes a frame holding locals, arguments, and the return address; each return pops it, which is exactly why a local variable ceases to exist when its function returns, and why infinitely deep recursion overflows the stack into territory it isn't allowed to touch. The heap is for memory whose lifetime you (or a garbage collector) control explicitly, objects that must outlive the function that created them. A memory leak is heap memory no longer reachable or needed but never freed, so the heap creeps upward until the process is killed.

A subtlety that explains a lot: when your language "allocates memory," it usually carves it from a pool the runtime already obtained from the OS, so most allocations never touch the kernel. The runtime asks the OS for big chunks (via syscalls like mmap or by growing the heap) and hands out small pieces itself. This is why allocation is usually fast, why memory often isn't returned to the OS the instant you free it, and why RSS can stay high even after your program logically released objects.

Handle: For a small program, annotate which values live on the stack and which on the heap, trace what happens to each across a function call and return, and describe one concrete way the program could leak heap memory and one way it could overflow the stack.
Intermediate File Descriptors and the "Everything Is a File" Model.

Cluster: The fd table, standard streams, redirection, exhaustion

A file descriptor is one of the most quietly powerful abstractions in the system: a small non negative integer indexing into a per process table of open things. The genius is uniformity, a regular file, a network socket, a pipe, a terminal, and a hardware device are all handed to your program as descriptors you read from and write to with the same calls. Every process starts with three by convention: 0 is standard input, 1 is standard output, 2 is standard error. Shell redirection and piping are nothing more than rewiring these integers before your program runs: points fd 1 at a file, makes fd 2 a copy of fd 1, and connects one process's fd 1 to the next's fd 0. An open file also carries an offset, so each read or write advances the position automatically.

Because the table has a size limit (per process and system wide), descriptors are a resource you can exhaust. A long running server that opens connections or files and forgets to close them leaks descriptors until new opens fail with errors like EMFILE, the classic "too many open files" crash. Diagnosing it means counting and identifying open descriptors (with tools that inspect the per process descriptor table) and finding the leak. Understanding fds is also the bridge to IPC and I/O models: pipes, sockets, and epoll all traffic in descriptors.

Handle: Inspect the open file descriptors of a running process, identify what each standard stream points to, demonstrate a redirection that changes where output lands, and write a short explanation of how a descriptor leak leads to a "too many open files" failure and where you'd look to find it.
Intermediate Syscalls, The Only Door Between Your Code and the Kernel.

Cluster: User/kernel boundary, canonical syscalls, cost, strace

Your program runs in user space with no direct authority over hardware, other processes, or the network. Any time it needs the OS to do something privileged, read a file, send bytes over a socket, get more memory, create a process, it makes a system call, a controlled transition into kernel space where the kernel performs the operation on its behalf and returns. This boundary is the whole security and stability model: user code can't scribble on the disk controller or another process's RAM; it can only ask. The canonical syscalls are worth knowing by name because they map to things you do every day: open/read/write/close for I/O, mmap for memory mapping, fork and execve for starting processes, socket/connect/accept for networking. Crossing the boundary costs more than a plain function call, which is why buffering (one big write instead of a thousand tiny ones) and batching dramatically cut overhead.

The developer superpower this rung unlocks is strace (and its relatives): a tool that prints every syscall a process makes, with arguments, return values, and error codes. Suddenly a program that "hangs" or "fails for no reason" becomes legible, you can see it blocked in a read, failing an open with ENOENT (no such file), or hammering the kernel with millions of tiny calls. Reading syscall traces turns vague performance and failure questions into specific, answerable ones: too many calls, or one slow one?

Handle: Run a tracer like strace on a small program, narrate what it's doing at the OS level from the syscall sequence, find a failing syscall and read its errno, and conclude whether a slowness is "too many syscalls" or "one blocking syscall."
Advanced Signals and the Process Lifecycle.

Cluster: Asynchronous signals, fork/exec/wait, zombies, graceful shutdown

Signals are the OS's way of tapping a process on the shoulder asynchronously: a small fixed set of notifications that can arrive at almost any moment. Some you can catch and handle (SIGINT from Ctrl C, SIGTERM the polite "please stop," SIGHUP often used for "reload config," SIGCHLD "a child changed state"); some you cannot (SIGKILL and SIGSTOP are handled by the kernel itself, which is why always wins and gives the process no chance to clean up); and some indicate your own program misbehaved (SIGSEGV for an illegal memory access, SIGPIPE for writing to a pipe whose reader is gone). Alongside signals sits the process lifecycle: a parent calls fork to create a near clone child, the child typically calls execve to replace its memory image with a new program, it runs, and on exit it becomes a zombie, a corpse holding only an exit status, until the parent calls wait to collect it. A parent that never reaps leaves zombies; a parent that dies first leaves orphans (re parented to the init process).

This rung is where containers stop being magic. sends SIGTERM and, after a grace period, SIGKILL, so a well behaved service traps SIGTERM, stops accepting new work, finishes in flight requests, and exits cleanly. And because the first process in a container runs as PID 1, a role with special signal and reaping responsibilities, a naive PID 1 that ignores signals won't shut down gracefully, and one that never reaps will accumulate zombie children.

Handle: Write a description (or small handler) for graceful shutdown that traps SIGTERM, drains in flight work, and exits, then explain why SIGKILL can't be trapped, what a zombie process is, and why a PID 1 process in a container has to handle signals and reap children.
Advanced Pipes, Sockets, and Inter Process Communication.

Cluster: IPC mechanisms, shell pipelines, backpressure, partial reads

Isolated processes are safe but useless if they can't cooperate, so the OS offers a menu of ways to talk. Pipes (anonymous, between related processes) and FIFOs (named, in the filesystem) carry a one directional byte stream, exactly what a shell pipeline uses, wiring each command's stdout into the next's stdin. Unix domain sockets are bidirectional and fast for same host processes and use the same read/write API as network sockets, which is why so much local IPC (database connections, container runtimes) rides on them. Shared memory is the fastest option, two processes mapping the same physical pages, but you must coordinate access yourself; signals carry tiny notifications with no payload. Each mechanism trades off throughput, latency, directionality, and whether the processes must be related.

Two realities matter here. First, backpressure: a pipe or socket has a finite buffer, so if the reader is slow the writer eventually blocks, a feature, a natural flow control brake, not a bug; designs that ignore it deadlock or balloon memory. Second, partial reads and writes: a single read may return fewer bytes than asked, and a write may accept fewer than offered; correct IPC code loops until done and never assumes message boundaries on a stream. Because everything here is descriptors and read/write, this rung sits directly beneath I/O models, the next rung is about waiting on many of these at once efficiently.

Handle: Given a multi process design (a worker pool, a sidecar, or a shell pipeline), choose an IPC mechanism and justify it against the alternatives, then describe how your code will handle backpressure from a slow reader and partial reads/writes on the stream.
Expert I/O Models, Blocking, Non Blocking, and Event Loops.

Cluster: Blocking vs non blocking, readiness multiplexing, C10k, event loops

When a program asks to read from a socket with no data yet, something must give. In the blocking model, the calling thread sleeps until data arrives, simple to reason about, but one thread is tied up per in flight operation. In the non blocking model, the call returns immediately with "not ready," and the program must try again later, which alone just busy loops wastefully. The breakthrough is readiness multiplexing: select, poll, and the scalable epoll (Linux) and kqueue (BSD/macOS) let a single thread hand the kernel a whole set of descriptors and ask "tell me which of these is ready," then sleep until at least one is. One thread can now shepherd thousands of connections, waking only for the ones with actual work. This is the engine inside an event loop, the model behind nginx, Node.js, and async runtimes generally.

This rung explains the famous C10k problem: a thread per connection server allocating a full thread (stack plus scheduling overhead) for ten thousand mostly idle connections collapses under memory and context switching cost, while an epoll driven event loop handles the same load with a handful of threads. But there is no free lunch: "async" I/O still bottoms out in the kernel doing real work, and operations the OS can't do in a readiness based way (certain file I/O, DNS) are often pushed onto a hidden thread pool. Critically, an event loop is cooperative, one CPU bound callback that doesn't yield freezes every connection the loop is serving, which is why "don't block the event loop" is the cardinal rule of async runtimes.

Handle: For a server that must hold tens of thousands of mostly idle connections, explain why thread per connection fails, how an epoll based event loop serves them with a few threads, and identify a workload (a CPU heavy callback) that would still stall the loop, and how you'd offload it to a worker.
Master Reading the Machine, Synthesizing the Whole Stack.

Cluster: Tool driven diagnosis, /proc, containers as namespaces + cgroups, OOM and throttling

The summit is not a new concept but the fusion of all nine into a way of seeing. A running system becomes something you can interrogate: top/htop for which processes and threads are eating CPU or memory and whether the machine is swapping; ps and for ground truth on a process's state, threads, memory maps, and open descriptors; lsof to list what a process has open; strace to watch its syscalls live. Reading these well means mapping numbers back to the ladder: high CPU with low I/O wait says CPU bound (rung 2); climbing RSS says heap growth or a leak (rungs 3, 4); a process in uninterruptible sleep is blocked in a syscall on slow storage (rungs 2, 6); a descriptor count near the limit predicts an imminent EMFILE (rung 5). You form a hypothesis, pick the one tool that confirms or kills it, and move, the same disciplined bisection a good debugger uses on code, applied to the live OS.

This rung also collapses the final mystery: containers. A Linux container is not a lightweight virtual machine, it is ordinary processes (rung 1) running under namespaces that restrict what they can see (their own PID numbering, mount table, network interfaces, PID 1 inside is just some process outside) and cgroups that cap what they can use (CPU shares, a memory ceiling). This reframes container behavior as OS behavior: an "OOM killed" container is the kernel enforcing a cgroup memory limit; a "throttled" container is the CPU cgroup capping slices so the process waits even on an idle host; a container that won't stop cleanly is the PID 1 signal problem from rung 7. Master this rung and Docker, profilers, and concurrency are no longer magic, they are the primitives you already understand, viewed through the right tool.

Handle: Take a misbehaving containerized service (high CPU, climbing memory, or stalls) and write a layer by layer diagnostic runbook, which tool reveals which fact, mapped to the ladder, ending with a ranked list of likely root causes (leak, CPU bound work, swapping, fd exhaustion, cgroup OOM/throttle, blocked syscall) and the specific evidence that would confirm each.


Part 4. High Level Lesson.

Operating Systems for Developers, Reading What Your Code Asks the Machine.

Most developers treat the operating system as an opaque floor: code goes in, behavior comes out, and the middle is mystery. That's exactly where Docker feels like sorcery, profilers produce numbers you can't interpret, and concurrency bugs feel like bad luck. This lesson dismantles the mystery in the order it was built, from what "running" even means, up through memory, I/O, and process lifecycle, to synthesizing it all into reading a live machine. After level 10 you'll be able to look at a misbehaving containerized service and diagnose it layer by layer instead of guessing. This is not kernel development, it's learning to read what your code asks the machine, using tools like top, ps, strace, and lsof.

How to use this lesson: Read it top to bottom, each level assumes the vocabulary of the ones before it. After each level, try to explain its capability out loud before moving on; that's the skill the level rubric expects. Use the glossary at the end as a quick reference when a term resurfaces.

The 10 Level Map.

Level 1, Processes, Threads, and What "Running" Means.

Capability: Given a running program, say how many processes and threads it involves, point to where its memory is isolated, and explain why a crash in one process doesn't take down an unrelated one.

Cluster: Execution units and memory isolation, program vs. process, thread, address space, memory isolation, concurrency vs. parallelism, scheduler (preview), context switch (preview).

Teaching.

A program is an inert file on disk, an ELF binary on Linux, say, containing instructions and metadata. It has no PID, consumes no RAM, and can't crash: it's a recipe, not a meal. A process is what the kernel creates when you run that program: it allocates a process table entry (PID, parent PID, state), sets up a private virtual address space (text/code, data/BSS, heap, stack, detailed in Level 4), gives it a file descriptor table pre populated with fds 0/1/2 (Level 5), and starts at least one thread of execution. So: process = address space + PID + fd table + at least one thread. Multiple processes can run the same binary simultaneously with completely independent state, ten engineers running python3 get ten independent processes.

A thread is a flow of execution inside a process. Each thread owns three things exclusively: its own program counter (which instruction it's on), its own stack (local variables, call frames, Level 4), and its own register set. Everything else in the process, heap, globals, file descriptor table, signal handlers, is shared across all threads. This sharing is the whole power and the whole danger of threads: cheap communication (write to a shared variable, every thread sees it), but zero protection (any thread can corrupt shared state, and the kernel can't surgically remove one bad thread, memory corruption is already done by the time a fault is detected, so a fatal thread error is a fatal process error).

Isolation is the defining property of a process, not a thread. When a process accesses unmapped memory (a null pointer, walking off an array), the MMU raises a page fault the kernel resolves as SIGSEGV, terminating that process only, others are completely unaffected, because their virtual address spaces are separate (mechanism detailed in Level 3). Contrast a thread: when it corrupts shared memory, there's no hardware trap, the address is valid, just wrong, so the corruption propagates silently until an unrelated thread dereferences the garbage later. The crash report blames the victim, not the perpetrator.

Think of it as a spectrum of isolation vs. ease of communication: single threaded (no concurrency, dead simple) becomes multi threaded single process (fast shared memory cooperation, but one thread's bug can take everyone down, the classic thread per connection server) becomes multi process single machine (Chrome puts each tab in its own process so a renderer crash doesn't kill the browser, but IPC, Level 8, is needed to communicate, and spawning is heavier) becomes distributed across machines (full isolation, but coordination costs network round trips). There is no universally right boundary; it's an architectural tradeoff every time.

Two terms often conflated: concurrency means multiple tasks are in progress over overlapping time (a single core scheduler interleaving threads is concurrent), while parallelism means tasks are literally executing simultaneously on separate hardware cores. You can have concurrency without parallelism (one core, many threads taking turns) and, in principle, parallelism without much concurrency. More threads doesn't automatically mean more speed, that's the scheduler's story, next.

Prove it: For a real running program, use a process viewer (htop//Task Manager) to count its processes and threads, note VSZ/RSS if visible, and write one paragraph on where its memory is isolated vs. shared and what that implies for crash blast radius.

Level 2, The Scheduler: How One CPU Runs Many Things.

Capability: Classify a workload CPU bound or I/O bound, predict whether more threads than cores helps or hurts, and explain why a sleeping process burns no CPU but still holds memory.

Cluster: Time slicing, context switches, process states, CPU bound vs. I/O bound, preemption, cooperative scheduling, priorities/niceness, load average.

Teaching.

A single CPU core executes exactly one instruction stream at a time. The illusion that your laptop runs a browser, music player, and compiler "simultaneously" comes from the scheduler rapidly rotating threads through the core in slices (time slices/quanta, typically low milliseconds), switching faster than you can perceive.

Every thread is in one of three states. Running: actually on a core, making progress (at most N threads running at once on N cores). Ready: able to run, just waiting its turn in the ready queue. Blocked/sleeping: waiting for something external, disk I/O, a network packet, a lock, a timer, and not competing for CPU at all; the scheduler won't even consider it until the event fires. A blocked thread consumes zero CPU, but its memory (stack, heap allocations, open fds) sits quietly in RAM the whole time, this is exactly why a server holding thousands of idle connections can sit at near zero CPU while still using real memory (a fact that becomes central in Level 9).

A thread only consumes CPU while Running; a Blocked thread costs RAM (stack, fds) but zero CPU, and re enters the Ready queue only when its event fires.

Modern OS schedulers are preemptive: a hardware timer interrupt fires at regular intervals, and the kernel forcibly evicts the running thread, mid loop, mid function, without consultation, to let something else run. This contrasts with cooperative scheduling, where a thread runs until it voluntarily yields; a misbehaving thread can then starve everyone else. JavaScript's event loop is cooperative in exactly this sense: your callback runs to completion before the next one starts, which is why "don't block the event loop" is a cardinal rule (fully explored in Level 9).

A context switch, saving the outgoing thread's registers/program counter and restoring the incoming thread's, is not free. The raw mechanics take microseconds, but the indirect costs (evicting useful data from CPU caches, flushing the TLB, disrupting branch predictors) are often larger. Switch too rarely and responsiveness suffers; switch too often and you spend more time shuffling state than doing work, this is thrashing when you oversubscribe CPU bound threads.

The single most practically useful idea here: CPU bound vs I/O bound. CPU bound work (compression, crypto, sorting) spends nearly all its time executing instructions, the thread is almost always running, rarely blocked. I/O bound work (a web server awaiting a DB response) spends nearly all its time blocked, waking briefly to process a small amount then blocking again. The threading rule follows directly: for CPU bound work, useful parallelism tops out at the number of physical cores, more threads than that just adds context switch overhead and can make throughput worse. For I/O bound work, you can run far more threads than cores, because blocked threads cost nothing, limited mainly by memory (each thread needs a stack) rather than CPU.
Common misconception: "More threads = more speed." For CPU bound work, threads beyond the core count add only context switch and cache eviction overhead, throughput can go down. Extra threads pay off only when most of them are blocked.

Niceness/priority lets you hint to the scheduler that a process is less urgent ( on Linux, range 20 to 19), useful for deprioritizing background batch work. Load average counts threads in the running or uninterruptible sleep state over 1/5/15 minutes; it doesn't distinguish CPU saturation from I/O saturation, a high load with low CPU% and high iowait means I/O is the bottleneck, not compute (Amdahl's Law intuition: a serial bottleneck caps your speedup no matter how much you parallelize the rest).

Prove it: Classify three real workloads as CPU bound or I/O bound, predict for each whether more threads than cores helps or hurts, and confirm by watching CPU utilization and observing what "blocked" time actually looks like.

Level 3, Virtual Memory and Paging.

Capability: Explain the difference between VSZ and RSS in top, say why VSZ can be huge without consuming much RAM, and describe what a page fault does.

Cluster: Address translation, pages, page tables, the MMU, page faults (minor/major), over commit, swapping, copy on write, VSZ vs RSS.

Teaching.

Every process is told a comforting lie: that it owns a vast, private, contiguous slice of memory. In reality, the kernel plus a hardware unit called the MMU (Memory Management Unit) translate every virtual address your code uses into a scattered physical address in RAM, via a per process page table, in fixed size chunks called pages (almost universally 4 KB). This translation, address translation, happens on every memory access, transparently. Two processes can both use virtual address 0x400000 and land in completely different physical RAM, because each has its own page table. This is the actual mechanism behind the memory isolation promised in Level 1.

A page table entry stores not just the physical frame number but permission bits (read/write/execute) and a present bit. When the present bit is zero, the MMU raises a page fault, not an error, a signal to the kernel: "handle this." Three outcomes: a minor fault (the page just isn't mapped yet, e.g. first touch after malloc; the kernel zero fills or finds it, costs a microsecond, and is completely normal, happening thousands of times per process); a major fault (the page exists but isn't in RAM, it's on swap or an unread part of a memory mapped file; the kernel must do a disk read, orders of magnitude slower); or the access is genuinely illegal (unmapped, or violates permissions), producing SIGSEGV, the segmentation fault from Level 1, now explained mechanically.

Every page fault takes one of three exits: minor (cheap, routine), major (disk slow, the thing to hunt when a machine swaps), or SIGSEGV (a genuine bug).

This indirection buys over commit: the kernel happily grants virtual address space far exceeding physical RAM, promising to materialize pages only when actually touched (demand paging). A call doesn't zero out a gigabyte, it just updates bookkeeping. This is why programs that reserve big buffers but use a fraction pay almost nothing physically. The risk: if the system has promised more than it can ever deliver and processes actually touch what they were promised, the kernel's last resort is the OOM killer, which selects and terminates a process to reclaim memory.

Swapping is what happens when RAM fills: the kernel evicts cold pages to a disk backed swap area, clearing the present bit; accessing that page again is a major fault requiring a disk read. Occasional swapping is coping; continuous swapping (thrashing) is a death spiral, evict, immediately fault back, evict something else, immediately fault back, that collapses effective throughput near zero.

Copy on write (COW) is the elegant payoff of this indirection: when fork creates a child (Level 7), the kernel doesn't copy the parent's memory, it marks the shared physical pages read only in both page tables. Only when either side writes does the kernel copy that single page, giving the writer a private copy. This makes fork cheap, especially when followed immediately by execve.

For reading the numbers: VSZ (virtual size) is the total size of a process's virtual address space, everything mapped, whether touched or not, including shared library code and reserved but untouched heap. It can be huge (a JVM showing 4, 8 GB VSZ on a 16 GB machine) and this is almost always benign. RSS (resident set size) is the physical RAM actually backing the process right now, the number that matters for memory pressure, though RSS double counts shared pages across processes (a more accurate but less commonly used metric, PSS, divides shared pages proportionally). The gap between VSZ and RSS is usually large and usually fine; panic about RSS growing unboundedly, not VSZ being large.
Common misconception: A huge VSZ means a memory leak. VSZ is address space promises (reserved, shared, untouched); only RSS is physical RAM. A leak's fingerprint is RSS trending upward over time, not a large VSZ snapshot.

Prove it: Read a process's VSZ and RSS from top or, explain why they differ, describe what a page fault does, and reason about what happens to performance if the machine starts swapping under memory pressure.

Level 4, The Stack, the Heap, and Where Your Variables Live.

Capability: Given a small program, say which values live on the stack vs heap, explain what happens to each at function return, and describe one realistic leak and one stack overflow.

Cluster: Address space regions (text/data/BSS/heap/stack), the call stack and stack frames, dynamic allocation, garbage collection, memory leaks, fragmentation, escape analysis.

Teaching.

Inside the virtual address space from Level 3, memory is organized into distinct regions. The text/code segment holds compiled instructions, read only, and is typically shared physically across processes running the same binary. The data segment and BSS hold global/static variables, initialized ones in data, zero initialized ones in BSS, fixed in size once the program starts. The heap grows upward from just above data/BSS: an expandable region the runtime allocator manages for dynamic allocation. The stack, one per thread, grows downward from high addresses: it holds function call frames and is managed automatically.

Every function call pushes a stack frame holding arguments, local variables, the return address, and saved registers; every return pops it. This is why local variables cease to exist the moment their function returns, the memory isn't zeroed, just no longer considered in use, and the next call will overwrite it. Returning a pointer to a stack local produces a dangling pointer: reading it later reads garbage, or worse, the next function's data. A stack overflow happens when the stack, a fixed size region, not elastic like the heap, is exhausted, typically by unbounded/deep recursion or oversized local arrays; the OS delivers SIGSEGV when the stack pointer touches an unmapped guard page.

The heap is for data whose lifetime doesn't cleanly follow function call boundaries. In manual memory languages (C/C++), you malloc/free explicitly; the allocator tracks free blocks and can suffer fragmentation, enough total free space, but no single block large enough for a new request, because live allocations are scattered among small gaps. In garbage collected languages (Java, Go, Python, JS), a collector traces reachability from roots and frees the unreachable, eliminating use after free and most manual management bugs, but not all leaks: a memory leak in GC land is a retained reference, a cache, listener list, or closure that keeps something reachable long after it's logically dead. "The GC will handle it" is only true for objects with no live reference.

A crucial architectural fact: calling malloc almost never touches the kernel. The runtime obtained a large chunk of address space up front (via brk or mmap, syscalls properly introduced in Level 6) and sub allocates it itself in user space. This is why allocation is fast, why free doesn't instantly shrink RSS (the allocator keeps freed memory in its own pool for reuse rather than paying a syscall to return it), and why RSS can stay high after your program logically released objects, that's not automatically a leak; check the trend over time, not one snapshot.

Where a variable actually lands isn't purely "locals on stack, dynamic on heap" in every language: escape analysis (notably in Go) lets a compiler determine whether a pointer to a local ever "escapes" the function; if not, it can live on the stack even though the code looks like a heap allocation. The universal principle regardless of language: think about lifetime first, data that must outlive the current call frame needs the heap (or equivalent persistent storage); data that lives and dies within the call is ideal on the stack.

Prove it: For a small program, annotate which values live on stack vs heap, trace what happens to each across a call/return, and describe one concrete way it could leak heap memory and one way it could overflow the stack.

Level 5, File Descriptors and the "Everything Is a File" Model.

Capability: Given a server crashing with "too many open files," explain what a file descriptor is, what likely exhausted the table, where to look, and how the limit is set.

Cluster: The fd table, open file descriptions, standard streams, redirection/piping, file offsets, EMFILE/ENFILE, fd inheritance across exec.

Teaching.

A file descriptor (fd) is a small non negative integer, a coat check ticket, that a process uses to reference an open kernel resource: a file, a socket, a pipe, a terminal, a device. The genius is uniformity: read/write/close work identically regardless of what's behind the number, which is what Unix people mean by "everything is a file." Two levels of indirection matter: a per process file descriptor table maps small integers to pointers, and those pointers reference open file descriptions in the kernel, which record the actual resource, the current file offset, and access flags. Multiple fds, even across processes, after fork or dup2, can point to the same open file description and therefore share an offset; this is exactly how pipes and work.

Every process starts with three fds by convention: fd 0 (stdin), fd 1 (stdout), fd 2 (stderr). A subtlety that trips up nearly everyone: stdout is typically buffered (fully when piped/redirected, line buffered to a terminal) while stderr is typically unbuffered, so if a program crashes before flushing, the last chunk of stdout output can simply vanish while stderr appears fine.

Redirection and piping are pure fd table rewiring done before exec, not runtime interception. works by the shell forking, opening the file to get some fd, calling to copy the open file description into slot 1 (replacing the terminal), closing the temporary fd, then execve ing the program, which never knows fd 1 isn't a terminal. duplicates fd 1 into fd 2 (order matters: differs from ). A shell pipe creates a kernel pipe (two fds), dup2s the write end into the left program's fd 1 and the read end into the right program's fd 0 (fully detailed in Level 8).

The fd table is finite: RLIMIT NOFILE  sets a per process soft limit (raisable up to a hard limit) and there's a rarer system wide limit too. Exceeding the per process limit fails new opens with EMFILE; exceeding the system wide ceiling gives ENFILE. A long running server that opens connections/files and forgets to close them leaks fds, often gradually, across error paths that return early without cleanup, until it eventually hits the wall. Diagnosis: or to inventory what's open, compared against the limit; watch the count trend over time rather than a single snapshot.

Fds survive execve by default, a child inherits all open fds, not just 0/1/2, unless you explicitly close them first or open with O CLOEXEC, which tells the kernel to auto close on exec. Forgetting this can leak sensitive sockets or files into unrelated child processes.

Prove it: Inspect a running process's open fds, identify what each standard stream points to, demonstrate a redirection, and explain in writing how a descriptor leak leads to "too many open files" and where you'd look to find it.

Level 6, Syscalls: The Only Door Between Your Code and the Kernel.

Capability: Given strace output, narrate what a program is doing at the OS level, identify a failing syscall by its errno, and conclude whether slowness is "too many syscalls" or "one slow syscall."

Cluster: User/kernel boundary, mode switch, canonical syscalls, strace, errno values.

Teaching.

Your program runs in user space with no direct authority over hardware, other processes, or the network, this boundary, enforced by the CPU hardware itself (privilege rings; ring 3 for user code, ring 0 for the kernel), is the entire security and stability model. Any privileged operation, reading a file, sending network bytes, allocating memory from the OS, creating a process, requires a system call (syscall): your code executes a special instruction that triggers a mode switch into kernel space, the kernel validates and performs the operation, then switches back. A syscall costs meaningfully more than a plain function call, hundreds of nanoseconds to microseconds versus a few nanoseconds, because of the mode switch, register save/restore, and potential scheduling decisions in between.

The canonical syscalls cluster into families you'll recognize from earlier levels. I/O family (Level 5's fds in action): open/read/write/close, lseek, stat/fstat. Memory family (Levels 3, 4): mmap (maps virtual address space, optionally file backed, the mechanism behind large heap allocations and dynamic linking), munmap, brk/sbrk (adjusts the heap boundary, historically used by malloc), mprotect (changes page permissions, how COW pages become writable). Process family (forward reference to Level 7): fork, execve, wait4/waitpid, clone (the general primitive behind threads, a pthread is a clone with shared memory flags), exit group. Networking family (forward reference to Level 8): socket, connect, bind, listen, accept, send/recv.

Programs sit on a spectrum of syscall usage. Pure compute programs (sorting an in memory array) make almost none, if slow, the fix is algorithmic, not syscall related. Chatty I/O programs make an enormous number of tiny syscalls (writing one byte at a time), where per call mode switch overhead dominates, the fix is buffering: accumulate data in a user space buffer and make one large write instead of thousands of tiny ones (which is exactly what stdio/language I/O libraries do by default, and why syscall counts often don't match your application level call counts). Blocked in one syscall programs make few calls, but one of them takes a long time because it's waiting on something external, the fix is asynchrony or faster hardware, not batching. Diagnosing which regime you're in is the core skill this level unlocks.

strace (via the kernel's ptrace mechanism) intercepts every syscall a process makes and prints it. A failure shows plus an errno name, the universal POSIX failure vocabulary. Know these on sight: ENOENT (no such file/directory, bad path), EACCES (permission denied), EAGAIN/EWOULDBLOCK (non blocking call would have blocked, "try again," central to Level 9), EMFILE/ENFILE (fd exhaustion, from Level 5), EPIPE (wrote to a pipe/socket with no reader, pairs with SIGPIPE, Level 7), EINTR (interrupted by a signal, usually retry). Useful flags: (summary table: which syscall dominates time and count, instantly tells you "many small calls" vs "one slow call"), (per call timing), (filter noise), (follow forks), (attach live). Caution: strace can slow a hot process by 10x or more, never leave it attached to production without understanding that cost; prefer or eBPF based tools for lighter weight tracing.

Prove it: Run strace on a small program, narrate its OS level behavior, find a failing syscall and read its errno, and conclude whether any slowness is "too many syscalls" or "one blocking syscall."

Level 7, Signals and the Process Lifecycle.

Capability: Explain why sends SIGTERM then SIGKILL, why PID 1 in a container needs to handle signals and reap children, and how a graceful shutdown handler should be structured.

Cluster: Asynchronous signals, catchable vs. uncatchable, fork/execve/wait, zombies, orphans, async signal safety, graceful shutdown, PID 1.

Teaching.

A signal is an asynchronous notification the kernel (or another process) delivers to a process, it can arrive at almost any instant, hijacking the instruction stream, unlike a normal synchronous request your code polls for on its own schedule. The vocabulary you need cold: SIGINT (Ctrl C; default terminates, catchable), SIGTERM (the polite "please stop," kill's default, catchable, the foundation of graceful shutdown), SIGKILL (signal 9, delivered directly by the kernel, cannot be caught, blocked, or ignored, an architectural guarantee so a rogue process can always be ended), SIGSTOP/SIGCONT (pause/resume, SIGSTOP also uncatchable, the basis of shell job control), SIGHUP (originally "terminal hung up," repurposed by daemons as "reload config"), SIGCHLD (a parent's notification that a child changed state, default is ignore, but servers catch it to reap zombies), SIGSEGV (illegal memory access, from Level 3), SIGPIPE (writing to a pipe/socket whose reader is gone, default terminates, which is why long running servers typically ignore it and check the EPIPE return value instead, from Level 6). Every signal has a default action if unhandled (usually terminate, sometimes ignore or core dump), and can be given a custom handler or explicitly ignored, except SIGKILL/SIGSTOP, which bypass all of that, including a per thread signal mask you can otherwise use to block signals during critical sections.

A profound and easy to miss constraint: signal handlers execute asynchronously and can interrupt anything, including a malloc call mid execution holding an internal lock, if your handler also calls malloc, you can deadlock or corrupt the heap. POSIX defines a short list of async signal safe functions (raw write, exit, signal, kill, a handful more); malloc, printf, and stdio in general are not on it. The safe pattern: a handler sets a flag and returns immediately; your main loop polls the flag and does the real work in normal, unconstrained code.

The process lifecycle: fork clones the calling process (child gets return value 0, parent gets the child's PID; memory is shared copy on write per Level 3, so fork is cheap especially before an immediate execve). execve replaces the process's memory image with a new program, same PID, same open fds (unless O CLOEXEC), everything else replaced. This fork+exec dance is the universal Unix recipe for launching a child. When a process calls exit, it doesn't vanish instantly, the kernel retains a stub (PID, exit status) so the parent can collect it; until collected, the dead process is a zombie (Z state in ps, ). The parent calls wait/waitpid to reap it, removing the table entry. A parent that never reaps accumulates zombies, eventually exhausting PID space. An orphan is the mirror case: the parent exits first, and the kernel automatically reparents the child to PID 1 (the init process), whose job includes eventually reaping such orphans.

A dead process lingers as a zombie until someone calls wait, reaping is the parent's job, and PID 1 inherits it for orphans.
Common misconception: You can a zombie. You can't, it's already dead; the Z entry is just an uncollected exit status. The fix is to make the parent reap (or kill the parent so PID 1 inherits and reaps).

This is where containers stop being magic: sends SIGTERM, waits a grace period, then sends SIGKILL if the process hasn't exited, so a well behaved service traps SIGTERM, stops accepting new work, drains in flight requests with a bounded timeout, releases resources in dependency order, and exits. Because the first process in a container is PID 1, it inherits special kernel treatment: the default action for SIGTERM delivered to PID 1 is to be ignored unless a handler is explicitly registered (the kernel assumes PID 1 is an init system), so an app running naively as PID 1 simply won't respond to until the grace period expires and SIGKILL lands. PID 1 must also reap any orphans reparented to it or zombies will accumulate inside the container. The fix in practice: use exec as the last line of an entrypoint script (so the app itself becomes PID 1, receiving signals directly) or use a minimal init like tini/  that forwards signals and reaps for you.

Prove it: Write (or describe) a graceful shutdown handler that traps SIGTERM, drains in flight work, and exits, then explain why SIGKILL can't be trapped, what a zombie is, and why PID 1 in a container has special signal/reaping responsibilities.

Level 8, Pipes, Sockets, and Inter Process Communication.

Capability: Given a multi process design, choose an appropriate IPC mechanism, justify it against alternatives, and explain how backpressure and partial reads/writes will be handled.

Cluster: IPC mechanisms and tradeoffs, shell pipelines, backpressure, partial reads/writes, message framing.

Teaching.

Isolated processes (Level 1) are safe but useless if they can't cooperate, so the OS offers a spectrum of communication mechanisms, each trading directionality, throughput, and required trust for simplicity. Anonymous pipes are created with pipe, returning two fds (read end, write end) backed by a kernel ring buffer, this is literally the fd machinery from Level 5, just with a pipe as the resource. They only work between related processes, because the only way to share the fds is inheritance across fork. Named pipes (FIFOs) behave identically once open but exist as filesystem paths (mkfifo), so unrelated processes can rendezvous by opening the same name; opening a FIFO blocks until both ends are present.

Unix domain sockets are bidirectional, addressed by a filesystem path, and share the exact same read/write/send/recv API as network sockets, meaning everything you learn here applies directly to networking. They're extremely common for same host IPC (PostgreSQL, Docker's daemon socket) because they're faster than TCP loopback and, crucially, respect filesystem permissions rather than opening a network port. Network sockets use the same API across a network interface (AF INET/AF INET6 vs. AF UNIX); for same host IPC they're usually the wrong choice due to TCP/IP overhead and exposed ports. Shared memory is the fastest mechanism, zero copies, since both processes map the same physical pages directly, but the kernel provides no synchronization; you must coordinate with mutexes/semaphores yourself, and getting that right (including crash recovery of a lock held by a dead process) is genuinely hard. Signals (Level 7) are the degenerate case: zero payload pure notification, useful only when no data needs to transfer.

The shell pipeline is these primitives made concrete: the shell calls pipe twice, forks three children, and in each uses dup2 to rewire the fd table slots so stdin/stdout point at the pipe ends instead of the terminal, then execves each program, which never knows it's connected to a pipe rather than a terminal. This is the exact mechanism from Level 5's redirection section, chained.

Two realities dominate correct IPC code. First, backpressure: every buffered channel is finite, so if the reader is slower than the writer, the writer eventually blocks on write, this is flow control by design, not a bug, and ignoring it either deadlocks (classic case: two processes each writing a full pipe while refusing to drain the other direction, neither can proceed) or lets memory balloon unboundedly. With non blocking I/O, a full buffer instead returns EAGAIN immediately, making backpressure your explicit problem: buffer locally, drop, or propagate the slowdown upstream. Second, partial reads and partial writes: a stream (pipe, TCP socket) is a byte stream with no inherent message boundaries, a single read may return fewer bytes than requested, and write may accept fewer than offered, with no error. Correct code always loops until the desired amount is transferred (or EOF/error), and never assumes a read returns one "message." Since the stream itself carries no boundaries, you must impose message framing yourself: length prefix (send a fixed size header stating body length), delimiter (newline, null byte, fragile if the delimiter can appear in content), fixed size messages, or a self describing format (HTTP's ).

Prove it: For a multi process design (a worker pool, a sidecar, or a shell pipeline), choose an IPC mechanism and justify it against the alternatives, then describe how your code handles backpressure from a slow reader and partial reads/writes on the stream.

Level 9, I/O Models: Blocking, Non Blocking, and Event Loops.

Capability: For a server holding tens of thousands of mostly idle connections, explain why thread per connection fails, how an epoll event loop serves them with a few threads, and what workload would still stall the loop.

Cluster: Blocking vs. non blocking I/O, readiness multiplexing (select/poll/epoll/kqueue), the event loop, the C10k problem, hidden thread pools, "don't block the event loop."

Teaching.

When a program asks to read from a socket with no data yet, something has to give. In blocking I/O, the calling thread sleeps (the "blocked" state from Level 2) until data arrives, simple to reason about, but it ties up one thread per in flight operation, and each thread costs a stack (a megabyte or more by default) plus scheduler overhead (Levels 2 and 4). In non blocking I/O, the call returns immediately, with data if ready, or with EAGAIN/EWOULDBLOCK (Level 6) if not, but naively looping on that alone just busy spins a thread at 100% CPU doing no useful work, arguably worse than blocking.

The breakthrough is readiness multiplexing: hand the kernel a whole set of fds and ask "wake me when any of these is ready," then actually sleep until that happens. select is the oldest, a bitmask of fds, limited to roughly 1024 fd numbers (FD SETSIZE), and it must rescan the entire set every call (O(n)). poll removes the fd number limit using an array of pollfd structs, but is still O(n) per call, the kernel scans everything every time even if only a few fds are active. epoll (Linux) fixes this: you register interest once per fd with epoll ctl (O(1)), and epoll wait returns only the fds that actually became ready (O(k), where k is the ready count, not the total watched), for ten thousand connections with ten active at once, that's ten units of work, not ten thousand. kqueue (BSD/macOS) plays the identical role with a different API; Windows has IOCP, which is completion based rather than readiness based but achieves the same scale.

An event loop wraps this into a programmable pattern: register fds with callbacks, call epoll wait (sleep efficiently), dispatch the callback for each fd that fired, repeat. This is the engine behind nginx, Node.js/libuv, and async runtimes generally. One thread can now shepherd thousands of idle connections at negligible cost, each costs roughly a fd table entry and a small kernel side registration, not a whole thread and stack.

This directly explains the historical C10k problem: a thread per connection server trying to hold ten thousand mostly idle connections collapses under memory (ten thousand stacks) and scheduling overhead (constant context switching among threads that mostly have nothing to do), while an epoll driven event loop handles the same load on a handful of threads, because idle connections cost almost nothing when they aren't tying up a thread.

But there is no free lunch, and knowing where the work actually hides separates understanding from cargo culting. "Async" I/O still bottoms out in the kernel doing the same real work (copying bytes, waking the process); the difference is your thread isn't frozen waiting for it. Some operations genuinely can't be made readiness based on most systems, regular file I/O (epoll reports a file fd as always "ready," which isn't meaningful) and synchronous DNS resolution (getaddrinfo, which can take hundreds of milliseconds), so runtimes quietly push these onto a hidden thread pool (libuv defaults to four threads) behind the async looking API. That pool has finite size and can itself become a bottleneck under concurrent load.

The cardinal rule: an event loop is cooperative, not preemptive (recall Level 2), it cannot forcibly interrupt a running callback. One CPU heavy callback that doesn't return (a big JSON parse, a synchronous crypto call, a regex with catastrophic backtracking) freezes every connection the loop is serving for the duration. await/async syntax does not protect you here, awaiting a synchronous CPU bound function still runs it to completion on the loop thread.
Common misconception: async/await makes code concurrent safe or offloads work. It only yields at genuine I/O suspension points; synchronous CPU bound code inside an async function still monopolizes the loop thread until it finishes. The fix is to explicitly offload: dispatch to a worker thread pool (appropriate for medium CPU bound work), a separate worker process (for heavy or memory intensive work, avoiding GC interference, using IPC from Level 8 to communicate back), or partition the architecture so a dedicated service handles compute heavy work while the event loop service only aggregates and routes I/O.

Prove it: For a server holding tens of thousands of mostly idle connections, explain why thread per connection fails, how an epoll based event loop serves them with a few threads, and identify a CPU heavy callback that would still stall the loop and how you'd offload it.

Level 10, Reading the Machine: Synthesizing the Whole Stack.

Capability: Given a misbehaving containerized service, write a layer by layer diagnostic runbook, which tool reveals which fact, ending with ranked likely root causes and the evidence that confirms each.

Cluster: Tool driven diagnosis, containers as namespaces + cgroups, OOM and CPU throttling.

Teaching.

The summit isn't a new mechanism, it's the fusion of the previous nine into a disciplined diagnostic method: form a hypothesis, pick the one measurement that would confirm or kill it, take it, and iterate, like a physician taking a pulse before ordering a CT scan, not the reverse. Jumping straight to strace on a hunch, before checking top, wastes time and (in production) risks doing real harm.

The tools map directly onto the ladder. top/htop reads Levels 2, 3: %CPU near 100% with low iowait means CPU bound; RSS climbing steadily over hours is the fingerprint of a leak; VIRT/VSZ being huge with modest RSS is normal and not a leak signal; load average tracks run queue depth, not CPU utilization, so high load with low CPU% points to I/O congestion, not compute. ps and read Levels 1 and 3: the state letter compresses the scheduler model, R running/ready, S interruptible sleep (normal resting state), D uninterruptible sleep (blocked inside an uninterruptible kernel operation, almost always disk/NFS, can't even be SIGKILLed until the operation finishes; sustained D state means the storage layer is stalled, not the application), Z zombie (Level 7), T stopped., (per region PSS and Private Dirty, the true owned and modified cost, versus RSS which includes shared library pages), and (RLIMIT NOFILE, from Level 5) round out the ground truth. lsof and read Level 5 directly: count vs. limit predicts an imminent EMFILE. strace reads Level 6: attach briefly (never leave it running on a hot production process, the ptrace overhead can be lethal), using the flags from Level 6 ( summary, per call timing, filters).

A symptom to rung translation table for quick triage: CPU% near 100% with low iowait becomes Level 2 (CPU bound), check top. RSS growing steadily becomes Levels 3, 4 (leak), check RSS trend then smaps. Many processes in D state with high iowait becomes Levels 2/6 (blocked in a storage syscall), check iostat and. Fd count near the limit becomes Level 5, check lsof/. Hundreds of zombies becomes Level 7 (parent not reaping), check ps for Z and pstree for the parent. Swap in use becomes Level 3, check vmstat si/so. Unexpected signal 9 exit becomes OOM kill, check. Won't respond to SIGTERM becomes Level 7 signal/PID 1 problem.

The final demystification: a Linux container is not a lightweight VM, it is ordinary processes (Level 1 applies completely) running under two kernel restraints. Namespaces restrict what a process can see: the PID namespace makes the container's first process appear as PID 1 from inside (with all the signal/reaping obligations from Level 7, many "container won't stop" bugs are exactly a PID 1 with no SIGTERM handler problem, often because a shell entrypoint script never execs into the real app, leaving the shell as PID 1 not forwarding signals); the mount namespace gives it its own filesystem view (so a path that "exists" inside might not exist at that path on the host, explaining confusing ENOENTs when tracing from host context); the network namespace gives it its own interfaces and routing table (its sockets appear via veth pairs on the host, which is why host side lsof/netstat show container internal addresses that need nsenter to interpret); the UTS namespace gives it its own hostname; the user namespace maps container UIDs to different host UIDs. Cgroups restrict what a process can use: a CPU cgroup enforces a quota (e.g., ), exceeding it doesn't error, it throttles: the scheduler suspends the process until the next accounting period even if the host has idle cores, which looks from inside like the app is just slow, with the confirming evidence being nonzero and growing throttled time in cpu.stat (this is Level 2's scheduler, just with an artificial quota layered on); a memory cgroup enforces a ceiling, exceeding it triggers the same OOM killer from Level 3, but scoped to the cgroup, with dmesg showing the kill and the diagnostic question being whether the limit is simply too tight or the app is genuinely leaking (compare RSS trend before assuming either).

Every container specific symptom thus resolves to a rung you already know: exit code 137 (SIGKILL) after climbing memory becomes OOM kill, a Level 3 story wearing a cgroup costume; slow despite idle host CPUs becomes CPU throttle, a Level 2 story; won't stop cleanly becomes Level 7's PID 1 problem; "too many open files" inside the container becomes Level 5's RLIMIT NOFILE, still enforced per process inside the namespace.

Prove it: Take a misbehaving containerized service (high CPU, climbing memory, or stalls) and write a layer by layer diagnostic runbook, which tool reveals which fact, mapped to the ladder, ending with a ranked list of likely root causes (leak, CPU bound work, swapping, fd exhaustion, cgroup OOM/throttle, blocked syscall) and the specific evidence confirming each.

Glossary.
Address space, The full range of memory addresses a process may reference; mostly unmapped on 64 bit systems, carved into text/data/heap/stack regions.
Address translation, The MMU's conversion of a virtual address to a physical one, via the page table, on every memory access.
Anonymous pipe, An in memory, nameless pipe between a parent and child, created by the shell's; disappears once both ends close.
Async signal safety, The property of functions safe to call inside a signal handler; malloc/printf are not on the (short) safe list.
Backpressure, A slow consumer causing a fast producer to block or receive EAGAIN, via finite kernel buffers, flow control, not a bug.
Blocked/sleeping state, A thread waiting on an external event, consuming zero CPU, not yet in the ready queue.
Blocking I/O, A call that doesn't return until data/space is available; the calling thread sleeps.
brk, Syscall that moves the heap boundary; malloc uses it (or mmap) under the hood.
Buffering, Accumulating writes in user space memory to amortize syscall overhead.
C10k problem, The historical challenge of ten thousand simultaneous connections, which broke thread per connection and motivated readiness multiplexing.
Call stack, The live chain of function activation frames from program start to the current call.
cgroup, Linux mechanism enforcing collective CPU/memory/etc. limits on a group of processes; the resource half of containers.
Container, Ordinary processes isolated via namespaces (visibility) and cgroups (resource limits); not a VM.
Context switch, Saving one task's CPU state and restoring another's; has direct and cache/TLB disruption cost.
Cooperative scheduling, Threads yield voluntarily rather than being preempted; used in event loops.
Concurrency, Multiple tasks in progress over overlapping time; doesn't require multiple cores.
Copy on write, Parent/child (or other sharers) share physical pages until a write forces a private copy.
CPU bound, Bottlenecked on computation; more threads than cores doesn't help.
CPU throttling, A cgroup pausing a process once its CPU quota for the period is exhausted.
Data segment (BSS), Region holding global/static variables; BSS is the zero initialized subset.
Default signal action, What the kernel does with an unhandled signal (usually terminate).
Don't block the event loop, The rule that a long callback stalls every other connection the loop serves.
Dynamic allocation, Runtime heap allocation (malloc/new/GC managed).
EACCES, Permission denied.
EAGAIN/EWOULDBLOCK, Non blocking op would have blocked; try again, not a real failure.
EMFILE/ENFILE, Per process / system wide fd limit exhausted ("too many open files").
ENOENT, No such file or directory.
epoll, Linux's scalable readiness API: O(1) registration, O(k) wakeup.
errno, Thread local code set by a failing syscall explaining why.
Event loop, Register fds+callbacks, sleep via epoll/kqueue, dispatch ready callbacks, repeat.
execve, Replaces a process's program image; same PID, new memory/code.
File descriptor, Small integer handle to an open kernel resource; uniform across files/sockets/pipes/devices.
File descriptor table, Per process array mapping fd numbers to open file descriptions.
File offset, Position for the next read/write on an open file; independent per open file description.
fork, Creates a near clone child process via copy on write; parent gets child PID, child gets 0.
Fragmentation, Free heap space scattered into pieces too small to satisfy a request.
Garbage collection, Automatic reclamation of unreachable heap memory; doesn't prevent retained reference leaks.
Graceful shutdown, Trap a termination signal, stop new work, drain in flight work, exit cleanly.
Heap, Region for dynamic, runtime lifetime allocations, managed by the runtime allocator.
init process, PID 1, ancestor of all processes, responsible for reaping orphans.
Inter process communication (IPC), Pipes, sockets, shared memory, signals, how isolated processes cooperate.
I/O bound, Bottlenecked on waiting for I/O; benefits from more threads than cores.
Kernel space, Privileged execution region where the OS runs; reached only via syscalls.
kqueue, BSD/macOS readiness API, epoll's counterpart.
Load average, Moving average of runnable + uninterruptible sleep processes; doesn't distinguish CPU vs I/O saturation.
lsof, Lists a process's open files/sockets/pipes.
Memory isolation, One process cannot read/write another's memory; enforced by per process page tables.
Memory leak, Heap memory never reclaimed, unreachable and unfree'd (manual) or retained reference (GC).
Message framing, Application level convention marking message boundaries in a boundary less byte stream.
MMU, Hardware unit translating virtual to physical addresses via page tables.
mmap, Maps a file or anonymous region into a process's address space.
Mode switch, CPU transition between user and kernel privilege, triggered by syscalls/interrupts.
Mount namespace, Isolates a process's view of the filesystem mount table.
Named pipe (FIFO), Filesystem visible pipe usable by unrelated processes.
Namespace, Kernel partitioning of a resource category (PID, mount, network, etc.) so a process sees its own view.
Network namespace, Isolated interfaces, routes, and ports.
Network socket, Fd for a TCP/UDP connection over IP.
Niceness/priority, Scheduler hint on relative importance ( 20 to 19 on Linux).
Non blocking I/O, Returns immediately with EAGAIN rather than sleeping.
open/read/write/close, The four fundamental file I/O syscalls.
OOM killer, Kernel subsystem that kills a process to reclaim memory when RAM+swap (or a cgroup limit) is exhausted.
Orphan process, Parent exited first; reparented to PID 1.
Over commit, Granting virtual memory beyond physical RAM+swap, betting not all of it is touched.
Page, Fixed size (typically 4 KB) unit of virtual/physical memory management.
Page fault (minor/major), Interrupt on accessing an unmapped page; minor resolves in kernel, major requires disk I/O.
Page table, Per process kernel structure mapping virtual to physical pages.
Parallelism, Tasks literally executing simultaneously on separate cores; a subset of concurrency.
Partial read/write, Transferring fewer bytes than requested without erroring; correct code loops.
Physical memory (RAM), The actual finite, shared silicon memory.
PID 1, The first process in a (host or container) PID namespace; special signal/reaping duties.
PID namespace, Isolated view of PID numbering.
Pipe (shell ), Anonymous pipe backed connection between two commands' stdout/stdin.
poll, Readiness syscall without select's fd count limit, still O(n) per call.
Preemption, Forcible removal of a running thread by the scheduler at time slice end.
Process, A running program instance: isolated address space, fd table, PID, ≥1 thread.
Process lifecycle, fork becomes run becomes exit becomes zombie becomes reap (or orphan becomes reparent becomes reap).
Program vs. process, Static file on disk vs. the live, resource consuming instance of it.
ps, Non interactive process table snapshot tool.
Readiness multiplexing, Asking the kernel which of many fds are ready, instead of blocking on each.
Ready queue, Runnable threads waiting for a free core.
Reaping, Parent calling wait to collect a child's exit status and free its zombie slot.
Redirection, Shell rewiring of standard fds via dup2 before exec.
RSS (resident set size), Physical RAM currently backing a process; the number that matters for memory pressure.
Running state, Actively executing on a core right now.
Scheduler, Kernel subsystem deciding which thread runs where, for how long.
Segmentation fault (SIGSEGV), Signal from an illegal memory access; default terminates the process.
select, Oldest readiness syscall; bitmask based, FD SETSIZE limited, O(n) per call.
Semaphore/mutex, Synchronization primitives for shared resource access.
Shared memory, Zero copy IPC via mapping the same physical pages; requires manual synchronization.
Signal, Asynchronous kernel delivered notification; can interrupt execution at any point.
Signal handler, Registered function invoked on signal delivery; must be async signal safe.
SIGCHLD, Sent to a parent when a child changes state; default ignore.
SIGHUP, Originally terminal disconnect; repurposed by daemons as "reload config."
SIGINT, Ctrl C; default terminate, catchable.
SIGKILL, Uncatchable, unignorable immediate termination.
SIGPIPE, Sent on writing to a pipe/socket with no reader; default terminate.
SIGSTOP/SIGCONT, Uncatchable pause / resume; basis of job control.
SIGTERM, The catchable "please stop" signal; default for kill and container stop commands.
socket/connect/accept, Core networking syscalls: create, initiate, accept a connection.
Stack, Per thread region for call frames; fixed size, grows/shrinks automatically.
Stack frame, One function call's chunk of stack memory (args, locals, return address).
Stack overflow, Crash from exceeding the stack's fixed size (deep recursion, huge locals).
Standard input/output/error (fd 0/1/2), The three fds every process starts with.
strace, Traces and prints every syscall a process makes.
Swapping, Evicting cold pages to disk to free RAM; heavy swapping causes thrashing.
System call (syscall), The only legitimate user to kernel space request mechanism.
Text/code segment, Read only, often shared region holding compiled instructions.
Thread, Execution flow inside a process; own stack/registers/PC, shares everything else.
Thread pool, Reused fixed threads avoiding per task spawn/destroy overhead.
Thread per connection, One thread per connection; simple but doesn't scale to many idle connections.
Time slice (quantum), Max CPU time granted before the scheduler reconsiders.
top/htop, Interactive live process/resource monitors.
ulimit/RLIMIT NOFILE, Per process fd count limit (soft/hard).
Uninterruptible sleep (D state), Blocked in an uninterruptible kernel op, usually disk/NFS; can't even be SIGKILLed until it returns.
Unix domain socket, Filesystem path addressed, bidirectional local socket.
User space, Unprivileged execution region where application code runs.
Virtual memory, The illusion of a large, private, contiguous address space per process.
VSZ (virtual size), Total mapped virtual address space, including untouched/shared regions; often far larger than RSS.
wait, Syscall a parent uses to block for and collect a child's exit status, reaping it.
Zombie process, Exited but unreaped child; a process table entry, no other resources.
/proc filesystem, Linux virtual filesystem exposing kernel/process state as readable files.
Observability, Inferring a running system's internal state from its external outputs (metrics, logs, traces, tool output).

TL;DR.
A process = isolated address space + PID + fd table + ≥1 thread. Threads share everything except stack/registers, so one bad thread kills the whole process; processes crash alone.
Scheduler: blocked threads cost RAM, not CPU. CPU bound parallelism tops out at core count; I/O bound work can oversubscribe threads heavily.
Virtual memory: VSZ is promises, RSS is physical reality. Minor faults are routine; major faults hit disk; sustained swapping is a death spiral; the OOM killer is over commit's bill coming due.
Stack dies at function return; heap is for lifetimes beyond the call. GC leaks are retained references; free doesn't immediately shrink RSS, judge leaks by RSS trend.
Fds are uniform handles to files/sockets/pipes; redirection is dup2 rewiring before exec. Leaked fds end in EMFILE, compare lsof count against.
Syscalls are the only door to the kernel. distinguishes "thousands of tiny calls" (fix: buffer) from "one slow blocking call" (fix: async/faster hardware).
SIGTERM is catchable, trap it, drain, exit. SIGKILL isn't. Zombies are unreaped children; PID 1 must handle signals and reap, which explains most "container won't stop" bugs.
IPC: pipes for related processes, FIFOs/Unix sockets for unrelated same host, shared memory for speed (DIY synchronization). Streams have no message boundaries, frame explicitly, loop on partial reads/writes, respect backpressure.
epoll event loops serve tens of thousands of idle connections on a few threads, but are cooperative: one CPU heavy callback stalls everything, offload it to a worker.
Containers are ordinary processes: namespaces limit what they see, cgroups what they use. Exit 137 with climbing RSS becomes cgroup OOM; slow despite idle host CPUs becomes CPU throttling (cpu.stat).


Part 5. Processes And Threads.

Lesson 1, Processes, Threads, and What "Running" Means.
A program on disk is an inert recipe; a process is the meal being cooked, same recipe, many independent kitchens, each with its own pantry and its own fire.

Tier: Beginner Lesson handle: A written breakdown of a real running program, how many processes and threads it uses, where memory is isolated versus shared, and the crash blast radius of each boundary.

Intuition.

A recipe card for chili just sits in the cabinet. It has no heat, consumes no ingredients, and you could photocopy it a hundred times without changing anything. That card is your program: a file on disk containing instructions.

Actually cooking the chili is different. Ingredients get consumed, the pot gets hot, and if it boils over, the mess is specific to your pot, your neighbor's chili is fine. That active, running instance is the process.

Now extend the analogy. You share an apartment with two roommates. The apartment is a process. Each roommate is a thread. Each of you has your own bedroom (your private stack, your own list of tasks in progress, your own place in the recipe). But you share the kitchen (the heap), the refrigerator (global variables and shared data structures), and the front door (file descriptors: the handles to files, sockets, and pipes the process has open).

That sharing is the whole point of threads, and the whole danger. One roommate knocks the soup pot off the stove and everyone's dinner is ruined, one thread corrupts a shared data structure and the entire process is now operating on garbage. Neighbors in separate apartments are safe from each other: separate processes with isolated memory cannot corrupt each other through a shared variable, because there is no shared variable.

Hold this picture: an apartment building where each apartment is a process with its own locked door and its own address (virtual address space); threads are roommates inside one apartment, able to cooperate effortlessly because they share everything, at constant risk of stepping on each other's feet.

What's actually happening.

The program file vs. the running process.

A program is a file, an ELF binary on Linux, PE/COFF on Windows, Mach O on macOS. It contains machine code instructions, read only constants, and metadata about how it wants to be loaded. It sits passively on storage. Ten engineers can all run python3 simultaneously; each gets a fully independent process, and the file on disk is read, not consumed, a recipe followed in many kitchens at once.

When you launch a program, the kernel creates a process. Concretely:

The kernel allocates a process table entry. Every process has a slot in the kernel's internal process table recording the PID (process ID), the parent PID, its state (running, sleeping, zombie, etc.), its open file descriptor table, accounting information, and a pointer to its memory map.

The kernel sets up a virtual address space. This is the process's private view of memory, divided into regions: the text segment (machine code, mapped read only from the binary), the data segment (initialized globals and statics), the BSS segment (zero initialized globals), the heap (dynamic allocations), and the stack (function call frames). More on these in Lessons 3 and 4; for now, know that this address space is private, another process cannot read or write it.

The kernel creates at least one thread. A process without a thread is a container of resources with nobody home. The first thread, the main thread, starts at the program's entry point (typically main in C or its language equivalent).

The kernel gives the process a file descriptor table. By default, three entries are pre populated: standard input (fd 0), standard output (fd 1), and standard error (fd 2). More in Lesson 5.

So: process = address space + PID + fd table + at least one thread. The process is the container of resources. The thread is what actually executes instructions.

What a thread actually is.

A thread is a flow of execution. While a process owns memory and kernel resources, a thread moves through that memory executing instructions. Every thread has three things strictly its own:

Its own program counter (instruction pointer). A register that says "I am currently executing the instruction at address X." Threads move through the code independently; they can be in completely different functions at the same instant.

Its own stack. When a function calls another function, the callee needs somewhere to store local variables and remember where to return. Each thread gets its own stack, somewhere in the process's address space but private to it by convention, not hardware enforcement, nothing stops a thread from doing pointer arithmetic into another thread's stack, but well written code never does.

Its own register set. The general purpose CPU registers belong to each thread individually. When the scheduler pauses a thread, its registers are saved; when it resumes, they are restored. This is a context switch.

Everything else is shared between all threads in the process: the heap, the text segment, the data/BSS segments, the file descriptor table, signal handlers, the working directory. When thread A writes to a global, thread B sees it. This sharing is both the power of threads (easy communication, no serialization overhead) and their danger (any thread can corrupt shared state, and the crash takes everyone down).

The diagram's takeaway: each thread privately owns only its stack, program counter, and registers, everything else in the process is shared by all threads.
Common misconception: "Threads are just lightweight processes." No, the difference is categorical, not a matter of degree. A process gets its own isolated address space; a thread never does. "Lightweight" refers only to creation and switching cost, not isolation.

The spectrum: from single threaded to distributed.

Think of this as a spectrum rather than a binary choice.

A single threaded process can only do one thing at a time: if it blocks waiting on a file, nothing else happens. Threads fix that but must synchronize (mutexes, locks) correctly or face data races. Separate processes fix the isolation problem at the cost of communication. Distributed systems buy machine level fault tolerance at the cost of network coordination.

The choice of where to draw boundaries, within one thread, between threads, between processes, across machines, is one of the most consequential architectural decisions you will make. The tradeoff is always ease of communication (threads win: just write to a shared variable) versus fault isolation (separate processes win: a crash is contained). There is no universally right answer.

Why isolation matters.

When a process accesses memory it does not own, dereferencing a null pointer, walking off the end of an array into unmapped memory, the hardware detects it. The MMU (memory management unit) sees a page not mapped into this process's address space and raises a fault; the kernel responds by sending the process a SIGSEGV signal (segmentation fault) and terminating it. The key word is process. Other processes, with their separate address spaces, are completely unaffected.

Now contrast a thread. When a thread corrupts shared memory, overwrites a pointer in a shared structure with garbage, writes past the end of a heap buffer into adjacent metadata, there is no hardware trap, because the address is valid memory belonging to the process. The corruption propagates silently. Sometime later, a completely different thread doing unrelated work dereferences the now garbage pointer and crashes. The crash report shows the victim, not the perpetrator. Debugging this is notoriously difficult.

This is why "thread vs. process boundary" is a serious engineering decision, not just a performance question. The fault isolation properties are fundamentally different.

Concurrency vs. parallelism, a first look.

These terms get conflated constantly. They are not the same.

Concurrency means more than one thing is in progress at the same time, started but not finished. A single barista juggling several drink orders is concurrent: at any instant they do one thing, but multiple tasks are underway.

Parallelism means more than one thing is literally executing at the same instant, two baristas each making a drink. True parallelism requires multiple CPU cores (or hardware threads within one core).

You can have concurrency without parallelism: a single core machine running a multi threaded server interleaves threads via the scheduler but never runs two at the same clock cycle. You can have parallelism without concurrency: two CPUs each running completely independent programs that never interact.

At Rung 1, you need only the intuition: concurrency is a design property of your program; parallelism is a hardware property of the machine. More threads does not automatically mean more speed, Rung 2 (the scheduler) explains why, and Rung 3 (virtual memory) explains the isolation machinery.

The workflow (copy this).

This is a repeatable exercise. Do it with at least one real program before moving to Rung 2.

Step 1, Open a process viewer.
Linux (terminal): htop (install with your package manager if missing) or.
macOS (terminal): htop or; Activity Monitor in the GUI.
Windows: Task Manager (Ctrl+Shift+Esc) becomes Details tab; or Process Explorer (Sysinternals).

Step 2, Choose a program you use regularly.

Good candidates: your terminal emulator, a text editor, a web browser, a database server you run locally, your language runtime (Python, Node.js, the JVM). Pick something already running right now.

Step 3, Count the processes.

In your process viewer, filter or search by the program name. How many processes appear? A simple CLI tool will have one. A web browser will have several (often one per tab or component). A database like PostgreSQL will have a cluster of worker processes.

Write down: the program name, and the number of processes you see.

Step 4, Expand to see threads.
htop: press H to toggle display of threads (they appear under the parent process).
ps: shows each thread as a separate line with its own LWP id.
macOS Activity Monitor: View becomes All Processes, Hierarchically; select a process and use Sample to see its threads.
Windows: in Task Manager's Details tab, right click the column headers becomes Select columns becomes check Threads to add a thread count column; or use Process Explorer, whose process properties include a full Threads tab.

Write down the thread count for each process you identified.

Step 5, Note the memory columns.

Look for VSZ (virtual size) and RSS (resident set size), the total claimed virtual memory and the actual physical RAM in use. These numbers will make much more sense after Rung 3, but noting them now gives you a baseline.

Step 6, Ask the blast radius question.

For each boundary you can see:
If one of these threads crashes, what happens to the other threads in the same process? (Answer: they likely all go down, they share the same address space and the kernel will terminate the process.)
If one of these processes crashes, what happens to the other processes? (Answer: they survive, each has its own isolated address space.)

Write one sentence describing the blast radius you observed.

Step 7, Produce the artifact (see next section).

Produce the artifact.

Fill in this template for the program you observed. Keep it honest, write what you actually saw, not what you expect. The paragraph of analysis at the end is the most important part.

A completed artifact for, say, Google Chrome might note: the main browser process, several renderer processes (one per tab group), a GPU process, and possibly a network service process; each renderer has multiple threads; if a renderer crashes only the affected tabs die, not the browser or other tabs; the GPU process is isolated so a driver crash does not take down the UI.

A completed artifact for a Node.js server you run locally might note: one process, one main thread (the event loop thread), plus a handful of worker threads in the libuv thread pool for file I/O; if any thread crashes (or the main event loop throws an uncaught exception), the entire server goes down.

Pitfalls.

Pitfall 1: Conflating the program file with the process, The tell: you say "the process is on disk" or talk about the binary as if it has state (memory usage, a PID). Fix: the binary is a recipe with no memory usage. Only the running instance, the process, has a PID, consumes RAM, and can crash. Multiple processes can run from the same binary simultaneously, each with completely independent state.

Pitfall 2: Thinking threads are "just lightweight processes", The tell: you treat threads as if they have process like isolation, or expect a thread crash to be contained. Fix: threads share the process's entire memory; the distinction from processes is categorical, not a matter of degree. "Lightweight" refers to the cost of creating and switching them (no new address space, no fd table copy), not to isolation.

Pitfall 3: Assuming more threads means more speed, The tell: a program is slow, so you add threads and are surprised when it gets slower or barely changes. Fix: more threads only help if work can proceed in parallel and cores are available. I/O bound work where a thread mostly waits: more threads can help. CPU bound work with no free cores: more threads mostly add context switch overhead. Heavy contention on a shared lock: more threads can make throughput worse, they wait for the lock instead of working. Thread count is a design choice with real costs, not a free speed dial.

Pitfall 4: Believing a crash always takes the whole application down, The tell: you see a process crash in the logs and assume the user visible application is dead. Fix: it depends on whether the crash was in a thread or a process, and what recovery logic exists. A multi process architecture (a browser, a microservice mesh) can survive individual process crashes if an orchestrator restarts them. A single process multi threaded app typically takes everything down when one thread hits an unrecoverable error. The boundary matters.

Pitfall 5: Conflating concurrency with parallelism, The tell: you say "I made it concurrent so it runs faster" or "only one core, so there's no concurrency." Fix: concurrency is program structure, do multiple tasks make progress in overlapping windows? Parallelism is simultaneous hardware execution. You can be concurrent on a single core (interleaved threads) and parallel without much concurrency (two cores running independent batch jobs). Performance depends on which bottleneck you address.

Pitfall 6: Assuming the kernel can always contain thread damage, The tell: "the OS will just kill the bad thread." Fix: the kernel terminates a process on a fatal signal like SIGSEGV; it has no way to surgically remove one thread and leave the process healthy, the memory corruption is already done by the time the fault is detected. Some runtimes (the JVM, the CLR) add their own isolation layer between application threads, but that is the runtime's work, not the kernel's. At the OS level, a fatal thread error is a fatal process error.

Terms used.
Program, A static file on disk (binary or script) containing instructions for the CPU. It has no PID, no memory usage, and no state. It is the recipe, not the meal.
Process, A running instance of a program. The kernel gives it a PID, a virtual address space, a file descriptor table, and at least one thread of execution. It is the meal being cooked: it consumes resources, has live state, and can crash.
Thread, A single flow of execution inside a process. It has its own stack, its own program counter, and its own register set. It shares the heap, globals, file descriptors, and all other process resources with every other thread in the same process.
Address space, The full range of memory addresses a process can potentially use. On a 64 bit system this is an astronomically large range; the OS and hardware enforce that one process cannot access another's address space.
Memory isolation, The property that one process cannot read or write the memory of another process. Enforced by the MMU and the kernel's virtual memory system. Threads within the same process do not have memory isolation from each other.
Concurrency, Multiple tasks being in progress during overlapping time periods. Does not require multiple CPU cores. A single threaded event loop is concurrent; it has multiple tasks started but not finished.
Parallelism, Multiple tasks literally executing at the same instant on separate hardware (CPU cores, hardware threads). Requires more than one execution unit.
Scheduler, The kernel component that decides which thread runs on which CPU core at any given moment. Covered in depth in Lesson 2.
Context switch, The act of pausing one thread (saving its registers and program counter to memory) and resuming another (restoring a different thread's registers and program counter). Enables the illusion of many things running at once on limited hardware.
Segmentation fault (SIGSEGV), A signal sent to a process when it accesses a memory address not mapped into its address space (or mapped without the required permissions). Typically terminates the process. Cannot directly affect other processes.
Program counter (instruction pointer), A CPU register holding the address of the instruction currently being executed by a thread. Each thread has its own.
Stack, A region of memory used to store a thread's function call frames, local variables, return addresses, and saved registers for each level of function calls currently active. Each thread has its own stack.
Heap, A region of memory used for dynamic allocations that outlive the function call that created them. Shared by all threads in a process. Where malloc/new/make and their language level equivalents draw memory from.
PID, Process identifier. A unique integer the kernel assigns to each process. Used to refer to the process in signals, entries, ps output, and system calls.

Going deeper.

You now have the foundational picture: program vs. process, process vs. thread, the cost and benefit of each boundary, and what crash isolation really means. The natural next question: you said threads "run," but if there are more threads than CPU cores, how does that work? Whose turn is it? How long do they get?

That is what Rung 2, The Scheduler answers. The scheduler is the kernel subsystem that decides, moment to moment, which thread gets the CPU. It maintains a ready queue of runnable threads, time slices them (each gets a short turn called a quantum before being preempted), and uses priority to make fairness decisions. The scheduler makes the CPU bound vs. I/O bound distinction concrete: a CPU bound thread never voluntarily gives up the CPU, while an I/O bound thread spends most of its time blocked waiting for data, yielding the CPU to others. That distinction predicts whether adding threads will help performance.

A second thread to pull on: the mechanism behind process isolation, virtual memory, is its own fascinating story. Why can two processes both have a variable at address without conflicting? Why can you allocate more virtual memory than physical RAM? Why does a fresh fork not immediately double your memory usage? Those are the questions of Rung 3, Virtual Memory and Paging. For now, treat isolation as a given; Rung 3 explains the machinery.

A third forward reference: threads share file descriptors, and a file descriptor is not just for files, it is a handle to any kernel managed I/O object: a socket, a pipe, a terminal. The "everything is a file" model is Rung 5, and it will make many confusing error messages suddenly legible.

Read: The classic treatment of this material is in Operating Systems: Three Easy Pieces (Arpaci Dusseau), freely available online. The chapters on Processes and Threads are the natural companion to this lesson.

Practice: Run the workflow in this lesson against three kinds of programs: a simple CLI tool (one process, one thread), a language runtime serving a workload (one process, multiple threads), and a program with process level isolation (a browser, a database cluster, or a containerized microservice). Write a completed artifact for each. The differences will make the spectrum feel real.

Bridge to Rung 2: After completing your artifacts, stare at the thread counts. If a program has twenty threads but you have eight cores, how do all twenty make progress? That question is the door to the scheduler.

Check yourself.
A binary on disk and three running instances of it: how many PIDs, address spaces, and copies of the file exist?
Name the three things a thread owns privately, and three things all threads in a process share.
Thread A writes past the end of a heap buffer. Why does the crash often appear in thread B, and why can't the kernel just kill thread A?
A single core machine runs a 10 thread web server. Is that concurrency, parallelism, both, or neither?
Why does Chrome use a process per tab instead of a thread per tab?

Answers
Three PIDs and three address spaces (one per process), but only one file on disk, the binary is read, not consumed, and holds no state.
Private: stack, program counter, register set. Shared: heap, globals (data/BSS), text segment, file descriptor table (also signal handlers, working directory).
The overwrite lands in valid process memory, so no hardware trap fires, the corruption spreads silently until some other thread dereferences the garbage. The kernel can only terminate the whole process on the eventual fatal signal; it cannot surgically remove one thread because the shared memory is already corrupted.
Concurrency only. The scheduler interleaves the threads so many requests are in progress at once, but with one core, no two threads ever execute at the same instant.
Fault isolation: a renderer segfault kills only that tab's process; the browser shell and other tabs have separate address spaces and survive. Threads sharing one address space would let one bad tab corrupt or crash the whole browser.

TL;DR.
Program = inert file on disk (recipe). Process = running instance with live state (the meal being cooked).
Process = address space + PID + fd table + at least one thread. The process holds resources; threads execute instructions.
Each thread privately owns its stack, program counter, and registers; all threads share the heap, globals, code, and file descriptors.
Threads vs. processes is categorical: processes get isolated address spaces (MMU enforced), threads never do. "Lightweight" means cheap to create/switch, not safe.
Cross process memory violations trap immediately (SIGSEGV kills that one process); cross thread corruption spreads silently and crashes an innocent thread later.
The architecture spectrum trades ease of communication (threads win) against fault isolation (processes/machines win). No universal right answer.
Concurrency = multiple tasks in progress (program structure). Parallelism = simultaneous execution (hardware). One core can be concurrent but never parallel.
More threads is not free speed: it helps I/O bound waiting, hurts CPU bound work with no free cores, and can worsen lock contended workloads.
A fatal thread error is a fatal process error at the OS level; only multi process designs (or runtime level sandboxes) contain the blast radius.


Part 6. The Scheduler.

The Scheduler, How One CPU Runs Many Things.
The illusion of simultaneity: A single CPU core does exactly one thing at a time, the scheduler creates the appearance of parallel progress by switching between tasks faster than you can perceive.

Tier: Beginner Lesson handle: A 3 row classification table, three real workloads labeled CPU bound or I/O bound, each with a thread count prediction and observed CPU utilization to confirm it.

Intuition.

Picture a single chef with ten dishes on the go: a risotto that needs stirring, a steak on the grill, a sauce reducing, pasta boiling, vegetables roasting. To a diner watching through the pass, all ten dishes appear to be cooking simultaneously. But follow the chef with a camera and you see the truth: put down the risotto spoon, flip the steak, stir twice, move to the sauce. Never two things at once, just switching fast enough that from a distance the switching disappears and what remains is apparent simultaneity.

That chef is your CPU core. The dishes are your processes and threads. The scheduler is the kernel logic that decides which dish gets attention right now, for how long, and what comes next.

Every switch has overhead: the chef must glance at the dish, remember where they left off, and pick up the right tool before the next useful motion. Switch every two seconds instead of every twenty, and a much larger fraction of the time goes to switching itself rather than cooking. This "remembering where I was" moment is the context switch. It costs real CPU cycles and evicts useful data from the processor's caches. The OS constantly balances two pressures: switch often enough for fairness, but not so often that switching dominates.

One more thing: some dishes go quiet on their own. Once the water boils, the pasta needs nothing for eight minutes, it is blocked, waiting for time to pass. A smart chef exploits this by making real progress on the risotto meanwhile. This is the CPU bound versus I/O bound distinction, and it is the single most useful idea in this lesson for your daily work as a developer.

What's actually happening.

The ready queue and the running state.

At any instant, every thread in the system is in one of three fundamental states:

Running means the thread is on a CPU core right now, its instructions are being fetched, decoded, and executed. On an eight core machine, at most eight threads can be running simultaneously. This is the only state where a thread makes forward progress.

Ready (sometimes called runnable) means the thread has everything it needs to run but no core is available. It waits in the ready queue; the scheduler picks from this queue when a core frees up.

Blocked (also called sleeping or waiting) means the thread cannot run even if a core is available. It is waiting for something external: a disk read, a network packet, a lock, a timer, a child process exiting. While blocked, the thread consumes zero CPU time, but its stack, state, and file descriptors still sit in RAM. The scheduler will not put it back on the ready queue until the awaited event happens.

Takeaway: a thread only ever burns CPU in Running; Blocked threads cost RAM but zero CPU, and the only way back to a core is through the ready queue.

This three state machine is the heartbeat of every operating system. Every crash, hang, and performance anomaly you ever debug will trace back to a thread being in the wrong state for too long.

Time slices, timer interrupts, and preemption.

The modern operating system is preemptive: it does not politely ask threads to share the CPU; it forcibly evicts them after a time slice (also called a quantum) expires. The mechanism is a hardware timer interrupt. The kernel programs the CPU's timer to fire at regular intervals, the exact interval varies by OS and configuration, but it is typically on the order of milliseconds. When the timer fires, control transfers to the kernel's interrupt handler, which decides whether the interrupted thread continues or something else runs.

This is what preemption means: the running thread does not know the interrupt is coming. It can be mid loop, mid function call, anywhere, and the kernel suspends it mid flight, without consultation.

Contrast cooperative scheduling, an older model where a thread runs until it voluntarily yields or makes a blocking syscall. In a cooperative system, one thread that never yields can starve everything else indefinitely. This was a real problem in early systems and still matters in some environments (certain embedded systems, and JavaScript's event loop, cooperative within its single thread). Modern desktop and server operating systems are preemptive, which is why a runaway CPU heavy process on your laptop still lets you move your mouse and open a terminal.

The context switch in detail.

When the scheduler switches threads, it performs a context switch. The "context" is everything the CPU needs to resume that thread exactly where it left off: all CPU registers (including the program counter, which tracks the next instruction), the stack pointer, floating point/vector register state, and kernel side metadata. The kernel saves this snapshot into the thread's kernel data structure, then loads the saved context of the incoming thread and resumes it. From the thread's perspective, no time passed.

The raw save/restore is fast, on the order of microseconds on modern hardware. The indirect costs are often larger:
Cache displacement: L1/L2 caches hold the outgoing thread's data and instructions. The incoming thread needs different data, causing cache misses and trips to RAM, which is dramatically slower than cache.
TLB flushing: The Translation Lookaside Buffer, a cache of virtual to physical address translations, may be partially or fully invalidated when switching between processes (less so between threads of the same process, which share an address space).
Branch predictor disruption: Branch predictors are trained on recent execution patterns; a switch partially resets that state.

None of this makes context switches catastrophic, busy systems do them constantly without drama. But they are not free, and this cost is why the CPU bound versus I/O bound distinction matters so much.

Why a sleeping thread uses no CPU but still holds memory.

When a thread calls or issues a read on a socket with no data available, it transitions to blocked. The scheduler removes it from the ready queue entirely and will not consider it again until its event fires. Zero CPU is consumed.

But the thread's memory does not disappear. Its stack is still allocated, its heap allocations remain, its open file descriptors still exist, all persisting in RAM. This is why a process with thousands of threads blocked on network I/O shows climbing memory but low CPU: each blocked thread's stack still occupies RAM. (This is one of the core arguments for event loop architectures over thread per connection, but that is rung 9's story.)
Common misconception: "A sleeping thread is still 'running' the sleep, so it uses a little CPU." No, a blocked thread is not on any core and is not even considered by the scheduler. Its cost while blocked is memory, not CPU.

Cooperative versus preemptive scheduling.

Preemptive scheduling is the norm for general purpose systems, but cooperative scheduling appears in contexts you will encounter:

In cooperative green thread runtimes (some older coroutine systems, some embedded runtimes), threads yield explicitly at defined points. Switch points are predictable, but any long CPU intensive loop that never yields blocks everything else.

In JavaScript's event loop and similar single threaded event driven systems, the model is cooperative in a specific sense: your callback runs to completion before the next one starts; the event loop never preempts a running callback. This is why "don't block the event loop" is such a mantra in Node.js, a CPU heavy callback starves all other callbacks until it finishes.

The takeaway: server code almost certainly runs in a preemptive environment; callbacks in an event driven system run in a cooperative one. The rules about long running work differ between them.

Priorities and niceness.

Not all threads are equal. Operating systems assign priorities; higher priority threads are preferred when the scheduler picks the next thread. On Linux, the nice value adjusts a process's scheduling priority: launches a CPU intensive background job at the lowest priority so it does not compete with interactive processes.

The exact algorithms, how priorities interact with time slices, what happens under contention, vary across schedulers and are quite sophisticated. What matters practically is the qualitative behavior: you can hint to the OS that one process is less urgent, and the scheduler acts on that hint. Useful for background batch work that must not interfere with latency sensitive foreground processes.

The CPU bound vs I/O bound distinction.

This is the single most practically valuable concept in this lesson. It directly answers the question developers ask constantly: "should I add more threads to make this faster?"

CPU bound work spends the vast majority of its time executing instructions, computation. Image compression, video encoding, cryptography, matrix multiplication, JSON parsing at scale, sorting large data sets. The thread is almost always running, blocking only rarely (input at the start, output at the end). Watch a CPU bound thread and you see a core pegged near 100%.

I/O bound work spends the vast majority of its time waiting for external events, disk reads, network responses, database queries, user input. The thread is almost always blocked: it wakes, does a small amount of computation, issues another I/O request, and blocks again. Watch an I/O bound thread and you see very low CPU utilization and mostly sleeping.

Most real programs lean clearly one way. A web server handling concurrent requests is almost always I/O bound: read an HTTP request (I/O), query a database (I/O), write a response (I/O), with a sliver of computation between. A scientific simulation is often CPU bound: once the input is loaded, it computes for hours.

The threading rule.

For CPU bound work: useful parallelism is bounded by the number of CPU cores. Four cores and eight CPU bound threads means four threads are always waiting in the ready queue, and all eight compete, causing more context switches, more cache evictions, more scheduler overhead. Eight threads is often slower than four. The right thread count for CPU bound work is roughly the core count.

For I/O bound work: threads spend most of their time blocked, and blocked threads consume zero CPU. So you can run many more I/O bound threads than cores, while one blocks on a database response, others run. The practical limit is not cores but memory (each thread needs a stack) and OS overhead for managing thousands of blocked entries. Tens or hundreds of concurrent I/O bound threads can all make progress without fighting over CPU time.

Takeaway: match threads to cores for CPU bound work; for I/O bound work, scale threads well past core count until memory or the external bottleneck says stop.
Common misconception: "More threads always means more throughput." For CPU bound work past the core count, extra threads add only queueing and context switch overhead, throughput plateaus or drops.

Context switch thrashing.

Run more CPU bound threads than cores and something ugly happens. With 32 CPU bound threads on a 4 core machine, each thread holds a core roughly 1/8th as often as it would with only 4 threads; the other 7/8ths of its time it sits in the ready queue. The scheduler context switches constantly, burning cycles on overhead and churning caches, achieving less useful work per second than the right thread count would.

This is thrashing. You added threads to go faster and went slower. Load average looks high, the CPU looks busy, but useful throughput is down. It is one of the most common self inflicted performance wounds in server development.

The workflow (copy this).

Use this workflow whenever you need to characterize a workload and make an informed threading decision.
Pick three workloads you want to understand. Make them concrete: "compress a 500 MB file with gzip," "fetch 100 URLs sequentially with curl/requests/fetch," "sort a list of 50 million integers." Vary them so you have candidates from both ends of the spectrum and possibly a mixed case.
Form a hypothesis for each. Does this workload spend most of its time on computation or waiting for external responses? Write down your guess: CPU bound, I/O bound, or mixed. Also predict: would adding threads beyond the core count help, hurt, or make no difference?
Run a baseline with a small, fixed thread count (try 1 thread, then number of cores threads). Note wall clock time and CPU time.
Observe CPU utilization while the workload runs. On Linux or macOS, top or htop shows per core percentages and the split between user mode, system mode, and I/O wait. On Windows, Task Manager or typeperf covers similar ground. CPU bound: expect one or more cores pegged near 100%. I/O bound: expect low CPU percentages and possibly visible I/O wait.
Scale the thread count for the I/O bound workloads. Try 10x cores, 50x cores. Throughput should improve, up to some other bottleneck (the server's response rate, the disk's bandwidth).
Scale the thread count for the CPU bound workloads. Try 2x cores, 4x cores. Throughput should plateau or worsen past the core count.
Record your observations in the artifact table below. Where prediction and observation differ, spend five minutes thinking about why, the discrepancy is where the learning is.

Produce the artifact.

Fill in this table for your three workloads. Qualitative observations ("CPU stayed near 100% on one core," "CPU stayed under 20% on all cores, response times dropped with more threads") are fine and often more useful than a single benchmark number.

Adapt the workloads to what you actually work on. If you write web services, use your service's hot path; if you write data pipelines, use a representative data file. The more concrete the workload, the more useful the observation.

Pitfalls.

Pitfall 1: Adding threads to a CPU bound task and getting slower

The tell: you spin up 32 worker threads for a CPU intensive computation on a 4 core machine, and wall clock time increases compared to 4 threads. Profiling shows high CPU usage but low useful throughput; context switch counters (visible in vmstat or on Linux) are elevated.

Fix: match thread count to core count for CPU bound work. Start at nproc (the number of available processors), not some arbitrary large number. In many languages, a thread pool sized to the CPU count is the default precisely for this reason.

Pitfall 2: Assuming high load average means high CPU utilization

The tell: top shows a load average of 20 on an 8 core machine, but the CPU columns show modest "user" and "sys" percentages with a large "wa" (I/O wait). The machine feels sluggish and you assume it needs more cores. It does not.

Fix: on Linux, load average counts threads in the running or uninterruptible sleep state, including threads blocked on disk I/O. High load can mean CPU saturation, I/O saturation, or both. Read the breakdown: wa (I/O wait), us (user CPU), sy (kernel CPU), id (idle). High wa with low us/sy is an I/O bottleneck, the fix is faster storage or fewer concurrent I/O operations, not more cores.
Common misconception: "Load average is a CPU percentage." It is a count of demanding threads, not a percentage, and on Linux it includes threads stuck in uninterruptible disk waits that use no CPU at all.

Pitfall 3: Believing context switches are free

The tell: a benchmark runs significantly slower than the theoretical maximum despite all cores being busy. Instrumentation shows threads being created and destroyed at high frequency, one per request in a naive web server, and the creation overhead alone is measurable. Even without creation/destruction, the cache eviction cost of frequent cross process switches adds up.

Fix: use thread pools rather than spawning threads per task. Reuse threads across many units of work. For very fine grained parallelism, ask whether the task granularity justifies thread overhead at all; batching small tasks reduces switch frequency.

Pitfall 4: Treating idle CPU as wasted when tasks are legitimately blocked

The tell: you see 80% CPU idle, conclude the system is underutilized, and add more threads or work. In fact those threads are blocked on a rate limited external API or a slow database that is itself the bottleneck. More threads just pile up more blocked threads, increase memory usage, and potentially overwhelm the external system.

Fix: diagnose why CPU is idle before concluding the system can take more load. If threads are blocked on I/O, the bottleneck is the I/O subsystem. Trace where threads spend their time, strace, language level profilers, and APM dashboards show whether time goes to CPU instructions or blocking syscalls.

Pitfall 5: Ignoring that one core still serializes CPU work

The tell: a "parallel" system with a thread pool, but one critical section, a global lock around a shared counter, or a single threaded event loop processing all results, serializes every thread through one point. Profiling shows heavy lock contention; most threads spend their time blocked waiting to acquire it. CPU utilization looks low even though the machine should be saturated.

Fix: logical parallelism and physical parallelism diverge whenever there is a serial bottleneck. Amdahl's Law (you need the intuition, not the formula): if 10% of your work is serial, no amount of parallelism on the other 90% gets you more than a 10x speedup, ever. Shrink critical sections, use lock free structures where appropriate, or redesign to reduce sharing.

Pitfall 6: Confusing wall clock time with CPU time

The tell: a function takes 500 ms of wall clock time in production but only 20 ms of CPU time when profiled. The developer optimizes the computation to 15 ms and sees no improvement in production latency.

Fix: the missing 480 ms is time the thread spent blocked, on I/O, on a lock, or in the ready queue. Optimizing CPU work does not touch that time. The fix lives in the I/O path: fewer blocking calls, parallelize them, cache, or use faster storage. Always profile both wall clock and CPU time to know which kind of work dominates.

Terms used.
Scheduler: The kernel subsystem that decides which thread runs on which CPU core at any given moment. Manages the ready queue and enforces time slices.
Time slice (quantum): The maximum duration a thread may run on a core before the scheduler preempts it. Measured in milliseconds on most systems.
Context switch: Saving the CPU state (registers, program counter, stack pointer) of the running thread and restoring another thread's saved state. Has direct cost (save/restore) and indirect cost (cache and TLB disruption).
Preemption: Forcibly stopping a running thread before it voluntarily yields, triggered by a hardware timer interrupt. Ensures no thread monopolizes the CPU.
Cooperative scheduling: A model where threads run until they explicitly yield or block. The opposite of preemption. Used in some specialized runtimes and event loops.
Ready queue: The data structure (often a priority queue) holding all threads in the ready state, able to run, waiting only for a free core.
Running state: The state of a thread actively executing on a CPU core.
Blocked / sleeping state: The state of a thread waiting for an external event; it cannot run even if a core is available and consumes zero CPU. Also called the waiting state.
Uninterruptible sleep: A blocked state where the thread cannot be interrupted even by signals, typically during certain kernel level I/O operations. Contributes to load average.
CPU bound: A workload that spends most of its time executing CPU instructions. Adding more threads than cores does not help and often hurts.
I/O bound: A workload that spends most of its time blocked waiting for I/O. Can benefit from many more threads than cores, since blocked threads consume no CPU.
Load average: A moving average of the number of threads in the running or uninterruptible sleep state. Equal to the core count means fully utilized; higher means threads are waiting. Does not distinguish CPU saturation from I/O saturation.
Niceness / priority: A hint to the scheduler about a thread's relative importance. On Linux, nice values range from 20 (highest priority) to +19 (lowest).
Concurrency: Multiple tasks making progress over overlapping time periods. Does not require multiple cores, one core runs threads concurrently by time slicing.
Parallelism: Multiple tasks running literally simultaneously on multiple cores. Requires multiple cores. A subset of concurrency.
top / htop: Command line tools showing real time process and system resource usage, including per core CPU percentages, memory, and load average. htop is the more user friendly full screen variant.
Observability: Understanding a system's internal state from its external outputs, here, watching CPU%, I/O wait, context switch counts, and thread states to see what the scheduler is doing.

Going deeper.

Read:
The man page on Linux documents, which exposes per thread state, voluntary and involuntary context switch counts, and much more. Reading it for a running process while your workload runs is illuminating.
The man page gives a readable overview of Linux scheduling policies and nice values without requiring kernel source archaeology.
For a qualitative understanding of the Linux Completely Fair Scheduler (CFS), search for introductory posts rather than the source code, the concepts (virtual runtime, red black tree of runnable tasks) are accessible once you have the vocabulary from this lesson.

Practice:
Run on Linux while a CPU bound process executes, then while a network heavy process executes. Watch the cs (context switches per second), us (user CPU), sy (system CPU), and wa (I/O wait) columns. The difference in profiles is the CPU bound vs I/O bound distinction made visible in numbers.
On macOS, vm stat and show similar information. On Windows, Task Manager's Performance tab and Resource Monitor's CPU tab show scheduler relevant data.
Write a small program in your language of choice that spawns N worker threads doing pure floating point arithmetic. Benchmark wall clock time as N goes from 1 to 2x your core count. Plot the results. The curve flattening or reversing past the core count is the CPU bound ceiling made concrete.

Bridge to Rung 3:
You now understand that the scheduler switches between processes and threads rapidly. But here is something that should feel slightly magical: every one of those processes, the web server, the database client, your shell, appears to have access to the machine's entire address space. A process can allocate memory at address 0x7fff000 whether it is the only process or one of two hundred. How can hundreds of processes each "own" the same address ranges without colliding?

The answer is virtual memory. Every process lives inside a private fiction of address space that the CPU and operating system maintain on its behalf. The machine maintains a per process mapping from these fictional addresses to real physical RAM locations, translated on every single memory access by a piece of hardware called the MMU. This is what Rung 3 unpacks, and it is the mechanism that makes the scheduler's multi process juggling act safe: two processes can each think they own address 0x400000 without ever touching each other's data.

Check yourself.
Name the three fundamental thread states and the event that causes each of the four main transitions between them.
A thread calls read on a socket with no data available. What state does it enter, what does it cost the system while there, and what brings it back toward a core?
Why can running 32 CPU bound threads on a 4 core machine be slower than running 4, even though the CPU looks fully busy?
top shows load average 20 on an 8 core box but us+sy is low and wa is high. What is the bottleneck, and why doesn't adding cores help?
A function shows 500 ms wall clock but 20 ms CPU time. Where did the other 480 ms go, and why won't optimizing the computation fix latency?

Answers
Running, Ready, Blocked. Ready becomes Running: scheduler assigns a core. Running becomes Ready: time slice expires (preemption) or voluntary yield. Running becomes Blocked: a syscall that cannot complete immediately (blocking read, lock wait, sleep). Blocked becomes Ready: the awaited event fires (I/O completes, lock released, timer fires).
It enters the blocked state. Cost: zero CPU, but its stack, heap, and file descriptors remain in RAM. When data arrives on the socket, the kernel moves it to Ready; it runs again when the scheduler picks it.
Only 4 threads can run at once; the other 28 sit in the ready queue. Constant preemption churns caches, TLBs, and branch predictors, so a growing fraction of CPU time goes to switching overhead instead of useful work, context switch thrashing.
I/O (typically disk). Load average counts running plus uninterruptible sleep threads, so threads stuck waiting on disk inflate it without using CPU. More cores can't speed up waiting; faster storage or fewer concurrent I/O operations can.
The thread spent 480 ms blocked, on I/O, locks, or in the ready queue. CPU optimization only shrinks the 20 ms of computation; the fix lives in the I/O path (fewer/parallel blocking calls, caching, faster storage).

TL;DR.
One core runs one thread at a time; the scheduler fakes simultaneity by switching on millisecond scale time slices driven by a hardware timer interrupt (preemption).
Every thread is Running, Ready (wants a core), or Blocked (waiting on an event); blocked threads use zero CPU but still hold memory.
A context switch saves/restores registers in microseconds, but the real cost is indirect: cache, TLB, and branch predictor churn.
Preemptive systems evict threads forcibly; cooperative systems (e.g. JavaScript's event loop) run each callback to completion, hence "don't block the event loop."
CPU bound work computes almost constantly; I/O bound work waits almost constantly. This distinction answers "should I add threads?"
CPU bound: thread count ≈ core count; more just thrashes. I/O bound: many more threads than cores is fine, until memory or the external system caps you.
Load average counts demanding threads (including uninterruptible disk waits), not CPU percentage, high load with high wa is an I/O problem.
Wall clock time = CPU time + blocked/queued time; profile both to know which to optimize.
nice lowers a process's priority so background work yields to interactive work.
To classify any workload: predict CPU vs I/O bound, run it, watch per core CPU% and I/O wait, then scale threads and see whether throughput moves.


Part 7. Virtual Memory And Paging.

L03, Virtual Memory and Paging: Why Every Process Thinks It Owns the Machine.
The comfortable lie: Every process is handed a deed to a mansion with infinite rooms; the building manager (kernel + MMU) quietly maps each room to whatever real space actually exists, and you never need to know the difference, until you do.

Tier: Novice Lesson handle: A written memory reading note for a real process, its VSZ, its RSS, the gap between them explained, and a description of what a page fault does and what would happen to that process under swap pressure.

Intuition.

Imagine moving into an apartment building. The landlord hands you 1,000 numbered keys: "Rooms 1 through 1,000, all yours." Room 1 opens onto a real, furnished room. Room 400 opens too, but the room behind it is a storeroom borrowed from the neighbor, repainted to match your wallpaper so you'd never notice.

Rooms 600 through 900 you haven't touched. Those doors lead nowhere at all, but you don't need to know that until you try one. When you do, the landlord races ahead of you, flings open a storage closet elsewhere in the building, slaps up wallpaper in five seconds, and by the time you turn the handle the room is ready. From your perspective: seamless. From the landlord's: frantic just in time provisioning.

That landlord is your kernel plus a piece of hardware called the Memory Management Unit. The keys are virtual addresses. The rooms are physical RAM. The wallpaper trick is a page fault. The borrowed storeroom is copy on write. The basement they use when real closets run out is the swap partition.

This is virtual memory, the sleight of hand that makes every process feel like the only process, lets you run programs larger than physical RAM, and, once you understand it, makes every memory metric suddenly legible.

What's Actually Happening.

Virtual Addresses vs. Physical Addresses and the MMU.

Every variable in your program has an address. On a 64 bit system that address can range up to roughly 2 48 or 2 57 depending on the architecture, an almost incomprehensibly large space. When your program says "give me the value at address 0x7fff5e3a10b8," it is using a virtual address. That number has no direct relationship to any slot in physical RAM.

Physical RAM is finite and shared. A machine with 16 GB has 2 34 bytes of real storage, shared by every process plus the kernel, yet each process may have a virtual address space individually much larger than that.

The resolution is translation. On every memory access, the CPU asks the Memory Management Unit (MMU) to translate the virtual address into a physical one. The MMU consults the page table, maintained by the kernel, stored in RAM, cached in a hardware structure called the TLB, and produces the physical address actually used to fetch or store the byte.

From your program's perspective, none of this is visible. You write to address X; the byte lands somewhere in physical RAM. You read from X; you get it back. The translation is completely transparent.

This transparency is the foundational trick. Because each process has its own page table, its own private map from virtual to physical, two processes can both use virtual address 0x400000 and access completely different physical locations. Neither can reach the other's memory, even by accident. Memory isolation, which Rung 1 described as a defining property of a process, is implemented here, at the hardware level, in the MMU.

Pages: The Unit of Everything.

Translation does not happen one byte at a time, that would be impossibly expensive. Instead, the address space is carved into fixed size chunks called pages. On almost all modern systems a page is 4,096 bytes (4 KB). Physical RAM is likewise divided into page frames of the same size, and the page table maps virtual pages to physical frames.

The MMU splits each virtual address into two parts: the high bits identify the page (the "room number"), the low bits are the offset within it (where in the room you stand). The page table translates the page number; the offset stays the same. The result is the physical address.

4 KB is a good compromise: a single page holds 4,096 characters, 1,024 32 bit integers, or 512 64 bit pointers, so most allocations and stack frames fit in a handful of pages, while the unit is large enough that page table overhead stays manageable. Large allocations, a big array, a memory mapped file, a shared library, simply map many pages.

One more important detail: a page table entry stores more than the physical frame number. It also holds permission bits, readable, writable, executable, and a present bit that says whether this mapping currently points to real physical RAM. When the present bit is zero, the MMU raises an exception. That exception is the page fault, and it is the mechanism behind almost everything interesting in this lesson.

Page Faults: The Three Kinds.

A page fault is not an error. It is the hardware telling the kernel: "I was asked to translate a virtual address, but the page table entry says there is nothing here yet. You handle it." The kernel's fault handler figures out which of three importantly different cases occurred.
Common misconception: "Page faults mean my program is broken." Minor faults are the normal mechanism by which a process acquires physical memory on first touch. Only major faults (disk I/O) and segfaults signal trouble.

Minor page fault. The page can be resolved without disk I/O, most commonly it has never been touched, so the kernel allocates a new zero filled frame (or finds an already resident page in its cache), updates the page table entry, and returns. Your program resumes without knowing it paused. This happens thousands of times at startup as a program first touches memory obtained from malloc or mmap. A minor fault costs roughly a microsecond; many thousands of them per process is completely normal.

Major page fault. The page exists but is not in physical RAM, it was evicted to swap under memory pressure, or it belongs to a memory mapped file whose data hasn't been loaded. The kernel must issue a disk read, wait for the I/O, place the page in RAM, and update the page table. This is orders of magnitude slower than a minor fault: roughly a millisecond on a spinning disk, tens to hundreds of microseconds even on an SSD. A program taking major faults frequently is thrashing, turning RAM speed operations into disk speed operations.

Segmentation fault (SIGSEGV). The address is not mapped at all, or the access violated permission bits, writing a read only page, executing data. There is no legitimate resolution, so the kernel sends SIGSEGV (signal 11); with no handler installed, the process dies with "Segmentation fault (core dumped)." Signals are covered in detail in Rung 7.

The takeaway: every memory access either translates instantly, resolves cheaply in RAM (minor), pays a disk read (major), or kills the process (segfault).

You can observe cumulative minor and major fault counts for any process in (fields 10 and 12) or via. Healthy servers show large minor counts and near zero major counts. When major counts start climbing, memory sizing has gone wrong.

Over Commit: Promising More Than You Have.

The kernel will happily grant you a virtual address space far larger than the physical RAM available. This is called over commit, and it is the default behavior on Linux.

When your program mallocs 1 GB, the C library expands the heap and the kernel records that 1 GB of virtual address space is nominally allocated, but it does not touch physical RAM or zero out a gigabyte. It makes a promise: "When you first write to each page in that region, I will find you a physical frame." This lazy materialization is called demand paging.

The payoff is enormous. Programs that reserve large buffers but use a fraction, common in dynamic languages, JVMs, anything garbage collected, pay no physical cost for the unused portions. Shared libraries loaded by many processes map to the same physical pages (until a write triggers copy on write). The OS runs more programs than would fit if everything were eagerly materialized.

The risk is equally real. Because the kernel promises more frames than exist, the system can reach a state where it cannot deliver. If a process actually touches every promised page while RAM and swap are both full, the kernel's last resort is the OOM killer: it selects a victim (roughly, largest footprint weighted by an adjustable "don't kill me" score) and terminates it. From the program's perspective: it's running, and then it's not, with a line in the kernel log reading "Out of memory: Kill process X."
Common misconception: "malloc succeeded, so the memory is mine." Under over commit, a successful malloc only reserves address space. The physical frame is found at first write, and that is when an over committed system can OOM kill you.

Swapping: When RAM Is Full.

When physical RAM fills, the kernel must evict pages to free frames. The destination is the swap partition (or swap file), a reserved area on disk.

A page replacement algorithm picks victims, broadly, it evicts pages not accessed recently (cold) and keeps actively used pages (hot). An evicted page is written to swap; its page table entry records the disk location with the present bit cleared. The next access to that virtual address triggers a major fault, and the page is read back into a free frame.

This lets a machine "run" more data than fits in RAM, the way a juggler keeps more balls in the air than their hands can hold, but every ball that hits the floor costs a stoop, and disk I/O is the stoop. If the working set, the pages your programs actively need right now, exceeds physical RAM, you enter a death spiral called thrashing: every eviction is immediately faulted back in, evicting another page that is immediately faulted back in. The CPU spends nearly all its time servicing major faults and throughput collapses.

The tell for a swapping machine: high major fault counts, high si/so in vmstat (swap in/swap out rates), slow response across the board, and near 100% disk activity with nothing obviously disk heavy running. A machine that swaps occasionally is coping. A machine that swaps continuously is drowning.

Copy on Write: A Payoff of Indirection.

One elegant benefit of the virtual to physical indirection deserves mention here, ahead of the deeper treatment of fork in Rung 7.

When a process forks, the child needs its own address space, it must not see the parent's future writes. But copying every resident page would be expensive, especially if the child immediately calls exec and discards it all. So the kernel gives the child page table entries pointing at the same physical frames as the parent, marked read only. Only when either side writes to a shared page does the kernel copy that single page, give the writer a private writable copy, and leave the other mapping on the original. This is copy on write (COW): copying deferred to the last possible moment, one page at a time.

Only the indirection layer makes this possible: virtual addresses let parent and child share frames without knowing the other exists, and the permission bits trigger the copy exactly when needed. The result is that fork is cheap, exec after fork is very cheap, and memory is shared until it genuinely needs to diverge.

The Spectrum: Four States a Page Can Be In.

Untouched mapped. A page table entry exists, from malloc, mmap, or a library load, but the page has never been accessed. Present bit zero, no physical frame. Contributes to VSZ but not RSS. Costs almost nothing.

Resident. Accessed at least once; a physical frame is assigned. Contributes to both VSZ and RSS. Readable and writable at hardware speed.

Swapped out. Once resident, then evicted under memory pressure to swap. Still contributes to VSZ (the mapping exists) but not RSS (the frame is gone). Accessing it causes a major fault.

Shared / copy on write. Resident, but the frame is also mapped by other processes, shared library code, a forked child before first write. Each process counts the page in its RSS even though one physical frame exists; tools like and smaps based PSS accounting attribute shared pages fairly.

The takeaway: a page moves between four states, and only the transitions that touch disk (swap out and major fault back in) are expensive.

Reading the Numbers: VSZ vs RSS.

Open a terminal and run top. The VIRT and RES columns are VSZ and RSS.

VSZ (Virtual Size) is the total virtual address space: program text, all loaded shared libraries, the entire heap including parts never touched, the stack, and every mmap region whether read or not. A huge VSZ is usually untouched mappings, shared library code, and reserved but unmaterialized runtime structures, not a problem.

RSS (Resident Set Size) counts physical frames currently backing the process's pages. It excludes swapped out and never touched pages. It does double count shared pages: a 50 MB shared library used by 100 processes shows up as 50 MB in each process's RSS, though only one physical copy exists.

The gap between VSZ and RSS is usually large and usually benign. Contributors:
Shared libraries mapped in many processes' VSZ, resident once.
Heap or mmap regions allocated but never written (over committed).
Memory mapped files partially resident.
Stack pages reserved but only the top few touched.

Worry about RSS when it grows unboundedly without corresponding load, that's a leak, or when it approaches available RAM, which risks swap pressure. Ignore VSZ for capacity planning.

A fairer metric than RSS is PSS (Proportional Set Size), visible in: a page shared by 10 processes contributes 1/10 to each one's PSS. PSS shows what each process "truly costs," but for day to day diagnostics RSS is the right first number.

Ways to read the numbers:

The smaps output is rich: each mapping (shared library, heap, stack, anonymous mmap) shows Size (VSZ contribution), Rss, Pss, Shared Clean, Shared Dirty, Private Clean, Private Dirty, and Swap. Reading smaps for a process using more memory than expected is one of the most effective debugging moves in this domain.

The Workflow (Copy This).

A reproducible procedure for understanding a process's memory footprint. Run it against any server process you care about.
Pick your process. Find its PID with or in top. Call it $PID.
Read the headline numbers. Run. Note VmSize (VSZ), VmRSS (resident), VmSwap (currently swapped out). Or read VIRT and RES for the process in top.
Calculate the gap. Subtract RSS from VSZ. If the gap is large (10x or more is common), note whether that's expected, a JVM, Python, or Node process always shows a large gap from shared library mappings and reserved but untouched heap.
Check for swap. If VmSwap is non zero, the kernel judged some of this process's pages cold enough to evict. Those pages will each cost a disk read (major fault) before they can be used again.
Look at fault counts. Run. Large minor counts are normal for a long running process. Major faults are the concern: even a few hundred can indicate intermittent swap or disk backed mmap activity; thousands, or a climbing count, is a red flag.
Drill into mappings. Run to see the heap mapping. Large Size with small Rss means the allocator reserved space it hasn't used, normal. Both large and growing over time, leak candidate.
Write your memory reading note. Use the artifact template below.

Produce the Artifact.

Copy and fill this template for any process you observe. Filling it forces you to actually look at the numbers and articulate what you see, more valuable than any monitoring chart.

Pitfalls.

Pitfall 1: Panicking at a Huge VSZ
The tell: you see a process with 4 GB VIRT in top and immediately file a ticket saying "process is leaking memory and needs to be killed."
Fix: VSZ is almost always misleading in isolation. Shared library mappings, JVM heap reservations, memory mapped files, and allocator reserved but untouched space all inflate VSZ without using RAM. Look at RSS. If RSS is stable and reasonable, VSZ is irrelevant to capacity concerns. Report both numbers and explain the gap before drawing conclusions.

Pitfall 2: Assuming RSS Equals Memory Allocated by Your Language
The tell: your application's internal allocator says 200 MB, RSS shows 400 MB, and you conclude there's a 200 MB mystery leak.
Fix: RSS counts all physical pages backing the process, shared library code (libc, libstdc++, framework.so files), the stack, memory mapped files, JIT compiled code pages, while the allocator reports only heap objects. The "extra" RSS is almost certainly legitimate and partly shared with other processes. Use smaps or a heap profiler to account for the difference before concluding leak.

Pitfall 3: Thinking free Instantly Returns Memory to the OS
The tell: you free a large buffer, check RSS immediately, see it hasn't dropped, and conclude the runtime is leaking.
Fix: A deep topic for Rung 4, but briefly: allocators keep freed memory pooled for reuse, because returning pages to the OS (via brk or madvise) costs syscalls and potentially TLB flushes, so they batch or defer it, sometimes indefinitely if the process will likely allocate again. To verify a true leak, watch the RSS trend across multiple allocation cycles, not point in time snapshots.

Pitfall 4: Reading Swap Usage as Healthy Caching (Conflating with Page Cache)
The tell: you see swap usage and conclude "the OS is just using swap as extra cache, that's fine."
Fix: The OS does cache file data in spare RAM, that's the page cache, shown in free as "buff/cache," and it's healthy. Swap is the opposite: pages evicted from process working sets because RAM ran short. Swap usage means live process data is sitting on disk, and every access to it costs a major fault. Structurally different phenomena with opposite performance implications.

Pitfall 5: Equating Page Fault with Error
The tell: you see thousands of page faults in profiling output or and assume the application has a bug.
Fix: Minor faults are the normal mechanism for acquiring physical memory on first touch, every fresh allocation, stack growth, and first touched library page generates one, and a long running server accumulates millions, mostly at startup or workload ramp. Concern is warranted only when major faults are nonzero and growing (swap activity), or when the minor fault rate is inexplicably high at steady state (a workload pattern that keeps touching cold memory).

Pitfall 6: Forgetting That RSS Double Counts Shared Pages
The tell: you sum RSS across all processes, get a number larger than total physical RAM, and conclude the machine is in a terrible state.
Fix: RSS counts shared pages once per process, though only one physical frame exists. If three processes each report 100 MB RSS and share a 60 MB library, combined RSS is 300 MB but actual physical RAM used is 300 − 2 no 60 = 180 MB (three 40 MB private portions plus one 60 MB shared copy). True machine level consumption is what free shows as "used." Use PSS (from smaps) for accurate per process attribution.

Terms Used.
Virtual memory, an abstraction in which each process sees a private address space that does not directly correspond to physical RAM; addresses are translated by the MMU before reaching hardware.
Physical memory (RAM), the actual silicon chips that store data; finite, shared across all processes and the kernel.
Address space, the range of virtual addresses a process may use; on a 64 bit system, this is an enormous range, most of which may be unmapped or mapped but untouched.
MMU (Memory Management Unit), a hardware component inside the CPU that intercepts every memory access and translates virtual addresses to physical ones using the page table.
Page, the fixed size unit (typically 4 KB) in which virtual address space and physical RAM are divided for mapping purposes.
Page table, a kernel maintained data structure that records, for each virtual page, the corresponding physical frame number and permission/status bits; one per process.
Address translation, the act of converting a virtual address to a physical address, performed by the MMU on every memory access using the page table.
Page fault (minor/major), an exception raised by the MMU when a virtual address is accessed but its page table entry has the present bit clear; minor faults are resolved in RAM; major faults require disk I/O.
Segmentation fault (SIGSEGV), what happens when a page fault cannot be legitimately resolved, the virtual address is unmapped, or the access violated permission bits; the kernel sends SIGSEGV to the process.
Over commit, the kernel's practice of promising more virtual memory than physical RAM exists, on the assumption that much of the promised space will never be touched.
Swapping / swap, the process of evicting pages from physical RAM to a disk backed swap partition or file, and later re reading them on major fault; turns RAM speed access into disk speed access.
Copy on write (COW), an optimization used at fork time (and elsewhere) where parent and child share physical pages until one writes; the write triggers a copy of only that page.
VSZ (Virtual Size), the total size of a process's virtual address space, including untouched, shared, and swapped pages; visible as VIRT in top.
RSS (Resident Set Size), the number of physical page frames currently in RAM backing the process's virtual pages; visible as RES in top; the primary metric for physical memory consumption.
Process, a running instance of a program with its own isolated virtual address space and system resources.
Memory isolation, the guarantee that one process cannot read or write another process's memory; enforced by the MMU through per process page tables.
/proc filesystem, a Linux virtual filesystem exposing kernel data structures as readable files; and are the primary sources of per process memory metrics.

Check yourself.
A process shows VSZ 3.2 GB and RSS 190 MB. Name three legitimate contributors to that gap.
What distinguishes a minor page fault, a major page fault, and a segmentation fault, and roughly what does each cost?
Under Linux's default over commit, what does a successful actually guarantee, and when can the process still be killed for memory?
Why can summing RSS across all processes exceed total physical RAM, and which metric fixes the attribution?
What is thrashing, and what three observable signals tell you a machine is doing it?

Answers
Shared library mappings (resident once, counted in every process's VSZ); heap/mmap regions allocated but never written (demand paging); memory mapped files only partially resident; stack space reserved but mostly untouched.
Minor: resolvable without disk I/O, kernel maps a frame that's already available (zero fill or cached), 1 µs. Major: page must be read from disk (swap or file backed mmap), tens of µs to ms. Segfault: no legal resolution, unmapped address or permission violation, kernel sends SIGSEGV and the process typically dies.
It only reserves virtual address space; physical frames are found at first write to each page. If RAM and swap are exhausted when those writes happen, the OOM killer may terminate this (or another) process, so malloc success does not guarantee usable memory.
RSS counts shared pages (libraries, unwritten COW pages) fully in every process that maps them, though one physical frame exists. PSS divides each shared page by its number of sharers for fair attribution.
Thrashing: the working set exceeds RAM, so every eviction is immediately faulted back in and the CPU spends its time servicing major faults. Signals: climbing major fault counts, high si/so in vmstat, and near 100% disk activity with system wide slowness despite no obvious disk heavy work.

Going Deeper.

Read:
The man page, especially the and sections, is the authoritative reference for what every field means. Reading it once carefully is worth more than ten blog posts.
Brendan Gregg's Systems Performance (chapters on memory) covers these metrics in production context, including how to use vmstat, sar, and tracing tools to diagnose memory pressure. His blog posts on page fault tracing are freely available and precise.
The Linux kernel's overcommit accounting documentation (in the kernel source tree's admin documentation) explains the three overcommit modes and when to change them.

Practice:
Run a long lived process (a local server, a JVM process) and observe its RSS over time. Does it grow? Stabilize? At what point?
Write a small program (any language) that allocates a large buffer and compare VSZ and RSS before and after you actually write to each page. Watch RSS jump the moment you touch memory.
Read from a running process (open the file and read it in any language). Identify the heap, stack, and shared library mappings. Note their Size vs Rss.

Bridge to Rung 4:
Now that you know every process has a virtual address space, the natural next question is: what is inside that address space? How is it organized? Where does your code live? Where do local variables go? Where do heap allocations go, and why does a stack overflow crash differently from a heap overflow?

Rung 4, The Stack, the Heap, and Where Your Variables Live, answers exactly that. It picks up where this lesson ends: we have an address space; now we will see the regions it is divided into (text, data, BSS, heap, stack, mmap), understand why the stack grows downward and the heap grows upward, and explain why free doesn't always return memory to the OS immediately (the answer lives at the boundary between the heap allocator and the kernel's brk/mmap calls). Everything in Rung 4 is built on the foundation laid here.

TL;DR.
Every memory access uses a virtual address; the MMU translates it to physical via the per process page table (cached in the TLB). Per process tables = memory isolation for free.
Memory is managed in 4 KB pages; each page table entry carries a frame number, permission bits, and a present bit.
Minor fault = mapped in RAM without disk I/O ( 1 µs, normal). Major fault = disk read (slow; frequent ones = trouble). SIGSEGV = illegal access, process dies.
Linux over commits: malloc reserves address space only; frames appear at first write, and the OOM killer is the backstop when promises can't be kept.
Swap holds evicted process pages; working set RAM becomes thrashing (watch major faults, vmstat si/so, saturated disk).
Copy on write lets fork share pages read only and copy only what's written, indirection's biggest payoff.
VSZ = whole virtual address space (usually huge, usually harmless). RSS = pages actually in RAM (the number that matters). RSS double counts shared pages; PSS attributes them fairly.
Diagnose with (VmSize/VmRSS/VmSwap), (fault counts), and (per mapping breakdown).


Part 8. Stack Heap And Allocation.

L04, The Stack, the Heap, and Where Your Variables Live.
Every variable has an address, a landlord, and an eviction date: understanding those three things turns mysterious crashes, leaks, and OOM errors into predictable, diagnosable events.

Tier: Novice Lesson handle: An annotated small program marking which values live on the stack vs heap, what happens to each at function return, and one realistic leak scenario and one stack overflow scenario described inline.

Intuition.

Picture two storage systems inside the same building, the building being one process's virtual address space (you mapped that territory in L03).

The first is a stack of plates in a diner. Every time a cook starts a new task, a plate goes on top; when the task finishes, the plate comes off the top. Strict last in, first out, you never pull a plate from the middle. The cook never thinks about cleanup: the moment the task ends, the plate is gone automatically. Fast and self managing, but only because the discipline is absolute, you cannot keep a plate after the task that owns it ends, and you cannot stack more plates than the stack is tall.

The second is a warehouse with numbered shelves. You tell the manager how many shelves you need, she hands you a ticket, and the space is yours until you hand the ticket back, across many task completions, across the whole life of the process. But shelves are finite, and if you lose your ticket (drop the pointer) without handing it back, those shelves are locked forever. Nobody reclaims them. The warehouse is the heap: flexible, long lived, but requiring conscious management, by you or by a garbage collector acting as an automatic ticket returner.

The stack and the heap are not competing designs. They serve two fundamentally different kinds of lifetime:
Automatic lifetime: the variable lives exactly as long as the function call that created it. Stack.
Managed lifetime: the variable must outlive the function that allocated it, or its size is unknown at compile time, or it is intentionally shared across many call frames. Heap.

Everything else in this lesson follows from that one distinction.

What's actually happening.

The regions inside the virtual address space.

In L03 you learned that the kernel hands each process a private virtual address space, translated to physical RAM by the MMU one page at a time. That space is not a uniform blob, when your program loads, the OS and runtime carve it into regions with different rules:

Text segment (code segment). The compiled machine instructions. Read only after loading, writing to it triggers a segmentation fault. Typically shared: ten copies of the same program map the same physical pages for text, a significant RAM saving. Calling a function jumps the CPU's instruction pointer into this region. It never grows or shrinks during execution.

Data segment and BSS. Global and static variables. The data segment holds those initialized with a non zero value at compile time (baked into the executable binary); BSS (historical name, from "block started by symbol") holds zero initialized or uninitialized globals, which the OS zero fills lazily so they consume no disk space in the executable. Both are fixed in size once the program starts. A global counter, a static lookup table, a module level string constant, those live here, not on the stack or heap.

Heap. Starting just above data/BSS (exact layout chosen by OS and linker), an expandable region for dynamic allocation, growing upward toward higher addresses. The runtime (libc's malloc, the JVM, the Go runtime, the Python interpreter) manages it. When it needs more raw memory it asks the kernel via the brk or mmap syscall (properly covered in L06), then sub allocates that chunk into the individual objects your code requests. Your code calls malloc / new / make / builds an object; the actual kernel touch is rare and batched.

Stack (per thread). At the high end of the address space, growing downward. Every thread gets its own stack, allocated at thread creation. The stack pointer register (RSP on x86 64, SP on ARM) tracks the current top. As execution descends into function calls the stack pointer moves down; as calls return, it moves back up. Stack and heap grow toward each other; if they collide, you have a stack overflow or heap exhaustion, and the process cannot continue.

One address space, five regions: code and globals are fixed, heap grows up, each thread's stack grows down.

The call stack: frames, locals, and the return address.

Every function call needs a place to store:
The arguments passed to the function
The local variables declared inside it
The return address: where execution jumps back to when the function finishes
Saved values of CPU registers the function uses temporarily

All of that, for one call, is a stack frame. On call, a frame is pushed: the stack pointer moves down by the frame's size and those items are written into the newly claimed memory. On return, the stack pointer moves back up, the frame is "popped." That memory is not zeroed or freed in any OS sense; it is simply no longer in use, and the next call will overwrite it.

Concrete consequence: local variables do not exist after the function that owns them returns. The bytes are still physically there, but the stack pointer has moved past them and the next call will overwrite them. A dangling pointer, a pointer to a local that you stashed somewhere and read after the function returned, reads whatever garbage the next call wrote there. This is one of the most common sources of undefined behavior in C and C++. Languages with ownership systems (Rust) or value semantics prevent it at compile time; in C/C++ nothing stops you.
Common misconception: popping a frame erases its memory. It doesn't, only the stack pointer moves. The old bytes linger until overwritten, which is why dangling pointer code often "works" in testing and then breaks when a different call path lands on the same memory.

Trace a concrete sequence: main calls process, which calls parse. While parse executes, the stack (bottom/high address to top/low address) looks like:

When parse returns, its frame is popped, the stack pointer moves up to the end of process's frame, and execution resumes at the saved return address. Every local parse declared is gone.

Stack overflow. The stack is a fixed size region, commonly several megabytes per thread on Linux, varying by OS and runtime, and it does not expand on demand the way the heap does. Two things exhaust it:
Deep or infinite recursion. Each call adds a frame. Recursion that never reaches its base case keeps pushing frames until the stack pointer moves into memory the OS has not mapped for the stack, a segmentation fault, typically reported as a stack overflow. Even a correct recursive algorithm overflows if input depth exceeds what the stack holds.
Large stack allocations. A large local array lives inside the frame. In C, puts one megabyte on the stack, fine once, but recursed or on a tiny stack it overflows immediately. The fix is to move large allocations to the heap.

The call stack is the runtime record of how you got here. A debugger's stack trace is exactly these frames read from memory, return addresses decoded back to function names.

The heap: dynamic allocation, manual free, and garbage collection.

The heap exists for data whose lifetime does not follow call boundaries, whose size is unknown until runtime, or that is shared across many parts of a program.

Manual allocation and deallocation (C/C++ model). (or new in C++) returns a pointer to n bytes of heap memory, yours until you call (or delete). The allocator maintains bookkeeping, typically a free list of available blocks and header metadata before each allocation, to track what is in use. On free, it marks the block available and may merge it with adjacent free blocks (coalescing) to reduce fragmentation.

Fragmentation. After many allocations and frees of varying sizes, small free blocks end up scattered among live allocations: total free space may suffice for a new large allocation, but no single contiguous block is big enough. In long running servers this causes apparent memory growth even when every allocation is eventually freed, because the runtime expanded the heap to satisfy requests that could not fit in existing free space. Worth knowing, but rarely the first thing you diagnose, look for actual leaks first.

Garbage collection. Many languages (Java, Go, Python, JavaScript, C, Ruby) manage heap lifetimes automatically. The GC periodically traces live references from known roots (globals, stack frames, CPU registers) and reclaims any heap object it cannot reach. This eliminates use after free, double free, and forgetting to free. It does not eliminate all memory issues:
Retained reference leaks. A reference you keep but no longer need, in a cache, a list, an event listener, a closure, keeps the object reachable, so the GC can never collect it. Idiomatic GC land leaks: a cache that grows without bound, a listener list that never shrinks, a closure capturing a large object past its useful life. Real leaks, GC running or not.
GC pauses. Tracing and compacting a large heap takes time; latency sensitive applications tune GC carefully. Deeper than this rung requires, but know the GC is not free.
Common misconception: "garbage collected" means "cannot leak." The GC only frees what is unreachable. Anything you still hold a reference to, however forgotten, is reachable and lives forever.

The manual to automatic spectrum runs roughly: C/C++ (fully manual) becomes Rust (ownership/borrow checker enforces lifetimes at compile time, no runtime GC) becomes Go (GC, but escape analysis keeps many values on the stack) becomes Java/C (full generational GC) becomes Python/Ruby (reference counting plus a cycle collector). Every point has tradeoffs; none removes the need to understand heap lifetime.

The kernel connection: where memory actually comes from.

The architectural fact that surprises many developers: calling malloc, or constructing an object in Java, almost never makes a syscall. The runtime obtained a large chunk of address space from the kernel at startup (asking for more when low) and sub allocates it entirely in user space. The free lists, allocation headers, and GC metadata all run in your process without crossing the kernel boundary.

The syscalls involved are brk (adjusts the top of the heap segment) and mmap (maps a new anonymous region). Both are heavyweight relative to a malloc call, so the allocator amortizes them by requesting memory in large increments (pages are typically 4 KB; the allocator might grab megabytes at once) and serving small allocations from its internal pool. You will study syscalls properly in L06; for now: malloc is fast because the kernel is largely not involved in each call.

This is also why the RSS reading from L03 can stay high after you free objects. Freed memory usually stays in the allocator's pool, still mapped, because you are likely to allocate again soon, and returning pages to the OS costs another syscall. The OS sees a large RSS; the application sees that memory as available in the free pool. This is normal, not a leak. A true leak is memory that can never be reclaimed: pointer lost without freeing (manual), or a live reference retained forever (GC).

The spectrum: where does a variable actually end up?.

The clean model, stack for locals, heap for dynamic allocation, is accurate but incomplete. Real runtimes decide more finely:

Value on stack. A local integer, float, boolean, or small struct with compile time known size whose address never escapes the function lives in a register or the stack frame. Costs nothing to allocate, nothing to free. The fastest possible storage.

Heap with a stack pointer. A dynamically allocated object lives on the heap; the local variable is a pointer to it, living on the stack. When the function returns, the pointer is gone but the heap object lives on, exactly what you want when passing ownership, building a data structure, or returning the object to a caller.

Escape analysis. Some compilers and runtimes (Go is a prominent example) determine whether a pointer to a local value escapes the function (returned, stored in a global, passed to another goroutine, etc.). If it never escapes, what looks like a heap allocation can be placed on the stack; if it escapes, it is promoted to the heap automatically. You do not control this directly, but it explains surprising profiler allocation patterns.

The decision rule: lifetime first, data that outlives the call frame needs the heap; call scoped, fixed size data belongs on the stack.

Per language details vary considerably. The portable insight: think about lifetime first. Outlives the current call frame becomes heap (or other persistent storage). Lives and dies within the call becomes stack or register.

The workflow (copy this).

Use this five step process when debugging a memory issue or onboarding to an unfamiliar codebase's allocation patterns.

Step 1: Identify the language and its memory model.
Manual (C/C++)? Ownership checked (Rust)? Garbage collected (Java, Go, Python, JS)? This determines the possible failure modes. Manual = use after free, double free, explicit leak. GC = retained reference leak, GC pause pressure. All = stack overflow, fragmentation.

Step 2: Find every local variable in the function you are examining.
For each: Is its size known at compile time? Does a pointer to it escape (returned, stored somewhere, passed to a goroutine/thread)? Fixed size and nothing escapes becomes almost certainly stack. Escapes, or explicitly heap allocated (malloc, new, make, constructor) becomes heap.

Step 3: Trace one call/return cycle manually.
Pick a function, name its caller. Walk through: frame pushed on call (what goes in it?), function executes, frame popped on return. Which locals are valid after return? If any code holds a reference to a stack local after the return, mark it as a dangling pointer bug.

Step 4: Identify every heap allocation.
Look for malloc/new/make/constructors. For each, trace the pointer: returned to a caller who owns it? Stored in a data structure? Passed to a thread? Is there a matching free/delete/close/dispose? In a GC language: does any long lived container (list, map, cache, set) keep a reference?

Step 5: Describe the leak scenario, if any.
A leak has a simple shape: something allocates, nothing ever deallocates or drops the last reference, and the allocations repeat (per loop, per request, per event). Write it out explicitly: "On each incoming HTTP request, a Context object is allocated and added to activeRequests. activeRequests is never pruned. After N requests, RSS is N times the object size and grows forever." That sentence is your leak report.

Produce the artifact.

Copy this template into the file or code review you are annotating. One row per significant variable (or allocation site). The goal is a concrete, scannable record of every storage decision.

Pitfalls.

Pitfall 1: Returning a pointer to a stack local.
The tell: a function returns the address of a local (C: ), or a reference to a local escapes into a longer lived structure. The caller uses the pointer after return and reads garbage, or worse, reads the next call's data written into the same memory, producing subtly wrong results rather than a crash.
Fix: anything that must outlive the frame must be heap allocated (or returned by copy). In C, return small structs by value, or have the caller pass in a buffer they own. Ownership system languages refuse to compile escaping references to stack data.

Pitfall 2: Assuming GC means no leaks.
The tell: RSS climbs steadily over hours or days in a GC language; the app uses a cache, listener registry, or static collection that never shrinks. Heap profiling shows many objects of one type that should be long gone.
Fix: audit every long lived container. Caches need eviction policies (LRU, TTL, max size). Listener lists need deregistration. Closures should not capture large objects they do not need. "The GC will handle it" is true only for objects with no live reference; if you hold the reference, the GC is powerless.

Pitfall 3: Blaming the OS for high RSS after freeing.
The tell: you free a large structure (clear a cache, drain a queue, finish a big batch) and RSS does not drop, so you assume a leak.
Fix: understand the two layer model. Your allocator (malloc, JVM, Go runtime) holds freed memory in its own pool rather than returning pages to the OS, intentionally, since returning pages costs a syscall and you will likely allocate again. RSS reflects memory mapped into the process, not memory live in your data structures. Measure live heap objects with a heap profiler (Valgrind's massif, JVM heap dump, Go's pprof, Python's tracemalloc). RSS is a lagging indicator.

Pitfall 4: Large stack allocations in recursive functions.
The tell: a recursive parser or tree traversal allocates a significant work buffer as a local on each call. Fine on small inputs; crashes (SIGSEGV / stack overflow) on deep inputs, with the same function appearing dozens or hundreds of times in the trace.
Fix: move the buffer to the heap (allocate once outside the recursion, pass a pointer), or convert the recursion to an explicit heap allocated stack so call depth stays shallow. Rule: if a function might recurse deeply, its frame should be small, mostly pointers, not arrays.

Pitfall 5: Confusing stack overflow with heap exhaustion / OOM.
The tell: the process crashes with a memory looking error and the first instinct is "we ran out of RAM." But the signals differ. Stack overflow: a segfault with a recognizable repeating pattern in the stack trace. Heap OOM: the allocator cannot obtain more memory (malloc returning null, new throwing OutOfMemoryError), or the kernel's OOM killer terminates the process, logged distinctly in kernel messages.
Fix: read the error carefully. Same function hundreds of times in the trace = stack overflow. Failed allocation or sudden kernel logged death = heap OOM. Different causes, fixes, and diagnostics.

Pitfall 6: Forgetting that threads multiply stack usage.
The tell: an app spawns many threads (thread per connection, large pool) and memory usage exceeds what its data structures warrant.
Fix: each thread gets its own stack, reserved as virtual address space at creation (whether physically backed or not). A thousand threads at default stack size can reserve gigabytes of virtual address space. Set a smaller stack size (, or platform thread creation options) when threads are stack light, or prefer event loop architectures (covered in L09) for thousands of concurrent connections.

Terms used.
Address space: the range of virtual memory addresses available to a process. Divided into segments with different purposes and permissions.
Text/code segment: the read only region of the address space containing the compiled machine instructions of the program.
Data segment (BSS): the region holding global and static variables. Initialized globals go in the data segment; zero initialized or uninitialized globals go in BSS.
Heap: the dynamically expandable region of the address space where long lived or variable size allocations are made. Grows upward. Managed by the runtime allocator.
Stack: the region of the address space used for function call frames. Grows downward. Per thread. Automatically managed by push on call / pop on return.
Stack frame: the block of stack memory allocated for one function call, containing that function's arguments, local variables, return address, and saved registers.
Call stack: the sequence of active stack frames at any point in execution, representing the chain of nested function calls currently in progress.
Stack overflow: a crash that occurs when the stack pointer moves outside the mapped stack region, caused by excessively deep (or infinite) recursion or very large stack allocations.
Dynamic allocation: requesting heap memory at runtime, when size or lifetime is not known at compile time. The allocator returns a pointer to the reserved block.
Garbage collection: automatic reclamation of heap memory by a runtime that traces live references and frees unreachable objects. Eliminates manual free/delete.
Memory leak: a situation in which heap memory is allocated and never reclaimed, either because the pointer is lost (manual allocation) or because a live reference is retained longer than necessary (GC language).
Fragmentation: the condition where the heap has sufficient total free space but cannot satisfy a large allocation because free blocks are non contiguous, scattered between live allocations.
Dangling pointer: a pointer that refers to memory that has been freed (heap) or is no longer valid (stack frame after return). Reading through it produces undefined behavior.
Escape analysis: a compiler/runtime optimization that determines whether a heap allocation is necessary by checking if the pointer to the data escapes the current function scope. If not, the data may be placed on the stack instead.
RSS (resident set size): the amount of physical RAM currently backing a process's virtual address space. Does not drop immediately after freeing because the allocator retains pages in its free pool.
VSZ (virtual size): the total virtual address space reserved by a process, including regions not yet backed by physical RAM.
mmap: a syscall that maps a region of virtual address space, used by allocators to obtain large chunks of heap memory from the kernel.
brk: a syscall that adjusts the end of the heap segment, another mechanism allocators use to grow the heap.
Page: the unit of virtual memory management (typically 4 KB). The MMU translates virtual addresses to physical addresses one page at a time.
MMU: the Memory Management Unit, a hardware component that performs virtual to physical address translation using the process's page table.
Segmentation fault (SIGSEGV): a crash triggered when a process accesses a virtual address it is not permitted to access, including stack overflow (accessing memory past the mapped stack), dereferencing a null pointer, or writing to a read only region.

Check yourself.
A C function returns where local buf is a local array. The caller reads through the pointer and it works in tests but fails in production. Explain both behaviors.
Your Java service's RSS grows for days. The team says "impossible, Java has a GC." Name the two distinct explanations you would check, and how you would tell them apart.
Why does malloc almost never make a syscall, and which two syscalls does the allocator use when it does need more memory from the kernel?
A recursive tree traversal crashes with SIGSEGV on large trees but not small ones. What is happening, and name two fixes.
Where do each of these live: a global config table, a local int, the machine code of main, and an object returned from a constructor in a GC language?

Answers
Returning a stack local address is a dangling pointer. After the function returns, the frame is popped but the bytes are not erased, so if no other call has reused that stack memory yet, reads "work." Any different call path that pushes a frame over the same memory overwrites it, and the pointer reads garbage. Undefined behavior either way.
(a) A retained reference leak: a cache, listener list, or static collection holds references so the GC cannot collect, a heap profiler shows one object type accumulating. (b) Allocator retention: memory was freed to the runtime's pool but not returned to the OS, the heap profiler shows live objects flat while RSS stays high. Profile live objects; RSS alone cannot distinguish them.
The runtime allocator obtains large chunks of address space from the kernel up front and sub allocates them entirely in user space, so individual allocations never cross the kernel boundary. When it needs more, it uses brk (extend the heap segment) or mmap (map a new anonymous region).
Stack overflow: each recursive call pushes a frame, and deep trees exceed the fixed stack size (especially if frames are large). Fixes: move large local buffers to the heap and pass pointers; or convert the recursion to iteration with an explicit heap allocated stack. (Raising the stack limit is a third, blunter option.)
Global config table becomes data segment (or BSS if zero initialized). Local int becomes stack frame or register. Machine code of main becomes text segment. Constructed object in a GC language becomes heap, live until unreachable.

Going deeper.

Read:
The tool (C/C++) instruments every malloc/free and reports unreachable allocations at process exit, along with the stack trace of the allocation site. Running your C program under Valgrind once is more instructive than reading about leaks for an hour.
For GC languages, look at your runtime's heap profiler: jmap/VisualVM for JVM, with heap profile for Go, Python's tracemalloc module. Each shows live object counts by type, the clearest way to spot a retained reference leak.
The shell command shows the default stack size limit on your system. Experimenting with a small recursive C program and varying this limit makes the stack overflow pitfall concrete and unforgettable.

Practice:
Take a short C program (or any language with explicit allocation). Annotate every variable using the template from "Produce the artifact." Then compile with a sanitizer ( in GCC/Clang) and deliberately trigger a stack local escape or a heap leak to see the sanitizer's report.
In a GC language you use daily, find one cache or collection populated during request handling. Ask: is there a code path where entries accumulate without eviction? Trace what holds the reference.
Run top or htop on a long running process and watch RSS over time under a load test. Whether RSS grows proportionally to load, plateaus, or climbs indefinitely tells you a great deal before you open a profiler.

Bridge to Rung 5:
You have now mapped where data lives inside a process. But processes do not live in isolation, they read files, open network connections, receive input, write output. In L05 you will learn about file descriptors: small integers that name not just files but every I/O channel a process can touch. The heap and stack tell you where your data lives in memory; file descriptors tell you how your process connects to the world outside its address space. Just as forgetting to free leaks memory, forgetting to close leaks file descriptors, and the failure mode ("too many open files") is just as real and just as diagnosable once you know the model.

Depends on: L03 (virtual memory, address spaces, MMU, VSZ vs RSS) L01 (processes, threads, why each thread has its own stack)

TL;DR.
Address space layout: text (code, read only) becomes data/BSS (globals) becomes heap growing up becomes gap becomes per thread stacks growing down.
Popped frames are not erased, dangling pointers to stack locals read whatever the next call writes there.
malloc/new almost never syscalls: the allocator sub allocates big kernel granted chunks in user space.
GC eliminates use after free, not leaks, any retained reference (cache, listener, closure) keeps an object alive forever.
High RSS after freeing is usually the allocator's free pool, not a leak; profile live objects, not RSS.
Decision rule: outlives the call frame or unknown size becomes heap; call scoped and fixed size becomes stack.


Part 9. File Descriptors.

L05, File Descriptors and the "Everything Is a File" Model.
The coat check ticket: when your program opens any resource, a file on disk, a network socket, a pipe to another process, a terminal, the kernel hands back a tiny integer. That integer is all you ever need. The resource itself lives in the kernel; you just wave the number.

Tier: Intermediate Lesson handle: An inspection of a running process's open descriptors (via lsof or ) identifying the standard streams, a demonstrated redirection, and a written account of how an fd leak causes EMFILE.

Intuition.

Picture a coat check at a concert venue. You hand over your coat; the attendant hangs it on a hook and slides a cardboard tag into your hand: "that's ticket 7." She doesn't give you the coat back or a map to the hook. She gives you a number. For the rest of the night, that number is your coat. If you forget to reclaim it, the coat hangs there forever, occupying space the venue can never free.

Every time your program opens a resource, a file on disk, a TCP connection, a pipe to a child process, the terminal, the kernel runs the same coat check operation: it keeps the resource in kernel memory and hands your process a small non negative integer. That integer is a file descriptor, or fd.

The analogy captures three things that are easy to get wrong in the abstract:
You never touch the resource directly. All reads, writes, seeks, and closes go through the number. The kernel mediates everything.
The number is local to you. Ticket 7 at your venue is not ticket 7 at the venue down the street. Each process has its own coat check: fd 7 in your process is not the same resource as fd 7 in another.
Forgetting to claim your coat is a slow burning problem. The kernel holds only a finite number of open resources per process. Keep opening files and sockets without closing them and the kernel eventually refuses to open anything new, your program fails with a cryptic "too many open files" while the disk is nowhere near full.

The second great insight of file descriptors is uniformity. The same operations, read, write, close, work on every kind of fd. You don't need to know whether fd 4 is a log file, a network connection, or the read end of a pipe: you call and the kernel routes it. This is what Unix people mean by "everything is a file." It is not a mystical claim about the nature of files; it is a pragmatic claim about the interface: one handle type, one set of operations, maximum composability.
Common misconception: "Everything is a file" does not mean everything lives on disk. It means everything is reachable through the same fd interface, sockets, pipes, terminals, and devices included. Most fds in a busy server point at things that were never files at all.

What's actually happening.

The per process fd table.

Every process in a Unix family OS carries a file descriptor table. Think of it as an array: the index is the fd number, and each slot points to an open file description, a separate kernel structure recording the resource itself, the current file offset, and the access flags the file was opened with (read only, write only, append, etc.).

This two level design is intentional and matters in practice:

Two different fds, even in two different processes, can point to the same open file description. This happens after fork (the child inherits the parent's fd table, both pointing at the same descriptions) and after dup/dup2 (you explicitly clone a slot within one process). Fds sharing an open file description share the file offset: reading from one advances the position the other sees. This matters for pipes and for understanding how works.

After fork (or dup2), two fds point at one open file description, so they share a single file offset.

The fd is an index, never the resource. The resource lives in the kernel. This distinction becomes important the moment you start passing fds between processes or cloning them via dup2.

Standard streams 0, 1, and 2.

By convention so universal it functions as law, every process starts life with three fds already open:
fd 0, standard input (stdin): the source of user input or piped data.
fd 1, standard output (stdout): the destination for normal output.
fd 2, standard error (stderr): the destination for diagnostics and errors.

Every library function that writes to "stdout" (C's printf, Python's print, Rust's ) is ultimately writing to fd 1; every "stderr" write goes to fd 2. The names label the convention; the kernel only knows 0, 1, and 2.

Run a process interactively and all three connect to the terminal device. Over SSH, they connect to the SSH channel. A daemon started at boot typically points all three at so spurious reads and writes don't block.

A critical asymmetry between fd 1 and fd 2 is buffering, and it trips up almost every developer at some point. The C standard I/O library (and languages that wrap it) buffers stdout when it is connected to a pipe or file, flushing only when the buffer fills or on request. Stderr is typically unbuffered, each write goes straight to the kernel. Consequence: if a program crashes after writing to stdout but before the buffer flushes, that output is gone; the stderr message appears, the last chunk of stdout doesn't. This is a library level choice, not kernel behavior, but it is nearly universal and worth knowing cold.

Redirection and piping as fd rewiring.

When you type, the shell is not intercepting writes after they happen. It rewires fd 1 before the program runs:

Redirection is fd table surgery in the child, done between fork and exec, the program itself never knows.

The same mechanics govern every shell redirect, open input.txt and dup2 it into fd 0., open the file and dup2 it into fd 2., dup2 the current fd 1 into fd 2. The before tells the shell "I mean fd 1, not a file named."
(pipe), the shell creates a pipe (two fds: read end, write end), dup2s the write end into the left program's fd 1 and the read end into the right program's fd 0. The programs run concurrently; data flows through the kernel pipe buffer. Pipe internals come in Rung 8.
Common misconception: and are not equivalent. Redirects apply left to right: the first sends both streams to the file; the second points stderr at wherever stdout currently points (the terminal), then redirects only stdout to the file.

This is also why grep and sed compose in pipelines without modification: they were never written to cooperate with each other. They read fd 0 and write fd 1. The shell does the wiring.

The open file offset.

Each open file description carries a file offset, the byte position of the next read or write. Every advances it by the bytes actually read; every write by the bytes written.

The offset lives in the open file description, not the fd slot. So if processes A and B each open the same file independently, they get separate open file descriptions with independent offsets and can read different parts simultaneously. But if A forks B (inheriting the fd table), they share one description and therefore one offset, reading from either advances the shared pointer.

moves the offset explicitly, that is how random access is implemented. Pipes and sockets are not seekable; lseek on them fails because "position" doesn't apply to a stream.

The offset is also how O APPEND works: on each write, the kernel atomically seeks to the end of the file before writing. That's why multiple processes appending to a log concurrently won't interleave mid line (assuming each line fits in one write call), while processes writing without O APPEND will race.

We will see in Rung 6 that open, read, write, close, and lseek are all syscalls, explicit crossings from user space into the kernel. For now, treat them as the primitive operations fds expose.

Limits: per process and system wide.

The fd table cannot grow without bound. The kernel enforces two overlapping limits:

Per process limit (RLIMIT NOFILE / ulimit n): Each process has a soft and a hard limit on simultaneously open fds. The soft limit is the enforced one; the process can raise it up to the hard limit without special privileges. Raising the hard limit requires privilege.

On most Linux systems the default soft limit is 1024, though server deployments commonly raise it to 65536 or higher. Inspect your shell's limits with:

When a process tries to open a new fd (via open, socket, pipe, dup, etc.) with its table already at the soft limit, the syscall returns with errno set to EMFILE ("too many open files", for this process).

System wide limit: The kernel also tracks total open file descriptions across all processes. When that ceiling is hit, open family calls fail with ENFILE instead. ENFILE is rare under normal loads.

The practical meaning: if your server is getting EMFILE, either the limit is too low for a legitimate workload (a server holding thousands of connections genuinely needs thousands of fds), or you have an fd leak. The remedies differ, raising the limit without diagnosing a leak merely delays the next failure.

fd inheritance across exec.

File descriptors survive execve by default. When the shell forks and execs a program, the child inherits all open fds, not just 0, 1, and 2. This is exactly what makes redirection work.

The flip side: if your program opens a file or socket and then spawns a child (fork+exec), the child has access to those fds unless you prevent it. Two mechanisms:
Call explicitly before execve.
Open with the O CLOEXEC flag, which tells the kernel to close the fd automatically during exec.

O CLOEXEC is the preferred pattern in modern code. Forgetting it causes subtle bugs: your child holds a reference to a socket, the peer never sees EOF because the child still has the write end open, and you spend an afternoon wondering why a connection hangs.

Fd inheritance returns in full detail in Rung 7 (fork, exec, wait, process lifecycle).

The spectrum: a few fds to near exhaustion.

Think of fd usage as a spectrum, not a binary "fine / broken":
A typical CLI tool opens a handful: 0, 1, 2, maybe an input file or two. It exits, and the kernel closes everything automatically. No problems.
A network server at moderate load holds hundreds to low thousands: the standard streams, a listening socket, one fd per client connection, log files. Normal and expected, the limit just has to accommodate it.
A process with an fd leak starts like the server but never releases fds, some code path (often an early returning error path) opens without closing. The table grows monotonically until the limit is hit, typically hours or days after the leak began, so the failure looks unrelated to the buggy code.

Key diagnostic insight: fd leaks are gradual. You won't see EMFILE immediately, you'll see it after a period of operation. Monitoring fd count over time beats any single snapshot.

The workflow (copy this).

This is the hands on sequence to understand and diagnose fd usage in a running process.

Step 1: Find your target PID.

Step 2: List all open file descriptors for the process.

On Linux, exposes each process's fd table as a directory of symlinks:

Each entry is named by fd number and symlinks to the resource. Pipes show as, sockets as, regular files as their path.

Alternatively, lsof produces a richer report:

The columns: COMMAND, PID, USER, FD (the fd number, with suffixes like r for read, w for write), TYPE (REG, FIFO, IPv4, IPv6, unix, CHR, etc.), NODE, NAME.

Step 3: Identify the standard streams.

In the lsof output, look for fds 0, 1, and 2. For an interactive shell, all three point to a character device like (a pseudoterminal). For a background process, you may see or a log file.

Step 4: Demonstrate redirection.

You will see fd 0 pointing to your terminal and fd 1 pointing to. The redirection wired fd 1 before exec.

Step 5: Check the fd limit and current usage.

Step 6: Simulate leak diagnosis (conceptual walkthrough).

If you suspect an fd leak, answer these in order:
What is the process's current fd count?
What is its soft limit?
Is the count growing over time?
Which fds are of what type, suspiciously many sockets, or duplicate opens of one file?
Which code paths open those resources?
Do those paths always close on every exit, including error exits?

Growing count at steady load means leak (fix the code); flat count at the limit means legitimate demand (raise the limit).

Produce the artifact.

Below is the fd inventory and leak diagnosis checklist. Fill it out for any process you are investigating.

Pitfalls.

Pitfall 1: Forgetting to close on every path

The most common fd leak. A function opens a file, does some work, and has an early return for error cases. The happy path closes the fd; the error path doesn't. Every error call leaks one fd.

The tell: fd count grows slowly over time, especially during error heavy traffic. lsof shows many fds pointing to the same file or socket type.

Fix: In C, use patterns. In Go, immediately after a successful open. In Python, use with. In Rust, RAII handles it automatically. The discipline: every successful open like call must have a corresponding close on every code path that follows, including panics, early returns, and timeouts.

Pitfall 2: Assuming fd numbers are stable identities across processes

After fork, both processes start with identical fd tables, but they independently open and close from then on, so the tables diverge. Fd 5 can end up pointing at different resources in parent and child.

The tell: Confusing logs where the "same" fd behaves differently in two processes. Subtle corruption when fd numbers collide after independent opens.

Fix: Never pass raw fd integers across process boundaries via shared memory or log files as a coordination mechanism. Use pipes, sockets, or SCM RIGHTS (Unix socket fd passing) to share actual file descriptions explicitly.

Pitfall 3: Not raising the limit for high connection servers, and not distinguishing that from a leak

A server holding 10,000 concurrent WebSocket connections needs at least that many fds plus headroom. Running it with the default 1024 causes failures that look like application bugs; many production incidents trace back to a never updated.

The tell: EMFILE in logs. right at the soft limit. Failures cluster at traffic spikes.

Fix: Set (or higher) in the init script, systemd unit, or container spec. Monitor fd count as a percentage of the limit. Do not skip leak diagnosis just because raising the limit hides the symptom, a leak eventually exhausts any limit.

Pitfall 4: Thinking stderr is buffered like stdout

In the C standard library, stdout (fd 1) is typically line buffered at a terminal and fully buffered to a pipe or file; stderr (fd 2) is unbuffered. This bites print debuggers: debug prints to stdout accumulate in a buffer when piped and may appear late, or never, if the program crashes before the flush.

The tell: Output appears out of order or disappears when running compared to directly.

Fix: Send diagnostics to stderr. In Python, or flush explicitly. In C, disables buffering if you need immediate visibility. Note the asymmetry is a C stdio convention: Go, for instance, does not buffer os.Stdout at all, writes go straight to the kernel.
Common misconception: buffering is not something the kernel does to fd 1. Once bytes reach write, the kernel treats stdout and stderr identically. The buffering lives in the language's I/O library, which is why behavior differs across languages and why fflush/ fixes it.

Pitfall 5: Double close and use after close

After, the slot is free and may be reused by the very next open. Close the stale integer a second time and you may be closing a completely different, unrelated resource that reused the slot, silent data corruption or unexpected EOF on an unrelated connection.

The tell: Intermittent, baffling failures in networking code, often only under concurrency, when a background thread recycles the fd slot between the first and second close.

Fix: Set the fd variable to after closing; guard closes with. In multi threaded code, carefully bracket fd lifetime. Prefer language level abstractions (file handle objects, RAII types) that keep the raw integer from escaping its owning scope.

Pitfall 6: Inheriting fds you didn't mean to pass to child processes

If your process opens a database connection (a socket), a log file, or a lock file and then forks+execs a child, the child inherits those fds. The remote database now sees an extra open connection; locks aren't released promptly; a sandboxed child has access to resources it should not.

The tell: Database clients see stale connections or abrupt closes. File locks linger. Connections never see EOF because a child still holds the write end.

Fix: Open sockets and sensitive files with O CLOEXEC (or SOCK CLOEXEC for sockets) so they close automatically on exec. Iterating over fds and closing them manually before exec works but is less reliable.

Terms used.
File descriptor (fd): A small non negative integer that a process uses as a handle to an open kernel resource. All I/O on the resource goes through this integer.
File descriptor table: A per process array maintained by the kernel. Each slot points to an open file description; the fd is the array index.
Open file description: A kernel structure representing one opened instance of a resource: the resource reference, the current file offset, and the access flags. Multiple fds (even across processes) can point to the same one.
Standard input (stdin, fd 0): The conventional input source for a process. By default connected to the terminal.
Standard output (stdout, fd 1): The conventional destination for normal output. Typically line buffered to a terminal, block buffered to a pipe/file (in C stdio based languages).
Standard error (stderr, fd 2): The conventional destination for diagnostic and error output. Typically unbuffered.
Redirection: A shell feature that rewires a process's fd table before exec, pointing stdin, stdout, or stderr at files or other resources instead of the terminal.
Pipe (shell ): An IPC mechanism where the kernel creates two fds (read end and write end). The shell wires the write end to the left program's fd 1 and the read end to the right program's fd 0.
File offset: The byte position of the next read or write, stored in the open file description. Advances automatically with each I/O call.: A syscall that copies the open file description pointer from oldfd into slot newfd, closing whatever was in newfd first. The primary mechanism behind shell redirection.
O CLOEXEC: A flag to open (or SOCK CLOEXEC for socket) requesting that the fd be closed automatically when the process calls exec. Prevents accidental fd inheritance.
ulimit / RLIMIT NOFILE: The per process limit on simultaneously open fds. Has a soft (enforced) value and a hard (ceiling) value. Controlled via in shells or setrlimit in code.
EMFILE: The errno value when a process tries to open a new fd but its table is at the soft limit, "too many open files" (per process).
ENFILE: The errno value when the system wide limit on open file descriptions is exhausted. Rare compared to EMFILE.
lsof: "List open files." A tool that reports every open fd for one or all processes, with resource type and name.
filesystem: A virtual filesystem on Linux exposing kernel state as files. is a directory of symlinks, one per open fd.
User space / Kernel space: The two privilege domains a CPU operates in. User space processes cannot directly manipulate kernel structures like the fd table; all such operations go through syscalls.
System call (syscall): An explicit request by user space code to execute a privileged operation in the kernel. open, read, write, close, dup2, pipe, and socket are all syscalls. Examined in depth in Rung 6.
Buffering: Accumulating small I/O operations in memory before sending them to the kernel in larger chunks. Applied by libraries (not the kernel) to improve throughput. Stdout is often buffered; stderr typically is not.

Going deeper.

Read:
The, and man pages. They are the canonical references and shorter than you expect. The ERRORS sections in particular make EMFILE and ENFILE concrete.
The path on Linux: shows the offset and flags for each fd in machine readable form.

Practice:
Run ($$ expands to your current shell's PID) and identify every fd your shell has open. Trace where each came from.
Write a tiny program (any language) that opens a file in a loop without closing it. Watch climb and observe the exact error at the limit.
Run for a few seconds on any background process. You will see every fd operation in real time, a preview of Rung 6.

Bridge to Rung 6, Syscalls:
Everything in this lesson has used phrases like "the kernel opens the resource." What actually happens at the boundary between your code and the kernel? How does transition from user space to kernel space and back? How do you turn an opaque EMFILE into a visible openat call returning?

Rung 6 answers these: the user/kernel boundary, the mode switch, strace as a transparency tool, and errno as the error signaling protocol. Once you see that open, read, write, and close are kernel entry points rather than library functions, the fd model becomes fully legible from the hardware up.

Check yourself.
After fork, the parent reads 100 bytes from an inherited fd. Where does the child's next read on that fd start, and why?
Explain the difference between and, in terms of fd table operations applied left to right.
Your server logs EMFILE. What two measurements distinguish "limit too low for legitimate load" from "fd leak," and what is the remedy for each?
A program's stderr messages arrive but its final stdout output vanishes when the program crashes mid run. What mechanism explains this, and is it kernel or library behavior?
Why does O CLOEXEC exist when you could just call close before execve?

Answers
At byte 100. Fork copies the fd table, but both fds point to the same open file description, which holds the single shared file offset.: fd 1 is dup2'd to the file first, then fd 2 is dup2'd from fd 1, both go to the file.: fd 2 first copies fd 1's current target (the terminal), then fd 1 alone is redirected to the file, stderr stays on the terminal.
Measure fd count against the soft limit, twice, some interval apart. Flat count pinned at the limit under legitimate load becomes raise RLIMIT NOFILE (e.g., systemd ) and document why. Growing count at steady workload becomes a leak; find the code path that opens without closing (usually an error/early return path) and fix every exit path.
Stdout is fully buffered when not attached to a terminal (C stdio convention); the crash discards the unflushed buffer. Stderr is unbuffered, so its writes reached the kernel immediately. Library behavior, not kernel.
close before exec has race and coverage problems, in multithreaded programs another thread can open (and a concurrently forked child inherit) an fd between open and close, and you must remember every fd on every path. O CLOEXEC marks the fd atomically at open time and the kernel closes it inside the exec path itself.

TL;DR.
An fd is a small integer index into a per process table; the resource lives in the kernel. The fd is the coat check ticket, never the coat.
One interface, read/write/close, covers files, sockets, pipes, and terminals. That uniformity is what "everything is a file" means.
Two levels: fd table slot becomes open file description (offset + flags) becomes resource. Fds from fork/dup2 share one description and therefore one offset.
Every process starts with fd 0 (stdin), 1 (stdout), 2 (stderr). Stdout is library buffered; stderr isn't, crash time output loss lives here.
Shell redirection and pipes are dup2 calls on the child's fd table between fork and exec; the program can't tell.
Fds survive exec by default, use O CLOEXEC to keep children from inheriting sockets and lock files.
Hitting the per process limit becomes EMFILE; hitting the system wide limit becomes ENFILE (rare).
Diagnose with. Growing count at steady load = leak (fix code); flat count at the limit = legitimate demand (raise limit).
Close on every exit path; after closing, forget the integer, slots get reused, and double close kills unrelated resources.


Part 10. Syscalls And Strace.

Syscalls, The Only Door Between Your Code and the Kernel.
Every privileged action your program takes is a request, not a command: your code never directly touches hardware, it knocks on the kernel's door via a syscall, waits for staff to handle it, and gets back a result.

Tier: Intermediate Lesson handle: An strace run on a small program with a written narration of its OS level behavior, identification of a failing syscall by its errno, and a verdict on whether any slowness is "too many syscalls" or "one slow syscall."

Intuition.

Imagine you're a guest at a large hotel. Your room is comfortable, private, and self contained. But there are things you cannot do yourself: you can't walk into the kitchen and cook, you can't open the safe behind the front desk, and you absolutely cannot wander into other guests' rooms.

When you need something outside your room, you call the front desk. A staff member handles your request, they enter the kitchen, access the safe, do whatever privileged work is needed, then call you back with the result. You never see the kitchen. You just make requests and receive answers.

Your code is the hotel guest. The kernel is the hotel staff. Your process's private address space is your room. The CPU, disk, network card, and filesystem are the kitchen, the wiring, the safe. The syscall is the phone call to the front desk.

This is the foundation of the entire security and stability model. If any program could directly command the disk controller, one buggy program could corrupt every file on the machine. If any program could directly read physical memory, one process could steal another's secrets. The user/kernel boundary exists so the kernel can enforce policy: check permissions, validate sizes, prevent one process from starving another, and ensure all hardware access goes through code that knows what it's doing.

You already use syscalls constantly without thinking about it. Every time your program opens a file, writes to stdout, allocates a large chunk of memory, creates a socket, or spawns a child process, that's a syscall.

strace is the tool that makes this stream visible. It intercepts every syscall and prints it in readable form. Once you can read strace output, a black box program becomes a narrated story: here it opened a file, here it failed to find a config, here it blocked waiting for network data, here it looped sending tiny writes. That story is the lesson.

What's actually happening.

User mode and kernel mode.

Modern CPUs have hardware enforced privilege levels. On x86 these are called "rings", ring 0 is the most privileged (the kernel runs here), ring 3 the least (your code runs here). Code in ring 3 simply cannot execute certain instructions or write certain control registers. If it tries, the CPU raises a fault, the kernel gets control, and your process typically dies with a segfault. This isn't a software convention that a clever hack can bypass, it is enforced by transistors, on every instruction, with no way around it.

When your program wants something privileged, it doesn't call a kernel function the way it calls printf. It executes a special CPU instruction, on Linux/x86 64 the syscall instruction; on older 32 bit x86, which transitions the CPU from user mode to kernel mode in a controlled way, jumping to one fixed entry point inside the kernel.

From your program's perspective, write in libc looks like a normal function call. But inside that libc wrapper is the syscall instruction that crosses the boundary. The wrapper loads arguments into the right registers and translates a negative return value into errno. You see a function call; underneath is a controlled hardware trap.
Common misconception: "A syscall is just a function call into the kernel." It is not, it is a hardware mediated privilege transition. That is why a syscall costs hundreds of nanoseconds to microseconds while a plain function call costs a few nanoseconds, and why the mode switch (staying in the same process) is still different from a full context switch (the scheduler picking a different process).

The controlled transition in detail.

When the syscall instruction fires:
The CPU atomically switches privilege level from ring 3 to ring 0 and jumps to the kernel's registered entry point.
The kernel saves user registers on the kernel stack so your program's execution state can be restored later.
The kernel reads the syscall number (in rax on x86 64) and dispatches through a table to the right handler function.
The kernel does the privileged work: validates the arguments (is this file descriptor valid? does this process have permission?), performs the operation, and prepares a result.
The kernel places the return value in rax. If it's negative, the C library translates the absolute value into errno.
The sysret instruction fires, switching back to ring 3, restoring user registers, and resuming your program right after the syscall instruction.

One write call is really a round trip through a hardware privilege switch, that round trip, not the bytes moved, is the fixed cost you pay per syscall.

The whole trip is fast by human standards but expensive by CPU standards: a simple function call takes a few nanoseconds; a syscall takes hundreds of nanoseconds to a few microseconds, because of the mode switch, register save/restore, potential TLB effects, and the possibility that the scheduler runs a different process before returning to yours. This cost is the core reason buffering matters, and we'll come back to it shortly.

Canonical syscalls grouped by job.

Think of syscalls in functional families rather than memorizing a flat list of hundreds. These are the groups you'll encounter most often.

I/O family, L5's file descriptors in action

Every syscall in this family operates on a file descriptor, a small integer that names everything: a real file, a socket, a pipe, a terminal, a device., opens or creates a file and returns a new fd. Flags control read/write/create/truncate behavior; mode sets permissions if a new file is created. Returns and sets errno on failure., reads up to count bytes from fd into buf. Returns the number of bytes actually read, which can be less than count (a partial read, always handle this). Returns at end of file., writes up to count bytes from buf to fd. Can also transfer fewer bytes than requested (a partial write, always handle this). A return of with EPIPE means the other end of a pipe or socket is closed., releases the fd. Failing to call this leaks the fd until the process exits, the EMFILE / "too many open files" error from L5. Note that close does not guarantee the data has reached disk; durability requires fsync., moves the file offset for the next read or write.
/, retrieves file metadata: size, permissions, modification time.

Memory family, connecting to L3 and L4, maps a region of virtual address space. It can back that region with a file (reads page fault in file data), with nothing (anonymous mapping, how malloc gets large chunks from the OS), or with a device. This is the syscall behind large heap allocations and behind dynamic linking, the linker uses mmap to load shared libraries., releases a mapping.
/, adjusts the top of the heap segment. Historically used directly by malloc; modern allocators prefer mmap for most allocations. You rarely call brk yourself, but you'll see it in strace output from simple programs., changes protection flags on a mapped region (read/write/execute). The mechanism by which copy on write pages become writable, and how stack guard pages get set to no access.

Process family, forward reference to L7

These get full treatment in L7 (Signals and the Process Lifecycle), but they appear in strace output constantly, so name them now.
fork, creates a copy of the calling process. The child is nearly identical (same memory, same open fds, same signal state) but gets a new PID and a return value of 0, while the parent gets the child's PID. The kernel uses copy on write so forking a large process is cheap until either side modifies memory., replaces the current process image with a new program. The process keeps its PID and open file descriptors (unless opened with O CLOEXEC) but gets an entirely new address space loaded from the binary. fork + execve is how a shell spawns a command.
/, a parent waits for a child to change state (exit, stop, resume). This reaps zombies and collects exit codes., the more general version that Linux threads use. pthread create ultimately calls clone with flags that say "share this address space and fd table." Threads are processes with shared memory, at the kernel level., terminates the entire thread group (the normal way a process exits). exit in C calls this.
getpid / getppid, return the process ID and parent process ID.

Networking family, forward reference to L8, creates a socket and returns an fd. The domain is AF INET (IPv4), AF INET6 (IPv6), or AF UNIX (local socket). The type is SOCK STREAM (TCP like) or SOCK DGRAM (UDP like)., initiates a connection. For TCP, this triggers the three way handshake., assigns an address to a socket (used by servers to claim a port)., marks the socket as passive (accepting connections), with a queue size., blocks until a client connects, then returns a new fd for that connection.
send / recv / sendto / recvfrom, send and receive data on sockets; essentially write and read with extra addressing options.
setsockopt / getsockopt, configure socket behavior (timeouts, buffer sizes, SO REUSEADDR, etc.).

Other useful ones you'll see in strace, a catch all for device specific control that doesn't fit a clean read/write model. Terminal control, disk geometry, network interface configuration., file control: get/set fd flags (like O NONBLOCK), duplicate an fd, set advisory locks.
/, wait for one or more fds to become ready. The precursor to the epoll/kqueue story in L9., the fast userspace mutex, the building block of threading primitives. Rarely called directly but constantly present in strace output from multithreaded programs.

The cost spectrum: from pure compute to syscall bound to latency bound.

Not all programs use syscalls the same way. Placing your program on this spectrum tells you what's actually limiting it.

Pure compute end: A tight numerical computation (matrix multiplication, sorting an in memory array) does almost no syscalls, input once, compute, output once. If it's slow, the answer is almost never "reduce syscalls"; you need better algorithms or vectorization. strace shows a few calls at startup and shutdown, then silence.

Chatty I/O middle: A program that writes one byte at a time, or reads one line at a time from a socket with no buffering, can make millions of tiny syscalls. Each one crosses the boundary, does a few bytes of work, and returns, the mode switch overhead, multiplied millions of times, dominates the actual work. The fix is buffering: accumulate 64 KB in a user space buffer and hand it to the kernel in one write. The stdio library (fwrite, printf, etc.) does exactly this. The syscall work is the same; the per call overhead is amortized across many bytes.

Blocked in one syscall end: A program waiting on a slow network call, a disk read, a sleep, or a lock is latency bound. The syscall count is small; the problem is one call waiting on an external event. strace shows this clearly: one call with a long duration. The fix is not batching, it's faster hardware, asynchrony, timeouts, or reconsidering why you're blocking.

The summary table sorts your program into one of three buckets, and each bucket has a completely different fix.

Why buffering matters (and how it connects to L5).

When you use a language's standard I/O library rather than calling the OS directly, you get a buffering layer that lives entirely in user space. Python's file objects, Java's BufferedReader, C's stdio, all maintain an in memory buffer. When you call print in Python, most of the time no syscall happens: the string goes into the buffer. Only when the buffer fills, or you call flush, or the file is closed, does a real write syscall reach the kernel.

This is one reason you sometimes see "missing output" when a process crashes, the buffer was never flushed. And it's why on a buffered Python program shows far fewer write syscalls than the number of print calls in your code.

The file descriptors from L5 are the inputs to all these I/O syscalls. The syscall boundary is where the fd, just a number in your process, gets handed to the kernel, which looks up what it actually refers to (disk file, socket, pipe) and dispatches accordingly. This indirection is what makes "everything is a file" work at the syscall level: is the same instruction whether fd 4 is a disk file or a TCP socket.

strace: the syscall telescope.

strace works via a kernel feature called ptrace. When you run, the kernel stops your program and notifies strace before every syscall entry and after every return. strace reads the arguments, records the return value, prints a human readable line, and lets the program resume.

Each line of strace output has a consistent structure:

For example:

Line 1: the program opened read only with close on exec, and received fd 3 (success). Line 2: it read 832 bytes from fd 3, the buffer contents shown as a partial dump, and got all 832 bytes it asked for. Line 3: it closed fd 3; return 0 means success.

When a syscall fails, the return value is and strace appends the errno name and description:

This single line tells you: the program tried to open, the file doesn't exist, and the call failed with ENOENT. Compare that to the debugging experience without strace: the program silently does nothing, or prints "configuration error" with no details.

Useful strace flags you'll actually use, show only the listed syscalls. Reduces noise., show all file related syscalls. Useful for debugging path problems., show all networking syscalls., append the time spent in each syscall. Invaluable for finding the one slow call., print a summary table at the end: calls per syscall, total time, error count. Perfect for the "too many syscalls vs one slow syscall" classification., attach to an already running process., follow forks. Without this, strace only traces the initial process., write output to a file instead of stderr. Essential when output is large., prefix each line with an absolute timestamp. Useful when correlating with logs.

On macOS: The equivalent tool is dtruss (requires disabling SIP or using a VM) or dtrace. The output format is similar but not identical, and syscall names differ in places. On Solaris/illumos, truss is the analog. The concepts are identical; the exact names and numbers are platform specific. This lesson focuses on Linux/strace; adapt as needed.

Recognizing errno values.

errno is the universal failure language of the POSIX syscall interface. Every failing syscall returns and deposits a specific error code in the thread local errno variable. The C library, and every language runtime built on it, translates these codes into exceptions, error objects, or error strings.

The ones you must recognize on sight:
ENOENT (No such file or directory), the path, or some component of it, doesn't exist. Very common. Check the path, the working directory, and that the file was actually created before this code runs.
EACCES (Permission denied), the file exists but your process lacks permission. Check file permissions, the user the process runs as, and whether a parent directory is missing execute permission.
EPERM (Operation not permitted), a system level rather than filesystem level permission failure: killing a process you don't own, setting a privileged socket option without root.
ENOENT vs EACCES confusion: a wrong path gives ENOENT; an existing path you can't read gives EACCES. Commonly confused; strace disambiguates them instantly.
EAGAIN / EWOULDBLOCK, the operation would block, but the fd was opened with O NONBLOCK. Not a permanent error; it means "try again later." This is the engine of non blocking I/O (L9).
EMFILE (Too many open files), the process hit its file descriptor limit (from L5: ). Every open, socket, or accept can fail with this. Fix: close fds you're done with, or raise the limit.
ENFILE, similar, but a system wide limit rather than per process.
EPIPE, you wrote to a pipe or socket whose reading end is closed. This also generates a SIGPIPE signal; unhandled, it kills your process silently.
ECONNREFUSED, TCP connect failed because nothing is listening on that port.
ETIMEDOUT, the operation timed out at the network layer.
EINTR, the syscall was interrupted by a signal (L7). This is normal. Most code must retry syscalls that return EINTR; many libraries handle this transparently.
Common misconception: every return means something is broken. Several errnos are normal control flow, not failures: EAGAIN means "not ready yet, retry later," and EINTR means "a signal arrived mid call, retry." Treating either as fatal is a classic source of sporadic, unreproducible "bugs."

The workflow (copy this).

This is a repeatable procedure for using strace to understand and diagnose any program.

Step 1: Run strace with summary mode first.

This produces a table like:

Read the table: which syscall consumed the most time? How many calls? Any errors? This immediately tells you whether you're looking at a "many small calls" problem or a "one slow call" problem. A program making 20,000 write calls is in the first camp; a program making 5 read calls with 62% of time in read is in the second.

Step 2: If you see errors, narrow to the failing calls.

Every line with is a failing syscall. Look at the errno name after the, then look left: what path or fd was it operating on? Now you have a specific failure to investigate.

Step 3: If the program hangs or is slow, add timing.

The flag appends to each line. Sort by that number to find the slowest calls. A blocking read on a socket waiting for data shows a time in the seconds range; a tight loop of tiny write calls shows hundreds of lines each taking microseconds, a different diagnosis.

Step 4: If you need full detail, trace everything but limit noise.

follows forks (essential for programs that spawn children). adds absolute timestamps. writes to a file so you can analyze it. Then:

Step 5: Attach to a running process.

If the program is already running and behaving oddly:

This attaches without restarting. Useful in staging environments where the bug only appears after warmup.

Step 6: Write your narration.

After collecting the trace, write a brief narration in prose. Something like: "The program starts, opens the dynamic linker cache and the shared libraries it needs, reads its config file from (succeeds), attempts to connect to port 5432 on localhost (fails with ECONNREFUSED, the database isn't running), then exits with code 1." This narration is the artifact.

Produce the artifact.

Copy this worksheet template. Fill it in for the strace run you do for practice (suggested: strace a small Python or shell script that opens a file, reads it, and exits; or strace ).

Pitfalls.

Pitfall 1: Stracing in production without understanding the overhead

The tell: you attach to a production process to investigate a slowdown, and the slowdown gets dramatically worse, or the process dies.

Fix: strace uses ptrace, which stops the tracee at every syscall boundary and waits for strace to read the state. This can slow a syscall heavy process by a factor of ten or more. Never attach strace to a latency sensitive production service without understanding this cost. Prefer (summary mode) over full tracing when possible. For lightweight production tracing, use perf or eBPF based tools (bpftrace), which have much lower overhead. strace is a development and staging tool first.

Pitfall 2: Reading EAGAIN as a permanent error

The tell: your non blocking socket code logs "error: resource temporarily unavailable" and you think something is broken. In fact the program works fine, you're alarming on a normal condition.

Fix: EAGAIN (aka EWOULDBLOCK) does not mean the operation failed. It means "this fd is non blocking and the operation would have blocked, so I'm returning immediately." The correct response is to wait (via poll/epoll) until the fd is ready and try again. Treating EAGAIN as fatal is a very common bug in non blocking I/O code. L9 covers this in depth.

Pitfall 3: Ignoring buffering and blaming the OS for syscall bound slowness

The tell: you profile a program writing logs and find it's slow. You blame "disk I/O." But shows 500,000 write calls, each writing 40 bytes. The disk isn't slow, you're making too many trips to the front desk.

Fix: Add a buffering layer. Use your language's buffered I/O APIs (BufferedWriter in Java, bufio.Writer in Go, stdio in C, Python's default file buffering). If you're writing a custom protocol, accumulate data and flush in larger chunks. A single 64 KB write is far cheaper than 1,638 writes of 40 bytes, even though the total bytes are the same.

Pitfall 4: Assuming syscall names and numbers are identical across operating systems

The tell: you read a Linux strace guide, then run on macOS or FreeBSD and can't find epoll wait or openat. Or you hard code a syscall number in assembly and it works on one kernel but not another.

Fix: Syscall numbers are not stable across operating systems, nor across architectures on the same OS (x86, ARM, and x86 64 all have different numbers). Names differ too: macOS uses open where modern Linux libc routes through openat; macOS's kqueue is the analog of Linux's epoll but an entirely different API. Never hard code syscall numbers except in kernel adjacent code. Use the C library wrappers, and expect strace output names to differ on non Linux systems.

Pitfall 5: Missing that one blocked read can masquerade as a hang

The tell: your program stops responding entirely. You assume it's deadlocked or in an infinite loop. You check CPU usage and it's zero. You add debug prints but they don't appear.

Fix: A process blocked in a syscall (most commonly read on a socket or pipe, waiting for data that never arrives) uses zero CPU and makes no progress. It looks like a hang but it's a blocked I/O wait. shows exactly which syscall the process is stuck in, often on a socket where the other side isn't sending, or where the connection silently dropped and the kernel doesn't yet know. Fixes: timeouts, SO KEEPALIVE, better shutdown signaling, or non blocking I/O with a timeout in the event loop.

Pitfall 6: Over relying on strace output and missing the library buffering layer

The tell: you're debugging why your Python program seems to drop log lines, and you count write syscalls in strace output. You find far fewer write calls than print calls in your code. You conclude the prints aren't running.

Fix: Python's file objects buffer by default. Most print calls don't produce a write syscall, the string goes into Python's internal buffer, and the syscall happens only on flush. Syscall count and application level call count don't correspond 1:1. If you need to see every logical write, use the application's own logging or. strace shows OS level calls, not language level calls. Both views are useful; they answer different questions.
Common misconception: "strace shows me what my program is doing." More precisely, it shows what your program asks the kernel to do. Everything that happens purely in user space, buffered writes that haven't flushed, in memory computation, small mallocs served from the allocator's existing pool, is invisible to strace.

Terms used.
User space: The memory and execution environment where your application code runs. Code here cannot directly access hardware or other processes' memory.
Kernel space: The protected memory and execution environment where the OS kernel runs. All hardware access happens here.
Mode switch: The CPU transition between user mode (ring 3) and kernel mode (ring 0), triggered by a syscall, interrupt, or exception. Significantly more expensive than a normal function call.
System call (syscall): A request from user space code to the kernel to perform a privileged operation. The only legitimate way across the user/kernel boundary.
open / read / write / close: The four core I/O syscalls. Open returns a file descriptor; read and write transfer bytes through it; close releases it.
mmap: The syscall that maps a region of virtual address space, optionally backed by a file. Used for large memory allocations and loading shared libraries.
brk: The syscall that adjusts the top of a process's heap segment. Used by malloc for small allocations.
fork: Creates a new process as a copy of the current one, using copy on write memory.
execve: Replaces the current process's image with a new program, keeping the PID.
wait: A family of syscalls (waitpid, wait4) that let a parent process collect the exit status of a child.
socket / connect / accept: The syscalls for creating network connections. Socket creates the endpoint; connect establishes it (client); accept waits for one (server).
errno: A thread local integer set by failing syscalls to indicate the specific reason for failure. C library functions expose this via the errno variable; other languages wrap it in exceptions.
ENOENT: errno value meaning "no such file or directory." The requested path does not exist.
EACCES: errno value meaning "permission denied." The file exists but your process lacks the required permission.
EAGAIN / EWOULDBLOCK: errno value meaning "operation would block." Returned by non blocking I/O operations when the fd isn't ready. Not a permanent error.
Buffering: Accumulating data in a user space buffer before making a syscall, to reduce the number of costly mode switches. Implemented by standard library I/O wrappers.
strace: A Linux debugging tool that intercepts and displays all syscalls made by a process (and its children, with ). Uses the ptrace kernel mechanism.
File descriptor: A small non negative integer that names an open file, socket, pipe, or other I/O resource within a process. The input to every I/O syscall.
Partial read / partial write: When a read or write syscall transfers fewer bytes than requested. Normal behavior; correct code loops until the full count is transferred or end of file is reached.
Blocking I/O: I/O operations that suspend the calling thread until the operation completes.
Non blocking I/O: I/O operations that return immediately with EAGAIN if they would block, allowing the caller to do other work and retry.
EMFILE: errno value meaning "too many open files." The process has reached its per process file descriptor limit.
ptrace: The Linux kernel mechanism that allows one process to observe and control another. The foundation of strace, gdb, and other debuggers.

Check yourself.
Why can't a user space program simply call a kernel function directly, and what mechanism does it use instead?
A syscall costs hundreds of nanoseconds while a function call costs a few. Name the specific things that make the syscall path more expensive, and name the standard technique that amortizes this cost for I/O.
In strace output you see. What exactly is true about, and how does this differ from?
A colleague's service is "hung": zero CPU, no output, no crash. What one strace command would you run, and what would you expect to see if it's a blocked I/O wait rather than a deadlock or infinite loop?
on a slow log writing program shows 500,000 write calls of 40 bytes each. Classify the problem on the cost spectrum and state the fix.

Answers
The CPU's hardware privilege levels (ring 3 vs ring 0) forbid user code from executing privileged instructions or touching kernel memory, enforced by the hardware itself. Instead the program executes the syscall instruction, which performs a controlled trap to a fixed kernel entry point; the kernel validates the request, does the work, and returns via sysret.
The privilege mode switch, saving/restoring user registers, dispatching through the syscall table, argument validation, potential TLB effects, and the chance the scheduler runs another process before returning. The amortization technique is user space buffering: accumulate data (e.g., 64 KB) and make one big write instead of many tiny ones.
EACCES means the file (and the path to it) exists but the process lacks permission to open it read only, check file/directory permissions and the process's user. ENOENT would mean the path (or a component of it) does not exist at all.
(optionally with ). If it's a blocked I/O wait you'd see the process sitting inside a single syscall, typically on a socket or pipe, with no new lines appearing. A deadlock on a userspace lock would typically show it stuck in futex; an infinite CPU loop would show high CPU and few or no syscalls.
Chatty I/O, "too many small syscalls." The per call mode switch overhead dominates. Fix: add a buffering layer (language buffered I/O or manual accumulation) so the same bytes flow through far fewer write calls.

Going deeper.

Read:
The page for any syscall covers exact argument semantics, all possible errno values, and edge cases., these are short, precise, and worth reading in full once.
The strace man page  documents every flag. The filter expressions are especially useful in production adjacent debugging.
For the cost model of syscalls in more depth: search for articles on "vDSO" (virtual dynamic shared object), Linux's mechanism for making certain very frequent "syscalls" (like gettimeofday) so cheap they don't actually cross the boundary at all, by mapping kernel maintained data into user space.

Practice:
strace and read every line of output. Identify the dynamic linker startup sequence (the openat calls loading files before main runs), the directory read, and the cleanup.
Write a Python script that opens a file, reads it line by line, and closes it. strace it. Compare the number of Python level reads to the number of read syscalls. Explain the difference.
Write a version of the same script that calls open with buffering disabled ( in Python) and strace it again. Now the syscall count matches the read count.
Time the two versions on a large file. Observe the performance difference and connect it to what strace shows.
Use on a failing program (try running a program that references a config file that doesn't exist). Identify the ENOENT in the summary table's error column.

Bridge to Rung 7, Signals and the Process Lifecycle:

In this lesson, fork, execve, and wait appeared in the syscall taxonomy. You now know these are the kernel level primitives behind all process creation and reaping. Rung 7 picks up exactly where that left off: what happens between fork and the final wait? How does a parent learn that a child exited? The answer is SIGCHLD, a signal. Signals are asynchronous interrupts that can arrive at any moment, including while a syscall is running (causing EINTR, which you saw briefly here). Rung 7 explains the full process lifecycle, birth, running, stopped, zombie, reaped, and the signal model that governs asynchronous communication between the kernel, processes, and their parents. If you've ever wondered why a container's PID 1 has special responsibilities around signal handling and zombie reaping, that answer lives entirely in Rung 7.

TL;DR.
Your code runs in ring 3; the kernel runs in ring 0. Hardware, not convention, blocks user code from privileged operations. The syscall is the only door through.
A syscall is a controlled hardware trap (syscall becomes kernel table dispatch becomes sysret), costing hundreds of ns to µs versus a few ns for a function call.
Learn syscalls by family: I/O (open/read/write/close), memory (mmap/brk/mprotect), process (fork/execve/wait/clone), network (socket/connect/accept), plus ioctl, fcntl, poll, futex.
Programs live on a cost spectrum: pure compute (few syscalls, fix the algorithm), chatty I/O (millions of tiny calls, fix with buffering), latency bound (one slow blocking call, fix with timeouts/async).
Standard libraries buffer in user space: many prints can equal one write syscall. Crashed before flush explains "missing output."
strace (via ptrace) prints every syscall: name, args, return value, and errno on failure. Start with (summary), then for timing, to filter, for children, to attach.
Know your errnos on sight: ENOENT (path missing), EACCES (permission), EAGAIN (would block, retry, not an error), EMFILE (fd limit), EPIPE (reader gone), ECONNREFUSED, EINTR (signal, retry).
Zero CPU "hangs" are usually one blocked syscall, shows exactly which.
strace is heavyweight (10x+ slowdown possible); in production prefer perf or eBPF tools.
The deliverable: an strace run, a prose narration of the program's OS level story, the failing syscall + errno, and a verdict, too many syscalls, or one slow one.


Part 11. Signals And Process Lifecycle.

L07, Signals and the Process Lifecycle.
Fire alarm, not a phone call: a signal interrupts your process asynchronously, some you can choose how to handle, one (SIGKILL) yanks you out of the building with no chance to grab your coat.

Tier: Advanced Lesson handle: A graceful shutdown handler design (pseudocode or real code) that traps SIGTERM, drains in flight work, and exits cleanly, plus a written explanation of zombie processes, why SIGKILL cannot be caught, and the PID 1 reaping problem.

Intuition.

Picture two interruptions while you're mid way through assembling furniture. The first is a phone call: polite and synchronous. You finish tightening the bolt, then decide whether to answer. This is how most software communication works, a request lands in a buffer and your code handles it on its own schedule.

The second is a fire alarm. It does not wait for the bolt. The OS hijacks your instruction stream mid flight and says "deal with this now." You can decide how to respond, or pre register a response, but one alarm, SIGKILL, gives you no choice at all. No coat, no keys, no clean shutdown. You are simply gone.

Signals are the fire alarm mechanism of Unix: asynchronous notifications delivered by the kernel to a running process. Understanding them is the difference between a service that shuts down gracefully, flushing buffers, completing in flight requests, releasing locks, and one that leaves a database half written and its clients holding dead connections.

The process lifecycle is the larger story signals fit inside. Processes are born via fork, replaced with new programs via execve, and die by calling exit or receiving a fatal signal. But dying is not instantaneous: a dead process lingers as a zombie until its parent collects its exit status. Orphans, zombies, and the special responsibilities of PID 1 all grow from this single lifecycle.

What's actually happening.

The common signals and their meaning.

Signals are small integers. The kernel defines a fixed vocabulary, typically around 30 to 35 standard signals depending on the platform, each with a name, a number, a default action, and a story about when it arrives.

SIGINT (signal 2), Ctrl C. The terminal driver sends it to the foreground process group. Default: terminate. Interactive programs typically catch it for a clean stop or an "are you sure?"

SIGTERM (signal 15), the polite stop. What sends by default, and what orchestrators send when they want a service to stop. Default action is termination, but unlike SIGKILL it can be caught. A well written daemon intercepts SIGTERM, cleans up, and exits voluntarily. This is the foundation of graceful shutdown.

SIGKILL (signal 9), the uncatchable terminator. It never reaches your signal handler: it cannot be caught, blocked, or ignored. This is by design, if a process has gone rogue or wedged, the operator must be able to end it unconditionally. A process killed this way gets no chance to clean up.

SIGSTOP and SIGCONT, a pair. SIGSTOP suspends a process; SIGCONT resumes it. Like SIGKILL, SIGSTOP cannot be caught or ignored. This is how the shell implements job control: Ctrl Z sends SIGSTOP to the foreground job, fg/bg send SIGCONT.

SIGHUP (signal 1), originally "the terminal line hung up" (modem disconnect). Modern daemons repurpose it as a reload signal: re reads config without restarting. Background processes that lose their controlling terminal also receive SIGHUP, which is why programs run under nohup ignore it.

SIGCHLD, sent to a parent when a child changes state (exits, stops, resumes). Default: ignore. A parent that tracks children registers a SIGCHLD handler (calling waitpid with WNOHANG inside it) to collect exit statuses without blocking. More on this under zombies.

SIGSEGV (signal 11), illegal memory access: unmapped address, write to a read only page, null pointer dereference. The MMU detects the page table violation (covered in Rung 3) and the kernel delivers SIGSEGV. Default: terminate with core dump. You can technically catch it, but unless you're writing a JVM style runtime or fault isolation layer, don't, by the time it fires, memory is likely corrupt.

SIGPIPE (signal 13), delivered when you write to a pipe or socket whose read end has closed. Classic case, after head exits, cat's next write raises SIGPIPE. Default is termination, fine for shell pipelines but fatal for servers: without care, one client disconnecting can silently kill your process. Servers must ignore SIGPIPE, or use the MSG NOSIGNAL flag on send (or the platform specific SO NOSIGPIPE socket option).

Catchable vs. uncatchable, and why kill 9 always wins.

Every signal has one of three dispositions you can configure:
Default action, what the kernel does with no handler registered. Common defaults: terminate, terminate with core dump, ignore, stop.
Custom handler, a function you register. The OS saves process state, runs your handler, then resumes where it left off (or your handler calls exit).
Ignored, the kernel discards the signal entirely.

The exceptions are SIGKILL and SIGSTOP: they cannot be caught, blocked, or ignored. This is an architectural guarantee, the kernel needs an unconditional way to terminate or suspend any process, otherwise a buggy or malicious program could make itself immortal by catching every signal.

The signal mask is a per thread bitmask of currently blocked signals (held pending, delivered later). You can block signals around a critical section to keep a handler from firing at a bad moment, but SIGKILL and SIGSTOP bypass the mask entirely.
Common misconception: "My program can trap if I register a handler for it." No, fails (returns an error) and the handler is never installed. If you need cleanup on shutdown, it must hang off SIGTERM; SIGKILL is precisely the path that skips you.

The lifecycle: fork becomes execve becomes run becomes exit becomes zombie becomes reap.

fork clones the calling process. The child gets a copy of the parent's virtual address space, open file descriptors, signal dispositions, and nearly everything else. The one difference is fork's return value: the parent receives the child's PID, the child receives zero, which is how each side knows which one it is.

Copy on write (Rung 3) means the kernel doesn't duplicate memory pages immediately: both processes share the same physical pages, marked read only, and the first write to a page triggers a fault that makes a private copy for the writer. fork is therefore cheap for processes that immediately call execve.

execve replaces the calling process's memory image, text, data, heap, stack, with a new program. What survives: the PID, the open file descriptors (unless marked close on exec), and the entry in the process table. This is why you can open a log file before execing a child and the child inherits the descriptor.

The fork+execve dance is the universal Unix recipe for launching a child program: fork to create a copy, execve in the child to load the new program, wait in the parent to synchronize with completion.

exit begins the death sequence. File descriptors close, heap memory is freed, stdio buffers flush, but the process does not vanish from the process table. The kernel retains a stub: PID, exit status, timing and resource usage info, kept so the parent can read it. At this point the process is a zombie.

wait / waitpid is how the parent collects the exit status. wait blocks until any child exits; targets a specific child. Once the parent calls it, the kernel removes the zombie from the process table. The process is fully gone.

Every process ends as a zombie until its parent reaps it with wait, death and disappearance are two separate steps.

A zombie is harmless in small numbers, it is just a row in a table. But a parent that never calls wait accumulates one zombie per child, each holding a PID, and PID space is finite. Exhaust it and no new processes can be created on the system. Zombie accumulation is a real operational hazard in servers that spawn many short lived children.

Zombies and orphans, the two failure modes.

Zombie (also called defunct): the child exited but the parent has not yet called wait. Shows in ps as state Z with. The fix is always in the parent: call wait, register a SIGCHLD handler that calls waitpid in a loop, or on Linux set SIGCHLD to SIG IGN (which tells the kernel to auto reap children).

Orphan: the parent exits before the child. The kernel reparents the child to PID 1 (the init process), which is specifically designed to call wait and reap anything reparented to it. This is one of the core duties of an init system.

The two cases are opposite asymmetries: a zombie has a parent who won't collect; an orphan has no parent at all.
Common misconception: "Zombies waste CPU and memory, just them." A zombie is already dead: it runs no code and holds no memory beyond its process table stub, and no signal can affect it. The only way a zombie disappears is being reaped, by its parent, or by init after the parent dies. Kill (or fix) the parent, not the zombie.

Async signal safety, the hidden constraint inside handlers.

Signal handlers can interrupt your process at virtually any point, including mid malloc or mid printf. If your main code is halfway through malloc (holding the heap lock) and your handler also calls malloc, you get deadlock or heap corruption.

POSIX therefore defines a short list of async signal safe functions, safe to call from a handler: write (the raw syscall, not printf), exit, signal, kill, read, and a handful more. Notably absent: malloc, free, and all of stdio (printf, fprintf, fflush).

The practical rule: handlers should do almost nothing. Set a flag  and return. The main loop checks the flag and does the real work in normal program flow, where every function is fair game.

The workflow (copy this).

Designing a graceful shutdown for a server process:
Identify what needs draining. What is "in flight"? HTTP requests? Database transactions? Messages dequeued but not yet acknowledged? Write the list down, it is your shutdown checklist.
Stop accepting new work. On SIGTERM, stop accepting new connections or pulling new messages (stop accept, stop the poll loop). New work will be routed to another instance by your orchestrator.
Drain existing work with a timeout. Wait for in flight work to complete, with a deadline at or below your orchestrator's grace period. If the deadline passes, log what was abandoned and exit anyway. An infinite drain is not graceful; it is a hang.
Release resources in dependency order. Close database connections after transactions complete. Flush write buffers before closing file descriptors. Release locks.
Exit with a meaningful code. for clean success, non zero for abnormal exit, your orchestrator and monitoring depend on it.
Handle the second signal. If a second SIGTERM/SIGINT arrives mid drain, exit immediately: first signal sets shutdown requested; second signal forces exit (e.g. exit).
Test it. Send SIGTERM to a running instance and verify the drain sequence in the logs. Then test the timeout path (artificially slow a handler) and the second signal path. These are all real operational scenarios.

Graceful shutdown is a race between your bounded drain and the orchestrator's grace period, win it by keeping your timeout shorter.

Produce the artifact.

Graceful shutdown handler template (pseudocode).

Lifecycle and reaping checklist.

Pitfalls.

Pitfall 1: Doing heavy work inside a signal handler
The tell: your server occasionally deadlocks or crashes only during shutdown, and the stack trace shows malloc or printf called from a signal handler.
Fix: handlers must only set a flag and return. Move all cleanup into the main loop, which polls the flag. Never call malloc, free, printf, fflush, or any locking function from a handler.

Pitfall 2: Trying to catch or ignore SIGKILL
The tell: you register a SIGKILL handler expecting a chance to clean up, and it silently has no effect, the process is just killed.
Fix: SIGKILL (and SIGSTOP) cannot be caught, blocked, or ignored. Full stop. Design shutdown around SIGTERM. If SIGKILL is being used on your service in production, your SIGTERM handler is probably hanging, fix the drain timeout, not the signal disposition.

Pitfall 3: No SIGTERM handler, so every deploy hard kills in flight requests
The tell: requests cut off mid response during deployments; error rate spikes on every push; clients see connection resets.
Fix: register a SIGTERM handler that stops the accept loop and drains current requests. Coordinate the drain timeout with your orchestrator's grace period (Kubernetes terminationGracePeriodSeconds, etc.). Most orchestrators send SIGTERM, wait out the grace period, then send SIGKILL.

Pitfall 4: Forgetting to reap children, zombie accumulation
The tell: shows growing zombie counts; eventually fork fails with EAGAIN ("resource temporarily unavailable").
Fix: for every fork, a corresponding waitpid. In a server spawning many short lived children, register a SIGCHLD handler that calls in a loop, the loop matters because multiple children can exit while a single SIGCHLD is pending. Alternatively, on Linux, set SIGCHLD to SIG IGN and the kernel auto reaps.

Pitfall 5: Running the application as PID 1 without init semantics
The tell: inside a container, consistently takes the full grace period before the container dies (it times out and sends SIGKILL); or zombies accumulate inside the container namespace.
Fix: PID 1 gets special kernel treatment, signals with default dispositions (including SIGTERM) are ignored unless PID 1 has installed a handler, because the kernel assumes PID 1 is an init process. Your app as PID 1 must explicitly handle SIGTERM or it will not respond to, and it must reap reparented orphans. Use tini or as PID 1 with your app as its child; in Docker, does this automatically.

Pitfall 6: Ignoring SIGPIPE and dying on broken connections
The tell: your server terminates unexpectedly with no error log entry, especially when a client disconnects mid stream, SIGPIPE's default action terminates silently.
Fix: set SIGPIPE to SIG IGN at startup, or use MSG NOSIGNAL on each send. Once ignored, writes to a closed pipe/socket return 1 with, which you handle per connection instead of dying globally.

Terms used.
Signal: an asynchronous notification sent by the kernel (or another process) to a running process, identified by a small integer. Signals interrupt the process at an arbitrary point.
SIGINT: signal 2; sent to the foreground process group by the terminal driver when the user presses Ctrl C. Default action: terminate.
SIGTERM: signal 15; the conventional "please stop" signal sent by kill by default and by orchestrators. Catchable. Default action: terminate.
SIGKILL: signal 9; the unconditional kill. Cannot be caught, blocked, or ignored. The kernel delivers it directly.
SIGSTOP / SIGCONT: SIGSTOP suspends a process (also cannot be caught); SIGCONT resumes a stopped process. Basis of shell job control.
SIGHUP: signal 1; originally "hangup" on terminal disconnect, repurposed by daemons as a reload configuration signal.
SIGCHLD: sent to a parent when a child process changes state (exits, stops, resumes). Default action: ignore.
SIGPIPE: sent when a process writes to a pipe or socket whose read end is closed. Default action: terminate.
Signal handler: a function registered with the OS that executes when the named signal is delivered. Runs asynchronously, interrupting the normal instruction stream.
Async signal safety: a property of functions that makes them safe to call from a signal handler. Only a short POSIX defined list qualifies; malloc, printf, and fflush do not.
Default signal action: what the kernel does when a signal arrives and no handler is registered. Common defaults: terminate, terminate with core dump, ignore, stop.
Graceful shutdown: the process of stopping a server in an orderly way, stopping new work, finishing in flight work, flushing state, releasing resources, then exiting.
Process lifecycle: the sequence a Unix process follows: created via fork, image optionally replaced via execve, runs until exit or a fatal signal, exists briefly as a zombie, then reaped by the parent via wait.
Zombie process: a process that has exited but whose entry in the process table has not yet been collected by the parent calling wait. Visible in ps as state Z or.
Orphan process: a process whose parent has exited. The kernel automatically reparents orphans to PID 1, which is responsible for reaping them.
Reaping: the act of calling wait or waitpid to collect a child's exit status and remove its entry from the process table, eliminating the zombie.
init process: the first process in a Unix system, always assigned PID 1. Responsible for starting services and reaping orphaned processes. In containers, this role must be played by the first process in the container's PID namespace.
PID 1: the process with process ID 1. Receives special kernel treatment: SIGTERM is ignored by default (the kernel assumes it is init). Must explicitly handle signals and reap children.
fork: the syscall that creates a new process by cloning the caller. Parent receives the child's PID; child receives 0. Uses copy on write for the address space.
execve: the syscall that replaces the calling process's memory image with a new program. The PID and open file descriptors survive; everything else is replaced.
wait / waitpid: syscalls that block until a child changes state and collect its exit status, removing the zombie entry from the process table.
Copy on write: the optimization where fork shares physical memory pages between parent and child until one of them writes, triggering a private copy for the writer.
Observability: the ability to understand a system's internal state from its external outputs, logs, metrics, traces. Proper signal handling (logging shutdown sequences, exit codes) is a prerequisite.

Check yourself.
Why can SIGTERM be caught but SIGKILL cannot, and what design guarantee does that asymmetry protect?
Walk a process from fork to fully gone. At which step does it become a zombie, and what single action removes the zombie?
Your container's always takes the full grace period. What two properties of PID 1 explain this, and what are two fixes?
Why must a signal handler avoid malloc and printf, and what is the standard safe pattern instead?
A parent spawns hundreds of short lived children. Name two distinct ways to guarantee they are all reaped.

Answers
SIGTERM's disposition is configurable; SIGKILL (and SIGSTOP) are enforced by the kernel and cannot be caught, blocked, or ignored. This guarantees an operator can always terminate (or suspend) any process, otherwise a buggy or malicious program could make itself immortal.
fork creates it becomes (optionally) execve replaces its image becomes it runs becomes exit (or a fatal signal) kills it, leaving a process table stub with its PID and exit status, that stub is the zombie. The parent calling wait/waitpid reaps it, removing it entirely.
PID 1 ignores signals with default dispositions (so SIGTERM does nothing unless a handler is installed), and PID 1 must reap reparented orphans. Fixes: run a minimal init like tini/ as PID 1 (e.g. ), or make the app explicitly handle SIGTERM and reap children; also use exec form ENTRYPOINT so isn't PID 1.
Handlers run asynchronously and can interrupt non reentrant code, e.g. mid malloc while the heap lock is held, so calling malloc/printf from the handler risks deadlock or corruption. Only POSIX async signal safe functions are allowed. Safe pattern: set a flag and return; the main loop does the real work.
Call waitpid for every fork; register a SIGCHLD handler that loops (loop because signals don't queue); or on Linux set SIGCHLD to SIG IGN for kernel auto reaping. (Double fork also works for fire and forget children.)

Going deeper.

Read:
The and man pages are dense but canonical. lists every async signal safe function; reading it once will save you from a class of subtle bugs.
The man page, specifically the section on WNOHANG and the WIFEXITED/WEXITSTATUS macros for decoding exit status.
The source and README for tini (a minimal init for containers) explains the PID 1 problem concisely in a few paragraphs.

Practice:
Write a small HTTP server in any language and test its shutdown behavior: send SIGTERM while a slow request is in flight and verify the response completes before the process exits.
Write a program that forks 100 children and never calls wait. Observe the zombie count in. Then add a SIGCHLD handler with in a loop and watch the zombies disappear.
Inside a Docker container, run a shell script as PID 1 with. Time and notice it takes the full 10 second grace period. Then repeat with and observe the difference.
Use on a running process and then send it various signals from another terminal. Watch the signal delivery appear in the strace output alongside the syscall that was interrupted.

Bridge to Rung 8 (Pipes, Sockets, and IPC):
You now understand how processes are born and how they die. The next question is what happens in between, when processes need to cooperate. Processes are deliberately isolated, separate address spaces, separate file descriptor tables, so sharing data requires explicit channels. Rung 8 covers them: anonymous pipes (the in your shell), named pipes (FIFOs), Unix domain sockets, and shared memory. SIGPIPE, which you met here, is a symptom of the pipe abstraction, the kernel's signal that the channel broke. Once you understand pipes and sockets, SIGPIPE becomes a predictable edge case rather than a mysterious crash.

TL;DR.


Part 12. Pipes Sockets And Ipc.

Pipes, Sockets, and Inter Process Communication.
Isolation is safety, IPC is the controlled opening: once you have separate processes, every conversation between them is deliberate, and the mechanism you choose decides your throughput, your directionality, your failure modes, and how hard it is to stay correct.

Tier: Advanced Lesson handle: For a given multi process design, a chosen IPC mechanism justified against alternatives, with a written plan for handling backpressure from a slow reader and partial reads/writes.

Intuition.

Imagine a building where every office is a locked room. That isolation is a feature, a bug in accounting cannot corrupt engineering's work. But the rooms still have to cooperate, and they have a small menu of options:

A pneumatic tube drilled through the wall between two specific rooms: one directional, only those two rooms can use it, fixed volume, if the receiver isn't pulling capsules out fast enough, the sender eventually has to stop pushing. This is the anonymous pipe: a byte stream with no message boundaries, a finite buffer, usable only by processes that were built together (related by fork).

A labeled slot in the hallway wall that any room can push into or pull from, because it has a name everyone can find. This is the named pipe (FIFO), same mechanics as the tube, but strangers can use it.

A two way intercom, dial a number, someone answers, and both sides talk and listen simultaneously, within the building or across the city. This is the socket: a Unix domain socket for same machine conversations, a network socket for cross host ones.

A shared whiteboard both parties can read and write at any time, the fastest channel possible, no copying through the kernel. But you cannot both write at once, or you get gibberish: someone has to hold the marker (a mutex or semaphore) first. This is shared memory.

A doorbell, it makes noise, everyone knows it rang, but it carries no message. That is the signal, covered in depth in Rung 7; here it is the bottom of the IPC spectrum: zero payload, pure notification.

These five mechanisms are not interchangeable. They sit on a spectrum, and choosing badly is a common source of performance problems, deadlocks, and operational pain. The rest of this lesson makes you fluent in that choice.

What's actually happening.

Anonymous pipes.

A pipe is created with a single system call, pipe, which returns two file descriptors: a read end and a write end. A pipe is just two file descriptors pointing into a kernel buffer. When the writer calls write on the write end, bytes go into that buffer; when the reader calls read on the read end, bytes come out. The fd machinery from Rung 5 is exactly what's at work, pipes are not a separate concept, they are a use of the fd table with a kernel buffer as the backing resource.

Anonymous pipes only work between related processes, a process and its children, or siblings spawned by the same parent, because the only way to share the two file descriptors is inheritance across fork. The parent creates the pipe, gets back fd 3 (read) and fd 4 (write), forks, and the child inherits copies of both. Each side then closes the end it does not intend to use: if the parent is the writer, it closes fd 3 and the child closes fd 4. Now you have a clean one way channel.

The buffer is finite. On Linux the default pipe capacity is 64 KB, though this is a kernel tunable detail. The important principle is that the buffer is bounded: if the writer fills it and the reader has not drained it, the next write blocks until space is available. This is backpressure in its simplest, most mechanical form, the kernel enforces it for you.

When the reader closes its end, the next write delivers a SIGPIPE signal to the writer and, if the signal is caught or ignored, write returns with errno set to EPIPE. This is the broken pipe situation: writing into a tube where nobody is listening. Either handle SIGPIPE or suppress it and check the write return value (Rung 7 covered signal handling).
Common misconception: closing your copy of the write end is enough to signal EOF. It isn't, the reader sees EOF only when every fd referring to the write end, in every process, is closed. One forgotten inherited fd keeps the pipe "open" forever (see Pitfall 6).

Named pipes (FIFOs).

A FIFO is created with mkfifo (shell command or system call) and appears in the filesystem as a special file, shows a p in the type field. Any process with permission to open that path can participate, regardless of ancestry. Once both ends are open, kernel behavior is identical to an anonymous pipe: one directional byte stream, finite buffer, same backpressure.

The filesystem appearance is both the strength and the constraint. The strength is discoverability, you can wire together processes that know nothing about each other at fork time. The constraint is that FIFOs are still one directional: bidirectional communication needs two FIFOs, which gets awkward for request/response protocols. This is why sockets largely replaced FIFOs for anything more complex than a simple producer consumer.

One behavioral detail: a blocking open on a FIFO waits until both ends are open. If you open the read end and no writer is present yet, your process waits, the source of FIFO related hangs when one side of a pair fails to start.

How shell pipelines actually wire up.

The shell pipeline is a concrete example of all of the above. When you run it, the shell:
Calls pipe to create pipe₁ (write end becomes fd4, read end becomes fd3).
Calls pipe to create pipe₂ (write end becomes fd6, read end becomes fd5).
Forks process A. Inside A's child:
Duplicates pipe₁'s write end onto fd 1 (so A's stdout goes into pipe₁; fd 0 stays pointed at the terminal).
Closes the raw pipe fds (fd3, fd4, fd5, fd6, only fd 1 matters now).
Calls.
Forks process B. Inside B's child:
Duplicates pipe₁'s read end onto fd 0 (so B's stdin reads from pipe₁).
Duplicates pipe₂'s write end onto fd 1 (so B's stdout goes into pipe₂).
Closes raw pipe fds.
Calls.
Forks process C. Inside C's child:
Duplicates pipe₂'s read end onto fd 0.
Leaves fd 1 pointing at the terminal.
Calls.
The shell parent closes all the pipe fds it inherited and waits.

A shell pipeline is just fd 0/1 of each process rewired onto kernel pipe buffers, the programs themselves never know.

The dup2 call is the key move, it rewires the fd table entry so the standard fd numbers (0, 1) point at the pipe instead of the terminal. Programs A, B, and C just read stdin and write stdout; the shell's wiring is invisible to them, which is exactly the composability Unix pipelines are famous for. This is a direct callback to Rung 5's fd table and Rung 7's fork/exec model: pipelines are not magic, they are pipe + fork + dup2 + exec applied to a chain.

Unix domain sockets.

A Unix domain socket (also called a local or IPC socket) lives at a path in the filesystem, for example or. The API is essentially identical to network socket programming: socket, bind to a path, listen, accept, then read/write (or send/recv) on the connection fd.

The critical differences from a pipe:

Bidirectional. One connection supports both directions simultaneously, no second channel needed.

Connection oriented or connectionless. SOCK STREAM gives a reliable ordered byte stream (like TCP, but local); SOCK DGRAM gives message oriented delivery (like UDP, but local and reliable within a machine). Stream is more common.

Unrelated processes. Any process with filesystem permission to open the socket path can connect. No shared ancestry required.

Same read/write semantics as network sockets. Same framing problem, same partial read/write behavior, same mental model. Learning Unix sockets prepares you for network programming almost completely, Rung 9 (I/O models, epoll, event loops) applies equally to both because, at the fd level, they are the same thing.

Unix domain sockets are everywhere in practice. PostgreSQL listens on one by default, a local psql or libpq connection with no host specified goes through the socket file in or, skipping the TCP stack (drivers that dial over TCP, like JDBC, still use TCP). Docker's daemon exposes its entire API over. systemd manages service activation via sockets.

The performance advantage over TCP loopback is real but usually not the primary reason to choose Unix sockets, the primary reason is that they are strictly local, which is a security property. A Unix socket respects filesystem permissions; a TCP port is open to anything that can reach the machine's network interface.

Network sockets.

Network sockets share the entire API surface with Unix domain sockets. The differences are the address family (AF INET/AF INET6 instead of AF UNIX) and that the transport goes through the TCP or UDP stack. For two processes on the same machine, network sockets are almost always the wrong choice: they impose TCP/IP overhead, bind a port other machines might reach, and complicate firewall and security reasoning.

The reason to know them in the IPC context is that your application talks to databases, caches, and message queues over network sockets, and a Redis connection, a Postgres connection, and an HTTP call all use the same socket API as your local IPC channels. You only have to learn one read/write loop, one framing strategy, and one backpressure model.

Shared memory.

Shared memory is the fastest IPC mechanism because it involves zero copies. With a pipe or socket, data is copied from the writer's buffer into the kernel, then from the kernel into the reader's buffer, two copies per message. With shared memory, both processes map the same physical pages into their virtual address spaces: a write by process A is instantly visible to process B, no syscall, no copy, just a regular memory store.

The cost is that the kernel provides no synchronization. If process A is writing a multi field structure and process B reads halfway through, B sees a torn state, some fields from before the write, some from after. The standard coordination tools are mutexes and semaphores, which can themselves live in shared memory so both processes can acquire and release them.

Shared memory suits high throughput, low latency exchange between processes under the same administrative control, a video pipeline, a game engine splitting work, a database buffer pool shared between workers. It is inappropriate when the processes have different trust levels (a bug in one can corrupt the shared region and take down the other), or when message boundaries matter more than throughput.

Getting shared memory right in production is harder than it looks: mutex protocols, crash recovery (what happens to a locked mutex when its holder dies?), and correct memory ordering all require care. For most application level IPC, the overhead of a Unix socket is negligible and the safety margin is much larger.

Signals as IPC.

Signals (Rung 7) are the degenerate case of IPC: no data beyond the signal number. SIGTERM means "please stop," SIGHUP means "reload your configuration," SIGUSR1/SIGUSR2 are application defined. Signals are appropriate for pure notifications and wildly inappropriate for anything resembling a message, delivery is asynchronous and handlers have severe constraints on what they can safely do.

The IPC spectrum.

Hold the mechanisms as a spectrum rather than a list:

Moving right buys throughput and flexibility; it costs simplicity and safety. Pipes and FIFOs are the right starting point for any new producer consumer design; move rightward only with a concrete reason.

Decision rule: start at signal/pipe, escalate only when directionality, ancestry, host boundary, or measured throughput forces you rightward.

Backpressure: finite buffers are not a bug.

Every buffered IPC channel eventually fills up if the writer is faster than the reader. What happens then is not an error, it is flow control, and it is a feature.

With a blocking pipe or socket, write blocks the writer until the reader drains enough buffer. The whole pipeline slows to the pace of its slowest stage. This is correct and safe: it prevents the writer from consuming unbounded memory queuing data the reader will never catch up on.
Common misconception: a blocked write means something is wrong. It means the system is working, the kernel is applying flow control. The bug, when there is one, is in a design that lets both sides block on each other.

The danger is creating a situation where both sides wait on each other. Classic pipe deadlock: process A has filled pipe₁ and blocks writing more. Process B is blocked writing to pipe₂. A cannot drain pipe₂ because it is stuck in write; B cannot drain pipe₁ for the same reason. Neither makes progress, silently. No error messages, just a frozen program.

Two full pipes plus two blocked writers equals a silent deadlock: each side is waiting for a drain the other can never perform.

The pattern that prevents most pipe deadlocks: never write a large amount to one pipe while holding off on reading from another. In a parent child design with two pipes, use select/poll (Rung 9) to interleave reads and writes, or put the read loop and write loop in separate threads so neither blocks the other.

With non blocking I/O (more in Rung 9), write returns EAGAIN when the buffer is full instead of blocking. Backpressure becomes your problem explicitly: you must decide whether to retry, buffer the data yourself, or drop it. Non blocking I/O gives you control; it does not remove the backpressure.

Partial reads and partial writes: streams have no message boundaries.

This is one of the most common sources of subtle bugs in networked and IPC code. A stream (pipe, TCP socket, Unix domain socket in SOCK STREAM mode) is a byte stream with no inherent message boundaries. The kernel makes no guarantee that a single write results in a single read returning the same bytes.
Common misconception: "one write on my side arrives as one read on the other side." It often does in small local tests, which is exactly why the bug ships. Under load, large messages, or a slow link, writes split and reads coalesce.

Partial write: you call and it returns 400, it accepted 400 bytes and will accept the rest later. This is allowed behavior, especially with non blocking I/O. You must loop:

Partial read: you call and it returns 400, the other 600 bytes are still in flight or not yet written. You must loop, accumulating bytes until you have a complete logical message. But the stream never tells you when a message is complete. You must frame your own messages.

Message framing strategies:
Length prefix framing: prefix every message with a fixed size integer stating the body length. Reader reads the header, then exactly that many bytes. Simple and efficient; used in many binary protocols.
Delimiter framing: separate messages with a known byte sequence (newline, null byte, ). Reader accumulates bytes until it sees the delimiter. Simple for text protocols; fragile if the delimiter can appear in content (requires escaping).
Fixed size messages: every message is exactly N bytes. Simple, but inflexible.
Self describing format: the message encodes its own length in a parseable way, HTTP's header, for example. Powerful but requires parsing before you know how much to read.

The absence of framing is a category of bug: a prototype works because test messages are small and arrive in single reads, then under load the parser sees half a message and misinterprets it. Always frame.

The workflow (copy this).

Use this process whenever you are designing a multi process system and need to choose and correctly implement an IPC mechanism.

Step 1: Characterize the communication.
Answer: Is it one directional or bidirectional? Between related processes (parent/child) or unrelated ones? Does it need to cross a network? Request/response, streaming, or notification only? Approximate message rate and size?

Step 2: Narrow the mechanism using the spectrum.
Pure notification, no data: signal.
One directional stream between related processes or simple producer consumer: pipe.
One directional stream between unrelated processes: FIFO.
Bidirectional, same host, any two processes: Unix domain socket.
Bidirectional, possibly cross host: network socket.
Extreme throughput, zero copy critical, you own both processes: shared memory + synchronization primitive.

Step 3: Write down the justification.
State why you chose this mechanism and why you rejected the obvious alternatives. This forces you to have a reason and documents the decision.

Step 4: Design your framing strategy.
If using a stream (pipe, FIFO, or SOCK STREAM socket), decide how you will delimit messages and write down the wire format. If using a datagram socket, note the maximum message size constraint.

Step 5: Plan your read loop.
Sketch the read loop in pseudocode: accumulate bytes into a buffer until you have a complete frame, then dispatch it. Explicitly handle read returning fewer bytes than expected.

Step 6: Plan your write loop.
Sketch the write loop, retrying on partial writes and EINTR.

Step 7: Plan your backpressure response.
What happens when the reader is slow? Blocking I/O: the writer blocks, is that acceptable? Could it deadlock? Non blocking I/O: on EAGAIN, will you buffer, drop, or apply backpressure upstream?

Step 8: Plan your teardown.
What happens when one side closes? Ensure the other side handles EOF (read returning 0) and EPIPE/SIGPIPE cleanly. Define a shutdown sequence if you need graceful drain.

Produce the artifact.

For a given multi process design, fill in this decision matrix and append the two checklists.

Pitfalls.

Pitfall 1: Assuming one read equals one logical message.
The tell: your code does and immediately treats as a complete message. Works in tests with small messages and a fast loopback; breaks silently under load when a message spans multiple reads.
Fix: implement a frame accumulator. Never hand data to the parser until you hold a full frame. Length prefix framing gives you the target byte count.

Pitfall 2: Deadlock from a full pipe when both sides refuse to drain.
The tell: your program freezes silently. on both processes shows both blocked in write. Both pipes between the two processes are full.
Fix: never issue a large write to one pipe while ignoring reads from the pipe coming the opposite direction. Use select/poll to interleave reads and writes, or separate reader and writer threads.

Pitfall 3: SIGPIPE crash when the reader exits early.
The tell: your writer exits with "broken pipe" or terminates with no error message at all (default SIGPIPE action is termination). The reader closed the pipe before the writer finished.
Fix: install at startup, or use the MSG NOSIGNAL flag on send. Then check every write/send return value for EPIPE. Silently ignoring EPIPE is often correct (the reader is gone; stop writing), but crashing on it is never correct in a server.

Pitfall 4: Choosing shared memory and forgetting synchronization.
The tell: intermittent, hard to reproduce corruption, values occasionally wrong, counters skip, strings truncated. The bug disappears under a debugger because the debugger changes timing.
Fix: protect every access to the shared region with a mutex or semaphore, including reads, if the writer might be writing concurrently, and use memory ordering primitives appropriate to your platform. If you cannot confidently reason about the synchronization protocol, use a socket and accept the copy overhead. The zero copy gain only matters if profiling shows the copy is actually your bottleneck.

Pitfall 5: Using a TCP loopback socket when a Unix domain socket is available.
The tell: same host IPC over. No functional problem, but you pay for the TCP handshake and stack overhead, and you have opened a port that (depending on firewall configuration) might be reachable by other machines.
Fix: for same host communication, use a Unix domain socket at a path under or. Nearly identical API, better performance, no exposed port, filesystem permission access control.

Pitfall 6: Leaking the pipe fds you did not close after dup2.
The tell: a child holds an unused copy of the pipe's write end. When the intended writer finishes and closes its write end, the reader never sees EOF, the kernel still counts the child's copy as a live write end. The reader blocks forever.
Fix: after, immediately close the original pipe write end. Close all inherited pipe fds a process does not intend to use. The rule: every open fd counts as a live reference; all write ends must be closed before the reader sees EOF.

Terms used.
Inter process communication (IPC): the set of mechanisms by which separate processes exchange data or coordinate, since they cannot share memory directly by default.
Anonymous pipe: a one directional byte stream channel between related processes, created with pipe, accessible only via inherited file descriptors and existing only for the lifetime of those descriptors.
Named pipe (FIFO): a pipe with a filesystem path, allowing unrelated processes to communicate by opening the same named file. Behavior once open is identical to an anonymous pipe.
Unix domain socket: a socket that uses a filesystem path as its address instead of an IP/port, supporting bidirectional stream or datagram communication between processes on the same host, with filesystem permission access control.
Network socket: a socket addressed by IP address and port number, supporting communication across host boundaries via TCP or UDP.
Shared memory: a region of physical memory mapped into the address spaces of two or more processes simultaneously, enabling zero copy data exchange at the cost of requiring manual synchronization.
Semaphore / mutex: synchronization primitives used to coordinate access to shared resources. A mutex enforces mutual exclusion (only one holder at a time). A semaphore generalizes this to an integer count, used for signaling or rate limiting.
Backpressure: the slowing of a producer when the consumer cannot keep up, enforced by finite buffers, a form of flow control that prevents unbounded memory growth.
Partial read / partial write: the condition where read or write returns fewer bytes than requested. Normal and allowed by the specification; code must loop to completion.
Message framing: the protocol level convention that distinguishes where one logical message ends and the next begins in a byte stream, since the stream itself has no inherent boundaries. Common strategies: length prefix, delimiter, fixed size.
Blocking I/O: the default mode in which read or write does not return until data is available or space is available in the buffer, suspending the calling process in the meantime.
Non blocking I/O: a mode (set via O NONBLOCK on the fd) in which read and write return immediately with EAGAIN/EWOULDBLOCK if the operation would block, allowing the caller to do other work and try again later.
SIGPIPE: the signal delivered to a process that calls write on a pipe or socket whose read end has been closed. Default action is process termination. Should be caught or ignored and replaced with explicit EPIPE error handling.
EPIPE: the errno value returned by write when the read end of a pipe or socket is closed and SIGPIPE has been suppressed or caught.
EAGAIN / EWOULDBLOCK: the errno value returned by read or write on a non blocking fd when the operation cannot proceed without blocking. Means "try again later," not "error."
File descriptor: a small non negative integer representing an open file, socket, pipe, or other I/O resource in the per process file descriptor table. The universal handle for I/O in Unix.
dup2: the system call that makes newfd refer to the same open file description as oldfd, atomically closing newfd first if it was open. The mechanism by which shells rewire stdin and stdout to pipe ends before exec.
fork: the system call that creates a child process as a copy of the calling process, inheriting all file descriptors. The child begins execution after the fork return.
execve: the system call that replaces the current process's program image with a new executable, preserving open file descriptors (unless they are marked close on exec).
Pipe (shell ): the shell's pipeline operator, implemented internally as pipe + fork + dup2 + execve for each stage.
Redirection: the shell mechanism that rewires a process's standard file descriptors to files or pipes before exec, implemented with open and dup2.
Signal: an asynchronous notification delivered to a process, carrying only a signal number and no additional data. Used as the lowest bandwidth IPC mechanism for pure notification.

Going deeper.

Read:
The and manual pages on Linux are unusually readable and cover the exact semantics of buffer sizes, atomicity guarantees, and the O NONBLOCK interaction.
W. Richard Stevens's Unix Network Programming Volume 2: Interprocess Communications covers every mechanism in this lesson in rigorous depth, including the shared memory and semaphore APIs.
The source code of any shell (dash is short enough to be readable) shows the exact fork/dup2/exec sequence for pipeline construction.

Practice:
Build a two stage pipeline manually in C or Go without using the shell: create a pipe, fork twice, dup2 the fds, exec two programs. Verify the output.
Implement a length prefix framing layer over a Unix domain socket: a server echoes messages back; a client sends messages of varying sizes; verify no data is ever lost or split across frame boundaries.
Create the classic deadlock: two processes, two pipes, each writing first and reading second with blocking I/O. Observe the hang. Fix it with select or threads.

Bridge to Rung 9, I/O models and event loops:
You now have processes communicating over file descriptors. The next question: what does a server do when it must hold open connections to thousands of clients at once? It cannot afford a thread per connection, and it cannot block on any single read. The solution is readiness multiplexing, select, poll, epoll, kqueue, which let one thread ask the kernel "which of these fds has data ready?" and wake only when something is actionable. That is the engine underneath every event loop from Node.js to Nginx. Rung 9 picks up exactly here.

Check yourself.
Why can anonymous pipes only connect related processes, and what exact mechanism shares the channel between them?
Walk through what the shell does, syscall by syscall, to wire up. Why do the programs themselves not need to know they're in a pipeline?
A writer fills a pipe's buffer and its write blocks. Is this a bug? When does the same situation become a deadlock?
Your read returns 400 bytes when the sender wrote a 1000 byte message. What happened, and what must your protocol provide so the reader knows when a message is complete?
Two processes on the same host need bidirectional request/response. Rank pipe, FIFO, Unix domain socket, TCP loopback, and shared memory for this job, and justify the top choice.

Answers
The pipe's two ends exist only as file descriptors, and the only way another process can obtain them is by inheriting copies across fork. No path, no name, so only a common ancestor can distribute the fds.
pipe to create the kernel buffer; fork for each child; in each child, dup2 the appropriate pipe end onto fd 0 or fd 1, close the raw pipe fds, then execve. The programs just read stdin and write stdout, the fd table was rewired before exec, so the plumbing is invisible to them.
Not a bug, it is kernel enforced backpressure (flow control) that stops the writer from outrunning the reader. It becomes a deadlock when two processes have two full pipes between them and both are blocked in write, so neither can ever drain the other. Prevent it with select/poll interleaving or separate read/write threads.
A partial read: streams have no message boundaries, so the kernel may deliver a write's bytes across multiple reads (and coalesce multiple writes into one read). The protocol must frame messages, length prefix, delimiter, fixed size, or self describing, and the reader must accumulate bytes until a full frame is held.
Unix domain socket wins: bidirectional on one connection (pipe/FIFO would need two one way channels), no exposed port or TCP overhead (unlike loopback), kernel managed synchronization and filesystem permission access control (unlike shared memory, which is fastest but demands manual synchronization and mutual trust).

TL;DR.
IPC mechanisms form a spectrum: signal (notification only) becomes pipe/FIFO (one way stream) becomes Unix domain socket (bidirectional, same host) becomes network socket (cross host) becomes shared memory (zero copy, manual sync). Rightward buys throughput, costs safety.
A pipe is two fds over a bounded kernel buffer; anonymous pipes require fork inherited fds, FIFOs add a filesystem name so strangers can connect.
Shell pipelines are pipe + fork + dup2 + exec, programs never know their stdin/stdout are pipes.
A full buffer blocking the writer is backpressure, not a bug; two full pipes with both sides blocked in write is a silent deadlock, interleave with select/poll or use threads.
Streams have no message boundaries: read/write may be partial, so loop to completion and always frame messages (length prefix is the default choice).
EOF reaches the reader only when every write end fd in every process is closed, close unused inherited fds after dup2.
Writing to a closed read end raises SIGPIPE (default: kills you); ignore it and handle EPIPE from write explicitly.
Same host IPC: prefer a Unix domain socket over TCP loopback, same API, faster, no exposed port, filesystem permissions.
Shared memory is fastest but the kernel gives no synchronization; use it only if you own both processes and profiling proves copies are the bottleneck.
Signals carry no payload, use them for notification only, never for data.


Part 13. Io Models And Event Loops.

L09, I/O Models: Blocking, Non Blocking, and Event Loops.
The scarce resource is not the work, it's the thread frozen waiting for it: readiness multiplexing lets one thread watch thousands of connections and move only when something is actually ready.

Tier: Expert Lesson handle: An explanation, for a server holding tens of thousands of idle connections, of why thread per connection fails, how an epoll event loop serves them with few threads, and how you'd offload a CPU heavy callback that would otherwise stall the loop.

Intuition.

Picture a restaurant on a Friday night. The old model hires one waiter per table. Each waiter stands frozen at their table, staring at the kitchen window, waiting for that one order. They are completely occupied, while doing nothing. Two hundred tables means two hundred waiters, mostly idle, all paid, all present, all bumping into each other.

The new model: one experienced waiter circulates the whole room. They glance at every table as they pass and stop only where a hand is raised, a guest wants to order, a dish arrived, a glass needs refilling. They do real work exactly where and when work is available.

This is the entire idea behind readiness multiplexing and event loops. Tables are open network connections. The waiter is a thread. A raised hand is the kernel saying "this file descriptor now has data you can read without blocking." Standing frozen at a table is a thread sleeping inside a blocking read syscall.

The blocking model is not wrong, it is simple and readable, and it works well when connections are few and busy. But modern servers face tens of thousands of idle connections, open but silent, waiting for the next HTTP request, WebSocket message, or database response. In the blocking model each one ties up a thread, and each thread carries a stack (typically a megabyte or more by default), a slot in the scheduler's tables, and a context switch whenever the scheduler cycles through it. The overhead is not the I/O. It's the idle thread that exists only to wait.

The event loop makes idleness cheap: an idle connection costs just a file descriptor entry and a small registration in the kernel's readiness structure. The waiter is always moving.

What's actually happening.

Blocking I/O.

When your code calls and no data is available, the kernel puts your thread into the blocked (sleeping) state. You saw this in Rung 2: a blocked thread is pulled off the run queue and parked. It consumes no CPU while it waits, but it consumes everything else: a kernel thread object, a stack segment in virtual memory (Rung 4), a slot in the scheduler's data structures (Rung 2).

When data arrives, the kernel moves the thread back to the ready queue, the scheduler eventually picks it up, and read returns with data. From the code's perspective, read just took a while. The simplicity is real and valuable.

So is the cost. Each in flight blocking operation ties one thread. Ten thousand connections that all block need ten thousand threads: at 1 MB per stack that's ten gigabytes of virtual memory just for stacks, plus context switch overhead that grows with thread count, the scheduler spends real CPU shuffling threads that will mostly wake to find no work.

This is the model every beginner level network program uses, and it is fine for a few hundred connections. It breaks at tens of thousands.

Non blocking I/O.

You can make a file descriptor non blocking, typically with on Linux and macOS. After that, if no data is available, read does not sleep: it returns immediately with errno set to EAGAIN (or its synonym EWOULDBLOCK). You saw these error codes in Rung 6.

This solves "thread sleeps forever" but creates a new problem. If you simply retry on EAGAIN:

You have a busy loop: 100% CPU, no useful work, a whole core burned asking "is it ready yet?", arguably worse than blocking, since a blocked thread at least costs no CPU.

Non blocking I/O alone is not a solution. It is an ingredient. The missing piece is a way to sleep efficiently until at least one of your file descriptors becomes ready, without looping and without a thread per fd.
Common misconception: "Non blocking" does not mean the I/O is faster or happens in the background, it only means the syscall refuses to sleep. Without readiness multiplexing on top, non blocking I/O just trades a sleeping thread for a spinning one.

Readiness multiplexing: select, poll, epoll, kqueue.

The kernel provides exactly this: syscalls that take a set of file descriptors and sleep until one or more become readable, writable, or error out.

select is the oldest. You build a bitmask of fds, call select, and sleep until at least one is ready; on return you rescan the set to find which fired. The practical limit: on most platforms select only supports fd numbers up to 1024 (the compile time constant FD SETSIZE), and every call is O(n) in the number of monitored fds.

poll is the cleaner successor: an array of entries, each naming a fd and the events you want (POLLIN, POLLOUT). No fd number limit, but the kernel still scans the whole array each call, and so do you on return, still O(n) per call.

For ten thousand mostly idle connections, both spend almost all their time scanning connections with nothing to say.

epoll (Linux) fixes this. epoll create gives you a fd representing the interest set. You add fds with epoll ctl, once, when the connection opens, not on every wait. epoll wait then sleeps until events arrive and returns only the ready fds. Registration is O(1); a wakeup is O(k) in ready fds, not total fds. Ten thousand connections with ten active means ten units of work per wakeup, not ten thousand.

kqueue (BSD, macOS) is the equivalent there: register interest once via kevent, wait via kevent, receive only fired events. Same O(1)/O(k) shape.

Windows has IOCP (I/O Completion Ports), which is completion based rather than readiness based: instead of "tell me when this fd is readable," it's "tell me when this read operation finished." Same scaling outcome, different mental model.

The upshot for cross platform code: libraries like libuv (backing Node.js) and libevent (backing many C servers) abstract over epoll/kqueue/IOCP behind a single event loop interface.

The event loop.

An event loop wraps readiness multiplexing into something a developer can program against. The core, conceptually:

That's it: register fds and callbacks, sleep efficiently in the kernel, dispatch callbacks for exactly the fds that fired.

One thread registers interest once, sleeps in the kernel, and wakes only to run callbacks for the connections that actually became ready.

In Node.js the loop is run by libuv. In nginx it is written directly in C using epoll (kqueue on BSD). Python's asyncio uses the platform's best available mechanism. Go's runtime network poller uses epoll/kqueue internally even though user code looks like ordinary blocking calls, the runtime parks goroutines individually while the underlying mechanism multiplexes.

From the developer's perspective: call an async function, hand it a callback, and get control back immediately; the callback fires when the result is ready. "Return control immediately" is the key, the function registers interest and returns instead of blocking.

This is why event loops scale. The loop thread is almost never blocked; it cycles through callbacks as fast as they complete. A thousand idle connections cost a thousand fd entries and epoll registrations. No threads, no stacks, no context switches.

The C10k problem.

In the late 1990s it became apparent that traditional servers, Apache's process per request or thread per request model, could not handle ten thousand simultaneous connections on the hardware of the day. Dan Kegel named this the C10k problem (C for connections, 10k for ten thousand). The name stuck even as hardware improved, because the problem scales, C100k, then C1M, and the same structural argument applies at each order of magnitude.

The structural argument: each blocking thread costs a stack (Rung 4, typically 1, 8 MB default for pthreads on Linux; contrast Go's goroutines, which start at a few KB and grow dynamically), plus kernel thread structures, plus scheduling overhead (Rung 2, context switches cost on the order of microseconds, and the cache thrash they cause costs more). The event loop holds connections in fd table entries and epoll registrations, on the order of hundreds of bytes per connection, and one thread serves all of them.

Nginx is the canonical example, designed explicitly around this model: a single worker process running an event loop on one core handles tens of thousands of simultaneous connections. Worker count is set to the number of CPU cores, not the number of connections.

The spectrum.

Real systems often combine models:

Blocking, thread per connection. Simple, readable, easy to reason about. Fine at low connection counts; breaks at scale on memory and scheduling overhead. Apache's original prefork and worker MPMs use this.

Thread pool. A fixed number of threads pull work from a queue. Bounds memory and scheduling overhead, but caps you at pool size concurrent blocking operations. Appropriate when work is compute bound or connections are short lived and pool size matches realistic concurrency.

Non blocking + readiness multiplexing (event loop). One (or a handful of) threads handle all connections. Tiny per connection memory cost; scales to very high connection counts. Requires an asynchronous programming style, callbacks, promises, async/await, coroutines.

Event loop + worker offload. The loop handles I/O readiness; CPU heavy work is dispatched to a thread pool or separate worker process. The loop thread never does heavy computation. This is the complete model and what production systems use.

No free lunch: where the work actually hides.

"Async" does not mean the work doesn't happen, it means the waiting happens somewhere else. When your async handler reads from a socket, the kernel still copies bytes from the network buffer, wakes your process, and copies data to user space. The difference is your thread isn't frozen while data is in transit.

But certain operations cannot be made ready only:

Regular file I/O (files on disk, not sockets or pipes) does not fit readiness based polling on Linux: epoll ctl refuses regular file fds outright (returns EPERM), and select/poll report them as always ready, neither is useful, and the actual disk read can still make the thread wait. POSIX aio exists but has historically been poorly supported. Linux's io uring (newer) provides true async file I/O, but most event loop libraries still push regular file I/O to a thread pool.

DNS resolution, the traditional getaddrinfo call, is fully blocking and can take hundreds of milliseconds on a cold cache. Node.js and libuv push DNS lookups into a thread pool for this reason. A synchronous DNS lookup inside a loop callback freezes the entire loop for the duration.

Any third party blocking library called from a callback is a potential stall: a synchronous database driver, a blocking HTTP client, a 200ms cryptographic operation. These must be identified and offloaded.

The hidden thread pool is real. libuv maintains one (default size 4, configurable via UV THREADPOOL SIZE) specifically for operations that cannot be made truly async, Node.js file system operations go there. The pool is finite, and under heavy concurrent use it becomes a bottleneck.

The cardinal rule: don't block the event loop.

An event loop is cooperative. Unlike the preemptive scheduler (Rung 2), it cannot forcibly interrupt a running callback. If your callback runs for five seconds, decoding a large JSON payload, running a cryptographic function, spinning in a tight computation loop, the loop thread is stuck inside it. Every other connection is frozen. Handshakes queue up. Keepalive timeouts fire. Latency spikes.

This is the fundamental tradeoff: massive scalability for I/O bound workloads, in exchange for responsibility that no single callback holds the thread too long.

What "too long" means depends on your latency target. For sub 10ms responses, a 50ms callback is catastrophic. Rough rule of thumb: anything over a millisecond deserves scrutiny in a tight loop; anything taking tens of milliseconds must be offloaded.

The offload paths:
Worker thread pool: dispatch heavy work to a pool thread, take a callback or promise for completion, return from the current callback immediately. Appropriate for CPU bound work of medium duration (milliseconds to low seconds).
Separate worker process: for truly heavy or memory intensive computation, avoids GC interference and provides fault isolation. Communicates with the loop process via IPC (Rung 8, pipes, sockets, shared memory).
Partition by work type: separate services handle compute heavy work; the event loop service handles I/O aggregation and routing. The microservices argument from an OS primitives perspective.
Common misconception: async/await does not offload CPU work. await returns control to the loop only if the awaited operation is itself non blocking. Awaiting a synchronous CPU bound function still runs it to completion on the loop thread, the syntax buys you nothing there. You must explicitly dispatch to a pool or worker.

The workflow (copy this).

Follow these steps when designing or auditing a networked server:
Estimate your connection profile. Peak simultaneous connections? Long lived (WebSocket, HTTP/2, database) or short lived (HTTP/1.1 with Connection: close)? What fraction idle at any moment? Hundreds at peak becomes blocking thread per connection is fine and simpler. Thousands to millions, mostly idle becomes event loop.
Estimate per connection work profile. CPU bound (image processing, compression, cryptographic signing, large payload schema validation) or I/O bound (proxying bytes, socket to socket, database fetch and return)? I/O bound is the happy path for event loops. CPU bound work must be offloaded.
Select the model. Blocking thread per connection for low scale simplicity; thread pool for moderate scale with bounded concurrency; event loop (epoll/kqueue backed) for high connection counts with I/O bound work; event loop + worker pool/process for high counts with mixed I/O and CPU work.

Connection count picks event loop vs. threads; work profile decides whether the loop needs a worker offload path.
Identify loop blocking risks. For every callback or async handler in the critical path, ask: does this call anything that blocks?
Synchronous file reads or writes (not via async wrappers)?
getaddrinfo / synchronous DNS?
Third party libraries with synchronous clients (blocking SQL drivers, blocking HTTP clients)?
Computation that could exceed a millisecond on a large input?
Plan the offload. For each risk: push to thread pool, push to worker process, or replace with an async native library. Document the decision.
Verify platform portability. epoll is Linux; kqueue is BSD/macOS. Direct epoll code will not compile on macOS without a shim. Prefer a portability library (libuv, libevent, Tokio's runtime, asyncio) unless you have a strong reason to target one platform.
Check backpressure on writes. Async writes buffer into the kernel's socket send buffer. If a slow client stops reading, the buffer fills and writes return EAGAIN. Handle write readiness (EPOLLOUT) properly, don't silently drop data or spin on full buffers. (Connects to Rung 8's treatment of backpressure.)

Produce the artifact.

For a server you are designing or diagnosing, fill out this template:

Pitfalls.

Pitfall 1: Thread per connection at high idle connection counts
The tell: fine with fifty clients in testing, collapses at two thousand in production. Memory spikes before CPU does. top shows thread count proportional to connection count.
Fix: move connection handling to an event loop. Thread per connection is the right tool for low concurrency; it is the wrong default for anything facing internet scale connection counts.

Pitfall 2: CPU heavy work inside an event loop callback
The tell: p99 latency fine under low load, spikes to seconds under moderate load; all connections stall at the same time, in bursts. You find a JSON parse, image resize, catastrophically backtracking regex, or synchronous encryption call in a handler.
Fix: measure the work's duration on realistic inputs and offload anything above your latency budget to a thread pool or worker process. Async/await syntax does not protect you, you must explicitly dispatch to a pool.

Pitfall 3: Assuming async equals parallel
The tell: you migrate to async/await expecting your single threaded loop to use multiple cores; CPU bound throughput doesn't improve.
Fix: a single event loop thread is one thread on one core. Async buys concurrent I/O with low overhead, not CPU parallelism. Multiple cores require multiple workers, Node.js's cluster module and worker threads exist for exactly this reason.

Pitfall 4: Ignoring backpressure on async writes
The tell: under a slow or unresponsive client, server memory grows unbounded, you buffer writes faster than the client reads, and other connections eventually slow under memory pressure.
Fix: treat EAGAIN on write seriously. Register for EPOLLOUT and write only when the buffer has room. Bound per connection write buffers. Apply a backpressure policy, pause upstream sources, disconnect slow clients after a timeout, or drop non critical data. Same backpressure problem as Rung 8, now inside a loop.

Pitfall 5: Using epoll directly in cross platform code
The tell: compiles and runs perfectly on Linux CI, fails to build or misbehaves on macOS developer machines or BSD hosts.
Fix: epoll is Linux specific; kqueue is BSD/macOS; IOCP is Windows. Unless you target strictly Linux, use an abstraction layer (libuv, libevent, asyncio, Tokio, Go's netpoller). If you use epoll directly for performance, document the platform requirement and provide a fallback or a clear build error elsewhere.

Pitfall 6: Treating the hidden thread pool as infinite
The tell: individually fast file I/O operations become slow under concurrent load; file backed responses stall when hundreds of requests hit at once.
Fix: libuv and equivalents run file I/O on a fixed size pool (libuv defaults to four threads); beyond that, operations queue. Increase the pool (UV THREADPOOL SIZE for libuv based runtimes), or architect around it, cache aggressively, use a purpose built async file I/O mechanism where available, or accept that file I/O heavy code fits a blocking thread pool model better than an event loop.

Terms used.
Blocking I/O: a mode in which a syscall (such as read or accept) puts the calling thread into the blocked/sleeping state until the operation can complete; the thread is off the CPU but occupies kernel and memory resources.
Non blocking I/O: a mode (set with O NONBLOCK) in which I/O syscalls return immediately with EAGAIN/EWOULDBLOCK if the operation cannot complete instantly, rather than sleeping; alone, it requires a readiness check to avoid busy looping.
EAGAIN / EWOULDBLOCK: the errno value returned by a non blocking syscall when the operation cannot complete without blocking; means "try again later", not an error, a signal to re register for readiness.
Readiness multiplexing: a single thread registers interest in multiple file descriptors and asks the kernel to sleep until one or more are ready for I/O without blocking; implemented by select, poll, epoll, and kqueue.
select: the oldest POSIX readiness multiplexing syscall; uses bitmasks of fds; limited by FD SETSIZE (commonly 1024) and requires rescanning the full set on each return.
poll: a POSIX readiness multiplexing syscall using an array of pollfd structures; removes select's fd number limit but still scans the full array per call, O(n) per wakeup.
epoll: Linux specific kernel mechanism for scalable readiness multiplexing; fds are registered once with epoll ctl; epoll wait returns only ready events, O(1) registration, O(k) wakeup where k is ready fd count.
kqueue: BSD/macOS equivalent of epoll; uses kevent calls to register interest and wait; similarly returns only fired events.
Event loop: the programming structure wrapping readiness multiplexing: register fds and callbacks, sleep in the kernel until events arrive, dispatch callbacks for ready events, repeat; the architecture of nginx, Node.js, asyncio, and most high scale I/O servers.
C10k problem: the scalability challenge of handling ten thousand simultaneous connections on one server; coined to describe why thread per connection models break at scale; motivates event loops and readiness multiplexing.
Thread per connection: each incoming connection handled by a dedicated thread; simple and readable; breaks at high connection counts on stack memory, kernel thread overhead, and context switch cost.
Thread pool: a fixed set of worker threads pulling tasks from a queue; bounds memory and scheduling overhead; used inside event loop runtimes for operations that cannot be made truly async (file I/O, DNS).
Don't block the event loop: the cardinal rule, event loops are cooperative, not preemptive; a callback that does not return holds the loop thread and freezes all other connections until it finishes; CPU heavy work must be offloaded.
Cooperative scheduling: a concurrency model in which tasks (callbacks, coroutines) voluntarily yield control back to the scheduler; contrast with preemptive scheduling (Rung 2), where the OS forcibly switches tasks at the end of a time slice.
Backpressure: a consumer that cannot keep up signals the producer to slow down; in event loops, a full socket send buffer makes write return EAGAIN, the kernel signaling backpressure, which must be handled explicitly.
File descriptor: a small non negative integer indexing into a per process table of open files, sockets, pipes, and other kernel objects; the abstraction epoll and kqueue operate on.
Context switch: saving one thread's CPU state and loading another's; costs time and cache space; a key reason many idle threads are expensive even when they compute nothing.
Blocked / sleeping state: the kernel scheduling state a thread enters when waiting for an event (I/O, lock, timer); the thread is off the CPU; blocking I/O puts a thread here inside a syscall.
CPU bound: work whose duration is dominated by computation rather than waiting for I/O; CPU bound callbacks must not run on a loop thread without offload because they stall all other connections.
I/O bound: work whose duration is dominated by waiting for I/O (network, disk); the ideal case for event loops, since the thread spends its time on useful dispatch, not waiting.
Syscall: a request from user space to the kernel for a privileged operation; read, write, epoll wait, accept are all syscalls; blocking vs. non blocking governs whether a syscall sleeps or returns immediately.
Stack: the per thread memory region holding call frames, locals, and return addresses; stack memory scales with thread count, a key cost driver in thread per connection.

Going deeper.

Read:
The classic "The C10K Problem" article by Dan Kegel (kegel.com/c10k.html) remains the clearest statement of why thread per connection fails and what the alternatives are. Even if the numbers are dated, the structural argument is timeless.
The and man pages on a Linux system describe the exact API and the edge triggered vs. level triggered distinction (a subtle correctness issue not covered here but critical in production).
The libuv documentation explains the event loop phases (timers, I/O polling, setImmediate/check, close callbacks) and shows how the hidden thread pool fits in.
For Go's approach: the Go runtime's network poller (src/runtime/netpoll.go in the Go source) shows how goroutines park and unpark on I/O events using epoll/kqueue under the hood, making blocking looking code actually non blocking at the runtime level.

Practice:
Write a minimal echo server in C that uses epoll: create a listening socket, set it non blocking, add it to an epoll instance, accept connections in the event loop, read/echo data as EPOLLIN fires. Observe that you can hold thousands of idle connections with near zero overhead.
Take a Node.js HTTP server doing something CPU heavy (say, synchronously sorting a large array) on every request. Load test it with wrk or ab. Observe how latency spikes for all connections when one request triggers the heavy work. Then move the sort to a worker threads Worker and observe the difference.
Use on a running nginx worker to watch the event loop syscalls in real time. Count how many connections are registered vs. how many epoll wait returns carry events.

Bridge to Rung 10:
Rung 10 asks you to read a live system, a production machine under real load, and synthesize everything: processes, scheduling, virtual memory, file descriptors, syscalls, signals, IPC, and now I/O models, all at once. You will encounter event loop servers running inside containers, cgroup CPU limits throttling the loop thread, OOM kills taking out the worker thread pool, and strace revealing that an "async" library is making synchronous DNS calls in the loop thread. All of those diagnoses require the vocabulary from every rung. Rung 10 is the integration layer, not new primitives, but fusing the ones you have into a live, tool driven reading of a running machine.

Check yourself.
Why does thread per connection fail at tens of thousands of idle connections, even though blocked threads use no CPU?
Non blocking I/O alone doesn't solve the scaling problem. What problem does it create, and what is the missing ingredient?
What makes epoll scale better than select and poll? Name the complexity difference per wakeup.
Your Node.js server's p99 latency spikes for all connections whenever one request parses a huge JSON body. Why, and what are two fixes?
A slow client stops reading and your server's memory grows unbounded. What mechanism is being ignored, and how should the loop handle it?

Answers
Each blocked thread still costs a stack (roughly 1, 8 MB by default), kernel thread structures, and scheduler overhead. Ten thousand threads means gigabytes of stack memory and constant context switching for threads that mostly wake to find no work, memory and scheduling collapse before CPU does.
Retrying reads on EAGAIN produces a busy loop burning 100% of a core. The missing ingredient is readiness multiplexing (select/poll/epoll/kqueue): sleep in the kernel until at least one fd is actually ready.
epoll registers interest once (epoll ctl, O(1)) and epoll wait returns only ready fds, O(k) in ready fds. select/poll pass and scan the full set every call, O(n) in total monitored fds, mostly wasted on idle connections.
The event loop is cooperative: a callback doing heavy CPU work holds the single loop thread, so every other connection's events sit undispatched. Fixes: offload the parse to a worker thread pool (worker threads) or a separate worker process; more broadly, bound CPU work per callback to your latency budget.
Backpressure. The kernel's socket send buffer fills and write returns EAGAIN; ignoring that and buffering in user space grows memory unbounded. Register for EPOLLOUT, write only when there's room, bound per connection write buffers, and apply a policy (pause upstream, or disconnect slow clients).

TL;DR.
Blocking I/O parks the thread in the kernel: simple and fine for hundreds of connections, but each idle connection costs a whole thread (stack + scheduler slot + context switches).
Non blocking I/O (O NONBLOCK) returns EAGAIN instead of sleeping, an ingredient, not a solution; retrying in a loop just burns a core.
Readiness multiplexing is the missing piece: select/poll are O(n) per call; epoll (Linux) and kqueue (BSD/macOS) register once and return only ready fds, O(k) per wakeup. Windows IOCP is completion based.
An event loop = register fds + callbacks, sleep in epoll wait, dispatch callbacks for ready fds, repeat. One thread serves tens of thousands of connections; idle connections cost bytes, not threads (the C10k answer; nginx, Node.js, asyncio, Go's netpoller).
The loop is cooperative: a callback that doesn't return freezes every connection. Offload anything over 1ms of CPU to a worker pool or process. await does NOT offload CPU work.
Regular file I/O and getaddrinfo DNS can't be made ready only, runtimes push them to a hidden thread pool (libuv: 4 threads default, UV THREADPOOL SIZE), which is itself a finite bottleneck.
Handle write backpressure: full send buffer becomes EAGAIN becomes register EPOLLOUT, bound per connection buffers, define a slow client policy.
Cross platform code should use a portability layer (libuv, libevent, asyncio, Tokio) instead of raw epoll.
Model choice: hundreds of connections becomes threads; thousands+ I/O bound becomes event loop; mixed CPU becomes event loop + worker offload.


Part 14. Reading The Machine.

L10, Reading the Machine: Synthesizing the Whole Stack.
The machine is not opaque, it is interrogable: every symptom you observe in a misbehaving process maps back to a specific OS mechanism you now understand, and there is a tool that exposes exactly that mechanism.

Tier: Master Lesson handle: A layer by layer diagnostic runbook for a misbehaving containerized service, rows of (layer / question / tool / what confirms it / mapped rung) ending in a ranked root cause table with confirming evidence for each.

Intuition.

Picture an emergency room physician with a patient who arrived unconscious. The anxious intern orders every test at once, blood panel, CT scan, ECG, generating an avalanche of data before a single hypothesis exists. The experienced doctor measures pulse and blood pressure first: if stable, the most immediately lethal scenarios are ruled out. Then pupils: that one datum either points toward a neurological event or redirects her. Each instrument answers exactly one question; each answer confirms a hypothesis or kills it. The discipline is in knowing which question to ask next, not in collecting the most data fastest.

Debugging a live system is the same discipline. A container is using too much memory, should you immediately reach for strace? No, for the same reason the doctor does not start with a CT scan. First establish whether the process is actually leaking heap (RSS climbing over time), merely touching many mapped pages (high VSZ, modest RSS), or being killed by a cgroup ceiling you set too low. Each is a different root cause requiring different evidence. The skill at this rung is not new tools, you have touched most of them in earlier lessons, it is the clinical habit of forming a hypothesis first, then picking the single reading that confirms or kills it.

A Linux system records almost everything: per process state in, file descriptor tables, event streams you can intercept, continuous cgroup accounting. The machine is already narrating what it does; your job is to ask the right question in the right order and listen.

This lesson fuses every rung into one practice: map each tool to the rung it illuminates, translate symptoms back to the ladder, reframe containers as ordinary processes wearing two lightweight restraints (namespaces and cgroups), and build the runbook you can carry into production.

What's Actually Happening.

The toolset mapped to the ladder.

Every diagnostic tool is a window into one of the nine mechanisms you have already studied. Mapping tool to mechanism first prevents you from pulling up strace when the answer is sitting in top.

top / htop, Rungs 2 and 3

top and its friendlier sibling htop are your vital signs monitor. The numbers that matter for diagnosis:
%CPU per process: fraction of a CPU second the scheduler is awarding this process per measurement interval. Pinned near 100% on one core = CPU bound (Rung 2). At 0% while things go wrong = blocked waiting for something.
%wa (iowait) in the system wide CPU breakdown: time the CPU sat idle while at least one process was in uninterruptible sleep waiting for I/O. High iowait shifts blame from your process to the storage or network path it is waiting on (Rungs 2 and 6).
RSS column: resident set size, physical RAM pages this process actually occupies right now (Rung 3). RSS climbing steadily over hours is the fingerprint of a leak.
VIRT / VSZ column: virtual address space size. Huge VSZ with modest RSS is normal for a process that mmap'd a large file but touched only part of it, it costs no physical RAM until pages are faulted in.
Load average: 1/5/15 minute moving averages of processes in the run queue or uninterruptible sleep. Load 4.0 on a two core machine means two processes are perpetually waiting; on eight cores it means half loaded (Rung 2).
Swap used: the kernel is moving cold pages to disk. Any nonzero swap on a server that should have headroom is worth investigating (Rung 3).
Common misconception: Load average measures CPU utilization. It does not, it tracks run queue depth plus uninterruptible sleepers. A system can sit at 100% CPU with load 1.0 (one busy process), or at near 0% CPU with load 30 (thirty processes stuck in D state waiting on a dead NFS mount).

ps and /proc/ /, Rungs 1 and 3

or snapshots every process: PID, PPID, state letter, CPU and memory percentage, command line. The state letter is a compressed summary of Rung 2's scheduler model:
R, running or on the run queue, eligible to be scheduled.
S, interruptible sleep, waiting for an event (timer, network data, lock). The normal resting state for an I/O bound server; a signal can wake it.
D, uninterruptible sleep. Blocked inside a kernel syscall that cannot be interrupted, almost always a disk or NFS operation (Rungs 2 and 6). SIGTERM does nothing; SIGKILL queues but is not handled until the kernel operation completes. Sustained D state means the storage or filesystem path is stalled.
Z, zombie. Exited, but the parent has not called wait to collect the exit status (Rung 7). One or two are cosmetic; hundreds mean the parent never reaps and is leaking process table entries.
T, stopped via SIGSTOP or traced by a debugger.

is a virtual filesystem the kernel synthesizes on the fly. Useful files, human readable summary: VmRSS (physical), VmSize (virtual), Threads, voluntary/nonvoluntary context switch counts., every mapped region with permissions and backing file. This is where you verify a suspicious VSZ is a legitimate large mmap rather than a runaway allocation., maps plus per region PSS (proportional share of shared pages) and Private Dirty/Private Clean breakdowns. When RSS seems wrong, smaps explains it., current rlimits, including RLIMIT NOFILE (Rung 5).
and, open TCP connections (Rung 8).

lsof and /proc/ /fd, Rung 5

lists every open file descriptor: regular files, sockets, pipes, device files. gives the fd count faster. Compare against the limit from or. If the count is within a few hundred of the limit, EMFILE is imminent, the next open, socket, or accept fails with "too many open files" (Rung 5). To count sockets specifically, filter on lsof's TYPE column.

strace, Rung 6

attaches to a running process and prints every syscall: name, arguments, return value, errno. Your most powerful and most dangerous production tool. Powerful because it makes the user/kernel boundary transparent, you see exactly what the process asks the OS and what the OS answers. Dangerous because every syscall interception adds overhead; on a hot process making millions of syscalls per second, strace can slow it by an order of magnitude and cause cascading failures.

Use strace surgically: attach briefly, reproduce the symptom if possible, detach. Useful patterns, only file related syscalls: what paths are opened and whether they fail., socket operations, for connection failures or hung reads., adds per syscall wall time. A read taking multiple seconds is your uninterruptible sleep explanation., count mode. Attach, wait a few seconds, detach; it prints a table of syscall names, counts, and total time. This is how you find "this process calls stat a million times per second on a path that doesn't exist."

Mapping symptoms to rungs

With tools mapped to mechanisms, here is the forward translation: observed symptom to root cause rung.

The container reframe, the final demystification.

Everything above applies to any Linux process. Now we reframe containers, and the mystery evaporates.

A Linux container is ordinary processes, Rung 1 applies completely.

A container is not a virtual machine. No hypervisor, no second kernel, no hardware virtualization. The container runtime calls clone with a set of flags, and the result is a process (or small tree) running on the same kernel as everything else on the host. All process mechanics from Rungs 1 through 9 apply without modification. The container's processes appear in the host's ps. Their entries are readable from the host. You can strace them from the host.

Two kernel features make them feel isolated: namespaces change what the process can see; cgroups change what it can use.

A container is a plain process behind two kernel restraints, namespaces filter its view, cgroups cap its resources; there is no VM anywhere.

Namespaces restrict what a process can see.

The namespace types you encounter most in container debugging:
PID namespace: the process inside sees itself as PID 1; outside it has a different PID entirely. PID 1 must handle signal reaping correctly (Rung 7), orphaned children it fails to reap accumulate as zombies, visible in the host's ps with real PIDs. The signal problem: the kernel does not apply default signal actions to PID 1, so if PID 1 installs no SIGTERM handler, 's SIGTERM does nothing; Docker waits out its grace period, then sends SIGKILL. Many "the container won't stop" bugs are exactly this.
Mount namespace: the container sees a different filesystem root (typically a layered overlay filesystem). Paths inside the container may not exist on the host at the same path. When strace shows ENOENT on a path that looks valid, check whether you are tracing from host context with a container relative path.
Network namespace: the container has its own virtual interfaces, routing table, and socket namespace, connected to the host via veth pairs. ss or netstat on the host will not show the container's internal socket addresses unless you enter its network namespace. This is why lsof on the host for a container PID shows socket fds whose addresses look like container internal IPs (Rung 8).
UTS namespace: its own hostname, hostname inside a container returns the container name.
User namespace: maps UIDs inside the container to different UIDs outside. Root inside may be an unprivileged UID on the host, an important security property, and a source of confusion when file permissions look different from host vs. container.

cgroups restrict what a process can use.

Control groups group processes and enforce resource limits on the group collectively. (The filenames below are cgroup v1; on cgroup v2 hosts, the default on modern distros, the equivalents are cpu.max in place of cpu.cfs quota us/cpu.cfs period us, memory.max in place of memory.limit in bytes, memory.events for OOM counts, and cpu.stat reports throttled usec instead of throttled time. The mechanics are identical.) Two limits matter most:
CPU cgroup (cpu.cfs quota us / cpu.cfs period us): processes in the cgroup may run for quota microseconds out of every period microseconds. means 50,000 µs per 100,000 µs period, half a CPU. If the application needs a full CPU, it is throttled: run until the quota is exhausted, then suspended until the next period, even if the host has idle CPUs. From inside the container everything looks fine, wall clock time is slow, but no errors appear. Confirming evidence: cpu.stat shows throttled time nonzero and growing. Many "slow in production, fast in dev" bugs are CPU throttle from a too conservative limit. This is Rung 2, the scheduler enforcing the quota, the process waiting in the ready queue while a CPU sits physically available.
Memory cgroup (memory.limit in bytes): the kernel tracks total physical memory used by all processes in the cgroup. At the limit, it invokes the OOM killer against a process inside the cgroup (Rung 3); the runtime reports the container as killed. Confirming evidence: dmesg on the host shows an out of memory kill line with the cgroup path and process name; on v1, memory.oom control shows oom kill disable and under oom. The key diagnostic question: was the limit set too low, or is the application genuinely leaking? A too low limit shows steady memory use bumping the ceiling; a leak shows RSS climbing without bound.

Assembling the picture

With namespaces and cgroups understood, every container specific symptom resolves to a rung:

Spectrum: symptom becomes hypothesis becomes one tool becomes evidence becomes next.

The discipline is not a checklist you run linearly every time. It is a decision tree you navigate based on what the current measurement says:
Observe a symptom (high latency, OOM, crashes, fd exhaustion, CPU spike).
Form a hypothesis: "I think this is X because Y."
Choose the one measurement that would confirm or refute it.
Take the measurement.
Confirmed becomes move to fix. Refuted becomes revise the hypothesis.

A concrete example. Your containerized HTTP service returns 500s after about four hours of uptime. Your hypothesis tree:
Hypothesis A: fd exhaustion. Connections not closed, fds leaking. Measurement: vs. Near the limit becomes confirmed. Fix: find the leaked fd type with, trace to the code path that opens without closing.
Hypothesis B: OOM kill restarting the service. The 500s are a restart loop. Measurement: plus container restart count. OOM lines near the 500 timestamps becomes confirmed.
Hypothesis C: heap leak causing swap pressure. Measurement: top RSS over time. Climbing linearly becomes plausible; add to confirm it is heap, not mapped files.

You do not run all three at once. Pick the most likely, measure, iterate.

The Workflow (copy this).

This is the triage order for a misbehaving containerized service. Start at the top; branch on what you find.

Vitals first, then branch: the state letter and RSS/CPU readings from Step 2 decide which deep dive step you run, you never run them all.

Step 1: Establish the process is still running and get its PID.

If the container is crash looping, skip to Step 6 (check OOM) before doing anything else, a process that isn't running can't be measured.

Step 2: CPU and memory vitals.

Look at:
Is %CPU consistently high? becomes CPU bound (Rung 2). Move to step 7 for cpu cgroup check.
Is RSS large or growing? becomes heap pressure or leak (Rungs 3, 4). Move to step 5.
Is state D? becomes uninterruptible sleep (Rungs 2, 6). Move to step 8.
Is state Z? becomes zombie (Rung 7). Investigate parent with.

Step 3: Load average and swap context.

Load CPU count with low CPU utilization becomes run queue congestion, probably I/O wait. Nonzero so (swap out) becomes active memory pressure.

Step 4: File descriptors.

If fd count 80% of limit: imminent EMFILE. Identify the leaking fd type from lsof output and trace to the code path.

Step 5: Memory detail (if RSS is suspicious).

Compare Private Dirty (pages this process owns and has modified, the true cost) to RSS. Climbing Private Dirty is genuine heap allocation. High Pss from shared libraries is normal.

Step 6: OOM / cgroup memory check.

If usage is close to the limit: the container is at its ceiling. If dmesg shows OOM lines: the kernel killed a process inside this cgroup. Decision: is the limit too low, or is the application leaking? Compare against the Step 5 trend.

Step 7: CPU throttle check.

Throttled with a tight quota on an idle host becomes raise the CPU limit, or optimize the application. Throttled because the process is genuinely compute heavy and the quota is correct becomes optimize or buy capacity.

Step 8: Blocked syscall investigation (only if D state or very high iowait).

A read or write with multi second wall time is the uninterruptible sleep reason. Identify the file descriptor (first argument to read/write) and cross reference with to find the file or socket it maps to.

Step 9: Signal and lifecycle check (if the service won't start, stop, or keeps restarting).

Exit code 137 = killed by signal 9 (SIGKILL), typically OOM. Exit code 143 = killed by signal 15 (SIGTERM), a clean shutdown. Exit code 1 or other small numbers = the application exited itself; check application logs.

Produce the Artifact.

The diagnostic runbook is a table you fill in during an incident. Copy this template.

Pitfalls.

Pitfall 1: Jumping to a fix before forming a hypothesis.
The tell: you attach strace or restart the process before checking top or. This is the intern ordering the CT scan before taking a pulse, dangerous in production (strace slows hot processes) and wasteful, generating data you are not ready to interpret. Fix: state the hypothesis in one sentence before picking a tool. If you cannot, go to Step 2 of the workflow, vitals first.

Pitfall 2: Reading "high memory" without distinguishing RSS from VSZ from cache.
The tell: a large number in top, a "memory leak" conclusion, an hour chasing phantom allocations. VSZ includes all mapped but untouched pages; RSS includes file backed pages the kernel will reclaim if needed; only Private Dirty in is genuinely owned and modified by the process. Fix: RSS first, then smaps Private Dirty. If Private Dirty is small and RSS is large, most of the RSS is shared library pages or page cache backed mappings, not a leak.
Common misconception: "VIRT/VSZ is how much memory the process is using." VSZ is address space reservation, not consumption, a process can map a 10 GB file and cost almost no physical RAM. Leaks are diagnosed from RSS trend and Private Dirty, never from VSZ.

Pitfall 3: Blaming the application for a cgroup limit.
The tell: an OOM kill or CPU slowness sends you straight into profiling, caching, and rewriting hot paths, and after a day of work the behavior is identical. The actual cause: the memory limit was 256 MB and the application legitimately needs 400 MB, or the CPU quota was 0.2 cores and the service needs 0.8. Fix: check memory usage vs. limit and cpu.stat throttled time before touching application code. If the limit is the constraint, adjust it first and see if the symptom disappears.

Pitfall 4: Leaving strace attached to a hot production process.
The tell: you attach and the process goes from slow to unresponsive; timeouts cascade, downstream services fail. strace intercepts every syscall by suspending the process to deliver the ptrace event to the tracer, lethal on a process making hundreds of thousands of syscalls per second. Fix: use count mode, restrict with, detach after a few seconds. Better: prefer eBPF based tracing (bpftrace, bcc), which has far lower overhead. If you must strace, do it on a staging replica first.

Pitfall 5: Assuming a container is a VM and looking for the wrong things.
The tell: you SSH into the container expecting a separate process table, kernel, and hardware drivers; when ps shows only a few processes you assume the rest are "hidden in the VM," and you go hunting for disk partitions and kernel logs that belong to the host. Fix: internalize that a container is a process view restriction, not hardware emulation. The kernel is shared. inside the container is a filtered view of the host's. Host level tools (dmesg, iostat, ) are always available from the host for any container PID.

Pitfall 6: Dismissing uninterruptible sleep as "just slow."
The tell: several service threads in D state; you think "storage must be slow today" and go looking for application bugs while the D count climbs and the service degrades into unresponsiveness. Uninterruptible sleep means a thread is blocked inside a kernel call waiting for hardware, disk, NFS, a FUSE filesystem. No amount of application optimization fixes a stalled NFS mount. Fix: on D state, immediately run for per device wait times, check for the kernel function the thread waits in, and investigate the storage layer before the application layer.

Pitfall 7: Forgetting the PID 1 signal reaping contract.
The tell: your container runs a wrapper shell script; takes the full grace period (default 10 seconds) then force kills every time, and you accept this as slow but expected. It is not, the application never gets a graceful shutdown, so it may not flush buffers, close connections, or drain in flight requests. The cause: the shell script is PID 1; it receives SIGTERM but does not forward it to the child. Fix: exec as the last line of the entrypoint  so the application replaces the shell and becomes PID 1, receiving signals directly. Or use a container purpose init (tini, dumb init) that handles both signal forwarding and zombie reaping.

Terms Used.
Address space: the range of virtual memory addresses available to a process, managed by the MMU and mapped to physical RAM in pages.
Blocked / sleeping state: a process waiting for an event; interruptible sleep (S) can be woken by a signal; uninterruptible sleep (D) cannot.
cgroup: a kernel mechanism that groups processes and enforces collective resource limits, CPU time, memory, I/O bandwidth.
Container: a process or process tree running on a shared kernel with restricted visibility (namespaces) and constrained resources (cgroups); not a VM.
Context switch: the kernel saving one process's CPU registers and loading another's, switching which process runs.
CPU throttling: a cgroup enforcing a CPU quota by suspending processes once the quota is exhausted in the current period, even if CPUs are idle.
CPU bound: a process whose performance limit is CPU computation time, not waiting for I/O.
EMFILE: the errno returned when a process tries to open more file descriptors than its RLIMIT NOFILE soft limit allows.
epoll: a Linux syscall interface for multiplexing readiness events across many file descriptors with O(1) event delivery.
errno: a per thread integer the kernel sets to indicate why a syscall failed (ENOENT = not found, EACCES = permission denied, EAGAIN = try again, etc.).
Event loop: a programming pattern that waits on readiness events (via epoll/kqueue), dispatches handlers, and never blocks the thread on I/O.
File descriptor: a small non negative integer representing an open kernel resource (file, socket, pipe) in a process's per process fd table.
Fork: the syscall that creates a new process by duplicating the calling process; the child gets a copy on write address space.
I/O bound: a process whose performance limit is waiting for I/O (disk, network, pipes) rather than CPU computation.
iowait: the fraction of time the CPU was idle while at least one process was in uninterruptible sleep waiting for I/O.
Load average: a moving average of the number of processes that are either running or in uninterruptible sleep at any instant; a proxy for run queue depth.
lsof: a tool that lists open files (and sockets, pipes) for processes; the name means "list open files."
Memory leak: a condition where allocated heap memory is never freed, causing RSS to grow without bound over time.
Memory limit (cgroup): the maximum resident physical memory the kernel allows for a cgroup; exceeding it triggers the OOM killer.
MMU: the Memory Management Unit, hardware that translates virtual addresses to physical addresses using page tables.
Mount namespace: a namespace that gives a process its own view of the filesystem hierarchy, isolated from the host's mounts.
Namespace: a Linux kernel feature that isolates a category of resource (PIDs, mounts, network, UTS, IPC, users) so processes inside see a different view than processes outside.
Network namespace: a namespace that gives a process its own network interfaces, routing table, and socket address space.
Observability: the property of a system that allows its internal state to be inferred from its external outputs, logs, metrics, and traces.
OOM killer: the kernel subsystem that selects and kills processes to reclaim memory when physical RAM and swap are exhausted, or when a cgroup memory limit is hit.
Orphan process: a process whose parent has died; adopted by PID 1.
Page fault (minor/major): a minor fault maps an already in RAM page; a major fault requires loading a page from disk, far more expensive.
PID 1: the first process in a PID namespace; it must handle signals carefully and reap orphaned children, or zombies accumulate.
PID namespace: a namespace that gives a process tree its own PID numbering; the root of that tree appears as PID 1 within the namespace.
Process: a running instance of a program with its own address space, fd table, and resource accounting.
ps: a tool for listing processes and their attributes (state, PID, PPID, resource usage).
/proc filesystem: a virtual filesystem the kernel synthesizes at exposing per process state and kernel configuration as readable files.
Reaping: the act of a parent calling wait or waitpid to collect a child's exit status and remove it from the process table.
RSS (resident set size): the number of physical RAM pages currently mapped into a process's address space; the true current memory footprint.
Run queue: the set of processes in state R (ready to run) waiting for a CPU; load average measures its depth.
Scheduler: the kernel subsystem that decides which process runs next on each CPU core.
SIGKILL: the unblockable signal that forces a process to terminate immediately; cannot be caught or ignored.
SIGTERM: the polite termination signal; the default for kill and; can be caught by the process for graceful shutdown.
Stack: the per thread memory region that grows and shrinks with function calls; holds local variables, return addresses, and frame pointers.
strace: a Linux tool that intercepts and prints every syscall a process makes, including arguments, return values, and errno.
Swap: disk space used to store RAM pages that the kernel has evicted; accessing a swapped page requires a major page fault.
System call (syscall): the only mechanism by which user space code crosses into kernel space to request privileged operations.
Thread: a flow of execution within a process, sharing the process's address space and fd table.
top / htop: interactive process monitors showing CPU%, RSS, VIRT, state, and load average for running processes.
Uninterruptible sleep: process state D; the process is blocked inside a kernel syscall (typically I/O) that cannot be interrupted by signals until the kernel operation completes.
ulimit / RLIMIT NOFILE: the per process limit on the number of open file descriptors.
Virtual memory: the abstraction that gives each process its own address space, larger than physical RAM if necessary.
VSZ (virtual size): the total size of a process's virtual address space, including mapped but not yet touched pages; often much larger than RSS.
Zombie process: a process that has exited but whose exit status has not yet been collected by its parent via wait; visible in ps as state Z.

Going deeper.

Read:
The Linux Programming Interface by Michael Kerrisk, the definitive reference for everything from Rung 1 through Rung 9. The chapters on and signals pay immediate dividends.
Systems Performance by Brendan Gregg, the companion to this guide for live system analysis. Gregg's USE method (Utilization, Saturation, Errors for every resource) is the clinical hypothesis formation framework systematized.
The Linux kernel's own documentation at for cgroups v2, namespaces, and the OOM killer. Dense but authoritative, read the overview sections until you need more.
The and man pages are underrated and freely available. explains the v1/v2 split, quota mechanics, and memory accounting clearly.

Practice:
Run the runbook on a healthy service first. What does normal look like? RSS stable, throttled time zero, fd count well below limit, no D state processes, load below CPU count. Recording the baseline makes anomalies obvious.
Deliberately induce each failure mode in a test container: a program that mallocs in a loop without free and gets OOM killed; one that opens fds without closing until EMFILE; a tight CPU quota with throttled time climbing while the host idles. Seeing the confirming evidence for a failure you caused builds the pattern recognition to spot one you didn't.
Learn and for CPU bound investigation. Once top confirms CPU bound, perf tells you which functions consume the cycles, bridging OS level diagnosis into application level optimization.
Explore eBPF based tooling (bpftrace scripts, bcc tools like opensnoop, biolatency, tcpconnect). These give strace level visibility with production safe overhead because they run in the kernel behind a safety verifier. This is the direction the field is moving.

The observability gap: instrument before the incident.

Everything in this lesson is reactive, the service is already misbehaving and you are reading the machine to find out why. The master level insight: run this runbook while the system is healthy, to establish baselines and embed the instruments that make the next incident shorter.

Concretely: expose an application metric for heap allocation rate (Rung 4), current fd count (Rung 5), and a counter for each significant syscall failure (Rung 6). Alert below the failure point, fd count at 80% of the limit, not 100%. Add a health endpoint that reports whether the event loop is responsive (Rung 9). Set container memory and CPU limits with enough headroom to distinguish "limit is too tight" from "application is leaking", a limit set at exactly the expected peak makes every peak look like an emergency.

The physician who arrives before the patient deteriorates orders the CT scan calmly and reads it thoroughly. The physician who arrives after cardiac arrest is doing reactive diagnostics under pressure. The tools and the ladder are the same either way, the outcome is not.

Bridge to the full picture:

This capstone depends on all nine rungs, and each is live in production. Rung 1 every time you read a process tree. Rung 2 in every load average and CPU%. Rung 3 every time RSS climbs. Rung 4 when a leak traces to a heap allocation path. Rung 5 when fd count approaches RLIMIT NOFILE. Rung 6 when strace reveals the true failure at the syscall boundary. Rung 7 when a container won't stop or a zombie appears. Rung 8 when a socket or pipe is the stuck resource. Rung 9 when an event loop's latency spikes because something blocked the thread. The ladder is not a history you climbed and left behind, it is the living vocabulary of the system you are reading.

Check yourself.
A container's process shows VIRT of 12 GB but RSS of 300 MB. Is this a memory leak? What single file would you read to be sure, and which field in it?
on your service always takes the full 10 second grace period before the container dies. Walk the causal chain from entrypoint to SIGKILL, and give the one line fix.
Your service is slow in production but the host's CPUs are mostly idle. Which cgroup file confirms the diagnosis, and what do you look for in it?
ps shows five of your threads in D state. Why won't SIGKILL clear them immediately, and what two commands do you run next?
A container exits with code 137. What does 137 decompose into, what is the usual cause, and where is the confirming evidence on the host?

Answers
Probably not, VIRT/VSZ is address space reservation (e.g., a large mmap'd file), not physical memory. Read and look at Private Dirty: if it is small and stable, the process does not own the memory; a leak shows Private Dirty (and RSS) climbing over time.
The entrypoint is a shell script, so the shell is PID 1 inside the PID namespace. sends SIGTERM to PID 1; the shell neither handles nor forwards it (and the kernel does not apply default signal actions to PID 1), so nothing happens. Docker waits the grace period, then sends SIGKILL. Fix: make the app PID 1 with as the script's last line, or use tini/dumb init.
The container's cpu.stat (under ): throttled time (throttled time on v1, throttled usec on v2) nonzero and growing confirms CPU quota throttling, the scheduler suspends the process each period once the quota is spent, even with idle host CPUs. Fix by raising the quota or optimizing.
D is uninterruptible sleep: the thread is blocked inside a kernel syscall waiting on hardware (disk/NFS/FUSE); SIGKILL queues but cannot be acted on until the kernel operation returns. Next: for per device wait times, and to see which kernel function the thread is parked in, then investigate the storage layer.
137 = 128 + 9, i.e., killed by SIGKILL. The usual cause is the OOM killer firing because the cgroup memory limit was hit. Confirming evidence: dmesg on the host shows the OOM kill line with the cgroup path; compare memory usage vs. limit to decide "limit too low" vs. "application leaking."

TL;DR.
Debug like an ER physician: hypothesis first, then the one measurement that confirms or kills it, never all the tests at once.
Every tool is a window into a rung: top/load becomes scheduler (R2), RSS/smaps becomes memory (R3 4), lsof/ becomes descriptors (R5), strace becomes syscall boundary (R6), state letters + pstree becomes lifecycle/signals (R7).
Distinguish memory numbers: VSZ = reservation, RSS = resident, Private Dirty = truly owned. Only a climbing RSS/Private Dirty trend means a leak.
Load average is run queue depth plus D state sleepers, not CPU utilization; high load + low CPU% means blocked processes, usually I/O.
A container is an ordinary process: namespaces restrict what it sees, cgroups restrict what it uses. No VM, no second kernel, host tools work on container PIDs.
Exit 137 = SIGKILL (usually cgroup OOM; confirm in dmesg). Exit 143 = SIGTERM. Slow but idle host = CPU throttle; confirm via throttled time in cpu.stat.
Before profiling the app, check the cage: memory usage vs. limit and throttled time. A wrong limit mimics an application bug.
D state = stalled kernel I/O; SIGKILL can't clear it. Check and wchan, not application code.
PID 1 gets no default signal actions: use exec in entrypoints or tini/dumb init so SIGTERM reaches the app and zombies get reaped.
Instrument while healthy: baseline the runbook, alert at 80% of limits, keep headroom so "limit too tight" and "app leaking" are distinguishable.


Part 15. Debug.

Operating Systems for Developers, Debugging at Staff Level.
When a process hangs, leaks, thrashes, or dies for "no reason," the answer is always one of the ladder's primitives misbehaving, this is how a staff engineer localizes which one, corners the nightmares, and knows when to stop root causing and stabilize.

OS level bugs feel like bad luck to developers who treat the kernel as an opaque floor. They aren't. Almost every one is a specific primitive from the concepts ladder doing exactly what it's designed to do under conditions the code didn't anticipate: a descriptor table filling up, a page being swapped, a signal arriving mid write, an event loop blocked by one greedy callback. The staff skill is not memorizing fixes, it's mapping a vague symptom ("it's slow," "it hangs," "it got killed") back to the one layer that explains it, then reaching for the one tool that confirms it.

How this layer fails.

The characteristic failure modes at the OS boundary, each traceable to a rung:
Resource exhaustion by leak. File descriptors (rung 5), memory (rung 4), threads, or processes accumulate faster than they're released until an open fails with EMFILE, an allocation triggers the OOM killer, or fork fails with EAGAIN. The signature is gradual: fine for hours, then a cliff. The leak was there the whole time; you only saw it when the counter hit the ceiling.
Memory pressure and thrashing. Working set exceeds physical RAM, the kernel starts paging cold pages to disk (rung 3), and every access to a swapped out page becomes a disk read wearing a memory access costume. The whole machine goes slow at once, uniformly, and no single process's CPU number explains it. Past a tipping point the system spends more time paging than working, thrashing, and can become effectively unresponsive.
The wrong concurrency model for the workload. Threads added to an I/O bound task that needed an event loop, or an event loop handed a CPU bound callback (rungs 2, 9). More threads than cores on compute work makes it slower via context switch overhead. One blocking call inside an event loop freezes every connection it serves. The code "works" and is simply, structurally, the wrong shape for the load.
Blocking where you expected concurrency. A thread stuck in a blocking syscall (rung 6), a read on a socket that never delivers, a connect to a dead host with a long timeout, a lock held by someone else, a synchronous disk write on a slow volume. The process shows as D state (uninterruptible sleep) or just sits idle. It looks hung; it's actually waiting, correctly, on something that isn't coming.
Signal and lifecycle mishandling. A process that ignores SIGTERM and has to be SIGKILLed, leaving state behind (rung 7). A parent that never waits, accumulating zombies. A container PID 1 that doesn't reap or doesn't forward signals, so the container won't stop cleanly and children pile up. Graceful shutdown that was never actually tested and drops in flight work.
IPC backpressure and partial read bugs. A pipe or socket whose slow reader makes the writer block (rung 8), correct flow control mistaken for a hang, or code that assumed one read returns a whole message and silently corrupts data on a stream that split it. SIGPIPE when writing to a peer that already closed.
Container as costume failures. Everything above, re skinned by namespaces and cgroups (rung 10): "OOM killed" is a cgroup memory ceiling, "throttled" is a CPU cgroup capping slices even on an idle host, "won't stop" is the PID 1 signal problem. The instinct is to blame Docker; the reality is an OS primitive enforcing a limit.

The triage sequence, the first fifteen minutes.

Order matters because each step either explains the whole thing or cheaply rules out a layer so the next step is meaningful. Don't skip ahead to the exotic explanation before the boring one is eliminated.

First: is it the process or the machine? Open top/htop and read the system totals before any single process. Is the whole box out of memory or swapping? Is load average far above core count? This one look decides everything downstream: a machine wide problem (swap, saturation) means the culprit process might be an innocent victim, and chasing it wastes the incident. You are separating "one thing is sick" from "the environment is sick."

Second: which resource, and is it climbing? Now find the process and name the resource, CPU, memory (RSS), fds, or "none of these but it's stuck." The trend matters more than the value: a high number that's stable is a plateau (probably fine); a number climbing on a straight line is a leak in progress. This is why continuous sampling (see tools.md) pays off, you get the slope for free instead of squinting at a single frame.

Third: what is it actually doing at the OS boundary? If CPU is high, is it user time (your code, go to a profiler) or system time (syscall storm, go to strace)? If it's stuck, attach strace to the live PID and see what syscall it's blocked in. If the trace is silent but CPU is pegged, the work is in user space above the kernel line. This step converts "it's slow/stuck" into a specific, named cause: this syscall, this kind of blocking, this resource.

Why this order: step one prevents the most expensive mistake (debugging the wrong process while the machine burns). Step two turns a symptom into a resource and a direction (up or flat). Step three turns the resource into a mechanism. Each step is cheap and each narrows the search space by a layer, you are bisecting the stack, not guessing.

Localizing the fault, cutting the search space in half.

The domain specific bisections that turn "somewhere in this system" into "right here":
Bisect the stack vertically: user space or kernel space? The single most powerful cut. Attach strace: if the process is busy in syscalls, the problem is at or below the kernel boundary (I/O, blocking, a syscall storm). If the trace is silent while CPU is pegged, the problem is in user space (a hot loop, a GC pause, a userspace lock spin) and no OS tool will find it, you switch to a profiler. One observation halves the entire search.
Bisect the fd leak by type. When descriptors are climbing, don't hunt blindly, read or lsof and tally what kind they are. All sockets to one host? A connection pool that never closes. All handles to one directory? An unclosed file loop. The proportion of descriptor types points a finger directly at the code path, cutting a whole codebase search down to one subsystem.
Bisect memory growth: heap or paging? Climbing RSS on your process with a stable machine = heap growth or a leak (rung 4), and you go to an allocation profiler. Climbing swap activity across the machine with your process's RSS stable = system wide memory pressure (rung 3), and the fix is capacity, not code. Reading these two facts together tells you which half of the problem you're in before you write a line of investigation.
Bisect the timeline by correlation. When did the slope turn? Line up the moment the metric went bad against deploys, traffic changes, config pushes, and cron jobs. A leak that started exactly at a deploy names its own cause. This is why leading indicator sampling matters, without a timeline you can't bisect when, and "when" usually implies "what changed."
Bisect concurrency by removing it. Suspect the thread count is the problem? A CPU bound task slows down past core count, so test with threads capped at core count and measure. If it speeds up, you've confirmed context switch overhead (rung 2), not a code bug. The bisection is: does reducing concurrency help? If yes, the model was wrong for the workload.
Bisect an event loop stall by callback. When an event loop freezes intermittently, the cause is one callback that doesn't yield (rung 9). Instrument the loop for long running turns, the callback that overruns the tick is the CPU bound work that needs offloading to a worker. You're bisecting which handler, not whether the loop is "slow."

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each:

The slow descriptor leak. Fine for hours or days, then a wall of EMFILE and everything failing to open. The nightmare is that by the time it crashes, the evidence of when it started is gone. Corner it: you need the fd count sampled over time (setup, not incident time), so the slope is already recorded; then at the moment of pain names the leaking type, and correlating the slope's start with a deploy names the code. Without the pre existing sample you're reduced to reproducing it, which for a slow leak means hours of waiting.

The OOM killer mystery. A process vanishes with no crash log, no stack trace, no exception, because the kernel's OOM killer sent it an untrappable SIGKILL (rung 7). Developers waste hours looking for an application error that doesn't exist. Corner it: recognize the fingerprint, sudden death, no application level trace, and the kernel log recording the kill. Then the question is why the ceiling was hit: genuine leak, or a cgroup limit too low for the real working set (rung 10)? Peak memory vs limit answers it. The absence of a crash log is the clue, not the obstacle.

The heisenbug that vanishes under observation. A race between threads sharing memory (rung 1) or a timing dependent bug that disappears the moment you attach a tracer, because strace and debuggers change timing, and altered timing hides the race. Reproduces in prod, never under the tool. Corner it: stop trying to catch it live with a timing distorting tool. Reason about the shared state instead, which variable do two threads touch without coordination? Add lightweight logging that doesn't serialize execution the way a debugger does, or stress the timing deliberately (more load, more contention) to make the race more likely rather than trying to freeze it. The tool that would show you the bug is the tool that prevents it from happening.

The production only stall. Runs fine everywhere except under real load, then periodically freezes. Classic causes: an event loop blocked by a callback that only gets heavy inputs in prod (rung 9), IPC backpressure from a reader that's only slow at scale (rung 8), or swap that only triggers at production memory pressure (rung 3). Corner it: you can't reproduce it locally, so you instrument prod to catch it in the act, event loop lag metrics for the stalled callback case, strace on the live stuck process for the blocking case, vmstat swap activity for the paging case. The triage sequence tells you which of the three, and each has a distinct fingerprint.

The zombie / won't shut down container. A container that won't stop within its grace period and gets SIGKILLed, or one whose process table fills with zombies. Both are PID 1 doing its job wrong (rung 7): PID 1 has special signal and reaping duties, and a naive one (a shell script, an app that never expected to be PID 1) neither forwards SIGTERM nor reaps dead children. Corner it: recognize that "won't stop cleanly" and "zombies accumulating" both point at PID 1, not at the app logic. The fix is a proper init as PID 1 (or an app that traps SIGTERM and reaps), and the confirmation is watching whether SIGTERM actually reaches and stops the process.

False trails.

Symptoms in this domain that reliably send people at the wrong cause:
"CPU is at 100%, we need more cores." Maybe. But if it's system time, not user time, the CPU is burning in the kernel, a syscall storm (un buffered I/O, rung 6), and more cores won't help; buffering will. And "100% on one core of eight" is a single un parallelizable hot thread, not a saturated machine. Read the user/system split and the per thread breakdown before you scale hardware.
"Free memory is almost zero, we're out of RAM!" On Linux this is almost always the kernel using spare RAM as file cache, which it returns instantly under pressure. Read available, not free. Countless false alarms die here in five seconds, and acting on the wrong column (adding RAM, restarting services) wastes an incident chasing a non problem.
"The process is hung." Often it's blocked, not hung, correctly waiting in a syscall on something external (a peer, a lock, slow disk). strace distinguishes "stuck in a read that'll never return" (the peer died, rung 8) from "genuinely spinning." Treating a blocked process as a crashed one (kill and restart) can destroy the exact state that names the real cause.
"Memory is growing, it's a leak." Not necessarily. A runtime that obtained big chunks from the OS and hands out small pieces (rung 4) often keeps RSS high after you logically freed objects, the memory went back to the runtime's pool, not to the OS. Growth that plateaus is a warmed up pool, not a leak; only a slope that never stops climbing is the real thing. Confusing the two sends you hunting a leak that isn't there.
"Docker is broken / Docker is the problem." The container that got OOM killed, throttled, or won't stop is not a Docker bug, it's an OS primitive enforcing a cgroup limit or a PID 1 signal problem (rung 10). Blaming the runtime sends you reading Docker issues instead of checking the cgroup ceiling and the signal handling, where the actual answer lives.
"The tracer shows nothing, so nothing's wrong." strace going silent while CPU is pegged isn't "no problem", it's a diagnosis: the work is in user space, above the kernel line. Reading silence as absence of bug is backwards; the silence tells you exactly which half of the stack to look in next.

When to stop debugging.

Root cause is a means, not the goal. The goal is a healthy system, and there is a moment where continuing to root cause costs more than stabilizing. Staff engineers know where that line is.

Mitigate first when the bleeding is active. If customers are down and you have a mitigation, restart the leaking process, roll back the deploy that turned the slope positive, raise the cgroup ceiling that's OOM killing, shed load to stop the thrashing, take it now and root cause afterward from the evidence. A restart that clears an fd leak buys hours; spending those hours instead on live root causing while the outage continues is optimizing the wrong variable. The discipline of resilience and graceful degradation (./resilience failure handling/ index.md) is exactly this reflex: stop the pain, then investigate.

Roll back before you understand, when a change is implicated. If the timeline says the problem started at a deploy, you do not need to understand why to roll back, the correlation is enough to act, and rollback restores health while you investigate at leisure on a non burning system. Understanding before acting is a luxury of non incident time.

But preserve the evidence while you stabilize, this is the part juniors skip and then can't ever root cause. Before you restart or roll back and destroy the sick state:
Capture the fd list (lsof or ), the memory maps, and the process status, a snapshot of what was open and how big it had grown.
Grab a few seconds of strace on the stuck process if it's a hang, so you have the blocked syscall recorded.
Note the exact timeline: when the slope turned, what deployed near then, what the leading indicator metrics showed.
Save the kernel log lines if the OOM killer fired.

That captured evidence is what lets you find the root cause after the system is healthy again, turning "we restarted it and hope it doesn't come back" into "we know it was a socket leak in the connection pool introduced in Tuesday's deploy." Mitigation without evidence capture just guarantees a repeat incident.

And stop root causing when the cost exceeds the value. A rare, self healing, low impact glitch that would take days to corner is often correctly left with a monitor on it rather than a manhunt. Staff judgment is spending investigation effort in proportion to blast radius, the discipline of incident response is knowing when "mitigated, monitored, and moving on" is the right call and when it isn't.

See also.
tools.md, the instrument panel: which tool answers which OS level question
concepts.md, the ten rung ladder every failure mode here traces back to./linux unix/ index.md, the shell, filesystem, and command environment these tools live in./concurrency/ index.md, races, shared state, and the thread level nightmares behind the heisenbugs./debugging/ index.md, the general systematic debugging discipline this domain specializes


Part 16. Tools.

Operating Systems for Developers, Tools.
The instruments that turn "the process is weird" into a specific, named fact about what your code is asking the machine, and the ones you wire up before the incident, because the incident is not the time to add logging.

Every tool below reads one of the primitives from the concepts ladder: processes and threads, the scheduler's states, virtual vs. resident memory, the file descriptor table, the syscall boundary, signals, and I/O readiness. None of them is magic. Each one answers a single question about the live machine, and the staff move is knowing which question you're actually asking before you type. A junior runs five tools and stares at the output. A staff engineer forms one hypothesis, "this is fd exhaustion," "this is a blocking syscall," "this is swap", then reaches for the one tool that confirms or kills it.

A note before the panel: exact flags differ across Linux distributions, macOS, and BSD, and some tools (strace, ) are Linux only while others have cousins elsewhere (dtruss/dtrace on macOS, truss on some Unixes). This doc names capabilities and the canonical Linux tool; when you're on a different platform, reach for the equivalent rather than assuming the flag.

The toolbox at a glance.

Core tools, deeply.

top / htop, the situational awareness glance.

What it is: a live, self refreshing dashboard of every process, sorted by resource use, with system wide totals for CPU, memory, and swap at the top.

How a staff engineer actually uses it: not by staring at the big number, but by reading the shape of the load. The tutorial teaches "look at %CPU." The real read is the load average versus core count, the split between user time and system (kernel) time, and, the line almost everyone ignores, I/O wait. High user CPU says your code is compute bound (ladder rung 2). High system CPU says you're hammering the kernel, which usually means too many syscalls (rung 6). High I/O wait with low CPU means the cores are idle waiting on disk or network, adding threads there will not help. And the swap line is the silent killer: a machine that has started paging looks "slow" everywhere at once, and no per process CPU number explains it until you notice swap is non zero and climbing.

One power move: switch the view to show threads and per core breakdown. A process pinned at "100% CPU" on an 8 core box might be one hot thread (a CPU bound loop that can't be parallelized) or eight threads at 100% each (genuinely saturating the machine). Those are completely different problems, one needs an algorithm, the other needs backpressure or fewer workers, and the aggregate number hides which you have. In htop you toggle thread display; in top you enable per core and per thread views. This single distinction, threads vs. cores, is rung 2 made visible.

Its blind spot: top tells you that a process is using CPU or memory, never why. It cannot show you which function is hot, which allocation is leaking, or which syscall is blocking. It's a smoke detector, not a map of the fire. The instant top has told you which process and which resource, you must switch tools, staying in top and watching numbers wiggle is how an hour disappears.

ps, the precise, scriptable snapshot.

What it is: a one shot listing of processes and their attributes, PID, parent PID, state, VSZ, RSS, start time, command, that you can filter and format exactly.

How a staff engineer actually uses it: ps is what top is not, scriptable and precise. You use it to answer pointed questions: which processes are in the D state (uninterruptible sleep, blocked in a syscall on slow storage, rung 2 + 6)? Which have a parent PID of 1 (orphans that got re parented to init, rung 7)? Which are zombies (state Z, a dead child the parent never reaped)? You reach for a specific output format so the columns you care about, RSS, state, PPID, thread count, line up for grep and comparison over time.

One power move: capture RSS for a suspect process on a schedule, the same ps invocation every 30 seconds into a log, and diff the numbers. A leak is a straight line up over minutes; a healthy process oscillates around a plateau. This turns "I think memory is growing" into a slope you can point at, and it's the cheapest leak detector that exists, no profiler, no instrumentation, just RSS over time. This is the manual version of the setup move below.

Its blind spot: ps is a single frozen frame. It cannot show a trend, a spike between samples, or anything that happened before you ran it. A process that leaks in bursts, or that was killed a minute ago, is invisible. For trends you sample repeatedly (see above) or you needed instrumentation already running., the kernel's own paperwork.

What it is: on Linux, a virtual filesystem where each running process has a directory exposing the kernel's internal bookkeeping as readable files, status, maps, limits, stack, cmdline, and more.

How a staff engineer actually uses it: this is the ground truth layer you drop to when a friendly tool is summarizing away the detail you need. gives the real memory breakdown (including RSS and VSZ) and the thread count. is a directory of symlinks, one per open descriptor, so you can literally see that fd 7 points at a socket and fd 200 points at a log file the code forgot to close (rung 5). shows every mapped memory region: text, heap, stack, and each mmap'd file (rungs 3, 4). shows the actual ceilings this process runs under. Nothing is interpreting or rounding for you here, it's the kernel's record, verbatim.

One power move: count the entries in and compare against the process's fd limit from. If open descriptors are at 90% of the ceiling and climbing, you have found an imminent EMFILE crash before it happens (rung 5), and the symlinks in tell you exactly what kind of thing is leaking (all sockets to one host? all handles to one file?), which points straight at the buggy code path.

Its blind spot: is Linux specific and it is still a snapshot per read, it shows the current state, not the history of how the process got there. And it's verbose enough that scanning it by eye without a hypothesis wastes time; you go to to confirm a specific fact, not to browse.

lsof, what is open, everywhere.

What it is: "list open files," which on a Unix system means nearly everything, since regular files, sockets, pipes, and devices are all descriptors (rung 5). It maps the open descriptor tables of processes to the actual resources behind them.

How a staff engineer actually uses it: two directions. Forward: "what does this process have open?", to hunt an fd leak or see which sockets a server is holding. Backward: "who has this open?", which process is bound to a port, which process is pinning a file you can't delete, which process still holds a handle to a deleted but not freed file (the classic "disk is full but I deleted the logs", a process still holds the unlinked file open, so the blocks aren't reclaimed until it closes or dies). That backward query is the one juniors don't know exists and staff reach for constantly.

One power move: when a deploy fails with "address already in use," lsof on the port name the exact PID still bound to it, usually a previous instance that didn't shut down cleanly (which loops right back to the signal handling problem in rung 7: it ignored SIGTERM). You've found both the immediate blocker and the root cause in one query.

Its blind spot: lsof is a snapshot and can be slow on a busy machine (it walks every process's descriptor table). It tells you what is open, not why the code opened it or forgot to close it, that's a code question. And on a machine with tens of thousands of descriptors, an unfiltered lsof is a firehose; you narrow to a PID, a port, or a file or it's noise.

strace, the syscall confessional (Linux).

What it is: a tool that intercepts and prints every system call a process makes, name, arguments, return value, and error code (rung 6). It is the single most illuminating tool in this whole domain, because the syscall boundary is where your code stops being private and starts asking the kernel for things.

How a staff engineer actually uses it: a process that "just hangs" is a black box until you attach a syscall tracer and see it sitting in a read on a socket that will never deliver, or blocked on a lock, or retrying a failing connect. A process that "fails for no reason" reveals itself failing an open with ENOENT (wrong path) or EACCES (permissions), the errno is the answer. And a process that's mysteriously slow shows its hand as either one slow blocking syscall or millions of tiny ones (the un buffered I/O signature: a thousand one byte writes instead of one big one, each paying the full user becomes kernel crossing cost from rung 6). Staff engineers reach for the summary mode that counts syscalls and totals time per syscall, because "where is the time going at the OS level" is answered in one screen.

One power move: attach to an already running, already stuck process rather than launching under the tracer. When production is hung right now, you attach by PID, watch a few seconds of syscalls, see exactly what it's blocked on, and detach. You've diagnosed a live hang without restarting it, and without destroying the very state you needed to see.

Its blind spot: strace only sees the kernel boundary. Pure user space work, a tight CPU loop, a busy wait, a garbage collection pause, a spin on a userspace lock, makes no syscalls, so the trace goes silent exactly when the process is busiest. If strace shows nothing happening but the CPU is pegged, that's your signal the problem is above the syscall line, and you switch to a profiler. Also: tracing has real overhead and changes timing, which can mask or move race conditions (see the heisenbug warning in debug.md).

free / vmstat, the whole machine memory and paging view.

What it is: free summarizes total, used, and available memory and swap; vmstat adds a live per interval view of paging activity, run/blocked process counts, and CPU split.

How a staff engineer actually uses it: to answer the question top's per process view can't, is the machine short on memory, and is it paging? The critical column in vmstat is swap in/swap out activity: sustained non zero paging means active pages are being pushed to disk and faulted back (rung 3), and every such fault is a slow disk read wearing a memory access costume. That's the difference between "one process is big" (fixable by fixing that process) and "the whole box is thrashing" (every process is slow, and the fix is more RAM or less demand). The run/blocked counts also expose whether tasks are piling up waiting on the CPU versus waiting on I/O.

One power move: read available memory, not free memory. "Free" looks alarmingly low on a healthy Linux box because the kernel uses spare RAM as file cache, and will instantly give it back under pressure. The "available" figure is the honest estimate of what a new allocation can claim. Countless false "we're out of memory!" alarms are just someone reading the wrong column; knowing this is a five second credibility win in an incident channel.

Its blind spot: these are machine wide aggregates, they tell you the system is under memory pressure but not which process caused it. You confirm the culprit back in top/ps by RSS. And "available" is an estimate, not a guarantee, for pathological allocation patterns.

Limits and ceilings, ulimit, cgroups.

What it is: the configured caps a process runs under, max open files, max memory, stack size, max processes, set per process (ulimit, visible in ) and, for containers, by cgroups.

How a staff engineer actually uses it: as the sanity check before declaring a leak or a bug. "Too many open files" might be a genuine descriptor leak, or it might be a perfectly healthy server run under a default limit that's simply too low for its connection count. Checking the actual limit first tells you whether to hunt a leak in the code or raise a ceiling in the config. Same for memory: a container "OOM killed" at 512 MB isn't necessarily leaking, it may just need more than its cgroup ceiling allows for its real working set (rung 10).

One power move: when a container mysteriously dies, read its cgroup memory limit and its peak memory usage from the cgroup accounting files before touching the application code. If peak sat right at the limit, the kernel's OOM killer enforced the cgroup ceiling, that's an infrastructure fact (raise the limit or shrink the workload), not an application bug, and you've saved yourself a day of profiling a process that was behaving correctly for the box it was given.

Its blind spot: limits tell you the ceiling, never whether hitting it is legitimate. A process at its fd limit could be leaking or genuinely need that many; the limit check narrows the question but the code still has to answer it.

Choosing under pressure.

The panel is only useful if you know which instrument to grab first. The four situations that cover most OS level incidents:

"The box is slow / hot." Start at top/htop and read the shape. High user CPU becomes a profiler and the code (rung 2). High system CPU becomes strace to find the syscall storm (rung 6). High I/O wait becomes it's disk or network, not CPU; look at what's blocked (ps for D state processes). Non zero, climbing swap becomes free/vmstat, it's a memory problem masquerading as a CPU problem (rung 3). One tool, one branch, don't run all four.

"Memory keeps climbing." Confirm it's real first: sample RSS with ps over a few minutes and look for a straight line slope, not a plateau. Then split the question, is it your process's heap (rung 4, growing RSS in ) or is the machine under pressure and paging (rung 3, vmstat swap activity)? Those have different fixes. Only after you've localized do you reach for an allocation profiler.

"Too many open files" / a resource won't release. Straight to lsof (or ) to see what is open and in what proportion, and to see the ceiling. The mix of descriptors names the leaking code path (all sockets to one host becomes a connection pool that never closes). For "port already in use" or "can't delete this file," use lsof's backward query to find who's holding it.

"The process is hung / doing nothing." Attach strace to the live PID and watch. If it's blocked in a syscall, the trace names exactly which one and on what (rung 6). If the trace is silent but CPU is pegged, the work is in user space, detach and go to a profiler. If it's silent and CPU is idle, it's waiting on something external (a lock, a peer that went away, a read that'll never return), and the last few syscalls before the silence usually name what.

Setup that pays rent.

The staff move is that most of this diagnosis should be possible without SSH ing into a hurting box at 3 a.m., because you instrumented before you needed to. The incident is not the time to add logging.
Sample the fundamentals continuously, before you need them. RSS, fd count, thread count, and CPU per process, logged on an interval, turn every future "when did this start?" from a guess into a graph. The cheapest version is a cron driven ps/ sampler; the richer version is a metrics agent. Either way, the leak's slope is already recorded when you go looking, you are not starting the clock at the moment of pain.
Export the ceilings as metrics, not just the usage. Graphing fd count is half the picture; graph it against the fd limit so the alert fires at 80% of the actual ceiling, not at some guessed absolute number. Same for memory against the cgroup limit. An alert that knows the ceiling predicts EMFILE and OOM kills days ahead instead of paging you after the crash.
Make graceful shutdown real and tested (rung 7). Trap SIGTERM, stop accepting new work, drain in flight requests, then exit, and actually test that the process dies cleanly within the orchestrator's grace period. Half the "port already in use" and "won't stop" incidents are a service that ignored SIGTERM and had to be SIGKILLed, leaving state behind. This is config you write once and it prevents a recurring class of 3 a.m. pages.
Keep the tracing tools installed in the image. A stripped production container with no strace, no lsof, no procps is a box you cannot interrogate when it's on fire, and you'll be trying to install packages into a dying container while customers wait. Bake the instruments into the image (or have a sidecar/debug image ready) so the panel is available the moment you need it.
Alert on the leading indicators, not the crash. Swap activity climbing, fd count approaching the limit, D state process count rising, RSS slope turning positive and staying positive, these all precede the outage they cause. Wiring alerts to the precursors (see the SLO discipline in./slos and alerting/ index.md) buys you the minutes to mitigate before customers ever notice.

For how to use these instruments once something is actually broken, the triage order, the bisection strategies, the classic nightmare bugs, see the debugging playbook. For the primitives every tool here reads, keep concepts.md open beside you.


Part 17. Dictionary.

Operating Systems for Developers, Reading What Your Code Asks the Machine, Dictionary.

Every term used across the ten rungs of this guide, defined in plain English, a reference to reach for when a word appears in a lesson and you want a crisp, standalone explanation.
Address space: The full range of memory addresses a process is allowed to reference. On a 64 bit system this range is enormous, but most of it is unmapped; the OS carves out regions for code, data, heap, and stack within it.
Address translation: The MMU's act of converting a virtual address (what your code sees) into a physical address (where the bytes actually live in RAM). It happens on every memory access and is invisible to application code unless a page fault fires.
Anonymous pipe: A pipe created in memory with no filesystem name, used only between a parent and its child processes. The shell operator creates one; once both ends are closed the pipe disappears.
Async signal safety: The property of a function that makes it safe to call from inside a signal handler. Only a small set of system calls are guaranteed async signal safe; calling malloc or printf from a handler risks deadlock or corruption.
Backpressure: The mechanism by which a slow consumer signals to a fast producer to slow down. In pipes and sockets this happens automatically when kernel buffers fill up and write calls block; ignoring it causes memory bloat or dropped data.
Blocked / sleeping state: A process state where the process is waiting for an external event, a read to return data, a lock to be released, a timer to fire, and is not consuming CPU. The scheduler will not give it CPU time until that event arrives.
Blocking I/O: An I/O model where a call such as read or accept does not return until the data or connection is available. The calling thread sleeps in the kernel until the operation completes, making it simple to reason about but costly if many operations need to run concurrently.
brk: A syscall that moves the boundary of the heap segment up or down, changing how much memory the process owns for dynamic allocation. malloc calls brk (or mmap) under the hood; application code rarely calls it directly.
Buffering: Accumulating data in memory before passing it onward, to amortize per call overhead. The C standard library buffers writes to stdout by default; this can cause data to appear out of order or be lost on crash if buffers are not flushed.
C10k problem: The challenge, named around the year 2000, of handling ten thousand simultaneous network connections on a single machine. It exposed the limits of the thread per connection model and drove the design of readiness multiplexing APIs like epoll.
Call stack: The live sequence of function activation records (frames) from the bottom of the program to the currently executing function. Each function call pushes a frame; each return pops one. Debuggers and profilers display this as a stack trace.
cgroup: A Linux kernel feature that groups processes and enforces limits on their collective resource consumption, CPU time, memory, network bandwidth, and more. Containers are built on top of cgroups to provide resource isolation.
Container: A process (or group of processes) isolated from the host system using Linux namespaces and cgroups. From the inside it looks like a separate machine; from the outside it is ordinary processes with constrained visibility and resource limits.
Context switch: The act of saving the CPU state of one running task and restoring the saved state of another so that a different task can run. It has a measurable cost in CPU cycles and cache disruption; excessive switching degrades throughput.
Cooperative scheduling: A scheduling model in which the running process voluntarily yields the CPU rather than being forcibly preempted. It is simpler to implement but means a misbehaving process can starve all others; most OS kernels use preemptive scheduling instead.
Concurrency: The ability of a system to deal with multiple tasks that are in progress at the same time, even if only one executes at any instant. Concurrency is about structure; two threads taking turns on one core is concurrent but not parallel.
Copy on write: An optimization where two entities share the same physical page until one of them tries to write to it, at which point the kernel makes a private copy. fork uses this so the child does not immediately duplicate all of the parent's memory.
CPU bound: A workload whose performance bottleneck is raw computation, the CPU is always busy. More threads do not help past the number of physical cores; faster math or algorithmic improvements are the levers.
CPU throttling: A cgroup enforcement action that limits how much CPU time a container or process group may consume per scheduling period. The processes still run, but they are paused when their quota is exhausted, causing latency spikes rather than outright errors.
Data segment (BSS): The region of a process's address space holding global and static variables. Initialized globals go in the data section; zero initialized or uninitialized globals go in BSS (historically "Block Started by Symbol"), which the OS initializes to zero at program start.
Default signal action: What the kernel does when a process receives a signal and has not installed a custom handler. For most signals the default is to terminate the process, sometimes with a core dump; for SIGCHLD the default is to ignore it.
Don't block the event loop: The cardinal rule of event loop architectures, any call that sleeps (a blocking syscall, a heavy CPU loop) stops the loop from processing any other event for that entire duration, causing all other clients to stall.
Dynamic allocation: Requesting memory from the heap at runtime, as opposed to declaring fixed size variables at compile time. In C this is done with malloc/free; in higher level languages the runtime handles it, often with garbage collection.
EACCES: A POSIX error code meaning "permission denied." The calling process tried an action, opening a file, binding a port, sending a signal, that its credentials do not authorize.
EAGAIN / EWOULDBLOCK: An error code returned by a non blocking syscall when the requested operation cannot complete immediately, a socket has no data ready, a pipe is full. It means "try again later," not a permanent failure.
EMFILE / ENFILE: EMFILE means the calling process has reached its per process file descriptor limit; ENFILE means the system wide limit on open files is exhausted. Both present as "too many open files" errors, often caused by descriptor leaks.
ENOENT: A POSIX error code meaning "no such file or directory." It is one of the most common errors seen in strace output and usually means a path is wrong, a file was not created yet, or a symlink is dangling.
epoll: A Linux specific readiness notification API that scales efficiently to hundreds of thousands of file descriptors. Unlike select and poll, it maintains state in the kernel so only the file descriptors that became ready are returned.
errno: A thread local integer set by the kernel or C library after a failed syscall to indicate why it failed. It is not cleared on success, so it must be checked immediately after a failure, before any other library call overwrites it.
Event loop: A design pattern where a single thread repeatedly calls a multiplexing API (epoll, kqueue), receives a list of ready file descriptors, dispatches handlers for each, and loops back. It enables high concurrency without many threads.
execve: A syscall that replaces the current process's program image with a new one. After execve the same PID continues, but it is now running entirely different code; the old memory, code, and open file descriptors (mostly) are replaced.
File descriptor: A small non negative integer that represents an open resource, a file, socket, pipe, or device, inside a process. All I/O in Unix is expressed as operations on file descriptors, making the interface uniform.
File descriptor table: A per process kernel data structure that maps file descriptor numbers to open file descriptions. When you call open, the kernel finds the lowest unused slot and returns that number.
File offset: The position within an open file where the next read or write will operate. It advances automatically with each call and can be repositioned with lseek. Two processes opening the same file get independent offsets.
fork: A syscall that creates an exact copy of the calling process, the child inherits memory (copy on write), file descriptors, and signal dispositions. The only difference is the return value: the parent gets the child's PID, the child gets zero.
Fragmentation: Wasted or unusable memory arising from allocation patterns. External fragmentation leaves gaps between live allocations too small to satisfy new requests; internal fragmentation wastes space inside an allocation block larger than needed.
Garbage collection: Automatic reclamation of heap memory that is no longer reachable by the program. It eliminates use after free and most leaks but introduces pause times and overhead; how it interacts with the OS scheduler matters in latency sensitive services.
Graceful shutdown: The practice of catching a termination signal, stopping new work, finishing in flight work, flushing buffers, and closing connections before exiting. It contrasts with an abrupt SIGKILL which gives no cleanup opportunity.
Heap: The region of a process's address space used for dynamic (runtime) allocations. It grows upward from the end of the data segment; malloc and free manage it, carving it into variable sized chunks. Long lived objects live here.
init process: The first process started by the kernel, always assigned PID 1. It is the ancestor of all other processes and has special responsibility: if it is the parent of a process that exits, it must reap the zombie; in containers, your app may inadvertently become PID 1.
Inter process communication (IPC): The collection of mechanisms that let separate processes exchange data or synchronize, pipes, FIFOs, Unix sockets, network sockets, shared memory, semaphores, and message queues.
I/O bound: A workload whose performance bottleneck is waiting for I/O, disk reads, network responses, database queries. Adding more threads can help because idle threads do not waste CPU; reducing latency of the I/O source is often the key lever.
Kernel space: The privileged memory region where the OS kernel runs. Code here can access hardware directly and is protected from user space processes. Entering it requires a mode switch, which has a cost.
kqueue: The readiness notification API on BSD derived systems (macOS, FreeBSD). It plays the same role as epoll on Linux, efficiently monitoring many file descriptors for events, but with a somewhat different interface.
Load average: A metric reported by the OS (visible in top) representing the average number of runnable or uninterruptible sleep processes over the last 1, 5, and 15 minutes. A load average above the number of CPUs indicates queuing.
lsof: A command line tool ("list open files") that shows every file descriptor open across all processes, including files, sockets, and pipes. Essential for diagnosing descriptor leaks and seeing what a process is connected to.
Memory isolation: The guarantee that one process cannot read or write another process's memory. Enforced by the MMU using separate page tables per process; a bug in one process cannot corrupt another's state.
Memory leak: Heap memory that was allocated but never freed, and is no longer reachable by the program. In long running servers, leaks accumulate until RSS grows to the point the OOM killer intervenes.
Message framing: The layer of protocol logic that marks where one logical message ends and the next begins inside a byte stream. TCP and pipes deliver bytes, not messages; every application protocol must define its own framing (length prefix, delimiter, etc.).
MMU: The Memory Management Unit, a hardware component on the CPU responsible for translating virtual addresses to physical addresses on every memory access. It uses page tables maintained by the kernel to do this translation.
mmap: A syscall that maps a file or anonymous memory region directly into the process's address space. It is used by dynamic linkers to load shared libraries, by runtimes to allocate large heap regions, and by applications for memory mapped file I/O.
Mode switch: The transition between user mode (restricted, your code) and kernel mode (privileged, OS code). Triggered by syscalls, interrupts, and exceptions. It saves and restores registers and has a measurable overhead.
Mount namespace: A Linux namespace that isolates the filesystem mount table. Processes in different mount namespaces can see different directory trees, allowing containers to have their own root filesystems.
Named pipe (FIFO): A pipe that exists as a named entry in the filesystem, allowing unrelated processes to communicate through it by opening the path. Unlike anonymous pipes, both ends can be opened independently.
Namespace: A Linux kernel feature that partitions global resources so that a set of processes sees its own isolated view. Types include PID, mount, network, UTS, IPC, and user namespaces. Namespaces are one of the two pillars of containers.
Network namespace: A Linux namespace that gives processes their own isolated network stack, interfaces, routing tables, iptables rules, and port numbers. Each container typically has its own network namespace.
Network socket: A file descriptor representing one end of a network connection (TCP or UDP). Unlike Unix sockets, it communicates over IP, traversing the network stack and possibly leaving the machine entirely.
Niceness / priority: A hint to the scheduler expressing how willing a process is to yield CPU time to others. Niceness ranges from 20 (highest priority, least nice) to 19 (lowest priority, most nice). Raising niceness is one way to deprioritize background work.
Non blocking I/O: An I/O mode where syscalls return immediately even if the operation cannot complete, setting EAGAIN instead of sleeping. The caller must retry or use a multiplexing API to know when to retry.
open / read / write / close: The four fundamental file I/O syscalls. open creates or opens a file and returns a file descriptor; read and write transfer bytes; close releases the descriptor. Nearly all I/O is built on these primitives.
OOM killer: The Linux kernel subsystem that selects and kills a process when the system runs out of memory and cannot reclaim more. It scores processes by their memory footprint and other heuristics; the killed process may not be the one that caused the exhaustion.
Orphan process: A process whose parent has exited without waiting for it. The kernel re parents the orphan to PID 1 (init), which is then responsible for eventually reaping it. Orphans are not inherently harmful; zombies are.
Over commit: The Linux policy of granting virtual memory allocations even when physical RAM plus swap cannot back them all, on the bet that not all pages will be touched at once. It makes large malloc calls succeed cheaply but shifts the risk of actual exhaustion to runtime.
Page: The unit of memory that the MMU and OS work with, typically 4 KB. Virtual to physical mapping, page faults, and swap all operate one page at a time. Huge pages (2 MB or 1 GB) are supported to reduce TLB pressure for large allocations.
Page fault (minor/major): An interrupt triggered when code accesses a virtual address with no valid physical mapping. A minor fault is resolved in kernel (e.g., zero filling a new page, copy on write split) without disk I/O. A major fault requires reading a page from disk and is far more expensive.
Page table: A kernel data structure that records the mapping from each virtual page to its physical page frame (or marks it as not present). Each process has its own page table; the MMU hardware walks it on every memory access.
Parallelism: Two or more tasks executing simultaneously on different physical cores. Parallelism requires multiple cores; concurrency does not. A parallel program is a subset of concurrent programs.
Partial read / partial write: A read or write syscall that transfers fewer bytes than requested without being an error. This is normal for pipes and sockets; correct code loops until all bytes are transferred or EOF/error is reached.
Physical memory (RAM): The actual silicon memory chips in the machine holding live data and code pages. It is a finite shared resource managed by the kernel; the OS maps virtual pages onto physical frames and evicts cold pages to swap when RAM is scarce.
PID 1: The special process with process ID 1, traditionally init or systemd on a host. In a container, the first process started becomes PID 1 and inherits its responsibilities, including signal forwarding and zombie reaping, whether or not it is prepared for them.
PID namespace: A Linux namespace that gives processes an isolated view of PID numbers. Inside a container, the first process is PID 1 from its own perspective; the host sees it as a much larger number.
Pipe (shell ): A shell construct that connects the standard output of one command to the standard input of the next using an anonymous pipe. The kernel buffers data between them; the two commands typically run as concurrent processes.
poll: A syscall that waits for events on a set of file descriptors, similar to select but without its fd count limit. It still requires the kernel to scan the entire list on each call, which limits scalability at very large fd counts.
Preemption: The OS's ability to forcibly remove a running process from the CPU when its time slice expires, without the process's cooperation. Preemptive scheduling ensures no single process monopolizes the CPU.
Process: A running instance of a program with its own isolated address space, file descriptors, and OS managed state. Two processes running the same program are independent; one cannot access the other's memory without explicit IPC.
Process lifecycle: The sequence of states a process moves through from creation (fork) through running, sleeping, and stopping, to termination. Understanding this lifecycle explains zombies, orphans, signal delivery, and container PID 1 behavior.
Program vs process: A program is a static artifact, an executable file on disk. A process is that program brought to life by the OS: it has a PID, memory, open files, and a position in the scheduler. Many processes can run from the same program simultaneously.
ps: A command line tool that snapshots the current process table, showing PIDs, states, resource usage, and command lines. Unlike top, it is non interactive and easy to parse in scripts.
Readiness multiplexing: The technique of asking the kernel to watch many file descriptors and report which ones have data ready to read or space ready to write, instead of blocking on each one. select, poll, epoll, and kqueue are all readiness multiplexing APIs.
Ready queue: The data structure the scheduler maintains holding all processes that are runnable, not blocked, not stopped, and waiting for their turn on a CPU. The scheduler picks from this queue when a CPU becomes free.
Reaping: The act of a parent process calling wait (or a variant) to collect the exit status of a dead child, allowing the kernel to fully release the child's resources. Until reaped, the child remains a zombie in the process table.
Redirection: A shell feature that rewires a process's standard file descriptors before the program starts. points stdout to a file; points stdin from a file; merges stderr into stdout.
RSS (resident set size): The amount of RAM currently occupied by a process's pages, the physical memory it is actually consuming right now. RSS is what matters for memory pressure and is always less than or equal to VSZ.
Running state: The process state where the process is actively executing instructions on a CPU core. At any instant only one process per core can be in this state.
Scheduler: The kernel subsystem that decides which ready process runs next and for how long. Modern schedulers balance fairness, responsiveness, and throughput across many competing processes using priority, niceness, and other heuristics.
Segmentation fault (SIGSEGV): A signal sent to a process by the kernel when it accesses a virtual address it has no valid mapping for, a null pointer dereference, a buffer overflow into unmapped memory, or writing to a read only page. The default action is to terminate the process.
select: The oldest and most portable readiness multiplexing syscall. It watches three sets of file descriptors (read, write, except) but is limited in the maximum fd number it can handle and requires rebuilding the watch set on every call.
Semaphore / mutex: Synchronization primitives used when multiple threads or processes share a resource. A mutex is a binary lock; a semaphore is a generalized counter. Both prevent concurrent access from causing data corruption.
Shared memory: An IPC mechanism where two or more processes map the same physical memory pages into their address spaces. It is the fastest IPC mechanism, data is not copied, but requires explicit synchronization (mutexes, semaphores) to avoid races.
Signal: An asynchronous notification delivered to a process by the kernel or by another process. Signals interrupt the normal flow of execution at any point; the process can catch them (with a handler), ignore them, or let the default action apply.
Signal handler: A function registered with sigaction or signal that the kernel calls when a specific signal is delivered. It runs asynchronously, interrupting whatever the process was doing; only async signal safe functions may be called inside it.
SIGCHLD: A signal sent to a parent process when one of its children changes state, exits, stops, or resumes. The default action is to ignore it; servers catch it to reap zombie children promptly.
SIGHUP: Originally sent to a process when its controlling terminal disconnects. By convention, many daemons treat it as a request to reload their configuration without restarting.
SIGINT: The interrupt signal, sent when the user presses Ctrl+C. Its default action is to terminate the process; interactive programs often catch it to prompt for confirmation or clean up.
SIGKILL: An uncatchable, unignorable signal that immediately terminates the target process. The kernel enforces it directly; no cleanup code in the process runs. It is the last resort when SIGTERM is ignored.
SIGPIPE: Sent to a process that writes to a pipe or socket whose read end has been closed. The default action is to terminate the process; servers typically ignore it and handle the EPIPE error from the write call instead.
SIGSTOP / SIGCONT: SIGSTOP pauses a process unconditionally (also uncatchable); SIGCONT resumes it. The shell job control system (Ctrl+Z, bg, fg) uses these signals.
SIGTERM: The polite termination signal, the default signal sent by kill. Unlike SIGKILL it can be caught, allowing the process to perform graceful shutdown before exiting.
socket / connect / accept: The core network programming syscalls. socket creates a socket file descriptor; connect initiates a connection to a remote address (client side); accept waits for an incoming connection and returns a new fd for it (server side).
Stack: The region of a process's address space holding the current thread's call frames, local variables, return addresses, and saved registers. It is fixed in size (set by ), grows downward, and is managed automatically as functions call and return.
Stack frame: The chunk of stack memory allocated when a function is called, holding its local variables, arguments, the return address, and saved register values. It is reclaimed automatically when the function returns.
Stack overflow: A crash that occurs when the stack grows beyond its allocated limit, typically from unbounded recursion or very large local variables. The OS sends SIGSEGV when the process touches the guard page below the stack.
Standard error (stderr, fd 2): The file descriptor conventionally used for error messages and diagnostics. It is separate from stdout so that errors can be redirected independently.
Standard input (stdin, fd 0): The file descriptor a process reads from by default. When running interactively it is the terminal keyboard; shells and pipelines redirect it to files or other commands.
Standard output (stdout, fd 1): The file descriptor a process writes normal output to. Piped to the next process in a pipeline, redirected to a file with, or displayed on the terminal.
strace: A Linux tool that traces every syscall made by a process, printing the call name, arguments, return value, and elapsed time. It is indispensable for diagnosing mysterious failures, turning "something went wrong" into a specific syscall and errno.
Swapping / swap: Moving a page from physical RAM to a disk backed swap area when RAM is full, and reloading it later on a page fault. Swap extends effective memory but at a severe latency cost; heavy swapping ("thrashing") causes systems to become nearly unresponsive.
System call (syscall): The mechanism by which user space code requests a privileged service from the kernel, creating processes, opening files, sending network data, allocating memory. It causes a mode switch into kernel space and back.
Text/code segment: The region of a process's address space holding the compiled machine instructions of the program. It is typically mapped read only and executable; multiple processes running the same binary usually share this segment physically.
Thread: An independent execution context within a process. All threads in a process share the same address space and file descriptors, but each has its own stack and register state. Threads are the unit the scheduler actually schedules.
Thread pool: A fixed set of threads created once and reused to handle an arbitrary number of tasks, avoiding the overhead of creating and destroying a thread for each task. Size tuning is important: too few starves throughput; too many causes thrashing.
Thread per connection: An older concurrency model that spawns (or reserves) one thread for each network connection. Simple to code but does not scale past a few thousand connections due to memory and context switch overhead.
Time slice (quantum): The maximum amount of CPU time the scheduler grants to a process before checking whether to preempt it and run something else. Typical values are in the low milliseconds; interactive processes often get shorter quanta for better responsiveness.
top / htop: Interactive tools that display a continuously updating view of the process table, CPU and memory utilization, load averages, and per process resource consumption. htop adds color, mouse support, and easier sorting.
ulimit / RLIMIT NOFILE: Shell built in and underlying kernel mechanism for per process resource limits. RLIMIT NOFILE caps how many file descriptors a process may have open; the limit can be raised up to a system wide ceiling.
Uninterruptible sleep: A process state (shown as 'D' in ps) where the process is waiting for a kernel operation, usually a disk I/O, that cannot be interrupted by a signal. A process stuck in D state cannot even be killed until the operation completes.
Unix domain socket: A socket that communicates between processes on the same machine using a filesystem path rather than IP addresses. Faster than loopback TCP and supports passing file descriptors between processes.
User space: The unprivileged memory region where application code runs. It cannot access hardware directly or modify kernel data structures; all such operations must go through syscalls. The kernel enforces this separation with CPU privilege levels.
Virtual memory: The abstraction that gives each process the illusion of a large, private, contiguous address space, regardless of how much physical RAM is installed. The MMU and OS together maintain the mapping between virtual and physical addresses.
VSZ (virtual size): The total size of a process's virtual address space as tracked in the page table, including regions that are mapped but not yet backed by physical RAM. VSZ is often much larger than RSS and is rarely a useful measure of actual memory pressure.
wait: A syscall a parent process calls to block until one of its children exits, then collect the child's exit status and PID. Calling wait reaps the zombie, freeing its entry in the process table.
Zombie process: A process that has exited but whose exit status has not yet been collected by its parent with wait. The kernel keeps a minimal record of it in the process table until the parent reaps it. Zombies consume a slot but no other resources; many zombies indicate a bug in the parent.
Observability: The ability to understand the internal state of a running system from its external outputs, metrics, logs, and traces. For OS level work this includes tools like strace, top, lsof, and kernel tracing frameworks that expose what processes are actually asking the machine to do.
/proc filesystem: A virtual filesystem mounted at on Linux that exposes kernel state as readable files. Each process has a directory containing its memory maps, file descriptors, status, and command line; tools like ps, top, and lsof read from internally.
