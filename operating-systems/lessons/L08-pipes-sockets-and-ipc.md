# Pipes, Sockets, and Inter-Process Communication

> **Isolation is safety, IPC is the controlled opening**: once you have separate processes, every conversation between them is deliberate — and the mechanism you choose decides your throughput, your directionality, your failure modes, and how hard it is to stay correct.

**Tier:** Advanced  ·  **Lesson handle:** For a given multi-process design, a chosen IPC mechanism justified against alternatives, with a written plan for handling backpressure from a slow reader and partial reads/writes.

---

## Intuition

Imagine a building where every office is a locked room. That isolation is a feature — a bug in accounting cannot corrupt engineering's work. But the rooms still have to cooperate, and they have a small menu of options:

A **pneumatic tube** drilled through the wall between two specific rooms: one-directional, only those two rooms can use it, fixed volume — if the receiver isn't pulling capsules out fast enough, the sender eventually has to stop pushing. This is the **anonymous pipe**: a byte stream with no message boundaries, a finite buffer, usable only by processes that were built together (related by fork).

A **labeled slot in the hallway wall** that any room can push into or pull from, because it has a name everyone can find. This is the **named pipe (FIFO)** — same mechanics as the tube, but strangers can use it.

A **two-way intercom** — dial a number, someone answers, and both sides talk and listen simultaneously, within the building or across the city. This is the **socket**: a Unix domain socket for same-machine conversations, a network socket for cross-host ones.

A **shared whiteboard** both parties can read and write at any time — the fastest channel possible, no copying through the kernel. But you cannot both write at once, or you get gibberish: someone has to hold the marker (a mutex or semaphore) first. This is **shared memory**.

A **doorbell** — it makes noise, everyone knows it rang, but it carries no message. That is the **signal**, covered in depth in Rung 7; here it is the bottom of the IPC spectrum: zero payload, pure notification.

These five mechanisms are not interchangeable. They sit on a spectrum, and choosing badly is a common source of performance problems, deadlocks, and operational pain. The rest of this lesson makes you fluent in that choice.

---

## What's actually happening

### Anonymous pipes

A pipe is created with a single system call — `pipe()` — which returns two file descriptors: a read end and a write end. **A pipe is just two file descriptors pointing into a kernel buffer.** When the writer calls `write()` on the write end, bytes go into that buffer; when the reader calls `read()` on the read end, bytes come out. The fd machinery from Rung 5 is exactly what's at work — pipes are not a separate concept, they are a use of the fd table with a kernel buffer as the backing resource.

Anonymous pipes only work between **related processes** — a process and its children, or siblings spawned by the same parent — because the only way to share the two file descriptors is inheritance across `fork()`. The parent creates the pipe, gets back fd 3 (read) and fd 4 (write), forks, and the child inherits copies of both. Each side then closes the end it does not intend to use: if the parent is the writer, it closes fd 3 and the child closes fd 4. Now you have a clean one-way channel.

The buffer is finite. On Linux the default pipe capacity is 64 KB, though this is a kernel-tunable detail. The important principle is that **the buffer is bounded**: if the writer fills it and the reader has not drained it, the next `write()` blocks until space is available. This is backpressure in its simplest, most mechanical form — the kernel enforces it for you.

When the reader closes its end, the next `write()` delivers a `SIGPIPE` signal to the writer and, if the signal is caught or ignored, `write()` returns `-1` with `errno` set to `EPIPE`. This is the broken-pipe situation: writing into a tube where nobody is listening. Either handle `SIGPIPE` or suppress it and check the `write()` return value (Rung 7 covered signal handling).

> **Common misconception:** closing *your* copy of the write end is enough to signal EOF. It isn't — the reader sees EOF only when **every** fd referring to the write end, in every process, is closed. One forgotten inherited fd keeps the pipe "open" forever (see Pitfall 6).

### Named pipes (FIFOs)

A FIFO is created with `mkfifo` (shell command or system call) and appears in the filesystem as a special file — `ls -l` shows a `p` in the type field. Any process with permission to open that path can participate, regardless of ancestry. Once both ends are open, kernel behavior is identical to an anonymous pipe: one-directional byte stream, finite buffer, same backpressure.

