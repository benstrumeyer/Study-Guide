# Processes, fork/exec, and Signals

> **A process is a bundle, not a program**: on Unix, running a program is two separate acts — duplicate the bundle, then throw the program into it — and almost every production surprise in this lesson follows from that split.

**Tier:** Beginner  ·  **Lesson handle:** Diagnose why a container ignores `docker stop` and takes 10 seconds to die — identify PID 1, prove the signal is being dropped, and fix it with exec-form `CMD`, an explicit SIGTERM handler, or `--init`.

---

## Intuition

Think of a process as a shipping container on a dock, not as "your code running". The container has three things bolted to it: a space full of goods (the address space — code, heap, stack), a numbered rack of clipboards by the door (the file descriptor table — fd 0, 1, 2, and everything you opened after), and a shipping manifest stapled to the outside (credentials — uid, gid, and the process's identity to the kernel). Your program is just what happens to be inside. It is the least permanent part.

Windows gives you one operation: build a new container and load it with goods, in a single act. `CreateProcess` takes the program name and everything about the environment at once, and hands you back a running thing. It is one atomic step, and if you want the child to have some unusual setup — a specific stdin, a dropped privilege, a particular working directory — you have to describe that setup in advance, through a struct, and hope the API exposes a field for what you want.

Unix splits it in half, and the split is the whole trick. `fork()` duplicates the container — same goods, same clipboards, same manifest, new number on the side. For a moment there are two identical containers, and the only way each one knows which it is, is that `fork()` hands the original the child's number and hands the copy a zero. Then `execve()` throws out all the goods and loads a completely different program in — while the clipboards on the rack stay exactly where they were, and the manifest stays stapled on.

That gap between the two calls is where all the power lives. You are inside a copy of yourself, you can run ordinary code, and any change you make is inherited by the program you are about to become. Want the child's stdout to go to a file? Open the file and dup it onto fd 1 — in the gap. Want the child to run as nobody? Call `setuid` — in the gap. Want it in a different directory, a different process group, a different namespace? All of it, in the gap, with plain function calls instead of struct fields. Shell redirection, pipes, containers, and privilege dropping are all the same one weird trick applied in that window.

The cost of this elegance is that a Unix process is never quite finished when it stops running. When it exits, the kernel throws out the goods immediately — the address space, the clipboards, all released. But it keeps the manifest: a tiny card with a number and an exit status on it, because someone might come asking how the job went. That card is a **zombie**. It is not a leak of memory; the memory is already gone. It is a leak of *numbers* — of PIDs — and the process table has a hard limit on those.

The card only gets shredded when the parent asks for it. If the parent never asks, the card sits there forever. If the parent dies first, the card gets handed up to whoever is standing in as init. In a container, that stand-in is whatever you put at PID 1 — which, if you wrote `CMD node server.js` in your Dockerfile, is a `/bin/sh` that is not paying attention to anything at all.

---

## What's actually happening

### The three things a process actually is

Strip away the abstraction and a Linux process is a kernel `task_struct` pointing at:

- **An address space** (`mm_struct`) — the mapped regions: text, data, heap, stacks, mmap'd files, shared libraries. Inspect it live: `cat /proc/$$/maps`.
- **A file descriptor table** — an array indexed by small integers, each slot pointing at an open file description. Inspect it: `ls -l /proc/$$/fd`. This is L03's subject, but note now that it is a *separate* thing from the address space, because that separation is exactly what survives `exec`.
- **Credentials** — real/effective/saved uid and gid, supplementary groups, and on modern kernels a capability set. `cat /proc/$$/status | grep -E 'Uid|Gid|Cap'`. See `credentials(7)`.

Plus identity and structure: `pid`, `ppid`, process group, session, controlling terminal, signal dispositions, resource limits, cwd, umask, namespaces.

The reason to hold this list in your head: **`fork` copies all of it, and `exec` replaces exactly one item — the address space.** Everything else persists. That single sentence predicts the behavior of redirection, of privilege dropping, of `close-on-exec`, and of half the pitfalls below.

### fork(), and what copy-on-write actually copies

```c
pid_t pid = fork();
if (pid < 0)      { /* failed — errno is EAGAIN or ENOMEM */ }
else if (pid == 0){ /* child: fork returned 0 here */ }
else              { /* parent: pid is the child's PID */ }
```

One call, two returns, in two different processes. The child gets a copy of the parent's memory — but "copy" is a lie the kernel maintains lazily. Both processes' page tables are pointed at the *same* physical pages, all marked read-only. The first write to any page traps into the kernel, which allocates a fresh page, copies the contents, and marks it writable in that process only. This is **copy-on-write (COW)**: forking a 4 GB process does not copy 4 GB, it copies page tables.

What does *not* get inherited across `fork`: pending signals are cleared in the child, timers are reset, file locks are not inherited, and (relevant later) the `PR_SET_CHILD_SUBREAPER` attribute is not inherited.

What is worth knowing but easy to miss: **`fork` in a multithreaded process only duplicates the calling thread.** The other threads simply do not exist in the child — but any mutex they held is still locked, in the child, forever, with no thread to unlock it. This is why the only thing you may safely do between `fork` and `exec` in a threaded program is call async-signal-safe functions. `malloc` is not one of them. This is the classic "child deadlocks in `printf` after fork" bug.

### Why fork-then-exec instead of CreateProcess

```c
pid_t pid = fork();
if (pid == 0) {
    /* --- The gap. Ordinary code, running as the child. --- */
    int fd = open("/tmp/out.log", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    dup2(fd, STDOUT_FILENO);      /* child's stdout -> the file */
    close(fd);
    setgid(1000); setuid(1000);   /* drop privilege */
    chdir("/srv/app");
    execvp("myserver", argv);     /* address space replaced; fds + creds survive */
    _exit(127);                   /* only reached if exec failed */
}
```

That is the entire argument. Windows must expose every possible child-setup knob as a field on `STARTUPINFO`/`PROC_THREAD_ATTRIBUTE_LIST`, and if the knob you want is not there, you are stuck. Unix exposes zero knobs and instead lets you run arbitrary code as the child before it becomes the child's program. The API surface is smaller and strictly more powerful.

Note the fall-through: `execvp` only returns if it *failed*. There is no success path — on success there is no code left to return to. Convention is to `_exit(127)` there, which is why 127 means "command not found".

### posix_spawn and vfork — when fork is too expensive

`fork` has real costs: page-table duplication for huge processes, and the multithreaded hazards above. Two alternatives:

- **`vfork()`** — the child borrows the parent's address space and the parent is *suspended* until the child `exec`s or `_exit`s. No page tables copied at all. It is also a loaded gun: the child shares the parent's memory, so touching almost anything is undefined behavior. Do not reach for it directly.
- **`posix_spawn()`** — the sane version. A library call that takes the program, argv, and a *file-actions* object plus attributes describing the setup you want. Since glibc 2.24 it is implemented with `clone(CLONE_VM|CLONE_VFORK)` — vfork's speed, without you handling the gun. (Older glibc used `fork` or `vfork` depending on the flags, so the performance characteristics are version-dependent.) This is what most language runtimes use under the hood. Node's `child_process` and .NET's `Process.Start` both end up in spawn-family paths rather than raw `fork` for exactly this reason.

`posix_spawn` is, ironically, close to `CreateProcess` in shape — a declarative struct describing the child. The difference is that on Unix it is a convenience layer over a more general primitive, not the only door.

### The process tree, orphans, and zombies

Every process has a parent (`ppid`). Look at the tree:

```bash
ps -eo pid,ppid,stat,comm --forest
pstree -p
```

Two things happen when a parent exits before its child:

1. The child is **orphaned** and gets **reparented**. Classically to PID 1. Since Linux 3.4 it is reparented to *the nearest still-living ancestor* that set `prctl(PR_SET_CHILD_SUBREAPER, 1)`, and only falls through to PID 1 if there is no such ancestor. On a modern desktop, `systemd --user` sets itself as a subreaper, so an orphan's `ppid` is frequently *not* 1. Do not assert `ppid == 1` in a test.
2. The reparenting matters because the new parent is the one that will receive `SIGCHLD` and be able to `wait()` for it — i.e. the one responsible for shredding the card.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Sleeping: blocks on I/O, signals still work
    Sleeping --> Running: event arrives
    Running --> UninterruptibleSleep: blocks in kernel on disk or NFS
    UninterruptibleSleep --> Running: I/O completes
    Running --> Stopped: SIGSTOP or SIGTSTP
    Stopped --> Running: SIGCONT
    Running --> Zombie: exit
    Zombie --> [*]: parent calls wait
    note right of UninterruptibleSleep
        SIGKILL cannot reach it here
    end note
```
*Process states over a lifetime — D-state blocks even SIGKILL; only a parent's `wait()` clears a zombie.*

A **zombie** (state `Z`, shown by `ps` as `<defunct>`) is a process that has exited whose exit status has not been collected. Its memory, fds, and locks are all released already. What remains is a process-table slot and a PID. This is why the framing "zombies leak memory" is wrong and the framing "zombies leak PIDs" is right — and PIDs are a finite, and in a container namespace a *small*, resource. Check the ceiling:

```bash
cat /proc/sys/kernel/pid_max      # commonly 4194304 on 64-bit; was 32768 historically
ps -eo stat | grep -c '^Z'        # how many zombies right now
```

You cannot `kill` a zombie. It is already dead; there is nothing to signal. You either get its parent to `wait()`, or you kill the parent so the zombie is reparented to something that will.

Here is the shape of the thing, inside a container with a shell-form `CMD`:

```
                 PID 1  /bin/sh -c "node server.js"
                   │      · installed no handlers
                   │      · kernel drops SIGTERM's default action for PID 1
                   │      · never calls wait()
                   │
                   └── PID 7   node server.js          <- your actual app
                         │       (never sees SIGTERM)
                         │
                         ├── PID 22  ffmpeg            <- spawned worker, running
                         │
                         ├── PID 23  [sh] <defunct>    <- ZOMBIE: exited, status
                         │                                uncollected. Holds a PID.
                         │                                Holds nothing else.
                         │
                         └── PID 24  convert
                               │
                               └── PID 31  gs          <- parent (24) exits here...
                                             ╎
              reparent ┌──────────────────────╯
                       ╎    ...so PID 31's ppid becomes the nearest ancestor
                       ▼    subreaper, else PID 1. In this container: PID 1,
                 PID 1  /bin/sh     which does not call wait() either ->
                                    every future orphan rots here as a zombie.
```

Two independent failures in one picture: SIGTERM goes nowhere, and nothing reaps. Both have the same root cause — `/bin/sh` is standing in for init and is not qualified for the job.

### wait, waitpid, and SIGCHLD

The parent collects the status:

```c
int status;
pid_t p = waitpid(pid, &status, 0);        /* blocks */
pid_t q = waitpid(-1, &status, WNOHANG);   /* any child, non-blocking; 0 if none ready */

if (WIFEXITED(status))   printf("exit code %d\n", WEXITSTATUS(status));
if (WIFSIGNALED(status)) printf("killed by signal %d\n", WTERMSIG(status));
```

`status` is **not** an exit code — it is a packed word. Always go through the `W*` macros; the raw integer is a different number than you expect (`exit(1)` typically yields `status == 256`).

The event-driven version: the kernel sends `SIGCHLD` when a child changes state. Handle it and reap in a loop:

```c
static void on_sigchld(int signo) {
    (void)signo;
    int saved = errno;
    while (waitpid(-1, NULL, WNOHANG) > 0)   /* LOOP: signals are not queued */
        ;
    errno = saved;
}
```

The `while` loop is mandatory and is the single most common bug in this code. Standard signals are **not queued** — if three children exit while you are already inside the handler, you get *one* more SIGCHLD, not three. If you reap one child per handler invocation, you permanently leak the rest as zombies. Reap until `waitpid` returns 0 or -1.

Setting `SIGCHLD`'s disposition to `SIG_IGN` explicitly (not merely leaving it at its default, which is also "ignore") tells Linux to reap children automatically and never make zombies. The catch: you then cannot retrieve any exit status. Fine for fire-and-forget; useless for a supervisor.

### Process groups, sessions, and why SIGHUP kills your job

Three nested identities beyond the PID:

- **Process group** — a set of processes that can be signaled as a unit. `kill(-pgid, sig)` signals all of them. The shell puts each pipeline in its own process group; that is what makes Ctrl+C kill `a | b | c` and not just `c`.
- **Session** — a collection of process groups, with a session leader and at most one **controlling terminal**. Within a session, exactly one process group is the *foreground* group; it is the one that receives terminal-generated signals.
- **Controlling terminal** — the tty. It generates `SIGINT` on Ctrl+C, `SIGQUIT` on Ctrl+\, `SIGTSTP` on Ctrl+Z, all delivered to the foreground process group. Background processes that try to read from it get `SIGTTIN`; writing (if `tostop` is set) gets `SIGTTOU`.

```bash
ps -eo pid,ppid,pgid,sid,tty,stat,comm     # see all four identities at once
```

Now the actual mechanic: when the terminal goes away — you close the window, the SSH connection drops — the kernel sends **SIGHUP to the session leader**, and the leader's death typically cascades to the rest. `SIGHUP`'s default action is terminate. Your `./long-job &` was in that session, so it dies. This is not the shell being unhelpful; it is a 1970s hardware modem hangup semantic that never left.

What each workaround actually does — they are *not* interchangeable:

| Tool | Mechanism | Survives terminal close? |
|---|---|---|
| `nohup cmd` | Sets `SIGHUP` disposition to `SIG_IGN` before exec, redirects stdout to `nohup.out` if it is a tty | Yes — signal arrives, is ignored |
| `disown -h %1` | Bash-only: removes the job from the shell's table so *bash* doesn't send SIGHUP when it exits | Partially — does not protect against a SIGHUP from the kernel |
| `setsid cmd` | New session, no controlling terminal, so the tty has nobody to hang up on | Yes — structurally out of the blast radius |
| `tmux` / `screen` | The session lives in a *daemon* process that owns a pty; your terminal is just a client attaching to it | Yes — and you can reattach, which the others cannot |

`nohup` and `disown` block the messenger. `setsid` and `tmux` leave the building. That is why `disown` sometimes appears to fail — a SIGHUP from a source other than your shell still lands.

### Signals: the actual model

A signal is a one-bit interrupt with a number. `kill -l` lists them. The ones that matter:

| Signal | № | Default action | Catchable? | Notes |
|---|---|---|---|---|
| `SIGHUP` | 1 | Terminate | Yes | Terminal hangup; by convention "reload config" for daemons |
| `SIGINT` | 2 | Terminate | Yes | Ctrl+C |
| `SIGQUIT` | 3 | Terminate + core | Yes | Ctrl+\ ; nginx uses it for *graceful* shutdown |
| `SIGKILL` | 9 | Terminate | **No** | Cannot be caught, blocked, or ignored |
| `SIGSEGV` | 11 | Terminate + core | Yes | Invalid memory access |
| `SIGPIPE` | 13 | **Terminate** | Yes | Write to a pipe with no reader |
| `SIGTERM` | 15 | Terminate | Yes | The polite "please exit". `kill`'s default |
| `SIGCHLD` | 17* | **Ignore** | Yes | Child changed state |
| `SIGSTOP` | 19* | Stop | **No** | Cannot be caught |
| `SIGTSTP` | 20* | Stop | Yes | Ctrl+Z |
| `SIGCONT` | 18* | Continue | Yes | Resume a stopped process |

\* Numbers vary by architecture. `SIGCHLD` is 17 on x86-64 Linux, 20 on some others. **Never hardcode signal numbers; use the names.** (`SIGKILL`=9 and `SIGTERM`=15 happen to be stable in practice, which is why `128+N` arithmetic below is legible.)

`SIGKILL` and `SIGSTOP` are uncatchable by design — they are the kernel's guarantee that a process can always be stopped regardless of what its author wanted. Everything else is negotiable.

**Async-signal-safety.** A handler runs by hijacking a thread mid-instruction. If that thread was inside `malloc`, holding malloc's lock, and your handler calls `printf` (which calls `malloc`) — deadlock. The set of functions safe to call from a handler is fixed and short: see `signal-safety(7)`. `write` is on it. `printf`, `malloc`, and most of libc are not. The disciplined pattern is: handler sets a `volatile sig_atomic_t` flag (or writes one byte to a self-pipe / eventfd), and the main loop does the real work. Also: save and restore `errno` in the handler, or you will corrupt the errno of whatever you interrupted.

**EINTR and SA_RESTART.** A signal arriving while you are blocked in a slow syscall (`read` on a socket, `wait`, `accept`) can cut it short: the call returns -1 with `errno == EINTR`. If you did not handle that, you have a bug that only fires under load, only when a child happens to exit at the wrong microsecond. Two answers: set `SA_RESTART` in `sigaction` so the kernel transparently restarts the call, or wrap every blocking call in a retry loop. `SA_RESTART` is not total — `pause()`, `select()`, and `poll()` are never restarted, and neither is anything with a timeout. Note that `signal()` has historically differed across systems on whether it implies `SA_RESTART`; this is precisely why `sigaction()` exists and why you should use it instead.

### Exit codes

`exit(int)` takes an int, but only the **low 8 bits** survive `wait()`. `exit(256)` is observed by the parent as 0. The usable range is 0–255.

The conventions layered on top are **shell conventions, not kernel rules** — the kernel has no notion of "128+N". Bash synthesizes it:

| Code | Meaning |
|---|---|
| 0 | Success |
| 1–125 | Application-defined failure |
| 126 | Found, but not executable (permission denied, or it is a directory) |
| 127 | Command not found (`$PATH` lookup failed — the `_exit(127)` after a failed `exec`) |
| 128+N | Killed by signal N |
| 130 | 128+2 — SIGINT (Ctrl+C) |
| 137 | 128+9 — SIGKILL |
| 143 | 128+15 — SIGTERM |
| 255 | Often "exit code out of range" or a catch-all |

`docker ps -a` showing `Exited (137)` means SIGKILL — which in turn usually means either the OOM killer, or `docker stop` timed out and escalated. `Exited (143)` means the process actually handled SIGTERM and exited. Those two numbers are the fastest read on whether shutdown worked.

### PID 1 and the container angle

This is the part that will actually cost you money, so read it slowly.

**The kernel treats PID 1 differently.** From `signal(7)`: the init process is specially protected — the kernel *does not deliver a signal to PID 1 unless PID 1 has explicitly installed a handler for it*. The default action is not applied. This exists so a stray `kill` cannot take down init and panic the box.

That rule is namespace-local. It applies to the PID 1 of *every* PID namespace — including your container's. So:

```dockerfile
CMD node server.js          # shell form
```

Docker expands this to `/bin/sh -c "node server.js"`. Now:

- PID 1 is `/bin/sh`. Your app is PID 7.
- `docker stop` sends **SIGTERM to PID 1**, i.e. to `sh`.
- `sh` installed no SIGTERM handler. It is PID 1. **The kernel drops the signal.**
- `sh` does not forward signals to children even when it does get them. Node never hears about it.
- Docker waits out the grace period — **10 seconds by default**.
- Docker sends **SIGKILL**. Uncatchable. `sh` dies, the namespace is torn down, Node dies mid-write.
- Every in-flight request resets. Every buffered write is lost. Exit code 137.

And this failure is *silent and slow*, which is the worst combination: it looks like "deploys are a bit sluggish" for months before someone connects it to the corrupted rows.

```dockerfile
CMD ["node", "server.js"]   # exec form
```

No shell. Docker `execve`s the array directly. Node is PID 1. SIGTERM is delivered — **if and only if Node has a handler**, because the PID 1 rule still applies.

**How the runtimes behave, as of 2026:**

- **Node.js** — has no default SIGTERM handler that exits. Normally you never notice, because when Node has no listener the *kernel's* default action (terminate) applies. But at PID 1 there is no default action to apply, so an unhandled SIGTERM at PID 1 is simply ignored and the process hangs until SIGKILL. You must call `process.on('SIGTERM', ...)`. Registering the listener is what makes the signal deliverable at all.
- **.NET** — this changed recently and the old advice is now wrong. Through .NET 9, the runtime installed its own SIGTERM handler by default, which raised `AppDomain.ProcessExit` and exited gracefully. **Starting in .NET 10, the runtime no longer overrides the OS's termination signal handling**; `ProcessExit` and `AssemblyLoadContext.Unloading` are not raised. ASP.NET Core and anything using the Generic Host / `UseConsoleLifetime` are unaffected — those register their own handlers and still drain correctly. A bare console app that relied on `ProcessExit` firing on SIGTERM will silently stop draining on .NET 10. Fix with `PosixSignalRegistration.Create(PosixSignal.SIGTERM, ctx => ...)`. Microsoft made the same change on Windows for `CTRL_SHUTDOWN_EVENT`/`CTRL_CLOSE_EVENT`.

**And the reaping half.** If your app is PID 1 and it shells out (`child_process.exec`, `Process.Start`), it inherits init's duty to reap orphans — and it almost certainly does not do it. Zombies pile up against the namespace's PID ceiling. Eventually `fork` returns `EAGAIN` and everything breaks in a way that looks nothing like its cause.

**The fix, in order of preference:**

1. Exec-form `CMD`/`ENTRYPOINT` + an explicit SIGTERM handler in your app. If your app shells out, also use (2).
2. `docker run --init` (or `init: true` in Compose). Docker injects **tini** as PID 1; tini forwards signals to your app and reaps zombies. Bundled with Docker since 1.13; no install needed.
3. If you need a wrapper script, end it with `exec`:
   ```bash
   #!/bin/sh
   set -e
   node migrate.js
   exec node server.js     # exec REPLACES the shell -> node becomes PID 1
   ```
   Without `exec`, the shell stays PID 1 and you are back to case one.

For image-authoring detail — tini installation, `STOPSIGNAL`, `stop_grace_period`, healthchecks, restart policies, and the full graceful-drain treatment — see [the Docker guide](../../docker/_index.md), particularly its lifecycle/PID-1 lesson. This lesson's job is the kernel mechanic underneath; that one's job is the Dockerfile.

---

## The workflow (copy this)

When a process will not die, is not dying cleanly, or is multiplying, run this in order.

1. **Find PID 1 and the tree.** In a container: `docker exec <c> ps -eo pid,ppid,pgid,stat,comm --forest`. If PID 1 is `sh`, `bash`, or `dash`, stop — you have a shell-form `CMD` and everything below is downstream of that.
2. **Read the exit code.** `docker inspect <c> --format '{{.State.ExitCode}}'` or `ps -a`. 143 = handled SIGTERM (good). 137 = SIGKILL (either OOM or a stop timeout). 127/126 = your entrypoint was never found or never executable.
3. **Time the death.** `time docker stop <c>`. Instant means the handler ran. A hair over 10 seconds means the signal went nowhere and the grace period expired — that number is a fingerprint.
4. **Prove delivery.** Bypass Docker and hit the process directly: `docker exec <c> kill -TERM 1`. If nothing happens, PID 1 has no handler. Confirm from the kernel: `docker exec <c> grep -E 'SigCgt|SigIgn|SigBlk' /proc/1/status` — those are hex bitmasks of caught/ignored/blocked signals. Bit 15 (`SIGTERM`) set in `SigCgt` means a handler exists.
5. **Count zombies.** `ps -eo stat,pid,ppid,comm | grep '^Z'`. Any steady-state zombie means somebody's parent is not reaping. Identify the parent by `ppid` — that is the process to fix, not the zombie.
6. **Apply the fix.** Exec-form `CMD` + a SIGTERM handler; add `--init` / `init: true` if the app spawns children; `exec` at the end of any wrapper script.
7. **Verify with a real in-flight request.** Start a request that takes seconds, `docker stop` mid-flight, and confirm the request *completes* and the logs show your drain path. Exit code should now be 0 (you exited cleanly) or 143.
8. **Set the grace period to reality.** Default 10s is shorter than most real drains. Set `stop_grace_period` above your worst-case unit of work, and give your handler its own safety-net timeout that fires *just under* it.

---

## Produce the artifact

A single C program that forks, execs, installs a SIGCHLD handler, reaps, deliberately manufactures a zombie so you can see state `Z`, and then orphans a child so you can watch reparenting. Build and run it on any Linux box (or `docker run --rm -it -v "$PWD":/w -w /w gcc:13 bash`).

**`procdemo.c`:**

```c
/* procdemo.c — fork, exec, zombies, SIGCHLD reaping, reparenting.
 * Build: cc -Wall -Wextra -o procdemo procdemo.c
 * Run:   ./procdemo
 */
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/wait.h>
#include <unistd.h>

static volatile sig_atomic_t reaped = 0;

/* Async-signal-safe ONLY. write(2) and waitpid(2) are on the safe list;
 * printf(3) is not — calling it here can deadlock in malloc's lock. */
static void on_sigchld(int signo)
{
    (void)signo;
    int saved_errno = errno;          /* never clobber the errno we interrupted */
    pid_t pid;

    /* LOOP. Standard signals are not queued: three children exiting during
     * this handler produce ONE more SIGCHLD, not three. Reap until dry. */
    while ((pid = waitpid(-1, NULL, WNOHANG)) > 0) {
        reaped++;
        write(STDOUT_FILENO, "[handler] reaped a child\n", 25);
    }
    errno = saved_errno;
}

int main(void)
{
    printf("parent  pid=%d ppid=%d\n\n", (int)getpid(), (int)getppid());
    fflush(stdout);

    /* ---------- Phase 1: manufacture a zombie ---------- */
    pid_t z = fork();
    if (z < 0) { perror("fork"); return 1; }
    if (z == 0)
        _exit(42);                    /* exits immediately; nobody wait()s yet */

    printf("[phase1] child %d exited. Parent is deliberately NOT calling wait().\n", (int)z);
    printf("[phase1] In another terminal, run:\n");
    printf("           ps -o pid,ppid,stat,comm -p %d\n", (int)z);
    printf("         STAT should be 'Z' and comm shown as <defunct>.\n");
    printf("[phase1] Press Enter to reap it...\n");
    fflush(stdout);
    getchar();

    int status;
    if (waitpid(z, &status, 0) == z && WIFEXITED(status))
        printf("[phase1] reaped %d, exit code %d -> zombie gone\n\n",
               (int)z, WEXITSTATUS(status));

    /* ---------- Phase 2: fork + exec under a SIGCHLD handler ---------- */
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);
    sa.sa_handler = on_sigchld;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART | SA_NOCLDSTOP;   /* restart slow syscalls;
                                                  don't fire on stop/cont */
    if (sigaction(SIGCHLD, &sa, NULL) < 0) { perror("sigaction"); return 1; }

    pid_t c = fork();
    if (c < 0) { perror("fork"); return 1; }
    if (c == 0) {
        /* Still the parent's address space (COW) until execvp lands.
         * fds and credentials survive exec; signal HANDLERS are reset to
         * default by exec, but IGNORED signals stay ignored (this is exactly
         * the mechanism nohup uses). */
        char *args[] = { "sh", "-c",
                         "echo \"[child]   pid=$$ ppid=$PPID, running via exec\"", NULL };
        execvp("sh", args);
        _exit(127);                   /* exec failed -> 127, the shell's convention */
    }

    while (reaped < 1)
        pause();                      /* pause() is NEVER restarted by SA_RESTART;
                                         it always returns -1/EINTR. That is fine —
                                         we loop on the flag, not the return value. */
    printf("[phase2] handler reaped %d child(ren) asynchronously\n\n", (int)reaped);

    /* ---------- Phase 3: orphan and reparent ---------- */
    pid_t o = fork();
    if (o < 0) { perror("fork"); return 1; }
    if (o == 0) {
        printf("[orphan]  pid=%d ppid=%d   (parent still alive)\n",
               (int)getpid(), (int)getppid());
        fflush(stdout);
        sleep(3);                     /* parent exits during this window */
        printf("[orphan]  pid=%d ppid=%d   (parent gone -> reparented)\n",
               (int)getpid(), (int)getppid());
        fflush(stdout);
        _exit(0);
    }

    printf("[phase3] parent exiting now WITHOUT waiting; child %d is orphaned.\n", (int)o);
    printf("[phase3] Watch its ppid change in ~3s. Also try: ps -o pid,ppid,stat -p %d\n",
           (int)o);
    fflush(stdout);
    return 0;
}
```

**Observe it:**

```bash
cc -Wall -Wextra -o procdemo procdemo.c
./procdemo

