---
title: "Operating Systems for Developers — Tools: The Staff Engineer's Instrument Panel"
tags: [operating-systems, tools, reference]
---

# Operating Systems for Developers — Tools

> The instruments that turn "the process is weird" into a specific, named fact about what your code is asking the machine — and the ones you wire up *before* the incident, because the incident is not the time to add logging.

Every tool below reads one of the primitives from the [concepts ladder](./concepts.md): processes and threads, the scheduler's states, virtual vs. resident memory, the file-descriptor table, the syscall boundary, signals, and I/O readiness. None of them is magic. Each one answers a single question about the live machine, and the staff move is knowing which question you're actually asking before you type. A junior runs five tools and stares at the output. A staff engineer forms one hypothesis — "this is fd exhaustion," "this is a blocking syscall," "this is swap" — then reaches for the *one* tool that confirms or kills it.

A note before the panel: exact flags differ across Linux distributions, macOS, and BSD, and some tools (`strace`, `/proc`) are Linux-only while others have cousins elsewhere (`dtruss`/`dtrace` on macOS, `truss` on some Unixes). This doc names capabilities and the canonical Linux tool; when you're on a different platform, reach for the equivalent rather than assuming the flag.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `top` / `htop` | Who is eating CPU or memory *right now*, and is the machine swapping? | First glance at any live "the box is slow/hot" problem |
| `ps` | What is the exact state, memory, and parentage of these specific processes? | You already know roughly which process and want ground truth, scriptable |
| `/proc/<pid>/` | What is the kernel's own record of this process — maps, fds, status, limits? | You need the truth no summarizing tool is showing you |
| `lsof` | What files, sockets, and pipes does this process (or this port) have open? | Fd leaks, "too many open files," "what's holding this file/port" |
| `strace` (Linux) | What syscalls is this process making, with what arguments and errors? | A process "hangs" or "fails for no reason" — make it legible |
| `free` / `vmstat` | Is the *whole machine* short on memory, and is it paging to disk? | Distinguishing one greedy process from a system-wide memory crunch |
| `/proc/<pid>/limits`, `ulimit` | What ceilings (fds, memory, stack) is this process running under? | Before you blame a leak — maybe the limit is just low |
| Container introspection (`docker stats`, cgroup files under `/sys/fs/cgroup/`) | Is a container being OOM-killed or CPU-throttled by its cgroup? | A containerized service stalls or dies on an idle host |

---

## Core tools, deeply

### `top` / `htop` — the situational-awareness glance

**What it is:** a live, self-refreshing dashboard of every process, sorted by resource use, with system-wide totals for CPU, memory, and swap at the top.

**How a staff engineer actually uses it:** not by staring at the big number, but by reading the *shape* of the load. The tutorial teaches "look at %CPU." The real read is the load average versus core count, the split between user time and system (kernel) time, and — the line almost everyone ignores — I/O wait. High user CPU says your code is compute-bound (ladder rung 2). High system CPU says you're hammering the kernel, which usually means too many syscalls (rung 6). High I/O wait with low CPU means the cores are idle *waiting on disk or network* — adding threads there will not help. And the swap line is the silent killer: a machine that has started paging looks "slow" everywhere at once, and no per-process CPU number explains it until you notice swap is non-zero and climbing.

