# File Descriptors and Their Limits

> The kernel hands out a fixed number of tickets per process — files, sockets, pipes, and timers all draw from the same pool, and running out doesn't crash you, it starves you one denied `open()` at a time.

**Tier:** Rung 4 — The Descriptor Accountant
**Lesson handle:** *Everything is a file descriptor, and the box only prints so many tickets — leaks don't crash you today, they bankrupt you Thursday.*

---

## Intuition

Picture a hotel coat-check counter. Every time you hand something over — a coat, an umbrella, a suitcase — the attendant gives you a numbered ticket and hangs your item on a numbered hook. Doesn't matter what it *is*: coat, umbrella, briefcase, they all get the same kind of ticket, filed on the same wall of hooks. The attendant only has so many hooks. Once they're full, the next person in line gets turned away at the counter, even if the thing they're carrying is tiny.

That's a file descriptor table. Every process gets a numbered array of "tickets" (small integers: 0, 1, 2, 3...) and every open *thing* the process is using — a regular file, a TCP socket, a pipe between two processes, a `timerfd`, an `eventfd`, a directory it's watching with `inotify` — occupies one slot in that array. The kernel doesn't care what's behind the ticket. `read()` and `write()` and `close()` all take the same kind of integer and dispatch to wildly different kernel subsystems depending on what's actually hanging on that hook. This is the load-bearing idea of the whole rung: **"file descriptor" is a much bigger category than "file."** fd 3 might be `/etc/nginx/nginx.conf`. fd 4 might be a socket to a client in Ohio. fd 5 might be a pipe feeding a log line to a child process. They're all just integers in the same table, and the table has a printed limit on its cover.

And here's the part that makes this rung specifically dangerous in production: the coat-check counter doesn't fall over when it's full. It just starts refusing new coats. Your service doesn't crash when it leaks file descriptors — it keeps serving the requests it can already handle, and it quietly refuses every *new* thing that needs a descriptor: new client connections, new files it tries to open, new outbound calls to a database. From the outside this looks like the service "getting flaky," not "the service is broken" — which is exactly why fd exhaustion is a favorite 3am mystery. Nobody restarted anything, nothing paged loudly, and yet new connections are failing while old ones work fine. That's the signature of an emptying pool of hooks, not a dead attendant.

The other half of the intuition: the hook-count isn't one number, it's *two*, and they mean different things. There's a **soft limit** — the number currently enforced, which the process (or an admin) can raise on its own up to a ceiling — and a **hard limit** — the ceiling itself, which only a privileged process can raise. Think of it as: the soft limit is how many hooks are currently unlocked for use, and the hard limit is how many hooks exist on the wall at all. A process bumping its own soft limit up to the hard limit at startup is completely normal and expected; a process trying to open more fds than its hard limit allows gets told no, permanently, until someone with more privilege changes the wall itself.

## What's actually happening

### The fd table, concretely

Every process has a small table (visible to you as `/proc/<pid>/fd/`) where each entry is a *file descriptor* — an integer — and each integer maps to an *open file description* in the kernel, which in turn points at whatever's actually open: an inode on disk, a socket's protocol state, a pipe's ring buffer, a timer's countdown. Three fds exist by convention in almost every process before it opens anything at all:

```
$ ls -l /proc/4821/fd
total 0
lrwx------ 1 www-data www-data 64 Aug  7 09:14 0 -> /dev/null
lrwx------ 1 www-data www-data 64 Aug  7 09:14 1 -> /var/log/nginx/access.log
lrwx------ 1 www-data www-data 64 Aug  7 09:14 2 -> /var/log/nginx/error.log
lrwx------ 1 www-data www-data 64 Aug  7 09:14 3 -> socket:[891234]
lrwx------ 1 www-data www-data 64 Aug  7 09:14 4 -> socket:[891240]
lrwx------ 1 www-data www-data 64 Aug  7 09:14 5 -> /etc/nginx/nginx.conf
lrwx------ 1 www-data www-data 64 Aug  7 09:14 6 -> pipe:[891301]
```

