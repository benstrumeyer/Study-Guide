# Linux Production Internals — The Complete Mini-Course

> Ten rungs, one file: from "what's a PID" to reading a flame graph at 3am with a pager going off. This is the applied half of the OS — not the theory of how a scheduler is proven correct, but what the box is doing right now and how you interrogate it. Read straight through once, then keep it open during an incident and jump to the rung that matches your symptom.

This file stands alone — no other file needs to be open to read it. It exists at [./rubric.md](./rubric.md) (self-placement) and links out to the individual lessons at `./lessons/L01-....md` through `./lessons/L10-....md` for anyone who wants to go deep on one rung. Canon references throughout: Brendan Gregg, *Systems Performance*; Michael Kerrisk, *The Linux Programming Interface*.

Every rung assumes everything below it. If Rung 6 is confusing, the fix is usually to go re-read Rung 2 and Rung 3, not to push forward.

---

## Part 1 — Rung 1: The Process Spotter

**Tier:** 1 of 10
**Lesson handle:** *A process is a running program wearing a numbered jersey; threads are teammates sharing the same jersey's locker.*

### Intuition

Every program that runs on Linux becomes a process the instant it starts, and the kernel hands it a jersey number — the PID. That's the whole idea: a process is not the *file* on disk (`/usr/bin/nginx` is just static bytes), it's the file *in motion* — loaded into memory, given a stack, given open files, given a number the rest of the system uses to talk about it. Threads are what happens when one process wants several things happening at once without paying for a second full setup: they share the same memory, the same open files, the same jersey — they're teammates in the same locker room, each running their own play but pulling gear from the same locker.

### What's actually happening

`fork()` is how new processes are born: the kernel clones the calling process's address space (copy-on-write, so it's cheap until either side writes), duplicates its file descriptor table, and hands the child a new PID. Usually the very next thing the child does is `exec()` — replace its own memory image with a different program entirely. That fork-then-exec pair is *the* mechanism behind every shell command you've ever run: your shell forks, the child execs `ls`, the parent waits.

