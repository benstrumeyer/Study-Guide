# File Descriptors, Pipes, and Redirection
> **A file descriptor is not a file**: it is a small integer index into a per-process array of pointers, and almost every confusing thing about Unix I/O follows from that one indirection.

**Tier:** Novice  ·  **Lesson handle:** Write a C program that builds `ls | wc -l` by hand with `pipe()`, `fork()`, `dup2()`, and `execlp()` — and explain why every `close()` in it is load-bearing.

---

## Intuition

Think of a coat check. You hand over a coat and get a numbered tag. The tag is not the coat. The tag is small, cheap to copy, and meaningless outside that particular coat-check counter — tag 3 at this restaurant has nothing to do with tag 3 across the street. A file descriptor is that tag: a small non-negative integer, valid only inside your process, that indexes a row in a table the kernel keeps on your behalf.

Now notice that the coat check has two layers, not one. The tag points to a **hook**, and the hook holds the coat. Two tags can point at the same hook — that is what `dup2()` does. That is also what happens when you `fork()`: the child gets a photocopy of your entire tag rack, and every copied tag points at the same hooks you were using. So when your child walks forward and moves a coat, you see it move too. This is why a forked child writing to an inherited fd advances *your* file offset. The offset does not live in your process. It lives on the hook.

And there is a third layer: the coat itself. Several hooks can hold the same coat — that is what two independent `open()` calls on the same path give you. Two hooks, one coat, two separate positions. Write through one and the other's position does not move, which is exactly why two processes that each `open()` the same logfile and each `write()` will happily stomp on each other, while two processes sharing a single inherited fd will not.

That three-layer picture — **tag rack → hooks → coats**, or in kernel terms **fd table → open file description → inode** — is the whole lesson. Everything else is a corollary. `>` versus `>>` is a flag on the hook. `2>&1` is "make tag 2 point at whatever hook tag 1 currently points at" — which is why the order you say it in changes the answer. A pipe is a coat with no filesystem name that evaporates the moment the last hook pointing at it is gone. An fd leak is a tag you forgot to hand back, and the coat stays hanging forever.

You already have the muscle for this from JavaScript. A `Buffer` handed to two closures is one buffer; two `Buffer.from()` calls are two buffers. Same distinction, same bugs. The difference is that in Unix the sharing crosses process boundaries, survives `exec()`, and is invisible in your source code — the aliasing was set up by whoever spawned you, before your `main()` ran.

The reason this matters to you specifically: you develop on Windows and ship into containers, so you meet this model exactly when it breaks. Your logs vanish when you pipe to `docker logs`. Your Node server dies at 1024 connections with `EMFILE`. Your `tail -f` blocks forever because something upstream never closed a write end. Those are not three bugs. They are one model, met three times.

---

## What's actually happening

### The three tables

```
   Process A (parent)                 Process B (child, after fork)
   ┌──────────────────┐               ┌──────────────────┐
   │  fd table        │               │  fd table        │
   │  (per-process)   │               │  (per-process)   │
   ├────┬─────────────┤               ├────┬─────────────┤
   │ fd │ ptr  flags  │               │ fd │ ptr  flags  │
   ├────┼─────────────┤               ├────┼─────────────┤
   │  0 │  ●   -      │               │  0 │  ●   -      │
   │  1 │  ●   -      │──┐         ┌──│  1 │  ●   -      │
   │  2 │  ●   -      │  │         │  │  2 │  ●   -      │
   │  3 │  ●   CLOEXEC│  │         │  │  3 │  ●   CLOEXEC│
   └────┴─────────────┘  │         │  └────┴─────────────┘
                         │         │
              fork() copies the TABLE, not the descriptions.
              Both fd 1s point at the SAME row below.
                         │         │
                         ▼         ▼
   ┌───────────────────────────────────────────────────────┐
   │  open file description table  (system-wide)           │
   ├──────────────┬──────────┬───────────────┬─────────────┤
   │  ofd #17     │ offset=  │ status flags: │ inode ptr ● │◄─┐
   │  (app.log)   │  4096    │ O_WRONLY|     │             │  │
   │              │  SHARED  │ O_APPEND      │             │  │
   ├──────────────┼──────────┼───────────────┼─────────────┤  │
   │  ofd #23     │ offset=  │ O_RDONLY      │ inode ptr ● │◄─┤
   │  (app.log,   │  0       │               │             │  │
   │   2nd open)  │ INDEPEND.│               │             │  │
   └──────────────┴──────────┴───────────────┴─────────────┘  │
                                                              │
   ┌──────────────────────────────────────────────────────┐   │
   │  inode table (system-wide)                           │   │
   ├──────────────────────────────────────────────────────┤   │
   │  inode 8812: type=regular, size, uid/gid, mode,      │───┘
   │              timestamps, block map, link count       │
   └──────────────────────────────────────────────────────┘
```

Read the three invariants straight off the diagram:

