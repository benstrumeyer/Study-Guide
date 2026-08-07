# L07 — Signals and the Process Lifecycle

> **Fire alarm, not a phone call**: a signal interrupts your process asynchronously — some you can choose how to handle, one (SIGKILL) yanks you out of the building with no chance to grab your coat.

**Tier:** Advanced  ·  **Lesson handle:** A graceful-shutdown handler design (pseudocode or real code) that traps SIGTERM, drains in-flight work, and exits cleanly — plus a written explanation of zombie processes, why SIGKILL cannot be caught, and the PID 1 reaping problem.

---

## Intuition

Picture two interruptions while you're mid-way through assembling furniture. The first is a phone call: polite and synchronous. You finish tightening the bolt, then decide whether to answer. This is how most software communication works — a request lands in a buffer and your code handles it on its own schedule.

The second is a fire alarm. It does not wait for the bolt. The OS hijacks your instruction stream mid-flight and says "deal with this now." You can decide *how* to respond, or pre-register a response — but one alarm, SIGKILL, gives you no choice at all. No coat, no keys, no clean shutdown. You are simply gone.

Signals are the fire-alarm mechanism of Unix: asynchronous notifications delivered by the kernel to a running process. Understanding them is the difference between a service that shuts down gracefully — flushing buffers, completing in-flight requests, releasing locks — and one that leaves a database half-written and its clients holding dead connections.

The process lifecycle is the larger story signals fit inside. Processes are born via `fork`, replaced with new programs via `execve`, and die by calling `exit` or receiving a fatal signal. But dying is not instantaneous: a dead process lingers as a *zombie* until its parent collects its exit status. Orphans, zombies, and the special responsibilities of PID 1 all grow from this single lifecycle.

---

## What's actually happening

### The common signals and their meaning

Signals are small integers. The kernel defines a fixed vocabulary — typically around 30 to 35 standard signals depending on the platform — each with a name, a number, a default action, and a story about when it arrives.

**SIGINT (signal 2)** — Ctrl-C. The terminal driver sends it to the foreground process group. Default: terminate. Interactive programs typically catch it for a clean stop or an "are you sure?"

**SIGTERM (signal 15)** — the polite stop. What `kill <pid>` sends by default, and what orchestrators send when they want a service to stop. Default action is termination, but unlike SIGKILL it can be caught. A well-written daemon intercepts SIGTERM, cleans up, and exits voluntarily. This is the foundation of graceful shutdown.

**SIGKILL (signal 9)** — the uncatchable terminator. It never reaches your signal handler: it cannot be caught, blocked, or ignored. This is by design — if a process has gone rogue or wedged, the operator must be able to end it unconditionally. A process killed this way gets no chance to clean up.

**SIGSTOP and SIGCONT** — a pair. SIGSTOP suspends a process; SIGCONT resumes it. Like SIGKILL, SIGSTOP cannot be caught or ignored. This is how the shell implements job control: Ctrl-Z sends SIGSTOP to the foreground job, `fg`/`bg` send SIGCONT.

**SIGHUP (signal 1)** — originally "the terminal line hung up" (modem disconnect). Modern daemons repurpose it as a reload signal: `kill -HUP <nginx-pid>` re-reads config without restarting. Background processes that lose their controlling terminal also receive SIGHUP, which is why programs run under `nohup` ignore it.

**SIGCHLD** — sent to a parent when a child changes state (exits, stops, resumes). Default: ignore. A parent that tracks children registers a SIGCHLD handler (calling `waitpid` with `WNOHANG` inside it) to collect exit statuses without blocking. More on this under zombies.

**SIGSEGV (signal 11)** — illegal memory access: unmapped address, write to a read-only page, null-pointer dereference. The MMU detects the page-table violation (covered in Rung 3) and the kernel delivers SIGSEGV. Default: terminate with core dump. You can technically catch it, but unless you're writing a JVM-style runtime or fault-isolation layer, don't — by the time it fires, memory is likely corrupt.

**SIGPIPE (signal 13)** — delivered when you write to a pipe or socket whose read end has closed. Classic case: `cat file | head -n 5` — after `head` exits, `cat`'s next write raises SIGPIPE. Default is termination, fine for shell pipelines but fatal for servers: without care, one client disconnecting can silently kill your process. Servers must ignore SIGPIPE, or use the `MSG_NOSIGNAL` flag on `send` (or the platform-specific `SO_NOSIGPIPE` socket option).

### Catchable vs. uncatchable — and why kill -9 always wins

Every signal has one of three dispositions you can configure:

1. **Default action** — what the kernel does with no handler registered. Common defaults: terminate, terminate with core dump, ignore, stop.
2. **Custom handler** — a function you register. The OS saves process state, runs your handler, then resumes where it left off (or your handler calls `exit`).
3. **Ignored** — the kernel discards the signal entirely.

The exceptions are SIGKILL and SIGSTOP: they cannot be caught, blocked, or ignored. This is an architectural guarantee — the kernel needs an unconditional way to terminate or suspend any process, otherwise a buggy or malicious program could make itself immortal by catching every signal.

The **signal mask** is a per-thread bitmask of currently blocked signals (held pending, delivered later). You can block signals around a critical section to keep a handler from firing at a bad moment — but SIGKILL and SIGSTOP bypass the mask entirely.

> **Common misconception:** "My program can trap `kill -9` if I register a handler for it." No — `signal(SIGKILL, handler)` fails (returns an error) and the handler is never installed. If you need cleanup on shutdown, it must hang off SIGTERM; SIGKILL is precisely the path that skips you.

### The lifecycle: fork → execve → run → exit → zombie → reap

**fork** clones the calling process. The child gets a copy of the parent's virtual address space, open file descriptors, signal dispositions, and nearly everything else. The one difference is `fork`'s return value: the parent receives the child's PID, the child receives zero — which is how each side knows which one it is.

Copy-on-write (Rung 3) means the kernel doesn't duplicate memory pages immediately: both processes share the same physical pages, marked read-only, and the first write to a page triggers a fault that makes a private copy for the writer. `fork` is therefore cheap for processes that immediately call `execve`.

**execve** replaces the calling process's memory image — text, data, heap, stack — with a new program. What survives: the PID, the open file descriptors (unless marked close-on-exec), and the entry in the process table. This is why you can open a log file before `exec`ing a child and the child inherits the descriptor.

The `fork`+`execve` dance is the universal Unix recipe for launching a child program: `fork` to create a copy, `execve` in the child to load the new program, `wait` in the parent to synchronize with completion.

**exit** begins the death sequence. File descriptors close, heap memory is freed, stdio buffers flush — but the process does *not* vanish from the process table. The kernel retains a stub: PID, exit status, timing and resource-usage info, kept so the parent can read it. At this point the process is a **zombie**.

**wait / waitpid** is how the parent collects the exit status. `wait` blocks until any child exits; `waitpid(pid, &status, options)` targets a specific child. Once the parent calls it, the kernel removes the zombie from the process table. The process is fully gone.

```mermaid
stateDiagram-v2
    [*] --> Running: fork() (child may execve)
    Running --> Zombie: exit() or fatal signal
    Running --> Stopped: SIGSTOP / Ctrl-Z
    Stopped --> Running: SIGCONT
    Zombie --> [*]: parent calls wait()/waitpid() (reaped)
    note right of Zombie
        Dead, but still a row in the
        process table holding a PID
        and exit status
    end note
```

**Every process ends as a zombie until its parent reaps it with `wait` — death and disappearance are two separate steps.**

A zombie is harmless in small numbers — it is just a row in a table. But a parent that never calls `wait` accumulates one zombie per child, each holding a PID, and PID space is finite. Exhaust it and no new processes can be created on the system. Zombie accumulation is a real operational hazard in servers that spawn many short-lived children.

### Zombies and orphans — the two failure modes

**Zombie** (also called defunct): the child exited but the parent has not yet called `wait`. Shows in `ps` as state `Z` with `<defunct>`. The fix is always in the parent: call `wait`, register a SIGCHLD handler that calls `waitpid` in a loop, or on Linux set SIGCHLD to `SIG_IGN` (which tells the kernel to auto-reap children).

**Orphan**: the parent exits before the child. The kernel reparents the child to PID 1 (the init process), which is specifically designed to call `wait` and reap anything reparented to it. This is one of the core duties of an init system.

The two cases are opposite asymmetries: a zombie has a parent who won't collect; an orphan has no parent at all.

> **Common misconception:** "Zombies waste CPU and memory — just `kill -9` them." A zombie is already dead: it runs no code and holds no memory beyond its process-table stub, and no signal can affect it. The only way a zombie disappears is being reaped — by its parent, or by init after the parent dies. Kill (or fix) the *parent*, not the zombie.

### Async-signal-safety — the hidden constraint inside handlers

Signal handlers can interrupt your process at virtually any point — including mid-`malloc` or mid-`printf`. If your main code is halfway through `malloc` (holding the heap lock) and your handler also calls `malloc`, you get deadlock or heap corruption.

