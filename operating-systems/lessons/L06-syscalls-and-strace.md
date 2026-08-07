# Syscalls — The Only Door Between Your Code and the Kernel

> **Every privileged action your program takes is a request, not a command**: your code never directly touches hardware — it knocks on the kernel's door via a syscall, waits for staff to handle it, and gets back a result.

**Tier:** Intermediate  ·  **Lesson handle:** An `strace` run on a small program with a written narration of its OS-level behavior, identification of a failing syscall by its errno, and a verdict on whether any slowness is "too many syscalls" or "one slow syscall."

---

## Intuition

Imagine you're a guest at a large hotel. Your room is comfortable, private, and self-contained. But there are things you cannot do yourself: you can't walk into the kitchen and cook, you can't open the safe behind the front desk, and you absolutely cannot wander into other guests' rooms.

When you need something outside your room, you call the front desk. A staff member handles your request — they enter the kitchen, access the safe, do whatever privileged work is needed — then call you back with the result. You never see the kitchen. You just make requests and receive answers.

Your code is the hotel guest. The kernel is the hotel staff. Your process's private address space is your room. The CPU, disk, network card, and filesystem are the kitchen, the wiring, the safe. The syscall is the phone call to the front desk.

This is the foundation of the entire security and stability model. If any program could directly command the disk controller, one buggy program could corrupt every file on the machine. If any program could directly read physical memory, one process could steal another's secrets. The user/kernel boundary exists so the kernel can enforce policy: check permissions, validate sizes, prevent one process from starving another, and ensure all hardware access goes through code that knows what it's doing.

You already use syscalls constantly without thinking about it. Every time your program opens a file, writes to stdout, allocates a large chunk of memory, creates a socket, or spawns a child process — that's a syscall.

`strace` is the tool that makes this stream visible. It intercepts every syscall and prints it in readable form. Once you can read `strace` output, a black-box program becomes a narrated story: here it opened a file, here it failed to find a config, here it blocked waiting for network data, here it looped sending tiny writes. That story is the lesson.

---

## What's actually happening

### User mode and kernel mode

Modern CPUs have hardware-enforced privilege levels. On x86 these are called "rings" — ring 0 is the most privileged (the kernel runs here), ring 3 the least (your code runs here). Code in ring 3 simply cannot execute certain instructions or write certain control registers. If it tries, the CPU raises a fault, the kernel gets control, and your process typically dies with a segfault. This isn't a software convention that a clever hack can bypass — it is enforced by transistors, on every instruction, with no way around it.

When your program wants something privileged, it doesn't call a kernel function the way it calls `printf`. It executes a special CPU instruction — on Linux/x86-64 the `syscall` instruction; on older 32-bit x86, `int 0x80` — which transitions the CPU from user mode to kernel mode in a controlled way, jumping to one fixed entry point inside the kernel.

From your program's perspective, `write()` in libc looks like a normal function call. But inside that libc wrapper is the `syscall` instruction that crosses the boundary. The wrapper loads arguments into the right registers and translates a negative return value into `errno`. You see a function call; underneath is a controlled hardware trap.

> **Common misconception:** "A syscall is just a function call into the kernel." It is not — it is a hardware-mediated privilege transition. That is why a syscall costs hundreds of nanoseconds to microseconds while a plain function call costs a few nanoseconds, and why the mode switch (staying in the same process) is still different from a full context switch (the scheduler picking a different process).

### The controlled transition in detail

When the `syscall` instruction fires:

1. The CPU atomically switches privilege level from ring 3 to ring 0 and jumps to the kernel's registered entry point.
2. The kernel saves user registers on the kernel stack so your program's execution state can be restored later.
3. The kernel reads the syscall number (in `rax` on x86-64) and dispatches through a table to the right handler function.
4. The kernel does the privileged work: validates the arguments (is this file descriptor valid? does this process have permission?), performs the operation, and prepares a result.
5. The kernel places the return value in `rax`. If it's negative, the C library translates the absolute value into `errno`.
6. The `sysret` instruction fires, switching back to ring 3, restoring user registers, and resuming your program right after the `syscall` instruction.

```mermaid
sequenceDiagram
    participant P as Your code (ring 3)
    participant L as libc wrapper
    participant K as Kernel (ring 0)
    P->>L: write(fd, buf, count)
    L->>K: syscall instruction (nr in rax)
    Note over K: save user registers<br/>validate fd + permissions<br/>do the work
    K-->>L: sysret (result in rax)
    L-->>P: return value, or -1 + errno
```