# --- in a second terminal, while phase 1 is waiting on Enter ---
ps -eo pid,ppid,stat,comm | grep -E 'Z|defunct'
#   PID  PPID STAT COMMAND
# 41823 41822 Z+   procdemo <defunct>       <- the zombie

# Proof that it is a corpse and not a process:
sudo kill -9 41823     # succeeds silently and does nothing at all
ps -o stat= -p 41823   # still Z

# Proof that memory is already released — no address space at all:
sudo cat /proc/41823/maps    # empty
sudo cat /proc/41823/status | head -4   # State: Z (zombie) — the slot still exists

# --- watch reparenting in phase 3 ---
ps -eo pid,ppid,comm | grep procdemo
```

### Step-by-step trace

1. **`fork()` in phase 1 returns twice.** The child takes the `z == 0` branch and `_exit(42)`s. The kernel immediately releases its address space, fds, and locks — but keeps a task slot holding `exit code 42`, because the parent might ask. The parent takes the `z > 0` branch and blocks on `getchar()`.
2. **`ps` shows `Z`.** The child is a zombie. `/proc/<pid>/maps` is empty — this is the concrete proof that a zombie is not a memory leak. The PID and the task slot are the only things held.
3. **`kill -9` on it does nothing.** There is no execution context to signal. The only exit from state `Z` is the parent calling `wait`.
4. **`waitpid(z, &status, 0)` collects it.** The kernel copies the packed status word out and frees the slot. `WEXITSTATUS(status)` unpacks 42. The PID is now reusable. Zombie gone.
5. **`sigaction` installs the handler.** `SA_RESTART` means blocking syscalls interrupted by SIGCHLD get transparently restarted instead of failing with `EINTR`. `SA_NOCLDSTOP` means we are not woken for children that merely *stopped*, only ones that terminated.
6. **Phase 2's `fork` + `execvp`.** In the gap, the child is a COW duplicate of the parent — same fds (which is why its `echo` reaches your terminal), same credentials. `execvp` then replaces the address space wholesale with `/bin/sh`. The fd table is untouched. The `_exit(127)` line is dead code unless `exec` fails.
7. **The child exits; the kernel raises SIGCHLD.** The parent — asleep in `pause()` — is interrupted. The handler's `waitpid(-1, ..., WNOHANG)` loop reaps it and `write`s (safely, unlike `printf`) to fd 1. The loop then returns 0 and exits. `reaped` becomes 1; the main loop's condition fails and it proceeds.
8. **Phase 3's child is orphaned.** The parent `return`s from `main` while the child sleeps. On the child's next `getppid()`, the parent is gone. The kernel has already reparented it — to the nearest ancestor with `PR_SET_CHILD_SUBREAPER` set, or PID 1 if none. On a bare container this prints `ppid=1`. Under a desktop `systemd --user` session it usually prints systemd's PID instead, **which is why you must not assert `ppid == 1`.**

---

## Pitfalls

**1. Shell-form `CMD` — PID 1 is a shell that ignores SIGTERM.**

**Symptom:** `docker stop` always takes almost exactly 10 seconds. Exit code 137. Occasional corrupt rows or truncated uploads after deploys. Nothing in the logs.

**What happens:** `CMD node server.js` becomes `/bin/sh -c "node server.js"`. `sh` is PID 1, so the kernel does not apply SIGTERM's default action (no handler installed), and `sh` does not forward signals to children anyway. Your app never learns it should stop. Grace period expires; SIGKILL tears down the namespace mid-write.

**Fix:** Use exec form: `CMD ["node", "server.js"]`. Add a real SIGTERM handler. If you need a wrapper script, end it with `exec node server.js` — `exec` replaces the shell process so your app inherits PID 1. Verify with `docker exec <c> ps -eo pid,comm` — PID 1 must not be a shell.

---

**2. Exec form, but still no handler — same 10 seconds.**

**Symptom:** You fixed the Dockerfile, PID 1 is now `node`/`dotnet`, and `docker stop` *still* takes 10 seconds.

**What happens:** The PID 1 rule is about *handlers*, not about shells. The kernel refuses to apply a default action to PID 1 for any signal it has not explicitly caught. A Node process with no `process.on('SIGTERM')` is exactly as deaf at PID 1 as `/bin/sh` was. It only *looked* like Node handled SIGTERM in dev because at PID 4712 the kernel's default action terminated it for you.

**Fix:** Register the handler explicitly. Node: `process.on('SIGTERM', shutdown)`. .NET: use the Generic Host / `UseConsoleLifetime`, or `PosixSignalRegistration.Create(PosixSignal.SIGTERM, ...)`. Confirm the handler is installed from the kernel's own bookkeeping: `grep SigCgt /proc/1/status` and check that bit 15 is set.

---

**3. .NET 10 silently removed the default SIGTERM handler.**

**Symptom:** A console worker or background service that drained cleanly on .NET 8/9 stops draining after upgrading to .NET 10. `AppDomain.ProcessExit` no longer fires. Nothing else changed.

**What happens:** Through .NET 9 the runtime installed its own termination handler that raised `ProcessExit`/`AssemblyLoadContext.Unloading`. As of .NET 10 the runtime deliberately no longer overrides the OS's signal handling, reverting to .NET Framework behavior — so those events are not raised at all. ASP.NET Core and Generic Host apps are unaffected (they register their own). Bare console apps relying on `ProcessExit` are.

**Fix:** Move to `IHostApplicationLifetime` / `UseConsoleLifetime` if you can, or register directly: `using var r = PosixSignalRegistration.Create(PosixSignal.SIGTERM, ctx => { ctx.Cancel = true; /* drain */ });`. Note this also removed the Windows `CTRL_SHUTDOWN_EVENT`/`CTRL_CLOSE_EVENT` defaults, so it is not a Linux-only regression.

---

**4. Reaping one child per SIGCHLD — zombies to PID exhaustion.**

**Symptom:** A long-lived supervisor accumulates `<defunct>` entries over days. Eventually `fork` fails with `EAGAIN`, `spawn ENOMEM`, or "Resource temporarily unavailable", and the process cannot start *any* subprocess. Restarting fixes it for a week.

**What happens:** Standard signals are not queued. Your handler calls `waitpid` once; meanwhile four more children exit; you get one SIGCHLD for all of them and reap exactly one. The rest are permanent zombies. Memory looks fine — because zombies do not hold memory — so every memory-shaped investigation comes up empty while the PID table fills.

**Fix:** Always `while (waitpid(-1, &st, WNOHANG) > 0);` in the handler. In containers, add `--init` / `init: true` so tini reaps orphans regardless of your app's diligence. Monitor `ps -eo stat | grep -c '^Z'` — steady-state should be ~0. If you never need exit statuses, `signal(SIGCHLD, SIG_IGN)` makes the kernel auto-reap.

---

**5. EINTR — the bug that only fires under load.**

**Symptom:** A `read`, `accept`, or `sleep` intermittently returns -1 with `errno == EINTR`, or a library throws `InterruptedException`-style errors, but only in production and only when subprocess churn is high.

**What happens:** A signal delivered while you are blocked in a slow syscall aborts the call. If you installed a SIGCHLD handler without `SA_RESTART`, every child exit becomes a coin flip that some unrelated blocking call fails. The failure rate scales with child-spawn rate, which is why it never reproduces locally.

**Fix:** Use `sigaction` with `SA_RESTART` (never bare `signal()`, whose restart semantics vary by platform — that inconsistency is the reason `sigaction` exists). Understand the limits: `pause()`, `select()`, `poll()`, and anything with a timeout are *never* restarted, so also wrap those in explicit `while (rc < 0 && errno == EINTR)` retry loops.

---

**6. SIGPIPE kills your pipeline stage.**

**Symptom:** `producer | head -5` makes `producer` die with exit code 141. Or a Go/C service writing to a closed socket vanishes with no log line, no stack trace, nothing.

**What happens:** Writing to a pipe or socket whose reader has closed raises `SIGPIPE`, and `SIGPIPE`'s *default action is terminate*. 141 = 128+13. In a shell pipeline this is a feature — it is how `head` tells `yes` to stop. In a network server it is a silent, log-free crash. Runtimes differ: Node, Python, Go, and the JVM all ignore or divert `SIGPIPE` for you (Go turns it into an `EPIPE` error on non-stdout/stderr fds). Hand-written C, and some C extensions, do not.

**Fix:** In servers, `signal(SIGPIPE, SIG_IGN)` at startup and handle `EPIPE` from `write` as an ordinary error. Or pass `MSG_NOSIGNAL` to `send`. Do not "fix" it in shell pipelines — that death is correct behavior.

---

**7. `kill -9` as a reflex.**

**Symptom:** "It didn't stop, so I `kill -9`'d it." Then: a corrupted SQLite/LMDB file, a stale `.pid` or lock file that blocks the next start, an unflushed write-ahead log, temp files that never get cleaned up, or child processes left orphaned and running.

**What happens:** SIGKILL cannot be caught, which means *by construction* no cleanup code runs. Your atexit handlers, your flush, your lock release, your child teardown — none of it. And SIGKILL is delivered to the one process you named, not its children, so its subprocesses are orphaned and keep running (and keep holding the port you were trying to free).

**Fix:** `kill -TERM` first, wait, and escalate to `-9` only if it genuinely hangs. If `-TERM` reliably does nothing, that is a bug to fix, not a step to skip — the fix is pitfall 1 or 2. To take down a whole tree, signal the process group: `kill -TERM -<pgid>` (note the negative PID). If `-9` is your habit, the corruption is not bad luck, it is scheduled.

---

**8. Assuming an orphan's ppid is 1.**

**Symptom:** A test that asserts a daemonized process reparented to init passes in CI (in a container) and fails on a developer laptop. Or a supervisor's "am I the top?" logic misbehaves under systemd.

**What happens:** Since Linux 3.4, an orphan reparents to *the nearest living ancestor* marked with `prctl(PR_SET_CHILD_SUBREAPER, 1)`, and only reaches PID 1 if no ancestor claimed the role. `systemd --user`, tmux servers, some CI runners, and container init shims all set it. So `ppid` after orphaning is environment-dependent. Also note the attribute is *not* inherited across `fork` — but *is* preserved across `execve`.

**Fix:** Do not assert `ppid == 1`. Assert `ppid != original_parent_pid`, which is what you actually mean. If you are writing a supervisor and want to guarantee you collect your descendants' statuses even after double-forks, set `PR_SET_CHILD_SUBREAPER` on yourself explicitly rather than hoping.

---

## Coming from Windows

**There is no `fork`.** Not "it's discouraged" — the NT kernel technically supports it (the POSIX/SFU subsystems used it, and `NtCreateProcess` can do it), but Win32 does not expose it, and too much per-process user-mode state (loader locks, CSRSS registration, TLS callbacks) assumes it will never happen. Cygwin emulates it by creating a suspended process and manually copying memory across, which is why Cygwin `fork` is roughly two orders of magnitude slower than Linux's and why `./configure` scripts crawl on Windows. WSL2 has a real `fork` because it is a real Linux kernel in a VM.

**`CreateProcess` takes a command line, not an argv.** This is a genuine and lasting difference. Unix `execve` takes `char *argv[]` — an actual array, delivered to the child intact, with no parsing step and therefore no quoting. Windows takes a single `lpCommandLine` string, and *the child* is responsible for splitting it, conventionally via `CommandLineToArgvW`. Anything not using that convention (`cmd.exe` most notoriously) splits differently. This is the root of Windows argument-quoting hell — the escaping rules for backslashes-before-quotes are genuinely baroque, and it is why .NET added `ProcessStartInfo.ArgumentList` to build the string correctly for you. On Unix there is nothing to escape because there is no string.

**Windows has no signals.** The `signal()` in the MSVC CRT is a stub: it supports a handful of C-standard signals (`SIGABRT`, `SIGFPE`, `SIGSEGV`, `SIGINT`, `SIGTERM`), most only via an explicit `raise()` from your own process. You cannot `kill -USR1` another process on Windows. There is no equivalent. The near-analogs are:

- **Console control events** — `CTRL_C_EVENT`, `CTRL_BREAK_EVENT`, `CTRL_CLOSE_EVENT`, `CTRL_LOGOFF_EVENT`, `CTRL_SHUTDOWN_EVENT`, delivered via `SetConsoleCtrlHandler`. Two things differ sharply from signals: the handler runs on a **brand-new thread** the OS injects (not a hijacked existing one, so the async-signal-safety rules do not apply the same way — but you now have real concurrency against your own state), and they only reach processes attached to a console. A Windows *service* or GUI app never gets them; services receive `SERVICE_CONTROL_STOP` through their own dispatcher instead. There is also a hard timeout: return from `CTRL_CLOSE_EVENT` too slowly and Windows kills you anyway.
- **`TerminateProcess`** — the SIGKILL analog. Uncatchable, no cleanup. But note it is *only* a SIGKILL analog; there is no built-in SIGTERM analog for a non-console process, which is why "graceful shutdown" on Windows is usually a bespoke named-pipe or event-object protocol rather than a signal.

**No zombies — because the exit code is stored somewhere explicit.** This is a real design difference, not just terminology. On Windows, `CreateProcess` gives you a `HANDLE` to the process object, and the kernel object stays alive as long as *any* handle to it is open. The exit code lives in that object; you retrieve it with `GetExitCodeProcess`. When you `CloseHandle`, the object is freed. So the parent-child relationship carries no cleanup obligation at all — Windows does not even reliably track a parent pointer for lifetime purposes, and a child whose parent dies is not "reparented" because there was nothing to reparent to.

The trade is that the zombie problem becomes a **handle leak** problem: hold a `HANDLE` to a long-dead process and you pin a kernel object forever. Same failure, different accounting — and arguably worse, because a zombie is visible in `ps` while a leaked handle needs `handle.exe` or a WinDbg `!handle` to find. Windows also recycles PIDs aggressively, which is precisely why handles exist: the handle is a stable reference and the PID is not. On Unix the zombie *is* the mechanism that makes a PID a stable reference until you release it. Two solutions to the same problem, from opposite directions.

**Ctrl+C.** On Unix the *terminal driver* generates SIGINT and sends it to the foreground process group — the kernel does the fan-out, and every process in the pipeline gets it. On Windows, Ctrl+C sends `CTRL_C_EVENT` to every process attached to that console, and any of them may handle it independently. Similar effect, entirely different plumbing: a Unix process group is a kernel-level signal-delivery target that exists whether or not a terminal is involved; a Windows console attachment is a property of the console subsystem.

**Job objects vs process groups.** These get conflated and should not be. A Unix **process group** is a signal-routing label — its purpose is `kill(-pgid, sig)` and terminal foreground/background arbitration. It controls nothing else: no resource limits, no lifetime coupling. A Windows **job object** is a resource-and-lifetime container much closer to a Linux **cgroup**: memory caps, CPU rate limits, active process count, and `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, which terminates every process in the job when the last handle closes. There is no Unix "kill this tree when I die" primitive that clean — the closest is `PR_SET_PDEATHSIG` (per-child, and it fires on *thread* exit, which is a known sharp edge) or a cgroup + `cgroup.kill`. So: process group ≈ signal target; job object ≈ cgroup. Do not map them onto each other.