The filesystem appearance is both the strength and the constraint. The strength is discoverability — you can wire together processes that know nothing about each other at fork time. The constraint is that FIFOs are still one-directional: bidirectional communication needs two FIFOs, which gets awkward for request/response protocols. This is why sockets largely replaced FIFOs for anything more complex than a simple producer-consumer.

One behavioral detail: a blocking `open()` on a FIFO **waits until both ends are open**. If you open the read end and no writer is present yet, your process waits — the source of FIFO-related hangs when one side of a pair fails to start.

### How shell pipelines actually wire up

The shell pipeline `a | b | c` is a concrete example of all of the above. When you run it, the shell:

1. Calls `pipe()` to create pipe₁ (write end → fd4, read end → fd3).
2. Calls `pipe()` to create pipe₂ (write end → fd6, read end → fd5).
3. Forks process A. Inside A's child:
   - Duplicates pipe₁'s write end onto fd 1 (so A's stdout goes into pipe₁; fd 0 stays pointed at the terminal).
   - Closes the raw pipe fds (fd3, fd4, fd5, fd6 — only fd 1 matters now).
   - Calls `execve("a", ...)`.
4. Forks process B. Inside B's child:
   - Duplicates pipe₁'s read end onto fd 0 (so B's stdin reads from pipe₁).
   - Duplicates pipe₂'s write end onto fd 1 (so B's stdout goes into pipe₂).
   - Closes raw pipe fds.
   - Calls `execve("b", ...)`.
5. Forks process C. Inside C's child:
   - Duplicates pipe₂'s read end onto fd 0.
   - Leaves fd 1 pointing at the terminal.
   - Calls `execve("c", ...)`.
6. The shell parent closes all the pipe fds it inherited and waits.

```mermaid
flowchart LR
    T1[terminal] -->|fd 0| A[process a]
    A -->|fd 1| P1([pipe 1<br/>kernel buffer])
    P1 -->|fd 0| B[process b]
    B -->|fd 1| P2([pipe 2<br/>kernel buffer])
    P2 -->|fd 0| C[process c]
    C -->|fd 1| T2[terminal]
```

**A shell pipeline is just fd 0/1 of each process rewired onto kernel pipe buffers — the programs themselves never know.**

The `dup2()` call is the key move — it rewires the fd table entry so the standard fd numbers (0, 1) point at the pipe instead of the terminal. Programs A, B, and C just read stdin and write stdout; the shell's wiring is invisible to them, which is exactly the composability Unix pipelines are famous for. This is a direct callback to Rung 5's fd table and Rung 7's `fork`/`exec` model: pipelines are not magic, they are `pipe` + `fork` + `dup2` + `exec` applied to a chain.

### Unix domain sockets

A Unix domain socket (also called a local or IPC socket) lives at a path in the filesystem — for example `/var/run/docker.sock` or `/tmp/myapp.sock`. The API is essentially identical to network socket programming: `socket()`, `bind()` to a path, `listen()`, `accept()`, then `read()`/`write()` (or `send()`/`recv()`) on the connection fd.

The critical differences from a pipe:

**Bidirectional.** One connection supports both directions simultaneously — no second channel needed.

**Connection-oriented or connectionless.** `SOCK_STREAM` gives a reliable ordered byte stream (like TCP, but local); `SOCK_DGRAM` gives message-oriented delivery (like UDP, but local and reliable within a machine). Stream is more common.

**Unrelated processes.** Any process with filesystem permission to open the socket path can connect. No shared ancestry required.

**Same read/write semantics as network sockets.** Same framing problem, same partial read/write behavior, same mental model. Learning Unix sockets prepares you for network programming almost completely — Rung 9 (I/O models, epoll, event loops) applies equally to both because, at the fd level, they are the same thing.

Unix domain sockets are everywhere in practice. PostgreSQL listens on one by default — a local `psql` or libpq connection with no host specified goes through the socket file in `/tmp` or `/var/run/postgresql/`, skipping the TCP stack (drivers that dial `localhost:5432` over TCP, like JDBC, still use TCP). Docker's daemon exposes its entire API over `/var/run/docker.sock`. `systemd` manages service activation via sockets.