**One `write()` call is really a round trip through a hardware privilege switch — that round trip, not the bytes moved, is the fixed cost you pay per syscall.**

The whole trip is fast by human standards but expensive by CPU standards: a simple function call takes a few nanoseconds; a syscall takes hundreds of nanoseconds to a few microseconds, because of the mode switch, register save/restore, potential TLB effects, and the possibility that the scheduler runs a different process before returning to yours. This cost is the core reason buffering matters, and we'll come back to it shortly.

### Canonical syscalls grouped by job

Think of syscalls in functional families rather than memorizing a flat list of hundreds. These are the groups you'll encounter most often.

**I/O family — L5's file descriptors in action**

Every syscall in this family operates on a file descriptor — a small integer that names everything: a real file, a socket, a pipe, a terminal, a device.

- `open(path, flags, mode)` — opens or creates a file and returns a new fd. Flags control read/write/create/truncate behavior; mode sets permissions if a new file is created. Returns `-1` and sets errno on failure.
- `read(fd, buf, count)` — reads up to `count` bytes from `fd` into `buf`. Returns the number of bytes actually read, which can be less than `count` (a partial read — always handle this). Returns `0` at end-of-file.
- `write(fd, buf, count)` — writes up to `count` bytes from `buf` to `fd`. Can also transfer fewer bytes than requested (a partial write — always handle this). A return of `-1` with `EPIPE` means the other end of a pipe or socket is closed.
- `close(fd)` — releases the fd. Failing to call this leaks the fd until the process exits — the `EMFILE` / "too many open files" error from L5. Note that `close` does not guarantee the data has reached disk; durability requires `fsync`.
- `lseek(fd, offset, whence)` — moves the file offset for the next read or write.
- `stat(path, statbuf)` / `fstat(fd, statbuf)` — retrieves file metadata: size, permissions, modification time.

**Memory family — connecting to L3 and L4**

- `mmap(addr, length, prot, flags, fd, offset)` — maps a region of virtual address space. It can back that region with a file (reads page-fault in file data), with nothing (anonymous mapping — how `malloc` gets large chunks from the OS), or with a device. This is the syscall behind large heap allocations and behind dynamic linking — the linker uses `mmap` to load shared libraries.
- `munmap(addr, length)` — releases a mapping.
- `brk(addr)` / `sbrk(increment)` — adjusts the top of the heap segment. Historically used directly by `malloc`; modern allocators prefer `mmap` for most allocations. You rarely call `brk` yourself, but you'll see it in `strace` output from simple programs.
- `mprotect(addr, length, prot)` — changes protection flags on a mapped region (read/write/execute). The mechanism by which copy-on-write pages become writable, and how stack guard pages get set to no-access.

**Process family — forward reference to L7**

These get full treatment in L7 (Signals and the Process Lifecycle), but they appear in `strace` output constantly, so name them now.

- `fork()` — creates a copy of the calling process. The child is nearly identical (same memory, same open fds, same signal state) but gets a new PID and a return value of 0, while the parent gets the child's PID. The kernel uses copy-on-write so forking a large process is cheap until either side modifies memory.
- `execve(path, argv, envp)` — replaces the current process image with a new program. The process keeps its PID and open file descriptors (unless opened with `O_CLOEXEC`) but gets an entirely new address space loaded from the binary. `fork` + `execve` is how a shell spawns a command.
- `wait4(pid, status, options, rusage)` / `waitpid(pid, status, options)` — a parent waits for a child to change state (exit, stop, resume). This reaps zombies and collects exit codes.
- `clone(flags, ...)` — the more general version that Linux threads use. `pthread_create` ultimately calls `clone` with flags that say "share this address space and fd table." Threads are processes with shared memory, at the kernel level.
- `exit_group(status)` — terminates the entire thread group (the normal way a process exits). `exit()` in C calls this.
- `getpid()` / `getppid()` — return the process ID and parent process ID.

**Networking family — forward reference to L8**

