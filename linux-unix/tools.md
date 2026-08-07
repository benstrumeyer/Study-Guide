---
title: "Linux/Unix — Tools: The Staff Engineer's Instrument Panel"
tags: [linux, unix, tools, observability, debugging, operations]
---

# Linux/Unix — Tools

> The box is always telling you what is wrong. These are the instruments that make it audible — and the discipline of reaching for the right one before you have burned an hour on the wrong one.

Every tool here is, at bottom, a formatter over the kernel state you learned to read directly in [L08](./lessons/L08-observability-proc-strace-and-tracing.md). That is the mental frame to carry: you are never guessing what the box feels, you are reading what it has already written down in `/proc`, in the cgroup files, in the ring buffers. A junior operator runs tools. A staff engineer runs the *right* tool at the right altitude and knows, before the output scrolls, what a healthy answer looks like.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `top` / `htop` | Is anything saturated right now, and who is the load? | First 10 seconds — orientation, not diagnosis |
| `/proc/PID/*` | What is *this specific process* doing, holding, and limited to? | Once you have a suspect PID and need ground truth |
| `ps` | What is the state of every process, and who is whose parent? | Finding zombies, D-state, the real PID-1, orphan trees |
| `vmstat` / `iostat` / `pidstat` | Is the pressure CPU, memory, or disk — and steady or bursty? | Deciding *which resource* before you go deep |
| `dmesg` | Did the kernel kill, fault, or reset something? | Any silent death — exit 137, resets, hardware errors |
| `strace` | Which syscalls is a process making, and which one is failing? | A process that is stuck, slow, or failing with no logs |
| `lsof` | Which files, sockets, and fds does a process hold? | Deleted-but-open disk, fd leaks, "who has port 8080" |
| `ss` | What is the real state of the TCP stack and its queues? | Connection timeouts, accept-queue overflow, TIME_WAIT |
| `ip` | What does the network stack actually think its config is? | Missing routes, wrong interface, namespace wiring |
| `dig` / `getent` | What does DNS resolve to — and does my *app* agree? | Any "works in dig, fails in app" resolution puzzle |
| cgroup files (`cpu.stat`, `memory.events`) | Is the container being throttled or OOM-killed? | Container-shaped incidents — the modern default |
| `perf` / `bpftrace` | Where is the time or the allocation *actually* going? | Production-safe deep profiling when `strace` is too costly |
| `journalctl` / `dmesg -T` | What is the timeline of what the system logged? | Reconstructing "what changed" and when |

---

## Core tools, deeply

### `top` / `htop` — the orientation glance, not the diagnosis

**What it is.** A live formatter over `/proc` that ranks processes by a resource and shows you the system aggregates at the top.

**How a staff engineer actually uses it.** Not to "see what's slow" — to *read the header line and leave*. The load-average triplet against the core count, the CPU breakdown (`us`/`sy`/`wa`/`st`), and the memory line are the entire value. High `wa` means you are blocked on disk, not compute. Nonzero `st` (steal) means the hypervisor is taking your cycles and nothing you do inside the box will help. A load of 16 on 8 cores with CPU at 30% is the classic tell that your "load" is uninterruptible D-state tasks waiting on I/O, not runnable work — exactly the correction from [L08](./lessons/L08-observability-proc-strace-and-tracing.md). You are in and out in ten seconds with a *direction*, not an answer.

**One power move.** Sort by memory and watch the trend across a few refreshes rather than reading one frame — a leak announces itself as monotonic RES growth, whereas allocator arena churn plateaus. A single snapshot cannot tell those apart; three can.

**Blind spot.** It reads the *host's* `/proc`, which is mostly not namespaced. Inside a container it will cheerfully show you the host's cores and the host's memory, so its percentages are computed against the wrong denominator. It cannot see your cgroup limit at all — for that you must read the cgroup files directly.

### `/proc/PID/*` — ground truth for one process

