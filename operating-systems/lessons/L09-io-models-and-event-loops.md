# L09 — I/O Models: Blocking, Non-Blocking, and Event Loops

> **The scarce resource is not the work — it's the thread frozen waiting for it**: readiness multiplexing lets one thread watch thousands of connections and move only when something is actually ready.

**Tier:** Expert  ·  **Lesson handle:** An explanation, for a server holding tens of thousands of idle connections, of why thread-per-connection fails, how an epoll event loop serves them with few threads, and how you'd offload a CPU-heavy callback that would otherwise stall the loop.

---

## Intuition

Picture a restaurant on a Friday night. Every table has ordered drinks and is now waiting for the kitchen. The old model hires one waiter per table. Each waiter stands frozen at their table, arms folded, staring at the kitchen window, waiting for that one order to come up. They are completely occupied — even though they are doing nothing. If the restaurant has two hundred tables, it needs two hundred waiters. Most of them are idle simultaneously, but they are all *paid* and *present*, consuming floor space, breathing the same air, bumping into each other in the corridor.

Now picture the new model. One experienced waiter circulates the entire room with a small notepad. They do not linger at any table. They glance at every table as they pass, and they stop only where a hand is raised — where something is actually ready: a guest wants to order, a dish has arrived, a glass needs refilling. For most of the circuit, the waiter is moving. They do real work exactly where and when work is available.

This is the entire idea behind readiness multiplexing and event loops. The tables are open network connections. The waiter is a thread. Raising a hand is the kernel saying "this file descriptor now has data you can read without blocking." Standing frozen at a table is a thread sleeping inside a blocking `read()` syscall.

The blocking model is not wrong — it is simple, it is readable, it works beautifully when the number of connections is small and each one is busy. The problem is that modern servers face tens of thousands of *idle* connections, connections that are open but silent, waiting for the next HTTP request, the next WebSocket message, the next database response. Each such connection in the blocking model ties up a thread. Each thread carries a stack (typically a megabyte or more by default), occupies a slot in the scheduler's tables, and generates a context switch every time the scheduler cycles through it. The overhead is not the I/O. The overhead is the idle thread that exists only to wait.

The event loop model makes idleness cheap. An idle connection costs nearly nothing — just a file descriptor entry and a small registration in the kernel's readiness structure. The thread that serves it is busy serving the hundred other connections that happened to become ready during this pass. The waiter is always moving.

---

## What's actually happening

### Blocking I/O

When your code calls `read(fd, buf, n)` and no data is available yet, the kernel puts your thread into the blocked (sleeping) state. You saw this in Rung 2: a blocked thread is pulled off the run queue and parked. It consumes no CPU while it waits. It does, however, consume everything else: a thread object in the kernel, a stack segment in virtual memory (Rung 4), a slot in the scheduler's data structures (Rung 2).

When data finally arrives — a packet off the network, a disk sector read completing — the kernel moves the thread back to the ready queue. The scheduler eventually picks it up, it re-enters user space, and `read()` returns with data. From the code's perspective, `read()` just took a while. The simplicity is real and valuable.

The cost is also real. Each in-flight blocking operation ties one thread. If you have ten thousand connections and each one blocks, you need ten thousand threads. That is not a software limit you configure away — it is a physical reality. Thread stacks alone at one megabyte each would require ten gigabytes of virtual memory just for stacks. Context-switch overhead grows with thread count. The scheduler spends a meaningful fraction of CPU time shuffling threads that are overwhelmingly going to find no work to do when they wake.

This is the model every beginner-level network code uses, and it is fine for a few hundred connections. It breaks for tens of thousands.

### Non-blocking I/O

You can ask the kernel to make a file descriptor non-blocking — typically with `fcntl(fd, F_SETFL, O_NONBLOCK)` on Linux and macOS. After that, `read()` on a non-blocking fd behaves differently: if no data is available, it does not sleep. It returns immediately with `-1` and sets `errno` to `EAGAIN` (or the synonym `EWOULDBLOCK`). You saw these error codes in Rung 6.

This solves the "thread sleeps forever" problem: the thread never blocks. But it creates a new problem. What do you do with `EAGAIN`? If you simply retry the read in a loop:

