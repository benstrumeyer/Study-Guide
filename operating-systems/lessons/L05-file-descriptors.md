# L05 — File Descriptors and the "Everything Is a File" Model

> **The coat-check ticket**: when your program opens any resource — a file on disk, a network socket, a pipe to another process, a terminal — the kernel hands back a tiny integer. That integer is all you ever need. The resource itself lives in the kernel; you just wave the number.

**Tier:** Intermediate  ·  **Lesson handle:** An inspection of a running process's open descriptors (via `lsof` or `/proc/<pid>/fd`) identifying the standard streams, a demonstrated redirection, and a written account of how an fd leak causes `EMFILE`.

---

## Intuition

Picture a busy coat check at a concert venue. You walk in wearing a heavy coat. You hand it to the attendant. She hangs it on a hook, slides a small cardboard tag into your hand, and says "that's ticket 7." She doesn't give you the coat back. She doesn't give you a map to the hook. She gives you a number.

For the rest of the night, that number *is* your coat, as far as you are concerned. If you want your coat back, you present ticket 7. If you want to lend your coat to a friend, you give them ticket 7. If you forget to reclaim your coat at the end of the night, the ticket just goes unclaimed — the coat stays hanging on its hook forever, occupying space the venue can never reclaim.

Every time your program opens a resource — whether that resource is a file on disk, a TCP connection to a remote server, an anonymous pipe connecting to a child process, or the raw bytes of a terminal — the kernel runs the same coat-check operation. It puts the resource somewhere inside kernel memory, and it hands your process back a small non-negative integer. That integer is a **file descriptor**, or fd for short.

The coat-check analogy captures several things that are easy to get wrong in the abstract:

- **You never touch the resource directly.** All reads, writes, seeks, and closes go through the number. The kernel mediates everything.
- **The number is local to you.** Ticket 7 at your venue is not the same coat as ticket 7 at the venue down the street. File descriptor 7 in your process is not the same resource as file descriptor 7 in another process. Each process has its own coat check.
- **Forgetting to claim your coat causes a slow-burning problem.** The kernel can only hold a finite number of open resources per process. If you keep opening files and sockets without closing them, you will eventually exhaust your allocation. The kernel will refuse to open anything new. Your program will start failing with a cryptic error — "too many open files" — and you will spend hours wondering why a simple file open is failing when your disk is clearly not full.

The second great insight of file descriptors is **uniformity**. The same three operations — `read`, `write`, `close` — work on every kind of fd. You don't need to know whether fd 4 is a log file or a network connection or the read end of a pipe. You call `read(4, buf, size)` and the kernel routes it appropriately. This uniformity is what Unix people mean when they say "everything is a file." It is not a mystical claim about the nature of files. It is a pragmatic claim about the interface: one handle type, one set of operations, maximum composability.

---

## What's actually happening

### The per-process fd table