- `socket(domain, type, protocol)` — creates a socket and returns an fd. The domain is AF_INET (IPv4), AF_INET6 (IPv6), or AF_UNIX (local socket). The type is SOCK_STREAM (TCP-like) or SOCK_DGRAM (UDP-like).
- `connect(sockfd, addr, addrlen)` — initiates a connection. For TCP, this triggers the three-way handshake.
- `bind(sockfd, addr, addrlen)` — assigns an address to a socket (used by servers to claim a port).
- `listen(sockfd, backlog)` — marks the socket as passive (accepting connections), with a queue size.
- `accept(sockfd, addr, addrlen)` — blocks until a client connects, then returns a new fd for that connection.
- `send` / `recv` / `sendto` / `recvfrom` — send and receive data on sockets; essentially `write` and `read` with extra addressing options.
- `setsockopt` / `getsockopt` — configure socket behavior (timeouts, buffer sizes, `SO_REUSEADDR`, etc.).

**Other useful ones you'll see in strace**

- `ioctl(fd, request, ...)` — a catch-all for device-specific control that doesn't fit a clean read/write model. Terminal control, disk geometry, network interface configuration.
- `fcntl(fd, cmd, ...)` — file control: get/set fd flags (like `O_NONBLOCK`), duplicate an fd, set advisory locks.
- `poll(fds, nfds, timeout)` / `select(nfds, readfds, writefds, ...)` — wait for one or more fds to become ready. The precursor to the `epoll`/`kqueue` story in L9.
- `futex(addr, op, ...)` — the fast userspace mutex, the building block of threading primitives. Rarely called directly but constantly present in `strace` output from multithreaded programs.

### The cost spectrum: from pure-compute to syscall-bound to latency-bound

Not all programs use syscalls the same way. Placing your program on this spectrum tells you what's actually limiting it.

**Pure-compute end**: A tight numerical computation (matrix multiplication, sorting an in-memory array) does almost no syscalls — input once, compute, output once. If it's slow, the answer is almost never "reduce syscalls"; you need better algorithms or vectorization. `strace` shows a few calls at startup and shutdown, then silence.

**Chatty I/O middle**: A program that writes one byte at a time, or reads one line at a time from a socket with no buffering, can make millions of tiny syscalls. Each one crosses the boundary, does a few bytes of work, and returns — the mode-switch overhead, multiplied millions of times, dominates the actual work. The fix is buffering: accumulate 64 KB in a user-space buffer and hand it to the kernel in one `write()`. The `stdio` library (`fwrite`, `printf`, etc.) does exactly this. The syscall work is the same; the per-call overhead is amortized across many bytes.

**Blocked-in-one-syscall end**: A program waiting on a slow network call, a disk read, a `sleep()`, or a lock is latency-bound. The syscall count is small; the problem is one call waiting on an external event. `strace` shows this clearly: one call with a long duration. The fix is not batching — it's faster hardware, asynchrony, timeouts, or reconsidering why you're blocking.

```mermaid
flowchart TD
    A[Program is slow — run strace -c] --> B{What does the summary show?}
    B -->|Very few syscalls,<br/>little kernel time| C[Pure-compute bound<br/>Fix: algorithm / SIMD,<br/>not syscalls]
    B -->|Huge call count,<br/>tiny work per call| D[Chatty I/O<br/>Fix: add buffering,<br/>batch writes]
    B -->|Few calls, one syscall<br/>dominates total time| E[Blocked / latency-bound<br/>Fix: timeouts, async,<br/>faster resource]
```

**The `strace -c` summary table sorts your program into one of three buckets, and each bucket has a completely different fix.**

### Why buffering matters (and how it connects to L5)

When you use a language's standard I/O library rather than calling the OS directly, you get a buffering layer that lives entirely in user space. Python's file objects, Java's `BufferedReader`, C's `stdio` — all maintain an in-memory buffer. When you call `print()` in Python, most of the time no syscall happens: the string goes into the buffer. Only when the buffer fills, or you call `flush()`, or the file is closed, does a real `write()` syscall reach the kernel.

This is one reason you sometimes see "missing output" when a process crashes — the buffer was never flushed. And it's why `strace -e write` on a buffered Python program shows far fewer write syscalls than the number of `print()` calls in your code.

The file descriptors from L5 are the inputs to all these I/O syscalls. The syscall boundary is where the fd — just a number in your process — gets handed to the kernel, which looks up what it actually refers to (disk file, socket, pipe) and dispatches accordingly. This indirection is what makes "everything is a file" work at the syscall level: `read(4, ...)` is the same instruction whether fd 4 is a disk file or a TCP socket.

### strace: the syscall telescope