```c
while (1) {
    ssize_t n = read(fd, buf, sizeof(buf));
    if (n > 0) break;          // got data
    if (errno == EAGAIN) continue; // nothing yet, try again
}
```

You have a busy-loop. The thread sits at 100% CPU, spinning, doing no useful work, burning a whole core just to ask the kernel over and over "is it ready yet? is it ready yet?" This is arguably worse than blocking: at least a blocked thread costs nothing in CPU.

Non-blocking I/O alone is not a solution. It is an ingredient. The missing piece is a way to sleep efficiently until at least one of your file descriptors becomes ready — without looping and without dedicating a thread to each one.

### Readiness multiplexing: select, poll, epoll, kqueue

The kernel provides exactly this: syscalls that let you hand it a set of file descriptors and sleep until one or more of them become readable, writable, or error out.

**`select`** is the oldest. You build a bitmask of file descriptors you care about, call `select()`, and sleep until at least one is ready. The kernel scans the set on your behalf. When it returns, you scan the set again to find which ones fired. The limitation is practical: `select` on most platforms only supports file descriptor numbers up to 1024 (a compile-time constant called `FD_SETSIZE`). It also requires rescanning the full set on every call, which is O(n) in the number of monitored fds.

**`poll`** is the cleaner successor. Instead of bitmasks, you pass an array of `struct pollfd` entries, each specifying a fd and the events you care about (`POLLIN`, `POLLOUT`). There is no fd-number limit. But `poll` still requires the kernel to scan the entire array on each call, and you still have to scan the results. O(n) per call, where n is the number of monitored fds.

For a server with ten thousand connections, most idle at any moment, both `select` and `poll` spend almost all their time scanning connections that have nothing to say. This scales poorly.

**`epoll`** (Linux) solves this. You create an epoll instance with `epoll_create()`, which gives you a file descriptor that represents the interest set. You add fds to it with `epoll_ctl()` — one syscall per fd, done once when the connection opens, not repeated every wait. Then you call `epoll_wait()`, which sleeps until events arrive and returns *only the fds that are ready*, not the entire set. Adding or removing a fd is O(1). The wait returns in O(k) where k is the number of ready fds, not the total number monitored. For ten thousand connections with ten active at any moment, you do ten units of work per wakeup, not ten thousand.

**`kqueue`** (BSD, macOS) is the equivalent on those platforms. The API differs but the model is the same: register interest once with `kevent()` in add mode, wait with `kevent()` in wait mode, receive only ready events. It is similarly O(1) for registration and O(k) for wakeup.

Windows has **IOCP (I/O Completion Ports)**, which takes a different approach: rather than "tell me when this fd is readable," it is completion-based ("tell me when this read operation finished"). The outcome is similar — scale without thread-per-connection — but the mental model differs.

The important upshot: for cross-platform code, libraries like libuv (which backs Node.js) and libevent (which backs many C servers) abstract over epoll/kqueue/IOCP and expose a single event loop interface regardless of platform.

### The event loop

An event loop is the structure that wraps readiness multiplexing into something a developer can program against. The core loop looks like this, conceptually:

```
loop forever:
    call epoll_wait() (or kqueue, or poll)  // sleep until something is ready
    for each ready fd in the returned set:
        look up the callback registered for that fd + event type
        call the callback
```

That's it. The loop registers file descriptors and their associated callbacks, sleeps efficiently in the kernel until some are ready, then dispatches the callbacks for exactly those that fired.

In Node.js, the event loop is run by libuv. In nginx, the event loop is written directly in C using epoll (or kqueue on BSD). In Python's asyncio, the event loop uses the platform's best available mechanism. In Go, the runtime's network poller uses epoll/kqueue internally, even though from user code it looks like ordinary blocking calls (the runtime parks goroutines individually while the underlying mechanism multiplexes).

From a developer's perspective, event-loop programming looks like: call an async function, hand it a callback, return control immediately, and have the callback invoked when the result is ready. The key word is "return control immediately" — the function does not block the current thread. It registers interest and returns.

