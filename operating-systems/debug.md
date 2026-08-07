---
title: "Operating Systems for Developers — Debugging at Staff Level"
tags: [operating-systems, debugging, playbook]
---

# Operating Systems for Developers — Debugging at Staff Level

> When a process hangs, leaks, thrashes, or dies for "no reason," the answer is always one of the ladder's primitives misbehaving — this is how a staff engineer localizes which one, corners the nightmares, and knows when to stop root-causing and stabilize.

OS-level bugs feel like bad luck to developers who treat the kernel as an opaque floor. They aren't. Almost every one is a specific primitive from the [concepts ladder](./concepts.md) doing exactly what it's designed to do under conditions the code didn't anticipate: a descriptor table filling up, a page being swapped, a signal arriving mid-write, an event loop blocked by one greedy callback. The staff skill is not memorizing fixes — it's mapping a vague symptom ("it's slow," "it hangs," "it got killed") back to the one layer that explains it, then reaching for the [one tool](./tools.md) that confirms it.

---

## How this layer fails

The characteristic failure modes at the OS boundary, each traceable to a rung:

- **Resource exhaustion by leak.** File descriptors (rung 5), memory (rung 4), threads, or processes accumulate faster than they're released until an open fails with `EMFILE`, an allocation triggers the OOM killer, or `fork` fails with `EAGAIN`. The signature is *gradual*: fine for hours, then a cliff. The leak was there the whole time; you only saw it when the counter hit the ceiling.

- **Memory pressure and thrashing.** Working set exceeds physical RAM, the kernel starts paging cold pages to disk (rung 3), and every access to a swapped-out page becomes a disk read wearing a memory-access costume. The whole machine goes slow *at once*, uniformly, and no single process's CPU number explains it. Past a tipping point the system spends more time paging than working — thrashing — and can become effectively unresponsive.

- **The wrong concurrency model for the workload.** Threads added to an I/O-bound task that needed an event loop, or an event loop handed a CPU-bound callback (rungs 2, 9). More threads than cores on compute work makes it *slower* via context-switch overhead. One blocking call inside an event loop freezes every connection it serves. The code "works" and is simply, structurally, the wrong shape for the load.

- **Blocking where you expected concurrency.** A thread stuck in a blocking syscall (rung 6) — a `read` on a socket that never delivers, a `connect` to a dead host with a long timeout, a lock held by someone else, a synchronous disk write on a slow volume. The process shows as `D`-state (uninterruptible sleep) or just sits idle. It looks hung; it's actually *waiting*, correctly, on something that isn't coming.

- **Signal and lifecycle mishandling.** A process that ignores `SIGTERM` and has to be `SIGKILL`ed, leaving state behind (rung 7). A parent that never `wait`s, accumulating zombies. A container PID 1 that doesn't reap or doesn't forward signals, so the container won't stop cleanly and children pile up. Graceful shutdown that was never actually tested and drops in-flight work.

- **IPC backpressure and partial-read bugs.** A pipe or socket whose slow reader makes the writer block (rung 8) — correct flow control mistaken for a hang — or code that assumed one `read` returns a whole message and silently corrupts data on a stream that split it. `SIGPIPE` when writing to a peer that already closed.

- **Container-as-costume failures.** Everything above, re-skinned by namespaces and cgroups (rung 10): "OOM-killed" is a cgroup memory ceiling, "throttled" is a CPU cgroup capping slices even on an idle host, "won't stop" is the PID 1 signal problem. The instinct is to blame Docker; the reality is an OS primitive enforcing a limit.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either explains the whole thing or cheaply rules out a layer so the next step is meaningful. Don't skip ahead to the exotic explanation before the boring one is eliminated.

**First: is it the process or the machine?** Open `top`/`htop` and read the system totals *before* any single process. Is the whole box out of memory or swapping? Is load average far above core count? This one look decides everything downstream: a machine-wide problem (swap, saturation) means the culprit process might be an innocent victim, and chasing it wastes the incident. You are separating "one thing is sick" from "the environment is sick."

**Second: which resource, and is it climbing?** Now find the process and name the resource — CPU, memory (RSS), fds, or "none of these but it's stuck." The *trend* matters more than the value: a high number that's stable is a plateau (probably fine); a number climbing on a straight line is a leak in progress. This is why continuous sampling (see [tools.md](./tools.md)) pays off — you get the slope for free instead of squinting at a single frame.

**Third: what is it actually doing at the OS boundary?** If CPU is high, is it user time (your code — go to a profiler) or system time (syscall storm — go to `strace`)? If it's stuck, attach `strace` to the live PID and see what syscall it's blocked in. If the trace is silent but CPU is pegged, the work is in user space above the kernel line. This step converts "it's slow/stuck" into a specific, named cause: *this* syscall, *this* kind of blocking, *this* resource.

Why this order: step one prevents the most expensive mistake (debugging the wrong process while the machine burns). Step two turns a symptom into a resource and a direction (up or flat). Step three turns the resource into a mechanism. Each step is cheap and each narrows the search space by a layer — you are bisecting the stack, not guessing.