**What it is.** The kernel's own live record of a single process, exported as readable files: `status`, `cmdline`, `fd/`, `maps`, `smaps_rollup`, `limits`, `io`, `stack`, `wchan`.

**How a staff engineer actually uses it.** This is where you go when a tool's *summary* is not enough and you need the primary source. `status` gives you the true state, the real/effective uids, and the voluntary/involuntary context-switch counts (a process being *preempted* constantly looks very different from one *yielding* constantly). `limits` settles "is it hitting `RLIMIT_NOFILE`" without argument. `wchan` and `stack` tell you *what the process is blocked in* when it is stuck in D-state. `smaps_rollup` gives you PSS, the only honest per-process memory number when pages are shared. You read files here precisely because every higher tool is a lossy formatter over them.

**One power move.** `ls -l /proc/PID/fd` turns a leak into a photograph: you see every open descriptor, where it points, and you can count them against `limits`. A deleted-but-open file shows up as `-> /path (deleted)`, which is the disk-full smoking gun from [L04](./lessons/L04-the-filesystem-inodes-links-and-mounts.md).

**Blind spot.** It is a point-in-time snapshot with no history and no rates — it tells you *state*, never *trend*. And because `/proc` is not namespaced, a process's view of `/proc` inside a container includes host-wide files that lie about resources.

### `ps` — the census

**What it is.** A one-shot snapshot of the process table: states, parentage, credentials, start times.

**How a staff engineer actually uses it.** For the *relationships* and the *states*, not the resource numbers. You use it to find the zombie (`Z`) and prove nobody is reaping it, to find the D-state process wedged on I/O, to trace the parent chain and discover that your app is PID 1 and therefore inherits none of the default signal dispositions from [L02](./lessons/L02-processes-fork-exec-and-signals.md). It answers "who is whose parent" and "what state is everyone in," which `top` blurs.

**One power move.** Filter to state and sort by start time to spot the process that has been wedged the longest — the oldest D-state task is usually closest to the root cause, not the newest.

**Blind spot.** It is a still photograph. Rates, throughput, and any sense of change are invisible; a process pegging a core and one asleep can look identical in a single frame if you are not reading the state column.

### `vmstat` / `iostat` / `pidstat` — the resource discriminators

**What they are.** Sampling tools that print one line per interval, turning state into *rate*.

**How a staff engineer actually uses them.** This trio answers the question `top` only gestures at: *which resource*. `vmstat 1` shows you run-queue depth, blocked count, swap-in/swap-out, and the same `wa`/`st` split over time — sustained `si`/`so` means you are swapping and everything else you measure is downstream of that. `iostat -x 1` gives you per-device utilisation and, more importantly, await (latency) and queue depth, so you can say "the disk is saturated" with a number instead of a feeling. `pidstat` attributes it all back to a PID. You run these to *localize to a resource* before you commit to a deep dive, so you do not spend forty minutes profiling CPU on a problem that was disk latency the whole time.

**One power move.** Always discard the first sample. The first line of these tools is a since-boot average, not the current interval — reading it as "now" is a rookie misread that points people at phantom problems. The truth starts on line two.

**Blind spot.** They are per-resource and system- or process-scoped, but they do not know *why* — they will tell you the disk is at 100% util, not which query or which file is driving it. And in a container they read host devices, so per-device numbers may include noisy neighbors you cannot see.

### `dmesg` — the kernel's own confession

**What it is.** The kernel ring buffer: OOM kills, segfaults, filesystem errors, hardware resets, seccomp denials.

**How a staff engineer actually uses it.** This is the *first* place you look when something died silently, because the kernel writes here when it does violence to your process and does not bother telling the process first. The OOM report is the crown jewel — it names the killed PID, the cgroup, the RSS at death, and the `oom_score_adj` that selected the victim. Reading it line by line, as in the [L06](./lessons/L06-memory-page-cache-and-the-oom-killer.md) handle, converts "exit 137 and silence" into a full account of who died and why.