The performance advantage over TCP loopback is real but usually not the primary reason to choose Unix sockets — the primary reason is that they are strictly local, which is a security property. A Unix socket respects filesystem permissions; a TCP port is open to anything that can reach the machine's network interface.

### Network sockets

Network sockets share the entire API surface with Unix domain sockets. The differences are the address family (`AF_INET`/`AF_INET6` instead of `AF_UNIX`) and that the transport goes through the TCP or UDP stack. For two processes on the same machine, network sockets are almost always the wrong choice: they impose TCP/IP overhead, bind a port other machines might reach, and complicate firewall and security reasoning.

The reason to know them in the IPC context is that your application talks to databases, caches, and message queues over network sockets — and a Redis connection, a Postgres connection, and an HTTP call all use the same socket API as your local IPC channels. You only have to learn one read/write loop, one framing strategy, and one backpressure model.

### Shared memory

Shared memory is the fastest IPC mechanism because it involves **zero copies**. With a pipe or socket, data is copied from the writer's buffer into the kernel, then from the kernel into the reader's buffer — two copies per message. With shared memory, both processes map the same physical pages into their virtual address spaces: a write by process A is instantly visible to process B — no syscall, no copy, just a regular memory store.

The cost is that the kernel provides no synchronization. If process A is writing a multi-field structure and process B reads halfway through, B sees a torn state — some fields from before the write, some from after. The standard coordination tools are **mutexes and semaphores**, which can themselves live in shared memory so both processes can acquire and release them.

Shared memory suits high-throughput, low-latency exchange between processes under the same administrative control — a video pipeline, a game engine splitting work, a database buffer pool shared between workers. It is inappropriate when the processes have different trust levels (a bug in one can corrupt the shared region and take down the other), or when message boundaries matter more than throughput.

Getting shared memory right in production is harder than it looks: mutex protocols, crash recovery (what happens to a locked mutex when its holder dies?), and correct memory ordering all require care. For most application-level IPC, the overhead of a Unix socket is negligible and the safety margin is much larger.

### Signals as IPC

Signals (Rung 7) are the degenerate case of IPC: no data beyond the signal number. `SIGTERM` means "please stop," `SIGHUP` means "reload your configuration," `SIGUSR1`/`SIGUSR2` are application-defined. Signals are appropriate for pure notifications and wildly inappropriate for anything resembling a message — delivery is asynchronous and handlers have severe constraints on what they can safely do.

### The IPC spectrum

Hold the mechanisms as a spectrum rather than a list:

| Mechanism | Direction | Scope | Copies | Synchronization | Complexity |
|---|---|---|---|---|---|
| Signal | one-way, no data | same host | 0 | none needed | low |
| Pipe / FIFO | one-way stream | same host | 2 | kernel-managed via buffer | low |
| Unix domain socket | bidirectional stream/dgram | same host | 2 | kernel-managed | medium |
| Network socket | bidirectional stream/dgram | cross-host | 2+ | kernel-managed | medium |
| Shared memory | read/write | same host | 0 | manual (mutex/semaphore) | high |

Moving right buys throughput and flexibility; it costs simplicity and safety. Pipes and FIFOs are the right starting point for any new producer-consumer design; move rightward only with a concrete reason.

```mermaid
flowchart TD
    Q1{Data to transfer,<br/>or pure notification?} -->|notification only| SIG[Signal]
    Q1 -->|data| Q2{Cross-host?}
    Q2 -->|yes| NET[Network socket]
    Q2 -->|same host| Q3{Bidirectional or<br/>request/response?}
    Q3 -->|yes| UDS[Unix domain socket]
    Q3 -->|one-way stream| Q4{Related processes?}
    Q4 -->|yes| PIPE[Anonymous pipe]
    Q4 -->|no| FIFO[Named pipe / FIFO]
    UDS -.->|profiled: copies are<br/>the bottleneck AND<br/>you own both processes| SHM[Shared memory<br/>+ mutex/semaphore]
```

