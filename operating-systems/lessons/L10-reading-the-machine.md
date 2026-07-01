# L10 — Reading the Machine: Synthesizing the Whole Stack

> **The machine is not opaque — it is interrogable**: every symptom you observe in a misbehaving process maps back to a specific OS mechanism you now understand, and there is a tool that exposes exactly that mechanism.

**Tier:** Master  ·  **Lesson handle:** A layer-by-layer diagnostic runbook for a misbehaving containerized service — rows of (layer / question / tool / what-confirms-it / mapped-rung) ending in a ranked root-cause table with confirming evidence for each.

---

## Intuition

Picture an emergency-room physician on their first shift with a patient who arrived unconscious. The instinct of an anxious intern is to order every test at once — full blood panel, CT scan, ECG, urinalysis — generating an avalanche of data before a single hypothesis exists. The experienced doctor works differently. She measures pulse and blood pressure first: if those are stable, she has ruled out the most immediately lethal scenarios. Then she checks pupils: that one datum either points toward a neurological event or lets her move on. Then she looks at skin color and temperature. Each instrument answers exactly one question; each answer either confirms a hypothesis or kills it and redirects her to a different test. The order matters. The discipline is in knowing which question to ask next, not in collecting the most data fastest.

Debugging a live system is the same discipline. A container is using too much memory — should you immediately reach for strace? No, for the same reason the doctor does not start with a CT scan. You first establish whether the process is actually leaking heap (RSS climbing over time), whether it is just touching a lot of mapped pages (high VSZ, modest RSS), or whether the kernel's OOM mechanism is enforcing a cgroup ceiling you set too low. Each of those is a different root cause, and each requires different evidence. The skill at this rung is not learning new tools — you have touched most of them in earlier lessons — it is developing the clinical habit of forming a hypothesis first and then picking the single reading that confirms or kills it.

The good news about a Linux system is that it records almost everything. The kernel maintains per-process state in `/proc`, exposes file descriptor tables, emits event streams you can intercept, and reports cgroup accounting continuously. The machine is already narrating everything it does; your job is to ask the right question in the right order and listen.

This lesson fuses every rung into a single coherent practice. We will map each tool to the rung it illuminates, show how symptoms point back to the ladder, reframe Linux containers as ordinary processes wearing two lightweight restraints (namespaces and cgroups), and then build the runbook you can carry into production.

---

## What's Actually Happening

### The toolset mapped to the ladder

Every diagnosis tool you will use is really a window into one of the nine mechanisms you have already studied. Mapping tool to mechanism first prevents you from pulling up `strace` when the answer is sitting in `top`.

**top / htop — Rungs 2 and 3**

`top` and its friendlier sibling `htop` are your vital-signs monitor. The numbers you care about for diagnosis are:

- **%CPU per process**: fraction of a CPU second the scheduler is awarding this process in each measurement interval. A process pinned near 100% on one core is CPU-bound (Rung 2). A process at 0% while things are going wrong is blocked waiting for something.
- **%wa (iowait) in the system-wide CPU breakdown**: time the CPU spent idle while at least one process was in uninterruptible sleep waiting for I/O. High iowait shifts blame from your process to the storage or network path it is waiting on (Rungs 2 and 6).
- **RSS column**: resident set size — how many physical RAM pages this process is actually occupying right now (Rung 3). RSS climbing steadily over hours is the fingerprint of a leak.
- **VIRT / VSZ column**: virtual address space size. A huge VSZ with modest RSS is normal for a process that has mmap'd a large file but only touched part of it. Do not panic at large VSZ; it costs no physical RAM until pages are faulted in.
- **Load average**: the one-minute, five-minute, and fifteen-minute moving averages of the number of processes in the run queue or uninterruptible sleep at any instant. A load average of 4.0 on a two-core machine means two processes are perpetually waiting; on an eight-core machine it means the system is half-loaded. Load tracks run-queue depth, not CPU utilization — a system can have 100% CPU utilization and load 1.0 if only one process is running (Rung 2).
- **Swap used**: physical RAM has been exhausted and the kernel is moving cold pages to disk. Any nonzero swap on a server that should have headroom is a signal worth investigating (Rung 3).

**ps and /proc/\<pid\>/ — Rungs 1 and 3**

