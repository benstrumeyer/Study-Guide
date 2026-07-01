# Syscalls — The Only Door Between Your Code and the Kernel

> **Every privileged action your program takes is a request, not a command**: your code never directly touches hardware — it knocks on the kernel's door via a syscall, waits for staff to handle it, and gets back a result.

**Tier:** Intermediate  ·  **Lesson handle:** An `strace` run on a small program with a written narration of its OS-level behavior, identification of a failing syscall by its errno, and a verdict on whether any slowness is "too many syscalls" or "one slow syscall."

---

## Intuition

Imagine you're a guest at a large hotel. Your room is comfortable, private, and self-contained. You have everything you need for ordinary life — a bed, a desk, a minibar. But there are things you cannot do yourself: you can't walk into the kitchen and cook, you can't open the safe behind the front desk, you can't rewire the building's electrical panel, and you absolutely cannot wander into other guests' rooms.

When you need something outside your room, you pick up the phone and call the front desk. A staff member handles your request — they enter the kitchen, access the safe, do whatever privileged work is needed — and then they call you back with the result. You never see the kitchen. You never touch the wiring. You just make requests and receive answers.

Your code is the hotel guest. The kernel is the hotel staff. Your process's private address space is your room. The CPU, the disk, the network card, the filesystem — those are the kitchen, the wiring, the safe. The syscall is the phone call to the front desk.

This is not an accidental design. It is the foundation of the entire security and stability model. If any program could directly command the disk controller, one buggy program could corrupt every file on the machine. If any program could directly read physical memory, one process could steal another's secrets. The user/kernel boundary exists specifically so that the kernel can enforce policy: check permissions, validate sizes, prevent one process from starving another, kill runaway programs, and ensure that every piece of hardware access goes through code that knows what it's doing.

You already use syscalls thousands of times per second without thinking about it. Every time your program opens a file, writes to stdout, allocates a large chunk of memory, creates a socket, or spawns a child process — that's a syscall. The entire rich illusion of "programming against the OS" is, at its physical root, a stream of these requests.

`strace` is the tool that makes this stream visible. It sits between your program and the kernel, intercepts every syscall, and prints it out in a readable form. Once you can read `strace` output, a program that was a black box becomes a narrated story: here it opened a file, here it failed to find a config, here it blocked waiting for network data, here it looped sending tiny writes when it could have sent one big one. That story is the lesson.

---

## What's actually happening

### User mode and kernel mode

Modern CPUs have hardware-enforced privilege levels. On x86 hardware, these are called "rings" — ring 0 is the most privileged (the kernel runs here), and ring 3 is the least privileged (your code runs here). The hardware itself enforces what's allowed at each level. Code running in ring 3 simply cannot execute certain instructions. It cannot write to certain control registers. If it tries, the CPU raises a fault, the kernel gets control, and your process typically gets killed with a segfault.

This isn't a software convention that programs can bypass with a clever hack. It is enforced by transistors. The CPU checks the privilege level before executing sensitive instructions, every time, with no way around it.

When your program wants the kernel to do something privileged, it doesn't call a function the way it would call `printf`. Instead, it executes a special CPU instruction — on Linux/x86-64 this is the `syscall` instruction; on older x86 systems it was `int 0x80`. This instruction is designed to transition the CPU from user mode to kernel mode in a controlled way. The CPU saves the current execution state (registers, instruction pointer), switches to the kernel stack, and jumps to a fixed entry point inside the kernel called the syscall handler. The kernel reads a number from a register (the syscall number), looks it up in a table, dispatches to the right kernel function, does the work, puts the return value back in a register, and then executes the `sysret` instruction to hand control back to your code in user mode.

From your program's perspective, the call to (say) `write()` in libc looks like a normal function call. But inside that libc function is the `syscall` instruction that crosses the boundary. The libc wrapper handles the mundane work of loading arguments into the right registers and translating a negative return value into errno. You see a function call; underneath is a controlled hardware trap.

### The controlled transition in detail

When the `syscall` instruction fires:

1. The CPU atomically switches privilege level from ring 3 to ring 0, jumps to the kernel's registered entry point, and starts running kernel code.
2. The kernel saves user registers so it can restore them later — your program's execution state is preserved on the kernel stack.
3. The kernel reads the syscall number (in `rax` on x86-64) and dispatches to the right handler function.
4. The kernel does the privileged work: validates the arguments (is this file descriptor valid? does this process have permission?), performs the operation, and prepares a result.
5. The kernel places the return value in `rax`. If it's negative, the C library will translate the absolute value to `errno`.
6. The `sysret` instruction fires, switching back to ring 3, restoring the user registers, and resuming your program right after the `syscall` instruction.