1. **`fork()` copies the fd table, not the descriptions.** Parent fd 1 and child fd 1 point at *the same* ofd #17. They share the offset. Child writes 100 bytes, parent's next write lands at 4196. No coordination, no surprise — one offset, two tags.
2. **`dup2(a, b)` makes fd `b` point at fd `a`'s ofd.** Same sharing, within one process. This is why `dup2` is the entire implementation of shell redirection.
3. **Two independent `open()`s on one path make two ofds sharing one inode.** ofd #17 and ofd #23 have separate offsets. Same file, two positions. This is the sharp edge under concurrent log writers.

The **status flags live on the ofd**, not on the fd and not on the inode. `O_APPEND`, `O_NONBLOCK`, and `O_SYNC` are ofd properties, changeable later with `fcntl(fd, F_SETFL, ...)`. The **`FD_CLOEXEC` flag is the exception**: it lives on the *fd table row*, because it is a property of that one tag, not of the coat. That asymmetry is why you set `O_APPEND` with `F_SETFL` but `FD_CLOEXEC` with `F_SETFD` — two different fcntl commands, and mixing them up is a classic.

### fd 0, 1, 2 are a convention, not a law

Nothing in the kernel blesses 0/1/2. They are ordinary fds that your parent arranged before `exec()`, and `open()` is specified to return **the lowest unused fd**, which is what makes the classic `close(1); open("f", ...)` trick work (and why it is fragile — use `dup2`, which is explicit and atomic).

```bash
ls -l /proc/self/fd        # the tag rack of the process running ls
readlink /proc/$$/fd/1     # where your shell's stdout actually points
```

If you `exec` a program with fd 1 closed, its first `open()` returns 1, and every `printf` silently writes into that file. That is not a hypothetical; it is a real CVE class in setuid binaries.

### Shell redirection is `dup2` with sugar on top

The shell parses redirections **left to right**, and each one is a `dup2` executed in that order. Desugar it and the famous gotcha stops being a riddle:

```bash
cmd > f 2>&1
#  1. open("f") -> ofd_F;  dup2(ofd_F_fd, 1)   → fd 1 points at f
#  2. dup2(1, 2)                                → fd 2 points at WHAT 1 POINTS AT NOW = f
#  Result: stdout AND stderr → f.

cmd 2>&1 > f
#  1. dup2(1, 2)          → fd 2 points at what 1 points at NOW = the terminal
#  2. open("f"); dup2(..., 1) → fd 1 points at f. fd 2 UNCHANGED, still the terminal.
#  Result: stdout → f, stderr → terminal.
```

`2>&1` does not mean "merge stderr into stdout forever." It means "copy the current value of the pointer in slot 1 into slot 2." It is a snapshot, not a subscription. `&>f` (bash/zsh) is the unambiguous "both to f" form; `>f 2>&1` is the portable one.

`>` versus `>>` is the same table, one layer down: `>` is `open(f, O_WRONLY|O_CREAT|O_TRUNC)`, `>>` is `open(f, O_WRONLY|O_CREAT|O_APPEND)`. The `O_APPEND` flag sits on the ofd and makes each `write()` do "seek to current end, then write" **atomically inside the kernel**. That atomicity is the only reason multiple processes can append to one logfile without shredding it. Do the "same" thing by hand — `lseek(fd, 0, SEEK_END); write(fd, ...)` — and you have inserted a preemption point between the seek and the write. Under load you will get interleaved, overwritten records. (Caveat: `O_APPEND` atomicity is a *local* filesystem guarantee. On NFS it is simulated client-side and the man page explicitly warns it can corrupt files with concurrent appenders.)

### Pipes: a kernel ring buffer with reference-counted ends

`pipe(fds)` gives you `fds[0]` (read end) and `fds[1]` (write end) pointing at two ofds over one anonymous, nameless inode holding a ring buffer.

- **Capacity: 64 KiB** (16 × 4 KiB pages) since Linux 2.6.11. Tunable per-pipe via `fcntl(fd, F_SETPIPE_SZ, n)`, capped for unprivileged users by `/proc/sys/fs/pipe-max-size` (default **1 MiB**). Since Linux 4.9 that ceiling also caps a *new* pipe's default capacity; since 4.5 the default can be reduced below 16 pages when `/proc/sys/fs/pipe-user-pages-soft` (default 16384 pages) is exceeded. **Version-dependent — check your kernel, don't trust the number in a blog post.**
- **EOF is reference-counted.** `read()` returns 0 ("EOF") only when the write end's refcount hits **zero**. Not when *a* writer closes — when the *last* one does. Every process that inherited a copy of that write end is a writer. This is the single most common hang in hand-built pipelines.
- **SIGPIPE/EPIPE is the mirror image.** Write to a pipe with no readers left and the kernel raises `SIGPIPE`, whose default action is to kill you. Ignore or block it and `write()` returns `-1/EPIPE` instead. This is *by design*: `find / | head -5` must not run `find` to completion. `head` exits, drops the read end, `find`'s next write gets SIGPIPE, `find` dies. That is the feature, not a crash. It also means a long-running daemon that ignores SIGPIPE must actually check `write()`'s return value, or it will spin forever writing into the void.
- **`PIPE_BUF` = 4096 on Linux** (POSIX floor: 512). Writes of `≤ PIPE_BUF` bytes are atomic — they will not interleave with another writer's. Above that, no guarantee. This is why multiple processes can append short lines to one pipe and stay coherent, and why an 8 KiB log line from two writers comes out shredded.

