# Operating Systems for Developers — Reading What Your Code Asks the Machine — Dictionary

Every term used across the ten rungs of this guide, defined in plain English — a reference to reach for when a word appears in a lesson and you want a crisp, standalone explanation.

---

- **Address space**: The full range of memory addresses a process is allowed to reference. On a 64-bit system this range is enormous, but most of it is unmapped; the OS carves out regions for code, data, heap, and stack within it.

- **Address translation**: The MMU's act of converting a virtual address (what your code sees) into a physical address (where the bytes actually live in RAM). It happens on every memory access and is invisible to application code unless a page fault fires.

- **Anonymous pipe**: A pipe created in memory with no filesystem name, used only between a parent and its child processes. The shell `|` operator creates one; once both ends are closed the pipe disappears.

- **Async-signal-safety**: The property of a function that makes it safe to call from inside a signal handler. Only a small set of system calls are guaranteed async-signal-safe; calling `malloc` or `printf` from a handler risks deadlock or corruption.

- **Backpressure**: The mechanism by which a slow consumer signals to a fast producer to slow down. In pipes and sockets this happens automatically when kernel buffers fill up and write calls block; ignoring it causes memory bloat or dropped data.

- **Blocked / sleeping state**: A process state where the process is waiting for an external event — a read to return data, a lock to be released, a timer to fire — and is not consuming CPU. The scheduler will not give it CPU time until that event arrives.

- **Blocking I/O**: An I/O model where a call such as `read` or `accept` does not return until the data or connection is available. The calling thread sleeps in the kernel until the operation completes, making it simple to reason about but costly if many operations need to run concurrently.

- **brk**: A syscall that moves the boundary of the heap segment up or down, changing how much memory the process owns for dynamic allocation. `malloc` calls `brk` (or `mmap`) under the hood; application code rarely calls it directly.

- **Buffering**: Accumulating data in memory before passing it onward, to amortize per-call overhead. The C standard library buffers writes to stdout by default; this can cause data to appear out of order or be lost on crash if buffers are not flushed.

- **C10k problem**: The challenge, named around the year 2000, of handling ten thousand simultaneous network connections on a single machine. It exposed the limits of the thread-per-connection model and drove the design of readiness multiplexing APIs like epoll.

- **Call stack**: The live sequence of function activation records (frames) from the bottom of the program to the currently executing function. Each function call pushes a frame; each return pops one. Debuggers and profilers display this as a stack trace.

- **cgroup**: A Linux kernel feature that groups processes and enforces limits on their collective resource consumption — CPU time, memory, network bandwidth, and more. Containers are built on top of cgroups to provide resource isolation.

- **Container**: A process (or group of processes) isolated from the host system using Linux namespaces and cgroups. From the inside it looks like a separate machine; from the outside it is ordinary processes with constrained visibility and resource limits.

- **Context switch**: The act of saving the CPU state of one running task and restoring the saved state of another so that a different task can run. It has a measurable cost in CPU cycles and cache disruption; excessive switching degrades throughput.

- **Cooperative scheduling**: A scheduling model in which the running process voluntarily yields the CPU rather than being forcibly preempted. It is simpler to implement but means a misbehaving process can starve all others; most OS kernels use preemptive scheduling instead.

- **Concurrency**: The ability of a system to deal with multiple tasks that are in progress at the same time, even if only one executes at any instant. Concurrency is about structure; two threads taking turns on one core is concurrent but not parallel.

- **Copy-on-write**: An optimization where two entities share the same physical page until one of them tries to write to it, at which point the kernel makes a private copy. `fork` uses this so the child does not immediately duplicate all of the parent's memory.

- **CPU-bound**: A workload whose performance bottleneck is raw computation — the CPU is always busy. More threads do not help past the number of physical cores; faster math or algorithmic improvements are the levers.

- **CPU throttling**: A cgroup enforcement action that limits how much CPU time a container or process group may consume per scheduling period. The processes still run, but they are paused when their quota is exhausted, causing latency spikes rather than outright errors.

- **Data segment (BSS)**: The region of a process's address space holding global and static variables. Initialized globals go in the data section; zero-initialized or uninitialized globals go in BSS (historically "Block Started by Symbol"), which the OS initializes to zero at program start.