**The practical upshot for you:** your Docker containers run the Unix model, not the Windows one, regardless of what your dev box does. Docker Desktop on Windows runs a Linux VM. Everything about PID 1, SIGTERM, and zombies applies in full to code you develop on Windows and ship to ECS or AKS — and none of it is exercised by `dotnet run` or `node server.js` on your laptop, where your app is a normal mid-table PID with default dispositions intact. That gap is the trap: the PID 1 rule *only* manifests in the environment you do not develop in.

---

## Terms used

**Process** — A kernel-managed execution context: an address space, a file descriptor table, credentials, and identity (pid/ppid/pgid/sid). The program it runs is replaceable; everything else is what the process *is*.

**Address space** — The mapped memory regions of a process (text, data, heap, stacks, shared libs). The one thing `execve` throws away and replaces. Visible at `/proc/<pid>/maps`.

**Copy-on-write (COW)** — The kernel's lazy duplication of memory at `fork`. Both processes share physical pages marked read-only; the first write to a page triggers a fault that allocates a private copy. Makes `fork` cheap regardless of process size.

**`fork(2)`** — Duplicates the calling process. Returns twice: 0 in the child, the child's PID in the parent, -1 on failure. In a multithreaded process, only the calling thread survives into the child.

**`execve(2)`** — Replaces the current process's address space with a new program. Does not create a process. Returns only on failure. The PID, fds, and credentials all survive it.