`strace` works via a kernel feature called `ptrace`. When you run `strace ./myprogram`, the kernel stops your program and notifies `strace` before every syscall entry and after every return. `strace` reads the arguments, records the return value, prints a human-readable line, and lets the program resume.

Each line of `strace` output has a consistent structure:

```
syscall_name(arg1, arg2, ...) = return_value
```

For example:

```
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\0\0\0\0\0\0\0\0\0"..., 832) = 832
close(3)                                = 0
```

Line 1: the program opened `/etc/ld.so.cache` read-only with close-on-exec, and received fd 3 (success). Line 2: it read 832 bytes from fd 3 — the buffer contents shown as a partial dump — and got all 832 bytes it asked for. Line 3: it closed fd 3; return 0 means success.

When a syscall fails, the return value is `-1` and `strace` appends the errno name and description:

```
openat(AT_FDCWD, "/etc/myapp.conf", O_RDONLY) = -1 ENOENT (No such file or directory)
```

This single line tells you: the program tried to open `/etc/myapp.conf`, the file doesn't exist, and the call failed with `ENOENT`. Compare that to the debugging experience without `strace`: the program silently does nothing, or prints "configuration error" with no details.

**Useful strace flags you'll actually use:**

- `strace -e trace=openat,read,write,close` — show only the listed syscalls. Reduces noise.
- `strace -e trace=file` — show all file-related syscalls. Useful for debugging path problems.
- `strace -e trace=network` — show all networking syscalls.
- `strace -T` — append the time spent in each syscall. Invaluable for finding the one slow call.
- `strace -c` — print a summary table at the end: calls per syscall, total time, error count. Perfect for the "too many syscalls vs one slow syscall" classification.
- `strace -p PID` — attach to an already-running process.
- `strace -f` — follow forks. Without this, strace only traces the initial process.
- `strace -o outfile.txt` — write output to a file instead of stderr. Essential when output is large.
- `strace -tt` — prefix each line with an absolute timestamp. Useful when correlating with logs.

**On macOS:** The equivalent tool is `dtruss` (requires disabling SIP or using a VM) or `dtrace`. The output format is similar but not identical, and syscall names differ in places. On Solaris/illumos, `truss` is the analog. The concepts are identical; the exact names and numbers are platform-specific. This lesson focuses on Linux/strace; adapt as needed.

### Recognizing errno values

errno is the universal failure language of the POSIX syscall interface. Every failing syscall returns `-1` and deposits a specific error code in the thread-local `errno` variable. The C library, and every language runtime built on it, translates these codes into exceptions, error objects, or error strings.

The ones you must recognize on sight:

- **ENOENT** (No such file or directory) — the path, or some component of it, doesn't exist. Very common. Check the path, the working directory, and that the file was actually created before this code runs.
- **EACCES** (Permission denied) — the file exists but your process lacks permission. Check file permissions (`ls -la`), the user the process runs as, and whether a parent directory is missing execute permission.
- **EPERM** (Operation not permitted) — a system-level rather than filesystem-level permission failure: killing a process you don't own, setting a privileged socket option without root.
- **ENOENT vs EACCES confusion**: a wrong path gives ENOENT; an existing path you can't read gives EACCES. Commonly confused; `strace` disambiguates them instantly.
- **EAGAIN / EWOULDBLOCK** — the operation would block, but the fd was opened with `O_NONBLOCK`. Not a permanent error; it means "try again later." This is the engine of non-blocking I/O (L9).
- **EMFILE** (Too many open files) — the process hit its file descriptor limit (from L5: `ulimit -n`). Every `open()`, `socket()`, or `accept()` can fail with this. Fix: close fds you're done with, or raise the limit.
- **ENFILE** — similar, but a system-wide limit rather than per-process.
- **EPIPE** — you wrote to a pipe or socket whose reading end is closed. This also generates a SIGPIPE signal; unhandled, it kills your process silently.
- **ECONNREFUSED** — TCP connect failed because nothing is listening on that port.
- **ETIMEDOUT** — the operation timed out at the network layer.
- **EINTR** — the syscall was interrupted by a signal (L7). This is normal. Most code must retry syscalls that return EINTR; many libraries handle this transparently.

> **Common misconception:** every `-1` return means something is broken. Several errnos are *normal control flow*, not failures: `EAGAIN` means "not ready yet, retry later," and `EINTR` means "a signal arrived mid-call, retry." Treating either as fatal is a classic source of sporadic, unreproducible "bugs."

---

## The workflow (copy this)

