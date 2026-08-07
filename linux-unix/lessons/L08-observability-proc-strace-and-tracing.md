# Observability: /proc, strace, and Tracing
> **The kernel already told you**: Linux exports nearly every fact about a running process as a file you can read, and most production mysteries are solved by knowing which file to open before you reach for a tracer.

**Tier:** Advanced  ·  **Lesson handle:** Take a process that is "slow but not using CPU", and prove the cause in under five minutes using `ps` state, `/proc/PID/stack`, and `strace -c` — in that order, cheapest first.

---

## Intuition

Think about how you debug a Node service on Windows today. Something is slow. You open Task Manager, see 3% CPU, shrug, and go back to adding `console.log` statements. The log statements are your only instrument, so every question you have has to be anticipated *before* the code runs. If you didn't log it, you can't see it.

Linux inverts that. The kernel is already keeping the answers — how many bytes this process has read, which file descriptors it holds, what it's blocked on right now, the exact kernel call stack it's parked in — and it publishes all of that continuously, for free, as a filesystem. `/proc` isn't a log. It isn't a metrics agent you installed. It's a window onto kernel memory, rendered as text at the instant you read it. Nobody had to anticipate your question.

The mental model: every process has a glass office with a live status board bolted to the wall. `/proc/1234/status` is the board. Walk up, read it. You don't ask the process anything, you don't interrupt it, you don't need its cooperation, and it never knows you looked. That last part is the line separating the safe half of this lesson from the dangerous half.

Because the other family of tools works completely differently. `strace` doesn't read a status board. It grabs the process by the collar and stops it dead at every single system call, asks "what were you about to do?", writes it down, and lets it go. Then again. And again. Thousands of times a second. That is `ptrace`, the same mechanism a debugger uses for breakpoints. On a process doing 50,000 syscalls a second you have just added 50,000 stop-the-world round trips per second. This is how engineers turn an investigation into an outage.

So the shape of the discipline is: **read first, trace second, and trace with the cheapest thing that answers the question.** `/proc` is free. `strace -c` is expensive but bounded. Attaching `strace` to your hottest production process at peak is how you write the incident report about yourself. And the modern third option — eBPF — pushes a tiny verified program *into the kernel*, aggregates there, and hands back a histogram. No stopping the process, no per-event context-switch tax. That is why `bpftrace` and the bcc tools are production-safe in a way `strace` never was.

---

## What's actually happening

### /proc is not a directory on a disk

`/proc` is a virtual filesystem (`procfs`). Nothing there exists on storage. When you `cat /proc/1234/status`, the kernel synthesizes that text *at read time* from live task structures. This is the payoff of the L01 "everything is a file" idea: no new API, no syscall to learn, no library to link. `open()`, `read()`, `close()`. Your shell, your Python script, your C# `File.ReadAllText` — all already fluent in kernel introspection. (`/proc/self` is a magic symlink to whoever is reading.)

### The per-process files worth memorising

```bash
PID=1234

cat  /proc/$PID/status          # name, State, Threads, VmRSS, Uid/Gid, SigQ, ctx switches
cat  /proc/$PID/cmdline | tr '\0' ' '   # NUL-separated argv — needs the tr
cat  /proc/$PID/environ | tr '\0' '\n'  # env AT EXEC TIME, not current
ls -l /proc/$PID/fd/            # every open fd -> symlink to file/socket/pipe
cat  /proc/$PID/maps            # memory mappings: libs, heap, stack, anon
cat  /proc/$PID/smaps_rollup    # summed RSS/PSS across all mappings (cheap)
cat  /proc/$PID/stack           # kernel-side call stack — needs root
cat  /proc/$PID/limits          # soft/hard rlimits, incl. max open files
cat  /proc/$PID/io              # rchar/wchar (syscall bytes), read_bytes (actual disk)
cat  /proc/$PID/sched           # scheduler stats incl. time waiting on runqueue
```

Two of those repay attention immediately. `/proc/$PID/io` distinguishes `wchar` (bytes your process passed to `write()`) from `write_bytes` (bytes that actually hit the block layer) — a huge `wchar` with a small `write_bytes` means the page cache is absorbing you, and a huge gap the other way means readahead. And `/proc/$PID/stack` tells you the *kernel function* a blocked thread is parked in, which is often the whole answer.

### Process states: R, S, D, Z, T

`ps -eo pid,stat,wchan:24,comm` — the `STAT` column, which is the first thing you should read about any process.

| Code | Meaning | Notes |
|---|---|---|
| `R` | Running or runnable | On CPU, or queued waiting for one |
| `S` | Interruptible sleep | Waiting on something, signals still work. The normal idle state. |
| `D` | **Uninterruptible sleep** | Blocked in the kernel, usually storage or NFS. **Cannot be killed.** |
| `Z` | Zombie | Exited, parent hasn't `wait()`ed. Holds a PID, nothing else. |
| `T` | Stopped | `SIGSTOP`/`SIGTSTP`, or under a debugger/`ptrace` |

`D` is the one that generates support tickets. A `D`-state task is inside a kernel path that has declared itself non-interruptible — typically it has handed a request to a block device or NFS server and cannot safely unwind. Signals are not delivered. This is the real, unglamorous answer to "why doesn't `kill -9` work": `SIGKILL` is queued and will be honoured the microsecond the task returns to a signal-checkable point. If the NFS server is gone, that microsecond may never arrive. The fix is never a bigger signal; it's fixing the I/O.

### Load average is the most misread number in Linux

```bash
cat /proc/loadavg
# 8.42 7.91 6.30 4/1231 88123
#  1m   5m  15m  running/total  last-PID
```

On every other Unix, load average counts runnable tasks — it is a CPU demand metric. **Linux is different, deliberately.** Since a 1993 patch by Matthias Urlichs, Linux load average counts `TASK_RUNNING` **plus `TASK_UNINTERRUPTIBLE`**. It is *runnable + blocked-in-D-state*. It is not CPU utilisation and never was.

