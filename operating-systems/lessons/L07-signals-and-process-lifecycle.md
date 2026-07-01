# L07 — Signals and the Process Lifecycle

> **Fire alarm, not a phone call**: a signal interrupts your process asynchronously — some you can choose how to handle, one (SIGKILL) yanks you out of the building with no chance to grab your coat.

**Tier:** Advanced  ·  **Lesson handle:** A graceful-shutdown handler design (pseudocode or real code) that traps SIGTERM, drains in-flight work, and exits cleanly — plus a written explanation of zombie processes, why SIGKILL cannot be caught, and the PID 1 reaping problem.

---

## Intuition

Imagine you are in the middle of assembling a complicated piece of furniture. The instructions are spread out on the floor, screws are sorted into piles, the half-built frame is balanced on a chair. Now picture two very different interruptions.

The first is a phone call. It is a polite, synchronous request. You finish tightening the bolt in your hand, set down the screwdriver, walk to the phone, and decide whether to answer. You are in control of when the conversation happens. This is how most software communication works — a request arrives in a buffer, your code polls or blocks on it when it is ready, and you handle it on your own schedule.

The second interruption is a fire alarm. It does not wait for you to finish the bolt. The moment it sounds, your program counter is hijacked — the OS taps you on the shoulder mid-instruction-stream and says "deal with this now." You can decide *how* to respond (evacuate calmly, grab your keys, take the stairs) or you can have a pre-registered response ("always evacuate immediately"). But there is one alarm — SIGKILL — that does not even give you that choice. Someone pulls that alarm and the sprinkler system drops the ceiling on you. No coat, no keys, no clean shutdown. You are simply gone.

Signals are the fire-alarm mechanism of Unix. They are asynchronous notifications delivered by the kernel to a running process. Understanding them is the difference between a service that shuts down gracefully — flushing buffers, completing in-flight requests, releasing locks — and one that leaves a database half-written and its clients holding dead connections.

The lifecycle of a process is the larger story signals fit inside. Processes are born via `fork`, replaced with new programs via `execve`, and die by calling `exit` or by receiving a fatal signal. But dying is not instantaneous: a dead process lingers as a *zombie* until its parent collects its exit status. Orphans, zombies, and the special responsibilities of PID 1 all grow from this single lifecycle.

---

## What's actually happening

### The common signals and their meaning

Signals are small integers. The kernel defines a fixed vocabulary — typically around 30 to 35 standard signals depending on the platform — and each has a name, a number, a default action, and a story about when it arrives.

**SIGINT (signal 2)** is what happens when you press Ctrl-C in a terminal. The terminal driver sends it to the foreground process group. Its default action is to terminate the process. Interactive programs — shells, REPLs, long-running CLI tools — typically catch it to do a clean stop or to ask "are you sure?"

**SIGTERM (signal 15)** is the polite stop. It is what `kill` sends by default when you run `kill <pid>` without a signal number. It is what orchestrators send when they want a service to stop. The default action is also termination, but unlike SIGKILL, it can be caught. A well-written daemon intercepts SIGTERM, does its cleanup work, and then exits voluntarily. This is the foundation of graceful shutdown.

**SIGKILL (signal 9)** is the uncatchable terminator. The kernel delivers it directly — it never reaches your signal handler. There is no way to catch it, block it, or ignore it. This is by design: if a process has gone rogue or wedged, the operator must have a way to end it unconditionally. `kill -9` is the last resort. A process killed this way leaves no chance for cleanup.

**SIGSTOP and SIGCONT** are a pair. SIGSTOP suspends a process — it stops running and waits. SIGCONT resumes it. Like SIGKILL, SIGSTOP cannot be caught or ignored. This is how the shell implements job control: Ctrl-Z sends SIGSTOP to the foreground job, `fg` or `bg` sends SIGCONT to resume it.

**SIGHUP (signal 1)** originally meant the terminal line had "hung up" — the modem disconnected. In modern systems, daemons repurpose it as a reload signal: "re-read your config file without restarting." You will see this pattern constantly: `kill -HUP <nginx-pid>` to reload nginx config. Background processes that lose their controlling terminal also receive SIGHUP, which is why programs run under `nohup` ignore it.

