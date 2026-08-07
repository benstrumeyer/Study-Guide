# L05 — File Descriptors and the "Everything Is a File" Model

> **The coat-check ticket**: when your program opens any resource — a file on disk, a network socket, a pipe to another process, a terminal — the kernel hands back a tiny integer. That integer is all you ever need. The resource itself lives in the kernel; you just wave the number.

**Tier:** Intermediate  ·  **Lesson handle:** An inspection of a running process's open descriptors (via `lsof` or `/proc/<pid>/fd`) identifying the standard streams, a demonstrated redirection, and a written account of how an fd leak causes `EMFILE`.

---

## Intuition

Picture a coat check at a concert venue. You hand over your coat; the attendant hangs it on a hook and slides a cardboard tag into your hand: "that's ticket 7." She doesn't give you the coat back or a map to the hook. She gives you a number. For the rest of the night, that number *is* your coat. If you forget to reclaim it, the coat hangs there forever, occupying space the venue can never free.

Every time your program opens a resource — a file on disk, a TCP connection, a pipe to a child process, the terminal — the kernel runs the same coat-check operation: it keeps the resource in kernel memory and hands your process a small non-negative integer. That integer is a **file descriptor**, or fd.

The analogy captures three things that are easy to get wrong in the abstract:

- **You never touch the resource directly.** All reads, writes, seeks, and closes go through the number. The kernel mediates everything.
- **The number is local to you.** Ticket 7 at your venue is not ticket 7 at the venue down the street. Each process has its own coat check: fd 7 in your process is not the same resource as fd 7 in another.
- **Forgetting to claim your coat is a slow-burning problem.** The kernel holds only a finite number of open resources per process. Keep opening files and sockets without closing them and the kernel eventually refuses to open anything new — your program fails with a cryptic "too many open files" while the disk is nowhere near full.

The second great insight of file descriptors is **uniformity**. The same operations — `read`, `write`, `close` — work on every kind of fd. You don't need to know whether fd 4 is a log file, a network connection, or the read end of a pipe: you call `read(4, buf, size)` and the kernel routes it. This is what Unix people mean by "everything is a file." It is not a mystical claim about the nature of files; it is a pragmatic claim about the interface: one handle type, one set of operations, maximum composability.

> **Common misconception:** "Everything is a file" does not mean everything lives on disk. It means everything is reachable through the same fd interface — sockets, pipes, terminals, and devices included. Most fds in a busy server point at things that were never files at all.

---

## What's actually happening

### The per-process fd table

Every process in a Unix-family OS carries a **file descriptor table**. Think of it as an array: the index is the fd number, and each slot points to an **open-file description** — a separate kernel structure recording the resource itself, the current file offset, and the access flags the file was opened with (read-only, write-only, append, etc.).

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

