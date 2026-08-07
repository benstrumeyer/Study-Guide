# L10 — Reading the Machine: Synthesizing the Whole Stack

> **The machine is not opaque — it is interrogable**: every symptom you observe in a misbehaving process maps back to a specific OS mechanism you now understand, and there is a tool that exposes exactly that mechanism.

**Tier:** Master  ·  **Lesson handle:** A layer-by-layer diagnostic runbook for a misbehaving containerized service — rows of (layer / question / tool / what-confirms-it / mapped-rung) ending in a ranked root-cause table with confirming evidence for each.

---

## Intuition

Picture an emergency-room physician with a patient who arrived unconscious. The anxious intern orders every test at once — blood panel, CT scan, ECG — generating an avalanche of data before a single hypothesis exists. The experienced doctor measures pulse and blood pressure first: if stable, the most immediately lethal scenarios are ruled out. Then pupils: that one datum either points toward a neurological event or redirects her. Each instrument answers exactly one question; each answer confirms a hypothesis or kills it. The discipline is in knowing which question to ask next, not in collecting the most data fastest.

Debugging a live system is the same discipline. A container is using too much memory — should you immediately reach for strace? No, for the same reason the doctor does not start with a CT scan. First establish whether the process is actually leaking heap (RSS climbing over time), merely touching many mapped pages (high VSZ, modest RSS), or being killed by a cgroup ceiling you set too low. Each is a different root cause requiring different evidence. The skill at this rung is not new tools — you have touched most of them in earlier lessons — it is the clinical habit of forming a hypothesis first, then picking the single reading that confirms or kills it.

A Linux system records almost everything: per-process state in `/proc`, file descriptor tables, event streams you can intercept, continuous cgroup accounting. The machine is already narrating what it does; your job is to ask the right question in the right order and listen.

This lesson fuses every rung into one practice: map each tool to the rung it illuminates, translate symptoms back to the ladder, reframe containers as ordinary processes wearing two lightweight restraints (namespaces and cgroups), and build the runbook you can carry into production.

---

## What's Actually Happening

### The toolset mapped to the ladder

Every diagnostic tool is a window into one of the nine mechanisms you have already studied. Mapping tool to mechanism first prevents you from pulling up `strace` when the answer is sitting in `top`.

**top / htop — Rungs 2 and 3**

`top` and its friendlier sibling `htop` are your vital-signs monitor. The numbers that matter for diagnosis:

- **%CPU per process**: fraction of a CPU second the scheduler is awarding this process per measurement interval. Pinned near 100% on one core = CPU-bound (Rung 2). At 0% while things go wrong = blocked waiting for something.
- **%wa (iowait)** in the system-wide CPU breakdown: time the CPU sat idle while at least one process was in uninterruptible sleep waiting for I/O. High iowait shifts blame from your process to the storage or network path it is waiting on (Rungs 2 and 6).
- **RSS column**: resident set size — physical RAM pages this process actually occupies right now (Rung 3). RSS climbing steadily over hours is the fingerprint of a leak.
- **VIRT / VSZ column**: virtual address space size. Huge VSZ with modest RSS is normal for a process that mmap'd a large file but touched only part of it — it costs no physical RAM until pages are faulted in.
- **Load average**: 1/5/15-minute moving averages of processes in the run queue or uninterruptible sleep. Load 4.0 on a two-core machine means two processes are perpetually waiting; on eight cores it means half-loaded (Rung 2).
- **Swap used**: the kernel is moving cold pages to disk. Any nonzero swap on a server that should have headroom is worth investigating (Rung 3).

> **Common misconception:** Load average measures CPU utilization. It does not — it tracks run-queue depth plus uninterruptible sleepers. A system can sit at 100% CPU with load 1.0 (one busy process), or at near-0% CPU with load 30 (thirty processes stuck in `D` state waiting on a dead NFS mount).

**ps and /proc/\<pid\>/ — Rungs 1 and 3**

`ps aux` or `ps -ef` snapshots every process: PID, PPID, state letter, CPU and memory percentage, command line. The state letter is a compressed summary of Rung 2's scheduler model:

- `R` — running or on the run queue, eligible to be scheduled.
- `S` — interruptible sleep, waiting for an event (timer, network data, lock). The normal resting state for an I/O-bound server; a signal can wake it.
- `D` — uninterruptible sleep. Blocked inside a kernel syscall that cannot be interrupted — almost always a disk or NFS operation (Rungs 2 and 6). SIGTERM does nothing; SIGKILL queues but is not handled until the kernel operation completes. Sustained `D` state means the storage or filesystem path is stalled.
- `Z` — zombie. Exited, but the parent has not called `wait()` to collect the exit status (Rung 7). One or two are cosmetic; hundreds mean the parent never reaps and is leaking process-table entries.
- `T` — stopped via SIGSTOP or traced by a debugger.

`/proc/<pid>/` is a virtual filesystem the kernel synthesizes on the fly. Useful files:

- `/proc/<pid>/status` — human-readable summary: VmRSS (physical), VmSize (virtual), Threads, voluntary/nonvoluntary context switch counts.
- `/proc/<pid>/maps` — every mapped region with permissions and backing file. This is where you verify a suspicious VSZ is a legitimate large mmap rather than a runaway allocation.
- `/proc/<pid>/smaps` — maps plus per-region PSS (proportional share of shared pages) and Private_Dirty/Private_Clean breakdowns. When RSS seems wrong, smaps explains it.
- `/proc/<pid>/limits` — current rlimits, including RLIMIT_NOFILE (Rung 5).
- `/proc/<pid>/net/tcp` and `/proc/<pid>/net/tcp6` — open TCP connections (Rung 8).

**lsof and /proc/\<pid\>/fd — Rung 5**

`lsof -p <pid>` lists every open file descriptor: regular files, sockets, pipes, device files. `ls /proc/<pid>/fd | wc -l` gives the fd count faster. Compare against the limit from `/proc/<pid>/limits` or `ulimit -n`. If the count is within a few hundred of the limit, EMFILE is imminent — the next `open()`, `socket()`, or `accept()` fails with "too many open files" (Rung 5). To count sockets specifically, filter on lsof's TYPE column: `lsof -p <pid> | awk '$5 ~ /IPv4|IPv6|unix|sock/' | wc -l`.

**strace — Rung 6**

`strace -p <pid>` attaches to a running process and prints every syscall: name, arguments, return value, errno. Your most powerful and most dangerous production tool. Powerful because it makes the user/kernel boundary transparent — you see exactly what the process asks the OS and what the OS answers. Dangerous because every syscall interception adds overhead; on a hot process making millions of syscalls per second, strace can slow it by an order of magnitude and cause cascading failures.

Use strace surgically: attach briefly, reproduce the symptom if possible, detach. Useful patterns:

- `strace -p <pid> -e trace=file` — only file-related syscalls: what paths are opened and whether they fail.
- `strace -p <pid> -e trace=network` — socket operations, for connection failures or hung reads.
- `strace -p <pid> -T` — adds per-syscall wall time. A `read()` taking multiple seconds is your uninterruptible-sleep explanation.
- `strace -p <pid> -c` — count mode. Attach, wait a few seconds, detach; it prints a table of syscall names, counts, and total time. This is how you find "this process calls `stat()` a million times per second on a path that doesn't exist."

**Mapping symptoms to rungs**

With tools mapped to mechanisms, here is the forward translation: observed symptom to root-cause rung.

| Symptom | Most likely rungs | First tool |
|---|---|---|
| CPU% near 100%, low iowait, no blocking | Rung 2 — CPU-bound | `top` or `perf top` |
| RSS growing steadily over hours/days | Rungs 3, 4 — heap leak | `top` RSS column, then `/proc/<pid>/smaps` |
| Many processes in `D` state, high iowait | Rungs 2, 6 — blocked in storage syscall | `iostat`, `strace -p` with `-T` |
| fd count near RLIMIT_NOFILE | Rung 5 — fd exhaustion | `lsof -p`, `/proc/<pid>/limits` |
| Hundreds of zombie processes | Rung 7 — parent not reaping | `ps aux | grep Z`, check parent with `pstree` |
| Load high but CPU% low | Rung 2 — run-queue saturation, uninterruptible sleepers | `vmstat`, `ps` state letters |
| Swap in use on a machine with free RAM | Rung 3 — memory pressure, kernel swapping cold pages | `top` swap column, `vmstat` si/so |
| Process exits with signal 9 unexpectedly | Rung 3 + container — OOM kill (cgroup limit) | `dmesg | grep -i oom`, cgroup events |
| Service won't respond to SIGTERM | Rung 7 — signal handler missing or PID 1 problem | `strace -p <pid> -e trace=signal`, `ps` state |
| "Too many open files" error in logs | Rung 5 — EMFILE | `lsof -p`, `/proc/<pid>/limits` |

### The container reframe — the final demystification

Everything above applies to any Linux process. Now we reframe containers, and the mystery evaporates.

**A Linux container is ordinary processes — Rung 1 applies completely.**

A container is not a virtual machine. No hypervisor, no second kernel, no hardware virtualization. The container runtime calls `clone()` with a set of flags, and the result is a process (or small tree) running on the same kernel as everything else on the host. All process mechanics from Rungs 1 through 9 apply without modification. The container's processes appear in the host's `ps`. Their `/proc/<pid>/` entries are readable from the host. You can `strace` them from the host.

Two kernel features make them feel isolated: **namespaces** change what the process can *see*; **cgroups** change what it can *use*.

```mermaid
graph TD
    C["Container = ordinary process(es)"] --> NS["Namespaces — restrict what it SEES"]
    C --> CG["cgroups — restrict what it USES"]
    NS --> PID["PID ns: sees itself as PID 1 (Rung 7 signal/reaping contract)"]
    NS --> MNT["Mount ns: own filesystem root"]
    NS --> NET["Network ns: own interfaces, routes, sockets (Rung 8)"]
    NS --> UTS["UTS ns: own hostname"]
    NS --> USR["User ns: UID remapping"]
    CG --> CPU["CPU quota → throttling (Rung 2)"]
    CG --> MEM["Memory limit → OOM killer (Rung 3)"]
```

**A container is a plain process behind two kernel restraints — namespaces filter its view, cgroups cap its resources; there is no VM anywhere.**