**`posix_spawn(3)`** — A library-level fork+exec combined, taking file-actions and attribute objects. Implemented on glibc via `clone(CLONE_VM|CLONE_VFORK)`, giving vfork's speed without vfork's hazards. What most language runtimes actually call.

**`vfork(2)`** — Creates a child sharing the parent's address space with the parent suspended until `exec` or `_exit`. Fast, and dangerous enough that you should reach for `posix_spawn` instead.

**Zombie (`<defunct>`, state `Z`)** — A process that has terminated but whose exit status has not been collected by its parent. Holds a PID and a task slot; holds no memory, no fds, no locks. Unkillable — it is already dead.

**Reaping** — A parent calling `wait`/`waitpid` to collect a dead child's exit status, which frees the task slot and the PID.

**Orphan / reparenting** — A process whose parent exited. The kernel reassigns it to the nearest living ancestor marked as a child subreaper, or to PID 1 if there is none.

**Child subreaper** — A process that set `prctl(PR_SET_CHILD_SUBREAPER, 1)` (Linux 3.4+), volunteering to act as init for its descendants. Not inherited across `fork`; preserved across `execve`.

**`SIGCHLD`** — The signal delivered when a child changes state. Default disposition is *ignore*. Not queued, which is why handlers must reap in a loop.