Two different fds — even in two different processes — can point to the *same* open-file description. This happens after `fork()` (the child inherits the parent's fd table, both pointing at the same descriptions) and after `dup()`/`dup2()` (you explicitly clone a slot within one process). Fds sharing an open-file description share the file offset: reading from one advances the position the other sees. This matters for pipes and for understanding how `2>&1` works.

```mermaid
graph TD
    subgraph Parent process
        P1["fd 3"]
    end
    subgraph Child process after fork
        C1["fd 3"]
    end
    subgraph Kernel
        OFD["Open-file description<br/>offset=1024, flags=O_RDONLY"]
        INODE["inode: /home/user/data.csv"]
    end
    P1 --> OFD
    C1 --> OFD
    OFD --> INODE
```

**After `fork()` (or `dup2`), two fds point at one open-file description — so they share a single file offset.**

The fd is an index, never the resource. The resource lives in the kernel. This distinction becomes important the moment you start passing fds between processes or cloning them via `dup2`.

### Standard streams 0, 1, and 2

By convention so universal it functions as law, every process starts life with three fds already open:

- **fd 0** — standard input (stdin): the source of user input or piped data.
- **fd 1** — standard output (stdout): the destination for normal output.
- **fd 2** — standard error (stderr): the destination for diagnostics and errors.

Every library function that writes to "stdout" (C's `printf`, Python's `print`, Rust's `println!`) is ultimately writing to fd 1; every "stderr" write goes to fd 2. The names label the convention; the kernel only knows 0, 1, and 2.

Run a process interactively and all three connect to the terminal device. Over SSH, they connect to the SSH channel. A daemon started at boot typically points all three at `/dev/null` so spurious reads and writes don't block.

A critical asymmetry between fd 1 and fd 2 is **buffering**, and it trips up almost every developer at some point. The C standard I/O library (and languages that wrap it) buffers stdout when it is connected to a pipe or file, flushing only when the buffer fills or on request. Stderr is typically unbuffered — each write goes straight to the kernel. Consequence: if a program crashes after writing to stdout but before the buffer flushes, that output is gone; the stderr message appears, the last chunk of stdout doesn't. This is a library-level choice, not kernel behavior — but it is nearly universal and worth knowing cold.

### Redirection and piping as fd rewiring

When you type `myprogram > output.txt`, the shell is not intercepting writes after they happen. It rewires fd 1 *before* the program runs:

```mermaid
sequenceDiagram
    participant Shell
    participant Child as Child process
    participant Kernel
    Shell->>Kernel: fork()
    Kernel-->>Child: child created (copy of shell)
    Child->>Kernel: open("output.txt", O_WRONLY) → fd 5
    Child->>Kernel: dup2(5, 1) — slot 1 now points at the file
    Child->>Kernel: close(5)
    Child->>Kernel: execve("myprogram")
    Note over Child: myprogram writes to fd 1 as usual —<br/>it cannot tell fd 1 is a file, not a terminal
```

**Redirection is fd-table surgery in the child, done between `fork` and `exec` — the program itself never knows.**

The same mechanics govern every shell redirect:

- `< input.txt` — open `input.txt` and `dup2` it into fd 0.
- `2> errors.txt` — open the file and `dup2` it into fd 2.
- `2>&1` — `dup2` the current fd 1 into fd 2. The `&` before `1` tells the shell "I mean fd 1, not a file named `1`."
- `|` (pipe) — the shell creates a pipe (two fds: read end, write end), `dup2`s the write end into the left program's fd 1 and the read end into the right program's fd 0. The programs run concurrently; data flows through the kernel pipe buffer. Pipe internals come in Rung 8.

> **Common misconception:** `> file 2>&1` and `2>&1 > file` are not equivalent. Redirects apply left to right: the first sends both streams to the file; the second points stderr at wherever stdout *currently* points (the terminal), then redirects only stdout to the file.

This is also why `grep` and `sed` compose in pipelines without modification: they were never written to cooperate with each other. They read fd 0 and write fd 1. The shell does the wiring.

### The open-file offset

Each open-file description carries a **file offset** — the byte position of the next read or write. Every `read(fd, buf, n)` advances it by the bytes actually read; every `write` by the bytes written.

The offset lives in the open-file description, not the fd slot. So if processes A and B each `open()` the same file independently, they get separate open-file descriptions with independent offsets and can read different parts simultaneously. But if A forks B (inheriting the fd table), they share one description and therefore one offset — reading from either advances the shared pointer.

`lseek(fd, offset, whence)` moves the offset explicitly — that is how random access is implemented. Pipes and sockets are not seekable; `lseek` on them fails because "position" doesn't apply to a stream.

The offset is also how `O_APPEND` works: on each write, the kernel atomically seeks to the end of the file before writing. That's why multiple processes appending to a log concurrently won't interleave mid-line (assuming each line fits in one write call), while processes writing without `O_APPEND` will race.

We will see in Rung 6 that `open`, `read`, `write`, `close`, and `lseek` are all **syscalls** — explicit crossings from user space into the kernel. For now, treat them as the primitive operations fds expose.

### Limits: per-process and system-wide

The fd table cannot grow without bound. The kernel enforces two overlapping limits:

**Per-process limit (RLIMIT_NOFILE / ulimit -n):** Each process has a soft and a hard limit on simultaneously open fds. The soft limit is the enforced one; the process can raise it up to the hard limit without special privileges. Raising the hard limit requires privilege.

On most Linux systems the default soft limit is 1024, though server deployments commonly raise it to 65536 or higher. Inspect your shell's limits with:

```sh
ulimit -n          # soft limit
ulimit -Hn         # hard limit
```

When a process tries to open a new fd (via `open`, `socket`, `pipe`, `dup`, etc.) with its table already at the soft limit, the syscall returns `-1` with `errno` set to **EMFILE** ("too many open files" — for this process).

**System-wide limit:** The kernel also tracks total open file descriptions across all processes. When that ceiling is hit, `open`-family calls fail with **ENFILE** instead. ENFILE is rare under normal loads.

The practical meaning: if your server is getting `EMFILE`, either the limit is too low for a legitimate workload (a server holding thousands of connections genuinely needs thousands of fds), or you have an fd leak. The remedies differ — raising the limit without diagnosing a leak merely delays the next failure.

### fd inheritance across exec

File descriptors survive `execve()` by default. When the shell forks and execs a program, the child inherits *all* open fds — not just 0, 1, and 2. This is exactly what makes redirection work.

The flip side: if your program opens a file or socket and then spawns a child (fork+exec), the child has access to those fds unless you prevent it. Two mechanisms:

- Call `close(fd)` explicitly before `execve()`.
- Open with the `O_CLOEXEC` flag, which tells the kernel to close the fd automatically during exec.

`O_CLOEXEC` is the preferred pattern in modern code. Forgetting it causes subtle bugs: your child holds a reference to a socket, the peer never sees EOF because the child still has the write end open, and you spend an afternoon wondering why a connection hangs.

Fd inheritance returns in full detail in Rung 7 (`fork`, `exec`, `wait`, process lifecycle).

### The spectrum: a few fds to near-exhaustion

Think of fd usage as a spectrum, not a binary "fine / broken":

- **A typical CLI tool** opens a handful: 0, 1, 2, maybe an input file or two. It exits, and the kernel closes everything automatically. No problems.
- **A network server at moderate load** holds hundreds to low thousands: the standard streams, a listening socket, one fd per client connection, log files. Normal and expected — the limit just has to accommodate it.
- **A process with an fd leak** starts like the server but never releases fds — some code path (often an early-returning error path) opens without closing. The table grows monotonically until the limit is hit, typically hours or days after the leak began, so the failure looks unrelated to the buggy code.

Key diagnostic insight: fd leaks are gradual. You won't see `EMFILE` immediately — you'll see it after a period of operation. Monitoring fd count over time beats any single snapshot.

---

## The workflow (copy this)

This is the hands-on sequence to understand and diagnose fd usage in a running process.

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

On Linux, `/proc` exposes each process's fd table as a directory of symlinks:

```sh
ls -la /proc/$MY_PID/fd
```

Each entry is named by fd number and symlinks to the resource. Pipes show as `pipe:[inode_number]`, sockets as `socket:[inode_number]`, regular files as their path.

Alternatively, `lsof` produces a richer report:

```sh
lsof -p $MY_PID
```

The columns: `COMMAND`, `PID`, `USER`, `FD` (the fd number, with suffixes like `r` for read, `w` for write), `TYPE` (REG, FIFO, IPv4, IPv6, unix, CHR, etc.), `SIZE/OFF`, `NODE`, `NAME`.

**Step 3: Identify the standard streams.**

In the `lsof` output, look for fds 0, 1, and 2. For an interactive shell, all three point to a character device like `/dev/pts/0` (a pseudoterminal). For a background process, you may see `/dev/null` or a log file.

**Step 4: Demonstrate redirection.**

```sh
# Start a process that reads stdin, with stdout redirected:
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

If you suspect an fd leak, answer these in order:
1. What is the process's current fd count?
2. What is its soft limit?
3. Is the count growing over time?
4. Which fds are of what type — suspiciously many sockets, or duplicate opens of one file?
5. Which code paths open those resources?
6. Do those paths always close on every exit, including error exits?

```mermaid
flowchart TD
    A[EMFILE errors appearing] --> B{fd count near soft limit?}
    B -- no --> C[Different problem — check errno source]
    B -- yes --> D{Count growing over time<br/>with steady workload?}
    D -- no --> E[Legitimate demand:<br/>raise LimitNOFILE / ulimit -n<br/>and document why]
    D -- yes --> F[Leak: lsof the fd types,<br/>find the open without close,<br/>fix every exit path]
    F --> G[Add monitoring alert<br/>at 80% utilization]
    E --> G
```

**Growing count at steady load means leak (fix the code); flat count at the limit means legitimate demand (raise the limit).**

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

The most common fd leak. A function opens a file, does some work, and has an early return for error cases. The happy path closes the fd; the error path doesn't. Every error call leaks one fd.

*The tell:* fd count grows slowly over time, especially during error-heavy traffic. `lsof` shows many fds pointing to the same file or socket type.

*Fix:* In C, use `goto cleanup` patterns. In Go, `defer file.Close()` immediately after a successful open. In Python, use `with`. In Rust, RAII handles it automatically. The discipline: every successful `open`-like call must have a corresponding close *on every code path that follows*, including panics, early returns, and timeouts.

**Pitfall 2: Assuming fd numbers are stable identities across processes**

After `fork`, both processes start with identical fd tables, but they independently open and close from then on, so the tables diverge. Fd 5 can end up pointing at different resources in parent and child.

*The tell:* Confusing logs where the "same" fd behaves differently in two processes. Subtle corruption when fd numbers collide after independent opens.

*Fix:* Never pass raw fd integers across process boundaries via shared memory or log files as a coordination mechanism. Use pipes, sockets, or SCM_RIGHTS (Unix-socket fd passing) to share actual file descriptions explicitly.

**Pitfall 3: Not raising the limit for high-connection servers — and not distinguishing that from a leak**

A server holding 10,000 concurrent WebSocket connections needs at least that many fds plus headroom. Running it with the default 1024 causes failures that look like application bugs; many production incidents trace back to a never-updated `ulimit -n`.

*The tell:* `EMFILE` in logs. `lsof -p PID | wc -l` right at the soft limit. Failures cluster at traffic spikes.

*Fix:* Set `ulimit -n 65536` (or higher) in the init script, systemd unit (`LimitNOFILE=`), or container spec. Monitor fd count as a percentage of the limit. Do not skip leak diagnosis just because raising the limit hides the symptom — a leak eventually exhausts any limit.

**Pitfall 4: Thinking stderr is buffered like stdout**

In the C standard library, stdout (fd 1) is typically *line-buffered* at a terminal and *fully buffered* to a pipe or file; stderr (fd 2) is unbuffered. This bites print-debuggers: debug prints to stdout accumulate in a buffer when piped and may appear late — or never, if the program crashes before the flush.

*The tell:* Output appears out of order or disappears when running `./myprogram | tee log.txt` compared to `./myprogram` directly.

*Fix:* Send diagnostics to stderr. In Python, `print(..., file=sys.stderr)` or flush explicitly. In C, `setbuf(stdout, NULL)` disables buffering if you need immediate visibility. Note the asymmetry is a C-stdio convention: Go, for instance, does not buffer `os.Stdout` at all — writes go straight to the kernel.

> **Common misconception:** buffering is not something the kernel does to fd 1. Once bytes reach `write()`, the kernel treats stdout and stderr identically. The buffering lives in the language's I/O library, which is why behavior differs across languages and why `fflush`/`sys.stdout.flush()` fixes it.

**Pitfall 5: Double-close and use-after-close**

After `close(fd)`, the slot is free and may be reused by the very next open. Close the stale integer a second time and you may be closing a completely different, unrelated resource that reused the slot — silent data corruption or unexpected EOF on an unrelated connection.

*The tell:* Intermittent, baffling failures in networking code, often only under concurrency, when a background thread recycles the fd slot between the first and second close.

*Fix:* Set the fd variable to `-1` after closing; guard closes with `if (fd >= 0)`. In multi-threaded code, carefully bracket fd lifetime. Prefer language-level abstractions (file handle objects, RAII types) that keep the raw integer from escaping its owning scope.

**Pitfall 6: Inheriting fds you didn't mean to pass to child processes**

If your process opens a database connection (a socket), a log file, or a lock file and then forks+execs a child, the child inherits those fds. The remote database now sees an extra open connection; locks aren't released promptly; a sandboxed child has access to resources it should not.

*The tell:* Database clients see stale connections or abrupt closes. File locks linger. Connections never see EOF because a child still holds the write end.

*Fix:* Open sockets and sensitive files with `O_CLOEXEC` (or `SOCK_CLOEXEC` for sockets) so they close automatically on exec. Iterating over fds and closing them manually before exec works but is less reliable.

---

## Terms used

- **File descriptor (fd):** A small non-negative integer that a process uses as a handle to an open kernel resource. All I/O on the resource goes through this integer.

- **File descriptor table:** A per-process array maintained by the kernel. Each slot points to an open-file description; the fd is the array index.

- **Open-file description:** A kernel structure representing one opened instance of a resource: the resource reference, the current file offset, and the access flags. Multiple fds (even across processes) can point to the same one.

- **Standard input (stdin, fd 0):** The conventional input source for a process. By default connected to the terminal.

- **Standard output (stdout, fd 1):** The conventional destination for normal output. Typically line-buffered to a terminal, block-buffered to a pipe/file (in C-stdio-based languages).

- **Standard error (stderr, fd 2):** The conventional destination for diagnostic and error output. Typically unbuffered.

- **Redirection:** A shell feature that rewires a process's fd table before exec, pointing stdin, stdout, or stderr at files or other resources instead of the terminal.

- **Pipe (shell `|`):** An IPC mechanism where the kernel creates two fds (read end and write end). The shell wires the write end to the left program's fd 1 and the read end to the right program's fd 0.

- **File offset:** The byte position of the next read or write, stored in the open-file description. Advances automatically with each I/O call.

- **`dup2(oldfd, newfd)`:** A syscall that copies the open-file description pointer from `oldfd` into slot `newfd`, closing whatever was in `newfd` first. The primary mechanism behind shell redirection.

- **`O_CLOEXEC`:** A flag to `open()` (or `SOCK_CLOEXEC` for `socket()`) requesting that the fd be closed automatically when the process calls exec. Prevents accidental fd inheritance.

- **`ulimit` / `RLIMIT_NOFILE`:** The per-process limit on simultaneously open fds. Has a soft (enforced) value and a hard (ceiling) value. Controlled via `ulimit -n` in shells or `setrlimit()` in code.

- **`EMFILE`:** The `errno` value when a process tries to open a new fd but its table is at the soft limit — "too many open files" (per-process).

- **`ENFILE`:** The `errno` value when the system-wide limit on open file descriptions is exhausted. Rare compared to `EMFILE`.

- **`lsof`:** "List open files." A tool that reports every open fd for one or all processes, with resource type and name.

- **`/proc` filesystem:** A virtual filesystem on Linux exposing kernel state as files. `/proc/<pid>/fd/` is a directory of symlinks, one per open fd.

- **User space / Kernel space:** The two privilege domains a CPU operates in. User-space processes cannot directly manipulate kernel structures like the fd table; all such operations go through syscalls.

- **System call (syscall):** An explicit request by user-space code to execute a privileged operation in the kernel. `open`, `read`, `write`, `close`, `dup2`, `pipe`, and `socket` are all syscalls. Examined in depth in Rung 6.

- **Buffering:** Accumulating small I/O operations in memory before sending them to the kernel in larger chunks. Applied by libraries (not the kernel) to improve throughput. Stdout is often buffered; stderr typically is not.

---

## Going deeper

**Read:**
- The `open(2)`, `read(2)`, `write(2)`, `close(2)`, `dup2(2)`, and `lsof(8)` man pages. They are the canonical references and shorter than you expect. The ERRORS sections in particular make EMFILE and ENFILE concrete.
- The `/proc/<pid>/fdinfo/<fd>` path on Linux: shows the offset and flags for each fd in machine-readable form.

**Practice:**
1. Run `lsof -p $$` (`$$` expands to your current shell's PID) and identify every fd your shell has open. Trace where each came from.
2. Write a tiny program (any language) that opens a file in a loop without closing it. Watch `ls /proc/$PID/fd | wc -l` climb and observe the exact error at the limit.
3. Run `strace -e trace=openat,close,read,write -p <pid>` for a few seconds on any background process. You will see every fd operation in real time — a preview of Rung 6.

**Bridge to Rung 6 — Syscalls:**
Everything in this lesson has used phrases like "the kernel opens the resource." What actually happens at the boundary between your code and the kernel? How does `read(fd, buf, n)` transition from user space to kernel space and back? How do you turn an opaque `EMFILE` into a visible `openat` call returning `-1`?

Rung 6 answers these: the user/kernel boundary, the mode switch, `strace` as a transparency tool, and `errno` as the error-signaling protocol. Once you see that `open`, `read`, `write`, and `close` are kernel entry points rather than library functions, the fd model becomes fully legible from the hardware up.

---

## Check yourself

1. After `fork()`, the parent reads 100 bytes from an inherited fd. Where does the child's next read on that fd start, and why?
2. Explain the difference between `> file 2>&1` and `2>&1 > file`, in terms of fd-table operations applied left to right.
3. Your server logs `EMFILE`. What two measurements distinguish "limit too low for legitimate load" from "fd leak," and what is the remedy for each?
4. A program's stderr messages arrive but its final stdout output vanishes when the program crashes mid-run. What mechanism explains this, and is it kernel or library behavior?
5. Why does `O_CLOEXEC` exist when you could just call `close()` before `execve()`?

<details><summary>Answers</summary>

1. At byte 100. Fork copies the fd table, but both fds point to the same open-file description, which holds the single shared file offset.
2. `> file 2>&1`: fd 1 is dup2'd to the file first, then fd 2 is dup2'd from fd 1 — both go to the file. `2>&1 > file`: fd 2 first copies fd 1's current target (the terminal), then fd 1 alone is redirected to the file — stderr stays on the terminal.
3. Measure fd count against the soft limit, twice, some interval apart. Flat count pinned at the limit under legitimate load → raise `RLIMIT_NOFILE` (e.g., systemd `LimitNOFILE=`) and document why. Growing count at steady workload → a leak; find the code path that opens without closing (usually an error/early-return path) and fix every exit path.
4. Stdout is fully buffered when not attached to a terminal (C stdio convention); the crash discards the unflushed buffer. Stderr is unbuffered, so its writes reached the kernel immediately. Library behavior, not kernel.
5. `close()` before exec has race and coverage problems — in multithreaded programs another thread can open (and a concurrently forked child inherit) an fd between open and close, and you must remember every fd on every path. `O_CLOEXEC` marks the fd atomically at open time and the kernel closes it inside the exec path itself.

</details>

---

## TL;DR

- An fd is a small integer index into a per-process table; the resource lives in the kernel. The fd is the coat-check ticket, never the coat.
- One interface — `read`/`write`/`close` — covers files, sockets, pipes, and terminals. That uniformity is what "everything is a file" means.
- Two levels: fd table slot → open-file description (offset + flags) → resource. Fds from `fork`/`dup2` share one description and therefore one offset.
- Every process starts with fd 0 (stdin), 1 (stdout), 2 (stderr). Stdout is library-buffered; stderr isn't — crash-time output loss lives here.
- Shell redirection and pipes are `dup2` calls on the child's fd table between `fork` and `exec`; the program can't tell.
- Fds survive `exec` by default — use `O_CLOEXEC` to keep children from inheriting sockets and lock files.
- Hitting the per-process limit → `EMFILE`; hitting the system-wide limit → `ENFILE` (rare).
- Diagnose with `ls /proc/PID/fd`, `lsof -p PID`, `ulimit -n`. Growing count at steady load = leak (fix code); flat count at the limit = legitimate demand (raise limit).
- Close on *every* exit path; after closing, forget the integer — slots get reused, and double-close kills unrelated resources.
