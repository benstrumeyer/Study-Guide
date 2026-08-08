# The Multiplexer

> One doorman, ten thousand doorbells — epoll is how a single thread answers every ringing socket without ever standing in front of a door it doesn't need to.

**Tier:** Rung 5 — The Multiplexer
**Lesson handle:** *epoll is one doorman watching ten thousand doorbells — Node and nginx are just loops asking "who rang?"*

---

## Intuition

Picture an apartment building with ten thousand units, each with its own doorbell. The old way to staff this building: hire ten thousand doormen, one per door, each one standing there doing nothing until their specific bell rings. That's thread-per-connection. It works fine for ten doors. At ten thousand doors you've hired ten thousand people, and payroll (context-switch overhead, per-thread stack memory, scheduler bookkeeping) crushes you before a single package gets delivered. This is the wall known as **C10K** — the point in the late 1990s where "one OS thread per connection" stopped being an engineering choice and became a load-bearing failure mode.

The fix isn't a smarter doorman-hiring algorithm. It's replacing the doormen with *one* person and a panel of ten thousand lights. Every doorbell wires to a light on the panel instead of to a dedicated human. That one person's entire job is: stare at the panel, and when a light turns on, go answer that specific door. They are never standing at a door that isn't ringing. They are never idle-but-assigned. One person, ten thousand potential callers, and the only work performed is work that's actually ready.

That panel is `epoll`. The one person is the event loop. And "ready" is the key word — the doorman isn't told *what the visitor wants*, only *that someone is there*. Figuring out what they want (reading the actual bytes off the socket) is still a separate step the doorman does after the light tells them where to look. This distinction — being told a door is ready to be answered, versus being told the whole delivery has already been carried up and left on the table — is readiness vs completion, and it's the seam that separates epoll-style I/O from newer completion-based models. epoll tells you *where to look*, not *what's there*.

## What's actually happening

### Blocking I/O and why thread-per-connection dies

A normal blocking `read()` on a socket does exactly what it sounds like: the calling thread parks until data shows up. If nginx or your app server spun up one OS thread per client connection, each thread would spend nearly its entire life blocked inside `read()`, waiting. The kernel still has to schedule those threads, give each one a stack (typically megabytes, not bytes), and context-switch between them. At 10,000 concurrent idle-but-connected clients — completely normal for a chat app, a long-poll API, or anything holding connections open — you have 10,000 threads that exist purely to wait. The machine grinds down not from *work* but from *bookkeeping about waiting*.

**Non-blocking I/O** changes the contract: instead of parking until data arrives, the syscall returns immediately, either with the data or with an error meaning "nothing's ready yet, ask me later." That solves the parking problem but creates a new one — if you have one thread and ten thousand sockets, and none of them block, how does that thread know *which* of the ten thousand actually has something to do? Calling `read()` on all ten thousand every loop iteration just to find the three that are ready is its own disaster — that's the naive `select()`/`poll()` approach, and it's O(n) per wakeup, which falls over long before C10K.

### epoll: readiness notification that scales

`epoll` is the Linux answer: register your sockets once, then ask the kernel "which of these are ready?" and get back *only* the ready ones — not a scan of everything, a direct list. The kernel maintains the interest list internally (an event source tied to file descriptors) so the cost of `epoll_wait` scales with the number of *ready* events, not the number of *registered* ones. That's the whole trick. Ten thousand registered, idle sockets cost you nothing per wakeup; three ready sockets cost you exactly three entries in the return list.

The syscall trio, concretely:

```c
int epfd = epoll_create1(0);

struct epoll_event ev = { .events = EPOLLIN, .data.fd = sockfd };
epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &ev);

struct epoll_event ready[64];
int n = epoll_wait(epfd, ready, 64, -1);   // blocks until at least one fd is readable
```