**One power move.** Use the timestamped, human-readable form (`dmesg -T`) so you can line kernel events up against your incident timeline — a filesystem remount-read-only event three minutes before the outage is the whole story, but only if you can see its wall-clock time.

**Blind spot.** It is a *ring* buffer — it overflows, and on a busy or long-lived box the event you need may already have scrolled off. It also has no notion of your application's logic; it reports kernel-visible violence, not a bad SQL query.

### `strace` — the syscall X-ray, used with a scalpel

**What it is.** A `ptrace`-based tracer that prints every syscall a process makes, its arguments, and its return value including the exact `errno`.

**How a staff engineer actually uses it.** Surgically and briefly, never casually. When a process is stuck, `strace` shows you the syscall it is blocked in *right now* — a `read` on an fd that never returns, a `connect` timing out, a `futex` deadlock. When it fails mysteriously, `strace` shows you the failing call and the real errno, which is often "`ENOENT` on a config file you did not know it wanted." The count mode (`strace -c`) is the high-value production use: it summarizes *which* syscalls dominate without printing every one, turning "it's slow" into "it is making four million `stat` calls," the exact move in the [L08](./lessons/L08-observability-proc-strace-and-tracing.md) handle.

**One power move.** Attach to an already-running stuck process, capture a few seconds, and detach — you get the wedged syscall without restarting and destroying the state. But do it on one process, briefly.

**Blind spot — and it is a dangerous one.** `strace` traps into the kernel on *every* syscall, slowing the target by one to two orders of magnitude. Attaching it to a hot production path is how you cause the incident you were investigating. It also cannot see anything that is *not* a syscall — a busy loop in userspace, a bad algorithm, lock contention resolved without a `futex` call are all invisible. When `strace` is too expensive or too blind, you graduate to `perf` and `bpftrace`.

### `lsof` — the fd and file accountant

**What it is.** A lister of open files, sockets, and descriptors across the system, or for one process.

**How a staff engineer actually uses it.** To answer ownership questions that nothing else answers cleanly: who holds port 8080, who is keeping that deleted 40GB log file alive and eating the disk, which process leaked itself up to `EMFILE`. It bridges [L03](./lessons/L03-file-descriptors-pipes-and-redirection.md) and [L04](./lessons/L04-the-filesystem-inodes-links-and-mounts.md) — fds and inodes made visible in one view.

**One power move.** `lsof +L1` lists exactly the files whose link count has dropped to zero but are still held open — the deleted-but-open disk leak, found directly instead of inferred, so you can reclaim the space by truncating through `/proc/PID/fd/N`.

**Blind spot.** It is a snapshot and it can be slow on a busy box because it stats a great deal. It tells you *that* an fd is held, not the application-level reason it was never closed.

### `ss` — the socket truth

**What it is.** The modern socket statistics tool; the successor to `netstat` that reads the kernel's socket state directly.

**How a staff engineer actually uses it.** For the *queues*, which is where the non-obvious network incidents live. `ss -lnt` on a listening socket shows Recv-Q and Send-Q, and on a listener those columns mean the current accept-queue depth and the configured backlog. A Recv-Q pinned at the backlog is accept-queue overflow — the silent SYN-ACK drops from [L07](./lessons/L07-networking-sockets-ports-and-dns.md) that make clients time out while the server logs nothing. You also reach for it to count TIME_WAIT sockets when you suspect ephemeral-port exhaustion, and to prove whether a service bound `127.0.0.1` or `0.0.0.0`.

**One power move.** Watch the listener's Recv-Q under load; if it climbs to the backlog and the kernel's listen-overflow counter increments in lockstep, you have proven overflow rather than guessed it — the exact witness pair the [L07](./lessons/L07-networking-sockets-ports-and-dns.md) handle asks you to catch.

**Blind spot.** It shows socket *state*, not packet-level reality on the wire — for retransmits, RSTs, and handshake failures you drop to `tcpdump`. And it cannot tell you *why* the app is not accepting fast enough, only that it is not.