- **Default signal action**: What the kernel does when a process receives a signal and has not installed a custom handler. For most signals the default is to terminate the process, sometimes with a core dump; for `SIGCHLD` the default is to ignore it.

- **Don't block the event loop**: The cardinal rule of event-loop architectures — any call that sleeps (a blocking syscall, a heavy CPU loop) stops the loop from processing any other event for that entire duration, causing all other clients to stall.

- **Dynamic allocation**: Requesting memory from the heap at runtime, as opposed to declaring fixed-size variables at compile time. In C this is done with `malloc`/`free`; in higher-level languages the runtime handles it, often with garbage collection.

- **EACCES**: A POSIX error code meaning "permission denied." The calling process tried an action — opening a file, binding a port, sending a signal — that its credentials do not authorize.

- **EAGAIN / EWOULDBLOCK**: An error code returned by a non-blocking syscall when the requested operation cannot complete immediately — a socket has no data ready, a pipe is full. It means "try again later," not a permanent failure.

- **EMFILE / ENFILE**: EMFILE means the calling process has reached its per-process file descriptor limit; ENFILE means the system-wide limit on open files is exhausted. Both present as "too many open files" errors, often caused by descriptor leaks.

- **ENOENT**: A POSIX error code meaning "no such file or directory." It is one of the most common errors seen in `strace` output and usually means a path is wrong, a file was not created yet, or a symlink is dangling.

- **epoll**: A Linux-specific readiness notification API that scales efficiently to hundreds of thousands of file descriptors. Unlike `select` and `poll`, it maintains state in the kernel so only the file descriptors that became ready are returned.

- **errno**: A thread-local integer set by the kernel or C library after a failed syscall to indicate why it failed. It is not cleared on success, so it must be checked immediately after a failure, before any other library call overwrites it.

- **Event loop**: A design pattern where a single thread repeatedly calls a multiplexing API (epoll, kqueue), receives a list of ready file descriptors, dispatches handlers for each, and loops back. It enables high concurrency without many threads.

- **execve**: A syscall that replaces the current process's program image with a new one. After `execve` the same PID continues, but it is now running entirely different code; the old memory, code, and open file descriptors (mostly) are replaced.

- **File descriptor**: A small non-negative integer that represents an open resource — a file, socket, pipe, or device — inside a process. All I/O in Unix is expressed as operations on file descriptors, making the interface uniform.

- **File descriptor table**: A per-process kernel data structure that maps file descriptor numbers to open file descriptions. When you call `open`, the kernel finds the lowest unused slot and returns that number.

- **File offset**: The position within an open file where the next `read` or `write` will operate. It advances automatically with each call and can be repositioned with `lseek`. Two processes opening the same file get independent offsets.

- **fork**: A syscall that creates an exact copy of the calling process — the child inherits memory (copy-on-write), file descriptors, and signal dispositions. The only difference is the return value: the parent gets the child's PID, the child gets zero.

- **Fragmentation**: Wasted or unusable memory arising from allocation patterns. External fragmentation leaves gaps between live allocations too small to satisfy new requests; internal fragmentation wastes space inside an allocation block larger than needed.

- **Garbage collection**: Automatic reclamation of heap memory that is no longer reachable by the program. It eliminates use-after-free and most leaks but introduces pause times and overhead; how it interacts with the OS scheduler matters in latency-sensitive services.

- **Graceful shutdown**: The practice of catching a termination signal, stopping new work, finishing in-flight work, flushing buffers, and closing connections before exiting. It contrasts with an abrupt `SIGKILL` which gives no cleanup opportunity.

- **Heap**: The region of a process's address space used for dynamic (runtime) allocations. It grows upward from the end of the data segment; `malloc` and `free` manage it, carving it into variable-sized chunks. Long-lived objects live here.

- **init process**: The first process started by the kernel, always assigned PID 1. It is the ancestor of all other processes and has special responsibility: if it is the parent of a process that exits, it must reap the zombie; in containers, your app may inadvertently become PID 1.