fd 0/1/2 are stdin/stdout/stderr (redirected to `/dev/null` and log files here — completely ordinary for a daemon). fd 3 and 4 are sockets — you can tell because the symlink target is `socket:[<inode>]` rather than a path; use `ss` to find out *which* connection that inode corresponds to (Rung 9's tool belt covers this pairing). fd 5 is a real file on disk. fd 6 is a pipe — probably feeding logs to a child process or a log-rotation helper. Every one of these is a "file descriptor" in the kernel's eyes, and every one of them counts against the same limit. This is the single fact that trips people up the first time: a process that "only has 50 files open" can still hit `EMFILE` if it also has 950 sockets open, because the counter doesn't distinguish.

### Soft limit, hard limit, EMFILE

`RLIMIT_NOFILE` is the kernel's resource-limit knob for "how many fds can this process have open at once." It comes in the pair described above:

- **Soft limit** — the limit actually enforced right now. A process can raise its own soft limit up to the hard limit without any special privilege (this is what well-behaved daemons do at startup — bump the soft limit to match the hard limit so they aren't needlessly constrained).
- **Hard limit** — the ceiling. Raising the hard limit itself requires privilege (`CAP_SYS_RESOURCE` or root), which is why it's set by an administrator or a service manager, not by application code.

When a process tries to open one more fd than its current soft limit allows, the call fails and `errno` is set to `EMFILE` — "too many open files." This is worth memorizing on sight because the name is misleading: it has nothing to do with disk space, disk being full, or actual files in the conventional sense. It means "this process's fd table is full," full stop, and the fix is either "raise the limit" or "stop leaking," never "free up disk space."

There's a sibling error, `ENFILE`, which is the *system-wide* open-file table being exhausted rather than one process's table — much rarer on a modern box with sane defaults, but worth knowing the name exists so you don't confuse the two when reading a log.

### Where the limit is actually set — and why it stacks

This is the part that turns "raise the limit" from a one-line fix into a real debugging exercise, because the limit isn't set in one place. It's set at every layer between the kernel and your application, and **the lowest number in the stack wins** — raising a limit at one layer does nothing if a layer below it is still clamping you tighter.

```mermaid
flowchart TD
    A["Kernel hard ceiling<br/>fs.nr_open (sysctl)"] --> B["systemd service unit<br/>LimitNOFILE="]
    B --> C["Container runtime<br/>ulimits in container config"]
    C --> D["Login shell / process<br/>ulimit -n"]
    D --> E["Your running process<br/>RLIMIT_NOFILE actually enforced"]
```

*Each layer can only tighten what the layer above it allowed — the effective limit at E is the minimum of every value above it, not the maximum.*

Walking that in order:

1. **The kernel-wide ceiling** — `fs.nr_open`, a sysctl, caps the absolute maximum any process on the box can ever request, no matter what any other layer says. You will rarely need to touch this; it's usually generous by default.
2. **The service manager** — on a systemd box, the unit file's `LimitNOFILE=` directive sets the hard (and optionally soft) limit for every process that unit spawns. This is the layer most production incidents actually live in, because it's easy to set once at deploy time and forget, and it's *not* the same number a developer's local shell has.
3. **The container runtime** — if the process is in a container, the runtime can impose its own ulimits on the container independent of what the systemd unit on the host says, and independent of the host's own defaults. A container that looks like it should have 65536 fds available can still be silently capped lower by its runtime config.
4. **The interactive shell** — `ulimit -n` in a shell only affects that shell and whatever it execs, and it resets to the distro/PAM default in a fresh session. This is the number a developer sees when they type `ulimit -n` at a terminal and the number that is almost never the number their production daemon is actually running under, because the daemon wasn't started from that shell.

The trap this produces, over and over: someone raises `LimitNOFILE` in the systemd unit, redeploys, and the process *still* hits `EMFILE` — because the container runtime underneath is still enforcing its own lower ceiling, or a stale PAM `limits.conf` is clamping the login session that launched a supervisor process which then spawned the real daemon. The fix is never "raise the limit" in the abstract; it's "find which layer is actually the binding constraint," and the only way to know that for certain is to ask the *running process itself*, not any config file describing what it's supposed to have.

### Asking the process, not the config

Every layer above is a claim about what the limit *should* be. Only one file tells you what it *actually is* for a specific running process, right now:

```
$ cat /proc/4821/limits | grep -i "open files"
Max open files            1024                 4096                 files
```

Read left to right: soft limit 1024, hard limit 4096. That process can open up to 1024 fds before hitting `EMFILE` on this run, and it (or something with the right privilege) could raise that soft limit up to 4096 without a restart, but not past 4096 without a privileged intervention and possibly a restart. This is the number that governs the process *right now* — not what `ulimit -n` reports in a fresh terminal, not what the systemd unit file claims, not what the container image's Dockerfile comments say it should be. If those three sources of "should be" disagree with `/proc/<pid>/limits`, the file wins, because it's reading the kernel's actual bookkeeping for that PID, not a description of intent.

### Counting what's actually open

The fastest fd-leak check that exists is counting entries in `/proc/<pid>/fd/`:

```
$ ls /proc/4821/fd | wc -l
987
```

987 open fds against a soft limit of 1024 is not "fine" — it's a process fifteen tickets away from refusing new work, and if that number climbs by a few dozen every time you sample it a few seconds apart, you've confirmed a leak in progress without needing any other tool:

```
$ ls /proc/4821/fd | wc -l
987
$ sleep 5 && ls /proc/4821/fd | wc -l
1002
```

Fifteen new fds in five seconds, on a process that isn't obviously handling fifteen new long-lived connections, is the fd-leak equivalent of watching the RSS-climbing-every-refresh signature in `top` — a trend across two reads, not a single alarming number.

Counting tells you *how many*. It doesn't tell you *what kind* — is this fifteen new client sockets that should have closed, fifteen log files reopened in a retry loop, fifteen leaked pipes from a subprocess spawner? For that you read the actual symlink targets, which is where `lsof` earns its keep.

### `lsof` for leak hunts

`lsof` ("list open files") is the ledger view of the same information `/proc/<pid>/fd/` gives you, but formatted for reading and searchable across the whole system rather than one process at a time:

```
$ lsof -p 4821 | head -8
COMMAND  PID     USER   FD   TYPE   DEVICE SIZE/OFF   NODE NAME
nginx    4821 www-data  cwd    DIR    259,1     4096 131074 /var/www
nginx    4821 www-data    0r   CHR      1,3      0t0      6 /dev/null
nginx    4821 www-data    1w   REG    259,1     8192 262145 /var/log/nginx/access.log
nginx    4821 www-data    2w   REG    259,1     512  262146 /var/log/nginx/error.log
nginx    4821 www-data    5u   REG    259,1     4096 131200 /etc/nginx/nginx.conf
nginx    4821 www-data    6r  FIFO      0,9      0t0 891301 pipe:[891301]
nginx    4821 www-data   10u  IPv4  891234      0t0    TCP 10.0.0.5:443->203.0.113.9:52310 (ESTABLISHED)
```

The signature leak-hunt move: run this against a process whose fd count is climbing and look for the same target repeated many times — dozens or hundreds of lines pointing at the same remote address, or the same log file path opened over and over instead of being reused. That repetition *is* the leak, named. A connection pool that opens a new socket per request and never returns it to the pool looks exactly like this: one line per leaked connection, all pointing at the same downstream service, accumulating without bound.

`lsof`'s other signature job, adjacent to leak hunting but worth knowing by name: the "disk is full but `du` shows nothing" mystery. A process holding an fd open to a file that's since been deleted keeps that file's disk blocks allocated until the fd closes — the space is gone, but no directory entry exists for `du` to walk and count. `lsof` is the tool that shows a file as `(deleted)` while still open, which is the only way to see the ghost and know which process to restart to reclaim the space.

### Why this is a slow death, not a crash

The reason this rung earns the phrase "leaks don't crash you today, they bankrupt you Thursday": a leaked fd is cheap. One extra socket sitting in `CLOSE-WAIT` costs a few hundred bytes of kernel memory and one integer slot in a table with a thousand-plus slots. Losing one slot changes nothing observable. The failure only becomes visible once the *accumulated* leak crosses the soft limit — and because most leaks accumulate slowly (one per request that hits a rare code path, one per retry-without-cleanup, one per connection-pool miss), the crossing point can be days away from when the leak was introduced. The deploy that shipped the bug is long forgotten by the time the on-call engineer sees the first `EMFILE` in the logs. That gap is the whole reason this is a staff-level skill rather than a beginner one: recognizing the shape of a slow accumulation from a handful of samples, and tracing it back to a code path that stopped closing something, days after the code that caused it shipped.

```mermaid
sequenceDiagram
    participant App as Application
    participant Table as fd table<br/>(soft limit 1024)
    participant Kernel as Kernel

    App->>Kernel: open connection (leak path, no close)
    Kernel->>Table: consume one slot
    Note over Table: 400 used, 624 free<br/>service looks completely healthy
    App->>Kernel: open connection (leak path, no close)
    Kernel->>Table: consume one slot
    Note over Table: days pass, same leak<br/>repeats on every request
    App->>Kernel: open connection (leak path, no close)
    Kernel->>Table: consume one slot
    Note over Table: 1024 used, 0 free
    App->>Kernel: open new connection
    Kernel-->>App: EMFILE
    Note over App: new work refused<br/>existing connections keep working
```

*The failure is invisible for almost the entire lifetime of the leak, then arrives all at once — and even then it only blocks new work, which is why it reads as "flaky" instead of "down."*

## The workflow (copy this)

When a service is refusing new connections, throwing `EMFILE` in logs, or you simply suspect a leak before it bites:

1. **Confirm the symptom, not the theory.** Grep logs for `EMFILE`, `Too many open files`, or a spike in failed `open()`/`accept()`/`connect()` calls. This tells you fd exhaustion is the actual mechanism, not a guess.
2. **Check the enforced limit for the live process.**
   ```
   cat /proc/<pid>/limits | grep -i "open files"
   ```
   Note both numbers. If soft is already near the hard ceiling, raising the soft limit further requires raising the hard ceiling too — which means going up a layer.
3. **Count current usage.**
   ```
   ls /proc/<pid>/fd | wc -l
   ```
   Compare against the soft limit from step 2. If it's within a few percent of the limit, you've found your ceiling; proceed to step 4 to find *why*.
4. **Sample the count twice, a few seconds apart, to distinguish steady-state from a leak.**
   ```
   ls /proc/<pid>/fd | wc -l; sleep 5; ls /proc/<pid>/fd | wc -l
   ```
   Flat between samples under similar load: this is steady-state usage, and the fix is raising the limit at the right layer (step 6). Climbing between samples: this is an active leak, and the fix is in the application code (step 5), and raising the limit only buys time, not a cure.
5. **If it's a leak, name what's leaking.**
   ```
   lsof -p <pid>
   ```
   Look for many entries pointing at the same target — same remote address, same file path, same pipe pattern. That repetition names the code path (a connection pool that doesn't return connections, a retry loop that reopens instead of reusing, a subprocess spawner that never closes its end of a pipe).
6. **If it's legitimate steady-state usage exceeding the limit, find the binding layer and raise it there — not everywhere.**
   Walk the stack from the bottom: is this process under systemd (`LimitNOFILE=` in the unit), in a container (runtime ulimit config), or launched from a shell (`ulimit -n`, PAM `limits.conf`)? Raise the limit at the layer that's actually clamping it, and confirm the change took effect by re-reading `/proc/<pid>/limits` after a restart — never trust the config file's claim without that final read.
7. **Verify.** After a fix (code fix for a leak, limit raise for legitimate usage), repeat step 4's two-sample check under real load. Flat counts, no more `EMFILE` in logs, is your confirmation — not the absence of complaints, which can just mean nobody's hit the ceiling yet again.

## Produce the artifact

Take a real process on a Linux box you have access to (a dev VM, a container, anything long-running — a web server, a database, even your own shell) and produce, in order:

1. Its enforced soft/hard `RLIMIT_NOFILE`, read from `/proc/<pid>/limits`, not from `ulimit -n` in a fresh shell.
2. A current fd count via `ls /proc/<pid>/fd | wc -l`.
3. Two samples of that count five seconds apart, to state — with evidence, not assumption — whether that process is at steady state or actively leaking right now.
4. If `lsof` is available, the categorized breakdown of what's actually open: how many regular files, how many sockets, how many pipes, and for any repeated target, what it is.

Write the four numbers/observations down with the exact commands that produced them. The artifact is the transcript, not a summary — if you can't produce real output from a real box, the exercise hasn't been done yet.

## Pitfalls

- **Treating `EMFILE` as a disk-space problem.** The name "too many open files" sounds like storage. It is never storage. It is always the fd table. Checking `df -h` in response to `EMFILE` wastes the first five minutes of every incident where someone hasn't internalized this rung.
- **Raising the limit in the wrong layer and declaring victory.** Bumping `LimitNOFILE=` in a systemd unit does nothing if the container runtime underneath is still enforcing a lower ceiling. The fix must target the layer that's actually the minimum in the stack, confirmed by re-reading `/proc/<pid>/limits` after the change — not assumed from the config that was edited.
- **Trusting `ulimit -n` in an interactive shell as the production number.** It's the limit for that shell and its children, reset to a distro default on every fresh login, and very often *not* the number the actual daemon process inherited, especially if that daemon was started by systemd or a container entrypoint rather than from that shell.
- **Confusing steady-state usage with a leak.** A process that legitimately holds 900 fds because it's serving 900 concurrent long-lived connections is not leaking — raising its limit is the correct and complete fix. A process climbing toward that number over hours with load unchanged is leaking — raising its limit only delays the same crash. The two-sample trend check in the workflow is what tells them apart; a single snapshot cannot.
- **Forgetting that sockets, pipes, and timers count the same as files.** Someone auditing "open files" by grepping `lsof` output for regular files (`TYPE REG`) and concluding there's no leak, while the same process is bleeding sockets, has looked at a fraction of the table and missed the actual leak entirely.
- **Chasing a leak with `lsof` alone, without the two-sample count first.** `lsof` is a snapshot; a leak that opens and closes rapidly, cycling through many short-lived fds, may not show an alarming picture in one pass even while the *rate* of churn is the real problem (exhausting some other resource, like ephemeral ports, faster than fds themselves). Confirm the trend with cheap repeated counts before reaching for the heavier tool.
- **Assuming the hard limit is infinite because it's "just a config."** Hard limits require privilege to raise for a reason, and a process running as an unprivileged user genuinely cannot get past its hard ceiling no matter how the code is written — the fix has to happen at deploy/ops time, not in application logic.

## Terms used

- **File descriptor (fd)** — a small non-negative integer, private to a process, that the kernel uses as a handle to an open file, socket, pipe, or similar resource. Everything a process has open, of any kind, is represented as one of these.
- **Open file description** — the kernel-side object an fd points to; tracks things like the current file offset and access mode. Multiple fds (in the same or different processes) can point at the same open file description, e.g. after `fork()`.
- **RLIMIT_NOFILE** — the specific resource limit governing how many fds a process may have open simultaneously.
- **Soft limit** — the currently enforced ceiling on open fds; a process can raise it (without special privilege) up to the hard limit.
- **Hard limit** — the absolute ceiling on the soft limit; raising the hard limit itself requires privilege.
- **EMFILE** — the `errno` returned when a process tries to exceed its own soft `RLIMIT_NOFILE`. "Too many open files," scoped to this process.
- **ENFILE** — the sibling `errno` for the rarer case of the *system-wide* open-file table being exhausted, rather than one process's limit.
- **`ulimit -n`** — the shell built-in for reading/setting the fd limit for the current shell and its child processes; not authoritative for a process started by another supervisor (systemd, a container entrypoint).
- **`LimitNOFILE=`** — the systemd unit-file directive that sets the fd limit for processes launched by that unit, independent of any interactive shell's `ulimit`.
- **`/proc/<pid>/fd/`** — a directory of symlinks, one per open fd of that process, whose targets name what's actually open (a path, `socket:[inode]`, `pipe:[inode]`, etc.). Counting entries is the cheapest fd-leak check available.
- **`/proc/<pid>/limits`** — the file exposing the actually-enforced soft/hard limits for a running process, the ground truth over any config file's claim.
- **`lsof`** — "list open files," a userspace tool that formats and searches the same open-fd information across processes, including sockets, pipes, and deleted-but-still-open files.
- **Fd leak** — a bug where a process repeatedly acquires fds (opens files, sockets, pipes) without releasing them, causing fd usage to climb over time until it crosses the soft limit.

## Going deeper

The next rung, [L05 — epoll and the Event Loops](./L05-epoll-and-event-loops.md), depends directly on this one: an event-driven server holding ten thousand sockets open simultaneously is, from this rung's point of view, ten thousand entries in one process's fd table — which is exactly why raising `LimitNOFILE` is one of the first production tuning steps for any high-connection-count service, and why the fd-accounting instincts from this lesson are load-bearing for understanding what epoll is actually multiplexing over.

For the tool-belt view of `lsof` and `/proc/<pid>/fd/` alongside the rest of the 3am instrument panel — including where they sit relative to `ss`, `strace`, and the others in the escalation order — see [tools.md](../tools.md). For self-assessment against this rung's bar, see [rubric.md](../rubric.md#level-4--the-descriptor-accountant). The full ladder this lesson is one rung of lives in [concepts.md](../concepts.md).

For the underlying kernel data structures behind file descriptors — the per-process fd table, the system-wide open file table, and the inode layer beneath both — the theory side of this material lives in the [Operating Systems](../../operating-systems/_index.md) guide; this lesson deliberately stayed at the production-diagnosis level rather than the kernel-internals level.