This is a repeatable procedure for using `strace` to understand and diagnose any program.

**Step 1: Run strace with summary mode first.**

```bash
strace -c ./your-program [args]
```

This produces a table like:

```
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 62.14    0.001823          91        20           read
 18.33    0.000538          67         8         1 openat
 11.20    0.000329          54         6           mmap
  4.01    0.000118          39         3           write
  ...
```

Read the table: which syscall consumed the most time? How many calls? Any errors? This immediately tells you whether you're looking at a "many small calls" problem or a "one slow call" problem. A program making 20,000 `write` calls is in the first camp; a program making 5 `read` calls with 62% of time in `read` is in the second.

**Step 2: If you see errors, narrow to the failing calls.**

```bash
strace -e trace=openat,read,write,connect ./your-program 2>&1 | grep -E "= -1"
```

Every line with `= -1` is a failing syscall. Look at the errno name after the `-1`, then look left: what path or fd was it operating on? Now you have a specific failure to investigate.

**Step 3: If the program hangs or is slow, add timing.**

```bash
strace -T ./your-program 2>&1 | grep -E "<[0-9]+\.[0-9]+>"
```

The `-T` flag appends `<seconds>` to each line. Sort by that number to find the slowest calls. A blocking `read` on a socket waiting for data shows a time in the seconds range; a tight loop of tiny `write` calls shows hundreds of lines each taking microseconds — a different diagnosis.

**Step 4: If you need full detail, trace everything but limit noise.**

```bash
strace -f -tt -o trace.txt ./your-program
```

`-f` follows forks (essential for programs that spawn children). `-tt` adds absolute timestamps. `-o` writes to a file so you can analyze it. Then:

```bash
grep "ENOENT\|EACCES\|= -1" trace.txt | head -50
```

**Step 5: Attach to a running process.**

If the program is already running and behaving oddly:

```bash
strace -p $(pgrep your-program) -T -e trace=network,file
```

This attaches without restarting. Useful in staging environments where the bug only appears after warmup.

**Step 6: Write your narration.**

After collecting the trace, write a brief narration in prose. Something like: "The program starts, opens the dynamic linker cache and the shared libraries it needs, reads its config file from `/etc/myapp.conf` (succeeds), attempts to connect to port 5432 on localhost (fails with ECONNREFUSED — the database isn't running), then exits with code 1." This narration is the artifact.

---

## Produce the artifact

Copy this worksheet template. Fill it in for the `strace` run you do for practice (suggested: strace a small Python or shell script that opens a file, reads it, and exits; or strace `ls /tmp`).

```
=== STRACE READING WORKSHEET ===

Program: _________________________
Command: strace -c -f <program> [args]
Date/environment: _________________________

--- SUMMARY TABLE (from strace -c) ---

Top syscall by time: _________________________  (___% of time)
Total call count: _________________________
Calls with errors: _________________________

Classification:
  [ ] Too many syscalls (chatty, high call count for time)
  [ ] One slow syscall (call count low, one call dominates time)
  [ ] Both
  [ ] Neither (pure-compute, very few syscalls total)

--- FAILING CALLS (from grep "= -1") ---

Call 1:
  syscall name:   _________________________
  key argument:   _________________________  (path / fd / address)
  return value:   -1
  errno:          _________________________
  errno meaning:  _________________________
  interpretation: _________________________

Call 2 (if any):
  syscall name:   _________________________
  key argument:   _________________________
  return value:   -1
  errno:          _________________________
  errno meaning:  _________________________
  interpretation: _________________________

--- SLOW CALLS (from strace -T, calls > 1ms) ---

Call:             _________________________
  time in call:   _________________________
  why slow?       [ ] waiting on network  [ ] waiting on disk
                  [ ] waiting on lock     [ ] other: ___________

--- NARRATIVE ---

Write 3-5 sentences describing what the program did at the OS level,
in plain English. Cover: what it opened, what it read/wrote, any
failures, any notable waits, and how it exited.

___________________________________________________________
___________________________________________________________
___________________________________________________________
___________________________________________________________
___________________________________________________________

--- VERDICT ---

If there is a performance concern, the root cause is:
  [ ] Too many small I/O syscalls — fix: add buffering
  [ ] One slow blocking call — fix: async/timeout/faster resource
  [ ] No syscall problem — look elsewhere (CPU, algorithm)

If there is a failure, the specific failing syscall and errno is:
  _________________________  (errno: _________________________)
  Suggested fix: _________________________
```