---

## Localizing the fault — cutting the search space in half

The domain-specific bisections that turn "somewhere in this system" into "right here":

- **Bisect the stack vertically: user space or kernel space?** The single most powerful cut. Attach `strace`: if the process is busy in syscalls, the problem is at or below the kernel boundary (I/O, blocking, a syscall storm). If the trace is *silent* while CPU is pegged, the problem is in user space (a hot loop, a GC pause, a userspace-lock spin) and no OS tool will find it — you switch to a profiler. One observation halves the entire search.

- **Bisect the fd leak by *type*.** When descriptors are climbing, don't hunt blindly — read `/proc/<pid>/fd/` or `lsof` and tally *what kind* they are. All sockets to one host? A connection pool that never closes. All handles to one directory? An unclosed file loop. The proportion of descriptor types points a finger directly at the code path, cutting a whole-codebase search down to one subsystem.

- **Bisect memory growth: heap or paging?** Climbing RSS on *your* process with a stable machine = heap growth or a leak (rung 4), and you go to an allocation profiler. Climbing swap activity across the *machine* with your process's RSS stable = system-wide memory pressure (rung 3), and the fix is capacity, not code. Reading these two facts together tells you which half of the problem you're in before you write a line of investigation.

- **Bisect the timeline by correlation.** When did the slope turn? Line up the moment the metric went bad against deploys, traffic changes, config pushes, and cron jobs. A leak that started exactly at a deploy names its own cause. This is why leading-indicator sampling matters — without a timeline you can't bisect *when*, and "when" usually implies "what changed."

- **Bisect concurrency by removing it.** Suspect the thread count is the problem? A CPU-bound task slows down past core count — so test with threads capped at core count and measure. If it speeds up, you've confirmed context-switch overhead (rung 2), not a code bug. The bisection is: does reducing concurrency *help*? If yes, the model was wrong for the workload.

- **Bisect an event-loop stall by callback.** When an event loop freezes intermittently, the cause is one callback that doesn't yield (rung 9). Instrument the loop for long-running turns — the callback that overruns the tick is the CPU-bound work that needs offloading to a worker. You're bisecting *which handler*, not whether the loop is "slow."

---

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

**The slow descriptor leak.** Fine for hours or days, then a wall of `EMFILE` and everything failing to open. The nightmare is that by the time it crashes, the evidence of *when* it started is gone. **Corner it:** you need the fd count sampled over time (setup, not incident-time), so the slope is already recorded; then `/proc/<pid>/fd/` at the moment of pain names the leaking type, and correlating the slope's start with a deploy names the code. Without the pre-existing sample you're reduced to reproducing it, which for a slow leak means hours of waiting.

**The OOM-killer mystery.** A process vanishes with no crash log, no stack trace, no exception — because the kernel's OOM killer sent it an untrappable `SIGKILL` (rung 7). Developers waste hours looking for an application error that doesn't exist. **Corner it:** recognize the fingerprint — sudden death, no application-level trace, and the kernel log recording the kill. Then the question is *why the ceiling was hit*: genuine leak, or a cgroup limit too low for the real working set (rung 10)? Peak-memory-vs-limit answers it. The absence of a crash log *is* the clue, not the obstacle.

**The heisenbug that vanishes under observation.** A race between threads sharing memory (rung 1) or a timing-dependent bug that disappears the moment you attach a tracer — because `strace` and debuggers change timing, and altered timing hides the race. Reproduces in prod, never under the tool. **Corner it:** stop trying to catch it live with a timing-distorting tool. Reason about the shared state instead — which variable do two threads touch without coordination? Add lightweight logging that *doesn't* serialize execution the way a debugger does, or stress the timing deliberately (more load, more contention) to make the race *more* likely rather than trying to freeze it. The tool that would show you the bug is the tool that prevents it from happening.

**The production-only stall.** Runs fine everywhere except under real load, then periodically freezes. Classic causes: an event loop blocked by a callback that only gets heavy inputs in prod (rung 9), IPC backpressure from a reader that's only slow at scale (rung 8), or swap that only triggers at production memory pressure (rung 3). **Corner it:** you can't reproduce it locally, so you instrument prod to catch it in the act — event-loop-lag metrics for the stalled-callback case, `strace` on the live stuck process for the blocking case, `vmstat` swap activity for the paging case. The triage sequence tells you which of the three, and each has a distinct fingerprint.

**The zombie / won't-shut-down container.** A container that won't stop within its grace period and gets `SIGKILL`ed, or one whose process table fills with zombies. Both are PID 1 doing its job wrong (rung 7): PID 1 has special signal and reaping duties, and a naive one (a shell script, an app that never expected to be PID 1) neither forwards `SIGTERM` nor reaps dead children. **Corner it:** recognize that "won't stop cleanly" and "zombies accumulating" both point at PID 1, not at the app logic. The fix is a proper init as PID 1 (or an app that traps `SIGTERM` and reaps), and the confirmation is watching whether `SIGTERM` actually reaches and stops the process.