The whole trip is fast by human standards but expensive by CPU standards. A simple function call takes a few nanoseconds. A syscall takes hundreds of nanoseconds to a few microseconds — because of the mode switch, the register save/restore, potential TLB flushes, and the possibility that the kernel scheduler decides to run a different process before returning to yours. This cost is the core reason that buffering matters, and we'll come back to it shortly.

### Canonical syscalls grouped by job

It helps to think of syscalls in functional families rather than trying to memorize a flat list of hundreds. Here are the groups you'll encounter most often as a developer.

**I/O family — L5's file descriptors in action**

Every syscall in this family operates on a file descriptor, which is why L5 was a prerequisite. The fd is just a small integer, but it names everything: a real file, a socket, a pipe, a terminal, a device.

- `open(path, flags, mode)` — opens or creates a file and returns a new fd. The flags control read/write/create/truncate behavior; the mode sets permissions if a new file is created. Returns `-1` and sets errno on failure.
- `read(fd, buf, count)` — reads up to `count` bytes from `fd` into `buf`. Returns the number of bytes actually read, which can be less than `count` (a partial read — always handle this). Returns `0` at end-of-file.
- `write(fd, buf, count)` — writes up to `count` bytes from `buf` to `fd`. Returns the number of bytes written, which can also be less than `count` (a partial write — always handle this). A return of `-1` with `EPIPE` means the other end of a pipe or socket is closed.
- `close(fd)` — releases the fd and flushes any kernel buffers. Failing to call this leaks the fd until the process exits — the `EMFILE` / "too many open files" error from L5.
- `lseek(fd, offset, whence)` — moves the file offset for the next read or write.
- `stat(path, statbuf)` / `fstat(fd, statbuf)` — retrieves file metadata: size, permissions, modification time.

**Memory family — connecting to L3 and L4**

- `mmap(addr, length, prot, flags, fd, offset)` — maps a region of virtual address space. It can back that region with a file (file-backed mapping: reads from the region page-fault in file data), with nothing (anonymous mapping: this is how `malloc` gets large chunks from the OS), or with a special device. This is the syscall behind every large heap allocation and behind dynamic linking — the linker uses `mmap` to load shared libraries.
- `munmap(addr, length)` — releases a mapping.
- `brk(addr)` / `sbrk(increment)` — adjusts the top of the heap segment. Historically used directly by `malloc`; modern allocators prefer `mmap` for most allocations. You rarely call `brk` yourself, but you'll see it in `strace` output from simple programs.
- `mprotect(addr, length, prot)` — changes the protection flags on a mapped region (read/write/execute). The mechanism by which copy-on-write pages get turned writable, and how stack guard pages get set to no-access.

**Process family — forward reference to L7**

These will get their full treatment in L7 (Signals and the Process Lifecycle), but they appear in `strace` output constantly, so name them now.

- `fork()` — creates an exact copy of the calling process. The child is nearly identical to the parent (same memory, same open fds, same signal state) but gets a new PID and gets a return value of 0, while the parent gets the child's PID. Under the hood the kernel uses copy-on-write so that forking a large process is cheap until either side actually modifies memory.
- `execve(path, argv, envp)` — replaces the current process image with a new program. The process keeps its PID and open file descriptors (unless the fd was opened with `O_CLOEXEC`) but gets an entirely new address space loaded from the specified binary. `fork` + `execve` is how a shell spawns a command.
- `wait4(pid, status, options, rusage)` / `waitpid(pid, status, options)` — a parent waits for a child to change state (exit, stop, resume). This is the mechanism that reaps zombies and collects exit codes.
- `clone(flags, ...)` — the more general version that Linux threads use. `pthread_create` ultimately calls `clone` with flags that say "share this address space and fd table." Threads are processes with shared memory, at the kernel level.
- `exit_group(status)` — terminates the entire thread group (the normal way a process exits). `exit()` in C calls this.
- `getpid()` / `getppid()` — return the process ID and parent process ID.

**Networking family — forward reference to L8**

- `socket(domain, type, protocol)` — creates a socket and returns an fd. The domain is AF_INET (IPv4), AF_INET6 (IPv6), or AF_UNIX (local socket). The type is SOCK_STREAM (TCP-like) or SOCK_DGRAM (UDP-like). Returns an fd.
- `connect(sockfd, addr, addrlen)` — initiates a connection on a socket. For TCP, this triggers the three-way handshake.
- `bind(sockfd, addr, addrlen)` — assigns an address to a socket (used by servers to claim a port).
- `listen(sockfd, backlog)` — marks the socket as passive (accepting connections), with a queue size.
- `accept(sockfd, addr, addrlen)` — blocks until a client connects, then returns a new fd for that connection.
- `send` / `recv` / `sendto` / `recvfrom` — send and receive data on sockets. These are essentially `write` and `read` for sockets with extra addressing options.
- `setsockopt` / `getsockopt` — configure socket behavior (timeouts, buffer sizes, `SO_REUSEADDR`, etc.).