**Namespaces restrict what a process can see.**

The namespace types you encounter most in container debugging:

- **PID namespace**: the process inside sees itself as PID 1; outside it has a different PID entirely. PID 1 must handle signal reaping correctly (Rung 7) — orphaned children it fails to reap accumulate as zombies, visible in the host's `ps` with real PIDs. The signal problem: the kernel does not apply default signal actions to PID 1, so if PID 1 installs no SIGTERM handler, `docker stop`'s SIGTERM does nothing; Docker waits out its grace period, then sends SIGKILL. Many "the container won't stop" bugs are exactly this.

- **Mount namespace**: the container sees a different filesystem root (typically a layered overlay filesystem). Paths inside the container may not exist on the host at the same path. When `strace` shows `ENOENT` on a path that looks valid, check whether you are tracing from host context with a container-relative path.

- **Network namespace**: the container has its own virtual interfaces, routing table, and socket namespace, connected to the host via veth pairs. `ss` or `netstat` on the host will not show the container's internal socket addresses unless you enter its network namespace (`nsenter -n -t <pid>`). This is why `lsof` on the host for a container PID shows socket fds whose addresses look like container-internal IPs (Rung 8).

- **UTS namespace**: its own hostname — `hostname` inside a container returns the container name.

- **User namespace**: maps UIDs inside the container to different UIDs outside. Root inside may be an unprivileged UID on the host — an important security property, and a source of confusion when file permissions look different from host vs. container.

**cgroups restrict what a process can use.**

Control groups group processes and enforce resource limits on the group collectively. (The filenames below are cgroup v1; on cgroup-v2 hosts — the default on modern distros — the equivalents are `cpu.max` in place of `cpu.cfs_quota_us`/`cpu.cfs_period_us`, `memory.max` in place of `memory.limit_in_bytes`, `memory.events` for OOM counts, and `cpu.stat` reports `throttled_usec` instead of `throttled_time`. The mechanics are identical.) Two limits matter most:

- **CPU cgroup (cpu.cfs_quota_us / cpu.cfs_period_us)**: processes in the cgroup may run for `quota` microseconds out of every `period` microseconds. `--cpus 0.5` means 50,000 µs per 100,000 µs period — half a CPU. If the application needs a full CPU, it is **throttled**: run until the quota is exhausted, then suspended until the next period, even if the host has idle CPUs. From inside the container everything looks fine — wall-clock time is slow, but no errors appear. Confirming evidence: `cpu.stat` shows throttled time nonzero and growing. Many "slow in production, fast in dev" bugs are CPU throttle from a too-conservative limit. This is Rung 2 — the scheduler enforcing the quota, the process waiting in the ready queue while a CPU sits physically available.

- **Memory cgroup (memory.limit_in_bytes)**: the kernel tracks total physical memory used by all processes in the cgroup. At the limit, it invokes the **OOM killer** against a process inside the cgroup (Rung 3); the runtime reports the container as killed. Confirming evidence: `dmesg` on the host shows an out-of-memory kill line with the cgroup path and process name; on v1, `memory.oom_control` shows `oom_kill_disable` and `under_oom`. The key diagnostic question: was the limit set too low, or is the application genuinely leaking? A too-low limit shows steady memory use bumping the ceiling; a leak shows RSS climbing without bound.

**Assembling the picture**

With namespaces and cgroups understood, every container-specific symptom resolves to a rung:

| Container symptom | What's really happening | Rungs |
|---|---|---|
| Container killed with exit code 137 | OOM killer fired, cgroup memory limit hit | 3 (OOM), 3 (limit) |
| Service slow despite idle host CPUs | CPU cgroup throttle, quota exhausted | 2 (scheduler), container CPU limit |
| Container won't stop on `docker stop` | PID 1 has no SIGTERM handler, signal not delivered | 7 (signals, PID 1) |
| "Too many open files" inside container | fd limit applies per-process inside namespace | 5 (fds, RLIMIT) |
| DNS resolution fails inside container | Network namespace: container's /etc/resolv.conf differs | 8 (sockets), network namespace |
| File not found for path that "exists" | Mount namespace: path is container-relative | mount namespace |
| Zombie processes accumulating | PID 1 not reaping children | 7 (zombies, reaping) |
| Port collision errors | Two containers share network namespace (sidecar pattern) | 8 (sockets), network namespace |

### Spectrum: symptom → hypothesis → one tool → evidence → next

The discipline is not a checklist you run linearly every time. It is a decision tree you navigate based on what the current measurement says:

1. Observe a symptom (high latency, OOM, crashes, fd exhaustion, CPU spike).
2. Form a hypothesis: "I think this is X because Y."
3. Choose the one measurement that would confirm or refute it.
4. Take the measurement.
5. Confirmed → move to fix. Refuted → revise the hypothesis.

A concrete example. Your containerized HTTP service returns 500s after about four hours of uptime. Your hypothesis tree:

- **Hypothesis A: fd exhaustion.** Connections not closed, fds leaking. Measurement: `ls /proc/<pid>/fd | wc -l` vs `/proc/<pid>/limits`. Near the limit → confirmed. Fix: find the leaked fd type with `lsof -p`, trace to the code path that opens without closing.
- **Hypothesis B: OOM kill restarting the service.** The 500s are a restart loop. Measurement: `dmesg | grep -i oom` plus container restart count. OOM lines near the 500 timestamps → confirmed.
- **Hypothesis C: heap leak causing swap pressure.** Measurement: `top` RSS over time. Climbing linearly → plausible; add `/proc/<pid>/smaps` to confirm it is heap, not mapped files.

You do not run all three at once. Pick the most likely, measure, iterate.

---

## The Workflow (copy this)

This is the triage order for a misbehaving containerized service. Start at the top; branch on what you find.

```mermaid
flowchart TD
    S1["1. Process running? docker ps / ps aux"] -->|crash-looping| S6
    S1 -->|running| S2["2. Vitals: top, /proc/pid/status"]
    S2 -->|"%CPU high"| S7["7. CPU throttle check: cpu.stat"]
    S2 -->|"RSS large/growing"| S5["5. Memory detail: smaps"]
    S2 -->|"state D"| S8["8. Blocked syscall: strace -c, iostat"]
    S2 -->|"state Z"| PZ["Investigate parent: pstree"]
    S2 -->|"nothing obvious"| S3["3. Load/swap: uptime, vmstat, free"]
    S3 --> S4["4. fd count vs limit"]
    S5 --> S6["6. OOM / cgroup memory check: dmesg, memory usage vs limit"]
    S4 -->|"near limit"| FIX["Identify leak, fix, verify"]
    S6 --> FIX
    S7 --> FIX
    S8 --> FIX
```

**Vitals first, then branch: the state letter and RSS/CPU readings from Step 2 decide which deep-dive step you run — you never run them all.**

**Step 1: Establish the process is still running and get its PID.**

```
docker ps         # is the container up?
docker top <name> # pids of processes inside
# or from host:
ps aux | grep <service-name>
```

If the container is crash-looping, skip to Step 6 (check OOM) before doing anything else — a process that isn't running can't be measured.

**Step 2: CPU and memory vitals.**

```
top -b -n 1 -p <pid>      # one snapshot: %CPU, RSS, VIRT, state
cat /proc/<pid>/status    # VmRSS, VmSize, Threads, context switches
```

Look at:
- Is %CPU consistently high? → CPU-bound (Rung 2). Move to step 7 for cpu cgroup check.
- Is RSS large or growing? → heap pressure or leak (Rungs 3, 4). Move to step 5.
- Is state `D`? → uninterruptible sleep (Rungs 2, 6). Move to step 8.
- Is state `Z`? → zombie (Rung 7). Investigate parent with `pstree -p <ppid>`.

**Step 3: Load average and swap context.**

```
uptime                    # load averages
vmstat 1 5                # r (run queue), b (uninterruptible), si/so (swap in/out)
free -h                   # total, used, free, buff/cache, available
```

Load >> CPU count with low CPU utilization → run-queue congestion, probably I/O wait. Nonzero `so` (swap out) → active memory pressure.

**Step 4: File descriptors.**

```
ls /proc/<pid>/fd | wc -l           # current fd count
cat /proc/<pid>/limits | grep files # hard/soft limit
lsof -p <pid> | head -40            # sample of what's open
lsof -p <pid> | awk '$5 ~ /IPv4|IPv6|unix|sock/' | wc -l  # how many are sockets
```

If fd count > 80% of limit: imminent EMFILE. Identify the leaking fd type from `lsof` output and trace to the code path.

**Step 5: Memory detail (if RSS is suspicious).**

```
cat /proc/<pid>/smaps | grep -E "^(Size|Rss|Pss|Private_Dirty)" | \
  awk '{sum[$1]+=$2} END {for(k in sum) print k, sum[k]}' 
```

Compare Private_Dirty (pages this process owns and has modified — the true cost) to RSS. Climbing Private_Dirty is genuine heap allocation. High Pss from shared libraries is normal.

**Step 6: OOM / cgroup memory check.**

```
dmesg | grep -i "oom\|kill" | tail -20
# find the container's cgroup path:
cat /proc/<pid>/cgroup
# read the memory stats (cgroup v1 shown; on v2 use memory.current / memory.max / memory.events):
cat /sys/fs/cgroup/memory/<path>/memory.usage_in_bytes
cat /sys/fs/cgroup/memory/<path>/memory.limit_in_bytes
cat /sys/fs/cgroup/memory/<path>/memory.oom_control
```

If usage is close to the limit: the container is at its ceiling. If `dmesg` shows OOM lines: the kernel killed a process inside this cgroup. Decision: is the limit too low, or is the application leaking? Compare against the Step 5 trend.

**Step 7: CPU throttle check.**

```
# cgroup v1 shown; on v2 read cpu.max and look for throttled_usec in cpu.stat
cat /sys/fs/cgroup/cpu/<path>/cpu.stat
# look for throttled_time; if nonzero and growing, the container is CPU-throttled
cat /sys/fs/cgroup/cpu/<path>/cpu.cfs_quota_us
cat /sys/fs/cgroup/cpu/<path>/cpu.cfs_period_us
```

Throttled with a tight quota on an idle host → raise the CPU limit, or optimize the application. Throttled because the process is genuinely compute-heavy and the quota is correct → optimize or buy capacity.