**Decision rule: start at signal/pipe, escalate only when directionality, ancestry, host boundary, or measured throughput forces you rightward.**

---

### Backpressure: finite buffers are not a bug

Every buffered IPC channel eventually fills up if the writer is faster than the reader. What happens then is not an error — it is **flow control**, and it is a feature.

With a blocking pipe or socket, `write()` blocks the writer until the reader drains enough buffer. The whole pipeline slows to the pace of its slowest stage. This is correct and safe: it prevents the writer from consuming unbounded memory queuing data the reader will never catch up on.

> **Common misconception:** a blocked `write()` means something is wrong. It means the system is working — the kernel is applying flow control. The bug, when there is one, is in a design that lets both sides block on each other.

The danger is creating a situation where both sides wait on each other. Classic pipe deadlock: process A has filled pipe₁ and blocks writing more. Process B is blocked writing to pipe₂. A cannot drain pipe₂ because it is stuck in `write()`; B cannot drain pipe₁ for the same reason. Neither makes progress — silently. No error messages, just a frozen program.

```mermaid
sequenceDiagram
    participant A as Process A
    participant P1 as pipe 1 (full)
    participant P2 as pipe 2 (full)
    participant B as Process B
    A->>P1: write() — blocks, buffer full
    B->>P2: write() — blocks, buffer full
    Note over A,P2: A can't read pipe 2 (stuck in write)
    Note over P1,B: B can't read pipe 1 (stuck in write)
    Note over A,B: Deadlock — no error, no progress
```

**Two full pipes plus two blocked writers equals a silent deadlock: each side is waiting for a drain the other can never perform.**

The pattern that prevents most pipe deadlocks: **never write a large amount to one pipe while holding off on reading from another.** In a parent-child design with two pipes, use `select`/`poll` (Rung 9) to interleave reads and writes, or put the read loop and write loop in separate threads so neither blocks the other.

With non-blocking I/O (more in Rung 9), `write()` returns `EAGAIN` when the buffer is full instead of blocking. Backpressure becomes your problem explicitly: you must decide whether to retry, buffer the data yourself, or drop it. Non-blocking I/O gives you control; it does not remove the backpressure.

---

### Partial reads and partial writes: streams have no message boundaries

This is one of the most common sources of subtle bugs in networked and IPC code. A stream (pipe, TCP socket, Unix domain socket in `SOCK_STREAM` mode) is a **byte stream with no inherent message boundaries**. The kernel makes no guarantee that a single `write()` results in a single `read()` returning the same bytes.

> **Common misconception:** "one `write()` on my side arrives as one `read()` on the other side." It often does in small local tests — which is exactly why the bug ships. Under load, large messages, or a slow link, writes split and reads coalesce.

**Partial write**: you call `write(fd, buf, 1000)` and it returns 400 — it accepted 400 bytes and will accept the rest later. This is allowed behavior, especially with non-blocking I/O. You must loop:

```c
ssize_t write_all(int fd, const char *buf, size_t len) {
    size_t written = 0;
    while (written < len) {
        ssize_t n = write(fd, buf + written, len - written);
        if (n < 0) {
            if (errno == EINTR) continue;   // interrupted by signal, retry
            return -1;                       // real error
        }
        written += n;
    }
    return written;
}
```

**Partial read**: you call `read(fd, buf, 1000)` and it returns 400 — the other 600 bytes are still in flight or not yet written. You must loop, accumulating bytes until you have a complete logical message. But the stream never tells you when a message is complete. **You must frame your own messages.**

Message framing strategies:

1. **Length-prefix framing**: prefix every message with a fixed-size integer stating the body length. Reader reads the header, then exactly that many bytes. Simple and efficient; used in many binary protocols.

2. **Delimiter framing**: separate messages with a known byte sequence (newline, null byte, `\r\n`). Reader accumulates bytes until it sees the delimiter. Simple for text protocols; fragile if the delimiter can appear in content (requires escaping).

3. **Fixed-size messages**: every message is exactly N bytes. Simple, but inflexible.