`ps aux` or `ps -ef` gives you a snapshot of every process: its PID, PPID, state letter, CPU and memory percentage, command line. The state letter is a compressed summary of Rung 2's scheduler model:

- `R` — running or on the run queue, eligible to be scheduled.
- `S` — interruptible sleep, waiting for an event (a timer, network data, a lock). This is the normal resting state for an I/O-bound server; a signal can wake it.
- `D` — uninterruptible sleep. The process is blocked inside a kernel syscall that cannot be interrupted — almost always waiting for a disk or NFS operation to return (Rungs 2 and 6). You cannot kill a `D`-state process with SIGTERM; SIGKILL will queue but the process will not handle it until the kernel operation completes. Sustained `D` state means something in the storage or filesystem path is stalled.
- `Z` — zombie. The process has exited but its parent has not called `wait()` to collect the exit status (Rung 7). One or two zombies are cosmetic; hundreds mean the parent is never reaping and leaking kernel process table entries.
- `T` — stopped via SIGSTOP or traced by a debugger.

`/proc/<pid>/` is a virtual filesystem the kernel synthesizes on the fly. Useful files:

- `/proc/<pid>/status` — human-readable summary: VmRSS (physical memory), VmSize (virtual), Threads (count), voluntary/nonvoluntary context switch counts.
- `/proc/<pid>/maps` — every mapped region with permissions and backing file. This is where you verify that a suspicious VSZ is a legitimate large mmap rather than a run-away allocation.
- `/proc/<pid>/smaps` — same as maps but with per-region PSS (proportional share of shared pages) and Private_Dirty/Private_Clean breakdowns. When RSS seems wrong, smaps explains it.
- `/proc/<pid>/limits` — the current rlimits for this process, including RLIMIT_NOFILE (Rung 5).
- `/proc/<pid>/net/tcp` and `/proc/<pid>/net/tcp6` — open TCP connections (Rung 8).

**lsof and /proc/\<pid\>/fd — Rung 5**

`lsof -p <pid>` lists every open file descriptor: regular files, sockets, pipes, device files. The count of lines minus one is approximately the fd count. `ls /proc/<pid>/fd | wc -l` gives the same number faster. Compare against the limit from `/proc/<pid>/limits` or `ulimit -n`. If the fd count is within a few hundred of the limit, EMFILE is imminent — the next `open()`, `socket()`, or `accept()` will fail with "too many open files" (Rung 5). `lsof -p <pid> | grep -c socket` tells you how many are sockets specifically.

**strace — Rung 6**

`strace -p <pid>` attaches to a running process and prints every syscall it makes: name, arguments, return value, and any errno. This is your most powerful and most dangerous tool for production use. It is powerful because it makes the user/kernel boundary transparent — you can see exactly what the process is asking the OS to do and what the OS is saying back. It is dangerous because every syscall interception adds overhead; on a hot process making millions of syscalls per second, strace can slow the process by an order of magnitude and cause cascading failures.

Use strace surgically: attach briefly, reproduce the symptom if possible, detach. Useful patterns:

- `strace -p <pid> -e trace=file` — only file-related syscalls, to see what paths are being opened and whether they are failing.
- `strace -p <pid> -e trace=network` — socket operations, to diagnose connection failures or hung reads.
- `strace -p <pid> -T` — adds per-syscall wall time. A `read()` that takes multiple seconds is your uninterruptible sleep explanation.
- `strace -p <pid> -c` — count mode. Attach, let it run for a few seconds, detach with Ctrl+C. Prints a table of syscall names, counts, and total time. This is how you find "this process is calling `stat()` a million times per second on a path that doesn't exist."

**Mapping symptoms to rungs**

With the tools mapped to mechanisms, here is the forward translation: observed symptom to root cause rung.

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
| Service won't respond to SIGTERM | Rung 7 — signal handler missing or PID 1 problem | `strace -p <pid> -e signal`, `ps` state |
| "Too many open files" error in logs | Rung 5 — EMFILE | `lsof -p`, `/proc/<pid>/limits` |

### The container reframe — the final demystification

Everything above applies to any Linux process. Now we reframe containers, and the mystery evaporates.

**A Linux container is ordinary processes — Rung 1 applies completely.**

