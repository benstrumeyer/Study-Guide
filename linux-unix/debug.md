---
title: "Linux/Unix — Debugging at Staff Level"
tags: [linux, unix, debugging, production, incident-response, operations]
---

# Linux/Unix — Debugging at Staff Level

> The box already knows what is wrong. Debugging at this layer is not detective inspiration — it is a disciplined refusal to guess, a method that survives 3am when your intuition has become a liability.

Everything in the [concepts ladder](./concepts.md) was mechanism. This is method, and method is what actually saves you, because the default human move under pager pressure — change something and see if it helps — destroys evidence and routinely stacks a second incident on top of the first. What follows is how a staff engineer works a Linux incident: the failure modes to expect, the order to look in, how to halve the search space, the nightmare bugs and how to corner them, the false trails that waste afternoons, and the judgment about when to stop root-causing and stabilize.

---

## How this layer fails

The Linux layer has a signature: **it fails silently and blames the wrong thing.** The characteristic modes, each specific to this substrate:

- **Death by kernel, no application log.** The kernel does violence to your process — OOM kill, `SIGKILL`, a segfault — and does not tell the process first, because there is nothing to tell after the fact. You get exit 137 and silence. The account exists, but it is in `dmesg` and `memory.events`, not your logs. See [L06](./lessons/L06-memory-page-cache-and-the-oom-killer.md).

- **The container that ignores `SIGTERM`.** PID 1 inherits no default signal dispositions ([L02](./lessons/L02-processes-fork-exec-and-signals.md)), so an app that never installs a handler simply ignores the graceful-shutdown signal, runs until the 10-second grace expires, and gets `SIGKILL`'d mid-write. Presents as "slow shutdown" and "occasional data corruption on deploy."

- **Silent queue drops.** The accept queue overflows and the kernel drops the SYN-ACK ([L07](./lessons/L07-networking-sockets-ports-and-dns.md)). The client sees a timeout; the server logs nothing, because from the application's perspective the connection never arrived. The only witnesses are `ss` Recv-Q and a kernel counter.

- **The resource that lies.** `/proc` is mostly not namespaced ([L08](./lessons/L08-observability-proc-strace-and-tracing.md), [L09](./lessons/L09-namespaces-and-cgroups.md)), so inside a container `top`, `free`, and `nproc` report the host's resources. Runtimes size thread pools from the wrong number and then throttle themselves — and every host-level dashboard agrees the box is fine.

- **CPU throttling that reads as "not CPU bound."** The cgroup quota is per-100ms-period, not a speed limit ([L09](./lessons/L09-namespaces-and-cgroups.md)). Burn the budget in 20ms, freeze for 80. p99 is catastrophic, average utilisation is 30%, and every dashboard says the CPU is idle.

- **Disk full with nothing on it.** A deleted-but-open file ([L04](./lessons/L04-the-filesystem-inodes-links-and-mounts.md)): the link count hit zero but an fd still holds the inode, so the space is not reclaimed. `df` says full, `du` says empty, and the gap between them *is* the bug.

- **The resolver disagreement.** `dig` works, the app fails, because they walk different resolution paths ([L07](./lessons/L07-networking-sockets-ports-and-dns.md)). Not a paradox — a wrong-question error.

The unifying lesson: at this layer, the *symptom* almost never names the *cause*, and the cause has almost always written itself down somewhere you have to know to look.

---

## The triage sequence — the first fifteen minutes

Order is not arbitrary here; each step is chosen to either stabilize the search or eliminate the largest class of causes cheaply. Work it top to bottom.

**First: decide stabilize vs diagnose, and snapshot before you touch anything.** This is the explicit first decision from [L10](./lessons/L10-production-debugging-the-systematic-method.md). If the incident is actively burning users, mitigation comes first — but a restart is an evidence-destroying operation, so grab the snapshot *before* you pull the trigger (see "When to stop," below). You cannot re-run a production state you have already rebooted away.

**Second: ask what changed, before you ask what is broken.** A deploy, a config push, a traffic shift, a certificate rotation, a dependency's incident. Most production failures are correlated with a change, and finding the change is faster than deriving the fault from first principles. Your deploy log and `journalctl`'s timeline are the instruments; the goal is a suspect window.

**Third: orient with one glance at saturation, not utilisation.** Ten seconds in `top` — load against core count, the `us`/`sy`/`wa`/`st` split, the memory line. You are reading for *saturation signals*: high `wa` (blocked on disk), nonzero `st` (hypervisor stealing cycles), load far above cores with low CPU (D-state pile-up). Saturation shows up as latency long before any utilisation gauge looks alarming — that is the whole reason this step reads pressure, not percentages.