### `ip` — the network config source of truth

**What it is.** The canonical tool for interfaces, addresses, routes, and namespace wiring.

**How a staff engineer actually uses it.** To settle what the stack *actually believes*, especially inside the namespace maze from [L09](./lessons/L09-namespaces-and-cgroups.md). Which interface owns which address, whether a route to the destination even exists, whether the veth pair is up and wired to the bridge. "The container can't reach the internet" is nearly always a missing route or a down interface that `ip` shows you in one line.

**One power move.** Run it *inside* the target network namespace rather than the host's — the host's view is healthy and irrelevant; the namespace's view is where the missing route lives.

**Blind spot.** It shows configuration and link state, not whether packets are actually flowing or being dropped by a firewall rule elsewhere. Config can be perfect while a filter silently drops traffic.

### `dig` / `getent` — and why you need both

**What they are.** `dig` queries a DNS server directly; `getent hosts` runs the resolution path your *application* actually uses.

**How a staff engineer actually uses them.** Together, as a differential. The trap from [L07](./lessons/L07-networking-sockets-ports-and-dns.md) is that `dig` talks straight to DNS while your app calls `getaddrinfo`, which consults `nsswitch.conf`, may check `/etc/hosts` first, applies search domains from `resolv.conf`, and behaves differently under glibc versus musl. So "`dig` works, app fails" is not a paradox — it means you asked the wrong resolver. `getent hosts` asks the *right* one, the same path the app walks, and its answer is the one that actually matters.

**One power move.** When they disagree, the gap *is* the diagnosis — the difference between them is the `nsswitch`/`hosts`/search-domain logic, and now you know exactly which of those to inspect.

**Blind spot.** Neither shows you resolver *caching* behavior or the `ndots:5` amplification that turns one lookup into five — for that you watch the actual queries with `tcpdump` on port 53 or trace `getaddrinfo`.

### cgroup files — the container verdict

**What they are.** The cgroup v2 control and accounting files: `cpu.stat`, `cpu.max`, `memory.max`, `memory.high`, `memory.events`, `pids.max`, `io.max`.

**How a staff engineer actually uses them.** As the *only* honest source for container resource questions, because `top` and `free` lie inside a container. `cpu.stat`'s `nr_throttled` and `throttled_usec` are the witness for the single most-misdiagnosed modern production condition — CPU throttling, from [L09](./lessons/L09-namespaces-and-cgroups.md), where a service with a one-CPU quota and a host-sized thread pool burns its budget in 20ms and freezes for 80. `memory.events`' `oom_kill` counter and `memory.max` corroborate the `dmesg` OOM story from the inside. When every dashboard says "not CPU bound" and the p99 is still catastrophic, these files are where the truth lives.

**One power move.** Read `nr_throttled` before and after a load interval; if it climbs while average CPU utilisation sits at 30%, you have caught throttling red-handed — the evidence the whole industry's dashboards routinely miss.

**Blind spot.** They tell you the *limit was hit*, not whether the limit is *wrong* — that judgment (is the quota too low, or is the thread pool sized from the wrong core count) is yours to make. And they are cgroup-v2 paths; a v1 host arranges the same information differently.

### `perf` / `bpftrace` — deep profiling that survives production

**What they are.** `perf` samples stacks and hardware counters at low overhead; `bpftrace` and the bcc tools run small eBPF programs in the kernel to answer targeted questions.

**How a staff engineer actually uses them.** When `strace` is too slow or too blind. `perf` sampled at a modest rate gives you a flame graph of where CPU time actually goes — including the userspace busy loops `strace` cannot see — at an overhead you can run on a live box. eBPF lets you ask a precise question ("histogram of read latency on this device," "who is calling this function and how often") and pay almost nothing, because the aggregation happens in the kernel and only the summary crosses to userspace.

**One power move.** Reach for an existing bcc tool before writing a `bpftrace` one-liner — the common questions (block I/O latency, run-queue latency, TCP retransmits) already have purpose-built, battle-tested tools, and the incident is not the time to debug your own tracer.