**SIGCHLD** is sent to a parent process when one of its children changes state — exits, stops, or resumes. The default action is to ignore it, but a parent that wants to track children registers a SIGCHLD handler (or uses `waitpid` with `WNOHANG` inside one) to collect exit statuses without blocking. More on this when we get to zombies.

**SIGSEGV (signal 11)** arrives when a process attempts an illegal memory access — reading an unmapped address, writing to a read-only page, dereferencing a null pointer. This was covered in Rung 3 (virtual memory). The kernel's MMU detects the page-table violation and delivers SIGSEGV. The default action is to terminate the process and generate a core dump. You can technically catch SIGSEGV, but unless you are writing a JVM-style runtime or a fault-isolation layer, catching it is almost always the wrong move — by the time it fires, memory is likely corrupt.

**SIGPIPE (signal 13)** is delivered when you write to a pipe or socket whose read end has been closed. The classic example: `cat file | head -n 5`. After `head` reads its five lines and exits, `cat` tries to write more data into the pipe — SIGPIPE arrives. The default action is termination, which is usually fine for shell pipelines. Long-running servers must handle this differently: either catch SIGPIPE and ignore it, or set the `SO_NOSIGPIPE` socket option (platform-specific) or use the `MSG_NOSIGNAL` flag on `send`. Without care, a single client disconnecting can silently kill your server.

### Catchable vs. uncatchable — and why kill -9 always wins

Every signal falls into one of three dispositions you can configure:

1. **Default action** — whatever the kernel does if you have not registered a handler. Common defaults: terminate, terminate with core dump, ignore, stop.
2. **Custom handler** — a function you register that runs when the signal arrives. The OS saves the process state, runs your handler, then resumes where it left off (or your handler calls `exit`).
3. **Ignored** — you tell the kernel to discard the signal entirely.

The exceptions are SIGKILL and SIGSTOP. They cannot be caught, blocked, or ignored. This is an architectural guarantee. The kernel needs an unconditional way to terminate or suspend any process, otherwise a buggy or malicious program could make itself immortal by catching every signal.

The signal mask is a per-thread bitmask that tells the kernel which signals are currently blocked (not yet delivered, queued for later). You can block signals around a critical section to prevent a handler from firing at an inopportune moment — but again, SIGKILL and SIGSTOP bypass the mask entirely.

### The lifecycle: fork → execve → run → exit → zombie → reap

Understanding process lifecycle turns several mysteries into obvious consequences.

**fork** clones the calling process. The child gets a copy of the parent's virtual address space, open file descriptors, signal dispositions, and nearly everything else. The one thing that differs is the return value of `fork` itself: the parent receives the child's PID, the child receives zero. This is how the parent knows it is the parent and the child knows it is the child.

The copy-on-write optimization (covered in Rung 3) means the kernel does not actually duplicate all those memory pages immediately. Both processes share the same physical pages, marked read-only. The first write to any page triggers a page fault, and only then does the kernel make a private copy for the writer. `fork` is therefore cheap for processes that immediately call `execve`.

**execve** replaces the calling process's memory image with a new program. The text segment, data segment, heap, and stack are all replaced. What is *not* replaced: the PID, the open file descriptors (unless they have the close-on-exec flag set), and the process's position in the process table. This is why you can open a log file before `exec`ing a child and the child inherits the open file descriptor.

The `fork`+`execve` dance is the universal Unix recipe for launching a child program. `fork` to create a copy; `execve` in the child to replace its image with the new program; the parent calls `wait` to synchronize with the child's completion.

**exit** begins the death sequence. The process closes its file descriptors, frees its heap memory, flushes stdio buffers — but it does *not* immediately disappear from the process table. The kernel retains a stub: the process's PID, its exit status (the integer passed to `exit`), some timing and resource usage information. This stub exists so the parent can read it. At this point the process is a **zombie**.

