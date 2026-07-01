# Pipes, Sockets, and Inter-Process Communication

> **Isolation is safety, IPC is the controlled opening**: once you have separate processes, every conversation between them is deliberate — and the mechanism you choose decides your throughput, your directionality, your failure modes, and how hard it is to stay correct.

**Tier:** Advanced  ·  **Lesson handle:** For a given multi-process design, a chosen IPC mechanism justified against alternatives, with a written plan for handling backpressure from a slow reader and partial reads/writes.

---

## Intuition

Imagine a building where every office is a locked room. No one can wander in uninvited. That isolation is a feature — it means a bug in accounting cannot corrupt engineering's work. But the rooms still have to cooperate. People need to pass things around. They have a small menu of options, and each one comes with different trade-offs.

The first option is a **pneumatic tube** drilled through the wall between two specific rooms. You stuff a message capsule in one end and it pops out the other. The tube is one-directional, only the two rooms it connects can use it, and the tube has a fixed volume — if the receiver isn't pulling capsules out fast enough, the sender eventually has to stop pushing. This is the **anonymous pipe**. It exists only for the duration of the connection between two rooms that were built together (related processes), carries a pure stream of bytes with no inherent message boundaries, and its buffer is finite.

The second option is a **labeled slot in the hallway wall** — a FIFO that any room can push into or pull from, because it has a name that everyone can find. This is the **named pipe (FIFO)**. It behaves exactly like the pneumatic tube except strangers who have never met can use it.

The third option is a **two-way intercom** — you dial a number, someone answers, and you can both talk and listen simultaneously. You can call rooms in your own building or, with a different kind of intercom, rooms in other buildings across the city. This is the **socket**: a Unix domain socket for same-machine conversations, a network socket for cross-host ones.

The fourth option is a **shared whiteboard** in the center of the room. Both parties can read and write it at any time, making it the fastest channel possible — no copying through the kernel, just direct memory access. But there is a strict rule: you cannot both write at the same time, or you get gibberish. Someone has to hold the marker (a mutex or semaphore) before touching the board. This is **shared memory**.

The fifth option is a **doorbell** — it makes noise, everyone knows it rang, but it carries no message. That is the **signal**, covered in depth in Rung 7, and it appears here as the bottom of the IPC spectrum: zero payload, pure notification.

These five mechanisms are not interchangeable. They sit on a spectrum from tiny to fast, and choosing badly is a common source of performance problems, deadlocks, and operational pain. The rest of this lesson makes you fluent in that choice.

---

## What's actually happening

### Anonymous pipes

A pipe is created with a single system call — `pipe()` — which returns two file descriptors: a read end and a write end. This is important: **a pipe is just two file descriptors pointing into a kernel buffer**. The buffer lives in kernel memory. When the writer calls `write()` on the write end, bytes go into that buffer. When the reader calls `read()` on the read end, bytes come out. The file descriptor machinery from Rung 5 is exactly what's at work here — pipes are not a separate concept, they are a use of the fd table with a kernel ring buffer as the backing resource.

Anonymous pipes have a strict constraint: they only work between **related processes** — a process and its children, or siblings spawned by the same parent. That is because the only way to share the two file descriptors is by inheriting them across a `fork()`. The parent creates the pipe, gets back fd 3 (read) and fd 4 (write), forks a child, and the child inherits copies of both. At that point both parent and child hold both ends. Each side should close the end it does not intend to use. If the parent is the writer, it closes fd 3 (read end) and the child closes fd 4 (write end). Now you have a clean one-way channel.

The buffer is finite. On Linux the default pipe buffer capacity is 64 KB, though this is a kernel-tunable detail that can vary. The important principle is that **the buffer is bounded**. If the writer fills the buffer and the reader has not drained it, the next `write()` call on the writer blocks. The writer is paused until space is available. This is backpressure in its simplest, most mechanical form — the kernel enforces it for you.

What happens when the reader closes its end? The next `write()` by the writer fails with a `SIGPIPE` signal and, if the signal is caught or ignored, the `write()` call returns `-1` with `errno` set to `EPIPE`. This is the broken-pipe situation: writing into a tube where nobody is listening. You should handle this deliberately. Rung 7 covered signal handling; here the lesson is that you should either handle `SIGPIPE` or suppress it and check the `write()` return value.