**Named pipes (FIFOs)** — `mkfifo /tmp/f` — are the same ring buffer with a filesystem name, so unrelated processes can meet. The gotcha: `open()` on a FIFO **blocks until the other end opens**, unless you pass `O_NONBLOCK`. That rendezvous semantic deadlocks CI scripts constantly.

### stdio buffering: the reason your logs disappear

This is the bug you will actually hit in Docker, so read it twice. The kernel does not buffer here — **glibc does**, in userspace, in `FILE *`. And it picks the mode by sniffing the fd at first use:

| stdout is a… | glibc mode | flushes when |
|---|---|---|
| **tty** | line-buffered | every `\n` |
| **pipe / file** | **fully buffered** (typically 4 KiB, `BUFSIZ` is 8192; glibc sizes from `st_blksize`) | buffer fills, `fflush()`, or clean `exit()` |
| **stderr** | unbuffered | always, immediately |

So: `./app` in a terminal logs perfectly. `./app | tee log` or `docker logs` your container and output arrives in 4 KiB gulps — or **never**, if the process is killed by `SIGKILL`/OOM/`docker kill`, because the buffered bytes were in *userspace heap* and died with the process. Your "missing logs right before the crash" were never written. They never left the process.

Fixes, in order of preference:

```bash
stdbuf -oL -eL ./app | tee log     # force line-buffering (LD_PRELOAD shim; only works on
                                   #   dynamically-linked programs that use stdio, and NOT
                                   #   on programs that call setvbuf() themselves)
PYTHONUNBUFFERED=1 python app.py   # or python -u
node app.js                        # Node: stdout to a PIPE is async+buffered, to a TTY sync.
                                   #   process.stdout.write can be lost on process.exit().
```

In C, do it yourself and stop guessing: `setvbuf(stdout, NULL, _IOLBF, 0);` early in `main()`. In .NET, `Console.Out.Flush()` or `AutoFlush = true`. In containers, log to **stderr** (unbuffered) for anything you need to see when things die — this is not superstition, it is the table above.

### CLOEXEC, fd leaks, and EMFILE

`fork()` copies the tag rack; `exec()` by default **keeps** it. Every fd you had is still open in the program you just exec'd. That is a real bug with two faces:

- **Security:** you hold `/etc/shadow` or a DB socket or a TLS private key fd, and you spawn a user-supplied hook script. It inherits the fd. It does not need permissions — the tag is already in its rack. It just reads fd 7.
- **Hangs:** you spawn a child while holding a pipe write end you meant to keep to yourself. The child inherits it, never writes to it, never exits. The refcount never hits zero. Your reader blocks on `read()` forever. You will blame the pipe. The pipe is fine.

The fix is `O_CLOEXEC` **at open time**, on every syscall that has it: `open(..., O_CLOEXEC)`, `pipe2(fds, O_CLOEXEC)`, `accept4(..., SOCK_CLOEXEC)`, `socket(..., SOCK_STREAM|SOCK_CLOEXEC, 0)`, `dup3(old, new, O_CLOEXEC)`. Do **not** open first and `fcntl(fd, F_SETFD, FD_CLOEXEC)` second in a threaded program — the man page is explicit that another thread can `fork()`+`exec()` in the gap and leak the fd. There is no lock you can take. Atomic-at-creation is the only correct answer. (Bare `dup2()` deliberately does **not** copy CLOEXEC — the new fd is always inheritable. That is usually what you want for stdio setup and a trap everywhere else.)

Since Linux 5.9, `close_range(3, ~0U, 0)` is the fast, correct "shut everything above stderr" before exec; `CLOSE_RANGE_CLOEXEC` (5.11+) marks instead of closes. It replaces the old `for (i=3; i<getdtablesize(); i++) close(i);` loop.

**`EMFILE` — "too many open files"** is the fd table hitting `RLIMIT_NOFILE`. Every socket, every file, every pipe end, every `epoll` fd, every `inotify` watch is a tag.

```bash
ulimit -n                       # soft limit for this shell
ulimit -Hn                      # hard ceiling you may raise to without privilege
cat /proc/<pid>/limits          # what the RUNNING process actually got — the only truth
ls -l /proc/<pid>/fd | wc -l    # current usage
lsof -p <pid>                   # what they are, with names
```

The Node version: a soft limit of 1024 (still common in minimal containers) caps you near 1024 concurrent connections, and the failure is not graceful — `accept()` returns `EMFILE`, your accept loop may spin hot. Raise the limit **and** find the leak. In a container the limit comes from the runtime, not your host shell: `docker run --ulimit nofile=65535:65535`, or `LimitNOFILE=` in a systemd unit. Note that systemd's modern default already grants a large hard limit; the soft limit is what bites.

### "Everything is a file" taken to its conclusion