So a load of 8.00 on an 8-core box does **not** mean your CPUs are saturated. It might mean zero CPU demand and eight threads stuck waiting on a degraded EBS volume. The rationale was coherent — swap a fast disk for a slow one and pure-CPU load average would go *down* while the system got obviously worse — and Urlichs wanted a number reflecting "how busy the system is from a human point of view." What we got is genuinely useful and almost universally described wrong. **Load average alone can never tell you what to fix.** It tells you something is queuing; confirm with `vmstat 1` (`r` = runnable, `b` = blocked) or, better, with PSI.

### PSI — the saturation signal that is actually correct

```bash
cat /proc/pressure/cpu
cat /proc/pressure/io
cat /proc/pressure/memory
# some avg10=31.20 avg60=22.11 avg300=9.03 total=12938213
# full avg10=12.03 avg60=8.99  avg300=3.11 total=4839221
```

PSI (Pressure Stall Information, `CONFIG_PSI=y`, on by default in modern distros) reports the **percentage of wall time tasks were stalled** waiting for a resource. `some` = at least one task stalled; `full` = every non-idle task stalled simultaneously, i.e. the machine is doing nothing but waiting.

This is what load average should have been: per-resource, a percentage (comparable across machines and core counts), and critically **available per-cgroup** — `cpu.pressure`, `io.pressure`, `memory.pressure` inside any cgroup v2 directory. That makes it the one saturation metric that works honestly inside a container. `io.pressure some avg10=40` means "40% of the last 10 seconds, something was stuck on I/O" — no interpretation required.

### System-wide files

```bash
cat /proc/stat        # per-CPU jiffies: user nice system idle iowait irq softirq steal
cat /proc/meminfo     # MemAvailable is the number you want, not MemFree
```

`MemAvailable` is the honest estimate of what you can allocate without swapping; `MemFree` is almost always alarmingly small and almost always fine, because Linux uses spare RAM as page cache on purpose. And `steal` in `/proc/stat` is CPU time your hypervisor gave to someone else — non-zero steal on a cloud VM means your noisy neighbour is the problem, not your code.

### The layer diagram

Every tool reads *one* layer. Knowing which layer your question lives on picks the tool for you.

```
┌──────────────────────────────────────────────────────────────────────┐
│ L4 — APPLICATION            your logs, metrics, APM spans            │
│   TOOLS: journalctl -u svc -f · docker logs · OTel · Sentry          │
│   SEES intent. BLIND TO everything the app didn't think to say.      │
├──────────────────────────────────────────────────────────────────────┤
│ L3 — SYSCALL BOUNDARY       open/read/write/futex/epoll_wait         │
│   TOOLS: strace -c · strace -f -e trace=%file · ltrace · lsof        │
│          bpftrace tracepoint:syscalls:*   (the safe version)         │
│   SEES exactly what the app asked the OS for.                        │
│   COST: strace = ptrace = 2 stops/syscall = 10-100x slowdown.        │
├──────────────────────────────────────────────────────────────────────┤
│ L2 — KERNEL STATE, EXPORTED  task structs, fds, VMAs, sched, PSI     │
│   TOOLS: /proc/PID/{status,stack,fd,maps,io,limits,sched}            │
│          /proc/{loadavg,stat,meminfo,pressure/*}                     │
│          ps · top · htop · vmstat · iostat · pidstat · sar · ss      │
│   COST: ~free. A read() of synthesized text. START HERE. ALWAYS.     │
├──────────────────────────────────────────────────────────────────────┤
│ L1 — KERNEL INTERNALS        tracepoints · kprobes · uprobes · USDT  │
│   TOOLS: bpftrace · bcc (execsnoop opensnoop tcpconnect biolatency   │
│          runqlat) · ftrace · perf trace · dmesg -T                   │
│   SEES causes the app cannot. AGGREGATES IN-KERNEL = low cost.       │
├──────────────────────────────────────────────────────────────────────┤
│ L0 — HARDWARE (PMU)          cycles · instructions · cache-misses    │
│   TOOLS: perf stat · perf record -g → flame graph · perf top         │
│   SEES why 100% CPU is still slow (stalled on memory, not compute).  │
└──────────────────────────────────────────────────────────────────────┘
```

### strace: what it costs and when it's worth it

`strace` uses `ptrace(2)`. The tracee stops on syscall entry and again on exit; each stop is a context switch into `strace` and back. A process doing 100k syscalls/sec now does 200k extra context switches/sec, serialized through one tracer.

```bash
strace -c -f -p 1234              # SUMMARY ONLY. count+time per syscall. attach, wait, Ctrl-C.
strace -f -e trace=%file -p 1234  # file-related syscalls only, follow children
strace -f -e trace=write -s 200 -p 1234   # writes, 200 bytes of payload shown
strace -k -e trace=openat -p 1234 # -k prints a userspace stack per call: WHO called this
strace -T -e trace=read -p 1234   # -T shows time spent inside each syscall
```

`-c` is the one to reach for first: it aggregates rather than streaming every line, so it's the least-bad variant, and a syscall-count histogram answers "what is it doing" 80% of the time. Filter with `-e` always — an unfiltered `strace -f` on a busy multithreaded server is a self-inflicted incident.

`ltrace` is the same idea one layer up: it traces **library** calls (`malloc`, `SSL_read`) rather than syscalls. It's even slower, fragile against modern hardening and static linking, and rarely the right tool now. Know it exists; reach for `perf`/uprobes instead.

### lsof and friends

```bash
lsof -p 1234              # everything this process has open
lsof -i :8080             # who has port 8080 (the "address already in use" answer)
lsof +L1                  # DELETED files still held open — the "disk full but du says empty" bug
lsof /var/lib/pgsql       # who is touching this path
fuser -v /mnt/data        # who is pinning this mount (why umount says "busy")
```

