# Linux Production Internals: Tools

> The staff engineer's instrument panel for interrogating a live box — what each tool actually tells you, how to use it past the tutorial, the one power move, and the blind spot that will burn you if you trust it too far.

The [concepts guide](./concepts.md) climbs the ladder from "what's a PID" to reading flame graphs. This guide is the other half of that education: the instruments. A tool is only as good as the question you bring to it (Rung 9's whole thesis), so every entry below is framed as *what question does this answer* — not *what does this command print*. When you can name the question first, the tool stops being a magic incantation and becomes an experiment with a predicted result.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| `top` / `htop` | Where is the pressure right now — CPU, memory, or a specific process? | First 30 seconds of any "the box is slow" page. The USE sweep starts here. |
| `/proc/<pid>/` | What is *this* process actually doing, holding, and limited to? | When a tool lies, is missing, or you need ground truth the tools are summarizing. |
| `ps` | Who is running, in what state (R/S/D/Z), and how long? | Snapshot of the process table; hunting D-state and zombies; scripting over PIDs. |
| `ss` | What is the network stack's state — connections, backlogs, retransmits, TIME_WAIT? | "Connections hang / refused / pile up." The socket-layer truth. |
| `lsof` | What files, sockets, and fds is this process holding open? | Fd-leak hunts, "deleted but disk still full," "who has this port/file." |
| `strace` | What syscall is the process stuck in or failing on? | A process is wedged or erroring and the logs say nothing. Last resort — heavy. |
| `iostat` | Is the disk busy, or actually saturated? | Suspected I/O bottleneck; separating "working hard" from "can't keep up." |
| `dmesg` / journal | What has the kernel itself decided — OOM kills, throttling, hardware errors? | Any unexplained death (exit 137), reboot, or "it just vanished." |
| `free` / `/proc/meminfo` | How much memory is *actually* available, not just "free"? | Memory-pressure triage; reading past the cache illusion. |
| cgroup files (`memory.*`, `cpu.*`, PSI) | Is the *container's* allowance the constraint, not the host? | Anything in a container/k8s pod behaving worse than the host metrics suggest. |
| `perf` + flame graphs | Where does the CPU actually live across app and kernel? | After triage narrows it to CPU: profile before you optimize. |

Read that table top-to-bottom and you have the natural escalation ladder: cheap and broad at the top (`top`, `/proc`), expensive and surgical at the bottom (`strace`, `perf`). A staff engineer climbs *down* it only as the question sharpens.

---

## Core tools, deeply

### `top` / `htop` — the pressure gauge

**What it is:** a live, refreshing census of processes ordered by resource use, plus a system-wide header (load average, CPU state breakdown, memory).

**How a staff engineer actually uses it:** not by staring at the process list — by reading the *header row first*. The CPU-state line (`%us / %sy / %wa / %id`) tells you which universe you're in before you look at a single process. High `%us` (user) means your code is the bottleneck — profile it. High `%sy` (system) means syscall or kernel overhead — suspect context-switch storms, fork bombs, or a chatty syscall loop. High `%wa` (iowait) means the CPU is idle *waiting on disk* — your bottleneck is storage, not compute, and no amount of code optimization will help. High `%id` with high load average is the classic "load is D-state, not CPU" tell (see Rung 3). You decode the header, form a hypothesis, *then* drop into the process list to confirm it.

**Power move:** press to sort by the column your hypothesis predicts (memory when you suspect a leak, CPU when you suspect a hot loop) and watch the *trend* across refreshes, not the snapshot. A process climbing steadily in RSS every refresh is a leak in progress; a process pinned at 100% of one core is single-threaded and CPU-bound. `htop` adds per-core bars — one core pegged while others idle is the single-threaded signature you can see at a glance.

**Blind spot:** it cannot tell you *why* a process is in D state or *what syscall* it's stuck in — it shows you the pressure, never the cause inside the process. It also averages fast events away; a microburst that saturates a core for 200ms between refreshes is invisible here. And inside a container, an unaware `top` may report the *host's* CPU count and memory, not your cgroup allowance — the single most common way it lies (Rung 8).

### `/proc/<pid>/` — the source of truth

**What it is:** the kernel's live API rendered as a filesystem. Every process gets a directory; `top`, `ps`, and `lsof` are all just formatted reads of these files (Rung 2).

**How a staff engineer actually uses it:** when the tools disagree, are missing (stripped container image), or summarize away the detail you need. `status` gives you state, memory, and context-switch counts (voluntary vs involuntary — the ratio tells you whether a process is yielding politely or being preempted mid-work). `fd/` is a directory of symlinks — counting its entries is the fastest fd-leak check that exists, and reading the symlink targets tells you *what* is leaking (sockets? a single log file opened ten thousand times?). `limits` shows the *actual enforced* soft/hard limits for that running process — which settles "did my ulimit change even take effect" arguments in one read. `wchan` / `stack` hints at where in the kernel a D-state process is parked.

**Power move:** to catch what a leak or a stuck process is doing, read the same `/proc` file twice a few seconds apart and diff it. Fd count climbing? That's your leak, confirmed without `lsof`. Context-switch count exploding? That's your scheduler thrash. `/proc` turns a static snapshot into a rate because *you* control the sampling.

**Blind spot:** it's a point-in-time read with no history — it tells you the state *now*, never how you got here. And it requires you to know which file answers which question; it rewards the person who learned the map (Rung 2) and stonewalls everyone else.

### `ss` — the socket interrogator

**What it is:** the modern socket statistics tool — connection states, per-socket queues, timers, and TCP internals, read straight from the kernel.

**How a staff engineer actually uses it:** to distinguish the three ways "the network is broken" actually present. A pile of connections in `SYN-RECV` or a full *accept queue* means your app isn't calling accept fast enough — the listen backlog is overflowing and the kernel is dropping connections before your code ever sees them (Rung 5). A wall of `TIME-WAIT` means short-lived connection churn — usually a client not reusing connections, exhausting ephemeral ports. `CLOSE-WAIT` piling up means *your* app opened a socket and never closed it — an application bug, not a network one. Rising retransmit counters mean real packet loss between you and the peer. Each state points at a *different layer and a different owner*, and `ss` is how you tell them apart in one command.

**Power move:** watch the accept queue depth on your listening socket under load. If it's climbing toward the backlog limit, your event loop is blocked or your worker pool is starved — the fix is upstream in the app (a blocking call stalling the loop, per Rung 5), not in the kernel. This is the observation that separates "the network is slow" from "my server stopped answering the door."

**Blind spot:** it shows socket *state*, not payload or latency — it can't tell you the request was slow, only that the connection existed and in what condition. It sees your side of the conversation; the peer's behavior is inferred, never observed.

The three failure signatures side by side, straight from `ss -tan`:

```
$ ss -tan
State      Recv-Q Send-Q Local Address:Port   Peer Address:Port
LISTEN     412    511    0.0.0.0:8080         0.0.0.0:*
CLOSE-WAIT 0      0      10.0.0.5:8080        10.0.0.9:51422
TIME-WAIT  0      0      10.0.0.5:8080        10.0.0.7:59310
```

Recv-Q of 412 against a 511 backlog on the `LISTEN` line is the accept queue nearly full — the app isn't calling accept fast enough.

### `lsof` — the open-handle ledger

**What it is:** "list open files" — every fd held by every process, and since everything is a file (Rung 4), that means sockets, pipes, devices, and deleted-but-still-open files too.

**How a staff engineer actually uses it:** two signature jobs. First, fd-leak forensics — which process holds thousands of fds, and are they all the same target (a leaked connection pool, a log reopened in a loop)? Second, the "disk is full but `du` shows nothing" mystery: a process holding a *deleted* file keeps its blocks allocated until it closes the fd — `lsof` is the only tool that reveals the ghost, showing the file as deleted but still open. Also the fast answer to "what's holding port 8080" or "who has this file locked."

**Power move:** when disk usage and `du` disagree, go straight to the deleted-but-open files — that gap is almost always a process (often a logger or a crashed-but-not-reaped worker) clinging to a rotated file. Restarting or signaling that process reclaims the space instantly, no reboot needed.

**Blind spot:** it's slow and can stall on unresponsive network filesystems (it will happily hang trying to stat an NFS mount that's down). And it's a snapshot — a leak that opens and closes rapidly may not be caught in a single pass; that's when you diff `/proc/<pid>/fd` counts over time instead.