**Process group** — A set of processes signalable as a unit via `kill(-pgid, sig)`. The shell puts each pipeline in one. A signal-routing label only — no resource semantics.

**Session / controlling terminal** — A session groups process groups under one leader and at most one terminal. The terminal generates SIGINT/SIGQUIT/SIGTSTP for the session's *foreground* process group, and SIGHUP for the leader on hangup.

**Async-signal-safety** — The property of being safe to call from a signal handler, which can interrupt any thread mid-instruction. `write` is safe; `printf` and `malloc` are not. The full list is in `signal-safety(7)`.

**`EINTR` / `SA_RESTART`** — A slow syscall interrupted by a signal fails with `EINTR`. `SA_RESTART` (via `sigaction`) makes the kernel transparently restart it — except for `pause`, `select`, `poll`, and anything with a timeout.

**Exit status** — The packed word `wait` returns. Not an exit code: decode with `WIFEXITED`/`WEXITSTATUS`/`WIFSIGNALED`/`WTERMSIG`. Only the low 8 bits of `exit(n)` survive.

**PID 1** — The init process of a PID namespace. The kernel does not apply default signal actions to it — unhandled signals are dropped rather than acting. It also inherits all orphans and must reap them.

**tini** — A minimal container init that forwards signals to its child and reaps zombies. Bundled with Docker; enabled with `docker run --init` or Compose's `init: true`.