`lsof` walks all of `/proc/*/fd` — doing what you could do by hand, faster. It can be slow on huge boxes and may not be installed. For sockets, `ss` is faster, universally present, and has entirely replaced `netstat`: `ss -lntp` (listening TCP + owning process), `ss -s` (summary).

### dmesg and journald

```bash
dmesg -T | tail -50                 # -T = human timestamps. Never omit -T.
dmesg -T | grep -i -E 'oom|killed process|segfault|blocked for more than'
```

`dmesg` is the kernel ring buffer — where the kernel tells you truths your app will never report, because the app was killed before it could. OOM kills, segfaults, `task X blocked for more than 120 seconds` (the D-state hang detector), and EXT4/NVMe errors all land here. If a container "just exits with 137", `dmesg -T` on the **host** is where the body is.

```bash
journalctl -u myapp -f               # follow one unit
journalctl -u myapp -p err           # priority err and worse (0=emerg .. 7=debug)
journalctl -u myapp --since "10 min ago" --until "5 min ago"
journalctl -b -1 -p err              # previous boot, errors only
journalctl -u myapp -o json-pretty   # structured fields, not just MESSAGE
journalctl _PID=1234                 # field-based query — journald is a k/v store
```

Two things about journald that bite people. **First, persistence.** `Storage=auto` (the default) behaves as `persistent` if `/var/log/journal` exists and `volatile` otherwise. Volatile means RAM only, means gone on reboot — so `journalctl -b -1` returns nothing and you cannot investigate the crash that caused the reboot. `sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald` fixes it permanently.

**Second, rate limiting.** journald drops messages past `RateLimitBurst` within `RateLimitIntervalSec` — the default is **10000 messages in 30s, per service**. When your service is melting down, it logs harder, hits the limit, and journald silently discards exactly the lines you need. It does leave a `Suppressed N messages` note, which is easy to scroll past. If you're chasing a gap in the logs, `grep -i suppressed` before you blame your logger, and set `RateLimitBurst=0` in `/etc/systemd/journald.conf` to disable the limiting.

### perf and flame graphs

```bash
perf top -F 99                            # live 'what's hot', like top for functions
perf stat -p 1234 -- sleep 10             # cycles, instructions, IPC, cache-misses
perf record -F 99 -g -p 1234 -- sleep 30  # sample stacks at 99Hz
perf script > out.stacks                  # then fold + flamegraph.pl
perf trace -p 1234                        # strace-like, sampling-based, far cheaper
```

`perf` samples — it interrupts at a fixed frequency and records the stack — so its cost is bounded by the frequency you chose, not by how busy the app is. That's the structural reason it's safe where `strace` isn't. 99Hz (not 100) avoids locking to periodic app timers.

A flame graph is those sampled stacks aggregated: x-axis is *population*, not time. Width = share of samples = share of CPU. Find the widest plateau, that's your cost. For Node you'll want `--perf-basic-prof` so JIT frames resolve; for .NET, `dotnet-trace` fills the same role.

### eBPF: where it actually wins

eBPF runs a verified sandboxed program in the kernel attached to a tracepoint/kprobe/uprobe. It aggregates *in kernel space* and hands you a finished map. No per-event trip to userspace, no stopping the target.

```bash
execsnoop-bpfcc          # every exec(), system-wide, live
opensnoop-bpfcc -p 1234  # which files are being opened, by whom
tcpconnect-bpfcc         # outbound TCP connections as they happen
biolatency-bpfcc 10 1    # disk I/O latency histogram
runqlat-bpfcc 10 1       # how long do runnable threads WAIT for a CPU?
```

`runqlat` deserves a callout: it measures the thing load average gestures at but cannot express — *actual queuing delay for CPU*. High runqlat = genuinely CPU-starved. Low runqlat with high load average = your load is D-state, go look at I/O.

bpftrace for ad-hoc questions:

```bash
# count syscalls by name for one pid — the safe strace -c
bpftrace -e 'tracepoint:raw_syscalls:sys_enter /pid == 1234/ { @[probe] = count(); }'

# histogram of write() sizes — instantly reveals unbuffered tiny writes
bpftrace -e 'tracepoint:syscalls:sys_enter_write /pid == 1234/ { @bytes = hist(args.count); }'

# who is signalling whom — the "what killed my process" question
bpftrace -e 'tracepoint:signal:signal_generate { printf("%s -> pid %d sig %d\n", comm, args.pid, args.sig); }'
```

The division of labour, honestly stated: **bcc** for polished canned tools and long-running agents; **bpftrace** for one-liners and ad-hoc investigation; **strace** for when you need the exact argument bytes of one syscall on a process you're allowed to slow down — usually your laptop, usually a repro. That last case is real, and strace is still the fastest way to serve it. Just never at peak, never on the hot path, never "just to have a look".

### The container angle: /proc lies

This is the one that will actually cost you money. **Most of `/proc` is not namespaced.** `/proc/PID/*` is filtered by the PID namespace, so you only see your container's processes. But the *system-wide* files — `/proc/cpuinfo`, `/proc/meminfo`, `/proc/loadavg`, `/proc/stat` — are read straight through from the host.

```bash
docker run --rm --cpus=0.5 --memory=512m alpine sh -c 'nproc; grep MemTotal /proc/meminfo'
# nproc:    96          <- the HOST's cores. Not 0.5. Not 1.
# MemTotal: 384 GB      <- the HOST's RAM. Not 512m.
```

Your cgroup limit is 0.5 CPU and 512 MB. `/proc` reports the host's 96 cores and 384 GB, because `/proc` predates containers and a container is not a VM — it's a normal process on the host with restricted views. Nothing rewrote `/proc` for you.