**wait / waitpid** is how the parent collects the child's exit status. Calling `wait` blocks until any child exits and returns the child's PID and status. `waitpid(pid, &status, options)` targets a specific child. Once the parent calls `wait`, the kernel removes the zombie from the process table. The process is fully gone.

A zombie is harmless in small numbers — it is just a row in a table. But a parent that never calls `wait` will accumulate zombies for every child it spawns. Each zombie holds a PID, and PID space is finite. Exhaust the PID space and no new processes can be created on the system. Zombie accumulation is a real operational hazard in servers that spawn many short-lived child processes.

### Zombies and orphans — the two failure modes

**Zombie** (also called a defunct process): a child has exited but the parent has not yet called `wait`. The child's entry in the process table still exists. You will see it in `ps` output as state `Z` with the label `<defunct>`. The fix is always in the parent: call `wait`, register a SIGCHLD handler that calls `waitpid` in a loop, or set `SIGCHLD` to `SIG_IGN` on Linux (which tells the kernel to auto-reap children).

**Orphan**: the parent exits before the child. The child is now running with no parent to call `wait` on it. The kernel handles this automatically: orphaned processes are reparented to PID 1 (the init process). PID 1 is specifically designed to periodically call `wait` to reap any children that get reparented to it. This is one of the core duties of an init system.

The two cases are opposite asymmetries in the parent-child relationship. A zombie has no parent who cares to collect; an orphan has no parent at all.

### Async-signal-safety — the hidden constraint inside handlers

Signal handlers execute asynchronously — they can interrupt your process at virtually any point, including in the middle of a call to `malloc`, `printf`, or any other library function. This creates a subtle hazard: if your main code is halfway through `malloc` (which holds a lock over the heap data structure) and your signal handler also calls `malloc`, you have a deadlock or heap corruption.

The POSIX standard defines a list of **async-signal-safe** functions — functions that are safe to call from within a signal handler. The list is deliberately short: `write` (the raw syscall, not `printf`), `_exit`, `signal`, `kill`, `read`, and a handful of others. Notably absent: `malloc`, `free`, `printf`, `fprintf`, `fflush`, all of `stdio`.

The practical implication: signal handlers should do as little as possible. The safest pattern is to set a volatile flag (`volatile sig_atomic_t shutdown_requested = 1`) and return immediately. Your main loop checks the flag and acts on it. This moves all the interesting logic out of the handler and into normal program flow where you can use any function you like.

---

## The workflow (copy this)

**Designing a graceful shutdown for a server process:**

1. **Identify what needs draining.** What is "in-flight"? HTTP requests being processed? Database transactions in progress? Messages dequeued but not yet acknowledged? Write this list down. It becomes your shutdown checklist.

2. **Stop accepting new work.** On SIGTERM, the first action (or shortly after receiving the signal) is to stop accepting new connections or pulling new messages. For a TCP server this means stopping `accept`. For a message consumer this means stopping the poll loop. New work arriving after this point will be handled by another instance (your orchestrator will route it elsewhere).

3. **Drain existing work with a timeout.** Wait for in-flight work to complete. Set a deadline — typically the same as or shorter than your orchestrator's grace period. If work does not complete within the deadline, log what was abandoned and exit anyway. An infinite drain is not graceful; it is a hang.

4. **Release resources in the right order.** Close database connections after transactions complete, not before. Flush write buffers before closing file descriptors. Release locks. The order matters because resources depend on each other.

5. **Exit with a meaningful code.** `exit(0)` for clean success, a non-zero code for abnormal exit. Your orchestrator and monitoring system use this.

6. **Handle the second signal.** If the user or orchestrator sends a second SIGTERM (or SIGINT) before the drain completes, exit immediately. Do not wait for the full drain again. A common pattern: first signal sets `shutdown_requested = 1`; second signal sets `immediate_exit = 1` (or just calls `_exit` directly).

7. **Test it.** Send SIGTERM to a running instance and verify the logs show the drain sequence. Then test the timeout path by artificially slowing down a handler. Then test the second-signal path. These are all real operational scenarios.

---

## Produce the artifact

### Graceful-shutdown handler template (pseudocode)