A container is not a virtual machine. There is no hypervisor, no second kernel, no hardware virtualization. When you run a container, the container runtime calls `clone()` with a set of flags. The result is a process (or a small tree of processes) running on the same kernel as everything else on the host. All of the process mechanics from Rung 1 through Rung 9 apply without modification. The container's processes appear in the host's `ps` output. Their `/proc/<pid>/` entries are readable from the host. You can `strace` them from the host. They are ordinary processes.

Two kernel features make them feel isolated: **namespaces** and **cgroups**. Namespaces change what the process can *see*; cgroups change what it can *use*.

**Namespaces restrict what a process can see.**

The kernel supports several namespace types. The ones you encounter most often in container debugging:

- **PID namespace**: the process inside the container sees itself as PID 1. From outside the container, it has a different PID entirely. This is why your container's init process is "PID 1" from its own perspective — and why it must handle signal reaping correctly (Rung 7). If it does not reap orphaned child processes, they accumulate as zombies — but those zombies appear in the host's `ps` with real PIDs. The signal problem: inside a container, if PID 1 does not install a SIGTERM handler, the kernel will not deliver the default action (which is to terminate). Many "the container won't stop" bugs are exactly this: `docker stop` sends SIGTERM to PID 1 inside the container, PID 1 has no handler, nothing happens, Docker waits its grace period, then sends SIGKILL.

- **Mount namespace**: the container sees a different filesystem root (typically a layered overlay filesystem). From a debugging standpoint: paths that exist inside the container may not exist on the host at the same path. When `strace` shows an `ENOENT` on a path that looks valid, check whether you are tracing from host context and the path is container-relative.

- **Network namespace**: the container has its own virtual network interfaces, its own routing table, its own socket namespace. From outside the container, the container's sockets appear in the host network stack via veth pairs. When you run `ss` or `netstat` on the host, you will not see the container's internal socket addresses unless you enter the container's network namespace (`nsenter -n -t <pid>`). This is why `lsof` on the host for a container PID shows socket fds but the addresses look like container-internal IPs (Rung 8).

- **UTS namespace**: the container can have its own hostname, which is why `hostname` inside a container returns the container name rather than the host's hostname.

- **User namespace**: maps UIDs inside the container to different UIDs outside. A process that appears as root inside the container may be an unprivileged UID on the host — an important security property, and occasionally a source of confusion when file permissions look different from host vs. container.

**cgroups restrict what a process can use.**

Control groups are a kernel mechanism for grouping processes and enforcing resource limits on the group collectively. Two limits matter most for container debugging:

- **CPU cgroup (cpu.cfs_quota_us / cpu.cfs_period_us)**: the kernel will only let processes in this cgroup run for `quota` microseconds out of every `period` microseconds. A container configured with `--cpus 0.5` gets 50,000 µs of CPU time per 100,000 µs period — half a CPU. If your application needs a full CPU but the quota is 0.5, it will be **throttled**: the scheduler will let it run until the quota is exhausted, then suspend it until the next period, even if the host has idle CPUs. From inside the container, this looks like the application is running fine — wall-clock time is slow, but no errors appear. From `top` on the host, %CPU for the container's processes is capped. The confirming evidence is in `/sys/fs/cgroup/cpu/<cgroup>/cpu.stat`: the field `throttled_time` (in nanoseconds) is nonzero and growing. Many "my service is slow in production but fast in dev" bugs are CPU throttle caused by a too-conservative container CPU limit. This ties directly to Rung 2 — the scheduler is enforcing the quota limit, and the process spends time in the ready queue waiting for the next period even though a CPU is physically available.

- **Memory cgroup (memory.limit_in_bytes)**: the kernel tracks the total physical memory used by all processes in the cgroup. When usage reaches the limit, the kernel invokes the **OOM killer** targeting a process inside the cgroup to reclaim memory (Rung 3). The container runtime reports this as the container being killed. The confirming evidence is in `dmesg` on the host: a line containing "Out of memory: Kill process" with the container's cgroup path and the process name. `/sys/fs/cgroup/memory/<cgroup>/memory.oom_control` shows `oom_kill_disable` (0 = enabled) and `under_oom` (1 = currently under pressure). The key diagnostic question is: was the memory limit set too low, or is the application genuinely leaking? Those require different fixes. A too-low limit shows steady memory use that bumps against the ceiling; a leak shows RSS climbing without a ceiling having been set (or climbing faster than expected before the ceiling).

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