The blast radius is enormous, and this is why: Node's `libuv` threadpool and `os.cpus()`, .NET's `ThreadPool` and GC heap-count heuristics, JVM heap sizing, Go's `GOMAXPROCS`, nginx `worker_processes auto`, Python's `multiprocessing.cpu_count()` — all historically sized themselves off `/proc` and all got it catastrophically wrong: 96 worker threads fighting over half a core, throttled into the ground by CFS quota. Modern .NET and the JVM are cgroup-aware now, and Go 1.25 finally made `GOMAXPROCS` respect the cgroup CPU limit by default. But every remaining `nproc` in your Dockerfiles is still lying to you. The cgroup is the source of truth:

```bash
cat /sys/fs/cgroup/cpu.max          # e.g. "50000 100000" = 0.5 CPU
cat /sys/fs/cgroup/memory.max       # e.g. 536870912
cat /sys/fs/cgroup/cpu.stat         # nr_throttled / throttled_usec — ARE we throttled?
cat /sys/fs/cgroup/io.pressure      # PSI, per-cgroup, honest
```

`lxcfs` papers over this by FUSE-mounting a cgroup-aware `/proc/meminfo` and `/proc/cpuinfo` into the container. LXC/LXD use it. Docker and Kubernetes generally do not. Assume `/proc` lies unless you know otherwise.

### Observing a container you can't shell into

Your production image is distroless: your binary and nothing else. No `ps`, no `strace`, no shell — correct security posture, and why `docker exec -it x sh` returns `exec: "sh": executable file not found`. Stop thinking "get tools into the container"; think "the container is just a process on the host, go look at it from there."

```bash
PID=$(docker inspect -f '{{.State.Pid}}' mycontainer)   # host-side PID

cat /proc/$PID/status; ls -l /proc/$PID/fd/   # every host tool now works
sudo nsenter -t $PID -n ss -lntp              # its network ns, the HOST's ss binary
sudo nsenter -t $PID -m -p ls /app            # mount+pid ns: see it as it sees itself
sudo strace -c -f -p $PID                     # host-side strace. It's just a pid.

# or a sidecar sharing the target's PID namespace, with tools
docker run --rm -it --pid=container:mycontainer --cap-add=SYS_PTRACE nicolaka/netshoot bash

# kubernetes: ephemeral debug container into a running pod
kubectl debug -it mypod --image=nicolaka/netshoot --target=myapp
```

`--target` on `kubectl debug` is load-bearing: it joins the target container's process namespace, so you see and trace its PIDs rather than an empty namespace of your own. And `bpftrace` on the host sees everything on the host, containers included — namespaces don't hide you from eBPF. That's the cleanest answer of the lot: the debugger doesn't go into the container; the container comes to the debugger.

---

## The workflow (copy this)

The ladder. Each rung costs more than the last. Do not skip rungs, and stop as soon as you have your answer.

