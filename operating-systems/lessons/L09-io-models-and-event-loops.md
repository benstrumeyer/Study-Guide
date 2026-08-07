# L09 — I/O Models: Blocking, Non-Blocking, and Event Loops

> **The scarce resource is not the work — it's the thread frozen waiting for it**: readiness multiplexing lets one thread watch thousands of connections and move only when something is actually ready.

**Tier:** Expert  ·  **Lesson handle:** An explanation, for a server holding tens of thousands of idle connections, of why thread-per-connection fails, how an epoll event loop serves them with few threads, and how you'd offload a CPU-heavy callback that would otherwise stall the loop.

---

## Intuition

Picture a restaurant on a Friday night. The old model hires one waiter per table. Each waiter stands frozen at their table, staring at the kitchen window, waiting for that one order. They are completely occupied — while doing nothing. Two hundred tables means two hundred waiters, mostly idle, all paid, all present, all bumping into each other.

The new model: one experienced waiter circulates the whole room. They glance at every table as they pass and stop only where a hand is raised — a guest wants to order, a dish arrived, a glass needs refilling. They do real work exactly where and when work is available.

This is the entire idea behind readiness multiplexing and event loops. Tables are open network connections. The waiter is a thread. A raised hand is the kernel saying "this file descriptor now has data you can read without blocking." Standing frozen at a table is a thread sleeping inside a blocking `read()` syscall.

The blocking model is not wrong — it is simple and readable, and it works well when connections are few and busy. But modern servers face tens of thousands of *idle* connections — open but silent, waiting for the next HTTP request, WebSocket message, or database response. In the blocking model each one ties up a thread, and each thread carries a stack (typically a megabyte or more by default), a slot in the scheduler's tables, and a context switch whenever the scheduler cycles through it. The overhead is not the I/O. It's the idle thread that exists only to wait.

The event loop makes idleness cheap: an idle connection costs just a file descriptor entry and a small registration in the kernel's readiness structure. The waiter is always moving.

---

## What's actually happening

### Blocking I/O

When your code calls `read(fd, buf, n)` and no data is available, the kernel puts your thread into the blocked (sleeping) state. You saw this in Rung 2: a blocked thread is pulled off the run queue and parked. It consumes no CPU while it waits — but it consumes everything else: a kernel thread object, a stack segment in virtual memory (Rung 4), a slot in the scheduler's data structures (Rung 2).

When data arrives, the kernel moves the thread back to the ready queue, the scheduler eventually picks it up, and `read()` returns with data. From the code's perspective, `read()` just took a while. The simplicity is real and valuable.

So is the cost. Each in-flight blocking operation ties one thread. Ten thousand connections that all block need ten thousand threads: at 1 MB per stack that's ten gigabytes of virtual memory just for stacks, plus context-switch overhead that grows with thread count — the scheduler spends real CPU shuffling threads that will mostly wake to find no work.

This is the model every beginner-level network program uses, and it is fine for a few hundred connections. It breaks at tens of thousands.

### Non-blocking I/O

You can make a file descriptor non-blocking — typically with `fcntl(fd, F_SETFL, O_NONBLOCK)` on Linux and macOS. After that, if no data is available, `read()` does not sleep: it returns `-1` immediately with `errno` set to `EAGAIN` (or its synonym `EWOULDBLOCK`). You saw these error codes in Rung 6.

This solves "thread sleeps forever" but creates a new problem. If you simply retry on `EAGAIN`:

```c
while (1) {
    ssize_t n = read(fd, buf, sizeof(buf));
    if (n > 0) break;          // got data
    if (errno == EAGAIN) continue; // nothing yet, try again
}
```

You have a busy-loop: 100% CPU, no useful work, a whole core burned asking "is it ready yet?" — arguably worse than blocking, since a blocked thread at least costs no CPU.

Non-blocking I/O alone is not a solution. It is an ingredient. The missing piece is a way to sleep efficiently until at least one of your file descriptors becomes ready — without looping and without a thread per fd.

> **Common misconception:** "Non-blocking" does not mean the I/O is faster or happens in the background — it only means the syscall refuses to sleep. Without readiness multiplexing on top, non-blocking I/O just trades a sleeping thread for a spinning one.

### Readiness multiplexing: select, poll, epoll, kqueue

The kernel provides exactly this: syscalls that take a set of file descriptors and sleep until one or more become readable, writable, or error out.