4. **Self-describing format**: the message encodes its own length in a parseable way — HTTP's `Content-Length:` header, for example. Powerful but requires parsing before you know how much to read.

The absence of framing is a category of bug: a prototype works because test messages are small and arrive in single reads, then under load the parser sees half a message and misinterprets it. Always frame.

---

## The workflow (copy this)

Use this process whenever you are designing a multi-process system and need to choose and correctly implement an IPC mechanism.

**Step 1: Characterize the communication.**
Answer: Is it one-directional or bidirectional? Between related processes (parent/child) or unrelated ones? Does it need to cross a network? Request/response, streaming, or notification-only? Approximate message rate and size?

**Step 2: Narrow the mechanism using the spectrum.**
- Pure notification, no data: signal.
- One-directional stream between related processes or simple producer-consumer: pipe.
- One-directional stream between unrelated processes: FIFO.
- Bidirectional, same host, any two processes: Unix domain socket.
- Bidirectional, possibly cross-host: network socket.
- Extreme throughput, zero-copy critical, you own both processes: shared memory + synchronization primitive.

**Step 3: Write down the justification.**
State why you chose this mechanism and why you rejected the obvious alternatives. This forces you to have a reason and documents the decision.

**Step 4: Design your framing strategy.**
If using a stream (pipe, FIFO, or SOCK_STREAM socket), decide how you will delimit messages and write down the wire format. If using a datagram socket, note the maximum message size constraint.

**Step 5: Plan your read loop.**
Sketch the read loop in pseudocode: accumulate bytes into a buffer until you have a complete frame, then dispatch it. Explicitly handle `read()` returning fewer bytes than expected.

**Step 6: Plan your write loop.**
Sketch the write loop, retrying on partial writes and `EINTR`.

**Step 7: Plan your backpressure response.**
What happens when the reader is slow? Blocking I/O: the writer blocks — is that acceptable? Could it deadlock? Non-blocking I/O: on `EAGAIN`, will you buffer, drop, or apply backpressure upstream?

**Step 8: Plan your teardown.**
What happens when one side closes? Ensure the other side handles `EOF` (`read()` returning 0) and `EPIPE`/`SIGPIPE` cleanly. Define a shutdown sequence if you need graceful drain.

---

## Produce the artifact

For a given multi-process design, fill in this decision matrix and append the two checklists.

```
# IPC Decision Record

## System: <name>
## Date: <date>

## Communication characteristics
- Direction: [ ] one-way  [ ] bidirectional
- Process relationship: [ ] parent/child  [ ] unrelated
- Scope: [ ] same host  [ ] cross-host
- Pattern: [ ] streaming  [ ] request/response  [ ] notification
- Approx message rate: ___________
- Approx message size: ___________

## Chosen mechanism
<pipe | FIFO | Unix domain socket | network socket | shared memory | signal>

## Justification
<Why this mechanism is appropriate for the characteristics above.>

## Rejected alternatives and why
- <Alternative 1>: <why rejected>
- <Alternative 2>: <why rejected>

## Framing strategy
<length-prefix (N bytes) | delimiter (<byte sequence>) | fixed-size (N bytes) | n/a (notification/datagram)>

Wire format sketch:
  [header: 4 bytes, big-endian uint32 body length]
  [body: N bytes of <encoding>]

---

## Read/write loop checklist

### Read loop
- [ ] Loop until buffer holds a full frame (length-prefix header then body)
- [ ] Handle read() returning 0 (EOF — other side closed)
- [ ] Handle read() returning -1, errno == EINTR (retry)
- [ ] Handle read() returning -1, other errno (log + close)
- [ ] Dispatch complete frame, advance buffer pointer, loop

### Write loop
- [ ] Loop until all bytes accepted
- [ ] Handle write() returning -1, errno == EINTR (retry)
- [ ] Handle write() returning -1, errno == EAGAIN (non-blocking: pause + retry or queue)
- [ ] Handle write() returning -1, errno == EPIPE (reader gone: log + close)
- [ ] Handle write() returning -1, other errno (log + close)

---

## Backpressure plan

- Blocking I/O chosen: [ ] Yes  [ ] No
  - If yes: can the writer blocking cause a deadlock? [ ] No (single pipe)  [ ] Possible (two pipes between same pair) → mitigate by: ___________
- Non-blocking I/O chosen: [ ] Yes  [ ] No
  - If yes: on EAGAIN, action is: [ ] buffer locally (max size: ___)  [ ] drop + log  [ ] backpressure upstream via: ___________

## Teardown sequence
1. Writer signals completion: <method: close write end | sentinel message>
2. Reader drains remaining bytes until EOF
3. Reader closes its fd
4. Writer handles SIGPIPE or EPIPE if reader exits first
5. Both sides: close all inherited pipe/socket fds that are not in use
```