The discipline is not a checklist you run linearly every time. It is a decision tree you navigate based on what the current measurement says. The shape is always:

1. Observe a symptom (high latency, OOM, crashes, fd exhaustion, CPU spike).
2. Form a hypothesis: "I think this is X because Y."
3. Choose the one measurement that would confirm or refute the hypothesis.
4. Take the measurement.
5. If confirmed, move to fix. If refuted, revise the hypothesis.

A concrete example. Your container-based HTTP service is returning HTTP 500s after running for about four hours. Your hypothesis tree:

- **Hypothesis A: fd exhaustion.** After four hours, maybe connections are not being closed and fds are leaking. Confirming measurement: `ls /proc/<pid>/fd | wc -l` vs `/proc/<pid>/limits`. If fd count is near the limit, A is confirmed. Fix: find the leaked fd type with `lsof -p`, trace it to the code path that opens without closing.
- **Hypothesis B: OOM kill restarting the service.** The 500s could be a restart loop. Confirming measurement: `dmesg | grep -i oom` and check container restart count. If OOM lines appear near the times of the 500s, B is confirmed.
- **Hypothesis C: heap leak causing swap pressure, slowing everything down.** Confirming measurement: `top` RSS column over time. If RSS is climbing linearly, C is plausible; add `/proc/<pid>/smaps` to confirm it is heap, not mapped files.

You do not run all three at once. You pick the most likely hypothesis, take the measurement, and iterate.

---

## The Workflow (copy this)

This is the triage order for a misbehaving containerized service. Start at the top; branch based on what you find.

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
ls /proc/<pid>/fd | wc -l          # current fd count
cat /proc/<pid>/limits | grep files # hard/soft limit
lsof -p <pid> | head -40           # sample of what's open
lsof -p <pid> | grep -c socket     # how many are sockets
```

If fd count > 80% of limit: imminent EMFILE. Identify the fd type leaking from `lsof` output and trace to the code path.

**Step 5: Memory detail (if RSS is suspicious).**

```
cat /proc/<pid>/smaps | grep -E "^(Size|Rss|Pss|Private_Dirty)" | \
  awk '{sum[$1]+=$2} END {for(k in sum) print k, sum[k]}' 