Linux pushed the fd abstraction past files: `epoll_create1()` gives you an **fd that represents a readiness set**; `eventfd()` an fd that is a counter you can wake a poller with; `timerfd_create()` an fd that becomes readable when a timer fires; `signalfd()` an fd that turns async signals into readable bytes; `pidfd_open()` an fd that refers to a process without PID-reuse races. The payoff: *one* `epoll_wait()` loop can wait on sockets, timers, signals, and child exits uniformly — no `SIGCHLD` handler, no self-pipe trick, no `pselect` mask juggling. This is the machinery under libuv, and therefore under your Node event loop. Detail on `epoll` semantics — level vs edge triggering, thundering herds — is **L07**.

### Inherited listening sockets and SO_REUSEADDR

The listening socket is just an fd, so it can be inherited or passed. That is the entire basis of zero-downtime restarts: systemd socket activation (`sd_listen_fds()` hands you fd 3), or a supervisor that `fork()`s a new binary which inherits the listener and both drain in parallel.

Two flags get conflated constantly:

- **`SO_REUSEADDR`** on Linux mostly means "let me `bind()` even though there are old connections in `TIME_WAIT` on this port." It is what saves you from "Address already in use" for 60 seconds after a restart. It does **not** let two live sockets share a port.
- **`SO_REUSEPORT`** (Linux 3.9+) *does*: N processes each `bind()` the same port and the kernel load-balances incoming connections across them. That is a different tool with a different failure mode (in-flight connections queued to a dying worker's accept queue get dropped) — which is exactly why fd-passing/socket-activation is preferred when you need a *truly* clean handoff.

---

## The workflow (copy this)

1. **Draw the three tables before you debug.** "Who else points at this ofd?" answers hangs. "Are these one ofd or two?" answers interleaved-log corruption. Guessing answers nothing.
2. **Look at the actual rack:** `ls -l /proc/<pid>/fd` shows every fd and its target as a symlink. `lsof -p <pid>` names them. For a leak, sample twice a minute apart and diff — a leak is monotonic growth in one category.
3. **Desugar every redirection into `dup2` calls, left to right,** before you argue about it. If you cannot say what fd 2 points at *at that moment*, you do not know what the command does.
4. **Assume stdio is fully buffered until proven otherwise.** Anything piped is buffered. If output is missing near a crash, that is your first hypothesis, not your last: re-run with `stdbuf -oL` / `-u` / `PYTHONUNBUFFERED=1` and see if it reappears.
5. **In any `pipe()`+`fork()` code, close every end you do not use — in every process, immediately after the fork.** Write the closes at the same time as the `dup2`. Do not defer them. The parent is the one you will forget.
6. **Open with `O_CLOEXEC` by default; opt *into* inheritance.** The default is backwards. Fight it at every creation site: `pipe2`, `accept4`, `socket`, `dup3`, `open`.
7. **Check `/proc/<pid>/limits`, not `ulimit -n`,** when diagnosing `EMFILE`. Your shell's limit is not the daemon's limit; the container runtime and systemd both override it.
8. **Decide your SIGPIPE policy on purpose.** A CLI filter should die on SIGPIPE (default) so `| head` works. A server must ignore it and check `write()`'s return — but then never assume `write()` succeeded.

---

## Produce the artifact

`ls | wc -l`, with no shell. Build it, run it, then read the trace.

```c
/* handpipe.c — implement `ls | wc -l` by hand.
 * Build: cc -Wall -Wextra -O2 -o handpipe handpipe.c
 */
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <sys/wait.h>
#include <unistd.h>

/* _exit(), not exit(): in a forked child, exit() would run atexit handlers and
 * flush the parent's inherited stdio buffers a SECOND time — duplicated output. */
static void die(const char *what) {
    fprintf(stderr, "handpipe: %s: %s\n", what, strerror(errno));
    _exit(127);
}

static int dup2_retry(int oldfd, int newfd) {
    int r;
    do { r = dup2(oldfd, newfd); } while (r < 0 && errno == EINTR);
    return r;
}

int main(void) {
    int fds[2];
    if (pipe(fds) < 0) die("pipe");
    const int rd = fds[0], wr = fds[1];   /* rd=read end, wr=write end */

    pid_t left = fork();                  /* the producer: ls */
    if (left < 0) die("fork left");
    if (left == 0) {
        if (dup2_retry(wr, STDOUT_FILENO) < 0) die("dup2 stdout");
        if (close(rd) < 0) die("close rd (left)");   /* never read from it   */
        if (close(wr) < 0) die("close wr (left)");   /* fd 1 is the copy now */
        execlp("ls", "ls", (char *)NULL);
        die("execlp ls");                 /* only reached if exec failed */
    }

    pid_t right = fork();                 /* the consumer: wc -l */
    if (right < 0) die("fork right");
    if (right == 0) {
        if (dup2_retry(rd, STDIN_FILENO) < 0) die("dup2 stdin");
        if (close(rd) < 0) die("close rd (right)");
        if (close(wr) < 0) die("close wr (right)"); /* CRITICAL: see trace step 5 */
        execlp("wc", "wc", "-l", (char *)NULL);
        die("execlp wc");
    }

    /* The parent uses neither end. If it holds either one, the refcount never
     * drops to zero and the pipeline hangs. This is THE bug. */
    if (close(rd) < 0) die("close rd (parent)");
    if (close(wr) < 0) die("close wr (parent)");

    int status, rc = 0;
    for (int i = 0; i < 2; i++) {
        pid_t p = wait(&status);
        if (p < 0) die("wait");
        /* Shell convention: pipeline status = last command's status. */
        if (p == right)
            rc = WIFEXITED(status) ? WEXITSTATUS(status)
                                   : 128 + WTERMSIG(status);
    }
    return rc;
}
```

### Step-by-step trace

**1. Before `pipe()`.** Parent's rack: `0,1,2` → the tty. Lowest free fd is 3.

**2. After `pipe(fds)`.** Kernel allocates one anonymous pipe inode (64 KiB ring buffer) and **two** ofds over it: one read-only, one write-only. Parent rack is now `0,1,2` → tty, `3` → ofd_read, `4` → ofd_write. Refcounts: **read end 1, write end 1.**

**3. After `fork()` #1.** The rack is *copied*. Child `left` has `3` → ofd_read and `4` → ofd_write pointing at the *same* ofds. Refcounts double: **read end 2, write end 2.** Nothing was duplicated in the kernel except pointers.

**4. Inside `left`.** `dup2(4, 1)` first closes whatever fd 1 held (the tty) then makes fd 1 point at ofd_write. Write-end refcount goes 2 → 3 (fds 1 and 4 both point there, plus the parent's 4). Then `close(3)` — `left` will never read, and if it held the read end while `ls` wrote more than 64 KiB, it could deadlock waiting on a reader that is itself. Then `close(4)` — the *original* tag. Not the coat: fd 1 still points at ofd_write, and `close()` decrements a refcount, it does not destroy a description. Write-end refcount: 2 (left's fd 1, parent's fd 4).

> **The trap you dodged by luck:** if fd 1 had been closed before `pipe()`, `pipe()` would have returned `fds[1] == 1`, and `close(wr)` would have closed your just-installed stdout. Robust code guards with `if (wr != STDOUT_FILENO) close(wr);`. Here fds 0/1/2 are open, so `pipe()` returns 3 and 4 and the guard is unnecessary — but only by accident of the environment.

**5. Inside `right`.** Symmetric: `dup2(3, 0)` points stdin at ofd_read, `close(3)` drops the spare tag. Then `close(4)` — **this is the one everybody forgets.** `right` inherited a write end it will never use. If it kept it, the write end would have a permanent refcount contribution from a process that is now `wc`, blocked in `read()`. `wc` would be waiting for EOF on a pipe it is itself keeping open. Deadlock, no error message, forever. This exact bug is why `tail -f` and hand-rolled pipelines hang.

**6. In the parent.** Both `close(rd)` and `close(wr)`. After this: **read-end refcount 1** (`right`'s fd 0), **write-end refcount 1** (`left`'s fd 1). That is the correct steady state — exactly one writer, exactly one reader.

**7. Running.** `ls` writes into the ring buffer. If it fills 64 KiB, `write()` blocks until `wc` drains it — that is flow control, free, with no code. `wc` reads until `read()` returns 0.

**8. Teardown.** `ls` exits → kernel closes its fd 1 → write-end refcount 0 → the pipe signals EOF → `wc`'s `read()` returns 0 → `wc` prints the count and exits. The parent's `wait()` loop reaps both and returns `wc`'s status.

Now break it deliberately: comment out the parent's `close(wr)` and re-run. It hangs — write-end refcount never reaches 0, so `wc` never sees EOF. Confirm rather than believe: `ls -l /proc/<wc-pid>/fd` (blocked in `read`), and `ls -l /proc/<parent-pid>/fd` still showing `4 -> pipe:[…]`. That inode number is how you prove who is holding the door open.

---

## Pitfalls

**1. The parent (or a sibling) keeps a write end open; the reader hangs forever.**
**Symptom:** Pipeline produces all its output and then just… sits there. No CPU, no error. `wc`/`cat`/`tail` never returns.
**What happens:** EOF is refcount-driven, not "the writer I care about exited." Any process holding *a copy* of the write end — the parent, a forgotten sibling, an unrelated child that inherited it — keeps the count above zero. `read()` correctly blocks.
**Fix:** Close every end in every process that will not use it, immediately after `fork()`. To find the culprit: `readlink /proc/<blocked-pid>/fd/0` gives you `pipe:[123456]`, then `ls -l /proc/*/fd 2>/dev/null | grep 123456` names every process holding it.

---

**2. stdio buffering swallows the logs right before a crash.**
**Symptom:** Works in the terminal. Under `docker logs`, or `| tee`, or in CI, the final and most important log lines are gone. The crash is invisible.
**What happens:** glibc switches stdout from line-buffered to fully-buffered (~4 KiB) when it is not a tty. On `SIGKILL`/OOM/`docker kill` there is no flush — the bytes were in userspace heap and died with the process.
**Fix:** `stdbuf -oL -eL`, `python -u` / `PYTHONUNBUFFERED=1`, `setvbuf(stdout, NULL, _IOLBF, 0)`, .NET `AutoFlush = true`. Better: log to **stderr**, which is unbuffered by specification. Note `stdbuf` cannot help a statically-linked binary, a Go program (Go does not use glibc stdio), or anything that calls `setvbuf` on itself.

---

**3. `2>&1` on the wrong side of the redirection.**
**Symptom:** `cmd 2>&1 > out.log` and stderr still spams your terminal / is absent from the log. You "already redirected it."
**What happens:** `2>&1` copies the *current* pointer from slot 1 into slot 2. At that moment slot 1 is still the terminal. Redirecting slot 1 afterwards does not retroactively move slot 2.
**Fix:** `cmd > out.log 2>&1` (order matters), or `cmd &> out.log` in bash/zsh. Rule: the `2>&1` goes **last**.

---

**4. fd leak → `EMFILE: too many open files`.**
**Symptom:** Node/daemon runs fine for hours, then every new connection fails with `EMFILE`; the accept loop may spin at 100% CPU.
**What happens:** Every socket/file/pipe-end/epoll-fd/watch is a row in the fd table, bounded by `RLIMIT_NOFILE`. An unclosed stream on an error path leaks one per request. It is monotonic, so it always ends the same way.
**Fix:** `ls -l /proc/<pid>/fd | wc -l` twice, a minute apart — if it climbs, you leak. `lsof -p <pid>` tells you *what* leaks. Raise the ceiling (`docker run --ulimit nofile=65535:65535`, systemd `LimitNOFILE=`) **and** fix the leak — the limit only changes the hour of death. Verify with `/proc/<pid>/limits`, not `ulimit -n`, which reports your shell, not the daemon.

---

**5. SIGPIPE kills a process you did not expect to die.**
**Symptom:** A worker silently vanishes with exit status 141 (128 + 13). No log line, no stack trace.
**What happens:** It wrote to a pipe or socket whose peer is gone. Default `SIGPIPE` disposition is terminate. For `find | head` this is correct and desirable. For your daemon writing to a disconnected client, it is a wrongful death.
**Fix:** In servers, ignore it (`signal(SIGPIPE, SIG_IGN)` — Node, Go, and .NET already do) and then **actually check `write()`'s return for `EPIPE`**, because once ignored the write fails silently and a naive retry loop spins forever. In CLI filters, leave the default alone — killing on SIGPIPE is what makes `| head` fast.

---

**6. `lseek(END) + write()` instead of `O_APPEND` on a shared log.**
**Symptom:** Concurrent writers produce interleaved, truncated, or overwritten log records. Rare locally, constant under load.
**What happens:** Seek and write are two syscalls. Another process can append between them, so your write lands at a stale offset and clobbers their record. `O_APPEND` makes the pair atomic *inside* the kernel.
**Fix:** Open with `O_APPEND` (`>>` in shell) and never seek. Keep individual writes ≤ `PIPE_BUF`/small for pipes. Caveat: this is a local-fs guarantee — on NFS, `open(2)` warns `O_APPEND` "may lead to corrupted files… if more than one process appends data at once." Use a real log aggregator across a network fs.

---

**7. Two `open()`s where you thought you had one fd.**
**Symptom:** Two processes both write to `app.log`; the file's final size is roughly one writer's worth and half the records are gone.
**What happens:** Two `open()`s = two ofds = two independent offsets over one inode. Each writer thinks it is at byte 0 and marches forward over the other. Contrast a *shared* (inherited/dup'd) fd: one ofd, one offset, no overlap.
**Fix:** Share one fd via inheritance, or use `O_APPEND`, or use `pwrite()` with explicit offsets you own. Confirm which world you are in: `ls -l /proc/*/fd` — the same `pipe:[N]`/inode reached from different ofds is the tell.

---

**8. Setting `FD_CLOEXEC` with a second `fcntl()` after `open()`.**
**Symptom:** In a threaded server, a spawned child occasionally holds an fd it should never see. Reproduces once a week, never under a debugger.
**What happens:** `open()` then `fcntl(F_SETFD, FD_CLOEXEC)` is two steps. Another thread's `fork()`+`exec()` in that window inherits the not-yet-marked fd. No lock closes the gap.
**Fix:** Set it at creation, atomically: `open(..., O_CLOEXEC)`, `pipe2(fds, O_CLOEXEC)`, `accept4(..., SOCK_CLOEXEC)`, `dup3(o, n, O_CLOEXEC)`. Belt and braces before `exec`: `close_range(3, ~0U, 0)` (Linux 5.9+). And remember `dup2()` never copies CLOEXEC — the new fd is always inheritable.

---

## Coming from Windows

**HANDLEs are not fds, and the difference is not cosmetic.** A Win32 `HANDLE` is an opaque pointer-sized value into a per-process handle table — so far, the same shape. But handles are kernel objects with reference counts and security descriptors, they are not guaranteed to be small integers, and there is **no "lowest free handle" rule**. The `close(1); open(...)` trick has no analogue and the idea does not translate.

**Inheritance is opt-in on Windows and opt-out on Unix — the defaults are inverted.** Win32 requires `bInheritHandle = TRUE` in `SECURITY_ATTRIBUTES` *and* `bInheritHandles = TRUE` in `CreateProcess`, and the child only gets the specific handles you named in `STARTUPINFO`/`PROC_THREAD_ATTRIBUTE_HANDLE_LIST`. Unix gives the child **everything** unless you marked `O_CLOEXEC`. If you learned process spawning on Windows, your instinct is "the child gets nothing unless I pass it," and that instinct is exactly wrong in a container. It is why fd-leak bugs blindside Windows-native developers.

**There is no `dup2`.** `DuplicateHandle()` duplicates into a target process's table but **you do not choose the slot** — no "make this land on handle #1." Redirection is done declaratively instead: set `STARTUPINFO.hStdInput/hStdOutput/hStdError` before `CreateProcess`. So Windows has no `2>&1` ordering gotcha, because there is no positional slot-aliasing to order. The MSVCRT layer fakes fds (`_open_osfhandle`, `_dup2`) on top of handles, which is why `_dup2` exists in C runtime code and behaves *almost* like the real thing — until you need it to survive `CreateProcess`, and it does not.

**Text mode is a real and separate translation layer.** MSVCRT opens in `_O_TEXT` by default: on write, `\n` becomes `\r\n`; on read, the reverse. Unix has no such layer — `\n` is one byte on the wire and in the file, always. This is the source of the `^M` in your container logs and of binary corruption when you forget `_O_BINARY` / `"rb"`. Git's `core.autocrlf` is papering over the same seam at a different layer. Inside a Linux container, the translation does not exist — so a CRLF in a file there is *data*, and `#!/bin/sh\r` is a shebang for an interpreter named `sh\r`, which is why "works on my machine, exec format error in Docker" is such a well-worn bug.

**Anonymous pipes on Windows are a weaker animal.** `CreatePipe()` gives you a byte stream with **no non-blocking mode and no overlapped/async I/O** — you cannot select on it. Windows *named* pipes (`\\.\pipe\name`) are the real primitive: they support message mode (record-preserving, unlike a Unix FIFO's pure byte stream), overlapped I/O, impersonation, and network reach. So "named pipe" means something substantially different on each platform, and a Unix FIFO is *not* the same thing as a Windows named pipe. Node's `net` module papers over this: `net.Socket` on an IPC path is a Unix domain socket on Linux and a Windows named pipe on Windows.

**PowerShell pipes objects; `sh` pipes bytes — and this is load-bearing, not stylistic.** `Get-ChildItem | Where-Object Length -gt 100` passes live .NET objects with typed properties in-process. `ls | grep` passes a **byte stream through a kernel ring buffer between two separate processes**. Consequences that bite: (a) `sh` pipeline stages run *concurrently*, with backpressure when the 64 KiB buffer fills — PowerShell's model is a streaming enumeration, not two scheduled processes; (b) text tools must *re-parse* structure the producer already had (which is the entire reason `awk`/`cut`/`jq` exist, and why `ls | grep` breaks on filenames with spaces or newlines); (c) SIGPIPE/EPIPE has no PowerShell analogue, because there is no fd whose refcount can drop. When you write a `sh` pipeline expecting object semantics, you get subtly wrong answers rather than errors — which is worse. Use `jq` and `find -print0 | xargs -0` to reintroduce the structure the byte pipe threw away.

---

## Terms used

- **File descriptor (fd)** — a small non-negative integer indexing a row in the per-process fd table. Process-local, meaningless elsewhere.
- **fd table** — per-process array mapping fd → (pointer to open file description, `FD_CLOEXEC` flag). Copied by `fork()`, preserved across `exec()`.
- **Open file description (ofd)** — the system-wide, refcounted middle layer created by one `open()`/`pipe()`/`socket()`. **Holds the file offset and the status flags** (`O_APPEND`, `O_NONBLOCK`). Shared by `dup2` and `fork`; *not* shared by two independent `open()`s.
- **Inode** — the on-disk (or in-memory) object itself: type, size, permissions, timestamps, block map. Many ofds can point at one inode.
- **`dup2(old, new)`** — atomically close `new` if open, then make `new` point at `old`'s ofd. The mechanism behind all shell redirection. Never copies `FD_CLOEXEC`.
- **`O_APPEND`** — ofd flag making each `write()` an atomic seek-to-end-then-write. Local filesystems only; unreliable on NFS.
- **`O_CLOEXEC` / `FD_CLOEXEC`** — mark an fd to be closed automatically on `exec()`. `O_CLOEXEC` sets it atomically at creation; `FD_CLOEXEC` via `fcntl(F_SETFD)` is racy in threaded programs. Lives on the fd row, not the ofd.
- **`PIPE_BUF`** — 4096 on Linux (POSIX minimum 512). Pipe writes at or below this size are guaranteed not to interleave with other writers'.
- **Pipe capacity** — the ring buffer size, 64 KiB by default since Linux 2.6.11; per-pipe via `F_SETPIPE_SZ`, ceilinged by `/proc/sys/fs/pipe-max-size` (default 1 MiB).
- **FIFO (named pipe)** — a pipe with a filesystem name (`mkfifo`). `open()` blocks until the other end opens unless `O_NONBLOCK`.
- **SIGPIPE / EPIPE** — signal (default: kill) / errno raised when writing to a pipe or socket with no reader. The mechanism that makes `| head` terminate the producer.
- **Line-buffered vs fully-buffered** — glibc stdio flushes on `\n` when stdout is a tty, but only when a ~4 KiB buffer fills when stdout is a pipe or file. The reason piped logs vanish on a hard kill.
- **`RLIMIT_NOFILE` / `EMFILE`** — the per-process cap on fd table rows, and the errno you get on exceeding it. Inspect via `/proc/<pid>/limits`.
- **`SO_REUSEADDR` vs `SO_REUSEPORT`** — bind past lingering `TIME_WAIT` connections vs. genuinely share one port across live sockets (Linux 3.9+).
- **`close_range(2)`** — Linux 5.9+ syscall to close or CLOEXEC-mark a whole fd range at once, replacing the close-everything-above-2 loop before `exec`.

---

## Going deeper

### Immediately relevant
- Run the artifact, then break it on purpose: remove the parent's `close(wr)` and watch it hang; remove `right`'s `close(wr)` and watch it hang differently. Diagnose each *only* from `/proc/<pid>/fd`, no source code. That is the debugging loop you will use in production.
- Instrument the real thing: `strace -f -e trace=openat,pipe2,dup2,close,write -o trace.log sh -c 'ls | wc -l'`. Read the `dup2` calls the shell emits. Then do `sh -c 'ls > f 2>&1'` and `sh -c 'ls 2>&1 > f'` and diff the traces. The gotcha becomes mechanical.
- Reproduce the buffering bug in your own stack: a script that prints a line then `kill -9`s itself, run once bare and once `| cat`. Then fix it three ways (`stdbuf`, `setvbuf`, stderr).

### Variations worth building
- Extend `handpipe.c` to an N-stage pipeline (`a | b | c`) driven by an array. The fd bookkeeping stops being memorizable and you are forced to hold the invariant instead — that is the point.
- Implement `cmd > f 2>&1` and `cmd 2>&1 > f` in your own C launcher and confirm both behaviors from first principles.
- Add `pipe2(fds, O_CLOEXEC)` plus a third child that execs `sleep 100`, and prove the pipeline no longer hangs because of the bystander.
- Write a FIFO-based one-shot: `mkfifo`, one writer, one reader, and observe the `open()` rendezvous block. Then add `O_NONBLOCK` and observe `ENXIO`.

### Further reading
- [pipe(7) — Linux manual page](https://www.man7.org/linux/man-pages/man7/pipe.7.html) — authoritative on capacity, `PIPE_BUF` atomicity, and the exact `O_NONBLOCK` matrix; the numbers here are versioned, so read your kernel's copy.
- [open(2) — Linux manual page](https://man7.org/linux/man-pages/man2/open.2.html) — the O_CLOEXEC rationale spells out the fork/exec race in a threaded program better than any blog, plus the NFS `O_APPEND` corruption warning.
- [dup(2) / dup2 / dup3 — Linux manual page](https://man7.org/linux/man-pages/man2/dup.2.html) — short, and the "does not copy FD_CLOEXEC" clause is the one people miss.
- [fifo(7) — Linux manual page](https://man7.org/linux/man-pages/man7/fifo.7.html) — the blocking-open rendezvous semantics that deadlock CI scripts.
- [The GNU C Library: Buffering Concepts](https://www.gnu.org/software/libc/manual/html_node/Buffering-Concepts.html) — glibc's own statement of the tty-vs-pipe buffering rule, i.e. the actual cause of your missing Docker logs.
- [close_range(2) — Linux manual page](https://man7.org/linux/man-pages/man2/close_range.2.html) — the modern replacement for the pre-exec close loop; note the 5.9/5.11 version gates.
- [The Linux Programming Interface, Ch. 5 & 44 (Kerrisk)](https://man7.org/tlpi/) — Chapter 5 has the canonical three-table diagram; Chapter 44 is pipes end to end. If you read one book on this, it is this one.

### Bridge to L04

This lesson stopped at the third table and pointed at it: the **inode**. Every question we deferred lives there. What *is* that object — and why does the ofd point at it instead of at a filename? Why can you delete a file that a process still has open, and where do the bytes go until it closes (the trick every log-rotation bug is made of)? Why is a "hard link" not a copy but a second name for one inode, while a symlink is a completely different animal? Why do permissions get checked at `open()` and never again on `read()` — so an fd is a *capability* you can hand to a child that could never have opened the file itself? And why does `mv` across filesystems cost a full copy while `mv` within one is nearly free?

**L04: the filesystem — inodes, links, permissions, mounts.** It is the layer your container image is actually made of: overlayfs, bind mounts, and the reason a `COPY` in a Dockerfile invalidates more than you think.