**Blind spot.** eBPF's safety and availability depend on kernel version and configuration; an older or locked-down kernel may not offer the probe you want. And sampling profilers show you *where* time goes statistically, not a deterministic trace of one specific slow request.

---

## Choosing under pressure

**"A container died with exit 137 and no logs."** `dmesg -T` first — the OOM report names the victim, the cgroup, and the RSS at death. Then the cgroup `memory.events` `oom_kill` counter to confirm it was the cgroup killer, not the global one. Do *not* start with `strace`; the process is already dead. See [L06](./lessons/L06-memory-page-cache-and-the-oom-killer.md).

**"p99 latency tripled but CPU sits at 30%."** Suspect throttling before anything else. `cpu.stat` `nr_throttled` is the direct witness; if you are not in a container, `vmstat` and `iostat` to find the saturated resource, because saturation shows up as latency long before any utilisation gauge looks alarming. This is the [L10](./lessons/L10-production-debugging-the-systematic-method.md) reflex: read pressure, not percentages.

**"Clients time out connecting, the server logs nothing."** `ss -lnt` on the listener — Recv-Q pinned at the backlog is accept-queue overflow, the silent SYN-ACK drops from [L07](./lessons/L07-networking-sockets-ports-and-dns.md). The server is genuinely blind to this, so the socket queue is your only witness.

**"The disk is full but nothing is on it."** `du` disagrees with `df` because a daemon holds an fd to a deleted file. `lsof +L1` finds it directly; reclaim by truncating through `/proc/PID/fd/N`. See [L04](./lessons/L04-the-filesystem-inodes-links-and-mounts.md).

---

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation — you configure the box to preserve evidence *before* you need it, so the 3am version of you inherits a witness instead of a mystery.

- **Persist the kernel log across reboots.** A ring buffer that scrolls away, or an OOM report lost to a restart, is evidence you will wish you had. Configure journald to keep kernel messages on durable storage so `dmesg`'s story survives the very reboot the incident triggers.

- **Fix stdio buffering before it eats your logs.** The [L03](./lessons/L03-file-descriptors-pipes-and-redirection.md) trap — stdout silently switches to block-buffered the moment it is a pipe rather than a terminal, so logs vanish under `docker logs` until the process flushes or dies. Force line buffering (or unbuffered output) in your runtime *before* an incident, or you will be debugging blind precisely when you cannot afford to.

- **Set `oom_score_adj` deliberately.** Decide *now* which process should die first under memory pressure. The OOM killer will make the choice for you if you do not, and its default heuristic may pick your most important process. Adjusting the score is how you make the sacrifice predictable.

- **Right-size thread pools from the cgroup, not the host.** The [L09](./lessons/L09-namespaces-and-cgroups.md) throttling disaster is a configuration bug you can prevent: a cgroup-unaware runtime reads the host's core count from `/proc` and sizes its pool for 64 cores inside a one-CPU quota. Configure the runtime to honor the cgroup CPU limit before you deploy, and the throttling incident never happens.

- **Instrument saturation, not just utilisation.** Pressure Stall Information (PSI) shows resource contention as it begins, long before a utilisation percentage looks alarming. Wire PSI and the cgroup accounting counters into your dashboards ahead of time, because the entire argument of [L10](./lessons/L10-production-debugging-the-systematic-method.md) is that saturation is the early signal and percentages are the lagging one.

- **Keep the deep tools installed and permitted.** `perf`, `bpftrace`, and the bcc suite need kernel features and privileges that a locked-down image may not grant. Confirm they work on a healthy box during business hours — the incident is not the moment to discover your production kernel was built without the probe you need.

---

For the vocabulary behind every term here, see [concepts.md](./concepts.md) and the [dictionary](./dictionary.md). For the method that decides *which* instrument to pick up and in what order, see [debug.md](./debug.md).