- **Inter-process communication (IPC)**: The collection of mechanisms that let separate processes exchange data or synchronize — pipes, FIFOs, Unix sockets, network sockets, shared memory, semaphores, and message queues.

- **I/O-bound**: A workload whose performance bottleneck is waiting for I/O — disk reads, network responses, database queries. Adding more threads can help because idle threads do not waste CPU; reducing latency of the I/O source is often the key lever.

- **Kernel space**: The privileged memory region where the OS kernel runs. Code here can access hardware directly and is protected from user-space processes. Entering it requires a mode switch, which has a cost.

- **kqueue**: The readiness notification API on BSD-derived systems (macOS, FreeBSD). It plays the same role as epoll on Linux — efficiently monitoring many file descriptors for events — but with a somewhat different interface.

- **Load average**: A metric reported by the OS (visible in `top`) representing the average number of runnable or uninterruptible-sleep processes over the last 1, 5, and 15 minutes. A load average above the number of CPUs indicates queuing.

- **lsof**: A command-line tool ("list open files") that shows every file descriptor open across all processes, including files, sockets, and pipes. Essential for diagnosing descriptor leaks and seeing what a process is connected to.

- **Memory isolation**: The guarantee that one process cannot read or write another process's memory. Enforced by the MMU using separate page tables per process; a bug in one process cannot corrupt another's state.

- **Memory leak**: Heap memory that was allocated but never freed, and is no longer reachable by the program. In long-running servers, leaks accumulate until RSS grows to the point the OOM killer intervenes.

- **Message framing**: The layer of protocol logic that marks where one logical message ends and the next begins inside a byte stream. TCP and pipes deliver bytes, not messages; every application protocol must define its own framing (length prefix, delimiter, etc.).

- **MMU**: The Memory Management Unit, a hardware component on the CPU responsible for translating virtual addresses to physical addresses on every memory access. It uses page tables maintained by the kernel to do this translation.

- **mmap**: A syscall that maps a file or anonymous memory region directly into the process's address space. It is used by dynamic linkers to load shared libraries, by runtimes to allocate large heap regions, and by applications for memory-mapped file I/O.

- **Mode switch**: The transition between user mode (restricted, your code) and kernel mode (privileged, OS code). Triggered by syscalls, interrupts, and exceptions. It saves and restores registers and has a measurable overhead.

- **Mount namespace**: A Linux namespace that isolates the filesystem mount table. Processes in different mount namespaces can see different directory trees, allowing containers to have their own root filesystems.

- **Named pipe (FIFO)**: A pipe that exists as a named entry in the filesystem, allowing unrelated processes to communicate through it by opening the path. Unlike anonymous pipes, both ends can be opened independently.

- **Namespace**: A Linux kernel feature that partitions global resources so that a set of processes sees its own isolated view. Types include PID, mount, network, UTS, IPC, and user namespaces. Namespaces are one of the two pillars of containers.

- **Network namespace**: A Linux namespace that gives processes their own isolated network stack — interfaces, routing tables, iptables rules, and port numbers. Each container typically has its own network namespace.

- **Network socket**: A file descriptor representing one end of a network connection (TCP or UDP). Unlike Unix sockets, it communicates over IP, traversing the network stack and possibly leaving the machine entirely.

- **Niceness / priority**: A hint to the scheduler expressing how willing a process is to yield CPU time to others. Niceness ranges from -20 (highest priority, least nice) to 19 (lowest priority, most nice). Raising niceness is one way to deprioritize background work.

- **Non-blocking I/O**: An I/O mode where syscalls return immediately even if the operation cannot complete, setting `EAGAIN` instead of sleeping. The caller must retry or use a multiplexing API to know when to retry.

- **open / read / write / close**: The four fundamental file I/O syscalls. `open` creates or opens a file and returns a file descriptor; `read` and `write` transfer bytes; `close` releases the descriptor. Nearly all I/O is built on these primitives.

- **OOM killer**: The Linux kernel subsystem that selects and kills a process when the system runs out of memory and cannot reclaim more. It scores processes by their memory footprint and other heuristics; the killed process may not be the one that caused the exhaustion.