```
# Module-level shutdown state
volatile shutdown_requested = false
volatile immediate_exit = false

# Registered at startup for SIGTERM and SIGINT
function handle_shutdown_signal(signal_number):
    if shutdown_requested:
        # Second signal: abandon the drain and exit now
        log("second signal received, forcing exit")
        _exit(1)
    shutdown_requested = true
    log("shutdown signal received, draining...")
    # Return immediately — do not do heavy work here

# Registered at startup for SIGPIPE
function handle_sigpipe(signal_number):
    # Ignore — handle broken pipes at the call site (check write return value)
    pass

# Main setup
function main():
    register_handler(SIGTERM, handle_shutdown_signal)
    register_handler(SIGINT,  handle_shutdown_signal)
    register_handler(SIGPIPE, handle_sigpipe)   # or SIG_IGN

    server.start_accepting()

    while not shutdown_requested:
        request = server.accept_or_timeout(timeout_ms=100)
        if request:
            in_flight.add(spawn_handler(request))
        reap_completed_handlers(in_flight)

    # Drain phase
    log("draining", len(in_flight), "in-flight requests")
    deadline = now() + DRAIN_TIMEOUT_SECONDS
    while in_flight and now() < deadline:
        reap_completed_handlers(in_flight)
        sleep(10ms)

    if in_flight:
        log("WARNING: abandoning", len(in_flight), "requests after timeout")

    # Ordered teardown
    db_pool.close()
    metrics.flush()
    log("clean exit")
    exit(0)
```

### Lifecycle and reaping checklist

```
PROCESS LIFECYCLE CHECKLIST
============================

Birth
[ ] fork() called — child receives PID 0 return, parent receives child PID
[ ] In child: execve() replaces image (or child does work and exits)
[ ] In parent: save child PID for later waitpid()

Signal handling setup (at startup, before accepting work)
[ ] SIGTERM handler registered (graceful drain)
[ ] SIGINT  handler registered (Ctrl-C clean stop, same logic as SIGTERM)
[ ] SIGPIPE handler registered or ignored (do NOT let it kill the server)
[ ] SIGCHLD handler registered if spawning child processes
[ ] Signal handlers are async-signal-safe (set flag only, no malloc/printf)

Graceful shutdown sequence
[ ] Stop accepting new connections / messages
[ ] Drain in-flight work with a bounded timeout
[ ] Handle second signal (force-exit if drain hasn't finished)
[ ] Close resources in dependency order (DB after txns, files after flushes)
[ ] Exit with code 0 (success) or non-zero (abnormal)

Zombie prevention
[ ] Every spawned child has a corresponding waitpid() call somewhere
[ ] OR: SIGCHLD handler calls waitpid(WNOHANG) in a loop
[ ] OR: double-fork if you genuinely want fire-and-forget children
[ ] Check ps / top output under load: no <defunct> processes accumulating

PID 1 / container checklist
[ ] App is NOT running as PID 1 directly (use tini, dumb-init, or the
    orchestrator's init option — e.g. docker run --init)
[ ] OR: if it must be PID 1, it explicitly calls waitpid() for reparented
    orphans AND properly forwards SIGTERM to its children
[ ] docker stop grace period matches or exceeds app's DRAIN_TIMEOUT_SECONDS
[ ] ENTRYPOINT uses exec form (["app"]) not shell form ("app"), so the app
    is PID 1 (or tini is), not /bin/sh
```

---

## Pitfalls

**Pitfall 1: Doing heavy work inside a signal handler**
The tell: your server occasionally deadlocks or crashes only during shutdown, and the stack trace shows it inside `malloc` or `printf` called from a signal handler.
Fix: signal handlers must only set a `volatile sig_atomic_t` flag and return. Move all cleanup logic into the main loop, which polls the flag. Never call `malloc`, `free`, `printf`, `fflush`, or any locking function from a handler.

**Pitfall 2: Trying to catch or ignore SIGKILL**
The tell: you register a SIGKILL handler expecting to get a chance to clean up, and it silently has no effect — the process is just killed. Or you read code that calls `signal(SIGKILL, my_handler)` and wonder why it doesn't work.
Fix: SIGKILL (and SIGSTOP) cannot be caught, blocked, or ignored. Full stop. Design your shutdown logic around SIGTERM. If SIGKILL is being used on your service in production, that is a sign your SIGTERM handler is hanging — fix the drain timeout, not the signal disposition.