This cooperative model is why event loops scale. The single loop thread is almost never blocked; it cycles through callbacks as fast as they complete. An idle connection costs one fd entry and one epoll registration. A thousand idle connections cost a thousand fd entries. No threads, no stacks, no context switches.

### The C10k problem

In the late 1990s, it became apparent that traditional servers — Apache's process-per-request or thread-per-request model — could not handle ten thousand simultaneous connections on the hardware of the day. Dan Kegel named this the C10k problem (C for connections, 10k for ten thousand). The name stuck even as hardware got much faster, because the problem scales: the question became C100k, then C1M (a million concurrent connections on a single machine), and the same structural argument applies at each order of magnitude.

The structural argument: each blocking thread costs a stack (Rung 4 — typically 1–8 MB default on Linux; Go uses 2–8 KB goroutine stacks that grow dynamically, but pthreads threads use much more), plus kernel thread structures, plus scheduling overhead (Rung 2 — context switches cost on the order of microseconds to tens of microseconds, and the cache thrash they cause costs more). Ten thousand threads at 1 MB stacks is ten gigabytes of virtual memory just for stacks. Scheduling ten thousand threads means the scheduler runs through them constantly, incurring thousands of context switches per second even when most threads do nothing.

The event loop solution holds connections in fd table entries and epoll registration structures. These are tiny — on the order of hundreds of bytes per connection. One thread serves all of them. Context switches happen only if you have multiple loop threads, and even then you have far fewer threads than connections.

Nginx was designed explicitly around this model and is the canonical example. A single worker process running an event loop on one core handles tens of thousands of simultaneous connections. The worker count is set to the number of CPU cores, not the number of connections.

### The spectrum

It helps to see the full range of models, because real systems often use combinations:

**Blocking, thread-per-connection.** Simple, readable, easy to reason about. Works fine for low connection counts. Breaks at scale due to memory and scheduling overhead. Apache's original prefork and worker MPMs use this.

**Thread pool.** A fixed number of threads pull work from a queue. You limit memory and scheduling overhead, but you still have at most `pool_size` concurrent blocking operations. This is appropriate when work is compute-bound or when connections are short-lived and the pool size matches realistic concurrency.

**Non-blocking + readiness multiplexing (event loop).** One (or a handful of) threads handle all connections. Memory cost per connection is tiny. Scales to very high connection counts. Requires an asynchronous programming style — callbacks, promises, async/await, coroutines.

**Event loop + worker offload.** The event loop handles I/O readiness. CPU-heavy work gets dispatched to a thread pool or a separate worker process. The loop thread itself never does heavy computation. This is the complete model and what production systems use.

### No free lunch: where the work actually hides

"Async" does not mean the work doesn't happen. It means the waiting happens somewhere else. When your async HTTP handler reads from a socket, the kernel still does all the same work: copying bytes from the network buffer, waking your process, copying data to user space. The difference is that your thread is not frozen while the data is in transit — the event loop parks the callback and lets the thread do other things.

But certain operations cannot be made ready-only:

**Regular file I/O** (files on disk, not sockets or pipes) does not support readiness-based polling on Linux in the traditional sense. `epoll` on a regular file fd will report it as always ready, which is not useful. The actual disk read may still cause the thread to wait. The POSIX `aio` interface exists but has historically been poorly supported. Linux's `io_uring` (a newer mechanism) provides true async file I/O, but most event loop libraries still handle regular file I/O by pushing it to a thread pool.

**DNS resolution** — the traditional `getaddrinfo()` call — is fully blocking. It can take hundreds of milliseconds on a cold cache. Node.js and libuv push DNS lookups into a thread pool for this reason. If you call a synchronous DNS lookup inside an event loop callback without this protection, you freeze the entire loop for the duration.

**Any third-party blocking library** called from within an event loop callback is a potential stall: a synchronous database driver, a blocking HTTP client, a cryptographic operation that takes 200ms. These have to be identified and offloaded.

The hidden thread pool is real. libuv maintains a thread pool (default size 4, configurable via `UV_THREADPOOL_SIZE`) specifically for operations that cannot be made truly async. When your Node.js code does a file system operation, it goes to this pool. The pool has finite size, and under heavy concurrent use it can become a bottleneck.

### The cardinal rule: don't block the event loop