**One power move:** switch the view to show threads and per-core breakdown. A process pinned at "100% CPU" on an 8-core box might be one hot thread (a CPU-bound loop that can't be parallelized) or eight threads at 100% each (genuinely saturating the machine). Those are completely different problems — one needs an algorithm, the other needs backpressure or fewer workers — and the aggregate number hides which you have. In `htop` you toggle thread display; in `top` you enable per-core and per-thread views. This single distinction, threads vs. cores, is rung 2 made visible.

**Its blind spot:** `top` tells you *that* a process is using CPU or memory, never *why*. It cannot show you which function is hot, which allocation is leaking, or which syscall is blocking. It's a smoke detector, not a map of the fire. The instant `top` has told you *which* process and *which* resource, you must switch tools — staying in `top` and watching numbers wiggle is how an hour disappears.

### `ps` — the precise, scriptable snapshot

**What it is:** a one-shot listing of processes and their attributes — PID, parent PID, state, VSZ, RSS, start time, command — that you can filter and format exactly.

**How a staff engineer actually uses it:** `ps` is what `top` is not — scriptable and precise. You use it to answer pointed questions: which processes are in the `D` state (uninterruptible sleep — blocked in a syscall on slow storage, rung 2 + 6)? Which have a parent PID of 1 (orphans that got re-parented to init, rung 7)? Which are zombies (state `Z`, a dead child the parent never reaped)? You reach for a specific output format so the columns you care about — RSS, state, PPID, thread count — line up for grep and comparison over time.

**One power move:** capture RSS for a suspect process on a schedule — the same `ps` invocation every 30 seconds into a log — and diff the numbers. A leak is a straight line up over minutes; a healthy process oscillates around a plateau. This turns "I think memory is growing" into a slope you can point at, and it's the cheapest leak detector that exists — no profiler, no instrumentation, just RSS over time. This is the manual version of the setup move below.

**Its blind spot:** `ps` is a single frozen frame. It cannot show a trend, a spike between samples, or anything that happened before you ran it. A process that leaks in bursts, or that was killed a minute ago, is invisible. For trends you sample repeatedly (see above) or you needed instrumentation already running.

### `/proc/<pid>/` — the kernel's own paperwork

**What it is:** on Linux, a virtual filesystem where each running process has a directory exposing the kernel's internal bookkeeping as readable files — `status`, `maps`, `fd/`, `limits`, `stack`, `cmdline`, and more.

**How a staff engineer actually uses it:** this is the ground-truth layer you drop to when a friendly tool is summarizing away the detail you need. `/proc/<pid>/status` gives the real memory breakdown (including RSS and VSZ) and the thread count. `/proc/<pid>/fd/` is a directory of symlinks — one per open descriptor — so you can literally see that fd 7 points at a socket and fd 200 points at a log file the code forgot to close (rung 5). `/proc/<pid>/maps` shows every mapped memory region: text, heap, stack, and each `mmap`'d file (rungs 3–4). `/proc/<pid>/limits` shows the actual ceilings this process runs under. Nothing is interpreting or rounding for you here — it's the kernel's record, verbatim.

**One power move:** count the entries in `/proc/<pid>/fd/` and compare against the process's fd limit from `/proc/<pid>/limits`. If open descriptors are at 90% of the ceiling and climbing, you have found an imminent `EMFILE` crash *before* it happens (rung 5) — and the symlinks in `fd/` tell you exactly what kind of thing is leaking (all sockets to one host? all handles to one file?), which points straight at the buggy code path.

**Its blind spot:** `/proc` is Linux-specific and it is still a snapshot per read — it shows the current state, not the history of how the process got there. And it's verbose enough that scanning it by eye without a hypothesis wastes time; you go to `/proc` to *confirm* a specific fact, not to browse.

### `lsof` — what is open, everywhere

**What it is:** "list open files," which on a Unix system means nearly everything, since regular files, sockets, pipes, and devices are all descriptors (rung 5). It maps the open-descriptor tables of processes to the actual resources behind them.

**How a staff engineer actually uses it:** two directions. Forward: "what does this process have open?" — to hunt an fd leak or see which sockets a server is holding. Backward: "who has *this* open?" — which process is bound to a port, which process is pinning a file you can't delete, which process still holds a handle to a deleted-but-not-freed file (the classic "disk is full but I deleted the logs" — a process still holds the unlinked file open, so the blocks aren't reclaimed until it closes or dies). That backward query is the one juniors don't know exists and staff reach for constantly.

**One power move:** when a deploy fails with "address already in use," `lsof` on the port name the exact PID still bound to it — usually a previous instance that didn't shut down cleanly (which loops right back to the signal-handling problem in rung 7: it ignored `SIGTERM`). You've found both the immediate blocker and the root cause in one query.