**Other useful ones you'll see in strace**

- `ioctl(fd, request, ...)` — a catch-all for device-specific control that doesn't fit a clean read/write model. Terminal control, disk geometry, network interface configuration.
- `fcntl(fd, cmd, ...)` — file control: get/set fd flags (like `O_NONBLOCK`), duplicate an fd, set advisory locks.
- `poll(fds, nfds, timeout)` / `select(nfds, readfds, writefds, ...)` — wait for one or more fds to become ready. The precursor to the `epoll`/`kqueue` story in L9.
- `futex(addr, op, ...)` — the fast userspace mutex, the building block of all threading primitives. Rarely called directly but constantly present in `strace` output from multithreaded programs.

### The cost spectrum: from pure-compute to syscall-bound to latency-bound

Not all programs use syscalls the same way. Thinking about this as a spectrum helps you diagnose what's actually limiting your program.

**Pure-compute end**: A tight numerical computation (matrix multiplication, sorting a large array already in memory) does almost no syscalls. It reads input once, computes for a while, writes output once. If this program is slow, the answer is almost never "reduce syscalls" — you need better algorithms or SIMD vectorization. `strace` will show a few syscalls at startup and shutdown and then silence.

**Chatty I/O middle**: A program that writes one byte at a time to a file, or reads one line at a time from a socket with no buffering, can make millions of tiny syscalls per second. Each syscall crosses the boundary, the kernel validates the call, does a few bytes of work, and returns. The overhead of the mode switch, multiplied millions of times, dominates the actual work. This is the buffering story: instead of writing one byte per `write()` call, accumulate 64 KB in a user-space buffer and make a single `write()` that hands the whole buffer to the kernel. The `stdio` library (`fwrite`, `printf`, etc.) does exactly this — it buffers in user space and only calls the underlying `write` syscall when the buffer is full or explicitly flushed. The syscall work is the same; the per-call overhead is amortized across many bytes.

**Blocked-in-one-syscall end**: A program waiting on a slow network call, a disk read on a spinning disk, a `sleep()`, or a lock — this program is latency-bound. The number of syscalls is small; the problem is that one syscall is taking a long time because it's waiting for an external event. `strace` shows this clearly: the call appears with a long duration, and the program is stuck inside it. The fix here is not batching — it's either faster hardware, better algorithms, asynchrony, or reconsidering why you're blocking.

Recognizing where on this spectrum your program lives is one of the core diagnostic skills this lesson is building.

### Why buffering matters (and how it connects to L5)

When you use a language's standard I/O library rather than calling the OS directly, you're using a layer of buffering that exists entirely in user space. Python's file objects, Java's `BufferedReader`, C's `stdio` — all of them maintain an in-memory buffer. When you call `print()` in Python, most of the time no syscall happens: the string goes into the buffer. Only when the buffer fills, or when you call `flush()`, or when the file is closed, does a real `write()` syscall go to the kernel.

This is one reason you sometimes see "missing output" when a process crashes — the buffer was never flushed. And it's why `strace -e write` on a buffered Python program shows far fewer write syscalls than the number of `print()` calls your code made.

The file descriptors from L5 are the inputs to all these I/O syscalls. The syscall boundary is where the fd — just a number in your process — gets handed to the kernel, and the kernel looks up what that fd actually refers to (a file on disk, a socket, a pipe) and dispatches accordingly. The indirection of the fd table is what makes "everything is a file" work at the syscall level: `read(4, ...)` is the same instruction whether fd 4 is a disk file or a TCP socket.

### strace: the syscall telescope

`strace` works by using a kernel feature called `ptrace`. When you run `strace ./myprogram`, the kernel arranges to stop your program and notify `strace` before every syscall entry and after every syscall return. `strace` reads the syscall arguments, records the return value, and prints a human-readable line. Then it lets the program resume.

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

The first line: the program opened `/etc/ld.so.cache` with read-only and close-on-exec flags, and received fd 3 back (success).
The second line: it read 832 bytes from fd 3 into a buffer. The buffer contents are shown as a partial hex/ASCII dump. It got all 832 bytes it asked for.
The third line: it closed fd 3. Return value 0 means success.