1. **State, from `ps` — free, 1 second.** `ps -eo pid,stat,pcpu,pmem,wchan:24,etime,comm --sort=-pcpu | head -20`. Read the `STAT` column first, before any number. `R` = it wants CPU, go to perf. `D` = it's stuck in I/O, go to iostat/biolatency and *do not bother with strace*. `S` = it's waiting on something, find out what. `Z` = the parent is broken.
2. **`/proc/PID/status`, `io`, `stack` — free, 5 seconds.** `cat /proc/$PID/status` for threads / RSS / voluntary vs nonvoluntary context switches (high *nonvoluntary* = preempted, CPU contention; high *voluntary* = it's blocking constantly). `cat /proc/$PID/io` for the wchar-vs-write_bytes gap. `sudo cat /proc/$PID/stack` if it's in `D` — that kernel stack usually names the culprit outright.
3. **System context — free, 10 seconds.** `vmstat 1 5` (`r` vs `b`, `si/so` swap, `wa`), `cat /proc/pressure/{cpu,io,memory}`, `iostat -xz 1 5` (`%util`, `await`). In a container add `cat /sys/fs/cgroup/cpu.stat` — if `nr_throttled` is climbing, you are not slow, you are throttled, and nothing else you measure matters until you fix the limit.
4. **`dmesg -T | tail -50` — free, 5 seconds.** Do this before anything clever. OOM kill, segfault, or `blocked for more than 120 seconds` ends the investigation right here more often than you'd think.
5. **`lsof -p $PID` / `ss -lntp` — cheap.** What's it holding? Deleted files (`lsof +L1`)? Approaching its fd limit (compare `ls /proc/$PID/fd | wc -l` against `/proc/$PID/limits`)? Sockets in `CLOSE_WAIT` piling up?
6. **`strace -c -f -p $PID` for 10 seconds — EXPENSIVE, bounded.** Only now, and only after steps 1-5 failed. Attach, count to ten, Ctrl-C. You get a syscall histogram. On a hot production process, use `bpftrace -e 'tracepoint:raw_syscalls:sys_enter /pid == PID/ { @[probe] = count(); }'` instead — same answer, no slowdown.
7. **Confirm the specific call — narrowly filtered.** `strace -f -e trace=write -s 100 -p $PID` for a few seconds. Never unfiltered. You are looking for confirmation of a hypothesis you already formed in step 6, not browsing.
8. **CPU-bound? `perf` and a flame graph.** `perf record -F 99 -g -p $PID -- sleep 30`, fold to a flame graph, read the widest plateau. Sampling, bounded cost, safe in production.

---

## Produce the artifact

A Python service writes an audit log. In staging it's fine. In production it takes 47 seconds to write 100k records and pins nothing. Diagnose it end to end.

**The suspect** (`/opt/audit/writer.py`):

```python
import os

def emit(records):
    with open("/var/log/audit/events.log", "a") as f:
        for r in records:
            f.write(f"{r}\n")
            f.flush()               # push userspace buffer -> write() syscall
            os.fsync(f.fileno())    # "so we never lose an event"

emit([f"event-{i}" for i in range(100_000)])
```

Someone wanted durability and reached for the only two calls they knew. Both are in the loop. Run it (`python3 /opt/audit/writer.py &`), grab `$PID`, and start the ladder.

**Step 1 — state and CPU:**

```bash
$ ps -o pid,stat,pcpu,wchan:24,comm -p $PID
  PID STAT %CPU WCHAN                    COMMAND
 8891 S     4.1 -                        python3
```

4% CPU. State `S`, not `R`. It is not computing; it is waiting. Everyone's instinct here is "the disk is slow" — hold that thought, we're going to disprove it.

**Step 2 — /proc:**

```bash
$ grep -E 'ctxt|Threads' /proc/$PID/status
Threads:        1
voluntary_ctxt_switches:        198433
nonvoluntary_ctxt_switches:     41

$ cat /proc/$PID/io
rchar: 8402
wchar: 1288896
syscw: 100003            # <-- one write syscall PER RECORD
write_bytes: 1409024
```

`voluntary_ctxt_switches: 198433` and climbing fast — voluntary means it blocked on its own, ~200k times (one `write`, one `fsync`, per record). And `syscw: 100003` against `wchar: 1288896` is ~13 bytes per write syscall. That ratio is the entire bug, visible in `/proc`, in ten seconds, for free. But let's confirm it properly.

**Step 3 — system context, to rule out the disk:**

```bash
$ cat /proc/pressure/io
some avg10=1.02 avg60=0.88 avg300=0.41
full avg10=0.11 avg60=0.09 avg300=0.04

$ iostat -xz 1 3
Device   r/s     w/s   rkB/s   wkB/s  await  %util
nvme0n1  0.00  198.40    0.00  794.20   0.31   2.10
```

I/O pressure ~1%. Disk 2% utilised, `await` 0.31ms. **The disk is bored.** Whatever is slow, it is not storage. People skip this step, and it's the one that stops you filing a ticket for faster disks to fix a problem that isn't a disk problem.

**Steps 4-5 — dmesg and lsof:** `dmesg -T | tail -50` is clean; no OOM, no kernel errors. `lsof -p $PID | grep events` shows one fd, opened `w`, appending — nothing pathological. The free rungs are exhausted. Now, and only now, do we pay for a tracer.

**Step 6 — `strace -c`, ten seconds:**

```bash
$ timeout 10 strace -c -f -p $PID
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 63.64    0.176652          21      8412           fsync
 33.33    0.092532          11      8412           write
  3.03    0.008412           1      8412           lseek
------ ----------- ----------- --------- --------- ----------------
100.00    0.277596                 25236           total
```

There it is: `fsync`, `write`, `lseek` in exact 1:1:1 lockstep — one durability barrier per 13-byte record — with `fsync` eating 64% of syscall time at ~21µs a call. (Note the rate: 841 records/sec under strace versus ~2,100/sec unattached. `ptrace` is taxing the process ~2.5x even for this modest syscall rate. That is the cost you just chose to pay, and why we did it last and for only ten seconds.)

Each `fsync` is a round trip to the storage layer that cannot be batched or merged. The disk isn't busy because we never give it enough work to be busy with; we just pay the full latency of a barrier, 100,000 times, serially. 100k × (fsync + write + lseek) ≈ the 47 seconds we're seeing.

**Step 7 — confirm the shape of the writes:**

```bash
$ timeout 3 strace -f -e trace=write -s 40 -p $PID 2>&1 | head -5
write(3, "event-41822\n", 12)           = 12
write(3, "event-41823\n", 12)           = 12
write(3, "event-41824\n", 12)           = 12
```

12 bytes per syscall. Confirmed: a storm of tiny unbuffered writes, each followed by a durability barrier. The same answer, without touching the process: `bpftrace -e 'tracepoint:syscalls:sys_enter_write /pid == '$PID'/ { @bytes = hist(args.count); }'` → 98,812 writes in the `[8, 16)` bucket.

**The fix** — batch, and buy durability once instead of 100,000 times:

```python
import os

def emit(records):
    with open("/var/log/audit/events.log", "a", buffering=1 << 20) as f:
        f.writelines(f"{r}\n" for r in records)
        f.flush()
        os.fsync(f.fileno())     # durable ONCE, at the boundary that matters
```

**Measure:**

```bash
$ time python3 /opt/audit/writer.py
real    0m0.34s        # was 47s — 138x

$ cat /proc/$PID/io
syscw: 3               # was 100,003 writes + 100,000 fsyncs
```

100,003 write syscalls and 100,000 barriers became 3 and 1. Durability is preserved — the data is still `fsync`'d before `emit` returns — but we pay one barrier instead of 100,000. The disk was never the problem; the *number of trips to it* was.

### Step-by-step trace

1. **`ps` STAT = `S`, 4% CPU.** Not compute-bound. Not `D`, so not stuck in storage either. It blocks voluntarily, over and over.
2. **`/proc/PID/status`**: `voluntary_ctxt_switches` ~200k. It chose to block ~200k times — a syscall-*frequency* problem, not a syscall-latency problem.
3. **`/proc/PID/io`**: `syscw: 100003` against `wchar: 1288896` — ~13 bytes per write syscall. The ratio *is* the diagnosis.
4. **PSI + `iostat`**: io pressure 1%, disk 2% util, await 0.31ms. Disk exonerated — this is what stops you optimising the wrong layer.
5. **`dmesg -T`**: clean. No kernel-level cause.
6. **`strace -c`, 10s bounded**: `fsync` = 64% of syscall time, 1:1:1 with `write`/`lseek`. Cause identified, cost paid deliberately (2.5x slowdown while attached), only after free tools narrowed it to one hypothesis.
7. **`strace -e trace=write`, 3s**: 12-byte writes confirm the shape. Confirming a hypothesis, not browsing.
8. **Fix + re-measure the same counter**: `syscw` 100003 → 3, wall clock 47s → 0.34s. Verify with the metric that diagnosed it, or you haven't verified anything.

Note what actually solved this: rungs 1-3, all free, all `/proc`. `strace` only confirmed what `/proc/PID/io` already said. That's the normal case.

---

## Pitfalls

**1. Reading load average as CPU utilisation**

**Symptom:** Load is 8.0 on an 8-core box. You conclude "CPU saturated", scale out, and nothing improves.
**What happens:** Linux load average counts runnable **plus uninterruptible (`D`-state)** tasks. That 8.0 could be zero CPU demand and eight threads blocked on a degraded volume. Load average is a queue-depth mood ring, not a utilisation metric — it cannot distinguish CPU from disk from NFS.
**Fix:** Never act on load average alone. `vmstat 1` and compare `r` (runnable) against `b` (blocked). Then `cat /proc/pressure/cpu` and `/proc/pressure/io` — PSI is per-resource and expressed as stall percentage, which is the question you actually asked. `runqlat-bpfcc` for true CPU queuing delay.

---

**2. strace on a hot production process becomes the outage**

**Symptom:** You attach `strace -f -p $(pgrep -f api)` to a busy service to "have a look". Latency goes vertical, health checks fail, the LB drains the node.
**What happens:** `ptrace` stops the tracee twice per syscall. At 100k syscalls/sec that's 200k extra context switches/sec, serialized through one tracer. 10-100x slowdown is routine. You are now the incident.
**Fix:** Free tools first (rungs 1-5). If you must trace: `strace -c` (aggregate, not stream), always `-e`-filtered, always time-bounded (`timeout 10 strace ...`), never at peak. On anything hot, use `bpftrace -e 'tracepoint:raw_syscalls:sys_enter /pid == N/ { @[probe] = count(); }'` — same histogram, negligible cost, no stopping.

---

**3. /proc lies inside a container**

**Symptom:** `--memory=512m --cpus=0.5`, but `free -h` shows 384 GB and `nproc` shows 96. Your runtime spawns 96 worker threads and gets CFS-throttled into uselessness.
**What happens:** `/proc/meminfo`, `/proc/cpuinfo`, `/proc/stat`, `/proc/loadavg` are **not namespaced**. They read the host. A container is a constrained process, not a VM, and nothing rewrote `/proc` to match your cgroup.
**Fix:** Read the cgroup, never `/proc`: `cat /sys/fs/cgroup/cpu.max`, `memory.max`, `memory.current`. Check `cpu.stat` for `nr_throttled` — climbing means throttled, and every other measurement is downstream of that. Use per-cgroup PSI (`io.pressure` in the cgroup dir). Set `GOMAXPROCS`/`UV_THREADPOOL_SIZE`/worker counts explicitly rather than trusting auto-detection. Audit every `nproc` in your Dockerfiles.

---

**4. `kill -9` on a D-state process does nothing**

**Symptom:** `kill -9 4211` returns success. The process is still there. So is the next `kill -9`. And the next.
**What happens:** `STAT` is `D` — uninterruptible sleep. The task is inside a kernel path that will not accept signals, almost always waiting on storage or a hung NFS mount. `SIGKILL` is queued and delivered when the task next reaches a signal-checkable point. If the NFS server is gone, that point may never come. No signal is stronger than `SIGKILL`; there is nothing to escalate to.
**Fix:** Diagnose, don't escalate. `sudo cat /proc/4211/stack` names the kernel function it's parked in. `dmesg -T | grep "blocked for more than"` confirms a long hang. Fix the underlying I/O — restore the NFS server, `umount -f -l` the dead mount, replace the failing disk. Only a reboot clears a truly wedged one.

---

**5. journald silently dropped the logs you're looking for**

**Symptom:** The service was clearly failing between 03:14 and 03:19, but `journalctl -u svc` has a hole exactly there.
**What happens:** journald rate-limits at `RateLimitBurst` messages per `RateLimitIntervalSec` per service — **default 10000 in 30s**. A failing service logs harder, trips the limit, and journald discards the rest. Related: `Storage=auto` only persists if `/var/log/journal` exists, so on many minimal images the journal is RAM-only and `journalctl -b -1` is empty after the reboot you're investigating.
**Fix:** `journalctl -u svc --since ... | grep -i suppressed` to confirm the drop. Set `RateLimitBurst=0` in `/etc/systemd/journald.conf` to disable limiting on hosts you debug. Ensure persistence: `sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald`. Cap with `SystemMaxUse=` so it can't eat the disk.

---

**6. Your tools don't exist in the distroless image**

**Symptom:** `docker exec -it prod-api sh` → `exec: "sh": executable file not found in $PATH`. You start writing a Dockerfile that installs strace, and now you have a debug image that isn't the thing that broke.
**What happens:** Distroless/scratch images ship your binary and nothing else. Correct for security, inconvenient at 3am. Installing tools also changes the artifact you're trying to diagnose.
**Fix:** Debug from the host, where the tools are. `PID=$(docker inspect -f '{{.State.Pid}}' c)` then `/proc/$PID/*`, `nsenter -t $PID -n ss -lntp`, `strace -p $PID` — all from the host, no container cooperation needed. Or a sidecar: `docker run --rm -it --pid=container:c --cap-add=SYS_PTRACE nicolaka/netshoot bash`. Kubernetes: `kubectl debug -it pod --image=nicolaka/netshoot --target=app` (the `--target` matters — without it you land in your own PID namespace and see nothing). Best of all: `bpftrace` on the host sees into every container, because namespaces don't hide from eBPF.

---

**7. %CPU over 100% in top**

**Symptom:** `top` shows your process at 780%. You assume corruption, or that the box is on fire.
**What happens:** By default `top` shows **per-process CPU as a sum across all threads/cores** — 780% is 7.8 cores busy, entirely normal on a 96-core box. Meanwhile the summary line at the top is per-core-averaged (`%Cpu(s)`), so the two numbers are on *different scales in the same screen*. And `%wa` (iowait) is widely misread: it is idle time during which I/O was outstanding — high `%wa` with idle CPU is often fine, and low `%wa` does not mean no I/O problem.
**Fix:** Press `Shift+I` in `top` to toggle Irix mode off and get CPU normalised per-core (780% → 8.1%). Or use `htop`, which is clearer by default. Judge saturation from `/proc/pressure/cpu` and `runqlat`, not from a percentage whose denominator you have to guess.

---

**8. Ephemeral /proc data races your read**

**Symptom:** Your monitoring script throws `FileNotFoundError: /proc/8891/status` intermittently. Or your `%CPU` numbers are wild garbage. Or `ls /proc/*/fd/` explodes with `ESRCH`.
**What happens:** `/proc` is generated at read time from live kernel structures. The process can exit *between* your `readdir` and your `open`. Worse, `/proc/PID/stat` counters are **cumulative jiffies**, not rates — reading once gives you a lifetime total, meaningless as an instantaneous value. And `/proc/PID/environ` is the environment *at exec time*, so it won't reflect anything set since.
**Fix:** Always handle `ENOENT`/`ESRCH` as normal, not exceptional — it means "it exited", which is a valid answer. For rates, take two samples and divide by the interval (this is exactly what `top`/`pidstat` do, and why `top`'s first refresh is always wrong). For consistency across a set of files, prefer purpose-built samplers (`pidstat 1`, `sar`, node_exporter) over hand-rolled `/proc` scraping. Pin the process by holding an fd on `/proc/PID` if you need a stable handle.

---

## Coming from Windows

Start with the thing nobody tells you: **you already have one of the best tracing stories of any OS, and you probably haven't used it.** ETW — Event Tracing for Windows — is not a lesser cousin of eBPF. It's a kernel-integrated, provider-based, low-overhead, always-available tracing framework that predates eBPF by well over a decade, and in some dimensions is still ahead. If you've ever run PerfView or WPR and gotten a full CPU + GC + JIT + disk + network timeline of a .NET process in a couple of clicks, you've used something Linux spent fifteen years catching up to. eBPF is the closest analogue, and the honest framing is convergent evolution, not Linux teaching Windows a lesson.

The difference is real, though. ETW providers are **declared ahead of time** — the app or kernel emits events, you subscribe. eBPF is **attached after the fact** — at 3am you write a program against a kprobe on a kernel function nobody planned to expose, load it into a running production kernel, and get an answer with no restart and no prior instrumentation. ETW gives you a superb map of territory someone already surveyed. eBPF lets you survey territory nobody mapped.

| Windows | Linux | Honest comparison |
|---|---|---|
| Performance Monitor + counters | `/proc/stat`, `/proc/meminfo`, `sar`, node_exporter | Perfmon's counter model is *better designed* — typed, discoverable, self-describing. Linux gives you text you must know how to parse. |
| **Process Explorer / `handle.exe`** | **`lsof -p`, `ls -l /proc/PID/fd/`** | Direct equivalents. Handle answers "who has this file locked"; `lsof` answers the same — except on Linux nothing was locked. See below. |
| Process Monitor (procmon) | `strace` / `opensnoop-bpfcc` | Procmon is *much* nicer: filterable GUI, file+registry+network in one stream, far lower overhead than strace. `opensnoop` is the honest analogue; `strace` is the cheap-and-nasty one. |
| **PerfView / WPR + WPA** | **`perf record` → flame graph** | WPA's timeline and stack viewer are excellent, arguably richer. But flame graphs collapse an entire profile into one glanceable picture, and that compression is the point. Different strengths. |
| ETW providers / `xperf` | tracepoints, kprobes, uprobes, USDT | Conceptually the same layer. eBPF's edge: attach anywhere, aggregate in-kernel, no pre-declared provider. |
| Event Viewer | `journalctl` | journald is closer to Event Viewer than to text logs — both structured, indexed, field-queryable. `journalctl _PID=1234 -o json` is a structured query, exactly like an Event Viewer XPath filter. If you liked those filters, you'll like journald. |
| Sysinternals suite | coreutils, procps, sysstat, bcc | Sysinternals is coherent, signed, curated, from one team. Linux's equivalent is a dozen packages with inconsistent flags. Sysinternals is better *packaged*; Linux's tools are better *composable*. |

Two corrections for Windows habits:

**Files are not locked.** On Windows, deleting a file another process has open fails. On Linux it succeeds instantly — the directory entry vanishes, the inode survives until the last fd closes. This is why `df` says the disk is full while `du` says it's empty: something is holding a deleted 40 GB log. `lsof +L1` finds it. There's no Windows equivalent to this bug because Windows won't let it happen. Restart the holder; the space returns.

**There is no API to call.** Windows exposes state through structured APIs — WMI, perf counters, ETW sessions. You call something, you get typed objects back, PowerShell makes it pleasant. Linux exposes state as text in a filesystem; `grep`, `awk`, and `cat` are your query language. Both choices cost something. Windows' API model gives you types, schemas, versioning, discoverability — you can enumerate available counters and a counter's meaning is documented and stable. Linux's file model gives you universality: any language that can open a file is an observability client, no bindings, no library, no permission model beyond file permissions. The cost is that `/proc` is a space-separated text format extended by accretion for thirty years, that parsing it is a cottage industry, that field 14 of `/proc/PID/stat` means something only because a man page says so, and that every parser breaks differently. Windows makes easy things typed and hard things need a provider. Linux makes everything possible and nothing typed. Neither team was wrong; they optimised for different failure modes.

---

## Terms used

- **ptrace(2)** — The syscall behind `strace` and `gdb`. Lets one process stop, inspect, and resume another. Two stops per traced syscall; the reason `strace` is expensive.
- **D-state (`TASK_UNINTERRUPTIBLE`)** — A task blocked in a kernel path that refuses signal delivery, typically storage or NFS. Counts toward load average. Immune to `SIGKILL` until it unblocks.
- **Load average** — Exponentially-damped count of tasks that are runnable **or** in D-state, over 1/5/15 minutes. On Linux specifically, not a CPU utilisation metric.
- **PSI (Pressure Stall Information)** — `/proc/pressure/{cpu,io,memory}` and per-cgroup `*.pressure`. Percentage of wall time tasks were stalled on a resource. `some` = ≥1 task stalled; `full` = all non-idle tasks stalled.
- **eBPF** — Sandboxed, verified bytecode run inside the kernel at attach points. Aggregates in kernel space, so it observes production without stopping it.
- **Tracepoint / kprobe / uprobe** — Instrumentation points. Tracepoints are kernel-declared with a stable ABI (prefer them); kprobes/uprobes attach dynamically to any kernel or userspace function address — total coverage, no stability guarantee.
- **bcc / bpftrace** — The two eBPF front-ends. bcc = ready-made tools (`execsnoop`, `biolatency`, `runqlat`), suffixed `-bpfcc` on Debian/Ubuntu. bpftrace = DTrace-like language for one-liners.
- **Flame graph** — Aggregated sampled stacks. X-axis is sample population, **not time**; width = share of CPU.
- **Voluntary vs nonvoluntary context switch** — Voluntary: the task blocked itself (I/O, lock). Nonvoluntary: the scheduler preempted it (CPU contention). The ratio in `/proc/PID/status` is diagnostic.
- **`wchar` vs `write_bytes`** — In `/proc/PID/io`: bytes passed to `write()` vs bytes that reached the block layer. The gap is the page cache.
- **journald rate limiting** — `RateLimitBurst` messages per `RateLimitIntervalSec` per service, default 10000/30s. Silently drops the excess.
- **lxcfs** — FUSE filesystem overlaying cgroup-aware `/proc/meminfo` and `/proc/cpuinfo` into containers. Used by LXC/LXD; generally absent from Docker and Kubernetes.
- **nsenter** — Enters selected namespaces of a target PID, letting host binaries operate in a container's network/mount/pid view.

---

## Going deeper

### Immediately relevant
- [Linux Load Averages: Solving the Mystery](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html) — Gregg traces the 1993 patch that made Linux count D-state tasks, with the original author's retrospective. Read before you cite a load average again.
- [The /proc Filesystem — kernel.org](https://docs.kernel.org/filesystems/proc.html) — Authoritative field-by-field reference for `status`, `io`, `smaps_rollup`, `maps`. You will not remember what field 14 of `stat` means.
- [PSI — Pressure Stall Information](https://docs.kernel.org/accounting/psi.html) — The kernel's own docs on `some` vs `full` and pressure triggers. Short, and it replaces load average in your head.
- [proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Same content, in the format you'll reach for from a terminal at 3am.
- [strace(1)](https://man7.org/linux/man-pages/man1/strace.1.html) — Specifically the `-e trace=` syntax (`%file`, `%network`) and `-k`. Filtering is the whole skill.

### Variations worth building
- [Linux eBPF Tracing Tools](https://www.brendangregg.com/ebpf.html) — The canonical map: which tool observes which layer, as one diagram. Work down the list installing and running each on your own box.
- [A thorough introduction to bpftrace](https://www.brendangregg.com/blog/2019-08-19/bpftrace.html) — From `-e` one-liners to real scripts. Build the write-size histogram from this lesson's artifact yourself, then extend it to latency.
- [bcc tutorial](https://github.com/iovisor/bcc/blob/master/docs/tutorial.md) — Walks the canned tools in the order you'd use them during an incident. `biolatency` and `runqlat` are the two to internalise.
- [Flame Graphs](https://www.brendangregg.com/flamegraphs.html) — Generation, reading, and the variants. Off-CPU flame graphs are the direct answer to "slow but not using CPU" — this lesson's artifact, generalised.
- [The USE Method](https://www.brendangregg.com/usemethod.html) — Utilisation, Saturation, Errors for every resource. A checklist that stops you tracing before you've measured.

### Further reading
- [Understand PSI Metrics — Kubernetes](https://kubernetes.io/docs/reference/instrumentation/understand-psi-metrics/) — Why per-cgroup PSI is the only saturation signal that doesn't lie inside a pod, and how to consume it.
- [Debug Running Pods — Kubernetes](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) — `kubectl debug`, ephemeral containers, and `--target` for process-namespace sharing. The distroless answer.
- [journald.conf(5)](https://man7.org/linux/man-pages/man5/journald.conf.5.html) — `RateLimitBurst`, `RateLimitIntervalSec`, `Storage=`, `SystemMaxUse=`. Four settings that decide whether your logs exist when you need them.
- [Control Group v2 — kernel.org](https://www.kernel.org/doc/Documentation/admin-guide/cgroup-v2.rst) — `cpu.max`, `memory.max`, `cpu.stat`, and the `*.pressure` files. The real source of truth `/proc` won't give you. Also the direct on-ramp to L09.

### Bridge to L09

Every uncomfortable moment in this lesson pointed the same direction. `/proc/PID/*` shows only your container's processes — but `/proc/meminfo` shows the host's RAM. `nproc` says 96 while `cpu.max` says 0.5. Your `D`-state process is visible from the host but not from a sibling container. `nsenter -t $PID -n` gets you a container's network view using the host's binary, and `bpftrace` on the host sees straight through every container as though the boundary weren't there.

That's not a set of quirks — it's the mechanism showing through. A container is not a box and not a VM. It's an ordinary Linux process with two things done to it: **namespaces** (what it can *see* — PID, mount, network, UTS, IPC, user) and **cgroups** (what it can *use* — CPU, memory, I/O, PIDs). `/proc` lies inside a container for exactly one reason: it is namespaced for per-PID files and not for system-wide ones, and nobody retrofitted it. L09 takes that apart — you'll build a container by hand with `unshare` and `cgcreate`, no Docker, and watch each isolation property switch on one namespace at a time. After that, every oddity here stops being a gotcha to memorise and becomes an obvious consequence of a mechanism you assembled yourself.