- `epoll_create1` makes the panel itself — one epoll instance (`epfd`), independent of how many doorbells eventually wire into it.
- `epoll_ctl` wires a doorbell to the panel. `EPOLL_CTL_ADD` registers `sockfd` for `EPOLLIN` (readable) events; there's also `EPOLL_CTL_MOD` to change what you're watching for on an existing fd, and `EPOLL_CTL_DEL` to unwire it.
- `epoll_wait` is the doorman standing at the panel. It blocks (here, `-1` means "wait forever") until at least one registered fd is ready, then fills `ready[]` with only the fds that actually have something to say and returns `n`, the count.

One `epfd` can have thousands of fds registered against it. `epoll_wait` never walks all of them to figure out who's ready — the kernel already knows, because it updates its own internal readiness list as data arrives on each socket, and epoll_wait just hands you the current contents of that list.

### Level-triggered vs edge-triggered

There are two ways epoll can report "ready," and mixing them up produces some of the ugliest, hardest-to-reproduce bugs in this whole area.

**Level-triggered (the default, `EPOLLIN`)** means: as long as there is unread data sitting in the socket's buffer, `epoll_wait` will keep telling you that fd is ready, every single call, until you actually read all of it. This is forgiving — if you read *some* of the available data and move on to service other fds, the socket just stays "ready" and you'll be reminded next time around. It behaves the way you intuitively expect a doorbell to behave: the light stays on until someone actually answers the door.

**Edge-triggered (`EPOLLET`)** means: you are notified exactly once, at the *transition* from not-ready to ready — the moment new data arrives. If you don't drain the socket completely on that notification (loop `read()` until you get `EAGAIN`), no more notifications are coming for that data. It's like a doorbell that only rings once, on the exact moment a new visitor first steps into the lobby — if you weren't listening, or you got distracted mid-delivery, no more rings alert you that the visitor is still there. Edge-triggered is more efficient (fewer epoll_wait wakeups) but strictly demands the consuming code loop until it hits `EWOULDBLOCK`/`EAGAIN` on every readiness event, or data silently stalls in the buffer with no future notification to remind you it's there. This is precisely why the concept note in the ladder calls out that level- vs edge-triggered "matters for the code that consumes readiness" — get the drain loop wrong under edge-triggered and you've built a event loop with an invisible off-by-one connections that just... stop.

### How nginx and Node actually use this

**nginx** runs a small, fixed pool of worker *processes* — typically one per CPU core, set by `worker_processes`. Each worker runs its own event loop around epoll (nginx calls this the epoll *event module*, one of several pluggable I/O backends it supports), and each worker independently holds thousands of connections. This is why nginx tuning talks about `worker_connections` (the per-worker fd ceiling) multiplied by `worker_processes` for total capacity, and why one worker pegged at 100% CPU doesn't take down the others — they're separate processes with separate epoll instances.