**Fourth: if it is container-shaped, check the cgroup verdict immediately.** In the modern default, the answer is often "throttled" or "OOM-killed," and the host tools will actively mislead you. `cpu.stat` `nr_throttled` and `memory.events` `oom_kill` settle it in one read. Skipping this step is the single most common way to waste an hour on a host-level red herring.

**Fifth: localize to one resource with the discriminators.** `vmstat`/`iostat`/`pidstat` (discarding the first, since-boot sample) to say with a *number* whether the pressure is CPU, memory, or disk. Only now, with the resource identified, do you commit to the expensive deep dive — `strace`, `perf`, `/proc/PID` spelunking — pointed at the right thing.

The discipline is that you never skip to step five. Every incident where someone spent forty minutes profiling CPU on a disk-latency problem is an incident where they jumped past steps three and five.

---

## Localizing the fault — cutting the search space in half

Bisection at this layer has a few reliable blades:

- **Bisect the resource ladder.** CPU, memory, disk, network, application — the USE method sweep ([L10](./lessons/L10-production-debugging-the-systematic-method.md)). Each rung you clear with a *measurement* (not a guess) halves what remains. The order matters because lower resources cause higher-level symptoms: swapping ([L06](./lessons/L06-memory-page-cache-and-the-oom-killer.md)) makes everything above it look slow, so clear memory before you suspect the application.

- **Bisect the boundary: kernel side or userspace side?** One `strace` answers this. If the process is wedged in a syscall, the fault is below the boundary (blocked I/O, a lock, a timeout). If it is burning userspace with few syscalls, `strace` goes quiet and you graduate to `perf` — the silence itself is the bisection result.

- **Bisect the stack, not the app.** For a resolution failure, `dig` versus `getent` splits the world: agree, and DNS itself is fine and the fault is upstream; disagree, and the fault is precisely in the `nsswitch`/`hosts`/search-domain logic between them ([L07](./lessons/L07-networking-sockets-ports-and-dns.md)). One comparison eliminates half the possibility space.

- **Bisect the namespace boundary.** For container networking, run `ip` and your probe *inside* the target namespace versus on the host ([L09](./lessons/L09-namespaces-and-cgroups.md)). Works on the host and fails inside means the fault is in the namespace wiring — the veth, the route, the bridge — not the network at large.

- **Bisect time with the change log.** If you have a suspect window from "what changed," the fault is almost certainly inside it. Binary-search deploys or config versions across that window rather than reading code forward from nothing.

The through-line: every good bisection here replaces a *belief* with a *measurement* that eliminates half the candidates. If a step does not halve the space, it is not a bisection, it is a guess wearing a lab coat.

---

## The hard bugs

**The intermittent OOM under page-cache pressure.** A service that reads large files gets OOM-killed occasionally, with plenty of "free" memory by naive reading. The trap: page cache counts against the cgroup limit ([L06](./lessons/L06-memory-page-cache-and-the-oom-killer.md)), so a file-reading service can be killed for the crime of reading files, and `free`'s `available` column tells a story that `memory.max` does not honor. **Corner it** by reading `memory.events` and the `dmesg` OOM report together, and by understanding that reclaimable cache and RSS are both charged to the cgroup — the "free" memory was never free to *you*.

**CPU throttling masquerading as a slow dependency.** p99 quadruples, and because the freeze is periodic and brief, it looks like sporadic slowness in whatever the service calls. Engineers chase the downstream dependency for days. **Corner it** by reading `nr_throttled` before and after a load interval ([L09](./lessons/L09-namespaces-and-cgroups.md)); climbing throttle counts against 30% average utilisation is the confession. The root cause is almost always a thread pool sized from the host's core count inside a small quota.

**The deadlock that `strace` cannot see.** Two threads contend on a userspace lock that resolves without a `futex` syscall, or spin in a busy loop. `strace` shows nothing — no syscalls, no errors, just a process eating a core in silence. **Corner it** with `perf` sampling to get the stack where the time actually goes, or read `/proc/PID/stack` and `wchan` to see where each thread is parked. The absence of syscalls is itself the clue that the problem lives entirely above the kernel boundary.

**The reparenting / zombie heisenbug.** A process leaks zombies ([L02](./lessons/L02-processes-fork-exec-and-signals.md)) because PID 1 in the container is the app, not an init, and it never reaps orphans reparented to it. The fd or PID table slowly fills; the failure is `EMFILE` or `pids.max` hours later, far from the cause. **Corner it** with `ps` filtered to `Z` state and a look at whether PID 1 is a real init — the fix is often a proper init as PID 1, not a code change.