- **Orphan process**: A process whose parent has exited without waiting for it. The kernel re-parents the orphan to PID 1 (init), which is then responsible for eventually reaping it. Orphans are not inherently harmful; zombies are.

- **Over-commit**: The Linux policy of granting virtual memory allocations even when physical RAM plus swap cannot back them all, on the bet that not all pages will be touched at once. It makes large `malloc` calls succeed cheaply but shifts the risk of actual exhaustion to runtime.

- **Page**: The unit of memory that the MMU and OS work with, typically 4 KB. Virtual-to-physical mapping, page faults, and swap all operate one page at a time. Huge pages (2 MB or 1 GB) are supported to reduce TLB pressure for large allocations.

- **Page fault (minor/major)**: An interrupt triggered when code accesses a virtual address with no valid physical mapping. A minor fault is resolved in-kernel (e.g., zero-filling a new page, copy-on-write split) without disk I/O. A major fault requires reading a page from disk and is far more expensive.

- **Page table**: A kernel data structure that records the mapping from each virtual page to its physical page frame (or marks it as not present). Each process has its own page table; the MMU hardware walks it on every memory access.

- **Parallelism**: Two or more tasks executing simultaneously on different physical cores. Parallelism requires multiple cores; concurrency does not. A parallel program is a subset of concurrent programs.

- **Partial read / partial write**: A `read` or `write` syscall that transfers fewer bytes than requested without being an error. This is normal for pipes and sockets; correct code loops until all bytes are transferred or EOF/error is reached.

- **Physical memory (RAM)**: The actual silicon memory chips in the machine holding live data and code pages. It is a finite shared resource managed by the kernel; the OS maps virtual pages onto physical frames and evicts cold pages to swap when RAM is scarce.

- **PID 1**: The special process with process ID 1, traditionally `init` or `systemd` on a host. In a container, the first process started becomes PID 1 and inherits its responsibilities — including signal forwarding and zombie reaping — whether or not it is prepared for them.

- **PID namespace**: A Linux namespace that gives processes an isolated view of PID numbers. Inside a container, the first process is PID 1 from its own perspective; the host sees it as a much larger number.

- **Pipe (shell |)**: A shell construct that connects the standard output of one command to the standard input of the next using an anonymous pipe. The kernel buffers data between them; the two commands typically run as concurrent processes.

- **poll**: A syscall that waits for events on a set of file descriptors, similar to `select` but without its fd-count limit. It still requires the kernel to scan the entire list on each call, which limits scalability at very large fd counts.

- **Preemption**: The OS's ability to forcibly remove a running process from the CPU when its time slice expires, without the process's cooperation. Preemptive scheduling ensures no single process monopolizes the CPU.

- **Process**: A running instance of a program with its own isolated address space, file descriptors, and OS-managed state. Two processes running the same program are independent; one cannot access the other's memory without explicit IPC.

- **Process lifecycle**: The sequence of states a process moves through from creation (`fork`) through running, sleeping, and stopping, to termination. Understanding this lifecycle explains zombies, orphans, signal delivery, and container PID 1 behavior.

- **Program vs process**: A program is a static artifact — an executable file on disk. A process is that program brought to life by the OS: it has a PID, memory, open files, and a position in the scheduler. Many processes can run from the same program simultaneously.

- **ps**: A command-line tool that snapshots the current process table, showing PIDs, states, resource usage, and command lines. Unlike `top`, it is non-interactive and easy to parse in scripts.

- **Readiness multiplexing**: The technique of asking the kernel to watch many file descriptors and report which ones have data ready to read or space ready to write, instead of blocking on each one. `select`, `poll`, `epoll`, and `kqueue` are all readiness multiplexing APIs.

- **Ready queue**: The data structure the scheduler maintains holding all processes that are runnable — not blocked, not stopped — and waiting for their turn on a CPU. The scheduler picks from this queue when a CPU becomes free.

- **Reaping**: The act of a parent process calling `wait` (or a variant) to collect the exit status of a dead child, allowing the kernel to fully release the child's resources. Until reaped, the child remains a zombie in the process table.

- **Redirection**: A shell feature that rewires a process's standard file descriptors before the program starts. `> file` points stdout to a file; `< file` points stdin from a file; `2>&1` merges stderr into stdout.