An event loop is cooperative. Unlike the preemptive scheduler (Rung 2), the event loop cannot forcibly interrupt a running callback. If your callback starts and does not return for five seconds — because it is decoding a large JSON payload, running a cryptographic function, executing a tight computation loop — the loop thread is stuck inside that callback. Every other connection waiting for readiness events is frozen. Incoming connection handshakes queue up. Keepalive timeouts fire. Latency spikes.

This is the fundamental tradeoff you accept when using an event loop: you gain massive scalability for I/O-bound workloads, and you accept responsibility for ensuring no single callback holds the thread for too long.

What "too long" means depends on your latency requirements. For a server targeting sub-10ms response times, a callback that takes 50ms is catastrophically long. As a rough rule of thumb: anything that takes more than a millisecond deserves scrutiny in a tight event loop. Anything that takes tens of milliseconds must be offloaded.

The offload paths are:

- **Worker thread pool**: dispatch the heavy work to a pool thread, supply a callback or promise that fires when it completes, and return from the current callback immediately. The loop thread remains free. This is appropriate for CPU-bound work that is medium-duration (milliseconds to low seconds).
- **Separate worker process**: for truly heavy or memory-intensive computation, a dedicated process avoids GC interference and provides fault isolation. The event loop process communicates with the worker via IPC (Rung 8 — pipes, sockets, shared memory).
- **Partition by work type**: separate services handle compute-heavy work. The event loop service handles I/O aggregation and routing. This is the microservices argument from an OS primitives perspective.

The async/await syntax available in JavaScript, Python, Rust, and others does not automatically offload CPU work. `await` suspends the current coroutine and returns control to the event loop *only if the awaited operation is itself non-blocking*. Awaiting a synchronous CPU-bound function does nothing — it still runs to completion on the loop thread before returning control.

---

## The workflow (copy this)

Follow these steps when designing or auditing a networked server:

1. **Estimate your connection profile.** How many simultaneous connections do you expect at peak? Are connections long-lived (WebSocket, HTTP/2, database) or short-lived (HTTP/1.1 with Connection: close)? What fraction are idle at any moment? If peak simultaneous connections is in the hundreds, blocking thread-per-connection is fine and simpler. If it is in the thousands-to-millions and most are idle, an event loop is the right model.

2. **Estimate per-connection work profile.** Is work CPU-bound (image processing, compression, cryptographic signing, JSON schema validation of large payloads) or I/O-bound (proxying bytes, reading from one socket and writing to another, fetching from a database and returning the result)? I/O-bound work is the happy path for event loops. CPU-bound work must be offloaded.

3. **Select the model.** Use the spectrum: blocking thread-per-connection for low-scale simplicity; thread pool for moderate scale with bounded concurrency; event loop (epoll/kqueue-backed) for high connection counts with I/O-bound work; event loop + worker pool/process for high connection counts with mixed I/O and CPU work.

4. **Identify loop-blocking risks.** For every callback or async handler in the critical path, ask: does this call anything that blocks? Specifically:
   - Any synchronous file reads or writes (not via async wrappers)?
   - Any `getaddrinfo` / synchronous DNS?
   - Any third-party library that has a synchronous client (blocking SQL drivers, blocking HTTP clients)?
   - Any computation that could take more than a millisecond on a large input?

5. **Plan the offload.** For each identified risk, decide: push to thread pool, push to worker process, or replace with an async-native library. Document the decision.

6. **Verify platform portability.** `epoll` is Linux. `kqueue` is BSD/macOS. If your code uses epoll directly, it will not compile on macOS without a compatibility shim. Prefer a portability library (libuv, libevent, Tokio's runtime, asyncio) unless you have a strong reason to target one platform.

7. **Check backpressure on writes.** Async writes can buffer data in the kernel's socket send buffer. If a slow client is not reading, that buffer fills, and writes start returning `EAGAIN`. Make sure your loop handles write readiness (`EPOLLOUT`) properly and does not silently drop data or spin on full buffers. (This connects to Rung 8's treatment of backpressure.)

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
The tell: your server runs fine with fifty simultaneous clients during testing but collapses at two thousand in production. Memory consumption spikes before CPU does. `top` shows a thread count proportional to connection count.
Fix: move to an event loop model for connection handling. The thread-per-connection pattern is the right tool for low-concurrency workloads; it is the wrong default assumption for anything that could face internet-scale connection counts.