**The TIME_WAIT / ephemeral-port exhaustion cliff.** Under high connection churn, new outbound connections start failing all at once as the ephemeral port range fills with `TIME_WAIT` sockets ([L07](./lessons/L07-networking-sockets-ports-and-dns.md)). It is a cliff, not a slope — fine until it is catastrophic. **Corner it** by counting socket states in `ss`; a wall of `TIME_WAIT` against a narrow port range is the picture. The honest fix is connection reuse, not resurrecting the long-deprecated recycle knobs.

---

## False trails

Symptoms at this layer that reliably point people at the *wrong* cause:

- **"Load average is high, so the CPU is overloaded."** Load counts uninterruptible D-state tasks, not just runnable ones ([L08](./lessons/L08-observability-proc-strace-and-tracing.md)). Load of 8 on 8 cores can mean the disk is dying, not that compute is saturated. Check `wa` and `iostat` before you blame the CPU.

- **"`free` shows almost no memory available, we're about to OOM."** Most of it is page cache, which is reclaimable. The `available` column, not `free`, is the honest number ([L06](./lessons/L06-memory-page-cache-and-the-oom-killer.md)). Chasing a memory leak here leads nowhere because there is no leak.

- **"`dig` resolves fine, so DNS is healthy."** `dig` is not the resolver your app uses ([L07](./lessons/L07-networking-sockets-ports-and-dns.md)). `getent hosts` is. "`dig` works" eliminates nothing about the application's actual resolution path.

- **"Average CPU is 30%, so it is not CPU bound."** The average hides the periodic throttle freeze ([L09](./lessons/L09-namespaces-and-cgroups.md)). Averages are the enemy of throttling diagnosis; `nr_throttled` is not.

- **"The mode bits are right, so it can't be permissions."** The permission check is a chain of independent gates ANDed together — discretionary bits, then capabilities, then the LSM, then seccomp ([L05](./lessons/L05-users-groups-and-capabilities.md)). Correct mode bits with an `EACCES` means something *further down the chain* denied you, and it wrote about it in the audit log.

- **"RSS is climbing, so we have a memory leak."** Allocator arenas grow RSS by design and plateau ([L06](./lessons/L06-memory-page-cache-and-the-oom-killer.md)). A leak grows without bound; arena churn levels off. One snapshot cannot tell them apart — you need the trend, and you need PSS from `smaps_rollup`, not RSS, when pages are shared.

- **"The first line of `vmstat`/`iostat` shows the problem."** That line is a since-boot average, not the current interval. The truth starts on the second sample; reading line one as "now" invents phantom problems.

---

## When to stop debugging

The hardest staff judgment is knowing that *root cause is not the priority — restored service is*. You stop diagnosing and stabilize when: the incident is actively harming users and you have a mitigation with acceptable risk; you have gathered enough evidence to reproduce or investigate offline; or continued live diagnosis itself threatens stability (attaching `strace` to a hot path, as [L08](./lessons/L08-observability-proc-strace-and-tracing.md) warns, can *cause* the incident). Mitigate first is almost always correct.

But mitigation destroys evidence, so the staff move is to **preserve the witness before you stabilize.** Before the restart that will erase the state:

- **Snapshot the volatile evidence.** Save the `dmesg` output, the relevant `/proc/PID/*` files (`status`, `fd/`, `maps`, `stack`), the cgroup counters (`cpu.stat`, `memory.events`), the `ss` socket state, and a `ps` census. These vanish on reboot and cannot be reconstructed.
- **Capture one trace if it is cheap and safe.** A brief `strace -c` or a short `perf` sample on the suspect process, if it will not deepen the incident — a few seconds of evidence can save a day of guessing after the state is gone.
- **Record the timeline.** What changed, when the symptom started, what you observed, what you did. The postmortem depends on this and memory does not survive an all-nighter.

Then mitigate — restart, roll back, shed load, fail over — and move the diagnosis off the critical path. Close the incident with the *systemic* fix ([L10](./lessons/L10-production-debugging-the-systematic-method.md)): the limit, the alert, the corrected default, the proper init as PID 1 — not the one-off patch that makes this instance go away while leaving the next one armed. And hold every hypothesis to the standard of *tested*, not *plausible*: the fix you cannot prove with a measurement is a story, not a solution.

---

## See also

- [tools.md](./tools.md) — the instruments each move above reaches for, and their blind spots
- [concepts.md](./concepts.md) — the mechanism ladder underneath every failure mode here
- [L10: production debugging — the systematic method](./lessons/L10-production-debugging-the-systematic-method.md) — the method this playbook operationalizes
- [L08: observability — /proc, strace, and tracing](./lessons/L08-observability-proc-strace-and-tracing.md) — how to read the evidence the box has already written down
- [Docker — Containers](../docker/_index.md) — the abstraction whose PID-1 and overlayfs behaviours these failures explain
- [Kubernetes — Container Orchestration](../kubernetes/_index.md) — what a `resources.limits` block actually does to a process down here