**Step 8: Blocked syscall investigation (only if `D` state or very high iowait).**

```
# Brief attach — do not leave strace running on a production process
timeout 5 strace -p <pid> -c -e trace=file,network
# Review the count table for syscalls with high total time;
# for per-call wall times, a short run with -T instead of -c shows each slow call
```

A `read()` or `write()` with multi-second wall time is the uninterruptible-sleep reason. Identify the file descriptor (first argument to `read()`/`write()`) and cross-reference with `lsof -p <pid>` to find the file or socket it maps to.

**Step 9: Signal and lifecycle check (if the service won't start, stop, or keeps restarting).**

```
# Is PID 1 inside the container a shell? (won't forward signals)
docker inspect <name> --format '{{.Config.Entrypoint}}'
# Does it handle SIGTERM? Watch for signal delivery:
strace -p <pid> -e trace=signal
# Check restart count and exit codes
docker inspect <name> --format '{{.RestartCount}} {{.State.ExitCode}}'
```

Exit code 137 = killed by signal 9 (SIGKILL), typically OOM. Exit code 143 = killed by signal 15 (SIGTERM), a clean shutdown. Exit code 1 or other small numbers = the application exited itself; check application logs.

---

## Produce the Artifact

The diagnostic runbook is a table you fill in during an incident. Copy this template.

```
# Incident Diagnostic Runbook — <service name> — <date/time>

## Symptom
<One sentence: what observable behavior is wrong — errors, latency, crashes, etc.>

## Initial hypothesis
<What do you think is happening, and why?>

## Layer-by-layer findings

| Layer | Question | Tool | Result | Rung |
|-------|----------|------|--------|------|
| Process alive? | Is the container/process running? | `docker ps`, `ps aux` | [running / crash-looping / zombie] | L1 |
| CPU vitals | Is CPU high? State? | `top -b -n 1 -p <pid>` | [%CPU, state letter, load avg] | L2 |
| Swap / load | Is memory pressure forcing swapping? | `vmstat 1 5`, `free -h` | [si/so values, load avg] | L2, L3 |
| RSS trend | Is RSS growing? Large? | `top` RSS over time, `/proc/<pid>/status` VmRSS | [current RSS, trend] | L3, L4 |
| fd count | Near the fd limit? | `ls /proc/<pid>/fd \| wc -l` vs `/proc/<pid>/limits` | [count / limit] | L5 |
| cgroup memory | At memory ceiling? OOM events? | `memory.usage_in_bytes`, `dmesg \| grep oom` | [usage / limit, OOM lines] | L3, container |
| cgroup CPU | Throttled? | `cpu.stat` throttled_time | [throttled_time, trend] | L2, container |
| Blocked syscall | Stuck in a kernel call? | `strace -p <pid> -T -c` | [slow syscalls, backing file] | L6 |
| Signal handling | SIGTERM handled? PID 1 correct? | `docker inspect`, `strace -e signal` | [entrypoint, exit codes] | L7, container |

## Ranked root causes

| Rank | Hypothesis | Evidence for | Evidence against | Status |
|------|-----------|-------------|-----------------|--------|
| 1 | <e.g., cgroup memory limit too low> | <confirming data from table above> | <what doesn't fit> | [confirmed / ruled out / investigating] |
| 2 | <e.g., fd leak> | | | |
| 3 | <e.g., CPU throttle> | | | |
| 4 | <e.g., heap leak> | | | |
| 5 | <e.g., blocked I/O syscall> | | | |
| 6 | <e.g., PID 1 signal problem> | | | |

## Conclusion
<Root cause in one sentence.>

## Fix applied
<What was changed, by whom, at what time.>

## Prevention
<What observability would have caught this earlier — metric, alert, or log signal.>
```

---

## Pitfalls

**Pitfall 1: Jumping to a fix before forming a hypothesis.**
The tell: you attach strace or restart the process before checking `top` or `/proc`. This is the intern ordering the CT scan before taking a pulse — dangerous in production (strace slows hot processes) and wasteful, generating data you are not ready to interpret. Fix: state the hypothesis in one sentence before picking a tool. If you cannot, go to Step 2 of the workflow — vitals first.

**Pitfall 2: Reading "high memory" without distinguishing RSS from VSZ from cache.**
The tell: a large number in `top`, a "memory leak" conclusion, an hour chasing phantom allocations. VSZ includes all mapped but untouched pages; RSS includes file-backed pages the kernel will reclaim if needed; only Private_Dirty in `/proc/<pid>/smaps` is genuinely owned and modified by the process. Fix: RSS first, then smaps Private_Dirty. If Private_Dirty is small and RSS is large, most of the RSS is shared-library pages or page-cache-backed mappings — not a leak.

> **Common misconception:** "VIRT/VSZ is how much memory the process is using." VSZ is address-space reservation, not consumption — a process can map a 10 GB file and cost almost no physical RAM. Leaks are diagnosed from RSS trend and Private_Dirty, never from VSZ.

**Pitfall 3: Blaming the application for a cgroup limit.**
The tell: an OOM kill or CPU slowness sends you straight into profiling, caching, and rewriting hot paths — and after a day of work the behavior is identical. The actual cause: the memory limit was 256 MB and the application legitimately needs 400 MB, or the CPU quota was 0.2 cores and the service needs 0.8. Fix: check memory usage vs. limit and `cpu.stat` throttled time before touching application code. If the limit is the constraint, adjust it first and see if the symptom disappears.

**Pitfall 4: Leaving strace attached to a hot production process.**
The tell: you attach `strace -p <pid>` and the process goes from slow to unresponsive; timeouts cascade, downstream services fail. strace intercepts every syscall by suspending the process to deliver the ptrace event to the tracer — lethal on a process making hundreds of thousands of syscalls per second. Fix: use `-c` count mode, restrict with `-e trace=`, detach after a few seconds. Better: prefer eBPF-based tracing (bpftrace, bcc), which has far lower overhead. If you must strace, do it on a staging replica first.

**Pitfall 5: Assuming a container is a VM and looking for the wrong things.**
The tell: you SSH into the container expecting a separate process table, kernel, and hardware drivers; when `ps` shows only a few processes you assume the rest are "hidden in the VM," and you go hunting for disk partitions and kernel logs that belong to the host. Fix: internalize that a container is a process-view restriction, not hardware emulation. The kernel is shared. `/proc` inside the container is a filtered view of the host's `/proc`. Host-level tools (`dmesg`, `iostat`, `/sys/fs/cgroup`) are always available from the host for any container PID.

**Pitfall 6: Dismissing uninterruptible sleep as "just slow."**
The tell: several service threads in `D` state; you think "storage must be slow today" and go looking for application bugs while the `D` count climbs and the service degrades into unresponsiveness. Uninterruptible sleep means a thread is blocked inside a kernel call waiting for hardware — disk, NFS, a FUSE filesystem. No amount of application optimization fixes a stalled NFS mount. Fix: on `D` state, immediately run `iostat -x 1` for per-device wait times, check `/proc/<pid>/wchan` for the kernel function the thread waits in, and investigate the storage layer before the application layer.

**Pitfall 7: Forgetting the PID 1 signal reaping contract.**
The tell: your container runs a wrapper shell script; `docker stop` takes the full grace period (default 10 seconds) then force-kills every time, and you accept this as slow-but-expected. It is not — the application never gets a graceful shutdown, so it may not flush buffers, close connections, or drain in-flight requests. The cause: the shell script is PID 1; it receives SIGTERM but does not forward it to the child. Fix: `exec` as the last line of the entrypoint (`exec myapp "$@"`) so the application replaces the shell and becomes PID 1, receiving signals directly. Or use a container-purpose init (tini, dumb-init) that handles both signal forwarding and zombie reaping.

---

## Terms Used

- **Address space**: the range of virtual memory addresses available to a process, managed by the MMU and mapped to physical RAM in pages.
- **Blocked / sleeping state**: a process waiting for an event; interruptible sleep (`S`) can be woken by a signal; uninterruptible sleep (`D`) cannot.
- **cgroup**: a kernel mechanism that groups processes and enforces collective resource limits — CPU time, memory, I/O bandwidth.
- **Container**: a process or process tree running on a shared kernel with restricted visibility (namespaces) and constrained resources (cgroups); not a VM.
- **Context switch**: the kernel saving one process's CPU registers and loading another's, switching which process runs.
- **CPU throttling**: a cgroup enforcing a CPU quota by suspending processes once the quota is exhausted in the current period, even if CPUs are idle.
- **CPU-bound**: a process whose performance limit is CPU computation time, not waiting for I/O.
- **EMFILE**: the errno returned when a process tries to open more file descriptors than its RLIMIT_NOFILE soft limit allows.
- **epoll**: a Linux syscall interface for multiplexing readiness events across many file descriptors with O(1) event delivery.
- **errno**: a per-thread integer the kernel sets to indicate why a syscall failed (ENOENT = not found, EACCES = permission denied, EAGAIN = try again, etc.).
- **Event loop**: a programming pattern that waits on readiness events (via epoll/kqueue), dispatches handlers, and never blocks the thread on I/O.
- **File descriptor**: a small non-negative integer representing an open kernel resource (file, socket, pipe) in a process's per-process fd table.
- **Fork**: the syscall that creates a new process by duplicating the calling process; the child gets a copy-on-write address space.
- **I/O-bound**: a process whose performance limit is waiting for I/O (disk, network, pipes) rather than CPU computation.
- **iowait**: the fraction of time the CPU was idle while at least one process was in uninterruptible sleep waiting for I/O.
- **Load average**: a moving average of the number of processes that are either running or in uninterruptible sleep at any instant; a proxy for run-queue depth.
- **lsof**: a tool that lists open files (and sockets, pipes) for processes; the name means "list open files."
- **Memory leak**: a condition where allocated heap memory is never freed, causing RSS to grow without bound over time.
- **Memory limit (cgroup)**: the maximum resident physical memory the kernel allows for a cgroup; exceeding it triggers the OOM killer.
- **MMU**: the Memory Management Unit — hardware that translates virtual addresses to physical addresses using page tables.
- **Mount namespace**: a namespace that gives a process its own view of the filesystem hierarchy, isolated from the host's mounts.
- **Namespace**: a Linux kernel feature that isolates a category of resource (PIDs, mounts, network, UTS, IPC, users) so processes inside see a different view than processes outside.
- **Network namespace**: a namespace that gives a process its own network interfaces, routing table, and socket address space.
- **Observability**: the property of a system that allows its internal state to be inferred from its external outputs — logs, metrics, and traces.
- **OOM killer**: the kernel subsystem that selects and kills processes to reclaim memory when physical RAM and swap are exhausted, or when a cgroup memory limit is hit.
- **Orphan process**: a process whose parent has died; adopted by PID 1.
- **Page fault (minor/major)**: a minor fault maps an already-in-RAM page; a major fault requires loading a page from disk — far more expensive.
- **PID 1**: the first process in a PID namespace; it must handle signals carefully and reap orphaned children, or zombies accumulate.
- **PID namespace**: a namespace that gives a process tree its own PID numbering; the root of that tree appears as PID 1 within the namespace.
- **Process**: a running instance of a program with its own address space, fd table, and resource accounting.
- **ps**: a tool for listing processes and their attributes (state, PID, PPID, resource usage).
- **/proc filesystem**: a virtual filesystem the kernel synthesizes at `/proc` exposing per-process state and kernel configuration as readable files.
- **Reaping**: the act of a parent calling `wait()` or `waitpid()` to collect a child's exit status and remove it from the process table.
- **RSS (resident set size)**: the number of physical RAM pages currently mapped into a process's address space; the true current memory footprint.
- **Run queue**: the set of processes in state `R` (ready to run) waiting for a CPU; load average measures its depth.
- **Scheduler**: the kernel subsystem that decides which process runs next on each CPU core.
- **SIGKILL**: the unblockable signal that forces a process to terminate immediately; cannot be caught or ignored.
- **SIGTERM**: the polite termination signal; the default for `kill` and `docker stop`; can be caught by the process for graceful shutdown.
- **Stack**: the per-thread memory region that grows and shrinks with function calls; holds local variables, return addresses, and frame pointers.
- **strace**: a Linux tool that intercepts and prints every syscall a process makes, including arguments, return values, and errno.
- **Swap**: disk space used to store RAM pages that the kernel has evicted; accessing a swapped page requires a major page fault.
- **System call (syscall)**: the only mechanism by which user-space code crosses into kernel space to request privileged operations.
- **Thread**: a flow of execution within a process, sharing the process's address space and fd table.
- **top / htop**: interactive process monitors showing CPU%, RSS, VIRT, state, and load average for running processes.
- **Uninterruptible sleep**: process state `D`; the process is blocked inside a kernel syscall (typically I/O) that cannot be interrupted by signals until the kernel operation completes.
- **ulimit / RLIMIT_NOFILE**: the per-process limit on the number of open file descriptors.
- **Virtual memory**: the abstraction that gives each process its own address space, larger than physical RAM if necessary.
- **VSZ (virtual size)**: the total size of a process's virtual address space, including mapped but not yet touched pages; often much larger than RSS.
- **Zombie process**: a process that has exited but whose exit status has not yet been collected by its parent via `wait()`; visible in `ps` as state `Z`.

---

## Going deeper

**Read:**
- *The Linux Programming Interface* by Michael Kerrisk — the definitive reference for everything from Rung 1 through Rung 9. The chapters on `/proc` and signals pay immediate dividends.
- *Systems Performance* by Brendan Gregg — the companion to this guide for live-system analysis. Gregg's USE method (Utilization, Saturation, Errors for every resource) is the clinical hypothesis-formation framework systematized.
- The Linux kernel's own documentation at `kernel.org/doc/html/latest/` for cgroups v2, namespaces, and the OOM killer. Dense but authoritative — read the overview sections until you need more.
- The `proc(5)` and `cgroups(7)` man pages are underrated and freely available. `man 7 cgroups` explains the v1/v2 split, quota mechanics, and memory accounting clearly.

**Practice:**
- Run the runbook on a healthy service first. What does normal look like? RSS stable, throttled time zero, fd count well below limit, no `D`-state processes, load below CPU count. Recording the baseline makes anomalies obvious.
- Deliberately induce each failure mode in a test container: a program that `malloc`s in a loop without `free` and gets OOM-killed; one that opens fds without closing until EMFILE; a tight CPU quota with throttled time climbing while the host idles. Seeing the confirming evidence for a failure you caused builds the pattern recognition to spot one you didn't.
- Learn `perf stat -p <pid>` and `perf top` for CPU-bound investigation. Once `top` confirms CPU-bound, perf tells you which functions consume the cycles — bridging OS-level diagnosis into application-level optimization.
- Explore eBPF-based tooling (bpftrace scripts, bcc tools like `opensnoop`, `biolatency`, `tcpconnect`). These give strace-level visibility with production-safe overhead because they run in the kernel behind a safety verifier. This is the direction the field is moving.

**The observability gap: instrument before the incident.**

Everything in this lesson is reactive — the service is already misbehaving and you are reading the machine to find out why. The master-level insight: run this runbook while the system is healthy, to establish baselines and embed the instruments that make the next incident shorter.

Concretely: expose an application metric for heap allocation rate (Rung 4), current fd count (Rung 5), and a counter for each significant syscall failure (Rung 6). Alert below the failure point — fd count at 80% of the limit, not 100%. Add a health endpoint that reports whether the event loop is responsive (Rung 9). Set container memory and CPU limits with enough headroom to distinguish "limit is too tight" from "application is leaking" — a limit set at exactly the expected peak makes every peak look like an emergency.

The physician who arrives before the patient deteriorates orders the CT scan calmly and reads it thoroughly. The physician who arrives after cardiac arrest is doing reactive diagnostics under pressure. The tools and the ladder are the same either way — the outcome is not.

**Bridge to the full picture:**

This capstone depends on all nine rungs, and each is live in production. Rung 1 every time you read a process tree. Rung 2 in every load average and CPU%. Rung 3 every time RSS climbs. Rung 4 when a leak traces to a heap allocation path. Rung 5 when fd count approaches RLIMIT_NOFILE. Rung 6 when strace reveals the true failure at the syscall boundary. Rung 7 when a container won't stop or a zombie appears. Rung 8 when a socket or pipe is the stuck resource. Rung 9 when an event loop's latency spikes because something blocked the thread. The ladder is not a history you climbed and left behind — it is the living vocabulary of the system you are reading.

---

## Check yourself

1. A container's process shows VIRT of 12 GB but RSS of 300 MB. Is this a memory leak? What single file would you read to be sure, and which field in it?
2. `docker stop` on your service always takes the full 10-second grace period before the container dies. Walk the causal chain from entrypoint to SIGKILL, and give the one-line fix.
3. Your service is slow in production but the host's CPUs are mostly idle. Which cgroup file confirms the diagnosis, and what do you look for in it?
4. `ps` shows five of your threads in `D` state. Why won't SIGKILL clear them immediately, and what two commands do you run next?
5. A container exits with code 137. What does 137 decompose into, what is the usual cause, and where is the confirming evidence on the host?

<details><summary>Answers</summary>

1. Probably not — VIRT/VSZ is address-space reservation (e.g., a large mmap'd file), not physical memory. Read `/proc/<pid>/smaps` and look at Private_Dirty: if it is small and stable, the process does not own the memory; a leak shows Private_Dirty (and RSS) climbing over time.
2. The entrypoint is a shell script, so the shell is PID 1 inside the PID namespace. `docker stop` sends SIGTERM to PID 1; the shell neither handles nor forwards it (and the kernel does not apply default signal actions to PID 1), so nothing happens. Docker waits the grace period, then sends SIGKILL. Fix: make the app PID 1 with `exec myapp "$@"` as the script's last line, or use tini/dumb-init.
3. The container's `cpu.stat` (under `/sys/fs/cgroup/...`): throttled time (`throttled_time` on v1, `throttled_usec` on v2) nonzero and growing confirms CPU-quota throttling — the scheduler suspends the process each period once the quota is spent, even with idle host CPUs. Fix by raising the quota or optimizing.
4. `D` is uninterruptible sleep: the thread is blocked inside a kernel syscall waiting on hardware (disk/NFS/FUSE); SIGKILL queues but cannot be acted on until the kernel operation returns. Next: `iostat -x 1` for per-device wait times, and `/proc/<pid>/wchan` to see which kernel function the thread is parked in — then investigate the storage layer.
5. 137 = 128 + 9, i.e., killed by SIGKILL. The usual cause is the OOM killer firing because the cgroup memory limit was hit. Confirming evidence: `dmesg` on the host shows the OOM-kill line with the cgroup path; compare memory usage vs. limit to decide "limit too low" vs. "application leaking."

</details>

---

## TL;DR

- Debug like an ER physician: hypothesis first, then the one measurement that confirms or kills it — never all the tests at once.
- Every tool is a window into a rung: `top`/load → scheduler (R2), RSS/smaps → memory (R3-4), `lsof`/`/proc/<pid>/fd` → descriptors (R5), `strace` → syscall boundary (R6), state letters + `pstree` → lifecycle/signals (R7).
- Distinguish memory numbers: VSZ = reservation, RSS = resident, Private_Dirty = truly owned. Only a climbing RSS/Private_Dirty trend means a leak.
- Load average is run-queue depth plus `D`-state sleepers, not CPU utilization; high load + low CPU% means blocked processes, usually I/O.
- A container is an ordinary process: namespaces restrict what it sees, cgroups restrict what it uses. No VM, no second kernel — host tools work on container PIDs.
- Exit 137 = SIGKILL (usually cgroup OOM; confirm in `dmesg`). Exit 143 = SIGTERM. Slow-but-idle host = CPU throttle; confirm via throttled time in `cpu.stat`.
- Before profiling the app, check the cage: memory usage vs. limit and throttled time. A wrong limit mimics an application bug.
- `D` state = stalled kernel I/O; SIGKILL can't clear it. Check `iostat -x` and `wchan`, not application code.
- PID 1 gets no default signal actions: use `exec` in entrypoints or tini/dumb-init so SIGTERM reaches the app and zombies get reaped.
- Instrument while healthy: baseline the runbook, alert at 80% of limits, keep headroom so "limit too tight" and "app leaking" are distinguishable.