**Pitfall 2: CPU-heavy work inside an event loop callback**
The tell: p99 latency is fine under low load but spikes to seconds under moderate load. All connections seem to stall at the same time, in bursts. You find a JSON parse, an image resize, a regex with catastrophic backtracking, or a synchronous encryption call inside a handler.
Fix: identify the work, measure its duration on realistic inputs, and offload anything above your latency budget to a thread pool or worker process. The async/await surface in your language does not protect you here — you must explicitly dispatch to a pool.

**Pitfall 3: Assuming async equals parallel**
The tell: you migrate from synchronous code to async/await and expect your single-threaded event loop to use multiple CPU cores. CPU-bound throughput does not improve.
Fix: a single event loop thread is one thread on one core. Async buys you concurrent I/O with low overhead, not CPU parallelism. To use multiple cores you need multiple workers (multiple processes, or a worker thread pool dispatching CPU work). Node.js's `cluster` module and worker_threads exist for exactly this reason.

**Pitfall 4: Ignoring backpressure on async writes**
The tell: under a slow or unresponsive client, your server's memory grows unbounded. You are buffering writes faster than the client is reading. Connections to other clients eventually slow down as memory pressure and context switches increase.
Fix: treat `EAGAIN` on write seriously. Register for `EPOLLOUT` readiness and only write when the buffer has room. Implement per-connection write buffers with size limits. Apply a backpressure policy — pause upstream data sources, disconnect slow clients after a timeout, or drop non-critical data. This is the same backpressure problem from Rung 8, now inside a loop.