**Its blind spot:** `lsof` is a snapshot and can be slow on a busy machine (it walks every process's descriptor table). It tells you *what* is open, not *why* the code opened it or forgot to close it — that's a code question. And on a machine with tens of thousands of descriptors, an unfiltered `lsof` is a firehose; you narrow to a PID, a port, or a file or it's noise.

### `strace` — the syscall confessional (Linux)

**What it is:** a tool that intercepts and prints every system call a process makes — name, arguments, return value, and error code (rung 6). It is the single most illuminating tool in this whole domain, because the syscall boundary is where your code stops being private and starts asking the kernel for things.

**How a staff engineer actually uses it:** a process that "just hangs" is a black box until you attach a syscall tracer and see it sitting in a `read` on a socket that will never deliver, or blocked on a lock, or retrying a failing `connect`. A process that "fails for no reason" reveals itself failing an `open` with `ENOENT` (wrong path) or `EACCES` (permissions) — the errno *is* the answer. And a process that's mysteriously slow shows its hand as either one slow blocking syscall or millions of tiny ones (the un-buffered-I/O signature: a thousand one-byte `write`s instead of one big one, each paying the full user→kernel crossing cost from rung 6). Staff engineers reach for the summary mode that counts syscalls and totals time-per-syscall, because "where is the time going at the OS level" is answered in one screen.

**One power move:** attach to an *already-running, already-stuck* process rather than launching under the tracer. When production is hung right now, you attach by PID, watch a few seconds of syscalls, see exactly what it's blocked on, and detach. You've diagnosed a live hang without restarting it — and without destroying the very state you needed to see.

**Its blind spot:** `strace` only sees the kernel boundary. Pure user-space work — a tight CPU loop, a busy-wait, a garbage-collection pause, a spin on a userspace lock — makes *no* syscalls, so the trace goes silent exactly when the process is busiest. If `strace` shows nothing happening but the CPU is pegged, that's your signal the problem is above the syscall line, and you switch to a profiler. Also: tracing has real overhead and changes timing, which can mask or move race conditions (see the heisenbug warning in [debug.md](./debug.md)).

### `free` / `vmstat` — the whole-machine memory and paging view

**What it is:** `free` summarizes total, used, and available memory and swap; `vmstat` adds a live per-interval view of paging activity, run/blocked process counts, and CPU split.

**How a staff engineer actually uses it:** to answer the question `top`'s per-process view can't — is *the machine* short on memory, and is it paging? The critical column in `vmstat` is swap-in/swap-out activity: sustained non-zero paging means active pages are being pushed to disk and faulted back (rung 3), and every such fault is a slow disk read wearing a memory-access costume. That's the difference between "one process is big" (fixable by fixing that process) and "the whole box is thrashing" (every process is slow, and the fix is more RAM or less demand). The run/blocked counts also expose whether tasks are piling up waiting on the CPU versus waiting on I/O.

**One power move:** read *available* memory, not *free* memory. "Free" looks alarmingly low on a healthy Linux box because the kernel uses spare RAM as file cache — and will instantly give it back under pressure. The "available" figure is the honest estimate of what a new allocation can claim. Countless false "we're out of memory!" alarms are just someone reading the wrong column; knowing this is a five-second credibility win in an incident channel.

**Its blind spot:** these are machine-wide aggregates — they tell you the system is under memory pressure but not *which* process caused it. You confirm the culprit back in `top`/`ps` by RSS. And "available" is an estimate, not a guarantee, for pathological allocation patterns.

### Limits and ceilings — `ulimit`, `/proc/<pid>/limits`, cgroups

**What it is:** the configured caps a process runs under — max open files, max memory, stack size, max processes — set per-process (`ulimit`, visible in `/proc/<pid>/limits`) and, for containers, by cgroups.

**How a staff engineer actually uses it:** as the sanity check *before* declaring a leak or a bug. "Too many open files" might be a genuine descriptor leak — or it might be a perfectly healthy server run under a default limit that's simply too low for its connection count. Checking the actual limit first tells you whether to hunt a leak in the code or raise a ceiling in the config. Same for memory: a container "OOM-killed" at 512 MB isn't necessarily leaking — it may just need more than its cgroup ceiling allows for its real working set (rung 10).

**One power move:** when a container mysteriously dies, read its cgroup memory limit and its peak memory usage from the cgroup accounting files before touching the application code. If peak sat right at the limit, the kernel's OOM killer enforced the cgroup ceiling — that's an *infrastructure* fact (raise the limit or shrink the workload), not an application bug, and you've saved yourself a day of profiling a process that was behaving correctly for the box it was given.

**Its blind spot:** limits tell you the ceiling, never whether hitting it is legitimate. A process at its fd limit could be leaking *or* genuinely need that many; the limit check narrows the question but the code still has to answer it.

---

## Choosing under pressure

The panel is only useful if you know which instrument to grab first. The four situations that cover most OS-level incidents:

**"The box is slow / hot."** Start at `top`/`htop` and read the *shape*. High user CPU → a profiler and the code (rung 2). High system CPU → `strace` to find the syscall storm (rung 6). High I/O wait → it's disk or network, not CPU; look at what's blocked (`ps` for `D`-state processes). Non-zero, climbing swap → `free`/`vmstat`, it's a memory problem masquerading as a CPU problem (rung 3). One tool, one branch — don't run all four.

**"Memory keeps climbing."** Confirm it's real first: sample RSS with `ps` over a few minutes and look for a straight-line slope, not a plateau. Then split the question — is it *your process's* heap (rung 4, growing RSS in `/proc/<pid>/status`) or is *the machine* under pressure and paging (rung 3, `vmstat` swap activity)? Those have different fixes. Only after you've localized do you reach for an allocation profiler.

**"Too many open files" / a resource won't release.** Straight to `lsof` (or `/proc/<pid>/fd/`) to see *what* is open and in what proportion, and `/proc/<pid>/limits` to see the ceiling. The mix of descriptors names the leaking code path (all sockets to one host → a connection pool that never closes). For "port already in use" or "can't delete this file," use `lsof`'s backward query to find who's holding it.

**"The process is hung / doing nothing."** Attach `strace` to the live PID and watch. If it's blocked in a syscall, the trace names exactly which one and on what (rung 6). If the trace is *silent* but CPU is pegged, the work is in user space — detach and go to a profiler. If it's silent *and* CPU is idle, it's waiting on something external (a lock, a peer that went away, a `read` that'll never return) — and the last few syscalls before the silence usually name what.