---

## Pitfalls

**Pitfall 1: Stracing in production without understanding the overhead**

The tell: you attach `strace -p` to a production process to investigate a slowdown, and the slowdown gets dramatically worse — or the process dies.

Fix: `strace` uses `ptrace`, which stops the tracee at every syscall boundary and waits for `strace` to read the state. This can slow a syscall-heavy process by a factor of ten or more. Never attach `strace` to a latency-sensitive production service without understanding this cost. Prefer `strace -c` (summary mode) over full tracing when possible. For lightweight production tracing, use `perf` or eBPF-based tools (`bpftrace`), which have much lower overhead. `strace` is a development and staging tool first.

**Pitfall 2: Reading EAGAIN as a permanent error**

The tell: your non-blocking socket code logs "error: resource temporarily unavailable" and you think something is broken. In fact the program works fine — you're alarming on a normal condition.

Fix: `EAGAIN` (aka `EWOULDBLOCK`) does not mean the operation failed. It means "this fd is non-blocking and the operation would have blocked, so I'm returning immediately." The correct response is to wait (via `poll`/`epoll`) until the fd is ready and try again. Treating `EAGAIN` as fatal is a very common bug in non-blocking I/O code. L9 covers this in depth.

**Pitfall 3: Ignoring buffering and blaming the OS for syscall-bound slowness**

The tell: you profile a program writing logs and find it's slow. You blame "disk I/O." But `strace -c` shows 500,000 `write` calls, each writing 40 bytes. The disk isn't slow — you're making too many trips to the front desk.

Fix: Add a buffering layer. Use your language's buffered I/O APIs (`BufferedWriter` in Java, `bufio.Writer` in Go, `stdio` in C, Python's default file buffering). If you're writing a custom protocol, accumulate data and flush in larger chunks. A single 64 KB write is far cheaper than 1,638 writes of 40 bytes, even though the total bytes are the same.

**Pitfall 4: Assuming syscall names and numbers are identical across operating systems**

The tell: you read a Linux `strace` guide, then run on macOS or FreeBSD and can't find `epoll_wait` or `openat`. Or you hard-code a syscall number in assembly and it works on one kernel but not another.

Fix: Syscall numbers are not stable across operating systems, nor across architectures on the same OS (x86, ARM, and x86-64 all have different numbers). Names differ too: macOS uses `open` where modern Linux libc routes through `openat`; macOS's kqueue is the analog of Linux's epoll but an entirely different API. Never hard-code syscall numbers except in kernel-adjacent code. Use the C library wrappers, and expect `strace` output names to differ on non-Linux systems.

**Pitfall 5: Missing that one blocked read can masquerade as a hang**

The tell: your program stops responding entirely. You assume it's deadlocked or in an infinite loop. You check CPU usage and it's zero. You add debug prints but they don't appear.

Fix: A process blocked in a syscall (most commonly `read` on a socket or pipe, waiting for data that never arrives) uses zero CPU and makes no progress. It looks like a hang but it's a blocked I/O wait. `strace -p PID` shows exactly which syscall the process is stuck in — often `read(4, ...)` on a socket where the other side isn't sending, or where the connection silently dropped and the kernel doesn't yet know. Fixes: timeouts, `SO_KEEPALIVE`, better shutdown signaling, or non-blocking I/O with a timeout in the event loop.

**Pitfall 6: Over-relying on strace output and missing the library buffering layer**

The tell: you're debugging why your Python program seems to drop log lines, and you count `write` syscalls in `strace` output. You find far fewer `write` calls than `print()` calls in your code. You conclude the prints aren't running.

Fix: Python's file objects buffer by default. Most `print()` calls don't produce a `write` syscall — the string goes into Python's internal buffer, and the syscall happens only on flush. Syscall count and application-level call count don't correspond 1:1. If you need to see every logical write, use the application's own logging or `print(..., flush=True)`. `strace` shows OS-level calls, not language-level calls. Both views are useful; they answer different questions.

> **Common misconception:** "strace shows me what my program is doing." More precisely, it shows what your program asks the *kernel* to do. Everything that happens purely in user space — buffered writes that haven't flushed, in-memory computation, small `malloc`s served from the allocator's existing pool — is invisible to strace.

---

## Terms used