- **RSS (resident set size)**: The amount of RAM currently occupied by a process's pages — the physical memory it is actually consuming right now. RSS is what matters for memory pressure and is always less than or equal to VSZ.

- **Running state**: The process state where the process is actively executing instructions on a CPU core. At any instant only one process per core can be in this state.

- **Scheduler**: The kernel subsystem that decides which ready process runs next and for how long. Modern schedulers balance fairness, responsiveness, and throughput across many competing processes using priority, niceness, and other heuristics.

- **Segmentation fault (SIGSEGV)**: A signal sent to a process by the kernel when it accesses a virtual address it has no valid mapping for — a null pointer dereference, a buffer overflow into unmapped memory, or writing to a read-only page. The default action is to terminate the process.

- **select**: The oldest and most portable readiness multiplexing syscall. It watches three sets of file descriptors (read, write, except) but is limited in the maximum fd number it can handle and requires rebuilding the watch set on every call.

- **Semaphore / mutex**: Synchronization primitives used when multiple threads or processes share a resource. A mutex is a binary lock; a semaphore is a generalized counter. Both prevent concurrent access from causing data corruption.

- **Shared memory**: An IPC mechanism where two or more processes map the same physical memory pages into their address spaces. It is the fastest IPC mechanism — data is not copied — but requires explicit synchronization (mutexes, semaphores) to avoid races.

- **Signal**: An asynchronous notification delivered to a process by the kernel or by another process. Signals interrupt the normal flow of execution at any point; the process can catch them (with a handler), ignore them, or let the default action apply.

- **Signal handler**: A function registered with `sigaction` or `signal` that the kernel calls when a specific signal is delivered. It runs asynchronously, interrupting whatever the process was doing; only async-signal-safe functions may be called inside it.

- **SIGCHLD**: A signal sent to a parent process when one of its children changes state — exits, stops, or resumes. The default action is to ignore it; servers catch it to reap zombie children promptly.

- **SIGHUP**: Originally sent to a process when its controlling terminal disconnects. By convention, many daemons treat it as a request to reload their configuration without restarting.

- **SIGINT**: The interrupt signal, sent when the user presses Ctrl+C. Its default action is to terminate the process; interactive programs often catch it to prompt for confirmation or clean up.

- **SIGKILL**: An uncatchable, unignorable signal that immediately terminates the target process. The kernel enforces it directly; no cleanup code in the process runs. It is the last resort when `SIGTERM` is ignored.

- **SIGPIPE**: Sent to a process that writes to a pipe or socket whose read end has been closed. The default action is to terminate the process; servers typically ignore it and handle the `EPIPE` error from the write call instead.

- **SIGSTOP / SIGCONT**: `SIGSTOP` pauses a process unconditionally (also uncatchable); `SIGCONT` resumes it. The shell job control system (Ctrl+Z, `bg`, `fg`) uses these signals.

- **SIGTERM**: The polite termination signal — the default signal sent by `kill`. Unlike `SIGKILL` it can be caught, allowing the process to perform graceful shutdown before exiting.

- **socket / connect / accept**: The core network-programming syscalls. `socket` creates a socket file descriptor; `connect` initiates a connection to a remote address (client side); `accept` waits for an incoming connection and returns a new fd for it (server side).

- **Stack**: The region of a process's address space holding the current thread's call frames — local variables, return addresses, and saved registers. It is fixed in size (set by `ulimit -s`), grows downward, and is managed automatically as functions call and return.

- **Stack frame**: The chunk of stack memory allocated when a function is called, holding its local variables, arguments, the return address, and saved register values. It is reclaimed automatically when the function returns.

- **Stack overflow**: A crash that occurs when the stack grows beyond its allocated limit, typically from unbounded recursion or very large local variables. The OS sends `SIGSEGV` when the process touches the guard page below the stack.

- **Standard error (stderr, fd 2)**: The file descriptor conventionally used for error messages and diagnostics. It is separate from stdout so that errors can be redirected independently.

- **Standard input (stdin, fd 0)**: The file descriptor a process reads from by default. When running interactively it is the terminal keyboard; shells and pipelines redirect it to files or other commands.