---

## Pitfalls

**Pitfall 1: Assuming one read equals one logical message.**
The tell: your code does `n = read(fd, buf, sizeof(buf))` and immediately treats `buf[0..n-1]` as a complete message. Works in tests with small messages and a fast loopback; breaks silently under load when a message spans multiple reads.
Fix: implement a frame accumulator. Never hand data to the parser until you hold a full frame. Length-prefix framing gives you the target byte count.

**Pitfall 2: Deadlock from a full pipe when both sides refuse to drain.**
The tell: your program freezes silently. `strace -p <pid>` on both processes shows both blocked in `write()`. Both pipes between the two processes are full.
Fix: never issue a large write to one pipe while ignoring reads from the pipe coming the opposite direction. Use `select`/`poll` to interleave reads and writes, or separate reader and writer threads.

**Pitfall 3: SIGPIPE crash when the reader exits early.**
The tell: your writer exits with "broken pipe" or terminates with no error message at all (default `SIGPIPE` action is termination). The reader closed the pipe before the writer finished.
Fix: install `signal(SIGPIPE, SIG_IGN)` at startup, or use the `MSG_NOSIGNAL` flag on `send()`. Then check every `write()`/`send()` return value for `EPIPE`. Silently ignoring `EPIPE` is often correct (the reader is gone; stop writing), but crashing on it is never correct in a server.

**Pitfall 4: Choosing shared memory and forgetting synchronization.**
The tell: intermittent, hard-to-reproduce corruption — values occasionally wrong, counters skip, strings truncated. The bug disappears under a debugger because the debugger changes timing.
Fix: protect every access to the shared region with a mutex or semaphore — including reads, if the writer might be writing concurrently — and use memory ordering primitives appropriate to your platform. If you cannot confidently reason about the synchronization protocol, use a socket and accept the copy overhead. The zero-copy gain only matters if profiling shows the copy is actually your bottleneck.

**Pitfall 5: Using a TCP loopback socket when a Unix domain socket is available.**
The tell: same-host IPC over `127.0.0.1:someport`. No functional problem, but you pay for the TCP handshake and stack overhead, and you have opened a port that (depending on firewall configuration) might be reachable by other machines.
Fix: for same-host communication, use a Unix domain socket at a path under `/var/run/` or `/tmp/`. Nearly identical API, better performance, no exposed port, filesystem-permission access control.

**Pitfall 6: Leaking the pipe fds you did not close after dup2.**
The tell: a child holds an unused copy of the pipe's write end. When the intended writer finishes and closes its write end, the reader never sees EOF — the kernel still counts the child's copy as a live write end. The reader blocks forever.
Fix: after `dup2(pipe_write_end, STDOUT_FILENO)`, immediately close the original `pipe_write_end`. Close all inherited pipe fds a process does not intend to use. The rule: every open fd counts as a live reference; all write ends must be closed before the reader sees EOF.

---

## Terms used

- **Inter-process communication (IPC)**: the set of mechanisms by which separate processes exchange data or coordinate, since they cannot share memory directly by default.

- **Anonymous pipe**: a one-directional byte-stream channel between related processes, created with `pipe()`, accessible only via inherited file descriptors and existing only for the lifetime of those descriptors.

- **Named pipe (FIFO)**: a pipe with a filesystem path, allowing unrelated processes to communicate by opening the same named file. Behavior once open is identical to an anonymous pipe.