- **User space**: The memory and execution environment where your application code runs. Code here cannot directly access hardware or other processes' memory.
- **Kernel space**: The protected memory and execution environment where the OS kernel runs. All hardware access happens here.
- **Mode switch**: The CPU transition between user mode (ring 3) and kernel mode (ring 0), triggered by a syscall, interrupt, or exception. Significantly more expensive than a normal function call.
- **System call (syscall)**: A request from user-space code to the kernel to perform a privileged operation. The only legitimate way across the user/kernel boundary.
- **open / read / write / close**: The four core I/O syscalls. Open returns a file descriptor; read and write transfer bytes through it; close releases it.
- **mmap**: The syscall that maps a region of virtual address space, optionally backed by a file. Used for large memory allocations and loading shared libraries.
- **brk**: The syscall that adjusts the top of a process's heap segment. Used by `malloc` for small allocations.
- **fork**: Creates a new process as a copy of the current one, using copy-on-write memory.
- **execve**: Replaces the current process's image with a new program, keeping the PID.
- **wait**: A family of syscalls (waitpid, wait4) that let a parent process collect the exit status of a child.
- **socket / connect / accept**: The syscalls for creating network connections. Socket creates the endpoint; connect establishes it (client); accept waits for one (server).
- **errno**: A thread-local integer set by failing syscalls to indicate the specific reason for failure. C library functions expose this via the `errno` variable; other languages wrap it in exceptions.
- **ENOENT**: errno value meaning "no such file or directory." The requested path does not exist.
- **EACCES**: errno value meaning "permission denied." The file exists but your process lacks the required permission.
- **EAGAIN / EWOULDBLOCK**: errno value meaning "operation would block." Returned by non-blocking I/O operations when the fd isn't ready. Not a permanent error.
- **Buffering**: Accumulating data in a user-space buffer before making a syscall, to reduce the number of costly mode switches. Implemented by standard library I/O wrappers.
- **strace**: A Linux debugging tool that intercepts and displays all syscalls made by a process (and its children, with `-f`). Uses the `ptrace` kernel mechanism.
- **File descriptor**: A small non-negative integer that names an open file, socket, pipe, or other I/O resource within a process. The input to every I/O syscall.
- **Partial read / partial write**: When a read or write syscall transfers fewer bytes than requested. Normal behavior; correct code loops until the full count is transferred or end-of-file is reached.
- **Blocking I/O**: I/O operations that suspend the calling thread until the operation completes.
- **Non-blocking I/O**: I/O operations that return immediately with `EAGAIN` if they would block, allowing the caller to do other work and retry.
- **EMFILE**: errno value meaning "too many open files." The process has reached its per-process file descriptor limit.
- **ptrace**: The Linux kernel mechanism that allows one process to observe and control another. The foundation of `strace`, `gdb`, and other debuggers.

---

## Check yourself

1. Why can't a user-space program simply call a kernel function directly, and what mechanism does it use instead?
2. A syscall costs hundreds of nanoseconds while a function call costs a few. Name the specific things that make the syscall path more expensive, and name the standard technique that amortizes this cost for I/O.
3. In `strace` output you see `openat(AT_FDCWD, "/etc/app.conf", O_RDONLY) = -1 EACCES`. What exactly is true about `/etc/app.conf`, and how does this differ from `= -1 ENOENT`?
4. A colleague's service is "hung": zero CPU, no output, no crash. What one `strace` command would you run, and what would you expect to see if it's a blocked I/O wait rather than a deadlock or infinite loop?
5. `strace -c` on a slow log-writing program shows 500,000 `write` calls of ~40 bytes each. Classify the problem on the cost spectrum and state the fix.

<details><summary>Answers</summary>

1. The CPU's hardware privilege levels (ring 3 vs ring 0) forbid user code from executing privileged instructions or touching kernel memory — enforced by the hardware itself. Instead the program executes the `syscall` instruction, which performs a controlled trap to a fixed kernel entry point; the kernel validates the request, does the work, and returns via `sysret`.
2. The privilege-mode switch, saving/restoring user registers, dispatching through the syscall table, argument validation, potential TLB effects, and the chance the scheduler runs another process before returning. The amortization technique is user-space buffering: accumulate data (e.g., 64 KB) and make one big `write` instead of many tiny ones.
3. EACCES means the file (and the path to it) exists but the process lacks permission to open it read-only — check file/directory permissions and the process's user. ENOENT would mean the path (or a component of it) does not exist at all.
4. `strace -p PID` (optionally with `-T`). If it's a blocked I/O wait you'd see the process sitting inside a single syscall — typically `read(fd, ...)` on a socket or pipe — with no new lines appearing. A deadlock on a userspace lock would typically show it stuck in `futex`; an infinite CPU loop would show high CPU and few or no syscalls.
5. Chatty I/O — "too many small syscalls." The per-call mode-switch overhead dominates. Fix: add a buffering layer (language buffered I/O or manual accumulation) so the same bytes flow through far fewer `write` calls.