**Node.js** takes a different shape: a single main thread runs *the* event loop, and under the hood that event loop is built on **libuv**, which on Linux wraps epoll for network I/O (and uses a separate thread pool for things the OS can't do async, like some filesystem calls and DNS). When you write `server.on('connection', ...)` in Node, you are, at the syscall layer, registering a callback that libuv's epoll loop will eventually notice is ready and invoke. This is why a single Node process can hold ten thousand open sockets on modest hardware and feel totally idle at 0% CPU while doing it — those ten thousand sockets aren't costing anything until their doorbells actually ring.

### Why CPU-bound work stalls every connection

Here's the part that trips people up in production, and it's the direct, unavoidable consequence of the single-loop design: **the event loop is one thread**. It alternates between "ask epoll who's ready" and "run the callback for each ready fd." If one of those callbacks does something CPU-heavy and synchronous — parsing a huge JSON payload, running a regex against a pathological input, doing a tight synchronous loop over a large array — the loop cannot go back to `epoll_wait` until that callback returns. Every other connection, including ones with data sitting ready right now, waits. Not because they're not ready — because the one doorman is still standing at a different door doing something that isn't answering it.

This is the single most important operational consequence of this whole rung: in a single-threaded event-loop server, **one slow synchronous handler stalls every connection on that process**, not just the one that triggered it. It's the direct opposite of the thread-per-connection model, where one slow request only ever blocks its own thread. You traded "ten thousand threads of overhead" for "one shared lane that everyone must take turns in" — and the price of that trade is that anyone hogging the lane blocks the whole building.

### Listen backlog and accept queues

Before any of this readiness machinery even applies to a *new* connection, that connection has to be accepted. A listening socket has a backlog — a queue of completed-but-not-yet-accepted TCP connections, sized by the second argument to `listen()` (and capped by kernel settings). If your app's event loop is busy running that slow synchronous handler from the paragraph above, it's also not calling `accept()`, and new connections pile up in that backlog instead of ever reaching your code. Once the backlog is full, the kernel starts refusing new connection attempts outright — from the client's perspective this looks like the server timed out or actively refused the connection, even though the process is technically alive.

You can observe this queue directly and see exactly this symptom mid-incident:

```
$ ss -tan
State      Recv-Q Send-Q Local Address:Port   Peer Address:Port
LISTEN     412    511    0.0.0.0:8080         0.0.0.0:*
```

On a `LISTEN` line, `Recv-Q` is the current depth of the accept queue and `Send-Q` is the configured backlog limit — so `412` against a `511` backlog means the queue is nearly full: the app isn't calling `accept()` fast enough to keep up, and it's about to start silently dropping new connection attempts. This is the same tool and the same reading covered in [tools.md](../tools.md)'s `ss` section — it's worth internalizing that a stalled event loop and a filling accept queue are the same failure, observed from two different vantage points.

Here's the shape of the whole story end to end — a new connection's path from wire to your callback, and where a CPU-bound handler jams the works:

```mermaid
flowchart TD
    A["New TCP connection arrives"] --> B["Kernel completes handshake<br/>queues in listen backlog"]
    B --> C{"Is the event loop<br/>calling accept?"}
    C -->|"yes, loop is free"| D["accept returns new fd<br/>epoll_ctl registers it"]
    C -->|"no, loop stuck in<br/>a synchronous handler"| E["Connection sits in backlog"]
    E --> F{"Backlog fills up?"}
    F -->|yes| G["Kernel refuses new connections<br/>client sees timeout/refused"]
    F -->|"not yet"| E
    D --> H["epoll_wait reports fd ready<br/>on future data"]
    H --> I["Callback runs"]
    I --> J{"Callback is CPU-bound<br/>and synchronous?"}
    J -->|yes| K["Loop cannot return to epoll_wait<br/>every other ready fd waits too"]
    J -->|no, async/quick| H
```

And the readiness cycle itself, as a conversation between the loop and the kernel:

```mermaid
sequenceDiagram
    participant App as Event loop
    participant Kernel as Kernel/epoll
    App->>Kernel: epoll_ctl ADD sockfd (EPOLLIN)
    loop Forever, one thread
        App->>Kernel: epoll_wait(epfd, ready, 64, -1)
        Kernel-->>App: returns fds that are actually readable
        App->>App: run callback for each ready fd
        App->>Kernel: read(fd) drains available data
    end
```

Notice the loop body: `epoll_wait` blocks *the whole time* there's nothing to do, costing zero CPU, and the moment it returns, the app's own callback execution is the only thing standing between "loop is free again" and "loop is stuck." That's the entire mental model this rung asks you to hold: readiness notification is nearly free; what you *do* with each notification is the only thing that can hurt you.

## The workflow (copy this)

This is the diagnostic sequence for "connections are slow / hanging / getting refused" on an epoll-based server (nginx, Node, most modern async servers).

1. **Confirm the process is actually alive and not swapped/killed.** `ps aux | grep <process>` — if it's gone, this isn't a multiplexer problem, it's Rung 6/7/8 territory (OOM, crash, signal).

2. **Check the accept queue on the listening socket.** `ss -tan | grep LISTEN` for the port in question. `Recv-Q` climbing toward `Send-Q` (the backlog) means new connections aren't being accepted fast enough — the event loop is busy or blocked, not "the network is broken."

3. **Form the hypothesis: is the loop blocked, or just genuinely overloaded?** Check CPU for that process/worker. A single core pegged at 100% (visible in `htop`'s per-core view) with the accept queue filling is the single-threaded-hot-loop signature — one callback is hogging the loop. Low CPU with a filling queue instead points at something else entirely (the process is stuck in D-state on I/O, or actually deadlocked — different diagnosis, different rung).

4. **If CPU is pegged and it's a Node process, find the synchronous culprit.** This is where you'd reach for `perf` and a flame graph (Rung 10) if you have the access and it's warranted — the wide plateau in an on-CPU flame graph is your blocking handler. Short of that, a stack sample or knowing your own code (regex on user input, synchronous JSON.parse on a huge body, a tight loop over an unbounded array) usually points straight at it.

5. **For nginx specifically, check whether it's one worker or all of them.** `ps aux | grep nginx` shows the worker processes; if only one is pegged, that's one worker's connections stalling while the rest of the pool is fine — confirms the per-process isolation is doing its job, and the fix is in whatever that one worker is executing (a slow upstream, a pathological request), not the whole fleet.

6. **Fix at the right layer.** The multiplexer itself is not what's broken — it's doing exactly what it's built to do (report readiness cheaply). The fix is always in what runs *after* readiness is reported: move CPU-bound work off the loop (a worker thread, a worker process, a queue), bound the size of synchronous operations, or increase parallelism (more nginx workers, cluster mode in Node) if the load is legitimately more than one loop can serve.

## Produce the artifact

The artifact for this rung is a live before/after read of the accept queue that ties the concept to something you actually ran, not just a definition you can recite.

```
$ ss -tan | grep :8080
LISTEN     0      511    0.0.0.0:8080         0.0.0.0:*
```

Healthy: `Recv-Q` is `0` (or small and stable) — every completed connection is being accepted about as fast as it arrives.

Now put load on it while a synchronous handler is running (a deliberately blocking route is the easiest way to reproduce this on your own box — a handler that does something like a tight CPU loop for a second or two before responding), and read it again mid-storm:

```
$ ss -tan | grep :8080
LISTEN     498      511    0.0.0.0:8080         0.0.0.0:*
```

`Recv-Q` jumped to `498` against a `511` backlog while the process is technically still up and technically still "running." That gap between "the process is alive" and "the process is actually answering the door" *is* the artifact — it's the difference `top`'s process list alone will never show you, because from `top`'s point of view the process just looks busy, not stalled. Pair that reading with `ps aux` or `htop` showing one core pinned at 100%, and you have the full diagnostic pair: high CPU on the process, growing `Recv-Q` on its listening socket, same incident, two vantage points, one conclusion — the event loop is stuck executing a handler and isn't coming back to `accept()` or `epoll_wait()` until it finishes.

## Pitfalls

- **Assuming a live process means a healthy process.** A Node process stuck in a synchronous handler is 100% alive, still appears in `ps`, and is completely deaf to new work. "Is it running" and "is it answering" are different questions, and only the second one matters to a user hitting refresh.

- **Blaming the network when the real problem is the accept queue.** "Connections are timing out" gets misdiagnosed as a network issue constantly. Check `ss -tan` on the listening socket before you touch a firewall rule or a load balancer config — a filling accept queue with a healthy network underneath produces the exact same user-facing symptom as an actual network outage.

- **Writing edge-triggered code that doesn't drain the socket.** If you ever hand-roll epoll (rare in application code — usually you're one layer above it in libuv or nginx's own abstraction — but it happens in low-level services), forgetting to loop `read()` to `EAGAIN` under `EPOLLET` means data silently stops flowing on that connection with no error and no further notification. It looks like the peer stopped sending, when really you stopped listening.

- **Treating "the event loop" as magic instead of "epoll_wait in a while loop."** Once you've internalized the syscall trio, `event loop` stops being a mystical framework concept and becomes a specific, boring, mechanical thing: block on `epoll_wait`, iterate the ready list, run callbacks, repeat. That demystification is the actual point of this rung — it's what lets you reason about *why* a slow callback breaks everything else, instead of just being told that it does.

- **Assuming more `worker_processes` or more Node cluster workers is a free fix.** It buys you more independent event loops (more doormen, each with their own panel), which does help when load is legitimately parallel. It does nothing for a single request that's pathologically slow on its own — that request still stalls whichever one loop it lands on. Scaling out workers and fixing a blocking handler are solving two different problems that happen to produce the same symptom.

- **Confusing "high load average" from Rung 3 with this rung's stall.** A stalled event loop from a CPU-bound handler shows up as high `%us` and a pegged core, not as the D-state-driven load average inflation covered in Rung 3. Different mechanism, similar-sounding "the box feels slow" complaint — the CPU-state line in `top` is what tells them apart.

## Terms used

- **C10K** — the historical shorthand for the "ten thousand concurrent connections" scaling wall that thread-per-connection architectures hit; the problem epoll-style multiplexing exists to solve.
- **blocking I/O** — a syscall (like a plain `read()`) that parks the calling thread until the operation completes.
- **non-blocking I/O** — a syscall that returns immediately, either with data or with an indication that none is available yet, so the caller never parks.
- **readiness vs completion** — readiness notification (epoll) tells you an fd *can* be read/written now, and you still have to perform the I/O yourself; completion notification tells you an I/O operation already finished and here's the result. epoll is a readiness model.
- **epoll_create1 / epoll_ctl / epoll_wait** — the three syscalls that make up the epoll interface: create an epoll instance, register/modify/remove interest in a file descriptor, and block until some registered fd is ready.
- **level-triggered** — the default epoll notification mode: you keep getting notified about an fd as long as unread data (or writable space) remains on it.
- **edge-triggered (`EPOLLET`)** — a notification mode where you're told only once, at the transition into readiness; the consumer must fully drain the fd on each notification or miss future data silently.
- **event loop** — the pattern of repeatedly calling `epoll_wait` (directly or via a library like libuv) and dispatching callbacks for whatever comes back ready.
- **libuv** — the C library underneath Node.js that implements its event loop, wrapping epoll on Linux for network I/O and a thread pool for blocking operations the OS can't do asynchronously.
- **listen backlog** — the size limit, set via `listen()`, on the queue of completed-but-not-yet-accepted TCP connections a listening socket will hold.
- **accept queue** — the actual queue of those completed, waiting connections; its current depth is what `ss -tan`'s `Recv-Q` column shows on a `LISTEN` line.
- **worker_processes / worker_connections** — nginx configuration directives controlling how many worker processes run (each with its own event loop) and how many connections each one may hold open at once.

## Going deeper

- [../concepts.md](../concepts.md) — the full ten-rung ladder this lesson belongs to; Rung 4 (fd limits) and Rung 9 (the 3am tool belt, including `ss`) are the closest neighbors.
- [../tools.md](../tools.md) — the `ss` entry covers the accept-queue and socket-state reading used throughout this lesson in full depth, including the `CLOSE-WAIT`/`TIME-WAIT`/retransmit distinctions this lesson didn't need but the next incident might.
- [../../networking/_index.md](../../networking/_index.md) — TCP handshake mechanics, backlog tuning, and the wire-level detail underneath "a connection completes and joins the accept queue."
- [../../nodejs/_index.md](../../nodejs/_index.md) — libuv, the event loop phases, and Node-specific patterns for keeping CPU-bound work off the main thread (worker threads, clustering).
- [../../concurrency/_index.md](../../concurrency/_index.md) — the broader landscape of concurrency models this single-threaded-loop-plus-multiplexer approach sits within, alongside thread pools and actor models.