### Named pipes (FIFOs)

A FIFO is created with `mkfifo`, either as a shell command or via the `mkfifo()` system call. It appears in the filesystem as a special file — `ls -l` shows a `p` in the type field. Any process that can open that path can participate, regardless of ancestry. The kernel behavior once both ends are open is identical to an anonymous pipe: one-directional byte stream, finite buffer, same backpressure mechanics.

The filesystem appearance is both the strength and the constraint. The strength is discoverability — you can wire together processes that know nothing about each other at fork time. The constraint is that FIFOs are still one-directional: to communicate in both directions you need two FIFOs. This gets awkward quickly for request/response protocols, which is why sockets largely replaced FIFOs for anything more complex than a simple producer-consumer.

An important behavioral detail: an `open()` call on a FIFO **blocks** until both ends are open. If you open the read end and no writer is present yet, your process waits. This can surprise you in scripts, and it is the source of FIFO-related hangs when one side of a pair fails to start.

### How shell pipelines actually wire up

The shell pipeline `a | b | c` is a concrete example of all of the above. Understanding exactly what the shell does demystifies pipelines permanently.

When you run `a | b | c`, the shell:

1. Calls `pipe()` to create pipe₁ (write end → fd4, read end → fd3).
2. Calls `pipe()` to create pipe₂ (write end → fd6, read end → fd5).
3. Forks process A. Inside A's child:
   - Closes its stdin (fd 0).
   - Duplicates pipe₁'s write end onto fd 1 (so A's stdout goes into pipe₁).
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

The `dup2()` call is the key move — it rewires the fd table entry so the standard fd numbers (0, 1) point at the pipe instead of the terminal. Programs A, B, and C never know they are connected to pipes. They just read from stdin and write to stdout. The shell's wiring is invisible to them, which is exactly the composability Unix pipelines are famous for.

This is a direct callback to Rung 5's fd table and Rung 7's `fork`/`exec` model. Shell pipelines are not magic; they are `fork` + `dup2` + `exec` applied to a chain.

### Unix domain sockets

A Unix domain socket (sometimes called a local socket or IPC socket) lives at a path in the filesystem — for example `/var/run/docker.sock` or `/tmp/myapp.sock`. The API is essentially identical to network socket programming: you call `socket()`, `bind()` to a path, `listen()`, `accept()` connections, and then `read()`/`write()` (or `send()`/`recv()`) on the resulting connection file descriptor.

The critical differences from a pipe are:

**Bidirectional.** One connection supports both directions simultaneously. You do not need two separate channels.

**Connection-oriented or connectionless.** You can use `SOCK_STREAM` for a reliable ordered byte stream (like TCP, but local) or `SOCK_DGRAM` for message-oriented delivery (like UDP, but local and reliable within a machine). The stream type is more common.

**Unrelated processes.** Any process with filesystem permission to open the socket path can connect. No shared ancestry required.

**Same read/write semantics as network sockets.** This means the same framing problem, the same partial read/write behavior, and — crucially — the same mental model. Learning Unix sockets prepares you for network programming almost completely. Rung 9 (I/O models, epoll, event loops) applies equally to Unix sockets and network sockets because, at the fd level, they are the same thing.

Unix domain sockets are extremely common in practice. PostgreSQL listens on one by default — when your application connects to `localhost:5432` with most drivers, the driver actually uses the socket file in `/tmp` or `/var/run/postgresql/` for a local connection, because it is faster (no TCP stack involved). Docker's daemon exposes its entire API over `/var/run/docker.sock`. `systemd` manages service activation via sockets. Container runtimes use them extensively for communication between components.

The performance advantage over TCP loopback is real but usually not the primary reason to choose Unix sockets — the primary reason is that they are strictly local, which is a security property. A Unix socket respects filesystem permissions. A TCP port is open to anything that can reach the machine's network interface.

### Network sockets