### `strace` — the syscall confession

**What it is:** a tracer that intercepts and logs every system call a process makes, with arguments and return values.

**How a staff engineer actually uses it:** as a *last resort*, on a *single* process, for a *bounded* window — never as a first move. You reach for it when a process is wedged or failing and every higher-level signal is silent: attach, watch, and the very last syscall before it hangs *is* the answer. Stuck in a `read` on a socket? It's waiting on a peer that isn't answering. Looping on a syscall returning `EMFILE`? You've hit the fd limit (Rung 4). Failing to open a config file with `ENOENT`? Your "mysterious" startup crash is a missing file in the wrong path. `strace` makes the invisible failing call visible when logs won't.

**Power move:** don't trace everything — filter to the syscall family your hypothesis predicts (the network calls, or just the file-open calls) and count them. A summary showing ten thousand `open`/`close` pairs per second is a caching bug screaming at you; you'd never spot it in the raw firehose.

**Blind spot:** the overhead is brutal — `strace` can slow a process by an order of magnitude because it stops the process on *every* syscall (Rung 9 flags this explicitly). That means two dangers: you can tip a struggling production process over the edge just by observing it, and the slowdown itself can make timing-dependent bugs disappear (a heisenbug — see the debug guide). Never leave it attached to a hot production path.