**Pitfall 3: No SIGTERM handler, so every deploy hard-kills in-flight requests**
The tell: your HTTP server logs show requests cut off mid-response during deployments. Your error rate spikes every time you push a new version. Clients see connection-reset errors.
Fix: register a SIGTERM handler that stops the accept loop and drains the currently-processing requests. Coordinate the drain timeout with your orchestrator's grace period (Kubernetes `terminationGracePeriodSeconds`, docker stop's `-t` flag, etc.). Most orchestrators send SIGTERM, wait for the grace period, then send SIGKILL.

**Pitfall 4: Forgetting to reap children — zombie accumulation**
The tell: `ps aux | grep Z` or `ps aux | grep defunct` shows growing numbers of zombie entries. The system starts failing to create new processes. `fork()` returns `EAGAIN` with the error "resource temporarily unavailable."
Fix: for every `fork()`, there must be a corresponding `waitpid()`. In a server that spawns many short-lived children, register a SIGCHLD handler that calls `waitpid(-1, NULL, WNOHANG)` in a loop (the loop is necessary because multiple children can exit while a single SIGCHLD is pending). Alternatively, on Linux, setting SIGCHLD to SIG_IGN tells the kernel to auto-reap children without requiring the parent to call wait.

**Pitfall 5: Running the application as PID 1 without init semantics**
The tell: inside a container, `docker stop` consistently takes the full grace period plus 10 seconds before the container finally dies (because it times out and sends SIGKILL). Or zombie processes accumulate inside the container namespace because the app as PID 1 never calls `waitpid` for reparented orphans.
Fix: PID 1 has special kernel treatment. When SIGTERM is delivered to PID 1, the default action is to *ignore* it (not terminate), because the kernel assumes PID 1 is an init process that manages the whole session. Your app as PID 1 must explicitly handle SIGTERM or it will not respond to `docker stop`. Additionally, PID 1 must reap any orphaned processes in the container. Use `tini`, `dumb-init`, or a similar minimal init as PID 1, with your app as its child. In Docker, `--init` enables this automatically.

**Pitfall 6: Ignoring SIGPIPE and dying on broken connections**
The tell: your server process terminates unexpectedly with no error log entry, especially when a client disconnects mid-stream. The exit is silent because SIGPIPE's default action is to terminate with no message.
Fix: either set SIGPIPE to SIG_IGN globally at startup (`signal(SIGPIPE, SIG_IGN)`), or use `MSG_NOSIGNAL` on each `send()` call. Once SIGPIPE is ignored, writes to a closed pipe/socket return -1 with `errno == EPIPE`, which you can handle explicitly per-connection rather than dying globally.

---

## Terms used