When a syscall fails, the return value is `-1` and `strace` appends the errno name and its text description:

```
openat(AT_FDCWD, "/etc/myapp.conf", O_RDONLY) = -1 ENOENT (No such file or directory)
```

This single line tells you: the program tried to open `/etc/myapp.conf`, the file doesn't exist, and the call failed with `ENOENT`. Compare that to the debugging experience without `strace`: the program silently does nothing, or prints "configuration error" with no details.

**Useful strace flags you'll actually use:**

- `strace -e trace=openat,read,write,close` — show only the listed syscalls. Reduces noise.
- `strace -e trace=file` — show all file-related syscalls. Useful for debugging path problems.
- `strace -e trace=network` — show all networking syscalls.
- `strace -T` — append the time spent in each syscall (wall time inside the kernel). This is invaluable for finding the one slow call.
- `strace -c` — instead of showing each call, print a summary table at the end: number of calls per syscall, total time, error count. Perfect for the "too many syscalls vs one slow syscall" classification.
- `strace -p PID` — attach to an already-running process. You don't have to start the process through strace.
- `strace -f` — follow forks. Without this, strace only traces the initial process. With it, it follows every `fork` and `clone`.
- `strace -o outfile.txt` — write output to a file instead of stderr. Essential when the output is large.
- `strace -tt` — prefix each line with an absolute timestamp. Useful when correlating with logs.

**On macOS:** The equivalent tool is `dtruss` (requires disabling SIP or using a VM) or `dtrace`. The output format is similar but not identical. Syscall names differ in places (macOS has `open_nocancel`, different socket call names, etc.). The concepts are identical; the exact names and numbers are platform-specific. On Solaris/illumos, `truss` is the analog. This lesson focuses on Linux/strace; adapt as needed.

### Recognizing errno values

errno is the universal failure language of the POSIX syscall interface. Every failing syscall returns `-1` and deposits a specific error code in the thread-local `errno` variable. The C library, and every language runtime built on top of it, translates these codes into exceptions, error objects, or error strings.

The ones you must recognize on sight:

- **ENOENT** (No such file or directory) — the path you gave doesn't exist, or some component of the path doesn't exist. Very common. Check the path, check working directory, check that the file was actually created before this code runs.
- **EACCES** (Permission denied) — the file exists but your process doesn't have the required permission. Check file permissions (`ls -la`), check whether the process is running as the right user, check whether a parent directory is missing execute permission.
- **EPERM** (Operation not permitted) — a slightly different permission failure, typically at the system level rather than filesystem level: trying to kill a process you don't own, trying to set a privileged socket option without root.
- **ENOENT vs EACCES confusion**: if you type a path wrong, you get ENOENT. If the path exists but you can't read it, you get EACCES. These are commonly confused. `strace` disambiguates them instantly.
- **EAGAIN / EWOULDBLOCK** — the operation would block, but the file descriptor was opened with `O_NONBLOCK`. This is not an error in the permanent sense; it means "try again later." This is the engine of non-blocking I/O (L9). If you see EAGAIN and don't understand non-blocking I/O yet, it will look like a mystifying sporadic failure.
- **EMFILE** (Too many open files) — the process has hit its file descriptor limit (from L5: `ulimit -n`). Every `open()`, `socket()`, or `accept()` can fail with this. The fix is closing fds you're done with, or raising the limit.
- **ENFILE** — similar, but a system-wide limit rather than per-process.
- **EPIPE** — you tried to write to a pipe or socket whose reading end is closed. This also generates a SIGPIPE signal; if you don't handle the signal, your process dies silently.
- **ECONNREFUSED** — TCP connect failed because nothing is listening on that port.
- **ETIMEDOUT** — the operation timed out at the network layer.
- **EINTR** — the syscall was interrupted by a signal (L7). This is normal. Most code must retry syscalls that return EINTR; many libraries handle this transparently.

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

Every line with `= -1` is a failing syscall. Look at the errno name immediately after the `-1`. Then look left: what path was it trying to open? What fd was it trying to read? Now you have a specific failure to investigate.

**Step 3: If the program hangs or is slow, add timing.**

```bash
strace -T ./your-program 2>&1 | grep -E "<[0-9]+\.[0-9]+>"
```

The `-T` flag appends `<seconds>` to each line. Sort by that number and you find the slowest calls. A blocking `read` on a socket that's waiting for data will show a time in the seconds range. A tight loop of tiny `write` calls will show hundreds of lines each taking microseconds — a different diagnosis.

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