Network sockets share the entire API surface with Unix domain sockets. The difference is in the address family (`AF_INET` or `AF_INET6` instead of `AF_UNIX`) and that the transport crosses a network interface, going through the TCP or UDP stack. For IPC purposes — two processes on the same machine talking — network sockets are almost always the wrong choice compared to Unix domain sockets. They impose TCP/IP overhead, bind to a port that other machines might reach, and complicate firewall and security reasoning.

The reason to know them in the IPC context is that your application probably talks to databases, caches, message queues, and other services over network sockets. Understanding that a Redis connection, a Postgres connection, and an HTTP call all use the same socket API as your local IPC channels means you only have to learn one read/write loop, one framing strategy, and one backpressure model.

### Shared memory

Shared memory is the fastest IPC mechanism because it involves **zero copies**. With a pipe or socket, data is copied from the writer's buffer into the kernel, then from the kernel into the reader's buffer — two copies per message. With shared memory, both processes map the same physical memory pages into their respective virtual address spaces. A write by process A is instantly visible to process B — no syscall, no copy, just a regular memory store.

The cost is that the kernel provides no synchronization. You must coordinate access yourself. If process A is writing a multi-field data structure and process B reads halfway through the write, B sees a torn state — some fields from before the write, some from after. The standard tools for coordination are **mutexes and semaphores**, which can also live in shared memory so both processes can acquire and release them.

Shared memory is appropriate for high-throughput, low-latency data exchange between processes that are under the same administrative control — a video processing pipeline, a game engine splitting work across processes, a database's buffer pool shared between worker processes. It is inappropriate when the processes have different trust levels (a bug in one process can corrupt the shared region and crash or corrupt the other), or when message boundaries matter more than throughput.

Getting shared memory right in production code is harder than it looks. Mutex protocols, crash recovery (what happens to a locked mutex when a process holding it dies?), and correct memory ordering all require care. For most application-level IPC, the overhead of a Unix socket is negligible and the safety margin is much larger.

### Signals as IPC

Signals (covered in Rung 7) are the degenerate case of IPC: they carry no data beyond their signal number. `SIGTERM` means "please stop." `SIGHUP` means "reload your configuration." `SIGUSR1` and `SIGUSR2` are application-defined. Signals are appropriate for pure notifications where no data needs to transfer. They are wildly inappropriate for anything resembling a message — using signals to pass data leads to deeply unreliable programs because signal delivery is asynchronous and handlers have severe constraints on what they can safely do.

### The IPC spectrum

It is useful to hold the mechanisms as a spectrum rather than a list:

| Mechanism | Direction | Scope | Copies | Synchronization | Complexity |
|---|---|---|---|---|---|
| Signal | one-way, no data | same host | 0 | none needed | low |
| Pipe / FIFO | one-way stream | same host | 2 | kernel-managed via buffer | low |
| Unix domain socket | bidirectional stream/dgram | same host | 2 | kernel-managed | medium |
| Network socket | bidirectional stream/dgram | cross-host | 2+ | kernel-managed | medium |
| Shared memory | read/write | same host | 0 | manual (mutex/semaphore) | high |

Moving right on the spectrum buys throughput and flexibility; it costs you simplicity and safety. Pipes and FIFOs are the right starting point for any new producer-consumer design, and you only move rightward when you have a concrete reason.

---

### Backpressure: finite buffers are not a bug

Every IPC channel backed by a buffer will eventually fill up if the writer is faster than the reader. What happens at that point is not an error — it is **flow control**, and it is a feature.

With a blocking pipe or socket, `write()` simply blocks the writer until the reader has drained enough buffer. The writer pauses. The whole pipeline slows to the pace of its slowest stage. This is the correct and safe behavior. It prevents the writer from consuming unbounded memory trying to queue data the reader will never catch up on.

The danger comes when you do not account for this and create a situation where both sides are waiting for the other. Classic deadlock scenario with pipes: process A has written pipe₁ full and is blocking waiting to write more. Process B is full of data it has not finished writing to pipe₂, and is blocking waiting to write. Process A cannot drain pipe₁ because B is blocked. Process B cannot drain pipe₂ because A is blocked. Neither side makes progress. This deadlock is silent — no error messages, just a frozen program.