- **Unix domain socket**: a socket that uses a filesystem path as its address instead of an IP/port, supporting bidirectional stream or datagram communication between processes on the same host, with filesystem-permission access control.

- **Network socket**: a socket addressed by IP address and port number, supporting communication across host boundaries via TCP or UDP.

- **Shared memory**: a region of physical memory mapped into the address spaces of two or more processes simultaneously, enabling zero-copy data exchange at the cost of requiring manual synchronization.

- **Semaphore / mutex**: synchronization primitives used to coordinate access to shared resources. A mutex enforces mutual exclusion (only one holder at a time). A semaphore generalizes this to an integer count, used for signaling or rate-limiting.

- **Backpressure**: the slowing of a producer when the consumer cannot keep up, enforced by finite buffers — a form of flow control that prevents unbounded memory growth.

- **Partial read / partial write**: the condition where `read()` or `write()` returns fewer bytes than requested. Normal and allowed by the specification; code must loop to completion.

- **Message framing**: the protocol-level convention that distinguishes where one logical message ends and the next begins in a byte stream, since the stream itself has no inherent boundaries. Common strategies: length-prefix, delimiter, fixed size.

- **Blocking I/O**: the default mode in which `read()` or `write()` does not return until data is available or space is available in the buffer, suspending the calling process in the meantime.

- **Non-blocking I/O**: a mode (set via `O_NONBLOCK` on the fd) in which `read()` and `write()` return immediately with `EAGAIN`/`EWOULDBLOCK` if the operation would block, allowing the caller to do other work and try again later.

- **SIGPIPE**: the signal delivered to a process that calls `write()` on a pipe or socket whose read end has been closed. Default action is process termination. Should be caught or ignored and replaced with explicit `EPIPE` error handling.

- **EPIPE**: the `errno` value returned by `write()` when the read end of a pipe or socket is closed and `SIGPIPE` has been suppressed or caught.

- **EAGAIN / EWOULDBLOCK**: the `errno` value returned by `read()` or `write()` on a non-blocking fd when the operation cannot proceed without blocking. Means "try again later," not "error."

- **File descriptor**: a small non-negative integer representing an open file, socket, pipe, or other I/O resource in the per-process file descriptor table. The universal handle for I/O in Unix.

- **dup2**: the system call `dup2(oldfd, newfd)` that makes `newfd` refer to the same open file description as `oldfd`, atomically closing `newfd` first if it was open. The mechanism by which shells rewire stdin and stdout to pipe ends before exec.

- **fork**: the system call that creates a child process as a copy of the calling process, inheriting all file descriptors. The child begins execution after the `fork()` return.

- **execve**: the system call that replaces the current process's program image with a new executable, preserving open file descriptors (unless they are marked close-on-exec).

- **Pipe (shell `|`)**: the shell's pipeline operator, implemented internally as `pipe()` + `fork()` + `dup2()` + `execve()` for each stage.

- **Redirection**: the shell mechanism that rewires a process's standard file descriptors to files or pipes before exec, implemented with `open()` and `dup2()`.

- **Signal**: an asynchronous notification delivered to a process, carrying only a signal number and no additional data. Used as the lowest-bandwidth IPC mechanism for pure notification.

---

## Going deeper

**Read:**
- The `pipe(7)` and `unix(7)` manual pages on Linux are unusually readable and cover the exact semantics of buffer sizes, atomicity guarantees, and the O_NONBLOCK interaction.
- W. Richard Stevens's *Unix Network Programming Volume 2: Interprocess Communications* covers every mechanism in this lesson in rigorous depth, including the shared-memory and semaphore APIs.
- The source code of any shell (dash is short enough to be readable) shows the exact `fork`/`dup2`/`exec` sequence for pipeline construction.

**Practice:**
- Build a two-stage pipeline manually in C or Go without using the shell: create a pipe, fork twice, dup2 the fds, exec two programs. Verify the output.
- Implement a length-prefix framing layer over a Unix domain socket: a server echoes messages back; a client sends messages of varying sizes; verify no data is ever lost or split across frame boundaries.
- Create the classic deadlock: two processes, two pipes, each writing first and reading second with blocking I/O. Observe the hang. Fix it with `select` or threads.