Fix: `strace` uses `ptrace`, which stops the tracee at every syscall boundary and waits for `strace` to read the state. This can slow a syscall-heavy process by a factor of ten or more. Never attach `strace` to a latency-sensitive production service without understanding this cost. Use `strace -c` (summary mode) rather than full tracing when possible — it reduces per-call overhead slightly. For lightweight production tracing, look at `perf` or `eBPF`-based tools (`bpftrace`) which have much lower overhead. `strace` is a development and staging tool first.

**Pitfall 2: Reading EAGAIN as a permanent error**

The tell: your non-blocking socket code logs "error: resource temporarily unavailable" and you think something is broken. In fact the program works fine, but you're alarming on a normal condition.

Fix: `EAGAIN` (also known as `EWOULDBLOCK`) does not mean the operation failed. It means "this fd is non-blocking and the operation would have blocked, so I'm returning immediately instead." The correct response is to wait (via `poll`/`epoll`) until the fd is ready and try again. Treating `EAGAIN` as a fatal error is a very common bug in non-blocking I/O code. L9 covers this in depth.

**Pitfall 3: Ignoring buffering and blaming the OS for syscall-bound slowness**

The tell: you profile a program writing logs and find it's slow. You blame "disk I/O." But `strace -c` shows 500,000 `write` calls, each writing 40 bytes. The disk isn't slow — you're making too many trips to the front desk.

Fix: Add a buffering layer. Use your language's buffered I/O APIs (`BufferedWriter` in Java, `bufio.Writer` in Go, `stdio` in C, Python's default file buffering). If you're writing a custom protocol, accumulate data and flush in larger chunks. As a rule of thumb, a single write of 64 KB is far cheaper than 1,638 writes of 40 bytes, even though the total bytes are the same.

**Pitfall 4: Assuming syscall names and numbers are identical across operating systems**

The tell: you read a Linux `strace` guide, then run on macOS or FreeBSD and can't find `epoll_wait` or `openat`. Or you hard-code a syscall number in assembly and it works on one kernel version but not another.

Fix: Syscall numbers are not stable across operating systems, and not even across kernel architectures on the same OS (x86 vs ARM vs x86-64 all have different numbers). Syscall names differ too: macOS has `open` where Linux shifted to `openat`; macOS's kqueue is the analog of Linux's epoll but entirely different API. Never hard-code syscall numbers except in kernel-adjacent code. Use the C library wrappers. When learning, expect the `strace` output format and names to differ on non-Linux systems.

**Pitfall 5: Missing that one blocked read can masquerade as a hang**

The tell: your program stops responding entirely. You assume it's deadlocked or in an infinite loop. You check CPU usage and it's zero. You add debug prints but they don't appear. 

Fix: A process blocked in a syscall (most commonly `read` on a socket or pipe, waiting for data that never arrives) uses zero CPU and makes no progress. It looks like a hang but it's not a deadlock — it's a blocked I/O wait. `strace -p PID` will show you exactly which syscall the process is stuck in. Often it's `read(4, ...)` on a socket where the other side is alive but not sending data, or where the connection silently dropped and the kernel doesn't yet know. The fix depends on the situation: timeouts, `SO_KEEPALIVE`, better shutdown signaling, or switching to non-blocking I/O with a timeout in the event loop.

**Pitfall 6: Over-relying on strace output and missing the library buffering layer**

The tell: you're debugging why your Python program seems to drop log lines, and you count `write` syscalls in `strace` output. You find far fewer `write` calls than `print()` calls in your code. You conclude the prints aren't running.

Fix: Python's file objects buffer by default. Most `print()` calls don't produce a `write` syscall — they go into Python's internal buffer. The syscall happens only when the buffer flushes. This means the syscall count and the application-level call count don't correspond 1:1. If you need to see every logical write, look at the application's own logging or use `print(..., flush=True)`. `strace` shows OS-level calls, not language-level calls. Both views are useful, but they answer different questions.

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

In this lesson, `fork`, `execve`, and `wait` appeared in the syscall taxonomy. You now know that these are the kernel-level primitives behind all process creation and reaping. Rung 7 picks up exactly where that left off: what happens between `fork` and the final `wait`? How does a parent learn that a child exited? The answer is `SIGCHLD` — a signal. And signals are asynchronous interrupts that can arrive at any moment, including while a syscall is running (causing `EINTR`, which you saw briefly here). Rung 7 explains the full process lifecycle — birth, running, stopped, zombie, reaped — and the signal model that governs asynchronous communication between the kernel, processes, and their parents. If you've ever wondered why a container's PID 1 has special responsibilities around signal handling and zombie reaping, that answer lives entirely in Rung 7.