- **Signal**: an asynchronous notification sent by the kernel (or another process) to a running process, identified by a small integer. Signals interrupt the process at an arbitrary point.
- **SIGINT**: signal 2; sent to the foreground process group by the terminal driver when the user presses Ctrl-C. Default action: terminate.
- **SIGTERM**: signal 15; the conventional "please stop" signal sent by `kill` by default and by orchestrators. Catchable. Default action: terminate.
- **SIGKILL**: signal 9; the unconditional kill. Cannot be caught, blocked, or ignored. The kernel delivers it directly.
- **SIGSTOP / SIGCONT**: SIGSTOP suspends a process (also cannot be caught); SIGCONT resumes a stopped process. Basis of shell job control.
- **SIGHUP**: signal 1; originally "hangup" on terminal disconnect, repurposed by daemons as a reload-configuration signal.
- **SIGCHLD**: sent to a parent when a child process changes state (exits, stops, resumes). Default action: ignore.
- **SIGPIPE**: sent when a process writes to a pipe or socket whose read end is closed. Default action: terminate.
- **Signal handler**: a function registered with the OS that executes when the named signal is delivered. Runs asynchronously, interrupting the normal instruction stream.
- **Async-signal-safety**: a property of functions that makes them safe to call from a signal handler. Only a short POSIX-defined list qualifies; `malloc`, `printf`, and `fflush` do not.
- **Default signal action**: what the kernel does when a signal arrives and no handler is registered. Common defaults: terminate, terminate with core dump, ignore, stop.
- **Graceful shutdown**: the process of stopping a server in an orderly way — stopping new work, finishing in-flight work, flushing state, releasing resources, then exiting.
- **Process lifecycle**: the sequence a Unix process follows: created via `fork`, image optionally replaced via `execve`, runs until `exit` or a fatal signal, exists briefly as a zombie, then reaped by the parent via `wait`.
- **Zombie process**: a process that has exited but whose entry in the process table has not yet been collected by the parent calling `wait`. Visible in `ps` as state `Z` or `<defunct>`.
- **Orphan process**: a process whose parent has exited. The kernel automatically reparents orphans to PID 1, which is responsible for reaping them.
- **Reaping**: the act of calling `wait` or `waitpid` to collect a child's exit status and remove its entry from the process table, eliminating the zombie.
- **init process**: the first process in a Unix system, always assigned PID 1. Responsible for starting services and reaping orphaned processes. In containers, this role must be played by the first process in the container's PID namespace.
- **PID 1**: the process with process ID 1. Receives special kernel treatment: SIGTERM is ignored by default (the kernel assumes it is init). Must explicitly handle signals and reap children.
- **fork**: the syscall that creates a new process by cloning the caller. Parent receives the child's PID; child receives 0. Uses copy-on-write for the address space.
- **execve**: the syscall that replaces the calling process's memory image with a new program. The PID and open file descriptors survive; everything else is replaced.
- **wait / waitpid**: syscalls that block until a child changes state and collect its exit status, removing the zombie entry from the process table.
- **Copy-on-write**: the optimization where `fork` shares physical memory pages between parent and child until one of them writes, triggering a private copy for the writer.
- **Observability**: the ability to understand a system's internal state from its external outputs — logs, metrics, traces. Proper signal handling (logging shutdown sequences, exit codes) is a prerequisite.

---

## Going deeper

**Read:**
- The `signal(7)` and `signal-safety(7)` man pages are dense but canonical. `signal-safety(7)` lists every async-signal-safe function; reading it once will save you from a class of subtle bugs.
- The `waitpid(2)` man page, specifically the section on `WNOHANG` and the `WIFEXITED`/`WEXITSTATUS` macros for decoding exit status.
- The source and README for `tini` (a minimal init for containers) explains the PID 1 problem concisely in a few paragraphs.

**Practice:**
- Write a small HTTP server in any language and test its shutdown behavior: send SIGTERM while a slow request is in flight and verify the response completes before the process exits.
- Write a program that forks 100 children and never calls `wait`. Observe the zombie count in `ps aux`. Then add a SIGCHLD handler with `waitpid(WNOHANG)` in a loop and watch the zombies disappear.
- Inside a Docker container, run a shell script as PID 1 with `docker run --rm myimage /bin/sh -c "sleep 1000"`. Time `docker stop` and notice it takes the full 10-second grace period. Then repeat with `docker run --init` and observe the difference.
- Use `strace -e trace=signal` on a running process and then send it various signals from another terminal. Watch the signal delivery appear in the strace output alongside the syscall that was interrupted.

**Bridge to Rung 8 (Pipes, Sockets, and IPC):**
You now understand how processes are born and how they die. The next natural question is: what happens between birth and death, when processes need to *cooperate*? Processes are deliberately isolated from each other — they have separate address spaces, separate file descriptor tables. To share data, they need explicit communication channels. Rung 8 covers those channels: anonymous pipes (the `|` in your shell), named pipes (FIFOs), Unix domain sockets, and shared memory. SIGPIPE, which you met in this lesson, is actually a symptom of the pipe abstraction — a signal the kernel delivers when the communication channel breaks. Once you understand pipes and sockets, SIGPIPE becomes a predictable edge case rather than a mysterious crash.