**`select`** is the oldest. You build a bitmask of fds, call `select()`, and sleep until at least one is ready; on return you rescan the set to find which fired. The practical limit: on most platforms `select` only supports fd numbers up to 1024 (the compile-time constant `FD_SETSIZE`), and every call is O(n) in the number of monitored fds.

**`poll`** is the cleaner successor: an array of `struct pollfd` entries, each naming a fd and the events you want (`POLLIN`, `POLLOUT`). No fd-number limit, but the kernel still scans the whole array each call, and so do you on return — still O(n) per call.

For ten thousand mostly-idle connections, both spend almost all their time scanning connections with nothing to say.

**`epoll`** (Linux) fixes this. `epoll_create()` gives you a fd representing the interest set. You add fds with `epoll_ctl()` — once, when the connection opens, not on every wait. `epoll_wait()` then sleeps until events arrive and returns *only the ready fds*. Registration is O(1); a wakeup is O(k) in ready fds, not total fds. Ten thousand connections with ten active means ten units of work per wakeup, not ten thousand.

**`kqueue`** (BSD, macOS) is the equivalent there: register interest once via `kevent()`, wait via `kevent()`, receive only fired events. Same O(1)/O(k) shape.

Windows has **IOCP (I/O Completion Ports)**, which is completion-based rather than readiness-based: instead of "tell me when this fd is readable," it's "tell me when this read operation finished." Same scaling outcome, different mental model.

| Mechanism | Platform | Registration | Cost per wakeup | Limit |
|---|---|---|---|---|
| `select` | POSIX | rebuild set every call | O(n) scan both sides | `FD_SETSIZE` (commonly 1024) |
| `poll` | POSIX | resend array every call | O(n) scan both sides | none |
| `epoll` | Linux | once, `epoll_ctl` | O(k) ready fds only | none |
| `kqueue` | BSD/macOS | once, `kevent` | O(k) ready fds only | none |
| IOCP | Windows | per-operation (completion-based) | O(k) completions | none |

The upshot for cross-platform code: libraries like libuv (backing Node.js) and libevent (backing many C servers) abstract over epoll/kqueue/IOCP behind a single event loop interface.

### The event loop

An event loop wraps readiness multiplexing into something a developer can program against. The core, conceptually:

```
loop forever:
    call epoll_wait() (or kqueue, or poll)  // sleep until something is ready
    for each ready fd in the returned set:
        look up the callback registered for that fd + event type
        call the callback
```

That's it: register fds and callbacks, sleep efficiently in the kernel, dispatch callbacks for exactly the fds that fired.

```mermaid
sequenceDiagram
    participant App as Loop thread
    participant K as Kernel (epoll)
    participant C1 as Connection A
    participant C2 as Connection B
    App->>K: epoll_ctl(ADD fd_A), epoll_ctl(ADD fd_B)  — once per connection
    App->>K: epoll_wait()
    Note over App,K: loop thread sleeps — zero CPU
    C1-->>K: packet arrives on fd_A
    K-->>App: epoll_wait returns [fd_A]
    App->>App: run callback for fd_A (must return quickly)
    App->>K: epoll_wait()
    C2-->>K: fd_B writable
    K-->>App: epoll_wait returns [fd_B]
    App->>App: run callback for fd_B
```

**One thread registers interest once, sleeps in the kernel, and wakes only to run callbacks for the connections that actually became ready.**

In Node.js the loop is run by libuv. In nginx it is written directly in C using epoll (kqueue on BSD). Python's asyncio uses the platform's best available mechanism. Go's runtime network poller uses epoll/kqueue internally even though user code looks like ordinary blocking calls — the runtime parks goroutines individually while the underlying mechanism multiplexes.

From the developer's perspective: call an async function, hand it a callback, and get control back immediately; the callback fires when the result is ready. "Return control immediately" is the key — the function registers interest and returns instead of blocking.

This is why event loops scale. The loop thread is almost never blocked; it cycles through callbacks as fast as they complete. A thousand idle connections cost a thousand fd entries and epoll registrations. No threads, no stacks, no context switches.

### The C10k problem

In the late 1990s it became apparent that traditional servers — Apache's process-per-request or thread-per-request model — could not handle ten thousand simultaneous connections on the hardware of the day. Dan Kegel named this the C10k problem (C for connections, 10k for ten thousand). The name stuck even as hardware improved, because the problem scales — C100k, then C1M — and the same structural argument applies at each order of magnitude.