---

## False trails

Symptoms in this domain that reliably send people at the *wrong* cause:

- **"CPU is at 100%, we need more cores."** Maybe. But if it's *system* time, not user time, the CPU is burning in the kernel — a syscall storm (un-buffered I/O, rung 6) — and more cores won't help; buffering will. And "100% on one core of eight" is a single un-parallelizable hot thread, not a saturated machine. Read the user/system split and the per-thread breakdown before you scale hardware.

- **"Free memory is almost zero, we're out of RAM!"** On Linux this is almost always the kernel using spare RAM as file cache, which it returns instantly under pressure. Read *available*, not *free*. Countless false alarms die here in five seconds — and acting on the wrong column (adding RAM, restarting services) wastes an incident chasing a non-problem.

- **"The process is hung."** Often it's *blocked*, not hung — correctly waiting in a syscall on something external (a peer, a lock, slow disk). `strace` distinguishes "stuck in a `read` that'll never return" (the peer died — rung 8) from "genuinely spinning." Treating a blocked process as a crashed one (kill and restart) can destroy the exact state that names the real cause.

- **"Memory is growing, it's a leak."** Not necessarily. A runtime that obtained big chunks from the OS and hands out small pieces (rung 4) often keeps RSS high *after* you logically freed objects — the memory went back to the runtime's pool, not to the OS. Growth that *plateaus* is a warmed-up pool, not a leak; only a slope that never stops climbing is the real thing. Confusing the two sends you hunting a leak that isn't there.

- **"Docker is broken / Docker is the problem."** The container that got OOM-killed, throttled, or won't stop is not a Docker bug — it's an OS primitive enforcing a cgroup limit or a PID 1 signal problem (rung 10). Blaming the runtime sends you reading Docker issues instead of checking the cgroup ceiling and the signal handling, where the actual answer lives.

- **"The tracer shows nothing, so nothing's wrong."** `strace` going silent while CPU is pegged isn't "no problem" — it's a *diagnosis*: the work is in user space, above the kernel line. Reading silence as absence-of-bug is backwards; the silence tells you exactly which half of the stack to look in next.

---

## When to stop debugging

Root cause is a means, not the goal. The goal is a healthy system, and there is a moment where continuing to root-cause *costs* more than stabilizing. Staff engineers know where that line is.

**Mitigate first when the bleeding is active.** If customers are down and you have a mitigation — restart the leaking process, roll back the deploy that turned the slope positive, raise the cgroup ceiling that's OOM-killing, shed load to stop the thrashing — take it *now* and root-cause afterward from the evidence. A restart that clears an fd leak buys hours; spending those hours instead on live root-causing while the outage continues is optimizing the wrong variable. The discipline of resilience and graceful degradation ([../resilience-failure-handling/_index.md](../resilience-failure-handling/_index.md)) is exactly this reflex: stop the pain, then investigate.

**Roll back before you understand, when a change is implicated.** If the timeline says the problem started at a deploy, you do not need to understand *why* to roll back — the correlation is enough to act, and rollback restores health while you investigate at leisure on a non-burning system. Understanding-before-acting is a luxury of non-incident time.

**But preserve the evidence while you stabilize** — this is the part juniors skip and then can't ever root-cause. Before you restart or roll back and destroy the sick state:

- Capture the fd list (`lsof` or `/proc/<pid>/fd/`), the memory maps, and the process status — a snapshot of *what* was open and how big it had grown.
- Grab a few seconds of `strace` on the stuck process if it's a hang, so you have the blocked syscall recorded.
- Note the exact timeline: when the slope turned, what deployed near then, what the leading-indicator metrics showed.
- Save the kernel log lines if the OOM killer fired.

That captured evidence is what lets you find the root cause *after* the system is healthy again — turning "we restarted it and hope it doesn't come back" into "we know it was a socket leak in the connection pool introduced in Tuesday's deploy." Mitigation without evidence capture just guarantees a repeat incident.

**And stop root-causing when the cost exceeds the value.** A rare, self-healing, low-impact glitch that would take days to corner is often correctly left with a monitor on it rather than a manhunt. Staff judgment is spending investigation effort in proportion to blast radius — the discipline of [incident response](../incident-response/_index.md) is knowing when "mitigated, monitored, and moving on" is the right call and when it isn't.

---

## See also

- [tools.md](./tools.md) — the instrument panel: which tool answers which OS-level question
- [concepts.md](./concepts.md) — the ten-rung ladder every failure mode here traces back to
- [../linux-unix/_index.md](../linux-unix/_index.md) — the shell, filesystem, and command environment these tools live in
- [../concurrency/_index.md](../concurrency/_index.md) — races, shared state, and the thread-level nightmares behind the heisenbugs
- [../debugging/_index.md](../debugging/_index.md) — the general systematic-debugging discipline this domain specializes