</details>

---

## Going deeper

**Read:**
- The `man 2` page for any syscall covers exact argument semantics, all possible errno values, and edge cases. `man 2 open`, `man 2 read`, `man 2 mmap` — these are short, precise, and worth reading in full once.
- The `strace` man page (`man 1 strace`) documents every flag. The `-e trace=` filter expressions are especially useful in production-adjacent debugging.
- For the cost model of syscalls in more depth: search for articles on "vDSO" (virtual dynamic shared object) — Linux's mechanism for making certain very-frequent "syscalls" (like `gettimeofday`) so cheap they don't actually cross the boundary at all, by mapping kernel-maintained data into user space.

**Practice:**
- strace `ls /tmp` and read every line of output. Identify the dynamic linker startup sequence (the `openat` calls loading `.so` files before main() runs), the directory read, and the cleanup.
- Write a Python script that opens a file, reads it line by line, and closes it. strace it. Compare the number of Python-level reads to the number of `read` syscalls. Explain the difference.
- Write a version of the same script that calls `open()` with buffering disabled (`open(path, 'rb', buffering=0)` in Python) and strace it again. Now the syscall count matches the read count.
- Time the two versions on a large file. Observe the performance difference and connect it to what strace shows.
- Use `strace -c` on a failing program (try running a program that references a config file that doesn't exist). Identify the `ENOENT` in the summary table's error column.

**Bridge to Rung 7 — Signals and the Process Lifecycle:**

In this lesson, `fork`, `execve`, and `wait` appeared in the syscall taxonomy. You now know these are the kernel-level primitives behind all process creation and reaping. Rung 7 picks up exactly where that left off: what happens between `fork` and the final `wait`? How does a parent learn that a child exited? The answer is `SIGCHLD` — a signal. Signals are asynchronous interrupts that can arrive at any moment, including while a syscall is running (causing `EINTR`, which you saw briefly here). Rung 7 explains the full process lifecycle — birth, running, stopped, zombie, reaped — and the signal model that governs asynchronous communication between the kernel, processes, and their parents. If you've ever wondered why a container's PID 1 has special responsibilities around signal handling and zombie reaping, that answer lives entirely in Rung 7.

---

## TL;DR

- Your code runs in ring 3; the kernel runs in ring 0. Hardware — not convention — blocks user code from privileged operations. The syscall is the only door through.
- A syscall is a controlled hardware trap (`syscall` → kernel table dispatch → `sysret`), costing hundreds of ns to µs versus a few ns for a function call.
- Learn syscalls by family: I/O (`open`/`read`/`write`/`close`), memory (`mmap`/`brk`/`mprotect`), process (`fork`/`execve`/`wait`/`clone`), network (`socket`/`connect`/`accept`), plus `ioctl`, `fcntl`, `poll`, `futex`.
- Programs live on a cost spectrum: pure-compute (few syscalls — fix the algorithm), chatty I/O (millions of tiny calls — fix with buffering), latency-bound (one slow blocking call — fix with timeouts/async).
- Standard libraries buffer in user space: many `print()`s can equal one `write()` syscall. Crashed-before-flush explains "missing output."
- `strace` (via `ptrace`) prints every syscall: name, args, return value, and errno on failure. Start with `strace -c` (summary), then `-T` for timing, `-e trace=` to filter, `-f` for children, `-p` to attach.
- Know your errnos on sight: ENOENT (path missing), EACCES (permission), EAGAIN (would block — retry, not an error), EMFILE (fd limit), EPIPE (reader gone), ECONNREFUSED, EINTR (signal — retry).
- Zero-CPU "hangs" are usually one blocked syscall — `strace -p PID` shows exactly which.
- strace is heavyweight (10x+ slowdown possible); in production prefer `perf` or eBPF tools.
- The deliverable: an strace run, a prose narration of the program's OS-level story, the failing syscall + errno, and a verdict — too many syscalls, or one slow one.