**Bridge to Rung 9 — I/O models and event loops:**
You now have processes communicating over file descriptors. The next question: what does a server do when it must hold open connections to thousands of clients at once? It cannot afford a thread per connection, and it cannot block on any single `read()`. The solution is readiness multiplexing — `select`, `poll`, `epoll`, `kqueue` — which let one thread ask the kernel "which of these fds has data ready?" and wake only when something is actionable. That is the engine underneath every event loop from Node.js to Nginx. Rung 9 picks up exactly here.

---

## Check yourself

1. Why can anonymous pipes only connect related processes, and what exact mechanism shares the channel between them?
2. Walk through what the shell does — syscall by syscall — to wire up `a | b`. Why do the programs themselves not need to know they're in a pipeline?
3. A writer fills a pipe's buffer and its `write()` blocks. Is this a bug? When does the same situation become a deadlock?
4. Your `read()` returns 400 bytes when the sender wrote a 1000-byte message. What happened, and what must your protocol provide so the reader knows when a message is complete?
5. Two processes on the same host need bidirectional request/response. Rank pipe, FIFO, Unix domain socket, TCP loopback, and shared memory for this job, and justify the top choice.

<details><summary>Answers</summary>

1. The pipe's two ends exist only as file descriptors, and the only way another process can obtain them is by inheriting copies across `fork()`. No path, no name — so only a common ancestor can distribute the fds.
2. `pipe()` to create the kernel buffer; `fork()` for each child; in each child, `dup2()` the appropriate pipe end onto fd 0 or fd 1, close the raw pipe fds, then `execve()`. The programs just read stdin and write stdout — the fd table was rewired before exec, so the plumbing is invisible to them.
3. Not a bug — it is kernel-enforced backpressure (flow control) that stops the writer from outrunning the reader. It becomes a deadlock when two processes have two full pipes between them and both are blocked in `write()`, so neither can ever drain the other. Prevent it with `select`/`poll` interleaving or separate read/write threads.
4. A partial read: streams have no message boundaries, so the kernel may deliver a `write()`'s bytes across multiple `read()`s (and coalesce multiple writes into one read). The protocol must frame messages — length-prefix, delimiter, fixed size, or self-describing — and the reader must accumulate bytes until a full frame is held.
5. Unix domain socket wins: bidirectional on one connection (pipe/FIFO would need two one-way channels), no exposed port or TCP overhead (unlike loopback), kernel-managed synchronization and filesystem-permission access control (unlike shared memory, which is fastest but demands manual synchronization and mutual trust).

</details>

---

## TL;DR

- IPC mechanisms form a spectrum: signal (notification only) → pipe/FIFO (one-way stream) → Unix domain socket (bidirectional, same host) → network socket (cross-host) → shared memory (zero-copy, manual sync). Rightward buys throughput, costs safety.
- A pipe is two fds over a bounded kernel buffer; anonymous pipes require fork-inherited fds, FIFOs add a filesystem name so strangers can connect.
- Shell pipelines are `pipe` + `fork` + `dup2` + `exec` — programs never know their stdin/stdout are pipes.
- A full buffer blocking the writer is backpressure, not a bug; two full pipes with both sides blocked in `write()` is a silent deadlock — interleave with `select`/`poll` or use threads.
- Streams have no message boundaries: `read()`/`write()` may be partial, so loop to completion and always frame messages (length-prefix is the default choice).
- EOF reaches the reader only when *every* write-end fd in every process is closed — close unused inherited fds after `dup2`.
- Writing to a closed read end raises `SIGPIPE` (default: kills you); ignore it and handle `EPIPE` from `write()` explicitly.
- Same-host IPC: prefer a Unix domain socket over TCP loopback — same API, faster, no exposed port, filesystem permissions.
- Shared memory is fastest but the kernel gives no synchronization; use it only if you own both processes and profiling proves copies are the bottleneck.
- Signals carry no payload — use them for notification only, never for data.