### `iostat` — the disk honesty check

**What it is:** per-device I/O statistics — throughput, request latency (await), and utilization.

**How a staff engineer actually uses it:** to answer the one question `top`'s iowait can only hint at — *is the disk busy, or actually saturated?* Utilization near 100% looks alarming but only means the device had a request in flight most of the time; a fast SSD can be "100% utilized" and still bored. The number that matters is **await** — the average time requests spend waiting. Rising await is the real saturation signal: requests are queuing because the device can't drain them fast enough. High utilization with low await is fine; low utilization with high await means something upstream is serializing your I/O.

**Power move:** correlate await with your application's p99 latency. When they rise together, your tail latency *is* disk saturation and the fix is I/O capacity or fewer/larger requests — not application code. When app latency rises but await is flat, the disk is exonerated and you look elsewhere. This one correlation ends more "is it the database or the disk" arguments than any dashboard.

**Blind spot:** it reports at the *device* level, blind to which process or which file is driving the I/O — it tells you the disk is drowning but not who's holding it under. Pair it with per-process I/O accounting or `lsof` to name the culprit.

### `perf` and flame graphs — the CPU census

**What it is:** the kernel's sampling profiler. It periodically snapshots the call stack of the CPU; aggregate millions of samples and a flame graph renders where the CPU actually spends its time (Rung 10).

**How a staff engineer actually uses it:** *after* triage has already proven the bottleneck is on-CPU (high `%us`), never as a fishing expedition. You read a flame graph by **width, not height** — width is time-on-CPU, so the widest plateaus are your hot spots regardless of how deep in the stack they sit. Height is just call depth; a tall thin tower is a deep call chain that costs nothing. The staff skill is resisting the eye's pull toward the tall dramatic towers and going straight to the fat plateaus — that's where the CPU lives, and that's the only place optimization pays.