The pattern that prevents most pipe deadlocks is: **never write a large amount to one pipe while holding off on reading from another**. In a parent-child design with two pipes (parent-to-child and child-to-parent), the parent should use `select` or `poll` (Rung 9) to interleave reads and writes rather than doing all its writing first. Alternatively, use separate threads for reading and writing, so neither blocks the other.

With non-blocking I/O (discussed more in Rung 9), `write()` returns immediately with `EAGAIN` when the buffer is full rather than blocking. Now backpressure becomes your problem explicitly: you get the `EAGAIN` return value and must decide whether to retry, buffer the data yourself, or drop it. Non-blocking I/O gives you control; it does not remove the backpressure.

---

### Partial reads and partial writes: streams have no message boundaries

This is one of the most common sources of subtle bugs in networked and IPC code. A stream (pipe, TCP socket, Unix domain socket in `SOCK_STREAM` mode) is a **byte stream with no inherent message boundaries**. The kernel makes no guarantee that a single `write()` call results in a single `read()` call that returns the same bytes.

**Partial write**: you call `write(fd, buf, 1000)` and it returns 400. It accepted 400 bytes into the buffer and will accept the rest later. This is allowed behavior, especially with non-blocking I/O. You must loop:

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

**Partial read**: you call `read(fd, buf, 1000)` and it returns 400. The other 600 bytes are still in flight or not yet written. You must loop similarly, accumulating bytes until you have a complete logical message. But how do you know when a message is complete? The stream does not tell you. **You must frame your own messages.**

Message framing strategies:

1. **Length-prefix framing**: prefix every message with a fixed-size integer stating the body length in bytes. Reader reads the 4-byte header first, then reads exactly that many bytes. This is simple and efficient, used in many binary protocols.

2. **Delimiter framing**: separate messages with a known byte sequence (newline, null byte, `\r\n`). Reader accumulates bytes until it sees the delimiter. Simple for text protocols. Fragile if the delimiter can appear in message content (requires escaping).

3. **Fixed-size messages**: every message is exactly N bytes. Reader loops until it has N bytes. Simple, but inflexible.

4. **Self-describing format**: the message itself encodes its length in a parseable way — HTTP uses `Content-Length:` headers, for example. Powerful but requires parsing before you know how much to read.

The absence of framing is a category of bug: you ship a prototype that works because your test messages are small and arrive in single reads, then under load the messages are large or the network is slow and your parser sees half a message and misinterprets it. Always frame.

---

## The workflow (copy this)

Use this process whenever you are designing a multi-process system and need to choose and correctly implement an IPC mechanism.

**Step 1: Characterize the communication.**
Answer: Is it one-directional or bidirectional? Is it between related processes (parent/child) or unrelated ones? Does it need to cross a network? Is it request/response, streaming, or notification-only? What is the approximate message rate and message size?

**Step 2: Narrow the mechanism using the spectrum.**
- Pure notification, no data: signal.
- One-directional stream between related processes or simple producer-consumer: pipe.
- One-directional stream between unrelated processes: FIFO.
- Bidirectional, same host, any two processes: Unix domain socket.
- Bidirectional, possibly cross-host: network socket.
- Extreme throughput, zero-copy critical, you own both processes: shared memory + synchronization primitive.

**Step 3: Write down the justification.**
State why you chose this mechanism and why you rejected the obvious alternatives. This forces you to have a reason, and it documents the decision for future readers.

**Step 4: Design your framing strategy.**
If you are using a stream (pipe, FIFO, or SOCK_STREAM socket), decide how you will delimit messages. Write down the wire format. If you are using a datagram socket, note the maximum message size constraint.

**Step 5: Plan your read loop.**
Write out the skeleton of your read loop in pseudocode, accumulating bytes into a buffer until you have a complete frame, then dispatching the frame. Make it explicit that you handle the case where `read()` returns fewer bytes than expected.

**Step 6: Plan your write loop.**
Write out the skeleton of your write loop, retrying on partial writes and `EINTR`.