- **Standard output (stdout, fd 1)**: The file descriptor a process writes normal output to. Piped to the next process in a pipeline, redirected to a file with `>`, or displayed on the terminal.

- **strace**: A Linux tool that traces every syscall made by a process, printing the call name, arguments, return value, and elapsed time. It is indispensable for diagnosing mysterious failures — turning "something went wrong" into a specific syscall and errno.

- **Swapping / swap**: Moving a page from physical RAM to a disk-backed swap area when RAM is full, and reloading it later on a page fault. Swap extends effective memory but at a severe latency cost; heavy swapping ("thrashing") causes systems to become nearly unresponsive.

- **System call (syscall)**: The mechanism by which user-space code requests a privileged service from the kernel — creating processes, opening files, sending network data, allocating memory. It causes a mode switch into kernel space and back.

- **Text/code segment**: The region of a process's address space holding the compiled machine instructions of the program. It is typically mapped read-only and executable; multiple processes running the same binary usually share this segment physically.

- **Thread**: An independent execution context within a process. All threads in a process share the same address space and file descriptors, but each has its own stack and register state. Threads are the unit the scheduler actually schedules.

- **Thread pool**: A fixed set of threads created once and reused to handle an arbitrary number of tasks, avoiding the overhead of creating and destroying a thread for each task. Size tuning is important: too few starves throughput; too many causes thrashing.

- **Thread-per-connection**: An older concurrency model that spawns (or reserves) one thread for each network connection. Simple to code but does not scale past a few thousand connections due to memory and context-switch overhead.

- **Time slice (quantum)**: The maximum amount of CPU time the scheduler grants to a process before checking whether to preempt it and run something else. Typical values are in the low milliseconds; interactive processes often get shorter quanta for better responsiveness.

- **top / htop**: Interactive tools that display a continuously updating view of the process table, CPU and memory utilization, load averages, and per-process resource consumption. `htop` adds color, mouse support, and easier sorting.

- **ulimit / RLIMIT_NOFILE**: Shell built-in and underlying kernel mechanism for per-process resource limits. `RLIMIT_NOFILE` caps how many file descriptors a process may have open; the limit can be raised up to a system-wide ceiling.

- **Uninterruptible sleep**: A process state (shown as 'D' in `ps`) where the process is waiting for a kernel operation — usually a disk I/O — that cannot be interrupted by a signal. A process stuck in D state cannot even be killed until the operation completes.

- **Unix domain socket**: A socket that communicates between processes on the same machine using a filesystem path rather than IP addresses. Faster than loopback TCP and supports passing file descriptors between processes.

- **User space**: The unprivileged memory region where application code runs. It cannot access hardware directly or modify kernel data structures; all such operations must go through syscalls. The kernel enforces this separation with CPU privilege levels.

- **Virtual memory**: The abstraction that gives each process the illusion of a large, private, contiguous address space, regardless of how much physical RAM is installed. The MMU and OS together maintain the mapping between virtual and physical addresses.

- **VSZ (virtual size)**: The total size of a process's virtual address space as tracked in the page table, including regions that are mapped but not yet backed by physical RAM. VSZ is often much larger than RSS and is rarely a useful measure of actual memory pressure.

- **wait**: A syscall a parent process calls to block until one of its children exits, then collect the child's exit status and PID. Calling `wait` reaps the zombie, freeing its entry in the process table.

- **Zombie process**: A process that has exited but whose exit status has not yet been collected by its parent with `wait`. The kernel keeps a minimal record of it in the process table until the parent reaps it. Zombies consume a slot but no other resources; many zombies indicate a bug in the parent.

- **Observability**: The ability to understand the internal state of a running system from its external outputs — metrics, logs, and traces. For OS-level work this includes tools like `strace`, `top`, `lsof`, `/proc`, and kernel tracing frameworks that expose what processes are actually asking the machine to do.

- **/proc filesystem**: A virtual filesystem mounted at `/proc` on Linux that exposes kernel state as readable files. Each process has a directory `/proc/<pid>/` containing its memory maps, file descriptors, status, and command line; tools like `ps`, `top`, and `lsof` read from `/proc` internally.