```

Compare Private_Dirty (pages this process owns and has modified — the true cost) to RSS. A Private_Dirty RSS that is climbing is genuine heap allocation. High Pss from shared libraries is normal.

**Step 6: OOM / cgroup memory check.**

```
dmesg | grep -i "oom\|kill" | tail -20
# find the container's cgroup path:
cat /proc/<pid>/cgroup
# read the memory stats:
cat /sys/fs/cgroup/memory/<path>/memory.usage_in_bytes
cat /sys/fs/cgroup/memory/<path>/memory.limit_in_bytes
cat /sys/fs/cgroup/memory/<path>/memory.oom_control
```

If `usage_in_bytes` is close to `limit_in_bytes`: the container is at its ceiling. If `dmesg` shows OOM lines: the kernel killed a process inside this cgroup. Decision: is the limit too low, or is the application leaking? Compare against Step 5 trend.

**Step 7: CPU throttle check.**

```
cat /sys/fs/cgroup/cpu/<path>/cpu.stat
# look for throttled_time; if nonzero and growing, the container is CPU-throttled
cat /sys/fs/cgroup/cpu/<path>/cpu.cfs_quota_us
cat /sys/fs/cgroup/cpu/<path>/cpu.cfs_period_us
```

Throttled with a tight quota on an idle host → raise CPU limit, or optimize the application. Throttled because the process is genuinely compute-heavy and the quota is correct → optimize the application or buy capacity.

**Step 8: Blocked syscall investigation (only if `D` state or very high iowait).**

```
# Brief attach — do not leave strace running on a production process
strace -p <pid> -T -e trace=file,network -c &
STRACE_PID=$!
sleep 5
kill $STRACE_PID
# Review the count table for slow syscalls
```

A `read()` or `write()` call with multi-second wall time is the uninterruptible sleep reason. Identify the file descriptor (the first argument to `read()`/`write()`) and cross-reference with `lsof -p <pid>` to find what file or socket it maps to.

**Step 9: Signal and lifecycle check (if the service won't start, stop, or keeps restarting).**

```
# Is PID 1 inside the container a shell? (won't forward signals)
docker inspect <name> --format '{{.Config.Entrypoint}}'
# Does it handle SIGTERM?
strace -p <pid> -e signal -e trace=signal
# Check restart count and exit codes
docker inspect <name> --format '{{.RestartCount}} {{.State.ExitCode}}'
```

Exit code 137 = killed by signal 9 (SIGKILL), typically OOM. Exit code 143 = killed by signal 15 (SIGTERM), a clean shutdown. Exit code 1 or other small numbers = the application exited itself, check application logs.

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
The tell: you attach strace or restart the process before you have checked `top` or `/proc`. This is the intern ordering the CT scan before taking a pulse. It is dangerous in production (strace slows hot processes) and it wastes time by generating data you are not ready to interpret. Fix: always state the hypothesis in one sentence before picking a tool. If you cannot state a hypothesis, go to Step 2 of the workflow — vitals first.

**Pitfall 2: Reading "high memory" without distinguishing RSS from VSZ from cache.**
The tell: you see a large number in `top` and conclude "memory leak," then spend an hour chasing phantom allocations. In reality, VSZ includes all mapped but untouched pages; RSS includes file-backed pages the kernel will reclaim if needed; only Private_Dirty in `/proc/<pid>/smaps` is genuinely owned and modified by the process. Fix: always look at RSS, then smaps Private_Dirty. If Private_Dirty is small and RSS is large, most of the RSS is shared library pages or page-cache-backed mappings — not a leak.

**Pitfall 3: Blaming the application for a cgroup limit.**
The tell: you see an OOM kill or CPU slowness and immediately start profiling the application, adding caches, and rewriting hot paths. After a day of work, the behavior is identical. The actual cause: the cgroup memory limit was set to 256 MB and the application legitimately needs 400 MB; or the CPU quota was 0.2 cores and the service needs 0.8. Fix: check `memory.limit_in_bytes` vs `memory.usage_in_bytes` and `cpu.stat` throttled_time before you touch the application code. If the limit is the constraint, adjust the limit first and see if the symptom disappears.

**Pitfall 4: Leaving strace attached to a hot production process.**
The tell: you attach `strace -p <pid>` to diagnose slow syscalls, and suddenly the process goes from slow to completely unresponsive, timeouts cascade, and downstream services start failing. strace intercepts every syscall by suspending the process to deliver the ptrace event to the tracer. On a process making hundreds of thousands of syscalls per second, this is lethal. Fix: use `strace -c` for count-only mode (lower overhead, aggregated output), use `-e trace=` to restrict to only the syscall family you care about, and detach after a few seconds. Better yet, in production, prefer eBPF-based tracing tools (bpftrace, bcc) which have far lower overhead. If you must use strace, do it on a staging replica first.

**Pitfall 5: Assuming a container is a VM and looking for the wrong things.**
The tell: you SSH into the container expecting a separate process table, a separate kernel, separate hardware drivers. When you run `ps` inside the container and see only a few processes, you assume the rest are "hidden" or "in the VM." You look for disk partitions, network adapters, kernel logs — things that map to the host, not the namespace. Fix: internalize that a container is a process view restriction, not hardware emulation. The kernel is shared. `/proc` inside the container is a filtered view of the host's `/proc`. Host-level tools (`dmesg`, `iostat`, `/sys/fs/cgroup`) are always available from the host for any container PID.

**Pitfall 6: Dismissing uninterruptible sleep as "just slow."**
The tell: `ps` shows several of your service's threads in `D` state. You note it, think "storage must be slow today," and move on to look for application-level bugs. Meanwhile, the `D`-state count climbs and the service degrades into complete unresponsiveness. Uninterruptible sleep is the OS telling you a thread is blocked inside a kernel call waiting for hardware — disk, NFS, a FUSE filesystem — to respond. If threads accumulate in `D` state, the backing storage is stalled. No amount of application optimization fixes a stalled NFS mount. Fix: when you see `D` state, immediately run `iostat -x 1` to see per-device wait times, check `/proc/<pid>/wchan` to see which kernel function the thread is waiting in, and investigate the storage layer before the application layer.

**Pitfall 7: Forgetting the PID 1 signal reaping contract.**
The tell: your container runs a wrapper script (e.g., a shell script that sets environment variables and then calls the application binary). `docker stop` takes the full grace period (default 10 seconds) before force-killing with SIGKILL every time. You accept this as slow-but-expected. It is not — it means the application is not doing a graceful shutdown, which means it may not be flushing buffers, closing connections cleanly, or draining in-flight requests. The cause is the shell script is PID 1; it receives SIGTERM but does not forward it to the child application process. Fix: use `exec` as the last line of your entrypoint script (`exec myapp "$@"`), which replaces the shell with the application process so the application becomes PID 1 and receives signals directly. Alternatively, use a proper init designed for containers (tini, dumb-init) that handles both signal forwarding and zombie reaping.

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
- *The Linux Programming Interface* by Michael Kerrisk — the definitive reference for everything from Rung 1 through Rung 9. Chapters on namespaces and cgroups are in later editions and online supplements. Reading the chapters on `/proc` and signals pays immediate dividends.
- *Systems Performance* by Brendan Gregg — the companion to this guide for a live-system analysis. Gregg's USE method (Utilization, Saturation, Errors for every resource) is the clinical hypothesis-formation framework systematized.
- The Linux kernel's own documentation at `kernel.org/doc/html/latest/` for cgroups v2, namespaces, and the OOM killer. These are dense but authoritative — read the overview sections, not the full reference, until you need to go deeper.
- The `proc(5)` and `cgroups(7)` man pages are underrated and freely available. `man 7 cgroups` explains the v1/v2 split, quota mechanics, and memory accounting clearly.

**Practice:**
- Build the runbook habit by running it on a healthy service first. What does normal look like? RSS stable, throttled_time zero, fd count well below limit, no `D`-state processes, load below CPU count. Recording the baseline makes anomalies obvious.
- Deliberately induce each failure mode in a test container: write a program that leaks memory (`malloc` in a loop without `free`) and watch OOM kill it; write one that opens fds without closing them and watch EMFILE appear; set a tight CPU quota and watch throttled_time climb while the host CPU idles. Seeing the confirming evidence for a failure you caused builds the pattern recognition you need to recognize it when you did not cause it.
- Learn `perf stat -p <pid>` and `perf top` for CPU-bound investigation. Once you have confirmed a process is CPU-bound via `top`, perf tells you which functions are consuming the cycles — bridging from OS-level diagnosis into application-level optimization.
- Explore eBPF-based tooling (bpftrace scripts, bcc tools like `opensnoop`, `biolatency`, `tcpconnect`). These provide strace-level visibility with production-safe overhead because they run in the kernel with a verifier that ensures safety. This is the direction the field is moving.

**The observability gap: instrument before the incident.**

Everything in this lesson is reactive — it assumes the service is already misbehaving and you are reading the machine to find out why. The master-level insight is that the best time to run this runbook is when the system is healthy, to establish baselines and embed the instruments that will make the next incident shorter.

Concretely: expose an application metric for heap allocation rate (Rung 4), current fd count (Rung 5), and a custom counter for each significant syscall failure (Rung 6). Write those to your metrics system and set alerts at thresholds below the failure point — alert when fd count exceeds 80% of the limit, not 100%. Add a health endpoint that reports whether the event loop is responsive (Rung 9). In a containerized environment, set memory and CPU limits with enough headroom to distinguish "limit is too tight" from "application is leaking" — if you set the limit at exactly the expected peak, every peak looks like an emergency.

The physician who arrives before the patient deteriorates can order the CT scan calmly and read it thoroughly. The physician who arrives after cardiac arrest is doing reactive diagnostics under pressure. The tools and the ladder are the same either way — but the outcome is not.

**Bridge to the full picture:**

This capstone lesson depends on all nine rungs, and each one is still live in production systems. Rung 1 every time you read a process tree. Rung 2 every time you read load average or CPU%. Rung 3 every time RSS climbs. Rung 4 every time you trace a leak to a heap allocation path. Rung 5 every time fd count approaches RLIMIT_NOFILE. Rung 6 every time strace reveals the true failure at the syscall boundary. Rung 7 every time a container won't stop or a zombie appears. Rung 8 every time a socket or pipe is the stuck resource. Rung 9 every time an event loop's latency spikes because something blocked the thread. The ladder is not a history you climbed and left behind — it is the living vocabulary of the system you are reading.