**Pitfall 5: Using epoll directly in cross-platform code**
The tell: your event loop code compiles and runs perfectly on Linux CI, then fails to build or behaves incorrectly on macOS developer machines or BSD-based hosts.
Fix: `epoll` is Linux-specific. `kqueue` is BSD/macOS. `IOCP` is Windows. Unless your deployment target is strictly Linux, use an abstraction layer: libuv, libevent, the platform abstraction in your language runtime (asyncio, Tokio, the Go runtime's netpoller). If you do use epoll directly for performance reasons on Linux, explicitly document the platform requirement and provide a fallback path or clear build error for other platforms.

**Pitfall 6: Treating the hidden thread pool as infinite**
The tell: file I/O operations that are individually fast become slow under concurrent load. Latency is low when the server handles few requests, but file-backed responses stall when hundreds of requests hit simultaneously.
Fix: libuv and equivalent libraries handle file I/O via a thread pool of fixed size (libuv defaults to four threads). When more than four file I/O operations are in flight simultaneously, the extras queue. Increase the pool size via the runtime's configuration mechanism (`UV_THREADPOOL_SIZE` for libuv-based runtimes), or architect around it — cache aggressively, use a purpose-built async file I/O mechanism where available, or acknowledge that file-I/O-heavy code benefits from a blocking thread pool model rather than an event loop.

---

## Terms used

- **Blocking I/O**: a mode of operation in which a syscall (such as `read()` or `accept()`) puts the calling thread into the blocked/sleeping state until the operation can complete; the thread is off the CPU but occupies kernel and memory resources.

- **Non-blocking I/O**: a mode (set with `O_NONBLOCK`) in which I/O syscalls return immediately with `EAGAIN`/`EWOULDBLOCK` if the operation cannot complete instantly, rather than sleeping; alone, non-blocking I/O requires a readiness check to avoid busy-looping.

- **EAGAIN / EWOULDBLOCK**: the `errno` value returned by a non-blocking syscall when the requested operation cannot complete without blocking; means "try again later" — not an error, a signal to re-register for readiness.

- **Readiness multiplexing**: a technique where a single thread registers interest in multiple file descriptors and asks the kernel to sleep until one or more are ready to perform I/O without blocking; implemented by `select`, `poll`, `epoll`, and `kqueue`.

- **select**: the oldest POSIX readiness multiplexing syscall; uses bitmasks of fds; limited by `FD_SETSIZE` (commonly 1024) and requires rescanning the full set on each return.

- **poll**: a POSIX readiness multiplexing syscall that uses an array of `pollfd` structures; removes the fd-number limit of `select` but still scans the full array per call — O(n) per wakeup.

- **epoll**: Linux-specific kernel mechanism for scalable readiness multiplexing; fds are registered once with `epoll_ctl()`; `epoll_wait()` returns only ready events, not the full set — O(1) registration, O(k) wakeup where k is ready-fd count.

- **kqueue**: BSD/macOS equivalent of epoll; uses `kevent()` calls to register interest and wait; similarly returns only fired events.

- **Event loop**: the programming structure that wraps readiness multiplexing: register fds and callbacks, sleep in the kernel until events arrive, dispatch callbacks for ready events, repeat; the architecture of nginx, Node.js, asyncio, and most high-scale I/O servers.

- **C10k problem**: the scalability challenge of handling ten thousand simultaneous connections on a single server; coined to describe why thread-per-connection models break at scale; motivates event loops and readiness multiplexing.

- **Thread-per-connection**: the model in which each incoming connection is handled by a dedicated thread; simple and readable; breaks at high connection counts due to stack memory, kernel thread overhead, and context-switch cost.

- **Thread pool**: a fixed set of worker threads that pull tasks from a queue; bounds memory and scheduling overhead; used inside event loop runtimes to handle operations that cannot be made truly async (file I/O, DNS).

- **Don't block the event loop**: the cardinal rule of event-loop programming — event loops are cooperative, not preemptive; a callback that does not return holds the loop thread and freezes all other connections until it finishes; CPU-heavy work must be offloaded.

- **Cooperative scheduling**: a concurrency model in which tasks (callbacks, coroutines) voluntarily yield control back to the scheduler; contrast with preemptive scheduling (Rung 2), where the OS forcibly switches tasks at the end of a time slice regardless of what the task is doing.

- **Backpressure**: the mechanism by which a consumer that cannot keep up signals the producer to slow down; in event loops, if a client's socket send buffer is full, `write()` returns `EAGAIN`, which is the kernel signaling backpressure; it must be handled explicitly.

- **File descriptor**: a small non-negative integer that indexes into a per-process table of open files, sockets, pipes, and other kernel objects; the abstraction that `epoll` and `kqueue` operate on.

- **Context switch**: the act of saving one thread's CPU state and loading another's; costs time and cache space; a key reason why many threads at high idle counts is expensive even when those threads do no computation.

- **Blocked / sleeping state**: the kernel scheduling state a thread enters when it is waiting for an event (I/O, lock, timer) and has no work to do; the thread is off the CPU; blocking I/O causes a thread to enter this state inside a syscall.

- **CPU-bound**: describes work whose duration is dominated by computation rather than waiting for I/O; CPU-bound callbacks must not run on an event loop thread without offload because they hold the thread and stall all other connections.

- **I/O-bound**: describes work whose duration is dominated by waiting for I/O operations (network, disk) rather than computation; I/O-bound workloads are the ideal case for event loops because the thread spends most of its time doing useful dispatch, not waiting.

- **Syscall**: a request from user-space code to the kernel to perform a privileged operation; `read()`, `write()`, `epoll_wait()`, `accept()` are all syscalls; the blocking vs. non-blocking distinction governs whether a syscall sleeps or returns immediately.

- **Stack**: the per-thread region of memory that holds call frames, local variables, and return addresses; thread stacks consume memory proportional to the number of threads; a key cost driver in the thread-per-connection model.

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
Rung 10 asks you to read a *live system* — a production machine under real load — and synthesize everything: processes, scheduling, virtual memory, file descriptors, syscalls, signals, IPC, and now I/O models, all at once. You will encounter systems where an event loop server is running inside a container, where cgroup CPU limits cause the event loop thread to be throttled, where OOM kills take out the worker thread pool, and where strace reveals that an "async" library is making synchronous DNS calls in the loop thread. All of those diagnoses require the vocabulary from every rung. Rung 10 is the integration layer — your job there is not to learn new primitives but to fuse the ones you have into a live, tool-driven reading of a running machine.
