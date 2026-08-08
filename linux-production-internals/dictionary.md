# Linux Production Internals: Dictionary

> Every term this guide uses, defined plainly, alphabetical. If a word shows up in [concepts.md](./concepts.md), [tools.md](./tools.md), [debug.md](./debug.md), or a lesson and you weren't sure exactly what it meant, it's here.

Each entry gives the plain meaning first. Where a term is the main subject of a rung, the entry links to that lesson — that's where the full story, the transcripts, and the pitfalls live. This file is the fast lookup, not the substitute for reading the rung.

---

## A

**accept queue** — the actual queue of TCP connections that have finished the handshake but haven't yet been picked up by the application's `accept()` call. Its live depth is what `ss -tan` shows as `Recv-Q` on a `LISTEN` line; a queue climbing toward the configured backlog means the app isn't calling `accept()` fast enough. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**Active / Inactive** — the split `/proc/meminfo` (and `memory.stat` inside a cgroup) uses to age cache pages: `Active` pages the kernel currently believes are in real use, `Inactive` pages are aging candidates for reclaim first when memory gets tight. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**anon (anonymous memory)** — memory backed by nothing on disk — a process's own heap and stack — as opposed to file-backed (cache) memory. It shows up as the `anon` line in `memory.stat` and matters because it can't be reclaimed for free the way cache can; under pressure it either gets swapped or triggers an OOM kill. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**available** — the column in `free`'s output (and `MemAvailable` in `/proc/meminfo`) that estimates how much memory a new allocation could actually get right now without triggering swap, accounting for reclaimable cache. It is the honest number in `free`'s output — read it instead of `free` (the column). See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

---

## B

**backlog (listen backlog)** — the size limit, set as an argument to `listen()`, on how many completed-but-unaccepted TCP connections a listening socket will hold before the kernel starts refusing new ones. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**blocking I/O** — a syscall (a plain `read()`, for instance) that parks the calling thread until the operation completes, doing nothing else in the meantime. The reason thread-per-connection architectures don't scale — see [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**buff/cache** — the `free` column combining page cache (file data cached in RAM) and buffers (block-device metadata). Almost all of it is reclaimable on demand — it's the reason `free` (the column) looks low while `available` stays high. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**buffers** — the portion of `buff/cache` holding block-device metadata rather than file contents; small compared to page cache on most boxes.

---

## C

