# Linux Production Internals — Rate Yourself 1-10

> Read each level top to bottom. Your level is the highest one where *every* descriptor is true without hedging. Be honest — this guide is about what you can do at 3am with a pager going off, not what you once read. (Theory lives in the operating-systems guide; this ladder is the production layer.)

## Level 1 — The Process Spotter
- You know a process is a running program with a PID, and you can find one with `ps aux | grep` without looking up the flags.
- You can explain the difference between a process and a thread in one sentence.
- You know `kill` sends a signal rather than always destroying things, even if you only ever use it with the default.

## Level 2 — The Source Reader
- You know that `top`, `ps`, and friends are just readers of `/proc`, and you have actually catted files like `/proc/<pid>/status` or `/proc/meminfo` yourself.
- You can find a process's command line, environment, and working directory from `/proc/<pid>/` without a tool.
- You can read a `ps` state column and say what R, S, D, and Z mean.

## Level 3 — The Load Decoder
- You can decode `load average: 8.12, 6.03, 2.41` on a 4-core box: what the three numbers are, what counts toward them on Linux (runnable *and* uninterruptible), and whether this box is CPU-bound or possibly stuck on I/O.
- You can explain qualitatively how the CFS scheduler decides who runs next (fair share of virtual runtime, per-CPU run queues) without pretending to know the exact math.
- You can read the `%us / %sy / %wa / %id` line in `top` and form a hypothesis from it.

## Level 4 — The Descriptor Accountant
- You know that files, sockets, pipes, and timers are all file descriptors, and that "too many open files" (EMFILE) is a limit problem, not a disk problem.
- You can check a process's fd count and limit (`ls /proc/<pid>/fd | wc -l`, `/proc/<pid>/limits`) and raise the limit at the right layer (ulimit, systemd, container).
- You have used `lsof` (or `/proc/<pid>/fd`) to answer "what does this process actually have open?" during a real leak hunt.

## Level 5 — The Multiplexer
- You can explain why one nginx worker or one Node process can hold 10,000 connections: non-blocking sockets plus `epoll_wait`, not one thread per connection.
- You know what the event loop actually is under Node — a loop around epoll — and therefore *why* CPU-heavy work stalls every connection at once.
- You can say what level-triggered vs edge-triggered means and why it matters for the code that consumes readiness.

## Level 6 — The Memory Realist
- You never panic at "free" memory being low — you know the page cache is reclaimable and read the `available` column instead.
- You can explain RSS vs virtual size and why a JVM or Node process "using 30GB VIRT" may be fine.
- You know what the OOM killer is, why it exists (overcommit), where its verdict lands (`dmesg`), and how oom_score shapes who dies.
- You have a working position on swap in production and can defend it.

## Level 7 — The Graceful Operator
- You can walk the full graceful shutdown story: SIGTERM arrives, stop accepting, drain in-flight work, exit — and what happens when the grace period ends in SIGKILL.
- You know SIGKILL and SIGSTOP cannot be caught, and why a process in D state ignores even SIGKILL.
- You know the PID 1 trap in containers: why signals never reach your app, why zombies pile up, and how an init shim or proper handling fixes it.

## Level 8 — The Container Warden
- You can explain how a container "limit" actually works: cgroups v2 controllers, `memory.max` leading to reclaim then OOM kill, `cpu.max` leading to throttling — not a smaller machine.
- You can diagnose the classic symptom pair: container OOMKilled (exit 137) vs CPU throttling (slow but alive), and know where to look for each (`memory.events`, `cpu.stat`).
- You know why a runtime inside a container can misread the host's CPU/memory and what that does to thread pools and heap sizing.

## Level 9 — The Incident Responder
- Given a vague "the service is slow," you run a methodical sweep (USE-style: utilization, saturation, errors) instead of guessing, and each tool you reach for answers a question you formed first.
- You can read `strace` output on a live process and identify what syscall it is stuck in; you know strace's overhead cost and when not to use it.
- You can use `ss` to read socket states (listen backlog, retransmits, TIME_WAIT piles) and `iostat` to separate "disk busy" from "disk saturated."

## Level 10 — The Systems Profiler
- You can capture a CPU profile with `perf record`, render a flame graph, and read it correctly (width is time, not call order; plateaus are where the CPU lives).
- You choose the observation layer deliberately — counters, /proc, strace, perf — matching overhead and resolution to the question, and you know what each one *cannot* see.
- People bring you the weird ones: you have diagnosed problems that spanned layers (app + kernel + cgroup + disk) and can teach the reasoning, not just the fix.
- You know when the answer is not a tool at all: capacity, architecture, or "this box is fine, look elsewhere."