---

## Going deeper

### Immediately relevant

- [`fork(2)` — Linux manual page](https://man7.org/linux/man-pages/man2/fork.2.html) — The authoritative list of what is and is not inherited across a fork; the "not inherited" section is the one worth memorizing.
- [`execve(2)` — Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html) — Confirms exactly what survives an exec (fds without `FD_CLOEXEC`, credentials, pid) versus what is reset (handlers, but not ignored dispositions).
- [`signal(7)` — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — The full signal table with default dispositions, and the paragraph specifying PID 1's special treatment that this whole lesson's container section rests on.
- [`signal-safety(7)` — Linux manual page](https://man7.org/linux/man-pages/man7/signal-safety.7.html) — The definitive list of async-signal-safe functions. Check it before writing any handler.
- [`wait(2)` — Linux manual page](https://man7.org/linux/man-pages/man2/wait.2.html) — The `W*` status macros and the exact semantics of `SIGCHLD` set to `SIG_IGN`.
- [Breaking change: .NET runtime no longer provides default termination signal handler](https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/10.0/sigterm-signal-handler) — The .NET 10 change from pitfall 3, straight from Microsoft, with the `PosixSignalRegistration` replacement code.

### Variations worth building

- [`PR_SET_CHILD_SUBREAPER(2const)`](https://man7.org/linux/man-pages/man2/PR_SET_CHILD_SUBREAPER.2const.html) — Extend `procdemo.c`: set the subreaper flag on the parent, double-fork a grandchild, and watch the orphan land on *you* instead of PID 1. This is how tini, systemd, and every process supervisor stay in control of their tree.
- [tini — a tiny but valid init for containers](https://github.com/krallin/tini) — Under 300 lines of C. Read it end to end; it is a complete, production implementation of exactly the signal-forwarding and reaping loop this lesson describes.
- [`credentials(7)` — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Real/effective/saved uid semantics. Add a `setuid` to the gap in `procdemo.c` and prove the exec'd program cannot climb back.
- [`daemon(7)` — Linux manual page](https://man7.org/linux/man-pages/man7/daemon.7.html) — The classic double-fork/`setsid` daemonization ritual, step by step, plus systemd's argument for why you should not do any of it anymore. Good for understanding *why* `setsid` and `disown` differ.
- [`posix_spawn(3)` — Linux manual page](https://man7.org/linux/man-pages/man3/posix_spawn.3.html) — Rewrite phase 2 of `procdemo.c` with `posix_spawn` and file-actions; compare the ergonomics against the fork/exec gap.

### Further reading

- [`credentials(7)`](https://man7.org/linux/man-pages/man7/credentials.7.html) and [`pid_namespaces(7)`](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html) — The latter explains PID 1 semantics *inside a namespace*, including what happens to every other process when the namespace's PID 1 dies, and why containers behave the way they do.
- [`sigaction(2)`](https://man7.org/linux/man-pages/man2/sigaction.2.html) — Every flag (`SA_RESTART`, `SA_NOCLDSTOP`, `SA_NOCLDWAIT`, `SA_SIGINFO`) and the explicit account of why `signal()` is unportable.
- [Dealing with process termination in Linux](https://iximiuz.com/en/posts/dealing-with-processes-termination-in-Linux/) — A careful practical walkthrough of PID 1, subreapers, and orphan handling with worked examples.
- [Docker guide — image authoring, lifecycle, and PID 1 in practice](../../docker/_index.md) — The Dockerfile-side companion: exec form, `STOPSIGNAL`, `stop_grace_period`, healthchecks, restart policies, and full graceful-drain implementations in Node, Python, and Go.

### Bridge to L03

The lesson deliberately left one thread hanging. `exec` replaces the address space and leaves the file descriptor table untouched — and that gap between `fork` and `exec`, where the child can rearrange its own fds before becoming a different program, is not just an implementation detail. It is the entire mechanism behind `>`, `<`, `2>&1`, and `|`.

**[L03 — File descriptors, pipes, redirection, and stdio](./L03-file-descriptors-pipes-and-redirection.md)** picks it up there: what an fd actually points at (and why the three-layer fd → open file description → inode structure explains `2>&1` ordering, shared file offsets after fork, and `O_APPEND`), how `pipe()` + `fork()` + `dup2()` + `exec` compose into a shell pipeline, what `FD_CLOEXEC` is protecting you from, and why stdio's buffering silently switches from line-buffered to fully-buffered the moment your output stops being a terminal — the reason your container logs are empty until it crashes. It also closes the loop on SIGPIPE from pitfall 6, which only makes sense once you can see both ends of the pipe.