---

## Setup that pays rent

The staff move is that most of this diagnosis should be possible *without* SSH-ing into a hurting box at 3 a.m., because you instrumented before you needed to. The incident is not the time to add logging.

- **Sample the fundamentals continuously, before you need them.** RSS, fd count, thread count, and CPU per process, logged on an interval, turn every future "when did this start?" from a guess into a graph. The cheapest version is a cron-driven `ps`/`/proc` sampler; the richer version is a metrics agent. Either way, the leak's slope is already recorded when you go looking — you are not starting the clock at the moment of pain.

- **Export the ceilings as metrics, not just the usage.** Graphing fd *count* is half the picture; graph it *against the fd limit* so the alert fires at 80% of the actual ceiling, not at some guessed absolute number. Same for memory against the cgroup limit. An alert that knows the ceiling predicts `EMFILE` and OOM-kills days ahead instead of paging you after the crash.

- **Make graceful shutdown real and tested (rung 7).** Trap `SIGTERM`, stop accepting new work, drain in-flight requests, then exit — and actually test that the process dies cleanly within the orchestrator's grace period. Half the "port already in use" and "won't stop" incidents are a service that ignored `SIGTERM` and had to be `SIGKILL`ed, leaving state behind. This is config you write once and it prevents a recurring class of 3 a.m. pages.

- **Keep the tracing tools installed in the image.** A stripped production container with no `strace`, no `lsof`, no `procps` is a box you cannot interrogate when it's on fire — and you'll be trying to install packages into a dying container while customers wait. Bake the instruments into the image (or have a sidecar/debug image ready) so the panel is available the moment you need it.

- **Alert on the leading indicators, not the crash.** Swap activity climbing, fd count approaching the limit, `D`-state process count rising, RSS slope turning positive and staying positive — these all precede the outage they cause. Wiring alerts to the *precursors* (see the SLO discipline in [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md)) buys you the minutes to mitigate before customers ever notice.

---

For how to *use* these instruments once something is actually broken — the triage order, the bisection strategies, the classic nightmare bugs — see [the debugging playbook](./debug.md). For the primitives every tool here reads, keep [concepts.md](./concepts.md) open beside you.