POSIX therefore defines a short list of **async-signal-safe** functions — safe to call from a handler: `write` (the raw syscall, not `printf`), `_exit`, `signal`, `kill`, `read`, and a handful more. Notably absent: `malloc`, `free`, and all of `stdio` (`printf`, `fprintf`, `fflush`).

The practical rule: handlers should do almost nothing. Set a flag (`volatile sig_atomic_t shutdown_requested = 1`) and return. The main loop checks the flag and does the real work in normal program flow, where every function is fair game.

---

## The workflow (copy this)

**Designing a graceful shutdown for a server process:**

1. **Identify what needs draining.** What is "in-flight"? HTTP requests? Database transactions? Messages dequeued but not yet acknowledged? Write the list down — it is your shutdown checklist.

2. **Stop accepting new work.** On SIGTERM, stop accepting new connections or pulling new messages (stop `accept`, stop the poll loop). New work will be routed to another instance by your orchestrator.

3. **Drain existing work with a timeout.** Wait for in-flight work to complete, with a deadline at or below your orchestrator's grace period. If the deadline passes, log what was abandoned and exit anyway. An infinite drain is not graceful; it is a hang.

4. **Release resources in dependency order.** Close database connections after transactions complete. Flush write buffers before closing file descriptors. Release locks.

5. **Exit with a meaningful code.** `exit(0)` for clean success, non-zero for abnormal exit — your orchestrator and monitoring depend on it.

6. **Handle the second signal.** If a second SIGTERM/SIGINT arrives mid-drain, exit immediately: first signal sets `shutdown_requested`; second signal forces exit (e.g. `_exit`).

7. **Test it.** Send SIGTERM to a running instance and verify the drain sequence in the logs. Then test the timeout path (artificially slow a handler) and the second-signal path. These are all real operational scenarios.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant S as Server (SIGTERM handler)
    participant W as In-flight work
    O->>S: SIGTERM
    S->>S: set shutdown_requested flag, return from handler
    S->>S: stop accepting new work
    S->>W: wait for completion (bounded by drain timeout)
    alt work finishes in time
        W-->>S: all done
        S->>O: exit(0)
    else drain timeout expires
        S->>S: log abandoned work
        S->>O: exit(non-zero)
    end
    Note over O,S: if grace period expires first, orchestrator sends SIGKILL
