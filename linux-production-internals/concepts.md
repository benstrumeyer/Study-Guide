# Linux Production Internals — The Route Up

> Ten rungs from "what's a PID" to reading flame graphs at 3am. This is the *applied* OS ladder — the operating-systems guide covers theory; this one covers what the box is actually doing in production and how to interrogate it. Canon references: Brendan Gregg, *Systems Performance*; Michael Kerrisk, *The Linux Programming Interface*.

Each rung assumes only the rungs below it. Self-place with [rubric.md](./rubric.md) first, then climb from your level.

---

## Rung 1 — The Process Spotter
**Concepts:** what a process is (program + PID + memory + fds), process vs thread, fork/exec, parent/child and the process tree, process states (R/S/D/Z), zombies and orphans, `ps aux` and `kill` basics.

**Handle:** *A process is a running program wearing a numbered jersey; threads are teammates sharing the same jersey's locker.*

Lesson: [L01 — Processes and Threads](./lessons/L01-processes-and-threads.md)

## Rung 2 — The Source Reader
**Concepts:** /proc as the kernel's API — everything the tools show you comes from files; `/proc/<pid>/` (status, cmdline, environ, cwd, fd/, limits, stack), system-wide files (meminfo, loadavg, stat, sys/), why reading /proc directly beats tools when tools lie or are missing.

**Handle:** *top and ps are just fancy `cat`s of /proc — learn the source and no missing tool can blind you.*

Lesson: [L02 — /proc as an API](./lessons/L02-proc-as-an-api.md)

A slice of what `/proc/<pid>/status` actually looks like — the numbers `top` and `ps` are reading:

```
Name:   nginx
State:  S (sleeping)
Pid:    4821
PPid:   1
FDSize: 256
VmRSS:      8420 kB
VmSize:    62144 kB
Threads:        1
voluntary_ctxt_switches:     1042
nonvoluntary_ctxt_switches:     3
```

## Rung 3 — The Load Decoder
**Concepts:** the CFS scheduler qualitatively (fair share of virtual runtime, per-CPU run queues, preemption), nice values, context switches (voluntary vs involuntary), load average decoded — the 1/5/15 windows, runnable *plus* uninterruptible (D state) on Linux, dividing by core count, `%us/%sy/%wa/%id` in top, what "high load, idle CPU" means.

**Handle:** *Load average is the checkout line, not the cashier's speed — and on Linux it counts people frozen mid-transaction too.*

Lesson: [L03 — The Scheduler and Load Average](./lessons/L03-scheduler-and-load.md)

## Rung 4 — The Descriptor Accountant
**Concepts:** the fd table — files, sockets, pipes, timers, eventfds are all fds; soft vs hard limits, RLIMIT_NOFILE, EMFILE ("too many open files"), where limits are set at each layer (ulimit / systemd LimitNOFILE / container), counting fds via `/proc/<pid>/fd`, `lsof` for leak hunts, fd leaks as a slow-death failure mode.

**Handle:** *Everything is a file descriptor, and the box only prints so many tickets — leaks don't crash you today, they bankrupt you Thursday.*

Lesson: [L04 — File Descriptors and Their Limits](./lessons/L04-file-descriptors-and-limits.md)

Checking a running process's actual enforced limit, not the config file's claim:

```
$ cat /proc/4821/limits | grep -i "open files"
Max open files            1024                 4096                 files
```

That's soft 1024 / hard 4096 — the number that actually governs the process right now, whatever `ulimit -n` reports in a fresh shell.

## Rung 5 — The Multiplexer
**Concepts:** blocking vs non-blocking I/O, the thread-per-connection dead end and C10K, readiness vs completion, `epoll` (epoll_create/ctl/wait), level-triggered vs edge-triggered, how nginx workers and Node's event loop (libuv over epoll) hold thousands of sockets, why CPU-bound work stalls *every* connection, listen backlog and accept queues.

**Handle:** *epoll is one doorman watching ten thousand doorbells — Node and nginx are just loops asking "who rang?"*

Lesson: [L05 — epoll and the Event Loops](./lessons/L05-epoll-and-event-loops.md)

The shape of the syscall trio underneath every one of those event loops:

```c
int epfd = epoll_create1(0);

struct epoll_event ev = { .events = EPOLLIN, .data.fd = sockfd };
epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &ev);

struct epoll_event ready[64];
int n = epoll_wait(epfd, ready, 64, -1);   // blocks until at least one fd is readable
```

One `epfd` watches thousands of registered `sockfd`s; `epoll_wait` returns only the ones that are actually ready — the doorman only wakes you for doorbells that rang.

## Rung 6 — The Memory Realist
**Concepts:** virtual memory vs RSS, page faults (minor/major), the page cache and why "free" memory looks low ("available" is the truth column), buffers/cache reclaim, overcommit and why the OOM killer exists, oom_score and adjusting it, reading the OOM verdict in `dmesg`, swap and swappiness — the honest production tradeoff.

**Handle:** *Linux hoards free RAM as cache on purpose — unused memory is wasted memory, and "available" is the only number that tells the truth.*

Lesson: [L06 — Memory in Production](./lessons/L06-memory-in-production.md)

Why `free` panics people and `available` doesn't — the same box, two readings:

```
$ free -h
              total        used        free      shared  buff/cache   available
Mem:           15Gi       2.1Gi       412Mi       128Mi        13Gi        12Gi
```

"free" says 412Mi and looks like an emergency; "available" says 12Gi because most of that 13Gi buff/cache is reclaimable on demand. And the kernel's verdict when it isn't reclaimable fast enough:

```
$ dmesg | grep -i "killed process"
[123456.789] Out of memory: Killed process 4821 (node) total-vm:2048000kB, anon-rss:1523200kB, oom_score_adj:0
```

## Rung 7 — The Graceful Operator
**Concepts:** signals as the kernel's tap on the shoulder — SIGTERM/SIGINT/SIGHUP/SIGKILL/SIGSTOP, catchable vs uncatchable, default dispositions, the graceful shutdown sequence (stop accepting, drain in-flight, release, exit) and the SIGKILL deadline, D-state processes ignoring SIGKILL, the PID 1 problem in containers (default dispositions vanish, zombies accumulate) and init shims, signal handling in Node.

**Handle:** *SIGTERM is "last call, finish your drink"; SIGKILL is the lights coming on — write servers that leave politely at last call.*

Lesson: [L07 — Signals and Graceful Shutdown](./lessons/L07-signals-and-graceful-shutdown.md)

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Draining: SIGTERM received<br/>(stop accepting new work)
    Draining --> Exited: in-flight work finishes<br/>(release, exit 0)
    Draining --> Killed: grace period expires<br/>(SIGKILL, cannot be caught)
    Exited --> [*]
    Killed --> [*]
```

*A process has exactly one shutdown state at a time — the grace period is the only window where it controls its own exit.*

The handler that makes the left branch possible instead of the box always taking SIGKILL:

```javascript
server.on('request', handleRequest);

process.on('SIGTERM', () => {
  server.close(() => process.exit(0)); // stop accepting, drain in-flight, then exit
});
```

## Rung 8 — The Container Warden
**Concepts:** cgroups v2 — the unified hierarchy, controllers (cpu, memory, io, pids), `memory.max` → reclaim pressure → cgroup OOM kill (exit 137), `cpu.max` quota → throttling (slow, not dead), reading `memory.events` / `memory.stat` / `cpu.stat`, PSI (pressure stall information), why containers are cgroups + namespaces (not small machines), runtimes misreading host CPU/RAM and the thread-pool/heap-sizing trap.

**Handle:** *A container isn't a smaller computer — it's the same computer with your process on a strict allowance, and the kernel is the accountant.*

Lesson: [L08 — cgroups v2 and How Containers Limit Resources](./lessons/L08-cgroups-and-containers.md)

What those controller files actually contain — the numbers the kernel is enforcing, not an abstraction:

```
$ cat /sys/fs/cgroup/mygroup/memory.max
536870912
$ cat /sys/fs/cgroup/mygroup/memory.events
low 0
high 12
max 3
oom 1
oom_kill 1
$ cat /sys/fs/cgroup/mygroup/cpu.max
50000 100000
```

`cpu.max` here reads "50000 100000" — 50ms of CPU time allowed per 100ms period, a hard half-core quota. `memory.events` shows `oom_kill 1`: the cgroup, not the host, pulled the trigger.

```mermaid
flowchart TD
    A["Process allocates memory"] --> B{"Under memory.max?"}
    B -->|yes| A
    B -->|no| C["Reclaim pressure<br/>(kernel reclaims cache, evicts pages)"]
    C --> D{"Reclaim frees enough?"}
    D -->|yes| A
    D -->|no| E["Cgroup OOM kill<br/>(exit 137, recorded in memory.events)"]
```

*Hitting the limit doesn't kill you immediately — reclaim is tried first, and only its failure ends in the OOM kill.*

## Rung 9 — The Incident Responder
**Concepts:** the 3am method — question first, tool second; USE (utilization, saturation, errors) as the sweep; the tool belt with "what the output actually tells you": `top`/`htop` (where is the pressure), `ps` (who and in what state), `strace` (what syscall is it stuck in — and its heavy overhead), `lsof` (what is it holding), `ss` (socket states, backlogs, retransmits, TIME_WAIT piles), `iostat` (busy vs saturated disks, await vs util), correlating layers instead of tool-hopping.

**Handle:** *Tools don't find problems — questions do; every command you type should be an experiment with a predicted answer.*

Lesson: [L09 — The 3am Tool Belt](./lessons/L09-the-3am-tool-belt.md)

## Rung 10 — The Systems Profiler
**Concepts:** `perf record`/`report`, sampling vs tracing, building and reading flame graphs (width = time on-CPU, plateaus = hot spots, not call order), on-CPU vs off-CPU analysis, choosing the observation layer (counters → /proc → strace → perf) by overhead and resolution, knowing each tool's blind spots, cross-layer diagnosis (app + kernel + cgroup + disk), and the architect's judgment call: when the fix is capacity or design, not a faster function.

**Handle:** *A flame graph is a census of where the CPU actually lives — profile before you optimize, or you're renovating rooms nobody enters.*

Lesson: [L10 — perf, Flame Graphs, and Judgment](./lessons/L10-perf-flamegraphs-and-judgment.md)

---

*Every term above is defined in [dictionary.md](./dictionary.md).*