Every process has a parent (except PID 1, which the kernel starts directly), and the parent/child relationships form a tree you can see with `pstree`. Processes move through states: **R** (running or ready to run), **S** (sleeping, interruptible — waiting on something like a timer or input), **D** (uninterruptible sleep — waiting on the kernel itself, usually I/O, and it will not respond to signals while there), and **Z** (zombie — the process has exited but its parent hasn't collected the exit status yet, so the kernel keeps a corpse-sized stub around). A zombie that never gets reaped is a bug in the parent, not a leak in the traditional sense — it's holding a PID slot and an entry, nothing more. An **orphan** is a process whose parent died first; init (or whatever process 1 is) adopts it and becomes responsible for reaping it when it exits.

`kill` is badly named — it doesn't kill, it *sends a signal*, and which signal is your choice. `kill -9 4821` sends SIGKILL (Rung 7 covers why that one is special and unstoppable); `kill 4821` with no flag sends SIGTERM, a polite request. `kill -l` lists every signal number and name if you forget one at 3am.

### The workflow (copy this)

```
$ ps aux | grep nginx
root      4821  0.0  0.4  62144  8420 ?        S    09:12   0:00 nginx: master process
www-data  4822  0.1  0.6  62144 10240 ?        S    09:12   0:03 nginx: worker process

$ pstree -p 4821
nginx(4821)---nginx(4822)

$ kill -TERM 4821          # ask nicely
$ kill -KILL 4821          # if it ignores you (Rung 7 territory)
```

Read the `STAT` column in `ps aux` output: `S` is the common resting state, `R` means it's on-CPU or ready to be, `D` means stuck in the kernel, a `<` suffix means high priority, a `+` means it's in the foreground process group of its terminal.

### Produce the artifact

Pick any long-running process on a box you have access to. Run `ps aux | grep <name>`, note its PID and STAT, then run `pstree -p <pid>` to see its children. Write one sentence explaining, in your own words, the difference between that process and one of its threads (check `ps -eLf | grep <name>` to see thread rows, or `ls /proc/<pid>/task/` for the raw thread directory).

### Pitfalls

- Treating `kill` as a violent act by default — the default signal is SIGTERM, not SIGKILL, and a well-behaved program can catch it and shut down cleanly.
- Confusing "no CPU usage" with "not running" — an `S`-state process idling on a socket is completely alive.
- Assuming a zombie is consuming memory or CPU — it isn't; it's a dead process whose exit status hasn't been collected, which is a parent-side bug, not a resource leak.

### Terms used

PID, fork, exec, parent/child, process tree, process state (R/S/D/Z), zombie, orphan, signal, `ps`, `kill`.

### Going deeper

[L01 — Processes and Threads](./lessons/L01-processes-and-threads.md)

---

## Part 2 — Rung 2: The Source Reader

**Tier:** 2 of 10
**Lesson handle:** *top and ps are just fancy `cat`s of /proc — learn the source and no missing tool can blind you.*

### Intuition

`/proc` is not a real filesystem holding real files on disk — it's the kernel's internal state, rendered on the fly as directories and files the moment you read them. Every tool you've ever trusted — `top`, `ps`, `free`, `lsof` — is, underneath, just opening files in `/proc` and formatting the numbers nicely. That means when a tool is missing (a stripped-down container image with no `ps` installed), lying (a container-unaware tool reporting host stats), or simply not asking the specific question you have, you can go straight to the source it would have read anyway.

### What's actually happening

Every running process gets its own directory, `/proc/<pid>/`, containing dozens of files, each one answering a narrow question:

- `status` — human-readable state, memory (VmRSS, VmSize), PPid, thread count, voluntary vs involuntary context-switch counts.
- `cmdline` — the exact argv the process was launched with (null-byte separated).
- `environ` — its environment variables (null-byte separated; requires permission).
- `cwd` — a symlink to its current working directory.
- `fd/` — a directory of symlinks, one per open file descriptor, pointing at what each one actually is.
- `limits` — the *enforced*, currently-active resource limits for that specific process.
- `stack` — the kernel-side call stack, useful when a process is stuck inside the kernel.

Beyond individual processes there are system-wide files: `/proc/meminfo` (Rung 6 lives here), `/proc/loadavg` (Rung 3), `/proc/stat` (aggregate CPU/interrupt counters since boot), and the `/proc/sys/` tree, which is both readable *and writable* — it's the live control panel for kernel tunables.

Here's a real slice of `/proc/<pid>/status` — the exact numbers `top` and `ps` are reading and reformatting:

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

`voluntary_ctxt_switches` climbing means the process is politely yielding (blocking on I/O, calling `sleep`); `nonvoluntary_ctxt_switches` climbing means the scheduler is *preempting* it mid-work because something else needed the CPU more urgently. That ratio, read cold with no other tool, tells you whether a process is I/O-bound or fighting for CPU time.

### The workflow (copy this)

```
$ cat /proc/4821/status | head -6
$ cat /proc/4821/cmdline | tr '\0' ' '; echo
$ readlink /proc/4821/cwd
$ ls -l /proc/4821/fd | head
$ cat /proc/4821/limits | grep -i "open files"
```

If two reads of the same file, a few seconds apart, show different numbers — that's a rate, not a snapshot, and rates are where leaks and thrash reveal themselves. Diffing `ls /proc/<pid>/fd | wc -l` across two timestamps is the single fastest fd-leak check that exists (Rung 4).

### Produce the artifact

Pick a running process. Read its `/proc/<pid>/status`, `/proc/<pid>/cmdline`, and `ls /proc/<pid>/fd`, without using `ps`, `top`, or `lsof` at all. Write down what you learned about the process from raw `/proc` alone.

### Pitfalls

- Assuming `/proc` files persist like normal files — they're generated on read; there's nothing to "corrupt" and nothing to back up.
- Not knowing `/proc/<pid>/environ` requires matching UID (or root) to read — a permission denied there is expected, not broken.
- Forgetting `/proc` numbers are a point-in-time read with zero history — you have to sample twice yourself to see a trend.

### Terms used

`/proc` filesystem, `status`, `cmdline`, `environ`, `fd/`, `limits`, voluntary/involuntary context switches.

### Going deeper

[L02 — /proc as an API](./lessons/L02-proc-as-an-api.md)

---

## Part 3 — Rung 3: The Load Decoder

**Tier:** 3 of 10
**Lesson handle:** *Load average is the checkout line, not the cashier's speed — and on Linux it counts people frozen mid-transaction too.*

### Intuition

Load average is one of the most misread numbers in all of operations. It is not "percent CPU used." It's a running average of how many processes were *runnable* — wanting the CPU, whether or not they got it — plus, uniquely on Linux, how many were stuck in uninterruptible sleep (D state, usually waiting on disk or NFS). Picture a checkout line: load average counts everyone standing in line, whether they're actively being rung up or just waiting their turn. A high number doesn't tell you the cashier is slow — it tells you the line is long, and you have to look closer to know why.

### What's actually happening

The three numbers in `load average: 8.12, 6.03, 2.41` are exponentially-weighted averages over the last 1, 5, and 15 minutes. Rising-then-falling (8.12 → 6.03 → 2.41 read right to left as *older* to *newer* is backwards — it's 1-min, 5-min, 15-min left to right) tells you whether pressure is building or easing. To judge whether a load average is "high," divide by the core count: a load of 8 on a 4-core box means, on average, twice as many runnable-or-D-state tasks as there were cores to run them — real queueing. A load of 8 on a 32-core box is nothing.

The CFS (Completely Fair Scheduler) is what decides who actually gets the CPU among the runnable set. Qualitatively: every runnable task accumulates "virtual runtime" while it executes, and CFS always picks the task with the *least* accumulated virtual runtime next — so no task can hog the CPU forever, and the scheduling stays fair without anyone needing a fixed time slice. Each CPU core has its own run queue, and the kernel periodically rebalances tasks across cores so no core sits idle while another is stacked. `nice` values bias this: a lower nice value gets more virtual-runtime credit per real second, i.e., runs more often relative to its peers.

The critical Linux-specific fact: load average counts D-state processes, not just runnable ones. That means a box can show a terrifying load average of 40 while every core sits at 0% CPU utilization — because forty processes are all frozen waiting on a stuck disk or a hung NFS mount, not competing for compute at all. This is *the* classic "high load, idle CPU" trap, and it's why load average alone is never the full diagnosis — it's the first clue, not the verdict.

```mermaid
flowchart TD
    A["Process created / becomes runnable"] --> B{"CPU core available now?"}
    B -->|yes| C["Running -- R state"]
    B -->|no, but runnable| D["Queued, waiting for CPU -- still R"]
    C --> E{"Process blocks?"}
    E -->|blocks on I/O, interruptible| F["Sleeping -- S state"]
    E -->|blocks on I/O, uninterruptible| G["Stuck in kernel -- D state"]
    F --> H["Event arrives (signal, timer, data)"]
    G --> I["I/O actually completes"]
    H --> B
    I --> B
    D --> C
```

Both the `D` box and the `R`-queued box count toward Linux's load average — that's the whole trap in one picture.

The other window into this is `top`'s CPU-state line: `%us` (user-space code running), `%sy` (kernel/syscall overhead), `%wa` (CPU idle specifically because it's waiting on I/O to complete), `%id` (truly idle). High `%wa` with high load average confirms the D-state theory instantly; high `%us` means your own code is the bottleneck and it's time to profile (Rung 10), not blame the disk.

### The workflow (copy this)

```
$ cat /proc/loadavg
8.12 6.03 2.41 3/512 18422

$ nproc
4

$ top
top - 09:41:03 up 3 days,  4:12,  1 user,  load average: 8.12, 6.03, 2.41
%Cpu(s):  6.1 us,  2.0 sy,  0.0 ni, 12.4 id, 79.0 wa,  0.0 hi,  0.5 si,  0.0 st
```

8.12 load on a 4-core box (`nproc` says 4) is 2x oversubscribed — and `%wa` at 79.0 with `%id` at 12.4 confirms it's I/O queueing, not a CPU-bound app. Next stop: `iostat` (Rung 9), not `perf`.

### Produce the artifact

On any box, run `cat /proc/loadavg` and `nproc` together, compute load-per-core, then run `top` once and read only the header line. Write one sentence stating whether the box looks CPU-bound, I/O-bound, or fine, and which single number told you that.

### Pitfalls

- Reading load average as a CPU percentage — it isn't one, and it isn't capped at the core count the way a percentage would be.
- Panicking at a raw load number without dividing by `nproc` first.
- Ignoring `%wa` — a high load average with high `%wa` and high `%id` is a disk story, not a CPU story, and no code optimization fixes it.

### Terms used

CFS, virtual runtime, run queue, `nice`, load average (1/5/15), D-state contribution to load, `%us/%sy/%wa/%id`.

### Going deeper

[L03 — The Scheduler and Load Average](./lessons/L03-scheduler-and-load.md)

---

## Part 4 — Rung 4: The Descriptor Accountant

**Tier:** 4 of 10
**Lesson handle:** *Everything is a file descriptor, and the box only prints so many tickets — leaks don't crash you today, they bankrupt you Thursday.*

### Intuition

On Linux, "file descriptor" is a much bigger category than "file." An open regular file is one, but so is a TCP socket, a pipe, a timer, an eventfd, a directory handle — anything the kernel hands you a small integer to refer to later is a file descriptor. Every process gets a table of them, and that table has a ceiling. When you hit the ceiling, `open()` (or `socket()`, or `accept()`) starts failing with `EMFILE` — "too many open files" — which is a *limit* problem, not a disk-full problem, and the two get confused constantly.

### What's actually happening

Limits exist in pairs: a **soft limit**, which is what actually governs the process right now and which the process itself can raise (up to the hard ceiling), and a **hard limit**, which only a privileged process can raise. These get set at multiple layers, and *the lowest one wins*: the shell's `ulimit -n`, a systemd unit's `LimitNOFILE=`, a container runtime's own fd limit, sometimes a login-shell PAM limit on top of all of it. A generous `ulimit -n 65536` in your shell config means nothing if the systemd unit that actually launches the service caps it at 1024.

The fd table itself is fully inspectable — every open descriptor for a process is a symlink in `/proc/<pid>/fd/`, and the symlink target tells you *what* it's pointing at:

```
$ ls -l /proc/4821/fd
lrwx------ 1 www-data www-data 64 Aug  7 09:12 0 -> /dev/null
lrwx------ 1 www-data www-data 64 Aug  7 09:12 3 -> socket:[88213]
lrwx------ 1 www-data www-data 64 Aug  7 09:12 4 -> /var/log/nginx/access.log
lrwx------ 1 www-data www-data 64 Aug  7 09:12 5 -> socket:[88214]
```

Counting entries (`ls /proc/<pid>/fd | wc -l`) and watching that count over time is how you catch a leak in progress — a connection pool that never closes its sockets, a logger that reopens the same file every write instead of holding one handle. And checking the limit that's *actually enforced right now*, not what a config file claims, is one `cat` away:

```
$ cat /proc/4821/limits | grep -i "open files"
Max open files            1024                 4096                 files
```

Soft 1024, hard 4096 — that's the number governing this process right now, no matter what a fresh shell's `ulimit -n` reports elsewhere.

`lsof` is the other tool for this: it enumerates every fd for every process system-wide (or filtered to one process, one file, one port), which is how you answer "what does this process actually have open" during a real leak hunt, or "who is holding this port."

Fd leaks are a slow-death failure mode, and that's what makes them dangerous — the process runs fine for days, RSS looks stable, CPU is normal, and then one Thursday it silently starts refusing new connections or new file opens because it quietly ran out of tickets.

### The workflow (copy this)

```
$ ls /proc/4821/fd | wc -l
842
$ sleep 30; ls /proc/4821/fd | wc -l
917
```

A climbing count with no corresponding traffic increase is your leak, confirmed without needing `lsof` at all. Once confirmed, `ls -l /proc/<pid>/fd` (or `lsof -p <pid>`) tells you *what kind* is climbing — mostly `socket:[...]` entries means a connection pool isn't returning connections; the same regular file path repeated many times means a logger reopening on every write instead of holding a handle.

### Produce the artifact

Pick a running server process. Run `cat /proc/<pid>/limits | grep -i "open files"` and `ls /proc/<pid>/fd | wc -l`. State the soft limit, the current count, and how much headroom is left before `EMFILE`.

### Pitfalls

- Treating `EMFILE` as a disk-space error — it's purely a descriptor-table ceiling, unrelated to free disk.
- Raising `ulimit -n` in a shell and assuming the change reaches a systemd-managed service — it doesn't; the unit file's own `LimitNOFILE=` governs that process.
- Not distinguishing soft from hard limit — the soft limit is what bites you first, and it's often set far below the hard ceiling on purpose (as headroom the process can claim if it asks).

### Terms used

File descriptor, fd table, `RLIMIT_NOFILE`, soft/hard limit, `EMFILE`, `ulimit`, `LimitNOFILE`, `lsof`.

### Going deeper

[L04 — File Descriptors and Their Limits](./lessons/L04-file-descriptors-and-limits.md)

---

## Part 5 — Rung 5: The Multiplexer

**Tier:** 5 of 10
**Lesson handle:** *epoll is one doorman watching ten thousand doorbells — Node and nginx are just loops asking "who rang?"*

### Intuition

The naive way to serve many clients is one thread per connection — but threads are expensive (stack memory, context-switch overhead), and the scheduler starts choking well before you reach ten thousand of them. This is the classic **C10K problem**: how do you hold ten thousand concurrent connections without ten thousand threads? The answer the kernel provides is `epoll`: register a pile of sockets once, then ask a single question — "which of these are actually ready?" — and get back only the ones with something to do. It's one doorman standing at a panel of ten thousand doorbells, who only tells you which ones just rang, instead of ten thousand people each standing at their own door waiting.

### What's actually happening

Blocking I/O means a call like `read()` doesn't return until data is available — the calling thread is frozen the whole time. Non-blocking I/O means the same call returns immediately, either with data or with an "nothing ready yet" error, and the caller has to ask again later. Asking "is it ready yet?" in a tight loop (polling) wastes CPU; `epoll` inverts it — you *register interest* once, then block efficiently in `epoll_wait`, and the kernel wakes you the instant something in your registered set changes state.

The syscall trio underneath every event-loop server:

```c
int epfd = epoll_create1(0);

struct epoll_event ev = { .events = EPOLLIN, .data.fd = sockfd };
epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &ev);

struct epoll_event ready[64];
int n = epoll_wait(epfd, ready, 64, -1);   // blocks until at least one fd is readable
```

One `epfd` can hold registrations for thousands of `sockfd`s. `epoll_wait` blocks the calling thread — cheaply, at the kernel level, costing nothing while idle — until at least one registered fd is ready, then returns only the ready ones. This is why one nginx worker process, or one Node.js process, can hold ten thousand open connections on a single thread: it's never iterating over all ten thousand asking each one "are you ready?" — it's sleeping until the kernel taps it on the shoulder with the short list.

```mermaid
sequenceDiagram
    participant App as Event Loop
    participant Epoll as epoll instance
    participant Net as Kernel/Sockets
    App->>Epoll: epoll_ctl ADD socket
    Net->>Epoll: socket becomes readable
    App->>Epoll: epoll_wait blocks until ready
    Epoll-->>App: returns short list of ready fds
    App->>Net: read from each ready socket
    Net-->>App: data returned, handler runs
```

Node's event loop is exactly this pattern under the hood — libuv wraps `epoll` (on Linux) and the "loop" in "event loop" is a loop that calls the equivalent of `epoll_wait`, gets a batch of ready callbacks, runs them to completion, then goes back to waiting. That single fact explains the biggest Node production gotcha: because it's one thread running one loop, a CPU-heavy synchronous block of code — a huge JSON parse, a tight computational loop — occupies the *only* thread that would otherwise be calling `epoll_wait` and dispatching everyone else's callbacks. Every other connection stalls simultaneously, not just the slow one, because there's no other thread to serve them while the loop is busy.

**Level-triggered** epoll (the default) keeps reporting a fd as ready on every `epoll_wait` call until you've actually drained it — forgiving if your code doesn't read everything available in one pass. **Edge-triggered** only reports the transition to ready once; miss reading everything and you'll never be told again until *more* data arrives, so edge-triggered code must loop reading until it gets an "would block" result every single time.

The listen backlog and accept queue are the other half of this story: incoming connections queue in the kernel before your `accept()` call ever picks them up, and if your app's loop is blocked (by that same CPU-heavy work) the accept queue fills and starts dropping or refusing new connections before your code even sees them — a symptom you diagnose with `ss` (Rung 9).

### The workflow (copy this)

There's no single command that "shows you epoll" the way `ps` shows processes, but you can see its effect: `ss -tan` shows connection counts far beyond what a thread-per-connection model could sustain on one box, and `strace -e epoll_wait -p <pid>` (used sparingly, Rung 9 flags the overhead) shows the loop actually blocking and waking.

```
$ ss -s
Total: 10482 (kernel 0)
TCP:   9931 (estab 9812, closed 40, orphaned 0, timewait 39)
```

Nearly ten thousand established TCP connections on a single-worker process is the epoll story made visible — no thread-per-connection model gets you here.

### Produce the artifact

Explain, in two or three sentences and your own words, why a CPU-heavy synchronous computation in one Node.js request handler stalls *every other* connection on that process, tracing the explanation back to the fact that there is one event loop calling one `epoll_wait`.

### Pitfalls

- Assuming more connections automatically means more threads — under epoll, connection count and thread count are decoupled entirely.
- Forgetting that CPU-bound work still blocks the whole loop — epoll solves I/O-wait concurrency, not CPU concurrency; a hot loop needs a worker thread or process, not a bigger epoll set.
- Mixing up level-triggered and edge-triggered — edge-triggered code that doesn't loop until "would block" will silently miss data forever.

### Terms used

Blocking/non-blocking I/O, C10K, `epoll_create`/`epoll_ctl`/`epoll_wait`, level-triggered vs edge-triggered, event loop, libuv, listen backlog, accept queue.

### Going deeper

[L05 — epoll and the Event Loops](./lessons/L05-epoll-and-event-loops.md)

---

## Part 6 — Rung 6: The Memory Realist

**Tier:** 6 of 10
**Lesson handle:** *Linux hoards free RAM as cache on purpose — unused memory is wasted memory, and "available" is the only number that tells the truth.*

### Intuition

Linux treats unused RAM as a waste of a resource, not a safety margin, so it aggressively fills "free" memory with page cache — copies of recently-read disk blocks, kept around so the next read is instant instead of hitting the disk again. That's why `free -h` on a healthy, long-running box almost always shows a tiny "free" number and a huge "buff/cache" number — it isn't leaking, it's being frugal on your behalf. The number that tells the truth about how much memory a new process could actually get is `available`, not `free`.

### What's actually happening

Same box, two readings, and only one of them should make you nervous:

```
$ free -h
              total        used        free      shared  buff/cache   available
Mem:           15Gi       2.1Gi       412Mi       128Mi        13Gi        12Gi
```

"free" says 412Mi and looks like an emergency. "available" says 12Gi, because almost all of that 13Gi in buff/cache is *reclaimable on demand* — the kernel will happily evict cache pages the instant a process actually needs the RAM for something else. `available` is the kernel's own estimate of what a new allocation could get without swapping; it's the column to actually watch.

Virtual memory size (`VmSize` / VIRT) and resident set size (`VmRSS` / RSS) are a different axis entirely. VIRT is the total address space a process has *mapped* — which can include memory it's reserved but never touched, shared libraries counted once per process even though physically resident once, and memory-mapped files. RSS is what's actually resident in physical RAM right now. A JVM or Node process showing "30GB VIRT" is very often completely fine — that's address space reservation, not RAM consumption; RSS is the number that matters for "is this process actually using that much memory."

Page faults are how the kernel discovers a process touched memory it hadn't backed with a physical page yet. A **minor fault** is cheap — the page exists somewhere accessible (already in cache, or a shared library another process already mapped) and the kernel just wires up the mapping. A **major fault** means the kernel has to go to disk (or swap) to satisfy it — orders of magnitude slower, and a storm of major faults is a real performance event, not a rounding error.

**Overcommit** is the reason the OOM killer exists at all: Linux, by default, lets processes allocate more virtual memory than physically exists, on the bet that most allocated memory is never fully touched (sparse arrays, over-provisioned heaps). That bet mostly pays off — but when enough processes actually *do* touch what they allocated and physical RAM plus swap genuinely runs out, something has to die, because the kernel promised memory it can't deliver. The **OOM killer** picks a victim (weighted by `oom_score`, which factors in memory usage and an adjustable `oom_score_adj` you can tune per-process to protect or sacrifice specific services) and kills it outright. Its verdict is always recorded, never silent:

```
$ dmesg | grep -i "killed process"
[123456.789] Out of memory: Killed process 4821 (node) total-vm:2048000kB, anon-rss:1523200kB, oom_score_adj:0
```

**Swap** is the honest production tradeoff: it turns an instant OOM kill into a graceful-but-brutal slowdown, because swapping a working set in and out of disk is orders of magnitude slower than RAM. Some shops run zero swap on purpose (fail fast and loud via OOM kill rather than degrade silently into a swap-thrashing crawl); others run a small swap as a shock absorber for brief spikes. Neither is universally right — it's a call you make deliberately and can defend, not a default you leave unexamined. **Swappiness** is the kernel tunable that controls how eagerly it reclaims page cache versus swaps out anonymous (process) memory — low swappiness favors keeping processes fully resident and dropping cache first.

### The workflow (copy this)

```
$ free -h
$ cat /proc/meminfo | grep -E "^(MemFree|MemAvailable|Cached):"
$ dmesg -T | grep -i "killed process"
$ cat /proc/4821/oom_score
$ cat /proc/4821/oom_score_adj
```

If `dmesg` shows a kill and you weren't watching for it live, that log line is often the *only* forensic evidence — which is why persisting and shipping kernel logs off-box before an incident (not during) is the move that pays rent later.

### Produce the artifact

Run `free -h` on any box. State the `available` number, not the `free` number, and explain in one sentence why the gap between them is not a problem.

### Pitfalls

- Alerting on low "free" memory instead of low "available" — this is the single most common false-alarm memory metric in production monitoring.
- Reading a large VIRT number as a memory emergency without checking RSS.
- Assuming swap is always bad or always good — it's a tradeoff between "die fast and loud" and "slow down and maybe recover," and the right answer depends on the workload.

### Terms used

Page cache, `available` vs `free`, RSS vs VIRT, minor/major page fault, overcommit, OOM killer, `oom_score`/`oom_score_adj`, swap, swappiness.

### Going deeper

[L06 — Memory in Production](./lessons/L06-memory-in-production.md)

---

## Part 7 — Rung 7: The Graceful Operator

**Tier:** 7 of 10
**Lesson handle:** *SIGTERM is "last call, finish your drink"; SIGKILL is the lights coming on — write servers that leave politely at last call.*

### Intuition

Signals are the kernel's way of tapping a process on the shoulder without going through its normal input channels. Most signals are requests a process can choose to handle, ignore, or let hit its default behavior — SIGTERM says "please wrap up," and a well-written server catches it, stops taking new work, finishes what's in flight, and exits cleanly. SIGKILL is different in kind, not just degree: it can never be caught, blocked, or ignored, because the kernel doesn't deliver it to the process at all — it tears the process down directly. That's "last call, finish your drink" versus "the lights just came on and everyone's leaving whether they're done or not."

### What's actually happening

The signals that matter most in production: **SIGTERM** (the default, catchable, "please stop"), **SIGINT** (what Ctrl-C sends, also catchable), **SIGHUP** (historically "your terminal hung up," now widely repurposed by daemons to mean "reload your config"), and **SIGKILL**/**SIGSTOP**, the two that are uncatchable by design — the kernel guarantees these always work, precisely so there's always a way to force a process to stop no matter how broken its signal handling is.

The graceful shutdown sequence a well-written server implements on SIGTERM: stop accepting new connections, let in-flight requests finish, release held resources, exit. The orchestrator (systemd, a container runtime, an autoscaler) gives a **grace period** after sending SIGTERM — if the process hasn't exited by the deadline, it escalates to SIGKILL, which cannot be refused.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Draining: SIGTERM received<br/>stop accepting new work
    Draining --> Exited: in-flight work finishes<br/>release, exit 0
    Draining --> Killed: grace period expires<br/>SIGKILL, cannot be caught
    Exited --> [*]
    Killed --> [*]
```

A process is in exactly one of these states at a time — the grace period is the *only* window where the process controls its own exit; miss it, and the kernel decides for you.

The code that makes the "Exited" branch possible instead of every deploy ending in the "Killed" branch:

```javascript
server.on('request', handleRequest);

process.on('SIGTERM', () => {
  server.close(() => process.exit(0)); // stop accepting, drain in-flight, then exit
});
```

`server.close()` stops accepting *new* connections but lets already-open ones finish; the callback fires once every in-flight connection has closed, and only then does the process actually exit. Skip this handler entirely and Node's default SIGTERM disposition just kills the process on the spot, dropping every in-flight request mid-response — turning every routine deploy into a burst of failed requests.

A **D-state** process ignoring even SIGKILL isn't a signal-handling failure — it's not running any of its own code to ignore anything. It's parked inside a kernel syscall (usually blocked on I/O), and the kernel won't deliver *any* signal, including SIGKILL, until that syscall returns or the underlying resource unblocks. This is the sharpest edge case in the whole signal story: a process can be in an unkillable state through no fault of its own signal handlers.

Containers surface a distinct trap: **PID 1**. Outside a container, PID 1 is `init` (or systemd), which has decades of correct default signal handling and automatically reaps zombie children. Inside a container, whatever command you named as the entrypoint *becomes* PID 1 — and most ordinary programs were never written expecting to be PID 1, so the kernel's default signal dispositions for it behave differently (some signals that would normally have a default action are ignored for PID 1 unless the process explicitly installs a handler), and nothing automatically reaps orphaned/zombie children the way a real init does. The fix is either an explicit signal handler in the app (as above) or a minimal init shim as the actual entrypoint that forwards signals to the real process and reaps zombies on its behalf.

### The workflow (copy this)

```
$ kill -TERM 4821
$ ps -o pid,stat,cmd -p 4821          # watch it transition, or vanish
$ ps -o pid,stat,cmd -p 4821          # still there past the grace period?
$ kill -KILL 4821                     # escalate manually if it's hung, not just slow
```

If a process refuses to die under repeated SIGTERM and checking its state shows `D`, stop sending signals — none will be delivered until whatever it's blocked on in the kernel resolves. Go find the stuck I/O instead (Rung 9).

### Produce the artifact

Find (or write) a small server's shutdown code and check: does it register a SIGTERM handler? Does that handler stop accepting new work *before* it exits, or does it exit immediately and let in-flight requests drop? Note which behavior you found.

### Pitfalls

- Reaching for SIGKILL by default because it "always works" — it also always drops in-flight work; SIGTERM first, SIGKILL only after the grace period, every time.
- Assuming a container entrypoint that isn't a real init will handle signals and reap zombies the way a normal PID 1 does — it won't, unless it was written to.
- Treating an unresponsive-to-SIGKILL process as a signal bug rather than checking `ps` state for `D` first.

### Terms used

SIGTERM, SIGINT, SIGHUP, SIGKILL, SIGSTOP, catchable vs uncatchable, default disposition, grace period, D-state signal immunity, PID 1 problem, init shim.

### Going deeper

[L07 — Signals and Graceful Shutdown](./lessons/L07-signals-and-graceful-shutdown.md)

---

## Part 8 — Rung 8: The Container Warden

**Tier:** 8 of 10
**Lesson handle:** *A container isn't a smaller computer — it's the same computer with your process on a strict allowance, and the kernel is the accountant.*

### Intuition

A "container" has no hardware boundary at all — there's no smaller virtual machine underneath it. It's the same kernel, the same physical CPUs and RAM, with two kernel features doing all the work: **namespaces** (which control what a process can *see* — its own PID tree, its own network stack, its own filesystem view) and **cgroups** (which control what a process can *use* — a strict allowance of CPU, memory, I/O, enforced by the kernel like an accountant with a ledger, not a hypervisor with a wall).

### What's actually happening

**cgroups v2** organizes this allowance as a unified hierarchy of directories under `/sys/fs/cgroup/`, with controllers for `cpu`, `memory`, `io`, and `pids`, each exposing plain files you can read and, at the right layer, write. These aren't abstractions describing a limit — they're the literal enforcement mechanism:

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

`memory.max` of 536870912 bytes is a hard 512MiB ceiling. `cpu.max` reading "50000 100000" means 50ms of CPU time allowed per 100ms period — a hard half-core quota, enforced by throttling, not by killing. `memory.events` is the forensic record: `high 12` means the process crossed a soft throttle-and-reclaim threshold twelve times, `max 3` means it hit the hard ceiling three times, and `oom_kill 1` is the smoking gun — the *cgroup*, not the host kernel's global OOM killer, pulled the trigger and killed a process inside it. That distinction matters at 3am: a host-level OOM kill and a cgroup-level OOM kill both end with the same `dmesg`-visible outcome and the same exit code 137 on the container, but they mean different things about whether the *host* or just *this container's allowance* was the constraint.

```mermaid
flowchart TD
    A["Process allocates memory"] --> B{"Under memory.max?"}
    B -->|yes| A
    B -->|no| C["Reclaim pressure kicks in<br/>kernel reclaims cache, evicts pages"]
    C --> D{"Reclaim frees enough?"}
    D -->|yes| A
    D -->|no| E["Cgroup OOM kill<br/>exit 137, recorded in memory.events"]
```

Hitting the limit doesn't kill you instantly — reclaim is tried first, and only reclaim's *failure* ends in the OOM kill. This is why memory pressure often shows up as a slowdown (heavy reclaim, cache thrashing) well before an actual kill, if you're watching for it.

CPU is a different failure mode entirely: exceeding `cpu.max` doesn't kill anything, it **throttles** — the process is simply denied CPU time for the remainder of the period once it's burned its quota, then resumes next period. `cpu.stat` records throttle counts and total throttled time. The symptom pair every container operator needs to be able to tell apart at a glance: **OOMKilled (exit 137, dead)** versus **CPU throttled (slow, alive, and `cpu.stat` shows why)**. They look similar from a dashboard ("the pod is unhealthy") and are diagnosed in completely different files.

**PSI** (pressure stall information) goes a step further than usage counters — it reports the *percentage of time* tasks in the cgroup spent stalled waiting for a resource (CPU, memory, or I/O), which is the difference between "usage looks near the limit" and "this container is actively, measurably stalling right now." Usage graphs can look fine right up until the moment reclaim or throttling starts biting; PSI is the earlier, honest signal.

The last trap is subtler and bites at the application layer: a runtime that autosizes itself off host information — a JVM sizing its heap off total host RAM, a thread pool sizing itself off `nproc`'s view of host CPU count — can badly over-provision inside a container whose actual cgroup allowance is a fraction of the host. The runtime thinks it has 64GB and 32 cores; the cgroup gives it 512MB and half a core; the mismatch shows up as constant OOM kills or brutal throttling that looks inexplicable until you check what the runtime *thought* it had versus what the cgroup actually enforces.

### The workflow (copy this)

```
$ cat /sys/fs/cgroup/mygroup/memory.max
$ cat /sys/fs/cgroup/mygroup/memory.current
$ cat /sys/fs/cgroup/mygroup/memory.events
$ cat /sys/fs/cgroup/mygroup/cpu.max
$ cat /sys/fs/cgroup/mygroup/cpu.stat
```

An `oom_kill` counter incrementing in `memory.events` between two reads is definitive: the cgroup killed something, full stop, no need to guess whether it was memory pressure or something else. A climbing `nr_throttled` / `throttled_usec` in `cpu.stat` between two reads is the CPU-side equivalent — the container is alive but being denied cycles.

### Produce the artifact

If you have access to a container or systemd-managed cgroup, find its cgroup path (often visible via `cat /proc/<pid>/cgroup` for a process inside it) and read `memory.max`, `memory.events`, and `cpu.max`. State the memory ceiling in human units and whether `oom_kill` has ever incremented.

### Pitfalls

- Treating a container's reported CPU count or memory total (from inside, via generic host-facing tools) as trustworthy — an unaware tool reports the *host's* numbers, not the cgroup allowance, unless it's specifically cgroup-aware.
- Confusing OOMKilled and throttled — one is dead (exit 137, check `memory.events`), one is alive-but-slow (check `cpu.stat`), and treating a throttled container as dead (or vice versa) sends you down the wrong runbook.
- Letting a runtime autosize heaps/thread pools off host stats instead of pinning them to the actual cgroup limit at deploy time.

### Terms used

cgroups v2, namespaces, controllers (`cpu`, `memory`, `io`, `pids`), `memory.max`, `memory.events`, `cpu.max`, `cpu.stat`, PSI, exit 137, cgroup OOM kill vs host OOM kill.

### Going deeper

[L08 — cgroups v2 and How Containers Limit Resources](./lessons/L08-cgroups-and-containers.md)

---

## Part 9 — Rung 9: The Incident Responder

**Tier:** 9 of 10
**Lesson handle:** *Tools don't find problems — questions do; every command you type should be an experiment with a predicted answer.*

### Intuition

At 3am with a vague "the service is slow" page, the failure mode isn't lack of tools — it's tool-hopping: running `strace`, then `iostat`, then `perf`, in no particular order, hoping something looks wrong. The staff-engineer method is the opposite: form a question, predict what a specific tool would show if your hypothesis is right, run it, and either the prediction holds (narrow further) or it doesn't (the hypothesis was wrong, form a new one). Every command is an experiment, never a fishing expedition.

### What's actually happening

**USE** — utilization, saturation, errors — is the sweep that structures the first minute of any vague incident: for each resource (CPU, memory, disk, network), is it *utilized* (busy doing work), *saturated* (work is queuing because it can't keep up), or throwing *errors*? This turns "the service is slow" into a short, ordered checklist instead of an open-ended search.

The tool belt, and specifically what each one's output actually tells you (not just what it prints):

- **`top`/`htop`** — read the *header* first: the CPU-state line places you in one of three worlds (`%us` high = your code is the bottleneck; `%wa` high = disk, not compute; `%id` high alongside a high load average = D-state pileup, not CPU pressure at all) before you even look at the process list.
- **`ps`** — snapshot of who's running and in what state; the fastest way to confirm or rule out a D-state pileup or hunt zombies.
- **`strace`** — attaches to a *single* process and shows every syscall it makes, with the last syscall before a hang usually *being* the answer. Heavy overhead (can slow a process by an order of magnitude by stopping it on every syscall) — last resort, bounded window, never left attached to a hot production path.
- **`lsof`** — every fd a process holds; the tool for fd-leak forensics and the "disk full but `du` shows nothing" mystery (a deleted-but-still-open file keeps its blocks allocated until the fd closes).
- **`ss`** — socket states straight from the kernel: full accept queue = app not calling accept fast enough; `CLOSE-WAIT` pile = app leaking sockets; `TIME-WAIT` wall = connection churn; rising retransmits = real packet loss. Each state names a different layer and a different owner.
- **`iostat`** — separates "disk busy" from "disk actually saturated." High utilization with low **await** (average time a request waits) is fine — the device is working but not backed up. Rising await is the real saturation signal.

```
$ ss -tan
State      Recv-Q Send-Q Local Address:Port   Peer Address:Port
LISTEN     412    511    0.0.0.0:8080         0.0.0.0:*
CLOSE-WAIT 0      0      10.0.0.5:8080        10.0.0.9:51422
TIME-WAIT  0      0      10.0.0.5:8080        10.0.0.7:59310
```

Recv-Q of 412 against a 511 backlog on the `LISTEN` line is the accept queue nearly full — the app isn't calling `accept()` fast enough, which is an application-layer stall (probably a blocked event loop, Rung 5), not a network problem, even though `ss` is the tool that revealed it.

The escalation ladder, matched to overhead and resolution: counters (`/proc`, `top`) are cheap and broad; `strace` and `perf` are expensive and surgical. A staff engineer climbs down that ladder only as the question sharpens — cheap tools first, always, and the sharp tools only once cheap tools have narrowed the question to something specific enough to justify the overhead.

```mermaid
flowchart TD
    A["Vague report -- service is slow"] --> B["Form a question first"]
    B --> C{"Which resource is suspect?"}
    C -->|CPU| D["top -- check us/sy/wa/id"]
    C -->|Memory| E["free -h -- check available"]
    C -->|Disk| F["iostat -- check await"]
    C -->|Network| G["ss -- check socket states"]
    D --> H["Confirm or reject the hypothesis"]
    E --> H
    F --> H
    G --> H
    H --> I{"Confirmed?"}
    I -->|yes| J["Drill down with strace or perf"]
    I -->|no| B
```

Correlating across layers instead of tool-hopping means, concretely: `iostat` await rising *together with* application p99 latency is disk saturation, confirmed by two independent signals agreeing; `iostat` calm while app latency rises exonerates the disk and sends you elsewhere. One correlation like that ends more "is it the database or the disk" arguments than any dashboard.

### The workflow (copy this)

The four situations that come up constantly, and the *first* reach for each:

- **"Box is slow, don't know why."** `top` first — the header row places you in CPU-bound, I/O-bound, or high-load-but-idle before touching anything sharper.
- **"Process is wedged, logs say nothing."** `ps` first to confirm state. **D** → go straight to `iostat` and the mount; even SIGKILL won't move it. **R** but unproductive → *now* `strace` earns its overhead.
- **"Connections hanging or piling up."** `ss` first — the socket state names the layer and the owner before you ever open `strace` or a packet capture.
- **"Something vanished, exit 137."** `dmesg`/journal first — the kernel already recorded its own verdict; read the confession before theorizing.

### Produce the artifact

Take any real or hypothetical "the service is slow" report. Write the USE-style sweep you'd run — one line per resource (CPU, memory, disk, network), naming the exact tool and the exact number you'd check first for each — before running a single command.

### Pitfalls

- Reaching for `strace` or `perf` first because they feel thorough — they're the most expensive tools in the belt and should be last, once cheap tools have narrowed the question.
- Running a command without first stating what result would confirm versus refute your hypothesis — that's tool-hopping wearing the costume of debugging.
- Treating one tool's output as the full picture instead of correlating across layers (app latency, disk await, cgroup pressure) to confirm a theory independently.

### Terms used

USE method (utilization/saturation/errors), `top`/`ps`/`strace`/`lsof`/`ss`/`iostat`, accept queue, `TIME-WAIT`/`CLOSE-WAIT`, await, tool escalation ladder.

### Going deeper

[L09 — The 3am Tool Belt](./lessons/L09-the-3am-tool-belt.md)

---

## Part 10 — Rung 10: The Systems Profiler

**Tier:** 10 of 10
**Lesson handle:** *A flame graph is a census of where the CPU actually lives — profile before you optimize, or you're renovating rooms nobody enters.*

### Intuition

Once triage (Rung 9) has already proven a bottleneck is on-CPU — high `%us`, no obvious D-state pileup, no disk saturation — the next question isn't "which function is slow," it's "where does the CPU actually spend its time, in aggregate, across the whole call graph." Profiling is a census, not a guess: instead of reading source code and intuiting what's expensive, you sample the running program thousands of times and let the data tell you which rooms of the house are actually crowded.

### What's actually happening

`perf record` is a **sampling** profiler: it periodically interrupts the CPU (many times per second) and snapshots the call stack at that instant. This is fundamentally different from **tracing** (like `strace`), which intercepts and logs *every* event — sampling costs far less overhead precisely because it only looks occasionally, at the cost of statistical rather than complete coverage. Aggregate millions of these samples across a running program and a **flame graph** renders where the CPU actually lived.

Reading a flame graph correctly requires overriding your eye's natural instinct: **width is time-on-CPU**, and **height is only call depth**. The widest plateaus, wherever they sit in the stack, are the hot spots — that's where optimization pays. A tall, thin tower is a deep call chain that might cost almost nothing in aggregate time; it's dramatic-looking and usually irrelevant. The disciplined read is: scan for the widest boxes first, ignore height as a signal of importance entirely.

```mermaid
flowchart LR
    A["perf record samples call stacks<br/>many times per second"] --> B["Aggregate millions of samples"]
    B --> C["Render flame graph"]
    C --> D["Width = time on-CPU<br/>Wide plateau = hot spot"]
    C --> E["Height = call depth only<br/>Tall tower = deep but often cheap"]
```

Choosing the observation layer is itself the skill, and it's a deliberate tradeoff between overhead and resolution: system-wide counters and `top` are cheapest and coarsest; `/proc` sampling gives you per-process rates; `strace` gives you exact syscalls at brutal overhead; `perf` gives you the full call-stack picture at moderate overhead when used for a bounded window. Each layer has a blind spot the layer above it can't see, and knowing the blind spot matters as much as knowing the tool:

- **Counters/`top`** can't see *why* — only that pressure exists somewhere.
- **`/proc`** is a point-in-time read with no built-in history; you supply the sampling.
- **`strace`** sees every syscall but is blind to what happens *between* syscalls (pure computation) and its overhead can itself change the timing of what you're observing.
- **`perf`**'s standard flame graph is **on-CPU only** by default — it is fundamentally blind to time spent *off* CPU: blocked on I/O, waiting on a lock, or sleeping. A process that's slow because it's *waiting*, not computing, produces a flame graph that looks nearly empty — and that emptiness, read correctly, *is* the finding. It means the bottleneck is off-CPU, and the fix is an off-CPU analysis technique, not more `perf record` of on-CPU stacks.

The judgment call this rung is really about: when a flame graph's dominant plateau sits *inside the kernel* — lock contention, memory reclaim, raw syscall overhead — the fix is architectural (batch the syscalls, change the data structure, reduce lock contention), not a micro-optimization of application code. Recognizing a kernel-side plateau is what tells a staff engineer to stop tuning a function and start rethinking the design. And sometimes the honest verdict, after profiling and cross-layer diagnosis (app, kernel, cgroup, disk all checked and none of them the culprit) is that there's no code fix at all — the answer is more capacity, a different architecture, or "this box is fine, the problem is somewhere else in the system."

### The workflow (copy this)

```
$ perf record -F 99 -p 4821 -g -- sleep 30
$ perf script > out.perf
```

That's the raw sampling step — 99 samples per second, with call-graph (`-g`) capture, for 30 seconds, on PID 4821. The `out.perf` output is what a flame-graph generation step (outside the scope of what to fabricate here — use whatever your organization's standard flame-graph tooling is) folds into the visual plateaus you read by width. The discipline that matters more than the exact command is the sequence: triage confirms on-CPU first, *then* you profile, *then* you read by width, *then* you decide whether the fix is code, architecture, or capacity.

### Produce the artifact

Describe, from memory and in your own words, what it would mean if you profiled a slow service with `perf` and the resulting flame graph came back looking nearly empty despite the service clearly being slow in production. Name the actual bottleneck category that finding points to, and what kind of analysis you'd reach for next instead.

### Pitfalls

- Profiling before triage has confirmed the bottleneck is on-CPU — a flame graph run against an I/O-bound problem wastes the exercise and can mislead you into "optimizing" code that was never the bottleneck.
- Reading flame graph height as importance — tall towers draw the eye, but width is the only axis that measures cost.
- Not recognizing an empty-looking flame graph as a positive finding (off-CPU time) rather than a failed profiling attempt.
- Micro-optimizing application code when the wide plateau is actually inside the kernel — the fix there is architectural, and no amount of app-level tuning touches it.

### Terms used

`perf record`, sampling vs tracing, flame graph, width vs height, on-CPU vs off-CPU analysis, observation-layer overhead/resolution tradeoff, cross-layer diagnosis.

### Going deeper

[L10 — perf, Flame Graphs, and Judgment](./lessons/L10-perf-flamegraphs-and-judgment.md)

---

## Where to go from here

That's the whole ladder — ten rungs from a PID's first heartbeat to a flame graph's widest plateau. The two companion files that make this ladder actionable in the moment: [rubric.md](./rubric.md) to self-place before you climb, and [tools.md](./tools.md), which reframes every tool above around the question it answers rather than the flags it takes — the instrument panel this mini-course assumes you'll eventually carry into a real incident.