**Step 7: Plan your backpressure response.**
Answer: what happens when the reader is slow? If blocking I/O: the writer will block — is that acceptable? Could it deadlock? If non-blocking I/O: you will get `EAGAIN` — will you buffer the data, drop it, or apply backpressure to your upstream?

**Step 8: Plan your teardown.**
What happens when one side closes? Make sure the other side handles `EOF` (a `read()` returning 0) and `EPIPE`/`SIGPIPE` cleanly. Define a shutdown sequence if you need graceful drain.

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
The tell: your code does `n = read(fd, buf, sizeof(buf))` and immediately treats `buf[0..n-1]` as a complete message, passing it to a parser. Works fine in tests with small messages and a fast loopback, breaks silently under load or on a slow connection when the message spans multiple reads.
Fix: implement a frame accumulator. Never hand data to the parser until you have confirmed you hold a full frame. Use length-prefix framing so you always know the target byte count.

**Pitfall 2: Deadlock from a full pipe when both sides refuse to drain.**
The tell: your program freezes silently. `strace -p <pid>` on both processes shows both blocked in `write()`. Both pipes between the two processes are full.
Fix: never issue a large write to one pipe while ignoring reads from the other pipe coming the opposite direction. Use `select`/`poll` to interleave reads and writes, or put the read loop and write loop in separate threads so neither blocks the other.

**Pitfall 3: SIGPIPE crash when the reader exits early.**
The tell: your writer process exits with "broken pipe" or terminates with no error message at all (default `SIGPIPE` action is termination). The reader exited or closed the pipe before the writer finished.
Fix: either install a `SIG_IGN` handler for `SIGPIPE` (via `signal(SIGPIPE, SIG_IGN)`) at startup, or use `MSG_NOSIGNAL` flag on `send()` calls. Then check the return value of every `write()`/`send()` for `EPIPE` and handle it explicitly. Silently ignoring `EPIPE` is often correct (the reader is gone; stop writing), but crashing on it is never correct in a server.

**Pitfall 4: Choosing shared memory and forgetting synchronization.**
The tell: intermittent data corruption that is hard to reproduce — values occasionally appear wrong, counters skip, strings are truncated. The bug disappears under a debugger because the debugger's overhead changes timing.
Fix: every access to a shared memory region must be protected by a mutex or semaphore, including reads if the writer might be writing concurrently. Use memory ordering primitives appropriate to your platform. If you cannot confidently reason about the synchronization protocol, use a socket instead and accept the copy overhead. The performance gain from shared memory only matters if you have profiled and confirmed the copy is actually your bottleneck.

**Pitfall 5: Using a TCP loopback socket when a Unix domain socket is available.**
The tell: same-host IPC over `127.0.0.1:someport`. No functional problem, but you are paying for TCP's address validation, TCP's three-way handshake on connection, the TCP stack's additional overhead, and you have opened a port that (depending on firewall configuration) might be reachable by other machines on the network.
Fix: for same-host communication, use a Unix domain socket at a path under `/var/run/` or `/tmp/`. The API is nearly identical. You get better performance, no exposed port, and filesystem-permission-based access control.

**Pitfall 6: Leaking the pipe fds you did not close after dup2.**
The tell: the child process holds the write end of a pipe open that it is not using. When the parent (the intended writer) finishes writing and closes its write end, the reader does not see EOF — the kernel sees that the write end is still open (in the child) and does not deliver EOF. The reader blocks forever.
Fix: after `dup2(pipe_write_end, STDOUT_FILENO)`, immediately close the original `pipe_write_end` fd. Close all inherited pipe fds that the child does not intend to use. The rule is: every fd that a process holds open counts as a live reference to the pipe; all write ends must be closed before the reader sees EOF.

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
You now have processes communicating over file descriptors. The next question is: what does a server do when it must hold open connections to thousands of clients at once? It cannot afford a thread per connection, and it cannot block on any single `read()`. The solution is readiness multiplexing — `select`, `poll`, `epoll`, `kqueue` — which let one thread ask the kernel "which of these fds has data ready?" and wake up only when something actionable is available. That is the I/O model problem, and it is the engine underneath every event loop from Node.js to Nginx. Rung 9 picks up exactly here.