**Power move:** when the flame graph plateau is *inside the kernel* (lock contention, memory reclaim, syscall overhead) rather than your code, the fix is architectural — reduce syscalls, batch work, change the data structure — not a faster function. Recognizing a kernel-side plateau is what tells you to stop micro-optimizing app code and rethink the design (Rung 10's judgment call).

**Blind spot:** it's an *on-CPU* profiler by default — it is blind to time spent *off* CPU (blocked on I/O, locks, or sleep). A process that's slow because it's waiting, not computing, shows up as *nothing* in a standard flame graph. If triage pointed at waiting (high iowait, D-state, blocked syscalls) and the flame graph looks empty, that emptiness *is* the finding: your problem is off-CPU, and you need off-CPU analysis, not `perf record` of on-CPU stacks.

---

## Choosing under pressure

The wrong first tool costs you ten minutes and a false trail. Here's the first reach for the situations this domain throws at you most:

- **"The box is slow / the page fired and I don't know why."** `top` first, always — read the header row (load average + CPU-state line) to place yourself in one of three worlds (CPU-bound, I/O-bound, or high-load-but-idle) *before* touching anything sharper. The header picks your next tool for you.
- **"A process is wedged / hung and logs say nothing."** `ps` to confirm the state first. If it's **D** (uninterruptible sleep), it's stuck in the kernel on I/O — go to `iostat` and the mount, and know that even SIGKILL won't move it (Rung 7). If it's **R** but doing nothing useful, *now* `strace` earns its overhead to reveal the stuck syscall.
- **"Connections are hanging, refused, or piling up."** `ss` first — the socket state names the layer and the owner: full accept queue = your app isn't accepting (blocked event loop); `CLOSE-WAIT` pile = your app leaks sockets; `TIME-WAIT` wall = connection churn; retransmits = real loss. Do not open `strace` or `tcpdump` until `ss` has told you which of these it is.
- **"Something got killed / vanished / exited 137."** `dmesg` (or the journal) first — the kernel writes its verdict there. Exit 137 is 128+9 (SIGKILL); the OOM killer records its victim and reasoning in the log (Rung 6), and a cgroup OOM records there too (Rung 8). The kernel already told you what it did; read the confession before you theorize.

The meta-rule (Rung 9): every command you type is an experiment with a *predicted* answer. If you can't say what you expect to see before you hit enter, you're tool-hopping, not debugging — stop and re-form the question.

---

## Setup that pays rent

The incident is not the time to add instrumentation. These are the things a staff engineer configures *before* the page, so that when it fires the box is already telling the truth:

- **Fix your fd limits before you hit them.** Know and set `LimitNOFILE` at every layer that enforces it — the service manager unit, the container, the login shell — because they stack and the *lowest* wins (Rung 4). An fd leak that would have bankrupted you Thursday at least gets a headroom cushion, and `/proc/<pid>/limits` lets you verify the setting actually took effect on the running process rather than trusting the config file.
- **Make the OOM killer's decisions legible.** Ensure kernel logs (`dmesg`/journal) are persisted and shipped off-box *before* the crash, because the OOM verdict and the cgroup-kill record live there and a rebooted or replaced container takes its `dmesg` to the grave with it (Rung 6, Rung 8). Tune `oom_score_adj` deliberately for processes that must survive pressure, rather than discovering the killer's priorities during the outage.
- **Instrument container pressure, not just usage.** Export the cgroup pressure signals — PSI (pressure stall information) for CPU, memory, and I/O, plus `memory.events` and `cpu.stat` throttle counts (Rung 8). Usage graphs tell you a container is *near* its limit; PSI and the throttle counters tell you it's *actively stalling*, which is the difference between "looks fine" and "silently throttled to death." CPU throttling makes a service slow, not dead — invisible unless you exported `cpu.stat` ahead of time.
- **Teach your app to read its own allowance.** Runtimes that autosize thread pools and heaps off the *host's* CPU and RAM will over-provision inside a container and get themselves OOM-killed or throttled (Rung 8's heap/thread-pool trap). Pin those sizes to the cgroup limit at deploy time — this is a config decision you make once, calmly, not a 3am discovery.
- **Give yourself an off-CPU story too.** Standard flame graphs are on-CPU only (Rung 10). If your service's pain is latency (waiting on locks, I/O, or peers), decide *before* the incident how you'll see off-CPU time, because a `perf` flame graph will show you an innocent-looking near-empty picture right when you most need the truth.
- **Write servers that leave politely.** Implement the graceful-shutdown sequence — stop accepting, drain in-flight, release, exit — and handle SIGTERM *now*, in normal development, not as an incident fix (Rung 7). A server that ignores SIGTERM turns every deploy and every autoscale event into a burst of killed in-flight requests, and in a container the PID 1 problem means default signal dispositions vanish and zombies accumulate unless you planned for an init shim.

The staff move is the same every time: the moment you *wished* you had a signal is the moment you learn to provision it before the next incident, so future-you inherits a box that answers questions instead of one you have to interrogate blind.

---

## See also

- [debug.md](./debug.md) — the debugging playbook that puts these tools in sequence.
- [concepts.md](./concepts.md) — the ten-rung ladder every tool here maps back to.
- [Operating Systems](../operating-systems/_index.md) — the theory beneath the applied box.
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — where this instrument panel plugs into on-call practice.
- [Profiling & Benchmarking](../profiling-benchmarking/_index.md) — going deeper on `perf`, sampling, and flame-graph reading.