Every process in a Unix-family operating system carries a data structure called the **file descriptor table**. You can think of it as an array. The index is the fd number. Each slot holds a pointer (in the kernel's sense) to an **open-file description** — a separate kernel structure that records the resource itself, the current file offset, and the access flags the file was opened with (read-only, write-only, read-write, append, etc.).

This two-level design is intentional and matters in practice:

```
Process A fd table          Open-file descriptions (kernel)
┌─────────────┐             ┌──────────────────────────────────┐
│ fd 0  ──────┼────────────>│ offset=0, flags=O_RDONLY, vnode→/dev/tty
│ fd 1  ──────┼────────────>│ offset=0, flags=O_WRONLY, vnode→/dev/tty
│ fd 2  ──────┼────────────>│ offset=0, flags=O_WRONLY, vnode→/dev/tty
│ fd 3  ──────┼────────────>│ offset=0, flags=O_RDONLY, vnode→/home/user/data.csv
│ fd 4  (empty)│
└─────────────┘
```

Two different fds — even in two different processes — can point to the *same* open-file description. This happens after `fork()` (where the child inherits the parent's fd table, both pointing to the same descriptions), and after `dup()`/`dup2()` (where you explicitly clone a slot within one process). When two fds share an open-file description, they share the file offset: reading from one advances the position that the other sees. This matters for pipes and for understanding how `2>&1` actually works.

The fd is an index, never the resource. The resource lives in the kernel. This distinction becomes important the moment you start thinking about passing fds between processes or cloning them via `dup2`.

### Standard streams 0, 1, and 2

By convention so universal that it functions as law, every process starts life with three fds already open:

- **fd 0** — standard input (stdin): the source from which the process reads user input or piped data.
- **fd 1** — standard output (stdout): the destination for normal output.
- **fd 2** — standard error (stderr): the destination for diagnostic messages and error text.

These conventions were established early in Unix history, and every library function that writes to "stdout" (like C's `printf`, Python's `print`, or Rust's `println!`) is ultimately writing to fd 1. Every function that writes to "stderr" is writing to fd 2. The names are labels for the convention; the kernel only knows 0, 1, and 2.

When you run a process interactively in a terminal, all three are connected to the terminal device by default. The terminal is the coat-check for all three tickets simultaneously. When you log into a remote server via SSH, those three fds connect to the SSH channel, which ultimately reaches your local terminal. When a daemon starts at boot, it typically points all three at `/dev/null` so that spurious reads and writes don't block.

A critical asymmetry between fd 1 and fd 2 is **buffering**, and it trips up almost every developer at some point. The C standard I/O library (and languages that wrap it) buffers stdout when it is connected to a pipe or a file, collecting writes into an in-memory buffer and flushing only when the buffer fills or when explicitly asked. Stderr, by contrast, is typically unbuffered — each write goes immediately to the kernel. The consequence: if a program crashes after writing to stdout but before the buffer flushes, you will never see that output. The error message on stderr will appear, but the last chunk of stdout will be silent. This is not a kernel behavior; it is a library-level choice. But it is nearly universal and worth understanding cold.

### Redirection and piping as fd rewiring

When you type `myprogram > output.txt` in a shell, you are not asking the shell to intercept myprogram's writes after they happen. You are asking the shell to rewire fd 1 *before* the program ever runs. The sequence is:

1. The shell calls `fork()` to create a child process.
2. In the child, the shell opens `output.txt` for writing, receiving some fd — say fd 5.
3. The shell calls `dup2(5, 1)`, which copies the open-file description from fd 5 into slot 1, replacing the terminal that was there. Fd 1 now points at the file.
4. The shell closes fd 5 (it was just a temporary handle).
5. The shell calls `execve()` to replace the child process image with `myprogram`.
6. `myprogram` starts up. It sees fd 1 as usual. It has no idea fd 1 is a file rather than a terminal. It writes normally.

Redirection is purely an fd-table manipulation before `exec`. The program being run does not need to know about it and cannot distinguish the cases through the fd interface alone.

The same mechanics govern every shell redirect:

- `< input.txt` — open `input.txt` and `dup2` it into fd 0.
- `2> errors.txt` — open the file and `dup2` it into fd 2.
- `2>&1` — `dup2` the current fd 1 into fd 2. The `&` before `1` tells the shell "I mean fd 1, not a file named `1`." This is why order matters: `> file 2>&1` sends both streams to the file, but `2>&1 > file` sends stderr to wherever stdout *currently* points (the terminal), then redirects only stdout to the file.
- `|` (pipe) — the shell creates a pipe (two fds: a read end and a write end), `dup2`s the write end into the left program's fd 1, and `dup2`s the read end into the right program's fd 0. The two programs run concurrently; data flows through the kernel pipe buffer between them. We will examine pipe internals in depth in Rung 8.

Understanding that redirection is fd-table rewiring before exec also explains why programs like `grep` and `sed` can be composed in pipelines without modification. They were never written to cooperate with each other. They were written to read fd 0 and write fd 1. The shell does the wiring.

### The open-file offset

Each open-file description carries a **file offset** — an integer tracking the byte position at which the next read or write will occur. Every `read(fd, buf, n)` call advances the offset by however many bytes were actually read. Every `write(fd, buf, n)` advances it by bytes written.

This offset lives in the open-file description, not in the fd slot. The implication: if process A and process B both `open()` the same file independently, they each get their own open-file description with their own independent offset. They can read different parts of the file simultaneously without interfering. But if A forks to create B (inheriting the fd table), they share the same open-file description and therefore the same offset — reading from either one advances the shared pointer.

`lseek(fd, offset, whence)` lets you move the offset explicitly, which is how programs implement random access into a file. Pipes and sockets are not seekable; `lseek` on them returns an error because the concept of a position does not apply to a stream.

The offset is also how `O_APPEND` mode works: on each write, the kernel atomically seeks to the end of the file before writing. This is why multiple processes appending to a log file concurrently will not corrupt each other's lines (assuming each line fits in one write call), but multiple processes writing to the same fd without `O_APPEND` will race.

We will see in Rung 6 that `open`, `read`, `write`, `close`, and `lseek` are all **syscalls** — explicit crossings from user space into the kernel. For now, think of them as the primitive operations that fds expose.

### Limits: per-process and system-wide

The fd table cannot grow without bound. The kernel enforces two overlapping limits:

**Per-process limit (RLIMIT_NOFILE / ulimit -n):** Each process has a soft limit and a hard limit on the number of open file descriptors it may hold simultaneously. The soft limit is the enforced limit; it can be raised up to the hard limit by the process itself (without special privileges). The hard limit can only be raised by a privileged process.

On most modern Linux systems the default soft limit is 1024, though many server deployments raise it to 65536 or higher. You can inspect the current limits of a running shell session with:

```sh
ulimit -n          # soft limit
ulimit -Hn         # hard limit
```

When a process tries to open a new fd (via `open`, `socket`, `pipe`, `dup`, etc.) and its fd table is already at the soft limit, the syscall fails and `errno` is set to **EMFILE** ("error: maximum files for process"). The return value of the syscall is `-1`.

**System-wide limit:** The kernel also tracks the total number of open file descriptions across all processes. When this system ceiling is reached, `open`-family calls fail with **ENFILE** instead. ENFILE is comparatively rare under normal loads but can appear on severely memory-constrained systems or during certain fork-heavy workloads.

The practical meaning: if your server process is receiving `EMFILE`, one of two things is true. Either your fd limit is too low for your legitimate workload (a high-throughput server holding thousands of connections genuinely needs thousands of fds), or you have an fd leak — you are opening resources and not closing them. Both require diagnosis, but the remedies differ. Raising the limit without diagnosing a leak merely delays the next failure.

### fd inheritance across exec

File descriptors survive across `execve()` by default. When the shell forks a child and execs a new program, the child inherits all open fds — not just 0, 1, and 2. This is the mechanism that makes redirection work, as described above.

The flip side: if your program opens a file or socket and then spawns a child process (via fork+exec), that child will have access to those fds unless you explicitly prevent it. There are two mechanisms to close fds before exec:

- Call `close(fd)` explicitly before `execve()`.
- Open files with the `O_CLOEXEC` flag, which marks the fd to be automatically closed by the kernel when the process calls exec, even if exec itself succeeds (i.e., the close happens inside the kernel's exec path, after the point of no return).

`O_CLOEXEC` is the preferred pattern in modern code. Forgetting it can cause subtle bugs: your child process holds a reference to a socket, the peer never sees EOF because the child still has the write end open, and you spend an afternoon wondering why a connection is hanging.

We will revisit fd inheritance in full detail in Rung 7, when we cover `fork`, `exec`, `wait`, and the process lifecycle.

### The spectrum: a few fds to near-exhaustion

It helps to think of fd usage on a spectrum rather than as a binary "fine / broken":

- **A typical CLI tool** opens a handful of fds: 0, 1, 2, perhaps one or two input files, perhaps a temporary file. Its fd table looks nearly empty. It finishes and exits, and all fds are automatically closed by the kernel on process exit. No problems.

- **A network server at moderate load** may hold hundreds to low thousands of fds simultaneously: 0, 1, 2, a listening socket, one fd per accepted client connection, possibly log file fds. This is normal and expected. The limit must be configured to accommodate it.

- **A process with an fd leak** starts like the moderate-load server but never releases fds. Each request opens something and doesn't close it on some code path — perhaps an error path that returns early without closing. The fd table grows monotonically. The process eventually hits the limit and starts failing. Because the limit is typically hit hours or days after the leak began, the failure seems unrelated to the buggy code path.

A key diagnostic insight: fd leaks are often *gradual*. You will not see `EMFILE` immediately. You will see it after a period of operation. This is why monitoring fd count over time is more useful than a single snapshot.

---

## The workflow (copy this)

This is the hands-on sequence you perform to understand and diagnose fd usage in a running process.

**Step 1: Find your target PID.**

```sh
# If you know the program name:
pgrep -a myprogram

# Or start a program in the background for experimentation:
sleep 9999 &
MY_PID=$!
echo "PID is $MY_PID"
```

**Step 2: List all open file descriptors for the process.**

On Linux, the `/proc` filesystem exposes each process's fd table as a directory of symbolic links:

```sh
ls -la /proc/$MY_PID/fd
```

Each entry is named by fd number and symlinks to the resource. Pipes show as `pipe:[inode_number]`, sockets as `socket:[inode_number]`, regular files as their path.

Alternatively, `lsof` produces a richer, more readable report:

```sh
lsof -p $MY_PID
```

The columns: `COMMAND`, `PID`, `USER`, `FD` (the fd number, with suffixes like `r` for read, `w` for write), `TYPE` (REG, FIFO, IPv4, IPv6, unix, CHR, etc.), `SIZE/OFF`, `NODE`, `NAME`.

**Step 3: Identify the standard streams.**

In the `lsof` output, look for fds 0, 1, and 2. For an interactive shell process, all three will point to a character device like `/dev/pts/0` (a pseudoterminal). For a background process, you may see them pointing to `/dev/null` or a log file.

**Step 4: Demonstrate redirection.**

Open two terminals. In terminal 1:

```sh
# Start a process that reads stdin in a loop:
cat > /tmp/demo_output.txt &
CAT_PID=$!
echo "cat is PID $CAT_PID"
```

```sh
# Inspect its fds:
lsof -p $CAT_PID
```

You will see fd 0 pointing to your terminal and fd 1 pointing to `/tmp/demo_output.txt`. The redirection wired fd 1 before exec.

**Step 5: Check the fd limit and current usage.**

```sh
# Soft and hard limits for the current shell:
ulimit -n    # soft
ulimit -Hn   # hard

# Count open fds for a specific process:
ls /proc/$MY_PID/fd | wc -l

# Or via lsof, counting lines minus the header:
lsof -p $MY_PID | tail -n +2 | wc -l
```

**Step 6: Simulate leak diagnosis (conceptual walkthrough).**

If you suspect an fd leak, the questions to answer in order are:
1. What is the process's current fd count?
2. What is its soft limit?
3. Is the count growing over time?
4. Which fds are of what type — are there suspiciously many sockets, or duplicate file opens?
5. Which code paths open those resources?
6. Do those paths always close on every exit, including error exits?

---

## Produce the artifact

Below is the fd inventory and leak-diagnosis checklist. Fill it out for any process you are investigating.

```
====================================================
FD INVENTORY — Process: ____________  PID: _______
Date/time: _______________________
====================================================

LIMITS
  Soft limit (ulimit -n):          ________
  Hard limit (ulimit -Hn):         ________

CURRENT COUNT
  Total open fds (ls /proc/PID/fd | wc -l):  ________
  Utilization (count / soft limit * 100):    ________%

STANDARD STREAMS
  fd 0 (stdin)  → ___________________________________
  fd 1 (stdout) → ___________________________________
  fd 2 (stderr) → ___________________________________

FD TYPE BREAKDOWN (from lsof -p PID)
  Regular files (REG):   ___  (list paths if > 5)
  Pipes (FIFO):          ___
  Sockets (IPv4/IPv6):   ___
  Unix sockets:          ___
  Character devices:     ___
  Other:                 ___

LEAK INDICATORS
  [ ] Count is > 80% of soft limit
  [ ] Count is growing when measured twice 60s apart
  [ ] Many fds of the same type and target (e.g., same file opened N times)
  [ ] Socket fds without corresponding accept logic

TREND CHECK (run twice, 60s apart)
  Count at T+0:   ________
  Count at T+60:  ________
  Delta:          ________  (positive delta with no new connections → leak)

DIAGNOSIS
  Likely cause: _______________________________________
  Likely code path: ___________________________________
  Remediation:
    [ ] Close fd on all exit paths (including error paths)
    [ ] Add O_CLOEXEC to opens that feed child processes
    [ ] Raise ulimit -n if count is legitimate (document why)
    [ ] Add monitoring alert at 80% utilization
====================================================
```

---

## Pitfalls

**Pitfall 1: Forgetting to close on every path**

The most common fd leak. A function opens a file, does some work, and has an early return for error cases. The happy path closes the fd. The error path returns without closing it. Every error call leaks one fd.

*The tell:* fd count grows slowly over time, especially during error-heavy traffic. `lsof` shows many fds pointing to the same file or same type of socket.

*Fix:* In C, use `goto cleanup` patterns or RAII-style helpers. In Go, `defer file.Close()` immediately after a successful open. In Python, use `with` statements. In Rust, RAII handles it automatically — but watch for `.ok()` that silences an error without triggering the drop. The key discipline: every successful `open`-like call must have a corresponding close *on every code path that follows*, including panics, early returns, and timeout exits.

**Pitfall 2: Assuming fd numbers are stable identities across processes**

Fd 5 in your process is not the same resource as fd 5 in another process. After `fork`, both processes start with the same fd table, but they can then independently open and close fds, making their tables diverge. If you log "opened fd 5" in the parent and "reading fd 5" in the child, you are reading the correct fd only because they started identical — but as soon as either side closes anything and opens something new, you can end up with fd 5 pointing at different resources in the parent and child.

*The tell:* Confusing log messages where the "same" fd appears to behave differently in two processes. Subtle data corruption when fd numbers collide after independent opens.

*Fix:* Never pass raw fd integers across process boundaries via shared memory or log files as a coordination mechanism. Use pipes, sockets, or SCM_RIGHTS (Unix socket fd passing) to share actual file descriptions explicitly.

**Pitfall 3: Not raising the limit for high-connection servers — and not understanding that hitting the limit can also mean a leak**

A server holding 10,000 concurrent WebSocket connections needs at least that many fds, plus headroom for listening sockets, log files, and internal pipes. Running it with a default limit of 1024 will cause failures that look like application bugs. Many production incidents have been traced to a `ulimit -n` that was never updated from its default.

*The tell:* `EMFILE` errors in logs. `lsof -p PID | wc -l` showing a count right at the soft limit. The failures often occur only at traffic spikes, when connections finally push past the threshold.

*Fix:* Set `ulimit -n 65536` (or higher) in the service's init script, systemd unit (`LimitNOFILE=`), or container spec. Monitor fd count as a percentage of the limit, not in absolute terms. Do not skip diagnosing leaks just because raising the limit makes symptoms go away — a leak will eventually exhaust even a generous limit.

**Pitfall 4: Thinking stderr is buffered like stdout**

Stdout (fd 1) is typically *line-buffered* when connected to a terminal and *fully buffered* (block-buffered) when connected to a pipe or file. Stderr (fd 2) is typically unbuffered in the C standard library. This asymmetry bites developers who use `print`-style debugging: they add debug prints expecting to see output immediately, but if those prints go to stdout and stdout is piped, they accumulate in a buffer and may appear all at once later — or not at all if the program crashes before the buffer flushes.

*The tell:* Output appears in the wrong order, or disappears entirely when you run the program as `./myprogram | tee log.txt` compared to `./myprogram` directly.

*Fix:* Send diagnostic/debug output to stderr. In Python, use `print(..., file=sys.stderr)` or `sys.stdout.flush()` after key prints. In C, use `setbuf(stdout, NULL)` to disable buffering if you need immediate visibility. In Go, `os.Stderr` is unbuffered; `os.Stdout` flushes on newlines when connected to a terminal.

**Pitfall 5: Double-close and use-after-close**

After `close(fd)`, the fd slot is free and may be reused the next time the process opens something. If your code holds the integer somewhere and closes it a second time, you may be closing a completely different, unrelated resource that happened to reuse that slot number. This is a "double-close" bug, and it can cause silent data corruption or unexpected EOF/errors on an unrelated connection or file.

*The tell:* Intermittent, baffling failures in networking code. A connection closes unexpectedly while another operation is in progress. The bug often only manifests under concurrency, when a background thread recycles the fd slot between the first and second close.

*Fix:* After closing, set the fd variable to `-1`. Guard all close calls with `if (fd >= 0)`. In multi-threaded code, serialize or carefully bracket fd lifetime. Prefer language-level abstractions (file handle objects, RAII types) that prevent the raw integer from escaping their owning scope.

**Pitfall 6: Inheriting fds you didn't mean to pass to child processes**

If your process opens a database connection (a socket, internally), a log file, or a lock file, and then forks a child via `fork` + `exec`, the child inherits those fds. The child probably never intended to use them. The remote database server now sees an unexpected open connection it didn't know about. If the child exits without closing these fds, the remote server sees half an open connection. If the child does close them, it may send unexpected FIN packets to the remote.

*The tell:* Database clients see stale connections or abrupt closes. File locks are not released promptly. Security: a sandboxed child process has access to resources it should not.

*Fix:* Open sockets and sensitive files with `O_CLOEXEC` (or `SOCK_CLOEXEC` for sockets) so they are automatically closed on exec. Alternatively, iterate over potential fds before exec and close them explicitly, though this is less reliable.

---

## Terms used

- **File descriptor (fd):** A small non-negative integer that a process uses as a handle to an open kernel resource. All I/O operations on the resource go through this integer.

- **File descriptor table:** A per-process array maintained by the kernel. Each slot holds a pointer to an open-file description. The fd integer is the array index.

- **Open-file description:** A kernel data structure representing one opened instance of a resource. It records the resource reference, the current file offset, and the access flags. Multiple fds (even across processes) can point to the same open-file description.

- **Standard input (stdin, fd 0):** The conventional source of input data for a process. By default connected to the terminal.

- **Standard output (stdout, fd 1):** The conventional destination for a process's normal output. Typically line-buffered to a terminal, block-buffered to a pipe/file.

- **Standard error (stderr, fd 2):** The conventional destination for diagnostic and error output. Typically unbuffered.

- **Redirection:** A shell feature that rewires a process's fd table before exec, pointing stdin, stdout, or stderr at files or other resources instead of the terminal.

- **Pipe (shell `|`):** An IPC mechanism where the kernel creates two fds (read end and write end). The shell wires the write end to the left program's fd 1 and the read end to the right program's fd 0. Data flows through a kernel buffer.

- **File offset:** An integer stored in an open-file description recording the byte position of the next read or write. Advances automatically with each I/O call.

- **`dup2(oldfd, newfd)`:** A syscall that copies the open-file description pointer from `oldfd` into the fd table slot `newfd`, closing whatever was in `newfd` first. The primary mechanism behind shell redirection.

- **`O_CLOEXEC`:** A flag passed to `open()` or `socket()` requesting that the fd be automatically closed when the process calls exec. Prevents accidental fd inheritance by child processes.

- **`ulimit` / `RLIMIT_NOFILE`:** The per-process limit on the number of simultaneously open file descriptors. Has a soft (enforced) value and a hard (ceiling) value. Controlled via `ulimit -n` in shells or `setrlimit()` in code.

- **`EMFILE`:** The `errno` value returned when a process tries to open a new fd but its fd table is already at the soft limit. "Error: too many open files for this process."

- **`ENFILE`:** The `errno` value returned when the system-wide limit on open file descriptions is exhausted. Rare in practice compared to `EMFILE`.

- **`lsof`:** "List open files." A command-line tool that queries the kernel's fd tables and reports every open fd for one or all processes, along with the resource type and name.

- **`/proc` filesystem:** A virtual filesystem on Linux (mounted at `/proc`) that exposes kernel state as files. `/proc/<pid>/fd/` is a directory of symlinks, one per open fd in the named process.

- **User space / Kernel space:** The two privilege domains a CPU can operate in. User-space processes cannot directly manipulate kernel structures like the fd table. All such operations go through syscalls.

- **System call (syscall):** An explicit request by user-space code to execute a privileged operation in the kernel. `open`, `read`, `write`, `close`, `dup2`, `pipe`, and `socket` are all syscalls. We examine these in depth in Rung 6.

- **Buffering:** The practice of accumulating small I/O operations in memory before sending them to the kernel in larger chunks. Applied by libraries (not the kernel) to improve throughput. Stdout is often buffered; stderr is typically not.

---

## Going deeper

**Read:**
- The `open(2)`, `read(2)`, `write(2)`, `close(2)`, `dup2(2)`, and `lsof(8)` man pages. These are the canonical references and are shorter than you expect. The ERRORS sections in particular make EMFILE and ENFILE concrete.
- The `/proc/<pid>/fdinfo/<fd>` path on Linux: it shows the offset and flags for each fd in a machine-readable format.

**Practice:**
1. Run `lsof -p $$` (the `$$` expands to your current shell's PID) and identify every fd your shell has open right now. Trace where each one came from.
2. Write a tiny program (any language) that opens a file in a loop without closing it. Run it and watch `ls /proc/$PID/fd | wc -l` climb. Observe the exact error when it hits the limit.
3. Use `strace -e trace=openat,close,read,write -p <pid>` for a few seconds on any background process. You will see every fd operation in real time. This is a preview of Rung 6 and will make syscalls feel concrete rather than abstract.

**Bridge to Rung 6 — Syscalls:**
Everything in this lesson has used words like "the kernel opens the resource" and "the kernel routes the read." What actually happens at the boundary between your code and the kernel? How does a call to `read(fd, buf, n)` transition from user space to kernel space and back? How do you watch every syscall a process makes, turning an opaque `EMFILE` into a visible `openat` call with a return value of `-1`?

Rung 6 answers these questions. It covers the user/kernel boundary, the mode switch, `strace` as a transparency tool, and `errno` as the error-signaling protocol. Once you understand that `open`, `read`, `write`, and `close` are not library functions but kernel entry points, the fd model becomes fully legible from the hardware up.