**C10K** — historical shorthand for the "ten thousand concurrent connections" wall that thread-per-connection servers hit in the late 1990s, because one OS thread per idle connection burns memory and scheduler overhead just to wait. The problem `epoll`-style multiplexing exists to solve. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**cgroup (control group)** — the kernel mechanism that meters and caps resource usage — CPU, memory, I/O, PIDs — for a group of processes. The "ration book" half of what makes a container a container (namespaces are the other half, the "locked door"). See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**cgroup OOM kill** — the scoped, per-cgroup version of the host-wide OOM killer: when a cgroup's processes exceed `memory.max` and reclaim can't free enough, the kernel SIGKILLs a process from inside that cgroup specifically. Always produces exit code 137. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**cgroups v2 / unified hierarchy** — the current cgroups model: one single tree of directories under `/sys/fs/cgroup`, with every active controller applying to whatever group a process belongs to in that one tree (as opposed to cgroups v1's separate tree per controller). See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**cgroupfs** — the pseudo-filesystem implementation of cgroups v2; every cgroup setting and reading is a real file under `/sys/fs/cgroup` you can `cat` and, with permission, write to directly.

**CFS (Completely Fair Scheduler)** — the default Linux task scheduler. At every decision point it runs whichever runnable task has the lowest accumulated `vruntime`, which over time gives every task an equal share of CPU, weighted by nice value. See [L03 — The Load Decoder](./lessons/L03-scheduler-and-load.md).

**CLOSE-WAIT** — a TCP socket state meaning the remote side closed the connection and your application hasn't closed its end yet. A pile of these is almost always an application bug (a leaked socket), not a network problem. See [tools.md](./tools.md).

**cmdline (`/proc/<pid>/cmdline`)** — the file holding the exact, NUL-separated argument list a process was launched with; pipe through `tr '\0' ' '` to read it, since raw arguments run together with no visible gap. See [L02 — The Source Reader](./lessons/L02-proc-as-an-api.md).

**container** — not a smaller virtual machine — a process (or process tree) confined by namespaces (isolation: it can't see the rest of the host) and cgroups (resource limiting: it can't exceed its ration of the host's real CPU/RAM/IO). See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**context switch** — the kernel swapping which task occupies a CPU core: saving one task's state, loading another's. **Voluntary** switches happen when a task yields itself (blocking on I/O or a lock); **involuntary** switches happen when the scheduler preempts a task that wanted to keep running. See [L03 — The Load Decoder](./lessons/L03-scheduler-and-load.md).

**controller (cgroup controller)** — a specific resource domain a cgroup can meter and cap: `cpu`, `memory`, `io`, and `pids` are the ones this guide covers. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**cpu.max** — the cgroup file holding the CPU quota as two numbers, `<quota-microseconds> <period-microseconds>` — e.g. `50000 100000` means half a core's worth of CPU time allowed per 100ms accounting window. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**cpu.pressure** — the per-cgroup PSI file for CPU, reporting `some`/`full` stall percentages the same way `memory.pressure` does. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**cpu.stat** — the cgroup file recording CPU accounting counters: `nr_periods` (accounting windows elapsed), `nr_throttled` (windows where quota ran out), and `throttled_usec` (cumulative time spent throttled). See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**cwd (`/proc/<pid>/cwd`)** — a symlink to a process's current working directory, readable straight from `/proc` without asking the process itself. See [L02 — The Source Reader](./lessons/L02-proc-as-an-api.md).

---

## D

**D state (uninterruptible sleep)** — a process blocked inside a kernel operation, almost always I/O, that the kernel will not interrupt to deliver *any* signal — not even SIGKILL — until the underlying operation resolves. Counts toward Linux load average even though it consumes zero CPU. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md) and [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

**daemon** — a long-running background process, typically detached from any controlling terminal, usually started at boot or on demand by a service manager.

**default disposition** — what happens to a signal if the receiving process has registered no handler for it: terminate, ignore, or stop, depending on the signal. For PID 1 specifically, the kernel relaxes this — an unhandled signal is treated as ignored rather than applying its normal default. See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

**dmesg / journal** — the interface(s) for reading the kernel's own log ring buffer (`dmesg`) or the systemd-managed system log (`journalctl`). Where OOM kills, cgroup OOM kills, and hardware errors get recorded with the kernel's own reasoning. See [debug.md](./debug.md).

**drain (in-flight work)** — the step in graceful shutdown where requests or jobs already accepted before shutdown began are allowed to finish normally, rather than being cut off. See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

---

## E

**edge-triggered (`EPOLLET`)** — an epoll notification mode where a readiness event fires exactly once, at the transition from not-ready to ready. The consumer must fully drain the fd (read until `EAGAIN`) on that one notification, or it silently misses further data with no follow-up alert. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**EMFILE** — the `errno` a process gets when it tries to open more file descriptors than its own soft `RLIMIT_NOFILE` allows. "Too many open files," scoped to that one process — never a disk-space problem despite the name. See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**ENFILE** — the rarer sibling of EMFILE: the *system-wide* open-file table is exhausted, not any one process's limit. See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**environ (`/proc/<pid>/environ`)** — the file exposing a process's environment variables as they were at launch, NUL-separated. Settles "what config did this process actually start with" without trusting a deploy script's claims. See [L02 — The Source Reader](./lessons/L02-proc-as-an-api.md).

**epoll** — the Linux readiness-notification API: register a set of file descriptors once, then repeatedly ask the kernel which of them are actually ready, getting back only the ready ones instead of scanning everything. What lets one thread hold thousands of connections. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**epoll_create1 / epoll_ctl / epoll_wait** — the three syscalls that make up epoll: create an epoll instance, register/modify/remove interest in a specific fd, and block until at least one registered fd is ready. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**event loop** — the pattern of repeatedly calling `epoll_wait` (directly or via a library like libuv) and running a callback for whatever comes back ready. Demystified, it's just "block on epoll_wait, iterate the ready list, run callbacks, repeat." See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**exec()** — the syscall family that replaces the calling process's program in place — same PID, new code and memory — used right after `fork()` to turn a cloned process into something different than its parent. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**exit 137** — the exit code `128 + 9`: "died from signal 9," i.e. SIGKILL. Seen from a host OOM kill, a cgroup OOM kill, or an operator's own `kill -9` — the code alone doesn't say which, but it always means an uncatchable kill, not an application crash. See [L06](./lessons/L06-memory-in-production.md) and [L08](./lessons/L08-cgroups-and-containers.md).

---

## F

**fd (file descriptor)** — a small non-negative integer, private to a process, that the kernel uses as a handle for anything open: a regular file, a socket, a pipe, a timer, an eventfd. The kernel doesn't distinguish between kinds when counting them against a limit. See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**fd table (file descriptor table)** — the per-process array mapping small integers to open file descriptions; every process has one, visible as `/proc/<pid>/fd/`. See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**flame graph** — a visualization of aggregated CPU-sampling data where width represents time-on-CPU (not call order) and height represents call-stack depth. Wide plateaus, regardless of depth, are where the CPU actually spends its time. See [tools.md](./tools.md) and the concepts ladder's Rung 10.

**fork()** — the syscall that duplicates the calling process into a new, independent child process with a new PID; returns twice — the child's PID in the parent, `0` in the child — which is how each side knows which one it is. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**free** — both the command (`free -h`) that reports memory usage, formatted from `/proc/meminfo`, and specifically its `free` column: RAM touched by nothing at all, not even cache — the number that panics people and is almost always the wrong one to act on. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

---

## G

**grace period** — the window between a supervisor sending SIGTERM and unconditionally sending SIGKILL if the process hasn't exited — `TimeoutStopSec` in systemd, `terminationGracePeriodSeconds` in Kubernetes. See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

**graceful shutdown sequence** — the four ordered steps a well-behaved process runs on SIGTERM: stop accepting new work, drain in-flight work, release resources, exit. See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

---

## H

**hard limit** — the absolute ceiling a resource limit's soft limit may be raised to; raising the hard limit itself requires elevated privilege (`CAP_SYS_RESOURCE` or root). See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**heisenbug** — a timing-dependent bug (a race, a tight loop) that changes behavior or disappears when observed with a tool that alters timing, like `strace`. Corner it with timing-neutral instruments (sampling, counters) instead. See [debug.md](./debug.md).

---

## I

**init shim** — a minimal PID 1 substitute (the class of tool `tini` represents) that forwards signals correctly to the real application and reaps its zombie children, restoring normal signal semantics inside a container where the app would otherwise run directly as PID 1. See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

**io.max** — the cgroup file capping per-device block I/O throughput and IOPS for a cgroup, keyed by device major:minor. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**iostat** — the tool reporting per-device I/O statistics: throughput, `await`, and utilization. Answers "is the disk busy, or actually saturated?" See [tools.md](./tools.md).

**iowait (`%wa`)** — the CPU-state bucket in `top`'s header meaning the CPU is idle specifically because the next work it would run is blocked waiting on I/O, not because there's genuinely nothing to do. See [L03 — The Load Decoder](./lessons/L03-scheduler-and-load.md).

---

## K

**kill** — the command/syscall that sends a signal to a target PID. Despite the name, it does not inherently destroy anything: what happens depends entirely on which signal is sent and how (or whether) the target handles it. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

---

## L

**level-triggered** — the default epoll notification mode: `epoll_wait` keeps reporting an fd as ready, every call, for as long as unread data remains on it. Forgiving — a partial read just gets you reminded next time. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**libuv** — the C library underneath Node.js implementing its event loop; wraps `epoll` on Linux for network I/O and maintains a separate thread pool for operations the OS can't do asynchronously (some filesystem calls, DNS). See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**limits (`/proc/<pid>/limits`)** — the file exposing the actually-enforced soft and hard resource limits for a running process, right now — the ground truth over any config file's claim about what the limit should be. See [L02](./lessons/L02-proc-as-an-api.md) and [L04](./lessons/L04-file-descriptors-and-limits.md).

**LimitNOFILE=** — the systemd unit-file directive setting the fd limit for processes launched by that unit, independent of any interactive shell's `ulimit`. See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**listen backlog** — see **backlog**.

**load average** — an exponentially-decayed moving average, over 1/5/15-minute windows, of the count of processes in state R (runnable) plus state D (uninterruptible sleep). A queue-length metric with no upper bound, not a CPU percentage — always normalize by core count before reacting to it. See [L03 — The Load Decoder](./lessons/L03-scheduler-and-load.md).

**loadavg (`/proc/loadavg`)** — the file holding the three load-average numbers plus a runnable/total process count and the most recently created PID; the source `uptime` and `top`'s header read from. See [L02 — The Source Reader](./lessons/L02-proc-as-an-api.md).

**lsof** — "list open files," a tool that formats and searches open-fd information across processes, including sockets, pipes, and deleted-but-still-open files. See [tools.md](./tools.md).

---

## M

**major fault** — a page fault that requires an actual disk read to resolve, because the data isn't anywhere in RAM — expensive, and a rising rate is an early sign of real memory pressure. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**meminfo (`/proc/meminfo`)** — the system-wide memory statistics file that `free` formats and column-aligns; read it directly when `free` is missing, ambiguous, or you need `MemAvailable`, `Active(file)`, or the swap fields specifically. See [L02](./lessons/L02-proc-as-an-api.md) and [L06](./lessons/L06-memory-in-production.md).

**memory.current** — the cgroup file reporting a cgroup's live memory usage in bytes, compared against `memory.max`. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**memory.events** — the cgroup file recording threshold-crossing counters — `low`, `high`, `max`, `oom`, `oom_kill` — the record of whether and how many times this cgroup has actually been OOM-killed. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**memory.max** — the cgroup file holding the hard byte ceiling on a cgroup's combined memory usage; the source of `docker -m` / Kubernetes `resources.limits.memory`. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**memory.pressure** — the per-cgroup PSI file for memory, reporting `some` (at least one task stalled) and `full` (every task stalled) percentages over 10/60/300-second windows. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**memory.stat** — the cgroup file breaking down what's actually occupying a cgroup's memory ration — `anon` (heap/stack, not reclaimable without swap) versus `file` (cache, reclaimable on demand) — the key to telling harmless pressure from real pressure. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**minor fault** — a page fault resolved cheaply, without disk I/O, because the needed data is already resident somewhere accessible (a copy-on-write page, an already-cached page). See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

---

## N

**namespace** — the kernel mechanism providing a process its own isolated view of some resource — PIDs, network interfaces, mounts, hostname. The "locked door" half of what makes a container a container; distinct from and complementary to cgroups (the "ration book" half). See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**nice value** — a per-process priority hint from -20 (highest priority) to +19 (lowest) that changes the *rate* a task's `vruntime` accrues under CFS, biasing how much CPU share it gets without ever hard-starving it the way a strict priority scheduler would. See [L03 — The Load Decoder](./lessons/L03-scheduler-and-load.md).

**non-blocking I/O** — a syscall that returns immediately, either with data or with an indication that none is available yet, so the calling thread never parks waiting for it. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

---

## O

**OOM killer** — the kernel mechanism that kills a process to reclaim memory when reclaim and swap can no longer satisfy demand. A deliberate last resort that exists specifically because overcommit exists, not a crash or a bug. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**oom_score / oom_score_adj** — `oom_score` is the kernel's live-computed badness rating (roughly proportional to a process's share of memory) driving OOM victim selection; `oom_score_adj` (-1000 to +1000) is the per-process bias an operator can set in advance to protect or sacrifice a given process. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**open file description** — the kernel-side object a file descriptor actually points to; tracks things like the current file offset and access mode. Multiple fds, in the same or different processes, can point at the same open file description (after `fork()`, for example). See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**orphan** — a live, still-running process whose original parent has exited; the kernel reparents it to an ancestor (traditionally PID 1) rather than letting it exist parentless. Not inherently a problem — the opposite of a zombie. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**overcommit** — the kernel's default policy of letting the sum of all virtual memory allocations exceed physical RAM plus swap, on the bet that most processes never touch every page they allocate. The reason the OOM killer has to exist. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

---

## P

**page cache** — disk data the kernel keeps cached in RAM for reuse, on the theory that re-reading from RAM beats re-reading from disk. The bulk of `buff/cache` in `free`'s output; reclaimed first, cheaply, under memory pressure. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**page fault** — the CPU trap that fires when a process touches a virtual address with no physical page mapped to it yet; the mechanism that turns virtual memory into real, resident memory. Comes in **minor** (cheap) and **major** (expensive, needs disk I/O) flavors. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**parent / PPid (Parent PID)** — the PID of the process that created a given process via `fork()`; visible as the `PPid` field in `/proc/<pid>/status` or the `PPID` column in `ps`. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**PID (Process ID)** — the small, non-negative integer uniquely identifying a running process, reused once a process exits and enough time or PID-space pressure has passed. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**PID 1** — the first process a kernel starts at boot (traditionally `init`, commonly `systemd`), or the first process inside a container's own PID namespace. Carries kernel-level responsibilities most application code never expects: it reaps zombies and gets relaxed default signal dispositions. See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

**pids.max** — the cgroup file capping the number of tasks (processes and threads) a cgroup may fork, containing a fork bomb or thread leak to one cgroup instead of exhausting the whole host's PID space. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**process** — an independent, running instance of a program: a PID, a memory space, a file descriptor table, and a state, all tracked by the kernel. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**process state** — what a process is doing at a given instant, shown by `ps` as a single letter: **R** (running/runnable), **S** (interruptible sleep), **D** (uninterruptible sleep), or **Z** (zombie). See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**process tree** — the hierarchy formed by every process's parent/child relationships, rooted at PID 1; `pstree` draws it directly. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**`/proc`** — a pseudo-filesystem, generated live by the kernel on each read (nothing sits on disk), exposing process and system state as files. The source every inspection tool — `ps`, `top`, `lsof`, `free` — ultimately reads from. See [L02 — The Source Reader](./lessons/L02-proc-as-an-api.md).

**PSI (Pressure Stall Information)** — `some`/`full` percentages of time tasks spent stalled waiting on a resource (CPU, memory, or I/O), exposed system-wide under `/proc/pressure/` and per-cgroup as `cpu.pressure`/`memory.pressure`/`io.pressure`. Answers "how much time is being lost to this resource," not just "how much of it is in use." See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**`ps aux`** — the classic command for a full, one-time snapshot of every process on the system: user, PID, resource usage, state, and command. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

---

## R

**R state (running / runnable)** — a process either actively executing on a CPU right now, or sitting in a run queue waiting its turn; `ps` shows both as the same letter. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**readiness vs completion** — two different I/O notification models. Readiness (what `epoll` provides) tells you an fd *can* be read or written now, and you still perform the I/O yourself; completion tells you an I/O operation already finished and hands you the result. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

**reparenting** — when a process's parent exits before it does, the kernel assigns it a new parent — an ancestor, often PID 1 or a nearer subreaper — rather than letting it exist without one. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**RLIMIT_NOFILE** — the specific kernel resource limit governing how many file descriptors a process may have open at once, expressed as a soft/hard pair. See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**RSS (Resident Set Size) / VmRSS** — the physical RAM a process is actually using right now, as opposed to `VmSize`/VSZ (its much larger, mostly-promises virtual address space). The number that matters when reasoning about real memory pressure. See [L02 — The Source Reader](./lessons/L02-proc-as-an-api.md) and [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**run queue** — the set of runnable tasks a given CPU core is choosing among; CFS maintains one per core and periodically load-balances tasks across them. See [L03 — The Load Decoder](./lessons/L03-scheduler-and-load.md).

---

## S

**S state (interruptible sleep)** — a process blocked waiting for something — input, a timer, a lock — in a way that *can* be woken early by a signal. The state a well-behaved idle server sits in almost all the time. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**signal** — an asynchronous, kernel-delivered notification to a process: a number, not a payload, that can interrupt running code to invoke a handler (if one is registered). See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

**signal handler** — application code registered to run instead of a signal's default disposition when a catchable signal arrives. See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

**SIGHUP** — signal 1; historically "the controlling terminal hung up," but by convention many daemons (nginx, sshd) instead treat it as "reload configuration without restarting." Catchable. See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

**SIGINT** — signal 2; what a terminal sends on Ctrl+C. A polite, catchable interrupt request, typically used to cancel foreground work cleanly.

**SIGKILL** — signal 9; unconditional, uncatchable termination. The kernel does not give the target process any opportunity to run cleanup code — no handler can be registered for it, on any platform. See [L01](./lessons/L01-processes-and-threads.md) and [L07](./lessons/L07-signals-and-graceful-shutdown.md).

**SIGSTOP** — signal 19; an unconditional, uncatchable pause (not termination), sharing SIGKILL's uncatchable design. See [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

**SIGTERM** — signal 15, the default signal plain `kill` sends. A catchable, ignorable *request* to terminate — the standard first move of any orchestrator or service manager closing a process down, and the signal a graceful-shutdown handler listens for. See [L01](./lessons/L01-processes-and-threads.md) and [L07](./lessons/L07-signals-and-graceful-shutdown.md).

**soft limit** — the currently-enforced ceiling on a resource (such as open fds); a process can raise its own soft limit up to the hard limit without special privilege. See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**ss** — the socket-statistics tool: connection states, queue depths, and TCP internals read straight from the kernel. Answers "what is the network stack's state — connections, backlogs, retransmits, TIME-WAIT piles?" See [tools.md](./tools.md).

**stack (`/proc/<pid>/stack`)** — a snapshot of a process's kernel-space call stack (often root-only); hints at exactly where inside the kernel a D-state process is parked. See [L02 — The Source Reader](./lessons/L02-proc-as-an-api.md).

**status (`/proc/<pid>/status`)** — the human-readable per-process summary file: state, memory (VmRSS/VmSize), thread count, and voluntary/involuntary context-switch counts. The one-file overview most `/proc` investigations start from. See [L02 — The Source Reader](./lessons/L02-proc-as-an-api.md).

**strace** — a tracer intercepting and logging every syscall a process makes, with arguments and return values. A last-resort tool — its overhead can slow a process by an order of magnitude, and it can make timing-dependent bugs (heisenbugs) disappear. See [tools.md](./tools.md).

**swap** — disk space the kernel uses as overflow for RAM, writing out pages that haven't been touched recently to make room for pages that have. Accessing swapped-out memory costs disk-read latency instead of RAM-read latency — orders of magnitude slower. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**SYN-RECV** — a TCP socket state meaning a connection's handshake has started but hasn't completed; a pile of these can indicate the listen backlog is overflowing or a SYN flood is in progress. See [tools.md](./tools.md).

---

## T

**thread** — a separate flow of execution within a process, sharing that process's memory and file descriptors but keeping its own instruction pointer and its own stack. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**throttling** — what happens to a cgroup that exhausts its CPU quota mid-period: the process is descheduled until the next accounting period begins, with no error, no log line, and no kill — just slow. The CPU controller's only failure mode. See [L08 — The Container Warden](./lessons/L08-cgroups-and-containers.md).

**TIME-WAIT** — a TCP socket state a connection sits in briefly after closing, to catch stray late packets. A large, sustained wall of them usually means short-lived connection churn — a client not reusing connections. See [tools.md](./tools.md).

**top / htop** — the live, refreshing process census tools; `top`'s header row (load average plus the `%us/%sy/%wa/%id` CPU-state line) is the first thing to read in almost any "the box is slow" investigation. `htop` adds per-core CPU bars. See [tools.md](./tools.md).

---

## U

**ulimit -n** — the shell built-in for reading or setting the fd limit of the current shell and its children; resets to a distro default on every fresh login and is very often *not* the number a production daemon actually runs under. See [L04 — The Descriptor Accountant](./lessons/L04-file-descriptors-and-limits.md).

**USE method** — the utilization/saturation/errors sweep used to triage an unfamiliar performance problem systematically instead of guessing: is the resource busy, is work queuing up because of it, and is it producing errors. See [tools.md](./tools.md) and [debug.md](./debug.md).

---

## V

**virtual memory / VmSize / VSZ** — the address space a process believes it has — mostly promises the kernel hasn't necessarily backed with physical RAM yet, not an indication of actual memory pressure by itself. Contrast with RSS/VmRSS, the physical RAM actually in use. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**VmSwap** — the field in `/proc/<pid>/status` showing how many kilobytes of a specific process's memory have actually been swapped out to disk; non-zero here means pressure has crossed from "cache getting squeezed" into "this process's own memory is being swapped." See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**vm.swappiness** — the kernel tunable (0–100) controlling how eagerly the kernel prefers swapping out anonymous memory versus reclaiming page cache first when the two compete for eviction. See [L06 — The Memory Realist](./lessons/L06-memory-in-production.md).

**vruntime** — a per-task accounting value under CFS that increases as a task consumes CPU time; the scheduler always prefers to run whichever runnable task currently has the lowest vruntime. See [L03 — The Load Decoder](./lessons/L03-scheduler-and-load.md).

---

## W

**wait() / waitpid()** — the syscall a parent process calls to collect a child's exit status; calling it removes the child's zombie entry from the process table. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md).

**wchan** — the name of the kernel function a sleeping process is currently blocked inside, readable per-process to see exactly where in the kernel a D-state process is parked. See [L03 — The Load Decoder](./lessons/L03-scheduler-and-load.md).

**worker_processes / worker_connections** — nginx configuration directives: how many independent worker processes run (each with its own event loop and epoll instance), and how many connections each one may hold open at once. See [L05 — The Multiplexer](./lessons/L05-epoll-and-event-loops.md).

---

## Z

**zombie process (Z state)** — a process that has already exited but whose exit status hasn't yet been collected via `wait()` by its parent; it holds almost no resources, just an entry in the process table. A handful transiently is normal; a growing pile means the parent isn't reaping its children. The opposite of an orphan. See [L01 — The Process Spotter](./lessons/L01-processes-and-threads.md) and [L07 — The Graceful Operator](./lessons/L07-signals-and-graceful-shutdown.md).

---

*Back to [concepts.md](./concepts.md) for the ten-rung ladder these terms belong to, [tools.md](./tools.md) for the instrument panel that reads them, [debug.md](./debug.md) for the method that puts them in sequence, or [rubric.md](./rubric.md) to self-place.*