The structural argument: each blocking thread costs a stack (Rung 4 — typically 1–8 MB default for pthreads on Linux; contrast Go's goroutines, which start at a few KB and grow dynamically), plus kernel thread structures, plus scheduling overhead (Rung 2 — context switches cost on the order of microseconds, and the cache thrash they cause costs more). The event loop holds connections in fd table entries and epoll registrations — on the order of hundreds of bytes per connection — and one thread serves all of them.

Nginx is the canonical example, designed explicitly around this model: a single worker process running an event loop on one core handles tens of thousands of simultaneous connections. Worker count is set to the number of CPU cores, not the number of connections.

### The spectrum

Real systems often combine models:

**Blocking, thread-per-connection.** Simple, readable, easy to reason about. Fine at low connection counts; breaks at scale on memory and scheduling overhead. Apache's original prefork and worker MPMs use this.

**Thread pool.** A fixed number of threads pull work from a queue. Bounds memory and scheduling overhead, but caps you at `pool_size` concurrent blocking operations. Appropriate when work is compute-bound or connections are short-lived and pool size matches realistic concurrency.

**Non-blocking + readiness multiplexing (event loop).** One (or a handful of) threads handle all connections. Tiny per-connection memory cost; scales to very high connection counts. Requires an asynchronous programming style — callbacks, promises, async/await, coroutines.

**Event loop + worker offload.** The loop handles I/O readiness; CPU-heavy work is dispatched to a thread pool or separate worker process. The loop thread never does heavy computation. This is the complete model and what production systems use.

### No free lunch: where the work actually hides

"Async" does not mean the work doesn't happen — it means the *waiting* happens somewhere else. When your async handler reads from a socket, the kernel still copies bytes from the network buffer, wakes your process, and copies data to user space. The difference is your thread isn't frozen while data is in transit.

But certain operations cannot be made ready-only:

**Regular file I/O** (files on disk, not sockets or pipes) does not fit readiness-based polling on Linux: `epoll_ctl` refuses regular-file fds outright (returns `EPERM`), and `select`/`poll` report them as always ready — neither is useful, and the actual disk read can still make the thread wait. POSIX `aio` exists but has historically been poorly supported. Linux's `io_uring` (newer) provides true async file I/O, but most event loop libraries still push regular file I/O to a thread pool.

**DNS resolution** — the traditional `getaddrinfo()` call — is fully blocking and can take hundreds of milliseconds on a cold cache. Node.js and libuv push DNS lookups into a thread pool for this reason. A synchronous DNS lookup inside a loop callback freezes the entire loop for the duration.

**Any third-party blocking library** called from a callback is a potential stall: a synchronous database driver, a blocking HTTP client, a 200ms cryptographic operation. These must be identified and offloaded.

The hidden thread pool is real. libuv maintains one (default size 4, configurable via `UV_THREADPOOL_SIZE`) specifically for operations that cannot be made truly async — Node.js file system operations go there. The pool is finite, and under heavy concurrent use it becomes a bottleneck.

### The cardinal rule: don't block the event loop

An event loop is cooperative. Unlike the preemptive scheduler (Rung 2), it cannot forcibly interrupt a running callback. If your callback runs for five seconds — decoding a large JSON payload, running a cryptographic function, spinning in a tight computation loop — the loop thread is stuck inside it. Every other connection is frozen. Handshakes queue up. Keepalive timeouts fire. Latency spikes.

This is the fundamental tradeoff: massive scalability for I/O-bound workloads, in exchange for responsibility that no single callback holds the thread too long.

What "too long" means depends on your latency target. For sub-10ms responses, a 50ms callback is catastrophic. Rough rule of thumb: anything over a millisecond deserves scrutiny in a tight loop; anything taking tens of milliseconds must be offloaded.

The offload paths:

- **Worker thread pool**: dispatch heavy work to a pool thread, take a callback or promise for completion, return from the current callback immediately. Appropriate for CPU-bound work of medium duration (milliseconds to low seconds).
- **Separate worker process**: for truly heavy or memory-intensive computation — avoids GC interference and provides fault isolation. Communicates with the loop process via IPC (Rung 8 — pipes, sockets, shared memory).
- **Partition by work type**: separate services handle compute-heavy work; the event loop service handles I/O aggregation and routing. The microservices argument from an OS-primitives perspective.

> **Common misconception:** `async`/`await` does not offload CPU work. `await` returns control to the loop *only if the awaited operation is itself non-blocking*. Awaiting a synchronous CPU-bound function still runs it to completion on the loop thread — the syntax buys you nothing there. You must explicitly dispatch to a pool or worker.

---

## The workflow (copy this)

Follow these steps when designing or auditing a networked server:

1. **Estimate your connection profile.** Peak simultaneous connections? Long-lived (WebSocket, HTTP/2, database) or short-lived (HTTP/1.1 with Connection: close)? What fraction idle at any moment? Hundreds at peak → blocking thread-per-connection is fine and simpler. Thousands-to-millions, mostly idle → event loop.

2. **Estimate per-connection work profile.** CPU-bound (image processing, compression, cryptographic signing, large-payload schema validation) or I/O-bound (proxying bytes, socket-to-socket, database fetch-and-return)? I/O-bound is the happy path for event loops. CPU-bound work must be offloaded.

3. **Select the model.** Blocking thread-per-connection for low-scale simplicity; thread pool for moderate scale with bounded concurrency; event loop (epoll/kqueue-backed) for high connection counts with I/O-bound work; event loop + worker pool/process for high counts with mixed I/O and CPU work.

```mermaid
flowchart TD
    A[Peak simultaneous connections?] -->|hundreds| B[Blocking thread-per-connection<br/>or thread pool]
    A -->|thousands to millions| C[Work profile per request?]
    C -->|I/O-bound| D[Event loop<br/>epoll / kqueue via portability layer]
    C -->|mixed or CPU-bound| E[Event loop + worker offload<br/>thread pool or worker process]
```

**Connection count picks event loop vs. threads; work profile decides whether the loop needs a worker offload path.**

4. **Identify loop-blocking risks.** For every callback or async handler in the critical path, ask: does this call anything that blocks?
   - Synchronous file reads or writes (not via async wrappers)?
   - `getaddrinfo` / synchronous DNS?
   - Third-party libraries with synchronous clients (blocking SQL drivers, blocking HTTP clients)?
   - Computation that could exceed a millisecond on a large input?

5. **Plan the offload.** For each risk: push to thread pool, push to worker process, or replace with an async-native library. Document the decision.

6. **Verify platform portability.** `epoll` is Linux; `kqueue` is BSD/macOS. Direct epoll code will not compile on macOS without a shim. Prefer a portability library (libuv, libevent, Tokio's runtime, asyncio) unless you have a strong reason to target one platform.

7. **Check backpressure on writes.** Async writes buffer into the kernel's socket send buffer. If a slow client stops reading, the buffer fills and writes return `EAGAIN`. Handle write readiness (`EPOLLOUT`) properly — don't silently drop data or spin on full buffers. (Connects to Rung 8's treatment of backpressure.)

---

## Produce the artifact

For a server you are designing or diagnosing, fill out this template:

```
I/O Model Selection + Don't-Block-the-Loop Audit
=================================================

Server / Service: ___________________________________

-- Connection Profile --
Peak simultaneous connections (estimate): ____________
Connection lifetime: [ ] short-lived (<1s)  [ ] long-lived (seconds to hours)
Fraction idle at any moment (estimate): ______________
Conclusion: [ ] thread-per-connection OK  [ ] need event loop

-- Work Profile per Request --
Work type: [ ] predominantly I/O-bound  [ ] mixed  [ ] predominantly CPU-bound
Max input size that CPU work operates on: ____________
Estimated CPU time per request at max input: _________

-- Model Selection --
Selected model:
[ ] Blocking thread-per-connection
[ ] Thread pool (size: _____)
[ ] Event loop (library/runtime: __________________)
[ ] Event loop + worker offload (pool size: _____ / separate process: _____)

Platform target:
[ ] Linux only (epoll OK)  [ ] macOS/BSD (kqueue)  [ ] cross-platform (need portability layer)
Portability layer chosen: ____________________________

-- Don't-Block-the-Loop Audit --
For each callback / handler in the critical path, check:

Callback / handler name: ____________________________
[ ] Contains no synchronous file I/O
[ ] Contains no synchronous DNS (getaddrinfo or equivalent)
[ ] Contains no blocking third-party library calls
[ ] CPU work bounded to < _______ ms on worst-case input
[ ] CPU work > threshold offloaded to: [ ] thread pool  [ ] worker process

(Repeat block for each callback)

-- Write / Backpressure Plan --
[ ] EPOLLOUT / write-readiness handled for slow clients
[ ] Per-connection write buffer size bounded to: _______ bytes
[ ] Slow client policy: [ ] disconnect after timeout  [ ] apply backpressure upstream

-- Hidden Thread Pool --
Runtime/library thread pool size: ___________________
[ ] Thread pool size reviewed against max concurrent blocking operations
[ ] Confirmed thread pool is not a bottleneck under load
```

---

## Pitfalls

**Pitfall 1: Thread-per-connection at high idle-connection counts**
The tell: fine with fifty clients in testing, collapses at two thousand in production. Memory spikes before CPU does. `top` shows thread count proportional to connection count.
Fix: move connection handling to an event loop. Thread-per-connection is the right tool for low concurrency; it is the wrong default for anything facing internet-scale connection counts.

**Pitfall 2: CPU-heavy work inside an event loop callback**
The tell: p99 latency fine under low load, spikes to seconds under moderate load; all connections stall at the same time, in bursts. You find a JSON parse, image resize, catastrophically-backtracking regex, or synchronous encryption call in a handler.
Fix: measure the work's duration on realistic inputs and offload anything above your latency budget to a thread pool or worker process. Async/await syntax does not protect you — you must explicitly dispatch to a pool.

**Pitfall 3: Assuming async equals parallel**
The tell: you migrate to async/await expecting your single-threaded loop to use multiple cores; CPU-bound throughput doesn't improve.
Fix: a single event loop thread is one thread on one core. Async buys concurrent I/O with low overhead, not CPU parallelism. Multiple cores require multiple workers — Node.js's `cluster` module and `worker_threads` exist for exactly this reason.

**Pitfall 4: Ignoring backpressure on async writes**
The tell: under a slow or unresponsive client, server memory grows unbounded — you buffer writes faster than the client reads, and other connections eventually slow under memory pressure.
Fix: treat `EAGAIN` on write seriously. Register for `EPOLLOUT` and write only when the buffer has room. Bound per-connection write buffers. Apply a backpressure policy — pause upstream sources, disconnect slow clients after a timeout, or drop non-critical data. Same backpressure problem as Rung 8, now inside a loop.

**Pitfall 5: Using epoll directly in cross-platform code**
The tell: compiles and runs perfectly on Linux CI, fails to build or misbehaves on macOS developer machines or BSD hosts.
Fix: `epoll` is Linux-specific; `kqueue` is BSD/macOS; `IOCP` is Windows. Unless you target strictly Linux, use an abstraction layer (libuv, libevent, asyncio, Tokio, Go's netpoller). If you use epoll directly for performance, document the platform requirement and provide a fallback or a clear build error elsewhere.

**Pitfall 6: Treating the hidden thread pool as infinite**
The tell: individually fast file I/O operations become slow under concurrent load; file-backed responses stall when hundreds of requests hit at once.
Fix: libuv and equivalents run file I/O on a fixed-size pool (libuv defaults to four threads); beyond that, operations queue. Increase the pool (`UV_THREADPOOL_SIZE` for libuv-based runtimes), or architect around it — cache aggressively, use a purpose-built async file I/O mechanism where available, or accept that file-I/O-heavy code fits a blocking thread pool model better than an event loop.

---

## Terms used

- **Blocking I/O**: a mode in which a syscall (such as `read()` or `accept()`) puts the calling thread into the blocked/sleeping state until the operation can complete; the thread is off the CPU but occupies kernel and memory resources.

- **Non-blocking I/O**: a mode (set with `O_NONBLOCK`) in which I/O syscalls return immediately with `EAGAIN`/`EWOULDBLOCK` if the operation cannot complete instantly, rather than sleeping; alone, it requires a readiness check to avoid busy-looping.

- **EAGAIN / EWOULDBLOCK**: the `errno` value returned by a non-blocking syscall when the operation cannot complete without blocking; means "try again later" — not an error, a signal to re-register for readiness.

- **Readiness multiplexing**: a single thread registers interest in multiple file descriptors and asks the kernel to sleep until one or more are ready for I/O without blocking; implemented by `select`, `poll`, `epoll`, and `kqueue`.

- **select**: the oldest POSIX readiness multiplexing syscall; uses bitmasks of fds; limited by `FD_SETSIZE` (commonly 1024) and requires rescanning the full set on each return.

- **poll**: a POSIX readiness multiplexing syscall using an array of `pollfd` structures; removes `select`'s fd-number limit but still scans the full array per call — O(n) per wakeup.

- **epoll**: Linux-specific kernel mechanism for scalable readiness multiplexing; fds are registered once with `epoll_ctl()`; `epoll_wait()` returns only ready events — O(1) registration, O(k) wakeup where k is ready-fd count.

- **kqueue**: BSD/macOS equivalent of epoll; uses `kevent()` calls to register interest and wait; similarly returns only fired events.

- **Event loop**: the programming structure wrapping readiness multiplexing: register fds and callbacks, sleep in the kernel until events arrive, dispatch callbacks for ready events, repeat; the architecture of nginx, Node.js, asyncio, and most high-scale I/O servers.

- **C10k problem**: the scalability challenge of handling ten thousand simultaneous connections on one server; coined to describe why thread-per-connection models break at scale; motivates event loops and readiness multiplexing.

- **Thread-per-connection**: each incoming connection handled by a dedicated thread; simple and readable; breaks at high connection counts on stack memory, kernel thread overhead, and context-switch cost.

- **Thread pool**: a fixed set of worker threads pulling tasks from a queue; bounds memory and scheduling overhead; used inside event loop runtimes for operations that cannot be made truly async (file I/O, DNS).

- **Don't block the event loop**: the cardinal rule — event loops are cooperative, not preemptive; a callback that does not return holds the loop thread and freezes all other connections until it finishes; CPU-heavy work must be offloaded.

- **Cooperative scheduling**: a concurrency model in which tasks (callbacks, coroutines) voluntarily yield control back to the scheduler; contrast with preemptive scheduling (Rung 2), where the OS forcibly switches tasks at the end of a time slice.

- **Backpressure**: a consumer that cannot keep up signals the producer to slow down; in event loops, a full socket send buffer makes `write()` return `EAGAIN` — the kernel signaling backpressure, which must be handled explicitly.

- **File descriptor**: a small non-negative integer indexing into a per-process table of open files, sockets, pipes, and other kernel objects; the abstraction `epoll` and `kqueue` operate on.

- **Context switch**: saving one thread's CPU state and loading another's; costs time and cache space; a key reason many idle threads are expensive even when they compute nothing.

- **Blocked / sleeping state**: the kernel scheduling state a thread enters when waiting for an event (I/O, lock, timer); the thread is off the CPU; blocking I/O puts a thread here inside a syscall.

- **CPU-bound**: work whose duration is dominated by computation rather than waiting for I/O; CPU-bound callbacks must not run on a loop thread without offload because they stall all other connections.

- **I/O-bound**: work whose duration is dominated by waiting for I/O (network, disk); the ideal case for event loops, since the thread spends its time on useful dispatch, not waiting.

- **Syscall**: a request from user space to the kernel for a privileged operation; `read()`, `write()`, `epoll_wait()`, `accept()` are all syscalls; blocking vs. non-blocking governs whether a syscall sleeps or returns immediately.

- **Stack**: the per-thread memory region holding call frames, locals, and return addresses; stack memory scales with thread count — a key cost driver in thread-per-connection.

---

## Going deeper

**Read:**
- The classic "The C10K Problem" article by Dan Kegel (kegel.com/c10k.html) remains the clearest statement of why thread-per-connection fails and what the alternatives are. Even if the numbers are dated, the structural argument is timeless.
- The `epoll(7)` and `epoll_ctl(2)` man pages on a Linux system describe the exact API and the edge-triggered vs. level-triggered distinction (a subtle correctness issue not covered here but critical in production).
- The libuv documentation explains the event loop phases (timers, I/O polling, setImmediate/check, close callbacks) and shows how the hidden thread pool fits in.
- For Go's approach: the Go runtime's network poller (src/runtime/netpoll.go in the Go source) shows how goroutines park and unpark on I/O events using epoll/kqueue under the hood, making blocking-looking code actually non-blocking at the runtime level.

**Practice:**
- Write a minimal echo server in C that uses `epoll`: create a listening socket, set it non-blocking, add it to an epoll instance, accept connections in the event loop, read/echo data as `EPOLLIN` fires. Observe that you can hold thousands of idle connections with near-zero overhead.
- Take a Node.js HTTP server doing something CPU-heavy (say, synchronously sorting a large array) on every request. Load test it with `wrk` or `ab`. Observe how latency spikes for all connections when one request triggers the heavy work. Then move the sort to a `worker_threads` Worker and observe the difference.
- Use `strace -e epoll_ctl,epoll_wait,read,write` on a running nginx worker to watch the event loop syscalls in real time. Count how many connections are registered vs. how many `epoll_wait` returns carry events.

**Bridge to Rung 10:**
Rung 10 asks you to read a *live system* — a production machine under real load — and synthesize everything: processes, scheduling, virtual memory, file descriptors, syscalls, signals, IPC, and now I/O models, all at once. You will encounter event loop servers running inside containers, cgroup CPU limits throttling the loop thread, OOM kills taking out the worker thread pool, and strace revealing that an "async" library is making synchronous DNS calls in the loop thread. All of those diagnoses require the vocabulary from every rung. Rung 10 is the integration layer — not new primitives, but fusing the ones you have into a live, tool-driven reading of a running machine.

---

## Check yourself

1. Why does thread-per-connection fail at tens of thousands of idle connections, even though blocked threads use no CPU?
2. Non-blocking I/O alone doesn't solve the scaling problem. What problem does it create, and what is the missing ingredient?
3. What makes `epoll` scale better than `select` and `poll`? Name the complexity difference per wakeup.
4. Your Node.js server's p99 latency spikes for *all* connections whenever one request parses a huge JSON body. Why, and what are two fixes?
5. A slow client stops reading and your server's memory grows unbounded. What mechanism is being ignored, and how should the loop handle it?

<details><summary>Answers</summary>

1. Each blocked thread still costs a stack (roughly 1–8 MB by default), kernel thread structures, and scheduler overhead. Ten thousand threads means gigabytes of stack memory and constant context switching for threads that mostly wake to find no work — memory and scheduling collapse before CPU does.
2. Retrying reads on `EAGAIN` produces a busy-loop burning 100% of a core. The missing ingredient is readiness multiplexing (`select`/`poll`/`epoll`/`kqueue`): sleep in the kernel until at least one fd is actually ready.
3. `epoll` registers interest once (`epoll_ctl`, O(1)) and `epoll_wait` returns only ready fds — O(k) in ready fds. `select`/`poll` pass and scan the full set every call — O(n) in total monitored fds, mostly wasted on idle connections.
4. The event loop is cooperative: a callback doing heavy CPU work holds the single loop thread, so every other connection's events sit undispatched. Fixes: offload the parse to a worker thread pool (`worker_threads`) or a separate worker process; more broadly, bound CPU work per callback to your latency budget.
5. Backpressure. The kernel's socket send buffer fills and `write()` returns `EAGAIN`; ignoring that and buffering in user space grows memory unbounded. Register for `EPOLLOUT`, write only when there's room, bound per-connection write buffers, and apply a policy (pause upstream, or disconnect slow clients).

</details>

---

## TL;DR

- Blocking I/O parks the thread in the kernel: simple and fine for hundreds of connections, but each idle connection costs a whole thread (stack + scheduler slot + context switches).
- Non-blocking I/O (`O_NONBLOCK`) returns `EAGAIN` instead of sleeping — an ingredient, not a solution; retrying in a loop just burns a core.
- Readiness multiplexing is the missing piece: `select`/`poll` are O(n) per call; `epoll` (Linux) and `kqueue` (BSD/macOS) register once and return only ready fds — O(k) per wakeup. Windows IOCP is completion-based.
- An event loop = register fds + callbacks, sleep in `epoll_wait`, dispatch callbacks for ready fds, repeat. One thread serves tens of thousands of connections; idle connections cost bytes, not threads (the C10k answer; nginx, Node.js, asyncio, Go's netpoller).
- The loop is cooperative: a callback that doesn't return freezes every connection. Offload anything over ~1ms of CPU to a worker pool or process. `await` does NOT offload CPU work.
- Regular file I/O and `getaddrinfo` DNS can't be made ready-only — runtimes push them to a hidden thread pool (libuv: 4 threads default, `UV_THREADPOOL_SIZE`), which is itself a finite bottleneck.
- Handle write backpressure: full send buffer → `EAGAIN` → register `EPOLLOUT`, bound per-connection buffers, define a slow-client policy.
- Cross-platform code should use a portability layer (libuv, libevent, asyncio, Tokio) instead of raw epoll.
- Model choice: hundreds of connections → threads; thousands+ I/O-bound → event loop; mixed CPU → event loop + worker offload.