```

**Graceful shutdown is a race between your bounded drain and the orchestrator's grace period — win it by keeping your timeout shorter.**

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
The tell: your server occasionally deadlocks or crashes only during shutdown, and the stack trace shows `malloc` or `printf` called from a signal handler.
Fix: handlers must only set a `volatile sig_atomic_t` flag and return. Move all cleanup into the main loop, which polls the flag. Never call `malloc`, `free`, `printf`, `fflush`, or any locking function from a handler.

**Pitfall 2: Trying to catch or ignore SIGKILL**
The tell: you register a SIGKILL handler expecting a chance to clean up, and it silently has no effect — the process is just killed.
Fix: SIGKILL (and SIGSTOP) cannot be caught, blocked, or ignored. Full stop. Design shutdown around SIGTERM. If SIGKILL is being used on your service in production, your SIGTERM handler is probably hanging — fix the drain timeout, not the signal disposition.

**Pitfall 3: No SIGTERM handler, so every deploy hard-kills in-flight requests**
The tell: requests cut off mid-response during deployments; error rate spikes on every push; clients see connection resets.
Fix: register a SIGTERM handler that stops the accept loop and drains current requests. Coordinate the drain timeout with your orchestrator's grace period (Kubernetes `terminationGracePeriodSeconds`, `docker stop -t`, etc.). Most orchestrators send SIGTERM, wait out the grace period, then send SIGKILL.

**Pitfall 4: Forgetting to reap children — zombie accumulation**
The tell: `ps aux | grep defunct` shows growing zombie counts; eventually `fork()` fails with `EAGAIN` ("resource temporarily unavailable").
Fix: for every `fork()`, a corresponding `waitpid()`. In a server spawning many short-lived children, register a SIGCHLD handler that calls `waitpid(-1, NULL, WNOHANG)` in a loop — the loop matters because multiple children can exit while a single SIGCHLD is pending. Alternatively, on Linux, set SIGCHLD to SIG_IGN and the kernel auto-reaps.

**Pitfall 5: Running the application as PID 1 without init semantics**
The tell: inside a container, `docker stop` consistently takes the full grace period before the container dies (it times out and sends SIGKILL); or zombies accumulate inside the container namespace.
Fix: PID 1 gets special kernel treatment — signals with default dispositions (including SIGTERM) are ignored unless PID 1 has installed a handler, because the kernel assumes PID 1 is an init process. Your app as PID 1 must explicitly handle SIGTERM or it will not respond to `docker stop`, and it must reap reparented orphans. Use `tini` or `dumb-init` as PID 1 with your app as its child; in Docker, `--init` does this automatically.

**Pitfall 6: Ignoring SIGPIPE and dying on broken connections**
The tell: your server terminates unexpectedly with no error log entry, especially when a client disconnects mid-stream — SIGPIPE's default action terminates silently.
Fix: set SIGPIPE to SIG_IGN at startup (`signal(SIGPIPE, SIG_IGN)`), or use `MSG_NOSIGNAL` on each `send()`. Once ignored, writes to a closed pipe/socket return -1 with `errno == EPIPE`, which you handle per-connection instead of dying globally.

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

## Check yourself

1. Why can SIGTERM be caught but SIGKILL cannot — and what design guarantee does that asymmetry protect?
2. Walk a process from `fork` to fully gone. At which step does it become a zombie, and what single action removes the zombie?
3. Your container's `docker stop` always takes the full grace period. What two properties of PID 1 explain this, and what are two fixes?
4. Why must a signal handler avoid `malloc` and `printf`, and what is the standard safe pattern instead?
5. A parent spawns hundreds of short-lived children. Name two distinct ways to guarantee they are all reaped.

<details><summary>Answers</summary>

1. SIGTERM's disposition is configurable; SIGKILL (and SIGSTOP) are enforced by the kernel and cannot be caught, blocked, or ignored. This guarantees an operator can always terminate (or suspend) any process — otherwise a buggy or malicious program could make itself immortal.
2. `fork` creates it → (optionally) `execve` replaces its image → it runs → `exit` (or a fatal signal) kills it, leaving a process-table stub with its PID and exit status — that stub is the zombie. The parent calling `wait`/`waitpid` reaps it, removing it entirely.
3. PID 1 ignores signals with default dispositions (so SIGTERM does nothing unless a handler is installed), and PID 1 must reap reparented orphans. Fixes: run a minimal init like `tini`/`dumb-init` as PID 1 (e.g. `docker run --init`), or make the app explicitly handle SIGTERM and reap children; also use exec-form ENTRYPOINT so `/bin/sh` isn't PID 1.
4. Handlers run asynchronously and can interrupt non-reentrant code — e.g. mid-`malloc` while the heap lock is held — so calling `malloc`/`printf` from the handler risks deadlock or corruption. Only POSIX async-signal-safe functions are allowed. Safe pattern: set a `volatile sig_atomic_t` flag and return; the main loop does the real work.
5. Call `waitpid` for every fork; register a SIGCHLD handler that loops `waitpid(-1, NULL, WNOHANG)` (loop because signals don't queue); or on Linux set SIGCHLD to SIG_IGN for kernel auto-reaping. (Double-fork also works for fire-and-forget children.)

</details>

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
You now understand how processes are born and how they die. The next question is what happens in between, when processes need to *cooperate*. Processes are deliberately isolated — separate address spaces, separate file descriptor tables — so sharing data requires explicit channels. Rung 8 covers them: anonymous pipes (the `|` in your shell), named pipes (FIFOs), Unix domain sockets, and shared memory. SIGPIPE, which you met here, is a symptom of the pipe abstraction — the kernel's signal that the channel broke. Once you understand pipes and sockets, SIGPIPE becomes a predictable edge case rather than a mysterious crash.

---

## TL;DR

| Thing | The one fact to retain |
|---|---|
| Signals | Async kernel notifications; disposition = default, custom handler, or ignored |
| SIGTERM vs SIGKILL | SIGTERM is catchable (build graceful shutdown on it); SIGKILL/SIGSTOP can never be caught, blocked, or ignored |
| SIGPIPE | Write to a closed pipe/socket kills you silently by default — servers must SIG_IGN it or use MSG_NOSIGNAL |
| Handler rule | Set a `volatile sig_atomic_t` flag and return; no malloc/printf (async-signal-safety) |
| Lifecycle | fork → execve → run → exit → **zombie** → reaped by parent's wait/waitpid |
| Zombies | Already dead; un-killable; only reaping removes them; unreaped zombies exhaust PID space |
| Orphans | Reparented to PID 1, which reaps them |
| PID 1 | Ignores default-disposition signals and must reap orphans — in containers use tini/`docker run --init` |
| Graceful shutdown | Stop accepting → drain with bounded timeout (< orchestrator grace period) → ordered teardown → meaningful exit code; second signal = exit now |
